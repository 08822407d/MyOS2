---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194
role: author
product: kernel-ata-protocol-classification.md
record_type: bounded_ordinary_value_report
evidence_class: 固定源、合同普通值、独立计算和有界检索
authored_by: MYOS2-LEAD-002-CODEX-EXEC-54
author_task_id: 01a26fb9-7420-7490-866e-7b90cf8c630b
produced_by: gpt-6.2-sol
client_model: gpt-6.2-sol
client_reasoning_effort: max
model_per_owner: gpt-6.2-sol / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
lead_short12: 9fd9d54f51f3
exec_parent_short12: 6d5a42f56122
read_channel: mixed
read_channel_detail: 固定本机 Git 原字节与普通值。本人首次 G00 和固定入参另以 GitHub GET 核回。
status: final
author_state: FROZEN_CANDIDATE
publication_status: PENDING_X15_PUBLICATION
mainline_acceptance: PENDING
actual_G04: PENDING_X15_PUBLICATION
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_programs_and_scripts: NOT_RUN
preprocess: NOT_RUN
build: NOT_RUN
link: NOT_RUN
graphviz: NOT_RUN
vm: NOT_RUN
real_io: NOT_RUN
security_tests: NOT_RUN
open_questions:
- CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 已补正，待具名独审。
- MyOS2:194:U194-01 待能对应固定源的装入对象，以及同一命令的分支输入和去向记录。
- 延期件保留 43 个既有技术待证的完整 ID 和原重开条件。
inputs_read:
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/drivers/libata.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/drivers/ata/libata-core.c
- agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md
input_versions:
  A:
    path: mykernel/include/linux/drivers/ata.h
    commit_short12: a039d9803ade
    git_blob_short12: 3914125da6b4
    sha256_short12: 5a395f378934
    bytes: 35708
    source_identity: 许可与版权
    source_identity_lines:
    - 1
    - 5
    uses:
    - lines:
      - 523
      - 539
      data: 枚举名与域界。UNKNOWN 独立声明在 L531。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L523-L539
      symbol: enum ata_prot_flags
    - lines:
      - 525
      - 528
      data: 四个标志的位权
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L528
    - lines:
      - 531
      - 531
      data: UNKNOWN 的独立声明
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L531
    - lines:
      - 532
      - 539
      data: 入选八个成员的右侧表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539
    - lines:
      - 532
      - 532
      data: ATA_PROT_NODATA 表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532
    - lines:
      - 533
      - 533
      data: ATA_PROT_PIO 表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L533
    - lines:
      - 534
      - 534
      data: ATA_PROT_DMA 表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L534
    - lines:
      - 535
      - 535
      data: ATA_PROT_NCQ_NODATA 表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L535
    - lines:
      - 536
      - 536
      data: ATA_PROT_NCQ 表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L536
    - lines:
      - 537
      - 537
      data: ATAPI_PROT_NODATA 表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L537
    - lines:
      - 538
      - 538
      data: ATAPI_PROT_PIO 表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L538
    - lines:
      - 539
      - 539
      data: ATAPI_PROT_DMA 表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L539
  H:
    path: mykernel/include/linux/drivers/libata.h
    commit_short12: a039d9803ade
    git_blob_short12: 5dc4e0c52afc
    sha256_short12: 6f97920a0ea2
    bytes: 72567
    source_identity: 许可与版权
    source_identity_lines:
    - 1
    - 4
    uses:
    - lines:
      - 504
      - 506
      data: 任务文件协议字段 u8。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L506
      symbol: struct ata_taskfile
    - lines:
      - 529
      - 529
      data: 任务文件 typedef 名 ata_tf_s。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L529
      symbol: ata_tf_s
    - lines:
      - 598
      - 598
      data: 队列命令的嵌入字段 ata_tf_s tf。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L598
      symbol: struct ata_queued_cmd
    - lines:
      - 628
      - 628
      data: 队列命令 typedef 名 ata_q_cmd_s。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L628
      symbol: ata_q_cmd_s
    - lines:
      - 1026
      - 1028
      data: atapi 的参数、返回类型及掩码。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1028
      symbol: ata_is_atapi
    - lines:
      - 1030
      - 1032
      data: pio 的参数、返回类型及掩码。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1030-L1032
      symbol: ata_is_pio
    - lines:
      - 1034
      - 1036
      data: dma 的参数、返回类型及掩码。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036
      symbol: ata_is_dma
    - lines:
      - 1038
      - 1040
      data: ncq 的参数、返回类型及掩码。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1038-L1040
      symbol: ata_is_ncq
    - lines:
      - 1042
      - 1044
      data: data 的参数、返回类型及掩码。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1042-L1044
      symbol: ata_is_data
    - lines:
      - 504
      - 506
      data: ata_taskfile.protocol 的 u8 声明
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L506
    - lines:
      - 1026
      - 1044
      data: 五个分类签名和返回表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1044
    - lines:
      - 587
      - 598
      data: 队列命令类型和 tf 字段
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L598
    - lines:
      - 1034
      - 1036
      data: DMA 掩码定义
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036
    - lines:
      - 1026
      - 1026
      data: ata_is_atapi 定义的原行
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026
    - lines:
      - 1030
      - 1030
      data: ata_is_pio 定义的原行
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1030
    - lines:
      - 1034
      - 1034
      data: ata_is_dma 定义的原行
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034
    - lines:
      - 1038
      - 1038
      data: ata_is_ncq 定义的原行
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1038
    - lines:
      - 1042
      - 1042
      data: ata_is_data 定义的原行
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1042
  T:
    path: mykernel/include/linux/kernel/types.h
    commit_short12: a039d9803ade
    git_blob_short12: ef531baa8317
    sha256_short12: 455ddf978d1c
    bytes: 6524
    source_identity: 许可及头文件保护名
    source_identity_lines:
    - 1
    - 3
    uses:
    - lines:
      - 46
      - 46
      data: bool 由 _Bool 定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46
      symbol: bool
    - lines:
      - 46
      - 46
      data: bool 的 _Bool 定义
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46
  U:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    git_blob_short12: 101d49bbd30f
    sha256_short12: e169e4f1c4f8
    bytes: 906
    source_identity: 许可和头文件说明
    source_identity_lines:
    - 1
    - 7
    uses:
    - lines:
      - 11
      - 17
      data: u8 别名以及所含 UAPI 头文件。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17
      symbol: u8
    - lines:
      - 11
      - 17
      data: u8 对应 __u8
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17
  UC:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    git_blob_short12: 14802a5ae5f4
    sha256_short12: 99eec9bd74a3
    bytes: 874
    source_identity: 许可和头文件说明
    source_identity_lines:
    - 1
    - 7
    uses:
    - lines:
      - 21
      - 21
      data: __u8 是 unsigned char。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L21
      symbol: __u8
    - lines:
      - 21
      - 21
      data: __u8 的 unsigned char 定义
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L21
  C:
    path: mykernel/drivers/ata/libata-core.c
    commit_short12: a039d9803ade
    git_blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    source_identity: 文件名、许可与版权
    source_identity_lines:
    - 1
    - 6
    uses:
    - lines:
      - 110
      - 124
      data: 接收、选中 qc、重置后拷贝 tf 及传入同一 qc。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124
      symbol: myos_ata_exec_internal
    - lines:
      - 126
      - 133
      data: 局部任务文件、初始化和 PIO 具名赋值。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L133
      symbol: myos_ata_dev_read_id
    - lines:
      - 143
      - 143
      data: 以 &tf 调用内部命令路径。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143
      symbol: myos_ata_dev_read_id
    - lines:
      - 507
      - 515
      data: 读取同一 qc 的协议字段，计算 DMA 与选择被调名。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515
      symbol: myos_ata_qc_issue
    - lines:
      - 511
      - 514
      data: 判定表达式和两个被调名
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511-L514
    - lines:
      - 126
      - 133
      data: 签名、局部 tf 和 ATA_PROT_PIO 赋值
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L133
    - lines:
      - 143
      - 143
      data: 携带 &tf 的调用
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143
    - lines:
      - 110
      - 113
      data: 签名与 ap->qcmd[ATA_TAG_INTERNAL] 的选取
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L113
    - lines:
      - 117
      - 123
      data: 重置、拷贝及调用次序
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L117-L123
    - lines:
      - 507
      - 515
      data: 函数签名、字段读取和条件分支
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515
    - lines:
      - 511
      - 511
      data: ata_is_dma 函数体调用的原行
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511
  I:
    path: agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 80dd0d797328
    sha256_short12: d21473c50737
    bytes: 58588
    source_identity: 264 设计者 MYOS2-LEAD-002-CODEX-DESIGN-194 / 01a26fa9-f977-7bf1-9d3b-65731e08617c / gpt-6.2-astra / max，及协调发表人
    source_identity_lines:
    - 7
    - 16
    uses:
    - lines:
      - 637
      - 640
      data: 九字段、两路、三组合计、对照和源码消费路径。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L637-L640
    - lines:
      - 626
      - 635
      data: 八案题给协议名和案序。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L626-L635
    - lines:
      - 642
      - 642
      data: 查重范围与完整词口径。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L642
    - lines:
      - 626
      - 635
      data: 八个合同案的输入表
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L626-L635
    - lines:
      - 628
      - 628
      data: P01 题给协议
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L628
    - lines:
      - 629
      - 629
      data: P02 题给协议
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L629
    - lines:
      - 630
      - 630
      data: P03 题给协议
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L630
    - lines:
      - 631
      - 631
      data: P04 题给协议
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L631
    - lines:
      - 632
      - 632
      data: P05 题给协议
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L632
    - lines:
      - 633
      - 633
      data: P06 题给协议
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L633
    - lines:
      - 634
      - 634
      data: P07 题给协议
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L634
    - lines:
      - 635
      - 635
      data: P08 题给协议
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L635
    - lines:
      - 637
      - 638
      data: 两路、九字段和汇总口径
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L637-L638
    - lines:
      - 642
      - 642
      data: 固定历史集合和词界要求
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L642
  T190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md
    commit_short12: 06c13a4e7176
    git_blob_short12: 49675a57011f
    sha256_short12: bf5352226d7f
    bytes: 21439
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-50 / 01a26a51-9738-7491-aa06-ec0c749115fd / gpt-6.2-sol / max，X14 发表
    source_identity_lines:
    - 8
    - 15
    uses:
    - lines:
      - 297
      - 301
      data: 旧批三步命令字段及调用入口。
      url: https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L297-L301
    - lines:
      - 301
      - 301
      data: 旧批的拷贝和调用入口记载
      url: https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L301
    - lines:
      - 297
      - 301
      data: 190 三步的固定记录
      url: https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L297-L301
