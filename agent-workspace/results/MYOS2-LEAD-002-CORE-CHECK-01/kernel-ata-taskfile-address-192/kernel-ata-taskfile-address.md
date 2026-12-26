---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-TASKFILE-ADDRESS-192
batch: 192
record_type: bounded_source_model_report
evidence_class: 固定源码、已发表 191 原件和八案普通值模型
authored_by: MYOS2-LEAD-002-CODEX-EXEC-52
author_task_id: 01a26f49-2347-79e3-813d-87c9c78b30a9
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
role: author
publication_assignment: MYOS2-A-X15
date: '2026-12-13'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
open_questions:
- MyOS2:192:U192-01 等待与固定源匹配的构建配置、头和装入对象。
- MyOS2:192:U192-02 等待同一设备和命令的任务文件取数、前态、消费者及时间关联。
- 191 的两项文档补正等待独立签署。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
- facts-and-boundaries.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md
- evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md
- mykernel/drivers/ata/libata-sff.c
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata.h
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md
- mykernel/scripts/options_flags.cmake
input_versions:
  I262:
    path: agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
    version_short12: 5390b44ae1b7
    blob_short12: c828c727f65f
    sha256_short12: 0f6a45a30f5c
    bytes: 50677
    identity_lines:
    - 2
    - 4
    - 7
    - 8
    - 14
    uses:
    - source: I262
      lines:
      - 233
      - 233
      data: A01 的合同原值
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L233
    - source: I262
      lines:
      - 234
      - 234
      data: A02 的合同原值
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L234
    - source: I262
      lines:
      - 235
      - 235
      data: A03 的合同原值
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L235
    - source: I262
      lines:
      - 236
      - 236
      data: A04 的合同原值
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L236
    - source: I262
      lines:
      - 237
      - 237
      data: A05 的合同原值
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L237
    - source: I262
      lines:
      - 238
      - 238
      data: A06 的合同原值
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L238
    - source: I262
      lines:
      - 239
      - 239
      data: A07 的合同原值
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L239
    - source: I262
      lines:
      - 240
      - 240
      data: A08 的合同原值
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L240
    - source: I262
      lines:
      - 192
      - 219
      data: 两项独立签闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L192-L219
    - source: I262
      lines:
      - 229
      - 242
      data: 题给列、条件与计数定义
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L229-L242
    - source: I262
      lines:
      - 242
      - 242
      data: 第二路与汇总的题设
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L242
    - source: I262
      lines:
      - 242
      - 242
      data: 七个统计键的定义
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L242
    - source: I262
      lines:
      - 235
      - 236
      data: A03、A04 原输入
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L235-L236
    - source: I262
      lines:
      - 244
      - 244
      data: A02 单字段替换条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L244
    - source: I262
      lines:
      - 225
      - 225
      data: 快照与匹配口径
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L225
    - source: I262
      lines:
      - 276
      - 276
      data: 两笔新技术待证范围
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L276
  FY:
    path: facts-and-boundaries.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 80fd805da469
    sha256_short12: 51c0c356e0ed
    bytes: 87001
    identity_lines:
    - 1
    - 3
    - 5
    - 7
    - 8
    - 9
    - 10
    uses:
    - source: FY
      lines:
      - 1019
      - 1019
      data: A01 的最终明细
      url: facts-and-boundaries.yaml#L1019
    - source: FY
      lines:
      - 1020
      - 1020
      data: A02 的最终明细
      url: facts-and-boundaries.yaml#L1020
    - source: FY
      lines:
      - 1021
      - 1021
      data: A03 的最终明细
      url: facts-and-boundaries.yaml#L1021
    - source: FY
      lines:
      - 1022
      - 1022
      data: A04 的最终明细
      url: facts-and-boundaries.yaml#L1022
    - source: FY
      lines:
      - 1023
      - 1023
      data: A05 的最终明细
      url: facts-and-boundaries.yaml#L1023
    - source: FY
      lines:
      - 1024
      - 1024
      data: A06 的最终明细
      url: facts-and-boundaries.yaml#L1024
    - source: FY
      lines:
      - 1025
      - 1025
      data: A07 的最终明细
      url: facts-and-boundaries.yaml#L1025
    - source: FY
      lines:
      - 1026
      - 1026
      data: A08 的最终明细
      url: facts-and-boundaries.yaml#L1026
    - source: FY
      lines:
      - 1019
      - 1026
      data: 八案最终明细
      url: facts-and-boundaries.yaml#L1019-L1026
    - source: FY
      lines:
      - 938
      - 944
      data: 七个原行及各自取用数据
      url: facts-and-boundaries.yaml#L938-L944
    - source: FY
      lines:
      - 946
      - 949
      data: 四对有序实参、形参和流向
      url: facts-and-boundaries.yaml#L946-L949
    - source: FY
      lines:
      - 1001
      - 1008
      data: 第一路八行及位或操作数
      url: facts-and-boundaries.yaml#L1001-L1008
    - source: FY
      lines:
      - 1010
      - 1017
      data: 第二路八行及字符串拼接
      url: facts-and-boundaries.yaml#L1010-L1017
    - source: FY
      lines:
      - 1028
      - 1028
      data: source_route 的实际合计键
      url: facts-and-boundaries.yaml#L1028
    - source: FY
      lines:
      - 1029
      - 1029
      data: format_route 的实际合计键
      url: facts-and-boundaries.yaml#L1029
    - source: FY
      lines:
      - 1030
      - 1030
      data: final 的实际合计键
      url: facts-and-boundaries.yaml#L1030
    - source: FY
      lines:
      - 1033
      - 1033
      data: 两案的分支与地址对照
      url: facts-and-boundaries.yaml#L1033
    - source: FY
      lines:
      - 1034
      - 1034
      data: 替换后的两路结果
      url: facts-and-boundaries.yaml#L1034
    - source: FY
      lines:
      - 1025
      - 1025
      data: A07 写回原值
      url: facts-and-boundaries.yaml#L1025
    - source: FY
      lines:
      - 1026
      - 1026
      data: A08 写回原值
      url: facts-and-boundaries.yaml#L1026
    - source: FY
      lines:
      - 1042
      - 1049
      data: 八案 H、D、低 24 位和地址等值检验
      url: facts-and-boundaries.yaml#L1042-L1049
    - source: FY
      lines:
      - 1128
      - 1143
      data: 源码赋值、模型组合与声明边
      url: facts-and-boundaries.yaml#L1128-L1143
    - source: FY
      lines:
      - 1055
      - 1059
      data: lead_history 的集合及命中
      url: facts-and-boundaries.yaml#L1055-L1059
    - source: FY
      lines:
      - 1061
      - 1065
      data: exec_history 的集合及命中
      url: facts-and-boundaries.yaml#L1061-L1065
    - source: FY
      lines:
      - 1067
      - 1087
      data: source_time 的集合及命中
      url: facts-and-boundaries.yaml#L1067-L1087
    - source: FY
      lines:
      - 1072
      - 1087
      data: time 实际逐行分类
      url: facts-and-boundaries.yaml#L1072-L1087
  R191:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
    version_short12: 5390b44ae1b7
    blob_short12: 293a5dd82c8a
    sha256_short12: 8dcfdb09a4ed
    bytes: 34989
    identity_lines:
    - 2
    - 28
    - 55
    - 57
    - 95
    - 96
    uses:
    - source: R191
      lines:
      - 263
      - 265
      data: 191 具名退回及判闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L263-L265
    - source: R191
      lines:
      - 267
      - 269
      data: 191 具名退回及判闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L267-L269
    - source: R191
      lines:
      - 79
      - 87
      data: X15 采纳、签闭与开放项
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L79-L87
  E191:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md
    version_short12: bca848e9ff22
    blob_short12: 88d4f8e0cbdd
    sha256_short12: dbd1a0a2f1f5
    bytes: 27417
    identity_lines:
    - 2
    - 4
    - 6
    - 8
    - 9
    - 10
    uses:
    - source: E191
      lines:
      - 265
      - 269
      data: 旧 YAML 的两个摘要及字节数
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L269
    - source: E191
      lines:
      - 279
      - 283
      data: 旧 DOT 的两个摘要及字节数
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L279-L283
    - source: E191
      lines:
      - 458
      - 461
      data: 旧边的八字段及有序键
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L458-L461
  EV:
    path: evidence.md
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 7c2c7fc9216d
    sha256_short12: f5d1535990e5
    bytes: 80650
    identity_lines:
    - 2
    - 4
    - 6
    - 8
    - 9
    - 10
    - 11
    uses:
    - source: EV
      lines:
      - 1492
      - 1524
      data: 补正证据与结果入口
      url: evidence.md#L1492-L1524
  K192:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md
    version_short12: 5390b44ae1b7
    blob_short12: 4bc83b58b4be
    sha256_short12: 7dd1510ca142
    bytes: 8420
    identity_lines:
    - 2
    - 30
    - 57
    - 59
    - 77
    uses:
    - source: K192
      lines:
      - 80
      - 84
      data: 191 裁定与 192 开始入口
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L80-L84
  S:
    path: mykernel/drivers/ata/libata-sff.c
    version_short12: a039d9803ade
    blob_short12: 0b4c4c8e3b9a
    sha256_short12: d8082b7064f9
    bytes: 14870
    identity_lines:
    - 21
    - 208
    - 256
    uses:
    - source: S
      lines:
      - 263
      - 277
      data: 常规字段和两层 HOB 守卫
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L263-L277
    - source: S
      lines:
      - 256
      - 282
      data: SFF 读函数完整定义
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L256-L282
    - source: S
      lines:
      - 36
      - 40
      data: 操作表中的读取函数指针
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L36-L40
  C:
    path: mykernel/drivers/ata/libata-core.c
    version_short12: a039d9803ade
    blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    identity_lines:
    - 83
    - 97
    - 110
    - 126
    uses:
    - source: C
      lines:
      - 83
      - 95
      data: 48 位函数、宽化及位移
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L83-L95
    - source: C
      lines:
      - 97
      - 107
      data: 28 位函数和设备低半字节
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L97-L107
    - source: C
      lines:
      - 87
      - 94
      data: 48 位的六字节贡献
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L87-L94
    - source: C
      lines:
      - 101
      - 106
      data: 28 位的半字节与低 24 位
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L101-L106
  H:
    path: mykernel/include/linux/drivers/libata.h
    version_short12: a039d9803ade
    blob_short12: 5dc4e0c52afc
    sha256_short12: 6f97920a0ea2
    bytes: 72567
    identity_lines:
    - 75
    - 504
    - 529
    - 587
    - 1772
    uses:
    - source: H
      lines:
      - 504
      - 529
      data: 任务文件结构与别名
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L529
    - source: H
      lines:
      - 74
      - 79
      data: LBA48 与相邻标志位
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L74-L79
    - source: H
      lines:
      - 1898
      - 1898
      data: SFF 读函数原型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1898
  I:
    path: mykernel/drivers/ata/libata.h
    version_short12: a039d9803ade
    blob_short12: aeaee12e1274
    sha256_short12: 38a7e3ab0e98
    bytes: 11087
    identity_lines:
    - 45
    - 46
    uses:
    - source: I
      lines:
      - 45
      - 46
      data: 两种解码的 u64 原型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata.h#L45-L46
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
    - 14
    - 15
    uses:
    - source: I261
      lines:
      - 239
      - 247
      data: 前批配置计数输入与范围
      url: https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L239-L247
  B191:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md
    version_short12: bca848e9ff22
    blob_short12: a1a17d838cdf
    sha256_short12: a93688109728
    bytes: 28092
    identity_lines:
    - 2
    - 4
    - 6
    - 8
    - 9
    - 10
    uses:
    - source: B191
      lines:
      - 360
      - 383
      data: 前批八案与计数统计
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md#L360-L383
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
    - source: F
      lines:
      - 16
      - 23
      data: 候选构建类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23
    - source: F
      lines:
      - 39
      - 51
      data: 候选 C 选项
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L51
    - source: F
      lines:
      - 58
      - 70
      data: 候选配置宏
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L70
phase: 2
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
build: NOT_RUN
preprocess: NOT_RUN
link: NOT_RUN
project_programs_and_scripts: NOT_RUN
graphviz: NOT_RUN
vm: NOT_RUN
real_io: NOT_RUN
security_tests: NOT_RUN
---

