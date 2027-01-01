---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-KTIME-ORDER-PREDICATES-229"
contract_number: 299
batch: 229
phase: 2
record_type: "kernel_ktime_order_predicates_contract"
evidence_class: "固定源码、普通有符号纳秒、原始六件和具名裁定"
produced_by: "gpt-6.2-astra"
designed_by: "MYOS2-LEAD-002-CODEX-DESIGN-229"
signed_by: "MYOS2-LEAD-002-CODEX-DESIGN-229"
designer_task_id: "01a29482-25ad-76c0-821a-6cfca0a6d1f2"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-21T01:46:09.684+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
source_pin_short12: "a039d9803ade"
exec_parent_short12: "653a77340578"
preceding_release: "9f45df56fa73"
adopted_review_sha256_short12: "8c174a1b815b"
sole_publisher: "MYOS2-A-X17"
coordinator_task_id: "01a291e4-a608-7b33-b178-45ff34624829"
owner_order_turn: "01a29243-74e3-7e83-8d01-99d330fcbf12"
execution_status: "AWAITING_PUBLICATION_READBACK_AND_DISPATCH"
author_assignment: "UNASSIGNED"
independent_review_assignment: "UNASSIGNED"
first_G00: "NOT_TAKEN"
result_directory_state: "NOT_CREATED"
business_writers: []
status: "final"
design_P6: "0/0/0"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
inputs_read:
  - "agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-e820-map-labels227-reviewed-clocksource-conversion-span228.md"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/MANIFEST.md"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span.md"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/evidence.md"
  - "mykernel/time/ktime/ktime.h"
  - "mykernel/time/time_type_declaration.h"
  - "mykernel/include/linux/kernel/asm-generic/int-ll64.h"
  - "mykernel/include/uapi/asm-generic/int-ll64.h"
  - "mykernel/include/linux/kernel/types.h"
  - "mykernel/time/misc/time_misc_const.h"
  - "mykernel/time/ktime/ktime.c"
  - "mykernel/include/linux/compiler/myos_debug_option.h"
  - "mykernel/time/clocksource/clocksource.h"
  - "mykernel/scripts/options_flags.cmake"
  - "agent-workspace/lead/MYOS2-LEAD-002/160-user-ktime-deadline-arithmetic-contract.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/161-user-timespec-abi-boundaries-contract.md"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-ktime-deadline-arithmetic-112/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timespec-abi-boundaries-113/deferred-findings.yaml"
  - "mykernel/debug/panic.c"
  - "agent-workspace/conventions.md"
  - "第 228 批具名独审原件、交回单与主线采纳"
  - "第 228 批执行发表 G04、作者 G00、作者回读与停笔原笔"
  - "第 228 批作者阅读原账、U228-first-record.json"
  - "Owner 十批原令、后决与本席实派"
  - "第 228 批设计席本人读账与原生取样"
  - "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md"
  - "agent-workspace/README.md"
  - "agent-workspace/tasks/00-gpt-task-protocol-v2.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md"
  - "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md"
  - "reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md"
  - "reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md"
  - "reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md"
  - "current/behavior-guidance-entry.md"
  - "agent-guidance/model-registry.md"
  - "README.md"
  - "commands/receive-mnemosyne-handoff.md"
  - "current/human-approved-spec.md"
  - "notes/registries/project-research-display-name-registry-v0.1.md"
  - "07-review-kit.tar.gz!README.md"
  - "07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md"
  - "07-review-kit.tar.gz!FULL-RULES.md"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml"
  - "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml"
open_questions: ["R228-01、R228-02、R228-03 及 D00-228 开放，等下一位具名独审逐项核证。","78 个技术门保留各自首件、授权和实证。","真实构建采选、实际入口与消费者需各自可核的授权原证。"]
---

# 第 299 号合同 · 内核有符号纳秒的次序与严格谓词

第 229 批回答一个接口问题。给定两个稳定的有符号纳秒值，调用者怎样区分早于、相同和晚于，直接返回的 int 怎样被两个布尔包装函数消费？交付十组普通值的三种返回、实际短路顺序和逐调用的来源。跨过零或取到类型端点时也要给出结论。

## 工作令、上批实况与当前停点

Owner 在 X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权连续办理 221–230，后决 01a292e0-9c08-7712-8a1e-d523b46a25ff 办理命名。按工作令第 31 条使用现有订阅。X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED）唯一协调和发表。独审和后继设计分别由实派实例承担。本合同由 MYOS2-LEAD-002-CODEX-DESIGN-229（01a29482-25ad-76c0-821a-6cfca0a6d1f2，gpt-6.2-astra / max，UNATTESTED）签署。
第 228 批作者 MYOS2-LEAD-002-CODEX-EXEC-88（01a2945f-02de-7380-96ba-63797f59c4c8，gpt-6.2-sol / max，UNATTESTED），独审 MYOS2-LEAD-002-CODEX-REVIEW-228（01a29474-dbe7-7302-97fe-c183f274476b，gpt-6.2-astra / max，UNATTESTED）。第 298 号合同、227 同轮裁定和检查点都在 refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73。执行六件在 refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578，唯一父为 4e2486c25b41。第 228 批首次 G00 为上海时间 2026-12-21T00:55:30+08:00。X17 发表后 G04 为 01:14:24，作者另次 G04 为 01:15:20，01:16:34.403 停笔。主线随后采纳具名原审。
六件合计 1397781 字节。旧树 2692 个非树对象继承，发表树 2698 个。作者 G00 为正 712、负 1765，两次 G04 各为正 713、负 1764。逐页已含末空页。原讨论号和实际发表由原回执定位。[第 228 批实发回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7890996137)
审结为 PASS_BOUNDED_SOURCE_MODEL 与 RETURN_DOCUMENTATION。P6 为 9/9/0。第 228 批两图各 80/61/19/61，每图三样 30/23/7/23。R227-01 与 D00-227 已由独审签闭。R228-01、R228-02、R228-03 和 D00-228 开放。228 作者冻结 117/1/78/196，独审后 118/3/78/199，顺序均为已闭／开放文档／技术待证／总项。D00 单列。
当前作者和独审均 UNASSIGNED，下一作者仅序号 89。第 229 批首次 G00 为 NOT_TAKEN，结果前缀 NOT_CREATED，业务写者为空。229 在本窗可接续。待 X17 将 228 裁定、检查点和本合同实际发表回读后，本窗 2/5 计至 3/5，本代 7/20 计至 8/20，X17 为 8。C12=9、C13=1、X14=22、X15=10、X16=20。225 一窗已结。到 230 裁定及 231 合同发表回读，停在 231 作者实派前等 Owner 另令。依原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13，分析若继续，在 240、260、280 收尾回读后交接，300 或全部提前完成即止。

| 第 228 批固定件 | 仓库相对路径 | Blob / 整件 SHA | B/LF/CR/TAB | 实签或定位 |
| --- | --- | --- | --- | --- |
| C298 | agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md | 01c7ebe70da3 / b299d7fd79da | 91537/718/0/0 | 共同发表 9f45df56fa73 |
| AD227 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md | be16a45c9bb1 / 523d7c2a97a5 | 116733/765/0/0 | 共同发表 9f45df56fa73 |
| K227 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-e820-map-labels227-reviewed-clocksource-conversion-span228.md | 43dd5b9e6632 / 3ed8bc8b06a3 | 12140/179/0/0 | 共同发表 9f45df56fa73 |
| M228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/MANIFEST.md | da4b288406fc / 4fe3b8ad454f | 55970/79/0/0 | 2026-12-21T01:09:44.799+08:00 |
| T228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span.md | 416391d4cd41 / d619a257a661 | 70490/91/0/0 | 2026-12-21T01:09:43.964+08:00 |
| A228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml | a5f1fdca3e7f / 55bf8f229af5 | 44315/152/0/0 | 2026-12-21T01:08:29.669+08:00 |
| B228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot | 40adea97009d / 0b7ed8795478 | 48981/142/0/0 | 2026-12-21T01:08:29.670+08:00 |
| D228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml | 3dd9c3427c38 / f63fa756cd49 | 1100025/390/0/0 | 2026-12-21T01:09:43.541+08:00 |
| E228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/evidence.md | 601339bb3d28 / 7b18b7bdb524 | 78000/256/0/63 | 2026-12-21T01:09:44.034+08:00 |
| I228 | 独审原签，未来于 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md 中按完整字节匹配 | eca680a62594 / 8c174a1b815b | 116521/780/0/0 | 2026-12-21T01:30:00.136+08:00 |
| FIRST228 | U228-first-record.json，作者逻辑首笔 | 0fc9d70a8bc0 / 9619a6a2ee68 | 148559/6223/0/0 | 2026-12-21T01:08:35.453+08:00 |
| READ228 | 228 作者个人 read-ledger.json | 39d3c2fb4adc / dea318774c0e | 19448/699/0/0 | 28 项，13 段 |

版本标记中的 SHA 均为 SHA-256 短 12。物理窗从 1 起、两端含入，均带原行尾。类型值摘要使用保序紧凑 UTF-8 JSON。I228 是采纳的独审原件，后续从 299 同次发表的裁定重新找唯一连续内件，核完整字节、实际内嵌偏移及其后实签。此次设计时该发表尚待办理。

## 三个接口、输入域和旧题范围

源码固定于 08822407d/MyOS2 的 refs/remotes/origin/time @ a039d9803ade。K 中定义 int ktime_compare 依次作 < 与 > 两次有符号比较；先命中立即返回。两个 bool 包装体各自真正调用一次比较器，然后以零为界判断。此处的输入为 ktime_t 按值副本，以 ns 为单位。相等时两种严格关系都为假。模型没有目标指针或外部内存读写。分清三项独立观察和两条真正的包装调用，保留每一返回所属入口。

| 源键与用途 | 固定仓库相对路径 | Blob / 文件 SHA | 物理窗及含尾 SHA |
| --- | --- | --- | --- |
| K · DEBUG 声明、定义开关、单位、三值与两个包装返回 | mykernel/time/ktime/ktime.h | 50c944e85fc6 / cecd8c2ee302 | L12 24c79ab57d31、L23–30 8df488c7a32f、L38–42 907f3097241f、L68–72 fc7e65d85271、L84–92 717581d4884e、L101–105 7241b3c7c867、L114–118 60690cc570df、L134–136 9f9100f443c0 |
| TYPEDEF · ktime_t 的实际 typedef 与来源头 | mykernel/time/time_type_declaration.h | 6e3f96d148ec / a55c2dc0e0c2 | L4–9 336db468d0d4 |
| KINT · s64 别名 | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f / e169e4f1c4f8 | L17–21 02ae40d4d7c8 |
| INT · 两分支的 signed long long 与 unsigned long long | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 / 99eec9bd74a3 | L29–35 f7cae0555698 |
| BOOL · bool 的 _Bool 类型 | mykernel/include/linux/kernel/types.h | ef531baa8317 / 455ddf978d1c | L46 476d2340cfe1 |
| BND · KTIME_MAX 和 KTIME_MIN | mykernel/time/misc/time_misc_const.h | e2ef38fa45bf / 3b44ec814b9b | L44–45 e9bcd37a1090 |
| KUNIT · 定义单元先置 KTIME_DEFINATION 再包含头 | mykernel/time/ktime/ktime.c | 41797f150f15 / 43b3fae52d03 | L1–2 43b3fae52d03 |
| OPT · DEBUG 两支中的函数修饰 | mykernel/include/linux/compiler/myos_debug_option.h | bae21b81b371 / e2ec4a998830 | L6–16 517fd4c67f91 |
| CY · 228 旧声明守卫、定义选择与当批实际目标 | mykernel/time/clocksource/clocksource.h | 1f12101ef2d1 / 5d91b8b4efb1 | L12–26 cf871d597b38、L30–32 4b9f9df18add、L92–96 d964c6664bcb |
| FLAGS · Debug 和发行赋值及传给 C 选项的文本 | mykernel/scripts/options_flags.cmake | 6019436417ad / 67d64e8ae02f | L16–23 04510170d75f、L38–41 8e7cb732556e |

输入约束为 64 位 s64、32 位 int，bool 取假或真。每个 (a,b) 代表同一时间基准上的稳定标量。L = KTIME_MIN = −9223372036854775808，H = KTIME_MAX = 9223372036854775807。两个边界只作为输入值。源代码只比较操作数，没有对 a 与 b 求差。K L69–71 以 ktime_t 原值作有符号纳秒返回。K L12、23–30、38 给 DEBUG 声明区，K L42 和 L134 是定义区，KUNIT L1–2 与 OPT L6–16、FLAGS L16–23、38–41 说明可见文字选择。实际生成物、活动时钟和调用时机留在相应证据门。

| 精确整词 | lead @ 9f45df56fa73 文件/行 | exec @ 653a77340578 文件/行 | time @ a039d9803ade 文件/行 |
| --- | --- | --- | --- |
| ktime_compare | 0/0 | 0/0 | 1/5 |
| ktime_after | 0/0 | 0/0 | 1/3 |
| ktime_before | 0/0 | 0/0 | 1/3 |
| timespec64_compare | 2/2 | 7/16 | 1/2 |
| timespec64_equal | 1/1 | 8/9 | 1/2 |

P4/P11 检索前两树的 agent-workspace 与 time 的 mykernel，全域按大小写固定整词、物理行去重。K 中 ktime_compare 的五行为 24 声明、75 说明、86 定义、104 和 117 实际直接调用。ktime_after 为 27、95、103，ktime_before 为 30、108、116。未取得普通路径对这两个包装体的进一步实际调用证据。后续须从 G00 实见的当前 lead 另取结果，将本合同自身命中单列。

| 既有范围与差量 | 固定相对路径 | 提交 / Blob / SHA | 核对原窗 |
| --- | --- | --- | --- |
| C112 | agent-workspace/lead/MYOS2-LEAD-002/160-user-ktime-deadline-arithmetic-contract.md | 9f45df56fa73 / 6147a1ec69d2 / 9992e1dc2654 | L86 a3517e2cb25d、L90 0c89919ee39a、L94 f1b32aff462c |
| C113 | agent-workspace/lead/MYOS2-LEAD-002/161-user-timespec-abi-boundaries-contract.md | 9f45df56fa73 / db2c87c3330a / 6e36b4614bcf | L90 46626e6dbaf9 |
| D112 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-ktime-deadline-arithmetic-112/deferred-findings.yaml | 653a77340578 / c26c25c676cf / 9fbe4eee95ac | L159–186 0f8454b5614e |
| D113 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timespec-abi-boundaries-113/deferred-findings.yaml | 653a77340578 / 8f4888a060b9 / 1f07810333ea | L171–192 bc1bfe1380cd |

112 核算期限构造、饱和加法和标量分解；113 的命题依赖秒及纳秒两个字段，等秒时返回可表示的纳秒差。新题的输入是单个有符号标量对，直接返回限 −1、0、+1，两个包装体分别是这个 int 的真实消费者。拆开三份合同会重复取同一比较定义和两条返回路径。

## 十组观察与两张独立图

每组分别观察直接比较、after、before 三个入口，三次传同一 (a,b)。每组得到一个 int 和两个 bool。计比较器进入三次，每次先判断 a<b。只有第一次判断为假才评估 a>b。十例只作为验收样本；另对有效域说明三歧性、交换对称、严格关系的传递性，指出源码何处保证每一性质。

