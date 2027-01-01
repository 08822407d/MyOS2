---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-TASKFILE-ADDRESS-192
batch: 192
record_type: bounded_source_model_manifest
evidence_class: 固定 Git、本人 GitHub GET 回读及六件成品字节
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
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot
- facts-and-boundaries.yaml
- kernel-ata-taskfile-address-paths.dot
- evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md
- agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- kernel-ata-taskfile-address.md
- deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
input_versions:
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
      data: 原入口只取回范围和样例
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463
    - source: E191
      lines:
      - 460
      - 460
      data: 191 count.retain 的全部字段及键链接
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L460
    - source: E191
      lines:
      - 461
      - 461
      data: 191 count.write 的全部字段及键链接
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L461
    - source: E191
      lines:
      - 460
      - 460
      data: 191 count.retain 的证据原行
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L460
    - source: E191
      lines:
      - 461
      - 461
      data: 191 count.write 的证据原行
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L461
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
      - 992
      - 992
      data: 七项补正、八案两路、对照、统计与 YAML 图
      url: facts-and-boundaries.yaml#L992
    - source: FY
      lines:
      - 1030
      - 1030
      data: 最终七项合计
      url: facts-and-boundaries.yaml#L1030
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
      data: A03／A04 的单一改动及地址结果
      url: facts-and-boundaries.yaml#L1033
    - source: FY
      lines:
      - 1034
      - 1034
      data: A02 替换独立对照与计数范围
      url: facts-and-boundaries.yaml#L1034
    - source: FY
      lines:
      - 1042
      - 1049
      data: 八案等值条件核算
      url: facts-and-boundaries.yaml#L1042-L1049
    - source: FY
      lines:
      - 938
      - 944
      data: 七条补正登记
      url: facts-and-boundaries.yaml#L938-L944
    - source: FY
      lines:
      - 946
      - 949
      data: 四实参与对应数据流向
      url: facts-and-boundaries.yaml#L946-L949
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
    - source: DOT
      lines:
      - 203
      - 203
      data: 对应的 DOT 图
      url: kernel-ata-taskfile-address-paths.dot#L203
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
      - 1250
      - 1250
      data: 192 YAML 图的 Git Blob 短 12
      url: evidence.md#L1250
    - source: EV
      lines:
      - 1251
      - 1251
      data: 192 YAML 图的 SHA-256 短 12
      url: evidence.md#L1251
    - source: EV
      lines:
      - 1252
      - 1252
      data: 192 YAML 图的 字节数
      url: evidence.md#L1252
    - source: EV
      lines:
      - 1287
      - 1287
      data: 192 DOT 图的 Git Blob 短 12
      url: evidence.md#L1287
    - source: EV
      lines:
      - 1288
      - 1288
      data: 192 DOT 图的 SHA-256 短 12
      url: evidence.md#L1288
    - source: EV
      lines:
      - 1289
      - 1289
      data: 192 DOT 图的 字节数
      url: evidence.md#L1289
    - source: EV
      lines:
      - 1537
      - 1537
      data: 192 tf.retain_ctl_missing 八字段、案集和键定义链接
      url: evidence.md#L1537
    - source: EV
      lines:
      - 1538
      - 1538
      data: 192 tf.write_hob 八字段、案集和键定义链接
      url: evidence.md#L1538
    - source: EV
      lines:
      - 1356
      - 1356
      data: 八个正式短窗、补正证据与两张图的实测
      url: evidence.md#L1356
    - source: EV
      lines:
      - 1492
      - 1524
      data: 四实参与七个源码区间的证据
      url: evidence.md#L1492-L1524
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
      - 95
      - 98
      data: 191 原件 identity 发表物理行
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L95-L98
    - source: R191
      lines:
      - 176
      - 184
      data: 191 原件 decisions 发表物理行
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L176-L184
    - source: R191
      lines:
      - 238
      - 251
      data: 191 原件 R190-01 发表物理行
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L238-L251
    - source: R191
      lines:
      - 253
      - 255
      data: 191 原件 R190-02 发表物理行
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L253-L255
    - source: R191
      lines:
      - 257
      - 259
      data: 191 原件 R190-03 发表物理行
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L257-L259
    - source: R191
      lines:
      - 263
      - 265
      data: 191 原件 R191-01 发表物理行
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L263-L265
    - source: R191
      lines:
      - 267
      - 269
      data: 191 原件 R191-02 发表物理行
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L267-L269
    - source: R191
      lines:
      - 77
      - 87
      data: X15 采纳、正式与技术裁定及开放项
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L77-L87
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
      - 101
      data: 同发表检查点、历史计数和后继入口
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L80-L101
    - source: K192
      lines:
      - 103
      - 114
      data: 同轮历史判闭及 192 首次发令的标记
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L103-L114
    - source: K192
      lines:
      - 80
      - 101
      data: 同轮已发表检查点与 192 入口
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L80-L101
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
      - 2
      - 16
      data: 正式合同任务、设计实例和发表职责
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L2-L16
    - source: I262
      lines:
      - 265
      - 272
      data: 六件、独审和成品复读要求
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L265-L272
    - source: I262
      lines:
      - 276
      - 283
      data: 历史项及作者首次 G00 与发表后 G04
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L276-L283
    - source: I262
      lines:
      - 196
      - 203
      data: 合同双起点判闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L196-L203
    - source: I262
      lines:
      - 209
      - 219
      data: 合同逐项判闭条件
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L209-L219
    - source: I262
      lines:
      - 276
      - 276
      data: 历史闭项和两笔新技术待证的合同
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L276
    - source: I262
      lines:
      - 280
      - 283
      data: 同轮发表、作者首次初检及阶段
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L280-L283
    - source: I262
      lines:
      - 281
      - 285
      data: 各席接收、运行边界与署名
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L281-L285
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
      - 15
      - 32
      data: P1 输出与 P2 正式短窗
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L32
    - source: PROTO
      lines:
      - 55
      - 65
      data: P6 的实数及回源规则
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65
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
      - 41
      - 41
      data: 固定 time flags 的逐字金丝雀
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41
    - source: F
      lines:
      - 41
      - 41
      data: time flags 原句
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41
  P:
    path: mykernel/debug/panic.c
    version_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    identity_lines:
    - 36
    uses:
    - source: P
      lines:
      - 79
      - 79
      data: 固定 time panic 的逐字金丝雀
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79
    - source: P
      lines:
      - 79
      - 79
      data: time panic 原句
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79
  FH:
    path: mykernel/scripts/options_flags.cmake
    version_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    sha256_short12: fb42dce04a4a
    bytes: 2546
    identity_lines:
    - 38
    uses:
    - source: FH
      lines:
      - 40
      - 40
      data: 历史 source-master flags 的逐字金丝雀
      url: https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40
    - source: FH
      lines:
      - 40
      - 40
      data: 历史 master flags 原句
      url: https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40
  PH:
    path: mykernel/debug/panic.c
    version_short12: e8e60cd19540
    blob_short12: a66882bf491d
    sha256_short12: 45f2862ffa29
    bytes: 6476
    identity_lines:
    - 36
    uses:
    - source: PH
      lines:
      - 79
      - 79
      data: 历史 source-master panic 的逐字金丝雀
      url: https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79
    - source: PH
      lines:
      - 79
      - 79
      data: 历史 master panic 原句
      url: https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79
  FD:
    path: mykernel/scripts/options_flags.cmake
    version_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity_lines:
    - 39
    - 58
    uses:
    - source: FD
      lines:
      - 41
      - 41
      data: 实时 direct master flags 的逐字金丝雀
      url: https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41
    - source: FD
      lines:
      - 41
      - 41
      data: direct master flags 原句
      url: https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41
  PD:
    path: mykernel/debug/panic.c
    version_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    identity_lines:
    - 36
    uses:
    - source: PD
      lines:
      - 79
      - 79
      data: 实时 direct master panic 的逐字金丝雀
      url: https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79
    - source: PD
      lines:
      - 79
      - 79
      data: direct master panic 原句
      url: https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79
  CONV:
    path: agent-workspace/conventions.md
    version_short12: 5390b44ae1b7
    blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    identity_lines:
    - 1
    - 6
    uses:
    - source: CONV
      lines:
      - 6
      - 6
      data: 启动自检原句
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/conventions.md#L6
  MD:
    path: kernel-ata-taskfile-address.md
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: a55c1942af6d
    sha256_short12: 992a0aa670fa
    bytes: 32369
    identity_lines:
    - 2
    - 4
    - 6
    - 8
    - 9
    - 10
    - 11
    uses:
    - source: MD
      lines:
      - 617
      - 617
      data: 正文和最终地址表
      url: kernel-ata-taskfile-address.md#L617
    - source: MD
      lines:
      - 629
      - 654
      data: 正文的原值、最终地址及七项合计
      url: kernel-ata-taskfile-address.md#L629-L654
  DEFER:
    path: deferred-findings.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 58841c9fb573
    sha256_short12: b01ced01cebc
    bytes: 156313
    identity_lines:
    - 1
    - 3
    - 5
    - 7
    - 8
    - 9
    - 10
    uses:
    - source: DEFER
      lines:
      - 717
      - 717
      data: 历史 23 笔签闭、两笔待独审文档及 42 笔技术待证
      url: deferred-findings.yaml#L717
    - source: DEFER
      lines:
      - 713
      - 714
      data: 两个待审完整 ID
      url: deferred-findings.yaml#L713-L714
    - source: DEFER
      lines:
      - 717
      - 723
      data: 本批三组台账据实重数
      url: deferred-findings.yaml#L717-L723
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
      data: 原索引来源登记
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L184
    - source: M191
      lines:
      - 743
      - 743
      data: 原索引正文入口
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L743
    - source: M191
      lines:
      - 674
      - 675
      data: 旧索引正确的版本表行
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L674-L675
  D191:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
    version_short12: bca848e9ff22
    blob_short12: d4d815625f1d
    sha256_short12: e15fc8599a69
    bytes: 111371
    identity_lines:
    - 1
    - 3
    - 5
    - 7
    - 8
    - 9
    uses:
    - source: D191
      lines:
      - 272
      - 275
      data: 191 作者当时的 D00 和历史计数
      url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L272-L275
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
      - 597
      - 610
      data: 工作令第 31 条及分工
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L597-L610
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
      - 294
      - 302
      data: 261 历史署名、旧暂停与恢复流程
      url: https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L294-L302
  R190:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
    version_short12: fd514e880535
    blob_short12: 5c9b2e4223ce
    sha256_short12: a7b09902a249
    bytes: 28564
    identity_lines:
    - 2
    - 4
    - 8
    - 28
    - 93
    - 94
    uses:
    - source: R190
      lines:
      - 77
      - 94
      data: 190 具名采纳及原签署起点
      url: https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L77-L94
  K190:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md
    version_short12: fd514e880535
    blob_short12: d428ac464ce3
    sha256_short12: 1696cf70dfa9
    bytes: 7974
    identity_lines:
    - 2
    - 4
    - 8
    - 30
    uses:
    - source: K190
      lines:
      - 78
      - 99
      data: 190 检查点与历史七批停止位置
      url: https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md#L78-L99
  G63:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    version_short12: 5390b44ae1b7
    blob_short12: 2dd70d822b3b
    sha256_short12: a60f26834a71
    bytes: 6281
    identity_lines:
    - 2
    uses:
    - source: G63
      lines:
      - 30
      - 69
      data: 暂态先核效果及回读
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L30-L69
  G28:
    path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
    version_short12: 5390b44ae1b7
    blob_short12: 9a8b0d039cef
    sha256_short12: 3c4665950f27
    bytes: 3392
    identity_lines:
    - 2
    uses:
    - source: G28
      lines:
      - 27
      - 45
      data: 独审和后继发表的同轮顺序
      url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L27-L45
