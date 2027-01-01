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
- agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/evidence.md
open_questions:
- R234-01 待补 D234.L423 的五组逐格前审指针，再由后继独审逐一比对旧键、实格、具名原审行和发表外层行。
- U234-01 待 Owner 另授指定构建及同一设备、同次采集范围，取得能力起点、角色、原始 DWORD、直接消费者入参结果与用途原证。
- 83 项继承技术门按初发授权、证据和重开条件继续待证。
followup_id: CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b072-6d4b-7f93-9377-9a12ebbeba23
    canonical: MYOS2-LEAD-002-CODEX-EXEC-94
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-234
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b094-d979-7333-9fb8-604f58c27f33
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-235
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-94
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-234
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-235
published_by: MYOS2-A-X17
reviewed_exec_short12: 18df5fdb3297
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 10/10/0
independent_recheck_P6: 10/10/0
independent_report_sha256_short12: 77d35209fa8d
designed_contract_sha256_short12: 2ce5e441d3dc
D00:
- R234-01
closed_items:
- R233-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第234批独立技术裁定与主线采纳

第 234 批 PCIe 扩展能力头有界源码模型通过。两张图各核 140 格，P6 各席均为 10/10/0。R233-01 的 34 处关联已补齐，D00-233 另签闭。D234 对五个旧图格的前审行均后移一行，R234-01 文档退回。审后 127/1/84/212。

本席具名独审原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-94 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8084036742)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-234 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-235 提交[后继合同](../305-kernel-pcie-link-speed-width-contract.md)。

以下为独审原件，SHA-256 短12 为 `77d35209fa8d`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234
batch: 234
record_type: independent_review_original
evidence_class: 固定源码、实发六件及具名历史原件的独立复算
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-234
reviewer_task_id: 01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T12:19:26.415+08:00'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec: 18df5fdb3297
exec_parent: 1887885a9b4a
released_lead: 32f69d0dab5a
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
closed_items:
- R233-01
D00:
- R234-01
D00_232: CLOSED_BY_REVIEW_233
D00_233: CLOSED_BY_REVIEW_234
D00_234: OPEN
author_P6: 10/10/0
recheck_P6: 10/10/0
P1: PASS
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- R234-01 待补 D234.L423 的五组逐格前审指针，再由后继独审逐一比对旧键、实格、具名原审行和发表外层行。
- U234-01 待 Owner 另授指定构建及同一设备、同次采集范围，取得能力起点、角色、原始 DWORD、直接消费者入参结果与用途原证。
- 83 项继承技术门按初发授权、证据和重开条件继续待证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-ata-queue-depth-tags233-reviewed-pcie-extended-capability-headers234.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/evidence.md
source_versions: 固定提交、具名首笔及原 Blob 按后文各表复开。
source_ranges: 物理行含两端与行尾。整件与物理窗为 SHA-256 短12，类型值为保序紧凑 UTF-8 JSON 短12。
author_frozen:
- 126
- 1
- 84
- 211
after_review:
- 127
- 1
- 84
- 212
first_return:
- CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01
---

# 第 234 批 PCIe 扩展能力头独立裁定

第 234 批 PCIe 扩展能力头有界源码模型通过。两张图各核 140 格，P6 各席均为 10/10/0。R233-01 的 34 处关联已补齐，D00-233 另签闭。D234 对五个旧图格的前审行均后移一行，R234-01 文档退回。审后 127/1/84/212。

技术裁定 PASS_BOUNDED_SOURCE_MODEL。正式裁定 RETURN_DOCUMENTATION。台账四数依次为已闭文档、开放文档、技术待证和限定 ID 总数。

## R234-01　五个旧图格的前审行错位

D234.L423 的 /retained_closed/R231_01/remap 含五个 cell 和五组 review。该整行 2026/1/0/0 · 142d3a45fca2。本席在 2026-12-26T12:12:35.502+08:00（上海）首登，原证短12 23e6d2b65c72。合同 C304.L522 指定逐格审阅切片及原签。

这五个 cell 的键、值、方向、次数均可重开。前四组 review 指向下一格，最后一组指向仅含 LF 的空行。每个错引的内外两行自身字节相等，按格的身份比对才会发现错位。

| remap 下标及实格原窗 | 格键及保序值 SHA | 实发 review 内 / 外行 | 原指向的行 SHA | 应对应的内 / 外行 | 应对应的行 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- | --- |
| 0 · A226.L152 | /projections/P09/E10 · cc67e3904f1d | I233.L443 / AD233.L530 | 5daec9a2f9ec | I233.L442 / AD233.L529 | 44/1/0/0 · f009611251b4 |
| 1 · A227.L61 | /cells/V01/E01 · c093c456561c | I233.L444 / AD233.L531 | 4f3aa6857098 | I233.L443 / AD233.L530 | 43/1/0/0 · 5daec9a2f9ec |
| 2 · A227.L62 | /cells/V01/E02 · 214283e91e18 | I233.L445 / AD233.L532 | 12d46abf7511 | I233.L444 / AD233.L531 | 43/1/0/0 · 4f3aa6857098 |
| 3 · A227.L63 | /cells/V01/E03 · b3e3cc405172 | I233.L446 / AD233.L533 | 73942925de7e | I233.L445 / AD233.L532 | 43/1/0/0 · 12d46abf7511 |
| 4 · A228.L152 | /cells/V08/E10 · 233000f7aa34 | I233.L447 / AD233.L534 | 01ba4719c80b | I233.L446 / AD233.L533 | 44/1/0/0 · 73942925de7e |

实发五行 I233.L443-447、AD233.L530-534 均为 174/5/0/0 · d2e379dbe579。五个原格的正确行 I233.L442-446、AD233.L529-533 均为 217/5/0/0 · 8a23350c9bb5。I233.L447 与 AD233.L534 对应 1/1/0/0 · 01ba4719c80b。I233 的末签在 L896，发表外层 AD233.L983。R231-01 维持 I232.L704 的已闭判词。

R234-01 首次正式退回。后继在新交付中保留上述五组实发 review、逐格真实源键、正确内外行、字节及保序值，记录自身消费位置。后继独审以五个独立格分别选定正确原行，核对实际署名及两层发布关系后，可对 R234-01 具名签闭。D00-234 单独待签。

## R233-01 与 D00-233 的两项签词

D233.L26 的版本表缺 FIRST226、FIRST227，L27 的物理范围表缺 28 窗。L332、333 的 original_related_groups 逐项重开 D231.L328、329 的 related_original_fields。旧组保序值为 36001f8e1d1d、898a97ef349b。D233.L343 冻结 1484，L344–345 另留原聚合。D234.L431–435 分开登记原版、逐关联、各门统计、复算与旧值。

| 首笔 | 原始文件 | 原整件与 Blob | 字节/LF/CR/TAB · SHA | 首发根 | 旧版本登记 | 关联 / 独立窗 |
| --- | --- | --- | --- | --- | --- | --- |
| FIRST226 | U226-first-record.json | f87e69af1a46 / 0b2f0e2d837e | 55719/2191/0/0 · f87e69af1a46 | D226.L43 | D232.L103 | 17 / 14 |
| FIRST227 | U227-first-record.json | 8a17a3dbced3 / 34bbd2345f90 | 85384/3834/0/0 · 8a17a3dbced3 | D227.L41 | D232.L105 | 17 / 14 |

下表每行按 D231 原组指针、首笔原键、原物理窗按含尾字节和保序值反查。两份首笔各含权限/证据/重开 3 处、显式布尔 3 处、直接门字段 5 处、首登字段 6 处。表中关联键相对于各自 related_original_fields。

