---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-WIDE-PRODUCT-SCALING-176
record_type: kernel_wide_product_scaling_analysis_contract
evidence_class: 175 经采纳的具名裁定、固定源码原文、独立有限整数推算
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
designer: MYOS2-LEAD-002-CODEX-DESIGN-176
designer_task_id: 01a235d6-f167-75e0-80a5-131c01e61762
designer_agent_path: /root/designer_175
publisher_designated: MYOS2-A-X14
parent_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
date: '2026-12-02'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time
source_pin_short12: a039d9803ade
exec_parent_short12: 3221fd6694e9
reviewed_lead_short12: 1f892c961e2c
direct_master_short12: e8e60cd19540
adopted_review_sha256_short12: dee71269161b
adopted_technical_verdict: PASS_BOUNDED_SOURCE_MODEL
adopted_formal_verdict: RETURN_DOCUMENTATION
read_channel: 隔离本地固定 Git 对象、逐份规范原件及175已归档的 GitHub 原始回读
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
- agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/149-user-sched-clock-boot-offset-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/00-handoff.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/01-local-github-sync.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/03-MYOS2-A-X14-startup.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/asm-generic/div64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/drivers/rtc/lib.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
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
- snapshots/guidance/review-kit/README.md
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md
- snapshots/guidance/review-kit/FULL-RULES.md
- snapshots/window-174-178/round-175/reviewer-notes/original.md
- snapshots/window-174-178/round-175/state.json
- snapshots/window-174-178/round-175/review-adoption.json
- snapshots/window-174-178/round-175/dispatches/design.json
- snapshots/window-174-178/round-175/package.json
- snapshots/window-174-178/round-175/author-stop.json
- snapshots/window-174-178/round-175/after-exec/verified.json
- snapshots/window-174-178/round-175/after-exec/objects/verified.json
- snapshots/window-174-178/round-175/after-exec/marker-ledger.json
- snapshots/window-174-178/round-175/after-exec/comment-7338907925.json
- snapshots/window-174-178/round-175/after-exec/objects/fixed-0.json
- snapshots/window-174-178/round-175/after-exec/objects/active-0.json
- snapshots/window-174-178/round-175/after-exec/objects/blob-0.json
- snapshots/window-174-178/round-175/after-exec/objects/fixed-1.json
- snapshots/window-174-178/round-175/after-exec/objects/active-1.json
- snapshots/window-174-178/round-175/after-exec/objects/blob-1.json
- snapshots/window-174-178/round-175/after-exec/objects/fixed-2.json
- snapshots/window-174-178/round-175/after-exec/objects/active-2.json
- snapshots/window-174-178/round-175/after-exec/objects/blob-2.json
- snapshots/window-174-178/round-175/after-exec/objects/fixed-3.json
- snapshots/window-174-178/round-175/after-exec/objects/active-3.json
- snapshots/window-174-178/round-175/after-exec/objects/blob-3.json
- snapshots/window-174-178/round-175/after-exec/objects/fixed-4.json
- snapshots/window-174-178/round-175/after-exec/objects/active-4.json
- snapshots/window-174-178/round-175/after-exec/objects/blob-4.json
- snapshots/window-174-178/round-175/after-exec/objects/fixed-5.json
- snapshots/window-174-178/round-175/after-exec/objects/active-5.json
- snapshots/window-174-178/round-175/after-exec/objects/blob-5.json
- snapshots/window-174-178/round-175/after-exec/pr-17/issue-comments-001.json
- snapshots/window-174-178/round-175/after-exec/pr-17/issue-comments-002.json
- snapshots/window-174-178/round-175/after-exec/pr-17/issue-comments-003.json
- snapshots/window-174-178/round-175/after-exec/pr-17/issue-comments-004.json
- snapshots/window-174-178/round-175/after-exec/pr-17/issue-comments-005.json
- snapshots/window-174-178/ops/README.md
- snapshots/window-174-178/ops/packets.py
- snapshots/window-174-178/ops/common.py
- snapshots/window-174-178/ops/round_checks.py
- snapshots/window-174-178/ops/round_publish.py
- snapshots/window-174-178/round-174/design-handback.json
status: final
execution_status: PENDING_RELEASE_READBACK_AND_ACTUAL_DISPATCH
D00:
- R175-01
- R175-02
inherited_closed_items:
- R173-01
- R174-01
full_local_P9: NOT_RUN
runtime: NOT_RUN
open_questions:
- R175-01、R175-02 的本批独审裁定
- 实际工具链选路、联合体布局／代码生成与题外值域
- 原 U174 及 U175 的设备、工具链与超出已读样例范围的证据
---

