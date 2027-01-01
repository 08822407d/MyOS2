---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228"
contract_number: 298
batch: 228
phase: 2
record_type: "kernel_clocksource_conversion_span_contract"
evidence_class: "固定源码与普通标量模型、实际已发六件和具名裁定"
produced_by: "gpt-6.2-astra"
designed_by: "MYOS2-LEAD-002-CODEX-DESIGN-228"
signed_by: "MYOS2-LEAD-002-CODEX-DESIGN-228"
designer_task_id: "01a29450-0f54-77f0-b1ae-07d703b141f7"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-21T00:48:29.349+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
source_pin_short12: "a039d9803ade"
exec_parent_short12: "4e2486c25b41"
preceding_release: "f136ed264db4"
adopted_review_sha256_short12: "b82777a8f338"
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
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-workqueue-idle-threshold226-reviewed-e820-map-labels227.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md","227 独审具名原件","227 独审交回单","227 作者 G00/verified.json","U227-first-record.json","227 作者停笔原笔","227 作者 G04 原笔","227 X17 发表后回读","227 主线采纳","Owner 十批授权及后决","227 设计席绑定","mykernel/time/clocksource/clocksource.c","mykernel/time/clocksource/clocksource.h","mykernel/time/clocksource/clocksource_api.h","mykernel/include/linux/kernel/asm-generic/div64.h","mykernel/include/linux/kernel/minmax.h","mykernel/include/linux/kernel/limits.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/include/uapi/asm-generic/int-ll64.h","agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/evidence.md","agent-workspace/conventions.md","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","07-review-kit.tar.gz!README.md","07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md","07-review-kit.tar.gz!FULL-RULES.md","本席逐段读账与实际原生用量"]
open_questions: ["R227-01 和 D00-227 开放。后继 T、D 各自直达旧消费、实际合同、作者 G00 和独立首登，由另一具名独审逐项裁定。","77 个技术待证根沿分别登记的授权、缺证和重开条件保存。U227-01 需指定构建及同一有效表的实际诊断请求和接收原证。","第 228 批契约只给普通标量有界模型。实际构建选用、真实调用与生效的设备/定时行为各需相应原证。"]
---

# 第 298 号合同 · 时钟源的换算上限与可选周期输出

第 228 批从 clocks_calc_max_nsecs 的四个标量和一个可选输出位置出发，求能换算的周期数、调整后的纳秒数以及保留一半余量后的返回值。八组输入同时覆盖掩码限制、乘法容量限制、两者相等以及出参有无。工程用途是辨明上层接口拿到的周期量与返回的纳秒量及各自的取整边界。

第 227 批技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。R226-01、R226-02 及 D00-226 已由独审签闭。R227-01 和 D00-227 开放，专题技术门 U227-01 继续待证。审前冻结 115/2/77/194，审后 117/1/77/195。新合同要求作者在专题正文 T 和技术待证件 D 各自补上同一处错误依据，留待新独审核回。

## 身份、实发和计数

工作令第 30、31 条。Owner 在 X17 原轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权 221–230，分两个五批窗。后决 01a292e0-9c08-7712-8a1e-d523b46a25ff 与业务节奏相容。原二十批令 01a277b3-3e3d-7212-8fe0-8889d75dea13 继续适用。仅用现有订阅。阶段 2，协调和未来实际发表均归 MYOS2-A-X17，原生 01a291e4-a608-7b33-b178-45ff34624829，可见 gpt-6.3-astra / ultra，后台认证 UNATTESTED。

| 实绩 | 规范身份 | 原生 UUID | 可见客户端 | 后台认证 |
| --- | --- | --- | --- | --- |
| 227 实发、G04 后停笔 | MYOS2-LEAD-002-CODEX-EXEC-87 | 01a2942f-eed8-7cd1-a93d-402504678354 | gpt-6.2-sol / max | UNATTESTED |
| 227 技术及文档原签 | MYOS2-LEAD-002-CODEX-REVIEW-227 | 01a29442-8771-7ca1-9855-47910cbf057e | gpt-6.2-astra / max | UNATTESTED |
| 本件实签 | MYOS2-LEAD-002-CODEX-DESIGN-228 | 01a29450-0f54-77f0-b1ae-07d703b141f7 | gpt-6.2-astra / max | UNATTESTED |

本席个人实派和独审原件均已在采纳状态核同。第 228 批待 227 裁定、同轮检查点和本合同由 X17 实发且完成 G04 后另行实派，这一步不设五批暂停。下次实派作者序号 88，可见配置按工作令用 gpt-6.2-sol / max，独审另席 gpt-6.2-astra / max。两者实派、UUID、作者首次 G00、独审实派及 228 结果前缀创建均待发生，228 业务写者为空。正式发令回读前计本窗 1/5、本代 6/20、X17=6，实际回读后才计 2/5、7/20、X17=7。历史 C12=9、C13=1、X14=22、X15=10、X16=20。

225 封账已依本次十批授权复核转入第二窗。230 裁定、检查点和 231 合同同轮实发、实际回读后，停在 231 作者派发前等 Owner 另令。分析继续时在 240、260、280 各席收尾及实际发表回读后办理新老对话交接。第 300 批或全部分析提前完成时止。

已发执行 4e2486c25b41 的唯一父 24f58445072b，原 2686 个非树对象保留，新树 2692 项。第 227 批作者本人 G00 为 2026-12-21T00:04:01+08:00。X17 在 2026-12-21T00:19:41+08:00 回读，作者在 00:20:39+08:00 核回本人六件，于 00:21:36.782+08:00 STOP_WRITING。实际讨论正项 704 个、零命中负项 1709 个，PR17 实发时评论分页 [100,100,100,100,56,0]。独审原件与 H227 及 DEC 采纳摘要一致，独审实签上海 00:35:24.641。 [作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7890153966)

| 本轮输入 | 版本与原件 | 物理字节 / LF | Git Blob / SHA-256 短 12 | 用途或实际用行 |
| --- | --- | --- | --- | --- |
| C297 | lead @ f136ed264db4 · [agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md](https://github.com/08822407d/MyOS2/blob/f136ed264db4/agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md) | 97235/590 | 7c7f822c39db / 522a15ae87c9 | 前合同全 590 行，R227-01 的原条文见下 |
| AD226 | lead @ f136ed264db4 · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md](https://github.com/08822407d/MyOS2/blob/f136ed264db4/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md) | 99768/772 | c1926bb0d6ab / eadfdf86a37e | 裁定全 772 行，内嵌唯一 I226 占 L88–772 |
| K226 | lead @ f136ed264db4 · [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-workqueue-idle-threshold226-reviewed-e820-map-labels227.md](https://github.com/08822407d/MyOS2/blob/f136ed264db4/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-workqueue-idle-threshold226-reviewed-e820-map-labels227.md) | 12037/181 | 8f2127e1efd7 / 25cbec630fe1 | 同轮检查点全 181 行 |
| I227 | 具名原笔 · 227 独审具名原件 | 112938/680 | 61b5fad75041 / b82777a8f338 | 实读 680 行，技术 L82–173、签闭和退回 L175–207、签词 L325–519、实签 L680 |
| H227 | 具名原笔 · 227 独审交回单 | 1412/25 | 681c1ef78cfc / 416fe75af04d | 独审提交的身份、原件和裁定 |
| DEC | 具名原笔 · 227 主线采纳 | 16641/340 | b4fd1f99c243 / 237bfa8cc3b7 | mainline_verdict 的采纳文本和原摘要，本席取样为 REVIEW_ADOPTED |
| G00 | 具名原笔 · 227 作者 G00/verified.json | 5105/270 | 22094848d963 / 9d3d52b2525a | 实际首次预检原件 |
| FIRST227 | 具名原笔 · U227-first-record.json | 85384/3834 | 34bbd2345f90 / 8a17a3dbced3 | 独立首笔原文及冻结见证 |
| AG04 | 具名原笔 · 227 作者 G04 原笔 | 3805/124 | 82e5255cd6df / 9cd551859f42 | 作者本人固定版本回读 |
| STOP | 具名原笔 · 227 作者停笔原笔 | 3077/125 | dd27c2c6ff0d / e2b1548cd2bd | 作者实签停笔和讨论记录 |
| XG04 | 具名原笔 · 227 X17 发表后回读 | 4832/265 | 50f1758c50ea / 85a5404226d3 | 主线固定及活动发表回读 |
| OWNER | 具名原笔 · Owner 十批授权及后决 | 2766/54 | b727cfe64f9c / 7dbd69b39837 | 十批授权、旧节奏与后决 |
| ROLE | 具名原笔 · 227 设计席绑定 | 546/16 | 39269a5e0ada / a5e5ae7c6fcc | 本人配置、UUID 和父系绑定 |

DEC 是主线本次读取时的状态。后续可直接按 /mainline_verdict 重开，保序类型值 SHA 5b0072f321b0，其中 /sha256 对应具名原件 b82777a8f338。实发后的完整状态文件会另外包含设计、发表及回读字段。本合同以这一稳定键、独审原笔和 H227 对照采纳内容。
同一作者的 M、T、A、B、D、E 均已从执行固定提交取原始字节，与停笔候选逐件相等，合计 1274972 字节。以下签名来自每件自身的 author_signature。用 SHA 指 SHA-256 前 12 位，Blob 为 Git 对象短 12。物理窗从 1 起、含两端及已有行尾，字节行度量依次为 B/LF/CR/TAB。有类型的根值用保序紧凑 UTF-8 JSON 取 SHA。

| 件 | 实发路径 | 字节 / LF | Blob / SHA | 上海实签 | 本件署名原行 / SHA |
| --- | --- | --- | --- | --- | --- |
| M227 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/MANIFEST.md](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/MANIFEST.md) | 66867/78 | c863c8cfe461 / 2e1bf360563e | 2026-12-21T00:15:36.035+08:00 | L44 e50cbd010d1b |
| T227 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md) | 58127/99 | c354fa8c70ed / fa265d9dbdde | 2026-12-21T00:15:19.096+08:00 | L35 2d3eea17a1fe |
| A227 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml) | 68266/188 | e68da1ed93f2 / a62995a3141f | 2026-12-21T00:08:56.065+08:00 | L33 f134d1b5b040 |
| B227 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot) | 76069/187 | c366129cf989 / 92b930a12679 | 2026-12-21T00:08:56.086+08:00 | L33 bdd1d329cf5c |
| D227 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml) | 902952/381 | aea4ec745128 / c9e509f884dc | 2026-12-21T00:15:18.478+08:00 | L381 03bc4663ba9a |
| E227 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md) | 102691/266 | 8c4fbd2b27e2 / a14a42075c65 | 2026-12-21T00:15:31.287+08:00 | L34 6f346caa38a4 |