| 源门及 I233 行 | 原组下关联键 | 首笔原键及窗 | 类型 · 值 SHA | B/LF/CR/TAB · 窗 SHA | AD233 行 |
| --- | --- | --- | --- | --- | --- |
| MyOS2:226:U226-01 / I233.L91 | /original_roles/授权/0 | /authorization_needed · FIRST226.L16 | str · fa44c2f605f9 | 111/1/0/0 · 3a3b6ddd6e45 | AD233.L178 |
| MyOS2:226:U226-01 / I233.L92 | /original_roles/所需证据/0 | /evidence_needed · FIRST226.L17-21 | list · 3d464ef8c28b | 679/5/0/0 · 40d5248d5e05 | AD233.L179 |
| MyOS2:226:U226-01 / I233.L93 | /original_roles/重开条件/0 | /reopen_when · FIRST226.L22 | str · 9002e71363af | 193/1/0/0 · c6583c0bceae | AD233.L180 |
| MyOS2:226:U226-01 / I233.L94 | /explicit_boolean_zero_empty/0 | /author_closed · FIRST226.L12 | bool · fcbcf165908d | 26/1/0/0 · 5d9fa6ffbbd3 | AD233.L181 |
| MyOS2:226:U226-01 / I233.L95 | /explicit_boolean_zero_empty/1 | /blocks_bounded_source_model · FIRST226.L13 | bool · fcbcf165908d | 40/1/0/0 · 1c376017ad71 | AD233.L182 |
| MyOS2:226:U226-01 / I233.L96 | /explicit_boolean_zero_empty/2 | /blocks_real_execution_inference · FIRST226.L14 | bool · b5bea41b6c62 | 43/1/0/0 · d15a3b254144 | AD233.L183 |
| MyOS2:226:U226-01 / I233.L97 | /direct_gate_fields/scope | /scope · FIRST226.L15 | str · 2d8a49e5ff3d | 300/1/0/0 · f8c9662c1000 | AD233.L184 |
| MyOS2:226:U226-01 / I233.L98 | /direct_gate_fields/authorization_needed | /authorization_needed · FIRST226.L16 | str · fa44c2f605f9 | 111/1/0/0 · 3a3b6ddd6e45 | AD233.L185 |
| MyOS2:226:U226-01 / I233.L99 | /direct_gate_fields/evidence_needed | /evidence_needed · FIRST226.L17-21 | list · 3d464ef8c28b | 679/5/0/0 · 40d5248d5e05 | AD233.L186 |
| MyOS2:226:U226-01 / I233.L100 | /direct_gate_fields/reopen_when | /reopen_when · FIRST226.L22 | str · 9002e71363af | 193/1/0/0 · c6583c0bceae | AD233.L187 |
| MyOS2:226:U226-01 / I233.L101 | /direct_gate_fields/status | /status · FIRST226.L4 | str · 0246baef5688 | 30/1/0/0 · e5bb4cd04ff6 | AD233.L188 |
| MyOS2:226:U226-01 / I233.L102 | /first_recorded_fields/first_recorded_by | /first_recorded_by · FIRST226.L5 | str · df54acf21769 | 55/1/0/0 · 025dd34e5446 | AD233.L189 |
| MyOS2:226:U226-01 / I233.L103 | /first_recorded_fields/first_recorded_task_id | /first_recorded_task_id · FIRST226.L6 | str · ac76c2b39628 | 68/1/0/0 · 2c17d76ab126 | AD233.L190 |
| MyOS2:226:U226-01 / I233.L104 | /first_recorded_fields/first_recorded_at | /first_recorded_at · FIRST226.L7 | str · f3683d3f8441 | 56/1/0/0 · 49ec97a9915f | AD233.L191 |
| MyOS2:226:U226-01 / I233.L105 | /first_recorded_fields/first_recorded_client | /first_recorded_client · FIRST226.L8 | str · b6e3e7135ae9 | 42/1/0/0 · 4b6cf63e9176 | AD233.L192 |
| MyOS2:226:U226-01 / I233.L106 | /first_recorded_fields/first_recorded_effort | /first_recorded_effort · FIRST226.L9 | str · 9f8bce6a0f46 | 34/1/0/0 · ac56ced912a7 | AD233.L193 |
| MyOS2:226:U226-01 / I233.L107 | /first_recorded_fields/first_recorded_backend | /first_recorded_backend · FIRST226.L10 | str · b34aae2a3a1a | 42/1/0/0 · 40a4ecf79af7 | AD233.L194 |
| MyOS2:227:U227-01 / I233.L108 | /original_roles/授权/0 | /authorization_needed · FIRST227.L16 | str · 4c550bf7af15 | 97/1/0/0 · 9a880a2e4d3f | AD233.L195 |
| MyOS2:227:U227-01 / I233.L109 | /original_roles/所需证据/0 | /evidence_needed · FIRST227.L17-21 | list · f6c0d9393b31 | 561/5/0/0 · 332caac488d6 | AD233.L196 |
| MyOS2:227:U227-01 / I233.L110 | /original_roles/重开条件/0 | /reopen_when · FIRST227.L22 | str · 20b0b0da176c | 171/1/0/0 · cd1d0dd76725 | AD233.L197 |
| MyOS2:227:U227-01 / I233.L111 | /explicit_boolean_zero_empty/0 | /author_closed · FIRST227.L12 | bool · fcbcf165908d | 26/1/0/0 · 5d9fa6ffbbd3 | AD233.L198 |
| MyOS2:227:U227-01 / I233.L112 | /explicit_boolean_zero_empty/1 | /blocks_bounded_source_model · FIRST227.L13 | bool · fcbcf165908d | 40/1/0/0 · 1c376017ad71 | AD233.L199 |
| MyOS2:227:U227-01 / I233.L113 | /explicit_boolean_zero_empty/2 | /blocks_real_execution_inference · FIRST227.L14 | bool · b5bea41b6c62 | 43/1/0/0 · d15a3b254144 | AD233.L200 |
| MyOS2:227:U227-01 / I233.L114 | /direct_gate_fields/scope | /scope · FIRST227.L15 | str · bd677820cb05 | 144/1/0/0 · fdf4ebf110f6 | AD233.L201 |
| MyOS2:227:U227-01 / I233.L115 | /direct_gate_fields/authorization_needed | /authorization_needed · FIRST227.L16 | str · 4c550bf7af15 | 97/1/0/0 · 9a880a2e4d3f | AD233.L202 |
| MyOS2:227:U227-01 / I233.L116 | /direct_gate_fields/evidence_needed | /evidence_needed · FIRST227.L17-21 | list · f6c0d9393b31 | 561/5/0/0 · 332caac488d6 | AD233.L203 |
| MyOS2:227:U227-01 / I233.L117 | /direct_gate_fields/reopen_when | /reopen_when · FIRST227.L22 | str · 20b0b0da176c | 171/1/0/0 · cd1d0dd76725 | AD233.L204 |
| MyOS2:227:U227-01 / I233.L118 | /direct_gate_fields/status | /status · FIRST227.L4 | str · 0246baef5688 | 30/1/0/0 · e5bb4cd04ff6 | AD233.L205 |
| MyOS2:227:U227-01 / I233.L119 | /first_recorded_fields/first_recorded_by | /first_recorded_by · FIRST227.L5 | str · 1b962d41a85c | 55/1/0/0 · 32b960a4be00 | AD233.L206 |
| MyOS2:227:U227-01 / I233.L120 | /first_recorded_fields/first_recorded_task_id | /first_recorded_task_id · FIRST227.L6 | str · 2d7d6572f609 | 68/1/0/0 · 485723a36bd5 | AD233.L207 |
| MyOS2:227:U227-01 / I233.L121 | /first_recorded_fields/first_recorded_at | /first_recorded_at · FIRST227.L7 | str · 682cc8b829b3 | 56/1/0/0 · 1e63afc83296 | AD233.L208 |
| MyOS2:227:U227-01 / I233.L122 | /first_recorded_fields/first_recorded_client | /first_recorded_client · FIRST227.L8 | str · b6e3e7135ae9 | 42/1/0/0 · 4b6cf63e9176 | AD233.L209 |
| MyOS2:227:U227-01 / I233.L123 | /first_recorded_fields/first_recorded_effort | /first_recorded_effort · FIRST227.L9 | str · 9f8bce6a0f46 | 34/1/0/0 · ac56ced912a7 | AD233.L210 |
| MyOS2:227:U227-01 / I233.L124 | /first_recorded_fields/first_recorded_backend | /first_recorded_backend · FIRST227.L10 | str · b34aae2a3a1a | 42/1/0/0 · 40a4ecf79af7 | AD233.L211 |

| 原关联类别 | 从原关联实际枚举的数量 |
| --- | --- |
| original_roles | 312 |
| explicit_boolean_zero_empty | 730 |
| direct_gate_fields | 215 |
| D229_original_index | 79 |
| original_parent | 2 |
| sibling_witnesses | 106 |
| first_recorded_fields | 53 |
| projected_root_type_check | 20 |
| author_old_projection | 1 |

1518 项均能指回 D234 自身的版本登记和物理窗。1484 + 34 = 1518。T、E、M 各自的 /consumption_index/deferred 重新解出的 repair_versions、repair_associations、repair_counts、repair_status 和 signature 分别指向已签 D234 的原键。D234.L496 末签与三件所取签名一致。I233.L839 是第 233 批独审对 R233-01 的首登行，L896 是该席末签。

R233-01 单独签闭。两份首笔、34 个保序类型关联、28 个含尾原窗、旧冻结和三个后签件均已核同。U226-01、U227-01 维持各自技术待证。

D00-233 单独签闭。I233.L28–33、L841 原签与 AD233.L928 同核，前次名下仅 R233-01。本审已完成该项独立签闭。D234.L446–454 保存作者待独审状态。

## PCIe 四个普通字角色与十案

固定 time 的 mykernel/include/uapi/asm-generic/pci_regs.h 提供十个宏。YT.L19 与 UX.L27 将 u32 还原为 __u32、unsigned int，按本批 x86_64 的 32 位输入求值。C 在能力起点，V 和 D1 分属两类头的 +4 字，D2 为 +8 字。REG.L718、738 给出类型常量 0x0b 和 0x23，L856、1092、1096 给相对位置。

正向从每个宏定义读出右移量与掩码。逆向从结果位逐位回到输入位，合成各角色的已知位与自由位，再检查题给字能否给出该组结果。C 的源位 21、20 自由，每组有四个原字。V 与 D1 各覆盖 32 位，均唯一。D2 的高十六位自由，每个输出有 65536 种原字。各有名角色独立取值。

| 案 | 给定原字 | C 能力 ID/版本/NEXT | V 能力 ID/修订/长度 | D1 厂商 ID/修订/长度 | D2 指定 ID | 各角色原字个数 | 全案候选/非零/零/次数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | C=0x0 | 0x0 / 0x0 / 0x0 | 未给 | 未给 | 未给 | C=4 | 14/4/10/4 |
| V02 | C=0x3f0023 | 0x23 / 0xf / 0x0 | 未给 | 未给 | 未给 | C=4 | 14/4/10/4 |
| V03 | C=0x1052000b、V=0x1052ab34 | 0xb / 0x2 / 0x104 | 0xab34 / 0x2 / 0x105 | 未给 | 未给 | C=4、V=1 | 14/8/6/8 |
| V04 | C=0xfff10023、D1=0xfff1000b、D2=0x89abbeef | 0x23 / 0x1 / 0xffc | 未给 | 0xb / 0x1 / 0xfff | 0xbeef | C=4、D1=1、D2=65536 | 14/10/4/10 |
| V05 | V=0xffffffff | 未给 | 0xffff / 0xf / 0xfff | 未给 | 未给 | V=1 | 14/4/10/4 |
| V06 | D1=0xffff、D2=0x12340000 | 未给 | 未给 | 0xffff / 0x0 / 0x0 | 0x0 | D1=1、D2=65536 | 14/6/8/6 |
| V07 | C=0xfffaffff、V=0xfffaffff、D1=0xfffaffff、D2=0xfffaffff | 0xffff / 0xa / 0xffc | 0xffff / 0xa / 0xfff | 0xffff / 0xa / 0xfff | 0xffff | C=4、V=1、D1=1、D2=65536 | 14/14/0/14 |
| V08 | D2=0xffff55aa | 未给 | 未给 | 未给 | 0x55aa | D2=65536 | 14/2/12/2 |
| V09 | C=0x80400004 | 0x4 / 0x0 / 0x804 | 未给 | 未给 | 未给 | C=4 | 14/4/10/4 |
| V10 | C=0x80630023、D1=0x191234、D2=0x4321 | 0x23 / 0x3 / 0x804 | 未给 | 0x1234 / 0x9 / 0x1 | 0x4321 | C=4、D1=1、D2=65536 | 14/10/4/10 |

V01 的三次宏结果均为有类型零，均经过一次。V02 的原高十二位是 3，NEXT 为 0。V03 的 NEXT 为 0x104，V 长度为 0x105。V04 的 D1 厂商 ID 为 0xb，D2 指定能力 ID 为 0xbeef。V07 四份同值输入逐角色独立核算。V09、V10 的顶部 0x804 与 0x806 各得到 NEXT 0x804。

## 两张实图与固定抽样

| 边与实际端点方向 | REG 实际行 | 右移量、掩码（输入边表示整字） | A/B 全量 | A/B 三样 |
| --- | --- | --- | --- | --- |
| E01 C_input → C_word | 703 | 0 / 0xffffffff | 10/7/3/7 | 3/3/0/3 |
| E02 C_word → C_ID | 704 | 0 / 0xffff | 10/7/3/7 | 3/3/0/3 |
| E03 C_word → C_version | 705 | 16 / 0xf | 10/7/3/7 | 3/3/0/3 |
| E04 C_word → C_next | 706 | 20 / 0xffc | 10/7/3/7 | 3/3/0/3 |
| E05 V_input → V_word | 856 | 0 / 0xffffffff | 10/3/7/3 | 3/1/2/1 |
| E06 V_word → V_id | 857 | 0 / 0xffff | 10/3/7/3 | 3/1/2/1 |
| E07 V_word → V_revision | 858 | 16 / 0xf | 10/3/7/3 | 3/1/2/1 |
| E08 V_word → V_length | 859 | 20 / 0xfff | 10/3/7/3 | 3/1/2/1 |
| E09 D1_input → D1_word | 1092 | 0 / 0xffffffff | 10/4/6/4 | 3/2/1/2 |
| E10 D1_word → D1_vid | 1093 | 0 / 0xffff | 10/4/6/4 | 3/2/1/2 |
| E11 D1_word → D1_revision | 1094 | 16 / 0xf | 10/4/6/4 | 3/2/1/2 |
| E12 D1_word → D1_length | 1095 | 20 / 0xfff | 10/4/6/4 | 3/2/1/2 |
| E13 D2_input → D2_word | 1096 | 0 / 0xffffffff | 10/5/5/5 | 3/2/1/2 |
| E14 D2_word → D2_id | 1097 | 0 / 0xffff | 10/5/5/5 | 3/2/1/2 |

A 从 YAML /cells/案/边 取 140 格。B 从 14 个实际有向箭头读 id，再对 140 个 case_Vii 左侧属性恢复两层 JSON。逐字段比对输入角色、偏移、候选原行、有无实际原行、unsigned int 来源与结果、位段、原像、缺席原因、经过次数、终点与写集合。各图 140/66/74/66，V02、V04、V07 各图合计 42/28/14/28。19 次绑定，47 次宏及实参求值，分 C 21、V 9、D1 12、D2 5 次。硬件读写、写回、跨角色跳转各 0。

