---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194
role: author
product: evidence.md
record_type: exact_windows_graph_readback_and_document_correction
evidence_class: 固定源码字节、冻结图读回、旧补正的六处来源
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
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/ata.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
- mykernel/include/linux/drivers/libata.h
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
input_versions:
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
      - 66
      - 73
      data: ata_id_n_sectors 的 LBA 分段。按 ata_id_has_lba48(id) 选择 ata_id_u64 与 ATA_ID_LBA_CAPACITY_2，或 ata_id_u32 与 ATA_ID_LBA_CAPACITY。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73
      symbol: 取容量的条件／枚举／宏
    - lines:
      - 510
      - 514
      data: 分支谓词和两个完整被调名
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L510-L514
      symbol: myos_ata_qc_issue
    - lines:
      - 155
      - 159
      data: ata_dev_config_lba。函数先置 LBA 位，LBA48 判据为真时再置 LBA48 位。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L155-L159
    - lines:
      - 66
      - 73
      data: LBA 下按 LBA48 条件选 W100–W103 或 W60–W61 容量路径
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73
    - lines:
      - 160
      - 162
      data: ata_dev_config_lba。先比较逻辑扇区数与 2²⁸，达到阈值才求扩展支持，两个条件为真才置扩展刷新位。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162
    - lines:
      - 126
      - 144
      data: 具名函数定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L144
      symbol: myos_ata_dev_read_id
    - lines:
      - 126
      - 144
      data: 该具名定义签名至闭合括号
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L144
      symbol: myos_ata_dev_read_id
    - lines:
      - 131
      - 133
      data: 该短窗原字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L131-L133
      symbol: myos_ata_dev_read_id
    - lines:
      - 110
      - 124
      data: 具名函数定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124
      symbol: myos_ata_exec_internal
    - lines:
      - 110
      - 124
      data: 该具名定义签名至闭合括号
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124
      symbol: myos_ata_exec_internal
    - lines:
      - 119
      - 123
      data: 该短窗原字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L123
      symbol: myos_ata_exec_internal
    - lines:
      - 507
      - 515
      data: 具名函数定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515
      symbol: myos_ata_qc_issue
    - lines:
      - 507
      - 515
      data: 该具名定义签名至闭合括号
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515
      symbol: myos_ata_qc_issue
    - lines:
      - 511
      - 514
      data: 该短窗原字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511-L514
      symbol: myos_ata_qc_issue
    - lines:
      - 510
      - 514
      data: ISSUE 分支谓词和两个完整被调名
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L510-L514
    - lines:
      - 66
      - 73
      data: LBA 守卫及两种宏和枚举的选择
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73
    - lines:
      - 160
      - 162
      data: 阈值与扩展支持短路
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162
    - lines:
      - 66
      - 73
      data: 两种宏和枚举在 LBA 下的选择
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73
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
      - 59
      - 59
      data: ATA_ID_LBA_CAPACITY 起点 60。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59
      symbol: 取容量的条件／枚举／宏
    - lines:
      - 82
      - 82
      data: ATA_ID_LBA_CAPACITY_2 起点 100。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82
      symbol: 取容量的条件／枚举／宏
    - lines:
      - 575
      - 578
      data: ata_id_u32 对起点与起点加 1 分别放在位移 0、16。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578
      symbol: 取容量的条件／枚举／宏
    - lines:
      - 579
      - 584
      data: ata_id_u64 对起点至起点加 3 分别放在位移 0、16、32、48。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L579-L584
      symbol: 取容量的条件／枚举／宏
    - lines:
      - 525
      - 528
      data: 四个协议标志的移位赋值
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L528
      symbol: enum ata_prot_flags
    - lines:
      - 532
      - 539
      data: 八个协议枚举的右侧表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539
      symbol: enum ata_prot_flags
    - lines:
      - 687
      - 691
      data: ata_id_has_lba48。依次检查 W83 高两位、从容量字聚合的非零值、W83 位 10。前两项任一失败即返回假。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691
    - lines:
      - 525
      - 528
      data: BITS 四个协议标志的移位赋值
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L528
    - lines:
      - 532
      - 539
      data: ENUM 八个协议枚举的右侧表达式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539
    - lines:
      - 59
      - 59
      data: ATA_ID_LBA_CAPACITY = 60
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59
    - lines:
      - 82
      - 82
      data: ATA_ID_LBA_CAPACITY_2 = 100
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82
    - lines:
      - 575
      - 578
      data: ata_id_u32 取起点两字及位移
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578
    - lines:
      - 579
      - 584
      data: ata_id_u64 取起点四字及位移
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L579-L584
    - lines:
      - 59
      - 59
      data: 两字容量起点
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59
    - lines:
      - 82
      - 82
      data: 四字容量起点
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82
    - lines:
      - 575
      - 584
      data: 两个容量宏的字序和位移
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L584
  E193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
    commit_short12: 6d5a42f56122
    git_blob_short12: 11d6d23508ff
    sha256_short12: 0d52cc4f12b6
    bytes: 29230
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 9
    - 16
    uses:
    - lines:
      - 250
      - 250
      data: E193-reg 原用途与旧窗。证据件 C 键下的来源登记
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L250
    - lines:
      - 438
      - 438
      data: E193-f06 原用途与旧窗。F06 证据键序第 3 项 CAPACITY
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L438
    - lines:
      - 437
      - 438
      data: F06 原边与有序样例链接。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L437-L438
    - lines:
      - 250
      - 250
      data: 证据件 C 键下的来源登记原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L250
    - lines:
      - 438
      - 438
      data: F06 证据键序第 3 项 CAPACITY原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L438
    - lines:
      - 432
      - 432
      data: 旧证据所列三项度量
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L432
    - lines:
      - 433
      - 433
      data: 旧证据所列三项度量
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L433
    - lines:
      - 437
      - 438
      data: 旧样例的端点、条件、F06、结果和键序
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L437-L438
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
      - 608
      - 620
      data: 六处补正、四条旧边与独立判闭条件。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L608-L620
    - lines:
      - 626
      - 635
      data: 264 实际发表的输入表、八案 ID 和协议名
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L626-L635
      symbol: P01–P08 输入表
    - lines:
      - 648
      - 657
      data: 合同八窗的正式标签、原定义及约定字节度量。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L648-L657
    - lines:
      - 648
      - 657
      data: 264 的八个指定窗口和原度量
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L648-L657
    - lines:
      - 626
      - 635
      data: INPUT 264 实际发表的输入表、八案 ID 和协议名
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L626-L635
    - lines:
      - 620
      - 620
      data: 264 的独立判闭条件
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L620
  R:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: ad3a61f8b018
    sha256_short12: e45b0c7f9ca5
    bytes: 30168
    source_identity: 发表采纳人 MYOS2-A-X15 / 01a26a95-55c4-74d2-9dcc-b5e70c61629d / gpt-6.3-astra / ultra，内嵌独审 MYOS2-LEAD-002-CODEX-REVIEW-193 / 01a26f9d-59ae-7452-b80a-e823c05e2214 / gpt-6.2-astra / max
    source_identity_lines:
    - 28
    - 46
    uses:
    - lines:
      - 264
      - 266
      data: R193-01 具名退回和可选补正方式。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266
    - lines:
      - 264
      - 266
      data: R193-01 退回及依据。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266
    - lines:
      - 264
      - 266
      data: R193-01 独审原退回及判闭
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266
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
      - 1034
      - 1036
      data: DMA 分类签名及按位与返回式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036
      symbol: ata_is_dma
    - lines:
      - 84
      - 94
      data: LBA 位 0、LBA48 位 1、FLUSH_EXT 位 4 以及低 12 配置位的掩码
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L84-L94
    - lines:
      - 1026
      - 1028
      data: 具名函数定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1028
      symbol: ata_is_atapi
    - lines:
      - 1026
      - 1028
      data: 该具名定义签名至闭合括号
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1028
      symbol: ata_is_atapi
    - lines:
      - 1027
      - 1027
      data: 该短窗原字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1027
      symbol: ata_is_atapi
    - lines:
      - 1030
      - 1032
      data: 具名函数定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1030-L1032
      symbol: ata_is_pio
    - lines:
      - 1030
      - 1032
      data: 该具名定义签名至闭合括号
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1030-L1032
      symbol: ata_is_pio
    - lines:
      - 1031
      - 1031
      data: 该短窗原字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1031
      symbol: ata_is_pio
    - lines:
      - 1034
      - 1036
      data: 具名函数定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036
      symbol: ata_is_dma
    - lines:
      - 1034
      - 1036
      data: 该具名定义签名至闭合括号
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036
      symbol: ata_is_dma
    - lines:
      - 1035
      - 1035
      data: 该短窗原字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1035
      symbol: ata_is_dma
    - lines:
      - 1038
      - 1040
      data: 具名函数定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1038-L1040
      symbol: ata_is_ncq
    - lines:
      - 1038
      - 1040
      data: 该具名定义签名至闭合括号
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1038-L1040
      symbol: ata_is_ncq
    - lines:
      - 1039
      - 1039
      data: 该短窗原字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1039
      symbol: ata_is_ncq
    - lines:
      - 1042
      - 1044
      data: 具名函数定义。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1042-L1044
      symbol: ata_is_data
    - lines:
      - 1042
      - 1044
      data: 该具名定义签名至闭合括号
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1042-L1044
      symbol: ata_is_data
    - lines:
      - 1043
      - 1043
      data: 该短窗原字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1043
      symbol: ata_is_data
    - lines:
      - 1034
      - 1036
      data: DMA DMA 分类签名及按位与返回式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036
    - lines:
      - 84
      - 94
      data: 三个标志和值域
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L84-L94
  P:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    source_identity: 协议版本及起草人
    source_identity_lines:
    - 3
    - 11
    uses:
    - lines:
      - 22
      - 32
      data: 正式锚定要求。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32
    - lines:
      - 22
      - 32
      data: 正式引用的原字节和定义体要求
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32
  Y193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
    commit_short12: 6d5a42f56122
    git_blob_short12: 435bfd9e7c58
    sha256_short12: 9d5997176a29
    bytes: 43818
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 8
    - 15
    uses:
    - lines:
      - 467
      - 474
      data: 旧 YAML 的八个证据键定义。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L467-L474
    - lines:
      - 491
      - 491
      data: 旧 YAML 该边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L491
    - lines:
      - 492
      - 492
      data: 旧 YAML 该边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L492
    - lines:
      - 493
      - 493
      data: 旧 YAML 该边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L493
    - lines:
      - 494
      - 494
      data: 旧 YAML 该边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L494
    - lines:
      - 467
      - 474
      data: 旧 YAML 的证据键定义
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L467-L474
    - lines:
      - 491
      - 494
      data: 该旧图的四边原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L491-L494
    - lines:
      - 493
      - 493
      data: 旧 YAML 的 F06 边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L493
  G193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
    commit_short12: 6d5a42f56122
    git_blob_short12: f9958b8068c4
    sha256_short12: 081def53daa8
    bytes: 10808
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 10
    - 17
    uses:
    - lines:
      - 94
      - 101
      data: 旧 DOT 的八个证据键定义。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L94-L101
    - lines:
      - 115
      - 115
      data: 旧 DOT 该边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L115
    - lines:
      - 116
      - 116
      data: 旧 DOT 该边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L116
    - lines:
      - 117
      - 117
      data: 旧 DOT 该边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L117
    - lines:
      - 118
      - 118
      data: 旧 DOT 该边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L118
    - lines:
      - 94
      - 101
      data: 旧 DOT 的证据键定义
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L94-L101
    - lines:
      - 115
      - 118
      data: 该旧图的四边原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L115-L118
    - lines:
      - 117
      - 117
      data: 旧 DOT 的 F06 边
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L117
  I193:
    path: agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
    commit_short12: 6187c9b07a86
    git_blob_short12: 3f9a4b965f09
    sha256_short12: 225b855c0fbb
    bytes: 57863
    source_identity: 263 设计者 MYOS2-LEAD-002-CODEX-DESIGN-193 / 01a26f78-b716-7290-8332-534424e56db2 / gpt-6.2-astra / max，及协调发表人
    source_identity_lines:
    - 7
    - 16
    uses:
    - lines:
      - 581
      - 592
      data: 十案 W83、W86、W87、V 和列头
      url: https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L581-L592
    - lines:
      - 581
      - 592
      data: 十案含 F06 的原值
      url: https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L581-L592
    - lines:
      - 579
      - 588
      data: F06 的 V 及合同字装填
      url: https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L579-L588
  T193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
    commit_short12: 6d5a42f56122
    git_blob_short12: a50561fda741
    sha256_short12: 66253acf8b05
    bytes: 34137
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 9
    - 16
    uses:
    - lines:
      - 202
      - 202
      data: F06 已发表的扇区数、短路与 flags
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L202
candidate_inputs:
  facts-and-boundaries.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml
    version: 194 冻结候选原字节
    git_blob_short12: 6867534cb8d1
    sha256_short12: cc4f43bfa990
    bytes: 44503
    uses:
    - lines:
      - 556
      - 560
      data: 五个证据键定义
    - lines:
      - 565
      - 568
      data: 四节点及字段
    - lines:
      - 570
      - 572
      data: 三边端点、条件、案序和有序键
    - lines:
      - 562
      - 562
      data: 节点字段声明
    - lines:
      - 563
      - 563
      data: 边字段声明
    - lines:
      - 571
      - 571
      data: YAML protocol.dma_false 原行
    - lines:
      - 572
      - 572
      data: YAML protocol.dma_true 原行
    - lines:
      - 575
      - 575
      data: Y193-reg 补正登记
    - lines:
      - 576
      - 576
      data: Y193-key 补正登记
  kernel-ata-protocol-classification-paths.dot:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification-paths.dot
    version: 194 冻结候选原字节
    git_blob_short12: bb84080d0c9a
    sha256_short12: a82ef07118c8
    bytes: 17680
    uses:
    - lines:
      - 209
      - 213
      data: 五个证据键定义
    - lines:
      - 216
      - 219
      data: 四节点及字段
    - lines:
      - 222
      - 224
      data: 三边端点、条件、案序和有序键
    - lines:
      - 223
      - 223
      data: DOT protocol.dma_false 原行
    - lines:
      - 224
      - 224
      data: DOT protocol.dma_true 原行
    - lines:
      - 227
      - 227
      data: G193-reg 补正登记
    - lines:
      - 228
      - 228
      data: G193-key 补正登记
