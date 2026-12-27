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
date: '2026-12-27'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/315-kernel-pcie-link-power-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/evidence.md
open_questions:
- R245-01 的 M 实签与 P13 取数时序。
- R245-02 的 E/M 对 P/X 按件来源及实际消费。
- R245-03 的 95 行、37 份早期初发审件。
- D00-245 三成员待逐项复核。
- U245-01 的真实链路配对、两端读序及直接消费者需另授原证。
followup_id: CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245
role_instances:
  coordinator:
    task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
    canonical: MYOS2-A-X18
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b717-2832-70b0-853d-176c536013ec
    canonical: MYOS2-LEAD-002-CODEX-EXEC-105
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b733-7b61-71a2-94b7-8c681afc1d9d
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-245
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b74b-765b-7232-bd08-383135369cc2
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-246
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-105
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-245
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-246
published_by: MYOS2-A-X18
reviewed_exec_short12: 65de55f7a5ef
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 21/21/0
independent_recheck_P6: 21/21/0
independent_report_sha256_short12: 1efef241212e
designed_contract_sha256_short12: e1fca76a46c2
D00:
- R245-01
- R245-02
- R245-03
closed_items:
- R244-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第245批独立技术裁定与主线采纳

245 独审技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。每图 288/182/106/182，四案 64/41/23/41；P6 21/21/0。R244-01、D00-244 已另次签闭。R245-01 为 M 实签先于所引 P13 258820 微秒，R245-02 为 E/M 对 P/X 四个直接来源缺按件实际用处，R245-03 为 95 个早期历史文档项缺 37 份初发原审定位。D00-245 三成员 OPEN。245 审后 138/3/95/236。U245-01 与真实链路取数仍待另授。完整本地 P9、运行 NOT_RUN。

MYOS2-A-X18 核同执行提交 65de55f7a5ef、六件范围、作者停笔和独审署名，采纳限定技术通过及文档退回裁定。R244-01 和 D00-244 分别关闭。R245-01 至 03 及 D00-245 保留开放，签时依据、逐件来源用途与初发独审定位分别交 316 号合同补证。本窗三件回读后先停笔核账。

MYOS2-LEAD-002-CODEX-EXEC-105 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8118826645)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-245 提交。MYOS2-A-X18 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-246 提交[后继合同](../316-kernel-pcie-ltr-l12-thresholds-contract.md)。

以下为独审原件，SHA-256 短12 为 `1efef241212e`。

# 第 245 批独立审阅 · PCIe 链路两端的 ASPM、时延原码与 CLKREQ

具名独审 MYOS2-LEAD-002-CODEX-REVIEW-245，原生实例 01a2b733-7b61-71a2-94b7-8c681afc1d9d，本轮 01a2b733-965c-7480-ad9f-7c1eb662dd7c。登记 gpt-6.2-astra / max，既有订阅，后端 UNATTESTED。全部时点按上海时间，带 Z 的原生记录按 UTC。

**技术裁定 PASS_BOUNDED_SOURCE_MODEL。正式裁定 RETURN_DOCUMENTATION。** 18 组题给输入的两张图逐格复算一致，21 个定义槽全部复核。R244-01、D00-244 已分别签闭。245 当期 R245-01、R245-02、R245-03 OPEN，D00-245 OPEN。作者冻结 137/1/95/233，独审后 138/3/95/236。四数依次为已闭文档、开放文档、技术待证和合计。

## 原件、身份及读回

发表基准 lead@4909d7899add。C315 全 441 行，短签 5723427320cd；AD244 全 592 行，短签 96552e505a6c，其中 AD244.L86–592 的 507 行逐字即 I244，短签 d77eb8a0ac11；K244 全 197 行，短签 074bdb56cf53。规范 28 项分 13 段实读，末段确认于 2026-12-27T19:13:26+08:00。工作令为 L1–610，项目规范 16 项，另含 MA 1.1-r10.359 及指定 Mne 材料。独审实读账短签 8adbe27e8cbf。
三件固定原文在本人原生返回中的序号分别为 122/127/132, 137/142/147/152/157, 162。三个完整字节串由返回分段无缺口重组。13 段规范的实际返回序号为 35,40,45,50,55,60,65,70,75,80,85,90,95。
作者 MYOS2-LEAD-002-CODEX-EXEC-105，实例 01a2b717-2832-70b0-853d-176c536013ec；首轮 01a2b717-3e6b-74c3-a4b4-b33fb4d3eb6b、实际回读轮 01a2b72f-faa3-75c2-8255-bd036752bf8c。作者首 G00 2026-12-27T18:45:18+08:00，原生 273。当时 lead/exec/time/master 分别为 4909d7899add/2e03e7f85cb8/a039d9803ade/265f8a5a04cd，结果目录为空。X18 实际 G04 2026-12-27T19:08:17+08:00，作者另次实际 G04 2026-12-27T19:11:15+08:00，本人停笔 2026-12-27T19:11:49.738810+08:00。回读原证 2e079e63a2d9，停笔原证 8d0ba5f4ee0f。本席核停笔后才进入独审。
执行固定提交 65de55f7a5ef 的唯一父 2e03e7f85cb8。逐非树项核路径、模式、种类和对象，2794 个既有项相同，新增 6 个 100644 普通 Blob 至 2800。六件合 5,392,638 字节，两个 G04 的活动/固定 Contents、API Blob、固定 Git 对象与各冻结件字节吻合；D 的活动及固定 Contents 均以留存的大件原字节实比。作者回执 [PR17 原评论](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8118826645)。
首 G00 正/负项 854/2882；两次 G04 均 855 个预期正项逐条唯一，2881 个负项零命中。PR16 issue 评论 82/0、行评 0、reviews 1/0；PR17 issue 评论首查 100/100/100/100/91/0、终查 100/100/100/100/92/0，行评 0、reviews 30/0。逐页核到空页，比较每笔 ID、正文、创建及更新时间和两个 PR 的正文 UTF-16 长度、指纹。指定评论首查 235、终查 236；旧正文相同，PR17 增作者一条。

| 件 | 执行 Blob | 字节/LF/CR/TAB/短签 | 末行与含尾签 | 上海实签声明 | 来源数/实际登记窗 |
| --- | --- | --- | --- | --- | --- |
| A · facts-and-boundaries.yaml | f49254b636de | 372600/323/0/0/83bfdb736f53 | 323/a030cd180d0b | 2026-12-27T18:48:04.994877+08:00 | 2/9 |
| B · kernel-pcie-link-power-fields-paths.dot | 6256f56448c8 | 450327/383/0/0/73d7c93f4af7 | 383/e04a03935e5e | 2026-12-27T18:48:07.694612+08:00 | 2/9 |
| D · deferred-findings.yaml | 9e9a2d64b995 | 4357478/617/0/0/7c0c9c2ff009 | 617/29e33702e4ad | 2026-12-27T19:02:16.934359+08:00 | 251/13703 |
| T · kernel-pcie-link-power-fields.md | a33aa378f59d | 66039/131/0/0/b639ce3eff3b | 131/96aa969267a7 | 2026-12-27T19:02:35.289144+08:00 | 26/263 |
| E · evidence.md | 63135f1fc8f7 | 80703/249/0/54/2631aa958e1e | 249/a5ec9ac86894 | 2026-12-27T19:03:03.802056+08:00 | 23/566 |
| M · MANIFEST.md | 41c6b2cb81ed | 65491/73/0/0/0ebcc3ce5b63 | 73/66736d828e75 | 2026-12-27T19:03:23.147180+08:00 | 33/124 |

每件先核固定路径、版本、字节五数和行窗，再核消费。D 登记的 251 个来源包含 16 个嵌入原审、37 个具名封存来源。所有登记窗字节相符。E、M 的两类直接来源缺口在 R245-02 单列。

## 有界技术裁定

技术签时 2026-12-27T19:31:55.260212+08:00。R 为 mykernel/include/uapi/asm-generic/pci_regs.h，P 为 mykernel/include/linux/device/pci.h，X 为 mykernel/drivers/pci/access.c。time a039d9803ade、历史 master e8e60cd19540、直接 master 265f8a5a04cd 分别取三文件，R/P/X 各自三版 Blob 为 c94ea649681d/ea7f708f9879/155667b09528。P.L1913–1922、1924–1942 是注释中的状态位和入口；X.L339–351、372–387、413–422、448–457 是注释中的角色/寄存器分派与 word、dword 访问草稿。它们的具体用途见 T.L47。
每案以函数标识分别定位 E 和 RP。K、F、C、T 按 p+0/u8、p+2/u16、p+12/u32、p+16/u16，E 另有 p+4/u32 的 D。K 缺失时停在 K；K 非 0x10 输出 OTHER_CAP 并短路 F；有 F 时 E 需角色码 0、RP 需 4。命中错误角色时输出 OTHER_ROLE。缺失、false、整数零和全零元组逐型分辨。ASPM 支持为 C[11:10]，控制为 T[1:0]。D[8:6]/D[11:9] 保持容忍编码，C[14:12]/C[17:15] 保持退出编码。时钟对取 C[18]、T[8] 两个布尔量。
从 C315.L138–155 的 18 行分别生成原字和可缺字段。A 用掩码及位移重算；B 又从已核的定宽小端字节逐位提取。两边各校 288 个真实格，从实际箭头而非 DOT 外观核端点、候选、已读前缀、首停、未读后缀、嵌套位来源、命名位、输出与事件。18 个 T 结果向量逐项相合。全量每图 288/182/106/182，四案 V04、V07、V12、V16 每图 64/41/23/41。

| 边 | 逻辑候选 → 结果 | 实际输出型 | 每图全量 | 四案 |
| --- | --- | --- | --- | --- |
| L01 | K_E,F_E → eKind | role | 18/16/2/16 | 4/3/1/3 |
| L02 | K_R,F_R → rKind | role | 18/16/2/16 | 4/4/0/4 |
| L03 | eKind=ENDPOINT,D_E → eTolerance | tuple<u3,u3> | 18/13/5/13 | 4/3/1/3 |
| L04 | eKind=ENDPOINT,C_E → eSupport | u2 | 18/13/5/13 | 4/2/2/2 |
| L05 | eKind=ENDPOINT,C_E → eExit | tuple<u3,u3> | 18/13/5/13 | 4/2/2/2 |
| L06 | eKind=ENDPOINT,T_E → eControl | u2 | 18/13/5/13 | 4/3/1/3 |
| L07 | eKind=ENDPOINT,C_E,T_E → eClock | tuple<bool,bool> | 18/12/6/12 | 4/2/2/2 |
| L08 | rKind=ROOT_PORT,C_R → rSupport | u2 | 18/13/5/13 | 4/4/0/4 |
| L09 | rKind=ROOT_PORT,C_R → rExit | tuple<u3,u3> | 18/13/5/13 | 4/4/0/4 |
| L10 | rKind=ROOT_PORT,T_R → rControl | u2 | 18/13/5/13 | 4/3/1/3 |
| L11 | rKind=ROOT_PORT,C_R,T_R → rClock | tuple<bool,bool> | 18/12/6/12 | 4/3/1/3 |
| L12 | eSupport,rSupport → shared | u2 | 18/8/10/8 | 4/2/2/2 |
| L13 | eControl,rControl → orderedControl | tuple<u2,u2> | 18/8/10/8 | 4/2/2/2 |
| L14 | shared,eControl,rControl → qualifiedControls | tuple<u2,u2,u2> | 18/6/12/6 | 4/1/3/1 |
| L15 | eTolerance,eExit,rExit → latencyCodes | tuple<tuple<u3,u3,u3>,tuple<u3,u3,u3>> | 18/7/11/7 | 4/2/2/2 |
| L16 | eClock,rClock → clockViews | tuple<tuple<bool,bool>,tuple<bool,bool>> | 18/6/12/6 | 4/1/3/1 |

| 案 | 实得 16 格总/有/缺/事件 | L12 支持交集 | L13 两端控制 | L14 限定控制 | L15 两组时延原码 | L16 两端时钟对 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | 16/5/11/5 | null | null | null | null | null |
| V02 | 16/6/10/6 | null | null | null | null | null |
| V03 | 16/16/0/16 | 0 | [0,0] | [0,0,0] | [[0,0,0],[0,0,0]] | [[false,false],[false,false]] |
| V04 | 16/16/0/16 | 0 | [3,2] | [0,0,0] | [[1,3,6],[5,3,5]] | [[true,true],[false,false]] |
| V05 | 16/16/0/16 | 3 | [3,3] | [3,3,3] | [[7,7,7],[7,7,7]] | [[true,true],[true,true]] |
| V06 | 16/16/0/16 | 0 | [1,2] | [0,0,0] | [[1,0,0],[0,0,0]] | [[false,false],[false,false]] |
| V07 | 16/5/11/5 | null | null | null | null | null |
| V08 | 16/6/10/6 | null | null | null | null | null |
| V09 | 16/7/9/7 | null | null | null | null | null |
| V10 | 16/7/9/7 | null | null | null | null | null |
| V11 | 16/14/2/14 | 1 | [2,1] | [0,1,0] | null | [[false,true],[false,false]] |
| V12 | 16/9/7/9 | null | [3,0] | null | null | null |
| V13 | 16/11/5/11 | 0 | null | null | [[1,0,0],[1,0,0]] | null |
| V14 | 16/9/7/9 | null | [2,3] | null | null | null |
| V15 | 16/16/0/16 | 0 | [0,0] | [0,0,0] | [[0,0,0],[0,0,0]] | [[false,false],[false,false]] |
| V16 | 16/11/5/11 | 3 | null | null | [[7,2,7],[2,5,2]] | null |
| V17 | 16/6/10/6 | null | null | null | null | null |
| V18 | 16/6/10/6 | null | null | null | null | null |

L12 的支持交集、L14 的三组限定控制只证数值。L15 相同位序依次取 E 容忍、E 退出、RP 退出。全部原码均未转换成物理时延。V06 的相同基址仍保留两个函数，V15 的高位未流入输出，V17、V18 分别把 RP 停在 K 和 F。

## 引文、签前取样和过程

21 个 E 定义槽均为 R 的单行原字定义。下列 R 与 T 行窗含尾签逐一核过；每槽的原字面量、C 整型、两图实际使用边和 E 代码围栏内原字节相符。

| 槽 | 定义 | 原字面量 / 整数值 | R 物理行 / 签 | T 使用行 / 签 | E 正式标记行 | 两图使用边 |
| --- | --- | --- | --- | --- | --- | --- |
| Q01 | PCI_CAP_LIST_ID | 0 / 0 | 209 / 9912d3d9e0af | 53 / ad4cd9bb8238 | 41 | L01,L02 |
| Q02 | PCI_CAP_ID_EXP | 0x10 / 16 | 225 / 95506c036354 | 54 / fccb244f1c8d | 51 | L01,L02 |
| Q03 | PCI_EXP_FLAGS | 0x02 / 2 | 473 / 3b0803b3e564 | 55 / 82d6bf82d4dc | 61 | L01,L02 |
| Q04 | PCI_EXP_FLAGS_TYPE | 0x00f0 / 240 | 475 / a60142073d6f | 56 / 96195e15a9bc | 71 | L01,L02 |
| Q05 | PCI_EXP_TYPE_ENDPOINT | 0x0 / 0 | 476 / 7a77ca1d25c7 | 57 / fd3491fb8fa8 | 81 | L01 |
| Q06 | PCI_EXP_TYPE_ROOT_PORT | 0x4 / 4 | 478 / 213566dcd5fa | 58 / 6f46afc7bcf5 | 91 | L02 |
| Q07 | PCI_EXP_DEVCAP | 0x04 / 4 | 487 / 70886ad0fea8 | 59 / 253bbb1811e6 | 101 | L03 |
| Q08 | PCI_EXP_DEVCAP_L0S | 0x000001c0 / 448 | 491 / d8b5e787e24a | 60 / 3a8e1a8f919d | 111 | L03,L15 |
| Q09 | PCI_EXP_DEVCAP_L1 | 0x00000e00 / 3584 | 492 / 63b457606f92 | 61 / 05ef7fb0a42e | 121 | L03,L15 |
| Q10 | PCI_EXP_LNKCAP | 0x0c / 12 | 533 / 970f5aa5e107 | 62 / ae6a20257089 | 131 | L04,L05,L07,L08,L09,L11 |
| Q11 | PCI_EXP_LNKCAP_ASPMS | 0x00000c00 / 3072 | 542 / 0dfc538aa87e | 63 / 026d7188b246 | 141 | L04,L08,L12 |
| Q12 | PCI_EXP_LNKCAP_ASPM_L0S | 0x00000400 / 1024 | 543 / b6db4ceeae43 | 64 / 5a8803e39f27 | 151 | L04,L08 |
| Q13 | PCI_EXP_LNKCAP_ASPM_L1 | 0x00000800 / 2048 | 544 / 4c1a2727e6a2 | 65 / 7d04f86c9f5c | 161 | L04,L08 |
| Q14 | PCI_EXP_LNKCAP_L0SEL | 0x00007000 / 28672 | 545 / 44d47eb472d6 | 66 / 080e3159d3d0 | 171 | L05,L09,L15 |
| Q15 | PCI_EXP_LNKCAP_L1EL | 0x00038000 / 229376 | 546 / 283e2650466e | 67 / 9cd62f87bf29 | 181 | L05,L09,L15 |
| Q16 | PCI_EXP_LNKCAP_CLKPM | 0x00040000 / 262144 | 547 / 37de619f518e | 68 / 29104fda4392 | 191 | L07,L11,L16 |
| Q17 | PCI_EXP_LNKCTL | 0x10 / 16 | 552 / a6ae03630a38 | 69 / 5336ad4aece4 | 201 | L06,L07,L10,L11 |
| Q18 | PCI_EXP_LNKCTL_ASPMC | 0x0003 / 3 | 553 / c14b949d8306 | 70 / 806f572c004d | 211 | L06,L10,L13 |
| Q19 | PCI_EXP_LNKCTL_ASPM_L0S | 0x0001 / 1 | 554 / 79bd0c337159 | 71 / f1a944bb3e74 | 221 | L06,L10 |
| Q20 | PCI_EXP_LNKCTL_ASPM_L1 | 0x0002 / 2 | 555 / 5cf2a0904f18 | 72 / 3d7efb9370d4 | 231 | L06,L10 |
| Q21 | PCI_EXP_LNKCTL_CLKREQ_EN | 0x0100 / 256 | 561 / 444f64fbd2b2 | 73 / 6ad5d01f7b1c | 241 | L07,L11,L16 |

