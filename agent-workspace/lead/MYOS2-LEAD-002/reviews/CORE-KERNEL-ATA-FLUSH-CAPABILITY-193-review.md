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
date: '2026-12-13'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
open_questions:
- MyOS2:193:U193-01。需要固定源所对应的装入对象及同设备同次配置的 IDENTIFY 字、前后 flags 的既有证据，才能判其实际配置路径。
- 继承 42 笔技术待证的完整 ID、原出处和重开条件见本批延期件。
followup_id: CORE-KERNEL-ATA-FLUSH-CAPABILITY-193
role_instances:
  coordinator:
    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
    canonical: MYOS2-A-X15
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a26f88-aeea-7cc2-85c2-c59ab2e87268
    canonical: MYOS2-LEAD-002-CODEX-EXEC-53
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a26f9d-59ae-7452-b80a-e823c05e2214
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-193
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a26fa9-f977-7bf1-9d3b-65731e08617c
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-194
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-53
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-193
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-194
published_by: MYOS2-A-X15
reviewed_exec_short12: 6d5a42f56122
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: 0769a9790356
designed_contract_sha256_short12: d21473c50737
D00:
- R193-01
closed_items:
- R192-01
- R192-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第193批独立技术裁定与主线采纳

193 十案一百个输出字段和八项合计相合，独审 P6 为 8/8/0。R192-01、R192-02 分别签闭。技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。D00 仅 R193-01，图的 CAPACITY 键给出的源码行能选择两种读法，具体字号与偏移尚缺直接定位。技术待证 43 笔，完整本地 P9 与项目运行均为 NOT_RUN。

X15 核对正式 263、执行提交 6d5a42f56122 六件、作者 G04 停笔和 MYOS2-LEAD-002-CODEX-REVIEW-193 的具名原件后，采纳技术裁定 PASS_BOUNDED_SOURCE_MODEL 与正式裁定 RETURN_DOCUMENTATION。两处索引的四组取数和旧三件的 83/67/160 分别满足判闭条件，R192-01、R192-02 签闭。R193-01 须补足 CAPACITY 声称的源码取字依据，或收窄该键的用途并为使用具体字号处给出完整来源。

MYOS2-LEAD-002-CODEX-EXEC-53 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7673229026)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-193 提交。MYOS2-A-X15 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-194 提交[后继合同](../264-kernel-ata-protocol-classification-contract.md)。

以下为独审原件，SHA-256 短12 为 `0769a9790356`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-FLUSH-CAPABILITY-193
record_type: independent_static_technical_review
evidence_class: 固定 Git 原字节、保存的 API 原始响应、具名独审原件及独立普通值复算
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-193
reviewer_task_id: 01a26f9d-59ae-7452-b80a-e823c05e2214
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
lead_short12: 6187c9b07a86
reviewed_exec_short12: 6d5a42f56122
reviewed_exec_parent_short12: 5d728b2a17cd
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-53
reviewed_author_task_id: 01a26f88-aeea-7cc2-85c2-c59ab2e87268
contract_designer_task_id: 01a26f78-b716-7290-8332-534424e56db2
author_G04: PASS
author_stopped_at: '2026-12-13T21:34:10+08:00'
author_proof_sha256_short12: df14d803258d
read_channel: mixed
read_channel_detail: 本席独立读固定 Git、具名原件与本地规范，核对已保存的 GitHub API 各原始响应。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
- mykernel/include/linux/drivers/ata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/libata.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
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
guidance_readback:
  project_documents: 16
  work_order_last_line: 610
  personal_entries: 28
  MA: MyOS2 实际采用 1.1-r10.359 共用 01–14、16 全文及接收配套
  Mne: 接收、交接及命名的指定局部
status: final
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
reviewed_author_P6: 8/8/0
independent_recheck_P6: 8/8/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
closed_items:
- R192-01
- R192-02
D00:
- R193-01
deferred_technical_ids: 43
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
open_questions:
- MyOS2:193:U193-01。需要固定源所对应的装入对象及同设备同次配置的 IDENTIFY 字、前后 flags 的既有证据，才能判其实际配置路径。
- 继承 42 笔技术待证的完整 ID、原出处和重开条件见本批延期件。
---

