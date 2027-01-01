---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190
batch: 190
record_type: ata_sector_geometry_analysis
evidence_class: 固定源码与两套普通值模型的主表及静态命令字段来源
authored_by: MYOS2-LEAD-002-CODEX-EXEC-50
author_task_id: 01a26a51-9738-7491-aa06-ec0c749115fd
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
read_channel: mixed
status: final
actual_author_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
preprocessing: NOT_RUN
compile_and_link: NOT_RUN
project_programs_and_scripts: NOT_RUN
graphviz: NOT_RUN
VM: NOT_RUN
real_io: NOT_RUN
safety_tests: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
- mykernel/include/linux/drivers/ata.h
- facts-and-boundaries.yaml
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/block/blk_types.h
- mykernel/include/linux/drivers/libata.h
- mykernel/scripts/options_flags.cmake
open_questions:
- MyOS2:190:U190-01 的活动配置、实际头文件、翻译和链接证据待取。
- MyOS2:190:U190-02 的实际设备标识、调用、命令字段与观测时点待取。
- 36 笔继承技术待证按原对象和重开条件接续。
input_versions:
  I260:
    path: agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
    commit_short12: ff3b64b53be0
    blob_short12: e872bb46c59b
    sha256_short12: 5723a53b89ab
    bytes: 33869
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 7
      text: 'authored_by: MYOS2-LEAD-002-CODEX-DESIGN-190'
    uses:
    - data: 题给输入、结果顺序和命令问题
      lines: [193, 216]
    - data: 普通数组与类型前提
      lines: [195, 195]
    - data: G01 四字
      lines: [199, 199]
    - data: G02 四字
      lines: [200, 200]
    - data: G03 四字
      lines: [201, 201]
    - data: G04 四字
      lines: [202, 202]
    - data: G05 四字
      lines: [203, 203]
    - data: G06 四字
      lines: [204, 204]
    - data: G07 四字
      lines: [205, 205]
    - data: G08 四字
      lines: [206, 206]
    - data: 两路计数定义
      lines: [208, 212]
    - data: 静态赋值与题设组合边界
      lines: [214, 216]
    - data: 合同清点范围与三个符号
      lines: [185, 191]
  A:
    path: mykernel/include/linux/drivers/ata.h
    commit_short12: a039d9803ade
    blob_short12: 3914125da6b4
    sha256_short12: 5a395f378934
    bytes: 35708
    identity:
    - line: 30
      text: "\t\tATA_SECT_SIZE\t\t\t\t= 512,"
    - line: 83
      text: "\t\tATA_ID_SECTOR_SIZE\t\t\t= 106,"
    - line: 85
      text: "\t\tATA_ID_LOGICAL_SECTOR_SIZE\t= 117,\t/* and 118 */"
    - line: 645
      text: "\tstatic inline u32 ata_id_logical_sector_size(const u16 *id) {"
    - line: 656
      text: "\tstatic inline u8 ata_id_log2_per_physical_sector(const u16 *id) {"
    - line: 676
      text: "\tata_id_logical_sector_offset(const u16 *id, u8 log2_per_phys) {"
    uses:
    - data: 标识字下标
      lines: [82, 86]
    - data: 大小和指数定义
      lines: [645, 664]
    - data: 先读和短路
      lines: [675, 684]
    - data: 独立大小门与比例门
      lines: [650, 664]
    - data: 偏移守卫及返回
      lines: [677, 683]
    - data: C02 枚举成员
      lines: [25, 31]
    - data: 逻辑大小
      lines: [645, 645]
    - data: 比例指数
      lines: [656, 656]
    - data: 对齐偏移
      lines: [676, 676]
  FY:
    path: facts-and-boundaries.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: e40ee1a7e2ab
    sha256_short12: a9ff17784ffe
    bytes: 45474
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 5
      text: 'record_type: ata_sector_geometry_facts'
    - line: 7
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-50'
    uses:
    - data: G01 两路明细
      lines: [265, 323]
    - data: G02 两路明细
      lines: [324, 382]
    - data: G03 两路明细
      lines: [383, 441]
    - data: G04 两路明细
      lines: [442, 500]
    - data: G05 两路明细
      lines: [501, 559]
    - data: G06 两路明细
      lines: [560, 618]
    - data: G07 两路明细
      lines: [619, 677]
    - data: G08 两路明细
      lines: [678, 736]
    - data: output_units
      lines: [238, 244]
    - data: source_route
      lines: [738, 738]
    - data: format_route
      lines: [739, 739]
    - data: totals
      lines: [740, 740]
    - data: G03 逐门
      lines: [383, 441]
    - data: G04 逐门
      lines: [442, 500]
    - data: G05 逐门
      lines: [501, 559]
    - data: G06 逐门
      lines: [560, 618]
    - data: C01 命令明细
      lines: [742, 751]
    - data: C02 命令明细
      lines: [752, 763]
    - data: C03 命令明细
      lines: [764, 777]
    - data: lead_history 实测对象与命中
      lines: [779, 789]
    - data: exec_history 实测对象与命中
      lines: [790, 801]
    - data: source_time 实测对象与命中
      lines: [802, 821]
  C:
    path: mykernel/drivers/ata/libata-core.c
    commit_short12: a039d9803ade
    blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    identity:
    - line: 110
      text: unsigned myos_ata_exec_internal(ata_dev_s *dev, ata_tf_s *tf, void *buf ,size_t len)
    - line: 126
      text: int myos_ata_dev_read_id(ata_dev_s *dev, u16 *id)
    uses:
    - data: C01 选参及调用
      lines: [126, 143]
    - data: C02 选中 qc 并调用重置
      lines: [110, 117]
    - data: C03 参数类型与同一 qc
      lines: [110, 113]
    - data: C03 写入顺序及发命令调用
      lines: [119, 124]
    - data: C03 调用方局部 tf 和 id
      lines: [126, 129]
    - data: C03 实参与长度起点
      lines: [143, 143]
  B:
    path: mykernel/include/linux/block/blk_types.h
    commit_short12: a039d9803ade
    blob_short12: a376f0aed591
    sha256_short12: 7b9303e8ab77
    bytes: 17648
    identity:
    - line: 33
      text: "\t#\tdefine SECTOR_SHIFT\t\t9"
    - line: 36
      text: "\t#\tdefine SECTOR_SIZE\t\t(1 << SECTOR_SHIFT)"
    uses:
    - data: C01 分别受保护的两个宏
      lines: [32, 37]
    - data: C03 长度取值前提
      lines: [32, 37]
  L:
    path: mykernel/include/linux/drivers/libata.h
    commit_short12: a039d9803ade
    blob_short12: 5dc4e0c52afc
    sha256_short12: 6f97920a0ea2
    bytes: 72567
    identity:
    - line: 587
      text: "\ttypedef struct ata_queued_cmd {"
    - line: 609
      text: "\t\tunsigned int\t\tsect_size;"
    - line: 611
      text: "\t\tunsigned int\t\tnbytes;"
    - line: 1772
      text: "\tstatic inline void ata_qc_reinit(ata_q_cmd_s *qc) {"
    uses:
    - data: C02 重置赋值与范围
      lines: [1772, 1788]
    - data: C02 目的字段声明
      lines: [587, 613]
    - data: C03 三个目的字段声明
      lines: [587, 613]
  F:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity:
    - line: 39
      text: set(CMAKE_C_FLAGS
    - line: 58
      text: set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
    uses:
    - data: 构建类型
      lines: [16, 23]
    - data: 候选 C flags
      lines: [39, 51]
    - data: 候选配置宏
      lines: [58, 70]
---

# ATA 标识字如何给出扇区几何

八组普通标识字的两种计算逐组相合。G03 的逻辑大小为 512 B，对齐距离为 7 个逻辑扇区。G04 的逻辑大小为 4,096 B，对齐距离为 0。读取 IDENTIFY 的静态命令路径上，重置以 ATA_SECT_SIZE 设置 sect_size，返回后以调用传入的 len 设置 nbytes。 [I260 题给输入、结果顺序和命令问题 L193–216](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L193-L216)

三个辅助函数各自返回逻辑字节数、比例指数 e 和对齐偏移的逻辑扇区数。题设把第二个函数的 e 用作第三个函数的实参。比例为 2^e，物理扇区字节数为逻辑字节数乘比例，对齐距离的字节数为逻辑字节数乘偏移。W117 是低字，W118 是高字。在偏移函数内，先读 W209，再按指数、标识、first 正值的顺序判定。 [A 标识字下标 L82–86](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82-L86) · [A 大小和指数定义 L645–664](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L645-L664) · [A 先读和短路 L675–684](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L675-L684) · [I260 普通数组与类型前提 L195](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L195)

| 案例 | W106 | W117 | W118 | W209 | logical_bytes | log2_per_phys | logical_per_physical | physical_bytes | offset_logical_sectors | offset_bytes | 题设原行与事实原行 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G01 | 4000 | 0100 | 0000 | 4003 | 512 | 0 | 1 | 512 | 0 | 0 | [I260 G01 四字 L199](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L199) · [FY G01 两路明细 L265–323](facts-and-boundaries.yaml#L265-L323) |
| G02 | 5000 | 0800 | 0000 | 4001 | 4096 | 0 | 1 | 4096 | 0 | 0 | [I260 G02 四字 L200](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L200) · [FY G02 两路明细 L324–382](facts-and-boundaries.yaml#L324-L382) |
| G03 | 6003 | 0800 | 0000 | 4001 | 512 | 3 | 8 | 4096 | 7 | 3584 | [I260 G03 四字 L201](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L201) · [FY G03 两路明细 L383–441](facts-and-boundaries.yaml#L383-L441) |
| G04 | 7003 | 0800 | 0000 | 4000 | 4096 | 3 | 8 | 32768 | 0 | 0 | [I260 G04 四字 L202](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L202) · [FY G04 两路明细 L442–500](facts-and-boundaries.yaml#L442-L500) |
| G05 | 6001 | 0080 | 0000 | 4001 | 512 | 1 | 2 | 1024 | 0 | 0 | [I260 G05 四字 L203](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L203) · [FY G05 两路明细 L501–559](facts-and-boundaries.yaml#L501-L559) |
| G06 | 7002 | 0000 | 0001 | 8001 | 131072 | 2 | 4 | 524288 | 0 | 0 | [I260 G06 四字 L204](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L204) · [FY G06 两路明细 L560–618](facts-and-boundaries.yaml#L560-L618) |
| G07 | 7002 | 0200 | 0000 | 4003 | 1024 | 2 | 4 | 4096 | 1 | 1024 | [I260 G07 四字 L205](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L205) · [FY G07 两路明细 L619–677](facts-and-boundaries.yaml#L619-L677) |
| G08 | 3003 | 0800 | 0000 | 4001 | 512 | 0 | 1 | 512 | 0 | 0 | [I260 G08 四字 L206](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L206) · [FY G08 两路明细 L678–736](facts-and-boundaries.yaml#L678-L736) |

逻辑大小、物理大小与字节偏移以 B 计。比例为每物理扇区含有的逻辑扇区数。偏移以逻辑扇区计。 [FY output_units L238–244](facts-and-boundaries.yaml#L238-L244)

| 合计口径 | cases | size_from_words | size_default | exp_from_word | exp_default | offset_body | offset_subtractions | offset_zero_outputs | 各自取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 源码路径 | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [FY source_route L738](facts-and-boundaries.yaml#L738) |
| 格式复算 | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [FY format_route L739](facts-and-boundaries.yaml#L739) |
| 最终主表合计 | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [FY totals L740](facts-and-boundaries.yaml#L740) |

offset_body 只计进入 first 赋值的案例。offset_subtractions 只计走减法返回的案例。offset_zero_outputs 按最终偏移输出为零计。格式路线按 16,384 和 4,096 的商余拆 W106，再用 W209 的标识和余数向前数到首个边界。两路明细给出各自计数依据。 [I260 两路计数定义 L208–212](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L208-L212)

- **G03**。大小门走默认 512 B，比例指数为 3。W209 的 first 为 1，返回 8 − 1 = 7 个逻辑扇区，即 3,584 B。 [I260 G03 四字 L201](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L201) · [FY G03 逐门 L383–441](facts-and-boundaries.yaml#L383-L441) · [A 独立大小门与比例门 L650–664](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L664) · [A 偏移守卫及返回 L677–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L683)
- **G04**。大小由两个字得到 4,096 B，比例指数为 3。first 为零，进入函数末尾的零返回。 [I260 G04 四字 L202](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L202) · [FY G04 逐门 L442–500](facts-and-boundaries.yaml#L442-L500) · [A 独立大小门与比例门 L650–664](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L664) · [A 偏移守卫及返回 L677–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L683)
- **G05**。比例指数为 1。W209 先读，指数门停止后续判定，标识门和 first 均未求值。 [I260 G05 四字 L203](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L203) · [FY G05 逐门 L501–559](facts-and-boundaries.yaml#L501-L559) · [A 独立大小门与比例门 L650–664](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L664) · [A 偏移守卫及返回 L677–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L683)
- **G06**。比例指数为 2。高字为 1，低字为零，逻辑大小为 131,072 B。指数门放行，W209 标识掩码为 0x8000，标识门决定零偏移。 [I260 G06 四字 L204](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L204) · [FY G06 逐门 L560–618](facts-and-boundaries.yaml#L560-L618) · [A 独立大小门与比例门 L650–664](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L664) · [A 偏移守卫及返回 L677–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L683)

## IDENTIFY 的静态命令字段

| 步骤 | 位置 | 函数 | 写入或传参 | 值的来源 | 固定行 |
| --- | --- | --- | --- | --- | --- |
| C01 | 读标识与传参 | myos_ata_dev_read_id | 初始化局部 ata_tf_s tf。调用 myos_ata_exec_internal(dev, &tf, (void *)id, SECTOR_SIZE)。第三实参是调用方标识数组 id 的缓冲引用，第四实参保留 SECTOR_SIZE。 | 仅当两个默认宏都适用时，SECTOR_SHIFT = 9 且 SECTOR_SIZE = (1 << SECTOR_SHIFT)，据此为 512 B。 | [FY C01 命令明细 L742–751](facts-and-boundaries.yaml#L742-L751) · [C C01 选参及调用 L126–143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143) · [B C01 分别受保护的两个宏 L32–37](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) |
| C02 | 选命令并重置 | myos_ata_exec_internal → ata_qc_reinit | 取 dev->ap 和 &(ap->qcmd[ATA_TAG_INTERNAL])，先写 qc->ap 与 qc->dev，再调用 ata_qc_reinit(qc)。重置先把 nbytes / extrabytes / curbytes 清零，再向同一 qc 的 sect_size 写 ATA_SECT_SIZE。 | ATA_SECT_SIZE 是 ata.h 的枚举成员，值固定为 512 B，目的字段由 ata_queued_cmd 声明。 | [FY C02 命令明细 L752–763](facts-and-boundaries.yaml#L752-L763) · [C C02 选中 qc 并调用重置 L110–117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117) · [L C02 重置赋值与范围 L1772–1788](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [L C02 目的字段声明 L587–613](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) · [A C02 枚举成员 L25–31](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L25-L31) |
| C03 | 重置返回后填长度 | myos_ata_exec_internal | 拷贝 *tf 到 qc->tf，将 buf 赋给 qc->buf，再执行 qc->nbytes = len，随后源码调用 myos_ata_qc_issue(qc)。 | 在 C01 的调用里，*tf 对应调用方局部任务文件，buf 对应 (void *)id，len 来自 SECTOR_SIZE。两个默认宏适用时此处写入 512 B。 | [FY C03 命令明细 L764–777](facts-and-boundaries.yaml#L764-L777) · [C C03 参数类型与同一 qc L110–113](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L113) · [C C03 写入顺序及发命令调用 L119–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L124) · [C C03 调用方局部 tf 和 id L126–129](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L129) · [C C03 实参与长度起点 L143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [L C03 三个目的字段声明 L587–613](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) · [B C03 长度取值前提 L32–37](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) |

上述调用及赋值来自固定源码。几何用例里由 e 连到偏移辅助函数的边来自题设。活动调用、实际设备所报标识、编译配置和链接产物仍待证。 [I260 静态赋值与题设组合边界 L214–216](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L214-L216)

## 三个符号的固定文本清点

在下列固定目录与后缀，用 LC_ALL=C、Git grep 的固定字符串及完整词模式分别查三个标识符。计数限于该树的文本范围。 [I260 合同清点范围与三个符号 L185–191](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L185-L191)

| 固定集合 | 提交短12 | 目录 | 后缀计数 | 合计 | ata_id_logical_sector_size | ata_id_log2_per_physical_sector | ata_id_logical_sector_offset | 证据 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| lead_history | 476080339aea | agent-workspace/lead/MYOS2-LEAD-002 | 803 .md + 3 .yaml | 806 | 0 | 0 | 0 | [FY lead_history 实测对象与命中 L779–789](facts-and-boundaries.yaml#L779-L789) |
| exec_history | e8a607809191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01 | 581 .md + 379 .yaml + 181 .dot | 1141 | 0 | 0 | 0 | [FY exec_history 实测对象与命中 L790–801](facts-and-boundaries.yaml#L790-L801) |
| source_time | a039d9803ade | mykernel | 205 .c + 632 .h | 837 | 1 | 1 | 1 | [FY source_time 实测对象与命中 L802–821](facts-and-boundaries.yaml#L802-L821) |

源码的三个命中各为一处定义。 [A 逻辑大小 L645](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L645) · [A 比例指数 L656](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L656) · [A 对齐偏移 L676](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L676)。选项文本给出 Debug 或 Release 候选、通用 C 选项和配置宏候选。 [F 构建类型 L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) · [F 候选 C flags L39–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L51) · [F 候选配置宏 L58–70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L70)
