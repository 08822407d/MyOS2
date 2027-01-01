---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-MULTIPLE-COUNT-191
round: 191
record_type: ata_multiple_count_manifest
evidence_class: 本人接收、六件索引、实测版本及明确的取数行段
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
- kernel-ata-multiple-count.md
- deferred-findings.yaml
- facts-and-boundaries.yaml
- kernel-ata-multiple-count-paths.dot
- evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
- agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/block/blk_types.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/conventions.md
- agent-workspace/README.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
status: final
publication_assignment: MYOS2-A-X15
scope: 只读消费、独审核法、源码和题设结果的入口
open_questions:
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 等待独立裁定。
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 等待独立裁定。
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 等待独立裁定。
- MyOS2:191:U191-01。与固定源码相配的生效配置、头路径和已装入对象待证。
- MyOS2:191:U191-02。同一设备的原字、配置前后字段及实际传输消费待证。
input_versions:
  B191:
    path: kernel-ata-multiple-count.md
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: a1a17d838cdf
    sha256_short12: a93688109728
    bytes: 28092
    identity_lines:
    - 4
    - 6
    - 8
    - 11
    uses:
    - {data: 主表开头及范围, lines: [311, 314]}
    - {data: 三项补正、八案、合计及连续配置, lines: [315, 393]}
    - {data: 声明、七行与范围, lines: [394, 408]}
    - {data: 主表, lines: [366, 366]}
    - {data: 主表, lines: [367, 367]}
    - {data: 主表, lines: [368, 368]}
    - {data: 主表, lines: [369, 369]}
    - {data: 主表, lines: [370, 370]}
    - {data: 主表, lines: [371, 371]}
    - {data: 主表, lines: [372, 372]}
    - {data: 主表, lines: [373, 373]}
  D191:
    path: deferred-findings.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: d4d815625f1d
    sha256_short12: e15fc8599a69
    bytes: 111371
    identity_lines:
    - 3
    - 5
    - 7
    - 10
    uses:
    - {data: 三个待独审项, lines: [272, 272]}
    - {data: 三项文档待裁定, lines: [276, 350]}
    - {data: 历史 17 笔签闭, lines: [351, 816]}
    - {data: 承接 3 笔签闭, lines: [817, 1075]}
    - {data: 承接 38 笔技术待证, lines: [1076, 1918]}
    - {data: 本批两笔技术待证, lines: [1919, 1951]}
    - {data: 补正状态、原稿行与成品入口, lines: [276, 350]}
    - {data: 实际历史计数, lines: [275, 275]}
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
    - {data: R190-01 的 32 格及独立读取, lines: [362, 726]}
    - {data: R190-02 的实参与旧边, lines: [727, 858]}
    - {data: R190-03 的固定行段与旧边, lines: [859, 897]}
    - {data: 八案逐门, lines: [914, 1034]}
    - {data: 两路合计, lines: [1035, 1037]}
    - {data: 连续配置, lines: [1039, 1065]}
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
    - {data: 输入、两路、门与终值, lines: [915, 929]}
    - {data: 输入、两路、门与终值, lines: [930, 944]}
    - {data: 输入、两路、门与终值, lines: [945, 959]}
    - {data: 输入、两路、门与终值, lines: [960, 974]}
    - {data: 输入、两路、门与终值, lines: [975, 989]}
    - {data: 输入、两路、门与终值, lines: [990, 1004]}
    - {data: 输入、两路、门与终值, lines: [1005, 1019]}
    - {data: 输入、两路、门与终值, lines: [1020, 1034]}
    - {data: 成品的该路线合计, lines: [1036, 1036]}
    - {data: 成品的该路线合计, lines: [1037, 1037]}
    - {data: 冻结事实最终合计, lines: [1036, 1036]}
    - {data: M07 后接 M02, lines: [1039, 1065]}
  DT191:
    path: kernel-ata-multiple-count-paths.dot
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 642952c8540a
    sha256_short12: 67db02498c69
    bytes: 11384
    identity_lines:
    - 5
    - 7
    - 9
    - 12
    uses:
    - {data: 完整节点, lines: [125, 139]}
    - {data: 完整路径边, lines: [140, 156]}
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
    - {data: 八个原窗, lines: [299, 406]}
    - {data: 旧件四实参、图版本与抽查边, lines: [407, 448]}
    - {data: 本批两图及写回、保留边, lines: [449, 463]}
    - {data: 两表行与原图比对, lines: [407, 434]}
    - {data: 比对结果与原字段, lines: [435, 448]}
    - {data: 双图实测版本、取数范围及示例边, lines: [449, 463]}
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
    - {data: 三项各自的判闭条件, lines: [192, 237]}
    - {data: 题设, lines: [251, 251]}
    - {data: 题设, lines: [252, 252]}
    - {data: 题设, lines: [253, 253]}
    - {data: 题设, lines: [254, 254]}
    - {data: 题设, lines: [255, 255]}
    - {data: 题设, lines: [256, 256]}
    - {data: 题设, lines: [257, 257]}
    - {data: 题设, lines: [258, 258]}
    - {data: 作者恢复 G00 约定, lines: [298, 302]}
    - {data: 本批六件与实际验收要求, lines: [279, 292]}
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
    - {data: 第 190 批具名发现, lines: [237, 249]}
    - {data: 采纳裁定与 D00, lines: [59, 72]}
    - {data: 原稿指纹、嵌入起行与具名作者, lines: [85, 94]}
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
    - {data: 260 原字, lines: [199, 199]}
    - {data: 260 原字, lines: [200, 200]}
    - {data: 260 原字, lines: [201, 201]}
    - {data: 260 原字, lines: [202, 202]}
    - {data: 260 原字, lines: [203, 203]}
    - {data: 260 原字, lines: [204, 204]}
    - {data: 260 原字, lines: [205, 205]}
    - {data: 260 原字, lines: [206, 206]}
    - {data: 固定 L247–256, lines: [247, 256]}
    - {data: 固定 L258, lines: [258, 258]}
    - {data: 固定 L260–268, lines: [260, 268]}
    - {data: 六件规格, lines: [247, 256]}
    - {data: 独审核法, lines: [258, 258]}
    - {data: 发表与回读, lines: [260, 268]}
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
    - {data: 旧 G02 W117, lines: [325, 325]}
    - {data: 旧 G03 W117, lines: [384, 384]}
    - {data: 旧 G04 W117, lines: [443, 443]}
    - {data: 旧 G05 W117, lines: [502, 502]}
    - {data: 旧 G08 W117, lines: [679, 679]}
    - {data: 旧 C_ID 的三参表述, lines: [257, 257]}
    - {data: 旧 C01, lines: [742, 751]}
    - {data: 旧 C03, lines: [764, 777]}
    - {data: 减法边 YAML, lines: [871, 871]}
    - {data: 重置边 YAML, lines: [883, 883]}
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
    - {data: 旧六字段及三个合计, lines: [269, 286]}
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
    - {data: 旧索引案例和三个合计, lines: [681, 698]}
    - {data: 旧合同登记, lines: [94, 95]}
    - {data: 旧图登记, lines: [319, 325]}
    - {data: 旧正文入口, lines: [679, 679]}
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
    - {data: 四形参及赋值, lines: [110, 124]}
    - {data: 调用原行, lines: [143, 143]}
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
    - {data: 两个条件缺省宏, lines: [32, 37]}
  E190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md
    version_short12: 06c13a4e7176
    blob_short12: 9acf2b0ed5a7
    sha256_short12: 6264c640fe9f
    bytes: 13761
    identity_lines:
    - 4
    - 6
    - 8
    uses:
    - {data: 固定 L46–51, lines: [46, 51]}
    - {data: 固定 L70–75, lines: [70, 75]}
    - {data: 固定 L302–305, lines: [302, 305]}
    - {data: 固定 L309–314, lines: [309, 314]}
    - {data: 旧 YAML 图版本, lines: [46, 51]}
    - {data: 旧 DOT 图版本, lines: [70, 75]}
    - {data: 旧证据键、节点和边, lines: [302, 305]}
    - {data: 两条旧抽查边, lines: [309, 314]}
  T190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot
    version_short12: 06c13a4e7176
    blob_short12: 95da0963518c
    sha256_short12: 34ff46611e1f
    bytes: 16490
    identity_lines:
    - 4
    - 6
    - 8
    uses:
    - {data: 减法边 DOT, lines: [110, 110]}
    - {data: 重置边 DOT, lines: [122, 122]}
  D190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml
    version_short12: 06c13a4e7176
    blob_short12: d96df92b3c61
    sha256_short12: 4c0e6b702b99
    bytes: 82973
    identity_lines:
    - 3
    - 5
    - 7
    uses:
    - {data: 作者原态, lines: [403, 405]}
  K191:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md
    version_short12: fd514e880535
    blob_short12: d428ac464ce3
    sha256_short12: 1696cf70dfa9
    bytes: 7974
    identity_lines:
    - 4
    - 30
    - 57
    - 59
    - 75
    uses:
    - {data: 原正式发布检查点, lines: [78, 110]}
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
    - {data: time flags, lines: [41, 41]}
  P:
    path: mykernel/debug/panic.c
    version_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    identity_lines:
    - 36
    - 79
    uses:
    - {data: time panic, lines: [79, 79]}
  FH:
    path: mykernel/scripts/options_flags.cmake
    version_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    sha256_short12: fb42dce04a4a
    bytes: 2546
    identity_lines:
    - 38
    uses:
    - {data: 历史 flags, lines: [40, 40]}
  PH:
    path: mykernel/debug/panic.c
    version_short12: e8e60cd19540
    blob_short12: a66882bf491d
    sha256_short12: 45f2862ffa29
    bytes: 6476
    identity_lines:
    - 79
    uses:
    - {data: 历史 panic, lines: [79, 79]}
  FD:
    path: mykernel/scripts/options_flags.cmake
    version_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity_lines:
    - 39
    uses:
    - {data: direct master flags, lines: [41, 41]}
  PD:
    path: mykernel/debug/panic.c
    version_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    identity_lines:
    - 79
    uses:
    - {data: direct master panic, lines: [79, 79]}
  G31:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    version_short12: ff3b64b53be0
    blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    identity_lines:
    - 2
    - 600
    uses:
    - {data: 角色、恢复与作者终点, lines: [600, 610]}
  PROTO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    version_short12: ff3b64b53be0
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    identity_lines:
    - 4
    uses:
    - {data: 项目反编造协议与机械门, lines: [15, 96]}
  G63:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    version_short12: ff3b64b53be0
    blob_short12: 2dd70d822b3b
    sha256_short12: a60f26834a71
    bytes: 6281
    identity_lines:
    - 2
    uses:
    - {data: 暂态先核效果、回读与限制, lines: [30, 69]}
  G79:
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    version_short12: ff3b64b53be0
    blob_short12: 3b92828411e5
    sha256_short12: 4170527390d2
    bytes: 6476
    identity_lines:
    - 2
    uses:
    - {data: 复用、独审及止损, lines: [41, 61]}
  CONV:
    path: agent-workspace/conventions.md
    version_short12: ff3b64b53be0
    blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    identity_lines:
    - 6
    uses:
    - {data: 启动自检逐字原句, lines: [6, 6]}
  PROJECT1:
    path: agent-workspace/README.md
    version_short12: fd514e880535
    blob_short12: 1deef3891013
    sha256_short12: 3eacc59b473a
    bytes: 4893
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 52]}
  PROJECT5:
    path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
    version_short12: fd514e880535
    blob_short12: a0156f00594d
    sha256_short12: 9fbdaf9a174b
    bytes: 3542
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 41]}
  PROJECT9:
    path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
    version_short12: fd514e880535
    blob_short12: ae8f04daa248
    sha256_short12: e2f8e1ad062d
    bytes: 4821
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 58]}
  PROJECT10:
    path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
    version_short12: fd514e880535
    blob_short12: c84b0e04c524
    sha256_short12: 256e51a561a5
    bytes: 5479
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 65]}
  PROJECT11:
    path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
    version_short12: fd514e880535
    blob_short12: a66d24912f6f
    sha256_short12: 94610f2cbccc
    bytes: 7060
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 68]}
  PROJECT12:
    path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
    version_short12: fd514e880535
    blob_short12: 9ad1f8667620
    sha256_short12: b48ecd092860
    bytes: 15159
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 140]}
  PROJECT13:
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    version_short12: fd514e880535
    blob_short12: 5f2b12f75534
    sha256_short12: 078c013e797e
    bytes: 4714
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 59]}
  PROJECT14:
    path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
    version_short12: fd514e880535
    blob_short12: 56dddd4d796d
    sha256_short12: 15df133f06ce
    bytes: 10466
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 67]}
  PROJECT15:
    path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
    version_short12: fd514e880535
    blob_short12: 968a986742bb
    sha256_short12: 5663f6a293fe
    bytes: 14981
    identity_lines:
    - 1
    uses:
    - {data: 本人按固定规范包读取的项目适用全文, lines: [1, 122]}
