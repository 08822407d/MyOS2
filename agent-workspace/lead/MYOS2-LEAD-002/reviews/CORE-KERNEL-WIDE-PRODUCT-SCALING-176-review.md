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
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md
open_questions:
- R176-01 的证据件逐边原始提取字段。
- R176-02 的待证件旧来源行段。
- U174、U175 继承原范围和重启条件。
- U176-01 工具链与布局产物待证，U176-02 题外输入和设备状态待证。
followup_id: CORE-KERNEL-WIDE-PRODUCT-SCALING-176
role_instances:
  coordinator:
    task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
    canonical: MYOS2-A-X14
    client_model: gpt-6.2-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a235e6-b118-7e41-bbda-3a254d9d0298
    canonical: MYOS2-LEAD-002-CODEX-EXEC-36
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a235f6-0bec-7360-90d9-df73018d2eab
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-176
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a23600-3cae-7c41-b817-1ead83739567
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-177
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-36
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-176
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-177
published_by: MYOS2-A-X14
reviewed_exec_short12: bebc77514916
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 13/13/0
independent_recheck_P6: 13/13/0
independent_report_sha256_short12: 454de2fd7e12
designed_contract_sha256_short12: 6ca72e10e1eb
D00:
- R176-01
- R176-02
closed_items:
- R175-01
- R175-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第176批独立技术裁定与主线采纳

第176批11例宽乘积右移、符号恢复和两步除法通过有界复核，R175-01、R175-02 已闭。正式裁定 RETURN_DOCUMENTATION。R176-01 要补存两份图五条边的实际提取字段，R176-02 要补齐待证件对 R173-01 和旧 E14、E15 的来源行段。复核 P6 为 13/13/0，完整本地 P9 与实际运行待证。

X14 已核对合同、执行提交 `bebc77514916`、原作者的发表后回读，以及独立审阅者 MYOS2-LEAD-002-CODEX-REVIEW-176 的具名原件。主线采纳该审阅者的有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 和正式裁定 `RETURN_DOCUMENTATION`。本轮仍开放项为R176-01、R176-02，本轮判闭项为R175-01、R175-02。完整本地 P9 和实际运行待证。

MYOS2-LEAD-002-CODEX-EXEC-36 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7340047879)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-176 提交。MYOS2-A-X14 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-177 提交[后继合同](../247-kernel-integer-rounding-contract.md)。

以下为独审原件，SHA-256 短12 为 `454de2fd7e12`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-WIDE-PRODUCT-SCALING-176
record_type: independent_technical_review
evidence_class: 固定提交原字节、发表原页、独立有限整数复算、具名独审裁定
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
reviewer: MYOS2-LEAD-002-CODEX-REVIEW-176
reviewer_task_id: 01a235f6-0bec-7360-90d9-df73018d2eab
reviewer_agent_path: /root/reviewer_176
parent_publisher: MYOS2-A-X14
parent_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
date: '2026-12-02'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
reviewed_exec: bebc77514916
exec_parent_short12: 3221fd6694e9
lead_release_short12: a2dbc69c5058
direct_master_short12: e8e60cd19540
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
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-calendar175-reviewed-wide-product176.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/drivers/rtc/lib.c
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/asm-generic/div64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/kernel.h
- mykernel/include/linux/kernel/bcd.h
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
- review-kit@590e4eb16508/README.md
- review-kit@590e4eb16508/archive/agent-guidance/norm-candidates/README.md
- review-kit@590e4eb16508/FULL-RULES.md
local_inputs_read:
- snapshots/guidance/reading-ranges.json
- snapshots/guidance/verification.json
- snapshots/window-174-178/ops/README.md
- snapshots/window-174-178/ops/packets.py
- snapshots/window-174-178/round-176/state.json
- snapshots/window-174-178/round-176/package.json
- snapshots/window-174-178/round-176/dispatches/author.json
- snapshots/window-174-178/round-176/dispatches/review.json
- snapshots/window-174-178/round-176/author-stop.json
- snapshots/window-174-178/round-176/author-g00
- snapshots/window-174-178/round-176/before-exec
- snapshots/window-174-178/round-176/after-exec
- snapshots/window-174-178/round-176/after-exec/objects
- snapshots/window-174-178/round-176/after-exec/comment-7340047879.json
- snapshots/window-174-178/work-176/author-36/author-g04.json
read_channel: 隔离副本固定 Git 对象、归档 GitHub 原始 JSON、项目和外部规范原件、独立普通整数与文本核算
status: final
bounded_technical: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
mainline_adoption: PENDING
open_items:
- R176-01
- R176-02
closed_items:
- R175-01
- R175-02
inherited_closed_items:
- R173-01
- R174-01
independent_recheck_P1: 0
independent_recheck_P6: 13/13/0
new_review_P6: 0/0/0
full_local_P9: NOT_RUN
runtime: NOT_RUN
open_questions:
- R176-01 的证据件逐边原始提取字段。
- R176-02 的待证件旧来源行段。
- U174、U175 继承原范围和重启条件。
- U176-01 工具链与布局产物待证，U176-02 题外输入和设备状态待证。
---

