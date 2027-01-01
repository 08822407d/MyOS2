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
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md
open_questions:
- R215-04 在 T 的十二个动作补正消费行区分直接有值来源、导航与交叉核对，补齐相应 D215/E215 和原图实取行登记。
- R216-01 按真实场景修正两图四次 S/C 区间移尾的入口出处，并把 W 表中准备、删除各自绑定到两路实际操作。
- R216-02 逐件补全 U216-01 的 28 份见证、42 个操作摘要的结果字段和逐步载荷省略差集。
- 66 项技术待证继续按各自可信同实例证据与另授观察范围重开。
followup_id: CORE-KERNEL-LIST-RANGE-DEQUEUE-216
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28f92-1e91-7df3-a458-69e8cd9f1aec
    canonical: MYOS2-LEAD-002-CODEX-EXEC-76
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28fad-39db-7711-809f-7c671135caf1
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-216
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28fc0-f28c-7801-91ec-1c60e0709296
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-217
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-76
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-216
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-217
published_by: MYOS2-A-X16
reviewed_exec_short12: d4b4805b5cd6
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 3a80aea1dbf5
designed_contract_sha256_short12: 71b935743999
D00:
- R215-04
- R216-01
- R216-02
closed_items:
- R214-01
- R214-02
- R215-01
- R215-02
- R215-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第216批独立技术裁定与主线采纳

216 队列区间移尾、成员删除和双端出队的有界源码模型通过。每图 64/41/23/98，样本 24/15/9/31。正式文档退回。签闭 R214-01/02、R215-01/02/03，续开 R215-04，新增 R216-01/02。审后 94/3/66，共 163 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-76 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7872888110)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-216 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-217 提交[后继合同](../287-kernel-pci-header-fields-contract.md)。

以下为独审原件，SHA-256 短12 为 `3a80aea1dbf5`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-LIST-RANGE-DEQUEUE-216
batch: 216
record_type: independent_technical_review
evidence_class: 阶段 2 固定源码、原始字节与普通有效环的独立复算
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-216
reviewer_task_id: 01a28fad-39db-7711-809f-7c671135caf1
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing
publication_assignment: MYOS2-A-X16
phase: 2
date: '2026-12-20'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-20T03:20:23+08:00'
status: final
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_release_short12: 10d0cab62e60
exec_parent_short12: db74f81d30f9
reviewed_exec_short12: d4b4805b5cd6
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-76
reviewed_author_task_id: 01a28f92-1e91-7df3-a458-69e8cd9f1aec
author_frozen_P6: 6/6/0
independent_recheck_P6: 6/6/0
historical_215_P6: 6/6/0
design_P6: 0/0/0
actual_author_G04: PASS
actual_author_G04_at: '2026-12-20T02:59:06+08:00'
actual_author_G04_marker: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7872888110
author_stop: true
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R215-04
- R216-01
- R216-02
closed_this_review:
- R214-01
- R214-02
- R215-01
- R215-02
- R215-03
author_216_freeze:
- 89
- 6
- 66
review_216_disposition:
- 94
- 3
- 66
full_local_P9: NOT_RUN
runtime: NOT_RUN
inputs_read:
- 工作令、Owner 本人恢复决定、首次恢复核对和正式派单，28 项规范亲读
- lead@10d0cab62e60 的 286 合同、215 外签和检查点，I215 原件
- exec@d4b4805b5cd6 六件、逐件活动与固定 Contents 和独立 Blob、作者停笔与两个原 PR
- time@a039d9803ade 源定义、每项历史固定作者与具名审原件、图与旧证据
open_questions:
- R215-04 在 T 的十二个动作补正消费行区分直接有值来源、导航与交叉核对，补齐相应 D215/E215 和原图实取行登记。
- R216-01 按真实场景修正两图四次 S/C 区间移尾的入口出处，并把 W 表中准备、删除各自绑定到两路实际操作。
- R216-02 逐件补全 U216-01 的 28 份见证、42 个操作摘要的结果字段和逐步载荷省略差集。
- 66 项技术待证继续按各自可信同实例证据与另授观察范围重开。
---

# 第 216 批队列区间移尾、成员删除与双端出队独立审查

216 队列区间移尾、成员删除和双端出队的有界源码模型通过。每图 64/41/23/98，样本 24/15/9/31。正式文档退回。签闭 R214-01/02、R215-01/02/03，续开 R215-04，新增 R216-01/02。审后 94/3/66，共 163 项。