| 案 / 边 | A 格行及实际键 | B 箭头行/格行及实际属性 | A 行 / 值 SHA | B 行 / 值 SHA | 次数及终点 |
| --- | --- | --- | --- | --- | --- |
| V02 / E01 | L68 /cells/V02/E01 | L37/L39 E01/case_V02 | d4833974fba5 / ff3a6c1a49dc | b2fda061f54f / ff3a6c1a49dc | 1 · C_word 0x3f0023 |
| V02 / E02 | L69 /cells/V02/E02 | L48/L50 E02/case_V02 | 2a2de41e95d9 / 92cf7c4df18f | 88dc98f21405 / 1ced71517999 | 1 · C_ID 0x23 |
| V02 / E03 | L70 /cells/V02/E03 | L59/L61 E03/case_V02 | e6d0497e9a0c / 58201e2264e5 | 80b551811959 / 6be0bc7db860 | 1 · C_version 0xf |
| V02 / E04 | L71 /cells/V02/E04 | L70/L72 E04/case_V02 | 047322615bfb / c4da6f200102 | 105b51db1384 / a4c1c6e67e68 | 1 · C_next 0x0 |
| V02 / E05 | L72 /cells/V02/E05 | L81/L83 E05/case_V02 | 597f7187055e / 87fbd35e5f70 | ebc2398df4bb / 87fbd35e5f70 | 0 · V_word ROLE_NOT_SUPPLIED |
| V02 / E06 | L73 /cells/V02/E06 | L92/L94 E06/case_V02 | 1d534ca69432 / d94019be8c8c | 6c90635a62cb / 1e7156493d7f | 0 · V_id ROLE_NOT_SUPPLIED |
| V02 / E07 | L74 /cells/V02/E07 | L103/L105 E07/case_V02 | f9ee35423a3c / a4ef0b1e65ff | d81f4300e859 / cad34af683c4 | 0 · V_revision ROLE_NOT_SUPPLIED |
| V02 / E08 | L75 /cells/V02/E08 | L114/L116 E08/case_V02 | 5595ce84e5a0 / 2bc24ade2db0 | b5bb86774fd9 / e1c5f7010108 | 0 · V_length ROLE_NOT_SUPPLIED |
| V02 / E09 | L76 /cells/V02/E09 | L125/L127 E09/case_V02 | 8ea6e64912db / 7583781226e7 | 10c4459050d6 / 7583781226e7 | 0 · D1_word ROLE_NOT_SUPPLIED |
| V02 / E10 | L77 /cells/V02/E10 | L136/L138 E10/case_V02 | 9eda6ac2b134 / 9a9119696409 | dd93f9e4e264 / 29e35ee06173 | 0 · D1_vid ROLE_NOT_SUPPLIED |
| V02 / E11 | L78 /cells/V02/E11 | L147/L149 E11/case_V02 | acb2723b8046 / 5c76a6ae16c7 | 0d0f32cce2d9 / e2a37667bfd2 | 0 · D1_revision ROLE_NOT_SUPPLIED |
| V02 / E12 | L79 /cells/V02/E12 | L158/L160 E12/case_V02 | ca1efafe62a6 / fb2648b86a9f | ce13b8f95f88 / f13b9e09a211 | 0 · D1_length ROLE_NOT_SUPPLIED |
| V02 / E13 | L80 /cells/V02/E13 | L169/L171 E13/case_V02 | ab9406445145 / ce71adae2cb3 | 329a271fd9f8 / ce71adae2cb3 | 0 · D2_word ROLE_NOT_SUPPLIED |
| V02 / E14 | L81 /cells/V02/E14 | L180/L182 E14/case_V02 | c5abe8b4b004 / 441e10ebac39 | 18f8a8eea432 / 0d8877b97d4a | 0 · D2_id ROLE_NOT_SUPPLIED |
| V04 / E01 | L98 /cells/V04/E01 | L37/L41 E01/case_V04 | 6d17bf0d7a63 / 847395db0481 | af2827860a5f / 847395db0481 | 1 · C_word 0xfff10023 |
| V04 / E02 | L99 /cells/V04/E02 | L48/L52 E02/case_V04 | 5ae634bbe82c / c15e5016f8b4 | 692b36fd8cf7 / 3385fc9f35d6 | 1 · C_ID 0x23 |
| V04 / E03 | L100 /cells/V04/E03 | L59/L63 E03/case_V04 | 4adff542dcef / d3d4c311e34c | 9a03fcec2218 / d38b8a759742 | 1 · C_version 0x1 |
| V04 / E04 | L101 /cells/V04/E04 | L70/L74 E04/case_V04 | d6202d5b8399 / 7e185c564daf | 67cb74048b9a / dd988fa6333c | 1 · C_next 0xffc |
| V04 / E05 | L102 /cells/V04/E05 | L81/L85 E05/case_V04 | f8050d2eca58 / 7ebcb5b30046 | 50e7d24650a1 / 7ebcb5b30046 | 0 · V_word ROLE_NOT_SUPPLIED |
| V04 / E06 | L103 /cells/V04/E06 | L92/L96 E06/case_V04 | 9ca6bb854884 / 68d836532947 | cd95be52acd1 / edb24286091c | 0 · V_id ROLE_NOT_SUPPLIED |
| V04 / E07 | L104 /cells/V04/E07 | L103/L107 E07/case_V04 | 2f42eb9b280d / c41b2dc2170b | 03167807ab96 / bba311c9dd6f | 0 · V_revision ROLE_NOT_SUPPLIED |
| V04 / E08 | L105 /cells/V04/E08 | L114/L118 E08/case_V04 | 87a211c3f87e / 0131f79d825c | f40395b1f4ca / 939973f156f6 | 0 · V_length ROLE_NOT_SUPPLIED |
| V04 / E09 | L106 /cells/V04/E09 | L125/L129 E09/case_V04 | 8bc034ac3abe / 3d0a6768aafd | 6b3754b13d68 / 3d0a6768aafd | 1 · D1_word 0xfff1000b |
| V04 / E10 | L107 /cells/V04/E10 | L136/L140 E10/case_V04 | aca7855672a1 / 6c2577584e4d | aa284a1c520e / b86cb21d3d8b | 1 · D1_vid 0xb |
| V04 / E11 | L108 /cells/V04/E11 | L147/L151 E11/case_V04 | 68fa2f6e7f05 / 1bcf8b9c7b53 | dc3813cfbadc / 3443e766a9f9 | 1 · D1_revision 0x1 |
| V04 / E12 | L109 /cells/V04/E12 | L158/L162 E12/case_V04 | 96cf7c3f0593 / e6be9b625ccc | eaf605db8859 / dbbef60bf5e2 | 1 · D1_length 0xfff |
| V04 / E13 | L110 /cells/V04/E13 | L169/L173 E13/case_V04 | 95ad3d9270a1 / dbf4385c6aaf | f3c00a530bb5 / dbf4385c6aaf | 1 · D2_word 0x89abbeef |
| V04 / E14 | L111 /cells/V04/E14 | L180/L184 E14/case_V04 | d8091c955d7c / 85ac14fe58e0 | 0232dcbc15b5 / 14ef1e911a79 | 1 · D2_id 0xbeef |
| V07 / E01 | L143 /cells/V07/E01 | L37/L44 E01/case_V07 | 862ae0fe0de8 / ceb0133c72d7 | e7ed33823452 / ceb0133c72d7 | 1 · C_word 0xfffaffff |
| V07 / E02 | L144 /cells/V07/E02 | L48/L55 E02/case_V07 | 113432670886 / ee4a2c679187 | bae12636c38d / 8cd72240ffe7 | 1 · C_ID 0xffff |
| V07 / E03 | L145 /cells/V07/E03 | L59/L66 E03/case_V07 | 7f8841530cf6 / 953688cfe9de | 2848d4bc0844 / ffb9b80be784 | 1 · C_version 0xa |
| V07 / E04 | L146 /cells/V07/E04 | L70/L77 E04/case_V07 | e0208699607d / 1cc2840e6a42 | f2c6e32549b1 / 25577f6caa16 | 1 · C_next 0xffc |
| V07 / E05 | L147 /cells/V07/E05 | L81/L88 E05/case_V07 | 32fdf13ca6fd / 15db43dc0be8 | 2996d7454819 / 15db43dc0be8 | 1 · V_word 0xfffaffff |
| V07 / E06 | L148 /cells/V07/E06 | L92/L99 E06/case_V07 | bf11e91d6dc9 / 049e55ead46e | 7f4714de8031 / 62862f7bbb5b | 1 · V_id 0xffff |
| V07 / E07 | L149 /cells/V07/E07 | L103/L110 E07/case_V07 | 356ba18e519b / 0bef4ea69658 | bed042c1b53e / bb3239b9f62e | 1 · V_revision 0xa |
| V07 / E08 | L150 /cells/V07/E08 | L114/L121 E08/case_V07 | 544d88eaa258 / a03f101333e5 | b411d0874fa4 / 0a14acfefbb5 | 1 · V_length 0xfff |
| V07 / E09 | L151 /cells/V07/E09 | L125/L132 E09/case_V07 | 2ff7eac715a0 / 5d2f15ce4266 | ec5f987e809a / 5d2f15ce4266 | 1 · D1_word 0xfffaffff |
| V07 / E10 | L152 /cells/V07/E10 | L136/L143 E10/case_V07 | 61046b64ecef / 188d386c9bc1 | ee1849e45275 / 7eea174fffed | 1 · D1_vid 0xffff |
| V07 / E11 | L153 /cells/V07/E11 | L147/L154 E11/case_V07 | 69c1fad908f4 / 9c0172125373 | 2e020c7be1b5 / 9b4146bcc208 | 1 · D1_revision 0xa |
| V07 / E12 | L154 /cells/V07/E12 | L158/L165 E12/case_V07 | c1c865580e9f / 938028956c36 | 19df1309790d / d59e232e2231 | 1 · D1_length 0xfff |
| V07 / E13 | L155 /cells/V07/E13 | L169/L176 E13/case_V07 | 1d58316e8a3b / 99896e44f752 | b9e675e12ee9 / 99896e44f752 | 1 · D2_word 0xfffaffff |
| V07 / E14 | L156 /cells/V07/E14 | L180/L187 E14/case_V07 | 6d8bba975c11 / a546edcdaad4 | 51ee7ce7a54b / cc2042eb0916 | 1 · D2_id 0xffff |

FIRST234、D234、T234、E234、M234 的样本各自回开 A234 和 B234 签名、每图三个 case 终点及 42 个原格。T 的十案终点与两图及独立模型相同。

## P2 槽与逐件 P6

| 槽与符号 | 图边 | REG 定义/引文行 | E234 实际 fenced 行 | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- |
| Q01 PCI_EXT_CAP_ID | E02 | L704 | L54 | 55/1/0/3 · efa5b88867b2 |
| Q02 PCI_EXT_CAP_VER | E03 | L705 | L61 | 57/1/0/3 · 8cda69b75d62 |
| Q03 PCI_EXT_CAP_NEXT | E04 | L706 | L68 | 59/1/0/2 · 68b5e0b14bcd |
| Q04 PCI_VNDR_HEADER_ID | E06 | L857 | L75 | 47/1/0/2 · cc565649dcf9 |
| Q05 PCI_VNDR_HEADER_REV | E07 | L858 | L82 | 53/1/0/2 · b3e2f5650a30 |
| Q06 PCI_VNDR_HEADER_LEN | E08 | L859 | L89 | 55/1/0/2 · c8c7ac2b6acd |
| Q07 PCI_DVSEC_HEADER1_VID | E10 | L1093 | L96 | 50/1/0/2 · 68157a9c35f2 |
| Q08 PCI_DVSEC_HEADER1_REV | E11 | L1094 | L103 | 55/1/0/2 · 19444b32cc34 |
| Q09 PCI_DVSEC_HEADER1_LEN | E12 | L1095 | L110 | 57/1/0/2 · d0bb76814801 |
| Q10 PCI_DVSEC_HEADER2_ID | E14 | L1097 | L117 | 50/1/0/3 · f05ad23327d6 |

