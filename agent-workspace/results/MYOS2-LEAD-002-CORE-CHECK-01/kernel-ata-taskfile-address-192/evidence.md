---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-TASKFILE-ADDRESS-192
batch: 192
record_type: bounded_source_model_evidence
evidence_class: 固定 Git 原字节、定义体短窗和双图成品复读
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
- facts-and-boundaries.yaml
- kernel-ata-taskfile-address-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- mykernel/drivers/ata/libata-core.c
- agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
- mykernel/drivers/ata/libata-sff.c
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata.h
- mykernel/scripts/options_flags.cmake
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- mykernel/include/linux/kernel/log2.h
- mykernel/include/linux/block/blk_types.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml
input_versions:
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
      - 1090
      - 1105
      data: 192 YAML 中双图共用的证据键定义
      url: facts-and-boundaries.yaml#L1090-L1105
    - source: FY
      lines:
      - 1114
      - 1126
      data: 192 YAML 图节点
      url: facts-and-boundaries.yaml#L1114-L1126
    - source: FY
      lines:
      - 1128
      - 1143
      data: 192 YAML 图边
      url: facts-and-boundaries.yaml#L1128-L1143
    - source: FY
      lines:
      - 1132
      - 1132
      data: 192 tf.retain_ctl_missing 的 YAML 八字段
      url: facts-and-boundaries.yaml#L1132
    - source: FY
      lines:
      - 1133
      - 1133
      data: 192 tf.write_hob 的 YAML 八字段
      url: facts-and-boundaries.yaml#L1133
    - source: FY
      lines:
      - 938
      - 938
      data: 192 L198 与参数核单的对应
      url: facts-and-boundaries.yaml#L938
    - source: FY
      lines:
      - 939
      - 939
      data: 192 L199 与参数核单的对应
      url: facts-and-boundaries.yaml#L939
    - source: FY
      lines:
      - 940
      - 940
      data: 192 L200 与参数核单的对应
      url: facts-and-boundaries.yaml#L940
    - source: FY
      lines:
      - 941
      - 941
      data: 192 L201 与参数核单的对应
      url: facts-and-boundaries.yaml#L941
    - source: FY
      lines:
      - 942
      - 942
      data: 192 L261 与参数核单的对应
      url: facts-and-boundaries.yaml#L942
    - source: FY
      lines:
      - 943
      - 943
      data: 192 L262 与参数核单的对应
      url: facts-and-boundaries.yaml#L943
    - source: FY
      lines:
      - 944
      - 944
      data: 192 L277 与参数核单的对应
      url: facts-and-boundaries.yaml#L944
    - source: FY
      lines:
      - 951
      - 958
      data: 结构字段逐行入口
      url: facts-and-boundaries.yaml#L951-L958
    - source: FY
      lines:
      - 960
      - 964
      data: 重置赋值逐行入口
      url: facts-and-boundaries.yaml#L960-L964
    - source: FY
      lines:
      - 1098
      - 1098
      data: 192 FIXTURE 定义原行
      url: facts-and-boundaries.yaml#L1098
    - source: FY
      lines:
      - 1094
      - 1094
      data: 192 E05 定义原行
      url: facts-and-boundaries.yaml#L1094
    - source: FY
      lines:
      - 1100
      - 1100
      data: 192 HOB_SCOPE 定义原行
      url: facts-and-boundaries.yaml#L1100
    - source: FY
      lines:
      - 1095
      - 1095
      data: 192 E06 定义原行
      url: facts-and-boundaries.yaml#L1095
    - source: FY
      lines:
      - 1096
      - 1096
      data: 192 E07 定义原行
      url: facts-and-boundaries.yaml#L1096
    - source: FY
      lines:
      - 992
      - 999
      data: 八案原输入
      url: facts-and-boundaries.yaml#L992-L999
  DOT:
    path: kernel-ata-taskfile-address-paths.dot
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 3276b5282aed
    sha256_short12: a96da15ae75c
    bytes: 14168
    identity_lines:
    - 3
    - 5
    - 7
    - 9
    - 10
    - 11
    - 12
    uses:
    - source: DOT
      lines:
      - 203
      - 215
      data: 192 DOT 图节点
      url: kernel-ata-taskfile-address-paths.dot#L203-L215
    - source: DOT
      lines:
      - 216
      - 231
      data: 192 DOT 图边
      url: kernel-ata-taskfile-address-paths.dot#L216-L231
    - source: DOT
      lines:
      - 220
      - 220
      data: 192 tf.retain_ctl_missing 的 DOT 八字段
      url: kernel-ata-taskfile-address-paths.dot#L220
    - source: DOT
      lines:
      - 221
      - 221
      data: 192 tf.write_hob 的 DOT 八字段
      url: kernel-ata-taskfile-address-paths.dot#L221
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
      data: 191 YAML 图的 Git Blob、SHA-256、字节数
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L269
    - source: E191
      lines:
      - 279
      - 283
      data: 191 DOT 图的 Git Blob、SHA-256、字节数
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L279-L283
    - source: E191
      lines:
      - 451
      - 454
      data: 191 证据件双图的实际取数范围表
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L451-L454
    - source: E191
      lines:
      - 458
      - 461
      data: 191 两样例边的八字段及有序案、键
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L458-L461
    - source: E191
      lines:
      - 449
      - 463
      data: 原合并区间实际只有范围与样例
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463
    - source: E191
      lines:
      - 424
      - 424
      data: 191 所列 C01 与实际参数
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L424
    - source: E191
      lines:
      - 425
      - 425
      data: 191 所列 C03 与返回赋值
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L425
    - source: E191
      lines:
      - 411
      - 418
      data: 191 四对实形参及两个缺省宏的表行
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L411-L418
  Y191:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
    version_short12: bca848e9ff22
    blob_short12: fb89d8504415
    sha256_short12: 0675824dbef9
    bytes: 112623
    identity_lines:
    - 1
    - 3
    - 5
    - 7
    - 8
    - 9
    uses:
    - source: Y191
      lines:
      - 898
      - 913
      data: 191 YAML 的证据键定义和 C_ID 别名行
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L898-L913
    - source: Y191
      lines:
      - 740
      - 740
      data: 191 C_ID 绑定锚
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L740
    - source: Y191
      lines:
      - 1169
      - 1183
      data: 191 YAML 图的 15 个节点
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1169-L1183
    - source: Y191
      lines:
      - 1185
      - 1201
      data: 191 YAML 图的 17 条边
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1185-L1201
    - source: Y191
      lines:
      - 1195
      - 1195
      data: 191 count.retain 的 YAML 原边
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1195
    - source: Y191
      lines:
      - 1196
      - 1196
      data: 191 count.write 的 YAML 原边
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1196
    - source: Y191
      lines:
      - 907
      - 907
      data: 191 FIXTURE 键定义
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L907
    - source: Y191
      lines:
      - 899
      - 899
      data: 191 E01 键定义
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L899
    - source: Y191
      lines:
      - 900
      - 900
      data: 191 E02 键定义
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L900
    - source: Y191
      lines:
      - 901
      - 901
      data: 191 E03 键定义
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L901
    - source: Y191
      lines:
      - 902
      - 902
      data: 191 E04 键定义
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L902
    - source: Y191
      lines:
      - 908
      - 908
      data: 191 FIELD 键定义
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L908
    - source: Y191
      lines:
      - 198
      - 198
      data: 191 旧第 198 行 uses.data 和原登记范围
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L198
    - source: Y191
      lines:
      - 199
      - 199
      data: 191 旧第 199 行 uses.data 和原登记范围
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L199
    - source: Y191
      lines:
      - 200
      - 200
      data: 191 旧第 200 行 uses.data 和原登记范围
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L200
    - source: Y191
      lines:
      - 201
      - 201
      data: 191 旧第 201 行 uses.data 和原登记范围
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L201
    - source: Y191
      lines:
      - 261
      - 261
      data: 191 旧第 261 行 uses.data 和原登记范围
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L261
    - source: Y191
      lines:
      - 262
      - 262
      data: 191 旧第 262 行 uses.data 和原登记范围
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L262
    - source: Y191
      lines:
      - 277
      - 277
      data: 191 旧第 277 行 uses.data 和原登记范围
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L277
    - source: Y191
      lines:
      - 911
      - 911
      data: 191 C_ID 的 *id010 使用行
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L911
    - source: Y191
      lines:
      - 740
      - 740
      data: 191 C_ID 的 &id010 定义及四个实参用途
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L740
  T191:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot
    version_short12: bca848e9ff22
    blob_short12: 642952c8540a
    sha256_short12: 67db02498c69
    bytes: 11384
    identity_lines:
    - 3
    - 5
    - 7
    - 9
    - 10
    - 11
    uses:
    - source: T191
      lines:
      - 125
      - 139
      data: 191 DOT 图的 15 个节点
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L125-L139
    - source: T191
      lines:
      - 140
      - 156
      data: 191 DOT 图的 17 条边
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L140-L156
    - source: T191
      lines:
      - 150
      - 150
      data: 191 count.retain 的 DOT 原边
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L150
    - source: T191
      lines:
      - 151
      - 151
      data: 191 count.write 的 DOT 原边
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L151
  PROTO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    version_short12: 5390b44ae1b7
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    identity_lines:
    - 4
    uses:
    - source: PROTO
      lines:
      - 22
      - 32
      data: P2 具名定义体与连续原文要求
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32
    - source: PROTO
      lines:
      - 55
      - 65
      data: P6 正式计数原规则
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65
  G31:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    version_short12: 5390b44ae1b7
    blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    identity_lines:
    - 2
    - 600
    uses:
    - source: G31
      lines:
      - 541
      - 549
      data: 普通定位及 P6 分类
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L541-L549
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
      - 87
      - 89
      data: 192 E01 三次并入分别截取 hob_lbah、hob_lbam、hob_lbal 的低八位，先转 u64 后左移 40、32、24 位。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L87-L89
    - source: C
      lines:
      - 84
      - 95
      data: ata_tf_to_lba48 的定义体边界
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L84-L95
    - source: C
      lines:
      - 90
      - 92
      data: 192 E02 lbah、lbam、lbal 的低八位按 16、8、0 位并入同一累加值。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L90-L92
    - source: C
      lines:
      - 101
      - 104
      data: 192 E03 device 由 0x0f 截取低半字节并移到位 24，lbah、lbam、lbal 分别贡献其余低 24 位。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L101-L104
    - source: C
      lines:
      - 98
      - 107
      data: ata_tf_to_lba 的定义体边界
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L98-L107
    - source: C
      lines:
      - 295
      - 299
      data: 191 E01 四个相邻字段的清零与本字段的行注释
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L295-L299
    - source: C
      lines:
      - 336
      - 338
      data: 191 E02 外层短路与两个低字节取值
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L336-L338
    - source: C
      lines:
      - 340
      - 342
      data: 191 E03 两次幂判定、计数上限与写回
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L340-L342
    - source: C
      lines:
      - 110
      - 117
      data: L110 声明四个形参。L112 由 dev 取 ap，L113 取 ap->qcmd[ATA_TAG_INTERNAL]。L115–116 设置 qc->ap、qc->dev，L117 进入 ata_qc_reinit。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117
    - source: C
      lines:
      - 119
      - 124
      data: L119–121 按序写 qc->tf = *tf、qc->buf = buf、qc->nbytes = len，L123 调用 myos_ata_qc_issue(qc)。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L124
    - source: C
      lines:
      - 126
      - 143
      data: L126 的局部作用域接收 dev 与 id，L128–129 声明并初始化局部 tf，L131、133、137、141 设置命令、协议与标志，L143 传入四实参。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143
    - source: C
      lines:
      - 143
      - 143
      data: L143 的调用目标为 myos_ata_exec_internal，有序实参为 dev、&tf、(void *)id、SECTOR_SIZE。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143
    - source: C
      lines:
      - 143
      - 143
      data: 直接调用的第 1 项实参 dev
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143
    - source: C
      lines:
      - 110
      - 110
      data: 函数定义的第 1 项形参 ata_dev_s *dev
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110
    - source: C
      lines:
      - 112
      - 117
      data: 端口、内部 qc、设备指针与先进入重置
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L112-L117
    - source: C
      lines:
      - 143
      - 143
      data: 直接调用的第 2 项实参 &tf
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143
    - source: C
      lines:
      - 110
      - 110
      data: 函数定义的第 2 项形参 ata_tf_s *tf
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110
    - source: C
      lines:
      - 128
      - 129
      data: 调用方局部 tf 声明及初始化实参
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L128-L129
    - source: C
      lines:
      - 119
      - 119
      data: 从 *tf 按值复制至 qc->tf
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119
    - source: C
      lines:
      - 143
      - 143
      data: 直接调用的第 3 项实参 (void *)id
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143
    - source: C
      lines:
      - 110
      - 110
      data: 函数定义的第 3 项形参 void *buf
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110
    - source: C
      lines:
      - 126
      - 126
      data: 调用方的 id 形参类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126
    - source: C
      lines:
      - 120
      - 120
      data: 从 buf 向 qc->buf 保存指针
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L120
    - source: C
      lines:
      - 143
      - 143
      data: 直接调用的第 4 项实参 SECTOR_SIZE
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143
    - source: C
      lines:
      - 110
      - 110
      data: 函数定义的第 4 项形参 size_t len
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110
    - source: C
      lines:
      - 121
      - 121
      data: 重置返回后由 len 覆盖 nbytes
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L121
    - source: C
      lines:
      - 112
      - 117
      data: 先由 dev 选端口及内部 qc，保存 ap、dev 再重置
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L112-L117
    - source: C
      lines:
      - 119
      - 121
      data: 重置返回后依原序写入 tf、buf、nbytes
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121
    - source: C
      lines:
      - 123
      - 123
      data: 三个赋值之后调用 myos_ata_qc_issue
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L123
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
      - 252
      - 252
      data: 192 E01 固定窗规格
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L252
    - source: I262
      lines:
      - 253
      - 253
      data: 192 E02 固定窗规格
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L253
    - source: I262
      lines:
      - 254
      - 254
      data: 192 E03 固定窗规格
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L254
    - source: I262
      lines:
      - 255
      - 255
      data: 192 E04 固定窗规格
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L255
    - source: I262
      lines:
      - 256
      - 256
      data: 192 E05 固定窗规格
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L256
    - source: I262
      lines:
      - 257
      - 257
      data: 192 E06 固定窗规格
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L257
    - source: I262
      lines:
      - 258
      - 258
      data: 192 E07 固定窗规格
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L258
    - source: I262
      lines:
      - 259
      - 259
      data: 192 E08 固定窗规格
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L259
    - source: I262
      lines:
      - 233
      - 240
      data: 八案原输入六列
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L233-L240
    - source: I262
      lines:
      - 196
      - 203
      data: 四类直接取数与独立判闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L196-L203
    - source: I262
      lines:
      - 209
      - 219
      data: 七行补正合同与独立判闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L209-L219
    - source: I262
      lines:
      - 261
      - 272
      data: 合同逐件和双图复读要求
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L261-L272
    - source: I262
      lines:
      - 233
      - 240
      data: 192 FIXTURE 八案原输入六列
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L233-L240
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
      - 266
      data: 192 E04 四行依次把 lbal_addr、lbam_addr、lbah_addr 和 device_addr 的读数写入 lbal、lbam、lbah 和 device。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L263-L266
    - source: S
      lines:
      - 257
      - 282
      data: ata_sff_tf_read 的定义体边界
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L257-L282
    - source: S
      lines:
      - 268
      - 269
      data: 192 E05 外层测试 flags 与 ATA_TFLAG_LBA48 相与的结果，内层才测试 ioaddr->ctl_addr。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L269
    - source: S
      lines:
      - 273
      - 275
      data: 192 E06 这三个赋值依次把 lbal_addr、lbam_addr、lbah_addr 的读数写入 hob_lbal、hob_lbam、hob_lbah。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L273-L275
    - source: S
      lines:
      - 268
      - 281
      data: 外层和内层守卫至闭合位置，三个 HOB 赋值局限在内层
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L281
    - source: S
      lines:
      - 39
      - 39
      data: 具名操作表成员初始化所指的函数
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L39
    - source: S
      lines:
      - 243
      - 256
      data: SFF 文档注释与函数定义起点
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L243-L256
    - source: S
      lines:
      - 220
      - 226
      data: 加载定义内三个高位字段的使用
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L220-L226
    - source: S
      lines:
      - 268
      - 281
      data: 192 HOB_SCOPE 外层和内层守卫至闭合位置，三个 HOB 赋值局限在内层
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L281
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
      - 512
      - 514
      data: 192 E07 hob_lbal、hob_lbam、hob_lbah 的声明类型均为 u8。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L512-L514
    - source: H
      lines:
      - 504
      - 529
      data: ata_taskfile 的定义体边界
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L529
    - source: H
      lines:
      - 518
      - 522
      data: 192 E08 lbal、lbam、lbah、device 四个字段均以 u8 声明。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L518-L522
    - source: H
      lines:
      - 74
      - 79
      data: 位 0 的 LBA48 标志及相邻标志位
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L74-L79
    - source: H
      lines:
      - 504
      - 529
      data: 字段声明、flags 类型和 ata_tf_s 别名
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L529
    - source: H
      lines:
      - 1898
      - 1898
      data: SFF 读函数的原型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1898
    - source: H
      lines:
      - 963
      - 964
      data: 191 FIELD 字段为 unsigned int，注释中的单位为扇区数
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L963-L964
    - source: H
      lines:
      - 587
      - 613
      data: 命令结构 L588 声明 buf，L592、593 声明 ap、dev，L598 声明 tf，L609、611–613 声明 sect_size、nbytes、extrabytes、curbytes。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613
    - source: H
      lines:
      - 1772
      - 1788
      data: L1778 将 nbytes、extrabytes、curbytes 清零，L1781 设置 sect_size，L1783 调用 ata_tf_init，L1786–1787 初始化 result_tf.command
        与 result_tf.feature。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788
    - source: H
      lines:
      - 592
      - 593
      data: ap 和 dev 的指针类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L592-L593
    - source: H
      lines:
      - 1783
      - 1783
      data: 从 qc->dev 传入任务文件初始化
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1783
    - source: H
      lines:
      - 598
      - 598
      data: qc->tf 是 ata_tf_s 值字段
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L598
    - source: H
      lines:
      - 1783
      - 1783
      data: 重置中初始化 qc->tf
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1783
    - source: H
      lines:
      - 588
      - 588
      data: qc->buf 的 void 指针类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L588
    - source: H
      lines:
      - 1778
      - 1778
      data: 重置将 qc->nbytes 与其它计数清零
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1778
    - source: H
      lines:
      - 611
      - 611
      data: nbytes 是 unsigned int
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L611
    - source: H
      lines:
      - 588
      - 588
      data: buf 的声明及类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L588
    - source: H
      lines:
      - 592
      - 592
      data: ap 的声明及类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L592
    - source: H
      lines:
      - 593
      - 593
      data: dev 的声明及类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L593
    - source: H
      lines:
      - 598
      - 598
      data: tf 的声明及类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L598
    - source: H
      lines:
      - 609
      - 609
      data: sect_size 的声明及类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L609
    - source: H
      lines:
      - 611
      - 611
      data: nbytes 的声明及类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L611
    - source: H
      lines:
      - 612
      - 612
      data: extrabytes 的声明及类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L612
    - source: H
      lines:
      - 613
      - 613
      data: curbytes 的声明及类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L613
    - source: H
      lines:
      - 1778
      - 1778
      data: 计数字段清零
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1778
    - source: H
      lines:
      - 1781
      - 1781
      data: sect_size = ATA_SECT_SIZE
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1781
    - source: H
      lines:
      - 1783
      - 1783
      data: ata_tf_init(qc->dev, &qc->tf)
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1783
    - source: H
      lines:
      - 1786
      - 1786
      data: result_tf.command = ATA_DRDY
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1786
    - source: H
      lines:
      - 1787
      - 1787
      data: result_tf.feature = 0
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1787
    - source: H
      lines:
      - 1772
      - 1788
      data: 重置体：清零、设置 sect_size、初始化 tf 和 result_tf 两字段
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788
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
      - 45
      data: 28 位解码函数的返回与参数类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata.h#L45
    - source: I
      lines:
      - 46
      - 46
      data: 48 位解码函数的返回与参数类型
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata.h#L46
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
      data: 候选 C 编译选项
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L51
    - source: F
      lines:
      - 58
      - 70
      data: CMake 候选宏赋值
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L70
  M191:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md
    version_short12: bca848e9ff22
    blob_short12: ee2aeae9997a
    sha256_short12: f7e723a2bb76
    bytes: 44112
    identity_lines:
    - 2
    - 4
    - 6
    - 8
    - 9
    - 10
    uses:
    - source: M191
      lines:
      - 184
      - 184
      data: 191 索引的原来源登记
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L184
    - source: M191
      lines:
      - 743
      - 743
      data: 191 索引的原正文入口
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L743
    - source: M191
      lines:
      - 674
      - 675
      data: 191 索引另处正确的双图数值
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L674-L675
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
      data: 具名退回和独立判闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L263-L265
    - source: R191
      lines:
      - 253
      - 255
      data: 191 独审给出的 R190-02 签闭与字段及图核单
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L253-L255
    - source: R191
      lines:
      - 267
      - 269
      data: 191 七项退回及签闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L267-L269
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
      - 247
      - 260
      data: 191 FIXTURE 给定八案、首停、旧值和独立模型范围
      url: https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L247-L260
  LOG:
    path: mykernel/include/linux/kernel/log2.h
    version_short12: a039d9803ade
    blob_short12: 2a356cdf8877
    sha256_short12: 8d8ba1089305
    bytes: 6968
    identity_lines:
    - 39
    uses:
    - source: LOG
      lines:
      - 40
      - 40
      data: 191 E04 非零守卫和单一置位判断
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L40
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
    - source: BK
      lines:
      - 32
      - 37
      data: L32–34 在未定义 SECTOR_SHIFT 时取 9，L35–37 在未定义 SECTOR_SIZE 时取 (1 << SECTOR_SHIFT)。两缺省同时适用才由此算得 512 B。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37
    - source: BK
      lines:
      - 32
      - 34
      data: SECTOR_SHIFT 条件缺省 9
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L34
    - source: BK
      lines:
      - 35
      - 37
      data: SECTOR_SIZE 条件缺省移位式
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L35-L37
    - source: BK
      lines:
      - 32
      - 34
      data: '第一个 #ifndef 与 SECTOR_SHIFT 的替换值'
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L34
    - source: BK
      lines:
      - 35
      - 37
      data: '第二个 #ifndef 与 SECTOR_SIZE 的替换式'
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L35-L37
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
    - source: Y190
      lines:
      - 742
      - 751
      data: 190 C01 的原行和键序
      url: https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L742-L751
    - source: Y190
      lines:
      - 764
      - 777
      data: 190 C03 的原行和键序
      url: https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L764-L777