# 第 176 批独立技术审阅

**有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定 `RETURN_DOCUMENTATION`。** 我从固定源码重算了 11 例，两路宽积右移、带符号幅值恢复和分两步求商的结果全部相合。175 的闰年谓词和年份加数分别满足原退回条件，判闭 `R175-01`、`R175-02`。176 的证据件少了五条更正边的逐边摘录，待证件有两处引用范围未覆盖所指内容，分别登记 `R176-01`、`R176-02`。本席复核 P6 为 `13/13/0`，主线采纳待定。

## 本批开放项

**R176-01 · 证据件的逐边提取记录缺字段值。** 246 合同 L170、258 要求证据件记录从两种载体各自提取的五条旧边字段及复算差量。冻结的证据件 L598–615 给出字段名、每份 5/5、数值复算和差量。五条 ID 只见于头部的旧对象定位。以 `normalize.year_guard` 为例，单读该件无法提取新边的 `rtc.jan_feb → gregorian.year`、`VALUE_FLOW`、`always`、布尔加数及所用旧窗这一条记录。另两条月份、日序控制边也无对应的完整记录。两张原图确实具有这些字段，独取结果列在下表。补正的判据是在证据件的定点补录中，可将每条实取的 ID、端点、边种、值式、守卫、加数角色和定位分别回指冻结事实件与 DOT。相同字段可共用一行，保留两份来源和已有数值差量即可。 [246 合同要求](https://github.com/08822407d/MyOS2/blob/a2dbc69c5058/agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md#L170) [176 证据件原段](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md#L596)

**R176-02 · 待证件的来源行段有两处缺口。** 一处在 `inherited_closed_items`。该件 L360–369 点用 175 主审 L226–228 说明 R173-01 已闭，但同一件顶部 L50–63 对同一 Blob `a4b8ad10abdf` 所列四段没有这三行。另一处在 `U175-02`。L434 的 `supporting_evidence` 回指 L118–129，其旧证据件 `795418c125bc` 的三段为 L232–256、323–397、433–459。L463–464 明列的旧 E14、E15 分别在该旧件 L399–408、410–419，标签行是 L405、416。两窗均落在所列范围之外。上述三个原位置确实存在，继承的四条 U 项字段、适用范围和重启条件也与原件相合。补正的判据是待证件的逐件来源能覆盖 R173-01 的实际取证位置，U175-02 的支持段能提取 E14 和 E15，并保留其余已列范围。旧裁定与待证事项各守原范围。 [176 待证件来源](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml#L50) [U175-02 引用](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml#L456) [旧 E14、E15](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md#L399)

## 175 两项分别判闭

175 原正文 L215 和旧图的两条值边只说“模四”。旧事实件 L1517–1532、DOT L208–209 保留分支守卫，值缺少等零判断。旧事实件 L1567–1575、DOT L214 把年份加数记为选择表达式的控制边，毗邻的月份和年内日确实使用条件表达式。两条年份分组原位可见于旧事实件 L1594–1602、1621–1629 和 DOT L217、220。175 已采纳裁定给出这两项各自的闭合条件。两个执行提交中的 175 原目录树均为 `57323247259f`。 [175 原判据](https://github.com/08822407d/MyOS2/blob/a2dbc69c5058/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md#L257) [固定 RTC 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L99)

我分别解析事实件的 YAML 边和 DOT 的引号属性，按每件自己的源定位与原始秒数复算。下表的行号逐列来自两份冻结件，五条 ID 均是原 ID。E 号在本表均属 175。

| ID | 事实件 / DOT 起行 | 起点 → 终点 | 边种及守卫 | 实取值式 | 定位 |
| --- | --- | --- | --- | --- | --- |
| `year.leap_yoc` | 727 / 684 | `rtc.yoc → rtc.is_leap_year_local` | `CONDITIONAL_VALUE`，`year_of_century != 0` | `year_of_century % 4 == 0` | E08 |
| `year.leap_century` | 736 / 685 | `rtc.century → rtc.is_leap_year_local` | `CONDITIONAL_VALUE`，`year_of_century == 0` | `century % 4 == 0` | E08 |
| `normalize.year_guard` | 745 / 686 | `rtc.jan_feb → gregorian.year` | `VALUE_FLOW`，`always` | `year + is_Jan_or_Feb`，操作数 `is_Jan_or_Feb` | E10、E11 |
| `normalize.month_guard` | 755 / 687 | `rtc.jan_feb → gregorian.mon0` | `GUARD_CONTROL`，`is_Jan_or_Feb` | `is_Jan_or_Feb ? month - 12 : month` | E10、E11 |
| `normalize.yday_guard` | 765 / 688 | `rtc.jan_feb → gregorian.yday0` | `GUARD_CONTROL`，`is_Jan_or_Feb` | `is_Jan_or_Feb ? day_of_year - 306 : day_of_year + 31 + 28 + is_leap_year` | E10、E12 |

**R175-01 CLOSED。** 176 正文 L292 给出完整二支谓词。按固定 `rtc_time64_to_tm` L99–112，从原秒数除以 86400，求世纪、世纪内年及三月起算日。两种载体各自得到下面四行。T04、T07、T10 的余数为 3、0、1，比较等零分别得假、真、假。把余数直接转布尔会把三例一基日序改成 366、60、61，与源式所给 365、61、60 的差分别为 +1、−1、+1。 [176 正文](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling.md#L290) [事实件五边](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml#L727) [DOT 五边](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot#L684)

| 例 | 原秒数 / 整日 | 世纪 / 世纪内年 / 三月日 | 取模数 / 余数 / 局部闰 | 计算年 / 计算月 / 布尔加数 | 公历年 / 零起月 / 零基日序 / 一基日序 |
| --- | --- | --- | --- | --- | --- |
| T04 | 946684799 / 10956 | 19 / 99 / 305 | 99 / 3 / 0 | 1999 / 11 / 0 | 1999 / 11 / 364 / 365 |
| T05 | 946684800 / 10957 | 19 / 99 / 306 | 99 / 3 / 0 | 1999 / 12 / 1 | 2000 / 0 / 0 / 1 |
| T07 | 951868800 / 11017 | 20 / 0 / 0 | 20 / 0 / 1 | 2000 / 2 / 0 | 2000 / 2 / 60 / 61 |
| T10 | 4107542400 / 47541 | 21 / 0 / 0 | 21 / 1 / 0 | 2100 / 2 / 0 | 2100 / 2 / 59 / 60 |

**R175-02 CLOSED。** RTC L122 产出 `day_of_year >= 306`，L125 将计算年和此布尔量传入同一次加法。第二条输入边在事实件 L784、DOT L690，源端为 `rtc.calc_year`，操作数为 `year`。L126、129–130 分别选择月、零起年内日，L136 才将后者加一。T04→T05 跨过 305/306，两份图独取的年、月、两个日序零差，亦与从纪元整日独立取得的公历日期相合。旧年份分组只见于引用及分组说明。作者交付时将两项登记为待独审，以上判闭由本席作出。

## 十一例宽整数复算

本席以普通整数分别走分字路径和整乘积路径。取 `W=2^32`，两种 A 定义分别按各自文本前提解释，位移限 0–127。软件 A 与 C 中 `__BIG_ENDIAN` 已定义时成员声明顺序为 `high, low`，其余为 `low, high`。具名成员对应数值高低字、所列 GNU 语义及 32/64 位宽均为题设。B 的绝对值和缩放后幅值可由非负 s64 表示。C 使用正 u32 倍率与除数，终商适配 u64。

**A。** 固定 `math64.h` L156、164、170、188 给出两个配置宏的合取、外层另一支及两个同名覆盖门。L167 先升为 unsigned __int128，再乘、移、转 u64。L203–209 的低高输入字为 `al=ffffffff`、`ah=0000ffff`、`bl=fffffffd`、`bh=00010001`。四个叶子调用按源码次序得到 `fffffffc00000003 / 00010000fffeffff / 0000fffefffd0003 / 00000000ffffffff`。取原 rl 高字、rm 低字、rn 低字相加，得到 `c1=00000002fffbfffe`，写 rl 高字 `fffbfffe`，送出进位 2。进位加 rm、rn 高字及原 rh 低字得 `c2=000000010001ffff`，写 rh 低字 `0001ffff`，送出进位 1。原 rh 高字加一成为 `00000001`。所得 `H=000000010001ffff`、`L=fffbfffe00000003` 满足 `P=H×2^64+L=a×b`。L224–228 的有序返回与直接计算 `(P >> s) mod 2^64` 相合。 [两种定义与两级进位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/math64.h#L156)

| 例 | 原位移 | 实取路径 | 两路结果 u64 |
| --- | ---: | --- | --- |
| A01 | 0 | 提前返回 L | `fffbfffe00000003` |
| A02 | 4 | L 右移四位，拼入 H 左移六十位的低 64 位 | `ffffbfffe0000000` |
| A03 | 64 | H 右移 0 | `000000010001ffff` |
| A04 | 68 | H 右移 4 | `0000000010001fff` |

**B。** `s64 → __s64 → signed long long`。固定 `abs` 外层首选 long long，内宏测试 signed 或 unsigned 候选的类型相容性，在本题用带符号临时值 `__x` 求幅值。入口实际以幅值、原 b、原 shift 调用 A，A 返回后才查原 `a < 0`。负支将 ret 转 s64 后取负，赋回 u64 并返回。B02 的 −15 直接向下取整除以二得 −8，源码次序给 −7。B03 命中负支，缩放幅值已为零。 [幅值候选](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/math.h#L119) [调用与符号恢复](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/math64.h#L234)

| 例 | a、b、shift | 幅值积 / 移后幅值 | 负支 / 数学结果 | 返回 u64 |
| --- | --- | --- | --- | --- |
| B01 | 5、3、1 | 15 / 7 | 否 / 7 | `0000000000000007` |
| B02 | −5、3、1 | 15 / 7 | 是 / −7 | `fffffffffffffff9` |
| B03 | −3、2、3 | 6 / 0 | 是 / 0 | `0000000000000000` |

**C。** 第一次 `do_div(rh.ll,d)` 用原 rh 求余 R1，再将商 QH 写回 rh.ll，外围把宏值 R1 写入 rl 高字。第二次被除数为 `R1×W+lo32(rl原)`，宏写回商 QL，其余数 R2 随独立表达式丢弃。最后以 rh 低字重写商高字，函数交还 `Q=QH×W+QL`。我用整积单次求商余交叉检查，四例均满足 `a×m=d×Q+R2`、`0≤R2<d`。C02→C03 只换除数，R1 从 1 到 2，第二次被除数正好增加 W。C04 的积以高、低 64 位表示为 `1`、`800000000000000f`。复用这例给 A 右移 2 位也得 `6000000000000003`，先截为低半再除则得 `2000000000000003`。 [两次宏使用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/math64.h#L264) [宏表达式及两种输出](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/div64.h#L44)

| 例 | a 十六进制，m/d | 初始 rl / 高字进位 | N1 → QH，R1 | N2 → QL，R2 | 返回 u64 |
| --- | --- | --- | --- | --- | --- |
| C01 | `11`，5/4 | 85 / 0 | 0 → 0，0 | 85 → 21，1 | `0000000000000015` |
| C02 | `1fffffffb`，5/4 | 21474836455 / 4 | 9 → 2，1 | 8589934567 → 2147483641，3 | `000000027ffffff9` |
| C03 | `1fffffffb`，5/7 | 21474836455 / 4 | 9 → 1，2 | 12884901863 → 1840700266，1 | `000000016db6db6a` |
| C04 | `8000000000000005`，3/4 | 15 / 0 | 6442450944 → 1610612736，0 | 15 → 3，3 | `6000000000000003` |

## 图、来源与正式引文

我独立解析每件的来源头，逐项从所列固定提交取 Git Blob，并查路径、物理行界及内部引用。六件的 11 项共用字段、阶段、作者实例、署名与分支身份相符。事实件和 DOT 各有 52 节点、71 边，缺边、增边及对应字段差量均为 0。每份有 115 次边定位引用。按固定定义复查，7 条调用涵盖 A 的 4 次叶子调用、B 调 A 及 C 的 2 次叶子调用。4 条宏展开分别对应 B 的外内宏和 C 的两次除法。A 的两处配置选择与位移守卫分开，C 的两次商写回和宏余数分流分别可追。仅 C04 的 `MODEL_COMPARE` 为虚线。证据件记录和待证件定位的两项缺口见前。

| 六件 | Blob / SHA-256 短12 | B / LF | 独立来源路径 / 版本身份 | P1 / 正式窗 |
| --- | --- | --- | --- | --- |
| MANIFEST.md | `c67da67429fd` / `c9ac709d3388` | 26141 / 621 | 30 / 33 | 0 / 0 |
| kernel-wide-product-scaling.md | `d5c00588ad23` / `a0375feccfff` | 18089 / 369 | 13 / 13 | 0 / 0 |
| facts-and-boundaries.yaml | `ee09154ccf62` / `0a70ec0ad65b` | 45355 / 1800 | 14 / 14 | 0 / 0 |
| kernel-wide-product-scaling-paths.dot | `5ca2d2d50424` / `91806b767cb5` | 37788 / 755 | 12 / 12 | 0 / 0 |
| deferred-findings.yaml | `77c1375c5c4a` / `28dcd06f772c` | 16324 / 511 | 17 / 17 | 0 / 0 |
| evidence.md | `75b999bf0d6e` / `393848f7ddb0` | 27103 / 654 | 20 / 22 | 0 / 13 |

逐个以完整路径和真实符号重开定义，用物理行切 Git 原字节，与证据件标签后的代码块、两张图的定位和 246 的窗表比对。每窗均支撑相邻断言。下表的 M、A、D 分别指来源头中的 `math64.h`、`math.h`、`asm-generic/div64.h`。

| 窗 | 源文件及物理行 | 证据件标签行 | 窗摘要 | 窗 | 源文件及物理行 | 证据件标签行 | 窗摘要 |
| --- | --- | ---: | --- | --- | --- | ---: | --- |
| E01 | M 133 | 373 | `7001aa8c2cb7` | E08 | M 241 | 463 | `da0df98484ef` |
| E02 | M 167 | 384 | `a522ea919d32` | E09 | M 243–246 | 474 | `1c3872444e4e` |
| E03 | M 206–209 | 395 | `ec3354935d3c` | E10 | M 264–266 | 488 | `0a94245eb597` |
| E04 | M 216–218 | 409 | `1b666ef1b2f7` | E11 | D 47–49 | 501 | `e6799c3363d9` |
| E05 | M 224–228 | 422 | `c1b718d55bc9` | E12 | M 269 | 514 | `bbc963e4fa6d` |
| E06 | A 119–120 | 437 | `577cdae68769` | E13 | M 272–275 | 525 | `40ff6405a2b9` |
| E07 | A 136–139 | 449 | `4b4f082bff6e` | | | | |

完整定义在 M L132–134、165–168、189–229、234–247、251–276，A L119–134、136–140，D L44–50。13 窗按序合计 1,327 B、36 LF、169 TAB，摘要 `de345e5e5a97`。另核 18 个普通定位和 5 个 175 引文，旧窗继续记入 175。六件共 170,800 B、4,710 LF，P1 每件零命中，MANIFEST 自检与本席独立逐窗回数均为 `13/13/0`。本审阅原件新增正式窗为 `0/0/0`。

## 本人接收、发表物证和适用范围

本人是 `MYOS2-LEAD-002-CODEX-REVIEW-176`，实例 `01a235f6-0bec-7360-90d9-df73018d2eab`，派单原件短摘要 `96e9bb24add2`，本地导航名「MYOS2-A-X14-review176 宽乘积缩放独审」。176 作者 EXEC-36 为 `01a235e6-b118-7e41-bbda-3a254d9d0298`，246 设计者为 `01a235d6-f167-75e0-80a5-131c01e61762`。三席独立，本席未参与受审内容的设计、写作或修订。客户端登记依次为独审 Astra/max、作者 Sol/max、设计 Astra/max。X14 是唯一发表人，父实例 `01a22f30-ddbe-7641-aeca-413102bb53f7` 登记 Astra/ultra。实际后台模型和档位为 `UNATTESTED`。

我从 `lead@a2dbc69c5058` 分段读取来源头前 16 项现行规范，各自覆盖 L1 至末行，依次为 610、52、63、117、108、41、45、79、68、58、65、68、140、59、67、122 行。工作令 Blob `ddc6117ded77`，摘要 `199d80aca4e3`，索引原止 L574，本席读至 §31 L600–610。246 合同 L1–275 的 Blob `b826b0f04ff8`，175 主审的 Blob `a4b8ad10abdf`，同提交检查点的 Blob `1ab1d30a3daf`。本次局部接收以 MyOS2 工作令、246 和真实派单为权威。

MA `1.1-r10.359` 本人读发布 L1–17、包与分发 L1–35 / L1–33、入口及模型登记 L1–49 / L1–94、review-kit 两份 README L1–19 / L1–94。共用原文从 L1 读到 L572，103,946 B，摘要 `c875594cc212`。15 个原成员 01–14、16 与合本文字段落逐字节相同，合计 103,696 B。Mne `273f02080353` 的 README L1–44、接收命令 L1–86、批准规范 L186–205、登记 §7 L445–595 用于本席接收和命名。本次实读取自索引指向的原件，读段索引和核验索引短摘要 `a2489297cf4c`、`19cb715bf67f`。 [工作令 §31](https://github.com/08822407d/MyOS2/blob/a2dbc69c5058/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600)

我按 `round-176` 的原始页重查 G00、写前和写后的四个 ref、原 PR 与全分页，三个快照短摘要依次为 `394838be6e87`、`1e6f7ab41d92`、`13206dcc139b`。PR16 保持 Open/Ready，顶评 13、review 1、行评 0。PR17 保持 Open/Draft，顶评由 353 到 354，review 30、行评 0，原记录及两个 PR 的正文相同。作者标记三次计数为 0、0、1，唯一新增顶评为 7340047879。Git 及留存 commit/compare 均给出单父 `3221fd6694e9 → bebc77514916`。原 2,380 个非树条目逐一同路径、模式、类型、对象号，新树 2,386 个。六件各自的固定提交 Contents、发表时活动分支 Contents、Git Blob API 解码字节与固定 Git 字节相同。16:52:49 完成发表流程 G04，16:53:28 同一作者完成本人 G04 并停写，均为上海时间。作者停写凭据摘要 `1017689264e2`，本人回读证明摘要 `dc7df007a3a1`。 [PR17 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7340047879)

P9 的可读项已核真实来源通道、直接 master 公约 L6 原句、分支双向指纹及适用措辞。编译选项在 time L41 / master L40 的整行摘要为 `cbbe2a0a6613` / `c507a180ec1d`，panic 两边 L79 为 `fbc05cdd7f27` / `274d8814828a`，四行均本侧一次、对侧零次。第 9、10、12 项的代码件、补丁、聊天拆件条件均未触发。U174-01/02、U175-01/02 继续保留原工具链、设备、时区及值域边界。U176-01 记录活动覆盖门、ABI、诊断与产物待证，U176-02 记录题外位移、极值、零除数、过宽商及副作用输入待证。阶段 2 的本次工作限 Git、文本与普通整数复核。完整本地 P9、项目程序或脚本、预处理编译链接、Graphviz、QEMU、实机与真实设备 I/O 均为 `NOT_RUN`。