# 246 号合同 · 第 176 批 · 宽乘积怎样缩成一个 64 位结果

给两个整数相乘，先丢掉乘积的高半部会改变后续右移或除法的结果。本批用四次右移、三组带符号输入和四次乘除，说明固定源码怎样保留需要的位、在哪一步取整，以及函数实际交还什么类型的值。先用原有日期例子补足 175 的两处表达，两个退回项均交 176 独审裁定。

175 的作者提交为 `3221fd6694e9`，唯一父为 `b1399c949365`。原作者 EXEC-35 已完成 G04 并停写。X14 已采纳独审的有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`、正式裁定 `RETURN_DOCUMENTATION`，判闭 `R174-01`，仅 `R175-01`、`R175-02` 开放。175 作者与独审 P6 各为 `16/16/0`。原审阅报告 SHA-256 短12 为 `dee71269161b`。同次发表的 175 主审保留该原件及采纳记录。[175 独审与采纳](reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md) · [175 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7338907925)

## 一、在 176 新件中补正两处

175 旧目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/`。下列旧件均取自 `exec@3221fd6694e9`。设计席逐件比过固定 Git Blob 和 175 G04 留存的固定提交 Contents、活动执行分支 Contents、Git Blob API 三份解码字节。176 作者据固定原件重取受影响的行。两项都保留旧 ID；在新件写限定的 `supersedes`，注明旧路径、对象、行段／边 ID，以及固定源码的完整路径、定义、短对象和行界。继承证据用 `MyOS2:175:…`，新证据用 `MyOS2:176:…`。

| 175 文件 | Git Blob | SHA-256 短12 | 在本次使用的内容 |
| --- | --- | --- | --- |
| `kernel-rtc-calendar-fields.md` | `5e0f29fcbda5` | `7fceb988f456` | L215 局部闰年说明及其前后样例 |
| `facts-and-boundaries.yaml` | `fd7e9221dc2d` | `d079d27e33e1` | L1517–1532 两条闰年边，L1567–1593 年月日三条边，L1594–1602／1621–1629 年份分情况说明 |
| `kernel-rtc-calendar-fields-paths.dot` | `7cf9387634c3` | `9f7abb59d2d8` | L208–209、214–217、220 对应边 |
| `evidence.md` | `795418c125bc` | `b8619ed2b190` | 175 的 E08、E10、E11、E12、E13 |
| `deferred-findings.yaml` | `a66a6c581707` | `5ecce74e398f` | 作者当时提交的 R174-01 补正及 U174/U175 的证据边界，判闭记录见已采纳的 175 独审 |
| `MANIFEST.md` | `eb33f48db5d2` | `2b0dd692437e` | 175 的六件、版本、作者与自检 |

**R175-01。** 在 176 正文、事实件的更正图和 DOT 的对应边上，各自完整写出 `rtc_time64_to_tm` 局部值的两个分支。旧 `year.leap_yoc` 从 `rtc.yoc` 到 `rtc.is_leap_year_local`，守卫 `year_of_century != 0`，值为 `year_of_century % 4 == 0`。旧 `year.leap_century` 从 `rtc.century` 到同一局部值，守卫 `year_of_century == 0`，值为 `century % 4 == 0`。局部布尔值的精确条件式为 `year_of_century != 0 ? year_of_century % 4 == 0 : century % 4 == 0`。两条都是 `CONDITIONAL_VALUE`。事实件和 DOT 各自提供可提取的 ID、端点、守卫、值式、边种与定位；正文给完整条件式并解释它在三例中选哪一个操作数。源为 `time@a039d9803ade` 的 `mykernel/drivers/rtc/lib.c::rtc_time64_to_tm`（Blob `7403f071caae`，定义 L55–144，条件 L111–112，旧 E08）。此处的目标是函数局部变量。

