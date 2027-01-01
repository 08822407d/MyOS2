---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-E820-MAP-LABELS-227"
contract_number: 297
batch: 227
phase: 2
record_type: "kernel_e820_map_labels_contract"
evidence_class: "固定源码、实发六件与具名裁定、有界内存表诊断请求"
produced_by: "gpt-6.2-astra"
designed_by: "MYOS2-LEAD-002-CODEX-DESIGN-227"
signed_by: "MYOS2-LEAD-002-CODEX-DESIGN-227"
designer_task_id: "01a29421-a97d-7941-b2fa-9731eb3b38a4"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-20T23:57:41.145+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
source_pin_short12: "a039d9803ade"
exec_parent_short12: "24f58445072b"
preceding_release: "189fa8eb9d48"
adopted_review_sha256_short12: "d5b0b7eaff65"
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
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/296-kernel-workqueue-idle-threshold-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-signal-mask-word-edits225-reviewed-workqueue-idle-threshold226.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md","mykernel/arch/x86_64/mm/early/e820.c","mykernel/arch/x86_64/mm/early/e820_const.h","mykernel/arch/x86_64/mm/early/e820_types.h","mykernel/arch/x86_64/mm/mm_type_declaration_arch.h","mykernel/include/uapi/asm-generic/int-ll64.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/include/linux/debug/printk.h","mykernel/include/linux/kernel/kernel.h","mykernel/arch/x86_64/mm/early/earlymem_api_arch.h","mykernel/arch/x86_64/kernel/setup.c","agent-workspace/lead/MYOS2-LEAD-002/115-user-boot-memory-map-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/boot-memory-map-paths.dot","agent-workspace/conventions.md","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 README.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 archive/agent-guidance/norm-candidates/README.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 FULL-RULES.md","第226批采纳的具名独审原始签稿 I226","MyOS2:226:U226-01 作者独立首次登记原笔 FIRST226","第226批作者首次预检、两次终检及作者停笔原笔","本席原生派单、Owner 十批实令与已核后决、本席实读账和用量事件"]
open_questions: ["R226-01 须从新增 M、T 两个入口各自重切首登全文和 L2–22。","R226-02 须从新增 D 索引独立解引用 D225 签署对象和签时。另一具名独审逐项裁定，双项签闭方可签闭 D00-226。","76 项技术待证保留各自首次登记的授权和实证门。真实打印链和机器状态须另有原证。"]
---

# 297 号合同 · E820 内存表的区间和类型标签

给出一份已经填好的 x86 E820 内存表，维护者应能按原项序列列出每段的首末字节、类型标签和诊断请求。两个持久内存类型共用同一条格式语句，却带不同的数值。第 227 批用八份有效表把这个区别、相邻段和空表一次核清。另在新 M、T、D 三件分别补正第 226 批退回的两项文档。


## 授权、发行与启动条件

工作令第 30、31 条适用。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）为唯一协调和发表人。Owner 在该端原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权连续 221–230，已核后决 01a292e0-9c08-7712-8a1e-d523b46a25ff 为命名。原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 规定每次五批、每二十批交接。仅用现有订阅。设计实派 MYOS2-LEAD-002-CODEX-DESIGN-227（01a29421-a97d-7941-b2fa-9731eb3b38a4，gpt-6.2-astra / max），后端 UNATTESTED。

226 作者 MYOS2-LEAD-002-CODEX-EXEC-86（01a293fc-6e9b-7443-966d-da8e495a920c，gpt-6.2-sol / max）于上海 23:07:57 首次 G00。六件发在 exec 24f58445072b，唯一父 edd14796a535，原 2680 个非树项保全，发表后 2686 项。X17 在 23:26:52 完成 G04，作者在 23:27:47 另次实际 G04，23:28:18.573 停笔，接受另待主线。独审 MYOS2-LEAD-002-CODEX-REVIEW-226（01a29411-bec4-7130-8899-755562716f67，gpt-6.2-astra / max，UNATTESTED）于 23:44:52.419 签 I226，X17 已采纳。各席仅登记可见配置，后台认证均为 UNATTESTED。[226 作者唯一交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7889335791)

第 226 批有界技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。九个池快照的两图各 90/54/36/54，三样各 30/19/11/19，源码读取 63 次，输入字段写 0 次，作者及独审各自 P6=7/7/0。R225-01 与 D00-225 已由独审签闭。R226-01、R226-02 与 D00-226 开放，实冻 114/1/76/191，审后 115/2/76/193。

225 收尾时已封前窗 5/5、代际 5/20。226 既有 FIVE_BATCH_HOLD 和 TASK_RELEASE 两项沿原发表保留。226 裁定、检查点和本合同在同一 lead 发表并完成实际回读前，本窗 0/5、本代 5/20、X17=5。实际 G04 后为 1/5、6/20、X17=6，X17 核后决后可依本轮授权实派 227。227 是窗内续办批，作者和独审均 UNASSIGNED，首次 G00 为 NOT_TAKEN，结果目录 NOT_CREATED，业务写者零。下一作者序号 87，身份绑定以真实派单为准。

作者须本人完成 28 项、13 段分次完整接收并确认末段。在实际发行提交重取 297、同轮 226 裁定（含 I226 全文）及检查点并实读至末签，随后另次调用亲取 227 首次 G00。独审待作者发表、本人 G04 和停笔后另派。按真实时序保留 217 的历史记录与自 218 起的首门。压缩后先核私有进度、最后一次完整返回、断点和最新后决，恢复结果单独返回。

230 裁定、检查点及 231 合同实际回读并结清在途后封账，231 作者首次 G00 前等 Owner 另令。若仍有分析，240、260、280 各轮角色收尾和发表回读后交接。300 或分析提前完成即止。历史累计 C12=9、C13=1、X14=22、X15=10、X16=20。


## 本席采用的发表原件

