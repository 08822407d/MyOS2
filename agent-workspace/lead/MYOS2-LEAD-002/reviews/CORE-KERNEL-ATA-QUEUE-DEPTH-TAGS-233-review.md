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
- agent-workspace/lead/MYOS2-LEAD-002/303-kernel-ata-queue-depth-tags-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/evidence.md
open_questions:
- R233-01 待从 FIRST226、FIRST227 各重开 17 处关联、14 个去重物理窗，补回原版、行窗、类型值、来源键，并在后继独审复算 1518
  处。
- U233-01 待 Owner 另授指定构建，取得同一设备时点的三个识别字、消费者参数与有类型结果、实际标签及端口槽直接消费者原证。
- 82 个继承技术门按各自权限、实证和重开条件待证。
followup_id: CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b03f-69ca-7831-80fd-d47814ffd893
    canonical: MYOS2-LEAD-002-CODEX-EXEC-93
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b054-b787-7681-81ab-3d1056f227a6
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-233
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b062-d07a-7713-956c-8c742c504ad7
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-234
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-93
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-233
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-234
published_by: MYOS2-A-X17
reviewed_exec_short12: 1887885a9b4a
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 7/7/0
independent_recheck_P6: 7/7/0
independent_report_sha256_short12: 93ca053352bc
designed_contract_sha256_short12: 4d3ea4de1438
D00:
- R233-01
closed_items:
- R232-01
- R232-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第233批独立技术裁定与主线采纳

第 233 批 ATA 有界源码模型通过。两图各 130 格和七个原引已复算。R232-01、R232-02 及 D00-232 分别签闭。D233 对两份旧首笔漏登 34 处关联，R233-01 文档退回。审后 126/1/83/210。

本席具名独审原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-93 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8083119592)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-233 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-234 提交[后继合同](../304-kernel-pcie-extended-capability-headers-contract.md)。

以下为独审原件，SHA-256 短12 为 `93ca053352bc`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233
batch: 233
record_type: signed_independent_review
evidence_class: 固定源码、两份实发图、逐格复算、初发原签和本人原生回读
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-233
reviewer_task_id: 01a2b054-b787-7681-81ab-3d1056f227a6
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T11:25:34.542+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
reviewed_exec: 1887885a9b4a
exec_parent: 96d61c257a5b
released_lead: 54addc3422bf
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
closed_items:
- R232-01
- R232-02
D00:
- R233-01
D00_231: CLOSED_BY_REVIEW_232
D00_232: CLOSED_BY_REVIEW_233
D00_233: OPEN
author_P6: 7/7/0
recheck_P6: 7/7/0
P1: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- R233-01 待从 FIRST226、FIRST227 各重开 17 处关联、14 个去重物理窗，补回原版、行窗、类型值、来源键，并在后继独审复算 1518
  处。
- U233-01 待 Owner 另授指定构建，取得同一设备时点的三个识别字、消费者参数与有类型结果、实际标签及端口槽直接消费者原证。
- 82 个继承技术门按各自权限、实证和重开条件待证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/303-kernel-ata-queue-depth-tags-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-root-ops-routing232-reviewed-ata-queue-depth-tags233.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/evidence.md
source_versions: 按表列固定提交、初发物与具名原件。每个执行文件均按实发字节独查。
source_ranges: 物理行含行尾，B/LF/CR/TAB 分列。类型值按原序紧凑 UTF-8 JSON 计算 SHA-256 短 12。
author_frozen:
- 124
- 2
- 83
- 209
after_review:
- 126
- 1
- 83
- 210
first_return:
- CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01
---

# 第 233 批 ATA 队列深度、标签与固定内部槽独立裁定

第 233 批 ATA 有界源码模型通过。两图各 130 格和七个原引已复算。R232-01、R232-02 及 D00-232 分别签闭。D233 对两份旧首笔漏登 34 处关联，R233-01 文档退回。审后 126/1/83/210。

技术裁定 PASS_BOUNDED_SOURCE_MODEL。正式裁定 RETURN_DOCUMENTATION。四数依次为已闭文档、开放文档、技术待证及限定 ID 总数。本席核技术与文档，MYOS2-A-X17 负责核验采纳和发表。

## R233-01 首登与独立复现

D233 L332、333 将第 226、227 批的原关联分别指向 D231 L328、329 的 related_original_fields。两组原数据均含以外层 key 和 original.range 配对的描述。D233 L26 的版本表没有 FIRST226、FIRST227。L27 的范围表没有下列 28 个原窗。L343 实记 verified_related_descriptors = 1484，物理行 39/1/0/0 · d8383840fae0。逐项直接解出 1518 个有类型的关联，1484 个原窗引用可在本件范围表查到，另外 34 个关联落在这两份首笔。

原漏项按语义分为授权、所需证据及重开条件 6 处，显式布尔 6 处，直接门字段 10 处，首登人员、原生实例、时刻、配置和认证 12 处。D233 L344 的旧聚合经 D232 L4041 指回 312 个原角色和 730 个显式布尔或零空，其中各有 6 个落在该缺口。106 个旁证与 2 个父节点均逐键核同。

MyOS2:226:U226-01 的发表根 D226 L43 与 MyOS2:227:U227-01 的发表根 D227 L41 均可重开，两个根中的值与首笔核同。每组 17 条关联复用 14 个物理窗。两门继续技术待证。本席于 2026-12-26T11:21:53.568+08:00（上海）将此文档缺口单独首登为 CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01。

| 首笔及原版本登记 | 物理行 | B/LF/CR/TAB · SHA | Git Blob | D233 旧祖根与原键值 SHA |
| --- | --- | --- | --- | --- |
| FIRST226 U226-first-record.json · D232.L103 | 2191 | 55719/2191/0/0 · f87e69af1a46 | 0b2f0e2d837e | D231.L328 36001f8e1d1d |
| FIRST227 U227-first-record.json · D232.L105 | 3834 | 85384/3834/0/0 · 8a17a3dbced3 | 34bbd2345f90 | D231.L329 898a97ef349b |

| 门及 D233 行 | D231 原组内的指针后缀 | 本人首笔实际键 | 物理范围 | 原类型 / 值 SHA | 含尾 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- | --- |
| MyOS2:226:U226-01 D233.L332 | /original_roles/授权/0 | /authorization_needed | FIRST226.L16 | str / fa44c2f605f9 | 111/1/0/0 · 3a3b6ddd6e45 |
| MyOS2:226:U226-01 D233.L332 | /original_roles/所需证据/0 | /evidence_needed | FIRST226.L17-21 | list / 3d464ef8c28b | 679/5/0/0 · 40d5248d5e05 |
| MyOS2:226:U226-01 D233.L332 | /original_roles/重开条件/0 | /reopen_when | FIRST226.L22 | str / 9002e71363af | 193/1/0/0 · c6583c0bceae |
| MyOS2:226:U226-01 D233.L332 | /explicit_boolean_zero_empty/0 | /author_closed | FIRST226.L12 | bool / fcbcf165908d | 26/1/0/0 · 5d9fa6ffbbd3 |
| MyOS2:226:U226-01 D233.L332 | /explicit_boolean_zero_empty/1 | /blocks_bounded_source_model | FIRST226.L13 | bool / fcbcf165908d | 40/1/0/0 · 1c376017ad71 |
| MyOS2:226:U226-01 D233.L332 | /explicit_boolean_zero_empty/2 | /blocks_real_execution_inference | FIRST226.L14 | bool / b5bea41b6c62 | 43/1/0/0 · d15a3b254144 |
| MyOS2:226:U226-01 D233.L332 | /direct_gate_fields/scope | /scope | FIRST226.L15 | str / 2d8a49e5ff3d | 300/1/0/0 · f8c9662c1000 |
| MyOS2:226:U226-01 D233.L332 | /direct_gate_fields/authorization_needed | /authorization_needed | FIRST226.L16 | str / fa44c2f605f9 | 111/1/0/0 · 3a3b6ddd6e45 |
| MyOS2:226:U226-01 D233.L332 | /direct_gate_fields/evidence_needed | /evidence_needed | FIRST226.L17-21 | list / 3d464ef8c28b | 679/5/0/0 · 40d5248d5e05 |
| MyOS2:226:U226-01 D233.L332 | /direct_gate_fields/reopen_when | /reopen_when | FIRST226.L22 | str / 9002e71363af | 193/1/0/0 · c6583c0bceae |
| MyOS2:226:U226-01 D233.L332 | /direct_gate_fields/status | /status | FIRST226.L4 | str / 0246baef5688 | 30/1/0/0 · e5bb4cd04ff6 |
| MyOS2:226:U226-01 D233.L332 | /first_recorded_fields/first_recorded_by | /first_recorded_by | FIRST226.L5 | str / df54acf21769 | 55/1/0/0 · 025dd34e5446 |
| MyOS2:226:U226-01 D233.L332 | /first_recorded_fields/first_recorded_task_id | /first_recorded_task_id | FIRST226.L6 | str / ac76c2b39628 | 68/1/0/0 · 2c17d76ab126 |
| MyOS2:226:U226-01 D233.L332 | /first_recorded_fields/first_recorded_at | /first_recorded_at | FIRST226.L7 | str / f3683d3f8441 | 56/1/0/0 · 49ec97a9915f |
| MyOS2:226:U226-01 D233.L332 | /first_recorded_fields/first_recorded_client | /first_recorded_client | FIRST226.L8 | str / b6e3e7135ae9 | 42/1/0/0 · 4b6cf63e9176 |
| MyOS2:226:U226-01 D233.L332 | /first_recorded_fields/first_recorded_effort | /first_recorded_effort | FIRST226.L9 | str / 9f8bce6a0f46 | 34/1/0/0 · ac56ced912a7 |
| MyOS2:226:U226-01 D233.L332 | /first_recorded_fields/first_recorded_backend | /first_recorded_backend | FIRST226.L10 | str / b34aae2a3a1a | 42/1/0/0 · 40a4ecf79af7 |
| MyOS2:227:U227-01 D233.L333 | /original_roles/授权/0 | /authorization_needed | FIRST227.L16 | str / 4c550bf7af15 | 97/1/0/0 · 9a880a2e4d3f |
| MyOS2:227:U227-01 D233.L333 | /original_roles/所需证据/0 | /evidence_needed | FIRST227.L17-21 | list / f6c0d9393b31 | 561/5/0/0 · 332caac488d6 |
| MyOS2:227:U227-01 D233.L333 | /original_roles/重开条件/0 | /reopen_when | FIRST227.L22 | str / 20b0b0da176c | 171/1/0/0 · cd1d0dd76725 |
| MyOS2:227:U227-01 D233.L333 | /explicit_boolean_zero_empty/0 | /author_closed | FIRST227.L12 | bool / fcbcf165908d | 26/1/0/0 · 5d9fa6ffbbd3 |
| MyOS2:227:U227-01 D233.L333 | /explicit_boolean_zero_empty/1 | /blocks_bounded_source_model | FIRST227.L13 | bool / fcbcf165908d | 40/1/0/0 · 1c376017ad71 |
| MyOS2:227:U227-01 D233.L333 | /explicit_boolean_zero_empty/2 | /blocks_real_execution_inference | FIRST227.L14 | bool / b5bea41b6c62 | 43/1/0/0 · d15a3b254144 |
| MyOS2:227:U227-01 D233.L333 | /direct_gate_fields/scope | /scope | FIRST227.L15 | str / bd677820cb05 | 144/1/0/0 · fdf4ebf110f6 |
| MyOS2:227:U227-01 D233.L333 | /direct_gate_fields/authorization_needed | /authorization_needed | FIRST227.L16 | str / 4c550bf7af15 | 97/1/0/0 · 9a880a2e4d3f |
| MyOS2:227:U227-01 D233.L333 | /direct_gate_fields/evidence_needed | /evidence_needed | FIRST227.L17-21 | list / f6c0d9393b31 | 561/5/0/0 · 332caac488d6 |
| MyOS2:227:U227-01 D233.L333 | /direct_gate_fields/reopen_when | /reopen_when | FIRST227.L22 | str / 20b0b0da176c | 171/1/0/0 · cd1d0dd76725 |
| MyOS2:227:U227-01 D233.L333 | /direct_gate_fields/status | /status | FIRST227.L4 | str / 0246baef5688 | 30/1/0/0 · e5bb4cd04ff6 |
| MyOS2:227:U227-01 D233.L333 | /first_recorded_fields/first_recorded_by | /first_recorded_by | FIRST227.L5 | str / 1b962d41a85c | 55/1/0/0 · 32b960a4be00 |
| MyOS2:227:U227-01 D233.L333 | /first_recorded_fields/first_recorded_task_id | /first_recorded_task_id | FIRST227.L6 | str / 2d7d6572f609 | 68/1/0/0 · 485723a36bd5 |
| MyOS2:227:U227-01 D233.L333 | /first_recorded_fields/first_recorded_at | /first_recorded_at | FIRST227.L7 | str / 682cc8b829b3 | 56/1/0/0 · 1e63afc83296 |
| MyOS2:227:U227-01 D233.L333 | /first_recorded_fields/first_recorded_client | /first_recorded_client | FIRST227.L8 | str / b6e3e7135ae9 | 42/1/0/0 · 4b6cf63e9176 |
| MyOS2:227:U227-01 D233.L333 | /first_recorded_fields/first_recorded_effort | /first_recorded_effort | FIRST227.L9 | str / 9f8bce6a0f46 | 34/1/0/0 · ac56ced912a7 |
| MyOS2:227:U227-01 D233.L333 | /first_recorded_fields/first_recorded_backend | /first_recorded_backend | FIRST227.L10 | str / b34aae2a3a1a | 42/1/0/0 · 40a4ecf79af7 |

判闭条件为按两份实际首笔分别登记版本和 14 个原窗，把 17 处关联逐一连到原类型与值。保留 D233 L332、333、343 和 D231 两个原组，允许原窗去重，逐项核 1484 + 34 = 1518。下次独审分别重开两门原键、原签和行尾，再对 R233-01、D00-233 分别签词。

## 固定执行回读与本席授权

Owner 在 X17 原生轮 01a2afdb-b5a9-7420-8285-46916593c667 授第 231–235 批，核至本席签前后决 0。工作令 §31 实派 MYOS2-LEAD-002-CODEX-REVIEW-233，实例 01a2b054-b787-7681-81ab-3d1056f227a6，gpt-6.2-astra / max，UNATTESTED。作者 MYOS2-LEAD-002-CODEX-EXEC-93，实例 01a2b03f-69ca-7831-80fd-d47814ffd893，gpt-6.2-sol / max，UNATTESTED。唯一协调及发表 MYOS2-A-X17，实例 01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED。

在 54addc3422bf 同一固定发表版重开 303、232 裁定及检查点。执行提交 1887885a9b4a 的唯一父为 96d61c257a5b。逐路径、模式、类型、对象核原 2722 个非树对象保留，增六件，共 2275056 字节，结果 2728 项。每件原稿、执行树、活动及固定 Contents、API Blob 一致，大件的两条 Contents 通道均用原始响应体复验。

