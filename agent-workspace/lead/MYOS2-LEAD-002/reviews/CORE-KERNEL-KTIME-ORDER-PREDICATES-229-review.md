---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X17
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X17（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-21'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/299-kernel-ktime-order-predicates-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/evidence.md
open_questions:
- R229-01 需分别从 D229 和 FIRST229 的原键复核 C299 第 825 行的既有门比较和同次调用取证条件。
- 79 个技术门仍待各自原权限与证据。U229-01 需指定构建、同一时基的按值输入及实际返回消费者。
followup_id: CORE-KERNEL-KTIME-ORDER-PREDICATES-229
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a29493-df40-7b93-a245-220a81502201
    canonical: MYOS2-LEAD-002-CODEX-EXEC-89
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a294a7-a7c7-7360-a04a-958b422c9835
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-229
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a294b5-350a-73d3-832c-5cc1796ee7f0
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-230
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-89
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-229
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-230
published_by: MYOS2-A-X17
reviewed_exec_short12: bbab61ed8fc5
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 9/9/0
independent_recheck_P6: 9/9/0
independent_report_sha256_short12: bf3a63f294f9
designed_contract_sha256_short12: 90515d13c2a4
D00:
- R229-01
closed_items:
- R228-01
- R228-02
- R228-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第229批独立技术裁定与主线采纳

第 229 批有界源码模型通过。每图 120/95/25/125，三样各 36/29/7/39，独审 P6 为 9/9/0。R228-01、R228-02、R228-03 和 D00-228 已签闭。D229 与 FIRST229 的合同出处漏第 825 行，开放 R229-01 和 D00-229，正式文档退回。审后为 121 闭、1 开、79 个技术待证，共 201 项。

本席具名原件供 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-89 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7891836498)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-229 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-230 提交[后继合同](../300-kernel-fat-entry-cursor-contract.md)。

以下为独审原件，SHA-256 短12 为 `bf3a63f294f9`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-KTIME-ORDER-PREDICATES-229"
batch: 229
record_type: "signed_independent_review"
evidence_class: "固定源码与执行发表六件、两路次序模型、实际图格、原门与具名回读"
phase: 2
status: "final"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-229"
reviewer_task_id: "01a294a7-a7c7-7360-a04a-958b422c9835"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-21T02:25:53.957+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "bbab61ed8fc5"
exec_parent: "653a77340578"
released_lead: "4ebd588472de"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
closed_items: ["R228-01","R228-02","R228-03"]
D00: ["R229-01"]
D00_228: "CLOSED_BY_REVIEW_229"
D00_229: "OPEN"
author_P6: "9/9/0"
recheck_P6: "9/9/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R229-01 需分别从 D229 和 FIRST229 的原键复核 C299 第 825 行的既有门比较和同次调用取证条件。","79 个技术门仍待各自原权限与证据。U229-01 需指定构建、同一时基的按值输入及实际返回消费者。"]
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/299-kernel-ktime-order-predicates-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-clocksource-conversion-span228-reviewed-ktime-order-predicates229.md","agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot","mykernel/time/ktime/ktime.h","mykernel/time/time_types.h","mykernel/time/time_type_declaration.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/include/uapi/asm-generic/int-ll64.h","mykernel/include/linux/kernel/types.h","mykernel/time/misc/time_misc_const.h","mykernel/time/ktime/ktime.c","mykernel/include/linux/compiler/myos_debug_option.h","mykernel/scripts/options_flags.cmake","mykernel/time/clocksource/clocksource.h","agent-workspace/lead/MYOS2-LEAD-002/160-user-ktime-deadline-arithmetic-contract.md","agent-workspace/lead/MYOS2-LEAD-002/161-user-timespec-abi-boundaries-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-ktime-deadline-arithmetic-112/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timespec-abi-boundaries-113/deferred-findings.yaml","mykernel/debug/panic.c","agent-workspace/conventions.md","第229批作者首次 G00 verified.json","第229批实际作者绑定 author.json","第229批本人实际读账 read-ledger.json","第228批作者实际读账 read-ledger.json","第229批旗标与 panic 冻结比较原证 canary-comparison.json","Owner 十批原令与后决 owner-resume.json","U228-first-record.json","U229-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml"]
source_range_basis: "从 1 起算的物理行，两端含入并保留原行尾。Git Blob 与原字节 SHA-256 各取前十二位。键值的类型摘要采用保序紧凑 UTF-8 JSON。"
---

# 第 229 批具名独审 · 内核有符号纳秒的次序与严格谓词

第 229 批有界源码模型通过。每图 120/95/25/125，三样各 36/29/7/39，独审 P6 为 9/9/0。R228-01、R228-02、R228-03 和 D00-228 已签闭。D229 与 FIRST229 的合同出处漏第 825 行，开放 R229-01 和 D00-229，正式文档退回。审后为 121 闭、1 开、79 个技术待证，共 201 项。

技术签词为 PASS_BOUNDED_SOURCE_MODEL。正式签词为 RETURN_DOCUMENTATION。本席于作者发表、独立 G04 与停笔后审定。前五件的签名和第一笔、相互消费的来源均依签成时点回开。

## 依据、实派与执行发表

本批固定于 lead 4ebd588472de、执行父 653a77340578、实发执行 bbab61ed8fc5。固定来源与实时记录对合。六件均为新增，同名冻结原件、活动 Contents、固定 Contents 及 API Blob 的内容相同。大文件 Contents 重新取 raw。父树原有 2698 个非树条目逐项保留，发表后为 2704 个。PR17 唯一作者回执为 7891836498。

| 身份 | 规范席 | 实派 UUID | 可见配置 | 后端 |
| --- | --- | --- | --- | --- |
| 协调与唯一发表 | MYOS2-A-X17 | 01a291e4-a608-7b33-b178-45ff34624829 | gpt-6.3-astra / ultra | UNATTESTED |
| 299 设计 | MYOS2-LEAD-002-CODEX-DESIGN-229 | 01a29482-25ad-76c0-821a-6cfca0a6d1f2 | gpt-6.2-astra / max | UNATTESTED |
| 执行作者 | MYOS2-LEAD-002-CODEX-EXEC-89 | 01a29493-df40-7b93-a245-220a81502201 | gpt-6.2-sol / max | UNATTESTED |
| 本席独审 | MYOS2-LEAD-002-CODEX-REVIEW-229 | 01a294a7-a7c7-7360-a04a-958b422c9835 | gpt-6.2-astra / max | UNATTESTED |

上海时间依次为作者首次 G00 2026-12-21T01:53:12+08:00、X17 发表回读 2026-12-21T02:08:59+08:00、同一作者 G04 2026-12-21T02:09:54+08:00、同一作者停笔 2026-12-21T02:12:04.514+08:00。G00 与两个 G04 的四支固定树、两 PR 正文及评论历史从冻结响应逐项复核。PR16 有 66 个 issue 评论、1 个评审、0 行评。PR17 在首次 G00 有 459 个 issue 评论，发表后 460 个，30 个评审、0 行评。所有分页至末空页。正一次／负零次标记从 722/1826 变为 723/1825。

| 实发件 | 仓库相对文件名 | 字节／物理行 | Git Blob | 字节 SHA | 版本数／窗口数 | 签于上海 |
| --- | --- | --- | --- | --- | --- | --- |
| M | MANIFEST.md | 130071/77 | bb9a5d94c0bc | 506f9557f09e | 79/200 | 02:05:12.031601 |
| T | kernel-ktime-order-predicates.md | 85758/81 | 87e71e03ac3f | c1c8166718fa | 45/163 | 02:05:11.909426 |
| A | facts-and-boundaries.yaml | 71789/199 | 57830d111610 | 5836e23da4f4 | 7/19 | 02:05:07.046639 |
| B | kernel-ktime-order-predicates-paths.dot | 80811/209 | 5c028e70db94 | 0d505ae747d8 | 7/19 | 02:05:07.050509 |
| D | deferred-findings.yaml | 1270950/397 | fd3b4d568a2e | 5da6ab1ea563 | 137/2592 | 02:05:11.326682 |
| E | evidence.md | 155689/224 | 9219f405a37e | aea294b88568 | 45/254 | 02:05:11.928206 |

六件目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229。198 个来源身份、3247 个逐件登记窗已回取。对 D 首笔另复切 2571 窗。2496 个去重后的有类型消费位置逐键核对，含原签、逻辑原件及 DOT 特有键。数值、字节和窗口用途分别裁定。

## 十组标量的返回和证明

固定 K L84–92 的直接返回类型为 int。先比较 a<b，成立返回 −1，落空才比较 a>b，成立返回 +1，余者返回 0。K L101–105 与 L114–118 两个 bool 包装都实际调用同一个比较器，分别判断其返回是否严格大于零及严格小于零。K L68–72 原值返还纳秒。TYPEDEF L4–9、KINT L11 及 L17–21、INT L29–35、BOOL L46 和 BND L44–45 约束单位、端点及返回类型。

另一条路线在数学整数上将输入加 2⁶³，再取除以 2³² 的商和余数。除法唯一给出 0 到 2³²−1 的高低两字。高字增一时贡献至少 2³²，超过任何低字差的绝对值。高字相同则低字决定顺序。这一映射保序。三种关系恰一成立，交换两数使 int 反号并交换两个谓词。严格次序有传递性。V04、V05 构成 −1<0<1 的前件，V06 命中结论。不同时间基准的实际采样另需原证。

| 案例 | a，ns | b，ns | int | after | before | 进入／首判／次判 | 每图格／取格／零格／总次 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | -9223372036854775808 | 9223372036854775807 | -1 | 0 | 1 | 3/3/0 | 12/9/3/11 |
| V02 | 9223372036854775807 | -9223372036854775808 | 1 | 1 | 0 | 3/3/3 | 12/10/2/14 |
| V03 | -9223372036854775808 | -9223372036854775808 | 0 | 0 | 0 | 3/3/3 | 12/10/2/14 |
| V04 | -1 | 0 | -1 | 0 | 1 | 3/3/0 | 12/9/3/11 |
| V05 | 0 | 1 | -1 | 0 | 1 | 3/3/0 | 12/9/3/11 |
| V06 | -1 | 1 | -1 | 0 | 1 | 3/3/0 | 12/9/3/11 |
| V07 | -2 | -1 | -1 | 0 | 1 | 3/3/0 | 12/9/3/11 |
| V08 | -1 | -2 | 1 | 1 | 0 | 3/3/3 | 12/10/2/14 |
| V09 | 9223372036854775807 | 9223372036854775807 | 0 | 0 | 0 | 3/3/3 | 12/10/2/14 |
| V10 | 0 | 0 | 0 | 0 | 0 | 3/3/3 | 12/10/2/14 |

三次独立观察各自取得一个返回。十例合计 30 次进入及首判、15 次次判。两端自比和零自比返回 0 及两个假。比较过程中外部读写与输入回写计零。C299 L227–238 为实发输入行与次序约定。