| 材料 | 固定版本 | B/LF/CR/TAB | Blob / 原字节 SHA 前12 | 本人原生完整返回（行窗 @事件） |
| --- | --- | --- | --- | --- |
| [C296](https://github.com/08822407d/MyOS2/blob/189fa8eb9d48/agent-workspace/lead/MYOS2-LEAD-002/296-kernel-workqueue-idle-threshold-contract.md) | 189fa8eb9d48 | 111519/742/0/0 | 2fe26b963206 / 15ef178cf8fd | 1–200 @127，201–425 @139，426–582 @144，583–742 @149 |
| [AD225](https://github.com/08822407d/MyOS2/blob/189fa8eb9d48/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md) | 189fa8eb9d48 | 115277/763/0/0 | 5e72aa415134 / bd0f20c8d539 | 1–170 @156，171–353 @161，354–489 @166，490–659 @171，660–763 @196 |
| [K225](https://github.com/08822407d/MyOS2/blob/189fa8eb9d48/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-signal-mask-word-edits225-reviewed-workqueue-idle-threshold226.md) | 189fa8eb9d48 | 12125/175/0/0 | f5a1125cdb08 / 45b7a4cbda89 | 1–175 @134 |
| I226 · 采纳独审原件 | 独审原笔 | 95430/685/0/0 | e7843c302eba / d5b0b7eaff65 | 1–215 @210，216–455 @215，456–685 @220 |

AD225 唯一逐字嵌入 I225，从零计字节偏移 4126，内行加 84 得外行。I226 的内行均按采纳原笔编号，末签位于 L685，本合同与 226 裁定同轮发表。227 作者与独审各自先取该次实际 lead、定位 I226 唯一完整原字节，记录偏移、行映射与签行，再用下文索引。

| 226 件及相对文件 | 固定版 | B/LF/CR/TAB | Blob / 文件 SHA | 签署键 /author_signature/signed_at 的物理行及含尾 SHA |
| --- | --- | --- | --- | --- |
| [M · MANIFEST.md](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/MANIFEST.md) | 24f58445072b | 103446/141/0/0 | e81fcf6a6104 / df7324c082ff | 43 / 55e12e12a69e |
| [T · kernel-workqueue-idle-threshold.md](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold.md) | 24f58445072b | 66084/121/0/0 | c72b6f323563 / 74797504164c | 32 / fe9d5d751ed9 |
| [A · facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml) | 24f58445072b | 104327/153/0/0 | 14adb0316843 / 3cda48268d48 | 32 / c4b0b8457316 |
| [B · kernel-workqueue-idle-threshold-paths.dot](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot) | 24f58445072b | 117563/162/0/0 | 0da279ca48d8 / ca428e74eb9e | 32 / 90c7c8a5aa22 |
| [D · deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml) | 24f58445072b | 1721572/338/0/0 | bd9fe22ce6c9 / 49286b5fe879 | 338 / 82c4eac56fc1 |
| [E · evidence.md](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md) | 24f58445072b | 213567/331/0/62 | d0056e16f20f / 2f5d6a474499 | 36 / f1e3cdf67b89 |

六件实际字节共 2326559。FIRST226 属 EXEC-86 的独立首登原笔，可由本人本地原笔和 D226 的实发根逐字段核对。六件签时、两次 G04、独审和本设计的签时各自保留。后继三件在 lead 的相对位置为 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md、agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-workqueue-idle-threshold226-reviewed-e820-map-labels227.md、agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md。


## 选题和原始定义

第 80 批核 E820 输入复制、PFN 上界及内存区登记。E80 L346–367 与 B80 L39 记录了打印入口和一次范围表达式。此次沿入口进入 e820_print_type，逐个区分六个固定标签、PMEM 落入 PRAM 语句及 default，输出与特定区间按表顺序配对。八表共用同一份诊断协议，地址上界计算、分类和请求次序可由同一维护者一次核回。端点采用字节为单位。

| 区分大小写的整词 | lead 文件 / 物理行 | exec 文件 / 物理行 |
| --- | --- | --- |
| e820_print_type | 0/0 | 0/0 |
| e820__print_table | 0/0 | 2/3 |
| E820_TYPE_PRAM | 0/0 | 0/0 |
| E820_TYPE_PMEM | 0/0 | 0/0 |

检索两棵固定提交整个 agent-workspace 的文本。e820__print_table 的 exec 三处为 B80 L39 及 E80 L353、359。逐件核到该两处实物和原合同 C80，分类函数及两持久类型名在两树均零命中。既有通用 printk 格式处理以参数接口为界。

| 代号 / 固定版本 | 仓库相对路径 | Blob / 文件 SHA | 实用原窗及含尾 SHA |
| --- | --- | --- | --- |
| MAP / a039d9803ade | [mykernel/arch/x86_64/mm/early/e820.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c) | 542e14bc2172 / c2aa12a2d43e | L63–65 80a6ce81c48d，L67–80 09a1302f295f，L82–95 eebff42812ee，L97–116 aff48043bf32，L69–73 454a14a802de，L74–78 fece3de5a502，L86–90 8975bea1e03b，L92–94 72f3e4b96109，L101 f22597c0bed1，L112–115 909e7212708d |
| ENUM / a039d9803ade | [mykernel/arch/x86_64/mm/early/e820_const.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820_const.h) | 725ee7ee6539 / 1555fc55ebdd | L9–20 034dfece71ca，L29–33 60b41658b7fb，L35–42 2784492a26c2，L83 b61f18012fbf |
| STRUCT / a039d9803ade | [mykernel/arch/x86_64/mm/early/e820_types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820_types.h) | 3ad1217fcfbc / 4b5e209f087c | L14–24 38b6b2e59d3b，L26–32 e2c321d55f6f |
| ALIAS / a039d9803ade | [mykernel/arch/x86_64/mm/mm_type_declaration_arch.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/mm_type_declaration_arch.h) | f14e048135b6 / 9f0a57ffdee7 | L7–11 8258b5bbe5e0 |
| INT / a039d9803ade | [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | 14802a5ae5f4 / 99eec9bd74a3 | L25–35 8f4d454c42a0 |
| KINT / a039d9803ade | [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | 101d49bbd30f / e169e4f1c4f8 | L11–21 6d7d0a737dd1 |
| PRINT / a039d9803ade | [mykernel/include/linux/debug/printk.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/debug/printk.h) | def2a49f2b8f / f0f704c8b275 | L7–10 d5e1b5518f17，L28 4bbd83693660，L33–38 030bfbfc2d01，L108–111 b02c9bed3d9f，L131–133 d9861615035b，L148–149 6c8e3335dcf7，L150–151 008572efebc4 |
| KERNEL / a039d9803ade | [mykernel/include/linux/kernel/kernel.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h) | 427f61c87a95 / 39a5d0d62d98 | L29 0176b15e7fdb |
| API / a039d9803ade | [mykernel/arch/x86_64/mm/early/earlymem_api_arch.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/earlymem_api_arch.h) | 156098367241 / dfde6fd47e07 | L8–13 207b47b5deda |
| SETUP / a039d9803ade | [mykernel/arch/x86_64/kernel/setup.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/setup.c) | 6eccf6602440 / df6865605360 | L189–192 ced6cdfcb935 |
| C80 / 189fa8eb9d48 | [agent-workspace/lead/MYOS2-LEAD-002/115-user-boot-memory-map-contract.md](https://github.com/08822407d/MyOS2/blob/189fa8eb9d48/agent-workspace/lead/MYOS2-LEAD-002/115-user-boot-memory-map-contract.md) | 6183a2ef0fb6 / e2de616e7ccf | L49 57a2fd547586，L81–91 1fbc1723dd70，L95–99 fe856ca42f23，L107–111 b82be47b538d |
| E80 / 24f58445072b | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/evidence.md](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/evidence.md) | dbb7b9b0aef9 / 7421e77353f0 | L346–355 7ce3a36c31a7，L357–367 12e251bb5cc3 |
| B80 / 24f58445072b | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/boot-memory-map-paths.dot](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/boot-memory-map-paths.dot) | c7566bfd8778 / 16a6470c39d0 | L36–39 f9896563cbd1 |
| CONV / 265f8a5a04cd | [agent-workspace/conventions.md](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md) | ca21465d1319 / 78cf52c177ed | L3–7 5d1683fc41d1，L13–22 bdbff270e45c，L25–30 277058315a12 |
| TIME_FLAGS / a039d9803ade | [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad / 67d64e8ae02f | L41 cbbe2a0a6613 |
| TIME_PANIC / a039d9803ade | [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 / 08104a5fa836 | L79 fbc05cdd7f27 |
| DIRECT_FLAGS / 265f8a5a04cd | [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake) | 6019436417ad / 67d64e8ae02f | L41 cbbe2a0a6613 |
| DIRECT_PANIC / 265f8a5a04cd | [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c) | 2e9d5b195559 / 08104a5fa836 | L79 fbc05cdd7f27 |
| HIST_FLAGS / e8e60cd19540 | [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake) | 69f129d529fe / fb42dce04a4a | L40 c507a180ec1d |
| HIST_PANIC / e8e60cd19540 | [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c) | a66882bf491d / 45f2862ffa29 | L79 274d8814828a |

固定分析源为 refs/remotes/origin/time @ a039d9803ade。本题按包量规范 79 合并同一打印循环的区间、分类、请求次序。类型结构与别名在 STRUCT、ALIAS、KINT、INT。代码用 u64 addr、size，__u32 nr_entries 和 enum e820_type。表容量 128。模型取 x86_64 LP64，8 位字节，int 和 unsigned int 为 32 位，u64 为 64 位，枚举兼容 unsigned int，各例类型和传给 %u 的参数可表示。每例在稳定、有效且已初始化的表、有效的 who 字符串上独立求值，nr_entries 与所给条数相等，addr+size 在 u64 可表示且 size>0。

MAP L112–115 在发布 nr_entries 后先提出单独的总标题，再调用打印函数。SETUP L192 只定位上层调用。表例从 e820__print_table(who) 开始，总标题另记在调用上下文。选用 PRINT L131–133 的缺省 pr_fmt 和 L148–151 两宏，INFO 加 KERN_INFO，CONT 加 KERN_CONT。该头 L9 的 kern_levels 包含行是注释，使用 PRINT L28、38 的字面定义。实际构建、日志后端、控制台及固件状态留在各自证据门。


## 八表输入与可验收的两路推导

括号内依次为 addr、size（十六进制字节）和 type（十进制，S 等于 0xefffffff）。行顺序就是数组顺序。缺省码 6 在本模型可表示。每项同时给出半开端点和闭末字节，保留格式模板和实参。核每次对表字段的源码求值、日志请求及局部循环计数，分类字段的值按值传入。

| 表 | who | 按 i 排列的条目 | 核验用途 |
| --- | --- | --- | --- |
| V01 | BIOS-e820 | [] | 空表，守卫首次即终止 |
| V02 | BIOS-e820 | (0x1000, 0x1, 1)，(0x1001, 0xff, 2)，(0x1100, 0x100, S) | 相邻闭区间，保留项与软保留项各有标签 |
| V03 | fixture-227 | (0xfffff000, 0x2000, 1) | 跨越 4 GiB，保留高位 |
| V04 | BIOS-e820 | (0x3000, 0x10, 3)，(0x4000, 0x1, 4)，(0x2000, 0x2, 5) | 不按地址排序，ACPI data、NVS 及 unusable 各出现一次 |
| V05 | fixture-227 | (0x100000000, 0x1000, 7)，(0x100001000, 0x1000, 7) | 同类型相邻两项，区分实取格与取次 |
| V06 | BIOS-e820 | (0x4080, 0x2, 7)，(0x4100, 0x40, 12)，(0x5000, 0x1, 6) | 两个持久类型和未列名的普通值，共享格式且保留数值 |
| V07 | fixture-227 | (0x0, 0x1, 6) | 零地址单字节，缺省类型请求 |
| V08 | fixture-227 | (0xfffffffffffffff0, 0xf, 12)，(0x200000000, 0x1, 1) | 64 位高端可表示端点及后续较低起点 |

A 从 MAP L86 的实际循环开始，列每次条件 i<n 的 i、n 和真假，明确 nr_entries 是 __u32、i 在本域始终非负。取行时给 INFO 模板、who、原始 addr 与按 u64 计算的 addr+size−1。记录每个表项的 type，分出 switch 匹配标签、落入共享语句、真正提交的 CONT 模板和可选无符号实参，再给单独 CONT 换行请求。调用之间依源语句排序；同一次可变参数调用内只记表达式及其值，多个实参的求值次序保持未指定。

B 从固定枚举的码值表和诊断词典独立展开。把一个区间表示为从 a 起的 size 个字节，取偏移 0 与 size−1，通过末−首+1=size 复核恢复长度。按表下标拼接每项三元组（范围请求、分类请求、换行请求）。两个持久类型分别保留标签入口和同一格式请求的实际参数；码 6 查词典缺省项。比较有序元组及各自长度，可同时检出把同类型相邻项合并、把 PRAM 的参数换作 PMEM、遗漏末字节或把总标题计入空表等错误。两路各自建表、算数及记录物理出处。

八表 15 项，故预期 15 次范围请求、15 次分类请求、15 次换行请求；空表三类皆零。guard 中 nr_entries 的语义读取为各 n+1，合 23 次。每个实取表项的两个 addr 表达式、一个 size 表达式和一次 type 读取合 60 次，连同 guard 共 83 次字段求值。输入字段语义写 0。局部 i 的初始化、自增、switch 内 break、共享语句的参数消费和后端可能的动作分别计。这些数指源码及题设，机器访存次数、实际显示字节和日志落盘状态另需原证。


## 有向边、可抽取的样本和设计校验数

每表有下列 15 种候选。每个格表示该表在这条边的有序取次列表，0 次时即零取格，列表可有多个下标。第一列编号是两图共有的语义标识。以真实边的尾、首和逐案例属性确定实体；若端点相同，保留独立边和 edge_id，DOT 用非 strict digraph。

| 边 | 尾 → 首 | 触发条件和本边动作 | 消费点 |
| --- | --- | --- | --- |
| E01 | entry → scan | 进入函数、局部 i=0，每表一次；无日志请求 | MAP L82–86 |
| E02 | scan → range | i<n；输出此项 INFO 区间请求，逐项记录 i、who、起点和闭末字节 | MAP L86–90，PRINT L148–149 |
| E03 | scan → done | i==n；退出循环，void 返回，逐表保留末次守卫读数 | MAP L86、94–95 |
| E04 | range → classify | 读取当前 type 并按值调用 e820_print_type，每项一次 | MAP L92、68–69 |
| E05 | classify → label_done | RAM，CONT 模板 usable | MAP L70 |
| E06 | classify → label_done | RESERVED，CONT 模板 reserved | MAP L71 |
| E07 | classify → label_done | SOFT_RESERVED，CONT 模板 soft reserved | MAP L72 |
| E08 | classify → label_done | ACPI，CONT 模板 ACPI data | MAP L73 |
| E09 | classify → label_done | NVS，CONT 模板 ACPI NVS | MAP L74 |
| E10 | classify → label_done | UNUSABLE，CONT 模板 unusable | MAP L75 |
| E11 | classify → persistent | PMEM 命中 case 后落入共享语句；本步只选路 | MAP L76–77 |
| E12 | classify → persistent | PRAM 命中共享 case；本步只选路 | MAP L77 |
| E13 | persistent → label_done | 两入口消费同一 CONT 模板 persistent (type %u) 和实际 type | MAP L77，PRINT L150–151 |
| E14 | classify → label_done | default，CONT 模板 type %u 及实际 type | MAP L78，PRINT L150–151 |
| E15 | label_done → scan | 返回打印循环后单发换行 CONT 请求，i++，再测守卫 | MAP L93、86，PRINT L150–151 |

分别按案、边和全图登记候选格、实取格、零取格、总取次。一个实取格可多次经过；每次列序号、i、可能与实际源、条件、读取、请求级别、原格式和实参，实际写及终点。每个零取格保留准确原因，实际值、实际读写和请求为空。E02 承担成功守卫与区间请求，E03 承担最后失败守卫，E04 承担 type 字段读取，E11、E12 选路，E13 独担共享类型请求，E15 负责换行与循环自增。switch 或 E13 对 type 形参的消费不新增表字段读取。

A、B 各 120/54/66/81。每图 V02、V04、V06 三样各 45/25/20/44，三样合取覆盖全部 15 种边。验算可按每表 n 项、其中 p 项属于持久类型计算取次 2+4n+p，再由独立边 ID 去重计算实取格。V05 同一持久入口取两次，V06 两入口各取一次且共享 E13 取两次。请从实际 YAML 逐键与实际 DOT 箭头和属性分别取数，独审须独立复算，列实测数。

A/B 各自冻结并回读后，E 从两件实字节重新取 V02、V04、V06 六个见证。每份含本图夹具、全 15 格（含零）、真实边与标签、三次请求的模板实参、中间数和四数；分别列夹具及格的行号和含尾摘要，B 再列每条实箭头的行和摘要。A/B 按案和边总数可由实际格重建，图头与 E 各自保留两件可复开的真实版本。


## 正式短引与出处

设计 P6=0/0/0。下表仅给未来作者取证窗口。227 正式短引仅在 E，六件顺序应为 0/0/0/0/0/7；七个完整槽逐个复核成功才可记 P6=7/7/0。按协议 v2 在 E 给真实路径及完整符号，函数短引取体内，两个独立宏各取自身定义，保留 TAB 与含原行尾的原始字节。其他五件用普通固定位置。

| 槽 | 完整符号 | 完整定义 / SHA | 短引 / B/LF/CR/TAB / SHA |
| --- | --- | --- | --- |
| 1 | e820_print_type | [MAP L67–80](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L67-L80) / 09a1302f295f | [MAP L69–73](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L69-L73) / 255/5/0/35 / 454a14a802de |
| 2 | e820_print_type | [MAP L67–80](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L67-L80) / 09a1302f295f | [MAP L74–78](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L74-L78) / 280/5/0/38 / fece3de5a502 |
| 3 | e820__print_table | [MAP L82–95](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L82-L95) / eebff42812ee | [MAP L86–90](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L86-L90) / 195/5/0/12 / 8975bea1e03b |
| 4 | e820__print_table | [MAP L82–95](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L82-L95) / eebff42812ee | [MAP L92–94](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L92-L94) / 68/3/0/5 / 72f3e4b96109 |
| 5 | pr_info | [PRINT L148–149](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/debug/printk.h#L148-L149) / 6c8e3335dcf7 | [PRINT L148–149](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/debug/printk.h#L148-L149) / 76/2/0/3 / 6c8e3335dcf7 |
| 6 | pr_cont | [PRINT L150–151](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/debug/printk.h#L150-L151) / 008572efebc4 | [PRINT L150–151](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/debug/printk.h#L150-L151) / 68/2/0/3 / 008572efebc4 |
| 7 | e820__memory_setup | [MAP L97–116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L97-L116) / aff48043bf32 | [MAP L112–115](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c#L112-L115) / 102/4/0/3 / 909e7212708d |


## R226-01 · M 与 T 各自重开首登引注

I226 L228–236、559 对应两个旧消费件。M226 L63 为 435/1/0/0，行 SHA acba4cb028c3；T226 L121 为 586/1/0/0，行 SHA 39b978b95240。两行都将 FIRST226 全文 SHA f87e69af1a46 标在 L2–22 上。分别重开 M226 L27 的 source_ranges 和 L28 的 /consumption_index/new_first、T226 L27 的 source_ranges 和 L28 的 /consumption_index/first_record，它们均正确给出 1813 B、行窗 SHA 9b2c4bd0c77a。D226 L43 是实发 /new_technical_gap，E226 L322 另给全文定位。

| 新增消费件 | 旧件固定物理行及含尾 SHA | 本件须给的独立补正 |
| --- | --- | --- |
| M227 | [M226 L63](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/MANIFEST.md#L63) acba4cb028c3 | 从自身的时序、登记者、首时和实际增量处重开 FIRST226。全文登记文件身份，L2–22 登记首笔实际字段。 |
| T227 | [T226 L121](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold.md#L121) 39b978b95240 | 从自身的有界返回及实证范围处重开 FIRST226，分列全文与局部，指出范围、授权、证据和重开四个原键。 |
| 两件各自核回 | [D226 L43](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml#L43) bc1f93b071ab；[E226 L322](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md#L322) 86d30d5020c2 | D226 的 22 个根字段对应 FIRST226 22 个顶级键。若引用冻结样本，再循两图实签和 D226 L331–336 实开。 |

FIRST226 的原笔身份为 Blob 0b2f0e2d837e、全文 SHA f87e69af1a46，由 MYOS2-LEAD-002-CODEX-EXEC-86 于 2026-12-20T23:13:14.678+08:00 首登。以下均为本人从该原笔重切，含真实行尾。两个补正入口各自登记大小、窗口、摘要、固定原件身份、确切键、读到的值及用途，签署之后由另一具名独审分别从 M227 和 T227 到旧消费点、原笔和 D226 复切。两处正文与各自索引一致才可签闭 R226-01。

| FIRST226 原窗 | B/LF/CR/TAB | 含实有行尾 SHA | 用途或顶层键 |
| --- | --- | --- | --- |
| L1–2191 | 55719/2191/0/0 | f87e69af1a46 | 全文，文件身份与完整证据。含两份图、六个静态样本等完整键 |
| L2–22 | 1813/21/0/0 | 9b2c4bd0c77a | 首登记字段的物理行窗；止于 reopen_when，跨 17 个顶层键 |
| L2–4 | 110/3/0/0 | 455b0dc1f28a | qualified_id、category、status |
| L5–10 | 297/6/0/0 | a33b45946bfa | first_recorded_by、first_recorded_task_id、first_recorded_at、first_recorded_client、first_recorded_effort、first_recorded_backend |
| L11–14 | 123/4/0/0 | d0504ddf8a0b | phase、author_closed、blocks_bounded_source_model、blocks_real_execution_inference |
| L15 | 300/1/0/0 | f8c9662c1000 | scope |
| L16 | 111/1/0/0 | 3a3b6ddd6e45 | authorization_needed |
| L17–21 | 679/5/0/0 | 40d5248d5e05 | evidence_needed 数组，三条 |
| L22 | 193/1/0/0 | c6583c0bceae | reopen_when |
| L23–36 | 273/14/0/0 | 58a18b0baa2e | contract_source |
| L37–152 | 3367/116/0/0 | 6f9d86e87b25 | graph_sources |
| L153–154 | 71/2/0/0 | c00fd222f418 | static_witness_key、sample_count |
| L155–2190 | 50191/2036/0/0 | f659f41d4ca7 | frozen_sample_origins；末尾对象闭括号在 L2191 |

U226-01 保留 needs_evidence，作者未签闭，允许继续有界源模型，阻断实际执行推断。原授权要求 Owner 另授指定构建及同一有效池的非敏感原证。所需原证含 DEBUG 定义和值、DEFINATION 与选体、目标位宽，同一池的稳定或锁依据、flags、nr_workers、nr_running、两个 count 及一致链，三次有序查询的实际短路、字段与返回。若主张线程回收还须原活动调用及触发证据。另一具名实例按原门复核。其 6 个静态样本仅支持有界模型。


## R226-02 · D 中的签署对象与时标

I226 L238–246、560 指向 D226 L49 的 /original_source_signatures/D225/signature_fields/0。该历史行共 229352/1/0/0，含尾 SHA 38544bcc1a3d。字段 key 是 /author_signature，original_type=dict、size=7、value_sha256_short12=d64b1e65133e，同记录 original.kind=exact_key 的 original.key 却是 /author_signature/signed_at。227 作者向 D227 的历史签署索引新增两条可实际解引用的记录，对两条分别给旧消费点和下表原字段。在 D227 同时保留 D226 L49 原记录和改正用途。

| D225 实际键 | 原物理行 / 原始字节型态 / 行 SHA | 解析类型、值、值 SHA |
| --- | --- | --- |
| /author_signature | [D225 L377](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L377) / 290/1/0/0 / 9a4967f10fda | dict，7 键。原顺序 JSON 值 SHA d64b1e65133e。完整值见下行。 |
| /author_signature/signed_at | 同一 D225 L377 / 290/1/0/0 / 9a4967f10fda | str，2026-12-20T22:27:19.401+08:00。带 JSON 定界的值 SHA 305092582883。 |

D225 原签对象的完整值为 `{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-85","task_id":"01a293cd-2dde-72b1-b120-daf3a098d20e","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","signed_at":"2026-12-20T22:27:19.401+08:00","document":"deferred-findings.yaml"}`。物理摘要覆盖原 YAML 整行及 LF。值摘要分别对原键所指已解析值用 UTF-8 JSON、保留原键顺序、非 ASCII 不转义、紧凑逗号与冒号、无末尾换行计算。字符串自身保留 JSON 引号。

另一具名独审必须从 D227 新签署索引逐笔实际解引用到 D225 L377，核同每条标注的键及 original.key、类型、键数或标量、完整值、字节窗和两种不同用途的摘要。只有两个路径各自成立，且原七键的身份、配置、认证和文件名可复开，才可签闭 R226-02。R226-01 与 R226-02 各自裁定，任一仍有错配即保留相应项。仅两项均由另一具名独审签闭时才能签闭 D00-226。作者只登记新增补正，旧稿封存。


## 逐项签词与首次登记定位

裁定计数按文档已闭、文档开放、技术待证、总项书写。入 226 的已签账是 114/1/75/190。作者实冻 114/1/76/191，见 D226 L31–34、337。I226 签闭一项旧文档、新开两项文档，审后 115/2/76/193。I226 的五类签词原样为维持已闭 114、本次签闭 1、维持技术待证 75、本批新增技术待证 1、本批新增开放文档 2。227 作者继承 193 条并保留两个开放项。若确无新技术门，作者实冻 115/2/76/193；若仅有一项确实首次登记的新技术门，作者实冻 115/2/77/194。新门增量及独审结论据实填写。

下表把签词、原始六列物理行及初门放在同一行。I226 L366–367 表头、L368–560 共 193 个原签行，整段 SHA afdc4c48c5a5，末签 L685 SHA e41921add542。每行 I226 的物理行和含尾 SHA 能直接重开所有六列。前 190 条的冻结核对另在 D226 L64–253，一一顺次，I225 内行 385–574、AD225 外行 469–658；此处“本次签闭”等原词只属于签字当时。新三条为 I226 L558–560。新独审另列自己的五类签词与署名。

技术行的“初门”含下表原件代号、确切 YAML 键、原物理行及含尾 SHA；最后一列是 D226 首门导航行及根直接字段数，新增 226 指向实际根本身。历史文档行沿 I226 六列中的原签行和旧冻结索引直接取笔，两个新退回直接定位独审意见。D227 只需各项一条带稳定键的登记及下文文件字典；同一实物的原值以固定键和完整行窗可重开，禁止层层再嵌套旧稿。

| 限定 ID | I226 原签词 | I226 原行 / SHA | 初门或文档笔 | D226 导航 / 根字段数 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | L368 2a7ef139bf91 | I226 原行六列 | 签词 L64 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | L369 e896cc7e825f | I226 原行六列 | 签词 L65 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | L370 7d9a3217c8ce | I226 原行六列 | 签词 L66 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | L371 871e52c2a32a | I226 原行六列 | 签词 L67 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | L372 85b1a8403bf0 | I226 原行六列 | 签词 L68 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | L373 e0d502e0624c | I226 原行六列 | 签词 L69 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | L374 45e0a814835e | I226 原行六列 | 签词 L70 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | L375 1827716d408e | I226 原行六列 | 签词 L71 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | L376 d220e35d42c0 | I226 原行六列 | 签词 L72 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | L377 f969974f2c46 | I226 原行六列 | 签词 L73 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | L378 754812079270 | I226 原行六列 | 签词 L74 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | L379 220b15c8ff2f | I226 原行六列 | 签词 L75 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | L380 b95d048fcc50 | I226 原行六列 | 签词 L76 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | L381 38ee49c988bd | I226 原行六列 | 签词 L77 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | L382 04ddebae44dd | I226 原行六列 | 签词 L78 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | L383 c464140c42ba | I226 原行六列 | 签词 L79 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | L384 d466acf15518 | I226 原行六列 | 签词 L80 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | L385 b33d673fc1fe | I226 原行六列 | 签词 L81 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | L386 7c840e39b722 | I226 原行六列 | 签词 L82 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | L387 ae119a2c28cf | I226 原行六列 | 签词 L83 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | L388 6a596353c37a | I226 原行六列 | 签词 L84 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | L389 a615f9f6b4dc | I226 原行六列 | 签词 L85 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | L390 65f831b5dba4 | I226 原行六列 | 签词 L86 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | L391 2d5098a03364 | I226 原行六列 | 签词 L87 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | L392 daad19cc432e | I226 原行六列 | 签词 L88 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | L393 50c769905d2e | I226 原行六列 | 签词 L89 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | L394 d9ab7ab532eb | I226 原行六列 | 签词 L90 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | L395 8b6d5e80c789 | I226 原行六列 | 签词 L91 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | L396 10e917f3d1e9 | I226 原行六列 | 签词 L92 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | L397 2374c5e8d965 | I226 原行六列 | 签词 L93 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | L398 b4eb9dd1b599 | I226 原行六列 | 签词 L94 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | L399 df4392971d8a | I226 原行六列 | 签词 L95 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | L400 d6e206e42239 | I226 原行六列 | 签词 L96 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | L401 5e1d4fc5bb68 | I226 原行六列 | 签词 L97 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | L402 9fa076331771 | I226 原行六列 | 签词 L98 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | L403 0ca36623dce9 | I226 原行六列 | 签词 L99 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | L404 8e06d88209ea | I226 原行六列 | 签词 L100 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | L405 49419a12c9bd | I226 原行六列 | 签词 L101 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | L406 9f0345772964 | I226 原行六列 | 签词 L102 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | L407 dc2af9102305 | I226 原行六列 | 签词 L103 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | L408 36efaaf5ebfb | I226 原行六列 | 签词 L104 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | L409 32f3b6c269a2 | I226 原行六列 | 签词 L105 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | L410 cca121f16717 | I226 原行六列 | 签词 L106 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | L411 88a2dbea122d | I226 原行六列 | 签词 L107 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | L412 911fb60c3d0f | I226 原行六列 | 签词 L108 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | L413 c4003e6fb774 | I226 原行六列 | 签词 L109 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | L414 622b60228667 | I226 原行六列 | 签词 L110 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | L415 225d5cbbe948 | I226 原行六列 | 签词 L111 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | L416 c7e912e0ee35 | I226 原行六列 | 签词 L112 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | L417 419b9b1da563 | I226 原行六列 | 签词 L113 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | L418 cd18e6f2eec3 | I226 原行六列 | 签词 L114 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | L419 9776b5604146 | I226 原行六列 | 签词 L115 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | L420 8c1f0a32e7b2 | I226 原行六列 | 签词 L116 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | L421 505328c53cad | I226 原行六列 | 签词 L117 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | L422 72c4f6af497d | I226 原行六列 | 签词 L118 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | L423 dd650f12732f | I226 原行六列 | 签词 L119 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | L424 143902c15ec5 | I226 原行六列 | 签词 L120 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | L425 663dba57a2e4 | I226 原行六列 | 签词 L121 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | L426 27f8e1db12d3 | I226 原行六列 | 签词 L122 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | L427 758e326d631f | I226 原行六列 | 签词 L123 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | L428 92ffc18cecae | I226 原行六列 | 签词 L124 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | L429 25905c9946af | I226 原行六列 | 签词 L125 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | L430 177671997faf | I226 原行六列 | 签词 L126 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | L431 15cead51be5e | I226 原行六列 | 签词 L127 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | L432 5a7606e57b72 | I226 原行六列 | 签词 L128 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | L433 ef55b1e2d861 | I226 原行六列 | 签词 L129 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | L434 dd78019e9a0e | I226 原行六列 | 签词 L130 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | L435 96101319aee3 | I226 原行六列 | 签词 L131 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | L436 029d60051c6f | I226 原行六列 | 签词 L132 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | L437 359b19939ade | OD174 /evidence_boundaries/0 L51–67 56456540ca82 | L255 / 10 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | L438 683887bbdbae | OD174 /evidence_boundaries/1 L68–82 4777fd42503f | L256 / 10 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | L439 c7220f1973de | OD175 /evidence_boundaries/0 L527–546 f9ae19f9c959 | L257 / 11 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | L440 ad2ab39c664b | OD175 /evidence_boundaries/1 L547–562 c29f337548a2 | L258 / 10 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | L441 c121f5d164c8 | OD176 /evidence_boundaries/0 L474–493 81d43d608ab2 | L259 / 10 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | L442 6c1ab9b716c7 | OD176 /evidence_boundaries/1 L494–508 3cbbccd83692 | L260 / 10 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | L443 40acd93a1900 | OD177 /evidence_boundaries/0 L841–875 1adf4dc58399 | L261 / 11 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | L444 4e6a840b76a5 | OD177 /evidence_boundaries/1 L876–898 9202cfcf5af9 | L262 / 11 |
| MyOS2:178:U178-01 | 维持技术待证 | L445 66146e09bfce | OD178 /evidence_boundaries/0 L472–506 588cf47ee207 | L263 / 12 |
| MyOS2:178:U178-02 | 维持技术待证 | L446 ad0c38844b01 | OD178 /evidence_boundaries/1 L507–540 a8b895ad6c59 | L264 / 12 |
| MyOS2:178:U178-03 | 维持技术待证 | L447 e9f2abd2416b | OD178 /evidence_boundaries/2 L541–569 8cabcfcb68b4 | L265 / 12 |
| MyOS2:178:U178-04 | 维持技术待证 | L448 b589ab488a90 | OD178 /evidence_boundaries/3 L570–602 8660d3953c3f | L266 / 12 |
| MyOS2:179:U179-01 | 维持技术待证 | L449 abdb28084fba | OD179 /current_evidence_boundaries/0 L733–773 b693c5f7f138 | L267 / 11 |
| MyOS2:179:U179-02 | 维持技术待证 | L450 0cc598c01621 | OD179 /current_evidence_boundaries/1 L774–814 731c3e534b2f | L268 / 11 |
| MyOS2:180:U180-01 | 维持技术待证 | L451 3133fec74338 | OD180 /new_technical_items/0 L507–545 697552d90a76 | L269 / 11 |
| MyOS2:180:U180-02 | 维持技术待证 | L452 1e5ac38e7ab7 | OD180 /new_technical_items/1 L546–568 26e503ca2de4 | L270 / 11 |
| MyOS2:181:U181-01 | 维持技术待证 | L453 fc4071036f40 | OD181 /new_technical_gaps/0 L799–853 1ec50249dd4a | L271 / 12 |
| MyOS2:181:U181-02 | 维持技术待证 | L454 a8fb768d2d54 | OD181 /new_technical_gaps/1 L854–904 589d566503fe | L272 / 11 |
| MyOS2:182:U182-01 | 维持技术待证 | L455 3837a20a6915 | OD182 /new_technical_gaps/0 L777–793 2b2c5cde6d76 | L273 / 11 |
| MyOS2:182:U182-02 | 维持技术待证 | L456 be5870827e04 | OD182 /new_technical_gaps/1 L794–809 111b38787c92 | L274 / 11 |
| MyOS2:183:U183-01 | 维持技术待证 | L457 3f01bbfacc8d | OD183 /new_technical_gaps/0 L736–754 416366a97e86 | L275 / 11 |
| MyOS2:183:U183-02 | 维持技术待证 | L458 e30ed9816ad0 | OD183 /new_technical_gaps/1 L755–770 f4db8f7a5d4a | L276 / 11 |
| MyOS2:184:U184-01 | 维持技术待证 | L459 6f239d95a7c6 | OD184 /new_technical_gaps/0 L1088–1098 f067e1e05d03 | L277 / 11 |
| MyOS2:184:U184-02 | 维持技术待证 | L460 c60c1a7e7f35 | OD184 /new_technical_gaps/1 L1099–1109 ecd7329838b4 | L278 / 11 |
| MyOS2:184:U184-03 | 维持技术待证 | L461 6495d1c7c5c8 | OD184 /new_technical_gaps/2 L1110–1120 7955c3a7a7f2 | L279 / 11 |
| MyOS2:185:U185-01 | 维持技术待证 | L462 3e721bf4d97c | OD185 /new_technical_gaps/0 L1869–1892 bcd81c7cf655 | L280 / 11 |
| MyOS2:185:U185-02 | 维持技术待证 | L463 070ff0ed5897 | OD185 /new_technical_gaps/1 L1893–1908 3e5c74b88cf8 | L281 / 11 |
| MyOS2:186:U186-01 | 维持技术待证 | L464 1e1352c4a0fe | OD186 /new_technical_gaps/0 L3733–3748 559cc037ee23 | L282 / 11 |
| MyOS2:186:U186-02 | 维持技术待证 | L465 f777259e36b4 | OD186 /new_technical_gaps/1 L3749–3764 742018361e7a | L283 / 11 |
| MyOS2:186:U186-03 | 维持技术待证 | L466 57aac8c9ebc4 | OD186 /new_technical_gaps/2 L3765–3781 deff99067b86 | L284 / 11 |
| MyOS2:187:U187-01 | 维持技术待证 | L467 e99a8a471f3f | OD187 /new_technical_gaps/0 L908–923 171c4102cb71 | L285 / 11 |
| MyOS2:187:U187-02 | 维持技术待证 | L468 8296dba5343a | OD187 /new_technical_gaps/1 L924–939 7017848c1caf | L286 / 11 |
| MyOS2:188:U188-01 | 维持技术待证 | L469 18494559923a | OD188 /new_technical_gaps/0 L930–940 61798bf7a2ff | L287 / 11 |
| MyOS2:188:U188-02 | 维持技术待证 | L470 460b29b1c459 | OD188 /new_technical_gaps/1 L941–951 52a8c694e7f2 | L288 / 11 |
| MyOS2:189:U189-01 | 维持技术待证 | L471 88a5866345aa | OD189 /new_technical_gaps/0 L2126–2160 7d91989865cc | L289 / 11 |
| MyOS2:189:U189-02 | 维持技术待证 | L472 49585ce3c0ed | OD189 /new_technical_gaps/1 L2161–2189 1bdccdb849c3 | L290 / 11 |
| MyOS2:190:U190-01 | 维持技术待证 | L473 71600c3bd0c5 | OD190 /new_technical_gaps/0 L913–928 cf4b5504dec9 | L291 / 11 |
| MyOS2:190:U190-02 | 维持技术待证 | L474 33abc2630ab7 | OD190 /new_technical_gaps/1 L929–943 e1e5e305c849 | L292 / 11 |
| MyOS2:191:U191-01 | 维持技术待证 | L475 74b2b74aad50 | OD191 /new_technical_gaps/0 L1920–1936 b6d773508bb7 | L293 / 11 |
| MyOS2:191:U191-02 | 维持技术待证 | L476 d1df1ee589c6 | OD191 /new_technical_gaps/1 L1937–1951 a0a4c1a9adc5 | L294 / 11 |
| MyOS2:192:U192-01 | 维持技术待证 | L477 47ed4a936290 | OD192 /new_technical_gaps/0 L3353–3399 61ecd11e0dca | L295 / 11 |
| MyOS2:192:U192-02 | 维持技术待证 | L478 1fd2e75fc301 | OD192 /new_technical_gaps/1 L3400–3434 e9505acc85e7 | L296 / 11 |
| MyOS2:193:U193-01 | 维持技术待证 | L479 1177e0b4c296 | OD193 /new_technical_gaps/0 L266 a9a5c78a2bc6 | L297 / 11 |
| MyOS2:194:U194-01 | 维持技术待证 | L480 ffb608b19a4d | OD194 /new_technical_gaps/0 L315 68bcd3d05fbc | L298 / 11 |
| MyOS2:195:U195-01 | 维持技术待证 | L481 cbb9981a7d01 | OD195 /new_technical_gaps/0 L233 3ac724bd08d8 | L299 / 11 |
| MyOS2:196:U196-01 | 维持技术待证 | L482 5f25211c8204 | OD196 /new_technical_gaps/0 L175 93e9c6b2e554 | L300 / 11 |
| MyOS2:197:U197-01 | 维持技术待证 | L483 05d6d07b93e0 | OD197 /new_technical_gaps/0 L252 44a31fb5f001 | L301 / 12 |
| MyOS2:198:U198-01 | 维持技术待证 | L484 aeee7ca2d1d4 | OD198 /new_technical_gaps/0 L418 9850985475bc | L302 / 14 |
| MyOS2:199:U199-01 | 维持技术待证 | L485 60a740ef4614 | OD199 /new_technical_gaps/0 L170 48c16976fc83 | L303 / 13 |
| MyOS2:200:U200-01 | 维持技术待证 | L486 ca9b7df569f9 | OD200 /new_technical_gaps/0 L166 cbcc3514c58f | L304 / 9 |
| MyOS2:201:U201-01 | 维持技术待证 | L487 0e2374d09935 | OD201 /new_technical_gaps/0 L174 c6c452515dd3 | L305 / 10 |
| MyOS2:202:U202-01 | 维持技术待证 | L488 47756a48019d | OD202 /new_technical_gaps/0 L148 871cf9a129ed | L306 / 9 |
| MyOS2:203:U203-01 | 维持技术待证 | L489 eef2d8b40498 | OD203 /new_technical_gaps/0 L152 e3c29607255d | L307 / 11 |
| MyOS2:204:U204-01 | 维持技术待证 | L490 3b7d2e1de297 | OD204 /new_technical_gaps/0 L158 84abf0e32ef0 | L308 / 12 |
| MyOS2:205:U205-01 | 维持技术待证 | L491 5fa8a4cf2c39 | OD205 /new_technical_gaps/0 L167 e8652db29612 | L309 / 12 |
| MyOS2:206:U206-01 | 维持技术待证 | L492 e83bac72e167 | OD206 /new_technical_gaps/0 L683 7e915d0869d8 | L310 / 12 |
| MyOS2:207:U207-01 | 维持技术待证 | L493 bc154ff5e7b3 | OD207 /new_technical_gaps/0 L1209–1328 8ed20b9ab9c6 | L311 / 10 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | L494 3040fc33501b | I226 原行六列 | 签词 L190 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | L495 e4f27a13b39d | I226 原行六列 | 签词 L191 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | L496 4c5f95d4353a | I226 原行六列 | 签词 L192 |
| MyOS2:208:U208-01 | 维持技术待证 | L497 76a7e055f1e9 | OD208 /history_records/129 L5841 dfd7258f4f33 | L312 / 10 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | L498 b061a66c9510 | I226 原行六列 | 签词 L194 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | L499 76bab1ee7228 | I226 原行六列 | 签词 L195 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | L500 82587a556ccd | I226 原行六列 | 签词 L196 |
| MyOS2:209:U209-01 | 维持技术待证 | L501 3424c659a13a | OD209 /new_technical_gaps/0 L1210 3e8e152ad43e | L313 / 9 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | L502 7116b74fbfbb | I226 原行六列 | 签词 L198 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | L503 483ad874d03c | I226 原行六列 | 签词 L199 |
| MyOS2:210:U210-01 | 维持技术待证 | L504 e0f674557834 | OD210 /new_technical_gaps/0 L187 dc942d988a7c | L314 / 10 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | L505 ed5478c59a4d | I226 原行六列 | 签词 L201 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | L506 53846cb963a2 | I226 原行六列 | 签词 L202 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | L507 e251f070abd8 | I226 原行六列 | 签词 L203 |
| MyOS2:211:U211-01 | 维持技术待证 | L508 85414caa3a01 | OD211 /new_technical_gap L201 21e8c5561356 | L315 / 10 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | L509 fe85f1d86873 | I226 原行六列 | 签词 L205 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | L510 d4f608a50a93 | I226 原行六列 | 签词 L206 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | L511 edef5d6cf496 | I226 原行六列 | 签词 L207 |
| MyOS2:212:U212-01 | 维持技术待证 | L512 4db89c94efe3 | OD212 /new_technical_gap L505 619b032fd771 | L316 / 11 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | L513 e58b13c26af1 | I226 原行六列 | 签词 L209 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | L514 a28e452b55af | I226 原行六列 | 签词 L210 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | L515 2b692ec1fc4b | I226 原行六列 | 签词 L211 |
| MyOS2:213:U213-01 | 维持技术待证 | L516 f8fc5eb282a6 | OD213 /new_technical_gap L1976 3bf4e4068767 | L317 / 10 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | L517 ed8f68cf34c1 | I226 原行六列 | 签词 L213 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | L518 fc1c5f74ad19 | I226 原行六列 | 签词 L214 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | L519 e339c8b703fd | I226 原行六列 | 签词 L215 |
| MyOS2:214:U214-01 | 维持技术待证 | L520 974036b923ed | OD214 /new_technical_gap/gates L3200 7c7ff8eb5892 | L318 / 10 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | L521 3c0053f4df07 | I226 原行六列 | 签词 L217 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | L522 c92078ff6624 | I226 原行六列 | 签词 L218 |
| MyOS2:215:U215-01 | 维持技术待证 | L523 63a1e4862f17 | D215 /new_technical_gap/gate L4917 694ff0864d25 | L319 / 10 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | L524 65af301941c7 | I226 原行六列 | 签词 L220 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | L525 4a028e89c984 | I226 原行六列 | 签词 L221 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | L526 28871d2dea76 | I226 原行六列 | 签词 L222 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | L527 bd16c63cf93c | I226 原行六列 | 签词 L223 |
| MyOS2:216:U216-01 | 维持技术待证 | L528 93abafe08025 | D216 /new_technical_gap L3735 f5251389869a | L320 / 11 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | L529 dd6df1abf9b6 | I226 原行六列 | 签词 L225 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | L530 0d013ed126f2 | I226 原行六列 | 签词 L226 |
| MyOS2:217:U217-01 | 维持技术待证 | L531 50d9f67f38ef | D217 /new_technical_gap L117 7bfa733e546e | L321 / 14 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | L532 087023cba558 | I226 原行六列 | 签词 L228 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | L533 9418577f0941 | I226 原行六列 | 签词 L229 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | L534 6e587de99386 | I226 原行六列 | 签词 L230 |
| MyOS2:218:U218-01 | 维持技术待证 | L535 a9b75c9bb68a | D218 /new_technical_gap L461 4f0134a95f8c | L322 / 15 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | L536 752fb0ca5e4a | I226 原行六列 | 签词 L232 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | L537 ce76bf83074d | I226 原行六列 | 签词 L233 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | L538 47f2387f1e4e | I226 原行六列 | 签词 L234 |
| MyOS2:219:U219-01 | 维持技术待证 | L539 d5dc3e73f120 | D219 /new_technical_gap L469 c4fbd28055fc | L323 / 15 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | L540 0a6d81190dfe | I226 原行六列 | 签词 L236 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | L541 50fb2276a12b | I226 原行六列 | 签词 L237 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | L542 0011da878cae | I226 原行六列 | 签词 L238 |
| MyOS2:220:U220-01 | 维持技术待证 | L543 514a355878dd | D220 /new_technical_gap L118 1f37f2fb67bd | L324 / 15 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | L544 e614630185aa | I226 原行六列 | 签词 L240 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | L545 731429a4592e | I226 原行六列 | 签词 L241 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | L546 669116b0a933 | I226 原行六列 | 签词 L242 |
| MyOS2:221:U221-01 | 维持技术待证 | L547 a79ef6081ea8 | D221 /new_technical_gap L302 f2f9f8742b97 | L325 / 20 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | L548 05f7c6efceb6 | I226 原行六列 | 签词 L244 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | L549 c7908ef5a827 | I226 原行六列 | 签词 L245 |
| MyOS2:222:U222-01 | 维持技术待证 | L550 bb5c490b6c67 | D222 /new_technical_gap L367 83d85f2133a7 | L326 / 20 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | L551 90802e770c5a | I226 原行六列 | 签词 L247 |
| MyOS2:223:U223-01 | 维持技术待证 | L552 6101871d5c75 | D223 /new_technical_gap L395 7aa15f6b03a5 | L327 / 22 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | L553 708230e53cb1 | I226 原行六列 | 签词 L249 |
| MyOS2:224:U224-01 | 维持技术待证 | L554 66c6fbb13f5b | D224 /new_technical_gap L416 6e3d503a5491 | L328 / 22 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | L555 c4ac6c5915a5 | I226 原行六列 | 签词 L251 |
| MyOS2:225:U225-01 | 维持技术待证 | L556 47eede5c1d3d | D225 /new_technical_gap L40 f7ae2f8afa7d | L329 / 22 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 本次签闭 | L557 b28ac1c5bc4e | I226 原行六列 | 签词 L253 |
| MyOS2:226:U226-01 | 本批新增技术待证 | L558 1dd4551ebdfa | D226 /new_technical_gap L43 bc1f93b071ab | L43 / 22 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 本批新增开放文档 | L559 69e790e8f684 | I226 L228–236 | 独审首登 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 本批新增开放文档 | L560 3d0ae9fdd067 | I226 L238–246 | 独审首登 |

53 份实发首次登记 D 文件如下。每个相对文件均以 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 为前缀，链接直接给原版本。原签实有字段的精确键、类型、原值与物理行由 D226 L49 的 /original_source_signatures/<代号> 返回，以 R226-02 的两条精确键补正 D225。D226 自身原签键在 L338。签署时间与独立首登时间各按真实原键保留。

| 原件 | 固定提交 | 前缀下的相对路径 | 原 Blob / 文件 SHA | 实有原签行 |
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
| D226 | 24f58445072b | [kernel-workqueue-idle-threshold-226/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml) | bd9fe22ce6c9 / 49286b5fe879 | 338 |

174–225 的 75 个原门分布于 52 份 D，886 个直接根字段、441 个实际签署字段、306 个角色路径、724 个布尔/零/空原值和 106 个同级见证分别定位到物理原件。D226 L255–329 每笔的 root_fields、original、original_role_paths、original_role_missing、original_parent、explicit_boolean_zero_empty、sibling_witnesses 及 original_time_availability 给各自精确键和出处。继承时保留实际类型、数组顺序、缺键、空值、原签人、证据范围和重开条件；签字段按上段补正，分开记文件署名和首登。U214 的 gates 和 U215 的 gate 连各自外层及 12 份同级见证，U216 的 28 份见证及缺独立首时，U217–U225 各六份。U226 新增 22 个根字段与六份见证，故总 76 个技术门，直接字段合 908，所需初门原件 53 份。

U226 技术样本原笔在 FIRST226 的 frozen_sample_origins，实发详格在 D226 L331–336。依序 A P02/P04/P05、B P02/P04/P05，对应 E226 L121–136、138–153、155–170、172–187、189–204、206–221。每样依 fixture_origin 与 cells/origin 重取 A 或 B 的 10 格，B 另取 cells/arrow。首笔格见证给 takes、direction、actual_value_sha256_short12，D 的 value 给原详格，二者按相同语义及原字节比对。D226 待证根的 frozen_sample_origins 同 FIRST226 全值，样本顺序和两图身份逐一保留。

历史冻结、独审后四数、226 和将来 227 的账应各占独立记录。D226 /historical_ledger（L53–62）每项有旧冻结和具名签署的原定位，I226 L350–359 交叉核同。

| 批 | 作者实冻 | 当时具名独审后 | D226 导航及含尾 SHA | 独审原定位 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | L53 ce3dde8407d5 | I226 L350 |
| 217 | 94/3/67/164 | 97/3/67/167 | L54 5af48ead9f38 | I226 L351 |
| 218 | 97/3/68/168 | 100/3/68/171 | L55 fd1ef91fe305 | I226 L352 |
| 219 | 100/3/69/172 | 103/3/69/175 | L56 80a55e7fa7bf | I226 L353 |
| 220 | 103/3/70/176 | 106/3/70/179 | L57 a01cc5fcc44c | I226 L354 |
| 221 | 106/3/71/180 | 109/2/71/182 | L58 c8da04856532 | I226 L355 |
| 222 | 109/2/72/183 | 111/1/72/184 | L59 709ec549edbb | I226 L356 |
| 223 | 111/1/73/185 | 112/1/73/186 | L60 3eaa2643bf76 | I226 L357 |
| 224 | 112/1/74/187 | 113/1/74/188 | L61 278f381c9fbe | I226 L358 |
| 225 | 113/1/75/189 | 114/1/75/190 | L62 2d2ce748b7c2 | I226 L359 |
| 226 | 114/1/76/191 | 115/2/76/193 | L32 6f0932a03a7b，L337 71a9aeea8e87 | I226 L248、557–560、685 |

历史图及签闭处置继续沿 D226 L50 的 graphs、R224、R223、R222，L51 的 R225_01_record 与 I226 L183–224、338–345。223 原图及 224 对 223 的 16 格/图补正，各图 72/32/40/32、三样 27/12/15/12；224 自己是 72/36/36/36、27/13/14/13；225 是 72/30/42/30、27/11/16/11；226 是 90/54/36/54、30/19/11/19。R224 的旧 T/E 五处消费和确切时标沿 225 新件与 I225 原签，R223/D00-223、R222、R224/D00-224、R225/D00-225 依原签维持。只在具体消费这些事实的新件记录直接固定路径、键、物理行与含尾摘要。


## 六件交付、验收及下一停点

唯一结果前缀为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/。每件登记 task_id、track_id、followup_id、阶段、证据级别、状态、作者正式身份、原生 UUID、可见配置与 UNATTESTED、上海实签时、base_snapshot、inputs_read、source_versions、source_ranges、确切消费键与 open_questions。M、T、E 用 YAML 头，A、D 用 YAML 原字段，B 用可解析的头注释。每个事实从本件直达原相对路径、完整 ref 与固定提交或已冻原件、实用原行、字段、含尾摘要及用途，导航与实取分别列。可共享同一版本字典，各件写自己实际消费的键。

| 件 | 新原件和验收入口 |
| --- | --- |
| MANIFEST.md | M 最后签订，列六件用途、先签五件的真实原签键/行/时、作者 G00、P1/P6/P13、发表门及本件 R226-01 补正。冻结账与新增取数直接回 D 的实有键。 |
| kernel-e820-map-labels.md | T 给八表、逐项类型/区间/级别/模板/实参和两路互核，计 guard、字段、请求和局部状态。本件独立补 R226-01，引用本批实登时直达实际根和首时。 |
| facts-and-boundaries.yaml | A 从 C 控制流独立作机器可读图。八个表、15 种候选边、120 个可解格，含有序多次、零取原因、首末数、实读实写、级别、参数和真实源。 |
| kernel-e820-map-labels-paths.dot | B 以类型词典及序列关系作独立 DOT 模型。15 条实箭头各带专属 edge_id 和八表独立可解属性。共享端点和两类落入的不同入口分别留图。 |
| deferred-findings.yaml | D 将 193 条具名签词、76 首门和 53 首件定位逐项保留。另设两条有类型的 D225 原签字段入口补 R226-02，记录 M、T 的补正范围及待独审。以索引保存原门角色、原布尔/零/空、原见证和时态。 |
| evidence.md | E 给七个逐字窗、两图冻结双摘要和签时、六个 15 格实取样本、实箭头及 P13。重开 D、T 的真实冻结字段和实用行；新 M/T 的补正仍各在本人消费件。 |

冻结顺序为 A、B，分别重开真实签行、双摘要、八表及三份样本；如确需新增技术门，作者本人先作独立首次登记，再 D、T、E、M 顺序成形并从成品另次回读。后签件才可直接消费前件的实有原时标。D 先于 M/T 时只登记待补的责任和条件，不引用以后才出现的行号、摘要、完成时标。用相对固定定位或一次版本字典维持可重开性，避免在同一历史项递归复制历史导航或旧原文。

若确有新门 U227-01，应先辨明 80 等历史证据门是否已覆盖新增问题，再登记本人首时、UUID、客户端配置、授权、实际缺证、静态/实际界线和下一具名复核条件。两种结果的预测不能代替 D227 自身的实际计数、首登或签名。候选实证题是指定构建中的枚举表示、可变参数类型和实际宏定义；若拟作运行判断，则需 Owner 另授且有同一有效表的非敏感输入、实际请求次序和可核对的接收记录。硬件内存图、控制台呈现和运行成功须有对应原证。

G00 核实际作者绑定、同轮三份发行原件、首个合规预检的原生时点、两 PR 状态/正文/讨论、分页至空、双分支完整树、前缀为空、已有唯一回执、发布锁与在途。PR16 对应 refs/remotes/origin/agent/MYOS2-LEAD-002，PR17 对应 refs/remotes/origin/claude/dazzling-cori-q0dnyt。常规续办按本轮实际最新快照核差，旧 SHA 作为比较点。227 的实际 G00 与 G04 由届时角色原处取得。

P1 六件、评论和摘要分别查私有路径及连续 40 位十六进制。P2/P6 逐槽重切 1–5 个物理原行。P3 核 time、当前 direct master 与历史 master 的全 ref、提交、取回树、旧项保存；两份金丝雀见上表，time 和 direct master 两处各同 Blob，历史 master 两处各异。核直接 master 公约 §1 第 2 条整行。P4/P11 查真实定义、旧题和确切消费。P5 保留实际构建未知。P7/P8 每个历史根与具名签行能重开，缺证项按原门重启。P10 对六件做静态解析。G01 标定对象、有效域与原行，G02 按八表核双路结果，G03 作者签成品、自检并经 X17 发表，G04 作者在本人原处核回实际版本后停笔。P12 按案、按边、每图和三样逐级从最终物理格加总，另算实际语义读取、请求和写。P13 各席仅取本席已发生的原生 token_count，缓存包含于输入、推理包含于输出。

若独审判定文档退回，先保留各项限定 ID、原错误消费窗及单独判闭条件。仅由 X17 同轮发表 226 裁定、检查点和本合同并核实发评论；对已发六件依固定/活动 Contents、API Blob、旧对象和作者 G04 回执确认。新题另行实派后才有作者 G00、六件和发表后的 G04。处于阶段 2，完整本地 P9 与项目运行 NOT_RUN。工作限于固定原字节与普通值；编译、预处理、链接、Graphviz、实机、VM、真实 I/O、安全测试和密码分析均在本批范围外。

直接 master 公约 §1 第 2 条取自 CONV L6。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

公开成品的路径和唯一可写前缀服从该原句与本工单的特定授权，后台作者、独审和设计的私有成品由 X17 依工作令实际发表。比较两处金丝雀时，time 对直接 master 的相等按相同 Blob/整行报告，历史配对另核双方目标行各自命中以及对侧旧串在指定行零命中。


## 设计席实读与签署

本席 MYOS2-LEAD-002-CODEX-DESIGN-227 实读现行 28 项，13 段完整返回后分别确认。末段原生事件 97，读账完成事件 102，末行是 FULL-RULES.md L572。项目 16 项，MA 1.1-r10.359 及接收配套、Mne 指定段如下。

| 项 | 逻辑路径或包内成员 | 实际行 | 原文件 SHA 前12 |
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
| 26 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 README.md | 1–19 | 2022395d8ee4 |
| 27 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 archive/agent-guidance/norm-candidates/README.md | 1–94 | 8a04c2610fe0 |
| 28 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 FULL-RULES.md | 1–572 | c875594cc212 |

本席 P13 取得事件 403，UTC 2026-12-20T15:57:06.446Z，原生 JSON 事件内容 SHA（不含日志行尾）870e8d2d4069。累计输入 7067228（其中缓存 6661374），累计输出 34889（其中推理 5854），合计 7102117。截至该事件的单次输入峰值 243637，报告上下文窗 258400。此为已发生的事件样本。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-227　01a29421-a97d-7941-b2fa-9731eb3b38a4　gpt-6.2-astra / max　UNATTESTED　2026-12-20T23:57:41.145+08:00（上海）。