frozen_graphs:
  facts-and-boundaries.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml
    git_blob_short12: 6867534cb8d1
    sha256_short12: cc4f43bfa990
    bytes: 44503
    take_from:
      evidence_keys:
      - 556
      - 560
      node_fields:
      - 562
      - 562
      edge_fields:
      - 563
      - 563
      nodes:
      - 565
      - 568
      edges:
      - 570
      - 572
    sample_rows:
      dma_false: 571
      dma_true: 572
  kernel-ata-protocol-classification-paths.dot:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification-paths.dot
    git_blob_short12: bb84080d0c9a
    sha256_short12: a82ef07118c8
    bytes: 17680
    take_from:
      evidence_keys:
      - 209
      - 213
      node_fields:
      - 216
      - 219
      edge_fields:
      - 222
      - 224
      nodes:
      - 216
      - 219
      edges:
      - 222
      - 224
    sample_rows:
      dma_false: 223
      dma_true: 224
P2_windows:
- id: E01
  source: H
  symbol: ata_is_atapi
  definition_lines:
  - 1026
  - 1028
  lines:
  - 1027
  - 1027
  bytes: 37
  tabs: 2
  LF: 1
  sha256_short12: e159ef09ab60
  direct_assertion: ATAPI 值取决于 prot 与 ATA_PROT_FLAG_ATAPI 按位与的结果。