phase: 2
graph_versions:
  YAML:
    path: facts-and-boundaries.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 80fd805da469
    sha256_short12: 51c0c356e0ed
    bytes: 87001
    evidence_keys_file: facts-and-boundaries.yaml
    evidence_keys_lines:
    - 1090
    - 1105
    node_lines:
    - 1114
    - 1126
    edge_lines:
    - 1128
    - 1143
    evidence_keys:
      source: FY
      lines:
      - 1090
      - 1105
      data: 192 YAML 中双图共用的证据键定义
      url: facts-and-boundaries.yaml#L1090-L1105
    nodes:
      source: FY
      lines:
      - 1114
      - 1126
      data: 192 YAML 图节点
      url: facts-and-boundaries.yaml#L1114-L1126
    edges:
      source: FY
      lines:
      - 1128
      - 1143
      data: 192 YAML 图边
      url: facts-and-boundaries.yaml#L1128-L1143
  DOT:
    path: kernel-ata-taskfile-address-paths.dot
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 3276b5282aed
    sha256_short12: a96da15ae75c
    bytes: 14168
    evidence_keys_file: facts-and-boundaries.yaml
    evidence_keys_lines:
    - 1090
    - 1105
    node_lines:
    - 203
    - 215
    edge_lines:
    - 216
    - 231
    evidence_keys:
      source: FY
      lines:
      - 1090
      - 1105
      data: 192 YAML 中双图共用的证据键定义
      url: facts-and-boundaries.yaml#L1090-L1105
    nodes:
      source: DOT
      lines:
      - 203
      - 215
      data: 192 DOT 图节点
      url: kernel-ata-taskfile-address-paths.dot#L203-L215
    edges:
      source: DOT
      lines:
      - 216
      - 231
      data: 192 DOT 图边
      url: kernel-ata-taskfile-address-paths.dot#L216-L231
