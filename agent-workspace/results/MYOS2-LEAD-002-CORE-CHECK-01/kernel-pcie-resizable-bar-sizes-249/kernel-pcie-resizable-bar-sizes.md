---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249
batch: 249
record_type: pcie_resizable_bar_sizes_report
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
signed_at: '2026-12-28T01:18:25.238481+08:00'
P13:
  native: &id001
    ordinal: 569
    physical: 570
    utc: '2026-12-27T17:18:24.167Z'
    sha256_short12: 7c6588346930
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 417128
  - 413669
  - 0
  - 166
  - 46
  - 417294
  total:
  - 24355483
  - 23936986
  - 0
  - 55721
  - 10113
  - 24411204
  peak_input: 417128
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
P6_count: 0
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
    ordinal: 562
    physical: 563
    utc: '2026-12-27T17:18:17.902Z'
    sha256_short12: 03354837b176
  short12: c720b0d66c76
  stage: T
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
  read_at: '2026-12-28T01:18:17.889733+08:00'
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
source_index:
  Q01:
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
  Q02:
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
  Q03:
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
  Q04:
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
  Q05:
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
  Q06:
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
  Q07:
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
  Q08:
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
  Q09:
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
  Q10:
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
  Q11:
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
  Q12:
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
  Q13:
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
  Q14:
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
  Q15:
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
  Q16:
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
  Q17:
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
  Q18:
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
  Q19:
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
  Q20:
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
  Q21:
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
  Q22:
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
  O01:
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
  O02:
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
historical_P6:
  current: 22/22/0
  ordinary: 2
  author_247: 29/29/0
  review_247: 29/28/1
  formal_247: 28/28/0
  review_248: 36/36/0
  ordinary_248: 1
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
D_used_keys:
- /R247_01/slots
- /R247_01/adoption247/direct
- /historical_prior_evidence
graph_totals:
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
latest_document_pending:
  member: R247-01
  old_state: OPEN
  author_action: DOCUMENTATION_CORRECTION_CANDIDATE
  independent_review: PENDING
  collection: D00-247
  current_member: false
---
# PCIe 可调整 BAR 的支持尺寸、当前选择与传统槽位

18 案以同一功能的固定字值分别求支持码、当前字节数和请求码，再按头型定位所选传统 BAR。两路复开各 216 格，158 格有值，58 格缺席，158 个事件。四案各 48/38/10/38。

当前码和请求码相等时，支持位仍可能清零或超出掩码。传统槽坐标只定位一个配置 DWORD。设备的实际大小采用、调整结果、搭档角色、分配及映射依原证。

## 九个状态量与逐案口径

H 为扩展头，C 与 T 是 b+4、b+8 的第一对 DWORD，Y 是传统配置头的 0x0e 字节，Z 位于 E11 输出的同一功能和坐标。按先完整宽度、再权属和值的次序读题值。任何缺席在实际格列首停、最早原因、已到前提和未访后缀。

E03 将能力掩码右移四位成为 20 位集合。E04 给索引 idx、数量原码 nraw 和当前码 s。数量字段只取原码。V 注释把当前码换为 2^(20+s) 字节；P 注释给请求向上取整至二的幂并把指数以 20 为底限后减 20。

码范围内分别给 SET 或 CLEAR；20–31 用 OUTSIDE_MASK。无相应输入时该查询缺席。E09 的相等判断独立于两次支持查询。E10 分别给头型 0 的六槽、1 的两槽、其他的零槽。E11 之后仍需读到完整 Z。

## 各案结果