## 授权、原件与停笔

工作令第 30、31 条与 Owner 在 X16 原处的直接决定恢复第 216 至 220 批。原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48，上海时间 2026-12-20 02:28:03。本席按分派完成 28 项本人实读，十三段各有实际返回和另次确认。作者 MYOS2-LEAD-002-CODEX-EXEC-76 的原生身份为 01a28f92-1e91-7df3-a458-69e8cd9f1aec，客户端 gpt-6.2-sol / max。本人及作者的后台认证均为 UNATTESTED。MYOS2-A-X16 持唯一发表权。

286 合同、215 裁定、检查点在 lead@10d0cab62e60 的 blob 依次为 037ada80eae5、270de851754f、a7ee67c50520。签署者 MYOS2-LEAD-002-CODEX-DESIGN-216 只签合同。I215 独审原件 49396 字节、399 LF、短摘要 f32bd6017059，在 AD215 中唯一逐字嵌入，物理行加 94。I215 签于上海时间 2026-12-19 22:58:44，AD215 外层记录日期 2026-12-19。286 与检查点记录的既有暂停同本次 Owner 恢复分时保留。

本席独立重取活动及固定 Contents、Git Blob、提交元数据与原讨论。执行提交 d4b4805b5cd6 的单亲是 db74f81d30f9。父树 2620 个非树条目的路径、mode、类型及 blob 全部原样保留，新增六件后 2626 个。执行六件共 4323208 字节，与作者冻结稿和两次 G04 的发表实物一致。D、E 在活动及固定 Contents 的 encoding 均为 none，各从相同 ref 另取原始 Contents 字节；本席分别留存四份，再以独立 Blob 和本地提交逐字核回。

| 执行件 | blob 短 12 | 字节 | LF | SHA-256 短 12 | 已登记来源版本 / 独立路径 / 不同窗 |
| --- | --- | --- | --- | --- | --- |
| M | 407b34fbdaed | 21611 | 109 | 8a7977f01cc4 | 25 / 21 / 33 |
| T | cf6eb2b4a45e | 235626 | 1255 | 4901bda5ab2f | 47 / 47 / 1038 |
| A | 24deece3c901 | 244657 | 1359 | 6deeb30b5ca9 | 15 / 15 / 69 |
| B | 9ac10766d951 | 264143 | 1285 | b5cca1a6ac82 | 15 / 15 / 69 |
| D | cbb2c3667c7d | 2152991 | 3771 | 72272935a77f | 146 / 121 / 3443 |
| E | e8f51db56b81 | 1404180 | 3269 | 46f8924dfb15 | 80 / 79 / 2742 |

以上六件的 M、T、A、B、D、E 次序对应 MANIFEST.md、kernel-list-range-dequeue.md、facts-and-boundaries.yaml、kernel-list-range-dequeue-paths.dot、deferred-findings.yaml、evidence.md。六件确切登记的 7394 个不同件内窗口逐个从固定源读回，重算含原行末尾的长度、LF 和 SHA-256。每件的 source_uses 都解到它自己的范围表；登记之外的实际消费另见下文。D 与 E 均独立回到已冻图和旧源。公开 P1 逐件及本稿检查通过。

固定 time 为 a039d9803ade，远端直读 master 为 265f8a5a04cd，历史源 master 为 e8e60cd19540，两份 PR 的 base 元数据短值为 de3bb1df906a。time 和直读 master 的 options_flags.cmake L41 与 panic.c L79 含行尾短摘要为 cbbe2a0a6613、fbc05cdd7f27，分别取 kernel、非 PIE 选项与 smp_processor_id()。历史源 master 在 L40 与 L79 分别取 large、PIE 选项与 raw_smp_processor_id()。本人另核 conventions.md L6 的启动原句。

上海时间 02:31:34 的作者 G00 为 585 个正标记各一、1154 个负标记各零。X16 于 02:58:13 取得发表后 G04，作者于 02:59:06 另取 G04，02:59:51 签 STOP_WRITING。两件原始 G04、作者停笔原单和唯一作者回执互相符合。作者冻结时 actual_G04=PENDING_POST_PUBLICATION、mainline_acceptance=PENDING；停笔原单记 actual_G04=PASS。独审重开时正项 586 各一、负项 1153 各零。作者回执只出现一次。[PR 17 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7872888110)

