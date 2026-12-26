---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X17
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X17（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-26'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/308-kernel-pci-pme-state-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md
open_questions:
- MyOS2:238:U238-01 及既有 87 门按各自原授权、证据及重开条件待证。新门需要指定构建、同一功能同次 PMC 与 PMCSR 两份原字，以及对相同查询的直接消费者。
- 完整本地 P9 和实际设备运行证据留待另行授权。
followup_id: CORE-KERNEL-PCI-PME-STATE-FIELDS-238
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b263-b3d8-7ff0-8187-4702f0dd1a2d
    canonical: MYOS2-LEAD-002-CODEX-EXEC-98
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b27e-dba2-7bc1-ba26-352e2b1654d6
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-238
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b291-c97c-7282-b3d9-1941b8fe9428
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-239
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-98
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-238
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-239
published_by: MYOS2-A-X17
reviewed_exec_short12: 4d0667cc35aa
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
author_P6: 19/19/0
independent_recheck_P6: 19/19/0
independent_report_sha256_short12: cbeff1b53562
designed_contract_sha256_short12: 9ce8ca5e813b
D00: []
closed_items:
- R237-01
- R237-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第238批独立技术裁定与主线采纳

第 238 批 PCI 电源管理十二案通过有界源码验收。图 A、B 各 144/107/37/107，独审 P6 为 19/19/0。R237-01、R237-02 与 D00-237 分别签闭，D00-238 为空。作者冻结 129/2/88/219，审后 131/0/88/219。正式裁定 PASS_PENDING_LOCAL。

本席具名独审原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-98 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8093870669)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-238 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-239 提交[后继合同](../309-kernel-pcie-payload-read-request-sizes-contract.md)。

以下为独审原件，SHA-256 短12 为 `cbeff1b53562`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-PME-STATE-FIELDS-238
batch: 238
record_type: independent_review_original
evidence_class: 阶段二固定源码、实发六件、历史原签及发布凭证独立核验
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-238
reviewer_task_id: 01a2b27e-dba2-7bc1-ba26-352e2b1654d6
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T21:35:44.247750+08:00'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec: 4d0667cc35aa
exec_parent: e355cab05900
released_lead: 5c0d1e365d34
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
closed_items:
- R237-01
- R237-02
D00: []
D00_235: EMPTY
D00_236: CLOSED_BY_REVIEW_237
D00_237: CLOSED_BY_REVIEW_238
D00_238: EMPTY
author_P6: 19/19/0
recheck_P6: 19/19/0
P1: PASS
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- MyOS2:238:U238-01 及既有 87 门按各自原授权、证据及重开条件待证。新门需要指定构建、同一功能同次 PMC 与 PMCSR 两份原字，以及对相同查询的直接消费者。
- 完整本地 P9 和实际设备运行证据留待另行授权。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/308-kernel-pci-pme-state-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-bridge-address-windows237-reviewed-pci-pme-state-fields238.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md
source_versions: 固定提交、文件名、Blob 及全文摘要见各表。具名原件按首次签者及全文摘要定位。
source_ranges: 全部原窗从 1 计物理行，含两端和行尾。类型值摘要按原序紧凑 UTF-8 JSON 核算。
author_frozen:
- 129
- 2
- 88
- 219
after_review:
- 131
- 0
- 88
- 219
first_return: []
---

# 第 238 批 PCI 电源管理字段独立裁定

第 238 批 PCI 电源管理十二案通过有界源码验收。图 A、B 各 144/107/37/107，独审 P6 为 19/19/0。R237-01、R237-02 与 D00-237 分别签闭，D00-238 为空。作者冻结 129/2/88/219，审后 131/0/88/219。正式裁定 PASS_PENDING_LOCAL。

技术裁定 PASS_BOUNDED_SOURCE_MODEL。合格范围为给定能力 ID、起点及两份可缺席的观测字。共有 88 项实际观察待证。MYOS2-LEAD-002-CODEX-REVIEW-238 对技术与文档分别独立裁定，MYOS2-A-X17 负责主线采纳与发表。

## 两项退回及集合裁定

R237-01 于上海 2026-12-26T21:35:43.129937+08:00 由本席签 CLOSED。首退 12b1d6bc11d9，首见 2026-12-26T20:14:55.839+08:00，首次署名 2026-12-26T20:16:59.027+08:00。逐版重搜 mykernel 的 12 个完整词，共 45 行。E237 的 42 个明列行号中有 32 个缺本版精确单行，全数中缺 35 行，12 个文件版本中缺 9 个。E238 的 /repairs/R237-01/versions 给出全部 45 行的提交、原路径、单行、用途和摘要。16 个旧引文另在 E237 本文中逐字复核。

I237.L761 和 C308.L192 沿用了旧表的行号。以发表文件首行的 YAML 分隔符计数，E237 三个实际键为 L27 /source_versions、L28 /source_ranges、L29 /consumption_index/symbol_search。D238.L8249 和 E238 的补证均可按这三个物理位置重新读回。

R237-02 于上海 2026-12-26T21:35:43.809500+08:00 由本席签 CLOSED。首退 cc74f873e796，首见 2026-12-26T20:15:25.461+08:00，首次署名 2026-12-26T20:16:59.427+08:00。FIRST237.L5264 的值确为 C307.L320，该行仅含一个 LF。D237.L342 的 frozen_index 确指 D236.L255-340，其中有 85 门、284 个判据。该窗没有 U236-01。该行同时保存的 original 正确指向 D236.L441-461。D238.L8250 分别保留两处错误、旧 source_ranges 的错误用途及正确原指针。

C307.L319 导航到 U236-01 的 20 键原根，有类型摘要 14b06fb8400e。C307.L321 导航到五个比较键，FIRST238 对 U236-01 的比较直接使用这两处及 D237.L342 的实际键。FIRST237 的 C307.L76 是标题，真正的 Owner 原令在 C307.L78，D237.L487 载明原更正。U237-01 的独立原根在 D237.L465-485，20 键摘要 174af5241ef6，两个原门分别查过。

| 原判据 | U236 原值位置及有类型摘要 | U237 原值位置及有类型摘要 |
| --- | --- | --- |
| scope | D236.L452 · 079ef68c538a | D237.L476 · 9d0b4a87f76b |
| authorization_needed | D236.L453 · ce7edeed482a | D237.L477 · 689daa52a88b |
| evidence_needed | D236.L454 · c4be43e5777e | D237.L478 · 29b2fb48116f |
| reopen_when | D236.L455 · 6399ed74c33a | D237.L479 · 47c62a059088 |
| related_prior_scope | D236.L459 · 39dc01ceb412 | D237.L483 · 61bb21d6a1af |

R1、R2 的首退者均为 MYOS2-LEAD-002-CODEX-REVIEW-237（01a2b23d-9e86-71f3-b040-87aeb5fbc3d0，gpt-6.2-astra / max，UNATTESTED）。其采纳稿中 I237.L761、L762 的实际首退、L764 的集合及 L812 的独审末签分别复开。D238 的末签为 L8273。T、E、M 各自的 /consumption_index/deferred 同时回到两件首退、旧错指、补证字段和 D 的这一末签。

| 退回 | 后签件 | 当前补正原位 | D 原签行 | 消费者签时（上海） |
| --- | --- | --- | --- | --- |
| R237-01 | T | D238.L8249 | D238.L8273 | 2026-12-26T21:10:11.145640+08:00 |
| R237-01 | E | D238.L8249 | D238.L8273 | 2026-12-26T21:10:13.822113+08:00 |
| R237-01 | M | D238.L8249 | D238.L8273 | 2026-12-26T21:10:16.576914+08:00 |
| R237-02 | T | D238.L8250 | D238.L8273 | 2026-12-26T21:10:11.145640+08:00 |
| R237-02 | E | D238.L8250 | D238.L8273 | 2026-12-26T21:10:13.822113+08:00 |
| R237-02 | M | D238.L8250 | D238.L8273 | 2026-12-26T21:10:16.576914+08:00 |

D00-237 于上海 2026-12-26T21:35:43.809526+08:00 单独签 CLOSED。D238.L7825 的两项限定成员与 I237.L764 原清单相合，两项均已由本席独立签闭。I237.L87、L759 的 R236-01 与 L89 的 D00-236 维持前次裁定。I235.L683 的 D00-235 维持 EMPTY。

## 两个字的独立复算

A 依固定定义先算 P 的位 9、10 和五位向量，再按查询或 C 的低二位选位。B 从 DOT 的具名属性重建路径，将原字拆为低位在先的 16 位表，用状态名选位，由二位真值表重算状态以及两旗组合。对两边分别比对有序候选、实际输入、端点、输出类型、可用性、零次原因、假值和消费次数。

V04、V05 的 D1 可选位和 D1 PME 支持恰为相反组合。V07、V08 都以 Q=4 查询 D3cold，C 均编码 D3hot。查询支持分别为 0、1，C 所指状态的支持分别为 1、0。两案的相等比较均为 OUT_OF_ENCODING。V11 的相等比较为有值的假。两旗共置只说明该字中的位值。

| 案 | 起点/ID | P/C | Q | 分型 | D1/D2 | 向量 | 查询支持 | 可选查询 | C 态 | 使能/状态 | 相等 | 共置 | C 态支持 | 正格 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 40/05 | ffff/8103 | 4 | WRONG_CAP | — | — | — | — | — | — | — | — | — | 2 |
| V02 | 44/01 | 缺/缺 | 0 | NO_WORDS | — | — | — | — | — | — | — | — | — | 3 |
| V03 | 50/01 | 0000/0000 | 0 | BOTH | 0/0 | 0 | 0 | — | 0 | 0/0 | 1 | 0 | 0 | 11 |
| V04 | 60/01 | 1000/0101 | 1 | BOTH | 0/0 | 2 | 1 | 0 | 1 | 1/0 | 1 | 0 | 1 | 12 |
| V05 | 70/01 | 0200/8001 | 1 | BOTH | 1/0 | 0 | 0 | 1 | 1 | 0/1 | 1 | 0 | 0 | 12 |
| V06 | 80/01 | 2400/8102 | 2 | BOTH | 0/1 | 4 | 1 | 1 | 2 | 1/1 | 1 | 1 | 1 | 12 |
| V07 | 90/01 | 4000/0003 | 4 | BOTH | 0/0 | 8 | 0 | — | 3 | 0/0 | — | 0 | 1 | 10 |
| V08 | a0/01 | 8000/8103 | 4 | BOTH | 0/0 | 16 | 1 | — | 3 | 1/1 | — | 1 | 0 | 10 |
| V09 | b0/01 | f800/缺 | 3 | CAP_ONLY | 0/0 | 31 | 1 | — | — | — | — | — | — | 6 |
| V10 | c0/01 | 缺/8002 | 2 | CTRL_ONLY | — | — | — | — | 2 | 0/1 | 1 | 0 | — | 7 |
| V11 | d0/01 | 8fff/7efa | 0 | BOTH | 1/1 | 17 | 1 | — | 2 | 0/0 | 0 | 0 | 0 | 11 |
| V12 | e0/01 | 6000/8103 | 3 | BOTH | 0/0 | 12 | 1 | — | 3 | 1/1 | 1 | 1 | 1 | 11 |

错误 ID 时仍保留接收的原字与存在标志。ID 合格即可形成 base+2、base+4 的两个位置。只有 PMC 时保留其支持域，只有 PMCSR 时保留其状态与旗；缺双字仍能形成分类。零次数另按 WRONG_CAP、MISSING_PMC、MISSING_CTRL、NOT_APPLICABLE、OUT_OF_ENCODING 核回。

