---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-LIST-RANGE-DEQUEUE-216
batch: 216
packet: 286
record_type: successor_contract
evidence_class: 阶段 2 固定源码、普通有效队列、具名原件与实际发表回读
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-216
design_task_id: 01a28ed0-f5b2-7912-a5d2-42aa5d2d8035
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
coordination_and_publication: MYOS2-A-X16
parent_thread: 01a2774a-a608-7312-9911-47c115a34886
subscription: existing
date: '2026-12-19'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: db74f81d30f9
previous_lead_short12: 37b5348b63c1
adopted_independent_original_sha256_short12: f32bd6017059
phase: 2
status: final
stop_marker: FIVE_BATCH_HOLD
execution_status: HOLD_UNTIL_OWNER_RESUMES
successor_author: UNASSIGNED
author_assignment: UNASSIGNED
successor_independent_review: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
actual_publication_commit: PENDING_X16
actual_G04: PENDING_PUBLICATION
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_P6: 0/0/0
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/
six:
- MANIFEST.md
- kernel-list-range-dequeue.md
- facts-and-boundaries.yaml
- kernel-list-range-dequeue-paths.dot
- deferred-findings.yaml
- evidence.md
next_release_inputs:
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md
  contract: agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md
  binding: 同批实际发表并回读后重取
