---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215
batch: 215
packet: 285
record_type: successor_contract
evidence_class: 阶段 2 固定源码、普通有效对象、具名原笔与实际发表回读
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-215
design_task_id: 01a28e8a-1f7c-7c30-8a7d-2af0931a76e9
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
coordination_and_publication: MYOS2-A-X16
subscription: existing
date: '2026-12-19'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: ab5082b86f47
previous_lead_short12: 00e629e46a3a
adopted_independent_original_sha256_short12: d3e6b8bd40ba
phase: 2
status: final
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
successor_author: UNASSIGNED
successor_independent_review: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
actual_publication_commit: PENDING_X16
actual_G04: PENDING_PUBLICATION
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_P6: 0/0/0
open_questions:
- R211-02 的两种案名用途、D 的实际出处、C02 十四个谓词和九步迁移分别复核。
- R214-01 的四次宏实参、字段地址、读值和 int 返回分别复核。
- R214-02 的十二个旧动作摘录、逐案省略与完整键分别复核。
- 64 个旧技术待证保留各自原件、原授权与可信实例证据门。
- MyOS2:215:U215-01 限定同一实例的容量字段与登记扫描调用观察。
inputs_read:
- mykernel/block/genhd.c
- mykernel/block/part_core.c
- mykernel/include/linux/block/genhd.h
- mykernel/include/linux/block/blk_types.h
- mykernel/include/linux/fs/fs.h
- mykernel/block/bdev.c
- mykernel/include/linux/kernel/kdev_t.h
- mykernel/include/linux/kernel/err.h
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/drivers/ata/myos_libata.c
- mykernel/drivers/base/core.c
- mykernel/lib/list/hash_list.h
- mykernel/lib/list/hash_list_types.h
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/time/timer/timer.c
- mykernel/sched/task/pid.c
- mykernel/drivers/base/map.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-cdev-range-map213-reviewed-hlist-membership214.md
- agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md
- snapshots/window-211-215/round-213/reviewer-notes/original.md
- snapshots/window-211-215/round-214/reviewer-notes/original.md
- snapshots/window-211-215/round-214/after-exec/verified.json
- snapshots/window-211-215/work-214/author/author-g04.json
- snapshots/window-211-215/work-214/author/author-stop.json
- snapshots/window-211-215/round-214/author-g00/verified.json
- snapshots/window-211-215/owner-resume.bound.json
- snapshots/window-211-215/resume-check.json
personal_reading:
  required_entries: 28
  confirmed_segments: 13
  last_entry: 27
  last_physical_line: 572
  missing: []
  ledger_sha256_short12: 6e4848a29e61
required_reading:
- entry: 0
  name: 00-work-order.md
  range:
  - 1
  - 610
  sha256_short12: 199d80aca4e3
- entry: 1
  name: README.md
  range:
  - 1
  - 52
  sha256_short12: 3eacc59b473a
- entry: 2
  name: conventions.md
  range:
  - 1
  - 63
  sha256_short12: 78cf52c177ed
- entry: 3
  name: 00-gpt-task-protocol-v2.md
  range:
  - 1
  - 117
  sha256_short12: 3a38f239f4a8
- entry: 4
  name: 18-deferred-findings-and-resume.md
  range:
  - 1
  - 108
  sha256_short12: 87611ad53e68
- entry: 5
  name: 24-chatgpt-specialist-conversation-separation.md
  range:
  - 1
  - 41
  sha256_short12: 9fbdaf9a174b
- entry: 6
  name: 28-review-and-next-batch-same-turn.md
  range:
  - 1
  - 45
  sha256_short12: 3c4665950f27
- entry: 7
  name: 63-github-write-retry-and-readback.md
  range:
  - 1
  - 79
  sha256_short12: a60f26834a71
- entry: 8
  name: 79-work-package-sizing-and-pro-review.md
  range:
  - 1
  - 68
  sha256_short12: 4170527390d2
- entry: 9
  name: 110-owner-communication-and-delivery-continuity.md
  range:
  - 1
  - 58
  sha256_short12: e2f8e1ad062d
- entry: 10
  name: 124-model-routing-and-pro-message-budget.md
  range:
  - 1
  - 65
  sha256_short12: 256e51a561a5
- entry: 11
  name: 193-mainline-context-thresholds-and-model-availability.md
  range:
  - 1
  - 68
  sha256_short12: 94610f2cbccc
- entry: 12
  name: 194-owner-continuity-and-copyable-return.md
  range:
  - 1
  - 140
  sha256_short12: b48ecd092860
- entry: 13
  name: 198-repository-first-compact-relay.md
  range:
  - 1
  - 59
  sha256_short12: 078c013e797e
- entry: 14
  name: 210-mainline-c11-recovery-and-context-thresholds.md
  range:
  - 1
  - 67
  sha256_short12: 15df133f06ce
- entry: 15
  name: 223-mainline-c12-recovery-and-context-thresholds.md
  range:
  - 1
  - 122
  sha256_short12: 5663f6a293fe
- entry: 16
  name: 49-common-guidance-1.1-r10.359-release.md
  range:
  - 1
  - 17
  sha256_short12: 747381e11a89
- entry: 17
  name: 04-pack.md
  range:
  - 1
  - 35
  sha256_short12: d93ef66c34dc
- entry: 18
  name: 05-distribution.md
  range:
  - 1
  - 33
  sha256_short12: 2895ff5b585b
- entry: 19
  name: behavior-guidance-entry.md
  range:
  - 1
  - 49
  sha256_short12: b6f90a7ded46
- entry: 20
  name: model-registry.md
  range:
  - 1
  - 94
  sha256_short12: d028276fd654
- entry: 21
  name: README.md
  range:
  - 1
  - 44
  sha256_short12: 6470d9888f7e
- entry: 22
  name: receive-mnemosyne-handoff.md
  range:
  - 1
  - 86
  sha256_short12: 27c9c8ae49f3
- entry: 23
  name: human-approved-spec.md
  range:
  - 186
  - 205
  sha256_short12: 6565dda20b88
- entry: 24
  name: project-research-display-name-registry-v0.1.md
  range:
  - 445
  - 595
  sha256_short12: 44623fc0b5cd
- entry: 25
  name: README.md
  range:
  - 1
  - 19
  sha256_short12: 2022395d8ee4
- entry: 26
  name: README.md
  range:
  - 1
  - 94
  sha256_short12: 8a04c2610fe0
- entry: 27
  name: FULL-RULES.md
  range:
  - 1
  - 572
  sha256_short12: c875594cc212