| 例 | a (ns) | b (ns) | int | after / before | 比较器进入 / 首判 / 次判 | 每图格/取格/零格/总次 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | L | H | -1 | 0 / 1 | 3 / 3 / 0 | 12/9/3/11 |
| V02 | H | L | 1 | 1 / 0 | 3 / 3 / 3 | 12/10/2/14 |
| V03 | L | L | 0 | 0 / 0 | 3 / 3 / 3 | 12/10/2/14 |
| V04 | -1 | 0 | -1 | 0 / 1 | 3 / 3 / 0 | 12/9/3/11 |
| V05 | 0 | 1 | -1 | 0 / 1 | 3 / 3 / 0 | 12/9/3/11 |
| V06 | -1 | 1 | -1 | 0 / 1 | 3 / 3 / 0 | 12/9/3/11 |
| V07 | -2 | -1 | -1 | 0 / 1 | 3 / 3 / 0 | 12/9/3/11 |
| V08 | -1 | -2 | 1 | 1 / 0 | 3 / 3 / 3 | 12/10/2/14 |
| V09 | H | H | 0 | 0 / 0 | 3 / 3 / 3 | 12/10/2/14 |
| V10 | 0 | 0 | 0 | 0 / 0 | 3 / 3 / 3 | 12/10/2/14 |

V01/V02 和 V07/V08 交换次序；V03、V09、V10 分别覆盖两个端点和零自比。V04、V05、V06 检查 −1<0<1 的两前件与结论。源码路径 A 按三次模型调用各自的源码分支及返回位取数。独立路径 B 在无界数学整数域将每个输入映到 x+2⁶³，按高低两个 32 位无符号数字的字典序比较，由序关系分别导出三种返回，再还原可走路径。证明该映射保序、两个数字的还原唯一。域内任取 a、b，三种关系恰一成立，交换操作数反转 int 的符号及交换布尔结果。任何传递性见证只对相同时间基准的标量成立。
A 为 YAML 的真实边记录和每例原格；B 为非 strict digraph 的真实有向箭头及各例可解析属性。两条 test_gt→ret 平行边分别保存 +1 和 0。input 表示本合同的独立观察入口，out_cmp、out_after、out_before 是三个归属终点。用返回位归属避免把一个直接返回同时分给三个消费者。每格实记返回位列表 direct/after/before、次数、值及最终去向。

| 边 | 起点 → 终点 | 守卫及操作 | 可能定义窗 | 十例取格 / 零格 / 总次 |
| --- | --- | --- | --- | --- |
| E01 | input → cmp | 合同直调，建立 direct 返回位 | K.L85-86 | 10/0/10 |
| E02 | input → after | 合同第二个观察入口，两个按值实参 | K.L102-103 | 10/0/10 |
| E03 | after → cmp | 包装体实调，保留 after 返回位 | K.L103-104 | 10/0/10 |
| E04 | input → before | 合同第三个观察入口，两个按值实参 | K.L115-116 | 10/0/10 |
| E05 | before → cmp | 包装体实调，保留 before 返回位 | K.L116-117 | 10/0/10 |
| E06 | cmp → ret | 小于成立，int −1 | K.L87-88 | 5/5/15 |
| E07 | cmp → test_gt | 小于不成立，进入大于检查 | K.L87-89 | 5/5/15 |
| E08 | test_gt → ret | 大于成立，int +1 | K.L89-90 | 2/8/6 |
| E09 | test_gt → ret | 大于不成立，int 0 | K.L89-91 | 3/7/9 |
| E10 | ret → out_cmp | 直接观察槽接 int 有符号三值 | K.L85-92 | 10/0/10 |
| E11 | ret → out_after | after 返回位将 int 与零作严格大于，返回 bool | K.L102-105 | 10/0/10 |
| E12 | ret → out_before | before 返回位将 int 与零作严格小于，返回 bool | K.L115-118 | 10/0/10 |

每图 10×12=120 格，95 个非零格、25 个零格、125 次。V01/V02/V03 的 36 格为 29 个非零、7 个零、39 次，覆盖全部十二边。两图样本共 72/58/14/78。十例共 30 次比较器进入与首判，次判 15 次；外部读写与输入回写各为 0。图中模型建立入口的三条边应标“合同观察”；E03、E05 是代码实际直接调用。每一格从本图独立反查可达条件、计数、零因、实读的值、状态变化、目标、实际源窗与可能源窗。未取格保留原输入及零次，实际动作和实走来源为空。
冻结 A、B 后独立按边、按案再算，逐格核 240 个坐标；三样的每个图各 36 格逐项给原物理行、含尾摘要、真实定义或箭头行、次数、前后值及零因。交叉验出所有终点及两平行边。再从 M/T/D/E 和自检每处汇总倒推各自声明的来源和四个数。若后件有新增技术门，首笔样本的两图版本、签名、各自三样及所有 B 实箭头同样可追溯。

## 计划的逐字源码证据


| 槽 | 源键 / 具名符号 | 定义 | 逐字窗 | B/LF/CR/TAB · 含尾 SHA | 命题 |
| --- | --- | --- | --- | --- | --- |
| Q01 | K / ktime_compare | L84–92 | L87–89 | 55/3/0/10 · 5fedf8deade0 | 先检严格小于，未命中再检严格大于 |
| Q02 | K / ktime_compare | L84–92 | L87–88 | 35/2/0/7 · af60a5e111f9 | 第一检查命中直接返回 −1 |
| Q03 | K / ktime_compare | L84–92 | L89–90 | 34/2/0/7 · 4a4df923317f | 第二检查命中返回 +1 |
| Q04 | K / ktime_compare | L84–92 | L89–91 | 47/3/0/10 · 95709b50abb7 | 第二检查落空后返回 0，须与第一检查联合解释 |
| Q05 | K / ktime_after | L101–105 | L104 | 41/1/0/3 · e74911f0737b | 独立调用并以严格大于零得到 bool |
| Q06 | K / ktime_before | L114–118 | L117 | 41/1/0/3 · e3a15dc8711b | 独立调用并以严格小于零得到 bool |
| Q07 | K / ktime_to_ns | L68–72 | L71 | 14/1/0/3 · 0540c683683a | 同域纳秒的恒等返回，限定本包的量纲 |
| Q08 | BND / KTIME_MAX | L44 | L44 | 45/1/0/5 · a6f5ec140d7f | 题设位宽下的有符号上端 |
| Q09 | BND / KTIME_MIN | L45 | L45 | 39/1/0/5 · 48650c9cf113 | 按可表示的相邻整数给下端 |

九个槽在 E，用正式标签、仓库相对路径、实有符号和每槽 1–5 行连续定义源码，逐字保留 TAB、空格和 LF。跨窗的控制流结论同时关联上游实际分支。M/T/A/B/D 计划各零槽。P6 以最终六件实标、重切及实际降级分别计数。当前设计 P6 为 0/0/0。

## R228-01 · 重切声明守卫与两个构建分支

I228 L247–249 登记的两处旧用法分别是“DEBUG 条件范围内的内层函数外部声明。”与“固定配置文字选择发行／DEBUG 标记，此窗仅支撑文本范围。”前者所用旧窗只有声明和结束指令，后者所用旧窗只到 Debug 一支。重开 T228、E228、D228 和独立 FIRST228，逐笔给旧键、旧值、原用途、逐字来源和新证所支持的句子。

| 旧件原位 | 有类型旧键 | 类型 / 值 SHA | 旧行 B/LF/CR/TAB · SHA | 实际消费 |
| --- | --- | --- | --- | --- |
| T228 L28 | `/source_ranges/CY.L23-26` | dict / 38d9bdc46119 | 32459/1/0/0 · e76a248d31c1 | DEBUG 条件范围内的内层函数外部声明。 |
| T228 L29 | `/consumption_index/source_model/7` | str / 6046f3207ff1 | 5442/1/0/0 · e5b45c24272e | 零起第 7 项消费 CY.L23-26 |
| T228 L28 | `/source_ranges/TIME_FLAGS.L13-18` | dict / 8dd5b29ccd1b | 32459/1/0/0 · e76a248d31c1 | 固定配置文字选择发行／DEBUG 标记，此窗仅支撑文本范围。 |
| T228 L29 | `/consumption_index/source_model/15` | str / a7ba6c871208 | 5442/1/0/0 · e5b45c24272e | 零起第 15 项消费 TIME_FLAGS.L13-18 |
| E228 L28 | `/source_ranges/CY.L23-26` | dict / 38d9bdc46119 | 26403/1/0/0 · f3ab4576c1e5 | DEBUG 条件范围内的内层函数外部声明。 |
| E228 L29 | `/consumption_index/technical/7` | str / 6046f3207ff1 | 4416/1/0/0 · 31df2b0be9ed | 零起第 7 项消费 CY.L23-26 |
| E228 L28 | `/source_ranges/TIME_FLAGS.L13-18` | dict / 8dd5b29ccd1b | 26403/1/0/0 · f3ab4576c1e5 | 固定配置文字选择发行／DEBUG 标记，此窗仅支撑文本范围。 |
| E228 L29 | `/consumption_index/technical/15` | str / a7ba6c871208 | 4416/1/0/0 · 31df2b0be9ed | 零起第 15 项消费 TIME_FLAGS.L13-18 |
| D228 L27 | `/source_ranges/CY.L23-26` | dict / 38d9bdc46119 | 487727/1/0/0 · f313018e79fe | 首登所依材料的出处卡 |
| D228 L27 | `/source_ranges/TIME_FLAGS.L13-18` | dict / 8dd5b29ccd1b | 487727/1/0/0 · f313018e79fe | 首登所依材料的出处卡 |
| D228 L28 | `/consumption_index/current_gate` | str / 3715dd7d49b7 | 125/1/0/0 · 7543673d2435 | 独立首笔原范围 |
| D228 L28 | `/consumption_index/current_gate_first_full` | str / 9bc3fd80c2a5 | 125/1/0/0 · 7543673d2435 | 独立首笔原范围 |
| D228 L44 | `/new_technical_first_original/document` | str / 9bc3fd80c2a5 | 408/1/0/0 · c693fa6b7c59 | 保留独立首笔与原首时 |
| D228 L44 | `/new_technical_first_original/first_fields` | str / 3715dd7d49b7 | 408/1/0/0 · c693fa6b7c59 | 保留独立首笔与原首时 |
| D228 L44 | `/new_technical_first_original/recorded_at` | dict / 6dc10fb45935 | 408/1/0/0 · c693fa6b7c59 | 保留独立首笔与原首时 |
| FIRST228 L1193 | `/first_entry_source_index/context/15` | str / 6046f3207ff1 | 19/1/0/0 · 80778b36f13f | 首笔实用标卡键 |
| FIRST228 L1201 | `/first_entry_source_index/context/23` | str / a7ba6c871208 | 26/1/0/0 · 8a045dd511e5 | 首笔实用标卡键 |
| FIRST228 L6060–6077 | `/source_ranges/CY.L23-26` | dict / 38d9bdc46119 | 338/18/0/0 · 3052a6720490 | 首笔原窗及原用途 |
| FIRST228 L6204–6221 | `/source_ranges/TIME_FLAGS.L13-18` | dict / 8dd5b29ccd1b | 381/18/0/0 · 27c36825aa9b | 首笔原窗及原用途 |


| 固定实物窗 | B/LF/CR/TAB · 含尾 SHA | 实际支撑 |
| --- | --- | --- |
| CY L12 | 14/1/0/1 · 24c79ab57d31 | 声明区的 #ifdef DEBUG |
| CY L23–26 | 77/4/0/5 · e0363a1d9a75 | 旧窗，s64 声明和 #endif |
| CY L12–26 | 303/15/0/18 · cf871d597b38 | 从实有守卫贯穿声明和结束 |
| CY L30–32 | 73/3/0/3 · 4b9f9df18add | 独立的定义区条件及相邻修饰 |
| CY L92–96 | 131/5/0/11 · d964c6664bcb | 目标换算体的修饰、签名和返回 |
| FLAGS L13–18 | 407/6/0/2 · e3ff7c5ec5ad | 旧窗，标题到 Debug 分支 |
| FLAGS L16–18 | 113/3/0/2 · 5f59103938db | Debug 比较和 -DDEBUG 赋值、消息 |
| FLAGS L19–21 | 84/3/0/2 · 6028465f5350 | else、发行消息与 -DRELEASE 赋值 |
| FLAGS L16–23 | 242/8/0/5 · 04510170d75f | 整个 if / else / endif |
| FLAGS L38–41 | 126/4/0/2 · 8e7cb732556e | C 选项消费 RELEASE_FLAG 的文字 |
| C298 L165 | 348/1/0/0 · 5839b132c90a | 合同原指定的 CY 声明与定义范围 |

T229、E229、D229 分别设置本件可独立复开的 R228-01 补正入口。T229 对 T228，E229 对 E228；D229 对 D228 与 FIRST228 分别保留首笔 context 两个索引、两段有类型标卡、D 的实际引用和原首时。每个实际提到该条件的成品同时给本件完整 ref、对象、真实守卫和两分支对照。保留旧九条引文的有效结论与 FIRST228 的原签和时点。
判闭由下一位独审亲自从上述四个旧入口分别回查，复切所保留命题需用的原窗，对照三份后继成品、各自用途、原时标与类型。守卫须包含开启行和受控声明；声明条件、定义选择、函数体修饰分别定位。称两分支时必须逐支见到赋值及关闭位置。静态构建文字不证明某次编译或链接。全部所涉入口一致才能独签 R228-01。

## R228-02 · 十六个实际读取条目的完整 ref

C298 L663 要求给实际 Git 来源的仓库相对路径、完整 ref、固定提交与原窗。旧 M228 L26 的 /source_versions/RULE01/ref 至 /source_versions/RULE16/ref 均为字符串 9f45df56fa73，与各自 version 相同。原始 M228 L28 和 L29、READ228 中十六笔作者实际读取另行可开。

| 旧件原位 | 物理行 B/LF/CR/TAB · SHA | 用途 |
| --- | --- | --- |
| M228 L26 | 14316/1/0/0 · d110e4c83fe6 | source_versions 下 16 份原 ref 和 version |
| M228 L28 | 15934/1/0/0 · a3f6424fff8e | source_ranges 原读取窗 |
| M228 L29 | 6403/1/0/0 · 23295aa4047e | consumption_index/personal_guidance 的 0–15 |
| C298 L663 | 643/1/0/0 · 63334dbca4ac | 实际来源元数据与逐件消费要求 |

下表的共同仓库为 08822407d/MyOS2，完整 ref 映射记作 RULES228 = refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73。每行在 M229 明示引用该公共映射，同时保留本行路径、Blob/整件 SHA、旧 ref/version 的原值与键、读取窗与实际阅读记录。旧 M228 的消费项索引从 0 起，item 从 1 起。旧行的字节摘要在上一表，每个规则的原文摘要和阅读指纹如下。

