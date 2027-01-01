---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-GPT-ENTRY-EXTENTS-251
batch: 251
record_type: gpt_entry_extent_analysis
evidence_class: 固定源码、普通给值及具名原件
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_short12: 91e36d796a73
exec_parent_short12: 9bb78cf23db5
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/321-kernel-gpt-entry-extents-contract.md
- mykernel/block/efi.h
- mykernel/include/uapi/linux/uuid.h
- mykernel/include/linux/compiler/compiler_attributes.h
- mykernel/include/linux/block/efi.h
- mykernel/include/uapi/linux/types.h
- mykernel/block/part_efi.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/kernel-gpt-entry-extents-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml
status: final
phase: 2
open_questions:
- R249-01、R250-01、R250-02 及两份集合各待独立重核和判定。
- 同一活动构建中的 GPT 读取、验证、登记与后续消费仍需另授权取证。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
signed_by: MYOS2-LEAD-002-CODEX-EXEC-111
author_task_id: 01a2bf28-bd26-7de2-a86e-649e68273210
turn_id: 01a2bf28-c8af-7863-8c09-f54f07576d11
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-29T08:40:39.178365+08:00'
P13:
  native:
    ordinal: 702
    physical: 703
    utc: '2026-12-29T00:40:36.348Z'
    sha256_short12: 2e8990097db3
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 108648
  - 108412
  - 0
  - 75
  - 0
  - 108723
  total:
  - 23672981
  - 23125772
  - 0
  - 78776
  - 12415
  - 23751757
  peak_input: 444315
  peak_native:
    ordinal: 538
    physical: 539
    utc: '2026-12-29T00:35:38.994Z'
    sha256_short12: 813263144da6
  peak_last:
  - 444315
  - 444210
  - 0
  - 6640
  - 460
  - 450955
  peak_total:
  - 21760326
  - 21314859
  - 0
  - 65551
  - 11186
  - 21825877
  context_window: 475000
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
preprocessing: NOT_RUN
compilation: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
VM: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
graph_sources: &id001
  A:
    artifact: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/facts-and-boundaries.yaml
    blob: 29d2743cb010
    five:
    - 379179
    - 1013
    - 0
    - 0
    - 5bb31bae8ce6
    last:
      lines:
      - 1013
      - 1013
      byte_range:
      - 378555
      - 379179
      five:
      - 624
      - 1
      - 0
      - 0
      - 0202abf25d68
  B:
    artifact: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/kernel-gpt-entry-extents-paths.dot
    blob: f515f8a2d137
    five:
    - 462551
    - 996
    - 0
    - 0
    - 6a4c2eb2faa4
    last:
      lines:
      - 996
      - 996
      byte_range:
      - 462549
      - 462551
      five:
      - 2
      - 1
      - 0
      - 0
      - 412ca345ccf7
T_current_sample:
  stage: T
  own_acquired_at: '2026-12-29T08:40:36.187283+08:00'
  own_frozen_read_sha256_short12: d32ef31173d2
  native:
    ordinal: 701
    physical: 702
    utc: '2026-12-29T00:40:36.347Z'
    sha256_short12: 6eabf8ebb310
  graph_sources: *id001
  counts:
    A:
    - 48
    - 35
    - 13
    - 35
    B:
    - 48
    - 35
    - 13
    - 35
  combined:
  - 96
  - 70
  - 26
  - 70
consumed_deferred:
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml
  version: 251 作者冻结原件（发表前）
  blob: b780abccb88e
  five:
  - 6317915
  - 13758
  - 0
  - 0
  - b8afb50f102a
  last:
    lines:
    - 13758
    - 13758
    byte_range:
    - 6317573
    - 6317915
    five:
    - 342
    - 1
    - 0
    - 0
    - 242c9eb8ba53
  used:
    lines:
    - 450
    - 453
    byte_range:
    - 32091
    - 32216
    five:
    - 125
    - 4
    - 0
    - 0
    - 187faf133c3c
contract:
  path: agent-workspace/lead/MYOS2-LEAD-002/321-kernel-gpt-entry-extents-contract.md
  version: 91e36d796a73
  blob: 8e38eed80aaf
  five:
  - 55338
  - 473
  - 0
  - 7
  - d97fdfcced7b
  last:
    lines:
    - 473
    - 473
    byte_range:
    - 55088
    - 55338
    five:
    - 250
    - 1
    - 0
    - 0
    - 8e58c27c4346
  window:
    lines:
    - 95
    - 191
    byte_range:
    - 7455
    - 16755
    five:
    - 9300
    - 97
    - 0
    - 7
    - 2d81a625a4f1
source_windows:
  Q01:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 30
      - 30
      byte_range:
      - 893
      - 945
      five:
      - 52
      - 1
      - 0
      - 2
      - 260695e0ba59
    purpose: 签名字面量
  Q02:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 31
      - 31
      byte_range:
      - 945
      - 988
      five:
      - 43
      - 1
      - 0
      - 2
      - b05606e88d9b
    purpose: 修订字面量
  Q03:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 32
      - 32
      byte_range:
      - 988
      - 1032
      five:
      - 44
      - 1
      - 0
      - 3
      - e2d01516d038
    purpose: 主头 LBA=1
  Q04:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 57
      - 59
      byte_range:
      - 2071
      - 2135
      five:
      - 64
      - 3
      - 0
      - 12
      - 909ab90f0c2d
    purpose: 签名、修订与头尺寸的声明和次序
  Q05:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 64
      - 65
      byte_range:
      - 2223
      - 2278
      five:
      - 55
      - 2
      - 0
      - 8
      - 9c45ff2ccf4d
    purpose: 可用区两个字段的声明
  Q06:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 67
      - 69
      byte_range:
      - 2302
      - 2400
      five:
      - 98
      - 3
      - 0
      - 12
      - b5a68b7032fa
    purpose: 数组位置、项数与项宽声明
  Q07:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 86
      - 89
      byte_range:
      - 2822
      - 2938
      five:
      - 116
      - 4
      - 0
      - 14
      - 675727ef4525
    purpose: 两个 GUID 后为两个 LBA 字段
  Q08:
    path: mykernel/include/uapi/linux/uuid.h
    version: a039d9803ade
    blob: d309523e70d6
    five:
    - 1071
    - 37
    - 0
    - 103
    - 2b56067e653e
    last:
      lines:
      - 38
      - 38
      byte_range:
      - 1039
      - 1071
      five:
      - 32
      - 0
      - 0
      - 0
      - b5524bf96751
    window:
      lines:
      - 15
      - 17
      byte_range:
      - 336
      - 379
      five:
      - 43
      - 3
      - 0
      - 5
      - c51bbd7c5582
    purpose: 字节数组有 16 个元素。供说明项前缀，偏移由合同给定
  Q09:
    path: mykernel/include/linux/compiler/compiler_attributes.h
    version: a039d9803ade
    blob: 84864767a56a
    five:
    - 15066
    - 381
    - 0
    - 15
    - 527d2ccd8e9a
    last:
      lines:
      - 381
      - 381
      byte_range:
      - 15023
      - 15066
      five:
      - 43
      - 1
      - 0
      - 0
      - 3dd7a6a2b08d
    window:
      lines:
      - 285
      - 285
      byte_range:
      - 10991
      - 11059
      five:
      - 68
      - 1
      - 0
      - 0
      - 2fa9ca988527
    purpose: 属性宏的拼写。给定坐标说明中的类型语境
  O01:
    path: mykernel/include/linux/block/efi.h
    version: a039d9803ade
    blob: 9b04d6e4aa27
    five:
    - 47820
    - 1333
    - 0
    - 2733
    - 13b55e3cc83b
    last:
      lines:
      - 1333
      - 1333
      byte_range:
      - 47794
      - 47820
      five:
      - 26
      - 1
      - 0
      - 0
      - 801106c11c88
    window:
      lines:
      - 65
      - 65
      byte_range:
      - 2649
      - 2705
      five:
      - 56
      - 1
      - 0
      - 2
      - 8cb8de052ca7
    purpose: typedef 连到 guid_t，含对齐标记。无 GUID 值读取
  O02:
    path: mykernel/include/uapi/linux/types.h
    version: a039d9803ade
    blob: a4b78ee2a072
    five:
    - 1984
    - 66
    - 0
    - 105
    - c5be57340275
    last:
      lines:
      - 67
      - 67
      byte_range:
      - 1952
      - 1984
      five:
      - 32
      - 0
      - 0
      - 0
      - f0f80d8a7aba
    window:
      lines:
      - 32
      - 32
      byte_range:
      - 754
      - 788
      five:
      - 34
      - 1
      - 0
      - 3
      - 82ba8ca64dd7
    purpose: 名字的声明类型背景。模型未读名字
  O03:
    path: mykernel/include/uapi/linux/types.h
    version: a039d9803ade
    blob: a4b78ee2a072
    five:
    - 1984
    - 66
    - 0
    - 105
    - c5be57340275
    last:
      lines:
      - 67
      - 67
      byte_range:
      - 1952
      - 1984
      five:
      - 32
      - 0
      - 0
      - 0
      - f0f80d8a7aba
    window:
      lines:
      - 34
      - 34
      byte_range:
      - 822
      - 856
      five:
      - 34
      - 1
      - 0
      - 3
      - 0cdb04e5270c
    purpose: 头中四字节字段的类型连接
  O04:
    path: mykernel/include/uapi/linux/types.h
    version: a039d9803ade
    blob: a4b78ee2a072
    five:
    - 1984
    - 66
    - 0
    - 105
    - c5be57340275
    last:
      lines:
      - 67
      - 67
      byte_range:
      - 1952
      - 1984
      five:
      - 32
      - 0
      - 0
      - 0
      - f0f80d8a7aba
    window:
      lines:
      - 36
      - 36
      byte_range:
      - 890
      - 924
      five:
      - 34
      - 1
      - 0
      - 3
      - d0a6b21d93dc
    purpose: 头和项中八字节字段的类型连接
  O05:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 79
      - 83
      byte_range:
      - 2627
      - 2792
      five:
      - 165
      - 5
      - 0
      - 21
      - 29cdb93c9ae8
    purpose: 属性声明，模型未读属性位
  O06:
    path: mykernel/block/efi.h
    version: a039d9803ade
    blob: 1b37e8e462de
    five:
    - 3884
    - 116
    - 0
    - 370
    - 14ec5a746f96
    last:
      lines:
      - 116
      - 116
      byte_range:
      - 3877
      - 3884
      five:
      - 7
      - 1
      - 0
      - 0
      - 9a349bbd1a21
    window:
      lines:
      - 90
      - 92
      byte_range:
      - 2938
      - 3041
      five:
      - 103
      - 3
      - 0
      - 8
      - b6d43a1c3827
    purpose: 属性、名字和类型结尾，模型未读属性或名字
  O07:
    path: mykernel/block/part_efi.c
    version: a039d9803ade
    blob: 52ed73681c9c
    five:
    - 10805
    - 341
    - 0
    - 286
    - e9c1c80038a6
    last:
      lines:
      - 342
      - 342
      byte_range:
      - 10804
      - 10805
      five:
      - 1
      - 0
      - 0
      - 0
      - d10b36aa74a5
    window:
      lines:
      - 303
      - 303
      byte_range:
      - 9489
      - 9560
      five:
      - 71
      - 1
      - 0
      - 1
      - 44a5138860cc
    purpose: 注释中的除 512 换算
  O08:
    path: mykernel/block/part_efi.c
    version: a039d9803ade
    blob: 52ed73681c9c
    five:
    - 10805
    - 341
    - 0
    - 286
    - e9c1c80038a6
    last:
      lines:
      - 342
      - 342
      byte_range:
      - 10804
      - 10805
      five:
      - 1
      - 0
      - 0
      - 0
      - d10b36aa74a5
    window:
      lines:
      - 313
      - 313
      byte_range:
      - 9724
      - 9814
      five:
      - 90
      - 1
      - 0
      - 1
      - c3eab01cfbdb
    purpose: 注释中的项数和 limit 比较
  O09:
    path: mykernel/block/part_efi.c
    version: a039d9803ade
    blob: 52ed73681c9c
    five:
    - 10805
    - 341
    - 0
    - 286
    - e9c1c80038a6
    last:
      lines:
      - 342
      - 342
      byte_range:
      - 10804
      - 10805
      five:
      - 1
      - 0
      - 0
      - 0
      - d10b36aa74a5
    window:
      lines:
      - 316
      - 318
      byte_range:
      - 9878
      - 10031
      five:
      - 153
      - 3
      - 0
      - 7
      - 42673a213cab
    purpose: 注释中的首尾端取值与包含尾点的长度
  O10:
    path: mykernel/block/part_efi.c
    version: a039d9803ade
    blob: 52ed73681c9c
    five:
    - 10805
    - 341
    - 0
    - 286
    - e9c1c80038a6
    last:
      lines:
      - 342
      - 342
      byte_range:
      - 10804
      - 10805
      five:
      - 1
      - 0
      - 0
      - 0
      - d10b36aa74a5
    window:
      lines:
      - 320
      - 321
      byte_range:
      - 10032
      - 10105
      five:
      - 73
      - 2
      - 0
      - 5
      - 407a3619d109
    purpose: 仅定位注释验证调用。E11 的区间比较是题设
  O11:
    path: mykernel/block/part_efi.c
    version: a039d9803ade
    blob: 52ed73681c9c
    five:
    - 10805
    - 341
    - 0
    - 286
    - e9c1c80038a6
    last:
      lines:
      - 342
      - 342
      byte_range:
      - 10804
      - 10805
      five:
      - 1
      - 0
      - 0
      - 0
      - d10b36aa74a5
    window:
      lines:
      - 323
      - 323
      byte_range:
      - 10106
      - 10163
      five:
      - 57
      - 1
      - 0
      - 2
      - dd3894f6dc18
    purpose: 注释中的一基编号和扇区单位
---

# GPT 主分区表的项定位与扇区范围

18 案两路计算逐格一致。每路 216 格，141 格有值，75 格无值，产生 141 个结果事件。完整四个成功案都给出一基分区号、起始 512 字节扇区和扇区数。区间两端相等时保留一个逻辑块。

主头在第一个逻辑块的起点。头的签名和修订常量取自定义，表位置、项数、项宽和可用区两端依声明读入。所有偏移、尺寸域、稀疏视图、读取顺序及保护条件按合同 321。给定的字节范围从零起算，右端不含。逻辑块字节数 `B` 取 512 或 4096。先在 `H=B` 读取完整签名，再取修订版本和头大小。可用区读取 `A/Z`，表路径独立读取 `T/N/W`。

表占用 `[B×T, B×T+N×W)`，其尾端须落在容量 `K×B` 内或与其相等。覆盖的逻辑块数按 `N×W` 除 `B` 后向上取整，空表仍有零跨度。另一路编号守卫先检 `j<N`，其后要求 `j+1<F`。两路均到达后，所选项起点是 `B×T+j×W`，单项尾须在表内。给定的两个八字节字段位于项内 +32、+40。

首末 LBA 为 `X/Y`。取得两端并核 `X≤Y` 后，区间长 `Y−X+1` 个逻辑块。E11 先取可用区、长度及两端，再检 `A≤X`，成立时才检 `Y≤Z`。两比较结果为布尔值，false 仍是一笔 E11 结果。E12 只在 E11 为真时输出一基编号和两项按 `B/512` 换算的扇区数。B 路从自己的字节映射恢复半字，通过块内进位定位，以排他末扇区减首扇区核长度。扫描、验证调用和登记的引用是 `efi_partition` 内的注释。实际活动构建、布局、头/项校验和、保护 MBR、备用头、设备及登记效果均在当前证据范围之外。

## 逐案结果

| 案 | 每图有值格 | E05 数组 | E06 编号 | E08 首 | E09 尾 | E10 长 | E11 区间 | E12 扇区结果 | 两图 E12 实格 | 首停及影响 |
| --- | ---: | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | 12 | `[512,128,1024,1920,2]` | `3` | `60` | `64` | `5` | `true` | `[3,60,5]` | A.L791 / B.L978 | 默认主头和第三个一基分区号，起点 60、长度 5。 |
| C02 | 12 | `[4096,128,8192,9088,1]` | `1` | `40` | `44` | `5` | `true` | `[1,320,40]` | A.L804 / B.L979 | 4096 字节逻辑块，每块 8 个 512 字节扇区，首项结果 [1,320,40]。 |
| C03 | 12 | `[512,256,1024,2816,4]` | `3` | `60` | `64` | `5` | `true` | `[3,60,5]` | A.L817 / B.L980 | 256 字节步长令数组止于 2816，项起点 1536，区间仍为 60–64。 |
| C04 | 12 | `[512,128,1024,1920,2]` | `4` | `254` | `254` | `1` | `true` | `[4,254,1]` | A.L830 / B.L981 | 尾点 254 同时是起点，长度保留 1。 |
| C05 | 5 | `[512,128,1024,1024,0]` | `null` | `null` | `null` | `null` | `null` | `null` | A.L843 / B.L982 | 表的合法零跨度 [1024,1024)，E06 在 j<N 停止。 |
| C06 | 5 | `[512,128,1024,1920,2]` | `null` | `null` | `null` | `null` | `null` | `null` | A.L856 / B.L983 | j=N=7，F 未访。 |
| C07 | 5 | `[512,128,1024,1920,2]` | `null` | `null` | `null` | `null` | `null` | `null` | A.L869 / B.L984 | j 在数组内，通过 F>0；j+1=F 停止。 |
| C08 | 9 | `[512,128,1024,1920,2]` | `3` | `64` | `60` | `null` | `null` | `null` | A.L882 / B.L985 | 两端 64、60 均取得，倒序守卫挡下含端点差。 |
| C09 | 1 | `null` | `null` | `null` | `null` | `null` | `null` | `null` | A.L895 / B.L986 | 整数 0 来自完整 S，仍有 E01 事件，签名不合后 R/h 未访。 |
| C10 | 3 | `null` | `null` | `null` | `null` | `null` | `null` | `null` | A.L908 / B.L987 | T=2、N=7 已取得，W 仅低三字节，首缺 599；无 W 值。 |
| C11 | 8 | `[512,128,1024,1920,2]` | `3` | `null` | `64` | `null` | `null` | `null` | A.L921 / B.L988 | X 在 1312 全宽缺失，E09 自己取得 Y=64，E10 遇 X 缺即停。 |
| C12 | 8 | `[512,128,1024,1920,2]` | `3` | `60` | `null` | `null` | `null` | `null` | A.L934 / B.L989 | X=60，Y 低七字节可定位，首缺 1327，无 Y 值。 |
| C13 | 9 | `[512,128,1024,1920,2]` | `3` | `60` | `64` | `5` | `null` | `null` | A.L947 / B.L990 | 可用区 110–109 倒置，表路径及 5 块长度仍成立，E11 停于可用区。 |
| C14 | 11 | `[512,128,1024,1920,2]` | `3` | `33` | `64` | `32` | `false` | `null` | A.L960 / B.L991 | X=33、Y=64、L=32 均取得。A≤X 为 false，省去 Y≤Z 的比较。 |
| C15 | 11 | `[512,128,1024,1920,2]` | `3` | `60` | `255` | `196` | `false` | `null` | A.L973 / B.L992 | X=60、Y=255、L=196 均取得。Y≤Z 为 false。 |
| C16 | 5 | `null` | `3` | `null` | `null` | `null` | `null` | `null` | A.L986 / B.L993 | W=192 已取得，宽度域失败。编号 3 可独立得，E07 按顺序停于 E05。 |
| C17 | 5 | `null` | `3` | `null` | `null` | `null` | `null` | `null` | A.L999 / B.L994 | 容量 1536 字节小于数组的排他末端 1920；编号 3 仍可得。 |
| C18 | 8 | `[512,128,1024,1920,2]` | `3` | `71` | `null` | `null` | `null` | `null` | A.L1012 / B.L995 | V1 取得 X=71，在 1320 全缺 Y；V0 同址原字保留在另一视图。 |

## 源码窗的用途

| 槽 | 仓库原件 | 含尾短签 | 本件实际用处 |
| --- | --- | --- | --- |
| Q01 | `mykernel/block/efi.h` L30–30 | `260695e0ba59` | 签名字面量 |
| Q02 | `mykernel/block/efi.h` L31–31 | `b05606e88d9b` | 修订字面量 |
| Q03 | `mykernel/block/efi.h` L32–32 | `e2d01516d038` | 主头 LBA=1 |
| Q04 | `mykernel/block/efi.h` L57–59 | `909ab90f0c2d` | 签名、修订与头尺寸的声明和次序 |
| Q05 | `mykernel/block/efi.h` L64–65 | `9c45ff2ccf4d` | 可用区两个字段的声明 |
| Q06 | `mykernel/block/efi.h` L67–69 | `b5a68b7032fa` | 数组位置、项数与项宽声明 |
| Q07 | `mykernel/block/efi.h` L86–89 | `675727ef4525` | 两个 GUID 后为两个 LBA 字段 |
| Q08 | `mykernel/include/uapi/linux/uuid.h` L15–17 | `c51bbd7c5582` | 字节数组有 16 个元素。供说明项前缀，偏移由合同给定 |
| Q09 | `mykernel/include/linux/compiler/compiler_attributes.h` L285–285 | `2fa9ca988527` | 属性宏的拼写。给定坐标说明中的类型语境 |
| O01 | `mykernel/include/linux/block/efi.h` L65–65 | `8cb8de052ca7` | typedef 连到 guid_t，含对齐标记。无 GUID 值读取 |
| O02 | `mykernel/include/uapi/linux/types.h` L32–32 | `82ba8ca64dd7` | 名字的声明类型背景。模型未读名字 |
| O03 | `mykernel/include/uapi/linux/types.h` L34–34 | `0cdb04e5270c` | 头中四字节字段的类型连接 |
| O04 | `mykernel/include/uapi/linux/types.h` L36–36 | `d0a6b21d93dc` | 头和项中八字节字段的类型连接 |
| O05 | `mykernel/block/efi.h` L79–83 | `29cdb93c9ae8` | 属性声明，模型未读属性位 |
| O06 | `mykernel/block/efi.h` L90–92 | `b6d43a1c3827` | 属性、名字和类型结尾，模型未读属性或名字 |
| O07 | `mykernel/block/part_efi.c` L303–303 | `44a5138860cc` | 注释中的除 512 换算 |
| O08 | `mykernel/block/part_efi.c` L313–313 | `c3eab01cfbdb` | 注释中的项数和 limit 比较 |
| O09 | `mykernel/block/part_efi.c` L316–318 | `42673a213cab` | 注释中的首尾端取值与包含尾点的长度 |
| O10 | `mykernel/block/part_efi.c` L320–321 | `407a3619d109` | 仅定位注释验证调用。E11 的区间比较是题设 |
| O11 | `mykernel/block/part_efi.c` L323–323 | `dd3894f6dc18` | 注释中的一基编号和扇区单位 |

`R249-01`、`R250-01`、`R250-02` 在本批逐项补证，等独审核定。原作者与独审的历史处置分别保留。新增技术待证项 `MyOS2:251:U251-01` 要求把同一磁盘、活动构建、真实 GPT 读取、验证与登记消费联系到同一观察时序。完整 P9 与项目运行均为 NOT_RUN。

