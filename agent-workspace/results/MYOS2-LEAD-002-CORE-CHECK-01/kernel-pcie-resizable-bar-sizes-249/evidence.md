---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249
batch: 249
record_type: pcie_resizable_bar_evidence
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-28'
date_timezone: Asia/Shanghai
phase: 2
status: final
evidence_class: 固定源码原字、题给普通值与具名原件
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
publish_release_short12: 22ba66977526
exec_base_short12: 773ea4f31cef
read_channel: mixed
read_channel_detail: 实际使用本机固定 Git 对象与获准的冻结原件
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/pci.h
- mykernel/include/linux/device/pci.h
- facts-and-boundaries.yaml
- kernel-pcie-resizable-bar-sizes-paths.dot
- deferred-findings.yaml
- kernel-pcie-resizable-bar-sizes.md
- mykernel/drivers/pci/probe.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md
- agent-workspace/lead/MYOS2-LEAD-002/317-kernel-fat-directory-time-fields-contract.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat-directory-time-fields247-reviewed-pcie-virtual-channel-resources248.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/kernel-pcie-virtual-channel-resources.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
open_questions:
- R247-01 和 D00-247 各待独立签断。
- 实际构建、同一功能、配置原字、请求处理和 BAR 采用依授权原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
author_task_id: 01a2b86e-3da8-7441-830b-24441adb3fbe
turn_id: 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-28T01:20:01.588543+08:00'
P13:
  native: &id001
    ordinal: 597
    physical: 598
    utc: '2026-12-27T17:19:59.377Z'
    sha256_short12: 803c7fa2a306
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 423182
  - 417652
  - 0
  - 3821
  - 697
  - 427003
  total:
  - 26031089
  - 25606492
  - 0
  - 59812
  - 10896
  - 26090901
  peak_input: 423182
  peak_native: *id001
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
author_delivery: AUTHOR_CANDIDATE
actual_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
write_retry_log: not_needed
sole_publisher: MYOS2-A-X18
graph_inputs:
  A:
    name: facts-and-boundaries.yaml
    edition:
      blob: d4a0faf71714
      five:
      - 282372
      - 1400
      - 0
      - 0
      - 34642ebe16b4
      last:
        lines:
        - 1400
        - 1400
        five:
        - 628
        - 1
        - 0
        - 0
        - 7c2afd201cf2
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    sign_at: '2026-12-28T01:04:59.561957+08:00'
    item_path: /edge_definitions
    edge_definitions:
      E01:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      E02:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      E03:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      E04:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      E05:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      E06:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      E07:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      E08:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      E09:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      E10:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      E11:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      E12:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
    cell_collection:
      full:
      - 216
      - 158
      - 58
      - 158
      sample:
      - 48
      - 38
      - 10
      - 38
      cases:
        C01:
        - 12
        - 12
        - 0
        - 12
        C02:
        - 12
        - 12
        - 0
        - 12
        C03:
        - 12
        - 12
        - 0
        - 12
        C04:
        - 12
        - 12
        - 0
        - 12
        C05:
        - 12
        - 12
        - 0
        - 12
        C06:
        - 12
        - 12
        - 0
        - 12
        C07:
        - 12
        - 10
        - 2
        - 10
        C08:
        - 12
        - 10
        - 2
        - 10
        C09:
        - 12
        - 10
        - 2
        - 10
        C10:
        - 12
        - 6
        - 6
        - 6
        C11:
        - 12
        - 4
        - 8
        - 4
        C12:
        - 12
        - 3
        - 9
        - 3
        C13:
        - 12
        - 2
        - 10
        - 2
        C14:
        - 12
        - 9
        - 3
        - 9
        C15:
        - 12
        - 9
        - 3
        - 9
        C16:
        - 12
        - 6
        - 6
        - 6
        C17:
        - 12
        - 9
        - 3
        - 9
        C18:
        - 12
        - 8
        - 4
        - 8
      edges:
        E01:
        - 18
        - 17
        - 1
        - 17
        E02:
        - 18
        - 16
        - 2
        - 16
        E03:
        - 18
        - 14
        - 4
        - 14
        E04:
        - 18
        - 13
        - 5
        - 13
        E05:
        - 18
        - 13
        - 5
        - 13
        E06:
        - 18
        - 12
        - 6
        - 12
        E07:
        - 18
        - 16
        - 2
        - 16
        E08:
        - 18
        - 12
        - 6
        - 12
        E09:
        - 18
        - 11
        - 7
        - 11
        E10:
        - 18
        - 17
        - 1
        - 17
        E11:
        - 18
        - 9
        - 9
        - 9
        E12:
        - 18
        - 8
        - 10
        - 8
    sample:
      C02:
        E01:
          lines:
          - 1180
          - 1180
          five:
          - 1766
          - 1
          - 0
          - 0
          - 8824ba716fdd
        E02:
          lines:
          - 1181
          - 1181
          five:
          - 926
          - 1
          - 0
          - 0
          - 7fb4260340a4
        E03:
          lines:
          - 1182
          - 1182
          five:
          - 1948
          - 1
          - 0
          - 0
          - 9706dce17557
        E04:
          lines:
          - 1183
          - 1183
          five:
          - 1970
          - 1
          - 0
          - 0
          - 984ab2d8b311
        E05:
          lines:
          - 1184
          - 1184
          five:
          - 646
          - 1
          - 0
          - 0
          - e8f769d86459
        E06:
          lines:
          - 1185
          - 1185
          five:
          - 960
          - 1
          - 0
          - 0
          - 2b4d8a212381
        E07:
          lines:
          - 1186
          - 1186
          five:
          - 1002
          - 1
          - 0
          - 0
          - a38e916e78ae
        E08:
          lines:
          - 1187
          - 1187
          five:
          - 950
          - 1
          - 0
          - 0
          - b70f3d9ca9f7
        E09:
          lines:
          - 1188
          - 1188
          five:
          - 856
          - 1
          - 0
          - 0
          - 3c37b1c2a5bd
        E10:
          lines:
          - 1189
          - 1189
          five:
          - 1694
          - 1
          - 0
          - 0
          - 90e3a32bbdd8
        E11:
          lines:
          - 1190
          - 1190
          five:
          - 1265
          - 1
          - 0
          - 0
          - ddcc1dd7799b
        E12:
          lines:
          - 1191
          - 1191
          five:
          - 1885
          - 1
          - 0
          - 0
          - ff26a43628ec
      C04:
        E01:
          lines:
          - 1206
          - 1206
          five:
          - 1766
          - 1
          - 0
          - 0
          - 434d86db2a33
        E02:
          lines:
          - 1207
          - 1207
          five:
          - 926
          - 1
          - 0
          - 0
          - 5cd044584a16
        E03:
          lines:
          - 1208
          - 1208
          five:
          - 2072
          - 1
          - 0
          - 0
          - 0987d92d9260
        E04:
          lines:
          - 1209
          - 1209
          five:
          - 1978
          - 1
          - 0
          - 0
          - 544cf940c79b
        E05:
          lines:
          - 1210
          - 1210
          five:
          - 660
          - 1
          - 0
          - 0
          - 6b7939a8f20d
        E06:
          lines:
          - 1211
          - 1211
          five:
          - 1086
          - 1
          - 0
          - 0
          - 82cdf679df53
        E07:
          lines:
          - 1212
          - 1212
          five:
          - 1076
          - 1
          - 0
          - 0
          - 1756fba44d6c
        E08:
          lines:
          - 1213
          - 1213
          five:
          - 1100
          - 1
          - 0
          - 0
          - 4199ca0ed218
        E09:
          lines:
          - 1214
          - 1214
          five:
          - 884
          - 1
          - 0
          - 0
          - 298222a686f9
        E10:
          lines:
          - 1215
          - 1215
          five:
          - 1698
          - 1
          - 0
          - 0
          - a096c26a75d2
        E11:
          lines:
          - 1216
          - 1216
          five:
          - 1267
          - 1
          - 0
          - 0
          - b4a77e8f4dc1
        E12:
          lines:
          - 1217
          - 1217
          five:
          - 1897
          - 1
          - 0
          - 0
          - 000869e6165e
      C10:
        E01:
          lines:
          - 1284
          - 1284
          five:
          - 1766
          - 1
          - 0
          - 0
          - 8972133db017
        E02:
          lines:
          - 1285
          - 1285
          five:
          - 926
          - 1
          - 0
          - 0
          - 3b0d01786819
        E03:
          lines:
          - 1286
          - 1286
          five:
          - 1966
          - 1
          - 0
          - 0
          - 332891d0db1a
        E04:
          lines:
          - 1287
          - 1287
          five:
          - 1135
          - 1
          - 0
          - 0
          - d8a280f92559
        E05:
          lines:
          - 1288
          - 1288
          five:
          - 613
          - 1
          - 0
          - 0
          - d189a36c6322
        E06:
          lines:
          - 1289
          - 1289
          five:
          - 914
          - 1
          - 0
          - 0
          - cb485d7ccca4
        E07:
          lines:
          - 1290
          - 1290
          five:
          - 1038
          - 1
          - 0
          - 0
          - 9782ba8c6d16
        E08:
          lines:
          - 1291
          - 1291
          five:
          - 970
          - 1
          - 0
          - 0
          - 793e056608c4
        E09:
          lines:
          - 1292
          - 1292
          five:
          - 615
          - 1
          - 0
          - 0
          - c3048d1ff8e7
        E10:
          lines:
          - 1293
          - 1293
          five:
          - 1698
          - 1
          - 0
          - 0
          - a6c0bed001a3
        E11:
          lines:
          - 1294
          - 1294
          five:
          - 717
          - 1
          - 0
          - 0
          - 0cf628674070
        E12:
          lines:
          - 1295
          - 1295
          five:
          - 664
          - 1
          - 0
          - 0
          - 1959c363154d
      C18:
        E01:
          lines:
          - 1388
          - 1388
          five:
          - 1766
          - 1
          - 0
          - 0
          - a1a1661b6ca1
        E02:
          lines:
          - 1389
          - 1389
          five:
          - 926
          - 1
          - 0
          - 0
          - 503f3e1a566e
        E03:
          lines:
          - 1390
          - 1390
          five:
          - 2072
          - 1
          - 0
          - 0
          - 0dd139dd32c0
        E04:
          lines:
          - 1391
          - 1391
          five:
          - 1978
          - 1
          - 0
          - 0
          - 1eef6cdeb528
        E05:
          lines:
          - 1392
          - 1392
          five:
          - 666
          - 1
          - 0
          - 0
          - 666ec6600248
        E06:
          lines:
          - 1393
          - 1393
          five:
          - 1086
          - 1
          - 0
          - 0
          - 3e8299212341
        E07:
          lines:
          - 1394
          - 1394
          five:
          - 698
          - 1
          - 0
          - 0
          - b0237fea4349
        E08:
          lines:
          - 1395
          - 1395
          five:
          - 1017
          - 1
          - 0
          - 0
          - 34e2aa93b818
        E09:
          lines:
          - 1396
          - 1396
          five:
          - 846
          - 1
          - 0
          - 0
          - df26433f5d42
        E10:
          lines:
          - 1397
          - 1397
          five:
          - 1698
          - 1
          - 0
          - 0
          - 6d2d9acfb725
        E11:
          lines:
          - 1398
          - 1398
          five:
          - 1267
          - 1
          - 0
          - 0
          - 63f450727bef
        E12:
          lines:
          - 1399
          - 1399
          five:
          - 1721
          - 1
          - 0
          - 0
          - d8e27ee941dd
  B:
    name: kernel-pcie-resizable-bar-sizes-paths.dot
    edition:
      blob: 67d181cb39eb
      five:
      - 327774
      - 1384
      - 0
      - 0
      - 115d9f2d30f1
      last:
        lines:
        - 1384
        - 1384
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    sign_at: '2026-12-28T01:05:03.418728+08:00'
    item_path: DOT attributes
    edge_definitions:
      E01:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      E02:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      E03:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      E04:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      E05:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      E06:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      E07:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      E08:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      E09:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      E10:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      E11:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      E12:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
    cell_collection:
      full:
      - 216
      - 158
      - 58
      - 158
      sample:
      - 48
      - 38
      - 10
      - 38
      cases:
        C01:
        - 12
        - 12
        - 0
        - 12
        C02:
        - 12
        - 12
        - 0
        - 12
        C03:
        - 12
        - 12
        - 0
        - 12
        C04:
        - 12
        - 12
        - 0
        - 12
        C05:
        - 12
        - 12
        - 0
        - 12
        C06:
        - 12
        - 12
        - 0
        - 12
        C07:
        - 12
        - 10
        - 2
        - 10
        C08:
        - 12
        - 10
        - 2
        - 10
        C09:
        - 12
        - 10
        - 2
        - 10
        C10:
        - 12
        - 6
        - 6
        - 6
        C11:
        - 12
        - 4
        - 8
        - 4
        C12:
        - 12
        - 3
        - 9
        - 3
        C13:
        - 12
        - 2
        - 10
        - 2
        C14:
        - 12
        - 9
        - 3
        - 9
        C15:
        - 12
        - 9
        - 3
        - 9
        C16:
        - 12
        - 6
        - 6
        - 6
        C17:
        - 12
        - 9
        - 3
        - 9
        C18:
        - 12
        - 8
        - 4
        - 8
      edges:
        E01:
        - 18
        - 17
        - 1
        - 17
        E02:
        - 18
        - 16
        - 2
        - 16
        E03:
        - 18
        - 14
        - 4
        - 14
        E04:
        - 18
        - 13
        - 5
        - 13
        E05:
        - 18
        - 13
        - 5
        - 13
        E06:
        - 18
        - 12
        - 6
        - 12
        E07:
        - 18
        - 16
        - 2
        - 16
        E08:
        - 18
        - 12
        - 6
        - 12
        E09:
        - 18
        - 11
        - 7
        - 11
        E10:
        - 18
        - 17
        - 1
        - 17
        E11:
        - 18
        - 9
        - 9
        - 9
        E12:
        - 18
        - 8
        - 10
        - 8
    sample:
      C02:
        E01:
          lines:
          - 1157
          - 1157
          five:
          - 2031
          - 1
          - 0
          - 0
          - 07bc0dbc72a4
        E02:
          lines:
          - 1176
          - 1176
          five:
          - 1115
          - 1
          - 0
          - 0
          - c9a972dd331e
        E03:
          lines:
          - 1195
          - 1195
          five:
          - 2257
          - 1
          - 0
          - 0
          - 96c98713a3df
        E04:
          lines:
          - 1214
          - 1214
          five:
          - 2291
          - 1
          - 0
          - 0
          - e3a884d082a5
        E05:
          lines:
          - 1233
          - 1233
          five:
          - 773
          - 1
          - 0
          - 0
          - 8636455a061f
        E06:
          lines:
          - 1252
          - 1252
          five:
          - 1141
          - 1
          - 0
          - 0
          - b2edd7fcd2f1
        E07:
          lines:
          - 1271
          - 1271
          five:
          - 1183
          - 1
          - 0
          - 0
          - 476da25f101e
        E08:
          lines:
          - 1290
          - 1290
          five:
          - 1129
          - 1
          - 0
          - 0
          - c4cbbbe49210
        E09:
          lines:
          - 1309
          - 1309
          five:
          - 1033
          - 1
          - 0
          - 0
          - 49587e7c22b3
        E10:
          lines:
          - 1328
          - 1328
          five:
          - 1957
          - 1
          - 0
          - 0
          - e8fa0e4dab0a
        E11:
          lines:
          - 1347
          - 1347
          five:
          - 1526
          - 1
          - 0
          - 0
          - 5535326766b9
        E12:
          lines:
          - 1366
          - 1366
          five:
          - 2190
          - 1
          - 0
          - 0
          - 9ce081f4046e
      C04:
        E01:
          lines:
          - 1159
          - 1159
          five:
          - 2031
          - 1
          - 0
          - 0
          - e771d8bdf040
        E02:
          lines:
          - 1178
          - 1178
          five:
          - 1115
          - 1
          - 0
          - 0
          - b4e3bbc884f8
        E03:
          lines:
          - 1197
          - 1197
          five:
          - 2381
          - 1
          - 0
          - 0
          - cdc60e157118
        E04:
          lines:
          - 1216
          - 1216
          five:
          - 2299
          - 1
          - 0
          - 0
          - 5325fee376eb
        E05:
          lines:
          - 1235
          - 1235
          five:
          - 787
          - 1
          - 0
          - 0
          - 35527fdf854e
        E06:
          lines:
          - 1254
          - 1254
          five:
          - 1267
          - 1
          - 0
          - 0
          - 5e83ce25bb42
        E07:
          lines:
          - 1273
          - 1273
          five:
          - 1257
          - 1
          - 0
          - 0
          - 0039d14b08f0
        E08:
          lines:
          - 1292
          - 1292
          five:
          - 1279
          - 1
          - 0
          - 0
          - ab4dee6c00c9
        E09:
          lines:
          - 1311
          - 1311
          five:
          - 1061
          - 1
          - 0
          - 0
          - 431e25706a36
        E10:
          lines:
          - 1330
          - 1330
          five:
          - 1961
          - 1
          - 0
          - 0
          - 5ab0e1cf684e
        E11:
          lines:
          - 1349
          - 1349
          five:
          - 1528
          - 1
          - 0
          - 0
          - df632e144ac1
        E12:
          lines:
          - 1368
          - 1368
          five:
          - 2202
          - 1
          - 0
          - 0
          - b9dc583cd009
      C10:
        E01:
          lines:
          - 1165
          - 1165
          five:
          - 2031
          - 1
          - 0
          - 0
          - 08c559c7c99b
        E02:
          lines:
          - 1184
          - 1184
          five:
          - 1115
          - 1
          - 0
          - 0
          - 5e33159f619e
        E03:
          lines:
          - 1203
          - 1203
          five:
          - 2275
          - 1
          - 0
          - 0
          - a6ce197a4da7
        E04:
          lines:
          - 1222
          - 1222
          five:
          - 1336
          - 1
          - 0
          - 0
          - 537a9fe63774
        E05:
          lines:
          - 1241
          - 1241
          five:
          - 728
          - 1
          - 0
          - 0
          - 3d88eadd60b4
        E06:
          lines:
          - 1260
          - 1260
          five:
          - 1079
          - 1
          - 0
          - 0
          - 35bbda517e93
        E07:
          lines:
          - 1279
          - 1279
          five:
          - 1219
          - 1
          - 0
          - 0
          - 9402cffaa055
        E08:
          lines:
          - 1298
          - 1298
          five:
          - 1149
          - 1
          - 0
          - 0
          - ac1c941c0b92
        E09:
          lines:
          - 1317
          - 1317
          five:
          - 732
          - 1
          - 0
          - 0
          - d7ed3fd7c3c3
        E10:
          lines:
          - 1336
          - 1336
          five:
          - 1961
          - 1
          - 0
          - 0
          - e991f15241ea
        E11:
          lines:
          - 1355
          - 1355
          five:
          - 846
          - 1
          - 0
          - 0
          - bbdc2e066971
        E12:
          lines:
          - 1374
          - 1374
          five:
          - 777
          - 1
          - 0
          - 0
          - 08c13cd0e4b6
      C18:
        E01:
          lines:
          - 1173
          - 1173
          five:
          - 2032
          - 1
          - 0
          - 0
          - 294f058f2a2e
        E02:
          lines:
          - 1192
          - 1192
          five:
          - 1116
          - 1
          - 0
          - 0
          - ef9c14de9675
        E03:
          lines:
          - 1211
          - 1211
          five:
          - 2382
          - 1
          - 0
          - 0
          - 90e56e8bc09e
        E04:
          lines:
          - 1230
          - 1230
          five:
          - 2300
          - 1
          - 0
          - 0
          - f6899b5a42c4
        E05:
          lines:
          - 1249
          - 1249
          five:
          - 794
          - 1
          - 0
          - 0
          - af14078f8402
        E06:
          lines:
          - 1268
          - 1268
          five:
          - 1268
          - 1
          - 0
          - 0
          - fb1df13bc529
        E07:
          lines:
          - 1287
          - 1287
          five:
          - 814
          - 1
          - 0
          - 0
          - 3b718c1bd534
        E08:
          lines:
          - 1306
          - 1306
          five:
          - 1181
          - 1
          - 0
          - 0
          - be9f69ea1802
        E09:
          lines:
          - 1325
          - 1325
          five:
          - 1012
          - 1
          - 0
          - 0
          - 8427184413df
        E10:
          lines:
          - 1344
          - 1344
          five:
          - 1962
          - 1
          - 0
          - 0
          - 1dd29f10b816
        E11:
          lines:
          - 1363
          - 1363
          five:
          - 1529
          - 1
          - 0
          - 0
          - af8329c3202b
        E12:
          lines:
          - 1382
          - 1382
          five:
          - 1997
          - 1
          - 0
          - 0
          - 3306dea02838
sample:
  native:
    ordinal: 588
    physical: 589
    utc: '2026-12-27T17:18:39.752Z'
    sha256_short12: 129b9343734c
  short12: f0590ae753f2
  stage: E
  graphs:
    A:
      file: facts-and-boundaries.yaml
      blob: d4a0faf71714
      five:
      - 282372
      - 1400
      - 0
      - 0
      - 34642ebe16b4
      last:
        lines:
        - 1400
        - 1400
        five:
        - 628
        - 1
        - 0
        - 0
        - 7c2afd201cf2
      signed_at: '2026-12-28T01:04:59.561957+08:00'
    B:
      file: kernel-pcie-resizable-bar-sizes-paths.dot
      blob: 67d181cb39eb
      five:
      - 327774
      - 1384
      - 0
      - 0
      - 115d9f2d30f1
      last:
        lines:
        - 1384
        - 1384
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      signed_at: '2026-12-28T01:05:03.418728+08:00'
  counts:
    A:
    - 48
    - 38
    - 10
    - 38
    B:
    - 48
    - 38
    - 10
    - 38
  sample_cases:
  - C02
  - C04
  - C10
  - C18
  records:
    A:
    - case: C02
      edge: E01
      key: /cells/C02/E01
      site:
        lines:
        - 1180
        - 1180
        five:
        - 1766
        - 1
        - 0
        - 0
        - 8824ba716fdd
      definition:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 8a09d6e2fe05
    - case: C02
      edge: E02
      key: /cells/C02/E02
      site:
        lines:
        - 1181
        - 1181
        five:
        - 926
        - 1
        - 0
        - 0
        - 7fb4260340a4
      definition:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: 0d9970adec10
    - case: C02
      edge: E03
      key: /cells/C02/E03
      site:
        lines:
        - 1182
        - 1182
        five:
        - 1948
        - 1
        - 0
        - 0
        - 9706dce17557
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      direction:
      - base
      - supported
      result:
      - 0
      - []
      stop: null
      events: 1
      payload_short12: 45010ed18d5d
    - case: C02
      edge: E04
      key: /cells/C02/E04
      site:
        lines:
        - 1183
        - 1183
        five:
        - 1970
        - 1
        - 0
        - 0
        - 984ab2d8b311
      definition:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      direction:
      - base
      - control
      result:
      - 0
      - 0
      - 0
      stop: null
      events: 1
      payload_short12: 1e00946694a6
    - case: C02
      edge: E05
      key: /cells/C02/E05
      site:
        lines:
        - 1184
        - 1184
        five:
        - 646
        - 1
        - 0
        - 0
        - e8f769d86459
      definition:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      direction:
      - control
      - current_bytes
      result: 1048576
      stop: null
      events: 1
      payload_short12: d0e7a94d8f20
    - case: C02
      edge: E06
      key: /cells/C02/E06
      site:
        lines:
        - 1185
        - 1185
        five:
        - 960
        - 1
        - 0
        - 0
        - 2b4d8a212381
      definition:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      direction:
      - supported
      - current_membership
      result: CLEAR
      stop: null
      events: 1
      payload_short12: 632752b97bdc
    - case: C02
      edge: E07
      key: /cells/C02/E07
      site:
        lines:
        - 1186
        - 1186
        five:
        - 1002
        - 1
        - 0
        - 0
        - a38e916e78ae
      definition:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      direction:
      - req
      - requested
      result:
      - 1
      - 0
      stop: null
      events: 1
      payload_short12: fe1ecf4d0b5b
    - case: C02
      edge: E08
      key: /cells/C02/E08
      site:
        lines:
        - 1187
        - 1187
        five:
        - 950
        - 1
        - 0
        - 0
        - b70f3d9ca9f7
      definition:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      direction:
      - supported
      - request_membership
      result: CLEAR
      stop: null
      events: 1
      payload_short12: 2f1c5aef56ec
    - case: C02
      edge: E09
      key: /cells/C02/E09
      site:
        lines:
        - 1188
        - 1188
        five:
        - 856
        - 1
        - 0
        - 0
        - 3c37b1c2a5bd
      definition:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      direction:
      - control
      - codes_equal
      result: true
      stop: null
      events: 1
      payload_short12: f9a7c308718c
    - case: C02
      edge: E10
      key: /cells/C02/E10
      site:
        lines:
        - 1189
        - 1189
        five:
        - 1694
        - 1
        - 0
        - 0
        - 90e3a32bbdd8
      definition:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: 6c0cc08933fc
    - case: C02
      edge: E11
      key: /cells/C02/E11
      site:
        lines:
        - 1190
        - 1190
        five:
        - 1265
        - 1
        - 0
        - 0
        - ddcc1dd7799b
      definition:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      direction:
      - control
      - slot
      result:
      - F0
      - 16
      stop: null
      events: 1
      payload_short12: 9aada69b2fcb
    - case: C02
      edge: E12
      key: /cells/C02/E12
      site:
        lines:
        - 1191
        - 1191
        five:
        - 1885
        - 1
        - 0
        - 0
        - ff26a43628ec
      definition:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
      direction:
      - slot
      - word
      result: 0
      stop: null
      events: 1
      payload_short12: 0d579581e397
    - case: C04
      edge: E01
      key: /cells/C04/E01
      site:
        lines:
        - 1206
        - 1206
        five:
        - 1766
        - 1
        - 0
        - 0
        - 434d86db2a33
      definition:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 8e4dc616654f
    - case: C04
      edge: E02
      key: /cells/C04/E02
      site:
        lines:
        - 1207
        - 1207
        five:
        - 926
        - 1
        - 0
        - 0
        - 5cd044584a16
      definition:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: 5844b1bb5708
    - case: C04
      edge: E03
      key: /cells/C04/E03
      site:
        lines:
        - 1208
        - 1208
        five:
        - 2072
        - 1
        - 0
        - 0
        - 0987d92d9260
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      direction:
      - base
      - supported
      result:
      - 1048575
      - - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 9
        - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
        - 17
        - 18
        - 19
      stop: null
      events: 1
      payload_short12: ae871ca6bb7d
    - case: C04
      edge: E04
      key: /cells/C04/E04
      site:
        lines:
        - 1209
        - 1209
        five:
        - 1978
        - 1
        - 0
        - 0
        - 544cf940c79b
      definition:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      direction:
      - base
      - control
      result:
      - 0
      - 3
      - 20
      stop: null
      events: 1
      payload_short12: f021fb929e9f
    - case: C04
      edge: E05
      key: /cells/C04/E05
      site:
        lines:
        - 1210
        - 1210
        five:
        - 660
        - 1
        - 0
        - 0
        - 6b7939a8f20d
      definition:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      direction:
      - control
      - current_bytes
      result: 1099511627776
      stop: null
      events: 1
      payload_short12: a9fc15089034
    - case: C04
      edge: E06
      key: /cells/C04/E06
      site:
        lines:
        - 1211
        - 1211
        five:
        - 1086
        - 1
        - 0
        - 0
        - 82cdf679df53
      definition:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      direction:
      - supported
      - current_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: 23a98c2dacd0
    - case: C04
      edge: E07
      key: /cells/C04/E07
      site:
        lines:
        - 1212
        - 1212
        five:
        - 1076
        - 1
        - 0
        - 0
        - 1756fba44d6c
      definition:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      direction:
      - req
      - requested
      result:
      - 1099511627776
      - 20
      stop: null
      events: 1
      payload_short12: 98279824cfd1
    - case: C04
      edge: E08
      key: /cells/C04/E08
      site:
        lines:
        - 1213
        - 1213
        five:
        - 1100
        - 1
        - 0
        - 0
        - 4199ca0ed218
      definition:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      direction:
      - supported
      - request_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: ee2cc4bd5c8b
    - case: C04
      edge: E09
      key: /cells/C04/E09
      site:
        lines:
        - 1214
        - 1214
        five:
        - 884
        - 1
        - 0
        - 0
        - 298222a686f9
      definition:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      direction:
      - control
      - codes_equal
      result: true
      stop: null
      events: 1
      payload_short12: 33f4168ced5c
    - case: C04
      edge: E10
      key: /cells/C04/E10
      site:
        lines:
        - 1215
        - 1215
        five:
        - 1698
        - 1
        - 0
        - 0
        - a096c26a75d2
      definition:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: 45344b05bef0
    - case: C04
      edge: E11
      key: /cells/C04/E11
      site:
        lines:
        - 1216
        - 1216
        five:
        - 1267
        - 1
        - 0
        - 0
        - b4a77e8f4dc1
      definition:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      direction:
      - control
      - slot
      result:
      - F0
      - 16
      stop: null
      events: 1
      payload_short12: c2bd7b16fa13
    - case: C04
      edge: E12
      key: /cells/C04/E12
      site:
        lines:
        - 1217
        - 1217
        five:
        - 1897
        - 1
        - 0
        - 0
        - 000869e6165e
      definition:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
      direction:
      - slot
      - word
      result: 4100
      stop: null
      events: 1
      payload_short12: 786663628eaf
    - case: C10
      edge: E01
      key: /cells/C10/E01
      site:
        lines:
        - 1284
        - 1284
        five:
        - 1766
        - 1
        - 0
        - 0
        - 8972133db017
      definition:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: f7469f985637
    - case: C10
      edge: E02
      key: /cells/C10/E02
      site:
        lines:
        - 1285
        - 1285
        five:
        - 926
        - 1
        - 0
        - 0
        - 3b0d01786819
      definition:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: ecd421fb9656
    - case: C10
      edge: E03
      key: /cells/C10/E03
      site:
        lines:
        - 1286
        - 1286
        five:
        - 1966
        - 1
        - 0
        - 0
        - 332891d0db1a
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      direction:
      - base
      - supported
      result:
      - 69
      - - 0
        - 2
        - 6
      stop: null
      events: 1
      payload_short12: 77770d59937b
    - case: C10
      edge: E04
      key: /cells/C10/E04
      site:
        lines:
        - 1287
        - 1287
        five:
        - 1135
        - 1
        - 0
        - 0
        - d8a280f92559
      definition:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      direction:
      - base
      - control
      result: null
      stop:
        check: T.width
        cause: TRUNCATED_SCALAR
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 4789bad2b98b
    - case: C10
      edge: E05
      key: /cells/C10/E05
      site:
        lines:
        - 1288
        - 1288
        five:
        - 613
        - 1
        - 0
        - 0
        - d189a36c6322
      definition:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      direction:
      - control
      - current_bytes
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 326c9a33cb52
    - case: C10
      edge: E06
      key: /cells/C10/E06
      site:
        lines:
        - 1289
        - 1289
        five:
        - 914
        - 1
        - 0
        - 0
        - cb485d7ccca4
      definition:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      direction:
      - supported
      - current_membership
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 00871942557b
    - case: C10
      edge: E07
      key: /cells/C10/E07
      site:
        lines:
        - 1290
        - 1290
        five:
        - 1038
        - 1
        - 0
        - 0
        - 9782ba8c6d16
      definition:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      direction:
      - req
      - requested
      result:
      - 4194304
      - 2
      stop: null
      events: 1
      payload_short12: 0fa43e2f97d3
    - case: C10
      edge: E08
      key: /cells/C10/E08
      site:
        lines:
        - 1291
        - 1291
        five:
        - 970
        - 1
        - 0
        - 0
        - 793e056608c4
      definition:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      direction:
      - supported
      - request_membership
      result: SET
      stop: null
      events: 1
      payload_short12: 089d3c06e13d
    - case: C10
      edge: E09
      key: /cells/C10/E09
      site:
        lines:
        - 1292
        - 1292
        five:
        - 615
        - 1
        - 0
        - 0
        - c3048d1ff8e7
      definition:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      direction:
      - control
      - codes_equal
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 6aa51cb66dbc
    - case: C10
      edge: E10
      key: /cells/C10/E10
      site:
        lines:
        - 1293
        - 1293
        five:
        - 1698
        - 1
        - 0
        - 0
        - a6c0bed001a3
      definition:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: d12ada8de389
    - case: C10
      edge: E11
      key: /cells/C10/E11
      site:
        lines:
        - 1294
        - 1294
        five:
        - 717
        - 1
        - 0
        - 0
        - 0cf628674070
      definition:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      direction:
      - control
      - slot
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 2c166438ae6b
    - case: C10
      edge: E12
      key: /cells/C10/E12
      site:
        lines:
        - 1295
        - 1295
        five:
        - 664
        - 1
        - 0
        - 0
        - 1959c363154d
      definition:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
      direction:
      - slot
      - word
      result: null
      stop:
        check: E11
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 325ed243c6b7
    - case: C18
      edge: E01
      key: /cells/C18/E01
      site:
        lines:
        - 1388
        - 1388
        five:
        - 1766
        - 1
        - 0
        - 0
        - a1a1661b6ca1
      definition:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 21241d9d483d
    - case: C18
      edge: E02
      key: /cells/C18/E02
      site:
        lines:
        - 1389
        - 1389
        five:
        - 926
        - 1
        - 0
        - 0
        - 503f3e1a566e
      definition:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      direction:
      - header
      - base
      result: 768
      stop: null
      events: 1
      payload_short12: ba140353ad3d
    - case: C18
      edge: E03
      key: /cells/C18/E03
      site:
        lines:
        - 1390
        - 1390
        five:
        - 2072
        - 1
        - 0
        - 0
        - 0dd139dd32c0
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      direction:
      - base
      - supported
      result:
      - 1048575
      - - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 9
        - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
        - 17
        - 18
        - 19
      stop: null
      events: 1
      payload_short12: 298bf075860b
    - case: C18
      edge: E04
      key: /cells/C18/E04
      site:
        lines:
        - 1391
        - 1391
        five:
        - 1978
        - 1
        - 0
        - 0
        - 1eef6cdeb528
      definition:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      direction:
      - base
      - control
      result:
      - 4
      - 7
      - 31
      stop: null
      events: 1
      payload_short12: 9fb67d6b8dbb
    - case: C18
      edge: E05
      key: /cells/C18/E05
      site:
        lines:
        - 1392
        - 1392
        five:
        - 666
        - 1
        - 0
        - 0
        - 666ec6600248
      definition:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      direction:
      - control
      - current_bytes
      result: 2251799813685248
      stop: null
      events: 1
      payload_short12: f8bfa943520d
    - case: C18
      edge: E06
      key: /cells/C18/E06
      site:
        lines:
        - 1393
        - 1393
        five:
        - 1086
        - 1
        - 0
        - 0
        - 3e8299212341
      definition:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      direction:
      - supported
      - current_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: 28e2c3549c05
    - case: C18
      edge: E07
      key: /cells/C18/E07
      site:
        lines:
        - 1394
        - 1394
        five:
        - 698
        - 1
        - 0
        - 0
        - b0237fea4349
      definition:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      direction:
      - req
      - requested
      result: null
      stop:
        check: req.present
        cause: REQUEST_WITNESS_MISSING
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: 2aaaa6b86b3e
    - case: C18
      edge: E08
      key: /cells/C18/E08
      site:
        lines:
        - 1395
        - 1395
        five:
        - 1017
        - 1
        - 0
        - 0
        - 34e2aa93b818
      definition:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      direction:
      - supported
      - request_membership
      result: null
      stop:
        check: E07
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: a8f458dc7702
    - case: C18
      edge: E09
      key: /cells/C18/E09
      site:
        lines:
        - 1396
        - 1396
        five:
        - 846
        - 1
        - 0
        - 0
        - df26433f5d42
      definition:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      direction:
      - control
      - codes_equal
      result: null
      stop:
        check: E07
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: 37862ef897d7
    - case: C18
      edge: E10
      key: /cells/C18/E10
      site:
        lines:
        - 1397
        - 1397
        five:
        - 1698
        - 1
        - 0
        - 0
        - 6d2d9acfb725
      definition:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: de4f582f93b0
    - case: C18
      edge: E11
      key: /cells/C18/E11
      site:
        lines:
        - 1398
        - 1398
        five:
        - 1267
        - 1
        - 0
        - 0
        - 63f450727bef
      definition:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      direction:
      - control
      - slot
      result:
      - F0
      - 32
      stop: null
      events: 1
      payload_short12: 89887715fbe8
    - case: C18
      edge: E12
      key: /cells/C18/E12
      site:
        lines:
        - 1399
        - 1399
        five:
        - 1721
        - 1
        - 0
        - 0
        - d8e27ee941dd
      definition:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
      direction:
      - slot
      - word
      result: null
      stop:
        check: Z.present
        cause: SCALAR_WITNESS_MISSING
        earliest_origin:
          edge: E12
          check: Z.present
          cause: SCALAR_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: ab140ce41186
    B:
    - case: C02
      edge: E01
      key: E01/case_C02
      site:
        lines:
        - 1157
        - 1157
        five:
        - 2031
        - 1
        - 0
        - 0
        - 07bc0dbc72a4
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 8a09d6e2fe05
    - case: C02
      edge: E02
      key: E02/case_C02
      site:
        lines:
        - 1176
        - 1176
        five:
        - 1115
        - 1
        - 0
        - 0
        - c9a972dd331e
      definition:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: 0d9970adec10
    - case: C02
      edge: E03
      key: E03/case_C02
      site:
        lines:
        - 1195
        - 1195
        five:
        - 2257
        - 1
        - 0
        - 0
        - 96c98713a3df
      definition:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      direction:
      - base
      - supported
      result:
      - 0
      - []
      stop: null
      events: 1
      payload_short12: 45010ed18d5d
    - case: C02
      edge: E04
      key: E04/case_C02
      site:
        lines:
        - 1214
        - 1214
        five:
        - 2291
        - 1
        - 0
        - 0
        - e3a884d082a5
      definition:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      direction:
      - base
      - control
      result:
      - 0
      - 0
      - 0
      stop: null
      events: 1
      payload_short12: 1e00946694a6
    - case: C02
      edge: E05
      key: E05/case_C02
      site:
        lines:
        - 1233
        - 1233
        five:
        - 773
        - 1
        - 0
        - 0
        - 8636455a061f
      definition:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      direction:
      - control
      - current_bytes
      result: 1048576
      stop: null
      events: 1
      payload_short12: d0e7a94d8f20
    - case: C02
      edge: E06
      key: E06/case_C02
      site:
        lines:
        - 1252
        - 1252
        five:
        - 1141
        - 1
        - 0
        - 0
        - b2edd7fcd2f1
      definition:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      direction:
      - supported
      - current_membership
      result: CLEAR
      stop: null
      events: 1
      payload_short12: 632752b97bdc
    - case: C02
      edge: E07
      key: E07/case_C02
      site:
        lines:
        - 1271
        - 1271
        five:
        - 1183
        - 1
        - 0
        - 0
        - 476da25f101e
      definition:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      direction:
      - req
      - requested
      result:
      - 1
      - 0
      stop: null
      events: 1
      payload_short12: fe1ecf4d0b5b
    - case: C02
      edge: E08
      key: E08/case_C02
      site:
        lines:
        - 1290
        - 1290
        five:
        - 1129
        - 1
        - 0
        - 0
        - c4cbbbe49210
      definition:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      direction:
      - supported
      - request_membership
      result: CLEAR
      stop: null
      events: 1
      payload_short12: 2f1c5aef56ec
    - case: C02
      edge: E09
      key: E09/case_C02
      site:
        lines:
        - 1309
        - 1309
        five:
        - 1033
        - 1
        - 0
        - 0
        - 49587e7c22b3
      definition:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      direction:
      - control
      - codes_equal
      result: true
      stop: null
      events: 1
      payload_short12: f9a7c308718c
    - case: C02
      edge: E10
      key: E10/case_C02
      site:
        lines:
        - 1328
        - 1328
        five:
        - 1957
        - 1
        - 0
        - 0
        - e8fa0e4dab0a
      definition:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: 6c0cc08933fc
    - case: C02
      edge: E11
      key: E11/case_C02
      site:
        lines:
        - 1347
        - 1347
        five:
        - 1526
        - 1
        - 0
        - 0
        - 5535326766b9
      definition:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      direction:
      - control
      - slot
      result:
      - F0
      - 16
      stop: null
      events: 1
      payload_short12: 9aada69b2fcb
    - case: C02
      edge: E12
      key: E12/case_C02
      site:
        lines:
        - 1366
        - 1366
        five:
        - 2190
        - 1
        - 0
        - 0
        - 9ce081f4046e
      definition:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
      direction:
      - slot
      - word
      result: 0
      stop: null
      events: 1
      payload_short12: 0d579581e397
    - case: C04
      edge: E01
      key: E01/case_C04
      site:
        lines:
        - 1159
        - 1159
        five:
        - 2031
        - 1
        - 0
        - 0
        - e771d8bdf040
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 8e4dc616654f
    - case: C04
      edge: E02
      key: E02/case_C04
      site:
        lines:
        - 1178
        - 1178
        five:
        - 1115
        - 1
        - 0
        - 0
        - b4e3bbc884f8
      definition:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: 5844b1bb5708
    - case: C04
      edge: E03
      key: E03/case_C04
      site:
        lines:
        - 1197
        - 1197
        five:
        - 2381
        - 1
        - 0
        - 0
        - cdc60e157118
      definition:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      direction:
      - base
      - supported
      result:
      - 1048575
      - - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 9
        - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
        - 17
        - 18
        - 19
      stop: null
      events: 1
      payload_short12: ae871ca6bb7d
    - case: C04
      edge: E04
      key: E04/case_C04
      site:
        lines:
        - 1216
        - 1216
        five:
        - 2299
        - 1
        - 0
        - 0
        - 5325fee376eb
      definition:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      direction:
      - base
      - control
      result:
      - 0
      - 3
      - 20
      stop: null
      events: 1
      payload_short12: f021fb929e9f
    - case: C04
      edge: E05
      key: E05/case_C04
      site:
        lines:
        - 1235
        - 1235
        five:
        - 787
        - 1
        - 0
        - 0
        - 35527fdf854e
      definition:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      direction:
      - control
      - current_bytes
      result: 1099511627776
      stop: null
      events: 1
      payload_short12: a9fc15089034
    - case: C04
      edge: E06
      key: E06/case_C04
      site:
        lines:
        - 1254
        - 1254
        five:
        - 1267
        - 1
        - 0
        - 0
        - 5e83ce25bb42
      definition:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      direction:
      - supported
      - current_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: 23a98c2dacd0
    - case: C04
      edge: E07
      key: E07/case_C04
      site:
        lines:
        - 1273
        - 1273
        five:
        - 1257
        - 1
        - 0
        - 0
        - 0039d14b08f0
      definition:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      direction:
      - req
      - requested
      result:
      - 1099511627776
      - 20
      stop: null
      events: 1
      payload_short12: 98279824cfd1
    - case: C04
      edge: E08
      key: E08/case_C04
      site:
        lines:
        - 1292
        - 1292
        five:
        - 1279
        - 1
        - 0
        - 0
        - ab4dee6c00c9
      definition:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      direction:
      - supported
      - request_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: ee2cc4bd5c8b
    - case: C04
      edge: E09
      key: E09/case_C04
      site:
        lines:
        - 1311
        - 1311
        five:
        - 1061
        - 1
        - 0
        - 0
        - 431e25706a36
      definition:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      direction:
      - control
      - codes_equal
      result: true
      stop: null
      events: 1
      payload_short12: 33f4168ced5c
    - case: C04
      edge: E10
      key: E10/case_C04
      site:
        lines:
        - 1330
        - 1330
        five:
        - 1961
        - 1
        - 0
        - 0
        - 5ab0e1cf684e
      definition:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: 45344b05bef0
    - case: C04
      edge: E11
      key: E11/case_C04
      site:
        lines:
        - 1349
        - 1349
        five:
        - 1528
        - 1
        - 0
        - 0
        - df632e144ac1
      definition:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      direction:
      - control
      - slot
      result:
      - F0
      - 16
      stop: null
      events: 1
      payload_short12: c2bd7b16fa13
    - case: C04
      edge: E12
      key: E12/case_C04
      site:
        lines:
        - 1368
        - 1368
        five:
        - 2202
        - 1
        - 0
        - 0
        - b9dc583cd009
      definition:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
      direction:
      - slot
      - word
      result: 4100
      stop: null
      events: 1
      payload_short12: 786663628eaf
    - case: C10
      edge: E01
      key: E01/case_C10
      site:
        lines:
        - 1165
        - 1165
        five:
        - 2031
        - 1
        - 0
        - 0
        - 08c559c7c99b
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: f7469f985637
    - case: C10
      edge: E02
      key: E02/case_C10
      site:
        lines:
        - 1184
        - 1184
        five:
        - 1115
        - 1
        - 0
        - 0
        - 5e33159f619e
      definition:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: ecd421fb9656
    - case: C10
      edge: E03
      key: E03/case_C10
      site:
        lines:
        - 1203
        - 1203
        five:
        - 2275
        - 1
        - 0
        - 0
        - a6ce197a4da7
      definition:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      direction:
      - base
      - supported
      result:
      - 69
      - - 0
        - 2
        - 6
      stop: null
      events: 1
      payload_short12: 77770d59937b
    - case: C10
      edge: E04
      key: E04/case_C10
      site:
        lines:
        - 1222
        - 1222
        five:
        - 1336
        - 1
        - 0
        - 0
        - 537a9fe63774
      definition:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      direction:
      - base
      - control
      result: null
      stop:
        check: T.width
        cause: TRUNCATED_SCALAR
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 4789bad2b98b
    - case: C10
      edge: E05
      key: E05/case_C10
      site:
        lines:
        - 1241
        - 1241
        five:
        - 728
        - 1
        - 0
        - 0
        - 3d88eadd60b4
      definition:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      direction:
      - control
      - current_bytes
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 326c9a33cb52
    - case: C10
      edge: E06
      key: E06/case_C10
      site:
        lines:
        - 1260
        - 1260
        five:
        - 1079
        - 1
        - 0
        - 0
        - 35bbda517e93
      definition:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      direction:
      - supported
      - current_membership
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 00871942557b
    - case: C10
      edge: E07
      key: E07/case_C10
      site:
        lines:
        - 1279
        - 1279
        five:
        - 1219
        - 1
        - 0
        - 0
        - 9402cffaa055
      definition:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      direction:
      - req
      - requested
      result:
      - 4194304
      - 2
      stop: null
      events: 1
      payload_short12: 0fa43e2f97d3
    - case: C10
      edge: E08
      key: E08/case_C10
      site:
        lines:
        - 1298
        - 1298
        five:
        - 1149
        - 1
        - 0
        - 0
        - ac1c941c0b92
      definition:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      direction:
      - supported
      - request_membership
      result: SET
      stop: null
      events: 1
      payload_short12: 089d3c06e13d
    - case: C10
      edge: E09
      key: E09/case_C10
      site:
        lines:
        - 1317
        - 1317
        five:
        - 732
        - 1
        - 0
        - 0
        - d7ed3fd7c3c3
      definition:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      direction:
      - control
      - codes_equal
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 6aa51cb66dbc
    - case: C10
      edge: E10
      key: E10/case_C10
      site:
        lines:
        - 1336
        - 1336
        five:
        - 1961
        - 1
        - 0
        - 0
        - e991f15241ea
      definition:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: d12ada8de389
    - case: C10
      edge: E11
      key: E11/case_C10
      site:
        lines:
        - 1355
        - 1355
        five:
        - 846
        - 1
        - 0
        - 0
        - bbdc2e066971
      definition:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      direction:
      - control
      - slot
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 2c166438ae6b
    - case: C10
      edge: E12
      key: E12/case_C10
      site:
        lines:
        - 1374
        - 1374
        five:
        - 777
        - 1
        - 0
        - 0
        - 08c13cd0e4b6
      definition:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
      direction:
      - slot
      - word
      result: null
      stop:
        check: E11
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 325ed243c6b7
    - case: C18
      edge: E01
      key: E01/case_C18
      site:
        lines:
        - 1173
        - 1173
        five:
        - 2032
        - 1
        - 0
        - 0
        - 294f058f2a2e
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 21241d9d483d
    - case: C18
      edge: E02
      key: E02/case_C18
      site:
        lines:
        - 1192
        - 1192
        five:
        - 1116
        - 1
        - 0
        - 0
        - ef9c14de9675
      definition:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      direction:
      - header
      - base
      result: 768
      stop: null
      events: 1
      payload_short12: ba140353ad3d
    - case: C18
      edge: E03
      key: E03/case_C18
      site:
        lines:
        - 1211
        - 1211
        five:
        - 2382
        - 1
        - 0
        - 0
        - 90e56e8bc09e
      definition:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      direction:
      - base
      - supported
      result:
      - 1048575
      - - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 9
        - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
        - 17
        - 18
        - 19
      stop: null
      events: 1
      payload_short12: 298bf075860b
    - case: C18
      edge: E04
      key: E04/case_C18
      site:
        lines:
        - 1230
        - 1230
        five:
        - 2300
        - 1
        - 0
        - 0
        - f6899b5a42c4
      definition:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      direction:
      - base
      - control
      result:
      - 4
      - 7
      - 31
      stop: null
      events: 1
      payload_short12: 9fb67d6b8dbb
    - case: C18
      edge: E05
      key: E05/case_C18
      site:
        lines:
        - 1249
        - 1249
        five:
        - 794
        - 1
        - 0
        - 0
        - af14078f8402
      definition:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      direction:
      - control
      - current_bytes
      result: 2251799813685248
      stop: null
      events: 1
      payload_short12: f8bfa943520d
    - case: C18
      edge: E06
      key: E06/case_C18
      site:
        lines:
        - 1268
        - 1268
        five:
        - 1268
        - 1
        - 0
        - 0
        - fb1df13bc529
      definition:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      direction:
      - supported
      - current_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: 28e2c3549c05
    - case: C18
      edge: E07
      key: E07/case_C18
      site:
        lines:
        - 1287
        - 1287
        five:
        - 814
        - 1
        - 0
        - 0
        - 3b718c1bd534
      definition:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      direction:
      - req
      - requested
      result: null
      stop:
        check: req.present
        cause: REQUEST_WITNESS_MISSING
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: 2aaaa6b86b3e
    - case: C18
      edge: E08
      key: E08/case_C18
      site:
        lines:
        - 1306
        - 1306
        five:
        - 1181
        - 1
        - 0
        - 0
        - be9f69ea1802
      definition:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      direction:
      - supported
      - request_membership
      result: null
      stop:
        check: E07
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: a8f458dc7702
    - case: C18
      edge: E09
      key: E09/case_C18
      site:
        lines:
        - 1325
        - 1325
        five:
        - 1012
        - 1
        - 0
        - 0
        - 8427184413df
      definition:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      direction:
      - control
      - codes_equal
      result: null
      stop:
        check: E07
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: 37862ef897d7
    - case: C18
      edge: E10
      key: E10/case_C18
      site:
        lines:
        - 1344
        - 1344
        five:
        - 1962
        - 1
        - 0
        - 0
        - 1dd29f10b816
      definition:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: de4f582f93b0
    - case: C18
      edge: E11
      key: E11/case_C18
      site:
        lines:
        - 1363
        - 1363
        five:
        - 1529
        - 1
        - 0
        - 0
        - af8329c3202b
      definition:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      direction:
      - control
      - slot
      result:
      - F0
      - 32
      stop: null
      events: 1
      payload_short12: 89887715fbe8
    - case: C18
      edge: E12
      key: E12/case_C18
      site:
        lines:
        - 1382
        - 1382
        five:
        - 1997
        - 1
        - 0
        - 0
        - 3306dea02838
      definition:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
      direction:
      - slot
      - word
      result: null
      stop:
        check: Z.present
        cause: SCALAR_WITNESS_MISSING
        earliest_origin:
          edge: E12
          check: Z.present
          cause: SCALAR_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: ab140ce41186
  read_at: '2026-12-28T01:18:39.740566+08:00'
  fields_in_private:
  - typed payload
  - original LF bytes
  - actual cell and definition locators
  fields_in_native:
  - case
  - edge
  - cell line
  - definition line
  - typed output
  - direct stop
  - events
  - payload short12
  public_sample_selection:
    shown:
    - direction
    - output
    - first_stop
    - events count
    located:
    - visited
    - obtained
    - unvisited
    - output type
    - function
    - raw scalars
    - range
    - selected slot
    - event identities
    omitted_from_public:
    - original_cell
    - duplicated complete payload
    source: 保留每条原格含尾签与实际属性键；原取有全载荷和整行。
P6:
  verified_claims: 22
  quotes_reconfirmed: 22
  downgraded_to_inferred: 0
historical_P6:
  current: 22/22/0
  ordinary: 2
  author_247: 29/29/0
  review_247: 29/28/1
  formal_247: 28/28/0
  review_248: 36/36/0
  ordinary_248: 1
ordinary_source_count: 2
T_edition:
  blob: dc132caefa07
  five:
  - 118056
  - 6041
  - 0
  - 0
  - 840e2cd9f429
  last:
    lines:
    - 6041
    - 6041
    five:
    - 191
    - 1
    - 0
    - 0
    - 2d94a32c3eb1
D_edition:
  blob: 80041aa1c29f
  five:
  - 6054844
  - 131147
  - 0
  - 0
  - ac61c24b327d
  last:
    lines:
    - 131147
    - 131147
    five:
    - 257
    - 1
    - 0
    - 0
    - 985d6305b9ae
comparison_to_D:
  D_opened_after_E_own_return: true
  adoption_per_key:
    '8':
      D_actual:
        key: /R247_01/adoption247/direct/8
        type: dict
        value_short12: 05c385a10f2b
        window:
          lines:
          - 130157
          - 130157
          five:
          - 429
          - 1
          - 0
          - 0
          - 4345b5cd33e5
      E_direct_source_key: /recheck_p6
      origin:
      - ADOPT247R
      - 8
      - 8
      - 05387254c1ba
      independent_identity_equal: true
      E_use: /R247_01/adoption247/direct/8
      D_use: /R247_01/adoption247/direct/8
      purpose: 分别从具名采纳原件读取有尾窗，复核两个成品的用途与类型。
    '19':
      D_actual:
        key: /R247_01/adoption247/direct/19
        type: dict
        value_short12: 9bbeb61c3442
        window:
          lines:
          - 130158
          - 130158
          five:
          - 1354
          - 1
          - 0
          - 0
          - d3125d824997
      E_direct_source_key: /public_summary
      origin:
      - ADOPT247R
      - 19
      - 19
      - c67f6d61f2c7
      independent_identity_equal: true
      E_use: /R247_01/adoption247/direct/19
      D_use: /R247_01/adoption247/direct/19
      purpose: 分别从具名采纳原件读取有尾窗，复核两个成品的用途与类型。
    '20':
      D_actual:
        key: /R247_01/adoption247/direct/20
        type: dict
        value_short12: 1b0d927b19a9
        window:
          lines:
          - 130159
          - 130159
          five:
          - 1215
          - 1
          - 0
          - 0
          - 86b157ae2af7
      E_direct_source_key: /adoption_text
      origin:
      - ADOPT247R
      - 20
      - 20
      - c31cdcc74160
      independent_identity_equal: true
      E_use: /R247_01/adoption247/direct/20
      D_use: /R247_01/adoption247/direct/20
      purpose: 分别从具名采纳原件读取有尾窗，复核两个成品的用途与类型。
    '21':
      D_actual:
        key: /R247_01/adoption247/direct/21
        type: dict
        value_short12: 962d4a265aff
        window:
          lines:
          - 130160
          - 130160
          five:
          - 662
          - 1
          - 0
          - 0
          - 22d908dd114f
      E_direct_source_key: /open_questions
      origin:
      - ADOPT247R
      - 21
      - 21
      - a013891ae4dd
      independent_identity_equal: true
      E_use: /R247_01/adoption247/direct/21
      D_use: /R247_01/adoption247/direct/21
      purpose: 分别从具名采纳原件读取有尾窗，复核两个成品的用途与类型。
    '22':
      D_actual:
        key: /R247_01/adoption247/direct/22
        type: dict
        value_short12: 246c6ee86cf8
        window:
          lines:
          - 130161
          - 130161
          five:
          - 586
          - 1
          - 0
          - 0
          - c2096fc4d04b
      E_direct_source_key: /open_questions/0
      origin:
      - ADOPT247R
      - 22
      - 22
      - b0bb5cf5bab3
      independent_identity_equal: true
      E_use: /R247_01/adoption247/direct/22
      D_use: /R247_01/adoption247/direct/22
      purpose: 分别从具名采纳原件读取有尾窗，复核两个成品的用途与类型。
    '23':
      D_actual:
        key: /R247_01/adoption247/direct/23
        type: dict
        value_short12: 5bec50027c20
        window:
          lines:
          - 130162
          - 130162
          five:
          - 488
          - 1
          - 0
          - 0
          - 1427162858ff
      E_direct_source_key: /open_questions/1
      origin:
      - ADOPT247R
      - 23
      - 23
      - c39be8ebeb2f
      independent_identity_equal: true
      E_use: /R247_01/adoption247/direct/23
      D_use: /R247_01/adoption247/direct/23
      purpose: 分别从具名采纳原件读取有尾窗，复核两个成品的用途与类型。
    combined:
      key: /R247_01/adoption247/combined
      type: dict
      value_short12: 3dea0a0d5bc7
      window:
        lines:
        - 130154
        - 130154
        five:
        - 1178
        - 1
        - 0
        - 0
        - 92d79b432775
    source:
      key: /R247_01/adoption247/source
      type: dict
      value_short12: 4c2415285319
      window:
        lines:
        - 130152
        - 130152
        five:
        - 207
        - 1
        - 0
        - 0
        - ff016c5a23d6
  old_slots:
    Q01:
      consumed_from_D:
        key: /R247_01/slots/Q01
        type: dict
        value_short12: 922557a4f97c
        window:
          lines:
          - 130164
          - 130164
          five:
          - 3729
          - 1
          - 0
          - 0
          - 092f0f573eab
      source_window:
        lines:
        - 178
        - 179
        five:
        - 90
        - 2
        - 0
        - 16
        - 3bbdfc0958a1
      source_symbol: msdos_dir_entry
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 短目录名创建百分秒的字节成员和单位。
    Q02:
      consumed_from_D:
        key: /R247_01/slots/Q02
        type: dict
        value_short12: 9db523dd6287
        window:
          lines:
          - 130165
          - 130165
          five:
          - 4589
          - 1
          - 0
          - 0
          - 51ec429a91b8
      source_window:
        lines:
        - 180
        - 183
        five:
        - 126
        - 4
        - 0
        - 34
        - 04ff63afade3
      source_symbol: msdos_dir_entry
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 短项创建时间与日期的两个小端半字。
    Q03:
      consumed_from_D:
        key: /R247_01/slots/Q03
        type: dict
        value_short12: ab7bd0a78391
        window:
          lines:
          - 130166
          - 130166
          five:
          - 3611
          - 1
          - 0
          - 0
          - 34778ee9dff9
      source_window:
        lines:
        - 184
        - 185
        five:
        - 70
        - 2
        - 0
        - 17
        - 42d72355e561
      source_symbol: msdos_dir_entry
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 短项访问日期半字。
    Q04:
      consumed_from_D:
        key: /R247_01/slots/Q04
        type: dict
        value_short12: 7ad91a09fcbb
        window:
          lines:
          - 130167
          - 130167
          five:
          - 4631
          - 1
          - 0
          - 0
          - c56699cbca39
      source_window:
        lines:
        - 188
        - 191
        five:
        - 135
        - 4
        - 0
        - 34
        - fa6d10f0976f
      source_symbol: msdos_dir_entry
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 原项修改时间、日期和簇低半字顺序。
    Q05:
      consumed_from_D:
        key: /R247_01/slots/Q05
        type: dict
        value_short12: d91deb339a02
        window:
          lines:
          - 130168
          - 130168
          five:
          - 5369
          - 1
          - 0
          - 0
          - 068153f9485d
      source_window:
        lines:
        - 116
        - 118
        five:
        - 62
        - 3
        - 3
        - 9
        - e2e3f2a3c935
      source_symbol: FAT32_inode_info
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 私有 inode 的创建百分秒、日期和时间顺序及宽度。
    Q06:
      consumed_from_D:
        key: /R247_01/slots/Q06
        type: dict
        value_short12: 531afc5571cd
        window:
          lines:
          - 130169
          - 130169
          five:
          - 5213
          - 1
          - 0
          - 0
          - d86ec51a77bf
      source_window:
        lines:
        - 120
        - 123
        five:
        - 60
        - 4
        - 4
        - 9
        - 8ec921ad2aab
      source_symbol: FAT32_inode_info
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 私有 inode 修改和访问字段。
    Q07:
      consumed_from_D:
        key: /R247_01/slots/Q07
        type: dict
        value_short12: b855f6e07d47
        window:
          lines:
          - 130170
          - 130170
          five:
          - 3076
          - 1
          - 0
          - 0
          - ac0510b12b75
      source_window:
        lines:
        - 58
        - 61
        five:
        - 67
        - 4
        - 0
        - 6
        - acb4a1dc6cd8
      source_symbol: FAT32_lookup
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 目录查找拒绝后置空并转未命中。
    Q08:
      consumed_from_D:
        key: /R247_01/slots/Q08
        type: dict
        value_short12: 407921edf2ff
        window:
          lines:
          - 130171
          - 130171
          five:
          - 3219
          - 1
          - 0
          - 0
          - 1d15961ca2b8
      source_window:
        lines:
        - 63
        - 67
        five:
        - 136
        - 5
        - 0
        - 7
        - d46adc4972b5
      source_symbol: FAT32_lookup
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: FAT32_lookup 建 inode 的实参和后续守卫。
    Q09:
      consumed_from_D:
        key: /R247_01/slots/Q09
        type: dict
        value_short12: 3c5e2c6e546b
        window:
          lines:
          - 130172
          - 130172
          five:
          - 3211
          - 1
          - 0
          - 0
          - b78fcc493719
      source_window:
        lines:
        - 71
        - 72
        five:
        - 103
        - 2
        - 0
        - 2
        - 7a6ccb202c6e
      source_symbol: FAT32_lookup
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 私有索引存储分配及 finode 绑定。
    Q10:
      consumed_from_D:
        key: /R247_01/slots/Q10
        type: dict
        value_short12: 247c0c9e3233
        window:
          lines:
          - 130173
          - 130173
          five:
          - 4102
          - 1
          - 0
          - 0
          - cb2af9de8f47
      source_window:
        lines:
        - 78
        - 80
        five:
        - 119
        - 3
        - 0
        - 8
        - d4628c2aa429
      source_symbol: FAT32_lookup
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 查找短项的创建日期、时间和百分秒转入私有字段。
    Q11:
      consumed_from_D:
        key: /R247_01/slots/Q11
        type: dict
        value_short12: c9ba055a96be
        window:
          lines:
          - 130174
          - 130174
          five:
          - 4034
          - 1
          - 0
          - 0
          - 01e44bf71006
      source_window:
        lines:
        - 81
        - 83
        five:
        - 110
        - 3
        - 0
        - 9
        - 2e51b798c529
      source_symbol: FAT32_lookup
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 写入或访问三时间分量转入私有字段。
    Q12:
      consumed_from_D:
        key: /R247_01/slots/Q12
        type: dict
        value_short12: 8f1e6c5bd9dd
        window:
          lines:
          - 130175
          - 130175
          five:
          - 5395
          - 1
          - 0
          - 0
          - 0d9ca8412717
      source_window:
        lines:
        - 141
        - 141
        five:
        - 53
        - 1
        - 0
        - 1
        - 86c0a085d9ac
      source_symbol: vfat_build_slots
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 取得父目录 finode 来源。
    Q13:
      consumed_from_D:
        key: /R247_01/slots/Q13
        type: dict
        value_short12: 8db74bb00aa7
        window:
          lines:
          - 130176
          - 130176
          five:
          - 3227
          - 1
          - 0
          - 0
          - 4d9b7b759f66
      source_window:
        lines:
        - 206
        - 208
        five:
        - 77
        - 3
        - 0
        - 4
        - d3e927e2da06
      source_symbol: vfat_add_entry
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 裁尾结果为空时构造返回。
    Q14:
      consumed_from_D:
        key: /R247_01/slots/Q14
        type: dict
        value_short12: 35aa560cf886
        window:
          lines:
          - 130177
          - 130177
          five:
          - 3362
          - 1
          - 0
          - 0
          - a3e17237ce09
      source_window:
        lines:
        - 210
        - 214
        five:
        - 190
        - 5
        - 0
        - 5
        - a4691e7cb239
      source_symbol: vfat_add_entry
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 槽数组分配与错误或构造入口的边界。
    Q15:
      consumed_from_D:
        key: /R247_01/slots/Q15
        type: dict
        value_short12: b7b3af0fc0f5
        window:
          lines:
          - 130178
          - 130178
          five:
          - 3070
          - 1
          - 0
          - 0
          - f6849bd5aeba
      source_window:
        lines:
        - 95
        - 95
        five:
        - 18
        - 1
        - 0
        - 1
        - f54f21b42178
      source_symbol: myos_vfat_create_shortname
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 短名 helper 本地结果初值。
    Q16:
      consumed_from_D:
        key: /R247_01/slots/Q16
        type: dict
        value_short12: 1ca8efa92b88
        window:
          lines:
          - 130179
          - 130179
          five:
          - 3299
          - 1
          - 0
          - 0
          - 4254c34ffa15
      source_window:
        lines:
        - 109
        - 113
        five:
        - 76
        - 5
        - 0
        - 7
        - a2d7f7cab826
      source_symbol: myos_vfat_create_shortname
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 保留函数体内注释的候选提示。
    Q17:
      consumed_from_D:
        key: /R247_01/slots/Q17
        type: dict
        value_short12: 4bf70cfa1eb6
        window:
          lines:
          - 130180
          - 130180
          five:
          - 3117
          - 1
          - 0
          - 0
          - 305b5b99edf8
      source_window:
        lines:
        - 124
        - 124
        five:
        - 17
        - 1
        - 0
        - 1
        - 4ea9c726edac
      source_symbol: myos_vfat_create_shortname
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 短名 helper 实际成功返回。
    Q18:
      consumed_from_D:
        key: /R247_01/slots/Q18
        type: dict
        value_short12: bf240952afc1
        window:
          lines:
          - 130181
          - 130181
          five:
          - 3371
          - 1
          - 0
          - 0
          - 255f8d6da094
      source_window:
        lines:
        - 149
        - 153
        five:
        - 143
        - 5
        - 0
        - 7
        - f49c20a59eda
      source_symbol: vfat_build_slots
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 短名 helper 实际调用、负值和等于 1 的两个独立分支。
    Q19:
      consumed_from_D:
        key: /R247_01/slots/Q19
        type: dict
        value_short12: 781e25acca91
        window:
          lines:
          - 130182
          - 130182
          five:
          - 3310
          - 1
          - 0
          - 0
          - 43e871615d3d
      source_window:
        lines:
        - 161
        - 164
        five:
        - 166
        - 4
        - 0
        - 4
        - cb6803a39d77
      source_symbol: vfat_build_slots
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 长槽数量和短槽定位的局部前提。
    Q20:
      consumed_from_D:
        key: /R247_01/slots/Q20
        type: dict
        value_short12: 50067656a335
        window:
          lines:
          - 130183
          - 130183
          five:
          - 3292
          - 1
          - 0
          - 0
          - 566422824ad6
      source_window:
        lines:
        - 176
        - 180
        five:
        - 97
        - 5
        - 0
        - 3
        - 69e3a4ac796a
      source_symbol: vfat_build_slots
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 长槽后转换到短项指针及计数加一。
    Q21:
      consumed_from_D:
        key: /R247_01/slots/Q21
        type: dict
        value_short12: 5d789b2090d1
        window:
          lines:
          - 130184
          - 130184
          five:
          - 4211
          - 1
          - 0
          - 0
          - 41dced615602
      source_window:
        lines:
        - 184
        - 186
        five:
        - 106
        - 3
        - 0
        - 8
        - 91039a17e99f
      source_symbol: vfat_build_slots
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 父目录创建百分秒、写时、写日传到短项。
    Q22:
      consumed_from_D:
        key: /R247_01/slots/Q22
        type: dict
        value_short12: 3618e0f7012e
        window:
          lines:
          - 130185
          - 130185
          five:
          - 4178
          - 1
          - 0
          - 0
          - b1ac0e57b899
      source_window:
        lines:
        - 187
        - 189
        five:
        - 105
        - 3
        - 0
        - 9
        - a440bca8f1a4
      source_symbol: vfat_build_slots
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 父目录创建和访问分量传到短项。
    Q23:
      consumed_from_D:
        key: /R247_01/slots/Q23
        type: dict
        value_short12: c79f4796969d
        window:
          lines:
          - 130186
          - 130186
          five:
          - 5579
          - 1
          - 0
          - 0
          - db6365adabd4
      source_window:
        lines:
        - 491
        - 494
        five:
        - 106
        - 4
        - 4
        - 4
        - bc08f4ddcc7b
      source_symbol: read_fat32_superblock
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 根私有对象四个时间半字零初态。
    Q24:
      consumed_from_D:
        key: /R247_01/slots/Q24
        type: dict
        value_short12: '355290565452'
        window:
          lines:
          - 130187
          - 130187
          five:
          - 2976
          - 1
          - 0
          - 0
          - 318c367bde05
      source_window:
        lines:
        - 192
        - 196
        five:
        - 278
        - 5
        - 0
        - 7
        - 2b021b8bb5a0
      source_symbol: fat_fill_inode
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 换时注释仅提供源文位置。
    Q25:
      consumed_from_D:
        key: /R247_01/slots/Q25
        type: dict
        value_short12: 36c63cee3b6a
        window:
          lines:
          - 130188
          - 130188
          five:
          - 3267
          - 1
          - 0
          - 0
          - 81e4b75fcc71
      source_window:
        lines:
        - 49
        - 53
        five:
        - 127
        - 5
        - 0
        - 6
        - f1e788f07620
      source_symbol: vfat_striptail_len
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 裁尾点号循环及长度返回。
    Q26:
      consumed_from_D:
        key: /R247_01/slots/Q26
        type: dict
        value_short12: 715e87215050
        window:
          lines:
          - 130189
          - 130189
          five:
          - 3371
          - 1
          - 0
          - 0
          - e7b9fd1e9800
      source_window:
        lines:
        - 192
        - 194
        five:
        - 112
        - 3
        - 0
        - 18
        - 5f23dec0f944
      source_symbol: msdos_dir_entry
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 从结构体定义闭括号确认打包边界。
    Q27:
      consumed_from_D:
        key: /R247_01/slots/Q27
        type: dict
        value_short12: 708adc14e1bc
        window:
          lines:
          - 130190
          - 130190
          five:
          - 2994
          - 1
          - 0
          - 0
          - a9b4c2c47db0
      source_window:
        lines:
        - 199
        - 203
        five:
        - 116
        - 5
        - 0
        - 3
        - 635a3c265207
      source_symbol: vfat_dir_inode_operations
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 文件作用域对象含三个真实指针绑定，其中 lookup 和 create 分别接两条旧专题链。
    Q28:
      consumed_from_D:
        key: /R247_01/slots/Q28
        type: dict
        value_short12: 8b574dfde377
        window:
          lines:
          - 130191
          - 130191
          five:
          - 5591
          - 1
          - 0
          - 0
          - f5a2cddacc14
      source_window:
        lines:
        - 485
        - 487
        five:
        - 186
        - 3
        - 3
        - 3
        - 6802d6de241b
      source_symbol: read_fat32_superblock
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 根私有索引 kmalloc 及根 finode 绑定。
    Q29:
      consumed_from_D:
        key: /R247_01/slots/Q29
        type: dict
        value_short12: 3e1875a1446f
        window:
          lines:
          - 130192
          - 130192
          five:
          - 3372
          - 1
          - 0
          - 0
          - 508531ed137e
      source_window:
        lines:
        - 214
        - 218
        five:
        - 156
        - 5
        - 0
        - 5
        - 54b23c8bcbe0
      source_symbol: vfat_add_entry
      checked_fields:
      - original_source
      - definition
      - classification
      - formal
      - old_E_label
      - old_E_fence
      - old_E_use
      - old_E_typed_entry
      - old_T_use
      - old_graph_uses
      - old_machine_count
      - purpose
      actual_use: 构造成功后添加接口实参和交接，实际持久化待原证。
  other_actual_uses:
    propagation:
      key: /R247_01/propagation
      type: dict
      value_short12: f15d810d10dd
      window:
        lines:
        - 130149
        - 130149
        five:
        - 27105
        - 1
        - 0
        - 0
        - 7fbd71a6ecd7
    document_records:
      key: /R247_01/document_records
      type: dict
      value_short12: f2b9c1ec3b13
      window:
        lines:
        - 130150
        - 130150
        five:
        - 11941
        - 1
        - 0
        - 0
        - 510816b7e223
R247_01:
  direct_record_short12: f09bb1de1a7f
  native:
    ordinal: 588
    physical: 589
    utc: '2026-12-27T17:18:39.752Z'
    sha256_short12: 129b9343734c
  obtained_at: '2026-12-28T01:18:39.466100+08:00'
  qualified_id: CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247::R247-01
  actual_role: E
  adoption247:
    source:
      named_original: ADOPT247R
      version: f8554986af3c
      origin: 具名原件
      blob: 9285c91e1afe
      five:
      - 2319
      - 36
      - 0
      - 0
      - f8554986af3c
      last:
        lines:
        - 36
        - 36
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
    signed_identity:
      task_id:
        origin:
        - ADOPT247R
        - 2
        - 2
        - 58357843a29d
        five:
        - 53
        - 1
        - 0
        - 0
        - 58357843a29d
        key: /task_id
        type: str
        value: 01a2b7d9-6e9d-79d1-87ef-4b9ad6dafbe8
        value_short12: 60e4f65f1e49
      turn_id:
        origin:
        - ADOPT247R
        - 3
        - 3
        - a4d7f06cec75
        five:
        - 53
        - 1
        - 0
        - 0
        - a4d7f06cec75
        key: /turn_id
        type: str
        value: 01a2b7d9-8263-7621-82b5-42431cdf3f6c
        value_short12: d5c5f7f16fd2
      canonical:
        origin:
        - ADOPT247R
        - 4
        - 4
        - bf9d33f97c28
        five:
        - 50
        - 1
        - 0
        - 0
        - bf9d33f97c28
        key: /canonical
        type: str
        value: MYOS2-LEAD-002-CODEX-REVIEW-247
        value_short12: df842d288edf
      signed_at:
        origin:
        - ADOPT247R
        - 30
        - 30
        - 422dc3044f4f
        five:
        - 51
        - 1
        - 0
        - 0
        - 422dc3044f4f
        key: /signed_at
        type: str
        value: '2026-12-27T22:38:53.920554+08:00'
        value_short12: b0996c974802
      adoption_by:
        origin:
        - ADOPT247R
        - 32
        - 32
        - 5f642f077ba1
        five:
        - 57
        - 1
        - 0
        - 0
        - 5f642f077ba1
        key: /adoption_by
        type: str
        value: 01a2b338-7bf8-76d3-a879-b443818f3c16
        value_short12: 0c5682e25116
      adopted_at:
        origin:
        - ADOPT247R
        - 33
        - 33
        - d8c6da631225
        five:
        - 52
        - 1
        - 0
        - 0
        - d8c6da631225
        key: /adopted_at
        type: str
        value: '2026-12-27T22:40:20.231872+08:00'
        value_short12: 84d1cb95c016
    direct:
      '8':
        origin:
        - ADOPT247R
        - 8
        - 8
        - 05387254c1ba
        five:
        - 27
        - 1
        - 0
        - 0
        - 05387254c1ba
        original: '  "recheck_p6": "29/28/1",

          '
        source_key: /recheck_p6
        value_type: str
        value: 29/28/1
        value_short12: 910cc7e2ea3e
        whole_key_window:
        - ADOPT247R
        - 8
        - 8
        - 05387254c1ba
        consumed_at: /R247_01/adoption247/direct/8
        purpose: 采用的原独审计数，单列 29/28/1。
        consumer_artifact: evidence.md
      '19':
        origin:
        - ADOPT247R
        - 19
        - 19
        - c67f6d61f2c7
        five:
        - 475
        - 1
        - 0
        - 0
        - c67f6d61f2c7
        original: '  "public_summary": "247 限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。两图 448 格、四案 112 格均与固定源码及题值吻合。29 处逐字命中，Q27 是文件级目录操作表对象初始化，独审 P6 29/28/1；首退 R247-01，D00-247 OPEN。R245-01、R245-03、R246-01 分别签闭，R245-02 维持已闭，D00-245、D00-246 均 CLOSED。U247-01 待另授真实对象链和六组字节的采用原证。独审后 142/1/97/240。",

          '
        source_key: /public_summary
        value_type: str
        value: 247 限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。两图 448 格、四案 112 格均与固定源码及题值吻合。29 处逐字命中，Q27 是文件级目录操作表对象初始化，独审 P6 29/28/1；首退 R247-01，D00-247 OPEN。R245-01、R245-03、R246-01 分别签闭，R245-02 维持已闭，D00-245、D00-246 均 CLOSED。U247-01 待另授真实对象链和六组字节的采用原证。独审后 142/1/97/240。
        value_short12: ab4361a9b332
        whole_key_window:
        - ADOPT247R
        - 19
        - 19
        - c67f6d61f2c7
        consumed_at: /R247_01/adoption247/direct/19
        purpose: 由公开摘要核旧正式退回、两图结果和独审分母。
        consumer_artifact: evidence.md
      '20':
        origin:
        - ADOPT247R
        - 20
        - 20
        - c31cdcc74160
        five:
        - 406
        - 1
        - 0
        - 0
        - c31cdcc74160
        original: '  "adoption_text": "MYOS2-A-X18 核同执行提交 2d007caa6834、六件范围、作者停笔与独审署名，采纳限定技术通过和文档退回裁定。依独审原签分别关闭 R245-01、R245-03、R246-01 和 D00-245、D00-246。保留同类定位的两份复核与无路径导航，历史原件保持冻结。Q27 按普通定位计，R247-01 和 D00-247 交 318 号合同分别补正验收。",

          '
        source_key: /adoption_text
        value_type: str
        value: MYOS2-A-X18 核同执行提交 2d007caa6834、六件范围、作者停笔与独审署名，采纳限定技术通过和文档退回裁定。依独审原签分别关闭 R245-01、R245-03、R246-01 和 D00-245、D00-246。保留同类定位的两份复核与无路径导航，历史原件保持冻结。Q27 按普通定位计，R247-01 和 D00-247 交 318 号合同分别补正验收。
        value_short12: 7c9f8b269688
        whole_key_window:
        - ADOPT247R
        - 20
        - 20
        - c31cdcc74160
        consumed_at: /R247_01/adoption247/direct/20
        purpose: 从具名采纳原话核 Q27 普通定位及两笔分别待补。
        consumer_artifact: evidence.md
      '21':
        origin:
        - ADOPT247R
        - 21
        - 21
        - a013891ae4dd
        five:
        - 22
        - 1
        - 0
        - 0
        - a013891ae4dd
        original: '  "open_questions": [

          '
        source_key: /open_questions
        value_type: list
        value:
        - R247-01 待 Q27 按普通定位登记并统一 E、M、自检及摘要的 29/28/1 口径。
        - D00-247 仅含 R247-01，当前 false。
        - U247-01 待 Owner 另授指定对象身份、六组原字节、实际采用及持久化证据。
        value_short12: 1375685e5bcf
        whole_key_window:
        - ADOPT247R
        - 21
        - 25
        - a85e7a9f7929
        consumed_at: /R247_01/adoption247/direct/21
        purpose: 保全实际数组的顺序及起始语法。
        consumer_artifact: evidence.md
      '22':
        origin:
        - ADOPT247R
        - 22
        - 22
        - b0bb5cf5bab3
        five:
        - 99
        - 1
        - 0
        - 0
        - b0bb5cf5bab3
        original: '    "R247-01 待 Q27 按普通定位登记并统一 E、M、自检及摘要的 29/28/1 口径。",

          '
        source_key: /open_questions/0
        value_type: str
        value: R247-01 待 Q27 按普通定位登记并统一 E、M、自检及摘要的 29/28/1 口径。
        value_short12: 6116f9991d76
        whole_key_window:
        - ADOPT247R
        - 22
        - 22
        - b0bb5cf5bab3
        consumed_at: /R247_01/adoption247/direct/22
        purpose: 保留 Q27 及传播更正条件。
        consumer_artifact: evidence.md
      '23':
        origin:
        - ADOPT247R
        - 23
        - 23
        - c39be8ebeb2f
        five:
        - 48
        - 1
        - 0
        - 0
        - c39be8ebeb2f
        original: '    "D00-247 仅含 R247-01，当前 false。",

          '
        source_key: /open_questions/1
        value_type: str
        value: D00-247 仅含 R247-01，当前 false。
        value_short12: 7cd32c6141c8
        whole_key_window:
        - ADOPT247R
        - 23
        - 23
        - c39be8ebeb2f
        consumed_at: /R247_01/adoption247/direct/23
        purpose: 独立追溯 D00-247 的单员 false。
        consumer_artifact: evidence.md
    combined:
      origin:
      - ADOPT247R
      - 19
      - 23
      - 49ff768e2f6d
      five:
      - 1050
      - 5
      - 0
      - 0
      - 49ff768e2f6d
      original: "  \"public_summary\": \"247 限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。两图 448 格、四案 112 格均与固定源码及题值吻合。29 处逐字命中，Q27 是文件级目录操作表对象初始化，独审 P6 29/28/1；首退 R247-01，D00-247 OPEN。R245-01、R245-03、R246-01 分别签闭，R245-02 维持已闭，D00-245、D00-246 均 CLOSED。U247-01 待另授真实对象链和六组字节的采用原证。独审后 142/1/97/240。\",\n  \"adoption_text\": \"MYOS2-A-X18 核同执行提交 2d007caa6834、六件范围、作者停笔与独审署名，采纳限定技术通过和文档退回裁定。依独审原签分别关闭 R245-01、R245-03、R246-01 和 D00-245、D00-246。保留同类定位的两份复核与无路径导航，历史原件保持冻结。Q27 按普通定位计，R247-01 和 D00-247 交 318 号合同分别补正验收。\",\n  \"open_questions\": [\n    \"R247-01 待 Q27 按普通定位登记并统一 E、M、自检及摘要的 29/28/1 口径。\",\n    \"D00-247 仅含 R247-01，当前 false。\",\n"
    policy: L21 开头及其完整有序数组分别保存；指定实物窗止于 L23。
  slots:
    Q01:
      original_source:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 178
          - 179
          five:
          - 90
          - 2
          - 0
          - 16
          - 3bbdfc0958a1
        symbol: msdos_dir_entry
        bytes_with_LF: "\t\t__u8\tctime_cs;\t\t\t/* Creation time, centiseconds (0-199)\n\t\t\t\t\t\t\t\t\t\t-DIR_CrtTimeTenth- */\n"
      definition:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 171
          - 194
          five:
          - 855
          - 24
          - 0
          - 184
          - 0ed85007d176
        braces:
        - 171
        - 194
      classification: STRUCT_TYPE_DEFINITION
      formal: true
      old_E_label:
        origin:
        - E247
        - 8155
        - 8155
        - 729097537c4f
        five:
        - 67
        - 1
        - 0
        - 0
        - 729097537c4f
        visible_label: '⟦VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8157
        - 8158
        - 3bbdfc0958a1
        five:
        - 90
        - 2
        - 0
        - 16
        - 3bbdfc0958a1
      old_E_use:
        origin:
        - E247
        - 8161
        - 8161
        - 0fba776f37ce
        five:
        - 174
        - 1
        - 0
        - 0
        - 0fba776f37ce
        original: '含尾五数 [90,2,0,16,"3bbdfc0958a1"]。ctime_cs 声明为 __u8，注释是 0–199，槽内 +13。普通例比较原值。 T 的消费位置为 T247.L1140/40e0236f7297。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 6989
        - 7037
        - df440a135688
        five:
        - 897
        - 49
        - 0
        - 0
        - df440a135688
        key: /source_quote_index/Q01
        type: dict
        value:
          path: mykernel/include/uapi/linux/msdos_fs.h
          symbol: msdos_dir_entry
          branch: time
          pin: a039d9803ade
          blob: bab4f2fcbc97
          file:
          - 7817
          - 215
          - 0
          - 949
          - fb6501783613
          window:
          - 178
          - 179
          - 3bbdfc0958a1
          window_five:
          - 90
          - 2
          - 0
          - 16
          - 3bbdfc0958a1
          claim_and_typed_use: ctime_cs 声明为 __u8，注释是 0–199，槽内 +13。普通例比较原值。
          t_consumer:
          - T247
          - 1140
          - 1140
          - 40e0236f7297
          edge_definition_consumers:
            A247:
              E02:
              - 445
              - 445
              - f60a644ba902
              E09:
              - 452
              - 452
              - 70857abe2bd9
            B247:
              E02:
              - 463
              - 463
              - e41831e720d4
              E09:
              - 582
              - 582
              - 9d2565f66d44
          provenance_kind: definition_window
        value_short12: 498bfd72f077
      old_T_use:
        origin:
        - T247
        - 1140
        - 1140
        - 40e0236f7297
        five:
        - 133
        - 1
        - 0
        - 0
        - 40e0236f7297
        original: '| Q01 | ctime_cs 声明为 __u8，注释是 0–199，槽内 +13。普通例比较原值。 | U.L178–179/3bbdfc0958a1 | E02, E09 |

          '
      old_graph_uses:
        A247:
          E02:
            origin:
            - A247
            - 445
            - 445
            - f60a644ba902
            direction:
            - tmpde_ctime_cs
            - looked_private_create_time_cs
            ordered:
            - E01
            - ctime_cs
          E09:
            origin:
            - A247
            - 452
            - 452
            - 70857abe2bd9
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
        B247:
          E02:
            origin:
            - B247
            - 463
            - 463
            - e41831e720d4
            direction:
            - tmpde_ctime_cs
            - looked_private_create_time_cs
            ordered:
            - E01
            - ctime_cs
          E09:
            origin:
            - B247
            - 582
            - 582
            - 9d2565f66d44
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q01
        type: dict
        value:
          actual_E_label: 8155
          actual_E_fenced_lines:
          - 8157
          - 8158
          source:
          - 178
          - 179
          - 3bbdfc0958a1
          t_consumer:
          - T247
          - 1140
          - 1140
          - 40e0236f7297
          edge_definitions:
            A247:
              E02:
              - 445
              - 445
              - f60a644ba902
              E09:
              - 452
              - 452
              - 70857abe2bd9
            B247:
              E02:
              - 463
              - 463
              - e41831e720d4
              E09:
              - 582
              - 582
              - 9d2565f66d44
        value_short12: 7b482dd77030
        exact_value_bytes:
        - 2238
        - 2541
        exact_value_five:
        - 303
        - 0
        - 0
        - 0
        - 7b482dd77030
      purpose: 短目录名创建百分秒的字节成员和单位。
    Q02:
      original_source:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 180
          - 183
          five:
          - 126
          - 4
          - 0
          - 34
          - 04ff63afade3
        symbol: msdos_dir_entry
        bytes_with_LF: "\t\t__le16\tctime;\t\t\t\t/* Creation time\n\t\t\t\t\t\t\t\t\t\t-DIR_CrtTime- */\n\t\t__le16\tcdate;\t\t\t\t/* Creation date\n\t\t\t\t\t\t\t\t\t\t-DIR_CrtDate- */\n"
      definition:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 171
          - 194
          five:
          - 855
          - 24
          - 0
          - 184
          - 0ed85007d176
        braces:
        - 171
        - 194
      classification: STRUCT_TYPE_DEFINITION
      formal: true
      old_E_label:
        origin:
        - E247
        - 8165
        - 8165
        - 729097537c4f
        five:
        - 67
        - 1
        - 0
        - 0
        - 729097537c4f
        visible_label: '⟦VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8167
        - 8170
        - 04ff63afade3
        five:
        - 126
        - 4
        - 0
        - 34
        - 04ff63afade3
      old_E_use:
        origin:
        - E247
        - 8173
        - 8173
        - a9dddd8db44a
        five:
        - 175
        - 1
        - 0
        - 0
        - a9dddd8db44a
        original: '含尾五数 [126,4,0,34,"04ff63afade3"]。ctime 和 cdate 均为 __le16，槽内分别 +14 与 +16。具体去向看赋值。 T 的消费位置为 T247.L1141/24c2677b498b。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7037
        - 7101
        - d61733a0b7b2
        five:
        - 1182
        - 65
        - 0
        - 0
        - d61733a0b7b2
        key: /source_quote_index/Q02
        type: dict
        value:
          path: mykernel/include/uapi/linux/msdos_fs.h
          symbol: msdos_dir_entry
          branch: time
          pin: a039d9803ade
          blob: bab4f2fcbc97
          file:
          - 7817
          - 215
          - 0
          - 949
          - fb6501783613
          window:
          - 180
          - 183
          - 04ff63afade3
          window_five:
          - 126
          - 4
          - 0
          - 34
          - 04ff63afade3
          claim_and_typed_use: ctime 和 cdate 均为 __le16，槽内分别 +14 与 +16。具体去向看赋值。
          t_consumer:
          - T247
          - 1141
          - 1141
          - 24c2677b498b
          edge_definition_consumers:
            A247:
              E03:
              - 446
              - 446
              - 8c56e43a56df
              E04:
              - 447
              - 447
              - d5fbead196d3
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
            B247:
              E03:
              - 480
              - 480
              - b806670b1a5e
              E04:
              - 497
              - 497
              - 935db1c01bab
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
          provenance_kind: definition_window
        value_short12: 90e02e74203f
      old_T_use:
        origin:
        - T247
        - 1141
        - 1141
        - 24c2677b498b
        five:
        - 143
        - 1
        - 0
        - 0
        - 24c2677b498b
        original: '| Q02 | ctime 和 cdate 均为 __le16，槽内分别 +14 与 +16。具体去向看赋值。 | U.L180–183/04ff63afade3 | E03, E04, E12, E13 |

          '
      old_graph_uses:
        A247:
          E03:
            origin:
            - A247
            - 446
            - 446
            - 8c56e43a56df
            direction:
            - tmpde_ctime
            - looked_private_create_date
            ordered:
            - E01
            - ctime
          E04:
            origin:
            - A247
            - 447
            - 447
            - d5fbead196d3
            direction:
            - tmpde_cdate
            - looked_private_create_time
            ordered:
            - E01
            - cdate
          E12:
            origin:
            - A247
            - 455
            - 455
            - 100a5a237e0d
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - A247
            - 456
            - 456
            - e47357058e37
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
        B247:
          E03:
            origin:
            - B247
            - 480
            - 480
            - b806670b1a5e
            direction:
            - tmpde_ctime
            - looked_private_create_date
            ordered:
            - E01
            - ctime
          E04:
            origin:
            - B247
            - 497
            - 497
            - 935db1c01bab
            direction:
            - tmpde_cdate
            - looked_private_create_time
            ordered:
            - E01
            - cdate
          E12:
            origin:
            - B247
            - 633
            - 633
            - 2520cd73c136
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - B247
            - 650
            - 650
            - 88d7d813c948
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q02
        type: dict
        value:
          actual_E_label: 8165
          actual_E_fenced_lines:
          - 8167
          - 8170
          source:
          - 180
          - 183
          - 04ff63afade3
          t_consumer:
          - T247
          - 1141
          - 1141
          - 24c2677b498b
          edge_definitions:
            A247:
              E03:
              - 446
              - 446
              - 8c56e43a56df
              E04:
              - 447
              - 447
              - d5fbead196d3
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
            B247:
              E03:
              - 480
              - 480
              - b806670b1a5e
              E04:
              - 497
              - 497
              - 935db1c01bab
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
        value_short12: 906357beb0b3
        exact_value_bytes:
        - 2548
        - 2975
        exact_value_five:
        - 427
        - 0
        - 0
        - 0
        - 906357beb0b3
      purpose: 短项创建时间与日期的两个小端半字。
    Q03:
      original_source:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 184
          - 185
          five:
          - 70
          - 2
          - 0
          - 17
          - 42d72355e561
        symbol: msdos_dir_entry
        bytes_with_LF: "\t\t__le16\tadate;\t\t\t\t/* Last access date\n\t\t\t\t\t\t\t\t\t\t-DIR_LastAccDate- */\n"
      definition:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 171
          - 194
          five:
          - 855
          - 24
          - 0
          - 184
          - 0ed85007d176
        braces:
        - 171
        - 194
      classification: STRUCT_TYPE_DEFINITION
      formal: true
      old_E_label:
        origin:
        - E247
        - 8177
        - 8177
        - 729097537c4f
        five:
        - 67
        - 1
        - 0
        - 0
        - 729097537c4f
        visible_label: '⟦VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8179
        - 8180
        - 42d72355e561
        five:
        - 70
        - 2
        - 0
        - 17
        - 42d72355e561
      old_E_use:
        origin:
        - E247
        - 8183
        - 8183
        - 8d6efdb3d530
        five:
        - 162
        - 1
        - 0
        - 0
        - 8d6efdb3d530
        original: '含尾五数 [70,2,0,17,"42d72355e561"]。adate 为 __le16，槽内 +18。访问日期在两路按同名传递。 T 的消费位置为 T247.L1142/2caebe5a8fbd。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7101
        - 7149
        - f699b9bcd85d
        five:
        - 885
        - 49
        - 0
        - 0
        - f699b9bcd85d
        key: /source_quote_index/Q03
        type: dict
        value:
          path: mykernel/include/uapi/linux/msdos_fs.h
          symbol: msdos_dir_entry
          branch: time
          pin: a039d9803ade
          blob: bab4f2fcbc97
          file:
          - 7817
          - 215
          - 0
          - 949
          - fb6501783613
          window:
          - 184
          - 185
          - 42d72355e561
          window_five:
          - 70
          - 2
          - 0
          - 17
          - 42d72355e561
          claim_and_typed_use: adate 为 __le16，槽内 +18。访问日期在两路按同名传递。
          t_consumer:
          - T247
          - 1142
          - 1142
          - 2caebe5a8fbd
          edge_definition_consumers:
            A247:
              E07:
              - 450
              - 450
              - c8592b9051a8
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E07:
              - 548
              - 548
              - 39f1321f096f
              E14:
              - 667
              - 667
              - 3717d9030a7c
          provenance_kind: definition_window
        value_short12: 09c1676c9896
      old_T_use:
        origin:
        - T247
        - 1142
        - 1142
        - 2caebe5a8fbd
        five:
        - 121
        - 1
        - 0
        - 0
        - 2caebe5a8fbd
        original: '| Q03 | adate 为 __le16，槽内 +18。访问日期在两路按同名传递。 | U.L184–185/42d72355e561 | E07, E14 |

          '
      old_graph_uses:
        A247:
          E07:
            origin:
            - A247
            - 450
            - 450
            - c8592b9051a8
            direction:
            - tmpde_adate
            - looked_private_access_date
            ordered:
            - E01
            - adate
          E14:
            origin:
            - A247
            - 457
            - 457
            - b62c8da001a7
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
        B247:
          E07:
            origin:
            - B247
            - 548
            - 548
            - 39f1321f096f
            direction:
            - tmpde_adate
            - looked_private_access_date
            ordered:
            - E01
            - adate
          E14:
            origin:
            - B247
            - 667
            - 667
            - 3717d9030a7c
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q03
        type: dict
        value:
          actual_E_label: 8177
          actual_E_fenced_lines:
          - 8179
          - 8180
          source:
          - 184
          - 185
          - 42d72355e561
          t_consumer:
          - T247
          - 1142
          - 1142
          - 2caebe5a8fbd
          edge_definitions:
            A247:
              E07:
              - 450
              - 450
              - c8592b9051a8
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E07:
              - 548
              - 548
              - 39f1321f096f
              E14:
              - 667
              - 667
              - 3717d9030a7c
        value_short12: 1b565cd50da0
        exact_value_bytes:
        - 2982
        - 3285
        exact_value_five:
        - 303
        - 0
        - 0
        - 0
        - 1b565cd50da0
      purpose: 短项访问日期半字。
    Q04:
      original_source:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 188
          - 191
          five:
          - 135
          - 4
          - 0
          - 34
          - fa6d10f0976f
        symbol: msdos_dir_entry
        bytes_with_LF: "\t\t__le16\ttime,date,start;\t/* time, date and first cluster\n\t\t\t\t\t\t\t\t\t\t-DIR_WrtTime-\n\t\t\t\t\t\t\t\t\t\t-DIR_WrtDate-\n\t\t\t\t\t\t\t\t\t\t-DIR_FstClusLO- */\n"
      definition:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 171
          - 194
          five:
          - 855
          - 24
          - 0
          - 184
          - 0ed85007d176
        braces:
        - 171
        - 194
      classification: STRUCT_TYPE_DEFINITION
      formal: true
      old_E_label:
        origin:
        - E247
        - 8187
        - 8187
        - 729097537c4f
        five:
        - 67
        - 1
        - 0
        - 0
        - 729097537c4f
        visible_label: '⟦VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8189
        - 8192
        - fa6d10f0976f
        five:
        - 135
        - 4
        - 0
        - 34
        - fa6d10f0976f
      old_E_use:
        origin:
        - E247
        - 8195
        - 8195
        - 8979ecf70e0b
        five:
        - 194
        - 1
        - 0
        - 0
        - 8979ecf70e0b
        original: '含尾五数 [135,4,0,34,"fa6d10f0976f"]。time、date、start 的同一声明和跨行注释均保留。前二者 __le16，槽内 +22 与 +24。 T 的消费位置为 T247.L1143/4fdb99e6a716。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7149
        - 7213
        - c6bfb59e8e4c
        five:
        - 1201
        - 65
        - 0
        - 0
        - c6bfb59e8e4c
        key: /source_quote_index/Q04
        type: dict
        value:
          path: mykernel/include/uapi/linux/msdos_fs.h
          symbol: msdos_dir_entry
          branch: time
          pin: a039d9803ade
          blob: bab4f2fcbc97
          file:
          - 7817
          - 215
          - 0
          - 949
          - fb6501783613
          window:
          - 188
          - 191
          - fa6d10f0976f
          window_five:
          - 135
          - 4
          - 0
          - 34
          - fa6d10f0976f
          claim_and_typed_use: time、date、start 的同一声明和跨行注释均保留。前二者 __le16，槽内 +22 与 +24。
          t_consumer:
          - T247
          - 1143
          - 1143
          - 4fdb99e6a716
          edge_definition_consumers:
            A247:
              E05:
              - 448
              - 448
              - c8893328c448
              E06:
              - 449
              - 449
              - 7c1966f1bdcb
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
            B247:
              E05:
              - 514
              - 514
              - 7b5ef163627f
              E06:
              - 531
              - 531
              - 8fc7b21cbe8e
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
          provenance_kind: definition_window
        value_short12: 44f7b9e1d047
      old_T_use:
        origin:
        - T247
        - 1143
        - 1143
        - 4fdb99e6a716
        five:
        - 162
        - 1
        - 0
        - 0
        - 4fdb99e6a716
        original: '| Q04 | time、date、start 的同一声明和跨行注释均保留。前二者 __le16，槽内 +22 与 +24。 | U.L188–191/fa6d10f0976f | E05, E06, E10, E11 |

          '
      old_graph_uses:
        A247:
          E05:
            origin:
            - A247
            - 448
            - 448
            - c8893328c448
            direction:
            - tmpde_time
            - looked_private_write_date
            ordered:
            - E01
            - time
          E06:
            origin:
            - A247
            - 449
            - 449
            - 7c1966f1bdcb
            direction:
            - tmpde_date
            - looked_private_write_time
            ordered:
            - E01
            - date
          E10:
            origin:
            - A247
            - 453
            - 453
            - 0bb73a82ccc1
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - A247
            - 454
            - 454
            - 2e702a68f9f4
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
        B247:
          E05:
            origin:
            - B247
            - 514
            - 514
            - 7b5ef163627f
            direction:
            - tmpde_time
            - looked_private_write_date
            ordered:
            - E01
            - time
          E06:
            origin:
            - B247
            - 531
            - 531
            - 8fc7b21cbe8e
            direction:
            - tmpde_date
            - looked_private_write_time
            ordered:
            - E01
            - date
          E10:
            origin:
            - B247
            - 599
            - 599
            - 394b956cf022
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - B247
            - 616
            - 616
            - 9f58b7783b70
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q04
        type: dict
        value:
          actual_E_label: 8187
          actual_E_fenced_lines:
          - 8189
          - 8192
          source:
          - 188
          - 191
          - fa6d10f0976f
          t_consumer:
          - T247
          - 1143
          - 1143
          - 4fdb99e6a716
          edge_definitions:
            A247:
              E05:
              - 448
              - 448
              - c8893328c448
              E06:
              - 449
              - 449
              - 7c1966f1bdcb
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
            B247:
              E05:
              - 514
              - 514
              - 7b5ef163627f
              E06:
              - 531
              - 531
              - 8fc7b21cbe8e
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
        value_short12: 8fe887d22c3e
        exact_value_bytes:
        - 3292
        - 3719
        exact_value_five:
        - 427
        - 0
        - 0
        - 0
        - 8fe887d22c3e
      purpose: 原项修改时间、日期和簇低半字顺序。
    Q05:
      original_source:
        path: mykernel/include/linux/fs/fat32.h
        version: a039d9803ade
        blob: f03f3c0c1ec7
        five:
        - 4376
        - 180
        - 180
        - 315
        - 663bc705798b
        last:
          lines:
          - 180
          - 180
          five:
          - 24
          - 1
          - 1
          - 0
          - a0ac8b2774a5
        window:
          lines:
          - 116
          - 118
          five:
          - 62
          - 3
          - 3
          - 9
          - e2e3f2a3c935
        symbol: FAT32_inode_info
        bytes_with_LF: "\t\tu8\tcreate_time_cs;\r\n\t\tu16\tcreate_date;\r\n\t\tu16\tcreate_time;\r\n"
      definition:
        path: mykernel/include/linux/fs/fat32.h
        version: a039d9803ade
        blob: f03f3c0c1ec7
        five:
        - 4376
        - 180
        - 180
        - 315
        - 663bc705798b
        last:
          lines:
          - 180
          - 180
          five:
          - 24
          - 1
          - 1
          - 0
          - a0ac8b2774a5
        window:
          lines:
          - 106
          - 124
          five:
          - 478
          - 19
          - 19
          - 43
          - 2ff32eca3690
        braces:
        - 107
        - 124
      classification: STRUCT_TYPE_DEFINITION
      formal: true
      old_E_label:
        origin:
        - E247
        - 8199
        - 8199
        - 0ba1e9a285a1
        five:
        - 63
        - 1
        - 0
        - 0
        - 0ba1e9a285a1
        visible_label: '⟦VERIFIED mykernel/include/linux/fs/fat32.h::FAT32_inode_info]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8201
        - 8203
        - e2e3f2a3c935
        five:
        - 62
        - 3
        - 3
        - 9
        - e2e3f2a3c935
      old_E_use:
        origin:
        - E247
        - 8206
        - 8206
        - f6d3d45820bc
        five:
        - 172
        - 1
        - 0
        - 0
        - f6d3d45820bc
        original: '含尾五数 [62,3,3,9,"e2e3f2a3c935"]。私有 create_time_cs:u8、create_date:u16、create_time:u16 按字段名定位。 T 的消费位置为 T247.L1144/c6a59eb66e2d。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7213
        - 7257
        - 2d228f0f378a
        five:
        - 849
        - 45
        - 0
        - 0
        - 2d228f0f378a
        key: /source_quote_index/Q05
        type: dict
        value:
          path: mykernel/include/linux/fs/fat32.h
          symbol: FAT32_inode_info
          branch: time
          pin: a039d9803ade
          blob: f03f3c0c1ec7
          file:
          - 4376
          - 180
          - 180
          - 315
          - 663bc705798b
          window:
          - 116
          - 118
          - e2e3f2a3c935
          window_five:
          - 62
          - 3
          - 3
          - 9
          - e2e3f2a3c935
          claim_and_typed_use: 私有 create_time_cs:u8、create_date:u16、create_time:u16 按字段名定位。
          t_consumer:
          - T247
          - 1144
          - 1144
          - c6a59eb66e2d
          edge_definition_consumers:
            A247:
              E02:
              - 445
              - 445
              - f60a644ba902
              E03:
              - 446
              - 446
              - 8c56e43a56df
              E04:
              - 447
              - 447
              - d5fbead196d3
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
            B247:
              E02:
              - 463
              - 463
              - e41831e720d4
              E03:
              - 480
              - 480
              - b806670b1a5e
              E04:
              - 497
              - 497
              - 935db1c01bab
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
          provenance_kind: definition_window
        value_short12: 841d33ca06aa
      old_T_use:
        origin:
        - T247
        - 1144
        - 1144
        - c6a59eb66e2d
        five:
        - 152
        - 1
        - 0
        - 0
        - c6a59eb66e2d
        original: '| Q05 | 私有 create_time_cs:u8、create_date:u16、create_time:u16 按字段名定位。 | F.L116–118/e2e3f2a3c935 | E02, E03, E04, E09, E12, E13 |

          '
      old_graph_uses:
        A247:
          E02:
            origin:
            - A247
            - 445
            - 445
            - f60a644ba902
            direction:
            - tmpde_ctime_cs
            - looked_private_create_time_cs
            ordered:
            - E01
            - ctime_cs
          E03:
            origin:
            - A247
            - 446
            - 446
            - 8c56e43a56df
            direction:
            - tmpde_ctime
            - looked_private_create_date
            ordered:
            - E01
            - ctime
          E04:
            origin:
            - A247
            - 447
            - 447
            - d5fbead196d3
            direction:
            - tmpde_cdate
            - looked_private_create_time
            ordered:
            - E01
            - cdate
          E09:
            origin:
            - A247
            - 452
            - 452
            - 70857abe2bd9
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E12:
            origin:
            - A247
            - 455
            - 455
            - 100a5a237e0d
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - A247
            - 456
            - 456
            - e47357058e37
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
        B247:
          E02:
            origin:
            - B247
            - 463
            - 463
            - e41831e720d4
            direction:
            - tmpde_ctime_cs
            - looked_private_create_time_cs
            ordered:
            - E01
            - ctime_cs
          E03:
            origin:
            - B247
            - 480
            - 480
            - b806670b1a5e
            direction:
            - tmpde_ctime
            - looked_private_create_date
            ordered:
            - E01
            - ctime
          E04:
            origin:
            - B247
            - 497
            - 497
            - 935db1c01bab
            direction:
            - tmpde_cdate
            - looked_private_create_time
            ordered:
            - E01
            - cdate
          E09:
            origin:
            - B247
            - 582
            - 582
            - 9d2565f66d44
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E12:
            origin:
            - B247
            - 633
            - 633
            - 2520cd73c136
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - B247
            - 650
            - 650
            - 88d7d813c948
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q05
        type: dict
        value:
          actual_E_label: 8199
          actual_E_fenced_lines:
          - 8201
          - 8203
          source:
          - 116
          - 118
          - e2e3f2a3c935
          t_consumer:
          - T247
          - 1144
          - 1144
          - c6a59eb66e2d
          edge_definitions:
            A247:
              E02:
              - 445
              - 445
              - f60a644ba902
              E03:
              - 446
              - 446
              - 8c56e43a56df
              E04:
              - 447
              - 447
              - d5fbead196d3
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
            B247:
              E02:
              - 463
              - 463
              - e41831e720d4
              E03:
              - 480
              - 480
              - b806670b1a5e
              E04:
              - 497
              - 497
              - 935db1c01bab
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
        value_short12: 29c8baa175fd
        exact_value_bytes:
        - 3726
        - 4277
        exact_value_five:
        - 551
        - 0
        - 0
        - 0
        - 29c8baa175fd
      purpose: 私有 inode 的创建百分秒、日期和时间顺序及宽度。
    Q06:
      original_source:
        path: mykernel/include/linux/fs/fat32.h
        version: a039d9803ade
        blob: f03f3c0c1ec7
        five:
        - 4376
        - 180
        - 180
        - 315
        - 663bc705798b
        last:
          lines:
          - 180
          - 180
          five:
          - 24
          - 1
          - 1
          - 0
          - a0ac8b2774a5
        window:
          lines:
          - 120
          - 123
          five:
          - 60
          - 4
          - 4
          - 9
          - 8ec921ad2aab
        symbol: FAT32_inode_info
        bytes_with_LF: "\t\tu16\twrite_date;\r\n\t\tu16\twrite_time;\r\n\r\n\t\tu16\taccess_date;\r\n"
      definition:
        path: mykernel/include/linux/fs/fat32.h
        version: a039d9803ade
        blob: f03f3c0c1ec7
        five:
        - 4376
        - 180
        - 180
        - 315
        - 663bc705798b
        last:
          lines:
          - 180
          - 180
          five:
          - 24
          - 1
          - 1
          - 0
          - a0ac8b2774a5
        window:
          lines:
          - 106
          - 124
          five:
          - 478
          - 19
          - 19
          - 43
          - 2ff32eca3690
        braces:
        - 107
        - 124
      classification: STRUCT_TYPE_DEFINITION
      formal: true
      old_E_label:
        origin:
        - E247
        - 8210
        - 8210
        - 0ba1e9a285a1
        five:
        - 63
        - 1
        - 0
        - 0
        - 0ba1e9a285a1
        visible_label: '⟦VERIFIED mykernel/include/linux/fs/fat32.h::FAT32_inode_info]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8212
        - 8215
        - 8ec921ad2aab
        five:
        - 60
        - 4
        - 4
        - 9
        - 8ec921ad2aab
      old_E_use:
        origin:
        - E247
        - 8218
        - 8218
        - d8d4fd2ce928
        five:
        - 150
        - 1
        - 0
        - 0
        - d8d4fd2ce928
        original: '含尾五数 [60,4,4,9,"8ec921ad2aab"]。私有 write_date、write_time 和 access_date 均为 u16。 T 的消费位置为 T247.L1145/edc2dc854858。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7257
        - 7301
        - 54fc5bdab955
        five:
        - 827
        - 45
        - 0
        - 0
        - 54fc5bdab955
        key: /source_quote_index/Q06
        type: dict
        value:
          path: mykernel/include/linux/fs/fat32.h
          symbol: FAT32_inode_info
          branch: time
          pin: a039d9803ade
          blob: f03f3c0c1ec7
          file:
          - 4376
          - 180
          - 180
          - 315
          - 663bc705798b
          window:
          - 120
          - 123
          - 8ec921ad2aab
          window_five:
          - 60
          - 4
          - 4
          - 9
          - 8ec921ad2aab
          claim_and_typed_use: 私有 write_date、write_time 和 access_date 均为 u16。
          t_consumer:
          - T247
          - 1145
          - 1145
          - edc2dc854858
          edge_definition_consumers:
            A247:
              E05:
              - 448
              - 448
              - c8893328c448
              E06:
              - 449
              - 449
              - 7c1966f1bdcb
              E07:
              - 450
              - 450
              - c8592b9051a8
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E05:
              - 514
              - 514
              - 7b5ef163627f
              E06:
              - 531
              - 531
              - 8fc7b21cbe8e
              E07:
              - 548
              - 548
              - 39f1321f096f
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
              E14:
              - 667
              - 667
              - 3717d9030a7c
          provenance_kind: definition_window
        value_short12: 6351e7226ad5
      old_T_use:
        origin:
        - T247
        - 1145
        - 1145
        - edc2dc854858
        five:
        - 130
        - 1
        - 0
        - 0
        - edc2dc854858
        original: '| Q06 | 私有 write_date、write_time 和 access_date 均为 u16。 | F.L120–123/8ec921ad2aab | E05, E06, E07, E10, E11, E14 |

          '
      old_graph_uses:
        A247:
          E05:
            origin:
            - A247
            - 448
            - 448
            - c8893328c448
            direction:
            - tmpde_time
            - looked_private_write_date
            ordered:
            - E01
            - time
          E06:
            origin:
            - A247
            - 449
            - 449
            - 7c1966f1bdcb
            direction:
            - tmpde_date
            - looked_private_write_time
            ordered:
            - E01
            - date
          E07:
            origin:
            - A247
            - 450
            - 450
            - c8592b9051a8
            direction:
            - tmpde_adate
            - looked_private_access_date
            ordered:
            - E01
            - adate
          E10:
            origin:
            - A247
            - 453
            - 453
            - 0bb73a82ccc1
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - A247
            - 454
            - 454
            - 2e702a68f9f4
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
          E14:
            origin:
            - A247
            - 457
            - 457
            - b62c8da001a7
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
        B247:
          E05:
            origin:
            - B247
            - 514
            - 514
            - 7b5ef163627f
            direction:
            - tmpde_time
            - looked_private_write_date
            ordered:
            - E01
            - time
          E06:
            origin:
            - B247
            - 531
            - 531
            - 8fc7b21cbe8e
            direction:
            - tmpde_date
            - looked_private_write_time
            ordered:
            - E01
            - date
          E07:
            origin:
            - B247
            - 548
            - 548
            - 39f1321f096f
            direction:
            - tmpde_adate
            - looked_private_access_date
            ordered:
            - E01
            - adate
          E10:
            origin:
            - B247
            - 599
            - 599
            - 394b956cf022
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - B247
            - 616
            - 616
            - 9f58b7783b70
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
          E14:
            origin:
            - B247
            - 667
            - 667
            - 3717d9030a7c
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q06
        type: dict
        value:
          actual_E_label: 8210
          actual_E_fenced_lines:
          - 8212
          - 8215
          source:
          - 120
          - 123
          - 8ec921ad2aab
          t_consumer:
          - T247
          - 1145
          - 1145
          - edc2dc854858
          edge_definitions:
            A247:
              E05:
              - 448
              - 448
              - c8893328c448
              E06:
              - 449
              - 449
              - 7c1966f1bdcb
              E07:
              - 450
              - 450
              - c8592b9051a8
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E05:
              - 514
              - 514
              - 7b5ef163627f
              E06:
              - 531
              - 531
              - 8fc7b21cbe8e
              E07:
              - 548
              - 548
              - 39f1321f096f
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
              E14:
              - 667
              - 667
              - 3717d9030a7c
        value_short12: bc27d06a2ce8
        exact_value_bytes:
        - 4284
        - 4835
        exact_value_five:
        - 551
        - 0
        - 0
        - 0
        - bc27d06a2ce8
      purpose: 私有 inode 修改和访问字段。
    Q07:
      original_source:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 58
          - 61
          five:
          - 67
          - 4
          - 0
          - 6
          - acb4a1dc6cd8
        symbol: FAT32_lookup
        bytes_with_LF: "\tif (IS_ERR(tmpde))\n\t{\n\t\tdest_dentry = NULL;\n\t\tgoto ent_not_found;\n"
      definition:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 14
          - 96
          five:
          - 2354
          - 83
          - 0
          - 121
          - 0397acfb05e2
        braces:
        - 15
        - 96
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8222
        - 8222
        - 952b1d7faa6e
        five:
        - 60
        - 1
        - 0
        - 0
        - 952b1d7faa6e
        visible_label: '⟦VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8224
        - 8227
        - acb4a1dc6cd8
        five:
        - 67
        - 4
        - 0
        - 6
        - acb4a1dc6cd8
      old_E_use:
        origin:
        - E247
        - 8230
        - 8230
        - 80e133572963
        five:
        - 152
        - 1
        - 0
        - 0
        - 80e133572963
        original: '含尾五数 [67,4,0,6,"acb4a1dc6cd8"]。IS_ERR(tmpde) 时置 dest_dentry 为空并转 ent_not_found。 T 的消费位置为 T247.L1146/89862c68ea66。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7301
        - 7341
        - 3a32d05feea3
        five:
        - 724
        - 41
        - 0
        - 0
        - 3a32d05feea3
        key: /source_quote_index/Q07
        type: dict
        value:
          path: mykernel/fs/fat/myos_fat32_namei.c
          symbol: FAT32_lookup
          branch: time
          pin: a039d9803ade
          blob: 9b834043d7c7
          file:
          - 5258
          - 208
          - 0
          - 210
          - 0101e46d0637
          window:
          - 58
          - 61
          - acb4a1dc6cd8
          window_five:
          - 67
          - 4
          - 0
          - 6
          - acb4a1dc6cd8
          claim_and_typed_use: IS_ERR(tmpde) 时置 dest_dentry 为空并转 ent_not_found。
          t_consumer:
          - T247
          - 1146
          - 1146
          - 89862c68ea66
          edge_definition_consumers:
            A247:
              E01:
              - 444
              - 444
              - b67f5183dcd9
            B247:
              E01:
              - 446
              - 446
              - 62a07e6345f7
          provenance_kind: definition_window
        value_short12: b3e7a19f41c2
      old_T_use:
        origin:
        - T247
        - 1146
        - 1146
        - 89862c68ea66
        five:
        - 105
        - 1
        - 0
        - 0
        - 89862c68ea66
        original: '| Q07 | IS_ERR(tmpde) 时置 dest_dentry 为空并转 ent_not_found。 | L.L58–61/acb4a1dc6cd8 | E01 |

          '
      old_graph_uses:
        A247:
          E01:
            origin:
            - A247
            - 444
            - 444
            - b67f5183dcd9
            direction:
            - lookup_attempt
            - looked_inode
            ordered:
            - entry
            - inode
        B247:
          E01:
            origin:
            - B247
            - 446
            - 446
            - 62a07e6345f7
            direction:
            - lookup_attempt
            - looked_inode
            ordered:
            - entry
            - inode
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q07
        type: dict
        value:
          actual_E_label: 8222
          actual_E_fenced_lines:
          - 8224
          - 8227
          source:
          - 58
          - 61
          - acb4a1dc6cd8
          t_consumer:
          - T247
          - 1146
          - 1146
          - 89862c68ea66
          edge_definitions:
            A247:
              E01:
              - 444
              - 444
              - b67f5183dcd9
            B247:
              E01:
              - 446
              - 446
              - 62a07e6345f7
        value_short12: 04208aa74af2
        exact_value_bytes:
        - 4842
        - 5081
        exact_value_five:
        - 239
        - 0
        - 0
        - 0
        - 04208aa74af2
      purpose: 目录查找拒绝后置空并转未命中。
    Q08:
      original_source:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 63
          - 67
          five:
          - 136
          - 5
          - 0
          - 7
          - d46adc4972b5
        symbol: FAT32_lookup
        bytes_with_LF: "\tp = fat_build_inode(parent_inode->i_sb, (msdos_dirent_s *)tmpde, 0);\n\tif (IS_ERR(p))\n\t{\n\t\tdest_dentry = NULL;\n\t\tgoto build_inode_fail;\n"
      definition:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 14
          - 96
          five:
          - 2354
          - 83
          - 0
          - 121
          - 0397acfb05e2
        braces:
        - 15
        - 96
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8234
        - 8234
        - 952b1d7faa6e
        five:
        - 60
        - 1
        - 0
        - 0
        - 952b1d7faa6e
        visible_label: '⟦VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8236
        - 8240
        - d46adc4972b5
        five:
        - 136
        - 5
        - 0
        - 7
        - d46adc4972b5
      old_E_use:
        origin:
        - E247
        - 8243
        - 8243
        - 8c80588c4929
        five:
        - 174
        - 1
        - 0
        - 0
        - 8c80588c4929
        original: '含尾五数 [136,5,0,7,"d46adc4972b5"]。调用 fat_build_inode 后才判 IS_ERR(p)。失败置空并转 build_inode_fail。 T 的消费位置为 T247.L1147/2303b70becd6。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7341
        - 7375
        - c3c5d5a4158d
        five:
        - 644
        - 35
        - 0
        - 0
        - c3c5d5a4158d
        key: /source_quote_index/Q08
        type: dict
        value:
          path: mykernel/fs/fat/myos_fat32_namei.c
          symbol: FAT32_lookup
          branch: time
          pin: a039d9803ade
          blob: 9b834043d7c7
          file:
          - 5258
          - 208
          - 0
          - 210
          - 0101e46d0637
          window:
          - 63
          - 67
          - d46adc4972b5
          window_five:
          - 136
          - 5
          - 0
          - 7
          - d46adc4972b5
          claim_and_typed_use: 调用 fat_build_inode 后才判 IS_ERR(p)。失败置空并转 build_inode_fail。
          t_consumer:
          - T247
          - 1147
          - 1147
          - 2303b70becd6
          edge_definition_consumers:
            A247:
              E01:
              - 444
              - 444
              - b67f5183dcd9
            B247:
              E01:
              - 446
              - 446
              - 62a07e6345f7
          provenance_kind: definition_window
        value_short12: aad9979779c1
      old_T_use:
        origin:
        - T247
        - 1147
        - 1147
        - 2303b70becd6
        five:
        - 126
        - 1
        - 0
        - 0
        - 2303b70becd6
        original: '| Q08 | 调用 fat_build_inode 后才判 IS_ERR(p)。失败置空并转 build_inode_fail。 | L.L63–67/d46adc4972b5 | E01 |

          '
      old_graph_uses:
        A247:
          E01:
            origin:
            - A247
            - 444
            - 444
            - b67f5183dcd9
            direction:
            - lookup_attempt
            - looked_inode
            ordered:
            - entry
            - inode
        B247:
          E01:
            origin:
            - B247
            - 446
            - 446
            - 62a07e6345f7
            direction:
            - lookup_attempt
            - looked_inode
            ordered:
            - entry
            - inode
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q08
        type: dict
        value:
          actual_E_label: 8234
          actual_E_fenced_lines:
          - 8236
          - 8240
          source:
          - 63
          - 67
          - d46adc4972b5
          t_consumer:
          - T247
          - 1147
          - 1147
          - 2303b70becd6
          edge_definitions:
            A247:
              E01:
              - 444
              - 444
              - b67f5183dcd9
            B247:
              E01:
              - 446
              - 446
              - 62a07e6345f7
        value_short12: 07fe618f01b4
        exact_value_bytes:
        - 5088
        - 5327
        exact_value_five:
        - 239
        - 0
        - 0
        - 0
        - 07fe618f01b4
      purpose: FAT32_lookup 建 inode 的实参和后续守卫。
    Q09:
      original_source:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 71
          - 72
          five:
          - 103
          - 2
          - 0
          - 2
          - 7a6ccb202c6e
        symbol: FAT32_lookup
        bytes_with_LF: "\tp->private_idx_info = kzalloc(sizeof(FAT32_inode_info_s), GFP_KERNEL);\n\tfinode = p->private_idx_info;\n"
      definition:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 14
          - 96
          five:
          - 2354
          - 83
          - 0
          - 121
          - 0397acfb05e2
        braces:
        - 15
        - 96
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8247
        - 8247
        - 952b1d7faa6e
        five:
        - 60
        - 1
        - 0
        - 0
        - 952b1d7faa6e
        visible_label: '⟦VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8249
        - 8250
        - 7a6ccb202c6e
        five:
        - 103
        - 2
        - 0
        - 2
        - 7a6ccb202c6e
      old_E_use:
        origin:
        - E247
        - 8253
        - 8253
        - 7fb76df6d1cb
        five:
        - 187
        - 1
        - 0
        - 0
        - 7fb76df6d1cb
        original: '含尾五数 [103,2,0,2,"7a6ccb202c6e"]。p 的 private_idx_info 由 kzalloc 取得，再绑定给 finode。成功案假定对象可用。 T 的消费位置为 T247.L1148/c3b784346dd1。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7375
        - 7409
        - 3b2aa83ab24d
        five:
        - 657
        - 35
        - 0
        - 0
        - 3b2aa83ab24d
        key: /source_quote_index/Q09
        type: dict
        value:
          path: mykernel/fs/fat/myos_fat32_namei.c
          symbol: FAT32_lookup
          branch: time
          pin: a039d9803ade
          blob: 9b834043d7c7
          file:
          - 5258
          - 208
          - 0
          - 210
          - 0101e46d0637
          window:
          - 71
          - 72
          - 7a6ccb202c6e
          window_five:
          - 103
          - 2
          - 0
          - 2
          - 7a6ccb202c6e
          claim_and_typed_use: p 的 private_idx_info 由 kzalloc 取得，再绑定给 finode。成功案假定对象可用。
          t_consumer:
          - T247
          - 1148
          - 1148
          - c3b784346dd1
          edge_definition_consumers:
            A247:
              E01:
              - 444
              - 444
              - b67f5183dcd9
            B247:
              E01:
              - 446
              - 446
              - 62a07e6345f7
          provenance_kind: definition_window
        value_short12: b0a54683e2f5
      old_T_use:
        origin:
        - T247
        - 1148
        - 1148
        - c3b784346dd1
        five:
        - 139
        - 1
        - 0
        - 0
        - c3b784346dd1
        original: '| Q09 | p 的 private_idx_info 由 kzalloc 取得，再绑定给 finode。成功案假定对象可用。 | L.L71–72/7a6ccb202c6e | E01 |

          '
      old_graph_uses:
        A247:
          E01:
            origin:
            - A247
            - 444
            - 444
            - b67f5183dcd9
            direction:
            - lookup_attempt
            - looked_inode
            ordered:
            - entry
            - inode
        B247:
          E01:
            origin:
            - B247
            - 446
            - 446
            - 62a07e6345f7
            direction:
            - lookup_attempt
            - looked_inode
            ordered:
            - entry
            - inode
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q09
        type: dict
        value:
          actual_E_label: 8247
          actual_E_fenced_lines:
          - 8249
          - 8250
          source:
          - 71
          - 72
          - 7a6ccb202c6e
          t_consumer:
          - T247
          - 1148
          - 1148
          - c3b784346dd1
          edge_definitions:
            A247:
              E01:
              - 444
              - 444
              - b67f5183dcd9
            B247:
              E01:
              - 446
              - 446
              - 62a07e6345f7
        value_short12: e89c485829b3
        exact_value_bytes:
        - 5334
        - 5573
        exact_value_five:
        - 239
        - 0
        - 0
        - 0
        - e89c485829b3
      purpose: 私有索引存储分配及 finode 绑定。
    Q10:
      original_source:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 78
          - 80
          five:
          - 119
          - 3
          - 0
          - 8
          - d4628c2aa429
        symbol: FAT32_lookup
        bytes_with_LF: "\tfinode->create_time_cs\t= tmpde->ctime_cs;\n\tfinode->create_date\t\t= tmpde->ctime;\n\tfinode->create_time\t\t= tmpde->cdate;\n"
      definition:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 14
          - 96
          five:
          - 2354
          - 83
          - 0
          - 121
          - 0397acfb05e2
        braces:
        - 15
        - 96
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8257
        - 8257
        - 952b1d7faa6e
        five:
        - 60
        - 1
        - 0
        - 0
        - 952b1d7faa6e
        visible_label: '⟦VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8259
        - 8261
        - d4628c2aa429
        five:
        - 119
        - 3
        - 0
        - 8
        - d4628c2aa429
      old_E_use:
        origin:
        - E247
        - 8264
        - 8264
        - c251e4af8461
        five:
        - 194
        - 1
        - 0
        - 0
        - c251e4af8461
        original: '含尾五数 [119,3,0,8,"d4628c2aa429"]。L78–80 三次写入依次为 ctime_cs 到百分秒、ctime 到 create_date、cdate 到 create_time。 T 的消费位置为 T247.L1149/315b83618d68。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7409
        - 7447
        - 11bdd1ddb713
        five:
        - 744
        - 39
        - 0
        - 0
        - 11bdd1ddb713
        key: /source_quote_index/Q10
        type: dict
        value:
          path: mykernel/fs/fat/myos_fat32_namei.c
          symbol: FAT32_lookup
          branch: time
          pin: a039d9803ade
          blob: 9b834043d7c7
          file:
          - 5258
          - 208
          - 0
          - 210
          - 0101e46d0637
          window:
          - 78
          - 80
          - d4628c2aa429
          window_five:
          - 119
          - 3
          - 0
          - 8
          - d4628c2aa429
          claim_and_typed_use: L78–80 三次写入依次为 ctime_cs 到百分秒、ctime 到 create_date、cdate 到 create_time。
          t_consumer:
          - T247
          - 1149
          - 1149
          - 315b83618d68
          edge_definition_consumers:
            A247:
              E02:
              - 445
              - 445
              - f60a644ba902
              E03:
              - 446
              - 446
              - 8c56e43a56df
              E04:
              - 447
              - 447
              - d5fbead196d3
            B247:
              E02:
              - 463
              - 463
              - e41831e720d4
              E03:
              - 480
              - 480
              - b806670b1a5e
              E04:
              - 497
              - 497
              - 935db1c01bab
          provenance_kind: definition_window
        value_short12: 6793b11932c0
      old_T_use:
        origin:
        - T247
        - 1149
        - 1149
        - 315b83618d68
        five:
        - 156
        - 1
        - 0
        - 0
        - 315b83618d68
        original: '| Q10 | L78–80 三次写入依次为 ctime_cs 到百分秒、ctime 到 create_date、cdate 到 create_time。 | L.L78–80/d4628c2aa429 | E02, E03, E04 |

          '
      old_graph_uses:
        A247:
          E02:
            origin:
            - A247
            - 445
            - 445
            - f60a644ba902
            direction:
            - tmpde_ctime_cs
            - looked_private_create_time_cs
            ordered:
            - E01
            - ctime_cs
          E03:
            origin:
            - A247
            - 446
            - 446
            - 8c56e43a56df
            direction:
            - tmpde_ctime
            - looked_private_create_date
            ordered:
            - E01
            - ctime
          E04:
            origin:
            - A247
            - 447
            - 447
            - d5fbead196d3
            direction:
            - tmpde_cdate
            - looked_private_create_time
            ordered:
            - E01
            - cdate
        B247:
          E02:
            origin:
            - B247
            - 463
            - 463
            - e41831e720d4
            direction:
            - tmpde_ctime_cs
            - looked_private_create_time_cs
            ordered:
            - E01
            - ctime_cs
          E03:
            origin:
            - B247
            - 480
            - 480
            - b806670b1a5e
            direction:
            - tmpde_ctime
            - looked_private_create_date
            ordered:
            - E01
            - ctime
          E04:
            origin:
            - B247
            - 497
            - 497
            - 935db1c01bab
            direction:
            - tmpde_cdate
            - looked_private_create_time
            ordered:
            - E01
            - cdate
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q10
        type: dict
        value:
          actual_E_label: 8257
          actual_E_fenced_lines:
          - 8259
          - 8261
          source:
          - 78
          - 80
          - d4628c2aa429
          t_consumer:
          - T247
          - 1149
          - 1149
          - 315b83618d68
          edge_definitions:
            A247:
              E02:
              - 445
              - 445
              - f60a644ba902
              E03:
              - 446
              - 446
              - 8c56e43a56df
              E04:
              - 447
              - 447
              - d5fbead196d3
            B247:
              E02:
              - 463
              - 463
              - e41831e720d4
              E03:
              - 480
              - 480
              - b806670b1a5e
              E04:
              - 497
              - 497
              - 935db1c01bab
        value_short12: 78b7a276c0d0
        exact_value_bytes:
        - 5580
        - 5943
        exact_value_five:
        - 363
        - 0
        - 0
        - 0
        - 78b7a276c0d0
      purpose: 查找短项的创建日期、时间和百分秒转入私有字段。
    Q11:
      original_source:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 81
          - 83
          five:
          - 110
          - 3
          - 0
          - 9
          - 2e51b798c529
        symbol: FAT32_lookup
        bytes_with_LF: "\tfinode->write_date\t\t= tmpde->time;\n\tfinode->write_time\t\t= tmpde->date;\n\tfinode->access_date\t\t= tmpde->adate;\n"
      definition:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 14
          - 96
          five:
          - 2354
          - 83
          - 0
          - 121
          - 0397acfb05e2
        braces:
        - 15
        - 96
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8268
        - 8268
        - 952b1d7faa6e
        five:
        - 60
        - 1
        - 0
        - 0
        - 952b1d7faa6e
        visible_label: '⟦VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8270
        - 8272
        - 2e51b798c529
        five:
        - 110
        - 3
        - 0
        - 9
        - 2e51b798c529
      old_E_use:
        origin:
        - E247
        - 8275
        - 8275
        - 50c593f2f00c
        five:
        - 190
        - 1
        - 0
        - 0
        - 50c593f2f00c
        original: '含尾五数 [110,3,0,9,"2e51b798c529"]。L81–83 三次写入依次为 time 到 write_date、date 到 write_time、adate 到 access_date。 T 的消费位置为 T247.L1150/050c8636c155。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7447
        - 7485
        - 864b5e597a58
        five:
        - 740
        - 39
        - 0
        - 0
        - 864b5e597a58
        key: /source_quote_index/Q11
        type: dict
        value:
          path: mykernel/fs/fat/myos_fat32_namei.c
          symbol: FAT32_lookup
          branch: time
          pin: a039d9803ade
          blob: 9b834043d7c7
          file:
          - 5258
          - 208
          - 0
          - 210
          - 0101e46d0637
          window:
          - 81
          - 83
          - 2e51b798c529
          window_five:
          - 110
          - 3
          - 0
          - 9
          - 2e51b798c529
          claim_and_typed_use: L81–83 三次写入依次为 time 到 write_date、date 到 write_time、adate 到 access_date。
          t_consumer:
          - T247
          - 1150
          - 1150
          - 050c8636c155
          edge_definition_consumers:
            A247:
              E05:
              - 448
              - 448
              - c8893328c448
              E06:
              - 449
              - 449
              - 7c1966f1bdcb
              E07:
              - 450
              - 450
              - c8592b9051a8
            B247:
              E05:
              - 514
              - 514
              - 7b5ef163627f
              E06:
              - 531
              - 531
              - 8fc7b21cbe8e
              E07:
              - 548
              - 548
              - 39f1321f096f
          provenance_kind: definition_window
        value_short12: 100fd04b816b
      old_T_use:
        origin:
        - T247
        - 1150
        - 1150
        - 050c8636c155
        five:
        - 152
        - 1
        - 0
        - 0
        - 050c8636c155
        original: '| Q11 | L81–83 三次写入依次为 time 到 write_date、date 到 write_time、adate 到 access_date。 | L.L81–83/2e51b798c529 | E05, E06, E07 |

          '
      old_graph_uses:
        A247:
          E05:
            origin:
            - A247
            - 448
            - 448
            - c8893328c448
            direction:
            - tmpde_time
            - looked_private_write_date
            ordered:
            - E01
            - time
          E06:
            origin:
            - A247
            - 449
            - 449
            - 7c1966f1bdcb
            direction:
            - tmpde_date
            - looked_private_write_time
            ordered:
            - E01
            - date
          E07:
            origin:
            - A247
            - 450
            - 450
            - c8592b9051a8
            direction:
            - tmpde_adate
            - looked_private_access_date
            ordered:
            - E01
            - adate
        B247:
          E05:
            origin:
            - B247
            - 514
            - 514
            - 7b5ef163627f
            direction:
            - tmpde_time
            - looked_private_write_date
            ordered:
            - E01
            - time
          E06:
            origin:
            - B247
            - 531
            - 531
            - 8fc7b21cbe8e
            direction:
            - tmpde_date
            - looked_private_write_time
            ordered:
            - E01
            - date
          E07:
            origin:
            - B247
            - 548
            - 548
            - 39f1321f096f
            direction:
            - tmpde_adate
            - looked_private_access_date
            ordered:
            - E01
            - adate
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q11
        type: dict
        value:
          actual_E_label: 8268
          actual_E_fenced_lines:
          - 8270
          - 8272
          source:
          - 81
          - 83
          - 2e51b798c529
          t_consumer:
          - T247
          - 1150
          - 1150
          - 050c8636c155
          edge_definitions:
            A247:
              E05:
              - 448
              - 448
              - c8893328c448
              E06:
              - 449
              - 449
              - 7c1966f1bdcb
              E07:
              - 450
              - 450
              - c8592b9051a8
            B247:
              E05:
              - 514
              - 514
              - 7b5ef163627f
              E06:
              - 531
              - 531
              - 8fc7b21cbe8e
              E07:
              - 548
              - 548
              - 39f1321f096f
        value_short12: 59a2300f90ab
        exact_value_bytes:
        - 5950
        - 6313
        exact_value_five:
        - 363
        - 0
        - 0
        - 0
        - 59a2300f90ab
      purpose: 写入或访问三时间分量转入私有字段。
    Q12:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 141
          - 141
          five:
          - 53
          - 1
          - 0
          - 1
          - 86c0a085d9ac
        symbol: vfat_build_slots
        bytes_with_LF: "\tFAT32_inode_info_s *finode = dir->private_idx_info;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 136
          - 194
          five:
          - 1579
          - 59
          - 0
          - 78
          - 2b6317c2f7cf
        braces:
        - 138
        - 194
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8279
        - 8279
        - 02df9a0a1d6c
        five:
        - 58
        - 1
        - 0
        - 0
        - 02df9a0a1d6c
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8281
        - 8281
        - 86c0a085d9ac
        five:
        - 53
        - 1
        - 0
        - 1
        - 86c0a085d9ac
      old_E_use:
        origin:
        - E247
        - 8284
        - 8284
        - b57c84f15423
        five:
        - 170
        - 1
        - 0
        - 0
        - b57c84f15423
        original: '含尾五数 [53,1,0,1,"86c0a085d9ac"]。finode 取自传入 dir。源码先在 V141 绑定，图序表示数据依赖。 T 的消费位置为 T247.L1151/441ea68e693f。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7485
        - 7529
        - 90e0b8ab0702
        five:
        - 840
        - 45
        - 0
        - 0
        - 90e0b8ab0702
        key: /source_quote_index/Q12
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_build_slots
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 141
          - 141
          - 86c0a085d9ac
          window_five:
          - 53
          - 1
          - 0
          - 1
          - 86c0a085d9ac
          claim_and_typed_use: finode 取自传入 dir。源码先在 V141 绑定，图序表示数据依赖。
          t_consumer:
          - T247
          - 1151
          - 1151
          - 441ea68e693f
          edge_definition_consumers:
            A247:
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
              E14:
              - 667
              - 667
              - 3717d9030a7c
          provenance_kind: definition_window
        value_short12: 48cbc505886a
      old_T_use:
        origin:
        - T247
        - 1151
        - 1151
        - 441ea68e693f
        five:
        - 150
        - 1
        - 0
        - 0
        - 441ea68e693f
        original: '| Q12 | finode 取自传入 dir。源码先在 V141 绑定，图序表示数据依赖。 | V.L141–141/86c0a085d9ac | E09, E10, E11, E12, E13, E14 |

          '
      old_graph_uses:
        A247:
          E09:
            origin:
            - A247
            - 452
            - 452
            - 70857abe2bd9
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E10:
            origin:
            - A247
            - 453
            - 453
            - 0bb73a82ccc1
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - A247
            - 454
            - 454
            - 2e702a68f9f4
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
          E12:
            origin:
            - A247
            - 455
            - 455
            - 100a5a237e0d
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - A247
            - 456
            - 456
            - e47357058e37
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
          E14:
            origin:
            - A247
            - 457
            - 457
            - b62c8da001a7
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
        B247:
          E09:
            origin:
            - B247
            - 582
            - 582
            - 9d2565f66d44
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E10:
            origin:
            - B247
            - 599
            - 599
            - 394b956cf022
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - B247
            - 616
            - 616
            - 9f58b7783b70
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
          E12:
            origin:
            - B247
            - 633
            - 633
            - 2520cd73c136
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - B247
            - 650
            - 650
            - 88d7d813c948
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
          E14:
            origin:
            - B247
            - 667
            - 667
            - 3717d9030a7c
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q12
        type: dict
        value:
          actual_E_label: 8279
          actual_E_fenced_lines:
          - 8281
          - 8281
          source:
          - 141
          - 141
          - 86c0a085d9ac
          t_consumer:
          - T247
          - 1151
          - 1151
          - 441ea68e693f
          edge_definitions:
            A247:
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
              E14:
              - 667
              - 667
              - 3717d9030a7c
        value_short12: 603acf4edb0b
        exact_value_bytes:
        - 6320
        - 6871
        exact_value_five:
        - 551
        - 0
        - 0
        - 0
        - 603acf4edb0b
      purpose: 取得父目录 finode 来源。
    Q13:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 206
          - 208
          five:
          - 77
          - 3
          - 0
          - 4
          - d3e927e2da06
        symbol: vfat_add_entry
        bytes_with_LF: "\tlen = vfat_striptail_len((qstr_s *)qname);\n\tif (len == 0)\n\t\treturn -ENOENT;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 199
          - 223
          five:
          - 553
          - 25
          - 0
          - 20
          - 2732d6d7eae8
        braces:
        - 201
        - 223
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8288
        - 8288
        - 341821f2a1ae
        five:
        - 56
        - 1
        - 0
        - 0
        - 341821f2a1ae
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_add_entry]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8290
        - 8292
        - d3e927e2da06
        five:
        - 77
        - 3
        - 0
        - 4
        - d3e927e2da06
      old_E_use:
        origin:
        - E247
        - 8295
        - 8295
        - 56a22891b7b7
        five:
        - 171
        - 1
        - 0
        - 0
        - 56a22891b7b7
        original: '含尾五数 [77,3,0,4,"d3e927e2da06"]。先取无符号长度，再判零长并返 -ENOENT。此时未取 slots 分配。 T 的消费位置为 T247.L1152/d25f08a4dc40。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7529
        - 7569
        - 0f9e2dedbf82
        five:
        - 741
        - 41
        - 0
        - 0
        - 0f9e2dedbf82
        key: /source_quote_index/Q13
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_add_entry
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 206
          - 208
          - d3e927e2da06
          window_five:
          - 77
          - 3
          - 0
          - 4
          - d3e927e2da06
          claim_and_typed_use: 先取无符号长度，再判零长并返 -ENOENT。此时未取 slots 分配。
          t_consumer:
          - T247
          - 1152
          - 1152
          - d25f08a4dc40
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: db67b6b14c89
      old_T_use:
        origin:
        - T247
        - 1152
        - 1152
        - d25f08a4dc40
        five:
        - 126
        - 1
        - 0
        - 0
        - d25f08a4dc40
        original: '| Q13 | 先取无符号长度，再判零长并返 -ENOENT。此时未取 slots 分配。 | V.L206–208/d3e927e2da06 | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q13
        type: dict
        value:
          actual_E_label: 8288
          actual_E_fenced_lines:
          - 8290
          - 8292
          source:
          - 206
          - 208
          - d3e927e2da06
          t_consumer:
          - T247
          - 1152
          - 1152
          - d25f08a4dc40
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 57f736d50cc8
        exact_value_bytes:
        - 6878
        - 7119
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - 57f736d50cc8
      purpose: 裁尾结果为空时构造返回。
    Q14:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 210
          - 214
          five:
          - 190
          - 5
          - 0
          - 5
          - a4691e7cb239
        symbol: vfat_add_entry
        bytes_with_LF: "\tslots = kzalloc(MSDOS_SLOTS * sizeof(msdos_dirent_s), GFP_KERNEL);\n\tif (slots == NULL)\n\t\treturn -ENOMEM;\n\n\terr = vfat_build_slots(dir, qname->name, len, is_dir, cluster, slots, &nr_slots);\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 199
          - 223
          five:
          - 553
          - 25
          - 0
          - 20
          - 2732d6d7eae8
        braces:
        - 201
        - 223
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8299
        - 8299
        - 341821f2a1ae
        five:
        - 56
        - 1
        - 0
        - 0
        - 341821f2a1ae
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_add_entry]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8301
        - 8305
        - a4691e7cb239
        five:
        - 190
        - 5
        - 0
        - 5
        - a4691e7cb239
      old_E_use:
        origin:
        - E247
        - 8308
        - 8308
        - cd927531ea39
        five:
        - 172
        - 1
        - 0
        - 0
        - cd927531ea39
        original: '含尾五数 [190,5,0,5,"a4691e7cb239"]。以 MSDOS_SLOTS 个短项大小分配槽。空时 -ENOMEM，成功才调构造。 T 的消费位置为 T247.L1153/442f57d08a7e。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7569
        - 7603
        - 6b8d742182ec
        five:
        - 640
        - 35
        - 0
        - 0
        - 6b8d742182ec
        key: /source_quote_index/Q14
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_add_entry
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 210
          - 214
          - a4691e7cb239
          window_five:
          - 190
          - 5
          - 0
          - 5
          - a4691e7cb239
          claim_and_typed_use: 以 MSDOS_SLOTS 个短项大小分配槽。空时 -ENOMEM，成功才调构造。
          t_consumer:
          - T247
          - 1153
          - 1153
          - 442f57d08a7e
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: 10a29204a252
      old_T_use:
        origin:
        - T247
        - 1153
        - 1153
        - 442f57d08a7e
        five:
        - 126
        - 1
        - 0
        - 0
        - 442f57d08a7e
        original: '| Q14 | 以 MSDOS_SLOTS 个短项大小分配槽。空时 -ENOMEM，成功才调构造。 | V.L210–214/a4691e7cb239 | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q14
        type: dict
        value:
          actual_E_label: 8299
          actual_E_fenced_lines:
          - 8301
          - 8305
          source:
          - 210
          - 214
          - a4691e7cb239
          t_consumer:
          - T247
          - 1153
          - 1153
          - 442f57d08a7e
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 6a9960e9d8b7
        exact_value_bytes:
        - 7126
        - 7367
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - 6a9960e9d8b7
      purpose: 槽数组分配与错误或构造入口的边界。
    Q15:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 95
          - 95
          five:
          - 18
          - 1
          - 0
          - 1
          - f54f21b42178
        symbol: myos_vfat_create_shortname
        bytes_with_LF: "\tint ret_val = 0;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 93
          - 125
          five:
          - 745
          - 33
          - 0
          - 38
          - 44ba665f66e7
        braces:
        - 94
        - 125
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8312
        - 8312
        - dec43890617a
        five:
        - 68
        - 1
        - 0
        - 0
        - dec43890617a
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::myos_vfat_create_shortname]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8314
        - 8314
        - f54f21b42178
        five:
        - 18
        - 1
        - 0
        - 1
        - f54f21b42178
      old_E_use:
        origin:
        - E247
        - 8317
        - 8317
        - f16e55c20335
        five:
        - 132
        - 1
        - 0
        - 0
        - f16e55c20335
        original: '含尾五数 [18,1,0,1,"f54f21b42178"]。辅助函数 ret_val 的初值为 int 0。 T 的消费位置为 T247.L1154/d0044fb233f8。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7603
        - 7637
        - 15ff842d28aa
        five:
        - 610
        - 35
        - 0
        - 0
        - 15ff842d28aa
        key: /source_quote_index/Q15
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: myos_vfat_create_shortname
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 95
          - 95
          - f54f21b42178
          window_five:
          - 18
          - 1
          - 0
          - 1
          - f54f21b42178
          claim_and_typed_use: 辅助函数 ret_val 的初值为 int 0。
          t_consumer:
          - T247
          - 1154
          - 1154
          - d0044fb233f8
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: 043b27499a2b
      old_T_use:
        origin:
        - T247
        - 1154
        - 1154
        - d0044fb233f8
        five:
        - 85
        - 1
        - 0
        - 0
        - d0044fb233f8
        original: '| Q15 | 辅助函数 ret_val 的初值为 int 0。 | V.L95–95/f54f21b42178 | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q15
        type: dict
        value:
          actual_E_label: 8312
          actual_E_fenced_lines:
          - 8314
          - 8314
          source:
          - 95
          - 95
          - f54f21b42178
          t_consumer:
          - T247
          - 1154
          - 1154
          - d0044fb233f8
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 6f2d42553118
        exact_value_bytes:
        - 7374
        - 7613
        exact_value_five:
        - 239
        - 0
        - 0
        - 0
        - 6f2d42553118
      purpose: 短名 helper 本地结果初值。
    Q16:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 109
          - 113
          five:
          - 76
          - 5
          - 0
          - 7
          - a2d7f7cab826
        symbol: myos_vfat_create_shortname
        bytes_with_LF: "\tif (len <= 8)\n\t{\n\t\tmemcpy(name_res, name_upper, len);\n\t\t// ret_val = 1;\n\t}\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 93
          - 125
          five:
          - 745
          - 33
          - 0
          - 38
          - 44ba665f66e7
        braces:
        - 94
        - 125
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8321
        - 8321
        - dec43890617a
        five:
        - 68
        - 1
        - 0
        - 0
        - dec43890617a
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::myos_vfat_create_shortname]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8323
        - 8327
        - a2d7f7cab826
        five:
        - 76
        - 5
        - 0
        - 7
        - a2d7f7cab826
      old_E_use:
        origin:
        - E247
        - 8330
        - 8330
        - 94526fad478b
        five:
        - 179
        - 1
        - 0
        - 0
        - 94526fad478b
        original: '含尾五数 [76,5,0,7,"a2d7f7cab826"]。短名 len<=8 仍可复制字符，ret_val=1 是注释。题给普通例使用实际 0。 T 的消费位置为 T247.L1155/6f32d2365774。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7637
        - 7671
        - 7b200a1b526e
        five:
        - 663
        - 35
        - 0
        - 0
        - 7b200a1b526e
        key: /source_quote_index/Q16
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: myos_vfat_create_shortname
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 109
          - 113
          - a2d7f7cab826
          window_five:
          - 76
          - 5
          - 0
          - 7
          - a2d7f7cab826
          claim_and_typed_use: 短名 len<=8 仍可复制字符，ret_val=1 是注释。题给普通例使用实际 0。
          t_consumer:
          - T247
          - 1155
          - 1155
          - 6f32d2365774
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: comment_and_live_body
        value_short12: 95209422e1a4
      old_T_use:
        origin:
        - T247
        - 1155
        - 1155
        - 6f32d2365774
        five:
        - 134
        - 1
        - 0
        - 0
        - 6f32d2365774
        original: '| Q16 | 短名 len<=8 仍可复制字符，ret_val=1 是注释。题给普通例使用实际 0。 | V.L109–113/a2d7f7cab826 | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q16
        type: dict
        value:
          actual_E_label: 8321
          actual_E_fenced_lines:
          - 8323
          - 8327
          source:
          - 109
          - 113
          - a2d7f7cab826
          t_consumer:
          - T247
          - 1155
          - 1155
          - 6f32d2365774
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 4ddc606e7bdd
        exact_value_bytes:
        - 7620
        - 7861
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - 4ddc606e7bdd
      purpose: 保留函数体内注释的候选提示。
    Q17:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 124
          - 124
          five:
          - 17
          - 1
          - 0
          - 1
          - 4ea9c726edac
        symbol: myos_vfat_create_shortname
        bytes_with_LF: "\treturn ret_val;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 93
          - 125
          five:
          - 745
          - 33
          - 0
          - 38
          - 44ba665f66e7
        braces:
        - 94
        - 125
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8334
        - 8334
        - dec43890617a
        five:
        - 68
        - 1
        - 0
        - 0
        - dec43890617a
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::myos_vfat_create_shortname]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8336
        - 8336
        - 4ea9c726edac
        five:
        - 17
        - 1
        - 0
        - 1
        - 4ea9c726edac
      old_E_use:
        origin:
        - E247
        - 8339
        - 8339
        - 83056aaab361
        five:
        - 145
        - 1
        - 0
        - 0
        - 83056aaab361
        original: '含尾五数 [17,1,0,1,"4ea9c726edac"]。返回原 int ret_val。E08 独立使用这个结果。 T 的消费位置为 T247.L1156/abe170259a6b。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7671
        - 7705
        - 73dbf2992f56
        five:
        - 625
        - 35
        - 0
        - 0
        - 73dbf2992f56
        key: /source_quote_index/Q17
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: myos_vfat_create_shortname
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 124
          - 124
          - 4ea9c726edac
          window_five:
          - 17
          - 1
          - 0
          - 1
          - 4ea9c726edac
          claim_and_typed_use: 返回原 int ret_val。E08 独立使用这个结果。
          t_consumer:
          - T247
          - 1156
          - 1156
          - abe170259a6b
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: d6408c8f83c4
      old_T_use:
        origin:
        - T247
        - 1156
        - 1156
        - abe170259a6b
        five:
        - 100
        - 1
        - 0
        - 0
        - abe170259a6b
        original: '| Q17 | 返回原 int ret_val。E08 独立使用这个结果。 | V.L124–124/4ea9c726edac | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q17
        type: dict
        value:
          actual_E_label: 8334
          actual_E_fenced_lines:
          - 8336
          - 8336
          source:
          - 124
          - 124
          - 4ea9c726edac
          t_consumer:
          - T247
          - 1156
          - 1156
          - abe170259a6b
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: b246bd17fa4a
        exact_value_bytes:
        - 7868
        - 8109
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - b246bd17fa4a
      purpose: 短名 helper 实际成功返回。
    Q18:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 149
          - 153
          five:
          - 143
          - 5
          - 0
          - 7
          - f49c20a59eda
        symbol: vfat_build_slots
        bytes_with_LF: "\terr = myos_vfat_create_shortname(name, len, msdos_name);\n\tif (err < 0)\n\t\tgoto out_free;\n\telse if (err == 1) {\n\t\tde = (msdos_dirent_s *)slots;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 136
          - 194
          five:
          - 1579
          - 59
          - 0
          - 78
          - 2b6317c2f7cf
        braces:
        - 138
        - 194
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8343
        - 8343
        - 02df9a0a1d6c
        five:
        - 58
        - 1
        - 0
        - 0
        - 02df9a0a1d6c
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8345
        - 8349
        - f49c20a59eda
        five:
        - 143
        - 5
        - 0
        - 7
        - f49c20a59eda
      old_E_use:
        origin:
        - E247
        - 8352
        - 8352
        - 4ce359eda186
        five:
        - 181
        - 1
        - 0
        - 0
        - 4ce359eda186
        original: '含尾五数 [143,5,0,7,"f49c20a59eda"]。负返回转出，等于 1 时转短项基址。两守卫留在证据，当前例未取。 T 的消费位置为 T247.L1157/5c2e06017154。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7705
        - 7739
        - 8e2618f2399b
        five:
        - 651
        - 35
        - 0
        - 0
        - 8e2618f2399b
        key: /source_quote_index/Q18
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_build_slots
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 149
          - 153
          - f49c20a59eda
          window_five:
          - 143
          - 5
          - 0
          - 7
          - f49c20a59eda
          claim_and_typed_use: 负返回转出，等于 1 时转短项基址。两守卫留在证据，当前例未取。
          t_consumer:
          - T247
          - 1157
          - 1157
          - 5c2e06017154
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: 05d588ad8ab5
      old_T_use:
        origin:
        - T247
        - 1157
        - 1157
        - 5c2e06017154
        five:
        - 135
        - 1
        - 0
        - 0
        - 5c2e06017154
        original: '| Q18 | 负返回转出，等于 1 时转短项基址。两守卫留在证据，当前例未取。 | V.L149–153/f49c20a59eda | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q18
        type: dict
        value:
          actual_E_label: 8343
          actual_E_fenced_lines:
          - 8345
          - 8349
          source:
          - 149
          - 153
          - f49c20a59eda
          t_consumer:
          - T247
          - 1157
          - 1157
          - 5c2e06017154
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 4fd9562d2a8c
        exact_value_bytes:
        - 8116
        - 8357
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - 4fd9562d2a8c
      purpose: 短名 helper 实际调用、负值和等于 1 的两个独立分支。
    Q19:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 161
          - 164
          five:
          - 166
          - 4
          - 0
          - 4
          - cb6803a39d77
        symbol: vfat_build_slots
        bytes_with_LF: "\t*nr_slots = (len + 12) / 13;\n\tchar *namebuf = kzalloc(*nr_slots * 13, GFP_KERNEL);\n\tmemcpy(namebuf, name, len);\n\tfor (ps = slots, i = *nr_slots; i > 0; i--, ps++) {\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 136
          - 194
          five:
          - 1579
          - 59
          - 0
          - 78
          - 2b6317c2f7cf
        braces:
        - 138
        - 194
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8356
        - 8356
        - 02df9a0a1d6c
        five:
        - 58
        - 1
        - 0
        - 0
        - 02df9a0a1d6c
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8358
        - 8361
        - cb6803a39d77
        five:
        - 166
        - 4
        - 0
        - 4
        - cb6803a39d77
      old_E_use:
        origin:
        - E247
        - 8364
        - 8364
        - f1e63380358d
        five:
        - 163
        - 1
        - 0
        - 0
        - f1e63380358d
        original: '含尾五数 [166,4,0,4,"cb6803a39d77"]。成功视图的长槽计数是 (len+12)/13，ps 每长槽前进一步。 T 的消费位置为 T247.L1158/165e007b318e。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7739
        - 7773
        - f1559694c03b
        five:
        - 633
        - 35
        - 0
        - 0
        - f1559694c03b
        key: /source_quote_index/Q19
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_build_slots
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 161
          - 164
          - cb6803a39d77
          window_five:
          - 166
          - 4
          - 0
          - 4
          - cb6803a39d77
          claim_and_typed_use: 成功视图的长槽计数是 (len+12)/13，ps 每长槽前进一步。
          t_consumer:
          - T247
          - 1158
          - 1158
          - 165e007b318e
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: 1632ee7c0907
      old_T_use:
        origin:
        - T247
        - 1158
        - 1158
        - 165e007b318e
        five:
        - 117
        - 1
        - 0
        - 0
        - 165e007b318e
        original: '| Q19 | 成功视图的长槽计数是 (len+12)/13，ps 每长槽前进一步。 | V.L161–164/cb6803a39d77 | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q19
        type: dict
        value:
          actual_E_label: 8356
          actual_E_fenced_lines:
          - 8358
          - 8361
          source:
          - 161
          - 164
          - cb6803a39d77
          t_consumer:
          - T247
          - 1158
          - 1158
          - 165e007b318e
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 96f3aee4ef55
        exact_value_bytes:
        - 8364
        - 8605
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - 96f3aee4ef55
      purpose: 长槽数量和短槽定位的局部前提。
    Q20:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 176
          - 180
          five:
          - 97
          - 5
          - 0
          - 3
          - 69e3a4ac796a
        symbol: vfat_build_slots
        bytes_with_LF: "\tde = (msdos_dirent_s *)ps;\n\nshortname:\n\t/* build the entry of 8.3 alias name */\n\t(*nr_slots)++;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 136
          - 194
          five:
          - 1579
          - 59
          - 0
          - 78
          - 2b6317c2f7cf
        braces:
        - 138
        - 194
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8368
        - 8368
        - 02df9a0a1d6c
        five:
        - 58
        - 1
        - 0
        - 0
        - 02df9a0a1d6c
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8370
        - 8374
        - 69e3a4ac796a
        five:
        - 97
        - 5
        - 0
        - 3
        - 69e3a4ac796a
      old_E_use:
        origin:
        - E247
        - 8377
        - 8377
        - 06a85ec723a6
        five:
        - 178
        - 1
        - 0
        - 0
        - 06a85ec723a6
        original: '含尾五数 [97,5,0,3,"69e3a4ac796a"]。长槽结束后把 ps 转短项指针，计数加一。输出是零基索引及总槽。 T 的消费位置为 T247.L1159/43c489808889。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7773
        - 7807
        - db12e46b1e52
        five:
        - 652
        - 35
        - 0
        - 0
        - db12e46b1e52
        key: /source_quote_index/Q20
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_build_slots
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 176
          - 180
          - 69e3a4ac796a
          window_five:
          - 97
          - 5
          - 0
          - 3
          - 69e3a4ac796a
          claim_and_typed_use: 长槽结束后把 ps 转短项指针，计数加一。输出是零基索引及总槽。
          t_consumer:
          - T247
          - 1159
          - 1159
          - 43c489808889
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: comment_and_live_body
        value_short12: bb1e19a4e929
      old_T_use:
        origin:
        - T247
        - 1159
        - 1159
        - 43c489808889
        five:
        - 133
        - 1
        - 0
        - 0
        - 43c489808889
        original: '| Q20 | 长槽结束后把 ps 转短项指针，计数加一。输出是零基索引及总槽。 | V.L176–180/69e3a4ac796a | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q20
        type: dict
        value:
          actual_E_label: 8368
          actual_E_fenced_lines:
          - 8370
          - 8374
          source:
          - 176
          - 180
          - 69e3a4ac796a
          t_consumer:
          - T247
          - 1159
          - 1159
          - 43c489808889
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 802d61c3f555
        exact_value_bytes:
        - 8612
        - 8853
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - 802d61c3f555
      purpose: 长槽后转换到短项指针及计数加一。
    Q21:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 184
          - 186
          five:
          - 106
          - 3
          - 0
          - 8
          - 91039a17e99f
        symbol: vfat_build_slots
        bytes_with_LF: "\tde->ctime_cs\t= finode->create_time_cs;\n\tde->time\t\t= finode->write_time;\n\tde->date\t\t= finode->write_date;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 136
          - 194
          five:
          - 1579
          - 59
          - 0
          - 78
          - 2b6317c2f7cf
        braces:
        - 138
        - 194
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8381
        - 8381
        - 02df9a0a1d6c
        five:
        - 58
        - 1
        - 0
        - 0
        - 02df9a0a1d6c
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8383
        - 8385
        - 91039a17e99f
        five:
        - 106
        - 3
        - 0
        - 8
        - 91039a17e99f
      old_E_use:
        origin:
        - E247
        - 8388
        - 8388
        - 9b88309e18b5
        five:
        - 191
        - 1
        - 0
        - 0
        - 9b88309e18b5
        original: '含尾五数 [106,3,0,8,"91039a17e99f"]。新项先写 ctime_cs、time、date，右值依次是父 create_time_cs、write_time、write_date。 T 的消费位置为 T247.L1160/04e11a7d9ff1。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7807
        - 7845
        - 31b04caa9a08
        five:
        - 741
        - 39
        - 0
        - 0
        - 31b04caa9a08
        key: /source_quote_index/Q21
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_build_slots
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 184
          - 186
          - 91039a17e99f
          window_five:
          - 106
          - 3
          - 0
          - 8
          - 91039a17e99f
          claim_and_typed_use: 新项先写 ctime_cs、time、date，右值依次是父 create_time_cs、write_time、write_date。
          t_consumer:
          - T247
          - 1160
          - 1160
          - 04e11a7d9ff1
          edge_definition_consumers:
            A247:
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
            B247:
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
          provenance_kind: definition_window
        value_short12: 300f119fdb80
      old_T_use:
        origin:
        - T247
        - 1160
        - 1160
        - 04e11a7d9ff1
        five:
        - 155
        - 1
        - 0
        - 0
        - 04e11a7d9ff1
        original: '| Q21 | 新项先写 ctime_cs、time、date，右值依次是父 create_time_cs、write_time、write_date。 | V.L184–186/91039a17e99f | E09, E10, E11 |

          '
      old_graph_uses:
        A247:
          E09:
            origin:
            - A247
            - 452
            - 452
            - 70857abe2bd9
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E10:
            origin:
            - A247
            - 453
            - 453
            - 0bb73a82ccc1
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - A247
            - 454
            - 454
            - 2e702a68f9f4
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
        B247:
          E09:
            origin:
            - B247
            - 582
            - 582
            - 9d2565f66d44
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E10:
            origin:
            - B247
            - 599
            - 599
            - 394b956cf022
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - B247
            - 616
            - 616
            - 9f58b7783b70
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q21
        type: dict
        value:
          actual_E_label: 8381
          actual_E_fenced_lines:
          - 8383
          - 8385
          source:
          - 184
          - 186
          - 91039a17e99f
          t_consumer:
          - T247
          - 1160
          - 1160
          - 04e11a7d9ff1
          edge_definitions:
            A247:
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
            B247:
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
        value_short12: 5e1766f5ca4c
        exact_value_bytes:
        - 8860
        - 9225
        exact_value_five:
        - 365
        - 0
        - 0
        - 0
        - 5e1766f5ca4c
      purpose: 父目录创建百分秒、写时、写日传到短项。
    Q22:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 187
          - 189
          five:
          - 105
          - 3
          - 0
          - 9
          - a440bca8f1a4
        symbol: vfat_build_slots
        bytes_with_LF: "\tde->ctime\t\t= finode->create_time;\n\tde->cdate\t\t= finode->create_date;\n\tde->adate\t\t= finode->access_date;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 136
          - 194
          five:
          - 1579
          - 59
          - 0
          - 78
          - 2b6317c2f7cf
        braces:
        - 138
        - 194
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8392
        - 8392
        - 02df9a0a1d6c
        five:
        - 58
        - 1
        - 0
        - 0
        - 02df9a0a1d6c
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8394
        - 8396
        - a440bca8f1a4
        five:
        - 105
        - 3
        - 0
        - 9
        - a440bca8f1a4
      old_E_use:
        origin:
        - E247
        - 8399
        - 8399
        - 8a2923669738
        five:
        - 186
        - 1
        - 0
        - 0
        - 8a2923669738
        original: '含尾五数 [105,3,0,9,"a440bca8f1a4"]。其后写 ctime、cdate、adate，右值依次是父 create_time、create_date、access_date。 T 的消费位置为 T247.L1161/e80cdb0cba5c。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7845
        - 7883
        - 39e26d99ae47
        five:
        - 736
        - 39
        - 0
        - 0
        - 39e26d99ae47
        key: /source_quote_index/Q22
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_build_slots
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 187
          - 189
          - a440bca8f1a4
          window_five:
          - 105
          - 3
          - 0
          - 9
          - a440bca8f1a4
          claim_and_typed_use: 其后写 ctime、cdate、adate，右值依次是父 create_time、create_date、access_date。
          t_consumer:
          - T247
          - 1161
          - 1161
          - e80cdb0cba5c
          edge_definition_consumers:
            A247:
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
              E14:
              - 667
              - 667
              - 3717d9030a7c
          provenance_kind: definition_window
        value_short12: 54122aabdc48
      old_T_use:
        origin:
        - T247
        - 1161
        - 1161
        - e80cdb0cba5c
        five:
        - 150
        - 1
        - 0
        - 0
        - e80cdb0cba5c
        original: '| Q22 | 其后写 ctime、cdate、adate，右值依次是父 create_time、create_date、access_date。 | V.L187–189/a440bca8f1a4 | E12, E13, E14 |

          '
      old_graph_uses:
        A247:
          E12:
            origin:
            - A247
            - 455
            - 455
            - 100a5a237e0d
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - A247
            - 456
            - 456
            - e47357058e37
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
          E14:
            origin:
            - A247
            - 457
            - 457
            - b62c8da001a7
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
        B247:
          E12:
            origin:
            - B247
            - 633
            - 633
            - 2520cd73c136
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - B247
            - 650
            - 650
            - 88d7d813c948
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
          E14:
            origin:
            - B247
            - 667
            - 667
            - 3717d9030a7c
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q22
        type: dict
        value:
          actual_E_label: 8392
          actual_E_fenced_lines:
          - 8394
          - 8396
          source:
          - 187
          - 189
          - a440bca8f1a4
          t_consumer:
          - T247
          - 1161
          - 1161
          - e80cdb0cba5c
          edge_definitions:
            A247:
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
              E14:
              - 667
              - 667
              - 3717d9030a7c
        value_short12: 84be86fe277f
        exact_value_bytes:
        - 9232
        - 9597
        exact_value_five:
        - 365
        - 0
        - 0
        - 0
        - 84be86fe277f
      purpose: 父目录创建和访问分量传到短项。
    Q23:
      original_source:
        path: mykernel/fs/fat/myos_fat32.c
        version: a039d9803ade
        blob: 447307aaa4b1
        five:
        - 13764
        - 509
        - 509
        - 626
        - 04503a4f9a52
        last:
          lines:
          - 510
          - 510
          five:
          - 2
          - 0
          - 0
          - 0
          - 73db0c6d11af
        window:
          lines:
          - 491
          - 494
          five:
          - 106
          - 4
          - 4
          - 4
          - bc08f4ddcc7b
        symbol: read_fat32_superblock
        bytes_with_LF: "\tfinode->create_date = 0;\r\n\tfinode->create_time = 0;\r\n\tfinode->write_date = 0;\r\n\tfinode->write_time = 0;\r\n"
      definition:
        path: mykernel/fs/fat/myos_fat32.c
        version: a039d9803ade
        blob: 447307aaa4b1
        five:
        - 13764
        - 509
        - 509
        - 626
        - 04503a4f9a52
        last:
          lines:
          - 510
          - 510
          five:
          - 2
          - 0
          - 0
          - 0
          - 73db0c6d11af
        window:
          lines:
          - 421
          - 497
          five:
          - 2773
          - 77
          - 77
          - 89
          - aa47b1308ba8
        braces:
        - 422
        - 497
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8403
        - 8403
        - 0cfea846a1d8
        five:
        - 63
        - 1
        - 0
        - 0
        - 0cfea846a1d8
        visible_label: '⟦VERIFIED mykernel/fs/fat/myos_fat32.c::read_fat32_superblock]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8405
        - 8408
        - bc08f4ddcc7b
        five:
        - 106
        - 4
        - 4
        - 4
        - bc08f4ddcc7b
      old_E_use:
        origin:
        - E247
        - 8411
        - 8411
        - 648f4db1f5a4
        five:
        - 197
        - 1
        - 0
        - 0
        - 648f4db1f5a4
        original: '含尾五数 [106,4,4,4,"bc08f4ddcc7b"]。根这段给 create_date、create_time、write_date、write_time 四个 u16 零。另两个无局部值。 T 的消费位置为 T247.L1162/378df3eb6466。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7883
        - 7927
        - be880a184879
        five:
        - 875
        - 45
        - 0
        - 0
        - be880a184879
        key: /source_quote_index/Q23
        type: dict
        value:
          path: mykernel/fs/fat/myos_fat32.c
          symbol: read_fat32_superblock
          branch: time
          pin: a039d9803ade
          blob: 447307aaa4b1
          file:
          - 13764
          - 509
          - 509
          - 626
          - 04503a4f9a52
          window:
          - 491
          - 494
          - bc08f4ddcc7b
          window_five:
          - 106
          - 4
          - 4
          - 4
          - bc08f4ddcc7b
          claim_and_typed_use: 根这段给 create_date、create_time、write_date、write_time 四个 u16 零。另两个无局部值。
          t_consumer:
          - T247
          - 1162
          - 1162
          - 378df3eb6466
          edge_definition_consumers:
            A247:
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
              E14:
              - 667
              - 667
              - 3717d9030a7c
          provenance_kind: definition_window
        value_short12: 9a04413ea04e
      old_T_use:
        origin:
        - T247
        - 1162
        - 1162
        - 378df3eb6466
        five:
        - 176
        - 1
        - 0
        - 0
        - 378df3eb6466
        original: '| Q23 | 根这段给 create_date、create_time、write_date、write_time 四个 u16 零。另两个无局部值。 | S.L491–494/bc08f4ddcc7b | E09, E10, E11, E12, E13, E14 |

          '
      old_graph_uses:
        A247:
          E09:
            origin:
            - A247
            - 452
            - 452
            - 70857abe2bd9
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E10:
            origin:
            - A247
            - 453
            - 453
            - 0bb73a82ccc1
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - A247
            - 454
            - 454
            - 2e702a68f9f4
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
          E12:
            origin:
            - A247
            - 455
            - 455
            - 100a5a237e0d
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - A247
            - 456
            - 456
            - e47357058e37
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
          E14:
            origin:
            - A247
            - 457
            - 457
            - b62c8da001a7
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
        B247:
          E09:
            origin:
            - B247
            - 582
            - 582
            - 9d2565f66d44
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E10:
            origin:
            - B247
            - 599
            - 599
            - 394b956cf022
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - B247
            - 616
            - 616
            - 9f58b7783b70
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
          E12:
            origin:
            - B247
            - 633
            - 633
            - 2520cd73c136
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - B247
            - 650
            - 650
            - 88d7d813c948
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
          E14:
            origin:
            - B247
            - 667
            - 667
            - 3717d9030a7c
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q23
        type: dict
        value:
          actual_E_label: 8403
          actual_E_fenced_lines:
          - 8405
          - 8408
          source:
          - 491
          - 494
          - bc08f4ddcc7b
          t_consumer:
          - T247
          - 1162
          - 1162
          - 378df3eb6466
          edge_definitions:
            A247:
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
              E14:
              - 667
              - 667
              - 3717d9030a7c
        value_short12: e5218c3afc0e
        exact_value_bytes:
        - 9604
        - 10155
        exact_value_five:
        - 551
        - 0
        - 0
        - 0
        - e5218c3afc0e
      purpose: 根私有对象四个时间半字零初态。
    Q24:
      original_source:
        path: mykernel/fs/fat/inode.c
        version: a039d9803ade
        blob: bd107a4e31a2
        five:
        - 16649
        - 630
        - 0
        - 716
        - df61f4e8397e
        last:
          lines:
          - 631
          - 631
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 192
          - 196
          five:
          - 278
          - 5
          - 0
          - 7
          - 2b021b8bb5a0
        symbol: fat_fill_inode
        bytes_with_LF: "\t// fat_time_fat2unix(sbi, &inode->i_mtime, de->time, de->date, 0);\n\t// inode_set_ctime_to_ts(inode, inode->i_mtime);\n\t// if (sbi->options.isvfat) {\n\t// \tfat_time_fat2unix(sbi, &inode->i_atime, 0, de->adate, 0);\n\t// \tfat_time_fat2unix(sbi, &MSDOS_I(inode)->i_crtime, de->ctime,\n"
      definition:
        path: mykernel/fs/fat/inode.c
        version: a039d9803ade
        blob: bd107a4e31a2
        five:
        - 16649
        - 630
        - 0
        - 716
        - df61f4e8397e
        last:
          lines:
          - 631
          - 631
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 139
          - 202
          five:
          - 2183
          - 64
          - 0
          - 110
          - fce34ca74754
        braces:
        - 140
        - 202
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8415
        - 8415
        - 2b0c5883e1b4
        five:
        - 51
        - 1
        - 0
        - 0
        - 2b0c5883e1b4
        visible_label: '⟦VERIFIED mykernel/fs/fat/inode.c::fat_fill_inode]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8417
        - 8421
        - 2b021b8bb5a0
        five:
        - 278
        - 5
        - 0
        - 7
        - 2b021b8bb5a0
      old_E_use:
        origin:
        - E247
        - 8424
        - 8424
        - ba1e7fe570d1
        five:
        - 173
        - 1
        - 0
        - 0
        - ba1e7fe570d1
        original: '含尾五数 [278,5,0,7,"2b021b8bb5a0"]。Unix inode 换时行全是注释。I192–199 界定未导出活动换时结果。 T 的消费位置为 T247.L1163/8b25cd66a119。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7927
        - 7959
        - e00bb6169002
        five:
        - 611
        - 33
        - 0
        - 0
        - e00bb6169002
        key: /source_quote_index/Q24
        type: dict
        value:
          path: mykernel/fs/fat/inode.c
          symbol: fat_fill_inode
          branch: time
          pin: a039d9803ade
          blob: bd107a4e31a2
          file:
          - 16649
          - 630
          - 0
          - 716
          - df61f4e8397e
          window:
          - 192
          - 196
          - 2b021b8bb5a0
          window_five:
          - 278
          - 5
          - 0
          - 7
          - 2b021b8bb5a0
          claim_and_typed_use: Unix inode 换时行全是注释。I192–199 界定未导出活动换时结果。
          t_consumer:
          - T247
          - 1163
          - 1163
          - 8b25cd66a119
          edge_definition_consumers:
            A247: {}
            B247: {}
          provenance_kind: comment_inside_definition
        value_short12: 7dffa3e168a5
      old_T_use:
        origin:
        - T247
        - 1163
        - 1163
        - 8b25cd66a119
        five:
        - 136
        - 1
        - 0
        - 0
        - 8b25cd66a119
        original: '| Q24 | Unix inode 换时行全是注释。I192–199 界定未导出活动换时结果。 | I.L192–196/2b021b8bb5a0 | 本件边界 |

          '
      old_graph_uses:
        A247: {}
        B247: {}
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q24
        type: dict
        value:
          actual_E_label: 8415
          actual_E_fenced_lines:
          - 8417
          - 8421
          source:
          - 192
          - 196
          - 2b021b8bb5a0
          t_consumer:
          - T247
          - 1163
          - 1163
          - 8b25cd66a119
          edge_definitions:
            A247: {}
            B247: {}
        value_short12: 048f353aab71
        exact_value_bytes:
        - 10162
        - 10343
        exact_value_five:
        - 181
        - 0
        - 0
        - 0
        - 048f353aab71
      purpose: 换时注释仅提供源文位置。
    Q25:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 49
          - 53
          five:
          - 127
          - 5
          - 0
          - 6
          - f1e788f07620
        symbol: vfat_striptail_len
        bytes_with_LF: "\tsize_t len = qname->len;\n\tconst unsigned char *name = qname->name;\n\twhile (len && name[len - 1] == '.')\n\t\tlen--;\n\treturn len;\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 47
          - 54
          five:
          - 185
          - 8
          - 0
          - 6
          - e4d90e19b36a
        braces:
        - 48
        - 54
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8428
        - 8428
        - 250ed6c659cd
        five:
        - 60
        - 1
        - 0
        - 0
        - 250ed6c659cd
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_striptail_len]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8430
        - 8434
        - f1e788f07620
        five:
        - 127
        - 5
        - 0
        - 6
        - f1e788f07620
      old_E_use:
        origin:
        - E247
        - 8437
        - 8437
        - 35fba1c0c6a4
        five:
        - 166
        - 1
        - 0
        - 0
        - 35fba1c0c6a4
        original: '含尾五数 [127,5,0,6,"f1e788f07620"]。从 qname->len 开始逐个剪尾点，内部点保留。题给是 ASCII。 T 的消费位置为 T247.L1164/c2ba753a670c。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7959
        - 7993
        - 478fdc877ec2
        five:
        - 636
        - 35
        - 0
        - 0
        - 478fdc877ec2
        key: /source_quote_index/Q25
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_striptail_len
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 49
          - 53
          - f1e788f07620
          window_five:
          - 127
          - 5
          - 0
          - 6
          - f1e788f07620
          claim_and_typed_use: 从 qname->len 开始逐个剪尾点，内部点保留。题给是 ASCII。
          t_consumer:
          - T247
          - 1164
          - 1164
          - c2ba753a670c
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: 0a27ecb10261
      old_T_use:
        origin:
        - T247
        - 1164
        - 1164
        - c2ba753a670c
        five:
        - 118
        - 1
        - 0
        - 0
        - c2ba753a670c
        original: '| Q25 | 从 qname->len 开始逐个剪尾点，内部点保留。题给是 ASCII。 | V.L49–53/f1e788f07620 | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q25
        type: dict
        value:
          actual_E_label: 8428
          actual_E_fenced_lines:
          - 8430
          - 8434
          source:
          - 49
          - 53
          - f1e788f07620
          t_consumer:
          - T247
          - 1164
          - 1164
          - c2ba753a670c
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 330f4c669392
        exact_value_bytes:
        - 10350
        - 10589
        exact_value_five:
        - 239
        - 0
        - 0
        - 0
        - 330f4c669392
      purpose: 裁尾点号循环及长度返回。
    Q26:
      original_source:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 192
          - 194
          five:
          - 112
          - 3
          - 0
          - 18
          - 5f23dec0f944
        symbol: msdos_dir_entry
        bytes_with_LF: "\t\t__le32\tsize;\t\t\t\t/* file size (in bytes)\n\t\t\t\t\t\t\t\t\t\t-DIR_FileSize- */\n\t}__attribute__((packed)) msdos_dirent_s;\n"
      definition:
        path: mykernel/include/uapi/linux/msdos_fs.h
        version: a039d9803ade
        blob: bab4f2fcbc97
        five:
        - 7817
        - 215
        - 0
        - 949
        - fb6501783613
        last:
          lines:
          - 216
          - 216
          five:
          - 36
          - 0
          - 0
          - 0
          - c38ec040b554
        window:
          lines:
          - 171
          - 194
          five:
          - 855
          - 24
          - 0
          - 184
          - 0ed85007d176
        braces:
        - 171
        - 194
      classification: STRUCT_TYPE_DEFINITION
      formal: true
      old_E_label:
        origin:
        - E247
        - 8441
        - 8441
        - 729097537c4f
        five:
        - 67
        - 1
        - 0
        - 0
        - 729097537c4f
        visible_label: '⟦VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8443
        - 8445
        - 5f23dec0f944
        five:
        - 112
        - 3
        - 0
        - 18
        - 5f23dec0f944
      old_E_use:
        origin:
        - E247
        - 8448
        - 8448
        - b068730ae56d
        five:
        - 179
        - 1
        - 0
        - 0
        - b068730ae56d
        original: '含尾五数 [112,3,0,18,"5f23dec0f944"]。size 的 __le32 成员及 packed 收束给出 32 字节，size 无本期模型事件。 T 的消费位置为 T247.L1165/af93d8e5f976。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 7993
        - 8027
        - 80fac7cc1a69
        five:
        - 658
        - 35
        - 0
        - 0
        - 80fac7cc1a69
        key: /source_quote_index/Q26
        type: dict
        value:
          path: mykernel/include/uapi/linux/msdos_fs.h
          symbol: msdos_dir_entry
          branch: time
          pin: a039d9803ade
          blob: bab4f2fcbc97
          file:
          - 7817
          - 215
          - 0
          - 949
          - fb6501783613
          window:
          - 192
          - 194
          - 5f23dec0f944
          window_five:
          - 112
          - 3
          - 0
          - 18
          - 5f23dec0f944
          claim_and_typed_use: size 的 __le32 成员及 packed 收束给出 32 字节，size 无本期模型事件。
          t_consumer:
          - T247
          - 1165
          - 1165
          - af93d8e5f976
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: b9f70b24c5ca
      old_T_use:
        origin:
        - T247
        - 1165
        - 1165
        - af93d8e5f976
        five:
        - 132
        - 1
        - 0
        - 0
        - af93d8e5f976
        original: '| Q26 | size 的 __le32 成员及 packed 收束给出 32 字节，size 无本期模型事件。 | U.L192–194/5f23dec0f944 | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q26
        type: dict
        value:
          actual_E_label: 8441
          actual_E_fenced_lines:
          - 8443
          - 8445
          source:
          - 192
          - 194
          - 5f23dec0f944
          t_consumer:
          - T247
          - 1165
          - 1165
          - af93d8e5f976
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 81068ed517db
        exact_value_bytes:
        - 10596
        - 10837
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - 81068ed517db
      purpose: 从结构体定义闭括号确认打包边界。
    Q27:
      original_source:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 199
          - 203
          five:
          - 116
          - 5
          - 0
          - 3
          - 635a3c265207
        symbol: vfat_dir_inode_operations
        bytes_with_LF: "inode_ops_s vfat_dir_inode_operations = \n{\n\t.create = FAT32_create,\n\t.lookup = FAT32_lookup,\n\t.mkdir = FAT32_mkdir,\n"
      definition:
        path: mykernel/fs/fat/myos_fat32_namei.c
        version: a039d9803ade
        blob: 9b834043d7c7
        five:
        - 5258
        - 208
        - 0
        - 210
        - 0101e46d0637
        last:
          lines:
          - 209
          - 209
          five:
          - 2
          - 0
          - 0
          - 0
          - df3982fd6101
        window:
          lines:
          - 199
          - 209
          five:
          - 254
          - 10
          - 0
          - 8
          - 0fad27fbb35d
        braces:
        - 200
        - 209
      classification: FILE_SCOPE_INITIALIZED_OBJECT
      formal: false
      old_E_label:
        origin:
        - E247
        - 8452
        - 8452
        - 9f8ea8584ff9
        five:
        - 73
        - 1
        - 0
        - 0
        - 9f8ea8584ff9
        visible_label: '⟦VERIFIED mykernel/fs/fat/myos_fat32_namei.c::vfat_dir_inode_operations]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8454
        - 8458
        - 635a3c265207
        five:
        - 116
        - 5
        - 0
        - 3
        - 635a3c265207
      old_E_use:
        origin:
        - E247
        - 8461
        - 8461
        - 08e10006d44c
        five:
        - 178
        - 1
        - 0
        - 0
        - 08e10006d44c
        original: '含尾五数 [116,5,0,3,"635a3c265207"]。目录操作表初始化同时绑定 create、lookup、mkdir，保留三入口身份。 T 的消费位置为 T247.L1166/c4479b0d2209。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 8027
        - 8059
        - 1b1c66e7b92c
        five:
        - 648
        - 33
        - 0
        - 0
        - 1b1c66e7b92c
        key: /source_quote_index/Q27
        type: dict
        value:
          path: mykernel/fs/fat/myos_fat32_namei.c
          symbol: vfat_dir_inode_operations
          branch: time
          pin: a039d9803ade
          blob: 9b834043d7c7
          file:
          - 5258
          - 208
          - 0
          - 210
          - 0101e46d0637
          window:
          - 199
          - 203
          - 635a3c265207
          window_five:
          - 116
          - 5
          - 0
          - 3
          - 635a3c265207
          claim_and_typed_use: 目录操作表初始化同时绑定 create、lookup、mkdir，保留三入口身份。
          t_consumer:
          - T247
          - 1166
          - 1166
          - c4479b0d2209
          edge_definition_consumers:
            A247: {}
            B247: {}
          provenance_kind: initialized_struct_object_definition
        value_short12: eb36788273c0
      old_T_use:
        origin:
        - T247
        - 1166
        - 1166
        - c4479b0d2209
        five:
        - 141
        - 1
        - 0
        - 0
        - c4479b0d2209
        original: '| Q27 | 目录操作表初始化同时绑定 create、lookup、mkdir，保留三入口身份。 | L.L199–203/635a3c265207 | 本件边界 |

          '
      old_graph_uses:
        A247: {}
        B247: {}
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q27
        type: dict
        value:
          actual_E_label: 8452
          actual_E_fenced_lines:
          - 8454
          - 8458
          source:
          - 199
          - 203
          - 635a3c265207
          t_consumer:
          - T247
          - 1166
          - 1166
          - c4479b0d2209
          edge_definitions:
            A247: {}
            B247: {}
        value_short12: dc3579f65474
        exact_value_bytes:
        - 10844
        - 11025
        exact_value_five:
        - 181
        - 0
        - 0
        - 0
        - dc3579f65474
      purpose: 文件作用域对象含三个真实指针绑定，其中 lookup 和 create 分别接两条旧专题链。
    Q28:
      original_source:
        path: mykernel/fs/fat/myos_fat32.c
        version: a039d9803ade
        blob: 447307aaa4b1
        five:
        - 13764
        - 509
        - 509
        - 626
        - 04503a4f9a52
        last:
          lines:
          - 510
          - 510
          five:
          - 2
          - 0
          - 0
          - 0
          - 73db0c6d11af
        window:
          lines:
          - 485
          - 487
          five:
          - 186
          - 3
          - 3
          - 3
          - 6802d6de241b
        symbol: read_fat32_superblock
        bytes_with_LF: "\t//fat32 root inode\r\n\tsbp->s_root->d_inode->private_idx_info = kmalloc(sizeof(FAT32_inode_info_s), GFP_KERNEL);\r\n\tfinode = (FAT32_inode_info_s *)sbp->s_root->d_inode->private_idx_info;\r\n"
      definition:
        path: mykernel/fs/fat/myos_fat32.c
        version: a039d9803ade
        blob: 447307aaa4b1
        five:
        - 13764
        - 509
        - 509
        - 626
        - 04503a4f9a52
        last:
          lines:
          - 510
          - 510
          five:
          - 2
          - 0
          - 0
          - 0
          - 73db0c6d11af
        window:
          lines:
          - 421
          - 497
          five:
          - 2773
          - 77
          - 77
          - 89
          - aa47b1308ba8
        braces:
        - 422
        - 497
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8465
        - 8465
        - 0cfea846a1d8
        five:
        - 63
        - 1
        - 0
        - 0
        - 0cfea846a1d8
        visible_label: '⟦VERIFIED mykernel/fs/fat/myos_fat32.c::read_fat32_superblock]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8467
        - 8469
        - 6802d6de241b
        five:
        - 186
        - 3
        - 3
        - 3
        - 6802d6de241b
      old_E_use:
        origin:
        - E247
        - 8472
        - 8472
        - 7b35e1e343c7
        five:
        - 173
        - 1
        - 0
        - 0
        - 7b35e1e343c7
        original: '含尾五数 [186,3,3,3,"6802d6de241b"]。根项 private_idx_info 用 kmalloc，finode 指向根 inode 的该私有对象。 T 的消费位置为 T247.L1167/4b8ca5b9a019。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 8059
        - 8103
        - 63f1359c80d8
        five:
        - 855
        - 45
        - 0
        - 0
        - 63f1359c80d8
        key: /source_quote_index/Q28
        type: dict
        value:
          path: mykernel/fs/fat/myos_fat32.c
          symbol: read_fat32_superblock
          branch: time
          pin: a039d9803ade
          blob: 447307aaa4b1
          file:
          - 13764
          - 509
          - 509
          - 626
          - 04503a4f9a52
          window:
          - 485
          - 487
          - 6802d6de241b
          window_five:
          - 186
          - 3
          - 3
          - 3
          - 6802d6de241b
          claim_and_typed_use: 根项 private_idx_info 用 kmalloc，finode 指向根 inode 的该私有对象。
          t_consumer:
          - T247
          - 1167
          - 1167
          - 4b8ca5b9a019
          edge_definition_consumers:
            A247:
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
              E14:
              - 667
              - 667
              - 3717d9030a7c
          provenance_kind: comment_and_live_body
        value_short12: 2dbd0bfd43c7
      old_T_use:
        origin:
        - T247
        - 1167
        - 1167
        - 4b8ca5b9a019
        five:
        - 152
        - 1
        - 0
        - 0
        - 4b8ca5b9a019
        original: '| Q28 | 根项 private_idx_info 用 kmalloc，finode 指向根 inode 的该私有对象。 | S.L485–487/6802d6de241b | E09, E10, E11, E12, E13, E14 |

          '
      old_graph_uses:
        A247:
          E09:
            origin:
            - A247
            - 452
            - 452
            - 70857abe2bd9
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E10:
            origin:
            - A247
            - 453
            - 453
            - 0bb73a82ccc1
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - A247
            - 454
            - 454
            - 2e702a68f9f4
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
          E12:
            origin:
            - A247
            - 455
            - 455
            - 100a5a237e0d
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - A247
            - 456
            - 456
            - e47357058e37
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
          E14:
            origin:
            - A247
            - 457
            - 457
            - b62c8da001a7
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
        B247:
          E09:
            origin:
            - B247
            - 582
            - 582
            - 9d2565f66d44
            direction:
            - parent_private_create_time_cs
            - new_short_ctime_cs
            ordered:
            - E08
            - parent_source
            - create_time_cs
          E10:
            origin:
            - B247
            - 599
            - 599
            - 394b956cf022
            direction:
            - parent_private_write_time
            - new_short_time
            ordered:
            - E08
            - parent_source
            - write_time
          E11:
            origin:
            - B247
            - 616
            - 616
            - 9f58b7783b70
            direction:
            - parent_private_write_date
            - new_short_date
            ordered:
            - E08
            - parent_source
            - write_date
          E12:
            origin:
            - B247
            - 633
            - 633
            - 2520cd73c136
            direction:
            - parent_private_create_time
            - new_short_ctime
            ordered:
            - E08
            - parent_source
            - create_time
          E13:
            origin:
            - B247
            - 650
            - 650
            - 88d7d813c948
            direction:
            - parent_private_create_date
            - new_short_cdate
            ordered:
            - E08
            - parent_source
            - create_date
          E14:
            origin:
            - B247
            - 667
            - 667
            - 3717d9030a7c
            direction:
            - parent_private_access_date
            - new_short_adate
            ordered:
            - E08
            - parent_source
            - access_date
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q28
        type: dict
        value:
          actual_E_label: 8465
          actual_E_fenced_lines:
          - 8467
          - 8469
          source:
          - 485
          - 487
          - 6802d6de241b
          t_consumer:
          - T247
          - 1167
          - 1167
          - 4b8ca5b9a019
          edge_definitions:
            A247:
              E09:
              - 452
              - 452
              - 70857abe2bd9
              E10:
              - 453
              - 453
              - 0bb73a82ccc1
              E11:
              - 454
              - 454
              - 2e702a68f9f4
              E12:
              - 455
              - 455
              - 100a5a237e0d
              E13:
              - 456
              - 456
              - e47357058e37
              E14:
              - 457
              - 457
              - b62c8da001a7
            B247:
              E09:
              - 582
              - 582
              - 9d2565f66d44
              E10:
              - 599
              - 599
              - 394b956cf022
              E11:
              - 616
              - 616
              - 9f58b7783b70
              E12:
              - 633
              - 633
              - 2520cd73c136
              E13:
              - 650
              - 650
              - 88d7d813c948
              E14:
              - 667
              - 667
              - 3717d9030a7c
        value_short12: 0e5607d818b0
        exact_value_bytes:
        - 11032
        - 11583
        exact_value_five:
        - 551
        - 0
        - 0
        - 0
        - 0e5607d818b0
      purpose: 根私有索引 kmalloc 及根 finode 绑定。
    Q29:
      original_source:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 214
          - 218
          five:
          - 156
          - 5
          - 0
          - 5
          - 54b23c8bcbe0
        symbol: vfat_add_entry
        bytes_with_LF: "\terr = vfat_build_slots(dir, qname->name, len, is_dir, cluster, slots, &nr_slots);\n\tif (err)\n\t\tgoto cleanup;\n\n\terr = fat_add_entries(dir, slots, nr_slots);\n"
      definition:
        path: mykernel/fs/fat/namei_vfat.c
        version: a039d9803ade
        blob: ab8f748f3b82
        five:
        - 7966
        - 322
        - 0
        - 298
        - 6542e80090fd
        last:
          lines:
          - 323
          - 323
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 199
          - 223
          five:
          - 553
          - 25
          - 0
          - 20
          - 2732d6d7eae8
        braces:
        - 201
        - 223
      classification: FUNCTION_BODY
      formal: true
      old_E_label:
        origin:
        - E247
        - 8476
        - 8476
        - 341821f2a1ae
        five:
        - 56
        - 1
        - 0
        - 0
        - 341821f2a1ae
        visible_label: '⟦VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_add_entry]

          '
        mapping: U+27E6 对应原标签起始 U+005B
      old_E_fence:
        origin:
        - E247
        - 8478
        - 8482
        - 54b23c8bcbe0
        five:
        - 156
        - 5
        - 0
        - 5
        - 54b23c8bcbe0
      old_E_use:
        origin:
        - E247
        - 8485
        - 8485
        - 9c12eef994ef
        five:
        - 179
        - 1
        - 0
        - 0
        - 9c12eef994ef
        original: '含尾五数 [156,5,0,5,"54b23c8bcbe0"]。构造成功后把 dir、slots、nr_slots 交 fat_add_entries，界定缓冲区交接。 T 的消费位置为 T247.L1168/6cd2a776590b。

          '
      old_E_typed_entry:
        origin:
        - E247
        - 8103
        - 8136
        - 5bc51c19378d
        five:
        - 640
        - 34
        - 0
        - 0
        - 5bc51c19378d
        key: /source_quote_index/Q29
        type: dict
        value:
          path: mykernel/fs/fat/namei_vfat.c
          symbol: vfat_add_entry
          branch: time
          pin: a039d9803ade
          blob: ab8f748f3b82
          file:
          - 7966
          - 322
          - 0
          - 298
          - 6542e80090fd
          window:
          - 214
          - 218
          - 54b23c8bcbe0
          window_five:
          - 156
          - 5
          - 0
          - 5
          - 54b23c8bcbe0
          claim_and_typed_use: 构造成功后把 dir、slots、nr_slots 交 fat_add_entries，界定缓冲区交接。
          t_consumer:
          - T247
          - 1168
          - 1168
          - 6cd2a776590b
          edge_definition_consumers:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
          provenance_kind: definition_window
        value_short12: 4db65b36aac4
      old_T_use:
        origin:
        - T247
        - 1168
        - 1168
        - 6cd2a776590b
        five:
        - 133
        - 1
        - 0
        - 0
        - 6cd2a776590b
        original: '| Q29 | 构造成功后把 dir、slots、nr_slots 交 fat_add_entries，界定缓冲区交接。 | V.L214–218/54b23c8bcbe0 | E08 |

          '
      old_graph_uses:
        A247:
          E08:
            origin:
            - A247
            - 451
            - 451
            - 46d5f847ccb5
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
        B247:
          E08:
            origin:
            - B247
            - 565
            - 565
            - b51dda08bcf3
            direction:
            - trimmed_name_and_allocation
            - short_slot
            ordered:
            - name_and_trim_length
            - allocation
            - shortname_and_walk
      old_machine_count:
        origin:
        - ASC247
        - 1
        - 1
        - c91e69336d2c
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
        key: /quote_reopen_total_by_slot/Q29
        type: dict
        value:
          actual_E_label: 8476
          actual_E_fenced_lines:
          - 8478
          - 8482
          source:
          - 214
          - 218
          - 54b23c8bcbe0
          t_consumer:
          - T247
          - 1168
          - 1168
          - 6cd2a776590b
          edge_definitions:
            A247:
              E08:
              - 451
              - 451
              - 46d5f847ccb5
            B247:
              E08:
              - 565
              - 565
              - b51dda08bcf3
        value_short12: 4cfc170f36f5
        exact_value_bytes:
        - 11590
        - 11831
        exact_value_five:
        - 241
        - 0
        - 0
        - 0
        - 4cfc170f36f5
      purpose: 构造成功后添加接口实参和交接，实际持久化待原证。
  propagation:
    families:
      author_247:
      - 29
      - 29
      - 0
      P6_247_independent_historical:
      - 29
      - 28
      - 1
      P6_247_formal_subset:
      - 28
      - 28
      - 0
      P6_248:
      - 36
      - 36
      - 0
      location_248_count: 1
      P6_249:
      - 22
      - 22
      - 0
      location_249_count: 2
    older_locations:
      M247 L233–244:
        source:
          origin:
          - M247
          - 233
          - 244
          - 34fcb283d7b5
          five:
          - 182
          - 12
          - 0
          - 0
          - 34fcb283d7b5
        purpose: 作者公布自检及逐件预算
        preceding_quota_as_labeled: 29/29/0
      M247 L265:
        source:
          origin:
          - M247
          - 265
          - 265
          - 1f7ed8201f63
          five:
          - 279
          - 1
          - 0
          - 0
          - 1f7ed8201f63
        purpose: 作者公布摘要
        preceding_quota_as_labeled: 29/29/0
      E247 L8142:
        source:
          origin:
          - E247
          - 8142
          - 8142
          - 12c4b9a21174
          five:
          - 20
          - 1
          - 0
          - 0
          - 12c4b9a21174
        purpose: E 把29项全记正式
        preceding_quota_as_labeled: 29
      E247 Q27 类型字段:
        source:
          origin:
          - E247
          - 8027
          - 8058
          - bb4bd201cbcb
          five:
          - 641
          - 32
          - 0
          - 0
          - bb4bd201cbcb
        purpose: 初始化对象的有型来源
        preceding_quota_as_labeled: initialized_struct_object_definition
      E247 Q27 正文实物:
        source:
          origin:
          - E247
          - 8450
          - 8461
          - e938eec8e42d
          five:
          - 386
          - 12
          - 0
          - 3
          - e938eec8e42d
        purpose: 原标签、围栏、用途和签
        preceding_quota_as_labeled: 29
      AHB247 p6:
        source:
          origin:
          - AHB247
          - 1
          - 1
          - 256bd822986f
          five:
          - 1378
          - 1
          - 0
          - 0
          - 256bd822986f
          key: /p6
          type: str
          value: 29/29/0
          value_short12: 6b0af7d9f2d7
          exact_value_bytes:
          - 793
          - 802
          exact_value_five:
          - 9
          - 0
          - 0
          - 0
          - 6b0af7d9f2d7
        purpose: 作者本人交回原单字段
        preceding_quota_as_labeled: 29/29/0
      AHB247 summary:
        source:
          origin:
          - AHB247
          - 1
          - 1
          - 256bd822986f
          five:
          - 1378
          - 1
          - 0
          - 0
          - 256bd822986f
          key: /public_summary
          type: str
          value: 第247批六件作者稿已冻结。FAT 短目录项的查找与构造共16案、14边。每图224/130/94/130，四案每图56/35/21/35，P6为29/29/0。分别补取七个旧原生事件、138笔初发诊断及25个来源键，另核1处诊断及12项规约。U247-01为新增技术待证，作者冻结139/3/97/239。R245-01、R245-03、R246-01及两份旧D00待独审。完整本地P9与项目运行未做，发表后G04待办。作者 EXEC-107，gpt-6.2-sol / max，UNATTESTED。
          value_short12: 74ad8537152e
          exact_value_bytes:
          - 892
          - 1376
          exact_value_five:
          - 484
          - 0
          - 0
          - 0
          - 74ad8537152e
        purpose: 作者本人交回原单摘要
        preceding_quota_as_labeled: 29/29/0
      HB247 p6:
        source:
          origin:
          - HB247
          - 21
          - 21
          - 62d07d2967ff
          five:
          - 19
          - 1
          - 0
          - 0
          - 62d07d2967ff
          key: /p6
          type: str
          value: 29/29/0
          value_short12: 6b0af7d9f2d7
        purpose: 作者交回字段
        preceding_quota_as_labeled: 29/29/0
      HB247 summary:
        source:
          origin:
          - HB247
          - 24
          - 24
          - 1ffb42695649
          five:
          - 505
          - 1
          - 0
          - 0
          - 1ffb42695649
          key: /public_summary
          type: str
          value: 第247批六件作者稿已冻结。FAT 短目录项的查找与构造共16案、14边。每图224/130/94/130，四案每图56/35/21/35，P6为29/29/0。分别补取七个旧原生事件、138笔初发诊断及25个来源键，另核1处诊断及12项规约。U247-01为新增技术待证，作者冻结139/3/97/239。R245-01、R245-03、R246-01及两份旧D00待独审。完整本地P9与项目运行未做，发表后G04待办。作者 EXEC-107，gpt-6.2-sol / max，UNATTESTED。
          value_short12: 74ad8537152e
        purpose: 作者交回摘要
        preceding_quota_as_labeled: 29/29/0
      SUMMARY247:
        source:
          origin:
          - SUMMARY247
          - 1
          - 1
          - 664678318fd2
          five:
          - 483
          - 1
          - 0
          - 0
          - 664678318fd2
        purpose: 作者公开摘要
        preceding_quota_as_labeled: 29/29/0
      STOP247 /P6:
        source:
          origin:
          - STOP247
          - 105
          - 105
          - d47c7ab647fb
          five:
          - 19
          - 1
          - 0
          - 0
          - d47c7ab647fb
          key: /P6
          type: str
          value: 29/29/0
          value_short12: 6b0af7d9f2d7
        purpose: 作者停笔字段
        preceding_quota_as_labeled: 29/29/0
      ASC247 /P6:
        source:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /P6
          type: dict
          value:
            verified_claims: 29
            quotes_reconfirmed: 29
            downgraded_to_inferred: 0
          value_short12: 5dd53eba8424
          exact_value_bytes:
          - 599
          - 672
          exact_value_five:
          - 73
          - 0
          - 0
          - 0
          - 5dd53eba8424
        purpose: 作者机器自检
        preceding_quota_as_labeled: 29/29/0
      ASC247 /P6_count_by_file:
        source:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /P6_count_by_file
          type: dict
          value:
            MANIFEST.md: 0
            kernel-fat-directory-time-fields.md: 0
            facts-and-boundaries.yaml: 0
            kernel-fat-directory-time-fields-paths.dot: 0
            deferred-findings.yaml: 0
            evidence.md: 29
          value_short12: 2db26b193cd6
          exact_value_bytes:
          - 692
          - 870
          exact_value_five:
          - 178
          - 0
          - 0
          - 0
          - 2db26b193cd6
        purpose: 作者机器逐件计量
        preceding_quota_as_labeled:
          M: 0
          T: 0
          A: 0
          B: 0
          D: 0
          E: 29
      STATE247 /author_freeze/p6:
        source:
          origin:
          - STATE247
          - 205
          - 205
          - 04701e765b69
          five:
          - 21
          - 1
          - 0
          - 0
          - 04701e765b69
        purpose: 主线冻结作者字段
        preceding_quota_as_labeled: 29/29/0
      STATE247 /author_freeze/public_summary:
        source:
          origin:
          - STATE247
          - 207
          - 207
          - 3d5e696e439b
          five:
          - 508
          - 1
          - 0
          - 0
          - 3d5e696e439b
        purpose: 主线冻结作者摘要
        preceding_quota_as_labeled: 29/29/0
      STATE247 /author_final_readback/P6:
        source:
          origin:
          - STATE247
          - 322
          - 322
          - 636a032c6ce0
          five:
          - 21
          - 1
          - 0
          - 0
          - 636a032c6ce0
        purpose: 主线停笔分账
        preceding_quota_as_labeled: 29/29/0
      STATE247 /mainline_verdict/recheck_p6:
        source:
          origin:
          - STATE247
          - 360
          - 360
          - 11aabfccbd5f
          five:
          - 29
          - 1
          - 0
          - 0
          - 11aabfccbd5f
        purpose: 正式主线字段
        preceding_quota_as_labeled: 29/28/1
      STATE247 /mainline_verdict/public_summary:
        source:
          origin:
          - STATE247
          - 361
          - 361
          - 176c15285ca4
          five:
          - 477
          - 1
          - 0
          - 0
          - 176c15285ca4
        purpose: 主线采纳摘要
        preceding_quota_as_labeled: 29/28/1
      STATE247 /mainline_verdict/open_questions:
        source:
          origin:
          - STATE247
          - 364
          - 364
          - 1e23e38175b7
          five:
          - 101
          - 1
          - 0
          - 0
          - 1e23e38175b7
        purpose: 主线待独审范围
        preceding_quota_as_labeled: 29/28/1
      ADOPT247R /recheck_p6:
        source:
          origin:
          - ADOPT247R
          - 8
          - 8
          - 05387254c1ba
          five:
          - 27
          - 1
          - 0
          - 0
          - 05387254c1ba
          key: /recheck_p6
          type: str
          value: 29/28/1
          value_short12: 910cc7e2ea3e
        purpose: 带采纳原单字段
        preceding_quota_as_labeled: 29/28/1
      HB247R /recheck_p6:
        source:
          origin:
          - HB247R
          - 8
          - 8
          - 05387254c1ba
          five:
          - 27
          - 1
          - 0
          - 0
          - 05387254c1ba
          key: /recheck_p6
          type: str
          value: 29/28/1
          value_short12: 910cc7e2ea3e
        purpose: 具名独审交回字段
        preceding_quota_as_labeled: 29/28/1
      ASC247R /recheck_p6:
        source:
          origin:
          - ASC247R
          - 6689
          - 6689
          - 05387254c1ba
          five:
          - 27
          - 1
          - 0
          - 0
          - 05387254c1ba
          key: /recheck_p6
          type: str
          value: 29/28/1
          value_short12: 910cc7e2ea3e
        purpose: 具名独审机器自检字段
        preceding_quota_as_labeled: 29/28/1
      C317 Q27:
        source:
          origin:
          - C317
          - 198
          - 198
          - 0ba174244e71
          five:
          - 72
          - 1
          - 0
          - 0
          - 0ba174244e71
        purpose: 源窗初始给定
        preceding_quota_as_labeled: Q27
      C317 P6 条件:
        source:
          origin:
          - C317
          - 275
          - 275
          - d4965ad9b34f
          five:
          - 1025
          - 1
          - 0
          - 0
          - d4965ad9b34f
        purpose: 全合格时的设计预算
        preceding_quota_as_labeled: CONDITIONAL
      P2 协议:
        source:
          origin:
          - P2
          - 28
          - 28
          - a7eedae7f2d1
          five:
          - 143
          - 1
          - 0
          - 0
          - a7eedae7f2d1
        purpose: 正式定义体资格
        preceding_quota_as_labeled: 函数、宏、结构体类型定义
      工作令 §28:
        source:
          origin:
          - ORDER
          - 541
          - 550
          - f46d8a0d3474
          five:
          - 1309
          - 10
          - 0
          - 0
          - f46d8a0d3474
        purpose: 普通定位独计
        preceding_quota_as_labeled: 历史现场
      AD242 Q18:
        source:
          origin:
          - AD242
          - 228
          - 232
          - c3b475bc6d94
          five:
          - 1468
          - 5
          - 0
          - 0
          - c3b475bc6d94
        purpose: 同类对象初始化先例
        preceding_quota_as_labeled: 18/17/1
      I247 Q27:
        source:
          origin:
          - I247
          - 100
          - 100
          - 2ff5edd4f2aa
          five:
          - 670
          - 1
          - 0
          - 0
          - 2ff5edd4f2aa
        purpose: 首退说明
        preceding_quota_as_labeled: 29/28/1
      I247 Q27 表:
        source:
          origin:
          - I247
          - 130
          - 130
          - e6cb76298497
          five:
          - 100
          - 1
          - 0
          - 0
          - e6cb76298497
        purpose: 逐槽普通
        preceding_quota_as_labeled: 普通定位
      I247 R247-01 六列:
        source:
          origin:
          - I247
          - 494
          - 494
          - fc1417915110
          five:
          - 367
          - 1
          - 0
          - 0
          - fc1417915110
        purpose: 实物与当前 OPEN
        preceding_quota_as_labeled: OPEN
      I247 终判:
        source:
          origin:
          - I247
          - 498
          - 498
          - 7e35c8021c3a
          five:
          - 330
          - 1
          - 0
          - 0
          - 7e35c8021c3a
        purpose: 限制与历史两分类
        preceding_quota_as_labeled: RETURN_DOCUMENTATION
      AD247 作者头:
        source:
          origin:
          - AD247
          - 66
          - 68
          - 2ed4733037b5
          five:
          - 34
          - 3
          - 0
          - 0
          - 2ed4733037b5
        purpose: 作者与独审分别传播
        preceding_quota_as_labeled:
        - 29/29/0
        - 29/28/1
      K247 摘要:
        source:
          origin:
          - K247
          - 81
          - 81
          - a7dfd2ab9c96
          five:
          - 958
          - 1
          - 0
          - 0
          - a7dfd2ab9c96
        purpose: 当前公开检查点
        preceding_quota_as_labeled: 29/28/1
    per_file:
      M:
        file: MANIFEST.md
        claim: 0
        count_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /P6_count_by_file/MANIFEST.md
          type: int
          value: 0
          value_short12: 5feceb66ffc8
          exact_value_bytes:
          - 707
          - 708
          exact_value_five:
          - 1
          - 0
          - 0
          - 0
          - 5feceb66ffc8
        file_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /per_file_final/MANIFEST.md
          type: dict
          value:
            five:
            - 238706
            - 470
            - 0
            - 0
            - dd0d016275c3
            bytes: 238706
            blob: f2733104aad5
            sha256_short12: dd0d016275c3
            tail:
            - 470
            - 470
            - 43824f78842c
            signed_at: '2026-12-27T22:02:22.606524+08:00'
          value_short12: fd5871d338ce
          exact_value_bytes:
          - 903
          - 1091
          exact_value_five:
          - 188
          - 0
          - 0
          - 0
          - fd5871d338ce
      T:
        file: kernel-fat-directory-time-fields.md
        claim: 0
        count_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /P6_count_by_file/kernel-fat-directory-time-fields.md
          type: int
          value: 0
          value_short12: 5feceb66ffc8
          exact_value_bytes:
          - 747
          - 748
          exact_value_five:
          - 1
          - 0
          - 0
          - 0
          - 5feceb66ffc8
        file_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /per_file_final/kernel-fat-directory-time-fields.md
          type: dict
          value:
            five:
            - 229805
            - 1192
            - 0
            - 0
            - c73378def5fe
            bytes: 229805
            blob: 42106b0d726d
            sha256_short12: c73378def5fe
            tail:
            - 1192
            - 1192
            - 951a88d1d0e0
            signed_at: '2026-12-27T21:56:10.067891+08:00'
          value_short12: 83d16728e78c
          exact_value_bytes:
          - 1130
          - 1321
          exact_value_five:
          - 191
          - 0
          - 0
          - 0
          - 83d16728e78c
      A:
        file: facts-and-boundaries.yaml
        claim: 0
        count_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /P6_count_by_file/facts-and-boundaries.yaml
          type: int
          value: 0
          value_short12: 5feceb66ffc8
          exact_value_bytes:
          - 777
          - 778
          exact_value_five:
          - 1
          - 0
          - 0
          - 0
          - 5feceb66ffc8
        file_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /per_file_final/facts-and-boundaries.yaml
          type: dict
          value:
            five:
            - 213990
            - 700
            - 0
            - 0
            - 9386eff90ef4
            bytes: 213990
            blob: 72e26f6e2368
            sha256_short12: 9386eff90ef4
            tail:
            - 700
            - 700
            - '515369635065'
            signed_at: '2026-12-27T21:36:08.193421+08:00'
          value_short12: b775e01cef7b
          exact_value_bytes:
          - 1350
          - 1538
          exact_value_five:
          - 188
          - 0
          - 0
          - 0
          - b775e01cef7b
      B:
        file: kernel-fat-directory-time-fields-paths.dot
        claim: 0
        count_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /P6_count_by_file/kernel-fat-directory-time-fields-paths.dot
          type: int
          value: 0
          value_short12: 5feceb66ffc8
          exact_value_bytes:
          - 824
          - 825
          exact_value_five:
          - 1
          - 0
          - 0
          - 0
          - 5feceb66ffc8
        file_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /per_file_final/kernel-fat-directory-time-fields-paths.dot
          type: dict
          value:
            five:
            - 247767
            - 686
            - 0
            - 0
            - 2631bc06eb6c
            bytes: 247767
            blob: 4dedc68a6a44
            sha256_short12: 2631bc06eb6c
            tail:
            - 686
            - 686
            - 87c7791f1a4f
            signed_at: '2026-12-27T21:36:08.207209+08:00'
          value_short12: a9cf18e09238
          exact_value_bytes:
          - 1584
          - 1772
          exact_value_five:
          - 188
          - 0
          - 0
          - 0
          - a9cf18e09238
      D:
        file: deferred-findings.yaml
        claim: 0
        count_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /P6_count_by_file/deferred-findings.yaml
          type: int
          value: 0
          value_short12: 5feceb66ffc8
          exact_value_bytes:
          - 851
          - 852
          exact_value_five:
          - 1
          - 0
          - 0
          - 0
          - 5feceb66ffc8
        file_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /per_file_final/deferred-findings.yaml
          type: dict
          value:
            five:
            - 6832823
            - 7277
            - 0
            - 0
            - f82a173b4383
            bytes: 6832823
            blob: d075ff8e0d87
            sha256_short12: f82a173b4383
            tail:
            - 7277
            - 7277
            - 6976e51813a8
            signed_at: '2026-12-27T21:54:27.809390+08:00'
          value_short12: 86d6f3a8dd5e
          exact_value_bytes:
          - 1798
          - 1991
          exact_value_five:
          - 193
          - 0
          - 0
          - 0
          - 86d6f3a8dd5e
      E:
        file: evidence.md
        claim: 29
        count_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /P6_count_by_file/evidence.md
          type: int
          value: 29
          value_short12: 35135aaa6cc2
          exact_value_bytes:
          - 867
          - 869
          exact_value_five:
          - 2
          - 0
          - 0
          - 0
          - 35135aaa6cc2
        file_field:
          origin:
          - ASC247
          - 1
          - 1
          - c91e69336d2c
          five:
          - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
          key: /per_file_final/evidence.md
          type: dict
          value:
            five:
            - 945331
            - 8766
            - 14
            - 247
            - 8d93087bee6d
            bytes: 945331
            blob: 62cc1f9d069d
            sha256_short12: 8d93087bee6d
            tail:
            - 8766
            - 8766
            - f784e1059b23
            signed_at: '2026-12-27T22:00:27.301896+08:00'
          value_short12: f507d27b1881
          exact_value_bytes:
          - 2006
          - 2200
          exact_value_five:
          - 194
          - 0
          - 0
          - 0
          - f507d27b1881
    initial_selfcheck:
      origin:
      - ASC247
      - 1
      - 1
      - c91e69336d2c
      five:
      - 17518
      - 1
      - 0
      - 0
      - c91e69336d2c
      key: /P6
      type: dict
      value:
        verified_claims: 29
        quotes_reconfirmed: 29
        downgraded_to_inferred: 0
      value_short12: 5dd53eba8424
      exact_value_bytes:
      - 599
      - 672
      exact_value_five:
      - 73
      - 0
      - 0
      - 0
      - 5dd53eba8424
    previous_stage_repairs:
      DREAD248:
        file:
          named_original: DREAD248
          version: a236368a2bed
          origin: 具名原件
          blob: 2d049b069e47
          five:
          - 169566
          - 1
          - 0
          - 0
          - a236368a2bed
          last:
            lines:
            - 1
            - 1
            five:
            - 169566
            - 1
            - 0
            - 0
            - a236368a2bed
        source_ranges:
        - - 8
          - 8
          - 05387254c1ba
        old_scopes: 29
        propagation_rows: 33
        old_signature: 只覆具名采纳原件 L8。
      EREAD248:
        file:
          named_original: EREAD248
          version: 4274b2501fe5
          origin: 具名原件
          blob: d7e9634f6e1e
          five:
          - 169566
          - 1
          - 0
          - 0
          - 4274b2501fe5
          last:
            lines:
            - 1
            - 1
            five:
            - 169566
            - 1
            - 0
            - 0
            - 4274b2501fe5
        source_ranges:
        - - 8
          - 8
          - 05387254c1ba
        old_scopes: 29
        propagation_rows: 33
        old_signature: 只覆具名采纳原件 L8。
    previous_D:
      origin:
      - D248
      - 3362
      - 3371
      - 04a0c2d7950b
      five:
      - 26071
      - 10
      - 0
      - 0
      - 04a0c2d7950b
    previous_E:
      origin:
      - E248
      - 1482
      - 1491
      - bb2ca510a3eb
      five:
      - 26708
      - 10
      - 0
      - 0
      - bb2ca510a3eb
    author_248_handoffs:
      AHB248:
        p6:
          origin:
          - AHB248
          - 1
          - 1
          - 64b503314625
          five:
          - 1509
          - 1
          - 0
          - 0
          - 64b503314625
          key: /p6
          type: str
          value: 36/36/0
          value_short12: 4bd690e5ae1e
          exact_value_bytes:
          - 804
          - 813
          exact_value_five:
          - 9
          - 0
          - 0
          - 0
          - 4bd690e5ae1e
        public_summary:
          origin:
          - AHB248
          - 1
          - 1
          - 64b503314625
          five:
          - 1509
          - 1
          - 0
          - 0
          - 64b503314625
          key: /public_summary
          type: str
          value: 第 248 批六件作者稿已冻结。PCIe 虚拟通道从端口计数定位资源，资源索引与控制 ID 分开。18 案、14 边，两图各 252/150/102/150，四案每图 56/43/13/43。P6=36/36/0，O01 普通定位另计。R247-01 已补 29 个原窗，旧 Q27 的三个绑定保留，历史口径 29/28/1。R247-01 和 D00-247 待独审。原 97 门、343 判据逐门重开，U248-01 是本批新增的实际设备取证缺口。作者冻账 142/1/98/241。完整本地 P9 与项目运行 NOT_RUN，作者发表后 G04 待做。MYOS2-LEAD-002-CODEX-EXEC-108，gpt-6.2-sol / max，UNATTESTED。
          value_short12: 1c5f577a64c7
          exact_value_bytes:
          - 903
          - 1507
          exact_value_five:
          - 604
          - 0
          - 0
          - 0
          - 1c5f577a64c7
      HB248:
        p6:
          origin:
          - HB248
          - 21
          - 21
          - 14d8ad23fe16
          five:
          - 19
          - 1
          - 0
          - 0
          - 14d8ad23fe16
          key: /p6
          type: str
          value: 36/36/0
          value_short12: 4bd690e5ae1e
        public_summary:
          origin:
          - HB248
          - 24
          - 24
          - e0b7931e7fde
          five:
          - 625
          - 1
          - 0
          - 0
          - e0b7931e7fde
          key: /public_summary
          type: str
          value: 第 248 批六件作者稿已冻结。PCIe 虚拟通道从端口计数定位资源，资源索引与控制 ID 分开。18 案、14 边，两图各 252/150/102/150，四案每图 56/43/13/43。P6=36/36/0，O01 普通定位另计。R247-01 已补 29 个原窗，旧 Q27 的三个绑定保留，历史口径 29/28/1。R247-01 和 D00-247 待独审。原 97 门、343 判据逐门重开，U248-01 是本批新增的实际设备取证缺口。作者冻账 142/1/98/241。完整本地 P9 与项目运行 NOT_RUN，作者发表后 G04 待做。MYOS2-LEAD-002-CODEX-EXEC-108，gpt-6.2-sol / max，UNATTESTED。
          value_short12: 1c5f577a64c7
    summary_248:
      origin:
      - SUMMARY248
      - 1
      - 1
      - 1d04ec70d95b
      five:
      - 603
      - 1
      - 0
      - 0
      - 1d04ec70d95b
      original: '第 248 批六件作者稿已冻结。PCIe 虚拟通道从端口计数定位资源，资源索引与控制 ID 分开。18 案、14 边，两图各 252/150/102/150，四案每图 56/43/13/43。P6=36/36/0，O01 普通定位另计。R247-01 已补 29 个原窗，旧 Q27 的三个绑定保留，历史口径 29/28/1。R247-01 和 D00-247 待独审。原 97 门、343 判据逐门重开，U248-01 是本批新增的实际设备取证缺口。作者冻账 142/1/98/241。完整本地 P9 与项目运行 NOT_RUN，作者发表后 G04 待做。MYOS2-LEAD-002-CODEX-EXEC-108，gpt-6.2-sol / max，UNATTESTED。

        '
    previous_author_stop:
      direct_current:
        origin:
        - STOP248
        - 105
        - 105
        - 17019c578a16
        five:
        - 19
        - 1
        - 0
        - 0
        - 17019c578a16
        original: '  "P6": "36/36/0",

          '
      via_selfcheck:
        origin:
        - STOP248
        - 106
        - 106
        - e628855c6b7f
        five:
        - 53
        - 1
        - 0
        - 0
        - e628855c6b7f
        original: '  "author_selfcheck_sha256_short12": "bc944536e984",

          '
      via_public_author_receipt:
        origin:
        - STOP248
        - 19
        - 19
        - 6fe45c9dea83
        five:
        - 87
        - 1
        - 0
        - 0
        - 6fe45c9dea83
        original: '  "comment_url": "https://github.com/08822407d/MyOS2/pull/17#issuecomment-8124366740",

          '
      direct_P6:
        origin:
        - STOP248
        - 105
        - 105
        - 17019c578a16
        five:
        - 19
        - 1
        - 0
        - 0
        - 17019c578a16
        key: /P6
        type: str
        value: 36/36/0
        value_short12: 4bd690e5ae1e
      selfcheck_pointer:
        origin:
        - STOP248
        - 106
        - 106
        - e628855c6b7f
        five:
        - 53
        - 1
        - 0
        - 0
        - e628855c6b7f
        key: /author_selfcheck_sha256_short12
        type: str
        value: bc944536e984
        value_short12: e8254b5b192c
      receipt_pointer:
        origin:
        - STOP248
        - 19
        - 19
        - 6fe45c9dea83
        five:
        - 87
        - 1
        - 0
        - 0
        - 6fe45c9dea83
        key: /comment_url
        type: str
        value: https://github.com/08822407d/MyOS2/pull/17#issuecomment-8124366740
        value_short12: 8a04d7e2cb87
      selfcheck_direct_keys:
        P6:
          origin:
          - ASC248
          - 1
          - 1
          - bc944536e984
          five:
          - 35633
          - 1
          - 0
          - 0
          - bc944536e984
          key: /P6
          type: dict
          value:
            verified_claims: 36
            quotes_reconfirmed: 36
            downgraded_to_inferred: 0
          value_short12: f2cc50361ab8
          exact_value_bytes:
          - 643
          - 716
          exact_value_five:
          - 73
          - 0
          - 0
          - 0
          - f2cc50361ab8
        historical_P6_author_247:
          origin:
          - ASC248
          - 1
          - 1
          - bc944536e984
          five:
          - 35633
          - 1
          - 0
          - 0
          - bc944536e984
          key: /historical_P6_author_247
          type: list
          value:
          - 29
          - 29
          - 0
          value_short12: 7bd83273e8aa
          exact_value_bytes:
          - 8078
          - 8087
          exact_value_five:
          - 9
          - 0
          - 0
          - 0
          - 7bd83273e8aa
        historical_P6_review_247:
          origin:
          - ASC248
          - 1
          - 1
          - bc944536e984
          five:
          - 35633
          - 1
          - 0
          - 0
          - bc944536e984
          key: /historical_P6_review_247
          type: list
          value:
          - 29
          - 28
          - 1
          value_short12: c01591b14e25
          exact_value_bytes:
          - 8115
          - 8124
          exact_value_five:
          - 9
          - 0
          - 0
          - 0
          - c01591b14e25
        historical_formal_subtotal_247:
          origin:
          - ASC248
          - 1
          - 1
          - bc944536e984
          five:
          - 35633
          - 1
          - 0
          - 0
          - bc944536e984
          key: /historical_formal_subtotal_247
          type: list
          value:
          - 28
          - 28
          - 0
          value_short12: ec2309bb1a01
          exact_value_bytes:
          - 8158
          - 8167
          exact_value_five:
          - 9
          - 0
          - 0
          - 0
          - ec2309bb1a01
        O01_count:
          origin:
          - ASC248
          - 1
          - 1
          - bc944536e984
          five:
          - 35633
          - 1
          - 0
          - 0
          - bc944536e984
          key: /O01_count
          type: int
          value: 1
          value_short12: 6b86b273ff34
          exact_value_bytes:
          - 8049
          - 8050
          exact_value_five:
          - 1
          - 0
          - 0
          - 0
          - 6b86b273ff34
    formal_comments_247:
      EXECRQ247:
        record:
          origin:
          - EXECRQ247
          - 2
          - 2
          - 0ff3e7f56b4c
          five:
          - 1075
          - 1
          - 0
          - 0
          - 0ff3e7f56b4c
        source:
          named_original: EXECRQ247
          version: 68ce316d57a7
          origin: 具名原件
          blob: 61a03df1c219
          five:
          - 1079
          - 3
          - 0
          - 0
          - 68ce316d57a7
          last:
            lines:
            - 3
            - 3
            five:
            - 2
            - 1
            - 0
            - 0
            - 412ca345ccf7
        body_sha_short12: 3765962bced0
        key: /body
        numeric_occurrences:
          29/29/0:
          - decoded_body_line: 5
            bytes:
            - 150
            - 157
            original_count: 29/29/0
            line_five:
            - 644
            - 1
            - 0
            - 0
            - 19dd9bf3dc8b
            anchor_short12: b1a467519f30
          - decoded_body_line: 5
            bytes:
            - 304
            - 311
            original_count: 29/29/0
            line_five:
            - 644
            - 1
            - 0
            - 0
            - 19dd9bf3dc8b
            anchor_short12: b1a467519f30
        body_line_5_five:
        - 644
        - 1
        - 0
        - 0
        - 19dd9bf3dc8b
        purpose: 按原通道核对同一正式正文和分母各自位置。
      EXECRS247:
        record:
          origin:
          - EXECRS247
          - 31
          - 31
          - 246c8d05c8e4
          five:
          - 1076
          - 1
          - 0
          - 0
          - 246c8d05c8e4
        source:
          named_original: EXECRS247
          version: 14d9015ade41
          origin: 具名原件
          blob: 619cf4dd2110
          five:
          - 2949
          - 47
          - 0
          - 0
          - 14d9015ade41
          last:
            lines:
            - 47
            - 47
            five:
            - 2
            - 1
            - 0
            - 0
            - 412ca345ccf7
        body_sha_short12: 3765962bced0
        key: /body
        numeric_occurrences:
          29/29/0:
          - decoded_body_line: 5
            bytes:
            - 150
            - 157
            original_count: 29/29/0
            line_five:
            - 644
            - 1
            - 0
            - 0
            - 19dd9bf3dc8b
            anchor_short12: b1a467519f30
          - decoded_body_line: 5
            bytes:
            - 304
            - 311
            original_count: 29/29/0
            line_five:
            - 644
            - 1
            - 0
            - 0
            - 19dd9bf3dc8b
            anchor_short12: b1a467519f30
        body_line_5_five:
        - 644
        - 1
        - 0
        - 0
        - 19dd9bf3dc8b
        purpose: 按原通道核对同一正式正文和分母各自位置。
      EXDIRECT247:
        record:
          origin:
          - EXDIRECT247
          - 31
          - 31
          - 246c8d05c8e4
          five:
          - 1076
          - 1
          - 0
          - 0
          - 246c8d05c8e4
        source:
          named_original: EXDIRECT247
          version: 14d9015ade41
          origin: 具名原件
          blob: 619cf4dd2110
          five:
          - 2949
          - 47
          - 0
          - 0
          - 14d9015ade41
          last:
            lines:
            - 47
            - 47
            five:
            - 2
            - 1
            - 0
            - 0
            - 412ca345ccf7
        body_sha_short12: 3765962bced0
        key: /body
        numeric_occurrences:
          29/29/0:
          - decoded_body_line: 5
            bytes:
            - 150
            - 157
            original_count: 29/29/0
            line_five:
            - 644
            - 1
            - 0
            - 0
            - 19dd9bf3dc8b
            anchor_short12: b1a467519f30
          - decoded_body_line: 5
            bytes:
            - 304
            - 311
            original_count: 29/29/0
            line_five:
            - 644
            - 1
            - 0
            - 0
            - 19dd9bf3dc8b
            anchor_short12: b1a467519f30
        body_line_5_five:
        - 644
        - 1
        - 0
        - 0
        - 19dd9bf3dc8b
        purpose: 按原通道核对同一正式正文和分母各自位置。
      EXPROOF247:
        record:
          origin:
          - EXPROOF247
          - 31
          - 31
          - 246c8d05c8e4
          five:
          - 1076
          - 1
          - 0
          - 0
          - 246c8d05c8e4
        source:
          named_original: EXPROOF247
          version: 14d9015ade41
          origin: 具名原件
          blob: 619cf4dd2110
          five:
          - 2949
          - 47
          - 0
          - 0
          - 14d9015ade41
          last:
            lines:
            - 47
            - 47
            five:
            - 2
            - 1
            - 0
            - 0
            - 412ca345ccf7
        body_sha_short12: 3765962bced0
        key: /body
        numeric_occurrences:
          29/29/0:
          - decoded_body_line: 5
            bytes:
            - 150
            - 157
            original_count: 29/29/0
            line_five:
            - 644
            - 1
            - 0
            - 0
            - 19dd9bf3dc8b
            anchor_short12: b1a467519f30
          - decoded_body_line: 5
            bytes:
            - 304
            - 311
            original_count: 29/29/0
            line_five:
            - 644
            - 1
            - 0
            - 0
            - 19dd9bf3dc8b
            anchor_short12: b1a467519f30
        body_line_5_five:
        - 644
        - 1
        - 0
        - 0
        - 19dd9bf3dc8b
        purpose: 按原通道核对同一正式正文和分母各自位置。
    formal_comments_248:
      EXECRQ248:
        record:
          origin:
          - EXECRQ248
          - 2
          - 2
          - bb7941829765
          five:
          - 1205
          - 1
          - 0
          - 0
          - bb7941829765
        source:
          named_original: EXECRQ248
          version: fe50c1236b39
          origin: 具名原件
          blob: 8ef8ff176606
          five:
          - 1209
          - 3
          - 0
          - 0
          - fe50c1236b39
          last:
            lines:
            - 3
            - 3
            five:
            - 2
            - 1
            - 0
            - 0
            - 412ca345ccf7
        body_sha_short12: 876384a425c4
        key: /body
        numeric_occurrences:
          36/36/0:
          - decoded_body_line: 5
            bytes:
            - 150
            - 157
            original_count: 36/36/0
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 980fe8b74acc
          - decoded_body_line: 5
            bytes:
            - 356
            - 363
            original_count: 36/36/0
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 980fe8b74acc
          29/28/1:
          - decoded_body_line: 5
            bytes:
            - 466
            - 473
            original_count: 29/28/1
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 644d7b459446
        body_line_5_five:
        - 764
        - 1
        - 0
        - 0
        - 0e12843ae9dc
        purpose: 按原通道核对同一正式正文和分母各自位置。
      EXECRS248:
        record:
          origin:
          - EXECRS248
          - 31
          - 31
          - 3a6af12384f8
          five:
          - 1206
          - 1
          - 0
          - 0
          - 3a6af12384f8
        source:
          named_original: EXECRS248
          version: 1e5c29ad6c49
          origin: 具名原件
          blob: 5d2321dce0dc
          five:
          - 3079
          - 47
          - 0
          - 0
          - 1e5c29ad6c49
          last:
            lines:
            - 47
            - 47
            five:
            - 2
            - 1
            - 0
            - 0
            - 412ca345ccf7
        body_sha_short12: 876384a425c4
        key: /body
        numeric_occurrences:
          36/36/0:
          - decoded_body_line: 5
            bytes:
            - 150
            - 157
            original_count: 36/36/0
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 980fe8b74acc
          - decoded_body_line: 5
            bytes:
            - 356
            - 363
            original_count: 36/36/0
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 980fe8b74acc
          29/28/1:
          - decoded_body_line: 5
            bytes:
            - 466
            - 473
            original_count: 29/28/1
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 644d7b459446
        body_line_5_five:
        - 764
        - 1
        - 0
        - 0
        - 0e12843ae9dc
        purpose: 按原通道核对同一正式正文和分母各自位置。
      EXDIRECT248:
        record:
          origin:
          - EXDIRECT248
          - 31
          - 31
          - 3a6af12384f8
          five:
          - 1206
          - 1
          - 0
          - 0
          - 3a6af12384f8
        source:
          named_original: EXDIRECT248
          version: 1e5c29ad6c49
          origin: 具名原件
          blob: 5d2321dce0dc
          five:
          - 3079
          - 47
          - 0
          - 0
          - 1e5c29ad6c49
          last:
            lines:
            - 47
            - 47
            five:
            - 2
            - 1
            - 0
            - 0
            - 412ca345ccf7
        body_sha_short12: 876384a425c4
        key: /body
        numeric_occurrences:
          36/36/0:
          - decoded_body_line: 5
            bytes:
            - 150
            - 157
            original_count: 36/36/0
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 980fe8b74acc
          - decoded_body_line: 5
            bytes:
            - 356
            - 363
            original_count: 36/36/0
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 980fe8b74acc
          29/28/1:
          - decoded_body_line: 5
            bytes:
            - 466
            - 473
            original_count: 29/28/1
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 644d7b459446
        body_line_5_five:
        - 764
        - 1
        - 0
        - 0
        - 0e12843ae9dc
        purpose: 按原通道核对同一正式正文和分母各自位置。
      EXPROOF248:
        record:
          origin:
          - EXPROOF248
          - 31
          - 31
          - 3a6af12384f8
          five:
          - 1206
          - 1
          - 0
          - 0
          - 3a6af12384f8
        source:
          named_original: EXPROOF248
          version: 1e5c29ad6c49
          origin: 具名原件
          blob: 5d2321dce0dc
          five:
          - 3079
          - 47
          - 0
          - 0
          - 1e5c29ad6c49
          last:
            lines:
            - 47
            - 47
            five:
            - 2
            - 1
            - 0
            - 0
            - 412ca345ccf7
        body_sha_short12: 876384a425c4
        key: /body
        numeric_occurrences:
          36/36/0:
          - decoded_body_line: 5
            bytes:
            - 150
            - 157
            original_count: 36/36/0
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 980fe8b74acc
          - decoded_body_line: 5
            bytes:
            - 356
            - 363
            original_count: 36/36/0
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 980fe8b74acc
          29/28/1:
          - decoded_body_line: 5
            bytes:
            - 466
            - 473
            original_count: 29/28/1
            line_five:
            - 764
            - 1
            - 0
            - 0
            - 0e12843ae9dc
            anchor_short12: 644d7b459446
        body_line_5_five:
        - 764
        - 1
        - 0
        - 0
        - 0e12843ae9dc
        purpose: 按原通道核对同一正式正文和分母各自位置。
    manifest_248:
      origin:
      - M248
      - 4980
      - 4992
      - 00f35a468050
      five:
      - 1399
      - 13
      - 0
      - 0
      - 00f35a468050
    report_248:
      origin:
      - T248
      - 3118
      - 3124
      - f17664c3d8f1
      five:
      - 793
      - 7
      - 0
      - 0
      - f17664c3d8f1
  document_records:
    per_signature:
      R247-01 initial:
        record:
          origin:
          - ASC247R
          - 6043
          - 6147
          - 1e90ff79dd3a
          five:
          - 2612
          - 105
          - 0
          - 0
          - 1e90ff79dd3a
          key: /R247-01_first_review
          type: dict
          value:
            signer: MYOS2-LEAD-002-CODEX-REVIEW-247
            task_id: 01a2b7d9-6e9d-79d1-87ef-4b9ad6dafbe8
            turn_id: 01a2b7d9-8263-7621-82b5-42431cdf3f6c
            client_model: gpt-6.2-astra
            effort: max
            backend: UNATTESTED
            verdict: OPEN
            qualified_id: CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247::R247-01
            kind: P2/P6 引文分类和逐件总数
            source: E247.Q27 的带标签原件，L8450–8461；M247.L233–244 的作者自检与逐件表。
            source_window:
            - 199
            - 203
            - 635a3c265207
            source_blob: 9b834043d7c7
            actual_object: inode_ops_s vfat_dir_inode_operations = { ... }，文件作用域的对象定义及初始化，结构体类型已在别处定义。
            evidence:
              E_type:
              - 8027
              - 8046
              - 127ef9263f74
              E_Q27:
              - 8450
              - 8461
              - e938eec8e42d
              E_summary:
              - 8142
              - 8142
              - 12c4b9a21174
              T_use:
              - 1166
              - 1166
              - c4479b0d2209
              M_self:
              - 233
              - 244
              - 34fcb283d7b5
              Q27:
              - 199
              - 203
              - 635a3c265207
              P2:
              - 28
              - 28
              - a7eedae7f2d1
              order:
              - 541
              - 550
              - f46d8a0d3474
            precedent: 242 原审 Q18，同类聚合初始化器；工作令第28条与协议v2 P2 第4项
            claimed:
            - 29
            - 29
            - 0
            physical_formal_ordinary:
            - 29
            - 28
            - 1
            author_reclassified: false
            repair_condition: 原29个固定窗口全数保留；Q27登记普通来源，其余28个分别满足定义体口径，逐件P6、自检、正文和公告消费一致，另留旧件原计数。
            blocks_static: false
            blocks_formal: true
            source_status: T247.L1166 的目录表三个绑定逐字成立。
            P13:
              ordinal: 567
              physical: 568
              utc: '2026-12-27T14:34:27.301Z'
              sha256_short12: ab839e1d9fae
              last:
              - 150458
              - 150094
              - 0
              - 191
              - 0
              - 150649
              cumulative:
              - 9278459
              - 8900459
              - 0
              - 36583
              - 5456
              - 9315042
              window: 258400
              peak_input: 248188
              peak_ordinal: 152
              observed_through: 567
              turn_id: 01a2b7d9-8263-7621-82b5-42431cdf3f6c
            signed_at: '2026-12-27T22:34:41.782164+08:00'
          value_short12: e22c4fc15fe6
        signature_short12: 98f67052af2d
        signed_at: '2026-12-27T22:34:41.782164+08:00'
        authority: MYOS2-LEAD-002-CODEX-REVIEW-247
        member_map: null
      D00-247 initial:
        record:
          origin:
          - ASC247R
          - 6266
          - 6312
          - 428947a27ade
          five:
          - 1139
          - 47
          - 0
          - 0
          - 428947a27ade
          key: /D00_247_decision
          type: dict
          value:
            signer: MYOS2-LEAD-002-CODEX-REVIEW-247
            task_id: 01a2b7d9-6e9d-79d1-87ef-4b9ad6dafbe8
            turn_id: 01a2b7d9-8263-7621-82b5-42431cdf3f6c
            client_model: gpt-6.2-astra
            effort: max
            backend: UNATTESTED
            verdict: OPEN
            qualified_id: D00-247
            author_frozen: []
            members:
              R247-01: false
            individual_signature:
            - '2026-12-27T22:34:41.782164+08:00'
            - 98f67052af2d
            excluded_technical: MyOS2:247:U247-01
            P13:
              ordinal: 584
              physical: 585
              utc: '2026-12-27T14:34:56.535Z'
              sha256_short12: 07c5dfc47ca2
              last:
              - 151662
              - 151317
              - 0
              - 97
              - 0
              - 151759
              cumulative:
              - 9732165
              - 9352952
              - 0
              - 37476
              - 5504
              - 9769641
              window: 258400
              peak_input: 248188
              peak_ordinal: 152
              observed_through: 584
              turn_id: 01a2b7d9-8263-7621-82b5-42431cdf3f6c
            signed_at: '2026-12-27T22:35:01.399886+08:00'
          value_short12: eb246620dd03
        signature_short12: 0ea9c74c35dc
        signed_at: '2026-12-27T22:35:01.399886+08:00'
        authority: MYOS2-LEAD-002-CODEX-REVIEW-247
        member_map:
          R247-01: false
      R247-01 continued:
        record:
          origin:
          - ASC248R
          - 9510
          - 9606
          - 638b22fbed8e
          five:
          - 2276
          - 97
          - 0
          - 0
          - 638b22fbed8e
          key: /R247_01_decision
          type: dict
          value:
            qualified_id: R247_01_decision
            verdict: OPEN
            signer: MYOS2-LEAD-002-CODEX-REVIEW-248
            task_id: 01a2b83d-c785-7580-b90c-ff468cedeadd
            turn_id: 01a2b83d-d4bb-7161-9782-785e330b524d
            model: gpt-6.2-astra
            effort: max
            backend: UNATTESTED
            subscription: existing_only
            signed_at: '2026-12-28T00:20:13.949653+08:00'
            P13:
              native:
                ordinal: 572
                physical: 573
                utc: '2026-12-27T16:20:04.188Z'
                sha256_short12: 7cd6c879b108
              last:
              - 157109
              - 155510
              - 0
              - 559
              - 225
              - 157668
              total:
              - 10134361
              - 9745566
              - 0
              - 30990
              - 4610
              - 10165351
              context_window: 258400
              order:
              - input_tokens
              - cached_input_tokens
              - cache_write_input_tokens
              - output_tokens
              - reasoning_output_tokens
              - total_tokens
              peak_input: 238676
              peak_native:
                ordinal: 157
                physical: 158
                utc: '2026-12-27T16:05:08.142Z'
                sha256_short12: 06555e65f711
            issue: CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247::R247-01
            original_sign: 98f67052af2d
            actual_old:
            - 29
            - 28
            - 1
            formal_subset:
            - 28
            - 28
            - 0
            Q27: ordinary file-scope object initializer; three bindings; zero graph edges
            current:
            - 36
            - 36
            - 0
            old_adoption_sha: f8554986af3c
            old_adoption_required_lines:
            - 19
            - 23
            - 49ff768e2f6d
            original_D_E_registration:
            - - 8
              - 8
              - 05387254c1ba
            - - 8
              - 8
              - 05387254c1ba
            stop_limit: P6 field is current only; historical qualification is in linked selfcheck and comment
            follow_up: 各自从具名采纳原件实取摘要、采纳文及成员问题的原键行窗，并把停笔所连自检、回执与两套口径分别归属。
            counts:
            - 142
            - 1
            - 98
            - 241
            signature_short12: 55bced643e0b
          value_short12: 26c3f3ac9f9e
        signature_short12: 55bced643e0b
        signed_at: '2026-12-28T00:20:13.949653+08:00'
        authority: MYOS2-LEAD-002-CODEX-REVIEW-248
        member_map: null
      D00-247 continued:
        record:
          origin:
          - ASC248R
          - 9607
          - 9671
          - e40650b97e83
          five:
          - 1606
          - 65
          - 0
          - 0
          - e40650b97e83
          key: /D00_247_decision
          type: dict
          value:
            qualified_id: D00_247_decision
            verdict: OPEN
            signer: MYOS2-LEAD-002-CODEX-REVIEW-248
            task_id: 01a2b83d-c785-7580-b90c-ff468cedeadd
            turn_id: 01a2b83d-d4bb-7161-9782-785e330b524d
            model: gpt-6.2-astra
            effort: max
            backend: UNATTESTED
            subscription: existing_only
            signed_at: '2026-12-28T00:20:19.056030+08:00'
            P13:
              native:
                ordinal: 579
                physical: 580
                utc: '2026-12-27T16:20:14.026Z'
                sha256_short12: 0b110dc2383d
              last:
              - 159134
              - 157106
              - 0
              - 374
              - 114
              - 159508
              total:
              - 10293495
              - 9902672
              - 0
              - 31364
              - 4724
              - 10324859
              context_window: 258400
              order:
              - input_tokens
              - cached_input_tokens
              - cache_write_input_tokens
              - output_tokens
              - reasoning_output_tokens
              - total_tokens
              peak_input: 238676
              peak_native:
                ordinal: 157
                physical: 158
                utc: '2026-12-27T16:05:08.142Z'
                sha256_short12: 06555e65f711
            members:
              R247-01: false
            member_signature: 55bced643e0b
            initial_author: []
            previous_individual: 98f67052af2d
            previous_collection: 0ea9c74c35dc
            excluded_technical:
            - MyOS2:247:U247-01
            - MyOS2:248:U248-01
            counts_as_id: false
            signature_short12: 1a28d4c79ccd
          value_short12: f94ad07364d2
        signature_short12: 1a28d4c79ccd
        signed_at: '2026-12-28T00:20:19.056030+08:00'
        authority: MYOS2-LEAD-002-CODEX-REVIEW-248
        member_map:
          R247-01: false
      D00-245 retained:
        record:
          origin:
          - ASC248R
          - 9672
          - 9738
          - fa6e01abcdbd
          five:
          - 1646
          - 67
          - 0
          - 0
          - fa6e01abcdbd
          key: /D00_245_decision
          type: dict
          value:
            qualified_id: D00_245_decision
            verdict: CLOSED
            signer: MYOS2-LEAD-002-CODEX-REVIEW-248
            task_id: 01a2b83d-c785-7580-b90c-ff468cedeadd
            turn_id: 01a2b83d-d4bb-7161-9782-785e330b524d
            model: gpt-6.2-astra
            effort: max
            backend: UNATTESTED
            subscription: existing_only
            signed_at: '2026-12-28T00:20:24.314648+08:00'
            P13:
              native:
                ordinal: 584
                physical: 585
                utc: '2026-12-27T16:20:19.073Z'
                sha256_short12: cc138a95db24
              last:
              - 159613
              - 159131
              - 0
              - 148
              - 0
              - 159761
              total:
              - 10453108
              - 10061803
              - 0
              - 31512
              - 4724
              - 10484620
              context_window: 258400
              order:
              - input_tokens
              - cached_input_tokens
              - cache_write_input_tokens
              - output_tokens
              - reasoning_output_tokens
              - total_tokens
              peak_input: 238676
              peak_native:
                ordinal: 157
                physical: 158
                utc: '2026-12-27T16:05:08.142Z'
                sha256_short12: 06555e65f711
            retained: true
            original_signature: e60de0e1e695
            previous_signed_at: '2026-12-27T22:34:51.633544+08:00'
            members:
              R245-01: true
              R245-02: true
              R245-03: true
            original_member_signatures:
            - a8c3118d261d
            - 0e7d15bdb313
            - eb24dabff7c0
            counts_as_id: false
            signature_short12: 3e08a48e49a5
          value_short12: 0a85256d00f4
        signature_short12: 3e08a48e49a5
        signed_at: '2026-12-28T00:20:24.314648+08:00'
        authority: MYOS2-LEAD-002-CODEX-REVIEW-248
        member_map:
          R245-01: true
          R245-02: true
          R245-03: true
      D00-246 retained:
        record:
          origin:
          - ASC248R
          - 9739
          - 9799
          - 45cbba789f09
          five:
          - 1541
          - 61
          - 0
          - 0
          - 45cbba789f09
          key: /D00_246_decision
          type: dict
          value:
            qualified_id: D00_246_decision
            verdict: CLOSED
            signer: MYOS2-LEAD-002-CODEX-REVIEW-248
            task_id: 01a2b83d-c785-7580-b90c-ff468cedeadd
            turn_id: 01a2b83d-d4bb-7161-9782-785e330b524d
            model: gpt-6.2-astra
            effort: max
            backend: UNATTESTED
            subscription: existing_only
            signed_at: '2026-12-28T00:20:29.493736+08:00'
            P13:
              native:
                ordinal: 589
                physical: 590
                utc: '2026-12-27T16:20:24.331Z'
                sha256_short12: eaf8fd4ec938
              last:
              - 159867
              - 159610
              - 0
              - 149
              - 0
              - 160016
              total:
              - 10612975
              - 10221413
              - 0
              - 31661
              - 4724
              - 10644636
              context_window: 258400
              order:
              - input_tokens
              - cached_input_tokens
              - cache_write_input_tokens
              - output_tokens
              - reasoning_output_tokens
              - total_tokens
              peak_input: 238676
              peak_native:
                ordinal: 157
                physical: 158
                utc: '2026-12-27T16:05:08.142Z'
                sha256_short12: 06555e65f711
            retained: true
            original_signature: 401f216e68c9
            previous_signed_at: '2026-12-27T22:34:56.525421+08:00'
            members:
              R246-01: true
            original_member_signature: 2686c9c96d30
            counts_as_id: false
            signature_short12: 1a8aeb12a9a1
          value_short12: 498c1642f05a
        signature_short12: 1a8aeb12a9a1
        signed_at: '2026-12-28T00:20:29.493736+08:00'
        authority: MYOS2-LEAD-002-CODEX-REVIEW-248
        member_map:
          R246-01: true
      D00-248 empty:
        record:
          origin:
          - ASC248R
          - 9800
          - 9857
          - 38855b49ca64
          five:
          - 1492
          - 58
          - 0
          - 0
          - 38855b49ca64
          key: /D00_248_decision
          type: dict
          value:
            qualified_id: D00_248_decision
            verdict: EMPTY
            signer: MYOS2-LEAD-002-CODEX-REVIEW-248
            task_id: 01a2b83d-c785-7580-b90c-ff468cedeadd
            turn_id: 01a2b83d-d4bb-7161-9782-785e330b524d
            model: gpt-6.2-astra
            effort: max
            backend: UNATTESTED
            subscription: existing_only
            signed_at: '2026-12-28T00:20:38.932373+08:00'
            P13:
              native:
                ordinal: 594
                physical: 595
                utc: '2026-12-27T16:20:29.509Z'
                sha256_short12: 0dcb0e59c741
              last:
              - 160122
              - 159864
              - 0
              - 135
              - 0
              - 160257
              total:
              - 10773097
              - 10381277
              - 0
              - 31796
              - 4724
              - 10804893
              context_window: 258400
              order:
              - input_tokens
              - cached_input_tokens
              - cache_write_input_tokens
              - output_tokens
              - reasoning_output_tokens
              - total_tokens
              peak_input: 238676
              peak_native:
                ordinal: 157
                physical: 158
                utc: '2026-12-27T16:05:08.142Z'
                sha256_short12: 06555e65f711
            author_members: []
            new_documentation_members: []
            carried_documentation: R247-01 belongs to D00-247
            new_technical_excluded: MyOS2:248:U248-01
            counts_as_id: false
            signature_short12: 4ea5836509e4
          value_short12: 5eb11c6245df
        signature_short12: 4ea5836509e4
        signed_at: '2026-12-28T00:20:38.932373+08:00'
        authority: MYOS2-LEAD-002-CODEX-REVIEW-248
        member_map: null
    original_author_empty:
      origin:
      - D247
      - 6513
      - 6513
      - eb478eec286a
      five:
      - 8
      - 1
      - 0
      - 0
      - eb478eec286a
      key: /D00
      type: list
      value: []
      value_short12: 4f53cda18c2b
    original_window:
      origin:
      - D247
      - 6507
      - 6514
      - d1df73682b18
      five:
      - 131
      - 8
      - 0
      - 0
      - d1df73682b18
    actual_I247:
    - origin:
      - I247
      - 100
      - 100
      - 2ff5edd4f2aa
      five:
      - 670
      - 1
      - 0
      - 0
      - 2ff5edd4f2aa
    - origin:
      - I247
      - 130
      - 130
      - e6cb76298497
      five:
      - 100
      - 1
      - 0
      - 0
      - e6cb76298497
    - origin:
      - I247
      - 213
      - 213
      - 11d20a749543
      five:
      - 95
      - 1
      - 0
      - 0
      - 11d20a749543
    - origin:
      - I247
      - 214
      - 214
      - 5681062f8c1f
      five:
      - 85
      - 1
      - 0
      - 0
      - 5681062f8c1f
    - origin:
      - I247
      - 494
      - 494
      - fc1417915110
      five:
      - 367
      - 1
      - 0
      - 0
      - fc1417915110
    - origin:
      - I247
      - 498
      - 498
      - 7e35c8021c3a
      five:
      - 330
      - 1
      - 0
      - 0
      - 7e35c8021c3a
    actual_I248:
    - origin:
      - I248
      - 194
      - 239
      - 07a4bf6584d9
      five:
      - 5109
      - 46
      - 0
      - 0
      - 07a4bf6584d9
    - origin:
      - I248
      - 360
      - 367
      - 36f96a7673d9
      five:
      - 5200
      - 8
      - 0
      - 0
      - 36f96a7673d9
    pending_member:
      R247-01: false
    new_document_rows: []
    closure_state: OPEN_PENDING_INDEPENDENT
  source_index:
    ADOPT247R:
      named_original: ADOPT247R
      version: f8554986af3c
      origin: 具名原件
      blob: 9285c91e1afe
      five:
      - 2319
      - 36
      - 0
      - 0
      - f8554986af3c
      last:
        lines:
        - 36
        - 36
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 2
        - 2
        - - 53
          - 1
          - 0
          - 0
          - 58357843a29d
      - - 3
        - 3
        - - 53
          - 1
          - 0
          - 0
          - a4d7f06cec75
      - - 4
        - 4
        - - 50
          - 1
          - 0
          - 0
          - bf9d33f97c28
      - - 8
        - 8
        - - 27
          - 1
          - 0
          - 0
          - 05387254c1ba
      - - 19
        - 19
        - - 475
          - 1
          - 0
          - 0
          - c67f6d61f2c7
      - - 19
        - 23
        - - 1050
          - 5
          - 0
          - 0
          - 49ff768e2f6d
      - - 20
        - 20
        - - 406
          - 1
          - 0
          - 0
          - c31cdcc74160
      - - 21
        - 21
        - - 22
          - 1
          - 0
          - 0
          - a013891ae4dd
      - - 21
        - 25
        - - 277
          - 5
          - 0
          - 0
          - a85e7a9f7929
      - - 22
        - 22
        - - 99
          - 1
          - 0
          - 0
          - b0bb5cf5bab3
      - - 23
        - 23
        - - 48
          - 1
          - 0
          - 0
          - c39be8ebeb2f
      - - 30
        - 30
        - - 51
          - 1
          - 0
          - 0
          - 422dc3044f4f
      - - 32
        - 32
        - - 57
          - 1
          - 0
          - 0
          - 5f642f077ba1
      - - 33
        - 33
        - - 52
          - 1
          - 0
          - 0
          - d8c6da631225
    E247:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md
      version: 2d007caa6834
      blob: 62cc1f9d069d
      five:
      - 945331
      - 8766
      - 14
      - 247
      - 8d93087bee6d
      last:
        lines:
        - 8766
        - 8766
        five:
        - 192
        - 1
        - 0
        - 0
        - f784e1059b23
      used:
      - - 6989
        - 7037
        - - 897
          - 49
          - 0
          - 0
          - df440a135688
      - - 7037
        - 7101
        - - 1182
          - 65
          - 0
          - 0
          - d61733a0b7b2
      - - 7101
        - 7149
        - - 885
          - 49
          - 0
          - 0
          - f699b9bcd85d
      - - 7149
        - 7213
        - - 1201
          - 65
          - 0
          - 0
          - c6bfb59e8e4c
      - - 7213
        - 7257
        - - 849
          - 45
          - 0
          - 0
          - 2d228f0f378a
      - - 7257
        - 7301
        - - 827
          - 45
          - 0
          - 0
          - 54fc5bdab955
      - - 7301
        - 7341
        - - 724
          - 41
          - 0
          - 0
          - 3a32d05feea3
      - - 7341
        - 7375
        - - 644
          - 35
          - 0
          - 0
          - c3c5d5a4158d
      - - 7375
        - 7409
        - - 657
          - 35
          - 0
          - 0
          - 3b2aa83ab24d
      - - 7409
        - 7447
        - - 744
          - 39
          - 0
          - 0
          - 11bdd1ddb713
      - - 7447
        - 7485
        - - 740
          - 39
          - 0
          - 0
          - 864b5e597a58
      - - 7485
        - 7529
        - - 840
          - 45
          - 0
          - 0
          - 90e0b8ab0702
      - - 7529
        - 7569
        - - 741
          - 41
          - 0
          - 0
          - 0f9e2dedbf82
      - - 7569
        - 7603
        - - 640
          - 35
          - 0
          - 0
          - 6b8d742182ec
      - - 7603
        - 7637
        - - 610
          - 35
          - 0
          - 0
          - 15ff842d28aa
      - - 7637
        - 7671
        - - 663
          - 35
          - 0
          - 0
          - 7b200a1b526e
      - - 7671
        - 7705
        - - 625
          - 35
          - 0
          - 0
          - 73dbf2992f56
      - - 7705
        - 7739
        - - 651
          - 35
          - 0
          - 0
          - 8e2618f2399b
      - - 7739
        - 7773
        - - 633
          - 35
          - 0
          - 0
          - f1559694c03b
      - - 7773
        - 7807
        - - 652
          - 35
          - 0
          - 0
          - db12e46b1e52
      - - 7807
        - 7845
        - - 741
          - 39
          - 0
          - 0
          - 31b04caa9a08
      - - 7845
        - 7883
        - - 736
          - 39
          - 0
          - 0
          - 39e26d99ae47
      - - 7883
        - 7927
        - - 875
          - 45
          - 0
          - 0
          - be880a184879
      - - 7927
        - 7959
        - - 611
          - 33
          - 0
          - 0
          - e00bb6169002
      - - 7959
        - 7993
        - - 636
          - 35
          - 0
          - 0
          - 478fdc877ec2
      - - 7993
        - 8027
        - - 658
          - 35
          - 0
          - 0
          - 80fac7cc1a69
      - - 8027
        - 8058
        - - 641
          - 32
          - 0
          - 0
          - bb4bd201cbcb
      - - 8027
        - 8059
        - - 648
          - 33
          - 0
          - 0
          - 1b1c66e7b92c
      - - 8059
        - 8103
        - - 855
          - 45
          - 0
          - 0
          - 63f1359c80d8
      - - 8103
        - 8136
        - - 640
          - 34
          - 0
          - 0
          - 5bc51c19378d
      - - 8142
        - 8142
        - - 20
          - 1
          - 0
          - 0
          - 12c4b9a21174
      - - 8155
        - 8155
        - - 67
          - 1
          - 0
          - 0
          - 729097537c4f
      - - 8157
        - 8158
        - - 90
          - 2
          - 0
          - 16
          - 3bbdfc0958a1
      - - 8161
        - 8161
        - - 174
          - 1
          - 0
          - 0
          - 0fba776f37ce
      - - 8165
        - 8165
        - - 67
          - 1
          - 0
          - 0
          - 729097537c4f
      - - 8167
        - 8170
        - - 126
          - 4
          - 0
          - 34
          - 04ff63afade3
      - - 8173
        - 8173
        - - 175
          - 1
          - 0
          - 0
          - a9dddd8db44a
      - - 8177
        - 8177
        - - 67
          - 1
          - 0
          - 0
          - 729097537c4f
      - - 8179
        - 8180
        - - 70
          - 2
          - 0
          - 17
          - 42d72355e561
      - - 8183
        - 8183
        - - 162
          - 1
          - 0
          - 0
          - 8d6efdb3d530
      - - 8187
        - 8187
        - - 67
          - 1
          - 0
          - 0
          - 729097537c4f
      - - 8189
        - 8192
        - - 135
          - 4
          - 0
          - 34
          - fa6d10f0976f
      - - 8195
        - 8195
        - - 194
          - 1
          - 0
          - 0
          - 8979ecf70e0b
      - - 8199
        - 8199
        - - 63
          - 1
          - 0
          - 0
          - 0ba1e9a285a1
      - - 8201
        - 8203
        - - 62
          - 3
          - 3
          - 9
          - e2e3f2a3c935
      - - 8206
        - 8206
        - - 172
          - 1
          - 0
          - 0
          - f6d3d45820bc
      - - 8210
        - 8210
        - - 63
          - 1
          - 0
          - 0
          - 0ba1e9a285a1
      - - 8212
        - 8215
        - - 60
          - 4
          - 4
          - 9
          - 8ec921ad2aab
      - - 8218
        - 8218
        - - 150
          - 1
          - 0
          - 0
          - d8d4fd2ce928
      - - 8222
        - 8222
        - - 60
          - 1
          - 0
          - 0
          - 952b1d7faa6e
      - - 8224
        - 8227
        - - 67
          - 4
          - 0
          - 6
          - acb4a1dc6cd8
      - - 8230
        - 8230
        - - 152
          - 1
          - 0
          - 0
          - 80e133572963
      - - 8234
        - 8234
        - - 60
          - 1
          - 0
          - 0
          - 952b1d7faa6e
      - - 8236
        - 8240
        - - 136
          - 5
          - 0
          - 7
          - d46adc4972b5
      - - 8243
        - 8243
        - - 174
          - 1
          - 0
          - 0
          - 8c80588c4929
      - - 8247
        - 8247
        - - 60
          - 1
          - 0
          - 0
          - 952b1d7faa6e
      - - 8249
        - 8250
        - - 103
          - 2
          - 0
          - 2
          - 7a6ccb202c6e
      - - 8253
        - 8253
        - - 187
          - 1
          - 0
          - 0
          - 7fb76df6d1cb
      - - 8257
        - 8257
        - - 60
          - 1
          - 0
          - 0
          - 952b1d7faa6e
      - - 8259
        - 8261
        - - 119
          - 3
          - 0
          - 8
          - d4628c2aa429
      - - 8264
        - 8264
        - - 194
          - 1
          - 0
          - 0
          - c251e4af8461
      - - 8268
        - 8268
        - - 60
          - 1
          - 0
          - 0
          - 952b1d7faa6e
      - - 8270
        - 8272
        - - 110
          - 3
          - 0
          - 9
          - 2e51b798c529
      - - 8275
        - 8275
        - - 190
          - 1
          - 0
          - 0
          - 50c593f2f00c
      - - 8279
        - 8279
        - - 58
          - 1
          - 0
          - 0
          - 02df9a0a1d6c
      - - 8281
        - 8281
        - - 53
          - 1
          - 0
          - 1
          - 86c0a085d9ac
      - - 8284
        - 8284
        - - 170
          - 1
          - 0
          - 0
          - b57c84f15423
      - - 8288
        - 8288
        - - 56
          - 1
          - 0
          - 0
          - 341821f2a1ae
      - - 8290
        - 8292
        - - 77
          - 3
          - 0
          - 4
          - d3e927e2da06
      - - 8295
        - 8295
        - - 171
          - 1
          - 0
          - 0
          - 56a22891b7b7
      - - 8299
        - 8299
        - - 56
          - 1
          - 0
          - 0
          - 341821f2a1ae
      - - 8301
        - 8305
        - - 190
          - 5
          - 0
          - 5
          - a4691e7cb239
      - - 8308
        - 8308
        - - 172
          - 1
          - 0
          - 0
          - cd927531ea39
      - - 8312
        - 8312
        - - 68
          - 1
          - 0
          - 0
          - dec43890617a
      - - 8314
        - 8314
        - - 18
          - 1
          - 0
          - 1
          - f54f21b42178
      - - 8317
        - 8317
        - - 132
          - 1
          - 0
          - 0
          - f16e55c20335
      - - 8321
        - 8321
        - - 68
          - 1
          - 0
          - 0
          - dec43890617a
      - - 8323
        - 8327
        - - 76
          - 5
          - 0
          - 7
          - a2d7f7cab826
      - - 8330
        - 8330
        - - 179
          - 1
          - 0
          - 0
          - 94526fad478b
      - - 8334
        - 8334
        - - 68
          - 1
          - 0
          - 0
          - dec43890617a
      - - 8336
        - 8336
        - - 17
          - 1
          - 0
          - 1
          - 4ea9c726edac
      - - 8339
        - 8339
        - - 145
          - 1
          - 0
          - 0
          - 83056aaab361
      - - 8343
        - 8343
        - - 58
          - 1
          - 0
          - 0
          - 02df9a0a1d6c
      - - 8345
        - 8349
        - - 143
          - 5
          - 0
          - 7
          - f49c20a59eda
      - - 8352
        - 8352
        - - 181
          - 1
          - 0
          - 0
          - 4ce359eda186
      - - 8356
        - 8356
        - - 58
          - 1
          - 0
          - 0
          - 02df9a0a1d6c
      - - 8358
        - 8361
        - - 166
          - 4
          - 0
          - 4
          - cb6803a39d77
      - - 8364
        - 8364
        - - 163
          - 1
          - 0
          - 0
          - f1e63380358d
      - - 8368
        - 8368
        - - 58
          - 1
          - 0
          - 0
          - 02df9a0a1d6c
      - - 8370
        - 8374
        - - 97
          - 5
          - 0
          - 3
          - 69e3a4ac796a
      - - 8377
        - 8377
        - - 178
          - 1
          - 0
          - 0
          - 06a85ec723a6
      - - 8381
        - 8381
        - - 58
          - 1
          - 0
          - 0
          - 02df9a0a1d6c
      - - 8383
        - 8385
        - - 106
          - 3
          - 0
          - 8
          - 91039a17e99f
      - - 8388
        - 8388
        - - 191
          - 1
          - 0
          - 0
          - 9b88309e18b5
      - - 8392
        - 8392
        - - 58
          - 1
          - 0
          - 0
          - 02df9a0a1d6c
      - - 8394
        - 8396
        - - 105
          - 3
          - 0
          - 9
          - a440bca8f1a4
      - - 8399
        - 8399
        - - 186
          - 1
          - 0
          - 0
          - 8a2923669738
      - - 8403
        - 8403
        - - 63
          - 1
          - 0
          - 0
          - 0cfea846a1d8
      - - 8405
        - 8408
        - - 106
          - 4
          - 4
          - 4
          - bc08f4ddcc7b
      - - 8411
        - 8411
        - - 197
          - 1
          - 0
          - 0
          - 648f4db1f5a4
      - - 8415
        - 8415
        - - 51
          - 1
          - 0
          - 0
          - 2b0c5883e1b4
      - - 8417
        - 8421
        - - 278
          - 5
          - 0
          - 7
          - 2b021b8bb5a0
      - - 8424
        - 8424
        - - 173
          - 1
          - 0
          - 0
          - ba1e7fe570d1
      - - 8428
        - 8428
        - - 60
          - 1
          - 0
          - 0
          - 250ed6c659cd
      - - 8430
        - 8434
        - - 127
          - 5
          - 0
          - 6
          - f1e788f07620
      - - 8437
        - 8437
        - - 166
          - 1
          - 0
          - 0
          - 35fba1c0c6a4
      - - 8441
        - 8441
        - - 67
          - 1
          - 0
          - 0
          - 729097537c4f
      - - 8443
        - 8445
        - - 112
          - 3
          - 0
          - 18
          - 5f23dec0f944
      - - 8448
        - 8448
        - - 179
          - 1
          - 0
          - 0
          - b068730ae56d
      - - 8450
        - 8461
        - - 386
          - 12
          - 0
          - 3
          - e938eec8e42d
      - - 8452
        - 8452
        - - 73
          - 1
          - 0
          - 0
          - 9f8ea8584ff9
      - - 8454
        - 8458
        - - 116
          - 5
          - 0
          - 3
          - 635a3c265207
      - - 8461
        - 8461
        - - 178
          - 1
          - 0
          - 0
          - 08e10006d44c
      - - 8465
        - 8465
        - - 63
          - 1
          - 0
          - 0
          - 0cfea846a1d8
      - - 8467
        - 8469
        - - 186
          - 3
          - 3
          - 3
          - 6802d6de241b
      - - 8472
        - 8472
        - - 173
          - 1
          - 0
          - 0
          - 7b35e1e343c7
      - - 8476
        - 8476
        - - 56
          - 1
          - 0
          - 0
          - 341821f2a1ae
      - - 8478
        - 8482
        - - 156
          - 5
          - 0
          - 5
          - 54b23c8bcbe0
      - - 8485
        - 8485
        - - 179
          - 1
          - 0
          - 0
          - 9c12eef994ef
    T247:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md
      version: 2d007caa6834
      blob: 42106b0d726d
      five:
      - 229805
      - 1192
      - 0
      - 0
      - c73378def5fe
      last:
        lines:
        - 1192
        - 1192
        five:
        - 192
        - 1
        - 0
        - 0
        - 951a88d1d0e0
      used:
      - - 1140
        - 1140
        - - 133
          - 1
          - 0
          - 0
          - 40e0236f7297
      - - 1141
        - 1141
        - - 143
          - 1
          - 0
          - 0
          - 24c2677b498b
      - - 1142
        - 1142
        - - 121
          - 1
          - 0
          - 0
          - 2caebe5a8fbd
      - - 1143
        - 1143
        - - 162
          - 1
          - 0
          - 0
          - 4fdb99e6a716
      - - 1144
        - 1144
        - - 152
          - 1
          - 0
          - 0
          - c6a59eb66e2d
      - - 1145
        - 1145
        - - 130
          - 1
          - 0
          - 0
          - edc2dc854858
      - - 1146
        - 1146
        - - 105
          - 1
          - 0
          - 0
          - 89862c68ea66
      - - 1147
        - 1147
        - - 126
          - 1
          - 0
          - 0
          - 2303b70becd6
      - - 1148
        - 1148
        - - 139
          - 1
          - 0
          - 0
          - c3b784346dd1
      - - 1149
        - 1149
        - - 156
          - 1
          - 0
          - 0
          - 315b83618d68
      - - 1150
        - 1150
        - - 152
          - 1
          - 0
          - 0
          - 050c8636c155
      - - 1151
        - 1151
        - - 150
          - 1
          - 0
          - 0
          - 441ea68e693f
      - - 1152
        - 1152
        - - 126
          - 1
          - 0
          - 0
          - d25f08a4dc40
      - - 1153
        - 1153
        - - 126
          - 1
          - 0
          - 0
          - 442f57d08a7e
      - - 1154
        - 1154
        - - 85
          - 1
          - 0
          - 0
          - d0044fb233f8
      - - 1155
        - 1155
        - - 134
          - 1
          - 0
          - 0
          - 6f32d2365774
      - - 1156
        - 1156
        - - 100
          - 1
          - 0
          - 0
          - abe170259a6b
      - - 1157
        - 1157
        - - 135
          - 1
          - 0
          - 0
          - 5c2e06017154
      - - 1158
        - 1158
        - - 117
          - 1
          - 0
          - 0
          - 165e007b318e
      - - 1159
        - 1159
        - - 133
          - 1
          - 0
          - 0
          - 43c489808889
      - - 1160
        - 1160
        - - 155
          - 1
          - 0
          - 0
          - 04e11a7d9ff1
      - - 1161
        - 1161
        - - 150
          - 1
          - 0
          - 0
          - e80cdb0cba5c
      - - 1162
        - 1162
        - - 176
          - 1
          - 0
          - 0
          - 378df3eb6466
      - - 1163
        - 1163
        - - 136
          - 1
          - 0
          - 0
          - 8b25cd66a119
      - - 1164
        - 1164
        - - 118
          - 1
          - 0
          - 0
          - c2ba753a670c
      - - 1165
        - 1165
        - - 132
          - 1
          - 0
          - 0
          - af93d8e5f976
      - - 1166
        - 1166
        - - 141
          - 1
          - 0
          - 0
          - c4479b0d2209
      - - 1167
        - 1167
        - - 152
          - 1
          - 0
          - 0
          - 4b8ca5b9a019
      - - 1168
        - 1168
        - - 133
          - 1
          - 0
          - 0
          - 6cd2a776590b
    ASC247:
      named_original: ASC247
      version: c91e69336d2c
      origin: 具名原件
      blob: dfcc1661f28a
      five:
      - 17518
      - 1
      - 0
      - 0
      - c91e69336d2c
      last:
        lines:
        - 1
        - 1
        five:
        - 17518
        - 1
        - 0
        - 0
        - c91e69336d2c
      used:
      - - 1
        - 1
        - - 17518
          - 1
          - 0
          - 0
          - c91e69336d2c
    A247:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/facts-and-boundaries.yaml
      version: 2d007caa6834
      blob: 72e26f6e2368
      five:
      - 213990
      - 700
      - 0
      - 0
      - 9386eff90ef4
      last:
        lines:
        - 700
        - 700
        five:
        - 65
        - 1
        - 0
        - 0
        - '515369635065'
      used:
      - - 444
        - 444
        - - 412
          - 1
          - 0
          - 0
          - b67f5183dcd9
      - - 445
        - 445
        - - 391
          - 1
          - 0
          - 0
          - f60a644ba902
      - - 446
        - 446
        - - 383
          - 1
          - 0
          - 0
          - 8c56e43a56df
      - - 447
        - 447
        - - 383
          - 1
          - 0
          - 0
          - d5fbead196d3
      - - 448
        - 448
        - - 380
          - 1
          - 0
          - 0
          - c8893328c448
      - - 449
        - 449
        - - 380
          - 1
          - 0
          - 0
          - 7c1966f1bdcb
      - - 450
        - 450
        - - 383
          - 1
          - 0
          - 0
          - c8592b9051a8
      - - 451
        - 451
        - - 932
          - 1
          - 0
          - 0
          - 46d5f847ccb5
      - - 452
        - 452
        - - 426
          - 1
          - 0
          - 0
          - 70857abe2bd9
      - - 453
        - 453
        - - 415
          - 1
          - 0
          - 0
          - 0bb73a82ccc1
      - - 454
        - 454
        - - 415
          - 1
          - 0
          - 0
          - 2e702a68f9f4
      - - 455
        - 455
        - - 418
          - 1
          - 0
          - 0
          - 100a5a237e0d
      - - 456
        - 456
        - - 418
          - 1
          - 0
          - 0
          - e47357058e37
      - - 457
        - 457
        - - 418
          - 1
          - 0
          - 0
          - b62c8da001a7
    B247:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields-paths.dot
      version: 2d007caa6834
      blob: 4dedc68a6a44
      five:
      - 247767
      - 686
      - 0
      - 0
      - 2631bc06eb6c
      last:
        lines:
        - 686
        - 686
        five:
        - 66
        - 1
        - 0
        - 0
        - 87c7791f1a4f
      used:
      - - 446
        - 446
        - - 531
          - 1
          - 0
          - 0
          - 62a07e6345f7
      - - 463
        - 463
        - - 517
          - 1
          - 0
          - 0
          - e41831e720d4
      - - 480
        - 480
        - - 503
          - 1
          - 0
          - 0
          - b806670b1a5e
      - - 497
        - 497
        - - 503
          - 1
          - 0
          - 0
          - 935db1c01bab
      - - 514
        - 514
        - - 498
          - 1
          - 0
          - 0
          - 7b5ef163627f
      - - 531
        - 531
        - - 498
          - 1
          - 0
          - 0
          - 8fc7b21cbe8e
      - - 548
        - 548
        - - 503
          - 1
          - 0
          - 0
          - 39f1321f096f
      - - 565
        - 565
        - - 1136
          - 1
          - 0
          - 0
          - b51dda08bcf3
      - - 582
        - 582
        - - 562
          - 1
          - 0
          - 0
          - 9d2565f66d44
      - - 599
        - 599
        - - 543
          - 1
          - 0
          - 0
          - 394b956cf022
      - - 616
        - 616
        - - 543
          - 1
          - 0
          - 0
          - 9f58b7783b70
      - - 633
        - 633
        - - 548
          - 1
          - 0
          - 0
          - 2520cd73c136
      - - 650
        - 650
        - - 548
          - 1
          - 0
          - 0
          - 88d7d813c948
      - - 667
        - 667
        - - 548
          - 1
          - 0
          - 0
          - 3717d9030a7c
    M247:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md
      version: 2d007caa6834
      blob: f2733104aad5
      five:
      - 238706
      - 470
      - 0
      - 0
      - dd0d016275c3
      last:
        lines:
        - 470
        - 470
        five:
        - 192
        - 1
        - 0
        - 0
        - 43824f78842c
      used:
      - - 233
        - 244
        - - 182
          - 12
          - 0
          - 0
          - 34fcb283d7b5
      - - 265
        - 265
        - - 279
          - 1
          - 0
          - 0
          - 1f7ed8201f63
    AHB247:
      named_original: AHB247
      version: 256bd822986f
      origin: 具名原件
      blob: d3e4c338b025
      five:
      - 1378
      - 1
      - 0
      - 0
      - 256bd822986f
      last:
        lines:
        - 1
        - 1
        five:
        - 1378
        - 1
        - 0
        - 0
        - 256bd822986f
      used:
      - - 1
        - 1
        - - 1378
          - 1
          - 0
          - 0
          - 256bd822986f
    HB247:
      named_original: HB247
      version: 69accdc20b98
      origin: 具名原件
      blob: 012a8e6b7146
      five:
      - 1482
      - 25
      - 0
      - 0
      - 69accdc20b98
      last:
        lines:
        - 25
        - 25
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 21
        - 21
        - - 19
          - 1
          - 0
          - 0
          - 62d07d2967ff
      - - 24
        - 24
        - - 505
          - 1
          - 0
          - 0
          - 1ffb42695649
    SUMMARY247:
      named_original: SUMMARY247
      version: 664678318fd2
      origin: 具名原件
      blob: 331748918b2e
      five:
      - 483
      - 1
      - 0
      - 0
      - 664678318fd2
      last:
        lines:
        - 1
        - 1
        five:
        - 483
        - 1
        - 0
        - 0
        - 664678318fd2
      used:
      - - 1
        - 1
        - - 483
          - 1
          - 0
          - 0
          - 664678318fd2
    STOP247:
      named_original: STOP247
      version: 596caca59b3e
      origin: 具名原件
      blob: ef26cae3b2d9
      five:
      - 3551
      - 130
      - 0
      - 0
      - 596caca59b3e
      last:
        lines:
        - 130
        - 130
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 105
        - 105
        - - 19
          - 1
          - 0
          - 0
          - d47c7ab647fb
    STATE247:
      named_original: STATE247
      version: ea7056395d39
      origin: 具名原件
      blob: d2d560edb256
      five:
      - 44703
      - 641
      - 0
      - 0
      - ea7056395d39
      last:
        lines:
        - 641
        - 641
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 205
        - 205
        - - 21
          - 1
          - 0
          - 0
          - 04701e765b69
      - - 207
        - 207
        - - 508
          - 1
          - 0
          - 0
          - 3d5e696e439b
      - - 322
        - 322
        - - 21
          - 1
          - 0
          - 0
          - 636a032c6ce0
      - - 360
        - 360
        - - 29
          - 1
          - 0
          - 0
          - 11aabfccbd5f
      - - 361
        - 361
        - - 477
          - 1
          - 0
          - 0
          - 176c15285ca4
      - - 364
        - 364
        - - 101
          - 1
          - 0
          - 0
          - 1e23e38175b7
    HB247R:
      named_original: HB247R
      version: fe16e0f22c4a
      origin: 具名原件
      blob: 65f6a8bd8da5
      five:
      - 1696
      - 32
      - 0
      - 0
      - fe16e0f22c4a
      last:
        lines:
        - 32
        - 32
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 8
        - 8
        - - 27
          - 1
          - 0
          - 0
          - 05387254c1ba
    ASC247R:
      named_original: ASC247R
      version: 25711f76967e
      origin: 具名原件
      blob: 4c76c3feec86
      five:
      - 130083
      - 6720
      - 0
      - 0
      - 25711f76967e
      last:
        lines:
        - 6720
        - 6720
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 6043
        - 6147
        - - 2612
          - 105
          - 0
          - 0
          - 1e90ff79dd3a
      - - 6266
        - 6312
        - - 1139
          - 47
          - 0
          - 0
          - 428947a27ade
      - - 6689
        - 6689
        - - 27
          - 1
          - 0
          - 0
          - 05387254c1ba
    C317:
      path: agent-workspace/lead/MYOS2-LEAD-002/317-kernel-fat-directory-time-fields-contract.md
      version: 69bb35cdb2b7
      blob: a7786850dab6
      five:
      - 42491
      - 296
      - 0
      - 0
      - 4366eddd3b4c
      last:
        lines:
        - 296
        - 296
        five:
        - 226
        - 1
        - 0
        - 0
        - 7adfb01941fe
      used:
      - - 198
        - 198
        - - 72
          - 1
          - 0
          - 0
          - 0ba174244e71
      - - 275
        - 275
        - - 1025
          - 1
          - 0
          - 0
          - d4965ad9b34f
    P2:
      path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
      version: 22ba66977526
      blob: ebb0e304cf48
      five:
      - 10239
      - 117
      - 0
      - 0
      - 3a38f239f4a8
      last:
        lines:
        - 117
        - 117
        five:
        - 286
        - 1
        - 0
        - 0
        - 5c6189c05607
      used:
      - - 28
        - 28
        - - 143
          - 1
          - 0
          - 0
          - a7eedae7f2d1
    ORDER:
      path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
      version: 22ba66977526
      blob: ddc6117ded77
      five:
      - 90690
      - 610
      - 0
      - 0
      - 199d80aca4e3
      last:
        lines:
        - 610
        - 610
        five:
        - 231
        - 1
        - 0
        - 0
        - 66944dd5601e
      used:
      - - 541
        - 550
        - - 1309
          - 10
          - 0
          - 0
          - f46d8a0d3474
    AD242:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
      version: 06253f424db5
      blob: 88e127c54bf8
      five:
      - 94739
      - 747
      - 0
      - 0
      - 58875d795a02
      last:
        lines:
        - 747
        - 747
        five:
        - 177
        - 1
        - 0
        - 0
        - 5314f607ffe3
      used:
      - - 228
        - 232
        - - 1468
          - 5
          - 0
          - 0
          - c3b475bc6d94
    I247:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
      version: 2d92b602ff1a
      embedded_in: AD247
      outer:
      - 88
      - 589
      blob: 9ab9be8f4acf
      five:
      - 234407
      - 502
      - 0
      - 0
      - 96634555d1c7
      last:
        lines:
        - 502
        - 502
        five:
        - 226
        - 1
        - 0
        - 0
        - 12ea4b764eac
      used:
      - - 100
        - 100
        - - 670
          - 1
          - 0
          - 0
          - 2ff5edd4f2aa
      - - 130
        - 130
        - - 100
          - 1
          - 0
          - 0
          - e6cb76298497
      - - 213
        - 213
        - - 95
          - 1
          - 0
          - 0
          - 11d20a749543
      - - 214
        - 214
        - - 85
          - 1
          - 0
          - 0
          - 5681062f8c1f
      - - 494
        - 494
        - - 367
          - 1
          - 0
          - 0
          - fc1417915110
      - - 498
        - 498
        - - 330
          - 1
          - 0
          - 0
          - 7e35c8021c3a
    AD247:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
      version: 2d92b602ff1a
      blob: b7c6bb58f22e
      five:
      - 238736
      - 589
      - 0
      - 0
      - 45db09bc585a
      last:
        lines:
        - 589
        - 589
        five:
        - 226
        - 1
        - 0
        - 0
        - 12ea4b764eac
      used:
      - - 66
        - 68
        - - 34
          - 3
          - 0
          - 0
          - 2ed4733037b5
    K247:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat-directory-time-fields247-reviewed-pcie-virtual-channel-resources248.md
      version: 2d92b602ff1a
      blob: a136fd38fe0f
      five:
      - 14723
      - 203
      - 0
      - 0
      - 7141e9d76ba8
      last:
        lines:
        - 203
        - 203
        five:
        - 101
        - 1
        - 0
        - 0
        - d03123dd61df
      used:
      - - 81
        - 81
        - - 958
          - 1
          - 0
          - 0
          - a7dfd2ab9c96
    STOP248:
      named_original: STOP248
      version: 9bdbb5e20638
      origin: 具名原件
      blob: 12c017d94c92
      five:
      - 3514
      - 130
      - 0
      - 0
      - 9bdbb5e20638
      last:
        lines:
        - 130
        - 130
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 19
        - 19
        - - 87
          - 1
          - 0
          - 0
          - 6fe45c9dea83
      - - 105
        - 105
        - - 19
          - 1
          - 0
          - 0
          - 17019c578a16
      - - 106
        - 106
        - - 53
          - 1
          - 0
          - 0
          - e628855c6b7f
    ASC248:
      named_original: ASC248
      version: bc944536e984
      origin: 具名原件
      blob: ee7cd008c6f7
      five:
      - 35633
      - 1
      - 0
      - 0
      - bc944536e984
      last:
        lines:
        - 1
        - 1
        five:
        - 35633
        - 1
        - 0
        - 0
        - bc944536e984
      used:
      - - 1
        - 1
        - - 35633
          - 1
          - 0
          - 0
          - bc944536e984
    AHB248:
      named_original: AHB248
      version: 64b503314625
      origin: 具名原件
      blob: 796b2f0cb41e
      five:
      - 1509
      - 1
      - 0
      - 0
      - 64b503314625
      last:
        lines:
        - 1
        - 1
        five:
        - 1509
        - 1
        - 0
        - 0
        - 64b503314625
      used:
      - - 1
        - 1
        - - 1509
          - 1
          - 0
          - 0
          - 64b503314625
    HB248:
      named_original: HB248
      version: afa5b3881cca
      origin: 具名原件
      blob: 79c6831e03df
      five:
      - 1613
      - 25
      - 0
      - 0
      - afa5b3881cca
      last:
        lines:
        - 25
        - 25
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 21
        - 21
        - - 19
          - 1
          - 0
          - 0
          - 14d8ad23fe16
      - - 24
        - 24
        - - 625
          - 1
          - 0
          - 0
          - e0b7931e7fde
    SUMMARY248:
      named_original: SUMMARY248
      version: 1d04ec70d95b
      origin: 具名原件
      blob: 7c8277f5f196
      five:
      - 603
      - 1
      - 0
      - 0
      - 1d04ec70d95b
      last:
        lines:
        - 1
        - 1
        five:
        - 603
        - 1
        - 0
        - 0
        - 1d04ec70d95b
      used:
      - - 1
        - 1
        - - 603
          - 1
          - 0
          - 0
          - 1d04ec70d95b
    D248:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/deferred-findings.yaml
      version: 773ea4f31cef
      blob: 78eadfdae6f5
      five:
      - 8538021
      - 4691
      - 0
      - 0
      - 978f5bb7840f
      last:
        lines:
        - 4691
        - 4691
        five:
        - 99
        - 1
        - 0
        - 0
        - 0e71c392384d
      used:
      - - 3362
        - 3371
        - - 26071
          - 10
          - 0
          - 0
          - 04a0c2d7950b
    E248:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/evidence.md
      version: 773ea4f31cef
      blob: 7b22aedffeda
      five:
      - 997933
      - 2072
      - 0
      - 94
      - 1d77a688ec98
      last:
        lines:
        - 2072
        - 2072
        five:
        - 4
        - 1
        - 0
        - 0
        - 47c06c561d5c
      used:
      - - 1482
        - 1491
        - - 26708
          - 10
          - 0
          - 0
          - bb2ca510a3eb
    EXECRQ247:
      named_original: EXECRQ247
      version: 68ce316d57a7
      origin: 具名原件
      blob: 61a03df1c219
      five:
      - 1079
      - 3
      - 0
      - 0
      - 68ce316d57a7
      last:
        lines:
        - 3
        - 3
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 2
        - 2
        - - 1075
          - 1
          - 0
          - 0
          - 0ff3e7f56b4c
    EXECRS247:
      named_original: EXECRS247
      version: 14d9015ade41
      origin: 具名原件
      blob: 619cf4dd2110
      five:
      - 2949
      - 47
      - 0
      - 0
      - 14d9015ade41
      last:
        lines:
        - 47
        - 47
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 31
        - 31
        - - 1076
          - 1
          - 0
          - 0
          - 246c8d05c8e4
    EXDIRECT247:
      named_original: EXDIRECT247
      version: 14d9015ade41
      origin: 具名原件
      blob: 619cf4dd2110
      five:
      - 2949
      - 47
      - 0
      - 0
      - 14d9015ade41
      last:
        lines:
        - 47
        - 47
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 31
        - 31
        - - 1076
          - 1
          - 0
          - 0
          - 246c8d05c8e4
    EXPROOF247:
      named_original: EXPROOF247
      version: 14d9015ade41
      origin: 具名原件
      blob: 619cf4dd2110
      five:
      - 2949
      - 47
      - 0
      - 0
      - 14d9015ade41
      last:
        lines:
        - 47
        - 47
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 31
        - 31
        - - 1076
          - 1
          - 0
          - 0
          - 246c8d05c8e4
    EXECRQ248:
      named_original: EXECRQ248
      version: fe50c1236b39
      origin: 具名原件
      blob: 8ef8ff176606
      five:
      - 1209
      - 3
      - 0
      - 0
      - fe50c1236b39
      last:
        lines:
        - 3
        - 3
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 2
        - 2
        - - 1205
          - 1
          - 0
          - 0
          - bb7941829765
    EXECRS248:
      named_original: EXECRS248
      version: 1e5c29ad6c49
      origin: 具名原件
      blob: 5d2321dce0dc
      five:
      - 3079
      - 47
      - 0
      - 0
      - 1e5c29ad6c49
      last:
        lines:
        - 47
        - 47
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 31
        - 31
        - - 1206
          - 1
          - 0
          - 0
          - 3a6af12384f8
    EXDIRECT248:
      named_original: EXDIRECT248
      version: 1e5c29ad6c49
      origin: 具名原件
      blob: 5d2321dce0dc
      five:
      - 3079
      - 47
      - 0
      - 0
      - 1e5c29ad6c49
      last:
        lines:
        - 47
        - 47
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 31
        - 31
        - - 1206
          - 1
          - 0
          - 0
          - 3a6af12384f8
    EXPROOF248:
      named_original: EXPROOF248
      version: 1e5c29ad6c49
      origin: 具名原件
      blob: 5d2321dce0dc
      five:
      - 3079
      - 47
      - 0
      - 0
      - 1e5c29ad6c49
      last:
        lines:
        - 47
        - 47
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 31
        - 31
        - - 1206
          - 1
          - 0
          - 0
          - 3a6af12384f8
    M248:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/MANIFEST.md
      version: 773ea4f31cef
      blob: d912c83d761a
      five:
      - 358230
      - 5118
      - 0
      - 0
      - 48a1b21954e3
      last:
        lines:
        - 5118
        - 5118
        five:
        - 1
        - 1
        - 0
        - 0
        - 01ba4719c80b
      used:
      - - 4980
        - 4992
        - - 1399
          - 13
          - 0
          - 0
          - 00f35a468050
    T248:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/kernel-pcie-virtual-channel-resources.md
      version: 773ea4f31cef
      blob: 444eec2709c3
      five:
      - 301493
      - 3325
      - 0
      - 0
      - f2b2570191e3
      last:
        lines:
        - 3325
        - 3325
        five:
        - 1
        - 1
        - 0
        - 0
        - 01ba4719c80b
      used:
      - - 3118
        - 3124
        - - 793
          - 7
          - 0
          - 0
          - f17664c3d8f1
    ASC248R:
      named_original: ASC248R
      version: 4675cc8aaa36
      origin: 具名原件
      blob: e809a91176c4
      five:
      - 3174587
      - 95616
      - 0
      - 0
      - 4675cc8aaa36
      last:
        lines:
        - 95616
        - 95616
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      used:
      - - 9510
        - 9606
        - - 2276
          - 97
          - 0
          - 0
          - 638b22fbed8e
      - - 9607
        - 9671
        - - 1606
          - 65
          - 0
          - 0
          - e40650b97e83
      - - 9672
        - 9738
        - - 1646
          - 67
          - 0
          - 0
          - fa6e01abcdbd
      - - 9739
        - 9799
        - - 1541
          - 61
          - 0
          - 0
          - 45cbba789f09
      - - 9800
        - 9857
        - - 1492
          - 58
          - 0
          - 0
          - 38855b49ca64
    D247:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/deferred-findings.yaml
      version: 2d007caa6834
      blob: d075ff8e0d87
      five:
      - 6832823
      - 7277
      - 0
      - 0
      - f82a173b4383
      last:
        lines:
        - 7277
        - 7277
        five:
        - 65
        - 1
        - 0
        - 0
        - 6976e51813a8
      used:
      - - 6507
        - 6514
        - - 131
          - 8
          - 0
          - 0
          - d1df73682b18
      - - 6513
        - 6513
        - - 8
          - 1
          - 0
          - 0
          - eb478eec286a
    I248:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
      version: 22ba66977526
      embedded_in: AD248
      outer:
      - 85
      - 638
      blob: be16d6747d0c
      five:
      - 186674
      - 554
      - 0
      - 0
      - 7f8660e241d2
      last:
        lines:
        - 554
        - 554
        five:
        - 238
        - 1
        - 0
        - 0
        - 625b6bac8547
      used:
      - - 194
        - 239
        - - 5109
          - 46
          - 0
          - 0
          - 07a4bf6584d9
      - - 360
        - 367
        - - 5200
          - 8
          - 0
          - 0
          - 36f96a7673d9
active_search:
  a039d9803ade:
    hit_lines: 32
    by_symbol:
      pci_rebar_get_current_size: 1
      pci_rebar_set_size: 1
      pci_rebar_size_to_bytes: 1
      PCI_HEADER_TYPE: 2
      PCI_HEADER_TYPE_NORMAL: 2
      PCI_HEADER_TYPE_BRIDGE: 3
      pci_rebar_bytes_to_size: 1
      pci_rebar_get_possible_sizes: 1
      pci_resize_resource: 1
      PCI_HEADER_TYPE_MASK: 1
      PCI_BASE_ADDRESS_0: 1
      PCI_BASE_ADDRESS_1: 1
      PCI_BASE_ADDRESS_2: 1
      PCI_BASE_ADDRESS_3: 1
      PCI_BASE_ADDRESS_4: 1
      PCI_BASE_ADDRESS_5: 1
      PCI_EXT_CAP_ID: 1
      PCI_EXT_CAP_VER: 1
      PCI_EXT_CAP_NEXT: 1
      PCI_EXT_CAP_ID_REBAR: 1
      PCI_REBAR_CAP: 1
      PCI_REBAR_CAP_SIZES: 1
      PCI_REBAR_CTRL: 1
      PCI_REBAR_CTRL_BAR_IDX: 1
      PCI_REBAR_CTRL_NBAR_MASK: 1
      PCI_REBAR_CTRL_NBAR_SHIFT: 1
      PCI_REBAR_CTRL_BAR_SIZE: 1
      PCI_REBAR_CTRL_BAR_SHIFT: 1
    counts_by_actual_form:
      注释声明: 4
      注释体名称: 2
      活动调用的寄存器偏移实参: 1
      注释用字: 3
      宏定义: 22
    actual_rows:
    - source:
        path: mykernel/drivers/pci/pci.h
        version: a039d9803ade
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 615
          - 615
          five:
          - 62
          - 1
          - 0
          - 1
          - 149d7f359d0e
      symbols:
      - pci_rebar_get_current_size
      kind: comment
      original: "\t// int pci_rebar_get_current_size(pci_dev_s *pdev, int bar);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/pci.h
        version: a039d9803ade
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 616
          - 616
          five:
          - 64
          - 1
          - 0
          - 1
          - 5c03e64bb5a5
      symbols:
      - pci_rebar_set_size
      kind: comment
      original: "\t// int pci_rebar_set_size(pci_dev_s *pdev, int bar, int size);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/pci.h
        version: a039d9803ade
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 617
          - 617
          five:
          - 56
          - 1
          - 0
          - 1
          - e82efc476c06
      symbols:
      - pci_rebar_size_to_bytes
      kind: comment
      original: "\t// static inline u64 pci_rebar_size_to_bytes(int size)\n"
      kind_actual: 注释体名称
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: a039d9803ade
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 96
          - 96
          five:
          - 56
          - 1
          - 0
          - 1
          - 3b7278a89b6d
      symbols:
      - PCI_HEADER_TYPE
      kind: text_use
      original: "\tpci_read_config_byte(dev, PCI_HEADER_TYPE, &hdr_type);\n"
      kind_actual: 活动调用的寄存器偏移实参
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: a039d9803ade
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 190
          - 190
          five:
          - 60
          - 1
          - 0
          - 3
          - 16de2e84bf39
      symbols:
      - PCI_HEADER_TYPE_NORMAL
      kind: comment
      original: "\t// case PCI_HEADER_TYPE_NORMAL:\t\t    /* standard header */\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: a039d9803ade
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 242
          - 242
          five:
          - 58
          - 1
          - 0
          - 3
          - cf8b6be86714
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: comment
      original: "\t// case PCI_HEADER_TYPE_BRIDGE:\t\t    /* bridge header */\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: a039d9803ade
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 889
          - 889
          five:
          - 55
          - 1
          - 0
          - 2
          - 4c05cf6362aa
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: comment
      original: "\t// \treturn dev->hdr_type == PCI_HEADER_TYPE_BRIDGE ||\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: a039d9803ade
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1505
          - 1505
          five:
          - 57
          - 1
          - 0
          - 1
          - 9b4432987f47
      symbols:
      - pci_rebar_bytes_to_size
      kind: comment
      original: "\t// static inline int pci_rebar_bytes_to_size(u64 bytes)\n"
      kind_actual: 注释体名称
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: a039d9803ade
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1513
          - 1513
          five:
          - 64
          - 1
          - 0
          - 1
          - 287fe2e46ee7
      symbols:
      - pci_rebar_get_possible_sizes
      kind: comment
      original: "\t// u32 pci_rebar_get_possible_sizes(pci_dev_s *pdev, int bar);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: a039d9803ade
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1514
          - 1514
          five:
          - 75
          - 1
          - 0
          - 1
          - 2859946cd527
      symbols:
      - pci_resize_resource
      kind: comment
      original: "\t// int __must_check pci_resize_resource(pci_dev_s *dev, int i, int size);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 78
          - 78
          five:
          - 46
          - 1
          - 0
          - 6
          - c8c21370b9cc
      symbols:
      - PCI_HEADER_TYPE
      kind: definition
      original: "\t#define PCI_HEADER_TYPE\t\t\t\t0x0e\t/* 8 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 79
          - 79
          five:
          - 37
          - 1
          - 0
          - 5
          - 86d10b4749c3
      symbols:
      - PCI_HEADER_TYPE_MASK
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_MASK\t\t0x7f\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 80
          - 80
          five:
          - 36
          - 1
          - 0
          - 5
          - 6319303acb34
      symbols:
      - PCI_HEADER_TYPE_NORMAL
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_NORMAL\t\t0\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 81
          - 81
          five:
          - 36
          - 1
          - 0
          - 5
          - 3a9bf7b829a5
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_BRIDGE\t\t1\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 95
          - 95
          five:
          - 50
          - 1
          - 0
          - 6
          - 2e2ebbadd17a
      symbols:
      - PCI_BASE_ADDRESS_0
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_0\t\t\t\t0x10\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 96
          - 96
          five:
          - 67
          - 1
          - 0
          - 6
          - ca7b1d604367
      symbols:
      - PCI_BASE_ADDRESS_1
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_1\t\t\t\t0x14\t/* 32 bits [htype 0,1 only] */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 97
          - 97
          five:
          - 65
          - 1
          - 0
          - 6
          - d88d6522dde4
      symbols:
      - PCI_BASE_ADDRESS_2
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_2\t\t\t\t0x18\t/* 32 bits [htype 0 only] */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 98
          - 98
          five:
          - 50
          - 1
          - 0
          - 6
          - 63f61ed77789
      symbols:
      - PCI_BASE_ADDRESS_3
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_3\t\t\t\t0x1c\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 99
          - 99
          five:
          - 50
          - 1
          - 0
          - 6
          - d5320f272fb6
      symbols:
      - PCI_BASE_ADDRESS_4
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_4\t\t\t\t0x20\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 100
          - 100
          five:
          - 50
          - 1
          - 0
          - 6
          - 87904636acee
      symbols:
      - PCI_BASE_ADDRESS_5
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_5\t\t\t\t0x24\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 704
          - 704
          five:
          - 55
          - 1
          - 0
          - 3
          - efa5b88867b2
      symbols:
      - PCI_EXT_CAP_ID
      kind: definition
      original: "\t#define PCI_EXT_CAP_ID(header)\t\t(header & 0x0000ffff)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 705
          - 705
          five:
          - 57
          - 1
          - 0
          - 3
          - 8cda69b75d62
      symbols:
      - PCI_EXT_CAP_VER
      kind: definition
      original: "\t#define PCI_EXT_CAP_VER(header)\t\t((header >> 16) & 0xf)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 706
          - 706
          five:
          - 59
          - 1
          - 0
          - 2
          - 68b5e0b14bcd
      symbols:
      - PCI_EXT_CAP_NEXT
      kind: definition
      original: "\t#define PCI_EXT_CAP_NEXT(header)\t((header >> 20) & 0xffc)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 728
          - 728
          five:
          - 55
          - 1
          - 0
          - 3
          - 9fa19e9f9b1c
      symbols:
      - PCI_EXT_CAP_ID_REBAR
      kind: definition
      original: "\t#define PCI_EXT_CAP_ID_REBAR\t0x15\t/* Resizable BAR */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1003
          - 1003
          five:
          - 52
          - 1
          - 0
          - 4
          - 364cba938e7c
      symbols:
      - PCI_REBAR_CAP
      kind: definition
      original: "\t#define PCI_REBAR_CAP\t\t4\t/* capability register */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1004
          - 1004
          five:
          - 69
          - 1
          - 0
          - 3
          - 907ccc232c9c
      symbols:
      - PCI_REBAR_CAP_SIZES
      kind: definition
      original: "\t#define  PCI_REBAR_CAP_SIZES\t\t0x00FFFFF0  /* supported BAR sizes */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1005
          - 1005
          five:
          - 50
          - 1
          - 0
          - 4
          - 0ccb43d156a8
      symbols:
      - PCI_REBAR_CTRL
      kind: definition
      original: "\t#define PCI_REBAR_CTRL\t\t8\t/* control register */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1006
          - 1006
          five:
          - 62
          - 1
          - 0
          - 3
          - d4c97c579f58
      symbols:
      - PCI_REBAR_CTRL_BAR_IDX
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_IDX\t\t0x00000007  /* BAR index */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1007
          - 1007
          five:
          - 73
          - 1
          - 0
          - 2
          - c454fc86c591
      symbols:
      - PCI_REBAR_CTRL_NBAR_MASK
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_NBAR_MASK\t0x000000E0  /* # of resizable BARs */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1008
          - 1008
          five:
          - 68
          - 1
          - 0
          - 3
          - c8962ae1b7b1
      symbols:
      - PCI_REBAR_CTRL_NBAR_SHIFT
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_NBAR_SHIFT\t5\t    /* shift for # of BARs */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1009
          - 1009
          five:
          - 61
          - 1
          - 0
          - 2
          - ca28e6bd4262
      symbols:
      - PCI_REBAR_CTRL_BAR_SIZE
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_SIZE\t0x00001F00  /* BAR size */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1010
          - 1010
          five:
          - 66
          - 1
          - 0
          - 3
          - 17ce9c498d93
      symbols:
      - PCI_REBAR_CTRL_BAR_SHIFT
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_SHIFT\t8\t    /* shift for BAR size */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
  265f8a5a04cd:
    hit_lines: 32
    by_symbol:
      pci_rebar_get_current_size: 1
      pci_rebar_set_size: 1
      pci_rebar_size_to_bytes: 1
      PCI_HEADER_TYPE: 2
      PCI_HEADER_TYPE_NORMAL: 2
      PCI_HEADER_TYPE_BRIDGE: 3
      pci_rebar_bytes_to_size: 1
      pci_rebar_get_possible_sizes: 1
      pci_resize_resource: 1
      PCI_HEADER_TYPE_MASK: 1
      PCI_BASE_ADDRESS_0: 1
      PCI_BASE_ADDRESS_1: 1
      PCI_BASE_ADDRESS_2: 1
      PCI_BASE_ADDRESS_3: 1
      PCI_BASE_ADDRESS_4: 1
      PCI_BASE_ADDRESS_5: 1
      PCI_EXT_CAP_ID: 1
      PCI_EXT_CAP_VER: 1
      PCI_EXT_CAP_NEXT: 1
      PCI_EXT_CAP_ID_REBAR: 1
      PCI_REBAR_CAP: 1
      PCI_REBAR_CAP_SIZES: 1
      PCI_REBAR_CTRL: 1
      PCI_REBAR_CTRL_BAR_IDX: 1
      PCI_REBAR_CTRL_NBAR_MASK: 1
      PCI_REBAR_CTRL_NBAR_SHIFT: 1
      PCI_REBAR_CTRL_BAR_SIZE: 1
      PCI_REBAR_CTRL_BAR_SHIFT: 1
    counts_by_actual_form:
      注释声明: 4
      注释体名称: 2
      活动调用的寄存器偏移实参: 1
      注释用字: 3
      宏定义: 22
    actual_rows:
    - source:
        path: mykernel/drivers/pci/pci.h
        version: 265f8a5a04cd
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 615
          - 615
          five:
          - 62
          - 1
          - 0
          - 1
          - 149d7f359d0e
      symbols:
      - pci_rebar_get_current_size
      kind: comment
      original: "\t// int pci_rebar_get_current_size(pci_dev_s *pdev, int bar);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/pci.h
        version: 265f8a5a04cd
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 616
          - 616
          five:
          - 64
          - 1
          - 0
          - 1
          - 5c03e64bb5a5
      symbols:
      - pci_rebar_set_size
      kind: comment
      original: "\t// int pci_rebar_set_size(pci_dev_s *pdev, int bar, int size);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/pci.h
        version: 265f8a5a04cd
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 617
          - 617
          five:
          - 56
          - 1
          - 0
          - 1
          - e82efc476c06
      symbols:
      - pci_rebar_size_to_bytes
      kind: comment
      original: "\t// static inline u64 pci_rebar_size_to_bytes(int size)\n"
      kind_actual: 注释体名称
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: 265f8a5a04cd
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 96
          - 96
          five:
          - 56
          - 1
          - 0
          - 1
          - 3b7278a89b6d
      symbols:
      - PCI_HEADER_TYPE
      kind: text_use
      original: "\tpci_read_config_byte(dev, PCI_HEADER_TYPE, &hdr_type);\n"
      kind_actual: 活动调用的寄存器偏移实参
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: 265f8a5a04cd
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 190
          - 190
          five:
          - 60
          - 1
          - 0
          - 3
          - 16de2e84bf39
      symbols:
      - PCI_HEADER_TYPE_NORMAL
      kind: comment
      original: "\t// case PCI_HEADER_TYPE_NORMAL:\t\t    /* standard header */\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: 265f8a5a04cd
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 242
          - 242
          five:
          - 58
          - 1
          - 0
          - 3
          - cf8b6be86714
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: comment
      original: "\t// case PCI_HEADER_TYPE_BRIDGE:\t\t    /* bridge header */\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: 265f8a5a04cd
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 889
          - 889
          five:
          - 55
          - 1
          - 0
          - 2
          - 4c05cf6362aa
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: comment
      original: "\t// \treturn dev->hdr_type == PCI_HEADER_TYPE_BRIDGE ||\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: 265f8a5a04cd
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1505
          - 1505
          five:
          - 57
          - 1
          - 0
          - 1
          - 9b4432987f47
      symbols:
      - pci_rebar_bytes_to_size
      kind: comment
      original: "\t// static inline int pci_rebar_bytes_to_size(u64 bytes)\n"
      kind_actual: 注释体名称
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: 265f8a5a04cd
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1513
          - 1513
          five:
          - 64
          - 1
          - 0
          - 1
          - 287fe2e46ee7
      symbols:
      - pci_rebar_get_possible_sizes
      kind: comment
      original: "\t// u32 pci_rebar_get_possible_sizes(pci_dev_s *pdev, int bar);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: 265f8a5a04cd
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1514
          - 1514
          five:
          - 75
          - 1
          - 0
          - 1
          - 2859946cd527
      symbols:
      - pci_resize_resource
      kind: comment
      original: "\t// int __must_check pci_resize_resource(pci_dev_s *dev, int i, int size);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 78
          - 78
          five:
          - 46
          - 1
          - 0
          - 6
          - c8c21370b9cc
      symbols:
      - PCI_HEADER_TYPE
      kind: definition
      original: "\t#define PCI_HEADER_TYPE\t\t\t\t0x0e\t/* 8 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 79
          - 79
          five:
          - 37
          - 1
          - 0
          - 5
          - 86d10b4749c3
      symbols:
      - PCI_HEADER_TYPE_MASK
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_MASK\t\t0x7f\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 80
          - 80
          five:
          - 36
          - 1
          - 0
          - 5
          - 6319303acb34
      symbols:
      - PCI_HEADER_TYPE_NORMAL
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_NORMAL\t\t0\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 81
          - 81
          five:
          - 36
          - 1
          - 0
          - 5
          - 3a9bf7b829a5
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_BRIDGE\t\t1\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 95
          - 95
          five:
          - 50
          - 1
          - 0
          - 6
          - 2e2ebbadd17a
      symbols:
      - PCI_BASE_ADDRESS_0
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_0\t\t\t\t0x10\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 96
          - 96
          five:
          - 67
          - 1
          - 0
          - 6
          - ca7b1d604367
      symbols:
      - PCI_BASE_ADDRESS_1
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_1\t\t\t\t0x14\t/* 32 bits [htype 0,1 only] */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 97
          - 97
          five:
          - 65
          - 1
          - 0
          - 6
          - d88d6522dde4
      symbols:
      - PCI_BASE_ADDRESS_2
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_2\t\t\t\t0x18\t/* 32 bits [htype 0 only] */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 98
          - 98
          five:
          - 50
          - 1
          - 0
          - 6
          - 63f61ed77789
      symbols:
      - PCI_BASE_ADDRESS_3
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_3\t\t\t\t0x1c\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 99
          - 99
          five:
          - 50
          - 1
          - 0
          - 6
          - d5320f272fb6
      symbols:
      - PCI_BASE_ADDRESS_4
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_4\t\t\t\t0x20\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 100
          - 100
          five:
          - 50
          - 1
          - 0
          - 6
          - 87904636acee
      symbols:
      - PCI_BASE_ADDRESS_5
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_5\t\t\t\t0x24\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 704
          - 704
          five:
          - 55
          - 1
          - 0
          - 3
          - efa5b88867b2
      symbols:
      - PCI_EXT_CAP_ID
      kind: definition
      original: "\t#define PCI_EXT_CAP_ID(header)\t\t(header & 0x0000ffff)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 705
          - 705
          five:
          - 57
          - 1
          - 0
          - 3
          - 8cda69b75d62
      symbols:
      - PCI_EXT_CAP_VER
      kind: definition
      original: "\t#define PCI_EXT_CAP_VER(header)\t\t((header >> 16) & 0xf)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 706
          - 706
          five:
          - 59
          - 1
          - 0
          - 2
          - 68b5e0b14bcd
      symbols:
      - PCI_EXT_CAP_NEXT
      kind: definition
      original: "\t#define PCI_EXT_CAP_NEXT(header)\t((header >> 20) & 0xffc)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 728
          - 728
          five:
          - 55
          - 1
          - 0
          - 3
          - 9fa19e9f9b1c
      symbols:
      - PCI_EXT_CAP_ID_REBAR
      kind: definition
      original: "\t#define PCI_EXT_CAP_ID_REBAR\t0x15\t/* Resizable BAR */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1003
          - 1003
          five:
          - 52
          - 1
          - 0
          - 4
          - 364cba938e7c
      symbols:
      - PCI_REBAR_CAP
      kind: definition
      original: "\t#define PCI_REBAR_CAP\t\t4\t/* capability register */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1004
          - 1004
          five:
          - 69
          - 1
          - 0
          - 3
          - 907ccc232c9c
      symbols:
      - PCI_REBAR_CAP_SIZES
      kind: definition
      original: "\t#define  PCI_REBAR_CAP_SIZES\t\t0x00FFFFF0  /* supported BAR sizes */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1005
          - 1005
          five:
          - 50
          - 1
          - 0
          - 4
          - 0ccb43d156a8
      symbols:
      - PCI_REBAR_CTRL
      kind: definition
      original: "\t#define PCI_REBAR_CTRL\t\t8\t/* control register */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1006
          - 1006
          five:
          - 62
          - 1
          - 0
          - 3
          - d4c97c579f58
      symbols:
      - PCI_REBAR_CTRL_BAR_IDX
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_IDX\t\t0x00000007  /* BAR index */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1007
          - 1007
          five:
          - 73
          - 1
          - 0
          - 2
          - c454fc86c591
      symbols:
      - PCI_REBAR_CTRL_NBAR_MASK
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_NBAR_MASK\t0x000000E0  /* # of resizable BARs */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1008
          - 1008
          five:
          - 68
          - 1
          - 0
          - 3
          - c8962ae1b7b1
      symbols:
      - PCI_REBAR_CTRL_NBAR_SHIFT
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_NBAR_SHIFT\t5\t    /* shift for # of BARs */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1009
          - 1009
          five:
          - 61
          - 1
          - 0
          - 2
          - ca28e6bd4262
      symbols:
      - PCI_REBAR_CTRL_BAR_SIZE
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_SIZE\t0x00001F00  /* BAR size */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1010
          - 1010
          five:
          - 66
          - 1
          - 0
          - 3
          - 17ce9c498d93
      symbols:
      - PCI_REBAR_CTRL_BAR_SHIFT
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_SHIFT\t8\t    /* shift for BAR size */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
  e8e60cd19540:
    hit_lines: 32
    by_symbol:
      pci_rebar_get_current_size: 1
      pci_rebar_set_size: 1
      pci_rebar_size_to_bytes: 1
      PCI_HEADER_TYPE: 2
      PCI_HEADER_TYPE_NORMAL: 2
      PCI_HEADER_TYPE_BRIDGE: 3
      pci_rebar_bytes_to_size: 1
      pci_rebar_get_possible_sizes: 1
      pci_resize_resource: 1
      PCI_HEADER_TYPE_MASK: 1
      PCI_BASE_ADDRESS_0: 1
      PCI_BASE_ADDRESS_1: 1
      PCI_BASE_ADDRESS_2: 1
      PCI_BASE_ADDRESS_3: 1
      PCI_BASE_ADDRESS_4: 1
      PCI_BASE_ADDRESS_5: 1
      PCI_EXT_CAP_ID: 1
      PCI_EXT_CAP_VER: 1
      PCI_EXT_CAP_NEXT: 1
      PCI_EXT_CAP_ID_REBAR: 1
      PCI_REBAR_CAP: 1
      PCI_REBAR_CAP_SIZES: 1
      PCI_REBAR_CTRL: 1
      PCI_REBAR_CTRL_BAR_IDX: 1
      PCI_REBAR_CTRL_NBAR_MASK: 1
      PCI_REBAR_CTRL_NBAR_SHIFT: 1
      PCI_REBAR_CTRL_BAR_SIZE: 1
      PCI_REBAR_CTRL_BAR_SHIFT: 1
    counts_by_actual_form:
      注释声明: 4
      注释体名称: 2
      活动调用的寄存器偏移实参: 1
      注释用字: 3
      宏定义: 22
    actual_rows:
    - source:
        path: mykernel/drivers/pci/pci.h
        version: e8e60cd19540
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 615
          - 615
          five:
          - 62
          - 1
          - 0
          - 1
          - 149d7f359d0e
      symbols:
      - pci_rebar_get_current_size
      kind: comment
      original: "\t// int pci_rebar_get_current_size(pci_dev_s *pdev, int bar);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/pci.h
        version: e8e60cd19540
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 616
          - 616
          five:
          - 64
          - 1
          - 0
          - 1
          - 5c03e64bb5a5
      symbols:
      - pci_rebar_set_size
      kind: comment
      original: "\t// int pci_rebar_set_size(pci_dev_s *pdev, int bar, int size);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/pci.h
        version: e8e60cd19540
        blob: 838b762151d2
        five:
        - 28252
        - 822
        - 0
        - 1120
        - ad143ff74cdd
        last:
          lines:
          - 822
          - 822
          five:
          - 27
          - 1
          - 0
          - 0
          - 489a57ee0d9c
        window:
          lines:
          - 617
          - 617
          five:
          - 56
          - 1
          - 0
          - 1
          - e82efc476c06
      symbols:
      - pci_rebar_size_to_bytes
      kind: comment
      original: "\t// static inline u64 pci_rebar_size_to_bytes(int size)\n"
      kind_actual: 注释体名称
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: e8e60cd19540
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 96
          - 96
          five:
          - 56
          - 1
          - 0
          - 1
          - 3b7278a89b6d
      symbols:
      - PCI_HEADER_TYPE
      kind: text_use
      original: "\tpci_read_config_byte(dev, PCI_HEADER_TYPE, &hdr_type);\n"
      kind_actual: 活动调用的寄存器偏移实参
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: e8e60cd19540
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 190
          - 190
          five:
          - 60
          - 1
          - 0
          - 3
          - 16de2e84bf39
      symbols:
      - PCI_HEADER_TYPE_NORMAL
      kind: comment
      original: "\t// case PCI_HEADER_TYPE_NORMAL:\t\t    /* standard header */\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/drivers/pci/probe.c
        version: e8e60cd19540
        blob: e808a2e9aa98
        five:
        - 8664
        - 301
        - 0
        - 389
        - 95278ad0ab1f
        last:
          lines:
          - 302
          - 302
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 242
          - 242
          five:
          - 58
          - 1
          - 0
          - 3
          - cf8b6be86714
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: comment
      original: "\t// case PCI_HEADER_TYPE_BRIDGE:\t\t    /* bridge header */\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: e8e60cd19540
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 889
          - 889
          five:
          - 55
          - 1
          - 0
          - 2
          - 4c05cf6362aa
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: comment
      original: "\t// \treturn dev->hdr_type == PCI_HEADER_TYPE_BRIDGE ||\n"
      kind_actual: 注释用字
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: e8e60cd19540
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1505
          - 1505
          five:
          - 57
          - 1
          - 0
          - 1
          - 9b4432987f47
      symbols:
      - pci_rebar_bytes_to_size
      kind: comment
      original: "\t// static inline int pci_rebar_bytes_to_size(u64 bytes)\n"
      kind_actual: 注释体名称
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: e8e60cd19540
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1513
          - 1513
          five:
          - 64
          - 1
          - 0
          - 1
          - 287fe2e46ee7
      symbols:
      - pci_rebar_get_possible_sizes
      kind: comment
      original: "\t// u32 pci_rebar_get_possible_sizes(pci_dev_s *pdev, int bar);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/linux/device/pci.h
        version: e8e60cd19540
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
        window:
          lines:
          - 1514
          - 1514
          five:
          - 75
          - 1
          - 0
          - 1
          - 2859946cd527
      symbols:
      - pci_resize_resource
      kind: comment
      original: "\t// int __must_check pci_resize_resource(pci_dev_s *dev, int i, int size);\n"
      kind_actual: 注释声明
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 78
          - 78
          five:
          - 46
          - 1
          - 0
          - 6
          - c8c21370b9cc
      symbols:
      - PCI_HEADER_TYPE
      kind: definition
      original: "\t#define PCI_HEADER_TYPE\t\t\t\t0x0e\t/* 8 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 79
          - 79
          five:
          - 37
          - 1
          - 0
          - 5
          - 86d10b4749c3
      symbols:
      - PCI_HEADER_TYPE_MASK
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_MASK\t\t0x7f\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 80
          - 80
          five:
          - 36
          - 1
          - 0
          - 5
          - 6319303acb34
      symbols:
      - PCI_HEADER_TYPE_NORMAL
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_NORMAL\t\t0\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 81
          - 81
          five:
          - 36
          - 1
          - 0
          - 5
          - 3a9bf7b829a5
      symbols:
      - PCI_HEADER_TYPE_BRIDGE
      kind: definition
      original: "\t#define\t\tPCI_HEADER_TYPE_BRIDGE\t\t1\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 95
          - 95
          five:
          - 50
          - 1
          - 0
          - 6
          - 2e2ebbadd17a
      symbols:
      - PCI_BASE_ADDRESS_0
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_0\t\t\t\t0x10\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 96
          - 96
          five:
          - 67
          - 1
          - 0
          - 6
          - ca7b1d604367
      symbols:
      - PCI_BASE_ADDRESS_1
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_1\t\t\t\t0x14\t/* 32 bits [htype 0,1 only] */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 97
          - 97
          five:
          - 65
          - 1
          - 0
          - 6
          - d88d6522dde4
      symbols:
      - PCI_BASE_ADDRESS_2
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_2\t\t\t\t0x18\t/* 32 bits [htype 0 only] */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 98
          - 98
          five:
          - 50
          - 1
          - 0
          - 6
          - 63f61ed77789
      symbols:
      - PCI_BASE_ADDRESS_3
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_3\t\t\t\t0x1c\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 99
          - 99
          five:
          - 50
          - 1
          - 0
          - 6
          - d5320f272fb6
      symbols:
      - PCI_BASE_ADDRESS_4
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_4\t\t\t\t0x20\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 100
          - 100
          five:
          - 50
          - 1
          - 0
          - 6
          - 87904636acee
      symbols:
      - PCI_BASE_ADDRESS_5
      kind: definition
      original: "\t#define PCI_BASE_ADDRESS_5\t\t\t\t0x24\t/* 32 bits */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 704
          - 704
          five:
          - 55
          - 1
          - 0
          - 3
          - efa5b88867b2
      symbols:
      - PCI_EXT_CAP_ID
      kind: definition
      original: "\t#define PCI_EXT_CAP_ID(header)\t\t(header & 0x0000ffff)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 705
          - 705
          five:
          - 57
          - 1
          - 0
          - 3
          - 8cda69b75d62
      symbols:
      - PCI_EXT_CAP_VER
      kind: definition
      original: "\t#define PCI_EXT_CAP_VER(header)\t\t((header >> 16) & 0xf)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 706
          - 706
          five:
          - 59
          - 1
          - 0
          - 2
          - 68b5e0b14bcd
      symbols:
      - PCI_EXT_CAP_NEXT
      kind: definition
      original: "\t#define PCI_EXT_CAP_NEXT(header)\t((header >> 20) & 0xffc)\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 728
          - 728
          five:
          - 55
          - 1
          - 0
          - 3
          - 9fa19e9f9b1c
      symbols:
      - PCI_EXT_CAP_ID_REBAR
      kind: definition
      original: "\t#define PCI_EXT_CAP_ID_REBAR\t0x15\t/* Resizable BAR */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1003
          - 1003
          five:
          - 52
          - 1
          - 0
          - 4
          - 364cba938e7c
      symbols:
      - PCI_REBAR_CAP
      kind: definition
      original: "\t#define PCI_REBAR_CAP\t\t4\t/* capability register */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1004
          - 1004
          five:
          - 69
          - 1
          - 0
          - 3
          - 907ccc232c9c
      symbols:
      - PCI_REBAR_CAP_SIZES
      kind: definition
      original: "\t#define  PCI_REBAR_CAP_SIZES\t\t0x00FFFFF0  /* supported BAR sizes */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1005
          - 1005
          five:
          - 50
          - 1
          - 0
          - 4
          - 0ccb43d156a8
      symbols:
      - PCI_REBAR_CTRL
      kind: definition
      original: "\t#define PCI_REBAR_CTRL\t\t8\t/* control register */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1006
          - 1006
          five:
          - 62
          - 1
          - 0
          - 3
          - d4c97c579f58
      symbols:
      - PCI_REBAR_CTRL_BAR_IDX
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_IDX\t\t0x00000007  /* BAR index */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1007
          - 1007
          five:
          - 73
          - 1
          - 0
          - 2
          - c454fc86c591
      symbols:
      - PCI_REBAR_CTRL_NBAR_MASK
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_NBAR_MASK\t0x000000E0  /* # of resizable BARs */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1008
          - 1008
          five:
          - 68
          - 1
          - 0
          - 3
          - c8962ae1b7b1
      symbols:
      - PCI_REBAR_CTRL_NBAR_SHIFT
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_NBAR_SHIFT\t5\t    /* shift for # of BARs */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1009
          - 1009
          five:
          - 61
          - 1
          - 0
          - 2
          - ca28e6bd4262
      symbols:
      - PCI_REBAR_CTRL_BAR_SIZE
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_SIZE\t0x00001F00  /* BAR size */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
    - source:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
        window:
          lines:
          - 1010
          - 1010
          five:
          - 66
          - 1
          - 0
          - 3
          - 17ce9c498d93
      symbols:
      - PCI_REBAR_CTRL_BAR_SHIFT
      kind: definition
      original: "\t#define  PCI_REBAR_CTRL_BAR_SHIFT\t8\t    /* shift for BAR size */\n"
      kind_actual: 宏定义
      direct_usage: 记录整词命中类别及固定字；配置读调用用来限定 PCI_HEADER_TYPE 的真实词义。
source_quote_index:
  Q01:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 704
        - 704
        five:
        - 55
        - 1
        - 0
        - 3
        - efa5b88867b2
    kind: MACRO_DEFINITION
    symbol: PCI_EXT_CAP_ID
    body_support: []
    actual_T_line:
      lines:
      - 5950
      - 5950
      five:
      - 138
      - 1
      - 0
      - 0
      - 96db14c6e4f9
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E01:
          definition_key: /edge_definitions/E01
          definition_line: &id002
            lines:
            - 1153
            - 1153
            five:
            - 216
            - 1
            - 0
            - 0
            - 179f2c4a9bda
          consumed:
            C01:
              line: &id003
                lines:
                - 1167
                - 1167
                five:
                - 1766
                - 1
                - 0
                - 0
                - 63cd5b4199e4
              key: /cells/C01/E01
              mode: 边本身的常量或计算
            C02:
              line: &id004
                lines:
                - 1180
                - 1180
                five:
                - 1766
                - 1
                - 0
                - 0
                - 8824ba716fdd
              key: /cells/C02/E01
              mode: 边本身的常量或计算
            C03:
              line: &id005
                lines:
                - 1193
                - 1193
                five:
                - 1766
                - 1
                - 0
                - 0
                - 717205c052cd
              key: /cells/C03/E01
              mode: 边本身的常量或计算
            C04:
              line: &id006
                lines:
                - 1206
                - 1206
                five:
                - 1766
                - 1
                - 0
                - 0
                - 434d86db2a33
              key: /cells/C04/E01
              mode: 边本身的常量或计算
            C05:
              line: &id007
                lines:
                - 1219
                - 1219
                five:
                - 1766
                - 1
                - 0
                - 0
                - 54687c2a2987
              key: /cells/C05/E01
              mode: 边本身的常量或计算
            C06:
              line: &id008
                lines:
                - 1232
                - 1232
                five:
                - 1766
                - 1
                - 0
                - 0
                - adbf94ab93e1
              key: /cells/C06/E01
              mode: 边本身的常量或计算
            C07:
              line: &id009
                lines:
                - 1245
                - 1245
                five:
                - 1766
                - 1
                - 0
                - 0
                - 13c4e11d55de
              key: /cells/C07/E01
              mode: 边本身的常量或计算
            C08:
              line: &id010
                lines:
                - 1258
                - 1258
                five:
                - 1766
                - 1
                - 0
                - 0
                - 94aa26284353
              key: /cells/C08/E01
              mode: 边本身的常量或计算
            C09:
              line: &id011
                lines:
                - 1271
                - 1271
                five:
                - 1766
                - 1
                - 0
                - 0
                - b1871d1112f8
              key: /cells/C09/E01
              mode: 边本身的常量或计算
            C10:
              line: &id012
                lines:
                - 1284
                - 1284
                five:
                - 1766
                - 1
                - 0
                - 0
                - 8972133db017
              key: /cells/C10/E01
              mode: 边本身的常量或计算
            C11:
              line: &id013
                lines:
                - 1297
                - 1297
                five:
                - 1766
                - 1
                - 0
                - 0
                - 74b9d5412daa
              key: /cells/C11/E01
              mode: 边本身的常量或计算
            C12:
              line: &id014
                lines:
                - 1310
                - 1310
                five:
                - 1764
                - 1
                - 0
                - 0
                - 56dca4c72cab
              key: /cells/C12/E01
              mode: 边本身的常量或计算
            C14:
              line: &id015
                lines:
                - 1336
                - 1336
                five:
                - 1766
                - 1
                - 0
                - 0
                - 7c2d0b8b9a34
              key: /cells/C14/E01
              mode: 边本身的常量或计算
            C15:
              line: &id016
                lines:
                - 1349
                - 1349
                five:
                - 1766
                - 1
                - 0
                - 0
                - 3f407caf507f
              key: /cells/C15/E01
              mode: 边本身的常量或计算
            C16:
              line: &id017
                lines:
                - 1362
                - 1362
                five:
                - 1766
                - 1
                - 0
                - 0
                - b248a02f6b57
              key: /cells/C16/E01
              mode: 边本身的常量或计算
            C17:
              line: &id018
                lines:
                - 1375
                - 1375
                five:
                - 1766
                - 1
                - 0
                - 0
                - db482054048a
              key: /cells/C17/E01
              mode: 边本身的常量或计算
            C18:
              line: &id019
                lines:
                - 1388
                - 1388
                five:
                - 1766
                - 1
                - 0
                - 0
                - a1a1661b6ca1
              key: /cells/C18/E01
              mode: 边本身的常量或计算
          unused:
            C13: H.present
      B:
        E01:
          definition_key: E01/definition
          definition_line: &id020
            lines:
            - 1155
            - 1155
            five:
            - 280
            - 1
            - 0
            - 0
            - 0e8580a26288
          consumed:
            C01:
              line: &id021
                lines:
                - 1156
                - 1156
                five:
                - 2031
                - 1
                - 0
                - 0
                - 5d03fa6459a4
              key: E01/case_C01
              mode: 边本身的常量或计算
            C02:
              line: &id022
                lines:
                - 1157
                - 1157
                five:
                - 2031
                - 1
                - 0
                - 0
                - 07bc0dbc72a4
              key: E01/case_C02
              mode: 边本身的常量或计算
            C03:
              line: &id023
                lines:
                - 1158
                - 1158
                five:
                - 2031
                - 1
                - 0
                - 0
                - 2cd24ee2cd25
              key: E01/case_C03
              mode: 边本身的常量或计算
            C04:
              line: &id024
                lines:
                - 1159
                - 1159
                five:
                - 2031
                - 1
                - 0
                - 0
                - e771d8bdf040
              key: E01/case_C04
              mode: 边本身的常量或计算
            C05:
              line: &id025
                lines:
                - 1160
                - 1160
                five:
                - 2031
                - 1
                - 0
                - 0
                - 3cb86ffc41c8
              key: E01/case_C05
              mode: 边本身的常量或计算
            C06:
              line: &id026
                lines:
                - 1161
                - 1161
                five:
                - 2031
                - 1
                - 0
                - 0
                - f8e599caf877
              key: E01/case_C06
              mode: 边本身的常量或计算
            C07:
              line: &id027
                lines:
                - 1162
                - 1162
                five:
                - 2031
                - 1
                - 0
                - 0
                - c2d863871d5c
              key: E01/case_C07
              mode: 边本身的常量或计算
            C08:
              line: &id028
                lines:
                - 1163
                - 1163
                five:
                - 2031
                - 1
                - 0
                - 0
                - a1e524d68ebc
              key: E01/case_C08
              mode: 边本身的常量或计算
            C09:
              line: &id029
                lines:
                - 1164
                - 1164
                five:
                - 2031
                - 1
                - 0
                - 0
                - 97dc92888cd2
              key: E01/case_C09
              mode: 边本身的常量或计算
            C10:
              line: &id030
                lines:
                - 1165
                - 1165
                five:
                - 2031
                - 1
                - 0
                - 0
                - 08c559c7c99b
              key: E01/case_C10
              mode: 边本身的常量或计算
            C11:
              line: &id031
                lines:
                - 1166
                - 1166
                five:
                - 2031
                - 1
                - 0
                - 0
                - b52930ad34e6
              key: E01/case_C11
              mode: 边本身的常量或计算
            C12:
              line: &id032
                lines:
                - 1167
                - 1167
                five:
                - 2029
                - 1
                - 0
                - 0
                - 7c9090269234
              key: E01/case_C12
              mode: 边本身的常量或计算
            C14:
              line: &id033
                lines:
                - 1169
                - 1169
                five:
                - 2031
                - 1
                - 0
                - 0
                - ef49e5cc3cb0
              key: E01/case_C14
              mode: 边本身的常量或计算
            C15:
              line: &id034
                lines:
                - 1170
                - 1170
                five:
                - 2031
                - 1
                - 0
                - 0
                - 5fe4f2c353ed
              key: E01/case_C15
              mode: 边本身的常量或计算
            C16:
              line: &id035
                lines:
                - 1171
                - 1171
                five:
                - 2031
                - 1
                - 0
                - 0
                - a4e49476a685
              key: E01/case_C16
              mode: 边本身的常量或计算
            C17:
              line: &id036
                lines:
                - 1172
                - 1172
                five:
                - 2031
                - 1
                - 0
                - 0
                - 9a8feb8cf483
              key: E01/case_C17
              mode: 边本身的常量或计算
            C18:
              line: &id037
                lines:
                - 1173
                - 1173
                five:
                - 2032
                - 1
                - 0
                - 0
                - 294f058f2a2e
              key: E01/case_C18
              mode: 边本身的常量或计算
          unused:
            C13: H.present
    E_physical:
      heading: 33221
      tag: 33223
      fence:
      - 33225
      - 33225
      use: 33228
  Q02:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 705
        - 705
        five:
        - 57
        - 1
        - 0
        - 3
        - 8cda69b75d62
    kind: MACRO_DEFINITION
    symbol: PCI_EXT_CAP_VER
    body_support: []
    actual_T_line:
      lines:
      - 5951
      - 5951
      five:
      - 146
      - 1
      - 0
      - 0
      - 8cc5a50e998e
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E01:
          definition_key: /edge_definitions/E01
          definition_line: *id002
          consumed:
            C01:
              line: *id003
              key: /cells/C01/E01
              mode: 边本身的常量或计算
            C02:
              line: *id004
              key: /cells/C02/E01
              mode: 边本身的常量或计算
            C03:
              line: *id005
              key: /cells/C03/E01
              mode: 边本身的常量或计算
            C04:
              line: *id006
              key: /cells/C04/E01
              mode: 边本身的常量或计算
            C05:
              line: *id007
              key: /cells/C05/E01
              mode: 边本身的常量或计算
            C06:
              line: *id008
              key: /cells/C06/E01
              mode: 边本身的常量或计算
            C07:
              line: *id009
              key: /cells/C07/E01
              mode: 边本身的常量或计算
            C08:
              line: *id010
              key: /cells/C08/E01
              mode: 边本身的常量或计算
            C09:
              line: *id011
              key: /cells/C09/E01
              mode: 边本身的常量或计算
            C10:
              line: *id012
              key: /cells/C10/E01
              mode: 边本身的常量或计算
            C11:
              line: *id013
              key: /cells/C11/E01
              mode: 边本身的常量或计算
            C12:
              line: *id014
              key: /cells/C12/E01
              mode: 边本身的常量或计算
            C14:
              line: *id015
              key: /cells/C14/E01
              mode: 边本身的常量或计算
            C15:
              line: *id016
              key: /cells/C15/E01
              mode: 边本身的常量或计算
            C16:
              line: *id017
              key: /cells/C16/E01
              mode: 边本身的常量或计算
            C17:
              line: *id018
              key: /cells/C17/E01
              mode: 边本身的常量或计算
            C18:
              line: *id019
              key: /cells/C18/E01
              mode: 边本身的常量或计算
          unused:
            C13: H.present
      B:
        E01:
          definition_key: E01/definition
          definition_line: *id020
          consumed:
            C01:
              line: *id021
              key: E01/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id022
              key: E01/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id023
              key: E01/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id024
              key: E01/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id025
              key: E01/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id026
              key: E01/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id027
              key: E01/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id028
              key: E01/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id029
              key: E01/case_C09
              mode: 边本身的常量或计算
            C10:
              line: *id030
              key: E01/case_C10
              mode: 边本身的常量或计算
            C11:
              line: *id031
              key: E01/case_C11
              mode: 边本身的常量或计算
            C12:
              line: *id032
              key: E01/case_C12
              mode: 边本身的常量或计算
            C14:
              line: *id033
              key: E01/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id034
              key: E01/case_C15
              mode: 边本身的常量或计算
            C16:
              line: *id035
              key: E01/case_C16
              mode: 边本身的常量或计算
            C17:
              line: *id036
              key: E01/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id037
              key: E01/case_C18
              mode: 边本身的常量或计算
          unused:
            C13: H.present
    E_physical:
      heading: 33230
      tag: 33232
      fence:
      - 33234
      - 33234
      use: 33237
  Q03:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 706
        - 706
        five:
        - 59
        - 1
        - 0
        - 2
        - 68b5e0b14bcd
    kind: MACRO_DEFINITION
    symbol: PCI_EXT_CAP_NEXT
    body_support: []
    actual_T_line:
      lines:
      - 5952
      - 5952
      five:
      - 163
      - 1
      - 0
      - 0
      - f63432f9d243
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E01:
          definition_key: /edge_definitions/E01
          definition_line: *id002
          consumed:
            C01:
              line: *id003
              key: /cells/C01/E01
              mode: 边本身的常量或计算
            C02:
              line: *id004
              key: /cells/C02/E01
              mode: 边本身的常量或计算
            C03:
              line: *id005
              key: /cells/C03/E01
              mode: 边本身的常量或计算
            C04:
              line: *id006
              key: /cells/C04/E01
              mode: 边本身的常量或计算
            C05:
              line: *id007
              key: /cells/C05/E01
              mode: 边本身的常量或计算
            C06:
              line: *id008
              key: /cells/C06/E01
              mode: 边本身的常量或计算
            C07:
              line: *id009
              key: /cells/C07/E01
              mode: 边本身的常量或计算
            C08:
              line: *id010
              key: /cells/C08/E01
              mode: 边本身的常量或计算
            C09:
              line: *id011
              key: /cells/C09/E01
              mode: 边本身的常量或计算
            C10:
              line: *id012
              key: /cells/C10/E01
              mode: 边本身的常量或计算
            C11:
              line: *id013
              key: /cells/C11/E01
              mode: 边本身的常量或计算
            C12:
              line: *id014
              key: /cells/C12/E01
              mode: 边本身的常量或计算
            C14:
              line: *id015
              key: /cells/C14/E01
              mode: 边本身的常量或计算
            C15:
              line: *id016
              key: /cells/C15/E01
              mode: 边本身的常量或计算
            C16:
              line: *id017
              key: /cells/C16/E01
              mode: 边本身的常量或计算
            C17:
              line: *id018
              key: /cells/C17/E01
              mode: 边本身的常量或计算
            C18:
              line: *id019
              key: /cells/C18/E01
              mode: 边本身的常量或计算
          unused:
            C13: H.present
      B:
        E01:
          definition_key: E01/definition
          definition_line: *id020
          consumed:
            C01:
              line: *id021
              key: E01/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id022
              key: E01/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id023
              key: E01/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id024
              key: E01/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id025
              key: E01/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id026
              key: E01/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id027
              key: E01/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id028
              key: E01/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id029
              key: E01/case_C09
              mode: 边本身的常量或计算
            C10:
              line: *id030
              key: E01/case_C10
              mode: 边本身的常量或计算
            C11:
              line: *id031
              key: E01/case_C11
              mode: 边本身的常量或计算
            C12:
              line: *id032
              key: E01/case_C12
              mode: 边本身的常量或计算
            C14:
              line: *id033
              key: E01/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id034
              key: E01/case_C15
              mode: 边本身的常量或计算
            C16:
              line: *id035
              key: E01/case_C16
              mode: 边本身的常量或计算
            C17:
              line: *id036
              key: E01/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id037
              key: E01/case_C18
              mode: 边本身的常量或计算
          unused:
            C13: H.present
    E_physical:
      heading: 33239
      tag: 33241
      fence:
      - 33243
      - 33243
      use: 33246
  Q04:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 728
        - 728
        five:
        - 55
        - 1
        - 0
        - 3
        - 9fa19e9f9b1c
    kind: MACRO_DEFINITION
    symbol: PCI_EXT_CAP_ID_REBAR
    body_support: []
    actual_T_line:
      lines:
      - 5953
      - 5953
      five:
      - 182
      - 1
      - 0
      - 0
      - e377d5fb40ef
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E02:
          definition_key: /edge_definitions/E02
          definition_line:
            lines:
            - 1154
            - 1154
            five:
            - 155
            - 1
            - 0
            - 0
            - 9331e490a1e3
          consumed:
            C01:
              line:
                lines:
                - 1168
                - 1168
                five:
                - 926
                - 1
                - 0
                - 0
                - c02e4bd4ab90
              key: /cells/C01/E02
              mode: 边本身的常量或计算
            C02:
              line:
                lines:
                - 1181
                - 1181
                five:
                - 926
                - 1
                - 0
                - 0
                - 7fb4260340a4
              key: /cells/C02/E02
              mode: 边本身的常量或计算
            C03:
              line:
                lines:
                - 1194
                - 1194
                five:
                - 926
                - 1
                - 0
                - 0
                - 423a3b9111cf
              key: /cells/C03/E02
              mode: 边本身的常量或计算
            C04:
              line:
                lines:
                - 1207
                - 1207
                five:
                - 926
                - 1
                - 0
                - 0
                - 5cd044584a16
              key: /cells/C04/E02
              mode: 边本身的常量或计算
            C05:
              line:
                lines:
                - 1220
                - 1220
                five:
                - 926
                - 1
                - 0
                - 0
                - a98d03c6e49e
              key: /cells/C05/E02
              mode: 边本身的常量或计算
            C06:
              line:
                lines:
                - 1233
                - 1233
                five:
                - 926
                - 1
                - 0
                - 0
                - fe48b1133c20
              key: /cells/C06/E02
              mode: 边本身的常量或计算
            C07:
              line:
                lines:
                - 1246
                - 1246
                five:
                - 926
                - 1
                - 0
                - 0
                - 04eb640c15ad
              key: /cells/C07/E02
              mode: 边本身的常量或计算
            C08:
              line:
                lines:
                - 1259
                - 1259
                five:
                - 926
                - 1
                - 0
                - 0
                - 315cf2d02989
              key: /cells/C08/E02
              mode: 边本身的常量或计算
            C09:
              line:
                lines:
                - 1272
                - 1272
                five:
                - 926
                - 1
                - 0
                - 0
                - ba954ad12c5b
              key: /cells/C09/E02
              mode: 边本身的常量或计算
            C10:
              line:
                lines:
                - 1285
                - 1285
                five:
                - 926
                - 1
                - 0
                - 0
                - 3b0d01786819
              key: /cells/C10/E02
              mode: 边本身的常量或计算
            C11:
              line:
                lines:
                - 1298
                - 1298
                five:
                - 926
                - 1
                - 0
                - 0
                - c76e80a7fd4c
              key: /cells/C11/E02
              mode: 边本身的常量或计算
            C14:
              line:
                lines:
                - 1337
                - 1337
                five:
                - 926
                - 1
                - 0
                - 0
                - c761044e24dd
              key: /cells/C14/E02
              mode: 边本身的常量或计算
            C15:
              line:
                lines:
                - 1350
                - 1350
                five:
                - 926
                - 1
                - 0
                - 0
                - b2ae7bcf0150
              key: /cells/C15/E02
              mode: 边本身的常量或计算
            C16:
              line:
                lines:
                - 1363
                - 1363
                five:
                - 926
                - 1
                - 0
                - 0
                - 97a2aa13fdbb
              key: /cells/C16/E02
              mode: 边本身的常量或计算
            C17:
              line:
                lines:
                - 1376
                - 1376
                five:
                - 926
                - 1
                - 0
                - 0
                - 6db7b7d5d305
              key: /cells/C17/E02
              mode: 边本身的常量或计算
            C18:
              line:
                lines:
                - 1389
                - 1389
                five:
                - 926
                - 1
                - 0
                - 0
                - 503f3e1a566e
              key: /cells/C18/E02
              mode: 边本身的常量或计算
          unused:
            C12: id=REBAR
            C13: E01
      B:
        E02:
          definition_key: E02/definition
          definition_line:
            lines:
            - 1174
            - 1174
            five:
            - 214
            - 1
            - 0
            - 0
            - cff973b7dc87
          consumed:
            C01:
              line:
                lines:
                - 1175
                - 1175
                five:
                - 1115
                - 1
                - 0
                - 0
                - 7f14485c6912
              key: E02/case_C01
              mode: 边本身的常量或计算
            C02:
              line:
                lines:
                - 1176
                - 1176
                five:
                - 1115
                - 1
                - 0
                - 0
                - c9a972dd331e
              key: E02/case_C02
              mode: 边本身的常量或计算
            C03:
              line:
                lines:
                - 1177
                - 1177
                five:
                - 1115
                - 1
                - 0
                - 0
                - 7114c95e810b
              key: E02/case_C03
              mode: 边本身的常量或计算
            C04:
              line:
                lines:
                - 1178
                - 1178
                five:
                - 1115
                - 1
                - 0
                - 0
                - b4e3bbc884f8
              key: E02/case_C04
              mode: 边本身的常量或计算
            C05:
              line:
                lines:
                - 1179
                - 1179
                five:
                - 1115
                - 1
                - 0
                - 0
                - ced725e0f6d5
              key: E02/case_C05
              mode: 边本身的常量或计算
            C06:
              line:
                lines:
                - 1180
                - 1180
                five:
                - 1115
                - 1
                - 0
                - 0
                - fb3839221b9f
              key: E02/case_C06
              mode: 边本身的常量或计算
            C07:
              line:
                lines:
                - 1181
                - 1181
                five:
                - 1115
                - 1
                - 0
                - 0
                - 36b57e1e163b
              key: E02/case_C07
              mode: 边本身的常量或计算
            C08:
              line:
                lines:
                - 1182
                - 1182
                five:
                - 1115
                - 1
                - 0
                - 0
                - 07e21514e7c4
              key: E02/case_C08
              mode: 边本身的常量或计算
            C09:
              line:
                lines:
                - 1183
                - 1183
                five:
                - 1115
                - 1
                - 0
                - 0
                - 04199ba6897c
              key: E02/case_C09
              mode: 边本身的常量或计算
            C10:
              line:
                lines:
                - 1184
                - 1184
                five:
                - 1115
                - 1
                - 0
                - 0
                - 5e33159f619e
              key: E02/case_C10
              mode: 边本身的常量或计算
            C11:
              line:
                lines:
                - 1185
                - 1185
                five:
                - 1115
                - 1
                - 0
                - 0
                - f84d9b0b687a
              key: E02/case_C11
              mode: 边本身的常量或计算
            C14:
              line:
                lines:
                - 1188
                - 1188
                five:
                - 1115
                - 1
                - 0
                - 0
                - 122d7910d48e
              key: E02/case_C14
              mode: 边本身的常量或计算
            C15:
              line:
                lines:
                - 1189
                - 1189
                five:
                - 1115
                - 1
                - 0
                - 0
                - 7f43db10a850
              key: E02/case_C15
              mode: 边本身的常量或计算
            C16:
              line:
                lines:
                - 1190
                - 1190
                five:
                - 1115
                - 1
                - 0
                - 0
                - 39be5dc3ddf1
              key: E02/case_C16
              mode: 边本身的常量或计算
            C17:
              line:
                lines:
                - 1191
                - 1191
                five:
                - 1115
                - 1
                - 0
                - 0
                - 8615c223a043
              key: E02/case_C17
              mode: 边本身的常量或计算
            C18:
              line:
                lines:
                - 1192
                - 1192
                five:
                - 1116
                - 1
                - 0
                - 0
                - ef9c14de9675
              key: E02/case_C18
              mode: 边本身的常量或计算
          unused:
            C12: id=REBAR
            C13: E01
    E_physical:
      heading: 33248
      tag: 33250
      fence:
      - 33252
      - 33252
      use: 33255
  Q05:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1003
        - 1003
        five:
        - 52
        - 1
        - 0
        - 4
        - 364cba938e7c
    kind: MACRO_DEFINITION
    symbol: PCI_REBAR_CAP
    body_support: []
    actual_T_line:
      lines:
      - 5954
      - 5954
      five:
      - 137
      - 1
      - 0
      - 0
      - 19053f033035
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E03:
          definition_key: /edge_definitions/E03
          definition_line: &id038
            lines:
            - 1155
            - 1155
            five:
            - 218
            - 1
            - 0
            - 0
            - f0caf5daf1ae
          consumed:
            C01:
              line: &id039
                lines:
                - 1169
                - 1169
                five:
                - 1966
                - 1
                - 0
                - 0
                - 73c364ffb9c6
              key: /cells/C01/E03
              mode: 边本身的常量或计算
            C02:
              line: &id040
                lines:
                - 1182
                - 1182
                five:
                - 1948
                - 1
                - 0
                - 0
                - 9706dce17557
              key: /cells/C02/E03
              mode: 边本身的常量或计算
            C03:
              line: &id041
                lines:
                - 1195
                - 1195
                five:
                - 1980
                - 1
                - 0
                - 0
                - 3388b547e273
              key: /cells/C03/E03
              mode: 边本身的常量或计算
            C04:
              line: &id042
                lines:
                - 1208
                - 1208
                five:
                - 2072
                - 1
                - 0
                - 0
                - 0987d92d9260
              key: /cells/C04/E03
              mode: 边本身的常量或计算
            C05:
              line: &id043
                lines:
                - 1221
                - 1221
                five:
                - 1966
                - 1
                - 0
                - 0
                - 640dc4dc40ed
              key: /cells/C05/E03
              mode: 边本身的常量或计算
            C06:
              line: &id044
                lines:
                - 1234
                - 1234
                five:
                - 1952
                - 1
                - 0
                - 0
                - 9aedba1dacc8
              key: /cells/C06/E03
              mode: 边本身的常量或计算
            C07:
              line: &id045
                lines:
                - 1247
                - 1247
                five:
                - 1966
                - 1
                - 0
                - 0
                - 05fac4a08b1b
              key: /cells/C07/E03
              mode: 边本身的常量或计算
            C08:
              line: &id046
                lines:
                - 1260
                - 1260
                five:
                - 1966
                - 1
                - 0
                - 0
                - c3a7fd6bc53a
              key: /cells/C08/E03
              mode: 边本身的常量或计算
            C09:
              line: &id047
                lines:
                - 1273
                - 1273
                five:
                - 1966
                - 1
                - 0
                - 0
                - 9b8e3924736a
              key: /cells/C09/E03
              mode: 边本身的常量或计算
            C10:
              line: &id048
                lines:
                - 1286
                - 1286
                five:
                - 1966
                - 1
                - 0
                - 0
                - 332891d0db1a
              key: /cells/C10/E03
              mode: 边本身的常量或计算
            C14:
              line: &id049
                lines:
                - 1338
                - 1338
                five:
                - 1966
                - 1
                - 0
                - 0
                - 9c8a5f8bf978
              key: /cells/C14/E03
              mode: 边本身的常量或计算
            C16:
              line: &id050
                lines:
                - 1364
                - 1364
                five:
                - 1966
                - 1
                - 0
                - 0
                - 860e5210c629
              key: /cells/C16/E03
              mode: 边本身的常量或计算
            C17:
              line: &id051
                lines:
                - 1377
                - 1377
                five:
                - 1966
                - 1
                - 0
                - 0
                - 7f1f17a71932
              key: /cells/C17/E03
              mode: 边本身的常量或计算
            C18:
              line: &id052
                lines:
                - 1390
                - 1390
                five:
                - 2072
                - 1
                - 0
                - 0
                - 0dd139dd32c0
              key: /cells/C18/E03
              mode: 边本身的常量或计算
          unused:
            C11: C.width
            C12: E02
            C13: E02
            C15: C.present
      B:
        E03:
          definition_key: E03/definition
          definition_line: &id053
            lines:
            - 1193
            - 1193
            five:
            - 286
            - 1
            - 0
            - 0
            - b28d5699255c
          consumed:
            C01:
              line: &id054
                lines:
                - 1194
                - 1194
                five:
                - 2275
                - 1
                - 0
                - 0
                - 75a757cb6d98
              key: E03/case_C01
              mode: 边本身的常量或计算
            C02:
              line: &id055
                lines:
                - 1195
                - 1195
                five:
                - 2257
                - 1
                - 0
                - 0
                - 96c98713a3df
              key: E03/case_C02
              mode: 边本身的常量或计算
            C03:
              line: &id056
                lines:
                - 1196
                - 1196
                five:
                - 2289
                - 1
                - 0
                - 0
                - ec9977a68c26
              key: E03/case_C03
              mode: 边本身的常量或计算
            C04:
              line: &id057
                lines:
                - 1197
                - 1197
                five:
                - 2381
                - 1
                - 0
                - 0
                - cdc60e157118
              key: E03/case_C04
              mode: 边本身的常量或计算
            C05:
              line: &id058
                lines:
                - 1198
                - 1198
                five:
                - 2275
                - 1
                - 0
                - 0
                - 91cb0c80f352
              key: E03/case_C05
              mode: 边本身的常量或计算
            C06:
              line: &id059
                lines:
                - 1199
                - 1199
                five:
                - 2261
                - 1
                - 0
                - 0
                - e719879da400
              key: E03/case_C06
              mode: 边本身的常量或计算
            C07:
              line: &id060
                lines:
                - 1200
                - 1200
                five:
                - 2275
                - 1
                - 0
                - 0
                - 072b8b9fe787
              key: E03/case_C07
              mode: 边本身的常量或计算
            C08:
              line: &id061
                lines:
                - 1201
                - 1201
                five:
                - 2275
                - 1
                - 0
                - 0
                - 711cebe2be3b
              key: E03/case_C08
              mode: 边本身的常量或计算
            C09:
              line: &id062
                lines:
                - 1202
                - 1202
                five:
                - 2275
                - 1
                - 0
                - 0
                - 1e201a0b511d
              key: E03/case_C09
              mode: 边本身的常量或计算
            C10:
              line: &id063
                lines:
                - 1203
                - 1203
                five:
                - 2275
                - 1
                - 0
                - 0
                - a6ce197a4da7
              key: E03/case_C10
              mode: 边本身的常量或计算
            C14:
              line: &id064
                lines:
                - 1207
                - 1207
                five:
                - 2275
                - 1
                - 0
                - 0
                - 4353fba7be8d
              key: E03/case_C14
              mode: 边本身的常量或计算
            C16:
              line: &id065
                lines:
                - 1209
                - 1209
                five:
                - 2275
                - 1
                - 0
                - 0
                - 72af2fe7d557
              key: E03/case_C16
              mode: 边本身的常量或计算
            C17:
              line: &id066
                lines:
                - 1210
                - 1210
                five:
                - 2275
                - 1
                - 0
                - 0
                - c5cde070ee2c
              key: E03/case_C17
              mode: 边本身的常量或计算
            C18:
              line: &id067
                lines:
                - 1211
                - 1211
                five:
                - 2382
                - 1
                - 0
                - 0
                - 90e56e8bc09e
              key: E03/case_C18
              mode: 边本身的常量或计算
          unused:
            C11: C.width
            C12: E02
            C13: E02
            C15: C.present
    E_physical:
      heading: 33257
      tag: 33259
      fence:
      - 33261
      - 33261
      use: 33264
  Q06:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1004
        - 1004
        five:
        - 69
        - 1
        - 0
        - 3
        - 907ccc232c9c
    kind: MACRO_DEFINITION
    symbol: PCI_REBAR_CAP_SIZES
    body_support: []
    actual_T_line:
      lines:
      - 5955
      - 5955
      five:
      - 187
      - 1
      - 0
      - 0
      - 623c6c058933
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E03:
          definition_key: /edge_definitions/E03
          definition_line: *id038
          consumed:
            C01:
              line: *id039
              key: /cells/C01/E03
              mode: 边本身的常量或计算
            C02:
              line: *id040
              key: /cells/C02/E03
              mode: 边本身的常量或计算
            C03:
              line: *id041
              key: /cells/C03/E03
              mode: 边本身的常量或计算
            C04:
              line: *id042
              key: /cells/C04/E03
              mode: 边本身的常量或计算
            C05:
              line: *id043
              key: /cells/C05/E03
              mode: 边本身的常量或计算
            C06:
              line: *id044
              key: /cells/C06/E03
              mode: 边本身的常量或计算
            C07:
              line: *id045
              key: /cells/C07/E03
              mode: 边本身的常量或计算
            C08:
              line: *id046
              key: /cells/C08/E03
              mode: 边本身的常量或计算
            C09:
              line: *id047
              key: /cells/C09/E03
              mode: 边本身的常量或计算
            C10:
              line: *id048
              key: /cells/C10/E03
              mode: 边本身的常量或计算
            C14:
              line: *id049
              key: /cells/C14/E03
              mode: 边本身的常量或计算
            C16:
              line: *id050
              key: /cells/C16/E03
              mode: 边本身的常量或计算
            C17:
              line: *id051
              key: /cells/C17/E03
              mode: 边本身的常量或计算
            C18:
              line: *id052
              key: /cells/C18/E03
              mode: 边本身的常量或计算
          unused:
            C11: C.width
            C12: E02
            C13: E02
            C15: C.present
        E06:
          definition_key: /edge_definitions/E06
          definition_line: &id096
            lines:
            - 1158
            - 1158
            five:
            - 218
            - 1
            - 0
            - 0
            - 6a46ce4b6d3f
          consumed:
            C01:
              line: &id097
                lines:
                - 1172
                - 1172
                five:
                - 968
                - 1
                - 0
                - 0
                - b1a75444f6dd
              key: /cells/C01/E06
              mode: 边本身的常量或计算
            C02:
              line: &id098
                lines:
                - 1185
                - 1185
                five:
                - 960
                - 1
                - 0
                - 0
                - 2b4d8a212381
              key: /cells/C02/E06
              mode: 边本身的常量或计算
            C03:
              line: &id099
                lines:
                - 1198
                - 1198
                five:
                - 972
                - 1
                - 0
                - 0
                - 9e6cf1a6d5e6
              key: /cells/C03/E06
              mode: 边本身的常量或计算
            C04:
              line: &id100
                lines:
                - 1211
                - 1211
                five:
                - 1086
                - 1
                - 0
                - 0
                - 82cdf679df53
              key: /cells/C04/E06
              mode: 边本身的常量或计算
            C05:
              line: &id101
                lines:
                - 1224
                - 1224
                five:
                - 968
                - 1
                - 0
                - 0
                - 7cd347002197
              key: /cells/C05/E06
              mode: 边本身的常量或计算
            C06:
              line: &id102
                lines:
                - 1237
                - 1237
                five:
                - 958
                - 1
                - 0
                - 0
                - 7b272748c177
              key: /cells/C06/E06
              mode: 边本身的常量或计算
            C07:
              line: &id103
                lines:
                - 1250
                - 1250
                five:
                - 968
                - 1
                - 0
                - 0
                - 0c39414f006d
              key: /cells/C07/E06
              mode: 边本身的常量或计算
            C08:
              line: &id104
                lines:
                - 1263
                - 1263
                five:
                - 968
                - 1
                - 0
                - 0
                - 735f864abcee
              key: /cells/C08/E06
              mode: 边本身的常量或计算
            C09:
              line: &id105
                lines:
                - 1276
                - 1276
                five:
                - 968
                - 1
                - 0
                - 0
                - 0543a5bf08e4
              key: /cells/C09/E06
              mode: 边本身的常量或计算
            C14:
              line: &id106
                lines:
                - 1341
                - 1341
                five:
                - 968
                - 1
                - 0
                - 0
                - 709893bcf118
              key: /cells/C14/E06
              mode: 边本身的常量或计算
            C17:
              line: &id107
                lines:
                - 1380
                - 1380
                five:
                - 968
                - 1
                - 0
                - 0
                - 23f24582d11e
              key: /cells/C17/E06
              mode: 边本身的常量或计算
            C18:
              line: &id108
                lines:
                - 1393
                - 1393
                five:
                - 1086
                - 1
                - 0
                - 0
                - 3e8299212341
              key: /cells/C18/E06
              mode: 边本身的常量或计算
          unused:
            C10: E04
            C11: E03
            C12: E03
            C13: E03
            C15: E03
            C16: E04
        E08:
          definition_key: /edge_definitions/E08
          definition_line: &id230
            lines:
            - 1160
            - 1160
            five:
            - 212
            - 1
            - 0
            - 0
            - 45bde0b3d4de
          consumed:
            C01:
              line: &id231
                lines:
                - 1174
                - 1174
                five:
                - 970
                - 1
                - 0
                - 0
                - 487a58d6c80d
              key: /cells/C01/E08
              mode: 边本身的常量或计算
            C02:
              line: &id232
                lines:
                - 1187
                - 1187
                five:
                - 950
                - 1
                - 0
                - 0
                - b70f3d9ca9f7
              key: /cells/C02/E08
              mode: 边本身的常量或计算
            C03:
              line: &id233
                lines:
                - 1200
                - 1200
                five:
                - 984
                - 1
                - 0
                - 0
                - 02d25cdaa377
              key: /cells/C03/E08
              mode: 边本身的常量或计算
            C04:
              line: &id234
                lines:
                - 1213
                - 1213
                five:
                - 1100
                - 1
                - 0
                - 0
                - 4199ca0ed218
              key: /cells/C04/E08
              mode: 边本身的常量或计算
            C05:
              line: &id235
                lines:
                - 1226
                - 1226
                five:
                - 976
                - 1
                - 0
                - 0
                - 6c9565f263f6
              key: /cells/C05/E08
              mode: 边本身的常量或计算
            C06:
              line: &id236
                lines:
                - 1239
                - 1239
                five:
                - 960
                - 1
                - 0
                - 0
                - 93cd09d2de81
              key: /cells/C06/E08
              mode: 边本身的常量或计算
            C07:
              line: &id237
                lines:
                - 1252
                - 1252
                five:
                - 970
                - 1
                - 0
                - 0
                - 0f1e57518098
              key: /cells/C07/E08
              mode: 边本身的常量或计算
            C08:
              line: &id238
                lines:
                - 1265
                - 1265
                five:
                - 970
                - 1
                - 0
                - 0
                - 95f3c0b9ebbb
              key: /cells/C08/E08
              mode: 边本身的常量或计算
            C09:
              line: &id239
                lines:
                - 1278
                - 1278
                five:
                - 970
                - 1
                - 0
                - 0
                - 85f4146fb3bf
              key: /cells/C09/E08
              mode: 边本身的常量或计算
            C10:
              line: &id240
                lines:
                - 1291
                - 1291
                five:
                - 970
                - 1
                - 0
                - 0
                - 793e056608c4
              key: /cells/C10/E08
              mode: 边本身的常量或计算
            C16:
              line: &id241
                lines:
                - 1369
                - 1369
                five:
                - 970
                - 1
                - 0
                - 0
                - c534666ae03b
              key: /cells/C16/E08
              mode: 边本身的常量或计算
            C17:
              line: &id242
                lines:
                - 1382
                - 1382
                five:
                - 970
                - 1
                - 0
                - 0
                - 1577ff0486b6
              key: /cells/C17/E08
              mode: 边本身的常量或计算
          unused:
            C11: E03
            C12: E03
            C13: E03
            C14: E07
            C15: E03
            C18: E07
      B:
        E03:
          definition_key: E03/definition
          definition_line: *id053
          consumed:
            C01:
              line: *id054
              key: E03/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id055
              key: E03/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id056
              key: E03/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id057
              key: E03/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id058
              key: E03/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id059
              key: E03/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id060
              key: E03/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id061
              key: E03/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id062
              key: E03/case_C09
              mode: 边本身的常量或计算
            C10:
              line: *id063
              key: E03/case_C10
              mode: 边本身的常量或计算
            C14:
              line: *id064
              key: E03/case_C14
              mode: 边本身的常量或计算
            C16:
              line: *id065
              key: E03/case_C16
              mode: 边本身的常量或计算
            C17:
              line: *id066
              key: E03/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id067
              key: E03/case_C18
              mode: 边本身的常量或计算
          unused:
            C11: C.width
            C12: E02
            C13: E02
            C15: C.present
        E06:
          definition_key: E06/definition
          definition_line: &id109
            lines:
            - 1250
            - 1250
            five:
            - 298
            - 1
            - 0
            - 0
            - 7b8f33f50ebe
          consumed:
            C01:
              line: &id110
                lines:
                - 1251
                - 1251
                five:
                - 1149
                - 1
                - 0
                - 0
                - 390274404dca
              key: E06/case_C01
              mode: 边本身的常量或计算
            C02:
              line: &id111
                lines:
                - 1252
                - 1252
                five:
                - 1141
                - 1
                - 0
                - 0
                - b2edd7fcd2f1
              key: E06/case_C02
              mode: 边本身的常量或计算
            C03:
              line: &id112
                lines:
                - 1253
                - 1253
                five:
                - 1153
                - 1
                - 0
                - 0
                - e9d1926a218a
              key: E06/case_C03
              mode: 边本身的常量或计算
            C04:
              line: &id113
                lines:
                - 1254
                - 1254
                five:
                - 1267
                - 1
                - 0
                - 0
                - 5e83ce25bb42
              key: E06/case_C04
              mode: 边本身的常量或计算
            C05:
              line: &id114
                lines:
                - 1255
                - 1255
                five:
                - 1149
                - 1
                - 0
                - 0
                - fbbaddc0539b
              key: E06/case_C05
              mode: 边本身的常量或计算
            C06:
              line: &id115
                lines:
                - 1256
                - 1256
                five:
                - 1139
                - 1
                - 0
                - 0
                - 73fb87f06e41
              key: E06/case_C06
              mode: 边本身的常量或计算
            C07:
              line: &id116
                lines:
                - 1257
                - 1257
                five:
                - 1149
                - 1
                - 0
                - 0
                - fe98d8926f9c
              key: E06/case_C07
              mode: 边本身的常量或计算
            C08:
              line: &id117
                lines:
                - 1258
                - 1258
                five:
                - 1149
                - 1
                - 0
                - 0
                - 1a911a3eb265
              key: E06/case_C08
              mode: 边本身的常量或计算
            C09:
              line: &id118
                lines:
                - 1259
                - 1259
                five:
                - 1149
                - 1
                - 0
                - 0
                - 7362647e9d6e
              key: E06/case_C09
              mode: 边本身的常量或计算
            C14:
              line: &id119
                lines:
                - 1264
                - 1264
                five:
                - 1149
                - 1
                - 0
                - 0
                - bc91937dd347
              key: E06/case_C14
              mode: 边本身的常量或计算
            C17:
              line: &id120
                lines:
                - 1267
                - 1267
                five:
                - 1149
                - 1
                - 0
                - 0
                - fc9f7150cdc2
              key: E06/case_C17
              mode: 边本身的常量或计算
            C18:
              line: &id121
                lines:
                - 1268
                - 1268
                five:
                - 1268
                - 1
                - 0
                - 0
                - fb1df13bc529
              key: E06/case_C18
              mode: 边本身的常量或计算
          unused:
            C10: E04
            C11: E03
            C12: E03
            C13: E03
            C15: E03
            C16: E04
        E08:
          definition_key: E08/definition
          definition_line: &id243
            lines:
            - 1288
            - 1288
            five:
            - 290
            - 1
            - 0
            - 0
            - 8c458445f816
          consumed:
            C01:
              line: &id244
                lines:
                - 1289
                - 1289
                five:
                - 1149
                - 1
                - 0
                - 0
                - 71e00ec39558
              key: E08/case_C01
              mode: 边本身的常量或计算
            C02:
              line: &id245
                lines:
                - 1290
                - 1290
                five:
                - 1129
                - 1
                - 0
                - 0
                - c4cbbbe49210
              key: E08/case_C02
              mode: 边本身的常量或计算
            C03:
              line: &id246
                lines:
                - 1291
                - 1291
                five:
                - 1163
                - 1
                - 0
                - 0
                - cf4e08e7f5ce
              key: E08/case_C03
              mode: 边本身的常量或计算
            C04:
              line: &id247
                lines:
                - 1292
                - 1292
                five:
                - 1279
                - 1
                - 0
                - 0
                - ab4dee6c00c9
              key: E08/case_C04
              mode: 边本身的常量或计算
            C05:
              line: &id248
                lines:
                - 1293
                - 1293
                five:
                - 1155
                - 1
                - 0
                - 0
                - 549f04580f67
              key: E08/case_C05
              mode: 边本身的常量或计算
            C06:
              line: &id249
                lines:
                - 1294
                - 1294
                five:
                - 1139
                - 1
                - 0
                - 0
                - 42b238f42236
              key: E08/case_C06
              mode: 边本身的常量或计算
            C07:
              line: &id250
                lines:
                - 1295
                - 1295
                five:
                - 1149
                - 1
                - 0
                - 0
                - d01865cafc22
              key: E08/case_C07
              mode: 边本身的常量或计算
            C08:
              line: &id251
                lines:
                - 1296
                - 1296
                five:
                - 1149
                - 1
                - 0
                - 0
                - 7433ef36a0a5
              key: E08/case_C08
              mode: 边本身的常量或计算
            C09:
              line: &id252
                lines:
                - 1297
                - 1297
                five:
                - 1149
                - 1
                - 0
                - 0
                - 002ac26a8099
              key: E08/case_C09
              mode: 边本身的常量或计算
            C10:
              line: &id253
                lines:
                - 1298
                - 1298
                five:
                - 1149
                - 1
                - 0
                - 0
                - ac1c941c0b92
              key: E08/case_C10
              mode: 边本身的常量或计算
            C16:
              line: &id254
                lines:
                - 1304
                - 1304
                five:
                - 1149
                - 1
                - 0
                - 0
                - b64ccc15757e
              key: E08/case_C16
              mode: 边本身的常量或计算
            C17:
              line: &id255
                lines:
                - 1305
                - 1305
                five:
                - 1149
                - 1
                - 0
                - 0
                - 6dd15933cca8
              key: E08/case_C17
              mode: 边本身的常量或计算
          unused:
            C11: E03
            C12: E03
            C13: E03
            C14: E07
            C15: E03
            C18: E07
    E_physical:
      heading: 33266
      tag: 33268
      fence:
      - 33270
      - 33270
      use: 33273
  Q07:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1005
        - 1005
        five:
        - 50
        - 1
        - 0
        - 4
        - 0ccb43d156a8
    kind: MACRO_DEFINITION
    symbol: PCI_REBAR_CTRL
    body_support: []
    actual_T_line:
      lines:
      - 5956
      - 5956
      five:
      - 150
      - 1
      - 0
      - 0
      - 0dcaee2d387a
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E04:
          definition_key: /edge_definitions/E04
          definition_line: &id068
            lines:
            - 1156
            - 1156
            five:
            - 240
            - 1
            - 0
            - 0
            - bf25885677a7
          consumed:
            C01:
              line: &id069
                lines:
                - 1170
                - 1170
                five:
                - 1974
                - 1
                - 0
                - 0
                - 1315a93bb0a4
              key: /cells/C01/E04
              mode: 边本身的常量或计算
            C02:
              line: &id070
                lines:
                - 1183
                - 1183
                five:
                - 1970
                - 1
                - 0
                - 0
                - 984ab2d8b311
              key: /cells/C02/E04
              mode: 边本身的常量或计算
            C03:
              line: &id071
                lines:
                - 1196
                - 1196
                five:
                - 1990
                - 1
                - 0
                - 0
                - 03ef27945999
              key: /cells/C03/E04
              mode: 边本身的常量或计算
            C04:
              line: &id072
                lines:
                - 1209
                - 1209
                five:
                - 1978
                - 1
                - 0
                - 0
                - 544cf940c79b
              key: /cells/C04/E04
              mode: 边本身的常量或计算
            C05:
              line: &id073
                lines:
                - 1222
                - 1222
                five:
                - 1972
                - 1
                - 0
                - 0
                - 7774dd8bf6a8
              key: /cells/C05/E04
              mode: 边本身的常量或计算
            C06:
              line: &id074
                lines:
                - 1235
                - 1235
                five:
                - 1974
                - 1
                - 0
                - 0
                - 8e132a6f2d15
              key: /cells/C06/E04
              mode: 边本身的常量或计算
            C07:
              line: &id075
                lines:
                - 1248
                - 1248
                five:
                - 1974
                - 1
                - 0
                - 0
                - a520c6f9c3dc
              key: /cells/C07/E04
              mode: 边本身的常量或计算
            C08:
              line: &id076
                lines:
                - 1261
                - 1261
                five:
                - 1974
                - 1
                - 0
                - 0
                - a2c79563c747
              key: /cells/C08/E04
              mode: 边本身的常量或计算
            C09:
              line: &id077
                lines:
                - 1274
                - 1274
                five:
                - 1974
                - 1
                - 0
                - 0
                - 92a51959a9b3
              key: /cells/C09/E04
              mode: 边本身的常量或计算
            C14:
              line: &id078
                lines:
                - 1339
                - 1339
                five:
                - 1974
                - 1
                - 0
                - 0
                - 67b7ca1c5cfa
              key: /cells/C14/E04
              mode: 边本身的常量或计算
            C15:
              line: &id079
                lines:
                - 1352
                - 1352
                five:
                - 1974
                - 1
                - 0
                - 0
                - efde447050c5
              key: /cells/C15/E04
              mode: 边本身的常量或计算
            C17:
              line: &id080
                lines:
                - 1378
                - 1378
                five:
                - 1974
                - 1
                - 0
                - 0
                - 3dfe66276124
              key: /cells/C17/E04
              mode: 边本身的常量或计算
            C18:
              line: &id081
                lines:
                - 1391
                - 1391
                five:
                - 1978
                - 1
                - 0
                - 0
                - 1eef6cdeb528
              key: /cells/C18/E04
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
      B:
        E04:
          definition_key: E04/definition
          definition_line: &id082
            lines:
            - 1212
            - 1212
            five:
            - 316
            - 1
            - 0
            - 0
            - b8dbd2d32231
          consumed:
            C01:
              line: &id083
                lines:
                - 1213
                - 1213
                five:
                - 2295
                - 1
                - 0
                - 0
                - eb3c5fe69bd8
              key: E04/case_C01
              mode: 边本身的常量或计算
            C02:
              line: &id084
                lines:
                - 1214
                - 1214
                five:
                - 2291
                - 1
                - 0
                - 0
                - e3a884d082a5
              key: E04/case_C02
              mode: 边本身的常量或计算
            C03:
              line: &id085
                lines:
                - 1215
                - 1215
                five:
                - 2311
                - 1
                - 0
                - 0
                - 208849d32690
              key: E04/case_C03
              mode: 边本身的常量或计算
            C04:
              line: &id086
                lines:
                - 1216
                - 1216
                five:
                - 2299
                - 1
                - 0
                - 0
                - 5325fee376eb
              key: E04/case_C04
              mode: 边本身的常量或计算
            C05:
              line: &id087
                lines:
                - 1217
                - 1217
                five:
                - 2293
                - 1
                - 0
                - 0
                - d22682b7c62f
              key: E04/case_C05
              mode: 边本身的常量或计算
            C06:
              line: &id088
                lines:
                - 1218
                - 1218
                five:
                - 2295
                - 1
                - 0
                - 0
                - 7d8bf425798d
              key: E04/case_C06
              mode: 边本身的常量或计算
            C07:
              line: &id089
                lines:
                - 1219
                - 1219
                five:
                - 2295
                - 1
                - 0
                - 0
                - 5d892554f2ef
              key: E04/case_C07
              mode: 边本身的常量或计算
            C08:
              line: &id090
                lines:
                - 1220
                - 1220
                five:
                - 2295
                - 1
                - 0
                - 0
                - c66c310053dc
              key: E04/case_C08
              mode: 边本身的常量或计算
            C09:
              line: &id091
                lines:
                - 1221
                - 1221
                five:
                - 2295
                - 1
                - 0
                - 0
                - 55d250d940e2
              key: E04/case_C09
              mode: 边本身的常量或计算
            C14:
              line: &id092
                lines:
                - 1226
                - 1226
                five:
                - 2295
                - 1
                - 0
                - 0
                - dc7b71693b92
              key: E04/case_C14
              mode: 边本身的常量或计算
            C15:
              line: &id093
                lines:
                - 1227
                - 1227
                five:
                - 2295
                - 1
                - 0
                - 0
                - a04650f51978
              key: E04/case_C15
              mode: 边本身的常量或计算
            C17:
              line: &id094
                lines:
                - 1229
                - 1229
                five:
                - 2295
                - 1
                - 0
                - 0
                - fd977dbc5b2e
              key: E04/case_C17
              mode: 边本身的常量或计算
            C18:
              line: &id095
                lines:
                - 1230
                - 1230
                five:
                - 2300
                - 1
                - 0
                - 0
                - f6899b5a42c4
              key: E04/case_C18
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
    E_physical:
      heading: 33275
      tag: 33277
      fence:
      - 33279
      - 33279
      use: 33282
  Q08:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1006
        - 1006
        five:
        - 62
        - 1
        - 0
        - 3
        - d4c97c579f58
    kind: MACRO_DEFINITION
    symbol: PCI_REBAR_CTRL_BAR_IDX
    body_support: []
    actual_T_line:
      lines:
      - 5957
      - 5957
      five:
      - 198
      - 1
      - 0
      - 0
      - 6a2f7d2d2fdc
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E04:
          definition_key: /edge_definitions/E04
          definition_line: *id068
          consumed:
            C01:
              line: *id069
              key: /cells/C01/E04
              mode: 边本身的常量或计算
            C02:
              line: *id070
              key: /cells/C02/E04
              mode: 边本身的常量或计算
            C03:
              line: *id071
              key: /cells/C03/E04
              mode: 边本身的常量或计算
            C04:
              line: *id072
              key: /cells/C04/E04
              mode: 边本身的常量或计算
            C05:
              line: *id073
              key: /cells/C05/E04
              mode: 边本身的常量或计算
            C06:
              line: *id074
              key: /cells/C06/E04
              mode: 边本身的常量或计算
            C07:
              line: *id075
              key: /cells/C07/E04
              mode: 边本身的常量或计算
            C08:
              line: *id076
              key: /cells/C08/E04
              mode: 边本身的常量或计算
            C09:
              line: *id077
              key: /cells/C09/E04
              mode: 边本身的常量或计算
            C14:
              line: *id078
              key: /cells/C14/E04
              mode: 边本身的常量或计算
            C15:
              line: *id079
              key: /cells/C15/E04
              mode: 边本身的常量或计算
            C17:
              line: *id080
              key: /cells/C17/E04
              mode: 边本身的常量或计算
            C18:
              line: *id081
              key: /cells/C18/E04
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
        E11:
          definition_key: /edge_definitions/E11
          definition_line: &id210
            lines:
            - 1163
            - 1163
            five:
            - 249
            - 1
            - 0
            - 0
            - a596d6ed4611
          consumed:
            C01:
              line: &id218
                lines:
                - 1177
                - 1177
                five:
                - 1265
                - 1
                - 0
                - 0
                - ba5bc53685aa
              key: /cells/C01/E11
              mode: 边本身的常量或计算
            C02:
              line: &id211
                lines:
                - 1190
                - 1190
                five:
                - 1265
                - 1
                - 0
                - 0
                - ddcc1dd7799b
              key: /cells/C02/E11
              mode: 边本身的常量或计算
            C03:
              line: &id228
                lines:
                - 1203
                - 1203
                five:
                - 1267
                - 1
                - 0
                - 0
                - 62941fddeb37
              key: /cells/C03/E11
              mode: 边本身的常量或计算
            C04:
              line: &id212
                lines:
                - 1216
                - 1216
                five:
                - 1267
                - 1
                - 0
                - 0
                - b4a77e8f4dc1
              key: /cells/C04/E11
              mode: 边本身的常量或计算
            C05:
              line: &id224
                lines:
                - 1229
                - 1229
                five:
                - 1265
                - 1
                - 0
                - 0
                - cfa27b823ebc
              key: /cells/C05/E11
              mode: 边本身的常量或计算
            C06:
              line: &id216
                lines:
                - 1242
                - 1242
                five:
                - 1265
                - 1
                - 0
                - 0
                - c5bc4065044a
              key: /cells/C06/E11
              mode: 边本身的常量或计算
            C14:
              line: &id219
                lines:
                - 1346
                - 1346
                five:
                - 1265
                - 1
                - 0
                - 0
                - cfc22ae281c0
              key: /cells/C14/E11
              mode: 边本身的常量或计算
            C15:
              line: &id220
                lines:
                - 1359
                - 1359
                five:
                - 1265
                - 1
                - 0
                - 0
                - 48011863bfa8
              key: /cells/C15/E11
              mode: 边本身的常量或计算
            C18:
              line: &id226
                lines:
                - 1398
                - 1398
                five:
                - 1267
                - 1
                - 0
                - 0
                - 63f450727bef
              key: /cells/C18/E11
              mode: 边本身的常量或计算
          unused:
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
            C17: E10
      B:
        E04:
          definition_key: E04/definition
          definition_line: *id082
          consumed:
            C01:
              line: *id083
              key: E04/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id084
              key: E04/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id085
              key: E04/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id086
              key: E04/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id087
              key: E04/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id088
              key: E04/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id089
              key: E04/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id090
              key: E04/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id091
              key: E04/case_C09
              mode: 边本身的常量或计算
            C14:
              line: *id092
              key: E04/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id093
              key: E04/case_C15
              mode: 边本身的常量或计算
            C17:
              line: *id094
              key: E04/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id095
              key: E04/case_C18
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
        E11:
          definition_key: E11/definition
          definition_line: &id213
            lines:
            - 1345
            - 1345
            five:
            - 325
            - 1
            - 0
            - 0
            - be20d396db45
          consumed:
            C01:
              line: &id221
                lines:
                - 1346
                - 1346
                five:
                - 1526
                - 1
                - 0
                - 0
                - 72a48c7bac30
              key: E11/case_C01
              mode: 边本身的常量或计算
            C02:
              line: &id214
                lines:
                - 1347
                - 1347
                five:
                - 1526
                - 1
                - 0
                - 0
                - 5535326766b9
              key: E11/case_C02
              mode: 边本身的常量或计算
            C03:
              line: &id229
                lines:
                - 1348
                - 1348
                five:
                - 1528
                - 1
                - 0
                - 0
                - 6a42ac2952ac
              key: E11/case_C03
              mode: 边本身的常量或计算
            C04:
              line: &id215
                lines:
                - 1349
                - 1349
                five:
                - 1528
                - 1
                - 0
                - 0
                - df632e144ac1
              key: E11/case_C04
              mode: 边本身的常量或计算
            C05:
              line: &id225
                lines:
                - 1350
                - 1350
                five:
                - 1526
                - 1
                - 0
                - 0
                - 474d513eec92
              key: E11/case_C05
              mode: 边本身的常量或计算
            C06:
              line: &id217
                lines:
                - 1351
                - 1351
                five:
                - 1526
                - 1
                - 0
                - 0
                - 6604c94b1fa3
              key: E11/case_C06
              mode: 边本身的常量或计算
            C14:
              line: &id222
                lines:
                - 1359
                - 1359
                five:
                - 1526
                - 1
                - 0
                - 0
                - f4e2c44b04b3
              key: E11/case_C14
              mode: 边本身的常量或计算
            C15:
              line: &id223
                lines:
                - 1360
                - 1360
                five:
                - 1526
                - 1
                - 0
                - 0
                - 8586185d0f1f
              key: E11/case_C15
              mode: 边本身的常量或计算
            C18:
              line: &id227
                lines:
                - 1363
                - 1363
                five:
                - 1529
                - 1
                - 0
                - 0
                - af8329c3202b
              key: E11/case_C18
              mode: 边本身的常量或计算
          unused:
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
            C17: E10
    E_physical:
      heading: 33284
      tag: 33286
      fence:
      - 33288
      - 33288
      use: 33291
  Q09:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1007
        - 1007
        five:
        - 73
        - 1
        - 0
        - 2
        - c454fc86c591
    kind: MACRO_DEFINITION
    symbol: PCI_REBAR_CTRL_NBAR_MASK
    body_support: []
    actual_T_line:
      lines:
      - 5958
      - 5958
      five:
      - 161
      - 1
      - 0
      - 0
      - 2d60389a8a9e
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E04:
          definition_key: /edge_definitions/E04
          definition_line: *id068
          consumed:
            C01:
              line: *id069
              key: /cells/C01/E04
              mode: 边本身的常量或计算
            C02:
              line: *id070
              key: /cells/C02/E04
              mode: 边本身的常量或计算
            C03:
              line: *id071
              key: /cells/C03/E04
              mode: 边本身的常量或计算
            C04:
              line: *id072
              key: /cells/C04/E04
              mode: 边本身的常量或计算
            C05:
              line: *id073
              key: /cells/C05/E04
              mode: 边本身的常量或计算
            C06:
              line: *id074
              key: /cells/C06/E04
              mode: 边本身的常量或计算
            C07:
              line: *id075
              key: /cells/C07/E04
              mode: 边本身的常量或计算
            C08:
              line: *id076
              key: /cells/C08/E04
              mode: 边本身的常量或计算
            C09:
              line: *id077
              key: /cells/C09/E04
              mode: 边本身的常量或计算
            C14:
              line: *id078
              key: /cells/C14/E04
              mode: 边本身的常量或计算
            C15:
              line: *id079
              key: /cells/C15/E04
              mode: 边本身的常量或计算
            C17:
              line: *id080
              key: /cells/C17/E04
              mode: 边本身的常量或计算
            C18:
              line: *id081
              key: /cells/C18/E04
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
      B:
        E04:
          definition_key: E04/definition
          definition_line: *id082
          consumed:
            C01:
              line: *id083
              key: E04/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id084
              key: E04/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id085
              key: E04/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id086
              key: E04/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id087
              key: E04/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id088
              key: E04/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id089
              key: E04/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id090
              key: E04/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id091
              key: E04/case_C09
              mode: 边本身的常量或计算
            C14:
              line: *id092
              key: E04/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id093
              key: E04/case_C15
              mode: 边本身的常量或计算
            C17:
              line: *id094
              key: E04/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id095
              key: E04/case_C18
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
    E_physical:
      heading: 33293
      tag: 33295
      fence:
      - 33297
      - 33297
      use: 33300
  Q10:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1008
        - 1008
        five:
        - 68
        - 1
        - 0
        - 3
        - c8962ae1b7b1
    kind: MACRO_DEFINITION
    symbol: PCI_REBAR_CTRL_NBAR_SHIFT
    body_support: []
    actual_T_line:
      lines:
      - 5959
      - 5959
      five:
      - 168
      - 1
      - 0
      - 0
      - ca79b4d24b31
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E04:
          definition_key: /edge_definitions/E04
          definition_line: *id068
          consumed:
            C01:
              line: *id069
              key: /cells/C01/E04
              mode: 边本身的常量或计算
            C02:
              line: *id070
              key: /cells/C02/E04
              mode: 边本身的常量或计算
            C03:
              line: *id071
              key: /cells/C03/E04
              mode: 边本身的常量或计算
            C04:
              line: *id072
              key: /cells/C04/E04
              mode: 边本身的常量或计算
            C05:
              line: *id073
              key: /cells/C05/E04
              mode: 边本身的常量或计算
            C06:
              line: *id074
              key: /cells/C06/E04
              mode: 边本身的常量或计算
            C07:
              line: *id075
              key: /cells/C07/E04
              mode: 边本身的常量或计算
            C08:
              line: *id076
              key: /cells/C08/E04
              mode: 边本身的常量或计算
            C09:
              line: *id077
              key: /cells/C09/E04
              mode: 边本身的常量或计算
            C14:
              line: *id078
              key: /cells/C14/E04
              mode: 边本身的常量或计算
            C15:
              line: *id079
              key: /cells/C15/E04
              mode: 边本身的常量或计算
            C17:
              line: *id080
              key: /cells/C17/E04
              mode: 边本身的常量或计算
            C18:
              line: *id081
              key: /cells/C18/E04
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
      B:
        E04:
          definition_key: E04/definition
          definition_line: *id082
          consumed:
            C01:
              line: *id083
              key: E04/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id084
              key: E04/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id085
              key: E04/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id086
              key: E04/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id087
              key: E04/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id088
              key: E04/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id089
              key: E04/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id090
              key: E04/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id091
              key: E04/case_C09
              mode: 边本身的常量或计算
            C14:
              line: *id092
              key: E04/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id093
              key: E04/case_C15
              mode: 边本身的常量或计算
            C17:
              line: *id094
              key: E04/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id095
              key: E04/case_C18
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
    E_physical:
      heading: 33302
      tag: 33304
      fence:
      - 33306
      - 33306
      use: 33309
  Q11:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1009
        - 1009
        five:
        - 61
        - 1
        - 0
        - 2
        - ca28e6bd4262
    kind: MACRO_DEFINITION
    symbol: PCI_REBAR_CTRL_BAR_SIZE
    body_support: []
    actual_T_line:
      lines:
      - 5960
      - 5960
      five:
      - 196
      - 1
      - 0
      - 0
      - 18c3679ffa76
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E04:
          definition_key: /edge_definitions/E04
          definition_line: *id068
          consumed:
            C01:
              line: *id069
              key: /cells/C01/E04
              mode: 边本身的常量或计算
            C02:
              line: *id070
              key: /cells/C02/E04
              mode: 边本身的常量或计算
            C03:
              line: *id071
              key: /cells/C03/E04
              mode: 边本身的常量或计算
            C04:
              line: *id072
              key: /cells/C04/E04
              mode: 边本身的常量或计算
            C05:
              line: *id073
              key: /cells/C05/E04
              mode: 边本身的常量或计算
            C06:
              line: *id074
              key: /cells/C06/E04
              mode: 边本身的常量或计算
            C07:
              line: *id075
              key: /cells/C07/E04
              mode: 边本身的常量或计算
            C08:
              line: *id076
              key: /cells/C08/E04
              mode: 边本身的常量或计算
            C09:
              line: *id077
              key: /cells/C09/E04
              mode: 边本身的常量或计算
            C14:
              line: *id078
              key: /cells/C14/E04
              mode: 边本身的常量或计算
            C15:
              line: *id079
              key: /cells/C15/E04
              mode: 边本身的常量或计算
            C17:
              line: *id080
              key: /cells/C17/E04
              mode: 边本身的常量或计算
            C18:
              line: *id081
              key: /cells/C18/E04
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
        E05:
          definition_key: /edge_definitions/E05
          definition_line: &id122
            lines:
            - 1157
            - 1157
            five:
            - 144
            - 1
            - 0
            - 0
            - e1c896d49c84
          consumed:
            C01:
              line: &id123
                lines:
                - 1171
                - 1171
                five:
                - 646
                - 1
                - 0
                - 0
                - ed79f833f4b2
              key: /cells/C01/E05
              mode: 经 E04 当前码关联
            C02:
              line: &id124
                lines:
                - 1184
                - 1184
                five:
                - 646
                - 1
                - 0
                - 0
                - e8f769d86459
              key: /cells/C02/E05
              mode: 经 E04 当前码关联
            C03:
              line: &id125
                lines:
                - 1197
                - 1197
                five:
                - 658
                - 1
                - 0
                - 0
                - c1a4c83fda72
              key: /cells/C03/E05
              mode: 经 E04 当前码关联
            C04:
              line: &id126
                lines:
                - 1210
                - 1210
                five:
                - 660
                - 1
                - 0
                - 0
                - 6b7939a8f20d
              key: /cells/C04/E05
              mode: 经 E04 当前码关联
            C05:
              line: &id127
                lines:
                - 1223
                - 1223
                five:
                - 646
                - 1
                - 0
                - 0
                - db7168fe74bc
              key: /cells/C05/E05
              mode: 经 E04 当前码关联
            C06:
              line: &id128
                lines:
                - 1236
                - 1236
                five:
                - 646
                - 1
                - 0
                - 0
                - 70638f46ff07
              key: /cells/C06/E05
              mode: 经 E04 当前码关联
            C07:
              line: &id129
                lines:
                - 1249
                - 1249
                five:
                - 646
                - 1
                - 0
                - 0
                - dc457e221e3b
              key: /cells/C07/E05
              mode: 经 E04 当前码关联
            C08:
              line: &id130
                lines:
                - 1262
                - 1262
                five:
                - 646
                - 1
                - 0
                - 0
                - ed04323c27ae
              key: /cells/C08/E05
              mode: 经 E04 当前码关联
            C09:
              line: &id131
                lines:
                - 1275
                - 1275
                five:
                - 646
                - 1
                - 0
                - 0
                - 15ce01d31613
              key: /cells/C09/E05
              mode: 经 E04 当前码关联
            C14:
              line: &id132
                lines:
                - 1340
                - 1340
                five:
                - 646
                - 1
                - 0
                - 0
                - 74518a365d82
              key: /cells/C14/E05
              mode: 经 E04 当前码关联
            C15:
              line: &id133
                lines:
                - 1353
                - 1353
                five:
                - 646
                - 1
                - 0
                - 0
                - c373690e5e45
              key: /cells/C15/E05
              mode: 经 E04 当前码关联
            C17:
              line: &id134
                lines:
                - 1379
                - 1379
                five:
                - 646
                - 1
                - 0
                - 0
                - 7b8cc6c9ee25
              key: /cells/C17/E05
              mode: 经 E04 当前码关联
            C18:
              line: &id135
                lines:
                - 1392
                - 1392
                five:
                - 666
                - 1
                - 0
                - 0
                - 666ec6600248
              key: /cells/C18/E05
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
        E06:
          definition_key: /edge_definitions/E06
          definition_line: *id096
          consumed:
            C01:
              line: *id097
              key: /cells/C01/E06
              mode: 经 E04 当前码关联
            C02:
              line: *id098
              key: /cells/C02/E06
              mode: 经 E04 当前码关联
            C03:
              line: *id099
              key: /cells/C03/E06
              mode: 经 E04 当前码关联
            C04:
              line: *id100
              key: /cells/C04/E06
              mode: 经 E04 当前码关联
            C05:
              line: *id101
              key: /cells/C05/E06
              mode: 经 E04 当前码关联
            C06:
              line: *id102
              key: /cells/C06/E06
              mode: 经 E04 当前码关联
            C07:
              line: *id103
              key: /cells/C07/E06
              mode: 经 E04 当前码关联
            C08:
              line: *id104
              key: /cells/C08/E06
              mode: 经 E04 当前码关联
            C09:
              line: *id105
              key: /cells/C09/E06
              mode: 经 E04 当前码关联
            C14:
              line: *id106
              key: /cells/C14/E06
              mode: 经 E04 当前码关联
            C17:
              line: *id107
              key: /cells/C17/E06
              mode: 经 E04 当前码关联
            C18:
              line: *id108
              key: /cells/C18/E06
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E03
            C12: E03
            C13: E03
            C15: E03
            C16: E04
        E09:
          definition_key: /edge_definitions/E09
          definition_line: &id136
            lines:
            - 1161
            - 1161
            five:
            - 147
            - 1
            - 0
            - 0
            - 13063fdbe931
          consumed:
            C01:
              line: &id137
                lines:
                - 1175
                - 1175
                five:
                - 868
                - 1
                - 0
                - 0
                - cf5a0b52688e
              key: /cells/C01/E09
              mode: 经 E04 当前码关联
            C02:
              line: &id138
                lines:
                - 1188
                - 1188
                five:
                - 856
                - 1
                - 0
                - 0
                - 3c37b1c2a5bd
              key: /cells/C02/E09
              mode: 经 E04 当前码关联
            C03:
              line: &id139
                lines:
                - 1201
                - 1201
                five:
                - 882
                - 1
                - 0
                - 0
                - 7409ee1eb5d7
              key: /cells/C03/E09
              mode: 经 E04 当前码关联
            C04:
              line: &id140
                lines:
                - 1214
                - 1214
                five:
                - 884
                - 1
                - 0
                - 0
                - 298222a686f9
              key: /cells/C04/E09
              mode: 经 E04 当前码关联
            C05:
              line: &id141
                lines:
                - 1227
                - 1227
                five:
                - 872
                - 1
                - 0
                - 0
                - 4f29dde1638b
              key: /cells/C05/E09
              mode: 经 E04 当前码关联
            C06:
              line: &id142
                lines:
                - 1240
                - 1240
                five:
                - 868
                - 1
                - 0
                - 0
                - 1766d5837e41
              key: /cells/C06/E09
              mode: 经 E04 当前码关联
            C07:
              line: &id143
                lines:
                - 1253
                - 1253
                five:
                - 868
                - 1
                - 0
                - 0
                - 3a1360ec5091
              key: /cells/C07/E09
              mode: 经 E04 当前码关联
            C08:
              line: &id144
                lines:
                - 1266
                - 1266
                five:
                - 868
                - 1
                - 0
                - 0
                - 6ff29208c8f7
              key: /cells/C08/E09
              mode: 经 E04 当前码关联
            C09:
              line: &id145
                lines:
                - 1279
                - 1279
                five:
                - 868
                - 1
                - 0
                - 0
                - 085d66799b62
              key: /cells/C09/E09
              mode: 经 E04 当前码关联
            C15:
              line: &id146
                lines:
                - 1357
                - 1357
                five:
                - 868
                - 1
                - 0
                - 0
                - 8b1ccfda3caf
              key: /cells/C15/E09
              mode: 经 E04 当前码关联
            C17:
              line: &id147
                lines:
                - 1383
                - 1383
                five:
                - 868
                - 1
                - 0
                - 0
                - 07ac6b500f6a
              key: /cells/C17/E09
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: E07
            C16: E04
            C18: E07
      B:
        E04:
          definition_key: E04/definition
          definition_line: *id082
          consumed:
            C01:
              line: *id083
              key: E04/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id084
              key: E04/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id085
              key: E04/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id086
              key: E04/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id087
              key: E04/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id088
              key: E04/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id089
              key: E04/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id090
              key: E04/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id091
              key: E04/case_C09
              mode: 边本身的常量或计算
            C14:
              line: *id092
              key: E04/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id093
              key: E04/case_C15
              mode: 边本身的常量或计算
            C17:
              line: *id094
              key: E04/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id095
              key: E04/case_C18
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
        E05:
          definition_key: E05/definition
          definition_line: &id148
            lines:
            - 1231
            - 1231
            five:
            - 215
            - 1
            - 0
            - 0
            - 5acfa0cc032e
          consumed:
            C01:
              line: &id149
                lines:
                - 1232
                - 1232
                five:
                - 773
                - 1
                - 0
                - 0
                - 20cfaef0a7d6
              key: E05/case_C01
              mode: 经 E04 当前码关联
            C02:
              line: &id150
                lines:
                - 1233
                - 1233
                five:
                - 773
                - 1
                - 0
                - 0
                - 8636455a061f
              key: E05/case_C02
              mode: 经 E04 当前码关联
            C03:
              line: &id151
                lines:
                - 1234
                - 1234
                five:
                - 785
                - 1
                - 0
                - 0
                - c6b89bd1d659
              key: E05/case_C03
              mode: 经 E04 当前码关联
            C04:
              line: &id152
                lines:
                - 1235
                - 1235
                five:
                - 787
                - 1
                - 0
                - 0
                - 35527fdf854e
              key: E05/case_C04
              mode: 经 E04 当前码关联
            C05:
              line: &id153
                lines:
                - 1236
                - 1236
                five:
                - 773
                - 1
                - 0
                - 0
                - 53141c0be399
              key: E05/case_C05
              mode: 经 E04 当前码关联
            C06:
              line: &id154
                lines:
                - 1237
                - 1237
                five:
                - 773
                - 1
                - 0
                - 0
                - 0fd1cf6761b9
              key: E05/case_C06
              mode: 经 E04 当前码关联
            C07:
              line: &id155
                lines:
                - 1238
                - 1238
                five:
                - 773
                - 1
                - 0
                - 0
                - 837796a0b827
              key: E05/case_C07
              mode: 经 E04 当前码关联
            C08:
              line: &id156
                lines:
                - 1239
                - 1239
                five:
                - 773
                - 1
                - 0
                - 0
                - 0b6dcb1e5173
              key: E05/case_C08
              mode: 经 E04 当前码关联
            C09:
              line: &id157
                lines:
                - 1240
                - 1240
                five:
                - 773
                - 1
                - 0
                - 0
                - 6af13056fa50
              key: E05/case_C09
              mode: 经 E04 当前码关联
            C14:
              line: &id158
                lines:
                - 1245
                - 1245
                five:
                - 773
                - 1
                - 0
                - 0
                - 21244a04052e
              key: E05/case_C14
              mode: 经 E04 当前码关联
            C15:
              line: &id159
                lines:
                - 1246
                - 1246
                five:
                - 773
                - 1
                - 0
                - 0
                - 210e65ac84c6
              key: E05/case_C15
              mode: 经 E04 当前码关联
            C17:
              line: &id160
                lines:
                - 1248
                - 1248
                five:
                - 773
                - 1
                - 0
                - 0
                - c2cba7a65f01
              key: E05/case_C17
              mode: 经 E04 当前码关联
            C18:
              line: &id161
                lines:
                - 1249
                - 1249
                five:
                - 794
                - 1
                - 0
                - 0
                - af14078f8402
              key: E05/case_C18
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
        E06:
          definition_key: E06/definition
          definition_line: *id109
          consumed:
            C01:
              line: *id110
              key: E06/case_C01
              mode: 经 E04 当前码关联
            C02:
              line: *id111
              key: E06/case_C02
              mode: 经 E04 当前码关联
            C03:
              line: *id112
              key: E06/case_C03
              mode: 经 E04 当前码关联
            C04:
              line: *id113
              key: E06/case_C04
              mode: 经 E04 当前码关联
            C05:
              line: *id114
              key: E06/case_C05
              mode: 经 E04 当前码关联
            C06:
              line: *id115
              key: E06/case_C06
              mode: 经 E04 当前码关联
            C07:
              line: *id116
              key: E06/case_C07
              mode: 经 E04 当前码关联
            C08:
              line: *id117
              key: E06/case_C08
              mode: 经 E04 当前码关联
            C09:
              line: *id118
              key: E06/case_C09
              mode: 经 E04 当前码关联
            C14:
              line: *id119
              key: E06/case_C14
              mode: 经 E04 当前码关联
            C17:
              line: *id120
              key: E06/case_C17
              mode: 经 E04 当前码关联
            C18:
              line: *id121
              key: E06/case_C18
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E03
            C12: E03
            C13: E03
            C15: E03
            C16: E04
        E09:
          definition_key: E09/definition
          definition_line: &id162
            lines:
            - 1307
            - 1307
            five:
            - 218
            - 1
            - 0
            - 0
            - dcb82b2bf03d
          consumed:
            C01:
              line: &id163
                lines:
                - 1308
                - 1308
                five:
                - 1045
                - 1
                - 0
                - 0
                - ebc55aa20430
              key: E09/case_C01
              mode: 经 E04 当前码关联
            C02:
              line: &id164
                lines:
                - 1309
                - 1309
                five:
                - 1033
                - 1
                - 0
                - 0
                - 49587e7c22b3
              key: E09/case_C02
              mode: 经 E04 当前码关联
            C03:
              line: &id165
                lines:
                - 1310
                - 1310
                five:
                - 1059
                - 1
                - 0
                - 0
                - e24a863389fe
              key: E09/case_C03
              mode: 经 E04 当前码关联
            C04:
              line: &id166
                lines:
                - 1311
                - 1311
                five:
                - 1061
                - 1
                - 0
                - 0
                - 431e25706a36
              key: E09/case_C04
              mode: 经 E04 当前码关联
            C05:
              line: &id167
                lines:
                - 1312
                - 1312
                five:
                - 1049
                - 1
                - 0
                - 0
                - 1ff9bc97ade3
              key: E09/case_C05
              mode: 经 E04 当前码关联
            C06:
              line: &id168
                lines:
                - 1313
                - 1313
                five:
                - 1045
                - 1
                - 0
                - 0
                - e9fd043390a8
              key: E09/case_C06
              mode: 经 E04 当前码关联
            C07:
              line: &id169
                lines:
                - 1314
                - 1314
                five:
                - 1045
                - 1
                - 0
                - 0
                - 8b3495cc8977
              key: E09/case_C07
              mode: 经 E04 当前码关联
            C08:
              line: &id170
                lines:
                - 1315
                - 1315
                five:
                - 1045
                - 1
                - 0
                - 0
                - 12d2846f8d75
              key: E09/case_C08
              mode: 经 E04 当前码关联
            C09:
              line: &id171
                lines:
                - 1316
                - 1316
                five:
                - 1045
                - 1
                - 0
                - 0
                - fd0a67d7cfda
              key: E09/case_C09
              mode: 经 E04 当前码关联
            C15:
              line: &id172
                lines:
                - 1322
                - 1322
                five:
                - 1045
                - 1
                - 0
                - 0
                - dc2cba2e5c3d
              key: E09/case_C15
              mode: 经 E04 当前码关联
            C17:
              line: &id173
                lines:
                - 1324
                - 1324
                five:
                - 1045
                - 1
                - 0
                - 0
                - 88fd04c45ddf
              key: E09/case_C17
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: E07
            C16: E04
            C18: E07
    E_physical:
      heading: 33311
      tag: 33313
      fence:
      - 33315
      - 33315
      use: 33318
  Q12:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1010
        - 1010
        five:
        - 66
        - 1
        - 0
        - 3
        - 17ce9c498d93
    kind: MACRO_DEFINITION
    symbol: PCI_REBAR_CTRL_BAR_SHIFT
    body_support: []
    actual_T_line:
      lines:
      - 5961
      - 5961
      five:
      - 176
      - 1
      - 0
      - 0
      - 34cd1b37e63d
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E04:
          definition_key: /edge_definitions/E04
          definition_line: *id068
          consumed:
            C01:
              line: *id069
              key: /cells/C01/E04
              mode: 边本身的常量或计算
            C02:
              line: *id070
              key: /cells/C02/E04
              mode: 边本身的常量或计算
            C03:
              line: *id071
              key: /cells/C03/E04
              mode: 边本身的常量或计算
            C04:
              line: *id072
              key: /cells/C04/E04
              mode: 边本身的常量或计算
            C05:
              line: *id073
              key: /cells/C05/E04
              mode: 边本身的常量或计算
            C06:
              line: *id074
              key: /cells/C06/E04
              mode: 边本身的常量或计算
            C07:
              line: *id075
              key: /cells/C07/E04
              mode: 边本身的常量或计算
            C08:
              line: *id076
              key: /cells/C08/E04
              mode: 边本身的常量或计算
            C09:
              line: *id077
              key: /cells/C09/E04
              mode: 边本身的常量或计算
            C14:
              line: *id078
              key: /cells/C14/E04
              mode: 边本身的常量或计算
            C15:
              line: *id079
              key: /cells/C15/E04
              mode: 边本身的常量或计算
            C17:
              line: *id080
              key: /cells/C17/E04
              mode: 边本身的常量或计算
            C18:
              line: *id081
              key: /cells/C18/E04
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
        E05:
          definition_key: /edge_definitions/E05
          definition_line: *id122
          consumed:
            C01:
              line: *id123
              key: /cells/C01/E05
              mode: 经 E04 当前码关联
            C02:
              line: *id124
              key: /cells/C02/E05
              mode: 经 E04 当前码关联
            C03:
              line: *id125
              key: /cells/C03/E05
              mode: 经 E04 当前码关联
            C04:
              line: *id126
              key: /cells/C04/E05
              mode: 经 E04 当前码关联
            C05:
              line: *id127
              key: /cells/C05/E05
              mode: 经 E04 当前码关联
            C06:
              line: *id128
              key: /cells/C06/E05
              mode: 经 E04 当前码关联
            C07:
              line: *id129
              key: /cells/C07/E05
              mode: 经 E04 当前码关联
            C08:
              line: *id130
              key: /cells/C08/E05
              mode: 经 E04 当前码关联
            C09:
              line: *id131
              key: /cells/C09/E05
              mode: 经 E04 当前码关联
            C14:
              line: *id132
              key: /cells/C14/E05
              mode: 经 E04 当前码关联
            C15:
              line: *id133
              key: /cells/C15/E05
              mode: 经 E04 当前码关联
            C17:
              line: *id134
              key: /cells/C17/E05
              mode: 经 E04 当前码关联
            C18:
              line: *id135
              key: /cells/C18/E05
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
        E06:
          definition_key: /edge_definitions/E06
          definition_line: *id096
          consumed:
            C01:
              line: *id097
              key: /cells/C01/E06
              mode: 经 E04 当前码关联
            C02:
              line: *id098
              key: /cells/C02/E06
              mode: 经 E04 当前码关联
            C03:
              line: *id099
              key: /cells/C03/E06
              mode: 经 E04 当前码关联
            C04:
              line: *id100
              key: /cells/C04/E06
              mode: 经 E04 当前码关联
            C05:
              line: *id101
              key: /cells/C05/E06
              mode: 经 E04 当前码关联
            C06:
              line: *id102
              key: /cells/C06/E06
              mode: 经 E04 当前码关联
            C07:
              line: *id103
              key: /cells/C07/E06
              mode: 经 E04 当前码关联
            C08:
              line: *id104
              key: /cells/C08/E06
              mode: 经 E04 当前码关联
            C09:
              line: *id105
              key: /cells/C09/E06
              mode: 经 E04 当前码关联
            C14:
              line: *id106
              key: /cells/C14/E06
              mode: 经 E04 当前码关联
            C17:
              line: *id107
              key: /cells/C17/E06
              mode: 经 E04 当前码关联
            C18:
              line: *id108
              key: /cells/C18/E06
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E03
            C12: E03
            C13: E03
            C15: E03
            C16: E04
        E09:
          definition_key: /edge_definitions/E09
          definition_line: *id136
          consumed:
            C01:
              line: *id137
              key: /cells/C01/E09
              mode: 经 E04 当前码关联
            C02:
              line: *id138
              key: /cells/C02/E09
              mode: 经 E04 当前码关联
            C03:
              line: *id139
              key: /cells/C03/E09
              mode: 经 E04 当前码关联
            C04:
              line: *id140
              key: /cells/C04/E09
              mode: 经 E04 当前码关联
            C05:
              line: *id141
              key: /cells/C05/E09
              mode: 经 E04 当前码关联
            C06:
              line: *id142
              key: /cells/C06/E09
              mode: 经 E04 当前码关联
            C07:
              line: *id143
              key: /cells/C07/E09
              mode: 经 E04 当前码关联
            C08:
              line: *id144
              key: /cells/C08/E09
              mode: 经 E04 当前码关联
            C09:
              line: *id145
              key: /cells/C09/E09
              mode: 经 E04 当前码关联
            C15:
              line: *id146
              key: /cells/C15/E09
              mode: 经 E04 当前码关联
            C17:
              line: *id147
              key: /cells/C17/E09
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: E07
            C16: E04
            C18: E07
      B:
        E04:
          definition_key: E04/definition
          definition_line: *id082
          consumed:
            C01:
              line: *id083
              key: E04/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id084
              key: E04/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id085
              key: E04/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id086
              key: E04/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id087
              key: E04/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id088
              key: E04/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id089
              key: E04/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id090
              key: E04/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id091
              key: E04/case_C09
              mode: 边本身的常量或计算
            C14:
              line: *id092
              key: E04/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id093
              key: E04/case_C15
              mode: 边本身的常量或计算
            C17:
              line: *id094
              key: E04/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id095
              key: E04/case_C18
              mode: 边本身的常量或计算
          unused:
            C10: T.width
            C11: T.width
            C12: E02
            C13: E02
            C16: T.present
        E05:
          definition_key: E05/definition
          definition_line: *id148
          consumed:
            C01:
              line: *id149
              key: E05/case_C01
              mode: 经 E04 当前码关联
            C02:
              line: *id150
              key: E05/case_C02
              mode: 经 E04 当前码关联
            C03:
              line: *id151
              key: E05/case_C03
              mode: 经 E04 当前码关联
            C04:
              line: *id152
              key: E05/case_C04
              mode: 经 E04 当前码关联
            C05:
              line: *id153
              key: E05/case_C05
              mode: 经 E04 当前码关联
            C06:
              line: *id154
              key: E05/case_C06
              mode: 经 E04 当前码关联
            C07:
              line: *id155
              key: E05/case_C07
              mode: 经 E04 当前码关联
            C08:
              line: *id156
              key: E05/case_C08
              mode: 经 E04 当前码关联
            C09:
              line: *id157
              key: E05/case_C09
              mode: 经 E04 当前码关联
            C14:
              line: *id158
              key: E05/case_C14
              mode: 经 E04 当前码关联
            C15:
              line: *id159
              key: E05/case_C15
              mode: 经 E04 当前码关联
            C17:
              line: *id160
              key: E05/case_C17
              mode: 经 E04 当前码关联
            C18:
              line: *id161
              key: E05/case_C18
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
        E06:
          definition_key: E06/definition
          definition_line: *id109
          consumed:
            C01:
              line: *id110
              key: E06/case_C01
              mode: 经 E04 当前码关联
            C02:
              line: *id111
              key: E06/case_C02
              mode: 经 E04 当前码关联
            C03:
              line: *id112
              key: E06/case_C03
              mode: 经 E04 当前码关联
            C04:
              line: *id113
              key: E06/case_C04
              mode: 经 E04 当前码关联
            C05:
              line: *id114
              key: E06/case_C05
              mode: 经 E04 当前码关联
            C06:
              line: *id115
              key: E06/case_C06
              mode: 经 E04 当前码关联
            C07:
              line: *id116
              key: E06/case_C07
              mode: 经 E04 当前码关联
            C08:
              line: *id117
              key: E06/case_C08
              mode: 经 E04 当前码关联
            C09:
              line: *id118
              key: E06/case_C09
              mode: 经 E04 当前码关联
            C14:
              line: *id119
              key: E06/case_C14
              mode: 经 E04 当前码关联
            C17:
              line: *id120
              key: E06/case_C17
              mode: 经 E04 当前码关联
            C18:
              line: *id121
              key: E06/case_C18
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E03
            C12: E03
            C13: E03
            C15: E03
            C16: E04
        E09:
          definition_key: E09/definition
          definition_line: *id162
          consumed:
            C01:
              line: *id163
              key: E09/case_C01
              mode: 经 E04 当前码关联
            C02:
              line: *id164
              key: E09/case_C02
              mode: 经 E04 当前码关联
            C03:
              line: *id165
              key: E09/case_C03
              mode: 经 E04 当前码关联
            C04:
              line: *id166
              key: E09/case_C04
              mode: 经 E04 当前码关联
            C05:
              line: *id167
              key: E09/case_C05
              mode: 经 E04 当前码关联
            C06:
              line: *id168
              key: E09/case_C06
              mode: 经 E04 当前码关联
            C07:
              line: *id169
              key: E09/case_C07
              mode: 经 E04 当前码关联
            C08:
              line: *id170
              key: E09/case_C08
              mode: 经 E04 当前码关联
            C09:
              line: *id171
              key: E09/case_C09
              mode: 经 E04 当前码关联
            C15:
              line: *id172
              key: E09/case_C15
              mode: 经 E04 当前码关联
            C17:
              line: *id173
              key: E09/case_C17
              mode: 经 E04 当前码关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: E07
            C16: E04
            C18: E07
    E_physical:
      heading: 33320
      tag: 33322
      fence:
      - 33324
      - 33324
      use: 33327
  Q13:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 78
        - 78
        five:
        - 46
        - 1
        - 0
        - 6
        - c8c21370b9cc
    kind: MACRO_DEFINITION
    symbol: PCI_HEADER_TYPE
    body_support: []
    actual_T_line:
      lines:
      - 5962
      - 5962
      five:
      - 142
      - 1
      - 0
      - 0
      - 79e0058b9ef2
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E10:
          definition_key: /edge_definitions/E10
          definition_line: &id174
            lines:
            - 1162
            - 1162
            five:
            - 209
            - 1
            - 0
            - 0
            - 0278851e4c47
          consumed:
            C01:
              line: &id175
                lines:
                - 1176
                - 1176
                five:
                - 1698
                - 1
                - 0
                - 0
                - 41d2aa3137a6
              key: /cells/C01/E10
              mode: 边本身的常量或计算
            C02:
              line: &id176
                lines:
                - 1189
                - 1189
                five:
                - 1694
                - 1
                - 0
                - 0
                - 90e3a32bbdd8
              key: /cells/C02/E10
              mode: 边本身的常量或计算
            C03:
              line: &id177
                lines:
                - 1202
                - 1202
                five:
                - 1694
                - 1
                - 0
                - 0
                - 0de23d52ffd0
              key: /cells/C03/E10
              mode: 边本身的常量或计算
            C04:
              line: &id178
                lines:
                - 1215
                - 1215
                five:
                - 1698
                - 1
                - 0
                - 0
                - a096c26a75d2
              key: /cells/C04/E10
              mode: 边本身的常量或计算
            C05:
              line: &id179
                lines:
                - 1228
                - 1228
                five:
                - 1698
                - 1
                - 0
                - 0
                - 408ab543082c
              key: /cells/C05/E10
              mode: 边本身的常量或计算
            C06:
              line: &id180
                lines:
                - 1241
                - 1241
                five:
                - 1698
                - 1
                - 0
                - 0
                - 03f44d1e678c
              key: /cells/C06/E10
              mode: 边本身的常量或计算
            C07:
              line: &id181
                lines:
                - 1254
                - 1254
                five:
                - 1694
                - 1
                - 0
                - 0
                - 7e9650a213d9
              key: /cells/C07/E10
              mode: 边本身的常量或计算
            C08:
              line: &id182
                lines:
                - 1267
                - 1267
                five:
                - 1698
                - 1
                - 0
                - 0
                - ec9ea4b402ab
              key: /cells/C08/E10
              mode: 边本身的常量或计算
            C09:
              line: &id183
                lines:
                - 1280
                - 1280
                five:
                - 1694
                - 1
                - 0
                - 0
                - 4f575e9693a3
              key: /cells/C09/E10
              mode: 边本身的常量或计算
            C10:
              line: &id184
                lines:
                - 1293
                - 1293
                five:
                - 1698
                - 1
                - 0
                - 0
                - a6c0bed001a3
              key: /cells/C10/E10
              mode: 边本身的常量或计算
            C11:
              line: &id185
                lines:
                - 1306
                - 1306
                five:
                - 1698
                - 1
                - 0
                - 0
                - 351c6b1f001e
              key: /cells/C11/E10
              mode: 边本身的常量或计算
            C12:
              line: &id186
                lines:
                - 1319
                - 1319
                five:
                - 1698
                - 1
                - 0
                - 0
                - 4119e6eb8785
              key: /cells/C12/E10
              mode: 边本身的常量或计算
            C13:
              line: &id187
                lines:
                - 1332
                - 1332
                five:
                - 1698
                - 1
                - 0
                - 0
                - 668c7032fac2
              key: /cells/C13/E10
              mode: 边本身的常量或计算
            C14:
              line: &id188
                lines:
                - 1345
                - 1345
                five:
                - 1698
                - 1
                - 0
                - 0
                - b591b8ca57f1
              key: /cells/C14/E10
              mode: 边本身的常量或计算
            C15:
              line: &id189
                lines:
                - 1358
                - 1358
                five:
                - 1698
                - 1
                - 0
                - 0
                - bbf89f3abf01
              key: /cells/C15/E10
              mode: 边本身的常量或计算
            C16:
              line: &id190
                lines:
                - 1371
                - 1371
                five:
                - 1698
                - 1
                - 0
                - 0
                - 1e2d58fe3722
              key: /cells/C16/E10
              mode: 边本身的常量或计算
            C18:
              line: &id191
                lines:
                - 1397
                - 1397
                five:
                - 1698
                - 1
                - 0
                - 0
                - 6d2d9acfb725
              key: /cells/C18/E10
              mode: 边本身的常量或计算
          unused:
            C17: Y.present
      B:
        E10:
          definition_key: E10/definition
          definition_line: &id192
            lines:
            - 1326
            - 1326
            five:
            - 273
            - 1
            - 0
            - 0
            - 7c3955aea2a1
          consumed:
            C01:
              line: &id193
                lines:
                - 1327
                - 1327
                five:
                - 1961
                - 1
                - 0
                - 0
                - 1745b3b2a4be
              key: E10/case_C01
              mode: 边本身的常量或计算
            C02:
              line: &id194
                lines:
                - 1328
                - 1328
                five:
                - 1957
                - 1
                - 0
                - 0
                - e8fa0e4dab0a
              key: E10/case_C02
              mode: 边本身的常量或计算
            C03:
              line: &id195
                lines:
                - 1329
                - 1329
                five:
                - 1957
                - 1
                - 0
                - 0
                - 6f6ab407013f
              key: E10/case_C03
              mode: 边本身的常量或计算
            C04:
              line: &id196
                lines:
                - 1330
                - 1330
                five:
                - 1961
                - 1
                - 0
                - 0
                - 5ab0e1cf684e
              key: E10/case_C04
              mode: 边本身的常量或计算
            C05:
              line: &id197
                lines:
                - 1331
                - 1331
                five:
                - 1961
                - 1
                - 0
                - 0
                - d26b408f6c12
              key: E10/case_C05
              mode: 边本身的常量或计算
            C06:
              line: &id198
                lines:
                - 1332
                - 1332
                five:
                - 1961
                - 1
                - 0
                - 0
                - 6d9b5577785c
              key: E10/case_C06
              mode: 边本身的常量或计算
            C07:
              line: &id199
                lines:
                - 1333
                - 1333
                five:
                - 1957
                - 1
                - 0
                - 0
                - 9e9eab8e55f7
              key: E10/case_C07
              mode: 边本身的常量或计算
            C08:
              line: &id200
                lines:
                - 1334
                - 1334
                five:
                - 1961
                - 1
                - 0
                - 0
                - e92118b6a5c0
              key: E10/case_C08
              mode: 边本身的常量或计算
            C09:
              line: &id201
                lines:
                - 1335
                - 1335
                five:
                - 1957
                - 1
                - 0
                - 0
                - 399df12c2f61
              key: E10/case_C09
              mode: 边本身的常量或计算
            C10:
              line: &id202
                lines:
                - 1336
                - 1336
                five:
                - 1961
                - 1
                - 0
                - 0
                - e991f15241ea
              key: E10/case_C10
              mode: 边本身的常量或计算
            C11:
              line: &id203
                lines:
                - 1337
                - 1337
                five:
                - 1961
                - 1
                - 0
                - 0
                - cdae95885853
              key: E10/case_C11
              mode: 边本身的常量或计算
            C12:
              line: &id204
                lines:
                - 1338
                - 1338
                five:
                - 1961
                - 1
                - 0
                - 0
                - 475933f4cc78
              key: E10/case_C12
              mode: 边本身的常量或计算
            C13:
              line: &id205
                lines:
                - 1339
                - 1339
                five:
                - 1961
                - 1
                - 0
                - 0
                - d7824750a074
              key: E10/case_C13
              mode: 边本身的常量或计算
            C14:
              line: &id206
                lines:
                - 1340
                - 1340
                five:
                - 1961
                - 1
                - 0
                - 0
                - 2736f177ecfa
              key: E10/case_C14
              mode: 边本身的常量或计算
            C15:
              line: &id207
                lines:
                - 1341
                - 1341
                five:
                - 1961
                - 1
                - 0
                - 0
                - a500fc94ee21
              key: E10/case_C15
              mode: 边本身的常量或计算
            C16:
              line: &id208
                lines:
                - 1342
                - 1342
                five:
                - 1961
                - 1
                - 0
                - 0
                - 865919d9225e
              key: E10/case_C16
              mode: 边本身的常量或计算
            C18:
              line: &id209
                lines:
                - 1344
                - 1344
                five:
                - 1962
                - 1
                - 0
                - 0
                - 1dd29f10b816
              key: E10/case_C18
              mode: 边本身的常量或计算
          unused:
            C17: Y.present
    E_physical:
      heading: 33329
      tag: 33331
      fence:
      - 33333
      - 33333
      use: 33336
  Q14:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 79
        - 79
        five:
        - 37
        - 1
        - 0
        - 5
        - 86d10b4749c3
    kind: MACRO_DEFINITION
    symbol: PCI_HEADER_TYPE_MASK
    body_support: []
    actual_T_line:
      lines:
      - 5963
      - 5963
      five:
      - 144
      - 1
      - 0
      - 0
      - 1697f68902a2
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E10:
          definition_key: /edge_definitions/E10
          definition_line: *id174
          consumed:
            C01:
              line: *id175
              key: /cells/C01/E10
              mode: 边本身的常量或计算
            C02:
              line: *id176
              key: /cells/C02/E10
              mode: 边本身的常量或计算
            C03:
              line: *id177
              key: /cells/C03/E10
              mode: 边本身的常量或计算
            C04:
              line: *id178
              key: /cells/C04/E10
              mode: 边本身的常量或计算
            C05:
              line: *id179
              key: /cells/C05/E10
              mode: 边本身的常量或计算
            C06:
              line: *id180
              key: /cells/C06/E10
              mode: 边本身的常量或计算
            C07:
              line: *id181
              key: /cells/C07/E10
              mode: 边本身的常量或计算
            C08:
              line: *id182
              key: /cells/C08/E10
              mode: 边本身的常量或计算
            C09:
              line: *id183
              key: /cells/C09/E10
              mode: 边本身的常量或计算
            C10:
              line: *id184
              key: /cells/C10/E10
              mode: 边本身的常量或计算
            C11:
              line: *id185
              key: /cells/C11/E10
              mode: 边本身的常量或计算
            C12:
              line: *id186
              key: /cells/C12/E10
              mode: 边本身的常量或计算
            C13:
              line: *id187
              key: /cells/C13/E10
              mode: 边本身的常量或计算
            C14:
              line: *id188
              key: /cells/C14/E10
              mode: 边本身的常量或计算
            C15:
              line: *id189
              key: /cells/C15/E10
              mode: 边本身的常量或计算
            C16:
              line: *id190
              key: /cells/C16/E10
              mode: 边本身的常量或计算
            C18:
              line: *id191
              key: /cells/C18/E10
              mode: 边本身的常量或计算
          unused:
            C17: Y.present
      B:
        E10:
          definition_key: E10/definition
          definition_line: *id192
          consumed:
            C01:
              line: *id193
              key: E10/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id194
              key: E10/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id195
              key: E10/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id196
              key: E10/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id197
              key: E10/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id198
              key: E10/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id199
              key: E10/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id200
              key: E10/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id201
              key: E10/case_C09
              mode: 边本身的常量或计算
            C10:
              line: *id202
              key: E10/case_C10
              mode: 边本身的常量或计算
            C11:
              line: *id203
              key: E10/case_C11
              mode: 边本身的常量或计算
            C12:
              line: *id204
              key: E10/case_C12
              mode: 边本身的常量或计算
            C13:
              line: *id205
              key: E10/case_C13
              mode: 边本身的常量或计算
            C14:
              line: *id206
              key: E10/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id207
              key: E10/case_C15
              mode: 边本身的常量或计算
            C16:
              line: *id208
              key: E10/case_C16
              mode: 边本身的常量或计算
            C18:
              line: *id209
              key: E10/case_C18
              mode: 边本身的常量或计算
          unused:
            C17: Y.present
    E_physical:
      heading: 33338
      tag: 33340
      fence:
      - 33342
      - 33342
      use: 33345
  Q15:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 80
        - 80
        five:
        - 36
        - 1
        - 0
        - 5
        - 6319303acb34
    kind: MACRO_DEFINITION
    symbol: PCI_HEADER_TYPE_NORMAL
    body_support: []
    actual_T_line:
      lines:
      - 5964
      - 5964
      five:
      - 155
      - 1
      - 0
      - 0
      - b1af0f36d9c5
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E10:
          definition_key: /edge_definitions/E10
          definition_line: *id174
          consumed:
            C01:
              line: *id175
              key: /cells/C01/E10
              mode: 边本身的常量或计算
            C02:
              line: *id176
              key: /cells/C02/E10
              mode: 边本身的常量或计算
            C03:
              line: *id177
              key: /cells/C03/E10
              mode: 边本身的常量或计算
            C04:
              line: *id178
              key: /cells/C04/E10
              mode: 边本身的常量或计算
            C05:
              line: *id179
              key: /cells/C05/E10
              mode: 边本身的常量或计算
            C06:
              line: *id180
              key: /cells/C06/E10
              mode: 边本身的常量或计算
            C07:
              line: *id181
              key: /cells/C07/E10
              mode: 边本身的常量或计算
            C08:
              line: *id182
              key: /cells/C08/E10
              mode: 边本身的常量或计算
            C09:
              line: *id183
              key: /cells/C09/E10
              mode: 边本身的常量或计算
            C10:
              line: *id184
              key: /cells/C10/E10
              mode: 边本身的常量或计算
            C11:
              line: *id185
              key: /cells/C11/E10
              mode: 边本身的常量或计算
            C12:
              line: *id186
              key: /cells/C12/E10
              mode: 边本身的常量或计算
            C13:
              line: *id187
              key: /cells/C13/E10
              mode: 边本身的常量或计算
            C14:
              line: *id188
              key: /cells/C14/E10
              mode: 边本身的常量或计算
            C15:
              line: *id189
              key: /cells/C15/E10
              mode: 边本身的常量或计算
            C16:
              line: *id190
              key: /cells/C16/E10
              mode: 边本身的常量或计算
            C18:
              line: *id191
              key: /cells/C18/E10
              mode: 边本身的常量或计算
          unused:
            C17: Y.present
      B:
        E10:
          definition_key: E10/definition
          definition_line: *id192
          consumed:
            C01:
              line: *id193
              key: E10/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id194
              key: E10/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id195
              key: E10/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id196
              key: E10/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id197
              key: E10/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id198
              key: E10/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id199
              key: E10/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id200
              key: E10/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id201
              key: E10/case_C09
              mode: 边本身的常量或计算
            C10:
              line: *id202
              key: E10/case_C10
              mode: 边本身的常量或计算
            C11:
              line: *id203
              key: E10/case_C11
              mode: 边本身的常量或计算
            C12:
              line: *id204
              key: E10/case_C12
              mode: 边本身的常量或计算
            C13:
              line: *id205
              key: E10/case_C13
              mode: 边本身的常量或计算
            C14:
              line: *id206
              key: E10/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id207
              key: E10/case_C15
              mode: 边本身的常量或计算
            C16:
              line: *id208
              key: E10/case_C16
              mode: 边本身的常量或计算
            C18:
              line: *id209
              key: E10/case_C18
              mode: 边本身的常量或计算
          unused:
            C17: Y.present
    E_physical:
      heading: 33347
      tag: 33349
      fence:
      - 33351
      - 33351
      use: 33354
  Q16:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 81
        - 81
        five:
        - 36
        - 1
        - 0
        - 5
        - 3a9bf7b829a5
    kind: MACRO_DEFINITION
    symbol: PCI_HEADER_TYPE_BRIDGE
    body_support: []
    actual_T_line:
      lines:
      - 5965
      - 5965
      five:
      - 152
      - 1
      - 0
      - 0
      - 05ee07196450
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E10:
          definition_key: /edge_definitions/E10
          definition_line: *id174
          consumed:
            C01:
              line: *id175
              key: /cells/C01/E10
              mode: 边本身的常量或计算
            C02:
              line: *id176
              key: /cells/C02/E10
              mode: 边本身的常量或计算
            C03:
              line: *id177
              key: /cells/C03/E10
              mode: 边本身的常量或计算
            C04:
              line: *id178
              key: /cells/C04/E10
              mode: 边本身的常量或计算
            C05:
              line: *id179
              key: /cells/C05/E10
              mode: 边本身的常量或计算
            C06:
              line: *id180
              key: /cells/C06/E10
              mode: 边本身的常量或计算
            C07:
              line: *id181
              key: /cells/C07/E10
              mode: 边本身的常量或计算
            C08:
              line: *id182
              key: /cells/C08/E10
              mode: 边本身的常量或计算
            C09:
              line: *id183
              key: /cells/C09/E10
              mode: 边本身的常量或计算
            C10:
              line: *id184
              key: /cells/C10/E10
              mode: 边本身的常量或计算
            C11:
              line: *id185
              key: /cells/C11/E10
              mode: 边本身的常量或计算
            C12:
              line: *id186
              key: /cells/C12/E10
              mode: 边本身的常量或计算
            C13:
              line: *id187
              key: /cells/C13/E10
              mode: 边本身的常量或计算
            C14:
              line: *id188
              key: /cells/C14/E10
              mode: 边本身的常量或计算
            C15:
              line: *id189
              key: /cells/C15/E10
              mode: 边本身的常量或计算
            C16:
              line: *id190
              key: /cells/C16/E10
              mode: 边本身的常量或计算
            C18:
              line: *id191
              key: /cells/C18/E10
              mode: 边本身的常量或计算
          unused:
            C17: Y.present
      B:
        E10:
          definition_key: E10/definition
          definition_line: *id192
          consumed:
            C01:
              line: *id193
              key: E10/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id194
              key: E10/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id195
              key: E10/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id196
              key: E10/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id197
              key: E10/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id198
              key: E10/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id199
              key: E10/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id200
              key: E10/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id201
              key: E10/case_C09
              mode: 边本身的常量或计算
            C10:
              line: *id202
              key: E10/case_C10
              mode: 边本身的常量或计算
            C11:
              line: *id203
              key: E10/case_C11
              mode: 边本身的常量或计算
            C12:
              line: *id204
              key: E10/case_C12
              mode: 边本身的常量或计算
            C13:
              line: *id205
              key: E10/case_C13
              mode: 边本身的常量或计算
            C14:
              line: *id206
              key: E10/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id207
              key: E10/case_C15
              mode: 边本身的常量或计算
            C16:
              line: *id208
              key: E10/case_C16
              mode: 边本身的常量或计算
            C18:
              line: *id209
              key: E10/case_C18
              mode: 边本身的常量或计算
          unused:
            C17: Y.present
    E_physical:
      heading: 33356
      tag: 33358
      fence:
      - 33360
      - 33360
      use: 33363
  Q17:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 95
        - 95
        five:
        - 50
        - 1
        - 0
        - 6
        - 2e2ebbadd17a
    kind: MACRO_DEFINITION
    symbol: PCI_BASE_ADDRESS_0
    body_support: []
    actual_T_line:
      lines:
      - 5966
      - 5966
      five:
      - 143
      - 1
      - 0
      - 0
      - c310c69e870d
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E11:
          definition_key: /edge_definitions/E11
          definition_line: *id210
          consumed:
            C02:
              line: *id211
              key: /cells/C02/E11
              mode: 边本身的常量或计算
            C04:
              line: *id212
              key: /cells/C04/E11
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C03: 另一个传统槽定义
            C05: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
      B:
        E11:
          definition_key: E11/definition
          definition_line: *id213
          consumed:
            C02:
              line: *id214
              key: E11/case_C02
              mode: 边本身的常量或计算
            C04:
              line: *id215
              key: E11/case_C04
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C03: 另一个传统槽定义
            C05: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
    E_physical:
      heading: 33365
      tag: 33367
      fence:
      - 33369
      - 33369
      use: 33372
  Q18:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 96
        - 96
        five:
        - 67
        - 1
        - 0
        - 6
        - ca7b1d604367
    kind: MACRO_DEFINITION
    symbol: PCI_BASE_ADDRESS_1
    body_support: []
    actual_T_line:
      lines:
      - 5967
      - 5967
      five:
      - 143
      - 1
      - 0
      - 0
      - 7e5696965609
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E11:
          definition_key: /edge_definitions/E11
          definition_line: *id210
          consumed:
            C06:
              line: *id216
              key: /cells/C06/E11
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C02: 另一个传统槽定义
            C03: 另一个传统槽定义
            C04: 另一个传统槽定义
            C05: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
      B:
        E11:
          definition_key: E11/definition
          definition_line: *id213
          consumed:
            C06:
              line: *id217
              key: E11/case_C06
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C02: 另一个传统槽定义
            C03: 另一个传统槽定义
            C04: 另一个传统槽定义
            C05: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
    E_physical:
      heading: 33374
      tag: 33376
      fence:
      - 33378
      - 33378
      use: 33381
  Q19:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 97
        - 97
        five:
        - 65
        - 1
        - 0
        - 6
        - d88d6522dde4
    kind: MACRO_DEFINITION
    symbol: PCI_BASE_ADDRESS_2
    body_support: []
    actual_T_line:
      lines:
      - 5968
      - 5968
      five:
      - 143
      - 1
      - 0
      - 0
      - 1fec6ad34d54
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E11:
          definition_key: /edge_definitions/E11
          definition_line: *id210
          consumed:
            C01:
              line: *id218
              key: /cells/C01/E11
              mode: 边本身的常量或计算
            C14:
              line: *id219
              key: /cells/C14/E11
              mode: 边本身的常量或计算
            C15:
              line: *id220
              key: /cells/C15/E11
              mode: 边本身的常量或计算
          unused:
            C02: 另一个传统槽定义
            C03: 另一个传统槽定义
            C04: 另一个传统槽定义
            C05: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
      B:
        E11:
          definition_key: E11/definition
          definition_line: *id213
          consumed:
            C01:
              line: *id221
              key: E11/case_C01
              mode: 边本身的常量或计算
            C14:
              line: *id222
              key: E11/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id223
              key: E11/case_C15
              mode: 边本身的常量或计算
          unused:
            C02: 另一个传统槽定义
            C03: 另一个传统槽定义
            C04: 另一个传统槽定义
            C05: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
    E_physical:
      heading: 33383
      tag: 33385
      fence:
      - 33387
      - 33387
      use: 33390
  Q20:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 98
        - 98
        five:
        - 50
        - 1
        - 0
        - 6
        - 63f61ed77789
    kind: MACRO_DEFINITION
    symbol: PCI_BASE_ADDRESS_3
    body_support: []
    actual_T_line:
      lines:
      - 5969
      - 5969
      five:
      - 143
      - 1
      - 0
      - 0
      - 66ce4175d772
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E11:
          definition_key: /edge_definitions/E11
          definition_line: *id210
          consumed:
            C05:
              line: *id224
              key: /cells/C05/E11
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C02: 另一个传统槽定义
            C03: 另一个传统槽定义
            C04: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
      B:
        E11:
          definition_key: E11/definition
          definition_line: *id213
          consumed:
            C05:
              line: *id225
              key: E11/case_C05
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C02: 另一个传统槽定义
            C03: 另一个传统槽定义
            C04: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
    E_physical:
      heading: 33392
      tag: 33394
      fence:
      - 33396
      - 33396
      use: 33399
  Q21:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 99
        - 99
        five:
        - 50
        - 1
        - 0
        - 6
        - d5320f272fb6
    kind: MACRO_DEFINITION
    symbol: PCI_BASE_ADDRESS_4
    body_support: []
    actual_T_line:
      lines:
      - 5970
      - 5970
      five:
      - 143
      - 1
      - 0
      - 0
      - a95fc2bc6d66
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E11:
          definition_key: /edge_definitions/E11
          definition_line: *id210
          consumed:
            C18:
              line: *id226
              key: /cells/C18/E11
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C02: 另一个传统槽定义
            C03: 另一个传统槽定义
            C04: 另一个传统槽定义
            C05: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
      B:
        E11:
          definition_key: E11/definition
          definition_line: *id213
          consumed:
            C18:
              line: *id227
              key: E11/case_C18
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C02: 另一个传统槽定义
            C03: 另一个传统槽定义
            C04: 另一个传统槽定义
            C05: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
    E_physical:
      heading: 33401
      tag: 33403
      fence:
      - 33405
      - 33405
      use: 33408
  Q22:
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 100
        - 100
        five:
        - 50
        - 1
        - 0
        - 6
        - 87904636acee
    kind: MACRO_DEFINITION
    symbol: PCI_BASE_ADDRESS_5
    body_support: []
    actual_T_line:
      lines:
      - 5971
      - 5971
      five:
      - 145
      - 1
      - 0
      - 0
      - 60b875d03e78
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E11:
          definition_key: /edge_definitions/E11
          definition_line: *id210
          consumed:
            C03:
              line: *id228
              key: /cells/C03/E11
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C02: 另一个传统槽定义
            C04: 另一个传统槽定义
            C05: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
      B:
        E11:
          definition_key: E11/definition
          definition_line: *id213
          consumed:
            C03:
              line: *id229
              key: E11/case_C03
              mode: 边本身的常量或计算
          unused:
            C01: 另一个传统槽定义
            C02: 另一个传统槽定义
            C04: 另一个传统槽定义
            C05: 另一个传统槽定义
            C06: 另一个传统槽定义
            C07: idx<slots
            C08: idx<slots
            C09: idx<slots
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: 另一个传统槽定义
            C15: 另一个传统槽定义
            C16: E04
            C17: E10
            C18: 另一个传统槽定义
    E_physical:
      heading: 33410
      tag: 33412
      fence:
      - 33414
      - 33414
      use: 33417
  O01:
    source:
      path: mykernel/drivers/pci/pci.h
      version: a039d9803ade
      blob: 838b762151d2
      five:
      - 28252
      - 822
      - 0
      - 1120
      - ad143ff74cdd
      last:
        lines:
        - 822
        - 822
        five:
        - 27
        - 1
        - 0
        - 0
        - 489a57ee0d9c
      window:
        lines:
        - 615
        - 620
        five:
        - 227
        - 6
        - 0
        - 7
        - 8db7abf4f743
    kind: COMMENT_LOCATION
    symbol: pci_rebar_get_current_size／pci_rebar_set_size／pci_rebar_size_to_bytes
    body_support:
    - path: mykernel/drivers/pci/pci.h
      version: a039d9803ade
      blob: 838b762151d2
      five:
      - 28252
      - 822
      - 0
      - 1120
      - ad143ff74cdd
      last:
        lines:
        - 822
        - 822
        five:
        - 27
        - 1
        - 0
        - 0
        - 489a57ee0d9c
      window:
        lines:
        - 619
        - 619
        five:
        - 33
        - 1
        - 0
        - 2
        - 04327acd9bc1
    actual_T_line:
      lines:
      - 5972
      - 5972
      five:
      - 193
      - 1
      - 0
      - 0
      - 02f55581ada9
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E05:
          definition_key: /edge_definitions/E05
          definition_line: *id122
          consumed:
            C01:
              line: *id123
              key: /cells/C01/E05
              mode: 边本身的常量或计算
            C02:
              line: *id124
              key: /cells/C02/E05
              mode: 边本身的常量或计算
            C03:
              line: *id125
              key: /cells/C03/E05
              mode: 边本身的常量或计算
            C04:
              line: *id126
              key: /cells/C04/E05
              mode: 边本身的常量或计算
            C05:
              line: *id127
              key: /cells/C05/E05
              mode: 边本身的常量或计算
            C06:
              line: *id128
              key: /cells/C06/E05
              mode: 边本身的常量或计算
            C07:
              line: *id129
              key: /cells/C07/E05
              mode: 边本身的常量或计算
            C08:
              line: *id130
              key: /cells/C08/E05
              mode: 边本身的常量或计算
            C09:
              line: *id131
              key: /cells/C09/E05
              mode: 边本身的常量或计算
            C14:
              line: *id132
              key: /cells/C14/E05
              mode: 边本身的常量或计算
            C15:
              line: *id133
              key: /cells/C15/E05
              mode: 边本身的常量或计算
            C17:
              line: *id134
              key: /cells/C17/E05
              mode: 边本身的常量或计算
            C18:
              line: *id135
              key: /cells/C18/E05
              mode: 边本身的常量或计算
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
      B:
        E05:
          definition_key: E05/definition
          definition_line: *id148
          consumed:
            C01:
              line: *id149
              key: E05/case_C01
              mode: 边本身的常量或计算
            C02:
              line: *id150
              key: E05/case_C02
              mode: 边本身的常量或计算
            C03:
              line: *id151
              key: E05/case_C03
              mode: 边本身的常量或计算
            C04:
              line: *id152
              key: E05/case_C04
              mode: 边本身的常量或计算
            C05:
              line: *id153
              key: E05/case_C05
              mode: 边本身的常量或计算
            C06:
              line: *id154
              key: E05/case_C06
              mode: 边本身的常量或计算
            C07:
              line: *id155
              key: E05/case_C07
              mode: 边本身的常量或计算
            C08:
              line: *id156
              key: E05/case_C08
              mode: 边本身的常量或计算
            C09:
              line: *id157
              key: E05/case_C09
              mode: 边本身的常量或计算
            C14:
              line: *id158
              key: E05/case_C14
              mode: 边本身的常量或计算
            C15:
              line: *id159
              key: E05/case_C15
              mode: 边本身的常量或计算
            C17:
              line: *id160
              key: E05/case_C17
              mode: 边本身的常量或计算
            C18:
              line: *id161
              key: E05/case_C18
              mode: 边本身的常量或计算
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C16: E04
    E_physical:
      heading: 33419
      tag: null
      fence:
      - 33422
      - 33427
      use: 33430
  O02:
    source:
      path: mykernel/include/linux/device/pci.h
      version: a039d9803ade
      blob: ea7f708f9879
      five:
      - 105777
      - 2815
      - 0
      - 5672
      - 775cc51862f7
      last:
        lines:
        - 2815
        - 2815
        five:
        - 25
        - 1
        - 0
        - 0
        - 7ca1a1370ee2
      window:
        lines:
        - 1505
        - 1514
        five:
        - 363
        - 10
        - 0
        - 11
        - 4a2af8e89ed9
    kind: COMMENT_LOCATION
    symbol: pci_rebar_bytes_to_size／pci_rebar_get_possible_sizes／pci_resize_resource
    body_support:
    - path: mykernel/include/linux/device/pci.h
      version: a039d9803ade
      blob: ea7f708f9879
      five:
      - 105777
      - 2815
      - 0
      - 5672
      - 775cc51862f7
      last:
        lines:
        - 2815
        - 2815
        five:
        - 25
        - 1
        - 0
        - 0
        - 7ca1a1370ee2
      window:
        lines:
        - 1507
        - 1507
        five:
        - 40
        - 1
        - 0
        - 2
        - 46ff5d832483
    - path: mykernel/include/linux/device/pci.h
      version: a039d9803ade
      blob: ea7f708f9879
      five:
      - 105777
      - 2815
      - 0
      - 5672
      - 775cc51862f7
      last:
        lines:
        - 2815
        - 2815
        five:
        - 25
        - 1
        - 0
        - 0
        - 7ca1a1370ee2
      window:
        lines:
        - 1510
        - 1510
        five:
        - 40
        - 1
        - 0
        - 2
        - 78e174b808da
    actual_T_line:
      lines:
      - 5973
      - 5973
      five:
      - 239
      - 1
      - 0
      - 0
      - 030ecf660572
    method: 指定定义窗或注释窗逐字重新取值
    A_B_uses:
      A:
        E07:
          definition_key: /edge_definitions/E07
          definition_line:
            lines:
            - 1159
            - 1159
            five:
            - 203
            - 1
            - 0
            - 0
            - ed35747bf1bd
          consumed:
            C01:
              line:
                lines:
                - 1173
                - 1173
                five:
                - 1038
                - 1
                - 0
                - 0
                - e997946c5063
              key: /cells/C01/E07
              mode: 边本身的常量或计算
            C02:
              line:
                lines:
                - 1186
                - 1186
                five:
                - 1002
                - 1
                - 0
                - 0
                - a38e916e78ae
              key: /cells/C02/E07
              mode: 边本身的常量或计算
            C03:
              line:
                lines:
                - 1199
                - 1199
                five:
                - 1070
                - 1
                - 0
                - 0
                - 8aa7fb005a4b
              key: /cells/C03/E07
              mode: 边本身的常量或计算
            C04:
              line:
                lines:
                - 1212
                - 1212
                five:
                - 1076
                - 1
                - 0
                - 0
                - 1756fba44d6c
              key: /cells/C04/E07
              mode: 边本身的常量或计算
            C05:
              line:
                lines:
                - 1225
                - 1225
                five:
                - 1044
                - 1
                - 0
                - 0
                - 4f6202822fdb
              key: /cells/C05/E07
              mode: 边本身的常量或计算
            C06:
              line:
                lines:
                - 1238
                - 1238
                five:
                - 1038
                - 1
                - 0
                - 0
                - 3693ec7df4fe
              key: /cells/C06/E07
              mode: 边本身的常量或计算
            C07:
              line:
                lines:
                - 1251
                - 1251
                five:
                - 1038
                - 1
                - 0
                - 0
                - 0eec2a4e4e1f
              key: /cells/C07/E07
              mode: 边本身的常量或计算
            C08:
              line:
                lines:
                - 1264
                - 1264
                five:
                - 1038
                - 1
                - 0
                - 0
                - 63e635ae23a8
              key: /cells/C08/E07
              mode: 边本身的常量或计算
            C09:
              line:
                lines:
                - 1277
                - 1277
                five:
                - 1038
                - 1
                - 0
                - 0
                - e87cc717c704
              key: /cells/C09/E07
              mode: 边本身的常量或计算
            C10:
              line:
                lines:
                - 1290
                - 1290
                five:
                - 1038
                - 1
                - 0
                - 0
                - 9782ba8c6d16
              key: /cells/C10/E07
              mode: 边本身的常量或计算
            C11:
              line:
                lines:
                - 1303
                - 1303
                five:
                - 1038
                - 1
                - 0
                - 0
                - 590c167eb481
              key: /cells/C11/E07
              mode: 边本身的常量或计算
            C12:
              line:
                lines:
                - 1316
                - 1316
                five:
                - 1038
                - 1
                - 0
                - 0
                - b8fb460a1cdf
              key: /cells/C12/E07
              mode: 边本身的常量或计算
            C13:
              line:
                lines:
                - 1329
                - 1329
                five:
                - 1038
                - 1
                - 0
                - 0
                - 2bb9563a316a
              key: /cells/C13/E07
              mode: 边本身的常量或计算
            C15:
              line:
                lines:
                - 1355
                - 1355
                five:
                - 1038
                - 1
                - 0
                - 0
                - 0c83abac76c6
              key: /cells/C15/E07
              mode: 边本身的常量或计算
            C16:
              line:
                lines:
                - 1368
                - 1368
                five:
                - 1038
                - 1
                - 0
                - 0
                - aec5ed597d3d
              key: /cells/C16/E07
              mode: 边本身的常量或计算
            C17:
              line:
                lines:
                - 1381
                - 1381
                five:
                - 1038
                - 1
                - 0
                - 0
                - 7ae110f1d6a8
              key: /cells/C17/E07
              mode: 边本身的常量或计算
          unused:
            C14: req.domain
            C18: req.present
        E08:
          definition_key: /edge_definitions/E08
          definition_line: *id230
          consumed:
            C01:
              line: *id231
              key: /cells/C01/E08
              mode: 经 E07 请求输出关联
            C02:
              line: *id232
              key: /cells/C02/E08
              mode: 经 E07 请求输出关联
            C03:
              line: *id233
              key: /cells/C03/E08
              mode: 经 E07 请求输出关联
            C04:
              line: *id234
              key: /cells/C04/E08
              mode: 经 E07 请求输出关联
            C05:
              line: *id235
              key: /cells/C05/E08
              mode: 经 E07 请求输出关联
            C06:
              line: *id236
              key: /cells/C06/E08
              mode: 经 E07 请求输出关联
            C07:
              line: *id237
              key: /cells/C07/E08
              mode: 经 E07 请求输出关联
            C08:
              line: *id238
              key: /cells/C08/E08
              mode: 经 E07 请求输出关联
            C09:
              line: *id239
              key: /cells/C09/E08
              mode: 经 E07 请求输出关联
            C10:
              line: *id240
              key: /cells/C10/E08
              mode: 经 E07 请求输出关联
            C16:
              line: *id241
              key: /cells/C16/E08
              mode: 经 E07 请求输出关联
            C17:
              line: *id242
              key: /cells/C17/E08
              mode: 经 E07 请求输出关联
          unused:
            C11: E03
            C12: E03
            C13: E03
            C14: E07
            C15: E03
            C18: E07
        E09:
          definition_key: /edge_definitions/E09
          definition_line: *id136
          consumed:
            C01:
              line: *id137
              key: /cells/C01/E09
              mode: 经 E07 请求输出关联
            C02:
              line: *id138
              key: /cells/C02/E09
              mode: 经 E07 请求输出关联
            C03:
              line: *id139
              key: /cells/C03/E09
              mode: 经 E07 请求输出关联
            C04:
              line: *id140
              key: /cells/C04/E09
              mode: 经 E07 请求输出关联
            C05:
              line: *id141
              key: /cells/C05/E09
              mode: 经 E07 请求输出关联
            C06:
              line: *id142
              key: /cells/C06/E09
              mode: 经 E07 请求输出关联
            C07:
              line: *id143
              key: /cells/C07/E09
              mode: 经 E07 请求输出关联
            C08:
              line: *id144
              key: /cells/C08/E09
              mode: 经 E07 请求输出关联
            C09:
              line: *id145
              key: /cells/C09/E09
              mode: 经 E07 请求输出关联
            C15:
              line: *id146
              key: /cells/C15/E09
              mode: 经 E07 请求输出关联
            C17:
              line: *id147
              key: /cells/C17/E09
              mode: 经 E07 请求输出关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: E07
            C16: E04
            C18: E07
      B:
        E07:
          definition_key: E07/definition
          definition_line:
            lines:
            - 1269
            - 1269
            five:
            - 266
            - 1
            - 0
            - 0
            - ebdf7125c65a
          consumed:
            C01:
              line:
                lines:
                - 1270
                - 1270
                five:
                - 1219
                - 1
                - 0
                - 0
                - 33e9bef5d588
              key: E07/case_C01
              mode: 边本身的常量或计算
            C02:
              line:
                lines:
                - 1271
                - 1271
                five:
                - 1183
                - 1
                - 0
                - 0
                - 476da25f101e
              key: E07/case_C02
              mode: 边本身的常量或计算
            C03:
              line:
                lines:
                - 1272
                - 1272
                five:
                - 1251
                - 1
                - 0
                - 0
                - 1634ab77aec3
              key: E07/case_C03
              mode: 边本身的常量或计算
            C04:
              line:
                lines:
                - 1273
                - 1273
                five:
                - 1257
                - 1
                - 0
                - 0
                - 0039d14b08f0
              key: E07/case_C04
              mode: 边本身的常量或计算
            C05:
              line:
                lines:
                - 1274
                - 1274
                five:
                - 1225
                - 1
                - 0
                - 0
                - 750e11645aba
              key: E07/case_C05
              mode: 边本身的常量或计算
            C06:
              line:
                lines:
                - 1275
                - 1275
                five:
                - 1219
                - 1
                - 0
                - 0
                - 88fb09ec389b
              key: E07/case_C06
              mode: 边本身的常量或计算
            C07:
              line:
                lines:
                - 1276
                - 1276
                five:
                - 1219
                - 1
                - 0
                - 0
                - 9e066bdc6250
              key: E07/case_C07
              mode: 边本身的常量或计算
            C08:
              line:
                lines:
                - 1277
                - 1277
                five:
                - 1219
                - 1
                - 0
                - 0
                - e4e7560dace0
              key: E07/case_C08
              mode: 边本身的常量或计算
            C09:
              line:
                lines:
                - 1278
                - 1278
                five:
                - 1219
                - 1
                - 0
                - 0
                - 3b5393a92f96
              key: E07/case_C09
              mode: 边本身的常量或计算
            C10:
              line:
                lines:
                - 1279
                - 1279
                five:
                - 1219
                - 1
                - 0
                - 0
                - 9402cffaa055
              key: E07/case_C10
              mode: 边本身的常量或计算
            C11:
              line:
                lines:
                - 1280
                - 1280
                five:
                - 1219
                - 1
                - 0
                - 0
                - f8cc2071e9bc
              key: E07/case_C11
              mode: 边本身的常量或计算
            C12:
              line:
                lines:
                - 1281
                - 1281
                five:
                - 1219
                - 1
                - 0
                - 0
                - ebcee8735670
              key: E07/case_C12
              mode: 边本身的常量或计算
            C13:
              line:
                lines:
                - 1282
                - 1282
                five:
                - 1219
                - 1
                - 0
                - 0
                - 96b8c5e63ab4
              key: E07/case_C13
              mode: 边本身的常量或计算
            C15:
              line:
                lines:
                - 1284
                - 1284
                five:
                - 1219
                - 1
                - 0
                - 0
                - ca2859affc0c
              key: E07/case_C15
              mode: 边本身的常量或计算
            C16:
              line:
                lines:
                - 1285
                - 1285
                five:
                - 1219
                - 1
                - 0
                - 0
                - eac2c12bc65f
              key: E07/case_C16
              mode: 边本身的常量或计算
            C17:
              line:
                lines:
                - 1286
                - 1286
                five:
                - 1219
                - 1
                - 0
                - 0
                - 42cb04a011d5
              key: E07/case_C17
              mode: 边本身的常量或计算
          unused:
            C14: req.domain
            C18: req.present
        E08:
          definition_key: E08/definition
          definition_line: *id243
          consumed:
            C01:
              line: *id244
              key: E08/case_C01
              mode: 经 E07 请求输出关联
            C02:
              line: *id245
              key: E08/case_C02
              mode: 经 E07 请求输出关联
            C03:
              line: *id246
              key: E08/case_C03
              mode: 经 E07 请求输出关联
            C04:
              line: *id247
              key: E08/case_C04
              mode: 经 E07 请求输出关联
            C05:
              line: *id248
              key: E08/case_C05
              mode: 经 E07 请求输出关联
            C06:
              line: *id249
              key: E08/case_C06
              mode: 经 E07 请求输出关联
            C07:
              line: *id250
              key: E08/case_C07
              mode: 经 E07 请求输出关联
            C08:
              line: *id251
              key: E08/case_C08
              mode: 经 E07 请求输出关联
            C09:
              line: *id252
              key: E08/case_C09
              mode: 经 E07 请求输出关联
            C10:
              line: *id253
              key: E08/case_C10
              mode: 经 E07 请求输出关联
            C16:
              line: *id254
              key: E08/case_C16
              mode: 经 E07 请求输出关联
            C17:
              line: *id255
              key: E08/case_C17
              mode: 经 E07 请求输出关联
          unused:
            C11: E03
            C12: E03
            C13: E03
            C14: E07
            C15: E03
            C18: E07
        E09:
          definition_key: E09/definition
          definition_line: *id162
          consumed:
            C01:
              line: *id163
              key: E09/case_C01
              mode: 经 E07 请求输出关联
            C02:
              line: *id164
              key: E09/case_C02
              mode: 经 E07 请求输出关联
            C03:
              line: *id165
              key: E09/case_C03
              mode: 经 E07 请求输出关联
            C04:
              line: *id166
              key: E09/case_C04
              mode: 经 E07 请求输出关联
            C05:
              line: *id167
              key: E09/case_C05
              mode: 经 E07 请求输出关联
            C06:
              line: *id168
              key: E09/case_C06
              mode: 经 E07 请求输出关联
            C07:
              line: *id169
              key: E09/case_C07
              mode: 经 E07 请求输出关联
            C08:
              line: *id170
              key: E09/case_C08
              mode: 经 E07 请求输出关联
            C09:
              line: *id171
              key: E09/case_C09
              mode: 经 E07 请求输出关联
            C15:
              line: *id172
              key: E09/case_C15
              mode: 经 E07 请求输出关联
            C17:
              line: *id173
              key: E09/case_C17
              mode: 经 E07 请求输出关联
          unused:
            C10: E04
            C11: E04
            C12: E04
            C13: E04
            C14: E07
            C16: E04
            C18: E07
    E_physical:
      heading: 33432
      tag: null
      fence:
      - 33435
      - 33444
      use: 33447
---
# 第 249 批原文证据

22 个引用槽均为单行宏定义。两个换算原窗来自注释，列入普通定位。模型只使用给定原字和普通数值。
以下每个槽的源坐标、可复开 T 行、A/B 边、案格实际属性和物理签名同时登记。

### Q01 PCI_EXT_CAP_ID

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_ID]
```c
	#define PCI_EXT_CAP_ID(header)		(header & 0x0000ffff)
```

mykernel/include/uapi/asm-generic/pci_regs.h L704–704，含尾 efa5b88867b2。用于 E01。

### Q02 PCI_EXT_CAP_VER

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_VER]
```c
	#define PCI_EXT_CAP_VER(header)		((header >> 16) & 0xf)
```

mykernel/include/uapi/asm-generic/pci_regs.h L705–705，含尾 8cda69b75d62。用于 E01。

### Q03 PCI_EXT_CAP_NEXT

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_NEXT]
```c
	#define PCI_EXT_CAP_NEXT(header)	((header >> 20) & 0xffc)
```

mykernel/include/uapi/asm-generic/pci_regs.h L706–706，含尾 68b5e0b14bcd。用于 E01。

### Q04 PCI_EXT_CAP_ID_REBAR

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_ID_REBAR]
```c
	#define PCI_EXT_CAP_ID_REBAR	0x15	/* Resizable BAR */
```

mykernel/include/uapi/asm-generic/pci_regs.h L728–728，含尾 9fa19e9f9b1c。用于 E02。

### Q05 PCI_REBAR_CAP

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_REBAR_CAP]
```c
	#define PCI_REBAR_CAP		4	/* capability register */
```

mykernel/include/uapi/asm-generic/pci_regs.h L1003–1003，含尾 364cba938e7c。用于 E03。

### Q06 PCI_REBAR_CAP_SIZES

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_REBAR_CAP_SIZES]
```c
	#define  PCI_REBAR_CAP_SIZES		0x00FFFFF0  /* supported BAR sizes */
```

mykernel/include/uapi/asm-generic/pci_regs.h L1004–1004，含尾 907ccc232c9c。用于 E03/E06/E08。

### Q07 PCI_REBAR_CTRL

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_REBAR_CTRL]
```c
	#define PCI_REBAR_CTRL		8	/* control register */
```

mykernel/include/uapi/asm-generic/pci_regs.h L1005–1005，含尾 0ccb43d156a8。用于 E04。

### Q08 PCI_REBAR_CTRL_BAR_IDX

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_REBAR_CTRL_BAR_IDX]
```c
	#define  PCI_REBAR_CTRL_BAR_IDX		0x00000007  /* BAR index */
```

mykernel/include/uapi/asm-generic/pci_regs.h L1006–1006，含尾 d4c97c579f58。用于 E04/E11。

### Q09 PCI_REBAR_CTRL_NBAR_MASK

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_REBAR_CTRL_NBAR_MASK]
```c
	#define  PCI_REBAR_CTRL_NBAR_MASK	0x000000E0  /* # of resizable BARs */
```

mykernel/include/uapi/asm-generic/pci_regs.h L1007–1007，含尾 c454fc86c591。用于 E04。

### Q10 PCI_REBAR_CTRL_NBAR_SHIFT

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_REBAR_CTRL_NBAR_SHIFT]
```c
	#define  PCI_REBAR_CTRL_NBAR_SHIFT	5	    /* shift for # of BARs */
```

mykernel/include/uapi/asm-generic/pci_regs.h L1008–1008，含尾 c8962ae1b7b1。用于 E04。

### Q11 PCI_REBAR_CTRL_BAR_SIZE

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_REBAR_CTRL_BAR_SIZE]
```c
	#define  PCI_REBAR_CTRL_BAR_SIZE	0x00001F00  /* BAR size */
```

mykernel/include/uapi/asm-generic/pci_regs.h L1009–1009，含尾 ca28e6bd4262。用于 E04/E05/E06/E09。

### Q12 PCI_REBAR_CTRL_BAR_SHIFT

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_REBAR_CTRL_BAR_SHIFT]
```c
	#define  PCI_REBAR_CTRL_BAR_SHIFT	8	    /* shift for BAR size */
```

mykernel/include/uapi/asm-generic/pci_regs.h L1010–1010，含尾 17ce9c498d93。用于 E04/E05/E06/E09。

### Q13 PCI_HEADER_TYPE

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_HEADER_TYPE]
```c
	#define PCI_HEADER_TYPE				0x0e	/* 8 bits */
```

mykernel/include/uapi/asm-generic/pci_regs.h L78–78，含尾 c8c21370b9cc。用于 E10。

### Q14 PCI_HEADER_TYPE_MASK

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_HEADER_TYPE_MASK]
```c
	#define		PCI_HEADER_TYPE_MASK		0x7f
```

mykernel/include/uapi/asm-generic/pci_regs.h L79–79，含尾 86d10b4749c3。用于 E10。

### Q15 PCI_HEADER_TYPE_NORMAL

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_HEADER_TYPE_NORMAL]
```c
	#define		PCI_HEADER_TYPE_NORMAL		0
```

mykernel/include/uapi/asm-generic/pci_regs.h L80–80，含尾 6319303acb34。用于 E10。

### Q16 PCI_HEADER_TYPE_BRIDGE

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_HEADER_TYPE_BRIDGE]
```c
	#define		PCI_HEADER_TYPE_BRIDGE		1
```

mykernel/include/uapi/asm-generic/pci_regs.h L81–81，含尾 3a9bf7b829a5。用于 E10。

### Q17 PCI_BASE_ADDRESS_0

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_BASE_ADDRESS_0]
```c
	#define PCI_BASE_ADDRESS_0				0x10	/* 32 bits */
```

mykernel/include/uapi/asm-generic/pci_regs.h L95–95，含尾 2e2ebbadd17a。用于 E11。

### Q18 PCI_BASE_ADDRESS_1

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_BASE_ADDRESS_1]
```c
	#define PCI_BASE_ADDRESS_1				0x14	/* 32 bits [htype 0,1 only] */
```

mykernel/include/uapi/asm-generic/pci_regs.h L96–96，含尾 ca7b1d604367。用于 E11。

### Q19 PCI_BASE_ADDRESS_2

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_BASE_ADDRESS_2]
```c
	#define PCI_BASE_ADDRESS_2				0x18	/* 32 bits [htype 0 only] */
```

mykernel/include/uapi/asm-generic/pci_regs.h L97–97，含尾 d88d6522dde4。用于 E11。

### Q20 PCI_BASE_ADDRESS_3

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_BASE_ADDRESS_3]
```c
	#define PCI_BASE_ADDRESS_3				0x1c	/* 32 bits */
```

mykernel/include/uapi/asm-generic/pci_regs.h L98–98，含尾 63f61ed77789。用于 E11。

### Q21 PCI_BASE_ADDRESS_4

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_BASE_ADDRESS_4]
```c
	#define PCI_BASE_ADDRESS_4				0x20	/* 32 bits */
```

mykernel/include/uapi/asm-generic/pci_regs.h L99–99，含尾 d5320f272fb6。用于 E11。

### Q22 PCI_BASE_ADDRESS_5

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_BASE_ADDRESS_5]
```c
	#define PCI_BASE_ADDRESS_5				0x24	/* 32 bits */
```

mykernel/include/uapi/asm-generic/pci_regs.h L100–100，含尾 87904636acee。用于 E11。

### O01 pci_rebar_get_current_size／pci_rebar_set_size／pci_rebar_size_to_bytes

```text
	// int pci_rebar_get_current_size(pci_dev_s *pdev, int bar);
	// int pci_rebar_set_size(pci_dev_s *pdev, int bar, int size);
	// static inline u64 pci_rebar_size_to_bytes(int size)
	// {
	// 	return 1ULL << (size + 20);
	// }
```

mykernel/drivers/pci/pci.h L615–620，含尾 8db7abf4f743。用于 E05。 L619 的式子在 E05 用于纸面字节数。

### O02 pci_rebar_bytes_to_size／pci_rebar_get_possible_sizes／pci_resize_resource

```text
	// static inline int pci_rebar_bytes_to_size(u64 bytes)
	// {
	// 	bytes = roundup_pow_of_two(bytes);

	// 	/* Return BAR size as defined in the resizable BAR specification */
	// 	return max(ilog2(bytes), 20) - 20;
	// }

	// u32 pci_rebar_get_possible_sizes(pci_dev_s *pdev, int bar);
	// int __must_check pci_resize_resource(pci_dev_s *dev, int i, int size);
```

mykernel/include/linux/device/pci.h L1505–1514，含尾 4a2af8e89ed9。用于 E07/E08/E09。 L1507 给向上取整，L1510 给下限和减量，E07 直接消费。

## 三个固定版本的整词记录

各版本各有 32 行命中。22 处为宏定义。probe.c L96 的活动调用以 PCI_HEADER_TYPE 作寄存器偏移。两个换算助手的名称各出现在一处注释体，另外四个 REBAR 接口名称在注释声明中。普通头条件还有三个注释命中。具体原行在本件来源记录。

## 旧 Q27 与两个独立取件

旧 Q27 的定义对象在 vfat_dir_inode_operations 的文件作用域。边界 L199–209，选取的 L199–203 证明 create、lookup、mkdir 的指针绑定。三个绑定保留；普通定位与正式定义体资格独立。

证据件本人从具名采纳原档取得 L8 和 L19–23，保全每个原键和值。完成这次原取后才复开已签的 D，以六个原行各自消费、合窗和 29 个旧槽核对。248 停笔的历史口径可由该件所引的自检和作者回执回取。

| 原行 | 原键 | 含尾短签 | 本件用途 | D 实际行 |
| --- | --- | --- | --- | --- |
| 8 | /recheck_p6 | 05387254c1ba | 采用的原独审计数，单列 29/28/1。 | [130157,130157] |
| 19 | /public_summary | c67f6d61f2c7 | 由公开摘要核旧正式退回、两图结果和独审分母。 | [130158,130158] |
| 20 | /adoption_text | c31cdcc74160 | 从具名采纳原话核 Q27 普通定位及两笔分别待补。 | [130159,130159] |
| 21 | /open_questions | a013891ae4dd | 保全实际数组的顺序及起始语法。 | [130160,130160] |
| 22 | /open_questions/0 | b0bb5cf5bab3 | 保留 Q27 及传播更正条件。 | [130161,130161] |
| 23 | /open_questions/1 | c39be8ebeb2f | 独立追溯 D00-247 的单员 false。 | [130162,130162] |

## 样本与分母

四案两图各 48 格，两个通道各 38 格有值、10 格缺席、38 个事件。该取样在本件签署前实际重新打开。完整结构、实际边定义及案格签名见本件头。

本批 22/22/0、2 普通窗。247 作者 29/29/0、独审历史 29/28/1、正式子集 28/28/0。248 独审 36/36/0 加一普通窗。完整本地 P9、项目运行及真实设备观察均为 NOT_RUN。

作者 MYOS2-LEAD-002-CODEX-EXEC-109 · 01a2b86e-3da8-7441-830b-24441adb3fbe · 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e · gpt-6.2-sol / max · UNATTESTED · 2026-12-28T01:20:01.588543+08:00。