## 真实图边、返回位与三案样本

下表按控制流重算 A 的十案十二边，按高低字顺序重算 B 并从 DOT 真实箭头解码端点、类型、来源、每格属性。两条 test_gt 到 ret 的边各自取数。每图全量为 120/95/25/125，三案 36/29/7/39。两图共 240 个坐标，三案合计 72/58/14/78。

| 边 | 真实方向与性质 | 取值条件 | K 可能窗／短 SHA | A 定义 | B 箭头 | 每图按边四数 |
| --- | --- | --- | --- | --- | --- | --- |
| E01 | input → cmp，合同观察 | direct 观察开始 | L85-86 a67cccb4ae73 | A229.L57 | B229.L65 | 10/10/0/10 |
| E02 | input → after，合同观察 | after 观察开始 | L102-103 20191b31e6a7 | A229.L58 | B229.L77 | 10/10/0/10 |
| E03 | after → cmp，源码直接调用 | after 调用比较器 | L103-104 f3609ce60f1e | A229.L59 | B229.L89 | 10/10/0/10 |
| E04 | input → before，合同观察 | before 观察开始 | L115-116 3d891bef4092 | A229.L60 | B229.L101 | 10/10/0/10 |
| E05 | before → cmp，源码直接调用 | before 调用比较器 | L116-117 d6bdfa9e11e7 | A229.L61 | B229.L113 | 10/10/0/10 |
| E06 | cmp → ret，源码分支 | cmp1 < cmp2，返回 -1 | L87-88 af60a5e111f9 | A229.L62 | B229.L125 | 10/5/5/15 |
| E07 | cmp → test_gt，源码分支 | cmp1 < cmp2 为假，转至大于判定 | L87-89 5fedf8deade0 | A229.L63 | B229.L137 | 10/5/5/15 |
| E08 | test_gt → ret，源码分支 | cmp1 > cmp2，返回 1 | L89-90 4a4df923317f | A229.L64 | B229.L149 | 10/2/8/6 |
| E09 | test_gt → ret，源码分支 | cmp1 > cmp2 为假，返回 0 | L89-91 95709b50abb7 | A229.L65 | B229.L161 | 10/3/7/9 |
| E10 | ret → out_cmp，返回位 | direct 得到 int | L85-92 d990cf516f84 | A229.L66 | B229.L173 | 10/10/0/10 |
| E11 | ret → out_after，返回位 | after 返回 int > 0 的 bool | L102-105 2019a4d82086 | A229.L67 | B229.L185 | 10/10/0/10 |
| E12 | ret → out_before，返回位 | before 返回 int < 0 的 bool | L115-118 e3cd1cc61010 | A229.L68 | B229.L197 | 10/10/0/10 |

逐格核对输入、有序观察位、条件、读值、前后位置和结果的实际类型、终点、写入零值、零因及实际和可能源。所有零格的返回位、读值、前后值、实际源均为空。E10 给 direct 的 int，E11 和 E12 给各自包装的 bool。M L42、T L32、A/B L31、D L39、E L33 和作者自检中的三样、全量、按案和按边四数组均与明细重计一致。

| 图及例 | 边 | 原格／含尾 SHA | 真定义或箭头／含尾 SHA | 次数 | 观察位或零因 |
| --- | --- | --- | --- | --- | --- |
| A V01 | E01 | A229.L71 e43798c4328d | A229.L57 2c35df15f87e | 1 | direct |
| A V01 | E02 | A229.L72 4ce550c8aaeb | A229.L58 1781644b2d9b | 1 | after |
| A V01 | E03 | A229.L73 7f687f1915a1 | A229.L59 e07bcf9fe36e | 1 | after |
| A V01 | E04 | A229.L74 326945e591c4 | A229.L60 e17fbcb51237 | 1 | before |
| A V01 | E05 | A229.L75 b19bcaaf416d | A229.L61 16efddc8dcd0 | 1 | before |
| A V01 | E06 | A229.L76 446e2f937dfa | A229.L62 33da31a30aa3 | 3 | direct,after,before |
| A V01 | E07 | A229.L77 4c256f31c2cd | A229.L63 19570334c250 | 0 | 首判 a<b 成立并直接返回 −1 |
| A V01 | E08 | A229.L78 773c9c75aa73 | A229.L64 3df9eb64ed35 | 0 | 首判已返回，未达次判 |
| A V01 | E09 | A229.L79 f807b85619ed | A229.L65 a735ba3fd0e4 | 0 | 首判已返回，未达次判 |
| A V01 | E10 | A229.L80 a5e966c56a14 | A229.L66 343f0d0ef55a | 1 | direct |
| A V01 | E11 | A229.L81 cebbff241abf | A229.L67 407d951dd01f | 1 | after |
| A V01 | E12 | A229.L82 229c9a2a6f94 | A229.L68 cda99b08e338 | 1 | before |
| A V02 | E01 | A229.L84 720fd6b012de | A229.L57 2c35df15f87e | 1 | direct |
| A V02 | E02 | A229.L85 c5932a0af592 | A229.L58 1781644b2d9b | 1 | after |
| A V02 | E03 | A229.L86 09dcc4f27c19 | A229.L59 e07bcf9fe36e | 1 | after |
| A V02 | E04 | A229.L87 2b7e9df8a6a2 | A229.L60 e17fbcb51237 | 1 | before |
| A V02 | E05 | A229.L88 16ed4e844186 | A229.L61 16efddc8dcd0 | 1 | before |
| A V02 | E06 | A229.L89 62f52a7bb2f2 | A229.L62 33da31a30aa3 | 0 | 首判 a<b 为假 |
| A V02 | E07 | A229.L90 1cd7a04a229f | A229.L63 19570334c250 | 3 | direct,after,before |
| A V02 | E08 | A229.L91 c5536c39e7e8 | A229.L64 3df9eb64ed35 | 3 | direct,after,before |
| A V02 | E09 | A229.L92 23b0759edd89 | A229.L65 a735ba3fd0e4 | 0 | 次判 a>b 成立并返回 +1 |
| A V02 | E10 | A229.L93 d704ca0a9b85 | A229.L66 343f0d0ef55a | 1 | direct |
| A V02 | E11 | A229.L94 fb8601d1f81b | A229.L67 407d951dd01f | 1 | after |
| A V02 | E12 | A229.L95 7107a30c9fc0 | A229.L68 cda99b08e338 | 1 | before |
| A V03 | E01 | A229.L97 2f99dabbef76 | A229.L57 2c35df15f87e | 1 | direct |
| A V03 | E02 | A229.L98 ccdc37aa5e6b | A229.L58 1781644b2d9b | 1 | after |
| A V03 | E03 | A229.L99 241dc6edb31b | A229.L59 e07bcf9fe36e | 1 | after |
| A V03 | E04 | A229.L100 642022eaf1ac | A229.L60 e17fbcb51237 | 1 | before |
| A V03 | E05 | A229.L101 597f4077edec | A229.L61 16efddc8dcd0 | 1 | before |
| A V03 | E06 | A229.L102 8c7459789058 | A229.L62 33da31a30aa3 | 0 | 首判 a<b 为假 |
| A V03 | E07 | A229.L103 0a5fbaa9ef24 | A229.L63 19570334c250 | 3 | direct,after,before |
| A V03 | E08 | A229.L104 d679f68e7aa1 | A229.L64 3df9eb64ed35 | 0 | 次判 a>b 为假 |
| A V03 | E09 | A229.L105 b8505fc4cade | A229.L65 a735ba3fd0e4 | 3 | direct,after,before |
| A V03 | E10 | A229.L106 f05b6ebf4c53 | A229.L66 343f0d0ef55a | 1 | direct |
| A V03 | E11 | A229.L107 065dd0d47a3f | A229.L67 407d951dd01f | 1 | after |
| A V03 | E12 | A229.L108 ebf3e8c44032 | A229.L68 cda99b08e338 | 1 | before |
| B V01 | E01 | B229.L66 6d9800418c62 | B229.L65 a6c2874ad7ee | 1 | direct |
| B V01 | E02 | B229.L78 86312441c1b7 | B229.L77 c45b8031e9dd | 1 | after |
| B V01 | E03 | B229.L90 16b04cd59e2b | B229.L89 97a2be5b86d0 | 1 | after |
| B V01 | E04 | B229.L102 294c455378c7 | B229.L101 9f06887d1164 | 1 | before |
| B V01 | E05 | B229.L114 4dbec0136ca9 | B229.L113 c6565decdd7b | 1 | before |
| B V01 | E06 | B229.L126 c8259f23dc6f | B229.L125 2587099d1471 | 3 | direct,after,before |
| B V01 | E07 | B229.L138 f6192b4a4f74 | B229.L137 bb8b75c155a5 | 0 | 首判 a<b 成立并直接返回 −1 |
| B V01 | E08 | B229.L150 440afe239a9e | B229.L149 6c4a28b70a42 | 0 | 首判已返回，未达次判 |
| B V01 | E09 | B229.L162 59e3e95bf908 | B229.L161 b0e364aa846b | 0 | 首判已返回，未达次判 |
| B V01 | E10 | B229.L174 1bd78e5652a0 | B229.L173 225a718bab58 | 1 | direct |
| B V01 | E11 | B229.L186 f10b5f079fb7 | B229.L185 38644fb7123b | 1 | after |
| B V01 | E12 | B229.L198 21608c4b2fe9 | B229.L197 e4e50379becd | 1 | before |
| B V02 | E01 | B229.L67 a3529af2c96b | B229.L65 a6c2874ad7ee | 1 | direct |
| B V02 | E02 | B229.L79 df3e34c65c7d | B229.L77 c45b8031e9dd | 1 | after |
| B V02 | E03 | B229.L91 70bb6684d37c | B229.L89 97a2be5b86d0 | 1 | after |
| B V02 | E04 | B229.L103 d307385bcd2a | B229.L101 9f06887d1164 | 1 | before |
| B V02 | E05 | B229.L115 5e5902e1c4f1 | B229.L113 c6565decdd7b | 1 | before |
| B V02 | E06 | B229.L127 0a5d728283e0 | B229.L125 2587099d1471 | 0 | 首判 a<b 为假 |
| B V02 | E07 | B229.L139 a16b6f7b5c43 | B229.L137 bb8b75c155a5 | 3 | direct,after,before |
| B V02 | E08 | B229.L151 e66d2c30a80a | B229.L149 6c4a28b70a42 | 3 | direct,after,before |
| B V02 | E09 | B229.L163 14d3465220cc | B229.L161 b0e364aa846b | 0 | 次判 a>b 成立并返回 +1 |
| B V02 | E10 | B229.L175 6256a94b87ed | B229.L173 225a718bab58 | 1 | direct |
| B V02 | E11 | B229.L187 1e9ec503cfc5 | B229.L185 38644fb7123b | 1 | after |
| B V02 | E12 | B229.L199 147cfebf2da5 | B229.L197 e4e50379becd | 1 | before |
| B V03 | E01 | B229.L68 b0a166627e38 | B229.L65 a6c2874ad7ee | 1 | direct |
| B V03 | E02 | B229.L80 e98f105c5134 | B229.L77 c45b8031e9dd | 1 | after |
| B V03 | E03 | B229.L92 3ccc44c2c6f6 | B229.L89 97a2be5b86d0 | 1 | after |
| B V03 | E04 | B229.L104 76f0363b00cf | B229.L101 9f06887d1164 | 1 | before |
| B V03 | E05 | B229.L116 c5ac13bf4083 | B229.L113 c6565decdd7b | 1 | before |
| B V03 | E06 | B229.L128 de82b2fc9302 | B229.L125 2587099d1471 | 0 | 首判 a<b 为假 |
| B V03 | E07 | B229.L140 47cd6b00aa4c | B229.L137 bb8b75c155a5 | 3 | direct,after,before |
| B V03 | E08 | B229.L152 4b49390c7b1e | B229.L149 6c4a28b70a42 | 0 | 次判 a>b 为假 |
| B V03 | E09 | B229.L164 6be558d883ab | B229.L161 b0e364aa846b | 3 | direct,after,before |
| B V03 | E10 | B229.L176 0486004d4342 | B229.L173 225a718bab58 | 1 | direct |
| B V03 | E11 | B229.L188 e59a35dcdd79 | B229.L185 38644fb7123b | 1 | after |
| B V03 | E12 | B229.L200 6c11a72768d8 | B229.L197 e4e50379becd | 1 | before |