source_versions:
  GH:
    version: a039d9803ade
    path: mykernel/block/genhd.c
    sha256_short12: 4ef990e4073b
    git_blob_of_bytes_short12: 605a982b099a
    bytes: 4742
    LF: 203
  PC:
    version: a039d9803ade
    path: mykernel/block/part_core.c
    sha256_short12: 59967c4e1245
    git_blob_of_bytes_short12: 0fd1d52241a7
    bytes: 7084
    LF: 293
  GHd:
    version: a039d9803ade
    path: mykernel/include/linux/block/genhd.h
    sha256_short12: 4e3a69a47149
    git_blob_of_bytes_short12: 6d9b3ba5295b
    bytes: 8712
    LF: 291
  BT:
    version: a039d9803ade
    path: mykernel/include/linux/block/blk_types.h
    sha256_short12: 7b9303e8ab77
    git_blob_of_bytes_short12: a376f0aed591
    bytes: 17648
    LF: 543
  FS:
    version: a039d9803ade
    path: mykernel/include/linux/fs/fs.h
    sha256_short12: a05313d1cfc5
    git_blob_of_bytes_short12: fe527991618b
    bytes: 121597
    LF: 3508
  BD:
    version: a039d9803ade
    path: mykernel/block/bdev.c
    sha256_short12: 3f5fe8bc1c48
    git_blob_of_bytes_short12: 8f675b9d5573
    bytes: 9504
    LF: 383
  KD:
    version: a039d9803ade
    path: mykernel/include/linux/kernel/kdev_t.h
    sha256_short12: 36d955513261
    git_blob_of_bytes_short12: bf05dd06471e
    bytes: 2075
    LF: 82
  ERR:
    version: a039d9803ade
    path: mykernel/include/linux/kernel/err.h
    sha256_short12: 857d62af480e
    git_blob_of_bytes_short12: 7cef4a3857f9
    bytes: 1620
    LF: 71
  ENO:
    version: a039d9803ade
    path: mykernel/include/uapi/asm-generic/errno-base.h
    sha256_short12: 14ba3fde1b5a
    git_blob_of_bytes_short12: 8705e60aee51
    bytes: 1665
    LF: 42
  TYP:
    version: a039d9803ade
    path: mykernel/include/linux/kernel/types.h
    sha256_short12: 455ddf978d1c
    git_blob_of_bytes_short12: ef531baa8317
    bytes: 6524
    LF: 240
  LL:
    version: a039d9803ade
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    sha256_short12: e169e4f1c4f8
    git_blob_of_bytes_short12: 101d49bbd30f
    bytes: 906
    LF: 41
  ULL:
    version: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    sha256_short12: 99eec9bd74a3
    git_blob_of_bytes_short12: 14802a5ae5f4
    bytes: 874
    LF: 38
  POS:
    version: a039d9803ade
    path: mykernel/include/uapi/asm-generic/posix_types.h
    sha256_short12: 7777dfce7eee
    git_blob_of_bytes_short12: 0246766d9a75
    bytes: 2559
    LF: 101
  ATA:
    version: a039d9803ade
    path: mykernel/drivers/ata/myos_libata.c
    sha256_short12: 6d45c66d746b
    git_blob_of_bytes_short12: a0e718a2336a
    bytes: 11333
    LF: 451
  DEV:
    version: a039d9803ade
    path: mykernel/drivers/base/core.c
    sha256_short12: 44aa9cbca770
    git_blob_of_bytes_short12: 8c270d2f2e7e
    bytes: 7471
    LF: 259
  HL:
    version: a039d9803ade
    path: mykernel/lib/list/hash_list.h
    sha256_short12: 3941aeba1e7b
    git_blob_of_bytes_short12: 91330c9d43a6
    bytes: 6895
    LF: 287
  HT:
    version: a039d9803ade
    path: mykernel/lib/list/hash_list_types.h
    sha256_short12: ebf03cddd902
    git_blob_of_bytes_short12: d3fab0640554
    bytes: 295
    LF: 16
  RO:
    version: a039d9803ade
    path: mykernel/include/linux/kernel/asm-generic/rwonce.h
    sha256_short12: 91796959785e
    git_blob_of_bytes_short12: 43007188d892
    bytes: 3099
    LF: 91
  TM:
    version: a039d9803ade
    path: mykernel/time/timer/timer.c
    sha256_short12: 46b6a78ddb56
    git_blob_of_bytes_short12: '753350236555'
    bytes: 26134
    LF: 872
  PID:
    version: a039d9803ade
    path: mykernel/sched/task/pid.c
    sha256_short12: 9dc20318c9a4
    git_blob_of_bytes_short12: 2e6b8a1510d7
    bytes: 12400
    LF: 512
  MAP:
    version: a039d9803ade
    path: mykernel/drivers/base/map.c
    sha256_short12: b4bcd33843ec
    git_blob_of_bytes_short12: 1a5c2c444442
    bytes: 3192
    LF: 159
  OPT:
    version: a039d9803ade
    path: mykernel/scripts/options_flags.cmake
    sha256_short12: 67d64e8ae02f
    git_blob_of_bytes_short12: 6019436417ad
    bytes: 2658
    LF: 84
  PAN:
    version: a039d9803ade
    path: mykernel/debug/panic.c
    sha256_short12: 08104a5fa836
    git_blob_of_bytes_short12: 2e9d5b195559
    bytes: 6472
    LF: 213
  HOPT:
    version: e8e60cd19540
    path: mykernel/scripts/options_flags.cmake
    sha256_short12: fb42dce04a4a
    git_blob_of_bytes_short12: 69f129d529fe
    bytes: 2546
    LF: 78
  HPAN:
    version: e8e60cd19540
    path: mykernel/debug/panic.c
    sha256_short12: 45f2862ffa29
    git_blob_of_bytes_short12: a66882bf491d
    bytes: 6476
    LF: 213
  DOPT:
    version: 265f8a5a04cd
    path: mykernel/scripts/options_flags.cmake
    sha256_short12: 67d64e8ae02f
    git_blob_of_bytes_short12: 6019436417ad
    bytes: 2658
    LF: 84
  DPAN:
    version: 265f8a5a04cd
    path: mykernel/debug/panic.c
    sha256_short12: 08104a5fa836
    git_blob_of_bytes_short12: 2e9d5b195559
    bytes: 6472
    LF: 213
  C284:
    version: 00e629e46a3a
    path: agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md
    sha256_short12: 68473b5ebb6d
    git_blob_of_bytes_short12: 8a0e72571dc5
    bytes: 161386
    LF: 1202
  AD213:
    version: 00e629e46a3a
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md
    sha256_short12: 8527c1edda2a
    git_blob_of_bytes_short12: e1447e2002b2
    bytes: 52911
    LF: 433
  CP213:
    version: 00e629e46a3a
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-cdev-range-map213-reviewed-hlist-membership214.md
    sha256_short12: 6ca005c018ea
    git_blob_of_bytes_short12: db0ee5d15fbe
    bytes: 11351
    LF: 188
  C282:
    version: 00e629e46a3a
    path: agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md
    sha256_short12: 50c5ac27e4a7
    git_blob_of_bytes_short12: 83f0730afa2f
    bytes: 94862
    LF: 557
  C251:
    version: 00e629e46a3a
    path: agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
    sha256_short12: 1af29e9f1ae5
    git_blob_of_bytes_short12: 09d94413b4d8
    bytes: 40217
    LF: 396
  C258:
    version: 00e629e46a3a
    path: agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md
    sha256_short12: 414671a75c22
    git_blob_of_bytes_short12: fe76ea68b23b
    bytes: 35453
    LF: 264
  WO:
    version: 00e629e46a3a
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    sha256_short12: 199d80aca4e3
    git_blob_of_bytes_short12: ddc6117ded77
    bytes: 90690
    LF: 610
  RETRY:
    version: 00e629e46a3a
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    sha256_short12: a60f26834a71
    git_blob_of_bytes_short12: 2dd70d822b3b
    bytes: 6281
    LF: 79
  CONV:
    version: 00e629e46a3a
    path: agent-workspace/conventions.md
    sha256_short12: 78cf52c177ed
    git_blob_of_bytes_short12: ca21465d1319
    bytes: 6041
    LF: 63
  PRO:
    version: 00e629e46a3a
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    sha256_short12: 3a38f239f4a8
    git_blob_of_bytes_short12: ebb0e304cf48
    bytes: 10239
    LF: 117
  M213:
    version: ec37b2660cd3
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md
    sha256_short12: 39da041bb154
    git_blob_of_bytes_short12: 7afe3afc38c6
    bytes: 32517
    LF: 289
  T213:
    version: ec37b2660cd3
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md
    sha256_short12: 27fb92938f75
    git_blob_of_bytes_short12: 679f977359fc
    bytes: 77976
    LF: 578
  A213:
    version: ec37b2660cd3
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml
    sha256_short12: 8af01894f93a
    git_blob_of_bytes_short12: f7b45f750652
    bytes: 429576
    LF: 3072
  B213:
    version: ec37b2660cd3
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot
    sha256_short12: 71a1f230624a
    git_blob_of_bytes_short12: 34d7273b3e78
    bytes: 441944
    LF: 3055
  D213:
    version: ec37b2660cd3
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml
    sha256_short12: f3fd0791c6dc
    git_blob_of_bytes_short12: 9353dd80a875
    bytes: 586728
    LF: 1976
  E213:
    version: ec37b2660cd3
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md
    sha256_short12: f051ae49f179
    git_blob_of_bytes_short12: 48bdf9dbfa88
    bytes: 421820
    LF: 1620
  M214:
    version: ab5082b86f47
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md
    sha256_short12: 1635979b143e
    git_blob_of_bytes_short12: d819b5b6ef90
    bytes: 59633
    LF: 466
  T214:
    version: ab5082b86f47
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md
    sha256_short12: 4943f0f340e9
    git_blob_of_bytes_short12: eec9ac6ede49
    bytes: 156503
    LF: 1198
  A214:
    version: ab5082b86f47
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml
    sha256_short12: 51a2ffb89218
    git_blob_of_bytes_short12: e44205faed70
    bytes: 311366
    LF: 1069
  B214:
    version: ab5082b86f47
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot
    sha256_short12: 12eb2d156e8f
    git_blob_of_bytes_short12: ccba3b5f39ae
    bytes: 322044
    LF: 1036
  D214:
    version: ab5082b86f47
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
    sha256_short12: 11a17f1313d4
    git_blob_of_bytes_short12: 44c196272970
    bytes: 922839
    LF: 3213
  E214:
    version: ab5082b86f47
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md
    sha256_short12: 657015bfaa16
    git_blob_of_bytes_short12: 3b11f02464cf
    bytes: 1043160
    LF: 2757
  I213:
    version: 留存
    path: snapshots/window-211-215/round-213/reviewer-notes/original.md
    sha256_short12: ca7d5728b991
    git_blob_of_bytes_short12: e9667dd94074
    bytes: 48697
    LF: 339
  I214:
    version: 留存
    path: snapshots/window-211-215/round-214/reviewer-notes/original.md
    sha256_short12: d3e6b8bd40ba
    git_blob_of_bytes_short12: 9e2f771842d1
    bytes: 46221
    LF: 339
  XR214:
    version: 留存
    path: snapshots/window-211-215/round-214/after-exec/verified.json
    sha256_short12: c2c5c95e2c92
    git_blob_of_bytes_short12: c59aa4f7dab1
    bytes: 4208
    LF: 226
  AR214:
    version: 留存
    path: snapshots/window-211-215/work-214/author/author-g04.json
    sha256_short12: dcba3f4f67da
    git_blob_of_bytes_short12: 7b833a1a4b8a
    bytes: 3825
    LF: 124
  STOP214:
    version: 留存
    path: snapshots/window-211-215/work-214/author/author-stop.json
    sha256_short12: db3b279d5d28
    git_blob_of_bytes_short12: c6bb07a9d7ac
    bytes: 6749
    LF: 261
  G00214:
    version: 留存
    path: snapshots/window-211-215/round-214/author-g00/verified.json
    sha256_short12: bd3a283a2691
    git_blob_of_bytes_short12: 61c1c7b02574
    bytes: 4481
    LF: 231
  OWNER:
    version: 留存
    path: snapshots/window-211-215/owner-resume.bound.json
    sha256_short12: 7395856a83dd
    git_blob_of_bytes_short12: 6451ea063441
    bytes: 1723
    LF: 42
  RESUME:
    version: 留存
    path: snapshots/window-211-215/resume-check.json
    sha256_short12: 1899c8516232
    git_blob_of_bytes_short12: 6f63d3dbefd4
    bytes: 3301
    LF: 74