- id: E02
  source: H
  symbol: ata_is_pio
  definition_lines:
  - 1030
  - 1032
  lines:
  - 1031
  - 1031
  bytes: 35
  tabs: 2
  LF: 1
  sha256_short12: 6af4348a4bb6
  direct_assertion: PIO 值取决于 prot 与 ATA_PROT_FLAG_PIO 按位与的结果。
- id: E03
  source: H
  symbol: ata_is_dma
  definition_lines:
  - 1034
  - 1036
  lines:
  - 1035
  - 1035
  bytes: 35
  tabs: 2
  LF: 1
  sha256_short12: 21f66649be87
  direct_assertion: DMA 值取决于 prot 与 ATA_PROT_FLAG_DMA 按位与的结果。
- id: E04
  source: H
  symbol: ata_is_ncq
  definition_lines:
  - 1038
  - 1040
  lines:
  - 1039
  - 1039
  bytes: 35
  tabs: 2
  LF: 1
  sha256_short12: 69a8293dc4f5
  direct_assertion: NCQ 值取决于 prot 与 ATA_PROT_FLAG_NCQ 按位与的结果。
- id: E05
  source: H
  symbol: ata_is_data
  definition_lines:
  - 1042
  - 1044
  lines:
  - 1043
  - 1043
  bytes: 57
  tabs: 2
  LF: 1
  sha256_short12: 367f8f7b9c32
  direct_assertion: 先合并 PIO 与 DMA 掩码，再与 prot 按位与。
