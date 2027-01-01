---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-INTEGER-ROUNDING-177
record_type: kernel_integer_rounding_analysis_contract
evidence_class: 固定 Git Blob、冻结作者六件、主线已采纳的独审原件、定点文本与整数等式
produced_by: gpt-6.2-astra
designer_task_id: 01a23600-3cae-7c41-b817-1ead83739567
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: MyOS2 time@a039d9803ade，直接 master@e8e60cd19540，设计基线 lead@a2dbc69c5058，执行父 bebc77514916
source_pin_short12: a039d9803ade
master_short12: e8e60cd19540
lead_design_base_short12: a2dbc69c5058
exec_parent_short12: bebc77514916
phase: 2
adopted_review_sha256_short12: 454de2fd7e12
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
- Meta-Agent@016ab9422da4:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
- Meta-Agent@b234c6c91a2e:current/behavior-guidance-entry.md
- Meta-Agent@b234c6c91a2e:agent-guidance/model-registry.md
- Mnemosyne@273f02080353:README.md
- Mnemosyne@273f02080353:commands/receive-mnemosyne-handoff.md
- Mnemosyne@273f02080353:current/human-approved-spec.md
- Mnemosyne@273f02080353:notes/registries/project-research-display-name-registry-v0.1.md
- snapshots/guidance/review-kit/README.md
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md
- snapshots/guidance/review-kit/FULL-RULES.md
- snapshots/guidance/reading-ranges.json
- snapshots/guidance/verification.json
- snapshots/window-174-178/round-176/state.json
- snapshots/window-174-178/round-176/review-adoption.json
- snapshots/window-174-178/round-176/reviewer-notes/original.md
- snapshots/window-174-178/round-176/after-exec/verified.json
- snapshots/window-174-178/round-176/after-exec/objects/verified.json
- snapshots/window-174-178/round-176/author-stop.json
- snapshots/window-174-178/round-176/dispatches/design.json
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-calendar175-reviewed-wide-product176.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-direct-map-range-82/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/facts-and-boundaries.yaml
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/asm-generic/div64.h
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/drivers/rtc/lib.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
status: final
execution_status: PENDING_RELEASE_READBACK_AND_ACTUAL_DISPATCH
open_questions:
- R176-01 和 R176-02 的定点补正须由 177 独审逐项裁定。
- 继承 U174／U175／U176 原范围和重启条件，177 的工具链、真实运行与题外输入继续待证。
inherited_closed_items:
- R173-01
- R174-01
- R175-01
- R175-02
D00:
- R176-01
- R176-02
full_local_P9: NOT_RUN
actual_execution: NOT_RUN
designer: MYOS2-LEAD-002-CODEX-DESIGN-177
designer_agent_path: /root/designer_176
publisher_designated: MYOS2-A-X14
parent_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
adopted_technical_verdict: PASS_BOUNDED_SOURCE_MODEL
adopted_formal_verdict: RETURN_DOCUMENTATION
read_channel: 本人本地固定 Git 对象、归档原始 API 解码字节、规范与独审原件，逐行读取并做文本和整数核对
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
input_identities:
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md · ddc6117ded77 · L1–610
- lead@a2dbc69c5058:agent-workspace/README.md · 1deef3891013 · L1–52
- lead@a2dbc69c5058:agent-workspace/conventions.md · ca21465d1319 · L1–63
- lead@a2dbc69c5058:agent-workspace/tasks/00-gpt-task-protocol-v2.md · ebb0e304cf48 · L1–117
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md · 4d22d565ab9e · L1–108
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md · a0156f00594d · L1–41
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md · 9a8b0d039cef · L1–45
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md · 2dd70d822b3b · L1–79
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md · 3b92828411e5 · L1–68
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md · ae8f04daa248 · L1–58
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md · c84b0e04c524 · L1–65
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md · a66d24912f6f · L1–68
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md · 9ad1f8667620 · L1–140
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md · 5f2b12f75534 · L1–59
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md · 56dddd4d796d · L1–67
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md · 968a986742bb · L1–122
- Meta-Agent@016ab9422da4:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md · L1–17
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md · L1–35
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md · L1–33
- Meta-Agent@b234c6c91a2e:current/behavior-guidance-entry.md · L1–49
- Meta-Agent@b234c6c91a2e:agent-guidance/model-registry.md · L1–94
- Mnemosyne@273f02080353:README.md · L1–44
- Mnemosyne@273f02080353:commands/receive-mnemosyne-handoff.md · L1–86
- Mnemosyne@273f02080353:current/human-approved-spec.md · L186–205
- Mnemosyne@273f02080353:notes/registries/project-research-display-name-registry-v0.1.md · L445–595
- snapshots/guidance/review-kit/README.md · L1–19
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md · L1–94
- snapshots/guidance/review-kit/FULL-RULES.md · L1–572
- snapshots/guidance/reading-ranges.json · 快照摘要 a2489297cf4c
- snapshots/guidance/verification.json · 快照摘要 19cb715bf67f
- snapshots/window-174-178/round-176/state.json · 快照摘要 cd68362ec8d9
- snapshots/window-174-178/round-176/review-adoption.json · 快照摘要 6e36e0593e01
- snapshots/window-174-178/round-176/reviewer-notes/original.md · 快照摘要 454de2fd7e12
- snapshots/window-174-178/round-176/after-exec/verified.json · 快照摘要 13206dcc139b
- snapshots/window-174-178/round-176/after-exec/objects/verified.json · 快照摘要 9e36be5fca4f
- snapshots/window-174-178/round-176/author-stop.json · 快照摘要 1017689264e2
- snapshots/window-174-178/round-176/dispatches/design.json · 快照摘要 220bb4107f9f
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md · b826b0f04ff8 · L1–275
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md · a4b8ad10abdf · L74–94、226–228、251–274、280–306、336–354
- lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-calendar175-reviewed-wide-product176.md · 1ab1d30a3daf · 接收与前批状态
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/MANIFEST.md · c67da67429fd · 六件冻结回读，实取段见正文
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling.md · d5c00588ad23 · 六件冻结回读，实取段见正文
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml · ee09154ccf62 · 六件冻结回读，实取段见正文
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot · 5ca2d2d50424 · 六件冻结回读，实取段见正文
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml · 77c1375c5c4a · 六件冻结回读，实取段见正文
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md · 75b999bf0d6e · 六件冻结回读，实取段见正文
- exec@3221fd6694e9:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md · 795418c125bc · L232–256、323–397、399–408、410–419、433–459
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-direct-map-range-82/evidence.md · 6dbfe3a74983 · L215–227
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/evidence.md · 250bcc6f94bd · L325–358
- exec@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/facts-and-boundaries.yaml · 669a3224bb38 · L788
- time@a039d9803ade:mykernel/include/linux/kernel/math.h · a83a89133d87 · L5–6、48–97
- time@a039d9803ade:mykernel/include/linux/kernel/asm-generic/div64.h · 0bfc03b66e5f · L26–27、30–50
- time@a039d9803ade:mykernel/include/linux/kernel/math64.h · 597ff38492e5 · L5–7
- time@a039d9803ade:mykernel/include/linux/kernel/types.h · ef531baa8317 · L122、124–125
- time@a039d9803ade:mykernel/include/linux/kernel/asm-generic/int-ll64.h · 101d49bbd30f · L11、18–21
- time@a039d9803ade:mykernel/include/uapi/asm-generic/int-ll64.h · 14802a5ae5f4 · L26–35
- time@a039d9803ade:mykernel/drivers/rtc/lib.c · 7403f071caae · L42–45、55–144
- master@e8e60cd19540:agent-workspace/conventions.md · ca21465d1319 · L6
- time@a039d9803ade:mykernel/scripts/options_flags.cmake · 6019436417ad · L41
- master@e8e60cd19540:mykernel/scripts/options_flags.cmake · 69f129d529fe · L40
- time@a039d9803ade:mykernel/debug/panic.c · 2e9d5b195559 · L79
- master@e8e60cd19540:mykernel/debug/panic.c · a66882bf491d · L79
self_check_scope: 设计输入的原窗和期望，作者、独审 P6 均留待本人冻结后实测
---

