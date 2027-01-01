---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-RTC-CALENDAR-FIELDS-175
record_type: kernel_rtc_calendar_fields_analysis_contract
evidence_class: 174 主线采纳、固定源码和独立历法核算支撑的后继设计
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-175 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
designer: MYOS2-LEAD-002-CODEX-DESIGN-175
designer_task_id: 01a235ab-aa5f-71a3-afdc-b3f88d9f1178
designer_agent_path: /root/designer_174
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
exec_parent_short12: b1399c949365
reviewed_lead_short12: cdd563294349
direct_master_short12: e8e60cd19540
adopted_review_sha256_short12: f953f0327499
adopted_technical_verdict: PASS_BOUNDED_SOURCE_MODEL
adopted_formal_verdict: RETURN_DOCUMENTATION
read_channel: 本地隔离副本中固定 Git 对象、174 主线采纳与已保存的原始 API 回读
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
  - agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/180-user-shell-datetime-format-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/00-handoff.md
  - agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/01-local-github-sync.md
  - agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/03-MYOS2-A-X14-startup.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/facts-and-boundaries.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/MANIFEST.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-rtc-wall-clock-104/rtc-wall-clock.md
  - mykernel/drivers/rtc/lib.c
  - mykernel/include/linux/kernel/math64.h
  - mykernel/include/linux/kernel/kernel.h
  - mykernel/include/linux/kernel/rtc.h
  - mykernel/include/uapi/linux/rtc.h
  - mykernel/include/linux/kernel/time_type_declaration.h
  - mykernel/time/time_type_declaration.h
  - mykernel/include/linux/kernel/asm-generic/int-ll64.h
  - mykernel/include/uapi/asm-generic/int-ll64.h
  - mykernel/include/linux/kernel/types.h
  - mykernel/include/linux/kernel/bcd.h
  - mykernel/lib/bcd.c
  - mykernel/scripts/options_flags.cmake
  - mykernel/debug/panic.c
guidance_inputs_read:
  - Meta-Agent@016ab9422da4/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
  - Meta-Agent@590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
  - Meta-Agent@590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
  - Meta-Agent@b234c6c91a2e/current/behavior-guidance-entry.md
  - Meta-Agent@b234c6c91a2e/agent-guidance/model-registry.md
  - review-kit@590e4eb16508/README.md
  - review-kit@590e4eb16508/archive/agent-guidance/norm-candidates/README.md
  - review-kit@590e4eb16508/FULL-RULES.md
  - Mnemosyne@273f02080353/README.md
  - Mnemosyne@273f02080353/commands/receive-mnemosyne-handoff.md
  - Mnemosyne@273f02080353/current/human-approved-spec.md
  - Mnemosyne@273f02080353/notes/registries/project-research-display-name-registry-v0.1.md
local_inputs_read:
  - snapshots/guidance/reading-ranges.json
  - snapshots/guidance/verification.json
  - snapshots/guidance/review-kit/FULL-RULES.md
  - snapshots/guidance/review-kit/README.md
  - snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md
  - snapshots/window-174-178/round-174/state.json
  - snapshots/window-174-178/round-174/review-adoption.json
  - snapshots/window-174-178/round-174/reviewer-notes/original.md
  - snapshots/window-174-178/round-174/dispatches/design.json
  - snapshots/window-174-178/round-174/package.json
  - snapshots/window-174-178/round-174/author-stop.json
  - snapshots/window-174-178/round-174/after-exec/verified.json
  - snapshots/window-174-178/round-174/after-exec/objects/verified.json
  - snapshots/window-174-178/round-174/after-exec/objects/fixed-4.json
  - snapshots/window-174-178/round-174/after-exec/objects/active-4.json
  - snapshots/window-174-178/round-174/after-exec/objects/blob-4.json
  - snapshots/window-174-178/round-174/after-exec/marker-ledger.json
  - snapshots/window-174-178/round-174/after-exec/comment-7337978491.json
  - snapshots/window-174-178/round-174/after-exec/pr-17/issue-comments-001.json
  - snapshots/window-174-178/round-174/after-exec/pr-17/issue-comments-002.json
  - snapshots/window-174-178/round-174/after-exec/pr-17/issue-comments-003.json
  - snapshots/window-174-178/round-174/after-exec/pr-17/issue-comments-004.json
  - snapshots/window-174-178/round-174/after-exec/pr-17/issue-comments-005.json
  - snapshots/window-174-178/ops/README.md
  - snapshots/window-174-178/ops/packets.py
  - snapshots/window-174-178/ops/common.py
  - snapshots/window-174-178/ops/round_checks.py
  - snapshots/window-174-178/ops/round_publish.py
  - snapshots/window-174-178/ops/window.py