- id: E06
  source: C
  symbol: myos_ata_dev_read_id
  definition_lines:
  - 126
  - 144
  lines:
  - 131
  - 133
  bytes: 60
  tabs: 2
  LF: 3
  sha256_short12: 593c2eb0e1da
  direct_assertion: 将 ATA_CMD_ID_ATA 和 ATA_PROT_PIO 分别赋给 tf.command 和 tf.protocol。
- id: E07
  source: C
  symbol: myos_ata_exec_internal
  definition_lines:
  - 110
  - 124
  lines:
  - 119
  - 123
  bytes: 75
  tabs: 4
  LF: 5
  sha256_short12: bd3e06d93baf
  direct_assertion: 先拷贝整项 *tf，再赋缓冲及长度，随后把同一 qc 传给 myos_ata_qc_issue。
- id: E08
  source: C
  symbol: myos_ata_qc_issue
  definition_lines:
  - 507
  - 515
  lines:
  - 511
  - 514
  bytes: 111
  tabs: 6
  LF: 4
  sha256_short12: cc1766d934ff
  direct_assertion: 从 qc->tf.protocol 求 DMA。DMA 为假时取 myos_ata_pio_qc_issue，为真时取 myos_ata_dma_qc_issue。
historical_graph_versions:
  Y193:
    git_blob_short12: 435bfd9e7c58
    sha256_short12: 9d5997176a29
    bytes: 43818
    reported_at:
      source: E193
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
      commit_short12: 6d5a42f56122
      lines:
      - 432
      - 432
      data: 旧证据表所列图版本和取数范围
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L432
  G193:
    git_blob_short12: f9958b8068c4
    sha256_short12: 081def53daa8
    bytes: 10808
    reported_at:
      source: E193
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
      commit_short12: 6d5a42f56122
      lines:
      - 433
      - 433
      data: 旧证据表所列图版本和取数范围
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L433
historical_edges_with_CAPACITY:
- id: cfg.lba48_false
  source: drivers.ata.flush_lba48
  target: drivers.ata.flush_lba48_false
  kind: model_leaf
  condition: ata_id_has_lba48(id) 为假
  value_expr: threshold_test 与 cfg_ext_support_test 为 SKIPPED，flags_after 为 3001
  case_ids:
  - F01
  - F09
  - F10
  evidence_keys:
  - INPUT
  - E06
  - E07
  - CAPACITY
  capacity_position_1based: 4
  old_yaml:
    source: Y193
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
    commit_short12: 6d5a42f56122
    lines:
    - 491
    - 491
    data: 该边全字段与有序案／键
    url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L491
  old_dot:
    source: G193
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
    commit_short12: 6d5a42f56122
    lines:
    - 115
    - 115
    data: 该边全字段与有序案／键
    url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L115
