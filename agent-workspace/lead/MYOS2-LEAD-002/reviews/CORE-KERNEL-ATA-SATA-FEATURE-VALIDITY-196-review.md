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
- agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md
open_questions:
- MyOS2:196:U196-01。需有分析权限、同一设备时点的 W76/W78 原字、与固定源码配对的装入对象或宏展开处，以及四个定义在此次消费的取字与结果记录。
- 另有 45 条继承技术待证，完整 ID、上一版原行和重开条件由 196 延期件逐项保存。
followup_id: CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196
role_instances:
  coordinator:
    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
    canonical: MYOS2-A-X15
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a27445-b137-75a0-a88b-cd1e3ae3071f
    canonical: MYOS2-LEAD-002-CODEX-EXEC-56
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a27459-d5c3-7740-8624-20601ec38321
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-196
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a27467-d280-7f42-915c-a6733f6b876f
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-197
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-56
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-196
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-197
published_by: MYOS2-A-X15
reviewed_exec_short12: c1f4a50dcee0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 4/4/0
independent_recheck_P6: 4/4/0
independent_report_sha256_short12: 480d6a22d0da
designed_contract_sha256_short12: 8f1df68f1479
D00:
- R196-01
- R196-02
- R196-03
closed_items:
- R195-01
- R195-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第196批独立技术裁定与主线采纳

八案两路的 80 个输出同值同类型，三组各得 8/6/6/4/4/5/5/12，两图及四窗通过，独审 P6 为 4/4/0。R195-01、R195-02 分别签闭。技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。R196-01 为规范来源署名行，R196-02 为两条历史全 ID 的取数，R196-03 为主表一笔新旧补正出处。审后结账为 32 项文档已闭、3 项待补、46 项技术待证。

X15 核回正式 266、exec@c1f4a50dcee0 六件、EXEC-56 的本人 G04 停笔和 MYOS2-LEAD-002-CODEX-REVIEW-196 的具名原件后，采纳技术裁定 PASS_BOUNDED_SOURCE_MODEL 及正式裁定 RETURN_DOCUMENTATION。十四笔字号及两份旧图的有向边键序通过独立回取，R195-01、R195-02 分别签闭。R196-01 须落实 17 笔规范来源的署名行，R196-02 须分别落实采纳短号与两条具名签闭全 ID 的出处，R196-03 须使主表 body_108 所称的新补正可从该笔取回。

MYOS2-LEAD-002-CODEX-EXEC-56 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7697481314)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-196 提交。MYOS2-A-X15 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-197 提交[后继合同](../267-kernel-ata-sct-capabilities-contract.md)。

以下为独审原件，SHA-256 短12 为 `480d6a22d0da`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196
role: independent_reviewer
record_type: independent_static_technical_review
evidence_class: 固定 Git 对象、已留存的原始 GitHub API 字节、源码与普通值独立复算
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-196
reviewer_task_id: 01a27459-d5c3-7740-8624-20601ec38321
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
date: '2026-12-14'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
lead_short12: caebeb9420c1
reviewed_exec_short12: c1f4a50dcee0
reviewed_exec_parent_short12: 5609a30d6b6b
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-56
reviewed_author_task_id: 01a27445-b137-75a0-a88b-cd1e3ae3071f
contract_designer_task_id: 01a27010-356d-7ff3-bd87-87615c9489b9
author_G04: PASS
author_stopped_at: '2026-12-14T19:38:46+08:00'
author_proof_sha256_short12: 5854ff73847a
read_channel: mixed
read_channel_detail: 本人直接读取固定 Git、规范原文和本机保存的实际 G00、发表回读及作者 G04 的 API 原件。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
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
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/types.h
- mykernel/drivers/ata/libata-core.c
- agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
guidance_readback:
  project_documents: 16
  work_order_lines:
  - 1
  - 610
  personal_entries: 28
  MA: MyOS2 现行 1.1-r10.359，共用 01–14、16 全文及接收配套。
  Mne: 接收、交接正确性和命名登记的指定范围。
status: final
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
reviewed_author_P6: 4/4/0
independent_recheck_P6: 4/4/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
closed_items:
- R195-01
- R195-02
D00:
- R196-01
- R196-02
- R196-03
document_ledger_after_review:
- 32
- 3
technical_deferred: 46
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- MyOS2:196:U196-01。需有分析权限、同一设备时点的 W76/W78 原字、与固定源码配对的装入对象或宏展开处，以及四个定义在此次消费的取字与结果记录。
- 另有 45 条继承技术待证，完整 ID、上一版原行和重开条件由 196 延期件逐项保存。
---