| 不同旧键 / 新映射 | 仓库相对路径 | Blob / 文件 SHA | 实际源窗 B/LF/CR/TAB · SHA | M228 索引/item/值 SHA | READ228 条目与原生段序号 |
| --- | --- | --- | --- | --- | --- |
| RULE01 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 / 199d80aca4e3 | L1–610 · 90690/610/0/0 · 199d80aca4e3 | 0 / 1 / 59509511d530 | L9–17 29bf7ed6de94 · 35,40,45 |
| RULE02 → RULES228 | agent-workspace/README.md | 1deef3891013 / 3eacc59b473a | L1–52 · 4893/52/0/0 · 3eacc59b473a | 1 / 2 / d80fff657b99 | L18–26 7c5839b57c8d · 45,50 |
| RULE03 → RULES228 | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | L1–63 · 6041/63/0/0 · 78cf52c177ed | 2 / 3 / 889095fdae03 | L27–35 2c3d59025695 · 50 |
| RULE04 → RULES228 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | L1–117 · 10239/117/0/0 · 3a38f239f4a8 | 3 / 4 / 16a9691b293b | L36–44 4075538f2a62 · 50 |
| RULE05 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e / 87611ad53e68 | L1–108 · 9294/108/0/0 · 87611ad53e68 | 4 / 5 / b586a1b84447 | L45–53 39d0452f9009 · 50 |
| RULE06 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | a0156f00594d / 9fbdaf9a174b | L1–41 · 3542/41/0/0 · 9fbdaf9a174b | 5 / 6 / faf929752b3a | L54–62 364fef7231f5 · 50,55 |
| RULE07 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 9a8b0d039cef / 3c4665950f27 | L1–45 · 3392/45/0/0 · 3c4665950f27 | 6 / 7 / 90cc74b9fbf1 | L63–71 05fb65306985 · 55 |
| RULE08 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | L1–79 · 6281/79/0/0 · a60f26834a71 | 7 / 8 / 0b202024b6ca | L72–80 bf91b53b33a1 · 55 |
| RULE09 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 3b92828411e5 / 4170527390d2 | L1–68 · 6476/68/0/0 · 4170527390d2 | 8 / 9 / 93e9d850e5aa | L81–89 27849c55f46e · 55 |
| RULE10 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | ae8f04daa248 / e2f8e1ad062d | L1–58 · 4821/58/0/0 · e2f8e1ad062d | 9 / 10 / 94c3665138a5 | L90–98 89bf8dd59b12 · 55 |
| RULE11 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | c84b0e04c524 / 256e51a561a5 | L1–65 · 5479/65/0/0 · 256e51a561a5 | 10 / 11 / adc34e5e55b2 | L99–107 1b32a66db0a2 · 55 |
| RULE12 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | a66d24912f6f / 94610f2cbccc | L1–68 · 7060/68/0/0 · 94610f2cbccc | 11 / 12 / 60c86b9f6828 | L108–116 1a39040ce21d · 55,60 |
| RULE13 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 9ad1f8667620 / b48ecd092860 | L1–140 · 15159/140/0/0 · b48ecd092860 | 12 / 13 / 120377567cba | L117–125 bb43437a6cdf · 60 |
| RULE14 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 / 078c013e797e | L1–59 · 4714/59/0/0 · 078c013e797e | 13 / 14 / bf615070cf37 | L126–134 0c092693af92 · 60 |
| RULE15 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 56dddd4d796d / 15df133f06ce | L1–67 · 10466/67/0/0 · 15df133f06ce | 14 / 15 / 808a232f48fb | L135–143 55b1bfef3edf · 60,65 |
| RULE16 → RULES228 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 968a986742bb / 5663f6a293fe | L1–122 · 14981/122/0/0 · 5663f6a293fe | 15 / 16 / 4a53a8b686e8 | L144–152 d7b79241f0dd · 65 |

逐行由 M229 独立回取 /source_versions/{RULE}/ref 和 /version 两个字符串、/source_ranges/{RULE}.L始-终 的原类型、/consumption_index/personal_guidance/i 对象中的 item、range，关联 READ228 /entries/i 及其读段。原件中两个字符串的值摘要相同，为 e8463757ddf3。新作者的本人读账另列真实版本、行段和已确认返回。从 17 至 28 的 MA、Mne 与包内成员保留各自冻结来源、实际段和摘要。D229 的审计项直指 M228、READ228、十六个对象及 229 补正条件，M 未冻结时只记待核。
独审逐项沿 M229 的十六个入口解析完整 ref、固定提交、仓库路径，再对 Blob、原读取行、含尾 SHA 和作者本人旧阅读账。复核每个字段的精确键、类型和用途、外部十二项的各自来源。十六项全部可单独回取且与身份和实际读取吻合，方可独签 R228-02。

## R228-03 · 比较人、两组的实际时点与三种版本

I228 L253、C298 L281 要求把比较结论绑定到真实比较时刻。M228 L28–29、32，T228 L28–29，E228 L28–29、41 的比较语义须在各自对应的 M229、T229、E229 内独立补正；D229 对同一项保留完整可核的来源和判闭条件。六行按下表序固定。三个旧成品各登记六个有类型的原窗键。每份新件自行登记实际用到的六行及其完整版本。

| 原件 | 物理原位与含尾 SHA | 精确旧键和实际用途 |
| --- | --- | --- |
| M228 | L26 d110e4c83fe6、L28 a3f6424fff8e、L29 23295aa4047e、L32 4617d336135b | /source_versions/{源}；/source_ranges/{窗}；/consumption_index/canaries/0…5；/branch_canary_quotes/{源} 的原字符串与所在行 |
| T228 | L26 1364fab6d544、L28 e76a248d31c1、L29 e5b45c24272e | /source_versions/{源}、/source_ranges/{窗}、/consumption_index/source_model/24…29 |
| E228 | L26 87a7ede30f6d、L28 f3ab4576c1e5、L29 31df2b0be9ed、L41 c00f881eddee | /source_versions/{源}、/source_ranges/{窗}、/consumption_index/technical/24…29、L41 文字对相同与交叉命中的陈述 |
| M228 | L18 d2f9028ca21d、L39 f845f9aaabc3、L47 7cf3e5218afa | date 为文档签时，author_G00 管首次预检，native_read_summary 保留阅读与用量；三个时点分别归原事项 |
| C298 / I228 | L281 a61ea0916e08 / L191 d19ee19a15cb、L253 f3b708bd47e0 | 合同要求；第 228 批独审实测与本项签词 |


| 旧源键 / M 索引 | 完整 ref 或历史 HEAD / 提交 | Blob / 文件 SHA | 原窗 B/LF/CR/TAB · SHA | 同侧/对侧 | 原行的 JSON 字符串（含 LF） |
| --- | --- | --- | --- | --- | --- |
| TIME_FLAGS / 0 | refs/remotes/origin/time @ a039d9803ade | 6019436417ad / 67d64e8ae02f | L41 42/1/0/1 · cbbe2a0a6613 | 1 / 0 | `"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"` |
| DIRECT_FLAGS / 1 | refs/remotes/origin/master @ 265f8a5a04cd | 6019436417ad / 67d64e8ae02f | L41 42/1/0/1 · cbbe2a0a6613 | 1 / 0 | `"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"` |
| HIST_FLAGS / 2 | source-master:HEAD @ e8e60cd19540 | 69f129d529fe / fb42dce04a4a | L40 29/1/0/1 · c507a180ec1d | 1 / 0 | `"\t-m64 -mcmodel=large -fPIE \\\n"` |
| TIME_PANIC / 3 | refs/remotes/origin/time @ a039d9803ade | 2e9d5b195559 / 08104a5fa836 | L79 32/1/0/1 · fbc05cdd7f27 | 1 / 0 | `"\tthis_cpu = smp_processor_id();\n"` |
| DIRECT_PANIC / 4 | refs/remotes/origin/master @ 265f8a5a04cd | 2e9d5b195559 / 08104a5fa836 | L79 32/1/0/1 · fbc05cdd7f27 | 1 / 0 | `"\tthis_cpu = smp_processor_id();\n"` |
| HIST_PANIC / 5 | source-master:HEAD @ e8e60cd19540 | a66882bf491d / 45f2862ffa29 | L79 36/1/0/1 · 274d8814828a | 1 / 0 | `"\tthis_cpu = raw_smp_processor_id();\n"` |

FLAGS 两对照文件均位于 mykernel/scripts/options_flags.cmake，PANIC 位于 mykernel/debug/panic.c。每一组 time 与直接 master 为同 Blob、同整行；对历史 HEAD 的两个方向均按整文件中的整行检查。上表“同侧/对侧”指本件原行命中自身、另一个版本的差异行命中本件，time 与 direct 分别检查。D228、A228、B228 的实发元数据和签时也已读取，六件没有给原作者比较操作的具名时点。原比较在现有成品的时标记 UNKNOWN。若后续能重开当时确切原生事件，按原笔登记该事件的时间和对象。
独审 I228 L191 记其本人于 2026-12-21T01:26:46.940+08:00 实比。设计席本人另次实际重比，保留可重开原生操作如下。

| 本席归属 | 单组实际比较时间（上海） | 原生返回序号 / UTC | 本组输出行含尾 SHA |
| --- | --- | --- | --- |
| MYOS2-LEAD-002-CODEX-DESIGN-229 / flags | 2026-12-21T01:38:34.232+08:00 | 355 / 2026-12-20T17:38:34.259Z | b02bfdd9dcf3 |
| MYOS2-LEAD-002-CODEX-DESIGN-229 / panic | 2026-12-21T01:38:34.241+08:00 | 355 / 2026-12-20T17:38:34.259Z | 82ed7fc76344 |

后继作者必须自行重取并按每组记录比较人、本人 UUID、实际比较时点、原生操作或冻结比较原证、固定 ref 与提交、两个自身匹配及两个方向的零命中，M/T/E 每份均直达实际原键、六行与确切比较事件。保存 228 原作者时标的可知性，独审时刻、设计席时刻和后继作者时刻分别具名。下一位独审重新按实际对象逐组独立取数并签自己的复核时点，三份消费回到同一组实际已发生证据后方可独签 R228-03。
R228-01、R228-02、R228-03 的补正、签词和通过条件逐项登记。作者只记已补待审。任一项仍开放时 D00-228 继续开放；三项均经另一位具名独审实签后由该独审单列 D00-228 的决定。U228-01 的技术实证另循其首笔授权范围。
P3 的启动自检从直接 master 的 agent-workspace/conventions.md 第 6 物理行重开，Blob ca21465d1319，含尾 35a326e1d050。逐字原行为

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

## 具名历史账与首件目录

下列 199 项可按原限定 ID 重开。I228 L379–577 是 199 行六列原签，整段 28283/199/0/0 · f73a1e97a9fe。I228 L780 具名实签含尾 19849ea51747。前 195 项在 D228 L47–241 的 /historical_signed_rows/{ID} 保有 I227 的六列和旧定位，再逐行回到 AD227 真实物理行。I227 内件的实签见 AD227 L765。第 196 项由 FIRST228 实登，D228 L43 受控投影，第 197 至 199 项由 I228 本人首次签出。表中保留六项原字段和每行精确指纹，后审不得以一个大计数覆盖原签词。

