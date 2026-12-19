---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X16
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X16（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-19'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md
open_questions:
- R211-02 的旧 M/T 37 条已复开。区分 214 的案名原字取证和旧 result 导航，复开 D/E 各自 37 个位置。校正 T 的 14 条谓词来源及迁移行的动作引用。
- R214-01 回到 HL L120 和 RO L45–52，分别记录 C02 四个字段左值、槽地址、读出指针和 int 返回。
- R214-02 对 U214-01 两路各六案的动作投影给出省略范围及完整事件键，逐案按真实事件与图格回取。
- 64 项技术待证各依原项授权、同构建实例、对象与证据门。
followup_id: CORE-KERNEL-HLIST-MEMBERSHIP-214
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28e56-26c6-7781-b55a-d5eaf5d757d1
    canonical: MYOS2-LEAD-002-CODEX-EXEC-74
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28e76-6090-7291-be9b-20c05c4c1000
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-214
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28e8a-1f7c-7c30-8a7d-2af0931a76e9
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-215
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-74
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-214
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-215
published_by: MYOS2-A-X16
reviewed_exec_short12: ab5082b86f47
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: d3e6b8bd40ba
designed_contract_sha256_short12: cdad2bb81e0c
D00:
- R211-02
- R214-01
- R214-02
closed_items:
- R211-03
- R213-01
- R213-02
- R213-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第214批独立技术裁定与主线采纳

214 有界 hlist 成员与前驱槽模型通过，正式文档退回。每图 56/35/21/35，样本 21/12/9/12。签闭 R211-03、R213-01/02/03，续开 R211-02，新开 R214-01（四处 READ_ONCE 操作数）、R214-02（十二处静态见证的动作省略说明）。本审后 88/3/64，共 155 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-74 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7867732870)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-214 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-215 提交[后继合同](../285-kernel-block-capacity-views-contract.md)。

以下为独审原件，SHA-256 短12 为 `d3e6b8bd40ba`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-HLIST-MEMBERSHIP-214
batch: 214
record_type: independent_technical_review
evidence_class: 阶段 2 固定源码、实际发表原件、历史原笔和本轮两次回读
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-214
reviewer_task_id: 01a28e76-6090-7291-be9b-20c05c4c1000
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing
publication_assignment: MYOS2-A-X16
phase: 2
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T21:41:16+08:00'
status: final
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_release_short12: 00e629e46a3a
exec_parent_short12: ec37b2660cd3
reviewed_exec_short12: ab5082b86f47
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-74
reviewed_author_task_id: 01a28e56-26c6-7781-b55a-d5eaf5d757d1
author_frozen_P6: 6/6/0
independent_recheck_P6: 6/6/0
actual_author_G04: PASS
actual_author_G04_at: '2026-12-19T21:19:38+08:00'
actual_author_G04_marker: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7867732870
author_stop: true
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R211-02
- R214-01
- R214-02
closed_items:
- R211-03
- R213-01
- R213-02
- R213-03
author_214_freeze:
- 84
- 5
- 64
review_214_disposition:
- 88
- 3
- 64
full_local_P9: NOT_RUN
runtime: NOT_RUN
inputs_read:
- Owner 本窗原令、实际派单、工作令与 28 项本人实读记录
- 实际 284、同一提交的 213 裁定和检查点、六件与实际 G00/G04/停笔依据
- 固定 hlist 定义、类型、访问原语、两个调用点及来源版本、211–213 补正所需的各层冻结原件和 152 行原账
open_questions:
- R211-02 的旧 M/T 37 条已复开。区分 214 的案名原字取证和旧 result 导航，复开 D/E 各自 37 个位置。校正 T 的 14 条谓词来源及迁移行的动作引用。
- R214-01 回到 HL L120 和 RO L45–52，分别记录 C02 四个字段左值、槽地址、读出指针和 int 返回。
- R214-02 对 U214-01 两路各六案的动作投影给出省略范围及完整事件键，逐案按真实事件与图格回取。
- 64 项技术待证各依原项授权、同构建实例、对象与证据门。
write_retry_log:
  logical_operation: 独审只读取回与本人私有签署
  attempt: 0
  error_kind: not_needed
  remote_head_before_retry: null
  remote_effect_observed: false
  delay_or_intervening_work: null
  retry_action: not_needed
  final_readback: 固定与活动 Contents、API Blob、Git 和停笔实物相同
---

