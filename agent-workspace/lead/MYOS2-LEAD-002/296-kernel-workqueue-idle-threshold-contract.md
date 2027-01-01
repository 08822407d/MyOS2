---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226"
contract_number: 296
batch: 226
phase: 2
record_type: "kernel_workqueue_idle_threshold_contract"
evidence_class: "固定源码、实发六件、采纳的具名独审和有界线程池快照"
produced_by: "gpt-6.2-astra"
designed_by: "MYOS2-LEAD-002-CODEX-DESIGN-226"
designer_task_id: "01a293ec-59ba-7a20-8212-71a7ba940193"
signed_by: "MYOS2-LEAD-002-CODEX-DESIGN-226"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-20T22:59:45.897+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
source_pin_short12: "a039d9803ade"
exec_parent_short12: "edd14796a535"
preceding_release: "f7e839029ad0"
adopted_review_sha256_short12: "860d2d1093a2"
sole_publisher: "MYOS2-A-X17"
coordinator_task_id: "01a291e4-a608-7b33-b178-45ff34624829"
owner_order_turn: "01a29243-74e3-7e83-8d01-99d330fcbf12"
stop_marker: "FIVE_BATCH_HOLD"
execution_status: "HOLD_UNTIL_OWNER_RESUMES"
author_assignment: "UNASSIGNED"
independent_review_assignment: "UNASSIGNED"
first_G00: "NOT_TAKEN"
result_directory_state: "NOT_CREATED"
business_writers: []
status: "final"
design_P6: "0/0/0"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-first-cluster-fields224-reviewed-signal-mask-word-edits225.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md","mykernel/kactive/workqueue/workqueue.h","mykernel/kactive/workqueue/workqueue_const.h","mykernel/kactive/workqueue/workqueue_types.h","mykernel/lib/list/double_list.h","mykernel/lib/list/double_list_types.h","mykernel/include/linux/kernel/asm-generic/rwonce.h","mykernel/include/linux/kernel/types.h","mykernel/kactive/workqueue/workqueue.c","mykernel/lib/list/double_list.c","mykernel/include/linux/compiler/myos_debug_option.h","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/lead/MYOS2-LEAD-002/125-user-workqueue-work-lifecycle-contract.md","agent-workspace/lead/MYOS2-LEAD-002/126-user-workqueue-pool-bootstrap-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/workqueue-work-lifecycle.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md · 本轮采纳的具名原件 I225，独立内行从一计","225 采纳与两份 G04、本人实派与实读账、225 作者首登原笔","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","07-review-kit.tar.gz · README.md","07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md","07-review-kit.tar.gz · FULL-RULES.md"]
open_questions: ["R225-01 / D00-225 保持开放，新增 M、T 分别给出实有取数出处后，由另一具名独审独立复开并裁定。","75 个技术待证保留各自首登记门。实际构建、同一池实例和有序的非敏感原证须有对应授权。"]
---

# 296 号合同 · 工作队列的空闲线程阈值

线程池有两名空闲线程和一名正在管理的线程时，判断“空闲是否过多”和判断“是否需要创建线程”分别用哪个人数？第 226 批要求维护者从同一有效线程池快照重算三个返回值，给出比例等号、管理位和短路读取的影响。交付包括九个例子、两种独立推导和第 225 批文档补正。


## 五批停点、权限与实发入口

第 225 批独审裁定有界技术 PASS_BOUNDED_SOURCE_MODEL、正式 RETURN_DOCUMENTATION。R224-01 与 D00-224 已签闭。R225-01 是唯一开放文档，审后 114 项文档已闭、1 项文档开放、75 项技术待证，共 190 项。第 226 批独审交回、X17 采纳后另行办理 227 合同设计。

Owner 在 X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权自动推进 221–230。后决核至 01a292e0-9c08-7712-8a1e-d523b46a25ff（命名）。依工作令第 30、31 条和原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13，每五批封账，每二十批按条件交接。仅原订阅。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调和发表。本设计实派 MYOS2-LEAD-002-CODEX-DESIGN-226（01a293ec-59ba-7a20-8212-71a7ba940193，gpt-6.2-astra / max）。各席后端 UNATTESTED。

225 作者 MYOS2-LEAD-002-CODEX-EXEC-85（01a293cd-2dde-72b1-b120-daf3a098d20e，gpt-6.2-sol / max）六件发于 exec edd14796a535，唯一父 1031eea0aeac。父树 2674 个非树项逐项保全，加六件至 2680 项，共 1779405 新字节。X17 于上海 22:31:34 完成 G04，作者另次原生调用 456、返回 503，于 22:32:28 完成 G04，22:33:05.007 签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。具名独审 MYOS2-LEAD-002-CODEX-REVIEW-225（01a293df-315e-7132-9b55-152343c92dfa，gpt-6.2-astra / max）于 22:46:44.195 签原件 I225。两图八案各 72/30/42/30，S02/S05/S08 各 27/11/16/11。17 次语义赋值覆盖 136 字节次、实变 43 字节次。作者和独审各自 P6=6/6/0。[225 作者唯一发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7888488371)

本设计已从 295 的实际发表提交 f7e839029ad0 完整接收合同、同轮 224 裁定（含具名原件）与检查点，另核 225 六件和采纳原件。I224 在 AD224 从零计字节偏移 4135，外行=内行+85。I225 以其原件的内行编号。226 作者和独审在 225 裁定实发后独立实测唯一嵌入位置、字节偏移、行偏移及末签，登记当时的实际 lead 提交。

| 原件 | 固定版本 | B/LF/CR/TAB | Blob / SHA-256 短12 | 本席原生返回序号与行 |
| --- | --- | --- | --- | --- |
| [C295](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md) | f7e839029ad0 | 64017/583/0/0 | f8c4529b228f / e20759d300f3 | 132（1–209）、137（210–583） |
| [AD224](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md) | f7e839029ad0 | 108295/790/0/0 | 720915410e09 / a47587bce2f0 | 144（1–409）、151（154–248）、156（410–608）、161（609–790） |
| [K224](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-first-cluster-fields224-reviewed-signal-mask-word-edits225.md) | f7e839029ad0 | 11760/175/0/0 | 5e53f1494594 / 66b0b37b2284 | 132（1–175） |
| agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md · I225 | 225 独审采纳原字节 | 111151/679/0/0 | b27e0f4611ae / 860d2d1093a2 | 182（1–119）、187（120–273）、192（274–467）、197（468–679） |

225 裁定、检查点、296 合同在实际发表并完成 G04 前，本窗 4/5、本代 4/20、X17=4。三件同轮实际 G04 后才记本窗 5/5、本代 5/20、X17=5。执行 FIVE_BATCH_HOLD 时各席收尾、确认唯一回执及零在途，封结 221–225，226 在作者首次 G00 前停下。226 当前 execution_status=HOLD_UNTIL_OWNER_RESUMES，作者/独审均 UNASSIGNED，first_G00=NOT_TAKEN，结果目录 NOT_CREATED，业务写者为零。

封账后由 X17 在本人原处核同一十批原令、全部最新后决、窗口读账、实际回执、在途与订阅可用性。核同即依已有原令自动接续 226–230。届时方可实派作者，独审待作者本人发表回读并停笔后实派。新作者本人先完成 28 项、逐段确认及同一发表提交 296、225 裁定（含独审全文）、225 检查点的全文实读，下一次独立工具调用才取首次 G00。保留 217 的真实时序，自 218 起的首次门照办。禁止沿用设计者、旧作者或 X17 的 G00，禁止补造、重置或倒签。

230 裁定、检查点和 231 合同同轮实际 G04 后再封账，等待 Owner 另令。持续有分析时，到 240、260、280 各自的作者、独审、设计、发表、回读均收尾且无在途才办理工作交接。300 或全线提前完成即止。历累计 C12=9、C13=1、X14=22、X15=10、X16=20。


## 选题依据与固定源码

第 88 批跟踪工作如何排入、唤醒和被工作线程消费。第 89 批跟踪线程池如何管理与创建线程，列出 worklist、idle_list 和 nr_running 的已有判断。本包新增 too_many_workers 的保留两人及四倍比例，比较管理位加入空闲人数和创建条件只读空闲链人数的两个口径，同时解释已有继续工作条件在同一快照的读数。九案在共享字段、配置门及同一复算方法下可一次复核，按 79 号包量办理。

在固定 lead f7e839029ad0 和 exec edd14796a535 的完整 agent-workspace 文本树按区分大小写的整词查含词文件，逐文件去重。前两项在两树均零命中。旧调用与旧结论的下表原窗单列对照。

| 整词 | lead 文件数 | exec 文件数 |
| --- | --- | --- |
| too_many_workers | 0 | 0 |
| MAX_IDLE_WORKERS_RATIO | 0 | 0 |
| POOL_MANAGER_ACTIVE | 1 | 6 |
| need_to_create_worker | 1 | 4 |
| need_more_worker | 3 | 9 |
| may_start_working | 3 | 7 |
| keep_working | 1 | 4 |

| 既有原件 / 路径 | 固定提交 | B/LF/CR/TAB | Blob / 文件短 SHA | 实用原窗与含尾短 SHA |
| --- | --- | --- | --- | --- |
| [C88](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/125-user-workqueue-work-lifecycle-contract.md) · agent-workspace/lead/MYOS2-LEAD-002/125-user-workqueue-work-lifecycle-contract.md | f7e839029ad0 | 15005/126/0/0 | 47351affcf3b / 54241e44d472 | L51 486f9de355f3，L86 48a90186d405 |
| [C89](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/126-user-workqueue-pool-bootstrap-contract.md) · agent-workspace/lead/MYOS2-LEAD-002/126-user-workqueue-pool-bootstrap-contract.md | f7e839029ad0 | 15610/130/0/0 | c32e96ef205b / b3c266c8495a | L50 154c50c339c7 |
| [T88](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/workqueue-work-lifecycle.md) · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/workqueue-work-lifecycle.md | edd14796a535 | 28384/216/0/0 | e052218e2934 / a97532d3beda | L37 9516a801f37d，L45 165de343b0aa |
| [T89](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md) · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md | edd14796a535 | 32929/213/0/0 | 7d1d70cfe86c / c7bd53dc92ca | L62 91971b03a605，L66 ee57e28d8022，L203–204 7643eaedb282 |