| 案 | 四数 | 说明 | 直接首停 |
| --- | --- | --- | --- |
| C01 | 12/12/0/12 | 当前码和请求码都是 2。支持 0、2、6，两个查询为 SET。F0 的槽偏移 0x18。 | {} |
| C02 | 12/12/0/12 | 空支持集合和零控制仍是有效输出。请求 1 B 向上取整仍为 1 B，码按底限为 0。两个查询均为 CLEAR，槽原字 0 产生事件。 | {} |
| C03 | 12/12/0/12 | C 高位边界保留码 19，T 给索引 5、数量原码 7 和当前码 19。两次查询 SET，F0 位置 0x24。 | {} |
| C04 | 12/12/0/12 | 支持位 0 至 19 全置位，目前码及请求码均为 20。E06/E08 超出掩码覆盖，E09 仍为 true。 | {} |
| C05 | 12/12/0/12 | 当前码 0 为 SET，请求码 4 为 CLEAR。E09 的 false 是有型结果，F0 传统偏移 0x1c。 | {} |
| C06 | 12/12/0/12 | F1 采用桥头两槽，索引 1 选择 0x14，原字 0x12345000 归 F1。 | {} |
| C07 | 12/10/2/10 | 桥只有两槽。索引 2 在 E11 停止，E12 传递同一最早原因。两个码仍有效。 | {"E11":"idx<slots → E11"} |
| C08 | 12/10/2/10 | 索引 7 越过普通头六槽范围。E11 停，E12 无原字。 | {"E11":"idx<slots → E11"} |
| C09 | 12/10/2/10 | 头型 2 在本模型给零槽，E11 拒绝索引 2。 | {"E11":"idx<slots → E11"} |
| C10 | 12/6/6/6 | T 仅前两字节位于配置范围，E04 停在宽度。能力 C 完整，E08 独立给 SET。 | {"E04":"T.width → E04"} |
| C11 | 12/4/8/4 | C 仅前两字节在范围。T 起点 0x188 也在范围之外。E07 和 E10 分别仍成立。 | {"E03":"C.width → E03","E04":"T.width → E04"} |
| C12 | 12/3/9/3 | H 的 ID 为 0x0002，E02 拒绝。E01 的头内容及独立的请求、头型仍有值。 | {"E02":"id=REBAR → E02"} |
| C13 | 12/2/10/2 | H 宽够、题值缺席，E01 停在见证。请求与头型仍各自有值。 | {"E01":"H.present → E01"} |
| C14 | 12/9/3/9 | 字节请求 0 通过存在性，止于请求域；当前码和槽分支可继续。 | {"E07":"req.domain → E07"} |
| C15 | 12/9/3/9 | C 缺原字。E06/E08 的首个前提均缺，E09 仍独立得相等。 | {"E03":"C.present → E03"} |
| C16 | 12/6/6/6 | T 缺原字。E08 仍给 SET，E11 止于所需 E04。头型由 Y 独立成立。 | {"E04":"T.present → E04"} |
| C17 | 12/9/3/9 | Y 宽够但无题值，E10 停在见证。E12 在槽前提停止，未尝试读 Z。 | {"E10":"Y.present → E10"} |
| C18 | 12/8/4/8 | T 在 0x30c 恰好结束。码 31 给 2^51 B，E06 超出掩码。请求缺席。F0 传统槽 0x20 已定位，Z 缺见证。 | {"E07":"req.present → E07","E12":"Z.present → E12"} |

## 各边及本件所取原行

| 边 | 实际方向 | 格/有值/缺席/事件 | 作用 |
| --- | --- | --- | --- |
| E01 | H → header | 18/17/1/17 | H & 0xffff；(H >> 16) & 0xf；(H >> 20) & 0xffc |
| E02 | header → base | 18/16/2/16 | id == 0x15；保留 b 和 F |
| E03 | base → supported | 18/14/4/14 | b+4；(C & 0x00fffff0) >> 4；以最低位为码零 |
| E04 | base → control | 18/13/5/13 | b+8；T & 0x7；(T & 0xe0) >> 5；(T & 0x1f00) >> 8 |
| E05 | control → current_bytes | 18/13/5/13 | 2^(20+s) |
| E06 | supported → current_membership | 18/12/6/12 | 检查 s 是否在位图 0–19 内，再查该位 |
| E07 | req → requested | 18/16/2/16 | ceil_pow2(req)；max(log2(ceil_bytes),20)−20 |
| E08 | supported → request_membership | 18/12/6/12 | 检查 k 是否在位图 0–19 内，再查该位 |
| E09 | control → codes_equal | 18/11/7/11 | s == k |
| E10 | Y → layout | 18/17/1/17 | Y & 0x7f；头型 0/1/其他 分别给 6/2/0 |
| E11 | control → slot | 18/9/9/9 | idx 通过槽数检查后，在传统头选择对应偏移 |
| E12 | slot → word | 18/8/10/8 | 取选中 F 和偏移处的一个完整双字，来源为合同 E12 |

## 逐槽原件、结果和图读数