| 限定 ID | 本次独审原词 | 前审签词或首登 | I227 / AD227 原行 | D228 原行 | I228 记录的回核来源 | 本次实签行与含尾 SHA |
| --- | --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 325 / 410 | 47 | I227 L325 六列原签 3dc95fad53bb | I228 L379 · e5d3ccca4fff |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 326 / 411 | 48 | I227 L326 六列原签 4636bf50f61c | I228 L380 · e089ae60b9b5 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 327 / 412 | 49 | I227 L327 六列原签 97cf83df85b5 | I228 L381 · 8780be009221 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 328 / 413 | 50 | I227 L328 六列原签 257d4251892e | I228 L382 · 5b1319f1130c |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 329 / 414 | 51 | I227 L329 六列原签 e9ee13aefcf9 | I228 L383 · 9e235e9f3a68 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 330 / 415 | 52 | I227 L330 六列原签 a01208a5fb08 | I228 L384 · a2b275cb21a4 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 331 / 416 | 53 | I227 L331 六列原签 0b17e3baddcf | I228 L385 · c31e4732b151 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 332 / 417 | 54 | I227 L332 六列原签 c5c7cee15eb3 | I228 L386 · fc13fa7ed120 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 333 / 418 | 55 | I227 L333 六列原签 1f5d1f3ca286 | I228 L387 · 1c665f08eb4a |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 334 / 419 | 56 | I227 L334 六列原签 14934fd16881 | I228 L388 · 50c25df417e9 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 335 / 420 | 57 | I227 L335 六列原签 34be9344fb29 | I228 L389 · 6931cc2f3626 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 336 / 421 | 58 | I227 L336 六列原签 4a6a0ac3c9f8 | I228 L390 · be9b3976f622 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 337 / 422 | 59 | I227 L337 六列原签 d68235ef0ea6 | I228 L391 · 99358336fc0b |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 338 / 423 | 60 | I227 L338 六列原签 c743e7bd9cc5 | I228 L392 · f4066f423f4e |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 339 / 424 | 61 | I227 L339 六列原签 05103f4cbc0a | I228 L393 · bf4cb5ab29ac |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 340 / 425 | 62 | I227 L340 六列原签 61f30616f936 | I228 L394 · 498a939ff80e |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 341 / 426 | 63 | I227 L341 六列原签 bbbe150660e8 | I228 L395 · 40984b438106 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 342 / 427 | 64 | I227 L342 六列原签 324ca2054657 | I228 L396 · 09f4145337d8 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 343 / 428 | 65 | I227 L343 六列原签 9bd2adba6721 | I228 L397 · f7a9de44bf5a |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 344 / 429 | 66 | I227 L344 六列原签 b4b8e945e4a1 | I228 L398 · dd578f234983 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 345 / 430 | 67 | I227 L345 六列原签 6afff4bbb8a6 | I228 L399 · 3b4f4c850c2d |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 346 / 431 | 68 | I227 L346 六列原签 0c9ec2aa5c48 | I228 L400 · a057c07b18f2 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 347 / 432 | 69 | I227 L347 六列原签 5d9aea930b8c | I228 L401 · 33e95dd113f2 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 348 / 433 | 70 | I227 L348 六列原签 cb83e4793936 | I228 L402 · 7c285c142c5c |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 349 / 434 | 71 | I227 L349 六列原签 50dd330f7e0e | I228 L403 · 0655117b4685 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 350 / 435 | 72 | I227 L350 六列原签 c969cd9a8b57 | I228 L404 · 399243cab945 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 351 / 436 | 73 | I227 L351 六列原签 8bbb70fc17e3 | I228 L405 · 90ac11ee44ff |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 352 / 437 | 74 | I227 L352 六列原签 81a2cbfe1b69 | I228 L406 · ef2f1b44402f |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 353 / 438 | 75 | I227 L353 六列原签 7cfecba47e2c | I228 L407 · 43db80fa370f |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 354 / 439 | 76 | I227 L354 六列原签 961ce7f0f760 | I228 L408 · dcb239733e1a |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 355 / 440 | 77 | I227 L355 六列原签 30b4a853395d | I228 L409 · 5ebf74e6e7ad |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 356 / 441 | 78 | I227 L356 六列原签 010395629189 | I228 L410 · 42fb6f738bbc |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 357 / 442 | 79 | I227 L357 六列原签 701d378178ee | I228 L411 · c5570e126b8d |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 358 / 443 | 80 | I227 L358 六列原签 9a0f3275f038 | I228 L412 · 796d383f13cc |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 359 / 444 | 81 | I227 L359 六列原签 71c095bb1ef0 | I228 L413 · e7ba8b2452a7 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 360 / 445 | 82 | I227 L360 六列原签 8598213289d5 | I228 L414 · 8b593d3d17ea |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 361 / 446 | 83 | I227 L361 六列原签 01321d23ab07 | I228 L415 · 5a7d3be79472 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 362 / 447 | 84 | I227 L362 六列原签 1670fb4992e6 | I228 L416 · 84928c0c8704 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 363 / 448 | 85 | I227 L363 六列原签 52ea90515f69 | I228 L417 · 9dbc62489ffb |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 364 / 449 | 86 | I227 L364 六列原签 c9a845618531 | I228 L418 · adb03829a2df |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 365 / 450 | 87 | I227 L365 六列原签 7b69557ce17c | I228 L419 · 55fa3d83fe6a |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 366 / 451 | 88 | I227 L366 六列原签 45eb7ec172e1 | I228 L420 · 178275aa2817 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 367 / 452 | 89 | I227 L367 六列原签 4c380b82ceff | I228 L421 · ae7e8715de42 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 368 / 453 | 90 | I227 L368 六列原签 d58a1d4f0432 | I228 L422 · b1889205fd6c |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 369 / 454 | 91 | I227 L369 六列原签 b52aa04de51c | I228 L423 · cdca9153451a |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 370 / 455 | 92 | I227 L370 六列原签 9b3d195cb551 | I228 L424 · 1c16f62a876f |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 371 / 456 | 93 | I227 L371 六列原签 68cc54e08dcc | I228 L425 · a76d4b0cdd60 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 372 / 457 | 94 | I227 L372 六列原签 cad2b71bced7 | I228 L426 · fa75247f2958 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 373 / 458 | 95 | I227 L373 六列原签 8e5975ea40ca | I228 L427 · bde118989cec |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 374 / 459 | 96 | I227 L374 六列原签 4fd8eb1e5207 | I228 L428 · 873b97779a51 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 375 / 460 | 97 | I227 L375 六列原签 a7b753b75d56 | I228 L429 · 0a1ab352b8f4 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 376 / 461 | 98 | I227 L376 六列原签 273ee2f7c205 | I228 L430 · 8cb48a893f30 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 377 / 462 | 99 | I227 L377 六列原签 0a8ca5ef8ab2 | I228 L431 · 2072be36b969 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 378 / 463 | 100 | I227 L378 六列原签 7103138e498b | I228 L432 · ea40ac0d1242 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 379 / 464 | 101 | I227 L379 六列原签 8d037297bed7 | I228 L433 · 7a94a38fe901 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 380 / 465 | 102 | I227 L380 六列原签 b2c74553c165 | I228 L434 · bf53be2586ef |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 381 / 466 | 103 | I227 L381 六列原签 f43b3038f7a4 | I228 L435 · e41b6aebbef9 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 382 / 467 | 104 | I227 L382 六列原签 b1c03aeefaae | I228 L436 · d48bd60087b6 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 383 / 468 | 105 | I227 L383 六列原签 40b4fdb4981c | I228 L437 · 0cfbe7684deb |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 384 / 469 | 106 | I227 L384 六列原签 8fc296460645 | I228 L438 · 3db1f73bb76b |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 385 / 470 | 107 | I227 L385 六列原签 68184baf4134 | I228 L439 · abcabf2ff426 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 386 / 471 | 108 | I227 L386 六列原签 5901d6cc6bbf | I228 L440 · d6020685ab47 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 387 / 472 | 109 | I227 L387 六列原签 f06195ca6c18 | I228 L441 · e7932844dada |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 388 / 473 | 110 | I227 L388 六列原签 1f943e07cadc | I228 L442 · 3c0019d07b25 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 389 / 474 | 111 | I227 L389 六列原签 966efd8e2f69 | I228 L443 · 44f0431a4bdf |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 390 / 475 | 112 | I227 L390 六列原签 319ffaab6f76 | I228 L444 · 1760d5da3667 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 391 / 476 | 113 | I227 L391 六列原签 b142c2b8eb1d | I228 L445 · a13d2bc7a300 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 392 / 477 | 114 | I227 L392 六列原签 7cfeef62f440 | I228 L446 · 13fbec19a147 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 393 / 478 | 115 | I227 L393 六列原签 13d427dbcd8a | I228 L447 · bfeca1c7cb7c |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 394 / 479 | 116 | I227 L394 六列原签 3c08ad6e5e1e，OD174.L51-67 56456540ca82 | I228 L448 · ca453ab1192b |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 395 / 480 | 117 | I227 L395 六列原签 a47e01e54b59，OD174.L68-82 4777fd42503f | I228 L449 · 7a354ace7a8c |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 396 / 481 | 118 | I227 L396 六列原签 a43805e54378，OD175.L527-546 f9ae19f9c959 | I228 L450 · 958c94cd7cc9 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 397 / 482 | 119 | I227 L397 六列原签 5e77d4b1ee36，OD175.L547-562 c29f337548a2 | I228 L451 · 87be297d5642 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 398 / 483 | 120 | I227 L398 六列原签 9f838158ea12，OD176.L474-493 81d43d608ab2 | I228 L452 · 7ea693d70408 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 399 / 484 | 121 | I227 L399 六列原签 10aca0bdb13e，OD176.L494-508 3cbbccd83692 | I228 L453 · 1d7ca26ad3e2 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 400 / 485 | 122 | I227 L400 六列原签 fc034deeb444，OD177.L841-875 1adf4dc58399 | I228 L454 · 6f943100c5cf |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 401 / 486 | 123 | I227 L401 六列原签 24845da83b88，OD177.L876-898 9202cfcf5af9 | I228 L455 · 7e00bdea723c |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 402 / 487 | 124 | I227 L402 六列原签 748615037304，OD178.L472-506 588cf47ee207 | I228 L456 · 412c212d0ab2 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 403 / 488 | 125 | I227 L403 六列原签 ce131666334a，OD178.L507-540 a8b895ad6c59 | I228 L457 · 805725d5640b |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 404 / 489 | 126 | I227 L404 六列原签 74a265259659，OD178.L541-569 8cabcfcb68b4 | I228 L458 · f5fa35287d6a |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 405 / 490 | 127 | I227 L405 六列原签 949e0be33ecd，OD178.L570-602 8660d3953c3f | I228 L459 · 9af2f66d31f2 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 406 / 491 | 128 | I227 L406 六列原签 acec2d546e8c，OD179.L733-773 b693c5f7f138 | I228 L460 · a61317f934a4 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 407 / 492 | 129 | I227 L407 六列原签 43e88200b888，OD179.L774-814 731c3e534b2f | I228 L461 · 8c19e7a02675 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 408 / 493 | 130 | I227 L408 六列原签 a8c9157a442f，OD180.L507-545 697552d90a76 | I228 L462 · b95db66626e0 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 409 / 494 | 131 | I227 L409 六列原签 6237b6b9e5b9，OD180.L546-568 26e503ca2de4 | I228 L463 · 72fcfd522b13 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 410 / 495 | 132 | I227 L410 六列原签 8708df8c09da，OD181.L799-853 1ec50249dd4a | I228 L464 · 8478a2b3baf0 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 411 / 496 | 133 | I227 L411 六列原签 10886b82d4ef，OD181.L854-904 589d566503fe | I228 L465 · 28e60b07638b |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 412 / 497 | 134 | I227 L412 六列原签 9cb53cc420e1，OD182.L777-793 2b2c5cde6d76 | I228 L466 · 4e6a1bd32556 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 413 / 498 | 135 | I227 L413 六列原签 17b112157892，OD182.L794-809 111b38787c92 | I228 L467 · 3f81a66f7ff0 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 414 / 499 | 136 | I227 L414 六列原签 96bba68bade0，OD183.L736-754 416366a97e86 | I228 L468 · 7e1d055eacbd |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 415 / 500 | 137 | I227 L415 六列原签 4a447a1f99dc，OD183.L755-770 f4db8f7a5d4a | I228 L469 · bb1225b0cbe2 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 416 / 501 | 138 | I227 L416 六列原签 5d267f9a7331，OD184.L1088-1098 f067e1e05d03 | I228 L470 · d6c90516b9f3 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 417 / 502 | 139 | I227 L417 六列原签 82d8bb99f68f，OD184.L1099-1109 ecd7329838b4 | I228 L471 · d9c346c1d5bf |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 418 / 503 | 140 | I227 L418 六列原签 3daa2f9bf794，OD184.L1110-1120 7955c3a7a7f2 | I228 L472 · 2b8db268822c |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 419 / 504 | 141 | I227 L419 六列原签 1c64b179dc7a，OD185.L1869-1892 bcd81c7cf655 | I228 L473 · 1f01be693827 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 420 / 505 | 142 | I227 L420 六列原签 cb82c8aaecec，OD185.L1893-1908 3e5c74b88cf8 | I228 L474 · b50f96fd0b41 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 421 / 506 | 143 | I227 L421 六列原签 615f821dcebd，OD186.L3733-3748 559cc037ee23 | I228 L475 · 2739b12635c5 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 422 / 507 | 144 | I227 L422 六列原签 9e2c2dccd139，OD186.L3749-3764 742018361e7a | I228 L476 · cf9adbbdebff |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 423 / 508 | 145 | I227 L423 六列原签 47bb0d242f08，OD186.L3765-3781 deff99067b86 | I228 L477 · 8a15c7a08d49 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 424 / 509 | 146 | I227 L424 六列原签 fd5f3a17922f，OD187.L908-923 171c4102cb71 | I228 L478 · 3c4580a9df7a |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 425 / 510 | 147 | I227 L425 六列原签 b40a5c3d0e88，OD187.L924-939 7017848c1caf | I228 L479 · 6080cd6d87d5 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 426 / 511 | 148 | I227 L426 六列原签 0f6301499924，OD188.L930-940 61798bf7a2ff | I228 L480 · 71538c2fd254 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 427 / 512 | 149 | I227 L427 六列原签 775ee2454879，OD188.L941-951 52a8c694e7f2 | I228 L481 · c69789114b21 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 428 / 513 | 150 | I227 L428 六列原签 bd5e5d541178，OD189.L2126-2160 7d91989865cc | I228 L482 · 981dabf3c73d |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 429 / 514 | 151 | I227 L429 六列原签 a8e87786d2d3，OD189.L2161-2189 1bdccdb849c3 | I228 L483 · 0625668136f7 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 430 / 515 | 152 | I227 L430 六列原签 167323319aef，OD190.L913-928 cf4b5504dec9 | I228 L484 · e8ed12beddf6 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 431 / 516 | 153 | I227 L431 六列原签 c101954812bb，OD190.L929-943 e1e5e305c849 | I228 L485 · 986f3dcd655d |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 432 / 517 | 154 | I227 L432 六列原签 a1548de97752，OD191.L1920-1936 b6d773508bb7 | I228 L486 · 8e71be93a533 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 433 / 518 | 155 | I227 L433 六列原签 fc34af969454，OD191.L1937-1951 a0a4c1a9adc5 | I228 L487 · 5399f0cda0df |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 434 / 519 | 156 | I227 L434 六列原签 f2bcb561fb96，OD192.L3353-3399 61ecd11e0dca | I228 L488 · eed23c72b8da |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 435 / 520 | 157 | I227 L435 六列原签 a55b3785cf76，OD192.L3400-3434 e9505acc85e7 | I228 L489 · 043608dbed19 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 436 / 521 | 158 | I227 L436 六列原签 75b0e7d2c61b，OD193.L266 a9a5c78a2bc6 | I228 L490 · 055812f558bc |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 437 / 522 | 159 | I227 L437 六列原签 586a4eb25f67，OD194.L315 68bcd3d05fbc | I228 L491 · 9e4e9fc20adf |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 438 / 523 | 160 | I227 L438 六列原签 82c8f6e035a0，OD195.L233 3ac724bd08d8 | I228 L492 · 56075f7b6fbd |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 439 / 524 | 161 | I227 L439 六列原签 20d55c266cee，OD196.L175 93e9c6b2e554 | I228 L493 · 8f4e60690645 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 440 / 525 | 162 | I227 L440 六列原签 a7d13584ed56，OD197.L252 44a31fb5f001 | I228 L494 · 3036b0435ac5 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 441 / 526 | 163 | I227 L441 六列原签 c48a49beffaf，OD198.L418 9850985475bc | I228 L495 · a96a70b91f2b |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 442 / 527 | 164 | I227 L442 六列原签 65b5b79a2265，OD199.L170 48c16976fc83 | I228 L496 · d7a62f06410a |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 443 / 528 | 165 | I227 L443 六列原签 277747adfd1b，OD200.L166 cbcc3514c58f | I228 L497 · 677687c9d0dc |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 444 / 529 | 166 | I227 L444 六列原签 fd8a5a68ed92，OD201.L174 c6c452515dd3 | I228 L498 · ae7e23806148 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 445 / 530 | 167 | I227 L445 六列原签 d18a690b0985，OD202.L148 871cf9a129ed | I228 L499 · 54d51fda7ddf |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 446 / 531 | 168 | I227 L446 六列原签 12880a863ead，OD203.L152 e3c29607255d | I228 L500 · 485c84d251ba |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 447 / 532 | 169 | I227 L447 六列原签 64b172268ded，OD204.L158 84abf0e32ef0 | I228 L501 · 6cb3e4fd6044 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 448 / 533 | 170 | I227 L448 六列原签 5a186990b770，OD205.L167 e8652db29612 | I228 L502 · e92f63b1b112 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 449 / 534 | 171 | I227 L449 六列原签 dae417e0f383，OD206.L683 7e915d0869d8 | I228 L503 · 9cf82e9ce1b2 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 450 / 535 | 172 | I227 L450 六列原签 9524d6588a36，OD207.L1209-1328 8ed20b9ab9c6 | I228 L504 · a3dafe1f164b |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 451 / 536 | 173 | I227 L451 六列原签 99f5476c1c15 | I228 L505 · 45f1d2850d76 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 452 / 537 | 174 | I227 L452 六列原签 5ae5047a79e2 | I228 L506 · a6f94e2ef503 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 453 / 538 | 175 | I227 L453 六列原签 f9d775bfd8f0 | I228 L507 · 1910fc50634e |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 454 / 539 | 176 | I227 L454 六列原签 39753dbf1fe5，OD208.L5841 dfd7258f4f33 | I228 L508 · 3fe51400a837 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 455 / 540 | 177 | I227 L455 六列原签 691fbac680b3 | I228 L509 · b93b89976e9d |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 456 / 541 | 178 | I227 L456 六列原签 d6bdea53b932 | I228 L510 · c6c972d9e43c |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 457 / 542 | 179 | I227 L457 六列原签 19399694c9a3 | I228 L511 · 6fad5a41bf29 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 458 / 543 | 180 | I227 L458 六列原签 c9db77394405，OD209.L1210 3e8e152ad43e | I228 L512 · 56362a36b091 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 459 / 544 | 181 | I227 L459 六列原签 9d5c377d2bdc | I228 L513 · 9e49243749d6 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 460 / 545 | 182 | I227 L460 六列原签 7a87caf089e4 | I228 L514 · d52c149896a0 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 461 / 546 | 183 | I227 L461 六列原签 986ea8cdf33c，OD210.L187 dc942d988a7c | I228 L515 · 1d25a85e134f |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 462 / 547 | 184 | I227 L462 六列原签 540107be7202 | I228 L516 · 88e79c91e28f |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 463 / 548 | 185 | I227 L463 六列原签 8ed485269c00 | I228 L517 · abe47258fc00 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 464 / 549 | 186 | I227 L464 六列原签 b2e48aa0ff4b | I228 L518 · 7243a8161d7c |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 465 / 550 | 187 | I227 L465 六列原签 0c6dba779cdc，OD211.L201 21e8c5561356 | I228 L519 · 4164156df59f |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 466 / 551 | 188 | I227 L466 六列原签 14e45c68cdf5 | I228 L520 · 0e90524e5d8a |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 467 / 552 | 189 | I227 L467 六列原签 3e9a688ec9c7 | I228 L521 · 7eb37029d0dd |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 468 / 553 | 190 | I227 L468 六列原签 2339a43a3ade | I228 L522 · ac7f627ba166 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 469 / 554 | 191 | I227 L469 六列原签 2ce5507a3de7，OD212.L505 619b032fd771 | I228 L523 · d30eac612046 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 470 / 555 | 192 | I227 L470 六列原签 504584b74557 | I228 L524 · 4ef769f76225 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 471 / 556 | 193 | I227 L471 六列原签 5d20faa6de28 | I228 L525 · b6e5695846c4 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 472 / 557 | 194 | I227 L472 六列原签 f35a9eb6baa9 | I228 L526 · 2d9aaff7b29f |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 473 / 558 | 195 | I227 L473 六列原签 812a350c980b，OD213.L1976 3bf4e4068767 | I228 L527 · 68c2eb18a521 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 474 / 559 | 196 | I227 L474 六列原签 26822e363963 | I228 L528 · fb832cfc8f83 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 475 / 560 | 197 | I227 L475 六列原签 7567b69d4466 | I228 L529 · b9693ba17c9f |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 476 / 561 | 198 | I227 L476 六列原签 8d2dd6df0819 | I228 L530 · f301f40dec51 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 477 / 562 | 199 | I227 L477 六列原签 3d339d3f977c，OD214.L3200 7c7ff8eb5892 | I228 L531 · 4b4954752f98 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 478 / 563 | 200 | I227 L478 六列原签 079e4455714a | I228 L532 · 4b8b74004fdb |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 479 / 564 | 201 | I227 L479 六列原签 a282faf4faa6 | I228 L533 · a84ddcf40bb9 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 480 / 565 | 202 | I227 L480 六列原签 9d74dd3e04b7，D215.L4917 694ff0864d25 | I228 L534 · ec6eb68c460a |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 481 / 566 | 203 | I227 L481 六列原签 f990047b549d | I228 L535 · 2037fd2ebdf7 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 482 / 567 | 204 | I227 L482 六列原签 985b9b00c665 | I228 L536 · 7338c0450d97 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 483 / 568 | 205 | I227 L483 六列原签 74de4f062c98 | I228 L537 · 96e1b7ac1ce3 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 484 / 569 | 206 | I227 L484 六列原签 8c74e1197487 | I228 L538 · 96f7697af13d |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 485 / 570 | 207 | I227 L485 六列原签 d7ae434a2dfc，D216.L3735 f5251389869a | I228 L539 · e2187fa37c60 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 486 / 571 | 208 | I227 L486 六列原签 52ee5b53ad69 | I228 L540 · c6725f083609 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 487 / 572 | 209 | I227 L487 六列原签 fba026328323 | I228 L541 · e3db50a90b71 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 488 / 573 | 210 | I227 L488 六列原签 60a8ee7260a0，D217.L117 7bfa733e546e | I228 L542 · c6b6f457f6cc |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 489 / 574 | 211 | I227 L489 六列原签 1db0bc3f81e6 | I228 L543 · a4a3cbd90226 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 490 / 575 | 212 | I227 L490 六列原签 1bb1c92f6c9d | I228 L544 · 15cb7b8f29fc |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 491 / 576 | 213 | I227 L491 六列原签 b3882842128e | I228 L545 · 433cfc4f427e |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 492 / 577 | 214 | I227 L492 六列原签 0d3180b01eb6，D218.L461 4f0134a95f8c | I228 L546 · 0aa06ac01327 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 493 / 578 | 215 | I227 L493 六列原签 1754bedf20fa | I228 L547 · d09552478a49 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 494 / 579 | 216 | I227 L494 六列原签 5c8ac161ad33 | I228 L548 · 2949ffdd397a |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 495 / 580 | 217 | I227 L495 六列原签 653db5ee180a | I228 L549 · 6862b53149ab |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 496 / 581 | 218 | I227 L496 六列原签 7d63f9abc4d0，D219.L469 c4fbd28055fc | I228 L550 · 16030c42168a |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 497 / 582 | 219 | I227 L497 六列原签 d462e9876e5c | I228 L551 · 1ccce25f5b4b |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 498 / 583 | 220 | I227 L498 六列原签 ff05dd193896 | I228 L552 · 13c734c5ab57 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 499 / 584 | 221 | I227 L499 六列原签 60a21af6e938 | I228 L553 · 79f225f80c23 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 500 / 585 | 222 | I227 L500 六列原签 bad75eb0cf4c，D220.L118 1f37f2fb67bd | I228 L554 · 7b4f59237d84 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 501 / 586 | 223 | I227 L501 六列原签 dd5922753e3f | I228 L555 · 0d7fdc582e00 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 502 / 587 | 224 | I227 L502 六列原签 b701a9e6a23a | I228 L556 · 0c3e55307fae |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 503 / 588 | 225 | I227 L503 六列原签 eb06c5f82f54 | I228 L557 · a63b033c101d |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 504 / 589 | 226 | I227 L504 六列原签 b826a183c389，D221.L302 f2f9f8742b97 | I228 L558 · d70cce3ad2a4 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 505 / 590 | 227 | I227 L505 六列原签 21fc945045c2 | I228 L559 · 4469f7cc171a |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 506 / 591 | 228 | I227 L506 六列原签 b6303489c4e7 | I228 L560 · fde59e6ced0b |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 507 / 592 | 229 | I227 L507 六列原签 ab0b19803076，D222.L367 83d85f2133a7 | I228 L561 · 4768e91ba884 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 508 / 593 | 230 | I227 L508 六列原签 2f1e372fc6ac | I228 L562 · bd7391391a94 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 509 / 594 | 231 | I227 L509 六列原签 83d577db1219，D223.L395 7aa15f6b03a5 | I228 L563 · b28043b16b5d |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 510 / 595 | 232 | I227 L510 六列原签 cb378be0a539 | I228 L564 · 8a99e3341796 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 511 / 596 | 233 | I227 L511 六列原签 8cea4fadc1ca，D224.L416 6e3d503a5491 | I228 L565 · 53fe9a884bd9 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 512 / 597 | 234 | I227 L512 六列原签 d71ba16c21ab | I228 L566 · 85bd90189766 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 513 / 598 | 235 | I227 L513 六列原签 815bf55c1381，D225.L40 f7ae2f8afa7d | I228 L567 · b3332ebc9688 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 514 / 599 | 236 | I227 L514 六列原签 2f618dacb08a | I228 L568 · b3330638a820 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 515 / 600 | 237 | I227 L515 六列原签 9df767bf73c2，D226.L43 bc1f93b071ab | I228 L569 · b42361a71488 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 本次签闭 | 516 / 601 | 238 | I227 L516 六列原签 74478b8bed34 | I228 L570 · c8ff377e38d8 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 本次签闭 | 517 / 602 | 239 | I227 L517 六列原签 af8f32f92144 | I228 L571 · a93e49745c6f |
| MyOS2:227:U227-01 | 维持技术待证 | 本批新增技术待证 | 518 / 603 | 240 | I227 L518 六列原签 8f750509a0c2，D227.L41 5a277a45ec9c | I228 L572 · 6323910627f3 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 本次签闭 | 本批新增开放文档 | 519 / 604 | 241 | I227 L519 六列原签 a9bf622e2fac，T228 L33、D228 L38 各七笔补正 | I228 L573 · c96a51bb4cc2 |
| MyOS2:228:U228-01 | 本批新增技术待证 | 作者首登 | — | 43 | FIRST228 L7 首时、L15–22 权限实证；冻结六样 | I228 L574 · 768e59f0fcca |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 本批新增开放文档 | 本席首登 | — | 本审 | T/E L28–29、D L27、FIRST228 两个构建条件原窗 | I228 L575 · 968ba07bbf5c |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 本批新增开放文档 | 本席首登 | — | 本审 | M L26 规范原件 RULE01–16 的 ref 与 version 同为短提交 | I228 L576 · a6524d0821a4 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 本批新增开放文档 | 本席首登 | — | 本审 | M L28–29、32，T/E L28–29、E L41 比较时标待登记 | I228 L577 · 7669990881ab |