| 件 | 仓库内文件名 | 字节 / LF | Git Blob | SHA-256 | 具名尾签所在行 | 上海签时 | 本件来源 / 物理窗 / 类型引用 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M | MANIFEST.md | 129705 / 89 | ccdfb820e5e8 | 260f7fee2355 | 47 | 2026-12-26T11:02:56.528359+08:00 | 60/254/211 |
| T | kernel-ata-queue-depth-tags.md | 94357 / 79 | 6b72839054d5 | 51110d93b1cb | 33 | 2026-12-26T11:02:38.380858+08:00 | 17/225/159 |
| A | facts-and-boundaries.yaml | 72031 / 200 | b3d408232433 | 5a1e91223806 | 34 | 2026-12-26T10:53:31.153884+08:00 | 7/34/0 |
| B | kernel-ata-queue-depth-tags-paths.dot | 80140 / 191 | 545e6d3639c6 | df582814931c | 34 | 2026-12-26T10:53:38.406842+08:00 | 7/34/0 |
| D | deferred-findings.yaml | 1738966 / 500 | 907ed5d9a69c | 1cfc0387a14b | 500 | 2026-12-26T11:02:03.722653+08:00 | 115/4527/4064 |
| E | evidence.md | 159857 / 235 | 789179cf7e62 | ee23435cfc7d | 35 | 2026-12-26T11:02:55.054243+08:00 | 62/301/164 |

各件头的规范署名、UUID、客户端、档位、上海时间及尾签逐件吻合。M 的五份终稿签名已逐源核回。六件和 FIRST233 的版本索引共 170 个别名，登记内 3573 个不同范围、键与值组合经原件复开。R233-01 是登记之外的两份首笔关联。

| 时点 | 上海时间 | PR16 issue / reviews / 行评分页 | PR17 issue / reviews / 行评分页 | 正 / 负 | 直接评论 |
| --- | --- | --- | --- | --- | --- |
| G00 | 2026-12-26T10:50:56+08:00 | 70/0 · 1/0 · 0 | 100/100/100/100/67/0 · 30/0 · 0 | 758/2063 | 199 |
| X17 | 2026-12-26T11:07:33+08:00 | 70/0 · 1/0 · 0 | 100/100/100/100/68/0 · 30/0 · 0 | 759/2062 | 200 |
| author | 2026-12-26T11:09:16+08:00 | 70/0 · 1/0 · 0 | 100/100/100/100/68/0 · 30/0 · 0 | 759/2062 | 200 |

首次 G00 由作者亲取，目标空、发表锁空。两次 G04 均核至空页，旧评论四字段及 PR 正文保持原值，唯一新回执已按 ID 直读。作者本人于 2026-12-26T11:10:27.879520+08:00 签 STOP_WRITING，待主线核验。[作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8083119592)

## ATA 十案与两图

从 ID L39、68–71 和 L560、561、589–590 重算三个 u16 识别字。YT L17 和 UX L24 给出 unsigned short，在本合同的 x86_64 普通值模型中提升为 int。深度结果为 (W75 & 31) + 1，另外两项分别返回 W76 & 256、W78 & 128。各宏对各自的字读取一次，条件真值单列。

TAG L63–64 定出普通标签上界和保留号。TAG L1547–1553 左项为真时短路，左项为假才求右项，再转换为 bool 返回。TAG L762 的数组有 33 个元素。CORE L112–113 读 dev->ap 并形成下标 32 的地址，L115–116 顺序写 qc->ap 与 qc->dev。每个 S 案使用题给的写前值，旧成员和槽对象的值读取均为 0。观察终点在 L117 的重初始化之前。L123 是后继调用位置。TAG L1621、1731–1737 为注释。

| 五个功能源码文件 | 固定版本 | 仓库内路径 | Git Blob / SHA | B/LF/CR/TAB |
| --- | --- | --- | --- | --- |
| ID | a039d9803ade | mykernel/include/linux/drivers/ata.h | 3914125da6b4 / 5a395f378934 | 35708/1117/0/3255 |
| TAG | a039d9803ade | mykernel/include/linux/drivers/libata.h | 5dc4e0c52afc / 6f97920a0ea2 | 72567/2043/0/5463 |
| CORE | a039d9803ade | mykernel/drivers/ata/libata-core.c | 7a887ba536b6 / 024bf7b1c0ed | 14040/514/0/660 |
| YT | a039d9803ade | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f / e169e4f1c4f8 | 906/41/0/79 |
| UX | a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 / 99eec9bd74a3 | 874/38/0/53 |

| 案及入口 | W75/W76/W78（十六进制） | 三个 int | NCQ / sense 真值 | 标签、类别、右项、最终 bool | 按序写回 | 经过边号 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 ITS | 0000/0000/0000 | 1/0/0 | false/false | 0 ordinary 短路 true | &P1.qcmd[32] ap Pold1 → P1。dev Dold1 → D1 | 01 02 03 04 05 09 12 13 |
| V02 IT | 001f/0100/0080 | 32/256/128 | true/true | 31 ordinary 短路 true | — | 01 02 03 04 05 09 |
| V03 ITS | fffe/ffff/ffff | 31/256/128 | true/true | 32 reserved true true | &P3.qcmd[32] ap Pold3 → P3。dev Dold3 → D3 | 01 02 03 04 06 07 10 12 13 |
| V04 IT | 00e0/0001/0001 | 1/0/0 | false/false | 33 outside false false | — | 01 02 03 04 06 08 11 |
| V05 IT | 0010/0000/0080 | 17/0/128 | false/true | 16 ordinary 短路 true | — | 01 02 03 04 05 09 |
| V06 I | ffff/0001/ff7f | 32/0/0 | false/false | — | — | 01 02 03 |
| V07 T | — | — | — | 32 reserved true true | — | 04 06 07 10 |
| V08 TS | — | — | — | 63 outside false false | &P8.qcmd[32] ap Pold8 → P8。dev Dold8 → D8 | 04 06 08 11 12 13 |
| V09 S | — | — | — | — | &P9.qcmd[32] ap Pold9 → P9。dev Dold9 → D9 | 12 13 |
| V10 ITS | ffe0/0100/0000 | 1/256/0 | true/false | 31 ordinary 短路 true | &P10.qcmd[32] ap Pold10 → P10。dev Dold10 → D10 | 01 02 03 04 05 09 12 13 |

A 的逐句正推和 B 的终点倒推分开生成，各自读取固定成品。独审另按源码与十组题值构造路径、入参、取值类型、读写、短路和终点，逐一比对 A 的 130 个 YAML 原格及 B 经两层 JSON 拆解的 130 个真实箭头属性。三入口之间无附加边。V10 深度 1 仍有普通标签 31，V08 标签 63 返回 false，S 仍在 P8 的同一槽写回两个字段。

| 边 | 实际方向 | 候选原行 | A 定义 / B 箭头 | 十案候选 / 非零 / 零 / 次数 |
| --- | --- | --- | --- | --- |
| E01 | identify → depth | ID.L68, ID.L561, YT.L17, UX.L24 | A L36 / B L48 | 10/7/3/7 |
| E02 | identify → ncq_mask | ID.L69, ID.L560, YT.L17, UX.L24 | A L37 / B L59 | 10/7/3/7 |
| E03 | identify → sense_mask | ID.L71, ID.L589-590, YT.L17, UX.L24 | A L38 / B L70 | 10/7/3/7 |
| E04 | tag_input → ordinary_test | TAG.L63-64, TAG.L1552 | A L39 / B L81 | 10/8/2/8 |
| E05 | ordinary_test → ordinary | TAG.L1552 | A L40 / B L92 | 10/4/6/4 |
| E06 | ordinary_test → internal_test | TAG.L1552, TAG.L1547-1549 | A L41 / B L103 | 10/4/6/4 |
| E07 | internal_test → reserved | TAG.L1548, TAG.L64 | A L42 / B L114 | 10/2/8/2 |
| E08 | internal_test → outside | TAG.L1548, TAG.L64 | A L43 / B L125 | 10/2/8/2 |
| E09 | ordinary → valid_true | TAG.L1551-1553 | A L44 / B L136 | 10/4/6/4 |
| E10 | reserved → valid_true | TAG.L1547-1553 | A L45 / B L147 | 10/2/8/2 |
| E11 | outside → valid_false | TAG.L1547-1553 | A L46 / B L158 | 10/2/8/2 |
| E12 | fixed_prefix → reserved_address | CORE.L112-113, TAG.L63-64, TAG.L762, TAG.L934 | A L47 / B L169 | 10/5/5/5 |
| E13 | reserved_address → bindings | CORE.L115-116, TAG.L592-593 | A L48 / B L180 | 10/5/5/5 |

四数依次为候选格、非零格、零格和实际经过次数。每图全量 130/59/71/59，V02、V03、V08 各图合计 39/21/18/21。逐图各读 W75、W76、W78 7 次。标签左项 8 次，右侧比较 4 次，右项真/假各 2 次，最终真/假 6/2。5 次读设备端口、5 次取址、ap 和 dev 各 5 次写入，其余槽写入 0。

| 案 / 边 | A 原格 | B 箭头 / 实际 case 属性行 | 原格类型 / 值 SHA | A 行 / B 行 SHA | 经过 / 终点或零因 |
| --- | --- | --- | --- | --- | --- |
| V02/E01 | A L76 | B L48 / 50 | dict[14] / 7cc017256835 | f459f8b3c330 / d54fb492cd24 | 1 / {"type":"int","value":32} |
| V02/E02 | A L77 | B L59 / 61 | dict[14] / 71b7971d8efe | 985096d2860c / ffb92eba447f | 1 / {"type":"int","value":256} |
| V02/E03 | A L78 | B L70 / 72 | dict[14] / 9ef104aeca53 | 4f86962f8686 / 1ae1eb043a08 | 1 / {"type":"int","value":128} |
| V02/E04 | A L79 | B L81 / 83 | dict[14] / b052904451e6 | e70c4af1c84b / 351daba8c911 | 1 / 中间步 |
| V02/E05 | A L80 | B L92 / 94 | dict[14] / 9f3649db184b | c82b51a0d39c / 01a0f32d72b8 | 1 / 中间步 |
| V02/E06 | A L81 | B L103 / 105 | dict[14] / a10694665d07 | 519b5fe06275 / 30d06eb79d1a | 0 / 左项为真，右项短路 |
| V02/E07 | A L82 | B L114 / 116 | dict[14] / e41762f67f3c | 0b8abeaefb51 / 5cf3b5d527c5 | 0 / 左项为真，右项短路 |
| V02/E08 | A L83 | B L125 / 127 | dict[14] / 3b1350d351d4 | b3c583e73dab / 9f463dec9bbc | 0 / 左项为真，右项短路 |
| V02/E09 | A L84 | B L136 / 138 | dict[14] / 6942cbac47f6 | 2a0a59a69222 / d7a05ee6bacc | 1 / {"type":"bool","value":true} |
| V02/E10 | A L85 | B L147 / 149 | dict[14] / 0732ff6ec97a | b30f4c5fb7b5 / 2f6e254d5ffa | 0 / 左项为真，右项短路 |
| V02/E11 | A L86 | B L158 / 160 | dict[14] / 06d4af7877cd | 2f15082d382e / ad873179fb04 | 0 / 左项为真，右项短路 |
| V02/E12 | A L87 | B L169 / 171 | dict[14] / 6c255464e62c | 7f245b4021d8 / e80ef976da49 | 0 / S 未启用 |
| V02/E13 | A L88 | B L180 / 182 | dict[14] / a0516d6fd193 | 1b1c0f9132a1 / 86c640a795f8 | 0 / S 未启用 |
| V03/E01 | A L90 | B L48 / 51 | dict[14] / 74afb2439dce | 07baea0c1e7c / eeab93fa5368 | 1 / {"type":"int","value":31} |
| V03/E02 | A L91 | B L59 / 62 | dict[14] / 7b6571979c94 | 9f4e4bc2e233 / 8598cfbfc5a1 | 1 / {"type":"int","value":256} |
| V03/E03 | A L92 | B L70 / 73 | dict[14] / 554398753547 | d0d2aa732d78 / 1b7859a11113 | 1 / {"type":"int","value":128} |
| V03/E04 | A L93 | B L81 / 84 | dict[14] / 0d0e49fd30da | ad24e8ea194c / f532eb876714 | 1 / 中间步 |
| V03/E05 | A L94 | B L92 / 95 | dict[14] / e9cd94e5a308 | f5717d2b9f08 / 71bbf35769a6 | 0 / 左项为假 |
| V03/E06 | A L95 | B L103 / 106 | dict[14] / dee8c0d8a625 | 8424a26e2860 / 52473963c80d | 1 / 中间步 |
| V03/E07 | A L96 | B L114 / 117 | dict[14] / 5f96c0071b46 | fb20a108393b / f6d1884a0282 | 1 / 中间步 |
| V03/E08 | A L97 | B L125 / 128 | dict[14] / e3479dc2da76 | 490264ebebf0 / 1a86c4643fa0 | 0 / 内部号相等 |
| V03/E09 | A L98 | B L136 / 139 | dict[14] / 53f07364d305 | 15f3bd04956f / 09b26e12bac9 | 0 / 左项为假 |
| V03/E10 | A L99 | B L147 / 150 | dict[14] / 7bbd134f43c9 | aa47093edd41 / a9d435058a2f | 1 / {"type":"bool","value":true} |
| V03/E11 | A L100 | B L158 / 161 | dict[14] / f62b25f9d384 | 6f2527fbd055 / 882d8ccb0ed4 | 0 / 内部号相等 |
| V03/E12 | A L101 | B L169 / 172 | dict[14] / 96b6846c95bf | 269a2c1a2c34 / 6031c7244f1b | 1 / 中间步 |
| V03/E13 | A L102 | B L180 / 183 | dict[14] / f2469d078280 | 50a0f96f319b / 299e7525a6ea | 1 / {"stops_before":"ata_qc_reinit","slot":32,"written_members":["ap","dev"]} |
| V08/E01 | A L160 | B L48 / 56 | dict[14] / 758e7b6ae35f | d9ea5cb4662a / 24df5a2a17a2 | 0 / I 未启用 |
| V08/E02 | A L161 | B L59 / 67 | dict[14] / 85e5784f781c | e85114828a83 / 83ba4fb75e83 | 0 / I 未启用 |
| V08/E03 | A L162 | B L70 / 78 | dict[14] / 1b8552ec5281 | 4cf7f2187968 / e51bbfbee013 | 0 / I 未启用 |
| V08/E04 | A L163 | B L81 / 89 | dict[14] / 8d504cb855fe | dbebe3b8e552 / 94b7678b6b82 | 1 / 中间步 |
| V08/E05 | A L164 | B L92 / 100 | dict[14] / cb4c7ea6f022 | 77dff4bb62df / 6612a186839e | 0 / 左项为假 |
| V08/E06 | A L165 | B L103 / 111 | dict[14] / a244a745bcb4 | db3f9b11aab2 / 696d346d9642 | 1 / 中间步 |
| V08/E07 | A L166 | B L114 / 122 | dict[14] / f8098220cb93 | 96d61e4bbb51 / a9f876592967 | 0 / 内部号不等 |
| V08/E08 | A L167 | B L125 / 133 | dict[14] / b22517dc91d5 | 8afa4a39e001 / f8d9a35fa8dd | 1 / 中间步 |
| V08/E09 | A L168 | B L136 / 144 | dict[14] / 4b9517e0ba0e | 70028334fdd0 / a03503a58815 | 0 / 左项为假 |
| V08/E10 | A L169 | B L147 / 155 | dict[14] / 96386a1d6db8 | d31363a22a70 / 64b6421160bd | 0 / 内部号不等 |
| V08/E11 | A L170 | B L158 / 166 | dict[14] / 19b37c0f68d2 | 44cfc43c8082 / dfe0d9801961 | 1 / {"type":"bool","value":false} |
| V08/E12 | A L171 | B L169 / 177 | dict[14] / 8e4a411e3669 | 3bbc4e63434c / bfe695c9c95b | 1 / 中间步 |
| V08/E13 | A L172 | B L180 / 188 | dict[14] / dd3b5dd812c7 | 30da2d21ca27 / 0b8bc3a7f39e | 1 / {"stops_before":"ata_qc_reinit","slot":32,"written_members":["ap","dev"]} |