# 247 号 · 内核整数倍数与最接近商

第 177 批研究两个问题。给定步长，怎样从一个值取得相邻的整数倍数？给定除数，怎样从商余决定最接近的整数商？A 以原数值单位返回倍数，B 和 C 返回商。十个普通输入覆盖非整倍数、整倍数、两种商符号、两侧无符号短路，以及超过 32 位的商跨过半步阈值。

固定源为 `time@a039d9803ade`，直接对照 `master@e8e60cd19540`。设计时主线 `agent/MYOS2-LEAD-002@a2dbc69c5058`，已发表执行头 `claude/dazzling-cori-q0dnyt@bebc77514916`，其单父为 `3221fd6694e9`。作者 EXEC-36 已完成本人 G04 并停写。X14 已采纳独审的有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 和正式裁定 `RETURN_DOCUMENTATION`。R175-01、R175-02 已闭，R176-01、R176-02 开放。176 作者 P6 与独审复核各 `13/13/0`，独审自身新增正式标签 `0/0/0`。采用的独审原件 SHA-256 短12 为 `454de2fd7e12`。作者从同次正式发表的主审与检查点读回实际提交、Blob 和行界，再写进自己使用裁定的件。[176 主审](reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md) · [176→177 检查点](checkpoints/2026-12-02-wide-product176-reviewed-integer-rounding177.md) · [176 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7340047879)