six_frozen:
  kernel-ata-multiple-count.md:
    blob_short12: a1a17d838cdf
    sha256_short12: a93688109728
    bytes: 28092
  facts-and-boundaries.yaml:
    blob_short12: fb89d8504415
    sha256_short12: 0675824dbef9
    bytes: 112623
  kernel-ata-multiple-count-paths.dot:
    blob_short12: 642952c8540a
    sha256_short12: 67db02498c69
    bytes: 11384
  deferred-findings.yaml:
    blob_short12: d4d815625f1d
    sha256_short12: e15fc8599a69
    bytes: 111371
  evidence.md:
    blob_short12: 88d4f8e0cbdd
    sha256_short12: dbd1a0a2f1f5
    bytes: 27417
prior_open_ids: [R190-01, R190-02, R190-03]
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
branch_canary_check:
  flags:
    time_own: 1
    time_historical: 0
    historical_own: 1
    historical_time: 0
    direct_time_equal_blob: true
  panic:
    time_own: 1
    time_historical: 0
    historical_own: 1
    historical_time: 0
    direct_time_equal_blob: true
guidance_readback:
  project_documents: 16
  work_order_last_line: 610
  personal_entries: 28
  MA: 1.1-r10.359 共用 01–14、16 完整正文与接收配套
  Mnemosyne: 任务局部接收、交接与命名
  read_ledger_sha256_short12: d90f5307332e