published_191_graph_versions:
  YAML:
    path: facts-and-boundaries.yaml
    blob_short12: fb89d8504415
    sha256_short12: 0675824dbef9
    bytes: 112623
    version_scope: EXEC_191_PUBLISHED_FIX
    version_short12: bca848e9ff22
    original_version_record:
      source: E191
      lines:
      - 265
      - 269
      data: 191 YAML 图的 Git Blob、SHA-256、字节数
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L269
  DOT:
    path: kernel-ata-multiple-count-paths.dot
    blob_short12: 642952c8540a
    sha256_short12: 67db02498c69
    bytes: 11384
    version_scope: EXEC_191_PUBLISHED_FIX
    version_short12: bca848e9ff22
    original_version_record:
      source: E191
      lines:
      - 279
      - 283
      data: 191 DOT 图的 Git Blob、SHA-256、字节数
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L279-L283
P6:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
---

# ATA 任务文件地址的证据

## 八个正式短窗

### E01 · 第 192 批

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_tf_to_lba48]
```c
	sectors |= ((u64)(tf->hob_lbah & 0xff)) << 40;
	sectors |= ((u64)(tf->hob_lbam & 0xff)) << 32;
	sectors |= ((u64)(tf->hob_lbal & 0xff)) << 24;
```

三次并入分别截取 hob_lbah、hob_lbam、hob_lbal 的低八位，先转 u64 后左移 40、32、24 位。

