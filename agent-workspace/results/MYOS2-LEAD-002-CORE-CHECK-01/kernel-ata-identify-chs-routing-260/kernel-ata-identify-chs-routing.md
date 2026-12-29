---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260
batch: 260
phase: 2
record_type: ata_identify_chs_main_calculation
evidence_class: 固定原文与普通识别字静态分析
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- mykernel/include/linux/drivers/ata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/libata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/drivers/ata/libata.h
- mykernel/drivers/ata/myos_libata.c
- agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing-paths.dot
status: final
open_questions:
- 四项文档补证及有关集合待具名独审。
- MyOS2:260:U260-01 待指定构建、同次 ATA 识别与分路采用的直接原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-29T20:10:21.010121+08:00'
sample_return:
  ordinal: 884
  physical: 885
  utc: '2026-12-29T12:10:17.567Z'
  sha256_short12: b36bfee82d9c
sample_sha256_short12: 0a94bd3067d6
P13:
  native:
    ordinal: 885
    physical: 886
    utc: '2026-12-29T12:10:17.567Z'
    sha256_short12: b9013c6ad48a
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 126961
  - 125493
  - 0
  - 304
  - 196
  - 127265
  total:
  - 34300434
  - 33740828
  - 0
  - 85897
  - 15260
  - 34386331
  peak_native:
    ordinal: 634
    physical: 635
    utc: '2026-12-29T11:55:21.450Z'
    sha256_short12: c1dd85ee2f7e
  peak_last:
  - 449400
  - 448533
  - 0
  - 579
  - 101
  - 449979
  peak_total:
  - 31181692
  - 30743565
  - 0
  - 51161
  - 9272
  - 31232853
  context_window: 475000
normalized_signature_short12: 6b598335e780
signature_file_short12: 0486f4040dab
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
compilation: NOT_RUN
preprocessing: NOT_RUN
linking: NOT_RUN
bytecode_inspection: NOT_RUN
graphviz: NOT_RUN
simulation: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
source_uses:
  Q01:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: ata_id_is_ata
    used_at: W0 bit15 比较
    lines:
    - 557
    - 557
    byte_range:
    - 18033
    - 18102
    five:
    - 69
    - 1
    - 0
    - 3
    - 8b53b55385e2
    definition:
    - 557
    - 557
  Q02:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: ata_id_removable
    used_at: W0 bit7 原权
    lines:
    - 562
    - 562
    byte_range:
    - 18377
    - 18440
    five:
    - 63
    - 1
    - 0
    - 2
    - 01d538c20c7f
    definition:
    - 562
    - 562
  Q03:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: ata_id_cdb_intr
    used_at: W0 bits6:5 比较
    lines:
    - 586
    - 586
    byte_range:
    - 19255
    - 19324
    five:
    - 69
    - 1
    - 0
    - 3
    - 78ddd0f908c2
    definition:
    - 586
    - 586
  Q04:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: ata_id_has_dma
    used_at: W49 bit8 原权
    lines:
    - 559
    - 559
    byte_range:
    - 18168
    - 18234
    five:
    - 66
    - 1
    - 0
    - 3
    - 261b72272dc8
    definition:
    - 559
    - 559
  Q05:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: ata_id_has_lba
    used_at: W49 bit9 原权
    lines:
    - 558
    - 558
    byte_range:
    - 18102
    - 18168
    five:
    - 66
    - 1
    - 0
    - 3
    - 47f6df956cfb
    definition:
    - 558
    - 558
  Q06:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: ata_id_iordy_disable
    used_at: W49 bit10 原权
    lines:
    - 573
    - 573
    byte_range:
    - 18834
    - 18906
    five:
    - 72
    - 1
    - 0
    - 2
    - 1f02b6f5d4e1
    definition:
    - 573
    - 573
  Q07:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: ata_id_has_iordy
    used_at: W49 bit11 原权
    lines:
    - 574
    - 574
    byte_range:
    - 18906
    - 18975
    five:
    - 69
    - 1
    - 0
    - 3
    - d4d18d1eeccf
    definition:
    - 574
    - 574
  Q08:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: ata_dev_configure
    used_at: 配置函数绑定同一设备 id
    lines:
    - 224
    - 224
    byte_range:
    - 5570
    - 5596
    five:
    - 26
    - 1
    - 0
    - 1
    - 64bb4faeb5fa
    definition:
    - 220
    - 490
    definition_five:
    - 7971
    - 271
    - 0
    - 486
    - bc0278f30447
  Q09:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: ata_dev_configure
    used_at: W49 真假及 LBA 调用实参
    lines:
    - 351
    - 352
    byte_range:
    - 9230
    - 9291
    five:
    - 61
    - 2
    - 0
    - 5
    - 32e7e3b3c8f2
    definition:
    - 220
    - 490
    definition_five:
    - 7971
    - 271
    - 0
    - 486
    - bc0278f30447
  Q10:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: ata_dev_configure
    used_at: 否则调用 CHS
    lines:
    - 355
    - 357
    byte_range:
    - 9317
    - 9360
    five:
    - 43
    - 3
    - 0
    - 7
    - e76c2bd4fe36
    definition:
    - 220
    - 490
    definition_five:
    - 7971
    - 271
    - 0
    - 486
    - bc0278f30447
  Q11:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: ata_dev_config_chs
    used_at: CHS 内局部 id 与校验器调用
    lines:
    - 183
    - 185
    byte_range:
    - 4555
    - 4619
    five:
    - 64
    - 3
    - 0
    - 2
    - 90f0a5b46b28
    definition:
    - 181
    - 204
    definition_five:
    - 628
    - 24
    - 0
    - 39
    - 381350f3cf47
  Q12:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: ata_id_current_chs_valid
    used_at: 五条件独立求值并短路
    lines:
    - 943
    - 947
    byte_range:
    - 29797
    - 30104
    five:
    - 307
    - 5
    - 0
    - 28
    - 2b0255febd66
    definition:
    - 939
    - 948
    definition_five:
    - 573
    - 10
    - 0
    - 36
    - 354de696a414
  Q13:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: ata_dev_config_chs
    used_at: 当前几何三个实参源和写入序
    lines:
    - 187
    - 189
    byte_range:
    - 4661
    - 4742
    five:
    - 81
    - 3
    - 0
    - 6
    - c969080c0958
    definition:
    - 181
    - 204
    definition_five:
    - 628
    - 24
    - 0
    - 39
    - 381350f3cf47
  Q14:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: ata_dev_config_chs
    used_at: 默认几何三个实参源和写入序
    lines:
    - 192
    - 194
    byte_range:
    - 4780
    - 4852
    five:
    - 72
    - 3
    - 0
    - 9
    - 3f05a5ed74b7
    definition:
    - 181
    - 204
    definition_five:
    - 628
    - 24
    - 0
    - 39
    - 381350f3cf47
  O04:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: O04
    used_at: W0/W1/W3/W6 与 256 字
    lines:
    - 39
    - 43
    byte_range:
    - 1138
    - 1258
    five:
    - 120
    - 5
    - 0
    - 31
    - f4fe4fe16111
  O05:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: O05
    used_at: W49 索引
    lines:
    - 51
    - 51
    byte_range:
    - 1482
    - 1510
    five:
    - 28
    - 1
    - 0
    - 5
    - d7a70ccbd9ae
  O06:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: O06
    used_at: W53–56 字索引
    lines:
    - 54
    - 57
    byte_range:
    - 1570
    - 1682
    five:
    - 112
    - 4
    - 0
    - 21
    - 307e6f35cb34
  O07:
    path: mykernel/include/linux/drivers/libata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 5dc4e0c52afc
    key: O07
    used_at: 三个 u16 左值及单位
    lines:
    - 974
    - 976
    byte_range:
    - 34123
    - 34260
    five:
    - 137
    - 3
    - 0
    - 22
    - 25876223f16a
  O08:
    path: mykernel/include/linux/drivers/libata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 5dc4e0c52afc
    key: O08
    used_at: 联合内 u16 数组来源
    lines:
    - 978
    - 980
    byte_range:
    - 34261
    - 34349
    five:
    - 88
    - 3
    - 0
    - 12
    - a1773e060a6f
  O09:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 101d49bbd30f
    key: O09
    used_at: UAPI 类型头入口
    lines:
    - 11
    - 11
    byte_range:
    - 225
    - 264
    five:
    - 39
    - 1
    - 0
    - 0
    - 2074b91d0f6e
  O10:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 101d49bbd30f
    key: O10
    used_at: 非汇编边界及 u16 别名
    lines:
    - 13
    - 19
    byte_range:
    - 265
    - 409
    five:
    - 144
    - 7
    - 0
    - 19
    - 32898b06262b
  O11:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 14802a5ae5f4
    key: O11
    used_at: UAPI 非汇编边界
    lines:
    - 14
    - 14
    byte_range:
    - 296
    - 318
    five:
    - 22
    - 1
    - 0
    - 1
    - 740c8ad71275
  O12:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 14802a5ae5f4
    key: O12
    used_at: u16 基础类型 unsigned short
    lines:
    - 23
    - 25
    byte_range:
    - 502
    - 565
    five:
    - 63
    - 3
    - 0
    - 6
    - 64f77c515b28
  O13:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: O13
    used_at: 外层入口与实参类型
    lines:
    - 220
    - 224
    byte_range:
    - 5456
    - 5596
    five:
    - 140
    - 5
    - 0
    - 3
    - 5b84f2ded038
  O14:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: O14
    used_at: 几何三槽设零及 n_sectors 单列
    lines:
    - 295
    - 298
    byte_range:
    - 7556
    - 7639
    five:
    - 83
    - 4
    - 0
    - 13
    - c6fea52682d8
  O15:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: O15
    used_at: 设备类别守卫位于注释
    lines:
    - 317
    - 318
    byte_range:
    - 8055
    - 8158
    five:
    - 103
    - 2
    - 0
    - 2
    - 7182b8c9e03f
  O16:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: O16
    used_at: 容量与多扇区计数为此前片段
    lines:
    - 333
    - 342
    byte_range:
    - 8661
    - 9042
    five:
    - 381
    - 10
    - 0
    - 27
    - df92bcef130d
  O17:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: O17
    used_at: LBA 被调者声明为 int
    lines:
    - 148
    - 150
    byte_range:
    - 3780
    - 3854
    five:
    - 74
    - 3
    - 0
    - 1
    - 667ff9d6241b
  O18:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: O18
    used_at: 校验器的 bool 声明和 ATA-1 注释
    lines:
    - 939
    - 942
    byte_range:
    - 29534
    - 29797
    five:
    - 263
    - 4
    - 0
    - 7
    - f2b65b741c64
  O19:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: O19
    used_at: CHS 被调者声明为 void
    lines:
    - 181
    - 183
    byte_range:
    - 4506
    - 4581
    five:
    - 75
    - 3
    - 0
    - 1
    - a4c8e5c5a602
  O20:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: O20
    used_at: CHS 回填后至函数尾，无返回值
    lines:
    - 195
    - 204
    byte_range:
    - 4852
    - 5134
    five:
    - 282
    - 10
    - 0
    - 17
    - f7f5498eb2c5
  O21:
    path: mykernel/drivers/ata/libata-core.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7a887ba536b6
    key: O21
    used_at: CDB 消费仅见注释窗
    lines:
    - 407
    - 410
    byte_range:
    - 10829
    - 10951
    five:
    - 122
    - 4
    - 0
    - 10
    - 980bffdd7d5a
  O22:
    path: mykernel/include/linux/drivers/ata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3914125da6b4
    key: O22
    used_at: IORDY 的注释消费者
    lines:
    - 976
    - 986
    byte_range:
    - 31058
    - 31425
    five:
    - 367
    - 11
    - 0
    - 21
    - cf042b016445
  O26:
    path: mykernel/drivers/ata/libata.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: aeaee12e1274
    key: O26
    used_at: 配置函数声明
    lines:
    - 68
    - 68
    byte_range:
    - 2539
    - 2586
    five:
    - 47
    - 1
    - 0
    - 1
    - 207e42ccc291
  O27:
    path: mykernel/drivers/ata/myos_libata.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: a0e718a2336a
    key: O27
    used_at: 调用形式和 IDENTIFY 来源边界
    lines:
    - 411
    - 415
    byte_range:
    - 10502
    - 10668
    five:
    - 166
    - 5
    - 0
    - 6
    - ec0b98c129e5