E L32、D L44 和 FIRST229 的 /graph_origins 各自保留上述两图三案的冻结样本。E L51–74 列真实两组边，L78–149 的原格、箭头、方向、次数、零因和含尾摘要另从成品原行核对。

## 逐字引文、来源范围与邻题

| 槽 | 符号 | 完整定义 | 逐字原窗 | E 代码起行 | B/LF/CR/TAB | 含尾 SHA | 所证命题 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Q01 | ktime_compare | K.L84-92 | K.L87-89 | 157 | 55/3/0/10 | 5fedf8deade0 | 先测试严格小于，落空才测试严格大于。 |
| Q02 | ktime_compare | K.L84-92 | K.L87-88 | 166 | 35/2/0/7 | af60a5e111f9 | 严格小于直接返回 −1。 |
| Q03 | ktime_compare | K.L84-92 | K.L89-90 | 174 | 34/2/0/7 | 4a4df923317f | 次判严格大于时返回 +1。 |
| Q04 | ktime_compare | K.L84-92 | K.L89-91 | 182 | 47/3/0/10 | 95709b50abb7 | 结合首判落空，次判也落空时返回 0。 |
| Q05 | ktime_after | K.L101-105 | K.L104 | 191 | 41/1/0/3 | e74911f0737b | 包装体调用比较器，消费 int > 0。 |
| Q06 | ktime_before | K.L114-118 | K.L117 | 198 | 41/1/0/3 | e3a15dc8711b | 包装体调用比较器，消费 int < 0。 |
| Q07 | ktime_to_ns | K.L68-72 | K.L71 | 205 | 14/1/0/3 | 0540c683683a | 按值返回同一有符号纳秒值。 |
| Q08 | KTIME_MAX | BND.L44 | BND.L44 | 212 | 45/1/0/5 | a6f5ec140d7f | 在约定位宽下取有符号上端。 |
| Q09 | KTIME_MIN | BND.L45 | BND.L45 | 219 | 39/1/0/5 | 48650c9cf113 | 从上端按宏表达式得到有符号下端。 |

A/B/D/M/T 各零个正式槽，E 有九个，九个实际文本全部与固定定义逐字相等。Q04 同取上游 L87–89 的首判落空，Q05–06 在对应包装函数体检查真正消费，Q08–09 以给定字宽取两个输入边界。本人 P6 为 9/9/0。另回切 E228 旧九个定义槽，保留九个有效判断。

| 整词 | 前 lead | 首次 G00 lead | 执行父 | time | time 真实行 |
| --- | --- | --- | --- | --- | --- |
| ktime_compare | 0/0 | 2/8 | 0/0 | 1/5 | 24,75,86,104,117 |
| ktime_after | 0/0 | 2/4 | 0/0 | 1/3 | 27,95,103 |
| ktime_before | 0/0 | 2/4 | 0/0 | 1/3 | 30,108,116 |
| timespec64_compare | 2/2 | 3/3 | 7/16 | 1/2 | 17,57 |
| timespec64_equal | 1/1 | 2/2 | 8/9 | 1/2 | 14,46 |

前三面检索 agent-workspace，固定 time 检索 mykernel，均按大小写整词计文件和物理行。当前 lead 包含刚发的合同与检查点。K 中 ktime_compare 的 L24 为声明、L75 为说明、L86 为定义，L104、117 是两处包装的实际调用。112 的 C112 L86、90、94 核期限构造、饱和与拆分，113 的 C113 L90 核两字段比较。D112 /unverified_gaps 的 4–7 和 D113 对应三门的原值与行均已对照。

K L12、23–30、38 是 DEBUG 声明区。K L42、134、KUNIT L1–2、OPT L6–16、FLAGS L16–23 及 38–41 说明定义可见性、修饰和构建文字。实际构建、同一时基的入口与返回消费在 U229-01 待证。

## 三项前退回逐项签闭

R228-01 本席签闭。T229 L33、E229 L34、D229 L41 分别回取旧 T、E、D 及 FIRST228。两张旧标卡为 /source_ranges/CY.L23-26 和 /source_ranges/TIME_FLAGS.L13-18。旧 T 的 source_model 与旧 E 的 technical 索引均为 7、15。D228 L27、28、44 与 FIRST228 L1193、1201、6060–6077、6204–6221、L7 分别还原了指针、实际键值及首时。下表逐笔以原类型、值摘要回开。

| 后件入口 | 旧窗 | 精确旧键 | 类型 | 值短 SHA |
| --- | --- | --- | --- | --- |
| T | T228.L28 | /source_ranges/CY.L23-26 | dict | 38d9bdc46119 |
| T | T228.L28 | /source_ranges/TIME_FLAGS.L13-18 | dict | 8dd5b29ccd1b |
| T | T228.L29 | /consumption_index/source_model/7 | str | 6046f3207ff1 |
| T | T228.L29 | /consumption_index/source_model/15 | str | a7ba6c871208 |
| E | E228.L28 | /source_ranges/CY.L23-26 | dict | 38d9bdc46119 |
| E | E228.L28 | /source_ranges/TIME_FLAGS.L13-18 | dict | 8dd5b29ccd1b |
| E | E228.L29 | /consumption_index/technical/7 | str | 6046f3207ff1 |
| E | E228.L29 | /consumption_index/technical/15 | str | a7ba6c871208 |
| D | D228.L27 | /source_ranges/CY.L23-26 | dict | 38d9bdc46119 |
| D | D228.L27 | /source_ranges/TIME_FLAGS.L13-18 | dict | 8dd5b29ccd1b |
| D | D228.L28 | /consumption_index/current_gate | str | 3715dd7d49b7 |
| D | D228.L28 | /consumption_index/current_gate_first_full | str | 9bc3fd80c2a5 |
| D | D228.L44 | /new_technical_first_original/document | str | 9bc3fd80c2a5 |
| D | D228.L44 | /new_technical_first_original/first_fields | str | 3715dd7d49b7 |
| D | D228.L44 | /new_technical_first_original/recorded_at | dict | 6dc10fb45935 |
| D | FIRST228.L1193 | /first_entry_source_index/context/15 | str | 6046f3207ff1 |
| D | FIRST228.L6060-6077 | /source_ranges/CY.L23-26 | dict | 38d9bdc46119 |
| D | FIRST228.L1201 | /first_entry_source_index/context/23 | str | a7ba6c871208 |
| D | FIRST228.L6204-6221 | /source_ranges/TIME_FLAGS.L13-18 | dict | 8dd5b29ccd1b |
| D | FIRST228.L7 | /first_recorded_at | str | a16d29e9518f |

同一 time 源的 CY L12 打开 DEBUG，L23–24 声明，L26 关闭。L30–32 独立选择定义区，L92–96 是实际修饰和换算体。FLAGS L13–18 只见 Debug 一支，L16–18 的 -DDEBUG、L19–21 的 -DRELEASE、L22–23 收尾和 L38–41 的 C 选项消费已逐组复切。T/E/D 各自保存同十二个源窗及限定句。首笔仍为 2026-12-21T01:08:35.453+08:00。C298 L165 与 C299 L276–318 的原条件满足。

R228-02 本席签闭。M229 L44 和 D229 L42 存十六份旧读取的完整 refs/remotes/origin/agent/MYOS2-LEAD-002 及固定提交 9f45df56fa73。逐条还原 M228 L26 的 ref、version 原字符串，两者原值短 SHA 均为 e8463757ddf3。M228 L28 的原范围与 L29 的实际消费对象和 READ228 /entries/i 逐件吻合。已比对旧作者原生十三段的文字摘要。当前读账及外部十二项也从其各自实际原件另行核对。

| 旧规则 | 相对路径 | Blob／原件 SHA | 实际物理窗 | 旧读账原行 | 实际返回序号 |
| --- | --- | --- | --- | --- | --- |
| RULE01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 / 199d80aca4e3 | OLD_RULE01.L1-610 | READ228.L9-17 | 35/40/45 |
| RULE02 | agent-workspace/README.md | 1deef3891013 / 3eacc59b473a | OLD_RULE02.L1-52 | READ228.L18-26 | 45/50 |
| RULE03 | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | OLD_RULE03.L1-63 | READ228.L27-35 | 50 |
| RULE04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | OLD_RULE04.L1-117 | READ228.L36-44 | 50 |
| RULE05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e / 87611ad53e68 | OLD_RULE05.L1-108 | READ228.L45-53 | 50 |
| RULE06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | a0156f00594d / 9fbdaf9a174b | OLD_RULE06.L1-41 | READ228.L54-62 | 50/55 |
| RULE07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 9a8b0d039cef / 3c4665950f27 | OLD_RULE07.L1-45 | READ228.L63-71 | 55 |
| RULE08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | OLD_RULE08.L1-79 | READ228.L72-80 | 55 |
| RULE09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 3b92828411e5 / 4170527390d2 | OLD_RULE09.L1-68 | READ228.L81-89 | 55 |
| RULE10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | ae8f04daa248 / e2f8e1ad062d | OLD_RULE10.L1-58 | READ228.L90-98 | 55 |
| RULE11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | c84b0e04c524 / 256e51a561a5 | OLD_RULE11.L1-65 | READ228.L99-107 | 55 |
| RULE12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | a66d24912f6f / 94610f2cbccc | OLD_RULE12.L1-68 | READ228.L108-116 | 55/60 |
| RULE13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 9ad1f8667620 / b48ecd092860 | OLD_RULE13.L1-140 | READ228.L117-125 | 60 |
| RULE14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 / 078c013e797e | OLD_RULE14.L1-59 | READ228.L126-134 | 60 |
| RULE15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 56dddd4d796d / 15df133f06ce | OLD_RULE15.L1-67 | READ228.L135-143 | 60/65 |
| RULE16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 968a986742bb / 5663f6a293fe | OLD_RULE16.L1-122 | READ228.L144-152 | 65 |