phase: 2
read_channel: mixed
read_channel_detail: 固定 Git 原字节及本人 GitHub GET，讨论按三个端点全分页。
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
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
branch_canary_P9_7_live_exclusivity: NOT_SATISFIED_IDENTICAL_BLOBS
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
P6_by_file:
  MANIFEST.md: 0
  kernel-ata-taskfile-address.md: 0
  facts-and-boundaries.yaml: 0
  kernel-ata-taskfile-address-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 8
r191_01_direct_sources:
  old_fact_version:
    source: E191
    lines:
    - 265
    - 269
    data: 191 YAML 图的 Git Blob、SHA-256、字节数
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L269
  old_dot_version:
    source: E191
    lines:
    - 279
    - 283
    data: 191 DOT 图的 Git Blob、SHA-256、字节数
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L279-L283
  old_evidence_range_table:
    source: E191
    lines:
    - 451
    - 454
    data: 191 证据件双图的实际取数范围表
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L451-L454
  old_yaml_keys:
    source: Y191
    lines:
    - 898
    - 913
    data: 191 YAML 的证据键定义和 C_ID 别名行
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L898-L913
  old_C_ID_anchor:
    source: Y191
    lines:
    - 740
    - 740
    data: 191 C_ID 绑定锚
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L740
  old_yaml_nodes:
    source: Y191
    lines:
    - 1169
    - 1183
    data: 191 YAML 图的 15 个节点
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1169-L1183
  old_yaml_edges:
    source: Y191
    lines:
    - 1185
    - 1201
    data: 191 YAML 图的 17 条边
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1185-L1201
  old_dot_nodes:
    source: T191
    lines:
    - 125
    - 139
    data: 191 DOT 图的 15 个节点
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L125-L139
  old_dot_edges:
    source: T191
    lines:
    - 140
    - 156
    data: 191 DOT 图的 17 条边
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L140-L156
  old_evidence_samples:
    source: E191
    lines:
    - 458
    - 461
    data: 191 两样例边的八字段及有序案、键
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L458-L461
  old_yaml_retain:
    source: Y191
    lines:
    - 1195
    - 1195
    data: 191 count.retain 的 YAML 原边
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1195
  old_dot_retain:
    source: T191
    lines:
    - 150
    - 150
    data: 191 count.retain 的 DOT 原边
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L150
  old_yaml_write:
    source: Y191
    lines:
    - 1196
    - 1196
    data: 191 count.write 的 YAML 原边
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1196
  old_dot_write:
    source: T191
    lines:
    - 151
    - 151
    data: 191 count.write 的 DOT 原边
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L151
  old_evidence_retain:
    source: E191
    lines:
    - 460
    - 460
    data: 191 count.retain 的证据原行
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L460
  old_evidence_write:
    source: E191
    lines:
    - 461
    - 461
    data: 191 count.write 的证据原行
    url: https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L461