字节／TAB／LF 为 144/3/3，SHA-256 短 12 为 `805d0079afea`。 [192 E01 三次并入分别截取 hob_lbah、hob_lbam、hob_lbal 的低八位，先转 u64 后左移 40、32、24 位。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L87-L89) · [192 E01 固定窗规格](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L252) · [ata_tf_to_lba48 的定义体边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L84-L95)

### E02 · 第 192 批

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_tf_to_lba48]
```c
	sectors |= (tf->lbah & 0xff) << 16;
	sectors |= (tf->lbam & 0xff) << 8;
	sectors |= (tf->lbal & 0xff);
```

lbah、lbam、lbal 的低八位按 16、8、0 位并入同一累加值。

字节／TAB／LF 为 104/3/3，SHA-256 短 12 为 `50097608a13c`。 [192 E02 lbah、lbam、lbal 的低八位按 16、8、0 位并入同一累加值。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L90-L92) · [192 E02 固定窗规格](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L253) · [ata_tf_to_lba48 的定义体边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L84-L95)

### E03 · 第 192 批

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_tf_to_lba]
```c
	sectors |= (tf->device & 0x0f) << 24;
	sectors |= (tf->lbah & 0xff) << 16;
	sectors |= (tf->lbam & 0xff) << 8;
	sectors |= (tf->lbal & 0xff);
```