status: final
execution_status: PENDING_RELEASE_READBACK_AND_ACTUAL_DISPATCH
D00: [R174-01]
inherited_closed_items: [R173-01]
full_local_P9: NOT_RUN
runtime: NOT_RUN
open_questions:
  - 174 的逐件补录及 175 独审对 R174-01 的裁定
  - 时间余数接口的工具链诊断与硬件行为证据在本批之外
---

# 245 号合同 · 第 175 批 · 把秒数换成公历日期和时分秒

给定从 1970 年首日起算的正整数秒，读者应能从固定源码重建星期、年月日、时分秒和年内日，并能解释同一个 2000 年 2 月 29 日为何同时有年内序号 59 和 60。作者先在新件里补齐 174 待证清单的来源，再用十个普通时间值完成本次分析。

174 的唯一执行提交为 `b1399c949365`，其父为 `1cd9d0d67812`。原作者 EXEC-34 已完成发表后回读并停写。X14 已采纳 REVIEW-174 的有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`、正式裁定 `RETURN_DOCUMENTATION`，旧项 `R173-01` 已关闭，仅 `R174-01` 开放。独审原件 SHA-256 短12 为 `f953f0327499`。174 作者与独审复核的 P6 均为 `7/7/0`。本合同是 DESIGN-175 的原件，作者接收以 175 正式发令回读及其后真实派单为准。[174 独审与采纳](reviews/CORE-KERNEL-PACKED-BCD-174-review.md) · [174 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7337978491)

## 一、先补 174 待证清单的来源

补录只针对 `CORE-KERNEL-PACKED-BCD-174::R174-01`。原件是 `exec@b1399c949365` 的 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml`，Git Blob `c81b9a45724b`，SHA-256 短12 `398b6196d06c`，3,411 字节、84 LF。设计席将固定提交的 Git Blob 与留存的固定提交 Contents、活动执行分支 Contents、Git Blob API 三份解码字节逐一比对。原件 L22–29 的来源头列出七路，L51–67 是 `U174-01`，其中 L54–61 实际用了四个定位。175 作者须本人从固定源重做这项回读。[174 原待证件](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L22)

在 **175 的 `deferred-findings.yaml` 本件**内交一个可独取的 `corrections_174` 条目。它须有原限定 ID、`supersedes` 完整旧路径、提交、Blob、原头行段、旧引用位置、继承范围以及实际核对结果。`effective_inputs_read_174` 按原顺序保留前七条再加入两条，各给完整路径及固定身份。这个九路表描述补正后的 **174 旧件范围**；175 待证件自己的顶层 `inputs_read` 另按本件实际消费如实列入九路及其余实用来源，包括原待证件、用作交叉回读的旧 facts／evidence／MANIFEST、175 合同及同次发表的 174 主审。将两份类型头实际列在本件顶部，单列在作者总清单不能替代逐件登记。