| 边 | A 输入 → 输出 | B 局部箭头 | 各图全量 | 各图三案 |
| --- | --- | --- | --- | --- |
| E01 | ID → is_pm | capability_id → capability_matches | 12/12/0/12 | 3/3/0/3 |
| E02 | is_pm + base → offsets | capability_matches → register_slots | 12/11/1/11 | 3/3/0/3 |
| E03 | P → optional_D1_D2 | pmc_word → pmc_optional_slots | 12/9/3/9 | 3/2/1/2 |
| E04 | P → vector | pmc_word → pmc_state_slots | 12/9/3/9 | 3/2/1/2 |
| E05 | vector + Q → wake_Q | pmc_state_slots → queried_slot | 12/9/3/9 | 3/2/1/2 |
| E06 | optional_D1_D2 + Q → optional_Q | pmc_optional_slots → queried_optional_slot | 12/3/9/3 | 3/1/2/1 |
| E07 | C → observed | pmcsr_word → state_from_low_pair | 12/9/3/9 | 3/3/0/3 |
| E08 | C → enable_status | pmcsr_word → pmcsr_flag_slots | 12/9/3/9 | 3/3/0/3 |
| E09 | observed + Q → match | state_from_low_pair → same_named_state | 12/7/5/7 | 3/2/1/2 |
| E10 | enable_status → both_flags | pmcsr_flag_slots → flag_pair_row | 12/9/3/9 | 3/3/0/3 |
| E11 | vector + observed → wake_observed | pmc_state_slots → state_slot_from_pmcsr | 12/8/4/8 | 3/2/1/2 |
| E12 | ID + base + P + C + Q + is_pm + offsets + optional_D1_D2 + vector + wake_Q + optional_Q + observed + enable_status + match + both_flags + wake_observed → result | capability_id → named_result | 12/12/0/12 | 3/3/0/3 |

两图各 144/107/37/107，V04/V08/V10 各 36/29/7/29。下表为具名值的原物理行、含尾行摘要和有类型值摘要。FIRST238、D238、T238、E238、M238 的各 72 次样本引用分别回到了这些原格和本图的箭头或定义，共 360 次。

| 案/边 | A 原格 · 行 / 值 SHA | B 具名属性 · 行 / 值 SHA | 取数状态 | 次数 |
| --- | --- | --- | --- | --- |
| V04/E01 | A238.L183 · facc96972b60 · b4d77cd6351f | B238.L149 · 9bed534d279e · b9cb2952a10d | CONSUMED | 1 |
| V04/E02 | A238.L184 · 6eb34a36d432 · ad2fcb97b951 | B238.L163 · 208780e0608f · d6adaf202e75 | CONSUMED | 1 |
| V04/E03 | A238.L185 · a53672f32ecc · a36a59534c38 | B238.L177 · 3b5a72c5e018 · 8e0fb307931f | CONSUMED | 1 |
| V04/E04 | A238.L186 · 53d63784ce1b · 9cd089e0a7e8 | B238.L191 · 5ed3bfa5c3af · 8c81f5967fee | CONSUMED | 1 |
| V04/E05 | A238.L187 · 8d2207353ce9 · 08f127c23c9b | B238.L205 · 423e72badf55 · 21cc98b9e768 | CONSUMED | 1 |
| V04/E06 | A238.L188 · f82bf012c4f9 · c77f8a4199b7 | B238.L219 · 79424caf6df9 · cf0cfaa4e9aa | CONSUMED | 1 |
| V04/E07 | A238.L189 · 21029b99d12e · e1f51bb27611 | B238.L233 · 414b28cf23ea · fedad9ac3f94 | CONSUMED | 1 |
| V04/E08 | A238.L190 · 3a504ce06f2a · 3a68751031ab | B238.L247 · eff3641e272e · 583083c47a1b | CONSUMED | 1 |
| V04/E09 | A238.L191 · 11f091323c12 · ae33ad497591 | B238.L261 · e9d28c23f34d · 511e14a2bfd1 | CONSUMED | 1 |
| V04/E10 | A238.L192 · 8405bb2e72d0 · afb799fc26a2 | B238.L275 · cf7b10c78f74 · 45e95b0d368c | CONSUMED | 1 |
| V04/E11 | A238.L193 · d205131e5cae · edf412a6bfe3 | B238.L289 · ffc5b43a5706 · fe0c9ec526c5 | CONSUMED | 1 |
| V04/E12 | A238.L194 · 8289aa8cb26c · a624f4aa29ac | B238.L303 · 01aa66e1bea3 · d0fd48da7859 | CONSUMED | 1 |
| V08/E01 | A238.L235 · f38bcf4bc4db · 2d1ab0b5cedc | B238.L153 · 999229219399 · b0f933bbd2b8 | CONSUMED | 1 |
| V08/E02 | A238.L236 · d3a86dfac0ad · 71fc294bf9a4 | B238.L167 · 73649ba01421 · eb9c93baf36e | CONSUMED | 1 |
| V08/E03 | A238.L237 · cdc02bae6cb1 · 32dec6c2b1ed | B238.L181 · 2a5ae7a2f578 · e772e9da4438 | CONSUMED | 1 |
| V08/E04 | A238.L238 · 8dfee6033203 · f2a565492d2a | B238.L195 · 56349aa71062 · 0a0a27c45678 | CONSUMED | 1 |
| V08/E05 | A238.L239 · aec638a25460 · 0e690a794131 | B238.L209 · 466a8378760e · 8d1dd0e5531e | CONSUMED | 1 |
| V08/E06 | A238.L240 · 83cdfbe1f8ef · 90a850d986f5 | B238.L223 · bc625b3d55b7 · 72b2ff2b29ee | NOT_APPLICABLE | 0 |
| V08/E07 | A238.L241 · 250bcf32f23d · 62a663bd537e | B238.L237 · f3d85d15594c · cb73040ff3f7 | CONSUMED | 1 |
| V08/E08 | A238.L242 · 5b8f2f456400 · 12e0dbb0f993 | B238.L251 · d506193a23d1 · f17c58bdaea9 | CONSUMED | 1 |
| V08/E09 | A238.L243 · 5f6aa2a4130c · 3e3d4a5f0fb7 | B238.L265 · 843d3d77e294 · 5ff6aec9593d | OUT_OF_ENCODING | 0 |
| V08/E10 | A238.L244 · ba5569fb37ac · 3223909746bc | B238.L279 · d7e35dc1b6a5 · 8630c3947298 | CONSUMED | 1 |
| V08/E11 | A238.L245 · 2fec5c7c17b0 · 377cbf9e0a4b | B238.L293 · 010d68ea0356 · b160a65d644c | CONSUMED | 1 |
| V08/E12 | A238.L246 · e9a7871ebd13 · f69cac1c2e34 | B238.L307 · d0ea23c8b4a8 · 45ba9022bc3f | CONSUMED | 1 |
| V10/E01 | A238.L261 · 88e172949e70 · 439e84759b64 | B238.L155 · f9291b90d654 · f16c63cdd3ae | CONSUMED | 1 |
| V10/E02 | A238.L262 · c80fa6479643 · 5d764f10cf9d | B238.L169 · cab9538cb996 · aec58d17c282 | CONSUMED | 1 |
| V10/E03 | A238.L263 · 91fffa720ce2 · 040459787a52 | B238.L183 · 35ab548a90be · e4e19b1a1fd2 | MISSING_PMC | 0 |
| V10/E04 | A238.L264 · 27fbe6e3a4bf · a8687bd3f646 | B238.L197 · 040d1b48426c · cf5aec46a9a4 | MISSING_PMC | 0 |
| V10/E05 | A238.L265 · b7098c121b29 · 46a46d4df19c | B238.L211 · 9fabeed0cda9 · 368271e5e6ec | MISSING_PMC | 0 |
| V10/E06 | A238.L266 · bf8e36d70075 · c5ebefa9ac27 | B238.L225 · fb45d5785935 · 8f10a3a76022 | MISSING_PMC | 0 |
| V10/E07 | A238.L267 · 444563aa7710 · c8216bf91279 | B238.L239 · fc4e43fe7ef7 · 2263c4aafb16 | CONSUMED | 1 |
| V10/E08 | A238.L268 · 761e5c485244 · db1151bbb1ce | B238.L253 · 28dfc975d2c5 · f0d30de6d7d1 | CONSUMED | 1 |
| V10/E09 | A238.L269 · 3a8390d3d2fe · 190b81870bdf | B238.L267 · 2304fd64823e · b4a9bb26d9c6 | CONSUMED | 1 |
| V10/E10 | A238.L270 · cce3311f03e1 · db2a67f36ca9 | B238.L281 · a1e34773ffc6 · b3d6eb842379 | CONSUMED | 1 |
| V10/E11 | A238.L271 · e5ed73d092b7 · 609b524748c1 | B238.L295 · 9a09c05e2645 · ff9bd39e22bf | MISSING_PMC | 0 |
| V10/E12 | A238.L272 · e6931e3ee0d8 · baa10c01f542 | B238.L309 · 10a63f14be51 · 3a3f14e12f52 | CONSUMED | 1 |

## 定义内引文与固定提交

P6 为 19/19/0，19 个引证均在 E238。逐条核对固定版本、仓内路径、定义起止、标签、带行尾的逐字摘录、对应命题和实际消费。Q18、Q19 在 DEV.L500-709 的 typedef struct pci_dev 内，闭合名称为 pci_dev_s。T238.L276 说明 pm_cap、pme_support 与 d1_support/d2_support 成员。DEV.L544-546、PROBE.L164 的 current_state 文字均在注释内。

| 槽 | 定义/符号 | 固定摘录 | 定义原窗 | 原窗 SHA | E 原稿行 |
| --- | --- | --- | --- | --- | --- |
| Q01 | PCI_CAP_ID_PM | REG.L210 | REG.L210 | ec44718b6815 | E238.L482-482 |
| Q02 | PCI_PM_PMC | REG.L237 | REG.L237 | eee04077c62e | E238.L491-491 |
| Q03 | PCI_PM_CTRL | REG.L253 | REG.L253 | d53e415405e8 | E238.L500-500 |
| Q04 | PCI_PM_CAP_D1 | REG.L243 | REG.L243 | b95b52e6d167 | E238.L509-509 |
| Q05 | PCI_PM_CAP_D2 | REG.L244 | REG.L244 | c1b9a84e63ec | E238.L518-518 |
| Q06 | PCI_PM_CAP_PME_MASK | REG.L246 | REG.L246 | 7fd7f4a121bd | E238.L527-527 |
| Q07 | PCI_PM_CAP_PME_SHIFT | REG.L252 | REG.L252 | 4fabc3846f33 | E238.L536-536 |
| Q08 | PCI_PM_CAP_PME_D0 | REG.L247 | REG.L247 | db29d7c303e0 | E238.L545-545 |
| Q09 | PCI_PM_CAP_PME_D1 | REG.L248 | REG.L248 | 1c21445c5e13 | E238.L554-554 |
| Q10 | PCI_PM_CAP_PME_D2 | REG.L249 | REG.L249 | 97b49c9cf07c | E238.L563-563 |
| Q11 | PCI_PM_CAP_PME_D3hot | REG.L250 | REG.L250 | b2232e889eeb | E238.L572-572 |
| Q12 | PCI_PM_CAP_PME_D3cold | REG.L251 | REG.L251 | 325ec329bf04 | E238.L581-581 |
| Q13 | PCI_PM_CTRL_STATE_MASK | REG.L254 | REG.L254 | d67773c0cb7d | E238.L590-590 |
| Q14 | PCI_PM_CTRL_PME_ENABLE | REG.L256 | REG.L256 | 81317e8a190d | E238.L599-599 |
| Q15 | PCI_PM_CTRL_PME_STATUS | REG.L259 | REG.L259 | d330da1c09a5 | E238.L608-608 |
| Q16 | PCI_D3hot | DEV.L354 | DEV.L354 | bbd9ecf9e712 | E238.L617-617 |
| Q17 | PCI_D3cold | DEV.L355 | DEV.L355 | 3af53794355a | E238.L626-626 |
| Q18 | pci_dev | DEV.L548-550 | DEV.L500-709 | e2add5e78db3 | E238.L635-637 |
| Q19 | pci_dev | DEV.L552-553 | DEV.L500-709 | 99c867cc3658 | E238.L646-647 |