device 由 0x0f 截取低半字节并移到位 24，lbah、lbam、lbal 分别贡献其余低 24 位。

字节／TAB／LF 为 143/4/4，SHA-256 短 12 为 `8aef3db4acde`。 [192 E03 device 由 0x0f 截取低半字节并移到位 24，lbah、lbam、lbal 分别贡献其余低 24 位。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L101-L104) · [192 E03 固定窗规格](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L254) · [ata_tf_to_lba 的定义体边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L98-L107)

### E04 · 第 192 批

[VERIFIED mykernel/drivers/ata/libata-sff.c::ata_sff_tf_read]
```c
	tf->lbal	= inb(ioaddr->lbal_addr);
	tf->lbam	= inb(ioaddr->lbam_addr);
	tf->lbah	= inb(ioaddr->lbah_addr);
	tf->device	= inb(ioaddr->device_addr);
```

四行依次把 lbal_addr、lbam_addr、lbah_addr 和 device_addr 的读数写入 lbal、lbam、lbah 和 device。

字节／TAB／LF 为 148/8/4，SHA-256 短 12 为 `9c7883ed1c72`。 [192 E04 四行依次把 lbal_addr、lbam_addr、lbah_addr 和 device_addr 的读数写入 lbal、lbam、lbah 和 device。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L263-L266) · [192 E04 固定窗规格](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L255) · [ata_sff_tf_read 的定义体边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L257-L282)

### E05 · 第 192 批

[VERIFIED mykernel/drivers/ata/libata-sff.c::ata_sff_tf_read]
```c
	if (tf->flags & ATA_TFLAG_LBA48) {
		if (likely(ioaddr->ctl_addr)) {
```

外层测试 flags 与 ATA_TFLAG_LBA48 相与的结果，内层才测试 ioaddr->ctl_addr。

字节／TAB／LF 为 70/3/2，SHA-256 短 12 为 `386b79592bad`。 [192 E05 外层测试 flags 与 ATA_TFLAG_LBA48 相与的结果，内层才测试 ioaddr->ctl_addr。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L269) · [192 E05 固定窗规格](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L256) · [ata_sff_tf_read 的定义体边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L257-L282)

### E06 · 第 192 批

