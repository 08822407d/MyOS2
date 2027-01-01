---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-FLUSH-CAPABILITY-193
role: author
product: kernel-ata-flush-capability.md
record_type: readable_flush_predicate_and_configuration_matrix
evidence_class: 固定源码条件、十组合同输入和双路普通值静态推导
authored_by: MYOS2-LEAD-002-CODEX-EXEC-53
author_task_id: 01a26f88-aeea-7cc2-85c2-c59ab2e87268
produced_by: gpt-6.2-sol
client_model: gpt-6.2-sol
client_reasoning_effort: max
model_per_owner: gpt-6.2-sol / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
open_questions:
- R192-01 与 R192-02 均已补正，交回时保持 OPEN，等待具名独审。
- MyOS2:193:U193-01 仍需与固定源对应的装入对象及同一设备的配置原字和标志证据。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata-core.c
- facts-and-boundaries.yaml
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
input_versions:
  I:
    path: "agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md"
    commit_short12: "6187c9b07a86"
    git_blob_short12: "3f9a4b965f09"
    sha256_short12: "225b855c0fbb"
    bytes: 57863
    source_identity_lines: [2, 4, 7, 8, 12, 13, 14]
    uses:
    - {"source": "I", "lines": [594, 598], "data": "双路算法、字段、汇总与成对对照要求", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L594-L598"}
    - {"source": "I", "lines": [575, 598], "data": "263 普通值、两路与对照口径", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L575-L598"}
    - {"source": "I", "lines": [579, 579], "data": "共同输入、容量字和 flags 取数点", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L579"}
    - {"source": "I", "lines": [583, 583], "data": "F01 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L583"}
    - {"source": "I", "lines": [584, 584], "data": "F02 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L584"}
    - {"source": "I", "lines": [585, 585], "data": "F03 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L585"}
    - {"source": "I", "lines": [586, 586], "data": "F04 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L586"}
    - {"source": "I", "lines": [587, 587], "data": "F05 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L587"}
    - {"source": "I", "lines": [588, 588], "data": "F06 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L588"}
    - {"source": "I", "lines": [589, 589], "data": "F07 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L589"}
    - {"source": "I", "lines": [590, 590], "data": "F08 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L590"}
    - {"source": "I", "lines": [591, 591], "data": "F09 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L591"}
    - {"source": "I", "lines": [592, 592], "data": "F10 题给原行", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L592"}
    - {"source": "I", "lines": [594, 596], "data": "两路、输出字段和八个计数定义", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L594-L596"}
    - {"source": "I", "lines": [585, 586], "data": "F03_F04 的合同取值", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L585-L586"}
    - {"source": "I", "lines": [587, 589], "data": "F05_F07 的合同取值", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L587-L589"}
    - {"source": "I", "lines": [588, 589], "data": "F06_F07 的合同取值", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L588-L589"}
    - {"source": "I", "lines": [591, 591], "data": "F09 的合同取值", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L591"}
    - {"source": "I", "lines": [592, 592], "data": "F10 的合同取值", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L592"}
    - {"source": "I", "lines": [600, 600], "data": "固定版本、前缀和检索口径", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L600"}
    - {"source": "I", "lines": [634, 634], "data": "U193-01 与设备证据的重开条件", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L634"}
  A:
    path: "mykernel/include/linux/drivers/ata.h"
    commit_short12: "a039d9803ade"
    git_blob_short12: "3914125da6b4"
    sha256_short12: "5a395f378934"
    bytes: 35708
    source_identity_lines: [1, 3, 4, 5]
    symbol: "ata_id_* 静态内联定义、ATA_ID 枚举和取字宏"
    uses:
    - {"source": "A", "lines": [39, 39], "data": "IDENTIFY 数组 256 字", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39"}
    - {"source": "A", "lines": [51, 59], "data": "能力字 W49 和备用容量起始字 W60", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L51-L59"}
    - {"source": "A", "lines": [73, 78], "data": "W83、W86、W87 的枚举位置", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L73-L78"}
    - {"source": "A", "lines": [82, 82], "data": "四字容量起始位置 W100", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82"}
    - {"source": "A", "lines": [558, 558], "data": "W49 位 9 的 LBA 门", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L558"}
    - {"source": "A", "lines": [575, 584], "data": "W60 和 W100 两个容量宏的宽度及顺序", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L584"}
    - {"source": "A", "lines": [613, 643], "data": "四个 bool helper 的定义原序", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L613-L643"}
    - {"source": "A", "lines": [686, 692], "data": "LBA48 的有效性、容量和位 10", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L686-L692"}
    - {"source": "A", "lines": [73, 78], "data": "三个 IDENTIFY 字的枚举位置", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L73-L78"}
    - {"source": "A", "lines": [613, 643], "data": "四个支持与启用定义原序", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L613-L643"}
    - {"source": "A", "lines": [620, 624], "data": "普通启用的两道护栏和位 12", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L620-L624"}
    - {"source": "A", "lines": [634, 637], "data": "扩展启用两个提前返回", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L634-L637"}
    - {"source": "A", "lines": [642, 642], "data": "扩展启用位 13 与位 10", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L642"}
    - {"source": "A", "lines": [686, 692], "data": "LBA48 检查次序", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L686-L692"}
    - {"source": "A", "lines": [642, 642], "data": "扩展启用双位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L642"}
    - {"source": "A", "lines": [620, 637], "data": "两个启用判定的 W87 有效门", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L620-L637"}
    - {"source": "A", "lines": [687, 691], "data": "非零容量之后检验位 10", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691"}
    - {"source": "A", "lines": [687, 691], "data": "四字容量为零的提前返回", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691"}
    - {"source": "A", "lines": [613, 613], "data": "定义 L613", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L613"}
    - {"source": "A", "lines": [620, 620], "data": "函数体调用 L620", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L620"}
    - {"source": "A", "lines": [619, 619], "data": "定义 L619", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L619"}
    - {"source": "A", "lines": [627, 627], "data": "定义 L627", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L627"}
    - {"source": "A", "lines": [634, 634], "data": "函数体调用 L634", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L634"}
    - {"source": "A", "lines": [633, 633], "data": "定义 L633", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L633"}
  H:
    path: "mykernel/include/linux/drivers/libata.h"
    commit_short12: "a039d9803ade"
    git_blob_short12: "5dc4e0c52afc"
    sha256_short12: "6f97920a0ea2"
    bytes: 72567
    source_identity_lines: [1, 2, 3, 4]
    symbol: "ATA_DFLAG 枚举、ata_dev_s 及既有注释"
    uses:
    - {"source": "H", "lines": [939, 941], "data": "flags 字段类型 unsigned long", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L939-L941"}
    - {"source": "H", "lines": [951, 954], "data": "n_sectors 字段类型 u64", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L951-L954"}
    - {"source": "H", "lines": [978, 982], "data": "设备对象中的 u16 IDENTIFY 数组", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L978-L982"}
    - {"source": "H", "lines": [978, 982], "data": "设备 IDENTIFY 数组声明", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L978-L982"}
    - {"source": "H", "lines": [84, 94], "data": "配置掩码和三标志位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L84-L94"}
    - {"source": "H", "lines": [1792, 1792], "data": "注释 L1792", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1792"}
    - {"source": "H", "lines": [1793, 1793], "data": "注释 L1793", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1793"}
    - {"source": "H", "lines": [88, 88], "data": "枚举成员 L88", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L88"}
    - {"source": "H", "lines": [1790, 1794], "data": "该接口文字的注释边界", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1790-L1794"}
  C:
    path: "mykernel/drivers/ata/libata-core.c"
    commit_short12: "a039d9803ade"
    git_blob_short12: "7a887ba536b6"
    sha256_short12: "024bf7b1c0ed"
    bytes: 14040
    source_identity_lines: [1, 3, 5, 6]
    symbol: "ata_id_n_sectors、ata_dev_configure、ata_dev_config_lba、myos_ata_exec_internal"
    uses:
    - {"source": "C", "lines": [148, 165], "data": "配置内取 id、置位和短路", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L148-L165"}
    - {"source": "C", "lines": [163, 178], "data": "配置函数收束与 return ret", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L163-L178"}
    - {"source": "C", "lines": [291, 295], "data": "先清 flags 配置位并初始化扇区数", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L291-L295"}
    - {"source": "C", "lines": [333, 333], "data": "再次从 IDENTIFY 计算 n_sectors", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L333"}
    - {"source": "C", "lines": [351, 357], "data": "设备配置中按 W49 条件进入 LBA 路径", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L351-L357"}
    - {"source": "C", "lines": [155, 165], "data": "配置实际置位顺序", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L155-L165"}
    - {"source": "C", "lines": [291, 295], "data": "设备开始配置时清位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L291-L295"}
    - {"source": "C", "lines": [333, 333], "data": "从同一数组取设备容量", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L333"}
    - {"source": "C", "lines": [351, 357], "data": "实际 LBA 分支入口", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L351-L357"}
    - {"source": "C", "lines": [66, 73], "data": "两条容量来源", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73"}
    - {"source": "C", "lines": [148, 165], "data": "配置函数的赋值和短路", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L148-L165"}
    - {"source": "C", "lines": [163, 178], "data": "收束及 return ret", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L163-L178"}
    - {"source": "C", "lines": [160, 162], "data": "先比较容量再求扩展支持", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162"}
    - {"source": "C", "lines": [68, 72], "data": "LBA48 为假时选两字容量", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L68-L72"}
    - {"source": "C", "lines": [161, 161], "data": "函数体调用 L161", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L161"}
    - {"source": "C", "lines": [162, 162], "data": "函数体置位 L162", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L162"}
  FY:
    path: "facts-and-boundaries.yaml"
    version_scope: "SAME_BATCH_FROZEN_BYTES"
    git_blob_short12: "435bfd9e7c58"
    sha256_short12: "9d5997176a29"
    bytes: 43818
    source_identity_lines: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    uses:
    - {"source": "FY", "lines": [324, 324], "data": "F01 最终明细", "url": "facts-and-boundaries.yaml#L324"}
    - {"source": "FY", "lines": [325, 325], "data": "F02 最终明细", "url": "facts-and-boundaries.yaml#L325"}
    - {"source": "FY", "lines": [326, 326], "data": "F03 最终明细", "url": "facts-and-boundaries.yaml#L326"}
    - {"source": "FY", "lines": [327, 327], "data": "F04 最终明细", "url": "facts-and-boundaries.yaml#L327"}
    - {"source": "FY", "lines": [328, 328], "data": "F05 最终明细", "url": "facts-and-boundaries.yaml#L328"}
    - {"source": "FY", "lines": [329, 329], "data": "F06 最终明细", "url": "facts-and-boundaries.yaml#L329"}
    - {"source": "FY", "lines": [330, 330], "data": "F07 最终明细", "url": "facts-and-boundaries.yaml#L330"}
    - {"source": "FY", "lines": [331, 331], "data": "F08 最终明细", "url": "facts-and-boundaries.yaml#L331"}
    - {"source": "FY", "lines": [332, 332], "data": "F09 最终明细", "url": "facts-and-boundaries.yaml#L332"}
    - {"source": "FY", "lines": [333, 333], "data": "F10 最终明细", "url": "facts-and-boundaries.yaml#L333"}
    - {"source": "FY", "lines": [360, 360], "data": "源码路的八项合计", "url": "facts-and-boundaries.yaml#L360"}
    - {"source": "FY", "lines": [361, 361], "data": "独立路的八项合计", "url": "facts-and-boundaries.yaml#L361"}
    - {"source": "FY", "lines": [362, 362], "data": "最终明细的八项合计", "url": "facts-and-boundaries.yaml#L362"}
    - {"source": "FY", "lines": [302, 311], "data": "源码路十行明细", "url": "facts-and-boundaries.yaml#L302-L311"}
    - {"source": "FY", "lines": [313, 322], "data": "独立路十行明细", "url": "facts-and-boundaries.yaml#L313-L322"}
    - {"source": "FY", "lines": [365, 365], "data": "F03_F04 的对照明细", "url": "facts-and-boundaries.yaml#L365"}
    - {"source": "FY", "lines": [366, 366], "data": "F05_F07 的对照明细", "url": "facts-and-boundaries.yaml#L366"}
    - {"source": "FY", "lines": [367, 367], "data": "F06_F07 的对照明细", "url": "facts-and-boundaries.yaml#L367"}
    - {"source": "FY", "lines": [368, 368], "data": "F09 的对照明细", "url": "facts-and-boundaries.yaml#L368"}
    - {"source": "FY", "lines": [369, 369], "data": "F10 的对照明细", "url": "facts-and-boundaries.yaml#L369"}
---

# ATA 刷新支持、启用与配置标志

题给十组中，普通刷新支持 7 组、启用 6 组，扩展刷新支持 8 组、启用 5 组。有 5 组在配置返回处置扩展刷新位。配置分支使用扩展支持读数，启用读数另由 W87 和 W86 决定。[263 普通值、两路与对照口径](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L575-L598) · [配置实际置位顺序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L155-L165)

## 三种读数的来源

W83 与 W87 各自以高两位 `01` 为有效，即 `word & 0xC000` 等于 `0x4000`。W83 位 12 给普通支持，位 13 给扩展支持。支持栏取类型为 `bool` 的函数返回。W83 和 W86 是 `u16` 源字，掩码参与 C 整数运算。末行以非零值转换或相等比较得到布尔值。[三个 IDENTIFY 字的枚举位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L73-L78) · [四个支持与启用定义原序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L613-L643) · [设备 IDENTIFY 数组声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L978-L982)

普通启用依次查普通支持、W87 有效性、W86 位 12。扩展启用依次查扩展支持、W87 有效性、W86 的 `0x2400` 双位相等测试。该掩码同时要求位 13 和位 10。各 helper 在同一数组上各自求值。[普通启用的两道护栏和位 12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L620-L624) · [扩展启用两个提前返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L634-L637) · [扩展启用位 13 与位 10](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L642)

配置段清 `flags` 的低 12 位，`301F` 得 `3000`，保留位 12 和 13。W49 为 `0200`，所有输入进入 LBA 配置。`ata_id_has_lba48` 依次要求 W83 有效、W100–W103 合成容量非零、W83 位 10 为 1。容量函数据此选四字容量 V，或用 W60/W61 得到 32。`flags` 的类型为 `unsigned long`，`n_sectors` 为 `u64`。[共同输入、容量字和 flags 取数点](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L579) · [设备开始配置时清位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L291-L295) · [从同一数组取设备容量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L333) · [实际 LBA 分支入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L351-L357) · [LBA48 检查次序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L686-L692) · [两条容量来源](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [配置掩码和三标志位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L84-L94)

进入后先置位 0（LBA）。LBA48 成立时置位 1，再比较逻辑扇区数是否至少为 `268435456`。比较为真才求 `ata_id_has_flush_ext(id)`，支持为真再置位 4。表中的两个 `test` 栏只写配置段对应表达式实际求得的布尔值，未求值记 `SKIPPED`。`flags_after` 为 `ata_dev_config_lba` 返回处的四位十六进制普通值。[配置函数的赋值和短路](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L148-L165) · [收束及 return ret](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L163-L178)

## 十案结果

| 案 | W83 | W86 | W87 | V | normal_support | normal_enabled | ext_support | ext_enabled | lba48 | n_sectors | threshold_test | cfg_ext_support_test | cfg_ext_set | flags_after | 取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F01 | `B400` | `3400` | `4000` | 268435456 | `false` | `false` | `false` | `false` | `false` | `32` | `SKIPPED` | `SKIPPED` | `false` | `3001` | [F01 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L583) · [F01 最终明细](facts-and-boundaries.yaml#L324) |
| F02 | `5400` | `1000` | `4000` | 268435456 | `true` | `true` | `false` | `false` | `true` | `268435456` | `true` | `false` | `false` | `3003` | [F02 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L584) · [F02 最终明细](facts-and-boundaries.yaml#L325) |
| F03 | `6400` | `2000` | `4000` | 268435456 | `false` | `false` | `true` | `false` | `true` | `268435456` | `true` | `true` | `true` | `3013` | [F03 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L585) · [F03 最终明细](facts-and-boundaries.yaml#L326) |
| F04 | `6400` | `2400` | `4000` | 268435456 | `false` | `false` | `true` | `true` | `true` | `268435456` | `true` | `true` | `true` | `3013` | [F04 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L586) · [F04 最终明细](facts-and-boundaries.yaml#L327) |
| F05 | `7400` | `3400` | `C000` | 268435456 | `true` | `false` | `true` | `false` | `true` | `268435456` | `true` | `true` | `true` | `3013` | [F05 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L587) · [F05 最终明细](facts-and-boundaries.yaml#L328) |
| F06 | `7400` | `3400` | `4000` | 268435455 | `true` | `true` | `true` | `true` | `true` | `268435455` | `false` | `SKIPPED` | `false` | `3003` | [F06 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L588) · [F06 最终明细](facts-and-boundaries.yaml#L329) |
| F07 | `7400` | `3400` | `4000` | 268435456 | `true` | `true` | `true` | `true` | `true` | `268435456` | `true` | `true` | `true` | `3013` | [F07 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L589) · [F07 最终明细](facts-and-boundaries.yaml#L330) |
| F08 | `7400` | `1400` | `4000` | 268435457 | `true` | `true` | `true` | `false` | `true` | `268435457` | `true` | `true` | `true` | `3013` | [F08 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L590) · [F08 最终明细](facts-and-boundaries.yaml#L331) |
| F09 | `7000` | `3400` | `4000` | 268435456 | `true` | `true` | `true` | `true` | `false` | `32` | `SKIPPED` | `SKIPPED` | `false` | `3001` | [F09 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L591) · [F09 最终明细](facts-and-boundaries.yaml#L332) |
| F10 | `7400` | `3400` | `4000` | 0 | `true` | `true` | `true` | `true` | `false` | `32` | `SKIPPED` | `SKIPPED` | `false` | `3001` | [F10 题给原行](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L592) · [F10 最终明细](facts-and-boundaries.yaml#L333) |

## 两路合计

| 取数 | cases | normal_support | normal_enabled | ext_support | ext_enabled | threshold_tested | cfg_ext_support_tested | cfg_ext_set |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [源码路的八项合计](facts-and-boundaries.yaml#L360) | 10 | 7 | 6 | 8 | 5 | 7 | 6 | 5 |
| [独立路的八项合计](facts-and-boundaries.yaml#L361) | 10 | 7 | 6 | 8 | 5 | 7 | 6 | 5 |
| [最终明细的八项合计](facts-and-boundaries.yaml#L362) | 10 | 7 | 6 | 8 | 5 | 7 | 6 | 5 |

源码路按掩码和短路顺序求值。独立路使用除法与余数抽位，以有序布尔条件取值，再从保留高位及置位集合复组。两路逐案十字段相同，八项合计差异为零。`threshold_tested` 和 `cfg_ext_support_tested` 计实际求值的 `true` 和 `false`。[两路、输出字段和八个计数定义](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L594-L596) · [源码路十行明细](facts-and-boundaries.yaml#L302-L311) · [独立路十行明细](facts-and-boundaries.yaml#L313-L322)

## 成对对照与阻断位置

- F03／F04 只改 W86 位 10。扩展启用由 `false` 成为 `true`，两案配置位均置上。[F03_F04 的合同取值](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L585-L586) · [F03_F04 的对照明细](facts-and-boundaries.yaml#L365) · [扩展启用双位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L642)

- F05／F07 只改 W87 有效性。普通及扩展支持均为 `true`，两种启用均由 `false` 成为 `true`，两案配置位均置上。[F05_F07 的合同取值](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L587-L589) · [F05_F07 的对照明细](facts-and-boundaries.yaml#L366) · [两个启用判定的 W87 有效门](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L620-L637)

- F06／F07 只改容量，前者低于阈值一扇区，后者恰达阈值。扩展支持独立读数均为 `true`。配置中的扩展支持分别为 `SKIPPED` 和 `true`，扩展刷新配置位只在 F07 置上。[F06_F07 的合同取值](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L588-L589) · [F06_F07 的对照明细](facts-and-boundaries.yaml#L367) · [先比较容量再求扩展支持](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162)

- F09 的 W83 有效且 V 非零，W83 位 10 为 0，LBA48 判定为假。配置未求容量阈值，设备容量来自两字回退，值为 32。[F09 的合同取值](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L591) · [F09 的对照明细](facts-and-boundaries.yaml#L368) · [非零容量之后检验位 10](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691) · [LBA48 为假时选两字容量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L68-L72)

- F10 的 W83 有效且位 10 为 1，V 为 0，LBA48 helper 在容量守卫先返回假。配置未求容量阈值，设备容量来自两字回退，值为 32。[F10 的合同取值](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L592) · [F10 的对照明细](facts-and-boundaries.yaml#L369) · [四字容量为零的提前返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691) · [LBA48 为假时选两字容量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L68-L72)

## 固定树查重

按 ASCII 字母、数字及下划线界定完整的大小写敏感标识符。每词在同一 LF 物理行最多计一次。枚举该提交下列前缀中的常规 Blob，依给定后缀计文件数。[固定版本、前缀和检索口径](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L600)

| 版本和目录 | 枚举数量 | ata_id_has_flush | ata_id_flush_enabled | ata_id_has_flush_ext | ata_id_flush_ext_enabled | ATA_DFLAG_FLUSH_EXT |
| --- | --- | --- | --- | --- | --- | --- |
| `lead@5390b44ae1b7` `agent-workspace/lead/MYOS2-LEAD-002/` | .md 812, .yaml 3, .dot 0 | 0 | 0 | 0 | 0 | 0 |
| `exec@5d728b2a17cd` `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/` | .md 590, .yaml 385, .dot 184 | 0 | 0 | 0 | 0 | 0 |
| `time@a039d9803ade` `mykernel/` | .c 205, .h 632 | 3 | 1 | 4 | 1 | 2 |

- `ata_id_has_flush`　[定义 L613](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L613) · [函数体调用 L620](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L620) · [注释 L1792](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1792)

- `ata_id_flush_enabled`　[定义 L619](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L619)

- `ata_id_has_flush_ext`　[函数体调用 L161](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L161) · [定义 L627](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L627) · [函数体调用 L634](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L634) · [注释 L1793](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1793)

- `ata_id_flush_ext_enabled`　[定义 L633](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L633)

- `ATA_DFLAG_FLUSH_EXT`　[函数体置位 L162](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L162) · [枚举成员 L88](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L88)

注释中的 `ata_try_flush_cache` 提供旧接口文字定位。查重只覆盖上述固定集合和完整词边界。[该接口文字的注释边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1790-L1794)

## 适用范围

结果限于固定文本和十个普通值案例。完整本地 P9、项目运行和真实 I/O 状态为 `NOT_RUN`。装入对象、同一设备的配置读数和数据持久性仍待证。[U193-01 与设备证据的重开条件](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L634)