G01 三个启动引文分别在 conventions.L6、protocol-v2.L22、63 号 L74，含尾签 35a326e1d050、face5cd8d85d、5b7332ae86e9。options_flags 的现行 L41、历史 L40 与 panic.c 的两版 L79 各自重计 1/1/0/0。P1 从最终六件扫描私径、凭据特征和连续长十六进制为零；P2–P6 核正式槽 M/T/A/B/D/E 为 0/0/0/0/0/21，合 21/21/0。P7/P8 留存逐项账与集合。P9 选核 1/2/3/4/5/7/8/9/11/13；6/10/12 的外部技术断言、源码变更、普通新增文件分别 0/0/6。P10 做了逐型重解，P11 追溯规范与已发表导航，P12 限于固定文本及普通值。完整本地 P9 和项目运行均 NOT_RUN。

| 245 取数 | 实取开始 | 实取结束 | 随后比较/具名签时 | 取数版 / 原生返回 |
| --- | --- | --- | --- | --- |
| FIRST | 2026-12-27T18:48:14.626151+08:00 | 2026-12-27T18:48:14.772523+08:00 | 2026-12-27T18:50:26.225411+08:00 | c6c19ba8c31a / 313 |
| FIRST-sign | 2026-12-27T18:50:44.357257+08:00 | 2026-12-27T18:50:44.486456+08:00 | 2026-12-27T18:50:54.359942+08:00 | 2692f2cb6c58 / 344 |
| D | 2026-12-27T18:59:37.645023+08:00 | 2026-12-27T18:59:37.770294+08:00 | 2026-12-27T19:02:16.934359+08:00 | 567cb5b37944 / 561 |
| T | 2026-12-27T19:02:26.298481+08:00 | 2026-12-27T19:02:26.419794+08:00 | 2026-12-27T19:02:35.289144+08:00 | 0fddccb9b09b / 724 |
| E | 2026-12-27T19:02:59.775364+08:00 | 2026-12-27T19:02:59.900678+08:00 | 2026-12-27T19:03:03.802056+08:00 | 0f77d020ce3d / 748 |
| M | 2026-12-27T19:03:17.668972+08:00 | 2026-12-27T19:03:17.791602+08:00 | 2026-12-27T19:03:23.147180+08:00 | d8ca7069a827 / 770 |

首次比较前单独复开全图并重取 128 格。正式首登、D、T、E、M 签前各自 128 格，共 640 格。每次回到 A 的 YAML 原键和 B 的 case 属性，在原件逐格核位置、定义、类型值、坐标、前缀、停点、事件及整格签。比较原签 2026-12-27T18:50:26.225411+08:00，新增 MyOS2:245:U245-01 首签 2026-12-27T18:50:54.359942+08:00。首笔 /sample_reopen 的 A/B 各 64 条，D.L607 的索引指回实际数组。

## R244-01 与 D00-244 的分签

旧项原签于 2026-12-27T18:07:03.045177+08:00。D244.L1047 / 5e38ef5bd1cd 把首取数组指向 /new_technical_gap/graph_origins；D244.L1044 / 4a60176d6e81 的实际值签 88ee4f36473b，每端只有 file、five、signed_at、last_line、totals 五键。原字段与所写的 45d589d09e1d 在 244 六件各唯一命中 D244.L1047。首笔原版 5af4a351fbc1 的 /sample_reopen 在 L679–7974，物理签 03145e383eac，解码值签 45d589d09e1d。A 的 /sample_reopen/A/samples 为 L994–4325 / 419b95afa062；B 的 /sample_reopen/B/samples 为 L4640–7971 / 0ecede3b09ea。
由 C314 题给原数重算 V04/V07/V12/V16 的 13 条边。首取 52+52、D 自取 52+52 分开回原，两个 104 格各有值 86、缺席 18、事件 86。例 V04/L01 的 A.L71 / c85f3cb1967a、定义 A.L29 / 1e208cb14289、整格 2248f5c8cb7a；B.L39 / c41f3278216c、箭头 B.L34 / 648c2bdc3055、整格 949035304582。逐格验证了其余 102 格，同数值在首笔和 D 原件有不同取时与物理索引。T/E/M 的另外三签亦回到各自 104 格。

| 244 实取 | 取数版 | 开始 / 结束（上海） | 当时签署 | 正式取用 / 署名窗 |
| --- | --- | --- | --- | --- |
| FIRST | 5af4a351fbc1 | 17:19:13.844969+08:00 / 17:19:14.366647+08:00 | 2026-12-27T17:19:14.366661+08:00 | FIRST244.L679–7974 / 03145e383eac · FIRST244.L8014–8023 / 70d6c09543e9 |
| D | a1d186aefbcb | 17:31:03.071550+08:00 / 17:31:03.594430+08:00 | 2026-12-27T17:31:18.351572+08:00 | D244.L1048–1054 / 40eece2fc37e · D244.L1084 / 32d9b8c33f91 |
| T | 0dec8eea4c36 | 17:31:22.128766+08:00 / 17:31:22.650015+08:00 | 2026-12-27T17:31:28.168653+08:00 | T244.L127 / 9c3d2a947222 · T244.L145 / 482f1157bfee |
| E | 023b713e0f0c | 17:31:32.880807+08:00 / 17:31:33.417686+08:00 | 2026-12-27T17:31:37.887928+08:00 | E244.L45 / abe56758a973 · E244.L80 / 6344cb4dc77a |
| M | 0447e0d499f8 | 17:31:41.997777+08:00 / 17:31:42.518297+08:00 | 2026-12-27T17:31:47.692317+08:00 | M244.L77 / d4f851318dfb · M244.L94 / a071c1b7771c |

**R244-01 CLOSED。** 2026-12-27T19:29:37.390818+08:00，本席在上述原图逐格复算后签闭。原独审首退为 RET244.L17999–18101 / 754e82860ccc，值签 5fd17d8cb303；I244.L154–174、452、454、507 与同轮采纳对应。245 的 D.L567–584、T.L38/125–129、E.L31–32、M 的 old_case_index_independence 给出正确的首取及 D 重取出处。实签人和取用时序亦已核。
**D00-244 CLOSED。** 2026-12-27T19:29:46.008236+08:00，本席另次打开成员签判。D244.L494 的作者候选为 []，I244.L174 / fc50cc690a2f 及原首退记录为 [R244-01]，原闭合布尔 false。本次唯一成员已由本席在 2026-12-27T19:29:37.390818+08:00 签闭，集合闭合布尔变为 true。

## 245 当期文档退回与集合

**R245-01 OPEN。** 首签 2026-12-27T19:26:18.287257+08:00，首退值签 8b1bf384741b。固定 M.L28 / e072a1bd6d9e 与末签 M.L73 / 66736d828e75 同记 2026-12-27T19:03:23.147180+08:00。M.L42 / ebbc422e9e32 取作者原生序号 775（物理 776）2026-12-27T11:03:23.406Z / 2f2d8d2f2a86。换至上海为 19:03:23.406000，比所记末签迟 258820 微秒。原生最近六数 409292/403218/0/85/0/409377、累计 33190570/32778981/0/62844/11417/33253414 均与 M 原字段相符。此前序号 771 于 19:03:17.911，最近六数为 403251/402723/0/125/33/403376。M 的样本完整返回为 770，成稿操作始于 772，775 后的完整写件返回为 785 / 2689d0ce5977。原证支持用量数值，最终字节所记签时不能覆盖其中这笔取数。可复核的补正需区分取样、写入与实际完成，按有证据的实签时点重核六数。
**R245-02 OPEN。** 首签 2026-12-27T19:28:04.538877+08:00，首退值签 02506e3f5705。E、M 各自 L14–16 将 P、X 登为本件直接来源。P.L1913–1922 / 1834dff26a8e 及 1924–1942 / 395ab7e8f54c；X.L339–351 / 06d6ed4278e3、372–387 / 9fc7ea5a68e5、413–422 / 4550d6fe7570、448–457 / 3a132c344e11。四个按件来源登记合十二个窗次。E.L29–32、37–249 的样本、补正和正式定义实际用到两图、旧补正及 R；M 的五件回读、计量、定义和正文亦未给出其对 P/X 六窗的本件消费。路径、别名行号、签值、状态/访问器专名均逐字查过，T.L47 / 68817baa7010 则有完整逐窗用途。需在按件补证中给出直接实际用途或如实标注间接导航，与 T 的真实注释证据及 21 槽分核。
**R245-03 OPEN。** 首签 2026-12-27T19:31:40.621903+08:00，首退值签 6a341ef06e5e。C315.L231 要求六列历史行回到初发文档。138 个既有文档项的同期实际原发审件共 63 份。本席逐项取首次发表版本，核原行及末签。173–215 的 95 行跨 37 份，D245 的这 95 行实际引用标签均只落在 I/AD241–244 和 D244；D 全文亦未列其 37 个原审路径或 95 笔原发行签。其余 43 项的同期发表审件路径能从 D 的来源表检出，此数只计目录命中。例 D245.L133 / caa30e1d1cbc 的 R181-01 可回 241–244 的承接判词，原首退却在 AD181@09e2f34ac907.L192 / 2644d8b50cdb，原签末行 L295 / 31331478f485。原判分开 C04 的题给数学余量 16 与零数量早返后未求值的量。下表给出本席独取的各笔起点。补证须覆盖这 95 行的原发表版、具名原审窗及其处置；各旧项原闭合状态保持其当时含义。
**D00-245 OPEN。** 本席 2026-12-27T19:32:02.455154+08:00 从当期作者候选 [] 和逐笔独审首退重新判集。三个成员依次为 R245-01、R245-02、R245-03，均 OPEN，闭合布尔 false。新技术门 U245-01 另计。

## 技术门、历史图与冻结原账

71 份初发 D 的 94 个技术根逐字段回取，共 1268 个字段，str/dict/bool/list/int 各 830/82/222/100/34。329 个判据保留当时的字段名、原序和有型值。早期署名字段 450、后期实有头字段 160、末签字段 121；D244 的 signed_by 依其原键计。两图不含预发技术号。重开结果为 0 等价、14 相关、80 独立。245 的真实主张须配对同一物理链路两端和各自 0x10 能力、取用的 D/C/T 槽、读序、直接消费者；若涉及状态变化、CLKREQ 或时延，还须具相应时序原证。该技术门的静态阻断 false、实际主张阻断 true。
相关 14 门为 U182-02 及 217、222、232、234、235、236、237、238、239、240、241、243、244 各期 U01。182 是分派，217 是头，222 是坐标，232 的路由回调只给访问环境。234 扩展头、236 BAR、237 桥窗口、238 PM 与 241 预算各占自身槽。235 的低十位宽速与本批 C 的位段有别；239 使用装置大小，240 使用插槽状态，243 使用 MSI 向量。244 能共享某端 K/F 与 +4 原字，却使用 D[15] 及 +8/+0a 的报告寄存器。各门原阻断、原重开要求及两侧观察差异均在其初发物理行核过。
历史 46 个原图组逐格复开 6038 格，指定案 1678 格。A 用原物理行解析，B 解码 DOT 属性并核实际箭头；224 补图的 L1_R223/L4_R223 保留物理边名，237 的复合实箭头按有序候选的物理名核对。236–244 的五签消费逐期 420/390/360/360/360/390/390/520/520，合 3710 次。引用检查另从 D 的 173 份解码来源核 12723 项原键/类型/值签，35,134 处直接行窗引用逐窗回到字节。

| 历史图组 | A 全量 / 样本 | B 全量 / 样本 | A/B 原件窗签 |
| --- | --- | --- | --- |
| original_223 | 72/32/40/32 · 27/12/15/12 | 72/32/40/32 · 27/12/15/12 | A223.L48–126 / d86f97f6a5ad · B223.L57–145 / c9ff5a3e23fa |
| original_224 | 72/36/36/36 · 27/13/14/13 | 72/36/36/36 · 27/13/14/13 | A224.L50–128 / 56d37c177e4b · B224.L58–146 / 1e1c6911f992 |
| correction_224_of_223 | 16/12/4/12 · 6/5/1/5 | 16/12/4/12 · 6/5/1/5 | A224.L132–154 / fd360627b49d · B224.L154–172 / cbf73d19b242 |
| original_225 | 72/30/42/30 · 27/11/16/11 | 72/30/42/30 · 27/11/16/11 | A225.L45–123 / 54d0b343006f · B225.L44–132 / 829ada72ed37 |
| original_226 | 90/54/36/54 · 30/19/11/19 | 90/54/36/54 · 30/19/11/19 | A226.L55–152 / 68fc91667d4b · B226.L52–160 / fe2145bdf024 |
| original_227 | 120/54/66/81 · 45/25/20/44 | 120/54/66/81 · 45/25/20/44 | A227.L61–187 / 062c80164c8b · B227.L52–186 / 1f4970f19188 |
| original_228 | 80/61/19/61 · 30/23/7/23 | 80/61/19/61 · 30/23/7/23 | A228.L66–152 / f4ddb727ed82 · B228.L52–141 / e6571adaf476 |
| original_229 | 120/95/25/125 · 36/29/7/39 | 120/95/25/125 · 36/29/7/39 | A229.L71–199 / 32b41c81618f · B229.L65–207 / 4511a9d1409b |
| original_230 | 168/74/94/81 · 42/19/23/22 | 168/74/94/81 · 42/19/23/22 | A230.L55–233 / 6cbc25edd492 · B230.L39–220 / 5797ef285347 |
| original_231 | 120/75/45/75 · 36/23/13/23 | 120/75/45/75 · 36/23/13/23 | A231.L58–186 / 89f72fdff0e0 · B231.L59–190 / d75858b36b36 |
| original_232 | 150/60/90/60 · 45/20/25/20 | 150/60/90/60 · 45/20/25/20 | A232.L53–211 / 2d9617a111a0 · B232.L38–202 / 1ec613787eeb |
| original_233 | 130/59/71/59 · 39/21/18/21 | 130/59/71/59 · 39/21/18/21 | A233.L61–200 / 44b35ce14027 · B233.L48–190 / d682e59eb4c8 |
| original_234 | 140/66/74/66 · 42/28/14/28 | 140/66/74/66 · 42/28/14/28 | A234.L53–201 / 9c2eeefbe462 · B234.L37–190 / 1c7ce2951aae |
| original_235 | 132/87/45/95 · 36/28/8/34 | 132/87/45/95 · 36/28/8/34 | A235.L36–192 / a0cea498f4fd · B235.L37–180 / 096eaae466ee |
| original_236 | 182/99/83/99 · 42/20/22/20 | 182/99/83/99 · 42/20/22/20 | A236.L38–248 / 684905a21e5e · B236.L40–235 / 6a2e40bed320 |
| original_237 | 195/134/61/134 · 39/31/8/31 | 195/134/61/134 · 39/31/8/31 | A237.L38–248 / e6dab407c58f · B237.L41–261 / a85ad878ece5 |
| original_238 | 144/107/37/107 · 36/29/7/29 | 144/107/37/107 · 36/29/7/29 | A238.L143–298 / b25ffab2ad68 · B238.L145–312 / 45ff56daa108 |
| original_239 | 144/96/48/96 · 36/25/11/25 | 144/96/48/96 · 36/25/11/25 | A239.L85–240 / 5fc7bbd57c03 · B239.L102–269 / 7fba3bc17d60 |
| original_240 | 144/99/45/99 · 36/27/9/27 | 144/99/45/99 · 36/27/9/27 | A240.L85–240 / c5826a5bd4fe · B240.L102–269 / 6c85a0f13b0b |
| original_241 | 156/104/52/104 · 39/27/12/27 | 156/104/52/104 · 39/27/12/27 | A241.L75–243 / a096c73c152c · B241.L81–262 / 0cc876e3f685 |
| original_242 | 156/113/43/113 · 39/28/11/28 | 156/113/43/113 · 39/28/11/28 | A242.L61–229 / 1bef758050e6 · B242.L73–254 / 7494e3a619a3 |
| original_243 | 208/79/129/79 · 52/29/23/29 | 208/79/129/79 · 52/29/23/29 | A243.L30–267 / 31237222aff3 · B243.L33–266 / 4dcb4901611b |
| original_244 | 208/144/64/144 · 52/43/9/43 | 208/144/64/144 · 52/43/9/43 | A244.L29–239 / 8662347c5912 · B244.L34–279 / cdd5172bef98 |

历史 38 组首退、补证和集合已分别回原。R232-01 的 27/27/16/30，R233-01 的 1518=1484+34 及 28 个补窗，R237-01 的 45/12/42/35/9 与 16 引文、R237-02 的 C307 空行 L320 和真 L321，R239 的 88 门/299 项与 19 槽，以及 R241 的四原键、六原签、78 组原退和 12 组集合外实差均按原口径。R242-01 的 18 物理槽（17 正式/1 普通）、51 出现，R243-01 的 39 定义与别名、20 正式槽，分别保留 I244 的正式签闭。D00-232/233/234/236/237 原为 CLOSED，235/238/240 为 EMPTY，239/241 原 OPEN 后 CLOSED，242/243 均由 244 独审签闭。217 的首 G00 在实读末段前，218 起按先完整实读再首查的原时序登记。