十条引文逐字比较固定源码整行，包含所有 TAB 与末尾 LF。十个宏的替换表达式中，各自的形参均出现一次。作者与本席 P6 各 10/10/0。逐件 M、T、A、B、D 各 0/0/0，E 为 10/10/0。

## 发表版本、身份与逐件来源

作者 MYOS2-LEAD-002-CODEX-EXEC-94，01a2b072-6d4b-7f93-9377-9a12ebbeba23，gpt-6.2-sol / max，UNATTESTED。唯一发表者 MYOS2-A-X17，01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED。Owner 在 X17 原轮 01a2afdb-b5a9-7420-8285-46916593c667 授权第 231–235 批。本人复核该原令及其后原生用户轮，核至 2026-12-26T12:19:26.415+08:00。

| 实发件名 | Git Blob | 字节/LF/CR/TAB · SHA | 本件源版本 / 原窗 | 上海实签 |
| --- | --- | --- | --- | --- |
| MANIFEST.md | e2bf295a16e6 | 132129/72/0/0 · 97141385954e | 55 / 260 | 2026-12-26T11:57:55.271761+08:00 |
| kernel-pcie-extended-capability-headers.md | 085fdce7a113 | 97297/68/0/0 · 890727f5428e | 8 / 185 | 2026-12-26T11:57:54.839851+08:00 |
| facts-and-boundaries.yaml | 1e868c43d4b4 | 167952/201/0/0 · aae79dafe5d4 | 4 / 59 | 2026-12-26T11:49:09.661100+08:00 |
| kernel-pcie-extended-capability-headers-paths.dot | 5a7b76f766da | 188889/191/0/0 · 7f34e997b7a5 | 4 / 59 | 2026-12-26T11:49:09.697987+08:00 |
| deferred-findings.yaml | b7e19df11492 | 2029913/496/0/0 · e8a6b775ae1d | 127 / 4718 | 2026-12-26T11:56:02.898625+08:00 |
| evidence.md | b2353a0c5890 | 126586/119/0/23 · e9245f78a4d0 | 54 / 255 | 2026-12-26T11:57:55.089915+08:00 |

本席按固定 exec 18df5fdb3297 重开六个 Git Blob，共 2742766 字节。唯一父 1887885a9b4a 的 2728 个非树项逐路径、mode、type、对象核同，六件新增后为 2734。lead 32f69d0dab5a 有 2091 项，time a039d9803ade 有 1107 项，direct master 265f8a5a04cd 有 1256 项。M 的五个已签件各按实际原签复开。作者原稿与 X17、作者各自 G04 的活动、固定及 API Blob 原字节一致。

| 实况 | 上海时间 | PR16 issue / reviews / 行评各页 | PR17 issue / reviews / 行评各页 | 唯一正 / 零命中负 / 直查回执 |
| --- | --- | --- | --- | --- |
| G00 | 2026-12-26T11:47:04+08:00 | 71/0 · 1/0 · 0 | 100/100/100/100/69/0 · 30/0 · 0 | 767/2124/202 |
| X17 | 2026-12-26T12:01:20+08:00 | 71/0 · 1/0 · 0 | 100/100/100/100/70/0 · 30/0 · 0 | 768/2123/203 |
| author | 2026-12-26T12:02:43+08:00 | 71/0 · 1/0 · 0 | 100/100/100/100/70/0 · 30/0 · 0 | 768/2123/203 |

| 讨论 | 正文 UTF-16 长度 | 正文 / 全部评论四字段指纹 |
| --- | --- | --- |
| 16 | 65532 | 3c8e3dd980873053 / d4e3844b0a459981 |
| 17 | 65507 | e242a2cbaab799f2 / 1bf06988353f71cd |

两 PR 各通道均读至空页。原评论 ID、正文、创建与更新时间逐项相同。PR17 新增唯一作者回执 #8084036742。作者另次实取 G04 后于 2026-12-26T12:03:44.063583+08:00 签署停笔，独审目标与已发固定版本一致。公开件 P1 复查私人路径、凭据形态、长十六进制结果均为零。

## 83 个继承技术门与首发签署

前审封账 126/1/83/210。以下按原始顺序打开 60 份首发物，核 83 根的 1048 个有序字段，其中前 59 份 82 根为 1028 个，D233 的 U233-01 为 20 个。物理原窗与类型值分别计算。各门逐字段比对公开根、可得的具名首笔、原字段或原投影，显式布尔、数字、空集合与未登记字段分别保存。