R228-03 本席签闭。M229 L45、T229 L34、E229 L35、D229 L43 均指向确切原键。M228 的六项原版本、窗口、消费索引及整行另从 L26、28、29、32 回取，区别 L18 的签名日、L39 的 G00 与 L47 的读账。T228 和 E228 分别回到各自原版本、标卡以及 source_model 或 technical 的索引 24–29。E228 L41 的原比较句已核回。旧作者确切比较时刻仍记 UNKNOWN_EXACT_ORIGINAL_AUTHOR_COMPARISON_TIME。

| 组与分支 | 固定 ref 和版本 | 原文件及行 | Blob | 整行 B/LF/CR/TAB | 含尾 SHA |
| --- | --- | --- | --- | --- | --- |
| flags TIME | refs/remotes/origin/time @ a039d9803ade | mykernel/scripts/options_flags.cmake L41 | 6019436417ad | 42/1/0/1 | cbbe2a0a6613 |
| flags DIRECT | refs/remotes/origin/master @ 265f8a5a04cd | mykernel/scripts/options_flags.cmake L41 | 6019436417ad | 42/1/0/1 | cbbe2a0a6613 |
| flags HIST | source-master:HEAD @ e8e60cd19540 | mykernel/scripts/options_flags.cmake L40 | 69f129d529fe | 29/1/0/1 | c507a180ec1d |
| panic TIME | refs/remotes/origin/time @ a039d9803ade | mykernel/debug/panic.c L79 | 2e9d5b195559 | 32/1/0/1 | fbc05cdd7f27 |
| panic DIRECT | refs/remotes/origin/master @ 265f8a5a04cd | mykernel/debug/panic.c L79 | 2e9d5b195559 | 32/1/0/1 | fbc05cdd7f27 |
| panic HIST | source-master:HEAD @ e8e60cd19540 | mykernel/debug/panic.c L79 | a66882bf491d | 36/1/0/1 | 274d8814828a |

| 实际比较人 | 归属 | 旗标（上海） | panic（上海） | 依据 |
| --- | --- | --- | --- | --- |
| 228 独审 | MYOS2-LEAD-002-CODEX-REVIEW-228 | 01:26:46.940 | 01:26:46.940 | I228 L191 原记一次复比 |
| 299 设计 | MYOS2-LEAD-002-CODEX-DESIGN-229 | 01:38:34.232 | 01:38:34.241 | C299 L380–383，原生返回 355 |
| 229 作者 | MYOS2-LEAD-002-CODEX-EXEC-89 | 01:53:57.637785 | 01:53:57.649569 | 已冻比较原证，两组各自时点，原生返回 258 |
| 229 独审 | MYOS2-LEAD-002-CODEX-REVIEW-229 | 02:20:33.955678 | 02:20:33.960172 | 本席分别读取三版本，两组各自在完成双向计数时取时 |

四组 current/historical 的整文件逐行结果各为 1/1/0/0，依次为当前自身、历史自身、历史行在当前、当前行在历史。两组 time 与直接 master 均同 Blob，历史 master 单独校定。两组原证身份、整行、含尾摘要、计数和实际时间分别验证。三项旧退回全部独签后，本席另签 D00-228 已闭。

## R229-01 的原件、实际影响和判闭条件

本席首次登记 CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01，签为本批新增开放文档。D229 L44 的 /new_technical_gap/related_prior_scope/common_evidence 和 FIRST229 L686 的 /related_prior_scope/common_evidence 都给出 C299.L817-824。D229 L26 与 FIRST229 L46450–46464 将用途写为“技术门新旧差异及实际调用前提”。两件原卡均可复切，引用窗口停在第 824 行。

| 实际字段 | 原件与行 | 原类型 | 值 SHA |
| --- | --- | --- | --- |
| /new_technical_gap/related_prior_scope/common_evidence | D L44 | str | fc63058e9797 |
| /source_ranges/C299.L817-824 | D L26 | dict | 327f5eaed76f |
| /source_ranges/C299.L817-824/uses/0 | D L26 | str | 99ca0a21741e |
| /related_prior_scope/common_evidence | FIRST229 L686 | str | fc63058e9797 |
| /source_ranges/C299.L817-824 | FIRST229 L46450 | dict | 327f5eaed76f |
| /source_ranges/C299.L817-824/uses/0 | FIRST229 L46462 | str | 99ca0a21741e |

C299 L817–821 分列交付物，L823 给元数据要求，L824 给实读和 G00 顺序。L825 明列 78 个既有原门、112/113 的七个邻门、新增门的先决条件，以及指定构建和同次调用三个接口及消费返回所需的原证。原窗口 2331/8/0/0、SHA 976f50f947e1；L825 为 634/1/0/0、SHA 8e251f3b2ed7；合取 L817–825 为 2965/9/0/0、SHA c45bf13bd5ae。D229 和 FIRST229 的 source_ranges 均无一窗包含 L825。D L45 的首笔字段 /fields/related_prior_scope 引到 FIRST229 L23–687，含 L686 的原字符串。T229 与 E229 的 C299.L817-826 另已涵盖 L825。

U229-01 的 78 个旧根、七个邻门、原权限字段和首时均可另从实物复开，该门继续技术待证。R229-01 只退回上述两份合同来源及用途。后继按原键分别还原 D229 与 FIRST229 的字符串、两张原标卡、用途及 D229 首笔投影，校旧卡的八行和 L825 真实语句，给新件自己的完整 ref、固定提交、物理窗、含尾摘要与有限命题。原首笔、首时、78 个受检根、七个邻门和待授权条件保留原值。待不同具名独审从两个原入口分别验证并签闭 R229-01，再另决 D00-229。

## 技术门首笔与历史原件

U229-01 由 MYOS2-LEAD-002-CODEX-EXEC-89 首登于 2026-12-21T02:05:11.210493+08:00。FIRST229 L2–22 的身份、时标、布尔阻断、权限、实际证据和重开条件逐键回查。L23–687 为邻门与旧根，L688–4987 为冻结双图及六样，随后保留原来源表。D229 L44 的二十个字段与首笔对应，L45 给首笔的字段投影。对全部 78 个旧技术根直接检索三个精确接口名为零。逐项读 KD112-GAP-05 至 08、TS113-GAP-06 至 08 和 U228-01。

新门限制指定构建的三项标量接口是否实际执行，以及直接 int 和两个 bool 是否由同次消费者使用。它需另获 Owner 授权，取得指定构建、链接或内联来源、同一时基上的按值实参、同次调用者及各返回消费点的非敏感原证。112 的构造及算术、113 的双字段、228 的五参时钟源换算继续各自待证。有界静态分析可继续。

I228 原件实际 116521 字节、780 行、文件 SHA 8c174a1b815b、Blob eca680a62594。AD228 L89–868 逐字嵌入，起始偏移为 3963 字节，原行加 88 即公开行。I228 L379–577 的 199 个六列原签共 28283 字节，SHA f73a1e97a9fe。前 195 项另对 D228 L47–241 和 AD227 的更早实际签词。I228 L780 与 AD228 L868 为原签。

| 批 | 原作者冻结数 | 具名审后数 | 作者冻结原行 | 逐项签词原窗 | 完整实签行 |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 | AD216.L311-473 | AD216.L477 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 | AD217.L300-466 | AD217.L470 |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 | AD218.L322-492 | AD218.L496 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 | AD219.L254-428 | AD219.L432 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 | AD220.L371-549 | AD220.L557 |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 | AD221.L373-554 | AD221.L562 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 | AD222.L405-588 | AD222.L738 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 | AD223.L407-592 | AD223.L747 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 | AD224.L425-612 | AD224.L790 |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 | AD225.L469-658 | AD225.L763 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226.L337 | AD226.L455-647 | AD226.L772 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227.L380 | AD227.L410-604 | AD227.L765 |
| 228 | 117/1/78/196 | 118/3/78/199 | D228.L389 | AD228.L467-665 | AD228.L868 |

恢复旧账时分别提取根键、原始类型和容器大小，每个子值从对应首件重算。55 个发布原件、78 个技术根、948 个根字段、448 个实际签名字段均对合。原角色 312 处，明确布尔／零／空项 730 处，旁证 106 处，父节点 2 处。U228-01 的 20 个根字段还与独立 FIRST228 原笔逐项对照。授权缺失、首时可知性和每个原启闭条件保留当时原值。