candidate_inputs:
  facts-and-boundaries.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml
    version: 194 冻结候选原字节
    git_blob_short12: 6867534cb8d1
    sha256_short12: cc4f43bfa990
    bytes: 44503
    uses:
    - lines:
      - 452
      - 452
      data: P01 最终九字段
    - lines:
      - 453
      - 453
      data: P02 最终九字段
    - lines:
      - 454
      - 454
      data: P03 最终九字段
    - lines:
      - 455
      - 455
      data: P04 最终九字段
    - lines:
      - 456
      - 456
      data: P05 最终九字段
    - lines:
      - 457
      - 457
      data: P06 最终九字段
    - lines:
      - 458
      - 458
      data: P07 最终九字段
    - lines:
      - 459
      - 459
      data: P08 最终九字段
    - lines:
      - 463
      - 463
      data: 源码位运算路 A
    - lines:
      - 464
      - 464
      data: 成员集合路 B
    - lines:
      - 465
      - 465
      data: 最终明细重数
    - lines:
      - 455
      - 456
      data: P04 与 P05 最终行
    - lines:
      - 457
      - 458
      data: P06 与 P07 最终行
    - lines:
      - 458
      - 459
      data: P07 与 P08 最终行
    - lines:
      - 469
      - 469
      data: 两类集合、并集、覆盖和同异案集
    - lines:
      - 453
      - 453
      data: P02 的值与被调名
    - lines:
      - 476
      - 489
      data: 固定集合、文件数及逐词命中数
    - lines:
      - 490
      - 503
      data: 固定集合、文件数及逐词命中数
    - lines:
      - 504
      - 516
      data: 固定集合、文件数及逐词命中数