PR 16 open、非草稿，head 为 lead@10d0cab62e60；PR 17 open、草稿，head 为 exec@d4b4805b5cd6。两者均未合并。讨论、行内、审查各自直到空页。PR 16 依次为 [53,0]、[0]、[1,0]，PR 17 为 [100,100,100,100,34,0]、[0]、[30,0]。逐条核原记录有关字段、唯一 ID 及正负标记。

## 按固定定义重建两图

采用 time 的 DT L8–16、DM L89–90、L340–341、DL L125–178、L187–197、L222–238、L256–283、L365–392、L420–423、L633–690 及 DLC、DEBUG 的实现选择。以 286 L747–772 的普通有效对象、同一锚、固定单执行流、入口和返回互逆链为范围。六笔移尾按 DL L384、385、387、388、390、391 依次就地解析 first->prev、last->next、head->prev。以当笔执行时的物理槽取旧值与新值。各次操作入口和返回另沿两向走回 h，再读 count。

A 解 YAML，对 B 独立解 DOT 的真实 src -> dst、每案带转义的属性和操作评论记录。本人从夹具重建每图 34 个 API 调用的物理入态、出态、写序、实际槽读、内外层返回，按源码条件重新分配访问与事件。取边证据从两个已发表对象分别解码。M、A、B 相同的合计在重算之后核对。

| 案 | 初态 | 区间 | 准备返回 | q | 实比序 | 外返 List_s * | 删除返回序 | count | 准备同值写 | 过边 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| W01 | ∅ | ∅ | ∅ | X | ∅ | NULL | ∅ | 0 | – | 3 |
| W02 | A | A..A | A | A | A | A | ∅ | 0 | 2 | 4 |
| W03 | ABCDEF | B..D | AEFBCD | E | AE | E | AFBCD | 5 | 0 | 7 |
| W04 | ABCDEF | A..C | DEFABC | C | DEFABC | C | DEFAB | 5 | 0 | 19 |
| W05 | ABCDEF | E..F | ABCDEF | X | ABCDEF | NULL | ABCDEF | 6 | 2 | 21 |
| W06 | ABCDEF | C..C | ABDEFC | C | ABDEFC | C | ABDEF | 5 | 0 | 19 |
| W07 | ABCDEF | B..E | AFBCDE | h | AFBCDE | NULL | AFBCDE | 6 | 0 | 21 |
| W08 | ABCDEF | A..F | ABCDEF | A | A | A | BCDEF | 5 | 2 | 4 |

每图 W 有 7 次准备、42 笔链写、6 笔同值，3 次出口拓扑与入口相同。准备共有 14 个外部快照、176 次外部指针读、14 次 count 观察。W01 没有准备调用。八次删除有 28 次成员比较，31 次 guard，23 次 advance，命中 5、耗尽 3；W07 的 h 终止 guard，未作为普通成员参与比较。命中在有效输入上按源顺序完成六个 int 0 验证项、返回 bool true，摘邻接两笔、自链两笔、count 减一。删除共 20 次链写、5 次计数写、16 个外部快照与 170/16 次外部指针/count 观察。W02 的自链节点和 W05 的原尾段均保留动态别名引起的实际写。

| 边 | 实际有向端点 | 源到达 | 非零格 / 零格 / 实取总数 |
| --- | --- | --- | --- |
| E1 | INIT → TEST | 8 | 8 / 0 / 8 |
| E2 | TEST → COMPARE | 31 | 7 / 1 / 28 |
| E3 | TEST → MISS | 31 | 3 / 5 / 3 |
| E4 | COMPARE → FOUND | 28 | 5 / 3 / 5 |
| E5 | COMPARE → ADV | 28 | 5 / 3 / 23 |
| E6 | ADV → TEST | 23 | 5 / 3 / 23 |
| E7 | FOUND → DONE_NODE | 5 | 5 / 3 / 5 |
| E8 | MISS → DONE_NULL | 3 | 3 / 5 / 3 |

A、B 各自 64 坐标、41 非零、23 零、98 次实取。每案每边的谓词、源到达、分次选择、事件编号、taken、实际次数、零因与终点均已复算，条件未到与已到取他边分别计。两图各取 W01/W03/W05 全八边，冻结图各得 24/15/9/31；E216 L2873–2920 逐格联到 A216 的原值或 B216 的实际箭头与属性、对应删除事件。

