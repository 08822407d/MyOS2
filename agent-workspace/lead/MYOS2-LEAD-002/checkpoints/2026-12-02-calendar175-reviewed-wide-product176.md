---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: publication_checkpoint
produced_by: MYOS2-A-X14
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X14（流程核验、采纳和发表）
model_per_owner: gpt-6.2-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
open_questions:
- R175-01 正文和两份图记录遗漏局部闰年谓词的余数等零判断。
- R175-02 年份加布尔量在两份图中标成选择表达式的控制边。
- U174-01/02 继承 BCD 工具链及设备、越域和副作用输入的证据边界。
- U175-01 余数指针的工具链诊断、接受状态与产物待证。
- U175-02 设备、时区、负秒及全域年份映射待证。
followup_id: CORE-KERNEL-RTC-CALENDAR-FIELDS-175
role_instances:
  coordinator:
    task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
    canonical: MYOS2-A-X14
    client_model: gpt-6.2-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76
    canonical: MYOS2-LEAD-002-CODEX-EXEC-35
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a235c7-23ca-79f1-bce1-39ef7a7256e7
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-175
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a235d6-f167-75e0-80a5-131c01e61762
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-176
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-35
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-175
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-176
published_by: MYOS2-A-X14
reviewed_exec_short12: 3221fd6694e9
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 16/16/0
independent_recheck_P6: 16/16/0
independent_report_sha256_short12: dee71269161b
designed_contract_sha256_short12: 44b211eaf976
D00:
- R175-01
- R175-02
closed_items:
- R174-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
next_batch: 176
---

# 第175批回读与第176批启动入口

第175批十例九字段、六例历法差量及两种年内日通过有界复核，R174-01 已闭。正式裁定 RETURN_DOCUMENTATION。R175-01 要在正文及两种图记录补足闰年余数等零判断。R175-02 要把年份重标的布尔加数准确标作数值关系。复核 P6 为 16/16/0，完整本地 P9 未跑。 第176批在新件补正175的局部闰年谓词和年份布尔加数，并以11组普通整数重建双64位乘积右移、带符号幅值恢复及乘积的两步除法。两项补正交176独审分别裁定。

[独审及采纳](../reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md) · [后继合同](../246-kernel-wide-product-scaling-contract.md) · [作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7338907925)

执行 G04 已核固定提交、活动分支、API Blob。原 2374 个执行非树对象逐项保留。

| 分支 | 发表前短12 | 非树对象 |
| --- | --- | ---: |
| lead | `1f892c961e2c` | 1914 |
| exec | `3221fd6694e9` | 2380 |
| time | `a039d9803ade` | 1107 |
| master | `e8e60cd19540` | 1171 |

| 讨论 | issue 评论数 | reviews | 行评 | 正文 UTF-16 长度 | 正文指纹 | 原评论四字段指纹 |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| PR16 | 12 | 1 | 0 | 65532 | `3c8e3dd980873053` | `6f6132b72ea81192` |
| PR17 | 352 | 30 | 0 | 65507 | `e242a2cbaab799f2` | `2ca3a092f0da549e` |

两 PR 全部分页核至空页。执行 G04 时 PR17 有 154 个唯一正项和 68 个零命中负项。
本轮正式发令经 G04 后计 2/5。后继作者在同轮发令及 G04 后另行派单。

PR17 发令精确标记

- `MYOS2-LEAD-002 / CORE-KERNEL-RTC-CALENDAR-FIELDS-175 / INDEPENDENT_REVIEW`
- `MYOS2-LEAD-002 / CORE-KERNEL-RTC-CALENDAR-FIELDS-175 / PASS_BOUNDED_SOURCE_MODEL`
- `MYOS2-LEAD-002 / CORE-KERNEL-RTC-CALENDAR-FIELDS-175 / RETURN_DOCUMENTATION`
- `MYOS2-LEAD-002 / CORE-KERNEL-RTC-CALENDAR-FIELDS-175 / D00_174_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-RTC-CALENDAR-FIELDS-175 / DOCUMENTATION_RETURN_R175_01`
- `MYOS2-LEAD-002 / CORE-KERNEL-RTC-CALENDAR-FIELDS-175 / DOCUMENTATION_RETURN_R175_02`
- `MYOS2-LEAD-002 / CORE-KERNEL-WIDE-PRODUCT-SCALING-176 / TASK_RELEASE`

后置回读零命中项

- `MYOS2-LEAD-002 / CORE-KERNEL-WIDE-PRODUCT-SCALING-176 / INDEPENDENT_REVIEW`
- `MYOS2-LEAD-002-CODEX-EXEC-36 / CORE-KERNEL-WIDE-PRODUCT-SCALING-176 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-35 / CORE-KERNEL-WIDE-PRODUCT-SCALING-176 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002 / CORE-KERNEL-WIDE-PRODUCT-SCALING-176 / D00_175_CLOSED`