A 样本按 /cells/案/边 取原键，B 样本按实际箭头 id、左侧 case_案 取值，39 对各自与 FIRST233、D233 和后签 T、E、M 样本逐格同源。

## 七个实引与逐件 P6


| 槽 | 符号 | 定义 / 实引 | E 引文起行 | 实引含尾 B/LF/CR/TAB · SHA | 本槽支撑 |
| --- | --- | --- | --- | --- | --- |
| Q01 | ata_id_queue_depth | ID.L561 / ID.L561 | 175 | 72/1/0/2 · 4ec85faaeb8f | 低五位与 0x1f 后加一 |
| Q02 | ata_id_has_ncq | ID.L560 / ID.L560 | 184 | 71/1/0/3 · af484f3ba22e | W76 位 8 保留整数掩码 |
| Q03 | ata_id_has_ncq_autosense | ID.L589-590 / ID.L589-590 | 193 | 84/2/0/6 · e4aad8f377bf | W78 位 7 保留整数掩码 |
| Q04 | ata_tag_internal | TAG.L1547-1549 / TAG.L1548 | 203 | 34/1/0/2 · f4760e01d9f4 | 比较保留号，函数声明给出 bool 返回 |
| Q05 | ata_tag_valid | TAG.L1551-1553 / TAG.L1552 | 212 | 55/1/0/2 · e36aafd7ce6a | 软件上界与短路后继 |
| Q06 | myos_ata_exec_internal | CORE.L110-124 / CORE.L112-113 | 221 | 77/2/0/2 · c7188e3df80a | 读设备端口与固定槽取址 |
| Q07 | myos_ata_exec_internal | CORE.L110-124 / CORE.L115-116 | 231 | 30/2/0/2 · def1d2ab4299 | 按源句顺序写两个指针成员 |

E 实发的七个 VERIFIED 块与各自源码实引逐字相同，保留原缩进和 LF。M、T、A、B、D 各 0/0/0，E 为 7/7/0，全件作者与本席 P6 均 7/7/0。

| 整词 | 历史 lead | 发 232 前 lead | 发 233 lead | 前次 exec | 232 exec | 固定 mykernel |
| --- | --- | --- | --- | --- | --- | --- |
| ata_id_queue_depth | 0/0 | 0/0 | 1/2 | 0/0 | 0/0 | 1/1 |
| ata_id_has_ncq | 0/0 | 0/0 | 1/2 | 0/0 | 0/0 | 1/1 |
| ata_id_has_ncq_autosense | 0/0 | 0/0 | 1/2 | 0/0 | 0/0 | 1/1 |
| ata_tag_valid | 0/0 | 0/0 | 1/4 | 0/0 | 0/0 | 1/3 |
| ata_tag_internal | 0/0 | 0/0 | 1/4 | 0/0 | 0/0 | 1/2 |
| ATA_TAG_INTERNAL | 3/3 | 3/3 | 4/4 | 9/18 | 9/18 | 2/3 |
| ATA_MAX_QUEUE | 0/0 | 0/0 | 1/1 | 0/0 | 0/0 | 1/7 |

顺次固定版 cc53830f3725, eedaccd8a4c3, 54addc3422bf, 93e971b89b89, 96d61c257a5b, a039d9803ade。前五处限定 agent-workspace，末处限定 mykernel。文件数/物理行数逐词复查，源表中的 79 个词与行组合逐一核摘要。当前发令中 303 自引用单列。

| 分支对照 | 版本 / 来源行 | Git Blob / 整件 SHA | 原行 B/LF/CR/TAB · SHA | 本席上海比较时间 |
| --- | --- | --- | --- | --- |
| flags TIME | a039d9803ade mykernel/scripts/options_flags.cmake L41 | 6019436417ad / 67d64e8ae02f | 42/1/0/1 · cbbe2a0a6613 | 2026-12-26T11:20:26.342+08:00 |
| flags DIRECT | 265f8a5a04cd mykernel/scripts/options_flags.cmake L41 | 6019436417ad / 67d64e8ae02f | 42/1/0/1 · cbbe2a0a6613 | 2026-12-26T11:20:26.342+08:00 |
| flags HIST | e8e60cd19540 mykernel/scripts/options_flags.cmake L40 | 69f129d529fe / fb42dce04a4a | 29/1/0/1 · c507a180ec1d | 2026-12-26T11:20:26.342+08:00 |
| panic TIME | a039d9803ade mykernel/debug/panic.c L79 | 2e9d5b195559 / 08104a5fa836 | 32/1/0/1 · fbc05cdd7f27 | 2026-12-26T11:20:26.354+08:00 |
| panic DIRECT | 265f8a5a04cd mykernel/debug/panic.c L79 | 2e9d5b195559 / 08104a5fa836 | 32/1/0/1 · fbc05cdd7f27 | 2026-12-26T11:20:26.354+08:00 |
| panic HIST | e8e60cd19540 mykernel/debug/panic.c L79 | a66882bf491d / 45f2862ffa29 | 36/1/0/1 · 274d8814828a | 2026-12-26T11:20:26.354+08:00 |

对 FLAGS、PANIC 分别从完整 time、直接 master ref 和历史检出 HEAD 取原件。每组 TIME/HIST、DIRECT/HIST 四向均 1/1/0/0，直接 master 与 time 文件字节相同。启动公约 CONV L6、协议 PROTO L22、重试 RETRY L74 分别为 196/1/0/0 · 35a326e1d050, 61/1/0/0 · face5cd8d85d, 289/1/0/0 · 5b7332ae86e9，均与 M 头逐字核同。

## R232-01 的四组原图及具名单签

D232 L4120 的 B 根物理行 74583/1/0/0 · 68c7a6896299。原键与原格沿 D233 L440 的四组回到该行。I232 L91–190 8684/100/0/0 · cde43a596a12，原签 L706，末签 L958。以下旧键取冻结登记，实键从箭头及实际属性左侧提取，值 SHA 对内层对象计算，物理 SHA 对带尾原行计算。补丁仍保留原边 L1/L4、真实箭头 L1_R223/L4_R223 和末级登记索引。

| 原图组 | 三案 | 原图全部 | 原图三样 | 补丁全部 / 三样 | 补后原图 / 三样 |
| --- | --- | --- | --- | --- | --- |
| original_223 | N03/N06/N08 | 72/32/40/32 | 27/12/15/12 | — | — |
| original_224 | C03/C05/C08 | 72/36/36/36 | 27/13/14/13 | — | — |
| original_226 | P02/P04/P05 | 90/54/36/54 | 30/19/11/19 | — | — |
| correction_224_of_223 | N03/N06/N08 | — | — | 16/12/4/12 · 6/5/1/5 | 72/32/40/32 · 27/12/15/12 |