definition_ranges_bytes_LF_sha256_short12:
  GH:
  - 35–43=263/9/fe4ed08a8c94
  - 46–61=390/16/675437598f09
  - 72–117=1157/46/b18bbc49bbf2
  - 109=25/1/516156c0a696
  - 112–114=103/3/4a975e157b60
  - 117=13/1/d726f412ba0a
  PC:
  - 93–99=241/7/a44425ab35e8
  - 96–97=96/2/df2846d20967
  GHd:
  - 24=30/1/21c2b3be5b70
  - 86–105=522/20/e7fd4770aeca
  - 151=57/1/95debb376940
  - 159–161=101/3/50006d67119f
  - 199–201=91/3/9b8b893e4a5e
  - 203–205=92/3/4de02b24e085
  - 207–209=114/3/f9c7ac64caf4
  - 211–213=98/3/a373ac4bc08b
  BT:
  - 32–37=128/6/96507c7cef8d
  - 43–54=357/12/bcf717e45ae1
  - 62–65=135/4/cd42c20b18b2
  FS:
  - 61=45/1/be0e88b1f435
  - 582=20/1/ed0f485ce4c9
  - 801–803=85/3/5493aadb199c
  - 810–812=95/3/2f3ff6c60814
  BD:
  - 151–157=167/7/bcf6d0cdab82
  - 292–295=94/4/abea97c63dd4
  - 337=14/1/361e85184799
  KD:
  - 7–8=67/2/8db2d58d0197
  - 12=51/1/8f5fda4286d2
  ERR:
  - 15=24/1/f8151a101a23
  - 18–20=92/3/ca7c2d0feeff
  - 26–29=77/4/cd5ac27293a0
  - 31–34=76/4/12404dc0d5c9
  - 36–39=90/4/fefdb1eea752
  ENO:
  - 12=50/1/ea7ca1d6c9f1
  - 28=43/1/e4a274862462
  TYP:
  - 29–32=99/4/eec5fdd82dc3
  - 62=36/1/90aad84e656f
  - 143=25/1/5eee44f97026
  - 168=42/1/a5b10255ba01
  LL:
  - 21=21/1/4fe476009c20
  ULL:
  - 30–34=152/5/53f286e8fd89
  POS:
  - 89=38/1/05335d4d6768
  ATA:
  - 317=36/1/ae1ffbb56261
  - 415–419=92/5/7091a7aa13d1
  DEV:
  - 65–69=88/5/d31ce723bd4c
  - 77–89=241/13/d95cc45eef47
  - 99–109=242/11/b999a4fdca67
  - 145–147=42/3/34630fae747a
  HL:
  - 119–121=81/3/010cecddd725
  - 263–267=145/5/28f626e7a00d
  - 277–284=196/8/b8991ca53f34
  HT:
  - 5–15=148/11/7806542f88cd
  RO:
  - 45–52=206/8/32be8295e64a
  TM:
  - 123=53/1/25276e5b607c
  PID:
  - 338=41/1/69fc4d9f5de7
  MAP:
  - 116–137=492/22/bca6803decee
  CONV:
  - 6=196/1/35a326e1d050
  PRO:
  - 22–32=890/11/9b2b2a2f6711
  - 34–46=1457/13/c2afdeae4873
  - 55–69=902/15/0f999274fdce
  RETRY:
  - 1–79=6281/79/a60f26834a71
---

# 第 215 批合同　块设备容量的扇区数、字节数与登记扫描请求

维护者看到磁盘容量时，需要知道它读自整盘还是某一分区、是否同时写到了 inode，以及登记函数是否采用扫描的返回值。以一个整盘、一个分区和同一登记后缀合并核对三个问题。交付限固定版本文档和可独立复算的有界值。

## 发令、214 裁定与本窗停点

Owner 在 X16 原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415 恢复 211–215，承接节奏轮 01a277b3-3e3d-7212-8fe0-8889d75dea13。工作令第 30、31 条、Owner 现行决定及 MA 1.1-r10.359 生效。MYOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）唯一协调、采纳和发表。设计者本人实读 28 项、13 段，最后收到 FULL-RULES.md L572。仅现有订阅。可见型号及档位按端记录，后台认证 UNATTESTED。

214 的正式入口在 lead 00e629e46a3a，同次含 284、213 裁定和检查点。213 具名原笔 339 行以唯一原字节嵌入，公开物理行＝原笔行＋94。执行 214 为 ab5082b86f47，直接父 ec37b2660cd3，六件纯新增，旧树 2608 项、执行树 2614 项。EXEC-74（01a28e56-26c6-7781-b55a-d5eaf5d757d1，gpt-6.2-sol / max）于上海 20:46:35 取得首 G00，X16 21:18:43 核执行 G04，作者本人 21:19:38 另核并在 21:20:27.150506 停笔。G00 的 559 个正项、1058 个负项在执行 G04 为 560、1057，PR17 普通评论由 429 到 430，PR16 为 51。活动与固定 Contents 中 E214 各以相应 raw 正文核 1,043,160 字节，两份留存的六件和独立 API Blob 均与固定 Git 相合。[C284](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md) [AD213](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md) [CP213](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-cdev-range-map213-reviewed-hlist-membership214.md) [作者原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7867732870)

| 214 六件 | 字节 | LF | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | --- | --- | --- |
| [M214](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/MANIFEST.md) | 59633 | 466 | d819b5b6ef90 | 1635979b143e |
| [T214](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md) | 156503 | 1198 | eec9ac6ede49 | 4943f0f340e9 |
| [A214](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml) | 311366 | 1069 | e44205faed70 | 51a2ffb89218 |
| [B214](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot) | 322044 | 1036 | ccba3b5f39ae | 12eb2d156e8f |
| [D214](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml) | 922839 | 3213 | 44c196272970 | 11a17f1313d4 |
| [E214](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md) | 1043160 | 2757 | 3b11f02464cf | 657015bfaa16 |

REVIEW-214（01a28e76-6090-7291-be9b-20c05c4c1000，gpt-6.2-astra / max）于上海 21:41:16 在 I214 签署，X16 已采纳。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。P6 作者与独审各为 6/6/0。两份 hlist 图各有 56 格、35 实取、21 零格、35 次取边，三案样本为 21/12/9/12。I214 为 339 行、46,221 字节，SHA-256 短 12 为 d3e6b8bd40ba。X16 同次发表 214 裁定、检查点及本合同，后任从实际发表提交重开三件，核 I214 全字节唯一嵌入并实测偏移、外签、时间和回读。设计时公开提交和偏移待产生。[同轮裁定](reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md) [同轮检查点](checkpoints/2026-12-19-hlist-membership214-reviewed-block-capacity-views215.md)