合计维持已闭 117、本次签闭 1、维持技术待证 77、本批新增技术待证 1、本批新增开放文档 3。D228 作者原冻结末行 L389 的 b5914c84958f、作者实签 L390 的 3c7cf68c3208 各自保留。229 的起账 118/3/78/199。作者没有独审签闭权；如无真实增量保持该实数，有增量依原类型和取得时点另列作者冻结与未来独审后计数。
以下根表逐一回到原件字段。旧 77 行的 D228 /technical_gates/{ID} 保留各自 original、root_fields、original_roles、original_role_missing、first_recorded_fields、first_recorded_time_availability、explicit_boolean_zero_empty、direct_gate_fields、original_parent、sibling_witnesses 和 original_signatures 的实有结构。以原件实际键为准。D228 L321–374 的 /original_source_signatures/{源键} 另存首件签名的规范键、原类型、容器大小及原行。读者从本合同的固定来源目录直接重开首件，按根表提取节点，再核相应原角色与原时间。

| 限定技术门 | 直接原件 / 固定提交 | 根键 | 首件原窗 B/LF/CR/TAB · SHA | 根类型/字段数 · 值 SHA | 旧消费索引 / 后审定位 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 @ b1399c949365 | `/evidence_boundaries/0` | L51–67 · 616/17/0/0 · 56456540ca82 | dict/10 · 8f7f3b7c4389 | D228 L243 648de70d43ab / I228 L295 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 @ b1399c949365 | `/evidence_boundaries/1` | L68–82 · 684/15/0/0 · 4777fd42503f | dict/10 · dd82110248ee | D228 L244 1c6e2efeed43 / I228 L296 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 @ 3221fd6694e9 | `/evidence_boundaries/0` | L527–546 · 828/20/0/0 · f9ae19f9c959 | dict/11 · f61fb0ce4690 | D228 L245 76898d6a2515 / I228 L297 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 @ 3221fd6694e9 | `/evidence_boundaries/1` | L547–562 · 718/16/0/0 · c29f337548a2 | dict/10 · 47066cde47cb | D228 L246 51089106a4c2 / I228 L298 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 @ bebc77514916 | `/evidence_boundaries/0` | L474–493 · 788/20/0/0 · 81d43d608ab2 | dict/10 · 54a253f60c28 | D228 L247 c99648ba8bec / I228 L299 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 @ bebc77514916 | `/evidence_boundaries/1` | L494–508 · 727/15/0/0 · 3cbbccd83692 | dict/10 · 8df9cbf6797d | D228 L248 d54b2d1c4922 / I228 L300 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 @ b96fa017a84c | `/evidence_boundaries/0` | L841–875 · 1103/35/0/0 · 1adf4dc58399 | dict/11 · 8ca506a36211 | D228 L249 50c99669f3ab / I228 L301 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 @ b96fa017a84c | `/evidence_boundaries/1` | L876–898 · 1005/23/0/0 · 9202cfcf5af9 | dict/11 · 9171b2985fd6 | D228 L250 5b515bdc9ca4 / I228 L302 |
| MyOS2:178:U178-01 | OD178 @ 44222d7c168a | `/evidence_boundaries/0` | L472–506 · 1265/35/0/0 · 588cf47ee207 | dict/12 · 2bd643613bef | D228 L251 64c66384554f / I228 L303 |
| MyOS2:178:U178-02 | OD178 @ 44222d7c168a | `/evidence_boundaries/1` | L507–540 · 1218/34/0/0 · a8b895ad6c59 | dict/12 · 116441e01f78 | D228 L252 c698b480e391 / I228 L304 |
| MyOS2:178:U178-03 | OD178 @ 44222d7c168a | `/evidence_boundaries/2` | L541–569 · 1058/29/0/0 · 8cabcfcb68b4 | dict/12 · e72d0750ef4d | D228 L253 80e96c5f1990 / I228 L305 |
| MyOS2:178:U178-04 | OD178 @ 44222d7c168a | `/evidence_boundaries/3` | L570–602 · 1175/33/0/0 · 8660d3953c3f | dict/12 · bfa745a2b46e | D228 L254 c1b42e8e9f8d / I228 L306 |
| MyOS2:179:U179-01 | OD179 @ 6ffe327fdab7 | `/current_evidence_boundaries/0` | L733–773 · 1373/41/0/0 · b693c5f7f138 | dict/11 · 4a7a30f5305e | D228 L255 27c6a5377278 / I228 L307 |
| MyOS2:179:U179-02 | OD179 @ 6ffe327fdab7 | `/current_evidence_boundaries/1` | L774–814 · 1250/41/0/0 · 731c3e534b2f | dict/11 · 39b9bd87383a | D228 L256 066518500884 / I228 L308 |
| MyOS2:180:U180-01 | OD180 @ 341c0ed276d6 | `/new_technical_items/0` | L507–545 · 1074/39/0/0 · 697552d90a76 | dict/11 · 995ce3ec923b | D228 L257 78d0b434cd18 / I228 L309 |
| MyOS2:180:U180-02 | OD180 @ 341c0ed276d6 | `/new_technical_items/1` | L546–568 · 872/23/0/0 · 26e503ca2de4 | dict/11 · e924ed2b54f8 | D228 L258 651a28ae4613 / I228 L310 |
| MyOS2:181:U181-01 | OD181 @ f604678d9ef1 | `/new_technical_gaps/0` | L799–853 · 1571/55/0/0 · 1ec50249dd4a | dict/12 · 9c8e65a25001 | D228 L259 2c66d090a13a / I228 L311 |
| MyOS2:181:U181-02 | OD181 @ f604678d9ef1 | `/new_technical_gaps/1` | L854–904 · 1463/51/0/0 · 589d566503fe | dict/11 · c7e1dbd6eae1 | D228 L260 45de683b4d8f / I228 L312 |
| MyOS2:182:U182-01 | OD182 @ 792c5000c8c5 | `/new_technical_gaps/0` | L777–793 · 720/17/0/0 · 2b2c5cde6d76 | dict/11 · f9f47b6a7550 | D228 L261 ec7d711c2f3b / I228 L313 |
| MyOS2:182:U182-02 | OD182 @ 792c5000c8c5 | `/new_technical_gaps/1` | L794–809 · 840/16/0/0 · 111b38787c92 | dict/11 · 3d3788020dbc | D228 L262 499d0287ed2b / I228 L314 |
| MyOS2:183:U183-01 | OD183 @ e6afac9fce0a | `/new_technical_gaps/0` | L736–754 · 937/19/0/0 · 416366a97e86 | dict/11 · 0afb35d5afb4 | D228 L263 7cb60165f276 / I228 L315 |
| MyOS2:183:U183-02 | OD183 @ e6afac9fce0a | `/new_technical_gaps/1` | L755–770 · 929/16/0/0 · f4db8f7a5d4a | dict/11 · ca4b72d80ce2 | D228 L264 d734f6a29f21 / I228 L316 |
| MyOS2:184:U184-01 | OD184 @ 2c5f2b3a0c4c | `/new_technical_gaps/0` | L1088–1098 · 728/11/0/0 · f067e1e05d03 | dict/11 · 8606b5863a0a | D228 L265 315641e101ea / I228 L317 |
| MyOS2:184:U184-02 | OD184 @ 2c5f2b3a0c4c | `/new_technical_gaps/1` | L1099–1109 · 823/11/0/0 · ecd7329838b4 | dict/11 · 722b5a6623c7 | D228 L266 0303c2fd1fda / I228 L318 |
| MyOS2:184:U184-03 | OD184 @ 2c5f2b3a0c4c | `/new_technical_gaps/2` | L1110–1120 · 742/11/0/0 · 7955c3a7a7f2 | dict/11 · f149f8e51306 | D228 L267 5bbe0a3833f1 / I228 L319 |
| MyOS2:185:U185-01 | OD185 @ 3e453ef865ee | `/new_technical_gaps/0` | L1869–1892 · 805/24/0/0 · bcd81c7cf655 | dict/11 · bb24931b2e8d | D228 L268 8e057ccfb333 / I228 L320 |
| MyOS2:185:U185-02 | OD185 @ 3e453ef865ee | `/new_technical_gaps/1` | L1893–1908 · 769/16/0/0 · 3e5c74b88cf8 | dict/11 · 1d3bf9bb6518 | D228 L269 3271254847e6 / I228 L321 |
| MyOS2:186:U186-01 | OD186 @ a920ec4d1014 | `/new_technical_gaps/0` | L3733–3748 · 690/16/0/0 · 559cc037ee23 | dict/11 · 59eb2c2532dc | D228 L270 e5351f668b9b / I228 L322 |
| MyOS2:186:U186-02 | OD186 @ a920ec4d1014 | `/new_technical_gaps/1` | L3749–3764 · 700/16/0/0 · 742018361e7a | dict/11 · e186bf0abdf6 | D228 L271 1bc9f10e7b4a / I228 L323 |
| MyOS2:186:U186-03 | OD186 @ a920ec4d1014 | `/new_technical_gaps/2` | L3765–3781 · 696/17/0/0 · deff99067b86 | dict/11 · 4616ba43d896 | D228 L272 8caf4dc8da1f / I228 L324 |
| MyOS2:187:U187-01 | OD187 @ c7ec472fb901 | `/new_technical_gaps/0` | L908–923 · 627/16/0/0 · 171c4102cb71 | dict/11 · b663144fe8c9 | D228 L273 bc7d19647cdd / I228 L325 |
| MyOS2:187:U187-02 | OD187 @ c7ec472fb901 | `/new_technical_gaps/1` | L924–939 · 716/16/0/0 · 7017848c1caf | dict/11 · 35096968716b | D228 L274 80adf93b9f13 / I228 L326 |
| MyOS2:188:U188-01 | OD188 @ 40460128d004 | `/new_technical_gaps/0` | L930–940 · 737/11/0/0 · 61798bf7a2ff | dict/11 · 38f414ec9979 | D228 L275 b1e5ca7c3600 / I228 L327 |
| MyOS2:188:U188-02 | OD188 @ 40460128d004 | `/new_technical_gaps/1` | L941–951 · 762/11/0/0 · 52a8c694e7f2 | dict/11 · d2ef394cb780 | D228 L276 7df00740eba8 / I228 L328 |
| MyOS2:189:U189-01 | OD189 @ e8a607809191 | `/new_technical_gaps/0` | L2126–2160 · 1445/35/0/0 · 7d91989865cc | dict/11 · 637a16f5c419 | D228 L277 32cf33724ff1 / I228 L329 |
| MyOS2:189:U189-02 | OD189 @ e8a607809191 | `/new_technical_gaps/1` | L2161–2189 · 1266/29/0/0 · 1bdccdb849c3 | dict/11 · 5f438cc55ea1 | D228 L278 43c72400d06d / I228 L330 |
| MyOS2:190:U190-01 | OD190 @ 06c13a4e7176 | `/new_technical_gaps/0` | L913–928 · 1689/16/0/0 · cf4b5504dec9 | dict/11 · b8d34f9f2787 | D228 L279 afc27a16d24b / I228 L331 |
| MyOS2:190:U190-02 | OD190 @ 06c13a4e7176 | `/new_technical_gaps/1` | L929–943 · 1708/15/0/0 · e1e5e305c849 | dict/11 · 140f472a0385 | D228 L280 fe26c838b4a4 / I228 L332 |
| MyOS2:191:U191-01 | OD191 @ bca848e9ff22 | `/new_technical_gaps/0` | L1920–1936 · 1888/17/0/0 · b6d773508bb7 | dict/11 · bb9c87e3c93e | D228 L281 1370f8a8412f / I228 L333 |
| MyOS2:191:U191-02 | OD191 @ bca848e9ff22 | `/new_technical_gaps/1` | L1937–1951 · 1744/15/0/0 · a0a4c1a9adc5 | dict/11 · 5e438a401f48 | D228 L282 59e020a1bc57 / I228 L334 |
| MyOS2:192:U192-01 | OD192 @ 5d728b2a17cd | `/new_technical_gaps/0` | L3353–3399 · 1850/47/0/0 · 61ecd11e0dca | dict/11 · 27fa5756e9f5 | D228 L283 ea1002e87525 / I228 L335 |
| MyOS2:192:U192-02 | OD192 @ 5d728b2a17cd | `/new_technical_gaps/1` | L3400–3434 · 1683/35/0/0 · e9505acc85e7 | dict/11 · a6d53dc8e1b7 | D228 L284 8cc06330a395 / I228 L336 |
| MyOS2:193:U193-01 | OD193 @ 6d5a42f56122 | `/new_technical_gaps/0` | L266 · 1363/1/0/0 · a9a5c78a2bc6 | dict/11 · 7706402024c7 | D228 L285 4fd68b7922d9 / I228 L337 |
| MyOS2:194:U194-01 | OD194 @ 1c334a46913b | `/new_technical_gaps/0` | L315 · 1366/1/0/0 · 68bcd3d05fbc | dict/11 · 490b3f3690c5 | D228 L286 6305d999950f / I228 L338 |
| MyOS2:195:U195-01 | OD195 @ 5609a30d6b6b | `/new_technical_gaps/0` | L233 · 921/1/0/0 · 3ac724bd08d8 | dict/11 · a0cc8aa31ed4 | D228 L287 b0c37ef0dee9 / I228 L339 |
| MyOS2:196:U196-01 | OD196 @ c1f4a50dcee0 | `/new_technical_gaps/0` | L175 · 856/1/0/0 · 93e9c6b2e554 | dict/11 · aedf8ebdd52e | D228 L288 6ead0180c5ab / I228 L340 |
| MyOS2:197:U197-01 | OD197 @ cc6afad68774 | `/new_technical_gaps/0` | L252 · 974/1/0/0 · 44a31fb5f001 | dict/12 · e8ee4ff11fdf | D228 L289 629e284fd869 / I228 L341 |
| MyOS2:198:U198-01 | OD198 @ b726e21576be | `/new_technical_gaps/0` | L418 · 1708/1/0/0 · 9850985475bc | dict/14 · 2513944c48ee | D228 L290 33b6f7c3e1b8 / I228 L342 |
| MyOS2:199:U199-01 | OD199 @ e0e958f2f59d | `/new_technical_gaps/0` | L170 · 3799/1/0/0 · 48c16976fc83 | dict/13 · 343279a3e580 | D228 L291 aa792829c547 / I228 L343 |
| MyOS2:200:U200-01 | OD200 @ 1e3cea1b4afd | `/new_technical_gaps/0` | L166 · 1021/1/0/0 · cbcc3514c58f | dict/9 · 8b256f7bd3bd | D228 L292 1840c5cd5661 / I228 L344 |
| MyOS2:201:U201-01 | OD201 @ 98129d5da5ed | `/new_technical_gaps/0` | L174 · 1414/1/0/0 · c6c452515dd3 | dict/10 · 14e2fa89b303 | D228 L293 d48fda5e3b19 / I228 L345 |
| MyOS2:202:U202-01 | OD202 @ 477102a8ac40 | `/new_technical_gaps/0` | L148 · 3405/1/0/0 · 871cf9a129ed | dict/9 · 29f61b4e34aa | D228 L294 576db654ac71 / I228 L346 |
| MyOS2:203:U203-01 | OD203 @ a057d8d960e4 | `/new_technical_gaps/0` | L152 · 6092/1/0/0 · e3c29607255d | dict/11 · 0bbd90029865 | D228 L295 d8247c3f95ae / I228 L347 |
| MyOS2:204:U204-01 | OD204 @ 37f4f7283f87 | `/new_technical_gaps/0` | L158 · 14133/1/0/0 · 84abf0e32ef0 | dict/12 · 1a4c5948d3ad | D228 L296 d852a667aecb / I228 L348 |
| MyOS2:205:U205-01 | OD205 @ 8a36a195b4bd | `/new_technical_gaps/0` | L167 · 13488/1/0/0 · e8652db29612 | dict/12 · 61720fa0d28d | D228 L297 86a22ee91291 / I228 L349 |
| MyOS2:206:U206-01 | OD206 @ f0a53e9be8cc | `/new_technical_gaps/0` | L683 · 7179/1/0/0 · 7e915d0869d8 | dict/12 · c32441ab899a | D228 L298 a233f2070fad / I228 L350 |
| MyOS2:207:U207-01 | OD207 @ b95a7b943914 | `/new_technical_gaps/0` | L1209–1328 · 3923/120/0/0 · 8ed20b9ab9c6 | dict/10 · 6845e27c2a60 | D228 L299 458355e48d76 / I228 L351 |
| MyOS2:208:U208-01 | OD208 @ 00c3e397cfe8 | `/history_records/129` | L5841 · 2716/1/0/0 · dfd7258f4f33 | dict/10 · d33f818b71f6 | D228 L300 5dc4e957dc16 / I228 L352 |
| MyOS2:209:U209-01 | OD209 @ c1aa06f3db5c | `/new_technical_gaps/0` | L1210 · 4649/1/0/0 · 3e8e152ad43e | dict/9 · f1b39a7eff9f | D228 L301 1a2f54f47b20 / I228 L353 |
| MyOS2:210:U210-01 | OD210 @ 70ec23a6e021 | `/new_technical_gaps/0` | L187 · 8498/1/0/0 · dc942d988a7c | dict/10 · 004ea9dcd936 | D228 L302 7cf4c2439a81 / I228 L354 |
| MyOS2:211:U211-01 | OD211 @ 65bdd0f9361d | `/new_technical_gap` | L201 · 27090/1/0/0 · 21e8c5561356 | dict/10 · 8c43b93fa768 | D228 L303 8a95d34b1059 / I228 L355 |
| MyOS2:212:U212-01 | OD212 @ 3c125777367a | `/new_technical_gap` | L505 · 12501/1/0/0 · 619b032fd771 | dict/11 · fa51fb59e969 | D228 L304 e9f579f4add9 / I228 L356 |
| MyOS2:213:U213-01 | OD213 @ ec37b2660cd3 | `/new_technical_gap` | L1976 · 17599/1/0/0 · 3bf4e4068767 | dict/10 · db310495dc9a | D228 L305 a29d4c17a397 / I228 L357 |
| MyOS2:214:U214-01 | OD214 @ ab5082b86f47 | `/new_technical_gap/gates` | L3200 · 893/1/0/0 · 7c7ff8eb5892 | dict/10 · 79308c4196e0 | D228 L306 1c8b6c277412 / I228 L358 |
| MyOS2:215:U215-01 | D215 @ db74f81d30f9 | `/new_technical_gap/gate` | L4917 · 868/1/0/0 · 694ff0864d25 | dict/10 · b66822d9a2f5 | D228 L307 174fbbd94638 / I228 L359 |
| MyOS2:216:U216-01 | D216 @ d4b4805b5cd6 | `/new_technical_gap` | L3735 · 944/1/0/0 · f5251389869a | dict/11 · 7b4d3df48b24 | D228 L308 bcf1ac5db316 / I228 L360 |
| MyOS2:217:U217-01 | D217 @ aac6ed240413 | `/new_technical_gap` | L117 · 1164/1/0/0 · 7bfa733e546e | dict/14 · 60fb208fa4f6 | D228 L309 6a5a1ac410b2 / I228 L361 |
| MyOS2:218:U218-01 | D218 @ de0a3519c60a | `/new_technical_gap` | L461 · 1218/1/0/0 · 4f0134a95f8c | dict/15 · a4b5f1e9db81 | D228 L310 2aa81e1d62bd / I228 L362 |
| MyOS2:219:U219-01 | D219 @ 10f03c00a907 | `/new_technical_gap` | L469 · 1121/1/0/0 · c4fbd28055fc | dict/15 · 867cf2a232e8 | D228 L311 85368037e292 / I228 L363 |
| MyOS2:220:U220-01 | D220 @ b66fb134d84a | `/new_technical_gap` | L118 · 1143/1/0/0 · 1f37f2fb67bd | dict/15 · a315c367aeaf | D228 L312 ee9d2ea2d331 / I228 L364 |
| MyOS2:221:U221-01 | D221 @ 9810123f7254 | `/new_technical_gap` | L302 · 1664/1/0/0 · f2f9f8742b97 | dict/20 · 6f925db0a783 | D228 L313 24d0f2f7be19 / I228 L365 |
| MyOS2:222:U222-01 | D222 @ bff88e261b48 | `/new_technical_gap` | L367 · 2003/1/0/0 · 83d85f2133a7 | dict/20 · a6084042f26a | D228 L314 f7d2766555b4 / I228 L366 |
| MyOS2:223:U223-01 | D223 @ f87b6085b1a0 | `/new_technical_gap` | L395 · 18464/1/0/0 · 7aa15f6b03a5 | dict/22 · 05a2b4941f9f | D228 L315 4bc644d7ad73 / I228 L367 |
| MyOS2:224:U224-01 | D224 @ 1031eea0aeac | `/new_technical_gap` | L416 · 23967/1/0/0 · 6e3d503a5491 | dict/22 · 73074900d600 | D228 L316 20752b125695 / I228 L368 |
| MyOS2:225:U225-01 | D225 @ edd14796a535 | `/new_technical_gap` | L40 · 23533/1/0/0 · f7ae2f8afa7d | dict/22 · 1084b4edd2c7 | D228 L317 fddf2c668027 / I228 L369 |
| MyOS2:226:U226-01 | D226 @ 24f58445072b | `/new_technical_gap` | L43 · 28559/1/0/0 · bc1f93b071ab | dict/22 · 211c5fea6056 | D228 L318 803e5f004a71 / I228 L370 |
| MyOS2:227:U227-01 | D227 @ 4e2486c25b41 | `/new_technical_gap` | L41 · 24401/1/0/0 · 5a277a45ec9c | dict/20 · 9251654122be | D228 L319 19afc6b6ac4d / I228 L371 |
| MyOS2:228:U228-01 | D228 @ 653a77340578 | `/new_technical_gap` | L43 · 19209/1/0/0 · b6be043c02b3 | dict/20 · 03c696df0804 | D228 L44 c693fa6b7c59 / FIRST228 L1–6223 / I228 L574 |

