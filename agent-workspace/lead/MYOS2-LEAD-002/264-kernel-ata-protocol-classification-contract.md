---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码和发表件、已采纳的 193 独审原件、独立 GitHub GET 与具名协议普通值题设
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-194
designer_task_id: 01a26fa9-f977-7bf1-9d3b-65731e08617c
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
lead_design_base_short12: 6187c9b07a86
exec_parent_short12: 6d5a42f56122
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: 193 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: PENDING_X15_RELEASE_READBACK_AND_DISPATCH
future_author_assignment: UNASSIGNED
future_independent_reviewer: UNASSIGNED
future_author_G00: NOT_TAKEN
authorized_window: [191, 192, 193, 194, 195]
completed_at_design_freeze: 2/5
after_193_and_264_G04: 3/5
stop_before_author: 196
historical_design_counts:
  C12: 9
  C13: 1
  X14: 22
  X15_at_design_freeze: 2
adopted_193_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_193_formal: RETURN_DOCUMENTATION
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-53
reviewed_author_task_id: 01a26f88-aeea-7cc2-85c2-c59ab2e87268
adopted_reviewer: MYOS2-LEAD-002-CODEX-REVIEW-193
adopted_reviewer_task_id: 01a26f9d-59ae-7452-b80a-e823c05e2214
adopted_review_sha256_short12: 0769a9790356
adopted_review_original:
  relative_to_contract: reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
  bytes: 25892
  physical_lines: 183
  identity_lines: [7, 14]
  decision_and_scope_lines: [82, 94]
  signed_closures_and_accounting_lines: [169, 175]
  R193_01_and_closure_conditions_lines: [179, 181]
  G00_requirement: 在 264 实际发表提交读取三件，按原件字节和摘要定位嵌入行并核 X15 采纳。