---

# ATA/ATAPI 八个具名协议的分类与分派

驱动在 `myos_ata_qc_issue` 只问 DMA 分类。八案中，DMA 为真的三案取 `myos_ata_dma_qc_issue`，其余五案取 `myos_ata_pio_qc_issue`。其中 P01、P04、P06 的 PIO 分类为假，三案的 data 分类也为假。
[判定表达式和两个被调名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511-L514)。

## 输入与九项输出

合同按 P01 至 P08 依次给出八个枚举名。四项标志位权按 PIO、DMA、NCQ、ATAPI 顺序为 1、2、4、8。两路均从协议右侧表达式取值。域界的 `ATA_PROT_UNKNOWN` 在 L531 单列。
[八个合同案的输入表](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L626-L635) · [四个标志的位权](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L528) · [UNKNOWN 的独立声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L531) · [入选八个成员的右侧表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539)。

案号和协议名为输入字符串。九项输出依次为三个十进制整数、五个布尔值和一个源码函数名字符串。 `protocol_value` 表示传给分类的 u8 普通值。`dma_mask` 和 `data_mask` 是转换之前的整数，分别由 `prot & ATA_PROT_FLAG_DMA` 和 `prot & (ATA_PROT_FLAG_PIO | ATA_PROT_FLAG_DMA)` 得到。五项 `bool` 以零为假、非零为真。事实件存原生 YAML 布尔值。
[ata_taskfile.protocol 的 u8 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L506) · [u8 对应 __u8](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17) · [__u8 的 unsigned char 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L21) · [bool 的 _Bool 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) · [五个分类签名和返回表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1044)。