inputs_read:
- mykernel/lib/list/double_list.h
- mykernel/lib/list/double_list_types.h
- mykernel/lib/list/double_list_macro.h
- mykernel/lib/lib_type_declaration.h
- mykernel/lib/list/double_list.c
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/include/linux/compiler/compiler_types.h
- mykernel/include/linux/kernel/types.h
- mykernel/lib/list/hash_list.h
- mykernel/lib/list/hash_list_types.h
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/include/linux/kernel/err.h
- mykernel/block/genhd.c
- mykernel/include/linux/kernel/kdev_t.h
- mykernel/sched/scheduler/myos_rt.c
- mykernel/sched/forkexec/kthread.c
- mykernel/sched/forkexec/exec.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/184-user-yield-task-selection-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/80-user-wait-wake-consistency-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/215-user-brk-range-accounting-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-hlist-membership214-reviewed-block-capacity-views215.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- snapshots/window-211-215/owner-resume.bound.json
- snapshots/window-211-215/resume-check.json
- snapshots/window-211-215/roles.md
- snapshots/window-211-215/round-215/dispatches/design.json
- snapshots/window-211-215/round-215/review-handback.json
- snapshots/window-211-215/round-214/reviewer-notes/original.md
- snapshots/window-211-215/round-215/reviewer-notes/original.md
- snapshots/window-211-215/round-215/author-g00/verified.json
- snapshots/window-211-215/round-215/after-exec/verified.json
- snapshots/window-211-215/round-215/package.json
- snapshots/window-211-215/owner-resume.json
- snapshots/window-211-215/work-215/design/read-ledger.json
- snapshots/window-211-215/round-215/after-exec/objects/verified.json
- snapshots/window-211-215/work-215/author/author-g04-raw/objects/verified.json
- snapshots/window-211-215/work-215/author/author-g04.json
- snapshots/window-211-215/work-215/author/author-stop.json
source_versions:
  DL:
    path: mykernel/lib/list/double_list.h
    version: a039d9803ade
    sha256_short12: b6922e81da76
    git_blob_of_bytes_short12: 6e3e1aa8e724
    bytes: 19400
    LF: 694
  DT:
    path: mykernel/lib/list/double_list_types.h
    version: a039d9803ade
    sha256_short12: d457017a2713
    git_blob_of_bytes_short12: 2ef93df3fe63
    bytes: 309
    LF: 17
  DM:
    path: mykernel/lib/list/double_list_macro.h
    version: a039d9803ade
    sha256_short12: 388692fb26f5
    git_blob_of_bytes_short12: 985a8262e578
    bytes: 13145
    LF: 352
  TD:
    path: mykernel/lib/lib_type_declaration.h
    version: a039d9803ade
    sha256_short12: 16e6f0a09860
    git_blob_of_bytes_short12: 6b606cc3a7d2
    bytes: 532
    LF: 24
  DLC:
    path: mykernel/lib/list/double_list.c
    version: a039d9803ade
    sha256_short12: 555e8cba7a55
    git_blob_of_bytes_short12: 3b9ab682a5e3
    bytes: 48
    LF: 1
  DEBUG:
    path: mykernel/include/linux/compiler/myos_debug_option.h
    version: a039d9803ade
    sha256_short12: e2ec4a998830
    git_blob_of_bytes_short12: bae21b81b371
    bytes: 359
    LF: 18
  CT:
    path: mykernel/include/linux/compiler/compiler_types.h
    version: a039d9803ade
    sha256_short12: 23be454660b2
    git_blob_of_bytes_short12: 77c23bdeda76
    bytes: 14108
    LF: 427
  TYP:
    path: mykernel/include/linux/kernel/types.h
    version: a039d9803ade
    sha256_short12: 455ddf978d1c
    git_blob_of_bytes_short12: ef531baa8317
    bytes: 6524
    LF: 240
  HL:
    path: mykernel/lib/list/hash_list.h
    version: a039d9803ade
    sha256_short12: 3941aeba1e7b
    git_blob_of_bytes_short12: 91330c9d43a6
    bytes: 6895
    LF: 287
  HT:
    path: mykernel/lib/list/hash_list_types.h
    version: a039d9803ade
    sha256_short12: ebf03cddd902
    git_blob_of_bytes_short12: d3fab0640554
    bytes: 295
    LF: 16
  RO:
    path: mykernel/include/linux/kernel/asm-generic/rwonce.h
    version: a039d9803ade
    sha256_short12: 91796959785e
    git_blob_of_bytes_short12: 43007188d892
    bytes: 3099
    LF: 91
  ERR:
    path: mykernel/include/linux/kernel/err.h
    version: a039d9803ade
    sha256_short12: 857d62af480e
    git_blob_of_bytes_short12: 7cef4a3857f9
    bytes: 1620
    LF: 71
  GH:
    path: mykernel/block/genhd.c
    version: a039d9803ade
    sha256_short12: 4ef990e4073b
    git_blob_of_bytes_short12: 605a982b099a
    bytes: 4742
    LF: 203
  KDEV:
    path: mykernel/include/linux/kernel/kdev_t.h
    version: a039d9803ade
    sha256_short12: 36d955513261
    git_blob_of_bytes_short12: bf05dd06471e
    bytes: 2075
    LF: 82
  RT:
    path: mykernel/sched/scheduler/myos_rt.c
    version: a039d9803ade
    sha256_short12: 71fcb4b48a41
    git_blob_of_bytes_short12: 593cc9f11b96
    bytes: 1844
    LF: 67
  KT:
    path: mykernel/sched/forkexec/kthread.c
    version: a039d9803ade
    sha256_short12: 8e55535a9a0f
    git_blob_of_bytes_short12: 4782afc6b3f2
    bytes: 9390
    LF: 362
  BINF:
    path: mykernel/sched/forkexec/exec.c
    version: a039d9803ade
    sha256_short12: b48313eb8a34
    git_blob_of_bytes_short12: 0861ebae6fc2
    bytes: 35950
    LF: 1463
  OPT:
    path: mykernel/scripts/options_flags.cmake
    version: a039d9803ade
    sha256_short12: 67d64e8ae02f
    git_blob_of_bytes_short12: 6019436417ad
    bytes: 2658
    LF: 84
  PAN:
    path: mykernel/debug/panic.c
    version: a039d9803ade
    sha256_short12: 08104a5fa836
    git_blob_of_bytes_short12: 2e9d5b195559
    bytes: 6472
    LF: 213
  DOPT:
    path: mykernel/scripts/options_flags.cmake
    version: 265f8a5a04cd
    sha256_short12: 67d64e8ae02f
    git_blob_of_bytes_short12: 6019436417ad
    bytes: 2658
    LF: 84
  DPAN:
    path: mykernel/debug/panic.c
    version: 265f8a5a04cd
    sha256_short12: 08104a5fa836
    git_blob_of_bytes_short12: 2e9d5b195559
    bytes: 6472
    LF: 213
  HOPT:
    path: mykernel/scripts/options_flags.cmake
    version: e8e60cd19540
    sha256_short12: fb42dce04a4a
    git_blob_of_bytes_short12: 69f129d529fe
    bytes: 2546
    LF: 78
  HPAN:
    path: mykernel/debug/panic.c
    version: e8e60cd19540
    sha256_short12: 45f2862ffa29
    git_blob_of_bytes_short12: a66882bf491d
    bytes: 6476
    LF: 213
  WO:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    version: 37b5348b63c1
    sha256_short12: 199d80aca4e3
    git_blob_of_bytes_short12: ddc6117ded77
    bytes: 90690
    LF: 610
  RETRY:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    version: 37b5348b63c1
    sha256_short12: a60f26834a71
    git_blob_of_bytes_short12: 2dd70d822b3b
    bytes: 6281
    LF: 79
  C279:
    path: agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md
    version: 37b5348b63c1
    sha256_short12: 1e7fba543abe
    git_blob_of_bytes_short12: 287cb6d09dd9
    bytes: 71199
    LF: 614
  C184:
    path: agent-workspace/lead/MYOS2-LEAD-002/184-user-yield-task-selection-contract.md
    version: 37b5348b63c1
    sha256_short12: f056c04d3b6a
    git_blob_of_bytes_short12: cb9cca74a442
    bytes: 17067
    LF: 88
  C80:
    path: agent-workspace/lead/MYOS2-LEAD-002/80-user-wait-wake-consistency-contract.md
    version: 37b5348b63c1
    sha256_short12: ac25e439fc8e
    git_blob_of_bytes_short12: a1d9d2bffdd6
    bytes: 10712
    LF: 103
  C215OLD:
    path: agent-workspace/lead/MYOS2-LEAD-002/215-user-brk-range-accounting-contract.md
    version: 37b5348b63c1
    sha256_short12: 992ecfec8d4e
    git_blob_of_bytes_short12: 6fa412b3da3e
    bytes: 30333
    LF: 254
  C285:
    path: agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md
    version: 37b5348b63c1
    sha256_short12: cdad2bb81e0c
    git_blob_of_bytes_short12: 88b176c2957b
    bytes: 70049
    LF: 1040
  AD214:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md
    version: 37b5348b63c1
    sha256_short12: 1048e946d243
    git_blob_of_bytes_short12: 31535ef4d036
    bytes: 50279
    LF: 430
  K214:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-hlist-membership214-reviewed-block-capacity-views215.md
    version: 37b5348b63c1
    sha256_short12: 62423f1072f0
    git_blob_of_bytes_short12: 6c9f1e52c3ae
    bytes: 11292
    LF: 182
  PRO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    version: 37b5348b63c1
    sha256_short12: 3a38f239f4a8
    git_blob_of_bytes_short12: ebb0e304cf48
    bytes: 10239
    LF: 117
  CONV:
    path: agent-workspace/conventions.md
    version: 37b5348b63c1
    sha256_short12: 78cf52c177ed
    git_blob_of_bytes_short12: ca21465d1319
    bytes: 6041
    LF: 63
  M215:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/MANIFEST.md
    version: db74f81d30f9
    sha256_short12: 90559be2ca68
    git_blob_of_bytes_short12: 3c555792fc49
    bytes: 20948
    LF: 246
  T215:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md
    version: db74f81d30f9
    sha256_short12: 626905dab866
    git_blob_of_bytes_short12: d4b45de10e8d
    bytes: 28977
    LF: 363
  A215:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml
    version: db74f81d30f9
    sha256_short12: ebb26c94906d
    git_blob_of_bytes_short12: e4e68921edce
    bytes: 198386
    LF: 997
  B215:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot
    version: db74f81d30f9
    sha256_short12: 563ce91fd1d7
    git_blob_of_bytes_short12: 4df985434574
    bytes: 205773
    LF: 966
  D215:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
    version: db74f81d30f9
    sha256_short12: 57a495c5ff25
    git_blob_of_bytes_short12: a7db623e07f0
    bytes: 1721828
    LF: 4930
  E215:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md
    version: db74f81d30f9
    sha256_short12: 4c47b32963b6
    git_blob_of_bytes_short12: ae77a65ab32c
    bytes: 1188993
    LF: 4772
  T214:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md
    version: ab5082b86f47
    sha256_short12: 4943f0f340e9
    git_blob_of_bytes_short12: eec9ac6ede49
    bytes: 156503
    LF: 1198
  A214:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml
    version: ab5082b86f47
    sha256_short12: 51a2ffb89218
    git_blob_of_bytes_short12: e44205faed70
    bytes: 311366
    LF: 1069
  B214:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot
    version: ab5082b86f47
    sha256_short12: 12eb2d156e8f
    git_blob_of_bytes_short12: ccba3b5f39ae
    bytes: 322044
    LF: 1036
  D214:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
    version: ab5082b86f47
    sha256_short12: 11a17f1313d4
    git_blob_of_bytes_short12: 44c196272970
    bytes: 922839
    LF: 3213
  OD197:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
    version: cc6afad68774
    sha256_short12: 0a54c8e9ff91
    git_blob_of_bytes_short12: 76c29ce79ada
    bytes: 132481
    LF: 252
  OD209:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
    version: c1aa06f3db5c
    sha256_short12: 8272de7c57d6
    git_blob_of_bytes_short12: 688599f4a9fc
    bytes: 519924
    LF: 1210
  OWNER:
    path: snapshots/window-211-215/owner-resume.bound.json
    version: 本机具名留存
    sha256_short12: 7395856a83dd
    git_blob_of_bytes_short12: 6451ea063441
    bytes: 1723
    LF: 42
  CHECK:
    path: snapshots/window-211-215/resume-check.json
    version: 本机具名留存
    sha256_short12: 1899c8516232
    git_blob_of_bytes_short12: 6f63d3dbefd4
    bytes: 3301
    LF: 74
  ROLE:
    path: snapshots/window-211-215/roles.md
    version: 本机具名留存
    sha256_short12: c2bd56d3e9fc
    git_blob_of_bytes_short12: affcede9be79
    bytes: 6452
    LF: 20
  DISP:
    path: snapshots/window-211-215/round-215/dispatches/design.json
    version: 本机具名留存
    sha256_short12: 523392bb940e
    git_blob_of_bytes_short12: b77817aa60d2
    bytes: 551
    LF: 16
  REVIEW:
    path: snapshots/window-211-215/round-215/review-handback.json
    version: 本机具名留存
    sha256_short12: d037741123c1
    git_blob_of_bytes_short12: 667094e3ffef
    bytes: 2012
    LF: 34
  I214:
    path: snapshots/window-211-215/round-214/reviewer-notes/original.md
    version: 本机具名留存
    sha256_short12: d3e6b8bd40ba
    git_blob_of_bytes_short12: 9e2f771842d1
    bytes: 46221
    LF: 339
  I215:
    path: snapshots/window-211-215/round-215/reviewer-notes/original.md
    version: 本机具名留存
    sha256_short12: f32bd6017059
    git_blob_of_bytes_short12: fded31217f65
    bytes: 49396
    LF: 399
  G00:
    path: snapshots/window-211-215/round-215/author-g00/verified.json
    version: 本机具名留存
    sha256_short12: 956dc33b41fb
    git_blob_of_bytes_short12: cd1c9446207a
    bytes: 4529
    LF: 234
  XR:
    path: snapshots/window-211-215/round-215/after-exec/verified.json
    version: 本机具名留存
    sha256_short12: ded12906693c
    git_blob_of_bytes_short12: 1a03679a8370
    bytes: 4256
    LF: 229
  PKG:
    path: snapshots/window-211-215/round-215/package.json
    version: 本机具名留存
    sha256_short12: ff8ee30b6703
    git_blob_of_bytes_short12: f8fe3849c1a6
    bytes: 476
    LF: 14
  OWNER0:
    path: snapshots/window-211-215/owner-resume.json
    version: 本机具名留存
    sha256_short12: 7395856a83dd
    git_blob_of_bytes_short12: 6451ea063441
    bytes: 1723
    LF: 42
  LEDGER:
    path: snapshots/window-211-215/work-215/design/read-ledger.json
    version: 本机具名留存
    sha256_short12: 77bd3b24e1ca
    git_blob_of_bytes_short12: 3e824985cd90
    bytes: 19454
    LF: 699
  XOBJ:
    path: snapshots/window-211-215/round-215/after-exec/objects/verified.json
    version: 本机具名留存
    sha256_short12: b8068aa4f2ae
    git_blob_of_bytes_short12: 749bf1e0f76d
    bytes: 1846
    LF: 54
  AOBJ:
    path: snapshots/window-211-215/work-215/author/author-g04-raw/objects/verified.json
    version: 本机具名留存
    sha256_short12: f0962d1206ef
    git_blob_of_bytes_short12: f42fc4bc1478
    bytes: 1846
    LF: 54
  AR:
    path: snapshots/window-211-215/work-215/author/author-g04.json
    version: 本机具名留存
    sha256_short12: f457efe483fa
    git_blob_of_bytes_short12: 958745c12097
    bytes: 3858
    LF: 124
  STOP:
    path: snapshots/window-211-215/work-215/author/author-stop.json
    version: 本机具名留存
    sha256_short12: e3fd203f0ae3
    git_blob_of_bytes_short12: b225bbaeffc8
    bytes: 9230
    LF: 302