- id: cfg.lba48_true
  source: drivers.ata.flush_lba48
  target: drivers.ata.flush_threshold
  kind: source_assignment
  condition: ata_id_has_lba48(id) 为真
  value_expr: flags |= 0x0002，进入 n_sectors >= 268435456 比较
  case_ids:
  - F02
  - F03
  - F04
  - F05
  - F06
  - F07
  - F08
  evidence_keys:
  - INPUT
  - E06
  - E07
  - CAPACITY
  capacity_position_1based: 4
  old_yaml:
    source: Y193
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
    commit_short12: 6d5a42f56122
    lines:
    - 492
    - 492
    data: 该边全字段与有序案／键
    url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L492
  old_dot:
    source: G193
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
    commit_short12: 6d5a42f56122
    lines:
    - 116
    - 116
    data: 该边全字段与有序案／键
    url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L116
- id: cfg.below_threshold
  source: drivers.ata.flush_threshold
  target: drivers.ata.flush_threshold_false
  kind: model_leaf
  condition: n_sectors < 268435456
  value_expr: threshold_test 为 false，cfg_ext_support_test 为 SKIPPED，flags_after 为 3003
  case_ids:
  - F06
  evidence_keys:
  - INPUT
  - E08
  - CAPACITY
  - FLAGS
  capacity_position_1based: 3
  old_yaml:
    source: Y193
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
    commit_short12: 6d5a42f56122
    lines:
    - 493
    - 493
    data: 该边全字段与有序案／键
    url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L493
  old_dot:
    source: G193
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
    commit_short12: 6d5a42f56122
    lines:
    - 117
    - 117
    data: 该边全字段与有序案／键
    url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L117
- id: cfg.at_or_above_threshold
  source: drivers.ata.flush_threshold
  target: drivers.ata.flush_ext_support
  kind: source_short_circuit
  condition: n_sectors >= 268435456
  value_expr: threshold_test 为 true，求 ata_id_has_flush_ext(id)
  case_ids:
  - F02
  - F03
  - F04
  - F05
  - F07
  - F08
  evidence_keys:
  - INPUT
  - E08
  - CAPACITY
  capacity_position_1based: 3
  old_yaml:
    source: Y193
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
    commit_short12: 6d5a42f56122
    lines:
    - 494
    - 494
    data: 该边全字段与有序案／键
    url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L494
  old_dot:
    source: G193
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
    commit_short12: 6d5a42f56122
    lines:
    - 118
    - 118
    data: 该边全字段与有序案／键
    url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L118