| 技术门 | 原件 @ 固定执行提交 | 原根键 | 含尾原窗与 SHA | 字段数 | D229 原索引 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 @ b1399c949365 | /evidence_boundaries/0 | OD174.L51-67 56456540ca82 | 10 | L247 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 @ b1399c949365 | /evidence_boundaries/1 | OD174.L68-82 4777fd42503f | 10 | L248 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 @ 3221fd6694e9 | /evidence_boundaries/0 | OD175.L527-546 f9ae19f9c959 | 11 | L249 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 @ 3221fd6694e9 | /evidence_boundaries/1 | OD175.L547-562 c29f337548a2 | 10 | L250 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 @ bebc77514916 | /evidence_boundaries/0 | OD176.L474-493 81d43d608ab2 | 10 | L251 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 @ bebc77514916 | /evidence_boundaries/1 | OD176.L494-508 3cbbccd83692 | 10 | L252 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 @ b96fa017a84c | /evidence_boundaries/0 | OD177.L841-875 1adf4dc58399 | 11 | L253 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 @ b96fa017a84c | /evidence_boundaries/1 | OD177.L876-898 9202cfcf5af9 | 11 | L254 |
| MyOS2:178:U178-01 | OD178 @ 44222d7c168a | /evidence_boundaries/0 | OD178.L472-506 588cf47ee207 | 12 | L255 |
| MyOS2:178:U178-02 | OD178 @ 44222d7c168a | /evidence_boundaries/1 | OD178.L507-540 a8b895ad6c59 | 12 | L256 |
| MyOS2:178:U178-03 | OD178 @ 44222d7c168a | /evidence_boundaries/2 | OD178.L541-569 8cabcfcb68b4 | 12 | L257 |
| MyOS2:178:U178-04 | OD178 @ 44222d7c168a | /evidence_boundaries/3 | OD178.L570-602 8660d3953c3f | 12 | L258 |
| MyOS2:179:U179-01 | OD179 @ 6ffe327fdab7 | /current_evidence_boundaries/0 | OD179.L733-773 b693c5f7f138 | 11 | L259 |
| MyOS2:179:U179-02 | OD179 @ 6ffe327fdab7 | /current_evidence_boundaries/1 | OD179.L774-814 731c3e534b2f | 11 | L260 |
| MyOS2:180:U180-01 | OD180 @ 341c0ed276d6 | /new_technical_items/0 | OD180.L507-545 697552d90a76 | 11 | L261 |
| MyOS2:180:U180-02 | OD180 @ 341c0ed276d6 | /new_technical_items/1 | OD180.L546-568 26e503ca2de4 | 11 | L262 |
| MyOS2:181:U181-01 | OD181 @ f604678d9ef1 | /new_technical_gaps/0 | OD181.L799-853 1ec50249dd4a | 12 | L263 |
| MyOS2:181:U181-02 | OD181 @ f604678d9ef1 | /new_technical_gaps/1 | OD181.L854-904 589d566503fe | 11 | L264 |
| MyOS2:182:U182-01 | OD182 @ 792c5000c8c5 | /new_technical_gaps/0 | OD182.L777-793 2b2c5cde6d76 | 11 | L265 |
| MyOS2:182:U182-02 | OD182 @ 792c5000c8c5 | /new_technical_gaps/1 | OD182.L794-809 111b38787c92 | 11 | L266 |
| MyOS2:183:U183-01 | OD183 @ e6afac9fce0a | /new_technical_gaps/0 | OD183.L736-754 416366a97e86 | 11 | L267 |
| MyOS2:183:U183-02 | OD183 @ e6afac9fce0a | /new_technical_gaps/1 | OD183.L755-770 f4db8f7a5d4a | 11 | L268 |
| MyOS2:184:U184-01 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/0 | OD184.L1088-1098 f067e1e05d03 | 11 | L269 |
| MyOS2:184:U184-02 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/1 | OD184.L1099-1109 ecd7329838b4 | 11 | L270 |
| MyOS2:184:U184-03 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/2 | OD184.L1110-1120 7955c3a7a7f2 | 11 | L271 |
| MyOS2:185:U185-01 | OD185 @ 3e453ef865ee | /new_technical_gaps/0 | OD185.L1869-1892 bcd81c7cf655 | 11 | L272 |
| MyOS2:185:U185-02 | OD185 @ 3e453ef865ee | /new_technical_gaps/1 | OD185.L1893-1908 3e5c74b88cf8 | 11 | L273 |
| MyOS2:186:U186-01 | OD186 @ a920ec4d1014 | /new_technical_gaps/0 | OD186.L3733-3748 559cc037ee23 | 11 | L274 |
| MyOS2:186:U186-02 | OD186 @ a920ec4d1014 | /new_technical_gaps/1 | OD186.L3749-3764 742018361e7a | 11 | L275 |
| MyOS2:186:U186-03 | OD186 @ a920ec4d1014 | /new_technical_gaps/2 | OD186.L3765-3781 deff99067b86 | 11 | L276 |
| MyOS2:187:U187-01 | OD187 @ c7ec472fb901 | /new_technical_gaps/0 | OD187.L908-923 171c4102cb71 | 11 | L277 |
| MyOS2:187:U187-02 | OD187 @ c7ec472fb901 | /new_technical_gaps/1 | OD187.L924-939 7017848c1caf | 11 | L278 |
| MyOS2:188:U188-01 | OD188 @ 40460128d004 | /new_technical_gaps/0 | OD188.L930-940 61798bf7a2ff | 11 | L279 |
| MyOS2:188:U188-02 | OD188 @ 40460128d004 | /new_technical_gaps/1 | OD188.L941-951 52a8c694e7f2 | 11 | L280 |
| MyOS2:189:U189-01 | OD189 @ e8a607809191 | /new_technical_gaps/0 | OD189.L2126-2160 7d91989865cc | 11 | L281 |
| MyOS2:189:U189-02 | OD189 @ e8a607809191 | /new_technical_gaps/1 | OD189.L2161-2189 1bdccdb849c3 | 11 | L282 |
| MyOS2:190:U190-01 | OD190 @ 06c13a4e7176 | /new_technical_gaps/0 | OD190.L913-928 cf4b5504dec9 | 11 | L283 |
| MyOS2:190:U190-02 | OD190 @ 06c13a4e7176 | /new_technical_gaps/1 | OD190.L929-943 e1e5e305c849 | 11 | L284 |
| MyOS2:191:U191-01 | OD191 @ bca848e9ff22 | /new_technical_gaps/0 | OD191.L1920-1936 b6d773508bb7 | 11 | L285 |
| MyOS2:191:U191-02 | OD191 @ bca848e9ff22 | /new_technical_gaps/1 | OD191.L1937-1951 a0a4c1a9adc5 | 11 | L286 |
| MyOS2:192:U192-01 | OD192 @ 5d728b2a17cd | /new_technical_gaps/0 | OD192.L3353-3399 61ecd11e0dca | 11 | L287 |
| MyOS2:192:U192-02 | OD192 @ 5d728b2a17cd | /new_technical_gaps/1 | OD192.L3400-3434 e9505acc85e7 | 11 | L288 |
| MyOS2:193:U193-01 | OD193 @ 6d5a42f56122 | /new_technical_gaps/0 | OD193.L266 a9a5c78a2bc6 | 11 | L289 |
| MyOS2:194:U194-01 | OD194 @ 1c334a46913b | /new_technical_gaps/0 | OD194.L315 68bcd3d05fbc | 11 | L290 |
| MyOS2:195:U195-01 | OD195 @ 5609a30d6b6b | /new_technical_gaps/0 | OD195.L233 3ac724bd08d8 | 11 | L291 |
| MyOS2:196:U196-01 | OD196 @ c1f4a50dcee0 | /new_technical_gaps/0 | OD196.L175 93e9c6b2e554 | 11 | L292 |
| MyOS2:197:U197-01 | OD197 @ cc6afad68774 | /new_technical_gaps/0 | OD197.L252 44a31fb5f001 | 12 | L293 |
| MyOS2:198:U198-01 | OD198 @ b726e21576be | /new_technical_gaps/0 | OD198.L418 9850985475bc | 14 | L294 |
| MyOS2:199:U199-01 | OD199 @ e0e958f2f59d | /new_technical_gaps/0 | OD199.L170 48c16976fc83 | 13 | L295 |
| MyOS2:200:U200-01 | OD200 @ 1e3cea1b4afd | /new_technical_gaps/0 | OD200.L166 cbcc3514c58f | 9 | L296 |
| MyOS2:201:U201-01 | OD201 @ 98129d5da5ed | /new_technical_gaps/0 | OD201.L174 c6c452515dd3 | 10 | L297 |
| MyOS2:202:U202-01 | OD202 @ 477102a8ac40 | /new_technical_gaps/0 | OD202.L148 871cf9a129ed | 9 | L298 |
| MyOS2:203:U203-01 | OD203 @ a057d8d960e4 | /new_technical_gaps/0 | OD203.L152 e3c29607255d | 11 | L299 |
| MyOS2:204:U204-01 | OD204 @ 37f4f7283f87 | /new_technical_gaps/0 | OD204.L158 84abf0e32ef0 | 12 | L300 |
| MyOS2:205:U205-01 | OD205 @ 8a36a195b4bd | /new_technical_gaps/0 | OD205.L167 e8652db29612 | 12 | L301 |
| MyOS2:206:U206-01 | OD206 @ f0a53e9be8cc | /new_technical_gaps/0 | OD206.L683 7e915d0869d8 | 12 | L302 |
| MyOS2:207:U207-01 | OD207 @ b95a7b943914 | /new_technical_gaps/0 | OD207.L1209-1328 8ed20b9ab9c6 | 10 | L303 |
| MyOS2:208:U208-01 | OD208 @ 00c3e397cfe8 | /history_records/129 | OD208.L5841 dfd7258f4f33 | 10 | L304 |
| MyOS2:209:U209-01 | OD209 @ c1aa06f3db5c | /new_technical_gaps/0 | OD209.L1210 3e8e152ad43e | 9 | L305 |
| MyOS2:210:U210-01 | OD210 @ 70ec23a6e021 | /new_technical_gaps/0 | OD210.L187 dc942d988a7c | 10 | L306 |
| MyOS2:211:U211-01 | OD211 @ 65bdd0f9361d | /new_technical_gap | OD211.L201 21e8c5561356 | 10 | L307 |
| MyOS2:212:U212-01 | OD212 @ 3c125777367a | /new_technical_gap | OD212.L505 619b032fd771 | 11 | L308 |
| MyOS2:213:U213-01 | OD213 @ ec37b2660cd3 | /new_technical_gap | OD213.L1976 3bf4e4068767 | 10 | L309 |
| MyOS2:214:U214-01 | OD214 @ ab5082b86f47 | /new_technical_gap/gates | OD214.L3200 7c7ff8eb5892 | 10 | L310 |
| MyOS2:215:U215-01 | D215 @ db74f81d30f9 | /new_technical_gap/gate | D215.L4917 694ff0864d25 | 10 | L311 |
| MyOS2:216:U216-01 | D216 @ d4b4805b5cd6 | /new_technical_gap | D216.L3735 f5251389869a | 11 | L312 |
| MyOS2:217:U217-01 | D217 @ aac6ed240413 | /new_technical_gap | D217.L117 7bfa733e546e | 14 | L313 |
| MyOS2:218:U218-01 | D218 @ de0a3519c60a | /new_technical_gap | D218.L461 4f0134a95f8c | 15 | L314 |
| MyOS2:219:U219-01 | D219 @ 10f03c00a907 | /new_technical_gap | D219.L469 c4fbd28055fc | 15 | L315 |
| MyOS2:220:U220-01 | D220 @ b66fb134d84a | /new_technical_gap | D220.L118 1f37f2fb67bd | 15 | L316 |
| MyOS2:221:U221-01 | D221 @ 9810123f7254 | /new_technical_gap | D221.L302 f2f9f8742b97 | 20 | L317 |
| MyOS2:222:U222-01 | D222 @ bff88e261b48 | /new_technical_gap | D222.L367 83d85f2133a7 | 20 | L318 |
| MyOS2:223:U223-01 | D223 @ f87b6085b1a0 | /new_technical_gap | D223.L395 7aa15f6b03a5 | 22 | L319 |
| MyOS2:224:U224-01 | D224 @ 1031eea0aeac | /new_technical_gap | D224.L416 6e3d503a5491 | 22 | L320 |
| MyOS2:225:U225-01 | D225 @ edd14796a535 | /new_technical_gap | D225.L40 f7ae2f8afa7d | 22 | L321 |
| MyOS2:226:U226-01 | D226 @ 24f58445072b | /new_technical_gap | D226.L43 bc1f93b071ab | 22 | L322 |
| MyOS2:227:U227-01 | D227 @ 4e2486c25b41 | /new_technical_gap | D227.L41 5a277a45ec9c | 20 | L323 |
| MyOS2:228:U228-01 | D228 @ 653a77340578 | /new_technical_gap | D228.L43 b6be043c02b3 | 20 | L324 |