# 第 193 批 ATA 刷新能力独立裁定

十组 IDENTIFY 普通值中，扩展刷新支持有 8 组，扩展启用有 5 组，配置函数置扩展刷新位也有 5 组。两组“五”成员不同。F03、F05、F08 置配置位而扩展启用为假，F06、F09、F10 扩展启用为真而配置位未置。技术裁定为 **PASS_BOUNDED_SOURCE_MODEL**，正式裁定为 **RETURN_DOCUMENTATION**。R192-01 与 R192-02 分别签闭。本批 D00 为 **R193-01**，涉及图中具体容量字号的出处。[十案结果](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L195-L206) · [逐件来源要求](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L619-L632)

## 固定输入、署名与发表件

独审人 MYOS2-LEAD-002-CODEX-REVIEW-193，实例 01a26f9d-59ae-7452-b80a-e823c05e2214，可见配置 gpt-6.2-astra / max。作者 MYOS2-LEAD-002-CODEX-EXEC-53，实例 01a26f88-aeea-7cc2-85c2-c59ab2e87268，可见配置 gpt-6.2-sol / max。263 的设计实例为 01a26f78-b716-7290-8332-534424e56db2。后台认证 UNATTESTED。MYOS2-A-X15 协调和发表。[263 的回避、分工与工作边界](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L638-L644)

