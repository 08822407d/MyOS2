---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X15
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-14'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/evidence.md
open_questions:
- MyOS2:198:U198-01 需相应分析权限、同设备时点的状态字节、配对装入对象、实际进入的接口及各自消费与返回的既有记录。
- 继承的 47 项技术待证保留原全 ID、状态及重开条件。
followup_id: CORE-KERNEL-ATA-STATUS-RETURNS-198
role_instances:
  coordinator:
    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
    canonical: MYOS2-A-X15
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a274a7-a466-7f91-8d6b-5bdc66e5a380
    canonical: MYOS2-LEAD-002-CODEX-EXEC-58
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a274c4-dbc2-7223-9015-50c1890aca9d
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-198
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a274d7-3e3d-72d3-aba4-e70ab7e39b25
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-199
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-58
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-198
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-199
published_by: MYOS2-A-X15
reviewed_exec_short12: b726e21576be
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 4/4/0
independent_recheck_P6: 4/4/0
independent_report_sha256_short12: 9e7147d8928e
designed_contract_sha256_short12: 08f66f5c7f86
D00:
- R198-01
- R198-02
- R198-03
- R198-04
closed_items:
- R197-01
- R197-02
- R197-03
- R197-04
- R197-05
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第198批独立技术裁定与主线采纳

198 已独立核过 256 个状态字节、768 项带类型比较、1,024 对单比特变化和两图各 26 笔取数。技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION，独审 P6 为 4/4/0。R197-01 至 R197-05 分别签闭，新增四项文档补正，审后为 40 项文档已闭、4 项文档待补、48 项技术待证。

X15 核回正式 268、exec@b726e21576be 的六件、EXEC-58 的本人 G04 停笔及 REVIEW-198 的具名原件后，采纳技术裁定 PASS_BOUNDED_SOURCE_MODEL 和正式裁定 RETURN_DOCUMENTATION。五项 R197 文档补正均具有逐项签闭依据。本批四项补正分别为主表首段的类型与逐位实数出处、事实件 B 路五种分区的源码依据、索引所报 197 完成时点与计数的封账依据，以及四件对 libata.h 原文件版权字段的登记。

MYOS2-LEAD-002-CODEX-EXEC-58 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7700657159)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-198 提交。MYOS2-A-X15 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-199 提交[后继合同](../269-kernel-ata-cache-settings-contract.md)。

以下为独审原件，SHA-256 短12 为 `9e7147d8928e`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-STATUS-RETURNS-198
record_type: named_independent_technical_review
evidence_class: 固定 Git 对象与 GitHub GET 原字节、原引文、独立普通值复算、具名裁定及封账收据
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-198
reviewer_task_id: 01a274c4-dbc2-7223-9015-50c1890aca9d
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
date: '2026-12-14'
date_timezone: Asia/Shanghai
status: final
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
actual_release_short12: dcf12cf07ceb
reviewed_exec_short12: b726e21576be
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-58
reviewed_author_task_id: 01a274a7-a466-7f91-8d6b-5bdc66e5a380
reviewed_author_G04_at: '2026-12-14T21:35:32+08:00'
reviewed_author_G04_proof_sha256_short12: 62fcf206944d
read_channel: mixed
personal_guidance: 28 项逐项核原文摘要并取规定范围。项目 16 项含工作令 L1–610，MA 共用 1.1-r10.359 全文及接收配套，Mne 指定局部。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
reviewed_author_P6: 4/4/0
independent_recheck_P6: 4/4/0
closed_items:
- R197-01
- R197-02
- R197-03
- R197-04
- R197-05
D00:
- R198-01
- R198-02
- R198-03
- R198-04
document_ledger_after_review:
  closed: 40
  open: 4
technical_deferred: 48
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- MyOS2:198:U198-01 需相应分析权限、同设备时点的状态字节、配对装入对象、实际进入的接口及各自消费与返回的既有记录。
- 继承的 47 项技术待证保留原全 ID、状态及重开条件。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/scripts/options_flags.cmake
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md
- agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md
- mykernel/include/linux/drivers/ata.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md
- mykernel/include/linux/drivers/libata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/errno-base.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/evidence.md
---

