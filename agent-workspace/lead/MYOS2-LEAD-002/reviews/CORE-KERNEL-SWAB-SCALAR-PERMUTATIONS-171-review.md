---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171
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
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/kernel-swab-scalar-permutations.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/kernel-swab-scalar-permutations-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/evidence.md
status: final
open_questions: []
reviewed_commit_short12: 49d0d76e3c26
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R170-01
closed_items: []
independent_reviewer: MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-171
reviewer_client: gpt-6.2-astra / max
author_P6: 13/13/0
independent_recheck_P6: 13/13/0
actual_exec_G04: PASS
lead_writeback_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第171批主线裁定

**171 三专题及九个整数通过有界验收。正式裁定 RETURN_DOCUMENTATION，R170-01 仅余两份旧件的来源清单。170 的 G00 补证已接收。** [冻结六件](https://github.com/08822407d/MyOS2/tree/49d0d76e3c26/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171) · [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7305641849)

X14b 从固定源码独立重建 42 次宏求值、144 个掩码与移位分项，逐项核对九行结果、75 个节点和 146 条边。主线另对九个数值、两个 32 位局部排列的组合及 64 位分半合成作了复算，逐字核对十三个正式窗和四十三个普通定位。可按给定无符号位宽和条件分支使用这些结果。实际架构选路、编译和硬件结果仍待验证。

主线逐个检查了 170 的六个旧 Blob、原有必需字段、缺项、追加字段与用途。171 自身六件的归属和消费目录通过。170 的首次取证、作者取数、后续刷新均已有相应归属，首批原页当时未另存的限制已如实记载。R170-01 的这些部分接收。

R170-01 仍有两个字段需要修订。170 主文第 9 行引用 169 主审，第 65 行引用 O15–O18 的四个类型头，这五个路径在 171 为该件追加的两个输入清单中均缺。170 证据 O19 从直接 master 的公约第 6 行取原句，171 为该件补录的两个清单均缺该公约。172 须在新增件中给出可独立提取的完整清单，连同原字段、固定指纹与证据定位。已接受的 G00、170 与 171 的给定数值可继续消费。旧件冻结。

X14a 编写并自检，父任务 X14 逐字节发表。作者从固定 Git 和父任务取得的 GitHub 原始响应完成本人回读并 STOP_WRITING。X14b 以独立上下文复核固定源码与成品，主线采纳范围见上文。后继工作按同轮正式发令进入下一批。[第172批合同](../242-kernel-swab-typed-objects-contract.md) · [检查点](../checkpoints/2026-12-01-swab171-reviewed-typed172.md)

以下保留 X14b 独审原文。原报告的 SHA-256 短12 为 `b5a10a4b9c9b`。

---
task_id: MYOS2-LEAD-002-CODEX-REVIEW-171
track_id: MYOS2-LEAD-002
record_type: independent_review_recommendation
evidence_class: FIXED_SOURCE_MODEL_AND_RETAINED_PUBLICATION_BYTES
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / Max
date: '2026-12-01'
date_timezone: Asia/Shanghai
base_snapshot: time
source_pin_short12: a039d9803ade
lead_short12: 1f5946b93eb1
reviewed_exec_short12: 49d0d76e3c26
sole_parent_short12: 2779a273de6a
reviewer: MYOS2-A-X14b
client_selected_effort: max
backend_model_and_effort: UNATTESTED
inputs_read:
  - README.md
  - agent-workspace/tasks/00-gpt-task-protocol-v2.md
  - snapshots/guidance/reading-ranges.json
  - snapshots/guidance/review-kit/FULL-RULES.md
  - agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md
  - agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
  - agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTEORDER-24-48-170-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  - agent-workspace/conventions.md
  - mykernel/include/uapi/linux/swab.h
  - mykernel/include/linux/kernel/swab.h
  - mykernel/include/linux/kernel/types.h
  - mykernel/include/uapi/linux/types.h
  - mykernel/include/linux/kernel/asm-generic/int-ll64.h
  - mykernel/include/uapi/asm-generic/int-ll64.h
  - mykernel/scripts/options_flags.cmake
  - mykernel/debug/panic.c
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/
  - snapshots/round-170/mainline-notes/G00-provenance.json
  - snapshots/round-170/author-notes/G00-input-reader.py
  - snapshots/round-170/author-notes/X14a-g00.json
  - snapshots/round-169/after-lead/
  - snapshots/round-170/before-exec/
  - snapshots/round-170/after-lead/objects/
  - snapshots/round-171/initial-g00/
  - snapshots/round-171/before-exec/
  - snapshots/round-171/after-exec/
  - snapshots/round-171/author-handback.json
  - snapshots/round-171/comment-exec-17-request.json
  - snapshots/round-171/comment-exec-17-response.json
  - snapshots/round-171/state.json
status: final
technical_recommendation: PASS_BOUNDED_SOURCE_MODEL
formal_recommendation: RETURN_DOCUMENTATION
R170_01_recommendation: KEEP_OPEN_ONLY_FOR_TWO_INPUTS_READ_LISTS
independent_recheck_P1: 0
independent_recheck_P6: 13/13/0
new_review_P6: 0/0/0
publication_at_retained_snapshot: PASS
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
  - 170 主文与 evidence 的逐件 inputs_read 尚缺六个可由固定旧件证明的路径，详见第二节。
---

# MyOS2 第 171 批独立验收建议

**建议 X14 接收三个专题与九个纯整数案例，技术裁定 `PASS_BOUNDED_SOURCE_MODEL`。正式交付建议 `RETURN_DOCUMENTATION`。** 遗留限于 R170-01 中两份旧件的补充元数据。170 主文的 `inputs_read` 漏五个固定来源，170 证据件漏一个。建议保持该项局部开放。来源归属、六件目录、170 G00 的时间线和 171 的实际发表均可先接收。

| 分项 | 本席意见 | 可消费的证据 |
| --- | --- | --- |
| 整字反序、32 位局部交换、64 位条件路线 | 通过 | 九行全部输入、定宽中间值与返回值。42 个宏求值记录、144 个掩码与移位分项 |
| 图与结构化事实 | 通过 | 75 节点、146 条带类型及条件的边，两个分半调用点有各自的实参与返回 |
| 引文 | 通过 | 六件 P1＝0，正式 P6＝13/13/0。另核 43 项普通引文 |
| 171 六件自身归属及目录 | 通过 | 六个开头均可解析，DOT 使用首部块注释。MANIFEST 的六行目录可逐件消费 |
| R170-01 | 部分通过 | G00、旧对象、原缺项、补充分类及六件消费目录通过。两份独立取出的 `inputs_read` 须补列下文六个路径 |
| 发表一致性 | 在留存时点内通过 | 唯一父、一提交六新增、三路六 Blob、旧树和原讨论，以及唯一作者回执 |

## 一、固定输入、本人读取及方法

本席为 MYOS2-A-X14b／MYOS2-LEAD-002-CODEX-REVIEW-171。本人未参与 241 合同设计、作者分析、成稿或修订。本次要求及客户端选择均为 **gpt-6.2-astra / Max**。本席当前本机 `turn_context` 的 `model=gpt-6.2-astra`、`effort=max` 与 `snapshots/round-171/state.json#/reviewer_thread` 一致。服务端实际型号和推理强度均 `UNATTESTED`。X14a／CODEX-EXEC-33 编写六件，成品申报客户端 Sol／Max。X14 是唯一远端发布者和最终裁定者。本席与作者同属 GPT 系列。

本文 `K/` 为 `agent-workspace/lead/MYOS2-LEAD-002/`，固定 `lead@1f5946b93eb1`。`S/` 为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/`，固定 `exec@49d0d76e3c26`。`S170/` 为同一任务目录的 `kernel-byteorder-24-48-170/`，固定 `exec@2779a273de6a`。源码定位在 `time@a039d9803ade`。本席取本机权威根的 `repository` 固定对象，核 `lead`、`exec`、`source-time` 及直接 `source-master@e8e60cd19540`，另取根下保留的原始响应。以下 Git 标识均为短12。[241 合同](https://github.com/08822407d/MyOS2/blob/1f5946b93eb1/agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md) · [170 主线裁定](https://github.com/08822407d/MyOS2/blob/1f5946b93eb1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTEORDER-24-48-170-review.md)

本轮实读 241 L1–61（Blob `b7fcb61c5c4a`）、170 主审 L1–56（整件 `191499683657`），接受 L49 的主线追加取证。L57–241 与本人上轮报告逐字节相等，SHA-256 短12 `1c1a1e43eb90`。从上轮固定 lead 到本轮固定 lead 只有合同、主审和检查点三件新增。本人对照 `snapshots/guidance/reading-ranges.json` 的 31 个源索引，沿用本人同版读账，工作令第 30 条已在 170 补读。MA 1.1-r10.359 十五条与 `review-kit/FULL-RULES.md` 对应范围同字节。239 分工 L64–88（`0352bdb51fce`）、工作令 L143–145、577–598（`fa214b2e4604`）、63（`2dd70d822b3b`）、79（`3b92828411e5`）、公约 L9、13–22（`ca21465d1319`）及技术窗协议沿用本人已读版。作者的读账和父任务的历史取证各归其本人。

本人从 241 L45–47 的九个输入和固定源码取掩码、位移、分支及类型。一路按掩码求各项，另一路按源字节位置投到目标位置，两路分别求值。随后读冻结件，反序列化 YAML 并逐项比对正文、图和原始引文。对 R170-01 还从旧证据原文反查补录表实际列出了哪些输入。自写检查仅处理本地固定文本、对象、分页和有限整数。项目及作者的脚本均只作为适用的文本输入。

| S/ 冻结件 | Git Blob 短12 | SHA-256 短12 | 字节 | LF |
| --- | --- | --- | ---: | ---: |
| `MANIFEST.md` | `e8a0259f66f0` | `0c2b541d2e2a` | 23943 | 670 |
| `kernel-swab-scalar-permutations.md` | `1decb7840bb8` | `23afb13f8bd4` | 23680 | 200 |
| `facts-and-boundaries.yaml` | `edb863c0902c` | `e7f4e2e798b6` | 225886 | 7530 |
| `kernel-swab-scalar-permutations-paths.dot` | `9c3df0a83c26` | `1a6d50612091` | 34066 | 262 |
| `deferred-findings.yaml` | `38f718aed212` | `68454ac9230b` | 13307 | 393 |
| `evidence.md` | `8bf2fdf8e31f` | `1c3969d9d058` | 42062 | 1071 |

六件合计 362944 字节、10126 个 LF，各自有终末 LF，CR 计 0。下文“主文、事实、图、延期、证据”依次指上表对应的五件。

## 二、R170-01 的接受范围与遗留

240 当批技术结论及 R169-01 已由 170 主线正式接受和判闭。241 L29–33 要求给旧主文、证据和图补可独立取用的元数据，给旧 MANIFEST、延期补 `evidence_class`，另列六件目录和 G00 来源。本人逐个读取 `2779a273de6a` 的六个旧 Blob，将真实头部、全部顶层键名、十一项要求字段的实有值及缺项，与新事实 L6604–7367 的 `old`、`supersedes`、`appended_metadata_fields`、`portable_metadata` 和延期 L50 起的对应索引核对。

| S170/ 旧件 | 旧 Blob | 171 事实中该件的起始行 | 分项建议 |
| --- | --- | ---: | --- |
| `MANIFEST.md` | `294527553511` | 6613 | 原有十个必需字段，补 `evidence_class`。保留作者冻结时状态，通过 |
| `kernel-byteorder-24-48.md` | `1af874337ff3` | 6784 | 原始标题起首，十一项均为追加。归属、分类、入口通过，输入清单缺五个来源 |
| `facts-and-boundaries.yaml` | `00c6b9d720ff` | 6877 | 原有十一项完整，正确保留旧分类并补消费说明，通过 |
| `kernel-byteorder-24-48-paths.dot` | `b94b3920651e` | 7025 | 原为三行散文注释。新增十一项，选列来源覆盖旧图节点与边引用的源文件，通过 |
| `deferred-findings.yaml` | `ae4a58dfd511` | 7118 | 原有十个必需字段，补 `evidence_class`，历史待判及现实边界清楚，通过 |
| `evidence.md` | `50cfa2b6bf1a` | 7263 | 原始标题和散文归属起首，已补十一项，输入清单缺一份直接逐字引用的公约 |

旧文件路径、固定提交、Blob、字节、物理行、终末 LF 和 `supersedes` 六组均正确。171 主文 L68–75 给六件各自的覆盖、入口和受限用途，事实与延期有同一组消费说明。新增元数据标示“旧 MANIFEST 已记录路径中按本件主题补选”，能区分已补录的字段和当时原件实有字段。各旧件身份和冻结状态可以据此消费。

**遗留的是两份 `inputs_read` 的内容。** `agent-workspace/conventions.md` L20 把它定义为实际读过的仓库路径。241 L31 要求补录元数据可随旧件独立取用。171 主文 L66 将这组表称为可独立取出的完整元数据。本人只将旧件明确使用且已在 170 作者读账中出现的来源列为缺项。

1. **170 主文少五个路径。** 170 主文 L9 直接引用 169 主线裁定，L65 明指 O15–O18 的类型候选链。171 事实 L6831–6842 的追加清单与 L6855–6866 的可独立提取清单均只有 11 条，均漏下表五项。旧 MANIFEST L24、29–32 已记录这些输入。

   | 缺少的仓库路径 | 固定位置及内容身份 |
   | --- | --- |
   | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md` | 旧主文 L9 链接指向 `lead@364941dd8452`，Blob `fbd027ce2a66`，裁定在 L29–45 |
   | `mykernel/include/linux/kernel/types.h` | `time@a039d9803ade`，L1–8，`ef531baa8317`，旧 O15 |
   | `mykernel/include/uapi/linux/types.h` | 同一 time，L1–8，`a4b78ee2a072`，旧 O16 |
   | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | 同一 time，L8–21，`101d49bbd30f`，旧 O17 |
   | `mykernel/include/uapi/asm-generic/int-ll64.h` | 同一 time，L20–35，`14802a5ae5f4`，旧 O18 |

2. **170 证据件少公约。** `S170/evidence.md` L437–445 的 O19 逐字引用 `master@e8e60cd19540:agent-workspace/conventions.md` L6，Blob `ca21465d1319`。旧 MANIFEST L33 已登记。将旧证据全部 13+53 个定位的源路径去重，与 171 事实 L7340–7357 的 17 项 `portable_metadata.inputs_read` 做集合差，唯一缺项即 `agent-workspace/conventions.md`。同一遗漏见 L7310–7327 的追加字段。

这六个路径在原包或主线材料中可以恢复。直接用上述两份补录字段建立文件级来源索引，会漏掉已知的历史裁定、候选类型源和公约。**建议 R170-01 保留这一个局部条件，待两件的追加清单与可独立提取清单均覆盖已证来源后，由主线判闭。** 此项不影响 170 的十行或 171 的九行，也不影响 171 自身事实及证据文件引用的路径完整性。没有提出新的数值模型退回项。

**G00 来源补正通过。** 本席读 170 主审 L47–49、新主文 L77–91、新事实 L7368–7489、新证据 P07–P10、L01–L09，逐项回到这些定位所指定的固定旧物或本机文件。

| 上海时间 | 本席所核来源 | 可证明的范围 |
| --- | --- | --- |
| 15:19:11、15:19:18 | `snapshots/round-169/after-lead/objects/verified.json` 与 `verified.json`，内容 SHA-256 短12 `56062457988c`、`9aac6591f79b` | 上轮对象与元数据基线。170 的 `g00` 符号链接指向这一目录 |
| 15:22:21 | 170 主审 L49，`snapshots/round-170/mainline-notes/G00-provenance.json` L3–10（`b0a44074ab32`）及作者实存结果 | 父任务亲见的首次成功命令及时间得到作者记录支持。主线已明确首次完整分页没有单独留存 |
| 15:28:00–15:28:01 | 同轮 `author-notes/G00-input-reader.py` L11、79、257（`7677e236b429`）及 `author-notes/X14a-g00.json` L2–5（`639321248a76`） | 读取器实际取当时 `before-exec/verified.json` 的 `at`，作者结果保存了 15:22:21 和本地回读起止 |
| 15:41:04 | `snapshots/round-170/before-exec/verified.json` L2–3（`dc2b62f4c173`）及现存全分页 | 写前复核刷新同名目录。现存原页可逐字复证这次刷新 |

本人对保存的 15:19 与 15:41 两端四 ref、两 PR 正文与状态、评论四字段、reviews、行评及标记作了比对。两端相同。15:22 的命令成功取自主线的明确归属、脚本静态数据流和作者同时期结果。本席未见该时点已被刷新的完整分页原字节。新事实准确保存了这一区别。相比本席 170 交回时所见，主线 L49 的后续补证补足了“首次核查曾经发生”这一结论。

## 三、九个给定输入与三个源码专题

固定 `mykernel/include/uapi/linux/swab.h`（`cdb1158ef2ec`）实读 L1–310，算法及条件选择集中于 L14–170。接口头 `mykernel/include/linux/kernel/swab.h`（`68562875007f`）L5–12 有 include 与标量别名。GIVEN 为稳定、无副作用的无符号标量，字节 8 位，int 32 位，`__u16=unsigned short` 16 位，`__u32=unsigned int` 32 位，`__u64=unsigned long long` 64 位。数值字节位置 `i` 是位 `8i..8i+7`，位置 0 最低。所有运算只用这些值和条件分支。

**专题一。** 三个整字宏分别在 L14–17、19–24、26–35。设宽度为 `n` 字节，第 `i` 个源字节移至 `n−1−i`。16 位两项的掩码为 `00ff`、`ff00`，位移分别为左 8、右 8。两侧先显式转 `__u16`，在 `&` 前均提升为 int，因为 `65535≤INT_MAX`。最大左移项为 `0x0000ff00`，右移前为非负 int，OR ≤ `0x0000ffff`，转回 `__u16` 保值。32 位四项从低到高左 24、左 8、右 8、右 24，64 位八项左 56、40、24、8，再右 8、24、40、56。UL／ULL 掩码先显式转到给定类型，掩码运算、移位左操作数及结果、OR 的类型分别为 `__u32` 或 `__u64`。每项目的字节位置不重叠且覆盖整字，整数求和与按位 OR 相等。将位置映射应用两次恢复输入。宏中多次出现的实参只按合同所给稳定纯值处理。

| 行 | 输入 | 本席整字反序 | 再反序 | S/ 事实起始行 |
| --- | --- | --- | --- | ---: |
| A01 | `00ff` | `ff00` | `00ff` | 477 |
| A02 | `8001` | `0180` | `8001` | 574 |
| A03 | `a55a` | `5aa5` | `a55a` | 671 |
| B01 | `01020304` | `04030201` | `01020304` | 768 |
| B02 | `80000001` | `01000080` | `80000001` | 1291 |
| B03 | `00ff00ff` | `ff00ff00` | `00ff00ff` | 1814 |
| C01 | `0123456789abcdef` | `efcdab8967452301` | `0123456789abcdef` | 2337 |
| C02 | `ff00000000000080` | `80000000000000ff` | `ff00000000000080` | 2817 |
| C03 | `0011223333221100` | `0011223333221100` | `0011223333221100` | 3297 |

**专题二。** L37–40 的 `___constant_swahw32` 用 `0000ffff` 左移 16、`ffff0000` 右移 16，源位置到 `i xor 2`。L42–45 的 `___constant_swahb32` 用 `00ff00ff` 左移 8、`ff00ff00` 右移 8，源位置到 `i xor 1`。两种顺序的复合均为 `i xor 3 = 3−i`，因此结论覆盖该模型下全部 32 位输入。这里可以逐个区分两种局部交换，B01 是直接例证。

| 32 位行 | 先换半字，再换半字内的字节 | 先换半字内的字节，再换半字 |
| --- | --- | --- |
| B01 | `03040102 → 04030201` | `02010403 → 04030201` |
| B02 | `00018000 → 01000080` | `00800100 → 01000080` |
| B03 | `00ff00ff → ff00ff00` | `ff00ff00 → ff00ff00` |

**专题三。** `__fswab16` L53–60、`__fswab32` L62–69、`__fswahw32` L84–91、`__fswahb32` L93–100 按相应架构符号是否定义，选择委托或通用宏。`__fswab64` L71–82 首先判断 `__arch_swab64`。该符号存在时仅记录委托。不存在且未定义 `__SWAB_64_THRU_32__` 时走整字宏。不存在且定义此分半开关时，L76–78 将 `val>>32` 和 `val & ((1ULL<<32)-1)` 分别赋给 `__u32 h,l`。两右式在给定 `__u64` 中成立，掩码为 `00000000ffffffff`。两个 `__fswab32` 在本批另给的“未定义 `__arch_swab32`”条件下求通用值。原低半反序先转 `__u64` 再左移 32，原高半反序转 `__u64` 后进入低半，两项 OR 返回。两个 OR 操作数的相对求值次序未指定。外层 `__swab64` L132–139 在内建标志定义时选 builtin，否则按 `__builtin_constant_p(x)` 在整字宏和 `__fswab64` 间选择。

| 行 | h、l | REV32(h)、REV32(l) | 宽化后高项、低项 | 合成返回 |
| --- | --- | --- | --- | --- |
| C01 | `01234567`，`89abcdef` | `67452301`，`efcdab89` | `efcdab8900000000`，`0000000067452301` | `efcdab8967452301` |
| C02 | `ff000000`，`00000080` | `000000ff`，`80000000` | `8000000000000000`，`00000000000000ff` | `80000000000000ff` |
| C03 | `00112233`，`33221100` | `33221100`，`00112233` | `0011223300000000`，`0000000033221100` | `0011223333221100` |

事实 L67–425 的 18 个不同宏项，我从源码解析其显式类型、掩码字面量及后缀、方向与移位，再按独立的位置映射核其源／目标掩码和覆盖。事实 L476–3776 的每次应用又核输入、低到高字节、掩码后值、移位后值、项类型、OR 值、最终宽度与排列结果，并与主文 L111–147、155–196 的数表比对。18 个整字记录贡献 84 项，6 次单独局部交换贡献 12 项，两个顺序共 12 次宏应用贡献 24 项，三次分半共 6 次内层通用宏贡献 24 项。合计 42 个静态求值记录，144 个分项。六次内层调用分属于三个分半案例。物理访存和指令数没有从这组计数推出。

## 四、引文、图与 171 自身交付

P1 对六件原始 UTF-8 字节按连续 40 位十六进制扫描，逐件 0。正式标签仅见于 `S/evidence.md`，实数 13。本人逐条对照固定源物理行、事实中解析的 `quote`、人读围栏、符号定义区间、Blob 或本机文件 SHA-256 短12、物理行数、字节、TAB、行首 TAB、LF 与源／片段结尾状态。正式窗均为 1–4 行，位于各自定义内。作者 P6＝13/13/0，本席对原件独核为 13/13/0。本报告新增正式窗为 0，自身 P6＝0/0/0。

| 类别 | 固定定位及事实区间 | 字节／LF／TAB |
| --- | --- | ---: |
| 13 个正式 F | `uapi/linux/swab.h` 的 L15–16、20–23、27–30、31–34、38–39、43–44、58、67、73–75、76–78、80、89、98。事实 L5494–5770 | 1368／29／114 |
| 22 个普通 O | 公开别名、条件分流及函数上下文、类型候选、启动原句、金丝雀及 EOF。事实 L5771–6180 | 3966／143／308 |
| 12 个普通 P | 六个旧件、旧 G00 账、真实主审、工作令、公约。事实 L6181–6443 | 14077／194／0 |
| 9 个普通 L | 上一节所列的本机记录、读取器和回读时刻。事实 L6444–6603 | 1818／31／0 |

O18 为主源码 L309–310，带终末 LF。O22 的 `mykernel/scripts/options_flags.cmake` L81–85（`6019436417ad`）以 `)` 结束，原段 174 字节、4 LF。证据排版与 YAML 保存的原末字节已分别核对。O19 对应 direct master 公约 L6，与 lead 同字节。O20 与 O21 分别为 time 的 CMake L41 和 `mykernel/debug/panic.c` L79（`2e9d5b195559`），两条金丝雀在直接 master 的相应文件均未命中。P12 所引公约内部含三反引号，证据 L932–948 用外层四反引号完整容纳原文。

图 L40–114、116–261 与事实 L3787–5493 逐项对照，75 个唯一节点、146 条唯一 ID 的边相同，起止、类型、标签、条件及定位均同。18 条 `MACRO_TERM` 和 18 条 `MACRO_VALUE_CONTRIBUTION` 表示掩码与位权贡献。7 条 `DIRECT_CALL` 包含五种外层宏的普通函数分支和两个分半调用点。5 条 `CONDITIONAL_DELEGATION` 保留架构委托的未知实现。主图对三个整字宽度分别将 builtin、常量测试、普通分支写明，对 64 位又区分架构优先、通用整字、分半路线。图 L244–258 对 `h`、`l` 各有独立调用及返回边，给数值的边带本批的内层通用条件。应带 guard 和调用点读取相应值。源码中具体架构实现、编译器实际选路未从图得到认证。

171 自身的六个文件头逐件解析到工作令 L144 的十一项、作者／发布者、客户端配置和源短12。两个 YAML 是直接根映射，三个 Markdown 文件有前置 YAML，DOT L1–37 是合法块注释中的 YAML。MANIFEST L553–577 和 L647–658 两套目录逐件相同，列出用途、覆盖与消费边界。本人逐个查过头部已列的路径。就 171 自身的证据和事实而言，56 个技术及补正定位所引用的文件都在相应 `inputs_read` 内。这里的通过范围与第二节的 **170 旧件补录** 分开记录。

## 五、实际发表、归属与未验证范围

171 的初次 `snapshots/round-171/initial-g00` 是独立留存目录，元数据时间 16:17:07。初次的对象树依据 `round-170/after-lead/objects` 16:14:30，本席与固定 Git 的完整树相对照。初次与 `round-171/before-exec` 16:40:50 的四 ref、PR 状态和正文、分页讨论及标记相符。作者在 MANIFEST L421 起申报本机初次核对时刻为 16:21:05。只读初次响应、发表前响应和发表后响应可分别定位。

- 执行提交 `49d0d76e3c26` 唯一父 `2779a273de6a`。Git 与留存 compare 均为前进 1、落后 0、总提交 1，六个新增，0 修改、0 删除。2350 个原 exec 非树条目逐路径、类型、模式、对象 ID 和大小相同，写后为 2356。同期 lead 1902、time 1107、直接 master 1171。原 170 六件及历次旧件均在冻结集。四个本地工作树检查时干净。
- 本席解码 `round-171/after-exec/objects` 的六组固定提交 Contents、活动 exec 分支 Contents、API Blob，逐字节与固定 Git 及本地检出对照。六件 SHA 和长度与作者冻结清单相符。开放 PR 原页 2／0，仅 PR16、17，分别 open ready／open draft。PR 的缓存 base `de3bb1df906a` 与直接 master `e8e60cd19540` 分别取证。
- PR16 评论 8／0、reviews 1／0、行评 0。PR17 评论由 100／100／100／43／0 变为 100／100／100／44／0，原 343 条的 ID、正文、创建及更新时间逐条相同，reviews 30／0、行评 0。PR17 全量评论的四字段指纹从 `de5c6be285de4ff3` 变为 `002c3036d74697dc`。PR17 正负标记从 133／66 变为 134／65，仅新增唯一作者标记。14 份直取评论与对应分页一致。
- 作者回执创建和更新时间均为 16:41:05。父任务取得的后置讨论元数据时间为 16:41:37，对象核查及状态 G04 完成时间为 16:41:48。冻结文件与回执仍记当时的 `PENDING_POST_PUBLICATION`。`round-171/state.json#/author_final_readback` 记录 X14a 本人回读、`READY_FOR_MAINLINE_REVIEW` 和 `STOP_WRITING`。网络采集与代发表归 X14。状态账记有读阶段 TLS 中断并有限重试，本席能够独立核实其最终净效果为一提交、一条作者回执。[171 唯一发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7305054751) · [171 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7305641849)

本席发表判断限于上述时刻和所留原始响应。`U171-01` 的活动 include／typedef、条件宏、编译器选择及生成代码，`U171-02` 的架构实现、实际内建和硬件结果，仍须现实证据。用户给定的标量模型没有数组写、主机内存端序或实际设备操作。本席未执行预处理、项目程序或项目脚本、编译链接、Graphviz、QEMU、硬件或真实 I/O，完整本地 P9 为 `NOT_RUN`。独审仅写本地临时材料。旧件、六件和 Git 均保持冻结，远端裁定由 X14 发表。
