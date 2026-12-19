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
- agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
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
---

# 第175批独立技术裁定与主线采纳

第175批十例九字段、六例历法差量及两种年内日通过有界复核，R174-01 已闭。正式裁定 RETURN_DOCUMENTATION。R175-01 要在正文及两种图记录补足闰年余数等零判断。R175-02 要把年份重标的布尔加数准确标作数值关系。复核 P6 为 16/16/0，完整本地 P9 未跑。

X14 已核对合同、执行提交 `3221fd6694e9`、原作者的发表后回读，以及独立审阅者 MYOS2-LEAD-002-CODEX-REVIEW-175 的具名原件。主线采纳该审阅者的有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 和正式裁定 `RETURN_DOCUMENTATION`。本轮仍开放项为R175-01、R175-02，本轮判闭项为R174-01。完整本地 P9 和实际运行待证。

MYOS2-LEAD-002-CODEX-EXEC-35 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7338907925)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-175 提交。MYOS2-A-X14 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-176 提交[后继合同](../246-kernel-wide-product-scaling-contract.md)。

以下为独审原件，SHA-256 短12 为 `dee71269161b`。

---
task_id: MYOS2-LEAD-002-CODEX-REVIEW-175
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-RTC-CALENDAR-FIELDS-175
record_type: independent_review_recommendation
evidence_class: FIXED_SOURCE_MODEL_AND_RETAINED_PUBLICATION_BYTES
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
reviewer_task_id: 01a235c7-23ca-79f1-bce1-39ef7a7256e7
reviewer_agent_path: /root/reviewer_175
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-35
reviewed_author_task_id: 01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76
reviewed_contract_designer_task_id: 01a235ab-aa5f-71a3-afdc-b3f88d9f1178
parent_coordinator: MYOS2-A-X14
parent_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
client_selected_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
date: '2026-12-02'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_short12: 1f892c961e2c
reviewed_exec_short12: 3221fd6694e9
only_parent_short12: b1399c949365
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
- agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-bcd174-reviewed-calendar175.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/facts-and-boundaries.yaml
- mykernel/debug/panic.c
- mykernel/drivers/rtc/lib.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/bcd.h
- mykernel/include/linux/kernel/kernel.h
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/rtc.h
- mykernel/include/linux/kernel/time_type_declaration.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/linux/rtc.h
- mykernel/lib/bcd.c
- mykernel/scripts/options_flags.cmake
- mykernel/time/time_type_declaration.h
guidance_inputs_read:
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
local_inputs_read:
- snapshots/guidance/reading-ranges.json
- snapshots/guidance/verification.json
- snapshots/guidance/review-kit/FULL-RULES.md
- snapshots/guidance/review-kit/README.md
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md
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
- snapshots/window-174-178/ops/README.md
- snapshots/window-174-178/work-174/review/review-handback.json
- snapshots/window-174-178/round-174/after-exec/objects/fixed-4.json
- snapshots/window-174-178/round-174/after-exec/objects/active-4.json
- snapshots/window-174-178/round-174/after-exec/objects/blob-4.json
- snapshots/window-174-178/round-175/dispatches/review.json
- snapshots/window-174-178/round-175/dispatches/author.json
- snapshots/window-174-178/round-175/state.json
- snapshots/window-174-178/round-175/package.json
- snapshots/window-174-178/round-175/author-stop.json
- snapshots/window-174-178/round-175/author-g00
- snapshots/window-174-178/round-175/before-exec
- snapshots/window-174-178/round-175/after-exec
- snapshots/window-174-178/round-175/after-exec/objects
- snapshots/window-174-178/round-175/after-exec/comment-7338907925.json
- snapshots/window-174-178/work-175/author-35/author-g04.json
read_channel: 隔离根固定 Git 对象、留存 API 原页及本席普通文本、有限整数复算
status: final
technical_recommendation: PASS_BOUNDED_SOURCE_MODEL
formal_recommendation: RETURN_DOCUMENTATION
open_items:
- R175-01
- R175-02
closed_items:
- R174-01
inherited_closed_items:
- R173-01
open_questions:
- R175-01 正文和两份图记录遗漏局部闰年谓词的余数等零判断。
- R175-02 年份加布尔量在两份图中标成选择表达式的控制边。
- U174-01/02 继承 BCD 工具链及设备、越域和副作用输入的证据边界。
- U175-01 余数指针的工具链诊断、接受状态与产物待证。
- U175-02 设备、时区、负秒及全域年份映射待证。
independent_recheck_P1: 0
independent_recheck_P6: 16/16/0
new_review_P6: 0/0/0
full_local_P9: NOT_RUN
runtime: NOT_RUN
mainline_adoption: PENDING
fixed_input_rows_1based:
  1f892c961e2c: 1–19, 26, 30
  3221fd6694e9: 20–25
  b1399c949365: 33–36
  cdd563294349: 27–29
  1cd9d0d67812: 31–32
  a039d9803ade: 37–50
  e8e60cd19540: 3, 37, 49