| I232 原行 / 组 | 冻结键 → 实键 | 箭头方向 | 箭头 / 属性行 | 箭头行 / 属性行 SHA | 实际值 SHA / takes | 零因 |
| --- | --- | --- | --- | --- | --- | --- |
| I232.L91 original_223 | L1/case_N03 → L1/N03 | private_fields → private_ready | 57 / 60 | ea1bd085d0ad / bf611ba23a52 | 30ac1bf4fdb8 / 1 | — |
| I232.L92 original_223 | L2/case_N03 → L2/N03 | private_ready → private_preferred | 67 / 70 | 145731bb0570 / 3544ee47c547 | 60702cb8025b / 1 | — |
| I232.L93 original_223 | L3/case_N03 → L3/N03 | private_preferred → private_number | 77 / 80 | e55ed3b89164 / ed7fc3ab6d5b | e3c6117bc8d0 / 1 | — |
| I232.L94 original_223 | L4/case_N03 → L4/N03 | shared_fields → shared_ready | 87 / 90 | 8c4857533ab6 / 4856a4bbfb4f | 898e0d6c99cf / 0 | 私有编号非零，未访问共享 |
| I232.L95 original_223 | L5/case_N03 → L5/N03 | shared_ready → shared_preferred | 97 / 100 | 3feb37fe38d7 / 06b245d34876 | 18d171ab4a39 / 0 | 私有编号非零，未访问共享 |
| I232.L96 original_223 | L6/case_N03 → L6/N03 | shared_preferred → shared_number | 107 / 110 | 66d7ec789042 / 1eb24555c5e5 | 4fc6f04245e9 / 0 | 私有编号非零，未访问共享 |
| I232.L97 original_223 | L7/case_N03 → L7/N03 | private_number → private_collect | 117 / 120 | 89b30d98162c / 93eecd9f424b | 226cd391bdc0 / 1 | — |
| I232.L98 original_223 | L8/case_N03 → L8/N03 | shared_number → shared_collect | 127 / 130 | dfe1fa325c3b / 1dceaae5ba05 | a2ada8f417f2 / 0 | 私有编号非零，未访问共享 |
| I232.L99 original_223 | L9/case_N03 → L9/N03 | shared_ready → no_candidate | 137 / 140 | 3d0e056ecfe7 / a7d1987c5907 | 05b186cfaab6 / 0 | 私有编号非零，未访问共享 |
| I232.L100 original_223 | L1/case_N06 → L1/N06 | private_fields → private_ready | 57 / 63 | ea1bd085d0ad / 102b561a98aa | 15647eda4b0a / 1 | — |
| I232.L101 original_223 | L2/case_N06 → L2/N06 | private_ready → private_preferred | 67 / 73 | 145731bb0570 / ade95bf9b48f | 8c72ef88eafe / 0 | 私有首字为零 |
| I232.L102 original_223 | L3/case_N06 → L3/N06 | private_preferred → private_number | 77 / 83 | e55ed3b89164 / c84e22e5ee80 | 01999635fb9f / 0 | 私有首字为零 |
| I232.L103 original_223 | L4/case_N06 → L4/N06 | shared_fields → shared_ready | 87 / 93 | 8c4857533ab6 / 07a03aac3e69 | 0c33828db57d / 1 | — |
| I232.L104 original_223 | L5/case_N06 → L5/N06 | shared_ready → shared_preferred | 97 / 103 | 3feb37fe38d7 / 13e406a55e51 | e2aaae1b6b57 / 1 | — |
| I232.L105 original_223 | L6/case_N06 → L6/N06 | shared_preferred → shared_number | 107 / 113 | 66d7ec789042 / 5cbbe68bf854 | 7c4bf0f75872 / 1 | — |
| I232.L106 original_223 | L7/case_N06 → L7/N06 | private_number → private_collect | 117 / 123 | 89b30d98162c / 7c3ccaf3cfa7 | 6c569ddc6fa0 / 0 | 私有首字为零 |
| I232.L107 original_223 | L8/case_N06 → L8/N06 | shared_number → shared_collect | 127 / 133 | dfe1fa325c3b / c60bf3cf281e | a79b8b3ece38 / 1 | — |
| I232.L108 original_223 | L9/case_N06 → L9/N06 | shared_ready → no_candidate | 137 / 143 | 3d0e056ecfe7 / 2e72d2e61388 | 68d4ec854a9c / 0 | 共享编号非零，走共享收集 |
| I232.L109 original_223 | L1/case_N08 → L1/N08 | private_fields → private_ready | 57 / 65 | ea1bd085d0ad / 0535de6431a7 | 3901630ab917 / 1 | — |
| I232.L110 original_223 | L2/case_N08 → L2/N08 | private_ready → private_preferred | 67 / 75 | 145731bb0570 / 3f4ea0619329 | 8b17b42d4753 / 0 | 私有首字为零 |
| I232.L111 original_223 | L3/case_N08 → L3/N08 | private_preferred → private_number | 77 / 85 | e55ed3b89164 / aed22f8b5907 | 5b03709b904c / 0 | 私有首字为零 |
| I232.L112 original_223 | L4/case_N08 → L4/N08 | shared_fields → shared_ready | 87 / 95 | 8c4857533ab6 / a63e703b7740 | dcf3da737c1d / 1 | — |
| I232.L113 original_223 | L5/case_N08 → L5/N08 | shared_ready → shared_preferred | 97 / 105 | 3feb37fe38d7 / ab2144cddf37 | 0b13e460ee05 / 0 | 共享首字为零 |
| I232.L114 original_223 | L6/case_N08 → L6/N08 | shared_preferred → shared_number | 107 / 115 | 66d7ec789042 / 8c9655ce2ef6 | 99c677b1423a / 0 | 共享首字为零 |
| I232.L115 original_223 | L7/case_N08 → L7/N08 | private_number → private_collect | 117 / 125 | 89b30d98162c / f7f8c0e9f68a | cc0e0b3f5e9f / 0 | 私有首字为零 |
| I232.L116 original_223 | L8/case_N08 → L8/N08 | shared_number → shared_collect | 127 / 135 | dfe1fa325c3b / ccc9f9d34954 | 63e8ad680ac5 / 0 | 共享首字为零 |
| I232.L117 original_223 | L9/case_N08 → L9/N08 | shared_ready → no_candidate | 137 / 145 | 3d0e056ecfe7 / 9ecffe9b8af8 | e3ea822f50d2 / 1 | — |
| I232.L118 original_224 | E1/case_C03 → E1/C03 | fresh_input → fresh_low | 58 / 61 | b64c11e230b7 / ba75cd5bf936 | aa593937621f / 1 | — |
| I232.L119 original_224 | E2/case_C03 → E2/C03 | fresh_low → fresh_high | 68 / 71 | 36564b1f465c / 166c4cff732d | fb709a830dc0 / 1 | — |
| I232.L120 original_224 | E3/case_C03 → E3/C03 | fresh_high → ready | 78 / 81 | 287d4ee901db / 6e9c75306464 | 32ec18012cfb / 1 | — |
| I232.L121 original_224 | E4/case_C03 → E4/C03 | update_input → updated_size | 88 / 91 | d1ca0af38ac6 / 9cb1ef4c2860 | 57d9fb24a9d0 / 0 | F 未走 W 的候选关系 |
| I232.L122 original_224 | E5/case_C03 → E5/C03 | updated_size → updated_low | 98 / 101 | 84e73b90ed4c / 795d3595612a | 545cbac9da01 / 0 | F 未走 W 的候选关系 |
| I232.L123 original_224 | E6/case_C03 → E6/C03 | updated_low → ready | 108 / 111 | 3378328d3acc / 1141f067a422 | 6f7030feecb9 / 0 | F 未走 W 的候选关系 |
| I232.L124 original_224 | E7/case_C03 → E7/C03 | existing_input → ready | 118 / 121 | 741333ba00bd / 4aa9f5698e53 | 816102b87cd4 / 0 | F 未走 R 的候选关系 |
| I232.L125 original_224 | E8/case_C03 → E8/C03 | ready → two_words | 128 / 131 | 61c31e512733 / a72697262e31 | 0654f049b665 / 1 | — |
| I232.L126 original_224 | E9/case_C03 → E9/C03 | two_words → first_cluster | 138 / 141 | 0e8a445d8d1c / 369462b713ee | 7e293ed45637 / 1 | — |
| I232.L127 original_224 | E1/case_C05 → E1/C05 | fresh_input → fresh_low | 58 / 63 | b64c11e230b7 / 31726a4fcab6 | 11dccfa5253b / 0 | W 未走 F 的候选关系 |
| I232.L128 original_224 | E2/case_C05 → E2/C05 | fresh_low → fresh_high | 68 / 73 | 36564b1f465c / 3c7ea9817c09 | 3b0cce9eeab5 / 0 | W 未走 F 的候选关系 |
| I232.L129 original_224 | E3/case_C05 → E3/C05 | fresh_high → ready | 78 / 83 | 287d4ee901db / af0433639a37 | 036d6f8aabb7 / 0 | W 未走 F 的候选关系 |
| I232.L130 original_224 | E4/case_C05 → E4/C05 | update_input → updated_size | 88 / 93 | d1ca0af38ac6 / cce7f4e889d9 | 5050bd50ac7d / 1 | — |
| I232.L131 original_224 | E5/case_C05 → E5/C05 | updated_size → updated_low | 98 / 103 | 84e73b90ed4c / d59d472129e2 | c381a188c3c3 / 1 | — |
| I232.L132 original_224 | E6/case_C05 → E6/C05 | updated_low → ready | 108 / 113 | 3378328d3acc / c32640a6fde3 | 2ddd4890eb05 / 1 | — |
| I232.L133 original_224 | E7/case_C05 → E7/C05 | existing_input → ready | 118 / 123 | 741333ba00bd / 82f8aa5afcf8 | c30f0a41645e / 0 | W 未走 R 的候选关系 |
| I232.L134 original_224 | E8/case_C05 → E8/C05 | ready → two_words | 128 / 133 | 61c31e512733 / e7e392018357 | c82d47ed8311 / 1 | — |
| I232.L135 original_224 | E9/case_C05 → E9/C05 | two_words → first_cluster | 138 / 143 | 0e8a445d8d1c / 3f5bf2d53153 | b434ffcfa2dc / 1 | — |
| I232.L136 original_224 | E1/case_C08 → E1/C08 | fresh_input → fresh_low | 58 / 66 | b64c11e230b7 / 3a8d20b29ab7 | 308438ae5e41 / 0 | R 未走 F 的候选关系 |
| I232.L137 original_224 | E2/case_C08 → E2/C08 | fresh_low → fresh_high | 68 / 76 | 36564b1f465c / ba3680a682b5 | 82856b1d8e17 / 0 | R 未走 F 的候选关系 |
| I232.L138 original_224 | E3/case_C08 → E3/C08 | fresh_high → ready | 78 / 86 | 287d4ee901db / 0e194bedbf59 | a006202d6c85 / 0 | R 未走 F 的候选关系 |
| I232.L139 original_224 | E4/case_C08 → E4/C08 | update_input → updated_size | 88 / 96 | d1ca0af38ac6 / 2e3c5190a8ca | 6231fd4360cc / 0 | R 未走 W 的候选关系 |
| I232.L140 original_224 | E5/case_C08 → E5/C08 | updated_size → updated_low | 98 / 106 | 84e73b90ed4c / 21241b1a15de | 89310c2d1b87 / 0 | R 未走 W 的候选关系 |
| I232.L141 original_224 | E6/case_C08 → E6/C08 | updated_low → ready | 108 / 116 | 3378328d3acc / d58f3d0aa5ed | 26b18ac000c0 / 0 | R 未走 W 的候选关系 |
| I232.L142 original_224 | E7/case_C08 → E7/C08 | existing_input → ready | 118 / 126 | 741333ba00bd / 77cf09a04406 | 23ab44d2d091 / 1 | — |
| I232.L143 original_224 | E8/case_C08 → E8/C08 | ready → two_words | 128 / 136 | 61c31e512733 / 42ffc6d68e9a | e8a7ea669d6f / 1 | — |
| I232.L144 original_224 | E9/case_C08 → E9/C08 | two_words → first_cluster | 138 / 146 | 0e8a445d8d1c / f5101116cb1e | 71d60107922e / 1 | — |
| I232.L175 correction_224_of_223 | L1_R223/case_N01 → L1_R223/N01 | private_fields → private_ready | 154 / 155 | 900f1d0783d9 / 9d451e777748 | 0b0d93ca449b / 1 | — |
| I232.L176 correction_224_of_223 | L4_R223/case_N01 → L4_R223/N01 | shared_fields → shared_ready | 164 / 165 | b64faf6545c0 / 1fdb4197ac2f | da0d3099d875 / 1 | — |
| I232.L177 correction_224_of_223 | L1_R223/case_N02 → L1_R223/N02 | private_fields → private_ready | 154 / 156 | 900f1d0783d9 / fcb3256d75db | a2ef06f20181 / 1 | — |
| I232.L178 correction_224_of_223 | L4_R223/case_N02 → L4_R223/N02 | shared_fields → shared_ready | 164 / 166 | b64faf6545c0 / 7b8fabe7adf0 | 73f41e142d51 / 0 | 私有编号非零，未访问共享 |
| I232.L179 correction_224_of_223 | L1_R223/case_N03 → L1_R223/N03 | private_fields → private_ready | 154 / 157 | 900f1d0783d9 / 1c4f8453015a | a9356edbdb2b / 1 | — |
| I232.L180 correction_224_of_223 | L4_R223/case_N03 → L4_R223/N03 | shared_fields → shared_ready | 164 / 167 | b64faf6545c0 / 143bc57b9258 | a2882fa74d35 / 0 | 私有编号非零，未访问共享 |
| I232.L181 correction_224_of_223 | L1_R223/case_N04 → L1_R223/N04 | private_fields → private_ready | 154 / 158 | 900f1d0783d9 / 0e122272963f | 892af1bdfbef / 1 | — |
| I232.L182 correction_224_of_223 | L4_R223/case_N04 → L4_R223/N04 | shared_fields → shared_ready | 164 / 168 | b64faf6545c0 / 137c4c5c79a3 | 4ef8b3ee814a / 0 | 私有编号非零，未访问共享 |
| I232.L183 correction_224_of_223 | L1_R223/case_N05 → L1_R223/N05 | private_fields → private_ready | 154 / 159 | 900f1d0783d9 / ca3df485921d | ba82d30d5610 / 1 | — |
| I232.L184 correction_224_of_223 | L4_R223/case_N05 → L4_R223/N05 | shared_fields → shared_ready | 164 / 169 | b64faf6545c0 / 3f8071d07ed8 | 1ee434d2ddcd / 0 | 私有编号非零，未访问共享 |
| I232.L185 correction_224_of_223 | L1_R223/case_N06 → L1_R223/N06 | private_fields → private_ready | 154 / 160 | 900f1d0783d9 / 443d012ad57c | d8914e1e83ad / 1 | — |
| I232.L186 correction_224_of_223 | L4_R223/case_N06 → L4_R223/N06 | shared_fields → shared_ready | 164 / 170 | b64faf6545c0 / 3aaeac650b19 | 79875088cfab / 1 | — |
| I232.L187 correction_224_of_223 | L1_R223/case_N07 → L1_R223/N07 | private_fields → private_ready | 154 / 161 | 900f1d0783d9 / 68cefc4eeb65 | bb3efc865649 / 1 | — |
| I232.L188 correction_224_of_223 | L4_R223/case_N07 → L4_R223/N07 | shared_fields → shared_ready | 164 / 171 | b64faf6545c0 / 46df7004ccf5 | 9f012299ce54 / 1 | — |
| I232.L189 correction_224_of_223 | L1_R223/case_N08 → L1_R223/N08 | private_fields → private_ready | 154 / 162 | 900f1d0783d9 / 46808422e045 | 416fb7b12d60 / 1 | — |
| I232.L190 correction_224_of_223 | L4_R223/case_N08 → L4_R223/N08 | shared_fields → shared_ready | 164 / 172 | b64faf6545c0 / b58a44471915 | 7dab92a842dd / 1 | — |
| I232.L145 original_226 | E1/case_P02 → E1/P02 | snapshot → idle | 52 / 54 | bc4524462c4d / 29f1e2a84891 | 4ba8d12d3f04 / 1 | — |
| I232.L146 original_226 | E2/case_P02 → E2/P02 | idle → surplus_done | 63 / 65 | 149b80dbf064 / 58ba3994d13b | 26d57822c3bc / 1 | — |
| I232.L147 original_226 | E3/case_P02 → E3/P02 | idle → ratio | 74 / 76 | a040475e9d97 / f08e44efa238 | 2ed80b8df6f4 / 0 | I ≤ 2，未求值右操作数 |
| I232.L148 original_226 | E4/case_P02 → E4/P02 | ratio → surplus_done | 85 / 87 | 2a1129ab2b55 / 9adbbd41e4b0 | 68a386d961cc / 0 | 比例守卫短路或比较为假 |
| I232.L149 original_226 | E5/case_P02 → E5/P02 | ratio → surplus_done | 96 / 98 | 7b57b02a7a07 / cf004779af44 | fc185540a787 / 0 | 比例守卫短路或比较为真 |
| I232.L150 original_226 | E6/case_P02 → E6/P02 | surplus_done → demand | 107 / 109 | 75569a771c23 / bd5002787a87 | 7a232b474b2c / 1 | — |
| I232.L151 original_226 | E7/case_P02 → E7/P02 | demand → create_done | 118 / 120 | 9a2a2e584d2f / 1964909be047 | c786bd62a036 / 0 | need_more_worker 为真 |
| I232.L152 original_226 | E8/case_P02 → E8/P02 | demand → availability | 129 / 131 | 2bbbb603b8f8 / 2e73aca9b049 | 12db6e45ffe4 / 1 | — |
| I232.L153 original_226 | E9/case_P02 → E9/P02 | availability → create_done | 140 / 142 | 77b0cdbc88ba / 3c2ca75d3b3d | a77ca83079e9 / 1 | — |
| I232.L154 original_226 | E10/case_P02 → E10/P02 | create_done → observed | 151 / 153 | 60b0d9076baa / e531f1b4351a | b2bc1bcccd36 / 1 | — |
| I232.L155 original_226 | E1/case_P04 → E1/P04 | snapshot → idle | 52 / 56 | bc4524462c4d / aa0ced09efde | 5b0cfc6945a1 / 1 | — |
| I232.L156 original_226 | E2/case_P04 → E2/P04 | idle → surplus_done | 63 / 67 | 149b80dbf064 / 755fa0a8da8e | 374da56838d3 / 0 | I > 2 |
| I232.L157 original_226 | E3/case_P04 → E3/P04 | idle → ratio | 74 / 78 | a040475e9d97 / fa80095d81de | a6a64f9cc064 / 1 | — |
| I232.L158 original_226 | E4/case_P04 → E4/P04 | ratio → surplus_done | 85 / 89 | 2a1129ab2b55 / a02c578d55d0 | d2f716d4fe86 / 1 | — |
| I232.L159 original_226 | E5/case_P04 → E5/P04 | ratio → surplus_done | 96 / 100 | 7b57b02a7a07 / 68fc2ece65c1 | 6cf1f67675a4 / 0 | 比例守卫短路或比较为真 |
| I232.L160 original_226 | E6/case_P04 → E6/P04 | surplus_done → demand | 107 / 111 | 75569a771c23 / 4f36673040f5 | 7a232b474b2c / 1 | — |
| I232.L161 original_226 | E7/case_P04 → E7/P04 | demand → create_done | 118 / 122 | 9a2a2e584d2f / 055e3e0c379e | c786bd62a036 / 0 | need_more_worker 为真 |
| I232.L162 original_226 | E8/case_P04 → E8/P04 | demand → availability | 129 / 133 | 2bbbb603b8f8 / b06fbd6d0ac2 | cf4f3108fb2f / 1 | — |
| I232.L163 original_226 | E9/case_P04 → E9/P04 | availability → create_done | 140 / 144 | 77b0cdbc88ba / e2a69c581ec5 | c08cc776f4d3 / 1 | — |
| I232.L164 original_226 | E10/case_P04 → E10/P04 | create_done → observed | 151 / 155 | 60b0d9076baa / b48e91406fd5 | b2bc1bcccd36 / 1 | — |
| I232.L165 original_226 | E1/case_P05 → E1/P05 | snapshot → idle | 52 / 57 | bc4524462c4d / 627e0f3c80f9 | 82f1becb09f7 / 1 | — |
| I232.L166 original_226 | E2/case_P05 → E2/P05 | idle → surplus_done | 63 / 68 | 149b80dbf064 / 62f9a1f04fc5 | 374da56838d3 / 0 | I > 2 |
| I232.L167 original_226 | E3/case_P05 → E3/P05 | idle → ratio | 74 / 79 | a040475e9d97 / f95cb7410ddf | cdecf7b446f0 / 1 | — |
| I232.L168 original_226 | E4/case_P05 → E4/P05 | ratio → surplus_done | 85 / 90 | 2a1129ab2b55 / e9c182b3d42c | 9a6ac8ddf38c / 0 | 比例守卫短路或比较为假 |
| I232.L169 original_226 | E5/case_P05 → E5/P05 | ratio → surplus_done | 96 / 101 | 7b57b02a7a07 / b50036c35e36 | 7bfc712ef89b / 1 | — |
| I232.L170 original_226 | E6/case_P05 → E6/P05 | surplus_done → demand | 107 / 112 | 75569a771c23 / b84fdb10cb59 | 8ac9844938e5 / 1 | — |
| I232.L171 original_226 | E7/case_P05 → E7/P05 | demand → create_done | 118 / 123 | 9a2a2e584d2f / 3d7452dfade8 | 7297f4cfaf43 / 1 | — |
| I232.L172 original_226 | E8/case_P05 → E8/P05 | demand → availability | 129 / 134 | 2bbbb603b8f8 / 8402dcc850b3 | abdcf536d3ee / 0 | need_more_worker 为假，未调用空闲检查 |
| I232.L173 original_226 | E9/case_P05 → E9/P05 | availability → create_done | 140 / 145 | 77b0cdbc88ba / b52fec75152e | c80bdc787303 / 0 | need_more_worker 为假，未调用空闲检查 |
| I232.L174 original_226 | E10/case_P05 → E10/P05 | create_done → observed | 151 / 156 | 60b0d9076baa / bbf3f46d61bd | de1ed5cc0812 / 1 | — |

三份 B 初发对象依次为 B223 f87b6085b1a0、B224 1031eea0aeac、B226 24f58445072b。27 + 27 + 16 + 30 = 100 条映射对应原始 100 个不同的 I232 行。D233 L440 每格旧来源、原值、实键、真实方向、遍历和零因核同。后签 T/E/M 各以 D233 已签补正组连回所用 4 个固定 DOT 窗。R232-01 单独签闭。

## R232-02 与 D00-232 两个独立签词

C302 固定于 eedaccd8a4c3。授权实质句 L431 含尾 280/1/0/0 · d5f2a330a267。原 L431–433 844/3/0/0 · 22437da444a2。L432 为空行，L433 单列 563/1/0/0 · 640b5f99f113。D233 L446–449 分别登记其用途和原授权句。

