---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-MULTIPLE-COUNT-191
round: 191
record_type: ata_multiple_count_source_model
evidence_class: 三项补正及两条独立普通值推导
produced_by: gpt-6.2-sol
authored_by: MYOS2-LEAD-002-CODEX-EXEC-51
author_task_id: 01a26f16-0a61-70d0-9ed6-0d30e05884fa
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
contract_release_short12: fd514e880535
exec_parent_short12: 06c13a4e7176
read_channel: mixed
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
- agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml
- mykernel/include/linux/drivers/ata.h
- facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/block/blk_types.h
- evidence.md
- mykernel/include/linux/kernel/log2.h
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata-sff.c
- agent-workspace/lead/MYOS2-LEAD-002/234-kernel-hex-output-capacity-contract.md
- mykernel/scripts/options_flags.cmake
status: final
publication_assignment: MYOS2-A-X15
scope: 从固定 ATA 配置段分析字段写入与保留
open_questions:
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 等待独立裁定。
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 等待独立裁定。
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 等待独立裁定。
- MyOS2:191:U191-01。与固定源码相配的生效配置、头路径和已装入对象待证。
- MyOS2:191:U191-02。同一设备的原字、配置前后字段及实际传输消费待证。
input_versions:
  I261:
    path: agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
    version_short12: fd514e880535
    blob_short12: 45ea815d69e5
    sha256_short12: c36e5d9bd5ba
    bytes: 44228
    identity_lines:
    - 4
    - 7
    - 8
    - 15
    uses:
    - {data: 给定输入与静态边界, lines: [245, 262]}
    - {data: 差异与判闭门, lines: [194, 208]}
    - {data: 模型与输入, lines: [245, 260]}
    - {data: 题给行, lines: [251, 251]}
    - {data: 题给行, lines: [252, 252]}
    - {data: 题给行, lines: [253, 253]}
    - {data: 题给行, lines: [254, 254]}
    - {data: 题给行, lines: [255, 255]}
    - {data: 题给行, lines: [256, 256]}
    - {data: 题给行, lines: [257, 257]}
    - {data: 题给行, lines: [258, 258]}
    - {data: 清点范围与固定提交, lines: [241, 243]}
  S190:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
    version_short12: fd514e880535
    blob_short12: 5c9b2e4223ce
    sha256_short12: a7b09902a249
    bytes: 28564
    identity_lines:
    - 28
    - 55
    - 57
    - 90
    - 93
    - 94
    uses:
    - {data: 第 190 批三项退回, lines: [237, 249]}
  I260:
    path: agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
    version_short12: ff3b64b53be0
    blob_short12: e872bb46c59b
    sha256_short12: 5723a53b89ab
    bytes: 33869
    identity_lines:
    - 4
    - 7
    - 8
    uses:
    - {data: 原字与计数定义, lines: [193, 212]}
    - {data: 260 原字, lines: [199, 199]}
    - {data: 260 原字, lines: [200, 200]}
    - {data: 260 原字, lines: [201, 201]}
    - {data: 260 原字, lines: [202, 202]}
    - {data: 260 原字, lines: [203, 203]}
    - {data: 260 原字, lines: [204, 204]}
    - {data: 260 原字, lines: [205, 205]}
    - {data: 260 原字, lines: [206, 206]}
  Y190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml
    version_short12: 06c13a4e7176
    blob_short12: e40ee1a7e2ab
    sha256_short12: a9ff17784ffe
    bytes: 45474
    identity_lines:
    - 3
    - 5
    - 7
    uses:
    - {data: 旧 W117 的原行, lines: [325, 325]}
    - {data: 旧 W117 的原行, lines: [384, 384]}
    - {data: 旧 W117 的原行, lines: [443, 443]}
    - {data: 旧 W117 的原行, lines: [502, 502]}
    - {data: 旧 W117 的原行, lines: [679, 679]}
    - {data: 旧事实合计, lines: [737, 740]}
  A:
    path: mykernel/include/linux/drivers/ata.h
    version_short12: a039d9803ade
    blob_short12: 3914125da6b4
    sha256_short12: 5a395f378934
    bytes: 35708
    identity_lines:
    - 39
    - 48
    - 58
    - 645
    - 656
    - 676
    uses:
    - {data: 大小与比例定义, lines: [645, 664]}
    - {data: 对齐偏移定义, lines: [675, 684]}
    - {data: 标识字长度与实际下标, lines: [39, 58]}
  FY191:
    path: facts-and-boundaries.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: fb89d8504415
    sha256_short12: 0675824dbef9
    bytes: 112623
    identity_lines:
    - 3
    - 5
    - 7
    - 10
    uses:
    - {data: G01 事实明细与读取类型, lines: [377, 417]}
    - {data: G02 事实明细与读取类型, lines: [419, 459]}
    - {data: G03 事实明细与读取类型, lines: [461, 501]}
    - {data: G04 事实明细与读取类型, lines: [503, 543]}
    - {data: G05 事实明细与读取类型, lines: [545, 585]}
    - {data: G06 事实明细与读取类型, lines: [587, 627]}
    - {data: G07 事实明细与读取类型, lines: [629, 669]}
    - {data: G08 事实明细与读取类型, lines: [671, 711]}
    - {data: 冻结事实重数, lines: [721, 721]}
    - {data: 冻结事实重数, lines: [722, 722]}
    - {data: 冻结事实重数, lines: [724, 724]}
    - {data: 冻结事实重数, lines: [725, 725]}
    - {data: 冻结事实最终汇总, lines: [721, 721]}
    - {data: 两路逐门和行程, lines: [915, 929]}
    - {data: 两路逐门和行程, lines: [930, 944]}
    - {data: 两路逐门和行程, lines: [945, 959]}
    - {data: 两路逐门和行程, lines: [960, 974]}
    - {data: 两路逐门和行程, lines: [975, 989]}
    - {data: 两路逐门和行程, lines: [990, 1004]}
    - {data: 两路逐门和行程, lines: [1005, 1019]}
    - {data: 两路逐门和行程, lines: [1020, 1034]}
    - {data: 八案逐项结果和短路设置, lines: [914, 1034]}
    - {data: 成品的该路线合计, lines: [1036, 1036]}
    - {data: 成品的该路线合计, lines: [1037, 1037]}
    - {data: 冻结事实最终合计, lines: [1036, 1036]}
    - {data: 两路结果和最终字段, lines: [1040, 1052]}
    - {data: 两路结果和最终字段, lines: [1053, 1065]}
    - {data: 七个固定物理行与身份, lines: [1066, 1073]}
    - {data: 范围、命中及逐文件物理行, lines: [1076, 1100]}
    - {data: 范围、命中及逐文件物理行, lines: [1102, 1133]}
    - {data: 范围、命中及逐文件物理行, lines: [1135, 1166]}
  B190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md
    version_short12: 06c13a4e7176
    blob_short12: 49675a57011f
    sha256_short12: bf5352226d7f
    bytes: 21439
    identity_lines:
    - 4
    - 6
    - 8
    uses:
    - {data: 旧主表及计数, lines: [269, 286]}
  M190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md
    version_short12: 06c13a4e7176
    blob_short12: 315e56a36454
    sha256_short12: d5266af9b76c
    bytes: 33897
    identity_lines:
    - 4
    - 6
    - 8
    uses:
    - {data: 旧索引及计数, lines: [681, 698]}
    - {data: 旧合同范围, lines: [94, 95]}
    - {data: 旧双图范围, lines: [319, 325]}
  C:
    path: mykernel/drivers/ata/libata-core.c
    version_short12: a039d9803ade
    blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    identity_lines:
    - 110
    - 126
    - 148
    - 181
    - 220
    uses:
    - {data: 形参与字段赋值顺序, lines: [110, 124]}
    - {data: 初始化及四实参, lines: [126, 143]}
    - {data: 配置守卫及赋值, lines: [333, 343]}
    - {data: 邻字段及清零注释, lines: [291, 299]}
  BK:
    path: mykernel/include/linux/block/blk_types.h
    version_short12: a039d9803ade
    blob_short12: a376f0aed591
    sha256_short12: 7b9303e8ab77
    bytes: 17648
    identity_lines:
    - 33
    - 36
    uses:
    - {data: 两个缺省宏, lines: [32, 37]}
  E191:
    path: evidence.md
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 88d4f8e0cbdd
    sha256_short12: dbd1a0a2f1f5
    bytes: 27417
    identity_lines:
    - 4
    - 6
    - 8
    - 11
    uses:
    - {data: 两表行、旧图边与有序键, lines: [407, 434]}
    - {data: 旧图实测及逐字段抽查, lines: [435, 448]}
  LOG:
    path: mykernel/include/linux/kernel/log2.h
    version_short12: a039d9803ade
    blob_short12: 2a356cdf8877
    sha256_short12: 8d8ba1089305
    bytes: 6968
    identity_lines:
    - 39
    uses:
    - {data: 幂判定, lines: [38, 41]}
  L:
    path: mykernel/include/linux/drivers/libata.h
    version_short12: a039d9803ade
    blob_short12: 5dc4e0c52afc
    sha256_short12: 6f97920a0ea2
    bytes: 72567
    identity_lines:
    - 587
    - 932
    - 963
    - 1772
    uses:
    - {data: 声明和单位, lines: [963, 965]}
  SFF:
    path: mykernel/drivers/ata/libata-sff.c
    version_short12: a039d9803ade
    blob_short12: 0b4c4c8e3b9a
    sha256_short12: d8082b7064f9
    bytes: 14870
    identity_lines:
    - 519
    uses:
    - {data: PIO 函数体, lines: [519, 535]}
  I234:
    path: agent-workspace/lead/MYOS2-LEAD-002/234-kernel-hex-output-capacity-contract.md
    version_short12: ff3b64b53be0
    blob_short12: fbf32635ad21
    sha256_short12: e443642265b2
    bytes: 29650
    identity_lines:
    - 4
    uses:
    - {data: 历史幂判定用途, lines: [88, 94]}
  F:
    path: mykernel/scripts/options_flags.cmake
    version_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity_lines:
    - 39
    - 58
    uses:
    - {data: 候选 C 选项, lines: [39, 51]}
    - {data: 候选宏, lines: [58, 70]}