D00:
- R193-01
closed_in_193:
- R192-01
- R192-02
inherited_document_closures: 27
inherited_technical_items: 43
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/
six:
- MANIFEST.md
- kernel-ata-protocol-classification.md
- facts-and-boundaries.yaml
- kernel-ata-protocol-classification-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-flush-capability193-reviewed-ata-protocol-classification194.md
read_channel: mixed
read_channel_detail: 本席读取固定 Git 与本机具名原件、受领规范，并以独立 GitHub GET 对照四完整 ref 与提交对象、固定 Contents 和两 PR 全部讨论。
guidance_scope:
  MyOS2: 现行 16 项，工作令 L1–610
  MA: 1.1-r10.359 共用 01–14、16 全文与接收配套
  Mne: 本人接收、交接正确性及命名指定范围
  personal_rule_entries: 28
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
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
input_versions:
  I:
    path: agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 3f9a4b965f09
    sha256_short12: 225b855c0fbb
    bytes: 57863
    source_identity: 263 原设计席、实例及 X15 发表职责
    source_identity_lines: [7, 16]
    uses:
    - {data: 193 的刷新能力题目, lines: [542, 544]}
    - {data: 263 原设计署名和发表职责, lines: [7, 16]}
    - {data: 263 的逐件来源和成品回读取数要求, lines: [621, 632]}
    - {data: 上轮逐件来源、图版本与正文回读约定, lines: [619, 632]}
    - {data: 成品冻结、逐链接回读与取数范围, lines: [632, 632]}
    - {data: 五批窗口、计数和原分工, lines: [638, 639]}
    - {data: 当前窗口实际采用的规范范围, lines: [639, 639]}
    - {data: 上一轮 G00、G04 与权限边界, lines: [640, 644]}
  J:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
    commit_short12: 6187c9b07a86
    git_blob_short12: a2be7b9cf7eb
    sha256_short12: a64aa6298d20
    bytes: 34246
    source_identity: 192 裁定发表件的 X15 署名与可见配置
    source_identity_lines: [5, 10]
    uses:
    - {data: 192 裁定、X15 采纳与独审原件起点, lines: [76, 88]}
  K:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 7e3707ad3b57
    sha256_short12: 210a5f0eb6a1
    bytes: 8424
    source_identity: 192 检查点的 X15 署名与可见配置
    source_identity_lines: [5, 10]
    uses:
    - {data: 上一轮计数点, lines: [99, 100]}
    - {data: 已完成的 2/5 点, lines: [99, 100]}
  M:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md
    commit_short12: 6d5a42f56122
    git_blob_short12: 12ce860baf0f
    sha256_short12: c064eb8b811c
    bytes: 62238
    source_identity: 193 作者、真实实例、可见配置与发表职责
    source_identity_lines: [9, 16]
    uses:
    - {data: 193 执行六件的作者署名入口, lines: [9, 16]}
    - {data: 其余五件的版本和字节数, lines: [866, 873]}
  P:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
    commit_short12: 6d5a42f56122
    git_blob_short12: a50561fda741
    sha256_short12: 66253acf8b05
    bytes: 34137
    source_identity: 193 作者、真实实例、可见配置与发表职责
    source_identity_lines: [9, 16]
    uses:
    - {data: 193 十案输出, lines: [195, 206]}
    - {data: 193 两路和最终重数的八项合计, lines: [210, 214]}
  F:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
    commit_short12: 6d5a42f56122
    git_blob_short12: 435bfd9e7c58
    sha256_short12: 9d5997176a29
    bytes: 43818
    source_identity: 193 作者、真实实例、可见配置与发表职责
    source_identity_lines: [8, 15]
    uses:
    - {data: 事实件原用途, lines: [117, 117]}
    - {data: 事实图的 CAPACITY 键, lines: [469, 469]}
    - {data: 旧事实图引用 CAPACITY 的四边, lines: [491, 494]}
    - {data: 旧事实图全部证据键定义, lines: [467, 474]}
  G:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
    commit_short12: 6d5a42f56122
    git_blob_short12: f9958b8068c4
    sha256_short12: 081def53daa8
    bytes: 10808
    source_identity: 193 作者、真实实例、可见配置与发表职责
    source_identity_lines: [10, 17]
    uses:
    - {data: DOT 原用途, lines: [64, 64]}
    - {data: DOT 的 CAPACITY 键, lines: [96, 96]}
    - {data: 旧 DOT 对应四条有向边, lines: [115, 118]}
    - {data: 旧 DOT 全部证据键定义, lines: [94, 101]}
  D:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
    commit_short12: 6d5a42f56122
    git_blob_short12: f88a0a4333ba
    sha256_short12: 63c4238d7a8d
    bytes: 82024
    source_identity: 193 作者、真实实例、可见配置与发表职责
    source_identity_lines: [8, 15]
    uses:
    - {data: 193 冻结时的 D00 与计数, lines: [174, 188]}
    - {data: 25 个历史签闭原条目, lines: [190, 215]}
    - {data: 两条 R192 当时的待审记录, lines: [217, 219]}
    - {data: 42 个继承技术待证和原条目索引, lines: [221, 263]}
    - {data: U192-02 的原重开条件, lines: [263, 263]}
    - {data: 193 的新增技术待证和重开条件, lines: [265, 266]}
  E:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
    commit_short12: 6d5a42f56122
    git_blob_short12: 11d6d23508ff
    sha256_short12: 0d52cc4f12b6
    bytes: 29230
    source_identity: 193 作者、真实实例、可见配置与发表职责
    source_identity_lines: [9, 16]
    uses:
    - {data: 193 八段具名引文及其断言, lines: [335, 426]}
    - {data: 证据件原用途, lines: [250, 250]}
    - {data: 低阈值样例与有序键，CAPACITY 在 L438, lines: [437, 438]}
    - {data: 旧图版本、字节和取数位置, lines: [430, 433]}
    - {data: F06 样例及证据键原序, lines: [437, 438]}
  P190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md
    commit_short12: 06c13a4e7176
    git_blob_short12: 49675a57011f
    sha256_short12: bf5352226d7f
    bytes: 21439
    source_identity: 190 作者署名及 X14 发表职责
    source_identity_lines: [8, 15]
    uses:
    - {data: 190 的三步命令字段对照, lines: [297, 301]}
    - {data: 旧批追到调用入口的范围, lines: [297, 301]}
  A:
    path: mykernel/include/linux/drivers/ata.h
    commit_short12: a039d9803ade
    git_blob_short12: 3914125da6b4
    sha256_short12: 5a395f378934
    bytes: 35708
    source_identity: 文件许可与版权登记
    source_identity_lines: [1, 5]
    uses:
    - {data: 八个入选的协议枚举, lines: [532, 539]}
    - {data: 两字容量的枚举起点 60, lines: [59, 59]}
    - {data: 四字容量的枚举起点 100, lines: [82, 82]}
    - {data: u32 取字偏移和左移表达式, lines: [575, 578]}
    - {data: u64 取字偏移和左移表达式, lines: [579, 584]}
    - {data: 四个标志及 UNKNOWN 声明, lines: [523, 531]}
    - {data: 八个协议名和右侧表达式, lines: [532, 539]}
    - {data: 四个单独标志的位权, lines: [525, 528]}
    - {data: 八个具名成员的组合表达式, lines: [532, 539]}
    - {data: BITS 的四个标志定义, lines: [525, 528]}
    - {data: ENUM 的八个具名表达式, lines: [532, 539]}
  H:
    path: mykernel/include/linux/drivers/libata.h
    commit_short12: a039d9803ade
    git_blob_short12: 5dc4e0c52afc
    sha256_short12: 6f97920a0ea2
    bytes: 72567
    source_identity: 文件许可与版权登记
    source_identity_lines: [1, 4]
    uses:
    - {data: 五个布尔分类函数, lines: [1026, 1044]}
    - {data: 任务文件的协议字段声明, lines: [504, 506]}
    - {data: 五个取 u8 返回 bool 的定义及表达式, lines: [1026, 1044]}
    - {data: DMA、NCQ 和数据分类的返回表达式, lines: [1034, 1044]}
    - {data: PIO 与 DMA 两个逐位分类, lines: [1030, 1036]}
    - {data: 数据分类所用的两位, lines: [1042, 1044]}
    - {data: 队列命令类型开头与嵌入的 tf 字段, lines: [587, 598]}
    - {data: 五个具名定义的位置, lines: [1026, 1044]}
    - {data: ATAPI 返回表达式, lines: [1027, 1027]}
    - {data: PIO 返回表达式, lines: [1031, 1031]}
    - {data: DMA 返回表达式, lines: [1035, 1035]}
    - {data: NCQ 返回表达式, lines: [1039, 1039]}
    - {data: 数据类返回表达式中的两项掩码, lines: [1043, 1043]}
    - {data: DMA 的签名和返回表达式, lines: [1034, 1036]}
  C:
    path: mykernel/drivers/ata/libata-core.c
    commit_short12: a039d9803ade
    git_blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    source_identity: 文件名、许可与版权登记
    source_identity_lines: [1, 6]
    uses:
    - {data: 按协议选择被调名的函数, lines: [507, 515]}
    - {data: LBA 分支对两组宏和枚举名的选择, lines: [66, 73]}
    - {data: 分支条件和两个被调名, lines: [510, 514]}
    - {data: 按 DMA 布尔值选定的两个分支, lines: [511, 514]}
    - {data: 待分类字节的实际消费边界, lines: [507, 515]}
    - {data: 局部任务文件与 PIO 协议赋值, lines: [126, 133]}
    - {data: 传递局部任务文件的调用, lines: [143, 143]}
    - {data: 接收形参、任务文件拷贝及调用, lines: [110, 123]}
    - {data: 读取 qc 的协议字段并选择被调名, lines: [507, 515]}
    - {data: DMA 分类的函数体调用, lines: [511, 511]}
    - {data: 任务文件的命令与协议两项赋值, lines: [131, 133]}
    - {data: 拷贝任务文件后传入 qc 的调用, lines: [119, 123]}
    - {data: 按 DMA 布尔结果选择两个源码被调名, lines: [511, 514]}
    - {data: ISSUE 的条件与两个被调名, lines: [510, 514]}
    - {data: 本批技术待证对应的源码函数, lines: [507, 515]}
  T:
    path: mykernel/include/linux/kernel/types.h
    commit_short12: a039d9803ade
    git_blob_short12: ef531baa8317
    sha256_short12: 455ddf978d1c
    bytes: 6524
    source_identity: 许可与头文件保护名
    source_identity_lines: [1, 3]
    uses:
    - {data: bool 的 _Bool 类型定义, lines: [46, 46]}
  U:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    git_blob_short12: 101d49bbd30f
    sha256_short12: e169e4f1c4f8
    bytes: 906
    source_identity: 许可与文件说明
    source_identity_lines: [1, 7]
    uses:
    - {data: u8 与 __u8 的别名, lines: [11, 17]}
  UC:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    git_blob_short12: 14802a5ae5f4
    sha256_short12: 99eec9bd74a3
    bytes: 874
    source_identity: 许可与文件说明
    source_identity_lines: [1, 7]
    uses:
    - {data: __u8 的 unsigned char 定义, lines: [19, 21]}
  FL_time:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    git_blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    source_identity: 选项脚本原文件的 global options 入口
    source_identity_lines: [4, 7]
    uses:
    - {data: time 的 flags 原句, lines: [41, 41]}
  PA_time:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    git_blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    source_identity: 源文件标识、许可与版权登记
    source_identity_lines: [1, 6]
    uses:
    - {data: time 的 panic 原句, lines: [79, 79]}
  FL_historical:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    git_blob_short12: 69f129d529fe
    sha256_short12: fb42dce04a4a
    bytes: 2546
    source_identity: 选项脚本原文件的 global options 入口
    source_identity_lines: [4, 7]
    uses:
    - {data: 历史 master 的 flags 原句, lines: [40, 40]}
  PA_historical:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    git_blob_short12: a66882bf491d
    sha256_short12: 45f2862ffa29
    bytes: 6476
    source_identity: 源文件标识、许可与版权登记
    source_identity_lines: [1, 6]
    uses:
    - {data: 历史 master 的 panic 原句, lines: [79, 79]}
  FL_direct:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    git_blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    source_identity: 选项脚本原文件的 global options 入口
    source_identity_lines: [4, 7]
    uses:
    - {data: direct master 的 flags 原句, lines: [41, 41]}
  PA_direct:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    git_blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    source_identity: 源文件标识、许可与版权登记
    source_identity_lines: [1, 6]
    uses:
    - {data: direct master 的 panic 原句, lines: [79, 79]}
  L0:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: 6187c9b07a86
    git_blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 610]}
    - {data: 工作令对枚举与正式 P2 窗的划分, lines: [541, 547]}
    - {data: 工作令第 31 条的实读、分工、回避和停点, lines: [600, 610]}
  L1:
    path: agent-workspace/README.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 1deef3891013
    sha256_short12: 3eacc59b473a
    bytes: 4893
    source_identity: 原件标题
    source_identity_lines: [1, 1]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 52]}
  L2:
    path: agent-workspace/conventions.md
    commit_short12: 6187c9b07a86
    git_blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    source_identity: 原件标题
    source_identity_lines: [1, 1]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 63]}
    - {data: 来源、身份及证据要求, lines: [50, 59]}
    - {data: 公约启动原句, lines: [6, 6]}
  L3:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 6187c9b07a86
    git_blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    source_identity: 原件标题
    source_identity_lines: [1, 1]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 117]}
    - {data: 正式引文的锚定与独立可核要求, lines: [22, 32]}
    - {data: 公开快照和引文要求, lines: [15, 32]}
    - {data: 本地 P9 的分支对照与边界, lines: [77, 89]}
  L4:
    path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 4d22d565ab9e
    sha256_short12: 87611ad53e68
    bytes: 9294
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 108]}
    - {data: 全 ID、原件与重开条件的登记规则, lines: [47, 62]}
  L5:
    path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
    commit_short12: 6187c9b07a86
    git_blob_short12: a0156f00594d
    sha256_short12: 9fbdaf9a174b
    bytes: 3542
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 41]}
  L6:
    path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 9a8b0d039cef
    sha256_short12: 3c4665950f27
    bytes: 3392
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 45]}
    - {data: 裁定与后继合同同轮办理, lines: [27, 45]}
  L7:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 2dd70d822b3b
    sha256_short12: a60f26834a71
    bytes: 6281
    source_identity: 原标头中的 produced_by
    source_identity_lines: [8, 8]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 79]}
    - {data: 暂态写入的核查与回读, lines: [30, 69]}
  L8:
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 3b92828411e5
    sha256_short12: 4170527390d2
    bytes: 6476
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 68]}
    - {data: 合包粒度与工程增量, lines: [39, 51]}
    - {data: 合包和新实例亲自取证, lines: [48, 61]}
  L9:
    path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
    commit_short12: 6187c9b07a86
    git_blob_short12: ae8f04daa248
    sha256_short12: e2f8e1ad062d
    bytes: 4821
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 58]}
  L10:
    path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
    commit_short12: 6187c9b07a86
    git_blob_short12: c84b0e04c524
    sha256_short12: 256e51a561a5
    bytes: 5479
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 65]}
  L11:
    path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
    commit_short12: 6187c9b07a86
    git_blob_short12: a66d24912f6f
    sha256_short12: 94610f2cbccc
    bytes: 7060
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 68]}
  L12:
    path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 9ad1f8667620
    sha256_short12: b48ecd092860
    bytes: 15159
    source_identity: 原标头中的 produced_by
    source_identity_lines: [7, 7]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 140]}
  L13:
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 5f2b12f75534
    sha256_short12: 078c013e797e
    bytes: 4714
    source_identity: 原标头中的 produced_by
    source_identity_lines: [6, 6]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 59]}
  L14:
    path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 56dddd4d796d
    sha256_short12: 15df133f06ce
    bytes: 10466
    source_identity: 原标头中的 produced_by
    source_identity_lines: [8, 8]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 67]}
  L15:
    path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 968a986742bb
    sha256_short12: 5663f6a293fe
    bytes: 14981
    source_identity: 原标头中的 produced_by
    source_identity_lines: [8, 8]
    uses:
    - {data: 本人接收此项规定范围，核其在本项目的适用性, lines: [1, 122]}
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical:
    flags: "\t-m64 -mcmodel=large -fPIE \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