| 232 冻结件 | 真实消费键 | 原始物理范围 | 类型 / 值 SHA | 含尾行窗 SHA |
| --- | --- | --- | --- | --- |
| FIRST232 | /related_prior_scope | FIRST232.L23-97 | dict / ea540bdfbcd4 | 407b5083f05a |
| FIRST232 | /related_prior_scope/source | FIRST232.L96 | str / 35095a687cc4 | 0d1ba2705619 |
| FIRST232 | /source_ranges/C302.L431-433 | FIRST232.L32295-32310 | dict / b2c19fee11e0 | 6b39715a604c |
| FIRST232 | /source_ranges/C302.L431-433/sha256_short12 | FIRST232.L32305 | str / b842531b2f93 | 9c4bf1da1b9b |
| D232 | /new_technical_gap | D232.L39 | dict / b5d39ecf57b4 | b68a07fa1147 |
| D232 | /new_technical_gap/related_prior_scope/source | D232.L39 | str / 35095a687cc4 | b68a07fa1147 |
| D232 | /new_technical_first_original/fields/related_prior_scope | D232.L40 | dict / 04ab628fc881 | 9bfb18d95ee8 |
| D232 | /source_ranges/C302.L431-433 | D232.L3562 | dict / 1d731731c493 | 272c8e3dddf5 |
| D232 | /source_ranges/C302.L431-433/sha256_short12 | D232.L3562 | str / b842531b2f93 | 272c8e3dddf5 |
| D232 | /prior_scope_comparison/authorized_scope | D232.L4139 | str / 35095a687cc4 | 2ee64c35d26c |

FIRST232 与 D232 两份三行窗记录的 uses 各按原值查证。D232 L40 的投影回到 FIRST232 L23–97，D232 L4139 保有宽窗。D233 L450 将两件关联并列，T/E/M 各按自己的 D233 补正键回到真实用处，另核 I232 L194–205、707 与具名末签。R232-02 单独签闭。

D00-232 单独签闭。I232 L709 的前次汇总为开放，D233 L454–459 的作者状态为待独审。经 R232-01、R232-02 两个独立签闭后，D00-232 于本审具名关闭。U232-01 的 20 字段及七项首签另查，继续等待指定构建与同次 PCI 根表、两槽身份、所选成员、实际六参、实返值及直接消费者原证。

## 初发技术门、历史图与签词

第 223–232 批逐一读取原 A 的 YAML 格和原 B 的物理箭头、实际属性，复算每一图的全部和三样，含 224 补丁及合成 223。B225 使用 DOT 的 id，B227–B232 按实际 case_ 属性读取。

| 原批 | A 窗 / 原行 SHA | B 窗 / 原行 SHA | 抽样 | 每图全部 / 三样 |
| --- | --- | --- | --- | --- |
| 223 | A223.L48-126 / d86f97f6a5ad | B223.L57-145 / c9ff5a3e23fa | N03/N06/N08 | 72/32/40/32 · 27/12/15/12 |
| 224 | A224.L50-128 / 56d37c177e4b | B224.L58-146 / 1e1c6911f992 | C03/C05/C08 | 72/36/36/36 · 27/13/14/13 |
| 225 | A225.L45-123 / 54d0b343006f | B225.L44-132 / 829ada72ed37 | S02/S05/S08 | 72/30/42/30 · 27/11/16/11 |
| 226 | A226.L55-152 / 68fc91667d4b | B226.L52-160 / fe2145bdf024 | P02/P04/P05 | 90/54/36/54 · 30/19/11/19 |
| 227 | A227.L61-187 / 062c80164c8b | B227.L52-186 / 1f4970f19188 | V02/V04/V06 | 120/54/66/81 · 45/25/20/44 |
| 228 | A228.L66-152 / f4ddb727ed82 | B228.L52-141 / e6571adaf476 | V02/V03/V06 | 80/61/19/61 · 30/23/7/23 |
| 229 | A229.L71-199 / 32b41c81618f | B229.L65-207 / 4511a9d1409b | V01/V02/V03 | 120/95/25/125 · 36/29/7/39 |
| 230 | A230.L55-233 / 6cbc25edd492 | B230.L39-220 / 5797ef285347 | V01/V03/V05 | 168/74/94/81 · 42/19/23/22 |
| 231 | A231.L58-186 / 89f72fdff0e0 | B231.L59-190 / d75858b36b36 | V04/V06/V10 | 120/75/45/75 · 36/23/13/23 |
| 232 | A232.L53-211 / 2d9617a111a0 | B232.L38-202 / 1ec613787eeb | V04/V07/V08 | 150/60/90/60 · 45/20/25/20 |
| A224 修 223 | A224.L132-154 / fd360627b49d | — | N03/N06/N08 | 16/12/4/12 · 6/5/1/5，合成 72/32/40/32 · 27/12/15/12 |
| B224 修 223 | — | B224.L154-172 / cbf73d19b242 | N03/N06/N08 | 16/12/4/12 · 6/5/1/5，合成 72/32/40/32 · 27/12/15/12 |

R231-01 的三份原窗及当时漏掉的五格逐项回到实物。D232 L32/33 留作者当时状态，I232 L330–350、L704 和 L709 保留 R231-01、D00-231 的独审关闭。本席维持原签。

| 原图、案 / 边 | 实格 | 类型值 SHA |
| --- | --- | --- |
| A226 P09/E10 | A226.L152 | cc67e3904f1d |
| A227 V01/E01 | A227.L61 | c093c456561c |
| A227 V01/E02 | A227.L62 | 214283e91e18 |
| A227 V01/E03 | A227.L63 | b3e3cc405172 |
| A228 V08/E10 | A228.L152 | 233000f7aa34 |

208 条前签来自 I232 L500–707，与 AD232 L586–793 同字节。I232 嵌入 AD232 唯一偏移 3888 字节，外层 L87–1044。独审原件 110487 字节、958 LF、SHA 2c769b4ee5fa。前 205 条开 D232 冻结行，其中前 203 条再开 D231、I230、AD230。232 的独审末签与外层 L1044 均为 15873018067c。

82 个继承技术门来自 59 份初发件，共 1028 个有序根字段。逐门对原类型、权限、实证缺口、阻断、重开、父子和值顺序复核。首 55 件的 448 项关联具名字段已逐一查回。D229–232 十项文件头和七项尾签分开核查。D230 L384 的 D229 两个原签经 D231 L42 对原尾签与时刻复核。

| 初发原件 | 固定提交 | 路径（结果子目录） | Git Blob / SHA | 原签字段 / 门数 | 晚期尾签及上海时间 |
| --- | --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | kernel-packed-bcd-174/deferred-findings.yaml | c81b9a45724b / 398b6196d06c | 5 / 2 | 按初发分字段 |
| OD175 | 3221fd6694e9 | kernel-rtc-calendar-fields-175/deferred-findings.yaml | a66a6c581707 / 5ecce74e398f | 6 / 2 | 按初发分字段 |
| OD176 | bebc77514916 | kernel-wide-product-scaling-176/deferred-findings.yaml | 77c1375c5c4a / 28dcd06f772c | 6 / 2 | 按初发分字段 |
| OD177 | b96fa017a84c | kernel-integer-rounding-177/deferred-findings.yaml | 49c4f06742a6 / f79eb0bea32a | 6 / 2 | 按初发分字段 |
| OD178 | 44222d7c168a | kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | c55110b0bba0 / e3422e41eb11 | 6 / 4 | 按初发分字段 |
| OD179 | 6ffe327fdab7 | kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 0366cee79d7c / 1aa7483a310e | 9 / 2 | 按初发分字段 |
| OD180 | 341c0ed276d6 | kernel-elf-info-fields-180/deferred-findings.yaml | 441fb44a45b7 / f493b3e6e9e5 | 9 / 2 | 按初发分字段 |
| OD181 | f604678d9ef1 | kernel-device-number-fields-181/deferred-findings.yaml | 3dc3a8a1770b / aa103613d1de | 9 / 2 | 按初发分字段 |
| OD182 | 792c5000c8c5 | kernel-pci-class-dispatch-182/deferred-findings.yaml | e4507e5d6c53 / cc9d65f15dd7 | 9 / 2 | 按初发分字段 |
| OD183 | e6afac9fce0a | kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e9a32ec83af6 / f90cf6343285 | 9 / 2 | 按初发分字段 |
| OD184 | 2c5f2b3a0c4c | kernel-tty-positioned-output-184/deferred-findings.yaml | 54639bb4ce70 / ecb6348da76a | 9 / 3 | 按初发分字段 |
| OD185 | 3e453ef865ee | kernel-errno-name-lookup-185/deferred-findings.yaml | b0868cf01fcd / ac18921c7d91 | 9 / 2 | 按初发分字段 |
| OD186 | a920ec4d1014 | kernel-bitmap-complement-186/deferred-findings.yaml | 56094b21993c / f10fc78cfaee | 9 / 3 | 按初发分字段 |
| OD187 | c7ec472fb901 | kernel-fat-alias-checksum-187/deferred-findings.yaml | 9e1ff679245e / ccc0bdf06a36 | 9 / 2 | 按初发分字段 |
| OD188 | 40460128d004 | kernel-ata-identify-capacity-188/deferred-findings.yaml | a7234c53395b / 40c213b784e2 | 9 / 2 | 按初发分字段 |
| OD189 | e8a607809191 | kernel-ata-disk-naming-189/deferred-findings.yaml | cbf9e9cb4833 / 9a332a0f31e3 | 9 / 2 | 按初发分字段 |
| OD190 | 06c13a4e7176 | kernel-ata-sector-geometry-190/deferred-findings.yaml | d96df92b3c61 / 4c0e6b702b99 | 9 / 2 | 按初发分字段 |
| OD191 | bca848e9ff22 | kernel-ata-multiple-count-191/deferred-findings.yaml | d4d815625f1d / e15fc8599a69 | 9 / 2 | 按初发分字段 |
| OD192 | 5d728b2a17cd | kernel-ata-taskfile-address-192/deferred-findings.yaml | 58841c9fb573 / b01ced01cebc | 9 / 2 | 按初发分字段 |
| OD193 | 6d5a42f56122 | kernel-ata-flush-capability-193/deferred-findings.yaml | f88a0a4333ba / 63c4238d7a8d | 9 / 1 | 按初发分字段 |
| OD194 | 1c334a46913b | kernel-ata-protocol-classification-194/deferred-findings.yaml | f7244bcd63b3 / e1bf4828b866 | 9 / 1 | 按初发分字段 |
| OD195 | 5609a30d6b6b | kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | cf9118a9a75f / 920039973601 | 9 / 1 | 按初发分字段 |
| OD196 | c1f4a50dcee0 | kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 6a73a3eb70f8 / b2bebf2b1a83 | 9 / 1 | 按初发分字段 |
| OD197 | cc6afad68774 | kernel-ata-sct-capabilities-197/deferred-findings.yaml | 76c29ce79ada / 0a54c8e9ff91 | 9 / 1 | 按初发分字段 |
| OD198 | b726e21576be | kernel-ata-status-returns-198/deferred-findings.yaml | 2e987252e037 / fea5f53d413e | 9 / 1 | 按初发分字段 |
| OD199 | e0e958f2f59d | kernel-ata-cache-settings-199/deferred-findings.yaml | 7ec8b1f35322 / 638b82133d74 | 9 / 1 | 按初发分字段 |
| OD200 | 1e3cea1b4afd | kernel-byte-case-mapping-200/deferred-findings.yaml | beebd5fe6c80 / 6668aecdfb02 | 9 / 1 | 按初发分字段 |
| OD201 | 98129d5da5ed | kernel-count-page-orders-201/deferred-findings.yaml | 3275c3664b30 / 54578677248f | 9 / 1 | 按初发分字段 |
| OD202 | 477102a8ac40 | kernel-cpu-identity-fields-202/deferred-findings.yaml | 92c677039d6b / 2c80d3477f0d | 9 / 1 | 按初发分字段 |
| OD203 | a057d8d960e4 | kernel-cpu-cache-geometry-203/deferred-findings.yaml | c5be26050255 / 24636fd04f4a | 9 / 1 | 按初发分字段 |
| OD204 | 37f4f7283f87 | kernel-cpu-capability-words-204/deferred-findings.yaml | 0c80e8b70623 / 0ac02c128bf1 | 9 / 1 | 按初发分字段 |
| OD205 | 8a36a195b4bd | kernel-dentry-type-state-205/deferred-findings.yaml | 5c86e7df9055 / 617f39ab4f3c | 9 / 1 | 按初发分字段 |
| OD206 | f0a53e9be8cc | kernel-fs-type-registry-206/deferred-findings.yaml | 82d096df3a93 / 18777c307309 | 9 / 1 | 按初发分字段 |
| OD207 | b95a7b943914 | kernel-superblock-statfs-207/deferred-findings.yaml | 52d13a9cc2a1 / 1e38ed4e0226 | 9 / 1 | 按初发分字段 |
| OD208 | 00c3e397cfe8 | kernel-tmpfs-inode-creation-208/deferred-findings.yaml | b57b7087955b / dda1739f0f24 | 9 / 1 | 按初发分字段 |
| OD209 | c1aa06f3db5c | kernel-dcache-directory-cursor-209/deferred-findings.yaml | 688599f4a9fc / 8272de7c57d6 | 9 / 1 | 按初发分字段 |
| OD210 | 70ec23a6e021 | kernel-mount-tree-pathwalk-210/deferred-findings.yaml | e92eca9bbbae / 88d0507a6ab3 | 9 / 1 | 按初发分字段 |
| OD211 | 65bdd0f9361d | kernel-devtmpfs-mount-context-211/deferred-findings.yaml | d9c39d4bd39f / 7614e8786fd1 | 9 / 1 | 按初发分字段 |
| OD212 | 3c125777367a | kernel-block-device-inode-lookup-212/deferred-findings.yaml | 929aa725b8da / 94b0e5417ead | 9 / 1 | 按初发分字段 |
| OD213 | ec37b2660cd3 | kernel-cdev-range-map-213/deferred-findings.yaml | 9353dd80a875 / f3fd0791c6dc | 9 / 1 | 按初发分字段 |
| OD214 | ab5082b86f47 | kernel-hlist-membership-214/deferred-findings.yaml | 44c196272970 / 11a17f1313d4 | 9 / 1 | 按初发分字段 |
| D215 | db74f81d30f9 | kernel-block-capacity-views-215/deferred-findings.yaml | a7db623e07f0 / 57a495c5ff25 | 9 / 1 | 按初发分字段 |
| D216 | d4b4805b5cd6 | kernel-list-range-dequeue-216/deferred-findings.yaml | cbb2c3667c7d / 72272935a77f | 9 / 1 | 按初发分字段 |
| D217 | aac6ed240413 | kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 / c3314f23ade2 | 10 / 1 | 按初发分字段 |
| D218 | de0a3519c60a | kernel-fat-mode-attrs-218/deferred-findings.yaml | 34dcb3a025d1 / 97c844b52a87 | 10 / 1 | 按初发分字段 |
| D219 | 10f03c00a907 | kernel-uid-gid-projections-219/deferred-findings.yaml | 299336a5d1dc / 5a34a8435425 | 9 / 1 | 按初发分字段 |
| D220 | b66fb134d84a | kernel-nice-priority-scales-220/deferred-findings.yaml | 43586e51f037 / 94222f59b7f4 | 9 / 1 | 按初发分字段 |
| D221 | 9810123f7254 | kernel-folio-extent-geometry-221/deferred-findings.yaml | 1e92fd7efea2 / d35909090da6 | 10 / 1 | 按初发分字段 |
| D222 | bff88e261b48 | kernel-pci-function-coordinates-222/deferred-findings.yaml | 6162a2c185ce / 0bf61f3694bb | 10 / 1 | 按初发分字段 |
| D223 | f87b6085b1a0 | kernel-pending-signal-selection-223/deferred-findings.yaml | 62bc7bbd29f8 / 2ccea048c790 | 10 / 1 | 按初发分字段 |
| D224 | 1031eea0aeac | kernel-fat-first-cluster-fields-224/deferred-findings.yaml | 03eb91bfa6d5 / 1610699ef7b1 | 1 / 1 | 按初发分字段 |
| D225 | edd14796a535 | kernel-signal-mask-word-edits-225/deferred-findings.yaml | 44f958b07364 / b84050d1fb73 | 2 / 1 | 按初发分字段 |
| D226 | 24f58445072b | kernel-workqueue-idle-threshold-226/deferred-findings.yaml | bd9fe22ce6c9 / 49286b5fe879 | 2 / 1 | 按初发分字段 |
| D227 | 4e2486c25b41 | kernel-e820-map-labels-227/deferred-findings.yaml | aea4ec745128 / c9e509f884dc | 2 / 1 | 按初发分字段 |
| D228 | 653a77340578 | kernel-clocksource-conversion-span-228/deferred-findings.yaml | 3dd9c3427c38 / f63fa756cd49 | 2 / 1 | 按初发分字段 |
| D229 | bbab61ed8fc5 | kernel-ktime-order-predicates-229/deferred-findings.yaml | fd3b4d568a2e / 5da6ab1ea563 | 2 / 1 | D229.L397 2026-12-21T02:05:11.326682+08:00 |
| D230 | a17d072bca0f | kernel-fat-entry-cursor-230/deferred-findings.yaml | 459cf9b5ac2b / 46d728d0b888 | 0 / 1 | D230.L402 2026-12-21T02:51:50.465187+08:00 |
| D231 | 93e971b89b89 | kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml | 9fb8afaa2820 / 8d2acea289e4 | 0 / 1 | D231.L411 2026-12-26T09:16:13.177820+08:00 |
| D232 | 96d61c257a5b | kernel-pci-root-ops-routing-232/deferred-findings.yaml | 850cb82bdc8b / 239a9e9833bb | 0 / 1 | D232.L4141 2026-12-26T10:06:44.604115+08:00 |