open_questions:
- R214-01 在本轮 T 展开四个操作数，并分别注明物理槽和经 const 头指针访问的 C 左值、取址类型、读值与 int 返回。
- R214-02 为 E 的十二个简表逐项注明自己的省略字段与全件键，沿两路原动作和状态重算。
- R215-01 从 ERR 的宏表达式复核 A、B 各七个 macro_result，分别登记 int 比较值和 bool 函数返回。
- R215-02 按 C02 的事件和 GH 定义，将 T 中的包装器参数与内部查询参数分别归属。
- R215-03 从旧批实际技术登记复核 64 个来源和字段路径，补 U197-01 的原记录，校正 U209-01 等授权、阻断与见证字段的分类。
- R215-04 给 T 的补正摘要和本批新增技术门逐断言补当批有值来源，分开历史要求、当批证据和原件交叉核对。
- 65 项技术待证各依本人原登记所需的授权和同实例证据重开。
- 未来若开工，MyOS2:216:U216-01 仅限该队列在同一装入实例的授权与原记录。
source_windows_bytes_LF_sha256_short12:
  DL:381-392: 275/12/c61b14b4c269
  DL:384-385: 70/2/99d900738474
  DL:633-642: 213/10/f55b9a6a2c8d
  DL:637-640: 81/4/230eecc77d21
  DL:681-690: 221/10/8039b029e4fb
  DL:684-687: 105/4/7405e0bbf59e
  DL:650-660: 246/11/3e231c3018ef
  DL:653-657: 140/5/250845b4c621
  DL:668-679: 247/12/0bc81c89ddec
  DL:671-675: 140/5/88a803fddf69
  DL:278-283: 121/6/ee71ed4bf95e
  DL:281-282: 54/2/b16ae74c8b3f
  DL:378-392: 412/15/4fe0c41791b0
  DL:651-660: 223/10/0821c3be758d
  DL:669-690: 446/22/8d5c31da4478
  OWNER:1-13: 469/13/c525b3233cee
  ROLE:1-9: 2829/9/0473ebcce08f
  WO:577-610: 6559/34/c6043d57407f
  OWNER:1-42: 1723/42/7395856a83dd
  OWNER0:1-12: 460/12/e7488c5e7b1e
  CHECK:1-12: 808/12/8e335039bf0a
  ROLE:13-20: 2143/8/b7c4146f35ed
  I215:74-96: 3927/23/46e8398df7a9
  XOBJ:1-11: 294/11/da1e6f086456
  AOBJ:1-11: 294/11/7f69377d76f5
  G00:1-12: 388/12/9dd65b003ffc
  XR:1-9: 306/9/c09a24068edf
  AR:1-10: 345/10/3be42f2d678d
  STOP:1-13: 481/13/5a92b93b77d7
  I215:98-135: 7339/38/7042edf0c3df
  I215:138-139: 533/2/f20aac6a2a8e
  I215:180-213: 12298/34/9ee765dcb2e1
  I215:217-231: 1017/15/c9628bc83959
  I215:387-399: 1574/13/909450c9130e
  REVIEW:1-21: 861/21/3ba4fc2ffc06
  DISP:1-14: 511/14/b92e4a6bebf2
  LEDGER:1-10: 259/10/ea186b52032b
  PKG:1-12: 378/12/79e66197d0a0
  I215:74-92: 2476/19/dd0d2d43c124
  AD214:91-95: 114/5/c28f50d5f32d
  K214:1-16: 499/16/f57eed437004
  C285:765-781: 3949/17/3b0112ac89aa
  DL:372-392: 628/21/9ea4470755ee
  C279:517-525: 4350/9/6adf0cf96344
  C184:73-75: 1032/3/e7d8e910232b
  C80:64-66: 721/3/27eb8c3ad3af
  C215OLD:181-183: 583/3/2669ada31e4a
  RT:23-25: 133/3/566cf8a3a0ef
  KT:347-353: 280/7/f1f702b1c3df
  BINF:51-57: 184/7/e41b7de7f099
  DT:8-16: 116/9/b2fbe231f21b
  TD:8-11: 114/4/e18fa545286a
  TYP:105-105: 32/1/b5c8f805b86d
  DL:682-690: 198/9/0605d2360f60
  DL:22-27: 112/6/c2fc625b0486
  DL:125-138: 432/14/26c00dd47e30
  DL:693-695: 43/2/b939feead115
  DLC:1-2: 48/1/555e8cba7a55
  DEBUG:6-16: 235/11/517fd4c67f91
  TYP:46-46: 25/1/476d2340cfe1
  RO:45-63: 472/19/38281b51a91b
  DM:88-91: 127/4/ed44337b2a3f
  DM:340-341: 84/2/ed877aaa1c5e
  DL:130-133: 170/4/fc1bf509b868
  DL:419-423: 122/5/582de72635f2
  DL:253-260: 163/8/bdb8295379bc
  DL:169-179: 307/11/8f96f2163fdf
  DL:233-238: 134/6/e5f7da7c251c
  DL:147-152: 130/6/6e7b48b2264e
  RO:54-63: 265/10/ecef50d6a358
  DL:365-392: 775/28/677a7086757b
  DL:187-197: 249/11/ea62bcc46092
  DL:219-223: 128/5/675207dbdc2d
  DL:669-679: 224/11/8dc2417d721b
  C285:931-942: 1799/12/192dfc66a5bb
  I215:183-185: 1772/3/517b51b10754
  HL:118-121: 87/4/89640653c8f6
  HT:8-10: 44/3/f7b00a8a855f
  RO:45-52: 206/8/32be8295e64a
  CT:341-362: 734/22/dce0d84dee5e
  T215:361-363: 420/3/230d67976e89
  D215:4899-4902: 11180/4/00f0d8cd48d9
  E215:4172-4175: 10260/4/95eedebee2f8
  T214:1169-1177: 1313/9/f5890bf18b56
  A214:919-924: 888/6/8b37e0cda7ad
  A214:956-961: 888/6/d0a25437c00c
  B214:885-890: 930/6/67948dbe67b2
  B214:922-927: 930/6/0334ff53fee1
  D214:3200-3213: 33096/14/a86cc666ec7d
  C285:945-965: 3455/21/bd9c8e092fb0
  I215:186-203: 2160/18/b61502f864d9
  D215:4904-4915: 186142/12/9937be0e1bd5
  E215:4183-4194: 9220/12/10f20d89a343
  I215:205-209: 2582/5/529e3e3f8c79
  ERR:15-20: 139/6/9b3f04e58ac8
  ERR:26-39: 245/14/ff408ff114c8
  A215:601-604: 639/4/47de45051052
  B215:954-957: 636/4/ed59d394e26b
  I215:209-209: 1211/1/ca5c342c28a8
  C285:837-838: 469/2/d77e697b4487
  T215:349-350: 321/2/54c39d9a78cf
  GH:46-61: 390/16/675437598f09
  GH:108-117: 199/10/20dc51e41ec4
  KDEV:7-12: 236/6/0e990b9732c0
  A215:977-997: 7028/21/1bddafc5603a
  B215:946-964: 6429/19/eb3ad49888a5
  I215:211-211: 1980/1/df738465767f
  I215:217-218: 521/2/b7dcd957fc03
  D215:4797-4797: 4151/1/01c8e84ca592
  E215:4732-4732: 581/1/b67f20ec5784
  D215:4815-4815: 8540/1/45bcf005fc71
  E215:4750-4750: 571/1/042151aa3a48
  OD197:40-40: 592/1/1f065ae615f5
  OD197:251-252: 994/2/bfd47b1b6e73
  OD209:1209-1210: 4669/2/55c6de6f2bf8
  D215:4917-4930: 70412/14/29c0a808985b
  I215:391-397: 997/7/38c1c204b722
  T215:308-308: 171/1/0ddd437a30ee
  T215:362-363: 395/2/9238093090f9
  C285:859-860: 63/2/f2b397e11fb3
  C285:931-977: 8644/47/710526ade217
  I214:143-147: 4888/5/cc1f13041755
  I214:171-179: 5471/9/1f0a629effcc
  I215:213-213: 1548/1/036e46a32931
  D215:4845-4917: 422085/73/9911a1fcfdec
  E215:4106-4142: 118978/37/63b127e7d2f7
  E215:4150-4194: 91132/45/000236dd2060
  I215:180-185: 4025/6/3cb6fbd9f96b
  I215:215-235: 1401/21/146d10f72549
  I215:236-244: 943/9/2d078cf1e5bc
  I215:386-395: 1071/10/161eba68f80b
  C285:967-977: 3332/11/5afda891ddf3
  I215:121-135: 1402/15/347ae07d92d8
  E215:3961-4032: 1957/72/4d7e38371ddf
  PRO:43-69: 1820/27/b6fc4c78dcfb
  OPT:41-41: 42/1/cbbe2a0a6613
  PAN:79-79: 32/1/fbc05cdd7f27
  DOPT:41-41: 42/1/cbbe2a0a6613
  DPAN:79-79: 32/1/fbc05cdd7f27
  HOPT:40-40: 29/1/c507a180ec1d
  HPAN:79-79: 36/1/274d8814828a
  CONV:5-9: 1031/5/42e426bb6bf2
  PRO:67-69: 179/3/8bb8b1d7e473
  RETRY:73-77: 750/5/4b20a3a04946
  A215:602-602: 242/1/6acd2741ca76
  B215:590-590: 256/1/94ab9bd93ef5
  A215:667-667: 242/1/6acd2741ca76
  B215:647-647: 256/1/eb0d8a1affe1
  A215:706-706: 241/1/2299162b4e7a
  B215:682-682: 255/1/a0235d23952e
  A215:779-779: 241/1/2299162b4e7a
  B215:747-747: 255/1/371d96e54bba
  A215:823-823: 242/1/6acd2741ca76
  B215:787-787: 256/1/7684f3cd44db
  A215:870-870: 242/1/6acd2741ca76
  B215:830-830: 256/1/203d5ebad8bf
  A215:986-986: 229/1/f9c200ca3bce
  B215:955-955: 238/1/d43efba91e40