graphs:
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/facts-and-boundaries.yaml
    version: EXEC-120 作者冻结
    blob: 995ee062c076
    file_five:
    - 273746
    - 1603
    - 0
    - 0
    - e66af1c03901
    key: C01.E01..C20.E14
    used_at: 按本图实际格字节反查，B 另核箭头
    lines:
    - 1324
    - 1603
    byte_range:
    - 35027
    - 273746
    five:
    - 238719
    - 280
    - 0
    - 0
    - b87064a683db
    first:
      lines:
      - 1324
      - 1324
      byte_range:
      - 35040
      - 35516
      five:
      - 476
      - 0
      - 0
      - 0
      - 1436401afa36
    last:
      lines:
      - 1603
      - 1603
      byte_range:
      - 272930
      - 273745
      five:
      - 815
      - 0
      - 0
      - 0
      - 5424f3b1f3d5
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
    signed_at: '2026-12-29T19:44:36.079711+08:00'
    signatures:
      sample_sha256_short12: 4925cbabd428
      normalized_signature_short12: 53b9b30b0f09
      signature_file_short12: b92bd5d472d3
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing-paths.dot
    version: EXEC-120 作者冻结
    blob: 7769a681899e
    file_five:
    - 332280
    - 1599
    - 0
    - 0
    - 15a5290bb422
    key: C01.E01..C20.E14
    used_at: 按本图实际格字节反查，B 另核箭头
    lines:
    - 1319
    - 1598
    byte_range:
    - 39401
    - 332278
    five:
    - 292877
    - 280
    - 0
    - 0
    - ee3d287638c4
    first:
      lines:
      - 1319
      - 1319
      byte_range:
      - 39463
      - 40013
      five:
      - 550
      - 0
      - 0
      - 0
      - 306bbcc593fd
    last:
      lines:
      - 1598
      - 1598
      byte_range:
      - 331334
      - 332275
      five:
      - 941
      - 0
      - 0
      - 0
      - d2c8aa68242a
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
    signed_at: '2026-12-29T20:09:31.464610+08:00'
    signatures:
      sample_sha256_short12: 8ed87dbb2f1e
      normalized_signature_short12: 88b5f8e3f6a9
      signature_file_short12: ccceae226574
counts:
- 280
- 202
- 78
- 228
double_graph_counts:
- 560
- 404
- 156
- 456
samples:
- 112
- 68
- 44
- 76
stage_sample_encoding: 按合同案边序各取 A 与 B；坐标、载荷及原返另列。
---

# ATA 识别字、配置入口与 CHS 几何

从合同的 20 案分别作整数除法和取余，复算每案 14 格。单侧 280 格，202 格有值，78 格为空，228 个结果、调用或写入事件。两侧按各自冻结原物共 560/404/156/456，方向、首因、类型、值和事件相符。四指定案是 C02、C03、C07、C12，双侧 112/68/44/76。

W0 的设备类别与 CDB 两式走整数比较，分别产生 0 或 1。可移除位保留 128 权值。W49 按 DMA、LBA、可禁用 IORDY、支持 IORDY 顺序保留 256、512、1024、2048 的原权值或零。仅 E07 的 LBA 位进入 C351；它取非零时记录 C352 的调用及 `int` 声明，观察止于入口。取零时记录 C356 的 `void` CHS 调用。W49 缺失时两支在所给投影均未达。访问 W0 不控制这些边。

CHS 先按 W53 bit0、W54 非零、W55 非零、W55 ≤16、W56 非零逐项读取。第一假终止求值，CHS 校验器仍产出 `bool false`，因此读取默认 W1/W3/W6。五项均过才采用 W54/W55/W56。两支都按柱面、磁头、每道扇区写入三项 `u16`，投影从零起始。每次实际写计一事件，其余观察边按一项结果或调用计数。容量和多扇区计数属于此前的原文片段，C407–410 与 A976–986 为注释窗口。MC411–415 只给调用形式和前序命令，实际 IDENTIFY 来源仍待证。

## 各案复算

W0 栏的顺序为类别、可移除、CDB，W49 栏依次为 DMA、LBA、可禁用 IORDY、IORDY。守卫记实际读取；第四步再次读 W55。四数按格、有值、空、事件排列。

| 案 | W0 / W49 | W0 三返 | W49 四返 | 路径 | 守卫实际读键，首假 | 写入柱／头／扇 | 四数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | — / — | —/—/— | —/—/—/— | W49 缺 | — | — | 14/0/14/0 |
| C02 | 0x0000 / — | 1/0/0 | —/—/—/— | W49 缺 | — | — | 14/4/10/4 |
| C03 | 0x80a0 / 0x0f00 | 0/128/1 | 256/512/1024/2048 | LBA 入口 | — | — | 14/10/4/10 |
| C04 | 0xffff / 0x0000 | 0/128/0 | 0/0/0/0 | CHS 默认 | W53（第 1 步假） | 1024/8/32 | 14/12/2/14 |
| C05 | 0x0060 / 0x0100 | 1/0/0 | 256/0/0/0 | CHS 默认 | W53→W54（第 2 步假） | 1024/8/32 | 14/12/2/14 |
| C06 | 0x0040 / 0x0400 | 1/0/0 | 0/0/1024/0 | CHS 默认 | W53→W54→W55（第 3 步假） | 1024/8/32 | 14/12/2/14 |
| C07 | 0x0020 / 0x0800 | 1/0/1 | 0/0/0/2048 | CHS 默认 | W53→W54→W55→W55（第 4 步假） | 1024/8/32 | 14/12/2/14 |
| C08 | 0x00a0 / 0x0c00 | 1/128/1 | 0/0/1024/2048 | CHS 默认 | W53→W54→W55→W55→W56（第 5 步假） | 1024/8/32 | 14/12/2/14 |
| C09 | 0x8000 / 0x0800 | 0/0/0 | 0/0/0/2048 | CHS 当前 | W53→W54→W55→W55→W56 | 65535/16/65535 | 14/12/2/14 |
| C10 | 0x0080 / 0x0200 | 1/128/0 | 0/512/0/0 | LBA 入口 | — | — | 14/10/4/10 |
| C11 | 0xffff / 0xffff | 0/128/0 | 256/512/1024/2048 | LBA 入口 | — | — | 14/10/4/10 |
| C12 | — / 0x0000 | —/—/— | 0/0/0/0 | CHS 当前 | W53→W54→W55→W55→W56 | 1/1/1 | 14/8/6/10 |
| C13 | 0x0001 / 0x00ff | 1/0/0 | 0/0/0/0 | CHS 默认 | W53（第 1 步假） | 1024/8/32 | 14/12/2/14 |
| C14 | 0x8020 / 0xf000 | 0/0/1 | 0/0/0/0 | CHS 当前 | W53→W54→W55→W55→W56 | 4096/16/63 | 14/12/2/14 |
| C15 | 0x00e0 / 0x0500 | 1/128/0 | 256/0/1024/0 | CHS 当前 | W53→W54→W55→W55→W56 | 777/15/1 | 14/12/2/14 |
| C16 | — / 0x0600 | —/—/— | 0/512/1024/0 | LBA 入口 | — | — | 14/6/8/6 |
| C17 | 0x7f9f / 0x0a00 | 1/128/0 | 0/512/0/2048 | LBA 入口 | — | — | 14/10/4/10 |
| C18 | 0x8061 / 0x0900 | 0/0/0 | 256/0/0/2048 | CHS 默认 | W53→W54→W55→W55（第 4 步假） | 0/17/0 | 14/12/2/14 |
| C19 | 0x0000 / 0x0000 | 1/0/0 | 0/0/0/0 | CHS 当前 | W53→W54→W55→W55→W56 | 400/16/63 | 14/12/2/14 |
| C20 | 0x0000 / 0x8000 | 1/0/0 | 0/0/0/0 | CHS 当前 | W53→W54→W55→W55→W56 | 400/16/63 | 14/12/2/14 |

LBA 入口 5 案，CHS 入口 13 案，其中当前 6 案、默认 7 案，另 2 案缺 W49。CHS 校验共实际取 50 次字，并做 39 次最终写入，其中 2 笔写前后同值。C07 在第二次 W55 检查因 17 停，C08 到 W56=0 才停。C09 写 65535/16/65535，C12 缺 W0 仍走当前支，C18 写 0/17/0。C19 与 C20 的 W49 原字不同，各掩码、拟调用、短路与写序一致。