[VERIFIED mykernel/drivers/ata/libata-sff.c::ata_sff_tf_read]
```c
			tf->hob_lbal	= inb(ioaddr->lbal_addr);
			tf->hob_lbam	= inb(ioaddr->lbam_addr);
			tf->hob_lbah	= inb(ioaddr->lbah_addr);
```

这三个赋值依次把 lbal_addr、lbam_addr、lbah_addr 的读数写入 hob_lbal、hob_lbam、hob_lbah。

字节／TAB／LF 为 126/12/3，SHA-256 短 12 为 `7550ca183b87`。 [192 E06 这三个赋值依次把 lbal_addr、lbam_addr、lbah_addr 的读数写入 hob_lbal、hob_lbam、hob_lbah。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L273-L275) · [192 E06 固定窗规格](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L257) · [ata_sff_tf_read 的定义体边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L257-L282)

### E07 · 第 192 批

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_taskfile]
```c
		u8		hob_lbal;
		u8		hob_lbam;
		u8		hob_lbah;
```

hob_lbal、hob_lbam、hob_lbah 的声明类型均为 u8。

字节／TAB／LF 为 48/12/3，SHA-256 短 12 为 `4e919a37ab88`。 [192 E07 hob_lbal、hob_lbam、hob_lbah 的声明类型均为 u8。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L512-L514) · [192 E07 固定窗规格](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L258) · [ata_taskfile 的定义体边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L529)

### E08 · 第 192 批

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_taskfile]
```c
		u8		lbal;
		u8		lbam;
		u8		lbah;

		u8		device;
```

lbal、lbam、lbah、device 四个字段均以 u8 声明。

字节／TAB／LF 为 51/16/5，SHA-256 短 12 为 `413dde007a3d`。 [192 E08 lbal、lbam、lbah、device 四个字段均以 u8 声明。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L518-L522) · [192 E08 固定窗规格](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L259) · [ata_taskfile 的定义体边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L529)

## 普通定位