227 的八份有效 E820 表保持原顺序。15 项产生 45 个有序请求，语义字段读取 83 次，输入写 0。两图各 120/54/66/81，V02、V04、V06 每图共 45/25/20/44，P6 作者及独审均 7/7/0。本席重开 D227 L41 的图源、两图六个见证的夹具、90 格及 B 的 45 次实箭头定位。图和专题属于前批完成项。

## R227-01 的两个独立补正入口

限定 ID 为 CORE-KERNEL-E820-MAP-LABELS-227::R227-01。I227 L190–201 和 L519、521 是首次退回、判闭条件及签词。T228 和 D228 各自从本件入口逐笔核实下列旧消费、正确依据和原字段。同一件内可用一次版本字典。每件都要能以自身消费键直接解到固定的 T227、D227、FIRST227、C297、G00，且保留原行与本件实际使用的语义。分别签本件补正待审状态。

| 原件 | 实有物理窗 / 含尾 SHA | 实际类型化取值位置 | 历史上写了什么 |
| --- | --- | --- | --- |
| T227 | L28 228a477d8bf8 | /source_ranges/C297.L545 | uses[0][1] 是“实际 G00/门作用”，登记的是一个 LF。 |
| T227 | L29 5f8d985d1aad | /consumption_index/scope_delta/current/1 | str 值 C297.L545，位于与第 80 批的范围差异中。 |
| D227 | L27 3d5a57fa687c | /source_ranges/C297.L545 | uses[0][1] 是“本席首次原笔实取来源”，此处只证明旧引用存在。 |
| D227 | L41 5a277a45ec9c | /new_technical_gap/related_batch80/current/1 | str 值 C297.L545，被首次技术门沿用。 |
| D227 | L42 b1321e3cea61 | /new_technical_first_original/ranges/C297.L545 | 映射的键和值均为 C297.L545，保留原导航。 |
| FIRST227 | L55 d9d2150594a9 | /related_batch80/current/1 | 独立首笔所存 str 为 C297.L545。 |
| FIRST227 | L3743–3760 4a328d991b83 | /source_ranges/C297.L545 | 行、用途、1/1/0/0 与含尾摘要均回到首笔原值。 |


| 直接原件 | 实用窗 / SHA | B/LF/CR/TAB | 本次能证明的内容 |
| --- | --- | --- | --- |
| C297 | L538 bb5260a501f6 | 586/1/0/0 | 原令给出的技术证据、范围和另授条件 |
| C297 | L540 befe43f226a0 | 462/1/0/0 | 原令规定的作者预检项目与阶段 |
| C297 | L544 f03ff230418e | 559/1/0/0 | 该合同对发表、实派、阶段和停点的规范 |
| C297 | L545 01ba4719c80b | 1/1/0/0 | 历史错用的一个 LF |
| G00 | L2–3 63ba06ed87eb | 63/2/0/0 | 实际预检时间和阶段 |
| G00 | L4–9 23b2984c6cce | 242/6/0/0 | 该次实际取得的 lead、exec、time、master |
| G00 | L249–251 b7983684665a | 97/3/0/0 | 当时正负标记及既有讨论核对 |
| G00 | L264–269 394d7233db23 | 287/6/0/0 | 合同 Blob、空前缀、作者 UUID/名、发表人及空闲写锁 |
| FIRST227 | L2–14 3c4caafda26f | 530/13/0/0 | 原首登身份、时标、状态和三个布尔限制 |
| FIRST227 | L15–22 86a338ee11e2 | 973/8/0/0 | 实际原门的范围、授权、所需证据和重开条件 |


| 原件 | 实际字段 | 准确原行 / 含尾 SHA | 原类型与公开读数 | 完整类型值 SHA |
| --- | --- | --- | --- | --- |
| G00 | /at | L2 2fe95c3d01d5 | str · "2026-12-21T00:04:01+08:00" | 27d2f784f7c7 |
| G00 | /stage | L3 b5c80a807857 | str · "initial-g00" | 5286dfe1dc17 |
| G00 | /refs/lead | L5 d4d4d03f7f2a | str · f136ed264db4（原值短 12） | 4924d2913c56 |
| G00 | /refs/exec | L6 7e9c00bdbd49 | str · 24f58445072b（原值短 12） | 676b454edf7f |
| G00 | /refs/time | L7 e980146466c4 | str · a039d9803ade（原值短 12） | 10ab8871114d |
| G00 | /refs/master | L8 f2f2f5a7c0c6 | str · 265f8a5a04cd（原值短 12） | 463f776b367c |
| G00 | /contract_git_blob_short12 | L264 a6ab0d8e7bda | str · "7c7f822c39db" | 1f70962d2e93 |
| G00 | /result_directory_empty | L265 f24720e0f18c | bool · true | b5bea41b6c62 |
| G00 | /author_task_id | L266 1624ed9c4f43 | str · "01a2942f-eed8-7cd1-a93d-402504678354" | 2d7d6572f609 |
| G00 | /author_canonical | L267 93e849b26811 | str · "MYOS2-LEAD-002-CODEX-EXEC-87" | 1b962d41a85c |
| G00 | /parent_publisher | L268 9cd431ae096a | str · "01a291e4-a608-7b33-b178-45ff34624829" | 9caf88ee5d0e |
| G00 | /publisher_lock_free | L269 ca288753d78e | bool · true | b5bea41b6c62 |
| FIRST227 | /first_recorded_by | L5 32b960a4be00 | str · "MYOS2-LEAD-002-CODEX-EXEC-87" | 1b962d41a85c |
| FIRST227 | /first_recorded_task_id | L6 485723a36bd5 | str · "01a2942f-eed8-7cd1-a93d-402504678354" | 2d7d6572f609 |
| FIRST227 | /first_recorded_at | L7 1e63afc83296 | str · "2026-12-21T00:11:30.993+08:00" | 682cc8b829b3 |
| FIRST227 | /status | L4 e5bb4cd04ff6 | str · "needs_evidence" | 0246baef5688 |
| FIRST227 | /author_closed | L12 5d9fa6ffbbd3 | bool · false | fcbcf165908d |
| FIRST227 | /blocks_bounded_source_model | L13 1c376017ad71 | bool · false | fcbcf165908d |
| FIRST227 | /blocks_real_execution_inference | L14 d15a3b254144 | bool · true | b5bea41b6c62 |
| FIRST227 | /scope | L15 fdf4ebf110f6 | str · 见该字段原值 | bd677820cb05 |
| FIRST227 | /authorization_needed | L16 9a880a2e4d3f | str · 见该字段原值 | 4c550bf7af15 |
| FIRST227 | /evidence_needed | L17–21 332caac488d6 | list · 有序 3 项 | f6c0d9393b31 |
| FIRST227 | /reopen_when | L22 cd1d0dd76725 | str · 见该字段原值 | 20b0b0da176c |

旧导航 C297 L545 为空行，只有 0x0a，SHA 01ba4719c80b。T227 L28 与 D227 L27 对用途的原文字不同，D227 L42 的同名键值为一项历史映射。FIRST227 的首时、错误引用、签名与物理位置均保留原样。新件分别给原实发文件身份、原字段路径、原值及类型、物理窗含尾摘要、原用途、更正后的实际出处及其确切用途。全文摘要和局部窗摘要分列。

技术门规范来自 C297 L538。作者预检规范来自 L540，阶段和实发后的停点来自 L544。实际 227 作者预检从 G00 /at、/stage 取 2026-12-21T00:04:01+08:00、initial-g00。/refs 有四个实值（短 12 顺序为 f136ed264db4, 24f58445072b, a039d9803ade, 265f8a5a04cd）。/contract_git_blob_short12 为 7c7f822c39db，/result_directory_empty 和 /publisher_lock_free 均为 true，/author_task_id、/author_canonical、/parent_publisher 对应上列 227 作者与 X17。若取讨论、锁、身份等子事实，各自引用实际字段及物理行。G00 与首登具有不同的发生时间和原件身份。

FIRST227 /first_recorded_at 是 2026-12-21T00:11:30.993+08:00，/first_recorded_by、/first_recorded_task_id、/first_recorded_client、/first_recorded_effort、/first_recorded_backend 取 227 作者自身原字段。/author_closed=false，/blocks_bounded_source_model=false，/blocks_real_execution_inference=true。D227 L41 的 20 个直接字段与 FIRST227 同名值逐一相同。FIRST227 另带 /source_ranges。D227 L42 记录全件、实取窗及首时。U227-01 的实际重开需要 Owner 另授指定构建、整数及枚举表示、变参和实际宏，另有同一有效表的 who、nr_entries、原序 addr/size/type、各请求的级别/模板/实参/顺序和接收端原证。固件图、真实控制台、启动完成均各有独立原证要求。第 80 批 BM80-U01 至 U10 的原限定和静态见证继续保存。

另一具名独审必须从最终 T228、D228 分别出发，对七处旧消费、两类合同依据、实际 G00 和原首时逐笔按真实行文复切，核对各自物理摘要、结构键、值及用途，检查两个入口都独立可达。两件均满足且没有遗留失配时，独审方可分别签 R227-01、D00-227。任何一件仍把空行当条文、把条文当预检实绩或把摘要对得上当作用途相符，须保留文档开放并指出具体消费键。U227-01 仍由本身技术门处理。

## 专题的固定源码、已做范围与有界输入

time 的完整 ref 是 refs/remotes/origin/time，冻结 a039d9803ade。lead 和 exec 截点分别为 refs/remotes/origin/agent/MYOS2-LEAD-002 @ f136ed264db4、refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41。当前 direct master 取 refs/remotes/origin/master @ 265f8a5a04cd 的提交对象，旧 source-master HEAD 为 e8e60cd19540。取同一树内的源码、宏、typedef、注释和声明，保留实际编译选用为独立证据问题。

