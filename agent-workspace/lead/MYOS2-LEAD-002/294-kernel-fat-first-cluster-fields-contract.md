---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224
batch: 224
packet: 294
record_type: successor_analysis_contract
evidence_class: 固定源码、实发执行六件、已采纳独立原签与接续设计
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-224
designer_task_id: 01a29395-398c-7671-835b-46c6983bcd6b
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-20T21:23:55.100+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: f87b6085b1a0
previous_lead_short12: d5076b113920
phase: 2
status: final
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
actual_223_exec_G04: PASS
actual_223_lead_G04: PENDING_POST_PUBLICATION
inherited_D00:
- R223-01
adopted_223_review_sha256_short12: 66d7db4ed521
open_questions:
- R223-01 和 D00-223 等候后继具名独审按本合同验收。
- 73 项技术待证分别保留首登原门。实际构建选体、运行和介质状态需独立授权及证据。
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
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz
- agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-function-coordinates222-reviewed-pending-signal-selection223.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md
- mykernel/include/linux/fs/fat.h
- mykernel/fs/fat/namei_vfat.c
- mykernel/fs/fat/myos_fat32.c
- mykernel/fs/fat/myos_fat32_namei.c
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/include/linux/fs/fat32.h
- mykernel/include/linux/fs/fs.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/lock_IPC/signal/signal.c
- mykernel/lock_IPC/signal/signal_types.h
- mykernel/sched/task/task_types.h
- mykernel/include/uapi/asm-generic/signal.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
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
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md
signed_local_receipts:
  I223: 66d7db4ed521
  dispatch: 8500b473daa6
  owner: 8634d134f8c5
  personal_28: 24c26cad4e0e
  adopted_review_handback: 31a8000faccf
  author_stop: e3209b205ae7
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_P6: 0/0/0
---

# 第 224 批合同 · FAT32 短目录项的首簇字段

一个短目录项把首簇号分存在两个不相邻的 16 位成员中。新建短项、更新已有项以及从已有项回读，使用这两个成员的方式不同。第 224 批用同一套 32 字节布局追踪三种情形，核最终首簇号、原高四位、文件大小和实际写过的字节。结果只覆盖给定内存对象和源码表达式。

## 原令、前批裁定与生效点

工作令第 30、31 条和 Owner 在 X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 的十批授权适用。五批推进、二十批交接源自 01a277b3-3e3d-7212-8fe0-8889d75dea13。后决 01a292e0-9c08-7712-8a1e-d523b46a25ff 涉及命名。仅现有订阅。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调和发表。

223 作者 MYOS2-LEAD-002-CODEX-EXEC-83（01a29372-96a7-74a2-855e-ebb2352adf91，gpt-6.2-sol / max）在 exec f87b6085b1a0 交六件，唯一父 bff88e261b48 的 2662 项保全，新增六件至 2668 项。X17 于上海 20:56:30 完成执行侧 G04，作者于 20:57:23 另取 G04，20:57:52.388 署 READY_FOR_MAINLINE_REVIEW / STOP_WRITING，当时主线验收 PENDING。 [223 任务回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7886769955) [223 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7887083296)

独审 MYOS2-LEAD-002-CODEX-REVIEW-223（01a29388-0050-7c21-9f0f-dfa86ec67c02，gpt-6.2-astra / max）于上海 21:11:26.229 签署 I223。X17 已采纳有界技术结论 PASS_BOUNDED_SOURCE_MODEL 和正式结论 RETURN_DOCUMENTATION。八案返回 0、2、4、11、2、7、64、0，两图各为 72/32/40/32，作者与独审 P6 各 6/6/0。R222-01 已签闭，D00-222 结清。唯一开放文档为 R223-01，D00-223 仅含该项。审后 112 闭、1 开、73 技术待证，共 186 项。 [同轮 223 裁定](reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md)

本设计采用三席分离。本人 MYOS2-LEAD-002-CODEX-DESIGN-224（01a29395-398c-7671-835b-46c6983bcd6b）可见 gpt-6.2-astra / max，各席后台 UNATTESTED。设计冻结时本窗 2/5、本代 2/20、X17=2。须由 X17 实发含 I223 的裁定、检查点与本 294 号合同，完成该次 lead G04 后才计 3/5、3/20、X17=3。224 在本窗中段。期望作者编号 EXEC-84，实际作者与独审均待实派，224 首次 G00 为 NOT_TAKEN。

## 本人实读与题目增量

本人亲读第 31 条所列 16 项项目规范、MA 1.1-r10.359 共用全文和配套、Mne 适用段。28 项共 13 次完整分段返回，末项 L572 在本席原生序号 95 返回、另次确认。固定 lead d5076b113920 同轮的 293 合同（889 行）、222 具名裁定含独审（738 行）和检查点（175 行）均全文重开。本席原生返回序号依次为 120/125/130/135、140/145/150/155 和 176。另从采纳记录核 I223 原件，662 行的四次返回为 181/186/191/196。亲取 exec 提交六个 Blob，与冻结发表候选逐字节核同。另读 A 键、B 真箭头、D/E 见证和首登入口。