旧 77 根共 928 个直接字段，54 份首件的签名索引有 446 字段；第 78 根另有 20 个直接字段，发布根共 948 个直接字段。真实的嵌套门、原父节点、同级样本、显式 false、0、空集合、角色缺项及原文件签时均按各自表示保留。OD208 /history_records/129、OD214 /new_technical_gap/gates、D215 /new_technical_gap/gate 保留具体路径。没有独立首时的旧项按既存签名定位。对授权、待证、重开、静态阻断、运行阻断、见证等分别登记实有、无原项或另存的位置；文档签闭不改变技术门。
以下委托方仓库均为 08822407d/MyOS2，共用完整 ref refs/remotes/origin/claude/dazzling-cori-q0dnyt。逐行的提交固定原对象，路径相对于该仓库。前 54 个签名目录行来自 D228，最后一行在 D228 本件。FIRST228 另见前面的逻辑原件行。

| 首件 | 固定提交 | 仓库相对路径 | Blob / 文件 SHA | B/LF/CR/TAB | 签名入口与字段数或键 |
| --- | --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | c81b9a45724b / 398b6196d06c | 3411/84/0/0 | D228 L321 441093aa5232 / 5 |
| OD175 | 3221fd6694e9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | a66a6c581707 / 5ecce74e398f | 19412/562/0/0 | D228 L322 666f10ae30e2 / 6 |
| OD176 | bebc77514916 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | 77c1375c5c4a / 28dcd06f772c | 16324/511/0/0 | D228 L323 1576bd489a91 / 6 |
| OD177 | b96fa017a84c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | 49c4f06742a6 / f79eb0bea32a | 25375/901/0/0 | D228 L324 881193f34596 / 6 |
| OD178 | 44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | c55110b0bba0 / e3422e41eb11 | 27938/952/0/0 | D228 L325 ec01e7391ce0 / 6 |
| OD179 | 6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 0366cee79d7c / 1aa7483a310e | 27675/833/0/0 | D228 L326 ef28e644c5d3 / 9 |
| OD180 | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | 441fb44a45b7 / f493b3e6e9e5 | 16136/568/0/0 | D228 L327 0ec1fdcaf7d9 / 9 |
| OD181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | 3dc3a8a1770b / aa103613d1de | 31409/904/0/0 | D228 L328 0d0b80854c0c / 9 |
| OD182 | 792c5000c8c5 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | e4507e5d6c53 / cc9d65f15dd7 | 33042/821/0/0 | D228 L329 ff0608837abb / 9 |
| OD183 | e6afac9fce0a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e9a32ec83af6 / f90cf6343285 | 35447/783/0/0 | D228 L330 abf48689063d / 9 |
| OD184 | 2c5f2b3a0c4c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | 54639bb4ce70 / ecb6348da76a | 47082/1135/0/0 | D228 L331 5ab683b95aba / 9 |
| OD185 | 3e453ef865ee | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | b0868cf01fcd / ac18921c7d91 | 62106/1921/0/0 | D228 L332 d074bdbe63fd / 9 |
| OD186 | a920ec4d1014 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | 56094b21993c / f10fc78cfaee | 113657/3794/0/0 | D228 L333 5c315cb75d79 / 9 |
| OD187 | c7ec472fb901 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | 9e1ff679245e / ccc0bdf06a36 | 43125/951/0/0 | D228 L334 b8d427206837 / 9 |
| OD188 | 40460128d004 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | a7234c53395b / 40c213b784e2 | 45338/955/0/0 | D228 L335 270471146710 / 9 |
| OD189 | e8a607809191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | cbf9e9cb4833 / 9a332a0f31e3 | 81932/2201/0/0 | D228 L336 1fb50494f2a5 / 9 |
| OD190 | 06c13a4e7176 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | d96df92b3c61 / 4c0e6b702b99 | 82973/945/0/0 | D228 L337 0167d0a00d99 / 9 |
| OD191 | bca848e9ff22 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | d4d815625f1d / e15fc8599a69 | 111371/1953/0/0 | D228 L338 c493e1a6c8a2 / 9 |
| OD192 | 5d728b2a17cd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | 58841c9fb573 / b01ced01cebc | 156313/3443/0/0 | D228 L339 5ee7e61b992c / 9 |
| OD193 | 6d5a42f56122 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | f88a0a4333ba / 63c4238d7a8d | 82024/266/0/0 | D228 L340 a3e0dcafc26f / 9 |
| OD194 | 1c334a46913b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | f7244bcd63b3 / e1bf4828b866 | 72021/315/0/0 | D228 L341 7fbc6821e6f3 / 9 |
| OD195 | 5609a30d6b6b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | cf9118a9a75f / 920039973601 | 95214/233/0/0 | D228 L342 fe147f6b2ee2 / 9 |
| OD196 | c1f4a50dcee0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 6a73a3eb70f8 / b2bebf2b1a83 | 68588/175/0/0 | D228 L343 33b4666ff549 / 9 |
| OD197 | cc6afad68774 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | 76c29ce79ada / 0a54c8e9ff91 | 132481/252/0/0 | D228 L344 05151fa0138a / 9 |
| OD198 | b726e21576be | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | 2e987252e037 / fea5f53d413e | 100922/418/0/0 | D228 L345 1e29387b10f8 / 9 |
| OD199 | e0e958f2f59d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | 7ec8b1f35322 / 638b82133d74 | 148153/170/0/0 | D228 L346 b772e49451be / 9 |
| OD200 | 1e3cea1b4afd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | beebd5fe6c80 / 6668aecdfb02 | 67022/166/0/0 | D228 L347 5bae52a75442 / 9 |
| OD201 | 98129d5da5ed | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | 3275c3664b30 / 54578677248f | 55956/174/0/0 | D228 L348 feb38e7468e9 / 9 |
| OD202 | 477102a8ac40 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | 92c677039d6b / 2c80d3477f0d | 78317/149/0/0 | D228 L349 2f69c88a943c / 9 |
| OD203 | a057d8d960e4 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | c5be26050255 / 24636fd04f4a | 124323/152/0/0 | D228 L350 6ec8754c4d8c / 9 |
| OD204 | 37f4f7283f87 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 0c80e8b70623 / 0ac02c128bf1 | 121409/159/0/0 | D228 L351 6edeb3324292 / 9 |
| OD205 | 8a36a195b4bd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 5c86e7df9055 / 617f39ab4f3c | 198741/167/0/0 | D228 L352 a7d67db8bdd9 / 9 |
| OD206 | f0a53e9be8cc | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 82d096df3a93 / 18777c307309 | 405453/692/0/0 | D228 L353 2a58a123b91e / 9 |
| OD207 | b95a7b943914 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 52d13a9cc2a1 / 1e38ed4e0226 | 588021/1328/0/0 | D228 L354 c7b51ed6145f / 9 |
| OD208 | 00c3e397cfe8 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | b57b7087955b / dda1739f0f24 | 364172/5850/0/0 | D228 L355 8065d325108d / 9 |
| OD209 | c1aa06f3db5c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | 688599f4a9fc / 8272de7c57d6 | 519924/1210/0/0 | D228 L356 8462770eb425 / 9 |
| OD210 | 70ec23a6e021 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | e92eca9bbbae / 88d0507a6ab3 | 834185/187/0/0 | D228 L357 8f7744691db6 / 9 |
| OD211 | 65bdd0f9361d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | d9c39d4bd39f / 7614e8786fd1 | 919946/201/0/0 | D228 L358 863e006170ea / 9 |
| OD212 | 3c125777367a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | 929aa725b8da / 94b0e5417ead | 789007/505/0/0 | D228 L359 466be55d037a / 9 |
| OD213 | ec37b2660cd3 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | 9353dd80a875 / f3fd0791c6dc | 586728/1976/0/0 | D228 L360 8b22319a0b16 / 9 |
| OD214 | ab5082b86f47 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | 44c196272970 / 11a17f1313d4 | 922839/3213/0/0 | D228 L361 05cee7b73e1c / 9 |
| D215 | db74f81d30f9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | a7db623e07f0 / 57a495c5ff25 | 1721828/4930/0/0 | D228 L362 04f219205368 / 9 |
| D216 | d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | cbb2c3667c7d / 72272935a77f | 2152991/3771/0/0 | D228 L363 5faf78e8601a / 9 |
| D217 | aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 / c3314f23ade2 | 514834/127/0/0 | D228 L364 d1ff4c73e7cc / 10 |
| D218 | de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | 34dcb3a025d1 / 97c844b52a87 | 392099/462/0/0 | D228 L365 68f0957c054e / 10 |
| D219 | 10f03c00a907 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 299336a5d1dc / 5a34a8435425 | 230627/469/0/0 | D228 L366 9012a42f4677 / 9 |
| D220 | b66fb134d84a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | 43586e51f037 / 94222f59b7f4 | 172681/118/0/0 | D228 L367 6e76eec060fb / 9 |
| D221 | 9810123f7254 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 1e92fd7efea2 / d35909090da6 | 563231/303/0/0 | D228 L368 c5d087f1d311 / 10 |
| D222 | bff88e261b48 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | 6162a2c185ce / 0bf61f3694bb | 866918/369/0/0 | D228 L369 0bd90f67d0d9 / 10 |
| D223 | f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml | 62bc7bbd29f8 / 2ccea048c790 | 2582941/397/0/0 | D228 L370 829ebfbb7d3a / 10 |
| D224 | 1031eea0aeac | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml | 03eb91bfa6d5 / 1610699ef7b1 | 1593474/417/0/0 | D228 L371 63cfb3bd696f / 1 |
| D225 | edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml | 44f958b07364 / b84050d1fb73 | 1186135/377/0/0 | D228 L372 d690428a1cbf / 2 |
| D226 | 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml | bd9fe22ce6c9 / 49286b5fe879 | 1721572/338/0/0 | D228 L373 be0db0473d00 / 2 |
| D227 | 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml | aea4ec745128 / c9e509f884dc | 902952/381/0/0 | D228 L374 0812618297f1 / 2 |
| D228 | 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml | 3dd9c3427c38 / f63fa756cd49 | 1100025/390/0/0 | D228 L390 3c7cf68c3208 / author_signature、signed_at |