<!-- T.cases -->
```jsonl
{"case":"C01","words":{"W0":null,"W49":null,"W53":1,"W54":10,"W55":8,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[null,null,null,null,null,null,null],"route":"W49 absent","call":null,"guard_observed":[],"guard_unvisited":["W53","W54","W55","W55","W56"],"first_false_predicate":null,"valid":null,"write_sequence":[],"counts":[14,0,14,0],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C01","used_at":"330 该案实际给值","lines":[228,228],"byte_range":[20918,20974],"five":[56,1,0,0,"ae22ea23e8be"]}}
{"case":"C02","words":{"W0":0,"W49":null,"W53":1,"W54":10,"W55":8,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[1,0,0,null,null,null,null],"route":"W49 absent","call":null,"guard_observed":[],"guard_unvisited":["W53","W54","W55","W55","W56"],"first_false_predicate":null,"valid":null,"write_sequence":[],"counts":[14,4,10,4],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C02","used_at":"330 该案实际给值","lines":[229,229],"byte_range":[20974,21033],"five":[59,1,0,0,"e26e20af7ee7"]}}
{"case":"C03","words":{"W0":32928,"W49":3840,"W53":0,"W54":0,"W55":17,"W56":0,"W1":1024,"W3":8,"W6":32},"macro_int":[0,128,1,256,512,1024,2048],"route":"LBA","call":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"guard_observed":[],"guard_unvisited":["W53","W54","W55","W55","W56"],"first_false_predicate":null,"valid":null,"write_sequence":[],"counts":[14,10,4,10],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C03","used_at":"330 该案实际给值","lines":[230,230],"byte_range":[21033,21095],"five":[62,1,0,0,"b37f17fe4f4f"]}}
{"case":"C04","words":{"W0":65535,"W49":0,"W53":0,"W54":321,"W55":8,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[0,128,0,0,0,0,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":0,"check":"bit0 set","passed":false}],"guard_unvisited":["W54","W55","W55","W56"],"first_false_predicate":1,"valid":false,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C04","used_at":"330 该案实际给值","lines":[231,231],"byte_range":[21095,21159],"five":[64,1,0,0,"b5ca3823120c"]}}
{"case":"C05","words":{"W0":96,"W49":256,"W53":1,"W54":0,"W55":8,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[1,0,0,256,0,0,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":0,"check":"nonzero","passed":false}],"guard_unvisited":["W55","W55","W56"],"first_false_predicate":2,"valid":false,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C05","used_at":"330 该案实际给值","lines":[232,232],"byte_range":[21159,21221],"five":[62,1,0,0,"4691a015e289"]}}
{"case":"C06","words":{"W0":64,"W49":1024,"W53":1,"W54":11,"W55":0,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[1,0,0,0,0,1024,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":11,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":0,"check":"nonzero","passed":false}],"guard_unvisited":["W55","W56"],"first_false_predicate":3,"valid":false,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C06","used_at":"330 该案实际给值","lines":[233,233],"byte_range":[21221,21284],"five":[63,1,0,0,"5efda355f463"]}}
{"case":"C07","words":{"W0":32,"W49":2048,"W53":1,"W54":11,"W55":17,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[1,0,1,0,0,0,2048],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":11,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":17,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":17,"check":"<=16","passed":false}],"guard_unvisited":["W56"],"first_false_predicate":4,"valid":false,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C07","used_at":"330 该案实际给值","lines":[234,234],"byte_range":[21284,21348],"five":[64,1,0,0,"e0571dcb5055"]}}
{"case":"C08","words":{"W0":160,"W49":3072,"W53":1,"W54":11,"W55":16,"W56":0,"W1":1024,"W3":8,"W6":32},"macro_int":[1,128,1,0,0,1024,2048],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":11,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":0,"check":"nonzero","passed":false}],"guard_unvisited":[],"first_false_predicate":5,"valid":false,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C08","used_at":"330 该案实际给值","lines":[235,235],"byte_range":[21348,21411],"five":[63,1,0,0,"8a8ea16d619b"]}}
{"case":"C09","words":{"W0":32768,"W49":2048,"W53":1,"W54":65535,"W55":16,"W56":65535,"W1":1024,"W3":8,"W6":32},"macro_int":[0,0,0,0,0,0,2048],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":65535,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":65535,"check":"nonzero","passed":true}],"guard_unvisited":[],"first_false_predicate":null,"valid":true,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":65535,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":65535,"same_value":false,"sequence":3,"source_line":189}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C09","used_at":"330 该案实际给值","lines":[236,236],"byte_range":[21411,21481],"five":[70,1,0,0,"084d55e650d4"]}}
{"case":"C10","words":{"W0":128,"W49":512,"W53":1,"W54":38,"W55":8,"W56":16,"W1":1024,"W3":8,"W6":32},"macro_int":[1,128,0,0,512,0,0],"route":"LBA","call":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"guard_observed":[],"guard_unvisited":["W53","W54","W55","W55","W56"],"first_false_predicate":null,"valid":null,"write_sequence":[],"counts":[14,10,4,10],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C10","used_at":"330 该案实际给值","lines":[237,237],"byte_range":[21481,21544],"five":[63,1,0,0,"857293364111"]}}
{"case":"C11","words":{"W0":65535,"W49":65535,"W53":1,"W54":27,"W55":8,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[0,128,0,256,512,1024,2048],"route":"LBA","call":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"guard_observed":[],"guard_unvisited":["W53","W54","W55","W55","W56"],"first_false_predicate":null,"valid":null,"write_sequence":[],"counts":[14,10,4,10],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C11","used_at":"330 该案实际给值","lines":[238,238],"byte_range":[21544,21607],"five":[63,1,0,0,"74b987e4aeeb"]}}
{"case":"C12","words":{"W0":null,"W49":0,"W53":1,"W54":1,"W55":1,"W56":1,"W1":1024,"W3":8,"W6":32},"macro_int":[null,null,null,0,0,0,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":1,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":1,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":1,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":1,"check":"nonzero","passed":true}],"guard_unvisited":[],"first_false_predicate":null,"valid":true,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":1,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":1,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"counts":[14,8,6,10],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C12","used_at":"330 该案实际给值","lines":[239,239],"byte_range":[21607,21664],"five":[57,1,0,0,"719b35e13e2d"]}}
{"case":"C13","words":{"W0":1,"W49":255,"W53":2,"W54":4,"W55":8,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[1,0,0,0,0,0,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":2,"check":"bit0 set","passed":false}],"guard_unvisited":["W54","W55","W55","W56"],"first_false_predicate":1,"valid":false,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C13","used_at":"330 该案实际给值","lines":[240,240],"byte_range":[21664,21726],"five":[62,1,0,0,"a54909d8c663"]}}
{"case":"C14","words":{"W0":32800,"W49":61440,"W53":65535,"W54":4096,"W55":16,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[0,0,1,0,0,0,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":65535,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":4096,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":63,"check":"nonzero","passed":true}],"guard_unvisited":[],"first_false_predicate":null,"valid":true,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":4096,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C14","used_at":"330 该案实际给值","lines":[241,241],"byte_range":[21726,21796],"five":[70,1,0,0,"f1f6e42c6458"]}}
{"case":"C15","words":{"W0":224,"W49":1280,"W53":3,"W54":777,"W55":15,"W56":1,"W1":1024,"W3":8,"W6":32},"macro_int":[1,128,0,256,0,1024,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":3,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":777,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":15,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":15,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":1,"check":"nonzero","passed":true}],"guard_unvisited":[],"first_false_predicate":null,"valid":true,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":777,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":15,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C15","used_at":"330 该案实际给值","lines":[242,242],"byte_range":[21796,21860],"five":[64,1,0,0,"96b65c1af11b"]}}
{"case":"C16","words":{"W0":null,"W49":1536,"W53":1,"W54":888,"W55":1,"W56":1,"W1":1024,"W3":8,"W6":32},"macro_int":[null,null,null,0,512,1024,0],"route":"LBA","call":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"guard_observed":[],"guard_unvisited":["W53","W54","W55","W55","W56"],"first_false_predicate":null,"valid":null,"write_sequence":[],"counts":[14,6,8,6],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C16","used_at":"330 该案实际给值","lines":[243,243],"byte_range":[21860,21918],"five":[58,1,0,0,"c30ff04c5b86"]}}
{"case":"C17","words":{"W0":32671,"W49":2560,"W53":1,"W54":888,"W55":1,"W56":1,"W1":1024,"W3":8,"W6":32},"macro_int":[1,128,0,0,512,0,2048],"route":"LBA","call":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"guard_observed":[],"guard_unvisited":["W53","W54","W55","W55","W56"],"first_false_predicate":null,"valid":null,"write_sequence":[],"counts":[14,10,4,10],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C17","used_at":"330 该案实际给值","lines":[244,244],"byte_range":[21918,21981],"five":[63,1,0,0,"6c9484793ce9"]}}
{"case":"C18","words":{"W0":32865,"W49":2304,"W53":1,"W54":88,"W55":17,"W56":77,"W1":0,"W3":17,"W6":0},"macro_int":[0,0,0,256,0,0,2048],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":88,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":17,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":17,"check":"<=16","passed":false}],"guard_unvisited":["W56"],"first_false_predicate":4,"valid":false,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":0,"same_value":true,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":17,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":0,"same_value":true,"sequence":3,"source_line":194}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C18","used_at":"330 该案实际给值","lines":[245,245],"byte_range":[21981,22042],"five":[61,1,0,0,"493370acccf6"]}}
{"case":"C19","words":{"W0":0,"W49":0,"W53":1,"W54":400,"W55":16,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[1,0,0,0,0,0,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":400,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":63,"check":"nonzero","passed":true}],"guard_unvisited":[],"first_false_predicate":null,"valid":true,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":400,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C19","used_at":"330 该案实际给值","lines":[246,246],"byte_range":[22042,22107],"five":[65,1,0,0,"311d45d8eaba"]}}
{"case":"C20","words":{"W0":0,"W49":32768,"W53":1,"W54":400,"W55":16,"W56":63,"W1":1024,"W3":8,"W6":32},"macro_int":[1,0,0,0,0,0,0],"route":"CHS","call":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":400,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":63,"check":"nonzero","passed":true}],"guard_unvisited":[],"first_false_predicate":null,"valid":true,"write_sequence":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":400,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"counts":[14,12,2,14],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C20","used_at":"330 该案实际给值","lines":[247,247],"byte_range":[22107,22172],"five":[65,1,0,0,"1b5348f599e3"]}}
```