r192_graph_direct_sources:
  versions:
    YAML:
      blob_short12:
        source: EV
        lines:
        - 1250
        - 1250
        data: 192 YAML 图的 Git Blob 短 12
        url: evidence.md#L1250
      sha256_short12:
        source: EV
        lines:
        - 1251
        - 1251
        data: 192 YAML 图的 SHA-256 短 12
        url: evidence.md#L1251
      bytes:
        source: EV
        lines:
        - 1252
        - 1252
        data: 192 YAML 图的 字节数
        url: evidence.md#L1252
    DOT:
      blob_short12:
        source: EV
        lines:
        - 1287
        - 1287
        data: 192 DOT 图的 Git Blob 短 12
        url: evidence.md#L1287
      sha256_short12:
        source: EV
        lines:
        - 1288
        - 1288
        data: 192 DOT 图的 SHA-256 短 12
        url: evidence.md#L1288
      bytes:
        source: EV
        lines:
        - 1289
        - 1289
        data: 192 DOT 图的 字节数
        url: evidence.md#L1289
  ranges:
    yaml_keys:
      source: FY
      lines:
      - 1090
      - 1105
      data: 192 YAML 中双图共用的证据键定义
      url: facts-and-boundaries.yaml#L1090-L1105
    yaml_nodes:
      source: FY
      lines:
      - 1114
      - 1126
      data: 192 YAML 图节点
      url: facts-and-boundaries.yaml#L1114-L1126
    yaml_edges:
      source: FY
      lines:
      - 1128
      - 1143
      data: 192 YAML 图边
      url: facts-and-boundaries.yaml#L1128-L1143
    dot_nodes:
      source: DOT
      lines:
      - 203
      - 215
      data: 192 DOT 图节点
      url: kernel-ata-taskfile-address-paths.dot#L203-L215
    dot_edges:
      source: DOT
      lines:
      - 216
      - 231
      data: 192 DOT 图边
      url: kernel-ata-taskfile-address-paths.dot#L216-L231
  samples:
    tf.retain_ctl_missing:
      yaml:
        source: FY
        lines:
        - 1132
        - 1132
        data: 192 tf.retain_ctl_missing 的 YAML 八字段
        url: facts-and-boundaries.yaml#L1132
      dot:
        source: DOT
        lines:
        - 220
        - 220
        data: 192 tf.retain_ctl_missing 的 DOT 八字段
        url: kernel-ata-taskfile-address-paths.dot#L220
      evidence:
        source: EV
        lines:
        - 1537
        - 1537
        data: 192 tf.retain_ctl_missing 八字段、案集和键定义链接
        url: evidence.md#L1537
    tf.write_hob:
      yaml:
        source: FY
        lines:
        - 1133
        - 1133
        data: 192 tf.write_hob 的 YAML 八字段
        url: facts-and-boundaries.yaml#L1133
      dot:
        source: DOT
        lines:
        - 221
        - 221
        data: 192 tf.write_hob 的 DOT 八字段
        url: kernel-ata-taskfile-address-paths.dot#L221
      evidence:
        source: EV
        lines:
        - 1538
        - 1538
        data: 192 tf.write_hob 八字段、案集和键定义链接
        url: evidence.md#L1538