| 原头行／增补 | 固定分支与短提交 | 仓库完整路径 | Git Blob 短12 |
| --- | --- | --- | --- |
| 23 | lead `cdd563294349` | `agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md` | `9b289dcf8025` |
| 24 | lead `cdd563294349` | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md` | `a4396779acd4` |
| 25 | exec `1cd9d0d67812` | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml` | `67436182e088` |
| 26 | exec `1cd9d0d67812` | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot` | `eccc04d24dc0` |
| 27 | time `a039d9803ade` | `mykernel/include/linux/kernel/bcd.h` | `bd6628b4b74c` |
| 28 | time `a039d9803ade` | `mykernel/lib/bcd.c` | `34d7c90a9361` |
| 29 | lead `cdd563294349` | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md` | `f50c9a10ec95` |
| 补入 O05 | time `a039d9803ade` | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | `101d49bbd30f` |
| 补入 O06 | time `a039d9803ade` | `mykernel/include/uapi/asm-generic/int-ll64.h` | `14802a5ae5f4` |

同一条目把以下四行落实为 `locator_map_174`。每行独立携带批号、定位、证据种类、完整源码路径、符号、短提交、短 Blob、原物理行及支撑的断言。这样仅读 175 待证件便能得到四个源位置和九条有效路径。

| 174 定位 | 源物理行 | 身份和用途 |
| --- | --- | --- |
| E01 | `bcd.h` L8–9 | `bcd2bin` 宏定义 L7–10。用于解码入口中转成 `u8` 的探针和两个候选表达式 |
| E02 | `bcd.h` L13–14 | `bin2bcd` 宏定义 L12–15。用于编码入口的同类探针与候选表达式 |
| O05 | 内核 `int-ll64.h` L11–15 | 普通类型定位，L15 将 `u8` 定为 `__u8` |
| O06 | UAPI `int-ll64.h` L19–21 | 普通类型定位，L21 将 `__u8` 定为 `unsigned char` |

从旧事实件（`f5d096a1b3f5`）L2428、2448、2641、2658 起的四条和 L3055–3062 的实际引用，旧证据件（`f72e71770127`）对应 E／O 段、旧 MANIFEST（`9b070f41adbf`）L259–260 再回到四个源窗。要求按字节保留原引文的制表符、LF 及 O06 的首空行。新件只需记录核对值和位置。单独解析最后序列化的 175 待证件，按 `supersedes` 取得冻结旧件，核实七个原路径同序、差集恰是两类型头、四个旧定位可分别回源，并核实原条目其余字段沿用。将这个独取检验的对象、结果及原件只读身份写进 175 证据件。174 数值、图、原作者当时的待审记录和 `U174-01/02` 的证据界限按既有裁定继承。175 作者只交补录，`R174-01` 是否闭合由 175 独审裁定、X14 采纳。新 P6 将 174 的历史引文另账处理。

## 二、三个专题共用同一组正常时间值