| 限定技术 ID | 原始物理范围及键 | 有序字段 / 原值 SHA | D233 索引 / 前次处置 | 范围比较 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174.L51-67 /evidence_boundaries/0 | 10 / 8f7f3b7c4389 | 257 / I232.L569 | 保留原范围 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174.L68-82 /evidence_boundaries/1 | 10 / dd82110248ee | 258 / I232.L570 | 保留原范围 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175.L527-546 /evidence_boundaries/0 | 11 / f61fb0ce4690 | 259 / I232.L571 | 保留原范围 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175.L547-562 /evidence_boundaries/1 | 10 / 47066cde47cb | 260 / I232.L572 | 保留原范围 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176.L474-493 /evidence_boundaries/0 | 10 / 54a253f60c28 | 261 / I232.L573 | 保留原范围 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176.L494-508 /evidence_boundaries/1 | 10 / 8df9cbf6797d | 262 / I232.L574 | 保留原范围 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177.L841-875 /evidence_boundaries/0 | 11 / 8ca506a36211 | 263 / I232.L575 | 保留原范围 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177.L876-898 /evidence_boundaries/1 | 11 / 9171b2985fd6 | 264 / I232.L576 | 保留原范围 |
| MyOS2:178:U178-01 | OD178.L472-506 /evidence_boundaries/0 | 12 / 2bd643613bef | 265 / I232.L577 | 保留原范围 |
| MyOS2:178:U178-02 | OD178.L507-540 /evidence_boundaries/1 | 12 / 116441e01f78 | 266 / I232.L578 | 保留原范围 |
| MyOS2:178:U178-03 | OD178.L541-569 /evidence_boundaries/2 | 12 / e72d0750ef4d | 267 / I232.L579 | 保留原范围 |
| MyOS2:178:U178-04 | OD178.L570-602 /evidence_boundaries/3 | 12 / bfa745a2b46e | 268 / I232.L580 | 保留原范围 |
| MyOS2:179:U179-01 | OD179.L733-773 /current_evidence_boundaries/0 | 11 / 4a7a30f5305e | 269 / I232.L581 | 保留原范围 |
| MyOS2:179:U179-02 | OD179.L774-814 /current_evidence_boundaries/1 | 11 / 39b9bd87383a | 270 / I232.L582 | 保留原范围 |
| MyOS2:180:U180-01 | OD180.L507-545 /new_technical_items/0 | 11 / 995ce3ec923b | 271 / I232.L583 | 保留原范围 |
| MyOS2:180:U180-02 | OD180.L546-568 /new_technical_items/1 | 11 / e924ed2b54f8 | 272 / I232.L584 | 保留原范围 |
| MyOS2:181:U181-01 | OD181.L799-853 /new_technical_gaps/0 | 12 / 9c8e65a25001 | 273 / I232.L585 | 保留原范围 |
| MyOS2:181:U181-02 | OD181.L854-904 /new_technical_gaps/1 | 11 / c7e1dbd6eae1 | 274 / I232.L586 | 保留原范围 |
| MyOS2:182:U182-01 | OD182.L777-793 /new_technical_gaps/0 | 11 / f9f47b6a7550 | 275 / I232.L587 | 保留原范围 |
| MyOS2:182:U182-02 | OD182.L794-809 /new_technical_gaps/1 | 11 / 3d3788020dbc | 276 / I232.L588 | 保留原范围 |
| MyOS2:183:U183-01 | OD183.L736-754 /new_technical_gaps/0 | 11 / 0afb35d5afb4 | 277 / I232.L589 | 保留原范围 |
| MyOS2:183:U183-02 | OD183.L755-770 /new_technical_gaps/1 | 11 / ca4b72d80ce2 | 278 / I232.L590 | 保留原范围 |
| MyOS2:184:U184-01 | OD184.L1088-1098 /new_technical_gaps/0 | 11 / 8606b5863a0a | 279 / I232.L591 | 保留原范围 |
| MyOS2:184:U184-02 | OD184.L1099-1109 /new_technical_gaps/1 | 11 / 722b5a6623c7 | 280 / I232.L592 | 保留原范围 |
| MyOS2:184:U184-03 | OD184.L1110-1120 /new_technical_gaps/2 | 11 / f149f8e51306 | 281 / I232.L593 | 保留原范围 |
| MyOS2:185:U185-01 | OD185.L1869-1892 /new_technical_gaps/0 | 11 / bb24931b2e8d | 282 / I232.L594 | 保留原范围 |
| MyOS2:185:U185-02 | OD185.L1893-1908 /new_technical_gaps/1 | 11 / 1d3bf9bb6518 | 283 / I232.L595 | 保留原范围 |
| MyOS2:186:U186-01 | OD186.L3733-3748 /new_technical_gaps/0 | 11 / 59eb2c2532dc | 284 / I232.L596 | 保留原范围 |
| MyOS2:186:U186-02 | OD186.L3749-3764 /new_technical_gaps/1 | 11 / e186bf0abdf6 | 285 / I232.L597 | 保留原范围 |
| MyOS2:186:U186-03 | OD186.L3765-3781 /new_technical_gaps/2 | 11 / 4616ba43d896 | 286 / I232.L598 | 保留原范围 |
| MyOS2:187:U187-01 | OD187.L908-923 /new_technical_gaps/0 | 11 / b663144fe8c9 | 287 / I232.L599 | 保留原范围 |
| MyOS2:187:U187-02 | OD187.L924-939 /new_technical_gaps/1 | 11 / 35096968716b | 288 / I232.L600 | 保留原范围 |
| MyOS2:188:U188-01 | OD188.L930-940 /new_technical_gaps/0 | 11 / 38f414ec9979 | 289 / I232.L601 | 有效构建、实际翻译单元与容量链类型。 |
| MyOS2:188:U188-02 | OD188.L941-951 /new_technical_gaps/1 | 11 / d2ef394cb780 | 290 / I232.L602 | 原识别字与 n_sectors 写值，范围落在容量链。 |
| MyOS2:189:U189-01 | OD189.L2126-2160 /new_technical_gaps/0 | 11 / 637a16f5c419 | 291 / I232.L603 | 设备命名的活动构建。 |
| MyOS2:189:U189-02 | OD189.L2161-2189 /new_technical_gaps/1 | 11 / 5f438cc55ea1 | 292 / I232.L604 | 设备及当次名称、目标字段字节。 |
| MyOS2:190:U190-01 | OD190.L913-928 /new_technical_gaps/0 | 11 / b8d34f9f2787 | 293 / I232.L605 | 扇区几何实际构建和对应活动对象。 |
| MyOS2:190:U190-02 | OD190.L929-943 /new_technical_gaps/1 | 11 / 140f472a0385 | 294 / I232.L606 | W106/117/118/209、实际 qc 与长度前后时序。 |
| MyOS2:191:U191-01 | OD191.L1920-1936 /new_technical_gaps/0 | 11 / bb9c87e3c93e | 295 / I232.L607 | 多扇区计数的构建和装入对象。 |
| MyOS2:191:U191-02 | OD191.L1937-1951 /new_technical_gaps/1 | 11 / 5e438a401f48 | 296 / I232.L608 | W47/W59、计数字段与实际传输消费量。 |
| MyOS2:192:U192-01 | OD192.L3353-3399 /new_technical_gaps/0 | 11 / 27fa5756e9f5 | 297 / I232.L609 | 任务文件解码的构建与装入对象。 |
| MyOS2:192:U192-02 | OD192.L3400-3434 /new_technical_gaps/1 | 11 / a6d53dc8e1b7 | 298 / I232.L610 | 同次任务文件/HOB 条件、字段与地址消费者。 |
| MyOS2:193:U193-01 | OD193.L266 /new_technical_gaps/0 | 11 / 7706402024c7 | 299 / I232.L611 | 同设备配置的识别原字、flush 标志与路径。 |
| MyOS2:194:U194-01 | OD194.L315 /new_technical_gaps/0 | 11 / 490b3f3690c5 | 300 / I232.L612 | 同次 qc 协议值和 issue 所选分派。 |
| MyOS2:195:U195-01 | OD195.L233 /new_technical_gaps/0 | 11 / a0cc8aa31ed4 | 301 / I232.L613 | W86/W119/W120 的 sense reporting 消费与返回。 |
| MyOS2:196:U196-01 | OD196.L175 /new_technical_gaps/0 | 11 / aedf8ebdd52e | 302 / I232.L614 | 同用 W76/W78 的四个特征各自守卫及末项。本批观察三个识别宏及固定槽链。 |
| MyOS2:197:U197-01 | OD197.L252 /new_technical_gaps/0 | 12 / e8ee4ff11fdf | 303 / I232.L615 | W206 SCT 实际调用的消费与返回。 |
| MyOS2:198:U198-01 | OD198.L418 /new_technical_gaps/0 | 14 / 2513944c48ee | 304 / I232.L616 | 当次 ATA 状态字节、对应入口消费及返回。 |
| MyOS2:199:U199-01 | OD199.L170 /new_technical_gaps/0 | 13 / 343279a3e580 | 305 / I232.L617 | 缓存设置的四个识别字及当次缓存状态。 |
| MyOS2:200:U200-01 | OD200.L166 /new_technical_gaps/0 | 9 / 8b256f7bd3bd | 306 / I232.L618 | 保留原范围 |
| MyOS2:201:U201-01 | OD201.L174 /new_technical_gaps/0 | 10 / 14e2fa89b303 | 307 / I232.L619 | 保留原范围 |
| MyOS2:202:U202-01 | OD202.L148 /new_technical_gaps/0 | 9 / 29f61b4e34aa | 308 / I232.L620 | 保留原范围 |
| MyOS2:203:U203-01 | OD203.L152 /new_technical_gaps/0 | 11 / 0bbd90029865 | 309 / I232.L621 | 保留原范围 |
| MyOS2:204:U204-01 | OD204.L158 /new_technical_gaps/0 | 12 / 1a4c5948d3ad | 310 / I232.L622 | 保留原范围 |
| MyOS2:205:U205-01 | OD205.L167 /new_technical_gaps/0 | 12 / 61720fa0d28d | 311 / I232.L623 | 保留原范围 |
| MyOS2:206:U206-01 | OD206.L683 /new_technical_gaps/0 | 12 / c32441ab899a | 312 / I232.L624 | 保留原范围 |
| MyOS2:207:U207-01 | OD207.L1209-1328 /new_technical_gaps/0 | 10 / 6845e27c2a60 | 313 / I232.L625 | 保留原范围 |
| MyOS2:208:U208-01 | OD208.L5841 /history_records/129 | 10 / d33f818b71f6 | 314 / I232.L629 | 保留原范围 |
| MyOS2:209:U209-01 | OD209.L1210 /new_technical_gaps/0 | 9 / f1b39a7eff9f | 315 / I232.L633 | 保留原范围 |
| MyOS2:210:U210-01 | OD210.L187 /new_technical_gaps/0 | 10 / 004ea9dcd936 | 316 / I232.L636 | 保留原范围 |
| MyOS2:211:U211-01 | OD211.L201 /new_technical_gap | 10 / 8c43b93fa768 | 317 / I232.L640 | 保留原范围 |
| MyOS2:212:U212-01 | OD212.L505 /new_technical_gap | 11 / fa51fb59e969 | 318 / I232.L644 | 保留原范围 |
| MyOS2:213:U213-01 | OD213.L1976 /new_technical_gap | 10 / db310495dc9a | 319 / I232.L648 | 保留原范围 |
| MyOS2:214:U214-01 | OD214.L3200 /new_technical_gap/gates | 10 / 79308c4196e0 | 320 / I232.L652 | 保留原范围 |
| MyOS2:215:U215-01 | D215.L4917 /new_technical_gap/gate | 10 / b66822d9a2f5 | 321 / I232.L655 | 保留原范围 |
| MyOS2:216:U216-01 | D216.L3735 /new_technical_gap | 11 / 7b4d3df48b24 | 322 / I232.L660 | 保留原范围 |
| MyOS2:217:U217-01 | D217.L117 /new_technical_gap | 14 / 60fb208fa4f6 | 323 / I232.L663 | 保留原范围 |
| MyOS2:218:U218-01 | D218.L461 /new_technical_gap | 15 / a4b5f1e9db81 | 324 / I232.L667 | 保留原范围 |
| MyOS2:219:U219-01 | D219.L469 /new_technical_gap | 15 / 867cf2a232e8 | 325 / I232.L671 | 保留原范围 |
| MyOS2:220:U220-01 | D220.L118 /new_technical_gap | 15 / a315c367aeaf | 326 / I232.L675 | 保留原范围 |
| MyOS2:221:U221-01 | D221.L302 /new_technical_gap | 20 / 6f925db0a783 | 327 / I232.L679 | 保留原范围 |
| MyOS2:222:U222-01 | D222.L367 /new_technical_gap | 20 / a6084042f26a | 328 / I232.L682 | 保留原范围 |
| MyOS2:223:U223-01 | D223.L395 /new_technical_gap | 22 / 05a2b4941f9f | 329 / I232.L684 | 保留原范围 |
| MyOS2:224:U224-01 | D224.L416 /new_technical_gap | 22 / 73074900d600 | 330 / I232.L686 | 保留原范围 |
| MyOS2:225:U225-01 | D225.L40 /new_technical_gap | 22 / 1084b4edd2c7 | 331 / I232.L688 | 保留原范围 |
| MyOS2:226:U226-01 | D226.L43 /new_technical_gap | 22 / 211c5fea6056 | 332 / I232.L690 | 保留原范围 |
| MyOS2:227:U227-01 | D227.L41 /new_technical_gap | 20 / 9251654122be | 333 / I232.L693 | 保留原范围 |
| MyOS2:228:U228-01 | D228.L43 /new_technical_gap | 20 / 03c696df0804 | 334 / I232.L695 | 保留原范围 |
| MyOS2:229:U229-01 | D229.L44 /new_technical_gap | 20 / b09ec91bb14f | 335 / I232.L699 | 保留原范围 |
| MyOS2:230:U230-01 | D230.L43 /new_technical_gap | 20 / 0055965cf4e1 | 336 / I232.L701 | 保留原范围 |
| MyOS2:231:U231-01 | D231.L44 /new_technical_gap | 20 / 2e93a17c455e | 337 / I232.L703 | 保留原范围 |
| MyOS2:232:U232-01 | D232.L39 /new_technical_gap | 20 / b5d39ecf57b4 | 338 / I232.L705 | PCI 根操作表绑定、两槽身份、选中回调六参、返回及其消费者。 |