U228-01 的作者首时 2026-12-21T01:08:35.453+08:00（FIRST228 L7 0a417842e98d），首笔全 148559/6223/0/0 · 9619a6a2ee68；其 20 个发布根字段按保序值和类型与独立首笔逐一对应。D228 L43 为发布投影，L44 指向 FIRST228。首笔另有 first_entry_source_index、source_versions、source_ranges，分别保留 70 个源与 198 个窗所承载的实际语义。原作者 MYOS2-LEAD-002-CODEX-EXEC-88，原生 01a2945f-02de-7380-96ba-63797f59c4c8，gpt-6.2-sol / max，UNATTESTED。

| FIRST228 原字段（D228 L43 有同名子键） | 原类型 · 值 SHA | 独立首笔真实原窗 | 原值或基数 |
| --- | --- | --- | --- |
| `/qualified_id` | str · 5fbdabfb217a | L2 · 8323d8c0a6ff | "MyOS2:228:U228-01" |
| `/category` | str · 8d297ed6fe11 | L3 · f80ce9b927ff | "technical_evidence_gate" |
| `/status` | str · 0246baef5688 | L4 · e5bb4cd04ff6 | "needs_evidence" |
| `/first_recorded_by` | str · 4e35d5f58d58 | L5 · a5f5dbc9596f | "MYOS2-LEAD-002-CODEX-EXEC-88" |
| `/first_recorded_task_id` | str · 24978f48d47f | L6 · 0622b90ca81b | "01a2945f-02de-7380-96ba-63797f59c4c8" |
| `/first_recorded_at` | str · a16d29e9518f | L7 · 0a417842e98d | "2026-12-21T01:08:35.453+08:00" |
| `/first_recorded_client` | str · b6e3e7135ae9 | L8 · 4b6cf63e9176 | "gpt-6.2-sol" |
| `/first_recorded_effort` | str · 9f8bce6a0f46 | L9 · ac56ced912a7 | "max" |
| `/first_recorded_backend` | str · b34aae2a3a1a | L10 · 40a4ecf79af7 | "UNATTESTED" |
| `/phase` | int · d4735e3a265e | L11 · ad75651fc4a2 | 2 |
| `/author_closed` | bool · fcbcf165908d | L12 · 5d9fa6ffbbd3 | false |
| `/blocks_bounded_source_model` | bool · fcbcf165908d | L13 · 1c376017ad71 | false |
| `/blocks_real_execution_inference` | bool · b5bea41b6c62 | L14 · d15a3b254144 | true |
| `/scope` | str · 8c81517fa54d | L15 · 6d244daf5274 | "该五参接口在指定构建中的同次入口及结果消费。须能同源关联输入、指针条件、已返回 N 与可选周期 C，各保留单位。" |
| `/authorization_needed` | str · 752b68a77b04 | L16 · 6c5528dc1268 | "须 Owner 另授指定构建与有权取得的非敏感调用及消费者原证范围。" |
| `/evidence_needed` | list · 4b08df5f272c | L17–21 · e9cea42460f1 | 容器 3 项 |
| `/reopen_when` | str · 9471482bcfa3 | L22 · 7d55d3228077 | "另获授权并取得指定构建、同次入口和对应周期出参／纳秒返回消费原证，由另一具名实例对照实际调用与来源复核。" |
| `/related_prior_scope` | dict · 610007dd9019 | L23–178 · 3063564b64cf | 容器 5 项 |
| `/graph_origins` | dict · 9a1a5c6699c2 | L179–1174 · 341d674155e9 | 容器 2 项 |
| `/sample_count` | int · e7f6c011776e | L1175 · 2412a571d622 | 6 |

实际缺证是指定构建的类型、宏和链接选择，同一次稳定 mult、maxadj、shift、mask、指针有无、可写周期出参与返回纳秒，以及两个结果各自的消费位置和单位。按 FIRST228 L15–22 另获 Owner 授权后，由另一具名实例据真原证复核。新门 author_closed=false、blocks_bounded_source_model=false、blocks_real_execution_inference=true。FIRST228 的 related_prior_scope 分别指向 HC102-U03/U04/U05、TK103-U04/U06/U07 及 77 项原门；D228 L43 和 I228 L289 保留实际差量。
FIRST228 /graph_origins/A、B 按各自的版本、文件签名、三样及十格各自取证。A 与 B 在本批的签名原位均为 L34，总数原位均为 L33。每一项的六个样本从 I228 L105–164 的逐格表、D228 L43、E228 L33 与实际 A/B 重开，B 再回每一支实箭头及方向。表中提供 228 原件的直接取数窗。

| 228 图 | 样本 | 格/取/零/次 | E01–E10 各样本原格行 | 对应定义或实箭头原行 | 十个原格顺序含尾 SHA |
| --- | --- | --- | --- | --- | --- |
| A | V02 | 10/7/3/7 | 77,78,79,80,81,82,83,84,85,86 | 54,55,56,57,58,59,60,61,62,63 | f227e4335b22 |
| A | V03 | 10/8/2/8 | 88,89,90,91,92,93,94,95,96,97 | 54,55,56,57,58,59,60,61,62,63 | 8e79aaa77604 |
| A | V06 | 10/8/2/8 | 121,122,123,124,125,126,127,128,129,130 | 54,55,56,57,58,59,60,61,62,63 | 63e0e1ec495b |
| B | V02 | 10/7/3/7 | 54,63,72,81,90,99,108,117,126,135 | 52,61,70,79,88,97,106,115,124,133 | d73a576c5882 |
| B | V03 | 10/8/2/8 | 55,64,73,82,91,100,109,118,127,136 | 52,61,70,79,88,97,106,115,124,133 | fb3e7aeaec72 |
| B | V06 | 10/8/2/8 | 58,67,76,85,94,103,112,121,130,139 | 52,61,70,79,88,97,106,115,124,133 | 7499419bcc78 |