| 旧槽 | 第 237 批符号 | 固定摘录 | 原定义 | 原窗 SHA | E237 原稿行 |
| --- | --- | --- | --- | --- | --- |
| Q01 | pci_setup_device | PROBE.L125-126 | PROBE.L111-283 | 305e06f0ea9e | E237.L43-44 |
| Q02 | PCI_base_configuration_space | DEV.L156-157 | DEV.L114-212 | 6074ad8b3acd | E237.L53-54 |
| Q03 | PCI_base_configuration_space | DEV.L160-161 | DEV.L114-212 | 76d6afea32f9 | E237.L63-64 |
| Q04 | PCI_base_configuration_space | DEV.L163-164 | DEV.L114-212 | ae5fab9cfe56 | E237.L73-74 |
| Q05 | PCI_base_configuration_space | DEV.L166-167 | DEV.L114-212 | bddfbbe5ef1a | E237.L83-84 |
| Q06 | PCI_base_configuration_space | DEV.L169-170 | DEV.L114-212 | 392bb6fc7994 | E237.L93-94 |
| Q07 | PCI_IO_RANGE_TYPE_MASK | REG.L136 | REG.L136 | de60b2d30310 | E237.L103-103 |
| Q08 | PCI_IO_RANGE_TYPE_16 | REG.L137 | REG.L137 | bf0632175a5e | E237.L112-112 |
| Q09 | PCI_IO_RANGE_TYPE_32 | REG.L138 | REG.L138 | ba6a23c0d599 | E237.L121-121 |
| Q10 | PCI_IO_RANGE_MASK | REG.L139 | REG.L139 | 065aa4bd3b1e | E237.L130-130 |
| Q11 | PCI_MEMORY_RANGE_TYPE_MASK | REG.L144 | REG.L144 | cfbd7f7065ff | E237.L139-139 |
| Q12 | PCI_MEMORY_RANGE_MASK | REG.L145 | REG.L145 | e8ab02c2e561 | E237.L148-148 |
| Q13 | PCI_PREF_RANGE_TYPE_MASK | REG.L148 | REG.L148 | 0428258fb4f0 | E237.L157-157 |
| Q14 | PCI_PREF_RANGE_TYPE_32 | REG.L149 | REG.L149 | 343205656cdd | E237.L166-166 |
| Q15 | PCI_PREF_RANGE_TYPE_64 | REG.L150 | REG.L150 | 7f03fb2bae29 | E237.L175-175 |
| Q16 | PCI_PREF_RANGE_MASK | REG.L151 | REG.L151 | 3c738a93d801 | E237.L184-184 |

源码 time a039d9803ade、direct master 265f8a5a04cd、historical master e8e60cd19540 各以 Git 对象独立读取。三版的 REG、DEV、PROBE、PDECL 在各自路径上字节相同。固定选题目录在 1746af8b7482 与 e355cab05900 分别有 951、1582 个叶文件，本题五词在这两个集合中完整词各零命中。

| 三版共同原件 | 仓内路径 | Blob | B/LF/CR/TAB · 全文 SHA |
| --- | --- | --- | --- |
| REG | mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | 61841/1136/0/2973 · 2b63a298f700 |
| DEV | mykernel/include/linux/device/pci.h | ea7f708f9879 | 105777/2815/0/5672 · 775cc51862f7 |
| PROBE | mykernel/drivers/pci/probe.c | e808a2e9aa98 | 8664/301/0/389 · 95278ad0ab1f |
| PDECL | mykernel/drivers/pci/pci.h | 838b762151d2 | 28252/822/0/1120 · ad143ff74cdd |

| 搜索 | 完整词 | time 原行 | 角色 | 三版单行 SHA | 三版旧登记 |
| --- | --- | --- | --- | --- | --- |
| 本题 | PCI_PM_CAP_PME_MASK | REG.L246 | 宏定义 | 7fd7f4a121bd | —/—/— |
| 本题 | PCI_PM_CAP_PME_D3cold | REG.L251 | 宏定义 | 325ec329bf04 | —/—/— |
| 本题 | PCI_PM_CTRL_STATE_MASK | REG.L254 | 宏定义 | d67773c0cb7d | —/—/— |
| 本题 | PCI_PM_CTRL_PME_ENABLE | REG.L256 | 宏定义 | 81317e8a190d | —/—/— |
| 本题 | PCI_PM_CTRL_PME_STATUS | REG.L259 | 宏定义 | d330da1c09a5 | —/—/— |
| R237-01 | pci_setup_device | PDECL.L243 | 驱动声明 | 1652757bb589 | 否/否/否 |
| R237-01 | pci_setup_device | PROBE.L102 | 说明注释 | b2ee3207220f | 否/否/否 |
| R237-01 | pci_setup_device | PROBE.L111 | 函数定义 | f665d57d317f | 否/否/否 |
| R237-01 | pci_setup_device | PROBE.L299 | 活动调用 | 9850ecc7e032 | 否/否/否 |
| R237-01 | PCI_base_configuration_space | DEV.L114 | 结构定义 | 63ca98f9f7bb | 否/否/否 |
| R237-01 | PCI_IO_RANGE_TYPE_MASK | REG.L136 | 宏定义 | de60b2d30310 | 是/否/否 |
| R237-01 | PCI_IO_RANGE_TYPE_16 | REG.L137 | 宏定义 | bf0632175a5e | 是/否/否 |
| R237-01 | PCI_IO_RANGE_TYPE_32 | REG.L138 | 宏定义 | ba6a23c0d599 | 是/否/否 |
| R237-01 | PCI_IO_RANGE_MASK | REG.L139 | 宏定义 | 065aa4bd3b1e | 是/否/否 |
| R237-01 | PCI_MEMORY_RANGE_TYPE_MASK | REG.L144 | 宏定义 | cfbd7f7065ff | 是/否/否 |
| R237-01 | PCI_MEMORY_RANGE_MASK | REG.L145 | 宏定义 | e8ab02c2e561 | 是/否/否 |
| R237-01 | PCI_PREF_RANGE_TYPE_MASK | REG.L148 | 宏定义 | 0428258fb4f0 | 是/否/否 |
| R237-01 | PCI_PREF_RANGE_TYPE_32 | REG.L149 | 宏定义 | 343205656cdd | 是/否/否 |
| R237-01 | PCI_PREF_RANGE_TYPE_64 | REG.L150 | 宏定义 | 7f03fb2bae29 | 是/否/否 |
| R237-01 | PCI_PREF_RANGE_MASK | REG.L151 | 宏定义 | 3c738a93d801 | 是/否/否 |

三版新词各 5 处，旧词各 15 处。旧词每版 4 份文件。pci_setup_device 在 PDECL.L243 为驱动声明，PROBE.L102 为说明文字，L111 为函数定义，L299 为调用。E238 对三版分别直接登记 15 个本题命中和 45 个旧词命中。

## 作者冻结、发布及逐件出处

作者 MYOS2-LEAD-002-CODEX-EXEC-98（01a2b263-b3d8-7ff0-8187-4702f0dd1a2d，gpt-6.2-sol / max，UNATTESTED）。每件均以真实发表的六个普通 Blob 重开，签者与各件真实末签相合。各范围含原行尾，类型值另做序列化核对。

| 件及文件名 | Blob | B/LF/CR/TAB · SHA | 版本/原窗/有型引用 | 真实签位 | 签时（上海） |
| --- | --- | --- | --- | --- | --- |
| A · facts-and-boundaries.yaml | 6a479e285ceb | 177532/299/0/0 · 6f85def0c156 | 3/76/0 | A238.L299 | 2026-12-26T20:55:15.059445+08:00 |
| B · kernel-pci-pme-state-fields-paths.dot | 8bedc78138a4 | 247937/313/0/0 · 57f7e5602d02 | 3/76/0 | B238.L142 | 2026-12-26T20:55:15.076539+08:00 |
| D · deferred-findings.yaml | e52b0c25856c | 2439573/8273/0/0 · 0efae57de1e3 | 148/7638/2649 | D238.L8273 | 2026-12-26T21:01:29.539906+08:00 |
| T · kernel-pci-pme-state-fields.md | edf66abe704c | 89602/363/0/0 · 1672e6fc5b06 | 17/211/160 | T238.L265 | 2026-12-26T21:10:11.145640+08:00 |
| E · evidence.md | fd7445ced63e | 206167/650/0/98 · 01101685d0dc | 36/372/320 | E238.L450 | 2026-12-26T21:10:13.822113+08:00 |
| M · MANIFEST.md | fb94ec6c1465 | 147804/456/0/0 · 4adb88577d83 | 61/328/287 | M238.L436 | 2026-12-26T21:10:16.576914+08:00 |

各件原版本与单行、区段含尾值共按 207 个源别名比对。包含首笔的去重复有型引用 2765 个，另验证 2729 个结构化取值的起止物理行，DOT 属性由实际箭头下的原文解析。M 的 /consumption_index/per_file_freeze 逐件回读先签的五件。430310 B 的 FIRST238 原件摘要 15009b4020b9。

Owner 在 MYOS2-A-X17 原生轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b、序号 4706 授权第 236–240 批。作者、独审、308 合同设计三席原生 UUID 各自独立。本人此次只读复查已落盘的发布记录。

作者 G00 上海 2026-12-26T20:49:33+08:00，项目四 ref、PR16/17 全量分页至空、旧评原字段及唯一前回执一致。两处旧和新标记在 G00 为 798/2386，G04 为 799/2385。作者 G00 直接回查 214 个评论，两个 G04 均回查 215 个。旧 PR16 的 75 条 issue 评论与 1 条评审保持原字。PR17 从 477 到 478 条 issue 评论，行评为零，评审 30 条。唯一新增正式评论 8093870669。

执行提交 4d0667cc35aa 的唯一父为 e355cab05900。旧树 2752 项一一保全，新增目录仅六件，共 3308615 B，新树 2758 项。六件的活动 Contents、固定 Contents、API Blob 和候选逐字一致。D 的两个 Contents 通道回到各自固定的原始内容。X17 G04 2026-12-26T21:13:11+08:00，作者独立 G04 2026-12-26T21:14:25+08:00，具名停笔 2026-12-26T21:15:59.093887+08:00。

P1 六件通过公开字节检查。P2 与 P6 见引文表，P3 采用固定提交。P4 的分支判断限于实读配置与原文，P5 外部技术断言为零，P7 实际观察待证，P8 使用原笔与原提交。P9 选核 1/2/3/4/5/7/8/9/11/13，另计 6/10/12 为外部技术断言 0、源码差分 0、常规新文件 6。完整本地 P9、项目程序、编译、预处理、链接、Graphviz、VM 与实际 I/O 均 NOT_RUN。

| 项目 | 现行/历史位置 | 现行行 SHA | 历史行 SHA | time/direct 各自四格 |
| --- | --- | --- | --- | --- |
| FLAGS | FLAGS.L41 / FLAGS_direct_master.L41 / FLAGS_historical_master.L40 | cbbe2a0a6613 | c507a180ec1d | 1/1/0/0 |
| PANIC | PANIC.L79 / PANIC_direct_master.L79 / PANIC_historical_master.L79 | fbc05cdd7f27 | 274d8814828a | 1/1/0/0 |

CMAKE_C_FLAGS 的实际配置在 FLAGS.L57-70，FLAGS.L58 是赋值起行。完整 FLAGS.L1-85 的含尾 SHA 为 67d64e8ae02f。另重取 CONV.L6、PROTO.L22、RETRY.L74 的启动原句；相应行摘要为 35a326e1d050, face5cd8d85d, 5b7332ae86e9。

## 64 件初发材料与 87 门

每个门均查到初发提交、实际根键、字段原序、类型、值及具体比较键。1128 项字段为 738 个字符串、201 个布尔、93 个列表、69 个字典、27 个整数。294 个判据均与初发根相应字段相合。450 项原有签字段按当年实形核对，D229–237 另比 90 个明确头键和 65 个实际末签键。