285 设计时为 3/5、X16=13、换代 13/20。214 裁定、检查点及 285 发表回读后方为 4/5、X16=14、14/20。215 无五批暂停。等该次 G04 后由 X16 另行实派，当前 215 作者和独审未指派、业务写者零、首 G00 未取、结果目录未建。215 裁定、检查点与 216 合同发表回读后达 5/5、X16=15、15/20，停在派 216 作者前，等 Owner 原处续令。仍有工作时 220、240、260、280 批收尾回读后交接，仍每五批暂停。到 300 或提前完成全部分析即停。历史 C12=9、C13=1、X14=22、X15=10。

## 选题与固定源码

固定主线目录有 878 份 Markdown、3 份 YAML，其中直接子级合同 220 份。固定执行工单有 656 份 Markdown、429 份 YAML、206 份 DOT。在这两棵树的以上后缀内按完整标识符检索 set_capacity、bdev_set_nr_sectors、bdev_nr_bytes、get_capacity 和 disk_scan_partitions，均为零命中。188 已分析识别字到 ATA n_sectors，181 已分析显式主号的区间、MKDEV 和 device_add 调用点，212 已分析 inode 登记与查号。285 从已给扇区数及已正常完成的登记前缀起，沿容量存储、两种读取单位和条件扫描包装到后缀返回。[C258 L158–160](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md#L158-L160) [C251 L275–283](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L275-L283) [C282 L408–420](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L408-L420)

固定 time @ a039d9803ade。先读完整相关定义，再收窄到实际断言。GH L35–43 沿 G.part0 写 bd_nr_sectors。L40 是注释。PC L93–99 的文件内静态函数按顺序调用 i_size_write、写 bd_nr_sectors。该 PC 函数可由题设直接进入，仅作独立源码夹具。ATA L317 给 GH 中整盘 setter 的真实实参，ATA L417 和 L419 仅证调用先后。前批容量计算和设备编号的原签继续有效。GH L112–117 才是本批登记后缀，BD L151–157、GH L46–61、GHd L159–161、199–213 为直接依赖。两件扫描/登记名字须指到各自定义。这里的 scan 请求止于固定包装器的查询边界。

| 别名及固定路径 | 完整 Git Blob / SHA-256 短 12 | 取证物理行 |
| --- | --- | --- |
| GH · [GH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c) mykernel/block/genhd.c | 605a982b099a / 4ef990e4073b | 35–43、46–61、72–117、109、112–114、117 |
| PC · [PC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/part_core.c) mykernel/block/part_core.c | 0fd1d52241a7 / 59967c4e1245 | 93–99、96–97 |
| GHd · [GHd](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/genhd.h) mykernel/include/linux/block/genhd.h | 6d9b3ba5295b / 4e3a69a47149 | 24、86–105、151、159–161、199–201、203–205、207–209、211–213 |
| BT · [BT](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h) mykernel/include/linux/block/blk_types.h | a376f0aed591 / 7b9303e8ab77 | 32–37、43–54、62–65 |
| FS · [FS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h) mykernel/include/linux/fs/fs.h | fe527991618b / a05313d1cfc5 | 61、582、801–803、810–812 |
| BD · [BD](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c) mykernel/block/bdev.c | 8f675b9d5573 / 3f5fe8bc1c48 | 151–157、292–295、337 |
| KD · [KD](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h) mykernel/include/linux/kernel/kdev_t.h | bf05dd06471e / 36d955513261 | 7–8、12 |
| ERR · [ERR](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h) mykernel/include/linux/kernel/err.h | 7cef4a3857f9 / 857d62af480e | 15、18–20、26–29、31–34、36–39 |
| ENO · [ENO](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h) mykernel/include/uapi/asm-generic/errno-base.h | 8705e60aee51 / 14ba3fde1b5a | 12、28 |
| TYP · [TYP](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) mykernel/include/linux/kernel/types.h | ef531baa8317 / 455ddf978d1c | 29–32、62、143、168 |
| LL · [LL](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f / e169e4f1c4f8 | 21 |
| ULL · [ULL](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 / 99eec9bd74a3 | 30–34 |
| POS · [POS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/posix_types.h) mykernel/include/uapi/asm-generic/posix_types.h | 0246766d9a75 / 7777dfce7eee | 89 |
| ATA · [ATA](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c) mykernel/drivers/ata/myos_libata.c | a0e718a2336a / 6d45c66d746b | 317、415–419 |
| DEV · [DEV](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/core.c) mykernel/drivers/base/core.c | 8c270d2f2e7e / 44aa9cbca770 | 65–69、77–89、99–109、145–147 |
| HL · [HL](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h) mykernel/lib/list/hash_list.h | 91330c9d43a6 / 3941aeba1e7b | 119–121、263–267、277–284 |
| HT · [HT](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list_types.h) mykernel/lib/list/hash_list_types.h | d3fab0640554 / ebf03cddd902 | 5–15 |
| RO · [RO](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h) mykernel/include/linux/kernel/asm-generic/rwonce.h | 43007188d892 / 91796959785e | 45–52 |
| TM · [TM](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/time/timer/timer.c) mykernel/time/timer/timer.c | 753350236555 / 46b6a78ddb56 | 123 |
| PID · [PID](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/pid.c) mykernel/sched/task/pid.c | 2e6b8a1510d7 / 9dc20318c9a4 | 338 |
| MAP · [MAP](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c) mykernel/drivers/base/map.c | 1a5c2c444442 / b4bcd33843ec | 116–137 |
| CONV · [CONV](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/conventions.md) agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | 6 |
| PRO · [PRO](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/tasks/00-gpt-task-protocol-v2.md) agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | 22–32、34–46、55–69 |
| RETRY · [RETRY](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md) agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | 1–79 |

G 是整盘的 gendisk_s 对象，G.part0=&B0。P 是同盘另一独立分区对象。B0.bd_inode=&I0，P.bd_inode=&Ip。G、B0、P、I0、Ip、登记用的 B0.bd_device 与下表普通返回对象均有效且身份稳定。给定 x86_64、小端、8 位字节，sector_t 为 64 位无符号，loff_t 为有符号 64 位，选用 BT L32–34 的 SECTOR_SHIFT=9。判读范围内的转型、左移和 dev_t 组合均可表示。字节数从转换后的 loff_t 左移，起始扇区另读。inode.i_size 独立观察。判定采用本次 ERR L15、L18–20、L26–39 的普通指针/错误指针约定。配置、编译绑定与实际设备观测保留技术待证。

## 容量、读值与登记后缀的八个夹具

每个 W 案从同一独立副本开始。B0 的 (bd_start_sect, bd_nr_sectors, I0.i_size)=(7,4,3072)，P 的对应三值=(11,3,17)。元组前两项单位为扇区，末项为字节。G.major=8、first_minor=3、minors=16。B0.bd_device.devt 为该合法号，B0.bd_dev、I0.i_rdev、I0.i_ino 初值各 0。已正常走完 GH L109，局部 int ret 为 −EINVAL，G.part0、devt 仍为给定值。此条为八案入口，不重做 181。本口径与 DEV L67、L77–89、L99–109、L145–147 上合法父对象和正常返回的外部调用相容。外部调用内部与有无实际节点均在模型之外。

整盘写指 set_capacity(&G,n)，直接设置指题设单独调用 bdev_set_nr_sectors(b,n)。按表先做准备和测量，随后只沿 GH L112–117。LOOKUP 型为 blk_dev_s *，题设将 GH L56 的 blkdev_get_by_dev(dev,mode) 视作正常返回的边界。普通结果 &Q 是有效的、可按 ERR 定义识别为非错误的 blk_dev_s *。错误结果为 ERR_PTR(−ENXIO)，只作指针分类和向 long 再到 int 的返回传递。BD L292–294 与 L337 仅标明这两种返回形态在活动代码中的来源，未设计真实打开、遍历或设备 I/O。容量为零的案不给查询值，不向未调用函数分配返回或操作数。

| 案 | 准备调用（十进制） | 若查询的题给结果 | 判读重点 |
| --- | --- | --- | --- |
| W01 | 无准备写 | 普通 &Q | 保留整盘与 inode 的不同初值 |
| W02 | 整盘写 0 | 未调用 | 扇区数清零后仍可独立读 inode |
| W03 | 整盘写 1 | 普通 &Q | 一个扇区的读数及有类型的扫描返回 |
| W04 | 整盘写 33 | 错误指针 −ENXIO | 区分已经保存的登记返回和内层扫描返回 |
| W05 | 直接设置 B0 为 0 | 未调用 | 与 W02 对照同扇区值的 inode 写入 |
| W06 | 直接设置 B0 为 17179869185 | 错误指针 −ENXIO | 大于 32 位的扇区数、可表示的字节值 |
| W07 | 直接设置 P 为 16 | 普通 &Q | 分区有写，整盘查询与扫描读 B0 |
| W08 | 直接设置 B0 为 7，再整盘写 7 | 普通 &Q | 两次赋值的对象、先后及同值写 |

每次准备前后和登记后缀返回后各作快照。分别调用或作为题外观察标明 get_start_sect、bdev_nr_sectors、bdev_nr_bytes、i_size_read、get_capacity，保留每条观察的对象、单位和有类型返回。这些读数不并入被研究登记函数自己的访存。每案列 G.part0、B0/P 的起始、计数、按数算的字节、各 inode 的 i_size，及 B0.bd_dev、I0.i_rdev、I0.i_ino。PC L96–97 两步之间要有中间态，GH L41 同值写亦算已执行的一次赋值。依源码区分字段左值、对象指针、取出的值、调用内返/外返和显式被弃返回。

纸面完成两项独立对照。C01 从公共初始对象依次整盘写 0、直接设置 P 为 9、直接设置 B0 为 4、整盘写 5。每步保留两个对象、两个 inode、前后值及两个单位的观察。C02 从 W02 的准备后状态直接调 disk_scan_partitions(&G,FMODE_READ)，只将本次 lookup 给为错误指针 −ENXIO，记录 dev_t、mode、输入、内外返回，并与 W02 的实际未调用逐项比。C 案不计入 W 的图格分母。

## 两份独立有向图与交叉核算

A 从固定定义逐项求值，由源行、操作数和短路条件构造有向邻接。B 独立用对象表和分支决策重建状态和事件，在 DOT 的实际 src -> dst 箭头属性内逐案放值。两件都附本件各案的分步记录、前后状态、分层返回。复开 A 的结构和 B 的真实属性分别核，禁止用 A 成品生成 B。下表边代表指定控制段，不代表 C 语言里平添一个函数。准备/观测的动作与登记后缀的事件分账。每次实际动作在其本案路径中只计一次。

| 边 | 真实方向 | 边界及动作 |
| --- | --- | --- |
| E1 | REG → ADDED | GH L112 调 BD L151–157 并返回 void。登记三写依次落实到 B0、I0、I0。 |
| E2 | ADDED → CHECKED | GH L113 取整盘容量。内层 GHd L203–205、外层 L211–213、非零条件及其值。 |
| E3 | CHECKED → DONE | 零，跳过 L114，L117 返回入口已保存的 int ret。 |
| E4 | CHECKED → LOOKED | 非零，L114 交 G 与 FMODE_READ，GH L56 以 disk_devt 和 mode 调查询，取得题给指针。 |
| E5 | LOOKED → SCAN_OK | GH L57 的 IS_ERR 为假，L60 返回 int 0。 |
| E6 | LOOKED → SCAN_ERROR | L57 为真，L58 经 PTR_ERR 取 long 值并返回可表示的 int。 |
| E7 | SCAN_OK → DONE | GH L114 的调用结果弃用。L117 返回原 ret。 |
| E8 | SCAN_ERROR → DONE | GH L114 的调用结果弃用。L117 返回原 ret。 |

每格给 edge_id、实际 src/dst、到达/未到达、测试真/假/未求值、取边次数和次序、对应真实事件范围及返回归属。到达 fork 的另一条出边要记已评估未取。源节点未达和无条件边各按实表示。每案有唯一终点 DONE。三层分别标 blkdev_get_by_dev 的指针、disk_scan_partitions 的 int、myos_device_add_disk 的 int。E5/E6 的内层返和 E7/E8 的外层接收弃用拆开。每次登记三写、准备写、宏求值、观察读各有自己的分母。源码未规定调用实参之间顺序时保留求值依赖而不编造顺序。

八案乘八边各 64 格。按题给入口两案走零分支、六案进查询，四次普通、两次错误。每路预期 36 个实取格、28 个零格、36 次取边。E 各从已冻结 A、B 独立取 W02、W04、W07 全八格，预期各 24/13/11/13。记录实际原行、含 LF 摘要、原字段、端点、值、所在事件和正文投影。零格与实取格同时重开。M/T 的总数、类型、单位及分层返回、D 的静态见证也各自重查相应成品有值行。作者与独审分别从明细复算输入、每案、字段写入、两项独立对照和各自的计数。这里只规定夹具及预期覆盖。

## R211-02　每一处原字、结果、谓词与调用范围

I214 L143、145、147 续开此项。先从 M213 L207 的八个关系和 T213 的二十九个关系起，对应 E214 L1850–1886 的索引、L2357 的说明、L2358–2394 的原行，再独立对应 D214 L2853–2889 的索引和 L3122–3158 的原行。下表每行列原索引行→正文行。M/T 在 213 各自把单行案键报为 actual_input 的原词留在其冻结时点。原字、使用该键导航、真正取值/动作/图格是不同命题。[E214 L2357–2365](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md#L2357-L2365) [D214 L3122–3125](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3122-L3125) [C284 L1003–1039](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1003-L1039)

| 序／原案 | 213 消费索引 → 正文 | E214 索引 → 正文 | D214 索引 → 正文 | A213 案键 / 有值 result / B213 有值 case 行 |
| --- | --- | --- | --- | --- |
| 01 W01 | M213:136 → M213:207 | 1850 → 2358 | 2853 → 3122 | 2608 / 2609 / 2604 |
| 02 W02 | M213:136 → M213:207 | 1851 → 2359 | 2854 → 3123 | 2641 / 2642 / 2635 |
| 03 W03 | M213:136 → M213:207 | 1852 → 2360 | 2855 → 3124 | 2674 / 2675 / 2666 |
| 04 W04 | M213:136 → M213:207 | 1853 → 2361 | 2856 → 3125 | 2707 / 2708 / 2697 |
| 05 W05 | M213:136 → M213:207 | 1854 → 2362 | 2857 → 3126 | 2762 / 2763 / 2750 |
| 06 W06 | M213:136 → M213:207 | 1855 → 2363 | 2858 → 3127 | 2811 / 2812 / 2797 |
| 07 W07 | M213:136 → M213:207 | 1856 → 2364 | 2859 → 3128 | 2914 / 2915 / 2898 |
| 08 W08 | M213:136 → M213:207 | 1857 → 2365 | 2860 → 3129 | 2947 / 2948 / 2929 |
| 09 S1 | T213:412 → T213:482 | 1858 → 2366 | 2861 → 3130 | 2399 / 2400 / 2403 |
| 10 W01 | T213:412 → T213:482 | 1859 → 2367 | 2862 → 3131 | 2608 / 2609 / 2604 |
| 11 W02 | T213:412 → T213:482 | 1860 → 2368 | 2863 → 3132 | 2641 / 2642 / 2635 |
| 12 C01 | T213:412 → T213:482 | 1861 → 2369 | 2864 → 3133 | 2964 / 2965 / 2944 |
| 13 C02 | T213:412 → T213:482 | 1862 → 2370 | 2865 → 3134 | 2974 / 2975 / 2952 |
| 14 S0 | T213:419 → T213:495 | 1863 → 2371 | 2866 → 3135 | 1611 / 1612 / 1617 |
| 15 S1 | T213:420 → T213:496 | 1864 → 2372 | 2867 → 3136 | 2399 / 2400 / 2403 |
| 16 S2 | T213:421 → T213:497 | 1865 → 2373 | 2868 → 3137 | 2463 / 2464 / 2465 |
| 17 S3 | T213:422 → T213:498 | 1866 → 2374 | 2869 → 3138 | 2508 / 2509 / 2508 |
| 18 S4 | T213:423 → T213:499 | 1867 → 2375 | 2870 → 3139 | 2553 / 2554 / 2551 |
| 19 S3 | T213:425 → T213:502 | 1868 → 2376 | 2871 → 3140 | 2508 / 2509 / 2508 |
| 20 S4 | T213:425 → T213:502 | 1869 → 2377 | 2872 → 3141 | 2553 / 2554 / 2551 |
| 21 W01 | T213:427 → T213:508 | 1870 → 2378 | 2873 → 3142 | 2608 / 2609 / 2604 |
| 22 W02 | T213:428 → T213:509 | 1871 → 2379 | 2874 → 3143 | 2641 / 2642 / 2635 |
| 23 W03 | T213:429 → T213:510 | 1872 → 2380 | 2875 → 3144 | 2674 / 2675 / 2666 |
| 24 W04 | T213:430 → T213:511 | 1873 → 2381 | 2876 → 3145 | 2707 / 2708 / 2697 |
| 25 W05 | T213:431 → T213:512 | 1874 → 2382 | 2877 → 3146 | 2762 / 2763 / 2750 |
| 26 W06 | T213:432 → T213:513 | 1875 → 2383 | 2878 → 3147 | 2811 / 2812 / 2797 |
| 27 W07 | T213:433 → T213:514 | 1876 → 2384 | 2879 → 3148 | 2914 / 2915 / 2898 |
| 28 W08 | T213:434 → T213:515 | 1877 → 2385 | 2880 → 3149 | 2947 / 2948 / 2929 |
| 29 W01 | T213:436 → T213:518 | 1878 → 2386 | 2881 → 3150 | 2608 / 2609 / 2604 |
| 30 W02 | T213:436 → T213:518 | 1879 → 2387 | 2882 → 3151 | 2641 / 2642 / 2635 |
| 31 W04 | T213:436 → T213:518 | 1880 → 2388 | 2883 → 3152 | 2707 / 2708 / 2697 |
| 32 W05 | T213:436 → T213:518 | 1881 → 2389 | 2884 → 3153 | 2762 / 2763 / 2750 |
| 33 W07 | T213:436 → T213:518 | 1882 → 2390 | 2885 → 3154 | 2914 / 2915 / 2898 |
| 34 W06 | T213:437 → T213:519 | 1883 → 2391 | 2886 → 3155 | 2811 / 2812 / 2797 |
| 35 W08 | T213:437 → T213:519 | 1884 → 2392 | 2887 → 3156 | 2947 / 2948 / 2929 |
| 36 C01 | T213:439 → T213:523 | 1885 → 2393 | 2888 → 3157 | 2964 / 2965 / 2944 |
| 37 C02 | T213:439 → T213:523 | 1886 → 2394 | 2889 → 3158 | 2974 / 2975 / 2952 |

E215 对上列每一个 E214 消费点，从 A213 原字节重取含缩进、冒号和 LF 的案名，作 case_key_literal 的直接依据。同时把该键对结果的作用写成 navigation。A 的下一 result 和 B 的有值 case 按实际所用字段分别作直接证。例 W08，A213 L2947 是七字节、1 LF、7fba46ff65fe，A213 L2948 是 686 字节、1 LF、a750102909ab。B213 L2929 是 688 字节、1 LF、b28dba27d9d3。旧 M/T 的结论、冻结索引和用于证明原字的旧行不得互换。

D215 对上列每一个 D214 消费点分别重取原有字段、原声明及 evidence_projection，复开 E214 指定行和 A213 案键本身。分别列旧 D 能由原件确认的路径、新 D 实际取字路径、取 result 的路径，精确到 field。直接取 A 原字则给 A 行，经 E 取字则给 E 的具体字段及追溯到 A 的行。核双路一致时说明哪一路作取值、哪一路作核对。旧冻结声明仅见 navigation 时保留其原词，不能据字节相等推定旧作者取数过程。D 的每处见证有自己的选择，D/E 不能共用一个用途枚举覆盖多个断言。最终由独审从 D215/E215 各自的正文行和来源索引逆向逐条核 37+37。

保留 I214 已验的原关系。C284 L972–1069 及 E214/D214 所列的每个旧索引能独立回到其 211/212/213 固定版本。复核 211 五个 dcache 使用点的完整定义/窄类型窗，212 每图四个导航、E 的 26+3 个关系、每路各六案 errno、各 27 个样本。213 的 M 八、T 二十九，用 T213 L508–515 的每案九个图格、两路对应有向边和各自有值内容，依次重新取得 6、8、22、32、41、8、5、12 个时序事件及六中两空。跨号 W04/W07 回 T213 L482。两路各七条旧静态见证的 W02 十四、W03 二十七项传播、W04 的 −12 夹具回调分别按原事件复开。保留原字段角色和计数，新的两种用途按具体断言追加。[C284 L1039–1069](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1039-L1069) [T213 L508–515](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L508-L515)

T214 L1088–1102 的十五个索引与 L1165–1179 的十五行逐一配对。将十条 singular（1165–1168、1172–1175、1178–1179），四条 empty（1169、1170、1176、1177）和一次 move（1171）分别核。每条只把实际调用的定义和所取操作数/实有读写/返回列作直接证，另一谓词若只定位就注明。singular 的短路记录左值、左比较及实际求值的右式。最后两行从独立 S1 参照用例取数。empty 的宏层见 R214-01。

迁移 L1094→L1171 只用 C02 入口及两路各第 29–37 步的实际段，分别为 A214 L925–933、B214 L891–899。三次写是 &K.first、&C.pprev、&J.first，各有真实前后值和来源。顶层 void 取第 37 步。把 J、K、C 及入口、迁移后状态中真正使用的字段逐个列为实证，结果行若只定位整案或另作交叉核对要标明。本案全部 65 个动作内，两路各有其余 56 步在本调用外。不能把未触及的整案动作/终态全部作为某条谓词或这次调用的直接证据。独审须分别复开 T 的十五处、两个有值图和上述 74 个消费点，验证全项后才可具名判闭 R211-02。[T214 L1088–1102](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1088-L1102) [T214 L1165–1179](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1165-L1179) [A214 L925–933](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L925-L933) [B214 L891–899](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L891-L899)

| 旧 T 索引 → 正文 | 实际调用 | HL 定义 | A214 完整本次动作行 / SHA 短 12 | B214 完整本次动作行 / SHA 短 12 |
| --- | --- | --- | --- | --- |
| 1088 → 1165 | singular | 265–267 | 897–901 / 6e057436c1ec | 863–867 / 8d2fd785c6f9 |
| 1089 → 1166 | singular | 265–267 | 902–906 / 35e946ac93b3 | 868–872 / 2857ed8416ff |
| 1090 → 1167 | singular | 265–267 | 907–912 / 10014e4082eb | 873–878 / 7f58db6d39be |
| 1091 → 1168 | singular | 265–267 | 913–918 / 6ea50a537ad8 | 879–884 / d411960d2704 |
| 1092 → 1169 | empty | 119–121 | 919–921 / 5954fbbfa9ae | 885–887 / f70af96c9d9f |
| 1093 → 1170 | empty | 119–121 | 922–924 / f77dc286604d | 888–890 / 95b906ef43cb |
| 1094 → 1171 | move | 277–284 | 925–933 / d7419961a52c | 891–899 / e541b8d5bf3c |
| 1095 → 1172 | singular | 265–267 | 934–938 / 85e3004d9cc2 | 900–904 / f9fb7cbfe199 |
| 1096 → 1173 | singular | 265–267 | 939–943 / e3c3d3d03c69 | 905–909 / b41ca7785157 |
| 1097 → 1174 | singular | 265–267 | 944–949 / 9f7a83ed85cd | 910–915 / bfdc3ead364f |
| 1098 → 1175 | singular | 265–267 | 950–955 / efe19ed4cbc3 | 916–921 / 50cd18bbd141 |
| 1099 → 1176 | empty | 119–121 | 956–958 / b444bc33002a | 922–924 / 3b6e64b2bbda |
| 1100 → 1177 | empty | 119–121 | 959–961 / 566cbd567f08 | 925–927 / 2f4df1b000b3 |
| 1101 → 1178 | singular | 265–267 | 965–970 / 5aef47359244 | 929–934 / 9ca4121f4f5d |
| 1102 → 1179 | singular | 265–267 | 971–976 / f6f94d89dd8b | 935–940 / 3919b0a6ee3f |

## R214-01　四个 READ_ONCE 操作数及其返回

I214 L171 首开，旧 T214 在四条实读行中把宏实参写成槽地址。HL L119–121 实参是字段左值 h->first。RO L45–52 才对左值取地址，HT L8–15 确定字段指针类型。新 T、D、E 及任何实际复述处分开记录头指针、C 宏的实参表达式、实参经绑定的字段左值（类型 HList_s *）、宏内槽地址（HList_s **）、读出的 HList_s * 及 ! 后 int。保留旧错引和原时点，不以更正后的拼写倒填旧 T。

| 阶段／头 | T214 | A214 读行 | B214 读行 | 宏实参绑定 | 槽地址 | 读出 | int |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 前 J | 1169 | 920 | 886 | J.first | &J.first | &C | 0 |
| 前 K | 1170 | 923 | 889 | K.first | &K.first | NULL | 1 |
| 后 J | 1176 | 957 | 923 | J.first | &J.first | NULL | 1 |
| 后 K | 1177 | 960 | 926 | K.first | &K.first | &C | 0 |

四组各自读它所属图的入口、读与返回，含行尾摘要紧跟具体字段。机内读事件所记 storage 地址不是 C 宏调用文本。按冻结六件复搜旧四个拼写的所有解释和投影，指出是历史引述还是本批的有效表达式。独审从 HL/RO 和四次 A/B 事件独算两个阶段四个 int，再从 215 实际正文、见证、复述与索引逐项核对。形成与 R211-02 分开的具名裁定。[HL L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L119-L121) [RO L45–52](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L45-L52) [T214 L1169–1177](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1169-L1177)

## R214-02　十二个旧动作摘录与完整事件键

I214 L173 首开。C284 L970 要求部分投影标出 omitted_fields 并提供完整实物键。历史 U214-01 在 D214 L3200，以下行列出了 result 所指状态和从各自图取出的动作子集。完整事件行与有值状态行分别列出，步号从 1 起。作者须独立从 A 的事件序列、B 的各案事件及原箭头解码核实。

| D214 | 图／案 | result 行 | 完整事件行 | 原收录步号 | 原省略步号 | 旧见证 actual_W_edges 原行 |
| --- | --- | --- | --- | --- | --- | --- |
| 3202 | A214 / S3 | 654 | 656–664 | 2,4,6,7,8,9 | 1,3,5 | 无 W 格 |
| 3203 | A214 / S4 | 666 | 668–676 | 2,3,4,6,7,8,9 | 1,5 | 无 W 格 |
| 3204 | A214 / S5 | 678 | 680–689 | 2,3,4,5,6,8,9,10 | 1,7 | 无 W 格 |
| 3205 | A214 / W04 | 756 | 758–776 | 3,4,7,9,11,13,14,16,17,18,19 | 1,2,5,6,8,10,12,15 | 1035,1036,1037,1038,1039,1040,1041 |
| 3206 | A214 / W06 | 800 | 802–820 | 3,4,7,9,11,13,14,16,17,18,19 | 1,2,5,6,8,10,12,15 | 1049,1050,1051,1052,1053,1054,1055 |
| 3207 | A214 / W07 | 822 | 824–842 | 3,4,7,9,11,13,14,16,17,18,19 | 1,2,5,6,8,10,12,15 | 1056,1057,1058,1059,1060,1061,1062 |
| 3208 | B214 / S3 | 647 | 648–656 | 2,4,6,7,8,9 | 1,3,5 | 无 W 格 |
| 3209 | B214 / S4 | 657 | 658–666 | 2,3,4,6,7,8,9 | 1,5 | 无 W 格 |
| 3210 | B214 / S5 | 667 | 668–677 | 2,3,4,5,6,8,9,10 | 1,7 | 无 W 格 |
| 3211 | B214 / W04 | 735 | 736–754 | 3,4,7,9,11,13,14,16,17,18,19 | 1,2,5,6,8,10,12,15 | 977,986,995,1004,1013,1022,1031 |
| 3212 | B214 / W06 | 775 | 776–794 | 3,4,7,9,11,13,14,16,17,18,19 | 1,2,5,6,8,10,12,15 | 979,988,997,1006,1015,1024,1033 |
| 3213 | B214 / W07 | 795 | 796–814 | 3,4,7,9,11,13,14,16,17,18,19 | 1,2,5,6,8,10,12,15 | 980,989,998,1007,1016,1025,1034 |

两路每路 S3/S4/S5/W04/W06/W07 总步数依次 9/9/10/19/19/19，摘录 6/7/8/11/11/11。每路实际 85、旧收录 54、旧缺 31。W04 原省略入口 1，内调 2/6/15，判断 5/12，局部保存 8/10。新 D215 每案给出旧收录/省略字段和步号，然后沿相应完整事件键作全步投影，保留各步全部实际字段（含类型、操作数、归属、条件、顺序、写前/后和返回），显式写新投影遗漏字段为空，并分别绑定每步原键、状态行和 W 的七格。若另给简表，对该简表单列 omitted_fields 和完整对象键。每路三 W 案各七格、每案五实取两零格，从真实边核。

独审从 D214 原十二行追各自 result、旧 ordered_actions、真实完整事件序列和格，重算 2×85 对 2×54 的差。再从新 D/E 的具名见证、正文字段逐一反查两路全量和省略说明。只有十二处都能独立复演，方可签闭 R214-02。U214-01 的实际观察门与 D00 文档处置另记。[C284 L970](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L970) [D214 L3200–3213](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3200-L3213) [A214 L758–776](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L758-L776) [B214 L736–754](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L736-L754)

## 155 个既有限定 ID 与本轮唯一新增技术门

I214 L183–337 是有序的 155 个唯一 ID。本次四项独立签闭 R211-03、R213-01/02/03。续开 R211-02，新开 R214-01/02。I214 L183–334 的 152 个 ID 按自身行号对应 D214 L2947–3098 和 I213 的有值原行。第 153 项为 D214 L3200 的 MyOS2:214:U214-01，最后两项以 I214 的首开和行 336–337 为原件。I214 的签署与同轮公开 AD214 的外签、提交、时间、唯一嵌入各留真实来源。D00-210、212、213 已闭，D00-211 余 R211-02，D00-214 余 R214-01/02。D00 本身不另计。

D215 与实际消费旧历史的 E215 逐个回到原限定 ID、原 D、原独审/公开嵌入及首次出现处。保留每一层完整字段原字、值类型、顺序、缺键和显式 null 的区别，分别保全作者冻结、独审用语、签署身份、时区、日期与采纳。沿各自记录的 paths/refs 回原批认定。八个早期 ID（R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02）的五层对象，R205-01 与 R205-02 的两项 D206 冻结、I206 L318–319、AD206 L403–404、D210 L184 的缺 decision、D211 L193–194 的原 decision 及 D212/E213 后续载体保持可定位。R211-03 已闭的 206/210/211/212 外层日期和时区各从相应 AD L11–12 取，两件各四组。I206/210/211/212/213 历史嵌入偏移 +85/+89/+91/+93/+94。此次从 155 个 ID 逐项计数，每个限定 ID 只计一次。I214 L149–165 I214 L175–183 [D214 L2938–2947](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L2938-L2947)

R213-01 的 W08 第 13–14 个事件返 kobj_s * NULL 和两份九格/样本归属，R213-02 每路 690 笔原写中 595 可比、25 笔旧值未明、70 笔首次赋值，R213-03 的每路五案 1/1/4/3/1 及另两案 W06/W08 的 10/1 次实查，按 I214 L161、163、165 的原签和各自路径保持。新三项补正均由作者报 CORRECTION_SUBMITTED_PENDING_MAINLINE_REVIEW。只有另一实例的独审可按各自条件签闭。

既有 64 项技术待证逐 ID 以其原 D 行、I214 行和适用的原独审为索引，保留 evidence_needed、authorization_needed、reopen_when、static_witnesses、阻断范围和签署。字段分层原样携带。不存在的字段保留缺失。逐项登记实际可读的证据/授权门，不用一段泛称替代 64 条。U214-01 的同构建、配置、装入实例、实际表头/嵌入节点/前驱槽与迁移摘除原始记录、实际回返与另授范围，按 D214 L3200 实录，结合 TM L123、PID L338 仅证旧调用位置。

新增 MyOS2:215:U215-01，类别 TECHNICAL_DEFERRED、needs_evidence。静态见证取两份图的 W02、W04、W06、W07 及 C01/C02，完整步序、每案图格、对象身份、容量/单位、inode 值和分层返回逐图绑定各自真实键。C 案无 W 格的原因标明。只阻断真实构建中容量与登记扫描的运行断言。Owner 另授同一构建、配置、装入实例、盘/块设备/inode 对象和阶段的观察范围，以及能辨明 part0、分区、扇区与字节字段、扫描输入与返回归属的可信原始记录均到位，才可原 ID 重开交独审。PC 静态函数的独立夹具不能当作实盘调用观测。

| 批与时点 | 已闭文档 / 开放文档 / 技术待证 | 合计 |
| --- | --- | --- |
| 211 作者冻结 | 77 / 3 / 61 | 141 |
| 211 独审后 | 79 / 4 / 61 | 144 |
| 212 作者冻结 | 79 / 4 / 62 | 145 |
| 212 独审后 | 81 / 5 / 62 | 148 |
| 213 作者冻结 | 81 / 5 / 63 | 149 |
| 213 独审后 | 84 / 5 / 63 | 152 |
| 214 作者冻结 | 84 / 5 / 64 | 153 |
| 214 独审后 | 88 / 3 / 64 | 155 |
| 215 预期作者冻结，新增一项技术待证、作者签闭零 | 88 / 3 / 65 | 156 |

## 六件成品与逐件反查

实际派单后仅新增 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/ 下列六件。各件具备 task_id、track_id、followup_id、record_type、evidence_class、produced_by、本人规范署名/原生任务 UUID、可见型号档位及 UNATTESTED、实际日期和时区、base_snapshot、inputs_read、status、open_questions。逐件登记本件最终正文物理行/键、断言及其取数用途，对应文件、固定版本/当时冻结身份、Git Blob 和内容 SHA 短 12、实际物理范围、字节/LF/含行尾 SHA 短 12。宽窗导航、原文取字、有值数据、动作、格子、由另件转引或交叉核对均按该件该处用途判断。公开使用相对路径，私有凭据留全摘要。

| 成品 | 独立可查的内容 |
| --- | --- |
| MANIFEST.md | M。固定任务和六件、启动原句、读通道、分支、P1–P13、自检和重试、历史/当时计数。实际引用的数字各回对应明细。最后核其所引冻结件，M 不嵌自身或回执的自指摘要。 |
| kernel-block-capacity-views.md | T。解释容量与大小各属哪个对象、两种写法、登记后缀、查询和返回。给全八案和两个对照的取数依据，所有复述的旧问题都分辨原句和当批补正。 |
| facts-and-boundaries.yaml | A。可解析 YAML，有向边、节点、八案全格、固定输入、准备/观测与被研究调用各自的实际事件和分层返回、两项独立对照。 |
| kernel-block-capacity-views-paths.dot | B。完整 DOT 文本，节点和真实箭头含有相应方向、edge_id、各案值及事件引用。独立按对象与条件复算，解析实际属性对照 A，不运行 Graphviz。 |
| deferred-findings.yaml | D。155 个旧 ID、一个新技术门、逐项历史状态及实际来源，三项补正的先前原件、本批投影和各自判闭条件。每个静态见证有完整事件键及真实省略说明。 |
| evidence.md | E。六个正式标签与源码原短窗、两份新图摘要及各 24 格原样本、三项旧修订的逐项有值出处。旧案键的直接取字与结果导航分别记录。 |

先独立冻结 A、B，从各自的原始字节重开箭头、值、事件、输出和全格。E 头分别列两份图真实 path/blob/SHA/bytes/LF 和取数物理行。新 D/E 各自取旧冻结件和新图。若 D/E 之一引用另一个新件，先冻被引件，再单向引用。不得让二者循环取摘要。T/M 的表与采样由最终明细逐格核算，含同值写、各层返回、格统计分母。固定来源包括有值字段的最窄窗和逐行摘要。旧证据头/全文件 SHA 不能代替读实物。

## 协议、短窗、初查与发表回读

《00-gpt-task-protocol-v2.md》十三条和工作令均适用。M 的 startup_selfcheck_quote 从 CONV L6 逐字取整句（含标点、Markdown 和路径），另列 read_channel 和实际用过的固定 Git/Contents/raw/API 通道。P1 从最终原字节扫长哈希、私人路径与敏感串。P2 六个正式标签仅放 E。标签后紧接同一实际函数定义内的 1–5 连续原行围栏，保留空白、TAB、原行尾和限定命题。P3、P4 三个完整 ref 和各自实际源窗独立核对，任何关于配置的否定须有相应配置原文和 P2 依据，题内范围只记所读快照与有效夹具。P5 外部事实各有可解出处。P6 M/T/A/B/D/E 预期 0/0/0/0/0/6，未来作者和独审各自计数。P7 缺证按 PRO L69 进 open_questions。P8 纯新增六件。P9 按十三条矩阵做静态自核，完整本地 P9=NOT_RUN。P10 文档交付，P11 第一波仅作导航，P12 规模及已覆盖范围，P13 具名和实际用量。

分支按 refs/remotes/origin/time @ a039d9803ade、refs/remotes/origin/master @ 265f8a5a04cd、历史 refs/heads/master @ e8e60cd19540 各核 commit 对象。time 的 OPT L41 与 PAN L79 按原行抄入 M，对应 Blob 6019436417ad、2e9d5b195559。direct master 的这两处同 Blob。历史配对 master 的 Blob 是 69f129d529fe、a66882bf491d。分别重开实际对应行。P3 同异按真实三路记录。[OPT L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [PAN L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [DOPT](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake) [DPAN](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c) [HOPT](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake) [HPAN](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c)

| 窗／实际定义 | 完整定义 | 实引 | 字节 / LF / TAB | SHA-256 短 12 | 限定断言 |
| --- | --- | --- | --- | --- | --- |
| Q1 set_capacity | [GH L35–43](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L35-L43) | [GH L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L41) | 32 / 1 / 1 | 943a70e0e57c | 整盘计数的赋值 |
| Q2 bdev_set_nr_sectors | [PC L93–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/part_core.c#L93-L99) | [PC L96–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/part_core.c#L96-L97) | 96 / 2 / 2 | df2846d20967 | inode 字节写与扇区数写的源顺序 |
| Q3 bdev_nr_bytes | [GHd L207–209](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/genhd.h#L207-L209) | [GHd L208](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/genhd.h#L208) | 56 / 1 / 2 | 0e765793a24d | 取扇区数、转型和左移 |
| Q4 get_capacity | [GHd L211–213](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/genhd.h#L211-L213) | [GHd L212](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/genhd.h#L212) | 39 / 1 / 2 | 5063f0200900 | 从整盘的 part0 取计数 |
| Q5 myos_device_add_disk | [GH L72–118](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L72-L118) | [GH L112–114](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L112-L114) | 103 / 3 / 4 | 4a975e157b60 | 登记后按容量选择扫描 |
| Q6 disk_scan_partitions | [GH L46–61](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L46-L61) | [GH L56–60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L56-L60) | 132 / 5 / 6 | 0622bc0c4b83 | 查询、错误转换、普通零返回 |

先实际回读 214 三件发令，X16 才可派 215。作者本人实读 28 项，亲取 215 首 G00，核四个直接 ref、旧树、两原 PR 的 head/base/open 与原文、评论/review/inline 分页到空、唯一正项和零次负项、写者/锁和结果目录。214 的 G00/G04 仅为历史依据。按 G01–G03 冻结六件，自检 P1、P6、两套箭头/字段、旧新数字与来源后交回 X16。X16 按 expected-head、force=false 只发表实际原稿，并本人 G04。原作者另行亲取 G04，对实际提交父/树、六件路径及完整字节、Git Blob、固定与活动 Contents、独立 Blob API、作者冻结件、原 PR 到空页和唯一回执，逐件比验，确认前代不变并出 STOP_WRITING。遇某一 Contents 通道 encoding=none 或缺正文，由该通道在实际 ref 或 commit 单独取 raw，保留原元数据和实际 raw-content-fixed-〈序〉.raw / raw-content-active-〈序〉.raw，不能以其他通道的正文补写。

作者、独审及发表者本人须完整读取 63 号。以下为 63 号 L74 的逐字条款。[RETRY L73–77](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L73-L77)

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

发表重试按 63 号逐操作如实记 logical_operation、attempt、error_kind、remote_head_before_retry、remote_effect_observed、delay_or_intervening_work、retry_action、final_readback，确无重试记 not_needed。GitHub 暂态异常先核是否写成，再按 63 号间隔重试，通常首次加三次。保留 expected-head/force=false，未知并发写不覆盖。仅 X16 写远端。停笔后由另一独立实例从实际发表三件、六件、每个限定 ID 原笔和 3 项补正重审。技术上限 PASS_BOUNDED_SOURCE_MODEL，正式有缺口则 RETURN_DOCUMENTATION。其余门足且完整本地 P9 未跑，正式通过上限 PASS_PENDING_LOCAL。

## 随合同固定的历史与读回出处

上列各表使用的历史 A、B、D、E 短名按头部 source_versions 逐一固定。I214 的原生签署、留存字节与未来公开嵌入分开。已发表的 I213 对应 AD213＋94。先取行的原始字节再验含末 LF 的摘要。字段出处按表的列来读，例如 R211-02 的案键列证明原字与位置，紧邻 result 列和 B 有值行才证明被引结果。

14 个谓词及 1 个迁移的动作表给原图的完整单调用窗，具体断言只用其中实际求值的字段。旧 W06/W08 的 examined、W08 的返回以及各续开项应追到各自原始复核时点。214 六个 P2 窗分别从 E214 L2246、2257、2266、2275、2284、2291 的标签和相邻原围栏重核，保留本次历史 6/6/0。登记 215 六件时再独立核其新六窗。

规则原句、实际 G00、X16 执行 G04、原作者 G04 与停笔各属自己的时点，按头部 OWNER、G00214、XR214、AR214、STOP214 的真实原笔重开。M 的启动原句为下列固定行。[CONV L6](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/conventions.md#L6)

2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

阶段 2 仅读固定文本、原字节和普通值的静态核算。项目程序、项目脚本、编译/预处理/链接、Graphviz、实机、QEMU、真实 I/O、安全测试和完整本地 P9 全为 NOT_RUN。本文 P6=0/0/0。设计签署　MYOS2-LEAD-002-CODEX-DESIGN-215　01a28e8a-1f7c-7c30-8a7d-2af0931a76e9　gpt-6.2-astra / max　UNATTESTED。