| 旧例 | 世纪、世纪内年 | 取模的数、余数 | 局部布尔 | 正确 `tm_yday` | 把余数直接当布尔所得日序 |
| --- | --- | --- | --- | ---: | ---: |
| T04 | 19、99 | 99、3 | 假 | 365 | 366 |
| T07 | 20、0 | 20、0 | 真 | 61 | 60 |
| T10 | 21、0 | 21、1 | 假 | 60 | 61 |

**R175-02。** 176 事实件和 DOT 各自将旧 `normalize.year_guard` 的 `rtc.jan_feb → gregorian.year` 更正为 `VALUE_FLOW`。在样例域中每次都求 `year + is_Jan_or_Feb`，操作数是计算年及取 0/1 的布尔量，两条数值输入都到达同一次加法。用无条件作用域标出这个加数，其值来源为 `day_of_year >= 306`。旧 `normalize.year_jan_feb`、`normalize.year_mar_dec` 若保留作说明，明确标成样例分组，不计作源码控制边。与之相邻的 `normalize.month_guard` 和 `normalize.yday_guard` 是源码的 `GUARD_CONTROL`，分别选择 `is_Jan_or_Feb ? month - 12 : month` 和 `is_Jan_or_Feb ? day_of_year - 306 : day_of_year + 31 + 28 + is_leap_year`。三者各指向正确的目标。源同上，取 L122、125–127、129–130、133–136（旧 E10–E13）。

用 T04、T05 复核相邻门槛。四个样例的原秒数依次为 T04 946684799、T05 946684800、T07 951868800、T10 4107542400。T04 和 T05 的计算年均为 1999，三月起算日 `d` 分别为 305、306，布尔值为 0、1。对应公历年为 1999、2000，零起月号为 11、0，零起／一基年内日为 364／365、0／1。新正文短表可与上表共用 T04。冻结成品后从事实件和 DOT **各自独取**上述五条旧边的修正或核对值，再从每份各自复算两种守卫、三例闰年和两例年份／月／日序。证据件记录每份实际提取的字段和复算差量；正文独读可还原闰年判断。两项沿 `CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01/02` 提交定点补正。176 待证件分别写“待本批独审”，已闭 R174-01 及既有证据边界按采纳记录登记。

## 二、三个宽整数转换共用一套位宽和样例

