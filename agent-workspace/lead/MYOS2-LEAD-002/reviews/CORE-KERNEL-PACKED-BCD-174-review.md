---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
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
- agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/kernel-packed-bcd.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/kernel-packed-bcd-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md
open_questions:
- R174-01 的逐件来源补录
- U174-01 实际工具链与产物证据
- U174-02 RTC、越域和副作用边界
followup_id: CORE-KERNEL-PACKED-BCD-174
role_instances:
  coordinator:
    task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
    canonical: MYOS2-A-X14
    client_model: gpt-6.2-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a23590-9951-73b0-94e8-20bd5c556891
    canonical: MYOS2-LEAD-002-CODEX-EXEC-34
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2359d-6fe3-7010-aea0-b180af5f1488
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-174
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a235ab-aa5f-71a3-afdc-b3f88d9f1178
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-175
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-34
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-174
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-175
published_by: MYOS2-A-X14
reviewed_exec_short12: b1399c949365
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 7/7/0
independent_recheck_P6: 7/7/0
independent_report_sha256_short12: f953f0327499
designed_contract_sha256_short12: 185152685fab
D00:
- R174-01
closed_items:
- R173-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第174批独立技术裁定与主线采纳

第174批 BCD 数值、两分支类型、短路、往返与有序性通过有界验收，173 原双件的十七条图补正闭合 R173-01。正式裁定 RETURN_DOCUMENTATION，仅余 R174-01，待证清单须补列实际引用的两个类型头。完整本地 P9 未跑。

X14 已核对合同、执行提交 `b1399c949365`、原作者的发表后回读，以及独立审阅者 MYOS2-LEAD-002-CODEX-REVIEW-174 的具名原件。主线采纳该审阅者的有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 和正式裁定 `RETURN_DOCUMENTATION`。本轮仍开放项为R174-01，本轮判闭项为R173-01。完整本地 P9 和实际运行待证。

MYOS2-LEAD-002-CODEX-EXEC-34 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7337978491)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-174 提交。MYOS2-A-X14 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-175 提交[后继合同](../245-kernel-rtc-calendar-fields-contract.md)。

以下为独审原件，SHA-256 短12 为 `f953f0327499`。

---
task_id: MYOS2-LEAD-002-CODEX-REVIEW-174
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PACKED-BCD-174
record_type: independent_review_recommendation
evidence_class: FIXED_SOURCE_MODEL_AND_RETAINED_PUBLICATION_BYTES
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
reviewer: MYOS2-LEAD-002-CODEX-REVIEW-174
reviewer_task_id: 01a2359d-6fe3-7010-aea0-b180af5f1488
reviewer_agent_path: /root/reviewer_174
client_selected_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
parent_coordinator: MYOS2-A-X14
parent_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-34
reviewed_author_task_id: 01a23590-9951-73b0-94e8-20bd5c556891
date: '2026-12-02'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_short12: cdd563294349
reviewed_exec_short12: b1399c949365
only_parent_short12: 1cd9d0d67812
master_short12: e8e60cd19540
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
- agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
- agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/00-handoff.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/01-local-github-sync.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/03-MYOS2-A-X14-startup.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
- mykernel/include/linux/kernel/bcd.h
- mykernel/lib/bcd.c
- mykernel/include/linux/kernel/byteorder/generic.h
- mykernel/include/uapi/linux/swab.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/include/uapi/linux/byteorder/little_endian.h
- mykernel/include/uapi/linux/byteorder/big_endian.h
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/kernel-packed-bcd.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/kernel-packed-bcd-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md
- snapshots/guidance/reading-ranges.json
- snapshots/guidance/verification.json
- Meta-Agent@016ab9422da4/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
- Meta-Agent@590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
- Meta-Agent@590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
- Meta-Agent@b234c6c91a2e/current/behavior-guidance-entry.md
- Meta-Agent@b234c6c91a2e/agent-guidance/model-registry.md
- Mnemosyne@273f02080353/README.md
- Mnemosyne@273f02080353/commands/receive-mnemosyne-handoff.md
- Mnemosyne@273f02080353/current/human-approved-spec.md
- Mnemosyne@273f02080353/notes/registries/project-research-display-name-registry-v0.1.md
- snapshots/guidance/review-kit/README.md
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md
- snapshots/guidance/review-kit/FULL-RULES.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/01.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/02.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/03.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/04.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/05.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/06.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/07.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/08.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/09.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/10.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/11.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/12.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/13.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/14.md
- snapshots/guidance/review-kit/archive/agent-guidance/rules/16.md
- snapshots/window-174-178/round-174/package.json
- snapshots/window-174-178/round-174/state.json
- snapshots/window-174-178/round-174/dispatches/review.json
- snapshots/window-174-178/round-174/author-g00/
- snapshots/window-174-178/round-174/before-exec/
- snapshots/window-174-178/round-174/after-exec/
- snapshots/window-174-178/round-174/after-exec/objects/
- snapshots/window-174-178/round-174/author-stop.json
- snapshots/window-174-178/round-174/candidate-exec/
- snapshots/window-174-178/work-174/author-34/author-g04.json
- snapshots/window-174-178/ops/README.md
status: final
open_questions:
- R174-01 的逐件来源补录
- U174-01 实际工具链与产物证据
- U174-02 RTC、越域和副作用边界
formal_recommendation: RETURN_DOCUMENTATION
technical_recommendation: PASS_BOUNDED_SOURCE_MODEL
open_items:
- R174-01
closed_items:
- R173-01
independent_recheck_P1: 0
independent_recheck_P6: 7/7/0
new_review_P6: 0/0/0
full_local_P9: NOT_RUN
runtime: NOT_RUN
---