---

# 第 216 批合同　循环双向队列的连续区间移尾与出队次序

同一条队列把一段相邻节点移至尾部，再按身份摘除一个节点，实际会检查哪些节点、返回谁、何时改变计数？本批把区间的六次连接写、前向遍历、成员删除和两端出队放在同一个有效对象模型中。验收以真实顺序、每个槽的具体身份和函数返回为准。 [DL L378–392](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L378-L392) [DL L633–642](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L633-L642) [DL L651–660](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L651-L660) [DL L669–690](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L669-L690)

## 五批停点、授权与冻结原件

第 215 批后的下一步是五批暂停。原收件截至设计时为 4/5、X16=14、14/20。只有 X16 将 215 批具名裁定、检查点和本 286 号合同实际发表并独立 G04 回读成功，才计 5/5、X16=15、15/20。第 216 批 FIVE_BATCH_HOLD，execution_status 为 HOLD_UNTIL_OWNER_RESUMES。合同可随 215 裁定发布。216 作者与独审均 UNASSIGNED，首次 G00 未取，结果目录未建。只有 Owner 此后在 X16 本人原处明确恢复并规定范围、X16 核同并实际派单，受派作者才可取自己的首 G00。本合同与本席三件回执均无此效力。 〔OWNER L1–13 · c525b3233cee〕 〔ROLE L1–9 · 0473ebcce08f〕 [WO L577–610](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610)

正式依据是 MyOS2 工作令第 30、31 条与 Owner 现行决定。Owner 原轮 01a28dbb-f36d-7af1-837b-1b74b87df415 仅恢复 211–215。节拍原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 规定每五批暂停。如分析仍继续，首个交接在 220 而非 215，随后为 240、260、280，均在相应批次角色收尾、发表与回读后办理。达到 300 或提前完成全部分析即停。历史累计 C12=9、C13=1、X14=22、X15=10。MA 1.1-r10.359 按工作令采用，Mne 配套限被采用部分。本窗 X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）唯一协调发表。使用现有订阅。三席的客户端选择与后台认证分列，认证均 UNATTESTED。 〔OWNER L1–42 · 7395856a83dd〕 〔OWNER0 L1–12 · e7488c5e7b1e〕 〔CHECK L1–12 · 8e335039bf0a〕 〔ROLE L13–20 · b7c4146f35ed〕 [WO L577–610](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610)

215 作者 MYOS2-LEAD-002-CODEX-EXEC-75，01a28e9e-51c4-7ad3-951b-80f1fa028263，gpt-6.2-sol / max。首次 G00 上海 22:05:36，执行提交 db74f81d30f9 的唯一父 ab5082b86f47，原 2,614 个非树条目保全，六件新增后 2,620 个，新增 3,364,905 字节。X16 执行 G04 于 22:32:05，作者另取 G04 于 22:33:00，22:33:52.797205 签 STOP_WRITING。两原 PR 的末页、唯一作者回执及原正负标记在本人和 X16 各自的证据中。G04 时 PR16 讨论 52/0、行内 0、审查 1/0，PR17 讨论 100/100/100/100/32/0、行内 0、审查 30/0；573 个正标记各一，1,101 个应缺标记各零。这些是 215 执行节点的原值。 〔I215 L74–96 · 46e8398df7a9〕 〔XOBJ L1–11 · da1e6f086456〕 〔AOBJ L1–11 · 7f69377d76f5〕 〔G00 L1–12 · 9dd65b003ffc〕 〔XR L1–9 · c09a24068edf〕 〔AR L1–10 · 3be42f2d678d〕 〔STOP L1–13 · 5a92b93b77d7〕 [215 作者唯一交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7868840967)

独审 MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，gpt-6.2-astra / max，于 22:58:44 具名。独审原件 I215 共 399 行，SHA-256 短 12 为 f32bd6017059。X16 在本地采纳 PASS_BOUNDED_SOURCE_MODEL 和 RETURN_DOCUMENTATION。215 作者与独审核验均 P6=6/6/0。两图各 64 格、36 实格、28 零格、36 次过边，三案样本各 24/13/11/13。签闭 R211-02，D00-211 闭。R214-01/02 续开，D00-214 开；R215-01/02/03/04 新开，D00-215 开。215 作者冻结为 88/3/65，审后为 89/6/65。冻结六件均可从本案 exec 提交重开，D、E 在各自固定/活动 Contents 无正文时各有对应原始 raw；独立 Blob API 另核。 〔I215 L98–135 · 7042edf0c3df〕 〔I215 L138–139 · f20aac6a2a8e〕 〔I215 L180–213 · 9ee765dcb2e1〕 〔I215 L217–231 · c9628bc83959〕 〔I215 L387–399 · 909450c9130e〕 〔REVIEW L1–21 · 3ba4fc2ffc06〕

| 215 冻结件 | bytes / LF | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | --- | --- |
| M215 · MANIFEST.md | 20948 / 246 | 3c555792fc49 | 90559be2ca68 |
| T215 · kernel-block-capacity-views.md | 28977 / 363 | d4b45de10e8d | 626905dab866 |
| A215 · facts-and-boundaries.yaml | 198386 / 997 | e4e68921edce | ebb26c94906d |
| B215 · kernel-block-capacity-views-paths.dot | 205773 / 966 | 4df985434574 | 563ce91fd1d7 |
| D215 · deferred-findings.yaml | 1721828 / 4930 | a7db623e07f0 | 57a495c5ff25 |
| E215 · evidence.md | 1188993 / 4772 | ae77a65ab32c | 4c47b32963b6 |