open_questions:
- R193-01 的六处用途、四条旧边和低阈值样例须经 194 具名独审判闭。
- 继承 43 条技术待证，其完整 ID、原出处、重开条件见 193 固定延期件。
- 一次实际分支处的协议字段与所选被调者需要能对应固定源的装入对象及同次留存记录。
---

# 264 号合同　八个 ATA/ATAPI 协议值的分类与分派

同一协议字节在头文件里有五个布尔分类，驱动在一个调用点只读取其中一个。194 要交付一张八行对照表，读者可以从具名枚举复算每一行，再从各行取得分支及其源码被调名。190 已追到任务文件拷贝和调用入口，193 研究的是 IDENTIFY 刷新能力。本批从源码中的协议名、分类函数和条件分支取得增量。[190 的三步命令字段对照](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L297-L301) · [193 的刷新能力题目](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L542-L544) · [八个入选的协议枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539) · [五个布尔分类函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1044) · [按协议选择被调名的函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515)

## 193 的裁定与原件

正式 263、192 的具名独审及采纳、上一轮检查点同在 lead 短提交 `6187c9b07a86`。263 由 MYOS2-LEAD-002-CODEX-DESIGN-193（实例 `01a26f78-b716-7290-8332-534424e56db2`）设计。193 六件发表在 exec 短提交 `6d5a42f56122`。作者 MYOS2-LEAD-002-CODEX-EXEC-53，实例 `01a26f88-aeea-7cc2-85c2-c59ab2e87268`，可见配置 gpt-6.2-sol / max。作者本人于上海时间 21:34:10 完成 G04 并停笔，原证明 SHA-256 短 12 为 `df14d803258d`。[263 原设计署名和发表职责](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L7-L16) · [192 裁定、X15 采纳与独审原件起点](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L76-L88) · [上一轮计数点](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md#L99-L100) · [193 执行六件的作者署名入口](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L9-L16) · [其余五件的版本和字节数](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L866-L873) · [EXEC-53 本人交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7673229026)

独审 MYOS2-LEAD-002-CODEX-REVIEW-193，实例 `01a26f9d-59ae-7452-b80a-e823c05e2214`，可见配置 gpt-6.2-astra / max。X15 采纳技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 与正式裁定 `RETURN_DOCUMENTATION`。十案的 100 项输出和八项合计通过，独审复核 P6 为 8/8/0。R192-01、R192-02 已分别签闭。本批唯一 D00 是 `CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01`。独审原件 25,892 字节、183 行，SHA-256 短 12 为 `0769a9790356`。原件 L7–14 是署名、L82–94 是裁定和边界、L169–175 是签闭与账目、L179–181 是本次退回和独立判闭条件。194 的首次 G00 从 264 实际发表提交取同轮三件，从发表的裁定中按字节和摘要定位嵌入原件，分别记录这些原行对应的实际发表行及 X15 采纳段。[193 十案输出](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L195-L206) · [193 两路和最终重数的八项合计](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L210-L214) · [193 八段具名引文及其断言](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L335-L426)

## R193-01　逐处补齐 CAPACITY 的取字出处

在 194 的事实件、DOT 的注释和证据件，各自保留对应的两处 193 原记录，逐条登记旧路径、固定版本、物理行、原用途、原窗实际能取到的内容，以及新的用途和取数位置。193 的六件保留原字节。四条旧边和低阈值样例都从 193 的固定图读取。[263 的逐件来源和成品回读取数要求](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L621-L632)

| 193 固定原件 | 旧来源登记 | 旧键或样例 |
| --- | --- | --- |
| 事实件 | [事实件原用途](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L117) | [事实图的 CAPACITY 键](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L469) |
| DOT | [DOT 原用途](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L64) | [DOT 的 CAPACITY 键](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L96) |
| 证据件 | [证据件原用途](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L250) | [低阈值样例与有序键，CAPACITY 在 L438](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L437-L438) |

核心函数在 LBA 分支中选择 `ata_id_u64(id, ATA_ID_LBA_CAPACITY_2)` 或 `ata_id_u32(id, ATA_ID_LBA_CAPACITY)`。具体字号从另一个文件取得。补正可以在六处分别列出符号选择、枚举起点及各自的取字宏。也可把原 core 窗的用途收窄到分支和符号选择，在每处仍使用具体字号或偏移的地方就地登记相应枚举和宏。可在本文件头按键复用对象版本，每条用途可独立追到其全部依据。[LBA 分支对两组宏和枚举名的选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [两字容量的枚举起点 60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59) · [四字容量的枚举起点 100](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82) · [u32 取字偏移和左移表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578) · [u64 取字偏移和左移表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L579-L584)

**独立判闭条件。** 独审从每条补正登记和证据样例分别回溯。仅凭各自列出的来源，应能还原所承诺的层次。涉及具体字号时，复得 W60、W61 分别贡献位移 0、16，W100、W101、W102、W103 分别贡献 0、16、32、48。再从旧 YAML 和 DOT 分别解出 `cfg.lba48_false`、`cfg.lba48_true`、`cfg.below_threshold`、`cfg.at_or_above_threshold` 的有向端点、案序和证据键序，核对 CAPACITY 在每个序列中的位置。从旧证据 L437–438 单独取 F06 样例，与两图同一边及每个证据键对回。旧图的 Git Blob／SHA-256 短 12／字节数从固定原字节复测，并与旧证据版本表对照。六处、四边和样例均可回取相应声明后，独审才签闭该全 ID。作者交付时保留 `OPEN / CORRECTED_AWAITING_INDEPENDENT_REVIEW`，任何缺口由独审标明具体入口。[旧事实图引用 CAPACITY 的四边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L491-L494) · [旧 DOT 对应四条有向边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L115-L118) · [旧事实图全部证据键定义](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L467-L474) · [旧 DOT 全部证据键定义](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L94-L101) · [旧图版本、字节和取数位置](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L430-L433) · [F06 样例及证据键原序](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L437-L438)

## 194 的八行普通值表

每案使用一个具名协议。下表提供输入名和案序，数值须从固定枚举右侧读取。枚举的四个标志定义和八个协议成员分别定位。本题域只取表中八名，文件另列的 `ATA_PROT_UNKNOWN` 可作域界标记。[四个标志及 UNKNOWN 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L523-L531) · [八个协议名和右侧表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539)

| 案 | 协议名 |
| --- | --- |
| P01 | `ATA_PROT_NODATA` |
| P02 | `ATA_PROT_PIO` |
| P03 | `ATA_PROT_DMA` |
| P04 | `ATA_PROT_NCQ_NODATA` |
| P05 | `ATA_PROT_NCQ` |
| P06 | `ATAPI_PROT_NODATA` |
| P07 | `ATAPI_PROT_PIO` |
| P08 | `ATAPI_PROT_DMA` |

1. 每行保存九项输出。`protocol_value` 为枚举展开后的整数，`dma_mask` 与 `data_mask` 为源码返回表达式作布尔转换前的两个整数，`atapi,pio,dma,ncq,data` 为五个布尔结果，`callee` 为分支中的完整被调名。两个掩码各用明确的源码表达式，五个结果在 YAML 用原生布尔值。主表、事实件每个字段都标单位或类型。头文件中 `ata_taskfile.protocol` 是 u8，五个函数取 u8 并返回 bool。另列基础类型的来源。[任务文件的协议字段声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L506) · [五个取 u8 返回 bool 的定义及表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1044) · [u8 与 __u8 的别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17) · [__u8 的 unsigned char 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L19-L21) · [bool 的 _Bool 类型定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) · [分支条件和两个被调名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L510-L514)
2. 路 A 按枚举的移位、按位或、按位与和函数返回类型求九项。路 B 重新从原八个成员的右侧建立每一标志的具名成员集合，按集合成员关系推五个布尔值，按集合与四个独立位权之和重建整数和掩码，再用实际分支条件取得被调名。两路分别保存原始八行，避免复用对方的结果、汇总或期望表。逐字段对齐 72 项，逐路从自己的八行重数八项合计，依次为案数、atapi、pio、dma、ncq、data 为真的个数及两个被调名的各自计数（PIO 名称在先）。从最终八行再独立重数。事实件和主表保留三组实测合计及各自的来源行。[四个单独标志的位权](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L528) · [八个具名成员的组合表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539) · [DMA、NCQ 和数据分类的返回表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1044) · [按 DMA 布尔值选定的两个分支](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511-L514)
3. 用 P04/P05 检查同为 NCQ 的两名如何区分有无数据，用 P06/P07 检查同为 ATAPI 的两名如何区分 PIO 和非 PIO，用 P07/P08 比较同为 ATAPI 数据协议时的分支。全表独立核数据分类等于 PIO 集合与 DMA 集合的并集，两个静态被调名的案集互斥且覆盖全部八行。说明 PIO 分类为真和选择 PIO 名称的被调者在什么输入上相同、在什么输入上不同。允许据表陈述条件，设备真正开始或完成传输的情况另有取证范围。[PIO 与 DMA 两个逐位分类](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1030-L1036) · [数据分类所用的两位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1042-L1044) · [待分类字节的实际消费边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515)
4. 固定源码有一处可把赋值、按值拷贝、读字段和选择分支串起来。记录 `myos_ata_dev_read_id` 给局部协议字段的具名值及传递该对象的调用，`myos_ata_exec_internal` 把整项任务文件拷入 `qc->tf` 后调用下一层，最后列该函数读取的字段、条件和源码被调名。标清每处的函数签名、字段或调用行。八案表是合同模型，源码中的这一次具名赋值单列。止于两个被调名，设备响应、下层实现和执行时序均在本题域之外。[局部任务文件与 PIO 协议赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L133) · [传递局部任务文件的调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [接收形参、任务文件拷贝及调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L123) · [队列命令类型开头与嵌入的 tf 字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L598) · [读取 qc 的协议字段并选择被调名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515)

本席以大小写敏感的完整标识符 `ata_is_atapi, ata_is_pio, ata_is_dma, ata_is_ncq, ata_is_data` 依次检索，左右界均为 ASCII 字母、数字、下划线之外或行界。每词每条 LF 物理行最多计一。lead@6187c9b07a86 的本主线目录 815 份 Markdown、3 份 YAML、0 份 DOT，exec@6d5a42f56122 的本工单结果目录分别为 593、387、185 份，这五词在两组各命中零行。time@a039d9803ade 的 mykernel/ 下 205 份 .c、632 份 .h，命中行数依次为 1、1、2、1、1。194 复查这三个固定集合，把函数定义和函数体调用逐条标清。旧材料也包含 `myos_ata_qc_issue`（lead 1 行、exec 16 行），据原用途保留其已知上下文。[旧批追到调用入口的范围](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L297-L301) · [五个具名定义的位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1044) · [DMA 分类的函数体调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511) · [合包粒度与工程增量](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L39-L51)

## 原字节引文和两图

证据件给出下列八个正式 P2 窗，每窗用原路径和具名定义作锚点，复制定义体内的原 1–5 个 LF 物理行、全部 TAB 和末尾 LF，并给出该窗原文直接支持的断言。枚举、类型声明、历史图和模型输入用普通定位。设计稿 P6 为 0/0/0，194 作者须在成品实测八个标签和原字节，独审另从固定 Git 对象独立复测。[正式引文的锚定与独立可核要求](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) · [工作令对枚举与正式 P2 窗的划分](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L541-L547)

| 窗 | 具名定义 | 取数用途 | 字节／TAB／LF | SHA-256 短 12 |
| --- | --- | --- | ---: | --- |
| E01 | `ata_is_atapi` | [ATAPI 返回表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1027) | 37/2/1 | `e159ef09ab60` |
| E02 | `ata_is_pio` | [PIO 返回表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1031) | 35/2/1 | `6af4348a4bb6` |
| E03 | `ata_is_dma` | [DMA 返回表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1035) | 35/2/1 | `21f66649be87` |
| E04 | `ata_is_ncq` | [NCQ 返回表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1039) | 35/2/1 | `69a8293dc4f5` |
| E05 | `ata_is_data` | [数据类返回表达式中的两项掩码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1043) | 57/2/1 | `367f8f7b9c32` |
| E06 | `myos_ata_dev_read_id` | [任务文件的命令与协议两项赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L131-L133) | 60/2/3 | `593c2eb0e1da` |
| E07 | `myos_ata_exec_internal` | [拷贝任务文件后传入 qc 的调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L123) | 75/4/5 | `bd3e06d93baf` |
| E08 | `myos_ata_qc_issue` | [按 DMA 布尔结果选择两个源码被调名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511-L514) | 111/6/4 | `cc1766d934ff` |

两图都只画八案从协议输入进入 DMA 条件、再分到两个源码被调名的关系。四个节点为协议输入、DMA 判定、PIO 名称的被调者、DMA 名称的被调者。三条有向边为输入到判定、判定到 PIO 名称、判定到 DMA 名称。节点字段固定为 `id,label,kind`，边字段为 `id,source,target,kind,condition,value_expr,case_ids,evidence_keys`。案序均随 P01–P08。两张图使用相同的节点、边和字段值。两条分支各自保存条件、案序和有序证据键。入口边证据键依次为 `INPUT,BITS,ENUM,DMA`，两条分支边再依次附 `ISSUE`。INPUT 指向 264 实际发表版本的案表，BITS 指向四个标志赋值，ENUM 指向八名的表达式，DMA 指向函数签名和掩码返回，ISSUE 指向分支和被调名。每键只声明该来源给出的数据。两图分别在本件登记每键的路径、版本、用途与行段。证据件各取一条 PIO、DMA 分支样例，独立定位两图的同一条边与全部有序键。[BITS 的四个标志定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L528) · [ENUM 的八个具名表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539) · [DMA 的签名和返回表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036) · [ISSUE 的条件与两个被调名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L510-L514)

## 六件交付、来源登记与验收

执行工单 `MYOS2-LEAD-002-CORE-CHECK-01`，批号 `CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194`。唯一结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/`。各件各自写实际作者和实例、可见型号与档位、后台认证、协调发表人、工单批号、日期时区、阶段、证据类别、状态和待证。每件在本件头列其实际消费的各来源，用路径、固定短提交和 Git Blob／SHA-256 短 12／字节数标识版本，逐用途写准确的物理行、具名符号或历史条目键。源文件写文件身份，具名成果另定位其实际署名与实例。同轮原件须按实际发表版本取回。只作导航的标签用文件名，承诺数值、图字段、引文或出处的标签直接落到可取出该项的数据。公开文本执行 P1。[来源、身份及证据要求](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/conventions.md#L50-L59) · [公开快照和引文要求](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L32) · [上轮逐件来源、图版本与正文回读约定](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L619-L632)

| 文件 | 194 的内容 |
| --- | --- |
| `facts-and-boundaries.yaml` | 八名输入、两路及最终八行九字段、三份重数、关系检验，四节点三边及键定义，旧事实件两处 CAPACITY 的补正。 |
| `kernel-ata-protocol-classification-paths.dot` | 同一张分派图及取数键。用独立注释定位旧 DOT 的两处补正，旧图边与本批新图分别取数。 |
| `kernel-ata-protocol-classification.md` | 协议名和字段来源、八行结果、两路和最终汇总、三个成对对照、具名输入到读取协议的源码片段以及固定范围查重。 |
| `deferred-findings.yaml` | 继承各完整 ID、原状态、原件条目和重开条件。补正文档、既有签闭和技术待证分别登记。 |
| `evidence.md` | 八窗及断言、两图版本和两条新样例。逐处回溯旧证据登记与低阈值样例，给出四条旧边的两图对照。 |
| `MANIFEST.md` | 最后冻结。列其余五件实际版本、字节数及可取数入口。标出本批两图的版本、字段和两条样例，以及 R193-01 的六处补正入口。 |

先冻结事实件与 DOT。在证据件头部各写两件实际 Git Blob、SHA-256 短 12、字节数，以及两图分别保存证据键、节点、边的物理行和样例原行。作者和独审都从可交付字节重新解析 YAML 与 DOT（含有向端点、案序和证据键序），从最终八行重新计算八项合计，逐值、逐类型和两路结果、主表三行汇总交叉核对。从各 Markdown 的 YAML 头闭合行之后逐个解析普通正文链接，保留同目标重复出现，按 Markdown 所在目录解析相对链接，覆盖含嵌套标签的链接。对每条数据链接分别检查标签、来源登记、固定目标和单凭该范围能取得的数据，私有自检记录解析器、版本、正文物理范围和确数。[成品冻结、逐链接回读与取数范围](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L632)

193 作者冻结时历史文档 25 条，待独审 2 条，技术待证 43 条。依 193 签闭原件将两条 R192 加入历史签闭，因此 194 起始账为 27 个已闭文档、1 个待补正文档、43 个技术待证。原 ID 与旧原件逐条对应。补正 R193-01 后仍留待本批独审。新增技术待证 `MyOS2:194:U194-01` 只问一次实际到达 `myos_ata_qc_issue` 时的协议字段与所选被调者。重新打开须有能对应固定源码的装入对象，以及同一命令在分支处的协议值和分支去向的既有记录。U192-02 所需的是地址解码输入与消费者，U193-01 所需的是设备配置原字和前后 flags，各沿原条件保存。预期 194 作者冻结账为 27 个历史签闭、1 个待独审、44 个技术待证。可直接按原记录键和固定行段追溯。[193 冻结时的 D00 与计数](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L174-L188) · [25 个历史签闭原条目](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L190-L215) · [两条 R192 当时的待审记录](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L217-L219) · [42 个继承技术待证和原条目索引](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L221-L263) · [U192-02 的原重开条件](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L263) · [193 的新增技术待证和重开条件](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L265-L266) · [本批技术待证对应的源码函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515) · [全 ID、原件与重开条件的登记规则](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L47-L62)

## 发表和读回

1. 本席交回时本窗已完成 2/5。X15 将 193 独审原件及采纳、264 合同和检查点同轮发表，PR17 发令、PR16 导航，lead G04 成功才计 3/5。历史首次设计发表数 C12=9、C13=1、X14=22，X15 随该次实际回读由 2 进到 3。194 在这次回读后由 X15 另行派单，当前作者和独审均为 `UNASSIGNED`，首次 G00 为 `NOT_TAKEN`。EXEC-54 的预期交付标记只用于发布时零命中检查。195 裁定与 266（196 合同）G04 后为 5/5，停在 196 作者派单前。[已完成的 2/5 点](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md#L99-L100) · [五批窗口、计数和原分工](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L638-L639) · [裁定与后继合同同轮办理](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L27-L45)
2. 各席按工作令 §31 本人接收现行 16 项 MyOS2 规范，含工作令 L1–610、MyOS2 采用的 MA 1.1-r10.359 共用 01–14、16 全文与接收配套、Mne 接收和命名的指定局部，以及本席固定材料。MA 自身采用的 r11.373 保留其原适用范围。新一轮作者用 Sol / max，独审和后继设计各用独立 Astra / max 实例。194 独审回避本合同设计者及 194 作者，实记各方的任务 ID 与客户端可见配置。X15 为唯一协调、采纳和远端发表人。[工作令第 31 条的实读、分工、回避和停点](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610) · [合包和新实例亲自取证](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L48-L61) · [当前窗口实际采用的规范范围](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L639)
3. 本席于上海时间 21:53:34–21:53:43 以 GitHub GET 核四个完整 ref 及所指 Git 提交，lead、exec、time、direct master 短 12 依次为 `6187c9b07a86`、`6d5a42f56122`、`a039d9803ade`、`265f8a5a04cd`。正式 263 同轮三件与 193 执行六件的固定 Contents 均等于本地 Git 原字节。PR16 为 Open/Ready，PR17 为 Open/Draft，顶评／评审／行评数量分别为 30/1/0 和 388/30/0，各核至空页。193 发令和 EXEC-53 本人交付旧标记各命中唯一原评。这是本次设计读取的时点。194 作者另于首次 G00 亲自重核四 ref 与其提交、两 PR 正文及三类全分页、单写状态、实际 264 同轮三件及 193 固定六件，核执行父和 2,488 个非树对象、空的新目录、194 发令唯一与实际绑定作者的交付标记为零。[193 的发令回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7672895335) · [193 的作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7673229026)
4. time 与历史 source-master@e8e60cd19540 的 flags、panic 原句分别在本侧命中一次、配对侧为零。direct master 两个 Blob 均与 time 相同。实时分支身份按完整 ref 和提交对象核定，实时 P9.7 排他条件未成立。索引保留 `branch_canary_quotes, startup_selfcheck_quote, read_channel, self_check`。[time 的 flags 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [time 的 panic 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 master 的 flags 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [历史 master 的 panic 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [direct master 的 flags 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [direct master 的 panic 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) · [公约启动原句](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/conventions.md#L6) · [本地 P9 的分支对照与边界](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L89)
5. 194 作者于本人 G00 后完成 G01–G03，交回冻结六件、自检与交回单。X15 核预期父、旧树逐项保留及六件净增，在原执行分支以 `force=false` 发表。作者本人 G04 核实际提交、固定及活动 Contents、API Blob、旧树、两 PR 全分页和唯一回执，再交回 `READY_FOR_MAINLINE_REVIEW / STOP_WRITING`。之后独审从固定材料复算，分别签技术裁定、正式裁定、R193-01 和 D00。遇写入暂态先确认实际远端效果和既有唯一回执。[上一轮 G00、G04 与权限边界](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L640-L644) · [暂态写入的核查与回读](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L30-L69)

阶段 2 范围为固定文本、原始字节和普通值。完整本地 P9、项目程序与脚本、预处理、编译、链接、Graphviz、VM、真实设备 I/O、安全测试和项目运行均为 `NOT_RUN`。

设计签署人 `MYOS2-LEAD-002-CODEX-DESIGN-194`，实例 `01a26fa9-f977-7bf1-9d3b-65731e08617c`，可见配置 `gpt-6.2-astra / max`。协调发表人 `MYOS2-A-X15`，实例 `01a26a95-55c4-74d2-9dcc-b5e70c61629d`，可见配置 `gpt-6.3-astra / ultra`。后台认证 `UNATTESTED`。