233 首笔在 A、B 签定后形成。MyOS2:233:U233-01 首时 2026-12-26T11:00:55.073221+08:00，D 文件签时 2026-12-26T11:02:03.722653+08:00。首笔 20 个字段与 D233 对应字段逐一同值，原根值 SHA 940ec51ef5c9。两图各三样共六份入口，与 FIRST233 L49 起的 graph_origins 逐格核同。82 门中 18 门单独列相邻范围，269 个范围比较字段从初发实值重取。190 的长度及实际 qc、191 的多扇区计数、192 的任务文件地址、194 的协议、195 的 sense reporting、196 的其他四能力、197 的 W206 和 232 的 PCI 根表各有现存权限与证据。

本门针对同一设备时点 W75/W76/W78、实际消费者参数和有类型结果，以及同次端口的标签类别、槽身份与直接消费者。C303 L338 精确单行 311/1/0/0 · 4cc8d2208fb9，原三行窗 L338–340 1326/3/0/0 · 09305624714e。FIRST233 L46/47 分别保存二者，D233 L487/488 的字段从各自首笔重开。授权需由 Owner 另授。blocks_bounded_source_model=false，blocks_real_execution_inference=true，author_closed=false。

| 批 | 作者冻结 | 独审后 | 作者原位 | 六列原签 | 具名末签 / SHA |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 | AD216.L311-473 | AD216.L477 / 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 | AD217.L300-466 | AD217.L470 / a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 | AD218.L322-492 | AD218.L496 / eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 | AD219.L254-428 | AD219.L432 / 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 | AD220.L371-549 | AD220.L557 / b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 | AD221.L373-554 | AD221.L562 / 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 | AD222.L405-588 | AD222.L738 / 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 | AD223.L407-592 | AD223.L747 / 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 | AD224.L425-612 | AD224.L790 / a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 | AD225.L469-658 | AD225.L763 / 11fb54909172 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226.L337 | AD226.L455-647 | AD226.L772 / e41921add542 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227.L380 | AD227.L410-604 | AD227.L765 / 3b412a4eab3a |
| 228 | 117/1/78/196 | 118/3/78/199 | D228.L389 | AD228.L467-665 | AD228.L868 / 19849ea51747 |
| 229 | 118/3/79/200 | 121/1/79/201 | D229.L396 | I229.L489-689 | I229.L782 / f2a5b1209873 |
| 230 | 121/1/80/202 | 122/1/80/203 | D230.L401 | I230.L378-580 | I230.L677 / 4d4e54965a32 |
| 231 | 122/1/81/204 | 123/1/81/205 | D231.L410 | I231.L366-570 | I231.L799 / 834a12ce24c9 |
| 232 | 123/1/82/206 | 124/2/82/208 | D232.L30 | I232.L500-707 | I232.L958 / 15873018067c |

217 首次 G00 与读完的实际先后依 AD217 L189。218 起按 AD218 L214 实读、另次确认、作者本人首次 G00。232 冻结 123/1/82/206，审后 124/2/82/208。233 增 U233-01，作者冻结 124/2/83/209。本审闭两旧文档、新登一文档，审后 126/1/83/210。

## 本次逐项具名处置


| 限定 ID | 本次签词 | 前签或来源 | 前审内 / 外层或首笔 | D233 相关行 | 本次复核依据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 500 / 586 | 39 | I232 六列原签 a3755e4eea34 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 501 / 587 | 40 | I232 六列原签 c5d74830d3de |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 502 / 588 | 41 | I232 六列原签 0b3fcdc34fbe |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 503 / 589 | 42 | I232 六列原签 4a57e129744f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 504 / 590 | 43 | I232 六列原签 3fa3ed7d146c |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 505 / 591 | 44 | I232 六列原签 4d708dcd12c0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 506 / 592 | 45 | I232 六列原签 ea5a4a2a7e4a |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 507 / 593 | 46 | I232 六列原签 28833c910f6d |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 508 / 594 | 47 | I232 六列原签 bf3e2464b1b9 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 509 / 595 | 48 | I232 六列原签 3c5ab18c7dae |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 510 / 596 | 49 | I232 六列原签 7a0926293369 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 511 / 597 | 50 | I232 六列原签 b89b0723924c |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 512 / 598 | 51 | I232 六列原签 6f18d6ed5e05 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 513 / 599 | 52 | I232 六列原签 eaec8a726158 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 514 / 600 | 53 | I232 六列原签 e385460a3676 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 515 / 601 | 54 | I232 六列原签 0b729b72c18e |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 516 / 602 | 55 | I232 六列原签 67565d457884 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 517 / 603 | 56 | I232 六列原签 053fda011af7 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 518 / 604 | 57 | I232 六列原签 8d517ddc1512 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 519 / 605 | 58 | I232 六列原签 3fc058c6f18a |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 520 / 606 | 59 | I232 六列原签 aaf7595ead37 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 521 / 607 | 60 | I232 六列原签 b492ff3199c6 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 522 / 608 | 61 | I232 六列原签 908eeeafbcbb |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 523 / 609 | 62 | I232 六列原签 25c0858b9634 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 524 / 610 | 63 | I232 六列原签 e9ceaafcb408 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 525 / 611 | 64 | I232 六列原签 a51cb09e4d6e |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 526 / 612 | 65 | I232 六列原签 a7851b3c503f |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 527 / 613 | 66 | I232 六列原签 2b0d9959585a |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 528 / 614 | 67 | I232 六列原签 4135a45e0807 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 529 / 615 | 68 | I232 六列原签 a682baba019f |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 530 / 616 | 69 | I232 六列原签 551ae8039b8e |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 531 / 617 | 70 | I232 六列原签 51275d86b19e |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 532 / 618 | 71 | I232 六列原签 05965ebaaabf |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 533 / 619 | 72 | I232 六列原签 9d43aa57f055 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 534 / 620 | 73 | I232 六列原签 46e74f2bf257 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 535 / 621 | 74 | I232 六列原签 fdfce011dea8 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 536 / 622 | 75 | I232 六列原签 778451dae710 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 537 / 623 | 76 | I232 六列原签 ea499b3ea159 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 538 / 624 | 77 | I232 六列原签 5f373a3ab87d |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 539 / 625 | 78 | I232 六列原签 0bf88f532f88 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 540 / 626 | 79 | I232 六列原签 a2c0d3cde85c |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 541 / 627 | 80 | I232 六列原签 94f2a7a50748 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 542 / 628 | 81 | I232 六列原签 dfa9896b43a9 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 543 / 629 | 82 | I232 六列原签 f458a0d1f049 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 544 / 630 | 83 | I232 六列原签 00ee69aa1870 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 545 / 631 | 84 | I232 六列原签 f82b521548c6 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 546 / 632 | 85 | I232 六列原签 4ce5bcf8a016 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 547 / 633 | 86 | I232 六列原签 f0d1b4de7125 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 548 / 634 | 87 | I232 六列原签 63cf0f98d14a |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 549 / 635 | 88 | I232 六列原签 763be9b53492 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 550 / 636 | 89 | I232 六列原签 1c843c5dfb33 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 551 / 637 | 90 | I232 六列原签 4d264338e07e |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 552 / 638 | 91 | I232 六列原签 f31dcf85d98a |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 553 / 639 | 92 | I232 六列原签 c3261e8de55c |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 554 / 640 | 93 | I232 六列原签 c6d145d25563 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 555 / 641 | 94 | I232 六列原签 d4ba399c9834 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 556 / 642 | 95 | I232 六列原签 c68c9f45bb5b |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 557 / 643 | 96 | I232 六列原签 40965db2f153 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 558 / 644 | 97 | I232 六列原签 fa3ea8af5050 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 559 / 645 | 98 | I232 六列原签 3569e56ecf36 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 560 / 646 | 99 | I232 六列原签 23517e92e165 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 561 / 647 | 100 | I232 六列原签 fed09e25f8f0 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 562 / 648 | 101 | I232 六列原签 31499d7a38c9 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 563 / 649 | 102 | I232 六列原签 ccf309a9198f |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 564 / 650 | 103 | I232 六列原签 2574492c1c8e |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 565 / 651 | 104 | I232 六列原签 d112858f7249 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 566 / 652 | 105 | I232 六列原签 60c8150dfce4 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 567 / 653 | 106 | I232 六列原签 71ad869baeab |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 568 / 654 | 107 | I232 六列原签 90a23b031787 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 569 / 655 | 108 | I232 六列原签 eab04a82507a，OD174.L51-67 8f7f3b7c4389 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 570 / 656 | 109 | I232 六列原签 93c794891c8f，OD174.L68-82 dd82110248ee |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 571 / 657 | 110 | I232 六列原签 9c11c052bd74，OD175.L527-546 f61fb0ce4690 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 572 / 658 | 111 | I232 六列原签 c2a7e07bbaee，OD175.L547-562 47066cde47cb |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 573 / 659 | 112 | I232 六列原签 953bf303312a，OD176.L474-493 54a253f60c28 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 574 / 660 | 113 | I232 六列原签 4db01c7902ab，OD176.L494-508 8df9cbf6797d |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 575 / 661 | 114 | I232 六列原签 379985b005e7，OD177.L841-875 8ca506a36211 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 576 / 662 | 115 | I232 六列原签 1c1528885d85，OD177.L876-898 9171b2985fd6 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 577 / 663 | 116 | I232 六列原签 0b97dcec341b，OD178.L472-506 2bd643613bef |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 578 / 664 | 117 | I232 六列原签 91ecd32123ec，OD178.L507-540 116441e01f78 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 579 / 665 | 118 | I232 六列原签 75244051a7a9，OD178.L541-569 e72d0750ef4d |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 580 / 666 | 119 | I232 六列原签 8c367d6030d8，OD178.L570-602 bfa745a2b46e |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 581 / 667 | 120 | I232 六列原签 c6566adc71a2，OD179.L733-773 4a7a30f5305e |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 582 / 668 | 121 | I232 六列原签 4d74251e1be2，OD179.L774-814 39b9bd87383a |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 583 / 669 | 122 | I232 六列原签 fd6b5afc6d88，OD180.L507-545 995ce3ec923b |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 584 / 670 | 123 | I232 六列原签 0e394a66bd7e，OD180.L546-568 e924ed2b54f8 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 585 / 671 | 124 | I232 六列原签 9ba108a2fedb，OD181.L799-853 9c8e65a25001 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 586 / 672 | 125 | I232 六列原签 8b2509bbaa23，OD181.L854-904 c7e1dbd6eae1 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 587 / 673 | 126 | I232 六列原签 82eade37a946，OD182.L777-793 f9f47b6a7550 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 588 / 674 | 127 | I232 六列原签 c1d289dad0e1，OD182.L794-809 3d3788020dbc |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 589 / 675 | 128 | I232 六列原签 cca3b0022e44，OD183.L736-754 0afb35d5afb4 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 590 / 676 | 129 | I232 六列原签 f77268ae89b3，OD183.L755-770 ca4b72d80ce2 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 591 / 677 | 130 | I232 六列原签 25d09eac715e，OD184.L1088-1098 8606b5863a0a |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 592 / 678 | 131 | I232 六列原签 37b88f54ca26，OD184.L1099-1109 722b5a6623c7 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 593 / 679 | 132 | I232 六列原签 66e987a4345a，OD184.L1110-1120 f149f8e51306 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 594 / 680 | 133 | I232 六列原签 be3679cb6b72，OD185.L1869-1892 bb24931b2e8d |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 595 / 681 | 134 | I232 六列原签 34156ef7e836，OD185.L1893-1908 1d3bf9bb6518 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 596 / 682 | 135 | I232 六列原签 50f07a6bb913，OD186.L3733-3748 59eb2c2532dc |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 597 / 683 | 136 | I232 六列原签 233af8f6db3d，OD186.L3749-3764 e186bf0abdf6 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 598 / 684 | 137 | I232 六列原签 029892bc9170，OD186.L3765-3781 4616ba43d896 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 599 / 685 | 138 | I232 六列原签 6e3318f19edf，OD187.L908-923 b663144fe8c9 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 600 / 686 | 139 | I232 六列原签 68a2098b477c，OD187.L924-939 35096968716b |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 601 / 687 | 140 | I232 六列原签 2f2e80a25964，OD188.L930-940 38f414ec9979 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 602 / 688 | 141 | I232 六列原签 04ef77656934，OD188.L941-951 d2ef394cb780 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 603 / 689 | 142 | I232 六列原签 33ebcecf433e，OD189.L2126-2160 637a16f5c419 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 604 / 690 | 143 | I232 六列原签 9c10420c1963，OD189.L2161-2189 5f438cc55ea1 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 605 / 691 | 144 | I232 六列原签 a90bae7e7b25，OD190.L913-928 b8d34f9f2787 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 606 / 692 | 145 | I232 六列原签 aabdfdab0127，OD190.L929-943 140f472a0385 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 607 / 693 | 146 | I232 六列原签 5867d8580421，OD191.L1920-1936 bb9c87e3c93e |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 608 / 694 | 147 | I232 六列原签 8b0d6cc16e7b，OD191.L1937-1951 5e438a401f48 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 609 / 695 | 148 | I232 六列原签 40a47b8237a6，OD192.L3353-3399 27fa5756e9f5 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 610 / 696 | 149 | I232 六列原签 24cf069df3db，OD192.L3400-3434 a6d53dc8e1b7 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 611 / 697 | 150 | I232 六列原签 f6aee2161f33，OD193.L266 7706402024c7 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 612 / 698 | 151 | I232 六列原签 62e0bb7f8126，OD194.L315 490b3f3690c5 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 613 / 699 | 152 | I232 六列原签 9443a9756bf0，OD195.L233 a0cc8aa31ed4 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 614 / 700 | 153 | I232 六列原签 f2048e6566f0，OD196.L175 aedf8ebdd52e |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 615 / 701 | 154 | I232 六列原签 d54c0d218d21，OD197.L252 e8ee4ff11fdf |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 616 / 702 | 155 | I232 六列原签 2f437c7f12b7，OD198.L418 2513944c48ee |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 617 / 703 | 156 | I232 六列原签 14627f301d11，OD199.L170 343279a3e580 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 618 / 704 | 157 | I232 六列原签 28e33fdc2c0b，OD200.L166 8b256f7bd3bd |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 619 / 705 | 158 | I232 六列原签 8150121816a0，OD201.L174 14e2fa89b303 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 620 / 706 | 159 | I232 六列原签 9f2341e4cd8d，OD202.L148 29f61b4e34aa |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 621 / 707 | 160 | I232 六列原签 eb7ef002a232，OD203.L152 0bbd90029865 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 622 / 708 | 161 | I232 六列原签 e537d17ddfa8，OD204.L158 1a4c5948d3ad |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 623 / 709 | 162 | I232 六列原签 d3913983c11b，OD205.L167 61720fa0d28d |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 624 / 710 | 163 | I232 六列原签 d74790201793，OD206.L683 c32441ab899a |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 625 / 711 | 164 | I232 六列原签 11f2deda691f，OD207.L1209-1328 6845e27c2a60 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 626 / 712 | 165 | I232 六列原签 f1d4eb3f677d |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 627 / 713 | 166 | I232 六列原签 3f9ddefcf087 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 628 / 714 | 167 | I232 六列原签 93b859850375 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 629 / 715 | 168 | I232 六列原签 cab631f7ccd8，OD208.L5841 d33f818b71f6 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 630 / 716 | 169 | I232 六列原签 e17b823a436c |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 631 / 717 | 170 | I232 六列原签 7dc6b4ba2497 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 632 / 718 | 171 | I232 六列原签 1ed67a7834cd |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 633 / 719 | 172 | I232 六列原签 6dea28eaec5a，OD209.L1210 f1b39a7eff9f |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 634 / 720 | 173 | I232 六列原签 d7d06e3ed804 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 635 / 721 | 174 | I232 六列原签 67aa2363d3dc |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 636 / 722 | 175 | I232 六列原签 39295202e26e，OD210.L187 004ea9dcd936 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 637 / 723 | 176 | I232 六列原签 2e1512a22efe |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 638 / 724 | 177 | I232 六列原签 829df3a44152 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 639 / 725 | 178 | I232 六列原签 ff50180d5c16 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 640 / 726 | 179 | I232 六列原签 4e8a53977335，OD211.L201 8c43b93fa768 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 641 / 727 | 180 | I232 六列原签 e4ad025a3e2e |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 642 / 728 | 181 | I232 六列原签 05332570b272 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 643 / 729 | 182 | I232 六列原签 3b45f0d2a1f0 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 644 / 730 | 183 | I232 六列原签 ea256a8b8367，OD212.L505 fa51fb59e969 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 645 / 731 | 184 | I232 六列原签 53f4b92e29ac |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 646 / 732 | 185 | I232 六列原签 56b6bd09a82f |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 647 / 733 | 186 | I232 六列原签 afc9d6a62469 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 648 / 734 | 187 | I232 六列原签 68cd9390585d，OD213.L1976 db310495dc9a |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 649 / 735 | 188 | I232 六列原签 2a297e26a199 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 650 / 736 | 189 | I232 六列原签 8ca84a7974b3 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 651 / 737 | 190 | I232 六列原签 835340f95251 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 652 / 738 | 191 | I232 六列原签 642c0c9e7341，OD214.L3200 79308c4196e0 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 653 / 739 | 192 | I232 六列原签 a6993b64ea09 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 654 / 740 | 193 | I232 六列原签 25ffaf170403 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 655 / 741 | 194 | I232 六列原签 4748cb1598a4，D215.L4917 b66822d9a2f5 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 656 / 742 | 195 | I232 六列原签 8bd56a9c1e64 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 657 / 743 | 196 | I232 六列原签 b7a1bd1d916f |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 658 / 744 | 197 | I232 六列原签 acdaf5c5067c |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 659 / 745 | 198 | I232 六列原签 99e73d8071cd |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 660 / 746 | 199 | I232 六列原签 d720fce8d314，D216.L3735 7b4d3df48b24 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 661 / 747 | 200 | I232 六列原签 6f9a615766ec |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 662 / 748 | 201 | I232 六列原签 93fd03ddf818 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 663 / 749 | 202 | I232 六列原签 51dd7cb67858，D217.L117 60fb208fa4f6 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 664 / 750 | 203 | I232 六列原签 90a3154c57c3 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 665 / 751 | 204 | I232 六列原签 d2c3f54e2aa1 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 666 / 752 | 205 | I232 六列原签 590bf1f6a88c |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 667 / 753 | 206 | I232 六列原签 c0b03e547633，D218.L461 a4b5f1e9db81 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 668 / 754 | 207 | I232 六列原签 532dcf4d1123 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 669 / 755 | 208 | I232 六列原签 baa06dd0847c |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 670 / 756 | 209 | I232 六列原签 3dad5d77f7fb |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 671 / 757 | 210 | I232 六列原签 97d0da6edde4，D219.L469 867cf2a232e8 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 672 / 758 | 211 | I232 六列原签 386a5790e2e1 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 673 / 759 | 212 | I232 六列原签 978248cbeafa |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 674 / 760 | 213 | I232 六列原签 c420490d1519 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 675 / 761 | 214 | I232 六列原签 c74b5c565d72，D220.L118 a315c367aeaf |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 676 / 762 | 215 | I232 六列原签 70967df79c77 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 677 / 763 | 216 | I232 六列原签 0fb0bcea9684 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 678 / 764 | 217 | I232 六列原签 d49341fb1bad |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 679 / 765 | 218 | I232 六列原签 3508378788d3，D221.L302 6f925db0a783 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 680 / 766 | 219 | I232 六列原签 2636effe1e5b |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 681 / 767 | 220 | I232 六列原签 fe0efba09307 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 682 / 768 | 221 | I232 六列原签 14b5f11f8679，D222.L367 a6084042f26a |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 683 / 769 | 222 | I232 六列原签 1b7dfb8f271f |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 684 / 770 | 223 | I232 六列原签 34006f2e153e，D223.L395 05a2b4941f9f |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 685 / 771 | 224 | I232 六列原签 3775a8f090d6 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 686 / 772 | 225 | I232 六列原签 686dcedcbda2，D224.L416 73074900d600 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 687 / 773 | 226 | I232 六列原签 2e2acee80589 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 688 / 774 | 227 | I232 六列原签 aa7a73f7bfa1，D225.L40 1084b4edd2c7 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 689 / 775 | 228 | I232 六列原签 7b580c60e02e |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 690 / 776 | 229 | I232 六列原签 34775a3a0cf2，D226.L43 211c5fea6056 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | 691 / 777 | 230 | I232 六列原签 398ec748fd4a |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | 692 / 778 | 231 | I232 六列原签 1f82a846ca53 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | 693 / 779 | 232 | I232 六列原签 e869c9981590，D227.L41 9251654122be |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | 694 / 780 | 233 | I232 六列原签 4df0e9368528 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | 695 / 781 | 234 | I232 六列原签 7e4340779248，D228.L43 03c696df0804 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | 696 / 782 | 235 | I232 六列原签 2a675f1161fb |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | 697 / 783 | 236 | I232 六列原签 b7d76dc907b6 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | 698 / 784 | 237 | I232 六列原签 32af8ceef89d |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | 699 / 785 | 238 | I232 六列原签 ea8443cd6cc7，D229.L44 b09ec91bb14f |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | 700 / 786 | 239 | I232 六列原签 a5cac2906382 |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | 701 / 787 | 240 | I232 六列原签 bfbc5ade03f5，D230.L43 0055965cf4e1 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | 702 / 788 | 241 | I232 六列原签 417fd4b616be |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | 703 / 789 | 242 | I232 六列原签 6ca2feba582c，D231.L44 2e93a17c455e |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 本次签闭 | 704 / 790 | 243 | I232 六列原签 94142d7d1a45 |
| MyOS2:232:U232-01 | 维持技术待证 | 本批新增技术待证 | 705 / 791 | 244 | I232 六列原签 484b95325f7d，D232.L39 b5d39ecf57b4 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 本次签闭 | 本批新增开放文档 | 706 / 792 | 245 | I232 六列原签 83de250a7fdf，D233 L440 与四组 100 原格 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 本次签闭 | 本批新增开放文档 | 707 / 793 | 246 | I232 六列原签 3c5264acb16c，D233 L450 与 C302 精确单行 |
| MyOS2:233:U233-01 | 本批新增技术待证 | 作者独立首登 | FIRST233 L10 | 460–481 | 两图六样、82 门原证和 C303 L338，原根 940ec51ef5c9 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 本批新增开放文档 | 本席首登 | 本审 R233-01 | 26–27、332–333、343–344 | 两份首笔 34 条关联缺直接原窗登记，逐行表及两个首笔版本见本审 |

