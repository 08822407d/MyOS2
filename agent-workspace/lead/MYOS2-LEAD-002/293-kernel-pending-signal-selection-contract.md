---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PENDING-SIGNAL-SELECTION-223
batch: 223
packet: 293
record_type: successor_contract
evidence_class: 阶段 2 固定文本、普通合成信号集合与在先具名裁定
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-223
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-223
design_task_id: 01a29364-1c2d-7560-9baf-96bdd661d854
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
parent_thread: 01a291e4-a608-7b33-b178-45ff34624829
coordination_and_publication: MYOS2-A-X17
subscription: existing_only
date: '2026-12-20'
date_timezone: Asia/Shanghai
signed_at: '2026-12-20T20:31:24.086+08:00'
phase: 2
base_snapshot: time
source_pin_short12: a039d9803ade
fixed_source_ref: refs/remotes/origin/time
exec_parent_short12: bff88e261b48
previous_lead_short12: 2fd93f4a9be7
adopted_independent_original_sha256_short12: 2a33ce521b1c
status: frozen_designer_original
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
actual_publication_commit: PENDING_X17_PUBLICATION
actual_lead_G04: PENDING_POST_PUBLICATION
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/
six:
- MANIFEST.md
- kernel-pending-signal-selection.md
- facts-and-boundaries.yaml
- kernel-pending-signal-selection-paths.dot
- deferred-findings.yaml
- evidence.md
next_release_inputs:
- agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-function-coordinates222-reviewed-pending-signal-selection223.md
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
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
- current/behavior-guidance-entry.md
- agent-guidance/model-registry.md
- README.md
- commands/receive-mnemosyne-handoff.md
- current/human-approved-spec.md
- notes/registries/project-research-display-name-registry-v0.1.md
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · README.md
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · FULL-RULES.md
- mykernel/lock_IPC/signal/signal.c
- mykernel/lock_IPC/signal/signal.h
- mykernel/lock_IPC/signal/signal_macro.h
- mykernel/include/uapi/asm-generic/signal.h
- mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h
- mykernel/include/uapi/asm-generic/bitsperlong.h
- mykernel/arch/x86_64/insns/bitops_arch.h
- mykernel/arch/x86_64/insns/bitops_arch.c
- mykernel/lock_IPC/signal/signal_types.h
- mykernel/sched/task/task_types.h
- mykernel/sched/task/pid_const.h
- mykernel/include/linux/kernel/types.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/user-return-signal.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/facts-and-boundaries.yaml
- agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-folio-extent-geometry221-reviewed-pci-function-coordinates222.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/arch/x86_64/myos/MineOS_PCI.h
- mykernel/arch/x86_64/myos/MineOS_PCI.c
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/kernel/kernel.h
- mykernel/lib/printf/vsprintf.c
- mykernel/lib/digit/hexdump.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml
- I222 具名独审原文
- 222 采纳、交回和发表回读原件及本席读账
open_questions:
- R222-01 及 D00-222 待新批独立签闭。
- 72 个技术门依各自首登原条件保留。
- 223 的实际编译选体、运行对象与有序观察需另外授权、同一实例证据及独立核回。
---

# 293 号合同 · 第 223 批待处理信号的集合、优先级与返回编号

本批回答一个供内核维护者复核的问题。给定一个任务的私有待处理集、进程共享集和同一屏蔽集，哪个槽会被查看，从哪个候选字得到编号，调用者会收到什么类型标签？其中有两层优先关系。源码先决定访问哪个待处理对象，再在该对象的首字中选择类别和编号。用逐表达式的字运算和逐编号的集合运算分别还原它们。题面给定合法、稳定、非敏感的值，仅作阶段 2 静态推演。

## 发令、原件与计数

Owner 在 X17 原生用户轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权连续推进 221–230，既有节奏来自用户轮 01a277b3-3e3d-7212-8fe0-8889d75dea13。工作令第 30、31 条和本轮直接决定适用。仅限原订阅，X17 01a291e4-a608-7b33-b178-45ff34624829 是唯一协调及发表人，可见 gpt-6.3-astra / ultra。各席可见配置的后台认证均为 UNATTESTED。现有十批分两个五批。225 裁定与 226 合同回读后先封账，核同十批原令及后决再自动续办。230 裁定与 231 合同回读后暂停待 Owner。若仍有工作，240、260、280 各次发表回读后交接，到 300 或提前全部完成即停。

上一轮 X17 在 19:41:58 完成 221 裁定、检查点及 292 合同的同提交回读，lead 为 2fd93f4a9be7。本人从该提交核过三件全文，其中 AD221 的 I221 自零起字节 4499 开始，内文 76431 B、472 LF、短摘要 6f5976eb51bf。本批作者 EXEC-82（01a29342-5f0e-78b1-b3d7-f4415bd96701，gpt-6.2-sol / max）交六件。实发 exec bff88e261b48 唯一父 9810123f7254，旧 2656 个非树项逐项保全，增六至 2662，新增 1474942 B。发表人执行侧 G04 在 20:02:27，原作者本人的另次 G04 在 20:03:25，20:03:54.672 停笔，当时主线验收 PENDING。两笔原正项分别为 222 TASK_RELEASE、EXEC-82 FORMAL_DELIVERY。 [原 222 任务回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7886038239) [222 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7886316788)

第 222 批独审 MYOS2-LEAD-002-CODEX-REVIEW-222（01a29356-b07e-7b93-a524-53bd4e871786，gpt-6.2-astra / max，UNATTESTED）于上海 20:17:57.450 署 I222。原文 121574 B、652 LF，短摘要 2a33ce521b1c。X17 采纳 PASS_BOUNDED_SOURCE_MODEL 和正式 RETURN_DOCUMENTATION。作者及独审正式 P6 各 6/6/0。R221-01、R221-02、D00-221 已闭，当前 D00-222 唯一成员 R222-01 开放。111 闭、1 开、72 技术待证合计 184。以下时间均为上海 2026-12-20。

本原稿签署时本窗 **1/5**、本代 **1/20**、X17=**1**。须由 X17 实发含 I222 原字节的 222 裁定、同轮检查点、本 293 合同并实际 G04，才增至 **2/5、2/20、X17=2**。C12=9、C13=1、X14=22、X15=10、X16=20。223 位于本窗中段，仅有未来合同。作者、独审尚未指派，首次 G00 未取，成果目录尚未创建。

## 与旧题的接点