| 初发件 | 提交 | Blob | 全文 SHA | 当年签键/明确头键/末签键 | 末签物理行 |
| --- | --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | c81b9a45724b | 398b6196d06c | 5/0/0 | 当年原键 |
| OD175 | 3221fd6694e9 | a66a6c581707 | 5ecce74e398f | 6/0/0 | 当年原键 |
| OD176 | bebc77514916 | 77c1375c5c4a | 28dcd06f772c | 6/0/0 | 当年原键 |
| OD177 | b96fa017a84c | 49c4f06742a6 | f79eb0bea32a | 6/0/0 | 当年原键 |
| OD178 | 44222d7c168a | c55110b0bba0 | e3422e41eb11 | 6/0/0 | 当年原键 |
| OD179 | 6ffe327fdab7 | 0366cee79d7c | 1aa7483a310e | 9/0/0 | 当年原键 |
| OD180 | 341c0ed276d6 | 441fb44a45b7 | f493b3e6e9e5 | 9/0/0 | 当年原键 |
| OD181 | f604678d9ef1 | 3dc3a8a1770b | aa103613d1de | 9/0/0 | 当年原键 |
| OD182 | 792c5000c8c5 | e4507e5d6c53 | cc9d65f15dd7 | 9/0/0 | 当年原键 |
| OD183 | e6afac9fce0a | e9a32ec83af6 | f90cf6343285 | 9/0/0 | 当年原键 |
| OD184 | 2c5f2b3a0c4c | 54639bb4ce70 | ecb6348da76a | 9/0/0 | 当年原键 |
| OD185 | 3e453ef865ee | b0868cf01fcd | ac18921c7d91 | 9/0/0 | 当年原键 |
| OD186 | a920ec4d1014 | 56094b21993c | f10fc78cfaee | 9/0/0 | 当年原键 |
| OD187 | c7ec472fb901 | 9e1ff679245e | ccc0bdf06a36 | 9/0/0 | 当年原键 |
| OD188 | 40460128d004 | a7234c53395b | 40c213b784e2 | 9/0/0 | 当年原键 |
| OD189 | e8a607809191 | cbf9e9cb4833 | 9a332a0f31e3 | 9/0/0 | 当年原键 |
| OD190 | 06c13a4e7176 | d96df92b3c61 | 4c0e6b702b99 | 9/0/0 | 当年原键 |
| OD191 | bca848e9ff22 | d4d815625f1d | e15fc8599a69 | 9/0/0 | 当年原键 |
| OD192 | 5d728b2a17cd | 58841c9fb573 | b01ced01cebc | 9/0/0 | 当年原键 |
| OD193 | 6d5a42f56122 | f88a0a4333ba | 63c4238d7a8d | 9/0/0 | 当年原键 |
| OD194 | 1c334a46913b | f7244bcd63b3 | e1bf4828b866 | 9/0/0 | 当年原键 |
| OD195 | 5609a30d6b6b | cf9118a9a75f | 920039973601 | 9/0/0 | 当年原键 |
| OD196 | c1f4a50dcee0 | 6a73a3eb70f8 | b2bebf2b1a83 | 9/0/0 | 当年原键 |
| OD197 | cc6afad68774 | 76c29ce79ada | 0a54c8e9ff91 | 9/0/0 | 当年原键 |
| OD198 | b726e21576be | 2e987252e037 | fea5f53d413e | 9/0/0 | 当年原键 |
| OD199 | e0e958f2f59d | 7ec8b1f35322 | 638b82133d74 | 9/0/0 | 当年原键 |
| OD200 | 1e3cea1b4afd | beebd5fe6c80 | 6668aecdfb02 | 9/0/0 | 当年原键 |
| OD201 | 98129d5da5ed | 3275c3664b30 | 54578677248f | 9/0/0 | 当年原键 |
| OD202 | 477102a8ac40 | 92c677039d6b | 2c80d3477f0d | 9/0/0 | 当年原键 |
| OD203 | a057d8d960e4 | c5be26050255 | 24636fd04f4a | 9/0/0 | 当年原键 |
| OD204 | 37f4f7283f87 | 0c80e8b70623 | 0ac02c128bf1 | 9/0/0 | 当年原键 |
| OD205 | 8a36a195b4bd | 5c86e7df9055 | 617f39ab4f3c | 9/0/0 | 当年原键 |
| OD206 | f0a53e9be8cc | 82d096df3a93 | 18777c307309 | 9/0/0 | 当年原键 |
| OD207 | b95a7b943914 | 52d13a9cc2a1 | 1e38ed4e0226 | 9/0/0 | 当年原键 |
| OD208 | 00c3e397cfe8 | b57b7087955b | dda1739f0f24 | 9/0/0 | 当年原键 |
| OD209 | c1aa06f3db5c | 688599f4a9fc | 8272de7c57d6 | 9/0/0 | 当年原键 |
| OD210 | 70ec23a6e021 | e92eca9bbbae | 88d0507a6ab3 | 9/0/0 | 当年原键 |
| OD211 | 65bdd0f9361d | d9c39d4bd39f | 7614e8786fd1 | 9/0/0 | 当年原键 |
| OD212 | 3c125777367a | 929aa725b8da | 94b0e5417ead | 9/0/0 | 当年原键 |
| OD213 | ec37b2660cd3 | 9353dd80a875 | f3fd0791c6dc | 9/0/0 | 当年原键 |
| OD214 | ab5082b86f47 | 44c196272970 | 11a17f1313d4 | 9/0/0 | 当年原键 |
| D215 | db74f81d30f9 | a7db623e07f0 | 57a495c5ff25 | 9/0/0 | 当年原键 |
| D216 | d4b4805b5cd6 | cbb2c3667c7d | 72272935a77f | 9/0/0 | 当年原键 |
| D217 | aac6ed240413 | 522770f17858 | c3314f23ade2 | 10/0/0 | 当年原键 |
| D218 | de0a3519c60a | 34dcb3a025d1 | 97c844b52a87 | 10/0/0 | 当年原键 |
| D219 | 10f03c00a907 | 299336a5d1dc | 5a34a8435425 | 9/0/0 | 当年原键 |
| D220 | b66fb134d84a | 43586e51f037 | 94222f59b7f4 | 9/0/0 | 当年原键 |
| D221 | 9810123f7254 | 1e92fd7efea2 | d35909090da6 | 10/0/0 | 当年原键 |
| D222 | bff88e261b48 | 6162a2c185ce | 0bf61f3694bb | 10/0/0 | 当年原键 |
| D223 | f87b6085b1a0 | 62bc7bbd29f8 | 2ccea048c790 | 10/0/0 | 当年原键 |
| D224 | 1031eea0aeac | 03eb91bfa6d5 | 1610699ef7b1 | 1/0/0 | 当年原键 |
| D225 | edd14796a535 | 44f958b07364 | b84050d1fb73 | 2/0/0 | 当年原键 |
| D226 | 24f58445072b | bd9fe22ce6c9 | 49286b5fe879 | 2/0/0 | 当年原键 |
| D227 | 4e2486c25b41 | aea4ec745128 | c9e509f884dc | 2/0/0 | 当年原键 |
| D228 | 653a77340578 | 3dd9c3427c38 | f63fa756cd49 | 2/0/0 | 当年原键 |
| D229 | bbab61ed8fc5 | fd3b4d568a2e | 5da6ab1ea563 | 2/10/7 | D229.L397 |
| D230 | a17d072bca0f | 459cf9b5ac2b | 46d728d0b888 | 0/10/7 | D230.L402 |
| D231 | 93e971b89b89 | 9fb8afaa2820 | 8d2acea289e4 | 0/10/7 | D231.L411 |
| D232 | 96d61c257a5b | 850cb82bdc8b | 239a9e9833bb | 0/10/7 | D232.L4141 |
| D233 | 1887885a9b4a | 907ed5d9a69c | 1cfc0387a14b | 0/10/7 | D233.L500 |
| D234 | 18df5fdb3297 | b7e19df11492 | e8a6b775ae1d | 0/10/7 | D234.L496 |
| D235 | 86f1323a969d | 6b8123553def | 3de898fd7ce3 | 0/10/7 | D235.L490 |
| D236 | 360b02f915bb | 4ec1186c6baf | 639257b28dd8 | 0/10/8 | D236.L464 |
| D237 | e355cab05900 | c0d0467dc143 | 59620916def3 | 0/10/8 | D237.L489 |