## 一、R176-01 在新证据件补齐五条实取记录

旧六件目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/`，版本 `exec@bebc77514916`。246 合同 L170、258 和采纳的 176 独审原件 L128–159 给出要求。旧 `evidence.md`（Blob `75b999bf0d6e`，L596–615）已有两份统计与数值，缺逐边字段值。177 的 **evidence.md 本件**从旧 `facts-and-boundaries.yaml`（F，Blob `ee09154ccf62`，`graph.edges`）和旧 `kernel-wide-product-scaling-paths.dot`（D，Blob `5ca2d2d50424`，引号端点与边属性）分别提取。每条写出 ID、两端点、边种、值式、守卫、加数角色、带批号的定位，以每个载体自己的对象和物理行回指。下面是设计席独取的核对值，E 号均属 `MyOS2:175`。两份逐字段核同可以共用一行及两份原出处。若有差异分开保存各自原值，并给出差量。

| ID、F 行／D 行 | 源 → 目标 | 边种 | 值式 | 守卫 | 加数 | 旧窗 |
| --- | --- | --- | --- | --- | --- | --- |
| `year.leap_yoc`，727–735／684 | `rtc.yoc → rtc.is_leap_year_local` | `CONDITIONAL_VALUE` | `year_of_century % 4 == 0` | `year_of_century != 0` | `""` | E08 |
| `year.leap_century`，736–744／685 | `rtc.century → rtc.is_leap_year_local` | `CONDITIONAL_VALUE` | `century % 4 == 0` | `year_of_century == 0` | `""` | E08 |
| `normalize.year_guard`，745–754／686 | `rtc.jan_feb → gregorian.year` | `VALUE_FLOW` | `year + is_Jan_or_Feb` | `always` | `is_Jan_or_Feb` | E10、E11 |
| `normalize.month_guard`，755–764／687 | `rtc.jan_feb → gregorian.mon0` | `GUARD_CONTROL` | `is_Jan_or_Feb ? month - 12 : month` | `is_Jan_or_Feb` | `""` | E10、E11 |
| `normalize.yday_guard`，765–774／688 | `rtc.jan_feb → gregorian.yday0` | `GUARD_CONTROL` | `is_Jan_or_Feb ? day_of_year - 306 : day_of_year + 31 + 28 + is_leap_year` | `is_Jan_or_Feb` | `""` | E10、E12 |

该件保存两份载体各自覆盖的五条、对应条目间缺／增／字段差量的实数，以及原证据 L600–615 已有的数值差量，注明计算方向。两份旧统计各 5/5、守卫 2/2。T04、T07、T10 的一基日序“正确／旧简写”分别为 365/366、61/60、60/61，“旧减正确”为 +1、−1、+1。T04、T05 的三月起日为 305、306，计算年 1999 加 0、1，所得年／零基月／零基日序／一基日序依次为 (1999,11,364,365)、(2000,0,0,1)，旧两份图对此各差 0。四个原秒数 T04/T05/T07/T10 为 946684799、946684800、951868800、4107542400。源由 `time@a039d9803ade:mykernel/drivers/rtc/lib.c::rtc_time64_to_tm`（Blob `7403f071caae`，定义 L55–144，取 L111–112、122、125–127、129–130、133–136）定位。旧总图的 52 节点、71 边只属 176 既有核验。本项验收只读新证据件便能取五行全字段、还原两份出处及上述差量。

## 二、R176-02 在新待证件校正来源区间

旧 `deferred-findings.yaml`（同目录同提交，Blob `77c1375c5c4a`）的两个漏段由 176 独审原件 L134 定位。177 的 **deferred-findings.yaml 本件**须给两份原件分别登记分支、完整路径、提交短12、Blob 短12和以下并集。逐件 `inputs_read`、固定对象表（如 `input_identities`）与实际消费条目能互相解析。允许用同件锚或键共享对象，核验时从消费条目出发解引用，并在固定对象逐行取数。

| 消费处 | 固定原件及原有范围 | 须补取的内容 |
| --- | --- | --- |
| `inherited_closed_items` 中 R173-01，旧 176 件 L50–63、360–369 | `lead@a2dbc69c5058:agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md`，Blob `a4b8ad10abdf`，保留 L74–94、251–274、280–306、336–354 | 增 L226–228。L226 记 R174-01，L227 为继承项标题，L228 才是已闭 R173-01。R173-01 条目指回这三行。 |
| `U175-02.supporting_evidence`，旧 176 件 L118–129、434、456–471 | `exec@3221fd6694e9:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md`，Blob `795418c125bc`，保留 L232–256、323–397、433–459 | 增 L399–408 与 L410–419。E14 标题／标签／引文在 399/405/407，E15 在 410/416/418。保留同件共享该对象的 U175-01 原支持段。 |

在 U175-02 的支持中保留 `MyOS2:175:O06、O13、E02、E14、E15、O20`（每个 ID 可分别解析到同一历史命名空间）。O06、O13、O20 在旧证据 L442、449、456，E02 见 L244–256。E14 取前述固定 RTC 源的 `rtc_time64_to_tm` L143，原句为 `tm->tm_isdst = 0;`，E15 取同 Blob 的 `rtc_year_days`（定义 L42–45）L44，原句为 `return rtc_ydays[is_leap_year(year)][month] + day - 1;`。两条原行连同 LF 的 SHA-256 短12依次为 `e5af493b041e`、`152675f05076`。177 待证件可据自身的对象与行段提取这两个历史窗，其编号保留 175 命名空间。

保留 R173-01、R174-01 已有裁定，R175-01、R175-02 的已闭依据取 176 采纳记录。保留六项待证的原 ID、状态、前提、已知事实、未知、影响、对静态／运行结论的阻塞和重启条件。逐项沿用旧 176 待证件的对应字段及出处。U174-01/02 为 L393–409／410–424，U175-01/02 为 L436–455／456–471，U176-01/02 为 L474–493／494–508。分别涉及 BCD 的工具链与设备、日历计算的余数指针及十例秒数的适用域、宽乘积的选路／布局与题外数值及设备。R176 两项各记旧问题、修改位置、固定输入、实际核验、剩余边界，完成补录时仍为 `SUBMITTED_FOR_177_REVIEW`。判闭由 177 独审逐项作出。继承项复用限定原段及旧裁定，工作量止于本次两处补正。

## 三、三个整数取整专题

设计席在固定主线席目录和固定执行结果目录查过四个完整宏名、近邻题名和实际段落。82 的证据 L215–227 研究带下划线的 `round_up/round_down` 与二幂掩码，86 的证据 L325–358 研究 `roundup_pow_of_two`。176 的 E11 虽涉及 `do_div`，其用途是乘积除法。本批四个入口为 `roundup`、`rounddown`、`DIV_ROUND_CLOSEST`、`DIV_ROUND_CLOSEST_ULL`，C 仅取共享叶子的双输出以解释最接近商。各入口的定义及源路径见第四节。

共同前提为稳定、无副作用的普通整数，GNU `typeof` 和语句表达式按所示文本建模。题设 `int`、`unsigned int` 分别为带符号／无符号 32 位，`unsigned long long` 为无符号 64 位，C 的 `uint32_t/uint64_t` 按相应位宽，全部中间量可表示。带符号整数除法向零截断，B 的两条混合类型样例中有符号量都非负。C 选固定通用 `do_div` 文本，除数为正 `unsigned int`。本批只按如下十个输入推导。说明宏实参、局部临时量、中间式的类型及最后表达式的类型。编译时活动定义、真实诊断、ABI、运行结果和题外实参留待证。

**A · 任意正步长的上下倍数。** `roundup` 先保存 `typeof(y) __y`，对 `x+(__y-1)` 先除再乘。`rounddown` 保存 `typeof(x) __x`，从 `__x` 减去它除 `y` 的余数。给出逐步值与单位。独立参照用原 `x=q*y+r`、`0≤r<y`，下界为 `q*y`，上界为 `(q+[r≠0])*y`。两个结果均与 x 同单位。

| 例 | `int x,y` | 加偏置后／整商／上界 | 原余数／下界 |
| --- | --- | --- | --- |
| A01 | 14，5 | 18／3／15 | 4／10 |
| A02 | 15，5 | 19／3／15 | 0／15 |

**B · 有符号及普通混合类型的最接近商。** 按源码顺序考察 `((typeof(x))-1)>0`、`((typeof(divisor))-1)>0` 和 `(__x>0)==(__d>0)`。记录三个谓词的真、假或短路未求值（NE），再记向零的 `__d/2`、加减方向、调整后的分子及商。独立参照对 `abs(x),abs(d)` 作整数商余，`2*r≥abs(d)` 时幅值商加一，再恢复商的符号，零值按零。前四例检验恰半向远离零方向取整，最后两例区分左右操作数的类型判断。

| 例 | `x,d`（无后缀为 int） | 三谓词 | `d/2`、分支、分子 | 最近商及类型 |
| --- | --- | --- | --- | --- |
| B01 | 7，2 | 假、假、真 | 1，加，8 | 4，int |
| B02 | −7，2 | 假、假、假 | 1，减，−8 | −4，int |
| B03 | 7，−2 | 假、假、假 | −1，减，8 | −4，int |
| B04 | −7，−2 | 假、假、真 | −1，加，−8 | 4，int |
| B05 | 0U，5 | 真、NE、NE | 2，加，2U | 0U，unsigned int |
| B06 | 0，5U | 假、真、NE | 2U，加，2U | 0U，unsigned int |

**C · 64 位无符号最接近商。** `DIV_ROUND_CLOSEST_ULL` 先存除数 `__d`，以 `(x)+(__d)/2` 初始化本地 `unsigned long long _tmp`。通用 `do_div(_tmp,__d)` 转出 `uint32_t __base`，以调整后的 64 位分子求余、写商回 `_tmp`、以 `uint32_t __rem` 为宏表达式值。外围把这次调用当成语句，最后单取 `_tmp` 为 64 位商，写回发生在这个局部变量。用 `K=2^32=4294967296`、`d=5U`，将调整后分子的商、余与原分子的阈值判别独立核对。

| 例 | `x` 为 unsigned long long | 原商／余 | 半步／调整后分子 | 写回商及外围结果／丢弃余数 |
| --- | ---: | --- | --- | --- |
| C01 | 21474836482 | K／2 | 2／21474836484 | 4294967296／4 |
| C02 | 21474836483 | K／3 | 2／21474836485 | 4294967297／0 |

独立参照先从原 `x=5*q+r` 得 `q` 与 `r`，用 `2*r` 与 5 比较，再以 `调整后分子=5*写回商+丢弃余数` 核验 `do_div` 的两个通道。每行的中间量和返回位宽应足够定位一次误用余数、丢失高位或把阈值移错一位。

## 四、源对象和正式 P2 窗

固定源对象 M 为 `mykernel/include/linux/kernel/math.h`（Blob `a83a89133d87`），D 为 `mykernel/include/linux/kernel/asm-generic/div64.h`（Blob `0bfc03b66e5f`），均在 `time@a039d9803ade`。下表把定位的完整定义与作品中须逐字引用的物理行分开。摘要均为原始字节 SHA-256 短12，计入末尾 LF。只有 `evidence.md` 写六个本批正式标签，编号 `MyOS2:177:E01` 至 `MyOS2:177:E06`，每个标签用完整仓内路径和真实宏名。宏换行反斜杠、缩进 TAB、空格及 LF 按原样保存。

| 窗 | 对象、真实定义 | 定义行／整定义摘要 | 引文行／引文摘要 | 字节／LF／TAB | 引文支持的断言 |
| --- | --- | --- | --- | --- | --- |
| E01 | M `roundup` | 56–59／`dac7697ddd41` | 56–59／`dac7697ddd41` | 107/4/24 | 缓存步长，偏置后先除再乘 |
| E02 | M `rounddown` | 68–71／`184b7651e424` | 68–71／`184b7651e424` | 91/4/18 | 缓存数值，减去余数 |
| E03 | M `DIV_ROUND_CLOSEST` | 79–87／`227c8fbefdc0` | 79–83／`c8f08dceb0b6` | 186/5/37 | 两个局部量及两个类型测试的次序 |
| E04 | M `DIV_ROUND_CLOSEST` | 79–87／`227c8fbefdc0` | 84–86／`f3e0d88ca1c4` | 121/3/19 | 值符号谓词和两支整除 |
| E05 | M `DIV_ROUND_CLOSEST_ULL` | 92–97／`dab16de417f0` | 92–96／`776490104ac8` | 191/5/42 | 偏置、展开、最后取本地商 |
| E06 | D `do_div` | 44–50／`eb07a43e870a` | 45–49／`fcf6bd00eea6` | 160/5/40 | 除数转换、取余、商写回、余数表达式 |

按序六窗共 856 B、26 LF、180 TAB，拼接摘要 `fb222394d427`。这是设计席用定本得到的输入指纹。作者冻结后从成品重数，再以独立读取的固定源全定义、恰在定义内的引文原字节和断言逐窗比对。历史编号、普通行定位和金丝雀分别计账。

M L5–6、L48–77 和 L88–91 给出声明环境、用途及适用域。普通定位还包括 `mykernel/include/linux/kernel/math64.h`（`597ff38492e5`，L5–7 同时引入所需头）、D L26–27 和 L30–50、`mykernel/include/linux/kernel/types.h`（`ef531baa8317`，L122、124–125 的条件和别名）、`mykernel/include/linux/kernel/asm-generic/int-ll64.h`（`101d49bbd30f`，L11、18–21）以及 `mykernel/include/uapi/asm-generic/int-ll64.h`（`14802a5ae5f4`，L26–35）。把题设位宽、GNU 语义和选中的定义与真实活动工具链的待证界限写清。每个消费这些条目的件都写明自己用到的源对象与行。

## 五、六件怎样供读者重建

唯一新目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/`。工作量为三专题、十例、六个正式窗及两项历史定点补正。正文每专题带读一例，完整数表只放事实件。证据件另存两份旧载体的差量和本批独立验算结果，以行或稳定 ID 回指原件。