| 期 | 原作者冻结四数 | 当期独审后四数 | 实际审签行 | 末签窗 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | AD216.L311–473 / 30fd0336eb30 | AD216.L477 / 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | AD217.L300–466 / f311df14a706 | AD217.L470 / a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | AD218.L322–492 / 005b88ae156a | AD218.L496 / eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | AD219.L254–428 / d0759f4a8c69 | AD219.L432 / 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | AD220.L371–549 / 678b918d5843 | AD220.L557 / b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | AD221.L373–554 / b7ded3b833b3 | AD221.L562 / 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | AD222.L405–588 / f5293da3885f | AD222.L738 / 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | AD223.L407–592 / 602f2ece3b94 | AD223.L747 / 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | AD224.L425–612 / 7849ca1a2208 | AD224.L790 / a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | AD225.L469–658 / 82f9a78920e1 | AD225.L763 / 11fb54909172 |
| 226 | 114/1/76/191 | 115/2/76/193 | AD226.L455–647 / afdc4c48c5a5 | AD226.L772 / e41921add542 |
| 227 | 115/2/77/194 | 117/1/77/195 | AD227.L410–604 / 26681aa606a5 | AD227.L765 / 3b412a4eab3a |
| 228 | 117/1/78/196 | 118/3/78/199 | AD228.L467–665 / f73a1e97a9fe | AD228.L868 / 19849ea51747 |
| 229 | 118/3/79/200 | 121/1/79/201 | I229.L489–689 / 3719a2bd777e | I229.L782 / f2a5b1209873 |
| 230 | 121/1/80/202 | 122/1/80/203 | I230.L378–580 / 5b2a8e852744 | I230.L677 / 4d4e54965a32 |
| 231 | 122/1/81/204 | 123/1/81/205 | I231.L366–570 / 40a74a984117 | I231.L799 / 834a12ce24c9 |
| 232 | 123/1/82/206 | 124/2/82/208 | I232.L500–707 / 4d45aebde0c2 | I232.L958 / 15873018067c |
| 233 | 124/2/83/209 | 126/1/83/210 | I233.L630–839 / f5105615c567 | I233.L896 / 98229210bda6 |
| 234 | 126/1/84/211 | 127/1/84/212 | I234.L518–729 / 9d4a5afc33a2 | I234.L787 / c6b2a8f7bfc2 |
| 235 | 127/1/85/213 | 128/0/85/213 | I235.L469–681 / b2544505da29 | I235.L751 / a72b57bc9675 |
| 236 | 128/0/86/214 | 128/1/86/215 | I236.L499–713 / a504ad8b511c | I236.L764 / fb54b3b359fb |
| 237 | 128/1/87/216 | 129/2/87/218 | I237.L545–762 / af2f52412aa9 | I237.L812 / 6489d207d4a3 |
| 238 | 129/2/88/219 | 131/0/88/219 | I238.L551–769 / 0d1ffac59cab | I238.L823 / 6dc979ff04ef |
| 239 | 131/0/89/220 | 131/2/89/222 | I239.L532–753 / a6b187eb30f9 | I239.L805 / 6c3bd7a94cd8 |
| 240 | 131/2/90/223 | 133/0/90/223 | I240.L553–775 / 7d87803ae773 | I240.L828 / 2e02777e5c66 |
| 241 | 133/0/91/224 | 133/2/91/226 | I241.L517–742 / 0147aa53c4a1 | I241.L826 / 25544a03d0f5 |
| 242 | 133/2/92/227 | 135/1/92/228 | I242.L381–608 / 3214552cb49f | I242.L662 / 5314f607ffe3 |
| 243 | 135/1/93/229 | 135/2/93/230 | I243.L234–463 / 6b484be3a806 | I243.L526 / 0a3221cc08a6 |
| 244 | 135/2/94/231 | 137/1/94/232 | I244.L221–452 / f3125764adbe | I244.L507 / fbca3834dbeb |

## 文档初发审件

这些原审均以同期首次发表版本重开。物理窗表示外层已发表文件中完整嵌入独审原件的起止及含尾签；后表的 I 行从此窗首行起算。

| 期 | 初发正式文件（reviews/ 下） | 首次发表 / Blob | 嵌入原件物理窗 / 签 | 末行签 |
| --- | --- | --- | --- | --- |
| 173 | CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md | 9f88faad1f52 / a4396779acd4 | 55/287/166997edb0d8 | 2a547796978b |
| 174 | CORE-KERNEL-PACKED-BCD-174-review.md | 1f892c961e2c / 0adca1c82aec | 86/413/f953f0327499 | 14053aa00d42 |
| 175 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md | a2dbc69c5058 / a4b8ad10abdf | 89/354/dee71269161b | b2ecab96bb19 |
| 176 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md | 1e1ef89a2ac8 / faa7e197ef6c | 89/316/454de2fd7e12 | 8034b917bb36 |
| 179 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md | ee2b7f4f92fc / 5b9b564cd19d | 88/267/ff279f847f44 | 3e6b17149d33 |
| 181 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md | 09e2f34ac907 / 35ba6a779da5 | 88/295/f5884e8ee90d | 31331478f485 |
| 183 | CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md | bb6bf400ba90 / 592bce451de7 | 85/282/53dda0c32d53 | 5bfd99da3482 |
| 184 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md | ac29315d3aa9 / 241be1c4ed04 | 88/311/b85b924093c5 | f00c9dcdaac5 |
| 185 | CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md | 8a9405be31cf / acac50c0ae36 | 87/278/e9fefa43d774 | 2d5376c481f9 |
| 186 | CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md | 0887d2907f15 / 2da8cfcd5815 | 88/326/c561cf431e62 | 2cd8fceb5cca |
| 187 | CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md | 831878d0be43 / d8acff64ffe7 | 88/285/add4ad286260 | 22b14ca9d2d8 |
| 188 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md | 476080339aea / a3f3d9e92faf | 91/271/c2eb61aee662 | 21b879b66c71 |
| 190 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md | fd514e880535 / 5c9b2e4223ce | 87/272/8a71f009927e | 9dca2792a0f9 |
| 191 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md | 5390b44ae1b7 / 293a5dd82c8a | 89/277/bf5ccb9b97eb | 3b0a40c3390c |
| 192 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md | 6187c9b07a86 / a2be7b9cf7eb | 88/283/4c038717dc43 | 4a7cd33becda |
| 193 | CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md | 9fd9d54f51f3 / ad3a61f8b018 | 86/268/0769a9790356 | 3faaedaa2c6d |
| 194 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md | 8ee2bf4e7572 / 6a34321756c6 | 86/265/21d2e37ea505 | 873efd308737 |
| 195 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md | caebeb9420c1 / 38d8dbf8de5a | 87/310/8a29c2de3e27 | 656c67717d43 |
| 196 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md | 5b549d906a7a / 8c744286ab5f | 88/319/480d6a22d0da | 340292cf5f79 |
| 197 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md | dcf12cf07ceb / 7ed0cf7a9c5f | 91/240/f5bc8b5821d8 | 40ad56cc8ceb |
| 198 | CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md | 5777d7682374 / 18f5b80a8c95 | 92/276/9e7147d8928e | d9b93e67ea72 |
| 199 | CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md | 42ee771ca3c9 / c3d3ef903e06 | 92/261/ca42d132c2fd | ebaf6bc75761 |
| 200 | CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md | d2e3f4811b40 / 9371b610718c | 92/241/44b52e167054 | 30038388e512 |
| 201 | CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md | 17cb6029fc54 / 6be8f1f700b3 | 92/257/a57734828cdd | cfc2c26da74e |
| 202 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md | 76ec37945991 / ef0476943f59 | 91/285/901fc5f289b5 | 8acf2a6372a0 |
| 203 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md | 966254729c45 / 011774eefa07 | 95/273/faa0515f82b9 | a1b9cfeac7a4 |
| 204 | CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md | 53e9f690119e / c3b0f8cdbf09 | 89/395/f998758c71dc | 1e00c1cbc889 |
| 205 | CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md | ab7c231e3cc5 / 3c65bd5eecca | 87/494/3536dbbc42e1 | 8d666c000e53 |
| 207 | CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md | f29e226b2445 / 3056d3feb7d0 | 87/408/643094b06afe | 97e998753a23 |
| 208 | CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md | e3dbed8061ab / dea239f9cca0 | 90/484/25fe0e8a833b | a3b63fcfcef3 |
| 209 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md | c851c1021562 / 79ffcaaee10b | 89/498/1821dd9c383f | f607d20d32a5 |
| 210 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md | 5e5f8bf45a27 / ebb1b27b39db | 90/498/9e7c827d35ab | 867296ee2a8b |
| 211 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md | 435d601a7cec / e4ba0b1ba871 | 92/447/71fd23fdcca5 | 60e6073c842a |
| 212 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md | c65c97b5e1a8 / 4a910f0ea337 | 94/479/9d4655d36cee | f88535bcf92d |
| 213 | CORE-KERNEL-CDEV-RANGE-MAP-213-review.md | 00e629e46a3a / e1447e2002b2 | 95/433/ca7d5728b991 | 0b053e48baae |
| 214 | CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md | 37b5348b63c1 / 31535ef4d036 | 92/430/d3e6b8bd40ba | 831b27e90909 |
| 215 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md | 10d0cab62e60 / 270de851754f | 95/493/f32bd6017059 | f5d13492ba92 |
| 216 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | fb4ade2a42e6 / 5d0b2f18055f | 93/477/3a80aea1dbf5 | 8ba3fb029ff1 |
| 217 | CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 9f65da6ac127 / 9121304edeb8 | 92/470/e323736c187a | a30828a307cc |
| 218 | CORE-KERNEL-FAT-MODE-ATTRS-218-review.md | 4efb1ded810c / 436d056b89aa | 91/496/f5b4c63283e7 | eb031003a0d9 |
| 219 | CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md | 4b8a76aaa23b / f2c41e3637b9 | 91/432/656f7706c54e | 5b574924bdc6 |
| 220 | CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md | 0de5284423b3 / 64be0b268f72 | 91/557/04db3f37d1dc | b16489ed874c |
| 221 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md | 2fd93f4a9be7 / 263cbabaad1c | 91/562/6f5976eb51bf | 47544d5e6d73 |
| 222 | CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md | d5076b113920 / be1000e11558 | 87/738/2a33ce521b1c | 14905e338469 |
| 223 | CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md | 030112e58c5a / 5e9a02bd6940 | 86/747/66d7db4ed521 | 4f71a7882651 |
| 224 | CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md | f7e839029ad0 / 720915410e09 | 86/790/ad0304d79eaf | a8f1f213ebec |
| 225 | CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md | 189fa8eb9d48 / 5e72aa415134 | 85/763/860d2d1093a2 | 11fb54909172 |
| 226 | CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md | f136ed264db4 / c1926bb0d6ab | 88/772/d5b0b7eaff65 | e41921add542 |
| 227 | CORE-KERNEL-E820-MAP-LABELS-227-review.md | 9f45df56fa73 / be16a45c9bb1 | 86/765/b82777a8f338 | 3b412a4eab3a |
| 228 | CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md | 4ebd588472de / 06d5971f2012 | 89/868/8c174a1b815b | 19849ea51747 |
| 229 | CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md | 4196f1a33f6c / 2258dbcbfac9 | 87/868/bf3a63f294f9 | f2a5b1209873 |
| 230 | CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md | cc53830f3725 / b8d5866bdd9f | 85/761/14c1d321eb04 | 4d4e54965a32 |
| 231 | CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md | eedaccd8a4c3 / d450540538dd | 86/884/ea0b80afdeaf | 834a12ce24c9 |
| 232 | CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md | 54addc3422bf / f4a36b28a065 | 87/1044/2c769b4ee5fa | 15873018067c |
| 233 | CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md | 32f69d0dab5a / 21670cf4c61f | 88/983/93ca053352bc | 98229210bda6 |
| 234 | CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md | 5921852b2a59 / 0f10930d4173 | 86/872/77d35209fa8d | c6b2a8f7bfc2 |
| 236 | CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md | 1746af8b7482 / a7d12dd6dbc3 | 84/847/a0c478fcb06e | fb54b3b359fb |
| 237 | CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md | 5c0d1e365d34 / 32db96860460 | 87/898/785b89570ade | 6489d207d4a3 |
| 239 | CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md | 66a504e80238 / 72ff0816e4c4 | 86/890/695621c57499 | 6c3bd7a94cd8 |
| 241 | CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md | 552830d984fc / ab2c0aa2b58f | 87/912/48100fbcfb90 | 25544a03d0f5 |
| 242 | CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md | 06253f424db5 / 88e127c54bf8 | 86/747/c5228d82c802 | 5314f607ffe3 |
| 243 | CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md | 041d0332cc3b / e3fec1f57ba6 | 86/611/29ac49105174 | 0a3221cc08a6 |
| 244 | CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md | 4909d7899add / bee5d0f4515a | 86/592/d77eb8a0ac11 | fbca3834dbeb |

## 逐笔六列签账

旧 232 笔按 I244.L221–452 原序，末签 I244.L507 / fbca3834dbeb。前 230 行核 I243.L234 起、AD243.L319 起和 D244.L504 起的行与值。下表新增一笔技术待证和三笔当期文档首退。ADn 为固定发表原审，文件在 agent-workspace/lead/MYOS2-LEAD-002/reviews/，各行给任务号、首次发表提交和当时物理行；原技术根用 D245.L15 的 source_versions 解析原路径，用本行所列版本、原键和窗签直接取数。

