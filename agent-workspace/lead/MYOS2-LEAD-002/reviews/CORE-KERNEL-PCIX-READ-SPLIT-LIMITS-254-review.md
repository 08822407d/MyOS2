---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X18
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X18（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/324-kernel-pcix-read-split-limits-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/kernel-pcix-read-split-limits.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/kernel-pcix-read-split-limits-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
open_questions:
- R253-01 须将 I253 集合原序的直接消费定位到 AD253.L247，并复核同类内外层语义引用。
- R254-01 须将151条文档历史的首诊状态、原署时序和实际后判分别回源核对。
- R254-02 须补 A248.L700 的取数窗，按64组实际逐格来源复算全数与取样。
- U254-01 待授权及同次真实功能、能力定位、选中原字、读返回、采用及 cfg_size 归属。
followup_id: CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254
role_instances:
  coordinator:
    task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
    canonical: MYOS2-A-X18
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2bff4-3ca3-7f40-bbbd-2e393477d9e2
    canonical: MYOS2-LEAD-002-CODEX-EXEC-114
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2c009-d2bb-7452-aa65-ddc174e5cb61
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-254
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2c01b-070f-7b90-b294-e3e9bc981cb6
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-255
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-114
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-254
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-255
published_by: MYOS2-A-X18
reviewed_exec_short12: bb1d67b47a45
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 41/41/0
independent_recheck_P6: 41/41/0
independent_report_sha256_short12: 2c16d4aae240
designed_contract_sha256_short12: 4b55e216e3c8
D00:
- R253-01
- R254-01
- R254-02
closed_items:
- R252-01
- R252-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第254批独立技术裁定与主线采纳

第254批 PCI-X 读请求与拆分事务上限独审。限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。两图432格，270有值、162空、270结果事件。P6 为41/41/0，另14个普通定位。R252-01、R252-02及D00-252签闭。R253-01续开，集合原序被引到空行。首退R254-01历史首诊状态错列、R254-02历史图取数范围漏一格。独审后文档已闭150、开放3、技术待证104，合257。

MYOS2-A-X18 核同 324 号合同、执行提交 bb1d67b47a45 六件、作者回读停笔和独审署名，采纳独审原判。R252-01、R252-02 及 D00-252 签闭。四处发表对象已核正，集合原序引文仍待纠正，R253-01 续开。R254-01、R254-02 首退，需从首次记录取状态并补齐历史图取数范围。D00-253、D00-254 仍开，U254-01 技术待证。

MYOS2-LEAD-002-CODEX-EXEC-114 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8174064220)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-254 提交。MYOS2-A-X18 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-255 提交[后继合同](../325-kernel-pnp-resource-flags-contract.md)。

以下为独审原件，SHA-256 短12 为 `2c16d4aae240`。

# 第254批 PCI-X 读请求、拆分事务上限及桥状态独立裁定

第254批 PCI-X 读请求与拆分事务上限独审。限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。两图432格，270有值、162空、270结果事件。P6 为41/41/0，另14个普通定位。R252-01、R252-02及D00-252签闭。R253-01续开，集合原序被引到空行。首退R254-01历史首诊状态错列、R254-02历史图取数范围漏一格。独审后文档已闭150、开放3、技术待证104，合257。

独审 MYOS2-LEAD-002-CODEX-REVIEW-254。原生任务 01a2c009-d2bb-7452-aa65-ddc174e5cb61，本轮 01a2c009-dbe9-7543-9e3f-59e84d429839。Owner 在 X18 原轮 01a2bf23-8e6e-7c83-bd01-0322ee910370 授权本窗。工作令第31条指定客户端 gpt-6.2-astra / max，仅现有订阅，后台认证 UNATTESTED。流程采纳与串行发表由 MYOS2-A-X18 办理。

## 停笔、实读及固定对象

本席绑定后实读28项，含16项现行规范与接收配套。13段均收到完整原生返回后逐段确认，末段原生序104、末行572。读账 SHA-256 短12 为 cec2a4599fbc。另从同一公开提交 e0837647b02d 重开三件，AD253 是当轮采纳原件，I253 是内嵌的具名独审全文。

| 实读原件 | 固定 Blob | 字节／LF／CR／TAB／SHA-256短12 | 完整原生返回序及行段 |
| --- | --- | --- | --- |
| C324 | 04bce91d0e16 | 40227/380/0/7/4d61c59bb5d3 | L1–380@126 |
| AD253 | ba8eed7dcf0a | 180779/594/0/0/0ac91783472b | L1–316@141，L317–382@148，L383–441@153，L442–504@158，L505–594@163 |
| K253 | 387469761f78 | 14905/210/0/0/8c0571458e6a | L1–210@141,192 |

I253 位于 AD253.L88–594，内稿 Blob 5e4e363daa55，176242字节、507行、8d67093868d5。原审后账148/3/103/254，三项开放文档及两组集合按原序承接。

实派作者 MYOS2-LEAD-002-CODEX-EXEC-114，原生 01a2bff4-3ca3-7f40-bbbd-2e393477d9e2，首轮 01a2bff4-4aaf-7a73-8be8-a7d1271bf714。本人首次 G00 在上海12:02:58，晚于规范末段确认和合同三件实收。客户端 gpt-6.2-sol / max，后台 UNATTESTED。X18 执行发表 G04 为12:21:05。同一作者后轮 01a2c007-da7d-7fd0-a370-9952edcd34dd 于12:22:32完成实际 G04，12:23:03.412574签停笔，原回读短签116d9dd87b25。PR17 唯一作者回执8174064220。核原件所存分页至空，PR16 的评论／reviews／行评为91/1/0，PR17 为510/30/0，正文分别65532、65507个UTF-16码元。以上时间为上海2026年12月29日。

refs/heads/claude/dazzling-cori-q0dnyt 的发表提交 bb1d67b47a45 只有父 fdcd684858e9。原树2848个非树项的模式、类型、对象及路径逐项保全。新增六项后2854。六件共6568172字节。逐项比对作者冻结稿、收件稿、实际检出、固定提交和作者、X18两份捕获中的活动 Contents、固定 Contents、API Blob，大件读取完整原字节。

| 简称／成品 | Git Blob | 字节／LF／CR／TAB／SHA-256短12 | 输入项／实际切窗数 | 作者冻结时刻（上海） |
| --- | --- | --- | --- | --- |
| M / MANIFEST.md | 3a1d851b2326 | 183334/2416/0/0/a23194b9c9ba | 33/138 | 2026-12-29T12:17:15.438259+08:00 |
| T / kernel-pcix-read-split-limits.md | 1435eb720837 | 194954/2991/0/0/ef6ebac0b165 | 58/99 | 2026-12-29T12:14:08.735915+08:00 |
| A / facts-and-boundaries.yaml | c27b5e21bb43 | 316413/2804/0/0/d18be833abaf | 56/97 | 2026-12-29T12:06:25.489966+08:00 |
| B / kernel-pcix-read-split-limits-paths.dot | 0884b986269f | 388310/2787/0/0/13ee5f4d0ec6 | 56/97 | 2026-12-29T12:06:27.853321+08:00 |
| D / deferred-findings.yaml | 04b3cd391ee6 | 2421170/28090/0/0/16c2c8bcc8c2 | 235/1668 | 2026-12-29T12:13:44.988872+08:00 |
| E / evidence.md | 3d3553992a45 | 3063991/6293/0/192/eb317d32dc66 | 98/255 | 2026-12-29T12:15:39.672351+08:00 |

表中输入窗按本件逐笔计算，含各件直接原窗、用途、定义及末行。同一物件的多次实际取用各记一笔。物理窗能切出指定字节，消费含义另按下文逐项复核。M 最后重开五件，E 复开 D 的16个实际键及冻结前四件。A、B 各用自己的定义与输入，T逐格记录两张图原位。

## 固定源、两处探针及引文

refs/remotes/origin/time 对应 a039d9803ade，refs/remotes/origin/master 对应265f8a5a04cd，历史检出 refs/heads/master 对应 e8e60cd19540。按实际完整 ref 与提交分别取七个源对象。固定主线2c9f6ef2068c下259份先行编号合同对32个完整词均零命中。三棵 mykernel 树各有35次，头文件33次，探测文件注释2次。

| 实际仓库路径 | time Blob | 直接 master Blob | 历史 master Blob |
| --- | --- | --- | --- |
| mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | c94ea649681d | c94ea649681d |
| mykernel/drivers/pci/probe.c | e808a2e9aa98 | e808a2e9aa98 | e808a2e9aa98 |
| mykernel/include/linux/device/pci.h | ea7f708f9879 | ea7f708f9879 | ea7f708f9879 |
| mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f | 101d49bbd30f | 101d49bbd30f |
| mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 | 14802a5ae5f4 | 14802a5ae5f4 |
| mykernel/scripts/options_flags.cmake | 6019436417ad | 6019436417ad | 69f129d529fe |
| mykernel/debug/panic.c | 2e9d5b195559 | 2e9d5b195559 | a66882bf491d |

| 完整 ref | 构建选项原窗及五数 | panic 探针原窗及五数 |
| --- | --- | --- |
| refs/remotes/origin/time | L41 42/1/0/1/cbbe2a0a6613 | L79 32/1/0/1/fbc05cdd7f27 |
| refs/remotes/origin/master | L41 42/1/0/1/cbbe2a0a6613 | L79 32/1/0/1/fbc05cdd7f27 |
| refs/heads/master | L40 29/1/0/1/c507a180ec1d | L79 36/1/0/1/274d8814828a |

独审从 E 的成品原行拆出41个正式候选。Q01–38 收定单宏，Q39、40 在 P 的两个函数体 L53–78、L111–283 内，Q41 在 H 的 pci_dev 定义 L500–709 内。对每窗核版本、物理行、半开字节、TAB、CR 与含尾摘要，再同 C324 原表对照。逐件正式数 M/T/A/B/D/E 为0/0/0/0/0/41。作者和本席重核均41/41/0。另14窗保存普通来源。

| 槽 | 定义／普通语境 | 原行 | E内原字首行 | 字节／LF／CR／TAB／短签 |
| --- | --- | --- | --- | --- |
| Q01 | PCI_CFG_SPACE_SIZE | L29 | L5189 | 34/1/0/4/d0d3f92e56bf |
| Q02 | PCI_HEADER_TYPE | L78 | L5197 | 46/1/0/6/c8c21370b9cc |
| Q03 | PCI_HEADER_TYPE_MASK | L79 | L5205 | 37/1/0/5/86d10b4749c3 |
| Q04 | PCI_HEADER_TYPE_NORMAL | L80 | L5213 | 36/1/0/5/6319303acb34 |
| Q05 | PCI_HEADER_TYPE_BRIDGE | L81 | L5221 | 36/1/0/5/3a9bf7b829a5 |
| Q06 | PCI_CAP_LIST_ID | L209 | L5229 | 48/1/0/4/9912d3d9e0af |
| Q07 | PCI_CAP_ID_PCIX | L216 | L5237 | 43/1/0/3/cf3e5d75c927 |
| Q08 | PCI_X_CMD | L415 | L5245 | 45/1/0/4/17c208c280bc |
| Q09 | PCI_X_CMD_READ_512 | L418 | L5253 | 75/1/0/3/206f5ac91da8 |
| Q10 | PCI_X_CMD_READ_1K | L419 | L5261 | 72/1/0/3/3337e3827148 |
| Q11 | PCI_X_CMD_READ_2K | L420 | L5269 | 72/1/0/3/fde5758f652c |
| Q12 | PCI_X_CMD_READ_4K | L421 | L5277 | 72/1/0/3/3cbc9e311a31 |
| Q13 | PCI_X_CMD_MAX_READ | L422 | L5285 | 69/1/0/3/b2a610899c09 |
| Q14 | PCI_X_CMD_SPLIT_1 | L424 | L5293 | 47/1/0/3/fc7ff3f2103c |
| Q15 | PCI_X_CMD_SPLIT_2 | L425 | L5301 | 47/1/0/3/c57315d6e98f |
| Q16 | PCI_X_CMD_SPLIT_3 | L426 | L5309 | 47/1/0/3/3c3de0675103 |
| Q17 | PCI_X_CMD_SPLIT_4 | L427 | L5317 | 47/1/0/3/86280df58d5b |
| Q18 | PCI_X_CMD_SPLIT_8 | L428 | L5325 | 47/1/0/3/8e1474eca1a3 |
| Q19 | PCI_X_CMD_SPLIT_12 | L429 | L5333 | 49/1/0/3/8d4f5e888dea |
| Q20 | PCI_X_CMD_SPLIT_16 | L430 | L5341 | 49/1/0/3/9e3138bdbbb3 |
| Q21 | PCI_X_CMD_SPLIT_32 | L431 | L5349 | 49/1/0/3/51138757feb5 |
| Q22 | PCI_X_CMD_MAX_SPLIT | L432 | L5357 | 78/1/0/3/be84168cfe81 |
| Q23 | PCI_X_CMD_VERSION | L433 | L5365 | 63/1/0/2/5411132bb279 |
| Q24 | PCI_X_STATUS | L434 | L5373 | 50/1/0/4/5e7f30413a3b |
| Q25 | PCI_X_STATUS_MAX_READ | L442 | L5381 | 80/1/0/3/77258b3855b4 |
| Q26 | PCI_X_STATUS_MAX_SPLIT | L443 | L5389 | 94/1/0/3/485a707872b2 |
| Q27 | PCI_X_STATUS_MAX_CUM | L444 | L5397 | 82/1/0/3/8b859600d15a |
| Q28 | PCI_CAP_PCIX_SIZEOF_V0 | L449 | L5405 | 72/1/0/3/03f082c83312 |
| Q29 | PCI_CAP_PCIX_SIZEOF_V1 | L450 | L5413 | 60/1/0/3/d156bc0170e4 |
| Q30 | PCI_CAP_PCIX_SIZEOF_V2 | L451 | L5421 | 73/1/0/3/13adf743a7ab |
| Q31 | PCI_X_BRIDGE_SSTATUS | L455 | L5429 | 55/1/0/3/7b3161f45f13 |
| Q32 | PCI_X_SSTATUS_64BIT | L456 | L5437 | 77/1/0/3/eba1ca456d7a |
| Q33 | PCI_X_SSTATUS_133MHZ | L457 | L5445 | 60/1/0/3/d87ead47edd2 |
| Q34 | PCI_X_SSTATUS_FREQ | L458 | L5453 | 75/1/0/3/83333c81d90a |
| Q35 | PCI_X_SSTATUS_VERS | L459 | L5461 | 67/1/0/3/4163e85abb21 |
| Q36 | PCI_X_SSTATUS_266MHZ | L462 | L5469 | 60/1/0/3/74bcca6b4330 |
| Q37 | PCI_X_SSTATUS_533MHZ | L463 | L5477 | 60/1/0/3/9f159a83a369 |
| Q38 | PCI_X_BRIDGE_STATUS | L464 | L5485 | 51/1/0/3/270f8b501ab7 |
| Q39 | pci_cfg_space_size | L77 | L5493 | 28/1/0/1/e2e26e5fff5c |
| Q40 | pci_setup_device | L156 | L5501 | 42/1/0/1/517198ef590f |
| Q41 | pci_dev | L583 | L5509 | 49/1/0/10/a7691c7bab03 |
| O01 | 配置大小文义 | L24–28 | L5517 | 173/5/0/5/09f62adfbe8d |
| O02 | 0型标题 | L413 | L5529 | 53/1/0/1/de3b39c23428 |
| O03 | 1型标题 | L453 | L5537 | 49/1/0/1/69e07e2a2caa |
| O04 | 完整注释段 | L69–75 | L5545 | 264/7/0/8/652f8f1f3862 |
| O05 | 另一扩展入口 | L45–50 | L5559 | 230/6/0/7/0755f3bca696 |
| O06 | 头字节来源语境 | L95–97 | L5572 | 88/3/0/3/ed6f3da387a2 |
| O07 | 头型存值语境 | L125–126 | L5582 | 77/2/0/2/305e06f0ea9e |
| O08 | u8头型字段 | L516 | L5591 | 68/1/0/9/c134aaf00a6f |
| O09 | u8声明 | L15 | L5599 | 19/1/0/3/4e780d090f6e |
| O10 | __u8声明 | L21 | L5607 | 30/1/0/3/a6024bffdfca |
| O11 | u16声明 | L17 | L5615 | 21/1/0/3/fc42177992f4 |
| O12 | __u16声明 | L24 | L5623 | 32/1/0/3/d1c87cffe432 |
| O13 | u32声明 | L19 | L5631 | 21/1/0/3/6a95b7c2b4c7 |
| O14 | __u32声明 | L27 | L5639 | 30/1/0/3/f9ff53293ba0 |