---

# 第 175 批独立技术审阅

**正式裁定 `RETURN_DOCUMENTATION`。有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`。** 十个给定秒数的九字段、六例三月历差量、两种年内日和十六个 P2 窗均复核相合。175 待证件已满足 174 的独取条件，判闭 `R174-01`，沿用 `R173-01` 已闭。新开 `R175-01` 与 `R175-02`，均限于说明或图边如何表达源码。X14 主线采纳待定。

## 两项正式退回

**R175-01 · 局部闰年标志漏写余数等零。** 正文 L215 说标志在世纪内年非零时取其模 4，否则取世纪号模 4。事实件的图记录 L1517–1532 与 DOT L208–209 的 `year.leap_yoc`、`year.leap_century` 也将“模四”直接连到局部 `bool`。固定 R L111–112 在两支都比较 `% 4 == 0`。若直接把余数转 `_Bool`，则 99、20、21 模四的余数 3、0、1 将给出真、假、真。源码给出假、真、假。T04、T07、T10 的 `tm_yday` 会由正确的 365、61、60 变成 366、60、61。事实件六例的 `local_leap_rule`、正文结果表与 E08 引文本身均正确。闭合条件是在正文及两份图的对应值边都能独立读出完整谓词，用这三例复核两个守卫和取值。 [正文争点](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md#L215) [事实件两边](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml#L1517) [DOT 两边](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot#L208) [闰年谓词](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L111)

**R175-02 · 年份重标的加数被记作控制边。** `normalize.year_guard` 在事实件 L1567–1575 和 DOT L214 都是 `GUARD_CONTROL`，标签声称按 `is_Jan_or_Feb` 选择表达式。R L125 每次都求同一加法，布尔量作为第二个操作数。R L126 与 L129–130 才用条件运算符分别选月份、年内日表达式。T04 和 T05 的计算年同为 1999，一例加 0，一例加 1，结果 1999 和 2000 都正确。现有两条 `normalize.year_*` 的“加零／加一”可作数值分情况说明。闭合条件是两份图均能沿数值边从该布尔量到年份加法，并将等价的分情况说明与源码中的条件选择区分开。此项仅裁定源文本关系，机器指令未查。 [事实件类别和标签](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml#L1567) [DOT 类别和标签](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot#L214) [年、月、日重标的原式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L125)

## 从单件重建 R174-01

我从已发表的 175 `deferred-findings.yaml` 单独解析 `corrections_174`，依其中 `supersedes` 重新取得 `exec@b1399c949365` 的原件。原 Blob `c81b9a45724b`，3,411 B、84 LF，SHA-256 短12 `398b6196d06c`。原 L22–29 列七项，L54–61 引四处。174 固定提交、当时活动执行线和 Blob API 三份解码字节与 Git 对象相同。两批提交中的 174 原目录树均为 `cfe101d32b34`。原件的 `U174-01/02` 与新件 L218–250 逐字段相等。 [174 退回依据](https://github.com/08822407d/MyOS2/blob/1f892c961e2c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md#L243) [174 原件](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L22) [175 补录](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml#L187)

新件 L251–323 前七项按旧 L23–29 原顺序指向 244 合同、173 主审、173 事实件和图、BCD 头和实现、104 主审，逐条路径和固定 Blob 均合。七个 Blob 依次为 `9b289dcf8025`、`a4396779acd4`、`67436182e088`、`eccc04d24dc0`、`bd6628b4b74c`、`34d7c90a9361`、`f50c9a10ec95`。末两项恰为内核与 UAPI 的 `int-ll64.h`。175 待证件自己的来源头 L32、L37 也列足两条。仅读该件 L324–460 即可得到下表的四个源窗。分别交叉提取冻结的 174 facts、evidence 与 MANIFEST 后，每窗与原始行字节一致。

| 174 定位 | time 源 Blob、行段和用途 | 174 facts 起行 / evidence 引文行 | B / LF / TAB | 窗 SHA-256 短12 |
| --- | --- | --- | --- | --- |
| E01 | `bd6628b4b74c` L8–9，`bcd2bin` 定义 L7–10 | 2428 / 58–59 | 77 / 2 / 11 | `1de36e738a08` |
| E02 | `bd6628b4b74c` L13–14，`bin2bcd` 定义 L12–15 | 2448 / 70–71 | 77 / 2 / 11 | `9c56406cee7d` |
| O05 | `101d49bbd30f` L11–15，`u8` 取 `__u8` | 2641 / 181–185 | 100 / 5 / 7 | `317eb3f03553` |
| O06 | `14802a5ae5f4` L19–21，`__u8` 取 `unsigned char` | 2658 / 195–197 | 60 / 3 / 7 | `a451f9783f12` |

旧 facts L3055–3062 与旧件 L54–61 的引用段逐字相同。旧 MANIFEST L259–260 列两份类型头。四窗共 314 B、12 LF、36 TAB，O06 首空行仍在。旧窗记入 174 历史，175 新 P6 另计。

## 十例字段、世纪边界与两个日序

我分别实现了两种普通整数核算。第一种从 1970 年起依公历年长和月长扣去整日，独立求年、月、日和本年累计天数。第二种从 R L99–136 的值与位宽逐式求三月历，再重标为自然历。星期还与普通日期库核对。两路结果与合同 L173–182 十行、正文 42 行数表、事实件十个完整样例及六组各 25 个中间字段一致。下表的年月日列取 `tm_year / tm_mon / tm_mday`，时刻列为 `tm_hour / tm_min / tm_sec`。星期与末列的一基数分别是 `tm_wday`、`tm_yday`。十例第九字段 `tm_isdst` 均为 0。 [日商和余数接口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/math64.h#L55) [固定转换定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L55) [十例冻结数据](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml#L372)

| 例 | 输入秒 | 整日 / 日内秒 / 扣小时后秒 | 星期 | 时刻 | 年 / 月 / 日字段 | 平闰行 / 月前缀 | 零基 / 一基 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T01 | 1 | 0 / 1 / 1 | 4 | 00:00:01 | 70 / 0 / 1 | 0 / 0 | 0 / 1 |
| T02 | 259199 | 2 / 86399 / 3599 | 6 | 23:59:59 | 70 / 0 / 3 | 0 / 0 | 2 / 3 |
| T03 | 259200 | 3 / 0 / 0 | 0 | 00:00:00 | 70 / 0 / 4 | 0 / 0 | 3 / 4 |
| T04 | 946684799 | 10956 / 86399 / 3599 | 5 | 23:59:59 | 99 / 11 / 31 | 0 / 334 | 364 / 365 |
| T05 | 946684800 | 10957 / 0 / 0 | 6 | 00:00:00 | 100 / 0 / 1 | 1 / 0 | 0 / 1 |
| T06 | 951868799 | 11016 / 86399 / 3599 | 2 | 23:59:59 | 100 / 1 / 29 | 1 / 31 | 59 / 60 |
| T07 | 951868800 | 11017 / 0 / 0 | 3 | 00:00:00 | 100 / 2 / 1 | 1 / 60 | 60 / 61 |
| T08 | 962454896 | 11139 / 45296 / 2096 | 6 | 12:34:56 | 100 / 6 / 1 | 1 / 182 | 182 / 183 |
| T09 | 4107542399 | 47540 / 86399 / 3599 | 0 | 23:59:59 | 200 / 1 / 28 | 0 / 31 | 58 / 59 |
| T10 | 4107542400 | 47541 / 0 / 0 | 1 | 00:00:00 | 200 / 2 / 1 | 0 / 59 | 59 / 60 |

以 86400 求商余，所有余数都在 0 至 86399，且逐行满足 `t = 86400 × days + 3600 × H + 60 × M + S`。星期取 `(days+4)%7`，T02→T03 从周六到周日。T08 的 45296 秒扣 12 小时余 2096 秒，即 34 分 56 秒。T09/T10 先以 `time64_t → __s64 → signed long long` 保存原秒数，`int days` 接整日商。`div_s64_rem` 返回 `s64`，形参 `s32 *remainder` 经别名是 `signed int *`，调用传 `unsigned int secs` 的地址。`rtc_time64_to_tm` 返回 `void`，经输出指针写九个 `int`。本席采用题设中的非负数学余数。真实诊断、接受与生成代码留在 U175-01。

六例中的三个临时量依次等于 `4 × (days + 719468) + 3`、`4 × ((第一项 % 146097) // 4) + 3` 和 `2141 × d + 132377`。第一项整除 146097 得世纪。第二项乘 2939745 得宽积，高 32 位（两次右移 16）给世纪内年，低 32 位经掩码、先整除 2939745 再整除 4 得三月日 `d`。第三项的高 16 位给计算月，先收窄为 `u16` 得低 16 位，整型提升后除以 2141 得零起月内日。所核样本均满足算术宽度，非负整数除法向下取整。

| 例 | 三次 u32 临时量 | 宽积 | 高32 / 低32 | 三月日 / 一二月标志 | 计算年 / 局部闰 | 计算月 / 低16 / 零起月内日 |
| --- | --- | --- | --- | --- | --- | --- |
| T04 | 2921699 / 145859 / 785382 | 428788265955 | 99 / 3586503651 | 305 / 0 | 1999 / 0 | 11 / 64486 / 30 |
| T05 | 2921703 / 145863 / 787523 | 428800024935 | 99 / 3598262631 | 306 / 1 | 1999 / 0 | 12 / 1091 / 0 |
| T06 | 2921939 / 146099 / 913842 | 429493804755 | 99 / 4292042451 | 365 / 1 | 1999 / 0 | 13 / 61874 / 28 |
| T07 | 2921943 / 3 / 132377 | 8819235 | 0 / 8819235 | 0 / 0 | 2000 / 1 | 2 / 1305 / 0 |
| T09 | 3068035 / 146095 / 911701 | 429482045775 | 99 / 4280283471 | 364 / 1 | 2099 / 0 | 13 / 59733 / 27 |
| T10 | 3068039 / 3 / 132377 | 8819235 | 0 / 8819235 | 0 / 0 | 2100 / 0 | 2 / 1305 / 0 |

T04→T05 的 `d` 为 305→306，零基／一基日序由 364／365 回到 0／1。T06→T07 为 365→0，T09→T10 为 364→0。T06 的计算年 1999 令局部布尔值为假，而 `rtc_year_days(29, 1, 2000)` 调用的独立闰年函数用公历 2000 选闰行。T07 与 T10 均取世纪内年 0，世纪 20／21 的整除四判别使 2000／2100 三月前缀为 60／59。双行十三列的 `rtc_ydays` 与独立月长前缀逐格相等，十例使用第 0–11 列。给 `rtc_year_days` 一基日、零起月和完整公历年，返回 `prefix + day − 1`。十例中 `tm_yday` 均比这个返回值大一。 [月前缀表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L23) [零基辅助函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L42) [公历闰年函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/rtc.h#L223)

## 六件来源、图与 P1/P6

| 文件 | Git Blob | SHA-256 短12 | B / LF | 来源路径 / 固定身份 | P1 / 正式标签 |
| --- | --- | --- | --- | --- | --- |
| `MANIFEST.md` | `eb33f48db5d2` | `2b0dd692437e` | 25475 / 519 | 44 / 47 | 0 / 0 |
| `kernel-rtc-calendar-fields.md` | `5e0f29fcbda5` | `7fceb988f456` | 14385 / 247 | 18 / 20 | 0 / 0 |
| `facts-and-boundaries.yaml` | `fd7e9221dc2d` | `d079d27e33e1` | 75197 / 2891 | 17 / 19 | 0 / 0 |
| `kernel-rtc-calendar-fields-paths.dot` | `7cf9387634c3` | `9f7abb59d2d8` | 23015 / 242 | 12 / 14 | 0 / 0 |
| `deferred-findings.yaml` | `a66a6c581707` | `5ecce74e398f` | 19412 / 562 | 23 / 25 | 0 / 0 |
| `evidence.md` | `795418c125bc` | `b8619ed2b190` | 25792 / 507 | 29 / 31 | 0 / 16 |

共 183,276 B、4,968 LF。逐件以 Markdown 首部、YAML 根映射或 DOT 首注释解析，十一项来源键、作者实例、阶段、固定版本和文件身份相符。逐个定位反查实际使用的路径，核含旧资料的三件分别列入原 174 待证、facts、evidence、MANIFEST 和九路来源。引用历史报告自身时保留旧批号，跨 time／master 的同路径按版本判别。六件均无长哈希命中。

我各自解析事实件与 DOT，将 47 节点、66 边的 ID、端点、标签、边种、守卫、证据定位对齐，再按固定定义核语义。两种载体逐条相同，语义缺口见 R175-01/02。实际函数调用两条，分别是入口调用商余数函数、零基序号辅助函数调用公历闰年函数。另有函数返回两条、指针输出一条、字段赋值九条、实参值流六条，以及高低位宏各自的展开和结果。余数经地址写出、整日商经返回赋值。六条虚线中四条为本包提供对照参数，两条为本包比对日序数值，余下六十条为实线。`d >= 306` 控制一二月份的数值重标，月内日始终加一。图的两种载体一致不能替代对源码语义的核验。 [事实件图记录](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml#L971) [DOT 边](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot#L176)

P2 的每窗都从 `time@a039d9803ade` 取完整定义，再按物理行切片，同 `evidence.md` 正式标签后的连续代码块、facts 字节及摘要三方核合。R 是 `drivers/rtc/lib.c`，D、K、Y 是内核头 `math64.h`、`kernel.h`、`rtc.h`，仓库全路径见来源头。完整定义为 R 的 `rtc_time64_to_tm` L55–144 与 `rtc_year_days` L42–45、D 的 `div_s64_rem` L55–59、K 的单行宏 L77、L83、Y 的 `is_leap_year` L223–225。以下每格给出源窗、证据件标签行及窗摘要。

| 窗 | 源行 | 标签行 | SHA-256 短12 | 窗 | 源行 | 标签行 | SHA-256 短12 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E01 | D 57–58 | 238 | `63c976b2892e` | E09 | R 114–116 | 342 | `051ed78aa825` |
| E02 | R 66–69 | 250 | `384d22c06aea` | E10 | R 122 | 355 | `9ba624f9ed61` |
| E03 | R 138–141 | 264 | `1874f1522aef` | E11 | R 125–127 | 366 | `f31434339d45` |
| E04 | R 99–103 | 278 | `ab9b9a35877e` | E12 | R 129–130 | 379 | `777df7a8cbe7` |
| E05 | R 105–108 | 293 | `c8cec7d8387e` | E13 | R 133–136 | 391 | `1fc4dc60a2b9` |
| E06 | K 77 | 307 | `367f4b09945a` | E14 | R 143 | 405 | `e5af493b041e` |
| E07 | K 83 | 318 | `f3e08b8fbaef` | E15 | R 44 | 416 | `152675f05076` |
| E08 | R 110–112 | 329 | `b7e1d253ccb8` | E16 | Y 224 | 427 | `f40e00b591cc` |

16 窗按 E01–E16 拼接共 1,429 B、40 LF、101 TAB、38 个行首 TAB 行，拼接 SHA-256 短12 `e8bd61041dee`。另对 O01–O21 的原文、行界及支撑关系逐项核回固定对象，共 6,787 B、113 LF、161 TAB，拼接摘要 `0b052ddeedab`。正式标签按六件顺序为 `0,0,0,0,0,16`，本席复核 P6 为 `16/16/0`，此报告新增正式窗为 `0/0/0`。两项退回事由均可由现有原窗证明，不改变正式引文的核实数。

## 席位、个人读账和发表证据

独审实例 `01a235c7-23ca-79f1-bce1-39ef7a7256e7` 登记为 `/root/reviewer_175`、Astra/max。245 设计实例 `01a235ab-aa5f-71a3-afdc-b3f88d9f1178` 与本席各自独立。175 作者为 EXEC-35，实例 `01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76`、Sol/max。X14 父实例 `01a22f30-ddbe-7641-aeca-413102bb53f7`、Astra/ultra，是唯一发表人。本席未参与本批设计或撰写，使用本席直接解析的固定材料和普通算术作技术立据。上述模型及档位来自客户端登记，实际后台模型和档位为 `UNATTESTED`。派单原件短摘要 `8930c3769615`。

本人从 `lead@1f892c961e2c` 实读现行 16 项，按来源头前十六项顺序，自 L1 至 EOF 依次为 610、52、63、117、108、41、45、79、68、58、65、68、140、59、67、122 行，覆盖工作令、工作区总指引、公约、协议 v2 和 18/24/28/63/79/110/124/193/194/198/210/223。工作令 Blob `ddc6117ded77`、SHA-256 短12 `199d80aca4e3`。本地读段索引原止 L574，我实读到第 31 条 L600–610。另读 245 全文 L1–255（Blob `84a88ebb67ff`），174 主审（`0adca1c82aec`）的采纳 L74–84、原退回 L243–250 与保留界限 L409–413，并核同次检查点（`625b0e730039`）。

MA 共用版 `1.1-r10.359` 的发布 `016ab9422da4` L1–17、包／分发 `590e4eb16508` L1–35／L1–33、行为入口／模型登记 `b234c6c91a2e` L1–49／L1–94，以及 review-kit README 和候选目录 README 均已实读。`FULL-RULES.md` 本人从 L1 读至 L572，共 103,946 B，SHA-256 短12 `c875594cc212`。逐段与归档原成员 01–14 和 16 同字节，成员合计 103,696 B。Mnemosyne `273f02080353` 只用于任务接收与命名，读 README L1–44、接收命令 L1–86、批准规范 L186–205、登记第 7 节 L445–595。个人读取依据 `reading-ranges.json`／`verification.json` 的短摘要为 `a2489297cf4c`／`19cb715bf67f`。

以 `round-175/author-g00`、`before-exec`、`after-exec` 的四个 ref、开放 PR、两个 PR 的正文、issue 评论、review 和行评原页独立比对至各自终止空页。上海时间分别为 15:50:12、16:01:14、16:01:46。#16 始终 Open/Ready，评论 12、review 1、行评 0。#17 始终 Open/Draft，评论非空页由 100＋100＋100＋51 变为 100＋100＋100＋52，review 30、行评 0。两正文分别为 65,532、65,507 个 UTF-16 单元，旧记录 ID、正文和时间逐条相合。作者标记三次命中 0／0／1。唯一新增评论在发表时标示 G04 待回读，相同作者在 16:02:19 完成实际 G04，随后交停写凭据。该凭据短摘要 `e7722dfd7333`，其本人原回读 `89521f7e4dc5`。 [PR17 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7338907925)

固定 Git 父列表及留存 API commit/compare 显示 `b1399c949365 → 3221fd6694e9`，单父、领先 1 个提交，仅在 175 结果目录新增六件。旧执行树 2,374 个非目录条目的路径、模式、类型和对象号逐一保全，新树计 2,380 个。固定提交 Contents、活动执行分支 Contents、Git Blob API 共十八份解码内容均等于对应固定 Git 字节。lead、time、master 三个 ref 均保持来源头所列固定点。三次全页摘要 `aaef137b91ed`、`e470d6f89271`、`e1c3614f0b0e`，发表后对象索引 `1e58ff23f74a`。收件清单短摘要 `c118407bdd24`。

## P9 与未决边界

按协议 P9 第 1–5、13 项核六件长哈希、标签后的定义内原文、来源路径、行界、P6 数字和 16 个强制窗。第 6–8 项核检索句柄、外部标签、读取通道及双向分支指纹。direct master 公约第 1 节第 2 条整句位于 L6。`options_flags.cmake` 的 time L41 与 master L40，整行摘要分别为 `cbbe2a0a6613`、`c507a180ec1d`。`panic.c` 两侧均 L79，整行摘要依次为 `fbc05cdd7f27`、`274d8814828a`。这四行各在本侧命中一次，对侧全文精确整行零次。第 11 项措辞核过。第 9、10、12 项的适用前提分别是新增代码件、改动块或 diff、聊天降级拆件，本批交付为正常发表的六份分析材料。

`U174-01/02` 延续原批 BCD 的工具链、设备采样、越域及副作用输入边界。`U175-01` 保留指针形参诊断及产物，`U175-02` 保留 RTC、时区、负秒、年代全域和外部状态。以上均为证据边界。技术裁定限合同的十个普通正秒、普通输出对象、零偏移和给定位宽，每个字段是源码模型值。阶段 2 仅执行本席普通文本与整数核对。项目程序／脚本、预处理、编译、链接、Graphviz、QEMU、实机及硬件 I/O 的本席执行次数为零。完整本地 P9 与实际运行均为 `NOT_RUN`。