- Q01 **PCI_EXT_CAP_ID** · mykernel/include/uapi/asm-generic/pci_regs.h L704–704／efa5b88867b2 · E01 · 读 H 的低 16 位标识。
- Q02 **PCI_EXT_CAP_VER** · mykernel/include/uapi/asm-generic/pci_regs.h L705–705／8cda69b75d62 · E01 · 取 H 的第 16 至 19 位版本。
- Q03 **PCI_EXT_CAP_NEXT** · mykernel/include/uapi/asm-generic/pci_regs.h L706–706／68b5e0b14bcd · E01 · 取对齐 next 字段，保留该头的原指向。
- Q04 **PCI_EXT_CAP_ID_REBAR** · mykernel/include/uapi/asm-generic/pci_regs.h L728–728／9fa19e9f9b1c · E02 · 只有扩展 ID 为 0x0015 进入本题第一组能力与控制。
- Q05 **PCI_REBAR_CAP** · mykernel/include/uapi/asm-generic/pci_regs.h L1003–1003／364cba938e7c · E03 · 能力字由 b+4 定位。
- Q06 **PCI_REBAR_CAP_SIZES** · mykernel/include/uapi/asm-generic/pci_regs.h L1004–1004／907ccc232c9c · E03/E06/E08 · 取位图第 4–23 位，分别查询当前码与请求码。
- Q07 **PCI_REBAR_CTRL** · mykernel/include/uapi/asm-generic/pci_regs.h L1005–1005／0ccb43d156a8 · E04 · 控制字完整宽度从 b+8 检查。
- Q08 **PCI_REBAR_CTRL_BAR_IDX** · mykernel/include/uapi/asm-generic/pci_regs.h L1006–1006／d4c97c579f58 · E04/E11 · 控制低三位是候选 BAR 索引，过头型槽数检查后才定位。
- Q09 **PCI_REBAR_CTRL_NBAR_MASK** · mykernel/include/uapi/asm-generic/pci_regs.h L1007–1007／c454fc86c591 · E04 · 提取控制中的三位数量原码。
- Q10 **PCI_REBAR_CTRL_NBAR_SHIFT** · mykernel/include/uapi/asm-generic/pci_regs.h L1008–1008／c8962ae1b7b1 · E04 · 把数量原码右移五位后保留原数。
- Q11 **PCI_REBAR_CTRL_BAR_SIZE** · mykernel/include/uapi/asm-generic/pci_regs.h L1009–1009／ca28e6bd4262 · E04/E05/E06/E09 · 控制选择码的五位掩码，参与字节投影及比较。
- Q12 **PCI_REBAR_CTRL_BAR_SHIFT** · mykernel/include/uapi/asm-generic/pci_regs.h L1010–1010／17ce9c498d93 · E04/E05/E06/E09 · 该五位右移八位，输出当前码。
- Q13 **PCI_HEADER_TYPE** · mykernel/include/uapi/asm-generic/pci_regs.h L78–78／c8c21370b9cc · E10 · 传统头型字节从 0x0e 取。
- Q14 **PCI_HEADER_TYPE_MASK** · mykernel/include/uapi/asm-generic/pci_regs.h L79–79／86d10b4749c3 · E10 · 头型屏蔽多功能高位。
- Q15 **PCI_HEADER_TYPE_NORMAL** · mykernel/include/uapi/asm-generic/pci_regs.h L80–80／6319303acb34 · E10 · 普通头型进入题给六槽分支。
- Q16 **PCI_HEADER_TYPE_BRIDGE** · mykernel/include/uapi/asm-generic/pci_regs.h L81–81／3a9bf7b829a5 · E10 · 桥头型进入题给两槽分支。
- Q17 **PCI_BASE_ADDRESS_0** · mykernel/include/uapi/asm-generic/pci_regs.h L95–95／2e2ebbadd17a · E11 · 槽 0 的传统 DWORD 地址。
- Q18 **PCI_BASE_ADDRESS_1** · mykernel/include/uapi/asm-generic/pci_regs.h L96–96／ca7b1d604367 · E11 · 槽 1 的传统 DWORD 地址。
- Q19 **PCI_BASE_ADDRESS_2** · mykernel/include/uapi/asm-generic/pci_regs.h L97–97／d88d6522dde4 · E11 · 槽 2 的传统 DWORD 地址。
- Q20 **PCI_BASE_ADDRESS_3** · mykernel/include/uapi/asm-generic/pci_regs.h L98–98／63f61ed77789 · E11 · 槽 3 的传统 DWORD 地址。
- Q21 **PCI_BASE_ADDRESS_4** · mykernel/include/uapi/asm-generic/pci_regs.h L99–99／d5320f272fb6 · E11 · 槽 4 的传统 DWORD 地址。
- Q22 **PCI_BASE_ADDRESS_5** · mykernel/include/uapi/asm-generic/pci_regs.h L100–100／87904636acee · E11 · 槽 5 的传统 DWORD 地址。
- O01 **pci_rebar_get_current_size／pci_rebar_set_size／pci_rebar_size_to_bytes** · mykernel/drivers/pci/pci.h L615–620／8db7abf4f743 · E05 · 取 V 的当前码向字节投影原式。
- O02 **pci_rebar_bytes_to_size／pci_rebar_get_possible_sizes／pci_resize_resource** · mykernel/include/linux/device/pci.h L1505–1514／4a2af8e89ed9 · E07/E08/E09 · P 中请求字节取整、取对数、压到 20 下限并减 20。