104 批追踪设备字段 **到秒数** 的方向，148 号合同 L119 明确把反向接口放在该链以外，104 主审 L55–61 记录了正向消费结论。129 批给定 19 字节日期文本，分析的是打印与六位微秒。174 批研究两位 BCD 的数值编码。本批直接给正整数秒，共享一个源索引和一张十例表，交付新的反向日期算法、星期和日内余数、两种年内日口径。按 79 号使用一个工作包，只有历法分解需要展开中间值。[104 原合同](148-user-rtc-wall-clock-contract.md#L119) · [104 主审](reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md#L55) · [129 主审](reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md#L49) · [174 原合同](244-kernel-packed-bcd-contract.md)

给定每昼夜 86,400 秒、周日编号 0、1970-01-01 为周四，采用公历；日内时间均为零偏移的历法分解。输入稳定、无副作用。按本批给定模型，`int`／`unsigned int` 为 32 位，`u16/u32/u64` 为 16／32／64 位，`s32/s64` 为 32／64 位有符号整数。输入和中间的有意取低位操作分别判断，实际工具链待证。`rtc_time64_to_tm` 的返回类型是 `void`，九个目标字段通过输出参数赋值。本合同只考察赋给普通结果对象的字段值，表中整数不是来自设备读数。

| 行 | 输入秒 | 公历日期时刻 | 历元以来整日 | 星期 | 零起日序 / `tm_yday` |
| --- | ---: | --- | ---: | ---: | --- |
| T01 | 1 | 1970-01-01 00:00:01 | 0 | 4 | 0 / 1 |
| T02 | 259199 | 1970-01-03 23:59:59 | 2 | 6 | 2 / 3 |
| T03 | 259200 | 1970-01-04 00:00:00 | 3 | 0 | 3 / 4 |
| T04 | 946684799 | 1999-12-31 23:59:59 | 10956 | 5 | 364 / 365 |
| T05 | 946684800 | 2000-01-01 00:00:00 | 10957 | 6 | 0 / 1 |
| T06 | 951868799 | 2000-02-29 23:59:59 | 11016 | 2 | 59 / 60 |
| T07 | 951868800 | 2000-03-01 00:00:00 | 11017 | 3 | 60 / 61 |
| T08 | 962454896 | 2000-07-01 12:34:56 | 11139 | 6 | 182 / 183 |
| T09 | 4107542399 | 2100-02-28 23:59:59 | 47540 | 0 | 58 / 59 |
| T10 | 4107542400 | 2100-03-01 00:00:00 | 47541 | 1 | 59 / 60 |

**A．整日、星期与时分秒。** 从 `div_s64_rem` 的商和余数走到 `days` 与 `secs`，在十行中复核 `t = 86400 × days + secs`、`0 ≤ secs < 86400`、`tm_wday = (days + 4) % 7`；区分初始日内余数与扣除小时后的同名变量。T02→T03 同时跨日和跨周。T08 的初始余数为 45296，扣除 12 小时余下 2096，再取 34 分 56 秒。逐行给出日内重组和 `tm_isdst` 的赋值。在固定源中调用方声明 `unsigned int secs` 并传 `&secs`，被调定义的形参是 `s32 *remainder`。原样列出两端类型、指向的输出及返回类型。题设只将非负数学余数作为字段推导的输入。真实编译器对此调用的接受、诊断和生成代码另列未证。样本 T09、T10 的原始秒数须按 `time64_t` 保存，赋给 `int days` 的是整日商。

**B．以三月为年首的计算历如何还原公历。** 对十例都给 `tm_year`（公历年减 1900）、零起月份和一日起月内日；只在 T04–T07、T09–T10 六例展开中间值。顺着源码算 `udays`、世纪和世纪内日、世纪内年和三月起算日，再取月、日与一二月守卫。区分 `u32tmp` 三次赋值对应的三个数、`u64tmp` 乘积的高低 32 位以及求月内日用的低 16 位；说明整除向何处取整、哪个值为输入、每次截位的用途。T04→T05 对照阈值 305→306；T06→T07 对照 365→0；T09→T10 对照 364→0。T07 与 T10 的世纪内年都应为 0，对应世纪分别为 20 与 21，检查局部闰年标志的世纪分支。图中注明只有 `day_of_year >= 306` 才进入跨年重标，核转换前年、月、日与最后写入值。以独立公历月份长度及整日累计验预期，每项结论限这组样本。[固定公历换算](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L99)

**C．两种年内日怎样对应。** 源码把计算历日数调整到一月起算后，写 `tm_yday` 时再加一。另以同一例的公历月内日、零起月份和完整公历年作为 `rtc_year_days(day, month, year)` 的参数，读取 `rtc_ydays[is_leap_year(year)][month]` 并加 `day - 1`。核先选平／闰表行，再选月份列。逐行给表行、前缀天数及两个日序，证明样本上 `tm_yday = rtc_year_days(...) + 1`；索引只在 0–11。T05 跨自然年日序回到 0／1，T06 与 T09 所在年份的二月长度各为 29 与 28，T07 与 T10 的三月前缀各为 60 与 59。区分 `rtc_time64_to_tm` 内名为 `is_leap_year` 的局部变量与 `rtc_year_days` 调用的独立同名函数，尤其 T06 前者按计算年 1999 取值，后者按公历年 2000 取值。图中把真实调用、实参、字段赋值以及两种算法的外部数值核对画成可区别的关系。两种日序的比对由本包进行。[固定月前缀表与年内日函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L23)

## 三、固定源码及 P2 短引文

基线为 `time@a039d9803ade`。以下文件代号仅使合同表格简短；作者的事实件、图、待证和证据清单均须记录各自实际消费的完整路径。

| 代号 | 固定源码路径 | Git Blob 短12 | 本批需读段 |
| --- | --- | --- | --- |
| R | `mykernel/drivers/rtc/lib.c` | `7403f071caae` | L19–46 的两张表和辅助函数，L48–145 的反向转换 |
| D | `mykernel/include/linux/kernel/math64.h` | `597ff38492e5` | L47–59，签名及商余数定义 |
| K | `mykernel/include/linux/kernel/kernel.h` | `427f61c87a95` | L69–83，高低 32 位宏 |
| Y | `mykernel/include/linux/kernel/rtc.h` | `3a509442e3e7` | L16–26 的入口及 L223–225 的函数 |
| U | `mykernel/include/uapi/linux/rtc.h` | `193dee902701` | L25–35，九个 int 字段及 typedef |
| T | `mykernel/include/linux/kernel/time_type_declaration.h` | `d00774717c6c` | L1，声明头转引 |
| T1 | `mykernel/time/time_type_declaration.h` | `6e3f96d148ec` | L4–11，`time64_t` 的实际 typedef |
| I | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | `101d49bbd30f` | L11–21，内核别名 |
| I1 | `mykernel/include/uapi/asm-generic/int-ll64.h` | `14802a5ae5f4` | L14–35，定宽类型对照 |
| B | `mykernel/include/linux/kernel/types.h` | `ef531baa8317` | L46，`bool` 的实际 typedef |

表中的 16 个 **175 新窗**已由设计者从固定 Git Blob 按定义和原始字节逐个核对。末栏是所列行含原 LF 的 SHA-256 短12。作者限取这 16 窗，每窗自身为连续 1–5 物理行。完整定义单独读取，单行宏读全行及其替换表。作者需在最终证据件中以协议 P2 的实际 `路径::定义名` 标签直接跟连续代码块，每窗独立记录支持的断言。事实件可载同窗原字节，不再写正式标签。

| 175 窗 | 文件、定义 | 完整定义行 | 正式窗行 | 作用 | 引文短摘要 |
| --- | --- | --- | --- | --- | --- |
| E01 | D `div_s64_rem` | 55–59 | 57–58 | 余数的输出和商的返回 | `63c976b2892e` |
| E02 | R `rtc_time64_to_tm` | 55–144 | 66–69 | 每日商余数及星期 | `384d22c06aea` |
| E03 | R `rtc_time64_to_tm` | 55–144 | 138–141 | 小时及余下分秒 | `1874f1522aef` |
| E04 | R `rtc_time64_to_tm` | 55–144 | 99–103 | 偏移后的日号、世纪和世纪内日 | `ab9b9a35877e` |
| E05 | R `rtc_time64_to_tm` | 55–144 | 105–108 | 乘积的两半与世纪内年、年内日 | `c8cec7d8387e` |
| E06 | K `upper_32_bits` | 77 | 77 | 连续两次右移十六位 | `367f4b09945a` |
| E07 | K `lower_32_bits` | 83 | 83 | 低三十二位掩码 | `f3e08b8fbaef` |
| E08 | R `rtc_time64_to_tm` | 55–144 | 110–112 | 计算年及其闰年分支 | `b7e1d253ccb8` |
| E09 | R `rtc_time64_to_tm` | 55–144 | 114–116 | 月号与零起月内日 | `051ed78aa825` |
| E10 | R `rtc_time64_to_tm` | 55–144 | 122 | 一二月的分界 | `9ba624f9ed61` |
| E11 | R `rtc_time64_to_tm` | 55–144 | 125–127 | 三项自然历调整 | `f31434339d45` |
| E12 | R `rtc_time64_to_tm` | 55–144 | 129–130 | 年内日基准调整 | `777df7a8cbe7` |
| E13 | R `rtc_time64_to_tm` | 55–144 | 133–136 | 年月日和一基年内日字段 | `1fc4dc60a2b9` |
| E14 | R `rtc_time64_to_tm` | 55–144 | 143 | 夏令时标志赋 0 | `e5af493b041e` |
| E15 | R `rtc_year_days` | 42–45 | 44 | 平闰表和零起序号 | `152675f05076` |
| E16 | Y `is_leap_year` | 223–225 | 224 | 4、100、400 年规则 | `f40e00b591cc` |

原窗共 1,429 B、40 LF、101 TAB。这是设计侧对输入的计数。作者须对冻结成品自身重数，并逐窗回读确定字节、含尾 LF、定义归属及其和断言的关系。表初值 R L23–28、局部类型 R L55–63、余数接口 D L55–56、九字段 U L25–35、typedef、声明、公约原句、配置和跨分支指纹均作普通定位。174 的 E01／E02 与本批同名窗以不同批号限定。每条事实保留 `来源域＋批号＋定位 ID`，既可从当前证据取数，又能定位继承关系。

## 四、交付与验收

唯一新结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/`。原执行分支 `claude/dazzling-cori-q0dnyt`，原 Draft PR17。六件如下。

| 文件 | 接收时应能得到的内容 |
| --- | --- |
| `MANIFEST.md` | 六个文件的确切名称、作用、完成范围与消费顺序；实例与作者／发表人、本人规范实读账、真实读取通道、公约启动原句、分支指纹、G00 原页入口和逐件自检 |
| `kernel-rtc-calendar-fields.md` | R174-01 补录入口、十例结果、六例计算历差量、两种年内日的解释以及运行边界 |
| `facts-and-boundaries.yaml` | 可解析的样例主表、六例中间值、各自类型和守卫、九字段、表行与对照关系、图节点／边、正式窗与普通定位索引 |
| `kernel-rtc-calendar-fields-paths.dot` | 与事实件同一份节点及边 ID、种类、端点、守卫和定位。覆盖商与余数的去向、月份重标、两种日序的独立来源；比较用的虚线或有类型的核对边应能单独筛出 |
| `deferred-findings.yaml` | 首项为上述可独取的 174 勘误；原项状态与新证据缺口分别登记真实来源、值域、消费界限及重新开启条件 |
| `evidence.md` | 十六个正式窗及其完整定义和物理字节出处、普通定位、原 174 的源表及四定位回读、独取试验和冻结后逐件比对 |

六件各自满足工作令 §8 与公约 §2 的十一键：`task_id`、`track_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`。Markdown 用首部 YAML，两个 YAML 直接使用根映射，DOT 的可解析 YAML 放在开头合法注释。逐件写 `followup_id`、阶段 2、固定短提交、真实作者与登记档位、未经认证的后台值。每件将自身正文、边、表、缺口的直接来源和被实际使用的定位追到对应完整路径；同名文件注明分支及短对象。结论区分固定源码事实、独立历法运算、题设与未证。逐件解析序列化成品做反向核对，收件人应能仅凭固定来源重算，不需要私聊背景。

按协议 v2 全部 P1–P13 验收。P9 第 1–5、13 项核六件各自的长哈希零命中、路径和行界、真实定义内原文和正式标签数字；16 个强制窗全部吻合时，六件标签数按上表顺序为 0、0、0、0、0、16，P6 才可登记 `16/16/0`。P9 第 6–8 项核出处、实际通道、直接 master 公约 §1 第 2 条整句和两棵树的分支指纹。`mykernel/scripts/options_flags.cmake` 的 time L41／master L40 与 `mykernel/debug/panic.c` 的两侧 L79 分别按原始整行核对，本侧命中及对侧本行零命中均有记录。上述两文件逐件列入实际消费它们的来源头。第 9–12 项依本次分析文件形态据实登记适用性。仅做固定文本、独立公历／有限整数与结构自检，项目程序和脚本、预处理、编译、链接、Graphviz、QEMU、实机和真实 I/O 均不在本批执行范围。完整本地 P9、实际工具链、运行和硬件状态为 `NOT_RUN` 或待证；设备时钟、时区、负秒、全域年代映射和外部状态变更留在本包边界之外。

## 五、真实接收、发表与停写

设计依据为工作令补充至第 31 条，及 `18/24/28/63/79/110/124/193/194/198/210/223` 配合工作区总纲、公约和协议 v2 的现行十六份。本人在 `lead@cdd563294349` 读工作令 L1–610，244 合同 L1–70，并从 174 独审原件、采纳收据、已回读执行对象设计本包。`reading-ranges.json` 的工作令项止于旧 L574，本人另读至新 EOF。MA 共用 `1.1-r10.359` 的正式发布 `016ab9422da4`、归档 `590e4eb16508`、共用合本 L1–572（103,946 B，SHA-256 短12 `c875594cc212`），成员 01–14 和 16 均已逐段核同。Mne `273f02080353` 只用于任务局部接收与命名（接收命令 L1–86、批准规范 L186–205、登记 §7 L445–595）。设计席的逐项来源、阅读范围及指纹在本人交接收据。175 作者和独审均须亲自接收和读取，实例之间的读账分开。[工作令第 31 条](00-work-order.md#L600) · [79 号](79-work-package-sizing-and-pro-review.md) · [198 号](198-repository-first-compact-relay.md)

1. **派单与 G00。** 原 174 作者已经停写。按第 31 条为 175 预留 `MYOS2-LEAD-002-CODEX-EXEC-35`（次一档，Sol／max）。X14 在 175 合同及 174 裁定真正发表、回读后另外登记真实 UUID。新作者先读本合同、同提交 174 主审和检查点、上述规范；将首次 G00 原页单独封存。直接核 `time@a039d9803ade`、`master@e8e60cd19540`、`exec@b1399c949365` 及 **175 实际发布提交**的 lead。`cdd563294349` 是 174 执行回读时的 lead。核原 PR16 Open/Ready 与 PR17 Open/Draft、正文和所有顶层评论／review／行评，逐类分页到空页；核单写者、新目录空、175 所有作者标记尚无正式回执。写前另取快照。
2. **交件与回读。** 作者从固定对象核六件字节、对应 Git Blob、P1/P6 及逐件来源后交 X14，作者和单一发表人分别署名。原执行线从 `b1399c949365` 单父快进，一次仅新增上述六件；PR17 只产生真实 EXEC-35 的本批正式作者回执。GitHub 暂态异常先核远端是否已写成，再按 63 号间隔重试，通常首次加三次；保持 expected-head 和 force=false，未知并行写入交有权者核对。MANIFEST 或正式记录据实填操作、尝试、错误、旧头、已见效果、间隔与回读；无故障写 `not_needed`。[63 号](63-github-write-retry-and-readback.md)
3. **作者终点。** 同一作者从固定提交、活动执行分支、Git Blob API、旧树和两 PR 的完整原页复核实际发表。取得 G04 后署 `READY_FOR_MAINLINE_REVIEW`、`mainline_acceptance=PENDING` 与 `STOP_WRITING`；按 198 号用一个短入口交回。X14 再派一名未参与 175 设计或撰写的独审（最尖端，Astra／max）从固定材料自行重建，判定 R174-01 及三专题，X14 核验、采纳并同轮处理后继。普通发现按 18 号入库。175 作者、175 独审的运行及后继裁定均须由各自的真实收据确认。

设计责任人 **MYOS2-LEAD-002-CODEX-DESIGN-175**，登记实例 `01a235ab-aa5f-71a3-afdc-b3f88d9f1178`，客户端选择 `gpt-6.2-astra / max`。X14 为原 lead／exec 的唯一发表人。后台真实模型和推理档 `UNATTESTED`。