published_191_review_original:
  reviewer: MYOS2-LEAD-002-CODEX-REVIEW-191
  reviewer_task_id: 01a26f2c-6447-7380-8146-0994b018ce37
  original_sha256_short12: bf5ccb9b97eb
  original_bytes: 30728
  published_original_starts: 89
  mapped_original_to_published:
    identity:
      original_lines:
      - 7
      - 10
      published_lines:
      - 95
      - 98
      range_sha256_short12: b106ba084dd9
      source:
        source: R191
        lines:
        - 95
        - 98
        data: 191 原件 identity 发表物理行
        url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L95-L98
    decisions:
      original_lines:
      - 88
      - 96
      published_lines:
      - 176
      - 184
      range_sha256_short12: 3913ec2623b7
      source:
        source: R191
        lines:
        - 176
        - 184
        data: 191 原件 decisions 发表物理行
        url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L176-L184
    R190-01:
      original_lines:
      - 150
      - 163
      published_lines:
      - 238
      - 251
      range_sha256_short12: d27e0556c0b5
      source:
        source: R191
        lines:
        - 238
        - 251
        data: 191 原件 R190-01 发表物理行
        url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L238-L251
    R190-02:
      original_lines:
      - 165
      - 167
      published_lines:
      - 253
      - 255
      range_sha256_short12: 2bdfd3678584
      source:
        source: R191
        lines:
        - 253
        - 255
        data: 191 原件 R190-02 发表物理行
        url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L253-L255
    R190-03:
      original_lines:
      - 169
      - 171
      published_lines:
      - 257
      - 259
      range_sha256_short12: 8149565c2f68
      source:
        source: R191
        lines:
        - 257
        - 259
        data: 191 原件 R190-03 发表物理行
        url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L257-L259
    R191-01:
      original_lines:
      - 175
      - 177
      published_lines:
      - 263
      - 265
      range_sha256_short12: 46f886d14f18
      source:
        source: R191
        lines:
        - 263
        - 265
        data: 191 原件 R191-01 发表物理行
        url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L263-L265
    R191-02:
      original_lines:
      - 179
      - 181
      published_lines:
      - 267
      - 269
      range_sha256_short12: c05aa0f669b9
      source:
        source: R191
        lines:
        - 267
        - 269
        data: 191 原件 R191-02 发表物理行
        url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L267-L269
  adoption:
    source: R191
    lines:
    - 77
    - 87
    data: X15 采纳、正式与技术裁定及开放项
    url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L77-L87
  checkpoint:
    source: K192
    lines:
    - 80
    - 101
    data: 同发表检查点、历史计数和后继入口
    url: https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L80-L101