# ATA 任务文件的 28 位与 48 位扇区地址

八案的两次独立计算逐项一致。四案采用题给的高位读数，其中 A07 和 A08 发生赋值，写入值与原值相同。A01、A02、A04、A06 的两个地址数值相同。 [八案最终明细](facts-and-boundaries.yaml#L1019-L1026)

## 第 191 批两项文档补正

R191-01 的双图入口列在索引来源登记和正文，可独立取回旧图的版本、物理范围和有序样例。 [191 具名退回及判闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L263-L265) · [旧 YAML 的两个摘要及字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L269) · [旧 DOT 的两个摘要及字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L279-L283) · [旧边的八字段及有序键](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L458-L461) · [索引补正正文](MANIFEST.md#r191-01-direct)

R191-02 的七项新用途保留可逆定位，四对参数直接从定义和调用重建。 [191 具名退回及判闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L267-L269) · [七个原行及各自取用数据](facts-and-boundaries.yaml#L938-L944) · [四对有序实参、形参和流向](facts-and-boundaries.yaml#L946-L949) · [补正证据与结果入口](evidence.md#L1492-L1524) · [两项独立签闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L192-L219)

两项均已补正，状态 OPEN，等待独审。R190-01、R190-02、R190-03 已由 191 具名独审签闭。 [X15 采纳、签闭与开放项](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L79-L87) · [191 裁定与 192 开始入口](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L80-L84)

## 原输入与最终数值

低三字节和设备字段取自常规读数。`ctl_test` 的 `true`、`false` 都表示已求值，`NOT_EVALUATED` 表示标志未满足，控制地址未求值。`high_changed` 比较段末高位与入段旧值，`hob_written` 记录三项高位赋值。十六进制和十进制地址均以逻辑扇区计。 [题给列、条件与计数定义](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L229-L242) · [常规字段和两层 HOB 守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L263-L277)

| 案 | flags | ctl_present | old_H | sample_H | low | device | ctl_test | hob_written | high_after | high_changed | lba28 | lba28_decimal | lba48 | lba48_decimal | addresses_equal | 取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A01 | `00` | `true` | `000000` | `A1B2C3` | `000000` | `A0` | `NOT_EVALUATED` | `false` | `000000` | `false` | `0000000` | `0` | `000000000000` | `0` | `true` | [A01 的合同原值](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L233) · [A01 的最终明细](facts-and-boundaries.yaml#L1019) |
| A02 | `02` | `true` | `000005` | `112233` | `123456` | `E5` | `NOT_EVALUATED` | `false` | `000005` | `false` | `5123456` | `85079126` | `000005123456` | `85079126` | `true` | [A02 的合同原值](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L234) · [A02 的最终明细](facts-and-boundaries.yaml#L1020) |
| A03 | `01` | `false` | `123405` | `000005` | `123456` | `E5` | `false` | `false` | `123405` | `false` | `5123456` | `85079126` | `123405123456` | `20014632678486` | `false` | [A03 的合同原值](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L235) · [A03 的最终明细](facts-and-boundaries.yaml#L1021) |
| A04 | `01` | `true` | `123405` | `000005` | `123456` | `E5` | `true` | `true` | `000005` | `true` | `5123456` | `85079126` | `000005123456` | `85079126` | `true` | [A04 的合同原值](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L236) · [A04 的最终明细](facts-and-boundaries.yaml#L1022) |
| A05 | `05` | `true` | `000000` | `800000` | `000001` | `F0` | `true` | `true` | `800000` | `true` | `0000001` | `1` | `800000000001` | `140737488355329` | `false` | [A05 的合同原值](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L237) · [A05 的最终明细](facts-and-boundaries.yaml#L1023) |
| A06 | `00` | `false` | `00000F` | `000000` | `FFFFFF` | `FF` | `NOT_EVALUATED` | `false` | `00000F` | `false` | `FFFFFFF` | `268435455` | `00000FFFFFFF` | `268435455` | `true` | [A06 的合同原值](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L238) · [A06 的最终明细](facts-and-boundaries.yaml#L1024) |
| A07 | `01` | `true` | `FFFFFF` | `FFFFFF` | `FFFFFF` | `0F` | `true` | `true` | `FFFFFF` | `false` | `FFFFFFF` | `268435455` | `FFFFFFFFFFFF` | `281474976710655` | `false` | [A07 的合同原值](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L239) · [A07 的最终明细](facts-and-boundaries.yaml#L1025) |
| A08 | `03` | `true` | `000010` | `000010` | `ABCDEF` | `F0` | `true` | `true` | `000010` | `false` | `0ABCDEF` | `11259375` | `000010ABCDEF` | `279694831` | `false` | [A08 的合同原值](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L240) · [A08 的最终明细](facts-and-boundaries.yaml#L1026) |

第一路依源码先求 `flags & 1`，再在标志成立时检查控制地址。三个高位字节经 `& 0xff` 截取后各自转为 `u64`，再分别左移 40、32、24 位。常规地址字节按 16、8、0 位并入。28 位最高半字节取 `device & 0x0f`。 [48 位函数、宽化及位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L83-L95) · [28 位函数和设备低半字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L97-L107) · [第一路八行及位或操作数](facts-and-boundaries.yaml#L1001-L1008)

第二路按 flags 除 2 的余数判是否取控制布尔值，再选择高三字节。将 device 除 16 的余数表示成一个十六进制数字并与 low 拼接。48 位直接连接高三字节与 low，两串分别转为整数。 [第二路与汇总的题设](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L242) · [第二路八行及字符串拼接](facts-and-boundaries.yaml#L1010-L1017)

| 口径 | cases | ctl_tests | hob_writes | hob_retains | equal_value_hob_writes | equal_addresses | lba48_over_28bit | 直接取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| source_route | 8 | 5 | 4 | 4 | 2 | 4 | 4 | [source_route 的实际合计键](facts-and-boundaries.yaml#L1028) |
| format_route | 8 | 5 | 4 | 4 | 2 | 4 | 4 | [format_route 的实际合计键](facts-and-boundaries.yaml#L1029) |
| final | 8 | 5 | 4 | 4 | 2 | 4 | 4 | [final 的实际合计键](facts-and-boundaries.yaml#L1030) |

`ctl_tests` 计两个已求值结果。`equal_value_hob_writes` 计已写入且新旧相同。`lba48_over_28bit` 计 48 位值大于 `0x0FFFFFFF` 的案例。 [七个统计键的定义](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L242)

## 对照与地址相等条件

A03 与 A04 只改变控制地址是否存在。A03 保留 `123405`，A04 采用 `000005`。28 位均为 `5123456`，48 位依次为 `123405123456` 和 `000005123456`。两行的 low 和 device 相同，48 位取用的 HOB 高三字节发生改变。 [A03、A04 原输入](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L235-L236) · [两案的分支与地址对照](facts-and-boundaries.yaml#L1033)

另沿 A02 仅将 device 从 `E5` 换成 `25`。低半字节均为 5，28 位仍为 `5123456`，48 位仍为 `000005123456`，两态都跳过控制测试和 HOB 写入。此对照单列在八案合计之外。 [A02 单字段替换条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L244) · [替换后的两路结果](facts-and-boundaries.yaml#L1034)

A07 的 `ctl_test` 为真，三次高位赋值发生，`FFFFFF` 写回 `FFFFFF`，所以 `high_changed` 为假。A08 也写回等值 `000010`。 [A07 写回原值](facts-and-boundaries.yaml#L1025) · [A08 写回原值](facts-and-boundaries.yaml#L1026)

设 H 为 high_after 的无符号值，D 为 device 的低半字节，L 为 low 的无符号值。两地址分别为 `D × 2^24 + L` 和 `H × 2^24 + L`。消去相同的 L 后，两值相等当且仅当 `H == D`，即 `hob_lbah == 0`、`hob_lbam == 0` 且 `hob_lbal == D`。八案中 A01、A02、A04、A06 符合。 [48 位的六字节贡献](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L87-L94) · [28 位的半字节与低 24 位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L101-L106) · [八案 H、D、低 24 位和地址等值检验](facts-and-boundaries.yaml#L1042-L1049)

## 源位置与使用范围

SFF 的投影以已经到达目标赋值且收齐常规读数为前提。内层源码先设置 HOB 控制，随后读字段、恢复控制值并记录 `last_ctl`。图中的两次解码分别消费同一投影，组合边表示题设计算顺序。 [SFF 读函数完整定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L256-L282) · [源码赋值、模型组合与声明边](facts-and-boundaries.yaml#L1128-L1143)

源码定位分别给出 `ata_tf_s` 类型与字段、两个解码原型、SFF 原型及操作表成员初始化。 [任务文件结构与别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L529) · [LBA48 与相邻标志位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L74-L79) · [两种解码的 u64 原型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata.h#L45-L46) · [SFF 读函数原型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1898) · [操作表中的读取函数指针](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L36-L40)

按顺序检索 `ata_tf_to_lba`、`ata_tf_to_lba48`、`hob_lbal`、`hob_lbah`、`ata_sff_tf_read`。用 ASCII 字母、数字及下划线界定标识符，每词对同一物理行至多计一次。 [快照与匹配口径](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L225)

| 限定集合 | 固定提交短 12 | 后缀件数 | 五词命中行数 | 实际范围 |
| --- | --- | --- | --- | --- |
| agent-workspace/lead/MYOS2-LEAD-002 | `fd514e880535` | .md 809 / .yaml 3 / .dot 0 | 0 / 0 / 0 / 0 / 0 | [lead_history 的集合及命中](facts-and-boundaries.yaml#L1055-L1059) |
| agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01 | `bca848e9ff22` | .md 587 / .yaml 383 / .dot 183 | 0 / 0 / 0 / 0 / 0 | [exec_history 的集合及命中](facts-and-boundaries.yaml#L1061-L1065) |
| mykernel | `a039d9803ade` | .c 205 / .h 632 | 2 / 2 / 4 / 4 / 4 | [source_time 的集合及命中](facts-and-boundaries.yaml#L1067-L1087) |

time 命中覆盖定义、原型、字段消费及赋值、操作表和注释。191 的 W47／W59 模型研究多扇区计数的更新。本批新增高位条件取值和两种地址解码。 [time 实际逐行分类](facts-and-boundaries.yaml#L1072-L1087) · [前批配置计数输入与范围](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L239-L247) · [前批八案与计数统计](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md#L360-L383)

CMake 文本给出候选构建类型、C 选项和配置宏。实际选用的函数、头和装入对象，设备容量、扇区大小、以及设备行为同命令与消费者的关联均留待相应证据。完整本地 P9 与项目运行均为 `NOT_RUN`。 [候选构建类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) · [候选 C 选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L51) · [候选配置宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L70) · [两笔新技术待证范围](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L276)