| 限定门 | 初发原键 | 物理原窗 | 原序键数 | 有类型根 SHA | 比较键数 | 合同表行 |
| --- | --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | /evidence_boundaries/0 | OD174.L51-67 | 10 | 8f7f3b7c4389 | 3 | C308.L247 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | /evidence_boundaries/1 | OD174.L68-82 | 10 | dd82110248ee | 3 | C308.L247 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | /evidence_boundaries/0 | OD175.L527-546 | 11 | f61fb0ce4690 | 3 | C308.L248 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | /evidence_boundaries/1 | OD175.L547-562 | 10 | 47066cde47cb | 3 | C308.L248 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | /evidence_boundaries/0 | OD176.L474-493 | 10 | 54a253f60c28 | 3 | C308.L249 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | /evidence_boundaries/1 | OD176.L494-508 | 10 | 8df9cbf6797d | 3 | C308.L249 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | /evidence_boundaries/0 | OD177.L841-875 | 11 | 8ca506a36211 | 3 | C308.L250 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | /evidence_boundaries/1 | OD177.L876-898 | 11 | 9171b2985fd6 | 3 | C308.L250 |
| MyOS2:178:U178-01 | /evidence_boundaries/0 | OD178.L472-506 | 12 | 2bd643613bef | 3 | C308.L251 |
| MyOS2:178:U178-02 | /evidence_boundaries/1 | OD178.L507-540 | 12 | 116441e01f78 | 3 | C308.L251 |
| MyOS2:178:U178-03 | /evidence_boundaries/2 | OD178.L541-569 | 12 | e72d0750ef4d | 3 | C308.L251 |
| MyOS2:178:U178-04 | /evidence_boundaries/3 | OD178.L570-602 | 12 | bfa745a2b46e | 3 | C308.L251 |
| MyOS2:179:U179-01 | /current_evidence_boundaries/0 | OD179.L733-773 | 11 | 4a7a30f5305e | 3 | C308.L252 |
| MyOS2:179:U179-02 | /current_evidence_boundaries/1 | OD179.L774-814 | 11 | 39b9bd87383a | 3 | C308.L252 |
| MyOS2:180:U180-01 | /new_technical_items/0 | OD180.L507-545 | 11 | 995ce3ec923b | 3 | C308.L253 |
| MyOS2:180:U180-02 | /new_technical_items/1 | OD180.L546-568 | 11 | e924ed2b54f8 | 3 | C308.L253 |
| MyOS2:181:U181-01 | /new_technical_gaps/0 | OD181.L799-853 | 12 | 9c8e65a25001 | 3 | C308.L254 |
| MyOS2:181:U181-02 | /new_technical_gaps/1 | OD181.L854-904 | 11 | c7e1dbd6eae1 | 3 | C308.L254 |
| MyOS2:182:U182-01 | /new_technical_gaps/0 | OD182.L777-793 | 11 | f9f47b6a7550 | 3 | C308.L255 |
| MyOS2:182:U182-02 | /new_technical_gaps/1 | OD182.L794-809 | 11 | 3d3788020dbc | 3 | C308.L255 |
| MyOS2:183:U183-01 | /new_technical_gaps/0 | OD183.L736-754 | 11 | 0afb35d5afb4 | 3 | C308.L256 |
| MyOS2:183:U183-02 | /new_technical_gaps/1 | OD183.L755-770 | 11 | ca4b72d80ce2 | 3 | C308.L256 |
| MyOS2:184:U184-01 | /new_technical_gaps/0 | OD184.L1088-1098 | 11 | 8606b5863a0a | 3 | C308.L257 |
| MyOS2:184:U184-02 | /new_technical_gaps/1 | OD184.L1099-1109 | 11 | 722b5a6623c7 | 3 | C308.L257 |
| MyOS2:184:U184-03 | /new_technical_gaps/2 | OD184.L1110-1120 | 11 | f149f8e51306 | 3 | C308.L257 |
| MyOS2:185:U185-01 | /new_technical_gaps/0 | OD185.L1869-1892 | 11 | bb24931b2e8d | 3 | C308.L258 |
| MyOS2:185:U185-02 | /new_technical_gaps/1 | OD185.L1893-1908 | 11 | 1d3bf9bb6518 | 3 | C308.L258 |
| MyOS2:186:U186-01 | /new_technical_gaps/0 | OD186.L3733-3748 | 11 | 59eb2c2532dc | 3 | C308.L259 |
| MyOS2:186:U186-02 | /new_technical_gaps/1 | OD186.L3749-3764 | 11 | e186bf0abdf6 | 3 | C308.L259 |
| MyOS2:186:U186-03 | /new_technical_gaps/2 | OD186.L3765-3781 | 11 | 4616ba43d896 | 3 | C308.L259 |
| MyOS2:187:U187-01 | /new_technical_gaps/0 | OD187.L908-923 | 11 | b663144fe8c9 | 3 | C308.L260 |
| MyOS2:187:U187-02 | /new_technical_gaps/1 | OD187.L924-939 | 11 | 35096968716b | 3 | C308.L260 |
| MyOS2:188:U188-01 | /new_technical_gaps/0 | OD188.L930-940 | 11 | 38f414ec9979 | 3 | C308.L261 |
| MyOS2:188:U188-02 | /new_technical_gaps/1 | OD188.L941-951 | 11 | d2ef394cb780 | 3 | C308.L261 |
| MyOS2:189:U189-01 | /new_technical_gaps/0 | OD189.L2126-2160 | 11 | 637a16f5c419 | 3 | C308.L262 |
| MyOS2:189:U189-02 | /new_technical_gaps/1 | OD189.L2161-2189 | 11 | 5f438cc55ea1 | 3 | C308.L262 |
| MyOS2:190:U190-01 | /new_technical_gaps/0 | OD190.L913-928 | 11 | b8d34f9f2787 | 3 | C308.L263 |
| MyOS2:190:U190-02 | /new_technical_gaps/1 | OD190.L929-943 | 11 | 140f472a0385 | 3 | C308.L263 |
| MyOS2:191:U191-01 | /new_technical_gaps/0 | OD191.L1920-1936 | 11 | bb9c87e3c93e | 3 | C308.L264 |
| MyOS2:191:U191-02 | /new_technical_gaps/1 | OD191.L1937-1951 | 11 | 5e438a401f48 | 3 | C308.L264 |
| MyOS2:192:U192-01 | /new_technical_gaps/0 | OD192.L3353-3399 | 11 | 27fa5756e9f5 | 3 | C308.L265 |
| MyOS2:192:U192-02 | /new_technical_gaps/1 | OD192.L3400-3434 | 11 | a6d53dc8e1b7 | 3 | C308.L265 |
| MyOS2:193:U193-01 | /new_technical_gaps/0 | OD193.L266 | 11 | 7706402024c7 | 3 | C308.L266 |
| MyOS2:194:U194-01 | /new_technical_gaps/0 | OD194.L315 | 11 | 490b3f3690c5 | 3 | C308.L267 |
| MyOS2:195:U195-01 | /new_technical_gaps/0 | OD195.L233 | 11 | a0cc8aa31ed4 | 3 | C308.L268 |
| MyOS2:196:U196-01 | /new_technical_gaps/0 | OD196.L175 | 11 | aedf8ebdd52e | 3 | C308.L269 |
| MyOS2:197:U197-01 | /new_technical_gaps/0 | OD197.L252 | 12 | e8ee4ff11fdf | 3 | C308.L270 |
| MyOS2:198:U198-01 | /new_technical_gaps/0 | OD198.L418 | 14 | 2513944c48ee | 5 | C308.L271 |
| MyOS2:199:U199-01 | /new_technical_gaps/0 | OD199.L170 | 13 | 343279a3e580 | 5 | C308.L272 |
| MyOS2:200:U200-01 | /new_technical_gaps/0 | OD200.L166 | 9 | 8b256f7bd3bd | 2 | C308.L273 |
| MyOS2:201:U201-01 | /new_technical_gaps/0 | OD201.L174 | 10 | 14e2fa89b303 | 1 | C308.L274 |
| MyOS2:202:U202-01 | /new_technical_gaps/0 | OD202.L148 | 9 | 29f61b4e34aa | 2 | C308.L275 |
| MyOS2:203:U203-01 | /new_technical_gaps/0 | OD203.L152 | 11 | 0bbd90029865 | 3 | C308.L276 |
| MyOS2:204:U204-01 | /new_technical_gaps/0 | OD204.L158 | 12 | 1a4c5948d3ad | 4 | C308.L277 |
| MyOS2:205:U205-01 | /new_technical_gaps/0 | OD205.L167 | 12 | 61720fa0d28d | 4 | C308.L278 |
| MyOS2:206:U206-01 | /new_technical_gaps/0 | OD206.L683 | 12 | c32441ab899a | 3 | C308.L279 |
| MyOS2:207:U207-01 | /new_technical_gaps/0 | OD207.L1209-1328 | 10 | 6845e27c2a60 | 3 | C308.L280 |
| MyOS2:208:U208-01 | /history_records/129 | OD208.L5841 | 10 | d33f818b71f6 | 3 | C308.L281 |
| MyOS2:209:U209-01 | /new_technical_gaps/0 | OD209.L1210 | 9 | f1b39a7eff9f | 2 | C308.L282 |
| MyOS2:210:U210-01 | /new_technical_gaps/0 | OD210.L187 | 10 | 004ea9dcd936 | 3 | C308.L283 |
| MyOS2:211:U211-01 | /new_technical_gap | OD211.L201 | 10 | 8c43b93fa768 | 2 | C308.L284 |
| MyOS2:212:U212-01 | /new_technical_gap | OD212.L505 | 11 | fa51fb59e969 | 3 | C308.L285 |
| MyOS2:213:U213-01 | /new_technical_gap | OD213.L1976 | 10 | db310495dc9a | 3 | C308.L286 |
| MyOS2:214:U214-01 | /new_technical_gap/gates | OD214.L3200 | 10 | 79308c4196e0 | 3 | C308.L287 |
| MyOS2:215:U215-01 | /new_technical_gap/gate | D215.L4917 | 10 | b66822d9a2f5 | 4 | C308.L288 |
| MyOS2:216:U216-01 | /new_technical_gap | D216.L3735 | 11 | 7b4d3df48b24 | 4 | C308.L289 |
| MyOS2:217:U217-01 | /new_technical_gap | D217.L117 | 14 | 60fb208fa4f6 | 4 | C308.L290 |
| MyOS2:218:U218-01 | /new_technical_gap | D218.L461 | 15 | a4b5f1e9db81 | 4 | C308.L291 |
| MyOS2:219:U219-01 | /new_technical_gap | D219.L469 | 15 | 867cf2a232e8 | 4 | C308.L292 |
| MyOS2:220:U220-01 | /new_technical_gap | D220.L118 | 15 | a315c367aeaf | 4 | C308.L293 |
| MyOS2:221:U221-01 | /new_technical_gap | D221.L302 | 20 | 6f925db0a783 | 4 | C308.L294 |
| MyOS2:222:U222-01 | /new_technical_gap | D222.L367 | 20 | a6084042f26a | 4 | C308.L295 |
| MyOS2:223:U223-01 | /new_technical_gap | D223.L395 | 22 | 05a2b4941f9f | 4 | C308.L296 |
| MyOS2:224:U224-01 | /new_technical_gap | D224.L416 | 22 | 73074900d600 | 4 | C308.L297 |
| MyOS2:225:U225-01 | /new_technical_gap | D225.L40 | 22 | 1084b4edd2c7 | 4 | C308.L298 |
| MyOS2:226:U226-01 | /new_technical_gap | D226.L43 | 22 | 211c5fea6056 | 4 | C308.L299 |
| MyOS2:227:U227-01 | /new_technical_gap | D227.L41 | 20 | 9251654122be | 4 | C308.L300 |
| MyOS2:228:U228-01 | /new_technical_gap | D228.L43 | 20 | 03c696df0804 | 5 | C308.L301 |
| MyOS2:229:U229-01 | /new_technical_gap | D229.L44 | 20 | b09ec91bb14f | 5 | C308.L302 |
| MyOS2:230:U230-01 | /new_technical_gap | D230.L43 | 20 | 0055965cf4e1 | 5 | C308.L303 |
| MyOS2:231:U231-01 | /new_technical_gap | D231.L44 | 20 | 2e93a17c455e | 5 | C308.L304 |
| MyOS2:232:U232-01 | /new_technical_gap | D232.L39 | 20 | b5d39ecf57b4 | 5 | C308.L305 |
| MyOS2:233:U233-01 | /new_technical_gap | D233.L460-480 | 20 | 940ec51ef5c9 | 5 | C308.L306 |
| MyOS2:234:U234-01 | /new_technical_gap | D234.L455-475 | 20 | ec1c9aa3eefe | 5 | C308.L307 |
| MyOS2:235:U235-01 | /new_technical_gap | D235.L465-485 | 20 | 5d4196bf0a55 | 5 | C308.L308 |
| MyOS2:236:U236-01 | /new_technical_gap | D236.L441-461 | 20 | 14b06fb8400e | 5 | C308.L309 |
| MyOS2:237:U237-01 | /new_technical_gap | D237.L465-485 | 20 | 174af5241ef6 | 5 | C308.L310 |

U238-01 在两图签署后由 MYOS2-LEAD-002-CODEX-EXEC-98 于上海 2026-12-26T20:58:40.191626+08:00 首签，D238.L8252-8272 保存 20 键，有类型根摘要 342720843c7a。唯一实质权限句 C308.L324，比较说明 L326，实施条件 L328，Owner 入口 L72。复核 U182-01/02、U217-01、U222-01、U232-01、U234-01、U235-01、U236-01、U237-01 的实际对象和消费者。前门分别约束构建选择/类分派、基本头、功能坐标、根回调、扩展头、链路、BAR/ROM 与桥窗口。新门另须同次 PM 能力起点、PMC/PMCSR 及同查询消费者。有限源码模型可用，实际执行推断继续阻断。

## 历史图、签闭事项与逐批分账

| 原图 / 组 | 物理原窗 | 含尾 SHA | 全量 | 三案 |
| --- | --- | --- | --- | --- |
| A/original_223 | A223.L48-126 | d86f97f6a5ad | 72/32/40/32 | 27/12/15/12 |
| B/original_223 | B223.L57-145 | c9ff5a3e23fa | 72/32/40/32 | 27/12/15/12 |
| A/original_224 | A224.L50-128 | 56d37c177e4b | 72/36/36/36 | 27/13/14/13 |
| B/original_224 | B224.L58-146 | 1e1c6911f992 | 72/36/36/36 | 27/13/14/13 |
| A/correction_224_of_223 | A224.L132-154 | fd360627b49d | 16/12/4/12 | 6/5/1/5 |
| B/correction_224_of_223 | B224.L154-172 | cbf73d19b242 | 16/12/4/12 | 6/5/1/5 |
| A/original_225 | A225.L45-123 | 54d0b343006f | 72/30/42/30 | 27/11/16/11 |
| B/original_225 | B225.L44-132 | 829ada72ed37 | 72/30/42/30 | 27/11/16/11 |
| A/original_226 | A226.L55-152 | 68fc91667d4b | 90/54/36/54 | 30/19/11/19 |
| B/original_226 | B226.L52-160 | fe2145bdf024 | 90/54/36/54 | 30/19/11/19 |
| A/original_227 | A227.L61-187 | 062c80164c8b | 120/54/66/81 | 45/25/20/44 |
| B/original_227 | B227.L52-186 | 1f4970f19188 | 120/54/66/81 | 45/25/20/44 |
| A/original_228 | A228.L66-152 | f4ddb727ed82 | 80/61/19/61 | 30/23/7/23 |
| B/original_228 | B228.L52-141 | e6571adaf476 | 80/61/19/61 | 30/23/7/23 |
| A/original_229 | A229.L71-199 | 32b41c81618f | 120/95/25/125 | 36/29/7/39 |
| B/original_229 | B229.L65-207 | 4511a9d1409b | 120/95/25/125 | 36/29/7/39 |
| A/original_230 | A230.L55-233 | 6cbc25edd492 | 168/74/94/81 | 42/19/23/22 |
| B/original_230 | B230.L39-220 | 5797ef285347 | 168/74/94/81 | 42/19/23/22 |
| A/original_231 | A231.L58-186 | 89f72fdff0e0 | 120/75/45/75 | 36/23/13/23 |
| B/original_231 | B231.L59-190 | d75858b36b36 | 120/75/45/75 | 36/23/13/23 |
| A/original_232 | A232.L53-211 | 2d9617a111a0 | 150/60/90/60 | 45/20/25/20 |
| B/original_232 | B232.L38-202 | 1ec613787eeb | 150/60/90/60 | 45/20/25/20 |
| A/original_233 | A233.L61-200 | 44b35ce14027 | 130/59/71/59 | 39/21/18/21 |
| B/original_233 | B233.L48-190 | d682e59eb4c8 | 130/59/71/59 | 39/21/18/21 |
| A/original_234 | A234.L53-201 | 9c2eeefbe462 | 140/66/74/66 | 42/28/14/28 |
| B/original_234 | B234.L37-190 | 1c7ce2951aae | 140/66/74/66 | 42/28/14/28 |
| A/original_235 | A235.L36-192 | a0cea498f4fd | 132/87/45/95 | 36/28/8/34 |
| B/original_235 | B235.L37-180 | 096eaae466ee | 132/87/45/95 | 36/28/8/34 |
| A/original_236 | A236.L38-248 | 684905a21e5e | 182/99/83/99 | 42/20/22/20 |
| B/original_236 | B236.L40-235 | 6a2e40bed320 | 182/99/83/99 | 42/20/22/20 |
| A/original_237 | A237.L38-248 | e6dab407c58f | 195/134/61/134 | 39/31/8/31 |
| B/original_237 | B237.L41-261 | a85ad878ece5 | 195/134/61/134 | 39/31/8/31 |