corrected_190_index_extractions:
- {source: I260, lines: [247, 256], data: 六件规格, url: 'https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L247-L256'}
- {source: I260, lines: [258, 258], data: 独审核法, url: 'https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L258'}
- {source: I260, lines: [260, 268], data: 发表与回读, url: 'https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L260-L268'}
- {source: E190, lines: [46, 51], data: 旧 YAML 图版本, url: 'https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L46-L51'}
- {source: E190, lines: [70, 75], data: 旧 DOT 图版本, url: 'https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L70-L75'}
- {source: E190, lines: [302, 305], data: 旧证据键、节点和边, url: 'https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L302-L305'}
- {source: E190, lines: [309, 314], data: 两条旧抽查边, url: 'https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L309-L314'}
self_check: {verified_claims: 8, quotes_reconfirmed: 8, downgraded_to_inferred: 0}
P6_by_file: {MANIFEST.md: 0, kernel-ata-multiple-count.md: 0, facts-and-boundaries.yaml: 0, kernel-ata-multiple-count-paths.dot: 0, deferred-findings.yaml: 0, evidence.md: 8}
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
write_retry_log: {author_github_mutations: NOT_ATTEMPTED_LOCAL_AUTHOR_SCOPE, status: not_needed}
author_G04_status: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
---