| 来源 | 冻结文件 | Blob / 文件 SHA | 实际消费窗 / 含尾 SHA 及用途 |
| --- | --- | --- | --- |
| CS | time @ a039d9803ade · [mykernel/time/clocksource/clocksource.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/time/clocksource/clocksource.c) | 437cdd2e222d / 2034d4b45559 | L1–4 09ae07329032 定义选择、包含头与界值头，L127–136 bf8b7ac2d462 11% 调整数来源，L139 80e3d4d5669d 函数说明中整词定位，L153–156 2bf6bd691bc2 接口和局部变量，L162–163 00ab1be8b3ff 初始化与除法，L171–172 7ab3227d71d9 严格最小值与转换调用，L175–176 92f3d91bda52 可选输出，L179–181 2a0349bc5b2c 折半与返回，L249–255 76aa8be7320a 已实现的调整数赋值上下文，L265 0211a7f0b462 注释中的延后更新 |
| CY | time @ a039d9803ade · [mykernel/time/clocksource/clocksource.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/time/clocksource/clocksource.h) | 1f12101ef2d1 / 5d91b8b4efb1 | L12–26 cf871d597b38 DEBUG 声明区，L30–32 4b9f9df18add 定义选择及修饰，L92–96 d964c6664bcb 有符号返回类型与无符号乘移 |
| API | time @ a039d9803ade · [mykernel/time/clocksource/clocksource_api.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/time/clocksource/clocksource_api.h) | 2b14c7a9869a / bd7b40b761e6 | L20 1b9285e6a112 实际接口声明 |
| DIV | time @ a039d9803ade · [mykernel/include/linux/kernel/asm-generic/div64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/div64.h) | 0bfc03b66e5f / 27efb68e754f | L44–50 eb07a43e870a 宏定义、求余、商的回写和返回余数 |
| MIN | time @ a039d9803ade · [mykernel/include/linux/kernel/minmax.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/minmax.h) | d22095ba1acc / 51524c16a59a | L28 83f125d213cd 严格比较的三目式，L50–51 d8c0e8c1ee19 注释的另一路径与实际 min 定义 |
| LIMIT | time @ a039d9803ade · [mykernel/include/linux/kernel/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h) | 6cf9b01e4068 / b668ea716ab9 | L17–22 f8e6cfbb6e6e u32/u64 和 S64 上界，L32–38 37a466d66aa1 UINT_MAX 与 ULLONG_MAX |
| KINT | time @ a039d9803ade · [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | 101d49bbd30f / e169e4f1c4f8 | L18–21 0b5698588bca 有、无符号 32/64 位别名 |
| INT | time @ a039d9803ade · [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | 14802a5ae5f4 / 99eec9bd74a3 | L26–35 bbd809109d4e unsigned int 和 signed/unsigned long long 底层声明 |
| C103 | lead @ f136ed264db4 · [agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md](https://github.com/08822407d/MyOS2/blob/f136ed264db4/agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md) | 48e225935302 / a014260e7563 | L105–111 9562cd015997 前序修补要求的实际范围 |
| E103 | exec @ 4e2486c25b41 · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/evidence.md](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/evidence.md) | 75fe2b692f57 / 346e70626b5b | L50–56 39cea67ac109 前件实际引用 11% 来源，L66–70 a2468bb77590 前件用 mask、freq、scale 算 sec，L76–79 644da617d260 前件对 sec 限幅及调用，L85–87 f8c080fe64b6 前件的调整守卫，L93–95 62931e420109 前件的乘数、位移与调整数回写 |
| CONV | direct master @ 265f8a5a04cd · [agent-workspace/conventions.md](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md) | ca21465d1319 / 78cf52c177ed | L6 35a326e1d050 直接 master 公约第 1 节第 2 条 |
| TIME_FLAGS | time @ a039d9803ade · [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad / 67d64e8ae02f | L41 cbbe2a0a6613 time 金丝雀 |
| DIRECT_FLAGS | direct master @ 265f8a5a04cd · [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake) | 6019436417ad / 67d64e8ae02f | L41 cbbe2a0a6613 直接 master 金丝雀 |
| HIST_FLAGS | 历史 master @ e8e60cd19540 · [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake) | 69f129d529fe / fb42dce04a4a | L40 c507a180ec1d 历史 master 金丝雀 |
| TIME_PANIC | time @ a039d9803ade · [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 / 08104a5fa836 | L79 fbc05cdd7f27 time 金丝雀 |
| DIRECT_PANIC | direct master @ 265f8a5a04cd · [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c) | 2e9d5b195559 / 08104a5fa836 | L79 fbc05cdd7f27 直接 master 金丝雀 |
| HIST_PANIC | 历史 master @ e8e60cd19540 · [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c) | a66882bf491d / 45f2862ffa29 | L79 274d8814828a 历史 master 金丝雀 |


| 区分大小写的整词 | lead 文件/行 | exec 文件/行 |
| --- | --- | --- |
| clocks_calc_max_nsecs | 0/0 | 0/0 |
| clocksource_cyc2ns | 0/0 | 0/0 |
| clocksource_max_adjustment | 2/3 | 3/7 |
| clocksource_update_max_deferment | 0/0 | 0/0 |

P4/P11 在上述两个固定树的 agent-workspace 全部路径按整词找原行。C103 L108 把 102 的修补要求列入 103。E103 L50–56 实引 maxadj=⌊11×mult/100⌋，L66–70、76–79 是 sec 归一和调用，L85–87、93–95 是调整守卫与回写。第 228 批把它作为部分输入的来源，交付的是 clocks_calc_max_nsecs 的周期上限、双方向调整、转换宽度、输出单位及保守返回。本源树该函数整词三处为 CS L139 说明、L153 定义和 API L20 声明。CY L94–95 的内层换算由 CS L172 直接调用。CS L265 的 deferment 调用位于注释，不能据此建立运行链。真实选源、设备、休眠或调度结果分别留待对应证据。

题设单位为 cycles 和 ns。设 U=2⁶⁴−1，m=mult，a=maxadj，s=shift，h=mask。模型假设 8 位字节、u32 为 32 位、u64/s64 为 64 位。m>0、0≤a≤m、m+a≤2³²−1、0≤s≤63。h 为给定的 u64 掩码，入选掩码均为低位连续的一。非空 max_cyc 指向独立且可写的 u64 单元，空指针对应没有该单元。浮点、负数、越域移位和除零不进入夹具。限制 (C×(m−a))>>s ≤ 2⁶³−1，使 CY 的 s64 返回及回赋 u64 均有明确数值。乘积上界由 C×(m−a)≤C×(m+a)≤U 得到。

令 d=m+a，从 CS L162–163 和 DIV L44–50 得 Q=⌊U/d⌋、r=U−Qd。do_div 回写局部 max_cycles，表达式余数未被调用者存用。CS L171 的实际 min 走 MIN L51、28，Q<h 取左，Q≥h 取右，等值时记录右操作数。C 为选中的周期上限。CS L172 调 CY，P=C×(m−a)，H=P>>s，CY 的实际声明返回 s64。有效域内回赋 max_nsecs 时值 H 可表示。若输出非空，将 C 以 u64 写一次。空指针不解引用。CS L179、181 再以 u64 得 N=H>>1 并返回。输出 C 的单位不随纳秒折半。实用变量、对象或局部发生的求值和写都按源语义列。

八组受控输入如下。初值栏“空”表示无输出单元。案例数值是合同验收用的界值，后继两路分别用实际成品重建。

| 案 | m | s | a | h（十六进制） | max_cyc 初值 | 选择理由 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | 100 | 0 | 11 | 0xffff | 17 | 11% 来源，掩码限制，奇数纳秒 |
| V02 | 100 | 0 | 11 | 0xffff | 空 | 同一算术值，空指针 |
| V03 | 3 | 1 | 1 | 0x3fffffffffffffff | 17 | 商恰等于掩码，取右且输出 |
| V04 | 3 | 1 | 1 | 0xffffffffffffffff | 空 | 算术输入只放宽掩码，取商限制，出参为空 |
| V05 | 3 | 5 | 3 | 0xff | 0 | 下调因子为零，仍须写原始周期 |
| V06 | 2147483648 | 0 | 2147483647 | 0xffffffffffffffff | 23 | d 恰为 UINT_MAX，商大于 32 位，整除 |
| V07 | 1 | 1 | 0 | 0xffffffffffffffff | 17 | 最大 u64 乘积，右移后恰可用 s64 表示 |
| V08 | 9 | 63 | 0 | 0xffffffff | 空 | 11% 向下得到零，最大合法移位 |

A 按宏和 C 语句逐步记录 d、r、Q、比较和所选操作数、C、m−a、P、H、有无写及写入单位、N。检查局部临时变量与对调用者的写。只有 V01、V02、V08 从 11% 帮助函数的输入 m 推得相应 a，其余以接口独立实参为准。CS L249、254 是实际消费 maxadj 的上下文。该上下文不假设已调用本题外层函数。

B 以整数不等式独立建模。C 是满足 0≤x≤h 且 x×d≤U 的最大整数，借 C==h 或 (C+1)×d>U 证明取到最大，上式在无界纸面整数中验证。再直接按 N=⌊C×(m−a)/2^(s+1)⌋验返回，按已选上限验输出。用 Qd+r=U、0≤r<d，H×2^s≤P<(H+1)×2^s 和 2N≤H<2N+2 验每个舍入。V08 的 2^64 是数学分母，不能把它写为 C 中左移 64 位的表达式。最小值相等处的取支和输出有无从单独的源码守卫映射。B 的数据与每个 DOT 真箭头独立产生，之后才与 A 作语义归一核对。

两路对账应保留每案数值，下面的设计核对值以十进制给出。

| 案 | Q / r | Q 与 h | C（cycles） | P | H（ns） | N（ns） | 输出写次数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 166186883546932897 / 48 | > | 65535 | 5832615 | 5832615 | 2916307 | 1 |
| V02 | 166186883546932897 / 48 | > | 65535 | 5832615 | 5832615 | 2916307 | 0 |
| V03 | 4611686018427387903 / 3 | = | 4611686018427387903 | 9223372036854775806 | 4611686018427387903 | 2305843009213693951 | 1 |
| V04 | 4611686018427387903 / 3 | < | 4611686018427387903 | 9223372036854775806 | 4611686018427387903 | 2305843009213693951 | 0 |
| V05 | 3074457345618258602 / 3 | > | 255 | 0 | 0 | 0 | 1 |
| V06 | 4294967297 / 0 | < | 4294967297 | 4294967297 | 4294967297 | 2147483648 | 1 |
| V07 | 18446744073709551615 / 0 | = | 18446744073709551615 | 18446744073709551615 | 9223372036854775807 | 4611686018427387903 | 1 |
| V08 | 2049638230412172401 / 6 | > | 4294967295 | 38654705655 | 0 | 0 | 0 |

零也是实值。V05 的原始周期上限为 255，H 和 N 皆为 0。V08 没有输出单元，H 和 N 也为 0。V01/V02 的取整结果相同，输出副作用不同。V03/V04 的 C 相同，比较关系不同。V06 的上限 4294967297 可区分周期与纳秒，也可查出过早窄化。V07 在 s64 返回前已移位。把这些成对差异写进最终 T、A、B、E 的确切消费处。

## 两张图的边、复算和原始样本

A 用可解析 YAML，B 用非 strict 有向 DOT，边 ID 各自唯一。E03/E04 是两条同端点边。每案每边各有一个可独立解出的实体，带方向、条件、取次/零取原因、局部前后值、实际读取和写入、单位、终点及实际源窗。可能出处与实际取出处分列。零格保留明确未取条件与空的实际动作。DOT 将属性绑到该边真实箭头，读者能直接在原始字节中找回。

| 边 | 尾 → 首 | 本边动作 | 实用依据（物理行） |
| --- | --- | --- | --- |
| E01 | entry → numerator | 按值接收四个标量和指针，局部 max_cycles 初始化 U | CS 153–156、162，LIMIT 38 |
| E02 | numerator → cap | 形成 d，取 r 并以 Q 替换局部被除数 | CS 163，DIV 44–50 |
| E03 | cap → cycles | 严格 Q<h，选左操作数 Q | CS 171，MIN 51、28 |
| E04 | cap → cycles | Q≥h，选右操作数 h。分别记大于和等于 | CS 171，MIN 51、28 |
| E05 | cycles → delta | 形成 m−a，按 u64 得 P | CS 172，CY 94–95 |
| E06 | delta → scaled | 按 s 右移，s64 返回并回赋给 u64 H | CY 93–95，CS 156、172 |
| E07 | scaled → store | max_cyc 非空，选中写路径，守卫本身不写 | CS 175 |
| E08 | scaled → margin | max_cyc 为空，未取 L176 写入 | CS 175、179 |
| E09 | store → margin | 写出 C 个周期后流至折半 | CS 176、179 |
| E10 | margin → done | 局部 H 折半，按 u64 返回 N 个纳秒 | CS 153、179、181 |


| 坐标 | 每图物理格/取格/零格/总取次 | 本案写入次数 |
| --- | --- | --- |
| V01 | 10/8/2/8 | 1 |
| V02 | 10/7/3/7 | 0 |
| V03 | 10/8/2/8 | 1 |
| V04 | 10/7/3/7 | 0 |
| V05 | 10/8/2/8 | 1 |
| V06 | 10/8/2/8 | 1 |
| V07 | 10/8/2/8 | 1 |
| V08 | 10/7/3/7 | 0 |

每图 80/61/19/61。E01 至 E10 的总取次依次为 8、8、2、6、8、8、5、3、5、8。选 V02、V03、V06，两个图分别冻结三样，每图 30/23/7/23，合取覆盖十种边。两图共六份、60 个实体，其中 B 有 30 次实箭头回取。V03 与 V06 都实写，用值区分相等和严格小于。V02 的空指针覆盖 E08。每次返回 1 个标量，共 8 次，调用者单元被写 5 次，入参按值且不被回写，外部单元旧值实读 0 次。局部初值、商余、移位和输出存储各列，不据此计机器访存次数。

冻结后分别从 A 的实际键和值、B 的实际箭头与逐案属性重数 80 格。先按案、再按边、全图、各图三样和两图六样求和。对作者自检、M/T/A/B/D/E 里每个声称的总数和方向反查最终文件。E 和任何实际消费这些样本的 D 直接登记各图固定版本、字节/LF、Blob/SHA、真实签名键/行/值/时标、夹具和三样逐格定位，B 同时登记对应实箭头的方向与专属 edge_id。冻结后另读该版本，再验正格动作值及全零格。

## 九个计划的逐字引文

E 每槽按 P2 真实符号、限定路径和 1–5 个连续物理原行，自固定 time 对象复切，保留 TAB、空行及实际行尾。另外列定义范围和消费这一段的确切命题。下表仅作验收计划，设计席 P6 为 0/0/0。成品的 P6 按最终实际标记逐件重算。

| 槽 | 固定文件 / 符号 | 真实定义 | 逐字原窗 | B/LF/CR/TAB | 含尾 SHA |
| --- | --- | --- | --- | --- | --- |
| 1 | CS · clocks_calc_max_nsecs | L153–182 | L162–163 | 60/2/0/2 | 00ab1be8b3ff |
| 2 | CS · clocks_calc_max_nsecs | L153–182 | L171–172 | 104/2/0/2 | 7ab3227d71d9 |
| 3 | CS · clocks_calc_max_nsecs | L153–182 | L175–176 | 39/2/0/3 | 92f3d91bda52 |
| 4 | CS · clocks_calc_max_nsecs | L153–182 | L179–181 | 38/3/0/2 | 2a0349bc5b2c |
| 5 | CY · clocksource_cyc2ns | L92–96 | L93–95 | 104/3/0/7 | 4bb40f007dee |
| 6 | DIV · do_div | L44–50 | L45–49 | 160/5/0/40 | fcf6bd00eea6 |
| 7 | MIN · __cmp | L28 | L28 | 50/1/0/2 | 83f125d213cd |
| 8 | MIN · min | L51 | L51 | 34/1/0/2 | b10bf45d30af |
| 9 | CS · clocksource_max_adjustment | L127–136 | L133–135 | 63/3/0/3 | 8c832f8de907 |

M、T、A、B、D 的专题引文槽计划为 0，E 计划 9 个。每个实际“已核”必须对应独立复切的命题与原文。不能用注释中旧宏、宽导航范围、空行或整件摘要给一条操作背书。P3 对直接 master 的启动自检逐字重取公约 §1 第 2 条，物理 CONV L6 如下。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

time 与 direct master 的两处金丝雀分别核相同整行与 Blob，并保留历史 master 的独立旧行。比较历史版本时重核每对指定行各命中自身片段且对侧差异片段为零。记录完整 ref、固定对象和实际比较时间，区分直接 master 与 source-master 历史 HEAD。合同不通过编译验证。

## 原账、原始技术门与逐项可重开目录

I227 全件 112938 字节、680 物理行，Blob 61b5fad75041、SHA b82777a8f338。限定 ID 与六列原签词位于 L325–519（含尾 SHA 26681aa606a5），实签 L680（3b412a4eab3a）。前 193 项同时可定位 I226 和 AD226。以第 227 批将发表的 reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md 唯一嵌入的具名原件为公开入口。正式实发后复切内件完整字节、计算实际内外行偏移、验每行原文再记外部物理行。现据已采纳原笔使用内部行号。每个 ID 的六列（当前签词、前审原词、I226/AD226、D227 行及本次所核原笔等）均由该行恢复。各件只索引自己消费的行。D228 对完整 195 项逐 ID 独立复核。

| 限制明确的原 ID | I227 原签词 | I227 实际原行 / 含尾 SHA | 实发 D227 或独审起点 |
| --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | L325 3dc95fad53bb | D227 L44 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | L326 4636bf50f61c | D227 L45 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | L327 97cf83df85b5 | D227 L46 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | L328 257d4251892e | D227 L47 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | L329 e9ee13aefcf9 | D227 L48 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | L330 a01208a5fb08 | D227 L49 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | L331 0b17e3baddcf | D227 L50 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | L332 c5c7cee15eb3 | D227 L51 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | L333 1f5d1f3ca286 | D227 L52 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | L334 14934fd16881 | D227 L53 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | L335 34be9344fb29 | D227 L54 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | L336 4a6a0ac3c9f8 | D227 L55 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | L337 d68235ef0ea6 | D227 L56 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | L338 c743e7bd9cc5 | D227 L57 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | L339 05103f4cbc0a | D227 L58 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | L340 61f30616f936 | D227 L59 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | L341 bbbe150660e8 | D227 L60 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | L342 324ca2054657 | D227 L61 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | L343 9bd2adba6721 | D227 L62 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | L344 b4b8e945e4a1 | D227 L63 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | L345 6afff4bbb8a6 | D227 L64 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | L346 0c9ec2aa5c48 | D227 L65 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | L347 5d9aea930b8c | D227 L66 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | L348 cb83e4793936 | D227 L67 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | L349 50dd330f7e0e | D227 L68 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | L350 c969cd9a8b57 | D227 L69 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | L351 8bbb70fc17e3 | D227 L70 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | L352 81a2cbfe1b69 | D227 L71 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | L353 7cfecba47e2c | D227 L72 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | L354 961ce7f0f760 | D227 L73 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | L355 30b4a853395d | D227 L74 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | L356 010395629189 | D227 L75 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | L357 701d378178ee | D227 L76 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | L358 9a0f3275f038 | D227 L77 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | L359 71c095bb1ef0 | D227 L78 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | L360 8598213289d5 | D227 L79 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | L361 01321d23ab07 | D227 L80 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | L362 1670fb4992e6 | D227 L81 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | L363 52ea90515f69 | D227 L82 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | L364 c9a845618531 | D227 L83 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | L365 7b69557ce17c | D227 L84 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | L366 45eb7ec172e1 | D227 L85 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | L367 4c380b82ceff | D227 L86 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | L368 d58a1d4f0432 | D227 L87 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | L369 b52aa04de51c | D227 L88 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | L370 9b3d195cb551 | D227 L89 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | L371 68cc54e08dcc | D227 L90 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | L372 cad2b71bced7 | D227 L91 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | L373 8e5975ea40ca | D227 L92 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | L374 4fd8eb1e5207 | D227 L93 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | L375 a7b753b75d56 | D227 L94 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | L376 273ee2f7c205 | D227 L95 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | L377 0a8ca5ef8ab2 | D227 L96 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | L378 7103138e498b | D227 L97 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | L379 8d037297bed7 | D227 L98 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | L380 b2c74553c165 | D227 L99 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | L381 f43b3038f7a4 | D227 L100 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | L382 b1c03aeefaae | D227 L101 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | L383 40b4fdb4981c | D227 L102 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | L384 8fc296460645 | D227 L103 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | L385 68184baf4134 | D227 L104 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | L386 5901d6cc6bbf | D227 L105 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | L387 f06195ca6c18 | D227 L106 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | L388 1f943e07cadc | D227 L107 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | L389 966efd8e2f69 | D227 L108 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | L390 319ffaab6f76 | D227 L109 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | L391 b142c2b8eb1d | D227 L110 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | L392 7cfeef62f440 | D227 L111 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | L393 13d427dbcd8a | D227 L112 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | L394 3c08ad6e5e1e | D227 L113 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | L395 a47e01e54b59 | D227 L114 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | L396 a43805e54378 | D227 L115 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | L397 5e77d4b1ee36 | D227 L116 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | L398 9f838158ea12 | D227 L117 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | L399 10aca0bdb13e | D227 L118 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | L400 fc034deeb444 | D227 L119 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | L401 24845da83b88 | D227 L120 |
| MyOS2:178:U178-01 | 维持技术待证 | L402 748615037304 | D227 L121 |
| MyOS2:178:U178-02 | 维持技术待证 | L403 ce131666334a | D227 L122 |
| MyOS2:178:U178-03 | 维持技术待证 | L404 74a265259659 | D227 L123 |
| MyOS2:178:U178-04 | 维持技术待证 | L405 949e0be33ecd | D227 L124 |
| MyOS2:179:U179-01 | 维持技术待证 | L406 acec2d546e8c | D227 L125 |
| MyOS2:179:U179-02 | 维持技术待证 | L407 43e88200b888 | D227 L126 |
| MyOS2:180:U180-01 | 维持技术待证 | L408 a8c9157a442f | D227 L127 |
| MyOS2:180:U180-02 | 维持技术待证 | L409 6237b6b9e5b9 | D227 L128 |
| MyOS2:181:U181-01 | 维持技术待证 | L410 8708df8c09da | D227 L129 |
| MyOS2:181:U181-02 | 维持技术待证 | L411 10886b82d4ef | D227 L130 |
| MyOS2:182:U182-01 | 维持技术待证 | L412 9cb53cc420e1 | D227 L131 |
| MyOS2:182:U182-02 | 维持技术待证 | L413 17b112157892 | D227 L132 |
| MyOS2:183:U183-01 | 维持技术待证 | L414 96bba68bade0 | D227 L133 |
| MyOS2:183:U183-02 | 维持技术待证 | L415 4a447a1f99dc | D227 L134 |
| MyOS2:184:U184-01 | 维持技术待证 | L416 5d267f9a7331 | D227 L135 |
| MyOS2:184:U184-02 | 维持技术待证 | L417 82d8bb99f68f | D227 L136 |
| MyOS2:184:U184-03 | 维持技术待证 | L418 3daa2f9bf794 | D227 L137 |
| MyOS2:185:U185-01 | 维持技术待证 | L419 1c64b179dc7a | D227 L138 |
| MyOS2:185:U185-02 | 维持技术待证 | L420 cb82c8aaecec | D227 L139 |
| MyOS2:186:U186-01 | 维持技术待证 | L421 615f821dcebd | D227 L140 |
| MyOS2:186:U186-02 | 维持技术待证 | L422 9e2c2dccd139 | D227 L141 |
| MyOS2:186:U186-03 | 维持技术待证 | L423 47bb0d242f08 | D227 L142 |
| MyOS2:187:U187-01 | 维持技术待证 | L424 fd5f3a17922f | D227 L143 |
| MyOS2:187:U187-02 | 维持技术待证 | L425 b40a5c3d0e88 | D227 L144 |
| MyOS2:188:U188-01 | 维持技术待证 | L426 0f6301499924 | D227 L145 |
| MyOS2:188:U188-02 | 维持技术待证 | L427 775ee2454879 | D227 L146 |
| MyOS2:189:U189-01 | 维持技术待证 | L428 bd5e5d541178 | D227 L147 |
| MyOS2:189:U189-02 | 维持技术待证 | L429 a8e87786d2d3 | D227 L148 |
| MyOS2:190:U190-01 | 维持技术待证 | L430 167323319aef | D227 L149 |
| MyOS2:190:U190-02 | 维持技术待证 | L431 c101954812bb | D227 L150 |
| MyOS2:191:U191-01 | 维持技术待证 | L432 a1548de97752 | D227 L151 |
| MyOS2:191:U191-02 | 维持技术待证 | L433 fc34af969454 | D227 L152 |
| MyOS2:192:U192-01 | 维持技术待证 | L434 f2bcb561fb96 | D227 L153 |
| MyOS2:192:U192-02 | 维持技术待证 | L435 a55b3785cf76 | D227 L154 |
| MyOS2:193:U193-01 | 维持技术待证 | L436 75b0e7d2c61b | D227 L155 |
| MyOS2:194:U194-01 | 维持技术待证 | L437 586a4eb25f67 | D227 L156 |
| MyOS2:195:U195-01 | 维持技术待证 | L438 82c8f6e035a0 | D227 L157 |
| MyOS2:196:U196-01 | 维持技术待证 | L439 20d55c266cee | D227 L158 |
| MyOS2:197:U197-01 | 维持技术待证 | L440 a7d13584ed56 | D227 L159 |
| MyOS2:198:U198-01 | 维持技术待证 | L441 c48a49beffaf | D227 L160 |
| MyOS2:199:U199-01 | 维持技术待证 | L442 65b5b79a2265 | D227 L161 |
| MyOS2:200:U200-01 | 维持技术待证 | L443 277747adfd1b | D227 L162 |
| MyOS2:201:U201-01 | 维持技术待证 | L444 fd8a5a68ed92 | D227 L163 |
| MyOS2:202:U202-01 | 维持技术待证 | L445 d18a690b0985 | D227 L164 |
| MyOS2:203:U203-01 | 维持技术待证 | L446 12880a863ead | D227 L165 |
| MyOS2:204:U204-01 | 维持技术待证 | L447 64b172268ded | D227 L166 |
| MyOS2:205:U205-01 | 维持技术待证 | L448 5a186990b770 | D227 L167 |
| MyOS2:206:U206-01 | 维持技术待证 | L449 dae417e0f383 | D227 L168 |
| MyOS2:207:U207-01 | 维持技术待证 | L450 9524d6588a36 | D227 L169 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | L451 99f5476c1c15 | D227 L170 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | L452 5ae5047a79e2 | D227 L171 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | L453 f9d775bfd8f0 | D227 L172 |
| MyOS2:208:U208-01 | 维持技术待证 | L454 39753dbf1fe5 | D227 L173 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | L455 691fbac680b3 | D227 L174 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | L456 d6bdea53b932 | D227 L175 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | L457 19399694c9a3 | D227 L176 |
| MyOS2:209:U209-01 | 维持技术待证 | L458 c9db77394405 | D227 L177 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | L459 9d5c377d2bdc | D227 L178 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | L460 7a87caf089e4 | D227 L179 |
| MyOS2:210:U210-01 | 维持技术待证 | L461 986ea8cdf33c | D227 L180 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | L462 540107be7202 | D227 L181 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | L463 8ed485269c00 | D227 L182 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | L464 b2e48aa0ff4b | D227 L183 |
| MyOS2:211:U211-01 | 维持技术待证 | L465 0c6dba779cdc | D227 L184 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | L466 14e45c68cdf5 | D227 L185 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | L467 3e9a688ec9c7 | D227 L186 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | L468 2339a43a3ade | D227 L187 |
| MyOS2:212:U212-01 | 维持技术待证 | L469 2ce5507a3de7 | D227 L188 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | L470 504584b74557 | D227 L189 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | L471 5d20faa6de28 | D227 L190 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | L472 f35a9eb6baa9 | D227 L191 |
| MyOS2:213:U213-01 | 维持技术待证 | L473 812a350c980b | D227 L192 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | L474 26822e363963 | D227 L193 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | L475 7567b69d4466 | D227 L194 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | L476 8d2dd6df0819 | D227 L195 |
| MyOS2:214:U214-01 | 维持技术待证 | L477 3d339d3f977c | D227 L196 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | L478 079e4455714a | D227 L197 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | L479 a282faf4faa6 | D227 L198 |
| MyOS2:215:U215-01 | 维持技术待证 | L480 9d74dd3e04b7 | D227 L199 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | L481 f990047b549d | D227 L200 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | L482 985b9b00c665 | D227 L201 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | L483 74de4f062c98 | D227 L202 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | L484 8c74e1197487 | D227 L203 |
| MyOS2:216:U216-01 | 维持技术待证 | L485 d7ae434a2dfc | D227 L204 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | L486 52ee5b53ad69 | D227 L205 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | L487 fba026328323 | D227 L206 |
| MyOS2:217:U217-01 | 维持技术待证 | L488 60a8ee7260a0 | D227 L207 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | L489 1db0bc3f81e6 | D227 L208 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | L490 1bb1c92f6c9d | D227 L209 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | L491 b3882842128e | D227 L210 |
| MyOS2:218:U218-01 | 维持技术待证 | L492 0d3180b01eb6 | D227 L211 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | L493 1754bedf20fa | D227 L212 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | L494 5c8ac161ad33 | D227 L213 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | L495 653db5ee180a | D227 L214 |
| MyOS2:219:U219-01 | 维持技术待证 | L496 7d63f9abc4d0 | D227 L215 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | L497 d462e9876e5c | D227 L216 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | L498 ff05dd193896 | D227 L217 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | L499 60a21af6e938 | D227 L218 |
| MyOS2:220:U220-01 | 维持技术待证 | L500 bad75eb0cf4c | D227 L219 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | L501 dd5922753e3f | D227 L220 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | L502 b701a9e6a23a | D227 L221 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | L503 eb06c5f82f54 | D227 L222 |
| MyOS2:221:U221-01 | 维持技术待证 | L504 b826a183c389 | D227 L223 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | L505 21fc945045c2 | D227 L224 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | L506 b6303489c4e7 | D227 L225 |
| MyOS2:222:U222-01 | 维持技术待证 | L507 ab0b19803076 | D227 L226 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | L508 2f1e372fc6ac | D227 L227 |
| MyOS2:223:U223-01 | 维持技术待证 | L509 83d577db1219 | D227 L228 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | L510 cb378be0a539 | D227 L229 |
| MyOS2:224:U224-01 | 维持技术待证 | L511 8cea4fadc1ca | D227 L230 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | L512 d71ba16c21ab | D227 L231 |
| MyOS2:225:U225-01 | 维持技术待证 | L513 815bf55c1381 | D227 L232 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | L514 2f618dacb08a | D227 L233 |
| MyOS2:226:U226-01 | 维持技术待证 | L515 9df767bf73c2 | D227 L234 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 本次签闭 | L516 74478b8bed34 | D227 L235 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 本次签闭 | L517 af8f32f92144 | D227 L236 |
| MyOS2:227:U227-01 | 本批新增技术待证 | L518 8f750509a0c2 | D227 L41 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 本批新增开放文档 | L519 a9bf622e2fac | I227 L190–201 |

195 行的五类原签词依次为维持已闭 115、本次签闭 2、维持技术待证 76、本批新增技术待证 1、本批新增开放文档 1。227 审后 117 已闭、1 开放、77 技术待证，总 195。D00 为独审总状态，另列于 I227 L521。设计与下批作者均不能预签闭。228 作者无新技术首登时冻结 117/1/77/195。确有一个新门时冻结 117/1/78/196。作者实际闭文档 0、实际开文档 0，新增技术实数按实登。其他实有情形逐项说明，以实际原笔计数。

下表合并各技术门的直接定位。每件的固定路径、版本和签名入口见紧随其后的文件字典。原门实值按物理字节和 YAML 类型化键独立双向核。D227 旧技术导航另保留角色、缺失角色、父键、布尔/零/空、兄弟见证及原签时。这些资料可直接取其单项键下的字段。不得把历史导航当成新的原始技术证据。

| 限定 ID | 首次实发件 / 直接根键 | 根物理窗 / 含尾 SHA | 有类型根值 SHA / 字段数 | I227 技术目录行 / D227 实录行 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 /evidence_boundaries/0 | L51–67 56456540ca82 | 8f7f3b7c4389 / 10 | 241 / 238 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 /evidence_boundaries/1 | L68–82 4777fd42503f | dd82110248ee / 10 | 242 / 239 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 /evidence_boundaries/0 | L527–546 f9ae19f9c959 | f61fb0ce4690 / 11 | 243 / 240 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 /evidence_boundaries/1 | L547–562 c29f337548a2 | 47066cde47cb / 10 | 244 / 241 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 /evidence_boundaries/0 | L474–493 81d43d608ab2 | 54a253f60c28 / 10 | 245 / 242 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 /evidence_boundaries/1 | L494–508 3cbbccd83692 | 8df9cbf6797d / 10 | 246 / 243 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 /evidence_boundaries/0 | L841–875 1adf4dc58399 | 8ca506a36211 / 11 | 247 / 244 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 /evidence_boundaries/1 | L876–898 9202cfcf5af9 | 9171b2985fd6 / 11 | 248 / 245 |
| MyOS2:178:U178-01 | OD178 /evidence_boundaries/0 | L472–506 588cf47ee207 | 2bd643613bef / 12 | 249 / 246 |
| MyOS2:178:U178-02 | OD178 /evidence_boundaries/1 | L507–540 a8b895ad6c59 | 116441e01f78 / 12 | 250 / 247 |
| MyOS2:178:U178-03 | OD178 /evidence_boundaries/2 | L541–569 8cabcfcb68b4 | e72d0750ef4d / 12 | 251 / 248 |
| MyOS2:178:U178-04 | OD178 /evidence_boundaries/3 | L570–602 8660d3953c3f | bfa745a2b46e / 12 | 252 / 249 |
| MyOS2:179:U179-01 | OD179 /current_evidence_boundaries/0 | L733–773 b693c5f7f138 | 4a7a30f5305e / 11 | 253 / 250 |
| MyOS2:179:U179-02 | OD179 /current_evidence_boundaries/1 | L774–814 731c3e534b2f | 39b9bd87383a / 11 | 254 / 251 |
| MyOS2:180:U180-01 | OD180 /new_technical_items/0 | L507–545 697552d90a76 | 995ce3ec923b / 11 | 255 / 252 |
| MyOS2:180:U180-02 | OD180 /new_technical_items/1 | L546–568 26e503ca2de4 | e924ed2b54f8 / 11 | 256 / 253 |
| MyOS2:181:U181-01 | OD181 /new_technical_gaps/0 | L799–853 1ec50249dd4a | 9c8e65a25001 / 12 | 257 / 254 |
| MyOS2:181:U181-02 | OD181 /new_technical_gaps/1 | L854–904 589d566503fe | c7e1dbd6eae1 / 11 | 258 / 255 |
| MyOS2:182:U182-01 | OD182 /new_technical_gaps/0 | L777–793 2b2c5cde6d76 | f9f47b6a7550 / 11 | 259 / 256 |
| MyOS2:182:U182-02 | OD182 /new_technical_gaps/1 | L794–809 111b38787c92 | 3d3788020dbc / 11 | 260 / 257 |
| MyOS2:183:U183-01 | OD183 /new_technical_gaps/0 | L736–754 416366a97e86 | 0afb35d5afb4 / 11 | 261 / 258 |
| MyOS2:183:U183-02 | OD183 /new_technical_gaps/1 | L755–770 f4db8f7a5d4a | ca4b72d80ce2 / 11 | 262 / 259 |
| MyOS2:184:U184-01 | OD184 /new_technical_gaps/0 | L1088–1098 f067e1e05d03 | 8606b5863a0a / 11 | 263 / 260 |
| MyOS2:184:U184-02 | OD184 /new_technical_gaps/1 | L1099–1109 ecd7329838b4 | 722b5a6623c7 / 11 | 264 / 261 |
| MyOS2:184:U184-03 | OD184 /new_technical_gaps/2 | L1110–1120 7955c3a7a7f2 | f149f8e51306 / 11 | 265 / 262 |
| MyOS2:185:U185-01 | OD185 /new_technical_gaps/0 | L1869–1892 bcd81c7cf655 | bb24931b2e8d / 11 | 266 / 263 |
| MyOS2:185:U185-02 | OD185 /new_technical_gaps/1 | L1893–1908 3e5c74b88cf8 | 1d3bf9bb6518 / 11 | 267 / 264 |
| MyOS2:186:U186-01 | OD186 /new_technical_gaps/0 | L3733–3748 559cc037ee23 | 59eb2c2532dc / 11 | 268 / 265 |
| MyOS2:186:U186-02 | OD186 /new_technical_gaps/1 | L3749–3764 742018361e7a | e186bf0abdf6 / 11 | 269 / 266 |
| MyOS2:186:U186-03 | OD186 /new_technical_gaps/2 | L3765–3781 deff99067b86 | 4616ba43d896 / 11 | 270 / 267 |
| MyOS2:187:U187-01 | OD187 /new_technical_gaps/0 | L908–923 171c4102cb71 | b663144fe8c9 / 11 | 271 / 268 |
| MyOS2:187:U187-02 | OD187 /new_technical_gaps/1 | L924–939 7017848c1caf | 35096968716b / 11 | 272 / 269 |
| MyOS2:188:U188-01 | OD188 /new_technical_gaps/0 | L930–940 61798bf7a2ff | 38f414ec9979 / 11 | 273 / 270 |
| MyOS2:188:U188-02 | OD188 /new_technical_gaps/1 | L941–951 52a8c694e7f2 | d2ef394cb780 / 11 | 274 / 271 |
| MyOS2:189:U189-01 | OD189 /new_technical_gaps/0 | L2126–2160 7d91989865cc | 637a16f5c419 / 11 | 275 / 272 |
| MyOS2:189:U189-02 | OD189 /new_technical_gaps/1 | L2161–2189 1bdccdb849c3 | 5f438cc55ea1 / 11 | 276 / 273 |
| MyOS2:190:U190-01 | OD190 /new_technical_gaps/0 | L913–928 cf4b5504dec9 | b8d34f9f2787 / 11 | 277 / 274 |
| MyOS2:190:U190-02 | OD190 /new_technical_gaps/1 | L929–943 e1e5e305c849 | 140f472a0385 / 11 | 278 / 275 |
| MyOS2:191:U191-01 | OD191 /new_technical_gaps/0 | L1920–1936 b6d773508bb7 | bb9c87e3c93e / 11 | 279 / 276 |
| MyOS2:191:U191-02 | OD191 /new_technical_gaps/1 | L1937–1951 a0a4c1a9adc5 | 5e438a401f48 / 11 | 280 / 277 |
| MyOS2:192:U192-01 | OD192 /new_technical_gaps/0 | L3353–3399 61ecd11e0dca | 27fa5756e9f5 / 11 | 281 / 278 |
| MyOS2:192:U192-02 | OD192 /new_technical_gaps/1 | L3400–3434 e9505acc85e7 | a6d53dc8e1b7 / 11 | 282 / 279 |
| MyOS2:193:U193-01 | OD193 /new_technical_gaps/0 | L266 a9a5c78a2bc6 | 7706402024c7 / 11 | 283 / 280 |
| MyOS2:194:U194-01 | OD194 /new_technical_gaps/0 | L315 68bcd3d05fbc | 490b3f3690c5 / 11 | 284 / 281 |
| MyOS2:195:U195-01 | OD195 /new_technical_gaps/0 | L233 3ac724bd08d8 | a0cc8aa31ed4 / 11 | 285 / 282 |
| MyOS2:196:U196-01 | OD196 /new_technical_gaps/0 | L175 93e9c6b2e554 | aedf8ebdd52e / 11 | 286 / 283 |
| MyOS2:197:U197-01 | OD197 /new_technical_gaps/0 | L252 44a31fb5f001 | e8ee4ff11fdf / 12 | 287 / 284 |
| MyOS2:198:U198-01 | OD198 /new_technical_gaps/0 | L418 9850985475bc | 2513944c48ee / 14 | 288 / 285 |
| MyOS2:199:U199-01 | OD199 /new_technical_gaps/0 | L170 48c16976fc83 | 343279a3e580 / 13 | 289 / 286 |
| MyOS2:200:U200-01 | OD200 /new_technical_gaps/0 | L166 cbcc3514c58f | 8b256f7bd3bd / 9 | 290 / 287 |
| MyOS2:201:U201-01 | OD201 /new_technical_gaps/0 | L174 c6c452515dd3 | 14e2fa89b303 / 10 | 291 / 288 |
| MyOS2:202:U202-01 | OD202 /new_technical_gaps/0 | L148 871cf9a129ed | 29f61b4e34aa / 9 | 292 / 289 |
| MyOS2:203:U203-01 | OD203 /new_technical_gaps/0 | L152 e3c29607255d | 0bbd90029865 / 11 | 293 / 290 |
| MyOS2:204:U204-01 | OD204 /new_technical_gaps/0 | L158 84abf0e32ef0 | 1a4c5948d3ad / 12 | 294 / 291 |
| MyOS2:205:U205-01 | OD205 /new_technical_gaps/0 | L167 e8652db29612 | 61720fa0d28d / 12 | 295 / 292 |
| MyOS2:206:U206-01 | OD206 /new_technical_gaps/0 | L683 7e915d0869d8 | c32441ab899a / 12 | 296 / 293 |
| MyOS2:207:U207-01 | OD207 /new_technical_gaps/0 | L1209–1328 8ed20b9ab9c6 | 6845e27c2a60 / 10 | 297 / 294 |
| MyOS2:208:U208-01 | OD208 /history_records/129 | L5841 dfd7258f4f33 | d33f818b71f6 / 10 | 298 / 295 |
| MyOS2:209:U209-01 | OD209 /new_technical_gaps/0 | L1210 3e8e152ad43e | f1b39a7eff9f / 9 | 299 / 296 |
| MyOS2:210:U210-01 | OD210 /new_technical_gaps/0 | L187 dc942d988a7c | 004ea9dcd936 / 10 | 300 / 297 |
| MyOS2:211:U211-01 | OD211 /new_technical_gap | L201 21e8c5561356 | 8c43b93fa768 / 10 | 301 / 298 |
| MyOS2:212:U212-01 | OD212 /new_technical_gap | L505 619b032fd771 | fa51fb59e969 / 11 | 302 / 299 |
| MyOS2:213:U213-01 | OD213 /new_technical_gap | L1976 3bf4e4068767 | db310495dc9a / 10 | 303 / 300 |
| MyOS2:214:U214-01 | OD214 /new_technical_gap/gates | L3200 7c7ff8eb5892 | 79308c4196e0 / 10 | 304 / 301 |
| MyOS2:215:U215-01 | D215 /new_technical_gap/gate | L4917 694ff0864d25 | b66822d9a2f5 / 10 | 305 / 302 |
| MyOS2:216:U216-01 | D216 /new_technical_gap | L3735 f5251389869a | 7b4d3df48b24 / 11 | 306 / 303 |
| MyOS2:217:U217-01 | D217 /new_technical_gap | L117 7bfa733e546e | 60fb208fa4f6 / 14 | 307 / 304 |
| MyOS2:218:U218-01 | D218 /new_technical_gap | L461 4f0134a95f8c | a4b5f1e9db81 / 15 | 308 / 305 |
| MyOS2:219:U219-01 | D219 /new_technical_gap | L469 c4fbd28055fc | 867cf2a232e8 / 15 | 309 / 306 |
| MyOS2:220:U220-01 | D220 /new_technical_gap | L118 1f37f2fb67bd | a315c367aeaf / 15 | 310 / 307 |
| MyOS2:221:U221-01 | D221 /new_technical_gap | L302 f2f9f8742b97 | 6f925db0a783 / 20 | 311 / 308 |
| MyOS2:222:U222-01 | D222 /new_technical_gap | L367 83d85f2133a7 | a6084042f26a / 20 | 312 / 309 |
| MyOS2:223:U223-01 | D223 /new_technical_gap | L395 7aa15f6b03a5 | 05a2b4941f9f / 22 | 313 / 310 |
| MyOS2:224:U224-01 | D224 /new_technical_gap | L416 6e3d503a5491 | 73074900d600 / 22 | 314 / 311 |
| MyOS2:225:U225-01 | D225 /new_technical_gap | L40 f7ae2f8afa7d | 1084b4edd2c7 / 22 | 315 / 312 |
| MyOS2:226:U226-01 | D226 /new_technical_gap | L43 bc1f93b071ab | 211c5fea6056 / 22 | 316 / 313 |
| MyOS2:227:U227-01 | D227 /new_technical_gap | L41 5a277a45ec9c | 9251654122be / 20 | 317 / 41 |

前 76 门 53 份首件共 908 个直接根字段，D227 的 444 个签署字段分别回到首件。新 U227-01 的 20 个直接字段、原时、三个限制和六个见证独立定位。合计 77 门、54 份首次实发 D、928 个根字段。旧门未设首时保留“原门无独立首登时标”与真实文件签署入口。完整恢复按每行的原始根键取实际字段顺序、类型、原值及哈希，从 D227 L238–313 /technical_gates/<限定ID> 进相应时标和角色键，从 L315–367 /original_source_signatures/<件> 进每一原签字段。旧 75 门的 306 个角色定位、724 个显式布尔/零/空、106 个兄弟见证沿 I227 L237 的已审事实和 D227 对应实键重开。U226-01 另取其六个冻结样本，U227-01 另取 D227 L41 的 /new_technical_gap/graph_origins、L42 的首登原件，A227/B227 各三样 V02、V04、V06。
下表目录均以 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 为前缀，以 /deferred-findings.yaml 为后缀，位于该行固定执行提交。路径在此展开一次，即可从任一门的根键回到首件。最后一列为 D227 中能打开该原签字段集合的真实行。D227 自己取其 /author_signature。

| 代号 | 固定执行提交 | 两固定部分中间的目录 | 首件 Blob / SHA | D227 署名索引或本件实签 |
| --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | kernel-packed-bcd-174 | c81b9a45724b / 398b6196d06c | L315 214d319c2eda |
| OD175 | 3221fd6694e9 | kernel-rtc-calendar-fields-175 | a66a6c581707 / 5ecce74e398f | L316 51f757c6e065 |
| OD176 | bebc77514916 | kernel-wide-product-scaling-176 | 77c1375c5c4a / 28dcd06f772c | L317 f893c50976d8 |
| OD177 | b96fa017a84c | kernel-integer-rounding-177 | 49c4f06742a6 / f79eb0bea32a | L318 6cd7c02d73ac |
| OD178 | 44222d7c168a | kernel-bit-rotation-sign-extension-178 | c55110b0bba0 / e3422e41eb11 | L319 f09213acf591 |
| OD179 | 6ffe327fdab7 | kernel-uuid-guid-field-layout-179 | 0366cee79d7c / 1aa7483a310e | L320 656e37808401 |
| OD180 | 341c0ed276d6 | kernel-elf-info-fields-180 | 441fb44a45b7 / f493b3e6e9e5 | L321 36e5275c34d3 |
| OD181 | f604678d9ef1 | kernel-device-number-fields-181 | 3dc3a8a1770b / aa103613d1de | L322 14b1e904a20f |
| OD182 | 792c5000c8c5 | kernel-pci-class-dispatch-182 | e4507e5d6c53 / cc9d65f15dd7 | L323 bfcb9a4d1f19 |
| OD183 | e6afac9fce0a | kernel-keyboard-scancode-consumption-183 | e9a32ec83af6 / f90cf6343285 | L324 4df96a074427 |
| OD184 | 2c5f2b3a0c4c | kernel-tty-positioned-output-184 | 54639bb4ce70 / ecb6348da76a | L325 c014ea92fa7e |
| OD185 | 3e453ef865ee | kernel-errno-name-lookup-185 | b0868cf01fcd / ac18921c7d91 | L326 35d7b3989783 |
| OD186 | a920ec4d1014 | kernel-bitmap-complement-186 | 56094b21993c / f10fc78cfaee | L327 2a2793d93f6a |
| OD187 | c7ec472fb901 | kernel-fat-alias-checksum-187 | 9e1ff679245e / ccc0bdf06a36 | L328 ed2936478e64 |
| OD188 | 40460128d004 | kernel-ata-identify-capacity-188 | a7234c53395b / 40c213b784e2 | L329 49cd07e62e60 |
| OD189 | e8a607809191 | kernel-ata-disk-naming-189 | cbf9e9cb4833 / 9a332a0f31e3 | L330 c14720e43174 |
| OD190 | 06c13a4e7176 | kernel-ata-sector-geometry-190 | d96df92b3c61 / 4c0e6b702b99 | L331 48e3d23bfa88 |
| OD191 | bca848e9ff22 | kernel-ata-multiple-count-191 | d4d815625f1d / e15fc8599a69 | L332 671f25cc172c |
| OD192 | 5d728b2a17cd | kernel-ata-taskfile-address-192 | 58841c9fb573 / b01ced01cebc | L333 8a9a3c7896c5 |
| OD193 | 6d5a42f56122 | kernel-ata-flush-capability-193 | f88a0a4333ba / 63c4238d7a8d | L334 bf16bd020abd |
| OD194 | 1c334a46913b | kernel-ata-protocol-classification-194 | f7244bcd63b3 / e1bf4828b866 | L335 4791a5225f55 |
| OD195 | 5609a30d6b6b | kernel-ata-diagnostic-capabilities-195 | cf9118a9a75f / 920039973601 | L336 8c652c62f0ae |
| OD196 | c1f4a50dcee0 | kernel-ata-sata-feature-validity-196 | 6a73a3eb70f8 / b2bebf2b1a83 | L337 5bc356d4d583 |
| OD197 | cc6afad68774 | kernel-ata-sct-capabilities-197 | 76c29ce79ada / 0a54c8e9ff91 | L338 bc643ead87c1 |
| OD198 | b726e21576be | kernel-ata-status-returns-198 | 2e987252e037 / fea5f53d413e | L339 34f943620d2e |
| OD199 | e0e958f2f59d | kernel-ata-cache-settings-199 | 7ec8b1f35322 / 638b82133d74 | L340 ed16407e98be |
| OD200 | 1e3cea1b4afd | kernel-byte-case-mapping-200 | beebd5fe6c80 / 6668aecdfb02 | L341 ad643ee4aa38 |
| OD201 | 98129d5da5ed | kernel-count-page-orders-201 | 3275c3664b30 / 54578677248f | L342 6b4ef600dab1 |
| OD202 | 477102a8ac40 | kernel-cpu-identity-fields-202 | 92c677039d6b / 2c80d3477f0d | L343 d6520099b916 |
| OD203 | a057d8d960e4 | kernel-cpu-cache-geometry-203 | c5be26050255 / 24636fd04f4a | L344 1dc67222ddf8 |
| OD204 | 37f4f7283f87 | kernel-cpu-capability-words-204 | 0c80e8b70623 / 0ac02c128bf1 | L345 16484ee3862b |
| OD205 | 8a36a195b4bd | kernel-dentry-type-state-205 | 5c86e7df9055 / 617f39ab4f3c | L346 3b4f78e0ff98 |
| OD206 | f0a53e9be8cc | kernel-fs-type-registry-206 | 82d096df3a93 / 18777c307309 | L347 c382ef016b52 |
| OD207 | b95a7b943914 | kernel-superblock-statfs-207 | 52d13a9cc2a1 / 1e38ed4e0226 | L348 c547b70af8e2 |
| OD208 | 00c3e397cfe8 | kernel-tmpfs-inode-creation-208 | b57b7087955b / dda1739f0f24 | L349 3c8b7d43bd03 |
| OD209 | c1aa06f3db5c | kernel-dcache-directory-cursor-209 | 688599f4a9fc / 8272de7c57d6 | L350 1eba1de68a97 |
| OD210 | 70ec23a6e021 | kernel-mount-tree-pathwalk-210 | e92eca9bbbae / 88d0507a6ab3 | L351 6ae6c2bfd099 |
| OD211 | 65bdd0f9361d | kernel-devtmpfs-mount-context-211 | d9c39d4bd39f / 7614e8786fd1 | L352 a32d2079b071 |
| OD212 | 3c125777367a | kernel-block-device-inode-lookup-212 | 929aa725b8da / 94b0e5417ead | L353 e01e8d1461b9 |
| OD213 | ec37b2660cd3 | kernel-cdev-range-map-213 | 9353dd80a875 / f3fd0791c6dc | L354 bb0d822e98b4 |
| OD214 | ab5082b86f47 | kernel-hlist-membership-214 | 44c196272970 / 11a17f1313d4 | L355 d74c9741f542 |
| D215 | db74f81d30f9 | kernel-block-capacity-views-215 | a7db623e07f0 / 57a495c5ff25 | L356 7e75d0edcb99 |
| D216 | d4b4805b5cd6 | kernel-list-range-dequeue-216 | cbb2c3667c7d / 72272935a77f | L357 7d4ffae34cc2 |
| D217 | aac6ed240413 | kernel-pci-header-fields-217 | 522770f17858 / c3314f23ade2 | L358 f0e392a20c45 |
| D218 | de0a3519c60a | kernel-fat-mode-attrs-218 | 34dcb3a025d1 / 97c844b52a87 | L359 a096f00f71c2 |
| D219 | 10f03c00a907 | kernel-uid-gid-projections-219 | 299336a5d1dc / 5a34a8435425 | L360 1f1b6359978b |
| D220 | b66fb134d84a | kernel-nice-priority-scales-220 | 43586e51f037 / 94222f59b7f4 | L361 ce58d7c37dd2 |
| D221 | 9810123f7254 | kernel-folio-extent-geometry-221 | 1e92fd7efea2 / d35909090da6 | L362 ba1baa6cee7e |
| D222 | bff88e261b48 | kernel-pci-function-coordinates-222 | 6162a2c185ce / 0bf61f3694bb | L363 6c354d8f37c0 |
| D223 | f87b6085b1a0 | kernel-pending-signal-selection-223 | 62bc7bbd29f8 / 2ccea048c790 | L364 2a4329c7695b |
| D224 | 1031eea0aeac | kernel-fat-first-cluster-fields-224 | 03eb91bfa6d5 / 1610699ef7b1 | L365 58fd7903e0d0 |
| D225 | edd14796a535 | kernel-signal-mask-word-edits-225 | 44f958b07364 / b84050d1fb73 | L366 f5275d3e0464 |
| D226 | 24f58445072b | kernel-workqueue-idle-threshold-226 | bd9fe22ce6c9 / 49286b5fe879 | L367 699526277f99 |
| D227 | 4e2486c25b41 | kernel-e820-map-labels-227 | aea4ec745128 / c9e509f884dc | L381 03bc4663ba9a |

从 D227 原账的 /historical_ledger 按批开实发与具名审后两个四数。226、227 另从独审及当批 D 件取实数。该对照按每批当时的冻结版本计。

| 批 | 作者冻结 | 具名审后 | 原始登记或签词定位 | I227 表行 / SHA |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 / AD216.L311-473 | L213 143da28a7eb0 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 / AD217.L300-466 | L214 8969428f9da4 |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 / AD218.L322-492 | L215 02dd6590ae08 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 / AD219.L254-428 | L216 0d4e7da57eeb |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 / AD220.L371-549 | L217 1258b4db0569 |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 / AD221.L373-554 | L218 d8d84c2c9032 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 / AD222.L405-588 | L219 6254b85fc4e1 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 / AD223.L407-592 | L220 cdd9badc8e50 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 / AD224.L425-612 | L221 63b36ee03a71 |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 / AD225.L469-658 | L222 53f3b51221d7 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226 L31–34、337，I226 L368–560 | L223 6c1ba2e3618e |
| 227 | 115/2/77/194 | 117/1/77/195 | D227 L31–36、380，I227 L325–519 | L224 ac1c52a6657a |

图证原状按实发版重开。I227 L229–233、235 和 D227 L379 保留 223 原图和 224 对 223 的每图 16 格补正（各图 72/32/40/32、三样 27/12/15/12），224 原图 72/36/36/36、三样 27/13/14/13，225 为 72/30/42/30、三样 27/11/16/11，226 为 90/54/36/54、三样 30/19/11/19。227 两图重开 A227 L188、B227 各箭头和 E227 L127–128 及 L138–262 六组样本，依前述 120/54/66/81 和 45/25/20/44 核原图。历史文档签闭入口见 I227 L235、175–188、516–517、521。旧图、各批冻结、独审签词分别保留原版本。

D228 对每项保留可重开的原始提交、仓库相对路径或已冻首登逻辑原名、精确键、物理行窗和原字节/类型值摘要。明确权限、所缺实证、阻断范围、重开人、原时和见证原键。首份 YAML 存在意外嵌套时照实保留，如 OD208 的 history_records/129、OD214 的 gates 与 D215 的 gate。缺失原字段照实报缺。可用固定文件字典和直接索引，禁止把 D227 及更早的历史索引整棵嵌回。D00-226 的两个旧项分别依 I227 L175–188 的 M/T、D 路径归档为已闭，当前 D00-227 只由新具名独审裁定。

## 六件成品与流程

后继唯一结果前缀为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/。限定新增如下六件。实派使用仓库相对路径及实际固定提交。各人的交回单使用本人私有原件。

| 件 | 新增内容和独立验收点 |
| --- | --- |
| MANIFEST.md | M 最后签，列六件、各件实有源、前五件的签名键/行/时标和冻结双摘要。登记本人 G00 与自检/发表/本人 G04 入口、P1/P6/P13 和实际统计。 |
| kernel-clocksource-conversion-span.md | T 写八案的类型、受控输入输出、副作用与两路独立核算，比较 102/103 的已做范围。本件有 R227-01 独立补正段和新旧实际证据、首时、键与用途。 |
| facts-and-boundaries.yaml | A 是按 C 源控制流制作的 YAML，8 案×10 边，每格带实际值/动作/零因与源窗，分别给按边按案、全图、三样的实算。 |
| kernel-clocksource-conversion-span-paths.dot | B 是有真实箭头及逐案属性的 DOT，以最大整数不等式和整除关系独立验算，保留比较同端点、指针写/无写及实箭头原行。 |
| deferred-findings.yaml | D 内 R227-01 由本件独立修补。继承 195 项和 77 个门，逐项回源。另列 227 的冻结、审后、当前待审与实际新增。新增门仅可据真实首时、范围、授权和所需原证登记。 |
| evidence.md | E 直接按固定源码切九槽，记录冻结 A/B 两份签名、实际哈希/样本/指针写/零格和 B 箭头。核前件真正消费处。本席已发生用量按原生事件取样。 |

各件独立给 task_id、track_id、followup_id、阶段、状态、evidence_class、produced_by、规范身份和 UUID、客户端及 UNATTESTED、上海实签、base_snapshot、inputs_read、实际 source_versions、source_ranges、open_questions。M/T/E 用 YAML 头，A、D 用原 YAML，B 用可解析首部注释。每个来源都在实际消费它的成品中立键，列仓库相对路径和完整 ref + 固定提交或逻辑原件、Blob/文件 SHA、实际物理窗含尾 SHA 与 B/LF/CR/TAB、取用的键/值/原行语义。导航范围和具体证明分开登记。同一窗口若在两件消费，各自具备可复开入口。

从最终签署成品的每个消费键反查。由该键定位实际版本及物理窗，打开原行或 JSON/YAML 有类型值，将“本件所称用途”和真实行文逐笔对照。对分支注明读的是注释、声明、定义、调用、实际 G00 或原签哪一种。空行、纯括号、导航标题或某件的整页摘要均不能承担具体语义。逐项核来源字典、原键、片段、调用上下文、身份、真实时标及方向，留下可再定位记录。文件可共享本件内的版本字典，避免将旧文档的出典字典递归拷入。任何不相符处在冻结前就从实际成品查正，独审仍独立复切。

A、B 先各自冻结和重开。若本题确有现存 77 门以外的新技术缺证，独立首登入本人私档，保留正式 ID、首时、签名、当时证据、缺口及 Owner 另授条件。随后按 D、T、E、M 顺序签出。D 和 T 的旧项补证各自直达原件。先签件仅记录后件的待办条件，后件对已经存在的签名、双摘要和行窗实取。没有新门时明确实际增量 0。关于指定构建的类型、宏和链接选用、实际 caller、具体稳定的 m/a/s/mask/out 及使用返回的同次观察须先比对既存 102/103 或其他原门。另获 Owner 许可和原证后由独立实例核回。不得从纸面结果认定真实设备、调度或定时精度。

G00 由真正实派的作者本人在 28 项完整阅读和末段确认后取得，先重取 298、同轮 227 采纳裁定内的原签和检查点全文。比对绑定、首次真实时点、两 PR 状态正文原四字段、逐页至空、讨论原件与唯一回执、两树全部非树对象、目标前缀空、在途与发表锁。第 217 批原始时序例外保留，自 218 起不得事后补开或倒填。每次压缩先单独只读核进度、最后完整返回、当前断点和最新后决，再续办。G01 查 P1–P5、普通值定义和有效域。G02 做八案和两路。G03 独立复读六件、工作令 P6/P7/P8/P10/P11/P12/P13 后交 X17 核验和实际发表。G04 由同一作者另次在本人原处核固定和活动 Contents、API Blob、原六件、旧对象、两 PR 页至空和该唯一回执，按实际停笔。然后由另一具名独审独立核算、逐项签闭或退回，后继设计席依采纳继续。X17 同轮发表裁定、检查点、合同并回读。作者不代主线签收。

P1 逐件、评论及摘要检查私人路径和连续 40 位十六进制。实际原件如含长对象名，公开只用短 12。P2/P6 物理引文用字节核，分类和实际降级按各件实标。P3 双金丝雀与直接公约见上。P4/P11 核定义和确切用途并重查旧题。P5 把模型前提和实际选用分别记。P7/P8 原门待证、另授、恢复定位分别留痕。P10 仅作 Markdown、YAML、DOT 实际属性和固定 Git/API 字节的静态解析。P12 从最终独立两图、样本及每处总数双向核回。P13 从各席自己已发生的原生 token_count 采样，缓存属于输入、推理属于输出。完整本地 P9 与项目运行均为 NOT_RUN。本阶段不运行项目程序/脚本、编译、预处理、链接、Graphviz、实机、VM、真实 I/O、安全测试或密码分析。设计席仅在本人私有处签本件。

## 设计席实读和签署

本人已完成工作令及项目规范 16 项，MA 1.1-r10.359 共用全文、接收配套和 Mne 指定段在内共 28 项。个人逐段原生回执依序为 34, 39, 44, 49, 54, 59, 64, 69, 74, 79, 84, 89, 94，末段与 FULL-RULES.md L572 核同，最终确认事件 99，个人读账 SHA c229b71f8553。

| 序 | 规范逻辑原名 | 本人实读物理行 | 固定原件 SHA |
| --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 1–610 | 199d80aca4e3 |
| 2 | agent-workspace/README.md | 1–52 | 3eacc59b473a |
| 3 | agent-workspace/conventions.md | 1–63 | 78cf52c177ed |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 1–117 | 3a38f239f4a8 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 1–108 | 87611ad53e68 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 1–41 | 9fbdaf9a174b |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 1–45 | 3c4665950f27 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 1–79 | a60f26834a71 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 1–68 | 4170527390d2 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 1–58 | e2f8e1ad062d |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 1–65 | 256e51a561a5 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 1–68 | 94610f2cbccc |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 1–140 | b48ecd092860 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 1–59 | 078c013e797e |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 1–67 | 15df133f06ce |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 1–122 | 5663f6a293fe |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 1–17 | 747381e11a89 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 1–35 | d93ef66c34dc |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 1–33 | 2895ff5b585b |
| 20 | current/behavior-guidance-entry.md | 1–49 | b6f90a7ded46 |
| 21 | agent-guidance/model-registry.md | 1–94 | d028276fd654 |
| 22 | README.md | 1–44 | 6470d9888f7e |
| 23 | commands/receive-mnemosyne-handoff.md | 1–86 | 27c9c8ae49f3 |
| 24 | current/human-approved-spec.md | 186–205 | 6565dda20b88 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md | 445–595 | 44623fc0b5cd |
| 26 | 07-review-kit.tar.gz!README.md | 1–19 | 2022395d8ee4 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 1–94 | 8a04c2610fe0 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md | 1–572 | c875594cc212 |


| 本席实读原文 | 连续物理范围（对应本席实收原生事件） |
| --- | --- |
| C297 | L1–155（131），L156–379（136），L380–590（141） |
| AD226 | L1–188（146），L189–474（151），L475–772（156） |
| K226 | L1–181（146） |
| I227 | L1–188（211），L189–430（216），L431–550（221），L551–589（228），L590–680（221） |

本人 P13 取已发生的 token_count 事件 342，UTC 2026-12-20T16:47:55.774Z，原生 JSON 去日志行尾 SHA 728619ff2b85。累计输入 5550466（含缓存 5147683），累计输出 36582（含推理 8191），总计 5587048。截至该事件单次输入峰值 241210，报告上下文窗 258400。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-228　01a29450-0f54-77f0-b1ae-07d703b141f7　gpt-6.2-astra / max　UNATTESTED　2026-12-21T00:48:29.349+08:00（上海）。