冻结与审后分栏。旧批须保留原署名、确实已有的签闭类别和文档单项判词。D228 L376–387 /historical_ledger 的每个批号有各自原件、完整签名和前序依据。按下表定位，无须把全部旧图全文套入新件。

| 批 | 作者冻结 | 具名审后 | 原作者账 | 审后原行及签名 | 直接索引 |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 | AD216.L311-473 / AD216.L477 | D228 L376 55c0d23da189 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 | AD217.L300-466 / AD217.L470 | D228 L377 df4307c91e6b |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 | AD218.L322-492 / AD218.L496 | D228 L378 710ee7a20cbe |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 | AD219.L254-428 / AD219.L432 | D228 L379 6532b5d577a8 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 | AD220.L371-549 / AD220.L557 | D228 L380 3baf87d3fdef |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 | AD221.L373-554 / AD221.L562 | D228 L381 34c761503a96 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 | AD222.L405-588 / AD222.L738 | D228 L382 1a00c6414a96 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 | AD223.L407-592 / AD223.L747 | D228 L383 1ee31e052df1 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 | AD224.L425-612 / AD224.L790 | D228 L384 5064222a6625 |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 | AD225.L469-658 / AD225.L763 | D228 L385 a484c95baba1 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226.L337 | AD226.L455-647 / AD226.L772 | D228 L386 dfaafb4b4142 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227.L380 | AD227.L410-604 / AD227.L765 | D228 L387 403dd7244d67 |
| 228 | 117/1/78/196 | 118/3/78/199 | D228 L389 | I228 L379–577 / L780 | D228 L390 / I228 L579 单列 D00 |

历史图保留 original_223、correction_224_of_223、original_224、225、226、227，并加入 original_228。前六个版本的两图实取范围与四数取 I228 L280–285、D228 L388 /retained_historical_graphs/by_graph；224 对 223 两组各 16 格按原件定位。228 两图另由实际六件及上表校回。与当前 229 的 12 边模型分别计。

| 历史图版本 | A 取数 | B 取数 | 每图全量 | 每图三样 |
| --- | --- | --- | --- | --- |
| original_223 | A223.L46-127 | B223.L57-146 | 72/32/40/32 | 27/12/15/12 |
| correction_224_of_223 | A224.L130-154 | B224.L154-172 | 72/32/40/32 | 27/12/15/12 |
| original_224 | A224.L48-129 | B224.L58-147 | 72/36/36/36 | 27/13/14/13 |
| original_225 | A225.L44-123 | B225.L44-133 | 72/30/42/30 | 27/11/16/11 |
| original_226 | A226.L50-151 | B226.L52-161 | 90/54/36/54 | 30/19/11/19 |
| original_227 | A227.L188 | B227.L34 | 120/54/66/81 | 45/25/20/44 |
| original_228 | A228 L33、54–63、66–151 | B228 L33、52–141 | 80/61/19/61 | 30/23/7/23 |


## 六件、时序与验收

第 229 批唯一结果前缀为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/。由实际实派作者按以下六件交回。所有时标采用上海时间和实际已经发生的操作。

| 文件 | 实际交付与相互核验 |
| --- | --- |
| MANIFEST.md | M 最后签。登记六件和前五件的实际签名键、行、时标、Blob 与 SHA，回核阅读、G00、P6 和统计。本人直做 R228-02 与 R228-03 两个独立补正入口。 |
| kernel-ktime-order-predicates.md | T 解释三值、两个严格谓词、十组结果、作用域、传递与反向关系，列两个固定邻题的差量。R228-01 与 R228-03 按旧 T 的实际使用分别补正。 |
| facts-and-boundaries.yaml | A 是控制流 YAML，写十案十二边、每格三次观察的归属、值、零因、终点与实际出处。给足所有按边、按案、三样及全量计数。 |
| kernel-ktime-order-predicates-paths.dot | B 是独立按高低字序核出的 DOT。从真实箭头中提取端点、平行边、每案例的属性和三个终点归属；写本图自己的汇总。 |
| deferred-findings.yaml | D 保存全部 199 个限定历史 ID、78 个技术根、55 份发布首件与独立首笔。三项各自列旧消费、原证、条件和作者待审态，D 中实际消费的旧文档和原首笔自行可开。 |
| evidence.md | E 给九处真实定义体引文、两图冻结后实取签名、双摘要、原格和实箭头。R228-01 及 R228-03 各自直接从旧 E 原位置据实补正。 |

每件独立含 task_id、track_id、followup_id、record_type、evidence_class、status、produced_by、model_per_owner、规范身份、真实 UUID、配置和后端认证、date、date_timezone、base_snapshot、inputs_read、open_questions。按 M/T/E 的 YAML 头、A/D 原 YAML、B 可解析头部注释写 source_versions 与 source_ranges。仓库、相对路径、完整 ref、固定提交、Blob、文件与逐窗含尾 SHA、B/LF/CR/TAB、准确键、原类型和实际用途分别给出；逻辑原件用冻结身份、尺寸和摘要。每件只列自己消费的范围。图格和每个来源用途均须由最终文件重新解析。
作者先完整读 28 项，末段独立确认，在本人实派处从实际已发表提交重读 299 以及同一提交内的 228 裁定（含 I228 全文）与 228 检查点全文。G00 随后由本人首次实取，核四个固定 ref、完整父树及非树对象、目标空前缀、绑定、无在途、唯一锁、两 PR 状态和正文、原评论四字段、评论/评审/行评逐页至末空页、正一次与负零次的标记。217 实有先后例外留原笔，自 218 起按本人真实阅读与首次 G00 办理。压缩后先单独只读核私有进度、最后完整返回、当前断点及最新后决再续办。
G01 核实际源、定义与用途、P1–P5 和范围。G02 独立构造两图与全部样本。各自先冻结 A、B，再实读两份签名和成品原格。先比较 78 个既有原门，并核 KD112-GAP-05…08、TS113-GAP-06…08 的旧范围。仅确有新的独立缺证且得到当时原证时由作者按真实发生时点另笔首登；保留授权、待证、重开、静态及运行阻断、实际已有 A/B 见证及首时。若无实质新门则新增 0。真实某构建调用这三个标量接口并消费相应返回，须有合法的相应构建和同次调用原证。一件同属旧门的材料沿原门续证。
随后依 D、T、E、M 原时序签出。先签件只指向已经冻结的对象或明示后件待办，不预填将来签名和时点。G03 从最终字节逐件反查图、各类总数、来源、原签、P1/P6/P7/P8/P10/P11/P12/P13，形成自检及作者原交回。X17 核后唯一发表，expected-head、force=false。发表后作者本人另次 G04，核实固定和活动 Contents、API Blob（超限取 raw 原件）、旧树逐项继承、新增六件、两 PR 全页至空、原有讨论与唯一回执，再在本人原处签 STOP_WRITING，主线验收待裁定。另一具名独审逐项独立复算签闭或退回并单签 D00。后继设计只依实际采纳。X17 同轮发表裁定、检查点与下一合同，分别实读回核。
P1 核每件和公开摘要无私人路径、无连续 40 位十六进制。P2/P6 按实际物理引文重切并记真实降级。P3 的启动原引、整行、分支与时点见上。P4/P11 从定义和真实消费回查旧题，P5 限稳定标量。P7/P8 按可重开原门和授权记录保留待证。P10 限 Markdown/YAML/DOT 静态解析及允许的固定字节。P12 实核两图和每处消费，P13 各席由本人已产生的原生 token_count 取样，缓存计入输入，推理计入输出。完整本地 P9、项目运行均 NOT_RUN。阶段 2 只读普通源码和有界值，不执行项目程序或脚本、构建预处理编译链接、Graphviz、虚机、实机、真实 I/O、安全测试或密码分析。
按 63 号 L73–77，实派作者读全 63 号。以下逐字条款约束唯一发表人并随合同携带。

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

暂态重试通常间隔 10、20、40 秒，服务明确的 Retry-After 优先。先读远端目标、旧父、提交及回执，按既成状态回读或对同一逻辑操作重试。M 与实际发表回执分别记录真实 write_retry_log；工具发现与实际写请求分计，既有订阅和 X17 单一远端发表权照原令办理。

## 本人实读、用量与签署

本人按原生逐段返回核过工作令、项目其余 15 项、正式 MA 1.1-r10.359 全文与接收配套、Mne 限定段。项目十六项路径和读取范围已列 R228-02。此表登记本席自己的实读，末列为本人原生读段序号，外部输入按已冻结逻辑源标名。

| 实读项 | 仓库 · ref 或冻结来源 @ 版本 | 逻辑原名 | Blob / 文件 SHA | 本人实读窗 B/LF/CR/TAB · SHA | 本人原生段序号 |
| --- | --- | --- | --- | --- | --- |
| RULE01 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 / 199d80aca4e3 | L1–610 · 90690/610/0/0 · 199d80aca4e3 | 35,40,45 |
| RULE02 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/README.md | 1deef3891013 / 3eacc59b473a | L1–52 · 4893/52/0/0 · 3eacc59b473a | 45,50 |
| RULE03 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | L1–63 · 6041/63/0/0 · 78cf52c177ed | 50 |
| RULE04 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | L1–117 · 10239/117/0/0 · 3a38f239f4a8 | 50 |
| RULE05 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e / 87611ad53e68 | L1–108 · 9294/108/0/0 · 87611ad53e68 | 50 |
| RULE06 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | a0156f00594d / 9fbdaf9a174b | L1–41 · 3542/41/0/0 · 9fbdaf9a174b | 50,55 |
| RULE07 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 9a8b0d039cef / 3c4665950f27 | L1–45 · 3392/45/0/0 · 3c4665950f27 | 55 |
| RULE08 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | L1–79 · 6281/79/0/0 · a60f26834a71 | 55 |
| RULE09 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 3b92828411e5 / 4170527390d2 | L1–68 · 6476/68/0/0 · 4170527390d2 | 55 |
| RULE10 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | ae8f04daa248 / e2f8e1ad062d | L1–58 · 4821/58/0/0 · e2f8e1ad062d | 55 |
| RULE11 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | c84b0e04c524 / 256e51a561a5 | L1–65 · 5479/65/0/0 · 256e51a561a5 | 55 |
| RULE12 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | a66d24912f6f / 94610f2cbccc | L1–68 · 7060/68/0/0 · 94610f2cbccc | 55,60 |
| RULE13 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 9ad1f8667620 / b48ecd092860 | L1–140 · 15159/140/0/0 · b48ecd092860 | 60 |
| RULE14 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 / 078c013e797e | L1–59 · 4714/59/0/0 · 078c013e797e | 60 |
| RULE15 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 56dddd4d796d / 15df133f06ce | L1–67 · 10466/67/0/0 · 15df133f06ce | 60,65 |
| RULE16 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 968a986742bb / 5663f6a293fe | L1–122 · 14981/122/0/0 · 5663f6a293fe | 65 |
| RULE17 | 08822407d/Meta-Agent · 已冻规约原件 @ 016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 5118bd5f0696 / 747381e11a89 | L1–17 · 3703/17/0/0 · 747381e11a89 | 65 |
| RULE18 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | adf45318ba17 / d93ef66c34dc | L1–35 · 8179/35/0/0 · d93ef66c34dc | 65,70 |
| RULE19 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | a2ba14792c3d / 2895ff5b585b | L1–33 · 4787/33/0/0 · 2895ff5b585b | 70 |
| RULE20 | 08822407d/Meta-Agent · 已冻规约原件 @ b234c6c91a2e | current/behavior-guidance-entry.md | 881fd8c1076e / b6f90a7ded46 | L1–49 · 5777/49/0/0 · b6f90a7ded46 | 70 |
| RULE21 | 08822407d/Meta-Agent · 已冻规约原件 @ b234c6c91a2e | agent-guidance/model-registry.md | 0924de22a54d / d028276fd654 | L1–94 · 18054/94/0/0 · d028276fd654 | 70,75 |
| RULE22 | 08822407d/Mnemosyne · 已冻规约原件 @ 273f02080353 | README.md | 03e50b9c9723 / 6470d9888f7e | L1–44 · 9030/44/0/0 · 6470d9888f7e | 75 |
| RULE23 | 08822407d/Mnemosyne · 已冻规约原件 @ 273f02080353 | commands/receive-mnemosyne-handoff.md | 4db4a5ceaaff / 27c9c8ae49f3 | L1–86 · 5563/86/0/0 · 27c9c8ae49f3 | 75 |
| RULE24 | 08822407d/Mnemosyne · 已冻规约原件 @ 273f02080353 | current/human-approved-spec.md | 058bdbbe3ccb / 6565dda20b88 | L186–205 · 3366/20/0/0 · 2bdde7d5727a | 75 |
| RULE25 | 08822407d/Mnemosyne · 已冻规约原件 @ 273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | 725d789916fb / 44623fc0b5cd | L445–595 · 14228/151/0/0 · cac638b16b60 | 75,80 |
| RULE26 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | 07-review-kit.tar.gz!README.md | 674f0eddb672 / 2022395d8ee4 | L1–19 · 2607/19/0/0 · 2022395d8ee4 | 80 |
| RULE27 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | bf1aa1bcdd26 / 8a04c2610fe0 | L1–94 · 7073/94/0/0 · 8a04c2610fe0 | 80 |
| RULE28 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | 07-review-kit.tar.gz!FULL-RULES.md | f418cf329390 / c875594cc212 | L1–572 · 103946/572/0/0 · c875594cc212 | 80,85,90,95 |

13 次本人段回执分别为 35, 40, 45, 50, 55, 60, 65, 70, 75, 80, 85, 90, 95，最后读至 FULL-RULES.md L572，末段另次确认事件 100。本席读账 SHA c35517e19b3e。另外由本人原生工具输出与四份固定原件逐物理行匹配，完整行数和非空行数分别如下。

| 材料 | 物理行 / 已匹配非空行 | 固定来源 / 文件 SHA | 原生核读 |
| --- | --- | --- | --- |
| C298 | 718 / 639 | lead @ 9f45df56fa73 / b299d7fd79da | 全本 |
| AD227 | 765 / 695 | lead @ 9f45df56fa73 / 523d7c2a97a5 | 全本 |
| K227 | 179 / 167 | lead @ 9f45df56fa73 / 3ed8bc8b06a3 | 全本 |
| I228 | 780 / 722 | 具名采纳原件 / 8c174a1b815b | 全本 |

C298 本人原生逐段实收 L1–193（事件 116）, L194–370（事件 133）, L371–718（事件 138）。
AD227 本人原生逐段实收 L1–310（事件 145）, L311–607（事件 150）, L608–721（事件 155）, L722–765（事件 116）。
K227 本人原生逐段实收 L1–179（事件 116）。
本人 P13 采用签署前已发生的 token_count 原生事件 415，UTC 2026-12-20T17:43:20.734Z，事件 JSON 去日志行尾 SHA 88c4303ff0e4。累计输入 6909326（含缓存 6503152），输出 38474（含推理 6834），总计 6947800。截至该事件单次输入峰值 242119，事件报告上下文窗 258400。

后继合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-229　01a29482-25ad-76c0-821a-6cfca0a6d1f2　gpt-6.2-astra / max　UNATTESTED　2026-12-21T01:46:09.684+08:00（上海）。