| S 次序 | 带类型外返 | 出口成员与 count |
| --- | --- | --- |
| S1 | void | ADEBC / 5 |
| S2 | List_s * A | DEBC / 4 |
| S3 | List_s * C | DEB / 3 |
| S4 | List_s * NULL | DEB / 3 |
| S5 | List_s * B | DE / 2 |
| S6 | List_s * D | E / 1 |
| S7 | List_s * E | ∅ / 0 |
| S8 | List_s * NULL | ∅ / 0 |
| S9 | List_s * NULL | ∅ / 0 |

S1 移 B..C 后为 ADEBC；S2、S3 各按真实端点取 A、C；S4 以该已自链的 C 作查询，遍历 D、E、B 后耗尽。S5 至 S7 返回 B、D、E。S8、S9 的空队列各执行 count > 0 并返回 NULL，端点读取数均为零。S 共 9 次调用、31 笔写含 5 次计数写、7 次端点前计数判定，外部双向指针读 118 次。

C01 两份初态 ABCDEF 分别作一次 B..D 区间移尾和连续 B、C、D 三次 list_move_tail。每次单节点先摘、后读锚尾、再插，六笔链写；两路总写 6 和 18，等值写均零，到达 AEFBCD 且对应 next/prev、count 与锚两端均同。C02 两副本先移 E..F，各六笔含两笔同值；尾→首返回 F、A，首→尾返回 A、F，第一次调用后分别留下 ABCDE、BCDEF，终点各为 BCDE。每路 16 笔写含 2 次计数写，2 次 count 判断。S/C 均在 W 格分母外。工程内调用位点为 myos_rt.c L24、kthread.c L351、exec.c L55；区间准备后的串接来自合同夹具。

## 固定引文及计数

| E216 标签行 | 符号 | DL 定义行 | DL 引文行 | 字节 / LF / TAB | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- |
| 2784 | list_bulk_move_tail | 381–392 | 384–385 | 70 / 2 / 6 | 99d900738474 |
| 2796 | list_header_contains | 633–642 | 637–640 | 81 / 4 / 15 | 230eecc77d21 |
| 2810 | list_header_delete_node | 681–690 | 684–687 | 105 / 4 / 15 | 7405e0bbf59e |
| 2824 | list_header_remove_head | 650–660 | 653–657 | 140 / 5 / 19 | 250845b4c621 |
| 2839 | list_header_remove_tail | 668–679 | 671–675 | 140 / 5 / 19 | 88a803fddf69 |
| 2854 | list_del_init | 278–283 | 281–282 | 54 / 2 / 6 | b16ae74c8b3f |

本人从每个标签紧随的 c 围栏抽取原字节，同 exact time 定义的短窗逐字核对，包括制表符和原行末尾。仅 E216 有 6 个正式标签。作者冻结和独立 P6 分别为 6/6/0；设计 P6 0/0/0。E215 标签行 3965、3976、3988、3999、4010、4023 的旧围栏与原定义另核，历史 P6 6/6/0。

## 六项上批开放文档的具名裁定

R214-01　本次签闭。I215 L389 留为续开。固定 HL、RO 的声明与读宏给出 const HList_hdr_s *h；宏实参为 h->first。J.first/K.first 的物理成员声明 HList_s *，其可写实体直接取址 HList_s **。经 h 的左值为 HList_s * const，&(h->first) 为 HList_s * const *，访问经限定的读类型 HList_s * const volatile，转换后值类型 HList_s *。原合同 C285 L933 的旧写法与 T214 L1169/1170/1176/1177 的旧字面均已按当时版本保留。T216 L1134–1137、D216 L3766、E216 L2924–2927 的四次实参、旧，两路实读和外返均核回。

| 绑定时点 | A214 入口／读／返 | B214 入口／读／返 | 实际加载 | ! 与函数 int |
| --- | --- | --- | --- | --- |
| 前 J | 919–921 | 885–887 | &C | 0 |
| 前 K | 922–924 | 888–890 | NULL | 1 |
| 后 J | 956–958 | 922–924 | NULL | 1 |
| 后 K | 959–961 | 925–927 | &C | 0 |