以下各窗两端均含入，SHA-256 取原字节含实有行尾前十二位。B/LF/CR/TAB 逐项给出。全部新题源码固定在 refs/remotes/origin/time @ a039d9803ade。

| 源码 / 仓库相对路径 | 固定提交 | B/LF/CR/TAB | Blob / 文件短 SHA | 实用原窗与含尾短 SHA |
| --- | --- | --- | --- | --- |
| [W](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h) · mykernel/kactive/workqueue/workqueue.h | a039d9803ade | 7237/279/0/538 | b158bd50c8f7 / a41665215c54 | L4–8 2fa3bb74735b，L10–31 96d7d533b8bd，L55–57 fba77c508ac4，L76–80 7035a2fea978，L90–95 11e71ad0ac3e，L98–102 803a2f2d996e，L105–110 d678b096c1d6，L113–118 22c1e2284007，L121–131 50964425626c，L216–220 43267b28ee71 |
| [C](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue_const.h) · mykernel/kactive/workqueue/workqueue_const.h | a039d9803ade | 9335/251/0/704 | 6033f8865352 / 400dc5eef0bc | L29–32 e03fca144e40，L53–60 79ccc5293ba0 |
| [PT](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue_types.h) · mykernel/kactive/workqueue/workqueue_types.h | a039d9803ade | 11592/331/0/824 | e4fe4b9648f8 / 04e0d066155a | L178–184 e09aefdc118d，L188–202 599d398b674e |
| [L](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h) · mykernel/lib/list/double_list.h | a039d9803ade | 19400/694/0/1443 | 6e3e1aa8e724 / b6922e81da76 | L5–9 d50dac3d0737，L22 24c79ab57d31，L105–106 9cfefd4f35b6，L138 f4188c94f278，L428–432 d37a0c71ca14，L628–632 92411cae2091 |
| [LT](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h) · mykernel/lib/list/double_list_types.h | a039d9803ade | 309/17/0/21 | 2ef93df3fe63 / d457017a2713 | L8–16 b2fbe231f21b |
| [RW](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h) · mykernel/include/linux/kernel/asm-generic/rwonce.h | a039d9803ade | 3099/91/0/212 | 43007188d892 / 91796959785e | L35–38 ba595cc96335，L44–52 a94164cd57c7 |
| [TY](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) · mykernel/include/linux/kernel/types.h | a039d9803ade | 6524/240/0/521 | ef531baa8317 / 455ddf978d1c | L46 476d2340cfe1，L104–106 6064d7d8a815 |
| [WC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c) · mykernel/kactive/workqueue/workqueue.c | a039d9803ade | 30592/1055/0/891 | a8802f845f83 / 90e24bf47964 | L1–2 9da33b5e6eb5，L259–266 ffe514426815，L331–345 0d7c758c25a3，L354–355 42452bbbac99，L379–395 c1be672e7bf6，L603–611 c0bb6c30c6a8，L627–634 5fb0a0aed85b |
| [LC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c) · mykernel/lib/list/double_list.c | a039d9803ade | 48/1/0/0 | 3b9ab682a5e3 / 555e8cba7a55 | L1–2 555e8cba7a55 |
| [DBG](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h) · mykernel/include/linux/compiler/myos_debug_option.h | a039d9803ade | 359/18/0/12 | bae21b81b371 / e2ec4a998830 | L6–16 517fd4c67f91 |
| [FLAGS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) · mykernel/scripts/options_flags.cmake | a039d9803ade | 2658/84/0/87 | 6019436417ad / 67d64e8ae02f | L39–42 9649524c7a3f，L58–62 58dd16def78f |
| [PANIC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) · mykernel/debug/panic.c | a039d9803ade | 6472/213/0/210 | 2e9d5b195559 / 08104a5fa836 | L79 fbc05cdd7f27 |

W L76–80 是池锁前提；题设由调用方保证同一池在三个查询内稳定、活跃对象有效，工作表和空闲表各有与 count 相符的链。W L10–31 声明，L57 为定义门，WC L1–2 提供 WORKQUEUE_DEFINATION。L L105–106、138 与 LC L1–2 是链表头的对应路由。DBG、FLAGS 只界定源码可见候选。以源模型处理 DEBUG 定义/未定义及宏数值的确切门，二进制实际选体另待证。在同一固定 mykernel 树按整词复查 too_many_workers，只在 W L31 的声明、L123 的定义和 L219 的注释中命中。空闲时登记定时器的 L219–220 保持注释状态，阈值返回值可作静态核对，实际回收线程需另有证据。WC L383–392 的管理位设置/清除、L338/343/354 的创建谓词与 L603–610、627–634 的活动调用是上下文，例题只求所列三个纯查询。


## 同一线程池的九个快照

谈及“空闲”时分别记 J=idle_list.count 和 I=含管理者的策略人数，T=nr_workers、R=nr_running、Q=worklist.count、F=flags。每案给定一个独立完整 worker_pool_s。稳定无并发修改、无其他标志且 F 只取表列数。数据满足 J+管理位≤T、R≤T−I，各中间量与乘积均可用 32 位 int 表示。目标 x86_64 LP64，8 位字节、ulong 为 64 位，int 和 uint 为 32 位，bool 为 _Bool。每案按太多、需创建、可继续的顺序分别书面求 too_many_workers(P)、need_to_create_worker(P)、keep_working(P)。这是合同指定的三次读取，源码并无这三个函数顺序直连的调用。

| 例 | Q | R | J | T | F | 覆盖的边界 |
| --- | --- | --- | --- | --- | --- | --- |
| P01 | 0 | 0 | 0 | 1 | 0 | 空工作表，要求显示两次短路 |
| P02 | 2 | 0 | 0 | 3 | 0 | 有工作且空闲表为空 |
| P03 | 2 | 0 | 2 | 7 | 0 | 正好两名列入空闲表 |
| P04 | 2 | 0 | 2 | 7 | 2 | 仅改变 P03 的管理位 |
| P05 | 2 | 1 | 3 | 8 | 0 | 比例门右侧相差一名，运行数为一 |
| P06 | 2 | 1 | 3 | 7 | 0 | P05 仅少一名总线程，落在比例等号 |
| P07 | 2 | 2 | 3 | 6 | 0 | 越过比例等号，运行数为二 |
| P08 | 2 | 0 | 0 | 3 | 2 | P02 仅改变管理位，空闲链表仍为空 |
| P09 | 0 | 0 | 4 | 12 | 0 | 空工作表与四名空闲线程，覆盖另一比例等号 |

从 W、C、PT、LT、TY、L、RW 复开原字段类型、枚举值、布尔归一、加法通常算术转换与回存 int。A 按 C 源求 managing、I、B=T−I、阈值守卫、实际求值的乘积与比较、三个返回布尔值。列出每个顶层调用自己的字段读取，分别指出列表计数的 READ_ONCE 和普通读。同一案的 R 可在两次独立调用各读一次。I≤2 时右操作数是未求值，数学旁证另列。每案对输入的语义写入为零。请勿把局部量赋值、表达式求值、指令与字段改写混计。

B 从独立的人员计数推导。将 T 人分为 J 名在空闲表、管理者 0/1 名、其余 T−I 名；扣除保留的两名后，把额外空闲数与四人组比较。自行推导 I>2 且 5I≥T+8 的等价式或相同的整数门槛，证明等号所取侧。另从工作表是否空、实际 R 为 0/1/至少 2 以及 J 是否为零推出其余两位。核 P03/P04、P02/P08 两对独立差分，P05–P07 的两侧及等号和 P09 的第二个等号。给出在有效域内“空闲过多”与“需创建”能否同时成立的证明。表内从数学模型反推的量与 C 短路后实际读取的字段分别标注。

两路分别从固定窗和夹具产生。A 取源码条件、C 访问和局部量。B 先按人数划分和区间独立得到结论，再从真实 DOT 属性与箭头复开对应条件。按字段还原各案的三位返回、布尔之前的掩码值、可见状态和字段读数，不依赖两个最终表的互相复制，也不将某个返回值推成实际建线程、定时器或调度动作。


## 两图、取次和冻结样本

A 为可解析 YAML，B 为可解析的非 strict digraph。每图十条有向候选边、每边九个案例属性，候选总数 90。E4 与 E5 端点相同、条件相反，各保留自己的稳定边 ID 与真实箭头。源码缩名 W 指工作队列头，L 指链表头。编号 Lnn 指实物行。

| 边 | 尾 → 首 | 条件、来源与消费 |
| --- | --- | --- |
| E1 | snapshot → idle | 全部，W L124–127 依次取 flags、idle_list.count、nr_workers，求 managing、I、B。 |
| E2 | idle → surplus_done | I≤2，W L129 的 && 短路，返回 false。右侧算术实际值留空。 |
| E3 | idle → ratio | I>2，W L129–130 求 4×(I−2)，比较 B。 |
| E4 | ratio → surplus_done | W L129–130 比较为真，含等号。 |
| E5 | ratio → surplus_done | W L129–130 比较为假。 |
| E6 | surplus_done → demand | 第二次顶层调用由本合同约定，W L115–116 调用 need_more_worker。W L93–94 先查非空，再条件读取 R。 |
| E7 | demand → create_done | need_more_worker 为假，W L116–117 短路，返回 false。不读本次 may_start_working 的 idle_list.count。 |
| E8 | demand → availability | need_more_worker 为真，W L116–117 才调用 may_start_working，W L100–101 读原空闲表计数 J。 |
| E9 | availability → create_done | W L116–117 取 !may_start_working 返回。把 J=0 与 J>0 的布尔结果各自登记。 |
| E10 | create_done → observed | 第三次顶层调用由题设约定，W L108–109 / L L630–631 检查工作表并按短路读取 R，返回继续工作位。 |

候选/实取格/零取格/取次独立分图汇总。每格在本设计最多取一次。取 1 的格给实际执行的源行、C 读取的确切字段、实值、输入与输出，E6、E10 把合同顺序单列。未取格保留候选出处、条件和未取原因，实际源、实际值为空，实际访问为空。E3/E4/E5 对同一次比例比较分别登记求值及选择，两条后继边消费同一个比较结果，字段读取和算术只在发生处计一次。E6 与 E8 同理。记录 I≤2 的算术短路、Q=0 的 R 短路及创建路径不读 J 的情况。