223–237 及 224 对 223 的修正共 3718 个原格、1098 个选案格。逐格打开两图的原键、实际属性和结构箭头，核方向、取数次数及类型摘要。236、237 的五个后签者分别有 420、390 个选案消费原位，逐项回到本图。修正视图另从初发 223 和 224 修正格重算。

R232-01 的原 B 属性按四个组分别核 27、27、16、30 行。R233-01 逐条回到 1518 个实用引用，其中原表 1484，补记 34 来自 28 个不同原窗。R234-01 的五处错行与对应校正原签，逐项对照了旧值、正确行与外层发表行。

| 旧图原格 | 早先错指 · 原行 SHA | 真实签行 · 原行 SHA |
| --- | --- | --- |
| A226.L152 | I233.L443 · 5daec9a2f9ec | I233.L442 · f009611251b4 |
| A227.L61 | I233.L444 · 4f3aa6857098 | I233.L443 · 5daec9a2f9ec |
| A227.L62 | I233.L445 · 12d46abf7511 | I233.L444 · 4f3aa6857098 |
| A227.L63 | I233.L446 · 73942925de7e | I233.L445 · 12d46abf7511 |
| A228.L152 | I233.L447 · 01ba4719c80b | I233.L446 · 73942925de7e |

| 已裁事项 | 确签原行 · 原行 SHA | 原席 | 独审末签 |
| --- | --- | --- | --- |
| R231-01 | I232.L704 · 94142d7d1a45 | MYOS2-LEAD-002-CODEX-REVIEW-232 | I232.L958 |
| R232-01 | I233.L836 · 5904b76843b0 | MYOS2-LEAD-002-CODEX-REVIEW-233 | I233.L896 |
| R232-02 | I233.L837 · 92cbb0d084b1 | MYOS2-LEAD-002-CODEX-REVIEW-233 | I233.L896 |
| D00-232 | I233.L417 · 23aaf9e06abf | MYOS2-LEAD-002-CODEX-REVIEW-233 | I233.L896 |
| R233-01 | I234.L727 · 20c699abe749 | MYOS2-LEAD-002-CODEX-REVIEW-234 | I234.L787 |
| D00-233 | I234.L156 · f6ee390539a9 | MYOS2-LEAD-002-CODEX-REVIEW-234 | I234.L787 |
| R234-01 | I235.L101 · 031bdddba121 | MYOS2-LEAD-002-CODEX-REVIEW-235 | I235.L751 |
| D00-234 | I235.L103 · 4b4d3ac7cf97 | MYOS2-LEAD-002-CODEX-REVIEW-235 | I235.L751 |
| D00-235 | I235.L683 · df384fd19860 | MYOS2-LEAD-002-CODEX-REVIEW-235 | I235.L751 |
| R236-01 | I237.L759 · ca1bccc16b6a | MYOS2-LEAD-002-CODEX-REVIEW-237 | I237.L812 |
| D00-236 | I237.L89 · 33e0222d57a7 | MYOS2-LEAD-002-CODEX-REVIEW-237 | I237.L812 |

| 批次 | 作者冻结 | 原独审后 | 实际签行窗 | 原末签 · SHA |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | AD216.L311-473 | AD216.L477 · 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | AD217.L300-466 | AD217.L470 · a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | AD218.L322-492 | AD218.L496 · eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | AD219.L254-428 | AD219.L432 · 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | AD220.L371-549 | AD220.L557 · b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | AD221.L373-554 | AD221.L562 · 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | AD222.L405-588 | AD222.L738 · 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | AD223.L407-592 | AD223.L747 · 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | AD224.L425-612 | AD224.L790 · a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | AD225.L469-658 | AD225.L763 · 11fb54909172 |
| 226 | 114/1/76/191 | 115/2/76/193 | AD226.L455-647 | AD226.L772 · e41921add542 |
| 227 | 115/2/77/194 | 117/1/77/195 | AD227.L410-604 | AD227.L765 · 3b412a4eab3a |
| 228 | 117/1/78/196 | 118/3/78/199 | AD228.L467-665 | AD228.L868 · 19849ea51747 |
| 229 | 118/3/79/200 | 121/1/79/201 | I229.L489-689 | I229.L782 · f2a5b1209873 |
| 230 | 121/1/80/202 | 122/1/80/203 | I230.L378-580 | I230.L677 · 4d4e54965a32 |
| 231 | 122/1/81/204 | 123/1/81/205 | I231.L366-570 | I231.L799 · 834a12ce24c9 |
| 232 | 123/1/82/206 | 124/2/82/208 | I232.L500-707 | I232.L958 · 15873018067c |
| 233 | 124/2/83/209 | 126/1/83/210 | I233.L630-839 | I233.L896 · 98229210bda6 |
| 234 | 126/1/84/211 | 127/1/84/212 | I234.L518-729 | I234.L787 · c6b2a8f7bfc2 |
| 235 | 127/1/85/213 | 128/0/85/213 | I235.L469-681 | I235.L751 · a72b57bc9675 |
| 236 | 128/0/86/214 | 128/1/86/215 | I236.L499-713 | I236.L764 · fb54b3b359fb |
| 237 | 128/1/87/216 | 129/2/87/218 | I237.L545-762 | I237.L812 · 6489d207d4a3 |

217 的实际 G00 先后由 AD217.L189 定位，218 的先读后取由 AD218.L214 定位。固定 I237.L545-762 是 218 行、31562 字节，含尾 SHA af2f52412aa9。I237 在 AD237.L87-898 唯一嵌入，自字节 3903 起，全文 SHA 785b89570ade，末签 L812 SHA 6489d207d4a3。D238 逐行保留原六列，前 215 项另向上回到 D237 的对应项。

## 本席逐项签词

以下四数顺序为已闭文档、开放文档、技术待证、总数。签行保留完整限定 ID。D00 分开签署。