# 第 191 批 · ATA 多扇区计数交付索引

固定配置段的八个题给值中发生两次赋值。M07 将 3 改为 8，M08 写回原值 4。连续配置的第二步保留第一次写入的 8。第 190 批三处补正均已交出候选并保持 OPEN，等待独立裁定。 [主表开头及范围](kernel-ata-multiple-count.md#L311-L314) · [三个待独审项](deferred-findings.yaml#L272)

## 六件及其消费入口

| 文件 | 内容及定位 |
| --- | --- |
| MANIFEST.md | 本索引，表内五件含实测版本 |
| kernel-ata-multiple-count.md | [三项补正、八案、合计及连续配置](kernel-ata-multiple-count.md#L315-L393) · [声明、七行与范围](kernel-ata-multiple-count.md#L394-L408) |
| facts-and-boundaries.yaml | [R190-01 的 32 格及独立读取](facts-and-boundaries.yaml#L362-L726) · [R190-02 的实参与旧边](facts-and-boundaries.yaml#L727-L858) · [R190-03 的固定行段与旧边](facts-and-boundaries.yaml#L859-L897) · [八案逐门](facts-and-boundaries.yaml#L914-L1034) · [两路合计](facts-and-boundaries.yaml#L1035-L1037) · [连续配置](facts-and-boundaries.yaml#L1039-L1065) |
| kernel-ata-multiple-count-paths.dot | [完整节点](kernel-ata-multiple-count-paths.dot#L125-L139) · [完整路径边](kernel-ata-multiple-count-paths.dot#L140-L156) |
| deferred-findings.yaml | [三项文档待裁定](deferred-findings.yaml#L276-L350) · [历史 17 笔签闭](deferred-findings.yaml#L351-L816) · [承接 3 笔签闭](deferred-findings.yaml#L817-L1075) · [承接 38 笔技术待证](deferred-findings.yaml#L1076-L1918) · [本批两笔技术待证](deferred-findings.yaml#L1919-L1951) |
| evidence.md | [八个原窗](evidence.md#L299-L406) · [旧件四实参、图版本与抽查边](evidence.md#L407-L448) · [本批两图及写回、保留边](evidence.md#L449-L463) |

| 冻结成品 | 字节 | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | --- | --- |
| kernel-ata-multiple-count.md | 28092 | `a1a17d838cdf` | `a93688109728` |
| facts-and-boundaries.yaml | 112623 | `fb89d8504415` | `0675824dbef9` |
| kernel-ata-multiple-count-paths.dot | 11384 | `642952c8540a` | `67db02498c69` |
| deferred-findings.yaml | 111371 | `d4d815625f1d` | `e15fc8599a69` |
| evidence.md | 27417 | `88d4f8e0cbdd` | `dbd1a0a2f1f5` |

## 第 190 批补正的复核入口

R190-01 的两种读取器各复算两路。R190-02 的证据中有两行、两条指定边及单列长度边。R190-03 的每项来源可按下节单独裁取。 [三项各自的判闭条件](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L192-L237) · [第 190 批具名发现](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L237-L249) · [补正状态、原稿行与成品入口](deferred-findings.yaml#L276-L350)

### R190-01　32 格与六字段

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

| 读取器 | 复算路线 | cases | size_from_words | size_default | exp_from_word | exp_default | offset_body | offset_subtractions | offset_zero_outputs | 事实取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pyyaml_safe_load | source_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实重数](facts-and-boundaries.yaml#L721) |
| pyyaml_safe_load | format_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实重数](facts-and-boundaries.yaml#L722) |
| yaml_1_2_core | source_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实重数](facts-and-boundaries.yaml#L724) |
| yaml_1_2_core | format_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实重数](facts-and-boundaries.yaml#L725) |
| 成品汇总 | totals | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [冻结事实最终汇总](facts-and-boundaries.yaml#L721) |

G02 为 4096 / 4096 B，G04 为 4096 / 32768 B。G03、G08 的 W117 为 0800，G05 为 0080。旧事实明细中这些格均无引号。 [旧 G02 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L325) · [旧 G03 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L384) · [旧 G04 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L443) · [旧 G05 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L502) · [旧 G08 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L679) · [旧六字段及三个合计](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md#L269-L286) · [旧索引案例和三个合计](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L681-L698)

### R190-02　四个实参、两表行与两图

四个实参依次是 dev、&tf、(void *)id、SECTOR_SIZE。两张旧图中的 cmd.resume_fields 只涉及 tf、buf，长度由 cmd.write_nbytes 表达。 [四形参及赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124) · [调用原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [两个条件缺省宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) · [旧 C_ID 的三参表述](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L257) · [旧 C01](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L742-L751) · [旧 C03](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L764-L777) · [两表行与原图比对](evidence.md#L407-L434)

### R190-03　七处直接取数

| 所称数据 | 独立裁取固定行 | 该处的数据 |
| --- | --- | --- |
| 六件规格 | [固定 L247–256](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L247-L256) | 六个确切文件名及各自规格 |
| 独审核法 | [固定 L258](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L258) | 8×6、8 个计数、独立解析双图并逐边逐字段复核 |
| 发表与回读 | [固定 L260–268](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L260-L268) | 唯一发表者、实际后置回读、作者停笔和五批窗以前的七批停点 |
| 旧 YAML 图版本 | [固定 L46–51](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L46-L51) | Git Blob e40ee1a7e2ab、SHA-256 a9ff17784ffe、45,474 B |
| 旧 DOT 图版本 | [固定 L70–75](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L70-L75) | Git Blob 95da0963518c、SHA-256 34ff46611e1f、16,490 B |
| 旧证据键、节点和边 | [固定 L302–305](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L302-L305) | YAML 的证据键、节点、边及 DOT 的节点和边 |
| 两条旧抽查边 | [固定 L309–314](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L309-L314) | offset.subtract 的 YAML L871 / DOT L110 与 cmd.reinit_size 的 YAML L883 / DOT L122 |

旧登记中的两个合并区间分别命中 0 / 6 个文件名和 0 / 4 个图摘要。两张旧图的原字节指纹由作者重新量测。 [旧合同登记](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L94-L95) · [旧图登记](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L319-L325) · [旧正文入口](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L679) · [减法边 YAML](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L871) · [减法边 DOT](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L110) · [重置边 YAML](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L883) · [重置边 DOT](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L122) · [比对结果与原字段](evidence.md#L435-L448)

## 第 191 批逐案及具名合计

| 案 | W47 | W59 | old | max | cnt | first_stop | store_performed | field_after | value_changed | 直接取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M01 | `8108` | `0104` | 9 | 未求值 | 未求值 | W47_HIGH | 假 | 9 | 假 | [输入、两路、门与终值](facts-and-boundaries.yaml#L915-L929) · [主表](kernel-ata-multiple-count.md#L366) · [题设](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L251) |
| M02 | `8008` | `0204` | 5 | 未求值 | 未求值 | W59_BIT8 | 假 | 5 | 假 | [输入、两路、门与终值](facts-and-boundaries.yaml#L930-L944) · [主表](kernel-ata-multiple-count.md#L367) · [题设](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L252) |
| M03 | `8000` | `0104` | 6 | 0 | 4 | MAX_POWER | 假 | 6 | 假 | [输入、两路、门与终值](facts-and-boundaries.yaml#L945-L959) · [主表](kernel-ata-multiple-count.md#L368) · [题设](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L253) |
| M04 | `8006` | `0104` | 7 | 6 | 4 | MAX_POWER | 假 | 7 | 假 | [输入、两路、门与终值](facts-and-boundaries.yaml#L960-L974) · [主表](kernel-ata-multiple-count.md#L369) · [题设](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L254) |
| M05 | `8008` | `0103` | 11 | 8 | 3 | CNT_POWER | 假 | 11 | 假 | [输入、两路、门与终值](facts-and-boundaries.yaml#L975-L989) · [主表](kernel-ata-multiple-count.md#L370) · [题设](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L255) |
| M06 | `8004` | `0108` | 2 | 4 | 8 | CNT_LIMIT | 假 | 2 | 假 | [输入、两路、门与终值](facts-and-boundaries.yaml#L990-L1004) · [主表](kernel-ata-multiple-count.md#L371) · [题设](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L256) |
| M07 | `8008` | `0108` | 3 | 8 | 8 | STORE | 真 | 8 | 真 | [输入、两路、门与终值](facts-and-boundaries.yaml#L1005-L1019) · [主表](kernel-ata-multiple-count.md#L372) · [题设](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L257) |
| M08 | `8010` | `0304` | 4 | 16 | 4 | STORE | 真 | 4 | 假 | [输入、两路、门与终值](facts-and-boundaries.yaml#L1020-L1034) · [主表](kernel-ata-multiple-count.md#L373) · [题设](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L258) |

| 口径 | cases | low_bytes_read | cnt_power_checked | limit_checked | stores | retained_without_store | equal_value_stores | 直接取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| source_route | 8 | 6 | 4 | 3 | 2 | 6 | 1 | [成品的该路线合计](facts-and-boundaries.yaml#L1036) |
| format_route | 8 | 6 | 4 | 3 | 2 | 6 | 1 | [成品的该路线合计](facts-and-boundaries.yaml#L1037) |
| totals | 8 | 6 | 4 | 3 | 2 | 6 | 1 | [冻结事实最终合计](facts-and-boundaries.yaml#L1036) |

同一模型对象的两步配置单列。 [M07 后接 M02](facts-and-boundaries.yaml#L1039-L1065) · [双图实测版本、取数范围及示例边](evidence.md#L449-L463)

## 历史与本批待证

保留 20 笔历史签闭和 38 笔既有技术待证。加本批两项，共 40 笔技术待证。第 190 批作者的 D00 原为空。其后发表的独审让 R190-01、R190-02、R190-03 保持 OPEN。 [作者原态](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml#L403-L405) · [采纳裁定与 D00](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L59-L72) · [原稿指纹、嵌入起行与具名作者](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L85-L94) · [实际历史计数](deferred-findings.yaml#L275)

## 本人首次 G00 与适用范围

本人首次 G00 在上海时间 2026-12-13T19:08:25+08:00 完成。活动 lead、exec、time、direct master 依次为 fd514e880535, 06c13a4e7176, a039d9803ade, 265f8a5a04cd。四个完整引用、对应提交对象及固定 Contents 共九件与本地对象相合。执行父有 2,470 个既有非树条目，结果目录为空，单写锁空闲。PR 16 为 Open/Ready，PR 17 为 Open/Draft。顶评／评审／行评分别为 28／1／0 和 383／30／0，两边各类均读至首个空页。合同发令唯一，本人交付标记零命中。 [作者恢复 G00 约定](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L298-L302) · [原正式发布检查点](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md#L78-L110) · [正式发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7652656972)

固定 time 和历史 source-master 的两条原句均本侧一次、对侧零次。实时 direct master 与 time 两文件各自同 Blob。实时身份由完整引用及提交对象确定。P9.7 的实时排他条件在此分支关系下失效。 [time flags](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [time panic](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 flags](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [历史 panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [direct master flags](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [direct master panic](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

工作令第 31 条的历史署名和合同 261 的七批停点有固定出处。本轮 Owner 恢复五批后由 X15 接续协调与发表。本人加载 16 项项目材料、MA 1.1-r10.359 共用十五条全文与配套，以及 Mnemosyne 局部接收与命名，共 28 项。完整本地 P9、项目程序和脚本、预处理、编译链接、Graphviz、VM、真实 I/O、安全测试和项目运行均为 NOT_RUN。实际发表后的 G04 另留本人核回。 [角色、恢复与作者终点](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610) · [项目反编造协议与机械门](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L96) · [暂态先核效果、回读与限制](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L30-L69) · [复用、独审及止损](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L41-L61)