~~~yaml
T_current_graph_by_case:
  "C01": {"E01":{"A":{"key":["cells","C01","E01","output"],"cell":{"lines":[780,780],"byte_range":[30805,32234],"five":[1429,1,0,0,"825397f20688"]},"direction":["view","signature"]},"B":{"key":["E01","case_C01","output"],"cell":{"lines":[769,769],"byte_range":[42086,43776],"five":[1690,1,0,0,"2a9170ae66f1"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C01","E02","output"],"cell":{"lines":[781,781],"byte_range":[32234,34372],"five":[2138,1,0,0,"3ac38818ccf3"]},"direction":["signature","header"]},"B":{"key":["E02","case_C01","output"],"cell":{"lines":[788,788],"byte_range":[73210,75732],"five":[2522,1,0,0,"12adb9f6109c"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C01","E03","output"],"cell":{"lines":[782,782],"byte_range":[34372,36182],"five":[1810,1,0,0,"454bd66f685c"]},"direction":["header","usable"]},"B":{"key":["E03","case_C01","output"],"cell":{"lines":[807,807],"byte_range":[118928,121040],"five":[2112,1,0,0,"cb1bc5d65a9b"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C01","E04","output"],"cell":{"lines":[783,783],"byte_range":[36182,38088],"five":[1906,1,0,0,"7e93e5bfd19d"]},"direction":["header","table"]},"B":{"key":["E04","case_C01","output"],"cell":{"lines":[826,826],"byte_range":[157198,159444],"five":[2246,1,0,0,"db303ff5fa66"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C01","E05","output"],"cell":{"lines":[784,784],"byte_range":[38088,39901],"five":[1813,1,0,0,"7d0b3ae7871d"]},"direction":["table","array"]},"B":{"key":["E05","case_C01","output"],"cell":{"lines":[845,845],"byte_range":[197720,199855],"five":[2135,1,0,0,"093f1e2699d9"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C01","E06","output"],"cell":{"lines":[785,785],"byte_range":[39901,41746],"five":[1845,1,0,0,"22f0302cfdb5"]},"direction":["table","number"]},"B":{"key":["E06","case_C01","output"],"cell":{"lines":[864,864],"byte_range":[236958,239165],"five":[2207,1,0,0,"9f40f968353f"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C01","E07","output"],"cell":{"lines":[786,786],"byte_range":[41746,43128],"five":[1382,1,0,0,"8ba18c9c83d0"]},"direction":["array","entry"]},"B":{"key":["E07","case_C01","output"],"cell":{"lines":[883,883],"byte_range":[278116,279755],"five":[1639,1,0,0,"d0254f3b5f11"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1280]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C01","E08","output"],"cell":{"lines":[787,787],"byte_range":[43128,44142],"five":[1014,1,0,0,"4d32a10f6fd3"]},"direction":["entry","start"]},"B":{"key":["E08","case_C01","output"],"cell":{"lines":[902,902],"byte_range":[308014,309214],"five":[1200,1,0,0,"412f73c08528"]},"direction":["entry","start"]},"output":{"type":"int","value":60},"stop":null,"events":1},"E09":{"A":{"key":["cells","C01","E09","output"],"cell":{"lines":[788,788],"byte_range":[44142,45154],"five":[1012,1,0,0,"026f55113a07"]},"direction":["entry","last"]},"B":{"key":["E09","case_C01","output"],"cell":{"lines":[921,921],"byte_range":[328395,329593],"five":[1198,1,0,0,"433a10cdad1c"]},"direction":["entry","last"]},"output":{"type":"int","value":64},"stop":null,"events":1},"E10":{"A":{"key":["cells","C01","E10","output"],"cell":{"lines":[789,789],"byte_range":[45154,46398],"five":[1244,1,0,0,"2ac922628481"]},"direction":["last","length"]},"B":{"key":["E10","case_C01","output"],"cell":{"lines":[940,940],"byte_range":[349010,350503],"five":[1493,1,0,0,"334fc564b23a"]},"direction":["last","length"]},"output":{"type":"int","value":5},"stop":null,"events":1},"E11":{"A":{"key":["cells","C01","E11","output"],"cell":{"lines":[790,790],"byte_range":[46398,48196],"five":[1798,1,0,0,"6c179ec1c534"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C01","output"],"cell":{"lines":[959,959],"byte_range":[378152,380307],"five":[2155,1,0,0,"ba8deda0922b"]},"direction":["usable","inside"]},"output":{"type":"bool","value":true},"stop":null,"events":1},"E12":{"A":{"key":["cells","C01","E12","output"],"cell":{"lines":[791,791],"byte_range":[48196,50119],"five":[1923,1,0,0,"f60fb317c0dc"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C01","output"],"cell":{"lines":[978,978],"byte_range":[419918,422206],"five":[2288,1,0,0,"b90f4609978d"]},"direction":["inside","sectors"]},"output":{"type":"list","value":[3,60,5]},"stop":null,"events":1}}
  "C02": {"E01":{"A":{"key":["cells","C02","E01","output"],"cell":{"lines":[793,793],"byte_range":[50126,51569],"five":[1443,1,0,0,"6237aed31708"]},"direction":["view","signature"]},"B":{"key":["E01","case_C02","output"],"cell":{"lines":[770,770],"byte_range":[43776,45480],"five":[1704,1,0,0,"bd92bbdba1bf"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C02","E02","output"],"cell":{"lines":[794,794],"byte_range":[51569,53726],"five":[2157,1,0,0,"b985df661145"]},"direction":["signature","header"]},"B":{"key":["E02","case_C02","output"],"cell":{"lines":[789,789],"byte_range":[75732,78273],"five":[2541,1,0,0,"e177a677937c"]},"direction":["signature","header"]},"output":{"type":"list","value":[4096,4096,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C02","E03","output"],"cell":{"lines":[795,795],"byte_range":[53726,55562],"five":[1836,1,0,0,"78b03e0bd822"]},"direction":["header","usable"]},"B":{"key":["E03","case_C02","output"],"cell":{"lines":[808,808],"byte_range":[121040,123178],"five":[2138,1,0,0,"46c59c3e89a3"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C02","E04","output"],"cell":{"lines":[796,796],"byte_range":[55562,57499],"five":[1937,1,0,0,"93d584154796"]},"direction":["header","table"]},"B":{"key":["E04","case_C02","output"],"cell":{"lines":[827,827],"byte_range":[159444,161721],"five":[2277,1,0,0,"db4a4ed6eeab"]},"direction":["header","table"]},"output":{"type":"list","value":[4096,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C02","E05","output"],"cell":{"lines":[797,797],"byte_range":[57499,59319],"five":[1820,1,0,0,"194b88e191ea"]},"direction":["table","array"]},"B":{"key":["E05","case_C02","output"],"cell":{"lines":[846,846],"byte_range":[199855,201997],"five":[2142,1,0,0,"cc5985f7f7b6"]},"direction":["table","array"]},"output":{"type":"list","value":[4096,128,8192,9088,1]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C02","E06","output"],"cell":{"lines":[798,798],"byte_range":[59319,61166],"five":[1847,1,0,0,"868e8e76e0d1"]},"direction":["table","number"]},"B":{"key":["E06","case_C02","output"],"cell":{"lines":[865,865],"byte_range":[239165,241374],"five":[2209,1,0,0,"5507e5590435"]},"direction":["table","number"]},"output":{"type":"int","value":1},"stop":null,"events":1},"E07":{"A":{"key":["cells","C02","E07","output"],"cell":{"lines":[799,799],"byte_range":[61166,62552],"five":[1386,1,0,0,"65866407dc2e"]},"direction":["array","entry"]},"B":{"key":["E07","case_C02","output"],"cell":{"lines":[884,884],"byte_range":[279755,281398],"five":[1643,1,0,0,"ed0e2474ca68"]},"direction":["array","entry"]},"output":{"type":"list","value":[4096,1,8192]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C02","E08","output"],"cell":{"lines":[800,800],"byte_range":[62552,63569],"five":[1017,1,0,0,"cc8eb95a41e1"]},"direction":["entry","start"]},"B":{"key":["E08","case_C02","output"],"cell":{"lines":[903,903],"byte_range":[309214,310417],"five":[1203,1,0,0,"1314831c04e2"]},"direction":["entry","start"]},"output":{"type":"int","value":40},"stop":null,"events":1},"E09":{"A":{"key":["cells","C02","E09","output"],"cell":{"lines":[801,801],"byte_range":[63569,64584],"five":[1015,1,0,0,"ffa2d6b87999"]},"direction":["entry","last"]},"B":{"key":["E09","case_C02","output"],"cell":{"lines":[922,922],"byte_range":[329593,330794],"five":[1201,1,0,0,"8a13c5cea0eb"]},"direction":["entry","last"]},"output":{"type":"int","value":44},"stop":null,"events":1},"E10":{"A":{"key":["cells","C02","E10","output"],"cell":{"lines":[802,802],"byte_range":[64584,65828],"five":[1244,1,0,0,"39f44f102cf5"]},"direction":["last","length"]},"B":{"key":["E10","case_C02","output"],"cell":{"lines":[941,941],"byte_range":[350503,351996],"five":[1493,1,0,0,"0bddd51a5241"]},"direction":["last","length"]},"output":{"type":"int","value":5},"stop":null,"events":1},"E11":{"A":{"key":["cells","C02","E11","output"],"cell":{"lines":[803,803],"byte_range":[65828,67626],"five":[1798,1,0,0,"3efa48a19572"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C02","output"],"cell":{"lines":[960,960],"byte_range":[380307,382462],"five":[2155,1,0,0,"0a6f17c233ed"]},"direction":["usable","inside"]},"output":{"type":"bool","value":true},"stop":null,"events":1},"E12":{"A":{"key":["cells","C02","E12","output"],"cell":{"lines":[804,804],"byte_range":[67626,69560],"five":[1934,1,0,0,"1b914493802d"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C02","output"],"cell":{"lines":[979,979],"byte_range":[422206,424505],"five":[2299,1,0,0,"f635fc745fa4"]},"direction":["inside","sectors"]},"output":{"type":"list","value":[1,320,40]},"stop":null,"events":1}}
  "C03": {"E01":{"A":{"key":["cells","C03","E01","output"],"cell":{"lines":[806,806],"byte_range":[69567,70996],"five":[1429,1,0,0,"7f787e6f2001"]},"direction":["view","signature"]},"B":{"key":["E01","case_C03","output"],"cell":{"lines":[771,771],"byte_range":[45480,47170],"five":[1690,1,0,0,"07caa44a5348"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C03","E02","output"],"cell":{"lines":[807,807],"byte_range":[70996,73134],"five":[2138,1,0,0,"5eac1af077b8"]},"direction":["signature","header"]},"B":{"key":["E02","case_C03","output"],"cell":{"lines":[790,790],"byte_range":[78273,80795],"five":[2522,1,0,0,"091dbaefae6c"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C03","E03","output"],"cell":{"lines":[808,808],"byte_range":[73134,74944],"five":[1810,1,0,0,"77da4c59db3c"]},"direction":["header","usable"]},"B":{"key":["E03","case_C03","output"],"cell":{"lines":[809,809],"byte_range":[123178,125290],"five":[2112,1,0,0,"ac569b3a2795"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C03","E04","output"],"cell":{"lines":[809,809],"byte_range":[74944,76846],"five":[1902,1,0,0,"fdfbf031141d"]},"direction":["header","table"]},"B":{"key":["E04","case_C03","output"],"cell":{"lines":[828,828],"byte_range":[161721,163963],"five":[2242,1,0,0,"8ebfb21c26f1"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,256]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C03","E05","output"],"cell":{"lines":[810,810],"byte_range":[76846,78662],"five":[1816,1,0,0,"b435e9e21c22"]},"direction":["table","array"]},"B":{"key":["E05","case_C03","output"],"cell":{"lines":[847,847],"byte_range":[201997,204135],"five":[2138,1,0,0,"dfe69dc1ed9f"]},"direction":["table","array"]},"output":{"type":"list","value":[512,256,1024,2816,4]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C03","E06","output"],"cell":{"lines":[811,811],"byte_range":[78662,80507],"five":[1845,1,0,0,"5860c3c85460"]},"direction":["table","number"]},"B":{"key":["E06","case_C03","output"],"cell":{"lines":[866,866],"byte_range":[241374,243581],"five":[2207,1,0,0,"dc085df371b4"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C03","E07","output"],"cell":{"lines":[812,812],"byte_range":[80507,81889],"five":[1382,1,0,0,"f3037e29c0ae"]},"direction":["array","entry"]},"B":{"key":["E07","case_C03","output"],"cell":{"lines":[885,885],"byte_range":[281398,283037],"five":[1639,1,0,0,"2b69baed382f"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1536]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C03","E08","output"],"cell":{"lines":[813,813],"byte_range":[81889,82903],"five":[1014,1,0,0,"f1fa786e4e25"]},"direction":["entry","start"]},"B":{"key":["E08","case_C03","output"],"cell":{"lines":[904,904],"byte_range":[310417,311617],"five":[1200,1,0,0,"8f0539e1348a"]},"direction":["entry","start"]},"output":{"type":"int","value":60},"stop":null,"events":1},"E09":{"A":{"key":["cells","C03","E09","output"],"cell":{"lines":[814,814],"byte_range":[82903,83915],"five":[1012,1,0,0,"61f505ed1857"]},"direction":["entry","last"]},"B":{"key":["E09","case_C03","output"],"cell":{"lines":[923,923],"byte_range":[330794,331992],"five":[1198,1,0,0,"ad8b577dd6cd"]},"direction":["entry","last"]},"output":{"type":"int","value":64},"stop":null,"events":1},"E10":{"A":{"key":["cells","C03","E10","output"],"cell":{"lines":[815,815],"byte_range":[83915,85159],"five":[1244,1,0,0,"9edfb92e6081"]},"direction":["last","length"]},"B":{"key":["E10","case_C03","output"],"cell":{"lines":[942,942],"byte_range":[351996,353489],"five":[1493,1,0,0,"468caed51ad2"]},"direction":["last","length"]},"output":{"type":"int","value":5},"stop":null,"events":1},"E11":{"A":{"key":["cells","C03","E11","output"],"cell":{"lines":[816,816],"byte_range":[85159,86957],"five":[1798,1,0,0,"ab5ea7ff282a"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C03","output"],"cell":{"lines":[961,961],"byte_range":[382462,384617],"five":[2155,1,0,0,"a9d8046ca42d"]},"direction":["usable","inside"]},"output":{"type":"bool","value":true},"stop":null,"events":1},"E12":{"A":{"key":["cells","C03","E12","output"],"cell":{"lines":[817,817],"byte_range":[86957,88880],"five":[1923,1,0,0,"7c8b8cbd1c26"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C03","output"],"cell":{"lines":[980,980],"byte_range":[424505,426793],"five":[2288,1,0,0,"d2e92629ee6c"]},"direction":["inside","sectors"]},"output":{"type":"list","value":[3,60,5]},"stop":null,"events":1}}
  "C04": {"E01":{"A":{"key":["cells","C04","E01","output"],"cell":{"lines":[819,819],"byte_range":[88887,90316],"five":[1429,1,0,0,"507dab9386ab"]},"direction":["view","signature"]},"B":{"key":["E01","case_C04","output"],"cell":{"lines":[772,772],"byte_range":[47170,48860],"five":[1690,1,0,0,"8969647ebd60"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C04","E02","output"],"cell":{"lines":[820,820],"byte_range":[90316,92454],"five":[2138,1,0,0,"d6c2af2de30f"]},"direction":["signature","header"]},"B":{"key":["E02","case_C04","output"],"cell":{"lines":[791,791],"byte_range":[80795,83317],"five":[2522,1,0,0,"d6fa75c048b0"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C04","E03","output"],"cell":{"lines":[821,821],"byte_range":[92454,94264],"five":[1810,1,0,0,"083d70208138"]},"direction":["header","usable"]},"B":{"key":["E03","case_C04","output"],"cell":{"lines":[810,810],"byte_range":[125290,127402],"five":[2112,1,0,0,"81beba86db58"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C04","E04","output"],"cell":{"lines":[822,822],"byte_range":[94264,96170],"five":[1906,1,0,0,"0c25ab0d4ec3"]},"direction":["header","table"]},"B":{"key":["E04","case_C04","output"],"cell":{"lines":[829,829],"byte_range":[163963,166209],"five":[2246,1,0,0,"f7109d95c6ea"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C04","E05","output"],"cell":{"lines":[823,823],"byte_range":[96170,97983],"five":[1813,1,0,0,"b114b15c6b5b"]},"direction":["table","array"]},"B":{"key":["E05","case_C04","output"],"cell":{"lines":[848,848],"byte_range":[204135,206270],"five":[2135,1,0,0,"20080810bd93"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C04","E06","output"],"cell":{"lines":[824,824],"byte_range":[97983,99828],"five":[1845,1,0,0,"24a91019f000"]},"direction":["table","number"]},"B":{"key":["E06","case_C04","output"],"cell":{"lines":[867,867],"byte_range":[243581,245788],"five":[2207,1,0,0,"1bed534dbaf3"]},"direction":["table","number"]},"output":{"type":"int","value":4},"stop":null,"events":1},"E07":{"A":{"key":["cells","C04","E07","output"],"cell":{"lines":[825,825],"byte_range":[99828,101210],"five":[1382,1,0,0,"ebc789c999ca"]},"direction":["array","entry"]},"B":{"key":["E07","case_C04","output"],"cell":{"lines":[886,886],"byte_range":[283037,284676],"five":[1639,1,0,0,"d28e3ba51a6b"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,4,1408]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C04","E08","output"],"cell":{"lines":[826,826],"byte_range":[101210,102230],"five":[1020,1,0,0,"f39eee784ed4"]},"direction":["entry","start"]},"B":{"key":["E08","case_C04","output"],"cell":{"lines":[905,905],"byte_range":[311617,312823],"five":[1206,1,0,0,"0e981433523c"]},"direction":["entry","start"]},"output":{"type":"int","value":254},"stop":null,"events":1},"E09":{"A":{"key":["cells","C04","E09","output"],"cell":{"lines":[827,827],"byte_range":[102230,103248],"five":[1018,1,0,0,"95e85835cce9"]},"direction":["entry","last"]},"B":{"key":["E09","case_C04","output"],"cell":{"lines":[924,924],"byte_range":[331992,333196],"five":[1204,1,0,0,"10f14e265513"]},"direction":["entry","last"]},"output":{"type":"int","value":254},"stop":null,"events":1},"E10":{"A":{"key":["cells","C04","E10","output"],"cell":{"lines":[828,828],"byte_range":[103248,104500],"five":[1252,1,0,0,"e1a730da45c0"]},"direction":["last","length"]},"B":{"key":["E10","case_C04","output"],"cell":{"lines":[943,943],"byte_range":[353489,354990],"five":[1501,1,0,0,"78ad01fcd818"]},"direction":["last","length"]},"output":{"type":"int","value":1},"stop":null,"events":1},"E11":{"A":{"key":["cells","C04","E11","output"],"cell":{"lines":[829,829],"byte_range":[104500,106304],"five":[1804,1,0,0,"10103416aedc"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C04","output"],"cell":{"lines":[962,962],"byte_range":[384617,386778],"five":[2161,1,0,0,"3704e969da20"]},"direction":["usable","inside"]},"output":{"type":"bool","value":true},"stop":null,"events":1},"E12":{"A":{"key":["cells","C04","E12","output"],"cell":{"lines":[830,830],"byte_range":[106304,108234],"five":[1930,1,0,0,"e671560abf49"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C04","output"],"cell":{"lines":[981,981],"byte_range":[426793,429088],"five":[2295,1,0,0,"934c124978e2"]},"direction":["inside","sectors"]},"output":{"type":"list","value":[4,254,1]},"stop":null,"events":1}}
  "C05": {"E01":{"A":{"key":["cells","C05","E01","output"],"cell":{"lines":[832,832],"byte_range":[108241,109670],"five":[1429,1,0,0,"a26a4c7faeee"]},"direction":["view","signature"]},"B":{"key":["E01","case_C05","output"],"cell":{"lines":[773,773],"byte_range":[48860,50550],"five":[1690,1,0,0,"372cb19c50f3"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C05","E02","output"],"cell":{"lines":[833,833],"byte_range":[109670,111808],"five":[2138,1,0,0,"b337c9f3560e"]},"direction":["signature","header"]},"B":{"key":["E02","case_C05","output"],"cell":{"lines":[792,792],"byte_range":[83317,85839],"five":[2522,1,0,0,"a6e3542e8563"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C05","E03","output"],"cell":{"lines":[834,834],"byte_range":[111808,113618],"five":[1810,1,0,0,"67c55c540e2d"]},"direction":["header","usable"]},"B":{"key":["E03","case_C05","output"],"cell":{"lines":[811,811],"byte_range":[127402,129514],"five":[2112,1,0,0,"074b89f0331f"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C05","E04","output"],"cell":{"lines":[835,835],"byte_range":[113618,115524],"five":[1906,1,0,0,"36919a3b8bba"]},"direction":["header","table"]},"B":{"key":["E04","case_C05","output"],"cell":{"lines":[830,830],"byte_range":[166209,168455],"five":[2246,1,0,0,"18b1aee6e4d6"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,0,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C05","E05","output"],"cell":{"lines":[836,836],"byte_range":[115524,117331],"five":[1807,1,0,0,"686cf49458d0"]},"direction":["table","array"]},"B":{"key":["E05","case_C05","output"],"cell":{"lines":[849,849],"byte_range":[206270,208399],"five":[2129,1,0,0,"c21109aa42ab"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1024,0]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C05","E06","output"],"cell":{"lines":[837,837],"byte_range":[117331,119287],"five":[1956,1,0,0,"293f3dade5b6"]},"direction":["table","number"]},"B":{"key":["E06","case_C05","output"],"cell":{"lines":[868,868],"byte_range":[245788,248118],"five":[2330,1,0,0,"4c0765f1eba1"]},"direction":["table","number"]},"output":{"type":"null","value":null},"stop":{"step":"slot.range","order":3,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[2,0]},"inherited":false},"events":0},"E07":{"A":{"key":["cells","C05","E07","output"],"cell":{"lines":[838,838],"byte_range":[119287,120618],"five":[1331,1,0,0,"9c0f902978df"]},"direction":["array","entry"]},"B":{"key":["E07","case_C05","output"],"cell":{"lines":[887,887],"byte_range":[284676,286262],"five":[1586,1,0,0,"2091b3c514c4"]},"direction":["array","entry"]},"output":{"type":"null","value":null},"stop":{"step":"E06","order":2,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[2,0]},"inherited":true},"events":0},"E08":{"A":{"key":["cells","C05","E08","output"],"cell":{"lines":[839,839],"byte_range":[120618,121391],"five":[773,1,0,0,"96ceb9305647"]},"direction":["entry","start"]},"B":{"key":["E08","case_C05","output"],"cell":{"lines":[906,906],"byte_range":[312823,313756],"five":[933,1,0,0,"adcaf73cb60b"]},"direction":["entry","start"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[2,0]},"inherited":true},"events":0},"E09":{"A":{"key":["cells","C05","E09","output"],"cell":{"lines":[840,840],"byte_range":[121391,122163],"five":[772,1,0,0,"6dd74c57bb42"]},"direction":["entry","last"]},"B":{"key":["E09","case_C05","output"],"cell":{"lines":[925,925],"byte_range":[333196,334128],"five":[932,1,0,0,"43b1b5d37b4b"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[2,0]},"inherited":true},"events":0},"E10":{"A":{"key":["cells","C05","E10","output"],"cell":{"lines":[841,841],"byte_range":[122163,123461],"five":[1298,1,0,0,"3bd808b4c2d8"]},"direction":["last","length"]},"B":{"key":["E10","case_C05","output"],"cell":{"lines":[944,944],"byte_range":[354990,356543],"five":[1553,1,0,0,"d510db4c3f76"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E08","order":1,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[2,0]},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C05","E11","output"],"cell":{"lines":[842,842],"byte_range":[123461,125335],"five":[1874,1,0,0,"a6198bba72c6"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C05","output"],"cell":{"lines":[963,963],"byte_range":[386778,389019],"five":[2241,1,0,0,"f34fd89899c2"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[2,0]},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C05","E12","output"],"cell":{"lines":[843,843],"byte_range":[125335,127247],"five":[1912,1,0,0,"af309bf5c51f"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C05","output"],"cell":{"lines":[982,982],"byte_range":[429088,431375],"five":[2287,1,0,0,"aca591a0ec9d"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[2,0]},"inherited":true},"events":0}}
  "C06": {"E01":{"A":{"key":["cells","C06","E01","output"],"cell":{"lines":[845,845],"byte_range":[127254,128683],"five":[1429,1,0,0,"9958354a30be"]},"direction":["view","signature"]},"B":{"key":["E01","case_C06","output"],"cell":{"lines":[774,774],"byte_range":[50550,52240],"five":[1690,1,0,0,"df1d15722d97"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C06","E02","output"],"cell":{"lines":[846,846],"byte_range":[128683,130821],"five":[2138,1,0,0,"7d63f985bceb"]},"direction":["signature","header"]},"B":{"key":["E02","case_C06","output"],"cell":{"lines":[793,793],"byte_range":[85839,88361],"five":[2522,1,0,0,"4aeaf20a4e96"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C06","E03","output"],"cell":{"lines":[847,847],"byte_range":[130821,132631],"five":[1810,1,0,0,"64d13631334a"]},"direction":["header","usable"]},"B":{"key":["E03","case_C06","output"],"cell":{"lines":[812,812],"byte_range":[129514,131626],"five":[2112,1,0,0,"5d3670590e6b"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C06","E04","output"],"cell":{"lines":[848,848],"byte_range":[132631,134537],"five":[1906,1,0,0,"4125dc4d6f26"]},"direction":["header","table"]},"B":{"key":["E04","case_C06","output"],"cell":{"lines":[831,831],"byte_range":[168455,170701],"five":[2246,1,0,0,"e2e197f432fd"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C06","E05","output"],"cell":{"lines":[849,849],"byte_range":[134537,136350],"five":[1813,1,0,0,"39738b085964"]},"direction":["table","array"]},"B":{"key":["E05","case_C06","output"],"cell":{"lines":[850,850],"byte_range":[208399,210534],"five":[2135,1,0,0,"767c08f08822"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C06","E06","output"],"cell":{"lines":[850,850],"byte_range":[136350,138306],"five":[1956,1,0,0,"f679b6d1c8db"]},"direction":["table","number"]},"B":{"key":["E06","case_C06","output"],"cell":{"lines":[869,869],"byte_range":[248118,250448],"five":[2330,1,0,0,"cf87e43aeb57"]},"direction":["table","number"]},"output":{"type":"null","value":null},"stop":{"step":"slot.range","order":3,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[7,7]},"inherited":false},"events":0},"E07":{"A":{"key":["cells","C06","E07","output"],"cell":{"lines":[851,851],"byte_range":[138306,139637],"five":[1331,1,0,0,"67bbcf634d01"]},"direction":["array","entry"]},"B":{"key":["E07","case_C06","output"],"cell":{"lines":[888,888],"byte_range":[286262,287848],"five":[1586,1,0,0,"54f601fd1221"]},"direction":["array","entry"]},"output":{"type":"null","value":null},"stop":{"step":"E06","order":2,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[7,7]},"inherited":true},"events":0},"E08":{"A":{"key":["cells","C06","E08","output"],"cell":{"lines":[852,852],"byte_range":[139637,140410],"five":[773,1,0,0,"5a50bdaf054e"]},"direction":["entry","start"]},"B":{"key":["E08","case_C06","output"],"cell":{"lines":[907,907],"byte_range":[313756,314689],"five":[933,1,0,0,"f079987b5197"]},"direction":["entry","start"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[7,7]},"inherited":true},"events":0},"E09":{"A":{"key":["cells","C06","E09","output"],"cell":{"lines":[853,853],"byte_range":[140410,141182],"five":[772,1,0,0,"c4322670d4a7"]},"direction":["entry","last"]},"B":{"key":["E09","case_C06","output"],"cell":{"lines":[926,926],"byte_range":[334128,335060],"five":[932,1,0,0,"cc92db14d48d"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[7,7]},"inherited":true},"events":0},"E10":{"A":{"key":["cells","C06","E10","output"],"cell":{"lines":[854,854],"byte_range":[141182,142480],"five":[1298,1,0,0,"aa276648de6c"]},"direction":["last","length"]},"B":{"key":["E10","case_C06","output"],"cell":{"lines":[945,945],"byte_range":[356543,358096],"five":[1553,1,0,0,"77295f880142"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E08","order":1,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[7,7]},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C06","E11","output"],"cell":{"lines":[855,855],"byte_range":[142480,144354],"five":[1874,1,0,0,"0f9874a82035"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C06","output"],"cell":{"lines":[964,964],"byte_range":[389019,391260],"five":[2241,1,0,0,"a510bae961eb"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[7,7]},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C06","E12","output"],"cell":{"lines":[856,856],"byte_range":[144354,146266],"five":[1912,1,0,0,"6ec3ebb4c743"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C06","output"],"cell":{"lines":[983,983],"byte_range":[431375,433662],"five":[2287,1,0,0,"627d28ae84c3"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E06","step":"slot.range","view":"V0","reason":"SLOT_OUTSIDE_ARRAY","operands":[7,7]},"inherited":true},"events":0}}
  "C07": {"E01":{"A":{"key":["cells","C07","E01","output"],"cell":{"lines":[858,858],"byte_range":[146273,147702],"five":[1429,1,0,0,"7e794e6a4ea7"]},"direction":["view","signature"]},"B":{"key":["E01","case_C07","output"],"cell":{"lines":[775,775],"byte_range":[52240,53930],"five":[1690,1,0,0,"68b4fb22daf1"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C07","E02","output"],"cell":{"lines":[859,859],"byte_range":[147702,149840],"five":[2138,1,0,0,"b60e22446433"]},"direction":["signature","header"]},"B":{"key":["E02","case_C07","output"],"cell":{"lines":[794,794],"byte_range":[88361,90883],"five":[2522,1,0,0,"4336fb437ed1"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C07","E03","output"],"cell":{"lines":[860,860],"byte_range":[149840,151650],"five":[1810,1,0,0,"3b3b8b7c2487"]},"direction":["header","usable"]},"B":{"key":["E03","case_C07","output"],"cell":{"lines":[813,813],"byte_range":[131626,133738],"five":[2112,1,0,0,"9b6774af3b81"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C07","E04","output"],"cell":{"lines":[861,861],"byte_range":[151650,153556],"five":[1906,1,0,0,"dd4060555a9c"]},"direction":["header","table"]},"B":{"key":["E04","case_C07","output"],"cell":{"lines":[832,832],"byte_range":[170701,172947],"five":[2246,1,0,0,"7bd3d8d3eafe"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C07","E05","output"],"cell":{"lines":[862,862],"byte_range":[153556,155369],"five":[1813,1,0,0,"ead4de70362f"]},"direction":["table","array"]},"B":{"key":["E05","case_C07","output"],"cell":{"lines":[851,851],"byte_range":[210534,212669],"five":[2135,1,0,0,"0dc6dfe97f86"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C07","E06","output"],"cell":{"lines":[863,863],"byte_range":[155369,157289],"five":[1920,1,0,0,"94fea4553c6b"]},"direction":["table","number"]},"B":{"key":["E06","case_C07","output"],"cell":{"lines":[870,870],"byte_range":[250448,252744],"five":[2296,1,0,0,"7f3d33574072"]},"direction":["table","number"]},"output":{"type":"null","value":null},"stop":{"step":"number.limit","order":6,"origin":{"edge":"E06","step":"number.limit","view":"V0","reason":"PARTITION_LIMIT","operands":[3,3]},"inherited":false},"events":0},"E07":{"A":{"key":["cells","C07","E07","output"],"cell":{"lines":[864,864],"byte_range":[157289,158617],"five":[1328,1,0,0,"1646814be8f4"]},"direction":["array","entry"]},"B":{"key":["E07","case_C07","output"],"cell":{"lines":[889,889],"byte_range":[287848,289431],"five":[1583,1,0,0,"f306628d8808"]},"direction":["array","entry"]},"output":{"type":"null","value":null},"stop":{"step":"E06","order":2,"origin":{"edge":"E06","step":"number.limit","view":"V0","reason":"PARTITION_LIMIT","operands":[3,3]},"inherited":true},"events":0},"E08":{"A":{"key":["cells","C07","E08","output"],"cell":{"lines":[865,865],"byte_range":[158617,159388],"five":[771,1,0,0,"3e7f9ecf5524"]},"direction":["entry","start"]},"B":{"key":["E08","case_C07","output"],"cell":{"lines":[908,908],"byte_range":[314689,315620],"five":[931,1,0,0,"b547fa1b961d"]},"direction":["entry","start"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E06","step":"number.limit","view":"V0","reason":"PARTITION_LIMIT","operands":[3,3]},"inherited":true},"events":0},"E09":{"A":{"key":["cells","C07","E09","output"],"cell":{"lines":[866,866],"byte_range":[159388,160158],"five":[770,1,0,0,"1b4e0979f846"]},"direction":["entry","last"]},"B":{"key":["E09","case_C07","output"],"cell":{"lines":[927,927],"byte_range":[335060,335990],"five":[930,1,0,0,"3d2c0f0adb53"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E06","step":"number.limit","view":"V0","reason":"PARTITION_LIMIT","operands":[3,3]},"inherited":true},"events":0},"E10":{"A":{"key":["cells","C07","E10","output"],"cell":{"lines":[867,867],"byte_range":[160158,161452],"five":[1294,1,0,0,"48c4aaac282b"]},"direction":["last","length"]},"B":{"key":["E10","case_C07","output"],"cell":{"lines":[946,946],"byte_range":[358096,359645],"five":[1549,1,0,0,"15df55cce3d8"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E08","order":1,"origin":{"edge":"E06","step":"number.limit","view":"V0","reason":"PARTITION_LIMIT","operands":[3,3]},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C07","E11","output"],"cell":{"lines":[868,868],"byte_range":[161452,163321],"five":[1869,1,0,0,"e3e593a8f630"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C07","output"],"cell":{"lines":[965,965],"byte_range":[391260,393496],"five":[2236,1,0,0,"832ea52afe8f"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E06","step":"number.limit","view":"V0","reason":"PARTITION_LIMIT","operands":[3,3]},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C07","E12","output"],"cell":{"lines":[869,869],"byte_range":[163321,165227],"five":[1906,1,0,0,"7dd9cb56f5c8"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C07","output"],"cell":{"lines":[984,984],"byte_range":[433662,435943],"five":[2281,1,0,0,"3653da438d48"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E06","step":"number.limit","view":"V0","reason":"PARTITION_LIMIT","operands":[3,3]},"inherited":true},"events":0}}
  "C08": {"E01":{"A":{"key":["cells","C08","E01","output"],"cell":{"lines":[871,871],"byte_range":[165234,166663],"five":[1429,1,0,0,"a21f6b936368"]},"direction":["view","signature"]},"B":{"key":["E01","case_C08","output"],"cell":{"lines":[776,776],"byte_range":[53930,55620],"five":[1690,1,0,0,"b190d1edbbeb"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C08","E02","output"],"cell":{"lines":[872,872],"byte_range":[166663,168801],"five":[2138,1,0,0,"ec108f69214f"]},"direction":["signature","header"]},"B":{"key":["E02","case_C08","output"],"cell":{"lines":[795,795],"byte_range":[90883,93405],"five":[2522,1,0,0,"6a6f09064ab4"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C08","E03","output"],"cell":{"lines":[873,873],"byte_range":[168801,170611],"five":[1810,1,0,0,"11dab79c8026"]},"direction":["header","usable"]},"B":{"key":["E03","case_C08","output"],"cell":{"lines":[814,814],"byte_range":[133738,135850],"five":[2112,1,0,0,"1d42cb3350a8"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C08","E04","output"],"cell":{"lines":[874,874],"byte_range":[170611,172517],"five":[1906,1,0,0,"2b1cbcf511a5"]},"direction":["header","table"]},"B":{"key":["E04","case_C08","output"],"cell":{"lines":[833,833],"byte_range":[172947,175193],"five":[2246,1,0,0,"1bccee317f25"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C08","E05","output"],"cell":{"lines":[875,875],"byte_range":[172517,174330],"five":[1813,1,0,0,"8e4b05901eef"]},"direction":["table","array"]},"B":{"key":["E05","case_C08","output"],"cell":{"lines":[852,852],"byte_range":[212669,214804],"five":[2135,1,0,0,"36c295626a04"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C08","E06","output"],"cell":{"lines":[876,876],"byte_range":[174330,176175],"five":[1845,1,0,0,"dec6c79ba9cc"]},"direction":["table","number"]},"B":{"key":["E06","case_C08","output"],"cell":{"lines":[871,871],"byte_range":[252744,254951],"five":[2207,1,0,0,"9d8aa510a77d"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C08","E07","output"],"cell":{"lines":[877,877],"byte_range":[176175,177557],"five":[1382,1,0,0,"29e7c811473d"]},"direction":["array","entry"]},"B":{"key":["E07","case_C08","output"],"cell":{"lines":[890,890],"byte_range":[289431,291070],"five":[1639,1,0,0,"5215f9950c32"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1280]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C08","E08","output"],"cell":{"lines":[878,878],"byte_range":[177557,178571],"five":[1014,1,0,0,"bedcfa0112f8"]},"direction":["entry","start"]},"B":{"key":["E08","case_C08","output"],"cell":{"lines":[909,909],"byte_range":[315620,316820],"five":[1200,1,0,0,"73fba5839299"]},"direction":["entry","start"]},"output":{"type":"int","value":64},"stop":null,"events":1},"E09":{"A":{"key":["cells","C08","E09","output"],"cell":{"lines":[879,879],"byte_range":[178571,179583],"five":[1012,1,0,0,"7d9937ffec01"]},"direction":["entry","last"]},"B":{"key":["E09","case_C08","output"],"cell":{"lines":[928,928],"byte_range":[335990,337188],"five":[1198,1,0,0,"dcc06b1c5d93"]},"direction":["entry","last"]},"output":{"type":"int","value":60},"stop":null,"events":1},"E10":{"A":{"key":["cells","C08","E10","output"],"cell":{"lines":[880,880],"byte_range":[179583,180924],"five":[1341,1,0,0,"5b7becadfa90"]},"direction":["last","length"]},"B":{"key":["E10","case_C08","output"],"cell":{"lines":[947,947],"byte_range":[359645,361249],"five":[1604,1,0,0,"e5c020985e12"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"ends.order","order":3,"origin":{"edge":"E10","step":"ends.order","view":"V0","reason":"ENTRY_EXTENT_REVERSED","operands":[64,60]},"inherited":false},"events":0},"E11":{"A":{"key":["cells","C08","E11","output"],"cell":{"lines":[881,881],"byte_range":[180924,182823],"five":[1899,1,0,0,"9453cbecb7bc"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C08","output"],"cell":{"lines":[966,966],"byte_range":[393496,395762],"five":[2266,1,0,0,"4da02a52175a"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E10","step":"ends.order","view":"V0","reason":"ENTRY_EXTENT_REVERSED","operands":[64,60]},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C08","E12","output"],"cell":{"lines":[882,882],"byte_range":[182823,184765],"five":[1942,1,0,0,"e776474d29f1"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C08","output"],"cell":{"lines":[985,985],"byte_range":[435943,438260],"five":[2317,1,0,0,"5c6d80611ffc"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E10","step":"ends.order","view":"V0","reason":"ENTRY_EXTENT_REVERSED","operands":[64,60]},"inherited":true},"events":0}}
  "C09": {"E01":{"A":{"key":["cells","C09","E01","output"],"cell":{"lines":[884,884],"byte_range":[184772,186113],"five":[1341,1,0,0,"7e3239e26bfc"]},"direction":["view","signature"]},"B":{"key":["E01","case_C09","output"],"cell":{"lines":[777,777],"byte_range":[55620,57222],"five":[1602,1,0,0,"ee9eb6b4214b"]},"direction":["view","signature"]},"output":{"type":"int","value":0},"stop":null,"events":1},"E02":{"A":{"key":["cells","C09","E02","output"],"cell":{"lines":[885,885],"byte_range":[186113,187916],"five":[1803,1,0,0,"480dfd00edc5"]},"direction":["signature","header"]},"B":{"key":["E02","case_C09","output"],"cell":{"lines":[796,796],"byte_range":[93405,95546],"five":[2141,1,0,0,"a7d98a71cce4"]},"direction":["signature","header"]},"output":{"type":"null","value":null},"stop":{"step":"S.magic","order":2,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":false},"events":0},"E03":{"A":{"key":["cells","C09","E03","output"],"cell":{"lines":[886,886],"byte_range":[187916,189235],"five":[1319,1,0,0,"d3b0a4b4120e"]},"direction":["header","usable"]},"B":{"key":["E03","case_C09","output"],"cell":{"lines":[815,815],"byte_range":[135850,137415],"five":[1565,1,0,0,"179a94b8df78"]},"direction":["header","usable"]},"output":{"type":"null","value":null},"stop":{"step":"E02","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E04":{"A":{"key":["cells","C09","E04","output"],"cell":{"lines":[887,887],"byte_range":[189235,190506],"five":[1271,1,0,0,"8af30d979ef4"]},"direction":["header","table"]},"B":{"key":["E04","case_C09","output"],"cell":{"lines":[834,834],"byte_range":[175193,176716],"five":[1523,1,0,0,"7e84a25e6e2b"]},"direction":["header","table"]},"output":{"type":"null","value":null},"stop":{"step":"E02","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E05":{"A":{"key":["cells","C09","E05","output"],"cell":{"lines":[888,888],"byte_range":[190506,192258],"five":[1752,1,0,0,"70ab0e094309"]},"direction":["table","array"]},"B":{"key":["E05","case_C09","output"],"cell":{"lines":[853,853],"byte_range":[214804,216870],"five":[2066,1,0,0,"6ce64f9e4968"]},"direction":["table","array"]},"output":{"type":"null","value":null},"stop":{"step":"E04","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E06":{"A":{"key":["cells","C09","E06","output"],"cell":{"lines":[889,889],"byte_range":[192258,194222],"five":[1964,1,0,0,"44049b2c58e4"]},"direction":["table","number"]},"B":{"key":["E06","case_C09","output"],"cell":{"lines":[872,872],"byte_range":[254951,257275],"five":[2324,1,0,0,"7f1ef71585c7"]},"direction":["table","number"]},"output":{"type":"null","value":null},"stop":{"step":"E04","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E07":{"A":{"key":["cells","C09","E07","output"],"cell":{"lines":[890,890],"byte_range":[194222,195606],"five":[1384,1,0,0,"cd362ac980c7"]},"direction":["array","entry"]},"B":{"key":["E07","case_C09","output"],"cell":{"lines":[891,891],"byte_range":[291070,292713],"five":[1643,1,0,0,"2b1146bcf280"]},"direction":["array","entry"]},"output":{"type":"null","value":null},"stop":{"step":"E05","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E08":{"A":{"key":["cells","C09","E08","output"],"cell":{"lines":[891,891],"byte_range":[195606,196409],"five":[803,1,0,0,"83339220da7e"]},"direction":["entry","start"]},"B":{"key":["E08","case_C09","output"],"cell":{"lines":[910,910],"byte_range":[316820,317783],"five":[963,1,0,0,"65b4961bbc83"]},"direction":["entry","start"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E09":{"A":{"key":["cells","C09","E09","output"],"cell":{"lines":[892,892],"byte_range":[196409,197211],"five":[802,1,0,0,"00a5333cd2d4"]},"direction":["entry","last"]},"B":{"key":["E09","case_C09","output"],"cell":{"lines":[929,929],"byte_range":[337188,338150],"five":[962,1,0,0,"926b1f7e1f6e"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E10":{"A":{"key":["cells","C09","E10","output"],"cell":{"lines":[893,893],"byte_range":[197211,198569],"five":[1358,1,0,0,"2cbacb0200ef"]},"direction":["last","length"]},"B":{"key":["E10","case_C09","output"],"cell":{"lines":[948,948],"byte_range":[361249,362862],"five":[1613,1,0,0,"081f69e742d0"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E08","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C09","E11","output"],"cell":{"lines":[894,894],"byte_range":[198569,200552],"five":[1983,1,0,0,"e60261ffd81e"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C09","output"],"cell":{"lines":[967,967],"byte_range":[395762,398116],"five":[2354,1,0,0,"4a7713257fab"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E03","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C09","E12","output"],"cell":{"lines":[895,895],"byte_range":[200552,202554],"five":[2002,1,0,0,"b67aee07553f"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C09","output"],"cell":{"lines":[986,986],"byte_range":[438260,440637],"five":[2377,1,0,0,"d37a65aba0d2"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E02","step":"S.magic","view":"V0","reason":"SIGNATURE_MISMATCH","operands":[0,6075990659671082565]},"inherited":true},"events":0}}
  "C10": {"E01":{"A":{"key":["cells","C10","E01","output"],"cell":{"lines":[897,897],"byte_range":[202561,203990],"five":[1429,1,0,0,"bc209213fcfb"]},"direction":["view","signature"]},"B":{"key":["E01","case_C10","output"],"cell":{"lines":[778,778],"byte_range":[57222,58912],"five":[1690,1,0,0,"0040cc2459e1"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C10","E02","output"],"cell":{"lines":[898,898],"byte_range":[203990,206128],"five":[2138,1,0,0,"4a42f24b5913"]},"direction":["signature","header"]},"B":{"key":["E02","case_C10","output"],"cell":{"lines":[797,797],"byte_range":[95546,98068],"five":[2522,1,0,0,"957a4eb2a20d"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C10","E03","output"],"cell":{"lines":[899,899],"byte_range":[206128,207938],"five":[1810,1,0,0,"a45f6c5bedcc"]},"direction":["header","usable"]},"B":{"key":["E03","case_C10","output"],"cell":{"lines":[816,816],"byte_range":[137415,139527],"five":[2112,1,0,0,"f9415a7d71ce"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C10","E04","output"],"cell":{"lines":[900,900],"byte_range":[207938,209831],"five":[1893,1,0,0,"993b8b0e4506"]},"direction":["header","table"]},"B":{"key":["E04","case_C10","output"],"cell":{"lines":[835,835],"byte_range":[176716,178949],"five":[2233,1,0,0,"2e1191c33f21"]},"direction":["header","table"]},"output":{"type":"null","value":null},"stop":{"step":"W","order":4,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":false},"events":0},"E05":{"A":{"key":["cells","C10","E05","output"],"cell":{"lines":[901,901],"byte_range":[209831,211631],"five":[1800,1,0,0,"f921b9a95579"]},"direction":["table","array"]},"B":{"key":["E05","case_C10","output"],"cell":{"lines":[854,854],"byte_range":[216870,219008],"five":[2138,1,0,0,"a49d72abe3e4"]},"direction":["table","array"]},"output":{"type":"null","value":null},"stop":{"step":"E04","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E06":{"A":{"key":["cells","C10","E06","output"],"cell":{"lines":[902,902],"byte_range":[211631,213651],"five":[2020,1,0,0,"4a3e60200450"]},"direction":["table","number"]},"B":{"key":["E06","case_C10","output"],"cell":{"lines":[873,873],"byte_range":[257275,259683],"five":[2408,1,0,0,"274459f4e39b"]},"direction":["table","number"]},"output":{"type":"null","value":null},"stop":{"step":"E04","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E07":{"A":{"key":["cells","C10","E07","output"],"cell":{"lines":[903,903],"byte_range":[213651,215067],"five":[1416,1,0,0,"50e6642b15bc"]},"direction":["array","entry"]},"B":{"key":["E07","case_C10","output"],"cell":{"lines":[892,892],"byte_range":[292713,294404],"five":[1691,1,0,0,"fecc349277ec"]},"direction":["array","entry"]},"output":{"type":"null","value":null},"stop":{"step":"E05","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E08":{"A":{"key":["cells","C10","E08","output"],"cell":{"lines":[904,904],"byte_range":[215067,215886],"five":[819,1,0,0,"ceabf6ef7390"]},"direction":["entry","start"]},"B":{"key":["E08","case_C10","output"],"cell":{"lines":[911,911],"byte_range":[317783,318770],"five":[987,1,0,0,"2050a7dabbc1"]},"direction":["entry","start"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E09":{"A":{"key":["cells","C10","E09","output"],"cell":{"lines":[905,905],"byte_range":[215886,216704],"five":[818,1,0,0,"51e91ebb1fe0"]},"direction":["entry","last"]},"B":{"key":["E09","case_C10","output"],"cell":{"lines":[930,930],"byte_range":[338150,339136],"five":[986,1,0,0,"a5dd8ef83c2f"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E10":{"A":{"key":["cells","C10","E10","output"],"cell":{"lines":[906,906],"byte_range":[216704,218094],"five":[1390,1,0,0,"aec79ffebe51"]},"direction":["last","length"]},"B":{"key":["E10","case_C10","output"],"cell":{"lines":[949,949],"byte_range":[362862,364523],"five":[1661,1,0,0,"11874f364ad7"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E08","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C10","E11","output"],"cell":{"lines":[907,907],"byte_range":[218094,220083],"five":[1989,1,0,0,"854bffd01355"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C10","output"],"cell":{"lines":[968,968],"byte_range":[398116,400492],"five":[2376,1,0,0,"7a6eb8210f02"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C10","E12","output"],"cell":{"lines":[908,908],"byte_range":[220083,222133],"five":[2050,1,0,0,"2d624804b6b8"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C10","output"],"cell":{"lines":[987,987],"byte_range":[440637,443086],"five":[2449,1,0,0,"3396940c2401"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0}}
  "C11": {"E01":{"A":{"key":["cells","C11","E01","output"],"cell":{"lines":[910,910],"byte_range":[222140,223569],"five":[1429,1,0,0,"6e3e68aba8d8"]},"direction":["view","signature"]},"B":{"key":["E01","case_C11","output"],"cell":{"lines":[779,779],"byte_range":[58912,60602],"five":[1690,1,0,0,"1e3772060961"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C11","E02","output"],"cell":{"lines":[911,911],"byte_range":[223569,225707],"five":[2138,1,0,0,"7fad605d51fd"]},"direction":["signature","header"]},"B":{"key":["E02","case_C11","output"],"cell":{"lines":[798,798],"byte_range":[98068,100590],"five":[2522,1,0,0,"e7ad05ca91b2"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C11","E03","output"],"cell":{"lines":[912,912],"byte_range":[225707,227517],"five":[1810,1,0,0,"aad5ba7cfbda"]},"direction":["header","usable"]},"B":{"key":["E03","case_C11","output"],"cell":{"lines":[817,817],"byte_range":[139527,141639],"five":[2112,1,0,0,"6da970e76fc5"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C11","E04","output"],"cell":{"lines":[913,913],"byte_range":[227517,229423],"five":[1906,1,0,0,"65231f94646b"]},"direction":["header","table"]},"B":{"key":["E04","case_C11","output"],"cell":{"lines":[836,836],"byte_range":[178949,181195],"five":[2246,1,0,0,"29ea5d738ef5"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C11","E05","output"],"cell":{"lines":[914,914],"byte_range":[229423,231236],"five":[1813,1,0,0,"fd2d14ba9134"]},"direction":["table","array"]},"B":{"key":["E05","case_C11","output"],"cell":{"lines":[855,855],"byte_range":[219008,221143],"five":[2135,1,0,0,"139e3563f7bd"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C11","E06","output"],"cell":{"lines":[915,915],"byte_range":[231236,233081],"five":[1845,1,0,0,"82dc933b62fe"]},"direction":["table","number"]},"B":{"key":["E06","case_C11","output"],"cell":{"lines":[874,874],"byte_range":[259683,261890],"five":[2207,1,0,0,"03c6f876109b"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C11","E07","output"],"cell":{"lines":[916,916],"byte_range":[233081,234463],"five":[1382,1,0,0,"4f517ae5590b"]},"direction":["array","entry"]},"B":{"key":["E07","case_C11","output"],"cell":{"lines":[893,893],"byte_range":[294404,296043],"five":[1639,1,0,0,"5ce211c8bb6a"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1280]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C11","E08","output"],"cell":{"lines":[917,917],"byte_range":[234463,235472],"five":[1009,1,0,0,"05cec910489c"]},"direction":["entry","start"]},"B":{"key":["E08","case_C11","output"],"cell":{"lines":[912,912],"byte_range":[318770,319971],"five":[1201,1,0,0,"6fceda96370b"]},"direction":["entry","start"]},"output":{"type":"null","value":null},"stop":{"step":"X","order":2,"origin":{"edge":"E08","step":"X","view":"V0","first_missing":1312,"interval":[1312,1320],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":false},"events":0},"E09":{"A":{"key":["cells","C11","E09","output"],"cell":{"lines":[918,918],"byte_range":[235472,236484],"five":[1012,1,0,0,"3badf53042eb"]},"direction":["entry","last"]},"B":{"key":["E09","case_C11","output"],"cell":{"lines":[931,931],"byte_range":[339136,340334],"five":[1198,1,0,0,"9c89c34c817b"]},"direction":["entry","last"]},"output":{"type":"int","value":64},"stop":null,"events":1},"E10":{"A":{"key":["cells","C11","E10","output"],"cell":{"lines":[919,919],"byte_range":[236484,237910],"five":[1426,1,0,0,"4f2deae6747a"]},"direction":["last","length"]},"B":{"key":["E10","case_C11","output"],"cell":{"lines":[950,950],"byte_range":[364523,366220],"five":[1697,1,0,0,"a7223be0724a"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E08","order":1,"origin":{"edge":"E08","step":"X","view":"V0","first_missing":1312,"interval":[1312,1320],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C11","E11","output"],"cell":{"lines":[920,920],"byte_range":[237910,239944],"five":[2034,1,0,0,"73429c140580"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C11","output"],"cell":{"lines":[969,969],"byte_range":[400492,402913],"five":[2421,1,0,0,"7e9055cd0aa4"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E08","step":"X","view":"V0","first_missing":1312,"interval":[1312,1320],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C11","E12","output"],"cell":{"lines":[921,921],"byte_range":[239944,242048],"five":[2104,1,0,0,"0a3f2e60a4db"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C11","output"],"cell":{"lines":[988,988],"byte_range":[443086,445589],"five":[2503,1,0,0,"8203f200b7b0"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E08","step":"X","view":"V0","first_missing":1312,"interval":[1312,1320],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"events":0}}
  "C12": {"E01":{"A":{"key":["cells","C12","E01","output"],"cell":{"lines":[923,923],"byte_range":[242055,243484],"five":[1429,1,0,0,"d63dc7bbfdf9"]},"direction":["view","signature"]},"B":{"key":["E01","case_C12","output"],"cell":{"lines":[780,780],"byte_range":[60602,62292],"five":[1690,1,0,0,"61c458e4938b"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C12","E02","output"],"cell":{"lines":[924,924],"byte_range":[243484,245622],"five":[2138,1,0,0,"cd27dd064076"]},"direction":["signature","header"]},"B":{"key":["E02","case_C12","output"],"cell":{"lines":[799,799],"byte_range":[100590,103112],"five":[2522,1,0,0,"3f3fdbb1a1a1"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C12","E03","output"],"cell":{"lines":[925,925],"byte_range":[245622,247432],"five":[1810,1,0,0,"d2e20363327d"]},"direction":["header","usable"]},"B":{"key":["E03","case_C12","output"],"cell":{"lines":[818,818],"byte_range":[141639,143751],"five":[2112,1,0,0,"19d2d5e669fe"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C12","E04","output"],"cell":{"lines":[926,926],"byte_range":[247432,249338],"five":[1906,1,0,0,"5da7cbe6204d"]},"direction":["header","table"]},"B":{"key":["E04","case_C12","output"],"cell":{"lines":[837,837],"byte_range":[181195,183441],"five":[2246,1,0,0,"8edeca1075e7"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C12","E05","output"],"cell":{"lines":[927,927],"byte_range":[249338,251151],"five":[1813,1,0,0,"6f8bd642f6e4"]},"direction":["table","array"]},"B":{"key":["E05","case_C12","output"],"cell":{"lines":[856,856],"byte_range":[221143,223278],"five":[2135,1,0,0,"a1d8431d6fff"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C12","E06","output"],"cell":{"lines":[928,928],"byte_range":[251151,252996],"five":[1845,1,0,0,"6f8406909c99"]},"direction":["table","number"]},"B":{"key":["E06","case_C12","output"],"cell":{"lines":[875,875],"byte_range":[261890,264097],"five":[2207,1,0,0,"5dc36e636aa9"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C12","E07","output"],"cell":{"lines":[929,929],"byte_range":[252996,254378],"five":[1382,1,0,0,"06f7b53f94d4"]},"direction":["array","entry"]},"B":{"key":["E07","case_C12","output"],"cell":{"lines":[894,894],"byte_range":[296043,297682],"five":[1639,1,0,0,"6feba3860bcd"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1280]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C12","E08","output"],"cell":{"lines":[930,930],"byte_range":[254378,255392],"five":[1014,1,0,0,"8cb2a3bf647c"]},"direction":["entry","start"]},"B":{"key":["E08","case_C12","output"],"cell":{"lines":[913,913],"byte_range":[319971,321171],"five":[1200,1,0,0,"3d3692eb355d"]},"direction":["entry","start"]},"output":{"type":"int","value":60},"stop":null,"events":1},"E09":{"A":{"key":["cells","C12","E09","output"],"cell":{"lines":[931,931],"byte_range":[255392,256444],"five":[1052,1,0,0,"34de9215ac42"]},"direction":["entry","last"]},"B":{"key":["E09","case_C12","output"],"cell":{"lines":[932,932],"byte_range":[340334,341578],"five":[1244,1,0,0,"d1b6c03d99b9"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"Y","order":2,"origin":{"edge":"E09","step":"Y","view":"V0","first_missing":1327,"interval":[1320,1328],"width":8,"reason":"TRUNCATED_SCALAR"},"inherited":false},"events":0},"E10":{"A":{"key":["cells","C12","E10","output"],"cell":{"lines":[932,932],"byte_range":[256444,257787],"five":[1343,1,0,0,"1c67226bc357"]},"direction":["last","length"]},"B":{"key":["E10","case_C12","output"],"cell":{"lines":[951,951],"byte_range":[366220,367826],"five":[1606,1,0,0,"94b7addf9521"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E09","order":2,"origin":{"edge":"E09","step":"Y","view":"V0","first_missing":1327,"interval":[1320,1328],"width":8,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C12","E11","output"],"cell":{"lines":[933,933],"byte_range":[257787,259791],"five":[2004,1,0,0,"db60ca915677"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C12","output"],"cell":{"lines":[970,970],"byte_range":[402913,405304],"five":[2391,1,0,0,"3350bc5c121b"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E09","step":"Y","view":"V0","first_missing":1327,"interval":[1320,1328],"width":8,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C12","E12","output"],"cell":{"lines":[934,934],"byte_range":[259791,261859],"five":[2068,1,0,0,"b59563472d2b"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C12","output"],"cell":{"lines":[989,989],"byte_range":[445589,448056],"five":[2467,1,0,0,"9d593238d64e"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E09","step":"Y","view":"V0","first_missing":1327,"interval":[1320,1328],"width":8,"reason":"TRUNCATED_SCALAR"},"inherited":true},"events":0}}
  "C13": {"E01":{"A":{"key":["cells","C13","E01","output"],"cell":{"lines":[936,936],"byte_range":[261866,263295],"five":[1429,1,0,0,"ea221b085e34"]},"direction":["view","signature"]},"B":{"key":["E01","case_C13","output"],"cell":{"lines":[781,781],"byte_range":[62292,63982],"five":[1690,1,0,0,"86d917afe23b"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C13","E02","output"],"cell":{"lines":[937,937],"byte_range":[263295,265433],"five":[2138,1,0,0,"b9c4b18424b1"]},"direction":["signature","header"]},"B":{"key":["E02","case_C13","output"],"cell":{"lines":[800,800],"byte_range":[103112,105634],"five":[2522,1,0,0,"1e21dfb58acd"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C13","E03","output"],"cell":{"lines":[938,938],"byte_range":[265433,267315],"five":[1882,1,0,0,"56fb5e5966de"]},"direction":["header","usable"]},"B":{"key":["E03","case_C13","output"],"cell":{"lines":[819,819],"byte_range":[143751,145947],"five":[2196,1,0,0,"3792fcf164a6"]},"direction":["header","usable"]},"output":{"type":"null","value":null},"stop":{"step":"usable.order","order":4,"origin":{"edge":"E03","step":"usable.order","view":"V0","reason":"USABLE_RANGE_REVERSED","operands":[110,109]},"inherited":false},"events":0},"E04":{"A":{"key":["cells","C13","E04","output"],"cell":{"lines":[939,939],"byte_range":[267315,269221],"five":[1906,1,0,0,"9d5dd9b1f004"]},"direction":["header","table"]},"B":{"key":["E04","case_C13","output"],"cell":{"lines":[838,838],"byte_range":[183441,185687],"five":[2246,1,0,0,"97ea04d9278e"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C13","E05","output"],"cell":{"lines":[940,940],"byte_range":[269221,271034],"five":[1813,1,0,0,"972837f9984c"]},"direction":["table","array"]},"B":{"key":["E05","case_C13","output"],"cell":{"lines":[857,857],"byte_range":[223278,225413],"five":[2135,1,0,0,"dc310484cbe3"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C13","E06","output"],"cell":{"lines":[941,941],"byte_range":[271034,272879],"five":[1845,1,0,0,"914472e86e66"]},"direction":["table","number"]},"B":{"key":["E06","case_C13","output"],"cell":{"lines":[876,876],"byte_range":[264097,266304],"five":[2207,1,0,0,"51594f076074"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C13","E07","output"],"cell":{"lines":[942,942],"byte_range":[272879,274261],"five":[1382,1,0,0,"6277f7e06b86"]},"direction":["array","entry"]},"B":{"key":["E07","case_C13","output"],"cell":{"lines":[895,895],"byte_range":[297682,299321],"five":[1639,1,0,0,"056affb1da21"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1280]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C13","E08","output"],"cell":{"lines":[943,943],"byte_range":[274261,275275],"five":[1014,1,0,0,"0c6c44e00c23"]},"direction":["entry","start"]},"B":{"key":["E08","case_C13","output"],"cell":{"lines":[914,914],"byte_range":[321171,322371],"five":[1200,1,0,0,"1ee7258b4ace"]},"direction":["entry","start"]},"output":{"type":"int","value":60},"stop":null,"events":1},"E09":{"A":{"key":["cells","C13","E09","output"],"cell":{"lines":[944,944],"byte_range":[275275,276287],"five":[1012,1,0,0,"cdb90fdc701f"]},"direction":["entry","last"]},"B":{"key":["E09","case_C13","output"],"cell":{"lines":[933,933],"byte_range":[341578,342776],"five":[1198,1,0,0,"ec2fa9847eb2"]},"direction":["entry","last"]},"output":{"type":"int","value":64},"stop":null,"events":1},"E10":{"A":{"key":["cells","C13","E10","output"],"cell":{"lines":[945,945],"byte_range":[276287,277531],"five":[1244,1,0,0,"def90048c5e8"]},"direction":["last","length"]},"B":{"key":["E10","case_C13","output"],"cell":{"lines":[952,952],"byte_range":[367826,369319],"five":[1493,1,0,0,"08e471d38dcd"]},"direction":["last","length"]},"output":{"type":"int","value":5},"stop":null,"events":1},"E11":{"A":{"key":["cells","C13","E11","output"],"cell":{"lines":[946,946],"byte_range":[277531,279478],"five":[1947,1,0,0,"0896ef2f42df"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C13","output"],"cell":{"lines":[971,971],"byte_range":[405304,407622],"five":[2318,1,0,0,"1af878899728"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E03","order":1,"origin":{"edge":"E03","step":"usable.order","view":"V0","reason":"USABLE_RANGE_REVERSED","operands":[110,109]},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C13","E12","output"],"cell":{"lines":[947,947],"byte_range":[279478,281444],"five":[1966,1,0,0,"84d1c5d573a2"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C13","output"],"cell":{"lines":[990,990],"byte_range":[448056,450397],"five":[2341,1,0,0,"8ce667ba4b3e"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E03","step":"usable.order","view":"V0","reason":"USABLE_RANGE_REVERSED","operands":[110,109]},"inherited":true},"events":0}}
  "C14": {"E01":{"A":{"key":["cells","C14","E01","output"],"cell":{"lines":[949,949],"byte_range":[281451,282880],"five":[1429,1,0,0,"d5cb741bc68a"]},"direction":["view","signature"]},"B":{"key":["E01","case_C14","output"],"cell":{"lines":[782,782],"byte_range":[63982,65672],"five":[1690,1,0,0,"1bd01059b3b5"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C14","E02","output"],"cell":{"lines":[950,950],"byte_range":[282880,285018],"five":[2138,1,0,0,"1eef530a31af"]},"direction":["signature","header"]},"B":{"key":["E02","case_C14","output"],"cell":{"lines":[801,801],"byte_range":[105634,108156],"five":[2522,1,0,0,"22980e310355"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C14","E03","output"],"cell":{"lines":[951,951],"byte_range":[285018,286828],"five":[1810,1,0,0,"f949294fe6b4"]},"direction":["header","usable"]},"B":{"key":["E03","case_C14","output"],"cell":{"lines":[820,820],"byte_range":[145947,148059],"five":[2112,1,0,0,"4e54dc493fef"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C14","E04","output"],"cell":{"lines":[952,952],"byte_range":[286828,288734],"five":[1906,1,0,0,"cdc101596705"]},"direction":["header","table"]},"B":{"key":["E04","case_C14","output"],"cell":{"lines":[839,839],"byte_range":[185687,187933],"five":[2246,1,0,0,"9a0308e82756"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C14","E05","output"],"cell":{"lines":[953,953],"byte_range":[288734,290547],"five":[1813,1,0,0,"6b4a61ab1d01"]},"direction":["table","array"]},"B":{"key":["E05","case_C14","output"],"cell":{"lines":[858,858],"byte_range":[225413,227548],"five":[2135,1,0,0,"eff6aa77d96d"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C14","E06","output"],"cell":{"lines":[954,954],"byte_range":[290547,292392],"five":[1845,1,0,0,"168527a19ba1"]},"direction":["table","number"]},"B":{"key":["E06","case_C14","output"],"cell":{"lines":[877,877],"byte_range":[266304,268511],"five":[2207,1,0,0,"21444d806aed"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C14","E07","output"],"cell":{"lines":[955,955],"byte_range":[292392,293774],"five":[1382,1,0,0,"b8993d3a4d58"]},"direction":["array","entry"]},"B":{"key":["E07","case_C14","output"],"cell":{"lines":[896,896],"byte_range":[299321,300960],"five":[1639,1,0,0,"93e50829569d"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1280]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C14","E08","output"],"cell":{"lines":[956,956],"byte_range":[293774,294788],"five":[1014,1,0,0,"e00f8bf027e8"]},"direction":["entry","start"]},"B":{"key":["E08","case_C14","output"],"cell":{"lines":[915,915],"byte_range":[322371,323571],"five":[1200,1,0,0,"e8b400d18f06"]},"direction":["entry","start"]},"output":{"type":"int","value":33},"stop":null,"events":1},"E09":{"A":{"key":["cells","C14","E09","output"],"cell":{"lines":[957,957],"byte_range":[294788,295800],"five":[1012,1,0,0,"9172bc6d4ecc"]},"direction":["entry","last"]},"B":{"key":["E09","case_C14","output"],"cell":{"lines":[934,934],"byte_range":[342776,343974],"five":[1198,1,0,0,"df3dea5bb6e2"]},"direction":["entry","last"]},"output":{"type":"int","value":64},"stop":null,"events":1},"E10":{"A":{"key":["cells","C14","E10","output"],"cell":{"lines":[958,958],"byte_range":[295800,297048],"five":[1248,1,0,0,"6ba6dc145e36"]},"direction":["last","length"]},"B":{"key":["E10","case_C14","output"],"cell":{"lines":[953,953],"byte_range":[369319,370816],"five":[1497,1,0,0,"ac8f79b6357e"]},"direction":["last","length"]},"output":{"type":"int","value":32},"stop":null,"events":1},"E11":{"A":{"key":["cells","C14","E11","output"],"cell":{"lines":[959,959],"byte_range":[297048,298723],"five":[1675,1,0,0,"d6c04c4928b7"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C14","output"],"cell":{"lines":[972,972],"byte_range":[407622,409628],"five":[2006,1,0,0,"18ba1116a986"]},"direction":["usable","inside"]},"output":{"type":"bool","value":false},"stop":null,"events":1},"E12":{"A":{"key":["cells","C14","E12","output"],"cell":{"lines":[960,960],"byte_range":[298723,300798],"five":[2075,1,0,0,"a095ba7cd9bc"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C14","output"],"cell":{"lines":[991,991],"byte_range":[450397,452859],"five":[2462,1,0,0,"856faa6c0da6"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"inside.true","order":2,"origin":{"edge":"E12","step":"inside.true","view":"V0","reason":"EXTENT_OUTSIDE_USABLE_RANGE","operands":[false]},"inherited":false},"events":0}}
  "C15": {"E01":{"A":{"key":["cells","C15","E01","output"],"cell":{"lines":[962,962],"byte_range":[300805,302234],"five":[1429,1,0,0,"e29eba4534a3"]},"direction":["view","signature"]},"B":{"key":["E01","case_C15","output"],"cell":{"lines":[783,783],"byte_range":[65672,67362],"five":[1690,1,0,0,"f83ed2fa704f"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C15","E02","output"],"cell":{"lines":[963,963],"byte_range":[302234,304372],"five":[2138,1,0,0,"b02dba8eafe0"]},"direction":["signature","header"]},"B":{"key":["E02","case_C15","output"],"cell":{"lines":[802,802],"byte_range":[108156,110678],"five":[2522,1,0,0,"b2f94f275f13"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C15","E03","output"],"cell":{"lines":[964,964],"byte_range":[304372,306182],"five":[1810,1,0,0,"627d684b59dd"]},"direction":["header","usable"]},"B":{"key":["E03","case_C15","output"],"cell":{"lines":[821,821],"byte_range":[148059,150171],"five":[2112,1,0,0,"bf377ff15635"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C15","E04","output"],"cell":{"lines":[965,965],"byte_range":[306182,308088],"five":[1906,1,0,0,"489669c9abe5"]},"direction":["header","table"]},"B":{"key":["E04","case_C15","output"],"cell":{"lines":[840,840],"byte_range":[187933,190179],"five":[2246,1,0,0,"8344553106ce"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C15","E05","output"],"cell":{"lines":[966,966],"byte_range":[308088,309901],"five":[1813,1,0,0,"50d0d4bd5ce6"]},"direction":["table","array"]},"B":{"key":["E05","case_C15","output"],"cell":{"lines":[859,859],"byte_range":[227548,229683],"five":[2135,1,0,0,"b90a9f4cfd98"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C15","E06","output"],"cell":{"lines":[967,967],"byte_range":[309901,311746],"five":[1845,1,0,0,"16991d463ae5"]},"direction":["table","number"]},"B":{"key":["E06","case_C15","output"],"cell":{"lines":[878,878],"byte_range":[268511,270718],"five":[2207,1,0,0,"92519e7c516b"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C15","E07","output"],"cell":{"lines":[968,968],"byte_range":[311746,313128],"five":[1382,1,0,0,"b44f4e608c87"]},"direction":["array","entry"]},"B":{"key":["E07","case_C15","output"],"cell":{"lines":[897,897],"byte_range":[300960,302599],"five":[1639,1,0,0,"203c5a90daf4"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1280]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C15","E08","output"],"cell":{"lines":[969,969],"byte_range":[313128,314142],"five":[1014,1,0,0,"4ab50d876fe2"]},"direction":["entry","start"]},"B":{"key":["E08","case_C15","output"],"cell":{"lines":[916,916],"byte_range":[323571,324771],"five":[1200,1,0,0,"6ea46848f56a"]},"direction":["entry","start"]},"output":{"type":"int","value":60},"stop":null,"events":1},"E09":{"A":{"key":["cells","C15","E09","output"],"cell":{"lines":[970,970],"byte_range":[314142,315160],"five":[1018,1,0,0,"3e083fe71fd4"]},"direction":["entry","last"]},"B":{"key":["E09","case_C15","output"],"cell":{"lines":[935,935],"byte_range":[343974,345178],"five":[1204,1,0,0,"7f18112e27b2"]},"direction":["entry","last"]},"output":{"type":"int","value":255},"stop":null,"events":1},"E10":{"A":{"key":["cells","C15","E10","output"],"cell":{"lines":[971,971],"byte_range":[315160,316416],"five":[1256,1,0,0,"9cc30a827459"]},"direction":["last","length"]},"B":{"key":["E10","case_C15","output"],"cell":{"lines":[954,954],"byte_range":[370816,372321],"five":[1505,1,0,0,"5c336a5e19a7"]},"direction":["last","length"]},"output":{"type":"int","value":196},"stop":null,"events":1},"E11":{"A":{"key":["cells","C15","E11","output"],"cell":{"lines":[972,972],"byte_range":[316416,318225],"five":[1809,1,0,0,"086448bedb40"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C15","output"],"cell":{"lines":[973,973],"byte_range":[409628,411794],"five":[2166,1,0,0,"177732aad9d4"]},"direction":["usable","inside"]},"output":{"type":"bool","value":false},"stop":null,"events":1},"E12":{"A":{"key":["cells","C15","E12","output"],"cell":{"lines":[973,973],"byte_range":[318225,320300],"five":[2075,1,0,0,"ce916bf54380"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C15","output"],"cell":{"lines":[992,992],"byte_range":[452859,455321],"five":[2462,1,0,0,"f3aed1d0eb3c"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"inside.true","order":2,"origin":{"edge":"E12","step":"inside.true","view":"V0","reason":"EXTENT_OUTSIDE_USABLE_RANGE","operands":[false]},"inherited":false},"events":0}}
  "C16": {"E01":{"A":{"key":["cells","C16","E01","output"],"cell":{"lines":[975,975],"byte_range":[320307,321736],"five":[1429,1,0,0,"6740e53e1c6c"]},"direction":["view","signature"]},"B":{"key":["E01","case_C16","output"],"cell":{"lines":[784,784],"byte_range":[67362,69052],"five":[1690,1,0,0,"0a2c8f561210"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C16","E02","output"],"cell":{"lines":[976,976],"byte_range":[321736,323874],"five":[2138,1,0,0,"93cd5f0aac57"]},"direction":["signature","header"]},"B":{"key":["E02","case_C16","output"],"cell":{"lines":[803,803],"byte_range":[110678,113200],"five":[2522,1,0,0,"9442c90b114a"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C16","E03","output"],"cell":{"lines":[977,977],"byte_range":[323874,325684],"five":[1810,1,0,0,"cdc02973f74d"]},"direction":["header","usable"]},"B":{"key":["E03","case_C16","output"],"cell":{"lines":[822,822],"byte_range":[150171,152283],"five":[2112,1,0,0,"573ee2edd7da"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C16","E04","output"],"cell":{"lines":[978,978],"byte_range":[325684,327590],"five":[1906,1,0,0,"2128a531be18"]},"direction":["header","table"]},"B":{"key":["E04","case_C16","output"],"cell":{"lines":[841,841],"byte_range":[190179,192425],"five":[2246,1,0,0,"cdbf3591dc89"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,192]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C16","E05","output"],"cell":{"lines":[979,979],"byte_range":[327590,329434],"five":[1844,1,0,0,"3b0084993a8c"]},"direction":["table","array"]},"B":{"key":["E05","case_C16","output"],"cell":{"lines":[860,860],"byte_range":[229683,231853],"five":[2170,1,0,0,"07414bad946e"]},"direction":["table","array"]},"output":{"type":"null","value":null},"stop":{"step":"W.supported","order":2,"origin":{"edge":"E05","step":"W.supported","view":"V0","reason":"ENTRY_WIDTH_DOMAIN","operands":[192,[128,256]]},"inherited":false},"events":0},"E06":{"A":{"key":["cells","C16","E06","output"],"cell":{"lines":[980,980],"byte_range":[329434,331279],"five":[1845,1,0,0,"ce1dd0fd554b"]},"direction":["table","number"]},"B":{"key":["E06","case_C16","output"],"cell":{"lines":[879,879],"byte_range":[270718,272925],"five":[2207,1,0,0,"b9e5f496d0bb"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C16","E07","output"],"cell":{"lines":[981,981],"byte_range":[331279,332647],"five":[1368,1,0,0,"dfe0b60bea32"]},"direction":["array","entry"]},"B":{"key":["E07","case_C16","output"],"cell":{"lines":[898,898],"byte_range":[302599,304226],"five":[1627,1,0,0,"970e6f529dd7"]},"direction":["array","entry"]},"output":{"type":"null","value":null},"stop":{"step":"E05","order":1,"origin":{"edge":"E05","step":"W.supported","view":"V0","reason":"ENTRY_WIDTH_DOMAIN","operands":[192,[128,256]]},"inherited":true},"events":0},"E08":{"A":{"key":["cells","C16","E08","output"],"cell":{"lines":[982,982],"byte_range":[332647,333442],"five":[795,1,0,0,"885485ca6eea"]},"direction":["entry","start"]},"B":{"key":["E08","case_C16","output"],"cell":{"lines":[917,917],"byte_range":[324771,325726],"five":[955,1,0,0,"e846abce2543"]},"direction":["entry","start"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E05","step":"W.supported","view":"V0","reason":"ENTRY_WIDTH_DOMAIN","operands":[192,[128,256]]},"inherited":true},"events":0},"E09":{"A":{"key":["cells","C16","E09","output"],"cell":{"lines":[983,983],"byte_range":[333442,334236],"five":[794,1,0,0,"b614ee21ed5f"]},"direction":["entry","last"]},"B":{"key":["E09","case_C16","output"],"cell":{"lines":[936,936],"byte_range":[345178,346132],"five":[954,1,0,0,"e1b027dc54ee"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E05","step":"W.supported","view":"V0","reason":"ENTRY_WIDTH_DOMAIN","operands":[192,[128,256]]},"inherited":true},"events":0},"E10":{"A":{"key":["cells","C16","E10","output"],"cell":{"lines":[984,984],"byte_range":[334236,335578],"five":[1342,1,0,0,"800d0520d160"]},"direction":["last","length"]},"B":{"key":["E10","case_C16","output"],"cell":{"lines":[955,955],"byte_range":[372321,373918],"five":[1597,1,0,0,"725edfb69460"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E08","order":1,"origin":{"edge":"E05","step":"W.supported","view":"V0","reason":"ENTRY_WIDTH_DOMAIN","operands":[192,[128,256]]},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C16","E11","output"],"cell":{"lines":[985,985],"byte_range":[335578,337507],"five":[1929,1,0,0,"e34594b257da"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C16","output"],"cell":{"lines":[974,974],"byte_range":[411794,414090],"five":[2296,1,0,0,"5a7e7849a8fe"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E05","step":"W.supported","view":"V0","reason":"ENTRY_WIDTH_DOMAIN","operands":[192,[128,256]]},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C16","E12","output"],"cell":{"lines":[986,986],"byte_range":[337507,339485],"five":[1978,1,0,0,"0a64f897ea91"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C16","output"],"cell":{"lines":[993,993],"byte_range":[455321,457674],"five":[2353,1,0,0,"794982ca9fcd"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E05","step":"W.supported","view":"V0","reason":"ENTRY_WIDTH_DOMAIN","operands":[192,[128,256]]},"inherited":true},"events":0}}
  "C17": {"E01":{"A":{"key":["cells","C17","E01","output"],"cell":{"lines":[988,988],"byte_range":[339492,340919],"five":[1427,1,0,0,"cbae3ce8c013"]},"direction":["view","signature"]},"B":{"key":["E01","case_C17","output"],"cell":{"lines":[785,785],"byte_range":[69052,70740],"five":[1688,1,0,0,"0f1a04f240de"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C17","E02","output"],"cell":{"lines":[989,989],"byte_range":[340919,343053],"five":[2134,1,0,0,"bae4c76b6665"]},"direction":["signature","header"]},"B":{"key":["E02","case_C17","output"],"cell":{"lines":[804,804],"byte_range":[113200,115718],"five":[2518,1,0,0,"35b1587456e1"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C17","E03","output"],"cell":{"lines":[990,990],"byte_range":[343053,344859],"five":[1806,1,0,0,"6debfa5ddaa7"]},"direction":["header","usable"]},"B":{"key":["E03","case_C17","output"],"cell":{"lines":[823,823],"byte_range":[152283,154391],"five":[2108,1,0,0,"16bfea72fdef"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C17","E04","output"],"cell":{"lines":[991,991],"byte_range":[344859,346759],"five":[1900,1,0,0,"5643984758bc"]},"direction":["header","table"]},"B":{"key":["E04","case_C17","output"],"cell":{"lines":[842,842],"byte_range":[192425,194665],"five":[2240,1,0,0,"0e1adb9fa413"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C17","E05","output"],"cell":{"lines":[992,992],"byte_range":[346759,348584],"five":[1825,1,0,0,"abdad5444a3d"]},"direction":["table","array"]},"B":{"key":["E05","case_C17","output"],"cell":{"lines":[861,861],"byte_range":[231853,234006],"five":[2153,1,0,0,"39af30678ae4"]},"direction":["table","array"]},"output":{"type":"null","value":null},"stop":{"step":"array.capacity","order":5,"origin":{"edge":"E05","step":"array.capacity","view":"V0","reason":"ARRAY_EXCEEDS_CAPACITY","operands":[1920,1536]},"inherited":false},"events":0},"E06":{"A":{"key":["cells","C17","E06","output"],"cell":{"lines":[993,993],"byte_range":[348584,350429],"five":[1845,1,0,0,"6752f6761bcd"]},"direction":["table","number"]},"B":{"key":["E06","case_C17","output"],"cell":{"lines":[880,880],"byte_range":[272925,275132],"five":[2207,1,0,0,"3009f811f9c2"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C17","E07","output"],"cell":{"lines":[994,994],"byte_range":[350429,351809],"five":[1380,1,0,0,"c660bc61a035"]},"direction":["array","entry"]},"B":{"key":["E07","case_C17","output"],"cell":{"lines":[899,899],"byte_range":[304226,305865],"five":[1639,1,0,0,"12f183989ab9"]},"direction":["array","entry"]},"output":{"type":"null","value":null},"stop":{"step":"E05","order":1,"origin":{"edge":"E05","step":"array.capacity","view":"V0","reason":"ARRAY_EXCEEDS_CAPACITY","operands":[1920,1536]},"inherited":true},"events":0},"E08":{"A":{"key":["cells","C17","E08","output"],"cell":{"lines":[995,995],"byte_range":[351809,352610],"five":[801,1,0,0,"d999026b13d1"]},"direction":["entry","start"]},"B":{"key":["E08","case_C17","output"],"cell":{"lines":[918,918],"byte_range":[325726,326687],"five":[961,1,0,0,"b6c9e239a0e8"]},"direction":["entry","start"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E05","step":"array.capacity","view":"V0","reason":"ARRAY_EXCEEDS_CAPACITY","operands":[1920,1536]},"inherited":true},"events":0},"E09":{"A":{"key":["cells","C17","E09","output"],"cell":{"lines":[996,996],"byte_range":[352610,353410],"five":[800,1,0,0,"cea16651048f"]},"direction":["entry","last"]},"B":{"key":["E09","case_C17","output"],"cell":{"lines":[937,937],"byte_range":[346132,347092],"five":[960,1,0,0,"3995eeebce5e"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"E07","order":1,"origin":{"edge":"E05","step":"array.capacity","view":"V0","reason":"ARRAY_EXCEEDS_CAPACITY","operands":[1920,1536]},"inherited":true},"events":0},"E10":{"A":{"key":["cells","C17","E10","output"],"cell":{"lines":[997,997],"byte_range":[353410,354764],"five":[1354,1,0,0,"0e8e1e932d51"]},"direction":["last","length"]},"B":{"key":["E10","case_C17","output"],"cell":{"lines":[956,956],"byte_range":[373918,375527],"five":[1609,1,0,0,"80bacc631f76"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E08","order":1,"origin":{"edge":"E05","step":"array.capacity","view":"V0","reason":"ARRAY_EXCEEDS_CAPACITY","operands":[1920,1536]},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C17","E11","output"],"cell":{"lines":[998,998],"byte_range":[354764,356708],"five":[1944,1,0,0,"a54dabab884a"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C17","output"],"cell":{"lines":[975,975],"byte_range":[414090,416401],"five":[2311,1,0,0,"be6761039984"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E05","step":"array.capacity","view":"V0","reason":"ARRAY_EXCEEDS_CAPACITY","operands":[1920,1536]},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C17","E12","output"],"cell":{"lines":[999,999],"byte_range":[356708,358704],"five":[1996,1,0,0,"d13a440c87a0"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C17","output"],"cell":{"lines":[994,994],"byte_range":[457674,460045],"five":[2371,1,0,0,"3de7fb13ccde"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E05","step":"array.capacity","view":"V0","reason":"ARRAY_EXCEEDS_CAPACITY","operands":[1920,1536]},"inherited":true},"events":0}}
  "C18": {"E01":{"A":{"key":["cells","C18","E01","output"],"cell":{"lines":[1001,1001],"byte_range":[358711,360140],"five":[1429,1,0,0,"12be11fa4664"]},"direction":["view","signature"]},"B":{"key":["E01","case_C18","output"],"cell":{"lines":[786,786],"byte_range":[70740,72431],"five":[1691,1,0,0,"55b0fac79e97"]},"direction":["view","signature"]},"output":{"type":"int","value":6075990659671082565},"stop":null,"events":1},"E02":{"A":{"key":["cells","C18","E02","output"],"cell":{"lines":[1002,1002],"byte_range":[360140,362278],"five":[2138,1,0,0,"6187758b58b2"]},"direction":["signature","header"]},"B":{"key":["E02","case_C18","output"],"cell":{"lines":[805,805],"byte_range":[115718,118241],"five":[2523,1,0,0,"24d0fddc5dd1"]},"direction":["signature","header"]},"output":{"type":"list","value":[512,512,92]},"stop":null,"events":1},"E03":{"A":{"key":["cells","C18","E03","output"],"cell":{"lines":[1003,1003],"byte_range":[362278,364088],"five":[1810,1,0,0,"4fa5e4cd7a6e"]},"direction":["header","usable"]},"B":{"key":["E03","case_C18","output"],"cell":{"lines":[824,824],"byte_range":[154391,156504],"five":[2113,1,0,0,"cbfd6bfd83d0"]},"direction":["header","usable"]},"output":{"type":"list","value":[34,254]},"stop":null,"events":1},"E04":{"A":{"key":["cells","C18","E04","output"],"cell":{"lines":[1004,1004],"byte_range":[364088,365994],"five":[1906,1,0,0,"c8c6ea98ef7a"]},"direction":["header","table"]},"B":{"key":["E04","case_C18","output"],"cell":{"lines":[843,843],"byte_range":[194665,196912],"five":[2247,1,0,0,"4e2bd0f7c0d5"]},"direction":["header","table"]},"output":{"type":"list","value":[512,2,7,128]},"stop":null,"events":1},"E05":{"A":{"key":["cells","C18","E05","output"],"cell":{"lines":[1005,1005],"byte_range":[365994,367807],"five":[1813,1,0,0,"4bfed4064b69"]},"direction":["table","array"]},"B":{"key":["E05","case_C18","output"],"cell":{"lines":[862,862],"byte_range":[234006,236142],"five":[2136,1,0,0,"d8aff79bbde1"]},"direction":["table","array"]},"output":{"type":"list","value":[512,128,1024,1920,2]},"stop":null,"events":1},"E06":{"A":{"key":["cells","C18","E06","output"],"cell":{"lines":[1006,1006],"byte_range":[367807,369652],"five":[1845,1,0,0,"b4d3eae93146"]},"direction":["table","number"]},"B":{"key":["E06","case_C18","output"],"cell":{"lines":[881,881],"byte_range":[275132,277340],"five":[2208,1,0,0,"6ecff0c5d367"]},"direction":["table","number"]},"output":{"type":"int","value":3},"stop":null,"events":1},"E07":{"A":{"key":["cells","C18","E07","output"],"cell":{"lines":[1007,1007],"byte_range":[369652,371034],"five":[1382,1,0,0,"109d39cbac64"]},"direction":["array","entry"]},"B":{"key":["E07","case_C18","output"],"cell":{"lines":[900,900],"byte_range":[305865,307505],"five":[1640,1,0,0,"e0547b508eef"]},"direction":["array","entry"]},"output":{"type":"list","value":[512,3,1280]},"stop":null,"events":1},"E08":{"A":{"key":["cells","C18","E08","output"],"cell":{"lines":[1008,1008],"byte_range":[371034,372048],"five":[1014,1,0,0,"a14689c1cd9c"]},"direction":["entry","start"]},"B":{"key":["E08","case_C18","output"],"cell":{"lines":[919,919],"byte_range":[326687,327888],"five":[1201,1,0,0,"772be07bc811"]},"direction":["entry","start"]},"output":{"type":"int","value":71},"stop":null,"events":1},"E09":{"A":{"key":["cells","C18","E09","output"],"cell":{"lines":[1009,1009],"byte_range":[372048,373056],"five":[1008,1,0,0,"252e984cf3e0"]},"direction":["entry","last"]},"B":{"key":["E09","case_C18","output"],"cell":{"lines":[938,938],"byte_range":[347092,348293],"five":[1201,1,0,0,"b08aeafc4074"]},"direction":["entry","last"]},"output":{"type":"null","value":null},"stop":{"step":"Y","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":false},"events":0},"E10":{"A":{"key":["cells","C18","E10","output"],"cell":{"lines":[1010,1010],"byte_range":[373056,374417],"five":[1361,1,0,0,"20950f611126"]},"direction":["last","length"]},"B":{"key":["E10","case_C18","output"],"cell":{"lines":[957,957],"byte_range":[375527,377152],"five":[1625,1,0,0,"643ea78bf45c"]},"direction":["last","length"]},"output":{"type":"null","value":null},"stop":{"step":"E09","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"events":0},"E11":{"A":{"key":["cells","C18","E11","output"],"cell":{"lines":[1011,1011],"byte_range":[374417,376451],"five":[2034,1,0,0,"42e4d77ef959"]},"direction":["usable","inside"]},"B":{"key":["E11","case_C18","output"],"cell":{"lines":[976,976],"byte_range":[416401,418823],"five":[2422,1,0,0,"5c64338560a5"]},"direction":["usable","inside"]},"output":{"type":"null","value":null},"stop":{"step":"E10","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"events":0},"E12":{"A":{"key":["cells","C18","E12","output"],"cell":{"lines":[1012,1012],"byte_range":[376451,378555],"five":[2104,1,0,0,"115b13f22ec5"]},"direction":["inside","sectors"]},"B":{"key":["E12","case_C18","output"],"cell":{"lines":[995,995],"byte_range":[460045,462549],"five":[2504,1,0,0,"89cb66d64188"]},"direction":["inside","sectors"]},"output":{"type":"null","value":null},"stop":{"step":"E11","order":1,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"events":0}}
~~~

~~~yaml
T_independent_96_sample_sites:
  "A/C02/E01": {"key":["cells","C02","E01","output"],"cell":{"lines":[793,793],"byte_range":[50126,51569],"five":[1443,1,0,0,"6237aed31708"]},"definition":{"lines":[766,766],"byte_range":[23482,23913],"five":[431,1,0,0,"a000636c7594"]},"view":"V0","direction":["view","signature"],"required":["V","B","B.supported","S"],"visited_types":["str","int","bool","int"],"actual_get":[{"key":"V","type":"str","value":"V0"},{"key":"B","type":"int","value":4096},{"key":"B.supported","type":"bool","value":true},{"key":"S","type":"int","value":6075990659671082565}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":6075990659671082565},"output_range":[51448,51467],"events":[{"endpoint":"signature","type":"int","value":6075990659671082565,"units":"ordinary u64"}],"payload_short12":"78539e820ecb","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E01": {"key":["E01","case_C02","output"],"cell":{"lines":[770,770],"byte_range":[43776,45480],"five":[1704,1,0,0,"bd92bbdba1bf"]},"definition":{"lines":[768,768],"byte_range":[41548,42086],"five":[538,1,0,0,"5c9d87c4d5a4"]},"view":"V0","direction":["view","signature"],"required":["V","B","B.supported","S"],"visited_types":["str","int","bool","int"],"actual_get":[{"key":"V","type":"str","value":"V0"},{"key":"B","type":"int","value":4096},{"key":"B.supported","type":"bool","value":true},{"key":"S","type":"int","value":6075990659671082565}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":6075990659671082565},"output_range":[45341,45360],"events":[{"endpoint":"signature","type":"int","value":6075990659671082565,"units":"ordinary u64"}],"payload_short12":"78539e820ecb","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E02": {"key":["cells","C02","E02","output"],"cell":{"lines":[794,794],"byte_range":[51569,53726],"five":[2157,1,0,0,"b985df661145"]},"definition":{"lines":[767,767],"byte_range":[23913,24544],"five":[631,1,0,0,"53428bddbff8"]},"view":"V0","direction":["signature","header"],"required":["E01","S.magic","R","R.expected","h","h.range"],"visited_types":["int","bool","int","bool","int","bool"],"actual_get":[{"key":"E01","type":"int","value":6075990659671082565},{"key":"S.magic","type":"bool","value":true},{"key":"R","type":"int","value":65536},{"key":"R.expected","type":"bool","value":true},{"key":"h","type":"int","value":92},{"key":"h.range","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4096,4096,92]},"output_range":[53609,53623],"events":[{"endpoint":"header","type":"list","value":[4096,4096,92],"units":["byte","byte","byte"]}],"payload_short12":"275f42615326","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E02": {"key":["E02","case_C02","output"],"cell":{"lines":[789,789],"byte_range":[75732,78273],"five":[2541,1,0,0,"e177a677937c"]},"definition":{"lines":[787,787],"byte_range":[72431,73210],"five":[779,1,0,0,"5f451b177db5"]},"view":"V0","direction":["signature","header"],"required":["E01","S.magic","R","R.expected","h","h.range"],"visited_types":["int","bool","int","bool","int","bool"],"actual_get":[{"key":"E01","type":"int","value":6075990659671082565},{"key":"S.magic","type":"bool","value":true},{"key":"R","type":"int","value":65536},{"key":"R.expected","type":"bool","value":true},{"key":"h","type":"int","value":92},{"key":"h.range","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4096,4096,92]},"output_range":[78134,78148],"events":[{"endpoint":"header","type":"list","value":[4096,4096,92],"units":["byte","byte","byte"]}],"payload_short12":"1baa952dabd5","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E03": {"key":["cells","C02","E03","output"],"cell":{"lines":[795,795],"byte_range":[53726,55562],"five":[1836,1,0,0,"78b03e0bd822"]},"definition":{"lines":[768,768],"byte_range":[24544,25104],"five":[560,1,0,0,"e5fea44e55b6"]},"view":"V0","direction":["header","usable"],"required":["E02","usable_first","usable_last","usable.order"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E02","type":"list","value":[4096,4096,92]},{"key":"usable_first","type":"int","value":34},{"key":"usable_last","type":"int","value":254},{"key":"usable.order","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[34,254]},"output_range":[55450,55458],"events":[{"endpoint":"usable","type":"list","value":[34,254],"units":["logical LBA","logical LBA"]}],"payload_short12":"58d9b00f011d","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E03": {"key":["E03","case_C02","output"],"cell":{"lines":[808,808],"byte_range":[121040,123178],"five":[2138,1,0,0,"46c59c3e89a3"]},"definition":{"lines":[806,806],"byte_range":[118241,118928],"five":[687,1,0,0,"724080046165"]},"view":"V0","direction":["header","usable"],"required":["E02","usable_first","usable_last","usable.order"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E02","type":"list","value":[4096,4096,92]},{"key":"usable_first","type":"int","value":34},{"key":"usable_last","type":"int","value":254},{"key":"usable.order","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[34,254]},"output_range":[123046,123054],"events":[{"endpoint":"usable","type":"list","value":[34,254],"units":["logical LBA","logical LBA"]}],"payload_short12":"696f5e58e047","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E04": {"key":["cells","C02","E04","output"],"cell":{"lines":[796,796],"byte_range":[55562,57499],"five":[1937,1,0,0,"93d584154796"]},"definition":{"lines":[769,769],"byte_range":[25104,25662],"five":[558,1,0,0,"f5cf0ce332a5"]},"view":"V0","direction":["header","table"],"required":["E02","T","N","W"],"visited_types":["list","int","int","int"],"actual_get":[{"key":"E02","type":"list","value":[4096,4096,92]},{"key":"T","type":"int","value":2},{"key":"N","type":"int","value":7},{"key":"W","type":"int","value":128}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4096,2,7,128]},"output_range":[57362,57376],"events":[{"endpoint":"table","type":"list","value":[4096,2,7,128],"units":["byte","logical LBA","entry count","byte"]}],"payload_short12":"61fae643a5d3","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E04": {"key":["E04","case_C02","output"],"cell":{"lines":[827,827],"byte_range":[159444,161721],"five":[2277,1,0,0,"db4a4ed6eeab"]},"definition":{"lines":[825,825],"byte_range":[156504,157198],"five":[694,1,0,0,"04808c71cd40"]},"view":"V0","direction":["header","table"],"required":["E02","T","N","W"],"visited_types":["list","int","int","int"],"actual_get":[{"key":"E02","type":"list","value":[4096,4096,92]},{"key":"T","type":"int","value":2},{"key":"N","type":"int","value":7},{"key":"W","type":"int","value":128}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4096,2,7,128]},"output_range":[161560,161574],"events":[{"endpoint":"table","type":"list","value":[4096,2,7,128],"units":["byte","logical LBA","entry count","byte"]}],"payload_short12":"92fc6c2f03e5","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E05": {"key":["cells","C02","E05","output"],"cell":{"lines":[797,797],"byte_range":[57499,59319],"five":[1820,1,0,0,"194b88e191ea"]},"definition":{"lines":[770,770],"byte_range":[25662,26335],"five":[673,1,0,0,"10e3c70b74f6"]},"view":"V0","direction":["table","array"],"required":["E04","W.supported","array.span","K","array.capacity","array.covered_blocks"],"visited_types":["list","bool","list","int","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[4096,2,7,128]},{"key":"W.supported","type":"bool","value":true},{"key":"array.span","type":"list","value":[8192,896,9088]},{"key":"K","type":"int","value":256},{"key":"array.capacity","type":"bool","value":true},{"key":"array.covered_blocks","type":"int","value":1}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4096,128,8192,9088,1]},"output_range":[59134,59156],"events":[{"endpoint":"array","type":"list","value":[4096,128,8192,9088,1],"units":["byte","byte","byte offset","exclusive byte offset","logical block count"]}],"payload_short12":"dec7c35b137e","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E05": {"key":["E05","case_C02","output"],"cell":{"lines":[846,846],"byte_range":[199855,201997],"five":[2142,1,0,0,"cc5985f7f7b6"]},"definition":{"lines":[844,844],"byte_range":[196912,197720],"five":[808,1,0,0,"933aec3eadbd"]},"view":"V0","direction":["table","array"],"required":["E04","W.supported","array.span","K","array.capacity","array.covered_blocks"],"visited_types":["list","bool","list","int","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[4096,2,7,128]},{"key":"W.supported","type":"bool","value":true},{"key":"array.span","type":"list","value":[8192,896,9088]},{"key":"K","type":"int","value":256},{"key":"array.capacity","type":"bool","value":true},{"key":"array.covered_blocks","type":"int","value":1}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4096,128,8192,9088,1]},"output_range":[201786,201808],"events":[{"endpoint":"array","type":"list","value":[4096,128,8192,9088,1],"units":["byte","byte","byte offset","exclusive byte offset","logical block count"]}],"payload_short12":"fd0709e549db","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E06": {"key":["cells","C02","E06","output"],"cell":{"lines":[798,798],"byte_range":[59319,61166],"five":[1847,1,0,0,"868e8e76e0d1"]},"definition":{"lines":[771,771],"byte_range":[26335,27009],"five":[674,1,0,0,"b855cd1b2784"]},"view":"V0","direction":["table","number"],"required":["E04","j","slot.range","F","F.positive","number.limit","number.result"],"visited_types":["list","int","bool","int","bool","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[4096,2,7,128]},{"key":"j","type":"int","value":0},{"key":"slot.range","type":"bool","value":true},{"key":"F","type":"int","value":256},{"key":"F.positive","type":"bool","value":true},{"key":"number.limit","type":"bool","value":true},{"key":"number.result","type":"int","value":1}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":1},"output_range":[61070,61071],"events":[{"endpoint":"number","type":"int","value":1,"units":"one-based partition number"}],"payload_short12":"e7619e8152ee","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E06": {"key":["E06","case_C02","output"],"cell":{"lines":[865,865],"byte_range":[239165,241374],"five":[2209,1,0,0,"5507e5590435"]},"definition":{"lines":[863,863],"byte_range":[236142,236958],"five":[816,1,0,0,"4ec7fc7f8279"]},"view":"V0","direction":["table","number"],"required":["E04","j","slot.range","F","F.positive","number.limit","number.result"],"visited_types":["list","int","bool","int","bool","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[4096,2,7,128]},{"key":"j","type":"int","value":0},{"key":"slot.range","type":"bool","value":true},{"key":"F","type":"int","value":256},{"key":"F.positive","type":"bool","value":true},{"key":"number.limit","type":"bool","value":true},{"key":"number.result","type":"int","value":1}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":1},"output_range":[241260,241261],"events":[{"endpoint":"number","type":"int","value":1,"units":"one-based partition number"}],"payload_short12":"3c680f625286","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E07": {"key":["cells","C02","E07","output"],"cell":{"lines":[799,799],"byte_range":[61166,62552],"five":[1386,1,0,0,"65866407dc2e"]},"definition":{"lines":[772,772],"byte_range":[27009,27649],"five":[640,1,0,0,"25479a29ac8b"]},"view":"V0","direction":["array","entry"],"required":["E05","E06","entry.address","entry.contained"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E05","type":"list","value":[4096,128,8192,9088,1]},{"key":"E06","type":"int","value":1},{"key":"entry.address","type":"int","value":8192},{"key":"entry.contained","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4096,1,8192]},"output_range":[62409,62422],"events":[{"endpoint":"entry","type":"list","value":[4096,1,8192],"units":["byte","one-based partition number","byte offset"]}],"payload_short12":"3ac80d97a6c2","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E07": {"key":["E07","case_C02","output"],"cell":{"lines":[884,884],"byte_range":[279755,281398],"five":[1643,1,0,0,"ed0e2474ca68"]},"definition":{"lines":[882,882],"byte_range":[277340,278116],"five":[776,1,0,0,"5446e6adeef1"]},"view":"V0","direction":["array","entry"],"required":["E05","E06","entry.address","entry.contained"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E05","type":"list","value":[4096,128,8192,9088,1]},{"key":"E06","type":"int","value":1},{"key":"entry.address","type":"int","value":8192},{"key":"entry.contained","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4096,1,8192]},"output_range":[281233,281246],"events":[{"endpoint":"entry","type":"list","value":[4096,1,8192],"units":["byte","one-based partition number","byte offset"]}],"payload_short12":"6e626c8a46cb","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E08": {"key":["cells","C02","E08","output"],"cell":{"lines":[800,800],"byte_range":[62552,63569],"five":[1017,1,0,0,"cc8eb95a41e1"]},"definition":{"lines":[773,773],"byte_range":[27649,28057],"five":[408,1,0,0,"0c8e9a08470d"]},"view":"V0","direction":["entry","start"],"required":["E07","X"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[4096,1,8192]},{"key":"X","type":"int","value":40}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":40},"output_range":[63487,63489],"events":[{"endpoint":"start","type":"int","value":40,"units":"logical LBA"}],"payload_short12":"c303a5fa2ca2","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E08": {"key":["E08","case_C02","output"],"cell":{"lines":[903,903],"byte_range":[309214,310417],"five":[1203,1,0,0,"1314831c04e2"]},"definition":{"lines":[901,901],"byte_range":[307505,308014],"five":[509,1,0,0,"df1e594e11bc"]},"view":"V0","direction":["entry","start"],"required":["E07","X"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[4096,1,8192]},{"key":"X","type":"int","value":40}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":40},"output_range":[310317,310319],"events":[{"endpoint":"start","type":"int","value":40,"units":"logical LBA"}],"payload_short12":"c3898d9518f4","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E09": {"key":["cells","C02","E09","output"],"cell":{"lines":[801,801],"byte_range":[63569,64584],"five":[1015,1,0,0,"ffa2d6b87999"]},"definition":{"lines":[774,774],"byte_range":[28057,28464],"five":[407,1,0,0,"4b2bae7272eb"]},"view":"V0","direction":["entry","last"],"required":["E07","Y"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[4096,1,8192]},{"key":"Y","type":"int","value":44}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":44},"output_range":[64503,64505],"events":[{"endpoint":"last","type":"int","value":44,"units":"logical LBA"}],"payload_short12":"e67fd2804041","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E09": {"key":["E09","case_C02","output"],"cell":{"lines":[922,922],"byte_range":[329593,330794],"five":[1201,1,0,0,"8a13c5cea0eb"]},"definition":{"lines":[920,920],"byte_range":[327888,328395],"five":[507,1,0,0,"d0b355b2c180"]},"view":"V0","direction":["entry","last"],"required":["E07","Y"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[4096,1,8192]},{"key":"Y","type":"int","value":44}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":44},"output_range":[330695,330697],"events":[{"endpoint":"last","type":"int","value":44,"units":"logical LBA"}],"payload_short12":"6016ec6d8404","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E10": {"key":["cells","C02","E10","output"],"cell":{"lines":[802,802],"byte_range":[64584,65828],"five":[1244,1,0,0,"39f44f102cf5"]},"definition":{"lines":[775,775],"byte_range":[28464,29053],"five":[589,1,0,0,"454e94c242c2"]},"view":"V0","direction":["last","length"],"required":["E08","E09","ends.order","length.count"],"visited_types":["int","int","bool","int"],"actual_get":[{"key":"E08","type":"int","value":40},{"key":"E09","type":"int","value":44},{"key":"ends.order","type":"bool","value":true},{"key":"length.count","type":"int","value":5}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":5},"output_range":[65739,65740],"events":[{"endpoint":"length","type":"int","value":5,"units":"logical block count"}],"payload_short12":"a743ad1802f5","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E10": {"key":["E10","case_C02","output"],"cell":{"lines":[941,941],"byte_range":[350503,351996],"five":[1493,1,0,0,"0bddd51a5241"]},"definition":{"lines":[939,939],"byte_range":[348293,349010],"five":[717,1,0,0,"e40e5f6c6a19"]},"view":"V0","direction":["last","length"],"required":["E08","E09","ends.order","length.count"],"visited_types":["int","int","bool","int"],"actual_get":[{"key":"E08","type":"int","value":40},{"key":"E09","type":"int","value":44},{"key":"ends.order","type":"bool","value":true},{"key":"length.count","type":"int","value":5}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":5},"output_range":[351889,351890],"events":[{"endpoint":"length","type":"int","value":5,"units":"logical block count"}],"payload_short12":"05efdf94dcce","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E11": {"key":["cells","C02","E11","output"],"cell":{"lines":[803,803],"byte_range":[65828,67626],"five":[1798,1,0,0,"3efa48a19572"]},"definition":{"lines":[776,776],"byte_range":[29053,29879],"five":[826,1,0,0,"a5e54bdd4b78"]},"view":"V0","direction":["usable","inside"],"required":["E03","E10","E08","E09","first.inside","last.inside"],"visited_types":["list","int","int","int","bool","bool"],"actual_get":[{"key":"E03","type":"list","value":[34,254]},{"key":"E10","type":"int","value":5},{"key":"E08","type":"int","value":40},{"key":"E09","type":"int","value":44},{"key":"first.inside","type":"bool","value":true},{"key":"last.inside","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"bool","value":true},"output_range":[67542,67546],"events":[{"endpoint":"inside","type":"bool","value":true,"units":"Boolean"}],"payload_short12":"05d3163ca633","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E11": {"key":["E11","case_C02","output"],"cell":{"lines":[960,960],"byte_range":[380307,382462],"five":[2155,1,0,0,"0a6f17c233ed"]},"definition":{"lines":[958,958],"byte_range":[377152,378152],"five":[1000,1,0,0,"6c87f57ec00a"]},"view":"V0","direction":["usable","inside"],"required":["E03","E10","E08","E09","first.inside","last.inside"],"visited_types":["list","int","int","int","bool","bool"],"actual_get":[{"key":"E03","type":"list","value":[34,254]},{"key":"E10","type":"int","value":5},{"key":"E08","type":"int","value":40},{"key":"E09","type":"int","value":44},{"key":"first.inside","type":"bool","value":true},{"key":"last.inside","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"bool","value":true},"output_range":[382360,382364],"events":[{"endpoint":"inside","type":"bool","value":true,"units":"Boolean"}],"payload_short12":"3c6f7938978a","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C02/E12": {"key":["cells","C02","E12","output"],"cell":{"lines":[804,804],"byte_range":[67626,69560],"five":[1934,1,0,0,"1b914493802d"]},"definition":{"lines":[777,777],"byte_range":[29879,30791],"five":[912,1,0,0,"0e59881dbf61"]},"view":"V0","direction":["inside","sectors"],"required":["E11","inside.true","E07","E08","E10","sectors.convert"],"visited_types":["bool","bool","list","int","int","list"],"actual_get":[{"key":"E11","type":"bool","value":true},{"key":"inside.true","type":"bool","value":true},{"key":"E07","type":"list","value":[4096,1,8192]},{"key":"E08","type":"int","value":40},{"key":"E10","type":"int","value":5},{"key":"sectors.convert","type":"list","value":[1,320,40]}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[1,320,40]},"output_range":[69393,69403],"events":[{"endpoint":"sectors","type":"list","value":[1,320,40],"units":["one-based partition number","512-byte sector offset","512-byte sector count"]}],"payload_short12":"6bb075cac3d6","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C02/E12": {"key":["E12","case_C02","output"],"cell":{"lines":[979,979],"byte_range":[422206,424505],"five":[2299,1,0,0,"f635fc745fa4"]},"definition":{"lines":[977,977],"byte_range":[418823,419918],"five":[1095,1,0,0,"fd8e25d820d5"]},"view":"V0","direction":["inside","sectors"],"required":["E11","inside.true","E07","E08","E10","sectors.convert"],"visited_types":["bool","bool","list","int","int","list"],"actual_get":[{"key":"E11","type":"bool","value":true},{"key":"inside.true","type":"bool","value":true},{"key":"E07","type":"list","value":[4096,1,8192]},{"key":"E08","type":"int","value":40},{"key":"E10","type":"int","value":5},{"key":"sectors.convert","type":"list","value":[1,320,40]}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[1,320,40]},"output_range":[424316,424326],"events":[{"endpoint":"sectors","type":"list","value":[1,320,40],"units":["one-based partition number","512-byte sector offset","512-byte sector count"]}],"payload_short12":"ff14f72943d0","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E01": {"key":["cells","C04","E01","output"],"cell":{"lines":[819,819],"byte_range":[88887,90316],"five":[1429,1,0,0,"507dab9386ab"]},"definition":{"lines":[766,766],"byte_range":[23482,23913],"five":[431,1,0,0,"a000636c7594"]},"view":"V0","direction":["view","signature"],"required":["V","B","B.supported","S"],"visited_types":["str","int","bool","int"],"actual_get":[{"key":"V","type":"str","value":"V0"},{"key":"B","type":"int","value":512},{"key":"B.supported","type":"bool","value":true},{"key":"S","type":"int","value":6075990659671082565}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":6075990659671082565},"output_range":[90195,90214],"events":[{"endpoint":"signature","type":"int","value":6075990659671082565,"units":"ordinary u64"}],"payload_short12":"4df1b6027a86","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E01": {"key":["E01","case_C04","output"],"cell":{"lines":[772,772],"byte_range":[47170,48860],"five":[1690,1,0,0,"8969647ebd60"]},"definition":{"lines":[768,768],"byte_range":[41548,42086],"five":[538,1,0,0,"5c9d87c4d5a4"]},"view":"V0","direction":["view","signature"],"required":["V","B","B.supported","S"],"visited_types":["str","int","bool","int"],"actual_get":[{"key":"V","type":"str","value":"V0"},{"key":"B","type":"int","value":512},{"key":"B.supported","type":"bool","value":true},{"key":"S","type":"int","value":6075990659671082565}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":6075990659671082565},"output_range":[48721,48740],"events":[{"endpoint":"signature","type":"int","value":6075990659671082565,"units":"ordinary u64"}],"payload_short12":"4df1b6027a86","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E02": {"key":["cells","C04","E02","output"],"cell":{"lines":[820,820],"byte_range":[90316,92454],"five":[2138,1,0,0,"d6c2af2de30f"]},"definition":{"lines":[767,767],"byte_range":[23913,24544],"five":[631,1,0,0,"53428bddbff8"]},"view":"V0","direction":["signature","header"],"required":["E01","S.magic","R","R.expected","h","h.range"],"visited_types":["int","bool","int","bool","int","bool"],"actual_get":[{"key":"E01","type":"int","value":6075990659671082565},{"key":"S.magic","type":"bool","value":true},{"key":"R","type":"int","value":65536},{"key":"R.expected","type":"bool","value":true},{"key":"h","type":"int","value":92},{"key":"h.range","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,512,92]},"output_range":[92341,92353],"events":[{"endpoint":"header","type":"list","value":[512,512,92],"units":["byte","byte","byte"]}],"payload_short12":"3113495149da","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E02": {"key":["E02","case_C04","output"],"cell":{"lines":[791,791],"byte_range":[80795,83317],"five":[2522,1,0,0,"d6fa75c048b0"]},"definition":{"lines":[787,787],"byte_range":[72431,73210],"five":[779,1,0,0,"5f451b177db5"]},"view":"V0","direction":["signature","header"],"required":["E01","S.magic","R","R.expected","h","h.range"],"visited_types":["int","bool","int","bool","int","bool"],"actual_get":[{"key":"E01","type":"int","value":6075990659671082565},{"key":"S.magic","type":"bool","value":true},{"key":"R","type":"int","value":65536},{"key":"R.expected","type":"bool","value":true},{"key":"h","type":"int","value":92},{"key":"h.range","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,512,92]},"output_range":[83182,83194],"events":[{"endpoint":"header","type":"list","value":[512,512,92],"units":["byte","byte","byte"]}],"payload_short12":"321687d96251","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E03": {"key":["cells","C04","E03","output"],"cell":{"lines":[821,821],"byte_range":[92454,94264],"five":[1810,1,0,0,"083d70208138"]},"definition":{"lines":[768,768],"byte_range":[24544,25104],"five":[560,1,0,0,"e5fea44e55b6"]},"view":"V0","direction":["header","usable"],"required":["E02","usable_first","usable_last","usable.order"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"usable_first","type":"int","value":34},{"key":"usable_last","type":"int","value":254},{"key":"usable.order","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[34,254]},"output_range":[94152,94160],"events":[{"endpoint":"usable","type":"list","value":[34,254],"units":["logical LBA","logical LBA"]}],"payload_short12":"68aa62c10dc9","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E03": {"key":["E03","case_C04","output"],"cell":{"lines":[810,810],"byte_range":[125290,127402],"five":[2112,1,0,0,"81beba86db58"]},"definition":{"lines":[806,806],"byte_range":[118241,118928],"five":[687,1,0,0,"724080046165"]},"view":"V0","direction":["header","usable"],"required":["E02","usable_first","usable_last","usable.order"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"usable_first","type":"int","value":34},{"key":"usable_last","type":"int","value":254},{"key":"usable.order","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[34,254]},"output_range":[127270,127278],"events":[{"endpoint":"usable","type":"list","value":[34,254],"units":["logical LBA","logical LBA"]}],"payload_short12":"103ef051b323","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E04": {"key":["cells","C04","E04","output"],"cell":{"lines":[822,822],"byte_range":[94264,96170],"five":[1906,1,0,0,"0c25ab0d4ec3"]},"definition":{"lines":[769,769],"byte_range":[25104,25662],"five":[558,1,0,0,"f5cf0ce332a5"]},"view":"V0","direction":["header","table"],"required":["E02","T","N","W"],"visited_types":["list","int","int","int"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"T","type":"int","value":2},{"key":"N","type":"int","value":7},{"key":"W","type":"int","value":128}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,2,7,128]},"output_range":[96035,96048],"events":[{"endpoint":"table","type":"list","value":[512,2,7,128],"units":["byte","logical LBA","entry count","byte"]}],"payload_short12":"e312dae23cb6","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E04": {"key":["E04","case_C04","output"],"cell":{"lines":[829,829],"byte_range":[163963,166209],"five":[2246,1,0,0,"f7109d95c6ea"]},"definition":{"lines":[825,825],"byte_range":[156504,157198],"five":[694,1,0,0,"04808c71cd40"]},"view":"V0","direction":["header","table"],"required":["E02","T","N","W"],"visited_types":["list","int","int","int"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"T","type":"int","value":2},{"key":"N","type":"int","value":7},{"key":"W","type":"int","value":128}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,2,7,128]},"output_range":[166050,166063],"events":[{"endpoint":"table","type":"list","value":[512,2,7,128],"units":["byte","logical LBA","entry count","byte"]}],"payload_short12":"1d97a4775016","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E05": {"key":["cells","C04","E05","output"],"cell":{"lines":[823,823],"byte_range":[96170,97983],"five":[1813,1,0,0,"b114b15c6b5b"]},"definition":{"lines":[770,770],"byte_range":[25662,26335],"five":[673,1,0,0,"10e3c70b74f6"]},"view":"V0","direction":["table","array"],"required":["E04","W.supported","array.span","K","array.capacity","array.covered_blocks"],"visited_types":["list","bool","list","int","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[512,2,7,128]},{"key":"W.supported","type":"bool","value":true},{"key":"array.span","type":"list","value":[1024,896,1920]},{"key":"K","type":"int","value":256},{"key":"array.capacity","type":"bool","value":true},{"key":"array.covered_blocks","type":"int","value":2}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,128,1024,1920,2]},"output_range":[97800,97821],"events":[{"endpoint":"array","type":"list","value":[512,128,1024,1920,2],"units":["byte","byte","byte offset","exclusive byte offset","logical block count"]}],"payload_short12":"81d3727d96bf","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E05": {"key":["E05","case_C04","output"],"cell":{"lines":[848,848],"byte_range":[204135,206270],"five":[2135,1,0,0,"20080810bd93"]},"definition":{"lines":[844,844],"byte_range":[196912,197720],"five":[808,1,0,0,"933aec3eadbd"]},"view":"V0","direction":["table","array"],"required":["E04","W.supported","array.span","K","array.capacity","array.covered_blocks"],"visited_types":["list","bool","list","int","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[512,2,7,128]},{"key":"W.supported","type":"bool","value":true},{"key":"array.span","type":"list","value":[1024,896,1920]},{"key":"K","type":"int","value":256},{"key":"array.capacity","type":"bool","value":true},{"key":"array.covered_blocks","type":"int","value":2}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,128,1024,1920,2]},"output_range":[206061,206082],"events":[{"endpoint":"array","type":"list","value":[512,128,1024,1920,2],"units":["byte","byte","byte offset","exclusive byte offset","logical block count"]}],"payload_short12":"5296a3c1d35e","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E06": {"key":["cells","C04","E06","output"],"cell":{"lines":[824,824],"byte_range":[97983,99828],"five":[1845,1,0,0,"24a91019f000"]},"definition":{"lines":[771,771],"byte_range":[26335,27009],"five":[674,1,0,0,"b855cd1b2784"]},"view":"V0","direction":["table","number"],"required":["E04","j","slot.range","F","F.positive","number.limit","number.result"],"visited_types":["list","int","bool","int","bool","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[512,2,7,128]},{"key":"j","type":"int","value":3},{"key":"slot.range","type":"bool","value":true},{"key":"F","type":"int","value":256},{"key":"F.positive","type":"bool","value":true},{"key":"number.limit","type":"bool","value":true},{"key":"number.result","type":"int","value":4}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":4},"output_range":[99732,99733],"events":[{"endpoint":"number","type":"int","value":4,"units":"one-based partition number"}],"payload_short12":"a3398cfb87cb","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E06": {"key":["E06","case_C04","output"],"cell":{"lines":[867,867],"byte_range":[243581,245788],"five":[2207,1,0,0,"1bed534dbaf3"]},"definition":{"lines":[863,863],"byte_range":[236142,236958],"five":[816,1,0,0,"4ec7fc7f8279"]},"view":"V0","direction":["table","number"],"required":["E04","j","slot.range","F","F.positive","number.limit","number.result"],"visited_types":["list","int","bool","int","bool","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[512,2,7,128]},{"key":"j","type":"int","value":3},{"key":"slot.range","type":"bool","value":true},{"key":"F","type":"int","value":256},{"key":"F.positive","type":"bool","value":true},{"key":"number.limit","type":"bool","value":true},{"key":"number.result","type":"int","value":4}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":4},"output_range":[245674,245675],"events":[{"endpoint":"number","type":"int","value":4,"units":"one-based partition number"}],"payload_short12":"4c3e77655dca","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E07": {"key":["cells","C04","E07","output"],"cell":{"lines":[825,825],"byte_range":[99828,101210],"five":[1382,1,0,0,"ebc789c999ca"]},"definition":{"lines":[772,772],"byte_range":[27009,27649],"five":[640,1,0,0,"25479a29ac8b"]},"view":"V0","direction":["array","entry"],"required":["E05","E06","entry.address","entry.contained"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E05","type":"list","value":[512,128,1024,1920,2]},{"key":"E06","type":"int","value":4},{"key":"entry.address","type":"int","value":1408},{"key":"entry.contained","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,4,1408]},"output_range":[101069,101081],"events":[{"endpoint":"entry","type":"list","value":[512,4,1408],"units":["byte","one-based partition number","byte offset"]}],"payload_short12":"21b65b7617a5","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E07": {"key":["E07","case_C04","output"],"cell":{"lines":[886,886],"byte_range":[283037,284676],"five":[1639,1,0,0,"d28e3ba51a6b"]},"definition":{"lines":[882,882],"byte_range":[277340,278116],"five":[776,1,0,0,"5446e6adeef1"]},"view":"V0","direction":["array","entry"],"required":["E05","E06","entry.address","entry.contained"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E05","type":"list","value":[512,128,1024,1920,2]},{"key":"E06","type":"int","value":4},{"key":"entry.address","type":"int","value":1408},{"key":"entry.contained","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,4,1408]},"output_range":[284513,284525],"events":[{"endpoint":"entry","type":"list","value":[512,4,1408],"units":["byte","one-based partition number","byte offset"]}],"payload_short12":"9662fdd41348","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E08": {"key":["cells","C04","E08","output"],"cell":{"lines":[826,826],"byte_range":[101210,102230],"five":[1020,1,0,0,"f39eee784ed4"]},"definition":{"lines":[773,773],"byte_range":[27649,28057],"five":[408,1,0,0,"0c8e9a08470d"]},"view":"V0","direction":["entry","start"],"required":["E07","X"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[512,4,1408]},{"key":"X","type":"int","value":254}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":254},"output_range":[102146,102149],"events":[{"endpoint":"start","type":"int","value":254,"units":"logical LBA"}],"payload_short12":"e7897ddc7ea4","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E08": {"key":["E08","case_C04","output"],"cell":{"lines":[905,905],"byte_range":[311617,312823],"five":[1206,1,0,0,"0e981433523c"]},"definition":{"lines":[901,901],"byte_range":[307505,308014],"five":[509,1,0,0,"df1e594e11bc"]},"view":"V0","direction":["entry","start"],"required":["E07","X"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[512,4,1408]},{"key":"X","type":"int","value":254}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":254},"output_range":[312721,312724],"events":[{"endpoint":"start","type":"int","value":254,"units":"logical LBA"}],"payload_short12":"29d8ec33c652","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E09": {"key":["cells","C04","E09","output"],"cell":{"lines":[827,827],"byte_range":[102230,103248],"five":[1018,1,0,0,"95e85835cce9"]},"definition":{"lines":[774,774],"byte_range":[28057,28464],"five":[407,1,0,0,"4b2bae7272eb"]},"view":"V0","direction":["entry","last"],"required":["E07","Y"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[512,4,1408]},{"key":"Y","type":"int","value":254}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":254},"output_range":[103165,103168],"events":[{"endpoint":"last","type":"int","value":254,"units":"logical LBA"}],"payload_short12":"a365fc1ecc75","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E09": {"key":["E09","case_C04","output"],"cell":{"lines":[924,924],"byte_range":[331992,333196],"five":[1204,1,0,0,"10f14e265513"]},"definition":{"lines":[920,920],"byte_range":[327888,328395],"five":[507,1,0,0,"d0b355b2c180"]},"view":"V0","direction":["entry","last"],"required":["E07","Y"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[512,4,1408]},{"key":"Y","type":"int","value":254}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":254},"output_range":[333095,333098],"events":[{"endpoint":"last","type":"int","value":254,"units":"logical LBA"}],"payload_short12":"53ec2f681862","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E10": {"key":["cells","C04","E10","output"],"cell":{"lines":[828,828],"byte_range":[103248,104500],"five":[1252,1,0,0,"e1a730da45c0"]},"definition":{"lines":[775,775],"byte_range":[28464,29053],"five":[589,1,0,0,"454e94c242c2"]},"view":"V0","direction":["last","length"],"required":["E08","E09","ends.order","length.count"],"visited_types":["int","int","bool","int"],"actual_get":[{"key":"E08","type":"int","value":254},{"key":"E09","type":"int","value":254},{"key":"ends.order","type":"bool","value":true},{"key":"length.count","type":"int","value":1}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":1},"output_range":[104411,104412],"events":[{"endpoint":"length","type":"int","value":1,"units":"logical block count"}],"payload_short12":"1c53df596c71","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E10": {"key":["E10","case_C04","output"],"cell":{"lines":[943,943],"byte_range":[353489,354990],"five":[1501,1,0,0,"78ad01fcd818"]},"definition":{"lines":[939,939],"byte_range":[348293,349010],"five":[717,1,0,0,"e40e5f6c6a19"]},"view":"V0","direction":["last","length"],"required":["E08","E09","ends.order","length.count"],"visited_types":["int","int","bool","int"],"actual_get":[{"key":"E08","type":"int","value":254},{"key":"E09","type":"int","value":254},{"key":"ends.order","type":"bool","value":true},{"key":"length.count","type":"int","value":1}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":1},"output_range":[354883,354884],"events":[{"endpoint":"length","type":"int","value":1,"units":"logical block count"}],"payload_short12":"3d42291be9b5","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E11": {"key":["cells","C04","E11","output"],"cell":{"lines":[829,829],"byte_range":[104500,106304],"five":[1804,1,0,0,"10103416aedc"]},"definition":{"lines":[776,776],"byte_range":[29053,29879],"five":[826,1,0,0,"a5e54bdd4b78"]},"view":"V0","direction":["usable","inside"],"required":["E03","E10","E08","E09","first.inside","last.inside"],"visited_types":["list","int","int","int","bool","bool"],"actual_get":[{"key":"E03","type":"list","value":[34,254]},{"key":"E10","type":"int","value":1},{"key":"E08","type":"int","value":254},{"key":"E09","type":"int","value":254},{"key":"first.inside","type":"bool","value":true},{"key":"last.inside","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"bool","value":true},"output_range":[106220,106224],"events":[{"endpoint":"inside","type":"bool","value":true,"units":"Boolean"}],"payload_short12":"21781f31af82","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E11": {"key":["E11","case_C04","output"],"cell":{"lines":[962,962],"byte_range":[384617,386778],"five":[2161,1,0,0,"3704e969da20"]},"definition":{"lines":[958,958],"byte_range":[377152,378152],"five":[1000,1,0,0,"6c87f57ec00a"]},"view":"V0","direction":["usable","inside"],"required":["E03","E10","E08","E09","first.inside","last.inside"],"visited_types":["list","int","int","int","bool","bool"],"actual_get":[{"key":"E03","type":"list","value":[34,254]},{"key":"E10","type":"int","value":1},{"key":"E08","type":"int","value":254},{"key":"E09","type":"int","value":254},{"key":"first.inside","type":"bool","value":true},{"key":"last.inside","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"bool","value":true},"output_range":[386676,386680],"events":[{"endpoint":"inside","type":"bool","value":true,"units":"Boolean"}],"payload_short12":"24fa67daf836","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C04/E12": {"key":["cells","C04","E12","output"],"cell":{"lines":[830,830],"byte_range":[106304,108234],"five":[1930,1,0,0,"e671560abf49"]},"definition":{"lines":[777,777],"byte_range":[29879,30791],"five":[912,1,0,0,"0e59881dbf61"]},"view":"V0","direction":["inside","sectors"],"required":["E11","inside.true","E07","E08","E10","sectors.convert"],"visited_types":["bool","bool","list","int","int","list"],"actual_get":[{"key":"E11","type":"bool","value":true},{"key":"inside.true","type":"bool","value":true},{"key":"E07","type":"list","value":[512,4,1408]},{"key":"E08","type":"int","value":254},{"key":"E10","type":"int","value":1},{"key":"sectors.convert","type":"list","value":[4,254,1]}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4,254,1]},"output_range":[108069,108078],"events":[{"endpoint":"sectors","type":"list","value":[4,254,1],"units":["one-based partition number","512-byte sector offset","512-byte sector count"]}],"payload_short12":"06d38f90a013","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C04/E12": {"key":["E12","case_C04","output"],"cell":{"lines":[981,981],"byte_range":[426793,429088],"five":[2295,1,0,0,"934c124978e2"]},"definition":{"lines":[977,977],"byte_range":[418823,419918],"five":[1095,1,0,0,"fd8e25d820d5"]},"view":"V0","direction":["inside","sectors"],"required":["E11","inside.true","E07","E08","E10","sectors.convert"],"visited_types":["bool","bool","list","int","int","list"],"actual_get":[{"key":"E11","type":"bool","value":true},{"key":"inside.true","type":"bool","value":true},{"key":"E07","type":"list","value":[512,4,1408]},{"key":"E08","type":"int","value":254},{"key":"E10","type":"int","value":1},{"key":"sectors.convert","type":"list","value":[4,254,1]}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[4,254,1]},"output_range":[428901,428910],"events":[{"endpoint":"sectors","type":"list","value":[4,254,1],"units":["one-based partition number","512-byte sector offset","512-byte sector count"]}],"payload_short12":"201078ec772c","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E01": {"key":["cells","C10","E01","output"],"cell":{"lines":[897,897],"byte_range":[202561,203990],"five":[1429,1,0,0,"bc209213fcfb"]},"definition":{"lines":[766,766],"byte_range":[23482,23913],"five":[431,1,0,0,"a000636c7594"]},"view":"V0","direction":["view","signature"],"required":["V","B","B.supported","S"],"visited_types":["str","int","bool","int"],"actual_get":[{"key":"V","type":"str","value":"V0"},{"key":"B","type":"int","value":512},{"key":"B.supported","type":"bool","value":true},{"key":"S","type":"int","value":6075990659671082565}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":6075990659671082565},"output_range":[203869,203888],"events":[{"endpoint":"signature","type":"int","value":6075990659671082565,"units":"ordinary u64"}],"payload_short12":"feb0edb87c7c","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E01": {"key":["E01","case_C10","output"],"cell":{"lines":[778,778],"byte_range":[57222,58912],"five":[1690,1,0,0,"0040cc2459e1"]},"definition":{"lines":[768,768],"byte_range":[41548,42086],"five":[538,1,0,0,"5c9d87c4d5a4"]},"view":"V0","direction":["view","signature"],"required":["V","B","B.supported","S"],"visited_types":["str","int","bool","int"],"actual_get":[{"key":"V","type":"str","value":"V0"},{"key":"B","type":"int","value":512},{"key":"B.supported","type":"bool","value":true},{"key":"S","type":"int","value":6075990659671082565}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":6075990659671082565},"output_range":[58773,58792],"events":[{"endpoint":"signature","type":"int","value":6075990659671082565,"units":"ordinary u64"}],"payload_short12":"feb0edb87c7c","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E02": {"key":["cells","C10","E02","output"],"cell":{"lines":[898,898],"byte_range":[203990,206128],"five":[2138,1,0,0,"4a42f24b5913"]},"definition":{"lines":[767,767],"byte_range":[23913,24544],"five":[631,1,0,0,"53428bddbff8"]},"view":"V0","direction":["signature","header"],"required":["E01","S.magic","R","R.expected","h","h.range"],"visited_types":["int","bool","int","bool","int","bool"],"actual_get":[{"key":"E01","type":"int","value":6075990659671082565},{"key":"S.magic","type":"bool","value":true},{"key":"R","type":"int","value":65536},{"key":"R.expected","type":"bool","value":true},{"key":"h","type":"int","value":92},{"key":"h.range","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,512,92]},"output_range":[206015,206027],"events":[{"endpoint":"header","type":"list","value":[512,512,92],"units":["byte","byte","byte"]}],"payload_short12":"f9a85fe7a6a8","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E02": {"key":["E02","case_C10","output"],"cell":{"lines":[797,797],"byte_range":[95546,98068],"five":[2522,1,0,0,"957a4eb2a20d"]},"definition":{"lines":[787,787],"byte_range":[72431,73210],"five":[779,1,0,0,"5f451b177db5"]},"view":"V0","direction":["signature","header"],"required":["E01","S.magic","R","R.expected","h","h.range"],"visited_types":["int","bool","int","bool","int","bool"],"actual_get":[{"key":"E01","type":"int","value":6075990659671082565},{"key":"S.magic","type":"bool","value":true},{"key":"R","type":"int","value":65536},{"key":"R.expected","type":"bool","value":true},{"key":"h","type":"int","value":92},{"key":"h.range","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,512,92]},"output_range":[97933,97945],"events":[{"endpoint":"header","type":"list","value":[512,512,92],"units":["byte","byte","byte"]}],"payload_short12":"74fa6091a026","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E03": {"key":["cells","C10","E03","output"],"cell":{"lines":[899,899],"byte_range":[206128,207938],"five":[1810,1,0,0,"a45f6c5bedcc"]},"definition":{"lines":[768,768],"byte_range":[24544,25104],"five":[560,1,0,0,"e5fea44e55b6"]},"view":"V0","direction":["header","usable"],"required":["E02","usable_first","usable_last","usable.order"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"usable_first","type":"int","value":34},{"key":"usable_last","type":"int","value":254},{"key":"usable.order","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[34,254]},"output_range":[207826,207834],"events":[{"endpoint":"usable","type":"list","value":[34,254],"units":["logical LBA","logical LBA"]}],"payload_short12":"9f811efe0c1f","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E03": {"key":["E03","case_C10","output"],"cell":{"lines":[816,816],"byte_range":[137415,139527],"five":[2112,1,0,0,"f9415a7d71ce"]},"definition":{"lines":[806,806],"byte_range":[118241,118928],"five":[687,1,0,0,"724080046165"]},"view":"V0","direction":["header","usable"],"required":["E02","usable_first","usable_last","usable.order"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"usable_first","type":"int","value":34},{"key":"usable_last","type":"int","value":254},{"key":"usable.order","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[34,254]},"output_range":[139395,139403],"events":[{"endpoint":"usable","type":"list","value":[34,254],"units":["logical LBA","logical LBA"]}],"payload_short12":"47fe461a97bb","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E04": {"key":["cells","C10","E04","output"],"cell":{"lines":[900,900],"byte_range":[207938,209831],"five":[1893,1,0,0,"993b8b0e4506"]},"definition":{"lines":[769,769],"byte_range":[25104,25662],"five":[558,1,0,0,"f5cf0ce332a5"]},"view":"V0","direction":["header","table"],"required":["E02","T","N","W"],"visited_types":["list","int","int","null"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"T","type":"int","value":2},{"key":"N","type":"int","value":7}],"has_unvisited":[],"first_stop":{"step":"W","order":4,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":false},"typed_output":{"type":"null","value":null},"output_range":[209813,209817],"events":[],"payload_short12":"1231e6717edb","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E04": {"key":["E04","case_C10","output"],"cell":{"lines":[835,835],"byte_range":[176716,178949],"five":[2233,1,0,0,"2e1191c33f21"]},"definition":{"lines":[825,825],"byte_range":[156504,157198],"five":[694,1,0,0,"04808c71cd40"]},"view":"V0","direction":["header","table"],"required":["E02","T","N","W"],"visited_types":["list","int","int","null"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"T","type":"int","value":2},{"key":"N","type":"int","value":7}],"has_unvisited":[],"first_stop":{"step":"W","order":4,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":false},"typed_output":{"type":"null","value":null},"output_range":[178927,178931],"events":[],"payload_short12":"1f5666e21cae","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E05": {"key":["cells","C10","E05","output"],"cell":{"lines":[901,901],"byte_range":[209831,211631],"five":[1800,1,0,0,"f921b9a95579"]},"definition":{"lines":[770,770],"byte_range":[25662,26335],"five":[673,1,0,0,"10e3c70b74f6"]},"view":"V0","direction":["table","array"],"required":["E04","W.supported","array.span","K","array.capacity","array.covered_blocks"],"visited_types":["null"],"actual_get":[],"has_unvisited":["W.supported","array.span","K","array.capacity","array.covered_blocks"],"first_stop":{"step":"E04","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[211613,211617],"events":[],"payload_short12":"3ebda6e09773","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E05": {"key":["E05","case_C10","output"],"cell":{"lines":[854,854],"byte_range":[216870,219008],"five":[2138,1,0,0,"a49d72abe3e4"]},"definition":{"lines":[844,844],"byte_range":[196912,197720],"five":[808,1,0,0,"933aec3eadbd"]},"view":"V0","direction":["table","array"],"required":["E04","W.supported","array.span","K","array.capacity","array.covered_blocks"],"visited_types":["null"],"actual_get":[],"has_unvisited":["W.supported","array.span","K","array.capacity","array.covered_blocks"],"first_stop":{"step":"E04","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[218986,218990],"events":[],"payload_short12":"0998b766bde4","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E06": {"key":["cells","C10","E06","output"],"cell":{"lines":[902,902],"byte_range":[211631,213651],"five":[2020,1,0,0,"4a3e60200450"]},"definition":{"lines":[771,771],"byte_range":[26335,27009],"five":[674,1,0,0,"b855cd1b2784"]},"view":"V0","direction":["table","number"],"required":["E04","j","slot.range","F","F.positive","number.limit","number.result"],"visited_types":["null"],"actual_get":[],"has_unvisited":["j","slot.range","F","F.positive","number.limit","number.result"],"first_stop":{"step":"E04","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[213633,213637],"events":[],"payload_short12":"552e4c334295","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E06": {"key":["E06","case_C10","output"],"cell":{"lines":[873,873],"byte_range":[257275,259683],"five":[2408,1,0,0,"274459f4e39b"]},"definition":{"lines":[863,863],"byte_range":[236142,236958],"five":[816,1,0,0,"4ec7fc7f8279"]},"view":"V0","direction":["table","number"],"required":["E04","j","slot.range","F","F.positive","number.limit","number.result"],"visited_types":["null"],"actual_get":[],"has_unvisited":["j","slot.range","F","F.positive","number.limit","number.result"],"first_stop":{"step":"E04","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[259661,259665],"events":[],"payload_short12":"eb3a91710f36","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E07": {"key":["cells","C10","E07","output"],"cell":{"lines":[903,903],"byte_range":[213651,215067],"five":[1416,1,0,0,"50e6642b15bc"]},"definition":{"lines":[772,772],"byte_range":[27009,27649],"five":[640,1,0,0,"25479a29ac8b"]},"view":"V0","direction":["array","entry"],"required":["E05","E06","entry.address","entry.contained"],"visited_types":["null"],"actual_get":[],"has_unvisited":["E06","entry.address","entry.contained"],"first_stop":{"step":"E05","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[215049,215053],"events":[],"payload_short12":"5c2be2de55e3","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E07": {"key":["E07","case_C10","output"],"cell":{"lines":[892,892],"byte_range":[292713,294404],"five":[1691,1,0,0,"fecc349277ec"]},"definition":{"lines":[882,882],"byte_range":[277340,278116],"five":[776,1,0,0,"5446e6adeef1"]},"view":"V0","direction":["array","entry"],"required":["E05","E06","entry.address","entry.contained"],"visited_types":["null"],"actual_get":[],"has_unvisited":["E06","entry.address","entry.contained"],"first_stop":{"step":"E05","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[294382,294386],"events":[],"payload_short12":"a2b9e9131245","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E08": {"key":["cells","C10","E08","output"],"cell":{"lines":[904,904],"byte_range":[215067,215886],"five":[819,1,0,0,"ceabf6ef7390"]},"definition":{"lines":[773,773],"byte_range":[27649,28057],"five":[408,1,0,0,"0c8e9a08470d"]},"view":"V0","direction":["entry","start"],"required":["E07","X"],"visited_types":["null"],"actual_get":[],"has_unvisited":["X"],"first_stop":{"step":"E07","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[215868,215872],"events":[],"payload_short12":"ff975e796826","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E08": {"key":["E08","case_C10","output"],"cell":{"lines":[911,911],"byte_range":[317783,318770],"five":[987,1,0,0,"2050a7dabbc1"]},"definition":{"lines":[901,901],"byte_range":[307505,308014],"five":[509,1,0,0,"df1e594e11bc"]},"view":"V0","direction":["entry","start"],"required":["E07","X"],"visited_types":["null"],"actual_get":[],"has_unvisited":["X"],"first_stop":{"step":"E07","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[318748,318752],"events":[],"payload_short12":"d65c3a2c0439","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E09": {"key":["cells","C10","E09","output"],"cell":{"lines":[905,905],"byte_range":[215886,216704],"five":[818,1,0,0,"51e91ebb1fe0"]},"definition":{"lines":[774,774],"byte_range":[28057,28464],"five":[407,1,0,0,"4b2bae7272eb"]},"view":"V0","direction":["entry","last"],"required":["E07","Y"],"visited_types":["null"],"actual_get":[],"has_unvisited":["Y"],"first_stop":{"step":"E07","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[216686,216690],"events":[],"payload_short12":"577701473f6f","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E09": {"key":["E09","case_C10","output"],"cell":{"lines":[930,930],"byte_range":[338150,339136],"five":[986,1,0,0,"a5dd8ef83c2f"]},"definition":{"lines":[920,920],"byte_range":[327888,328395],"five":[507,1,0,0,"d0b355b2c180"]},"view":"V0","direction":["entry","last"],"required":["E07","Y"],"visited_types":["null"],"actual_get":[],"has_unvisited":["Y"],"first_stop":{"step":"E07","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[339114,339118],"events":[],"payload_short12":"620df400f178","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E10": {"key":["cells","C10","E10","output"],"cell":{"lines":[906,906],"byte_range":[216704,218094],"five":[1390,1,0,0,"aec79ffebe51"]},"definition":{"lines":[775,775],"byte_range":[28464,29053],"five":[589,1,0,0,"454e94c242c2"]},"view":"V0","direction":["last","length"],"required":["E08","E09","ends.order","length.count"],"visited_types":["null"],"actual_get":[],"has_unvisited":["E09","ends.order","length.count"],"first_stop":{"step":"E08","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[218076,218080],"events":[],"payload_short12":"2f9f52065215","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E10": {"key":["E10","case_C10","output"],"cell":{"lines":[949,949],"byte_range":[362862,364523],"five":[1661,1,0,0,"11874f364ad7"]},"definition":{"lines":[939,939],"byte_range":[348293,349010],"five":[717,1,0,0,"e40e5f6c6a19"]},"view":"V0","direction":["last","length"],"required":["E08","E09","ends.order","length.count"],"visited_types":["null"],"actual_get":[],"has_unvisited":["E09","ends.order","length.count"],"first_stop":{"step":"E08","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[364501,364505],"events":[],"payload_short12":"398173e1357f","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E11": {"key":["cells","C10","E11","output"],"cell":{"lines":[907,907],"byte_range":[218094,220083],"five":[1989,1,0,0,"854bffd01355"]},"definition":{"lines":[776,776],"byte_range":[29053,29879],"five":[826,1,0,0,"a5e54bdd4b78"]},"view":"V0","direction":["usable","inside"],"required":["E03","E10","E08","E09","first.inside","last.inside"],"visited_types":["list","null"],"actual_get":[{"key":"E03","type":"list","value":[34,254]}],"has_unvisited":["E08","E09","first.inside","last.inside"],"first_stop":{"step":"E10","order":2,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[220065,220069],"events":[],"payload_short12":"55fe7a279728","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E11": {"key":["E11","case_C10","output"],"cell":{"lines":[968,968],"byte_range":[398116,400492],"five":[2376,1,0,0,"7a6eb8210f02"]},"definition":{"lines":[958,958],"byte_range":[377152,378152],"five":[1000,1,0,0,"6c87f57ec00a"]},"view":"V0","direction":["usable","inside"],"required":["E03","E10","E08","E09","first.inside","last.inside"],"visited_types":["list","null"],"actual_get":[{"key":"E03","type":"list","value":[34,254]}],"has_unvisited":["E08","E09","first.inside","last.inside"],"first_stop":{"step":"E10","order":2,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[400470,400474],"events":[],"payload_short12":"c558aa24ee17","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C10/E12": {"key":["cells","C10","E12","output"],"cell":{"lines":[908,908],"byte_range":[220083,222133],"five":[2050,1,0,0,"2d624804b6b8"]},"definition":{"lines":[777,777],"byte_range":[29879,30791],"five":[912,1,0,0,"0e59881dbf61"]},"view":"V0","direction":["inside","sectors"],"required":["E11","inside.true","E07","E08","E10","sectors.convert"],"visited_types":["null"],"actual_get":[],"has_unvisited":["inside.true","E07","E08","E10","sectors.convert"],"first_stop":{"step":"E11","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[222115,222119],"events":[],"payload_short12":"6f7a8098a1ee","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C10/E12": {"key":["E12","case_C10","output"],"cell":{"lines":[987,987],"byte_range":[440637,443086],"five":[2449,1,0,0,"3396940c2401"]},"definition":{"lines":[977,977],"byte_range":[418823,419918],"five":[1095,1,0,0,"fd8e25d820d5"]},"view":"V0","direction":["inside","sectors"],"required":["E11","inside.true","E07","E08","E10","sectors.convert"],"visited_types":["null"],"actual_get":[],"has_unvisited":["inside.true","E07","E08","E10","sectors.convert"],"first_stop":{"step":"E11","order":1,"origin":{"edge":"E04","step":"W","view":"V0","first_missing":599,"interval":[596,600],"width":4,"reason":"TRUNCATED_SCALAR"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[443064,443068],"events":[],"payload_short12":"03fe50cea9b1","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E01": {"key":["cells","C18","E01","output"],"cell":{"lines":[1001,1001],"byte_range":[358711,360140],"five":[1429,1,0,0,"12be11fa4664"]},"definition":{"lines":[766,766],"byte_range":[23482,23913],"five":[431,1,0,0,"a000636c7594"]},"view":"V1","direction":["view","signature"],"required":["V","B","B.supported","S"],"visited_types":["str","int","bool","int"],"actual_get":[{"key":"V","type":"str","value":"V1"},{"key":"B","type":"int","value":512},{"key":"B.supported","type":"bool","value":true},{"key":"S","type":"int","value":6075990659671082565}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":6075990659671082565},"output_range":[360019,360038],"events":[{"endpoint":"signature","type":"int","value":6075990659671082565,"units":"ordinary u64"}],"payload_short12":"f330d2b2361c","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E01": {"key":["E01","case_C18","output"],"cell":{"lines":[786,786],"byte_range":[70740,72431],"five":[1691,1,0,0,"55b0fac79e97"]},"definition":{"lines":[768,768],"byte_range":[41548,42086],"five":[538,1,0,0,"5c9d87c4d5a4"]},"view":"V1","direction":["view","signature"],"required":["V","B","B.supported","S"],"visited_types":["str","int","bool","int"],"actual_get":[{"key":"V","type":"str","value":"V1"},{"key":"B","type":"int","value":512},{"key":"B.supported","type":"bool","value":true},{"key":"S","type":"int","value":6075990659671082565}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":6075990659671082565},"output_range":[72291,72310],"events":[{"endpoint":"signature","type":"int","value":6075990659671082565,"units":"ordinary u64"}],"payload_short12":"f330d2b2361c","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E02": {"key":["cells","C18","E02","output"],"cell":{"lines":[1002,1002],"byte_range":[360140,362278],"five":[2138,1,0,0,"6187758b58b2"]},"definition":{"lines":[767,767],"byte_range":[23913,24544],"five":[631,1,0,0,"53428bddbff8"]},"view":"V1","direction":["signature","header"],"required":["E01","S.magic","R","R.expected","h","h.range"],"visited_types":["int","bool","int","bool","int","bool"],"actual_get":[{"key":"E01","type":"int","value":6075990659671082565},{"key":"S.magic","type":"bool","value":true},{"key":"R","type":"int","value":65536},{"key":"R.expected","type":"bool","value":true},{"key":"h","type":"int","value":92},{"key":"h.range","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,512,92]},"output_range":[362165,362177],"events":[{"endpoint":"header","type":"list","value":[512,512,92],"units":["byte","byte","byte"]}],"payload_short12":"d679f0952714","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E02": {"key":["E02","case_C18","output"],"cell":{"lines":[805,805],"byte_range":[115718,118241],"five":[2523,1,0,0,"24d0fddc5dd1"]},"definition":{"lines":[787,787],"byte_range":[72431,73210],"five":[779,1,0,0,"5f451b177db5"]},"view":"V1","direction":["signature","header"],"required":["E01","S.magic","R","R.expected","h","h.range"],"visited_types":["int","bool","int","bool","int","bool"],"actual_get":[{"key":"E01","type":"int","value":6075990659671082565},{"key":"S.magic","type":"bool","value":true},{"key":"R","type":"int","value":65536},{"key":"R.expected","type":"bool","value":true},{"key":"h","type":"int","value":92},{"key":"h.range","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,512,92]},"output_range":[118105,118117],"events":[{"endpoint":"header","type":"list","value":[512,512,92],"units":["byte","byte","byte"]}],"payload_short12":"c04dab91ed72","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E03": {"key":["cells","C18","E03","output"],"cell":{"lines":[1003,1003],"byte_range":[362278,364088],"five":[1810,1,0,0,"4fa5e4cd7a6e"]},"definition":{"lines":[768,768],"byte_range":[24544,25104],"five":[560,1,0,0,"e5fea44e55b6"]},"view":"V1","direction":["header","usable"],"required":["E02","usable_first","usable_last","usable.order"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"usable_first","type":"int","value":34},{"key":"usable_last","type":"int","value":254},{"key":"usable.order","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[34,254]},"output_range":[363976,363984],"events":[{"endpoint":"usable","type":"list","value":[34,254],"units":["logical LBA","logical LBA"]}],"payload_short12":"9ac693681862","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E03": {"key":["E03","case_C18","output"],"cell":{"lines":[824,824],"byte_range":[154391,156504],"five":[2113,1,0,0,"cbfd6bfd83d0"]},"definition":{"lines":[806,806],"byte_range":[118241,118928],"five":[687,1,0,0,"724080046165"]},"view":"V1","direction":["header","usable"],"required":["E02","usable_first","usable_last","usable.order"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"usable_first","type":"int","value":34},{"key":"usable_last","type":"int","value":254},{"key":"usable.order","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[34,254]},"output_range":[156371,156379],"events":[{"endpoint":"usable","type":"list","value":[34,254],"units":["logical LBA","logical LBA"]}],"payload_short12":"e8108ab136f4","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E04": {"key":["cells","C18","E04","output"],"cell":{"lines":[1004,1004],"byte_range":[364088,365994],"five":[1906,1,0,0,"c8c6ea98ef7a"]},"definition":{"lines":[769,769],"byte_range":[25104,25662],"five":[558,1,0,0,"f5cf0ce332a5"]},"view":"V1","direction":["header","table"],"required":["E02","T","N","W"],"visited_types":["list","int","int","int"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"T","type":"int","value":2},{"key":"N","type":"int","value":7},{"key":"W","type":"int","value":128}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,2,7,128]},"output_range":[365859,365872],"events":[{"endpoint":"table","type":"list","value":[512,2,7,128],"units":["byte","logical LBA","entry count","byte"]}],"payload_short12":"a4c41d07b66e","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E04": {"key":["E04","case_C18","output"],"cell":{"lines":[843,843],"byte_range":[194665,196912],"five":[2247,1,0,0,"4e2bd0f7c0d5"]},"definition":{"lines":[825,825],"byte_range":[156504,157198],"five":[694,1,0,0,"04808c71cd40"]},"view":"V1","direction":["header","table"],"required":["E02","T","N","W"],"visited_types":["list","int","int","int"],"actual_get":[{"key":"E02","type":"list","value":[512,512,92]},{"key":"T","type":"int","value":2},{"key":"N","type":"int","value":7},{"key":"W","type":"int","value":128}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,2,7,128]},"output_range":[196752,196765],"events":[{"endpoint":"table","type":"list","value":[512,2,7,128],"units":["byte","logical LBA","entry count","byte"]}],"payload_short12":"2da7261a1b8b","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E05": {"key":["cells","C18","E05","output"],"cell":{"lines":[1005,1005],"byte_range":[365994,367807],"five":[1813,1,0,0,"4bfed4064b69"]},"definition":{"lines":[770,770],"byte_range":[25662,26335],"five":[673,1,0,0,"10e3c70b74f6"]},"view":"V1","direction":["table","array"],"required":["E04","W.supported","array.span","K","array.capacity","array.covered_blocks"],"visited_types":["list","bool","list","int","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[512,2,7,128]},{"key":"W.supported","type":"bool","value":true},{"key":"array.span","type":"list","value":[1024,896,1920]},{"key":"K","type":"int","value":256},{"key":"array.capacity","type":"bool","value":true},{"key":"array.covered_blocks","type":"int","value":2}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,128,1024,1920,2]},"output_range":[367624,367645],"events":[{"endpoint":"array","type":"list","value":[512,128,1024,1920,2],"units":["byte","byte","byte offset","exclusive byte offset","logical block count"]}],"payload_short12":"e65822e7e486","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E05": {"key":["E05","case_C18","output"],"cell":{"lines":[862,862],"byte_range":[234006,236142],"five":[2136,1,0,0,"d8aff79bbde1"]},"definition":{"lines":[844,844],"byte_range":[196912,197720],"five":[808,1,0,0,"933aec3eadbd"]},"view":"V1","direction":["table","array"],"required":["E04","W.supported","array.span","K","array.capacity","array.covered_blocks"],"visited_types":["list","bool","list","int","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[512,2,7,128]},{"key":"W.supported","type":"bool","value":true},{"key":"array.span","type":"list","value":[1024,896,1920]},{"key":"K","type":"int","value":256},{"key":"array.capacity","type":"bool","value":true},{"key":"array.covered_blocks","type":"int","value":2}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,128,1024,1920,2]},"output_range":[235932,235953],"events":[{"endpoint":"array","type":"list","value":[512,128,1024,1920,2],"units":["byte","byte","byte offset","exclusive byte offset","logical block count"]}],"payload_short12":"8d8a71ec7ceb","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E06": {"key":["cells","C18","E06","output"],"cell":{"lines":[1006,1006],"byte_range":[367807,369652],"five":[1845,1,0,0,"b4d3eae93146"]},"definition":{"lines":[771,771],"byte_range":[26335,27009],"five":[674,1,0,0,"b855cd1b2784"]},"view":"V1","direction":["table","number"],"required":["E04","j","slot.range","F","F.positive","number.limit","number.result"],"visited_types":["list","int","bool","int","bool","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[512,2,7,128]},{"key":"j","type":"int","value":2},{"key":"slot.range","type":"bool","value":true},{"key":"F","type":"int","value":256},{"key":"F.positive","type":"bool","value":true},{"key":"number.limit","type":"bool","value":true},{"key":"number.result","type":"int","value":3}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":3},"output_range":[369556,369557],"events":[{"endpoint":"number","type":"int","value":3,"units":"one-based partition number"}],"payload_short12":"71a60632dc66","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E06": {"key":["E06","case_C18","output"],"cell":{"lines":[881,881],"byte_range":[275132,277340],"five":[2208,1,0,0,"6ecff0c5d367"]},"definition":{"lines":[863,863],"byte_range":[236142,236958],"five":[816,1,0,0,"4ec7fc7f8279"]},"view":"V1","direction":["table","number"],"required":["E04","j","slot.range","F","F.positive","number.limit","number.result"],"visited_types":["list","int","bool","int","bool","bool","int"],"actual_get":[{"key":"E04","type":"list","value":[512,2,7,128]},{"key":"j","type":"int","value":2},{"key":"slot.range","type":"bool","value":true},{"key":"F","type":"int","value":256},{"key":"F.positive","type":"bool","value":true},{"key":"number.limit","type":"bool","value":true},{"key":"number.result","type":"int","value":3}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":3},"output_range":[277225,277226],"events":[{"endpoint":"number","type":"int","value":3,"units":"one-based partition number"}],"payload_short12":"d95c20699906","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E07": {"key":["cells","C18","E07","output"],"cell":{"lines":[1007,1007],"byte_range":[369652,371034],"five":[1382,1,0,0,"109d39cbac64"]},"definition":{"lines":[772,772],"byte_range":[27009,27649],"five":[640,1,0,0,"25479a29ac8b"]},"view":"V1","direction":["array","entry"],"required":["E05","E06","entry.address","entry.contained"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E05","type":"list","value":[512,128,1024,1920,2]},{"key":"E06","type":"int","value":3},{"key":"entry.address","type":"int","value":1280},{"key":"entry.contained","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,3,1280]},"output_range":[370893,370905],"events":[{"endpoint":"entry","type":"list","value":[512,3,1280],"units":["byte","one-based partition number","byte offset"]}],"payload_short12":"7be7eb989ec3","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E07": {"key":["E07","case_C18","output"],"cell":{"lines":[900,900],"byte_range":[305865,307505],"five":[1640,1,0,0,"e0547b508eef"]},"definition":{"lines":[882,882],"byte_range":[277340,278116],"five":[776,1,0,0,"5446e6adeef1"]},"view":"V1","direction":["array","entry"],"required":["E05","E06","entry.address","entry.contained"],"visited_types":["list","int","int","bool"],"actual_get":[{"key":"E05","type":"list","value":[512,128,1024,1920,2]},{"key":"E06","type":"int","value":3},{"key":"entry.address","type":"int","value":1280},{"key":"entry.contained","type":"bool","value":true}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"list","value":[512,3,1280]},"output_range":[307341,307353],"events":[{"endpoint":"entry","type":"list","value":[512,3,1280],"units":["byte","one-based partition number","byte offset"]}],"payload_short12":"1fc0c2809db5","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E08": {"key":["cells","C18","E08","output"],"cell":{"lines":[1008,1008],"byte_range":[371034,372048],"five":[1014,1,0,0,"a14689c1cd9c"]},"definition":{"lines":[773,773],"byte_range":[27649,28057],"five":[408,1,0,0,"0c8e9a08470d"]},"view":"V1","direction":["entry","start"],"required":["E07","X"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[512,3,1280]},{"key":"X","type":"int","value":71}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":71},"output_range":[371966,371968],"events":[{"endpoint":"start","type":"int","value":71,"units":"logical LBA"}],"payload_short12":"c5826f91b9b5","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E08": {"key":["E08","case_C18","output"],"cell":{"lines":[919,919],"byte_range":[326687,327888],"five":[1201,1,0,0,"772be07bc811"]},"definition":{"lines":[901,901],"byte_range":[307505,308014],"five":[509,1,0,0,"df1e594e11bc"]},"view":"V1","direction":["entry","start"],"required":["E07","X"],"visited_types":["list","int"],"actual_get":[{"key":"E07","type":"list","value":[512,3,1280]},{"key":"X","type":"int","value":71}],"has_unvisited":[],"first_stop":null,"typed_output":{"type":"int","value":71},"output_range":[327787,327789],"events":[{"endpoint":"start","type":"int","value":71,"units":"logical LBA"}],"payload_short12":"b9ea443a0860","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E09": {"key":["cells","C18","E09","output"],"cell":{"lines":[1009,1009],"byte_range":[372048,373056],"five":[1008,1,0,0,"252e984cf3e0"]},"definition":{"lines":[774,774],"byte_range":[28057,28464],"five":[407,1,0,0,"4b2bae7272eb"]},"view":"V1","direction":["entry","last"],"required":["E07","Y"],"visited_types":["list","null"],"actual_get":[{"key":"E07","type":"list","value":[512,3,1280]}],"has_unvisited":[],"first_stop":{"step":"Y","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":false},"typed_output":{"type":"null","value":null},"output_range":[373038,373042],"events":[],"payload_short12":"971e5cb87f30","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E09": {"key":["E09","case_C18","output"],"cell":{"lines":[938,938],"byte_range":[347092,348293],"five":[1201,1,0,0,"b08aeafc4074"]},"definition":{"lines":[920,920],"byte_range":[327888,328395],"five":[507,1,0,0,"d0b355b2c180"]},"view":"V1","direction":["entry","last"],"required":["E07","Y"],"visited_types":["list","null"],"actual_get":[{"key":"E07","type":"list","value":[512,3,1280]}],"has_unvisited":[],"first_stop":{"step":"Y","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":false},"typed_output":{"type":"null","value":null},"output_range":[348270,348274],"events":[],"payload_short12":"69ff34b4446b","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E10": {"key":["cells","C18","E10","output"],"cell":{"lines":[1010,1010],"byte_range":[373056,374417],"five":[1361,1,0,0,"20950f611126"]},"definition":{"lines":[775,775],"byte_range":[28464,29053],"five":[589,1,0,0,"454e94c242c2"]},"view":"V1","direction":["last","length"],"required":["E08","E09","ends.order","length.count"],"visited_types":["int","null"],"actual_get":[{"key":"E08","type":"int","value":71}],"has_unvisited":["ends.order","length.count"],"first_stop":{"step":"E09","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[374399,374403],"events":[],"payload_short12":"7d80ac62c2e8","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E10": {"key":["E10","case_C18","output"],"cell":{"lines":[957,957],"byte_range":[375527,377152],"five":[1625,1,0,0,"643ea78bf45c"]},"definition":{"lines":[939,939],"byte_range":[348293,349010],"five":[717,1,0,0,"e40e5f6c6a19"]},"view":"V1","direction":["last","length"],"required":["E08","E09","ends.order","length.count"],"visited_types":["int","null"],"actual_get":[{"key":"E08","type":"int","value":71}],"has_unvisited":["ends.order","length.count"],"first_stop":{"step":"E09","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[377129,377133],"events":[],"payload_short12":"86e93853dcaa","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E11": {"key":["cells","C18","E11","output"],"cell":{"lines":[1011,1011],"byte_range":[374417,376451],"five":[2034,1,0,0,"42e4d77ef959"]},"definition":{"lines":[776,776],"byte_range":[29053,29879],"five":[826,1,0,0,"a5e54bdd4b78"]},"view":"V1","direction":["usable","inside"],"required":["E03","E10","E08","E09","first.inside","last.inside"],"visited_types":["list","null"],"actual_get":[{"key":"E03","type":"list","value":[34,254]}],"has_unvisited":["E08","E09","first.inside","last.inside"],"first_stop":{"step":"E10","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[376433,376437],"events":[],"payload_short12":"96e682ee5f0a","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E11": {"key":["E11","case_C18","output"],"cell":{"lines":[976,976],"byte_range":[416401,418823],"five":[2422,1,0,0,"5c64338560a5"]},"definition":{"lines":[958,958],"byte_range":[377152,378152],"five":[1000,1,0,0,"6c87f57ec00a"]},"view":"V1","direction":["usable","inside"],"required":["E03","E10","E08","E09","first.inside","last.inside"],"visited_types":["list","null"],"actual_get":[{"key":"E03","type":"list","value":[34,254]}],"has_unvisited":["E08","E09","first.inside","last.inside"],"first_stop":{"step":"E10","order":2,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[418800,418804],"events":[],"payload_short12":"8e5335656f42","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "A/C18/E12": {"key":["cells","C18","E12","output"],"cell":{"lines":[1012,1012],"byte_range":[376451,378555],"five":[2104,1,0,0,"115b13f22ec5"]},"definition":{"lines":[777,777],"byte_range":[29879,30791],"five":[912,1,0,0,"0e59881dbf61"]},"view":"V1","direction":["inside","sectors"],"required":["E11","inside.true","E07","E08","E10","sectors.convert"],"visited_types":["null"],"actual_get":[],"has_unvisited":["inside.true","E07","E08","E10","sectors.convert"],"first_stop":{"step":"E11","order":1,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[378537,378541],"events":[],"payload_short12":"472a62a9cb4f","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
  "B/C18/E12": {"key":["E12","case_C18","output"],"cell":{"lines":[995,995],"byte_range":[460045,462549],"five":[2504,1,0,0,"89cb66d64188"]},"definition":{"lines":[977,977],"byte_range":[418823,419918],"five":[1095,1,0,0,"fd8e25d820d5"]},"view":"V1","direction":["inside","sectors"],"required":["E11","inside.true","E07","E08","E10","sectors.convert"],"visited_types":["null"],"actual_get":[],"has_unvisited":["inside.true","E07","E08","E10","sectors.convert"],"first_stop":{"step":"E11","order":1,"origin":{"edge":"E09","step":"Y","view":"V1","first_missing":1320,"interval":[1320,1328],"width":8,"reason":"SCALAR_WITNESS_MISSING"},"inherited":true},"typed_output":{"type":"null","value":null},"output_range":[462526,462530],"events":[],"payload_short12":"cc49f7dad7fc","positions":"访问坐标、可见原字和依赖值按 key 回两图原格"}
~~~

具名签署 `{"followup_id":"CORE-KERNEL-GPT-ENTRY-EXTENTS-251","record":"gpt_entry_extent_analysis","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-111","signed_at":"2026-12-29T08:40:39.178365+08:00","native_task_id":"01a2bf28-bd26-7de2-a86e-649e68273210","turn_id":"01a2bf28-c8af-7863-8c09-f54f07576d11","p13_native_ordinal":702}`