<!-- T.slots -->
```jsonl
{"coord":"C01.E01","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E01","propagation":[]},"events":[],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C01","used_at":"330 该案实际给值","lines":[228,228],"byte_range":[20918,20974],"five":[56,1,0,0,"ae22ea23e8be"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E02","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E01","propagation":["E02"]},"events":[],"source_keys":["Q01","O04"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E03","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E01","propagation":["E03"]},"events":[],"source_keys":["Q02","O04"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E04","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E01","propagation":["E04"]},"events":[],"source_keys":["Q03","O04"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E05","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":[]},"events":[],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C01","used_at":"330 该案实际给值","lines":[228,228],"byte_range":[20918,20974],"five":[56,1,0,0,"ae22ea23e8be"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E06","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E06"]},"events":[],"source_keys":["Q04","O05"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E07","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E07"]},"events":[],"source_keys":["Q05","O05"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E08","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E08"]},"events":[],"source_keys":["Q06","O05"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E09","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E09"]},"events":[],"source_keys":["Q07","O05"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E10","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E07","E10"]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E11","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E07","E11"]},"events":[],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E12","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E07","E11","E12"]},"events":[],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E13","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E07","E11","E12","E13"]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C01.E14","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C01.E05","propagation":["E07","E11","E12","E14"]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C01","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E01","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":0,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C02","used_at":"330 该案实际给值","lines":[229,229],"byte_range":[20974,21033],"five":[59,1,0,0,"e26e20af7ee7"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E05","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":[]},"events":[],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C02","used_at":"330 该案实际给值","lines":[229,229],"byte_range":[20974,21033],"five":[59,1,0,0,"e26e20af7ee7"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E06","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E06"]},"events":[],"source_keys":["Q04","O05"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E07","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07"]},"events":[],"source_keys":["Q05","O05"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E08","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E08"]},"events":[],"source_keys":["Q06","O05"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E09","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E09"]},"events":[],"source_keys":["Q07","O05"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E10","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E10"]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E11","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11"]},"events":[],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E12","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12"]},"events":[],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E13","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E13"]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C02.E14","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E14"]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C02","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E01","value":{"type":"u16","value":32928,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":32928,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C03","used_at":"330 该案实际给值","lines":[230,230],"byte_range":[21033,21095],"five":[62,1,0,0,"b37f17fe4f4f"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E02","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E03","value":{"type":"int","value":128,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":128,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E04","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E05","value":{"type":"u16","value":3840,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":3840,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C03","used_at":"330 该案实际给值","lines":[230,230],"byte_range":[21033,21095],"five":[62,1,0,0,"b37f17fe4f4f"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E06","value":{"type":"int","value":256,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":256,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E07","value":{"type":"int","value":512,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":512,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E08","value":{"type":"int","value":1024,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1024,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E09","value":{"type":"int","value":2048,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":2048,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null}}],"source_keys":["Q08","Q09","O17"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E11","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":[]},"events":[],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E12","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12"]},"events":[],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E13"]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C03.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E14"]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C03","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E01","value":{"type":"u16","value":65535,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":65535,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C04","used_at":"330 该案实际给值","lines":[231,231],"byte_range":[21095,21159],"five":[64,1,0,0,"b5ca3823120c"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E02","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E03","value":{"type":"int","value":128,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":128,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E05","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":0,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C04","used_at":"330 该案实际给值","lines":[231,231],"byte_range":[21095,21159],"five":[64,1,0,0,"b5ca3823120c"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C04.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E12","value":{"type":"bool","value":false,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":false,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C04","guard_observed":[{"ordinal":1,"name":"W53","value":0,"check":"bit0 set","passed":false}],"first_false_predicate":1}
{"coord":"C04.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C04.E13","propagation":[]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C04.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"source_keys":["Q14","O04","O07","O08"],"given_source":"C04","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E01","value":{"type":"u16","value":96,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":96,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C05","used_at":"330 该案实际给值","lines":[232,232],"byte_range":[21159,21221],"five":[62,1,0,0,"4691a015e289"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E05","value":{"type":"u16","value":256,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":256,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C05","used_at":"330 该案实际给值","lines":[232,232],"byte_range":[21159,21221],"five":[62,1,0,0,"4691a015e289"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E06","value":{"type":"int","value":256,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":256,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C05.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E12","value":{"type":"bool","value":false,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":false,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C05","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":0,"check":"nonzero","passed":false}],"first_false_predicate":2}
{"coord":"C05.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C05.E13","propagation":[]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C05.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"source_keys":["Q14","O04","O07","O08"],"given_source":"C05","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E01","value":{"type":"u16","value":64,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":64,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C06","used_at":"330 该案实际给值","lines":[233,233],"byte_range":[21221,21284],"five":[63,1,0,0,"5efda355f463"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E05","value":{"type":"u16","value":1024,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":1024,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C06","used_at":"330 该案实际给值","lines":[233,233],"byte_range":[21221,21284],"five":[63,1,0,0,"5efda355f463"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E08","value":{"type":"int","value":1024,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1024,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C06.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E12","value":{"type":"bool","value":false,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":false,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C06","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":11,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":0,"check":"nonzero","passed":false}],"first_false_predicate":3}
{"coord":"C06.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C06.E13","propagation":[]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C06.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"source_keys":["Q14","O04","O07","O08"],"given_source":"C06","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E01","value":{"type":"u16","value":32,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":32,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C07","used_at":"330 该案实际给值","lines":[234,234],"byte_range":[21284,21348],"five":[64,1,0,0,"e0571dcb5055"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E04","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E05","value":{"type":"u16","value":2048,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":2048,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C07","used_at":"330 该案实际给值","lines":[234,234],"byte_range":[21284,21348],"five":[64,1,0,0,"e0571dcb5055"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E09","value":{"type":"int","value":2048,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":2048,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E12","value":{"type":"bool","value":false,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":false,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C07","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":11,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":17,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":17,"check":"<=16","passed":false}],"first_false_predicate":4}
{"coord":"C07.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E13","propagation":[]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C07.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"source_keys":["Q14","O04","O07","O08"],"given_source":"C07","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E01","value":{"type":"u16","value":160,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":160,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C08","used_at":"330 该案实际给值","lines":[235,235],"byte_range":[21348,21411],"five":[63,1,0,0,"8a8ea16d619b"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E03","value":{"type":"int","value":128,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":128,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E04","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E05","value":{"type":"u16","value":3072,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":3072,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C08","used_at":"330 该案实际给值","lines":[235,235],"byte_range":[21348,21411],"five":[63,1,0,0,"8a8ea16d619b"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E08","value":{"type":"int","value":1024,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1024,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E09","value":{"type":"int","value":2048,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":2048,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C08.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E12","value":{"type":"bool","value":false,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":false,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C08","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":11,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":0,"check":"nonzero","passed":false}],"first_false_predicate":5}
{"coord":"C08.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C08.E13","propagation":[]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C08.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"source_keys":["Q14","O04","O07","O08"],"given_source":"C08","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E01","value":{"type":"u16","value":32768,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":32768,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C09","used_at":"330 该案实际给值","lines":[236,236],"byte_range":[21411,21481],"five":[70,1,0,0,"084d55e650d4"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E02","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E05","value":{"type":"u16","value":2048,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":2048,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C09","used_at":"330 该案实际给值","lines":[236,236],"byte_range":[21411,21481],"five":[70,1,0,0,"084d55e650d4"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E09","value":{"type":"int","value":2048,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":2048,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C09.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E12","value":{"type":"bool","value":true,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":true,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C09","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":65535,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":65535,"check":"nonzero","passed":true}],"first_false_predicate":null}
{"coord":"C09.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":65535,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":65535,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":65535,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":65535,"same_value":false,"sequence":3,"source_line":189}],"source_keys":["Q13","O06","O07","O08"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C09.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C09.E14","propagation":[]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C09","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E01","value":{"type":"u16","value":128,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":128,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C10","used_at":"330 该案实际给值","lines":[237,237],"byte_range":[21481,21544],"five":[63,1,0,0,"857293364111"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E03","value":{"type":"int","value":128,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":128,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E05","value":{"type":"u16","value":512,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":512,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C10","used_at":"330 该案实际给值","lines":[237,237],"byte_range":[21481,21544],"five":[63,1,0,0,"857293364111"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E07","value":{"type":"int","value":512,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":512,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null}}],"source_keys":["Q08","Q09","O17"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E11","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C10.E11","propagation":[]},"events":[],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E12","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C10.E11","propagation":["E12"]},"events":[],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C10.E11","propagation":["E12","E13"]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C10.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C10.E11","propagation":["E12","E14"]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C10","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E01","value":{"type":"u16","value":65535,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":65535,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C11","used_at":"330 该案实际给值","lines":[238,238],"byte_range":[21544,21607],"five":[63,1,0,0,"74b987e4aeeb"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E02","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E03","value":{"type":"int","value":128,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":128,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E05","value":{"type":"u16","value":65535,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":65535,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C11","used_at":"330 该案实际给值","lines":[238,238],"byte_range":[21544,21607],"five":[63,1,0,0,"74b987e4aeeb"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E06","value":{"type":"int","value":256,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":256,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E07","value":{"type":"int","value":512,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":512,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E08","value":{"type":"int","value":1024,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1024,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E09","value":{"type":"int","value":2048,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":2048,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null}}],"source_keys":["Q08","Q09","O17"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E11","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C11.E11","propagation":[]},"events":[],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E12","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C11.E11","propagation":["E12"]},"events":[],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C11.E11","propagation":["E12","E13"]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C11.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C11.E11","propagation":["E12","E14"]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C11","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E01","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":[]},"events":[],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C12","used_at":"330 该案实际给值","lines":[239,239],"byte_range":[21607,21664],"five":[57,1,0,0,"719b35e13e2d"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E02","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E02"]},"events":[],"source_keys":["Q01","O04"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E03","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E03"]},"events":[],"source_keys":["Q02","O04"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E04","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E04"]},"events":[],"source_keys":["Q03","O04"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E05","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":0,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C12","used_at":"330 该案实际给值","lines":[239,239],"byte_range":[21607,21664],"five":[57,1,0,0,"719b35e13e2d"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E12","value":{"type":"bool","value":true,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":true,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C12","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":1,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":1,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":1,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":1,"check":"nonzero","passed":true}],"first_false_predicate":null}
{"coord":"C12.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":1,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":1,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":1,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":1,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"source_keys":["Q13","O06","O07","O08"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C12.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E14","propagation":[]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C12","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E01","value":{"type":"u16","value":1,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":1,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C13","used_at":"330 该案实际给值","lines":[240,240],"byte_range":[21664,21726],"five":[62,1,0,0,"a54909d8c663"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E05","value":{"type":"u16","value":255,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":255,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C13","used_at":"330 该案实际给值","lines":[240,240],"byte_range":[21664,21726],"five":[62,1,0,0,"a54909d8c663"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C13.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E12","value":{"type":"bool","value":false,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":false,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C13","guard_observed":[{"ordinal":1,"name":"W53","value":2,"check":"bit0 set","passed":false}],"first_false_predicate":1}
{"coord":"C13.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C13.E13","propagation":[]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C13.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"source_keys":["Q14","O04","O07","O08"],"given_source":"C13","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E01","value":{"type":"u16","value":32800,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":32800,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C14","used_at":"330 该案实际给值","lines":[241,241],"byte_range":[21726,21796],"five":[70,1,0,0,"f1f6e42c6458"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E02","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E04","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E05","value":{"type":"u16","value":61440,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":61440,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C14","used_at":"330 该案实际给值","lines":[241,241],"byte_range":[21726,21796],"five":[70,1,0,0,"f1f6e42c6458"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C14.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E12","value":{"type":"bool","value":true,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":true,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C14","guard_observed":[{"ordinal":1,"name":"W53","value":65535,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":4096,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":63,"check":"nonzero","passed":true}],"first_false_predicate":null}
{"coord":"C14.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":4096,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":4096,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"source_keys":["Q13","O06","O07","O08"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C14.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C14.E14","propagation":[]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C14","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E01","value":{"type":"u16","value":224,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":224,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C15","used_at":"330 该案实际给值","lines":[242,242],"byte_range":[21796,21860],"five":[64,1,0,0,"96b65c1af11b"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E03","value":{"type":"int","value":128,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":128,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E05","value":{"type":"u16","value":1280,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":1280,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C15","used_at":"330 该案实际给值","lines":[242,242],"byte_range":[21796,21860],"five":[64,1,0,0,"96b65c1af11b"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E06","value":{"type":"int","value":256,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":256,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E08","value":{"type":"int","value":1024,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1024,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C15.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E12","value":{"type":"bool","value":true,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":true,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C15","guard_observed":[{"ordinal":1,"name":"W53","value":3,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":777,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":15,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":15,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":1,"check":"nonzero","passed":true}],"first_false_predicate":null}
{"coord":"C15.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":777,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":15,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":777,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":15,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"source_keys":["Q13","O06","O07","O08"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C15.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C15.E14","propagation":[]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C15","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E01","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C16.E01","propagation":[]},"events":[],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C16","used_at":"330 该案实际给值","lines":[243,243],"byte_range":[21860,21918],"five":[58,1,0,0,"c30ff04c5b86"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E02","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C16.E01","propagation":["E02"]},"events":[],"source_keys":["Q01","O04"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E03","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C16.E01","propagation":["E03"]},"events":[],"source_keys":["Q02","O04"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E04","value":null,"first_cause":{"kind":"VALUE_ABSENT","origin":"C16.E01","propagation":["E04"]},"events":[],"source_keys":["Q03","O04"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E05","value":{"type":"u16","value":1536,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":1536,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C16","used_at":"330 该案实际给值","lines":[243,243],"byte_range":[21860,21918],"five":[58,1,0,0,"c30ff04c5b86"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E07","value":{"type":"int","value":512,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":512,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E08","value":{"type":"int","value":1024,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1024,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null}}],"source_keys":["Q08","Q09","O17"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E11","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C16.E11","propagation":[]},"events":[],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E12","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C16.E11","propagation":["E12"]},"events":[],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C16.E11","propagation":["E12","E13"]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C16.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C16.E11","propagation":["E12","E14"]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C16","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E01","value":{"type":"u16","value":32671,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":32671,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C17","used_at":"330 该案实际给值","lines":[244,244],"byte_range":[21918,21981],"five":[63,1,0,0,"6c9484793ce9"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E03","value":{"type":"int","value":128,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":128,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E05","value":{"type":"u16","value":2560,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":2560,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C17","used_at":"330 该案实际给值","lines":[244,244],"byte_range":[21918,21981],"five":[63,1,0,0,"6c9484793ce9"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E07","value":{"type":"int","value":512,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":512,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E09","value":{"type":"int","value":2048,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":2048,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null}}],"source_keys":["Q08","Q09","O17"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E11","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C17.E11","propagation":[]},"events":[],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E12","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C17.E11","propagation":["E12"]},"events":[],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C17.E11","propagation":["E12","E13"]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C17.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C17.E11","propagation":["E12","E14"]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C17","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E01","value":{"type":"u16","value":32865,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":32865,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C18","used_at":"330 该案实际给值","lines":[245,245],"byte_range":[21981,22042],"five":[61,1,0,0,"493370acccf6"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E02","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E05","value":{"type":"u16","value":2304,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":2304,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C18","used_at":"330 该案实际给值","lines":[245,245],"byte_range":[21981,22042],"five":[61,1,0,0,"493370acccf6"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E06","value":{"type":"int","value":256,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":256,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E09","value":{"type":"int","value":2048,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":2048,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C18.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E12","value":{"type":"bool","value":false,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":false,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C18","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":88,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":17,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":17,"check":"<=16","passed":false}],"first_false_predicate":4}
{"coord":"C18.E13","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C18.E13","propagation":[]},"events":[],"source_keys":["Q13","O06","O07","O08"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C18.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":0,"same_value":true,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":17,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":0,"same_value":true,"sequence":3,"source_line":194}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":0,"same_value":true,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":17,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":0,"same_value":true,"sequence":3,"source_line":194}],"source_keys":["Q14","O04","O07","O08"],"given_source":"C18","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E01","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":0,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C19","used_at":"330 该案实际给值","lines":[246,246],"byte_range":[22042,22107],"five":[65,1,0,0,"311d45d8eaba"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E05","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":0,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C19","used_at":"330 该案实际给值","lines":[246,246],"byte_range":[22042,22107],"five":[65,1,0,0,"311d45d8eaba"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C19.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E12","value":{"type":"bool","value":true,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":true,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C19","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":400,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":63,"check":"nonzero","passed":true}],"first_false_predicate":null}
{"coord":"C19.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":400,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":400,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"source_keys":["Q13","O06","O07","O08"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C19.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C19.E14","propagation":[]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C19","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E01","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":0,"unit":"IDENTIFY_word"}}],"source_keys":["O04"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C20","used_at":"330 该案实际给值","lines":[247,247],"byte_range":[22107,22172],"five":[65,1,0,0,"1b5348f599e3"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E02","value":{"type":"int","value":1,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":1,"unit":null}}],"source_keys":["Q01","O04"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E03","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q02","O04"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E04","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q03","O04"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E05","value":{"type":"u16","value":32768,"unit":"IDENTIFY_word"},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"u16","value":32768,"unit":"IDENTIFY_word"}}],"source_keys":["O05"],"given_source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"C20","used_at":"330 该案实际给值","lines":[247,247],"byte_range":[22107,22172],"five":[65,1,0,0,"1b5348f599e3"]},"guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E06","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q04","O05"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E07","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q05","O05"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E08","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q06","O05"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E09","value":{"type":"int","value":0,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"int","value":0,"unit":null}}],"source_keys":["Q07","O05"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E10","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C20.E10","propagation":[]},"events":[],"source_keys":["Q08","Q09","O17"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"first_cause":null,"events":[{"kind":"CALL","output":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null}}],"source_keys":["Q08","Q09","Q10","O19"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E12","value":{"type":"bool","value":true,"unit":null},"first_cause":null,"events":[{"kind":"RESULT","output":{"type":"bool","value":true,"unit":null}}],"source_keys":["Q11","Q12","O06","O18"],"given_source":"C20","guard_observed":[{"ordinal":1,"name":"W53","value":1,"check":"bit0 set","passed":true},{"ordinal":2,"name":"W54","value":400,"check":"nonzero","passed":true},{"ordinal":3,"name":"W55","value":16,"check":"nonzero","passed":true},{"ordinal":4,"name":"W55","value":16,"check":"<=16","passed":true},{"ordinal":5,"name":"W56","value":63,"check":"nonzero","passed":true}],"first_false_predicate":null}
{"coord":"C20.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":400,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"first_cause":null,"events":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":400,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":16,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":63,"same_value":false,"sequence":3,"source_line":189}],"source_keys":["Q13","O06","O07","O08"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
{"coord":"C20.E14","value":null,"first_cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C20.E14","propagation":[]},"events":[],"source_keys":["Q14","O04","O07","O08"],"given_source":"C20","guard_observed":[],"first_false_predicate":null}
```