设计席 MYOS2-LEAD-002-CODEX-DESIGN-216，01a28ed0-f5b2-7912-a5d2-42aa5d2d8035，gpt-6.2-astra / max，只签本合同。本人按 §31 实读 28 项、逐段实际返回并单独确认 13/13，末项至 L572。上一组 285 合同、214 裁定及检查点取自 lead@37b5348b63c1，214 具名原件在公开采纳件唯一嵌入、物理行偏移 +91。215 裁定、检查点与本合同的实际提交、嵌入起行、外层日期与 G04 由 X16 发后核回。后续获恢复时逐件从该实际提交取三件，复核 I215 唯一嵌入、逐行偏移、内外时间及署名；待发表件不能预填提交。 〔DISP L1–14 · b92e4a6bebf2〕 〔LEDGER L1–10 · ea186b52032b〕 〔PKG L1–12 · 79e66197d0a0〕 〔I215 L74–92 · dd0d2d43c124〕 [AD214 L91–95](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md#L91-L95) [K214 L1–16](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-hlist-membership214-reviewed-block-capacity-views215.md#L1-L16) [C285 L765–781](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L765-L781)

## 题界与源码

主问题是 list_bulk_move_tail 将同环内连续区间放在锚前，再从重排后的环按身份找人或按两端出队。固定 time@a039d9803ade 的函数正文实际有六笔独立赋值。既有 209/279 合同在目录游标停放时用 list_move_tail 移动单个节点至拒收项之前。184 合同跟踪调度摘首，80 和 215 号旧合同曾消费成员删除助手。去重以固定 lead@37b5348b63c1 的本主线及 exec@db74f81d30f9 的本任务旧成果为界，Markdown/YAML/DOT 中完整符号 list_bulk_move_tail 无命中。选用连续段与单节点等效队尾顺序做对照，并验前向命中/耗尽与端点出队。真实源码有调度队列摘首、创建队列摘尾、注销格式按身份删节点的调用，均只作工程用处；固定源码未在上述情景给出区间移尾调用，移尾入口和操作串由夹具给定。 [DL L372–392](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L372-L392) [C279 L517–525](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md#L517-L525) [C184 L73–75](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/184-user-yield-task-selection-contract.md#L73-L75) [C80 L64–66](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/80-user-wait-wake-consistency-contract.md#L64-L66) [C215OLD L181–183](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/215-user-brk-range-accounting-contract.md#L181-L183) [RT L23–25](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/scheduler/myos_rt.c#L23-L25) [KT L347–353](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/forkexec/kthread.c#L347-L353) [BINF L51–57](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/forkexec/exec.c#L51-L57)

固定单执行流，无并发、跨环区间、无效指针或非常规拓扑。H 是 List_hdr_s，h 表示 &H.anchor，A–F 与 X 均是独立有效的 List_s 对象，下文以名字表示其地址。按表构造闭合双向环，反向顺序由前向唯一确定。count 是 ulong，等于普通成员数，锚另计。X 起始自链且在 H 外。区间 first..last 沿 next 连续，均为普通成员；head 实参恒为 h。各操作在正常返回的有效对象上串行。双向互逆和 count 在操作入口、移尾返回、出队返回以及夹具指定的完整操作之间核验。函数内部每笔赋值后只记录实际槽状态，不要求中间态也构成完整环。 [DT L8–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16) [TD L8–11](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/lib_type_declaration.h#L8-L11) [TYP L105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L105-L105) [DL L378–392](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L378-L392) [DL L682–690](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L682-L690)

实现选择按 DL L138、L693，DLC 的 LIST_DEFINATION 定义和包含，及 DEBUG 的 PREFIX_STATIC_INLINE 分支作静态限定。实际构建选项、翻译单元绑定和运行实例留作技术待证。对比较表达式按 C 语义记 int，函数返回单列 bool 或 List_s *，辅助 void 返回不填数字。读写宏按原表达式记录，不作硬件时序推断。 [DL L22–27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L22-L27) [DL L125–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L125-L138) [DL L693–695](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L693-L695) [DLC L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c#L1-L2) [DEBUG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [TYP L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46-L46) [RO L45–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L45-L63)

## 夹具与验收对象

每行新开独立 H，H 内普通项顺序见第二列。区间只作为准备动作，只在有给定区间的案调用一次 list_bulk_move_tail(h,first,last)。再单独调用 list_header_delete_node(&H,q)。W01 的空环合法，准备调用数为零。W07 的查询值是有效锚地址，遍历只检查普通项，按真实函数终止。W08 的区间含全体普通项。两次 API 分别记入场/返回，勿把夹具串接覆盖为源码内调。

| 案 | 初始普通项 | 移尾区间（含端点） | 查询 q |
| --- | --- | --- | --- |
| W01 | 空 | 无 | X |
| W02 | A | A..A | A |
| W03 | A B C D E F | B..D | E |
| W04 | A B C D E F | A..C | C |
| W05 | A B C D E F | E..F | X |
| W06 | A B C D E F | C..C | C |
| W07 | A B C D E F | B..E | h |
| W08 | A B C D E F | A..F | A |

移尾六笔依 DL L384、385、387、388、390、391 的源顺序。逐笔写执行时的左值路径、当时动态解析出的物理槽（对象、成员）、右值的来源槽/指针、写前值、写后值和同值标志。first->prev、last->next、head->prev 在各条语句各自求值，包含指针别名、端点重合与原本已在尾部的正常案。每案区间内次序及区间外次序分别按入口与返回环核算。成员、count、锚身份及回链在两阶段分列。按 7 次真实准备调用独立验 42 笔执行写；等值写与入口/出口拓扑相同各有独立分母。 [DL L378–392](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L378-L392) [DT L8–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16)

身份删除要展开 list_header_foreach → list_for_each → list_is_head（别名 list_is_head_anchor）。从具体 anchor.next 初始化 tmp，逐次记录 guard、实际比较的 cursor、q、是否 advance、advance 读的 next、内层 bool 的产生位置及外层接收。见到目标立即返回时保留这一轮已取的动作；耗尽时保留最后一次 guard 对锚的比较。命中后按 list_del_init、__list_del_entry、__list_del_entry_valid、__list_del、INIT_LIST_S 的定义记录实际验证、相邻槽写、摘下节点的双自链、H.count 减一和外层指针返回。仅在有效环、指针互逆的输入下读已求值的条件；取有类型的真值、测试的先后及实际 short-circuit。失败查找时从实际分支求外层返回与成员状态。条件中没有的 count 读或“摘首/摘尾”均不得补作该程序的实际动作。 [DM L88–91](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L88-L91) [DM L340–341](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L340-L341) [DL L130–133](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L130-L133) [DL L419–423](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L419-L423) [DL L633–642](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L633-L642) [DL L681–690](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L681-L690) [DL L278–283](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L278-L283) [DL L253–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L253-L260) [DL L169–179](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L169-L179) [DL L233–238](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L233-L238) [DL L147–152](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L147-L152) [RO L54–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L54-L63)

**S 连续出队。** 初态 H=[A,B,C,D,E]，S1 对 B..C 做一次区间移尾。S2 调 list_header_remove_head(&H)，S3 调 list_header_remove_tail(&H)。S4 用 S3 返回的同一个有效节点指针作 q 调 list_header_delete_node(&H,q)。S5、S6、S7 依次摘尾、摘首、摘尾；S8、S9 分别从此刻 H 摘首和摘尾。每一步由前一步终态继续，独立给调用次数、count 测试/旧新计数、所取端点、逐笔邻接写、每个脱队对象的自链、外返的真实类型与身份。最后两步从空环取数，区分实际 count 检查与没有发生的端点读取。每步入口与返回另用正反向遍历复核，标为外部观察。 [DL L651–660](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L651-L660) [DL L669–690](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L669-L690) [DL L378–392](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L378-L392)

**C 独立对照。** C01 从两个身份一一对应但存储独立的 H=[A,B,C,D,E,F] 副本起，一路 B..D 一次区间移尾，另一路依 B、C、D 顺序各调一次 list_move_tail(node,h)。在每个 API 返回处记录状态，在两条路线终点按对象对应关系比较节点顺序、端点、每条 next/prev 和 count。比较六次区间写与多个真实调用中的摘插动作，逐笔记写者及被执行的同值写。C02 从 W05 的独立初始副本，把 E..F 移尾后先调 list_header_remove_tail，再调 list_header_remove_head；在另一个独立且同初态的副本，以相反的端点调用顺序做对照。各自返回指针及中间队列由本路原动作取证。S、C 不进入 W 图格。 [DL L365–392](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L365-L392) [DL L169–179](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L169-L179) [DL L187–197](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L187-L197) [DL L219–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L219-L223) [DL L233–238](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L233-L238) [DL L253–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L253-L260) [DL L651–660](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L651-L660) [DL L669–679](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L669-L679)

## 两份有向图、取样与计算口径

A 从源码的顺序和实际槽建立邻接、事件、环状态。B 独立从有序对象序列、成员顺序与队列端点重建，再沿定义展开每次可观察的读写与返回；B 的坐标须来自 DOT 真实 src -> dst 和可解析逐案边属性。两路分别重算 W/S/C 并各自冻结，不能用 A 的逐案结果生产 B。下面八边只覆盖身份删除的实际遍历与回返。准备阶段、S、C 和外部快照另列。

| 边 | 方向 | 所对应的源码动作 |
| --- | --- | --- |
| E1 | INIT → TEST | 外层进 contains，tmp 初值与宏的首次 cursor 赋值分别记。 |
| E2 | TEST → COMPARE | cursor 非锚，进入这一轮成员比较。 |
| E3 | TEST → MISS | guard 在锚处终止，contains 返回 bool false。 |
| E4 | COMPARE → FOUND | 当前成员等于 q，contains 返回 bool true。 |
| E5 | COMPARE → ADV | 比较不等，继续本轮。 |
| E6 | ADV → TEST | 执行 cursor=cursor->next，再测 guard。 |
| E7 | FOUND → DONE_NODE | 外层走命中分支，摘除、自链、count--，返回给定成员。 |
| E8 | MISS → DONE_NULL | 外层分支未取，返回 List_s * NULL。 |

每格有 case/edge、真实端点、源节点到达次数、guard 的逐次真假或未求值、每次选择和实际事件键、实取次数、零次原因、案终点。回边重复经过按次记录；同一坐标中同一条件可前后取不同值。源从未到、已到但另一边被取、无条件三者分清。两路分别计 8×8=64 格，非零、零、遍历次数逐案、逐边、全图互核；命中第 r 个成员应过 3r+1 次，耗尽 n 个成员应过 3n+3 次，公式仅供独立重算。按上述输入，设计覆盖校验为每图 64/41/23/98（坐标/非零/零/过数）；从冻结 A、B 各自取 W01、W03、W05 全八边的 24 个实物格，设计校验各 24/15/9/31。另给每个源节点到达次数、命中/耗尽、准备写、摘除写、count 写和外部读的分母。E 样本在本件表头和逐格正文各自给实际取样位置、字节/LF/摘要，解码真实值。证据最终从两份成品的物理行及真实字段重算，不能以合同覆盖数代交。

## 六项开放文档各自的补正与判闭门

将证据写进 216 新件。M、T、A、B、D、E 加批号指各批按结果六件顺序的原件；C285 为上一合同，I214、I215 为具名独审原件，AD 为 X16 公开外签。各源对象身份与固定行见头部 source_versions 及各原行链接。凡新件消费旧断言，记录原命题、原文原值、修正字段/来源/使用处与旧时点，旧原件只读。补正由作者报 CORRECTION_SUBMITTED_PENDING_MAINLINE_REVIEW，作者签闭数为零。独审逐项独立给签名和结论。六项分开判，技术限界与文档进度各自计数。

### R214-01　四次 READ_ONCE 的操作数、实体槽与 const 访问

C285 L933 原文确将“实参经绑定的字段左值（类型 HList_s *）、宏内槽地址（HList_s **）”并列。旧 T214 L1169、1170、1176、1177 的原字及 T215 L363、D215 L4899–4902、E215 L4172–4175 都要复开。逐行保留原合同字面和签署时点。固定定义 hlist_hdr_is_empty(const HList_hdr_s *h) 取 !READ_ONCE(h->first)；直接对可写 J.first/K.first 取址与从 const 形参进入 &(h->first) 指同一物理槽，类型须分别描述。 [C285 L931–942](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L931-L942) 〔I215 L183–185 · 517b51b10754〕 [HL L118–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L118-L121) [HT L8–10](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list_types.h#L8-L10) [RO L45–52](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L45-L52) [CT L341–362](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler_types.h#L341-L362) [T215 L361–363](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L361-L363) [D215 L4899–4902](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4899-L4902) [E215 L4172–4175](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4172-L4175)

| 阶段、头 | T214 原行 | A214 读 / B214 读 | 实体字段、读值、int 返回 |
| --- | --- | --- | --- |
| 前，&J | 1169 | 920 / 886 | J.first，&C，0 |
| 前，&K | 1170 | 923 / 889 | K.first，NULL，1 |
| 后，&J | 1176 | 957 / 923 | J.first，NULL，1 |
| 后，&K | 1177 | 960 / 926 | K.first，&C，0 |

四行在 T216 本件各自写头指针、宏实参 token h->first、物理字段（声明 HList_s *）、可写实体直接取址 HList_s **、经 h 的表达式左值 HList_s * const、宏强转前 &(h->first) 为 HList_s * const *、按 RO 原文经限定读、读出 HList_s * 及 ! 的 int。D/E 各自更正原四行中错归的类型。每一次都以原 A/B 的入口、读、返三行独立验所属时点，并搜到所有消费或转述。独审批四种实际绑定、两路事件、正文和源类型均相符才签闭。 [T214 L1169–1177](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1169-L1177) [A214 L919–924](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L919-L924) [A214 L956–961](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L956-L961) [B214 L885–890](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L885-L890) [B214 L922–927](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L922-L927)

### R214-02　十二个简表各自省略了什么

D214 L3202–3213 的部分见证、C285 L945–965、I215 L186–203、D215 L4904–4915 的全量及 E215 L4183–4194 的简表一起重开。D 的全量能复演；E 的两项空数组沿用 D 口径。下表对每个图/案给出 D214、D215、E215、状态与全事件的物理键。W 的七格原行另列于 C285 L950–961。 [D214 L3200–3213](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3200-L3213) [C285 L945–965](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L945-L965) 〔I215 L186–203 · b61502f864d9〕 [D215 L4904–4915](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4904-L4915) [E215 L4183–4194](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4183-L4194)

| 图 / 案 | D214 / D215 / E215 | 状态行、完整事件行 | D214 摘录未收步号 |
| --- | --- | --- | --- |
| A214 S3 | 3202 / 4904 / 4183 | 654，656–664 | 1,3,5 |
| A214 S4 | 3203 / 4905 / 4184 | 666，668–676 | 1,5 |
| A214 S5 | 3204 / 4906 / 4185 | 678，680–689 | 1,7 |
| A214 W04 | 3205 / 4907 / 4186 | 756，758–776 | 1,2,5,6,8,10,12,15 |
| A214 W06 | 3206 / 4908 / 4187 | 800，802–820 | 1,2,5,6,8,10,12,15 |
| A214 W07 | 3207 / 4909 / 4188 | 822，824–842 | 1,2,5,6,8,10,12,15 |
| B214 S3 | 3208 / 4910 / 4189 | 647，648–656 | 1,3,5 |
| B214 S4 | 3209 / 4911 / 4190 | 657，658–666 | 1,5 |
| B214 S5 | 3210 / 4912 / 4191 | 667，668–677 | 1,7 |
| B214 W04 | 3211 / 4913 / 4192 | 735，736–754 | 1,2,5,6,8,10,12,15 |
| B214 W06 | 3212 / 4914 / 4193 | 775，776–794 | 1,2,5,6,8,10,12,15 |
| B214 W07 | 3213 / 4915 / 4194 | 795，796–814 | 1,2,5,6,8,10,12,15 |

每图 85 个当时完整动作，原摘 54、缺 31。W 三案每案七格五实二零；S 无 W 格。逐条重开 D215 的“补正全部事件”“补正状态”“实际W格”、E215 的指针与两空列、A/B 原事件、状态和每个 W 的七格。对原 D214、D215 全量、E215 实际摘要、新 E216 的每份投影分别给展示字段/步号、只给键的字段、未展示字段/步号和有值全件键；仅列原步号不算展示了该步载荷。W 的位置列表不替代格的内容，S 的无格给原因。简表的空列表只能陈述它自身确实没有省略的层级。判闭以十二行各可回到本路真实事件、状态和适用的格，能从展示载荷和完整载荷求出省略差集为准。不能用两个总数或指向 D 的一个链接放行。

### R215-01　七次关系比较与七次函数返回，各图分别复核

I215 L207 开项。A215、B215 依下表每个位置的旧 macro_result 把类型写成 bool；下一步 IS_ERR 函数另有真实返回。重读 ERR L15、18–20、26–39 与 TYP L46，逐个取实参、size_t 表示与阈值、关系比较的 int 0/1、IS_ERR 的 bool（_Bool）转换及接收分支。普通值和错误值的逻辑分类保留，修正层级和类型。 〔I215 L205–209 · 529e3e3f8c79〕 [ERR L15–20](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L15-L20) [ERR L26–39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L26-L39) [TYP L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46-L46) [A215 L601–604](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L601-L604) [B215 L954–957](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L954-L957)

| 旧案 | A215 宏行 / B215 宏行 | 查询指针种类 |
| --- | --- | --- |
| W01 | [A215 L602](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L602-L602) / [B215 L590](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L590-L590) | 普通 &Q |
| W03 | [A215 L667](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L667-L667) / [B215 L647](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L647-L647) | 普通 &Q |
| W04 | [A215 L706](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L706-L706) / [B215 L682](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L682-L682) | ERR_PTR(-ENXIO) |
| W06 | [A215 L779](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L779-L779) / [B215 L747](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L747-L747) | ERR_PTR(-ENXIO) |
| W07 | [A215 L823](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L823-L823) / [B215 L787](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L787-L787) | 普通 &Q |
| W08 | [A215 L870](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L870-L870) / [B215 L830](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L830-L830) | 普通 &Q |
| C02 | [A215 L986](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L986-L986) / [B215 L955](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L955-L955) | ERR_PTR(-ENXIO) |

普通四次各为 int 0 → bool false，错误三次各为 int 1 → bool true。W02、W05 未调用，各图无这些事件。纠正在 A216/B216 自己的历史区域分别投影，T、D、E 的有关复述有本件实引。独审分别解出两图各七条旧有值事件和相邻的真实函数返回、普通/错误分支、C02 的独立归属，查所有后续消费，再判闭。原文中的 error-pointer 只是旧批约定的值对象。

### R215-02　C02 外层调用与内部查询的实参

T215 L350 将内部 dev_t 和 mode 写成调用包装器的实参。重开 C285 L838、GH L46–61/L108–117、A215 L978/L982 和 B215 L947/L951 及其相邻有值返回。按每路实际调用分别登记调用者、被调者、形参类型、实参表达式、对象/数值和返回接收。C02 的 disk_scan_partitions 取 gendisk_s * &G 与 fmode_t 1，内部 blkdev_get_by_dev 才取 disk_devt(&G) 的 dev_t 8388611 和 fmode_t 1。错误指针、PTR_ERR 所返 long −6、包装器 int −6 分层。C02 没有登记函数调用或登记 int；普通 W02 不调包装器或查询，登记自身 int −22；非零 W 中才有扫描 int 与登记 int 两层。T216 主文给更正和两路原键，D/E 复开实际见证。独审从函数签名、设备号定义及两图调用和各接收位置独算，核所有复述，当事行的层级与值均对上才签闭。 〔I215 L209 · ca5c342c28a8〕 [C285 L837–838](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L837-L838) [T215 L349–350](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L349-L350) [GH L46–61](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L46-L61) [GH L108–117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L108-L117) [KDEV L7–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h#L7-L12) [A215 L977–997](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L977-L997) [B215 L946–964](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L946-L964)

### R215-03　64 个旧技术登记的原对象与字段职能

范围是 U215 之前 64 个旧技术 ID。D215 L4682–4836 和 E215 L4617–4771 是 155 项的相应投影，先按 I215 表挑出这 64 个独立身份，再按原批各自固定提交/原 D 找真正的技术登记。对每项从原物理行辨出 YAML 根、数组序号、内层键和限定 ID，同时给原登记与历史合同摘录、索引和后抄本的区别。D216 和 E216 中各自消费的旧 D215 和 E215 关系都需独立校验，任何一件的索引完整也不能替代另一件。两份新件可共享对冻结原件的可逆引用，独审仍从每个原件复取得出同样的语义分类。 〔I215 L211 · df738465767f〕 〔I215 L217–218 · b7dcd957fc03〕 [D215 L4797](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4797-L4797) [E215 L4732](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4732-L4732) [D215 L4815](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4815-L4815) [E215 L4750](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4750-L4750)

- U197-01：OD197@cc6afad68774 L40 是 source_uses/new_gap_contract/data 的合同摘录，592 字节/1 LF/1f065ae615f5，仅含 qualified_id、reopen_when。真正源对象是 L251–252 的 new_technical_gaps[0]，其中 L252 是 974 字节/1 LF/44a31fb5f001。分别保全 qualified_id、kind、status、current_disposition、premises、known、unknown、impact、blocks_static_work、blocks_runtime_claims、reopen_when、source_use 全部 12 键的类型和值；独立授权字段不存在时保留缺键，按其原 reopen_when 分清文字中的条件。 [OD197 L40](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L40-L40) [OD197 L251–252](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L251-L252)
- U209-01：OD209@c1aa06f3db5c L1209–1210 的 new_technical_gaps[0]，L1210 为 4649 字节/1 LF/3e8e152ad43e。保留根 authority、evidence_needed、reopen_when、does_block_real_execution_inference、does_block_bounded_model 的原值及路径。两路 actual_ordinary_witnesses.A.W03.H_and_cursor_neighbors.C.next 与对应 B.W03 的 a 是邻接见证。根对象在数组第 0 项，各图、案、对象以及成员名构成内部映射键。根阻断字段原值依次为 true、false。D215 旧 individual_gate_fields 的 reopen_when/evidence_needed/next 三项保留原层并校正。 [OD209 L1209–1210](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1209-L1210) [D215 L4815](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4815-L4815) [E215 L4750](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4750-L4750)
- 其余 62 个逐项从原根确认每个已有/缺失的授权、证据、阻断范围、重开条件和静态见证。用完整键路径及值保留语义，不能只靠 key 名模糊匹配。每条给原 commit、repo 路径、对象根至字段的路径、原行及原字节/LF/短摘要，分别指归 D215 与 E215 的旧消费行。连续多行对象以其真实跨度登记；在确定为键缺失前检查对应完整对象。空串、false、零、空数组、显式 null、缺键分别保留。必要时可引用固定原值并标清用途，不重复整份旧件。

独审核 64 个不同限定 ID、64 个真正技术登记和两份消费映射，逐项复核所有有值字段角色与确切缺键、197 和 209 两个指定原例。U215 另列第 65 项，按 D215 L4917–4930 重开。此项只处理文档归属；任何技术门均须其原授权和可信同实例证据。 [D215 L4917–4930](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4917-L4930) 〔I215 L391–397 · 38c1c204b722〕

### R215-04　T 中每个“已经取得”断言要有当批有值来源

T215 L308 的 historic_items 仅以 C285 L859–977 与 I214 L143–147/L171–179 记历史要求，并替四次宏读列 E215 L4172–4175。T215 L363 实际还复述本批完成的几组工作。每个命题给一行或一组可展开对应行，列原消费位置、历史规范用途、当批有值来源的字段及含行尾定位、另一独立实物交叉核对、216 正文新的消费行。直接取值、用来导航及独立复核须有各自声明。 [T215 L308](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L308-L308) [T215 L362–363](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L362-L363) [C285 L859–860](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L859-L860) [C285 L931–977](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L931-L977) 〔I214 L143–147 · cc1f13041755〕 〔I214 L171–179 · 1f0a629effcc〕 〔I215 L213 · 036e46a32931〕

| T215 的命题 | 215 已冻有值对象 | 回核原根 |
| --- | --- | --- |
| 案名和有值结果各取源 | D215 L4845–4881、E215 L4106–4142，各 37 组 | I215 L138–181 的 8+29 关系，按各 D/E 行的实际 M213/T213、A213 key/result、B213 case 物理键复开 |
| 十四次判定及一次迁移 | D215 L4883–4897、E215 L4150–4164，各 15 组 | 每处 T214 消费及 A214、B214 真实函数窗，10 singular、4 empty、1 move；迁移 9 步与整案其余 56 步分列 |
| 宏四读、实际值与返回 | D215 L4899–4902、E215 L4172–4175 | 四组 A214/B214 原读及源码；类型采取 R214-01 的逐项更正 |
| 十二个完整动作补正 | D215 L4904–4915 的真实全量，E215 L4183–4194 的简表与键 | 逐图逐案回 A214/B214 实际状态、完整事件及适用的七格；按 R214-02 标清简表省略 |
| 新技术门 U215-01 | D215 L4917 的 gate、L4918–4930 两图各六份实际见证 | W02、W04、W06、W07、C01、C02 在各自 A215/B215 的值与事件、W 格或 C 无格原因 |

独审从旧 T 消费处出发逐断言重开表内 D/E 及原根，检验 T216 对应的实际用处和全部签闭所需的范围。给出“当时作者仍待独审”与 I215 随后签闭 R211-02 的分别出处，保留 D00-211 的既有签闭。此门检验 T 的出处，不重新裁判旧 R211-02。 [D215 L4845–4917](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4845-L4917) [E215 L4106–4142](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4106-L4142) [E215 L4150–4194](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4150-L4194) 〔I215 L180–185 · 3cb6fbd9f96b〕 [D215 L4917–4930](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4917-L4930)

## 限定 ID 与技术门

I215 L236–395 每行一个限定 ID，共 160 个。前 155 个应回到 I214、其已发表 AD214 和 D215/E215 的逐项行；接着 U215-01 在 D215 登记，末四项首次来自 I215。对每一项保留原作者冻结、具名独审原词、外层采纳、真实时间/时区、实际来源及当前处置；上轮开放中的 R211-02 经本批独审签闭，R214 两项仍开。D00 按子项归类，不再加一个 ID。早期八项 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 的多层原字段，R205-01/02 的 D206 作者冻结、I206 及 AD206 的后签、D210 缺 decision 与 D211 实有的 decision，各按原件类型回取。已发 I206/210/211/212/213/214 的公开嵌入偏移顺次 +85/+89/+91/+93/+94/+91。I215 未来偏移待实际三件发表后重取。 〔I215 L215–235 · 146d10f72549〕 〔I215 L236–244 · 2d078cf1e5bc〕 〔I215 L386–395 · 161eba68f80b〕 [C285 L967–977](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L967-L977)

| 批次 | 作者冻结（闭文档 / 开文档 / 技术） | 独审后（同口径） |
| --- | --- | --- |
| 211 | 77/3/61 | 79/4/61 |
| 212 | 79/4/62 | 81/5/62 |
| 213 | 81/5/63 | 84/5/63 |
| 214 | 84/5/64 | 88/3/64 |
| 215 | 88/3/65，共 156 | 89/6/65，共 160 |

若日后获授权执行 216，D 应独立保全 65 项旧技术待证的原门，并只新增 MyOS2:216:U216-01，TECHNICAL_DEFERRED / needs_evidence。此项只阻断真实装入构建中对该队列批移、查找和出队的运行归属。需 Owner 另授观察范围，提供同一构建、配置、翻译单元及装入实现、同一队列锚/区间端点/查询节点身份、该次操作顺序、前后邻接与 count、各调用返回的可信原始记录，才可按本 ID 重开，由另一实例裁定覆盖范围。计划中的静态见证分别从冻结 A 和 B 的 W02、W03、W05、W07、S1–S9、C01 取得，保全真实状态/事件键、每 W 八格，S/C 无 W 格须写明。允许摘要配完整键，须准确列该摘要省略的字段与步。D215 的磁盘容量门与更早的 64 项各自继续。若按此范围交稿，216 作者冻结预期 89/6/66，共 161；本席没有新增实际技术记录或提前签闭，216 的技术及正式裁定由后续独审据实给出。

## 六件、证据及复核

未来唯一结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/ 。目前未建。每件各自有协议可解析的头部与 source_versions、source_uses 实际映射。记录 task_id、track_id、followup_id、record_type、evidence_class、produced_by、实际署名/原生任务、客户端型号档位、UNATTESTED、日期与时区、base_snapshot、inputs_read、status、open_questions。每处实际命题到其有值键与固定物理行双向可追溯。

| 文件 | 验收对象 |
| --- | --- |
| MANIFEST.md | 六件清单、P1–P13、启动原句、各分母、来源、冻结历史及当时的授权/实派、停止状态；回到已冻有值明细。 |
| kernel-list-range-dequeue.md | 环重排、查找、删除与两端出队，W/S/C 分层画明普通对象的次序、返回和 count，针对六项逐断言给新旧真实出处。 |
| facts-and-boundaries.yaml | A 可解析 YAML，按源码推演，记录全部对象、动作序列、两个方向的拓扑、每笔槽写与两类返回、W 八边全格；含本件消费的旧证。 |
| kernel-list-range-dequeue-paths.dot | B 独立的对象次序推演、W/S/C 及真实有向箭头与全部逐案可解属性。仅作文本解析。 |
| deferred-findings.yaml | 源台账 160 项、65 项旧技术门及另一个新门、六项逐一补正待审；每个技术或文档项可按原 ID 找回原始层与判断。 |
| evidence.md | 六个新原字节短窗、原 E215 六窗回核、冻结 A/B 两样本各 24 格、六项独立实据供核；按本件摘要自身标省略。 |

顺序为先各自冻结 A、B，从最终份读出字段/真实箭头及内容摘要。E 的两路样本应分别在头部登 path、实际 blob 或相应冻结身份、bytes/LF/SHA 短 12、真实物理行和用途，正文随各行回核。D/E 若互相引用只许单向，T/M 的数字和复述回最终实物；禁止自指摘要。各文件独立核来源版本及正文所消费物理范围，含原行末尾的字节数、LF、短摘要、字段路径与用途。导航、旧规范、原字、当批数据和交叉核对分列。保持旧稿及其当时原词。限定引文以冻结证明为上限。

P1 扫实际公开字节，使用相对路径和短 12。P2 的六个正式标签仅限未来 E216，按下表所定定义体内原窗逐字复核，带原 TAB、空白和 LF。M/T/A/B/D/E 的标签计数预期 0/0/0/0/0/6；作者、独审各自记录 self_check.verified_claims / quotes_reconfirmed / downgraded_to_inferred。先复开 E215 L3965、3976、3988、3999、4010、4023 各标签、紧随原围栏与固定定义，旧 P6 单计。设计 P6=0/0/0。 〔I215 L121–135 · 347ae07d92d8〕 [E215 L3961–4032](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L3961-L4032) [PRO L43–69](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L43-L69)

| 符号及固定定义 | 引文窗 | bytes / LF / TAB | SHA-256 短 12 | 可由短窗确认的动作 |
| --- | --- | --- | --- | --- |
| list_bulk_move_tail [DL L381–392](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L381-L392) | [DL L384–385](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L384-L385) | 70 / 2 / 6 | 99d900738474 | 从原前驱和后继拆出区间，后续四笔另见原定义。 |
| list_header_contains [DL L633–642](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L633-L642) | [DL L637–640](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L637-L640) | 81 / 4 / 15 | 230eecc77d21 | 遍历普通节点，命中即返。 |
| list_header_delete_node [DL L681–690](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L681-L690) | [DL L684–687](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L684-L687) | 105 / 4 / 15 | 7405e0bbf59e | 命中后摘节点、减计数并返回该节点。 |
| list_header_remove_head [DL L650–660](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L650-L660) | [DL L653–657](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L653-L657) | 140 / 5 / 19 | 250845b4c621 | 有成员时保存首指针、摘取、减一并返回。 |
| list_header_remove_tail [DL L668–679](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L668-L679) | [DL L671–675](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L671-L675) | 140 / 5 / 19 | 88a803fddf69 | 有成员时保存尾指针、摘取、减一并返回。 |
| list_del_init [DL L278–283](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L278-L283) | [DL L281–282](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L281-L282) | 54 / 2 / 6 | b16ae74c8b3f | 摘除后对该节点自身执行初始化。 |

P3/P4 固定 ref 与 commit 分开核。配置与否定性断言依 P4 重读实际配置行、在所读快照内限定措辞；证据不足的配置判断留待另证。refs/remotes/origin/time 为 a039d9803ade，direct refs/remotes/origin/master 为 265f8a5a04cd，历史 source-master 本地 refs/heads/master 为 e8e60cd19540。前两者的 options_flags.cmake、panic.c 两枚哨兵同 Blob，历史配对不同。M 逐份抄对应实际哨兵行与内容短摘要。time 和 direct master 各取 OPT L41 与 PAN L79，历史配对各取 HOPT L40 与 HPAN L79。time/direct 的两个 Blob 短 12 为 6019436417ad、2e9d5b195559，历史一对为 69f129d529fe、a66882bf491d。PR 报的 base 元数据另列。P5 断言可解，P6 独计，P7 缺证进 open_questions，P8 仅新增六件，P9 列静态契约矩阵及真实用过的常规工具，完整本地 P9=NOT_RUN。P10 为文档，P11 首波只作导航，P12 明确规模及旧范围，P13 据实记署名与用量。按 CONV L6 的原始整行填 M.startup_selfcheck_quote、登记 read_channel。 [OPT L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41-L41) [PAN L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79-L79) [DOPT L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41-L41) [DPAN L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79-L79) [HOPT L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40-L40) [HPAN L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79-L79) [CONV L5–9](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/conventions.md#L5-L9) [PRO L67–69](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69)

启动原句为下行。

2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

后续仅在 Owner 恢复且 X16 实派后，受派作者亲读 28 项并亲核首次 G00。查四路完整 ref、冻结/活动对象、两个原 PR 的 head/base/open 和到空页的讨论/行内/审查、历史所有正项唯一与应缺项各零、清洁树、写者和锁、结果目录空，取实际发布的 215 裁定/检查点及 286 合同。执行 G01–G03 仅准备新六件，X16 核原稿后唯一远端发表、本人 G04。作者另取 G04，逐件比自己冻结、固定与活动 Contents、独立 Blob、提交的父树和原六件；Contents 无正文时该通道另外取对应 ref 的 raw，保留元数据和原字节。原 PR 的本人唯一回执、正负标记和到空页的全讨论各自重开，作者出 STOP_WRITING 后另席独审。技术上限 PASS_BOUNDED_SOURCE_MODEL，正式缺项用 RETURN_DOCUMENTATION，其余门齐及完整本地 P9 未跑时，正式上限 PASS_PENDING_LOCAL。此段为将来恢复条件，215 窗口在派发 216 之前停止。

作者、发表者、独审须完整读 63 号，并按实际记录 logical_operation、attempt、error_kind、remote_head_before_retry、remote_effect_observed、delay_or_intervening_work、retry_action、final_readback，未发生重试按原规则记 not_needed。下行保留 63 号 L74 原句。 [RETRY L73–77](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L73-L77)

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

阶段 2 的对象是固定源码与原始文档字节及普通值的纸面模型。项目程序脚本、编译/预处理/链接、Graphviz、实机、QEMU、真实 I/O、安全测试及完整本地 P9 均 NOT_RUN。工作令限定本席不改 Git、不写远端、不另派，216 业务写者为零。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-216　01a28ed0-f5b2-7912-a5d2-42aa5d2d8035　gpt-6.2-astra / max　UNATTESTED。