技术首件的仓库路径、Git Blob 和实签字段数列在下表。按行回取相应原件的键，D229 L325–380 附完整有类型签名及先前消费。历史署名保持当时值。

| 原件 | 固定执行提交 | 仓库相对路径 | Git Blob | 实签字段数 |
| --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | c81b9a45724b | 5 |
| OD175 | 3221fd6694e9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | a66a6c581707 | 6 |
| OD176 | bebc77514916 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | 77c1375c5c4a | 6 |
| OD177 | b96fa017a84c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | 49c4f06742a6 | 6 |
| OD178 | 44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | c55110b0bba0 | 6 |
| OD179 | 6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 0366cee79d7c | 9 |
| OD180 | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | 441fb44a45b7 | 9 |
| OD181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | 3dc3a8a1770b | 9 |
| OD182 | 792c5000c8c5 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | e4507e5d6c53 | 9 |
| OD183 | e6afac9fce0a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e9a32ec83af6 | 9 |
| OD184 | 2c5f2b3a0c4c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | 54639bb4ce70 | 9 |
| OD185 | 3e453ef865ee | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | b0868cf01fcd | 9 |
| OD186 | a920ec4d1014 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | 56094b21993c | 9 |
| OD187 | c7ec472fb901 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | 9e1ff679245e | 9 |
| OD188 | 40460128d004 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | a7234c53395b | 9 |
| OD189 | e8a607809191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | cbf9e9cb4833 | 9 |
| OD190 | 06c13a4e7176 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | d96df92b3c61 | 9 |
| OD191 | bca848e9ff22 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | d4d815625f1d | 9 |
| OD192 | 5d728b2a17cd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | 58841c9fb573 | 9 |
| OD193 | 6d5a42f56122 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | f88a0a4333ba | 9 |
| OD194 | 1c334a46913b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | f7244bcd63b3 | 9 |
| OD195 | 5609a30d6b6b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | cf9118a9a75f | 9 |
| OD196 | c1f4a50dcee0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 6a73a3eb70f8 | 9 |
| OD197 | cc6afad68774 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | 76c29ce79ada | 9 |
| OD198 | b726e21576be | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | 2e987252e037 | 9 |
| OD199 | e0e958f2f59d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | 7ec8b1f35322 | 9 |
| OD200 | 1e3cea1b4afd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | beebd5fe6c80 | 9 |
| OD201 | 98129d5da5ed | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | 3275c3664b30 | 9 |
| OD202 | 477102a8ac40 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | 92c677039d6b | 9 |
| OD203 | a057d8d960e4 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | c5be26050255 | 9 |
| OD204 | 37f4f7283f87 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 0c80e8b70623 | 9 |
| OD205 | 8a36a195b4bd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 5c86e7df9055 | 9 |
| OD206 | f0a53e9be8cc | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 82d096df3a93 | 9 |
| OD207 | b95a7b943914 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 52d13a9cc2a1 | 9 |
| OD208 | 00c3e397cfe8 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | b57b7087955b | 9 |
| OD209 | c1aa06f3db5c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | 688599f4a9fc | 9 |
| OD210 | 70ec23a6e021 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | e92eca9bbbae | 9 |
| OD211 | 65bdd0f9361d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | d9c39d4bd39f | 9 |
| OD212 | 3c125777367a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | 929aa725b8da | 9 |
| OD213 | ec37b2660cd3 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | 9353dd80a875 | 9 |
| OD214 | ab5082b86f47 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | 44c196272970 | 9 |
| D215 | db74f81d30f9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | a7db623e07f0 | 9 |
| D216 | d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | cbb2c3667c7d | 9 |
| D217 | aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 | 10 |
| D218 | de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | 34dcb3a025d1 | 10 |
| D219 | 10f03c00a907 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 299336a5d1dc | 9 |
| D220 | b66fb134d84a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | 43586e51f037 | 9 |
| D221 | 9810123f7254 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 1e92fd7efea2 | 10 |
| D222 | bff88e261b48 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | 6162a2c185ce | 10 |
| D223 | f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml | 62bc7bbd29f8 | 10 |
| D224 | 1031eea0aeac | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml | 03eb91bfa6d5 | 1 |
| D225 | edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml | 44f958b07364 | 2 |
| D226 | 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml | bd9fe22ce6c9 | 2 |
| D227 | 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml | aea4ec745128 | 2 |
| D228 | 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml | 3dd9c3427c38 | 2 |

| 历史图阶段 | A 真实原窗 | B 真实原窗 | 每图全量 | 每图三样 |
| --- | --- | --- | --- | --- |
| original_223 | A223.L46-127 | B223.L57-146 | 72/32/40/32 | 27/12/15/12 |
| correction_224_of_223 | A224.L130-154 | B224.L154-172 | 72/32/40/32 | 27/12/15/12 |
| original_224 | A224.L48-129 | B224.L58-147 | 72/36/36/36 | 27/13/14/13 |
| original_225 | A225.L44-123 | B225.L44-133 | 72/30/42/30 | 27/11/16/11 |
| original_226 | A226.L50-151 | B226.L52-161 | 90/54/36/54 | 30/19/11/19 |
| original_227 | A227.L188 | B227.L34 | 120/54/66/81 | 45/25/20/44 |
| original_228 | A228.L33 | B228.L33 | 80/61/19/61 | 30/23/7/23 |

224 对 223 的修正从每图 16 个实际原格合入。226、227、228 冻结样本另以各自 A 原格和 B 实箭头回查 60、90、60 个坐标。228 两图的完整八案与 V02/V03/V06 三样分别重计，保持 80/61/19/61 与 30/23/7/23。

## 本席逐项签词

六列依次给限定 ID、本席本次签词、前序归属、I228 原行与 AD228 物理行、D229 冻结行、本次核对出处。前签摘要取 I228 的实际原行。“本次签闭”只用于本席已从旧原件复核的三个 R228 文档项。

