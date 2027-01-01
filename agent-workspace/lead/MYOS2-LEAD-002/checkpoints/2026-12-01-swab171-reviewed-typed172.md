---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171
record_type: mainline_checkpoint
evidence_class: 固定 Git 与 GitHub 后验、独立有界源码复核及主线裁定
produced_by: MYOS2-A-X14 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/kernel-swab-scalar-permutations.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/kernel-swab-scalar-permutations-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md
- agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md
status: final
open_questions: []
exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
D00:
- R170-01
closed_items: []
next_batch: 172
---

# 第171批验收与第172批发令检查点

171 三专题及九个整数通过有界验收。正式裁定 RETURN_DOCUMENTATION，R170-01 仅余两份旧件的来源清单。170 的 G00 补证已接收。 172 由 X14a／EXEC-33 补齐两套来源清单，并分析已分配的正常类型对象上的读取、原位交换和数组遍历。 [本轮主审及独审原文](../reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md) · [后继合同](../242-kernel-swab-typed-objects-contract.md)

| 分支 | 发表前的 head 短12 | 非树对象 |
| --- | --- | ---: |
| lead | `1f5946b93eb1` | 1902 |
| exec | `49d0d76e3c26` | 2356 |
| time | `a039d9803ade` | 1107 |
| master | `e8e60cd19540` | 1171 |

| 讨论 | issue 评论数 | reviews | 行评 | 正文 UTF-16 长度 | 正文指纹 | 原评论四字段指纹 |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| PR16 | 8 | 1 | 0 | 65532 | `3c8e3dd980873053` | `90a7e49d6c49b963` |
| PR17 | 344 | 30 | 0 | 65507 | `e242a2cbaab799f2` | `002c3036d74697dc` |

执行发表经固定提交、活动 exec、API Blob 核验，原 2350 个执行非树对象全部逐项保存。一提交六新增，两 PR 至空页回读。执行 G04 时的 PR17 正项 134，零命中负项 65。真实作者回执固定于上述主审链接。

本轮主线在原 lead 发表主审、检查点和后继合同，PR17 追加一条审查及发令评论，PR16 追加一条导航。新评论 ID 从发表响应及全分页回读获得。写前复核预期父，写后复核对象、两 PR 元数据及历史评论四字段。首次 169–173 五批窗口中，本次两项回读完成后累计 3/5，X14 已正式设计并发表的不同后继合同数为 3。C12 历史 9，C13 历史 1。173 的裁定及 174 合同回读后保留暂停门，174 的作者等待 Owner 恢复。

### PR17 精确标记

下列正项在同一条新评论中各出现一次，旧台账来自前一批后置全分页回读。

- `MYOS2-LEAD-002 / CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171 / INDEPENDENT_REVIEW`
- `MYOS2-LEAD-002 / CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171 / D00_170_REMAINS_OPEN`
- `MYOS2-LEAD-002 / CORE-KERNEL-SWAB-TYPED-OBJECTS-172 / TASK_RELEASE`
- `MYOS2-LEAD-002 / CORE-KERNEL-SWAB-TYPED-OBJECTS-172 / EXECUTOR_ASSIGNED`

后继待办标记在本次回读时保持零命中。

- `MYOS2-LEAD-002-CODEX-EXEC-33 / CORE-KERNEL-SWAB-TYPED-OBJECTS-172 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002 / CORE-KERNEL-SWAB-TYPED-OBJECTS-172 / INDEPENDENT_REVIEW`
- `MYOS2-LEAD-002 / CORE-KERNEL-SWAB-TYPED-OBJECTS-172 / D00_170_CLOSED`