artifact_versions:
  kernel-ata-taskfile-address.md:
    blob_short12: a55c1942af6d
    sha256_short12: 992a0aa670fa
    bytes: 32369
  facts-and-boundaries.yaml:
    blob_short12: 80fd805da469
    sha256_short12: 51c0c356e0ed
    bytes: 87001
  kernel-ata-taskfile-address-paths.dot:
    blob_short12: 3276b5282aed
    sha256_short12: a96da15ae75c
    bytes: 14168
  deferred-findings.yaml:
    blob_short12: 58841c9fb573
    sha256_short12: b01ced01cebc
    bytes: 156313
  evidence.md:
    blob_short12: 7c2c7fc9216d
    sha256_short12: f5d1535990e5
    bytes: 80650
personal_reception:
  project_rules: 16
  rule_entries: 28
  last_work_order_line: 610
  MA: 1.1-r10.359 共用 01–14、16 全文及配套
  Mne: 任务局部接收、交接、命名
  read_ledger_sha256_short12: 47e861b807ba
G00: PASS
G00_at: '2026-12-13T20:05:52+08:00'
additional_fixed_GET_at:
- '2026-12-13T20:13:51+08:00'
- '2026-12-13T20:13:58+08:00'
exec_parent_short12: bca848e9ff22
exec_parent_items: 2476
D00:
- R191-01
- R191-02
mainline_acceptance: PENDING
G04: PENDING_POST_PUBLICATION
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