| 限定 ID | 本次签词 | 此前类别 | 原签或首笔 | 冻结取数位置 | 原证 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | I237.L545 / AD237.L631 | D238.L7831 | I237 六列原签 e2d9e65f282b |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | I237.L546 / AD237.L632 | D238.L7832 | I237 六列原签 8feba2a66c7a |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | I237.L547 / AD237.L633 | D238.L7833 | I237 六列原签 638eedaa7c63 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | I237.L548 / AD237.L634 | D238.L7834 | I237 六列原签 b4e030743134 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | I237.L549 / AD237.L635 | D238.L7835 | I237 六列原签 398d47495d74 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | I237.L550 / AD237.L636 | D238.L7836 | I237 六列原签 d4ee47858183 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | I237.L551 / AD237.L637 | D238.L7837 | I237 六列原签 5e431c1cb94a |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | I237.L552 / AD237.L638 | D238.L7838 | I237 六列原签 2a4f9c8bd849 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | I237.L553 / AD237.L639 | D238.L7839 | I237 六列原签 e52e27e6fe03 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | I237.L554 / AD237.L640 | D238.L7840 | I237 六列原签 1341b5ccc962 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | I237.L555 / AD237.L641 | D238.L7841 | I237 六列原签 7152e1e12d76 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | I237.L556 / AD237.L642 | D238.L7842 | I237 六列原签 6e9811d27c9c |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | I237.L557 / AD237.L643 | D238.L7843 | I237 六列原签 1d9ee9d3040e |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | I237.L558 / AD237.L644 | D238.L7844 | I237 六列原签 c11d11cd21a6 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | I237.L559 / AD237.L645 | D238.L7845 | I237 六列原签 13fe7991c639 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | I237.L560 / AD237.L646 | D238.L7846 | I237 六列原签 5de40a6c274d |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | I237.L561 / AD237.L647 | D238.L7847 | I237 六列原签 b0985b2227a1 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | I237.L562 / AD237.L648 | D238.L7848 | I237 六列原签 b17abffb78f4 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | I237.L563 / AD237.L649 | D238.L7849 | I237 六列原签 014b813ad44c |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | I237.L564 / AD237.L650 | D238.L7850 | I237 六列原签 450c078195c6 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | I237.L565 / AD237.L651 | D238.L7851 | I237 六列原签 89d516dc2369 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | I237.L566 / AD237.L652 | D238.L7852 | I237 六列原签 f66bfbea0742 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | I237.L567 / AD237.L653 | D238.L7853 | I237 六列原签 df14f83f7abc |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | I237.L568 / AD237.L654 | D238.L7854 | I237 六列原签 dc956bb27b9c |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | I237.L569 / AD237.L655 | D238.L7855 | I237 六列原签 7903eb4a584f |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | I237.L570 / AD237.L656 | D238.L7856 | I237 六列原签 eb65e464e725 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | I237.L571 / AD237.L657 | D238.L7857 | I237 六列原签 69c2d96420ca |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | I237.L572 / AD237.L658 | D238.L7858 | I237 六列原签 b93daf26f26a |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | I237.L573 / AD237.L659 | D238.L7859 | I237 六列原签 4e034ebb45ce |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | I237.L574 / AD237.L660 | D238.L7860 | I237 六列原签 3b4338eb8daf |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | I237.L575 / AD237.L661 | D238.L7861 | I237 六列原签 d3ce50a45b33 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | I237.L576 / AD237.L662 | D238.L7862 | I237 六列原签 3808646c5846 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | I237.L577 / AD237.L663 | D238.L7863 | I237 六列原签 fde2620923a4 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | I237.L578 / AD237.L664 | D238.L7864 | I237 六列原签 72aff4e8199e |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | I237.L579 / AD237.L665 | D238.L7865 | I237 六列原签 2ccdbf326a5e |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | I237.L580 / AD237.L666 | D238.L7866 | I237 六列原签 982ae1674d4a |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | I237.L581 / AD237.L667 | D238.L7867 | I237 六列原签 4c769b692c33 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | I237.L582 / AD237.L668 | D238.L7868 | I237 六列原签 f840d8ea6778 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | I237.L583 / AD237.L669 | D238.L7869 | I237 六列原签 76182d460b2d |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | I237.L584 / AD237.L670 | D238.L7870 | I237 六列原签 a396e2ef3c1d |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | I237.L585 / AD237.L671 | D238.L7871 | I237 六列原签 0d530242a979 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | I237.L586 / AD237.L672 | D238.L7872 | I237 六列原签 673488e2db6e |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | I237.L587 / AD237.L673 | D238.L7873 | I237 六列原签 56d4e66fb0af |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | I237.L588 / AD237.L674 | D238.L7874 | I237 六列原签 1829d69bc48a |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | I237.L589 / AD237.L675 | D238.L7875 | I237 六列原签 a1f36d25df38 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | I237.L590 / AD237.L676 | D238.L7876 | I237 六列原签 f0732f6f05aa |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | I237.L591 / AD237.L677 | D238.L7877 | I237 六列原签 a38bac75ec00 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | I237.L592 / AD237.L678 | D238.L7878 | I237 六列原签 f1b5f9a26c4f |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | I237.L593 / AD237.L679 | D238.L7879 | I237 六列原签 0acf667a37ba |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | I237.L594 / AD237.L680 | D238.L7880 | I237 六列原签 9d9eed9c3a3e |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | I237.L595 / AD237.L681 | D238.L7881 | I237 六列原签 d2315dffeb52 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | I237.L596 / AD237.L682 | D238.L7882 | I237 六列原签 0ee821026683 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | I237.L597 / AD237.L683 | D238.L7883 | I237 六列原签 fc7e42bad277 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | I237.L598 / AD237.L684 | D238.L7884 | I237 六列原签 3e41f4842798 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | I237.L599 / AD237.L685 | D238.L7885 | I237 六列原签 ae288c0a6476 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | I237.L600 / AD237.L686 | D238.L7886 | I237 六列原签 e904bd1115d5 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | I237.L601 / AD237.L687 | D238.L7887 | I237 六列原签 350847b61642 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | I237.L602 / AD237.L688 | D238.L7888 | I237 六列原签 9398dbd4dd1e |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | I237.L603 / AD237.L689 | D238.L7889 | I237 六列原签 64b6e810fa13 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | I237.L604 / AD237.L690 | D238.L7890 | I237 六列原签 adb2b3dcf506 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | I237.L605 / AD237.L691 | D238.L7891 | I237 六列原签 97094532921e |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | I237.L606 / AD237.L692 | D238.L7892 | I237 六列原签 b942fc9319db |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | I237.L607 / AD237.L693 | D238.L7893 | I237 六列原签 4b460cd44588 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | I237.L608 / AD237.L694 | D238.L7894 | I237 六列原签 a801b6e34e3e |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | I237.L609 / AD237.L695 | D238.L7895 | I237 六列原签 17689aa2ba0b |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | I237.L610 / AD237.L696 | D238.L7896 | I237 六列原签 92b36ca14a10 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | I237.L611 / AD237.L697 | D238.L7897 | I237 六列原签 96afc9d223bf |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | I237.L612 / AD237.L698 | D238.L7898 | I237 六列原签 edd9863f4230 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | I237.L613 / AD237.L699 | D238.L7899 | I237 六列原签 d76447b14580 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | I237.L614 / AD237.L700 | D238.L7900 | I237 六列原签 ec9f233f1397 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | I237.L615 / AD237.L701 | D238.L7901 | I237 六列原签 33e17c8eab00 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | I237.L616 / AD237.L702 | D238.L7902 | I237 六列原签 ca7ca902284b |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | I237.L617 / AD237.L703 | D238.L7903 | I237 六列原签 7ac2b0b3a1ec |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | I237.L618 / AD237.L704 | D238.L7904 | I237 六列原签 1edb27178157 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | I237.L619 / AD237.L705 | D238.L7905 | I237 六列原签 c42c822fbf8f |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | I237.L620 / AD237.L706 | D238.L7906 | I237 六列原签 0ed10cf2c046 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | I237.L621 / AD237.L707 | D238.L7907 | I237 六列原签 9ab58bfc8ca6 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | I237.L622 / AD237.L708 | D238.L7908 | I237 六列原签 2dcea4c7a56d |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | I237.L623 / AD237.L709 | D238.L7909 | I237 六列原签 507d332cf531 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | I237.L624 / AD237.L710 | D238.L7910 | I237 六列原签 ecf81f89e0f9 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | I237.L625 / AD237.L711 | D238.L7911 | I237 六列原签 61d0d52d04a3 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | I237.L626 / AD237.L712 | D238.L7912 | I237 六列原签 cefeb085d346 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | I237.L627 / AD237.L713 | D238.L7913 | I237 六列原签 a81b403f727f |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | I237.L628 / AD237.L714 | D238.L7914 | I237 六列原签 86772f625eee |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | I237.L629 / AD237.L715 | D238.L7915 | I237 六列原签 fc4b0f8b0a32 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | I237.L630 / AD237.L716 | D238.L7916 | I237 六列原签 bd3d0049c1d8 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | I237.L631 / AD237.L717 | D238.L7917 | I237 六列原签 f014fef60654 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | I237.L632 / AD237.L718 | D238.L7918 | I237 六列原签 0c1bbd06fedf |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | I237.L633 / AD237.L719 | D238.L7919 | I237 六列原签 f9837b274e59 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | I237.L634 / AD237.L720 | D238.L7920 | I237 六列原签 728d9d01bd12 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | I237.L635 / AD237.L721 | D238.L7921 | I237 六列原签 be7d32a8839c |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | I237.L636 / AD237.L722 | D238.L7922 | I237 六列原签 816a3a05aab9 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | I237.L637 / AD237.L723 | D238.L7923 | I237 六列原签 dc714b7fcdf2 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | I237.L638 / AD237.L724 | D238.L7924 | I237 六列原签 a205ada67a6e |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | I237.L639 / AD237.L725 | D238.L7925 | I237 六列原签 988899ea2f09 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | I237.L640 / AD237.L726 | D238.L7926 | I237 六列原签 028ba8d67ab0 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | I237.L641 / AD237.L727 | D238.L7927 | I237 六列原签 550ffabb377f |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | I237.L642 / AD237.L728 | D238.L7928 | I237 六列原签 725d9b33cbc0 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | I237.L643 / AD237.L729 | D238.L7929 | I237 六列原签 2150933309bf |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | I237.L644 / AD237.L730 | D238.L7930 | I237 六列原签 36848cf86119 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | I237.L645 / AD237.L731 | D238.L7931 | I237 六列原签 a0dedb7bf0e2 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | I237.L646 / AD237.L732 | D238.L7932 | I237 六列原签 340da9f184d9 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | I237.L647 / AD237.L733 | D238.L7933 | I237 六列原签 8b4c6413206a |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | I237.L648 / AD237.L734 | D238.L7934 | I237 六列原签 759e36021636 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | I237.L649 / AD237.L735 | D238.L7935 | I237 六列原签 df41561a860c |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | I237.L650 / AD237.L736 | D238.L7936 | I237 六列原签 820deacbba2e |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | I237.L651 / AD237.L737 | D238.L7937 | I237 六列原签 5683cd4999d2 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | I237.L652 / AD237.L738 | D238.L7938 | I237 六列原签 1e9869b0ebc8 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | I237.L653 / AD237.L739 | D238.L7939 | I237 六列原签 dde93d0ebef7 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | I237.L654 / AD237.L740 | D238.L7940 | I237 六列原签 85476f1c7019 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | I237.L655 / AD237.L741 | D238.L7941 | I237 六列原签 d7c60dbc9a26 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | I237.L656 / AD237.L742 | D238.L7942 | I237 六列原签 6b956860b62c |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | I237.L657 / AD237.L743 | D238.L7943 | I237 六列原签 6c93161b3723 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | I237.L658 / AD237.L744 | D238.L7944 | I237 六列原签 a05aeabd40d4 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | I237.L659 / AD237.L745 | D238.L7945 | I237 六列原签 869f94a0a3b8 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | I237.L660 / AD237.L746 | D238.L7946 | I237 六列原签 3928e508556a |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | I237.L661 / AD237.L747 | D238.L7947 | I237 六列原签 d97706c7377d |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | I237.L662 / AD237.L748 | D238.L7948 | I237 六列原签 b52229897aaa |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | I237.L663 / AD237.L749 | D238.L7949 | I237 六列原签 1e728d2c7306 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | I237.L664 / AD237.L750 | D238.L7950 | I237 六列原签 7dc123297f6c |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | I237.L665 / AD237.L751 | D238.L7951 | I237 六列原签 dff90e8d3f11 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | I237.L666 / AD237.L752 | D238.L7952 | I237 六列原签 8f2068c1c7ff |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | I237.L667 / AD237.L753 | D238.L7953 | I237 六列原签 ca913864980b |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | I237.L668 / AD237.L754 | D238.L7954 | I237 六列原签 0ce6439de3cc |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | I237.L669 / AD237.L755 | D238.L7955 | I237 六列原签 890332d0c3a4 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | I237.L670 / AD237.L756 | D238.L7956 | I237 六列原签 131ffe29a30c |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | I237.L671 / AD237.L757 | D238.L7957 | I237 六列原签 11ad9eec3d96 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | I237.L672 / AD237.L758 | D238.L7958 | I237 六列原签 4f08e6a3a0ac |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | I237.L673 / AD237.L759 | D238.L7959 | I237 六列原签 36dc6173b6df |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | I237.L674 / AD237.L760 | D238.L7960 | I237 六列原签 550b07a1c7a2 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | I237.L675 / AD237.L761 | D238.L7961 | I237 六列原签 5122a5f42091 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | I237.L676 / AD237.L762 | D238.L7962 | I237 六列原签 d0b1d3708b5b |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | I237.L677 / AD237.L763 | D238.L7963 | I237 六列原签 082c0be46355 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | I237.L678 / AD237.L764 | D238.L7964 | I237 六列原签 c5397a76607d |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | I237.L679 / AD237.L765 | D238.L7965 | I237 六列原签 a24a4be869c8 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | I237.L680 / AD237.L766 | D238.L7966 | I237 六列原签 e5763ef3e19c |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | I237.L681 / AD237.L767 | D238.L7967 | I237 六列原签 7051e200c848 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | I237.L682 / AD237.L768 | D238.L7968 | I237 六列原签 872ebd12441c |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | I237.L683 / AD237.L769 | D238.L7969 | I237 六列原签 25678d844839 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | I237.L684 / AD237.L770 | D238.L7970 | I237 六列原签 75c2e330672f |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | I237.L685 / AD237.L771 | D238.L7971 | I237 六列原签 5b738ee3099a |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | I237.L686 / AD237.L772 | D238.L7972 | I237 六列原签 acd392695e98 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | I237.L687 / AD237.L773 | D238.L7973 | I237 六列原签 c95a323d28cc |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | I237.L688 / AD237.L774 | D238.L7974 | I237 六列原签 927854a1fadc |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | I237.L689 / AD237.L775 | D238.L7975 | I237 六列原签 dc4ed82587db |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | I237.L690 / AD237.L776 | D238.L7976 | I237 六列原签 24e292ef1717 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | I237.L691 / AD237.L777 | D238.L7977 | I237 六列原签 4daa132160b7 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | I237.L692 / AD237.L778 | D238.L7978 | I237 六列原签 f8f3dcaed492 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | I237.L693 / AD237.L779 | D238.L7979 | I237 六列原签 852d0ef204aa |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | I237.L694 / AD237.L780 | D238.L7980 | I237 六列原签 ae32178f42dc |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | I237.L695 / AD237.L781 | D238.L7981 | I237 六列原签 06429b778ba7 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | I237.L696 / AD237.L782 | D238.L7982 | I237 六列原签 1dac7d71e63f |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | I237.L697 / AD237.L783 | D238.L7983 | I237 六列原签 0f494ece6310 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | I237.L698 / AD237.L784 | D238.L7984 | I237 六列原签 5de2a8dd42ec |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | I237.L699 / AD237.L785 | D238.L7985 | I237 六列原签 4a40d156a3fe |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | I237.L700 / AD237.L786 | D238.L7986 | I237 六列原签 c727f7885341 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | I237.L701 / AD237.L787 | D238.L7987 | I237 六列原签 19f7f9deb3c2 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | I237.L702 / AD237.L788 | D238.L7988 | I237 六列原签 0f53ef2788cc |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | I237.L703 / AD237.L789 | D238.L7989 | I237 六列原签 b9c2a3f38aff |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | I237.L704 / AD237.L790 | D238.L7990 | I237 六列原签 796acbb8e435 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | I237.L705 / AD237.L791 | D238.L7991 | I237 六列原签 e9ca97b15dfc |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | I237.L706 / AD237.L792 | D238.L7992 | I237 六列原签 84fe89222263 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | I237.L707 / AD237.L793 | D238.L7993 | I237 六列原签 6046898de59d |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | I237.L708 / AD237.L794 | D238.L7994 | I237 六列原签 7413cf6b710b |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | I237.L709 / AD237.L795 | D238.L7995 | I237 六列原签 ee8b494b8afc |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | I237.L710 / AD237.L796 | D238.L7996 | I237 六列原签 ae2f22e0e1f1 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | I237.L711 / AD237.L797 | D238.L7997 | I237 六列原签 5d9dbe4ae32b |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | I237.L712 / AD237.L798 | D238.L7998 | I237 六列原签 f25c8a8a2d0c |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | I237.L713 / AD237.L799 | D238.L7999 | I237 六列原签 41383965c62f |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | I237.L714 / AD237.L800 | D238.L8000 | I237 六列原签 3f1b0c812cb7 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | I237.L715 / AD237.L801 | D238.L8001 | I237 六列原签 fa8ee46c11bc |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | I237.L716 / AD237.L802 | D238.L8002 | I237 六列原签 2605e6d2fa14 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | I237.L717 / AD237.L803 | D238.L8003 | I237 六列原签 854b2ef861a5 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | I237.L718 / AD237.L804 | D238.L8004 | I237 六列原签 bf888dfaba2c |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | I237.L719 / AD237.L805 | D238.L8005 | I237 六列原签 595e667fbc54 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | I237.L720 / AD237.L806 | D238.L8006 | I237 六列原签 8510adc69fb6 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | I237.L721 / AD237.L807 | D238.L8007 | I237 六列原签 d6dfab145372 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | I237.L722 / AD237.L808 | D238.L8008 | I237 六列原签 f4d0abbbbfcd |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | I237.L723 / AD237.L809 | D238.L8009 | I237 六列原签 fc474e3dbabf |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | I237.L724 / AD237.L810 | D238.L8010 | I237 六列原签 60ebaec12b61 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | I237.L725 / AD237.L811 | D238.L8011 | I237 六列原签 be98d8f4d11d |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | I237.L726 / AD237.L812 | D238.L8012 | I237 六列原签 2fae14945d17 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | I237.L727 / AD237.L813 | D238.L8013 | I237 六列原签 75cfb1fe5d85 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | I237.L728 / AD237.L814 | D238.L8014 | I237 六列原签 1019afa26783 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | I237.L729 / AD237.L815 | D238.L8015 | I237 六列原签 872497e9ac81 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | I237.L730 / AD237.L816 | D238.L8016 | I237 六列原签 5807861896e8 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | I237.L731 / AD237.L817 | D238.L8017 | I237 六列原签 99668750ceff |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | I237.L732 / AD237.L818 | D238.L8018 | I237 六列原签 2de4e639ff7f |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | I237.L733 / AD237.L819 | D238.L8019 | I237 六列原签 2a677a51ac12 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | I237.L734 / AD237.L820 | D238.L8020 | I237 六列原签 7cfff5b4805a |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | I237.L735 / AD237.L821 | D238.L8021 | I237 六列原签 3e9e35d332f7 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | I237.L736 / AD237.L822 | D238.L8022 | I237 六列原签 c0d5d69b9212 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | I237.L737 / AD237.L823 | D238.L8023 | I237 六列原签 5b8b802394c2 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | I237.L738 / AD237.L824 | D238.L8024 | I237 六列原签 57183b595ddd |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | I237.L739 / AD237.L825 | D238.L8025 | I237 六列原签 2090dea42963 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | I237.L740 / AD237.L826 | D238.L8026 | I237 六列原签 8f91074a1a43 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | I237.L741 / AD237.L827 | D238.L8027 | I237 六列原签 1de33728c47b |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | I237.L742 / AD237.L828 | D238.L8028 | I237 六列原签 ff701cf88b77 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | I237.L743 / AD237.L829 | D238.L8029 | I237 六列原签 023bb6edc6d2 |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | I237.L744 / AD237.L830 | D238.L8030 | I237 六列原签 7382ca41ab84 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | I237.L745 / AD237.L831 | D238.L8031 | I237 六列原签 010bdf68da1c |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | I237.L746 / AD237.L832 | D238.L8032 | I237 六列原签 ef1dc2cc789d |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | I237.L747 / AD237.L833 | D238.L8033 | I237 六列原签 31622c0ec922 |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | I237.L748 / AD237.L834 | D238.L8034 | I237 六列原签 f392da0dba7e |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭 | I237.L749 / AD237.L835 | D238.L8035 | I237 六列原签 88aff05c9ad8 |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证 | I237.L750 / AD237.L836 | D238.L8036 | I237 六列原签 c8d97ced8a91 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 维持已闭 | I237.L751 / AD237.L837 | D238.L8037 | I237 六列原签 47a3b0aac6a0 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 维持已闭 | I237.L752 / AD237.L838 | D238.L8038 | I237 六列原签 8f36784b5195 |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证 | I237.L753 / AD237.L839 | D238.L8039 | I237 六列原签 64707935926d |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭 | 维持已闭 | I237.L754 / AD237.L840 | D238.L8040 | I237 六列原签 6003aab4e211 |
| MyOS2:234:U234-01 | 维持技术待证 | 维持技术待证 | I237.L755 / AD237.L841 | D238.L8041 | I237 六列原签 fcbaabdd0eb1 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持已闭 | 维持已闭 | I237.L756 / AD237.L842 | D238.L8042 | I237 六列原签 6b2f6f890a65 |
| MyOS2:235:U235-01 | 维持技术待证 | 维持技术待证 | I237.L757 / AD237.L843 | D238.L8043 | I237 六列原签 40a919117cbf |
| MyOS2:236:U236-01 | 维持技术待证 | 维持技术待证 | I237.L758 / AD237.L844 | D238.L8044 | I237 六列原签 01d2e6108f62 |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 维持已闭 | 本次签闭 | I237.L759 / AD237.L845 | D238.L8045 | I237 六列原签 ca1bccc16b6a |
| MyOS2:237:U237-01 | 维持技术待证 | 本批新增技术待证 | I237.L760 / AD237.L846 | D238.L8046 | I237 六列原签 a997760fb624 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 本次签闭 | 本批新增开放文档 | I237.L761 / AD237.L847 | D238.L8047 | I237 六列原签 b41a96a34ed7 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 本次签闭 | 本批新增开放文档 | I237.L762 / AD237.L848 | D238.L8048 | I237 六列原签 232cdb60cea6 |
| MyOS2:238:U238-01 | 本批新增技术待证 | 作者具名首登 | FIRST238.L10 | D238.L8252-8272 | C308.L324、87 门 294 判据、两图三案 |