| 交付件 | 可从本件取得的证据 |
| --- | --- |
| `MANIFEST.md` | 六文件用途及相对位置，作者真实派单和可见型号／强度，本人规范读账、固定输入、真实 `read_channel`、首次 G00、启动原句、两个分支金丝雀及冻结后的分件自检计数。 |
| `kernel-integer-rounding.md` | 从源表达式到 A 的两个倍数、B 的符号和类型短路、C 的偏置与商余去向，每专题一条例子含完整中间步，指回本批证据和样例 ID。 |
| `facts-and-boundaries.yaml` | 带输入／输出类型与单位、谓词求值、偏置、余数、商和适用界限的十行主数表，具名节点、稳定边 ID、源端、目标、边种、实际守卫、值式和源锚。 |
| `kernel-integer-rounding-paths.dot` | 能直接从引号端点与边属性独取的同一组新边。区分无条件数据、短路控制、宏展开、局部写回、表达式余数及外围返回，验算关系单记为模型对照。 |
| `deferred-findings.yaml` | 第二节的两处消费记录、原范围并集与历史窗、继承项、两项 R 的待裁定状态，以及本批工具链／题外输入的已知和未知、影响、阻塞与重启条件。 |
| `evidence.md` | 本批六个定义内原窗及断言、必要普通定位、十例独立算法与实得差量、冻结图两种序列化的核对记录，以及第一节的两件五边原字段、双出处和已有数值差量。 |