R214-02　本次签闭。S3/S4/S5/W04/W06/W07 按案的完整事件分别为 9/9/10/19/19/19。原 D214 的事件键每图实取 54，缺 31；事件键自身列出的完整载荷步为零。D215 L4904–4915 逐案取回有值的原状态、全部 85 步与三 W 各七格；三 W 各五实二零。E215 L4183–4194 的旧两空列是历史原词，实际简表保留定位而省略完整状态、逐步载荷和 W 格载荷。D216 L3767 的完整值与 A214/B214 原行一致。E216 L2931–2942 各案给本路线的状态键、全部有序步号、实际载荷步数零、逐步省略清单，W 的七格各保留定位，S 说明格不适用。两图分别核定。该裁定覆盖十二份历史简表；新技术门的摘要另由 R216-02 处理。

R215-01　本次签闭。ERR L15、L18–20、L26–39、TYP L46、GH L56–60 与两图实事件相符。阈值为 18446744073709547521。W01/W03/W07/W08 的普通 &Q 低于阈值，关系表达式返 int 0，IS_ERR 返 bool false；W04/W06/C02 的编码为 2^64−6，依次得到 int 1 和 bool true。W02/W05 跳过。A215、B215 各七次 macro_result 的旧 bool 字面、邻接调用与函数真实返回、接收分支均保留原层。A216 L1351–1358、B216 L1277–1283、T216 L1147、D216 L3768、E216 L2946–2959 各自对回七组。

R215-02　本次签闭。C02 两路包装器原入口 A215 L978、B215 L947 取 gendisk_s * &G 和 fmode_t 1；内部查询在 A215 L982、B215 L951 取 disk_devt(disk)、mode，(8 << 20) + 3 = 8388611，类型 dev_t。查询返回 blk_dev_s * 错误指针，PTR_ERR 返回 long −6，包装器返回 int −6，夹具接收。C02 的登记函数调用和登记返回均零。W02 容量为零，登记函数返回 int −22。T216 L1153–1158、D216 L3769、E216 L2963–2964 与固定 GH 及两路原操作相符。

R215-03　本次签闭。按 I215 逐一识别 U215 之前 64 个不同限定 ID，分别在原批固定 D 的 YAML 根/数组成员取真实对象与有类型的每个字段。对根和字段的原始物理行逐一校验覆盖实际 YAML 值，再把 D215/E215 的旧索引各自核回；D216 L3657–3720、E216 L2968–3031 给出两份归属。单独的授权、另需证据、运行阻断、静态工作阻断、重开条件和静态见证按字段原义登记。通过重开文本合列的条件保留原字；U214 的见证位于同级 static_witnesses，根内缺键和同级实物分列。U215-01 是第 65 个旧技术门，见 D215 L4917 及 L4919–4930 两路各六份见证。

OD197@cc6afad68774 L40 是合同摘录，592 B/1 LF/1f065ae615f5；L252 的 new_technical_gaps[0] 才是 974 B/1 LF/44a31fb5f001 的十二键原登记。OD209 L1210 的 authority、evidence_needed、reopen_when 各有独立值，does_block_real_execution_inference=true、does_block_bounded_model=false，两图 actual_ordinary_witnesses 下 W03 的 C.next=a 属静态邻接见证。D216/E216 对这两例分别给出原登记、旧摘录或旧指针以及当批归属。同一处 T216 L1162 只声明本件 D216/E216 的两个消费窗，头部无 OD197 版本；再制作 T 的来源表时应明确此处的转引或登记直接旧源。

R215-04　续开文档。本人从 T215 L308 的历史索引、L362–363 的旧作者断言出发。D215 L4845–4881、E215 L4106–4142 的 37 组逐案回到 M213/T213、A213 案名与实际结果、B213 实际结果。T216 的 37 个有值对象均复现。D215 L4883–4897、E215 L4150–4164 的 14 次谓词与 1 次迁移分别回到两图原事件和 T214 消费行，迁移本次 9 步、同案其他 56 步。四次宏读及两图各六份技术门见证的返回亦匹配。I215 L138 的其后签闭、AD215 L232 及 K215 L116–117 的既有采纳仍有效。

余缺在 T216 对十二份动作的直接用处。L1166 声明从实际 D215/E215 及原动作取数。L1226–1237 逐行引用 D215 L4904–4915、E215 L4183–4194，又列每案 A214/B214 的状态行与完整事件窗。逐个查看本件 source_versions、source_ranges 和 source_uses 中所有窗口的行并集，十二对 D/E 原行以及两图各六个状态行、六个事件窗均在并集之外。首行用 A214 L654、L656–664，末行用 B214 L795、L796–814，均能从旧对象重算。本件头实登的 E216 L2931–2942 和 D216 L3766–3771 支持转引，正文把旧源写成了直接取值。判闭需使每个实际取值源、导航或交叉核对在 T 本件的表头与具体消费行双向可解，以原字节复核十二案，保留已对上的 37/15/4/12 组原结果及先前签闭时间。