34 批证据已经引过解码表达式，38 批记录超级块操作绑定，57 批解释目录创建时两个短项的目标簇，187 批处理短别名校验，218 批处理属性与模式。这里要求两种生产方式与独立只读样本在同一字节布局下对照，包括高四位的来源、大小字段的写入次序、旧值与新值相等时的写入以及 16 位边界。检索限固定 lead d5076b113920、exec f87b6085b1a0 两棵 agent-workspace 文本树，区分大小写，按整词统计含词文件。 [T57 L65–76](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md#L65-L76) [E34 L390–394](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md#L390-L394) [E38 L257–264](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md#L257-L264) [C187 L250–256](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L250-L256) [C218 L279–284](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md#L279-L284)

| 标识符 | lead 文件 | exec 文件 |
| --- | --- | --- |
| fat_set_start | 0 | 2 |
| fat32_write_inode | 1 | 1 |
| starthi | 1 | 2 |
| FAT32_lookup | 11 | 35 |
| vfat_build_slots | 3 | 11 |
| MSDOS_DOTDOT | 0 | 1 |

## 题面、类型与可比对象

按给定 x86_64 小端 LP64、8 位字节、16 位 unsigned short、32 位 int 以及 64 位 long long 分析。U L171–194 的 msdos_dirent_s 有 packed 属性。短项成员依声明顺序编号。L186 声明 starthi，L188 在同一声明中依次给出 time、date、start，L192 声明 size。长槽是 U L196–214 的另一结构。LT L25–34、U64 L20–34、I64 L13–21 提供字段宽度和非 __CHECKER__ 候选类型，F L106–110 给出 u64 first_cluster 及条目位置类型。FS L582 和 TY L61–63、PXT L89 给出 i_size 的 loff_t 路径。实际编译选体待证。

每案独立设两个完整、有效且已初始化的 32 字节短项。下标 j 为单条目内从零起的字节号。初始条目 0 的字节为 0x20+j，条目 1 为 0x60+j，再只在选定项内按表用小端值覆盖 starthi、start、size。索引保持在两项以内。两项与涉及的私有 inode 对象均稳定、有效且分离。作者从声明累计各成员宽度，写出字段的零起偏移、跨项步长、四个簇字节及四个 size 字节的绝对槽号。对象是抽取出的字段测试夹具。

F 表示已到达 V L190–191 的短项尾段，de 已指向指定项，cluster 为表内非负 int。按 H L287–291 的内存赋值，再按 V L191 清零 size。记录 V L190 的两个实参、H L288 的形参类型与两个不同的左值。V L153/176 是不同上游指针来源，本题在公共尾段给出 de，保持导航身份。W 表示已有指向两个短项的正确 buf，以及本题给定索引、非根 finode 和 i_size。只从 W L401 的元素地址赋值开始，核 W L404–406 的三个写点。R 表示现成短项，生产语句零次。F/W/R 将所得选定项交给独立的回读投影，前提是 N L74 的 tmpde 和 finode 均有效。三段的串接是合同的纸面对照，不主张一次内核调用链。

N L74 只写 finode->first_cluster。作者逐处列出 starthi 和 start 的整数提升、左移、或、掩码以及向 u64 赋值。所给高字在读回时均低于 0x8000，所有该移位的结果可由 32 位有符号 int 表示。W L405–406 的 first_cluster 为 u64，H L289–290 的 cluster 为 int，两个来源分别核转换。N L86 的另一用途、V 的名称处理、W L399–400/L408–409 的传输边界、H L278–285 的注释和 U 的字段说明仅作界限。题设选入列在夹具栏，候选配置列在配置栏，字段出处只登记实际执行表达式。

| 案 | 入口 | 项下标 | 原 starthi | 原 start | 原 size | cluster 输入 | i_size 输入 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | F | 0 | 2034 | bbaa | 12345678 | 00000000 | — |
| C02 | F | 1 | 0234 | abcd | 00000000 | 0000ffff | — |
| C03 | F | 1 | 4234 | abcd | 01020304 | 00010000 | — |
| C04 | W | 0 | 23ab | 12ab | 01020304 | 01234567 | 00012345 |
| C05 | W | 0 | 53ab | 12ab | 01020304 | 01234567 | 00012345 |
| C06 | W | 1 | 0123 | 4567 | 00012345 | 01234567 | 00012345 |
| C07 | R | 1 | 0123 | 4567 | 10203040 | — | — |
| C08 | R | 1 | 5123 | 4567 | 10203040 | — | — |

表内字段均为十六进制，下标为十进制，横线表示该路径无此实参。每次实际写要分别记下左值类型、旧值、右式类型、转换后新值、被赋值字节集合与数值实际变化的字节集合。单列相邻项全部 32 字节，以及选中项中位于两个簇半字之间的四个时间/日期字节。F 和 W 各按本函数体的语句顺序，N L74 中两个操作数只列数据依赖。R 的生产次数、写掩码与已有非零数据并列。

一路从 C 表达式和类型算两成员、size 及读回 u64。另一路从声明布局和原始测试行直接构造两条 32 字节序列，按 256 的位权拆分/重组，再以两个 16 位数位和十二个有效高位独立复算。B 从第二路形成，禁用 A 的输出作输入。逐案对比步骤、寻址、字段与最终簇号。说明 C02/C03 的低字边界、C04/C05 的同一簇输入与不同原高四位、C06 的赋值次数和变化数、C07/C08 的已有不同高字与解码关系。上述问题留给实派作者计算。

## 当前两图与样本

| 边 | 尾节点 | 首节点 | 实取条件 | 对应动作 |
| --- | --- | --- | --- | --- |
| E1 | fresh_input | fresh_low | F | V L190 调用与 H L289 写低字 |
| E2 | fresh_low | fresh_high | F | H L290 写高字 |
| E3 | fresh_high | ready | F | V L191 清零 size |
| E4 | update_input | updated_size | W | W L401 取条目地址。L404 写 size |
| E5 | updated_size | updated_low | W | W L405 读取私有簇号并写低字 |
| E6 | updated_low | ready | W | W L406 读取原高字及私有簇号，写高字 |
| E7 | existing_input | ready | R | 合同夹具给出已有记录，源码生产语句计零 |
| E8 | ready | two_words | 三种 | N L74 两个成员作为操作数，实参取自选中项 |
| E9 | two_words | first_cluster | 三种 | N L74 组合、掩码并赋给 u64 左值 |

两图各有八案、每案九条候选关系，共 72 格。E7 是夹具到读入状态的关系，实取时只计一条关系。把合同输入行登记为夹具来源，源码生产语句、实际内核写行及写次数均为空列表或零。E8/E9 分解同一表达式，各自列字段和用途，并在作者账上只认一个 finode 赋值。每格包含条件、定义与初值、地址赋值、实际消费和结果、对应字段类型及取次。每个字段可指向同件的去重行窗字典。未选择的关系保留原因、零次、空实源、空值和空实际来源行列表。实际写零要保留数值零。

A 从字段表达式建有向键。B 独立按字节和数位重算，保留上表九条可解析的 DOT 真箭头、尾首节点及箭头下各八个案例属性。按案例及按边分别合计候选/选中/零取/取次，再分别对全图核和。C03、C05、C08 覆盖三个入口。冻结后在 D、E 各为 A/B 三案登记六份见证，逐一指向各自图中的夹具和九格。D 的结构化引用、E 的独立回读可用“版本、键、物理行、行摘要”重开，厚表留在所属原图。

## R223-01 单独补正与签闭条件

223 退回的是两图对入口证据的标注。每图八个实取 L1、四个实取 L4 把 S L123–124 标成读字过滤。其格内记录 int 零初值与 ulong 过滤值，却缺少 S L120 和 L121 的直接出处。每图另有四个零取 L4。原件保持冻结。224 在 A、B、D、E 各设明确的 223 历史增补区，保留原入口的已用值、类型、指针去向、字段和定位，以逐格补正与独立重算承接。

从固定 exec f87b6085b1a0 的 A、B 重开同一 N01–N08 夹具。A 原键 /projections/Nnn/L1 或 L4。B 先从 L57 的 private_fields → private_ready、L87 的 shared_fields → shared_ready 读实际尾首，再取 L1.Nnn、L4.Nnn 属性。下表每栏为原属性的物理行和含行尾的 SHA-256 短12。224 增补须同时给出补正后本图的真键/箭头、属性行和摘要。两个版本均可回到相应原始字节。

| 223 案 | A L1 | A L4 | B L1 | B L4 | 各图 L1/L4 次数 |
| --- | --- | --- | --- | --- | --- |
| N01 | 48 · 476a78b2df11 | 51 · fae48edbd5eb | 58 · f988d278ece7 | 88 · 68094e0731f7 | 1/1 |
| N02 | 58 · 2a39ce5e48c8 | 61 · 42ed16cb9a6b | 59 · 88b33437882b | 89 · c3746f30460a | 1/0 |
| N03 | 68 · 56932600a57a | 71 · 4293606e6867 | 60 · bf611ba23a52 | 90 · 4856a4bbfb4f | 1/0 |
| N04 | 78 · cef65e420bf0 | 81 · c60649863af4 | 61 · d25ba6db95a2 | 91 · c9f048b4e40f | 1/0 |
| N05 | 88 · a656ed1f929b | 91 · 651540c11be6 | 62 · 17a50d39830e | 92 · 02e39f00adf8 | 1/0 |
| N06 | 98 · 1588ce03a4da | 101 · 6fae47f06d9c | 63 · 102b561a98aa | 93 · 07a03aac3e69 | 1/1 |
| N07 | 108 · 09e32a06aec0 | 111 · 5d8fccd45887 | 64 · e24fe1de8ad5 | 94 · a66d23759754 | 1/1 |
| N08 | 118 · ecfbcdd3a891 | 121 · d7b06e3c5b93 | 65 · 0535de6431a7 | 95 · a63e703b7740 | 1/1 |

逐处填写五个对应关系。S L120 为 i、x 的 ulong 和 s、m 的 ulong 指针声明。S L121 定义 int sig 并赋 0。S L123 取 pending->signal.sig 的数组地址赋给 s。S L124 取 mask->sig 的数组地址赋给 m。S L130 才解引用两个指针、按位反相屏蔽字、按位与并写 x。L126–129 的说明和 L131–135 后继择优有各自用途。逐格给出所选 pending、原 mask 身份、初始 sig、两原字、反相字和过滤后的 ulong，绑定 actual_source_lines、definition_lines、value.next_signal_initial 及各自取数行窗。A、B 各自的来源索引 source_ranges.S 同时纳入 L120 和 L121 并标明用途。S L215 是内层调用，L230/L236–237 标定私有调用，L238 判回落，L239–241 标定共享调用。ST、TT 与 SIG 分别支持结构字段和数组定义。附上真正影响每一格的出处。

N02–N05 的 L4 在两图均为零取，不产生任何该次局部值、地址赋值和首字读取。实取而过滤结果为零的格保留实际原字、过滤结果 0 及出处。核全图时其余七条边复用 223 固定真键和行摘要。历史增补增量只替换有明确缺口的字段并附定义定位。独立保存 A 和 B 每图各 16 格的原/新增行映射，按案例验八实取 L1、四实取 L4、四零取 L4，再核八案终点和返回。

| 原图／案 | 夹具行 | D223 行 · 短摘要 | E223 行 · 短摘要 | 该案四数 |
| --- | --- | --- | --- | --- |
| A N03 | 40 | 389 · c3ef25f82f5c | 184 · 4d2c2a1701ba | 9/4/5/4 |
| A N06 | 43 | 390 · 4d6f7d0ee40a | 192 · b42f294f8925 | 9/5/4/5 |
| A N08 | 45 | 391 · a9bdf58fa557 | 200 · ea9e00e62d5f | 9/3/6/3 |
| B N03 | 51 | 392 · 8893cbec1c4c | 208 · 1f03cccbde3d | 9/4/5/4 |
| B N06 | 54 | 393 · e9d7a17a6488 | 216 · d6920615467e | 9/5/4/5 |
| B N08 | 56 | 394 · 7edfa3909e8a | 224 · 3f38a95457cb | 9/3/6/3 |

六组 223 D/E 见证各有九条关系。224 在本图对 N03/N06/N08 的每一格登记旧夹具、原图键/属性、原 D/E 行、补正行和用到的字段差量。正样本中的实取入口每图为 1+2+2，N03 的零取共享格仍可核。固定 223 原图及补正后的 223 模型分别按案、按边合计，每图 72/32/40/32，每图三案 27/12/15/12。表中两个不同图的属性行由各图自己读取。以上 223 关系统计与 224 新题独立。

224 作者只登记“已补正，待独审”，作者签闭 0。另一位实派具名独审须从两张冻结原图起步，核源行角色和类型，逐格核两图原键、箭头方向、全部 32 个新旧入口配对及六组 D/E 九格，再分别复算全图、三案、终点和返回。通过时由该独审逐项签 R223-01，并据此清 D00-223。任一项读不到、类型错配、命中注释或证据不全，列具体案、边、字段与缺口，维持开放或依规退回。R222-01、D00-222 保留 223 旧签。

## 原签与技术首登的可重开索引

I223 原件 135559 B、662 LF，短摘要 66d7db4ed521，签署行 L662 的含尾摘要 4f71a7882651。未来从与本合同同一实发提交的 223 裁定中唯一定位整段原件，按实发字节测出起始字节与行偏移。核内表头 L320–321 的 147 B、1ff458e32c91，以及正文表 L322–507 的 24908 B、602f2ece3b94。外行＝内行＋实测行偏移。每行用 UTF-8 原始含尾字节校核六列，顺序依次为限定 ID、本席签词、旧词或归属、I222/AD222、D223 或本审、技术初门或文档原笔。原本的空、破折号与首登词均依原字节。保留同轮具名原件作证，避免反复嵌套上一轮全文。

本批文档与技术共用以下逐项索引，每行的签词与六列全值都可直接从固定 I223 原行恢复。L322–505 对应旧 184 项，D223 L107–290 与其同序，但携带的是 I222 当时的六列。L505 是本次签闭 R222，L506 是新增 U223，L507 是新增 R223。I223 的五类词数为维持已闭 111、本次签闭 1、维持技术待证 72、本批新增技术待证 1、本批新增开放文档 1。D223 作者冻结 111/1/73/185。上一审 111/1/72/184。本次独审 112/1/73/186。将作者原账和独审签词分栏。

| I223 内行 | 限定 ID | 原行 SHA-256 短12 |
| --- | --- | --- |
| 322 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 356cfb21752d |
| 323 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | f0a6d0244fc7 |
| 324 | CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 84a934db08f4 |
| 325 | CORE-KERNEL-PACKED-BCD-174::R174-01 | 9884ccc53776 |
| 326 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 2dc7f98cb8ae |
| 327 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | d89ec7c99581 |
| 328 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 237635ca5f23 |
| 329 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | baf182b23093 |
| 330 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 76146cc4185a |
| 331 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | cce91ddebb3a |
| 332 | CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | a26cdaa9613e |
| 333 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 3323ff37a32f |
| 334 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 79cb66779723 |
| 335 | CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 6592db635e28 |
| 336 | CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 02972a5a20c4 |
| 337 | CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 898ee1a32e48 |
| 338 | CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 5d1dcbe32ade |
| 339 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 2991cd54a1f1 |
| 340 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 0e8309865fbc |
| 341 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | abb3cd7d31ea |
| 342 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 3132549f7992 |
| 343 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | f96ee7d123ef |
| 344 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 4db0191535be |
| 345 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 7b750b7f8ba0 |
| 346 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | be07fa208762 |
| 347 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 29d4be41d007 |
| 348 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 4f55f37763f3 |
| 349 | CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 7e4aed587e2c |
| 350 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 1b454c7b781f |
| 351 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 3abcab810900 |
| 352 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 722b5ee7cc3c |
| 353 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | c072dcc2b86b |
| 354 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 8751b3b7cf48 |
| 355 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | cf82e7e7318b |
| 356 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | cd74b5d66004 |
| 357 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 2b0fb0efc12e |
| 358 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 5d5759ca5652 |
| 359 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 41efac6fd7c0 |
| 360 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 3f287ed4f50e |
| 361 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 85ebe24bfa1e |
| 362 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | b7efaa1d4bff |
| 363 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | eea7e5f37363 |
| 364 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | e98843ec3231 |
| 365 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | db37af1bbded |
| 366 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | f4d55dc9b250 |
| 367 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 54cfb8591c75 |
| 368 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 77f72ea21c24 |
| 369 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 662b7d9aa6b8 |
| 370 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 1d719b362b77 |
| 371 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | bbe00d759fc2 |
| 372 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | bf66d2013b71 |
| 373 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | afa6c118a91f |
| 374 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 29614f0ec311 |
| 375 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 7f2c9ce7c2e0 |
| 376 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 68dbeff1275f |
| 377 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 7ae687b83c10 |
| 378 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 08316d1c580d |
| 379 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 8fc2825d95ff |
| 380 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 7aade6e970fb |
| 381 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 2cfa56b24060 |
| 382 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | bae801a475e4 |
| 383 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | d28a551926cd |
| 384 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 3014078e4da1 |
| 385 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 3f9c539e3851 |
| 386 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 7dec2ea76632 |
| 387 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 4d824cb8d736 |
| 388 | CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 44f84338939b |
| 389 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 48a6376a3ae5 |
| 390 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 44e9ee686dbe |
| 391 | CORE-KERNEL-PACKED-BCD-174::U174-01 | fb2f533fa2bc |
| 392 | CORE-KERNEL-PACKED-BCD-174::U174-02 | 1dffa128f7fb |
| 393 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | b265c64e5c57 |
| 394 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 72bd1413375e |
| 395 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | d8ea86d6f075 |
| 396 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 7276681121b9 |
| 397 | CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 75e298f6ef84 |
| 398 | CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 01480cfd49c8 |
| 399 | MyOS2:178:U178-01 | a5ffa7d87fd9 |
| 400 | MyOS2:178:U178-02 | c7ab93d1dfef |
| 401 | MyOS2:178:U178-03 | d2248b87d53a |
| 402 | MyOS2:178:U178-04 | ab0cb48870a8 |
| 403 | MyOS2:179:U179-01 | 05ad229a1afc |
| 404 | MyOS2:179:U179-02 | 460df60b0b3e |
| 405 | MyOS2:180:U180-01 | b7cc4bfbd0a4 |
| 406 | MyOS2:180:U180-02 | 6aec6605998a |
| 407 | MyOS2:181:U181-01 | 84247978c9d1 |
| 408 | MyOS2:181:U181-02 | deb1ec3b8e99 |
| 409 | MyOS2:182:U182-01 | dc22f5878a4b |
| 410 | MyOS2:182:U182-02 | 753fde774542 |
| 411 | MyOS2:183:U183-01 | 186d2910d5a5 |
| 412 | MyOS2:183:U183-02 | 2b0037fb87ad |
| 413 | MyOS2:184:U184-01 | 163751e17337 |
| 414 | MyOS2:184:U184-02 | c180d48f38e4 |
| 415 | MyOS2:184:U184-03 | c1cfedcafd9e |
| 416 | MyOS2:185:U185-01 | db38f8711c58 |
| 417 | MyOS2:185:U185-02 | 4b7f8d7781ba |
| 418 | MyOS2:186:U186-01 | 9171c866a166 |
| 419 | MyOS2:186:U186-02 | 10776cdbed83 |
| 420 | MyOS2:186:U186-03 | 37292aca2979 |
| 421 | MyOS2:187:U187-01 | 50ca49d372f7 |
| 422 | MyOS2:187:U187-02 | 8386ed633c23 |
| 423 | MyOS2:188:U188-01 | 8c8423287881 |
| 424 | MyOS2:188:U188-02 | 0d0803aefa97 |
| 425 | MyOS2:189:U189-01 | f5c430a39a7f |
| 426 | MyOS2:189:U189-02 | 7f1d10094f25 |
| 427 | MyOS2:190:U190-01 | 55e61acff7bd |
| 428 | MyOS2:190:U190-02 | 9de91a3476fb |
| 429 | MyOS2:191:U191-01 | 3143070f0e2d |
| 430 | MyOS2:191:U191-02 | 922261389ee3 |
| 431 | MyOS2:192:U192-01 | 71f05ccca172 |
| 432 | MyOS2:192:U192-02 | c535dae23a89 |
| 433 | MyOS2:193:U193-01 | b06391bfd4fb |
| 434 | MyOS2:194:U194-01 | abb57aff9ff5 |
| 435 | MyOS2:195:U195-01 | 59f2a8c87b1a |
| 436 | MyOS2:196:U196-01 | 78bfcb8d39f3 |
| 437 | MyOS2:197:U197-01 | 77c8ca4a0eee |
| 438 | MyOS2:198:U198-01 | 199e7fb6764a |
| 439 | MyOS2:199:U199-01 | 27ce98cd321a |
| 440 | MyOS2:200:U200-01 | 76d2e93b1960 |
| 441 | MyOS2:201:U201-01 | 295a036c92ea |
| 442 | MyOS2:202:U202-01 | 1d0a841a0423 |
| 443 | MyOS2:203:U203-01 | 96e3b6405ee0 |
| 444 | MyOS2:204:U204-01 | 31eb242fff31 |
| 445 | MyOS2:205:U205-01 | 2dca27d8de65 |
| 446 | MyOS2:206:U206-01 | 7fde5796dfa6 |
| 447 | MyOS2:207:U207-01 | 603a59515410 |
| 448 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | e129509ae416 |
| 449 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 432a4ea7cda5 |
| 450 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | dda591d9e143 |
| 451 | MyOS2:208:U208-01 | 4cea6d9fce6b |
| 452 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 727fc5990ef4 |
| 453 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | f7bdeee8122a |
| 454 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 85e6a44c742a |
| 455 | MyOS2:209:U209-01 | 3a8a422efacb |
| 456 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | e47af9d669df |
| 457 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | d97c5f275603 |
| 458 | MyOS2:210:U210-01 | 187e5bc41fca |
| 459 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 457992e1ce71 |
| 460 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 2a86930337fc |
| 461 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | e762e19429fd |
| 462 | MyOS2:211:U211-01 | 08f17f8d46c2 |
| 463 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | dcf48c0d3c14 |
| 464 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 046137d3bd82 |
| 465 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 6789705387d7 |
| 466 | MyOS2:212:U212-01 | 5f9802efc7c1 |
| 467 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | e7f13988b056 |
| 468 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 775010d842ea |
| 469 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 242e3875f018 |
| 470 | MyOS2:213:U213-01 | f961d84ec79b |
| 471 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 3611aaa333d4 |
| 472 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 148fc80ea411 |
| 473 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 53b4171f1521 |
| 474 | MyOS2:214:U214-01 | 969e01d5546c |
| 475 | CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 6ff6d5902126 |
| 476 | CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 715664eb904d |
| 477 | MyOS2:215:U215-01 | 7cc2e1ecdee1 |
| 478 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 40f037602700 |
| 479 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | eba6fa5ba6a0 |
| 480 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | ca96724ee803 |
| 481 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | ce14abc4366c |
| 482 | MyOS2:216:U216-01 | db3d9c4c49ea |
| 483 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 48ea9b88ce54 |
| 484 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 3e830ee19769 |
| 485 | MyOS2:217:U217-01 | 947312337248 |
| 486 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 76a9ce759ec1 |
| 487 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 26a8cf765230 |
| 488 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | a4f13ae4bb4f |
| 489 | MyOS2:218:U218-01 | 235117c759cd |
| 490 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 91b25efe531e |
| 491 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | dcf142ae133d |
| 492 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 37f7214f57f5 |
| 493 | MyOS2:219:U219-01 | a358af3b4a2d |
| 494 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 2a3dae735173 |
| 495 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | ff9a186b8949 |
| 496 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 3ad538b4d3fc |
| 497 | MyOS2:220:U220-01 | e27d2eaebfb0 |
| 498 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 2ec3107805a4 |
| 499 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 7572f890950b |
| 500 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 2a1525f93490 |
| 501 | MyOS2:221:U221-01 | 406c1557f18e |
| 502 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | e9a388f8e358 |
| 503 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | c897d0e604ca |
| 504 | MyOS2:222:U222-01 | fd276cf82c93 |
| 505 | CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | db836d2f5f8f |
| 506 | MyOS2:223:U223-01 | 790eaeddda86 |
| 507 | CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 51588e2440c4 |

下表是 73 个技术门的直接首登位置。D223 行指向对原门的类型、职责和同级见证的索引。最后一项直接指向本批首登。原件目录在其后，每个别名只登记一次。授权、所需证据、边界、重开条件、独立复核、首登者、时间和实际静态见证须从所属原根及签名读取，缺少的字段按原件记缺。D223 的 72 个继承记录共列 291 个职责路径、715 个显式布尔、零、空串/容器及空值定位。对比时保留类型、原键与原缺，不能用总数替代逐键核同。

| 限定 ID | 首登件 · 含尾行窗 | 原键 | 行窗短12 | D223 索引行 | 同级见证数 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 L51–67 | /evidence_boundaries/0 | 56456540ca82 | 292 | 0 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 L68–82 | /evidence_boundaries/1 | 4777fd42503f | 293 | 0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 L527–546 | /evidence_boundaries/0 | f9ae19f9c959 | 294 | 0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 L547–562 | /evidence_boundaries/1 | c29f337548a2 | 295 | 0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 L474–493 | /evidence_boundaries/0 | 81d43d608ab2 | 296 | 0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 L494–508 | /evidence_boundaries/1 | 3cbbccd83692 | 297 | 0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 L841–875 | /evidence_boundaries/0 | 1adf4dc58399 | 298 | 0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 L876–898 | /evidence_boundaries/1 | 9202cfcf5af9 | 299 | 0 |
| MyOS2:178:U178-01 | OD178 L472–506 | /evidence_boundaries/0 | 588cf47ee207 | 300 | 0 |
| MyOS2:178:U178-02 | OD178 L507–540 | /evidence_boundaries/1 | a8b895ad6c59 | 301 | 0 |
| MyOS2:178:U178-03 | OD178 L541–569 | /evidence_boundaries/2 | 8cabcfcb68b4 | 302 | 0 |
| MyOS2:178:U178-04 | OD178 L570–602 | /evidence_boundaries/3 | 8660d3953c3f | 303 | 0 |
| MyOS2:179:U179-01 | OD179 L733–773 | /current_evidence_boundaries/0 | b693c5f7f138 | 304 | 0 |
| MyOS2:179:U179-02 | OD179 L774–814 | /current_evidence_boundaries/1 | 731c3e534b2f | 305 | 0 |
| MyOS2:180:U180-01 | OD180 L507–545 | /new_technical_items/0 | 697552d90a76 | 306 | 0 |
| MyOS2:180:U180-02 | OD180 L546–568 | /new_technical_items/1 | 26e503ca2de4 | 307 | 0 |
| MyOS2:181:U181-01 | OD181 L799–853 | /new_technical_gaps/0 | 1ec50249dd4a | 308 | 0 |
| MyOS2:181:U181-02 | OD181 L854–904 | /new_technical_gaps/1 | 589d566503fe | 309 | 0 |
| MyOS2:182:U182-01 | OD182 L777–793 | /new_technical_gaps/0 | 2b2c5cde6d76 | 310 | 0 |
| MyOS2:182:U182-02 | OD182 L794–809 | /new_technical_gaps/1 | 111b38787c92 | 311 | 0 |
| MyOS2:183:U183-01 | OD183 L736–754 | /new_technical_gaps/0 | 416366a97e86 | 312 | 0 |
| MyOS2:183:U183-02 | OD183 L755–770 | /new_technical_gaps/1 | f4db8f7a5d4a | 313 | 0 |
| MyOS2:184:U184-01 | OD184 L1088–1098 | /new_technical_gaps/0 | f067e1e05d03 | 314 | 0 |
| MyOS2:184:U184-02 | OD184 L1099–1109 | /new_technical_gaps/1 | ecd7329838b4 | 315 | 0 |
| MyOS2:184:U184-03 | OD184 L1110–1120 | /new_technical_gaps/2 | 7955c3a7a7f2 | 316 | 0 |
| MyOS2:185:U185-01 | OD185 L1869–1892 | /new_technical_gaps/0 | bcd81c7cf655 | 317 | 0 |
| MyOS2:185:U185-02 | OD185 L1893–1908 | /new_technical_gaps/1 | 3e5c74b88cf8 | 318 | 0 |
| MyOS2:186:U186-01 | OD186 L3733–3748 | /new_technical_gaps/0 | 559cc037ee23 | 319 | 0 |
| MyOS2:186:U186-02 | OD186 L3749–3764 | /new_technical_gaps/1 | 742018361e7a | 320 | 0 |
| MyOS2:186:U186-03 | OD186 L3765–3781 | /new_technical_gaps/2 | deff99067b86 | 321 | 0 |
| MyOS2:187:U187-01 | OD187 L908–923 | /new_technical_gaps/0 | 171c4102cb71 | 322 | 0 |
| MyOS2:187:U187-02 | OD187 L924–939 | /new_technical_gaps/1 | 7017848c1caf | 323 | 0 |
| MyOS2:188:U188-01 | OD188 L930–940 | /new_technical_gaps/0 | 61798bf7a2ff | 324 | 0 |
| MyOS2:188:U188-02 | OD188 L941–951 | /new_technical_gaps/1 | 52a8c694e7f2 | 325 | 0 |
| MyOS2:189:U189-01 | OD189 L2126–2160 | /new_technical_gaps/0 | 7d91989865cc | 326 | 0 |
| MyOS2:189:U189-02 | OD189 L2161–2189 | /new_technical_gaps/1 | 1bdccdb849c3 | 327 | 0 |
| MyOS2:190:U190-01 | OD190 L913–928 | /new_technical_gaps/0 | cf4b5504dec9 | 328 | 0 |
| MyOS2:190:U190-02 | OD190 L929–943 | /new_technical_gaps/1 | e1e5e305c849 | 329 | 0 |
| MyOS2:191:U191-01 | OD191 L1920–1936 | /new_technical_gaps/0 | b6d773508bb7 | 330 | 0 |
| MyOS2:191:U191-02 | OD191 L1937–1951 | /new_technical_gaps/1 | a0a4c1a9adc5 | 331 | 0 |
| MyOS2:192:U192-01 | OD192 L3353–3399 | /new_technical_gaps/0 | 61ecd11e0dca | 332 | 0 |
| MyOS2:192:U192-02 | OD192 L3400–3434 | /new_technical_gaps/1 | e9505acc85e7 | 333 | 0 |
| MyOS2:193:U193-01 | OD193 L266–266 | /new_technical_gaps/0 | a9a5c78a2bc6 | 334 | 0 |
| MyOS2:194:U194-01 | OD194 L315–315 | /new_technical_gaps/0 | 68bcd3d05fbc | 335 | 0 |
| MyOS2:195:U195-01 | OD195 L233–233 | /new_technical_gaps/0 | 3ac724bd08d8 | 336 | 0 |
| MyOS2:196:U196-01 | OD196 L175–175 | /new_technical_gaps/0 | 93e9c6b2e554 | 337 | 0 |
| MyOS2:197:U197-01 | OD197 L252–252 | /new_technical_gaps/0 | 44a31fb5f001 | 338 | 0 |
| MyOS2:198:U198-01 | OD198 L418–418 | /new_technical_gaps/0 | 9850985475bc | 339 | 0 |
| MyOS2:199:U199-01 | OD199 L170–170 | /new_technical_gaps/0 | 48c16976fc83 | 340 | 0 |
| MyOS2:200:U200-01 | OD200 L166–166 | /new_technical_gaps/0 | cbcc3514c58f | 341 | 0 |
| MyOS2:201:U201-01 | OD201 L174–174 | /new_technical_gaps/0 | c6c452515dd3 | 342 | 0 |
| MyOS2:202:U202-01 | OD202 L148–148 | /new_technical_gaps/0 | 871cf9a129ed | 343 | 0 |
| MyOS2:203:U203-01 | OD203 L152–152 | /new_technical_gaps/0 | e3c29607255d | 344 | 0 |
| MyOS2:204:U204-01 | OD204 L158–158 | /new_technical_gaps/0 | 84abf0e32ef0 | 345 | 0 |
| MyOS2:205:U205-01 | OD205 L167–167 | /new_technical_gaps/0 | e8652db29612 | 346 | 0 |
| MyOS2:206:U206-01 | OD206 L683–683 | /new_technical_gaps/0 | 7e915d0869d8 | 347 | 0 |
| MyOS2:207:U207-01 | OD207 L1209–1328 | /new_technical_gaps/0 | 8ed20b9ab9c6 | 348 | 0 |
| MyOS2:208:U208-01 | OD208 L5841–5841 | /history_records/129 | dfd7258f4f33 | 349 | 0 |
| MyOS2:209:U209-01 | OD209 L1210–1210 | /new_technical_gaps/0 | 3e8e152ad43e | 350 | 0 |
| MyOS2:210:U210-01 | OD210 L187–187 | /new_technical_gaps/0 | dc942d988a7c | 351 | 0 |
| MyOS2:211:U211-01 | OD211 L201–201 | /new_technical_gap | 21e8c5561356 | 352 | 0 |
| MyOS2:212:U212-01 | OD212 L505–505 | /new_technical_gap | 619b032fd771 | 353 | 0 |
| MyOS2:213:U213-01 | OD213 L1976–1976 | /new_technical_gap | 3bf4e4068767 | 354 | 0 |
| MyOS2:214:U214-01 | OD214 L3200–3200 | /new_technical_gap/gates | 7c7ff8eb5892 | 355 | 12 |
| MyOS2:215:U215-01 | D215 L4917–4917 | /new_technical_gap/gate | 694ff0864d25 | 356 | 12 |
| MyOS2:216:U216-01 | D216 L3735–3735 | /new_technical_gap | f5251389869a | 357 | 28 |
| MyOS2:217:U217-01 | D217 L117–117 | /new_technical_gap | 7bfa733e546e | 358 | 6 |
| MyOS2:218:U218-01 | D218 L461–461 | /new_technical_gap | 4f0134a95f8c | 359 | 6 |
| MyOS2:219:U219-01 | D219 L469–469 | /new_technical_gap | c4fbd28055fc | 360 | 6 |
| MyOS2:220:U220-01 | D220 L118–118 | /new_technical_gap | 1f37f2fb67bd | 361 | 6 |
| MyOS2:221:U221-01 | D221 L302–302 | /new_technical_gap | f2f9f8742b97 | 362 | 6 |
| MyOS2:222:U222-01 | D222 L367–367 | /new_technical_gap | 83d85f2133a7 | 363 | 6 |
| MyOS2:223:U223-01 | D223 L395–395 | /new_technical_gap | 7aa15f6b03a5 | 395 | 6 |

U214 的原键包含 gates，U215 的包含 gate。逐字段核首登根及其内门的各自位置，U216 原根缺独立首登时标。U214、215、216 及 217–223 的同级见证各为 12、12、28 和每批 6。I223 L243–314 给出前 72 项的原行，D223 L57–105 逐文件保留 49 个原署名字段集合。第 50 件 D223 的自身署名在 L396，U223 的首登 22 字段在 L395，六份同级见证在 L389–394。EXEC-83 在上海 20:47:01.755 登记 U223，技术门只在 Owner 另授指定构建、同一任务/共享对象的原始有序且非敏感观察齐备，并由另一具名实例限定核回时重开。

| 首登件 | 固定提交 | 仓库相对路径 | B/LF | Blob 短12 | SHA-256 短12 |
| --- | --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | 3411/84 | c81b9a45724b | 398b6196d06c |
| OD175 | 3221fd6694e9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | 19412/562 | a66a6c581707 | 5ecce74e398f |
| OD176 | bebc77514916 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | 16324/511 | 77c1375c5c4a | 28dcd06f772c |
| OD177 | b96fa017a84c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | 25375/901 | 49c4f06742a6 | f79eb0bea32a |
| OD178 | 44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | 27938/952 | c55110b0bba0 | e3422e41eb11 |
| OD179 | 6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 27675/833 | 0366cee79d7c | 1aa7483a310e |
| OD180 | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | 16136/568 | 441fb44a45b7 | f493b3e6e9e5 |
| OD181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | 31409/904 | 3dc3a8a1770b | aa103613d1de |
| OD182 | 792c5000c8c5 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | 33042/821 | e4507e5d6c53 | cc9d65f15dd7 |
| OD183 | e6afac9fce0a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | 35447/783 | e9a32ec83af6 | f90cf6343285 |
| OD184 | 2c5f2b3a0c4c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | 47082/1135 | 54639bb4ce70 | ecb6348da76a |
| OD185 | 3e453ef865ee | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | 62106/1921 | b0868cf01fcd | ac18921c7d91 |
| OD186 | a920ec4d1014 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | 113657/3794 | 56094b21993c | f10fc78cfaee |
| OD187 | c7ec472fb901 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | 43125/951 | 9e1ff679245e | ccc0bdf06a36 |
| OD188 | 40460128d004 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | 45338/955 | a7234c53395b | 40c213b784e2 |
| OD189 | e8a607809191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | 81932/2201 | cbf9e9cb4833 | 9a332a0f31e3 |
| OD190 | 06c13a4e7176 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | 82973/945 | d96df92b3c61 | 4c0e6b702b99 |
| OD191 | bca848e9ff22 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | 111371/1953 | d4d815625f1d | e15fc8599a69 |
| OD192 | 5d728b2a17cd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | 156313/3443 | 58841c9fb573 | b01ced01cebc |
| OD193 | 6d5a42f56122 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | 82024/266 | f88a0a4333ba | 63c4238d7a8d |
| OD194 | 1c334a46913b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | 72021/315 | f7244bcd63b3 | e1bf4828b866 |
| OD195 | 5609a30d6b6b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | 95214/233 | cf9118a9a75f | 920039973601 |
| OD196 | c1f4a50dcee0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 68588/175 | 6a73a3eb70f8 | b2bebf2b1a83 |
| OD197 | cc6afad68774 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | 132481/252 | 76c29ce79ada | 0a54c8e9ff91 |
| OD198 | b726e21576be | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | 100922/418 | 2e987252e037 | fea5f53d413e |
| OD199 | e0e958f2f59d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | 148153/170 | 7ec8b1f35322 | 638b82133d74 |
| OD200 | 1e3cea1b4afd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | 67022/166 | beebd5fe6c80 | 6668aecdfb02 |
| OD201 | 98129d5da5ed | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | 55956/174 | 3275c3664b30 | 54578677248f |
| OD202 | 477102a8ac40 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | 78317/149 | 92c677039d6b | 2c80d3477f0d |
| OD203 | a057d8d960e4 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | 124323/152 | c5be26050255 | 24636fd04f4a |
| OD204 | 37f4f7283f87 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 121409/159 | 0c80e8b70623 | 0ac02c128bf1 |
| OD205 | 8a36a195b4bd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 198741/167 | 5c86e7df9055 | 617f39ab4f3c |
| OD206 | f0a53e9be8cc | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 405453/692 | 82d096df3a93 | 18777c307309 |
| OD207 | b95a7b943914 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 588021/1328 | 52d13a9cc2a1 | 1e38ed4e0226 |
| OD208 | 00c3e397cfe8 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | 364172/5850 | b57b7087955b | dda1739f0f24 |
| OD209 | c1aa06f3db5c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | 519924/1210 | 688599f4a9fc | 8272de7c57d6 |
| OD210 | 70ec23a6e021 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | 834185/187 | e92eca9bbbae | 88d0507a6ab3 |
| OD211 | 65bdd0f9361d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | 919946/201 | d9c39d4bd39f | 7614e8786fd1 |
| OD212 | 3c125777367a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | 789007/505 | 929aa725b8da | 94b0e5417ead |
| OD213 | ec37b2660cd3 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | 586728/1976 | 9353dd80a875 | f3fd0791c6dc |
| OD214 | ab5082b86f47 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | 922839/3213 | 44c196272970 | 11a17f1313d4 |
| D215 | db74f81d30f9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | 1721828/4930 | a7db623e07f0 | 57a495c5ff25 |
| D216 | d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | 2152991/3771 | cbb2c3667c7d | 72272935a77f |
| D217 | aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | 514834/127 | 522770f17858 | c3314f23ade2 |
| D218 | de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | 392099/462 | 34dcb3a025d1 | 97c844b52a87 |
| D219 | 10f03c00a907 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 230627/469 | 299336a5d1dc | 5a34a8435425 |
| D220 | b66fb134d84a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | 172681/118 | 43586e51f037 | 94222f59b7f4 |
| D221 | 9810123f7254 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 563231/303 | 1e92fd7efea2 | d35909090da6 |
| D222 | bff88e261b48 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | 866918/369 | 6162a2c185ce | 0bf61f3694bb |
| D223 | f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml | 2582941/397 | 62bc7bbd29f8 | 2ccea048c790 |

D224 用限定 ID、原件版本、路径字典键、原 YAML 键或 I223 内外行、行摘要和当前承接状态建立一层索引。按上两表逐项校验原签和首登原字段，从 D223 L49–55 与 I223 L229–237 可直接重开 216–222 的冻结/审后双账，223 补记 D223 L39 与 I223 L322–507。R222 的 223 补正原证仍可从 D223 L365–387、E223 L227–299 及 I223 L185–223 重开。保留历次原件摘要，旧文档只引固定定位、必要的当前字段和本批差量。六件各用自身实际引用子集。

224 若冻结两图后确有同一普通值题目的构建或实例证据缺口，实派作者在初次登记的真实时刻留一笔 MyOS2:224:U224-01，记具名身份、UUID、配置、时标、各项原证据需求、同一短项两个簇半字、大小、输入和读回的对应关系，以及两图三案六份静态见证。另行授权与同实例证据由另一具名实例核回。后含该首登的 D/T/E/M 必须在该时刻之后成形。已出的 A/B 按实际签署范围记录，整套冻结后另作回读。在恰新增一项技术待证且文档仍候判这一条件下，作者账为 112/1/74/187。其他实际变化逐项另算。

## 六件、短引文及验收

唯一预期新增目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/ 。六件均在同一目录，只有新分析工件和 223 增补。六件的任务、跟踪、后继任务、证据种类、本人署名/UUID、可见配置、后台、上海日期、状态、来源与缺口须可机读。M/T/E 用 YAML 前置头，A/D 用 YAML 顶层，B 用头部注释。每件登记自己真实读取的版本化来源、完整路径及物理行窗，按原字节给出 B、LF、TAB、Blob 与 SHA-256 短12，并在有 CR 的来源单列 CR 数。A/B 已冻结字节先独立核过，D/E 引用实物。M 在同套五件定稿后记其指纹，M 自身由交回单绑定。

| 文件 | 交付内容 |
| --- | --- |
| MANIFEST.md | 五件索引、两次实读、首次 G00、启动引句、版本与金丝雀、P1/P6/P13、真实冻结时点及旧树。 |
| kernel-fat-first-cluster-fields.md | 布局与类型、八案两条独立推演、每个读写字段和写/变字节、成对对照、边界及 R223 补正结果。 |
| facts-and-boundaries.yaml | 表达式法的八案九格、计数、相邻项约束。223 增补存 16 个带升版定位的入口。 |
| kernel-fat-first-cluster-fields-paths.dot | 字节法的九条有向实边、各自八个属性与夹具。另设两条 223 增补真边及每边八个对应属性。 |
| deferred-findings.yaml | 186 项原签、50 份首登文件、73 项原技术门的扁平索引及实际新增。223 双图旧/新映射与六份见证，224 两图当前三案各自可重开。 |
| evidence.md | 六个正式引文、两图原始字节中的键或箭头与逐格核数、当前六份独立见证及历史六份复核、首登与定稿先后。 |

本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。P2/P6 的计划仅 E 六个正式标签，M/T/A/B/D/E 分布 0/0/0/0/0/6。下表是定位清单，设计 P6=0/0/0。作者就每个短窗签 PATH::symbol，紧跟原定义体中的 1–5 行，按固定原字节（含 TAB 及原行尾）复取。W 源有 CRLF。本表的定义窗与短引文是两种证据。每个字段附直接来源单行，Q6 的读字过滤另开 S L130。作者与独审各自计实数。

| 项 | 符号 | 完整定义 | 正式引文 | B/LF/CR/TAB · 短12 | 用途 |
| --- | --- | --- | --- | --- | --- |
| Q1 | fat_set_start | [H L287–291](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L287-L291) | [H L289–290](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L289-L290) | 56/2/0/4 · dbd1dcee347c | 两个成员分别接收 int 输入和移位结果。 |
| Q2 | vfat_build_slots | [V L136–194](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L136-L194) | [V L190–191](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L190-L191) | 44/2/0/2 · e67afbeca25f | 短项尾段调用及独立的 size 清零。 |
| Q3 | fat32_write_inode | [W L383–411](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L383-L411) | [W L401](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L401) | 41/1/1/1 · 6fe361529bcc | 已有有效数组时，把元素下标换为条目指针。 |
| Q4 | fat32_write_inode | [W L383–411](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L383-L411) | [W L404–406](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L404-L406) | 166/3/3/3 · 76672274aa7c | 依次写 size、低字、高字，旧高字只在后一表达式读。 |
| Q5 | FAT32_lookup | [N L14–96](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32_namei.c#L14-L96) | [N L74](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32_namei.c#L74) | 77/1/0/2 · a780b84bdb0b | 两成员重新组合并掩码，赋给私有首簇字段。 |
| Q6 | next_signal | [S L118–162](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L162) | [S L120–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L120-L124) | 78/5/0/4 · 31d129e85c95 | 旧补正的局部声明、初值和两个地址赋值。过滤另以 S L130 的普通引用支持。 |

P1 扫正文、头部、公开摘要，私有绝对路径、凭据及连续 40 位十六进制零命中。P3/P9 第 7 项以实际 refs/commit 绑定来源。固定 time 和 direct master 在 FLAGS L41、PANIC L79 的 Blob 恰好相同，历史 master 的对应为 FLAGS L40、PANIC L79。逐文件与原行核，记明传统“不命中”金丝雀在 direct master 上的实际结果。P4 报完整词检索范围与配置行，P5 标明模型与可见配置。P7/P8 追原门、原签与本批勘误。P9 第 1–6、8、13 项按每件出处、标签、行号、定义、全部强制锚点复核。M 从实时 direct master 的 conventions.md L6 逐字重取 startup_selfcheck_quote、写真实 read_channel 和 self_check 三项。第 9、10 项此为纯文档交付，11 项逐件核措辞，12 项仅在实际降级交付时适用。P10 解析 YAML、Markdown、DOT 源文本，P11 旧件只作导航，P12 以八案、两套 72 格及本合同明确的双图见证和补正为界，交付上限六件。P13 实报本人可见型号、具名身份和原生 token 观测时点。完整本地 P9、预处理、编译、链接、Graphviz、VM、实机和真实 I/O 均为 NOT_RUN。

## 实派、发表与停点

X17 按原主线/执行分支与 PR16/17 处理。223 裁定、检查点和本合同同轮、同提交发表并回读后，进入可派阶段。只有 X17 后续独立实派才绑定 EXEC-84，预期作者 gpt-6.2-sol / max。独审与再下一批设计各用不同的 gpt-6.2-astra / max 实例。224 被派作者先依第 31 条本人分段实读 28 项、末段另次确认，再全文读取同次实发的 294 号合同、223 裁定（含完整 I223 原文）及检查点。两项阅读完整收到，下一次独立操作由作者亲取首次 G00。恢复或压缩后的第一操作只读核本人进度、最后完整返回、断点与最新后决，单独返回后才续办。

G00 重新核四个分支对象、工作树、权限、锁、在途人和空结果目录。主线为 refs/heads/agent/MYOS2-LEAD-002，执行线为 refs/heads/claude/dazzling-cori-q0dnyt，各自核对应远端跟踪。time 为 refs/remotes/origin/time，direct master 为 refs/remotes/origin/master，历史 refs/heads/master 为 e8e60cd19540。设计读到的 lead/exec/time/direct master 非树项数为 2058/2668/1107/1256。预期同轮 lead 新增三件为 2061，未来须按实发重取。224 执行唯一父为 f87b6085b1a0，若实发六件，原 2668 项逐项保全，新树 2674。

223 执行 G04 时 PR16/17 正文 UTF-16 长度为 65532/65507，base 元数据 de3bb1df906a，PR16 为开放非草稿、PR17 为开放草稿。PR16 评论/行评/评审 60/0/1，PR17 为 448/0/30，完整尾页正项 670、零命中项 1494。现场核每条 ref、全分页至空、原评论及评审身份/正文/时标、唯一正项和零命中项。已有 223 发令和 EXEC-83 回执保持原笔。原 63 号规范的回读、expected-head、force=false 和 Retry-After 适用，先查原笔再据实办重试。

未来 224 实发后，X17 与被派作者分别取执行侧 G04，校验固定提交、唯一父、旧树、固定及活动 Contents、API Blob 与原候选。编码 none 时在对应 ref 核 raw 原字节。作者亲签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING 时主线验收为 PENDING。另一具名独审再签有界技术结论、正式文档结论和旧项门，各自的结果使用不同标记。225 裁定与 226 合同回读后先封账，核同现行十批原令和后决再自动续办下一窗。230 裁定与 231 合同回读后停等 Owner。若继续，240、260、280 各在角色收尾和发表回读后交接，第 300 批或全部提前完成即止。

## 固定输入与本席计量

| 键 | 原件 | 版本 | B/LF/CR/TAB | Blob 短12 | SHA-256 短12 |
| --- | --- | --- | --- | --- | --- |
| C293 | [agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md) | d5076b113920 | 134226/889/0/0 | 98cd9123bc33 | dc3ff4577e93 |
| AD222 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md) | d5076b113920 | 125652/738/0/0 | be1000e11558 | 2d680b93b7bb |
| K222 | [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-function-coordinates222-reviewed-pending-signal-selection223.md](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-function-coordinates222-reviewed-pending-signal-selection223.md) | d5076b113920 | 11758/175/0/0 | 3707c0f698d5 | 12ea26c43ff0 |
| M223 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md) | f87b6085b1a0 | 71820/110/0/0 | 875d64e96b02 | 9db33477e793 |
| T223 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md) | f87b6085b1a0 | 113602/237/0/0 | 3adf10543202 | f2e900cb77a1 |
| A223 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml) | f87b6085b1a0 | 644647/136/0/0 | 76dc2f7e2855 | 85ecc6e13877 |
| B223 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot) | f87b6085b1a0 | 722678/162/0/0 | fefa87fcdca2 | cead844c6285 |
| D223 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml) | f87b6085b1a0 | 2582941/397/0/0 | 62bc7bbd29f8 | 2ccea048c790 |
| E223 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md) | f87b6085b1a0 | 503497/304/0/66 | e482b286dad6 | f8fa637a66ff |
| H | [mykernel/include/linux/fs/fat.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h) | a039d9803ade | 15739/463/0/1058 | 2e27019fd65d | 14bde1c6a4a9 |
| V | [mykernel/fs/fat/namei_vfat.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c) | a039d9803ade | 7966/322/0/298 | ab8f748f3b82 | 6542e80090fd |
| W | [mykernel/fs/fat/myos_fat32.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c) | a039d9803ade | 13764/509/509/626 | 447307aaa4b1 | 04503a4f9a52 |
| N | [mykernel/fs/fat/myos_fat32_namei.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32_namei.c) | a039d9803ade | 5258/208/0/210 | 9b834043d7c7 | 0101e46d0637 |
| U | [mykernel/include/uapi/linux/msdos_fs.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/msdos_fs.h) | a039d9803ade | 7817/215/0/949 | bab4f2fcbc97 | fb6501783613 |
| F | [mykernel/include/linux/fs/fat32.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat32.h) | a039d9803ade | 4376/180/180/315 | f03f3c0c1ec7 | 663bc705798b |
| FS | [mykernel/include/linux/fs/fs.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h) | a039d9803ade | 121597/3508/0/6577 | fe527991618b | a05313d1cfc5 |
| LT | [mykernel/include/uapi/linux/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/types.h) | a039d9803ade | 1984/66/0/105 | a4b78ee2a072 | c5be57340275 |
| U64 | [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | a039d9803ade | 874/38/0/53 | 14802a5ae5f4 | 99eec9bd74a3 |
| I64 | [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | a039d9803ade | 906/41/0/79 | 101d49bbd30f | e169e4f1c4f8 |
| TY | [mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) | a039d9803ade | 6524/240/0/521 | ef531baa8317 | 455ddf978d1c |
| PXT | [mykernel/include/uapi/asm-generic/posix_types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/posix_types.h) | a039d9803ade | 2559/101/0/189 | 0246766d9a75 | 7777dfce7eee |
| S | [mykernel/lock_IPC/signal/signal.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c) | a039d9803ade | 32872/1235/0/1698 | 252357bc7a70 | c948a602168c |
| ST | [mykernel/lock_IPC/signal/signal_types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h) | a039d9803ade | 6688/246/0/503 | e715cf681555 | e4ef9574f0c4 |
| TT | [mykernel/sched/task/task_types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/task_types.h) | a039d9803ade | 20618/759/0/1359 | 87518a05fa49 | 4ebd33f2c690 |
| SIG | [mykernel/include/uapi/asm-generic/signal.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h) | a039d9803ade | 1411/68/0/132 | c7b7ef8cc387 | b23e9d472110 |
| FLAGS | [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | a039d9803ade | 2658/84/0/87 | 6019436417ad | 67d64e8ae02f |
| PANIC | [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | a039d9803ade | 6472/213/0/210 | 2e9d5b195559 | 08104a5fa836 |
| T57 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md) | f87b6085b1a0 | 17243/105/0/0 | 7d9998ff60ca | f86aa9e841a9 |
| E34 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md) | f87b6085b1a0 | 20263/767/42/472 | 6365f2bc7d32 | 14d21ff3a81b |
| E38 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md) | f87b6085b1a0 | 17203/727/0/327 | ec6c84983d32 | 1af080f6124b |
| C187 | [agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md) | d5076b113920 | 43920/324/0/0 | bac242a091f9 | 9dac460c2c29 |
| C218 | [agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md) | d5076b113920 | 47740/395/0/0 | 8c69b05cae85 | b5bd3cffb820 |

引用行号从 1 起，两端含入。物理行摘要含尾，W 与 F 保留原 CRLF。为便于直接复核，下列固定源量只登记本题使用的窗口，逐格实际分支和逐字段消费仍回到相应行。

| 键 | 固定物理行 | 各窗 SHA-256 短12，顺序同左 |
| --- | --- | --- |
| H | 278–285、287–291 | d68475b425dc、54f4a6341153 |
| V | 136–145、152–155、175–191 | 9f0b06119b3b、3bae27245715、fd336edcfb6d |
| W | 383–395、397–406、408–418 | 6c757270f3a1、5e87409a2b16、6cb267c0dcc9 |
| N | 14–29、58–75、86–90、100–110、113–125 | 4a7626c96251、1e4f1c9e8d32、8d95a403ecbb、15844dbad24d、d0bcc9b6f257 |
| U | 54–61、171–194、196–214 | d436b75a0950、0ed85007d176、0aed7341fb64 |
| F | 106–110、123–124 | 9ddf69291553、002f5ec8fc97 |
| FS | 581–583 | 1ecab2a98f48 |
| LT | 25–34 | c594b2ad4be2 |
| U64 | 20–34 | 7fc3ecf66587 |
| I64 | 13–21 | ea385f1a4ccf |
| TY | 61–63、105 | 4b9988d34e3c、b5c8f805b86d |
| PXT | 88–90 | a55902fe70d2 |
| S | 118、120、121、123、124、126–129、130、131–135、156–161、211–219、227–241 | 414a0f46877e、3b8d6f8576dc、b91a490e0202、71dc6d95b149、c33965c7105c、d1bd001cdf1f、b7d833d5202c、24c3251dc362、b74ff720673c、69a2dcfe0405、abdf260093c6 |
| ST | 43–46、92 | 64135a677acf、da4a9d73f044 |
| TT | 352–358 | b3a5035a1078 |
| SIG | 63–65 | 87a992525e46 |
| FLAGS | 41、58–62 | cbbe2a0a6613、58dd16def78f |
| PANIC | 79 | fbc05cdd7f27 |

| 来源 | 提交 | 实引原行 | 文件 Blob | 含尾行摘要 |
| --- | --- | --- | --- | --- |
| time | a039d9803ade | [options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | 6019436417ad | cbbe2a0a6613 |
| time | a039d9803ade | [panic.c L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | 2e9d5b195559 | fbc05cdd7f27 |
| direct master | 265f8a5a04cd | [options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | 6019436417ad | cbbe2a0a6613 |
| direct master | 265f8a5a04cd | [panic.c L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) | 2e9d5b195559 | fbc05cdd7f27 |
| 历史 master | e8e60cd19540 | [options_flags.cmake L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) | 69f129d529fe | c507a180ec1d |
| 历史 master | e8e60cd19540 | [panic.c L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) | a66882bf491d | 274d8814828a |

本人规约读账短摘要 24c26cad4e0e。工作令 00 L1–610 与其余十五份项目实读、MA 正式配套、Mne 局部计入 28 项。采用的 MA/Mne 内容按项目实读边界登记路径、原版本、行段与全件指纹。套件成员使用成员本身字节。

| 项 | 来源 | 版本 | 本人行段 | 全件 SHA-256 短12 |
| --- | --- | --- | --- | --- |
| G01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | d5076b113920 | 1–610 | 199d80aca4e3 |
| G02 | agent-workspace/README.md | d5076b113920 | 1–52 | 3eacc59b473a |
| G03 | agent-workspace/conventions.md | d5076b113920 | 1–63 | 78cf52c177ed |
| G04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | d5076b113920 | 1–117 | 3a38f239f4a8 |
| G05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | d5076b113920 | 1–108 | 87611ad53e68 |
| G06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | d5076b113920 | 1–41 | 9fbdaf9a174b |
| G07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | d5076b113920 | 1–45 | 3c4665950f27 |
| G08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | d5076b113920 | 1–79 | a60f26834a71 |
| G09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | d5076b113920 | 1–68 | 4170527390d2 |
| G10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | d5076b113920 | 1–58 | e2f8e1ad062d |
| G11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | d5076b113920 | 1–65 | 256e51a561a5 |
| G12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | d5076b113920 | 1–68 | 94610f2cbccc |
| G13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | d5076b113920 | 1–140 | b48ecd092860 |
| G14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | d5076b113920 | 1–59 | 078c013e797e |
| G15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | d5076b113920 | 1–67 | 15df133f06ce |
| G16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | d5076b113920 | 1–122 | 5663f6a293fe |
| G17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | 1–17 | 747381e11a89 |
| G18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | 1–35 | d93ef66c34dc |
| G19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | 1–33 | 2895ff5b585b |
| G20 | current/behavior-guidance-entry.md | b234c6c91a2e | 1–49 | b6f90a7ded46 |
| G21 | agent-guidance/model-registry.md | b234c6c91a2e | 1–94 | d028276fd654 |
| G22 | README.md | 273f02080353 | 1–44 | 6470d9888f7e |
| G23 | commands/receive-mnemosyne-handoff.md | 273f02080353 | 1–86 | 27c9c8ae49f3 |
| G24 | current/human-approved-spec.md | 273f02080353 | 186–205 | 6565dda20b88 |
| G25 | notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | 445–595 | 44623fc0b5cd |
| G26 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · README.md | 590e4eb16508 | 1–19 | 2022395d8ee4 |
| G27 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | 1–94 | 8a04c2610fe0 |
| G28 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · FULL-RULES.md | 590e4eb16508 | 1–572 | c875594cc212 |

本人 P13 于原生零起序号 375 取样（2026-12-20T13:23:29.345Z，事件短摘要 322de2e04a79）。截至该时点，累计输入 6733089，其中缓存 6316223。累计输出 34898，其中推理 6153。总计 6767987。此前可见最高单次输入 249404，客户端上下文窗 258400。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-224　01a29395-398c-7671-835b-46c6983bcd6b　gpt-6.2-astra / max　UNATTESTED　2026-12-20T21:23:55.100+08:00（上海）。