| 限定 ID | 初发版本 / 原窗 | 根指针 | 字段数 / 保序值 SHA | 用于本次范围比较的原判据 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | b1399c949365 · OD174.L51-67 | /evidence_boundaries/0 | 10 / 8f7f3b7c4389 | premises、unknown、reopen_when |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | b1399c949365 · OD174.L68-82 | /evidence_boundaries/1 | 10 / dd82110248ee | premises、unknown、reopen_when |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 3221fd6694e9 · OD175.L527-546 | /evidence_boundaries/0 | 11 / f61fb0ce4690 | premises、unknown、reopen_when |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 3221fd6694e9 · OD175.L547-562 | /evidence_boundaries/1 | 10 / 47066cde47cb | premises、unknown、reopen_when |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | bebc77514916 · OD176.L474-493 | /evidence_boundaries/0 | 10 / 54a253f60c28 | premises、unknown、reopen_when |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | bebc77514916 · OD176.L494-508 | /evidence_boundaries/1 | 10 / 8df9cbf6797d | premises、unknown、reopen_when |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | b96fa017a84c · OD177.L841-875 | /evidence_boundaries/0 | 11 / 8ca506a36211 | premises、unknown、reopen_when |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | b96fa017a84c · OD177.L876-898 | /evidence_boundaries/1 | 11 / 9171b2985fd6 | premises、unknown、reopen_when |
| MyOS2:178:U178-01 | 44222d7c168a · OD178.L472-506 | /evidence_boundaries/0 | 12 / 2bd643613bef | premises、unknown、reopen_when |
| MyOS2:178:U178-02 | 44222d7c168a · OD178.L507-540 | /evidence_boundaries/1 | 12 / 116441e01f78 | premises、unknown、reopen_when |
| MyOS2:178:U178-03 | 44222d7c168a · OD178.L541-569 | /evidence_boundaries/2 | 12 / e72d0750ef4d | premises、unknown、reopen_when |
| MyOS2:178:U178-04 | 44222d7c168a · OD178.L570-602 | /evidence_boundaries/3 | 12 / bfa745a2b46e | premises、unknown、reopen_when |
| MyOS2:179:U179-01 | 6ffe327fdab7 · OD179.L733-773 | /current_evidence_boundaries/0 | 11 / 4a7a30f5305e | premises、unknown、reopen_when |
| MyOS2:179:U179-02 | 6ffe327fdab7 · OD179.L774-814 | /current_evidence_boundaries/1 | 11 / 39b9bd87383a | premises、unknown、reopen_when |
| MyOS2:180:U180-01 | 341c0ed276d6 · OD180.L507-545 | /new_technical_items/0 | 11 / 995ce3ec923b | premises、unknown、reopen_when |
| MyOS2:180:U180-02 | 341c0ed276d6 · OD180.L546-568 | /new_technical_items/1 | 11 / e924ed2b54f8 | premises、unknown、reopen_when |
| MyOS2:181:U181-01 | f604678d9ef1 · OD181.L799-853 | /new_technical_gaps/0 | 12 / 9c8e65a25001 | premises、unknown、reopen_when |
| MyOS2:181:U181-02 | f604678d9ef1 · OD181.L854-904 | /new_technical_gaps/1 | 11 / c7e1dbd6eae1 | premises、unknown、reopen_when |
| MyOS2:182:U182-01 | 792c5000c8c5 · OD182.L777-793 | /new_technical_gaps/0 | 11 / f9f47b6a7550 | premises、unknown、reopen_when |
| MyOS2:182:U182-02 | 792c5000c8c5 · OD182.L794-809 | /new_technical_gaps/1 | 11 / 3d3788020dbc | premises、unknown、reopen_when |
| MyOS2:183:U183-01 | e6afac9fce0a · OD183.L736-754 | /new_technical_gaps/0 | 11 / 0afb35d5afb4 | premises、unknown、reopen_when |
| MyOS2:183:U183-02 | e6afac9fce0a · OD183.L755-770 | /new_technical_gaps/1 | 11 / ca4b72d80ce2 | premises、unknown、reopen_when |
| MyOS2:184:U184-01 | 2c5f2b3a0c4c · OD184.L1088-1098 | /new_technical_gaps/0 | 11 / 8606b5863a0a | premises、unknown、reopen_when |
| MyOS2:184:U184-02 | 2c5f2b3a0c4c · OD184.L1099-1109 | /new_technical_gaps/1 | 11 / 722b5a6623c7 | premises、unknown、reopen_when |
| MyOS2:184:U184-03 | 2c5f2b3a0c4c · OD184.L1110-1120 | /new_technical_gaps/2 | 11 / f149f8e51306 | premises、unknown、reopen_when |
| MyOS2:185:U185-01 | 3e453ef865ee · OD185.L1869-1892 | /new_technical_gaps/0 | 11 / bb24931b2e8d | premises、unknown、reopen_when |
| MyOS2:185:U185-02 | 3e453ef865ee · OD185.L1893-1908 | /new_technical_gaps/1 | 11 / 1d3bf9bb6518 | premises、unknown、reopen_when |
| MyOS2:186:U186-01 | a920ec4d1014 · OD186.L3733-3748 | /new_technical_gaps/0 | 11 / 59eb2c2532dc | premises、unknown、reopen_when |
| MyOS2:186:U186-02 | a920ec4d1014 · OD186.L3749-3764 | /new_technical_gaps/1 | 11 / e186bf0abdf6 | premises、unknown、reopen_when |
| MyOS2:186:U186-03 | a920ec4d1014 · OD186.L3765-3781 | /new_technical_gaps/2 | 11 / 4616ba43d896 | premises、unknown、reopen_when |
| MyOS2:187:U187-01 | c7ec472fb901 · OD187.L908-923 | /new_technical_gaps/0 | 11 / b663144fe8c9 | premises、unknown、reopen_when |
| MyOS2:187:U187-02 | c7ec472fb901 · OD187.L924-939 | /new_technical_gaps/1 | 11 / 35096968716b | premises、unknown、reopen_when |
| MyOS2:188:U188-01 | 40460128d004 · OD188.L930-940 | /new_technical_gaps/0 | 11 / 38f414ec9979 | premises、unknown、reopen_when |
| MyOS2:188:U188-02 | 40460128d004 · OD188.L941-951 | /new_technical_gaps/1 | 11 / d2ef394cb780 | premises、unknown、reopen_when |
| MyOS2:189:U189-01 | e8a607809191 · OD189.L2126-2160 | /new_technical_gaps/0 | 11 / 637a16f5c419 | premises、unknown、reopen_when |
| MyOS2:189:U189-02 | e8a607809191 · OD189.L2161-2189 | /new_technical_gaps/1 | 11 / 5f438cc55ea1 | premises、unknown、reopen_when |
| MyOS2:190:U190-01 | 06c13a4e7176 · OD190.L913-928 | /new_technical_gaps/0 | 11 / b8d34f9f2787 | premises、unknown、reopen_when |
| MyOS2:190:U190-02 | 06c13a4e7176 · OD190.L929-943 | /new_technical_gaps/1 | 11 / 140f472a0385 | premises、unknown、reopen_when |
| MyOS2:191:U191-01 | bca848e9ff22 · OD191.L1920-1936 | /new_technical_gaps/0 | 11 / bb9c87e3c93e | premises、unknown、reopen_when |
| MyOS2:191:U191-02 | bca848e9ff22 · OD191.L1937-1951 | /new_technical_gaps/1 | 11 / 5e438a401f48 | premises、unknown、reopen_when |
| MyOS2:192:U192-01 | 5d728b2a17cd · OD192.L3353-3399 | /new_technical_gaps/0 | 11 / 27fa5756e9f5 | premises、unknown、reopen_when |
| MyOS2:192:U192-02 | 5d728b2a17cd · OD192.L3400-3434 | /new_technical_gaps/1 | 11 / a6d53dc8e1b7 | premises、unknown、reopen_when |
| MyOS2:193:U193-01 | 6d5a42f56122 · OD193.L266 | /new_technical_gaps/0 | 11 / 7706402024c7 | premises、unknown、reopen_when |
| MyOS2:194:U194-01 | 1c334a46913b · OD194.L315 | /new_technical_gaps/0 | 11 / 490b3f3690c5 | premises、unknown、reopen_when |
| MyOS2:195:U195-01 | 5609a30d6b6b · OD195.L233 | /new_technical_gaps/0 | 11 / a0cc8aa31ed4 | premises、unknown、reopen_when |
| MyOS2:196:U196-01 | c1f4a50dcee0 · OD196.L175 | /new_technical_gaps/0 | 11 / aedf8ebdd52e | premises、unknown、reopen_when |
| MyOS2:197:U197-01 | cc6afad68774 · OD197.L252 | /new_technical_gaps/0 | 12 / e8ee4ff11fdf | premises、unknown、reopen_when |
| MyOS2:198:U198-01 | b726e21576be · OD198.L418 | /new_technical_gaps/0 | 14 / 2513944c48ee | premises、premises_source、unknown、reopen_when、reopen_source |
| MyOS2:199:U199-01 | e0e958f2f59d · OD199.L170 | /new_technical_gaps/0 | 13 / 343279a3e580 | source_scope、premises、unknown、reopen_source、reopen_when |
| MyOS2:200:U200-01 | 1e3cea1b4afd · OD200.L166 | /new_technical_gaps/0 | 9 / 8b256f7bd3bd | source_scope、reopen_when |
| MyOS2:201:U201-01 | 98129d5da5ed · OD201.L174 | /new_technical_gaps/0 | 10 / 14e2fa89b303 | reopen_when |
| MyOS2:202:U202-01 | 477102a8ac40 · OD202.L148 | /new_technical_gaps/0 | 9 / 29f61b4e34aa | evidence_needed、reopen_when |
| MyOS2:203:U203-01 | a057d8d960e4 · OD203.L152 | /new_technical_gaps/0 | 11 / 0bbd90029865 | authorization_needed、evidence_needed、reopen_when |
| MyOS2:204:U204-01 | 37f4f7283f87 · OD204.L158 | /new_technical_gaps/0 | 12 / 1a4c5948d3ad | authorization_needed、evidence_needed、reopen_when、scope_origin |
| MyOS2:205:U205-01 | 8a36a195b4bd · OD205.L167 | /new_technical_gaps/0 | 12 / 61720fa0d28d | authorization_needed、evidence_needed、reopen_when、retain_U204_independent_condition |
| MyOS2:206:U206-01 | f0a53e9be8cc · OD206.L683 | /new_technical_gaps/0 | 12 / c32441ab899a | authorization_needed、evidence_needed、reopen_when |
| MyOS2:207:U207-01 | b95a7b943914 · OD207.L1209-1328 | /new_technical_gaps/0 | 10 / 6845e27c2a60 | authorization_needed、evidence_needed、reopen_when |
| MyOS2:208:U208-01 | 00c3e397cfe8 · OD208.L5841 | /history_records/129 | 10 / d33f818b71f6 | reopen_when、authorization_needed、evidence_needed |
| MyOS2:209:U209-01 | c1aa06f3db5c · OD209.L1210 | /new_technical_gaps/0 | 9 / f1b39a7eff9f | reopen_when、evidence_needed |
| MyOS2:210:U210-01 | 70ec23a6e021 · OD210.L187 | /new_technical_gaps/0 | 10 / 004ea9dcd936 | authorization_needed、reopen_when、evidence_needed |
| MyOS2:211:U211-01 | 65bdd0f9361d · OD211.L201 | /new_technical_gap | 10 / 8c43b93fa768 | authorization_needed、reopen_when |
| MyOS2:212:U212-01 | 3c125777367a · OD212.L505 | /new_technical_gap | 11 / fa51fb59e969 | authorization_needed、reopen_when、evidence |
| MyOS2:213:U213-01 | ec37b2660cd3 · OD213.L1976 | /new_technical_gap | 10 / db310495dc9a | authorization_needed、reopen_when、evidence_needed |
| MyOS2:214:U214-01 | ab5082b86f47 · OD214.L3200 | /new_technical_gap/gates | 10 / 79308c4196e0 | authorization_needed、evidence_needed、reopen_when |
| MyOS2:215:U215-01 | db74f81d30f9 · D215.L4917 | /new_technical_gap/gate | 10 / b66822d9a2f5 | authorization_needed、evidence_needed、reopen_when、scope |
| MyOS2:216:U216-01 | d4b4805b5cd6 · D216.L3735 | /new_technical_gap | 11 / 7b4d3df48b24 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:217:U217-01 | aac6ed240413 · D217.L117 | /new_technical_gap | 14 / 60fb208fa4f6 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:218:U218-01 | de0a3519c60a · D218.L461 | /new_technical_gap | 15 / a4b5f1e9db81 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:219:U219-01 | 10f03c00a907 · D219.L469 | /new_technical_gap | 15 / 867cf2a232e8 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:220:U220-01 | b66fb134d84a · D220.L118 | /new_technical_gap | 15 / a315c367aeaf | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:221:U221-01 | 9810123f7254 · D221.L302 | /new_technical_gap | 20 / 6f925db0a783 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:222:U222-01 | bff88e261b48 · D222.L367 | /new_technical_gap | 20 / a6084042f26a | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:223:U223-01 | f87b6085b1a0 · D223.L395 | /new_technical_gap | 22 / 05a2b4941f9f | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:224:U224-01 | 1031eea0aeac · D224.L416 | /new_technical_gap | 22 / 73074900d600 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:225:U225-01 | edd14796a535 · D225.L40 | /new_technical_gap | 22 / 1084b4edd2c7 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:226:U226-01 | 24f58445072b · D226.L43 | /new_technical_gap | 22 / 211c5fea6056 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:227:U227-01 | 4e2486c25b41 · D227.L41 | /new_technical_gap | 20 / 9251654122be | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:228:U228-01 | 653a77340578 · D228.L43 | /new_technical_gap | 20 / 03c696df0804 | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:229:U229-01 | bbab61ed8fc5 · D229.L44 | /new_technical_gap | 20 / b09ec91bb14f | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:230:U230-01 | a17d072bca0f · D230.L43 | /new_technical_gap | 20 / 0055965cf4e1 | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:231:U231-01 | 93e971b89b89 · D231.L44 | /new_technical_gap | 20 / 2e93a17c455e | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:232:U232-01 | 96d61c257a5b · D232.L39 | /new_technical_gap | 20 / b5d39ecf57b4 | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:233:U233-01 | 1887885a9b4a · D233.L460-480 | /new_technical_gap | 20 / 940ec51ef5c9 | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |

| 初发件 | 提交 / Blob / 整件 SHA | 历史署名关联数 | 独立末签原窗与原时点 |
| --- | --- | --- | --- |
| OD174 | b1399c949365 / c81b9a45724b / 398b6196d06c | 5 | 依原字段 |
| OD175 | 3221fd6694e9 / a66a6c581707 / 5ecce74e398f | 6 | 依原字段 |
| OD176 | bebc77514916 / 77c1375c5c4a / 28dcd06f772c | 6 | 依原字段 |
| OD177 | b96fa017a84c / 49c4f06742a6 / f79eb0bea32a | 6 | 依原字段 |
| OD178 | 44222d7c168a / c55110b0bba0 / e3422e41eb11 | 6 | 依原字段 |
| OD179 | 6ffe327fdab7 / 0366cee79d7c / 1aa7483a310e | 9 | 依原字段 |
| OD180 | 341c0ed276d6 / 441fb44a45b7 / f493b3e6e9e5 | 9 | 依原字段 |
| OD181 | f604678d9ef1 / 3dc3a8a1770b / aa103613d1de | 9 | 依原字段 |
| OD182 | 792c5000c8c5 / e4507e5d6c53 / cc9d65f15dd7 | 9 | 依原字段 |
| OD183 | e6afac9fce0a / e9a32ec83af6 / f90cf6343285 | 9 | 依原字段 |
| OD184 | 2c5f2b3a0c4c / 54639bb4ce70 / ecb6348da76a | 9 | 依原字段 |
| OD185 | 3e453ef865ee / b0868cf01fcd / ac18921c7d91 | 9 | 依原字段 |
| OD186 | a920ec4d1014 / 56094b21993c / f10fc78cfaee | 9 | 依原字段 |
| OD187 | c7ec472fb901 / 9e1ff679245e / ccc0bdf06a36 | 9 | 依原字段 |
| OD188 | 40460128d004 / a7234c53395b / 40c213b784e2 | 9 | 依原字段 |
| OD189 | e8a607809191 / cbf9e9cb4833 / 9a332a0f31e3 | 9 | 依原字段 |
| OD190 | 06c13a4e7176 / d96df92b3c61 / 4c0e6b702b99 | 9 | 依原字段 |
| OD191 | bca848e9ff22 / d4d815625f1d / e15fc8599a69 | 9 | 依原字段 |
| OD192 | 5d728b2a17cd / 58841c9fb573 / b01ced01cebc | 9 | 依原字段 |
| OD193 | 6d5a42f56122 / f88a0a4333ba / 63c4238d7a8d | 9 | 依原字段 |
| OD194 | 1c334a46913b / f7244bcd63b3 / e1bf4828b866 | 9 | 依原字段 |
| OD195 | 5609a30d6b6b / cf9118a9a75f / 920039973601 | 9 | 依原字段 |
| OD196 | c1f4a50dcee0 / 6a73a3eb70f8 / b2bebf2b1a83 | 9 | 依原字段 |
| OD197 | cc6afad68774 / 76c29ce79ada / 0a54c8e9ff91 | 9 | 依原字段 |
| OD198 | b726e21576be / 2e987252e037 / fea5f53d413e | 9 | 依原字段 |
| OD199 | e0e958f2f59d / 7ec8b1f35322 / 638b82133d74 | 9 | 依原字段 |
| OD200 | 1e3cea1b4afd / beebd5fe6c80 / 6668aecdfb02 | 9 | 依原字段 |
| OD201 | 98129d5da5ed / 3275c3664b30 / 54578677248f | 9 | 依原字段 |
| OD202 | 477102a8ac40 / 92c677039d6b / 2c80d3477f0d | 9 | 依原字段 |
| OD203 | a057d8d960e4 / c5be26050255 / 24636fd04f4a | 9 | 依原字段 |
| OD204 | 37f4f7283f87 / 0c80e8b70623 / 0ac02c128bf1 | 9 | 依原字段 |
| OD205 | 8a36a195b4bd / 5c86e7df9055 / 617f39ab4f3c | 9 | 依原字段 |
| OD206 | f0a53e9be8cc / 82d096df3a93 / 18777c307309 | 9 | 依原字段 |
| OD207 | b95a7b943914 / 52d13a9cc2a1 / 1e38ed4e0226 | 9 | 依原字段 |
| OD208 | 00c3e397cfe8 / b57b7087955b / dda1739f0f24 | 9 | 依原字段 |
| OD209 | c1aa06f3db5c / 688599f4a9fc / 8272de7c57d6 | 9 | 依原字段 |
| OD210 | 70ec23a6e021 / e92eca9bbbae / 88d0507a6ab3 | 9 | 依原字段 |
| OD211 | 65bdd0f9361d / d9c39d4bd39f / 7614e8786fd1 | 9 | 依原字段 |
| OD212 | 3c125777367a / 929aa725b8da / 94b0e5417ead | 9 | 依原字段 |
| OD213 | ec37b2660cd3 / 9353dd80a875 / f3fd0791c6dc | 9 | 依原字段 |
| OD214 | ab5082b86f47 / 44c196272970 / 11a17f1313d4 | 9 | 依原字段 |
| D215 | db74f81d30f9 / a7db623e07f0 / 57a495c5ff25 | 9 | 依原字段 |
| D216 | d4b4805b5cd6 / cbb2c3667c7d / 72272935a77f | 9 | 依原字段 |
| D217 | aac6ed240413 / 522770f17858 / c3314f23ade2 | 10 | 依原字段 |
| D218 | de0a3519c60a / 34dcb3a025d1 / 97c844b52a87 | 10 | 依原字段 |
| D219 | 10f03c00a907 / 299336a5d1dc / 5a34a8435425 | 9 | 依原字段 |
| D220 | b66fb134d84a / 43586e51f037 / 94222f59b7f4 | 9 | 依原字段 |
| D221 | 9810123f7254 / 1e92fd7efea2 / d35909090da6 | 10 | 依原字段 |
| D222 | bff88e261b48 / 6162a2c185ce / 0bf61f3694bb | 10 | 依原字段 |
| D223 | f87b6085b1a0 / 62bc7bbd29f8 / 2ccea048c790 | 10 | 依原字段 |
| D224 | 1031eea0aeac / 03eb91bfa6d5 / 1610699ef7b1 | 1 | 依原字段 |
| D225 | edd14796a535 / 44f958b07364 / b84050d1fb73 | 2 | 依原字段 |
| D226 | 24f58445072b / bd9fe22ce6c9 / 49286b5fe879 | 2 | 依原字段 |
| D227 | 4e2486c25b41 / aea4ec745128 / c9e509f884dc | 2 | 依原字段 |
| D228 | 653a77340578 / 3dd9c3427c38 / f63fa756cd49 | 2 | 依原字段 |
| D229 | bbab61ed8fc5 / fd3b4d568a2e / 5da6ab1ea563 | 2 | D229.L397 · 2026-12-21T02:05:11.326682+08:00 |
| D230 | a17d072bca0f / 459cf9b5ac2b / 46d728d0b888 | 0 | D230.L402 · 2026-12-21T02:51:50.465187+08:00 |
| D231 | 93e971b89b89 / 9fb8afaa2820 / 8d2acea289e4 | 0 | D231.L411 · 2026-12-26T09:16:13.177820+08:00 |
| D232 | 96d61c257a5b / 850cb82bdc8b / 239a9e9833bb | 0 | D232.L4141 · 2026-12-26T10:06:44.604115+08:00 |
| D233 | 1887885a9b4a / 907ed5d9a69c / 1cfc0387a14b | 0 | D233.L500 · 2026-12-26T11:02:03.722653+08:00 |