## 普通给值的技术裁定

两图各18案、12条有向主边。逐边还原两端、终点、守卫、实际输入键和有序辅助依赖。A 从位与、移位及离散表求值，B 单独由本图原字用商余和独立枚举求值。本席按合同重算并逐格对回两份冻结实物，含值类型、单位、第一缺项的原依赖路径、跳过步骤和结果事件。每图216/135/81/135，四案每图48/25/23/25。两图1692步中1088次实得、66次访空、538次未访。所选视图之外的另一侧固定四字均未误入选中结果。

端点布局先读能力号 I，等于7才读 H，取低7位区分普通与桥。普通 +2 的读码对应512、1024、2048、4096字节，拆分码对应1、2、3、4、8、12、16、32个事务。+4 的三段是设计读码、设计拆分码及累计读码。符号提升按给定32位 int，W 为无符号16位，S 为无符号32位。等级谓词只比较前两种码。桥 +2 的频率仍以编码为单位，四个位各自返回布尔值。

E12 的前提为有效 dev 已到 pci_setup_device 的赋值点且函数正常返回。P.L156 调用，P.L77 返回 int 256，H.L583 的 cfg_size 成员接收同值，单位为字节。P.L69–75 是注释中的扩展探测，P.L45–50 在另一入口。真实功能身份、能力定位、读取成功与采用证据留在 U254-01。

| 案／视图 | I/H/W/S 十六进制 | 布局 | 读码／字节 | 拆分码／个 | 三项设计原码 | E09 | 桥频率码及四标志 | 能力字节／状态 | 每侧有值／空 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01/V0 | 07/00/0000/00000000 | EP | [0,512] | [0,1] | [0,0,0] | true | 空 | 8 | 11/1 |
| C02/V0 | 07/80/1014/44c01234 | EP | [1,1024] | [1,2] | [2,1,1] | true | 空 | 24 | 11/1 |
| C03/V0 | 07/00/2028/08c00000 | EP | [2,2048] | [2,3] | [2,1,2] | false | 空 | 24 | 11/1 |
| C04/V0 | 07/80/303c/8fa0abcd | EP | [3,4096] | [3,4] | [1,7,3] | false | 空 | UNSPECIFIED | 11/1 |
| C05/V0 | 07/00/0043/12600000 | EP | [0,512] | [4,8] | [3,4,4] | true | 空 | 8 | 11/1 |
| C06/V1 | 07/00/1054/17200000 | EP | [1,1024] | [5,12] | [1,6,5] | true | 空 | 24 | 11/1 |
| C07/V0 | 07/80/2068/1ae00000 | EP | [2,2048] | [6,16] | [3,5,6] | false | 空 | 24 | 11/1 |
| C08/V1 | 07/00/307c/fff01234 | EP | [3,4096] | [7,32] | [3,7,7] | true | 空 | UNSPECIFIED | 11/1 |
| C09/V0 | 07/01/0000/00000000 | BR | 空 | 空 | 空 | 空 | [0,false,false,false,false] | 空 | 7/5 |
| C10/V1 | 07/81/e3c3/ffffffff | BR | 空 | 空 | 空 | 空 | [15,true,true,true,true] | 空 | 7/5 |
| C11/V0 | 10/?/?/? | OTHER_CAP | 空 | 空 | 空 | 空 | 空 | 空 | 3/9 |
| C12/V0 | 07/02/1074/00600000 | OTHER_HEADER | 空 | 空 | 空 | 空 | 空 | 空 | 3/9 |
| C13/V1 | ?/00/0000/? | 空 | 空 | 空 | 空 | 空 | 空 | 空 | 2/10 |
| C14/V0 | 07/?/0000/00000000 | 空 | 空 | 空 | 空 | 空 | 空 | 空 | 2/10 |
| C15/V0 | 07/00/?/1fe00000 | EP | 空 | 空 | [3,7,7] | 空 | 空 | 空 | 5/7 |
| C16/V1 | 07/80/1048/? | EP | [2,2048] | [4,8] | 空 | 空 | 空 | 24 | 8/4 |
| C17/V0 | 07/01/?/00001234 | BR | 空 | 空 | 空 | 空 | 空 | 空 | 4/8 |
| C18/V1 | 07/81/1082/? | BR | 空 | 空 | 空 | 空 | [2,false,true,false,false] | 空 | 6/6 |

C03 的读码相等，E09 实取 E06 后返回 false。C04 的读码3超过设计码1，E09 跳过 E06，E06 本格仍得4个，版本3产生有类型的 UNSPECIFIED。C10 的频率码15、四标志皆真。C11 不匹配时短路 H，C13 缺 I，C14 访 H 得空。C15 缺 W 仍得状态与设计三元组，C16 缺 S 仍得两个命令量与尺寸。C17 桥状态可单取，C18 缺 S 仍得桥频率码2及133标志。

E 反查432格、24个定义、36个双视图案例入口及2016个槽／格关联。逐一比对两侧原行与原载荷范围、反转义后的字段、实际步骤、类型背景及事件。2016项分为558实得、12访空、586未访、320未选来源窗、424静态背景、44布局导航、36注释、36另一入口。T 的216行每行分别回到 A、B 的原格。作者全比432格，FIRST、D、T、E、M 各自96格，取样合计480格，当期912格。U254-01 是作者首签，本席独立复算后维持技术待证。

## 三项既有补证与两项本期首退

**R252-01 CLOSED。** D251 与 D252 的首组原窗分别为L4906–5280、L1768–2142，均823880字节、375行、aaee804933da。次组分别为L5357–13720、L2144–10507，均1236185字节、8364行、fb8447996b5f。按别名、起止行及摘要把8364条用途接回375个版本的18354窗，其中80个为具名原件。六件逐件核原字、解码整组和可跨件合并的成员规范值，两组命中均为0。M.L2290–2303、D.L27498–27505、E.L6254–6265 回开旧 M253.L625、缺项的 M253.L18–408、D253.L329 对 L1508 的错误指向及 E253.L3147–3150 的四件消费。M/D/E 有直接消费，T/A/B 无该组直接消费。M 最后校五件，E 的早签只列当时四件。

**R252-02 CLOSED。** 从 E252 实开45槽1980项，按两个原图真实步骤复核960实得、36访空、300投影未访、684无操作投影。Q13/Q19/O14 的4/6/30个旧 true 与 D253、E253 对应的两套 false 原字逐条相符。十处投影未访、22处截断导航、8处错误支路导航。D254.L27512–27551 逐条保留旧键、旗标精确段、老图原格、访问及修订原位。本席又从253双图实际格核 E253 的492条源槽登记、E02 补列的72个 u8 类型关联及 E03 既有72个关联。C11 的头字访空仍有类型背景。254 的 O09/O10 在两图全部18案 E02 可回取，实取与类型解释分别可核。

**R253-01 OPEN。** 复核38期发表件，其中21项含内嵌具名稿统计窗。四项首退的外层 Blob、内稿 Blob、行移、原字节及统计原用皆已对正。AD253 的整笔用途另查 D 输入第13项中260个指向该发表件的消费，本件仍有一处明示键落在空行。

| 期 | 外层／内稿 Blob | 内稿统计行 | 发表件统计行 | 含尾短签 |
| --- | --- | --- | --- | --- |
| 235 | c147150955a2/a0c5c2dec01d | L469–681 | L552–764 | b2544505da29 |
| 238 | ed77eb4c1c32/9c528ffcb16c | L551–769 | L635–853 | 0d1ffac59cab |
| 240 | 9e9a6d1b4485/11b91111cbf7 | L553–775 | L637–859 | 7d87803ae773 |
| 248 | fdf994784d69/be16d6747d0c | L294–534 | L378–618 | b5ae005755cf |

D.L10236–10249 与 L28039 的 R253-01.first_diagnosis[1].source 将「I253.D00-253 原序」指为 AD253.L248、I253.L161。该窗为[23620,23621)，1/1/0/0/01ba4719c80b，只有换行。真正的 R253-01=false 原序在 AD253.L247、I253.L160，即外层[23236,23620)、内稿[18699,19083)，384/1/0/0/241186430c62。相邻的首诊范围已覆盖实句，独立命名的集合用途仍须能从自己的键回取。补齐该组输入、消费及其余同类语义定位后再判闭。

**R254-01 OPEN，首退。** C324.L345 要求分别保留文档首诊、上次实际判决、原署时序及本次处置。D.L27889–28039 的151项中，145个 first_status 写「维持已闭」，3个写「本期单签闭合」。这148个值都取到了后次履历的开头。实际首版至少有下列直接反例。D.L27889 的 R181-01 在09e2f34ac907.L192 明载 OPEN，含尾短签2644d8b50cdb。D.L28035–28036 的 R251-01、R251-02 在23427e714412.L319、335 均签 OPEN，原行短签9a98ea3aeb46、a8d137294d25。两项在后期签闭。应逐项核151个首诊字段、首署时序与前判字段，保留实际已闭项的处置，分别给出可复开的首次判决和最新判决。

**R254-02 OPEN，首退。** D.L26898–26923 输入第223项和 L28083 的 A/original_248 以 A248.L416–699、L701 支持252格。固定版773ea4f31cef，A248 Blob a9a9365af4a4。实际前窗只给251/150/101/150，L701 是汇总。第252个原格 C18.E14 位于 L700 [474389,476225)，1836/1/0/0/be8c756c819d，output 为 null，结果事件0。补读该原格后全图252/150/102/150，原样56/43/13/43。64组逐组重算，只有此组在声明的实格来源中差一格。判闭需让本件历史取数窗口和输入明细覆盖该原格，并从修订范围重算64组全数与规定样。

## 集合及历史账

252首审两个成员分别为3a12a56f5ea8、dad8a388982d，原组签08f981e2ff32。253续审两成员分别为61906dcc144e、358d37190638，原组签d4d606ae977e。R253-01 原首签c3fe5efc52ba，原组签738e3bb5b847。本人先重开本轮成员签的实际字节和规范值，再分别取四案、P13及上海时刻作组签。

| 本次组别 | 冻结时 | 成员原序、本轮值及本轮成员短签 | 本次裁定／组签 |
| --- | --- | --- | --- |
| D00-252 | [] | R252-01=true / cabdfd3b4e81，R252-02=true / 4a93d2f3ff3b | CLOSED / faed8859d115 |
| D00-253 | [] | R253-01=false / 7a22753ceef8 | OPEN / c0e527ebd871 |
| D00-254 | [] | R254-01=false / 65c32673e911，R254-02=false / fc7c69be7f75 | OPEN / 9c5fe4385905 |

245三成员、246和247各一、248空组、249一、250和251各两，依前次具名闭合记录。217保留首次 G00 先于末段确认的实际时序，自218起按先读后取。224对223的两组补注与两个原图各自单计。