# 第 214 批内核 hlist 成员、前驱槽与摘除的独立裁定

**技术结论 PASS_BOUNDED_SOURCE_MODEL。正式结论 RETURN_DOCUMENTATION。** 两份图分别从固定源码重算，八案顶层均返回 void。五项旧文档中签闭四项，R211-02 继续开放。本次另开两项，分别涉及四处空链判定的宏操作数，以及 U214-01 的十二处静态见证对部分动作的摘录。已闭文档、开放文档、技术待证从作者冻结的 84/5/64 变为独审后的 88/3/64。[C284 L920–970](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L920-L970) [T L1165–1179](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1165-L1179) [D L3199–3213](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3199-L3213)

## 原件、签署与发表实况

Owner 在 X16 的原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415 授权 211–215。执行源为现行工作令、Owner 本窗决定及正式 284。本人 MYOS2-LEAD-002-CODEX-REVIEW-214，原生任务 01a28e76-6090-7291-be9b-20c05c4c1000，可见 gpt-6.2-astra / max。作者 MYOS2-LEAD-002-CODEX-EXEC-74，原生任务 01a28e56-26c6-7781-b55a-d5eaf5d757d1，gpt-6.2-sol / max。设计席 DESIGN-214 另有原生任务 01a28e42-e5e9-79f2-b699-4da7d97afbea。三席分开。X16 原生任务 01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra，独占发表。本人使用既有订阅，后台 UNATTESTED。28 项分 13 段亲读，并独立确认末段至末件 L572。[WO L598–610](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L598-L610) [C284 L1188–1198](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1188-L1198) [CP213 L86–109](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-cdev-range-map213-reviewed-hlist-membership214.md#L86-L109)

lead@00e629e46a3a 同时提供 284、213 裁定与检查点。三件 SHA-256 短值分别为 68473b5ebb6d、8527c1edda2a、6ca005c018ea。I213 签署原件 339 行、ca7d5728b991，在 433 行的 AD213 内逐字出现一次，偏移 +94。执行发表 ab5082b86f47 的父为 ec37b2660cd3。两树非 tree 项 2608→2614，旧路径和旧对象全同，恰增下列六件。[AD213 L83–96](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md#L83-L96) [I213 L186–190](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md#L280-L284) [C284 L891–913](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L891-L913) [M L408–417](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md#L408-L417)

| 成品 | 原始字节 | LF | SHA-256 短值 | Git Blob 短值 | 来源版本 / 段 / 正文消费行 |
|---|---:|---:|---|---|---:|
| MANIFEST.md | 59633 | 466 | 1635979b143e | d819b5b6ef90 | 24 / 267 / 54 |
| kernel-hlist-membership.md | 156503 | 1198 | 4943f0f340e9 | eec9ac6ede49 | 16 / 1012 / 53 |
| facts-and-boundaries.yaml | 311366 | 1069 | 51a2ffb89218 | e44205faed70 | 8 / 91 / 457 |
| kernel-hlist-membership-paths.dot | 322044 | 1036 | 12eb2d156e8f | ccba3b5f39ae | 8 / 91 / 449 |
| deferred-findings.yaml | 922839 | 3213 | 11a17f1313d4 | 44c196272970 | 66 / 2575 / 262 |
| evidence.md | 1043160 | 2757 | 657015bfaa16 | 3b11f02464cf | 84 / 1657 / 461 |

本人重新取活动 Contents、固定 Contents、Git Blob API、固定 Git，核作者候选、主线候选及已留的两组 G04 实物。E 的活动和固定通道另各留原始正文 1,043,160 字节。四个实际分支读前后相同。PR16、17 的评论、review、inline 从已留完整分页核至空页。作者首 G00 20:46:35，559 个正项唯一、1058 个负项为零，执行目录当时为空。X16 G04 21:18:43，作者本人 G04 21:19:38，各 560/1057。PR17 普通评论由 429 增为 430，PR16 为 51。作者在 21:20:27.150506 签署 READY_FOR_MAINLINE_REVIEW / STOP_WRITING，G04 原证短值 dcba3f4f67da，当前独审独立接续。[执行唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7867732870)

## 固定程序语义与两份有向图

time@a039d9803ade 下 H/J/K.first 与 next 存 HList_s *，pprev 存 HList_s **，其字段自身地址为 HList_s ***。从三头分别向前追到 NULL，逐节点检查归属、无重复、尾槽和前驱槽实际所存指针。hlist_unhashed 的 int 另由 pprev 是否 NULL 得出。INIT_HLIST_HEAD 是赋值表达式，INIT_HLIST_NODE 为 void 函数。HLIST_DEFINATION 或 !(DEBUG) 选择函数体，头内别名 hlist_add_head、hlist_add_behind、hlist_empty 分别指向实际函数。读写原语在单写者普通值夹具下解释。[HT L8–15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list_types.h#L8-L15) [HM L11–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list_macro.h#L11-L13) [HC L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.c#L1-L2) [HL L65–83](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L65-L83) [HL L95–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L95-L97) [RO L45–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L45-L63)

S0 的 3 个头和 5 个节点执行 13 笔已知同值写。S1 在空 H 插 A；S2 在 A 后插 B；S3 在 H 头插 C，链为 C→A→B；S4 移到 J，C.pprev 从 &H.first 变为 &J.first；S5 在 C 后插 D，A.pprev 从 &C.next 变为 &D.next；S6 将空 H 移到空 K，两次实际写 NULL，J 仍为 C→D→A→B。每条记录的入场、每次返回检查点、终态及五节点的槽类型均与各自原图核同。[HL L172–181](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L172-L181) [HL L220–229](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L220-L229) [HL L277–284](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L277-L284) [T L1133–1141](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1133-L1141)

| 案与基态 | 摘除节点 | 原前驱槽 | 已存 next | 结构写 | 路径 |
|---|---|---|---|---:|---|
| W01 S0 | U | NULL | 未进入保存 | 0 | E1 E2 |
| W02 S1 | A | &H.first | NULL | 3 | E1 E3 E4 E7 |
| W03 S2 | B | &A.next | NULL | 3 | E1 E3 E4 E7 |
| W04 S3 | C | &H.first | &A | 4 | E1 E3 E5 E6 E7 |
| W05 S3 | A | &C.next | &B | 4 | E1 E3 E5 E6 E7 |
| W06 S4 | C | &J.first | &A | 4 | E1 E3 E5 E6 E7 |
| W07 S5 | A | &D.next | &B | 4 | E1 E3 E5 E6 E7 |
| W08 S5 | C | &J.first | &D | 4 | E1 E3 E5 E6 E7 |

W01 的内部 hlist_unhashed 返 int 1，guard 假，直接外返 void。另七案内返 int 0，保存 next 和 pprev，再写 *pprev。有后继时把旧前驱槽地址写入后继的 pprev，最后 INIT_HLIST_NODE 清两字段。W02、W03 清 next 时发生确定的同值写。C01 第一次摘 A 的四笔写构成第二次的入口态，第二次零笔。C02 迁移前后 C 的 next=&D，从未求右子式；尾 B 的前驱槽为 &A.next，两个头均不满足。S1 的 A/H 真，A/J 假。J、K 的空头 int 分别由 0、1 变为 1、0。C03 分别以 timer->entry / base->vectors+idx 及 task->pid_links[type] 为真实调用参数，只据各自调用行。[HL L119–132](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L119-L132) [HL L155–162](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L155-L162) [HL L263–267](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L263-L267) [T L1148–1157](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1148-L1157) [TM L123](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/time/timer/timer.c#L123) [PID L338](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/pid.c#L338)

YAML 的邻接、事件与 DOT 的真实箭头、边 ID、八案属性分开解码。逐格检查源访问序、所选边、实取序、区间、条件/跳过原因、读写及内外返。6 个节点，7 条边，VOID 为唯一终点。两路分别有 56 格、35 正、21 零、35 次实取。E1–E7 的源访问各为 8/8/8/7/7/5/7、实取为 8/1/7/2/5/5/7。共 50 次按边计算的源访问，零格分已达未取 15、未达 6。E 的两份头各由本图实物、相应消费索引和窄窗查回，W01/W04/W07 两样各 21/12/9/12。42 个正文的坐标、含 LF 原行与无 LF 规范化值逐一复算。[A L1011–1020](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L1011-L1020) [A L1035–1041](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L1035-L1041) [B L971–982](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L971-L982) [E L2300–2343](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2300-L2343)

| 每图 | 夹具案 / 流 | 记载 / 实行事件 | 入口 / 内调 / 内返 / 顶返 / 宏结果 | 实读 / 结构写 / 局部首次赋值 | 结构同值 / 异值 | 测试 / 未求值 |
|---|---:|---:|---:|---:|---:|---:|
| S | 7 / 7 | 83 / 80 | 14 / 0 / 0 / 11 / 3 | 12 / 32 / 2 | 17 / 15 | 6 / 3 |
| W | 8 / 8 | 140 / 137 | 8 / 22 / 22 / 8 / 0 | 22 / 26 / 14 | 2 / 24 | 15 / 3 |
| C | 3 / 5 | 131 / 125 | 19 / 7 / 7 / 19 / 0 | 31 / 14 / 5 | 1 / 13 | 23 / 6 |

每图 72 笔可比结构写中同值 20、异值 52，另有 21 笔局部首次赋值，未指定分配旧值为零。M 与 T 的分组和整图表已逐项从本图重计。[M L420–429](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md#L420-L429) [T L1184–1193](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1184-L1193) [A L1011–1012](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L1011-L1012) [B L971–972](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L971-L972)

## 引文、分支与使用范围

| P2 | 固定 HL 实引 | 字节 / LF / TAB | SHA-256 短值 | E 标签行 |
|---|---|---:|---|---:|
| Q1 | 176–180 | 149 / 5 / 16 | 052861c8a615 | 2246 |
| Q2 | 223–225 | 104 / 3 / 9 | 37fe573a6958 | 2257 |
| Q3 | 129–131 | 78 / 3 / 10 | 219f09e3e1f0 | 2266 |
| Q4 | 158–160 | 73 / 3 / 11 | e0d758a9ef30 | 2275 |
| Q5 | 266–266 | 56 / 1 / 3 | a6d0f193f4f7 | 2284 |
| Q6 | 280–283 | 106 / 4 / 13 | cff0438ff091 | 2291 |

六个定义完整窗及标签后的 C 围栏逐字核 TAB 与末 LF。M/T/A/B/D/E 正式标签实数为 0/0/0/0/0/6，作者冻结与本人复核均为 6/6/0。E213 六个旧窗亦从固定 MAP/CH 重取，原 P6 保留。P1 六件扫描通过。P3 三个完整 ref 实核提交，time@a039d9803ade 与 direct refs/remotes/origin/master@265f8a5a04cd 的 flags、panic Blob 分别同为 6019436417ad、2e9d5b195559；历史 refs/heads/master@e8e60cd19540 为 69f129d529fe、a66882bf491d。M 的启动原句与 CONV L6 同字。[M L398–406](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md#L398-L406) [E L2245–2297](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2245-L2297) [E213 L1241–1295](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1241-L1295)

各件头的任务、版本、时区、成品署名与来源可辨。表列的所有版本原字节、消费行、用途枚举、源窗长度/LF/短摘要均已核到实际对象。P4 消极断言限夹具和所读源，P5 事实循固定引用，P7 缺证依协议正文 L69 进 open_questions。P8 的增量仅六件。P9 静态矩阵与 P10–P13 在 M 内，六件文档的本地全文核算见本原笔。完整本地 P9、项目运行与真实 I/O 均为 NOT_RUN。[PRO L67–69](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69) [M L434–466](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md#L434-L466) [C284 L1165–1169](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1165-L1169)

## 五项旧文档的独立处置

**R211-02 继续开放文档。** 冻结 213 的 37 个原关系已逐条核正。M213 L207 有 8 个、T213 有 29 个把仅含案名的 YAML 键列为结论实据。原键能定位结果，旧结论取自 A 的下一结果行及 B 有值 case。两路分别重取 T508–515 每案九格及 DOT 箭头，原索引保留统计引用。八组时序窄窗每路复开 6、8、22、32、41、8、5、12 个事件。T482 的 W04/W07 跨号结果、M207 六中两空均从有值字段复算。旧 211 五点的 DC 完整体与 LT 窄字段、212 两图共八个导航、旧 E 的 26+3 个关系、两路各六案 errno 与各 27 个旧样本均已复开。两路各七条旧见证及 W02 的 14、W03 的 27 条传播阶段回到原事件；W04 的 −12 起于夹具回调。[I213 L143–145](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md#L237-L239) [C284 L1039–1069](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1039-L1069) [E L2358–2405](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2358-L2405) [E L2408–2519](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2408-L2519)

开放处是本批对同一来源的两种用途。E L2357 把案名原字的本次用途写为定位，但 L2358–2394 逐条给出 case_key_literal、旧声明、含 LF 的实际行及其摘要。取旧 result 时案名是导航；复证原字时该行本身提供直接证据。例如 E L2365 中 A213 L2947 的 W08 键原字 7 字节、1 LF、7fba46ff65fe，值源 A213 L2948 为 686 字节、a750102909ab。E 的 37 条消费索引中这类键仅列 navigation。D L3122–3158 逐条列同一原字且另引 E；每条须明示哪一项经 E 取字，哪一项直接回原键。判闭须在 E 的 37 处区分两个用途，并依 D 的实际取数路径逐一复开，保存 B 的有值结果角色和已验时序、格子与计数。[E L1850–1886](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L1850-L1886) [E L2357–2365](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2357-L2365) [D L2853–2889](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L2853-L2889) [D L3122–3158](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3122-L3158) [A213 L2947–2948](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2947-L2948) [C284 L1165](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1165)

同一来源用途问题也见于 T 本批 C02 表。T L1088–1102 中，十个 singular 判定和四个 empty 判定各把 HL L265–267 与 L119–121 同列 actual_input。每一行实际只调用其中一个谓词。T L1094 对迁移行 L1171 将 A、B 的 C02 全 65 步及两份结果均列直接消费；实际迁移为第 29–37 步，两路各有 56 步在该调用之外，包括其他谓词的入口及返回。判闭时逐行标明支撑断言的字段、实际迁移段及所需前后状态。每路结果、旁证、定位和直接用于该调用的动作均应可分别回取。本段归在 R211-02 的同一出处核对中。[T L1088–1102](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1088-L1102) [T L1163–1179](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1163-L1179) [A L925–933](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L925-L933) [B L891–899](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L891-L899) [HL L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L119-L121) [HL L265–267](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L265-L267)

**R211-03 本次签闭。** D 与 E 在 206/210/211/212 各有一处，共八处，均重开各自采纳原文 L11 日期与 L12 时区。两行合计 48 字节、2 LF、04656dda081f。外层日期、X16 身份及采纳句、具名内签分别回原层。I206/I210/I211/I212/I213 本人逐字比留存原笔与公开嵌入，偏移依次 +85/+89/+91/+93/+94。I210–I213 的限定 ID 各 140/144/148/152 行逐个相合。八个早期 ID 的五个历史对象逐层核键序、实值、缺键及显式 null。R205 两个不同 ID 的 D206 冻结开放、I206 L318–319 签闭与 AD206 L403–404 原字各同；D210 L184 两个嵌套项无 decision，D211 L193–194 保存各自“本席签闭”，D212、E213 原字可追，各只计历史已闭一次。[D L2941–2945](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L2941-L2945) [E L2522–2544](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2522-L2544) [I206 L318–319](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [D210 L184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184) [D211 L193–194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L194) [E213 L1512–1513](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1512-L1513)

| 批 | 执行提交 | X16 执行 G04 | 原作者 G04 | 独审签署 | 采纳提交 | 采纳 G04 |
|---|---|---|---|---|---|---|
| 206 | 12:31:29 | 12:32:18 | 12:33:12 | 12:52:21 | 13:10:39 | 13:11:34 |
| 210 | 17:15:44 | 17:16:36 | 17:17:27 | 17:37:23 | 17:52:49 | 17:53:46 |
| 211 | 18:16:30 | 18:17:22 | 18:18:03 | 18:32:03 | 18:47:07 | 18:48:07 |
| 212 | 19:10:38 | 19:11:30 | 19:12:19 | 19:26:51 | 19:41:48 | 19:42:49 |
| 213 | 19:59:43 | 20:00:38 | 20:01:25 | 20:23:32 | 20:44:25 | 20:45:25 |

各时点为 2026-12-19 上海时间，按原件秒精度。前四组的两笔提交取 committer 的原 epoch 和 +0800，三笔回读取各自原件，签署取独审原笔 reviewed_at。213 行同口径单列。[D L2941–2945](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L2941-L2945) [D L3167–3174](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3167-L3174) [E L2530–2534](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2530-L2534)

**R213-01 本次签闭。** MAP L116 扫尽及 L137 顶返使 W08 在第 13–14 号事件返回 kobj_s * NULL。旧 E2 的第二次 SCAN 到达、全案第 4 实取曾写 NOT_RETURNED。A213 L3065 与 B213 L2991 的原格及各自事件尾已核；补正只改该次访问的 top_return。两路各 72/43/29/68，样本各 27/17/10/39，旧样本与新正文逐格比较。W06 的 E6 顶返、E7 回调内返、E8 命中及 E9 重查分开回取，D 的修后格正确。[MAP L116–137](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L116-L137) [A213 L2962–2963](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2962-L2963) [B213 L2942–2943](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2942-L2943) [E L2547–2612](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2547-L2612) [D L3176–3177](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3176-L3177)

**R213-02 本次签闭。** 两图各自遍历 690 个原写事件，逐行核目标、类型、前后值、旧 equal 和语义分类。S/W/C 为 611/72/7。S 的 562 笔可比异值、25 笔分配前态未给、24 笔首次赋值；W 为 29/0/43，C 为 4/0/3。已知可比共 595，同值 0；其余 95 分成 25 与 70。每路原写总数仍为 690。M/T 的分母、两路 E 的逐笔表和 D 的分组相符。[A213 L2418](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2418) [B213 L2420](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2420) [E L2614–2647](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2614-L2647) [D L3179–3180](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3179-L3180) [M L430](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md#L430) [T L1197](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1197)

**R213-03 本次签闭。** 以 D213 L1976 原证为起点，分别打开 A、B 的 S1 插入、W01/W02/W04/W05/W07 与 W06/W08 的实查。前五案每路为 1/1/4/3/1 次，后两案 10/1。完整比较 pass、probe、左右端求值及 rank、顺序、selected、桶、best/out、类型化顶返和终点。W05 顺序为 console、tty、Alias。D、E 的修后 examined 能回到相应原格与结果。U213-01 原有授权与证据门继续有效。[D213 L1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1976) [E L2650–2664](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2650-L2664) [D L3181–3198](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3181-L3198)

R212-01/02/03 维持 I213 的既有签闭。两图各 80/53/27/85，两样各 30/19/11/32。各案内返与外接边界、旧 call=4 的 3 入/3 调/3 内返/3 顶返、BD L153–155 三行围栏及两路 S3/S5/S7 各三笔写均已复核。[I213 L150–162](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md#L244-L256) [E L2666–2680](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2666-L2680) [E L2711–2725](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2711-L2725) [E L2756–2757](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2756-L2757) [BD L153–155](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L153-L155)

## 本批新增开放文档及判闭条件

**R214-01 本批新增开放文档。** T L1169、1170、1176、1177 把宏实参写成 READ_ONCE(&J.first) 或 READ_ONCE(&K.first)。HL L120 实际传入 h->first，RO L45–52 的原语对这个左值取地址。应分别记录字段左值 J.first/K.first、槽地址 &J.first/&K.first、读取的 HList_s * 及取反后的 int。迁移前从 J、K 读 &C、NULL，返回 0、1；迁移后读 NULL、&C，返回 1、0。两图相应读为 A L920/923/957/960、B L886/889/923/926，数据和 int 正确。判闭需逐字核四个操作数及返回；复核正文和任何实际复述处与 HL/RO 一致。[T L1169–1177](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1169-L1177) [HL L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L119-L121) [RO L45–52](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L45-L52) [A L919–924](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L919-L924) [A L956–961](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L956-L961) [B L885–890](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L885-L890) [B L922–927](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L922-L927)

**R214-02 本批新增开放文档。** C284 L970 要求 D 在静态见证只留部分步骤时提供 omitted_fields 与完整实物的键。D L3202–3213 每路 S3/S4/S5/W04/W06/W07 共六案，ordered_actions 从 9/9/10/19/19/19 步中分别只列 6/7/8/11/11/11 步，十二个见证均缺 omitted_fields。每路真实 85 步，摘录 54 步。例如 W04 摘录 3、4、7、9、11、13、14、16、17、18、19，另有入口 1、内部调用 2/6/15、测试 5/12、局部保存 8/10。D 的 result 定位到状态行；完整事件另在 A L758–776、B L736–754。W 见证给出全部七个图格，可分别看见五实取和两零格。判闭需对十二个见证给出真实收录与省略字段/步骤以及完整事件位置，或改为完整逐步投影后明确无省略。按每路每案复查操作数、次序、条件、图格以及返回。U214-01 保留原技术观察门。[C284 L970](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L970) [D L3200–3213](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3200-L3213) [A L756–776](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L756-L776) [B L735–754](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L735-L754) [C284 L1149](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1149)

## 限定记录与后续边界

下表以 D214 L2947–3098、I213 L186–337 的原顺序逐条登记。本席复开每个 I213 指定的 D213 原行、适用的 I212 行和公开嵌入；I213 新开的三项从其首开原笔回取。63 个旧技术项的冻结字段按各自原键与原授权核过，包括 U212-01 的 D212 L505 及 U213-01 的 D213 L1976。U214-01 限于同一构建、配置、实例与具体对象的可信记录，要求能辨头、嵌入节点、前驱槽、迁移和摘除前后链以及返回。Owner 对该实例的观察范围和可信原据到位后才可重开。当前技术待证 64 项。D00-210/212 维持已闭，D00-213 本次全闭，D00-211 余 R211-02，D00-214 开放 R214-01/02。D00 分组不另计 ID。[D L2938–2946](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L2938-L2946) [D L2947–3098](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L2947-L3098) [D L3181](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3181) [D L3200–3213](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3200-L3213) [I213 L186–337](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md#L280-L431)

历史分母按时点保留。211 作者 77/3/61、后审 79/4/61；212 作者 79/4/62、后审 81/5/62；213 作者 81/5/63、后审 84/5/63；214 作者 84/5/64、签闭零。本原笔签闭 4、续开 1、新开 2，独审后 88/3/64，共 155 个限定 ID。

| 限定 ID | 本席决定 | D214 行 | I213 行 |
|---|---|---:|---:|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 2947 | 186 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 2948 | 187 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 2949 | 188 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 2950 | 189 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 2951 | 190 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 2952 | 191 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 2953 | 192 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 2954 | 193 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 2955 | 194 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 2956 | 195 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 2957 | 196 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 2958 | 197 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 2959 | 198 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 2960 | 199 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 2961 | 200 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 2962 | 201 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 2963 | 202 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 2964 | 203 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 2965 | 204 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 2966 | 205 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 2967 | 206 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 2968 | 207 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 2969 | 208 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 2970 | 209 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 2971 | 210 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 2972 | 211 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 2973 | 212 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 2974 | 213 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 2975 | 214 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 2976 | 215 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 2977 | 216 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 2978 | 217 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 2979 | 218 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 2980 | 219 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 2981 | 220 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 2982 | 221 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 2983 | 222 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 2984 | 223 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 2985 | 224 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 2986 | 225 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 2987 | 226 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 2988 | 227 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 2989 | 228 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 2990 | 229 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 2991 | 230 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 2992 | 231 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 2993 | 232 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 2994 | 233 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 2995 | 234 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 2996 | 235 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 2997 | 236 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 2998 | 237 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 2999 | 238 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 3000 | 239 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 3001 | 240 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 3002 | 241 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 3003 | 242 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 3004 | 243 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 3005 | 244 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 3006 | 245 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 3007 | 246 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 3008 | 247 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 3009 | 248 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 3010 | 249 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 3011 | 250 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 3012 | 251 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 3013 | 252 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 3014 | 253 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 3015 | 254 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 继续技术待证 | 3016 | 255 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 继续技术待证 | 3017 | 256 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 继续技术待证 | 3018 | 257 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 继续技术待证 | 3019 | 258 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 继续技术待证 | 3020 | 259 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 继续技术待证 | 3021 | 260 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 继续技术待证 | 3022 | 261 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 继续技术待证 | 3023 | 262 |
| MyOS2:178:U178-01 | 继续技术待证 | 3024 | 263 |
| MyOS2:178:U178-02 | 继续技术待证 | 3025 | 264 |
| MyOS2:178:U178-03 | 继续技术待证 | 3026 | 265 |
| MyOS2:178:U178-04 | 继续技术待证 | 3027 | 266 |
| MyOS2:179:U179-01 | 继续技术待证 | 3028 | 267 |
| MyOS2:179:U179-02 | 继续技术待证 | 3029 | 268 |
| MyOS2:180:U180-01 | 继续技术待证 | 3030 | 269 |
| MyOS2:180:U180-02 | 继续技术待证 | 3031 | 270 |
| MyOS2:181:U181-01 | 继续技术待证 | 3032 | 271 |
| MyOS2:181:U181-02 | 继续技术待证 | 3033 | 272 |
| MyOS2:182:U182-01 | 继续技术待证 | 3034 | 273 |
| MyOS2:182:U182-02 | 继续技术待证 | 3035 | 274 |
| MyOS2:183:U183-01 | 继续技术待证 | 3036 | 275 |
| MyOS2:183:U183-02 | 继续技术待证 | 3037 | 276 |
| MyOS2:184:U184-01 | 继续技术待证 | 3038 | 277 |
| MyOS2:184:U184-02 | 继续技术待证 | 3039 | 278 |
| MyOS2:184:U184-03 | 继续技术待证 | 3040 | 279 |
| MyOS2:185:U185-01 | 继续技术待证 | 3041 | 280 |
| MyOS2:185:U185-02 | 继续技术待证 | 3042 | 281 |
| MyOS2:186:U186-01 | 继续技术待证 | 3043 | 282 |
| MyOS2:186:U186-02 | 继续技术待证 | 3044 | 283 |
| MyOS2:186:U186-03 | 继续技术待证 | 3045 | 284 |
| MyOS2:187:U187-01 | 继续技术待证 | 3046 | 285 |
| MyOS2:187:U187-02 | 继续技术待证 | 3047 | 286 |
| MyOS2:188:U188-01 | 继续技术待证 | 3048 | 287 |
| MyOS2:188:U188-02 | 继续技术待证 | 3049 | 288 |
| MyOS2:189:U189-01 | 继续技术待证 | 3050 | 289 |
| MyOS2:189:U189-02 | 继续技术待证 | 3051 | 290 |
| MyOS2:190:U190-01 | 继续技术待证 | 3052 | 291 |
| MyOS2:190:U190-02 | 继续技术待证 | 3053 | 292 |
| MyOS2:191:U191-01 | 继续技术待证 | 3054 | 293 |
| MyOS2:191:U191-02 | 继续技术待证 | 3055 | 294 |
| MyOS2:192:U192-01 | 继续技术待证 | 3056 | 295 |
| MyOS2:192:U192-02 | 继续技术待证 | 3057 | 296 |
| MyOS2:193:U193-01 | 继续技术待证 | 3058 | 297 |
| MyOS2:194:U194-01 | 继续技术待证 | 3059 | 298 |
| MyOS2:195:U195-01 | 继续技术待证 | 3060 | 299 |
| MyOS2:196:U196-01 | 继续技术待证 | 3061 | 300 |
| MyOS2:197:U197-01 | 继续技术待证 | 3062 | 301 |
| MyOS2:198:U198-01 | 继续技术待证 | 3063 | 302 |
| MyOS2:199:U199-01 | 继续技术待证 | 3064 | 303 |
| MyOS2:200:U200-01 | 继续技术待证 | 3065 | 304 |
| MyOS2:201:U201-01 | 继续技术待证 | 3066 | 305 |
| MyOS2:202:U202-01 | 继续技术待证 | 3067 | 306 |
| MyOS2:203:U203-01 | 继续技术待证 | 3068 | 307 |
| MyOS2:204:U204-01 | 继续技术待证 | 3069 | 308 |
| MyOS2:205:U205-01 | 继续技术待证 | 3070 | 309 |
| MyOS2:206:U206-01 | 继续技术待证 | 3071 | 310 |
| MyOS2:207:U207-01 | 继续技术待证 | 3072 | 311 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 3073 | 312 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 3074 | 313 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 3075 | 314 |
| MyOS2:208:U208-01 | 继续技术待证 | 3076 | 315 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 3077 | 316 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 3078 | 317 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 3079 | 318 |
| MyOS2:209:U209-01 | 继续技术待证 | 3080 | 319 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 3081 | 320 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 3082 | 321 |
| MyOS2:210:U210-01 | 继续技术待证 | 3083 | 322 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 3084 | 323 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 3085 | 324 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 3086 | 325 |
| MyOS2:211:U211-01 | 继续技术待证 | 3087 | 326 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 3088 | 327 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 继续开放文档 | 3089 | 328 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 本次签闭 | 3090 | 329 |
| MyOS2:212:U212-01 | 继续技术待证 | 3091 | 330 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 3092 | 331 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 3093 | 332 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 3094 | 333 |
| MyOS2:213:U213-01 | 继续技术待证 | 3095 | 334 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 本次签闭 | 3096 | 335 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 本次签闭 | 3097 | 336 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 本次签闭 | 3098 | 337 |
| MyOS2:214:U214-01 | 本批新增技术待证 | 3200 | — |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 本批新增开放文档 | 本次独审 | — |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 本批新增开放文档 | 本次独审 | — |

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-214　01a28e76-6090-7291-be9b-20c05c4c1000　gpt-6.2-astra / max　UNATTESTED　2026-12-19T21:41:16+08:00。