## 本批新增文档项与判闭条件

CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01　本批新增开放文档。S1、C01/range/op1、C02/tail_head/op1、C02/head_tail/op1 的 v001 在两图都把夹具入口写为 C286 L751–766。这段给 W 的输入和六笔准备写。S1 实参 B..C 来自 L770，C01 和 C02 的两个独立副本来自 L772。A216 原事件行依次 731、1003、1169、1263；B216 为 700、951、1106、1193。两图总计八条错引，实际轨迹与指针值已经通过。T216 L1085–1091 的七行 W 汇报准备写数及同值数，但行末“两图操作键”各只给删除窗。例如 W03 给 A216 L219–272、B216 L271–322，准备六笔分别在 A216 L206–218、B216 L260–270。头部总表有这些准备窗。具名判闭需逐案区分夹具身份与 DL 的实现行，核两图八个 v001 的实参和真实来源，然后将七个 W 行各自的准备/删除数字与两份冻结图的正确操作窗一一对应。

CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02　本批新增开放文档。C286 L885 允许 U216-01 使用摘要及全件键，并要求准确列出省略字段和步骤。D216 L3737–3764 两图各 14 案，共 42 个操作摘要。每项保留 before、after、return、事件编号与真实来源，keys 中列 operation_result；omitted_fields 却仅列“各事件的完整载荷，按事件键读回冻结图”。原 operation_result 的 operation、args 在 42 项中均未展开。12 次 bulk 的 partition_order、10 次 delete 的 visited/traversal/terminal 也未在各自的摘要操作对象展开，14 次 pop 与 6 次 move 同样漏列省略的实参。

例如 D216 L3738 与 L3752 的 W03，原准备结果有 B..D 的内外顺序及 same_complete_topology，删除结果有实比 A、E、选边序和 DONE_NODE。A216 的相应来源为 L206–218、L219–272，B216 为 L260–270、L271–322。另列的 W 格可以复查部分值；S4 亦有遍历结果，S 无 W 格。判闭需逐图逐操作把摘要所显示的字段、仅列键的字段与未展示的结果子字段、各步载荷做可复算的差集。保留真实事件键及返回、W 八格、S/C 无格理由。该项单计文档，U216-01 保持技术待证。

## 逐项台账与适用边界

每行先取 I215 的原词，再在 AD215 的独立物理行复核。先前 155 项另按 I214、AD214 及 D215/E215 对照，U215-01 取 D215 首登，R215 四项仅从 I215 首开。160 项全部同时回到 D216/E216 的两个逐项证据层。D00 作为开放文档子项合计。R211-02 在 I215 L378 的旧签闭留在历史，本审新增签闭计数为零次于该 ID。

早期 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 的 D204/205/206/207/208 各原对象、显式空值和缺键逐一依原指针复核。R205-01/02 分别核 D206 作者冻结层与 I206/AD206 的后签，D210 缺 decision，D211 有 decision 并保留原值。I206/210/211/212/213/214/215 的具名原件在各自采纳件唯一出现，物理偏移依次 +85、+89、+91、+93、+94、+91、+94。历史身份、日期、backend 状态和当时判断各归自己的签署层。

| 时点 | 闭文档 | 开文档 | 技术待证 | 限定 ID 总数 |
| --- | --- | --- | --- | --- |
| 211作者冻结 | 77 | 3 | 61 | 141 |
| 211独审后 | 79 | 4 | 61 | 144 |
| 212作者冻结 | 79 | 4 | 62 | 145 |
| 212独审后 | 81 | 5 | 62 | 148 |
| 213作者冻结 | 81 | 5 | 63 | 149 |
| 213独审后 | 84 | 5 | 63 | 152 |
| 214作者冻结 | 84 | 5 | 64 | 153 |
| 214独审后 | 88 | 3 | 64 | 155 |
| 215作者冻结 | 88 | 3 | 65 | 156 |
| 215独审后 | 89 | 6 | 65 | 160 |
| 216 作者冻结 | 89 | 6 | 66 | 161 |
| 216 本人独审 | 94 | 3 | 66 | 163 |