D00-233 单独签词 OPEN。仅 R233-01 属于开放文档。83 项技术待证继续按各自权限与原证重开。

## 本人实读、来源与核验边界

工作令、规范和当前 28 项阅读材料由本人在 13 次逐段完整返回后另次确认，末段确认原生序号 109。工作令 §31 规约和同轮发令三件均在本席核实技术与签词之前实读。

| 项 | 固定版本与逻辑件名 | 实读原行 | 全文 / 片段 SHA | 本人完整返回序号 |
| --- | --- | --- | --- | --- |
| GUIDE01 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 42,49,54 |
| GUIDE02 | 54addc3422bf agent-workspace/README.md | L1–52 | 3eacc59b473a / 3eacc59b473a | 54,59 |
| GUIDE03 | 54addc3422bf agent-workspace/conventions.md | L1–63 | 78cf52c177ed / 78cf52c177ed | 59 |
| GUIDE04 | 54addc3422bf agent-workspace/tasks/00-gpt-task-protocol-v2.md | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 59 |
| GUIDE05 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | L1–108 | 87611ad53e68 / 87611ad53e68 | 59 |
| GUIDE06 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 59,64 |
| GUIDE07 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | L1–45 | 3c4665950f27 / 3c4665950f27 | 64 |
| GUIDE08 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | L1–79 | a60f26834a71 / a60f26834a71 | 64 |
| GUIDE09 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | L1–68 | 4170527390d2 / 4170527390d2 | 64 |
| GUIDE10 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 64 |
| GUIDE11 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | L1–65 | 256e51a561a5 / 256e51a561a5 | 64 |
| GUIDE12 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | L1–68 | 94610f2cbccc / 94610f2cbccc | 64,69 |
| GUIDE13 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | L1–140 | b48ecd092860 / b48ecd092860 | 69 |
| GUIDE14 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | L1–59 | 078c013e797e / 078c013e797e | 69 |
| GUIDE15 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | L1–67 | 15df133f06ce / 15df133f06ce | 69,74 |
| GUIDE16 | 54addc3422bf agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | L1–122 | 5663f6a293fe / 5663f6a293fe | 74 |
| GUIDE17 | 016ab9422da4 reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | L1–17 | 747381e11a89 / 747381e11a89 | 74 |
| GUIDE18 | 590e4eb16508 reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | L1–35 | d93ef66c34dc / d93ef66c34dc | 74,79 |
| GUIDE19 | 590e4eb16508 reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | L1–33 | 2895ff5b585b / 2895ff5b585b | 79 |
| GUIDE20 | b234c6c91a2e current/behavior-guidance-entry.md | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 79 |
| GUIDE21 | b234c6c91a2e agent-guidance/model-registry.md | L1–94 | d028276fd654 / d028276fd654 | 79,84 |
| GUIDE22 | 273f02080353 README.md | L1–44 | 6470d9888f7e / 6470d9888f7e | 84 |
| GUIDE23 | 273f02080353 commands/receive-mnemosyne-handoff.md | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 84 |
| GUIDE24 | 273f02080353 current/human-approved-spec.md | L186–205 | 6565dda20b88 / 2bdde7d5727a | 84 |
| GUIDE25 | 273f02080353 notes/registries/project-research-display-name-registry-v0.1.md | L445–595 | 44623fc0b5cd / cac638b16b60 | 84,89 |
| GUIDE26 | 590e4eb16508 07-review-kit.tar.gz!README.md | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 89 |
| GUIDE27 | 590e4eb16508 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 89 |
| GUIDE28 | 590e4eb16508 07-review-kit.tar.gz!FULL-RULES.md | L1–572 | c875594cc212 / c875594cc212 | 89,94,99,104 |

| 本文所读发表件 | 本人逐段物理范围 | 范围 SHA | 本人原生返回 | UTC |
| --- | --- | --- | --- | --- |
| C303 | L1–202 | 418a5d377b09 | 132 | 2026-12-26T03:12:31.019Z |
| C303 | L203–358 | c83bcb52f79b | 137 | 2026-12-26T03:12:33.057Z |
| C303 | L359–446 | dba59281bec7 | 142 | 2026-12-26T03:12:34.909Z |
| AD232 | L1–341 | 5ec560d06546 | 147 | 2026-12-26T03:12:36.760Z |
| AD232 | L342–566 | a0cb7fd4af3c | 152 | 2026-12-26T03:12:39.122Z |
| AD232 | L567–747 | 186edb251690 | 157 | 2026-12-26T03:12:41.232Z |
| AD232 | L748–917 | 2a6efbe59ae7 | 162 | 2026-12-26T03:12:43.019Z |
| AD232 | L918–1044 | 60b8c3a465ba | 167 | 2026-12-26T03:12:45.209Z |
| K232 | L1–187 | c7d6b3af662e | 184 | 2026-12-26T03:14:04.953Z |

作者自己的 28 项读账、13 次原生返回、终段确认 106、同轮三件全部片段、首次 G00 原生返回 229 分别核回。实发发布前的 M、T、A、B、D、E 六件均由执行提交按路径重新打开。

P9 第 1 项公开 P1 零命中，第 2 项七引均在符号定义体内，第 3、4 项核对所引路径与实际行界，第 5 项 P6 对账。第 7 项按 303 同时核 time、直接 master 和历史 master，第 8 项核 master 启动原引和读取渠道，第 9 项核所引实际符号和成员，第 11 项检查六件运行措辞，第 13 项七个强制槽齐全。第 6 项本批没有外部技术主张，第 10 项没有代码差分，第 12 项为六件常规文件交付。项目运行、完整本地 P9 均 NOT_RUN，本审只签固定源码普通功能与文档。

本席签前用量取本人原生 token_count 序号 585，UTC 2026-12-26T03:25:21.516Z，事件行去尾 SHA f8884d9c0028。累计输入 10394280（其中缓存 9992583），输出 41157（其中推理 4899），合计 10435437。单次输入峰值 247921，所报上下文窗 258400。该次输入、其中缓存、输出、其中推理、合计依次为 160713/159642/192/0/160905。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-233　01a2b054-b787-7681-81ab-3d1056f227a6　gpt-6.2-astra / max　UNATTESTED　2026-12-26T11:25:34.542+08:00（上海）。