# 第 196 批独立技术审阅

**技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。** 独立重建四个 ATA 判断后，八案全部数值、类型、短路和两张依赖图均与六件相符。R195-01、R195-02 已分别签闭。本批有三项文档出处待补，涉及规范作者、历史全 ID，以及新补正的来源。 [266 的验收条件](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L489-L502) · [作者冻结清单](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L156-L167)

## 核收原件

266、195 具名裁定及检查点同在 lead@caebeb9420c1。195 独审原件的 33,689 字节落在已发表裁定 L87–310，224 个 LF，SHA-256 短 12 为 `8a29c2de3e27`。X15 的采纳在 L77–83。本人从作者、设计者以外的独立派单进入，核过 EXEC-56 于上海时间 19:38:46 完成的本人 G04 与停笔，原证 SHA-256 短 12 为 `5854ff73847a`。196 唯一父为 `5609a30d6b6b`，原 2,500 项非树对象的路径、类型、模式及对象标识全部保留。 [上轮采纳](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L75-L85) · [上轮具名原件](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L87-L310) · [同轮检查点](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md#L78-L99) · [本批执行提交](https://github.com/08822407d/MyOS2/commit/c1f4a50dcee0) · [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7697481314)

新增六件共 347,448 字节。下表从固定 Git 取数。作者原稿、发表缓存、固定与活动 Contents、API Blob 逐件同字节。P1 六件均为零。

| 文件 | 字节 | Git Blob 短 12 | SHA-256 短 12 | 来源版本数 / 用途数 |
| --- | --- | --- | --- | --- |
| [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md) | 42022 | 35c2557ae324 | 1994cfde93f5 | 30 / 55 |
| [kernel-ata-sata-feature-validity.md](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md) | 87142 | 018c86ab62ab | 310fcba3ffe3 | 10 / 142 |
| [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml) | 64920 | c0b81d4f79a9 | b92d852b4487 | 9 / 81 |
| [kernel-ata-sata-feature-validity-paths.dot](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot) | 16411 | 28dfa7e5cb99 | e4a208515e5f | 4 / 12 |
| [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml) | 68588 | 6a73a3eb70f8 | b2bebf2b1a83 | 12 / 44 |
| [evidence.md](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md) | 68365 | 743acf778689 | 2665529b4754 | 8 / 96 |

作者 G00 的 PR16 顶评、评审、行评为 33/1/0，PR17 为 393/30/0。作者 G04 时分别为 33/1/0、394/30/0，六列均核至空页，作者交付标记由零变一。四个完整 ref 的提交对象分别确认。time 与历史 master 的 flags、panic 原句在本侧各一、交叉为零。direct master@265f8a5a04cd 在这两处与 time 的 Blob 相同，实时 P9.7 排他条件未成立。 [G00 与三组金丝雀出处](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L182-L188) · [既有暂停、恢复与回读条件](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L506-L512)

## 八案、汇总与证据窗

A 路从 266 八行装入 256 个普通整数，按两个具名宏依次作比较和位与，两个内联函数各对自己的局部字判早退。B 路重新读固定合同，用闭区间 1…65534 及整除、余数还原四个掩码。每组分别比较整数、布尔及 null。下表依次列末项整数掩码与返回值。 [原输入和字段类型](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L438-L455) · [数组长度](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39) · [两个字号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L69-L71) · [两宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L572) · [两函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L604)

| 案 | W76 / W78 | valid76 / valid78 | AN | AA | HIPM | DIPM |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | 0000 / 002C | false / true | null / 0 | null / 0 | null / false | 8 / true |
| S02 | FFFF / 002C | false / true | null / 0 | null / 0 | null / false | 8 / true |
| S03 | 0200 / 0000 | true / false | 0 / 0 | 0 / 0 | 512 / true | null / false |
| S04 | 0200 / FFFF | true / false | 32 / 1 | 4 / 1 | 512 / true | null / false |
| S05 | 0200 / 0020 | true / true | 32 / 1 | 0 / 0 | 512 / true | 0 / false |
| S06 | 0001 / 000C | true / true | 0 / 0 | 4 / 1 | 0 / false | 8 / true |
| S07 | 0200 / 002C | true / true | 32 / 1 | 4 / 1 | 512 / true | 8 / true |
| S08 | 8201 / 802C | true / true | 32 / 1 | 4 / 1 | 512 / true | 8 / true |

S01 在首个比较阻断，S02 在第二个比较阻断，两案 DIPM 仍得 8/true。固定 W76=0200 时，S04 的 W78=FFFF 令 AN、AA 都返回整数 1，DIPM 在自己的守卫早退。S05 与 S06 的四个末项均求值，掩码依次为 32/0/512/0 和 0/4/0/8。S07 与 S08 在 W76、W78 上的异或差分别为 0x8001、0x8000，十项结果逐一相同。 [四组成组比较](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L257-L264)

A、B 的 80 项同值同类型。我又分别从事实件每组八行、主表每组八行重算八项，并逐案复核每组分子。按案数、W76 有效、W78 有效、AN 为 1、AA 为 1、HIPM 真、DIPM 真、跨字末项次数的次序，三组各得 8/6/6/4/4/5/5/12。只有 S03–S08 实际取两个跨字宏的末项，每案贡献 2，共 12，等于 2 × 6。三份合计分别位于事实件 L175、197、219，主表 L225、240、255。 [A 组明细、合计与分子](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml#L167-L184) · [B 组明细、合计与分子](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml#L189-L206) · [最终组明细、合计与分子](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml#L211-L228) · [主表三组](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L212-L255)

四窗按成品正式标签和紧随代码围栏读取，保留 TAB、续行反斜杠及末 LF，并在固定定义内比对。每窗逐字命中一次。作者 P6 和独审复核均为 4/4/0。 [四个原窗、物理行与说明](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L164-L210)

| 定义 | 源码行 | 成品引文行 | 字节 / TAB / LF | SHA-256 短 12 |
| --- | --- | --- | --- | --- |
| ata_id_has_atapi_AN | [L564–566](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L564-L566) | 170–172 | 149 / 17 / 3 | 4eb218c82a6d |
| ata_id_has_fpdma_aa | [L569–571](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L569-L571) | 181–183 | 149 / 17 / 3 | 737bdb1e0f1c |
| ata_id_has_hipm | [L593–596](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L593-L596) | 192–195 | 115 / 9 / 4 | 6debab2b258b |
| ata_id_has_dipm | [L600–603](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L600-L603) | 204–207 | 112 / 9 / 4 | dbc8f0640984 |

依合同重扫历史 lead、exec 的指定目录，Markdown/YAML/DOT 各有 821/3/0、599/391/187 件，四个标识符均零命中。time 的 205 个 C 源、632 个头文件依次命中 2/1/1/1 行。AN 的另一处命中是 libata-core.c L391 的双斜杠注释。 [固定查重集合和词界](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L459) · [注释行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L391) · [三次查重登记](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L187-L190)

## 两份依赖图与成品出处

事实 YAML 和 DOT 各有 6 个节点、6 条有向边，source 去重 2 个、target 去重 4 个。两张图独立取到同一组七个证据键。INPUT 直接取 266 的八案，N76 与 N78 直接取枚举，其他四键分别取固定定义。每条边的方向、用途、掩码式、案集及有序键均与原条件相符。下表两列样例分别列“读字 / 求末项”。 [六条边的合同次序](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L472-L483) · [事实件键、节点与边](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml#L232-L252) · [DOT 键、节点与边](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot#L63-L85) · [两图样例逐边回读](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L218-L247)

| 边 | role | 有序证据键 | S01 | S04 |
| --- | --- | --- | --- | --- |
| w76 → an | guard | INPUT → N76 → AN | true / false | true / false |
| w78 → an | gated_mask | INPUT → N76 → N78 → AN | false / false | true / true |
| w76 → aa | guard | INPUT → N76 → AA | true / false | true / false |
| w78 → aa | gated_mask | INPUT → N76 → N78 → AA | false / false | true / true |
| w76 → hipm | local_guard_and_mask | INPUT → N76 → HIPM | true / false | true / true |
| w78 → dipm | local_guard_and_mask | INPUT → N78 → DIPM | true / true | true / false |

从六件实际字节读取 73 处版本登记、430 处用途及其行段摘要。对三个 Markdown 文件的完整正文用 markdown-it-py 的 CommonMark 加表格规则解析，得到 201 个链接出现。索引 L153–190 有 31 次，主表 L192–274 有 108 次，证据件 L161–252 有 62 次，各有 31、42、34 个不同 URL。按每次出现核标签、目标、物理行与登记。证据件 L225、238 两个含内层方括号的标签均只算一个链接。以下三项给出逐笔复核时发现的出处差异。 [成品逐项验收](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L498-L500) · [含方括号的两处原输入标签](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L223-L238)

## 两项 195 文档分别签闭

**CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 CLOSED。** 十四笔分别从本件补正进入，先还原 195 原键、原用途、原 URL，再按新笔的有序入口取函数和枚举。6 笔 OR 独立复得 COMMAND_SET_3、COMMAND_SET_4 的依次比较，各以 0xC008 与 0x4008 对照，左侧成立即返回真。对应 W119、W120 从 L86、87 各取一次。4 笔支持定义和 4 笔启用定义均有自己的 const u16 * 形参、bool 返回、W86 第 15 位守卫、早退和第 6 位末项。W86 的赋值来自 L77，支持和启用分别以 W119、W120 为末项。 [逐笔判闭规则](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L398-L421) · [守卫字号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77) · [两个扩展字号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86-L87) · [OR 比较](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [两种 sense 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L766)

| 文件 | 195 原物理行 | 独立核回的用途 | 196 补正行 |
| --- | --- | --- | --- |
| 主表 | [68](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L68)、[72](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L72)、[73](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L73) | OR、支持、启用 | [L184–186](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L184-L186) |
| 事实件 | [53](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L53)、[57](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L57)、[58](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L58)、[166](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L166) | OR、支持、启用、OR 图键 | [L121–124](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml#L121-L124) |
| DOT | [48](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L48)、[74](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L74) | OR、OR 图键 | [L49–50](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot#L49-L50) |
| 延期件 | [61](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L61)、[62](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L62) | 支持、启用 | [L87–88](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L87-L88) |
| 证据件 | [75](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L75)、[79](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L79)、[80](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L80) | OR、支持、启用 | [L136–138](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L136-L138) |

**CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 CLOSED。** 从 196 事实件单笔入口回到 195 事实件 L64、其原 URL 所指 265 边表，以及 195 两份冻结图。我从三份边表分别取得下面六对 source、target 及有序键。两张旧图各自的 OR 键也已按前项核回。 [本项单独的入口和逐边出处](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml#L125-L149) · [195 原用途](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L64) · [265 边表](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226-L1235) · [195 事实图原行](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L172-L185) · [195 DOT 原行](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L78-L92)

| source → target | 三表一致的键序 | 265 / 195 事实 / 195 DOT 物理行 |
| --- | --- | --- |
| gate → closed | INPUT → N86 → GATE | 1230 / 180 / 87 |
| gate → w119 | INPUT → N86 → GATE → N119 → OR | 1231 / 181 / 88 |
| w119 → hit119 | INPUT → N86 → GATE → N119 → OR | 1232 / 182 / 89 |
| w119 → w120 | INPUT → N86 → GATE → N119 → N120 → OR | 1233 / 183 / 90 |
| w120 → hit120 | INPUT → N86 → GATE → N119 → N120 → OR | 1234 / 184 / 91 |
| w120 → miss | INPUT → N86 → GATE → N119 → N120 → OR → FALL | 1235 / 185 / 92 |

有向对共 6 个，每对各一次，两端合计出现 12 次。source 去重得到 gate、w119、w120。target 去重得到 closed、w119、hit119、w120、hit120、miss。两侧并集有 7 个节点，kind 为 terminal 的是 closed、hit119、hit120、miss。新用途明确写“六条有向边”，计数对象及重数相合。

## 本批文档退回项

**CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 OPEN。** 索引 L41–55、延期件 L33 和证据件 L34 共 17 笔规范版本登记把 `identity_lines` 指向原件 L1。其中 14 次得到 YAML 起始行 `---`，3 次得到文档标题。这些规范的原字节给出了制作人、起草人、对话名或其已知状态。266 要求登记实际消费来源的署名与实例行。17 笔版本摘要和范围摘要都可重得，登记的身份行未覆盖这些原有字段。 [来源署名与行段要求](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L498) · [索引的 15 笔](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L41-L55) · [延期件的 P04](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L33) · [证据件的 P03](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L34)

下表逐键列出可取署名的原件物理行。P03 和 P04 各有两份成品登记，分别核算。

| 来源键 | 196 原登记 | 原件实际署名字段 | 可核行段 |
| --- | --- | --- | --- |
| P00 | 索引 L42 | produced_by、model_per_owner | [原件 L6–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L6-L7) |
| P01 | 索引 L43 | created_by | [原件 L7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/README.md#L7) |
| P03 | 索引 L41、证据件 L34 | drafted_by | [原件 L8](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L8) |
| P04 | 索引 L44、延期件 L33 | conversation_display_name、produced_by、model_per_owner | [原件 L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L5-L7) |
| P05 | 索引 L45 | conversation_display_name、produced_by | [原件 L5–6](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md#L5-L6) |
| P06 | 索引 L46 | conversation_display_name、produced_by、model_per_owner | [原件 L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L5-L7) |
| P07 | 索引 L47 | conversation_display_name、produced_by、model_per_owner | [原件 L6–10](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L6-L10) |
| P08 | 索引 L48 | produced_by、model_per_owner、conversation_display_name | [原件 L6–8](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L6-L8) |
| P09 | 索引 L49 | conversation_display_name、produced_by、model_per_owner | [原件 L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md#L5-L7) |
| P10 | 索引 L50 | conversation_display_name、produced_by、model_per_owner | [原件 L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md#L5-L7) |
| P11 | 索引 L51 | conversation_display_name、produced_by、model_per_owner | [原件 L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md#L5-L7) |
| P12 | 索引 L52 | conversation_display_name、produced_by、model_per_owner | [原件 L6–8](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md#L6-L8) |
| P13 | 索引 L53 | conversation_display_name、produced_by | [原件 L5–6](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L5-L6) |
| P14 | 索引 L54 | conversation_display_name、produced_by、model_per_owner | [原件 L5–9](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md#L5-L9) |
| P15 | 索引 L55 | conversation_display_name、produced_by、model_per_owner | [原件 L5–9](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md#L5-L9) |

判闭时从各补正笔复得原登记行、原 L1 及对应原件自身的署名行，逐笔核实可见身份。P07 的 produced_by 原值为 unknown，对话名和 Owner 报告的档位另有原行。历史材料有自报或未记录的值时，按该材料已有字段记载。P02 的约定模板仅作格式依据。

**CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 OPEN。** 延期件 L57 的 `adopted_closures.data` 把两个带 `CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::` 前缀的全 ID 归到 195 裁定 L67–69。该窗实际是 `closed_items`、`R194-01`、`R194-02` 三行。两个带完整前缀的签闭分别在同一文件 L282、284。延期件 L61、62 及 L123、124 已保存两条签闭的其他有效入口。判闭时从 L57 的独立补正核回短号列表，再逐条取实际全 ID 与签闭原行，检查这笔用途和其全部直接来源相符。 [当前登记和两笔具名原件入口](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L57-L62) · [两条已闭历史项](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L123-L124) · [采纳短号原文](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L67-L69) · [两条完整 ID 和签闭](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L282-L284)

**CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 OPEN。** 主表 L182 的 `body_108.data` 同时声称旧范围指向函数以及“具体字号由新登记在同笔补齐”。唯一目标是 195 主表 L68–73，给出旧 OR、支持与启用三笔及各自的函数窗。196 新补正位于本主表 L184–186，正文 L272 已指向其记录名。新补正的实质已通过 R195-01 验收。判闭时从 L182 这笔用途复取旧登记及其实际字段，凡该笔同时承诺新补正，还须由本笔得到三条新登记和所用枚举。也可把旧用途限定于原窗，并将新补正的用途明确登记在其直接来源上。 [当前用途和三笔新补正](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L182-L186) · [本件补正说明](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L270-L272) · [唯一目标的三条旧登记](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L68-L73) · [每处所称数据和直接来源](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L498-L500)

195 作者原账的 28 个已闭文档、2 个待签文档和 45 个技术待证，均已逐 ID 对回原行、状态及重开条件。195 独审签闭两条 R194 后，196 作者冻结账为 30/2/46。本人此次再签闭两条 R195，并登记三条 R196，得到 **32 个已闭文档、3 个待补文档、46 个技术待证**。新技术项 `MyOS2:196:U196-01` 继续等待可归于同一设备、时点和装入对象的既有取字及结果记录和相应权限。完整本地 P9、项目程序与脚本、预处理、编译链接、Graphviz、VM、设备 I/O、安全测试与项目运行均为 `NOT_RUN`。 [196 冻结账与历史文档](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L90-L127) · [逐 ID 的继承技术待证与新项](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L128-L175)

签署人 MYOS2-LEAD-002-CODEX-REVIEW-196，实例 `01a27459-d5c3-7740-8624-20601ec38321`，可见配置 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。