| 批／作者冻结（已闭、开放、技术、总计） | 独审后 | 批／作者冻结 | 独审后 |
| --- | --- | --- | --- |
| 216 / 89/6/66/161 | 94/3/66/163 | 235 / 127/1/85/213 | 128/0/85/213 |
| 217 / 94/3/67/164 | 97/3/67/167 | 236 / 128/0/86/214 | 128/1/86/215 |
| 218 / 97/3/68/168 | 100/3/68/171 | 237 / 128/1/87/216 | 129/2/87/218 |
| 219 / 100/3/69/172 | 103/3/69/175 | 238 / 129/2/88/219 | 131/0/88/219 |
| 220 / 103/3/70/176 | 106/3/70/179 | 239 / 131/0/89/220 | 131/2/89/222 |
| 221 / 106/3/71/180 | 109/2/71/182 | 240 / 131/2/90/223 | 133/0/90/223 |
| 222 / 109/2/72/183 | 111/1/72/184 | 241 / 133/0/91/224 | 133/2/91/226 |
| 223 / 111/1/73/185 | 112/1/73/186 | 242 / 133/2/92/227 | 135/1/92/228 |
| 224 / 112/1/74/187 | 113/1/74/188 | 243 / 135/1/93/229 | 135/2/93/230 |
| 225 / 113/1/75/189 | 114/1/75/190 | 244 / 135/2/94/231 | 137/1/94/232 |
| 226 / 114/1/76/191 | 115/2/76/193 | 245 / 137/1/95/233 | 138/3/95/236 |
| 227 / 115/2/77/194 | 117/1/77/195 | 246 / 138/3/96/237 | 139/3/96/238 |
| 228 / 117/1/78/196 | 118/3/78/199 | 247 / 139/3/97/239 | 142/1/97/240 |
| 229 / 118/3/79/200 | 121/1/79/201 | 248 / 142/1/98/241 | 142/1/98/241 |
| 230 / 121/1/80/202 | 122/1/80/203 | 249 / 142/1/99/242 | 143/1/99/243 |
| 231 / 122/1/81/204 | 123/1/81/205 | 250 / 143/1/100/244 | 143/3/100/246 |
| 232 / 123/1/82/206 | 124/2/82/208 | 251 / 143/3/101/247 | 145/3/101/249 |
| 233 / 124/2/83/209 | 126/1/83/210 | 252 / 145/3/102/250 | 148/2/102/252 |
| 234 / 126/1/84/211 | 127/1/84/212 | 253 / 148/2/103/253 | 148/3/103/254 |

从每期作者原窗与具名审后逐笔表核216–253的38期账。64组历史图实格10230/6366/3864/6510，原样2622/1738/884/1814。含236–252各件85次7950格及253五次480格，共90次8430格。245–253原独立全比依次128、504、448、504、432、432、432、432、432。247作者29/29/0，独审29/28/1，正式子集28/28/0。248至253的P6依次36/36/0、22/22/0、16/16/0、9/9/0、31/31/0、19/19/0，普通窗依次1、2、2、11、14、10。

254入审前从80个首次执行版本、父树原路径缺位逐个复查103个技术根。冻结1457个直接字段，扣除U252、U253各一个后附首笔摘要，原记录1455个字段。367个原序判据均回到各自字段。83门所需原证不同，20门在同功能、同次观察等明确条件下部分共用，0门等价。两个方向均不足以解除原阻断。文档首诊151项单计。254作者新增技术门U254-01，冻结时148/3/104/255。独审签闭两项原文档，续开一项，又首退两项。独审后150/3/104/257，集合不进入该分母。

## 逐笔六列原账

首版原行及原签人依当时材料登记。原件只记日期的按日保留。本期列另给每笔在 D254 或 AD253 的直接消费行。技术门的「254采用」指同一真实功能、同次观察、有效能力定位、所选 +2/+4 原字与读取返回、实际消费者及 cfg_size 赋值归属。

