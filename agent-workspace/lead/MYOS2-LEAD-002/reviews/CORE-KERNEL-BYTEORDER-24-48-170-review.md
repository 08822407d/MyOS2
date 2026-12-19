---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BYTEORDER-24-48-170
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
- agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md
status: final
open_questions: []
reviewed_commit_short12: 2779a273de6a
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R170-01
closed_items:
- R169-01
independent_reviewer: MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-170
reviewer_client: gpt-6.2-astra / max
author_P6: 13/13/0
independent_recheck_P6: 13/13/0
actual_exec_G04: PASS
lead_writeback_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第170批主线裁定

**170 的十个给定案例及三专题通过有界复核，R169-01 已判闭。正式六件局部退回 R170-01，补齐逐件归属与消费目录，并澄清三次取证时点。** [冻结六件](https://github.com/08822407d/MyOS2/tree/2779a273de6a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170) · [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7304360366)

独审重建了 22 次读、8 次写、30 次字节赋值。主线另从固定提交对十三个正式窗和五十三个普通定位的 Markdown、YAML 与源码字节逐项比对，复算每个读回值、八次写后的完整数组及指针偏移。R169-01 的旧字段、两条错误写边和两处限定符都有固定旧 Blob、替代表和可重建的值。`CORE-KERNEL-HEX-GROUPED-FORMAT-169::R169-01` 在此判闭；原六件冻结。

`CORE-KERNEL-BYTEORDER-24-48-170::R170-01` 为局部文档退回。主文、证据和 DOT 缺逐件 YAML 头，MANIFEST 与延期记录缺工作令规定的 `evidence_class`，MANIFEST 缺少本组六件各自的消费说明。归属可以由固定提交、作者回执和现存表头查得。171 须在新增材料里给出按六个旧 Blob 定位的补充元数据及使用说明。旧文件字节和技术裁定均保留。

**主线追加核实了 G00 的输入路径。** 本机作者原核对脚本第11、79、257行分别读取 `round-170/before-exec`、其 `verified.json` 及该对象的 `at`。父任务当时的终端成功返回首次全分页取证时间 15:22:21（上海）；15:28 的作者结果保存了同一时间。`g00` 指向的是上一轮的基线，元数据时间 15:19:18，原对象回读时间 15:19:11。本轮写前再查的 15:41:04 刷新了 `before-exec`。首次的分页原件未单独封存。故可证 15:22:21 的核查确有其事，现存原页不能重新证明该时点的每个字节。后续补正并列这四个来源与时刻。独审原文保留其交回时掌握的证据，追加核证由 X14 负责。

主线一并登记上一发布版三个 lead 文件的公共来源字段。`364941dd8452` 的 169 主审（Blob `fbd027ce2a66`）、169 检查点（`3dab722d7a0e`）和 240 合同（`806c73640d6f`）均由 X14／Astra Max 于 2026-12-01 定稿，所属轨道 MYOS2-LEAD-002，固定分析输入 time@a039d9803ade。主审以 238、169 六件和 X14b 独审为据；检查点以父任务对 Git 对象、全分页讨论和正式回执的取证为据；240 以 169 裁定、显式字节读写头文件及 Owner 工作令为据。分别是有界独审裁定、发表与开工状态记录、后继任务设计。三者的历史签署、读回范围和未证项仍以原文为准，补登不修改旧 Blob。

X14a 编写并自检，父任务 X14 逐字节发表。作者从固定 Git 和父任务取得的 GitHub 原始响应完成本人回读并 STOP_WRITING。X14b 以独立上下文复核固定源码与成品，主线采纳范围见上文。后继工作按同轮正式发令进入下一批。[第171批合同](../241-kernel-swab-scalar-permutations-contract.md) · [检查点](../checkpoints/2026-12-01-byteorder170-reviewed-swab171.md)

以下保留 X14b 独审原文。原报告的 SHA-256 短12 为 `1c1a1e43eb90`。

---
task_id: MYOS2-LEAD-002-CODEX-REVIEW-170
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BYTEORDER-24-48-170
record_type: independent_review_recommendation
evidence_class: BOUNDED_STATIC_SOURCE_AND_PRESERVED_PUBLICATION_RESPONSES
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / Max
reviewer: MYOS2-A-X14b
client_selected_reasoning_effort: max
backend_model_and_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
base_snapshot: time@a039d9803ade
lead_snapshot: 364941dd8452
reviewed_exec: 2779a273de6a
only_parent: aaf492aaacbd
inputs_read:
  - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  - agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md
  - mykernel/include/linux/kernel/asm-generic/unaligned.h
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/
  - snapshots/guidance/reading-ranges.json
  - snapshots/guidance/review-kit/FULL-RULES.md
  - snapshots/round-170/g00/
  - snapshots/round-170/before-exec/
  - snapshots/round-170/after-exec/
status: final
technical_recommendation: PASS_BOUNDED_SOURCE_MODEL
delivery_recommendation: RETURN_DOCUMENTATION
R169_01_recommendation: CLOSE_BY_MAINLINE
reviewed_delivery_P1: 0
reviewed_delivery_P6: 13/13/0
new_review_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
  - 本轮指定 G00 留存物未自证作者所列 15:22:21 为另一轮原始采集时刻。
---

# MyOS2 第 170 批独立验收建议

**建议 X14 接收三个专题与十个给定案例，按 `PASS_BOUNDED_SOURCE_MODEL` 消费。建议关闭 `CORE-KERNEL-HEX-GROUPED-FORMAT-169::R169-01`。170 冻结六件的正式交付建议 `RETURN_DOCUMENTATION`，限于 G00 时点的证据归属及逐件交付记录。** 两项均有定位，见第二节。它们不改变任何给定行的字节、指针、返回类型或 169 补正值。

| 分项 | 本席意见 | 适用范围 |
| --- | --- | --- |
| BE24／LE24 读、写和双向读回，BE48 读写 | 通过 | 10 行、30 个外层操作及其 30 个内层实例，78 次元素取值、30 次赋值和 30 次局部后增 |
| 169 订正 | 三组通过，建议主线判闭 | D169_02 五个消费字段、两条旧写边的替代子图、g2/g4 数值零与 g8 单列 |
| 引文 | P1＝0，P6＝13/13/0 | 13 个定义内正式窗，另有 22 个 O、16 个 R、15 个 P 普通定位 |
| 图与事实 | 数值、类型、逐事件记录、图的两种载体一致 | 45 节点、69 边。写后读的对象须沿显式绑定或按案例的 `source_object` 确定 |
| 发表 | 在留存时点内通过 | 一提交六新增、三路六 Blob、原树、讨论及唯一作者回执。G04 读回是发表证据 |
| 正式文档与现实边界 | 局部文档退回 | 六件原样冻结。完整本地 P9、预处理、编译、链接、Graphviz、QEMU、硬件与真实 I/O 均为 `NOT_RUN` |

## 一、本人身份、读取与固定输入

本席为 MYOS2-A-X14b，canonical 为 `MYOS2-LEAD-002-CODEX-REVIEW-170`。本席未参与 240 合同设计、作者分析、实现或成稿修订。X14a／CODEX-EXEC-33 是内容作者，X14 是唯一远端发布者及主线裁定者。本席沿用同一独审任务，亲自读源和冻结件，在独立临时目录作静态文本、字节、类型与整数运算核对。双方同属 GPT 系列。要求及所选为 **gpt-6.2-astra / Max**，本人本机本轮 `turn_context` 记为 `model=gpt-6.2-astra`、`effort=max`，与 `snapshots/round-170/state.json#/reviewer_thread` 同。本席对服务端实际模型及实际推理强度均记 `UNATTESTED`。作者成品申报的是 Sol／Max。

权威根为 `/home/cheyh/projs/myos2-x14-local`。本文的 `K/` 展开为 `agent-workspace/lead/MYOS2-LEAD-002/`，固定 `lead@364941dd8452`。`S/` 为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/`，固定 `exec@2779a273de6a`。`S169/` 是同一 results 任务号下的 `kernel-hex-grouped-format-169/`，固定 `exec@aaf492aaacbd`。标作源码的行来自 `source-time@a039d9803ade`。直接 master 为 `source-master@e8e60cd19540`。实读根下 `repository` 的固定 Git Blob、树和提交，并与相应工作树及原始响应相对照。下列缩写“主文、事实、图、证据、延期”依次指表中五个具名文件。

| S/ 六件 | Git Blob 短12 | SHA-256 短12 | 字节 | LF |
| --- | --- | --- | ---: | ---: |
| `MANIFEST.md` | `294527553511` | `8b920b907df8` | 21490 | 638 |
| `kernel-byteorder-24-48.md` | `1af874337ff3` | `429ca3d7b902` | 17029 | 148 |
| `facts-and-boundaries.yaml` | `00c6b9d720ff` | `8e55f4f797c3` | 156727 | 5276 |
| `kernel-byteorder-24-48-paths.dot` | `b94b3920651e` | `a6e8b5aed69b` | 15467 | 121 |
| `deferred-findings.yaml` | `ae4a58dfd511` | `5a609ca2b249` | 12775 | 377 |
| `evidence.md` | `50cfa2b6bf1a` | `2e9916aea79c` | 34308 | 1025 |

六件共 257796 字节、7585 个 LF，各自以 LF 结束，CR 总计 0。本席从完整冻结件取字节。作者保存的 `snapshots/round-170/author-notes/X14a-prepublication-check.json#/files` 另有逐件 `terminal_LF` 和指纹，与本席数值相同。

本人本轮补读 `K/00-work-order.md` L575–598（Blob `fa214b2e4604`）、`K/240-kernel-byteorder-24-48-contract.md` L1–60（`806c73640d6f`）及 `K/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md` 主线 L1–54（整件 `fbd027ce2a66`）。该裁定 L55–338 逐字节等于本人既有 169 独审，SHA-256 短12 `1c8be2d1902b`。原文读账、范围、历史 92／93／167／168 边界及 MA／Mne 固定定位可在该附文中复核。第 30 条规定的 Astra／Max 独审、角色分离及五批节奏由实际工作令接续。

本席按 239 同一实例规则复用本人已读同版原文。`snapshots/guidance/reading-ranges.json` 的 31 个源条目以本席 169 的索引逐一复比。旧工作令 574 行是新件原字节前缀，其余索引输入同版。`ba933ff28b44..364941dd8452` 仅工作令变动和三份主线新增。十五项 MA 1.1-r10.359 原件共 103696 字节、554 LF，与本机归档成员及 `review-kit/FULL-RULES.md` 的分段再比相同，全文 103946 字节、572 行、短12 `f418cf329390`。Mne 仅接收和命名范围。本人此次核版本并补读差量，未把作者读账算作本人本次通读。独立性、同版复用、冻结和阶段 2 边界见 `K/239-codex-local-migration/02-model-collaboration.md` L52、64–88，Blob `0352bdb51fce`。

## 二、170 的两项局部文档退回

**1. G00 的原始采集时点和所列时点需要分列。** `S/MANIFEST.md` L68–72 把 `fresh_parent_snapshot_time` 记为上海时间 15:22:21，L626 又将四 ref、PR 元数据和分页归于父任务在该时点留下的材料。作者随附的 G00 账沿用此数。实际的 `snapshots/round-170/g00` 是指向 `../round-169/after-lead` 的符号链接。目标 `objects/verified.json` 记 15:19:11，目标 `verified.json` 记 15:19:18，两者的阶段均为 `after-lead`。本席读到同一组原始树、四 ref、两条 PR、分页和标记。链接本机创建记录落在 15:22，链接时间不能给目标响应重新定时。

本席又将这套 G00 与 `round-170/before-exec` 15:41:04 的四 ref、原讨论四字段、reviews、行评及标记对照，内容一致。作者的 15:28:00–15:28:01 是其所记本地回读起止。给消费者的准确口径是“采用 15:19 已留存的网络响应，后续参考／复核时间另列”。现有指定 G00 路径不足以证明 15:22:21 又采了一套四 ref 和全分页原始响应。若该时刻另有独立采集，应使其原始响应和归属可定位。此项影响前置证据的新鲜度陈述，后置发表 G04 有自己完整的 15:41 原始链。

**2. 独立文件的 YAML 归属与 MANIFEST 的逐件目录不完整。** 固定 `agent-workspace/conventions.md` L9 要求 MANIFEST 给每个文件一行说明，并说明覆盖及后续消费。L13–22 要求每个产出文件以 YAML 元数据开始。`agent-workspace/README.md` L39–41（Blob `1deef3891013`）与 `K/00-work-order.md` L143–145 的记录纪律可交叉定位。240 L52 指定六个文件并要求记录作者及发布者，239 更新了本轮身份和模型值。

- 主文 L1–5 从标题和正文开始。证据 L1–5 有作者和两个固定提交的散文说明。图 L1–4 只有主题、作者、源码／旧物的三行注释。这三件缺逐件 YAML 头，独立提取时不能从本件头部取得模型、日期、输入、状态等公约字段。169 固定件的 DOT 还可查到注释内的 YAML 头写法。
- MANIFEST、事实、延期三件有主要字段及双归属。若按工作令 L144 的扩展字段核对，事实 L44 有 `evidence_class`，MANIFEST 和延期的顶层记录缺此键。三件中已存在的作者和发布者归属正确。
- MANIFEST L528–617 载明条件、计数、待验和六新增预期，L620–638 说明接收及整体覆盖。全件没有 170 六文件逐件说明和逐件消费入口。其 `inputs_read`、`reading_ledger` 中出现的 169 文件是历史输入。本表可用于据实定位 170 包，作者外部冻结清单也保留了六件 EOF。外部清单不能给已分离的三件补上自身元数据。

建议主线把实证的时点、三件头部缺项、另两处扩展键以及六件消费目录列入局部追加记录。当前内容作者可由 MANIFEST、发表回执与 Blob 联合恢复。建议保留每个旧 Blob 的实际状况，后续补正与原件逐项关联。作者的 `new_D00: []` 和 `mainline_close=PENDING` 是冻结前的作者状态。本席提交建议，正式取号和判闭归 X14。

## 三、从固定源码重建三个专题

唯一算法头 `mykernel/include/linux/kernel/asm-generic/unaligned.h`，Blob `7afeb6f4eb15`。本人读完整 L1–155。L12–23 的 packed 成员宏提供原生取值背景。下表所列显式 helper 依数组下标和位权定义字段，外层按值传递 `p` 或 `val,p`。它们的调用路线和实际赋值均可直接在该头定位。

| 接口 | 内层定义及关键行 | 外层定义及委托 | 模型类型 |
| --- | --- | --- | --- |
| BE24 get | L85–88，表达式 L87 | L90–93，返回 L92 | `const u8 *`，返回 u32 |
| LE24 get | L95–98，表达式 L97 | L100–103，返回 L102 | `const u8 *`，返回 u32 |
| BE24 put | L105–110，写 L107–109 | L112–115，调用 L114 | `u32` 值、`u8 *`，void |
| LE24 put | L117–122，写 L119–121 | L124–127，调用 L126 | `u32` 值、`u8 *`，void |
| BE48 put | L129–137，写 L131–136 | L139–142，调用 L141 | `u64` 值、`u8 *`，void |
| BE48 get | L144–148，表达式 L146–147 | L150–153，返回 L152 | `const u8 *`，返回 u64 |

本席以 240 L37–46 的正常对象和十行作为输入。每行另建存活的 `u8[12]`，入口 `p=&array[2]`。纯读行只给相应三或六个字节，其余元素初值未指定，整次 getter 没有数组写入。每个写实例有独立的 12 字节 OUT，初值全 `a5`。写后各次读回都以原调用者的偏移 2 重新进入同一 OUT。不同写实例的输出对象彼此独立。合同给出的可读或可写跨度为 `[2,5)` 或 `[2,8)`，对象的真实长度为 12。写后形成的 5 或 8 都是同一数组中的元素位置，赋值的最高下标分别为 4 或 7。形成地址不会扩大本次获准的写跨度。

**专题一，24 位读。** 以地址递增方向三字节 `b0,b1,b2` 计，BE24 为 `b0·256²+b1·256+b2`，LE24 为 `b0+b1·256+b2·256²`。位域互不重叠，求和与源码按位 OR 相同。GIVEN 的 `u8=unsigned char` 为 8 位、int 为 32 位，`INT_MAX≥255`，每一移位左操作数提升为 int，未移位项在 OR 时提升为 int。最大单项 `0x00ff0000` 和结果 `0x00ffffff` 可表示，返回 u32 保值。读取三个元素各一次，OR 的左结合决定语法分组，各操作数的相对取值次序未指定。模型不取决于主机原生字节序。

**专题二，24 位写与异序读回。** 给定 `u32=unsigned int`。BE24 依次使用位移 16、8、原值，LE24 使用原值、8、16。右移或直取所得仍为 u32。每次赋给 8 位无符号元素，写入 `floor(v/2^s) mod 256`。`*p++` 的目的地是后增表达式的旧指针，至该完整表达式结束局部指针推进一格。三条赋值分属依源码先后完成的完整表达式。各字节回到原位权便得 `v mod 2^24`，交换读法获得低三字节的逆序。首尾字节相等恰是同序、异序读回数值相等的条件。B02 的 BE 三个未收窄右式为 `0000ff00`、`00ff0000`、`ff000001`，实际只写 `00 00 01`，高八位 `ff` 没有写入字段。

**专题三，BE48。** 给定 `u64=unsigned long long`。地址低端三项先将 u8 的值显式转为 u64，再左移 40、32、24。另三项分别在 int 中移 16、8，或以未移位项作整数提升。参与左结合 OR 时，低三项的非负 int 值按通常算术转换为 u64。最终以 u64 返回。三个易混位置依次为 BE24 的 `p[2]` 直接参与 OR，LE24 的 `p[2]<<16` 在 int 中完成，BE48 的 `(u64)p[2]<<24` 在 u64 中完成。C02 的第三字节 `80` 在最后一种表达式中贡献 `0000000080000000`。BE48 的最大单项 `0xff0000000000`、结果上限 `0xffffffffffff`。六次赋值依 40、32、24、16、8、原值进行，右式为 u64，每次按模 256 入 u8。六字节同序恢复 `v mod 2^48`。C03、C04 分别舍去最高 `beef`、`ffff`。本结论限该头所选 BE48 接口。

本人将给定字节按位权乘加、OR 及有指定位序的整数解释交叉计算。写入用整除与模分解，并用低字段的定长字节串相对照。随后从冻结件反序列化，核对每个取值的来源、项类型、转换、项值、逐层 OR 值、完整返回类型和值，以及每条赋值的源码行、未收窄右式、旧字节、目的下标、后增、保留区间与最终像。主文十行摘要、22 条逐读表、8 条逐写表分别与独立值比对。事实 L91–269 给接口及有限关系，L271–2765 给十行，L2766–2773 为汇总。主文 L61–148 有相应的人读版本。

| 240 行与输入 | 独立结果，十六进制 | 事实起始行 |
| --- | --- | ---: |
| A01 `12 34 56` | BE `123456`，LE `563412` | 271 |
| A02 `80 ff 01` | BE `80ff01`，LE `01ff80` | 422 |
| A03 `00 a5 00` | BE、LE 均 `00a500` | 573 |
| B01 `89abcdef` | BE 写 `ab cd ef`，LE 写 `ef cd ab`。两对象各同序 `abcdef`、异序 `efcdab` | 724 |
| B02 `ff000001` | BE 写 `00 00 01`，LE 写 `01 00 00`。两对象各同序 `000001`、异序 `010000` | 1162 |
| B03 `00aa00aa` | BE、LE 各写 `aa 00 aa`。同序与异序都为 `aa00aa` | 1600 |
| C01 `01 23 45 67 89 ab` | BE48 `0123456789ab`，完整 u64 为 `00000123456789ab` | 2038 |
| C02 `ff 00 80 7f 01 fe` | BE48 `ff00807f01fe`，完整 u64 为 `0000ff00807f01fe` | 2163 |
| C03 `beef123456789abc` | 写 `12 34 56 78 9a bc`，读回 `123456789abc` | 2288 |
| C04 `ffff800000000001` | 写 `80 00 00 00 00 01`，读回 `800000000001` | 2527 |

| 完整 OUT | 独立最终 12 字节 | 最后写／内层最终 p |
| --- | --- | --- |
| B01.BE | `a5 a5 ab cd ef a5 a5 a5 a5 a5 a5 a5` | 4／5 |
| B01.LE | `a5 a5 ef cd ab a5 a5 a5 a5 a5 a5 a5` | 4／5 |
| B02.BE | `a5 a5 00 00 01 a5 a5 a5 a5 a5 a5 a5` | 4／5 |
| B02.LE | `a5 a5 01 00 00 a5 a5 a5 a5 a5 a5 a5` | 4／5 |
| B03.BE、B03.LE 两个对象 | 各 `a5 a5 aa 00 aa a5 a5 a5 a5 a5 a5 a5` | 各 4／5 |
| C03.BE | `a5 a5 12 34 56 78 9a bc a5 a5 a5 a5` | 7／8 |
| C04.BE | `a5 a5 80 00 00 00 00 01 a5 a5 a5 a5` | 7／8 |

24 位有 18 次 getter、6 次 put，48 位有 4 次 getter、2 次 put。元素取值为 `18×3+4×6=78`，赋值和内层指针后增各 `6×3+2×6=30`。调用者指针的值始终保持偏移 2。上述是 C 源模型事件数，真实访存次数与生成的指令仍待实证。

## 四、R169-01 按旧字段逐项判闭

169 真实主审 L39–45 确定一项局部退回及附带的限定符澄清。逐项替代现见 S/ 主文 L7–59、事实 L4781–5273、证据 L483–1025、延期 L47–338。旧物定位均带 `aaf492aaacbd`、旧文件、旧 Blob、行、旧字段或节点／边、P 号。本人读取固定旧 Blob，核每一映射的取值与行、15 个 P 定位的文本、各新边 ID 以及 R 引文。作者只记 `mainline_close=PENDING`，其权限与 240 相符。

**D169_02 可以关闭。** `S169/kernel-hex-grouped-format.md` L75–77 定义列，L90 原为 `18／18`（`4464711bcdd8`）。`S169/facts-and-boundaries.yaml` L2597、2602、2635–2637（`667109dead37`）依次给许可、格式化次数、整数游标、含 end 的旧指针字段及最高写。新的消费值依次是 **18、0、18、17、17**，成对展示为 `18／17`。证据 R01–R06。固定 `mykernel/lib/digit/hexdump.c`（`44e5a2adf92a`）L136 的 `lx` 为 int。六个输入 `41..46` 走 L192–205 的标量路径，末字节高低分别写在 15、16。空格门须许可至少 19，实际 18，转入 L225–228。NUL 用旧下标 17，整数后增至 18。此行没有进入建立格式化器 `end` 的 `mykernel/lib/printf/vsprintf.c`（`7a3786ed49c0`）L2651–2652。可见串 `41 42 43 44 45 46`，NUL@17，18 次写，返回 17，`OUT[18,131)` 的 113 字节均为 `7e`。这同事实 L4789–4920 的最终像及退出顺序相符。

**两条旧 DATA_WRITE 可以关闭。** 旧 DOT `S169/kernel-hex-grouped-format-paths.dot`（`6fb38eec4c5f`）L118、131，旧事实 L2994–2997、3046–3049，原写者分别是 `lib.digit.scalar_digits` 和 `lib.digit.ismask`。六个相关旧节点有双定位，旧 DOT L40、44–48 与旧事实 L2711–2713、2723–2737。本席对照旧节点 ID、标签、类型，对照每条旧边的起止、类型和标签，再取新图 L107–120 和新事实 L4921–5181 的替代表。

- R-G01／02 由高、低半字节表给字符值，R-G03／04 由实际赋值写 OUT。固定 `mykernel/include/linux/kernel/hex.h` L7–9（`595df1c69486`），hexdump.c L17–18、197、200。例 `ch=46`，索引 4、6，写字符字节 `34`、`36`。
- R-G05–10 分开 ASCII 范围、短路、分类表位及打印条件。R-G11–13 把条件、真支字符和选择值接至赋值。R-G14 从 hexdump.c L220 的赋值写 OUT。固定 `mykernel/include/linux/kernel/ctype.h` L12–23、29–37（`52d748164a42`），`mykernel/lib/ctype.c` L20（`cc61818186e2`），hexdump.c L216–224。给定 `ch=47` 是十六进制，表下标为十进制 71，得到 `_U=01`，打印掩码 `97`，选 `47`。假支为点字符。两个旧宏的写者身份由这 14 条替代边分解清楚。

**两个零与 g8 对照可以关闭。** 旧事实 L167、202 反序列化出的 `decoder_qualifier` 均为字符串 `'0'`，L237 为字符串 `L`。新事实 L5182–5267 对 g2/g4 逐项 `supersedes` 到旧字段，给出 YAML int **0**，对应 C 中 `char qualifier` 所存的零值。g8 单列为保留参考，`supersedes` 空，值为单字符 `L`。固定 vsprintf.c L2420、2503、2507–2510，L2542–2548 的小写 x 标志，L2571–2572、2586–2589 的类型分支。g2/g4 是 `FORMAT_TYPE_UINT`，g8 是 `FORMAT_TYPE_LONG_LONG`。引用 R13–R16 和 P13–P15。各行数值返回、169 其余给定模型和当年 P6 仍依 169 裁定。

三组均具人读说明、机器可读值、固定源位置与旧物映射。**主线可以关闭 R169-01。** 167、168、169 原件冻结。R168-01 的七项已由 169 主线判闭，168 原 evidence 没有终末 LF 的提示单列于 169 主审 L35–37、新延期 L348，继续作历史非阻断提示。

## 五、证据、图及实际消费方法

本人在六件原始字节上扫描 40 位十六进制串，逐件 0 命中。正式标签原文仅在证据内，实际 13。对每个 F/O/R/P 先按固定 Git 路径和物理行取原始字节，再比 facts 中反序列化的 `quote`、证据围栏正文、标示的 Blob、总行数、取段行、字节数、TAB 数、行首 TAB 行数、LF 数、段尾 LF、源 EOF LF 和是否触及 EOF。正式窗另逐一核符号、定义边界、1–5 行及标签紧跟围栏。P1 与 P6 属原交付的独立复核。本次报告新增正式窗 0，本报告自身 P6＝0/0/0。

| 账项 | 证据与事实范围 | 独立计量 |
| --- | --- | --- |
| F01–F13 | 证据 L9–186，事实 L3521–3794 | 594 字节、22 LF、45 TAB。13 个正式窗均命中 |
| O01–O22 | 证据 L191–481，事实 L3795–4197 | 2697 字节、91 LF、149 TAB。全为普通定位 |
| R01–R16 | 证据 L496–773，事实 L4198–4498 | 3459 字节、134 LF、229 TAB。补正的固定源原文 |
| P01–P15 | 证据 L776–1025，事实 L4499–4780 | 4366 字节、116 LF、0 TAB。来自三个固定 169 Blob |

F01–F13 在 `unaligned.h@7afeb6f4eb15` 的实际行依次为 **87、92、97、102、107–109、114、119–121、126、131–133、134–136、141、146–147、152**，分别落入第三节所列 12 个定义。同一 BE48 内层写定义按合同拆成两个窗。没有额外正式窗。原件作者自报 P6＝13/13/0，本席复核 13/13/0，五十三个普通定位单列。

O01–O14 覆盖 packed 背景、签名和头文件真实末行。类型文本 O15–O18 来自 `mykernel/include/linux/kernel/types.h` L1–8（`ef531baa8317`）、`mykernel/include/uapi/linux/types.h` L1–8（`a4b78ee2a072`）、`mykernel/include/linux/kernel/asm-generic/int-ll64.h` L8–21（`101d49bbd30f`）、`mykernel/include/uapi/asm-generic/int-ll64.h` L20–35（`14802a5ae5f4`）。O19 与 direct master 及 lead 公约 L6 字节相同。O20 为 time 的 `mykernel/scripts/options_flags.cmake` L41（`6019436417ad`），O21 为 `mykernel/debug/panic.c` L79（`2e9d5b195559`），取 MANIFEST 启动句／两条金丝雀实查，两个 time 行在 direct master 对应文件中均未命中。O14 触到有 LF 的头文件结尾。O22 的 CMake L81–85 触到无终末 LF 的源文件，174 字节、4 LF、4 TAB，最后一个字节为 `)`。证据 L473 明说围栏前的排版换行，事实的原文保留末字节。

图与事实 L2774–3520 中的节点及边逐条相同，含唯一 ID、起止、类型、标签及定位。34 个新主题节点、55 条新主题边，11 个 169 替代节点、14 条替代边。六条 `DIRECT_CALL` 是各外层到对应内层。三个 `POINTER_ADVANCE` 表示局部状态。六条 `DATA_WRITE` 分成三条本批实际 byte assignment 和三条 169 helper 的实际赋值。三条 CASE_SEQUENCE 边体现给定案例的写完再读。事实的逐案例层给出具体的输出对象和上一个 put ID，三种 helper 的六条通用数组取值边不得拿来当作六次实际读取事件。

**对读源作机器查询时须多沿一条绑定。** 图 L9 的 `given.readback` 标作 `CASE_SEQUENCE`。图 L55、63、91 的三条 `ARRAY_VALUE_READ` 直接从该节点出发。L106 另有 `given.out → given.readback` 的 `OBJECT_BINDING`。事实 L2789–2792、3042–3048、3098–3104、3294–3300、3405–3410 同构。只筛“从 ARRAY_OBJECT 直接出发的读边”会漏掉三条读回路径。沿绑定再取读边，或者以 `operations[].source_object / after_completed_put` 连接，便能恢复对应的实际 OUT 和写后时序。给定对象与顺序可恢复，列此项为图的消费条件。

## 六、发表一致性、作者声明与现实未证

作者把 `P1=0`、`P6=13/13/0`、补正待判及 `actual_G04=PENDING_POST_PUBLICATION` 写在冻结件和唯一作者回执。X14 代发表。父任务 `snapshots/round-170/state.json#/author_final_readback` 登记 X14a 本人回读、`READY_FOR_MAINLINE_REVIEW` 和 `STOP_WRITING`。本人核的是留存的原始响应及 Git，作者本人具体阅读动作依其署名记录归属。冻结件 L584–607 的待核时态与后置 G04 分属不同时间。[240 发令及 169 主审入口](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7303893598) · [170 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7304360366)

本席取 `snapshots/round-170/before-exec/` 及 `after-exec/` 的原始 JSON，独立核四 ref、两 PR 完整分页、11 个直取评论、commit、compare、五棵树、每件的固定 Contents／活动分支 Contents／API Blob。base64 解码后与本地固定 Git 及工作树逐字节相等。父任务对象核验时点为 15:41:24，讨论及 G04 时点 15:41:30，上海时间。作者回执创建与更新均为 15:41:18。本文没有再次联网取样。

- 唯一执行提交 `2779a273de6a` 的唯一父为 `aaf492aaacbd`。compare 为前进 1、落后 0、总提交 1，六个 A，修改 0、删除 0。源树、lead、master 及原 exec 的 2344 个非树条目逐路径、模式、类型、对象 ID、大小相符。新 exec 2350，lead 1899，time 1107，直接 master 1171。旧 167 六件及接续一件、168 六件、169 六件均包含在冻结集。本席抽取末次状态时四个工作树干净。
- 开放 PR 原始列表两页为 2／0，仅 PR16 和 PR17，分别为 open ready／open draft。两 PR 的标题、正文、基分支及缓存 base `de3bb1df906a`、合并状态与发表前相同。四 ref 中直接 master 为 `e8e60cd19540`，与 PR 的缓存 base 分列。
- PR16 评论分页 7／0、reviews 1／0、行评 0。PR17 评论由 100／100／100／41／0 变为 100／100／100／42／0，原 341 条的 ID、正文、创建及更新时刻逐条相同。reviews 30／0、行评 0。前后 PR17 原讨论四字段指纹从 `fad29a7bf6fb15ec` 变为 `3f984deb2cfae7c1`，仅最后新增作者回执。PR16 指纹 `cbaca24b8c699059` 两次相同。
- PR17 发表前 127 个正标记各一次、66 个负标记无命中。后置为 128／65，唯一变动是作者 `FORMAL_DELIVERY`。PR16 导航 7303901951 和 PR17 主线发令 7303893598 均能由直取与分页互证。发布请求、发布响应、直取及分页尾项的作者正文相同。上述发表一致性覆盖所留响应时点，正式语义裁定仍归主线。

源码模型可以消费的关系包括给定边界内的位权、类型、低字段、序列化字节、同序与异序读回、实际赋值及局部指针位置。延期 L349–365 的 `U170-01` 涉实际 include、条件及活动 typedef，`U170-02` 涉真实对象生命期、可访问性、对齐、ABI、生成指令和物理访问。二者只作为现实证据缺口。本人只用了自写有限静态核对和只读 Git／本地原始响应。完整本地 P9、项目程序及项目脚本、预处理、构建、链接、Graphviz、QEMU、实机和真实设备 I/O 均未执行。本席未写 Git、未接触远端写入口、未改六件或设计后继批次。

本轮独审交回 170 有界技术通过、R169-01 建议判闭及两项局部文档退回。建议供 X14 主线采纳，正式裁定从主线实际发表及回读取得。