第 9 批已有单字选择的概述和一条取数引文。10、11 批曾核内层调用，157 批处理屏蔽集操作与队列清理。本次从初值、正反相布局、合法增删、探针和零值开始，给出私有与共享的八组三集合对照、两次独立的可用性计算、每次 ffz 的实参、位号与类型、共享短路以及选中槽和类型写。此前引用一条首字表达式不能代替这些数据。各处只追到收集调用边界。 [旧概述](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/user-return-signal.md#L297) [A09 L3531–3538](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/facts-and-boundaries.yaml#L3531-L3538) [C157 L146](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md#L146) [C157 L185](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md#L185)

设计时在 lead@2fd93f4a9be7、exec@bff88e261b48 的 agent-workspace 文本树按区分大小写的完整词检索。以下是含词文件数，供未来实派者重开同一范围。

| 词 | lead | exec |
| --- | --- | --- |
| next_signal | 2 | 6 |
| has_pending_signals | 0 | 0 |
| SYNCHRONOUS_MASK | 0 | 3 |
| __dequeue_signal | 4 | 7 |
| ffz | 0 | 1 |
| siginitsetinv | 0 | 2 |
| sigtestsetmask | 0 | 0 |

## 题面与两路核算

采用 x86_64 LP64、有效的一字头定义，ulong 为 64 位，int 为 32 位，_NSIG 为 64。所有移位计数限定在 0–63。各案均有独立有效的 task_s、signal_s、sigpending_s、sigset_t、标签槽和必要的纸面参数。稳定字值按 64 位无符号表示和十进制编号并列。位 0 对应编号 1，位 63 对应 64。构造的集合符合本题前提，不表示任何活体任务、异常、系统调用或投递事件。解析源码条件、声明与定义单元，记录实际构建选体待证。 [W64 L7–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h#L7-L12) [WG L12–15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/bitsperlong.h#L12-L15) [U L7–9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L7-L9) [U L61–65](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L61-L65) [ST L43–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h#L43-L46) [ST L91–92](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h#L91-L92) [TT L350–359](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/task_types.h#L350-L359)

按表从左到右构造。P 为私有，S 为共享，B 为屏蔽集。P、S 都先以 siginitset 的零掩码初始化，再按所列顺序以 sigaddset 加入编号。B 的“原”取所列编号组成的 ulong 字，经 siginitset 初始化。“反”以完全相同的方法求输入字，再由 siginitsetinv 反相一次写入 B。之后仅做“最后一步”注明的增删。三个对象互不别名。问号列给出每个对象同一个查询编号 n。空集合、全 64 位范围、未访问的对象分别留真实类别。

| 案 | P 初值编号 | S 初值编号 | B 构造 | 最后一步 | 查询 n |
| --- | --- | --- | --- | --- | --- |
| N01 | ∅ | ∅ | 原 {64} | 无 | 64 |
| N02 | 2,12 | 4,11 | 原 ∅ | 无 | 4 |
| N03 | 2,4,11,64 | 5 | 原 ∅ | P 再加 11 | 4 |
| N04 | 2,4,11,64 | 5 | 原 {4} | 无 | 4 |
| N05 | 2,4,11,64 | 5 | 原 {2,4,11} | B 删 2 | 11 |
| N06 | 10 | 2,7,8,64 | 反 {2,7,8,64} | 无 | 10 |
| N07 | ∅ | 31,32,64 | 反 {64} | 无 | 64 |
| N08 | 2,31 | 7,64 | 原 {2,7,31,64} | 无 | 31 |

**建集和独立探针。** 每案列三个输入字、反相前后、增删发生的对象/字下标/位偏移/字面掩码，存储前后值。按 H 的一字候选解释 siginitset、siginitsetinv、sigaddset、sigdelset、sigismember 与 sigtestsetmask。每个对象记录 sigismember(set,n) 与 sigtestsetmask(set,sigmask(n)) 的原类型、结果和一字表达式。再分别对 P/B、S/B 独立以 has_pending_signals 的 case 1 比较可用性。此两次属于题面指定的观测函数，固定 next_signal 正文中没有这次函数调用。控制表列全 3 个对象的探针，和选择器实际读哪些对象独立计数。 [H L245–273](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L245-L273) [H L352–356](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L352-L356) [H L358–384](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L358-L384) [SM L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_macro.h#L19) [S L75–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L75-L99)

**源码路线 A。** 从 S 的外层给 *type 的初值开始，按实际传入的私有指针、共享成员、原 mask 指针和内层初始 int 0 逐层追踪。写出每个已查看对象两个原字、~mask 的 64 位值、x、x 与六成员偏好掩码的交、条件是否求值、是否覆盖 x、被选字。共用 S L114–116、SM L19、U 中六个符号的实际编号拆六个位，再独立相加/或合。对于有选择的对象，给出向 ffz 传的 ulong ~x、候选正文给 bsf 的 ~word、最低位置索引、+1 的表达式类型、赋给 int sig 和向外返回的编号。无选择时记录 case 1、int 0 和真实停点。给出 *type 最终值及所有写入次序。内层在 sig!=0 时的 collect_signal 实参只到调用边界。若继续核内外返回，应明示外调正常返回的前提，且不得推断收集体、列表、siginfo、投递、处理程序或调度结果。 [S L114–136](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L114-L136) [FA L128–143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L128-L143) [S L138–162](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L138-L162) [S L211–219](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L211-L219) [S L227–241](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L227-L241) [S L303–305](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L303-L305) [PID L6–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/pid_const.h#L6-L12)

**集合路线 B。** 从表中编号本身另行建表，按 1–64 枚举私有与共享的成员，依 B 的正/反定义和最后变更求差集。对实际查看的对象，先核它与六个固定偏好成员的交，再在选定集合中取最小编号。另核未查看的共享集为什么仍能作为探针的题设输入。独立生成 DOT 真箭头、逐案选择和有序结果。对每次取数复算回原始位下标。在两图之间逐一比较候选端点、实取来源、分支门、位号、参与者及终点。下列四个控制比较单独列入正文，不增加图格。N02 与 N03 核跨集合先后和集合内偏好。N03/N04/N05 核逐个屏蔽偏好成员后的结果。N06/N07 核反相后的高位、掩码宽度及共享回落。N01/N08 核原集为空与现有成员全部被屏蔽，区分两个原始输入及相同的候选状态。

### 两图的九个候选关系

每个案一张九格投影。表中“实取一次”按一次有向的逻辑关系计。内部的原字段访问、类型写、语句次数或补充探针在格内另列，避免计为多条边。P 表示私有对象，S 表示共享对象。集合视图的候选端点与代码视图同名。无实取的格保留候选方向、判断来源和原因，实取源、实际取数行与值分别用 null、[]、null，次数 0。检测到空字本身可由真实读取得到，不能把这个 0 填为 null。

| 格 | 候选方向 | 实取前提 | 记录内容 |
| --- | --- | --- | --- |
| L1 | private_fields → private_ready | 外层进入私有内层时，所有案 | 写 PIDTYPE_PID，P 与 B 的首字、可用字 |
| L2 | private_ready → private_preferred | 私有可用字非零 | 同步交有值则按交投影，否则按原可用字投影 |
| L3 | private_preferred → private_number | L2 实取 | ffz 调用层、位号与 int 编号 |
| L4 | shared_fields → shared_ready | 私有返回零才到达共享调用 | 写 PIDTYPE_TGID，S 与 B 的首字、可用字 |
| L5 | shared_ready → shared_preferred | L4 实取且共享可用字非零 | 独立核同步交的两种选体 |
| L6 | shared_preferred → shared_number | L5 实取 | 仅对该非零字投影编号 |
| L7 | private_number → private_collect | 私有编号非零 | 内层 collect_signal 的对象、mask 在选择器的归属、编号和外层短路 |
| L8 | shared_number → shared_collect | 实际查看的共享编号非零 | 内层共享收集调用边界及编号 |
| L9 | shared_ready → no_candidate | 实际进入共享且共享可用字为零 | 内外 int 0、最终类型标签和无收集 |

L7/L8 的 collect_signal 实参依 S L217 为 sig、pending、info、resched_timer。mask 是 next_signal 使用的前序参数。每个格可区分题面条件、原函数实参、源码声明、活动表达式与导航，附定义/消费原行和明确的类型、单位。每图各 8×9＝72 个候选格，给逐案、逐边和全图的候选/实取/零取/实际次数。写出各小计相加的等式，逐图独立重读后比对。样本指定 N03、N06、N08，A/B 各取三份，D/E 各收六组，原图中的九格、夹具与每组四数均可整份重建。两张图冻结后再从原始字节定位每格和 DOT 真箭头，留物理行、箭头及单格短摘要、确切键、原样本次序、成品版本。一个核对来源不能替代另一张图的独立推演。

## R222-01 · 图中实际消费与注释导航

旧独审 I222 L151–170 指出的混列存在于 A、B 的六个实取 C3。PN L143–145 的三行都是注释，其中有域参数和另一分隔模板。PS L27–28 定义 20 字节数组，用 bus、device、function 三个实参调用 sprintf，PS L30 才把结果作 %s 使用。PV 和 HX 的活动路径逐案回核。旧引文保留，补正仅写进 223 六件的独立历史区。旧 PH、PS、PN、KF、PV、HX 对应 222 原别名 H、S、P、KH、V、HEX。 [PH L16–21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.h#L16-L21) [PS L25–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L25-L30) [PN L143–145](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L143-L145) [T L70–84](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L70-L84) [B L75–83](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L75-L83)

读 A 中 /projections/案/C3 和 B L75 的 header_fields → display_prefix 真箭头及以下对应的转义 JSON 属性。逐案把旧原始键、真实方向、原始 actual_source_lines、含 LF 摘要、夹具、Q、取次、三个输入和字符数组原样定位。新图的历史区分别设同样可寻址的八案。DOT 画独立历史箭头和八份真实属性。每个新格分列 actual_source_lines 实际消费、字段或接口定义、navigation_lines 注释导航、调用后另用。PN 必须保留在有名的导航记录，其行不得进入任何实取消费列表、实际 JSON 引用或零取格。逐案检查活动窗内的未选格式分支、声明和后续消费者，不可机械地把整个候选窗标作各案实际取数。任何依赖的外层定义应与具体分支配对。补源可限于固定源码的直接定义，按本件实际消费补登。

| 旧图 | 案 | 实际属性行 | 含 LF 短摘要 | 取次 | 旧可逆键 | 原格可见前缀（␠为空格） |
| --- | --- | --- | --- | --- | --- | --- |
| A | P01 | [A L49](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L49) | 197297e9aab7 | 1 | /projections/P01/C3 | pci␠0000:00:00:␠ |
| A | P02 | [A L58](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L58) | 7b6208cd1e4a | 1 | /projections/P02/C3 | pci␠0000:00:00:␠ |
| A | P03 | [A L67](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L67) | 770d7ce9b7d0 | 1 | /projections/P03/C3 | pci␠002a:11:03:␠ |
| A | P04 | [A L76](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L76) | 2ad3ef23aa8d | 1 | /projections/P04/C3 | pci␠002a:11:03:␠ |
| A | P05 | [A L85](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L85) | 2e7d65aa0d4c | 1 | /projections/P05/C3 | pci␠002a:11:04:␠ |
| A | P06 | [A L94](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L94) | 09f9f6709ad3 | 0 | /projections/P06/C3 | Q_FALSE，源/值为空 |
| A | P07 | [A L103](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L103) | 49692d75d4e8 | 0 | /projections/P07/C3 | Q_FALSE，源/值为空 |
| A | P08 | [A L112](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L112) | 64991458b7e1 | 1 | /projections/P08/C3 | pci␠002a:11:03:␠ |
| B | P01 | [B L76](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L76) | a3535f4e6e96 | 1 | C3.P01 | pci␠0000:00:00:␠ |
| B | P02 | [B L77](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L77) | b1059bfccf71 | 1 | C3.P02 | pci␠0000:00:00:␠ |
| B | P03 | [B L78](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L78) | 740c014eaf5f | 1 | C3.P03 | pci␠002a:11:03:␠ |
| B | P04 | [B L79](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L79) | 67b167e1b531 | 1 | C3.P04 | pci␠002a:11:03:␠ |
| B | P05 | [B L80](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L80) | 32d359464f41 | 1 | C3.P05 | pci␠002a:11:04:␠ |
| B | P06 | [B L81](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L81) | f6edae223261 | 0 | C3.P06 | Q_FALSE，源/值为空 |
| B | P07 | [B L82](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L82) | 036c27abd5e9 | 0 | C3.P07 | Q_FALSE，源/值为空 |
| B | P08 | [B L83](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L83) | ab982ab5fce0 | 1 | C3.P08 | pci␠002a:11:03:␠ |

P01–05 与 P08 两图各实取六次，P06、P07 各为零取。每个实取案亲核三个字段原赋值和类型、格式串、实参顺序、宽 4/2/2、实际补零、小写十六进制、可见文本与独立逐字节表。逐格标 0–3 字面 pci 和空格，4–7 总线，8 冒号，9–10 设备，11 冒号，12–13 功能，14 冒号，15 空格，16 NUL，17–19 原文未赋值。记录输出 16 可见字符、17 已定义槽、原数组 20、返回值类型和调用处实际消费。其余两案没有生成前缀或写字符。签词需能逐字重开旧 PN、PS、实际选取的格式及数码来源、两图的 16 个原格、两份新图历史格、DOT 的新旧真箭头和以下六对样本。

| 图/案 | 旧 D 原行 / 摘要 | 旧 E JSON 原行 / 摘要 | 旧四数 | D 的 C3 原键 |
| --- | --- | --- | --- | --- |
| A / P02 | [D L361](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L361) · e694c97af806 | [E L132](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L132) · 5b1f8a7b11ef | 8/6/2/6 | /U222_static_witnesses/0/cells/2 |
| A / P04 | [D L362](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L362) · de46efebd83a | [E L138](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L138) · 09a3c6b3f323 | 8/6/2/6 | /U222_static_witnesses/1/cells/2 |
| A / P07 | [D L363](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L363) · cc63adf971b1 | [E L144](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L144) · 373d0fd1b8d1 | 8/4/4/4 | /U222_static_witnesses/2/cells/2 |
| B / P02 | [D L364](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L364) · b13821fd8766 | [E L150](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L150) · e905151e06e9 | 8/6/2/6 | /U222_static_witnesses/3/cells/2 |
| B / P04 | [D L365](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L365) · 337a7aec0e0e | [E L156](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L156) · 82a9ab6f0655 | 8/6/2/6 | /U222_static_witnesses/4/cells/2 |
| B / P07 | [D L366](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L366) · ae9b739a81ec | [E L162](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L162) · 736cd61c43d0 | 8/4/4/4 | /U222_static_witnesses/5/cells/2 |

分别解析原 D 及 E 中两图各三组的八个原格。每份追至同图原 C3、同图新历史键及新 D/E 可逆样本。四份正样本 P02/P04 各核新实际来源与导航、两份 P07 核 Q_FALSE、空源空值及零次。现有 U222 首登和六份历史见证原值不变，新补正单独存放。独审从固定旧图重算每图 64/42/22/42，三案各图 24/16/8/16，核零取不加次数。只有另一具名独审逐项签核这 16 个旧格及新历史格、A 有向端点、B 新旧真箭头与属性、新旧六组样本、字段与字节、各出处及分类均相符，方可签闭 R222-01，并另记 D00-222 结清。任何缺证项按其具体图、案、字段、行和原笔续开。作者与设计席均无代签权限。

## 历史签词、首次登记和重开

历史以原始资格 ID 为键，保留原词、当时署名、批次、类型和先后。I222 原表 L317–318 的短摘要为 243203fbdeea。184 行在 L319–502，含 LF 共 24555 B、短摘要 f5293da3885f。原签 L652 的短摘要为 14905e338469。同轮 AD222 和 K222 要在 X17 发表时才产生。未来作者先在实发的 AD222 重取唯一逐字嵌入的整份 I222，证实字节数、原签及整件摘要，实测零起字节偏移、行偏移、表头、184 个内外行号及各原行指纹。以附录逐 ID 交叉核六个原列、顺序、当时签词和新 D 的可逆转录。不得预填外层行号或预认发布提交。

I221 内表 L281–282、L283–464、签名 L472，对应 AD221 L371–372、L373–554、L562。I221 原签 182 项经 D222 L98–279 原样承接。I222 按原 182 项续排，再加 U222 和 R222。I222 签词为维持已闭 109、维持技术待证 71、本次签闭 2、本批新增技术待证 1、本批新增开放文档 1。D00 是本批开放文档集合的名称，不另算一项。旧签和当前候判分列。任何作者冻结计数均以实际当时的记录为准。 [AD221 L371–372](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L371-L372) [AD221 L373–554](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L373-L554) [AD221 L562](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L562) [D L97–279](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L97-L279)

| 批 | 作者冻结（闭/开/技术/总） | 作者原笔 | 独审后（同次序） | 具名原表及短摘要 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | D216 L3480 · 0f8c69a23cf9 | 94/3/66/163 | [AD216 L311–473](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L311-L473) · 30fd0336eb30 |
| 217 | 94/3/67/164 | D217 L25 · fabe5fb0a5c6 | 97/3/67/167 | [AD217 L300–466](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L300-L466) · f311df14a706 |
| 218 | 97/3/68/168 | D218 L202 · b58ed7be8cc4 | 100/3/68/171 | [AD218 L322–492](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L322-L492) · 005b88ae156a |
| 219 | 100/3/69/172 | D219 L201 · 84b56fa6e192 | 103/3/69/175 | [AD219 L254–428](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L254-L428) · d0759f4a8c69 |
| 220 | 103/3/70/176 | D220 L33 · 5edff3a4e1f5 | 106/3/70/179 | [AD220 L371–549](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L371-L549) · 678b918d5843 |
| 221 | 106/3/71/180 | D221 L37 · f3f44c2140ef | 109/2/71/182 | [AD221 L373–554](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L373-L554) · b7ded3b833b3 |
| 222 | 109/2/72/183 | [D L37–40](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L37-L40) | 111/1/72/184 | I222 L319–502 · f5293da3885f |

第 223 批从 111/1/72/184 起算。只有本批实际材料形成后才能登记 MyOS2:223:U223-01。如确有该新门且无其他新项，作者冻结为 111/1/73/185。作者可交付 R222-01 的独立补正候判，旧签和此处的 1 开保持，技术待证和文档开放分栏。后审重新按原签与其本人实际采纳/退回计算，禁止预签技术门、预设当批文档归零或拿汇总数字代替原签。

**72 个技术门。** 附录列每一 ID、各自首登提交与文件、实际原键、物理行和摘要。第 174–221 批的 71 项来自 48 个原文件，另有 D222 本批首登，共 49 个。未来 D 直接打开每一文件的原键，留全件身份、原字段及值型、首登人/客户端/时间或原无此字段、分类、授权、证据、允许继续的静态工作、阻断的运行推断和重开条件。D222 L49–96 为前 48 个文件署名字段的索引。后来转录、较晚签名与原门首登分列。对照原文和原键，无须逐批复制中间嵌套转录。

最早 65 门有 286 个按职责拆分的原键，U218 另有 5 个。本次直接重开 291 个原键，早期另有 715 个显式空/布尔/无值记录。保留各自原路径与值型，分别处理值 0、false、null、空列表、空映射和原缺字段。原签索引若仅记布尔、字段集或 entries 数，须在源头另读原值。U214/U215 的根分别含 /gates、/gate。U216 的首登根未单列时间。U217–U222 的原时标按各自原笔。U214–U222 的分根同级见证依次为 12、12、28、6、6、6、6、6、6。每项须能循键找回原图、案例、原行和原数值。U222 与 R222 共用的静态样本不会合并两项。

U222 由 MYOS2-LEAD-002-CODEX-EXEC-82 于上海 19:55:19.464 首登，固定 D222 L367，原 20 个字段、两图版本、原作者与其六个兄弟见证见 D222 L361–366。若重开，须另获 Owner 对指定构建和非敏感观察的授权，取得同一普通 PCI 功能实例的构建选体、坐标、寄存器编号、来源、表示、字符和顺序，再由另一具名实例核原始证据。它仅限制运行归属，有界静态工作仍可继续。

**U223 的登记条件。** 在授权范围内只办理静态问题。若要证明实际构建采用的 signal/位操作定义、选中同一任务和进程的待处理集、同一屏蔽字与时间顺序，应有 Owner 对指定构建和非敏感观察范围的另令、该构建的原始选体、可归属同一实例的三组原值、实际选槽及原始有序记录，由另一具名实例复检。首登字段含限定 ID、产生阶段、真名与 UUID、可见配置、UNATTESTED、首笔上海时标、授权/证据/重开条件、为何不阻断固定值模型及为何阻断运行外推。两图三例共六组本批静态见证可先定位待冻结图。先成形图并独立回读，再登记首笔，带确切键、指纹及真实时序。M、T、D、E 的具名原稿和最终自检若宣称含首登，覆盖时点必须能被较晚冻结原件证实。

## 六件的交付边界

新目录为 **agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/**。预期仅增加下表六件普通文件。M/T/E 用 YAML 前置头，A/D 用 YAML 顶层字段，B 用可解析的首部注释。各件都写本件实际采用的 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、date、base_snapshot、inputs_read、status、open_questions 和本人规范身份、UUID、实际可见型号/档位、后台 UNATTESTED。逐件列原来源版本、文件路径、物理行、B/LF/TAB、Git Blob 与 SHA-256 短指纹。原定义、分支条件、选中实参、实际结果使用及附带导航分别留用途。将每个输出字段映回自己的真实消费行。新对象以冻结字节定位，无自指摘要。

| 成品 | 必须能从成品重取的信息 |
| --- | --- |
| MANIFEST.md | 实际 G00、两项实读、五件冻结对象、初始/作者账、逐件 P1/P6、启动原句、署名和实测用量。M 自身指纹由外部交回单绑定。 |
| kernel-pending-signal-selection.md | 八案三个初值、最后增删、原位/成员探针、逐槽值型、字/集合两条推演和四个表内对照，另列 R222 实源、数组槽与待审条件。 |
| facts-and-boundaries.yaml | A 的八案九格、每格条件/定义/实取源/类型/数值/次数、各层四数。历史八格 C3 补正单列。 |
| kernel-pending-signal-selection-paths.dot | B 从编号集合独立生成九条真箭头、每条八个案属性，箭头与单格均可定位，历史 C3 真箭头另立。 |
| deferred-findings.yaml | 184 个原限定 ID 的精确六列及 I222/AD222 的内外行、指纹。49 个原文件、72 门、当批首登。R222 独立补正、新旧 D/E 样本。作者候判与独审签词分开。 |
| evidence.md | 原文六个正式短窗，及两图实际冻结版本、图键、真箭头和取数行。新 N03/N06/N08 每图三组九格、另列旧 C3 六组独立核对和逐字节来源。 |

本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。未来正式引文计划 M/T/A/B/D/E 为 0/0/0/0/0/6。E 每项写全路径和确切符号，紧接该定义体内 1–5 个连续物理行，逐字逐 TAB 保留原行尾。引句只支持该窗覆盖的断言，跨层断言另接普通精确行。设计 P6=0/0/0。执行和独审各自从成品重新认证。

| 引文 | 符号 | 完整定义位置 | 正式原行 | B/LF/TAB · 摘要 | 支持的局部断言 |
| --- | --- | --- | --- | --- | --- |
| Q1 | siginitsetinv | [H L374–383](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L374-L383) | [H L374–376](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L374-L376) | 95/3/8 · fb9d0f84d6c3 | 反相初始化的首字赋值 |
| Q2 | has_pending_signals | [S L75–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L75-L99) | [S L96–98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L96-L98) | 76/3/4 · 22fe97d0a4c7 | 一字可用及 bool 返回 |
| Q3 | next_signal | [S L118–162](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L162) | [S L130–134](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L130-L134) | 100/5/9 · 8c6ca15b0bae | 首字、同步类门和编号 |
| Q4 | ffz | [FA L136–143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L136-L143) | [FA L137–140](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L137-L140) | 85/4/29 · ee87a7b10409 | 候选正文二次取反后的扫描输入 |
| Q5 | __dequeue_signal | [S L212–219](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L212-L219) | [S L215–218](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L215-L218) | 120/4/5 · b3043ea05ff6 | 选中/空的收集边界 |
| Q6 | dequeue_signal | [S L227–305](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L227-L305) | [S L237–241](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L237-L241) | 201/5/11 · 4f5a7853b1b2 | 私有调用与共享条件 |

P1 检查各件与公开摘要的私有路径、敏感字段及连续 40 位十六进制。P2/P6、P9 的 1–5 和 13 项重核六个正式标签、确切定义体、原行、格式、SHA 摘要及证据支持。M 从实时 master 的 CM L6 重取 startup_selfcheck_quote，填写真实 read_channel 和 self_check.verified_claims、quotes_reconfirmed、downgraded_to_inferred。P3/P9 第 7、8 项按完整 ref 和提交对象查实际分支，time 和实时 master 用两处同 Blob 金丝雀，历史 master 以不同原件配对。P4 只在实际检索的范围内作未见或零命中判断，配置断言定位 options_flags 原行。P5/P9 第 6 项核外源署名与定位，仅有本文普通 LP64 约定。实际选体保留待证。P7 登记技术债和重开门。P8 在新批增量补正，原稿保留。P9 第 9、10 项无补丁或可执行代码对象，第 11 项逐件检查运行措辞，所有结论限于所读源码。第 12 项在实际降级为对话交付时逐件核目标路径、独立围栏与可拆分性，本次六件正常交付时记不适用。P10 按 Markdown/YAML/DOT 的静态文本核，P11 的旧报告只作导航，P12 范围为八案、两图各 72 格、各三组当前见证及 R222 独立补正，P13 令作者以 produced_by 记录可见型号、authored_by 和 UUID 记录真实作者，另计有原生证据的用量并注明覆盖时点。历史对照仅以冻结原件为准。完整本地 P9 和项目运行均为 NOT_RUN，预处理/编译/链接、Graphviz、VM、实机及真实 I/O 均为 NOT_RUN。

## 发表、实派和停点

唯一发表人 X17 按原两分支、两 PR、原 expected-head 和 force=false 实际发表同轮三件。以主线原件逐字嵌入独审并核原件唯一、实测偏移、原签、输入契合及设计原稿一致。实发回读前保留 AWAITING_PUBLICATION_READBACK_AND_DISPATCH。回读合格后可进入 READY_FOR_DISPATCH，仍由 X17 另次实派，下一位作者编号 EXEC-83 可用，实际后台身份以届时绑定为准，不预派。后继作者 gpt-6.2-sol / max、独审和再下一轮设计各 gpt-6.2-astra / max，三席分开且仅限现有订阅。

实派作者先在自己的单独返回中逐段亲收第 31 条现行 16 项、MA 1.1-r10.359 共用全文及配套、Mne 局部，共 28 项，所有末段均须另次确认。随后在 X17 同一实际发布提交全文重取本 293 合同、222 裁定（含 I222 具名原文）、检查点。两项实读均完成且末段已确认，**下一次单独操作由该作者亲取首次 G00**，留真实实例、时间、命令与返回。保留 217 的实际先后，不补造。恢复或压缩先仅核本人进度、最后完整返回、实际断点和最新后决，独立返回后续办。

G00 核四个实际 ref 和 commit 对象。refs/heads/agent/MYOS2-LEAD-002 与对应远端跟踪是主线，refs/heads/claude/dazzling-cori-q0dnyt 与对应远端跟踪是执行线。223 执行唯一父 bff88e261b48，未来 lead 取 222 裁定实发提交。固定 refs/remotes/origin/time 为 a039d9803ade，direct refs/remotes/origin/master 为 265f8a5a04cd，历史 refs/heads/master 为 e8e60cd19540。不得用包含相同 Blob 的分支代替完整提交身份。设计时 lead/exec/time/direct master 非树项 2055/2662/1107/1256。预期同轮 lead 新增三件至 2058，须按未来实发树另核。223 六件如完成，原 exec 2662 项逐项冻结，新增六件至 2668。

作者首次 G00 核工作树、结果目录、单写锁、在途人及原两个 PR。PR16 为主线至 master、开放非草稿，PR17 为执行线至 master、开放草稿。222 执行回读时两 PR base 元数据 de3bb1df906a。当时 PR16 issue/行评/reviews 为 59/0/1，PR17 为 446/0/30。未来须从当时现场重取正文、issue、reviews、行评并逐路翻页至空，读回原评论，不沿用旧分页。222 执行回读基线 661 个唯一正项、1444 个零命中项。本轮新发正项仅用 222 实际裁定、前项签闭、R222 退回和 223 TASK_RELEASE。原 222 任务及 EXEC-82 交付回执不重复发。223 的指派、作者交付、独审裁定、五批停点、R222-01 或 D00-222 结清均须依据未来实际事件。

发表操作和异常依 63 号原规，重试前先核原回执及是否已写入，依 Retry-After 和实际返回办理。执行提交后，X17 与被指派作者分别取不同 G04，亲核原稿/提交、唯一父、旧树、活动与固定 Contents、API Blob、PR 历史和唯一作者回执。编码 none 取同一 ref 的原始字节。作者亲签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING，当时主线验收 PENDING。由另一具名独审重算全部实物与 R222-01，分别签技术结论、正式结论和 D00。后续设计与该独审、执行分席。本人此次只冻结 293 原稿。

## 可重开附录

### 第 222 批的 184 个原签

行号是原 I222 的物理行。以下保留六列原值及另算的含 LF 原行指纹。原行中的 D221、D222、I221、AD221 指原签使用的件，短别名 OD174…D221 可用下一表的版本和路径重取。I222 的实际外层行由发表后查唯一原文嵌入得出。

| I222 行 | 限定 ID | 本席签词（原） | 旧词或归属（原） | I221 / AD221（原） | D222 或本审（原） | 技术初门或文档原笔（原） | 原行短摘要 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 319 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 283 / 373 | 98 | D221 L45–45，3036df1da42e | 9859df7b920e |
| 320 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 284 / 374 | 99 | D221 L46–46，5430c1d78062 | 1ed645bfcf2a |
| 321 | CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 285 / 375 | 100 | D221 L47–47，00d43b12d131 | d50d658c8cb0 |
| 322 | CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 286 / 376 | 101 | D221 L48–48，91c0e369201c | 16e1ef4ff94d |
| 323 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 287 / 377 | 102 | D221 L49–49，ce6186972506 | 8582075f84f1 |
| 324 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 288 / 378 | 103 | D221 L50–50，d9c85a7c0a85 | 4052b2e4efeb |
| 325 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 289 / 379 | 104 | D221 L51–51，1dd47ff6fee3 | df3389cf5871 |
| 326 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 290 / 380 | 105 | D221 L52–52，db991883e279 | 15068bf50abb |
| 327 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 291 / 381 | 106 | D221 L53–53，c7e3a6c41bb0 | 52dcdb3cda3d |
| 328 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 292 / 382 | 107 | D221 L54–54，bab4800fe7e2 | caf209b03fab |
| 329 | CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 293 / 383 | 108 | D221 L55–55，3710c749b98a | bd0571c6bd2f |
| 330 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 294 / 384 | 109 | D221 L56–56，5405c402af34 | c973cf30704f |
| 331 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 295 / 385 | 110 | D221 L57–57，5163d74a0f65 | 4b206ed1d47a |
| 332 | CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 296 / 386 | 111 | D221 L58–58，5211dc6de831 | 94675fd31d73 |
| 333 | CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 297 / 387 | 112 | D221 L59–59，b23e6ce6ded5 | 38f16a6a1948 |
| 334 | CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 298 / 388 | 113 | D221 L60–60，75a863afdce5 | 3572c8bd92ac |
| 335 | CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 299 / 389 | 114 | D221 L61–61，e091f60ec6fa | b068a8eb421b |
| 336 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 300 / 390 | 115 | D221 L62–62，5a275e91f6bc | fe53f2ef30f1 |
| 337 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 301 / 391 | 116 | D221 L63–63，e91cab9d9bf6 | 3010d3712ee5 |
| 338 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 302 / 392 | 117 | D221 L64–64，d8a0619c62ea | 06cd911ec005 |
| 339 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 303 / 393 | 118 | D221 L65–65，ffced599aeef | edec2f2c40e8 |
| 340 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 304 / 394 | 119 | D221 L66–66，240075ddd24e | e269b2c89b1a |
| 341 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 305 / 395 | 120 | D221 L67–67，322a588ac0f2 | b7ccf28d6cef |
| 342 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 306 / 396 | 121 | D221 L68–68，822c2ed1beff | 3800da2cdf55 |
| 343 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 307 / 397 | 122 | D221 L69–69，ef93fce3ada1 | 8f2fce37907e |
| 344 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 308 / 398 | 123 | D221 L70–70，6b48d13f9fbe | bcecebb1ca62 |
| 345 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 309 / 399 | 124 | D221 L71–71，c663c0c91dfc | 848507930719 |
| 346 | CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 310 / 400 | 125 | D221 L72–72，b59bc73db016 | 3b2796511256 |
| 347 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 311 / 401 | 126 | D221 L73–73，32c46b54975a | 5564c3a2ac75 |
| 348 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 312 / 402 | 127 | D221 L74–74，9221c0ca9fed | 2dbe87f5937c |
| 349 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 313 / 403 | 128 | D221 L75–75，142010a18076 | 7e045e8ad80d |
| 350 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 314 / 404 | 129 | D221 L76–76，e300bc94c4ec | 359e09005cff |
| 351 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 315 / 405 | 130 | D221 L77–77，d79650cd0012 | 7736776fcc1a |
| 352 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 316 / 406 | 131 | D221 L78–78，c73a8f09121c | 06f9ad127796 |
| 353 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 317 / 407 | 132 | D221 L79–79，6f24ba93c770 | ae552ab26d04 |
| 354 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 318 / 408 | 133 | D221 L80–80，8c08f69d8f6f | ce66aced76f1 |
| 355 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 319 / 409 | 134 | D221 L81–81，461bf070f3cf | b9863fdb1689 |
| 356 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 320 / 410 | 135 | D221 L82–82，9bc32ee88c4b | c1a3d9b39ba6 |
| 357 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 321 / 411 | 136 | D221 L83–83，0cf5a831601a | 0be5311fafb2 |
| 358 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 322 / 412 | 137 | D221 L84–84，89ac6dd93224 | bc7922cfcacd |
| 359 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 323 / 413 | 138 | D221 L85–85，8770bd89fab4 | f35d48b23351 |
| 360 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 324 / 414 | 139 | D221 L86–86，bd911c2a93a1 | 4958f734ba21 |
| 361 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 325 / 415 | 140 | D221 L87–87，c105fc9170e7 | c4e2e2093d0c |
| 362 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 326 / 416 | 141 | D221 L88–88，17b275895cc8 | 43cc2671da2b |
| 363 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 327 / 417 | 142 | D221 L89–89，553f7069bf54 | 5c365747820a |
| 364 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 328 / 418 | 143 | D221 L90–90，feea9ac6ad5a | ec4caeae6933 |
| 365 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 329 / 419 | 144 | D221 L91–91，359c9dd33c54 | bfab8e80f1f1 |
| 366 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 330 / 420 | 145 | D221 L92–92，d42e9d2a5206 | 019054216293 |
| 367 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 331 / 421 | 146 | D221 L93–93，67423c731ae9 | 9f9a3665fb6d |
| 368 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 332 / 422 | 147 | D221 L94–94，e2af652d18aa | fce7b4976db3 |
| 369 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 333 / 423 | 148 | D221 L95–95，93b572b8344b | 6b6e97ef327b |
| 370 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 334 / 424 | 149 | D221 L96–96，c67d3049c718 | c9e1c334e020 |
| 371 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 335 / 425 | 150 | D221 L97–97，32a091f9867a | 984f15157105 |
| 372 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 336 / 426 | 151 | D221 L98–98，fddff1b23e51 | 0e464705a37f |
| 373 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 337 / 427 | 152 | D221 L99–99，052ecc4e0d40 | 3115a635a18c |
| 374 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 338 / 428 | 153 | D221 L100–100，94db4e777ffd | 6d61fdce7a04 |
| 375 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 339 / 429 | 154 | D221 L101–101，a2362baee865 | 1c5726da7be2 |
| 376 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 340 / 430 | 155 | D221 L102–102，aa30aa83ab61 | b39062bdee84 |
| 377 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 341 / 431 | 156 | D221 L103–103，4a82f4b9c4c1 | 05ab037893ed |
| 378 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 342 / 432 | 157 | D221 L104–104，0edc49d1135b | 68158dda4166 |
| 379 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 343 / 433 | 158 | D221 L105–105，6c0f20ec0958 | 1c86752c0791 |
| 380 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 344 / 434 | 159 | D221 L106–106，381338977bb4 | e0f641e83082 |
| 381 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 345 / 435 | 160 | D221 L107–107，c9e45860efb8 | ca7d721f757c |
| 382 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 346 / 436 | 161 | D221 L108–108，2cdad7a65a7a | dc2dcd33cea5 |
| 383 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 347 / 437 | 162 | D221 L109–109，b78ad383b192 | ad04c7ba9f91 |
| 384 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 348 / 438 | 163 | D221 L110–110，a0756238ef25 | 9171a98c405a |
| 385 | CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 349 / 439 | 164 | D221 L111–111，5ee2c98862ce | 3c104ef1b3ec |
| 386 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 350 / 440 | 165 | D221 L112–112，45a17f1e7ffc | e73f11f3307f |
| 387 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 351 / 441 | 166 | D221 L113–113，4cc48947d594 | 100c8681e1d2 |
| 388 | CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 352 / 442 | 167 | OD174 L51–67 /evidence_boundaries/0，D222 L281 | f0530efb04a5 |
| 389 | CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 353 / 443 | 168 | OD174 L68–82 /evidence_boundaries/1，D222 L282 | d1ae15da9fbd |
| 390 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 354 / 444 | 169 | OD175 L527–546 /evidence_boundaries/0，D222 L283 | 95ea50766aa1 |
| 391 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 355 / 445 | 170 | OD175 L547–562 /evidence_boundaries/1，D222 L284 | ff77f43db9c9 |
| 392 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 356 / 446 | 171 | OD176 L474–493 /evidence_boundaries/0，D222 L285 | de7eedfc6364 |
| 393 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 357 / 447 | 172 | OD176 L494–508 /evidence_boundaries/1，D222 L286 | b470d24bdae3 |
| 394 | CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 358 / 448 | 173 | OD177 L841–875 /evidence_boundaries/0，D222 L287 | 19ba62dbcacb |
| 395 | CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 359 / 449 | 174 | OD177 L876–898 /evidence_boundaries/1，D222 L288 | 2594117c5485 |
| 396 | MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 360 / 450 | 175 | OD178 L472–506 /evidence_boundaries/0，D222 L289 | 4d730ca5e8bd |
| 397 | MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 361 / 451 | 176 | OD178 L507–540 /evidence_boundaries/1，D222 L290 | ad5c16c7c79e |
| 398 | MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 362 / 452 | 177 | OD178 L541–569 /evidence_boundaries/2，D222 L291 | 08c701c0a1a0 |
| 399 | MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 363 / 453 | 178 | OD178 L570–602 /evidence_boundaries/3，D222 L292 | c48cdf1bc4d0 |
| 400 | MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 364 / 454 | 179 | OD179 L733–773 /current_evidence_boundaries/0，D222 L293 | e6a7aa7e1019 |
| 401 | MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 365 / 455 | 180 | OD179 L774–814 /current_evidence_boundaries/1，D222 L294 | 61d249e994a8 |
| 402 | MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 366 / 456 | 181 | OD180 L507–545 /new_technical_items/0，D222 L295 | 5184891d137d |
| 403 | MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 367 / 457 | 182 | OD180 L546–568 /new_technical_items/1，D222 L296 | 97b4e8fe4c25 |
| 404 | MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 368 / 458 | 183 | OD181 L799–853 /new_technical_gaps/0，D222 L297 | d457b8bbf4a1 |
| 405 | MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 369 / 459 | 184 | OD181 L854–904 /new_technical_gaps/1，D222 L298 | 84d78525c66a |
| 406 | MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 370 / 460 | 185 | OD182 L777–793 /new_technical_gaps/0，D222 L299 | 54d47de1d917 |
| 407 | MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 371 / 461 | 186 | OD182 L794–809 /new_technical_gaps/1，D222 L300 | 8287ab77c2a0 |
| 408 | MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 372 / 462 | 187 | OD183 L736–754 /new_technical_gaps/0，D222 L301 | d068443583cb |
| 409 | MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 373 / 463 | 188 | OD183 L755–770 /new_technical_gaps/1，D222 L302 | 0fb5da8c540b |
| 410 | MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 374 / 464 | 189 | OD184 L1088–1098 /new_technical_gaps/0，D222 L303 | 36b2f1cb2a38 |
| 411 | MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 375 / 465 | 190 | OD184 L1099–1109 /new_technical_gaps/1，D222 L304 | e95cfe49f53d |
| 412 | MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 376 / 466 | 191 | OD184 L1110–1120 /new_technical_gaps/2，D222 L305 | 9634f5898272 |
| 413 | MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 377 / 467 | 192 | OD185 L1869–1892 /new_technical_gaps/0，D222 L306 | 16500f20a5e8 |
| 414 | MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 378 / 468 | 193 | OD185 L1893–1908 /new_technical_gaps/1，D222 L307 | 76a6ce361131 |
| 415 | MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 379 / 469 | 194 | OD186 L3733–3748 /new_technical_gaps/0，D222 L308 | 25b37b0aee55 |
| 416 | MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 380 / 470 | 195 | OD186 L3749–3764 /new_technical_gaps/1，D222 L309 | 0fa5ad1b8114 |
| 417 | MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 381 / 471 | 196 | OD186 L3765–3781 /new_technical_gaps/2，D222 L310 | 01b8958ca37a |
| 418 | MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 382 / 472 | 197 | OD187 L908–923 /new_technical_gaps/0，D222 L311 | efb9ec360f48 |
| 419 | MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 383 / 473 | 198 | OD187 L924–939 /new_technical_gaps/1，D222 L312 | 29d90eb13eb0 |
| 420 | MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 384 / 474 | 199 | OD188 L930–940 /new_technical_gaps/0，D222 L313 | 0291dc44c18a |
| 421 | MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 385 / 475 | 200 | OD188 L941–951 /new_technical_gaps/1，D222 L314 | 321b718054e9 |
| 422 | MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 386 / 476 | 201 | OD189 L2126–2160 /new_technical_gaps/0，D222 L315 | 3f1e07571099 |
| 423 | MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 387 / 477 | 202 | OD189 L2161–2189 /new_technical_gaps/1，D222 L316 | ea73671f57e2 |
| 424 | MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 388 / 478 | 203 | OD190 L913–928 /new_technical_gaps/0，D222 L317 | 4c2b2949ba30 |
| 425 | MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 389 / 479 | 204 | OD190 L929–943 /new_technical_gaps/1，D222 L318 | acfa753ee12d |
| 426 | MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 390 / 480 | 205 | OD191 L1920–1936 /new_technical_gaps/0，D222 L319 | 79f0121fc5b2 |
| 427 | MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 391 / 481 | 206 | OD191 L1937–1951 /new_technical_gaps/1，D222 L320 | 52f9f9bf1f77 |
| 428 | MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 392 / 482 | 207 | OD192 L3353–3399 /new_technical_gaps/0，D222 L321 | 4bec8cc67e1e |
| 429 | MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 393 / 483 | 208 | OD192 L3400–3434 /new_technical_gaps/1，D222 L322 | e447ec09bc5b |
| 430 | MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 394 / 484 | 209 | OD193 L266–266 /new_technical_gaps/0，D222 L323 | ccdbd884fa50 |
| 431 | MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 395 / 485 | 210 | OD194 L315–315 /new_technical_gaps/0，D222 L324 | dd04a5ecc0d7 |
| 432 | MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 396 / 486 | 211 | OD195 L233–233 /new_technical_gaps/0，D222 L325 | 0cfa1a6f70c2 |
| 433 | MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 397 / 487 | 212 | OD196 L175–175 /new_technical_gaps/0，D222 L326 | 01bbaf57fc94 |
| 434 | MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 398 / 488 | 213 | OD197 L252–252 /new_technical_gaps/0，D222 L327 | ab2f779faa85 |
| 435 | MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 399 / 489 | 214 | OD198 L418–418 /new_technical_gaps/0，D222 L328 | 745d5c841bf9 |
| 436 | MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 400 / 490 | 215 | OD199 L170–170 /new_technical_gaps/0，D222 L329 | 482485a3629b |
| 437 | MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 401 / 491 | 216 | OD200 L166–166 /new_technical_gaps/0，D222 L330 | dc06aaa0c64c |
| 438 | MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 402 / 492 | 217 | OD201 L174–174 /new_technical_gaps/0，D222 L331 | 84933670b93f |
| 439 | MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 403 / 493 | 218 | OD202 L148–148 /new_technical_gaps/0，D222 L332 | 2bdc78aa2898 |
| 440 | MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 404 / 494 | 219 | OD203 L152–152 /new_technical_gaps/0，D222 L333 | 8c81f7b720a6 |
| 441 | MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 405 / 495 | 220 | OD204 L158–158 /new_technical_gaps/0，D222 L334 | 418e6964176a |
| 442 | MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 406 / 496 | 221 | OD205 L167–167 /new_technical_gaps/0，D222 L335 | 2e8286932b83 |
| 443 | MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 407 / 497 | 222 | OD206 L683–683 /new_technical_gaps/0，D222 L336 | bb43c9c57975 |
| 444 | MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 408 / 498 | 223 | OD207 L1209–1328 /new_technical_gaps/0，D222 L337 | 437d7c6dbafe |
| 445 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 409 / 499 | 224 | D221 L171–171，3ee211b4aaf1 | a09bd238618c |
| 446 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 410 / 500 | 225 | D221 L172–172，291399c48c05 | 854710105814 |
| 447 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 411 / 501 | 226 | D221 L173–173，9823814d5278 | 5c17d107cf7d |
| 448 | MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 412 / 502 | 227 | OD208 L5841–5841 /history_records/129，D222 L338 | 2d21dfec6fec |
| 449 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 413 / 503 | 228 | D221 L175–175，62f8ef6dc286 | d7b86d6100d3 |
| 450 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 414 / 504 | 229 | D221 L176–176，f5d4b429d7d9 | b55c0dfa6326 |
| 451 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 415 / 505 | 230 | D221 L177–177，c4b8ee4e252c | fcdb37303f16 |
| 452 | MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 416 / 506 | 231 | OD209 L1210–1210 /new_technical_gaps/0，D222 L339 | 1a0bb15ba921 |
| 453 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 417 / 507 | 232 | D221 L179–179，59a639e8c301 | f4feb9c32a8e |
| 454 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 418 / 508 | 233 | D221 L180–180，07a83a0b678b | 4bffac56d430 |
| 455 | MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 419 / 509 | 234 | OD210 L187–187 /new_technical_gaps/0，D222 L340 | 98c5fa55356c |
| 456 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 420 / 510 | 235 | D221 L182–182，ec8d5f54e6b2 | 2880d7669d98 |
| 457 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 421 / 511 | 236 | D221 L183–183，a690bdde0fe6 | fde442a24c3f |
| 458 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 422 / 512 | 237 | D221 L184–184，14814ab263ce | 3df31a91bdd0 |
| 459 | MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 423 / 513 | 238 | OD211 L201–201 /new_technical_gap，D222 L341 | 7c51faa0541c |
| 460 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 424 / 514 | 239 | D221 L186–186，86dd6976a4d1 | 280294abcec9 |
| 461 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 425 / 515 | 240 | D221 L187–187，2a63c8c9ef45 | 8f3a4630918d |
| 462 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 426 / 516 | 241 | D221 L188–188，74c7799eb8d2 | 36adc40b5c2c |
| 463 | MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 427 / 517 | 242 | OD212 L505–505 /new_technical_gap，D222 L342 | 88b324539106 |
| 464 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 428 / 518 | 243 | D221 L190–190，b7e7762b098e | 6d8de989ce6a |
| 465 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 429 / 519 | 244 | D221 L191–191，ba49f621ab31 | b409019eb151 |
| 466 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 430 / 520 | 245 | D221 L192–192，72b52b9d392f | d2fe63fb42e1 |
| 467 | MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 431 / 521 | 246 | OD213 L1976–1976 /new_technical_gap，D222 L343 | bba4362a642e |
| 468 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 432 / 522 | 247 | D221 L194–194，5c0963c78f74 | 21b1f4ee8a05 |
| 469 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 433 / 523 | 248 | D221 L195–195，e9d839d5b3dc | 9a3f9cc72119 |
| 470 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 434 / 524 | 249 | D221 L196–196，b9357311a567 | 3689ca27d8c1 |
| 471 | MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 435 / 525 | 250 | OD214 L3200–3200 /new_technical_gap/gates，D222 L344 | c2a382b86934 |
| 472 | CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 436 / 526 | 251 | D221 L198–198，2b18242f7db5 | 34a6e0aba652 |
| 473 | CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 437 / 527 | 252 | D221 L199–199，dfcc82ca243e | 24442136414d |
| 474 | MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 438 / 528 | 253 | D215 L4917–4917 /new_technical_gap/gate，D222 L345 | bbb507550dec |
| 475 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 439 / 529 | 254 | D221 L201–201，418f834bb413 | d11f8862dde0 |
| 476 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 440 / 530 | 255 | D221 L202–202，ad238dcf3d4e | d874258d54d6 |
| 477 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 441 / 531 | 256 | D221 L203–203，5f07b58cf7bc | 4879ea771306 |
| 478 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 442 / 532 | 257 | D221 L204–204，b988305f2c11 | f4274822f9b7 |
| 479 | MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 443 / 533 | 258 | D216 L3735–3735 /new_technical_gap，D222 L346 | 8689b158c490 |
| 480 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 444 / 534 | 259 | D221 L206–206，8c9a5eb0698b | 9c426e6f9b26 |
| 481 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 445 / 535 | 260 | D221 L207–207，1a5694fdab64 | c316fd46ff1b |
| 482 | MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 446 / 536 | 261 | D217 L117–117 /new_technical_gap，D222 L347 | 3d89cef771b7 |
| 483 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 447 / 537 | 262 | D221 L209–209，7824a7739e39 | 891401a8dcef |
| 484 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 448 / 538 | 263 | D221 L210–210，7aca2e8f57a8 | a5d0bcfd2275 |
| 485 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 449 / 539 | 264 | D221 L211–211，50ff7c4f1986 | fbca661c6c23 |
| 486 | MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 450 / 540 | 265 | D218 L461–461 /new_technical_gap，D222 L348 | b8320bc4198e |
| 487 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 451 / 541 | 266 | D221 L213–213，22dda6e51687 | 44e203c34ad4 |
| 488 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 452 / 542 | 267 | D221 L214–214，6af16a33afdc | 4b2a1ade5f29 |
| 489 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 453 / 543 | 268 | D221 L215–215，91f67896251c | 6db224b50c9a |
| 490 | MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 454 / 544 | 269 | D219 L469–469 /new_technical_gap，D222 L349 | 46c736a5f788 |
| 491 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 455 / 545 | 270 | D221 L217–217，108854eafdf6 | 58758a9ab555 |
| 492 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 456 / 546 | 271 | D221 L218–218，a0c37f2d2f32 | 0c8b8ef3c538 |
| 493 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 457 / 547 | 272 | D221 L219–219，6d230592a8ca | 0e9533056390 |
| 494 | MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 458 / 548 | 273 | D220 L118–118 /new_technical_gap，D222 L350 | 1f973cfc707c |
| 495 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 本次签闭 | 459 / 549 | 274 | D221 L221–221，6e9138a8c480 | c5921fdae9b9 |
| 496 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 本次签闭 | 460 / 550 | 275 | D221 L222–222，3619ddc378b9 | d250ed3663a2 |
| 497 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 本次签闭 | 461 / 551 | 276 | D221 L223–223，4fcefb966a81 | 6d18dc666e89 |
| 498 | MyOS2:221:U221-01 | 维持技术待证 | 本批新增技术待证 | 462 / 552 | 277 | D221 L302–302 /new_technical_gap，D222 L351 | ef18012a4a07 |
| 499 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 本次签闭 | 本批新增开放文档 | 463 / 553 | 278 | 本审 R221-01 的双图分层改述及六组转录 | 8a6dc84ebc44 |
| 500 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 本次签闭 | 本批新增开放文档 | 464 / 554 | 279 | 本审 R221-02 的原时标及六笔覆盖凭据 | 5d2012f633a2 |
| 501 | MyOS2:222:U222-01 | 本批新增技术待证 | 本批作者首登 | — | 367 | D222 /new_technical_gap，L361–366 六见证 | d03c22509c9b |
| 502 | CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 本批新增开放文档 | 本席首登 | — | 本审 | C3 的 actual_source_lines 混入 P L143–145，见本审具体原行 | 25ae6138eb79 |

### 72 个技术门的首次登记

给定首登文件别名和原键，在下一表的固定提交打开原文件，可直取原值。“D222 行”为 222 作者对原门的索引，U222 指本次首次登记。I222 行可反向找到原签。兄弟数指所列可逆同级静态样本。

| 完整限定 ID | I222 行 | 首登文件 | 原键 | 物理行 | 原窗短摘要 | D222 行 | 兄弟数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 388 | OD174 | `/evidence_boundaries/0` | 51–67 | 56456540ca82 | 281 | 0 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 389 | OD174 | `/evidence_boundaries/1` | 68–82 | 4777fd42503f | 282 | 0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 390 | OD175 | `/evidence_boundaries/0` | 527–546 | f9ae19f9c959 | 283 | 0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 391 | OD175 | `/evidence_boundaries/1` | 547–562 | c29f337548a2 | 284 | 0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 392 | OD176 | `/evidence_boundaries/0` | 474–493 | 81d43d608ab2 | 285 | 0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 393 | OD176 | `/evidence_boundaries/1` | 494–508 | 3cbbccd83692 | 286 | 0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 394 | OD177 | `/evidence_boundaries/0` | 841–875 | 1adf4dc58399 | 287 | 0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 395 | OD177 | `/evidence_boundaries/1` | 876–898 | 9202cfcf5af9 | 288 | 0 |
| MyOS2:178:U178-01 | 396 | OD178 | `/evidence_boundaries/0` | 472–506 | 588cf47ee207 | 289 | 0 |
| MyOS2:178:U178-02 | 397 | OD178 | `/evidence_boundaries/1` | 507–540 | a8b895ad6c59 | 290 | 0 |
| MyOS2:178:U178-03 | 398 | OD178 | `/evidence_boundaries/2` | 541–569 | 8cabcfcb68b4 | 291 | 0 |
| MyOS2:178:U178-04 | 399 | OD178 | `/evidence_boundaries/3` | 570–602 | 8660d3953c3f | 292 | 0 |
| MyOS2:179:U179-01 | 400 | OD179 | `/current_evidence_boundaries/0` | 733–773 | b693c5f7f138 | 293 | 0 |
| MyOS2:179:U179-02 | 401 | OD179 | `/current_evidence_boundaries/1` | 774–814 | 731c3e534b2f | 294 | 0 |
| MyOS2:180:U180-01 | 402 | OD180 | `/new_technical_items/0` | 507–545 | 697552d90a76 | 295 | 0 |
| MyOS2:180:U180-02 | 403 | OD180 | `/new_technical_items/1` | 546–568 | 26e503ca2de4 | 296 | 0 |
| MyOS2:181:U181-01 | 404 | OD181 | `/new_technical_gaps/0` | 799–853 | 1ec50249dd4a | 297 | 0 |
| MyOS2:181:U181-02 | 405 | OD181 | `/new_technical_gaps/1` | 854–904 | 589d566503fe | 298 | 0 |
| MyOS2:182:U182-01 | 406 | OD182 | `/new_technical_gaps/0` | 777–793 | 2b2c5cde6d76 | 299 | 0 |
| MyOS2:182:U182-02 | 407 | OD182 | `/new_technical_gaps/1` | 794–809 | 111b38787c92 | 300 | 0 |
| MyOS2:183:U183-01 | 408 | OD183 | `/new_technical_gaps/0` | 736–754 | 416366a97e86 | 301 | 0 |
| MyOS2:183:U183-02 | 409 | OD183 | `/new_technical_gaps/1` | 755–770 | f4db8f7a5d4a | 302 | 0 |
| MyOS2:184:U184-01 | 410 | OD184 | `/new_technical_gaps/0` | 1088–1098 | f067e1e05d03 | 303 | 0 |
| MyOS2:184:U184-02 | 411 | OD184 | `/new_technical_gaps/1` | 1099–1109 | ecd7329838b4 | 304 | 0 |
| MyOS2:184:U184-03 | 412 | OD184 | `/new_technical_gaps/2` | 1110–1120 | 7955c3a7a7f2 | 305 | 0 |
| MyOS2:185:U185-01 | 413 | OD185 | `/new_technical_gaps/0` | 1869–1892 | bcd81c7cf655 | 306 | 0 |
| MyOS2:185:U185-02 | 414 | OD185 | `/new_technical_gaps/1` | 1893–1908 | 3e5c74b88cf8 | 307 | 0 |
| MyOS2:186:U186-01 | 415 | OD186 | `/new_technical_gaps/0` | 3733–3748 | 559cc037ee23 | 308 | 0 |
| MyOS2:186:U186-02 | 416 | OD186 | `/new_technical_gaps/1` | 3749–3764 | 742018361e7a | 309 | 0 |
| MyOS2:186:U186-03 | 417 | OD186 | `/new_technical_gaps/2` | 3765–3781 | deff99067b86 | 310 | 0 |
| MyOS2:187:U187-01 | 418 | OD187 | `/new_technical_gaps/0` | 908–923 | 171c4102cb71 | 311 | 0 |
| MyOS2:187:U187-02 | 419 | OD187 | `/new_technical_gaps/1` | 924–939 | 7017848c1caf | 312 | 0 |
| MyOS2:188:U188-01 | 420 | OD188 | `/new_technical_gaps/0` | 930–940 | 61798bf7a2ff | 313 | 0 |
| MyOS2:188:U188-02 | 421 | OD188 | `/new_technical_gaps/1` | 941–951 | 52a8c694e7f2 | 314 | 0 |
| MyOS2:189:U189-01 | 422 | OD189 | `/new_technical_gaps/0` | 2126–2160 | 7d91989865cc | 315 | 0 |
| MyOS2:189:U189-02 | 423 | OD189 | `/new_technical_gaps/1` | 2161–2189 | 1bdccdb849c3 | 316 | 0 |
| MyOS2:190:U190-01 | 424 | OD190 | `/new_technical_gaps/0` | 913–928 | cf4b5504dec9 | 317 | 0 |
| MyOS2:190:U190-02 | 425 | OD190 | `/new_technical_gaps/1` | 929–943 | e1e5e305c849 | 318 | 0 |
| MyOS2:191:U191-01 | 426 | OD191 | `/new_technical_gaps/0` | 1920–1936 | b6d773508bb7 | 319 | 0 |
| MyOS2:191:U191-02 | 427 | OD191 | `/new_technical_gaps/1` | 1937–1951 | a0a4c1a9adc5 | 320 | 0 |
| MyOS2:192:U192-01 | 428 | OD192 | `/new_technical_gaps/0` | 3353–3399 | 61ecd11e0dca | 321 | 0 |
| MyOS2:192:U192-02 | 429 | OD192 | `/new_technical_gaps/1` | 3400–3434 | e9505acc85e7 | 322 | 0 |
| MyOS2:193:U193-01 | 430 | OD193 | `/new_technical_gaps/0` | 266–266 | a9a5c78a2bc6 | 323 | 0 |
| MyOS2:194:U194-01 | 431 | OD194 | `/new_technical_gaps/0` | 315–315 | 68bcd3d05fbc | 324 | 0 |
| MyOS2:195:U195-01 | 432 | OD195 | `/new_technical_gaps/0` | 233–233 | 3ac724bd08d8 | 325 | 0 |
| MyOS2:196:U196-01 | 433 | OD196 | `/new_technical_gaps/0` | 175–175 | 93e9c6b2e554 | 326 | 0 |
| MyOS2:197:U197-01 | 434 | OD197 | `/new_technical_gaps/0` | 252–252 | 44a31fb5f001 | 327 | 0 |
| MyOS2:198:U198-01 | 435 | OD198 | `/new_technical_gaps/0` | 418–418 | 9850985475bc | 328 | 0 |
| MyOS2:199:U199-01 | 436 | OD199 | `/new_technical_gaps/0` | 170–170 | 48c16976fc83 | 329 | 0 |
| MyOS2:200:U200-01 | 437 | OD200 | `/new_technical_gaps/0` | 166–166 | cbcc3514c58f | 330 | 0 |
| MyOS2:201:U201-01 | 438 | OD201 | `/new_technical_gaps/0` | 174–174 | c6c452515dd3 | 331 | 0 |
| MyOS2:202:U202-01 | 439 | OD202 | `/new_technical_gaps/0` | 148–148 | 871cf9a129ed | 332 | 0 |
| MyOS2:203:U203-01 | 440 | OD203 | `/new_technical_gaps/0` | 152–152 | e3c29607255d | 333 | 0 |
| MyOS2:204:U204-01 | 441 | OD204 | `/new_technical_gaps/0` | 158–158 | 84abf0e32ef0 | 334 | 0 |
| MyOS2:205:U205-01 | 442 | OD205 | `/new_technical_gaps/0` | 167–167 | e8652db29612 | 335 | 0 |
| MyOS2:206:U206-01 | 443 | OD206 | `/new_technical_gaps/0` | 683–683 | 7e915d0869d8 | 336 | 0 |
| MyOS2:207:U207-01 | 444 | OD207 | `/new_technical_gaps/0` | 1209–1328 | 8ed20b9ab9c6 | 337 | 0 |
| MyOS2:208:U208-01 | 448 | OD208 | `/history_records/129` | 5841–5841 | dfd7258f4f33 | 338 | 0 |
| MyOS2:209:U209-01 | 452 | OD209 | `/new_technical_gaps/0` | 1210–1210 | 3e8e152ad43e | 339 | 0 |
| MyOS2:210:U210-01 | 455 | OD210 | `/new_technical_gaps/0` | 187–187 | dc942d988a7c | 340 | 0 |
| MyOS2:211:U211-01 | 459 | OD211 | `/new_technical_gap` | 201–201 | 21e8c5561356 | 341 | 0 |
| MyOS2:212:U212-01 | 463 | OD212 | `/new_technical_gap` | 505–505 | 619b032fd771 | 342 | 0 |
| MyOS2:213:U213-01 | 467 | OD213 | `/new_technical_gap` | 1976–1976 | 3bf4e4068767 | 343 | 0 |
| MyOS2:214:U214-01 | 471 | OD214 | `/new_technical_gap/gates` | 3200–3200 | 7c7ff8eb5892 | 344 | 12 |
| MyOS2:215:U215-01 | 474 | D215 | `/new_technical_gap/gate` | 4917–4917 | 694ff0864d25 | 345 | 12 |
| MyOS2:216:U216-01 | 479 | D216 | `/new_technical_gap` | 3735–3735 | f5251389869a | 346 | 28 |
| MyOS2:217:U217-01 | 482 | D217 | `/new_technical_gap` | 117–117 | 7bfa733e546e | 347 | 6 |
| MyOS2:218:U218-01 | 486 | D218 | `/new_technical_gap` | 461–461 | 4f0134a95f8c | 348 | 6 |
| MyOS2:219:U219-01 | 490 | D219 | `/new_technical_gap` | 469–469 | c4fbd28055fc | 349 | 6 |
| MyOS2:220:U220-01 | 494 | D220 | `/new_technical_gap` | 118–118 | 1f37f2fb67bd | 350 | 6 |
| MyOS2:221:U221-01 | 498 | D221 | `/new_technical_gap` | 302–302 | f2f9f8742b97 | 351 | 6 |
| MyOS2:222:U222-01 | 501 | D222 | `/new_technical_gap` | 367–367 | 83d85f2133a7 | 367 | 6 |

### 49 个首登文件的原件身份

每项回到原文件中实际署名字段。D222 的第 49 项用本批头部和 L367、368。旧件原无单列首登人、UUID、精确时点或选体之处按原状保留。每一行给出整件 B/LF/TAB、Git Blob 和 SHA-256 短指纹。

| 别名 | 首次登记版本与路径 | B/LF/TAB · Blob · SHA-256 | 签名字段定位 |
| --- | --- | --- | --- |
| OD174 | `b1399c949365` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | 3411/84/0 · c81b9a45724b · 398b6196d06c | D222 L49 |
| OD175 | `3221fd6694e9` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | 19412/562/0 · a66a6c581707 · 5ecce74e398f | D222 L50 |
| OD176 | `bebc77514916` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | 16324/511/0 · 77c1375c5c4a · 28dcd06f772c | D222 L51 |
| OD177 | `b96fa017a84c` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | 25375/901/0 · 49c4f06742a6 · f79eb0bea32a | D222 L52 |
| OD178 | `44222d7c168a` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | 27938/952/0 · c55110b0bba0 · e3422e41eb11 | D222 L53 |
| OD179 | `6ffe327fdab7` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 27675/833/0 · 0366cee79d7c · 1aa7483a310e | D222 L54 |
| OD180 | `341c0ed276d6` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | 16136/568/0 · 441fb44a45b7 · f493b3e6e9e5 | D222 L55 |
| OD181 | `f604678d9ef1` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | 31409/904/0 · 3dc3a8a1770b · aa103613d1de | D222 L56 |
| OD182 | `792c5000c8c5` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | 33042/821/0 · e4507e5d6c53 · cc9d65f15dd7 | D222 L57 |
| OD183 | `e6afac9fce0a` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | 35447/783/0 · e9a32ec83af6 · f90cf6343285 | D222 L58 |
| OD184 | `2c5f2b3a0c4c` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | 47082/1135/0 · 54639bb4ce70 · ecb6348da76a | D222 L59 |
| OD185 | `3e453ef865ee` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | 62106/1921/0 · b0868cf01fcd · ac18921c7d91 | D222 L60 |
| OD186 | `a920ec4d1014` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | 113657/3794/0 · 56094b21993c · f10fc78cfaee | D222 L61 |
| OD187 | `c7ec472fb901` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | 43125/951/0 · 9e1ff679245e · ccc0bdf06a36 | D222 L62 |
| OD188 | `40460128d004` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | 45338/955/0 · a7234c53395b · 40c213b784e2 | D222 L63 |
| OD189 | `e8a607809191` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | 81932/2201/0 · cbf9e9cb4833 · 9a332a0f31e3 | D222 L64 |
| OD190 | `06c13a4e7176` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | 82973/945/0 · d96df92b3c61 · 4c0e6b702b99 | D222 L65 |
| OD191 | `bca848e9ff22` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | 111371/1953/0 · d4d815625f1d · e15fc8599a69 | D222 L66 |
| OD192 | `5d728b2a17cd` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | 156313/3443/0 · 58841c9fb573 · b01ced01cebc | D222 L67 |
| OD193 | `6d5a42f56122` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | 82024/266/0 · f88a0a4333ba · 63c4238d7a8d | D222 L68 |
| OD194 | `1c334a46913b` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | 72021/315/0 · f7244bcd63b3 · e1bf4828b866 | D222 L69 |
| OD195 | `5609a30d6b6b` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | 95214/233/0 · cf9118a9a75f · 920039973601 | D222 L70 |
| OD196 | `c1f4a50dcee0` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 68588/175/0 · 6a73a3eb70f8 · b2bebf2b1a83 | D222 L71 |
| OD197 | `cc6afad68774` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | 132481/252/0 · 76c29ce79ada · 0a54c8e9ff91 | D222 L72 |
| OD198 | `b726e21576be` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | 100922/418/0 · 2e987252e037 · fea5f53d413e | D222 L73 |
| OD199 | `e0e958f2f59d` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | 148153/170/0 · 7ec8b1f35322 · 638b82133d74 | D222 L74 |
| OD200 | `1e3cea1b4afd` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | 67022/166/0 · beebd5fe6c80 · 6668aecdfb02 | D222 L75 |
| OD201 | `98129d5da5ed` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | 55956/174/0 · 3275c3664b30 · 54578677248f | D222 L76 |
| OD202 | `477102a8ac40` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | 78317/149/0 · 92c677039d6b · 2c80d3477f0d | D222 L77 |
| OD203 | `a057d8d960e4` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | 124323/152/0 · c5be26050255 · 24636fd04f4a | D222 L78 |
| OD204 | `37f4f7283f87` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 121409/159/0 · 0c80e8b70623 · 0ac02c128bf1 | D222 L79 |
| OD205 | `8a36a195b4bd` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 198741/167/0 · 5c86e7df9055 · 617f39ab4f3c | D222 L80 |
| OD206 | `f0a53e9be8cc` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 405453/692/0 · 82d096df3a93 · 18777c307309 | D222 L81 |
| OD207 | `b95a7b943914` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 588021/1328/0 · 52d13a9cc2a1 · 1e38ed4e0226 | D222 L82 |
| OD208 | `00c3e397cfe8` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | 364172/5850/0 · b57b7087955b · dda1739f0f24 | D222 L83 |
| OD209 | `c1aa06f3db5c` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | 519924/1210/0 · 688599f4a9fc · 8272de7c57d6 | D222 L84 |
| OD210 | `70ec23a6e021` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | 834185/187/0 · e92eca9bbbae · 88d0507a6ab3 | D222 L85 |
| OD211 | `65bdd0f9361d` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | 919946/201/0 · d9c39d4bd39f · 7614e8786fd1 | D222 L86 |
| OD212 | `3c125777367a` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | 789007/505/0 · 929aa725b8da · 94b0e5417ead | D222 L87 |
| OD213 | `ec37b2660cd3` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | 586728/1976/0 · 9353dd80a875 · f3fd0791c6dc | D222 L88 |
| OD214 | `ab5082b86f47` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | 922839/3213/0 · 44c196272970 · 11a17f1313d4 | D222 L89 |
| D215 | `db74f81d30f9` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | 1721828/4930/0 · a7db623e07f0 · 57a495c5ff25 | D222 L90 |
| D216 | `d4b4805b5cd6` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | 2152991/3771/0 · cbb2c3667c7d · 72272935a77f | D222 L91 |
| D217 | `aac6ed240413` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | 514834/127/0 · 522770f17858 · c3314f23ade2 | D222 L92 |
| D218 | `de0a3519c60a` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | 392099/462/0 · 34dcb3a025d1 · 97c844b52a87 | D222 L93 |
| D219 | `10f03c00a907` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 230627/469/0 · 299336a5d1dc · 5a34a8435425 | D222 L94 |
| D220 | `b66fb134d84a` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | 172681/118/0 · 43586e51f037 · 94222f59b7f4 | D222 L95 |
| D221 | `9810123f7254` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 563231/303/0 · 1e92fd7efea2 · d35909090da6 | D222 L96 |
| D222 | `bff88e261b48` · agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | 866918/369/0 · 6162a2c185ce · 0bf61f3694bb | D222 L7–17、367–369 |

### 本合同直接来源和消费行

各行指固定原字节。B/LF/TAB 计行尾，摘要取 SHA-256 前 12 位，Git Blob 单独计。旧图原别名重映射见 R222-01 小节。只使用与问题有关的行，宽窗内每个分支的实际适用性在成品逐案确认。

| 代号 | 路径 | 版本 | 全件 B/LF/TAB · Blob · SHA-256 |
| --- | --- | --- | --- |
| S | mykernel/lock_IPC/signal/signal.c | a039d9803ade | 32872/1235/1698 · 252357bc7a70 · c948a602168c |
| H | mykernel/lock_IPC/signal/signal.h | a039d9803ade | 12523/593/1255 · 09a5f6ad3c48 · a1ae5836c6c7 |
| SM | mykernel/lock_IPC/signal/signal_macro.h | a039d9803ade | 7712/206/771 · 2465e96c2db6 · e4875b161d7f |
| U | mykernel/include/uapi/asm-generic/signal.h | a039d9803ade | 1411/68/132 · c7b7ef8cc387 · b23e9d472110 |
| W64 | mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h | a039d9803ade | 350/15/10 · 4870cf573ea1 · 4c87313357df |
| WG | mykernel/include/uapi/asm-generic/bitsperlong.h | a039d9803ade | 584/16/12 · 37add8b79b1a · 6bed3b07e4d2 |
| FA | mykernel/arch/x86_64/insns/bitops_arch.h | a039d9803ade | 12416/492/1635 · 87ae81db82d1 · 40b7d0f4a43e |
| FAU | mykernel/arch/x86_64/insns/bitops_arch.c | a039d9803ade | 59/1/0 · 612d721977ef · a1046231a260 |
| ST | mykernel/lock_IPC/signal/signal_types.h | a039d9803ade | 6688/246/503 · e715cf681555 · e4ef9574f0c4 |
| TT | mykernel/sched/task/task_types.h | a039d9803ade | 20618/759/1359 · 87518a05fa49 · 4ebd33f2c690 |
| PID | mykernel/sched/task/pid_const.h | a039d9803ade | 1691/56/81 · 5be8a2042d12 · 7ae6537ef515 |
| TY | mykernel/include/linux/kernel/types.h | a039d9803ade | 6524/240/521 · ef531baa8317 · 455ddf978d1c |
| Q09 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/user-return-signal.md | bff88e261b48 | 120901/743/105 · 5885d136414a · a8383b4f2d77 |
| A09 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/facts-and-boundaries.yaml | bff88e261b48 | 294661/8229/0 · 30fbb6511c76 · 59f31084d903 |
| C157 | agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md | 2fd93f4a9be7 | 31790/259/0 · 6ac0c5e593ab · 722128ec7f58 |
| C292 | agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md | 2fd93f4a9be7 | 90401/484/0 · 07697a8febaa · 2cc0622c606f |
| AD221 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md | 2fd93f4a9be7 | 80930/562/0 · 263cbabaad1c · e645cd2bb246 |
| K221 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-folio-extent-geometry221-reviewed-pci-function-coordinates222.md | 2fd93f4a9be7 | 12280/181/0 · c62632b95ffb · b0395a1f3045 |
| PRO | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 2fd93f4a9be7 | 10239/117/0 · ebb0e304cf48 · 3a38f239f4a8 |
| CM | agent-workspace/conventions.md | 265f8a5a04cd | 6041/63/0 · ca21465d1319 · 78cf52c177ed |
| TF | mykernel/scripts/options_flags.cmake | a039d9803ade | 2658/84/87 · 6019436417ad · 67d64e8ae02f |
| TP | mykernel/debug/panic.c | a039d9803ade | 6472/213/210 · 2e9d5b195559 · 08104a5fa836 |
| MF | mykernel/scripts/options_flags.cmake | 265f8a5a04cd | 2658/84/87 · 6019436417ad · 67d64e8ae02f |
| MP | mykernel/debug/panic.c | 265f8a5a04cd | 6472/213/210 · 2e9d5b195559 · 08104a5fa836 |
| HF | mykernel/scripts/options_flags.cmake | e8e60cd19540 | 2546/78/83 · 69f129d529fe · fb42dce04a4a |
| HP | mykernel/debug/panic.c | e8e60cd19540 | 6476/213/210 · a66882bf491d · 45f2862ffa29 |
| PH | mykernel/arch/x86_64/myos/MineOS_PCI.h | a039d9803ade | 1703/77/99 · 2196214e9d7c · 018d336147b5 |
| PS | mykernel/arch/x86_64/myos/MineOS_PCI.c | a039d9803ade | 8235/224/299 · 94adb94f7e6f · db477a34d249 |
| PN | mykernel/drivers/pci/probe.c | a039d9803ade | 8664/301/389 · e808a2e9aa98 · 95278ad0ab1f |
| KF | mykernel/include/linux/kernel/kernel.h | a039d9803ade | 17837/509/801 · 427f61c87a95 · 39a5d0d62d98 |
| PV | mykernel/lib/printf/vsprintf.c | a039d9803ade | 92585/3612/4950 · 7a3786ed49c0 · 606edffe22ef |
| HX | mykernel/lib/digit/hexdump.c | a039d9803ade | 8661/295/291 · 44e5a2adf92a · fa603e5ca8fd |
| M | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md | bff88e261b48 | 62892/106/0 · 012203e8b80a · e2b979c17322 |
| T | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md | bff88e261b48 | 66424/121/0 · d6e8602050a0 · 0af89f58e774 |
| A | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml | bff88e261b48 | 145214/127/0 · 642f76e88940 · f235588adbd2 |
| B | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot | bff88e261b48 | 165296/151/0 · fe7ea4bbb351 · 7b4f37855df5 |
| D | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | bff88e261b48 | 866918/369/0 · 6162a2c185ce · 0bf61f3694bb |
| E | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md | bff88e261b48 | 168198/225/15 · 032353405d6c · 67d388a6f604 |
| AD216 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | fb4ade2a42e6 | 42797/477/0 · 5d0b2f18055f · 4a9b0044ed38 |
| AD217 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 9f65da6ac127 | 45670/470/0 · 9121304edeb8 · da68b0cb4214 |
| AD218 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md | 4efb1ded810c | 46482/496/0 · 436d056b89aa · b7edced5fecf |
| AD219 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md | 4b8a76aaa23b | 51617/432/0 · f2c41e3637b9 · a7a79ac7fb59 |
| AD220 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md | 0de5284423b3 | 60123/557/0 · 64be0b268f72 · 8367dae23244 |

| 固定物理行 | 本件用途 | B/LF/TAB | 含行尾摘要 |
| --- | --- | --- | --- |
| [S L75–80](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L75-L80) | 独立布尔参照的形参与选择 | 134/6/3 | 61a618c50633 |
| [S L92–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L92-L99) | 一字可用性 | 187/8/9 | 7427bb947320 |
| [S L114–116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L114-L116) | 六个偏好成员 | 144/3/5 | f74f7d7839c0 |
| [S L118–125](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L125) | 选择器参数、指针、初始零 | 136/8/4 | 843d2b3db5ab |
| [S L130–136](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L130-L136) | 首字过滤及最低位编号 | 117/7/12 | b441641764c5 |
| [S L138–162](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L138-L162) | 多字候选和本题 case 1 | 329/25/43 | 64bd2a25f7e9 |
| [S L211–219](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L211-L219) | 内层整型返回、收集调用边界 | 239/9/7 | 69a2dcfe0405 |
| [S L227–241](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L227-L241) | 外层类型写和两次候选调用 | 456/15/19 | abdf260093c6 |
| [S L303–305](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L303-L305) | 外层整型返回 | 27/3/1 | 93683ad25878 |
| [H L13–15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L13-L15) | 声明分支 | 29/3/3 | 8da47d0274a2 |
| [H L47–57](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L47-L57) | 声明签名 | 217/11/18 | 99f1e4536837 |
| [H L70–75](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L70-L75) | 初始化器声明 | 159/6/10 | 16274a3cfa14 |
| [H L132–133](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L132-L133) | 定义条件 | 45/2/1 | 05f4cc172ca2 |
| [H L245–253](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L245-L253) | 插入正编号 | 221/9/25 | d99435da3adb |
| [H L255–263](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L255-L263) | 去除正编号 | 227/9/25 | 64a4d4611f07 |
| [H L265–273](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L265-L273) | 成员的 int 投影 | 234/9/25 | 3be813e2e5eb |
| [H L352–356](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L352-L356) | sigtestsetmask 的真实 int 返回和零比较 | 116/5/11 | 4a9e2e5a3dcb |
| [H L358–370](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L358-L370) | 原掩码初值 | 264/13/38 | ba43e9212ebf |
| [H L372–384](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L372-L384) | 按 ulong 位宽反相初值 | 270/13/38 | f37404746bc4 |
| [SM L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_macro.h#L19) | 编号到位的宏体 | 44/1/3 | 71d0e1953916 |
| [U L7–9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L7-L9) | 信号总体、字宽、字数 | 95/3/7 | e5adbe0c3669 |
| [U L11–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L11-L23) | 前五个优先成员与普通编号 | 267/13/39 | cfd85ca0d203 |
| [U L44–53](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L44-L53) | SIGSYS 和高位界 | 205/10/18 | edeeeef7bf2b |
| [U L61–65](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L61-L65) | sigset_t 数组 | 88/5/5 | 49d55e7df91c |
| [W64 L7–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h#L7-L12) | LP64 与其他条件候选 | 122/6/9 | 85e7b9006df6 |
| [WG L12–15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/bitsperlong.h#L12-L15) | 未定义时的字宽 | 63/4/5 | 519ffbb2227d |
| [FA L35–40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L35-L40) | DEBUG 声明 | 117/6/9 | 6d6a9dfa403a |
| [FA L110](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L110) | 定义条件 | 53/1/1 | fa9e85bccfd3 |
| [FA L128–143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L128-L143) | ffz 前提、形参、内联汇编输入和返回 | 349/16/56 | c82c266e7e66 |
| [FAU L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.c#L1-L2) | 定义单元的源码入口 | 59/1/0 | a1046231a260 |
| [ST L43–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h#L43-L46) | 待选对象中的 set 与链表 | 63/4/8 | 64135a677acf |
| [ST L91–92](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h#L91-L92) | 共享 pending 对象 | 63/2/5 | 072529ad4e71 |
| [TT L350–359](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/task_types.h#L350-L359) | signal 指针与私有 pending | 246/10/31 | 57dc6303f8b0 |
| [PID L6–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/pid_const.h#L6-L12) | 候选槽类型枚举 | 98/7/12 | a53ba5fed036 |
| [TY L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) | bool 型 | 25/1/6 | 476d2340cfe1 |
| [TY L105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L105) | ulong 型 | 32/1/4 | b5c8f805b86d |
| [Q09 L297](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/user-return-signal.md#L297) | 第 9 批总体优先级概述 | 246/1/0 | feed6373daf6 |
| [A09 L3531–3538](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/facts-and-boundaries.yaml#L3531-L3538) | 第 9 批一条既有选体记录 | 364/8/0 | f79e6d050040 |
| [C157 L146](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md#L146) | 原题 flush 路径范围 | 498/1/0 | e2a9094a4102 |
| [C157 L185](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md#L185) | 原题位集合运算范围 | 263/1/0 | d30b12b24042 |
| [C292 L198–215](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L198-L215) | 222 夹具及 P 的归属 | 5482/18/0 | f6e07ed53eec |
| [C292 L217–235](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L217-L235) | 旧图和前缀要求 | 2803/19/0 | 0f68a8b169c0 |
| [C292 L293–310](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L293-L310) | 历史门、独立性 | 6090/18/0 | 825a7c28fd3d |
| [C292 L314–346](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L314-L346) | 六件、P6、G00/G04 | 12024/33/0 | 30d887fdba8f |
| [AD221 L91–92](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L91-L92) | I221 嵌入起点 | 42/2/0 | 6b54c4cf3d6e |
| [AD221 L371–372](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L371-L372) | 原表头 | 147/2/0 | a1d99ed6750a |
| [AD221 L373–554](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L373-L554) | 182 个原签 | 23510/182/0 | b7ded3b833b3 |
| [AD221 L562](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L562) | 独审原签 | 168/1/0 | 47544d5e6d73 |
| [K221 L1–181](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-folio-extent-geometry221-reviewed-pci-function-coordinates222.md#L1-L181) | 同轮检查点全文 | 12280/181/0 | b0395a1f3045 |
| [PRO L22–32](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) | P1/P2 | 890/11/0 | 9b2b2a2f6711 |
| [PRO L55–65](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) | 正式引文计量 | 722/11/0 | f3b00d9d6555 |
| [PRO L70–117](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L70-L117) | 适用检查与用量 | 4632/48/0 | 3e8b7a21a832 |
| [CM L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6) | 启动自校原句 | 196/1/0 | 35a326e1d050 |
| [TF L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | 提交身份双金丝雀，逐字含 LF | 42/1/1 | cbbe2a0a6613 |
| [TP L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | 提交身份双金丝雀，逐字含 LF | 32/1/1 | fbc05cdd7f27 |
| [MF L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | 提交身份双金丝雀，逐字含 LF | 42/1/1 | cbbe2a0a6613 |
| [MP L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) | 提交身份双金丝雀，逐字含 LF | 32/1/1 | fbc05cdd7f27 |
| [HF L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) | 提交身份双金丝雀，逐字含 LF | 29/1/1 | c507a180ec1d |
| [HP L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) | 提交身份双金丝雀，逐字含 LF | 36/1/1 | 274d8814828a |
| [PH L16–21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.h#L16-L21) | 三个坐标字段的定义 | 93/6/19 | 6654a03c7ec6 |
| [PS L25–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L25-L30) | 前缀消费及后续 %s | 229/6/3 | e67202b68222 |
| [PS L64–67](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L64-L67) | 字段赋值和 BDF | 80/4/3 | d559f1d03dd1 |
| [PN L143–145](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L143-L145) | 比较导航，三行全为注释 | 157/3/5 | 3d7c927a21f7 |
| [KF L206–207](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h#L206-L207) | 原声明，另列接口 | 71/2/2 | a1efa26f1780 |
| [PV L325–331](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L325-L331) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 300/7/12 | d91d0ee1d731 |
| [PV L368–381](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L368-L381) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 524/14/12 | 4eb21103d09f |
| [PV L405–427](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L405-L427) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 568/23/35 | 06e29e57d22e |
| [PV L455–475](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L455-L475) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 356/21/38 | 786146bec3ee |
| [PV L2441–2454](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2441-L2454) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 242/14/15 | e7cb81508499 |
| [PV L2461–2478](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2461-L2478) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 401/18/27 | fa835e448157 |
| [PV L2485–2506](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2485-L2506) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 499/22/37 | 701302528209 |
| [PV L2542–2548](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2542-L2548) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 90/7/10 | 14266a0bd290 |
| [PV L2586–2591](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2586-L2591) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 153/6/7 | c4cf0a24c8db |
| [PV L2640–2644](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2640-L2644) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 146/5/3 | 67e92c40f9f5 |
| [PV L2660–2675](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2660-L2675) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 304/16/39 | fae6dad46f61 |
| [PV L2772–2777](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2772-L2777) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 98/6/15 | 7eb5b7bc6fd7 |
| [PV L2780–2789](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2780-L2789) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 164/10/14 | c0e5af4c26d5 |
| [PV L2906–2916](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2906-L2916) | 格式链原窗，须在每一实取案内区分实际执行行和定义背景 | 163/11/6 | a230464aa627 |
| [HX L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L19) | 数码表 | 49/1/0 | 6fec690aa9dd |
| [M L67–83](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md#L67-L83) | 222 六件清单 | 1680/17/0 | 0e3f9b349318 |
| [M L98–106](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md#L98-L106) | 协议和署名 | 1416/9/0 | 69c614026d64 |
| [T L48–61](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L48-L61) | 八个坐标夹具 | 1390/14/0 | 89202a081bba |
| [T L70–84](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L70-L84) | 原字符和模板对照 | 2256/15/0 | b0a0db5a3893 |
| [T L100–113](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L100-L113) | 双图四数 | 363/14/0 | e3df6e2b3ca6 |
| [A L32](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L32) | 原消费和导航分域 | 8737/1/0 | 026ae0f61495 |
| [A L36–44](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L36-L44) | 夹具源行 | 3846/9/0 | b7b6b263f6e2 |
| [A L45–117](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L45-L117) | 按案八格 | 86188/73/0 | ec2a842601a5 |
| [B L32](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L32) | 原消费和导航分域 | 8735/1/0 | 8cb0ed18e56f |
| [B L75–83](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L75-L83) | C3 箭头、八份真实属性 | 14700/9/0 | 06501f07e392 |
| [D L33–48](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L33-L48) | 冻结、签词与分类 | 17251/16/0 | 566aeb4b01dd |
| [D L49–96](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L49-L96) | 48 个首登签名来源 | 99678/48/0 | fabb6e37d21e |
| [D L97–279](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L97-L279) | 182 行旧签转录 | 89607/183/0 | d94ba283247a |
| [D L280–351](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L280-L351) | 71 个旧技术门 | 360034/72/0 | c64ad62f15d8 |
| [D L360–369](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L360-L369) | 六样本、U222 及作者原签 | 82646/10/0 | 6231506d1928 |
| [E L48–111](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L48-L111) | 六个正式窗口 | 3012/64/15 | 7782a65047a5 |
| [E L114–163](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L114-L163) | 图及六个原转录 | 80906/50/0 | 5dcdc13e0541 |
| [AD216 L309–310](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L309-L310) | 当批原独审逐项签词六列或原表头 | 107/2/0 | 85e76f012d22 |
| [AD216 L311–473](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L311-L473) | 当批原独审逐项限定 ID 与签词 | 16440/163/0 | 30fd0336eb30 |
| [AD216 L477](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L477) | 该批独审具名原签 | 152/1/0 | 8ba3fb029ff1 |
| [AD217 L298–299](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L298-L299) | 当批原独审逐项签词六列或原表头 | 144/2/0 | 48bb9ad9632a |
| [AD217 L300–466](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L300-L466) | 当批原独审逐项限定 ID 与签词 | 18574/167/0 | f311df14a706 |
| [AD217 L470](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L470) | 该批独审具名原签 | 152/1/0 | a30828a307cc |
| [AD218 L320–321](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L320-L321) | 当批原独审逐项签词六列或原表头 | 152/2/0 | 3ffea6e872c7 |
| [AD218 L322–492](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L322-L492) | 当批原独审逐项限定 ID 与签词 | 17663/171/0 | 005b88ae156a |
| [AD218 L496](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L496) | 该批独审具名原签 | 152/1/0 | eb031003a0d9 |
| [AD219 L252–253](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L252-L253) | 当批原独审逐项签词六列或原表头 | 132/2/0 | a306ed4b226a |
| [AD219 L254–428](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L254-L428) | 当批原独审逐项限定 ID 与签词 | 18066/175/0 | d0759f4a8c69 |
| [AD219 L432](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L432) | 该批独审具名原签 | 152/1/0 | 5b574924bdc6 |
| [AD220 L369–370](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L369-L370) | 当批原独审逐项签词六列或原表头 | 132/2/0 | 044e2bb88a3d |
| [AD220 L371–549](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L371-L549) | 当批原独审逐项限定 ID 与签词 | 18353/179/0 | 678b918d5843 |
| [AD220 L557](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L557) | 该批独审具名原签 | 152/1/0 | b16489ed874c |

### 本人第 31 条实读和署名

本席读取工作令、职责、16 项项目规范及 MA/Mne 适用内容共 28 项。独立 13 段均在本人原生完整返回后逐段确认，含 FULL-RULES 末行 L572。下表的 MA、Mne 和 review-kit 仅列公开来源定位与实际阅读行。MYOS2 的 G01–G16、MA 的 G17–G21、G26–G28、Mne 的 G22–G25 依各自原库版本。

| 项 | 原库路径或归档成员 | 版本 | 亲读起讫 | 本窗含行尾摘要 | 全件 Blob / SHA-256 |
| --- | --- | --- | --- | --- | --- |
| G01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 2fd93f4a9be7 | 1–610 | 199d80aca4e3 | ddc6117ded77 / 199d80aca4e3 |
| G02 | agent-workspace/README.md | 2fd93f4a9be7 | 1–52 | 3eacc59b473a | 1deef3891013 / 3eacc59b473a |
| G03 | agent-workspace/conventions.md | 2fd93f4a9be7 | 1–63 | 78cf52c177ed | ca21465d1319 / 78cf52c177ed |
| G04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 2fd93f4a9be7 | 1–117 | 3a38f239f4a8 | ebb0e304cf48 / 3a38f239f4a8 |
| G05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 2fd93f4a9be7 | 1–108 | 87611ad53e68 | 4d22d565ab9e / 87611ad53e68 |
| G06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 2fd93f4a9be7 | 1–41 | 9fbdaf9a174b | a0156f00594d / 9fbdaf9a174b |
| G07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 2fd93f4a9be7 | 1–45 | 3c4665950f27 | 9a8b0d039cef / 3c4665950f27 |
| G08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2fd93f4a9be7 | 1–79 | a60f26834a71 | 2dd70d822b3b / a60f26834a71 |
| G09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 2fd93f4a9be7 | 1–68 | 4170527390d2 | 3b92828411e5 / 4170527390d2 |
| G10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 2fd93f4a9be7 | 1–58 | e2f8e1ad062d | ae8f04daa248 / e2f8e1ad062d |
| G11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 2fd93f4a9be7 | 1–65 | 256e51a561a5 | c84b0e04c524 / 256e51a561a5 |
| G12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 2fd93f4a9be7 | 1–68 | 94610f2cbccc | a66d24912f6f / 94610f2cbccc |
| G13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 2fd93f4a9be7 | 1–140 | b48ecd092860 | 9ad1f8667620 / b48ecd092860 |
| G14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 2fd93f4a9be7 | 1–59 | 078c013e797e | 5f2b12f75534 / 078c013e797e |
| G15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 2fd93f4a9be7 | 1–67 | 15df133f06ce | 56dddd4d796d / 15df133f06ce |
| G16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 2fd93f4a9be7 | 1–122 | 5663f6a293fe | 968a986742bb / 5663f6a293fe |
| G17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | 1–17 | 747381e11a89 | 5118bd5f0696 / 747381e11a89 |
| G18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | 1–35 | d93ef66c34dc | adf45318ba17 / d93ef66c34dc |
| G19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | 1–33 | 2895ff5b585b | a2ba14792c3d / 2895ff5b585b |
| G20 | current/behavior-guidance-entry.md | b234c6c91a2e | 1–49 | b6f90a7ded46 | 881fd8c1076e / b6f90a7ded46 |
| G21 | agent-guidance/model-registry.md | b234c6c91a2e | 1–94 | d028276fd654 | 0924de22a54d / d028276fd654 |
| G22 | README.md | 273f02080353 | 1–44 | 6470d9888f7e | 03e50b9c9723 / 6470d9888f7e |
| G23 | commands/receive-mnemosyne-handoff.md | 273f02080353 | 1–86 | 27c9c8ae49f3 | 4db4a5ceaaff / 27c9c8ae49f3 |
| G24 | current/human-approved-spec.md | 273f02080353 | 186–205 | 2bdde7d5727a | 058bdbbe3ccb / 6565dda20b88 |
| G25 | notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | 445–595 | cac638b16b60 | 725d789916fb / 44623fc0b5cd |
| G26 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · README.md | 590e4eb16508 | 1–19 | 2022395d8ee4 | 674f0eddb672 / 2022395d8ee4 |
| G27 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | 1–94 | 8a04c2610fe0 | bf1aa1bcdd26 / 8a04c2610fe0 |
| G28 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · FULL-RULES.md | 590e4eb16508 | 1–572 | c875594cc212 | f418cf329390 / c875594cc212 |

本人读账原件短摘要 cd305d030390，末段零起原生序号 99。另从实际提交全文重取上轮同发 C292/AD221/K221，原生序号为 140、145、150、155、160、165。本批 I222 原文为 172、191、196、201。已从 exec 的原始六件解析两图各八个 C3 和 D/E 的六组转录。采纳原审、X17 及原作者回读、停笔和本席派单已与相应具名原件核同。私有业务凭据仅列内容短指纹。

| 凭据 | 原件 B | SHA-256 短12 |
| --- | --- | --- |
| OWNER | 2766 | 8634d134f8c5 |
| DISPATCH | 555 | 9fd1bf4a94cf |
| READ28 | 19453 | cd305d030390 |
| RHB | 1606 | abfc14840503 |
| OBJECTS | 1874 | 618084af29a6 |
| PUB | 4592 | b86ec128cad4 |
| STOP | 3161 | 185a88145e73 |
| PRIORPUB | 4576 | 28b6a992e122 |

P13 采用本人署前实际原生样本。零起 428，UTC 2026-12-20T12:31:04.623Z，原事件行摘要 0e37b343cfb0。累计输入 7383524（含缓存 6980877），累计输出 32750（含推理 6360），合计 7416274 token。已见最高单次输入 238654，原生报告窗口 258400。订阅实收、跨实例去重和真实驻留峰值未测。

后继合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-223　01a29364-1c2d-7560-9baf-96bdd661d854　gpt-6.2-astra / max　UNATTESTED　2026-12-20T20:31:24.086+08:00（上海）。