historical_F06_ordered_keys:
- INPUT
- E08
- CAPACITY
- FLAGS
---

# 原字节证据、双图读回与 R193-01 补正

八窗均引自同次固定源码的具名定义体。纸面计量依次为字节、TAB、LF，块内保留原始空白及末尾 LF。[正式引用的原字节和定义体要求](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) · [264 的八个指定窗口和原度量](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L648-L657)。

## E01 · `ata_is_atapi`

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_is_atapi]
```c
		return prot & ATA_PROT_FLAG_ATAPI;
```

ATAPI 值取决于 prot 与 ATA_PROT_FLAG_ATAPI 按位与的结果。 本窗 37/2/1，SHA-256 短 12 为 `e159ef09ab60`。[该具名定义签名至闭合括号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1028) · [该短窗原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1027)。

## E02 · `ata_is_pio`

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_is_pio]
```c
		return prot & ATA_PROT_FLAG_PIO;
```

PIO 值取决于 prot 与 ATA_PROT_FLAG_PIO 按位与的结果。 本窗 35/2/1，SHA-256 短 12 为 `6af4348a4bb6`。[该具名定义签名至闭合括号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1030-L1032) · [该短窗原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1031)。

## E03 · `ata_is_dma`

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_is_dma]
```c
		return prot & ATA_PROT_FLAG_DMA;
```

DMA 值取决于 prot 与 ATA_PROT_FLAG_DMA 按位与的结果。 本窗 35/2/1，SHA-256 短 12 为 `21f66649be87`。[该具名定义签名至闭合括号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036) · [该短窗原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1035)。

## E04 · `ata_is_ncq`

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_is_ncq]
```c
		return prot & ATA_PROT_FLAG_NCQ;
```

NCQ 值取决于 prot 与 ATA_PROT_FLAG_NCQ 按位与的结果。 本窗 35/2/1，SHA-256 短 12 为 `69a8293dc4f5`。[该具名定义签名至闭合括号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1038-L1040) · [该短窗原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1039)。

## E05 · `ata_is_data`

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_is_data]
```c
		return prot & (ATA_PROT_FLAG_PIO | ATA_PROT_FLAG_DMA);
```

先合并 PIO 与 DMA 掩码，再与 prot 按位与。 本窗 57/2/1，SHA-256 短 12 为 `367f8f7b9c32`。[该具名定义签名至闭合括号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1042-L1044) · [该短窗原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1043)。

## E06 · `myos_ata_dev_read_id`

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_dev_read_id]
```c
	tf.command = ATA_CMD_ID_ATA;

	tf.protocol = ATA_PROT_PIO;
```

将 ATA_CMD_ID_ATA 和 ATA_PROT_PIO 分别赋给 tf.command 和 tf.protocol。 本窗 60/2/3，SHA-256 短 12 为 `593c2eb0e1da`。[该具名定义签名至闭合括号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L144) · [该短窗原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L131-L133)。

## E07 · `myos_ata_exec_internal`

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_exec_internal]
```c
	qc->tf = *tf;
	qc->buf = buf;
	qc->nbytes = len;

	myos_ata_qc_issue(qc);
```

先拷贝整项 *tf，再赋缓冲及长度，随后把同一 qc 传给 myos_ata_qc_issue。 本窗 75/4/5，SHA-256 短 12 为 `bd3e06d93baf`。[该具名定义签名至闭合括号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124) · [该短窗原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L123)。

## E08 · `myos_ata_qc_issue`

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_qc_issue]
```c
	if (!ata_is_dma(qc->tf.protocol))
		err = myos_ata_pio_qc_issue(qc);
	else
		err = myos_ata_dma_qc_issue(qc);
```

从 qc->tf.protocol 求 DMA。DMA 为假时取 myos_ata_pio_qc_issue，为真时取 myos_ata_dma_qc_issue。 本窗 111/6/4，SHA-256 短 12 为 `cc1766d934ff`。[该具名定义签名至闭合括号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515) · [该短窗原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L511-L514)。

## 两份冻结图