## 247 旧项的本件消费

旧作者报 29/29/0。247 独审按 29/28/1 记全部原窗，正式子集 28/28/0。Q27 作为文件作用域对象的普通定位，三个绑定仍可检查。248 的 36/36/0 和 O01 独立于上述三个分母。249 的 22/22/0 与两窗各自独立。

D 的具名采纳原件 L8、L19–23 各值分别进入分母更正、历史正式状态、Q27 说明和独立集合依据。248 停笔 L105 直接给 36/36/0，旧计数由 L106 的自检与 L19 所指正式回执中介。

下表各旧槽由已冻 D 的原窗记录定位，技术用途回到 T247 本来的动作，当前只为 R247-01 文档补正使用。
| 旧槽 | 源窗 | T247 实用原行 | 当前消费 |
| --- | --- | --- | --- |
| Q01 | msdos_dir_entry {"lines":[178,179],"five":[90,2,0,16,"3bbdfc0958a1"]} | 1140／40e0236f7297 | 短目录名创建百分秒的字节成员和单位。 |
| Q02 | msdos_dir_entry {"lines":[180,183],"five":[126,4,0,34,"04ff63afade3"]} | 1141／24c2677b498b | 短项创建时间与日期的两个小端半字。 |
| Q03 | msdos_dir_entry {"lines":[184,185],"five":[70,2,0,17,"42d72355e561"]} | 1142／2caebe5a8fbd | 短项访问日期半字。 |
| Q04 | msdos_dir_entry {"lines":[188,191],"five":[135,4,0,34,"fa6d10f0976f"]} | 1143／4fdb99e6a716 | 原项修改时间、日期和簇低半字顺序。 |
| Q05 | FAT32_inode_info {"lines":[116,118],"five":[62,3,3,9,"e2e3f2a3c935"]} | 1144／c6a59eb66e2d | 私有 inode 的创建百分秒、日期和时间顺序及宽度。 |
| Q06 | FAT32_inode_info {"lines":[120,123],"five":[60,4,4,9,"8ec921ad2aab"]} | 1145／edc2dc854858 | 私有 inode 修改和访问字段。 |
| Q07 | FAT32_lookup {"lines":[58,61],"five":[67,4,0,6,"acb4a1dc6cd8"]} | 1146／89862c68ea66 | 目录查找拒绝后置空并转未命中。 |
| Q08 | FAT32_lookup {"lines":[63,67],"five":[136,5,0,7,"d46adc4972b5"]} | 1147／2303b70becd6 | FAT32_lookup 建 inode 的实参和后续守卫。 |
| Q09 | FAT32_lookup {"lines":[71,72],"five":[103,2,0,2,"7a6ccb202c6e"]} | 1148／c3b784346dd1 | 私有索引存储分配及 finode 绑定。 |
| Q10 | FAT32_lookup {"lines":[78,80],"five":[119,3,0,8,"d4628c2aa429"]} | 1149／315b83618d68 | 查找短项的创建日期、时间和百分秒转入私有字段。 |
| Q11 | FAT32_lookup {"lines":[81,83],"five":[110,3,0,9,"2e51b798c529"]} | 1150／050c8636c155 | 写入或访问三时间分量转入私有字段。 |
| Q12 | vfat_build_slots {"lines":[141,141],"five":[53,1,0,1,"86c0a085d9ac"]} | 1151／441ea68e693f | 取得父目录 finode 来源。 |
| Q13 | vfat_add_entry {"lines":[206,208],"five":[77,3,0,4,"d3e927e2da06"]} | 1152／d25f08a4dc40 | 裁尾结果为空时构造返回。 |
| Q14 | vfat_add_entry {"lines":[210,214],"five":[190,5,0,5,"a4691e7cb239"]} | 1153／442f57d08a7e | 槽数组分配与错误或构造入口的边界。 |
| Q15 | myos_vfat_create_shortname {"lines":[95,95],"five":[18,1,0,1,"f54f21b42178"]} | 1154／d0044fb233f8 | 短名 helper 本地结果初值。 |
| Q16 | myos_vfat_create_shortname {"lines":[109,113],"five":[76,5,0,7,"a2d7f7cab826"]} | 1155／6f32d2365774 | 保留函数体内注释的候选提示。 |
| Q17 | myos_vfat_create_shortname {"lines":[124,124],"five":[17,1,0,1,"4ea9c726edac"]} | 1156／abe170259a6b | 短名 helper 实际成功返回。 |
| Q18 | vfat_build_slots {"lines":[149,153],"five":[143,5,0,7,"f49c20a59eda"]} | 1157／5c2e06017154 | 短名 helper 实际调用、负值和等于 1 的两个独立分支。 |
| Q19 | vfat_build_slots {"lines":[161,164],"five":[166,4,0,4,"cb6803a39d77"]} | 1158／165e007b318e | 长槽数量和短槽定位的局部前提。 |
| Q20 | vfat_build_slots {"lines":[176,180],"five":[97,5,0,3,"69e3a4ac796a"]} | 1159／43c489808889 | 长槽后转换到短项指针及计数加一。 |
| Q21 | vfat_build_slots {"lines":[184,186],"five":[106,3,0,8,"91039a17e99f"]} | 1160／04e11a7d9ff1 | 父目录创建百分秒、写时、写日传到短项。 |
| Q22 | vfat_build_slots {"lines":[187,189],"five":[105,3,0,9,"a440bca8f1a4"]} | 1161／e80cdb0cba5c | 父目录创建和访问分量传到短项。 |
| Q23 | read_fat32_superblock {"lines":[491,494],"five":[106,4,4,4,"bc08f4ddcc7b"]} | 1162／378df3eb6466 | 根私有对象四个时间半字零初态。 |
| Q24 | fat_fill_inode {"lines":[192,196],"five":[278,5,0,7,"2b021b8bb5a0"]} | 1163／8b25cd66a119 | 换时注释仅提供源文位置。 |
| Q25 | vfat_striptail_len {"lines":[49,53],"five":[127,5,0,6,"f1e788f07620"]} | 1164／c2ba753a670c | 裁尾点号循环及长度返回。 |
| Q26 | msdos_dir_entry {"lines":[192,194],"five":[112,3,0,18,"5f23dec0f944"]} | 1165／af93d8e5f976 | 从结构体定义闭括号确认打包边界。 |
| Q27 | vfat_dir_inode_operations {"lines":[199,203],"five":[116,5,0,3,"635a3c265207"]} | 1166／c4479b0d2209 | 文件作用域对象含三个真实指针绑定，其中 lookup 和 create 分别接两条旧专题链。 |
| Q28 | read_fat32_superblock {"lines":[485,487],"five":[186,3,3,3,"6802d6de241b"]} | 1167／4b8ca5b9a019 | 根私有索引 kmalloc 及根 finode 绑定。 |
| Q29 | vfat_add_entry {"lines":[214,218],"five":[156,5,0,5,"54b23c8bcbe0"]} | 1168／6cd2a776590b | 构造成功后添加接口实参和交接，实际持久化待原证。 |