| 限定 ID | 本次签词 | 前签／来源 | I228 / AD228 | D229 | 实际证据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 379 / 467 | 47 | I228 L379 六列原签 e5d3ccca4fff |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 380 / 468 | 48 | I228 L380 六列原签 e089ae60b9b5 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 381 / 469 | 49 | I228 L381 六列原签 8780be009221 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 382 / 470 | 50 | I228 L382 六列原签 5b1319f1130c |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 383 / 471 | 51 | I228 L383 六列原签 9e235e9f3a68 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 384 / 472 | 52 | I228 L384 六列原签 a2b275cb21a4 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 385 / 473 | 53 | I228 L385 六列原签 c31e4732b151 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 386 / 474 | 54 | I228 L386 六列原签 fc13fa7ed120 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 387 / 475 | 55 | I228 L387 六列原签 1c665f08eb4a |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 388 / 476 | 56 | I228 L388 六列原签 50c25df417e9 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 389 / 477 | 57 | I228 L389 六列原签 6931cc2f3626 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 390 / 478 | 58 | I228 L390 六列原签 be9b3976f622 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 391 / 479 | 59 | I228 L391 六列原签 99358336fc0b |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 392 / 480 | 60 | I228 L392 六列原签 f4066f423f4e |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 393 / 481 | 61 | I228 L393 六列原签 bf4cb5ab29ac |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 394 / 482 | 62 | I228 L394 六列原签 498a939ff80e |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 395 / 483 | 63 | I228 L395 六列原签 40984b438106 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 396 / 484 | 64 | I228 L396 六列原签 09f4145337d8 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 397 / 485 | 65 | I228 L397 六列原签 f7a9de44bf5a |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 398 / 486 | 66 | I228 L398 六列原签 dd578f234983 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 399 / 487 | 67 | I228 L399 六列原签 3b4f4c850c2d |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 400 / 488 | 68 | I228 L400 六列原签 a057c07b18f2 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 401 / 489 | 69 | I228 L401 六列原签 33e95dd113f2 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 402 / 490 | 70 | I228 L402 六列原签 7c285c142c5c |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 403 / 491 | 71 | I228 L403 六列原签 0655117b4685 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 404 / 492 | 72 | I228 L404 六列原签 399243cab945 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 405 / 493 | 73 | I228 L405 六列原签 90ac11ee44ff |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 406 / 494 | 74 | I228 L406 六列原签 ef2f1b44402f |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 407 / 495 | 75 | I228 L407 六列原签 43db80fa370f |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 408 / 496 | 76 | I228 L408 六列原签 dcb239733e1a |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 409 / 497 | 77 | I228 L409 六列原签 5ebf74e6e7ad |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 410 / 498 | 78 | I228 L410 六列原签 42fb6f738bbc |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 411 / 499 | 79 | I228 L411 六列原签 c5570e126b8d |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 412 / 500 | 80 | I228 L412 六列原签 796d383f13cc |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 413 / 501 | 81 | I228 L413 六列原签 e7ba8b2452a7 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 414 / 502 | 82 | I228 L414 六列原签 8b593d3d17ea |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 415 / 503 | 83 | I228 L415 六列原签 5a7d3be79472 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 416 / 504 | 84 | I228 L416 六列原签 84928c0c8704 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 417 / 505 | 85 | I228 L417 六列原签 9dbc62489ffb |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 418 / 506 | 86 | I228 L418 六列原签 adb03829a2df |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 419 / 507 | 87 | I228 L419 六列原签 55fa3d83fe6a |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 420 / 508 | 88 | I228 L420 六列原签 178275aa2817 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 421 / 509 | 89 | I228 L421 六列原签 ae7e8715de42 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 422 / 510 | 90 | I228 L422 六列原签 b1889205fd6c |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 423 / 511 | 91 | I228 L423 六列原签 cdca9153451a |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 424 / 512 | 92 | I228 L424 六列原签 1c16f62a876f |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 425 / 513 | 93 | I228 L425 六列原签 a76d4b0cdd60 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 426 / 514 | 94 | I228 L426 六列原签 fa75247f2958 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 427 / 515 | 95 | I228 L427 六列原签 bde118989cec |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 428 / 516 | 96 | I228 L428 六列原签 873b97779a51 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 429 / 517 | 97 | I228 L429 六列原签 0a1ab352b8f4 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 430 / 518 | 98 | I228 L430 六列原签 8cb48a893f30 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 431 / 519 | 99 | I228 L431 六列原签 2072be36b969 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 432 / 520 | 100 | I228 L432 六列原签 ea40ac0d1242 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 433 / 521 | 101 | I228 L433 六列原签 7a94a38fe901 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 434 / 522 | 102 | I228 L434 六列原签 bf53be2586ef |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 435 / 523 | 103 | I228 L435 六列原签 e41b6aebbef9 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 436 / 524 | 104 | I228 L436 六列原签 d48bd60087b6 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 437 / 525 | 105 | I228 L437 六列原签 0cfbe7684deb |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 438 / 526 | 106 | I228 L438 六列原签 3db1f73bb76b |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 439 / 527 | 107 | I228 L439 六列原签 abcabf2ff426 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 440 / 528 | 108 | I228 L440 六列原签 d6020685ab47 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 441 / 529 | 109 | I228 L441 六列原签 e7932844dada |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 442 / 530 | 110 | I228 L442 六列原签 3c0019d07b25 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 443 / 531 | 111 | I228 L443 六列原签 44f0431a4bdf |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 444 / 532 | 112 | I228 L444 六列原签 1760d5da3667 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 445 / 533 | 113 | I228 L445 六列原签 a13d2bc7a300 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 446 / 534 | 114 | I228 L446 六列原签 13fbec19a147 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 447 / 535 | 115 | I228 L447 六列原签 bfeca1c7cb7c |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 448 / 536 | 116 | I228 L448 六列原签 ca453ab1192b |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 449 / 537 | 117 | I228 L449 六列原签 7a354ace7a8c |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 450 / 538 | 118 | I228 L450 六列原签 958c94cd7cc9 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 451 / 539 | 119 | I228 L451 六列原签 87be297d5642 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 452 / 540 | 120 | I228 L452 六列原签 7ea693d70408 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 453 / 541 | 121 | I228 L453 六列原签 1d7ca26ad3e2 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 454 / 542 | 122 | I228 L454 六列原签 6f943100c5cf |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 455 / 543 | 123 | I228 L455 六列原签 7e00bdea723c |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 456 / 544 | 124 | I228 L456 六列原签 412c212d0ab2 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 457 / 545 | 125 | I228 L457 六列原签 805725d5640b |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 458 / 546 | 126 | I228 L458 六列原签 f5fa35287d6a |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 459 / 547 | 127 | I228 L459 六列原签 9af2f66d31f2 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 460 / 548 | 128 | I228 L460 六列原签 a61317f934a4 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 461 / 549 | 129 | I228 L461 六列原签 8c19e7a02675 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 462 / 550 | 130 | I228 L462 六列原签 b95db66626e0 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 463 / 551 | 131 | I228 L463 六列原签 72fcfd522b13 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 464 / 552 | 132 | I228 L464 六列原签 8478a2b3baf0 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 465 / 553 | 133 | I228 L465 六列原签 28e60b07638b |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 466 / 554 | 134 | I228 L466 六列原签 4e6a1bd32556 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 467 / 555 | 135 | I228 L467 六列原签 3f81a66f7ff0 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 468 / 556 | 136 | I228 L468 六列原签 7e1d055eacbd |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 469 / 557 | 137 | I228 L469 六列原签 bb1225b0cbe2 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 470 / 558 | 138 | I228 L470 六列原签 d6c90516b9f3 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 471 / 559 | 139 | I228 L471 六列原签 d9c346c1d5bf |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 472 / 560 | 140 | I228 L472 六列原签 2b8db268822c |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 473 / 561 | 141 | I228 L473 六列原签 1f01be693827 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 474 / 562 | 142 | I228 L474 六列原签 b50f96fd0b41 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 475 / 563 | 143 | I228 L475 六列原签 2739b12635c5 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 476 / 564 | 144 | I228 L476 六列原签 cf9adbbdebff |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 477 / 565 | 145 | I228 L477 六列原签 8a15c7a08d49 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 478 / 566 | 146 | I228 L478 六列原签 3c4580a9df7a |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 479 / 567 | 147 | I228 L479 六列原签 6080cd6d87d5 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 480 / 568 | 148 | I228 L480 六列原签 71538c2fd254 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 481 / 569 | 149 | I228 L481 六列原签 c69789114b21 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 482 / 570 | 150 | I228 L482 六列原签 981dabf3c73d |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 483 / 571 | 151 | I228 L483 六列原签 0625668136f7 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 484 / 572 | 152 | I228 L484 六列原签 e8ed12beddf6 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 485 / 573 | 153 | I228 L485 六列原签 986f3dcd655d |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 486 / 574 | 154 | I228 L486 六列原签 8e71be93a533 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 487 / 575 | 155 | I228 L487 六列原签 5399f0cda0df |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 488 / 576 | 156 | I228 L488 六列原签 eed23c72b8da |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 489 / 577 | 157 | I228 L489 六列原签 043608dbed19 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 490 / 578 | 158 | I228 L490 六列原签 055812f558bc |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 491 / 579 | 159 | I228 L491 六列原签 9e4e9fc20adf |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 492 / 580 | 160 | I228 L492 六列原签 56075f7b6fbd |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 493 / 581 | 161 | I228 L493 六列原签 8f4e60690645 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 494 / 582 | 162 | I228 L494 六列原签 3036b0435ac5 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 495 / 583 | 163 | I228 L495 六列原签 a96a70b91f2b |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 496 / 584 | 164 | I228 L496 六列原签 d7a62f06410a |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 497 / 585 | 165 | I228 L497 六列原签 677687c9d0dc |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 498 / 586 | 166 | I228 L498 六列原签 ae7e23806148 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 499 / 587 | 167 | I228 L499 六列原签 54d51fda7ddf |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 500 / 588 | 168 | I228 L500 六列原签 485c84d251ba |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 501 / 589 | 169 | I228 L501 六列原签 6cb3e4fd6044 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 502 / 590 | 170 | I228 L502 六列原签 e92f63b1b112 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 503 / 591 | 171 | I228 L503 六列原签 9cf82e9ce1b2 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 504 / 592 | 172 | I228 L504 六列原签 a3dafe1f164b |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 505 / 593 | 173 | I228 L505 六列原签 45f1d2850d76 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 506 / 594 | 174 | I228 L506 六列原签 a6f94e2ef503 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 507 / 595 | 175 | I228 L507 六列原签 1910fc50634e |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 508 / 596 | 176 | I228 L508 六列原签 3fe51400a837 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 509 / 597 | 177 | I228 L509 六列原签 b93b89976e9d |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 510 / 598 | 178 | I228 L510 六列原签 c6c972d9e43c |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 511 / 599 | 179 | I228 L511 六列原签 6fad5a41bf29 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 512 / 600 | 180 | I228 L512 六列原签 56362a36b091 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 513 / 601 | 181 | I228 L513 六列原签 9e49243749d6 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 514 / 602 | 182 | I228 L514 六列原签 d52c149896a0 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 515 / 603 | 183 | I228 L515 六列原签 1d25a85e134f |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 516 / 604 | 184 | I228 L516 六列原签 88e79c91e28f |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 517 / 605 | 185 | I228 L517 六列原签 abe47258fc00 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 518 / 606 | 186 | I228 L518 六列原签 7243a8161d7c |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 519 / 607 | 187 | I228 L519 六列原签 4164156df59f |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 520 / 608 | 188 | I228 L520 六列原签 0e90524e5d8a |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 521 / 609 | 189 | I228 L521 六列原签 7eb37029d0dd |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 522 / 610 | 190 | I228 L522 六列原签 ac7f627ba166 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 523 / 611 | 191 | I228 L523 六列原签 d30eac612046 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 524 / 612 | 192 | I228 L524 六列原签 4ef769f76225 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 525 / 613 | 193 | I228 L525 六列原签 b6e5695846c4 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 526 / 614 | 194 | I228 L526 六列原签 2d9aaff7b29f |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 527 / 615 | 195 | I228 L527 六列原签 68c2eb18a521 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 528 / 616 | 196 | I228 L528 六列原签 fb832cfc8f83 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 529 / 617 | 197 | I228 L529 六列原签 b9693ba17c9f |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 530 / 618 | 198 | I228 L530 六列原签 f301f40dec51 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 531 / 619 | 199 | I228 L531 六列原签 4b4954752f98 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 532 / 620 | 200 | I228 L532 六列原签 4b8b74004fdb |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 533 / 621 | 201 | I228 L533 六列原签 a84ddcf40bb9 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 534 / 622 | 202 | I228 L534 六列原签 ec6eb68c460a |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 535 / 623 | 203 | I228 L535 六列原签 2037fd2ebdf7 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 536 / 624 | 204 | I228 L536 六列原签 7338c0450d97 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 537 / 625 | 205 | I228 L537 六列原签 96e1b7ac1ce3 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 538 / 626 | 206 | I228 L538 六列原签 96f7697af13d |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 539 / 627 | 207 | I228 L539 六列原签 e2187fa37c60 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 540 / 628 | 208 | I228 L540 六列原签 c6725f083609 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 541 / 629 | 209 | I228 L541 六列原签 e3db50a90b71 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 542 / 630 | 210 | I228 L542 六列原签 c6b6f457f6cc |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 543 / 631 | 211 | I228 L543 六列原签 a4a3cbd90226 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 544 / 632 | 212 | I228 L544 六列原签 15cb7b8f29fc |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 545 / 633 | 213 | I228 L545 六列原签 433cfc4f427e |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 546 / 634 | 214 | I228 L546 六列原签 0aa06ac01327 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 547 / 635 | 215 | I228 L547 六列原签 d09552478a49 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 548 / 636 | 216 | I228 L548 六列原签 2949ffdd397a |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 549 / 637 | 217 | I228 L549 六列原签 6862b53149ab |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 550 / 638 | 218 | I228 L550 六列原签 16030c42168a |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 551 / 639 | 219 | I228 L551 六列原签 1ccce25f5b4b |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 552 / 640 | 220 | I228 L552 六列原签 13c734c5ab57 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 553 / 641 | 221 | I228 L553 六列原签 79f225f80c23 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 554 / 642 | 222 | I228 L554 六列原签 7b4f59237d84 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 555 / 643 | 223 | I228 L555 六列原签 0d7fdc582e00 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 556 / 644 | 224 | I228 L556 六列原签 0c3e55307fae |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 557 / 645 | 225 | I228 L557 六列原签 a63b033c101d |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 558 / 646 | 226 | I228 L558 六列原签 d70cce3ad2a4 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 559 / 647 | 227 | I228 L559 六列原签 4469f7cc171a |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 560 / 648 | 228 | I228 L560 六列原签 fde59e6ced0b |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 561 / 649 | 229 | I228 L561 六列原签 4768e91ba884 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 562 / 650 | 230 | I228 L562 六列原签 bd7391391a94 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 563 / 651 | 231 | I228 L563 六列原签 b28043b16b5d |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 564 / 652 | 232 | I228 L564 六列原签 8a99e3341796 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 565 / 653 | 233 | I228 L565 六列原签 53fe9a884bd9 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 566 / 654 | 234 | I228 L566 六列原签 85bd90189766 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 567 / 655 | 235 | I228 L567 六列原签 b3332ebc9688 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 568 / 656 | 236 | I228 L568 六列原签 b3330638a820 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 569 / 657 | 237 | I228 L569 六列原签 b42361a71488 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | 570 / 658 | 238 | I228 L570 六列原签 c8ff377e38d8 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | 571 / 659 | 239 | I228 L571 六列原签 a93e49745c6f |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | 572 / 660 | 240 | I228 L572 六列原签 6323910627f3 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 本次签闭 | 573 / 661 | 241 | I228 L573 六列原签 c96a51bb4cc2 |
| MyOS2:228:U228-01 | 维持技术待证 | 本批新增技术待证 | 574 / 662 | 242 | I228 L574 六列原签 768e59f0fcca |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 本次签闭 | 本批新增开放文档 | 575 / 663 | 243 | T229 L33、E229 L34、D229 L41 与 FIRST228 旧守卫及构建条件 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 本次签闭 | 本批新增开放文档 | 576 / 664 | 244 | M229 L44、D229 L42 与 READ228 十六个独立入口 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 本次签闭 | 本批新增开放文档 | 577 / 665 | 245 | M229 L45、T229 L34、E229 L35、D229 L43 与本席两组时标 |
| MyOS2:229:U229-01 | 本批新增技术待证 | 作者首登 | — | 44 | FIRST229 L7 签时、L15–22 权限与同次消费、冻结六样 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 本批新增开放文档 | 本席首登 | — | 本审 | D229 L26、44–45 与 FIRST229 L686、46450–46464，合同实证在 C299 L825 |