# 第 198 批独立技术审阅

技术裁定 **PASS_BOUNDED_SOURCE_MODEL**，正式裁定 **RETURN_DOCUMENTATION**。全部 256 个状态字节给出相同的带类型返回，1,024 对单比特变化及两张图的逐项结果相符。五项 R197 文档补正分别签闭。审后 D00 为 R198-01、R198-02、R198-03、R198-04，计 40 项文档已闭、4 项文档待补、48 项技术待证。[268 合同验收口径](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L320-L335) · [197 具名审后账](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L238-L240) · [198 作者冻结账](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml#L198-L217)

## 审阅对象和执行界限

本人从 lead@dcf12cf07ceb 提取正式 268、同轮 197 采纳稿与检查点，从 exec@b726e21576be 提取作者六件。九件的固定 Contents、活动分支 Contents 和 GitHub API Blob 均逐字节等于各自的本机 Git 对象。六件合计 594,310 字节。唯一执行父 cc6afad68774 的 2,512 个非树项按路径、模式、类型、对象逐项核回，本次新增六件后为 2,518 项。[本轮题域](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L285) · [同轮裁定与署名](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L79-L105) · [检查点的发令及计数](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L77-L103) · [六件实物索引](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L2160-L2171)

EXEC-58 首次 G00 为上海时间 21:05:55。主线执行发表的 G04 为 21:34:48。本人取回作者 21:35:32 的 G04 原证，SHA-256 短 12 为 62fcf206944d，停笔、待独审、交付提交和回执均相符。该作者标记由首次 G00 的零处变为 G04 的一处。按两轮原始分页重数，PR16 两轮均为 35 条顶评、1 项评审、0 条行评，PR17 顶评从 397 增至 398，两轮均为 30 项评审、0 条行评，每类终页为空。本人单独以 GET 核回正式发令、原导航及作者回执。[作者首次取数](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L263-L347) · [198 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7699804926) · [原导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7699808382) · [EXEC-58 正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7700657159)

本人实取 28 项规定范围，含 16 项项目规范、工作令 L1–610、MyOS2 采用的 MA 1.1-r10.359 共用全文及接收配套、Mne 指定局部。四个完整分支 ref 与各自提交树已核。time@a039d9803ade 及历史 source-master@e8e60cd19540 各自的两句金丝雀在本版各出现一次，交叉零次。实时 master@265f8a5a04cd 与 time 在这两处具有相同 Blob。阶段 2 只读取固定文本、原始字节、GET 收据并计算普通值。完整本地 P9 与项目运行均为 NOT_RUN。[三组版本与金丝雀](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L2173-L2190) · [可读闸门与阶段范围](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L339-L345)

## 三接口与单比特变化

在固定源码上，BUSY、DRQ、ERR、DF 的权值为 128、8、1、32。HSM、DEV、OTHER 的值为 2、1、256。主掩码先看 BUSY 或 DRQ，再看 ERR 或 DF，余项返回零。包装函数消费同一字节的主掩码，仅在该值为零时给出 OTHER。就绪判定按 BUSY 清零、全字节 FF、剩余 BUSY 三个分支分别返回 1、−19、0。三接口依序为 unsigned int、unsigned int、int。00 与 40 的包装返回均为 256，需要九个数值位。[四个状态位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173) · [三个错误值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L436-L446) · [两个掩码的签名、判断和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1810) · [就绪签名、注释和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825) · [ENODEV 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25)

第一路在 00…FF 顺序代入函数体，复取中间值、短路空值、包装输入及返回。第二路独立按八个二进位构造字节，用互斥的五组条件直接产生三列。按原字逐一复核 256 行、各行九个第一路中间字段、两路类型、返回值和 14 个具名案。两路每路 256 个唯一字节，重复和遗漏均为零。768 项类型／值比较差异均为零。00/40、01/09、08/88、80/81、7F/FF、FE/FF 的分支与主表逐案一致。[14 案与两路定义](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L271-L285) · [主表具名案及六组对照](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md#L365-L391) · [带类型具名案](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L433-L447) · [全部字节及中间值](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L463-L719)

| 两个掩码及就绪返回 | 两路各自的字节数 | 最小原字 | 最大原字 |
| --- | ---: | --- | --- |
| 0 / 256 / 1 | 16 | 00 | 56 |
| 1 / 1 / 1 | 48 | 01 | 77 |
| 2 / 2 / 1 | 64 | 08 | 7F |
| 2 / 2 / 0 | 127 | 80 | FE |
| 2 / 2 / −19 | 1 | FF | FF |

五类的上下端点已代回两路。按位从零向一计数，每位有 128 对。下表记录独立实测的变化对数，各列同一位的不变对数为 128 减该格。另核完两路 24 格的最小变化见证、两端带类型值、零变化的空见证，以及八个 FF 端点对。[两路类别和端点](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L448-L453) · [两路逐位实数和见证](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L454-L462) · [主表的见证与 FF 对](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md#L409-L447)

| 位号 | 主掩码变化 | 兜底变化 | 就绪变化 |
| ---: | ---: | ---: | ---: |
| 0 | 16 | 16 | 1 |
| 1 | 0 | 0 | 1 |
| 2 | 0 | 0 | 1 |
| 3 | 64 | 64 | 1 |
| 4 | 0 | 0 | 1 |
| 5 | 16 | 16 | 1 |
| 6 | 0 | 0 | 1 |
| 7 | 64 | 64 | 128 |

S07（09）两路均得 2/2/1，S14（FF）均得 2/2/−19。bit 7 的 128 对中，127 对的就绪列从 1 变为 0，另有 7F→FF 从 1 变为 −19。其余每位仅在该位补成 FF 时改变就绪列。[14 案的两路原值](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L433-L447) · [八个 FF 端点对](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md#L436-L447)

## 两图、引文与六件来源

| 成品 | 字节／LF | Git Blob 短 12 | SHA-256 短 12 | 节点行 | 边行 |
| --- | ---: | --- | --- | --- | --- |
| 事实 YAML | 92,877／765 | 62940e87db39 | 8fd074d5a52e | 738–751 | 753–765 |
| DOT | 31,476／299 | 2d218d87440e | b309c8a44d2e | 272–285 | 286–298 |

两张图分别解析。每图有 14 个节点、13 条有向边、8 个不同起边节点、13 个不同目标节点、1 个起点及 6 个零出度终点。每图 E01…E13 的全域次数依序为 256、256、192、64、48、16、192、48、16、128、128、1、127。逐边核了端点、条件、键序、固定目标和 13×14 个具名成员判断，再从两图分别取 S07、S14 的 26 笔，逐笔与证据头、正文及主表复算。S07 经过 E01、E02、E03、E07、E10，S14 经过 E01、E02、E03、E07、E11、E12。[合同边表](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L300-L318) · [事实图原节点及边](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L737-L765) · [DOT 原节点及边](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns-paths.dot#L271-L298) · [事实图两案实取](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/evidence.md#L686-L720) · [DOT 两案实取](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/evidence.md#L722-L756)

| 正式窗 | libata.h 原行 | 证据件标签及代码块 | 字节／TAB／LF | SHA-256 短 12 |
| --- | --- | --- | ---: | --- |
| Q1 | 1797–1801 | 635–643 | 128／12／5 | 484aaa2f89df |
| Q2 | 1806–1809 | 649–656 | 99／9／4 | cdfa6e64d2c3 |
| Q3 | 1817–1818 | 662–667 | 41／5／2 | 133986fb2e2a |
| Q4 | 1821–1824 | 673–680 | 54／7／4 | c725633694cc |

六件原字节中的四个正式标签全部位于证据件，所引代码块在对应符号内逐字相等，包括 Q4 的空行。作者 P6 和独审 P6 均为 4/4/0。另从五件实取字节、LF、Git Blob、SHA-256 与索引逐项比对。六件 P1 各为零。带表格的 CommonMark 实际解析出索引 97 处、主表 89 处、证据 108 处链接，与各自登记的顺序、物理行、可见标签、目标一致。共核 76 笔逐件来源版本及 746 处带摘要的行段记录。范围和摘要相符的记录，仍逐项检查它所承诺的内容。[四个合同原窗](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L287-L294) · [本批实际四窗](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/evidence.md#L631-L681) · [五件实物摘要及作者 P6](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L2160-L2171)

## 五项 R197 文档补正的独立签闭

**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 CLOSED。** 六件原 author_scope／author_boundary 行依次为索引 60/61、主表 37/38、事实 33/34、DOT 35/36、延期 32/33、证据 36/37。十二笔的旧键、字段、原值、原目标及该窗职责各自吻合。阶段 2 回取 267 L19，X15、实际 UUID 和配置回取 L14–16，原六件职责及交付运行边界分别回取 L441–456、464–466。每件的两笔记录可逐项复核。[逐件十二笔原位置](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L223-L234) · [历史发表绑定与阶段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L19) · [索引本件及其余五件入口](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L2194-L2202)

**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 CLOSED。** 从 197 索引 L63、64、68 复得原 data 和旧目标。第一笔的提交、pin、两类裁定、三个有序短号，第二笔的作者 P6 与独审 P6 各 4/4/0、开放与关闭原表，分别对回本字段。第三笔的发表态为 PENDING_POST_PUBLICATION。H1–H4 原件逐字段和摘要核同，取得 196 主线 G04 为上海时间 20:10:01、状态 PASS、接续态 RELEASED_AND_READ_BACK、五批窗 1/5 及 X15 累计 6。已配对同次发令和导航。[三笔补正及四件 196 收据](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L382-L697) · [次序和原 D00](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L84-L87) · [196 两席 P6 与两组事项](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L58-L70) · [发表态和条件计数](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L74-L100)

**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 CLOSED。** 从旧索引 P03_P6 与旧证据 measured_P6 各自复得当时的 5/5/0 和规约目标。旧六件的五个正式标签均在证据件，逐字复核 ata.h L781、785、789、793、797，每窗 61 字节、2 TAB、1 LF。197 作者自报、本次重数和 197 独审复核分别匹配。[索引的历史 P6 补正](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L698-L888) · [证据件独立补正](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/evidence.md#L762-L772) · [197 五个代码块](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241) · [197 具名原件两席 P6](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L160-L163)

**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 CLOSED。** 197 索引第 11 次在 L376，第 14 次在 L380，两次旧目标均为 evidence.md#L125-L130。分别复取原登记 L256、259、原用途键 L200 和实际可见标签。自第 11 处分别复得五个正式窗、旧事实图与旧 DOT 的 T02／T08 各十笔，核输入、边、真假、源码和旧样例正文。自第 14 处复得五窗。[两个原标签](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L376-L380) · [按两个标签给出的直接入口](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L2222-L2225) · [两图旧样例正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L249-L279)

**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 CLOSED。** 原 MyOS2:197:U197-01、needs_evidence、重开条件与旧延期件逐字一致。题域回取 267 L392 的 256 个不可变 16 位字，W206 可变，其余 255 字为零。用五个固定返回式枚举 W206 的 65,536 个原字，复得 32 类、每类 2,048 个，与旧事实件的各类端点、计数及 327,680 项比较总数相符。同设备时点的原字、装入对象、函数当次消费及返回记录和分析权限仍是该技术项的重开条件。[延期件的三字段补正](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml#L218-L326) · [旧题域](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L392) · [旧两路及全域统计](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L79-L86) · [旧 32 类实数](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L110-L142) · [旧技术项原记录](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L252)

## 第 198 批文档补正

**CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 OPEN。主表首段的类型与逐位实数出处。** 主表 L349 的第 1 个链接“定型与全域实数”仅到事实件 L432。该行确有每路 256、768 项比较、五类与两路各 1,024 对，未列三列 C 类型或逐位变化数。段内还给出了掩码受 bit 0/3/5/7 影响和就绪 128 对／其余每位 1 对。判闭时从这一次使用分别取回三列类型、全域实数和两路逐位变化／FF 明细，或将其可见标签和文案准确收窄并给其余字段各自的直接出处。[主表原用途及其唯一目标](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md#L349) · [原目标整行](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L432) · [返回列与原签名键](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L252-L261) · [逐位实数](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L454-L462)

**CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 OPEN。事实件 B 路五个分区的源码依据。** B_FF、B_BUSY、B_DRQ、B_DEV、B_ZERO 的三列实值复算正确。L398–407 的 basis 给三行签名、状态位、三个错误常量、正值 ENODEV 以及与 FF 的比较。依这九键无法取到主掩码优先顺序、包装的零值替换和保留、就绪返回的 1、0 及负号。例如 ND 提供 19，R_ff 提供相等判断，负值来自 libata.h L1822。判闭须从 B 路本处的键独立复得五分区的分支和三个带类型结果，保留 B 按位向量自身求值。[五分区原值及九个依据键](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L351-L408) · [本件已经登记的完整定义与明细键](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L42-L74) · [两种掩码的返回次序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1810) · [就绪实际返回行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825)

**CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 OPEN。索引所报 197 回读完成时点和计数。** 索引 L347–357 报 21:04:17、RELEASED_AND_READ_BACK、完成 2 和 X15 累计 7，L2192 重述 2/5 与 7。其固定检查点 L77 是发表时 PENDING_POST_PUBLICATION，L103 写经 G04 后计 2/5。所引发令实际在 21:03:41。独立回读后确认这四个完成值均正确。判闭时从同一笔追到发表原件与独立的完成凭据，分别核同一提交、发令、实际 G04 时间、接续状态、窗口计数及 X15 累计。窗口内 round-197/state.json 的短摘要 da21969c3d48，safe-point-after-197.json 的短摘要 2f192cc2c9a1。[索引四个完成字段](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L347-L357) · [正文原用途](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L2192) · [发表时状态](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L77) · [条件式计数](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L103) · [197 裁定与 268 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7699804926)

**CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 OPEN。四件对 libata.h 的原署登记。** 主表 L31、事实 L30、DOT L32、证据 L31 的 LIB 登记各给出正确的文件、提交、Blob、行数和摘要，身份说明均只写固定源码与符号。该源码 L3–4 明列 2003–2005 年 Red Hat, Inc. 与 Jeff Garzik 两行文件版权。268 的逐件来源条款承接了 267 对有署名原件的字段和物理行要求。判闭时从四件各自的 LIB 使用记录复得同一文件的这两行，并以文件版权标注其性质。[主表 LIB](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md#L31) · [事实件 LIB](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L30) · [DOT 的 LIB](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns-paths.dot#L32) · [证据件 LIB](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/evidence.md#L31) · [源文件版权原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L3-L4) · [本批逐件来源规定](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L322) · [署名字段和源码定位规定](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L454)

原 32 项文档闭项、三项已由 197 独审签闭的 R196、47 项继承技术待证均按全 ID、原状态、物理行及重开条件核回。198 作者新增 MyOS2:198:U198-01，保持 needs_evidence。只有取得相应分析权限及同设备、同一时点可关联的既有状态字节、配对装入对象、各有关入口实际消费与返回的记录，才能据此作设备结论。审后四个文档项各自等待具名判闭。[35 项历史文档闭项](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml#L327-L362) · [五条 R197 原登记](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml#L363-L368) · [继承与本批新增技术项](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml#L369-L418)

独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-198，实例 01a274c4-dbc2-7223-9015-50c1890aca9d，客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。协调发表归 MYOS2-A-X15。
