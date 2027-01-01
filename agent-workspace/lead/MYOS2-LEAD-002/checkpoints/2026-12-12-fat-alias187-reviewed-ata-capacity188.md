---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: publication_checkpoint
produced_by: MYOS2-A-X14
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X14（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md
- agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md
open_questions:
- R187-01，七案及合计的事实件行段待在对应表处补正。
- MyOS2:187:U187-01，活动翻译、整数环境、编译与链接产物待证。
- MyOS2:187:U187-02，实际传入别名、内存槽字段与盘面待证。
- 30 条历史技术待证按原身份和重开条件接续。
followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187
role_instances:
  coordinator:
    task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
    canonical: MYOS2-A-X14
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a269ce-f2df-7c91-9468-50acad4075a6
    canonical: MYOS2-LEAD-002-CODEX-EXEC-47
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a269e0-a7dd-7bf1-a386-f262c0cb1e1b
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-187
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a269eb-d4b3-7641-8930-1eaeefcd83f4
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-188
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-47
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-187
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-188
published_by: MYOS2-A-X14
reviewed_exec_short12: c7ec472fb901
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: add4ad286260
designed_contract_sha256_short12: 414671a75c22
D00:
- R187-01
closed_items:
- R186-01
- R186-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
next_batch: 188
---

# 第187批回读与第188批启动入口

187 七组 FAT 短别名的两路逐字节结果一致，长槽校验字段写 6 次，短名复制 5 次。R186-01、R186-02 均已判闭。P6 为 8/8/0。有界技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。R187-01 是七案表和汇总表旁缺少事实件原行，两个表的数值已核回。完整本地 P9 与项目运行为 NOT_RUN。 258 要求把 187 七案和十二项合计各自连回事实件原行。新题从七组 ATA 识别字解释四种容量来源、短路条件以及扇区数的清零和回填。

[独审及采纳](../reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md) · [后继合同](../258-kernel-ata-identify-capacity-contract.md) · [作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7650223504)

执行 G04 已核固定提交、活动分支、API Blob。原 2446 个执行非树对象逐项保留。

| 分支 | 发表前短12 | 非树对象 |
| --- | --- | ---: |
| lead | `0887d2907f15` | 1950 |
| exec | `c7ec472fb901` | 2452 |
| time | `a039d9803ade` | 1107 |
| master | `265f8a5a04cd` | 1256 |

| 讨论 | issue 评论数 | reviews | 行评 | 正文 UTF-16 长度 | 正文指纹 | 原评论四字段指纹 |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| PR16 | 24 | 1 | 0 | 65532 | `3c8e3dd980873053` | `675f9adb5a6b49c9` |
| PR17 | 376 | 30 | 0 | 65507 | `e242a2cbaab799f2` | `3e7bf85608a29685` |

两 PR 全部分页核至空页。执行 G04 时 PR17 有 250 个唯一正项和 166 个零命中负项。
本轮正式发令经 G04 后计 4/7。后继作者在同轮发令及 G04 后另行派单。

PR17 发令精确标记

- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / INDEPENDENT_REVIEW`
- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / PASS_BOUNDED_SOURCE_MODEL`
- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / RETURN_DOCUMENTATION`
- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / DOCUMENTATION_RETURN_R187_01`
- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / R186_01_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / R186_02_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / D00_186_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / TASK_RELEASE`

后置回读零命中项

- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / PASS_PENDING_LOCAL`
- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / R187_01_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 / D00_187_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / EXECUTOR_ASSIGNED`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / INDEPENDENT_REVIEW`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / PASS_BOUNDED_SOURCE_MODEL`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / PASS_PENDING_LOCAL`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / RETURN_DOCUMENTATION`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / R187_01_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / D00_187_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FIVE_BATCH_HOLD`
- `MYOS2-LEAD-002 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / SEVEN_BATCH_HOLD`
- `MYOS2-LEAD-002-CODEX-EXEC-39 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-40 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-41 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-42 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-43 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-44 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-45 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-46 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-47 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 / FORMAL_DELIVERY`