D00-238 单独签 EMPTY，上海 2026-12-26T21:35:43.809583+08:00。旧开放文档两项已闭，本批新增开放文档为零。冻结 129/2/88/219，独审后 131/0/88/219。

## 本人实读与签前用量

| 实读项及原件 | 固定版本 | 原物理范围 | 全文 / 原窗 SHA | 本席原生返回 |
| --- | --- | --- | --- | --- |
| GUIDE01 · agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 5c0d1e365d34 | L1-610 | 199d80aca4e3 / 199d80aca4e3 | 39/44/49 |
| GUIDE02 · agent-workspace/README.md | 5c0d1e365d34 | L1-52 | 3eacc59b473a / 3eacc59b473a | 49/54 |
| GUIDE03 · agent-workspace/conventions.md | 5c0d1e365d34 | L1-63 | 78cf52c177ed / 78cf52c177ed | 54 |
| GUIDE04 · agent-workspace/tasks/00-gpt-task-protocol-v2.md | 5c0d1e365d34 | L1-117 | 3a38f239f4a8 / 3a38f239f4a8 | 54 |
| GUIDE05 · agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 5c0d1e365d34 | L1-108 | 87611ad53e68 / 87611ad53e68 | 54 |
| GUIDE06 · agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 5c0d1e365d34 | L1-41 | 9fbdaf9a174b / 9fbdaf9a174b | 54/59 |
| GUIDE07 · agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 5c0d1e365d34 | L1-45 | 3c4665950f27 / 3c4665950f27 | 59 |
| GUIDE08 · agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 5c0d1e365d34 | L1-79 | a60f26834a71 / a60f26834a71 | 59 |
| GUIDE09 · agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 5c0d1e365d34 | L1-68 | 4170527390d2 / 4170527390d2 | 59 |
| GUIDE10 · agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 5c0d1e365d34 | L1-58 | e2f8e1ad062d / e2f8e1ad062d | 59 |
| GUIDE11 · agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 5c0d1e365d34 | L1-65 | 256e51a561a5 / 256e51a561a5 | 59 |
| GUIDE12 · agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 5c0d1e365d34 | L1-68 | 94610f2cbccc / 94610f2cbccc | 59/64 |
| GUIDE13 · agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 5c0d1e365d34 | L1-140 | b48ecd092860 / b48ecd092860 | 64 |
| GUIDE14 · agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5c0d1e365d34 | L1-59 | 078c013e797e / 078c013e797e | 64 |
| GUIDE15 · agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 5c0d1e365d34 | L1-67 | 15df133f06ce / 15df133f06ce | 64/69 |
| GUIDE16 · agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 5c0d1e365d34 | L1-122 | 5663f6a293fe / 5663f6a293fe | 69 |
| GUIDE17 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | L1-17 | 747381e11a89 / 747381e11a89 | 69 |
| GUIDE18 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | L1-35 | d93ef66c34dc / d93ef66c34dc | 69/74 |
| GUIDE19 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | L1-33 | 2895ff5b585b / 2895ff5b585b | 74 |
| GUIDE20 · current/behavior-guidance-entry.md | b234c6c91a2e | L1-49 | b6f90a7ded46 / b6f90a7ded46 | 74 |
| GUIDE21 · agent-guidance/model-registry.md | b234c6c91a2e | L1-94 | d028276fd654 / d028276fd654 | 74/79 |
| GUIDE22 · README.md | 273f02080353 | L1-44 | 6470d9888f7e / 6470d9888f7e | 79 |
| GUIDE23 · commands/receive-mnemosyne-handoff.md | 273f02080353 | L1-86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 79 |
| GUIDE24 · current/human-approved-spec.md | 273f02080353 | L186-205 | 6565dda20b88 / 2bdde7d5727a | 79 |
| GUIDE25 · notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | L445-595 | 44623fc0b5cd / cac638b16b60 | 79/84 |
| GUIDE26 · 07-review-kit.tar.gz!README.md | 590e4eb16508 | L1-19 | 2022395d8ee4 / 2022395d8ee4 | 84 |
| GUIDE27 · 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | L1-94 | 8a04c2610fe0 / 8a04c2610fe0 | 84 |
| GUIDE28 · 07-review-kit.tar.gz!FULL-RULES.md | 590e4eb16508 | L1-572 | c875594cc212 / c875594cc212 | 84/89/94/99 |

本席从阅读进度开始完成 13 次完整返回、28 项。末段 99，独立确认 104，读账 09816a83bbcc。作者末确认 99，其读账 dce8ebfdbb61，随后作者的首次 G00 返回 233。

| 本席原件 | 物理范围 | 原生序号 | UTC | 含尾原窗 SHA | 返回事件 SHA |
| --- | --- | --- | --- | --- | --- |
| C308 | L1-195 | 118 | 2026-12-26T13:17:46.950Z | 6048a13d21e9 | 7001ffa79936 |
| C308 | L196-422 | 123 | 2026-12-26T13:17:51.443Z | d2f1502a8f6e | 6fcbdea63393 |
| AD237 | L1-390 | 128 | 2026-12-26T13:17:55.899Z | 1aa64446ca69 | 62a15ac9a3b8 |
| AD237 | L391-650 | 133 | 2026-12-26T13:18:00.014Z | 50327b3520c8 | 5e827ba5af5a |
| AD237 | L651-898 | 138 | 2026-12-26T13:18:04.055Z | c47b42e06796 | fa8dfd375765 |
| K237 | L1-192 | 143 | 2026-12-26T13:18:09.475Z | 15eb526c5db1 | c931a0ef89be |

308 合同原签 设计签署　MYOS2-LEAD-002-CODEX-DESIGN-238　01a2b24f-90e1-7320-acbe-22f7ef183464　gpt-6.2-astra / max　UNATTESTED　2026-12-26T20:41:16.740406+08:00（上海）。

作者签前实取 P13 原生序号 477，UTC 2026-12-26T13:10:10.874Z，原事件 692b925d87dc。作者独立 G04 的实际原生返回 582。

本席签前 P13 原生序号 547，UTC 2026-12-26T13:35:43.589Z，原事件 fb6fa6294d8a。按输入、缓存输入、缓存写入、输出、推理输出、总量，累计 8332315/7937563/0/44643/5423/8376958，最近 155519/154085/0/7921/626/163440。所见单次最高输入 246394，所报上下文窗口 258400。

独立审查签署　MYOS2-LEAD-002-CODEX-REVIEW-238　01a2b27e-dba2-7bc1-ba26-352e2b1654d6　gpt-6.2-astra / max　UNATTESTED　2026-12-26T21:35:44.247750+08:00（上海）。