147 号合同的 103 批研究 `mul_u64_u32_add_u64_shr`，149 号合同的 105 批研究 `mul_u64_u32_shr`。这两批分别处理加偏置和 32 位系数的读时钟换算。设计席在固定 lead 的批合同和审阅、固定 exec 的本工单结果中检索本批三个完整入口名，均无命中。175 的乘积高低半用于历法字段。176 研究两个 64 位因子的四个部分积和两级进位、带符号入口如何恢复符号、96 位乘积如何经两次商余组合成 64 位商。旧的 `mul_u32_u32` 仅作为本组三十二位相乘的共用叶子。[103 批相邻范围](147-user-timekeeping-readout-contract.md#L145) · [105 批相邻范围](149-user-sched-clock-boot-offset-contract.md#L86) · [79 号合包原则](79-work-package-sizing-and-pro-review.md)

本批只使用普通、无副作用的整数输入。按题设取 `u32` 为 32 位、`u64` 和 `s64` 为 64 位，`s64` 对应 signed long long，`__GNUC__` 一侧具有相应固定宽度别名；`lo32(x)` 与 `hi32(x)` 分别是低、高 32 位。以具名 `low/high` 成员能对应数值低高字、选中这里的通用定义、GNU 类型选择和语句表达式按所写方式解释为前提。列出两种成员声明顺序与其适用条件。A 的两条定义分别按自己的文本前提建模。位移取 `0..127`；B 额外限定绝对值和移位后的幅值可在正 `s64` 域表示（含 0）；C 用正 `u32` 除数且最终数学商可由 `u64` 表示。`MASK64` 表示低 64 位掩码。联合体和函数实参均为本地数值；所有示例只认这套有限模型。

### A　两个无符号 64 位数相乘后右移

从同一数学积 `P = a × b` 出发，独立给出 `((P >> s) & MASK64)` 和软件分字路径。标出 `CONFIG_ARCH_SUPPORTS_INT128` 与 `__SIZEOF_INT128__` 同时已定义这一文本条件、两个 `#ifndef mul_u64_u64_shr` 入口及对应 `#else`。第一定义在乘法前将 `a` 扩为 unsigned __int128，右移后转换到 `u64`。第二定义将两因子各拆成两个 `u32`。按固定行序算 `rl=al×bl`、`rm=al×bh`、`rn=ah×bl`、`rh=ah×bh` 四个部分积。两次链式赋值中先得完整的 `u64 c` 再写窄成员，分别记录该步的低字和送入下一步的 `c >> 32`。最后得到上下 64 位 `H:L`。软件返回按顺序分别为 `s == 0 → L`，`0 < s < 64 → (L >> s) | ((H << (64-s)) & MASK64)`，`64 <= s <= 127 → H >> (s & 63)`。配置分支、运行时位移选择、数值移位是三种不同关系。

四例固定 `a=0x0000ffffffffffff`、`b=0x00010001fffffffd`。只展开一份通用乘积迹。原 `rl/rm/rn/rh` 的十六进制应为 `fffffffc00000003 / 00010000fffeffff / 0000fffefffd0003 / 00000000ffffffff`。两个 `c` 为 `00000002fffbfffe / 000000010001ffff`，进位分别为 2、1，重组 `H:L = 000000010001ffff:fffbfffe00000003`。每个输出均以 16 位十六进制记录。

| 例 | 右移位数 | 取值路径 | 预期 `u64` |
| --- | ---: | --- | --- |
| A01 | 0 | 低半 | `fffbfffe00000003` |
| A02 | 4 | 两半拼接 | `ffffbfffe0000000` |
| A03 | 64 | 高半右移 0 | `000000010001ffff` |
| A04 | 68 | 高半右移 4 | `0000000010001fff` |

### B　先缩放幅值，再决定返回值的符号编码

`mul_s64_u64_shr(s64 a, u64 b, unsigned int shift)` 返回 `u64`。追 `abs(a)` 选中 long long 对应候选、类型判别、带符号临时值和取幅值步骤。幅值、原 `b`、原 `shift` 实际传入 A，A 返回的移位后幅值赋给 `ret`。当 `a < 0` 时，按照 `-((s64) ret)` 先转换再取负，赋回 `u64`；各例区分数学带符号结果和返回的无符号编码。

| 例 | `a, b, s` | 幅值乘积、移后值 | `a < 0` | 数学结果 | 返回 `u64` 十六进制 |
| --- | --- | --- | --- | ---: | --- |
| B01 | 5, 3, 1 | 15、7 | 假 | 7 | `0000000000000007` |
| B02 | −5, 3, 1 | 15、7 | 真 | −7 | `fffffffffffffff9` |
| B03 | −3, 2, 3 | 6、0 | 真 | 0 | `0000000000000000` |

用 B02 对照负数直接向下取整得到的 −8，说明本函数的运算次序。B03 在负号分支仍可得到零。这两项均能从中间值直接检查。

### C　乘以 32 位正数再除以 32 位正数

`mul_u64_u32_div` 先算 `rl = lo32(a) × m`，再算 `rh = hi32(a) × m + hi32(rl)`。在 `do_div` 的第一次宏展开，`rh.ll` 被写为商 `QH`，宏表达式的余数 `R1` 写到 `rl.l.high`。第二次的被除数 `N2 = R1 × 2^32 + lo32(rl原值)`；`rl.ll` 被写为商 `QL`，宏仍产生余数 `R2`，本次调用丢弃这个表达式的值。最后 `rl.l.high = rh.l.low`，故返回 `QH × 2^32 + QL`（本题域内两者可放入各自 32 位字）。用最终余数核独立算式 `a×m = divisor×Q + R2`、`0 <= R2 < divisor`。区分宏求值、写回局部左值和函数返回三条去向。

| 例 | `a` 十六进制 | `m,d` | 第一次被除数、商／余 | 第二次被除数、商／余 | 预期返回 `u64` |
| --- | --- | --- | --- | --- | --- |
| C01 | `0000000000000011` | 5, 4 | 0、0／0 | 85、21／1 | `0000000000000015` |
| C02 | `00000001fffffffb` | 5, 4 | 9、2／1 | 8589934567、2147483641／3 | `000000027ffffff9` |
| C03 | `00000001fffffffb` | 5, 7 | 9、1／2 | 12884901863、1840700266／1 | `000000016db6db6a` |
| C04 | `8000000000000005` | 3, 4 | 6442450944、1610612736／0 | 15、3／3 | `6000000000000003` |

C02 与 C03 只改除数，追踪第一次余数如何改写第二次被除数。C04 的数学乘积超过 64 位，所得商仍可表示。用同一组值与 A(`a`,3,2) 作数值对照，两条表达式均得 `6000000000000003`；若先取乘积低 64 位再除则得 `2000000000000003`。图中以独立的 `MODEL_COMPARE` 边表示这次对照；源码的实际调用或宏展开按各自入口标出。

## 三、固定出处与证据窗

下列均取 `time@a039d9803ade`，短对象取自固定 Git 字节。M 是 `mykernel/include/linux/kernel/math64.h`（Blob `597ff38492e5`），A头是 `mykernel/include/linux/kernel/math.h`（`a83a89133d87`），D 是 `mykernel/include/linux/kernel/asm-generic/div64.h`（`0bfc03b66e5f`）。M L5–7 直接包含两辅助头与 types.h。阅读每个完整定义，在正式标签后的代码块逐字保留表中物理行、TAB、空行、反斜线和末尾 LF。每窗顺序按原字节求 SHA-256 短12。每条正式标签用协议 P2 的 `VERIFIED 完整路径::定义名` 方括号格式。每个断言只覆盖相应窗口所能支持的内容，联合体布局和所有数学结果另立题设／推导。

| 176 ID | 文件与定义 | 完整定义行 | 正式窗 | 所支持的源操作 | 引文 SHA-256 短12 |
| --- | --- | --- | --- | --- | --- |
| E01 | M `mul_u32_u32` | 132–134 | 133 | 先将 a 扩为 u64，再乘 b | `7001aa8c2cb7` |
| E02 | M `mul_u64_u64_shr` | 165–168 | 167 | 128 位乘积右移后转 u64 | `a522ea919d32` |
| E03 | M `mul_u64_u64_shr` | 189–229 | 206–209 | 四个 32 位部分积的实参配对 | `ec3354935d3c` |
| E04 | M `mul_u64_u64_shr` | 189–229 | 216–218 | 两次 c 和写入的三个 32 位成员 | `1b666ef1b2f7` |
| E05 | M `mul_u64_u64_shr` | 189–229 | 224–228 | 有序三路及跨半部拼接 | `c1b718d55bc9` |
| E06 | A头 `abs` | 119–134 | 119–120 | abs 的外层与首个候选 | `577cdae68769` |
| E07 | A头 `__abs_choose_expr` | 136–140 | 136–139 | 类型匹配、带符号临时值和取幅值 | `4b4f082bff6e` |
| E08 | M `mul_s64_u64_shr` | 234–247 | 241 | 幅值、b、shift 传递并取得结果 | `da0df98484ef` |
| E09 | M `mul_s64_u64_shr` | 234–247 | 243–246 | 仅负 a 时还原符号，返回 ret | `1c3872444e4e` |
| E10 | M `mul_u64_u32_div` | 251–276 | 264–266 | 低积与高积加进位 | `0a94245eb597` |
| E11 | D `do_div` | 44–50 | 47–49 | 宏的取余、写商、产生余数 | `e6799c3363d9` |
| E12 | M `mul_u64_u32_div` | 251–276 | 269 | 第一次展开把余数送入 rl 高字 | `bbc963e4fa6d` |
| E13 | M `mul_u64_u32_div` | 251–276 | 272–275 | 第二次展开与最终商高字重组 | `40ff6405a2b9` |

13 个输入窗合计 1,327 B、36 LF、169 TAB；按表顺序拼接摘要 `de345e5e5a97`。这些是设计席的输入指纹。作者从冻结成品重新统计标签，再从固定源码逐窗重取字节。`#if/#ifndef`、定义外定位、类型别名、成员次序、公约、分支金丝雀及 175 继承窗仅作普通定位，不计作 176 正式标签。普通定位保留符号／字段、完整路径、短对象及物理行，至少涵盖下列输入。

| 对象或文件 | 普通定位及用途 |
| --- | --- |
| M | L5–7、128–136、156–170、188–204、230–236、248–264、277。配置条件与覆盖门、实参和返回声明、两种联合体顺序与成员名 |
| A头及 D | A头 L119–140 的类型候选，D L26–27、44–50 的别名依赖与单次展开；两处调用用不同局部左值 |
| `mykernel/include/linux/kernel/types.h`，`ef531baa8317` | L46 的 `bool`、L122、124–125 的定宽别名及其条件 |
| `mykernel/include/linux/kernel/asm-generic/int-ll64.h`，`101d49bbd30f` | L11、18–21，追 `s32/u32/s64/u64` |
| `mykernel/include/uapi/asm-generic/int-ll64.h`，`14802a5ae5f4` | L26–35，追到底层 int／long long |
| `mykernel/drivers/rtc/lib.c`，`7403f071caae` | L55–144 中本合同第一节限定的旧锚；仅用于 175 勘误 |

## 四、六件、图及独立复核

唯一新目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/`。交付上限为以下六件、三个新专题和两个旧项的定点补正。新算例共 11 行，C04 对照复用该行。每专题分别展开一种足够复算的中间表示，复用共享迹，不按文件重复长表。

| 文件 | 冻结后读者应能取得的内容 |
| --- | --- |
| `MANIFEST.md` | 六文件名称、范围、读法、逐件元数据与自检、作者真实派单与模型、本人接收／规范读账、真实读取通道、首次 G00、启动原句与分支金丝雀 |
| `kernel-wide-product-scaling.md` | 两项纠正的原处及样例，A 的两级进位、B 的负数取整、C 的双商余及读者可复算的关键数值 |
| `facts-and-boundaries.yaml` | 11 行带位宽和单位的主数表、共享迹、结果与模型假设；两项旧边的可独取修正及本批节点、边、出处 |
| `kernel-wide-product-scaling-paths.dot` | 开头合法 YAML 注释；可独取的两项勘误和本批图。以稳定 ID、端点、边种、表达式、守卫和源定位与事实件对应 |
| `deferred-findings.yaml` | 分别登记 R175-01、R175-02 的提交范围、旧证据、新定位、独审状态。继承 U174-01/02、U175-01/02 的原范围和重启条件；登记本批实际未证项 |
| `evidence.md` | 表内 13 个正式窗、普通定位及源出处，逐项算术复核、两份更正图各自独取的实际结果和冻结后 P1/P6 记录 |

新图至少能追到 A 的两种定义、四个部分积、两次进位与三种右移，B 的类型选择／宏表达式、实际调用到 A、条件取负与无符号返回，C 的部分积、两次宏展开、两次写回、表达式余数的不同去向及终商拼接。将实际函数调用、宏展开、条件选值、无条件算术输入、局部写回、返回值和仅用于验算的联系区分开。每条边在事实件和 DOT 可独立定位。在源正文中查边所声称的类型／守卫，再对照两份冻结的序列化内容，列出缺边、额外边、字段差量的实际计数。无需重画 175 全图。

六件各自按公约 §2 给 `task_id`、`track_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`，另记 `followup_id`、阶段 2、固定短对象、实际作者实例／可见型号档位、发表人及后台 `UNATTESTED`。Markdown 用首部 YAML；两个 YAML 直接用根映射；DOT 在合法的文首注释中放可解析字段。每件顶层来源只列本件实用的完整路径，逐项回指到分支／短提交及所用定位；有 175 更正、样例或历史边的件同时列原载体、适用的独审和 RTC 源。`produced_by` 取实际可见模型原名，canonical 与 UUID 另列。区分固定源码事实、175 已采纳内容、算术推导及待证。冻结后逐件反向查来源头，将同名的不同批／不同分支消歧。

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P9 第 1–5、13 项按六件各自扫 40 位十六进制为零，解每个来源／勘误旧路径和行界，按 `完整路径::真实定义` 查逐字 1–5 行原窗及其断言，按 MANIFEST 的 `self_check` 回数。按表顺序，六件正式标签数应为 0、0、0、0、0、13；全部重新相合才记 P6 `13/13/0`。历史 P6 与本批分账。P9 第 6–8 项查出处、真实 `read_channel`、`startup_selfcheck_quote` 和 `branch_canary_quotes`。从直接 `master@e8e60cd19540` 的 `agent-workspace/conventions.md` §1 第 2 条 L6 逐字取整句。将 time 的 `mykernel/scripts/options_flags.cmake` L41、`mykernel/debug/panic.c` L79 与直接 master 的 L40、L79 对读，保持 TAB／LF；两边各自的整行在本侧命中、对侧零命中。将这两个实际消费的文件列入对应件自己的源头。第 9–12 项按分析文档形式逐项登记适用性。完整本地 P9、项目程序／项目脚本、预处理编译链接、Graphviz、QEMU、实机和真实 I/O 均为 `NOT_RUN`。技术范围仅为固定源码普通数据；工具链、实际 ABI、构建选路、机器指令、设备、时区、负秒、极值和题外输入均留待其他证据。

## 五、真实接收、发表与交回

设计席已亲自读 `lead@1f892c961e2c` 的工作令 L1–610（含 §31）、其余十五份规范、245 合同全篇及 175 冻结材料。规范索引中的工作令止于旧 L574。MA 当前共用 `1.1-r10.359` 的发布 `016ab9422da4`、包 `590e4eb16508`、入口／模型登记 `b234c6c91a2e` 均按固定本读。共用全文 L1–572，103,946 B，摘要 `c875594cc212`，15 个原成员 01–14、16 逐段和合本字节相合。Mne `273f02080353` 只用于本席局部接收和命名，读 README L1–44、接收命令 L1–86、批准规范 L186–205、登记 §7 L445–595。本人实读的逐项范围、短对象及指纹见设计收据。后继作者和独审各自在真实派单后记录本人首次接收与规范实读。[工作令 §31](00-work-order.md#L600)

1. **先发令，后派单。** X14 在原 lead 串行发表 175 主审、检查点与本 246 号合同，在 PR17 记录 175 独审、有界及正式裁定、R174-01 已闭、R175-01/02 退回和 176 发令。后置 G04 通过后才实际创建并绑定 176 作者。预计作者为 `MYOS2-LEAD-002-CODEX-EXEC-36`，客户端 `gpt-6.2-sol / max`。发令时本批作者回执和独审均为零。正式执行父固定为 `3221fd6694e9`。发表 175 执行成果时的 lead `1f892c961e2c` 与 176 发令取得的新 lead 分别记账。
2. **作者首次 G00。** 新作者本人接收 246、同提交的 175 主审及检查点和适用规范，先固定首次 G00 原页。核 time、直接 master、最新 exec 和 176 实际发令的 lead 四个头，核原 PR16 Open/Ready、PR17 Open/Draft 的正文和顶层评论、reviews、行评各类别逐页至空页。核单写者、原讨论与旧执行树、空结果目录、预期作者标记零命中。临发表再取写前快照。已经采纳的 175 裁定及本合同的预期值供重建和核对。
3. **六件一次发表。** 作者冻结六件，向 X14 交真实 UUID、每件短 Blob、总字节、P1/P6、自检原件、简短摘要。X14 在原执行分支 `claude/dazzling-cori-q0dnyt` 从固定父单父快进，一次只加六件；原 PR17 的本批正式回执唯一且归真实 EXEC-36。`authored_by` 和 `published_by` 分列。按 63 号先读远端实际效果，再在原预期头和合法可重试条件下作有限恢复；保留实际操作、尝试、错误或 `not_needed`、写前头、间隔及回读。旧 2,380 个执行非树对象逐项对照，PR16、PR17 全部旧讨论与原正文核冻。[63 号写后回读](63-github-write-retry-and-readback.md)
4. **作者终点及独审。** 同一作者从固定提交、活动分支、API Blob 和两 PR 完整原页完成真实 G04，确认唯一作者评论，回执注明 `READY_FOR_MAINLINE_REVIEW`、`mainline_acceptance=PENDING`、`STOP_WRITING`。X14 后派与设计、作者分离的 `gpt-6.2-astra / max` 独审，由其从固定源重算 11 例、按两种载体分别核 175 的两项勘误、核来源和 P1/P6，给出正式裁定与每个 ID 的去留。主线核验并按实采纳，依 28 号办理同轮后继。按 18 号归档普通发现，依 198 号以一份短入口交回。[28 号同轮衔接](28-review-and-next-batch-same-turn.md) · [198 号交回](198-repository-first-compact-relay.md)

设计责任人 **MYOS2-LEAD-002-CODEX-DESIGN-176**，实际绑定 `01a235d6-f167-75e0-80a5-131c01e61762`，客户端 `gpt-6.2-astra / max`，后台实际模型及推理档 `UNATTESTED`。主线 MYOS2-A-X14 为唯一发表人。