首 55 件的 448 项签署关联逐项回到自己的原件。D229 至 D233 各取 L9–18 的十项表头和各自末签七项，首笔时点早于相应文件签时。上表“依原字段”保留原件的时点精度。

## U234-01 首登与范围

已核 83 门的 274 项原判据。FIRST234 的原字节 294866/10563/0/0 · 8fa8ad22c8c9，Git Blob 25490d8749b2。两张图实签后，作者在 2026-12-26T11:55:39.638757+08:00 首登 MyOS2:234:U234-01。D234.L455–475 的 20 个字段与首笔原键、类型和值一致。首笔各图三样、两图末签、作者身份与文件签时可分别复开。

| 相邻门 | 原证据门槛与本批的范围比较 |
| --- | --- |
| MyOS2:182:U182-01 | 原门要活动翻译单元、头和宏的选路、工具链及目标 ABI；本门要同次扩展能力记录和具体字段消费。 |
| MyOS2:182:U182-02 | 原门要 PCI 类识别的真实 BDF、VH/Hword/S、表状态、入口与结果；本门要公共与厂商能力头的角色和消费。 |
| MyOS2:217:U217-01 | 原门要配置读取 offset/width、返回码、八个基本字段及独立扩展长度查询；本门要能力起点记录的相对字、标识和位段消费。 |
| MyOS2:222:U222-01 | 原门要普通功能坐标、配置选择字、显示前缀及有序观测；本门要有名能力头字和字段值。 |
| MyOS2:232:U232-01 | 原门要绑定根表、两槽身份、所选回调的六参及实返直接消费；本门要已归属的能力 DWORD 及按位结果用途。 |
| MyOS2:233:U233-01 | 原门要 ATA 识别 W75/W76/W78、软件标签及端口槽；本门要 PCIe 能力记录的四种字角色和消费原证。 |

U234-01 的限定对象是同一指定构建、同一设备同一时点的能力起点、角色、适用位置原始 DWORD、直接消费者输入类型和结果，以及偏移、长度或标识的实际用途。实证取得待 Owner 另授。C304.L544 精确授权句为 337/1/0/0 · 688991f6555c，L544–546 宽窗为 1270/3/0/0 · 893fc949819f。首笔 /related_prior_scope/source 和 /related_prior_scope/retained_context 分指两个原窗。技术门维持 blocks_bounded_source_model=false、blocks_real_execution_inference=true、author_closed=false。

首笔的逐门比较列出 83 个 native_root 和 274 项细分判据。63 份来源的 282 条首笔物理窗登记中，44 个跨行原根另由 D234.L27 登记整窗度量，涉及 21 份原件。本席重开全部 44 个原根，逐一核对其精确指针、保序值、整窗及 D234 登记。

## 旧图、已闭事项与冻结时序

| 原批 | A 格窗 · SHA | B 的箭头与属性窗 · SHA | 当时三样 | 各图全量 · 三样 |
| --- | --- | --- | --- | --- |
| 223 | A223.L48-126 · d86f97f6a5ad | B223.L57-145 · c9ff5a3e23fa | N03/N06/N08 | 72/32/40/32 · 27/12/15/12 |
| 224 | A224.L50-128 · 56d37c177e4b | B224.L58-146 · 1e1c6911f992 | C03/C05/C08 | 72/36/36/36 · 27/13/14/13 |
| 225 | A225.L45-123 · 54d0b343006f | B225.L44-132 · 829ada72ed37 | S02/S05/S08 | 72/30/42/30 · 27/11/16/11 |
| 226 | A226.L55-152 · 68fc91667d4b | B226.L52-160 · fe2145bdf024 | P02/P04/P05 | 90/54/36/54 · 30/19/11/19 |
| 227 | A227.L61-187 · 062c80164c8b | B227.L52-186 · 1f4970f19188 | V02/V04/V06 | 120/54/66/81 · 45/25/20/44 |
| 228 | A228.L66-152 · f4ddb727ed82 | B228.L52-141 · e6571adaf476 | V02/V03/V06 | 80/61/19/61 · 30/23/7/23 |
| 229 | A229.L71-199 · 32b41c81618f | B229.L65-207 · 4511a9d1409b | V01/V02/V03 | 120/95/25/125 · 36/29/7/39 |
| 230 | A230.L55-233 · 6cbc25edd492 | B230.L39-220 · 5797ef285347 | V01/V03/V05 | 168/74/94/81 · 42/19/23/22 |
| 231 | A231.L58-186 · 89f72fdff0e0 | B231.L59-190 · d75858b36b36 | V04/V06/V10 | 120/75/45/75 · 36/23/13/23 |
| 232 | A232.L53-211 · 2d9617a111a0 | B232.L38-202 · 1ec613787eeb | V04/V07/V08 | 150/60/90/60 · 45/20/25/20 |
| 233 | A233.L61-200 · 44b35ce14027 | B233.L48-190 · d682e59eb4c8 | V02/V03/V08 | 130/59/71/59 · 39/21/18/21 |

224 修 223 的补丁 A224.L132–154 与 B224.L154–172 分别为 fd360627b49d、cbf73d19b242。各补丁 16/12/4/12，三样 6/5/1/5，按对应两条边逐案覆盖后为 72/32/40/32、三样 27/12/15/12。

R232-01 维持已闭。四组 100 个实属性按原箭头、原左侧属性、案与边解码核值。D234.L424 指回 D233.L440，前次闭词见 I233.L836。R232-02 维持 I233.L837 已闭，C302.L431 与 C302.L431–433 的含尾 SHA 为 d5f2a330a267、22437da444a2。D00-232 的独立闭签见 I233.L417 与 AD233.L504。U233-01 使用 C303.L338 精确窗与 L338–340 宽窗，分别为 4cc8d2208fb9、09305624714e，原技术待证继续保留。

| 原修正组 | 条数 | 首、末项的实箭头属性 | 上次具名复核行 |
| --- | --- | --- | --- |
| original_223 | 27 | L1/N03、L9/N08 | I233.L295 至 I233.L321 |
| original_224 | 27 | E1/C03、E9/C08 | I233.L322 至 I233.L348 |
| correction_224_of_223 | 16 | L1_R223/N01、L4_R223/N08 | I233.L349 至 I233.L364 |
| original_226 | 30 | E1/P02、E10/P05 | I233.L365 至 I233.L394 |

| 批次 | 作者冻结 | 审后 | 冻结原位 | 签词原行 | 末签原行 · SHA |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 | AD216.L311-473 | AD216.L477 · 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 | AD217.L300-466 | AD217.L470 · a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 | AD218.L322-492 | AD218.L496 · eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 | AD219.L254-428 | AD219.L432 · 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 | AD220.L371-549 | AD220.L557 · b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 | AD221.L373-554 | AD221.L562 · 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 | AD222.L405-588 | AD222.L738 · 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 | AD223.L407-592 | AD223.L747 · 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 | AD224.L425-612 | AD224.L790 · a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 | AD225.L469-658 | AD225.L763 · 11fb54909172 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226.L337 | AD226.L455-647 | AD226.L772 · e41921add542 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227.L380 | AD227.L410-604 | AD227.L765 · 3b412a4eab3a |
| 228 | 117/1/78/196 | 118/3/78/199 | D228.L389 | AD228.L467-665 | AD228.L868 · 19849ea51747 |
| 229 | 118/3/79/200 | 121/1/79/201 | D229.L396 | I229.L489-689 | I229.L782 · f2a5b1209873 |
| 230 | 121/1/80/202 | 122/1/80/203 | D230.L401 | I230.L378-580 | I230.L677 · 4d4e54965a32 |
| 231 | 122/1/81/204 | 123/1/81/205 | D231.L410 | I231.L366-570 | I231.L799 · 834a12ce24c9 |
| 232 | 123/1/82/206 | 124/2/82/208 | D232.L30 | I232.L500-707 | I232.L958 · 15873018067c |
| 233 | 124/2/83/209 | 126/1/83/210 | D233.L30 | I233.L630-839 | I233.L896 · 98229210bda6 |