<!-- T.sample -->
```jsonl
{"coord":"C02.E01","A":{"physical":{"lines":[1338,1338],"byte_range":[43895,44465],"five":[570,1,0,0,"4db04e14c03c"]},"payload":{"lines":[1338,1338],"byte_range":[43908,44464],"five":[556,0,0,0,"a7fdd1c39fd1"]},"key":"C02.E01","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1333,1333],"byte_range":[50433,51148],"five":[715,1,0,0,"586b7d8c1aa9"]},"payload":{"lines":[1333,1333],"byte_range":[50495,51145],"five":[650,0,0,0,"75c3625c2ae3"]},"key":"C02.E01","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C02.E05","A":{"physical":{"lines":[1339,1339],"byte_range":[44465,44961],"five":[496,1,0,0,"bae641144169"]},"payload":{"lines":[1339,1339],"byte_range":[44478,44960],"five":[482,0,0,0,"9e45273e01a0"]},"key":"C02.E05","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":[]},"events":0},"B":{"physical":{"lines":[1334,1334],"byte_range":[51148,51770],"five":[622,1,0,0,"1937d81106d2"]},"payload":{"lines":[1334,1334],"byte_range":[51211,51767],"five":[556,0,0,0,"9fb772733e5c"]},"key":"C02.E05","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":[]},"events":0}}
{"coord":"C02.E02","A":{"physical":{"lines":[1340,1340],"byte_range":[44961,45731],"five":[770,1,0,0,"25ebbe3faeb5"]},"payload":{"lines":[1340,1340],"byte_range":[44974,45730],"five":[756,0,0,0,"eb94983e7730"]},"key":"C02.E02","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1335,1335],"byte_range":[51770,52722],"five":[952,1,0,0,"f4c719c517d7"]},"payload":{"lines":[1335,1335],"byte_range":[51833,52719],"five":[886,0,0,0,"823a737064a9"]},"key":"C02.E02","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1}}
{"coord":"C02.E03","A":{"physical":{"lines":[1341,1341],"byte_range":[45731,46507],"five":[776,1,0,0,"64f9a6725ba0"]},"payload":{"lines":[1341,1341],"byte_range":[45744,46506],"five":[762,0,0,0,"777046decd6c"]},"key":"C02.E03","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1336,1336],"byte_range":[52722,53683],"five":[961,1,0,0,"25d84a5d8d8a"]},"payload":{"lines":[1336,1336],"byte_range":[52788,53680],"five":[892,0,0,0,"0d096b5bf735"]},"key":"C02.E03","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C02.E04","A":{"physical":{"lines":[1342,1342],"byte_range":[46507,47281],"five":[774,1,0,0,"d3381897e402"]},"payload":{"lines":[1342,1342],"byte_range":[46520,47280],"five":[760,0,0,0,"8264ee08e18e"]},"key":"C02.E04","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1337,1337],"byte_range":[53683,54641],"five":[958,1,0,0,"2b01cfa12df8"]},"payload":{"lines":[1337,1337],"byte_range":[53748,54638],"five":[890,0,0,0,"4d61600db0f8"]},"key":"C02.E04","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C02.E06","A":{"physical":{"lines":[1343,1343],"byte_range":[47281,47859],"five":[578,1,0,0,"fa53f0e13d94"]},"payload":{"lines":[1343,1343],"byte_range":[47294,47858],"five":[564,0,0,0,"a72f07727fac"]},"key":"C02.E06","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E06"]},"events":0},"B":{"physical":{"lines":[1338,1338],"byte_range":[54641,55361],"five":[720,1,0,0,"b69f78d7e2c4"]},"payload":{"lines":[1338,1338],"byte_range":[54702,55358],"five":[656,0,0,0,"4ef9bae45ac1"]},"key":"C02.E06","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E06"]},"events":0}}
{"coord":"C02.E07","A":{"physical":{"lines":[1344,1344],"byte_range":[47859,48437],"five":[578,1,0,0,"cb582e3e9a78"]},"payload":{"lines":[1344,1344],"byte_range":[47872,48436],"five":[564,0,0,0,"dad8ef4025fa"]},"key":"C02.E07","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07"]},"events":0},"B":{"physical":{"lines":[1339,1339],"byte_range":[55361,56081],"five":[720,1,0,0,"142da83e6f83"]},"payload":{"lines":[1339,1339],"byte_range":[55422,56078],"five":[656,0,0,0,"34449bda5f70"]},"key":"C02.E07","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07"]},"events":0}}
{"coord":"C02.E08","A":{"physical":{"lines":[1345,1345],"byte_range":[48437,49025],"five":[588,1,0,0,"f9c5b0d61705"]},"payload":{"lines":[1345,1345],"byte_range":[48450,49024],"five":[574,0,0,0,"b67cbc3a990f"]},"key":"C02.E08","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E08"]},"events":0},"B":{"physical":{"lines":[1340,1340],"byte_range":[56081,56821],"five":[740,1,0,0,"9181beb1f578"]},"payload":{"lines":[1340,1340],"byte_range":[56152,56818],"five":[666,0,0,0,"564abd9a8610"]},"key":"C02.E08","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E08"]},"events":0}}
{"coord":"C02.E09","A":{"physical":{"lines":[1346,1346],"byte_range":[49025,49605],"five":[580,1,0,0,"f09f57794fbb"]},"payload":{"lines":[1346,1346],"byte_range":[49038,49604],"five":[566,0,0,0,"32bd241185d2"]},"key":"C02.E09","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E09"]},"events":0},"B":{"physical":{"lines":[1341,1341],"byte_range":[56821,57545],"five":[724,1,0,0,"38d157383a99"]},"payload":{"lines":[1341,1341],"byte_range":[56884,57542],"five":[658,0,0,0,"56448bb7ab96"]},"key":"C02.E09","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E09"]},"events":0}}
{"coord":"C02.E10","A":{"physical":{"lines":[1347,1347],"byte_range":[49605,50191],"five":[586,1,0,0,"90a367206783"]},"payload":{"lines":[1347,1347],"byte_range":[49618,50190],"five":[572,0,0,0,"75ca9d5e6925"]},"key":"C02.E10","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E10"]},"events":0},"B":{"physical":{"lines":[1342,1342],"byte_range":[57545,58279],"five":[734,1,0,0,"187803a59dbe"]},"payload":{"lines":[1342,1342],"byte_range":[57608,58276],"five":[668,0,0,0,"41fbd77edb95"]},"key":"C02.E10","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E10"]},"events":0}}
{"coord":"C02.E11","A":{"physical":{"lines":[1348,1348],"byte_range":[50191,50785],"five":[594,1,0,0,"3eaab42f1b3c"]},"payload":{"lines":[1348,1348],"byte_range":[50204,50784],"five":[580,0,0,0,"5fd1445f28be"]},"key":"C02.E11","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11"]},"events":0},"B":{"physical":{"lines":[1343,1343],"byte_range":[58279,59023],"five":[744,1,0,0,"618ef5fb3e53"]},"payload":{"lines":[1343,1343],"byte_range":[58342,59020],"five":[678,0,0,0,"f0b67214aa22"]},"key":"C02.E11","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11"]},"events":0}}
{"coord":"C02.E12","A":{"physical":{"lines":[1349,1349],"byte_range":[50785,51801],"five":[1016,1,0,0,"713913683118"]},"payload":{"lines":[1349,1349],"byte_range":[50798,51800],"five":[1002,0,0,0,"0d73e7e5c46f"]},"key":"C02.E12","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12"]},"events":0},"B":{"physical":{"lines":[1344,1344],"byte_range":[59023,60249],"five":[1226,1,0,0,"80156a83021d"]},"payload":{"lines":[1344,1344],"byte_range":[59096,60246],"five":[1150,0,0,0,"29feaa731292"]},"key":"C02.E12","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12"]},"events":0}}
{"coord":"C02.E13","A":{"physical":{"lines":[1350,1350],"byte_range":[51801,52621],"five":[820,1,0,0,"fba4281f715e"]},"payload":{"lines":[1350,1350],"byte_range":[51814,52620],"five":[806,0,0,0,"1c7ab7815cde"]},"key":"C02.E13","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E13"]},"events":0},"B":{"physical":{"lines":[1345,1345],"byte_range":[60249,61263],"five":[1014,1,0,0,"215ec8ec62ae"]},"payload":{"lines":[1345,1345],"byte_range":[60328,61260],"five":[932,0,0,0,"5e64bf9d302d"]},"key":"C02.E13","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E13"]},"events":0}}
{"coord":"C02.E14","A":{"physical":{"lines":[1351,1351],"byte_range":[52621,53430],"five":[809,1,0,0,"5217d7cde2b6"]},"payload":{"lines":[1351,1351],"byte_range":[52634,53429],"five":[795,0,0,0,"a9905f577fcf"]},"key":"C02.E14","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E14"]},"events":0},"B":{"physical":{"lines":[1346,1346],"byte_range":[61263,62266],"five":[1003,1,0,0,"4d9265e4b6e2"]},"payload":{"lines":[1346,1346],"byte_range":[61342,62263],"five":[921,0,0,0,"b3c8d2cad67a"]},"key":"C02.E14","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E14"]},"events":0}}
{"coord":"C03.E01","A":{"physical":{"lines":[1352,1352],"byte_range":[53430,54012],"five":[582,1,0,0,"99cb5634bd7c"]},"payload":{"lines":[1352,1352],"byte_range":[53443,54011],"five":[568,0,0,0,"d56db1a56dae"]},"key":"C03.E01","value":{"type":"u16","value":32928,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1347,1347],"byte_range":[62266,62993],"five":[727,1,0,0,"f816ffe2c9b2"]},"payload":{"lines":[1347,1347],"byte_range":[62328,62990],"five":[662,0,0,0,"069fd1af7d82"]},"key":"C03.E01","value":{"type":"u16","value":32928,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C03.E05","A":{"physical":{"lines":[1353,1353],"byte_range":[54012,54598],"five":[586,1,0,0,"058f5326a624"]},"payload":{"lines":[1353,1353],"byte_range":[54025,54597],"five":[572,0,0,0,"e70a8c604ab9"]},"key":"C03.E05","value":{"type":"u16","value":3840,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1348,1348],"byte_range":[62993,63725],"five":[732,1,0,0,"3a606e2b1552"]},"payload":{"lines":[1348,1348],"byte_range":[63056,63722],"five":[666,0,0,0,"f6865bba2422"]},"key":"C03.E05","value":{"type":"u16","value":3840,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C03.E02","A":{"physical":{"lines":[1354,1354],"byte_range":[54598,55376],"five":[778,1,0,0,"1bedb4d0146d"]},"payload":{"lines":[1354,1354],"byte_range":[54611,55375],"five":[764,0,0,0,"66c6914c9d8d"]},"key":"C03.E02","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1349,1349],"byte_range":[63725,64685],"five":[960,1,0,0,"94da442ca511"]},"payload":{"lines":[1349,1349],"byte_range":[63788,64682],"five":[894,0,0,0,"56649b30b096"]},"key":"C03.E02","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E03","A":{"physical":{"lines":[1355,1355],"byte_range":[55376,56164],"five":[788,1,0,0,"a94e3008795c"]},"payload":{"lines":[1355,1355],"byte_range":[55389,56163],"five":[774,0,0,0,"1198d0ce846c"]},"key":"C03.E03","value":{"type":"int","value":128,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1350,1350],"byte_range":[64685,65658],"five":[973,1,0,0,"2a366084099a"]},"payload":{"lines":[1350,1350],"byte_range":[64751,65655],"five":[904,0,0,0,"fd619274bda6"]},"key":"C03.E03","value":{"type":"int","value":128,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E04","A":{"physical":{"lines":[1356,1356],"byte_range":[56164,56946],"five":[782,1,0,0,"8f44bccb01fa"]},"payload":{"lines":[1356,1356],"byte_range":[56177,56945],"five":[768,0,0,0,"3580acf50d4e"]},"key":"C03.E04","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1351,1351],"byte_range":[65658,66624],"five":[966,1,0,0,"6ea84582274b"]},"payload":{"lines":[1351,1351],"byte_range":[65723,66621],"five":[898,0,0,0,"4d77d346a0fc"]},"key":"C03.E04","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E06","A":{"physical":{"lines":[1357,1357],"byte_range":[56946,57727],"five":[781,1,0,0,"dad0f9bb3355"]},"payload":{"lines":[1357,1357],"byte_range":[56959,57726],"five":[767,0,0,0,"9a383d33e6a0"]},"key":"C03.E06","value":{"type":"int","value":256,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1352,1352],"byte_range":[66624,67585],"five":[961,1,0,0,"68ac3b582727"]},"payload":{"lines":[1352,1352],"byte_range":[66685,67582],"five":[897,0,0,0,"c3cc92e6622c"]},"key":"C03.E06","value":{"type":"int","value":256,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E07","A":{"physical":{"lines":[1358,1358],"byte_range":[57727,58508],"five":[781,1,0,0,"0a09f7cc021e"]},"payload":{"lines":[1358,1358],"byte_range":[57740,58507],"five":[767,0,0,0,"a3f9d3e0a64e"]},"key":"C03.E07","value":{"type":"int","value":512,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1353,1353],"byte_range":[67585,68546],"five":[961,1,0,0,"7e235e0ef850"]},"payload":{"lines":[1353,1353],"byte_range":[67646,68543],"five":[897,0,0,0,"0bf7be23adfe"]},"key":"C03.E07","value":{"type":"int","value":512,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E08","A":{"physical":{"lines":[1359,1359],"byte_range":[58508,59311],"five":[803,1,0,0,"f3c19e7c421e"]},"payload":{"lines":[1359,1359],"byte_range":[58521,59310],"five":[789,0,0,0,"f5d1108adaa3"]},"key":"C03.E08","value":{"type":"int","value":1024,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1354,1354],"byte_range":[68546,69539],"five":[993,1,0,0,"b9681b66bc47"]},"payload":{"lines":[1354,1354],"byte_range":[68617,69536],"five":[919,0,0,0,"7bec6c8ad208"]},"key":"C03.E08","value":{"type":"int","value":1024,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E09","A":{"physical":{"lines":[1360,1360],"byte_range":[59311,60098],"five":[787,1,0,0,"3e36cf67abba"]},"payload":{"lines":[1360,1360],"byte_range":[59324,60097],"five":[773,0,0,0,"ce4bea7fffc6"]},"key":"C03.E09","value":{"type":"int","value":2048,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1355,1355],"byte_range":[69539,70508],"five":[969,1,0,0,"a293ccb81a58"]},"payload":{"lines":[1355,1355],"byte_range":[69602,70505],"five":[903,0,0,0,"9c822bc1b82d"]},"key":"C03.E09","value":{"type":"int","value":2048,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E10","A":{"physical":{"lines":[1361,1361],"byte_range":[60098,61079],"five":[981,1,0,0,"940db0947d9b"]},"payload":{"lines":[1361,1361],"byte_range":[60111,61078],"five":[967,0,0,0,"98d4d92a7427"]},"key":"C03.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1356,1356],"byte_range":[70508,71707],"five":[1199,1,0,0,"c3aef999327f"]},"payload":{"lines":[1356,1356],"byte_range":[70571,71704],"five":[1133,0,0,0,"1b3356fc5de3"]},"key":"C03.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"cause":null,"events":1}}
{"coord":"C03.E11","A":{"physical":{"lines":[1362,1362],"byte_range":[61079,61703],"five":[624,1,0,0,"e0e7e3bd6ee0"]},"payload":{"lines":[1362,1362],"byte_range":[61092,61702],"five":[610,0,0,0,"f8a748ea3ea2"]},"key":"C03.E11","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":[]},"events":0},"B":{"physical":{"lines":[1357,1357],"byte_range":[71707,72485],"five":[778,1,0,0,"13f7a4ac506e"]},"payload":{"lines":[1357,1357],"byte_range":[71770,72482],"five":[712,0,0,0,"81451eb7fcc1"]},"key":"C03.E11","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":[]},"events":0}}
{"coord":"C03.E12","A":{"physical":{"lines":[1363,1363],"byte_range":[61703,62714],"five":[1011,1,0,0,"795b200dec86"]},"payload":{"lines":[1363,1363],"byte_range":[61716,62713],"five":[997,0,0,0,"dba70764dba6"]},"key":"C03.E12","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12"]},"events":0},"B":{"physical":{"lines":[1358,1358],"byte_range":[72485,73702],"five":[1217,1,0,0,"6a5ca32a7254"]},"payload":{"lines":[1358,1358],"byte_range":[72558,73699],"five":[1141,0,0,0,"8178e8fd1b02"]},"key":"C03.E12","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12"]},"events":0}}
{"coord":"C03.E13","A":{"physical":{"lines":[1364,1364],"byte_range":[62714,63529],"five":[815,1,0,0,"bf13a5cf814c"]},"payload":{"lines":[1364,1364],"byte_range":[62727,63528],"five":[801,0,0,0,"209fe8063af2"]},"key":"C03.E13","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E13"]},"events":0},"B":{"physical":{"lines":[1359,1359],"byte_range":[73702,74707],"five":[1005,1,0,0,"56258d8c52d5"]},"payload":{"lines":[1359,1359],"byte_range":[73781,74704],"five":[923,0,0,0,"25bd0b773499"]},"key":"C03.E13","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E13"]},"events":0}}
{"coord":"C03.E14","A":{"physical":{"lines":[1365,1365],"byte_range":[63529,64333],"five":[804,1,0,0,"d00d306aa0e1"]},"payload":{"lines":[1365,1365],"byte_range":[63542,64332],"five":[790,0,0,0,"f4bcc965f574"]},"key":"C03.E14","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E14"]},"events":0},"B":{"physical":{"lines":[1360,1360],"byte_range":[74707,75701],"five":[994,1,0,0,"7f7a4bfeabd4"]},"payload":{"lines":[1360,1360],"byte_range":[74786,75698],"five":[912,0,0,0,"e7afe64d8733"]},"key":"C03.E14","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E14"]},"events":0}}
{"coord":"C07.E01","A":{"physical":{"lines":[1408,1408],"byte_range":[102287,102860],"five":[573,1,0,0,"15ef7a5ee6f7"]},"payload":{"lines":[1408,1408],"byte_range":[102300,102859],"five":[559,0,0,0,"90fbcc6a1836"]},"key":"C07.E01","value":{"type":"u16","value":32,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1403,1403],"byte_range":[122175,122893],"five":[718,1,0,0,"831fead7b1c1"]},"payload":{"lines":[1403,1403],"byte_range":[122237,122890],"five":[653,0,0,0,"2d13a72eb62c"]},"key":"C07.E01","value":{"type":"u16","value":32,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C07.E05","A":{"physical":{"lines":[1409,1409],"byte_range":[102860,103446],"five":[586,1,0,0,"adf78a1c47eb"]},"payload":{"lines":[1409,1409],"byte_range":[102873,103445],"five":[572,0,0,0,"0bf80c3f7efa"]},"key":"C07.E05","value":{"type":"u16","value":2048,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1404,1404],"byte_range":[122893,123625],"five":[732,1,0,0,"a90bf4600899"]},"payload":{"lines":[1404,1404],"byte_range":[122956,123622],"five":[666,0,0,0,"f7545af28d2c"]},"key":"C07.E05","value":{"type":"u16","value":2048,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C07.E02","A":{"physical":{"lines":[1410,1410],"byte_range":[103446,104218],"five":[772,1,0,0,"bd681be24717"]},"payload":{"lines":[1410,1410],"byte_range":[103459,104217],"five":[758,0,0,0,"0840510c958d"]},"key":"C07.E02","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1405,1405],"byte_range":[123625,124579],"five":[954,1,0,0,"77811679a541"]},"payload":{"lines":[1405,1405],"byte_range":[123688,124576],"five":[888,0,0,0,"237f9a1562ff"]},"key":"C07.E02","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E03","A":{"physical":{"lines":[1411,1411],"byte_range":[104218,104996],"five":[778,1,0,0,"e3c78ccd2e21"]},"payload":{"lines":[1411,1411],"byte_range":[104231,104995],"five":[764,0,0,0,"2d893e021b4c"]},"key":"C07.E03","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1406,1406],"byte_range":[124579,125542],"five":[963,1,0,0,"a7ddb8937e22"]},"payload":{"lines":[1406,1406],"byte_range":[124645,125539],"five":[894,0,0,0,"f968f3ea704d"]},"key":"C07.E03","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E04","A":{"physical":{"lines":[1412,1412],"byte_range":[104996,105772],"five":[776,1,0,0,"3ab86dbebd9d"]},"payload":{"lines":[1412,1412],"byte_range":[105009,105771],"five":[762,0,0,0,"1a1f7a234a7b"]},"key":"C07.E04","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1407,1407],"byte_range":[125542,126502],"five":[960,1,0,0,"88d0873cfa5a"]},"payload":{"lines":[1407,1407],"byte_range":[125607,126499],"five":[892,0,0,0,"42ac0a2f7fec"]},"key":"C07.E04","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E06","A":{"physical":{"lines":[1413,1413],"byte_range":[105772,106549],"five":[777,1,0,0,"bfadb4f99c3e"]},"payload":{"lines":[1413,1413],"byte_range":[105785,106548],"five":[763,0,0,0,"522f21b169d2"]},"key":"C07.E06","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1408,1408],"byte_range":[126502,127459],"five":[957,1,0,0,"48c23c2102e1"]},"payload":{"lines":[1408,1408],"byte_range":[126563,127456],"five":[893,0,0,0,"728e4f72425b"]},"key":"C07.E06","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E07","A":{"physical":{"lines":[1414,1414],"byte_range":[106549,107326],"five":[777,1,0,0,"a5c3eda3c03b"]},"payload":{"lines":[1414,1414],"byte_range":[106562,107325],"five":[763,0,0,0,"090520688459"]},"key":"C07.E07","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1409,1409],"byte_range":[127459,128416],"five":[957,1,0,0,"a21b44d209e6"]},"payload":{"lines":[1409,1409],"byte_range":[127520,128413],"five":[893,0,0,0,"d8baa88a4ea9"]},"key":"C07.E07","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E08","A":{"physical":{"lines":[1415,1415],"byte_range":[107326,108123],"five":[797,1,0,0,"b9910ed8eb1c"]},"payload":{"lines":[1415,1415],"byte_range":[107339,108122],"five":[783,0,0,0,"f12f1175951e"]},"key":"C07.E08","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1410,1410],"byte_range":[128416,129403],"five":[987,1,0,0,"ff118763bfba"]},"payload":{"lines":[1410,1410],"byte_range":[128487,129400],"five":[913,0,0,0,"eb979570892a"]},"key":"C07.E08","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E09","A":{"physical":{"lines":[1416,1416],"byte_range":[108123,108910],"five":[787,1,0,0,"c4e845fad413"]},"payload":{"lines":[1416,1416],"byte_range":[108136,108909],"five":[773,0,0,0,"01d2eea11a20"]},"key":"C07.E09","value":{"type":"int","value":2048,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1411,1411],"byte_range":[129403,130372],"five":[969,1,0,0,"021e28c85e1b"]},"payload":{"lines":[1411,1411],"byte_range":[129466,130369],"five":[903,0,0,0,"378c6d3d0721"]},"key":"C07.E09","value":{"type":"int","value":2048,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E10","A":{"physical":{"lines":[1417,1417],"byte_range":[108910,109524],"five":[614,1,0,0,"5196c9980bb3"]},"payload":{"lines":[1417,1417],"byte_range":[108923,109523],"five":[600,0,0,0,"75a343bf9e46"]},"key":"C07.E10","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E10","propagation":[]},"events":0},"B":{"physical":{"lines":[1412,1412],"byte_range":[130372,131138],"five":[766,1,0,0,"05fefbc2f7ab"]},"payload":{"lines":[1412,1412],"byte_range":[130435,131135],"five":[700,0,0,0,"5179f41dfe85"]},"key":"C07.E10","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E10","propagation":[]},"events":0}}
{"coord":"C07.E11","A":{"physical":{"lines":[1418,1418],"byte_range":[109524,110513],"five":[989,1,0,0,"cb1119656cd3"]},"payload":{"lines":[1418,1418],"byte_range":[109537,110512],"five":[975,0,0,0,"03cc207c7485"]},"key":"C07.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1413,1413],"byte_range":[131138,132347],"five":[1209,1,0,0,"b1b0c3a9f934"]},"payload":{"lines":[1413,1413],"byte_range":[131201,132344],"five":[1143,0,0,0,"491a7a67a907"]},"key":"C07.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"cause":null,"events":1}}
{"coord":"C07.E12","A":{"physical":{"lines":[1419,1419],"byte_range":[110513,112221],"five":[1708,1,0,0,"b4e01ea689e1"]},"payload":{"lines":[1419,1419],"byte_range":[110526,112220],"five":[1694,0,0,0,"a9df0a3d4eb7"]},"key":"C07.E12","value":{"type":"bool","value":false,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1414,1414],"byte_range":[132347,134369],"five":[2022,1,0,0,"826a43760212"]},"payload":{"lines":[1414,1414],"byte_range":[132420,134366],"five":[1946,0,0,0,"e5c1ca1ae800"]},"key":"C07.E12","value":{"type":"bool","value":false,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E13","A":{"physical":{"lines":[1420,1420],"byte_range":[112221,113062],"five":[841,1,0,0,"66e0a2896fdc"]},"payload":{"lines":[1420,1420],"byte_range":[112234,113061],"five":[827,0,0,0,"16ed9e0f7cc6"]},"key":"C07.E13","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E13","propagation":[]},"events":0},"B":{"physical":{"lines":[1415,1415],"byte_range":[134369,135404],"five":[1035,1,0,0,"15d9800a2231"]},"payload":{"lines":[1415,1415],"byte_range":[134448,135401],"five":[953,0,0,0,"8d5903c0ee3c"]},"key":"C07.E13","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E13","propagation":[]},"events":0}}
{"coord":"C07.E14","A":{"physical":{"lines":[1421,1421],"byte_range":[113062,115165],"five":[2103,1,0,0,"e0dfdf5631ab"]},"payload":{"lines":[1421,1421],"byte_range":[113075,115164],"five":[2089,0,0,0,"dd119f17bf8c"]},"key":"C07.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"cause":null,"events":3},"B":{"physical":{"lines":[1416,1416],"byte_range":[135404,137925],"five":[2521,1,0,0,"fc5759629e63"]},"payload":{"lines":[1416,1416],"byte_range":[135483,137922],"five":[2439,0,0,0,"53dc25a2e24a"]},"key":"C07.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"cause":null,"events":3}}
{"coord":"C12.E01","A":{"physical":{"lines":[1478,1478],"byte_range":[162990,163480],"five":[490,1,0,0,"27743fddcca3"]},"payload":{"lines":[1478,1478],"byte_range":[163003,163479],"five":[476,0,0,0,"61b2f68401c9"]},"key":"C12.E01","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":[]},"events":0},"B":{"physical":{"lines":[1473,1473],"byte_range":[196590,197205],"five":[615,1,0,0,"0fead5eecfb9"]},"payload":{"lines":[1473,1473],"byte_range":[196652,197202],"five":[550,0,0,0,"9f2da074be07"]},"key":"C12.E01","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":[]},"events":0}}
{"coord":"C12.E05","A":{"physical":{"lines":[1479,1479],"byte_range":[163480,164057],"five":[577,1,0,0,"c63e1a7f95fa"]},"payload":{"lines":[1479,1479],"byte_range":[163493,164056],"five":[563,0,0,0,"fe6b06a6e3e1"]},"key":"C12.E05","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1474,1474],"byte_range":[197205,197928],"five":[723,1,0,0,"866e4a2aae20"]},"payload":{"lines":[1474,1474],"byte_range":[197268,197925],"five":[657,0,0,0,"0a270fd3f776"]},"key":"C12.E05","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C12.E02","A":{"physical":{"lines":[1480,1480],"byte_range":[164057,164633],"five":[576,1,0,0,"6727a3ee6655"]},"payload":{"lines":[1480,1480],"byte_range":[164070,164632],"five":[562,0,0,0,"dc6cc0aa670a"]},"key":"C12.E02","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E02"]},"events":0},"B":{"physical":{"lines":[1475,1475],"byte_range":[197928,198648],"five":[720,1,0,0,"83375b307699"]},"payload":{"lines":[1475,1475],"byte_range":[197991,198645],"five":[654,0,0,0,"77470703ed6b"]},"key":"C12.E02","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E02"]},"events":0}}
{"coord":"C12.E03","A":{"physical":{"lines":[1481,1481],"byte_range":[164633,165212],"five":[579,1,0,0,"a0539328240c"]},"payload":{"lines":[1481,1481],"byte_range":[164646,165211],"five":[565,0,0,0,"2c4d0938aa09"]},"key":"C12.E03","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E03"]},"events":0},"B":{"physical":{"lines":[1476,1476],"byte_range":[198648,199374],"five":[726,1,0,0,"3335c47acbd7"]},"payload":{"lines":[1476,1476],"byte_range":[198714,199371],"five":[657,0,0,0,"9a5fff080cda"]},"key":"C12.E03","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E03"]},"events":0}}
{"coord":"C12.E04","A":{"physical":{"lines":[1482,1482],"byte_range":[165212,165790],"five":[578,1,0,0,"76596168d9b6"]},"payload":{"lines":[1482,1482],"byte_range":[165225,165789],"five":[564,0,0,0,"61c6c155ff22"]},"key":"C12.E04","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E04"]},"events":0},"B":{"physical":{"lines":[1477,1477],"byte_range":[199374,200098],"five":[724,1,0,0,"a77277547acd"]},"payload":{"lines":[1477,1477],"byte_range":[199439,200095],"five":[656,0,0,0,"6a195fe27daf"]},"key":"C12.E04","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E04"]},"events":0}}
{"coord":"C12.E06","A":{"physical":{"lines":[1483,1483],"byte_range":[165790,166561],"five":[771,1,0,0,"86866d2c7b20"]},"payload":{"lines":[1483,1483],"byte_range":[165803,166560],"five":[757,0,0,0,"27c0a4aa558b"]},"key":"C12.E06","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1478,1478],"byte_range":[200098,201049],"five":[951,1,0,0,"f64777d7fb72"]},"payload":{"lines":[1478,1478],"byte_range":[200159,201046],"five":[887,0,0,0,"9a8b8381ea6a"]},"key":"C12.E06","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E07","A":{"physical":{"lines":[1484,1484],"byte_range":[166561,167332],"five":[771,1,0,0,"6690ceec345a"]},"payload":{"lines":[1484,1484],"byte_range":[166574,167331],"five":[757,0,0,0,"1abe8645940c"]},"key":"C12.E07","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1479,1479],"byte_range":[201049,202000],"five":[951,1,0,0,"f09bfea00ae6"]},"payload":{"lines":[1479,1479],"byte_range":[201110,201997],"five":[887,0,0,0,"37304c65cd3e"]},"key":"C12.E07","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E08","A":{"physical":{"lines":[1485,1485],"byte_range":[167332,168123],"five":[791,1,0,0,"ea644fd58d58"]},"payload":{"lines":[1485,1485],"byte_range":[167345,168122],"five":[777,0,0,0,"8c65055327d3"]},"key":"C12.E08","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1480,1480],"byte_range":[202000,202981],"five":[981,1,0,0,"d7860f54badb"]},"payload":{"lines":[1480,1480],"byte_range":[202071,202978],"five":[907,0,0,0,"b244bf68ac91"]},"key":"C12.E08","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E09","A":{"physical":{"lines":[1486,1486],"byte_range":[168123,168898],"five":[775,1,0,0,"be9bf3defcda"]},"payload":{"lines":[1486,1486],"byte_range":[168136,168897],"five":[761,0,0,0,"d97d17286883"]},"key":"C12.E09","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1481,1481],"byte_range":[202981,203938],"five":[957,1,0,0,"7fdba48b8fc6"]},"payload":{"lines":[1481,1481],"byte_range":[203044,203935],"five":[891,0,0,0,"12d99d434af6"]},"key":"C12.E09","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E10","A":{"physical":{"lines":[1487,1487],"byte_range":[168898,169512],"five":[614,1,0,0,"5ac4feffc788"]},"payload":{"lines":[1487,1487],"byte_range":[168911,169511],"five":[600,0,0,0,"a0a06384f342"]},"key":"C12.E10","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E10","propagation":[]},"events":0},"B":{"physical":{"lines":[1482,1482],"byte_range":[203938,204704],"five":[766,1,0,0,"d81ddf7506f1"]},"payload":{"lines":[1482,1482],"byte_range":[204001,204701],"five":[700,0,0,0,"587e9ed31b27"]},"key":"C12.E10","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E10","propagation":[]},"events":0}}
{"coord":"C12.E11","A":{"physical":{"lines":[1488,1488],"byte_range":[169512,170501],"five":[989,1,0,0,"66a2b3d8815c"]},"payload":{"lines":[1488,1488],"byte_range":[169525,170500],"five":[975,0,0,0,"9632e3580545"]},"key":"C12.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1483,1483],"byte_range":[204704,205913],"five":[1209,1,0,0,"0235ba368d93"]},"payload":{"lines":[1483,1483],"byte_range":[204767,205910],"five":[1143,0,0,0,"0a2c00658e28"]},"key":"C12.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"cause":null,"events":1}}
{"coord":"C12.E12","A":{"physical":{"lines":[1489,1489],"byte_range":[170501,172317],"five":[1816,1,0,0,"94d1d7eac7c1"]},"payload":{"lines":[1489,1489],"byte_range":[170514,172316],"five":[1802,0,0,0,"78d3e078b971"]},"key":"C12.E12","value":{"type":"bool","value":true,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1484,1484],"byte_range":[205913,208059],"five":[2146,1,0,0,"4832af9ac424"]},"payload":{"lines":[1484,1484],"byte_range":[205986,208056],"five":[2070,0,0,0,"9c99c61123b9"]},"key":"C12.E12","value":{"type":"bool","value":true,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E13","A":{"physical":{"lines":[1490,1490],"byte_range":[172317,174427],"five":[2110,1,0,0,"100e681784dd"]},"payload":{"lines":[1490,1490],"byte_range":[172330,174426],"five":[2096,0,0,0,"c64aafdef76c"]},"key":"C12.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":1,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":1,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"cause":null,"events":3},"B":{"physical":{"lines":[1485,1485],"byte_range":[208059,210587],"five":[2528,1,0,0,"ada8ff9f1067"]},"payload":{"lines":[1485,1485],"byte_range":[208138,210584],"five":[2446,0,0,0,"34dcc9512d1e"]},"key":"C12.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":1,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":1,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"cause":null,"events":3}}
{"coord":"C12.E14","A":{"physical":{"lines":[1491,1491],"byte_range":[174427,175256],"five":[829,1,0,0,"346b59d2159f"]},"payload":{"lines":[1491,1491],"byte_range":[174440,175255],"five":[815,0,0,0,"4c23df045020"]},"key":"C12.E14","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E14","propagation":[]},"events":0},"B":{"physical":{"lines":[1486,1486],"byte_range":[210587,211610],"five":[1023,1,0,0,"f9d2a1e96782"]},"payload":{"lines":[1486,1486],"byte_range":[210666,211607],"five":[941,0,0,0,"a39b3aa42d86"]},"key":"C12.E14","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E14","propagation":[]},"events":0}}
```

<!-- T.totals -->
```jsonl
{"counts":[280,202,78,228],"dual":[560,404,156,456],"route_counts":{"W49 absent":2,"LBA":5,"CHS":13},"write_paths":{"default":7,"current":6},"guard_word_reads":50,"same_value_writes":2}
```