| 限定 ID | 245 独审处置 | 244 原判 / 再前原判 | 原审行及含尾签 | 初发原件与本期复核行 | 本席核实的原值或判据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L221 / 435b1ef68a62 · AD244.L306 / 435b1ef68a62 · I243.L234 / 380c9290701a | AD181@09e2f34ac907.L192 / 2644d8b50cdb，I181.L105；D245.L133 / caa30e1d1cbc | R181-01　C04 的独立区间量，OPEN。 固定首号 1048560 距独占上界 1048576 确有 16 个号位。…（AD181.L192 / 2644d8b50cdb） |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L222 / 08e85fe30a97 · AD244.L307 / 08e85fe30a97 · I243.L235 / 08142d5c64ed | AD181@09e2f34ac907.L194 / d519e98273f2，I181.L107；D245.L134 / b508839e9b7b | R181-02　三处历史身份的原文定位，OPEN。 主件 L346、348、349 的三个全限定历史标识均与原件相符，现有正…（AD181.L194 / d519e98273f2） |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L223 / d0f3bedf96f1 · AD244.L308 / d0f3bedf96f1 · I243.L236 / af3863ae61d9 | AD173@9f88faad1f52.L244 / 6708e689d57f，I173.L190；D245.L135 / c00257cf1d9b | 建议正式退回的范围是事实图与 DOT 中十五条值关系的类型，以及两条结果或返回边的分支条件。 合同 L66 要求两份表示区分…（AD173.L246 / 69f50fc1282b） |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L224 / b604043c9de8 · AD244.L309 / b604043c9de8 · I243.L237 / c86548b5b3c3 | AD174@1f892c961e2c.L243 / aec66a272b0d，I174.L158；D245.L136 / 6ae1a8f4846d | R174-01 · 待证清单自身漏列两份类型来源。 244 L68 要求逐件来源表与实际消费路径相合，公约 L20 将 in…（AD174.L243 / aec66a272b0d） |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L225 / 31da0c147fc4 · AD244.L310 / 31da0c147fc4 · I243.L238 / 34bd5b09b4a4 | AD175@a2dbc69c5058.L257 / f83df07467eb，I175.L169；D245.L137 / 46cd614f9599 | R175-01 · 局部闰年标志漏写余数等零。 正文 L215 说标志在世纪内年非零时取其模 4，否则取世纪号模 4。事实件…（AD175.L257 / f83df07467eb） |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L226 / e18268415f93 · AD244.L311 / e18268415f93 · I243.L239 / 7ef3f9d48617 | AD175@a2dbc69c5058.L259 / 5b982096b2eb，I175.L171；D245.L138 / d78b3d764a30 | R175-02 · 年份重标的加数被记作控制边。 normalize.year_guard 在事实件 L1567–1575…（AD175.L259 / 5b982096b2eb） |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L227 / 18c15f8356ad · AD244.L312 / 18c15f8356ad · I243.L240 / b95e166d4d89 | AD176@1e1ef89a2ac8.L220 / 0143815deb74，I176.L132；D245.L139 / 04d85ba37753 | R176-01 · 证据件的逐边提取记录缺字段值。 246 合同 L170、258 要求证据件记录从两种载体各自提取的五条旧…（AD176.L220 / 0143815deb74） |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L228 / 8234fdb68a60 · AD244.L313 / 8234fdb68a60 · I243.L241 / 6ed272dde425 | AD176@1e1ef89a2ac8.L222 / b20f3387abd8，I176.L134；D245.L140 / f2f02612bfe1 | R176-02 · 待证件的来源行段有两处缺口。 一处在 inherited_closed_items。该件 L360–36…（AD176.L222 / b20f3387abd8） |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L229 / 54a1a4adba06 · AD244.L314 / 54a1a4adba06 · I243.L242 / dea643cde362 | AD179@ee2b7f4f92fc.L193 / 27b00f6dd0ab，I179.L106；D245.L141 / 2796afff78e2 | R179-01　主件承接了三项历史待证，缺逐项标识。 正文 L226 写“负值转换、负右移与活动工具链边界沿原条目”。同件的…（AD179.L193 / 27b00f6dd0ab） |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L230 / 5faf51cb2014 · AD244.L315 / 5faf51cb2014 · I243.L243 / ac39af22ddb6 | AD179@ee2b7f4f92fc.L195 / 9890ed8282d7，I179.L108；D245.L142 / 073ceb04b01f | R179-02　证据件的来源头缺少实际解析的两份图。 证据件 L637 明列取数文件，L670、695、720、747 的两…（AD179.L195 / 9890ed8282d7） |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L231 / 7db6eec5145d · AD244.L316 / 7db6eec5145d · I243.L244 / 67bbab45ae41 | AD183@bb6bf400ba90.L195 / 74f2e936028d，I183.L111；D245.L143 / a069535569a6 | k.guard_zero.value_expr 把 (x & 0x7f)2 命名为 row。对 K02 第四次解析的 x=0…（AD183.L197 / 483eb29578f3） |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L232 / 1db996d5a8fd · AD244.L317 / 1db996d5a8fd · I243.L245 / 6330d59a79e5 | AD184@ac29315d3aa9.L230 / a86447ce40ff，I184.L143；D245.L144 / da52dc3b2919 | R184-01 判闭条件。 在获授权的补正件中，七例各有带稳定例号的可读主表和可解析末色字段，标明原稿对应的行及短 Blob…（AD184.L230 / a86447ce40ff） |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L233 / ae9c6fd0df5e · AD244.L318 / ae9c6fd0df5e · I243.L246 / 29c444156cee | AD184@ac29315d3aa9.L240 / e5e9f583c0d8，I184.L153；D245.L145 / 32ea62055137 | R184-02 判闭条件。 补正的维护者说明和两份机器可读图都要能读出三笔的次序、相同覆盖范围及每元素按该字形位二选一。以…（AD184.L240 / e5e9f583c0d8） |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L234 / 361a9aad2022 · AD244.L319 / 361a9aad2022 · I243.L247 / cd78bf5caaf7 | AD185@8a9405be31cf.L262 / 22102fc210b1，I185.L176；D245.L146 / b8f129449dcf | 255 L315 要求每项输入在实际消费它的文件中给出仓库相对路径、固定版本、原物理行和用途。发表证据件 L704–712、…（AD185.L264 / 404d80e5ee4f） |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L235 / 75fad5bd8cbf · AD244.L320 / 75fad5bd8cbf · I243.L248 / 4a8b5116cdde | AD186@0887d2907f15.L308 / dd82f4e47f49，I186.L221；D245.L147 / 59516bf1cbee | 合同 L330 要求在证据头部和实际读数段各自能定位主表及两图。证据头部 L525–553、611–639 已准确登记主表完…（AD186.L310 / bfb0d6e22e4d） |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L236 / cf5b05ab859e · AD244.L321 / cf5b05ab859e · I243.L249 / 41ba5f15c038 | AD186@0887d2907f15.L314 / 40e6dd393a07，I186.L227；D245.L148 / 23ea2152bb83 | 索引 L438–458 的 M186 记录绑定了正确的主表和版本。其用途及 L736 的索引说明均列有“三处出处导航”。登记…（AD186.L316 / be3aa7369a3a） |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L237 / 1c59cf16307e · AD244.L322 / 1c59cf16307e · I243.L250 / 48d93a5f6f83 | AD187@831878d0be43.L191 / 96686a5dffcc，I187.L104；D245.L149 / b3fdf2d2e3fd | - R187-01，七案及合计的事实件行段待在对应表处补正。（AD187.L191 / 96686a5dffcc） |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L238 / cbb6444bb15a · AD244.L323 / cbb6444bb15a · I243.L251 / fcb890d467c2 | AD188@476080339aea.L251 / 340d89fd0581，I188.L161；D245.L150 / 02371026db10 | R188-01 OPEN。证据件与索引遗漏图证据键表的取数行。 两件分别报告“未解证据键”为零。25 条边有 76 次引用，…（AD188.L251 / 340d89fd0581） |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L239 / 8de28e60f9d6 · AD244.L324 / 8de28e60f9d6 · I243.L252 / eb680c74ac3b | AD188@476080339aea.L255 / 5fbc4cbd9cff，I188.L165；D245.L151 / 05b2c46e6a87 | R188-02 OPEN。两份历史来源的版本记录有值，读账漏列了提供这些值的原行。 本批延期件 L396–418 复用了 1…（AD188.L255 / 5fbc4cbd9cff） |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L240 / 39662f745501 · AD244.L325 / 39662f745501 · I243.L253 / 55cd23c7c147 | AD188@476080339aea.L259 / 399550f4bbdc，I188.L169；D245.L152 / 767a6b070969 | R188-03 OPEN。三条历史签闭把当时的判闭检查放在重开栏。 本批延期件 L340、350、360 延续 187 原文…（AD188.L259 / 399550f4bbdc） |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L241 / 0486e8bd0fb3 · AD244.L326 / 0486e8bd0fb3 · I243.L254 / 6e742cff7b4b | AD190@fd514e880535.L239 / 35c0d1313273，I190.L153；D245.L153 / 8bc44bfe7b82 | R190-01 OPEN。事实件的原字表示在两种实际读取器间有差异。 PyYAML 6.0.3 将 G02、G03、G04、…（AD190.L239 / 35c0d1313273） |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L242 / 2ff52ed6d65b · AD244.L327 / 2ff52ed6d65b · I243.L255 / 52e056834c5e | AD190@fd514e880535.L243 / ee80a424f084，I190.L157；D245.L154 / 39ef2dd28130 | R190-02 OPEN。证据键 C_ID 的用途把调用写为“三个参数”。 实际语句的四个实参按序为 dev、&tf、(vo…（AD190.L243 / ee80a424f084） |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L243 / 396c678a91ee · AD244.L328 / 396c678a91ee · I243.L256 / 0bd5de4104db | AD190@fd514e880535.L247 / 770699ad6b2a，I190.L161；D245.L155 / 7617782465e4 | R190-03 OPEN。索引的两项具名取数区间缺少所称数据。 第一项在索引 L94–95 将“六件规格、独审核法和发表回读…（AD190.L247 / 770699ad6b2a） |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L244 / 95c638fd7ca3 · AD244.L329 / 95c638fd7ca3 · I243.L257 / d4dd841e3e84 | AD191@5390b44ae1b7.L263 / a8f5ccd426d9，I191.L175；D245.L156 / addcac1b67d9 | R191-01 OPEN。本批索引对双图版本的取数入口缺失版本行。 MANIFEST.md L184 的来源登记和 L743…（AD191.L263 / a8f5ccd426d9） |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L245 / 95cbfe2a323e · AD244.L330 / 95cbfe2a323e · I243.L258 / 4db36fab05cd | AD191@5390b44ae1b7.L267 / 1408b3e48fef，I191.L179；D245.L157 / 7387acbb8180 | R191-02 OPEN。本批事实件把七个不同源码区间的用途登记为同一组数据。 facts-and-boundaries.y…（AD191.L267 / 1408b3e48fef） |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L246 / d66339a433ce · AD244.L331 / d66339a433ce · I243.L259 / ba8945b9706c | AD192@6187c9b07a86.L268 / aab82aa92b57，I192.L181；D245.L158 / 2946dc58b250 | R192-01 OPEN。索引把四条具体取数用途登记到单行标题、输入或部分计数。 本席分别从 input_versions.…（AD192.L268 / aab82aa92b57） |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L247 / 33803603eaba · AD244.L332 / 33803603eaba · I243.L260 / 48b230eefcf6 | AD192@6187c9b07a86.L279 / 06f0c3cdbc7f，I192.L192；D245.L159 / 84f8528cec7b | R192-02 OPEN。作者的正文链接复核少计了证据 L1498 的第二个链接。 作者冻结自检短摘要为 cfa956678…（AD192.L279 / 06f0c3cdbc7f） |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L248 / 96d375e6829b · AD244.L333 / 96d375e6829b · I243.L261 / 2986ad8185d9 | AD193@9fd9d54f51f3.L264 / 6eddc732473b，I193.L179；D245.L160 / a709e8f16bf6 | R193-01 OPEN。 全 ID 为 CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R19…（AD193.L264 / 6eddc732473b） |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L249 / 6d9619840d2a · AD244.L334 / 6d9619840d2a · I243.L262 / 5fa235ebc3a7 | AD194@8ee2bf4e7572.L255 / 0aceca4ee197，I194.L170；D245.L161 / 5c58c53c6f1f | R194-01 OPEN。 完整 ID 为 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-…（AD194.L255 / 0aceca4ee197） |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L250 / ddcd70f06acd · AD244.L335 / ddcd70f06acd · I243.L263 / 5535f8776d86 | AD194@8ee2bf4e7572.L259 / ae2d3adaa11c，I194.L174；D245.L162 / 335c2087865b | R194-02 OPEN。 完整 ID 为 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-…（AD194.L259 / ae2d3adaa11c） |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L251 / c55c2646bd97 · AD244.L336 / c55c2646bd97 · I243.L264 / 5f28bc0cae09 | AD195@caebeb9420c1.L183 / 971a9920fc0a，I195.L97；D245.L163 / 8d95b206c9d0 | - R195-01（AD195.L183 / 971a9920fc0a） |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L252 / a1d6c7f450ba · AD244.L337 / a1d6c7f450ba · I243.L265 / 397d084540ab | AD195@caebeb9420c1.L184 / f0b8c80d40de，I195.L98；D245.L164 / c2376ab4df62 | - R195-02（AD195.L184 / f0b8c80d40de） |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L253 / f38878162abe · AD244.L338 / f38878162abe · I243.L266 / 0695360622ca | AD196@5b549d906a7a.L182 / 81608a1affa2，I196.L95；D245.L165 / c2e1d23bbbb6 | - R196-01（AD196.L182 / 81608a1affa2） |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L254 / 35f2108e675b · AD244.L339 / 35f2108e675b · I243.L267 / 4301e2643af0 | AD196@5b549d906a7a.L183 / 724e06683400，I196.L96；D245.L166 / 76dc24435d99 | - R196-02（AD196.L183 / 724e06683400） |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L255 / 833dbf615d9b · AD244.L340 / 833dbf615d9b · I243.L268 / 4a5c0660c276 | AD196@5b549d906a7a.L184 / dfef80870240，I196.L97；D245.L167 / 34c6542aa431 | - R196-03（AD196.L184 / dfef80870240） |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L256 / 595ea9820c09 · AD244.L341 / 595ea9820c09 · I243.L269 / e7a771b69a4d | AD197@dcf12cf07ceb.L173 / 623074807bc2，I197.L83；D245.L168 / ec738bd6327c | - R197-01（AD197.L173 / 623074807bc2） |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L257 / 710f4e9b062f · AD244.L342 / 710f4e9b062f · I243.L270 / 21b49e2337d0 | AD197@dcf12cf07ceb.L174 / b2122e97c176，I197.L84；D245.L169 / a7d96053821f | - R197-02（AD197.L174 / b2122e97c176） |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L258 / cc50ed233674 · AD244.L343 / cc50ed233674 · I243.L271 / b3b91027fea7 | AD197@dcf12cf07ceb.L175 / b720cd1fc66c，I197.L85；D245.L170 / 2122c5ee5f7b | - R197-03（AD197.L175 / b720cd1fc66c） |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L259 / 24eaadf39506 · AD244.L344 / 24eaadf39506 · I243.L272 / 85e4fa4d568b | AD197@dcf12cf07ceb.L176 / b9fdddd9c64a，I197.L86；D245.L171 / 58fffd311451 | - R197-04（AD197.L176 / b9fdddd9c64a） |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L260 / 95d00027bff6 · AD244.L345 / 95d00027bff6 · I243.L273 / bc3b3540698d | AD197@dcf12cf07ceb.L177 / 7482f4b70f07，I197.L87；D245.L172 / 04ae6ed39aca | - R197-05（AD197.L177 / 7482f4b70f07） |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L261 / 4e97c615baba · AD244.L346 / 4e97c615baba · I243.L274 / 3725bad99ffc | AD198@5777d7682374.L136 / 83739dedeebe，I198.L45；D245.L173 / aa53cf386dfd | - R198-01（AD198.L136 / 83739dedeebe） |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L262 / c31d272f9f2a · AD244.L347 / c31d272f9f2a · I243.L275 / 417d17433a38 | AD198@5777d7682374.L137 / d97c7b88bea0，I198.L46；D245.L174 / 5ccc2b6f72d0 | - R198-02（AD198.L137 / d97c7b88bea0） |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L263 / 4f723e336cb3 · AD244.L348 / 4f723e336cb3 · I243.L276 / ff9b5d3f1261 | AD198@5777d7682374.L138 / c0a61107992b，I198.L47；D245.L175 / 180e265be634 | - R198-03（AD198.L138 / c0a61107992b） |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L264 / e19530a09587 · AD244.L349 / e19530a09587 · I243.L277 / acf7b74a64cf | AD198@5777d7682374.L139 / c5f4dd7473aa，I198.L48；D245.L176 / 11d6a28d3899 | - R198-04（AD198.L139 / c5f4dd7473aa） |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L265 / 573e5a83088b · AD244.L350 / 573e5a83088b · I243.L278 / a1c929f2b885 | AD199@42ee771ca3c9.L136 / c64913321c1e，I199.L45；D245.L177 / e65dfcc260f5 | - R199-01（AD199.L136 / c64913321c1e） |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L266 / 2356f2ad3831 · AD244.L351 / 2356f2ad3831 · I243.L279 / 880f4581574a | AD199@42ee771ca3c9.L137 / 22e368408737，I199.L46；D245.L178 / 230fd7c260f9 | - R199-02（AD199.L137 / 22e368408737） |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L267 / bdee20cf68db · AD244.L352 / bdee20cf68db · I243.L280 / d82ab9e4d169 | AD199@42ee771ca3c9.L138 / 4343548b2427，I199.L47；D245.L179 / 19138e0eea51 | - R199-03（AD199.L138 / 4343548b2427） |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L268 / 7efd40f30747 · AD244.L353 / 7efd40f30747 · I243.L281 / 1cf35136d16e | AD199@42ee771ca3c9.L139 / a1d130891aca，I199.L48；D245.L180 / 4f0f60a30242 | - R199-04（AD199.L139 / a1d130891aca） |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L269 / 571b437f5714 · AD244.L354 / 571b437f5714 · I243.L282 / 8c8f9caece59 | AD199@42ee771ca3c9.L140 / 7fd6ba58db07，I199.L49；D245.L181 / 1f4ff153f42a | - R199-05（AD199.L140 / 7fd6ba58db07） |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L270 / fd8174725536 · AD244.L355 / fd8174725536 · I243.L283 / a1c120528461 | AD200@d2e3f4811b40.L138 / fd149786d0aa，I200.L47；D245.L182 / ed7e056fe72b | - R200-01（AD200.L138 / fd149786d0aa） |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L271 / fa1a20595b0f · AD244.L356 / fa1a20595b0f · I243.L284 / 9faa4f10b751 | AD200@d2e3f4811b40.L139 / f6847ec59796，I200.L48；D245.L183 / ed5c55d7d245 | - R200-02（AD200.L139 / f6847ec59796） |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L272 / f49c08870851 · AD244.L357 / f49c08870851 · I243.L285 / 91d93c2cc79c | AD200@d2e3f4811b40.L140 / 2f662d66c765，I200.L49；D245.L184 / 37721b3e63b8 | - R200-03（AD200.L140 / 2f662d66c765） |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L273 / 4965c5f9e014 · AD244.L358 / 4965c5f9e014 · I243.L286 / abaf3e570e74 | AD200@d2e3f4811b40.L141 / 0a3003decf0f，I200.L50；D245.L185 / 7e089b705125 | - R200-04（AD200.L141 / 0a3003decf0f） |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L274 / 5a3832e53ada · AD244.L359 / 5a3832e53ada · I243.L287 / 856cc056daf0 | AD201@17cb6029fc54.L162 / 3a52510fce96，I201.L71；D245.L186 / 04cb4b0ec003 | - R201-01 至 R201-05 的修订与逐项具名复核。（AD201.L162 / 3a52510fce96） |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L275 / c0f82a41d40d · AD244.L360 / c0f82a41d40d · I243.L288 / 61dc09bfbb0c | AD201@17cb6029fc54.L232 / d7aacfdbccdd，I201.L141；D245.L187 / 61e0aa0f7686 | 2. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02　OPEN。 主表 L228 报告…（AD201.L232 / d7aacfdbccdd） |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L276 / 67d688e602ee · AD244.L361 / 67d688e602ee · I243.L289 / d8a6872ed40e | AD201@17cb6029fc54.L233 / e875bbd4dd30，I201.L142；D245.L188 / d1098905c4af | 3. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03　OPEN。 索引 L36 的 f…（AD201.L233 / e875bbd4dd30） |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L277 / 5f181b1b0e86 · AD244.L362 / 5f181b1b0e86 · I243.L290 / 045c764f3c63 | AD201@17cb6029fc54.L234 / 79b10483344c，I201.L143；D245.L189 / 5af376e641a0 | 4. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04　OPEN。 主表 L39、事实…（AD201.L234 / 79b10483344c） |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L278 / 9729ffb099ea · AD244.L363 / 9729ffb099ea · I243.L291 / 61b7a070fa52 | AD201@17cb6029fc54.L235 / be9e03c2b5d6，I201.L144；D245.L190 / a0020f54452e | 5. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05　OPEN。 事实的 11 个 K…（AD201.L235 / be9e03c2b5d6） |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L279 / 04d649d2718e · AD244.L364 / 04d649d2718e · I243.L292 / d96d02664452 | AD202@76ec37945991.L264 / 4b134f3834d2，I202.L174；D245.L191 / 44f61926a2a4 | 1. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01　OPEN。 成品事实图的 c…（AD202.L264 / 4b134f3834d2） |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L280 / 7167f6cabb03 · AD244.L365 / 7167f6cabb03 · I243.L293 / 382d8ddbc3ac | AD202@76ec37945991.L265 / 6af74244276b，I202.L175；D245.L192 / 33a1f59a767b | 2. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02　OPEN。 索引 L158…（AD202.L265 / 6af74244276b） |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L281 / 2964e81235c5 · AD244.L366 / 2964e81235c5 · I243.L294 / 166cdd1733e4 | AD202@76ec37945991.L266 / e04a468f53a0，I202.L176；D245.L193 / 8bbd5b889f46 | 3. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03　OPEN。 DOT 的 br…（AD202.L266 / e04a468f53a0） |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L282 / 9e50ca354fbd · AD244.L367 / 9e50ca354fbd · I243.L295 / 738f799a99cc | AD203@966254729c45.L265 / b33eaca2c8a9，I203.L171；D245.L194 / 28af36e1dfc6 | 1. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01　OPEN。 F203 L74…（AD203.L265 / b33eaca2c8a9） |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L283 / 0df5d9bfda93 · AD244.L368 / 0df5d9bfda93 · I243.L296 / 371a48ff8cb1 | AD203@966254729c45.L266 / cb4debd6c601，I203.L172；D245.L195 / 4cf0e61142a5 | 2. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02　OPEN。 索引 L38、L4…（AD203.L266 / cb4debd6c601） |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L284 / aceed37b6eb5 · AD244.L369 / aceed37b6eb5 · I243.L297 / 5a1addc449d5 | AD203@966254729c45.L267 / af2795739b19，I203.L173；D245.L196 / c12fda2efaa5 | 3. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03　OPEN。 I203 L42…（AD203.L267 / af2795739b19） |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L285 / 28720dd73e0d · AD244.L370 / 28720dd73e0d · I243.L298 / e6ff89ff57e3 | AD203@966254729c45.L268 / 67becfce931b，I203.L174；D245.L197 / 10f2d20c9ab4 | 4. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04　OPEN。 D203 L152…（AD203.L268 / 67becfce931b） |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L286 / 41bd0e9b066d · AD244.L371 / 41bd0e9b066d · I243.L299 / 4b9e90343c09 | AD203@966254729c45.L269 / a67025239f9b，I203.L175；D245.L198 / 57176c85da7b | 5. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05　OPEN。 主表 L30、事实…（AD203.L269 / a67025239f9b） |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L287 / 9e988cc2046d · AD244.L372 / 9e988cc2046d · I243.L300 / fb3c0dc1277b | AD204@53e9f690119e.L207 / c90f6cc0bd63，I204.L119；D245.L199 / 9970085637b8 | CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01　OPEN，签署人 MYOS2-L…（AD204.L207 / c90f6cc0bd63） |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L288 / 546e68febb3a · AD244.L373 / 546e68febb3a · I243.L301 / f61ce5d1ae14 | AD205@ab7c231e3cc5.L341 / 7316ae793714，I205.L255；D245.L200 / ba42f06e38dc | 上述已登记范围的字节摘要、各来源文件的长度、LF、Git Blob、原署或身份行字面均已复开。296 个可从本件头部解码的跨…（AD205.L341 / 7316ae793714） |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L289 / fc94b6eeb46d · AD244.L374 / fc94b6eeb46d · I243.L302 / de4142d4bca6 | AD205@ab7c231e3cc5.L303 / 5066e4cd8fba，I205.L217；D245.L201 / 4e95f0bb8141 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02　OPEN。D205 L45–52 的…（AD205.L303 / 5066e4cd8fba） |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L290 / a6a753fbe4a3 · AD244.L375 / a6a753fbe4a3 · I243.L303 / 76d79e7a0ed3 | OD174.L51–67 / 56456540ca82 @b1399c949365 /evidence_boundaries/0；D245.L202 / 153fb4b9f79d | 独立；原根 10 字段 / 3 有序判据，根值签 8f7f3b7c4389。BCD 常量探针及活动头属整数表示，探针产物没有两端 K/F 的实读。 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L291 / a9eddd097768 · AD244.L376 / a9eddd097768 · I243.L304 / 8bcfac820058 | OD174.L68–82 / 4777fd42503f @b1399c949365 /evidence_boundaries/1；D245.L203 / 1572ae938ed4 | 独立；原根 10 字段 / 3 有序判据，根值签 dd82110248ee。RTC 同时点的日历与 BCD 模式只约束日历值；端点的容忍原码不从 RTC 时钟换算。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L292 / 0f4aa894590a · AD244.L377 / 0f4aa894590a · I243.L305 / cf8da411ff40 | OD175.L527–546 / f9ae19f9c959 @3221fd6694e9 /evidence_boundaries/0；D245.L204 / b6294f6cd248 | 独立；原根 11 字段 / 3 有序判据，根值签 f61fb0ce4690。正秒日期换算的活动入口、目标代码与诊断属于历法；两端 C 的退出码无日期语义。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L293 / 91dd303f6894 · AD244.L378 / 91dd303f6894 · I243.L306 / 25b007a61b4c | OD175.L547–562 / c29f337548a2 @3221fd6694e9 /evidence_boundaries/1；D245.L205 / b1e1fc5453b7 | 独立；原根 10 字段 / 3 有序判据，根值签 47066cde47cb。负秒、世纪及 TZ 观察解释日历取值，既不分 E/RP 也不能证明 L0s/L1 实际时序。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L294 / bc372f6457ca · AD244.L379 / bc372f6457ca · I243.L307 / b13e9805513d | OD176.L474–493 / 81d43d608ab2 @bebc77514916 /evidence_boundaries/0；D245.L206 / 6f957c384b4b | 独立；原根 10 字段 / 3 有序判据，根值签 54a253f60c28。宽乘积联合体的低高字布局由编译与 ABI 决定；本批两个 C 是两个物理配置来源。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L295 / 043d0cf72a99 · AD244.L380 / 043d0cf72a99 · I243.L308 / b908c079b313 | OD176.L494–508 / 3cbbccd83692 @bebc77514916 /evidence_boundaries/1；D245.L207 / 942eb21b46f1 | 独立；原根 10 字段 / 3 有序判据，根值签 8df9cbf6797d。s64 幅值、缩放位移和除数范围是算术入口条件；C[17:15] 仍须从指定端的原字取得。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L296 / e81566fae9b5 · AD244.L381 / e81566fae9b5 · I243.L309 / f7f40433eab7 | OD177.L841–875 / 1adf4dc58399 @b96fa017a84c /evidence_boundaries/0；D245.L208 / 33350d18dbe5 | 独立；原根 11 字段 / 3 有序判据，根值签 8ca506a36211。取整宏的实际分支和机器指令不标识一个 PCIe 物理连接的对端。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L297 / 99e06f6b487b · AD244.L382 / 99e06f6b487b · I243.L310 / 90d2b2337219 | OD177.L876–898 / 9202cfcf5af9 @b96fa017a84c /evidence_boundaries/1；D245.L209 / 6473030499c2 | 独立；原根 11 字段 / 3 有序判据，根值签 9171b2985fd6。负整数、零步长与副作用调用关乎取整；本批模板为定宽无符号普通值和有序槽消费。 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L298 / a37234af38b1 · AD244.L383 / a37234af38b1 · I243.L311 / 4a7920eda2b4 | OD178.L472–506 / 588cf47ee207 @44222d7c168a /evidence_boundaries/0；D245.L210 / b2795d124330 | 独立；原根 12 字段 / 3 有序判据，根值签 2bd643613bef。旋转宏位宽和活动类型决定循环移位；本批在 C/T 上仅抽取固定位，不读旋转定义。 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L299 / f358e3a46601 · AD244.L384 / f358e3a46601 · I243.L312 / 8eea3789a497 | OD178.L507–540 / a8b895ad6c59 @44222d7c168a /evidence_boundaries/1；D245.L211 / 6b1cbb1a5839 | 独立；原根 12 字段 / 3 有序判据，根值签 116441e01f78。越正范围的同宽转换须实编译定义；V15 的高位作为 u32/u16 原位保留，无有符号转换。 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L300 / 55a8861dfc8e · AD244.L385 / 55a8861dfc8e · I243.L313 / c2d1314fa818 | OD178.L541–569 / 8cabcfcb68b4 @44222d7c168a /evidence_boundaries/2；D245.L212 / 4c2e9c43ab80 | 独立；原根 12 字段 / 3 有序判据，根值签 e72d0750ef4d。负值右移填充依实现；两端 C 的退出码取 u32，任何题外符号填充均未进入。 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L301 / 118fb39bcaff · AD244.L386 / 118fb39bcaff · I243.L314 / 3e8a3772d372 | OD178.L570–602 / 8660d3953c3f @44222d7c168a /evidence_boundaries/3；D245.L213 / a25a736bc176 | 独立；原根 12 字段 / 3 有序判据，根值签 bfa745a2b46e。索引型旋转及副作用见证依旧调用；双端原槽索引给自能力起点，与旋转位索引无关。 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L302 / a75108a5e994 · AD244.L387 / a75108a5e994 · I243.L315 / 5b5a06345061 | OD179.L733–773 / b693c5f7f138 @6ffe327fdab7 /current_evidence_boundaries/0；D245.L214 / 07705dbb1fea | 独立；原根 11 字段 / 3 有序判据，根值签 4a7a30f5305e。GUID 对齐、填充和 ABI 的端序不提供 E/RP 配置字节归属，B 只拆题给整数。 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L303 / ee3fdbf82c2a · AD244.L388 / ee3fdbf82c2a · I243.L316 / 568bcd34fce4 | OD179.L774–814 / 731c3e534b2f @6ffe327fdab7 /current_evidence_boundaries/1；D245.L215 / d3f0918b1d76 | 独立；原根 11 字段 / 3 有序判据，根值签 39b9bd87383a。磁盘或固件 GUID 的高低段与分区解析不足以取两端 C/T 的实际快照。 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L304 / c55a1379cae0 · AD244.L389 / c55a1379cae0 · I243.L317 / 8133facae89e | OD180.L507–545 / 697552d90a76 @341c0ed276d6 /new_technical_items/0；D245.L216 / 296c7d15395d | 独立；原根 11 字段 / 3 有序判据，根值签 995ce3ec923b。ELF 头对象布局和地址 ABI 定的是装载输入，而两个 PCI 角色来自各自 F[7:4]。 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L305 / 95645620a40a · AD244.L390 / 95645620a40a · I243.L318 / ccef6d74a17d | OD180.L546–568 / 26e503ca2de4 @341c0ed276d6 /new_technical_items/1；D245.L217 / 60e158dbc792 | 独立；原根 11 字段 / 3 有序判据，根值签 e924ed2b54f8。ELF 符号字节、重定位与装载事件没有时钟请求位或直接链路消费者。 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L306 / 5ad0ec70a02e · AD244.L391 / 5ad0ec70a02e · I243.L319 / 002764d7601d | OD181.L799–853 / 1ec50249dd4a @f604678d9ef1 /new_technical_gaps/0；D245.L218 / 465eb274cf51 | 独立；原根 12 字段 / 3 有序判据，根值签 9c8e65a25001。dev_t 主次号区分设备节点；本批需要两个 PCI 功能及连接关系，不能借用设备号拆分。 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L307 / 8a725e6bede4 · AD244.L392 / 8a725e6bede4 · I243.L320 / 69186284f955 | OD181.L854–904 / 589d566503fe @f604678d9ef1 /new_technical_gaps/1；D245.L219 / aa9e419ce318 | 独立；原根 11 字段 / 3 有序判据，根值签 c7e1dbd6eae1。磁盘登记、分区与节点回调证明块设备链，而非同次源自两端的 C/T 字宽与次序。 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L308 / cbd9437e69e3 · AD244.L393 / cbd9437e69e3 · I243.L321 / 6fdb32b2b365 | OD182.L777–793 / 2b2c5cde6d76 @792c5000c8c5 /new_technical_gaps/0；D245.L220 / cfff5353d8e8 | 独立；原根 11 字段 / 3 有序判据，根值签 f9f47b6a7550。PCI 类分派的翻译单元、活动宏和诊断只见构建路线；运行时两端传统起点及角色仍需另证。 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L309 / 4abf0cc2873f · AD244.L394 / 4abf0cc2873f · I243.L322 / 2ad10168a286 | OD182.L794–809 / 111b38787c92 @792c5000c8c5 /new_technical_gaps/1；D245.L221 / b6014ab3e733 | 相关；原根 11 字段 / 3 有序判据，根值签 3d3788020dbc。同功能 BDF 和采样环境可共用；VH/Hword/S 是厂商设备、头型和类分派，缺第二端与 K/F/D/C/… |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L310 / e9dfe0089c58 · AD244.L395 / e9dfe0089c58 · I243.L323 / 6a97e40994fd | OD183.L736–754 / 416366a97e86 @e6afac9fce0a /new_technical_gaps/0；D245.L222 / 0364bc4bf0da | 独立；原根 11 字段 / 3 有序判据，根值签 0afb35d5afb4。键码表和字符集构建只能解释扫描码映射，不能标出配置空间中的时钟请求掩码。 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L311 / 275a832e03e6 · AD244.L396 / 275a832e03e6 · I243.L324 / 3e54dac3539c | OD183.L755–770 / f4db8f7a5d4a @e6afac9fce0a /new_technical_gaps/1；D245.L223 / aee86f95c22a | 独立；原根 11 字段 / 3 有序判据，根值签 ca4b72d80ce2。键盘取码的 IRQ、队列及用户复制有各自事件来源，不能证 CLKREQ 或链路状态进出。 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L312 / 48f3d673e7cd · AD244.L397 / 48f3d673e7cd · I243.L325 / d526fa9109b5 | OD184.L1088–1098 / f067e1e05d03 @2c5f2b3a0c4c /new_technical_gaps/0；D245.L224 / 732faeff6335 | 独立；原根 11 字段 / 3 有序判据，根值签 8606b5863a0a。TTY 位置输出的类型与字符集属字符对象；不会选择 E/RP 的 ASPM 字段。 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L313 / 32b3d0c36524 · AD244.L398 / 32b3d0c36524 · I243.L326 / 8fd41b998fd9 | OD184.L1099–1109 / ecd7329838b4 @2c5f2b3a0c4c /new_technical_gaps/1；D245.L225 / a370e321d8e0 | 独立；原根 11 字段 / 3 有序判据，根值签 722b5a6623c7。TTY 投递和回调次序证明端到端字符行为，不给 PCIe 两端的原始读序。 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L314 / daceb86d8655 · AD244.L399 / daceb86d8655 · I243.L327 / 2614e6a1428e | OD184.L1110–1120 / 7955c3a7a7f2 @2c5f2b3a0c4c /new_technical_gaps/2；D245.L226 / aa8fe682b3f9 | 独立；原根 11 字段 / 3 有序判据，根值签 f149f8e51306。帧缓冲 pitch、容量和可视变化只定图像，不能提供 Link Control 的实际使用。 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L315 / bc5c55baab4a · AD244.L400 / bc5c55baab4a · I243.L328 / 636ce8ef990f | OD185.L1869–1892 / bcd81c7cf655 @3e453ef865ee /new_technical_gaps/0；D245.L227 / 463db980eb60 | 独立；原根 11 字段 / 3 有序判据，根值签 bb24931b2e8d。errno 平台宏、诊断与实链接符号决定错误名，其出现不能确认两端传统 0x10。 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L316 / d068e0a23f59 · AD244.L401 / d068e0a23f59 · I243.L329 / 4915858a5089 | OD185.L1893–1908 / 3e5c74b88cf8 @3e453ef865ee /new_technical_gaps/1；D245.L228 / 4ed19ebd12c7 | 独立；原根 11 字段 / 3 有序判据，根值签 1d3bf9bb6518。err_ptr 的调用与日志输出不能恢复两端控制是否真的被诊断使用。 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L317 / 8e3d15b2645a · AD244.L402 / 8e3d15b2645a · I243.L330 / 9dfeb49fb11e | OD186.L3733–3748 / 559cc037ee23 @a920ec4d1014 /new_technical_gaps/0；D245.L229 / 75605af70451 | 独立；原根 11 字段 / 3 有序判据，根值签 59eb2c2532dc。位图补集处理内存有界域；本批只把各端 C 的两支持位相交。 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L318 / c1e7d2f4c5f8 · AD244.L403 / c1e7d2f4c5f8 · I243.L331 / 92a89040f7bf | OD186.L3749–3764 / 742018361e7a @a920ec4d1014 /new_technical_gaps/1；D245.L230 / e23c1985644c | 独立；原根 11 字段 / 3 有序判据，根值签 e186bf0abdf6。位图实参同址、副作用和常量传播与两个 PCI 功能即便基址同数仍分空间不同。 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L319 / 6113f46a3ea7 · AD244.L404 / 6113f46a3ea7 · I243.L332 / f2bb1c8efef4 | OD186.L3765–3781 / deff99067b86 @a920ec4d1014 /new_technical_gaps/2；D245.L231 / 813b26e3e7b4 | 独立；原根 11 字段 / 3 有序判据，根值签 4616ba43d896。软件位图清零作用于目标对象；V03/V15 的零是给定读值，未发生清零操作。 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L320 / 4ddc161bf2a7 · AD244.L405 / 4ddc161bf2a7 · I243.L333 / 3f652eec9e07 | OD187.L908–923 / 171c4102cb71 @c7ec472fb901 /new_technical_gaps/0；D245.L232 / 64664cf3dc14 | 独立；原根 11 字段 / 3 有序判据，根值签 b663144fe8c9。FAT 短名校验字节与其活动编译无法给出传统能力内偏移或角色跟随守卫。 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L321 / e16e30ff21d2 · AD244.L406 / e16e30ff21d2 · I243.L334 / 96e0db8f5a62 | OD187.L924–939 / 7017848c1caf @c7ec472fb901 /new_technical_gaps/1；D245.L233 / 5ac741cd7563 | 独立；原根 11 字段 / 3 有序判据，根值签 35096968716b。短名槽、拷贝长度和盘面字节不包含双端 Link Capabilities 及其消费者。 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L322 / 95c0ee4f0ef9 · AD244.L407 / 95c0ee4f0ef9 · I243.L335 / a11f044ad206 | OD188.L930–940 / 61798bf7a2ff @40460128d004 /new_technical_gaps/0；D245.L234 / 2220126a2d9f | 独立；原根 11 字段 / 3 有序判据，根值签 38f414ec9979。ATA 容量整数 ABI 与装入对象不同于 PCIe 的定宽字和端别。 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L323 / 92af2909a2d5 · AD244.L408 / 92af2909a2d5 · I243.L336 / 74a1f5fda5b3 | OD188.L941–951 / 52a8c694e7f2 @40460128d004 /new_technical_gaps/1；D245.L235 / 5ba11eea267c | 独立；原根 11 字段 / 3 有序判据，根值签 d2ef394cb780。IDENTIFY 的 n_sectors 旧值、清零、回填不能推出实际链路状态或 CLKREQ。 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L324 / bf0fa811a7d7 · AD244.L409 / bf0fa811a7d7 · I243.L337 / 60061c5175c8 | OD189.L2126–2160 / 7d91989865cc @e8a607809191 /new_technical_gaps/0；D245.L236 / 24ea04eb8b45 | 独立；原根 11 字段 / 3 有序判据，根值签 637a16f5c419。ATA 命名入口与字符集是字符串生成对象，不证明两次 F 的物理配对。 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L325 / dbf1c6fe64c0 · AD244.L410 / dbf1c6fe64c0 · I243.L338 / 25c4cee6a8a0 | OD189.L2161–2189 / 1bdccdb849c3 @e8a607809191 /new_technical_gaps/1；D245.L237 / 8a5c49a91f9b | 独立；原根 11 字段 / 3 有序判据，根值签 5f438cc55ea1。探测索引 j 和节点名只追 ATA 磁盘；不能代替端点/根端口 BDF 及控制槽记录。 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L326 / a11cb8f0a9e4 · AD244.L411 / a11cb8f0a9e4 · I243.L339 / b3313c816a37 | OD190.L913–928 / cf4b5504dec9 @06c13a4e7176 /new_technical_gaps/0；D245.L238 / 7f2767d128b8 | 独立；原根 11 字段 / 3 有序判据，根值签 b8d34f9f2787。ATA 扇区几何的活动定义和链接决定扇区单位，ASPM 原码没有扇区长度解释。 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L327 / faea7c544b77 · AD244.L412 / faea7c544b77 · I243.L340 / cb7a7bdae462 | OD190.L929–943 / e1e5e305c849 @06c13a4e7176 /new_technical_gaps/1；D245.L239 / f1e07c923fb1 | 独立；原根 11 字段 / 3 有序判据，根值签 140f472a0385。同 qc 的几何字段和时序关乎命令构造，不读取 E/RP 的 C、T。 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L328 / c2fe5fbbf7cb · AD244.L413 / c2fe5fbbf7cb · I243.L341 / ab9f912c69c8 | OD191.L1920–1936 / b6d773508bb7 @bca848e9ff22 /new_technical_gaps/0；D245.L240 / 59321745413a | 独立；原根 11 字段 / 3 有序判据，根值签 bb9c87e3c93e。ATA 多扇区候选标志的头和目标对象无法选择 PCIe 两端 L0s/L1 的读者。 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L329 / df2d66cdf0c1 · AD244.L414 / df2d66cdf0c1 · I243.L342 / 49529ab12703 | OD191.L1937–1951 / a0a4c1a9adc5 @bca848e9ff22 /new_technical_gaps/1；D245.L241 / 815412698f63 | 独立；原根 11 字段 / 3 有序判据，根值签 5e438a401f48。W47/W59 与传输计数只证 ATA 同命令原字，缺第二功能、传统能力起点及采用轨迹。 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L330 / d682faf58c84 · AD244.L415 / d682faf58c84 · I243.L343 / 09118bc68577 | OD192.L3353–3399 / 61ecd11e0dca @5d728b2a17cd /new_technical_gaps/0；D245.L242 / bcb263c927f6 | 独立；原根 11 字段 / 3 有序判据，根值签 27fa5756e9f5。ATA taskfile 活动寄存器定义和调用者与 PCIe T[1:0] 的控制位无同一槽。 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L331 / 64edf631b36e · AD244.L416 / 64edf631b36e · I243.L344 / 9fadc4834d35 | OD192.L3400–3434 / e9505acc85e7 @5d728b2a17cd /new_technical_gaps/1；D245.L243 / 584c0b34907a | 独立；原根 11 字段 / 3 有序判据，根值签 a6d53dc8e1b7。HOB 高段及命令时序有单设备读序；不能替代两端许可的同链路 C/T 取样。 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L332 / ed92d7480623 · AD244.L417 / ed92d7480623 · I243.L345 / 5b23421108d3 | OD193.L266 / a9a5c78a2bc6 @6d5a42f56122 /new_technical_gaps/0；D245.L244 / 3cc93ef79b41 | 独立；原根 11 字段 / 3 有序判据，根值签 7706402024c7。ATA 缓存刷新前后 flags 说明命令和缓存路径，不能证明 CLKREQ 与退出码。 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L333 / cd56d3e58863 · AD244.L418 / cd56d3e58863 · I243.L346 / 4c8f39d6651e | OD194.L315 / 68bcd3d05fbc @1c334a46913b /new_technical_gaps/0；D245.L245 / 62fb4fbb603e | 独立；原根 11 字段 / 3 有序判据，根值签 490b3f3690c5。qc->tf.protocol 及被调命令入口不是由端口 F[7:4] 判的 PCIe 角色。 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L334 / 2af961cbf80c · AD244.L419 / 2af961cbf80c · I243.L347 / fb3c7718b4ee | OD195.L233 / 3ac724bd08d8 @5609a30d6b6b /new_technical_gaps/0；D245.L246 / c9d563104e8e | 独立；原根 11 字段 / 3 有序判据，根值签 a0cc8aa31ed4。W86/W119/W120 的诊断字与函数返回不携带两端电源字段或直接消费者。 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L335 / 1f7b901ddd85 · AD244.L420 / 1f7b901ddd85 · I243.L348 / 4683ac54b59e | OD196.L175 / 93e9c6b2e554 @c1f4a50dcee0 /new_technical_gaps/0；D245.L247 / 4a14b8badaf8 | 独立；原根 11 字段 / 3 有序判据，根值签 aedf8ebdd52e。SATA W76/W78 支持与使能为传输特性；ASPM 两端是另一组明确偏移和端别。 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L336 / 59fb3768daa5 · AD244.L421 / 59fb3768daa5 · I243.L349 / 0f6dd5f58179 | OD197.L252 / 44a31fb5f001 @cc6afad68774 /new_technical_gaps/0；D245.L248 / fe7ac8493685 | 独立；原根 12 字段 / 3 有序判据，根值签 e8ee4ff11fdf。ATA W206 和 SCT 消费结果缺另一个 PCI 功能、两份传统能力和采样次序。 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L337 / c3c4e429112a · AD244.L422 / c3c4e429112a · I243.L350 / 8c7f06851d6e | OD198.L418 / 9850985475bc @b726e21576be /new_technical_gaps/0；D245.L249 / b5bc096385a5 | 独立；原根 14 字段 / 5 有序判据，根值签 2513944c48ee。ATA u8 状态及三入口返回属于命令生命周期；没有端点 Link Control 或出态原证。 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L338 / bc713b8f1aff · AD244.L423 / bc713b8f1aff · I243.L351 / d4a4361000b3 | OD199.L170 / 48c16976fc83 @e0e958f2f59d /new_technical_gaps/0；D245.L250 / c9b4eae7af32 | 独立；原根 13 字段 / 5 有序判据，根值签 343279a3e580。ATA 四枚 IDENTIFY 字及缓存消费的观察没有 E 与 RP 的同链路控制捕获。 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L339 / 310b31c04d02 · AD244.L424 / 310b31c04d02 · I243.L352 / 25b3fde7aedb | OD200.L166 / cbcc3514c58f @1e3cea1b4afd /new_technical_gaps/0；D245.L251 / 4d31f6097f43 | 独立；原根 9 字段 / 2 有序判据，根值签 8b256f7bd3bd。大小写活动表、输入字节与输出映射是字符解释；B 的字节取位与分类表独立。 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L340 / d7ce06984cea · AD244.L425 / d7ce06984cea · I243.L353 / b7fb7c43e3ea | OD201.L174 / c6c452515dd3 @98129d5da5ed /new_technical_gaps/0；D245.L252 / 333b874d961f | 独立；原根 10 字段 / 1 有序判据，根值签 14e2fa89b303。页阶、页粒度和零值分支说明分配尺寸，不能提供 V06 的两个独立配置空间键。 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L341 / 4b39fb6f7e5f · AD244.L426 / 4b39fb6f7e5f · I243.L354 / 98030a81b388 | OD202.L148 / 871cf9a129ed @477102a8ac40 /new_technical_gaps/0；D245.L253 / de4051375b08 | 独立；原根 9 字段 / 2 有序判据，根值签 29f61b4e34aa。CPU 叶及四寄存器输出写同一结构；本批逻辑聚合来自两个 PCI 功能。 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L342 / d80bbcffe623 · AD244.L427 / d80bbcffe623 · I243.L355 / 3940c376625b | OD203.L152 / e3c29607255d @a057d8d960e4 /new_technical_gaps/0；D245.L254 / d282872fe4c4 | 独立；原根 11 字段 / 3 有序判据，根值签 0bbd90029865。CPUID 叶 08 的槽、页数与缓存结构只证 CPU，缺 PCIe ASPM 两端布局。 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L343 / 1bbb19e24794 · AD244.L428 / 1bbb19e24794 · I243.L356 / e6a77897023c | OD204.L158 / 84abf0e32ef0 @37f4f7283f87 /new_technical_gaps/0；D245.L255 / efb5fbc93519 | 独立；原根 12 字段 / 4 有序判据，根值签 1a4c5948d3ad。两次 CPU 子叶与输出掩码更新是 CPUID 状态链；不能证明 C[18] 与 T[8] 互相对应。 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L344 / 985da156648c · AD244.L429 / 985da156648c · I243.L357 / be84a07d8379 | OD205.L167 / e8652db29612 @8a36a195b4bd /new_technical_gaps/0；D245.L256 / 2b3bec98bede | 独立；原根 12 字段 / 4 有序判据，根值签 61720fa0d28d。dentry/inode 的模式与操作读者提供 VFS 对象语义，无配置空间或 E/RP 消费。 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L345 / 607db6ffd087 · AD244.L430 / 607db6ffd087 · I243.L358 / 9ac76a42dc95 | OD206.L683 / 7e915d0869d8 @f0a53e9be8cc /new_technical_gaps/0；D245.L257 / ac6208ba5550 | 独立；原根 12 字段 / 3 有序判据，根值签 c32441ab899a。文件系统类型、名字和登记链表不提供双端 K/F 的识别与取得顺序。 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L346 / 3ca6b8d82e28 · AD244.L431 / 3ca6b8d82e28 · I243.L359 / 7e6c51d6f2ec | OD207.L1209–1328 / 8ed20b9ab9c6 @b95a7b943914 /new_technical_gaps/0；D245.L258 / 3db0a2c489dd | 独立；原根 10 字段 / 3 有序判据，根值签 6845e27c2a60。statfs 输出来自超块回调和配额，不能解释退出时延原码或实际链路配对。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L347 / 346c9c97a13d · AD244.L432 / 346c9c97a13d · I243.L360 / 0ad0d952f66f | AD207@f29e226b2445.L266 / a53f82ead219，I207.L180；D245.L259 / 102f7315e529 | 逐件重新取版本和局部字节，顶层与嵌套的来源范围按六件顺序实核 43、180、176、176、1259、87 次，另核 D 的…（AD207.L266 / a53f82ead219） |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L348 / f85b6ca0156e · AD244.L433 / f85b6ca0156e · I243.L361 / 84b7007685f5 | AD207@f29e226b2445.L165 / 01ddc03e3429，I207.L79；D245.L260 / 43c87fcd0e38 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 · 三例根模式赋值的前值未知。 C27…（AD207.L165 / 01ddc03e3429） |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L349 / 8a93d118d997 · AD244.L434 / 8a93d118d997 · I243.L362 / 04e80def6387 | AD207@f29e226b2445.L266 / a53f82ead219，I207.L180；D245.L261 / e826c6d6dc22 | 逐件重新取版本和局部字节，顶层与嵌套的来源范围按六件顺序实核 43、180、176、176、1259、87 次，另核 D 的…（AD207.L266 / a53f82ead219） |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L350 / bccf8d6f10b1 · AD244.L435 / bccf8d6f10b1 · I243.L363 / d3e95a6cc277 | OD208.L5841 / dfd7258f4f33 @00c3e397cfe8 /history_records/129；D245.L262 / fb29c35121eb | 独立；原根 10 字段 / 3 有序判据，根值签 d33f818b71f6。tmpfs 父子 inode 与私有配额是创建结果，其对象归属不同于 PCIe 两端。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L351 / 750d7924aa95 · AD244.L436 / 750d7924aa95 · I243.L364 / 3509ee77699f | AD208@e3dbed8061ab.L157 / 532112340cfe，I208.L68；D245.L263 / ed8fff373b6a | - R208-01、R208-02、R208-03 依本原件列出的独立复核条件分别办理。（AD208.L157 / 532112340cfe） |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L352 / bac8b1166660 · AD244.L437 / bac8b1166660 · I243.L365 / 2b0eb3fee58c | AD208@e3dbed8061ab.L322 / ca807cc7ce1c，I208.L233；D245.L264 / e866e07d21fc | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02　两份图件的 F03 历史行缺本件…（AD208.L322 / ca807cc7ce1c） |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L353 / 3c37b6313d62 · AD244.L438 / 3c37b6313d62 · I243.L366 / b4289cc87e6b | AD208@e3dbed8061ab.L326 / 7992ece20ab8，I208.L237；D245.L265 / 0b01ec4e6ac9 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03　图的终点动作来源合写了不同入口。…（AD208.L326 / 7992ece20ab8） |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L354 / b466e96108eb · AD244.L439 / b466e96108eb · I243.L367 / 69e3fe5eef6c | OD209.L1210 / 3e8e152ad43e @c1aa06f3db5c /new_technical_gaps/0；D245.L266 / b6b120d1dd5f | 独立；原根 9 字段 / 2 有序判据，根值签 f1b39a7eff9f。两份 file、cursor/ctx 和目录回调虽有前缀次序，但没有任何 PCI 配置槽。 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L355 / 6204f5bb85f8 · AD244.L440 / 6204f5bb85f8 · I243.L368 / a58d4232aad5 | AD209@c851c1021562.L301 / 05bd903c103f，I209.L213；D245.L267 / d4f59a5836c4 | R209-01 判闭须分别按 A209、B209 的 W01 原行登记虚列的事件、实际短路和对应更正顺序，保留旧签。由后继独…（AD209.L301 / 05bd903c103f） |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L356 / 0e978bce2033 · AD244.L441 / 0e978bce2033 · I243.L369 / 2cf8df924951 | AD209@c851c1021562.L307 / bfb83861a1dd，I209.L219；D245.L268 / ce820dd88c66 | R209-02 判闭须以旧 A 与旧 DOT 分别保留实际使用点，对 15 次迭代各自列 dots 早返、直接取 H、执行空…（AD209.L307 / bfb83861a1dd） |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L357 / 492e3433e1f8 · AD244.L442 / 492e3433e1f8 · I243.L370 / 5b856f034542 | OD210.L187 / dc942d988a7c @70ec23a6e021 /new_technical_gaps/0；D245.L269 / ffffb654dd44 | 独立；原根 10 字段 / 3 有序判据，根值签 004ea9dcd936。挂载树上下探测的边界依 mountpoint 指针；不能推出 PCIe 物理链路的相对方。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L358 / 8d15b8466621 · AD244.L443 / 8d15b8466621 · I243.L371 / 42d0fa645cef | AD210@5e5f8bf45a27.L299 / 19066db19e7c，I210.L210；D245.L270 / f575b2050e87 | R210-01 判闭门。 逐路复开 210 冻结原件。每一探测分列父 mount、List_hdr_s  链头、嵌入 Lis…（AD210.L299 / 19066db19e7c） |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L359 / c3dcea245c18 · AD244.L444 / c3dcea245c18 · I243.L372 / 1a68781595b5 | AD210@5e5f8bf45a27.L303 / 492b4f374e4a，I210.L214；D245.L271 / febf87aa4d18 | R210-02 判闭门。 从旧 A、旧 DOT 各八个 E5 真实坐标开始，分别列源未达、已达未走以及每次真动作。保留 NS…（AD210.L303 / 492b4f374e4a） |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L360 / 31e947d674ed · AD244.L445 / 31e947d674ed · I243.L373 / cc13b9fe33ed | AD210@5e5f8bf45a27.L307 / 7cb94ea2b546，I210.L218；D245.L272 / 959dcdd98788 | R210-03 判闭门。 自 T 正文和字段反查实际消费，至少覆盖 Debug 配置、NS 的三处调用/返回、列表实际写前的…（AD210.L307 / 7cb94ea2b546） |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L361 / 0816f59bd12b · AD244.L446 / 0816f59bd12b · I243.L374 / 6d2ff8ddc2f9 | OD211.L201 / 21e8c5561356 @65bdd0f9361d /new_technical_gap；D245.L273 / 8d47eadb46fd | 独立；原根 10 字段 / 2 有序判据，根值签 8c43b93fa768。devtmpfs 根复用、mount 和清理回调的有序取值不能提供双端电源原字。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L362 / dade6d0ff824 · AD244.L447 / dade6d0ff824 · I243.L375 / d44a440b9a7b | AD211@435d601a7cec.L260 / c0c734d9cc1e，I211.L169；D245.L274 / a0a837c03d35 | R211-01 判闭门。 从两份各自的十四案分别列右值来源、左值自动变量、函数栈帧、类型、先后与赋值后值，复核上述每路 26…（AD211.L260 / c0c734d9cc1e） |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L363 / c4fe3265cd04 · AD244.L448 / c4fe3265cd04 · I243.L376 / 9bb072c6b4e8 | AD211@435d601a7cec.L262 / 1c7c6fb34f9a，I211.L171；D245.L275 / 990f28101801 | R211-02　当批消费件的直接出处和可逆取数。 A211 和 B211 各自的 24 个版本清单都没有 ENO，但 W01…（AD211.L262 / 1c7c6fb34f9a） |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L364 / f95c027df41e · AD244.L449 / f95c027df41e · I243.L377 / 25f7b552c9e9 | AD211@435d601a7cec.L266 / e889ad3f8d62，I211.L175；D245.L276 / 755f7c2d3665 | R211-03　R205 两笔历史裁定的结论字面。 D211 L193、194 的 decision 都写“本席签闭”，两行…（AD211.L266 / e889ad3f8d62） |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L365 / 5538539da0a9 · AD244.L450 / 5538539da0a9 · I243.L378 / af8e92ee6c8f | OD212.L505 / 619b032fd771 @3c125777367a /new_technical_gap；D245.L277 / cc5d2dd4693d | 独立；原根 11 字段 / 3 有序判据，根值签 fa51fb59e969。块设备登记前后查找以及 inode 绑定缺 PCIe 物理链路身份与寄存器地址。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L366 / 43ba6e16d491 · AD244.L451 / 43ba6e16d491 · I243.L379 / b03d9273a82e | AD212@c65c97b5e1a8.L272 / 5e7eb91df8b1，I212.L179；D245.L278 / 1a503f19b380 | R212-01 本批新增开放文档。 合同 E2/E7 要求 find_inode_fast 的实际返回分别落在锚终止或归属命…（AD212.L272 / 5e7eb91df8b1） |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L367 / 9738d84372d5 · AD244.L452 / 9738d84372d5 · I243.L380 / e0c84ff5cc05 | AD212@c65c97b5e1a8.L287 / 7a8082bfae7c，I212.L194；D245.L279 / 26d0eab05091 | R212-02 本批新增开放文档。 C01、C02、C03 都是合同直接调用。冻结 C 组的四个 call 行为两次 fin…（AD212.L287 / 7a8082bfae7c） |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L368 / 9ad273d2d148 · AD244.L453 / 9ad273d2d148 · I243.L381 / fface4958af7 | AD212@c65c97b5e1a8.L291 / c977d8e5341c，I212.L198；D245.L280 / 6cc6944c2093 | R212-03 本批新增开放文档。 T212 L149 先列 i_ino、i_rdev、bd_dev，紧接着称 bdev_a…（AD212.L291 / c977d8e5341c） |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L369 / 8f56f5cc66da · AD244.L454 / 8f56f5cc66da · I243.L382 / ceb37193e610 | OD213.L1976 / 3bf4e4068767 @ec37b2660cd3 /new_technical_gap；D245.L281 / cbc151f14719 | 独立；原根 10 字段 / 3 有序判据，根值签 db310495dc9a。cdev 跨主号结点和重查回调定字符设备映射；不解释 PCIe 电源状态配置。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L370 / 1e8da670ce93 · AD244.L455 / 1e8da670ce93 · I243.L383 / 74d68950f836 | AD213@00e629e46a3a.L264 / 2a996c00091b，I213.L170；D245.L282 / a50bfbec4be1 | R213-01 本次新增开放文档。 W08 在 MAP L116 见 p=NULL，E2 从事件 13 负责至事件 14 的…（AD213.L264 / 2a996c00091b） |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L371 / 4615386ac235 · AD244.L456 / 4615386ac235 · I243.L384 / 1d6510ef0628 | AD213@00e629e46a3a.L266 / 49438d40a6d0，I213.L172；D245.L283 / 47f77f63eb55 | R213-02 本次新增开放文档。 两图每一笔 write 都用了布尔 equal。S1 事件 17 的 P(Wide,0)…（AD213.L266 / 49438d40a6d0） |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L372 / d7a83a27a7c0 · AD244.L457 / d7a83a27a7c0 · I243.L385 / bc1d0479c9c1 | AD213@00e629e46a3a.L268 / 28e11067c637，I213.L174；D245.L284 / 135d45ed20ed | R213-03 本次新增开放文档。 D L1976 的 U213-01 静态见证给两路 W01、W02、W04、W05、W0…（AD213.L268 / 28e11067c637） |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L373 / 97a14fbc7136 · AD244.L458 / 97a14fbc7136 · I243.L386 / 2800a0c17e3f | OD214.L3200 / 7c7ff8eb5892 @ab5082b86f47 /new_technical_gap/gates；D245.L285 / 172043981955 | 独立；原根 10 字段 / 3 有序判据，根值签 79308c4196e0。hlist 的前驱槽/结点迁移是内存指针关系，不能推得 E/RP 电源字段配对。 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L374 / 7ef587f9dcc7 · AD244.L459 / 7ef587f9dcc7 · I243.L387 / 1c15ba7cbc88 | AD214@37b5348b63c1.L262 / 1b30894f23d3，I214.L171；D245.L286 / 7fe8b09f902f | R214-01 本批新增开放文档。 T L1169、1170、1176、1177 把宏实参写成 READ_ONCE(&J.f…（AD214.L262 / 1b30894f23d3） |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L375 / 2710a1324ad4 · AD244.L460 / 2710a1324ad4 · I243.L388 / c9496c97d892 | AD214@37b5348b63c1.L264 / 0835db67c110，I214.L173；D245.L287 / 6ee76af49872 | R214-02 本批新增开放文档。 C284 L970 要求 D 在静态见证只留部分步骤时提供 omitted_fields…（AD214.L264 / 0835db67c110） |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L376 / 3210b5d6c9cd · AD244.L461 / 3210b5d6c9cd · I243.L389 / e0d072c28e08 | D215.L4917 / 694ff0864d25 @db74f81d30f9 /new_technical_gap/gate；D245.L288 / 741d9c8e4609 | 独立；原根 10 字段 / 4 有序判据，根值签 b66822d9a2f5。G.part0、i_size 与扫描容量分别计单位，不等价于无时单位的 ASPM 原码。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L377 / 7a497ec8ee89 · AD244.L462 / 7a497ec8ee89 · I243.L390 / f0a19593cc0b | AD215@10d0cab62e60.L301 / f3d70f07312c，I215.L207；D245.L289 / d6820b3041a1 | R215-01 本批新增开放文档。 两图把 IS_ERR_VALUE 的 macro_result 类型填 bool。A 的…（AD215.L301 / f3d70f07312c） |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L378 / 5d3556bc176d · AD244.L463 / 5d3556bc176d · I243.L391 / 1a829b3a1410 | AD215@10d0cab62e60.L303 / ca5c342c28a8，I215.L209；D245.L290 / 9feeda80a39f | R215-02 本批新增开放文档。 T L350 把 dev_t 8388611、fmode_t 1 写成 C02 调用 d…（AD215.L303 / ca5c342c28a8） |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L379 / 906babd56b42 · AD244.L464 / 906babd56b42 · I243.L392 / 47308a217a0a | AD215@10d0cab62e60.L305 / df738465767f，I215.L211；D245.L291 / b6019a77eb84 | R215-03 本批新增开放文档。 旧 64 个技术 ID 已逐项重新打开。U197-01 的 D L4797 与 E L4…（AD215.L305 / df738465767f） |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L380 / a41039bd9f15 · AD244.L465 / a41039bd9f15 · I243.L393 / c1b722ffe4a0 | AD215@10d0cab62e60.L307 / 036e46a32931，I215.L213；D245.L292 / 90e167b1f31f | R215-04 本批新增开放文档。 T L363 陈述当批已分别取案名、结果、十五个调用、十二个完整动作补正，并陈述新增 U…（AD215.L307 / 036e46a32931） |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L381 / 6e0499fb94fe · AD244.L466 / 6e0499fb94fe · I243.L394 / 92cbb0e45c32 | D216.L3735 / f5251389869a @d4b4805b5cd6 /new_technical_gap；D245.L293 / 14e1d1a36ba8 | 独立；原根 11 字段 / 4 有序判据，根值签 7b4d3df48b24。队列移尾、查找及两端摘链的“两端”为链表端点，不是两份 PCI 功能空间。 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L382 / 3ccaffff4dd9 · AD244.L467 / 3ccaffff4dd9 · I243.L395 / bffc5a593247 | AD216@fb4ade2a42e6.L158 / 31e1eb0d5b57，I216.L66；D245.L294 / ccb4563b9b6e | - R216-01 按真实场景修正两图四次 S/C 区间移尾的入口出处，并把 W 表中准备、删除各自绑定到两路实际操作。（AD216.L158 / 31e1eb0d5b57） |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L383 / 618130fdebd7 · AD244.L468 / 618130fdebd7 · I243.L396 / 8804160255c1 | AD216@fb4ade2a42e6.L159 / 55b1cb8e3719，I216.L67；D245.L295 / 23e4995d61d6 | - R216-02 逐件补全 U216-01 的 28 份见证、42 个操作摘要的结果字段和逐步载荷省略差集。（AD216.L159 / 55b1cb8e3719） |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L384 / cd9dddb4261d · AD244.L469 / cd9dddb4261d · I243.L397 / ebfecc1bea20 | D217.L117 / 7bfa733e546e @aac6ed240413 /new_technical_gap；D245.L296 / 047ff8ec5cc6 | 相关；原根 14 字段 / 4 有序判据，根值签 60fb208fa4f6。设备 BDF 与配置读背景可合用；旧八字段及独立 X 不给两个传统 0x10 基址、F 角色、D/C/T 或配… |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L385 / a07f0f8d6706 · AD244.L470 / a07f0f8d6706 · I243.L398 / 76582bfa6f9d | AD217@9f65da6ac127.L272 / 29fee60cecc9，I217.L181；D245.L297 / b463ca2079a5 | R217-01 本批新增开放文档。 C287 L334 要求各件的实际用途有本件固定行窗。A217 的八案 E5/E6 在…（AD217.L272 / 29fee60cecc9） |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L386 / 7979c38669ca · AD244.L471 / 7979c38669ca · I243.L399 / 00b586e5a61d | AD217@9f65da6ac127.L274 / d5f59ce6774b，I217.L183；D245.L298 / 05fd0f6a4ec0 | R217-02 本批新增开放文档。 E217 L332 主张 I216 整件在 AD216 唯一嵌入，以 I216 L219…（AD217.L274 / d5f59ce6774b） |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L387 / 49b259e22082 · AD244.L472 / 49b259e22082 · I243.L400 / f2f2573e1d23 | AD217@9f65da6ac127.L276 / 103cf0d73b21，I217.L185；D245.L299 / 828570bad37d | R217-03 本批新增开放文档。 C287 L330 要求 D 的两图六份静态见证按实际写明展示、定位及省略的内容。D21…（AD217.L276 / 103cf0d73b21） |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L388 / 216007b5d3de · AD244.L473 / 216007b5d3de · I243.L401 / 95221c2a1026 | D218.L461 / 4f0134a95f8c @de0a3519c60a /new_technical_gap；D245.L300 / c24cb9509c9a | 独立；原根 15 字段 / 4 有序判据，根值签 a4b5f1e9db81。FAT 的 i_mode/i_attrs 写回关联文件元数据，与双端 Link Capabilities/Co… |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L389 / b8eb1e81779f · AD244.L474 / b8eb1e81779f · I243.L402 / a9a1d220aba0 | AD218@4efb1ded810c.L293 / 6a3115fd872f，I218.L203；D245.L301 / d46f29b0bf92 | R218-01 本批新增开放文档。 E218 L248、251 报告 216、217 各由原作者和 X16 两套留件回读。L…（AD218.L293 / 6a3115fd872f） |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L390 / be80b7528961 · AD244.L475 / be80b7528961 · I243.L403 / a491f6f2bbc1 | AD218@4efb1ded810c.L297 / 9ef82aeeafc4，I218.L207；D245.L302 / 12e73c25f741 | R218-02 本批新增开放文档。 M218 L265 落款上海 10:23:55，原行短摘要 00006d0b5f04。L…（AD218.L297 / 9ef82aeeafc4） |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L391 / dbf394689f08 · AD244.L476 / dbf394689f08 · I243.L404 / 162a04a5b43d | AD218@4efb1ded810c.L299 / cfd32a3ebf4c，I218.L209；D245.L303 / bd3ebe6aab37 | R218-03 本批新增开放文档。 D218 L436 的 U211-01 条目可回开 OD211 L201 /new_te…（AD218.L299 / cfd32a3ebf4c） |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L392 / c2ecd8b33736 · AD244.L477 / c2ecd8b33736 · I243.L405 / c4a70f6d7dfe | D219.L469 / c4fbd28055fc @10f03c00a907 /new_technical_gap；D245.L304 / b507dfc37eae | 独立；原根 15 字段 / 4 有序判据，根值签 867cf2a232e8。UID/GID 投影及 CONFIG_MULTIUSER 选择解释凭据值，不能观察对应 PCI 角色或控制原字… |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L393 / ab419f59aad1 · AD244.L478 / ab419f59aad1 · I243.L406 / 7269dbcae411 | AD219@4b8a76aaa23b.L238 / f6c6ad8a273f，I219.L148；D245.L305 / 68d24c96b662 | R219-01 本批新增开放文档。 EXEC-79 交回单 public_summary（整单 SHA 短12 0e7c19…（AD219.L238 / f6c6ad8a273f） |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L394 / cbc1d3f88b79 · AD244.L479 / cbc1d3f88b79 · I243.L407 / 198b1307dfd5 | AD219@4b8a76aaa23b.L240 / b02fcf1d181e，I219.L150；D245.L306 / f5fa37fcc67a | R219-02 本批新增开放文档。 M219 L195 对整词查询作出“仅指 U L32”的断言，本件 L27–63 的出典…（AD219.L240 / b02fcf1d181e） |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L395 / 9f9402f901c8 · AD244.L480 / 9f9402f901c8 · I243.L408 / 9e34b73c63d1 | AD219@4b8a76aaa23b.L242 / 421ece9462c8，I219.L152；D245.L307 / 0a4f3e758a56 | R219-03 本批新增开放文档。 M219 L206 把六件核回与交回实刻指向作者交回凭据。该单 L21、22 分别载 c…（AD219.L242 / 421ece9462c8） |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L396 / b9c28217f08d · AD244.L481 / b9c28217f08d · I243.L409 / e13cc0c575c5 | D220.L118 / 1f37f2fb67bd @b66fb134d84a /new_technical_gap；D245.L308 / e2975291f721 | 独立；原根 15 字段 / 4 有序判据，根值签 a315c367aeaf。worker 的 nice 入口与 Q 字段属于调度语义，与时钟请求或链路延迟分组无关。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L397 / 97fa3cf08341 · AD244.L482 / 97fa3cf08341 · I243.L410 / 92d00a041b16 | AD220@0de5284423b3.L347 / 67516b299f9a，I220.L257；D245.L309 / 60936ab4adf5 | R220-01 本批新增开放文档。 T220 L66（2780d44f4fac）称“L705 先把格式传入 format_w…（AD220.L347 / 67516b299f9a） |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L398 / e7e4c7f2f7df · AD244.L483 / e7e4c7f2f7df · I243.L411 / 96c117f0a997 | AD220@0de5284423b3.L349 / 7b1b5b105f54，I220.L259；D245.L310 / 602f92ca6620 | R220-02 本批新增开放文档。 D220 L38（c3df84e8d81c）的 old_proof_preserved.…（AD220.L349 / 7b1b5b105f54） |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L399 / acbbfd8acd88 · AD244.L484 / acbbfd8acd88 · I243.L412 / e0ee331c110e | AD220@0de5284423b3.L351 / cc207fb15896，I220.L261；D245.L311 / bee2c197bb8c | R220-03 本批新增开放文档。 D220 L37（6358f908f24e）把 historical_root_anch…（AD220.L351 / cc207fb15896） |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L400 / 073a72c64a89 · AD244.L485 / 073a72c64a89 · I243.L413 / 328861d9e5d3 | D221.L302 / f2f9f8742b97 @9810123f7254 /new_technical_gap；D245.L312 / 584b82a2075c | 独立；原根 20 字段 / 4 有序判据，根值签 6f925db0a783。folio 首位、阶与基页的物理邻接不能证明两个 PCI 功能处于同一连接。 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L401 / 4df94790eded · AD244.L486 / 4df94790eded · I243.L414 / f5e8255840bb | AD221@2fd93f4a9be7.L338 / 54e4a67a5d8b，I221.L248；D245.L313 / fd1f28391327 | R221-01 本批新增开放文档。 两图 H1 在第四个 operation 把位号和地址登记为 enum pageflag…（AD221.L338 / 54e4a67a5d8b） |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L402 / d3628cad5fcc · AD244.L487 / d3628cad5fcc · I243.L415 / e901c0c99404 | AD221@2fd93f4a9be7.L344 / 1d77cc601441，I221.L254；D245.L314 / 1afc6af5505b | R221-02 本批新增开放文档。 冻结 D221 L302 的 /new_technical_gap/first_reco…（AD221.L344 / 1d77cc601441） |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L403 / f049b211364d · AD244.L488 / f049b211364d · I243.L416 / 663f4f2a0cc2 | D222.L367 / 83d85f2133a7 @bff88e261b48 /new_technical_gap；D245.L315 / 06e19359bb18 | 相关；原根 20 字段 / 4 有序判据，根值签 a6084042f26a。BDF 可复用为区分 E 与 RP；单功能坐标和显示前缀没有配对物理拓扑、两个能力起点或电源位采用顺序。 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L404 / a9cd8a985d39 · AD244.L489 / a9cd8a985d39 · I243.L417 / 1f0484a1bcd4 | AD222@d5076b113920.L237 / 461c83fc62bc，I222.L151；D245.L316 / 6ab3af86fdf5 | P L143–145 的三行均是行注释，使用域号和带点号的另一格式模板。该窗 157 B、3 LF、5 TAB，摘要 3d7…（AD222.L239 / e63a71363ad7） |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L405 / 030836a3fb25 · AD244.L490 / 030836a3fb25 · I243.L418 / 6b9c60f90437 | D223.L395 / 7aa15f6b03a5 @f87b6085b1a0 /new_technical_gap；D245.L317 / f5ce013880dc | 独立；原根 22 字段 / 4 有序判据，根值签 05a2b4941f9f。待处理和屏蔽信号字产生编号选择；不提供 L0s/L1 支持交集的两端来源。 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L406 / 89a02b0fdc4f · AD244.L491 / 89a02b0fdc4f · I243.L419 / 908bb60bfab1 | AD223@030112e58c5a.L235 / 01ac9dea09d4，I223.L150；D245.L318 / 44d2a35f5589 | 293 要求把内层初始 int 0、两个原字及过滤逐层追踪，并逐格区分定义和实际消费。A、B 均在八个实取 L1 和四个实取…（AD223.L237 / e4aee88c3795） |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L407 / 5adf5bbbfcdc · AD244.L492 / 5adf5bbbfcdc · I243.L420 / 5ffb7cf4656e | D224.L416 / 6e3d503a5491 @1031eea0aeac /new_technical_gap；D245.L319 / d4e8cb08139b | 独立；原根 22 字段 / 4 有序判据，根值签 73074900d600。FAT 短目录项半字和簇号属于盘面条目；不能代替两个能力基址和原样 u32/u16。 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L408 / cccbea39e4eb · AD244.L493 / cccbea39e4eb · I243.L421 / ee4b2c782e40 | AD224@f7e839029ad0.L316 / aaef8157cfc4，I224.L231；D245.L320 / ad02f75c8417 | R224-01（本席首登，OPEN）限于报告对前件已签时刻的出典。T L38 给出 D_frozen_at，T L33 的…（AD224.L316 / aaef8157cfc4） |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L409 / 7603c2852f25 · AD244.L494 / 7603c2852f25 · I243.L422 / fe3f2090d2c0 | D225.L40 / f7ae2f8afa7d @edd14796a535 /new_technical_gap；D245.L321 / 7339f81c3d54 | 独立；原根 22 字段 / 4 有序判据，根值签 1084b4edd2c7。信号字初终、哨兵和有序编辑涉及实际变更；本批仅有普通数值的与集与拆取。 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L410 / 7a5de6642713 · AD244.L495 / 7a5de6642713 · I243.L423 / a61a192f7053 | AD225@189fa8eb9d48.L327 / c6d0fe0b0893，I225.L243；D245.L322 / 591c1aeb5b28 | 本批新增开放文档。 固定 exec edd14796a535 的 M L43 将本批作者冻结账列为 113/1/75/189…（AD225.L329 / 25c7c707c472） |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L411 / 25aaec4c6ac4 · AD244.L496 / 25aaec4c6ac4 · I243.L424 / 58a8c396e607 | D226.L43 / bc1f93b071ab @24f58445072b /new_technical_gap；D245.L323 / 6dd1f4fb5ed5 | 独立；原根 22 字段 / 4 有序判据，根值签 211c5fea6056。工作线程池查询与回收只确定软件线程，缺 PCI 配置读者和链路状态相关任务。 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L412 / c1b3f80ff15b · AD244.L497 / c1b3f80ff15b · I243.L425 / e232c06c7c03 | AD226@f136ed264db4.L335 / 83f7d7486c76，I226.L248；D245.L324 / d047261caf99 | R226-01 和 R226-02 构成本批 D00-226。作者实际冻结仍为 114/1/76/191，作者签闭数 0。此…（AD226.L335 / 83f7d7486c76） |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L413 / 6f9c454b9e4f · AD244.L498 / 6f9c454b9e4f · I243.L426 / 604ec587a607 | AD226@f136ed264db4.L325 / 143b8f31d06b，I226.L238；D245.L325 / 2446a408022e | R226-02 · 历史签署索引的精确键解析为不同类型。 D226 L49 的 /original_source_signa…（AD226.L325 / 143b8f31d06b） |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L414 / 699ba94b2ce7 · AD244.L499 / 699ba94b2ce7 · I243.L427 / 4fa7caa682c2 | D227.L41 / 5a277a45ec9c @4e2486c25b41 /new_technical_gap；D245.L326 / 2a9cfc939508 | 独立；原根 20 字段 / 4 有序判据，根值签 9251654122be。E820 表的内存区间和诊断类型不表达两个 PCI 功能的角色/偏移或链接关系。 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L415 / ffd16dd1043a · AD244.L500 / ffd16dd1043a · I243.L428 / e1749ddb1183 | AD227@9f45df56fa73.L286 / abc5f09a9170，I227.L201；D245.L327 / 4e0759761e74 | 判闭须由后继新增的 T 和 D 补正分别重开上述消费位置、固定合同和未改的 FIRST227。把首次实际留下的空行保作历史原…（AD227.L286 / abc5f09a9170） |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L416 / 2ea3e73830ff · AD244.L501 / 2ea3e73830ff · I243.L429 / 1a3009cb94d4 | D228.L43 / b6be043c02b3 @653a77340578 /new_technical_gap；D245.L328 / 569b3590ff71 | 独立；原根 20 字段 / 5 有序判据，根值签 03c696df0804。clocksource 的 N 和可选 C 给换算/跨度；两端 L0s/L1 的原码没有由此可用的实际时延。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L417 / 5283cb6457d6 · AD244.L502 / 5283cb6457d6 · I243.L430 / 405bfdfa0684 | AD228@4ebd588472de.L343 / 1c41aa18a4a5，I228.L255；D245.L329 / 37873f386baf | D00-228 开放 R228-01、R228-02、R228-03。上述补正限文档。Technical 为 PASS_BO…（AD228.L343 / 1c41aa18a4a5） |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L418 / 9f588d622e23 · AD244.L503 / 9f588d622e23 · I243.L431 / 573554afab0a | AD228@4ebd588472de.L343 / 1c41aa18a4a5，I228.L255；D245.L330 / 05766249affb | D00-228 开放 R228-01、R228-02、R228-03。上述补正限文档。Technical 为 PASS_BO…（AD228.L343 / 1c41aa18a4a5） |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L419 / bd0cab03c4ef · AD244.L504 / bd0cab03c4ef · I243.L432 / aac030801008 | AD228@4ebd588472de.L341 / f3b708bd47e0，I228.L253；D245.L331 / 1a8cde3820f2 | CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 · 六条金丝雀原行…（AD228.L341 / f3b708bd47e0） |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L420 / d3e30f2dc90e · AD244.L505 / d3e30f2dc90e · I243.L433 / b45e8566a164 | D229.L44 / 982ee9bada3a @bbab61ed8fc5 /new_technical_gap；D245.L332 / a5ba5aa924ee | 独立；原根 20 字段 / 5 有序判据，根值签 b09ec91bb14f。ktime 纳秒输入和布尔比较只证时间接口；CLKREQ 是各端独立 C 位/T 位，缺同链路时序观察。 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L421 / 9b075ef4e3a7 · AD244.L506 / 9b075ef4e3a7 · I243.L434 / 98cb0e3016b9 | AD229@4196f1a33f6c.L373 / 3349431ea37a，I229.L287；D245.L333 / 37695d2ffe3d | 本席首次登记 CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01，签为本批新增开…（AD229.L375 / 4be5691ebe90） |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L422 / 9056d4241a94 · AD244.L507 / 9056d4241a94 · I243.L435 / d269b1d3bdb9 | D230.L43 / 7842da0ce81f @a17d072bca0f /new_technical_gap；D245.L334 / f01de2024c02 | 独立；原根 20 字段 / 5 有序判据，根值签 0055965cf4e1。FAT 游标的入口、步距和布尔只证目录迭代；一个缺原槽与游标终止不同。 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L423 / 5133fe4e8df8 · AD244.L508 / 5133fe4e8df8 · I243.L436 / a9f9311f3f60 | AD230@cc53830f3725.L666 / c580d5753e5d，I230.L582；D245.L335 / e37fedc250b8 | D00-229 单签已闭。D00-230 的开放项为 R230-01。229 审后 121/1/79/201，230 作者冻…（AD230.L666 / c580d5753e5d） |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L424 / 8526a7f194cf · AD244.L509 / 8526a7f194cf · I243.L437 / ca5da85a7c99 | D231.L44 / 4a1db84c7b3b @93e971b89b89 /new_technical_gap；D245.L336 / 1ffb514c4c6b | 独立；原根 20 字段 / 5 有序判据，根值签 2e93a17c455e。VFS inode/superblock flags 的查询和读取顺序没有 PCI 配置读或功能端别。 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L425 / 65368db0f61e · AD244.L510 / 65368db0f61e · I243.L438 / 9af38dc8b762 | AD231@eedaccd8a4c3.L153 / aa8a272fabd6，I231.L68；D245.L337 / 183cf8938b80 | R231-01 首登由本席签署，技术模型通过。补正时保留原窗及其历史用途，在后继件逐一登记上述五个实格所在的源键、窗、类型、…（AD231.L153 / aa8a272fabd6） |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L426 / 0198bad739fa · AD244.L511 / 0198bad739fa · I243.L439 / 2628ecb04416 | D232.L39 / b68a07fa1147 @96d61c257a5b /new_technical_gap；D245.L338 / 140d6655ea03 | 相关；原根 20 字段 / 5 有序判据，根值签 b5d39ecf57b4。PCI 总线、配置读回调和 BDF 可共享；根表回调的基础/扩展路由不含两端 K/F 和实际 D/C/T 语义… |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L427 / 94ecb9de9f6e · AD244.L512 / 94ecb9de9f6e · I243.L440 / 99594db28412 | AD232@54addc3422bf.L162 / 71bd8bc7a4b3，I232.L76；D245.L339 / beb9cd857d00 | D232 L4120 的 /retained_historical_graphs/B 整行含尾为 74583/1/0/0，S…（AD232.L164 / f869fce4ed80） |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L428 / 95b8330aa53c · AD244.L513 / 95b8330aa53c · I243.L441 / 876fe10095a1 | AD232@54addc3422bf.L127 / 07ec85adcd63，I232.L41；D245.L340 / a06697f50397 | - R232-02 待将 U232-01 首笔和发表件的三行窗与 C302 L431 授权实质句的独立含尾切片相连。（AD232.L127 / 07ec85adcd63） |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L429 / 060f1cb0216b · AD244.L514 / 060f1cb0216b · I243.L442 / 16f2a7c177ef | D233.L460–480 / 3e204b809a49 @1887885a9b4a /new_technical_gap；D245.L341 / 7b2a1cef4c08 | 独立；原根 20 字段 / 5 有序判据，根值签 940ec51ef5c9。ATA 深度、软件标签和固定端口内部槽不提供传统 PCIe 链路两端的状态控制。 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L430 / 49ee3b519008 · AD244.L515 / 49ee3b519008 · I243.L443 / 3b56e47f2dfd | AD233@32f69d0dab5a.L127 / cb6744d2bfd3，I233.L40；D245.L342 / cfea64feae98 | - R233-01 待从 FIRST226、FIRST227 各重开 17 处关联、14 个去重物理窗，补回原版、行窗、类型…（AD233.L127 / cb6744d2bfd3） |
| MyOS2:234:U234-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L431 / c452a0aff5ba · AD244.L516 / c452a0aff5ba · I243.L444 / 23bc0dd1abc6 | D234.L455–475 / 297e975d3efc @18df5fdb3297 /new_technical_gap；D245.L343 / cb1bc14d07aa | 相关；原根 20 字段 / 5 有序判据，根值签 ec1c9aa3eefe。共享 PCIe 功能身份；旧扩展表的 C/V/D1/D2 及长度/后继属于扩展头，不能替代传统 0x10 的两… |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L432 / cf64b09e69f9 · AD244.L517 / cf64b09e69f9 · I243.L445 / 80887fa79005 | AD234@5921852b2a59.L175 / 1b50408e40bc，I234.L90；D245.L344 / 976dc8b8b7c7 | R234-01 首次正式退回。后继在新交付中保留上述五组实发 review、逐格真实源键、正确内外行、字节及保序值，记录自身…（AD234.L175 / 1b50408e40bc） |
| MyOS2:235:U235-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L433 / e67c52fbba65 · AD244.L518 / e67c52fbba65 · I243.L446 / 6b014c70d98e | D235.L465–485 / eb5296da3e9c @86f1323a969d /new_technical_gap；D245.L345 / 24c2ffd5b22c | 相关；原根 20 字段 / 5 有序判据，根值签 5d4196bf0a55。同端 C+0x0c 可共享其实际原字；旧只用 C[9:0]、+0x12 状态和 +0x2c 向量。仍缺第二端配… |
| MyOS2:236:U236-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L434 / d86262f646bd · AD244.L519 / d86262f646bd · I243.L447 / ef2d8c6c9235 | D236.L441–461 / df6bdd331424 @360b02f915bb /new_technical_gap；D245.L346 / ce4bd2dfeac5 | 相关；原根 20 字段 / 5 有序判据，根值签 14b06fb8400e。配置头可认同功能；BAR/ROM 及 64 位伴槽属于映射，不能代替各自能力内的 Link Capabilit… |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L435 / e9316b572082 · AD244.L520 / e9316b572082 · I243.L448 / 3e1c2d938ca6 | AD236@1746af8b7482.L153 / b8aed4c5a0ee，I236.L70；D245.L347 / a29ca65ade84 | D 的新技术门使用四个不同位置。D236.L459 的 /new_technical_gap/related_prior_s…（AD236.L155 / 0b0ce501d9e6） |
| MyOS2:237:U237-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L436 / ee26e350a219 · AD244.L521 / ee26e350a219 · I243.L449 / c9c455cd64f0 | D237.L465–485 / 3ba99d4f6807 @e355cab05900 /new_technical_gap；D245.L348 / 5f9351c4eafc | 相关；原根 20 字段 / 5 有序判据，根值签 174af5241ef6。根端口可和 PCI 桥共用身份；桥窗口半字及范围只定转发，同物理配对和端点电源原字须另证。 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L437 / a1c3b83ce646 · AD244.L522 / a1c3b83ce646 · I243.L450 / 142d4d7146cf | AD237@5c0d1e365d34.L177 / c14d1b809db3，I237.L91；D245.L349 / 0ae92e9b920b | E237.L28 的 /consumption_index/symbol_search 给出 12 个符号在三个版本的文件数…（AD237.L179 / c000eab4f60d） |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L438 / f3ffaf99c2d1 · AD244.L523 / f3ffaf99c2d1 · I243.L451 / a6c146125874 | AD237@5c0d1e365d34.L209 / c62d07ae3a5a，I237.L123；D245.L350 / 661198b1fff1 | FIRST237.L5264 的 /first_comparison/MyOS2:236:U236-01/original_…（AD237.L211 / 6b2570bbe8b5） |
| MyOS2:238:U238-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L439 / 1bb47c0ddb15 · AD244.L524 / 1bb47c0ddb15 · I243.L452 / 5649bc085200 | D238.L8252–8272 / 561780e99b54 @4d0667cc35aa /new_technical_gap；D245.L351 / c34e0bdb770d | 相关；原根 20 字段 / 5 有序判据，根值签 342720843c7a。可共享功能与电源观察背景；旧传统 0x01 PMC/PMCSR 解释装置电源状态，本批传统 0x10 两端分别… |
| MyOS2:239:U239-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L440 / b298fc2b7ba0 · AD244.L525 / b298fc2b7ba0 · I243.L453 / b779fb9e2fef | D239.L880–900 / 3520b25f958c @543c9318f48f /new_technical_gap；D245.L352 / 63040db1c7e7 | 相关；原根 20 字段 / 5 有序判据，根值签 e2678aee322b。可共享 E 的 0x10 与 +4 Device Capabilities 原字；旧用 D[2:0] 与 +8… |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L441 / 4aa801c35ac2 · AD244.L526 / 4aa801c35ac2 · I243.L454 / 20c16b834774 | AD239@66a504e80238.L163 / e57bd06da93d，I239.L78；D245.L353 / 6a367ae51451 | R239-01 · 原件 2ad44456e4cf。A239.L25、B239.L25 均把限定 ID MyOS2:239:…（AD239.L163 / e57bd06da93d） |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L442 / cb6859ad7309 · AD244.L527 / cb6859ad7309 · I243.L455 / 5a642f850c48 | AD239@66a504e80238.L169 / 22f01f2bbdd6，I239.L84；D245.L354 / e7d5ff14b9a8 | R239-02 补判条件。后继用独立另件逐槽连接原 E 的索引、标签、逐字原窗，T 的 /consumption_index…（AD239.L169 / 22f01f2bbdd6） |
| MyOS2:240:U240-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L443 / ff3944b540be · AD244.L528 / ff3944b540be · I243.L456 / baaa8d7dd178 | D240.L950–970 / 677afdf239e6 @d061f4e639bd /new_technical_gap；D245.L355 / b6793e79e412 | 相关；原根 20 字段 / 5 有序判据，根值签 f625cb2c471e。端口身份与上游拓扑可共享；Slot Implemented 及 +0x14/+0x18/+0x1a 插槽原字只… |
| MyOS2:241:U241-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L444 / 596f8fffb735 · AD244.L529 / 596f8fffb735 · I243.L457 / 5a28c6eef4f2 | D241.L937–957 / 627b27fbe2c7 @3dbc6507b24f /new_technical_gap；D245.L356 / 41e7befdd039 | 相关；原根 20 字段 / 5 有序判据，根值签 ad20b277c540。PCI 功能身份与电源诊断背景可共享；扩展 0x0004 选择事务的索引/数据/能力和预算消费者不能给传统 0… |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L445 / ac84835f69f1 · AD244.L530 / ac84835f69f1 · I243.L458 / 6f6ee35df565 | AD241@552830d984fc.L164 / 6d65b85ab3a3，I241.L78；D245.L357 / 9465272bcaeb | R241-01 签 OPEN。 上海 2026-12-27T13:37:52.853344+08:00，首退原件短 SHA…（AD241.L164 / 6d65b85ab3a3） |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02 | 维持已闭 | 维持已闭（原 维持已闭） / 维持已闭 | I244.L446 / 761b62863776 · AD244.L531 / 761b62863776 · I243.L459 / 8f4e5a65a537 | AD241@552830d984fc.L184 / a527c6dad99b，I241.L98；D245.L358 / 8a5717f60036 | R241-02 签 OPEN。 上海 2026-12-27T13:47:22.852370+08:00，首退原件短 SHA…（AD241.L184 / a527c6dad99b） |
| MyOS2:242:U242-01 | 维持技术待证 | 维持技术待证（原 维持技术待证） / 维持技术待证 | I244.L447 / c17dc4acd785 · AD244.L532 / c17dc4acd785 · I243.L460 / ef3aeee902ff | D242.L887–907 / 570d4abb6335 @5df11af3e106 /new_technical_gap；D245.L359 / f273e08690d4 | 独立；原根 20 字段 / 5 有序判据，根值签 19cfe2010052。同 FAT 卷的 FSInfo 复制、默认和空簇采用分别见证磁盘对象；不能读到 PCIe 物理端和配置原数。 |
| CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01 | 维持已闭 | 本次签闭（原 维持开放文档） / 维持开放文档 | I244.L448 / a58ba88fc8f4 · AD244.L533 / a58ba88fc8f4 · I243.L461 / 31afba52f0f8 | AD242@06253f424db5.L230 / c6c664524fb8，I242.L145；D245.L360 / 2c625dfedb51 | R242-01 OPEN。 M.L499–505 原窗 7d9b6c799d51，M.L501–503 原行 f6245b6…（AD242.L230 / c6c664524fb8） |
| MyOS2:243:U243-01 | 维持技术待证 | 维持技术待证（原 本批新增技术待证） / 本批新增技术待证 | I244.L449 / eb69f1295d5d · AD244.L534 / eb69f1295d5d · I243.L462 / 37fc8a512c07 | D243.L954–974 / 2258f5677dab @248f7d64c185 /new_technical_gap；D245.L361 / d21bc8486319 | 相关；原根 20 字段 / 5 有序判据，根值签 98efad9e49d9。可共享 PCI 功能身份和配置环境；传统 0x05 控制/地址/数据及 0x11 描述字、BAR 与向量读者不… |
| CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01 | 维持已闭 | 本次签闭（原 本批新增开放文档） / 本批新增开放文档 | I244.L450 / 83cac7321b30 · AD244.L535 / 83cac7321b30 · I243.L463 / 5aac9b013c41 | AD243@041d0332cc3b.L231 / f2996061b16f，I243.L146；D245.L362 / 24cfc09c3f42 | R243-01 在本席原生轮首次登记于 2026-12-27T16:32:00.091344+08:00，本人自检首退条目按…（AD243.L231 / f2996061b16f） |
| MyOS2:244:U244-01 | 维持技术待证 | 本批新增技术待证 / 作者具名首登 | I244.L451 / a27ecf7b7b19 · AD244.L536 / a27ecf7b7b19 | D244.L1025–1045 / 1e824de5c4f6 @2e03e7f85cb8 /new_technical_gap；D245.L363 / 7d8fb8a1d9f8 | 相关；原根 20 字段 / 5 有序判据，根值签 61258015df5e。可共享某端 K/F 与同端 +4 的 Device Capabilities 原字。244 的 D[15]、C… |
| CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01 | 本次签闭 | 本批新增开放文档 / 本席具名首退 | I244.L452 / 341c5dbe9ae0 · AD244.L537 / 341c5dbe9ae0 | AD244@4909d7899add.L255 / aa24ef05ade7，I244.L170；D245.L364 / fc157e97c23b | 首笔及 D 独取 104+104 格分别回源，末签和实际数组相合。 |
| MyOS2:245:U245-01 | 本批新增技术待证 | 本期发现者 EXEC-105 | 首笔 2026-12-27T18:50:54.359942+08:00 / a0c9bb4660bb | D245.L586–607；FIRST245./sample_reopen | 固定原码可核，真实链路配对、读序及使用者仍待授权与原证。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-01 | 本批新增开放文档 | 本席具名首退 | 2026-12-27T19:26:18.287257+08:00 / 8b1bf384741b | M245.L28/42/73 | 原生 P13 晚于所记签时 258820 微秒。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-02 | 本批新增开放文档 | 本席具名首退 | 2026-12-27T19:28:04.538877+08:00 / 02506e3f5705 | E245/M245.L14–16；T245.L47 | 四个直接来源登记共十二窗，本件具体使用位置缺失。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-03 | 本批新增开放文档 | 本席具名首退 | 2026-12-27T19:31:40.621903+08:00 / 6a341ef06e5e | D245.L133 起；AD181.L192 | 95 个早期历史文档项缺 37 份初发原审的定位。 |

本席重数 138 已闭、3 个开放文档、95 个技术待证，共 236 笔。R244-01 的当期闭合已入已闭数，各 D00 为成员集合判定。

## 本席签署

P13 取本席签前原生序号 835（物理行 836），2026-12-27T11:37:22.419Z / 311f6d6ccb8c。六数依次为输入、缓存输入、缓存写入、输出、推理输出、合计。最近 171490/171326/0/50/15/171540，累计 14842700/14445222/0/63171/12280/14905871，本席观察到的最高单次输入 244272（原生序号 181），上下文窗 258400。
完整本地 P9、项目程序及脚本、预处理、编译、链接、Graphviz、VM、实机、真实 I/O、安全测试、密码分析均 NOT_RUN。独审工作限本机固定源码、普通值和留存签证。作者 G04 和独审交回均已分开；本批正式发布与五批计数须取 X18 实际采纳及三件回读。

独立正式裁定 RETURN_DOCUMENTATION。签署　MYOS2-LEAD-002-CODEX-REVIEW-245　01a2b733-7b61-71a2-94b7-8c681afc1d9d　01a2b733-965c-7480-ad9f-7c1eb662dd7c　gpt-6.2-astra / max　UNATTESTED　2026-12-27T19:37:25.933442+08:00（上海）。