以下依据为固定发表件的物理行。先前 160 个限定 ID 各占一行，本批作者首登 1 个技术门，本人另开 2 个文档项。

| 限定 ID | 216 独审 | 215 独审原词 | D216 / E216 | I215 / AD215 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 3484 / 3108 | 236 / 330 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 3485 / 3109 | 237 / 331 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 3486 / 3110 | 238 / 332 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 3487 / 3111 | 239 / 333 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 3488 / 3112 | 240 / 334 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 3489 / 3113 | 241 / 335 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 3490 / 3114 | 242 / 336 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 3491 / 3115 | 243 / 337 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 3492 / 3116 | 244 / 338 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 3493 / 3117 | 245 / 339 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 3494 / 3118 | 246 / 340 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 3495 / 3119 | 247 / 341 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 3496 / 3120 | 248 / 342 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 3497 / 3121 | 249 / 343 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 3498 / 3122 | 250 / 344 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 3499 / 3123 | 251 / 345 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 3500 / 3124 | 252 / 346 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 3501 / 3125 | 253 / 347 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 3502 / 3126 | 254 / 348 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 3503 / 3127 | 255 / 349 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 3504 / 3128 | 256 / 350 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 3505 / 3129 | 257 / 351 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 3506 / 3130 | 258 / 352 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 3507 / 3131 | 259 / 353 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 3508 / 3132 | 260 / 354 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 3509 / 3133 | 261 / 355 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 3510 / 3134 | 262 / 356 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 3511 / 3135 | 263 / 357 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 3512 / 3136 | 264 / 358 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 3513 / 3137 | 265 / 359 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 3514 / 3138 | 266 / 360 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 3515 / 3139 | 267 / 361 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 3516 / 3140 | 268 / 362 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 3517 / 3141 | 269 / 363 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 3518 / 3142 | 270 / 364 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 3519 / 3143 | 271 / 365 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 3520 / 3144 | 272 / 366 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 3521 / 3145 | 273 / 367 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 3522 / 3146 | 274 / 368 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 3523 / 3147 | 275 / 369 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 3524 / 3148 | 276 / 370 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 3525 / 3149 | 277 / 371 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 3526 / 3150 | 278 / 372 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 3527 / 3151 | 279 / 373 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 3528 / 3152 | 280 / 374 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 3529 / 3153 | 281 / 375 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 3530 / 3154 | 282 / 376 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 3531 / 3155 | 283 / 377 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 3532 / 3156 | 284 / 378 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 3533 / 3157 | 285 / 379 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 3534 / 3158 | 286 / 380 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 3535 / 3159 | 287 / 381 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 3536 / 3160 | 288 / 382 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 3537 / 3161 | 289 / 383 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 3538 / 3162 | 290 / 384 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 3539 / 3163 | 291 / 385 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 3540 / 3164 | 292 / 386 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 3541 / 3165 | 293 / 387 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 3542 / 3166 | 294 / 388 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 3543 / 3167 | 295 / 389 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 3544 / 3168 | 296 / 390 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 3545 / 3169 | 297 / 391 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 3546 / 3170 | 298 / 392 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 3547 / 3171 | 299 / 393 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 3548 / 3172 | 300 / 394 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 3549 / 3173 | 301 / 395 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 3550 / 3174 | 302 / 396 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 3551 / 3175 | 303 / 397 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 3552 / 3176 | 304 / 398 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 3553 / 3177 | 305 / 399 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 3554 / 3178 | 306 / 400 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 3555 / 3179 | 307 / 401 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 3556 / 3180 | 308 / 402 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 3557 / 3181 | 309 / 403 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 3558 / 3182 | 310 / 404 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 3559 / 3183 | 311 / 405 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 3560 / 3184 | 312 / 406 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 3561 / 3185 | 313 / 407 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 3562 / 3186 | 314 / 408 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 3563 / 3187 | 315 / 409 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 3564 / 3188 | 316 / 410 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 3565 / 3189 | 317 / 411 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 3566 / 3190 | 318 / 412 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 3567 / 3191 | 319 / 413 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 3568 / 3192 | 320 / 414 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 3569 / 3193 | 321 / 415 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 3570 / 3194 | 322 / 416 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 3571 / 3195 | 323 / 417 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 3572 / 3196 | 324 / 418 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 3573 / 3197 | 325 / 419 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 3574 / 3198 | 326 / 420 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 3575 / 3199 | 327 / 421 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 3576 / 3200 | 328 / 422 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 3577 / 3201 | 329 / 423 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 3578 / 3202 | 330 / 424 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 3579 / 3203 | 331 / 425 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 3580 / 3204 | 332 / 426 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 3581 / 3205 | 333 / 427 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 3582 / 3206 | 334 / 428 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 3583 / 3207 | 335 / 429 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 3584 / 3208 | 336 / 430 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 3585 / 3209 | 337 / 431 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 3586 / 3210 | 338 / 432 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 3587 / 3211 | 339 / 433 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 3588 / 3212 | 340 / 434 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 3589 / 3213 | 341 / 435 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 3590 / 3214 | 342 / 436 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 3591 / 3215 | 343 / 437 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 3592 / 3216 | 344 / 438 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 3593 / 3217 | 345 / 439 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 3594 / 3218 | 346 / 440 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 3595 / 3219 | 347 / 441 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 3596 / 3220 | 348 / 442 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 3597 / 3221 | 349 / 443 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 3598 / 3222 | 350 / 444 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 3599 / 3223 | 351 / 445 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 3600 / 3224 | 352 / 446 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 3601 / 3225 | 353 / 447 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 3602 / 3226 | 354 / 448 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 3603 / 3227 | 355 / 449 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 3604 / 3228 | 356 / 450 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 3605 / 3229 | 357 / 451 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 3606 / 3230 | 358 / 452 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 3607 / 3231 | 359 / 453 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 3608 / 3232 | 360 / 454 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 3609 / 3233 | 361 / 455 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 3610 / 3234 | 362 / 456 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 3611 / 3235 | 363 / 457 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 3612 / 3236 | 364 / 458 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 3613 / 3237 | 365 / 459 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 3614 / 3238 | 366 / 460 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 3615 / 3239 | 367 / 461 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 3616 / 3240 | 368 / 462 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 3617 / 3241 | 369 / 463 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 3618 / 3242 | 370 / 464 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 3619 / 3243 | 371 / 465 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 3620 / 3244 | 372 / 466 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 3621 / 3245 | 373 / 467 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 3622 / 3246 | 374 / 468 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 3623 / 3247 | 375 / 469 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 3624 / 3248 | 376 / 470 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 3625 / 3249 | 377 / 471 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 本次签闭 | 3626 / 3250 | 378 / 472 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 3627 / 3251 | 379 / 473 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 3628 / 3252 | 380 / 474 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 3629 / 3253 | 381 / 475 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 3630 / 3254 | 382 / 476 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 3631 / 3255 | 383 / 477 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 3632 / 3256 | 384 / 478 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 3633 / 3257 | 385 / 479 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 3634 / 3258 | 386 / 480 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 3635 / 3259 | 387 / 481 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 3636 / 3260 | 388 / 482 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 本次签闭 | 续开文档 | 3637 / 3261 | 389 / 483 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 本次签闭 | 续开文档 | 3638 / 3262 | 390 / 484 |
| MyOS2:215:U215-01 | 维持技术待证 | 本批新增技术待证 | 3639 / 3263 | 391 / 485 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 本次签闭 | 本批新增开放文档 | 3640 / 3264 | 392 / 486 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 本次签闭 | 本批新增开放文档 | 3641 / 3265 | 393 / 487 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 本次签闭 | 本批新增开放文档 | 3642 / 3266 | 394 / 488 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 续开文档 | 本批新增开放文档 | 3643 / 3267 | 395 / 489 |
| MyOS2:216:U216-01 | 本批新增技术待证 | 本批作者首登 | 3735 / — | — |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 本批新增开放文档 | 本独审首开 | 本审原笔 | — |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 本批新增开放文档 | 本独审首开 | 本审原笔 | — |

P7 保留 66 项技术待证。MyOS2:216:U216-01 仅在 Owner 另授观察范围后，按同一构建/配置、翻译单元及装入实现、同队列锚/节点/区间端点、同次调用的顺序、前后邻接与 count、真实返回原始记录逐项重开。早期各门沿本人原条件。项目程序、编译/预处理/链接、Graphviz、QEMU、实机、真实 I/O、安全测试和完整本地 P9 均 NOT_RUN。本席只形成本机独审私有原件；Git 与原 PR 的发表归 MYOS2-A-X16。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-216　01a28fad-39db-7711-809f-7c671135caf1　gpt-6.2-astra / max　UNATTESTED　2026-12-20T03:20:23+08:00。