每件头独立满足公约 §2 的十一字段和本批 ID，Markdown 用 YAML 前置头，两个 YAML 用根字段，DOT 用合法起始注释。`produced_by` 记录作者可见模型，另列真实席位／UUID、可见强度和后端 `UNATTESTED`。逐件 `inputs_read` 列实读仓内路径，以同件可解析的对象表对应分支、短提交、短 Blob、实际行段。旧证据、同次主审、源文件、启动语句和金丝雀按实际使用登记。新旧 ID 带批号，D00 在新件定点补旧项，保留 `supersedes` 到受影响的旧对象及行段。采用的主审原件、两份原图和两段历史证据各有明确出处。

图紧贴四个源入口。A 两种算法各有独立返回。B 的两项类型测试按短路顺序衔接值符号判断、加减半数的条件选值与整除。C 的外围宏展开到 `do_div`，从同一调整后分子分别得到余数及写回商，可追到被丢弃的表达式值与外围返回的 `_tmp`。冻结后分别解析事实件和 DOT，再按稳定 ID 对照两份边的端点、种类、值式、守卫与源锚，实报缺／增／字段差量。用源定义辨认宏展开、数值输入与短路控制。每份图可独取，正文可沿其源锚回到真实运算。

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P9 第 1–5、13 项逐件查 P1 连续 40 位十六进制（大小写均查）命中数为零、六件头、路径与来源、正式标签后紧随的定义内逐字 1–5 物理行引文及断言。按本表顺序正式标签数应为 0、0、0、0、0、6。作者从冻结六件与另取的固定源逐一复核，并让 `self_check.verified_claims`、`quotes_reconfirmed`、`downgraded_to_inferred` 与实际相合，六个强制窗全数重合才可报 177 P6 `6/6/0`。176 的两个 `13/13/0` 另列。