---

# 第 191 批 · ATA 多扇区计数何时更新

八个给定案例有两次赋值。M07 将字段从 3 写为 8，M08 将 4 再写为 4。其余六案保留进入所选配置段时的字段值。同一模型对象连续接收 M07、M02 后，第二步保留第一步写入的 8。第 190 批三项文档已补正，均保持 OPEN，等待独立裁定。 [给定输入与静态边界](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L245-L262) · [第 190 批三项退回](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L237-L249)

## 第 190 批补正

### R190-01　原字表示与两种读取结果

从旧 YAML 的同一份固定字节分别读取。PyYAML 6.0.3 用 safe_load，yaml 2.8.3 明确用 YAML 1.2 Core。五格 W117 的原生类型和值不同，其余 27 格一致。整数直接参与运算，字符串按十六进制解码。下表的大小按逻辑 B／物理 B 排列。这些案例和修订均来自对应固定物理行。 [差异与判闭门](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L194-L208) · [原字与计数定义](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L193-L212)

| 案例 | 旧 PyYAML W117 | 旧 Core W117 | 旧 PyYAML 大小 | 旧 Core 大小 | 旧原字 |
| --- | --- | --- | --- | --- | --- |
| G02 | 字符串 `0800`，数值 2048 | 整数 `800`，数值 800 | 4096 / 4096 | 1600 / 1600 | [旧 W117 的原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L325) |
| G03 | 字符串 `0800`，数值 2048 | 整数 `800`，数值 800 | 512 / 4096 | 512 / 4096 | [旧 W117 的原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L384) |
| G04 | 字符串 `0800`，数值 2048 | 整数 `800`，数值 800 | 4096 / 32768 | 1600 / 12800 | [旧 W117 的原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L443) |
| G05 | 字符串 `0080`，数值 128 | 整数 `80`，数值 80 | 512 / 1024 | 512 / 1024 | [旧 W117 的原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L502) |
| G08 | 字符串 `0800`，数值 2048 | 整数 `800`，数值 800 | 512 / 512 | 512 / 512 | [旧 W117 的原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L679) |