217 首次 G00 的当次先后据 AD217.L189 保存。218 起依 AD218.L214 先实读并确认，再由作者取首次 G00。234 作者冻结 126/1/84/211。本审签闭 R233-01、新开 R234-01、维持 U234-01，实算审后 127/1/84/212。

## 逐限定 ID 的具名签词

| 限定 ID | 本次签词 | 前签或来源 | 前审内 / 外层或首笔 | D234 相关行 | 本次复核依据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 630 / 717 | 39 | I233 六列原签 0f95f8b5259f |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 631 / 718 | 40 | I233 六列原签 a5821e81f221 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 632 / 719 | 41 | I233 六列原签 5911157e16e6 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 633 / 720 | 42 | I233 六列原签 8173cbe4121b |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 634 / 721 | 43 | I233 六列原签 e987eae0e09a |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 635 / 722 | 44 | I233 六列原签 0f1e8f114869 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 636 / 723 | 45 | I233 六列原签 61446f78b14e |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 637 / 724 | 46 | I233 六列原签 9b5631c26361 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 638 / 725 | 47 | I233 六列原签 8bd3df7ea6e1 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 639 / 726 | 48 | I233 六列原签 1529f446dd60 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 640 / 727 | 49 | I233 六列原签 530786e0a916 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 641 / 728 | 50 | I233 六列原签 dccf7eff797f |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 642 / 729 | 51 | I233 六列原签 f51e784379ab |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 643 / 730 | 52 | I233 六列原签 f417b67d40bc |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 644 / 731 | 53 | I233 六列原签 302b0b6efd0c |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 645 / 732 | 54 | I233 六列原签 f20e31b8a73a |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 646 / 733 | 55 | I233 六列原签 dd2325fc471d |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 647 / 734 | 56 | I233 六列原签 aa25b277cb6d |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 648 / 735 | 57 | I233 六列原签 37ce53fbdc4e |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 649 / 736 | 58 | I233 六列原签 7d03017c20aa |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 650 / 737 | 59 | I233 六列原签 d28380d1c435 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 651 / 738 | 60 | I233 六列原签 385cbaede85e |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 652 / 739 | 61 | I233 六列原签 135a2145b9bf |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 653 / 740 | 62 | I233 六列原签 95216192486c |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 654 / 741 | 63 | I233 六列原签 fc3500b7bf2c |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 655 / 742 | 64 | I233 六列原签 67ed3fe30271 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 656 / 743 | 65 | I233 六列原签 99addaf120b7 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 657 / 744 | 66 | I233 六列原签 bb8b5854ef12 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 658 / 745 | 67 | I233 六列原签 91b601bdd174 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 659 / 746 | 68 | I233 六列原签 c50d2538ed06 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 660 / 747 | 69 | I233 六列原签 980a77416b17 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 661 / 748 | 70 | I233 六列原签 9db2458d9263 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 662 / 749 | 71 | I233 六列原签 01310aedcb3c |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 663 / 750 | 72 | I233 六列原签 8c3785a4d09f |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 664 / 751 | 73 | I233 六列原签 aaf5acb9e049 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 665 / 752 | 74 | I233 六列原签 5350c950e79e |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 666 / 753 | 75 | I233 六列原签 b70b10bfdd42 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 667 / 754 | 76 | I233 六列原签 7686dea56f82 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 668 / 755 | 77 | I233 六列原签 a67cf5f94932 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 669 / 756 | 78 | I233 六列原签 0e48da866e7c |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 670 / 757 | 79 | I233 六列原签 4664a5885ceb |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 671 / 758 | 80 | I233 六列原签 efee17fca97c |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 672 / 759 | 81 | I233 六列原签 0bcf36dd21f0 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 673 / 760 | 82 | I233 六列原签 b360595cf8fd |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 674 / 761 | 83 | I233 六列原签 fceca06a0e09 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 675 / 762 | 84 | I233 六列原签 e12032af70f7 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 676 / 763 | 85 | I233 六列原签 0cba7e18a37c |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 677 / 764 | 86 | I233 六列原签 be3c0eb221e0 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 678 / 765 | 87 | I233 六列原签 bf8138c61bf1 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 679 / 766 | 88 | I233 六列原签 ce073d68e17d |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 680 / 767 | 89 | I233 六列原签 ee7c055490f1 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 681 / 768 | 90 | I233 六列原签 2a07656e3735 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 682 / 769 | 91 | I233 六列原签 2a8b9fceb056 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 683 / 770 | 92 | I233 六列原签 97982b58cb58 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 684 / 771 | 93 | I233 六列原签 c6bb9bd99333 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 685 / 772 | 94 | I233 六列原签 dc1bc8aeb7e2 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 686 / 773 | 95 | I233 六列原签 897190d13866 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 687 / 774 | 96 | I233 六列原签 8ba226d2a22a |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 688 / 775 | 97 | I233 六列原签 3cf0c8089d3f |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 689 / 776 | 98 | I233 六列原签 1b9d235b3b14 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 690 / 777 | 99 | I233 六列原签 1622df9be674 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 691 / 778 | 100 | I233 六列原签 11de26cfd0a0 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 692 / 779 | 101 | I233 六列原签 c459a02051c1 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 693 / 780 | 102 | I233 六列原签 ca634518c77b |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 694 / 781 | 103 | I233 六列原签 ed019b2dafb2 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 695 / 782 | 104 | I233 六列原签 4bf999ed9945 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 696 / 783 | 105 | I233 六列原签 6f9ba2de3a31 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 697 / 784 | 106 | I233 六列原签 5188607f6f1f |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 698 / 785 | 107 | I233 六列原签 0267c64e5cf0 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 699 / 786 | 108 | I233 六列原签 9e32c53829e1 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 700 / 787 | 109 | I233 六列原签 3763dad833fb |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 701 / 788 | 110 | I233 六列原签 1f5d2f3eee5f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 702 / 789 | 111 | I233 六列原签 2c7f5ddbe560 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 703 / 790 | 112 | I233 六列原签 6afb65203e69 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 704 / 791 | 113 | I233 六列原签 af3174cf4c65 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 705 / 792 | 114 | I233 六列原签 fe9a07fbe5e7 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 706 / 793 | 115 | I233 六列原签 238b1eeb653d |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 707 / 794 | 116 | I233 六列原签 bfd693140ea9 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 708 / 795 | 117 | I233 六列原签 d6058d132869 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 709 / 796 | 118 | I233 六列原签 bf2db4eed24c |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 710 / 797 | 119 | I233 六列原签 b5d12feb3e1c |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 711 / 798 | 120 | I233 六列原签 ad4931e0c125 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 712 / 799 | 121 | I233 六列原签 ae0353869721 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 713 / 800 | 122 | I233 六列原签 8caec46af360 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 714 / 801 | 123 | I233 六列原签 cf46765214a1 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 715 / 802 | 124 | I233 六列原签 0d2b424d09d9 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 716 / 803 | 125 | I233 六列原签 8f1236492639 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 717 / 804 | 126 | I233 六列原签 ac57c52a71e9 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 718 / 805 | 127 | I233 六列原签 2b1f20842ff5 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 719 / 806 | 128 | I233 六列原签 c6cae18cb3c9 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 720 / 807 | 129 | I233 六列原签 c57e24c8d8e7 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 721 / 808 | 130 | I233 六列原签 979128e86d09 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 722 / 809 | 131 | I233 六列原签 bbaf91e58ded |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 723 / 810 | 132 | I233 六列原签 ee44ab2edf61 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 724 / 811 | 133 | I233 六列原签 c2de894bf3ad |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 725 / 812 | 134 | I233 六列原签 b803264a0dd0 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 726 / 813 | 135 | I233 六列原签 22115dcca830 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 727 / 814 | 136 | I233 六列原签 30ed0b017f18 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 728 / 815 | 137 | I233 六列原签 d6e8cec98990 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 729 / 816 | 138 | I233 六列原签 0d0649975578 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 730 / 817 | 139 | I233 六列原签 ef9fa6236492 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 731 / 818 | 140 | I233 六列原签 34fe81232519 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 732 / 819 | 141 | I233 六列原签 ccf9a4ef49d8 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 733 / 820 | 142 | I233 六列原签 1aa88dfd4669 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 734 / 821 | 143 | I233 六列原签 c8ef9fc306f9 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 735 / 822 | 144 | I233 六列原签 1d2003b9bdde |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 736 / 823 | 145 | I233 六列原签 21169ad52492 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 737 / 824 | 146 | I233 六列原签 4e1e563153c0 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 738 / 825 | 147 | I233 六列原签 ce72e2b459aa |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 739 / 826 | 148 | I233 六列原签 8c7ac72b6d3d |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 740 / 827 | 149 | I233 六列原签 18525012806f |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 741 / 828 | 150 | I233 六列原签 df10fcc180bc |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 742 / 829 | 151 | I233 六列原签 0c7a666779cf |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 743 / 830 | 152 | I233 六列原签 a3b7875198f2 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 744 / 831 | 153 | I233 六列原签 f070fdb65e5e |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 745 / 832 | 154 | I233 六列原签 b273b1af4a19 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 746 / 833 | 155 | I233 六列原签 fbd97069273f |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 747 / 834 | 156 | I233 六列原签 f254ebe42cca |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 748 / 835 | 157 | I233 六列原签 38ef01a9e123 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 749 / 836 | 158 | I233 六列原签 90dd0b245085 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 750 / 837 | 159 | I233 六列原签 afb07d25305e |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 751 / 838 | 160 | I233 六列原签 d04cfb8a91fd |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 752 / 839 | 161 | I233 六列原签 7a2d9b427d80 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 753 / 840 | 162 | I233 六列原签 668c3703ef6d |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 754 / 841 | 163 | I233 六列原签 45a5b72d7835 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 755 / 842 | 164 | I233 六列原签 a459a8d192c2 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 756 / 843 | 165 | I233 六列原签 0d1e7b71558d |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 757 / 844 | 166 | I233 六列原签 dc527096e519 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 758 / 845 | 167 | I233 六列原签 a96fb9abfec5 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 759 / 846 | 168 | I233 六列原签 ac5a78ced83b |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 760 / 847 | 169 | I233 六列原签 d8235e7d8c22 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 761 / 848 | 170 | I233 六列原签 078c45c18317 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 762 / 849 | 171 | I233 六列原签 df6ac69326e6 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 763 / 850 | 172 | I233 六列原签 9435655bea51 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 764 / 851 | 173 | I233 六列原签 1c302a89c44a |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 765 / 852 | 174 | I233 六列原签 b3982e073ee5 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 766 / 853 | 175 | I233 六列原签 a1f54a7c6777 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 767 / 854 | 176 | I233 六列原签 2bf359cb662f |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 768 / 855 | 177 | I233 六列原签 7ea8b7021bc3 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 769 / 856 | 178 | I233 六列原签 be0f5c19d24c |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 770 / 857 | 179 | I233 六列原签 ed52a45c3de9 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 771 / 858 | 180 | I233 六列原签 f75d157e126e |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 772 / 859 | 181 | I233 六列原签 10ffc6c67e39 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 773 / 860 | 182 | I233 六列原签 62aac6a05be3 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 774 / 861 | 183 | I233 六列原签 8aeddab82116 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 775 / 862 | 184 | I233 六列原签 a67e4943851c |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 776 / 863 | 185 | I233 六列原签 6731f899831b |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 777 / 864 | 186 | I233 六列原签 970321455b39 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 778 / 865 | 187 | I233 六列原签 f84016437955 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 779 / 866 | 188 | I233 六列原签 d2a8fd6c22ed |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 780 / 867 | 189 | I233 六列原签 0bc6559d7a53 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 781 / 868 | 190 | I233 六列原签 f1b0190a0f18 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 782 / 869 | 191 | I233 六列原签 76b633edee33 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 783 / 870 | 192 | I233 六列原签 b21c890efa0f |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 784 / 871 | 193 | I233 六列原签 94467418ba70 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 785 / 872 | 194 | I233 六列原签 09ff4d09958e |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 786 / 873 | 195 | I233 六列原签 ac3419caeaa8 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 787 / 874 | 196 | I233 六列原签 acac3959b11d |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 788 / 875 | 197 | I233 六列原签 5b2d7e111470 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 789 / 876 | 198 | I233 六列原签 b606e9c93b14 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 790 / 877 | 199 | I233 六列原签 67ad15688515 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 791 / 878 | 200 | I233 六列原签 cf82ac1f40f6 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 792 / 879 | 201 | I233 六列原签 fc7155fd85c3 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 793 / 880 | 202 | I233 六列原签 618135cf4d02 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 794 / 881 | 203 | I233 六列原签 db2124ccdd5d |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 795 / 882 | 204 | I233 六列原签 6f001f0e4975 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 796 / 883 | 205 | I233 六列原签 c9de2ad16b8e |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 797 / 884 | 206 | I233 六列原签 17c0a625fdea |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 798 / 885 | 207 | I233 六列原签 c911a6c434b7 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 799 / 886 | 208 | I233 六列原签 44c03be71f2a |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 800 / 887 | 209 | I233 六列原签 3d06f4257e23 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 801 / 888 | 210 | I233 六列原签 dc1fb2a9cded |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 802 / 889 | 211 | I233 六列原签 1f4ee18f8372 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 803 / 890 | 212 | I233 六列原签 2e066cd736b3 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 804 / 891 | 213 | I233 六列原签 27904bcaa6e0 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 805 / 892 | 214 | I233 六列原签 5593bfc9533a |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 806 / 893 | 215 | I233 六列原签 c01aaa846677 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 807 / 894 | 216 | I233 六列原签 c2b97959824b |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 808 / 895 | 217 | I233 六列原签 4584b71cfdf7 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 809 / 896 | 218 | I233 六列原签 ed7a6bf239a9 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 810 / 897 | 219 | I233 六列原签 18c3087fcab6 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 811 / 898 | 220 | I233 六列原签 f786986d1010 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 812 / 899 | 221 | I233 六列原签 94e088f897af |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 813 / 900 | 222 | I233 六列原签 5d998201da8c |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 814 / 901 | 223 | I233 六列原签 23e26972ed58 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 815 / 902 | 224 | I233 六列原签 2519ff1e3fdb |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 816 / 903 | 225 | I233 六列原签 f81750ceb659 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 817 / 904 | 226 | I233 六列原签 0a44c502ac28 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 818 / 905 | 227 | I233 六列原签 821dc0e90bad |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 819 / 906 | 228 | I233 六列原签 84c91d594d83 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 820 / 907 | 229 | I233 六列原签 4f429eb40df0 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | 821 / 908 | 230 | I233 六列原签 125b6c5a4c5f |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | 822 / 909 | 231 | I233 六列原签 a146b637670b |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | 823 / 910 | 232 | I233 六列原签 281678944edc |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | 824 / 911 | 233 | I233 六列原签 c645ecb7f52e |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | 825 / 912 | 234 | I233 六列原签 40b63d6c71a2 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | 826 / 913 | 235 | I233 六列原签 312ccfd6db04 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | 827 / 914 | 236 | I233 六列原签 8b7fc844ee16 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | 828 / 915 | 237 | I233 六列原签 e09c1800eb16 |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | 829 / 916 | 238 | I233 六列原签 2043eee89561 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | 830 / 917 | 239 | I233 六列原签 3a416b38c4b6 |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | 831 / 918 | 240 | I233 六列原签 83409a52c71b |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | 832 / 919 | 241 | I233 六列原签 04333b6ae4e6 |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | 833 / 920 | 242 | I233 六列原签 88e221aa89bb |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭 | 834 / 921 | 243 | I233 六列原签 3605f0063ea6 |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证 | 835 / 922 | 244 | I233 六列原签 e83ff09de01d |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 本次签闭 | 836 / 923 | 245 | I233 六列原签 5904b76843b0 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 本次签闭 | 837 / 924 | 246 | I233 六列原签 92cbb0d084b1 |
| MyOS2:233:U233-01 | 维持技术待证 | 本批新增技术待证 | 838 / 925 | 247 | I233 六列原签 9c9eb75e5121 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 本次签闭 | 本批新增开放文档 | 839 / 926 | 248 | I233 六列原签 086e2746ccc5，D234.L431–435 两份首笔、34 条关联与 1518 项 |
| MyOS2:234:U234-01 | 本批新增技术待证 | 作者独立首登 | FIRST234 L10 | 455–475 | 83 门逐判与 C304.L544，作者首笔、双图六样和 20 个有序字段 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 本批新增开放文档 | 本席首登 | 本审 R234-01 | 423 | 五个 cell 的前审原行均错移一行，含尾比对及原位首登见上表 |