| 案号 | 协议名 | protocol_value | dma_mask | data_mask | atapi | pio | dma | ncq | data | callee | 取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | `ATA_PROT_NODATA` | 0 | 0 | 0 | false | false | false | false | false | `myos_ata_pio_qc_issue` | [P01 题给协议](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L628) · [ATA_PROT_NODATA 表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532) · [P01 最终九字段](facts-and-boundaries.yaml#L452) |
| P02 | `ATA_PROT_PIO` | 1 | 0 | 1 | false | true | false | false | true | `myos_ata_pio_qc_issue` | [P02 题给协议](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L629) · [ATA_PROT_PIO 表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L533) · [P02 最终九字段](facts-and-boundaries.yaml#L453) |
| P03 | `ATA_PROT_DMA` | 2 | 2 | 2 | false | false | true | false | true | `myos_ata_dma_qc_issue` | [P03 题给协议](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L630) · [ATA_PROT_DMA 表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L534) · [P03 最终九字段](facts-and-boundaries.yaml#L454) |
| P04 | `ATA_PROT_NCQ_NODATA` | 4 | 0 | 0 | false | false | false | true | false | `myos_ata_pio_qc_issue` | [P04 题给协议](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L631) · [ATA_PROT_NCQ_NODATA 表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L535) · [P04 最终九字段](facts-and-boundaries.yaml#L455) |
| P05 | `ATA_PROT_NCQ` | 6 | 2 | 2 | false | false | true | true | true | `myos_ata_dma_qc_issue` | [P05 题给协议](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L632) · [ATA_PROT_NCQ 表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L536) · [P05 最终九字段](facts-and-boundaries.yaml#L456) |
| P06 | `ATAPI_PROT_NODATA` | 8 | 0 | 0 | true | false | false | false | false | `myos_ata_pio_qc_issue` | [P06 题给协议](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L633) · [ATAPI_PROT_NODATA 表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L537) · [P06 最终九字段](facts-and-boundaries.yaml#L457) |
| P07 | `ATAPI_PROT_PIO` | 9 | 0 | 1 | true | true | false | false | true | `myos_ata_pio_qc_issue` | [P07 题给协议](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L634) · [ATAPI_PROT_PIO 表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L538) · [P07 最终九字段](facts-and-boundaries.yaml#L458) |
| P08 | `ATAPI_PROT_DMA` | 10 | 2 | 2 | true | false | true | false | true | `myos_ata_dma_qc_issue` | [P08 题给协议](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L635) · [ATAPI_PROT_DMA 表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L539) · [P08 最终九字段](facts-and-boundaries.yaml#L459) |

## 三组合计

路 A 从移位、按位或和按位与跟到 bool 与分支。路 B 从八个原右式另建四个成员集合，通过求交和位权求和取值。两路的 72 个输出逐值逐类型相合。第三组从成品最终八行重新读取。两个被调名按 PIO、DMA 顺序给出。
[两路、九字段和汇总口径](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L637-L638)。

| 计数来源 | cases | atapi | pio | dma | ncq | data | pio_callee | dma_callee |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [源码位运算路 A](facts-and-boundaries.yaml#L463) | 8 | 3 | 2 | 3 | 2 | 5 | 5 | 3 |
| [成员集合路 B](facts-and-boundaries.yaml#L464) | 8 | 3 | 2 | 3 | 2 | 5 | 5 | 3 |
| [最终明细重数](facts-and-boundaries.yaml#L465) | 8 | 3 | 2 | 3 | 2 | 5 | 5 | 3 |

## 同类协议的对照

- P04、P05 的 NCQ 分类均为真。P04 仅有 NCQ 位，data 为假。P05 另带 DMA 位，data 为真。[P04 与 P05 最终行](facts-and-boundaries.yaml#L455-L456)。
- P06、P07 的 ATAPI 分类均为真，PIO 分别为假、真，两案均取 PIO 名称。[P06 与 P07 最终行](facts-and-boundaries.yaml#L457-L458)。
- P07、P08 的 ATAPI 和 data 均为真，DMA 分别为假、真，被调名依次为 PIO、DMA。[P07 与 P08 最终行](facts-and-boundaries.yaml#L458-L459)。
- PIO 集合为 P02、P07，DMA 集合为 P03、P05、P08，二者并集恰为五个 data 真案。两个被调名案集互斥并覆盖 P01 至 P08。
- PIO 分类与取 PIO 名称的判断在 P02、P07 双真，在 P03、P05、P08 双假。P01、P04、P06 取 PIO 名称时，PIO 分类为假。[两类集合、并集、覆盖和同异案集](facts-and-boundaries.yaml#L469)。

## 源码中的一次具名赋值链

1. `int myos_ata_dev_read_id(ata_dev_s *dev, u16 *id)` 建立局部 `ata_tf_s tf`，初始化后将 `ATA_PROT_PIO` 赋给 `tf.protocol`。L143 把 `&tf` 连同设备、缓冲及长度送给 `myos_ata_exec_internal`。[签名、局部 tf 和 ATA_PROT_PIO 赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L133) · [携带 &tf 的调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143)。
2. `unsigned myos_ata_exec_internal(ata_dev_s *dev, ata_tf_s *tf, void *buf ,size_t len)` 先得到 `ap->qcmd[ATA_TAG_INTERNAL]` 的地址作为 qc。在重置后以 `qc->tf = *tf` 拷贝整项，由 L123 传同一 qc。目的结构的字段是 `ata_tf_s tf`。[签名与 ap->qcmd[ATA_TAG_INTERNAL] 的选取](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L113) · [重置、拷贝及调用次序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L117-L123) · [队列命令类型和 tf 字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L598) · [旧批的拷贝和调用入口记载](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L301)。
3. `void myos_ata_qc_issue(ata_q_cmd_s *qc)` 用 `qc->tf.protocol` 求 DMA。按 P02 的同一具名协议值 1，DMA 为假，源码选择 `myos_ata_pio_qc_issue(qc)`。八案是合同普通值，此处是一次固定源中可追的赋值链。[函数签名、字段读取和条件分支](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515) · [DMA 掩码定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036) · [P02 的值与被调名](facts-and-boundaries.yaml#L453)。

## 固定范围查重

大小写敏感，词界为 ASCII 字母、数字、下划线之外或行界。每个词每条 LF 物理行只计一次。下表词序为 `ata_is_atapi`、`ata_is_pio`、`ata_is_dma`、`ata_is_ncq`、`ata_is_data`，末列单数 `myos_ata_qc_issue`。
[固定历史集合和词界要求](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L642)。

| 短提交和路径前缀 | 固定集合文件数 | 五类完整词 | 分派入口完整词 | 取数 |
| --- | --- | --- | --- | --- |
| `6187c9b07a86` `agent-workspace/lead/MYOS2-LEAD-002/` | .md 815 / .yaml 3 / .dot 0 | 0/0/0/0/0 | 1 | [固定集合、文件数及逐词命中数](facts-and-boundaries.yaml#L476-L489) |
| `6d5a42f56122` `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/` | .md 593 / .yaml 387 / .dot 185 | 0/0/0/0/0 | 16 | [固定集合、文件数及逐词命中数](facts-and-boundaries.yaml#L490-L503) |
| `a039d9803ade` `mykernel/` | .c 205 / .h 632 | 1/1/2/1/1 | 3 | [固定集合、文件数及逐词命中数](facts-and-boundaries.yaml#L504-L516) |

time 固定集合的五词命中均可分类为下列五个源定义和一次函数体调用。
- `ata_is_dma` 函数体调用。[ata_is_dma 函数体调用的原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511)。
- `ata_is_atapi` 定义。[ata_is_atapi 定义的原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026)。
- `ata_is_pio` 定义。[ata_is_pio 定义的原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1030)。
- `ata_is_dma` 定义。[ata_is_dma 定义的原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034)。
- `ata_is_ncq` 定义。[ata_is_ncq 定义的原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1038)。
- `ata_is_data` 定义。[ata_is_data 定义的原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1042)。

旧材料对分派入口已有记载，190 正文保留局部任务文件、重置、拷贝和调用的三个步骤。[190 三步的固定记录](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L297-L301)。

阶段 2 固定文本、原字节和八个普通值。结论止于源码条件与被调名。完整本地 P9、项目程序和脚本、预处理、编译、链接、Graphviz、VM、真实设备 I/O、安全测试和项目运行均为 `NOT_RUN`。