G02 和 G04 的逻辑与物理大小共四格改变。G03、G05、G08 在原字读取有差异时仍走默认逻辑大小 512 B。补正成品把 W106、W117、W118、W209 的 32 格全写为带引号的四位十六进制字符串。W117 是低字、W118 是高字。两读取器逐格恢复字符串、原拼写和整数值。各自从读回的原字用源码掩码和商余位权两路独立计算。输出大小与字节偏移以 B 计，指数以 2 为底，比例为每个物理扇区含的逻辑扇区数，对齐偏移以逻辑扇区计。 [大小与比例定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L645-L664) · [对齐偏移定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L675-L684)

| 原案 | W106 | W117 | W118 | W209 | logical_bytes | log2_per_phys | logical_per_physical | physical_bytes | offset_logical_sectors | offset_bytes | 来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G01 | `4000` | `0100` | `0000` | `4003` | 512 | 0 | 1 | 512 | 0 | 0 | [G01 事实明细与读取类型](facts-and-boundaries.yaml#L377-L417) · [260 原字](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L199) |
| G02 | `5000` | `0800` | `0000` | `4001` | 4096 | 0 | 1 | 4096 | 0 | 0 | [G02 事实明细与读取类型](facts-and-boundaries.yaml#L419-L459) · [260 原字](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L200) |
| G03 | `6003` | `0800` | `0000` | `4001` | 512 | 3 | 8 | 4096 | 7 | 3584 | [G03 事实明细与读取类型](facts-and-boundaries.yaml#L461-L501) · [260 原字](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L201) |
| G04 | `7003` | `0800` | `0000` | `4000` | 4096 | 3 | 8 | 32768 | 0 | 0 | [G04 事实明细与读取类型](facts-and-boundaries.yaml#L503-L543) · [260 原字](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L202) |
| G05 | `6001` | `0080` | `0000` | `4001` | 512 | 1 | 2 | 1024 | 0 | 0 | [G05 事实明细与读取类型](facts-and-boundaries.yaml#L545-L585) · [260 原字](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L203) |
| G06 | `7002` | `0000` | `0001` | `8001` | 131072 | 2 | 4 | 524288 | 0 | 0 | [G06 事实明细与读取类型](facts-and-boundaries.yaml#L587-L627) · [260 原字](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L204) |
| G07 | `7002` | `0200` | `0000` | `4003` | 1024 | 2 | 4 | 4096 | 1 | 1024 | [G07 事实明细与读取类型](facts-and-boundaries.yaml#L629-L669) · [260 原字](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L205) |
| G08 | `3003` | `0800` | `0000` | `4001` | 512 | 0 | 1 | 512 | 0 | 0 | [G08 事实明细与读取类型](facts-and-boundaries.yaml#L671-L711) · [260 原字](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L206) |

补正后 G02 为 4096 / 4096 B，G04 为 4096 / 32768 B。G03、G08 的 W117 为 0800，G05 为 0080。从新事实成品读回的两读取器、四路及最终合计如下。旧两读取器的八项合计也相同。 [旧事实合计](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L737-L740) · [旧主表及计数](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L269-L286) · [旧索引及计数](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L681-L698)

| 读取器 | 复算路线 | cases | size_from_words | size_default | exp_from_word | exp_default | offset_body | offset_subtractions | offset_zero_outputs | 事实取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pyyaml_safe_load | source_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实重数](facts-and-boundaries.yaml#L721) |
| pyyaml_safe_load | format_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实重数](facts-and-boundaries.yaml#L722) |
| yaml_1_2_core | source_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实重数](facts-and-boundaries.yaml#L724) |
| yaml_1_2_core | format_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实重数](facts-and-boundaries.yaml#L725) |
| 成品汇总 | totals | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实最终汇总](facts-and-boundaries.yaml#L721) |

### R190-02　IDENTIFY 调用实参

myos_ata_dev_read_id 按序将 dev、&tf、(void *)id、SECTOR_SIZE 传给 myos_ata_exec_internal。被调方从 dev->ap 选择内部命令，向 qc->dev 写入 dev，重置返回后依次执行 qc->tf = *tf、qc->buf = buf、qc->nbytes = len。旧 cmd.resume_fields 只涵盖前两个赋值，长度由 cmd.write_nbytes 单列。两个缺省宏均适用时，长度为 512 B。 [形参与字段赋值顺序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124) · [初始化及四实参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143) · [两个缺省宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) · [两表行、旧图边与有序键](evidence.md#L407-L434)

### R190-03　索引的七处直接取数

旧索引所列合同行段取不到六个文件名，旧证据行段取不到四个图摘要。本批索引把六件规格、独审核法、发表回读、两图各自版本、实际范围、两条边逐项指向各自的冻结物理行。 [旧合同范围](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L94-L95) · [旧双图范围](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L319-L325) · [旧图实测及逐字段抽查](evidence.md#L435-L448)

## 八个普通值案例

每案给定 256 个 16 位字，未列项为零。W47、W59 以十六进制列出。old、max、cnt 和段末字段值均以扇区计。分支先比较 W47 高字节与 0x80，成立后读取 W59 的位 8。两项成立才顺序取两个低字节。幂判定先查非零，随后查 n 与 n − 1 的按位相与。先过 max 的幂才检查 cnt，再比较 cnt <= max。另一条路线用 256 商余拆字，把 W59 的高字除以 2 取余来判有效位，用有限集合 {1, 2, 4, 8, 16, 32, 64, 128} 确定计数更新关系。 [模型与输入](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L245-L260) · [标识字长度与实际下标](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39-L58) · [配置守卫及赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L333-L343) · [幂判定](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L38-L41)

| 案 | W47 | W59 | old | max | cnt | first_stop | store_performed | field_after | value_changed | 实际取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M01 | `8108` | `0104` | 9 | 未求值 | 未求值 | W47_HIGH | 假 | 9 | 假 | [题给行](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L251) · [两路逐门和行程](facts-and-boundaries.yaml#L915-L929) |
| M02 | `8008` | `0204` | 5 | 未求值 | 未求值 | W59_BIT8 | 假 | 5 | 假 | [题给行](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L252) · [两路逐门和行程](facts-and-boundaries.yaml#L930-L944) |
| M03 | `8000` | `0104` | 6 | 0 | 4 | MAX_POWER | 假 | 6 | 假 | [题给行](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L253) · [两路逐门和行程](facts-and-boundaries.yaml#L945-L959) |
| M04 | `8006` | `0104` | 7 | 6 | 4 | MAX_POWER | 假 | 7 | 假 | [题给行](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L254) · [两路逐门和行程](facts-and-boundaries.yaml#L960-L974) |
| M05 | `8008` | `0103` | 11 | 8 | 3 | CNT_POWER | 假 | 11 | 假 | [题给行](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L255) · [两路逐门和行程](facts-and-boundaries.yaml#L975-L989) |
| M06 | `8004` | `0108` | 2 | 4 | 8 | CNT_LIMIT | 假 | 2 | 假 | [题给行](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L256) · [两路逐门和行程](facts-and-boundaries.yaml#L990-L1004) |
| M07 | `8008` | `0108` | 3 | 8 | 8 | STORE | 真 | 8 | 真 | [题给行](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L257) · [两路逐门和行程](facts-and-boundaries.yaml#L1005-L1019) |
| M08 | `8010` | `0304` | 4 | 16 | 4 | STORE | 真 | 4 | 假 | [题给行](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L258) · [两路逐门和行程](facts-and-boundaries.yaml#L1020-L1034) |

M01 的 W47 高字节为 129，跳过 W59 位 8。M02 的 W59 位 8 为零。M03 的 max 为零，幂函数中的相与未求值。M04 的 max 为 6，6 与 5 相与得到 4。M05 检到 cnt 为 3，3 与 2 相与得到 2。M06 两个数均为二的幂且 8 > 4。M07 在 cnt 等于 max 时写入，旧值从 3 变为 8。M08 的 W59 高字节为 3，位 8 仍置位。它执行写入并保持数值 4。 [八案逐项结果和短路设置](facts-and-boundaries.yaml#L914-L1034)

| 口径 | cases | low_bytes_read | cnt_power_checked | limit_checked | stores | retained_without_store | equal_value_stores | 直接取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| source_route | 8 | 6 | 4 | 3 | 2 | 6 | 1 | [成品的该路线合计](facts-and-boundaries.yaml#L1036) |
| format_route | 8 | 6 | 4 | 3 | 2 | 6 | 1 | [成品的该路线合计](facts-and-boundaries.yaml#L1037) |
| totals | 8 | 6 | 4 | 3 | 2 | 6 | 1 | [冻结事实最终合计](facts-and-boundaries.yaml#L1036) |

low_bytes_read 每行两个低字节均提取时记一次。cnt_power_checked 和 limit_checked 取决于有无求值。stores 按有无实际赋值计。equal_value_stores 只计实际赋值且新旧相同的案例。

### 同一模型对象连续配置

| 步 | 字输入来自 | 入段旧值 | 赋值 | 段末值 | 首停 | 事实取数 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | M07 | 3 | 真 | 8 | STORE | [两路结果和最终字段](facts-and-boundaries.yaml#L1040-L1052) |
| 2 | M02 | 8 | 假 | 8 | W59_BIT8 | [两路结果和最终字段](facts-and-boundaries.yaml#L1053-L1065) |

这两步单列，八案的七项合计仅来自各案独立题设。

## 字段声明和消费边界

字段声明为 unsigned int，注释给出 READ/WRITE MULTIPLE 的扇区数。配置段开始清零 n_sectors、cylinders、heads 和 sectors，multi_count 的清零行带 //。固定源码中七个字段命中由一个声明、一个活动赋值与五个行注释组成。两个配置打印文本在 LBA 与 CHS 辅助函数中。PIO 函数的两个注释分别写出零值警告与 min 的第二实参，以段文本证据登记。实际设备报告、编译纳入与加载的对象，以及一次传输的消费时点、对象和扇区数仍待证。 [声明和单位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L963-L965) · [邻字段及清零注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L291-L299) · [PIO 函数体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L519-L535) · [七个固定物理行与身份](facts-and-boundaries.yaml#L1066-L1073)

### 固定范围清点

按固定树限定目录与后缀，以 LC_ALL=C 完整词逐物理行去重计数。幂函数曾用于 234 的十六进制格式化。此处以相同工具方法追查 ATA 多扇区字段。 [清点范围与固定提交](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L241-L243) · [历史幂判定用途](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/234-kernel-hex-output-capacity-contract.md#L88-L94) · [候选 C 选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L51) · [候选宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L70)

| 集合 | 短12 | 目录 | 后缀文件数 | multi_count | ATA_ID_MAX_MULTSECT | ATA_ID_MULTSECT | ata_pio_sectors | is_power_of_2 | 成品位置 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| lead_history | ff3b64b53be0 | `agent-workspace/lead/MYOS2-LEAD-002/` | .md 806, .yaml 3, .dot 0 | 0 | 0 | 0 | 0 | 7 | [范围、命中及逐文件物理行](facts-and-boundaries.yaml#L1076-L1100) |
| exec_history | 06c13a4e7176 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/` | .md 584, .yaml 381, .dot 182 | 0 | 0 | 0 | 0 | 145 | [范围、命中及逐文件物理行](facts-and-boundaries.yaml#L1102-L1133) |
| source_time | a039d9803ade | `mykernel/` | .c 205, .h 632 | 7 | 2 | 2 | 2 | 10 | [范围、命中及逐文件物理行](facts-and-boundaries.yaml#L1135-L1166) |

完整本地 P9 及项目运行记为 NOT_RUN。