D00-234 单独签词 OPEN。仅 R234-01 为开放文档。84 个技术门依各自原授权及证据条件待证。

## 规范实读、分支与核验边界

| 项 | 逻辑文件及版本 | 实读行 | 全文 / 实读 SHA | 本人完整原生返回 |
| --- | --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md · 32f69d0dab5a | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 43,48,53 |
| 2 | agent-workspace/README.md · 32f69d0dab5a | L1–52 | 3eacc59b473a / 3eacc59b473a | 53,58 |
| 3 | agent-workspace/conventions.md · 32f69d0dab5a | L1–63 | 78cf52c177ed / 78cf52c177ed | 58 |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md · 32f69d0dab5a | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 58 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md · 32f69d0dab5a | L1–108 | 87611ad53e68 / 87611ad53e68 | 58 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md · 32f69d0dab5a | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 58,63 |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md · 32f69d0dab5a | L1–45 | 3c4665950f27 / 3c4665950f27 | 63 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md · 32f69d0dab5a | L1–79 | a60f26834a71 / a60f26834a71 | 63 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md · 32f69d0dab5a | L1–68 | 4170527390d2 / 4170527390d2 | 63 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md · 32f69d0dab5a | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 63 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md · 32f69d0dab5a | L1–65 | 256e51a561a5 / 256e51a561a5 | 63 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md · 32f69d0dab5a | L1–68 | 94610f2cbccc / 94610f2cbccc | 63,68 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md · 32f69d0dab5a | L1–140 | b48ecd092860 / b48ecd092860 | 68 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md · 32f69d0dab5a | L1–59 | 078c013e797e / 078c013e797e | 68 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md · 32f69d0dab5a | L1–67 | 15df133f06ce / 15df133f06ce | 68,73 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md · 32f69d0dab5a | L1–122 | 5663f6a293fe / 5663f6a293fe | 73 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md · 016ab9422da4 | L1–17 | 747381e11a89 / 747381e11a89 | 73 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md · 590e4eb16508 | L1–35 | d93ef66c34dc / d93ef66c34dc | 73,78 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md · 590e4eb16508 | L1–33 | 2895ff5b585b / 2895ff5b585b | 78 |
| 20 | current/behavior-guidance-entry.md · b234c6c91a2e | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 78 |
| 21 | agent-guidance/model-registry.md · b234c6c91a2e | L1–94 | d028276fd654 / d028276fd654 | 78,83 |
| 22 | README.md · 273f02080353 | L1–44 | 6470d9888f7e / 6470d9888f7e | 83 |
| 23 | commands/receive-mnemosyne-handoff.md · 273f02080353 | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 83 |
| 24 | current/human-approved-spec.md · 273f02080353 | L186–205 | 6565dda20b88 / 2bdde7d5727a | 83 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md · 273f02080353 | L445–595 | 44623fc0b5cd / cac638b16b60 | 83,88 |
| 26 | 07-review-kit.tar.gz!README.md · 590e4eb16508 | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 88 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md · 590e4eb16508 | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 88 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md · 590e4eb16508 | L1–572 | c875594cc212 / c875594cc212 | 88,93,98,103 |

本人 28 项共 13 段，每段先收齐再另次确认，末段原生序号 103、另次确认 108，读账短12 a5149968c382。作者 28 项末段 99、另次确认 104。实发 C304、AD233（含 I233 全文）、K233 的各片据本人原生整段字节复核如下。

| 固定件 | 固定发布 / Blob | 本人完整返回的行段 · 原生序号 · SHA | 作者完整返回的原生序号 |
| --- | --- | --- | --- |
| C304 | 32f69d0dab5a / 00f50aa9ad50 | L1–371 · 133 · 4630242332ec、L372–643 · 138 · 5eec3ebbdbe4 | 169、116、125、130 |
| AD233 | 32f69d0dab5a / 21670cf4c61f | L1–452 · 143 · d88678e87e60、L453–803 · 148 · 48076883b970、L804–983 · 153 · 773c714b56e7 | 135、140、145、150 |
| K233 | 32f69d0dab5a / 762768e4f359 | L1–187 · 170 · b14321c6a934 | 155 |

作者自行取得首次 G00 的原生返回为 249。六件的 5536 处逐件来源物理窗登记均按原行尾复算。含独立技术首笔共回开 178 个来源别名、3760 个去重有类型坐标。实发原键的语义归属另核，五处错引见 R234-01。

| 来源组 | TIME / DIRECT / HIST 原行 | TIME / DIRECT 对历史四计数 | 原行含尾 SHA（同序） |
| --- | --- | --- | --- |
| flags | a039d9803ade L41 / 265f8a5a04cd L41 / e8e60cd19540 L40 | 1/1/0/0 · 1/1/0/0 | cbbe2a0a6613 / cbbe2a0a6613 / c507a180ec1d |
| panic | a039d9803ade L79 / 265f8a5a04cd L79 / e8e60cd19540 L79 | 1/1/0/0 · 1/1/0/0 | fbc05cdd7f27 / fbc05cdd7f27 / 274d8814828a |

启动引文从 direct master CONV.L6、固定主线 PROTO.L22、RETRY.L74 实读，含尾 SHA 为 35a326e1d050、face5cd8d85d、5b7332ae86e9。固定六树按 12 个符号整词核文件与物理行。time 的十个取值宏各 1 文件/1 定义行，两个类型常量各 1 文件/2 行，含命名注释。发布 304 后的主线十宏每个在合同 1 文件/2 行，两常量各 1 文件/1 行。其余四棵文档树所查各符号均零。分别复核 252、287、292、302 合同标题原行。

P9 项 1/2/3/4/5/7/8/9/11/13 覆盖 P1、具名定义与原引、路径行号、实际计数、两处分支双证、启动引文、真实符号、范围与十槽。项 6 的外部技术断言未使用，项 10 的改码差分与本次新增文档无涉，项 12 按六个普通文件实际交付。P7 留 84 门技术缺证，P8 按发表字节冻结。完整本地 P9、项目运行均为 NOT_RUN。

P13 本席取原生事件 476，2026-12-26T04:18:55.697Z，事件短12 8edecd799a41。累计输入 7449992、其中缓存输入 7061599、输出 40039、推理输出 6528、合计 7490031。最近一次输入 149225，本实例到此所见最高单次输入 246989，报告窗口 258400。作者 M234 的事件 461、短12 633383551f0e 已单独核回。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-234　01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0　gpt-6.2-astra / max　UNATTESTED　2026-12-26T12:19:26.415+08:00（上海）。