枚举、声明、操作表、完整守卫范围和配置片段提供普通定位。 [八案原输入六列](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L233-L240) · [位 0 的 LBA48 标志及相邻标志位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L74-L79) · [外层和内层守卫至闭合位置，三个 HOB 赋值局限在内层](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L281) · [字段声明、flags 类型和 ata_tf_s 别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L529) · [28 位解码函数的返回与参数类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata.h#L45) · [48 位解码函数的返回与参数类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata.h#L46) · [SFF 读函数的原型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1898) · [具名操作表成员初始化所指的函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L39) · [SFF 文档注释与函数定义起点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L243-L256) · [加载定义内三个高位字段的使用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L220-L226) · [候选构建类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) · [候选 C 编译选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L51) · [CMake 候选宏赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L70)

## R191-01 已发表双图

原合并区间可取回范围与样例，命中版本摘要 0/4、字节数 0/2。 [191 索引的原来源登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L184) · [191 索引的原正文入口](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L743) · [原合并区间实际只有范围与样例](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463) · [191 索引另处正确的双图数值](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L674-L675) · [具名退回和独立判闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L263-L265) · [四类直接取数与独立判闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L196-L203)

| 191 图 | 字节 | Git Blob 短 12 | SHA-256 短 12 | 直接版本来源 |
| --- | --- | --- | --- | --- |
| YAML | 112623 | `fb89d8504415` | `0675824dbef9` | [191 YAML 图的 Git Blob、SHA-256、字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L269) |
| DOT | 11384 | `642952c8540a` | `67db02498c69` | [191 DOT 图的 Git Blob、SHA-256、字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L279-L283) |

| 191 图 | 证据键定义及别名 | 节点原行 | 边原行 |
| --- | --- | --- | --- |
| YAML | [191 YAML 的证据键定义和 C_ID 别名行](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L898-L913) · [191 C_ID 绑定锚](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L740) | [191 YAML 图的 15 个节点](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1169-L1183) | [191 YAML 图的 17 条边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1185-L1201) |
| DOT | [191 YAML 的证据键定义和 C_ID 别名行](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L898-L913) | [191 DOT 图的 15 个节点](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L125-L139) | [191 DOT 图的 17 条边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L140-L156) |

两条边均从旧 YAML 与旧 DOT 原行复读，案和键保留原序。每个键先链接 191 定义行，再链接固定源窗。 [191 证据件双图的实际取数范围表](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L451-L454) · [191 两样例边的八字段及有序案、键](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L458-L461)

| id | source | target | kind | condition | value_expr | case_ids | evidence_keys | 双图边原行 | 各键的定义和源窗 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `count.retain` | `drivers.ata.multi_skip` | `drivers.ata.multi_retained` | `model_retention` | `首个守卫失败且本段未写入` | `field_after = old` | `M01, M02, M03, M04, M05, M06` | `FIXTURE, E01, E02, E03, E04` | [191 count.retain 的 YAML 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1195) · [191 count.retain 的 DOT 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L150) | [191 FIXTURE 键定义](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L907) · [191 FIXTURE 给定八案、首停、旧值和独立模型范围](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L247-L260) · [191 E01 键定义](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L899) · [191 E01 四个相邻字段的清零与本字段的行注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L295-L299) · [191 E02 键定义](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L900) · [191 E02 外层短路与两个低字节取值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L336-L338) · [191 E03 键定义](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L901) · [191 E03 两次幂判定、计数上限与写回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L340-L342) · [191 E04 键定义](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L902) · [191 E04 非零守卫和单一置位判断](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L40) |
| `count.write` | `drivers.ata.multi_limit` | `drivers.ata.multi_written` | `static_assignment` | `前置门均通过且 cnt <= max` | `dev->multi_count = cnt` | `M07, M08` | `E03, FIELD` | [191 count.write 的 YAML 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1196) · [191 count.write 的 DOT 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L151) | [191 E03 键定义](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L901) · [191 E03 两次幂判定、计数上限与写回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L340-L342) · [191 FIELD 键定义](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L908) · [191 FIELD 字段为 unsigned int，注释中的单位为扇区数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L963-L964) |

## R191-02 七项用途与四对参数

七项补正保留 191 原 `uses.data`，各行的当前贡献以固定源码区间为准。 [191 七项退回及签闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L267-L269) · [七行补正合同与独立判闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L209-L219) · [191 独审给出的 R190-02 签闭与字段及图核单](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L253-L255)

| 191 旧行 | 原用途 | 当前实际消费 | 固定入口 |
| --- | --- | --- | --- |
| `L198` | `四实参、参数方向和命令重置前后固定文本` | L110 声明四个形参。L112 由 dev 取 ap，L113 取 ap->qcmd[ATA_TAG_INTERNAL]。L115–116 设置 qc->ap、qc->dev，L117 进入 ata_qc_reinit。 | [191 旧第 198 行 uses.data 和原登记范围](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L198) · [L110 声明四个形参。L112 由 dev 取 ap，L113 取 ap->qcmd[ATA_TAG_INTERNAL]。L115–116 设置 qc->ap、qc->dev，L117 进入 ata_qc_reinit。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117) · [192 L198 与参数核单的对应](facts-and-boundaries.yaml#L938) |
| `L199` | `四实参、参数方向和命令重置前后固定文本` | L119–121 按序写 qc->tf = *tf、qc->buf = buf、qc->nbytes = len，L123 调用 myos_ata_qc_issue(qc)。 | [191 旧第 199 行 uses.data 和原登记范围](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L199) · [L119–121 按序写 qc->tf = *tf、qc->buf = buf、qc->nbytes = len，L123 调用 myos_ata_qc_issue(qc)。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L124) · [192 L199 与参数核单的对应](facts-and-boundaries.yaml#L939) |
| `L200` | `四实参、参数方向和命令重置前后固定文本` | L126 的局部作用域接收 dev 与 id，L128–129 声明并初始化局部 tf，L131、133、137、141 设置命令、协议与标志，L143 传入四实参。 | [191 旧第 200 行 uses.data 和原登记范围](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L200) · [L126 的局部作用域接收 dev 与 id，L128–129 声明并初始化局部 tf，L131、133、137、141 设置命令、协议与标志，L143 传入四实参。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143) · [192 L200 与参数核单的对应](facts-and-boundaries.yaml#L940) |
| `L201` | `四实参、参数方向和命令重置前后固定文本` | L143 的调用目标为 myos_ata_exec_internal，有序实参为 dev、&tf、(void *)id、SECTOR_SIZE。 | [191 旧第 201 行 uses.data 和原登记范围](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L201) · [L143 的调用目标为 myos_ata_exec_internal，有序实参为 dev、&tf、(void *)id、SECTOR_SIZE。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [192 L201 与参数核单的对应](facts-and-boundaries.yaml#L941) |
| `L261` | `四实参、参数方向和命令重置前后固定文本` | 命令结构 L588 声明 buf，L592、593 声明 ap、dev，L598 声明 tf，L609、611–613 声明 sect_size、nbytes、extrabytes、curbytes。 | [191 旧第 261 行 uses.data 和原登记范围](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L261) · [命令结构 L588 声明 buf，L592、593 声明 ap、dev，L598 声明 tf，L609、611–613 声明 sect_size、nbytes、extrabytes、curbytes。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) · [192 L261 与参数核单的对应](facts-and-boundaries.yaml#L942) |
| `L262` | `四实参、参数方向和命令重置前后固定文本` | L1778 将 nbytes、extrabytes、curbytes 清零，L1781 设置 sect_size，L1783 调用 ata_tf_init，L1786–1787 初始化 result_tf.command 与 result_tf.feature。 | [191 旧第 262 行 uses.data 和原登记范围](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L262) · [L1778 将 nbytes、extrabytes、curbytes 清零，L1781 设置 sect_size，L1783 调用 ata_tf_init，L1786–1787 初始化 result_tf.command 与 result_tf.feature。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [192 L262 与参数核单的对应](facts-and-boundaries.yaml#L943) |
| `L277` | `四实参、参数方向和命令重置前后固定文本` | L32–34 在未定义 SECTOR_SHIFT 时取 9，L35–37 在未定义 SECTOR_SIZE 时取 (1 << SECTOR_SHIFT)。两缺省同时适用才由此算得 512 B。 | [191 旧第 277 行 uses.data 和原登记范围](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L277) · [L32–34 在未定义 SECTOR_SHIFT 时取 9，L35–37 在未定义 SECTOR_SIZE 时取 (1 << SECTOR_SHIFT)。两缺省同时适用才由此算得 512 B。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) · [192 L277 与参数核单的对应](facts-and-boundaries.yaml#L944) |

实参与形参按位置一一对应。 [191 四对实形参及两个缺省宏的表行](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L411-L418)

| 位置 | 实参 | 形参 | 数据和方向 | 固定入口 |
| --- | --- | --- | --- | --- |
| 1 | `dev` | `ata_dev_s *dev` | 由设备指针取端口、选 qc、写端口和设备到 qc，由 qc->dev 传给初始化。 | [直接调用的第 1 项实参 dev](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [函数定义的第 1 项形参 ata_dev_s *dev](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [端口、内部 qc、设备指针与先进入重置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L112-L117) · [ap 和 dev 的指针类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L592-L593) · [从 qc->dev 传入任务文件初始化](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1783) |
| 2 | `&tf` | `ata_tf_s *tf` | 取调用方局部 tf 的地址。重置初始化 qc->tf，返回后从 *tf 按值复制到 qc->tf。 | [直接调用的第 2 项实参 &tf](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [函数定义的第 2 项形参 ata_tf_s *tf](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [调用方局部 tf 声明及初始化实参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L128-L129) · [qc->tf 是 ata_tf_s 值字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L598) · [重置中初始化 qc->tf](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1783) · [从 *tf 按值复制至 qc->tf](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119) |
| 3 | `(void *)id` | `void *buf` | 把 id 转为 void * 传入，重置返回后保存该指针到 qc->buf。 | [直接调用的第 3 项实参 (void *)id](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [函数定义的第 3 项形参 void *buf](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [调用方的 id 形参类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126) · [qc->buf 的 void 指针类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L588) · [从 buf 向 qc->buf 保存指针](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L120) |
| 4 | `SECTOR_SIZE` | `size_t len` | 重置清零 nbytes，返回后将 len 写入 unsigned int nbytes。两个宏均取缺省时，len 为 512 B。 | [直接调用的第 4 项实参 SECTOR_SIZE](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [函数定义的第 4 项形参 size_t len](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [SECTOR_SHIFT 条件缺省 9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L34) · [SECTOR_SIZE 条件缺省移位式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L35-L37) · [重置将 qc->nbytes 与其它计数清零](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1778) · [nbytes 是 unsigned int](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L611) · [重置返回后由 len 覆盖 nbytes](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L121) |

先选内部 qc 并保存端口和设备，重置后写入 tf、buf、nbytes，再调用发命令函数。字段声明与重置赋值另有原行。 [先由 dev 选端口及内部 qc，保存 ap、dev 再重置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L112-L117) · [重置体：清零、设置 sect_size、初始化 tf 和 result_tf 两字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [重置返回后依原序写入 tf、buf、nbytes](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121) · [三个赋值之后调用 myos_ata_qc_issue](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L123) · [结构字段逐行入口](facts-and-boundaries.yaml#L951-L958) · [重置赋值逐行入口](facts-and-boundaries.yaml#L960-L964)

两个 `#ifndef` 都采用各自缺省时，长度为 `1 << 9`，即 512 B。 [第一个 #ifndef 与 SECTOR_SHIFT 的替换值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L34) · [第二个 #ifndef 与 SECTOR_SIZE 的替换式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L35-L37)

| 批次及原 ID | 有序原键 | 固定入口 |
| --- | --- | --- |
| `190::C01` | `C_ID, E05, B_SHIFT, B_SIZE` | [190 C01 的原行和键序](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L742-L751) · [191 所列 C01 与实际参数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L424) |
| `190::C03` | `C_QC, E08, C_ISSUE, C_ID, E05, L_STRUCT, B_SHIFT, B_SIZE` | [190 C03 的原行和键序](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L764-L777) · [191 所列 C03 与返回赋值](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L425) |

191 的 C_ID 别名可回到绑定原行。 [191 C_ID 的 *id010 使用行](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L911) · [191 C_ID 的 &id010 定义及四个实参用途](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L740)

## 第 192 批双图的范围与边样例

两图先冻结。本件头部 `graph_versions` 记录实际 Git Blob、SHA-256、字节数和以下范围。 [合同逐件和双图复读要求](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L261-L272)

| 192 图 | 证据键实际定义行 | 节点原行 | 边原行 |
| --- | --- | --- | --- |
| YAML | [192 YAML 中双图共用的证据键定义](facts-and-boundaries.yaml#L1090-L1105) | [192 YAML 图节点](facts-and-boundaries.yaml#L1114-L1126) | [192 YAML 图边](facts-and-boundaries.yaml#L1128-L1143) |
| DOT | [192 YAML 中双图共用的证据键定义](facts-and-boundaries.yaml#L1090-L1105) | [192 DOT 图节点](kernel-ata-taskfile-address-paths.dot#L203-L215) | [192 DOT 图边](kernel-ata-taskfile-address-paths.dot#L216-L231) |

| id | source | target | kind | condition | value_expr | case_ids | evidence_keys | 双图边原行 | 各键的定义和源窗 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `tf.retain_ctl_missing` | `drivers.ata.tf_ctl` | `drivers.ata.tf_high_after` | `model_retention` | `(flags & 1) != 0 且 ctl_present 为假` | `ctl_test = false，high_after = old_H` | `A03` | `FIXTURE, E05, HOB_SCOPE` | [192 tf.retain_ctl_missing 的 YAML 八字段](facts-and-boundaries.yaml#L1132) · [192 tf.retain_ctl_missing 的 DOT 八字段](kernel-ata-taskfile-address-paths.dot#L220) | [192 FIXTURE 定义原行](facts-and-boundaries.yaml#L1098) · [192 FIXTURE 八案原输入六列](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L233-L240) · [192 E05 定义原行](facts-and-boundaries.yaml#L1094) · [192 E05 外层测试 flags 与 ATA_TFLAG_LBA48 相与的结果，内层才测试 ioaddr->ctl_addr。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L269) · [192 HOB_SCOPE 定义原行](facts-and-boundaries.yaml#L1100) · [192 HOB_SCOPE 外层和内层守卫至闭合位置，三个 HOB 赋值局限在内层](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L281) |
| `tf.write_hob` | `drivers.ata.tf_ctl` | `drivers.ata.tf_high_after` | `static_assignment` | `(flags & 1) != 0 且 ctl_present 为真` | `依次赋 hob_lbal、hob_lbam、hob_lbah，高中低合读为 sample_H` | `A04, A05, A07, A08` | `FIXTURE, E05, E06, E07` | [192 tf.write_hob 的 YAML 八字段](facts-and-boundaries.yaml#L1133) · [192 tf.write_hob 的 DOT 八字段](kernel-ata-taskfile-address-paths.dot#L221) | [192 FIXTURE 定义原行](facts-and-boundaries.yaml#L1098) · [192 FIXTURE 八案原输入六列](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L233-L240) · [192 E05 定义原行](facts-and-boundaries.yaml#L1094) · [192 E05 外层测试 flags 与 ATA_TFLAG_LBA48 相与的结果，内层才测试 ioaddr->ctl_addr。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L269) · [192 E06 定义原行](facts-and-boundaries.yaml#L1095) · [192 E06 这三个赋值依次把 lbal_addr、lbam_addr、lbah_addr 的读数写入 hob_lbal、hob_lbam、hob_lbah。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L273-L275) · [192 E07 定义原行](facts-and-boundaries.yaml#L1096) · [192 E07 hob_lbal、hob_lbam、hob_lbah 的声明类型均为 u8。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L512-L514) |

声明与操作表入口边的案集为空。场景边的案集按 A01 至 A08 原顺序由 flags、控制地址和各路径求得。 [八案原输入](facts-and-boundaries.yaml#L992-L999)
