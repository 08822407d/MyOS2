---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SWAB-TYPED-OBJECTS-172
record_type: independent_mainline_review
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
- agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/kernel-swab-typed-objects.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/kernel-swab-typed-objects-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/evidence.md
status: final
open_questions: []
reviewed_commit_short12: d4a41069d1f8
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
D00: []
closed_items:
- R170-01
independent_reviewer: MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-172
reviewer_client: gpt-6.2-astra / max
author_P6: 13/13/0
independent_recheck_P6: 13/13/0
actual_exec_G04: PASS
lead_writeback_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第172批主线裁定

**172 正式裁定 PASS_PENDING_LOCAL，九行给定对象通过有界验收。R170-01 已判闭，本轮 D00 为空。** [冻结六件](https://github.com/08822407d/MyOS2/tree/d4a41069d1f8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172) · [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7306634999)

在五行单对象模型和四行数组模型中，独审从固定源码重建了 21 次元素取值、16 次赋值、10 次数组条件判断和 6 次局部指针递增。主线另按字节位置计算九行的全数组，逐判断核对计数、元素下标和有效赋值，并与冻结 facts 逐项比较。十三个正式窗及五十二个普通定位已逐字对照固定 Git。图的 92 个节点、133 条边及六件归属通过独审，实际目标的类型选择、访存和运行仍待相应阶段。

170 主文的两个来源字段从 11 项补齐到 16 项，证据件的两个字段从 17 项补齐到 18 项。主线另从 171 的旧数组求集合差，得到原主审和四个类型头、原公约，结果与独审相同。170 证据的全部 66 个定位所涉 16 个直接来源均在修订清单内。至此，170 逐件元数据、消费目录与首次取证来源三部分全部可交接，正式关闭 CORE-KERNEL-BYTEORDER-24-48-170::R170-01。旧件保持原字节。

172 初次本机包清单按上一批号推算了 171 闭案后缀；正式发令及检查账承接的是 R170-01。两个后缀在本轮作者回执及更早的 PR17 历史中均为零。此次公开裁定采用正式发令指向的 D00_170_CLOSED。初始包保留原样；后继本机包从已发表的负标记取值，D00 为空时省去待判闭项。

X14a 编写并自检，父任务 X14 逐字节发表。作者从固定 Git 和父任务取得的 GitHub 原始响应完成本人回读并 STOP_WRITING。X14b 以独立上下文复核固定源码与成品，主线采纳范围见上文。后继工作按同轮正式发令进入下一批。[第173批合同](../243-kernel-endian-arith-arrays-contract.md) · [检查点](../checkpoints/2026-12-01-typed172-reviewed-endian173.md)

以下保留 X14b 独审原文。原报告的 SHA-256 短12 为 `d47e9d69c6ae`。

---
task_id: MYOS2-LEAD-002-CODEX-REVIEW-172
track_id: MYOS2-LEAD-002
record_type: independent_review_recommendation
evidence_class: FIXED_SOURCE_MODEL_AND_RETAINED_PUBLICATION_BYTES
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / Max
reviewer: MYOS2-A-X14b
client_selected_effort: max
backend_model_and_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
base_snapshot: time
source_pin_short12: a039d9803ade
lead_short12: 1c25020322d1
reviewed_exec_short12: d4a41069d1f8
only_parent_short12: 49d0d76e3c26
inputs_read:
  - agent-workspace/README.md
  - agent-workspace/conventions.md
  - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  - agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
  - agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
  - agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
  - agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
  - agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
  - agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
  - agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
  - agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
  - agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/00-handoff.md
  - agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md
  - agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
  - agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
  - agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
  - agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-OUTPUT-CAPACITY-167-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/facts-and-boundaries.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/MANIFEST.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/deferred-findings.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/evidence.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/kernel-swab-scalar-permutations-paths.dot
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/kernel-swab-scalar-permutations.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/MANIFEST.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/deferred-findings.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/evidence.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/facts-and-boundaries.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/kernel-swab-typed-objects-paths.dot
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/kernel-swab-typed-objects.md
  - agent-workspace/tasks/00-gpt-task-protocol-v2.md
  - mykernel/debug/panic.c
  - mykernel/include/linux/kernel/asm-generic/int-ll64.h
  - mykernel/include/linux/kernel/asm-generic/unaligned.h
  - mykernel/include/linux/kernel/ctype.h
  - mykernel/include/linux/kernel/hex.h
  - mykernel/include/linux/kernel/swab.h
  - mykernel/include/linux/kernel/types.h
  - mykernel/include/uapi/asm-generic/int-ll64.h
  - mykernel/include/uapi/linux/swab.h
  - mykernel/include/uapi/linux/types.h
  - mykernel/lib/ctype.c
  - mykernel/lib/digit/hexdump.c
  - mykernel/lib/printf/vsprintf.c
  - mykernel/scripts/options_flags.cmake
local_evidence:
  - snapshots/guidance/reading-ranges.json
  - snapshots/guidance/review-kit/FULL-RULES.md
  - snapshots/round-171/after-lead/objects/
  - snapshots/round-171/comment-lead-17-markers.json
  - snapshots/round-171/comment-lead-17-request.json
  - snapshots/round-171/comment-lead-17-response.json
  - snapshots/round-172/package.json
  - snapshots/round-172/state.json
  - snapshots/round-172/initial-g00/
  - snapshots/round-172/before-exec/
  - snapshots/round-172/after-exec/
  - snapshots/round-172/author-handback.json
  - snapshots/round-172/author-notes/X14a-prepublication-check.json
  - snapshots/round-172/comment-exec-17-request.json
  - snapshots/round-172/comment-exec-17-response.json
status: final
formal_recommendation: PASS_PENDING_LOCAL
technical_recommendation: PASS_BOUNDED_SOURCE_MODEL
recommend_close: [CORE-KERNEL-BYTEORDER-24-48-170::R170-01]
recommended_D00_after_mainline_adoption: []
new_return_items: []
author_P6: 13/13/0
independent_recheck_P1: 0
independent_recheck_P6: 13/13/0
new_review_P6: 0/0/0
actual_exec_G04_at_retained_snapshot: PASS
full_local_P9: NOT_RUN
project_execution: NOT_RUN
open_questions:
  - U172-01：实际 typedef、include、架构与编译器分支和生成代码。
  - U172-02：真实输入对象、目标机访问与运行结果。
---

# MyOS2 第 172 批独立验收建议

**建议 X14 接收正式交付为 `PASS_PENDING_LOCAL`，接收三个专题为 `PASS_BOUNDED_SOURCE_MODEL`，关闭 `CORE-KERNEL-BYTEORDER-24-48-170::R170-01`。** 两份历史清单各自保留了原有路径，补入的五项和一项均有旧原件依据。主线采纳后建议 `D00=[]`。九个正常对象的数值、所有数组中间态、六件归属和实际发表均通过本席复核。完整本地 P9 及两个现实证据缺口仍待相应阶段。

| 分项 | 本席意见 | 可消费范围 |
| --- | --- | --- |
| 五个类型化读取 | 通过 | 指定元素的值、字节排列、按值返回和读取后全数组 |
| 五行连续两次原位赋值 | 通过 | 两次内部读取返回、同一元素的两次赋值及全数组恢复 |
| 四个数组遍历 | 通过 | 每次判断的旧新计数、访问下标、元素赋值、局部指针及全数组末态 |
| 证据、图及六件归属 | 通过 | 13 个正式窗、52 个普通定位、92 个节点、133 条有类型的边及逐件目录 |
| R170-01 | 建议结案 | 170 主文 16 项、证据 18 项。可从事实或延期件取完整清单，旧件继续冻结 |
| 发表 G04 | 留存时点通过 | 固定提交、活动分支和 API Blob 同字节。PR17 唯一新增作者回执，闭案标记尚未发表 |

## 一、审阅人和固定依据

本席 MYOS2-A-X14b 独立于 242 合同的设计、作者分析、成稿和修订。本席先前审过 171 并提出本次的两处旧清单缺项。172 的复核重新读取原始文件、171 补录和本批六件。客户端本轮 `turn_context` 的 `model=gpt-6.2-astra`、`effort=max` 与 `snapshots/round-172/state.json#/reviewer_thread` 相合。服务端型号和推理强度均 `UNATTESTED`。作者 X14a／CODEX-EXEC-33 申报 Sol／Max，父任务 X14 独占发表与主线裁定。作者与审查者同属 GPT 系列。

下文路径均从本机权威根中的相应检出或 `snapshots/` 解析。Git 内容由 `repository` 按固定对象读取。`K/` 表示 `agent-workspace/lead/MYOS2-LEAD-002/`，固定 `lead@1c25020322d1`。`B/` 表示 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/`，`S/` 表示其中的 `kernel-swab-typed-objects-172/`，固定 `exec@d4a41069d1f8`。技术源码为 `time@a039d9803ade`。下列 Git 标识和注明的内容 SHA-256 均为短12。

本人读 242 L1–74（`acd59479af03`）及 171 主审新增裁定 L1–53（整件 `5a6aca316697`）。该主审 L54–260 与本人上轮交回原文逐字节相同，内容 SHA-256 为 `b5a10a4b9c9b`。171 主审 L46–48 已接收此前的 G00 补证和其余元数据项，本轮复核的历史范围即两件的 `inputs_read`。[242 合同](https://github.com/08822407d/MyOS2/blob/1c25020322d1/agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md) · [171 主审与独审原文](https://github.com/08822407d/MyOS2/blob/1c25020322d1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md)

从上轮固定 lead 到本轮只新增 242、171 主审和检查点三件。本人复核 `snapshots/guidance/reading-ranges.json` 的 31 个源索引、MA 1.1-r10.359 十五条与 `review-kit/FULL-RULES.md` 对应范围，复用本人同版读账。工作令修订后的第 30 条沿用本席先前的补读。适用版本含 `K/239-codex-local-migration/02-model-collaboration.md` L64–88（`0352bdb51fce`）、工作令 L102–122、143–145、577–598（`fa214b2e4604`）、63（`2dd70d822b3b`）、79（`3b92828411e5`）、公约（`ca21465d1319`）及 v2 任务协议（`ebb0e304cf48`）。作者的 `MANIFEST.md` L56–414 为作者本人接收和读账。

我读完下述两个 swab 头，从 242 L56–64 取输入，分别以源码掩码、独立数值字节置换复算。对每一行建立新数组，按源码语句追踪 getter、赋值、计数和局部指针。用本席自写的有界静态检查逐字段核对成品和原页。六件按字节读入、两份 YAML 完整解析、Markdown 围栏按层级解析，DOT 按文本解析。未采用作者或主线的九行期望表作为独立答案。

| S/ 冻结件 | Git Blob | 内容 SHA-256 | 字节 | LF |
| --- | --- | --- | ---: | ---: |
| `MANIFEST.md` | `56da0a88abb8` | `b0107b62cb5b` | 23961 | 668 |
| `kernel-swab-typed-objects.md` | `7436407a35e2` | `9c7b4aa1de13` | 17848 | 212 |
| `facts-and-boundaries.yaml` | `cfb3f7a9b478` | `7e5f8d9acc96` | 218823 | 7162 |
| `kernel-swab-typed-objects-paths.dot` | `0f6c58fd9fc2` | `0c37fbbff3c9` | 33106 | 256 |
| `deferred-findings.yaml` | `b171bd49f54d` | `9469e5424852` | 11832 | 257 |
| `evidence.md` | `b10dbe43dcb2` | `40e66ba2659a` | 43942 | 1171 |

共 349512 字节、9726 个 LF，六件皆有终末 LF，CR 为 0。下文以“主文、事实、图、延期、证据”指上表对应件。[固定六件](https://github.com/08822407d/MyOS2/tree/d4a41069d1f8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172)

## 二、类型化读取与原位赋值

`mykernel/include/uapi/linux/swab.h`（`cdb1158ef2ec`）L1–310 及 `mykernel/include/linux/kernel/swab.h`（`68562875007f`）L1–48 是本节固定源。每行使用独立、自然对齐、类型相符、已初始化且存活的普通数组。数值字节 0 是最低有效字节。事实 L57–69 将 `uN/__uN` 具体化为三对相符类型，具体采用 unsigned short、unsigned int、unsigned long long，承接 171 的标量模型。242 L48 给出的是位宽和无符号类型相符条件。本席只在该模型内消费这些类型名及数值。O30–O33 支持候选 typedef 链，活动 include 与目标 ABI 仍待验证。[UAPI 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/swab.h) · [公开别名和数组定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/swab.h)

| 排列 | UAPI 的 p 完整定义／通用返回行 | s 完整定义／赋值行 | 标量外层、普通函数、通用宏的行 |
| --- | --- | --- | --- |
| 整字 16 | L176–183／181 | L245–252／250 | L106–113、53–60、14–17 |
| 整字 32 | L189–196／194 | L257–264／262 | L119–126、62–69、19–24 |
| 整字 64 | L202–209／207 | L270–277／275 | L132–139、71–82、26–35 |
| HW 交换上下半字 | L217–224／222 | L285–292／290 | L156–159、84–91、37–40 |
| HB 交换各半字内的两字节 | L232–239／237 | L300–307／305 | L167–170、93–100、42–45 |

kernel 头 L13–22 将公开 p、s 名称分别映射到对应的双下划线内联函数。p 形参为 `const __uN *`，按值返回 `__uN`。在指定路径上，`return __…(*p)` 进入标量宏，普通分支把元素值传给 `__f…(val)`，再由 `___constant_…(val)` 做掩码与移位。三种整字的 builtin 开关和各自的常量测试均有源码分支。HW／HB 只有对转成 `__u32` 的实参作常量测试的这一层选择。64 位选 `__fswab64` L80 的通用整字路径。各 p、s、标量函数的架构符号及 64 位分半分支均保留条件。

五行独立 getter 皆读取下标 1。`s` 以 `__uN *` 接收同一元素，返回 void。通用体直接调用相应 `__…p(p)`，赋回地址所指元素。以下表中，getter 后的全数组等于第一列初态，两次赋值后等于最后一列。两次内部 p 返回值就是各次赋入的中间元素值。

| 行 | 初态全数组 | getter 返回 | 第一次赋值后全数组 | 第二次赋值后全数组 | 事实起始行 |
| --- | --- | --- | --- | --- | ---: |
| P16 | `1111 1280 cdef` | `8012` | `1111 8012 cdef` | `1111 1280 cdef` | 493 |
| P32 | `11111111 1234a0b1 cdefcdef` | `b1a03412` | `11111111 b1a03412 cdefcdef` | `11111111 1234a0b1 cdefcdef` | 686 |
| P64 | `1111111111111111 0180abcd3456ef09 cdefcdefcdefcdef` | `09ef5634cdab8001` | `1111111111111111 09ef5634cdab8001 cdefcdefcdefcdef` | `1111111111111111 0180abcd3456ef09 cdefcdefcdefcdef` | 927 |
| PHW | `11111111 1234a0b1 cdefcdef` | `a0b11234` | `11111111 a0b11234 cdefcdef` | `11111111 1234a0b1 cdefcdef` | 1264 |
| PHB | `11111111 1234a0b1 cdefcdef` | `3412b1a0` | `11111111 3412b1a0 cdefcdef` | `11111111 1234a0b1 cdefcdef` | 1487 |

对 `n` 个数值字节，整字反序将源位置 `i` 移到 `n−1−i`。HW 和 HB 分别移到 `i xor 2`、`i xor 1`。例如 `1234a0b1` 的低到高四字节是 `b1 a0 34 12`，HW 把低半 `a0b1` 放到高半，HB 在两个半字中分别交换两字节。三种操作的首轮赋值可由表中三个不同结果区分。每个位置映射连续应用两次均为恒等。整条路径只将给定元素的一个值送入普通标量函数，宏里的重复项使用其局部值参数。这里的“一次”指所选 C 模型中的元素取值。

## 三、数组循环与调用者结果

三个数组函数分别在 kernel 头 L24–30、32–38、40–46。数组、词数和入口下标取自 242 L61–64。各次条件旧值为零时，32 位 `unsigned int` 的 `words--` 仍把局部值变为 `ffffffff`，随后退出。旧值非零时先完成 `swabNs(buf)`，再执行 `buf++`。调用者传入的指针和计数按值传递，数组元素赋值对调用者可见。

| 行 | 各次条件的旧值→新值，末项为假 | 被赋值的下标与旧值→新值 | 本地 buf 下标轨迹 | 调用者可见的最终全数组 |
| --- | --- | --- | --- | --- |
| A0 | `0→ffffffff` | 空 | `1` | `0f0f 8001 1234 fefe` |
| A1 | `1→0, 0→ffffffff` | 2 · `1234→3412` | `2→3` | `0f0f 8001 3412 fefe` |
| A2 | `2→1, 1→0, 0→ffffffff` | 1 · `80000001→01000080`，2 · `aabbccdd→ddccbbaa` | `1→2→3` | `01020304 01000080 ddccbbaa 55667788` |
| A3 | `3→2, 2→1, 1→0, 0→ffffffff` | 1 · `0123456789abcdef→efcdab8967452301`，2 · `ff00000000000080→80000000000000ff`，3 · `1000200030004000→0040003000200010` | `1→2→3→4` | `1111111111111111 efcdab8967452301 80000000000000ff 0040003000200010` |

四行各自的初始指针下标／词数为 `1/0、2/1、1/2、1/3`。A0 全部保留，A1、A2 两端都保留。A3 的下标 0 保留，下标 3 确有赋值。末下标 4 是合法的尾后位置，最后一次假判断只更新局部计数。A3 的访问序列截至 3。事实中四行分别从 L1710、1764、1893、2129 开始，主文 L188–208 给出每次判断和每个端点。

本席逐个核对 5 次独立 p、10 次 P 行 s 内部 p 和 6 次数组 s 内部 p。21 次排列共 100 个字节位置贡献、88 个掩码与位移分项，结果与两种独立计算均相合。16 次元素赋值、10 次条件求值、6 次循环体进入与局部指针递进，与事实 L2552–2562 和主文 L212 相合。计数范围限定为给定源码路径。

## 四、R170-01 逐项判定

`B/kernel-byteorder-24-48-170/` 的两件原文均固定于 `2779a273de6a`，当时以标题起首。旧的补录在 `49d0d76e3c26:B/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml`（`edb863c0902c`）。本席从固定 Blob 重新解析 171 两个字段的原序列，和 172 的两个字段、延期件中的两份副本、主文中的有序表逐项比较。两件的 `supersedes` 均指向 171 原字段、行号和固定物件，其他追加及可移植元数据保留旧值。

| 对象 | 可复核的原依据 | 本批副本与集合复算 | 建议 |
| --- | --- | --- | --- |
| `REPORT170`，170 主文 `kernel-byteorder-24-48.md`，Blob `1af874337ff3` | 旧主文 L9、65。171 事实 L6831–6842、6855–6866。172 证据 P01、P02、P04、P05、P10、O30–O33 | 旧 11 项原序保留，新增 5 项，最终 16 项。主文 L63–101，事实 L5423–5648，延期 L53–133 | 条件满足 |
| `EVIDENCE170`，170 `evidence.md`，Blob `50cfa2b6bf1a` | 旧证据 O19 L437–445。171 事实 L7310–7327、7340–7357。172 证据 P03、P06、P07、O34 | 旧 17 项原序保留，新增 1 项，最终 18 项。主文 L103–141，事实 L5649–5826，延期 L134–214 | 条件满足 |

主文新增的第一项是 `K/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md`，取 `lead@364941dd8452` 的 `fbd027ce2a66` L29–45。其余四项取固定 time，依次为 `mykernel/include/linux/kernel/types.h` L1–8（`ef531baa8317`）、`mykernel/include/uapi/linux/types.h` L1–8（`a4b78ee2a072`）、`mykernel/include/linux/kernel/asm-generic/int-ll64.h` L8–21（`101d49bbd30f`）、`mykernel/include/uapi/asm-generic/int-ll64.h` L20–35（`14802a5ae5f4`）。证据件新增 `agent-workspace/conventions.md`，取直接 `master@e8e60cd19540` 的 `ca21465d1319` L6。六项均已在旧 170 MANIFEST 登记。

170 旧事实 Blob `00c6b9d720ff` 中的 13 个正式窗、22 个 O、16 个 R、15 个 P 共 66 段，本席将每个段号和固定 Git 片段、旧事实解析值、旧证据原围栏及新索引的旧标题／引文行逐段对齐。去重后的直接来源为 16 个。与旧 17 项清单求差，唯一漏项是上述公约。与新 18 项清单求差为空，额外保留的两项上下文为 240 合同和 169 MANIFEST。可回查 172 事实 L5827–7119 的 `old_locator_coverage`。两份清单均删除 0 项、重复 0 项。

独立取用入口是 `S/facts-and-boundaries.yaml#/corrections_170/input_list_patches/REPORT170/portable_metadata/inputs_read`，另一件把 `REPORT170` 换为 `EVIDENCE170`。两个入口分别与相邻 `appended_metadata_fields.inputs_read` 完全相同，并与延期同键清单、主文路径表一致。**建议主线关闭 R170-01 的全部剩余条件。** 已经接收的 170 G00 和 171 技术结果沿用 171 主审。作者在冻结件中保留 `mainline_close=PENDING`，正确反映其发表时权限和时序。

## 五、原字节、图和文件归属

P1 对六件逐字节查连续 40 位十六进制串，合计 0。正式标签只在证据件，共 13。逐窗核固定物理行、真实定义首尾、Git Blob、解析后的 YAML quote、原围栏、总字节、TAB、行首 TAB、LF 和源／片段的终末状态。下表字节数包含重复引用的片段，按引用次数累计。

| 类型 | 引文数及位置 | 字节 | LF | TAB | 行首 TAB 行 |
| --- | --- | ---: | ---: | ---: | ---: |
| F 正式窗 | 13，事实 L4130–4403，证据 L64–251 | 365 | 19 | 44 | 19 |
| O 普通技术与规范 | 39，事实 L4404–5129，证据 L254–898 | 6660 | 252 | 559 | 227 |
| P 普通补录依据 | 13，事实 L5130–5407，证据 L903–1171 | 13531 | 140 | 0 | 0 |

五个 p 的正式窗分别是 UAPI 头 L181、194、207、222、237。五个 s 为 L250、262、275、290、305。三个数组窗是 kernel 头 L26–28、34–36、42–44。均在各自定义体内。O37 的 `mykernel/scripts/options_flags.cmake` L81–85（`6019436417ad`）只有 4 个 LF，174 字节以 `)` 结束。O38、O39 各自到真实头文件 EOF 且带终末 LF。P03 L932–942 用四反引号包住旧证据的三反引号，内嵌 O19 属于引文内容。P13 L1152–1171 也完整保留公约内部围栏。作者 P6＝13/13/0，本席对原件独核 P6＝13/13/0，本报告新增正式窗 0，自身 P6＝0/0/0。

事实 L2563–4129、图 L30–121 的 92 个节点和 L123–255 的 133 条边全部对应。逐项核 ID、端点、语义类型、标签、条件及源定位。10 条公开别名、15 条条件架构委托、13 条源码函数调用分别表示不同语法。五种 s 都有内部 p 的返回值进入赋值表达式，再由 `DATA_WRITE` 作用于相同类型元素。数组的旧计数判断、真分支调用、void 返回控制、`buf++` 和假分支退出分别有边。整字 builtin、常量分支及 64 位分半的图边是条件记录。具体读写次数应从带选路的案例读取。

六件各有工作令要求的十一项字段及作者、发布者、模型和固定源码短标识。三件 Markdown 首部为 YAML，两件 YAML 直接为根映射，DOT L1–27 用块注释容纳 YAML。核对逐件 `inputs_read` 的仓库路径、事实与证据自身 65 个定位所用来源、170 旧引文的直接来源、按图定位消费的两个源码头及延期项的来源。历史补录中仅作上下文保留的文件与本件直接使用的原始引文分别追踪。MANIFEST L581 起的结构化目录与 L651–660 的逐件表能分别定位六件及消费范围。

## 六、实际发表与发令标记的历史差异

本席从留存的原始 GitHub 响应核对四 ref、两 PR 正文和分页讨论，再与本机固定 Git、四个工作树及跟踪引用核对。所有时间均为上海时间。

| 物证时点 | 本席所核内容 |
| --- | --- |
| 17:08:29／17:09:07 | `snapshots/round-171/after-lead/objects/` 留存基线树。172 专用 `initial-g00/` 独立留存四 ref 和讨论，`verified.json` 内容 SHA-256 为 `fad49cf70158`。旧 exec 中目标结果目录尚不存在，原 2356 个叶子可定位 |
| 17:11:37 | 作者 MANIFEST L415 起记本人回读初次快照。16 个直取评论 ID 由作者按数值列出，与父任务原记录为相同集合。临时候选目录初始为空属于当时的作者记录 |
| 17:23:21 | `snapshots/round-172/before-exec/verified.json`（`a0ed97ad652f`）。与初次的四 ref、两 PR 正文、状态、完整讨论与标记一致 |
| 17:23:36 | PR17 唯一作者回执创建，更新时间相同。本人比对请求正文、响应、后置直取和末页评论。MANIFEST、延期件和回执记 `PENDING_POST_PUBLICATION`，符合发表时点 |
| 17:23:42／17:23:49 | `after-exec/objects/verified.json`（`8e293fa52a4f`）及 `after-exec/verified.json`（`7f910149c80c`）。对象验毕，讨论与状态 G04 完成。`state.json` L79–94 归属 X14 的网络采集与 X14a 的本人回读、`READY_FOR_MAINLINE_REVIEW` 和 `STOP_WRITING` |

`d4a41069d1f8` 唯一父 `49d0d76e3c26`。本机 Git 与原始 compare 均为前进一提交、落后零，一次新增本目录六件，修改和删除均为零。旧 exec 的 2356 个非树条目逐路径、类型、模式、对象和长度相同，写后 2362。其余为 lead 1905、time 1107、直接 master 1171。六份固定提交 Contents、六份活动分支 Contents 和六份 API Blob 的解码字节全部等于固定 Git 和本机检出。六件身份与作者冻结清单相合。四个工作树在本席检查时干净。

两次写前和后置的 open PR 分页均为 2／0。PR16 open ready，PR17 open draft，两 PR 的缓存 base 均为 `de3bb1df906a`，直接 master 单列 `e8e60cd19540`。PR16 评论 9／0、reviews 1／0、行评 0。PR17 评论从 100／100／100／45／0 到 100／100／100／46／0，原 345 条的 ID、正文、创建和更新时间逐条一致。总评论四字段指纹从 `583018b258ff7c0d` 到 `ab38d45b5ce73560`。reviews 30／0、行评 0，原页一致。后置的 17 份直取评论都与所属分页相符。[唯一作者取件回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7306634999)

**发令标记与本机包初值。** 官方发令 PR17 评论 `7306270403` 正文中有四个正标记，包含上一批的 `D00_170_REMAINS_OPEN` 和本批的 `TASK_RELEASE`、`EXECUTOR_ASSIGNED`。负标记由原发令的检查账 `snapshots/round-171/comment-lead-17-markers.json` L8–11（`c8cc716aa18f`）给出，172 的闭案后缀为 `D00_170_CLOSED`。初版 `snapshots/round-172/package.json` L15（`8cae95fb3ce9`）写的是 `D00_171_CLOSED`。`state.json` L58–61 及 MANIFEST L546–554 保留了差异。本人直接在三组完整 PR17 评论正文中逐条计数，两个完整闭案字符串在三个时点各为零。写前正／负标记为 138／67，后置为 139／66，变化来自唯一作者交付标记。故应按真实发令和 `R170-01` 消费。包初值未形成另一退回项或已发表的关闭事件。[171 裁定与 172 正式发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7306270403)

本席给出的 G04 为上述留存时点的对象和发表一致性判断。`U172-01` 涉及活动 typedef、include、架构替代、编译器分支与生成代码。`U172-02` 涉及真实输入对象、目标机对齐、物理访存与实际执行。两项见延期 L215–254。本席仅写本机独审临时材料，未执行项目程序、项目脚本、预处理、编译链接、Graphviz、QEMU、硬件或真实 I/O。完整本地 P9 为 `NOT_RUN`。主线采纳及远端闭案归 X14。