| 限定 ID | 首版及前判时序 | 原签人与原生时刻 | 本席处置 | 首件证据及本次消费 | 原判据、共用条件及阻断 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 首版「R181-01 C04 的独立区间量，OPEN。 固定首号 1048560 距独占上界 1048576 确有 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-181，01a268c0-55bf-7612-96c7-f02098f66822，原件日期 2026-12-12 | 维持已闭 | 09e2f34ac907 L192/2644d8b50cdb。AD253.L305。D.L27889 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 首版「R181-02 三处历史身份的原文定位，OPEN。 主件 L346、348、349 的三个全限定历史标识均与原…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-181，01a268c0-55bf-7612-96c7-f02098f66822，原件日期 2026-12-12 | 维持已闭 | 09e2f34ac907 L194/d519e98273f2。AD253.L306。D.L27890 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 首版「## R173-01 · 宏展开、实参取值与分支返回 建议正式退回的范围是事实图与 DOT 中十五条值关系的类…」。253已闭 | MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-173，原件日期 2026-12-01 | 维持已闭 | 9f88faad1f52 L244–246/6dbe76ac132d。AD253.L307。D.L27891 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 首版「R174-01 · 待证清单自身漏列两份类型来源。 244 L68 要求逐件来源表与实际消费路径相合，公约 L…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-174，01a2359d-6fe3-7010-aea0-b180af5f1488，原件日期 2026-12-02 | 维持已闭 | 1f892c961e2c L243/aec66a272b0d。AD253.L308。D.L27892 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 首版「R175-01 · 局部闰年标志漏写余数等零。 正文 L215 说标志在世纪内年非零时取其模 4，否则取世纪号…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-175，01a235c7-23ca-79f1-bce1-39ef7a7256e7，原件日期 2026-12-02 | 维持已闭 | a2dbc69c5058 L257/f83df07467eb。AD253.L309。D.L27893 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 首版「R175-02 · 年份重标的加数被记作控制边。 normalize.year_guard 在事实件 L156…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-175，01a235c7-23ca-79f1-bce1-39ef7a7256e7，原件日期 2026-12-02 | 维持已闭 | a2dbc69c5058 L259/5b982096b2eb。AD253.L310。D.L27894 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 首版「R176-01 · 证据件的逐边提取记录缺字段值。 246 合同 L170、258 要求证据件记录从两种载体各…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-176，01a235f6-0bec-7360-90d9-df73018d2eab，原件日期 2026-12-02 | 维持已闭 | 1e1ef89a2ac8 L220/0143815deb74。AD253.L311。D.L27895 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 首版「R176-02 · 待证件的来源行段有两处缺口。 一处在 inherited_closed_items。该件 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-176，01a235f6-0bec-7360-90d9-df73018d2eab，原件日期 2026-12-02 | 维持已闭 | 1e1ef89a2ac8 L222/b20f3387abd8。AD253.L312。D.L27896 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 首版「R179-01 主件承接了三项历史待证，缺逐项标识。 正文 L226 写“负值转换、负右移与活动工具链边界沿原…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-179，01a26870-5035-7441-af14-55ae2a1d0aa5，原件日期 2026-12-12 | 维持已闭 | ee2b7f4f92fc L193/27b00f6dd0ab。AD253.L313。D.L27897 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 首版「R179-02 证据件的来源头缺少实际解析的两份图。 证据件 L637 明列取数文件，L670、695、720…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-179，01a26870-5035-7441-af14-55ae2a1d0aa5，原件日期 2026-12-12 | 维持已闭 | ee2b7f4f92fc L195/9890ed8282d7。AD253.L314。D.L27898 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 首版「### R183-01 通用边的行起始偏移与专例边的行号，OPEN k.guard_zero.value_ex…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-183，01a2691e-6c7a-7d21-86ba-63306ad785cd，原件日期 2026-12-12 | 维持已闭 | bb6bf400ba90 L195–197/47c4e5449bd0。AD253.L315。D.L27899 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 首版「R184-01，OPEN。 主件 L298–304 的末列和事实件 terminal_FG_BG_initia…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-184，01a26957-05e2-7752-aa6c-a0ec6fb35144，原件日期 2026-12-12 | 维持已闭 | ac29315d3aa9 L228/ba8038c65042。AD253.L316。D.L27900 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 首版「R184-02，OPEN。 主件 L311 明说每个字形两色都写入。两图 t07.last_owner.con…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-184，01a26957-05e2-7752-aa6c-a0ec6fb35144，原件日期 2026-12-12 | 维持已闭 | ac29315d3aa9 L238/309ba8d25122。AD253.L317。D.L27901 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 首版「### R185-01 消费主表和证据摘录的两件缺少原位版本，OPEN 255 L315 要求每项输入在实际消…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-185，01a26983-53ab-7113-8fae-b3f743afd342，原件日期 2026-12-12 | 维持已闭 | 8a9405be31cf L262–264/103667144fc6。AD253.L318。D.L27902 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 首版「### R186-01 证据正文取数段缺少主表版本入口，OPEN 合同 L330 要求在证据头部和实际读数段各…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-186，01a269b1-a947-7551-be95-1f7eb7f950cd，原件日期 2026-12-12 | 维持已闭 | 0887d2907f15 L308–310/3828d51bb025。AD253.L319。D.L27903 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 首版「### R186-02 索引所列原行未覆盖其声明的三处导航，OPEN 索引 L438–458 的 M186 记…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-186，01a269b1-a947-7551-be95-1f7eb7f950cd，原件日期 2026-12-12 | 维持已闭 | 0887d2907f15 L314–316/93f95bc5d0b8。AD253.L320。D.L27904 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 首版「### R187-01 两张维护表的事实件原行 合同 L302 要求在主件相应表旁登记原行。主件 L308 给…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-187，01a269e0-a7dd-7bf1-a386-f262c0cb1e1b，原件日期 2026-12-12 | 维持已闭 | 831878d0be43 L206–208/0dee064b8889。AD253.L321。D.L27905 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 首版「R188-01 OPEN。证据件与索引遗漏图证据键表的取数行。 两件分别报告“未解证据键”为零。25 条边有 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | 维持已闭 | 476080339aea L251/340d89fd0581。AD253.L322。D.L27906 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 首版「R188-02 OPEN。两份历史来源的版本记录有值，读账漏列了提供这些值的原行。 本批延期件 L396–41…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | 维持已闭 | 476080339aea L255/5fbc4cbd9cff。AD253.L323。D.L27907 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 首版「R188-03 OPEN。三条历史签闭把当时的判闭检查放在重开栏。 本批延期件 L340、350、360 延续…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | 维持已闭 | 476080339aea L259/399550f4bbdc。AD253.L324。D.L27908 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 首版「R190-01 OPEN。事实件的原字表示在两种实际读取器间有差异。 PyYAML 6.0.3 将 G02、G…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | 维持已闭 | fd514e880535 L239/35c0d1313273。AD253.L325。D.L27909 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 首版「R190-02 OPEN。证据键 C_ID 的用途把调用写为“三个参数”。 实际语句的四个实参按序为 dev、…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | 维持已闭 | fd514e880535 L243/ee80a424f084。AD253.L326。D.L27910 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 首版「R190-03 OPEN。索引的两项具名取数区间缺少所称数据。 第一项在索引 L94–95 将“六件规格、独审…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | 维持已闭 | fd514e880535 L247/770699ad6b2a。AD253.L327。D.L27911 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 首版「R191-01 OPEN。本批索引对双图版本的取数入口缺失版本行。 MANIFEST.md L184 的来源登…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-191，01a26f2c-6447-7380-8146-0994b018ce37，原件日期 2026-12-13 | 维持已闭 | 5390b44ae1b7 L263/a8f5ccd426d9。AD253.L328。D.L27912 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 首版「R191-02 OPEN。本批事实件把七个不同源码区间的用途登记为同一组数据。 facts-and-bound…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-191，01a26f2c-6447-7380-8146-0994b018ce37，原件日期 2026-12-13 | 维持已闭 | 5390b44ae1b7 L267/1408b3e48fef。AD253.L329。D.L27913 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 首版「R192-01 OPEN。索引把四条具体取数用途登记到单行标题、输入或部分计数。 本席分别从 input_ve…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-192，01a26f69-5f9c-7860-a97c-b8207344094a，原件日期 2026-12-13 | 维持已闭 | 6187c9b07a86 L268/aab82aa92b57。AD253.L330。D.L27914 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 首版「R192-02 OPEN。作者的正文链接复核少计了证据 L1498 的第二个链接。 作者冻结自检短摘要为 cf…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-192，01a26f69-5f9c-7860-a97c-b8207344094a，原件日期 2026-12-13 | 维持已闭 | 6187c9b07a86 L279/06f0c3cdbc7f。AD253.L331。D.L27915 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 首版「R193-01 OPEN。 全 ID 为 CORE-KERNEL-ATA-FLUSH-CAPABILITY-1…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-193，01a26f9d-59ae-7452-b80a-e823c05e2214，原件日期 2026-12-13 | 维持已闭 | 9fd9d54f51f3 L264/6eddc732473b。AD253.L332。D.L27916 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 首版「R194-01 OPEN。 完整 ID 为 CORE-KERNEL-ATA-PROTOCOL-CLASSIFI…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-194，01a26fcd-55f3-7f20-8346-2abc908003e7，原件日期 2026-12-13 | 维持已闭 | 8ee2bf4e7572 L255/0aceca4ee197。AD253.L333。D.L27917 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 首版「R194-02 OPEN。 完整 ID 为 CORE-KERNEL-ATA-PROTOCOL-CLASSIFI…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-194，01a26fcd-55f3-7f20-8346-2abc908003e7，原件日期 2026-12-13 | 维持已闭 | 8ee2bf4e7572 L259/ae2d3adaa11c。AD253.L334。D.L27918 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 首版「CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 OP…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-195，01a27003-8a57-7c43-a6d6-c8528b55a03d，原件日期 2026-12-13 | 维持已闭 | caebeb9420c1 L294/c619a0a8b31a。AD253.L335。D.L27919 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 首版「CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 OP…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-195，01a27003-8a57-7c43-a6d6-c8528b55a03d，原件日期 2026-12-13 | 维持已闭 | caebeb9420c1 L306/4eea4d1e264f。AD253.L336。D.L27920 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 首版「CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 OPEN…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | 维持已闭 | 5b549d906a7a L289/7a151b149eee。AD253.L337。D.L27921 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 首版「CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 OPEN…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | 维持已闭 | 5b549d906a7a L313/5f0f6d86a26b。AD253.L338。D.L27922 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 首版「CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 OPEN…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | 维持已闭 | 5b549d906a7a L315/8534fba0b001。AD253.L339。D.L27923 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 首版「CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 OPEN。六件的阶…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb L228/b02dc2a4692c。AD253.L340。D.L27924 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 首版「CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 OPEN。索引三笔…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb L230/9828cfdc55eb。AD253.L341。D.L27925 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 首版「CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 OPEN。两笔本轮…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb L232/4e27f3507e26。AD253.L342。D.L27926 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 首版「CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 OPEN。索引第 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb L234/446f578ce899。AD253.L343。D.L27927 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 首版「CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 OPEN。U197…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb L236/e3d3042929af。AD253.L344。D.L27928 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 首版「CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 OPEN。主表首段的类…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | 维持已闭 | 5777d7682374 L266/5fc3247752f4。AD253.L345。D.L27929 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 首版「CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 OPEN。事实件 B …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | 维持已闭 | 5777d7682374 L268/556d6ecfc2ee。AD253.L346。D.L27930 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 首版「CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 OPEN。索引所报 1…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | 维持已闭 | 5777d7682374 L270/962c9803f48a。AD253.L347。D.L27931 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 首版「CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 OPEN。四件对 li…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | 维持已闭 | 5777d7682374 L272/368d6258130e。AD253.L348。D.L27932 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 首版「CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 OPEN。六件的两种 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9 L251/19fc0df4c88a。AD253.L349。D.L27933 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 首版「CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 OPEN。索引的合同授…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9 L253/4bedbf211227。AD253.L350。D.L27934 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 首版「CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 OPEN。索引首次 G…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9 L255/d36c5c539f34。AD253.L351。D.L27935 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 首版「CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 OPEN。索引的延期明…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9 L257/4a9f6234642b。AD253.L352。D.L27936 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 首版「CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 OPEN。主表和延期件…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9 L259/c384d04ec58e。AD253.L353。D.L27937 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 首版「CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 OPEN。两路槽位的字段…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | 维持已闭 | d2e3f4811b40 L233/d9d6df141e07。AD253.L354。D.L27938 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 首版「CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 OPEN。索引实测 P6…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | 维持已闭 | d2e3f4811b40 L235/705bfad82f4c。AD253.L355。D.L27939 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 首版「CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 OPEN。作者实读账的原…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | 维持已闭 | d2e3f4811b40 L237/63295df35f57。AD253.L356。D.L27940 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 首版「CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 OPEN。Q1、Q2 说…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | 维持已闭 | d2e3f4811b40 L239/f7e70c22ec6f。AD253.L357。D.L27941 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 首版「1. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 OPEN。 事实 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54 L231/57aae903829b。AD253.L358。D.L27942 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 首版「2. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 OPEN。 主表 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54 L232/d7aacfdbccdd。AD253.L359。D.L27943 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 首版「3. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 OPEN。 索引 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54 L233/e875bbd4dd30。AD253.L360。D.L27944 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 首版「4. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 OPEN。 主表 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54 L234/79b10483344c。AD253.L361。D.L27945 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 首版「5. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 OPEN。 事实的…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54 L235/be9e03c2b5d6。AD253.L362。D.L27946 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 首版「1. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 OPEN。 成…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | 维持已闭 | 76ec37945991 L264/4b134f3834d2。AD253.L363。D.L27947 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 首版「2. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 OPEN。 索…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | 维持已闭 | 76ec37945991 L265/6af74244276b。AD253.L364。D.L27948 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 首版「3. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 OPEN。 D…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | 维持已闭 | 76ec37945991 L266/e04a468f53a0。AD253.L365。D.L27949 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 首版「1. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 OPEN。 F2…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45 L265/b33eaca2c8a9。AD253.L366。D.L27950 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 首版「2. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 OPEN。 索引…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45 L266/cb4debd6c601。AD253.L367。D.L27951 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 首版「3. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 OPEN。 I2…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45 L267/af2795739b19。AD253.L368。D.L27952 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 首版「4. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 OPEN。 D2…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45 L268/67becfce931b。AD253.L369。D.L27953 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 首版「5. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 OPEN。 主表…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45 L269/a67025239f9b。AD253.L370。D.L27954 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 首版「CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 OPEN，签署人 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-204，01a2788d-d435-7351-be26-848a5491338e，原件日期 2026-12-15 | 维持已闭 | 53e9f690119e L207/c90f6cc0bd63。AD253.L371。D.L27955 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 首版「CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 OPEN。275 L36…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-205，01a278cd-8f9a-7543-be37-4a50658e4211，2026-12-15T16:44:53+08:00 | 维持已闭 | ab7c231e3cc5 L285/fc8014fa84b9。AD253.L372。D.L27956 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 首版「CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 OPEN。D205 L4…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-205，01a278cd-8f9a-7543-be37-4a50658e4211，2026-12-15T16:44:53+08:00 | 维持已闭 | ab7c231e3cc5 L303/5066e4cd8fba。AD253.L373。D.L27957 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-34，01a23590-9951-73b0-94e8-20bd5c556891，原件日期 2026-12-02 | 维持技术待证 | b1399c949365 L51–67/56456540ca82。AD253.L374。D.L27785（10字段，3判据） | 原门缺BCD 宏与常量编译、活动头和链接产物。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-34，01a23590-9951-73b0-94e8-20bd5c556891，原件日期 2026-12-02 | 维持技术待证 | b1399c949365 L68–82/4777fd42503f。AD253.L375。D.L27786（10字段，3判据） | 原门缺实际 RTC 采样及日历 BCD 模式。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-35，01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76，原件日期 2026-12-02 | 维持技术待证 | 3221fd6694e9 L527–546/f9ae19f9c959。AD253.L376。D.L27787（11字段，3判据） | 原门缺公历正秒换算与活动声明。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-35，01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76，原件日期 2026-12-02 | 维持技术待证 | 3221fd6694e9 L547–562/c29f337548a2。AD253.L377。D.L27788（10字段，3判据） | 原门缺年代时区、负秒与 RTC。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-36，01a235e6-b118-7e41-bbda-3a254d9d0298，原件日期 2026-12-02 | 维持技术待证 | bebc77514916 L474–493/81d43d608ab2。AD253.L378。D.L27789（10字段，3判据） | 原门缺宽乘联合体表示。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-36，01a235e6-b118-7e41-bbda-3a254d9d0298，原件日期 2026-12-02 | 维持技术待证 | bebc77514916 L494–508/3cbbccd83692。AD253.L379。D.L27790（10字段，3判据） | 原门缺有符号宽乘缩放。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-37，01a23612-48c1-77f3-b65f-7003f448af23，原件日期 2026-12-02 | 维持技术待证 | b96fa017a84c L841–875/1adf4dc58399。AD253.L380。D.L27791（11字段，3判据） | 原门缺活动整数取整宏和 ABI。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-37，01a23612-48c1-77f3-b65f-7003f448af23，原件日期 2026-12-02 | 维持技术待证 | b96fa017a84c L876–898/9202cfcf5af9。AD253.L381。D.L27792（11字段，3判据） | 原门缺零/负值及带副作用的取整实参。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:178:U178-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | 维持技术待证 | 44222d7c168a L472–506/588cf47ee207。AD253.L382。D.L27793（12字段，3判据） | 原门缺旋转和整型声明环境。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:178:U178-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | 维持技术待证 | 44222d7c168a L507–540/a8b895ad6c59。AD253.L383。D.L27794（12字段，3判据） | 原门缺超范围的无符号到有符号转换。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:178:U178-03 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | 维持技术待证 | 44222d7c168a L541–569/8cabcfcb68b4。AD253.L384。D.L27795（12字段，3判据） | 原门缺负有符号值右移。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:178:U178-04 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | 维持技术待证 | 44222d7c168a L570–602/8660d3953c3f。AD253.L385。D.L27796（12字段，3判据） | 原门缺旋转的题外实参与求值。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:179:U179-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-39，01a2685f-f88e-7f10-aaee-c57338b7867a，原件日期 2026-12-12 | 维持技术待证 | 6ffe327fdab7 L733–773/b693c5f7f138。AD253.L386。D.L27797（11字段，3判据） | 原门缺GUID 定义、对象布局与活动工具链。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:179:U179-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-39，01a2685f-f88e-7f10-aaee-c57338b7867a，原件日期 2026-12-12 | 维持技术待证 | 6ffe327fdab7 L774–814/731c3e534b2f。AD253.L387。D.L27798（11字段，3判据） | 原门缺调用中的 GUID 高低字段及字节投影。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:180:U180-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-40，01a26888-461a-78c2-95af-461bf6baf941，原件日期 2026-12-12 | 维持技术待证 | 341c0ed276d6 L507–545/697552d90a76。AD253.L388。D.L27799（11字段，3判据） | 原门缺ELF 文件头结构与活动 ABI。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:180:U180-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-40，01a26888-461a-78c2-95af-461bf6baf941，原件日期 2026-12-12 | 维持技术待证 | 341c0ed276d6 L546–568/26e503ca2de4。AD253.L389。D.L27800（11字段，3判据） | 原门缺ELF 符号和装载重定位。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:181:U181-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-41，01a268ad-2a8f-7441-9297-72e9daa2e2fb，原件日期 2026-12-12 | 维持技术待证 | f604678d9ef1 L799–853/1ec50249dd4a。AD253.L390。D.L27801（12字段，3判据） | 原门缺设备号主次位域及 UAPI。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:181:U181-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-41，01a268ad-2a8f-7441-9297-72e9daa2e2fb，原件日期 2026-12-12 | 维持技术待证 | f604678d9ef1 L854–904/589d566503fe。AD253.L391。D.L27802（11字段，3判据） | 原门缺块设备登记、节点和分区扫描。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:182:U182-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-42，01a268e0-ba91-7372-9b1c-cea516557d67，原件日期 2026-12-12 | 维持技术待证 | 792c5000c8c5 L777–793/2b2c5cde6d76。AD253.L392。D.L27803（11字段，3判据） | 原门缺PCI 分类头和活动构建。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:182:U182-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-42，01a268e0-ba91-7372-9b1c-cea516557d67，原件日期 2026-12-12 | 维持技术待证 | 792c5000c8c5 L794–809/111b38787c92。AD253.L393。D.L27804（11字段，3判据） | 原门缺设备分类字段、类码取回及软件查询。可条件共用同一次同一 BDF 及配置功能身份。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:183:U183-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-43，01a2690d-4b78-7e51-9a1c-1844ed3d55d6，原件日期 2026-12-12 | 维持技术待证 | e6afac9fce0a L736–754/416366a97e86。AD253.L394。D.L27805（11字段，3判据） | 原门缺键盘码表、实际字符集。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:183:U183-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-43，01a2690d-4b78-7e51-9a1c-1844ed3d55d6，原件日期 2026-12-12 | 维持技术待证 | e6afac9fce0a L755–770/f4db8f7a5d4a。AD253.L395。D.L27806（11字段，3判据） | 原门缺键盘 IRQ 到用户复制。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:184:U184-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | 维持技术待证 | 2c5f2b3a0c4c L1088–1098/f067e1e05d03。AD253.L396。D.L27807（11字段，3判据） | 原门缺终端字形、字符布局。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:184:U184-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | 维持技术待证 | 2c5f2b3a0c4c L1099–1109/ecd7329838b4。AD253.L397。D.L27808（11字段，3判据） | 原门缺终端 IRQ 与实际投递。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:184:U184-03 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | 维持技术待证 | 2c5f2b3a0c4c L1110–1120/7955c3a7a7f2。AD253.L398。D.L27809（11字段，3判据） | 原门缺帧缓冲几何。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:185:U185-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-45，01a26972-8eed-7430-8f08-1902a363ba85，原件日期 2026-12-12 | 维持技术待证 | 3e453ef865ee L1869–1892/bcd81c7cf655。AD253.L399。D.L27810（11字段，3判据） | 原门缺错误号宏、符号与活动 ABI。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:185:U185-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-45，01a26972-8eed-7430-8f08-1902a363ba85，原件日期 2026-12-12 | 维持技术待证 | 3e453ef865ee L1893–1908/3e5c74b88cf8。AD253.L400。D.L27811（11字段，3判据） | 原门缺错误指针格式化。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:186:U186-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | 维持技术待证 | a920ec4d1014 L3733–3748/559cc037ee23。AD253.L401。D.L27812（11字段，3判据） | 原门缺位图补集的活动字长。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:186:U186-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | 维持技术待证 | a920ec4d1014 L3749–3764/742018361e7a。AD253.L402。D.L27813（11字段，3判据） | 原门缺内存补集的实际操作数。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:186:U186-03 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | 维持技术待证 | a920ec4d1014 L3765–3781/deff99067b86。AD253.L403。D.L27814（11字段，3判据） | 原门缺DEBUG 位操作清位。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:187:U187-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-47，01a269ce-f2df-7c91-9468-50acad4075a6，原件日期 2026-12-12 | 维持技术待证 | c7ec472fb901 L908–923/171c4102cb71。AD253.L404。D.L27815（11字段，3判据） | 原门缺FAT 别名校验的活动构建。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:187:U187-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-47，01a269ce-f2df-7c91-9468-50acad4075a6，原件日期 2026-12-12 | 维持技术待证 | c7ec472fb901 L924–939/7017848c1caf。AD253.L405。D.L27816（11字段，3判据） | 原门缺FAT 十一字节短名。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:188:U188-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-48，01a269f9-12ad-77a1-a5f2-760fbd8f70ce，原件日期 2026-12-12 | 维持技术待证 | 40460128d004 L930–940/61798bf7a2ff。AD253.L406。D.L27817（11字段，3判据） | 原门缺ATA 容量识别字的有效整数 ABI。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:188:U188-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-48，01a269f9-12ad-77a1-a5f2-760fbd8f70ce，原件日期 2026-12-12 | 维持技术待证 | 40460128d004 L941–951/52a8c694e7f2。AD253.L407。D.L27818（11字段，3判据） | 原门缺ATA 容量段写入 n_sectors。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:189:U189-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-49，01a26a28-8e2e-7493-beb3-447286623c4c，原件日期 2026-12-12 | 维持技术待证 | e8a607809191 L2126–2160/7d91989865cc。AD253.L408。D.L27819（11字段，3判据） | 原门缺ATA 命名的活动头及字符集。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:189:U189-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-49，01a26a28-8e2e-7493-beb3-447286623c4c，原件日期 2026-12-12 | 维持技术待证 | e8a607809191 L2161–2189/1bdccdb849c3。AD253.L409。D.L27820（11字段，3判据） | 原门缺ATA 设备名和复制结果。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:190:U190-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-50，01a26a51-9738-7491-aa06-ec0c749115fd，原件日期 2026-12-12 | 维持技术待证 | 06c13a4e7176 L913–928/cf4b5504dec9。AD253.L410。D.L27821（11字段，3判据） | 原门缺ATA 几何的活动宏及对象。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:190:U190-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-50，01a26a51-9738-7491-aa06-ec0c749115fd，原件日期 2026-12-12 | 维持技术待证 | 06c13a4e7176 L929–943/e1e5e305c849。AD253.L411。D.L27822（11字段，3判据） | 原门缺ATA 识别字与扇区几何。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:191:U191-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-51，01a26f16-0a61-70d0-9ed6-0d30e05884fa，原件日期 2026-12-13 | 维持技术待证 | bca848e9ff22 L1920–1936/b6d773508bb7。AD253.L412。D.L27823（11字段，3判据） | 原门缺ATA 多扇区能力位的编译体。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:191:U191-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-51，01a26f16-0a61-70d0-9ed6-0d30e05884fa，原件日期 2026-12-13 | 维持技术待证 | bca848e9ff22 L1937–1951/a0a4c1a9adc5。AD253.L413。D.L27824（11字段，3判据） | 原门缺ATA 多扇区配置和传输。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:192:U192-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-52，01a26f49-2347-79e3-813d-87c9c78b30a9，原件日期 2026-12-13 | 维持技术待证 | 5d728b2a17cd L3353–3399/61ecd11e0dca。AD253.L414。D.L27825（11字段，3判据） | 原门缺ATA taskfile 布局和宏。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:192:U192-02 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-52，01a26f49-2347-79e3-813d-87c9c78b30a9，原件日期 2026-12-13 | 维持技术待证 | 5d728b2a17cd L3400–3434/e9505acc85e7。AD253.L415。D.L27826（11字段，3判据） | 原门缺ATA taskfile HOB 和寄存器读数。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:193:U193-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-53，01a26f88-aeea-7cc2-85c2-c59ab2e87268，原件日期 2026-12-13 | 维持技术待证 | 6d5a42f56122 L266/a9a5c78a2bc6。AD253.L416。D.L27827（11字段，3判据） | 原门缺ATA 缓存刷新能力。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:194:U194-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-54，01a26fb9-7420-7490-866e-7b90cf8c630b，原件日期 2026-12-13 | 维持技术待证 | 1c334a46913b L315/68bcd3d05fbc。AD253.L417。D.L27828（11字段，3判据） | 原门缺ATA 协议分派。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:195:U195-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-55，01a26fe9-6bf9-7d92-a158-51e536c09183，原件日期 2026-12-13 | 维持技术待证 | 5609a30d6b6b L233/3ac724bd08d8。AD253.L418。D.L27829（11字段，3判据） | 原门缺ATA 诊断能力。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:196:U196-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-56，01a27445-b137-75a0-a88b-cd1e3ae3071f，原件日期 2026-12-14 | 维持技术待证 | c1f4a50dcee0 L175/93e9c6b2e554。AD253.L419。D.L27830（11字段，3判据） | 原门缺SATA 特性与已使能投影。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:197:U197-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-57，01a27475-ee0e-7131-aebf-272b13f24441，原件日期 2026-12-14 | 维持技术待证 | cc6afad68774 L252/44a31fb5f001。AD253.L420。D.L27831（12字段，3判据） | 原门缺ATA SCT 对 W206 的消费。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:198:U198-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-58，01a274a7-a466-7f91-8d6b-5bdc66e5a380，原件日期 2026-12-14 | 维持技术待证 | b726e21576be L418/9850985475bc。AD253.L421。D.L27832（14字段，5判据） | 原门缺ATA 三入口状态结果。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:199:U199-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-59，01a274e7-80ca-78b2-a8ea-6f411b9d54e3，原件日期 2026-12-14 | 维持技术待证 | e0e958f2f59d L170/48c16976fc83。AD253.L422。D.L27833（13字段，5判据） | 原门缺ATA 写缓存设置。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:200:U200-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-60，01a27523-af3f-7ed1-b8b8-14e800af2e46，原件日期 2026-12-14 | 维持技术待证 | 1e3cea1b4afd L166/cbcc3514c58f。AD253.L423。D.L27834（9字段，2判据） | 原门缺字符的大小写映射。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:201:U201-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-61，01a277b6-465d-7ee1-a10c-2bd05650a6b4，原件日期 2026-12-15 | 维持技术待证 | 98129d5da5ed L174/c6c452515dd3。AD253.L424。D.L27835（10字段，1判据） | 原门缺软件页阶与取整接口。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:202:U202-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-62，01a277f5-aa41-7012-ab6e-276e0d768b68，原件日期 2026-12-15 | 维持技术待证 | 477102a8ac40 L148/871cf9a129ed。AD253.L425。D.L27836（9字段，2判据） | 原门缺CPU 身份 CPUID 与品牌字。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:203:U203-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-63，01a27832-a013-7821-8521-1052a089b469，原件日期 2026-12-15 | 维持技术待证 | a057d8d960e4 L152/e3c29607255d。AD253.L426。D.L27837（11字段，3判据） | 原门缺CPU 缓存叶与页数。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:204:U204-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-64，01a27870-0ac7-79a3-8794-b1e008e5ce21，原件日期 2026-12-15 | 维持技术待证 | 37f4f7283f87 L158/84abf0e32ef0。AD253.L427。D.L27838（12字段，4判据） | 原门缺CPU 能力位图。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:205:U205-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-65，01a278b6-dda2-71e3-8d50-73e80e06f6b5，原件日期 2026-12-15 | 维持技术待证 | 8a36a195b4bd L167/e8652db29612。AD253.L428。D.L27839（12字段，4判据） | 原门缺VFS dentry 类型判定。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:206:U206-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-66，01a28c7b-1db8-7093-8c63-00b029d6a914，原件日期 2026-12-19 | 维持技术待证 | f0a53e9be8cc L683/7e915d0869d8。AD253.L429。D.L27840（12字段，3判据） | 原门缺文件系统类型登记链。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:207:U207-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-67，01a28cb6-a8a5-79d3-895b-1aea941b8084，原件日期 2026-12-19 | 维持技术待证 | b95a7b943914 L1209–1328/8ed20b9ab9c6。AD253.L430。D.L27841（10字段，3判据） | 原门缺超级块 statfs。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 首版「CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 · 两张文件系统类型表漏…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | 维持已闭 | f29e226b2445 L161/3bfd5f5acb41。AD253.L431。D.L27958 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 首版「CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 · 三例根模式赋值的前值…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | 维持已闭 | f29e226b2445 L165/01ddc03e3429。AD253.L432。D.L27959 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 首版「CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 · MANIFEST 的…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | 维持已闭 | f29e226b2445 L169/d92700f9962d。AD253.L433。D.L27960 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:208:U208-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-68，01a28cf3-e7d7-7a93-a9b3-5de613fba468，原件日期 2026-12-19 | 维持技术待证 | 00c3e397cfe8 L5841/dfd7258f4f33。AD253.L434。D.L27842（10字段，3判据） | 原门缺tmpfs 创建 inode。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 首版「CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 P7 的使用点漏掉…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | 维持已闭 | e3dbed8061ab L318/d05ef54bc05c。AD253.L435。D.L27961 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 首版「CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 两份图件的 F03…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | 维持已闭 | e3dbed8061ab L322/ca807cc7ce1c。AD253.L436。D.L27962 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 首版「CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 图的终点动作来源合…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | 维持已闭 | e3dbed8061ab L326/7992ece20ab8。AD253.L437。D.L27963 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:209:U209-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-69，01a28d37-e778-7fe1-a35d-e9b3a0a833b5，原件日期 2026-12-19 | 维持技术待证 | c1aa06f3db5c L1210/3e8e152ad43e。AD253.L438。D.L27843（9字段，2判据） | 原门缺目录游标。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 首版「CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 W01 的有…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-209，01a28d53-1a81-7ec0-bedc-baffdc73a40f，2026-12-19T16:23:01+08:00 | 维持已闭 | c851c1021562 L299/92561c08ad87。AD253.L439。D.L27964 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 首版「CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 部分逐案实到…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-209，01a28d53-1a81-7ec0-bedc-baffdc73a40f，2026-12-19T16:23:01+08:00 | 维持已闭 | c851c1021562 L303/76154929a59a。AD253.L440。D.L27965 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:210:U210-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-70，01a28d7b-3a98-7651-b460-9144f1e87139，原件日期 2026-12-19 | 维持技术待证 | 70ec23a6e021 L187/dc942d988a7c。AD253.L441。D.L27844（10字段，3判据） | 原门缺挂载树路径探测。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 首版「R210-01 · 链头、锚和首结点的取值出处。 A/B 全部 W/L/Y 共 29 轮的 probes[].…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | 维持已闭 | 5e5f8bf45a27 L297/62100499cb14。AD253.L442。D.L27966 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 首版「R210-02 · E5 把局部赋值计入函数返回。 两图在实际走 E5 时，action.returns 顺列…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | 维持已闭 | 5e5f8bf45a27 L301/bc979a4145b3。AD253.L443。D.L27967 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 首版「R210-03 · M、T 的直接消费点缺本件行证。 T L64 直接声明 Debug 分支使用 -DDEBU…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | 维持已闭 | 5e5f8bf45a27 L305/82257232c17f。AD253.L444。D.L27968 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:211:U211-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-71，01a28dbd-86f2-7950-9888-5d223099585b，原件日期 2026-12-19 | 维持技术待证 | 65bdd0f9361d L201/21e8c5561356。AD253.L445。D.L27845（10字段，2判据） | 原门缺devtmpfs 挂载上下文。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 首版「R211-01 自动变量的赋值与右值读取。 两份模型在五条实际赋值处只给 kind=read。FC L141 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | 维持已闭 | 435d601a7cec L258/a94f7b55a98a。AD253.L446。D.L27969 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 首版「R211-02 当批消费件的直接出处和可逆取数。 A211 和 B211 各自的 24 个版本清单都没有 EN…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | 维持已闭 | 435d601a7cec L262/1c7c6fb34f9a。AD253.L447。D.L27970 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 首版「R211-03 R205 两笔历史裁定的结论字面。 D211 L193、194 的 decision 都写“本…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | 维持已闭 | 435d601a7cec L266/e889ad3f8d62。AD253.L448。D.L27971 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:212:U212-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-72，01a28dea-be2f-7470-8a68-8d81fe301f45，原件日期 2026-12-19 | 维持技术待证 | 3c125777367a L505/619b032fd771。AD253.L449。D.L27846（11字段，3判据） | 原门缺块设备 inode 查找与登记。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 首版「R212-01 本批新增开放文档。 合同 E2/E7 要求 find_inode_fast 的实际返回分别落在…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | 维持已闭 | c65c97b5e1a8 L272/5e7eb91df8b1。AD253.L450。D.L27972 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 首版「R212-02 本批新增开放文档。 C01、C02、C03 都是合同直接调用。冻结 C 组的四个 call 行…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | 维持已闭 | c65c97b5e1a8 L287/7a8082bfae7c。AD253.L451。D.L27973 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 首版「R212-03 本批新增开放文档。 T212 L149 先列 i_ino、i_rdev、bd_dev，紧接着称…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | 维持已闭 | c65c97b5e1a8 L291/c977d8e5341c。AD253.L452。D.L27974 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:213:U213-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-73，01a28e1c-d423-7c00-af14-65f2901bced6，原件日期 2026-12-19 | 维持技术待证 | ec37b2660cd3 L1976/3bf4e4068767。AD253.L453。D.L27847（10字段，3判据） | 原门缺字符设备范围映射。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 首版「R213-01 本次新增开放文档。 W08 在 MAP L116 见 p=NULL，E2 从事件 13 负责至…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | 维持已闭 | 00e629e46a3a L264/2a996c00091b。AD253.L454。D.L27975 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 首版「R213-02 本次新增开放文档。 两图每一笔 write 都用了布尔 equal。S1 事件 17 的 P(…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | 维持已闭 | 00e629e46a3a L266/49438d40a6d0。AD253.L455。D.L27976 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 首版「R213-03 本次新增开放文档。 D L1976 的 U213-01 静态见证给两路 W01、W02、W04…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | 维持已闭 | 00e629e46a3a L268/28e11067c637。AD253.L456。D.L27977 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:214:U214-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-74，01a28e56-26c6-7781-b55a-d5eaf5d757d1，原件日期 2026-12-19 | 维持技术待证 | ab5082b86f47 L3200/7c7ff8eb5892。AD253.L457。D.L27848（10字段，3判据） | 原门缺软件 hlist 成员/迁移。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 首版「R214-01 本批新增开放文档。 T L1169、1170、1176、1177 把宏实参写成 READ_ON…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-214，01a28e76-6090-7291-be9b-20c05c4c1000，2026-12-19T21:41:16+08:00 | 维持已闭 | 37b5348b63c1 L262/1b30894f23d3。AD253.L458。D.L27978 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 首版「R214-02 本批新增开放文档。 C284 L970 要求 D 在静态见证只留部分步骤时提供 omitted…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-214，01a28e76-6090-7291-be9b-20c05c4c1000，2026-12-19T21:41:16+08:00 | 维持已闭 | 37b5348b63c1 L264/0835db67c110。AD253.L459。D.L27979 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:215:U215-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-75，01a28e9e-51c4-7ad3-951b-80f1fa028263，原件日期 2026-12-19 | 维持技术待证 | db74f81d30f9 L4917/694ff0864d25。AD253.L460。D.L27849（10字段，4判据） | 原门缺块设备容量视图与有条件扫描。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 首版「R215-01 本批新增开放文档。 两图把 IS_ERR_VALUE 的 macro_result 类型填 b…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | 维持已闭 | 10d0cab62e60 L301/f3d70f07312c。AD253.L461。D.L27980 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 首版「R215-02 本批新增开放文档。 T L350 把 dev_t 8388611、fmode_t 1 写成 C…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | 维持已闭 | 10d0cab62e60 L303/ca5c342c28a8。AD253.L462。D.L27981 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 首版「R215-03 本批新增开放文档。 旧 64 个技术 ID 已逐项重新打开。U197-01 的 D L4797…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | 维持已闭 | 10d0cab62e60 L305/df738465767f。AD253.L463。D.L27982 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 首版「R215-04 本批新增开放文档。 T L363 陈述当批已分别取案名、结果、十五个调用、十二个完整动作补正，…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | 维持已闭 | 10d0cab62e60 L307/036e46a32931。AD253.L464。D.L27983 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:216:U216-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-76，01a28f92-1e91-7df3-a458-69e8cd9f1aec，原件日期 2026-12-20 | 维持技术待证 | d4b4805b5cd6 L3735/f5251389869a。AD253.L465。D.L27850（11字段，4判据） | 原门缺软件队列区间移尾与出队。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 首版「CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 本批新增开放文档。S1…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-216，01a28fad-39db-7711-809f-7c671135caf1，2026-12-20T03:20:23+08:00 | 维持已闭 | fb4ade2a42e6 L280/1e7a30c90db5。AD253.L466。D.L27984 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 首版「CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 本批新增开放文档。C2…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-216，01a28fad-39db-7711-809f-7c671135caf1，2026-12-20T03:20:23+08:00 | 维持已闭 | fb4ade2a42e6 L282/b2f2c7ebb4de。AD253.L467。D.L27985 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:217:U217-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-77，01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf，2026-12-20T04:01:03+08:00 | 维持技术待证 | aac6ed240413 L117/7bfa733e546e。AD253.L468。D.L27851（14字段，4判据） | 原门缺八个通用头参数与扩展查询位置和结果。可条件共用同功能同次的 0x0e 原头和同一已到调用的配置长度结果。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 首版「R217-01 本批新增开放文档。 C287 L334 要求各件的实际用途有本件固定行窗。A217 的八案 E…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | 维持已闭 | 9f65da6ac127 L272/29fee60cecc9。AD253.L469。D.L27986 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 首版「R217-02 本批新增开放文档。 E217 L332 主张 I216 整件在 AD216 唯一嵌入，以 I2…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | 维持已闭 | 9f65da6ac127 L274/d5f59ce6774b。AD253.L470。D.L27987 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 首版「R217-03 本批新增开放文档。 C287 L330 要求 D 的两图六份静态见证按实际写明展示、定位及省略…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | 维持已闭 | 9f65da6ac127 L276/103cf0d73b21。AD253.L471。D.L27988 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:218:U218-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-78，01a2912e-1aac-7733-afd1-a1817ec2c166，2026-12-20T10:23:55+08:00 | 维持技术待证 | de0a3519c60a L461/4f0134a95f8c。AD253.L472。D.L27852（15字段，4判据） | 原门缺FAT 权限和属性。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 首版「R218-01 本批新增开放文档。 E218 L248、251 报告 216、217 各由原作者和 X16 两…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | 维持已闭 | 4efb1ded810c L293/6a3115fd872f。AD253.L473。D.L27989 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 首版「R218-02 本批新增开放文档。 M218 L265 落款上海 10:23:55，原行短摘要 00006d0…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | 维持已闭 | 4efb1ded810c L297/9ef82aeeafc4。AD253.L474。D.L27990 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 首版「R218-03 本批新增开放文档。 D218 L436 的 U211-01 条目可回开 OD211 L201 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | 维持已闭 | 4efb1ded810c L299/cfd32a3ebf4c。AD253.L475。D.L27991 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:219:U219-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-79，01a2916a-8273-7bd1-96cc-515c57a033bf，2026-12-20T11:24:18.411+08:00 | 维持技术待证 | 10f03c00a907 L469/c4fbd28055fc。AD253.L476。D.L27853（15字段，4判据） | 原门缺UID/GID 投影和比较。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 首版「R219-01 本批新增开放文档。 EXEC-79 交回单 public_summary（整单 SHA 短12…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | 维持已闭 | 4b8a76aaa23b L238/f6c6ad8a273f。AD253.L477。D.L27992 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 首版「R219-02 本批新增开放文档。 M219 L195 对整词查询作出“仅指 U L32”的断言，本件 L27…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | 维持已闭 | 4b8a76aaa23b L240/b02fcf1d181e。AD253.L478。D.L27993 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 首版「R219-03 本批新增开放文档。 M219 L206 把六件核回与交回实刻指向作者交回凭据。该单 L21、2…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | 维持已闭 | 4b8a76aaa23b L242/421ece9462c8。AD253.L479。D.L27994 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:220:U220-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-80，01a291a4-5121-7301-941f-41590d706d24，2026-12-20T12:31:17.520+08:00 | 维持技术待证 | b66fb134d84a L118/1f37f2fb67bd。AD253.L480。D.L27854（15字段，4判据） | 原门缺worker nice 优先级。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 首版「R220-01 本批新增开放文档。 T220 L66（2780d44f4fac）称“L705 先把格式传入 f…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | 维持已闭 | 0de5284423b3 L347/67516b299f9a。AD253.L481。D.L27995 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 首版「R220-02 本批新增开放文档。 D220 L38（c3df84e8d81c）的 old_proof_pre…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | 维持已闭 | 0de5284423b3 L349/7b1b5b105f54。AD253.L482。D.L27996 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 首版「R220-03 本批新增开放文档。 D220 L37（6358f908f24e）把 historical_ro…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | 维持已闭 | 0de5284423b3 L351/cc207fb15896。AD253.L483。D.L27997 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:221:U221-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-81，01a29312-a14a-72e3-9ca0-8627791b6056，2026-12-20T19:04:58.793+08:00 | 维持技术待证 | 9810123f7254 L302/f2f9f8742b97。AD253.L484。D.L27855（20字段，4判据） | 原门缺folio 页与跨度。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 首版「R221-01 本批新增开放文档。 两图 H1 在第四个 operation 把位号和地址登记为 enum p…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-221，01a29326-03e4-7ec2-8229-83337870442e，2026-12-20T19:23:54.406+08:00 | 维持已闭 | 2fd93f4a9be7 L338/54e4a67a5d8b。AD253.L485。D.L27998 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 首版「R221-02 本批新增开放文档。 冻结 D221 L302 的 /new_technical_gap/fir…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-221，01a29326-03e4-7ec2-8229-83337870442e，2026-12-20T19:23:54.406+08:00 | 维持已闭 | 2fd93f4a9be7 L344/1d77cc601441。AD253.L486。D.L27999 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:222:U222-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-82，01a29342-5f0e-78b1-b3d7-f4415bd96701，2026-12-20T19:55:19.464+08:00 | 维持技术待证 | bff88e261b48 L367/83d85f2133a7。AD253.L487。D.L27856（20字段，4判据） | 原门缺配置选择字、宽度与设备名显示消费。可条件共用同一域/BDF 及当次配置访问中的 devfn。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 首版「### R222-01 · C3 的实际来源混入注释导航 P L143–145 的三行均是行注释，使用域号和带…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-222，01a29356-b07e-7b93-a524-53bd4e871786，2026-12-20T20:17:57.450+08:00 | 维持已闭 | d5076b113920 L237–239/da571303de76。AD253.L488。D.L28000 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:223:U223-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-83，01a29372-96a7-74a2-855e-ebb2352adf91，2026-12-20T20:47:01.755+08:00 | 维持技术待证 | f87b6085b1a0 L395/7aa15f6b03a5。AD253.L489。D.L27857（22字段，4判据） | 原门缺待处理信号选择。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 首版「## R223-01 · 入口格的初值、局部类型与读字出处 293 要求把内层初始 int 0、两个原字及过滤…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-223，01a29388-0050-7c21-9f0f-dfa86ec67c02，2026-12-20T21:11:26.229+08:00 | 维持已闭 | 030112e58c5a L235–237/3238be2c1c4a。AD253.L490。D.L28001 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:224:U224-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-84，01a293a2-fa5b-78f0-974c-870a76ac0865，2026-12-20T21:36:28.016+08:00 | 维持技术待证 | 1031eea0aeac L416/6e3d503a5491。AD253.L491。D.L27858（22字段，4判据） | 原门缺FAT 短项簇号与长度。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 首版「R224-01（本席首登，OPEN）限于报告对前件已签时刻的出典。T L38 给出 D_frozen_at，T…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-224，01a293b4-afe2-7703-b02f-032955559976，2026-12-20T21:59:10.227+08:00 | 维持已闭 | f7e839029ad0 L316/aaef8157cfc4。AD253.L492。D.L28002 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:225:U225-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-85，01a293cd-2dde-72b1-b120-daf3a098d20e，2026-12-20T22:19:23.910+08:00 | 维持技术待证 | edd14796a535 L40/f7ae2f8afa7d。AD253.L493。D.L27859（22字段，4判据） | 原门缺信号掩码首字编辑。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 首版「## R225-01 · M、T 的 U225 实际登记出处 本批新增开放文档。 固定 exec edd147…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-225，01a293df-315e-7132-9b55-152343c92dfa，2026-12-20T22:46:44.195+08:00 | 维持已闭 | 189fa8eb9d48 L327–329/44f789e363f7。AD253.L494。D.L28003 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:226:U226-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-86，01a293fc-6e9b-7443-966d-da8e495a920c，2026-12-20T23:13:14.678+08:00 | 维持技术待证 | 24f58445072b L43/bc1f93b071ab。AD253.L495。D.L27860（22字段，4判据） | 原门缺工作池空闲阈值。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 首版「R226-01 · 两个首登引注把全文摘要配给了局部行窗。 M226 L63 与 T226 L121 均在本批…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-226，01a29411-bec4-7130-8899-755562716f67，2026-12-20T23:44:52.419+08:00 | 维持已闭 | f136ed264db4 L315/bb8cf887cee8。AD253.L496。D.L28004 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 首版「R226-02 · 历史签署索引的精确键解析为不同类型。 D226 L49 的 /original_sourc…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-226，01a29411-bec4-7130-8899-755562716f67，2026-12-20T23:44:52.419+08:00 | 维持已闭 | f136ed264db4 L325/143b8f31d06b。AD253.L497。D.L28005 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:227:U227-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-87，01a2942f-eed8-7cd1-a93d-402504678354，2026-12-21T00:11:30.993+08:00 | 维持技术待证 | 4e2486c25b41 L41/5a277a45ec9c。AD253.L498。D.L27861（20字段，4判据） | 原门缺E820 内存分区。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 首版「CORE-KERNEL-E820-MAP-LABELS-227::R227-01 开放。U227-01 的专题…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-227，01a29442-8771-7ca1-9855-47910cbf057e，2026-12-21T00:35:24.641+08:00 | 维持已闭 | 9f45df56fa73 L277–286/f13018491258。AD253.L499。D.L28006 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:228:U228-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-88，01a2945f-02de-7380-96ba-63797f59c4c8，2026-12-21T01:08:35.453+08:00 | 维持技术待证 | 653a77340578 L43/b6be043c02b3。AD253.L500。D.L27862（20字段，5判据） | 原门缺clocksource 差值与纳秒换算。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 首版「CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 · …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | 维持已闭 | 4ebd588472de L335/ccab1745561d。AD253.L501。D.L28007 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 首版「CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 · …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | 维持已闭 | 4ebd588472de L339/3f962ccb981c。AD253.L502。D.L28008 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 首版「CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 · …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | 维持已闭 | 4ebd588472de L341/f3b708bd47e0。AD253.L503。D.L28009 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:229:U229-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-89，01a29493-df40-7b93-a245-220a81502201，2026-12-21T02:05:11.210493+08:00 | 维持技术待证 | bbab61ed8fc5 L44/982ee9bada3a。AD253.L504。D.L27863（20字段，5判据） | 原门缺ktime 纳秒顺序。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 首版「本席首次登记 CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01，…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-229，01a294a7-a7c7-7360-a04a-958b422c9835，2026-12-21T02:25:53.957+08:00 | 维持已闭 | 4196f1a33f6c L375/4be5691ebe90。AD253.L505。D.L28010 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:230:U230-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-90，01a294c2-3080-7433-97fa-760762b0b96e，2026-12-21T02:51:28.323760+08:00 | 维持技术待证 | a17d072bca0f L43/7842da0ce81f。AD253.L506。D.L27864（20字段，5判据） | 原门缺FAT 目录游标。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 首版「本席首次登记 CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01。C300 L…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-230，01a294d0-e160-7513-9ed7-da2d0ee67d63，2026-12-21T03:08:36.961+08:00 | 维持已闭 | cc53830f3725 L132/ce9e909184f7。AD253.L507。D.L28011 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:231:U231-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-91，01a2afde-8106-77d0-bc93-a272e57ba1d5，2026-12-26T09:14:53.262042+08:00 | 维持技术待证 | 93e971b89b89 L44/4a1db84c7b3b。AD253.L508。D.L27865（20字段，5判据） | 原门缺inode 和超级块标志。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 首版「## R231-01 D231 三处历史图来源窗缺五格 D231 L408 的三个 /retained_his…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-231，01a2afef-fc1d-7303-889c-5a2e5740414a，2026-12-26T09:34:04.655+08:00 | 维持已闭 | eedaccd8a4c3 L133–135/57baea905937。AD253.L509。D.L28012 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:232:U232-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-92，01a2b00e-34ab-7e13-8a97-2e14298714f9，2026-12-26T10:06:28.313459+08:00 | 维持技术待证 | 96d61c257a5b L39/b68a07fa1147。AD253.L510。D.L27866（20字段，5判据） | 原门缺全套读写操作表、六参数及写分支。可条件共用同根同回调同一次实际读事件的输入与成功返回，且指向同一功能和位置。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 首版「## R232-01 的原笔与 100 个实际属性键 D232 L4120 的 /retained_histo…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-232，01a2b020-a6d0-7a31-8e63-39cfcc561dd4，2026-12-26T10:28:28.128+08:00 | 维持已闭 | 54addc3422bf L162–164/ce0667f3cd1a。AD253.L511。D.L28013 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 首版「## R232-02 的授权原句与首笔 C302 L433 明列“引用上段须切实质句及含尾指纹”。上段 L43…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-232，01a2b020-a6d0-7a31-8e63-39cfcc561dd4，2026-12-26T10:28:28.128+08:00 | 维持已闭 | 54addc3422bf L280–282/072c8fda31ca。AD253.L512。D.L28014 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:233:U233-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-93，01a2b03f-69ca-7831-80fd-d47814ffd893，2026-12-26T11:00:55.073221+08:00 | 维持技术待证 | 1887885a9b4a L460–480/3e204b809a49。AD253.L513。D.L27867（20字段，5判据） | 原门缺ATA 队列深度与软件标签。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 首版「## R233-01 首登与独立复现 D233 L332、333 将第 226、227 批的原关联分别指向 D…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-233，01a2b054-b787-7681-81ab-3d1056f227a6，2026-12-26T11:25:34.542+08:00 | 维持已闭 | 32f69d0dab5a L163–165/eb0daa5cfdde。AD253.L514。D.L28015 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:234:U234-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-94，01a2b072-6d4b-7f93-9377-9a12ebbeba23，2026-12-26T11:55:39.638757+08:00 | 维持技术待证 | 18df5fdb3297 L455–475/297e975d3efc。AD253.L515。D.L27868（20字段，5判据） | 原门缺扩展头、next、实际链上返回。可条件共用同功能同次访问来源。普通能力与扩展能力的偏移和遍历仍各自取证。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 首版「## R234-01 五个旧图格的前审行错位 D234.L423 的 /retained_closed/R23…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-234，01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0，2026-12-26T12:19:26.415+08:00 | 维持已闭 | 5921852b2a59 L159–161/cd7d52e3f634。AD253.L516。D.L28016 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:235:U235-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-95，01a2b0aa-f251-7f13-942b-d99dc2c13315，2026-12-26T12:58:37.533612+08:00 | 维持技术待证 | 86f1323a969d L465–485/eb5296da3e9c。AD253.L517。D.L27869（20字段，5判据） | 原门缺PCIe 链路能力、控制、状态、速度和宽度的采用。可条件共用同次可归属的端口功能身份和读来源。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:236:U236-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-96，01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00，2026-12-26T18:45:51.761595+08:00 | 维持技术待证 | 360b02f915bb L441–461/df6bdd331424。AD253.L518。D.L27870（20字段，5判据） | 原门缺BAR0–5、BAR2原字的地址与标志、高低配对及 ROM。可条件共用同功能的 0 型头字与可归属的配置快照。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 首版「## R236-01 D 的第 450 行出典缺项 D 的新技术门使用四个不同位置。D236.L459 的 /…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-236，01a2b203-d90b-73c1-b5e8-184a87518297，2026-12-26T19:19:16.089+08:00 | 维持已闭 | 1746af8b7482 L153–155/c8695fc94e83。AD253.L519。D.L28017 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:237:U237-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-97，01a2b226-d91e-7e12-a78e-161d168dae67，2026-12-26T19:50:16.641381+08:00 | 维持技术待证 | e355cab05900 L465–485/3ba99d4f6807。AD253.L520。D.L27871（20字段，5判据） | 原门缺桥 I/O、内存地址窗与转发消费者。可条件共用同一1型桥功能的身份和其同侧原始头字。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 首版「## R237-01 符号命中没有完整的本件单行出处 E237.L28 的 /consumption_inde…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-237，01a2b23d-9e86-71f3-b040-87aeb5fbc3d0，2026-12-26T20:23:10.660+08:00 | 维持已闭 | 5c0d1e365d34 L177–179/764bb8e008b8。AD253.L521。D.L28018 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 首版「## R237-02 U236-01 的判据索引与冻结位置 FIRST237.L5264 的 /first_c…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-237，01a2b23d-9e86-71f3-b040-87aeb5fbc3d0，2026-12-26T20:23:10.660+08:00 | 维持已闭 | 5c0d1e365d34 L209–211/7fc166ba3af2。AD253.L522。D.L28019 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:238:U238-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-98，01a2b263-b3d8-7ff0-8187-4702f0dd1a2d，2026-12-26T20:58:40.191626+08:00 | 维持技术待证 | 4d0667cc35aa L8252–8272/561780e99b54。AD253.L523。D.L27872（20字段，5判据） | 原门缺PMC、PMCSR、PME实际状态和消费者。可条件共用同一功能身份和观察来源。两个能力须各自定位。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:239:U239-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-99，01a2b2a5-35a5-77d3-b84c-e9d409838023，2026-12-26T22:13:13.491278+08:00 | 维持技术待证 | 543c9318f48f L880–900/3520b25f958c。AD253.L524。D.L27873（20字段，5判据） | 原门缺PCIe Device Capability/Control 的 MPS/MRRS 及实际采用。可条件共用同功能/端口的同次配置视图与访问来源。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01 | 首版「R239-01 · 原件 2ad44456e4cf。A239.L25、B239.L25 均把限定 ID MyO…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-239，01a2b2bf-6693-7d20-8b71-b98ad239c7ac，2026-12-26T22:44:57.831098+08:00 | 维持已闭 | 66a504e80238 L163/e57bd06da93d。AD253.L525。D.L28020 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02 | 首版「R239-02 · 原件 d1877042545e。C309.L152 要求对每一槽列出后签消费。E239.L…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-239，01a2b2bf-6693-7d20-8b71-b98ad239c7ac，2026-12-26T22:44:57.831098+08:00 | 维持已闭 | 66a504e80238 L167–169/f829f264a33b。AD253.L526。D.L28021 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:240:U240-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-100，01a2b2eb-6e12-7411-99e1-63f165ffdbac，2026-12-26T23:24:36.764624+08:00 | 维持技术待证 | d061f4e639bd L950–970/677afdf239e6。AD253.L527。D.L27874（20字段，5判据） | 原门缺PCIe 插槽能力、在位/指示字段与实际采用。可条件共用若同一功能是被记录的桥端口，共用配置快照和头型。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:241:U241-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-101，01a2b5dd-f094-7cb2-a7c6-f4b6d058f47d，2026-12-27T13:09:41.582692+08:00 | 维持技术待证 | 3dbc6507b24f L937–957/627b27fbe2c7。AD253.L528。D.L27875（20字段，5判据） | 原门缺预算数据选择、值与实际功耗预算消费者。可条件共用同功能同次的快照和可归属来源。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01 | 首版「R241-01 签 OPEN。 上海 2026-12-27T13:37:52.853344+08:00，首退原…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-241，01a2b5fa-316f-70d1-8cc0-061cea8dc10a，2026-12-27T13:53:39.967838+08:00 | 维持已闭 | 552830d984fc L164/6d65b85ab3a3。AD253.L529。D.L28022 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02 | 首版「R241-02 签 OPEN。 上海 2026-12-27T13:47:22.852370+08:00，首退原…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-241，01a2b5fa-316f-70d1-8cc0-061cea8dc10a，2026-12-27T13:53:39.967838+08:00 | 维持已闭 | 552830d984fc L184/a527c6dad99b。AD253.L530。D.L28023 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:242:U242-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-102，01a2b626-4a23-7f73-85c6-e1a08bb4b93e，2026-12-27T14:37:12.645596+08:00 | 维持技术待证 | 5df11af3e106 L887–907/570d4abb6335。AD253.L531。D.L27876（20字段，5判据） | 原门缺FAT FSInfo 扫描与分配。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01 | 首版「R242-01 OPEN。 M.L499–505 原窗 7d9b6c799d51，M.L501–503 原行 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-242，01a2b649-8c17-7002-baba-86b5e82018f4，2026-12-27T15:21:24.560323+08:00 | 维持已闭 | 06253f424db5 L230/c6c664524fb8。AD253.L532。D.L28024 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:243:U243-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-103，01a2b676-c112-7bb0-9b8d-e752b02c0a46，2026-12-27T15:59:36.399239+08:00 | 维持技术待证 | 248f7d64c185 L954–974/2258f5677dab。AD253.L533。D.L27877（20字段，5判据） | 原门缺MSI/MSI-X 布局、控制位、表与 PBA 的 BIR/向量和消费者。可条件共用同一次同一功能的身份、访问来源及同侧头字。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01 | 首版「## 本席首退 R243-01 与 D00-243 R243-01 在本席原生轮首次登记于 2026-12-2…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-243，01a2b695-bf7d-77a1-b86c-208bd2eac294，2026-12-27T16:41:46.210754+08:00 | 维持已闭 | 041d0332cc3b L229–231/0b2c3de738df。AD253.L534。D.L28025 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:244:U244-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-104，01a2b6c2-286b-78e2-b766-5aea96113753，2026-12-27T17:19:14.366661+08:00 | 维持技术待证 | 2e03e7f85cb8 L1025–1045/1e824de5c4f6。AD253.L535。D.L27878（20字段，5判据） | 原门缺错误上报能力位、使能和根控制的独立实际取数。可条件共用同一桥功能的端口角色、配置快照来源。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01 | 首版「R244-01 OPEN，正式文档首退。 D244.L1047（含尾 5e38ef5bd1cd）的 /firs…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-244，01a2b6e2-89e8-79c1-837a-4b1c26d9ac98，2026-12-27T18:10:19.919866+08:00 | 维持已闭 | 4909d7899add L255/aa24ef05ade7。AD253.L536。D.L28026 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:245:U245-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-105，01a2b717-2832-70b0-853d-176c536013ec，2026-12-27T18:50:54.359942+08:00 | 维持技术待证 | 65de55f7a5ef L586–606/3c5aa8b4f6e9。AD253.L537。D.L27879（20字段，5判据） | 原门缺链路另一端身份、链路状态与 CLKREQ/ASPM 实际采用。可条件共用同一次桥端口身份及相同配置来源。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-01 | 首版「R245-01 OPEN。 首签 2026-12-27T19:26:18.287257+08:00，首退值签 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:26:18.287257+08:00 | 维持已闭 | 05c34fc66ec7 L222/85dc8282f7fb。AD253.L538。D.L28027 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-02 | 首版「R245-02 OPEN。 首签 2026-12-27T19:28:04.538877+08:00，首退值签 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:28:04.538877+08:00 | 维持已闭 | 05c34fc66ec7 L223/7a9b984d61a6。AD253.L539。D.L28028 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-03 | 首版「R245-03 OPEN。 首签 2026-12-27T19:31:40.621903+08:00，首退值签 …」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:31:40.621903+08:00 | 维持已闭 | 05c34fc66ec7 L224/dab6a9e5ef19。AD253.L540。D.L28029 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:246:U246-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-106，01a2b764-20b1-7943-989e-10bb71f28c02，2026-12-27T20:16:04.779651+08:00 | 维持技术待证 | ac55374e0122 L47/64864d339d21。AD253.L541。D.L27880（15字段，5判据） | 原门缺LTR/L1.2 各自能力字、阈值、时序单位和实际采用。可条件共用同次同端口功能及相同配置来源。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246::R246-01 | 首版「R246-01 OPEN，公开 D 件登记本机封存路径。 D.L12 / 5ba38ef7250b 的 sou…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-246，01a2b782-6621-7d71-a196-566d105685f5，01a2b782-7516-7d72-9a5f-68df69063bcb，2026-12-27T20:52:44.829711+08:00 | 维持已闭 | 69bb35cdb2b7 L283/bc610a471189。AD253.L542。D.L28030 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:247:U247-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-107，01a2b7af-860a-73c1-9329-14e0f02293ca，01a2b7af-959c-7213-9462-6988be66937b，2026-12-27T21:43:23.044183+08:00 | 维持技术待证 | 2d007caa6834 L6519/ef91fd978f03。AD253.L543。D.L27881（19字段，4判据） | 原门缺FAT 目录短项时间字段。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247::R247-01 | 首版「R247-01 OPEN。 Q27 的源 Blob 9b834043d7c7，L199–203 的 116 字…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-247，01a2b7d9-6e9d-79d1-87ef-4b9ad6dafbe8，01a2b7d9-8263-7621-82b5-42431cdf3f6c，2026-12-27T22:34:41.782164+08:00。本席 57a2a9549ea0，2026-12-28 01:48:42.779080 | 维持已闭 | 2d92b602ff1a L187/2ff5edd4f2aa。AD253.L544。D.L28031 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:248:U248-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-108，01a2b812-54cd-7193-ab70-66a65bbf1760，01a2b812-661c-7233-843f-3c583c3c044e，2026-12-27T23:31:33.282161+08:00 | 维持技术待证 | 773ea4f31cef L1767–2534/d3e6558f2a8a。AD253.L545。D.L27882（22字段，4判据） | 原门缺PCIe VC 读取序列、资源映射和协商采用。可条件共用同功能同观察时点和相同的配置来源。本次仍缺254采用，同次物证不足以互相判闭。 |
| MyOS2:249:U249-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-109，01a2b86e-3da8-7441-830b-24441adb3fbe，01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e，2026-12-28 01:09:11.910906 | 维持技术待证 | bd9bffee224a L5488–5650/ecc9db97111c。AD253.L546。D.L27883（21字段，4判据） | 原门缺Resizable BAR 槽的容量掩码、重配置与资源实际采用。可条件共用同功能的 0 型头原字和同次配置视图。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249::R249-01 | 首版「E249 的 source_quote_index 对 A、B 都把五类已实际用到的来源记入 unused。最…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-249，01a2b891-fce8-7260-ad8e-5d2e3aaf710e，01a2b892-0ad2-7fe2-9db6-731104387aab，2026-12-28 01:57:29.945274。本席 4f98739e763e | 维持已闭 | f21383539878 L234/e7dcda3227ee。AD253.L547。D.L28032 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:250:U250-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-110，01a2ba21-d988-7300-a515-9cca04aa7079，01a2ba21-e1d0-7582-bf0f-d994efa536c0，2026-12-28T09:03:22.439819+08:00 | 维持技术待证 | 9bb78cf23db5 L914–1017/fe2b1ad7e49f。AD253.L548。D.L27884（21字段，4判据） | 原门缺SR-IOV PF/VF 身份、VF 路由、页掩码及枚举采用。可条件共用同一次同一 PF 的功能、标准头和配置来源。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250::R250-01 | 首版「R250-01 历史技术门的字段原窗跨入下一键。 本席从 76 份首次技术原件重开 99 个根、351 项有序…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-250，01a2ba47-7cf9-7d00-b30b-327d31eb187f，01a2ba47-85e4-74b2-8a97-a166d6c33eb2，2026-12-28T09:54:11.852378+08:00 | 维持已闭 | 91e36d796a73 L286/cba1f514e5ed。AD253.L549。D.L28033 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250::R250-02 | 首版「R250-02 B 的依赖来源键采用了另一张图的地址。 C320.L113 要求辅助依赖在本格给出输入端点、次…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-250，01a2ba47-7cf9-7d00-b30b-327d31eb187f，01a2ba47-85e4-74b2-8a97-a166d6c33eb2，2026-12-28T09:54:23.521143+08:00 | 维持已闭 | 91e36d796a73 L330/e688fbfd9e69。AD253.L550。D.L28034 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:251:U251-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-111，01a2bf28-bd26-7de2-a86e-649e68273210，01a2bf28-c8af-7863-8c09-f54f07576d11，2026-12-29T08:28:28.539768+08:00 | 维持技术待证 | da8485a61841 L573–2022/96e3cef4a816。AD253.L551。D.L27885（22字段，4判据） | 原门缺GPT 所选项和真实区间登记。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-GPT-ENTRY-EXTENTS-251::R251-01 | 首版「R251-01 OPEN。C321.L411 要求按旧具名原件重建签名，并用原键定位历史整节点。D、E 把24…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-251，01a2bf44-b903-75e0-b07b-3501005100e5，01a2bf44-c167-7c52-a6da-8b9570c484dc，2026-12-29T09:04:54.616576+08:00 | 维持已闭 | 23427e714412 L319/9a98ea3aeb46。AD253.L552。D.L28035 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| CORE-KERNEL-GPT-ENTRY-EXTENTS-251::R251-02 | 首版「R251-02 OPEN。D251.L4737（679755274c3b）的六列账为 R246-01 登记首次…」。253已闭 | MYOS2-LEAD-002-CODEX-REVIEW-251，01a2bf44-b903-75e0-b07b-3501005100e5，01a2bf44-c167-7c52-a6da-8b9570c484dc，2026-12-29T09:04:58.358472+08:00 | 维持已闭 | 23427e714412 L335/a8d137294d25。AD253.L553。D.L28036 | 核回首诊原窗及前判。历史首诊字段在本期R254-01单列，原已闭处置维持。 |
| MyOS2:252:U252-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-112，01a2bf6d-2caf-76e0-b8ed-8b9642bce006，01a2bf6d-35b1-7ac3-9a34-37c5e7d22c53，2026-12-29T09:40:55.564846+08:00 | 维持技术待证 | 89d77ef909b3 L420–444/8a931d876be0。AD253.L554。D.L27886（24字段，4判据） | 原门缺FAT BPB 副本和七字段、helper 返回、几何写入及采用。证据题域独立。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-FAT-BPB-GEOMETRY-252::R252-01 | 首版「R252-01 OPEN。 C322.L456 要求逐笔回源并用精确短键代替传抄上代整份索引，L472 要求给…」。253续开 | MYOS2-LEAD-002-CODEX-REVIEW-252，01a2bf82-c712-76a2-9146-502bb145d27e，01a2bf82-d094-7aa3-a901-fcc085e29c3b，2026-12-29T10:08:04.226268+08:00 | 本期签闭 | 2c9f6ef2068c L322–329/8a0329567c95。AD253.L555。D.L28037 | 两个旧块在251、252各一份原证。逐条解开8364条用途，核375版、18354窗。M、D、E直接有据。E仅比四件，M比此前五件，本席核六件，原块与跨件成员重载均为零。 |
| CORE-KERNEL-FAT-BPB-GEOMETRY-252::R252-02 | 首版「R252-02 OPEN。 C322.L117、231–253、468–472 要求把源码实际操作、取到的模型…」。253续开 | MYOS2-LEAD-002-CODEX-REVIEW-252，01a2bf82-c712-76a2-9146-502bb145d27e，01a2bf82-d094-7aa3-a901-fcc085e29c3b，2026-12-29T10:08:06.531917+08:00 | 本期签闭 | 2c9f6ef2068c L331–339/5cb74a139399。AD253.L556。D.L28038 | 从旧图实格回取1980条投影，重开40处 true 及D253/E253两份 false。253的72条E02类型关联、72条原E03及492条原读序均可展开。254的2016条来源关联与冻结原格相合。 |
| MyOS2:253:U253-01 | 首版技术缺口。253具名复核后待证 | MYOS2-LEAD-002-CODEX-EXEC-113，01a2bfa4-5209-7821-9da1-dd9f1b2a574a，01a2bfa4-5e18-70d0-b9dd-f511d4051d41，2026-12-29T10:53:10.926648+08:00 | 维持技术待证 | fdcd684858e9 L1554/7e96d57e4d9a。AD253.L557。D.L27887（25字段，4判据） | 原门缺普通头 +0x18–1b、真实上游与目标总线及区间消费者。可条件共用同一功能同次标准头原字、视图与读来源，可与1型桥身份关联。本次仍缺254采用，同次物证不足以互相判闭。 |
| CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253::R253-01 | 首版「R253-01 首次文档退项，OPEN。 D 的四个 inputs_read 项把外层发表版和路径与内嵌原稿的…」。253首退 | MYOS2-LEAD-002-CODEX-REVIEW-253，01a2bfbe-aceb-73e3-a278-c9638e0be97b，01a2bfbe-ea92-7091-979f-65bb429c8aac，2026-12-29T11:32:25.749971+08:00 | 续开 | e0837647b02d L238–247/3fe2e8134048。AD253.L558。D.L28039 | 四处发表对象与21个内外统计引用均已核正。D254对I253集合原序的次级引用仍指AD253.L248的单换行，原序在L247。D.inputs_read第13项的第259个消费同步引用了空行。 |
| MyOS2:254:U254-01 | 254作者全比并逐门核103个原门后首次签署 | MYOS2-LEAD-002-CODEX-EXEC-114，01a2bff4-3ca3-7f40-bbbd-2e393477d9e2，01a2bff4-4aaf-7a73-8be8-a7d1271bf714，2026-12-29T12:11:13.261406+08:00 | 新增技术待证 | D.L27430，首笔343b186ec674。原样96/50/46/50 | 须于Owner指定范围取得能关联到同功能同次的能力头、定位、读原字与返回、选用及实际消费者。源码给值与真实采用仍各自有界。 |
| CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254::R254-01 | 作者冻结 D00-254=[]，本席首次具名登记 | MYOS2-LEAD-002-CODEX-REVIEW-254，01a2c009-d2bb-7452-aa65-ddc174e5cb61，01a2c009-dbe9-7543-9e3f-59e84d429839，2026-12-29T12:37:29.627138+08:00 | 首退 OPEN | D.L27889–28039。首版与AD253逐笔比对。本席签 65c32673e911 | D 的151项文档历史中，148个 first_status 与后次履历开头相同。R181-01、R251-01、R251-02 的首版均明载OPEN，对应字段却写维持已闭或本期单签闭合。首诊与后判需按原签分别登记。 |
| CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254::R254-02 | 作者冻结 D00-254=[]，本席首次具名登记 | MYOS2-LEAD-002-CODEX-REVIEW-254，01a2c009-d2bb-7452-aa65-ddc174e5cb61，01a2c009-dbe9-7543-9e3f-59e84d429839，2026-12-29T12:37:31.989924+08:00 | 首退 OPEN | D.L26898–26923、L28083。A248.L700。本席签 fc7c69be7f75 | D 输入第223项及历史图 A/original_248 仅引A248.L416–699与L701。前窗实得251格，第252格 C18.E14 在L700，输出空、事件零。补读后历史计数成立。当前直接出典需覆盖实格。 |