逐例与逐边各自加总后核同，两图各应有 90/54/36/54。固定复核 P02/P04/P05 三案每图 30/19/11/19。A、B 各自冻结并回读后，D 和 E 都先从真实图取六个样本，每份有夹具、全部十格、尾首、输入、实值、取次、原字段键、实际物理行及含尾摘要。B 各格同时指向本图真实箭头与独立案例属性。每图三案覆盖十种边的至少一次实取。给出按例、按边和三案对照的独立核算。统计数是合同的验收条件，作者和独审都从各自冻结的实际图重算。


## R225-01 的逐消费件补正与签闭

I225 L243–269、574、679 记录退回和签署。M225 的冻结账与首登、T225 的指定构建范围均可在旧 D225 及 FIRST225 查实。旧消费件的版本表中列有 D225，但各自的 D 窗只有文件末签 L377。M225 L28 的 new_technical_delta 转到 C295 L496 的条件分支。下表把旧消费原行、后继应在本件补正的位置与实有字段分别列出。226 在新增 M、T 各补本件，D 只登记待独审。E 可核回证据。M、T 各自都须能够只从本件的头部和正文入口直接查到旧原件。

| 225 实发件（固定 exec edd14796a535） | B/LF/CR/TAB | Blob / 文件短 SHA | 作者实际签名窗 / 行摘要 | 上海签时 |
| --- | --- | --- | --- | --- |
| [M225](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md) · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md | 81661/167/0/0 | 1ad15fa59867 / aea8b8d408e1 | [M225 L48](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L48) / e9b12185bd70 | 2026-12-20T22:27:43.824+08:00 |
| [T225](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md) · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md | 81209/191/0/0 | aca20d625142 / 50e4bbf47608 | [T225 L36](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L36) / 462bf7354aa3 | 2026-12-20T22:27:30.115+08:00 |
| [A225](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml) · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml | 134553/125/0/0 | ac3ced3f9b49 / 471b56f40846 | [A225 L33](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml#L33) / 77087f0a8b6a | 2026-12-20T22:19:21.323+08:00 |
| [B225](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot) · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot | 150560/136/0/0 | 79116dac9f26 / 9fbe032af91e | [B225 L33](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot#L33) / ccced1e70255 | 2026-12-20T22:19:21.398+08:00 |
| [D225](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml) · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml | 1186135/377/0/0 | 44f958b07364 / b84050d1fb73 | [D225 L377](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L377) / 9a4967f10fda | 2026-12-20T22:27:19.401+08:00 |
| [E225](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md) · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md | 145287/316/0/28 | 482b5662f2eb / 4f1f4067d019 | [E225 L38](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L38) / 6b224a315dd9 | 2026-12-20T22:27:40.072+08:00 |

| 新增消费件 | 旧消费原行 / 字段 | 消费行 B/LF/CR/TAB / SHA | D225 实据原行 / 键 | 原行 B/LF/CR/TAB / SHA | 核回目标 |
| --- | --- | --- | --- | --- | --- |
| M226 | [M225 L43](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L43) /ledger_counts/frozen_by_author_225 | 83/1/0/0 / d2dd3c45ee39 | [D225 L32](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L32) /author_frozen_count | 36/1/0/0 / 656724f3dfcd | 作者实冻 113/1/75/189 |
| M226 | [M225 L43](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L43) /ledger_counts/frozen_by_author_225 | 83/1/0/0 / d2dd3c45ee39 | [D225 L376](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L376) /final_ledger_counts | 36/1/0/0 / 3ea92423856f | D 尾账再核同一四数 |
| M226 | [M225 L119](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L119) 正文继承账 | 273/1/0/0 / ab5cf0d5be43 | [D225 L31](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L31) /inherited_review_counts | 40/1/0/0 / 939f457489a6 | 前一独审后 113/1/74/188 |
| M226 | [M225 L119](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L119) 正文作者签闭数 | 273/1/0/0 / ab5cf0d5be43 | [D225 L33](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L33) /author_closed | 18/1/0/0 / e91b6c60961e | 实有空列表，作者签闭 0 |
| M226 | [M225 L119](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L119) 正文作者增量 | 273/1/0/0 / ab5cf0d5be43 | [D225 L34](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L34) /author_delta | 91/1/0/0 / e0cdf44caa1d | documentation_closed=0，documentation_opened=0，technical_registered=1 |
| M226 | [M225 L119](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L119) 正文首登与技术原门 | 273/1/0/0 / ab5cf0d5be43 | [D225 L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) /new_technical_gap | 23533/1/0/0 / f7ae2f8afa7d | 核 qualified_id、status、first_recorded_*、author_closed，并核 scope、authorization_needed、evidence_needed 和 reopen_when |
| T226 | [T225 L47](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L47) 正文实际选体所属已登记范围 | 1149/1/0/0 / ce9d78b7adbb | [D225 L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) /new_technical_gap/scope | 23533/1/0/0 / f7ae2f8afa7d | 八案有界及指定实际构建、同一对象实际证据的待取范围 |
| T226 | [T225 L47](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L47) 正文实际选体所需原证 | 1149/1/0/0 / ce9d78b7adbb | [D225 L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) /new_technical_gap/evidence_needed | 23533/1/0/0 / f7ae2f8afa7d | 指定构建的宏/字宽/选体，同一对象及两个独立哨兵、每次实参、前后值、操作先后及查询 int |
| T226 | [T225 L47](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L47) 正文止证及责任 | 1149/1/0/0 / ce9d78b7adbb | [D225 L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) /new_technical_gap/authorization_needed、/new_technical_gap/reopen_when | 23533/1/0/0 / f7ae2f8afa7d | Owner 另授后，证据齐备由另一具名实例复核 |

M226 在旧 L119 的增减追踪中再把冻结四数与 D225 L32、376 对齐。上述三个旧消费原行各保持自己的精确用途、固定版本、路径、Blob、文件 SHA、键、含尾行摘要和字段值。T226 的配置源码、旧合同的预测分支、D225 文件签名和实际技术登记各标自己的用途。保留旧 M/T 的当时引证缺口，包括旧 E 对 FIRST225 的就地登记。

| 复开依据 | 用途 | B/LF/CR/TAB | 含尾短 SHA |
| --- | --- | --- | --- |
| [M225 L25–28](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L25-L28) | 旧 M 的 inputs_read、版本、原窗和消费索引 | 59466/4/0/0 | 6e822ecd857f |
| [T225 L25–28](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L25-L28) | 旧 T 的同四种索引 | 47612/4/0/0 | 2659d07c89c3 |
| [C295 L496](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md#L496) | 合同条件给出两种可能账数 | 912/1/0/0 | 13df7a347da1 |
| [C295 L500](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md#L500) | 逐件确切取数键与原窗 | 630/1/0/0 | 99f79d44a040 |
| [D225 L31–34](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L31-L34) | 作者继承、实冻、关闭与增量 | 185/4/0/0 | 0a4893f42f71 |
| [D225 L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) | 首登原门全 22 字段 | 23533/1/0/0 | f7ae2f8afa7d |
| [D225 L370–375](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L370-L375) | 实际两图六份见证 | 20184/6/0/0 | 33d1645acade |
| [D225 L376](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L376) | 作者尾账 | 36/1/0/0 | 3ea92423856f |
| [D225 L377](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L377) | /author_signature/signed_at，登记文件签署 | 290/1/0/0 | 9a4967f10fda |

FIRST225 为 MYOS2-LEAD-002-CODEX-EXEC-85 本人原笔。其双摘要为 Blob dfee116c2d02 / SHA 845eebd1928f，45343/1768/0/0 B/LF/CR/TAB，上海首登 2026-12-20T22:19:23.910+08:00。两图先签，接着 FIRST225，再到 D225、T225、E225、M225。逐个比较 FIRST225 的 22 个根字段与 D225 L40，再比较 frozen_sample_origins 和 D225 L370–375。首次登记与随后 D 的文件签署各用自己的时标。复开时用此公开逻辑标识及字节指纹定位，原笔的本机存放位置仅见本人私有回单。

| FIRST225 精确字段 | 原行 | B/LF/CR/TAB | 含尾短 SHA |
| --- | --- | --- | --- |
| /qualified_id、/category、/status | L2–4 | 110/3/0/0 | 17152be80f7f |
| /first_recorded_by、/first_recorded_task_id、/first_recorded_at、/first_recorded_client、/first_recorded_effort、/first_recorded_backend | L5–10 | 297/6/0/0 | 6d3d8bc40edd |
| /author_closed、/blocks_bounded_source_model、/blocks_real_execution_inference | L12–14 | 109/3/0/0 | e7dcb38f0cc6 |
| /scope | L15 | 126/1/0/0 | 945558a44621 |
| /authorization_needed | L16 | 96/1/0/0 | 58cac218d5b4 |
| /evidence_needed | L17–21 | 506/5/0/0 | e8730c6b96b3 |
| /reopen_when | L22 | 129/1/0/0 | ac640d4eaec9 |
| /static_witness_key、/sample_count | L117–118 | 71/2/0/0 | 1a9bbc46f56d |
| /frozen_sample_origins（含数组闭行） | L119–1767 | 41102/1649/0/0 | 54a75aa08864 |

作者在两个新增消费件就地登记“已补正，待独审”，保持 R225-01 / D00-225 开放。另一具名独审逐一从新增 M 的两处原消费链、T 的范围链出发，复开原 M、T、D、FIRST225、两个图和其余实发件，核身份、时间次序、实际字段值、冻结与增量一致，精确键和含行尾摘要可回到实物，并分清实际登记与条件、签时与出处。全数成立才可签闭 R225-01 和 D00-225。缺一条保持 OPEN 并指明缺项。U225-01 继续按其原门待证。

以下直接从 D225 六份原见证重开两张冻结图。夹具和属性均附含尾摘要。各属性按 E1–E9 排列，B 的真箭头逐项另列。E225 的六个独立重开窗口为 L117–131、133–147、149–163、165–179、181–195、197–211。

| 图 / 案 | D225 见证 | 夹具行和摘要 | 属性行和摘要 | B 箭头行和摘要 | 四数 |
| --- | --- | --- | --- | --- | --- |
| A225 S02 | [D225 L370](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L370) | 36 478a736c9316 | 55 3af674ed4348，56 50091dc44754，57 4e31c7391cc6，58 3bd9c21ea769，59 1aa5e3a61727，60 a02cbb0c7640，61 f917bce40a38，62 2059bbc250ea，63 2a80ec0db5d3 | 端点在各属性内 | [9,4,5,4] |
| A225 S05 | [D225 L371](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L371) | 39 f25d20286012 | 85 af3bfb9ad8af，86 760561dd3dfd，87 9bb8c14058ab，88 ee0cea825637，89 ebad13b19868，90 a38f6d7d13e5，91 fb8638031a88，92 9e9b457e9cf8，93 928b2d2834f0 | 端点在各属性内 | [9,4,5,4] |
| A225 S08 | [D225 L372](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L372) | 42 4a951a63e218 | 115 0e780a94da7a，116 ad5b8251b9ff，117 183cd06ebbbc，118 9a2edbc99236，119 b998799aa122，120 089cd62a5732，121 4a840e9a1afd，122 0cffec4a70ca，123 94025608a955 | 端点在各属性内 | [9,3,6,3] |
| B225 S02 | [D225 L373](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L373) | 37 e80a5c5a638b | 46 4a9eafae6c40，56 d0a96e78b8f5，66 e7baad5bdc2e，76 c8ca040336ca，86 bf4968dee57c，96 c7be29ed6db7，106 52b63a39c077，116 0d8422abbebc，126 c3984e6e9b11 | 44 061b68ecf867，54 705ee61bb56c，64 cd8411c11083，74 8b5c04b6439d，84 0e224259edc8，94 97f7a2988096，104 628a229539f4，114 1ad3963627d1，124 e6c31b5c292c | [9,4,5,4] |
| B225 S05 | [D225 L374](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L374) | 40 6f78129413d8 | 49 0e263bd41d54，59 daddd3c28393，69 454490104df5，79 bf5051893b11，89 b7c08c0f8003，99 9fa53e867cf6，109 b763db3c7976，119 2679f9ae1b01，129 c3d8d66e6dc8 | 44 061b68ecf867，54 705ee61bb56c，64 cd8411c11083，74 8b5c04b6439d，84 0e224259edc8，94 97f7a2988096，104 628a229539f4，114 1ad3963627d1，124 e6c31b5c292c | [9,4,5,4] |
| B225 S08 | [D225 L375](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L375) | 43 d4f8b3073a54 | 52 d35d3bb84149，62 e2a1e458b640，72 d3c146b79f36，82 edae836b45d8，92 f1bc16864f65，102 96961c7cdbcf，112 65b99e82e230，122 1ee779cf90aa，132 86bd105cf905 | 44 061b68ecf867，54 705ee61bb56c，64 cd8411c11083，74 8b5c04b6439d，84 0e224259edc8，94 97f7a2988096，104 628a229539f4，114 1ad3963627d1，124 e6c31b5c292c | [9,3,6,3] |


## 190 条原签的逐项复开索引

以下 190 项按 I225 原顺序。原表头 L383–384（147/2/0/0，bea2d9a33e0a），六列表 L385–574（27923/190/0/0，82f9a78920e1），末签 L679（168/1/0/0，11fb54909172）。列出每项实际限定 ID、独审原词、原行和含尾摘要。源指向同轮裁定 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md 的逐字内件 I225。226 各席在实际发表后实测内外行换算，在 D226 逐行登记六列原义、归属、签词、处置和真实增量，核外层具名签。113 项维持已闭、1 项本次签闭、74 项维持技术待证、1 项新增技术待证、1 项新开文档。

| I225 内行 | 限定 ID | 独审签词 | 六列原行含尾 SHA |
| --- | --- | --- | --- |
| 385 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 64d68c7e4696 |
| 386 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 24f001123e0d |
| 387 | CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 0164a26ba774 |
| 388 | CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 130d197d9a47 |
| 389 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 06a2c047baaf |
| 390 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | e9b1c7dd39d2 |
| 391 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 60247e80e6c9 |
| 392 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 34119b9a19b6 |
| 393 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 66bc1f6cd43e |
| 394 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | febbd34f9067 |
| 395 | CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 80208a7a40c3 |
| 396 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | b8c904e0a7aa |
| 397 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 5d804b11ff67 |
| 398 | CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 1d6aac03fe12 |
| 399 | CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 939d4929567c |
| 400 | CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | aed9b839bd18 |
| 401 | CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 43a8e1d73441 |
| 402 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 938f139707df |
| 403 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 0df987e3a7a8 |
| 404 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | fd16191962b2 |
| 405 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 46c847f73580 |
| 406 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 30ccc6c853f0 |
| 407 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 142f23f18156 |
| 408 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | e788e02fc33e |
| 409 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | caaf4c723f00 |
| 410 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 7830480d66ba |
| 411 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 24a6c0c2b66a |
| 412 | CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 212cd2fcc5cb |
| 413 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | f7af4cc02336 |
| 414 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | a76b16c1b781 |
| 415 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 1345b8d7c75e |
| 416 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 4cabfde75ef3 |
| 417 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | a1d0e9c7d494 |
| 418 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | a5967cc07ec2 |
| 419 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 720e0636dbaf |
| 420 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 4c04f1f39806 |
| 421 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 9cc30e3e8a51 |
| 422 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 9abae9e3b089 |
| 423 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | d1218c3e3bad |
| 424 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | c8ed58844295 |
| 425 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 050d9831120c |
| 426 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | c3c53b88fece |
| 427 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 5e7d96e15964 |
| 428 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | b6b88d49e3a7 |
| 429 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | d3027ccc7950 |
| 430 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | f2a27218980e |
| 431 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 3fbe01e8eed1 |
| 432 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 7f5f98592c78 |
| 433 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 0df75475c53e |
| 434 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 6abd6f1e527c |
| 435 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 72a001dfcc9c |
| 436 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | fd893f8dd972 |
| 437 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 4171aec7d53e |
| 438 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 1db873e0c27c |
| 439 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 753a53fa323b |
| 440 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 33eeb7373811 |
| 441 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | f0ad880ec889 |
| 442 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 652852d97936 |
| 443 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 2a8db08d48ab |
| 444 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | b84f5724d12d |
| 445 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | e4f9e2af6131 |
| 446 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 3fab9879ef02 |
| 447 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 4b26223dd1a8 |
| 448 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 24393badf985 |
| 449 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | e0f84111a6eb |
| 450 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | fbd070167124 |
| 451 | CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | a3a755a76365 |
| 452 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 915483ba4fff |
| 453 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | b71748e6bb2b |
| 454 | CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 3874c298e5b4 |
| 455 | CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 781d2e420ef3 |
| 456 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 99a6846a9e60 |
| 457 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | a0084e0c8e68 |
| 458 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | df7ff8b026b4 |
| 459 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | f415453db8e1 |
| 460 | CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 821e3aaa9109 |
| 461 | CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 524e6c05f188 |
| 462 | MyOS2:178:U178-01 | 维持技术待证 | 2c868c8e4337 |
| 463 | MyOS2:178:U178-02 | 维持技术待证 | 2e4b38a51915 |
| 464 | MyOS2:178:U178-03 | 维持技术待证 | 2844934c8dab |
| 465 | MyOS2:178:U178-04 | 维持技术待证 | e2d413c33aae |
| 466 | MyOS2:179:U179-01 | 维持技术待证 | e155dfd150e6 |
| 467 | MyOS2:179:U179-02 | 维持技术待证 | 1e88a96a300c |
| 468 | MyOS2:180:U180-01 | 维持技术待证 | 0669d8452429 |
| 469 | MyOS2:180:U180-02 | 维持技术待证 | f9db88ae7f63 |
| 470 | MyOS2:181:U181-01 | 维持技术待证 | 4bf08d0b86c7 |
| 471 | MyOS2:181:U181-02 | 维持技术待证 | 52dde52563b3 |
| 472 | MyOS2:182:U182-01 | 维持技术待证 | f229706dbcd4 |
| 473 | MyOS2:182:U182-02 | 维持技术待证 | b32f394a9ea6 |
| 474 | MyOS2:183:U183-01 | 维持技术待证 | d986a4eddca9 |
| 475 | MyOS2:183:U183-02 | 维持技术待证 | 8c5063169902 |
| 476 | MyOS2:184:U184-01 | 维持技术待证 | 99c704f9b6dc |
| 477 | MyOS2:184:U184-02 | 维持技术待证 | 55c3195f0613 |
| 478 | MyOS2:184:U184-03 | 维持技术待证 | df9522c8bdf9 |
| 479 | MyOS2:185:U185-01 | 维持技术待证 | 7606bce02c1a |
| 480 | MyOS2:185:U185-02 | 维持技术待证 | dcf94858bede |
| 481 | MyOS2:186:U186-01 | 维持技术待证 | 9eed4775b7ec |
| 482 | MyOS2:186:U186-02 | 维持技术待证 | d9bc635518cf |
| 483 | MyOS2:186:U186-03 | 维持技术待证 | 19f5214fd695 |
| 484 | MyOS2:187:U187-01 | 维持技术待证 | f68f959bee2f |
| 485 | MyOS2:187:U187-02 | 维持技术待证 | a994f1013c8f |
| 486 | MyOS2:188:U188-01 | 维持技术待证 | b3be738fa5a3 |
| 487 | MyOS2:188:U188-02 | 维持技术待证 | bb603b7bbccc |
| 488 | MyOS2:189:U189-01 | 维持技术待证 | 380a823c291e |
| 489 | MyOS2:189:U189-02 | 维持技术待证 | 77f74c9220b0 |
| 490 | MyOS2:190:U190-01 | 维持技术待证 | d79a285cd130 |
| 491 | MyOS2:190:U190-02 | 维持技术待证 | 7825f20fd2f8 |
| 492 | MyOS2:191:U191-01 | 维持技术待证 | 4ab723123f0a |
| 493 | MyOS2:191:U191-02 | 维持技术待证 | a635c74b4619 |
| 494 | MyOS2:192:U192-01 | 维持技术待证 | 8eb6b2b8312f |
| 495 | MyOS2:192:U192-02 | 维持技术待证 | 079e101757d4 |
| 496 | MyOS2:193:U193-01 | 维持技术待证 | 6bb4fc06bf6e |
| 497 | MyOS2:194:U194-01 | 维持技术待证 | 67e0a76191fe |
| 498 | MyOS2:195:U195-01 | 维持技术待证 | 4dfb052180ac |
| 499 | MyOS2:196:U196-01 | 维持技术待证 | d2277c218240 |
| 500 | MyOS2:197:U197-01 | 维持技术待证 | 464ed3c97862 |
| 501 | MyOS2:198:U198-01 | 维持技术待证 | 62a43b77d20d |
| 502 | MyOS2:199:U199-01 | 维持技术待证 | 64c9187cddd5 |
| 503 | MyOS2:200:U200-01 | 维持技术待证 | 01f847cf5814 |
| 504 | MyOS2:201:U201-01 | 维持技术待证 | 68cf45e51ad2 |
| 505 | MyOS2:202:U202-01 | 维持技术待证 | b6d553cb34af |
| 506 | MyOS2:203:U203-01 | 维持技术待证 | 7651957c2348 |
| 507 | MyOS2:204:U204-01 | 维持技术待证 | a2b5b5ae0b2a |
| 508 | MyOS2:205:U205-01 | 维持技术待证 | 8a19c11efa68 |
| 509 | MyOS2:206:U206-01 | 维持技术待证 | 75f304ce4547 |
| 510 | MyOS2:207:U207-01 | 维持技术待证 | 58a37ffbe5a7 |
| 511 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 5ca0c3cc1d83 |
| 512 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | a7e183c5e0af |
| 513 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 32f044b21eec |
| 514 | MyOS2:208:U208-01 | 维持技术待证 | 20bbb77dcf0c |
| 515 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 04a4da669cc1 |
| 516 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 9239cc8fe76b |
| 517 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | fd2ac0bd30e2 |
| 518 | MyOS2:209:U209-01 | 维持技术待证 | b22fe3638dd0 |
| 519 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | c16aedfb44bb |
| 520 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | c811a85b1df0 |
| 521 | MyOS2:210:U210-01 | 维持技术待证 | e6389f4b1488 |
| 522 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 280bc3bc4e66 |
| 523 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 2235555754d0 |
| 524 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 0643ccd35e77 |
| 525 | MyOS2:211:U211-01 | 维持技术待证 | 7820617ebd5b |
| 526 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 6b70830728ca |
| 527 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 37ca3df24906 |
| 528 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 6edf545b6575 |
| 529 | MyOS2:212:U212-01 | 维持技术待证 | c4164d3234d2 |
| 530 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | c8e7fff622db |
| 531 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 20840c5520b2 |
| 532 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 57df9a17e575 |
| 533 | MyOS2:213:U213-01 | 维持技术待证 | 218f24ef1648 |
| 534 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | da2313656fd1 |
| 535 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | d948bf3e9ca7 |
| 536 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | c7c4911dec78 |
| 537 | MyOS2:214:U214-01 | 维持技术待证 | 5a5dd7bcc2c4 |
| 538 | CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 7c32fcc0bc11 |
| 539 | CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | fe0ca8dfc8da |
| 540 | MyOS2:215:U215-01 | 维持技术待证 | 201febda6fc5 |
| 541 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | ebc56deb54dc |
| 542 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | b945e2e86c0b |
| 543 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 5959ecab59a6 |
| 544 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | aa4421c270b5 |
| 545 | MyOS2:216:U216-01 | 维持技术待证 | 6245894bcbab |
| 546 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 2b17d1150eb2 |
| 547 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 0b080dbc05ca |
| 548 | MyOS2:217:U217-01 | 维持技术待证 | e2d7a9f90d43 |
| 549 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 47a4caf71298 |
| 550 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | d8e026325b18 |
| 551 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 7272587c4060 |
| 552 | MyOS2:218:U218-01 | 维持技术待证 | b5826f4ac1c3 |
| 553 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | e390315f4710 |
| 554 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 45dc239966e7 |
| 555 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 5f9519b16861 |
| 556 | MyOS2:219:U219-01 | 维持技术待证 | 8a9d1e11d1a9 |
| 557 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 13cb3643043c |
| 558 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | d2106e5acdf2 |
| 559 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 09e9abde1759 |
| 560 | MyOS2:220:U220-01 | 维持技术待证 | 2472e425b7db |
| 561 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 4e9c8bf3b005 |
| 562 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | f201017191be |
| 563 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | cf5f583b2c0b |
| 564 | MyOS2:221:U221-01 | 维持技术待证 | 3f1b6ac3be57 |
| 565 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 43b5114dddb3 |
| 566 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | a17deaa5d314 |
| 567 | MyOS2:222:U222-01 | 维持技术待证 | 33ee07b188c1 |
| 568 | CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 2633da2f987a |
| 569 | MyOS2:223:U223-01 | 维持技术待证 | e784e9c7964b |
| 570 | CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | d49d1fdd7eed |
| 571 | MyOS2:224:U224-01 | 维持技术待证 | 0dd86952f6fc |
| 572 | CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 本次签闭 | a9e357aad04a |
| 573 | MyOS2:225:U225-01 | 本批新增技术待证 | d889b10bc4a8 |
| 574 | CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 本批新增开放文档 | bff80e67227d |


## 75 个技术待证的首次原门

首登文件表与原门表配合使用。每个文件按原提交、仓库相对路径和双摘要重开。每个原门按确切键、物理窗、含尾摘要和该文件的实有签署字段复开。下列 52 件首登物与 75 个根已逐一回到固定 exec 原字节。原值包括所有布尔、零、空值、列表、映射和同级见证。D225 L243–316 给前 74 个根的逐字段原索引，L318–368 给前 51 件的原签字段。最新一项由 D225 L40、370–377 及 FIRST225 交叉复开。

| 件 | 原提交 | 相对路径（共同前缀 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/） | Blob / 文件短 SHA | 实有签字段物理行 |
| --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | [kernel-packed-bcd-174/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml) | c81b9a45724b / 398b6196d06c | 4、5、6、7、13 |
| OD175 | 3221fd6694e9 | [kernel-rtc-calendar-fields-175/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml) | a66a6c581707 / 5ecce74e398f | 6、7、8、9、16、23 |
| OD176 | bebc77514916 | [kernel-wide-product-scaling-176/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml) | 77c1375c5c4a / 28dcd06f772c | 6、7、8、9、16、23 |
| OD177 | b96fa017a84c | [kernel-integer-rounding-177/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b96fa017a84c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml) | 49c4f06742a6 / f79eb0bea32a | 6、7、8、9、16、23 |
| OD178 | 44222d7c168a | [kernel-bit-rotation-sign-extension-178/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml) | c55110b0bba0 / e3422e41eb11 | 6、7、8、9、16、23 |
| OD179 | 6ffe327fdab7 | [kernel-uuid-guid-field-layout-179/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml) | 0366cee79d7c / 1aa7483a310e | 5、6、7、8、42、43、44、45、48 |
| OD180 | 341c0ed276d6 | [kernel-elf-info-fields-180/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml) | 441fb44a45b7 / f493b3e6e9e5 | 6、7、8、9、10、11、12、16、17 |
| OD181 | f604678d9ef1 | [kernel-device-number-fields-181/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml) | 3dc3a8a1770b / aa103613d1de | 6、7、8、9、10、11、12、16、17 |
| OD182 | 792c5000c8c5 | [kernel-pci-class-dispatch-182/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml) | e4507e5d6c53 / cc9d65f15dd7 | 6、7、8、9、10、11、12、16、17 |
| OD183 | e6afac9fce0a | [kernel-keyboard-scancode-consumption-183/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml) | e9a32ec83af6 / f90cf6343285 | 6、7、8、9、10、11、12、16、17 |
| OD184 | 2c5f2b3a0c4c | [kernel-tty-positioned-output-184/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml) | 54639bb4ce70 / ecb6348da76a | 6、7、8、9、10、11、12、16、17 |
| OD185 | 3e453ef865ee | [kernel-errno-name-lookup-185/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml) | b0868cf01fcd / ac18921c7d91 | 6、7、8、9、10、11、12、16、17 |
| OD186 | a920ec4d1014 | [kernel-bitmap-complement-186/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml) | 56094b21993c / f10fc78cfaee | 6、7、8、9、10、11、12、17、18 |
| OD187 | c7ec472fb901 | [kernel-fat-alias-checksum-187/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml) | 9e1ff679245e / ccc0bdf06a36 | 6、7、8、9、10、11、12、18、19 |
| OD188 | 40460128d004 | [kernel-ata-identify-capacity-188/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml) | a7234c53395b / 40c213b784e2 | 6、7、8、9、10、11、12、18、19 |
| OD189 | e8a607809191 | [kernel-ata-disk-naming-189/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml) | cbf9e9cb4833 / 9a332a0f31e3 | 6、7、8、9、10、11、12、14、15 |
| OD190 | 06c13a4e7176 | [kernel-ata-sector-geometry-190/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml) | d96df92b3c61 / 4c0e6b702b99 | 7、8、9、10、11、12、13、15、16 |
| OD191 | bca848e9ff22 | [kernel-ata-multiple-count-191/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml) | d4d815625f1d / e15fc8599a69 | 7、8、9、10、11、12、13、14、15 |
| OD192 | 5d728b2a17cd | [kernel-ata-taskfile-address-192/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml) | 58841c9fb573 / b01ced01cebc | 7、8、9、10、11、12、13、16、17 |
| OD193 | 6d5a42f56122 | [kernel-ata-flush-capability-193/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml) | f88a0a4333ba / 63c4238d7a8d | 8、9、10、11、12、13、14、17、18 |
| OD194 | 1c334a46913b | [kernel-ata-protocol-classification-194/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml) | f7244bcd63b3 / e1bf4828b866 | 8、9、10、11、12、13、14、18、19 |
| OD195 | 5609a30d6b6b | [kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml) | cf9118a9a75f / 920039973601 | 6、7、8、9、10、11、12、14、15 |
| OD196 | c1f4a50dcee0 | [kernel-ata-sata-feature-validity-196/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml) | 6a73a3eb70f8 / b2bebf2b1a83 | 7、8、9、10、11、12、13、16、17 |
| OD197 | cc6afad68774 | [kernel-ata-sct-capabilities-197/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml) | 76c29ce79ada / 0a54c8e9ff91 | 7、8、9、10、11、12、13、15、16 |
| OD198 | b726e21576be | [kernel-ata-status-returns-198/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml) | 2e987252e037 / fea5f53d413e | 7、8、9、10、11、12、13、16、17 |
| OD199 | e0e958f2f59d | [kernel-ata-cache-settings-199/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml) | 7ec8b1f35322 / 638b82133d74 | 7、8、9、10、11、12、13、17、18 |
| OD200 | 1e3cea1b4afd | [kernel-byte-case-mapping-200/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml) | beebd5fe6c80 / 6668aecdfb02 | 8、9、10、11、12、13、14、18、19 |
| OD201 | 98129d5da5ed | [kernel-count-page-orders-201/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml) | 3275c3664b30 / 54578677248f | 7、8、9、10、11、12、13、18、19 |
| OD202 | 477102a8ac40 | [kernel-cpu-identity-fields-202/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml) | 92c677039d6b / 2c80d3477f0d | 7、8、9、10、11、12、13、18、19 |
| OD203 | a057d8d960e4 | [kernel-cpu-cache-geometry-203/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml) | c5be26050255 / 24636fd04f4a | 7、8、9、10、11、12、13、17、18 |
| OD204 | 37f4f7283f87 | [kernel-cpu-capability-words-204/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml) | 0c80e8b70623 / 0ac02c128bf1 | 7、8、9、10、11、12、13、17、18 |
| OD205 | 8a36a195b4bd | [kernel-dentry-type-state-205/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml) | 5c86e7df9055 / 617f39ab4f3c | 7、8、9、10、11、12、13、23、24 |
| OD206 | f0a53e9be8cc | [kernel-fs-type-registry-206/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml) | 82d096df3a93 / 18777c307309 | 7、8、9、10、11、12、13、24、25 |
| OD207 | b95a7b943914 | [kernel-superblock-statfs-207/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml) | 52d13a9cc2a1 / 1e38ed4e0226 | 7、8、9、10、11、12、13、15、16 |
| OD208 | 00c3e397cfe8 | [kernel-tmpfs-inode-creation-208/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml) | b57b7087955b / dda1739f0f24 | 7、8、9、10、11、12、13、15、16 |
| OD209 | c1aa06f3db5c | [kernel-dcache-directory-cursor-209/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml) | 688599f4a9fc / 8272de7c57d6 | 7、8、9、10、11、12、13、15、16 |
| OD210 | 70ec23a6e021 | [kernel-mount-tree-pathwalk-210/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml) | e92eca9bbbae / 88d0507a6ab3 | 7、8、9、10、11、12、13、15、16 |
| OD211 | 65bdd0f9361d | [kernel-devtmpfs-mount-context-211/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml) | d9c39d4bd39f / 7614e8786fd1 | 7、8、9、10、11、12、13、15、16 |
| OD212 | 3c125777367a | [kernel-block-device-inode-lookup-212/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml) | 929aa725b8da / 94b0e5417ead | 6、7、8、9、10、11、12、14、15 |
| OD213 | ec37b2660cd3 | [kernel-cdev-range-map-213/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml) | 9353dd80a875 / f3fd0791c6dc | 7、8、9、10、11、12、13、16、17 |
| OD214 | ab5082b86f47 | [kernel-hlist-membership-214/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml) | 44c196272970 / 11a17f1313d4 | 7、8、9、10、11、12、13、16、17 |
| D215 | db74f81d30f9 | [kernel-block-capacity-views-215/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml) | a7db623e07f0 / 57a495c5ff25 | 7、8、9、10、11、12、13、16、17 |
| D216 | d4b4805b5cd6 | [kernel-list-range-dequeue-216/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml) | cbb2c3667c7d / 72272935a77f | 7、8、9、10、11、12、13、16、17 |
| D217 | aac6ed240413 | [kernel-pci-header-fields-217/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml) | 522770f17858 / c3314f23ade2 | 7、8、9、10、11、12、13、16、17、127 |
| D218 | de0a3519c60a | [kernel-fat-mode-attrs-218/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml) | 34dcb3a025d1 / 97c844b52a87 | 7、8、9、10、11、12、13、16、17、462 |
| D219 | 10f03c00a907 | [kernel-uid-gid-projections-219/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml) | 299336a5d1dc / 5a34a8435425 | 7、8、9、10、11、12、13、16、17 |
| D220 | b66fb134d84a | [kernel-nice-priority-scales-220/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml) | 43586e51f037 / 94222f59b7f4 | 7、8、9、10、11、12、13、16、17 |
| D221 | 9810123f7254 | [kernel-folio-extent-geometry-221/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml) | 1e92fd7efea2 / d35909090da6 | 8、9、10、11、12、13、14、16、17、303 |
| D222 | bff88e261b48 | [kernel-pci-function-coordinates-222/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml) | 6162a2c185ce / 0bf61f3694bb | 8、9、10、11、12、13、14、16、17、368 |
| D223 | f87b6085b1a0 | [kernel-pending-signal-selection-223/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml) | 62bc7bbd29f8 / 2ccea048c790 | 8、9、10、11、12、13、14、16、17、396 |
| D224 | 1031eea0aeac | [kernel-fat-first-cluster-fields-224/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml) | 03eb91bfa6d5 / 1610699ef7b1 | 417 |
| D225 | edd14796a535 | [kernel-signal-mask-word-edits-225/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml) | 44f958b07364 / b84050d1fb73 | 377 |

| 限定 ID | 首登件、根键 | 物理行 | 原窗含尾 SHA | D225 行 | 根字段 / 同级见证 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 /evidence_boundaries/0 | 51–67 | 56456540ca82 | 243 | 10 / 0 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 /evidence_boundaries/1 | 68–82 | 4777fd42503f | 244 | 10 / 0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 /evidence_boundaries/0 | 527–546 | f9ae19f9c959 | 245 | 11 / 0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 /evidence_boundaries/1 | 547–562 | c29f337548a2 | 246 | 10 / 0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 /evidence_boundaries/0 | 474–493 | 81d43d608ab2 | 247 | 10 / 0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 /evidence_boundaries/1 | 494–508 | 3cbbccd83692 | 248 | 10 / 0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 /evidence_boundaries/0 | 841–875 | 1adf4dc58399 | 249 | 11 / 0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 /evidence_boundaries/1 | 876–898 | 9202cfcf5af9 | 250 | 11 / 0 |
| MyOS2:178:U178-01 | OD178 /evidence_boundaries/0 | 472–506 | 588cf47ee207 | 251 | 12 / 0 |
| MyOS2:178:U178-02 | OD178 /evidence_boundaries/1 | 507–540 | a8b895ad6c59 | 252 | 12 / 0 |
| MyOS2:178:U178-03 | OD178 /evidence_boundaries/2 | 541–569 | 8cabcfcb68b4 | 253 | 12 / 0 |
| MyOS2:178:U178-04 | OD178 /evidence_boundaries/3 | 570–602 | 8660d3953c3f | 254 | 12 / 0 |
| MyOS2:179:U179-01 | OD179 /current_evidence_boundaries/0 | 733–773 | b693c5f7f138 | 255 | 11 / 0 |
| MyOS2:179:U179-02 | OD179 /current_evidence_boundaries/1 | 774–814 | 731c3e534b2f | 256 | 11 / 0 |
| MyOS2:180:U180-01 | OD180 /new_technical_items/0 | 507–545 | 697552d90a76 | 257 | 11 / 0 |
| MyOS2:180:U180-02 | OD180 /new_technical_items/1 | 546–568 | 26e503ca2de4 | 258 | 11 / 0 |
| MyOS2:181:U181-01 | OD181 /new_technical_gaps/0 | 799–853 | 1ec50249dd4a | 259 | 12 / 0 |
| MyOS2:181:U181-02 | OD181 /new_technical_gaps/1 | 854–904 | 589d566503fe | 260 | 11 / 0 |
| MyOS2:182:U182-01 | OD182 /new_technical_gaps/0 | 777–793 | 2b2c5cde6d76 | 261 | 11 / 0 |
| MyOS2:182:U182-02 | OD182 /new_technical_gaps/1 | 794–809 | 111b38787c92 | 262 | 11 / 0 |
| MyOS2:183:U183-01 | OD183 /new_technical_gaps/0 | 736–754 | 416366a97e86 | 263 | 11 / 0 |
| MyOS2:183:U183-02 | OD183 /new_technical_gaps/1 | 755–770 | f4db8f7a5d4a | 264 | 11 / 0 |
| MyOS2:184:U184-01 | OD184 /new_technical_gaps/0 | 1088–1098 | f067e1e05d03 | 265 | 11 / 0 |
| MyOS2:184:U184-02 | OD184 /new_technical_gaps/1 | 1099–1109 | ecd7329838b4 | 266 | 11 / 0 |
| MyOS2:184:U184-03 | OD184 /new_technical_gaps/2 | 1110–1120 | 7955c3a7a7f2 | 267 | 11 / 0 |
| MyOS2:185:U185-01 | OD185 /new_technical_gaps/0 | 1869–1892 | bcd81c7cf655 | 268 | 11 / 0 |
| MyOS2:185:U185-02 | OD185 /new_technical_gaps/1 | 1893–1908 | 3e5c74b88cf8 | 269 | 11 / 0 |
| MyOS2:186:U186-01 | OD186 /new_technical_gaps/0 | 3733–3748 | 559cc037ee23 | 270 | 11 / 0 |
| MyOS2:186:U186-02 | OD186 /new_technical_gaps/1 | 3749–3764 | 742018361e7a | 271 | 11 / 0 |
| MyOS2:186:U186-03 | OD186 /new_technical_gaps/2 | 3765–3781 | deff99067b86 | 272 | 11 / 0 |
| MyOS2:187:U187-01 | OD187 /new_technical_gaps/0 | 908–923 | 171c4102cb71 | 273 | 11 / 0 |
| MyOS2:187:U187-02 | OD187 /new_technical_gaps/1 | 924–939 | 7017848c1caf | 274 | 11 / 0 |
| MyOS2:188:U188-01 | OD188 /new_technical_gaps/0 | 930–940 | 61798bf7a2ff | 275 | 11 / 0 |
| MyOS2:188:U188-02 | OD188 /new_technical_gaps/1 | 941–951 | 52a8c694e7f2 | 276 | 11 / 0 |
| MyOS2:189:U189-01 | OD189 /new_technical_gaps/0 | 2126–2160 | 7d91989865cc | 277 | 11 / 0 |
| MyOS2:189:U189-02 | OD189 /new_technical_gaps/1 | 2161–2189 | 1bdccdb849c3 | 278 | 11 / 0 |
| MyOS2:190:U190-01 | OD190 /new_technical_gaps/0 | 913–928 | cf4b5504dec9 | 279 | 11 / 0 |
| MyOS2:190:U190-02 | OD190 /new_technical_gaps/1 | 929–943 | e1e5e305c849 | 280 | 11 / 0 |
| MyOS2:191:U191-01 | OD191 /new_technical_gaps/0 | 1920–1936 | b6d773508bb7 | 281 | 11 / 0 |
| MyOS2:191:U191-02 | OD191 /new_technical_gaps/1 | 1937–1951 | a0a4c1a9adc5 | 282 | 11 / 0 |
| MyOS2:192:U192-01 | OD192 /new_technical_gaps/0 | 3353–3399 | 61ecd11e0dca | 283 | 11 / 0 |
| MyOS2:192:U192-02 | OD192 /new_technical_gaps/1 | 3400–3434 | e9505acc85e7 | 284 | 11 / 0 |
| MyOS2:193:U193-01 | OD193 /new_technical_gaps/0 | 266 | a9a5c78a2bc6 | 285 | 11 / 0 |
| MyOS2:194:U194-01 | OD194 /new_technical_gaps/0 | 315 | 68bcd3d05fbc | 286 | 11 / 0 |
| MyOS2:195:U195-01 | OD195 /new_technical_gaps/0 | 233 | 3ac724bd08d8 | 287 | 11 / 0 |
| MyOS2:196:U196-01 | OD196 /new_technical_gaps/0 | 175 | 93e9c6b2e554 | 288 | 11 / 0 |
| MyOS2:197:U197-01 | OD197 /new_technical_gaps/0 | 252 | 44a31fb5f001 | 289 | 12 / 0 |
| MyOS2:198:U198-01 | OD198 /new_technical_gaps/0 | 418 | 9850985475bc | 290 | 14 / 0 |
| MyOS2:199:U199-01 | OD199 /new_technical_gaps/0 | 170 | 48c16976fc83 | 291 | 13 / 0 |
| MyOS2:200:U200-01 | OD200 /new_technical_gaps/0 | 166 | cbcc3514c58f | 292 | 9 / 0 |
| MyOS2:201:U201-01 | OD201 /new_technical_gaps/0 | 174 | c6c452515dd3 | 293 | 10 / 0 |
| MyOS2:202:U202-01 | OD202 /new_technical_gaps/0 | 148 | 871cf9a129ed | 294 | 9 / 0 |
| MyOS2:203:U203-01 | OD203 /new_technical_gaps/0 | 152 | e3c29607255d | 295 | 11 / 0 |
| MyOS2:204:U204-01 | OD204 /new_technical_gaps/0 | 158 | 84abf0e32ef0 | 296 | 12 / 0 |
| MyOS2:205:U205-01 | OD205 /new_technical_gaps/0 | 167 | e8652db29612 | 297 | 12 / 0 |
| MyOS2:206:U206-01 | OD206 /new_technical_gaps/0 | 683 | 7e915d0869d8 | 298 | 12 / 0 |
| MyOS2:207:U207-01 | OD207 /new_technical_gaps/0 | 1209–1328 | 8ed20b9ab9c6 | 299 | 10 / 0 |
| MyOS2:208:U208-01 | OD208 /history_records/129 | 5841 | dfd7258f4f33 | 300 | 10 / 0 |
| MyOS2:209:U209-01 | OD209 /new_technical_gaps/0 | 1210 | 3e8e152ad43e | 301 | 9 / 0 |
| MyOS2:210:U210-01 | OD210 /new_technical_gaps/0 | 187 | dc942d988a7c | 302 | 10 / 0 |
| MyOS2:211:U211-01 | OD211 /new_technical_gap | 201 | 21e8c5561356 | 303 | 10 / 0 |
| MyOS2:212:U212-01 | OD212 /new_technical_gap | 505 | 619b032fd771 | 304 | 11 / 0 |
| MyOS2:213:U213-01 | OD213 /new_technical_gap | 1976 | 3bf4e4068767 | 305 | 10 / 0 |
| MyOS2:214:U214-01 | OD214 /new_technical_gap/gates | 3200 | 7c7ff8eb5892 | 306 | 10 / 12 |
| MyOS2:215:U215-01 | D215 /new_technical_gap/gate | 4917 | 694ff0864d25 | 307 | 10 / 12 |
| MyOS2:216:U216-01 | D216 /new_technical_gap | 3735 | f5251389869a | 308 | 11 / 28 |
| MyOS2:217:U217-01 | D217 /new_technical_gap | 117 | 7bfa733e546e | 309 | 14 / 6 |
| MyOS2:218:U218-01 | D218 /new_technical_gap | 461 | 4f0134a95f8c | 310 | 15 / 6 |
| MyOS2:219:U219-01 | D219 /new_technical_gap | 469 | c4fbd28055fc | 311 | 15 / 6 |
| MyOS2:220:U220-01 | D220 /new_technical_gap | 118 | 1f37f2fb67bd | 312 | 15 / 6 |
| MyOS2:221:U221-01 | D221 /new_technical_gap | 302 | f2f9f8742b97 | 313 | 20 / 6 |
| MyOS2:222:U222-01 | D222 /new_technical_gap | 367 | 83d85f2133a7 | 314 | 20 / 6 |
| MyOS2:223:U223-01 | D223 /new_technical_gap | 395 | 7aa15f6b03a5 | 315 | 22 / 6 |
| MyOS2:224:U224-01 | D224 /new_technical_gap | 416 | 6e3d503a5491 | 316 | 22 / 6 |
| MyOS2:225:U225-01 | D225 /new_technical_gap | 40 | f7ae2f8afa7d | 40 | 22 / 6 |

继承的 74 个根在 D225 登记 300 个角色路径、721 个显式布尔/零/空项目和 100 份同级见证（I225 L298、300 给出原门和例外）。U214 的 gates、U215 的 gate 需连同外层根及各 12 个同级见证。U216 有 28 个同级见证，独立首登时标原缺。U217–U225 各六份。U223、U224、U225 各 22 个根字段。本设计复核的 75 个根共有 886 个直接字段。226 必须保留各门各自的授权、首登责任、实际证据、静态/运行止证、原有缺项和另一具名实例的重核条件。

U225 仍需指定构建的宏、字宽及活动选体，同一有效稳定对象的左右哨兵、实际掩码、序号、W 前后字、查询 int 和操作次序的有序非敏感原证。依原门授权后另实例重核。R224-01 在 I225 L225–241、572 已签闭，旧 T225 L175、E225 L272–275 五笔精确时标关系留存。R223-01/D00-223、R222-01 延续此前签闭。223 两图旧值和 224 补正各 72/32/40/32、三样 27/12/15/12。224 自己两图各 72/36/36/36、三样 27/13/14/13。分别重开 D225 /retained_historical_graphs、I225 L286–297、AD224 的原样本及旧键，保留各自版本和时期。

| 批 | 原作者冻结 | 当时独审后 | 冻结原件 | 独审原签 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | [D216 L3480](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml#L3480) 0f8c69a23cf9 | [AD216 L477](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L477) 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | [D217 L25](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml#L25) fabe5fb0a5c6 | [AD217 L470](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L470) a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | [D218 L202](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml#L202) b58ed7be8cc4 | [AD218 L496](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L496) eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | [D219 L201](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L201) 84b56fa6e192 | [AD219 L432](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L432) 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | [D220 L33](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L33) 5edff3a4e1f5 | [AD220 L557](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L557) b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | [D221 L37](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L37) f3f44c2140ef | [AD221 L562](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L562) 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | [D222 L39](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L39) 9f5b3c1692c8 | [AD222 L738](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L738) 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | [D223 L39](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L39) 04eca9c3d612 | [AD223 L747](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md#L747) 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | [D224 L38](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L38) | [AD224 L790](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md#L790) a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | [D225 L32](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L32) / [D225 L376](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L376) | I225 L679 11fb54909172 |

226 作者仅登记补正，不签闭历史项。未新增技术门时按 114/1/75/190 冻结。只有确有资产及技术缺证、作者先冻结并独立重开 A/B 再首次登记 U226-01、实际登记后才为 114/1/76/191。不得预定增量。若需新门，依本批实际源与九案写出指定构建、可见选体、实际同一稳定池及表头的非敏感字段、三次求值次序与布尔结果的证据要求。区分纯函数能力和调用点（含注释）的可达性，需 Owner 对实际取证另授，取得所需原证后由另一具名实例核回。


## 六件交付与逐件出处

唯一允许的后继分析结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/。目录在本设计时未创建。M/T/E 以 YAML 头、A/D 以原 YAML 字段、B 以可解析头部注释逐件记 task_id、track_id、followup_id、phase、record_type、证据等级、状态、具名作者及真实 UUID、配置、UNATTESTED、上海签时、基线、inputs_read、source_versions、source_ranges、精确消费键和 open_questions。本件凡消费一项事实、时标、冻结数或实际首登范围，就地列相对路径、固定版本或已冻原件双摘要、物理行、字段、用途、含原行尾摘要。仅作导航的材料标明用途。

| 文件 | 可从成品直接重核的内容 |
| --- | --- |
| MANIFEST.md | M 最后签，核其余五件实际签名键、签行及时间，实际 G00、树、双 PR、P1/P6/P13、统计、停点。补 M225 L43 与 L119。若引用本批 D226 实冻四数、增量和闭项，直接给 D226 实际字段、签时和含尾摘要。 |
| kernel-workqueue-idle-threshold.md | T 给九案三返回、算术与短路表、管理位差分、等号和不相容性证明。每个实际消费的布局、C 用处与依据在本件登记。补 T225 L47。若叙述本批技术门，直接引 D226 的实际根键，不凭合同的两种可能账数断言。 |
| facts-and-boundaries.yaml | A 以 C 源另建快照、十边和九十格。每格及按边/案的读数可从稳定键、物理行和原字节重开，冻结前核端点、两个并行边及实际短路。 |
| kernel-workqueue-idle-threshold-paths.dot | B 用独立人数/整数阈值与需求判断另建对应的真实 DOT 箭头和九案独立属性。重复端点用不同边 ID，每个取次、取零原因、返回值及读取事实均能直接解出。 |
| deferred-findings.yaml | D 保留 190 项原独审签、75 个首门、52 个首件签字段、实际处置、补正待核、当时冻结与审后四数。逐一定位 A/B 与三案各十格、首次实笔（如有）和原始签行。 |
| evidence.md | E 从已经冻结的 A、B、D、T 原字节取数并给双摘要、键、签行、含尾原窗。逐图重新取三案十格及实际箭头，列正式七个引用窗、统计与本席可见原生阅读/用量。 |

图冻结后先独立打开 A、B，核原签、双摘要、夹具、各格和箭头，再决定是否确需新增技术记录。若确需首登，先写独立首登原笔，记真实上海时标、本人规范身份/UUID/可见型号/档位/UNATTESTED、精确样本及原门，再形成 D。随后 D → T → E → M 分别用实有签时和前件真实签名字段成形。每件只列实际消费且在签署时已存在的字节。作者首登、作者签闭、独审签闭、运行限制四项分列。


## 引文、验收与发表

本设计只给取证位置，正式引文计零，design P6 为 0/0/0。226 的正式源码引文只在 E。每槽从完整活动定义中切所列连续 1–5 个原始物理行，保留缩进、TAB、LF 与末行实际字节。其他五件标签为零。作者与独审分别从最终 E 独立复切，七个槽实际均核同才可记 7/7/0。声明、注释、配置和题设只作各自类别的出处。

| 槽 | 固定符号 | 完整定义 / 含尾 SHA | 逐字短引 / B/LF/CR/TAB / 含尾 SHA |
| --- | --- | --- | --- |
| 1 | W too_many_workers | [W L121–131](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L121-L131) / 50964425626c | [W L124–127](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L124-L127) / 186/4/0/12 / 61d72b886d82 |
| 2 | W too_many_workers | [W L121–131](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L121-L131) / 50964425626c | [W L129–130](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L129-L130) / 81/2/0/8 / bb1c0969fd63 |
| 3 | W need_more_worker | [W L90–95](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L90-L95) / 11e71ad0ac3e | [W L93–94](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L93-L94) / 81/2/0/9 / 44449e992d38 |
| 4 | W may_start_working | [W L98–102](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L98-L102) / 803a2f2d996e | [W L100–101](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L100-L101) / 81/2/0/5 / 89cb21c3797a |
| 5 | W need_to_create_worker | [W L113–118](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L113-L118) / 22c1e2284007 | [W L116–117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L116-L117) / 67/2/0/8 / 6c33ceed0f00 |
| 6 | W keep_working | [W L105–110](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L105-L110) / d678b096c1d6 | [W L108–109](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.h#L108-L109) / 83/2/0/9 / ff1330e3e364 |
| 7 | L list_header_is_empty | [L L628–632](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L628-L632) / 92411cae2091 | [L L630–631](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L630-L631) / 92/2/0/5 / 874fef368ac0 |

P1 对六件、验收原件、评论和摘要查私径与连续长串。P2/P6 核正式短引、所在活动体、本件消费及计数。P3 用完整 ref 和提交对象区分 time、当前 master、lead、exec 与历史 master。P4 对固定文本树重查整词与旧课题原件。P5 将构建选项按候选登记。P7/P8 保留每一首门、原签及责任，补正追加在新件。P9 完整本地检查 NOT_RUN，项目运行 NOT_RUN。P10 直接解析 YAML、Markdown、DOT 原文。P11 复核原课题与同一对象的事实范围。P12 单列候选、实取、零取、取次、字段实际读/写及短路。P13 从本人实际原生 token_count 记事件、时刻、输入、其中缓存、输出、其中推理、合计、可测单次峰值和可见上下文窗。对原材料的不可得项据实记缺。

| 金丝雀 | 实际提交 | Blob | 实物行 / 含尾 SHA |
| --- | --- | --- | --- |
| FLAGS | a039d9803ade | 6019436417ad | [L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) / cbbe2a0a6613 |
| PANIC | a039d9803ade | 2e9d5b195559 | [L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) / fbc05cdd7f27 |
| DIRECT_FLAGS | 265f8a5a04cd | 6019436417ad | [L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) / cbbe2a0a6613 |
| DIRECT_PANIC | 265f8a5a04cd | 2e9d5b195559 | [L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) / fbc05cdd7f27 |
| OLD_FLAGS | e8e60cd19540 | 69f129d529fe | [L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) / c507a180ec1d |
| OLD_PANIC | e8e60cd19540 | a66882bf491d | [L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) / 274d8814828a |

作者首次 G00 在本合同实发、五批封账和真实实派后独立办理。实际取四分支完整 refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/claude/dazzling-cori-q0dnyt、refs/remotes/origin/time、refs/remotes/origin/master 的 refs、提交对象、树、非树项、目标前缀与发表锁。历史 master e8e60cd19540 与上次 direct master 265f8a5a04cd 分别取证。PR16、17 正文、指纹、状态和顶评/行评/评审逐类翻到空页，核所有已有正项唯一、负项零命中、旧讨论 ID/身份/内容/时标和实派。225 执行后读回为 PR16 Open/Ready，65532 UTF-16（62/0 顶评，行评 0，评审 1/0），PR17 Open/Draft，65507 UTF-16（顶评 100/100/100/100/52/0，行评 0，评审 30/0），686 个唯一正项、1599 个零命中项。后继取自身实际时点。

225 发表时 X17 同轮新建 225 裁定、检查点和 296 合同。下列八个完整正项各恰一次，最后一项是 226 五批停点的唯一正项。既有 225 TASK_RELEASE 和 EXEC-85 FORMAL_DELIVERY 沿用旧回执逐条核回。负项表逐字列入检查点并实际零命中，其中下一作者序号 86 仅是负项定位。

- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / INDEPENDENT_REVIEW`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / PASS_BOUNDED_SOURCE_MODEL`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / RETURN_DOCUMENTATION`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / R224_01_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / D00_224_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / DOCUMENTATION_RETURN_R225_01`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / TASK_RELEASE`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FIVE_BATCH_HOLD`

以下逐项应零命中。

- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / PASS_PENDING_LOCAL`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / FIVE_BATCH_HOLD`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / SEVEN_BATCH_HOLD`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / R225_01_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 / D00_225_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / EXECUTOR_ASSIGNED`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / INDEPENDENT_REVIEW`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / PASS_BOUNDED_SOURCE_MODEL`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / PASS_PENDING_LOCAL`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / RETURN_DOCUMENTATION`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / SEVEN_BATCH_HOLD`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / R225_01_CLOSED`
- `MYOS2-LEAD-002 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / D00_225_CLOSED`
- `MYOS2-LEAD-002-CODEX-EXEC-39 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-40 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-41 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-42 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-43 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-44 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-45 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-46 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-47 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-48 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-49 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-50 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-51 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-52 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-53 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-54 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-55 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-56 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-57 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-58 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-59 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-60 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-61 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-62 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-63 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-64 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-65 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-66 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-67 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-68 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-69 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-70 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-71 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-72 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-73 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-74 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-75 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-76 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-77 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-78 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-79 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-80 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-81 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-82 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-83 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-84 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-85 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`
- `MYOS2-LEAD-002-CODEX-EXEC-86 / CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 / FORMAL_DELIVERY`

226 成形后原作者交六件给 X17。X17 唯一发表和 G04，作者另次亲取活动/固定 Contents、API Blob 与必要 raw 正文，比较本人原笔、旧树各项、两个 PR 及唯一回执后签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。另一具名独审从本合同、上轮三件、六件及原门判技术、正式与 D00。X17 核真采纳，照五批与二十批停点续办。本合同不授编译、预处理、链接、运行、Graphviz、实机、设备 I/O、攻击或安全测试权限。


## 本席规范实读与签署

本席本人实读 28 项、13 段，最后完整返回原生事件 101，另次给出全段确认 106。个人读账 SHA 短12 b3c49ebba40f。项目工作令及其余 15 项现行约束、MA 1.1-r10.359 与接收配套、Mne 适用段按下表记录。区间是本人实读物理行。文件摘要是规范原件摘要。

| 材料 | 实读物理行 | 原件 SHA 短12 |
| --- | --- | --- |
| agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 1–610 | 199d80aca4e3 |
| agent-workspace/README.md | 1–52 | 3eacc59b473a |
| agent-workspace/conventions.md | 1–63 | 78cf52c177ed |
| agent-workspace/tasks/00-gpt-task-protocol-v2.md | 1–117 | 3a38f239f4a8 |
| agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 1–108 | 87611ad53e68 |
| agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 1–41 | 9fbdaf9a174b |
| agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 1–45 | 3c4665950f27 |
| agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 1–79 | a60f26834a71 |
| agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 1–68 | 4170527390d2 |
| agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 1–58 | e2f8e1ad062d |
| agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 1–65 | 256e51a561a5 |
| agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 1–68 | 94610f2cbccc |
| agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 1–140 | b48ecd092860 |
| agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 1–59 | 078c013e797e |
| agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 1–67 | 15df133f06ce |
| agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 1–122 | 5663f6a293fe |
| reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 1–17 | 747381e11a89 |
| reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 1–35 | d93ef66c34dc |
| reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 1–33 | 2895ff5b585b |
| current/behavior-guidance-entry.md | 1–49 | b6f90a7ded46 |
| agent-guidance/model-registry.md | 1–94 | d028276fd654 |
| README.md | 1–44 | 6470d9888f7e |
| commands/receive-mnemosyne-handoff.md | 1–86 | 27c9c8ae49f3 |
| current/human-approved-spec.md | 186–205 | 6565dda20b88 |
| notes/registries/project-research-display-name-registry-v0.1.md | 445–595 | 44623fc0b5cd |
| 07-review-kit.tar.gz · README.md | 1–19 | 2022395d8ee4 |
| 07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md | 1–94 | 8a04c2610fe0 |
| 07-review-kit.tar.gz · FULL-RULES.md | 1–572 | c875594cc212 |

P13 本席原生样本事件 486，UTC 2026-12-20T14:59:23.020Z。累计输入 9048614（其中缓存 8609700），输出 37247（其中推理 5239），合计 9085861。该时点以前可见单次输入峰值 243559，报告上下文窗 258400。签后自检和发表时点各自另记。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-226　01a293ec-59ba-7a20-8212-71a7ba940193　gpt-6.2-astra / max　UNATTESTED　2026-12-20T22:59:45.897+08:00（上海）。