P9 第 6–8 项核源出处、真实 `read_channel`、`startup_selfcheck_quote` 和 `branch_canary_quotes`。本人从直接 `master@e8e60cd19540` 的 `agent-workspace/conventions.md` §1 第 2 条 L6 取整句，比对 time 的 `mykernel/scripts/options_flags.cmake` L41、`mykernel/debug/panic.c` L79 与直接 master 的 L40、L79。两侧各自完整物理行在本侧出现、对侧零命中。设计席核得前者两个行摘要依次为 `cbbe2a0a6613`、`c507a180ec1d`，后者为 `fbc05cdd7f27`、`274d8814828a`。作者自取整句／原行，按本件真实读取列头，第 9–12 项按分析文档形态逐项写适用性。完整本地 P9 与实际运行分别记 `NOT_RUN`。阶段 2 只读固定资料、解析文本、做普通整数验算，项目程序与项目脚本、预处理／编译／链接、Graphviz、QEMU、实机及真实 I/O 均 `NOT_RUN`。

## 六、接收、发表与独审

1. X14 在主线原分支一次追加本 247 合同、176 主审和 176→177 检查点，正式意见与退回项按已采纳原件，在原 PR17 登记 176 独审与 177 任务发布，PR16 只作约定的导航。合同、主审和检查点的固定提交、活动分支、API Blob、原 PR 及唯一标记全部正式回读后，才由主线真实派单给新作者 `MYOS2-LEAD-002-CODEX-EXEC-37`（可见 `gpt-6.2-sol / max`）。设计交回时作者尚待实际派单。
2. 新作者本人先接收同提交三件和规范原文，按真实初次 G00 固定源码 time、直接 master、最新发令 lead 和执行父，确认新目录为空及单写者可用。原 PR16 Open/Ready 和原 PR17 Open/Draft 的正文、顶评、reviews、行评逐类读至空页，冻结原讨论和既有执行树，作者正式标记在写前零命中。临发表前复取最新头和原 PR。设计基线的四个头及旧页不能代替作者的首次 G00。
3. 新作者冻结六件，交件用真实 UUID、每件 Git Blob 短12、总字节、P1/P6、自检原件与简短摘要。X14 为唯一发表者，在原执行分支从 `bebc77514916` 单父快进、仅加指定六件，原 2,386 个非树条目逐项核对，原 PR17 正式回执唯一且归实际 EXEC-37。`authored_by` 与 `published_by` 分列。按 63 号保留写前头、实际尝试、间隔、错误或 `not_needed`，每次写后先辨认远端实效，再依准许条件有限恢复。
4. 同一作者从固定提交、活动分支 Contents、API Blob 和原 PR 全分页完成真实 G04，核每件字节、原讨论和唯一回执，交 `READY_FOR_MAINLINE_REVIEW`、`mainline_acceptance=PENDING`、`STOP_WRITING`。之后由 X14 派与作者及本设计席分开的新技术独审（`gpt-6.2-astra / max`）。独审重取六个原窗、独立重算十例、解析两种新图，对 R176-01 单读新证据件提取受审字段，对 R176-02 单读新待证件解引用至三个漏段，然后按固定旧件分别核真。每个 ID 单独给结论，主线按实采纳。按 18 号保留待证和重启条件，按 28、198 号办理当轮交接。
5. 本合同原件由 `MYOS2-LEAD-002-CODEX-DESIGN-177` 本人提交，真实任务 `01a23600-3cae-7c41-b817-1ead83739567`，可见 `gpt-6.2-astra / max`。后端型号、强度均 `UNATTESTED`。本席从原文实读主线 16 项规范（工作令至 §31）、MA 共用 1.1-r10.359 合本 L1–572 及接收／分发原件、Mne 接收与命名局部，索引 `a2489297cf4c`、`19cb715bf67f` 用于定位。具名逐件读账、实际读取边界及窗口收据见本地设计交回。计数取实际首发和写后回读，至设计交回 X14 已确认首发 7，本窗口已有 174、175 两轮完成，本原件新增首发计数为零。

署名　MYOS2-LEAD-002-CODEX-DESIGN-177　·　2026-12-02　上海时间