# 第 192 批 · ATA 任务文件地址

八案经两种算法复算相合。四案发生 HOB 高位赋值，四案保留高位旧值，四案的两种地址相等。两项 191 文档补正保持 OPEN，等待独审。 [最终七项合计](facts-and-boundaries.yaml#L1030) · [两个待审完整 ID](deferred-findings.yaml#L713-L714)

## 六件取件目录

| 成品 | 内容入口 | 字节 | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | --- | --- | --- |
| `MANIFEST.md` | 本页，合同、两图、总表及历史入口 | 本件 | 本件 | 本件 |
| `kernel-ata-taskfile-address.md` | [正文和最终地址表](kernel-ata-taskfile-address.md#L617) | 32369 | `a55c1942af6d` | `992a0aa670fa` |
| `facts-and-boundaries.yaml` | [七项补正、八案两路、对照、统计与 YAML 图](facts-and-boundaries.yaml#L992) | 87001 | `80fd805da469` | `51c0c356e0ed` |
| `kernel-ata-taskfile-address-paths.dot` | [对应的 DOT 图](kernel-ata-taskfile-address-paths.dot#L203) | 14168 | `3276b5282aed` | `a96da15ae75c` |
| `deferred-findings.yaml` | [历史 23 笔签闭、两笔待独审文档及 42 笔技术待证](deferred-findings.yaml#L717) | 156313 | `58841c9fb573` | `b01ced01cebc` |
| `evidence.md` | [八个正式短窗、补正证据与两张图的实测](evidence.md#L1356) | 80650 | `7c2c7fc9216d` | `f5d1535990e5` |

## 八案及七项合计

| 口径 | cases | ctl_tests | hob_writes | hob_retains | equal_value_hob_writes | equal_addresses | lba48_over_28bit | 直接取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| source_route | 8 | 5 | 4 | 4 | 2 | 4 | 4 | [source_route 的实际合计键](facts-and-boundaries.yaml#L1028) |
| format_route | 8 | 5 | 4 | 4 | 2 | 4 | 4 | [format_route 的实际合计键](facts-and-boundaries.yaml#L1029) |
| final | 8 | 5 | 4 | 4 | 2 | 4 | 4 | [final 的实际合计键](facts-and-boundaries.yaml#L1030) |

A03／A04 与 A02 的设备字节替换对照分别列出，两种解码的等值条件已经逐案代入。 [A03／A04 的单一改动及地址结果](facts-and-boundaries.yaml#L1033) · [A02 替换独立对照与计数范围](facts-and-boundaries.yaml#L1034) · [八案等值条件核算](facts-and-boundaries.yaml#L1042-L1049) · [正文的原值、最终地址及七项合计](kernel-ata-taskfile-address.md#L629-L654)

<a id="r191-01-direct"></a>

## R191-01 旧双图直接入口

来源登记 `r191_01_direct_sources` 与本段均可独立直达已发表原行。 [原索引来源登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L184) · [原索引正文入口](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L743) · [原入口只取回范围和样例](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463) · [旧索引正确的版本表行](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L674-L675) · [191 原件 R191-01 发表物理行](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L263-L265) · [合同双起点判闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L196-L203)

| 191 图 | 字节 | Git Blob 短 12 | SHA-256 短 12 | 原版本行 |
| --- | --- | --- | --- | --- |
| YAML | 112623 | `fb89d8504415` | `0675824dbef9` | [191 YAML 图的 Git Blob、SHA-256、字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L269) |
| DOT | 11384 | `642952c8540a` | `67db02498c69` | [191 DOT 图的 Git Blob、SHA-256、字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L279-L283) |

| 191 图 | 定义与别名 | 节点原行 | 边原行 |
| --- | --- | --- | --- |
| YAML | [191 YAML 的证据键定义和 C_ID 别名行](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L898-L913) · [191 C_ID 绑定锚](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L740) | [191 YAML 图的 15 个节点](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1169-L1183) | [191 YAML 图的 17 条边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1185-L1201) |
| DOT | [191 YAML 的证据键定义和 C_ID 别名行](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L898-L913) | [191 DOT 图的 15 个节点](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L125-L139) | [191 DOT 图的 17 条边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L140-L156) |

| 191 的例边 | YAML 八字段 | DOT 八字段 | 证据中案序与键链接 |
| --- | --- | --- | --- |
| `count.retain` | [191 count.retain 的 YAML 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1195) | [191 count.retain 的 DOT 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L150) | [191 count.retain 的全部字段及键链接](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L460) |
| `count.write` | [191 count.write 的 YAML 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1196) | [191 count.write 的 DOT 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L151) | [191 count.write 的全部字段及键链接](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L461) |

[191 证据件双图的实际取数范围表](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L451-L454) · [191 两样例边的八字段及有序案、键](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L458-L461)

## 第 192 批双图直接入口

| 图 | 证据头实测版本 | 原成品取数 |
| --- | --- | --- |
| YAML | [192 YAML 图的 Git Blob 短 12](evidence.md#L1250) · [192 YAML 图的 SHA-256 短 12](evidence.md#L1251) · [192 YAML 图的 字节数](evidence.md#L1252) | [192 YAML 中双图共用的证据键定义](facts-and-boundaries.yaml#L1090-L1105) · [192 YAML 图节点](facts-and-boundaries.yaml#L1114-L1126) · [192 YAML 图边](facts-and-boundaries.yaml#L1128-L1143) |
| DOT | [192 DOT 图的 Git Blob 短 12](evidence.md#L1287) · [192 DOT 图的 SHA-256 短 12](evidence.md#L1288) · [192 DOT 图的 字节数](evidence.md#L1289) | [192 YAML 中双图共用的证据键定义](facts-and-boundaries.yaml#L1090-L1105) · [192 DOT 图节点](kernel-ata-taskfile-address-paths.dot#L203-L215) · [192 DOT 图边](kernel-ata-taskfile-address-paths.dot#L216-L231) |

| 例边 | YAML 与 DOT | 证据件复读行 |
| --- | --- | --- |
| `tf.retain_ctl_missing` | [192 tf.retain_ctl_missing 的 YAML 八字段](facts-and-boundaries.yaml#L1132) · [192 tf.retain_ctl_missing 的 DOT 八字段](kernel-ata-taskfile-address-paths.dot#L220) | [192 tf.retain_ctl_missing 八字段、案集和键定义链接](evidence.md#L1537) |
| `tf.write_hob` | [192 tf.write_hob 的 YAML 八字段](facts-and-boundaries.yaml#L1133) · [192 tf.write_hob 的 DOT 八字段](kernel-ata-taskfile-address-paths.dot#L221) | [192 tf.write_hob 八字段、案集和键定义链接](evidence.md#L1538) |

## 第 191 批补正判闭和历史台账

R191-02 的七处原用途、实际来源、单项贡献与四实参核单已逐行编入事实和证据件。 [七条补正登记](facts-and-boundaries.yaml#L938-L944) · [四实参与对应数据流向](facts-and-boundaries.yaml#L946-L949) · [四实参与七个源码区间的证据](evidence.md#L1492-L1524) · [191 原件 R191-02 发表物理行](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L267-L269) · [合同逐项判闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L209-L219)

191 的正式裁定为 `RETURN_DOCUMENTATION`，技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`。历史文档签闭为 20 + 3，技术待证为 40 条原记录及两条新记录。两项 191 文档补正已补待独审。 [191 原件 decisions 发表物理行](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L176-L184) · [X15 采纳、正式与技术裁定及开放项](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L77-L87) · [同发表检查点、历史计数和后继入口](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L80-L101) · [191 作者当时的 D00 和历史计数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L272-L275) · [本批三组台账据实重数](deferred-findings.yaml#L717-L723) · [历史闭项和两笔新技术待证的合同](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L276)

## 本人接收、初检及使用边界

本人首次 G00 在上海时间 2026-12-13T20:05:52+08:00 完成。lead／exec／time／direct master 为 5390b44ae1b7／bca848e9ff22／a039d9803ade／265f8a5a04cd。完整 ref、2,476 个既有执行非树条目、空目录与单写锁均核对。补充 GET 逐一核四个提交对象和九件固定 Contents，与 Git 对象相合。PR 16 为 Open/Ready，PR 17 为 Open/Draft。顶评／评审／行评分别为 29／1／0 和 385／30／0。三类均读到首空页。192 发令唯一，实际绑定作者交付标记零命中。 [同轮发表、作者首次初检及阶段](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L280-L283) · [同轮已发表检查点与 192 入口](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L80-L101) · [262 正式发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7671822174) · [191 作者原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7671380004)

金丝雀逐字比较在上海时间 2026-12-13T20:13:55+08:00 至 2026-12-13T20:13:55+08:00 从固定 Git 原字节逐物理行等值计算。time 与历史 source-master 两处均本侧一条、对侧零条。direct master 两处与 time 同 Blob，P9.7 的实时排他条件不成立。实时身份依据完整 ref 与提交对象。 [time flags 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [历史 master flags 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [direct master flags 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [time panic 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 master panic 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [direct master panic 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

本人接收现行 16 项项目规范、MyOS2 已采用的 MA 共用 1.1-r10.359 十五条全文及配套、Mnemosyne 任务局部接收与命名。191 的 261、190 采纳及原七批停点按固定历史阅读。Owner 本次恢复五批，192 已由 X15 单独派单。完整本地 P9、项目程序和脚本、预处理、编译、链接、Graphviz、VM、真实 I/O、安全测试及项目运行均为 `NOT_RUN`。发表后 G04 由作者本人另行核回。 [工作令第 31 条及分工](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L597-L610) · [各席接收、运行边界与署名](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L281-L285) · [261 历史署名、旧暂停与恢复流程](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L294-L302) · [190 具名采纳及原签署起点](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L77-L94) · [190 检查点与历史七批停止位置](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md#L78-L99) · [暂态先核效果及回读](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L30-L69) · [独审和后继发表的同轮顺序](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L27-L45)