D00-228 单独签闭。D00-229 开放项为 R229-01。228 独审后实账 118/3/78/199，229 作者冻结 118/3/79/200，本席审后 121/1/79/201。

## 固定来源与本席阅读证据

| 源键 | 仓库内路径或冻结逻辑名 | 固定 ref／版本 | Git Blob | 原件 SHA |
| --- | --- | --- | --- | --- |
| C299 | agent-workspace/lead/MYOS2-LEAD-002/299-kernel-ktime-order-predicates-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 4d2bfcf3f76b | dcd229f9b021 |
| AD228 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 06d5971f2012 | 72cf842b7267 |
| K228 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-clocksource-conversion-span228-reviewed-ktime-order-predicates229.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 2407204d9b3f | 6b566b5030f1 |
| C298 | agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | 01c7ebe70da3 | b299d7fd79da |
| AD227 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | be16a45c9bb1 | 523d7c2a97a5 |
| M228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/MANIFEST.md | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | da4b288406fc | 4fe3b8ad454f |
| T228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span.md | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | 416391d4cd41 | d619a257a661 |
| E228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/evidence.md | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | 601339bb3d28 | 7b18b7bdb524 |
| D228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | 3dd9c3427c38 | f63fa756cd49 |
| A228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | a5f1fdca3e7f | 55bf8f229af5 |
| B228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | 40adea97009d | 0b7ed8795478 |
| K | mykernel/time/ktime/ktime.h | refs/remotes/origin/time @ a039d9803ade | 50c944e85fc6 | cecd8c2ee302 |
| TYPE_HDR | mykernel/time/time_types.h | refs/remotes/origin/time @ a039d9803ade | 316869910f3a | 5b409828c131 |
| TYPEDEF | mykernel/time/time_type_declaration.h | refs/remotes/origin/time @ a039d9803ade | 6e3f96d148ec | a55c2dc0e0c2 |
| KINT | mykernel/include/linux/kernel/asm-generic/int-ll64.h | refs/remotes/origin/time @ a039d9803ade | 101d49bbd30f | e169e4f1c4f8 |
| INT | mykernel/include/uapi/asm-generic/int-ll64.h | refs/remotes/origin/time @ a039d9803ade | 14802a5ae5f4 | 99eec9bd74a3 |
| BOOL | mykernel/include/linux/kernel/types.h | refs/remotes/origin/time @ a039d9803ade | ef531baa8317 | 455ddf978d1c |
| BND | mykernel/time/misc/time_misc_const.h | refs/remotes/origin/time @ a039d9803ade | e2ef38fa45bf | 3b44ec814b9b |
| KUNIT | mykernel/time/ktime/ktime.c | refs/remotes/origin/time @ a039d9803ade | 41797f150f15 | 43b3fae52d03 |
| OPT | mykernel/include/linux/compiler/myos_debug_option.h | refs/remotes/origin/time @ a039d9803ade | bae21b81b371 | e2ec4a998830 |
| FLAGS | mykernel/scripts/options_flags.cmake | refs/remotes/origin/time @ a039d9803ade | 6019436417ad | 67d64e8ae02f |
| CY | mykernel/time/clocksource/clocksource.h | refs/remotes/origin/time @ a039d9803ade | 1f12101ef2d1 | 5d91b8b4efb1 |
| C112 | agent-workspace/lead/MYOS2-LEAD-002/160-user-ktime-deadline-arithmetic-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | 6147a1ec69d2 | 9992e1dc2654 |
| C113 | agent-workspace/lead/MYOS2-LEAD-002/161-user-timespec-abi-boundaries-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | db2c87c3330a | 6e36b4614bcf |
| D112 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-ktime-deadline-arithmetic-112/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | c26c25c676cf | 9fbe4eee95ac |
| D113 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timespec-abi-boundaries-113/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | 8f4888a060b9 | 1f07810333ea |
| TIME_FLAGS | mykernel/scripts/options_flags.cmake | refs/remotes/origin/time @ a039d9803ade | 6019436417ad | 67d64e8ae02f |
| DIRECT_FLAGS | mykernel/scripts/options_flags.cmake | refs/remotes/origin/master @ 265f8a5a04cd | 6019436417ad | 67d64e8ae02f |
| HIST_FLAGS | mykernel/scripts/options_flags.cmake | source-master:HEAD @ e8e60cd19540 | 69f129d529fe | fb42dce04a4a |
| TIME_PANIC | mykernel/debug/panic.c | refs/remotes/origin/time @ a039d9803ade | 2e9d5b195559 | 08104a5fa836 |
| DIRECT_PANIC | mykernel/debug/panic.c | refs/remotes/origin/master @ 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 |
| HIST_PANIC | mykernel/debug/panic.c | source-master:HEAD @ e8e60cd19540 | a66882bf491d | 45f2862ffa29 |
| CONV | agent-workspace/conventions.md | refs/remotes/origin/master @ 265f8a5a04cd | ca21465d1319 | 78cf52c177ed |
| G00 | 第229批作者首次 G00 verified.json | 第229批作者首次 G00 | 42955da49ff5 | a329fa2ddb13 |
| DISPATCH | 第229批实际作者绑定 author.json | 第229批实际作者绑定 | a69e947f0a56 | 365f898f601e |
| READ | 第229批本人实际读账 read-ledger.json | 第229批本人实际读账 | 057f39308772 | 2bb43a0cbdb8 |
| READ228 | 第228批作者实际读账 read-ledger.json | 第228批作者实际读账 | 39d3c2fb4adc | dea318774c0e |
| CANARY | 第229批旗标与 panic 冻结比较原证 canary-comparison.json | 第229批旗标与 panic 冻结比较原证 | d38b17131ca0 | 80f2b47dd01b |
| OWNER | Owner 十批原令与后决 owner-resume.json | Owner 十批原令与后决 | b727cfe64f9c | 7dbd69b39837 |
| FIRST228 | U228-first-record.json | 第228批独立首笔 | 0fc9d70a8bc0 | 9619a6a2ee68 |
| FIRST229 | U229-first-record.json | 第229批独立首笔 | 586fbe7291e5 | 2ee86b6d5b7f |

工作令第 31 条、正式 MA 1.1-r10.359 全文和接收配套、Mne 适用段依本席 28 项读账逐段确认。十三段的独立末次确认在原生序号 109。合同、采纳含独审全文及同轮检查点另从已发表 4ebd588472de 取回。下表以本人原生工具返回序号定位。

| 来源 | 完整实读的行段与原生序号 |
| --- | --- |
| C299 | L1–209（132）、L210–405（137）、L406–654（142）、L655–883（147） |
| AD228 | L1–352（152）、L353–687（157）、L688–868（162） |
| K228 | L1–188（181） |

| 序号 | 本人冻结读取条目 | 物理行 | 含尾窗 SHA | 确认的本人返回序号 |
| --- | --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 1/610 | 199d80aca4e3 | 44,49,54 |
| 2 | agent-workspace/README.md | 1/52 | 3eacc59b473a | 54,59 |
| 3 | agent-workspace/conventions.md | 1/63 | 78cf52c177ed | 59 |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 1/117 | 3a38f239f4a8 | 59 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 1/108 | 87611ad53e68 | 59 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 1/41 | 9fbdaf9a174b | 59,64 |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 1/45 | 3c4665950f27 | 64 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 1/79 | a60f26834a71 | 64 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 1/68 | 4170527390d2 | 64 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 1/58 | e2f8e1ad062d | 64 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 1/65 | 256e51a561a5 | 64 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 1/68 | 94610f2cbccc | 64,69 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 1/140 | b48ecd092860 | 69 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 1/59 | 078c013e797e | 69 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 1/67 | 15df133f06ce | 69,74 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 1/122 | 5663f6a293fe | 74 |
| 17 | 正式 MA／Mne 配套第 17 项 | 1/17 | 747381e11a89 | 74 |
| 18 | 正式 MA／Mne 配套第 18 项 | 1/35 | d93ef66c34dc | 74,79 |
| 19 | 正式 MA／Mne 配套第 19 项 | 1/33 | 2895ff5b585b | 79 |
| 20 | 正式 MA／Mne 配套第 20 项 | 1/49 | b6f90a7ded46 | 79 |
| 21 | 正式 MA／Mne 配套第 21 项 | 1/94 | d028276fd654 | 79,84 |
| 22 | 正式 MA／Mne 配套第 22 项 | 1/44 | 6470d9888f7e | 84 |
| 23 | 正式 MA／Mne 配套第 23 项 | 1/86 | 27c9c8ae49f3 | 84 |
| 24 | 正式 MA／Mne 配套第 24 项 | 186/205 | 2bdde7d5727a | 84 |
| 25 | 正式 MA／Mne 配套第 25 项 | 445/595 | cac638b16b60 | 84,89 |
| 26 | 正式 MA／Mne 配套第 26 项 | 1/19 | 2022395d8ee4 | 89 |
| 27 | 正式 MA／Mne 配套第 27 项 | 1/94 | 8a04c2610fe0 | 89 |
| 28 | 正式 MA／Mne 配套第 28 项 | 1/572 | c875594cc212 | 89,94,99,104 |

本席 token_count 实取序号 536，UTC 2026-12-20T18:25:06.562Z，原生事件短 SHA dc4ba148ec82。累计输入 8792445，其中缓存输入 8403917；累计输出 37697，其中推理输出 7452，累计合计 8830142。最大已见单次输入 251507，记录中的上下文上限 258400。作者的 M/E 原生用量亦绑定同一实际 token_count。

本席使用固定 Git 对象、已冻结的 PR 及 Contents/Blob 回应、原生读账和静态数学值。完整本地 P9 与项目运行均为 NOT_RUN。X17 负责核验、采纳与发表。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-229　01a294a7-a7c7-7360-a04a-958b422c9835　gpt-6.2-astra / max　UNATTESTED　2026-12-21T02:25:53.957+08:00（上海）。