# 第 174 批独立技术审阅

**正式裁定 `RETURN_DOCUMENTATION`，有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`。** 本人从固定源码、173 原双件和 174 已发表字节重建了十七条修订，判闭 `R173-01`。BCD 的两种编码入口、合法性与短路、两个方向的往返及有序性通过。新开一项 `R174-01`。`deferred-findings.yaml` 用两个类型头支撑 U174-01，其自身来源头漏列这两个路径。该缺口限于一件的可追溯性。阶段 2 完整本地 P9 为 `NOT_RUN`。

## 审阅席位和发表原件

本席为 `MYOS2-LEAD-002-CODEX-REVIEW-174`，实例 `01a2359d-6fe3-7010-aea0-b180af5f1488`，派单登记 `/root/reviewer_174`，选择 Astra／max。主线 X14 实例 `01a22f30-ddbe-7641-aeca-413102bb53f7`，登记选择 Astra／ultra。实际作者为 EXEC-34，实例 `01a23590-9951-73b0-94e8-20bd5c556891`，登记选择 Sol／max。写入者为 X14。244 末段记载旧席预派，现行工作令第 31 条、此次真实派单及作者回执确定本批署名。后台真实模型与推理档均 `UNATTESTED`。本席独立于作者和设计席位，本报告交 X14 作流程裁定。

读取已保存的三次四 ref、两个 PR 正文和全部 issue 评论、review、行内评论分页，包括各序列终止空页。上海时间 2026-12-02 首次 G00 为 15:05:50，写前 15:15:54，六件对象回读 15:16:17，发表后全页回读 15:16:25。三个阶段均只有 #16、#17 开放，#16 ready、#17 draft。两份 PR 正文依次为 65,532 和 65,507 个 UTF-16 单元，三次逐字相等。#16 的 issue 评论 11、review 1、行内 0。#17 的 issue 评论由 100＋100＋100＋49 增至 100＋100＋100＋50，review 均 30、行内均 0。原 349 条 issue 评论的 ID、正文和时间保持一致。各时点正／负标记／直接评论对象分别重核为 148／67／22、148／68／22、149／67／23。

直接 ref 为 `lead@cdd563294349`、`time@a039d9803ade`、`master@e8e60cd19540`，exec 从 `1cd9d0d67812` 前移至 `b1399c949365`。三次评论原页中 EXEC-33 的 174 作者标记命中 0／0／0，EXEC-34 命中 0／0／1，独审标记仍为零。发表的唯一新增评论创建和更新均为 15:16:11。该评论记载发表时 G04 待回读。同一作者随后留下实际 G04 PASS 和 STOP_WRITING，原始回读收据与停写收据相符。本人另从固定 Git 对象、三路 API 字节和全讨论重算下列结果。 [唯一作者交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7337978491)

独立比对提交父列表、compare、五棵完整树和六件逐字内容。新提交只有上述一个父提交，仅在 174 目录增加六个普通文件。旧 exec 的 2,368 项非目录条目逐路径、模式、类型和对象身份相同，新 exec 共 2,374 项。其余 lead／time／master 树分别有 1,911／1,107／1,171 项。每件的固定提交 Contents、活动分支 Contents 与 Git Blob API 解码后，均等于本地 Git Blob、冻结候选与对应 exec 文件。六件共 174,559 B、4,260 LF，均以 LF 收尾。 [174 固定六件](https://github.com/08822407d/MyOS2/tree/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174)

## 六件元数据和新的退回范围

| 文件 | Git Blob | SHA-256 短12 | 字节 / LF | 来源头项数 | 正式窗 | 直接来源结果 |
| --- | --- | --- | --- | --- | --- | --- |
| `MANIFEST.md` | `9b070f41adbf` | `739229d9eafc` | 16,853 / 271 | 37 | 0 | 所核消费路径齐 |
| `kernel-packed-bcd.md` | `c92ab65080a4` | `171f9c470f9b` | 17,166 / 161 | 15 | 0 | 所核消费路径齐 |
| `facts-and-boundaries.yaml` | `f5d096a1b3f5` | `6e401fbdb78e` | 89,457 / 3,084 | 18 | 0 | 所核消费路径齐 |
| `kernel-packed-bcd-paths.dot` | `1e340a3de67f` | `d75b88839ef5` | 31,852 / 179 | 13 | 0 | 所核消费路径齐 |
| `deferred-findings.yaml` | `c81b9a45724b` | `398b6196d06c` | 3,411 / 84 | 7 | 0 | 补两项 |
| `evidence.md` | `f72e71770127` | `efcef9e79948` | 15,820 / 481 | 18 | 7 | 所核消费路径齐 |

逐件解析真实序列化文件的公约 §2 字段、track、记录种类、证据类别、模型选择、日期、基线、状态和未决问题。DOT 的来源头在首部完整块注释内。逐项核实各件所列路径确在相应固定树中，并将本件实际使用的当前批号定位反查到来源路径。核验时保留旧图定位与 174 证据定位各自的命名空间。MANIFEST 的外部规范另列在 L225–238，并按归档来源核对。六件均有可解析来源头。

**R174-01 · 待证清单自身漏列两份类型来源。** 244 L68 要求逐件来源表与实际消费路径相合，公约 L20 将 `inputs_read` 定义为实际读过的仓库路径。`deferred-findings.yaml` L22–29 明列七项。L54–61 在 U174-01 的 `source_ref.locators_174` 中引用 E01、E02、O05、O06。前两项在已列的 BCD 头。后两项在不同的类型头，清单里均缺。事实件 O05／O06 见 L2641／2658 起，作者总清单 L259–260 已确认本人读过这两件。 [待证清单来源头](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L22) [同件实际引用](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L54) [244 原约定](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md#L68)

| 定位 | 实际来源，均为 `time@a039d9803ade` | 用途 |
| --- | --- | --- |
| O05 | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` L11–15，Blob `101d49bbd30f` | L15 将 `u8` 定为 `__u8` |
| O06 | `mykernel/include/uapi/asm-generic/int-ll64.h` L19–21，Blob `14802a5ae5f4` | L21 将 `__u8` 定为 `unsigned char` |