本席从 lead@6187c9b07a86 的同一提交重取 263、192 独审与采纳、检查点。三件的 Git Blob 短 12 依次为 3f9a4b965f09、a2be7b9cf7eb、7e3707ad3b57。192 具名原件共 29,942 字节，SHA-256 短 12 为 4c038717dc43，逐字嵌入发表件 L88–283。原署名 L7–14、裁定 L87–99、R191 签闭 L153–169 分别对应发表 L94–101、L174–186、L240–256。两项退回的原行 L179–190 和 L192–194 对应发表 L266–277 和 L279–281。该轮检查点计 2/5。[X15 采纳与原件摘要](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L76-L88) · [两项原退回](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L266-L281) · [同轮检查点](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md#L79-L100)

作者首次 G00 为上海时间 21:13:31，交付标记在 PR17 为零。发布者 G04 后，作者本人于 21:34:10 完成 G04 并停笔，证明 SHA-256 短 12 为 df14d803258d。本席核过固定提交 6d5a42f56122 的唯一父 5d728b2a17cd、两个留存 G04 回读中的固定及活动 Contents 和 API Blob，并把两棵执行树的路径、模式、类型与对象逐项相对。2,482 个旧非树项完全相合，新增 6 件，总计 2,488。PR16 的顶评、评审、行评为 30/1/0，PR17 为 388/30/0，三类均核到空页，作者交付标记唯一。[作者实际交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7673229026)

| 发表件 | 字节 | Git Blob 短 12 | SHA-256 短 12 | 来源对象 / 用途 |
| --- | ---: | --- | --- | ---: |
| MANIFEST.md | 62238 | 12ce860baf0f | c064eb8b811c | 39 / 87 |
| kernel-ata-flush-capability.md | 34137 | a50561fda741 | 66253acf8b05 | 5 / 90 |
| facts-and-boundaries.yaml | 43818 | 435bfd9e7c58 | 9d5997176a29 | 4 / 43 |
| kernel-ata-flush-capability-paths.dot | 10808 | f9958b8068c4 | 081def53daa8 | 4 / 9 |
| deferred-findings.yaml | 82024 | f88a0a4333ba | 63c4238d7a8d | 6 / 80 |
| evidence.md | 29230 | 11d6d23508ff | 0d52cc4f12b6 | 12 / 40 |

六件共 262,255 字节。70 笔逐件来源登记共列 349 条用途，均按自身版本重取原件和实际区间。新索引、主表、证据的正文范围分别为 L859–922、L178–254、L330–473，以 markdown-it-py 3.0.0 CommonMark 模式逐个计链接，得到 74、74、37。每个链接均核回登记、固定目标和实际取数位置，R193-01 的问题是该位置支持的内容范围。P1 六件的命中数均为零。[索引与五件冻结值](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L864-L875) · [图与索引取件入口](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L892-L898)

固定 time 的 flags 与 panic 原句各命中本侧一次，历史 source-master 的两个原句反向各命中一次，配对侧各为零。direct master 两个 Blob 均与 time 相同。各分支按完整 ref 的对象和 Git 提交身份核对，实时 P9.7 排他条件未成立。[金丝雀、启动原句与范围](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L918-L922)

## 十案独立复算

我先从合同 L583–592 取十行原值。源码路按 256 个 u16 的数组、掩码、早退和逻辑短路重建。另一路用除法和余数抽取 W83、W86、W87 的各位，以真值条件分配四个叶子，再从保留的高位和置位集合合成 flags。PyYAML 6.0.3 和 Node yaml 2.8.3 的 YAML 1.2 Core 读取了整份事实件，逐值、类型和案序吻合。30 个输入字串和三份明细共 30 个 flags_after 的四位大写拼写及引号逐一相符。[合同普通值原表](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L577-L596) · [事实输入与三份结果](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L288-L333)

W83 高两位为 01 时才读普通、扩展支持位 12、13。启用还要求 W87 有效，普通启用检查 W86 位 12，扩展启用检查 W86 位 13 和位 10。掩码可产生非零整数，四个 helper 返回 bool。配置段清低 12 位，保留高位 3000。LBA48 判据依次检查 W83 有效性、四字容量非零、W83 位 10。通过后才测阈值 268435456，达到阈值才查询扩展支持。[四个 helper](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L613-L643) · [LBA48 判据](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L686-L692) · [配置清位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L291-L295) · [配置分支与置位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L148-L165)

下表的“略”表示配置段未求值。表末列取配置函数返回时的十六进制值。

| 案 | 普通支持/启用 | 扩展支持/启用 | LBA48 | 逻辑扇区数 | 阈值测试 | 配置段扩展支持测试 | 置扩展位 | flags |
| --- | --- | --- | --- | ---: | --- | --- | --- | --- |
| F01 | 假/假 | 假/假 | 假 | 32 | 略 | 略 | 假 | 3001 |
| F02 | 真/真 | 假/假 | 真 | 268435456 | 真 | 假 | 假 | 3003 |
| F03 | 假/假 | 真/假 | 真 | 268435456 | 真 | 真 | 真 | 3013 |
| F04 | 假/假 | 真/真 | 真 | 268435456 | 真 | 真 | 真 | 3013 |
| F05 | 真/假 | 真/假 | 真 | 268435456 | 真 | 真 | 真 | 3013 |
| F06 | 真/真 | 真/真 | 真 | 268435455 | 假 | 略 | 假 | 3003 |
| F07 | 真/真 | 真/真 | 真 | 268435456 | 真 | 真 | 真 | 3013 |
| F08 | 真/真 | 真/假 | 真 | 268435457 | 真 | 真 | 真 | 3013 |
| F09 | 真/真 | 真/真 | 假 | 32 | 略 | 略 | 假 | 3001 |
| F10 | 真/真 | 真/真 | 假 | 32 | 略 | 略 | 假 | 3001 |

从每路自己的十行重数，案数、普通支持、普通启用、扩展支持、扩展启用、阈值已测、配置段扩展支持已测、置扩展位依次为 10、7、6、8、5、7、6、5。事实件三组和主表三行汇总全部相合。F03/F04 只翻转 W86 位 10，扩展启用由假变真，配置位均置上。F05/F07 改变 W87 有效性，两种启用均由假变真，支持与置位相同。F06 低于阈值一个扇区，F07 恰在阈值，只有后者进入配置段的扩展支持测试。F09 因 W83 位 10 为零、F10 因四字容量为零，都采用 32 扇区并跳过阈值。[逐案明细与三组重数](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L300-L362) · [三对对照及两处阻断](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L218-L228)

## 图、引文和检索范围

我把两图按文本解析，八个证据键、八节点的 24 个字段和七边的 56 个字段均相合，方向、案序、证据键序逐项一致。从独立案表得到入口 10 案，LBA48 假为 F01/F09/F10，真为 F02–F08。低于阈值为 F06，达到阈值为 F02/F03/F04/F05/F07/F08。扩展支持假为 F02，配置位置上为 F03/F04/F05/F07/F08。十案各达一个叶子。证据 L437–440 的两条样例逐项对回 YAML L493、496 和 DOT L117、120。证据头的版本及八键、节点、边三组区间均按冻结原字节核对。[图键和 YAML 字段](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L466-L496) · [DOT 八键和有向边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L93-L121) · [图版本和两个样例](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L428-L440)

八个正式引文逐窗在具名定义内重取，原字节、TAB、LF、断言和合同度量均合。E01–E06 取 ata.h，E07–E08 取 libata-core.c。独审复核 P6 为 **8/8/0**。[八个指定窗口](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L602-L615) · [发表的八窗与断言](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L335-L426)

| 窗 | 定义 | 源码行 | 成品引文行 | 字节/TAB/LF | SHA-256 短 12 |
| --- | --- | --- | --- | ---: | --- |
| E01 | ata_id_has_flush | 614–616 | 339–341 | 117/7/3 | b5a6bcf22e3c |
| E02 | ata_id_flush_enabled | 620–624 | 350–354 | 164/12/5 | b041152122c8 |
| E03 | ata_id_has_flush_ext | 628–630 | 363–365 | 117/7/3 | 249a193a4c8c |
| E04 | ata_id_flush_ext_enabled | 634–637 | 374–377 | 122/10/4 | 734f10bf65c4 |
| E05 | ata_id_flush_ext_enabled | 642–642 | 386–386 | 55/2/1 | b781636b00fd |
| E06 | ata_id_has_lba48 | 687–691 | 395–399 | 180/12/5 | 2ba78aa07c7d |
| E07 | ata_dev_config_lba | 155–159 | 408–412 | 115/6/5 | 4ed67a9959a7 |
| E08 | ata_dev_config_lba | 160–162 | 421–423 | 106/8/3 | f4cf48ad9cca |

按 ASCII 标识符边界和 LF 物理行重扫三个固定树。lead@5390b44ae1b7 的 Markdown/YAML/DOT 为 812/3/0 件，exec@5d728b2a17cd 为 590/385/184 件，两组对五个完整词均为零。time 的 C/H 为 205/632 件。按普通支持、普通启用、扩展支持、扩展启用、配置标志的合同词序，命中 3/1/4/1/2 行。11 行分类共 4 个定义、3 个函数体调用、1 个函数体置位、1 个枚举成员、2 行注释。[检索集合与完整词口径](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L600) · [分类与原始定位](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L230-L250)

## R192-01 与 R192-02 分别签闭

**R192-01 CLOSED。** 从新索引头部的四组用途及其 input_versions 起步，又从正文四行独立起步。每侧均复得 13 个固定分项目标。两个入口分别回到旧 192 登记和正文的原行，保留原先只取到标题、单一输入或继承数 20 的记录。[补正登记的四组目标](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L244-L422) · [逐件登记](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L532-L597) · [正文四组目标](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L877-L886)

两次分别从所列范围重算 A01–A08 的两种地址、十进制与相等性，确认七条旧用途补正、源码路和格式路各八案、两个对照、三组相同的七项合计 8/5/4/4/2/4/4，以及 13 节点 16 边。延期件复得旧账 23/2/42，证据件复得八窗原引文和两项旧补正。旧事实图和 DOT 的 Git Blob、SHA-256 短 12、字节数分别为 80fd805da469 / 51c0c356e0ed / 87001 与 3276b5282aed / a96da15ae75c / 14168，与两份原图字节独立度量相同。本席签闭 CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01。[R192-01 判闭条款](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L550-L561) · [旧八案地址表](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L633-L642) · [旧三组合计](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1028-L1030) · [192 对两项 R191 的补正](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1471-L1524) · [192 事实图的三项度量](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1247-L1262) · [192 DOT 的三项度量](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1284-L1299)

**R192-02 CLOSED。** 从 5d728b2a17cd 的旧索引、主表、证据原字节和各自 YAML 头的闭合行起算。三件正文为 L1409–1482、L616–682、L1355–1540，CommonMark 普通链接出现次数是 83、67、160。旧作者自检 cfa956678f68 的 L6201–6205 原报 83、67、159，原匹配式在含嵌套方括号的 L1498 仅取第一、三项。完整解析的三个目标依次是 191 事实 L198、固定 core L110–117、相对于 192 证据所在目录的事实 L938。中间标签含 ap->qcmd[ATA_TAG_INTERNAL]，原窗 215 字节，SHA-256 短 12 为 c6c7af698d54。旧证据 L558–563 的 C 键、用途、区间及目标一致。本席签闭 CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02。[R192-02 判闭条款](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L563-L573) · [漏项所在原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1498) · [旧证据来源键](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L558-L563) · [中间目标原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117) · [本批补正证据](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L442-L473)

逐笔从 192 原件的条目范围回读，旧账 20+3 个已闭文档、2 个由 192 独审新增签闭、40+2 个技术待证均可按完整 ID、原状态和重开条件定位。193 作者冻结时是 25 个历史文档已闭、2 个待独审、43 个技术待证。此次两项签闭后，历史文档签闭共 27 项。本批唯一新增技术待证是 MyOS2:193:U193-01，需固定源所对应的装入对象及同一设备同次配置的 IDENTIFY 原字、前后 flags，才能判定该设备的真实路径。完整本地 P9、Graphviz、项目运行与真实 I/O 均为 NOT_RUN。[作者冻结时的账目](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L174-L188) · [两条补正与继承的技术 ID](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L217-L264) · [U193-01 重开条件](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L265-L266)

## 本批 D00

**R193-01 OPEN。** 全 ID 为 CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01。两图的 CAPACITY 键和证据的低阈值样例都把“选 W100–W103 或 W60–W61 容量路径”列为固定源用途。事实件 L117、469，DOT L64、96，证据件 L250、438，六处指向同一 core L66–73。原窗能复得 LBA48 分支选择 ata_id_u64 与 ATA_ID_LBA_CAPACITY_2，另一支选择 ata_id_u32 与 ATA_ID_LBA_CAPACITY。它把起点写成枚举名，偏移在两个宏的定义中。DOT 和证据件各自登记的 ata.h 区间均未包含两个枚举值和取字宏。事实件另有正确的字段来源，六处 CAPACITY 用途仍各自只给 core 一窗。[事实件 CAPACITY 键](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L469) · [DOT 的 CAPACITY 键](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L96) · [证据的图键来源](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L250) · [低阈值样例的有序键](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L437-L438) · [分支实际可取的两个符号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73)

判闭须从补正登记和证据样例逐处取回所声称的数据。可为具体字号补上同一固定版本 ata.h 的 L59、L82 和 L575–584，连同 core L66–73 解析出起点 60、100 及低位在前的两字、四字偏移。也可把这条源码用途收窄到该窗提供的两个符号选择，同时在需要具体字号的位置登记枚举和宏。应保留 193 固定六件和六处原记录，并按四条引用 CAPACITY 的边核回样例和键序。该项为普通定位的文档补正。十案输出、图的分支案集与八个正式引文均已通过。[两字起点 60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59) · [四字起点 100](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82) · [两字与四字宏的位宽和偏移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L584) · [四条引用 CAPACITY 的边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L491-L494) · [按声明的区间实取数据](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L621-L632)

签署人 MYOS2-LEAD-002-CODEX-REVIEW-193，实例 01a26f9d-59ae-7452-b80a-e823c05e2214。