| 成品 | 字节 | Git Blob 短 12 | SHA-256 短 12 | 实际取数 |
| --- | --- | --- | --- | --- |
| `facts-and-boundaries.yaml` | 44503 | `6867534cb8d1` | `cc4f43bfa990` | [五个证据键定义](facts-and-boundaries.yaml#L556-L560) · [四节点及字段](facts-and-boundaries.yaml#L565-L568) · [三边端点、条件、案序和有序键](facts-and-boundaries.yaml#L570-L572) · [节点字段声明](facts-and-boundaries.yaml#L562) · [边字段声明](facts-and-boundaries.yaml#L563) |
| `kernel-ata-protocol-classification-paths.dot` | 17680 | `bb84080d0c9a` | `a82ef07118c8` | [五个证据键定义](kernel-ata-protocol-classification-paths.dot#L209-L213) · [四节点及字段](kernel-ata-protocol-classification-paths.dot#L216-L219) · [三边端点、条件、案序和有序键](kernel-ata-protocol-classification-paths.dot#L222-L224) |

### 两个分支样例

- PIO 样例 P07。边 `protocol.dma_false` 从 `drivers.ata.protocol_dma` 到 `drivers.ata.protocol_pio_callee`，种类 `source_callee_selection`，条件 `!ata_is_dma(qc->tf.protocol)`，取 `myos_ata_pio_qc_issue(qc)`。有序案集 P01, P02, P04, P06, P07。 [YAML protocol.dma_false 原行](facts-and-boundaries.yaml#L571) · [DOT protocol.dma_false 原行](kernel-ata-protocol-classification-paths.dot#L223)。
  有序证据键 [INPUT 264 实际发表的输入表、八案 ID 和协议名](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L626-L635) · [BITS 四个协议标志的移位赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L528) · [ENUM 八个协议枚举的右侧表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539) · [DMA DMA 分类签名及按位与返回式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036) · [ISSUE 分支谓词和两个完整被调名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L510-L514)。
- DMA 样例 P08。边 `protocol.dma_true` 从 `drivers.ata.protocol_dma` 到 `drivers.ata.protocol_dma_callee`，种类 `source_callee_selection`，条件 `ata_is_dma(qc->tf.protocol)`，取 `myos_ata_dma_qc_issue(qc)`。有序案集 P03, P05, P08。 [YAML protocol.dma_true 原行](facts-and-boundaries.yaml#L572) · [DOT protocol.dma_true 原行](kernel-ata-protocol-classification-paths.dot#L224)。
  有序证据键 [INPUT 264 实际发表的输入表、八案 ID 和协议名](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L626-L635) · [BITS 四个协议标志的移位赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L528) · [ENUM 八个协议枚举的右侧表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L532-L539) · [DMA DMA 分类签名及按位与返回式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1034-L1036) · [ISSUE 分支谓词和两个完整被调名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L510-L514)。

## R193-01 六处出处的补正

本件保留证据件原来源登记和 F06 样例上的两处。事实件、DOT 各在本件组的另外两个入口记录相应旧出处。[R193-01 独审原退回及判闭](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266)。

**E193-reg。** 证据件 C 键下的来源登记把 W100–W103 或 W60–W61 的取字用途登记到 core L66–73。固定旧窗给出 LBA 守卫、LBA48 条件和两组具名宏及枚举选择。补正后从同一条登记可得 LBA 条件成立时，LBA48 真取 W100、W101、W102、W103，位移依次 0、16、32、48。LBA48 假取 W60、W61，位移 0、16。[证据件 C 键下的来源登记原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L250) · [LBA 守卫及两种宏和枚举的选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [ATA_ID_LBA_CAPACITY = 60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59) · [ATA_ID_LBA_CAPACITY_2 = 100](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82) · [ata_id_u32 取起点两字及位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578) · [ata_id_u64 取起点四字及位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L579-L584)。

**E193-f06。** F06 证据键序第 3 项 CAPACITY把 W100–W103 或 W60–W61 的取字用途登记到 core L66–73。固定旧窗给出 LBA 守卫、LBA48 条件和两组具名宏及枚举选择。补正后从同一条登记可得 LBA 条件成立时，LBA48 真取 W100、W101、W102、W103，位移依次 0、16、32、48。LBA48 假取 W60、W61，位移 0、16。[F06 证据键序第 3 项 CAPACITY原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L438) · [LBA 守卫及两种宏和枚举的选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [ATA_ID_LBA_CAPACITY = 60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59) · [ATA_ID_LBA_CAPACITY_2 = 100](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82) · [ata_id_u32 取起点两字及位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578) · [ata_id_u64 取起点四字及位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L579-L584)。

六处定位中，事实件和 DOT 的四处补正在下列成品原行。
[Y193-reg 补正登记](facts-and-boundaries.yaml#L575) · [Y193-key 补正登记](facts-and-boundaries.yaml#L576) · [G193-reg 补正登记](kernel-ata-protocol-classification-paths.dot#L227) · [G193-key 补正登记](kernel-ata-protocol-classification-paths.dot#L228)。

### 两张旧图的四条边

| 边 | 有向端点 | kind | 条件 | 有序案集 | 有序键 | CAPACITY 位置 | 原边 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| cfg.lba48_false | `drivers.ata.flush_lba48` → `drivers.ata.flush_lba48_false` | model_leaf | ata_id_has_lba48(id) 为假 | F01, F09, F10 | INPUT, E06, E07, CAPACITY | 4 | [旧 YAML 该边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L491) · [旧 DOT 该边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L115) |
| cfg.lba48_true | `drivers.ata.flush_lba48` → `drivers.ata.flush_threshold` | source_assignment | ata_id_has_lba48(id) 为真 | F02, F03, F04, F05, F06, F07, F08 | INPUT, E06, E07, CAPACITY | 4 | [旧 YAML 该边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L492) · [旧 DOT 该边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L116) |
| cfg.below_threshold | `drivers.ata.flush_threshold` → `drivers.ata.flush_threshold_false` | model_leaf | n_sectors < 268435456 | F06 | INPUT, E08, CAPACITY, FLAGS | 3 | [旧 YAML 该边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L493) · [旧 DOT 该边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L117) |
| cfg.at_or_above_threshold | `drivers.ata.flush_threshold` → `drivers.ata.flush_ext_support` | source_short_circuit | n_sectors >= 268435456 | F02, F03, F04, F05, F07, F08 | INPUT, E08, CAPACITY | 3 | [旧 YAML 该边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L494) · [旧 DOT 该边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L118) |

两图证据键定义分别从固定旧件回读。表中键的次序来自每条边，位置按 1 起算。[旧 YAML 的证据键定义](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L467-L474) · [旧 DOT 的证据键定义](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L94-L101)。

| 旧成品 | 实测字节 | 实测 Git Blob 短 12 | 实测 SHA-256 短 12 | 旧证据表取数 及对应固定图 |
| --- | --- | --- | --- | --- |
| facts-and-boundaries.yaml | 43818 | 435bfd9e7c58 | 9d5997176a29 | [旧证据所列三项度量](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L432) · [该旧图的四边原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L491-L494) |
| kernel-ata-flush-capability-paths.dot | 10808 | f9958b8068c4 | 081def53daa8 | [旧证据所列三项度量](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L433) · [该旧图的四边原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L115-L118) |

### 从旧证据独立取回 F06

旧证据 L437–438 取到 `cfg.below_threshold`，从 `drivers.ata.flush_threshold` 到 `drivers.ata.flush_threshold_false`，种类 `model_leaf`。条件 `n_sectors < 268435456`，threshold_test 为 false，cfg_ext_support_test 为 SKIPPED，flags_after 为 3003。有序案集为 F06。
[旧样例的端点、条件、F06、结果和键序](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L437-L438) · [旧 YAML 的 F06 边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L493) · [旧 DOT 的 F06 边](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L117)。

四个键按原序回取。
- INPUT 给出十案 W83、W86、W87 和 V，F06 的 V 为 268435455。[十案含 F06 的原值](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L581-L592)。
- E08 给出阈值比较和短路。本案低于阈值，`ata_id_has_flush_ext(id)` 在这个配置表达式中跳过。[阈值与扩展支持短路](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162)。
- CAPACITY 的旧 L66–73 给出条件与符号选择。补正从 <code>ata.h</code> 取得两枚举起点与两组字位。按 263 的普通值前提，F06 的 W100–W103 从低到高为 0xFFFF、0x0FFF、0x0000、0x0000，合得 268435455。[F06 的 V 及合同字装填](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L579-L588) · [两种宏和枚举在 LBA 下的选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [两字容量起点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59) · [四字容量起点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82) · [两个容量宏的字序和位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L584) · [F06 已发表的扇区数、短路与 flags](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L202)。
- FLAGS 给出 LBA、LBA48、FLUSH_EXT 及配置掩码的位值。[三个标志和值域](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L84-L94)。

**R193-01 OPEN / CORRECTED_AWAITING_INDEPENDENT_REVIEW。** 具名独审从六处分别取回原用途、旧窗所给内容和新增出处，重得六字及其位移。独立解析固定旧 YAML 与 DOT 四条 CAPACITY 边，比较端点、案序、键序及键的位置。单独从旧证据 L437–438 核回 F06 边与每个键，并复测旧两图版本和字节数，与旧证据表相合后才签闭全 ID。[264 的独立判闭条件](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L620)。

阶段 2 固定文本、原字节和八个普通值。结论止于源码条件与被调名。完整本地 P9、项目程序和脚本、预处理、编译、链接、Graphviz、VM、真实设备 I/O、安全测试和项目运行均为 `NOT_RUN`。