## 分开保留的结论

R247-01 是文档补正候选，D00-247 只有这一个旧成员且沿续开状态。待本期独审分别裁定。U249-01 要求同构建、同功能同观察实例的 C/T、请求、目标槽和实际采用原证。D 中留 98 个旧门、347 项原判据的逐项处理。阶段 2 的完整本地 P9 和运行记录为 NOT_RUN。

## 两图逐格输出的报告索引

```json
{"case":"C01","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":[2,3,2],"E05":4194304,"E06":"SET","E07":[4194304,2],"E08":"SET","E09":true,"E10":[0,6],"E11":["F0",24],"E12":4100},"independent_direct_stops":{},"counts":[12,12,0,12],"graph_A":{"E01":1167,"E02":1168,"E03":1169,"E04":1170,"E05":1171,"E06":1172,"E07":1173,"E08":1174,"E09":1175,"E10":1176,"E11":1177,"E12":1178},"graph_B":{"E01":1156,"E02":1175,"E03":1194,"E04":1213,"E05":1232,"E06":1251,"E07":1270,"E08":1289,"E09":1308,"E10":1327,"E11":1346,"E12":1365}}
{"case":"C02","outputs":{"E01":[21,1,672],"E02":384,"E03":[0,[]],"E04":[0,0,0],"E05":1048576,"E06":"CLEAR","E07":[1,0],"E08":"CLEAR","E09":true,"E10":[0,6],"E11":["F0",16],"E12":0},"independent_direct_stops":{},"counts":[12,12,0,12],"graph_A":{"E01":1180,"E02":1181,"E03":1182,"E04":1183,"E05":1184,"E06":1185,"E07":1186,"E08":1187,"E09":1188,"E10":1189,"E11":1190,"E12":1191},"graph_B":{"E01":1157,"E02":1176,"E03":1195,"E04":1214,"E05":1233,"E06":1252,"E07":1271,"E08":1290,"E09":1309,"E10":1328,"E11":1347,"E12":1366}}
{"case":"C03","outputs":{"E01":[21,1,672],"E02":384,"E03":[524288,[19]],"E04":[5,7,19],"E05":549755813888,"E06":"SET","E07":[549755813888,19],"E08":"SET","E09":true,"E10":[0,6],"E11":["F0",36],"E12":4100},"independent_direct_stops":{},"counts":[12,12,0,12],"graph_A":{"E01":1193,"E02":1194,"E03":1195,"E04":1196,"E05":1197,"E06":1198,"E07":1199,"E08":1200,"E09":1201,"E10":1202,"E11":1203,"E12":1204},"graph_B":{"E01":1158,"E02":1177,"E03":1196,"E04":1215,"E05":1234,"E06":1253,"E07":1272,"E08":1291,"E09":1310,"E10":1329,"E11":1348,"E12":1367}}
{"case":"C04","outputs":{"E01":[21,1,672],"E02":384,"E03":[1048575,[0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19]],"E04":[0,3,20],"E05":1099511627776,"E06":"OUTSIDE_MASK","E07":[1099511627776,20],"E08":"OUTSIDE_MASK","E09":true,"E10":[0,6],"E11":["F0",16],"E12":4100},"independent_direct_stops":{},"counts":[12,12,0,12],"graph_A":{"E01":1206,"E02":1207,"E03":1208,"E04":1209,"E05":1210,"E06":1211,"E07":1212,"E08":1213,"E09":1214,"E10":1215,"E11":1216,"E12":1217},"graph_B":{"E01":1159,"E02":1178,"E03":1197,"E04":1216,"E05":1235,"E06":1254,"E07":1273,"E08":1292,"E09":1311,"E10":1330,"E11":1349,"E12":1368}}
{"case":"C05","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":[3,3,0],"E05":1048576,"E06":"SET","E07":[16777216,4],"E08":"CLEAR","E09":false,"E10":[0,6],"E11":["F0",28],"E12":4100},"independent_direct_stops":{},"counts":[12,12,0,12],"graph_A":{"E01":1219,"E02":1220,"E03":1221,"E04":1222,"E05":1223,"E06":1224,"E07":1225,"E08":1226,"E09":1227,"E10":1228,"E11":1229,"E12":1230},"graph_B":{"E01":1160,"E02":1179,"E03":1198,"E04":1217,"E05":1236,"E06":1255,"E07":1274,"E08":1293,"E09":1312,"E10":1331,"E11":1350,"E12":1369}}
{"case":"C06","outputs":{"E01":[21,1,672],"E02":384,"E03":[4,[2]],"E04":[1,1,2],"E05":4194304,"E06":"SET","E07":[4194304,2],"E08":"SET","E09":true,"E10":[1,2],"E11":["F1",20],"E12":305418240},"independent_direct_stops":{},"counts":[12,12,0,12],"graph_A":{"E01":1232,"E02":1233,"E03":1234,"E04":1235,"E05":1236,"E06":1237,"E07":1238,"E08":1239,"E09":1240,"E10":1241,"E11":1242,"E12":1243},"graph_B":{"E01":1161,"E02":1180,"E03":1199,"E04":1218,"E05":1237,"E06":1256,"E07":1275,"E08":1294,"E09":1313,"E10":1332,"E11":1351,"E12":1370}}
{"case":"C07","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":[2,3,2],"E05":4194304,"E06":"SET","E07":[4194304,2],"E08":"SET","E09":true,"E10":[1,2],"E11":null,"E12":null},"independent_direct_stops":{"E11":"idx<slots → E11"},"counts":[12,10,2,10],"graph_A":{"E01":1245,"E02":1246,"E03":1247,"E04":1248,"E05":1249,"E06":1250,"E07":1251,"E08":1252,"E09":1253,"E10":1254,"E11":1255,"E12":1256},"graph_B":{"E01":1162,"E02":1181,"E03":1200,"E04":1219,"E05":1238,"E06":1257,"E07":1276,"E08":1295,"E09":1314,"E10":1333,"E11":1352,"E12":1371}}
{"case":"C08","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":[7,3,2],"E05":4194304,"E06":"SET","E07":[4194304,2],"E08":"SET","E09":true,"E10":[0,6],"E11":null,"E12":null},"independent_direct_stops":{"E11":"idx<slots → E11"},"counts":[12,10,2,10],"graph_A":{"E01":1258,"E02":1259,"E03":1260,"E04":1261,"E05":1262,"E06":1263,"E07":1264,"E08":1265,"E09":1266,"E10":1267,"E11":1268,"E12":1269},"graph_B":{"E01":1163,"E02":1182,"E03":1201,"E04":1220,"E05":1239,"E06":1258,"E07":1277,"E08":1296,"E09":1315,"E10":1334,"E11":1353,"E12":1372}}
{"case":"C09","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":[2,3,2],"E05":4194304,"E06":"SET","E07":[4194304,2],"E08":"SET","E09":true,"E10":[2,0],"E11":null,"E12":null},"independent_direct_stops":{"E11":"idx<slots → E11"},"counts":[12,10,2,10],"graph_A":{"E01":1271,"E02":1272,"E03":1273,"E04":1274,"E05":1275,"E06":1276,"E07":1277,"E08":1278,"E09":1279,"E10":1280,"E11":1281,"E12":1282},"graph_B":{"E01":1164,"E02":1183,"E03":1202,"E04":1221,"E05":1240,"E06":1259,"E07":1278,"E08":1297,"E09":1316,"E10":1335,"E11":1354,"E12":1373}}
{"case":"C10","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":null,"E05":null,"E06":null,"E07":[4194304,2],"E08":"SET","E09":null,"E10":[0,6],"E11":null,"E12":null},"independent_direct_stops":{"E04":"T.width → E04"},"counts":[12,6,6,6],"graph_A":{"E01":1284,"E02":1285,"E03":1286,"E04":1287,"E05":1288,"E06":1289,"E07":1290,"E08":1291,"E09":1292,"E10":1293,"E11":1294,"E12":1295},"graph_B":{"E01":1165,"E02":1184,"E03":1203,"E04":1222,"E05":1241,"E06":1260,"E07":1279,"E08":1298,"E09":1317,"E10":1336,"E11":1355,"E12":1374}}
{"case":"C11","outputs":{"E01":[21,1,672],"E02":384,"E03":null,"E04":null,"E05":null,"E06":null,"E07":[4194304,2],"E08":null,"E09":null,"E10":[0,6],"E11":null,"E12":null},"independent_direct_stops":{"E03":"C.width → E03","E04":"T.width → E04"},"counts":[12,4,8,4],"graph_A":{"E01":1297,"E02":1298,"E03":1299,"E04":1300,"E05":1301,"E06":1302,"E07":1303,"E08":1304,"E09":1305,"E10":1306,"E11":1307,"E12":1308},"graph_B":{"E01":1166,"E02":1185,"E03":1204,"E04":1223,"E05":1242,"E06":1261,"E07":1280,"E08":1299,"E09":1318,"E10":1337,"E11":1356,"E12":1375}}
{"case":"C12","outputs":{"E01":[2,1,672],"E02":null,"E03":null,"E04":null,"E05":null,"E06":null,"E07":[4194304,2],"E08":null,"E09":null,"E10":[0,6],"E11":null,"E12":null},"independent_direct_stops":{"E02":"id=REBAR → E02"},"counts":[12,3,9,3],"graph_A":{"E01":1310,"E02":1311,"E03":1312,"E04":1313,"E05":1314,"E06":1315,"E07":1316,"E08":1317,"E09":1318,"E10":1319,"E11":1320,"E12":1321},"graph_B":{"E01":1167,"E02":1186,"E03":1205,"E04":1224,"E05":1243,"E06":1262,"E07":1281,"E08":1300,"E09":1319,"E10":1338,"E11":1357,"E12":1376}}
{"case":"C13","outputs":{"E01":null,"E02":null,"E03":null,"E04":null,"E05":null,"E06":null,"E07":[4194304,2],"E08":null,"E09":null,"E10":[0,6],"E11":null,"E12":null},"independent_direct_stops":{"E01":"H.present → E01"},"counts":[12,2,10,2],"graph_A":{"E01":1323,"E02":1324,"E03":1325,"E04":1326,"E05":1327,"E06":1328,"E07":1329,"E08":1330,"E09":1331,"E10":1332,"E11":1333,"E12":1334},"graph_B":{"E01":1168,"E02":1187,"E03":1206,"E04":1225,"E05":1244,"E06":1263,"E07":1282,"E08":1301,"E09":1320,"E10":1339,"E11":1358,"E12":1377}}
{"case":"C14","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":[2,3,2],"E05":4194304,"E06":"SET","E07":null,"E08":null,"E09":null,"E10":[0,6],"E11":["F0",24],"E12":4100},"independent_direct_stops":{"E07":"req.domain → E07"},"counts":[12,9,3,9],"graph_A":{"E01":1336,"E02":1337,"E03":1338,"E04":1339,"E05":1340,"E06":1341,"E07":1342,"E08":1343,"E09":1344,"E10":1345,"E11":1346,"E12":1347},"graph_B":{"E01":1169,"E02":1188,"E03":1207,"E04":1226,"E05":1245,"E06":1264,"E07":1283,"E08":1302,"E09":1321,"E10":1340,"E11":1359,"E12":1378}}
{"case":"C15","outputs":{"E01":[21,1,672],"E02":384,"E03":null,"E04":[2,3,2],"E05":4194304,"E06":null,"E07":[4194304,2],"E08":null,"E09":true,"E10":[0,6],"E11":["F0",24],"E12":4100},"independent_direct_stops":{"E03":"C.present → E03"},"counts":[12,9,3,9],"graph_A":{"E01":1349,"E02":1350,"E03":1351,"E04":1352,"E05":1353,"E06":1354,"E07":1355,"E08":1356,"E09":1357,"E10":1358,"E11":1359,"E12":1360},"graph_B":{"E01":1170,"E02":1189,"E03":1208,"E04":1227,"E05":1246,"E06":1265,"E07":1284,"E08":1303,"E09":1322,"E10":1341,"E11":1360,"E12":1379}}
{"case":"C16","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":null,"E05":null,"E06":null,"E07":[4194304,2],"E08":"SET","E09":null,"E10":[0,6],"E11":null,"E12":null},"independent_direct_stops":{"E04":"T.present → E04"},"counts":[12,6,6,6],"graph_A":{"E01":1362,"E02":1363,"E03":1364,"E04":1365,"E05":1366,"E06":1367,"E07":1368,"E08":1369,"E09":1370,"E10":1371,"E11":1372,"E12":1373},"graph_B":{"E01":1171,"E02":1190,"E03":1209,"E04":1228,"E05":1247,"E06":1266,"E07":1285,"E08":1304,"E09":1323,"E10":1342,"E11":1361,"E12":1380}}
{"case":"C17","outputs":{"E01":[21,1,672],"E02":384,"E03":[69,[0,2,6]],"E04":[2,3,2],"E05":4194304,"E06":"SET","E07":[4194304,2],"E08":"SET","E09":true,"E10":null,"E11":null,"E12":null},"independent_direct_stops":{"E10":"Y.present → E10"},"counts":[12,9,3,9],"graph_A":{"E01":1375,"E02":1376,"E03":1377,"E04":1378,"E05":1379,"E06":1380,"E07":1381,"E08":1382,"E09":1383,"E10":1384,"E11":1385,"E12":1386},"graph_B":{"E01":1172,"E02":1191,"E03":1210,"E04":1229,"E05":1248,"E06":1267,"E07":1286,"E08":1305,"E09":1324,"E10":1343,"E11":1362,"E12":1381}}
{"case":"C18","outputs":{"E01":[21,1,672],"E02":768,"E03":[1048575,[0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19]],"E04":[4,7,31],"E05":2251799813685248,"E06":"OUTSIDE_MASK","E07":null,"E08":null,"E09":null,"E10":[0,6],"E11":["F0",32],"E12":null},"independent_direct_stops":{"E07":"req.present → E07","E12":"Z.present → E12"},"counts":[12,8,4,8],"graph_A":{"E01":1388,"E02":1389,"E03":1390,"E04":1391,"E05":1392,"E06":1393,"E07":1394,"E08":1395,"E09":1396,"E10":1397,"E11":1398,"E12":1399},"graph_B":{"E01":1173,"E02":1192,"E03":1211,"E04":1230,"E05":1249,"E06":1268,"E07":1287,"E08":1306,"E09":1325,"E10":1344,"E11":1363,"E12":1382}}
```

作者 MYOS2-LEAD-002-CODEX-EXEC-109 · 01a2b86e-3da8-7441-830b-24441adb3fbe · 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e · gpt-6.2-sol / max · UNATTESTED · 2026-12-28T01:18:25.238481+08:00。