独取该件只能看到 `source_ref.path` 指向 `mykernel/include/linux/kernel/bcd.h`。闭合条件是对固定 `exec@b1399c949365`、Blob `c81b9a45724b` 的这件提交可独取的追加补录，保留原七路并列入上述两路，让读者可以区分主定义 E01／E02 与类型支撑 O05／O06，按四个 ID 回到实际固定路径。事实件 L3055–3062 共用同一组定位，它自己的来源头及证据记录都包含两个类型头。故登记 **一项**，现有数值、图、引文和已闭旧项均可按本报告消费。

## R173-01 的十七条原双件对读

以 `exec@1cd9d0d67812` 的 facts（Blob `67436182e088`）和 DOT（`eccc04d24dc0`）分别建节点及边索引。逐条比对记录，原 134 节点、228 边的 ID、两端、种类、标签、守卫和定位在两种格式中一致。我的期望值直接来自 `time@a039d9803ade` 的通用字节序头和 UAPI swab 头。分别按原编号取两份冻结记录，核对本批两个 `supersedes` 的路径、旧提交、Blob、记录首行及 ID，再将实际替换与新 facts、正文、DOT 三件的对应行核合。下表中 F 为结构化事实，D 为 DOT，正文为 `kernel-packed-bcd.md`，行数从 1 计。 [冻结旧事实](https://github.com/08822407d/MyOS2/blob/1cd9d0d67812/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml#L4696) [冻结旧 DOT](https://github.com/08822407d/MyOS2/blob/1cd9d0d67812/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot#L308)

| 旧 ID | 原两端，补录沿用 | 173 F / D | 174 F / 正文 / D | 固定源码 | 补正 |
| --- | --- | --- | --- | --- | --- |
| `le16_add_cpu.decode` | `le16_add_cpu.read` → `le16_to_cpu` | 4696 / 308 | 55 / 54 / 147 | generic.h L148 | 读值 → 实参 |
| `le16_add_cpu.encode` | `le16_add_cpu.sum` → `cpu_to_le16` | 4713 / 310 | 113 / 55 / 148 | generic.h L148 | 读值 → 实参 |
| `le32_add_cpu.decode` | `le32_add_cpu.read` → `le32_to_cpu` | 4754 / 315 | 171 / 56 / 149 | generic.h L153 | 读值 → 实参 |
| `le32_add_cpu.encode` | `le32_add_cpu.sum` → `cpu_to_le32` | 4771 / 317 | 229 / 57 / 150 | generic.h L153 | 读值 → 实参 |
| `le64_add_cpu.decode` | `le64_add_cpu.read` → `le64_to_cpu` | 4812 / 322 | 287 / 58 / 151 | generic.h L158 | 读值 → 实参 |
| `le64_add_cpu.encode` | `le64_add_cpu.sum` → `cpu_to_le64` | 4829 / 324 | 345 / 59 / 152 | generic.h L158 | 读值 → 实参 |
| `be16_add_cpu.decode` | `be16_add_cpu.read` → `be16_to_cpu` | 4870 / 329 | 403 / 60 / 153 | generic.h L180 | 读值 → 实参 |
| `be16_add_cpu.encode` | `be16_add_cpu.sum` → `cpu_to_be16` | 4887 / 331 | 461 / 61 / 154 | generic.h L180 | 读值 → 实参 |
| `be32_add_cpu.decode` | `be32_add_cpu.read` → `be32_to_cpu` | 4928 / 336 | 519 / 62 / 155 | generic.h L185 | 读值 → 实参 |
| `be32_add_cpu.encode` | `be32_add_cpu.sum` → `cpu_to_be32` | 4945 / 338 | 577 / 63 / 156 | generic.h L185 | 读值 → 实参 |
| `be64_add_cpu.decode` | `be64_add_cpu.read` → `be64_to_cpu` | 4986 / 343 | 635 / 64 / 157 | generic.h L190 | 读值 → 实参 |
| `be64_add_cpu.encode` | `be64_add_cpu.sum` → `cpu_to_be64` | 5003 / 345 | 693 / 65 / 158 | generic.h L190 | 读值 → 实参 |
| `s3` | `inplace.read` → `__swab32` | 5044 / 350 | 751 / 66 / 159 | swab.h L194 | 读值 → 实参 |
| `s4` | `__swab32` → `__swab32p` | 5053 / 351 | 815 / 67 / 160 | swab.h L194 | 补 p 守卫 |
| `s5` | `__swab32p` → `inplace.s_assignment` | 5061 / 352 | 861 / 68 / 161 | swab.h L262 | 补 s 守卫 |
| `cpu_to_be32_array.macro` | `cpu_to_be32_array.src_i` → `cpu_to_be32` | 5331 / 385 | 907 / 69 / 162 | generic.h L198 | 读值 → 实参 |
| `be32_to_cpu_array.macro` | `be32_to_cpu_array.src_i` → `be32_to_cpu` | 5396 / 393 | 965 / 70 / 163 | generic.h L206 | 读值 → 实参 |

十五条旧 `MACRO_EXPANSION` 的源分别是 `*var`、解码后和 `val` 的和、`*p` 或 `src[i]` 的值。它们改为 `ARGUMENT_VALUE_FLOW`，目标、原求值条件和其他原字段保留。六种加法的十二条边在 `generic.h` L148／153／158／180／185／190。两条数组边取 L198／206 的元素，求值条件 `i < len`。`s3` 在 `swab.h` L194，于指针通用分支把读值交给 `__swab32`。每个出现处另有真实宏标识符节点和词法边。通用头 L88–99 给出十四处所用公开别名的替换记号。UAPI L119–126 给出 `__swab32(x)` 在内建和备用两个定义中的替换表。内建候选为 `__builtin_bswap32`，备用定义内再由常量探针在 `___constant_swab32` 与 `__fswab32` 间选路。 [公开别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/byteorder/generic.h#L88) [swab 两种替换](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/swab.h#L119)

在本人重建的图中，按原 ID 及与之相连的 `reconciles` 限定范围，按种类独立筛出下表结果。检查端点和替换记号后，再从保留的 `MACRO_ALIAS` 取下一步。

| 范围 | 旧宏筛选 → 有效图实参筛选 | 有效图词法筛选 | 保留的别名边及替换词 |
| --- | --- | --- | --- |
| `le16_add_cpu` | 两次均得 `le16_add_cpu.decode`、`le16_add_cpu.encode`，值源为 `.read`、`.sum` | `r173.lex.le16_add_cpu.decode.replace`、`r173.lex.le16_add_cpu.encode.replace` | `le16_to_cpu.alias` → `__le16_to_cpu`，`cpu_to_le16.alias` → `__cpu_to_le16` |
| `cpu_to_be32_array` | 两次均得 `cpu_to_be32_array.macro`，值源为 `cpu_to_be32_array.src_i` | `r173.lex.cpu_to_be32_array.macro.replace` | `cpu_to_be32.alias` → `__cpu_to_be32` |

数组的宏名出现于固定源码，词法边的求值路径另列 `i < len`。其后在 little-endian UAPI L32–43 可见交换，在 big-endian 同段可见类型转换。两套固定定义均保留为候选。

`s4` 在 `__swab32p` 里，从 `__swab32` 到 `__swab32p` 的 `MACRO_RESULT` 原守卫为空，现取 `!defined(__arch_swab32p)`。p 架构覆盖时本层直接返回 `__arch_swab32p(p)`。`s5` 在 `__swab32s` 里，从 `__swab32p` 到 `inplace.s_assignment` 的 `RETURN_DATA` 原守卫为空，现取 `!defined(__arch_swab32s)`。外层通用赋值可以接收两种 p 实现的返回。依源码分别核四种组合，1 表示条件满足。 [指针层](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/swab.h#L190) [原位层](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/swab.h#L258)

| 架构 p 已定义 | 架构 s 已定义 | s4 局部 | s5 局部 | 通用 s 内 s4 → s5 |
| --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 |

从 173 的原位数组接入还须 `GIVEN B && old words != 0`，通用 s 入口再加 s 未覆盖，要由通用 p 的 `__swab32` 结果一直走到外层赋值还须 p 未覆盖。原 `generic.h` L164–166、172–174 和 big-endian UAPI L95–96 给出上层条件。核对原 228 条记录后，按 ID 替换 17 条，其余 211 条全字段原样保留，原 134 个节点也全部保留。另加 15 词法节点、15 词法边，重建旧专题的有效图为 **149 节点、243 边**。174 DOT 内有 30 个旧节点镜像。镜像均与原件一致，重建时去重。该 DOT 共 66 节点、61 边，含另计的 BCD 图 21 节点、29 边。 [173 主审原项](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md#L244)

按 173 原 20 条场景逐项聚合，12 条加法合计读／写 12／12，4 条原位两趟合计 4／4，4 条分离复制两趟合计 12／12。合计仍为 **28 次元素取值、28 次赋值**。新表与独立筛选、原双件及源码相符，`R173-01` 闭合。

## 压缩十进制的独立重建

采用 244 给定的八位 `u8`／`unsigned char`、32 位 `int`／`unsigned int`，十进制输入 `0…99`、稳定且无副作用。读 BCD 头 L1–26、实现 L1–11 及两个类型头。对编码以十进制两位数的两个字形作为独立预期，枚举全部 100 值，再把全部 256 字节的两个半字节和短路分级与该集合核对。未选分支只记录源码候选与表达式类型。 [BCD 完整头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bcd.h) [库函数本体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/bcd.c)

**编码。** `q=n/10`、`r=n%10` 各为 0…9，左移 `q<<4` 为 0…144，合成 `16q+r` 为 0…153。两个公开转换宏的探针在 `__builtin_constant_p((u8)(x))` 中转换 x，两个候选都接收原 x。对 `/`、`%`、`+` 作通常算术转换。`<<` 两侧各自提升，结果取左侧类型，字面量 4 为 `int`。函数候选的形参与商、余、左移、合成都为 `unsigned int`，return 转成 `unsigned char`，本域内值完全可表示。外层条件类型取两候选的公共类型。

| 等值输入 | 常量候选的商、余、移位、合成及结果 | 函数返回 | 条件表达式类型 |
| --- | --- | --- | --- |
| `int` | `int` | `unsigned char`，提升为 `int` | `int` |
| `unsigned int` | `unsigned int` | `unsigned char`，先提升为 `int`，再与无符号候选作通常转换 | `unsigned int` |

下表的合成值亦为函数窄化后的数值。将该字节按 `unsigned char` 视图解码，最后两列分别给两种入口的同一往返结果。对正文 L107–115 与事实每个 A 行的两套分支中间值、类型、返回转换和两方向结果均按此核实。

| n | q | r | 左移项 | 合成十进制 / 字节 | 高 / 低 / 高×10 | 十进制往返 | 字节往返 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 / 0x00 | 0 / 0 / 0 | 0 | 0x00 |
| 1 | 0 | 1 | 0 | 1 / 0x01 | 0 / 1 / 0 | 1 | 0x01 |
| 9 | 0 | 9 | 0 | 9 / 0x09 | 0 / 9 / 0 | 9 | 0x09 |
| 10 | 1 | 0 | 16 | 16 / 0x10 | 1 / 0 / 10 | 10 | 0x10 |
| 19 | 1 | 9 | 16 | 25 / 0x19 | 1 / 9 / 10 | 19 | 0x19 |
| 20 | 2 | 0 | 32 | 32 / 0x20 | 2 / 0 / 20 | 20 | 0x20 |
| 42 | 4 | 2 | 64 | 66 / 0x42 | 4 / 2 / 40 | 42 | 0x42 |
| 90 | 9 | 0 | 144 | 144 / 0x90 | 9 / 0 / 90 | 90 | 0x90 |
| 99 | 9 | 9 | 144 | 153 / 0x99 | 9 / 9 / 90 | 99 | 0x99 |

**判定。** `bcd_is_valid` 经别名到 `const_bcd_is_valid`。原始字节提升为 `int`，先判低半字节 < 10，左真才判高半字节 < 10。`&&` 返回 `int` 0 或 1。两数位均合法有 10×10＝100 个，低位非法有 6×16＝96 个，低位合法而高位非法有 10×6＝60 个，三组穷尽 256 个字节。右式实评 160 次、跳过 96 次。对照正文 L131–136 与事实六行的原字节、拆位、左右求值与返回。六个给定字节都只作谓词输入。

| 字节 | 低 / 高 | 左式 | 右式 | `int` 返回 |
| --- | --- | --- | --- | --- |
| `0x00` | 0 / 0 | 真 | 真 | 1 |
| `0x59` | 9 / 5 | 真 | 真 | 1 |
| `0x99` | 9 / 9 | 真 | 真 | 1 |
| `0x0a` | 10 / 0 | 假 | 跳过 | 0 |
| `0xa0` | 0 / 10 | 真 | 假 | 0 |
| `0xfa` | 10 / 15 | 假 | 跳过 | 0 |

**解码及有序性。** 合法 `b=16h+l` 的掩码给 l，右移给 h。在字节视图，掩码、右移、乘十、相加均在 `int` 域内。常量候选结果为 `int`，函数 `_bcd2bin(unsigned char)` 将体内的 `int` 转成返回 `unsigned int`，公开条件表达式为 `unsigned int`，两候选的值都在 0…99。对 `n=10q+r`，解码先编码的 `16q+r` 得 `10q+r=n`。对合法 `16h+l`，编码已解码的 `10h+l` 得 `16h+l=b`。两种编码输入类型都保持此值。独立核完 100 个十进制数和 100 个合法字节的两个方向。

同一十位内相邻编码差 1，共 90 次。跨十位的差为 `16(q+1)−(16q+9)=7`，共九次，每次跨过六个低位非法值。全部 99 个差都为正，十进制次序与合法编码数值次序一致。正文 L151–159 及事实进位逐项匹配。

| 十进制相邻值 | 编码相邻值 | 差 |
| --- | --- | --- |
| 9 → 10 | 0x09 → 0x10 | 7 |
| 19 → 20 | 0x19 → 0x20 | 7 |
| 29 → 30 | 0x29 → 0x30 | 7 |
| 39 → 40 | 0x39 → 0x40 | 7 |
| 49 → 50 | 0x49 → 0x50 | 7 |
| 59 → 60 | 0x59 → 0x60 | 7 |
| 69 → 70 | 0x69 → 0x70 | 7 |
| 79 → 80 | 0x79 → 0x80 | 7 |
| 89 → 90 | 0x89 → 0x90 | 7 |

从源码列出两套宏的探针、原实参、常量候选、函数调用与返回转换、带真／假守卫的结果，另列合法性别名、两比较、短路返回。新 BCD 图 21 节点、29 边在 facts 与 DOT 的 ID、端点、类型、守卫与定位相合。原实参分别流入两个探针，边上标明类型依据，词法出现、条件选择、实参值流、函数调用和返回数据各可单独取出。谓词低位假只有到结果的边，低位真才进入高位条件。

## 七个正式窗、普通定位与自检数字

对每个正式窗，先读 `time@a039d9803ade` 的完整宏或函数定义，再从固定 Blob 按字节截取约定物理行，分别同最终 `evidence.md` 正式标签后的连续代码块、最终 YAML 解码后的 `quote` 比较。复核定义身份、原始 Blob、行范围、TAB、LF、EOF、相邻标签与代码块的对应。所有引文末尾原始 LF 均保留。

| 正式窗 | 符号 | 完整定义 | 原窗 | Git Blob | 字节 | LF | TAB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E01 | `bcd2bin` | bcd.h L7–10 | L8–9 | `bd6628b4b74c` | 77 | 2 | 11 |
| E02 | `bin2bcd` | bcd.h L12–15 | L13–14 | `bd6628b4b74c` | 77 | 2 | 11 |
| E03 | `const_bcd2bin` | bcd.h L19–19 | L19 | `bd6628b4b74c` | 60 | 1 | 3 |
| E04 | `const_bin2bcd` | bcd.h L20–20 | L20 | `bd6628b4b74c` | 58 | 1 | 3 |
| E05 | `const_bcd_is_valid` | bcd.h L21–21 | L21 | `bd6628b4b74c` | 70 | 1 | 2 |
| E06 | `_bcd2bin` | bcd.c L5–7 | L6 | `34d7c90a9361` | 40 | 1 | 1 |
| E07 | `_bin2bcd` | bcd.c L9–11 | L10 | `34d7c90a9361` | 38 | 1 | 1 |

七窗合计 **420 B、9 物理行、9 LF、32 TAB、9 个行首 TAB 行**。正式标签仅出现在 `evidence.md`，依次在 L56、68、80、91、102、113、124。P6 的三项实际数字为 **7 个正式声明、7 个重确认、0 个降级，即 `7/7/0`**。六件逐件扫描 P1，连续四十位十六进制串命中数均为 0。本独审原件新增正式引文为 `0/0/0`。 [固定证据件](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md#L48)

另按固定对象逐条回取 O01–O28。O01–O06 为别名、函数声明／定义和两级类型，O07–O18 为 173 修订的源码，O19–O23 为原大小端定义与数组上层，O24 为 master 公约启动原句，O25–O28 为 time／master 双向指纹。28 段的 Markdown 与 YAML 均逐字相合，共 **3,649 B、94 物理行、94 LF、227 TAB、88 个行首 TAB 行**。这 28 段单列普通定位。启动原句精确对到公约 L6。time 选项 L41 为 `-mcmodel=kernel` 路线，master 选项 L40 为 `-mcmodel=large` 路线。panic 两侧 L79 依次调用 `smp_processor_id()`、`raw_smp_processor_id()`。四个整行证据都在本侧命中，对侧完整文件中同一整行均零命中。

## 本席接收与个人读账

本人从隔离根的固定材料完成本次规范阅读。`snapshots/guidance/reading-ranges.json`（SHA-256 短12 `a2489297cf4c`）及 `verification.json`（`19cb715bf67f`）用于定位原件。下列均为我的读取范围，按当前固定 lead 的实际字节核对象。索引中旧工作令止于 L574。前 574 行的短摘要仍为 `e841e581de7c`。我继续读至当前 EOF L610，含 L577 起第 30 条、L600 起第 31 条。完整当前工作令 SHA-256 短12 `199d80aca4e3`。

| 项 | 项目规范（lead） | Git Blob | 本人实读 |
| --- | --- | --- | --- |
| 1 | `agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md` | `ddc6117ded77` | L1–610 |
| 2 | `agent-workspace/README.md` | `1deef3891013` | L1–52 |
| 3 | `agent-workspace/conventions.md` | `ca21465d1319` | L1–63 |
| 4 | `agent-workspace/tasks/00-gpt-task-protocol-v2.md` | `ebb0e304cf48` | L1–117 |
| 5 | `agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md` | `4d22d565ab9e` | L1–108 |
| 6 | `agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md` | `a0156f00594d` | L1–41 |
| 7 | `agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md` | `9a8b0d039cef` | L1–45 |
| 8 | `agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md` | `2dd70d822b3b` | L1–79 |
| 9 | `agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md` | `3b92828411e5` | L1–68 |
| 10 | `agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md` | `ae8f04daa248` | L1–58 |
| 11 | `agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md` | `c84b0e04c524` | L1–65 |
| 12 | `agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md` | `a66d24912f6f` | L1–68 |
| 13 | `agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md` | `9ad1f8667620` | L1–140 |
| 14 | `agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md` | `5f2b12f75534` | L1–59 |
| 15 | `agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md` | `56dddd4d796d` | L1–67 |
| 16 | `agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md` | `968a986742bb` | L1–122 |

本席读取共用版 `1.1-r10.359`。采用记录 `Meta-Agent@016ab9422da4` 的 49 号 L1–17，包与分发说明 `590e4eb16508` 的 04 号 L1–35、05 号 L1–33，行为入口与模型登记 `b234c6c91a2e` 的 L1–49、L1–94。读归档 README L1–19、候选目录 README L1–94。对 `FULL-RULES.md` 从 L1 至 EOF L572 全读，103,946 B，SHA-256 短12 `c875594cc212`。以下每个区间均与同一归档对应原成员逐字相同，15 份规则成员合计 103,696 B、554 LF。

| 规则 | 全文区间 | 成员 Blob | 规则 | 全文区间 | 成员 Blob | 规则 | 全文区间 | 成员 Blob |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | L5–43 | `0fd89393e7b9` | 02 | L45–70 | `b3597be4724d` | 03 | L72–97 | `0f2ac5db285b` |
| 04 | L99–122 | `c2fb8a578845` | 05 | L124–155 | `8dbb948ced74` | 06 | L157–187 | `6109977fac25` |
| 07 | L189–265 | `31aad69c2def` | 08 | L267–307 | `bf8af66f83aa` | 09 | L309–343 | `896ab875e96f` |
| 10 | L345–371 | `c320d667b68b` | 11 | L373–403 | `ac902465dc8c` | 12 | L405–454 | `b3a1cebd573e` |
| 13 | L456–496 | `39c9e2cf274e` | 14 | L498–530 | `804526e61d66` | 16 | L532–572 | `ba90e36f787c` |

Mnemosyne 采 `273f02080353`，范围限本席命名及任务接收。读 README L1–12 的用途说明，接收命令 L1–86，已批准规范 §15 的交接条款 L186–205，名称登记 §7 L445–595。该登记部分的 SHA-256 短12 为 `cac638b16b60`，整件为 `44623fc0b5cd`。以实际项目工作令和本次绑定接收独审，没有新增角色任命或写权。

任务原件包括 244 全文 L1–70，Blob `9b289dcf8025`。173 主审，Blob `a4396779acd4`，重点 L244–269 的原 D00。核对 243 的前代范围、148 合同 L103–112 和 104 主审 L55–61 的 RTC 边界，参看 171 主审 L171–183 的逐件来源处理口径。技术原件、固定提交和行窗见上述各表。发表原页入口是 `round-174/author-g00/`、`before-exec/`、`after-exec/`，首末完整回读摘要依次为 `8b0200614aaf`、`61a94ad3540c`、`8216975a60fb`，对象回读 `caace1aa9c2c`。实际派单 `dispatches/review.json` 为 `d1c878769c8e`，同一作者 G04 为 `3eb16de2cac3`，停写收据为 `59eccbda3090`。 [固定工作令第 31 条](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600) [104 的 RTC 既有边界](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md#L55)

## 可消费范围与待证

主线可据本独审登记 `R173-01` 闭、`R174-01` 开。待证件来源补录之外，本批可在给定类型和值域内消费 BCD 的两分支类型、短路计数、双向往返、编码次序以及修订后图的两类边。`U174-01` 保留实际活动头、编译器探针分支、诊断、符号及链接产物的证据缺口。`U174-02` 保留真实 RTC 采样、模式、日历字段、越域或有副作用输入等边界。两者继续登记为证据边界，与新增 D00 分列。

本席使用固定 Git 对象、已保留的 API／讨论原页、普通文本解析和有限整数核算。项目程序或脚本、预处理、编译、链接、Graphviz、QEMU、实机及硬件 I/O 的本席执行次数均为零。完整本地 P9 和运行时状态均为 `NOT_RUN`。