## 本席分签及用量

每次签前分别从两张冻结图重新读取 C04、C10、C13、C15 全12边，并回到该项修订原件。每次96/50/46/50。各成员、组、技术、正式均留各自取数返回。P13六数依次为输入、缓存输入、缓存写入、输出、推理输出、合计。序号从0起，物理记数从1起。近次及峰值列均来自本席原生计量。

| 本席签项 | 裁定 | 上海签时 | 规范值短签 | 实取返回序／取数短签 | P13近次原位／UTC／原笔短签 | 近次六数 | 累计六数 | 峰值原位／UTC／原笔短签 | 峰值近次六数 | 峰值累计六数 | 上下文限 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R252-01 | CLOSED | 2026-12-29T12:37:19.685725+08:00 | cabdfd3b4e81 | 677/5b81adcef562 | 678/679/2026-12-29T04:37:17.230Z/dd6e8edf82ad | 168968/166430/0/70/30/169038 | 10925872/10518883/0/43699/8120/10969571 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| R252-02 | CLOSED | 2026-12-29T12:37:24.408640+08:00 | 4a93d2f3ff3b | 684/08c1d83f4737 | 685/686/2026-12-29T04:37:20.457Z/ee43ee227de3 | 169162/168949/0/40/0/169202 | 11095034/10687832/0/43739/8120/11138773 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| R253-01 | OPEN | 2026-12-29T12:37:27.074890+08:00 | 7a22753ceef8 | 689/d697facf7514 | 690/691/2026-12-29T04:37:24.846Z/6e98609b6772 | 169351/169146/0/40/0/169391 | 11264385/10856978/0/43779/8120/11308164 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| R254-01 | OPEN | 2026-12-29T12:37:29.627138+08:00 | 65c32673e911 | 694/0363bc2b051c | 695/696/2026-12-29T04:37:27.296Z/cf45760b186b | 169534/169348/0/40/0/169574 | 11433919/11026326/0/43819/8120/11477738 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| R254-02 | OPEN | 2026-12-29T12:37:31.989924+08:00 | fc7c69be7f75 | 699/041400346bfa | 700/701/2026-12-29T04:37:29.707Z/b54b5637c484 | 169725/169531/0/40/0/169765 | 11603644/11195857/0/43859/8120/11647503 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| D00-252 | CLOSED | 2026-12-29T12:37:34.348123+08:00 | faed8859d115 | 704/33df53e21958 | 705/706/2026-12-29T04:37:32.072Z/ab9c01143402 | 169910/169722/0/39/0/169949 | 11773554/11365579/0/43898/8120/11817452 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| D00-253 | OPEN | 2026-12-29T12:37:37.496847+08:00 | c0e527ebd871 | 709/f1afa09b7759 | 710/711/2026-12-29T04:37:34.427Z/e2e047d3da6e | 170096/169907/0/38/0/170134 | 11943650/11535486/0/43936/8120/11987586 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| D00-254 | OPEN | 2026-12-29T12:37:39.698202+08:00 | 9c5fe4385905 | 714/b62a926acf75 | 715/716/2026-12-29T04:37:37.576Z/793d6705c3d4 | 170274/170093/0/38/0/170312 | 12113924/11705579/0/43974/8120/12157898 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| TECH | PASS_BOUNDED_SOURCE_MODEL | 2026-12-29T12:37:44.039700+08:00 | 165bb52bb692 | 719/47c263395b12 | 720/721/2026-12-29T04:37:39.804Z/3d8e60393d8b | 170457/170271/0/36/0/170493 | 12284381/11875850/0/44010/8120/12328391 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |
| FORMAL | RETURN_DOCUMENTATION | 2026-12-29T12:37:46.216602+08:00 | e8615fed5a20 | 724/30d4c190cb9b | 725/726/2026-12-29T04:37:44.122Z/0185acbfb4e3 | 170640/170454/0/35/0/170675 | 12455021/12046304/0/44045/8120/12499066 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |

P1实际字节、解码后文本及文件名均已核。P2、P6按定稿引用回源。P3/P4 对应三项完整 ref 与两处探针。P5、P7、P8及P10的技术适用范围见给值表和真实采用缺口。P11 是本人亲读和终稿复开，P12 为阶段2，P13 各签分别实取。P9仅核静态文书、外引回执和树差。完整本地P9、项目程序或脚本、编译预处理链接、Graphviz、VM、实机、真实I/O、安全测试及密码分析均 NOT_RUN。主线采纳 PENDING。

| 本席签项 | 裁定 | 上海签时 | 规范值短签 | 实取返回序／取数短签 | P13近次原位／UTC／原笔短签 | 近次六数 | 累计六数 | 峰值原位／UTC／原笔短签 | 峰值近次六数 | 峰值累计六数 | 上下文限 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REPORT | SIGNED_INDEPENDENT_REPORT | 2026-12-29T12:40:34.403119+08:00 | aa4bba92904d | 804/f0b44b01c3f1 | 805/806/2026-12-29T04:40:31.837Z/a794ff9df79a | 187265/186582/0/374/341/187639 | 14231866/13806441/0/54666/10352/14286532 | 164/165/2026-12-29T04:24:55.451Z/c5d0feabd52b | 245398/230666/0/127/0/245525 | 3052687/2806730/0/4356/1177/3057043 | 258400 |

具名独审 MYOS2-LEAD-002-CODEX-REVIEW-254，上海 2026-12-29T12:40:34.403119+08:00。
