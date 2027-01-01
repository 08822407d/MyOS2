---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TASK-RLIMIT-VIEWS-257
batch: 257
phase: 2
record_type: task_rlimit_views_evidence
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views-paths.dot
- mykernel/include/uapi/asm-generic/resource.h
- mykernel/include/uapi/linux/resource.h
- mykernel/include/uapi/linux/fs.h
- mykernel/lock_IPC/signal/signal_types.h
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/sched/task/task_types.h
- mykernel/sched/task/task.h
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/arch/x86_64/include/asm/current.h
- mykernel/fs/vfs/file.c
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/sched/sched_type_declaration.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/include/linux/kernel/types.h
- mykernel/sched/task/task.c
- mykernel/include/linux/compiler/compiler.h
- mykernel/scripts/options_flags.cmake
- mykernel/init/init_task.c
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
- agent-workspace/lead/MYOS2-LEAD-002/327-kernel-task-rlimit-views-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-GPT-ENTRY-EXTENTS-251-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-BPB-GEOMETRY-252-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
status: final
open_questions:
- R254-01、R255-02、R256-01 与三个集合待本批具名独审。
- 活动选体、同次任务和信号对象、实际单槽值及文件号上界的消费待证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-117
author_task_id: 01a2c0a8-be9e-7bc2-a8b0-bda2ce8bf82c
turn_id: 01a2c0a8-cebf-7b11-b6eb-ef61fba5d98c
signed_at: '2026-12-29T15:37:59.500374+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 683
  physical: 684
  utc: '2026-12-29T07:37:12.281Z'
  sha256_short12: c8ef71d15228
P13:
  native: &id001
    ordinal: 707
    physical: 708
    utc: '2026-12-29T07:37:50.433Z'
    sha256_short12: 8ef9d6984a22
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 403685
  - 403229
  - 0
  - 162
  - 13
  - 403847
  total:
  - 28981551
  - 28575522
  - 0
  - 65618
  - 10132
  - 29047169
  peak_native: *id001
  peak_last:
  - 403685
  - 403229
  - 0
  - 162
  - 13
  - 403847
  peak_total:
  - 28981551
  - 28575522
  - 0
  - 65618
  - 10132
  - 29047169
  context_window: 475000
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
compilation: NOT_RUN
preprocessing: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
simulation: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
source_versions:
  G:
    path: mykernel/include/uapi/asm-generic/resource.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      five:
      - 3084
      - 87
      - 0
      - 214
      - eed0c697c80b
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 567901b49c2d
      five:
      - 3084
      - 87
      - 0
      - 214
      - eed0c697c80b
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 567901b49c2d
      five:
      - 3084
      - 87
      - 0
      - 214
      - eed0c697c80b
  U:
    path: mykernel/include/uapi/linux/resource.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6a683439847c
      five:
      - 2771
      - 88
      - 0
      - 166
      - b8929e11f953
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 6a683439847c
      five:
      - 2771
      - 88
      - 0
      - 166
      - b8929e11f953
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: ae8cd85ca21b
      five:
      - 2820
      - 89
      - 0
      - 167
      - 07554b9cf2aa
  F:
    path: mykernel/include/uapi/linux/fs.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: d923e007ba7b
      five:
      - 12818
      - 304
      - 0
      - 839
      - b2a6c10728b0
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: d923e007ba7b
      five:
      - 12818
      - 304
      - 0
      - 839
      - b2a6c10728b0
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: d923e007ba7b
      five:
      - 12818
      - 304
      - 0
      - 839
      - b2a6c10728b0
  S:
    path: mykernel/lock_IPC/signal/signal_types.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e715cf681555
      five:
      - 6688
      - 246
      - 0
      - 503
      - e4ef9574f0c4
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: e715cf681555
      five:
      - 6688
      - 246
      - 0
      - 503
      - e4ef9574f0c4
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: a811a3f7a6b2
      five:
      - 6722
      - 249
      - 0
      - 501
      - aaa3242fa776
  T:
    path: mykernel/sched/task/task_types.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 87518a05fa49
      five:
      - 20618
      - 759
      - 0
      - 1359
      - 4ebd33f2c690
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 87518a05fa49
      five:
      - 20618
      - 759
      - 0
      - 1359
      - 4ebd33f2c690
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: bc61a3850331
      five:
      - 20681
      - 759
      - 0
      - 1307
      - e7908852daf9
  I:
    path: mykernel/init/init_task.c
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 7124adc92a41
      five:
      - 7287
      - 236
      - 0
      - 453
      - dfd7ec90f5d1
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 7124adc92a41
      five:
      - 7287
      - 236
      - 0
      - 453
      - dfd7ec90f5d1
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 2948adfd779f
      five:
      - 7368
      - 240
      - 0
      - 462
      - 19c5cecee5f3
  A:
    path: mykernel/sched/task/task.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      five:
      - 4289
      - 183
      - 0
      - 314
      - e55a7c3a6189
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 6f085938ffa2
      five:
      - 4289
      - 183
      - 0
      - 314
      - e55a7c3a6189
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 6f085938ffa2
      five:
      - 4289
      - 183
      - 0
      - 314
      - e55a7c3a6189
  C:
    path: mykernel/arch/x86_64/include/asm/current.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 159c031d46c2
      five:
      - 856
      - 41
      - 0
      - 80
      - 538b1ca8243a
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 159c031d46c2
      five:
      - 856
      - 41
      - 0
      - 80
      - 538b1ca8243a
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 2e486204b164
      five:
      - 870
      - 41
      - 0
      - 86
      - e8f788bf416c
  R:
    path: mykernel/include/linux/kernel/asm-generic/rwonce.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 43007188d892
      five:
      - 3099
      - 91
      - 0
      - 212
      - 91796959785e
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 43007188d892
      five:
      - 3099
      - 91
      - 0
      - 212
      - 91796959785e
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 43007188d892
      five:
      - 3099
      - 91
      - 0
      - 212
      - 91796959785e
  D:
    path: mykernel/fs/vfs/file.c
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0dd75836ead2
      five:
      - 5437
      - 240
      - 0
      - 196
      - 71fe1292d906
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 0dd75836ead2
      five:
      - 5437
      - 240
      - 0
      - 196
      - 71fe1292d906
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 0dd75836ead2
      five:
      - 5437
      - 240
      - 0
      - 196
      - 71fe1292d906
  N:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 8705e60aee51
      five:
      - 1665
      - 42
      - 0
      - 176
      - 14ba3fde1b5a
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 8705e60aee51
      five:
      - 1665
      - 42
      - 0
      - 176
      - 14ba3fde1b5a
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 8705e60aee51
      five:
      - 1665
      - 42
      - 0
      - 176
      - 14ba3fde1b5a
  K:
    path: mykernel/include/uapi/asm-generic/posix_types.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0246766d9a75
      five:
      - 2559
      - 101
      - 0
      - 189
      - 7777dfce7eee
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 0246766d9a75
      five:
      - 2559
      - 101
      - 0
      - 189
      - 7777dfce7eee
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 0246766d9a75
      five:
      - 2559
      - 101
      - 0
      - 189
      - 7777dfce7eee
  Y:
    path: mykernel/include/linux/kernel/types.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: ef531baa8317
      five:
      - 6524
      - 240
      - 0
      - 521
      - 455ddf978d1c
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: ef531baa8317
      five:
      - 6524
      - 240
      - 0
      - 521
      - 455ddf978d1c
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 7c12f60ed15f
      five:
      - 6113
      - 227
      - 0
      - 492
      - 62c528c4f72f
  B:
    path: mykernel/sched/sched_type_declaration.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0db68faa0fcf
      five:
      - 1617
      - 64
      - 0
      - 50
      - 409a863e7077
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 0db68faa0fcf
      five:
      - 1617
      - 64
      - 0
      - 50
      - 409a863e7077
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 375505034a34
      five:
      - 1633
      - 62
      - 0
      - 51
      - 7cfb1eeb9578
  X:
    path: mykernel/sched/task/task.c
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 3d8b7711a7ab
      five:
      - 41
      - 1
      - 0
      - 0
      - b14138172bbe
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 3d8b7711a7ab
      five:
      - 41
      - 1
      - 0
      - 0
      - b14138172bbe
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 3d8b7711a7ab
      five:
      - 41
      - 1
      - 0
      - 0
      - b14138172bbe
  H:
    path: mykernel/include/linux/compiler/myos_debug_option.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: bae21b81b371
      five:
      - 359
      - 18
      - 0
      - 12
      - e2ec4a998830
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: bae21b81b371
      five:
      - 359
      - 18
      - 0
      - 12
      - e2ec4a998830
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: bae21b81b371
      five:
      - 359
      - 18
      - 0
      - 12
      - e2ec4a998830
  CC:
    path: mykernel/include/linux/compiler/compiler.h
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 776d8cf51de2
      five:
      - 7840
      - 248
      - 0
      - 316
      - 57b5a2318dcb
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 776d8cf51de2
      five:
      - 7840
      - 248
      - 0
      - 316
      - 57b5a2318dcb
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 776d8cf51de2
      five:
      - 7840
      - 248
      - 0
      - 316
      - 57b5a2318dcb
  CF:
    path: mykernel/scripts/options_flags.cmake
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6019436417ad
      five:
      - 2658
      - 84
      - 0
      - 87
      - 67d64e8ae02f
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 6019436417ad
      five:
      - 2658
      - 84
      - 0
      - 87
      - 67d64e8ae02f
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 69f129d529fe
      five:
      - 2546
      - 78
      - 0
      - 83
      - fb42dce04a4a
  PN:
    path: mykernel/debug/panic.c
    versions:
    - ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 2e9d5b195559
      five:
      - 6472
      - 213
      - 0
      - 210
      - 08104a5fa836
    - ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 2e9d5b195559
      five:
      - 6472
      - 213
      - 0
      - 210
      - 08104a5fa836
    - ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: a66882bf491d
      five:
      - 6476
      - 213
      - 0
      - 210
      - 45f2862ffa29
actual_D_ranges:
  frozen_257:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
    version: 作者冻结字节
    blob: e97715296c4f
    file_sha256_short12: dadc8a74e4c8
    key: frozen_257
    used_at: 原冻结数和开放成员
    lines:
    - 587
    - 606
    byte_range:
    - 39557
    - 39728
    five:
    - 171
    - 20
    - 0
    - 0
    - c602bd078f40
  repair_candidates:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
    version: 作者冻结字节
    blob: e97715296c4f
    file_sha256_short12: dadc8a74e4c8
    key: repair_candidates
    used_at: 待独审成员首诊及补正
    lines:
    - 819
    - 2146
    byte_range:
    - 44686
    - 78899
    five:
    - 34213
    - 1328
    - 0
    - 0
    - e2a26c5c2c79
  group_assessments:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
    version: 作者冻结字节
    blob: e97715296c4f
    file_sha256_short12: dadc8a74e4c8
    key: group_assessments
    used_at: 原成员次序、真假及组判闭
    lines:
    - 2147
    - 2484
    byte_range:
    - 78899
    - 87955
    five:
    - 9056
    - 338
    - 0
    - 0
    - 2e06729db04f
  summaries:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
    version: 作者冻结字节
    blob: e97715296c4f
    file_sha256_short12: dadc8a74e4c8
    key: summaries
    used_at: 156+106 和历史70图／105样
    lines:
    - 2485
    - 2541
    byte_range:
    - 87955
    - 88992
    five:
    - 1037
    - 57
    - 0
    - 0
    - 7f0dcbca958f
actual_T_ranges:
  initial:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views.md
    version: 作者冻结字节
    blob: 75de2242a0d4
    file_sha256_short12: 72d9f70c6455
    key: 初值表
    used_at: 16槽原来源和有类型值
    lines:
    - 1328
    - 1343
    byte_range:
    - 26952
    - 27867
    five:
    - 915
    - 16
    - 0
    - 0
    - c9d5c0ce5521
  cases:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views.md
    version: 作者冻结字节
    blob: 75de2242a0d4
    file_sha256_short12: 72d9f70c6455
    key: 24案
    used_at: 主表24案数字与双图对照
    lines:
    - 1355
    - 1378
    byte_range:
    - 28992
    - 31382
    five:
    - 2390
    - 24
    - 0
    - 0
    - 93b652ec50a9
actual_graph_inputs:
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/facts-and-boundaries.yaml
    version: 作者冻结字节
    blob: 9e7373d949a6
    file_sha256_short12: ddbee6a90aec
    key: A 冻结原字段
    used_at: 从实际冻结版取得原键、方向、访问顺序、类型、值和本图首因
    lines:
    - 1517
    - 1804
    byte_range:
    - 39245
    - 390127
    five:
    - 350882
    - 288
    - 0
    - 0
    - 80ca45a91faf
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views-paths.dot
    version: 作者冻结字节
    blob: 70e0e05dfe1b
    file_sha256_short12: 7bef521c321a
    key: B 冻结原字段
    used_at: 从实际冻结版取得原键、方向、访问顺序、类型、值和本图首因
    lines:
    - 1805
    - 2092
    byte_range:
    - 58532
    - 478366
    five:
    - 419834
    - 288
    - 0
    - 0
    - 6a1414829946
paired_cells_and_events:
- 576
- 534
- 42
- 534
stage_sample:
- 96
- 80
- 16
- 80
ordinary_definition_location_count: 19
verification_windows:
  Q01:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_CPU
      used_at: Q01 固定定义／上下文
      lines:
      - 16
      - 16
      byte_range:
      - 558
      - 604
      five:
      - 46
      - 1
      - 0
      - 5
      - e05ff5067b06
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_CPU
      used_at: Q01 固定定义／上下文
      lines:
      - 16
      - 16
      byte_range:
      - 558
      - 604
      five:
      - 46
      - 1
      - 0
      - 5
      - e05ff5067b06
  Q02:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_FSIZE
      used_at: Q02 固定定义／上下文
      lines:
      - 17
      - 17
      byte_range:
      - 604
      - 652
      five:
      - 48
      - 1
      - 0
      - 4
      - 90f085ac69af
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_FSIZE
      used_at: Q02 固定定义／上下文
      lines:
      - 17
      - 17
      byte_range:
      - 604
      - 652
      five:
      - 48
      - 1
      - 0
      - 4
      - 90f085ac69af
  Q03:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_DATA
      used_at: Q03 固定定义／上下文
      lines:
      - 18
      - 18
      byte_range:
      - 652
      - 697
      five:
      - 45
      - 1
      - 0
      - 5
      - 2ec0753113b9
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_DATA
      used_at: Q03 固定定义／上下文
      lines:
      - 18
      - 18
      byte_range:
      - 652
      - 697
      five:
      - 45
      - 1
      - 0
      - 5
      - 2ec0753113b9
  Q04:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_STACK
      used_at: Q04 固定定义／上下文
      lines:
      - 19
      - 19
      byte_range:
      - 697
      - 743
      five:
      - 46
      - 1
      - 0
      - 4
      - c50dfcd0e72d
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_STACK
      used_at: Q04 固定定义／上下文
      lines:
      - 19
      - 19
      byte_range:
      - 697
      - 743
      five:
      - 46
      - 1
      - 0
      - 4
      - c50dfcd0e72d
  Q05:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_CORE
      used_at: Q05 固定定义／上下文
      lines:
      - 20
      - 20
      byte_range:
      - 743
      - 793
      five:
      - 50
      - 1
      - 0
      - 5
      - 4c6cac30787d
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_CORE
      used_at: Q05 固定定义／上下文
      lines:
      - 20
      - 20
      byte_range:
      - 743
      - 793
      five:
      - 50
      - 1
      - 0
      - 5
      - 4c6cac30787d
  Q06:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_RSS
      used_at: Q06 固定定义／上下文
      lines:
      - 23
      - 23
      byte_range:
      - 814
      - 866
      five:
      - 52
      - 1
      - 0
      - 5
      - 30f171fd686c
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_RSS
      used_at: Q06 固定定义／上下文
      lines:
      - 23
      - 23
      byte_range:
      - 814
      - 866
      five:
      - 52
      - 1
      - 0
      - 5
      - 30f171fd686c
  Q07:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_NPROC
      used_at: Q07 固定定义／上下文
      lines:
      - 27
      - 27
      byte_range:
      - 897
      - 953
      five:
      - 56
      - 1
      - 0
      - 5
      - 588e3c821729
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_NPROC
      used_at: Q07 固定定义／上下文
      lines:
      - 27
      - 27
      byte_range:
      - 897
      - 953
      five:
      - 56
      - 1
      - 0
      - 5
      - 588e3c821729
  Q08:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_NOFILE
      used_at: Q08 固定定义／上下文
      lines:
      - 31
      - 31
      byte_range:
      - 985
      - 1042
      five:
      - 57
      - 1
      - 0
      - 4
      - 08d5c3b4d3ed
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_NOFILE
      used_at: Q08 固定定义／上下文
      lines:
      - 31
      - 31
      byte_range:
      - 985
      - 1042
      five:
      - 57
      - 1
      - 0
      - 4
      - 08d5c3b4d3ed
  Q09:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_MEMLOCK
      used_at: Q09 固定定义／上下文
      lines:
      - 35
      - 35
      byte_range:
      - 1075
      - 1143
      five:
      - 68
      - 1
      - 0
      - 4
      - 950961c31813
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_MEMLOCK
      used_at: Q09 固定定义／上下文
      lines:
      - 35
      - 35
      byte_range:
      - 1075
      - 1143
      five:
      - 68
      - 1
      - 0
      - 4
      - 950961c31813
  Q10:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_AS
      used_at: Q10 固定定义／上下文
      lines:
      - 39
      - 39
      byte_range:
      - 1171
      - 1220
      five:
      - 49
      - 1
      - 0
      - 5
      - 2f7f77aa19f1
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_AS
      used_at: Q10 固定定义／上下文
      lines:
      - 39
      - 39
      byte_range:
      - 1171
      - 1220
      five:
      - 49
      - 1
      - 0
      - 5
      - 2f7f77aa19f1
  Q11:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_LOCKS
      used_at: Q11 固定定义／上下文
      lines:
      - 42
      - 42
      byte_range:
      - 1229
      - 1285
      five:
      - 56
      - 1
      - 0
      - 4
      - d9b4d260ba96
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_LOCKS
      used_at: Q11 固定定义／上下文
      lines:
      - 42
      - 42
      byte_range:
      - 1229
      - 1285
      five:
      - 56
      - 1
      - 0
      - 4
      - d9b4d260ba96
  Q12:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_SIGPENDING
      used_at: Q12 固定定义／上下文
      lines:
      - 43
      - 43
      byte_range:
      - 1285
      - 1351
      five:
      - 66
      - 1
      - 0
      - 3
      - be3ab389da7d
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_SIGPENDING
      used_at: Q12 固定定义／上下文
      lines:
      - 43
      - 43
      byte_range:
      - 1285
      - 1351
      five:
      - 66
      - 1
      - 0
      - 3
      - be3ab389da7d
  Q13:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_MSGQUEUE
      used_at: Q13 固定定义／上下文
      lines:
      - 44
      - 44
      byte_range:
      - 1351
      - 1417
      five:
      - 66
      - 1
      - 0
      - 4
      - d85ef21a8fb0
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_MSGQUEUE
      used_at: Q13 固定定义／上下文
      lines:
      - 44
      - 44
      byte_range:
      - 1351
      - 1417
      five:
      - 66
      - 1
      - 0
      - 4
      - d85ef21a8fb0
  Q14:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_NICE
      used_at: Q14 固定定义／上下文
      lines:
      - 45
      - 46
      byte_range:
      - 1417
      - 1525
      five:
      - 108
      - 2
      - 0
      - 14
      - 8822679d6fbd
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_NICE
      used_at: Q14 固定定义／上下文
      lines:
      - 45
      - 46
      byte_range:
      - 1417
      - 1525
      five:
      - 108
      - 2
      - 0
      - 14
      - 8822679d6fbd
  Q15:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_RTPRIO
      used_at: Q15 固定定义／上下文
      lines:
      - 47
      - 47
      byte_range:
      - 1525
      - 1584
      five:
      - 59
      - 1
      - 0
      - 4
      - 086eff8a37e9
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_RTPRIO
      used_at: Q15 固定定义／上下文
      lines:
      - 47
      - 47
      byte_range:
      - 1525
      - 1584
      five:
      - 59
      - 1
      - 0
      - 4
      - 086eff8a37e9
  Q16:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_RTTIME
      used_at: Q16 固定定义／上下文
      lines:
      - 48
      - 48
      byte_range:
      - 1584
      - 1644
      five:
      - 60
      - 1
      - 0
      - 4
      - 9cc95c56ea86
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIMIT_RTTIME
      used_at: Q16 固定定义／上下文
      lines:
      - 48
      - 48
      byte_range:
      - 1584
      - 1644
      five:
      - 60
      - 1
      - 0
      - 4
      - 9cc95c56ea86
  Q17:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIM_NLIMITS
      used_at: Q17 固定定义／上下文
      lines:
      - 49
      - 49
      byte_range:
      - 1644
      - 1670
      five:
      - 26
      - 1
      - 0
      - 3
      - e34c7f547b0d
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIM_NLIMITS
      used_at: Q17 固定定义／上下文
      lines:
      - 49
      - 49
      byte_range:
      - 1644
      - 1670
      five:
      - 26
      - 1
      - 0
      - 3
      - e34c7f547b0d
  Q18:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIM_INFINITY
      used_at: Q18 固定定义／上下文
      lines:
      - 58
      - 58
      byte_range:
      - 1855
      - 1886
      five:
      - 31
      - 1
      - 0
      - 3
      - bdb83b77e421
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: RLIM_INFINITY
      used_at: Q18 固定定义／上下文
      lines:
      - 58
      - 58
      byte_range:
      - 1855
      - 1886
      five:
      - 31
      - 1
      - 0
      - 3
      - bdb83b77e421
  Q19:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: MQ_BYTES_MAX
      used_at: Q19 固定定义／上下文
      lines:
      - 63
      - 63
      byte_range:
      - 1987
      - 2017
      five:
      - 30
      - 1
      - 0
      - 3
      - b75389e20daf
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: MQ_BYTES_MAX
      used_at: Q19 固定定义／上下文
      lines:
      - 63
      - 63
      byte_range:
      - 1987
      - 2017
      five:
      - 30
      - 1
      - 0
      - 3
      - b75389e20daf
  Q20:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: INIT_RLIMITS
      used_at: Q20 固定定义／上下文
      lines:
      - 69
      - 72
      byte_range:
      - 2109
      - 2338
      five:
      - 229
      - 4
      - 0
      - 20
      - d02cfe6f834a
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: INIT_RLIMITS
      used_at: 为P2确认实际定义范围
      lines:
      - 68
      - 85
      byte_range:
      - 2074
      - 3041
      five:
      - 967
      - 18
      - 0
      - 91
      - 131539d208e9
  Q21:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: INIT_RLIMITS
      used_at: Q21 固定定义／上下文
      lines:
      - 73
      - 76
      byte_range:
      - 2338
      - 2568
      five:
      - 230
      - 4
      - 0
      - 20
      - e4e57c87c4aa
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: INIT_RLIMITS
      used_at: 为P2确认实际定义范围
      lines:
      - 68
      - 85
      byte_range:
      - 2074
      - 3041
      five:
      - 967
      - 18
      - 0
      - 91
      - 131539d208e9
  Q22:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: INIT_RLIMITS
      used_at: Q22 固定定义／上下文
      lines:
      - 77
      - 80
      byte_range:
      - 2568
      - 2803
      five:
      - 235
      - 4
      - 0
      - 19
      - 353f1f4468c1
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: INIT_RLIMITS
      used_at: 为P2确认实际定义范围
      lines:
      - 68
      - 85
      byte_range:
      - 2074
      - 3041
      five:
      - 967
      - 18
      - 0
      - 91
      - 131539d208e9
  Q23:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: INIT_RLIMITS
      used_at: Q23 固定定义／上下文
      lines:
      - 81
      - 84
      byte_range:
      - 2803
      - 3038
      five:
      - 235
      - 4
      - 0
      - 19
      - f44a70a0b8f0
    definition_range:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: INIT_RLIMITS
      used_at: 为P2确认实际定义范围
      lines:
      - 68
      - 85
      byte_range:
      - 2074
      - 3041
      five:
      - 967
      - 18
      - 0
      - 91
      - 131539d208e9
  Q24:
    source:
      path: mykernel/include/uapi/linux/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6a683439847c
      key: _STK_LIM
      used_at: Q24 固定定义／上下文
      lines:
      - 65
      - 65
      byte_range:
      - 2076
      - 2110
      five:
      - 34
      - 1
      - 0
      - 4
      - 08207ec58e67
    definition_range:
      path: mykernel/include/uapi/linux/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6a683439847c
      key: _STK_LIM
      used_at: Q24 固定定义／上下文
      lines:
      - 65
      - 65
      byte_range:
      - 2076
      - 2110
      five:
      - 34
      - 1
      - 0
      - 4
      - 08207ec58e67
  Q25:
    source:
      path: mykernel/include/uapi/linux/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6a683439847c
      key: MLOCK_LIMIT
      used_at: Q25 固定定义／上下文
      lines:
      - 78
      - 78
      byte_range:
      - 2503
      - 2540
      five:
      - 37
      - 1
      - 0
      - 4
      - 3589cb2bbe7c
    definition_range:
      path: mykernel/include/uapi/linux/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6a683439847c
      key: MLOCK_LIMIT
      used_at: Q25 固定定义／上下文
      lines:
      - 78
      - 78
      byte_range:
      - 2503
      - 2540
      five:
      - 37
      - 1
      - 0
      - 4
      - 3589cb2bbe7c
  Q26:
    source:
      path: mykernel/include/uapi/linux/fs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: d923e007ba7b
      key: INR_OPEN_CUR
      used_at: Q26 固定定义／上下文
      lines:
      - 37
      - 37
      byte_range:
      - 1165
      - 1234
      five:
      - 69
      - 1
      - 0
      - 5
      - 07b2b10613b7
    definition_range:
      path: mykernel/include/uapi/linux/fs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: d923e007ba7b
      key: INR_OPEN_CUR
      used_at: Q26 固定定义／上下文
      lines:
      - 37
      - 37
      byte_range:
      - 1165
      - 1234
      five:
      - 69
      - 1
      - 0
      - 5
      - 07b2b10613b7
  Q27:
    source:
      path: mykernel/include/uapi/linux/fs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: d923e007ba7b
      key: INR_OPEN_MAX
      used_at: Q27 固定定义／上下文
      lines:
      - 38
      - 38
      byte_range:
      - 1234
      - 1298
      five:
      - 64
      - 1
      - 0
      - 5
      - 7560bc67f9fd
    definition_range:
      path: mykernel/include/uapi/linux/fs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: d923e007ba7b
      key: INR_OPEN_MAX
      used_at: Q27 固定定义／上下文
      lines:
      - 38
      - 38
      byte_range:
      - 1234
      - 1298
      five:
      - 64
      - 1
      - 0
      - 5
      - 7560bc67f9fd
  Q28:
    source:
      path: mykernel/include/uapi/linux/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6a683439847c
      key: rlimit
      used_at: Q28 固定定义／上下文
      lines:
      - 43
      - 44
      byte_range:
      - 1667
      - 1725
      five:
      - 58
      - 2
      - 0
      - 6
      - 2aa5039fc48c
    definition_range:
      path: mykernel/include/uapi/linux/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6a683439847c
      key: rlimit
      used_at: 为P2确认实际定义范围
      lines:
      - 42
      - 45
      byte_range:
      - 1650
      - 1729
      five:
      - 79
      - 4
      - 0
      - 8
      - 5d6d199a4c46
  Q29:
    source:
      path: mykernel/lock_IPC/signal/signal_types.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e715cf681555
      key: signal_struct
      used_at: Q29 固定定义／上下文
      lines:
      - 199
      - 199
      byte_range:
      - 5291
      - 5323
      five:
      - 32
      - 1
      - 0
      - 4
      - 9ccc0fd4f35b
    definition_range:
      path: mykernel/lock_IPC/signal/signal_types.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e715cf681555
      key: signal_struct
      used_at: 为P2确认实际定义范围
      lines:
      - 80
      - 234
      byte_range:
      - 1558
      - 6437
      five:
      - 4879
      - 155
      - 0
      - 343
      - 0a55c4a094d9
  Q30:
    source:
      path: mykernel/include/linux/compiler/myos_debug_option.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: bae21b81b371
      key: PREFIX_STATIC_INLINE
      used_at: Q30 固定定义／上下文
      lines:
      - 8
      - 8
      byte_range:
      - 103
      - 148
      five:
      - 45
      - 1
      - 0
      - 2
      - a91402f23d19
    definition_range:
      path: mykernel/include/linux/compiler/myos_debug_option.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: bae21b81b371
      key: PREFIX_STATIC_INLINE
      used_at: Q30 固定定义／上下文
      lines:
      - 8
      - 8
      byte_range:
      - 103
      - 148
      five:
      - 45
      - 1
      - 0
      - 2
      - a91402f23d19
  Q31:
    source:
      path: mykernel/include/linux/compiler/myos_debug_option.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: bae21b81b371
      key: PREFIX_STATIC_INLINE
      used_at: Q31 固定定义／上下文
      lines:
      - 13
      - 13
      byte_range:
      - 231
      - 262
      five:
      - 31
      - 1
      - 0
      - 2
      - 8f47d4a1ce94
    definition_range:
      path: mykernel/include/linux/compiler/myos_debug_option.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: bae21b81b371
      key: PREFIX_STATIC_INLINE
      used_at: Q31 固定定义／上下文
      lines:
      - 13
      - 13
      byte_range:
      - 231
      - 262
      five:
      - 31
      - 1
      - 0
      - 2
      - 8f47d4a1ce94
  Q32:
    source:
      path: mykernel/sched/task/task_types.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 87518a05fa49
      key: task_struct
      used_at: Q32 固定定义／上下文
      lines:
      - 352
      - 352
      byte_range:
      - 9220
      - 9241
      five:
      - 21
      - 1
      - 0
      - 4
      - ef0983c53c92
    definition_range:
      path: mykernel/sched/task/task_types.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 87518a05fa49
      key: task_struct
      used_at: 为P2确认实际定义范围
      lines:
      - 13
      - 758
      byte_range:
      - 273
      - 20584
      five:
      - 20311
      - 746
      - 0
      - 1355
      - d2b0f3a2061a
  Q33:
    source:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: task_rlimit
      used_at: Q33 固定定义／上下文
      lines:
      - 106
      - 106
      byte_range:
      - 2610
      - 2667
      five:
      - 57
      - 1
      - 0
      - 3
      - 149c780e0a6f
    definition_range:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: task_rlimit
      used_at: 为P2确认实际定义范围
      lines:
      - 105
      - 107
      byte_range:
      - 2562
      - 2671
      five:
      - 109
      - 3
      - 0
      - 7
      - 71b03f67fd3e
  Q34:
    source:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: task_rlimit_max
      used_at: Q34 固定定义／上下文
      lines:
      - 112
      - 112
      byte_range:
      - 2755
      - 2812
      five:
      - 57
      - 1
      - 0
      - 3
      - cba9796271dd
    definition_range:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: task_rlimit_max
      used_at: 为P2确认实际定义范围
      lines:
      - 111
      - 113
      byte_range:
      - 2703
      - 2816
      five:
      - 113
      - 3
      - 0
      - 7
      - 0f6b5d03929c
  Q35:
    source:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: rlimit
      used_at: Q35 固定定义／上下文
      lines:
      - 118
      - 118
      byte_range:
      - 2871
      - 2910
      five:
      - 39
      - 1
      - 0
      - 3
      - 063ccf654287
    definition_range:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: rlimit
      used_at: 为P2确认实际定义范围
      lines:
      - 117
      - 119
      byte_range:
      - 2848
      - 2914
      five:
      - 66
      - 3
      - 0
      - 7
      - 398d7036033d
  Q36:
    source:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: rlimit_max
      used_at: Q36 固定定义／上下文
      lines:
      - 124
      - 124
      byte_range:
      - 2973
      - 3016
      five:
      - 43
      - 1
      - 0
      - 3
      - 468b36289a86
    definition_range:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: rlimit_max
      used_at: 为P2确认实际定义范围
      lines:
      - 123
      - 125
      byte_range:
      - 2946
      - 3020
      five:
      - 74
      - 3
      - 0
      - 7
      - 946bdad6830a
  Q37:
    source:
      path: mykernel/include/linux/kernel/asm-generic/rwonce.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 43007188d892
      key: READ_ONCE
      used_at: Q37 固定定义／上下文
      lines:
      - 49
      - 52
      byte_range:
      - 1851
      - 1962
      five:
      - 111
      - 4
      - 0
      - 30
      - 35a4030a7d6e
    definition_range:
      path: mykernel/include/linux/kernel/asm-generic/rwonce.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 43007188d892
      key: READ_ONCE
      used_at: Q37 固定定义／上下文
      lines:
      - 49
      - 52
      byte_range:
      - 1851
      - 1962
      five:
      - 111
      - 4
      - 0
      - 30
      - 35a4030a7d6e
  Q38:
    source:
      path: mykernel/include/linux/kernel/asm-generic/rwonce.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 43007188d892
      key: __READ_ONCE
      used_at: Q38 固定定义／上下文
      lines:
      - 45
      - 46
      byte_range:
      - 1756
      - 1841
      five:
      - 85
      - 2
      - 0
      - 8
      - 1277775e9585
    definition_range:
      path: mykernel/include/linux/kernel/asm-generic/rwonce.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 43007188d892
      key: __READ_ONCE
      used_at: Q38 固定定义／上下文
      lines:
      - 45
      - 46
      byte_range:
      - 1756
      - 1841
      five:
      - 85
      - 2
      - 0
      - 8
      - 1277775e9585
  Q39:
    source:
      path: mykernel/arch/x86_64/include/asm/current.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 159c031d46c2
      key: get_current
      used_at: Q39 固定定义／上下文
      lines:
      - 34
      - 34
      byte_range:
      - 712
      - 760
      five:
      - 48
      - 1
      - 0
      - 2
      - 05e069c0dc29
    definition_range:
      path: mykernel/arch/x86_64/include/asm/current.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 159c031d46c2
      key: get_current
      used_at: 为P2确认实际定义范围
      lines:
      - 33
      - 35
      byte_range:
      - 660
      - 763
      five:
      - 103
      - 3
      - 0
      - 4
      - f631a5069a20
  Q40:
    source:
      path: mykernel/arch/x86_64/include/asm/current.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 159c031d46c2
      key: current
      used_at: Q40 固定定义／上下文
      lines:
      - 37
      - 37
      byte_range:
      - 764
      - 795
      five:
      - 31
      - 1
      - 0
      - 1
      - b09dc218672c
    definition_range:
      path: mykernel/arch/x86_64/include/asm/current.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 159c031d46c2
      key: current
      used_at: Q40 固定定义／上下文
      lines:
      - 37
      - 37
      byte_range:
      - 764
      - 795
      five:
      - 31
      - 1
      - 0
      - 1
      - b09dc218672c
  Q41:
    source:
      path: mykernel/fs/vfs/file.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0dd75836ead2
      key: f_dupfd
      used_at: Q41 固定定义／上下文
      lines:
      - 231
      - 231
      byte_range:
      - 5234
      - 5273
      five:
      - 39
      - 1
      - 0
      - 1
      - f620751d3dc1
    definition_range:
      path: mykernel/fs/vfs/file.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0dd75836ead2
      key: f_dupfd
      used_at: 为P2确认实际定义范围
      lines:
      - 229
      - 241
      byte_range:
      - 5183
      - 5437
      five:
      - 254
      - 12
      - 0
      - 13
      - c9f218575830
  Q42:
    source:
      path: mykernel/fs/vfs/file.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0dd75836ead2
      key: f_dupfd
      used_at: Q42 固定定义／上下文
      lines:
      - 233
      - 235
      byte_range:
      - 5283
      - 5360
      five:
      - 77
      - 3
      - 0
      - 4
      - 55b111749b5b
    definition_range:
      path: mykernel/fs/vfs/file.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0dd75836ead2
      key: f_dupfd
      used_at: 为P2确认实际定义范围
      lines:
      - 229
      - 241
      byte_range:
      - 5183
      - 5437
      five:
      - 254
      - 12
      - 0
      - 13
      - c9f218575830
  Q43:
    source:
      path: mykernel/include/uapi/asm-generic/errno-base.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 8705e60aee51
      key: EINVAL
      used_at: Q43 固定定义／上下文
      lines:
      - 28
      - 28
      byte_range:
      - 1067
      - 1110
      five:
      - 43
      - 1
      - 0
      - 5
      - e4a274862462
    definition_range:
      path: mykernel/include/uapi/asm-generic/errno-base.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 8705e60aee51
      key: EINVAL
      used_at: Q43 固定定义／上下文
      lines:
      - 28
      - 28
      byte_range:
      - 1067
      - 1110
      five:
      - 43
      - 1
      - 0
      - 5
      - e4a274862462
  O01:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: 通用编号的兼容说明
      used_at: O01 固定定义／上下文
      lines:
      - 8
      - 13
      byte_range:
      - 169
      - 552
      five:
      - 383
      - 6
      - 0
      - 6
      - 50b360710dc8
    definition_range: null
  O02:
    source:
      path: mykernel/include/uapi/asm-generic/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 567901b49c2d
      key: 五个编号的已有定义门
      used_at: O02 固定定义／上下文
      lines:
      - 22
      - 40
      byte_range:
      - 794
      - 1228
      five:
      - 434
      - 19
      - 0
      - 33
      - 14da7293e7e2
    definition_range: null
  O03:
    source:
      path: mykernel/include/uapi/linux/resource.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6a683439847c
      key: 资源定义的实际包含行
      used_at: O03 固定定义／上下文
      lines:
      - 84
      - 85
      byte_range:
      - 2663
      - 2733
      five:
      - 70
      - 2
      - 0
      - 2
      - 8526da13d98f
    definition_range: null
  O04:
    source:
      path: mykernel/sched/sched_type_declaration.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0db68faa0fcf
      key: rlimit_s 的别名
      used_at: O04 固定定义／上下文
      lines:
      - 12
      - 12
      byte_range:
      - 256
      - 289
      five:
      - 33
      - 1
      - 0
      - 1
      - ad3906895356
    definition_range: null
  O05:
    source:
      path: mykernel/include/uapi/asm-generic/posix_types.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0246766d9a75
      key: 原始无符号字段类型条件
      used_at: O05 固定定义／上下文
      lines:
      - 15
      - 18
      byte_range:
      - 425
      - 534
      five:
      - 109
      - 4
      - 0
      - 10
      - 12b2afd9a362
    definition_range: null
  O06:
    source:
      path: mykernel/include/linux/kernel/types.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: ef531baa8317
      key: uint 与 ulong
      used_at: O06 固定定义／上下文
      lines:
      - 104
      - 105
      byte_range:
      - 2367
      - 2429
      five:
      - 62
      - 2
      - 0
      - 8
      - a96364ce9db6
    definition_range: null
  O07:
    source:
      path: mykernel/sched/task/task.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 3d8b7711a7ab
      key: 定义翻译单元入口
      used_at: O07 固定定义／上下文
      lines:
      - 1
      - 2
      byte_range:
      - 0
      - 41
      five:
      - 41
      - 1
      - 0
      - 0
      - b14138172bbe
    definition_range: null
  O08:
    source:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: DEBUG 声明选择
      used_at: O08 固定定义／上下文
      lines:
      - 12
      - 12
      byte_range:
      - 221
      - 235
      five:
      - 14
      - 1
      - 0
      - 1
      - 24c79ab57d31
    definition_range: null
  O09:
    source:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: 四个声明
      used_at: O09 固定定义／上下文
      lines:
      - 26
      - 33
      byte_range:
      - 498
      - 704
      five:
      - 206
      - 8
      - 0
      - 16
      - ce20a668d0e1
    definition_range: null
  O10:
    source:
      path: mykernel/sched/task/task.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6f085938ffa2
      key: 定义体编入条件
      used_at: O10 固定定义／上下文
      lines:
      - 55
      - 55
      byte_range:
      - 1226
      - 1268
      five:
      - 42
      - 1
      - 0
      - 1
      - c85323547094
    definition_range: null
  O11:
    source:
      path: mykernel/include/linux/compiler/myos_debug_option.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: bae21b81b371
      key: 前缀在两分支的文字
      used_at: O11 固定定义／上下文
      lines:
      - 6
      - 14
      byte_range:
      - 87
      - 301
      five:
      - 214
      - 9
      - 0
      - 10
      - ab5b9788be93
    definition_range: null
  O12:
    source:
      path: mykernel/arch/x86_64/include/asm/current.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 159c031d46c2
      key: 当前槽声明
      used_at: O12 固定定义／上下文
      lines:
      - 19
      - 19
      byte_range:
      - 367
      - 394
      five:
      - 27
      - 1
      - 0
      - 6
      - 65601fbc368d
    definition_range: null
  O13:
    source:
      path: mykernel/include/linux/compiler/compiler.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 776d8cf51de2
      key: 通用单读宏包含
      used_at: O13 固定定义／上下文
      lines:
      - 246
      - 246
      byte_range:
      - 7775
      - 7807
      five:
      - 32
      - 1
      - 0
      - 0
      - e65428b6b033
    definition_range: null
  O14:
    source:
      path: mykernel/include/linux/kernel/asm-generic/rwonce.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 43007188d892
      key: 宽度静态检查
      used_at: O14 固定定义／上下文
      lines:
      - 35
      - 38
      byte_range:
      - 1409
      - 1602
      five:
      - 193
      - 4
      - 0
      - 25
      - ba595cc96335
    definition_range: null
  O15:
    source:
      path: mykernel/fs/vfs/file.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 0dd75836ead2
      key: alloc_fd 形参
      used_at: O15 固定定义／上下文
      lines:
      - 129
      - 129
      byte_range:
      - 3000
      - 3054
      five:
      - 54
      - 1
      - 0
      - 0
      - 153258b49d13
    definition_range: null
  O16:
    source:
      path: mykernel/lock_IPC/signal/signal_types.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e715cf681555
      key: 独立字段读的注释
      used_at: O16 固定定义／上下文
      lines:
      - 190
      - 198
      byte_range:
      - 4856
      - 5291
      five:
      - 435
      - 9
      - 0
      - 18
      - 1773d1cd106b
    definition_range: null
  O17:
    source:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6019436417ad
      key: Debug 与 Release 文本
      used_at: O17 固定定义／上下文
      lines:
      - 16
      - 23
      byte_range:
      - 684
      - 926
      five:
      - 242
      - 8
      - 0
      - 5
      - 04510170d75f
    definition_range: null
  O18:
    source:
      path: mykernel/init/init_task.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 7124adc92a41
      key: init_signals 的初值成员
      used_at: O18 固定定义／上下文
      lines:
      - 37
      - 37
      byte_range:
      - 1001
      - 1027
      five:
      - 26
      - 1
      - 0
      - 5
      - 714795dba32b
    definition_range: null
  O19:
    source:
      path: mykernel/init/init_task.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 7124adc92a41
      key: init_task 的 signal 初值
      used_at: O19 固定定义／上下文
      lines:
      - 123
      - 123
      byte_range:
      - 3731
      - 3760
      five:
      - 29
      - 1
      - 0
      - 5
      - 968a6b10e7e0
    definition_range: null
---

# 双图、固定来源与历史补证

从 A 冻结件的 YAML 原键和 B 冻结件的 DOT 箭头、属性原串及解码值独立重开。总数 576/534/42/534，规定四案 96/80/16/80。每格保留本图原键、方向、实际访问、计算操作、未访后缀、分图首因及结果事件。头部给出实际冻结的两份 Blob 和取数原字节范围。下表以案边作对照键，每图地址均回到各自原物。

~~~yaml
actual_current_cells:
  "C01.E01": {"A":{"key":"A/C01/E01","direction":["A/C01/k","A/C01/slot"],"auxiliary":["A/C01/input/k"],"input_keys":["A/C01/input/k"],"visited":[["k","A/C01/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1517,1517],"byte_range":[39245,40228],"five":[983,1,0,0,"e70d5f16172e"]},"payload":{"lines":[1517,1517],"byte_range":[39260,40227],"five":[967,0,0,0,"062c69c3959f"]}},"value_fingerprint":"7d603fd734b8"},"B":{"key":"B/C01/E01","direction":["B/C01/k","B/C01/slot"],"auxiliary":["B/C01/case_vector/0"],"input_keys":["B/C01/case_vector/0"],"visited":[["k","B/C01/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1805,1805],"byte_range":[58532,59745],"five":[1213,1,0,0,"0dffb544ef09"]},"payload":{"lines":[1805,1805],"byte_range":[58585,59742],"five":[1157,0,0,0,"62fcc9d9e82b"]}},"value_fingerprint":"7d603fd734b8"},"aligned":{"case":"C01","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":0,"index_type":"uint","name":"RLIMIT_CPU"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q01","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/k","C01/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C01.E02": {"A":{"key":"A/C01/E02","direction":["A/C01/slot","A/C01/initial_cur"],"auxiliary":["A/views/I/0/rlim_cur"],"input_keys":["A/views/I/0/rlim_cur"],"visited":[["E01","A/C01/slot","DEPENDENCY",true],["initial_cur","A/views/I/0/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1518,1518],"byte_range":[40228,41315],"five":[1087,1,0,0,"dd3ae96c8a85"]},"payload":{"lines":[1518,1518],"byte_range":[40243,41314],"five":[1071,0,0,0,"9e8b654f6eec"]}},"value_fingerprint":"5ba44c4c1653"},"B":{"key":"B/C01/E02","direction":["B/C01/slot","B/C01/initial_cur"],"auxiliary":["B/matrix/I/0"],"input_keys":["B/matrix/I/0"],"visited":[["E01","B/C01/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/0","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1806,1806],"byte_range":[59745,61036],"five":[1291,1,0,0,"9a002c88dbf5"]},"payload":{"lines":[1806,1806],"byte_range":[59808,61033],"five":[1225,0,0,0,"7c53ef0f92c7"]}},"value_fingerprint":"5ba44c4c1653"},"aligned":{"case":"C01","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"秒","infinite_sentinel":true},"proof_slots":{"actual":["Q01","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/slot","C01/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C01.E03": {"A":{"key":"A/C01/E03","direction":["A/C01/slot","A/C01/initial_max"],"auxiliary":["A/views/I/0/rlim_max"],"input_keys":["A/views/I/0/rlim_max"],"visited":[["E01","A/C01/slot","DEPENDENCY",true],["initial_max","A/views/I/0/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1519,1519],"byte_range":[41315,42402],"five":[1087,1,0,0,"a1385228edbc"]},"payload":{"lines":[1519,1519],"byte_range":[41330,42401],"five":[1071,0,0,0,"6679365dacf3"]}},"value_fingerprint":"35723c890e79"},"B":{"key":"B/C01/E03","direction":["B/C01/slot","B/C01/initial_max"],"auxiliary":["B/matrix/I/1"],"input_keys":["B/matrix/I/1"],"visited":[["E01","B/C01/slot","DEPENDENCY",true],["initial_max","B/matrix/I/1","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1807,1807],"byte_range":[61036,62327],"five":[1291,1,0,0,"027a9185f5d3"]},"payload":{"lines":[1807,1807],"byte_range":[61099,62324],"five":[1225,0,0,0,"9e228a7a76da"]}},"value_fingerprint":"35723c890e79"},"aligned":{"case":"C01","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"秒","infinite_sentinel":true},"proof_slots":{"actual":["Q01","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/slot","C01/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C01.E04": {"A":{"key":"A/C01/E04","direction":["A/C01/t","A/C01/t_signal"],"auxiliary":["A/C01/input/t_signal"],"input_keys":["A/C01/input/t_signal"],"visited":[["t_signal","A/C01/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1520,1520],"byte_range":[42402,43387],"five":[985,1,0,0,"3f7bb8b69420"]},"payload":{"lines":[1520,1520],"byte_range":[42417,43386],"five":[969,0,0,0,"cd176ecefc99"]}},"value_fingerprint":"dd4a1b6d6ede"},"B":{"key":"B/C01/E04","direction":["B/C01/t","B/C01/t_signal"],"auxiliary":["B/C01/case_vector/1"],"input_keys":["B/C01/case_vector/1"],"visited":[["t_signal","B/C01/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1808,1808],"byte_range":[62327,63521],"five":[1194,1,0,0,"6d46258311d9"]},"payload":{"lines":[1808,1808],"byte_range":[62384,63518],"five":[1134,0,0,0,"ef1146b44280"]}},"value_fingerprint":"dd4a1b6d6ede"},"aligned":{"case":"C01","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C01.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C01/t","C01/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C01.E05": {"A":{"key":"A/C01/E05","direction":["A/C01/c","A/C01/c_signal"],"auxiliary":["A/C01/input/c_signal"],"input_keys":["A/C01/input/c_signal"],"visited":[["c_signal","A/C01/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1521,1521],"byte_range":[43387,44510],"five":[1123,1,0,0,"2b6e9f38fa1f"]},"payload":{"lines":[1521,1521],"byte_range":[43402,44509],"five":[1107,0,0,0,"faa08c04058a"]}},"value_fingerprint":"f74b0f79ebfd"},"B":{"key":"B/C01/E05","direction":["B/C01/c","B/C01/c_signal"],"auxiliary":["B/C01/case_vector/2"],"input_keys":["B/C01/case_vector/2"],"visited":[["c_signal","B/C01/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1809,1809],"byte_range":[63521,64875],"five":[1354,1,0,0,"0deed4c7c0a1"]},"payload":{"lines":[1809,1809],"byte_range":[63578,64872],"five":[1294,0,0,0,"c616a32e046a"]}},"value_fingerprint":"f74b0f79ebfd"},"aligned":{"case":"C01","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C01.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C01/c","C01/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C01.c"}],"result_events":1,"first_cause":null}}
  "C01.E06": {"A":{"key":"A/C01/E06","direction":["A/C01/t_signal","A/C01/t_cur"],"auxiliary":["A/C01/slot","A/views/I/0/rlim_cur"],"input_keys":["A/views/I/0/rlim_cur"],"visited":[["E04","A/C01/t_signal","DEPENDENCY",true],["E01","A/C01/slot","DEPENDENCY",true],["rlim_cur","A/views/I/0/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1522,1522],"byte_range":[44510,45881],"five":[1371,1,0,0,"8cd5005245cf"]},"payload":{"lines":[1522,1522],"byte_range":[44525,45880],"five":[1355,0,0,0,"9cc792f371df"]}},"value_fingerprint":"7499c5a24797"},"B":{"key":"B/C01/E06","direction":["B/C01/t_signal","B/C01/t_cur"],"auxiliary":["B/C01/slot","B/matrix/I/0"],"input_keys":["B/matrix/I/0"],"visited":[["E04","B/C01/t_signal","DEPENDENCY",true],["E01","B/C01/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/0","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1810,1810],"byte_range":[64875,66502],"five":[1627,1,0,0,"e2571d57388f"]},"payload":{"lines":[1810,1810],"byte_range":[64936,66499],"five":[1563,0,0,0,"191265f508e4"]}},"value_fingerprint":"7499c5a24797"},"aligned":{"case":"C01","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"秒","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q01","Q20","Q18"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/t_signal","C01/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":0,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C01.E07": {"A":{"key":"A/C01/E07","direction":["A/C01/t_signal","A/C01/t_max"],"auxiliary":["A/C01/slot","A/views/I/0/rlim_max"],"input_keys":["A/views/I/0/rlim_max"],"visited":[["E04","A/C01/t_signal","DEPENDENCY",true],["E01","A/C01/slot","DEPENDENCY",true],["rlim_max","A/views/I/0/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1523,1523],"byte_range":[45881,47260],"five":[1379,1,0,0,"d091f408eaea"]},"payload":{"lines":[1523,1523],"byte_range":[45896,47259],"five":[1363,0,0,0,"1ff17c3df065"]}},"value_fingerprint":"c61fe183ff30"},"B":{"key":"B/C01/E07","direction":["B/C01/t_signal","B/C01/t_max"],"auxiliary":["B/C01/slot","B/matrix/I/1"],"input_keys":["B/matrix/I/1"],"visited":[["E04","B/C01/t_signal","DEPENDENCY",true],["E01","B/C01/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/1","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1811,1811],"byte_range":[66502,68137],"five":[1635,1,0,0,"e74c7c861918"]},"payload":{"lines":[1811,1811],"byte_range":[66563,68134],"five":[1571,0,0,0,"106e152a56c3"]}},"value_fingerprint":"c61fe183ff30"},"aligned":{"case":"C01","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"秒","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q01","Q20","Q18"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/t_signal","C01/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":0,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C01.E08": {"A":{"key":"A/C01/E08","direction":["A/C01/c_signal","A/C01/c_cur"],"auxiliary":["A/C01/slot","A/views/I/0/rlim_cur"],"input_keys":["A/views/I/0/rlim_cur"],"visited":[["E05","A/C01/c_signal","DEPENDENCY",true],["E01","A/C01/slot","DEPENDENCY",true],["rlim_cur","A/views/I/0/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1524,1524],"byte_range":[47260,48661],"five":[1401,1,0,0,"71145a91e7b4"]},"payload":{"lines":[1524,1524],"byte_range":[47275,48660],"five":[1385,0,0,0,"9b9f3f5ce561"]}},"value_fingerprint":"5018aabdd9de"},"B":{"key":"B/C01/E08","direction":["B/C01/c_signal","B/C01/c_cur"],"auxiliary":["B/C01/slot","B/matrix/I/0"],"input_keys":["B/matrix/I/0"],"visited":[["E05","B/C01/c_signal","DEPENDENCY",true],["E01","B/C01/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/0","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1812,1812],"byte_range":[68137,69798],"five":[1661,1,0,0,"244057bab436"]},"payload":{"lines":[1812,1812],"byte_range":[68198,69795],"five":[1597,0,0,0,"e753cf6055dd"]}},"value_fingerprint":"5018aabdd9de"},"aligned":{"case":"C01","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"秒","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q01","Q20","Q18"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/c_signal","C01/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":0,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C01.E09": {"A":{"key":"A/C01/E09","direction":["A/C01/c_signal","A/C01/c_max"],"auxiliary":["A/C01/slot","A/views/I/0/rlim_max"],"input_keys":["A/views/I/0/rlim_max"],"visited":[["E05","A/C01/c_signal","DEPENDENCY",true],["E01","A/C01/slot","DEPENDENCY",true],["rlim_max","A/views/I/0/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1525,1525],"byte_range":[48661,50078],"five":[1417,1,0,0,"5d365730cfd0"]},"payload":{"lines":[1525,1525],"byte_range":[48676,50077],"five":[1401,0,0,0,"342b7606dff3"]}},"value_fingerprint":"efa31c62a1c9"},"B":{"key":"B/C01/E09","direction":["B/C01/c_signal","B/C01/c_max"],"auxiliary":["B/C01/slot","B/matrix/I/1"],"input_keys":["B/matrix/I/1"],"visited":[["E05","B/C01/c_signal","DEPENDENCY",true],["E01","B/C01/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/1","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1813,1813],"byte_range":[69798,71475],"five":[1677,1,0,0,"f0c59ab0b995"]},"payload":{"lines":[1813,1813],"byte_range":[69859,71472],"five":[1613,0,0,0,"b5a343baafe7"]}},"value_fingerprint":"efa31c62a1c9"},"aligned":{"case":"C01","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"秒","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q01","Q20","Q18"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/c_signal","C01/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":0,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C01.E10": {"A":{"key":"A/C01/E10","direction":["A/C01/t_signal","A/C01/shared_signal"],"auxiliary":["A/C01/c_signal"],"input_keys":[],"visited":[["E04","A/C01/t_signal","DEPENDENCY",true],["E05","A/C01/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1526,1526],"byte_range":[50078,51110],"five":[1032,1,0,0,"08be87eec3e1"]},"payload":{"lines":[1526,1526],"byte_range":[50093,51109],"five":[1016,0,0,0,"26d54011aaf0"]}},"value_fingerprint":"0a07c5afcb32"},"B":{"key":"B/C01/E10","direction":["B/C01/t_signal","B/C01/shared_signal"],"auxiliary":["B/C01/c_signal"],"input_keys":[],"visited":[["E04","B/C01/t_signal","DEPENDENCY",true],["E05","B/C01/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1814,1814],"byte_range":[71475,72735],"five":[1260,1,0,0,"ee9d92ada087"]},"payload":{"lines":[1814,1814],"byte_range":[71544,72732],"five":[1188,0,0,0,"e9ee5bfaaf19"]}},"value_fingerprint":"0a07c5afcb32"},"aligned":{"case":"C01","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/t_signal","C01/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","I"]}],"result_events":1,"first_cause":null}}
  "C01.E11": {"A":{"key":"A/C01/E11","direction":["A/C01/c_signal","A/C01/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C01/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1527,1527],"byte_range":[51110,52477],"five":[1367,1,0,0,"a2a5176fff7c"]},"payload":{"lines":[1527,1527],"byte_range":[51125,52476],"five":[1351,0,0,0,"916af90cece6"]}},"value_fingerprint":"36292e643169"},"B":{"key":"B/C01/E11","direction":["B/C01/c_signal","B/C01/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C01/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1815,1815],"byte_range":[72735,74361],"five":[1626,1,0,0,"7e1f6e57b1f5"]},"payload":{"lines":[1815,1815],"byte_range":[72803,74358],"five":[1555,0,0,0,"5dcd7ca94848"]}},"value_fingerprint":"36292e643169"},"aligned":{"case":"C01","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/c_signal","C01/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C01.E12": {"A":{"key":"A/C01/E12","direction":["A/C01/nofile_ulong","A/C01/consumer"],"auxiliary":["A/C01/input/from_uint","A/C01/compare/from_ge_nofile","A/C01/input/flags","A/C01/call/alloc_fd"],"input_keys":["A/C01/input/from_uint","A/C01/compare/from_ge_nofile","A/C01/input/flags","A/C01/call/alloc_fd"],"visited":[["E11","A/C01/nofile_ulong","DEPENDENCY",true],["from_uint","A/C01/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C01/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C01/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C01/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1528,1528],"byte_range":[52477,54456],"five":[1979,1,0,0,"35812cc1823f"]},"payload":{"lines":[1528,1528],"byte_range":[52492,54455],"five":[1963,0,0,0,"08c6e9f9da94"]}},"value_fingerprint":"37f855585d4b"},"B":{"key":"B/C01/E12","direction":["B/C01/nofile_ulong","B/C01/consumer"],"auxiliary":["B/C01/case_vector/3","B/C01/predicate/upper_bound","B/C01/case_vector/4","B/C01/call/alloc_fd"],"input_keys":["B/C01/case_vector/3","B/C01/predicate/upper_bound","B/C01/case_vector/4","B/C01/call/alloc_fd"],"visited":[["E11","B/C01/nofile_ulong","DEPENDENCY",true],["from_uint","B/C01/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C01/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C01/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C01/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1816,1816],"byte_range":[74361,76696],"five":[2335,1,0,0,"0577bd934a27"]},"payload":{"lines":[1816,1816],"byte_range":[74429,76693],"five":[2264,0,0,0,"7627fca3d896"]}},"value_fingerprint":"37f855585d4b"},"aligned":{"case":"C01","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[0,1024,0],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C01/nofile_ulong","C01/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":0,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":1024,"end_uint":1024,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[0,1024,0]}],"result_events":1,"first_cause":null}}
  "C02.E01": {"A":{"key":"A/C02/E01","direction":["A/C02/k","A/C02/slot"],"auxiliary":["A/C02/input/k"],"input_keys":["A/C02/input/k"],"visited":[["k","A/C02/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1529,1529],"byte_range":[54456,55443],"five":[987,1,0,0,"497e2c14d320"]},"payload":{"lines":[1529,1529],"byte_range":[54471,55442],"five":[971,0,0,0,"f8743da77bb5"]}},"value_fingerprint":"50e4df68a1d0"},"B":{"key":"B/C02/E01","direction":["B/C02/k","B/C02/slot"],"auxiliary":["B/C02/case_vector/0"],"input_keys":["B/C02/case_vector/0"],"visited":[["k","B/C02/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1817,1817],"byte_range":[76696,77913],"five":[1217,1,0,0,"b70c1be3cd73"]},"payload":{"lines":[1817,1817],"byte_range":[76749,77910],"five":[1161,0,0,0,"384a4980381f"]}},"value_fingerprint":"50e4df68a1d0"},"aligned":{"case":"C02","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":1,"index_type":"uint","name":"RLIMIT_FSIZE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q02","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/k","C02/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C02.E02": {"A":{"key":"A/C02/E02","direction":["A/C02/slot","A/C02/initial_cur"],"auxiliary":["A/views/I/1/rlim_cur"],"input_keys":["A/views/I/1/rlim_cur"],"visited":[["E01","A/C02/slot","DEPENDENCY",true],["initial_cur","A/views/I/1/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1530,1530],"byte_range":[55443,56548],"five":[1105,1,0,0,"b1953123afcb"]},"payload":{"lines":[1530,1530],"byte_range":[55458,56547],"five":[1089,0,0,0,"ec86f2468bb5"]}},"value_fingerprint":"d5b05d99f881"},"B":{"key":"B/C02/E02","direction":["B/C02/slot","B/C02/initial_cur"],"auxiliary":["B/matrix/I/2"],"input_keys":["B/matrix/I/2"],"visited":[["E01","B/C02/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/2","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1818,1818],"byte_range":[77913,79222],"five":[1309,1,0,0,"eef26c33533b"]},"payload":{"lines":[1818,1818],"byte_range":[77976,79219],"five":[1243,0,0,0,"ab10191f4b87"]}},"value_fingerprint":"d5b05d99f881"},"aligned":{"case":"C02","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"文件字节","infinite_sentinel":true},"proof_slots":{"actual":["Q02","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/slot","C02/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C02.E03": {"A":{"key":"A/C02/E03","direction":["A/C02/slot","A/C02/initial_max"],"auxiliary":["A/views/I/1/rlim_max"],"input_keys":["A/views/I/1/rlim_max"],"visited":[["E01","A/C02/slot","DEPENDENCY",true],["initial_max","A/views/I/1/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1531,1531],"byte_range":[56548,57653],"five":[1105,1,0,0,"70e110264afa"]},"payload":{"lines":[1531,1531],"byte_range":[56563,57652],"five":[1089,0,0,0,"ab90c2308191"]}},"value_fingerprint":"15143c772a9c"},"B":{"key":"B/C02/E03","direction":["B/C02/slot","B/C02/initial_max"],"auxiliary":["B/matrix/I/3"],"input_keys":["B/matrix/I/3"],"visited":[["E01","B/C02/slot","DEPENDENCY",true],["initial_max","B/matrix/I/3","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1819,1819],"byte_range":[79222,80531],"five":[1309,1,0,0,"3e42a41c2542"]},"payload":{"lines":[1819,1819],"byte_range":[79285,80528],"five":[1243,0,0,0,"c01f567b0ef4"]}},"value_fingerprint":"15143c772a9c"},"aligned":{"case":"C02","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"文件字节","infinite_sentinel":true},"proof_slots":{"actual":["Q02","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/slot","C02/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C02.E04": {"A":{"key":"A/C02/E04","direction":["A/C02/t","A/C02/t_signal"],"auxiliary":["A/C02/input/t_signal"],"input_keys":["A/C02/input/t_signal"],"visited":[["t_signal","A/C02/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1532,1532],"byte_range":[57653,58638],"five":[985,1,0,0,"131af1199751"]},"payload":{"lines":[1532,1532],"byte_range":[57668,58637],"five":[969,0,0,0,"82a8f11f9f9c"]}},"value_fingerprint":"a2181a35766b"},"B":{"key":"B/C02/E04","direction":["B/C02/t","B/C02/t_signal"],"auxiliary":["B/C02/case_vector/1"],"input_keys":["B/C02/case_vector/1"],"visited":[["t_signal","B/C02/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1820,1820],"byte_range":[80531,81725],"five":[1194,1,0,0,"bb44b23a3f5e"]},"payload":{"lines":[1820,1820],"byte_range":[80588,81722],"five":[1134,0,0,0,"18d27124d8b0"]}},"value_fingerprint":"a2181a35766b"},"aligned":{"case":"C02","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C02.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C02/t","C02/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C02.E05": {"A":{"key":"A/C02/E05","direction":["A/C02/c","A/C02/c_signal"],"auxiliary":["A/C02/input/c_signal"],"input_keys":["A/C02/input/c_signal"],"visited":[["c_signal","A/C02/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1533,1533],"byte_range":[58638,59761],"five":[1123,1,0,0,"413d33500c96"]},"payload":{"lines":[1533,1533],"byte_range":[58653,59760],"five":[1107,0,0,0,"b3b3e044b53c"]}},"value_fingerprint":"c0b8f08297f6"},"B":{"key":"B/C02/E05","direction":["B/C02/c","B/C02/c_signal"],"auxiliary":["B/C02/case_vector/2"],"input_keys":["B/C02/case_vector/2"],"visited":[["c_signal","B/C02/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1821,1821],"byte_range":[81725,83079],"five":[1354,1,0,0,"49e95502f679"]},"payload":{"lines":[1821,1821],"byte_range":[81782,83076],"five":[1294,0,0,0,"091948b5559d"]}},"value_fingerprint":"c0b8f08297f6"},"aligned":{"case":"C02","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C02.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C02/c","C02/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C02.c"}],"result_events":1,"first_cause":null}}
  "C02.E06": {"A":{"key":"A/C02/E06","direction":["A/C02/t_signal","A/C02/t_cur"],"auxiliary":["A/C02/slot","A/views/V/1/rlim_cur"],"input_keys":["A/views/V/1/rlim_cur"],"visited":[["E04","A/C02/t_signal","DEPENDENCY",true],["E01","A/C02/slot","DEPENDENCY",true],["rlim_cur","A/views/V/1/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1534,1534],"byte_range":[59761,61098],"five":[1337,1,0,0,"2b5d776645f7"]},"payload":{"lines":[1534,1534],"byte_range":[59776,61097],"five":[1321,0,0,0,"f9c48b8043c0"]}},"value_fingerprint":"6a77c6119bff"},"B":{"key":"B/C02/E06","direction":["B/C02/t_signal","B/C02/t_cur"],"auxiliary":["B/C02/slot","B/matrix/V/2"],"input_keys":["B/matrix/V/2"],"visited":[["E04","B/C02/t_signal","DEPENDENCY",true],["E01","B/C02/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/2","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1822,1822],"byte_range":[83079,84666],"five":[1587,1,0,0,"646702a0016a"]},"payload":{"lines":[1822,1822],"byte_range":[83140,84663],"five":[1523,0,0,0,"8cdcdb1ce10b"]}},"value_fingerprint":"6a77c6119bff"},"aligned":{"case":"C02","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":34,"unit":"文件字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/t_signal","C02/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":1,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C02.E07": {"A":{"key":"A/C02/E07","direction":["A/C02/t_signal","A/C02/t_max"],"auxiliary":["A/C02/slot","A/views/V/1/rlim_max"],"input_keys":["A/views/V/1/rlim_max"],"visited":[["E04","A/C02/t_signal","DEPENDENCY",true],["E01","A/C02/slot","DEPENDENCY",true],["rlim_max","A/views/V/1/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1535,1535],"byte_range":[61098,62443],"five":[1345,1,0,0,"a41697b7464c"]},"payload":{"lines":[1535,1535],"byte_range":[61113,62442],"five":[1329,0,0,0,"664953a7087a"]}},"value_fingerprint":"27e3be782f9f"},"B":{"key":"B/C02/E07","direction":["B/C02/t_signal","B/C02/t_max"],"auxiliary":["B/C02/slot","B/matrix/V/3"],"input_keys":["B/matrix/V/3"],"visited":[["E04","B/C02/t_signal","DEPENDENCY",true],["E01","B/C02/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/3","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1823,1823],"byte_range":[84666,86261],"five":[1595,1,0,0,"ec4d8f546006"]},"payload":{"lines":[1823,1823],"byte_range":[84727,86258],"five":[1531,0,0,0,"68aa29f88997"]}},"value_fingerprint":"27e3be782f9f"},"aligned":{"case":"C02","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":68,"unit":"文件字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/t_signal","C02/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":1,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C02.E08": {"A":{"key":"A/C02/E08","direction":["A/C02/c_signal","A/C02/c_cur"],"auxiliary":["A/C02/slot","A/views/I/1/rlim_cur"],"input_keys":["A/views/I/1/rlim_cur"],"visited":[["E05","A/C02/c_signal","DEPENDENCY",true],["E01","A/C02/slot","DEPENDENCY",true],["rlim_cur","A/views/I/1/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1536,1536],"byte_range":[62443,63862],"five":[1419,1,0,0,"a3ad919fa3fd"]},"payload":{"lines":[1536,1536],"byte_range":[62458,63861],"five":[1403,0,0,0,"0a9aa853be8b"]}},"value_fingerprint":"38e5fde6aac8"},"B":{"key":"B/C02/E08","direction":["B/C02/c_signal","B/C02/c_cur"],"auxiliary":["B/C02/slot","B/matrix/I/2"],"input_keys":["B/matrix/I/2"],"visited":[["E05","B/C02/c_signal","DEPENDENCY",true],["E01","B/C02/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/2","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1824,1824],"byte_range":[86261,87940],"five":[1679,1,0,0,"b0e9366adfb4"]},"payload":{"lines":[1824,1824],"byte_range":[86322,87937],"five":[1615,0,0,0,"8403ec7e30eb"]}},"value_fingerprint":"38e5fde6aac8"},"aligned":{"case":"C02","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"文件字节","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q02","Q20","Q18"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/c_signal","C02/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":1,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C02.E09": {"A":{"key":"A/C02/E09","direction":["A/C02/c_signal","A/C02/c_max"],"auxiliary":["A/C02/slot","A/views/I/1/rlim_max"],"input_keys":["A/views/I/1/rlim_max"],"visited":[["E05","A/C02/c_signal","DEPENDENCY",true],["E01","A/C02/slot","DEPENDENCY",true],["rlim_max","A/views/I/1/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1537,1537],"byte_range":[63862,65297],"five":[1435,1,0,0,"7ef1c606edea"]},"payload":{"lines":[1537,1537],"byte_range":[63877,65296],"five":[1419,0,0,0,"365db8601730"]}},"value_fingerprint":"7db07adcf345"},"B":{"key":"B/C02/E09","direction":["B/C02/c_signal","B/C02/c_max"],"auxiliary":["B/C02/slot","B/matrix/I/3"],"input_keys":["B/matrix/I/3"],"visited":[["E05","B/C02/c_signal","DEPENDENCY",true],["E01","B/C02/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/3","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1825,1825],"byte_range":[87940,89635],"five":[1695,1,0,0,"7cdebc775dec"]},"payload":{"lines":[1825,1825],"byte_range":[88001,89632],"five":[1631,0,0,0,"37076421aa8c"]}},"value_fingerprint":"7db07adcf345"},"aligned":{"case":"C02","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"文件字节","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q02","Q20","Q18"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/c_signal","C02/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":1,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C02.E10": {"A":{"key":"A/C02/E10","direction":["A/C02/t_signal","A/C02/shared_signal"],"auxiliary":["A/C02/c_signal"],"input_keys":[],"visited":[["E04","A/C02/t_signal","DEPENDENCY",true],["E05","A/C02/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1538,1538],"byte_range":[65297,66331],"five":[1034,1,0,0,"0ef175ec1ab8"]},"payload":{"lines":[1538,1538],"byte_range":[65312,66330],"five":[1018,0,0,0,"8f617106cb8c"]}},"value_fingerprint":"f3f465b171e9"},"B":{"key":"B/C02/E10","direction":["B/C02/t_signal","B/C02/shared_signal"],"auxiliary":["B/C02/c_signal"],"input_keys":[],"visited":[["E04","B/C02/t_signal","DEPENDENCY",true],["E05","B/C02/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1826,1826],"byte_range":[89635,90897],"five":[1262,1,0,0,"8e51cae917fd"]},"payload":{"lines":[1826,1826],"byte_range":[89704,90894],"five":[1190,0,0,0,"01e67e09a918"]}},"value_fingerprint":"f3f465b171e9"},"aligned":{"case":"C02","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/t_signal","C02/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","I"]}],"result_events":1,"first_cause":null}}
  "C02.E11": {"A":{"key":"A/C02/E11","direction":["A/C02/c_signal","A/C02/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C02/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1539,1539],"byte_range":[66331,67698],"five":[1367,1,0,0,"91ff5a1882aa"]},"payload":{"lines":[1539,1539],"byte_range":[66346,67697],"five":[1351,0,0,0,"b8401f9d166b"]}},"value_fingerprint":"34817532b893"},"B":{"key":"B/C02/E11","direction":["B/C02/c_signal","B/C02/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C02/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1827,1827],"byte_range":[90897,92523],"five":[1626,1,0,0,"09457dcf4523"]},"payload":{"lines":[1827,1827],"byte_range":[90965,92520],"five":[1555,0,0,0,"89a016f605a7"]}},"value_fingerprint":"34817532b893"},"aligned":{"case":"C02","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/c_signal","C02/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C02.E12": {"A":{"key":"A/C02/E12","direction":["A/C02/nofile_ulong","A/C02/consumer"],"auxiliary":["A/C02/input/from_uint","A/C02/compare/from_ge_nofile"],"input_keys":["A/C02/input/from_uint","A/C02/compare/from_ge_nofile"],"visited":[["E11","A/C02/nofile_ulong","DEPENDENCY",true],["from_uint","A/C02/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C02/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1540,1540],"byte_range":[67698,69200],"five":[1502,1,0,0,"24d3f1202226"]},"payload":{"lines":[1540,1540],"byte_range":[67713,69199],"five":[1486,0,0,0,"90ec14178e9a"]}},"value_fingerprint":"e8ef189b36ab"},"B":{"key":"B/C02/E12","direction":["B/C02/nofile_ulong","B/C02/consumer"],"auxiliary":["B/C02/case_vector/3","B/C02/predicate/upper_bound"],"input_keys":["B/C02/case_vector/3","B/C02/predicate/upper_bound"],"visited":[["E11","B/C02/nofile_ulong","DEPENDENCY",true],["from_uint","B/C02/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C02/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1828,1828],"byte_range":[92523,94309],"five":[1786,1,0,0,"8e87e01e567a"]},"payload":{"lines":[1828,1828],"byte_range":[92591,94306],"five":[1715,0,0,0,"bc1cd3cfec0d"]}},"value_fingerprint":"e8ef189b36ab"},"aligned":{"case":"C02","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C02/nofile_ulong","C02/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":1024,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C03.E01": {"A":{"key":"A/C03/E01","direction":["A/C03/k","A/C03/slot"],"auxiliary":["A/C03/input/k"],"input_keys":["A/C03/input/k"],"visited":[["k","A/C03/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1541,1541],"byte_range":[69200,70185],"five":[985,1,0,0,"c69ca45443d6"]},"payload":{"lines":[1541,1541],"byte_range":[69215,70184],"five":[969,0,0,0,"f16818c5cf38"]}},"value_fingerprint":"4f7664c5c3e4"},"B":{"key":"B/C03/E01","direction":["B/C03/k","B/C03/slot"],"auxiliary":["B/C03/case_vector/0"],"input_keys":["B/C03/case_vector/0"],"visited":[["k","B/C03/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1829,1829],"byte_range":[94309,95524],"five":[1215,1,0,0,"e327efea7b60"]},"payload":{"lines":[1829,1829],"byte_range":[94362,95521],"five":[1159,0,0,0,"5bcdf3a31833"]}},"value_fingerprint":"4f7664c5c3e4"},"aligned":{"case":"C03","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":2,"index_type":"uint","name":"RLIMIT_DATA"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q03","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/k","C03/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C03.E02": {"A":{"key":"A/C03/E02","direction":["A/C03/slot","A/C03/initial_cur"],"auxiliary":["A/views/I/2/rlim_cur"],"input_keys":["A/views/I/2/rlim_cur"],"visited":[["E01","A/C03/slot","DEPENDENCY",true],["initial_cur","A/views/I/2/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1542,1542],"byte_range":[70185,71290],"five":[1105,1,0,0,"dd1fa26e6f3b"]},"payload":{"lines":[1542,1542],"byte_range":[70200,71289],"five":[1089,0,0,0,"d17ad2a7be35"]}},"value_fingerprint":"97187b209b8c"},"B":{"key":"B/C03/E02","direction":["B/C03/slot","B/C03/initial_cur"],"auxiliary":["B/matrix/I/4"],"input_keys":["B/matrix/I/4"],"visited":[["E01","B/C03/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/4","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1830,1830],"byte_range":[95524,96833],"five":[1309,1,0,0,"10b185dae671"]},"payload":{"lines":[1830,1830],"byte_range":[95587,96830],"five":[1243,0,0,0,"0d90f892dab3"]}},"value_fingerprint":"97187b209b8c"},"aligned":{"case":"C03","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"数据字节","infinite_sentinel":true},"proof_slots":{"actual":["Q03","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/slot","C03/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C03.E03": {"A":{"key":"A/C03/E03","direction":["A/C03/slot","A/C03/initial_max"],"auxiliary":["A/views/I/2/rlim_max"],"input_keys":["A/views/I/2/rlim_max"],"visited":[["E01","A/C03/slot","DEPENDENCY",true],["initial_max","A/views/I/2/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1543,1543],"byte_range":[71290,72395],"five":[1105,1,0,0,"d386181f9f91"]},"payload":{"lines":[1543,1543],"byte_range":[71305,72394],"five":[1089,0,0,0,"5b3b0675dc51"]}},"value_fingerprint":"e54938d301e0"},"B":{"key":"B/C03/E03","direction":["B/C03/slot","B/C03/initial_max"],"auxiliary":["B/matrix/I/5"],"input_keys":["B/matrix/I/5"],"visited":[["E01","B/C03/slot","DEPENDENCY",true],["initial_max","B/matrix/I/5","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1831,1831],"byte_range":[96833,98142],"five":[1309,1,0,0,"b6f791683341"]},"payload":{"lines":[1831,1831],"byte_range":[96896,98139],"five":[1243,0,0,0,"02fc13e507fc"]}},"value_fingerprint":"e54938d301e0"},"aligned":{"case":"C03","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"数据字节","infinite_sentinel":true},"proof_slots":{"actual":["Q03","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/slot","C03/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C03.E04": {"A":{"key":"A/C03/E04","direction":["A/C03/t","A/C03/t_signal"],"auxiliary":["A/C03/input/t_signal"],"input_keys":["A/C03/input/t_signal"],"visited":[["t_signal","A/C03/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1544,1544],"byte_range":[72395,73380],"five":[985,1,0,0,"3cb3d46407db"]},"payload":{"lines":[1544,1544],"byte_range":[72410,73379],"five":[969,0,0,0,"ab739ed6c559"]}},"value_fingerprint":"d2580d0a6bb3"},"B":{"key":"B/C03/E04","direction":["B/C03/t","B/C03/t_signal"],"auxiliary":["B/C03/case_vector/1"],"input_keys":["B/C03/case_vector/1"],"visited":[["t_signal","B/C03/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1832,1832],"byte_range":[98142,99336],"five":[1194,1,0,0,"cded067e0008"]},"payload":{"lines":[1832,1832],"byte_range":[98199,99333],"five":[1134,0,0,0,"7f9424ff0de0"]}},"value_fingerprint":"d2580d0a6bb3"},"aligned":{"case":"C03","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C03.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C03/t","C03/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C03.E05": {"A":{"key":"A/C03/E05","direction":["A/C03/c","A/C03/c_signal"],"auxiliary":["A/C03/input/c_signal"],"input_keys":["A/C03/input/c_signal"],"visited":[["c_signal","A/C03/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1545,1545],"byte_range":[73380,74503],"five":[1123,1,0,0,"af0cbe2233ca"]},"payload":{"lines":[1545,1545],"byte_range":[73395,74502],"five":[1107,0,0,0,"88432d7e1499"]}},"value_fingerprint":"c8ba77e8904c"},"B":{"key":"B/C03/E05","direction":["B/C03/c","B/C03/c_signal"],"auxiliary":["B/C03/case_vector/2"],"input_keys":["B/C03/case_vector/2"],"visited":[["c_signal","B/C03/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1833,1833],"byte_range":[99336,100690],"five":[1354,1,0,0,"67fc6811f575"]},"payload":{"lines":[1833,1833],"byte_range":[99393,100687],"five":[1294,0,0,0,"43ed89b43d81"]}},"value_fingerprint":"c8ba77e8904c"},"aligned":{"case":"C03","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C03.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C03/c","C03/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C03.c"}],"result_events":1,"first_cause":null}}
  "C03.E06": {"A":{"key":"A/C03/E06","direction":["A/C03/t_signal","A/C03/t_cur"],"auxiliary":["A/C03/slot","A/views/I/2/rlim_cur"],"input_keys":["A/views/I/2/rlim_cur"],"visited":[["E04","A/C03/t_signal","DEPENDENCY",true],["E01","A/C03/slot","DEPENDENCY",true],["rlim_cur","A/views/I/2/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1546,1546],"byte_range":[74503,75892],"five":[1389,1,0,0,"57d842bc7aa2"]},"payload":{"lines":[1546,1546],"byte_range":[74518,75891],"five":[1373,0,0,0,"0d7135efe555"]}},"value_fingerprint":"b0a1775341a0"},"B":{"key":"B/C03/E06","direction":["B/C03/t_signal","B/C03/t_cur"],"auxiliary":["B/C03/slot","B/matrix/I/4"],"input_keys":["B/matrix/I/4"],"visited":[["E04","B/C03/t_signal","DEPENDENCY",true],["E01","B/C03/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/4","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1834,1834],"byte_range":[100690,102335],"five":[1645,1,0,0,"ab21fe42239c"]},"payload":{"lines":[1834,1834],"byte_range":[100751,102332],"five":[1581,0,0,0,"873f1f6c946a"]}},"value_fingerprint":"b0a1775341a0"},"aligned":{"case":"C03","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"数据字节","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q03","Q20","Q18"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/t_signal","C03/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":2,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C03.E07": {"A":{"key":"A/C03/E07","direction":["A/C03/t_signal","A/C03/t_max"],"auxiliary":["A/C03/slot","A/views/I/2/rlim_max"],"input_keys":["A/views/I/2/rlim_max"],"visited":[["E04","A/C03/t_signal","DEPENDENCY",true],["E01","A/C03/slot","DEPENDENCY",true],["rlim_max","A/views/I/2/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1547,1547],"byte_range":[75892,77289],"five":[1397,1,0,0,"291c4e1f832f"]},"payload":{"lines":[1547,1547],"byte_range":[75907,77288],"five":[1381,0,0,0,"e6d684c7e6d6"]}},"value_fingerprint":"4b8c60c304ff"},"B":{"key":"B/C03/E07","direction":["B/C03/t_signal","B/C03/t_max"],"auxiliary":["B/C03/slot","B/matrix/I/5"],"input_keys":["B/matrix/I/5"],"visited":[["E04","B/C03/t_signal","DEPENDENCY",true],["E01","B/C03/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/5","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1835,1835],"byte_range":[102335,103988],"five":[1653,1,0,0,"800d52e3c80f"]},"payload":{"lines":[1835,1835],"byte_range":[102396,103985],"five":[1589,0,0,0,"f5f3690feb58"]}},"value_fingerprint":"4b8c60c304ff"},"aligned":{"case":"C03","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"数据字节","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q03","Q20","Q18"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/t_signal","C03/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":2,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C03.E08": {"A":{"key":"A/C03/E08","direction":["A/C03/c_signal","A/C03/c_cur"],"auxiliary":["A/C03/slot","A/views/V/2/rlim_cur"],"input_keys":["A/views/V/2/rlim_cur"],"visited":[["E05","A/C03/c_signal","DEPENDENCY",true],["E01","A/C03/slot","DEPENDENCY",true],["rlim_cur","A/views/V/2/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1548,1548],"byte_range":[77289,78656],"five":[1367,1,0,0,"d92031d8e298"]},"payload":{"lines":[1548,1548],"byte_range":[77304,78655],"five":[1351,0,0,0,"a9714217adb5"]}},"value_fingerprint":"490cd303e7a0"},"B":{"key":"B/C03/E08","direction":["B/C03/c_signal","B/C03/c_cur"],"auxiliary":["B/C03/slot","B/matrix/V/4"],"input_keys":["B/matrix/V/4"],"visited":[["E05","B/C03/c_signal","DEPENDENCY",true],["E01","B/C03/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/4","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1836,1836],"byte_range":[103988,105609],"five":[1621,1,0,0,"429a86e443fe"]},"payload":{"lines":[1836,1836],"byte_range":[104049,105606],"five":[1557,0,0,0,"295132429a0d"]}},"value_fingerprint":"490cd303e7a0"},"aligned":{"case":"C03","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":36,"unit":"数据字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/c_signal","C03/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":2,"signal":"V","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C03.E09": {"A":{"key":"A/C03/E09","direction":["A/C03/c_signal","A/C03/c_max"],"auxiliary":["A/C03/slot","A/views/V/2/rlim_max"],"input_keys":["A/views/V/2/rlim_max"],"visited":[["E05","A/C03/c_signal","DEPENDENCY",true],["E01","A/C03/slot","DEPENDENCY",true],["rlim_max","A/views/V/2/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1549,1549],"byte_range":[78656,80039],"five":[1383,1,0,0,"dc1012505b8f"]},"payload":{"lines":[1549,1549],"byte_range":[78671,80038],"five":[1367,0,0,0,"348d62501726"]}},"value_fingerprint":"07be8d98dff3"},"B":{"key":"B/C03/E09","direction":["B/C03/c_signal","B/C03/c_max"],"auxiliary":["B/C03/slot","B/matrix/V/5"],"input_keys":["B/matrix/V/5"],"visited":[["E05","B/C03/c_signal","DEPENDENCY",true],["E01","B/C03/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/5","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1837,1837],"byte_range":[105609,107246],"five":[1637,1,0,0,"0540324e302b"]},"payload":{"lines":[1837,1837],"byte_range":[105670,107243],"five":[1573,0,0,0,"58517ebcd697"]}},"value_fingerprint":"07be8d98dff3"},"aligned":{"case":"C03","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":72,"unit":"数据字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/c_signal","C03/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":2,"signal":"V","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C03.E10": {"A":{"key":"A/C03/E10","direction":["A/C03/t_signal","A/C03/shared_signal"],"auxiliary":["A/C03/c_signal"],"input_keys":[],"visited":[["E04","A/C03/t_signal","DEPENDENCY",true],["E05","A/C03/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1550,1550],"byte_range":[80039,81073],"five":[1034,1,0,0,"2f517dee633c"]},"payload":{"lines":[1550,1550],"byte_range":[80054,81072],"five":[1018,0,0,0,"00a45f1ec283"]}},"value_fingerprint":"d0e06b9abbd6"},"B":{"key":"B/C03/E10","direction":["B/C03/t_signal","B/C03/shared_signal"],"auxiliary":["B/C03/c_signal"],"input_keys":[],"visited":[["E04","B/C03/t_signal","DEPENDENCY",true],["E05","B/C03/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1838,1838],"byte_range":[107246,108508],"five":[1262,1,0,0,"89bc16c3dd07"]},"payload":{"lines":[1838,1838],"byte_range":[107315,108505],"five":[1190,0,0,0,"792c42b00313"]}},"value_fingerprint":"d0e06b9abbd6"},"aligned":{"case":"C03","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/t_signal","C03/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","V"]}],"result_events":1,"first_cause":null}}
  "C03.E11": {"A":{"key":"A/C03/E11","direction":["A/C03/c_signal","A/C03/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C03/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1551,1551],"byte_range":[81073,82418],"five":[1345,1,0,0,"e67db766d915"]},"payload":{"lines":[1551,1551],"byte_range":[81088,82417],"five":[1329,0,0,0,"ef8e30f41569"]}},"value_fingerprint":"c770c857fbfe"},"B":{"key":"B/C03/E11","direction":["B/C03/c_signal","B/C03/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C03/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1839,1839],"byte_range":[108508,110106],"five":[1598,1,0,0,"bb87d2546b54"]},"payload":{"lines":[1839,1839],"byte_range":[108576,110103],"five":[1527,0,0,0,"d67d5e8bb62a"]}},"value_fingerprint":"c770c857fbfe"},"aligned":{"case":"C03","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/c_signal","C03/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C03.E12": {"A":{"key":"A/C03/E12","direction":["A/C03/nofile_ulong","A/C03/consumer"],"auxiliary":["A/C03/input/from_uint","A/C03/compare/from_ge_nofile","A/C03/input/flags","A/C03/call/alloc_fd"],"input_keys":["A/C03/input/from_uint","A/C03/compare/from_ge_nofile","A/C03/input/flags","A/C03/call/alloc_fd"],"visited":[["E11","A/C03/nofile_ulong","DEPENDENCY",true],["from_uint","A/C03/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C03/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C03/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C03/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1552,1552],"byte_range":[82418,84389],"five":[1971,1,0,0,"5fc1c154eee0"]},"payload":{"lines":[1552,1552],"byte_range":[82433,84388],"five":[1955,0,0,0,"c1c3572fd525"]}},"value_fingerprint":"f1f372608bc0"},"B":{"key":"B/C03/E12","direction":["B/C03/nofile_ulong","B/C03/consumer"],"auxiliary":["B/C03/case_vector/3","B/C03/predicate/upper_bound","B/C03/case_vector/4","B/C03/call/alloc_fd"],"input_keys":["B/C03/case_vector/3","B/C03/predicate/upper_bound","B/C03/case_vector/4","B/C03/call/alloc_fd"],"visited":[["E11","B/C03/nofile_ulong","DEPENDENCY",true],["from_uint","B/C03/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C03/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C03/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C03/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1840,1840],"byte_range":[110106,112433],"five":[2327,1,0,0,"9d7248546440"]},"payload":{"lines":[1840,1840],"byte_range":[110174,112430],"five":[2256,0,0,0,"160218e751c9"]}},"value_fingerprint":"f1f372608bc0"},"aligned":{"case":"C03","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[63,64,2],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C03/nofile_ulong","C03/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":63,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":64,"end_uint":64,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[63,64,2]}],"result_events":1,"first_cause":null}}
  "C04.E01": {"A":{"key":"A/C04/E01","direction":["A/C04/k","A/C04/slot"],"auxiliary":["A/C04/input/k"],"input_keys":["A/C04/input/k"],"visited":[["k","A/C04/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1553,1553],"byte_range":[84389,85376],"five":[987,1,0,0,"7e8235211b87"]},"payload":{"lines":[1553,1553],"byte_range":[84404,85375],"five":[971,0,0,0,"bbca2e1c72e0"]}},"value_fingerprint":"b30c72ee5b6c"},"B":{"key":"B/C04/E01","direction":["B/C04/k","B/C04/slot"],"auxiliary":["B/C04/case_vector/0"],"input_keys":["B/C04/case_vector/0"],"visited":[["k","B/C04/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1841,1841],"byte_range":[112433,113650],"five":[1217,1,0,0,"cf3d75f03fe8"]},"payload":{"lines":[1841,1841],"byte_range":[112486,113647],"five":[1161,0,0,0,"f8b43aab5668"]}},"value_fingerprint":"b30c72ee5b6c"},"aligned":{"case":"C04","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":3,"index_type":"uint","name":"RLIMIT_STACK"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q04","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/k","C04/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C04.E02": {"A":{"key":"A/C04/E02","direction":["A/C04/slot","A/C04/initial_cur"],"auxiliary":["A/views/I/3/rlim_cur"],"input_keys":["A/views/I/3/rlim_cur"],"visited":[["E01","A/C04/slot","DEPENDENCY",true],["initial_cur","A/views/I/3/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1554,1554],"byte_range":[85376,86451],"five":[1075,1,0,0,"1ebe01a03174"]},"payload":{"lines":[1554,1554],"byte_range":[85391,86450],"five":[1059,0,0,0,"83de6c43fd9c"]}},"value_fingerprint":"a2c3ddf2a9a1"},"B":{"key":"B/C04/E02","direction":["B/C04/slot","B/C04/initial_cur"],"auxiliary":["B/matrix/I/6"],"input_keys":["B/matrix/I/6"],"visited":[["E01","B/C04/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/6","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1842,1842],"byte_range":[113650,114929],"five":[1279,1,0,0,"90568f656631"]},"payload":{"lines":[1842,1842],"byte_range":[113713,114926],"five":[1213,0,0,0,"ee67563e867c"]}},"value_fingerprint":"a2c3ddf2a9a1"},"aligned":{"case":"C04","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q04","Q20","Q28","Q24"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/slot","C04/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C04.E03": {"A":{"key":"A/C04/E03","direction":["A/C04/slot","A/C04/initial_max"],"auxiliary":["A/views/I/3/rlim_max"],"input_keys":["A/views/I/3/rlim_max"],"visited":[["E01","A/C04/slot","DEPENDENCY",true],["initial_max","A/views/I/3/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1555,1555],"byte_range":[86451,87550],"five":[1099,1,0,0,"dfe150a35fe9"]},"payload":{"lines":[1555,1555],"byte_range":[86466,87549],"five":[1083,0,0,0,"08732d8d238d"]}},"value_fingerprint":"b03a967a7709"},"B":{"key":"B/C04/E03","direction":["B/C04/slot","B/C04/initial_max"],"auxiliary":["B/matrix/I/7"],"input_keys":["B/matrix/I/7"],"visited":[["E01","B/C04/slot","DEPENDENCY",true],["initial_max","B/matrix/I/7","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1843,1843],"byte_range":[114929,116232],"five":[1303,1,0,0,"bb5a2921d82c"]},"payload":{"lines":[1843,1843],"byte_range":[114992,116229],"five":[1237,0,0,0,"6401c39791e6"]}},"value_fingerprint":"b03a967a7709"},"aligned":{"case":"C04","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"栈字节","infinite_sentinel":true},"proof_slots":{"actual":["Q04","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/slot","C04/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C04.E04": {"A":{"key":"A/C04/E04","direction":["A/C04/t","A/C04/t_signal"],"auxiliary":["A/C04/input/t_signal"],"input_keys":["A/C04/input/t_signal"],"visited":[["t_signal","A/C04/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1556,1556],"byte_range":[87550,88535],"five":[985,1,0,0,"c7e26f07c0ea"]},"payload":{"lines":[1556,1556],"byte_range":[87565,88534],"five":[969,0,0,0,"425793a8013e"]}},"value_fingerprint":"f06060dbad2f"},"B":{"key":"B/C04/E04","direction":["B/C04/t","B/C04/t_signal"],"auxiliary":["B/C04/case_vector/1"],"input_keys":["B/C04/case_vector/1"],"visited":[["t_signal","B/C04/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1844,1844],"byte_range":[116232,117426],"five":[1194,1,0,0,"c78eb0e1e882"]},"payload":{"lines":[1844,1844],"byte_range":[116289,117423],"five":[1134,0,0,0,"f3f102c4c2c7"]}},"value_fingerprint":"f06060dbad2f"},"aligned":{"case":"C04","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C04.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C04/t","C04/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C04.E05": {"A":{"key":"A/C04/E05","direction":["A/C04/c","A/C04/c_signal"],"auxiliary":["A/C04/input/c_signal"],"input_keys":["A/C04/input/c_signal"],"visited":[["c_signal","A/C04/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1557,1557],"byte_range":[88535,89658],"five":[1123,1,0,0,"bc3f68682379"]},"payload":{"lines":[1557,1557],"byte_range":[88550,89657],"five":[1107,0,0,0,"3c33bc81d70e"]}},"value_fingerprint":"2841b24e501e"},"B":{"key":"B/C04/E05","direction":["B/C04/c","B/C04/c_signal"],"auxiliary":["B/C04/case_vector/2"],"input_keys":["B/C04/case_vector/2"],"visited":[["c_signal","B/C04/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1845,1845],"byte_range":[117426,118780],"five":[1354,1,0,0,"71f3b297d267"]},"payload":{"lines":[1845,1845],"byte_range":[117483,118777],"five":[1294,0,0,0,"445848df9a1b"]}},"value_fingerprint":"2841b24e501e"},"aligned":{"case":"C04","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C04.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C04/c","C04/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C04.c"}],"result_events":1,"first_cause":null}}
  "C04.E06": {"A":{"key":"A/C04/E06","direction":["A/C04/t_signal","A/C04/t_cur"],"auxiliary":["A/C04/slot","A/views/V/3/rlim_cur"],"input_keys":["A/views/V/3/rlim_cur"],"visited":[["E04","A/C04/t_signal","DEPENDENCY",true],["E01","A/C04/slot","DEPENDENCY",true],["rlim_cur","A/views/V/3/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1558,1558],"byte_range":[89658,90989],"five":[1331,1,0,0,"ea373561d5ee"]},"payload":{"lines":[1558,1558],"byte_range":[89673,90988],"five":[1315,0,0,0,"27023dd9f9a9"]}},"value_fingerprint":"67552ae9155e"},"B":{"key":"B/C04/E06","direction":["B/C04/t_signal","B/C04/t_cur"],"auxiliary":["B/C04/slot","B/matrix/V/6"],"input_keys":["B/matrix/V/6"],"visited":[["E04","B/C04/t_signal","DEPENDENCY",true],["E01","B/C04/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/6","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1846,1846],"byte_range":[118780,120361],"five":[1581,1,0,0,"e48c825b2dbc"]},"payload":{"lines":[1846,1846],"byte_range":[118841,120358],"five":[1517,0,0,0,"d7c75e20139f"]}},"value_fingerprint":"67552ae9155e"},"aligned":{"case":"C04","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":38,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/t_signal","C04/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":3,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C04.E07": {"A":{"key":"A/C04/E07","direction":["A/C04/t_signal","A/C04/t_max"],"auxiliary":["A/C04/slot","A/views/V/3/rlim_max"],"input_keys":["A/views/V/3/rlim_max"],"visited":[["E04","A/C04/t_signal","DEPENDENCY",true],["E01","A/C04/slot","DEPENDENCY",true],["rlim_max","A/views/V/3/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1559,1559],"byte_range":[90989,92328],"five":[1339,1,0,0,"37145d9ae0c1"]},"payload":{"lines":[1559,1559],"byte_range":[91004,92327],"five":[1323,0,0,0,"cdfa04008bdb"]}},"value_fingerprint":"40a8f48e2b6a"},"B":{"key":"B/C04/E07","direction":["B/C04/t_signal","B/C04/t_max"],"auxiliary":["B/C04/slot","B/matrix/V/7"],"input_keys":["B/matrix/V/7"],"visited":[["E04","B/C04/t_signal","DEPENDENCY",true],["E01","B/C04/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/7","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1847,1847],"byte_range":[120361,121950],"five":[1589,1,0,0,"8bdf64f413b8"]},"payload":{"lines":[1847,1847],"byte_range":[120422,121947],"five":[1525,0,0,0,"27591ae7d07b"]}},"value_fingerprint":"40a8f48e2b6a"},"aligned":{"case":"C04","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":76,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/t_signal","C04/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":3,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C04.E08": {"A":{"key":"A/C04/E08","direction":["A/C04/c_signal","A/C04/c_cur"],"auxiliary":["A/C04/slot","A/views/V/3/rlim_cur"],"input_keys":["A/views/V/3/rlim_cur"],"visited":[["E05","A/C04/c_signal","DEPENDENCY",true],["E01","A/C04/slot","DEPENDENCY",true],["rlim_cur","A/views/V/3/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1560,1560],"byte_range":[92328,93689],"five":[1361,1,0,0,"ef279736978d"]},"payload":{"lines":[1560,1560],"byte_range":[92343,93688],"five":[1345,0,0,0,"c8ae6ebd80ae"]}},"value_fingerprint":"9a538a0df595"},"B":{"key":"B/C04/E08","direction":["B/C04/c_signal","B/C04/c_cur"],"auxiliary":["B/C04/slot","B/matrix/V/6"],"input_keys":["B/matrix/V/6"],"visited":[["E05","B/C04/c_signal","DEPENDENCY",true],["E01","B/C04/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/6","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1848,1848],"byte_range":[121950,123565],"five":[1615,1,0,0,"9174a39759d6"]},"payload":{"lines":[1848,1848],"byte_range":[122011,123562],"five":[1551,0,0,0,"7e735461e48f"]}},"value_fingerprint":"9a538a0df595"},"aligned":{"case":"C04","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":38,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/c_signal","C04/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":3,"signal":"V","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C04.E09": {"A":{"key":"A/C04/E09","direction":["A/C04/c_signal","A/C04/c_max"],"auxiliary":["A/C04/slot","A/views/V/3/rlim_max"],"input_keys":["A/views/V/3/rlim_max"],"visited":[["E05","A/C04/c_signal","DEPENDENCY",true],["E01","A/C04/slot","DEPENDENCY",true],["rlim_max","A/views/V/3/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1561,1561],"byte_range":[93689,95066],"five":[1377,1,0,0,"c94af328b500"]},"payload":{"lines":[1561,1561],"byte_range":[93704,95065],"five":[1361,0,0,0,"fd209cf84c8a"]}},"value_fingerprint":"7ac1aede4a20"},"B":{"key":"B/C04/E09","direction":["B/C04/c_signal","B/C04/c_max"],"auxiliary":["B/C04/slot","B/matrix/V/7"],"input_keys":["B/matrix/V/7"],"visited":[["E05","B/C04/c_signal","DEPENDENCY",true],["E01","B/C04/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/7","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1849,1849],"byte_range":[123565,125196],"five":[1631,1,0,0,"3512f4d511d2"]},"payload":{"lines":[1849,1849],"byte_range":[123626,125193],"five":[1567,0,0,0,"b5e92ad29966"]}},"value_fingerprint":"7ac1aede4a20"},"aligned":{"case":"C04","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":76,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/c_signal","C04/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":3,"signal":"V","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C04.E10": {"A":{"key":"A/C04/E10","direction":["A/C04/t_signal","A/C04/shared_signal"],"auxiliary":["A/C04/c_signal"],"input_keys":[],"visited":[["E04","A/C04/t_signal","DEPENDENCY",true],["E05","A/C04/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1562,1562],"byte_range":[95066,96098],"five":[1032,1,0,0,"8bc275ee5b51"]},"payload":{"lines":[1562,1562],"byte_range":[95081,96097],"five":[1016,0,0,0,"614044feeb6b"]}},"value_fingerprint":"601bd84f1e6f"},"B":{"key":"B/C04/E10","direction":["B/C04/t_signal","B/C04/shared_signal"],"auxiliary":["B/C04/c_signal"],"input_keys":[],"visited":[["E04","B/C04/t_signal","DEPENDENCY",true],["E05","B/C04/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1850,1850],"byte_range":[125196,126456],"five":[1260,1,0,0,"1602ecfdb0cc"]},"payload":{"lines":[1850,1850],"byte_range":[125265,126453],"five":[1188,0,0,0,"9a63ce24816b"]}},"value_fingerprint":"601bd84f1e6f"},"aligned":{"case":"C04","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/t_signal","C04/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","V"]}],"result_events":1,"first_cause":null}}
  "C04.E11": {"A":{"key":"A/C04/E11","direction":["A/C04/c_signal","A/C04/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C04/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1563,1563],"byte_range":[96098,97443],"five":[1345,1,0,0,"3ef1bc9524ae"]},"payload":{"lines":[1563,1563],"byte_range":[96113,97442],"five":[1329,0,0,0,"640266f6321c"]}},"value_fingerprint":"824f921543b3"},"B":{"key":"B/C04/E11","direction":["B/C04/c_signal","B/C04/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C04/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1851,1851],"byte_range":[126456,128054],"five":[1598,1,0,0,"31fe4f768114"]},"payload":{"lines":[1851,1851],"byte_range":[126524,128051],"five":[1527,0,0,0,"4ca5ed77fbb2"]}},"value_fingerprint":"824f921543b3"},"aligned":{"case":"C04","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/c_signal","C04/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C04.E12": {"A":{"key":"A/C04/E12","direction":["A/C04/nofile_ulong","A/C04/consumer"],"auxiliary":["A/C04/input/from_uint","A/C04/compare/from_ge_nofile"],"input_keys":["A/C04/input/from_uint","A/C04/compare/from_ge_nofile"],"visited":[["E11","A/C04/nofile_ulong","DEPENDENCY",true],["from_uint","A/C04/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C04/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1564,1564],"byte_range":[97443,98941],"five":[1498,1,0,0,"197e3a157e32"]},"payload":{"lines":[1564,1564],"byte_range":[97458,98940],"five":[1482,0,0,0,"af64b82eac9e"]}},"value_fingerprint":"21b87dd04011"},"B":{"key":"B/C04/E12","direction":["B/C04/nofile_ulong","B/C04/consumer"],"auxiliary":["B/C04/case_vector/3","B/C04/predicate/upper_bound"],"input_keys":["B/C04/case_vector/3","B/C04/predicate/upper_bound"],"visited":[["E11","B/C04/nofile_ulong","DEPENDENCY",true],["from_uint","B/C04/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C04/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1852,1852],"byte_range":[128054,129836],"five":[1782,1,0,0,"ef533a788f14"]},"payload":{"lines":[1852,1852],"byte_range":[128122,129833],"five":[1711,0,0,0,"5d6c2cbf75aa"]}},"value_fingerprint":"21b87dd04011"},"aligned":{"case":"C04","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C04/nofile_ulong","C04/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":64,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C05.E01": {"A":{"key":"A/C05/E01","direction":["A/C05/k","A/C05/slot"],"auxiliary":["A/C05/input/k"],"input_keys":["A/C05/input/k"],"visited":[["k","A/C05/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1565,1565],"byte_range":[98941,99926],"five":[985,1,0,0,"c920beae22ba"]},"payload":{"lines":[1565,1565],"byte_range":[98956,99925],"five":[969,0,0,0,"1c9689c51b73"]}},"value_fingerprint":"33f429e8a7b4"},"B":{"key":"B/C05/E01","direction":["B/C05/k","B/C05/slot"],"auxiliary":["B/C05/case_vector/0"],"input_keys":["B/C05/case_vector/0"],"visited":[["k","B/C05/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1853,1853],"byte_range":[129836,131051],"five":[1215,1,0,0,"f3fe2c263b1e"]},"payload":{"lines":[1853,1853],"byte_range":[129889,131048],"five":[1159,0,0,0,"b182cbf54cd3"]}},"value_fingerprint":"33f429e8a7b4"},"aligned":{"case":"C05","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":4,"index_type":"uint","name":"RLIMIT_CORE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q05","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/k","C05/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C05.E02": {"A":{"key":"A/C05/E02","direction":["A/C05/slot","A/C05/initial_cur"],"auxiliary":["A/views/I/4/rlim_cur"],"input_keys":["A/views/I/4/rlim_cur"],"visited":[["E01","A/C05/slot","DEPENDENCY",true],["initial_cur","A/views/I/4/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1566,1566],"byte_range":[99926,101001],"five":[1075,1,0,0,"79cf73e6d701"]},"payload":{"lines":[1566,1566],"byte_range":[99941,101000],"five":[1059,0,0,0,"cbb81e0f4aee"]}},"value_fingerprint":"cc53f472909a"},"B":{"key":"B/C05/E02","direction":["B/C05/slot","B/C05/initial_cur"],"auxiliary":["B/matrix/I/8"],"input_keys":["B/matrix/I/8"],"visited":[["E01","B/C05/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/8","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1854,1854],"byte_range":[131051,132328],"five":[1277,1,0,0,"beea362f53a4"]},"payload":{"lines":[1854,1854],"byte_range":[131114,132325],"five":[1211,0,0,0,"7dc2bc187477"]}},"value_fingerprint":"cc53f472909a"},"aligned":{"case":"C05","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"核心转储字节","infinite_sentinel":false},"proof_slots":{"actual":["Q05","Q21","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/slot","C05/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C05.E03": {"A":{"key":"A/C05/E03","direction":["A/C05/slot","A/C05/initial_max"],"auxiliary":["A/views/I/4/rlim_max"],"input_keys":["A/views/I/4/rlim_max"],"visited":[["E01","A/C05/slot","DEPENDENCY",true],["initial_max","A/views/I/4/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1567,1567],"byte_range":[101001,102118],"five":[1117,1,0,0,"540d0681b6a4"]},"payload":{"lines":[1567,1567],"byte_range":[101016,102117],"five":[1101,0,0,0,"088237e8a4c7"]}},"value_fingerprint":"4a9b92c5429c"},"B":{"key":"B/C05/E03","direction":["B/C05/slot","B/C05/initial_max"],"auxiliary":["B/matrix/I/9"],"input_keys":["B/matrix/I/9"],"visited":[["E01","B/C05/slot","DEPENDENCY",true],["initial_max","B/matrix/I/9","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1855,1855],"byte_range":[132328,133649],"five":[1321,1,0,0,"8303899460d7"]},"payload":{"lines":[1855,1855],"byte_range":[132391,133646],"five":[1255,0,0,0,"3aa470c6e2cd"]}},"value_fingerprint":"4a9b92c5429c"},"aligned":{"case":"C05","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"核心转储字节","infinite_sentinel":true},"proof_slots":{"actual":["Q05","Q21","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/slot","C05/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C05.E04": {"A":{"key":"A/C05/E04","direction":["A/C05/t","A/C05/t_signal"],"auxiliary":["A/C05/input/t_signal"],"input_keys":["A/C05/input/t_signal"],"visited":[["t_signal","A/C05/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1568,1568],"byte_range":[102118,103103],"five":[985,1,0,0,"ca399acfc243"]},"payload":{"lines":[1568,1568],"byte_range":[102133,103102],"five":[969,0,0,0,"f94686841dd8"]}},"value_fingerprint":"cb81eae2ef4d"},"B":{"key":"B/C05/E04","direction":["B/C05/t","B/C05/t_signal"],"auxiliary":["B/C05/case_vector/1"],"input_keys":["B/C05/case_vector/1"],"visited":[["t_signal","B/C05/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1856,1856],"byte_range":[133649,134843],"five":[1194,1,0,0,"0da6103a8703"]},"payload":{"lines":[1856,1856],"byte_range":[133706,134840],"five":[1134,0,0,0,"8a3088179f7f"]}},"value_fingerprint":"cb81eae2ef4d"},"aligned":{"case":"C05","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C05.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C05/t","C05/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C05.E05": {"A":{"key":"A/C05/E05","direction":["A/C05/c","A/C05/c_signal"],"auxiliary":["A/C05/input/c_signal"],"input_keys":["A/C05/input/c_signal"],"visited":[["c_signal","A/C05/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1569,1569],"byte_range":[103103,104226],"five":[1123,1,0,0,"c401508dc0b1"]},"payload":{"lines":[1569,1569],"byte_range":[103118,104225],"five":[1107,0,0,0,"3de6ea542bb2"]}},"value_fingerprint":"215bce6227e2"},"B":{"key":"B/C05/E05","direction":["B/C05/c","B/C05/c_signal"],"auxiliary":["B/C05/case_vector/2"],"input_keys":["B/C05/case_vector/2"],"visited":[["c_signal","B/C05/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1857,1857],"byte_range":[134843,136197],"five":[1354,1,0,0,"5f17b9aeeee5"]},"payload":{"lines":[1857,1857],"byte_range":[134900,136194],"five":[1294,0,0,0,"6c52744fef13"]}},"value_fingerprint":"215bce6227e2"},"aligned":{"case":"C05","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C05.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C05/c","C05/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C05.c"}],"result_events":1,"first_cause":null}}
  "C05.E06": {"A":{"key":"A/C05/E06","direction":["A/C05/t_signal","A/C05/t_cur"],"auxiliary":["A/C05/slot","A/views/I/4/rlim_cur"],"input_keys":["A/views/I/4/rlim_cur"],"visited":[["E04","A/C05/t_signal","DEPENDENCY",true],["E01","A/C05/slot","DEPENDENCY",true],["rlim_cur","A/views/I/4/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1570,1570],"byte_range":[104226,105585],"five":[1359,1,0,0,"7746a3c18e7e"]},"payload":{"lines":[1570,1570],"byte_range":[104241,105584],"five":[1343,0,0,0,"3ecfef16fed5"]}},"value_fingerprint":"5d2702cf2050"},"B":{"key":"B/C05/E06","direction":["B/C05/t_signal","B/C05/t_cur"],"auxiliary":["B/C05/slot","B/matrix/I/8"],"input_keys":["B/matrix/I/8"],"visited":[["E04","B/C05/t_signal","DEPENDENCY",true],["E01","B/C05/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/8","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1858,1858],"byte_range":[136197,137810],"five":[1613,1,0,0,"1bbc7651d7e6"]},"payload":{"lines":[1858,1858],"byte_range":[136258,137807],"five":[1549,0,0,0,"e6e861a61318"]}},"value_fingerprint":"5d2702cf2050"},"aligned":{"case":"C05","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"核心转储字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q05","Q21"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/t_signal","C05/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":4,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C05.E07": {"A":{"key":"A/C05/E07","direction":["A/C05/t_signal","A/C05/t_max"],"auxiliary":["A/C05/slot","A/views/I/4/rlim_max"],"input_keys":["A/views/I/4/rlim_max"],"visited":[["E04","A/C05/t_signal","DEPENDENCY",true],["E01","A/C05/slot","DEPENDENCY",true],["rlim_max","A/views/I/4/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1571,1571],"byte_range":[105585,106994],"five":[1409,1,0,0,"e534a8bd944e"]},"payload":{"lines":[1571,1571],"byte_range":[105600,106993],"five":[1393,0,0,0,"378b5fd677ec"]}},"value_fingerprint":"c9464f8da4b5"},"B":{"key":"B/C05/E07","direction":["B/C05/t_signal","B/C05/t_max"],"auxiliary":["B/C05/slot","B/matrix/I/9"],"input_keys":["B/matrix/I/9"],"visited":[["E04","B/C05/t_signal","DEPENDENCY",true],["E01","B/C05/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/9","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1859,1859],"byte_range":[137810,139475],"five":[1665,1,0,0,"bdef5fe98569"]},"payload":{"lines":[1859,1859],"byte_range":[137871,139472],"five":[1601,0,0,0,"3e8e1caf6494"]}},"value_fingerprint":"c9464f8da4b5"},"aligned":{"case":"C05","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"核心转储字节","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q05","Q21","Q18"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/t_signal","C05/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":4,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C05.E08": {"A":{"key":"A/C05/E08","direction":["A/C05/c_signal","A/C05/c_cur"],"auxiliary":["A/C05/slot","A/views/I/4/rlim_cur"],"input_keys":["A/views/I/4/rlim_cur"],"visited":[["E05","A/C05/c_signal","DEPENDENCY",true],["E01","A/C05/slot","DEPENDENCY",true],["rlim_cur","A/views/I/4/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1572,1572],"byte_range":[106994,108383],"five":[1389,1,0,0,"a8d753107247"]},"payload":{"lines":[1572,1572],"byte_range":[107009,108382],"five":[1373,0,0,0,"01f2be08c47b"]}},"value_fingerprint":"9e171aa5bd61"},"B":{"key":"B/C05/E08","direction":["B/C05/c_signal","B/C05/c_cur"],"auxiliary":["B/C05/slot","B/matrix/I/8"],"input_keys":["B/matrix/I/8"],"visited":[["E05","B/C05/c_signal","DEPENDENCY",true],["E01","B/C05/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/8","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1860,1860],"byte_range":[139475,141122],"five":[1647,1,0,0,"198d9a5d675d"]},"payload":{"lines":[1860,1860],"byte_range":[139536,141119],"five":[1583,0,0,0,"dc5015b2cd6c"]}},"value_fingerprint":"9e171aa5bd61"},"aligned":{"case":"C05","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"核心转储字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q05","Q21"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/c_signal","C05/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":4,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C05.E09": {"A":{"key":"A/C05/E09","direction":["A/C05/c_signal","A/C05/c_max"],"auxiliary":["A/C05/slot","A/views/I/4/rlim_max"],"input_keys":["A/views/I/4/rlim_max"],"visited":[["E05","A/C05/c_signal","DEPENDENCY",true],["E01","A/C05/slot","DEPENDENCY",true],["rlim_max","A/views/I/4/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1573,1573],"byte_range":[108383,109830],"five":[1447,1,0,0,"c35fc8bca53a"]},"payload":{"lines":[1573,1573],"byte_range":[108398,109829],"five":[1431,0,0,0,"5c0eb2e9aa45"]}},"value_fingerprint":"c5e53a1ddd4a"},"B":{"key":"B/C05/E09","direction":["B/C05/c_signal","B/C05/c_max"],"auxiliary":["B/C05/slot","B/matrix/I/9"],"input_keys":["B/matrix/I/9"],"visited":[["E05","B/C05/c_signal","DEPENDENCY",true],["E01","B/C05/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/9","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1861,1861],"byte_range":[141122,142829],"five":[1707,1,0,0,"306e47ca3029"]},"payload":{"lines":[1861,1861],"byte_range":[141183,142826],"five":[1643,0,0,0,"673d005a78c7"]}},"value_fingerprint":"c5e53a1ddd4a"},"aligned":{"case":"C05","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"核心转储字节","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q05","Q21","Q18"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/c_signal","C05/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":4,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C05.E10": {"A":{"key":"A/C05/E10","direction":["A/C05/t_signal","A/C05/shared_signal"],"auxiliary":["A/C05/c_signal"],"input_keys":[],"visited":[["E04","A/C05/t_signal","DEPENDENCY",true],["E05","A/C05/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1574,1574],"byte_range":[109830,110862],"five":[1032,1,0,0,"c95629e9d0fe"]},"payload":{"lines":[1574,1574],"byte_range":[109845,110861],"five":[1016,0,0,0,"18f13dadcd9a"]}},"value_fingerprint":"14fef4a24c64"},"B":{"key":"B/C05/E10","direction":["B/C05/t_signal","B/C05/shared_signal"],"auxiliary":["B/C05/c_signal"],"input_keys":[],"visited":[["E04","B/C05/t_signal","DEPENDENCY",true],["E05","B/C05/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1862,1862],"byte_range":[142829,144089],"five":[1260,1,0,0,"93ffdec9b7a7"]},"payload":{"lines":[1862,1862],"byte_range":[142898,144086],"five":[1188,0,0,0,"797808fc2622"]}},"value_fingerprint":"14fef4a24c64"},"aligned":{"case":"C05","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/t_signal","C05/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","I"]}],"result_events":1,"first_cause":null}}
  "C05.E11": {"A":{"key":"A/C05/E11","direction":["A/C05/c_signal","A/C05/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C05/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1575,1575],"byte_range":[110862,112229],"five":[1367,1,0,0,"8ca0aa5fdaf8"]},"payload":{"lines":[1575,1575],"byte_range":[110877,112228],"five":[1351,0,0,0,"e9def41bf5a5"]}},"value_fingerprint":"ce1c7792062d"},"B":{"key":"B/C05/E11","direction":["B/C05/c_signal","B/C05/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C05/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1863,1863],"byte_range":[144089,145715],"five":[1626,1,0,0,"85db75cd0b16"]},"payload":{"lines":[1863,1863],"byte_range":[144157,145712],"five":[1555,0,0,0,"3185befef3cd"]}},"value_fingerprint":"ce1c7792062d"},"aligned":{"case":"C05","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/c_signal","C05/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C05.E12": {"A":{"key":"A/C05/E12","direction":["A/C05/nofile_ulong","A/C05/consumer"],"auxiliary":["A/C05/input/from_uint","A/C05/compare/from_ge_nofile","A/C05/input/flags","A/C05/call/alloc_fd"],"input_keys":["A/C05/input/from_uint","A/C05/compare/from_ge_nofile","A/C05/input/flags","A/C05/call/alloc_fd"],"visited":[["E11","A/C05/nofile_ulong","DEPENDENCY",true],["from_uint","A/C05/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C05/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C05/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C05/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1576,1576],"byte_range":[112229,114220],"five":[1991,1,0,0,"1d319cbcfbe2"]},"payload":{"lines":[1576,1576],"byte_range":[112244,114219],"five":[1975,0,0,0,"4ec6d0405c84"]}},"value_fingerprint":"83da8f8f5adb"},"B":{"key":"B/C05/E12","direction":["B/C05/nofile_ulong","B/C05/consumer"],"auxiliary":["B/C05/case_vector/3","B/C05/predicate/upper_bound","B/C05/case_vector/4","B/C05/call/alloc_fd"],"input_keys":["B/C05/case_vector/3","B/C05/predicate/upper_bound","B/C05/case_vector/4","B/C05/call/alloc_fd"],"visited":[["E11","B/C05/nofile_ulong","DEPENDENCY",true],["from_uint","B/C05/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C05/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C05/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C05/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1864,1864],"byte_range":[145715,148062],"five":[2347,1,0,0,"4817fd988b5b"]},"payload":{"lines":[1864,1864],"byte_range":[145783,148059],"five":[2276,0,0,0,"49ae88b1895b"]}},"value_fingerprint":"83da8f8f5adb"},"aligned":{"case":"C05","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[1023,1024,1],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C05/nofile_ulong","C05/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":1023,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":1024,"end_uint":1024,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[1023,1024,1]}],"result_events":1,"first_cause":null}}
  "C06.E01": {"A":{"key":"A/C06/E01","direction":["A/C06/k","A/C06/slot"],"auxiliary":["A/C06/input/k"],"input_keys":["A/C06/input/k"],"visited":[["k","A/C06/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1577,1577],"byte_range":[114220,115203],"five":[983,1,0,0,"8b262bd300d6"]},"payload":{"lines":[1577,1577],"byte_range":[114235,115202],"five":[967,0,0,0,"c6342a155bbf"]}},"value_fingerprint":"d07c47226f1b"},"B":{"key":"B/C06/E01","direction":["B/C06/k","B/C06/slot"],"auxiliary":["B/C06/case_vector/0"],"input_keys":["B/C06/case_vector/0"],"visited":[["k","B/C06/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1865,1865],"byte_range":[148062,149275],"five":[1213,1,0,0,"e00d81143c77"]},"payload":{"lines":[1865,1865],"byte_range":[148115,149272],"five":[1157,0,0,0,"478c4737850d"]}},"value_fingerprint":"d07c47226f1b"},"aligned":{"case":"C06","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":5,"index_type":"uint","name":"RLIMIT_RSS"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q06","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/k","C06/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C06.E02": {"A":{"key":"A/C06/E02","direction":["A/C06/slot","A/C06/initial_cur"],"auxiliary":["A/views/I/5/rlim_cur"],"input_keys":["A/views/I/5/rlim_cur"],"visited":[["E01","A/C06/slot","DEPENDENCY",true],["initial_cur","A/views/I/5/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1578,1578],"byte_range":[115203,116320],"five":[1117,1,0,0,"4d5adc0fa20f"]},"payload":{"lines":[1578,1578],"byte_range":[115218,116319],"five":[1101,0,0,0,"1994766134ce"]}},"value_fingerprint":"c4ec241eb29c"},"B":{"key":"B/C06/E02","direction":["B/C06/slot","B/C06/initial_cur"],"auxiliary":["B/matrix/I/10"],"input_keys":["B/matrix/I/10"],"visited":[["E01","B/C06/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/10","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1866,1866],"byte_range":[149275,150599],"five":[1324,1,0,0,"68ff47763662"]},"payload":{"lines":[1866,1866],"byte_range":[149338,150596],"five":[1258,0,0,0,"278a64d9fcad"]}},"value_fingerprint":"c4ec241eb29c"},"aligned":{"case":"C06","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"驻留内存容量","infinite_sentinel":true},"proof_slots":{"actual":["Q06","Q21","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/slot","C06/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C06.E03": {"A":{"key":"A/C06/E03","direction":["A/C06/slot","A/C06/initial_max"],"auxiliary":["A/views/I/5/rlim_max"],"input_keys":["A/views/I/5/rlim_max"],"visited":[["E01","A/C06/slot","DEPENDENCY",true],["initial_max","A/views/I/5/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1579,1579],"byte_range":[116320,117437],"five":[1117,1,0,0,"b51df0e12191"]},"payload":{"lines":[1579,1579],"byte_range":[116335,117436],"five":[1101,0,0,0,"4c9db9328ea7"]}},"value_fingerprint":"f6ba1f9c0fd6"},"B":{"key":"B/C06/E03","direction":["B/C06/slot","B/C06/initial_max"],"auxiliary":["B/matrix/I/11"],"input_keys":["B/matrix/I/11"],"visited":[["E01","B/C06/slot","DEPENDENCY",true],["initial_max","B/matrix/I/11","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1867,1867],"byte_range":[150599,151923],"five":[1324,1,0,0,"149718b4de85"]},"payload":{"lines":[1867,1867],"byte_range":[150662,151920],"five":[1258,0,0,0,"08871f3e53c0"]}},"value_fingerprint":"f6ba1f9c0fd6"},"aligned":{"case":"C06","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"驻留内存容量","infinite_sentinel":true},"proof_slots":{"actual":["Q06","Q21","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/slot","C06/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C06.E04": {"A":{"key":"A/C06/E04","direction":["A/C06/t","A/C06/t_signal"],"auxiliary":["A/C06/input/t_signal"],"input_keys":["A/C06/input/t_signal"],"visited":[["t_signal","A/C06/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1580,1580],"byte_range":[117437,118422],"five":[985,1,0,0,"579e8f8f708e"]},"payload":{"lines":[1580,1580],"byte_range":[117452,118421],"five":[969,0,0,0,"25a276669e72"]}},"value_fingerprint":"a86e9372d182"},"B":{"key":"B/C06/E04","direction":["B/C06/t","B/C06/t_signal"],"auxiliary":["B/C06/case_vector/1"],"input_keys":["B/C06/case_vector/1"],"visited":[["t_signal","B/C06/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1868,1868],"byte_range":[151923,153117],"five":[1194,1,0,0,"9be3f5f0e449"]},"payload":{"lines":[1868,1868],"byte_range":[151980,153114],"five":[1134,0,0,0,"c649414de20b"]}},"value_fingerprint":"a86e9372d182"},"aligned":{"case":"C06","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C06.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C06/t","C06/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C06.E05": {"A":{"key":"A/C06/E05","direction":["A/C06/c","A/C06/c_signal"],"auxiliary":["A/C06/input/c_signal"],"input_keys":["A/C06/input/c_signal"],"visited":[["c_signal","A/C06/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1581,1581],"byte_range":[118422,119545],"five":[1123,1,0,0,"9b4f162deb86"]},"payload":{"lines":[1581,1581],"byte_range":[118437,119544],"five":[1107,0,0,0,"7340cb5408b2"]}},"value_fingerprint":"e6ee41ae913d"},"B":{"key":"B/C06/E05","direction":["B/C06/c","B/C06/c_signal"],"auxiliary":["B/C06/case_vector/2"],"input_keys":["B/C06/case_vector/2"],"visited":[["c_signal","B/C06/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1869,1869],"byte_range":[153117,154471],"five":[1354,1,0,0,"52a73aa8f169"]},"payload":{"lines":[1869,1869],"byte_range":[153174,154468],"five":[1294,0,0,0,"5b872a2b83b0"]}},"value_fingerprint":"e6ee41ae913d"},"aligned":{"case":"C06","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C06.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C06/c","C06/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C06.c"}],"result_events":1,"first_cause":null}}
  "C06.E06": {"A":{"key":"A/C06/E06","direction":["A/C06/t_signal","A/C06/t_cur"],"auxiliary":["A/C06/slot","A/views/V/5/rlim_cur"],"input_keys":["A/views/V/5/rlim_cur"],"visited":[["E04","A/C06/t_signal","DEPENDENCY",true],["E01","A/C06/slot","DEPENDENCY",true],["rlim_cur","A/views/V/5/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1582,1582],"byte_range":[119545,120894],"five":[1349,1,0,0,"70b1616527f1"]},"payload":{"lines":[1582,1582],"byte_range":[119560,120893],"five":[1333,0,0,0,"7ce11a75b520"]}},"value_fingerprint":"5c87aff5d363"},"B":{"key":"B/C06/E06","direction":["B/C06/t_signal","B/C06/t_cur"],"auxiliary":["B/C06/slot","B/matrix/V/10"],"input_keys":["B/matrix/V/10"],"visited":[["E04","B/C06/t_signal","DEPENDENCY",true],["E01","B/C06/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/10","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1870,1870],"byte_range":[154471,156074],"five":[1603,1,0,0,"829fbe01a3ea"]},"payload":{"lines":[1870,1870],"byte_range":[154532,156071],"five":[1539,0,0,0,"17b1250c7ca5"]}},"value_fingerprint":"5c87aff5d363"},"aligned":{"case":"C06","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":42,"unit":"驻留内存容量","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/t_signal","C06/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":5,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C06.E07": {"A":{"key":"A/C06/E07","direction":["A/C06/t_signal","A/C06/t_max"],"auxiliary":["A/C06/slot","A/views/V/5/rlim_max"],"input_keys":["A/views/V/5/rlim_max"],"visited":[["E04","A/C06/t_signal","DEPENDENCY",true],["E01","A/C06/slot","DEPENDENCY",true],["rlim_max","A/views/V/5/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1583,1583],"byte_range":[120894,122251],"five":[1357,1,0,0,"9ed92667e40a"]},"payload":{"lines":[1583,1583],"byte_range":[120909,122250],"five":[1341,0,0,0,"19029a313f39"]}},"value_fingerprint":"18e56fe8f9fd"},"B":{"key":"B/C06/E07","direction":["B/C06/t_signal","B/C06/t_max"],"auxiliary":["B/C06/slot","B/matrix/V/11"],"input_keys":["B/matrix/V/11"],"visited":[["E04","B/C06/t_signal","DEPENDENCY",true],["E01","B/C06/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/11","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1871,1871],"byte_range":[156074,157685],"five":[1611,1,0,0,"959f1fb5d43a"]},"payload":{"lines":[1871,1871],"byte_range":[156135,157682],"five":[1547,0,0,0,"bb7f3e146922"]}},"value_fingerprint":"18e56fe8f9fd"},"aligned":{"case":"C06","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":84,"unit":"驻留内存容量","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/t_signal","C06/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":5,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C06.E08": {"A":{"key":"A/C06/E08","direction":["A/C06/c_signal","A/C06/c_cur"],"auxiliary":["A/C06/slot","A/views/I/5/rlim_cur"],"input_keys":["A/views/I/5/rlim_cur"],"visited":[["E05","A/C06/c_signal","DEPENDENCY",true],["E01","A/C06/slot","DEPENDENCY",true],["rlim_cur","A/views/I/5/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1584,1584],"byte_range":[122251,123682],"five":[1431,1,0,0,"1ccfd8130239"]},"payload":{"lines":[1584,1584],"byte_range":[122266,123681],"five":[1415,0,0,0,"6d26ddf49bff"]}},"value_fingerprint":"0e864ba75f42"},"B":{"key":"B/C06/E08","direction":["B/C06/c_signal","B/C06/c_cur"],"auxiliary":["B/C06/slot","B/matrix/I/10"],"input_keys":["B/matrix/I/10"],"visited":[["E05","B/C06/c_signal","DEPENDENCY",true],["E01","B/C06/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/10","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1872,1872],"byte_range":[157685,159380],"five":[1695,1,0,0,"6ed150674334"]},"payload":{"lines":[1872,1872],"byte_range":[157746,159377],"five":[1631,0,0,0,"fb6e90813404"]}},"value_fingerprint":"0e864ba75f42"},"aligned":{"case":"C06","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"驻留内存容量","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q06","Q21","Q18"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/c_signal","C06/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":5,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C06.E09": {"A":{"key":"A/C06/E09","direction":["A/C06/c_signal","A/C06/c_max"],"auxiliary":["A/C06/slot","A/views/I/5/rlim_max"],"input_keys":["A/views/I/5/rlim_max"],"visited":[["E05","A/C06/c_signal","DEPENDENCY",true],["E01","A/C06/slot","DEPENDENCY",true],["rlim_max","A/views/I/5/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1585,1585],"byte_range":[123682,125129],"five":[1447,1,0,0,"e95310d75fcf"]},"payload":{"lines":[1585,1585],"byte_range":[123697,125128],"five":[1431,0,0,0,"66982c68f1fc"]}},"value_fingerprint":"5848d6605812"},"B":{"key":"B/C06/E09","direction":["B/C06/c_signal","B/C06/c_max"],"auxiliary":["B/C06/slot","B/matrix/I/11"],"input_keys":["B/matrix/I/11"],"visited":[["E05","B/C06/c_signal","DEPENDENCY",true],["E01","B/C06/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/11","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1873,1873],"byte_range":[159380,161091],"five":[1711,1,0,0,"56b4f40ee7bc"]},"payload":{"lines":[1873,1873],"byte_range":[159441,161088],"five":[1647,0,0,0,"33ca4287e7d0"]}},"value_fingerprint":"5848d6605812"},"aligned":{"case":"C06","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"驻留内存容量","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q06","Q21","Q18"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/c_signal","C06/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":5,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C06.E10": {"A":{"key":"A/C06/E10","direction":["A/C06/t_signal","A/C06/shared_signal"],"auxiliary":["A/C06/c_signal"],"input_keys":[],"visited":[["E04","A/C06/t_signal","DEPENDENCY",true],["E05","A/C06/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1586,1586],"byte_range":[125129,126163],"five":[1034,1,0,0,"a54286538250"]},"payload":{"lines":[1586,1586],"byte_range":[125144,126162],"five":[1018,0,0,0,"525bf86a3b45"]}},"value_fingerprint":"e11414605391"},"B":{"key":"B/C06/E10","direction":["B/C06/t_signal","B/C06/shared_signal"],"auxiliary":["B/C06/c_signal"],"input_keys":[],"visited":[["E04","B/C06/t_signal","DEPENDENCY",true],["E05","B/C06/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1874,1874],"byte_range":[161091,162353],"five":[1262,1,0,0,"834feeaf4167"]},"payload":{"lines":[1874,1874],"byte_range":[161160,162350],"five":[1190,0,0,0,"19cfea990c0e"]}},"value_fingerprint":"e11414605391"},"aligned":{"case":"C06","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/t_signal","C06/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","I"]}],"result_events":1,"first_cause":null}}
  "C06.E11": {"A":{"key":"A/C06/E11","direction":["A/C06/c_signal","A/C06/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C06/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1587,1587],"byte_range":[126163,127530],"five":[1367,1,0,0,"f6e7daa3b173"]},"payload":{"lines":[1587,1587],"byte_range":[126178,127529],"five":[1351,0,0,0,"491453b3b36b"]}},"value_fingerprint":"ab8ba90ce492"},"B":{"key":"B/C06/E11","direction":["B/C06/c_signal","B/C06/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C06/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1875,1875],"byte_range":[162353,163979],"five":[1626,1,0,0,"36d6e13fbc28"]},"payload":{"lines":[1875,1875],"byte_range":[162421,163976],"five":[1555,0,0,0,"db7971d01d1c"]}},"value_fingerprint":"ab8ba90ce492"},"aligned":{"case":"C06","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/c_signal","C06/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C06.E12": {"A":{"key":"A/C06/E12","direction":["A/C06/nofile_ulong","A/C06/consumer"],"auxiliary":["A/C06/input/from_uint","A/C06/compare/from_ge_nofile"],"input_keys":["A/C06/input/from_uint","A/C06/compare/from_ge_nofile"],"visited":[["E11","A/C06/nofile_ulong","DEPENDENCY",true],["from_uint","A/C06/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C06/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1588,1588],"byte_range":[127530,129032],"five":[1502,1,0,0,"7f74f64933c8"]},"payload":{"lines":[1588,1588],"byte_range":[127545,129031],"five":[1486,0,0,0,"9e75dd38a47b"]}},"value_fingerprint":"d23c19c4dbf7"},"B":{"key":"B/C06/E12","direction":["B/C06/nofile_ulong","B/C06/consumer"],"auxiliary":["B/C06/case_vector/3","B/C06/predicate/upper_bound"],"input_keys":["B/C06/case_vector/3","B/C06/predicate/upper_bound"],"visited":[["E11","B/C06/nofile_ulong","DEPENDENCY",true],["from_uint","B/C06/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C06/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1876,1876],"byte_range":[163979,165765],"five":[1786,1,0,0,"74cf2bd6dafa"]},"payload":{"lines":[1876,1876],"byte_range":[164047,165762],"five":[1715,0,0,0,"35ac4c38ceb7"]}},"value_fingerprint":"d23c19c4dbf7"},"aligned":{"case":"C06","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C06/nofile_ulong","C06/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":1025,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C07.E01": {"A":{"key":"A/C07/E01","direction":["A/C07/k","A/C07/slot"],"auxiliary":["A/C07/input/k"],"input_keys":["A/C07/input/k"],"visited":[["k","A/C07/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1589,1589],"byte_range":[129032,130019],"five":[987,1,0,0,"1fded169ba71"]},"payload":{"lines":[1589,1589],"byte_range":[129047,130018],"five":[971,0,0,0,"081c199a349e"]}},"value_fingerprint":"76588f2c1852"},"B":{"key":"B/C07/E01","direction":["B/C07/k","B/C07/slot"],"auxiliary":["B/C07/case_vector/0"],"input_keys":["B/C07/case_vector/0"],"visited":[["k","B/C07/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1877,1877],"byte_range":[165765,166982],"five":[1217,1,0,0,"c40f98547524"]},"payload":{"lines":[1877,1877],"byte_range":[165818,166979],"five":[1161,0,0,0,"381713068204"]}},"value_fingerprint":"76588f2c1852"},"aligned":{"case":"C07","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":6,"index_type":"uint","name":"RLIMIT_NPROC"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q07","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/k","C07/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C07.E02": {"A":{"key":"A/C07/E02","direction":["A/C07/slot","A/C07/initial_cur"],"auxiliary":["A/views/I/6/rlim_cur"],"input_keys":["A/views/I/6/rlim_cur"],"visited":[["E01","A/C07/slot","DEPENDENCY",true],["initial_cur","A/views/I/6/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1590,1590],"byte_range":[130019,131076],"five":[1057,1,0,0,"d02b7bc582b3"]},"payload":{"lines":[1590,1590],"byte_range":[130034,131075],"five":[1041,0,0,0,"fc6825e23d0e"]}},"value_fingerprint":"f70152815b5b"},"B":{"key":"B/C07/E02","direction":["B/C07/slot","B/C07/initial_cur"],"auxiliary":["B/matrix/I/12"],"input_keys":["B/matrix/I/12"],"visited":[["E01","B/C07/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/12","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1878,1878],"byte_range":[166982,168244],"five":[1262,1,0,0,"f5147d615243"]},"payload":{"lines":[1878,1878],"byte_range":[167045,168241],"five":[1196,0,0,0,"9a296c3cc08d"]}},"value_fingerprint":"f70152815b5b"},"aligned":{"case":"C07","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"进程数","infinite_sentinel":false},"proof_slots":{"actual":["Q07","Q21","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/slot","C07/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C07.E03": {"A":{"key":"A/C07/E03","direction":["A/C07/slot","A/C07/initial_max"],"auxiliary":["A/views/I/6/rlim_max"],"input_keys":["A/views/I/6/rlim_max"],"visited":[["E01","A/C07/slot","DEPENDENCY",true],["initial_max","A/views/I/6/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1591,1591],"byte_range":[131076,132133],"five":[1057,1,0,0,"77c41a9c0e14"]},"payload":{"lines":[1591,1591],"byte_range":[131091,132132],"five":[1041,0,0,0,"328e68291b6d"]}},"value_fingerprint":"9a36fc6b3f1e"},"B":{"key":"B/C07/E03","direction":["B/C07/slot","B/C07/initial_max"],"auxiliary":["B/matrix/I/13"],"input_keys":["B/matrix/I/13"],"visited":[["E01","B/C07/slot","DEPENDENCY",true],["initial_max","B/matrix/I/13","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1879,1879],"byte_range":[168244,169506],"five":[1262,1,0,0,"ea2881fa2dd1"]},"payload":{"lines":[1879,1879],"byte_range":[168307,169503],"five":[1196,0,0,0,"88ef788ee51d"]}},"value_fingerprint":"9a36fc6b3f1e"},"aligned":{"case":"C07","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"进程数","infinite_sentinel":false},"proof_slots":{"actual":["Q07","Q21","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/slot","C07/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C07.E04": {"A":{"key":"A/C07/E04","direction":["A/C07/t","A/C07/t_signal"],"auxiliary":["A/C07/input/t_signal"],"input_keys":["A/C07/input/t_signal"],"visited":[["t_signal","A/C07/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1592,1592],"byte_range":[132133,133118],"five":[985,1,0,0,"dee686d80929"]},"payload":{"lines":[1592,1592],"byte_range":[132148,133117],"five":[969,0,0,0,"1f50c1504fed"]}},"value_fingerprint":"c42c186ee8d4"},"B":{"key":"B/C07/E04","direction":["B/C07/t","B/C07/t_signal"],"auxiliary":["B/C07/case_vector/1"],"input_keys":["B/C07/case_vector/1"],"visited":[["t_signal","B/C07/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1880,1880],"byte_range":[169506,170700],"five":[1194,1,0,0,"1d99df3bd938"]},"payload":{"lines":[1880,1880],"byte_range":[169563,170697],"five":[1134,0,0,0,"9bacbc194bcc"]}},"value_fingerprint":"c42c186ee8d4"},"aligned":{"case":"C07","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C07.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C07/t","C07/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C07.E05": {"A":{"key":"A/C07/E05","direction":["A/C07/c","A/C07/c_signal"],"auxiliary":["A/C07/input/c_signal"],"input_keys":["A/C07/input/c_signal"],"visited":[["c_signal","A/C07/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1593,1593],"byte_range":[133118,134241],"five":[1123,1,0,0,"2347811ab47e"]},"payload":{"lines":[1593,1593],"byte_range":[133133,134240],"five":[1107,0,0,0,"ba0c77ca8939"]}},"value_fingerprint":"adf210bc8a2a"},"B":{"key":"B/C07/E05","direction":["B/C07/c","B/C07/c_signal"],"auxiliary":["B/C07/case_vector/2"],"input_keys":["B/C07/case_vector/2"],"visited":[["c_signal","B/C07/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1881,1881],"byte_range":[170700,172054],"five":[1354,1,0,0,"9d7072312971"]},"payload":{"lines":[1881,1881],"byte_range":[170757,172051],"five":[1294,0,0,0,"a11d99848714"]}},"value_fingerprint":"adf210bc8a2a"},"aligned":{"case":"C07","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C07.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C07/c","C07/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C07.c"}],"result_events":1,"first_cause":null}}
  "C07.E06": {"A":{"key":"A/C07/E06","direction":["A/C07/t_signal","A/C07/t_cur"],"auxiliary":["A/C07/slot","A/views/I/6/rlim_cur"],"input_keys":["A/views/I/6/rlim_cur"],"visited":[["E04","A/C07/t_signal","DEPENDENCY",true],["E01","A/C07/slot","DEPENDENCY",true],["rlim_cur","A/views/I/6/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1594,1594],"byte_range":[134241,135582],"five":[1341,1,0,0,"326cfe938d69"]},"payload":{"lines":[1594,1594],"byte_range":[134256,135581],"five":[1325,0,0,0,"f0b8398ae5c9"]}},"value_fingerprint":"753bc24bb4ae"},"B":{"key":"B/C07/E06","direction":["B/C07/t_signal","B/C07/t_cur"],"auxiliary":["B/C07/slot","B/matrix/I/12"],"input_keys":["B/matrix/I/12"],"visited":[["E04","B/C07/t_signal","DEPENDENCY",true],["E01","B/C07/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/12","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1882,1882],"byte_range":[172054,173653],"five":[1599,1,0,0,"0b9a80c0a5d7"]},"payload":{"lines":[1882,1882],"byte_range":[172115,173650],"five":[1535,0,0,0,"0f431d76d7ff"]}},"value_fingerprint":"753bc24bb4ae"},"aligned":{"case":"C07","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"进程数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q07","Q21"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/t_signal","C07/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":6,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C07.E07": {"A":{"key":"A/C07/E07","direction":["A/C07/t_signal","A/C07/t_max"],"auxiliary":["A/C07/slot","A/views/I/6/rlim_max"],"input_keys":["A/views/I/6/rlim_max"],"visited":[["E04","A/C07/t_signal","DEPENDENCY",true],["E01","A/C07/slot","DEPENDENCY",true],["rlim_max","A/views/I/6/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1595,1595],"byte_range":[135582,136931],"five":[1349,1,0,0,"33d9f842298b"]},"payload":{"lines":[1595,1595],"byte_range":[135597,136930],"five":[1333,0,0,0,"7e4441cfe182"]}},"value_fingerprint":"b223254c3c8c"},"B":{"key":"B/C07/E07","direction":["B/C07/t_signal","B/C07/t_max"],"auxiliary":["B/C07/slot","B/matrix/I/13"],"input_keys":["B/matrix/I/13"],"visited":[["E04","B/C07/t_signal","DEPENDENCY",true],["E01","B/C07/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/13","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1883,1883],"byte_range":[173653,175260],"five":[1607,1,0,0,"d49febcb9f87"]},"payload":{"lines":[1883,1883],"byte_range":[173714,175257],"five":[1543,0,0,0,"5256ff14f002"]}},"value_fingerprint":"b223254c3c8c"},"aligned":{"case":"C07","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"进程数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q07","Q21"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/t_signal","C07/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":6,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C07.E08": {"A":{"key":"A/C07/E08","direction":["A/C07/c_signal","A/C07/c_cur"],"auxiliary":["A/C07/slot","A/views/V/6/rlim_cur"],"input_keys":["A/views/V/6/rlim_cur"],"visited":[["E05","A/C07/c_signal","DEPENDENCY",true],["E01","A/C07/slot","DEPENDENCY",true],["rlim_cur","A/views/V/6/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1596,1596],"byte_range":[136931,138292],"five":[1361,1,0,0,"6dd33fcff902"]},"payload":{"lines":[1596,1596],"byte_range":[136946,138291],"five":[1345,0,0,0,"3d11ce5ec208"]}},"value_fingerprint":"9c1ac44b3b31"},"B":{"key":"B/C07/E08","direction":["B/C07/c_signal","B/C07/c_cur"],"auxiliary":["B/C07/slot","B/matrix/V/12"],"input_keys":["B/matrix/V/12"],"visited":[["E05","B/C07/c_signal","DEPENDENCY",true],["E01","B/C07/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/12","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1884,1884],"byte_range":[175260,176879],"five":[1619,1,0,0,"39e85d939c74"]},"payload":{"lines":[1884,1884],"byte_range":[175321,176876],"five":[1555,0,0,0,"29795153b03e"]}},"value_fingerprint":"9c1ac44b3b31"},"aligned":{"case":"C07","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":44,"unit":"进程数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/c_signal","C07/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":6,"signal":"V","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C07.E09": {"A":{"key":"A/C07/E09","direction":["A/C07/c_signal","A/C07/c_max"],"auxiliary":["A/C07/slot","A/views/V/6/rlim_max"],"input_keys":["A/views/V/6/rlim_max"],"visited":[["E05","A/C07/c_signal","DEPENDENCY",true],["E01","A/C07/slot","DEPENDENCY",true],["rlim_max","A/views/V/6/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1597,1597],"byte_range":[138292,139669],"five":[1377,1,0,0,"fdea8896da60"]},"payload":{"lines":[1597,1597],"byte_range":[138307,139668],"five":[1361,0,0,0,"40f4050b94f5"]}},"value_fingerprint":"6e1aaa626f4a"},"B":{"key":"B/C07/E09","direction":["B/C07/c_signal","B/C07/c_max"],"auxiliary":["B/C07/slot","B/matrix/V/13"],"input_keys":["B/matrix/V/13"],"visited":[["E05","B/C07/c_signal","DEPENDENCY",true],["E01","B/C07/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/13","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1885,1885],"byte_range":[176879,178514],"five":[1635,1,0,0,"92abce1683f7"]},"payload":{"lines":[1885,1885],"byte_range":[176940,178511],"five":[1571,0,0,0,"5fa018d74222"]}},"value_fingerprint":"6e1aaa626f4a"},"aligned":{"case":"C07","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":88,"unit":"进程数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/c_signal","C07/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":6,"signal":"V","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C07.E10": {"A":{"key":"A/C07/E10","direction":["A/C07/t_signal","A/C07/shared_signal"],"auxiliary":["A/C07/c_signal"],"input_keys":[],"visited":[["E04","A/C07/t_signal","DEPENDENCY",true],["E05","A/C07/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1598,1598],"byte_range":[139669,140703],"five":[1034,1,0,0,"0557b2f91e0e"]},"payload":{"lines":[1598,1598],"byte_range":[139684,140702],"five":[1018,0,0,0,"19c4b9212bd9"]}},"value_fingerprint":"644bc2823697"},"B":{"key":"B/C07/E10","direction":["B/C07/t_signal","B/C07/shared_signal"],"auxiliary":["B/C07/c_signal"],"input_keys":[],"visited":[["E04","B/C07/t_signal","DEPENDENCY",true],["E05","B/C07/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1886,1886],"byte_range":[178514,179776],"five":[1262,1,0,0,"204238897f6c"]},"payload":{"lines":[1886,1886],"byte_range":[178583,179773],"five":[1190,0,0,0,"b985b97f39b4"]}},"value_fingerprint":"644bc2823697"},"aligned":{"case":"C07","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/t_signal","C07/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","V"]}],"result_events":1,"first_cause":null}}
  "C07.E11": {"A":{"key":"A/C07/E11","direction":["A/C07/c_signal","A/C07/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C07/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1599,1599],"byte_range":[140703,142048],"five":[1345,1,0,0,"096c432d74c0"]},"payload":{"lines":[1599,1599],"byte_range":[140718,142047],"five":[1329,0,0,0,"34eb60cddfeb"]}},"value_fingerprint":"bec46115979c"},"B":{"key":"B/C07/E11","direction":["B/C07/c_signal","B/C07/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C07/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1887,1887],"byte_range":[179776,181374],"five":[1598,1,0,0,"cc1985178b08"]},"payload":{"lines":[1887,1887],"byte_range":[179844,181371],"five":[1527,0,0,0,"cbcfa87d0a54"]}},"value_fingerprint":"bec46115979c"},"aligned":{"case":"C07","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/c_signal","C07/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C07.E12": {"A":{"key":"A/C07/E12","direction":["A/C07/nofile_ulong","A/C07/consumer"],"auxiliary":["A/C07/input/from_uint","A/C07/compare/from_ge_nofile"],"input_keys":["A/C07/input/from_uint","A/C07/compare/from_ge_nofile"],"visited":[["E11","A/C07/nofile_ulong","DEPENDENCY",true],["from_uint","A/C07/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C07/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1600,1600],"byte_range":[142048,143546],"five":[1498,1,0,0,"29fd4aca2df8"]},"payload":{"lines":[1600,1600],"byte_range":[142063,143545],"five":[1482,0,0,0,"82015c763339"]}},"value_fingerprint":"78c0d106ddde"},"B":{"key":"B/C07/E12","direction":["B/C07/nofile_ulong","B/C07/consumer"],"auxiliary":["B/C07/case_vector/3","B/C07/predicate/upper_bound"],"input_keys":["B/C07/case_vector/3","B/C07/predicate/upper_bound"],"visited":[["E11","B/C07/nofile_ulong","DEPENDENCY",true],["from_uint","B/C07/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C07/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1888,1888],"byte_range":[181374,183156],"five":[1782,1,0,0,"dcaf9ca69af9"]},"payload":{"lines":[1888,1888],"byte_range":[181442,183153],"five":[1711,0,0,0,"3c57565b002e"]}},"value_fingerprint":"78c0d106ddde"},"aligned":{"case":"C07","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C07/nofile_ulong","C07/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":64,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C08.E01": {"A":{"key":"A/C08/E01","direction":["A/C08/k","A/C08/slot"],"auxiliary":["A/C08/input/k"],"input_keys":["A/C08/input/k"],"visited":[["k","A/C08/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1601,1601],"byte_range":[143546,144535],"five":[989,1,0,0,"67238844a838"]},"payload":{"lines":[1601,1601],"byte_range":[143561,144534],"five":[973,0,0,0,"7c51b30530d1"]}},"value_fingerprint":"c87d45bb1c2a"},"B":{"key":"B/C08/E01","direction":["B/C08/k","B/C08/slot"],"auxiliary":["B/C08/case_vector/0"],"input_keys":["B/C08/case_vector/0"],"visited":[["k","B/C08/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1889,1889],"byte_range":[183156,184375],"five":[1219,1,0,0,"89683ea4eda9"]},"payload":{"lines":[1889,1889],"byte_range":[183209,184372],"five":[1163,0,0,0,"97e2d09f5ec2"]}},"value_fingerprint":"c87d45bb1c2a"},"aligned":{"case":"C08","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":7,"index_type":"uint","name":"RLIMIT_NOFILE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/k","C08/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C08.E02": {"A":{"key":"A/C08/E02","direction":["A/C08/slot","A/C08/initial_cur"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E01","A/C08/slot","DEPENDENCY",true],["initial_cur","A/views/I/7/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1602,1602],"byte_range":[144535,145616],"five":[1081,1,0,0,"a935288f8d99"]},"payload":{"lines":[1602,1602],"byte_range":[144550,145615],"five":[1065,0,0,0,"76d3f63ef418"]}},"value_fingerprint":"4113f2bb1e60"},"B":{"key":"B/C08/E02","direction":["B/C08/slot","B/C08/initial_cur"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E01","B/C08/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/14","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1890,1890],"byte_range":[184375,185663],"five":[1288,1,0,0,"e2fd9c7a2e1a"]},"payload":{"lines":[1890,1890],"byte_range":[184438,185660],"five":[1222,0,0,0,"e89fa096af5d"]}},"value_fingerprint":"4113f2bb1e60"},"aligned":{"case":"C08","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q26"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/slot","C08/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C08.E03": {"A":{"key":"A/C08/E03","direction":["A/C08/slot","A/C08/initial_max"],"auxiliary":["A/views/I/7/rlim_max"],"input_keys":["A/views/I/7/rlim_max"],"visited":[["E01","A/C08/slot","DEPENDENCY",true],["initial_max","A/views/I/7/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1603,1603],"byte_range":[145616,146697],"five":[1081,1,0,0,"c586c059cf5b"]},"payload":{"lines":[1603,1603],"byte_range":[145631,146696],"five":[1065,0,0,0,"fea3e23ffca1"]}},"value_fingerprint":"9b5cd7c95e42"},"B":{"key":"B/C08/E03","direction":["B/C08/slot","B/C08/initial_max"],"auxiliary":["B/matrix/I/15"],"input_keys":["B/matrix/I/15"],"visited":[["E01","B/C08/slot","DEPENDENCY",true],["initial_max","B/matrix/I/15","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1891,1891],"byte_range":[185663,186951],"five":[1288,1,0,0,"6487761e9f46"]},"payload":{"lines":[1891,1891],"byte_range":[185726,186948],"five":[1222,0,0,0,"4e4b5c15efe2"]}},"value_fingerprint":"9b5cd7c95e42"},"aligned":{"case":"C08","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4096,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q27"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/slot","C08/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C08.E04": {"A":{"key":"A/C08/E04","direction":["A/C08/t","A/C08/t_signal"],"auxiliary":["A/C08/input/t_signal"],"input_keys":["A/C08/input/t_signal"],"visited":[["t_signal","A/C08/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1604,1604],"byte_range":[146697,147682],"five":[985,1,0,0,"8052e8574f41"]},"payload":{"lines":[1604,1604],"byte_range":[146712,147681],"five":[969,0,0,0,"309ddaf3754e"]}},"value_fingerprint":"53476105fd27"},"B":{"key":"B/C08/E04","direction":["B/C08/t","B/C08/t_signal"],"auxiliary":["B/C08/case_vector/1"],"input_keys":["B/C08/case_vector/1"],"visited":[["t_signal","B/C08/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1892,1892],"byte_range":[186951,188145],"five":[1194,1,0,0,"b563260a6268"]},"payload":{"lines":[1892,1892],"byte_range":[187008,188142],"five":[1134,0,0,0,"2f4f37242ef5"]}},"value_fingerprint":"53476105fd27"},"aligned":{"case":"C08","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C08.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C08/t","C08/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C08.E05": {"A":{"key":"A/C08/E05","direction":["A/C08/c","A/C08/c_signal"],"auxiliary":["A/C08/input/c_signal"],"input_keys":["A/C08/input/c_signal"],"visited":[["c_signal","A/C08/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1605,1605],"byte_range":[147682,148805],"five":[1123,1,0,0,"596f0ad59de9"]},"payload":{"lines":[1605,1605],"byte_range":[147697,148804],"five":[1107,0,0,0,"6b99ad8bb39e"]}},"value_fingerprint":"9343db34a07a"},"B":{"key":"B/C08/E05","direction":["B/C08/c","B/C08/c_signal"],"auxiliary":["B/C08/case_vector/2"],"input_keys":["B/C08/case_vector/2"],"visited":[["c_signal","B/C08/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1893,1893],"byte_range":[188145,189499],"five":[1354,1,0,0,"30df40486048"]},"payload":{"lines":[1893,1893],"byte_range":[188202,189496],"five":[1294,0,0,0,"93cf9c0dae78"]}},"value_fingerprint":"9343db34a07a"},"aligned":{"case":"C08","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C08.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C08/c","C08/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C08.c"}],"result_events":1,"first_cause":null}}
  "C08.E06": {"A":{"key":"A/C08/E06","direction":["A/C08/t_signal","A/C08/t_cur"],"auxiliary":["A/C08/slot","A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E04","A/C08/t_signal","DEPENDENCY",true],["E01","A/C08/slot","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1606,1606],"byte_range":[148805,150148],"five":[1343,1,0,0,"e36a01475787"]},"payload":{"lines":[1606,1606],"byte_range":[148820,150147],"five":[1327,0,0,0,"ef6eb9e1a068"]}},"value_fingerprint":"4f0bc9a0b1e9"},"B":{"key":"B/C08/E06","direction":["B/C08/t_signal","B/C08/t_cur"],"auxiliary":["B/C08/slot","B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E04","B/C08/t_signal","DEPENDENCY",true],["E01","B/C08/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1894,1894],"byte_range":[189499,191096],"five":[1597,1,0,0,"293d6fd8e0c7"]},"payload":{"lines":[1894,1894],"byte_range":[189560,191093],"five":[1533,0,0,0,"15f2313651c5"]}},"value_fingerprint":"4f0bc9a0b1e9"},"aligned":{"case":"C08","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/t_signal","C08/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C08.E07": {"A":{"key":"A/C08/E07","direction":["A/C08/t_signal","A/C08/t_max"],"auxiliary":["A/C08/slot","A/views/V/7/rlim_max"],"input_keys":["A/views/V/7/rlim_max"],"visited":[["E04","A/C08/t_signal","DEPENDENCY",true],["E01","A/C08/slot","DEPENDENCY",true],["rlim_max","A/views/V/7/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1607,1607],"byte_range":[150148,151501],"five":[1353,1,0,0,"d47ba9d59802"]},"payload":{"lines":[1607,1607],"byte_range":[150163,151500],"five":[1337,0,0,0,"678fa50249a1"]}},"value_fingerprint":"5bfef5331a39"},"B":{"key":"B/C08/E07","direction":["B/C08/t_signal","B/C08/t_max"],"auxiliary":["B/C08/slot","B/matrix/V/15"],"input_keys":["B/matrix/V/15"],"visited":[["E04","B/C08/t_signal","DEPENDENCY",true],["E01","B/C08/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/15","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1895,1895],"byte_range":[191096,192703],"five":[1607,1,0,0,"d0fca14c3391"]},"payload":{"lines":[1895,1895],"byte_range":[191157,192700],"five":[1543,0,0,0,"f9c01ade4f37"]}},"value_fingerprint":"5bfef5331a39"},"aligned":{"case":"C08","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":512,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/t_signal","C08/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C08.E08": {"A":{"key":"A/C08/E08","direction":["A/C08/c_signal","A/C08/c_cur"],"auxiliary":["A/C08/slot","A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C08/c_signal","DEPENDENCY",true],["E01","A/C08/slot","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1608,1608],"byte_range":[151501,152874],"five":[1373,1,0,0,"08e90b5697d6"]},"payload":{"lines":[1608,1608],"byte_range":[151516,152873],"five":[1357,0,0,0,"ebfb7585a581"]}},"value_fingerprint":"724db14261ae"},"B":{"key":"B/C08/E08","direction":["B/C08/c_signal","B/C08/c_cur"],"auxiliary":["B/C08/slot","B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C08/c_signal","DEPENDENCY",true],["E01","B/C08/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1896,1896],"byte_range":[192703,194334],"five":[1631,1,0,0,"3f8d6952c424"]},"payload":{"lines":[1896,1896],"byte_range":[192764,194331],"five":[1567,0,0,0,"4134353a2202"]}},"value_fingerprint":"724db14261ae"},"aligned":{"case":"C08","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/c_signal","C08/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C08.E09": {"A":{"key":"A/C08/E09","direction":["A/C08/c_signal","A/C08/c_max"],"auxiliary":["A/C08/slot","A/views/V/7/rlim_max"],"input_keys":["A/views/V/7/rlim_max"],"visited":[["E05","A/C08/c_signal","DEPENDENCY",true],["E01","A/C08/slot","DEPENDENCY",true],["rlim_max","A/views/V/7/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1609,1609],"byte_range":[152874,154265],"five":[1391,1,0,0,"14d57f9666be"]},"payload":{"lines":[1609,1609],"byte_range":[152889,154264],"five":[1375,0,0,0,"f43d0eb6fede"]}},"value_fingerprint":"e5528b527196"},"B":{"key":"B/C08/E09","direction":["B/C08/c_signal","B/C08/c_max"],"auxiliary":["B/C08/slot","B/matrix/V/15"],"input_keys":["B/matrix/V/15"],"visited":[["E05","B/C08/c_signal","DEPENDENCY",true],["E01","B/C08/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/15","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1897,1897],"byte_range":[194334,195983],"five":[1649,1,0,0,"3f8fb0e4c2ea"]},"payload":{"lines":[1897,1897],"byte_range":[194395,195980],"five":[1585,0,0,0,"9175e832c88a"]}},"value_fingerprint":"e5528b527196"},"aligned":{"case":"C08","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":512,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/c_signal","C08/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"V","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C08.E10": {"A":{"key":"A/C08/E10","direction":["A/C08/t_signal","A/C08/shared_signal"],"auxiliary":["A/C08/c_signal"],"input_keys":[],"visited":[["E04","A/C08/t_signal","DEPENDENCY",true],["E05","A/C08/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1610,1610],"byte_range":[154265,155297],"five":[1032,1,0,0,"199a1b17dbf3"]},"payload":{"lines":[1610,1610],"byte_range":[154280,155296],"five":[1016,0,0,0,"0143dc4698a5"]}},"value_fingerprint":"2e43b98fcd7f"},"B":{"key":"B/C08/E10","direction":["B/C08/t_signal","B/C08/shared_signal"],"auxiliary":["B/C08/c_signal"],"input_keys":[],"visited":[["E04","B/C08/t_signal","DEPENDENCY",true],["E05","B/C08/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1898,1898],"byte_range":[195983,197243],"five":[1260,1,0,0,"6cb9263b51f2"]},"payload":{"lines":[1898,1898],"byte_range":[196052,197240],"five":[1188,0,0,0,"f01b4de85dcb"]}},"value_fingerprint":"2e43b98fcd7f"},"aligned":{"case":"C08","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/t_signal","C08/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","V"]}],"result_events":1,"first_cause":null}}
  "C08.E11": {"A":{"key":"A/C08/E11","direction":["A/C08/c_signal","A/C08/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C08/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1611,1611],"byte_range":[155297,156642],"five":[1345,1,0,0,"289ecbfd77d7"]},"payload":{"lines":[1611,1611],"byte_range":[155312,156641],"five":[1329,0,0,0,"33615b6f8644"]}},"value_fingerprint":"a7a3e5121476"},"B":{"key":"B/C08/E11","direction":["B/C08/c_signal","B/C08/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C08/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1899,1899],"byte_range":[197243,198841],"five":[1598,1,0,0,"039457d056ae"]},"payload":{"lines":[1899,1899],"byte_range":[197311,198838],"five":[1527,0,0,0,"2e1605a96891"]}},"value_fingerprint":"a7a3e5121476"},"aligned":{"case":"C08","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/c_signal","C08/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C08.E12": {"A":{"key":"A/C08/E12","direction":["A/C08/nofile_ulong","A/C08/consumer"],"auxiliary":["A/C08/input/from_uint","A/C08/compare/from_ge_nofile"],"input_keys":["A/C08/input/from_uint","A/C08/compare/from_ge_nofile"],"visited":[["E11","A/C08/nofile_ulong","DEPENDENCY",true],["from_uint","A/C08/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C08/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1612,1612],"byte_range":[156642,158140],"five":[1498,1,0,0,"94e1dae8c88e"]},"payload":{"lines":[1612,1612],"byte_range":[156657,158139],"five":[1482,0,0,0,"4345db802969"]}},"value_fingerprint":"b3cdec73a8b9"},"B":{"key":"B/C08/E12","direction":["B/C08/nofile_ulong","B/C08/consumer"],"auxiliary":["B/C08/case_vector/3","B/C08/predicate/upper_bound"],"input_keys":["B/C08/case_vector/3","B/C08/predicate/upper_bound"],"visited":[["E11","B/C08/nofile_ulong","DEPENDENCY",true],["from_uint","B/C08/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C08/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1900,1900],"byte_range":[198841,200623],"five":[1782,1,0,0,"c65c51659697"]},"payload":{"lines":[1900,1900],"byte_range":[198909,200620],"five":[1711,0,0,0,"3e696aa5fd6a"]}},"value_fingerprint":"b3cdec73a8b9"},"aligned":{"case":"C08","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C08/nofile_ulong","C08/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":65,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C09.E01": {"A":{"key":"A/C09/E01","direction":["A/C09/k","A/C09/slot"],"auxiliary":["A/C09/input/k"],"input_keys":["A/C09/input/k"],"visited":[["k","A/C09/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1613,1613],"byte_range":[158140,159131],"five":[991,1,0,0,"37d6eced6762"]},"payload":{"lines":[1613,1613],"byte_range":[158155,159130],"five":[975,0,0,0,"70fdc29270ef"]}},"value_fingerprint":"52e9a404a587"},"B":{"key":"B/C09/E01","direction":["B/C09/k","B/C09/slot"],"auxiliary":["B/C09/case_vector/0"],"input_keys":["B/C09/case_vector/0"],"visited":[["k","B/C09/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1901,1901],"byte_range":[200623,201844],"five":[1221,1,0,0,"e17fdb5f2685"]},"payload":{"lines":[1901,1901],"byte_range":[200676,201841],"five":[1165,0,0,0,"e375c8ca6371"]}},"value_fingerprint":"52e9a404a587"},"aligned":{"case":"C09","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":8,"index_type":"uint","name":"RLIMIT_MEMLOCK"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q09","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/k","C09/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C09.E02": {"A":{"key":"A/C09/E02","direction":["A/C09/slot","A/C09/initial_cur"],"auxiliary":["A/views/I/8/rlim_cur"],"input_keys":["A/views/I/8/rlim_cur"],"visited":[["E01","A/C09/slot","DEPENDENCY",true],["initial_cur","A/views/I/8/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1614,1614],"byte_range":[159131,160224],"five":[1093,1,0,0,"214851e721a3"]},"payload":{"lines":[1614,1614],"byte_range":[159146,160223],"five":[1077,0,0,0,"2b11837b78b2"]}},"value_fingerprint":"9ec756e8af74"},"B":{"key":"B/C09/E02","direction":["B/C09/slot","B/C09/initial_cur"],"auxiliary":["B/matrix/I/16"],"input_keys":["B/matrix/I/16"],"visited":[["E01","B/C09/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/16","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1902,1902],"byte_range":[201844,203144],"five":[1300,1,0,0,"3e7b97a882c2"]},"payload":{"lines":[1902,1902],"byte_range":[201907,203141],"five":[1234,0,0,0,"fa9ee8198655"]}},"value_fingerprint":"9ec756e8af74"},"aligned":{"case":"C09","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"锁定内存字节","infinite_sentinel":false},"proof_slots":{"actual":["Q09","Q22","Q28","Q25"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/slot","C09/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C09.E03": {"A":{"key":"A/C09/E03","direction":["A/C09/slot","A/C09/initial_max"],"auxiliary":["A/views/I/8/rlim_max"],"input_keys":["A/views/I/8/rlim_max"],"visited":[["E01","A/C09/slot","DEPENDENCY",true],["initial_max","A/views/I/8/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1615,1615],"byte_range":[160224,161317],"five":[1093,1,0,0,"f98ed0de8d09"]},"payload":{"lines":[1615,1615],"byte_range":[160239,161316],"five":[1077,0,0,0,"f238d98cd701"]}},"value_fingerprint":"ee74cf83054e"},"B":{"key":"B/C09/E03","direction":["B/C09/slot","B/C09/initial_max"],"auxiliary":["B/matrix/I/17"],"input_keys":["B/matrix/I/17"],"visited":[["E01","B/C09/slot","DEPENDENCY",true],["initial_max","B/matrix/I/17","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1903,1903],"byte_range":[203144,204444],"five":[1300,1,0,0,"4eadb97fe421"]},"payload":{"lines":[1903,1903],"byte_range":[203207,204441],"five":[1234,0,0,0,"8c7d78805c8f"]}},"value_fingerprint":"ee74cf83054e"},"aligned":{"case":"C09","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"锁定内存字节","infinite_sentinel":false},"proof_slots":{"actual":["Q09","Q22","Q28","Q25"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/slot","C09/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C09.E04": {"A":{"key":"A/C09/E04","direction":["A/C09/t","A/C09/t_signal"],"auxiliary":["A/C09/input/t_signal"],"input_keys":["A/C09/input/t_signal"],"visited":[["t_signal","A/C09/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1616,1616],"byte_range":[161317,162302],"five":[985,1,0,0,"3243c2f2c545"]},"payload":{"lines":[1616,1616],"byte_range":[161332,162301],"five":[969,0,0,0,"fd891786ff6f"]}},"value_fingerprint":"28e1ae0b9db9"},"B":{"key":"B/C09/E04","direction":["B/C09/t","B/C09/t_signal"],"auxiliary":["B/C09/case_vector/1"],"input_keys":["B/C09/case_vector/1"],"visited":[["t_signal","B/C09/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1904,1904],"byte_range":[204444,205638],"five":[1194,1,0,0,"1038a3445db5"]},"payload":{"lines":[1904,1904],"byte_range":[204501,205635],"five":[1134,0,0,0,"d46580b5ebc9"]}},"value_fingerprint":"28e1ae0b9db9"},"aligned":{"case":"C09","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C09.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C09/t","C09/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C09.E05": {"A":{"key":"A/C09/E05","direction":["A/C09/c","A/C09/c_signal"],"auxiliary":["A/C09/input/c_signal"],"input_keys":["A/C09/input/c_signal"],"visited":[["c_signal","A/C09/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1617,1617],"byte_range":[162302,163425],"five":[1123,1,0,0,"07782f0b597c"]},"payload":{"lines":[1617,1617],"byte_range":[162317,163424],"five":[1107,0,0,0,"c08ebe16e2ae"]}},"value_fingerprint":"747cc67ce0f7"},"B":{"key":"B/C09/E05","direction":["B/C09/c","B/C09/c_signal"],"auxiliary":["B/C09/case_vector/2"],"input_keys":["B/C09/case_vector/2"],"visited":[["c_signal","B/C09/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1905,1905],"byte_range":[205638,206992],"five":[1354,1,0,0,"e2bf61656493"]},"payload":{"lines":[1905,1905],"byte_range":[205695,206989],"five":[1294,0,0,0,"69dd2ff66d6a"]}},"value_fingerprint":"747cc67ce0f7"},"aligned":{"case":"C09","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C09.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C09/c","C09/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C09.c"}],"result_events":1,"first_cause":null}}
  "C09.E06": {"A":{"key":"A/C09/E06","direction":["A/C09/t_signal","A/C09/t_cur"],"auxiliary":["A/C09/slot","A/views/I/8/rlim_cur"],"input_keys":["A/views/I/8/rlim_cur"],"visited":[["E04","A/C09/t_signal","DEPENDENCY",true],["E01","A/C09/slot","DEPENDENCY",true],["rlim_cur","A/views/I/8/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1618,1618],"byte_range":[163425,164802],"five":[1377,1,0,0,"fbab46176d9d"]},"payload":{"lines":[1618,1618],"byte_range":[163440,164801],"five":[1361,0,0,0,"dc7e39be5544"]}},"value_fingerprint":"7d00b26c1297"},"B":{"key":"B/C09/E06","direction":["B/C09/t_signal","B/C09/t_cur"],"auxiliary":["B/C09/slot","B/matrix/I/16"],"input_keys":["B/matrix/I/16"],"visited":[["E04","B/C09/t_signal","DEPENDENCY",true],["E01","B/C09/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/16","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1906,1906],"byte_range":[206992,208629],"five":[1637,1,0,0,"aebc992246e4"]},"payload":{"lines":[1906,1906],"byte_range":[207053,208626],"five":[1573,0,0,0,"0394d3c7fcb2"]}},"value_fingerprint":"7d00b26c1297"},"aligned":{"case":"C09","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"锁定内存字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q09","Q22","Q25"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/t_signal","C09/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":8,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C09.E07": {"A":{"key":"A/C09/E07","direction":["A/C09/t_signal","A/C09/t_max"],"auxiliary":["A/C09/slot","A/views/I/8/rlim_max"],"input_keys":["A/views/I/8/rlim_max"],"visited":[["E04","A/C09/t_signal","DEPENDENCY",true],["E01","A/C09/slot","DEPENDENCY",true],["rlim_max","A/views/I/8/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1619,1619],"byte_range":[164802,166187],"five":[1385,1,0,0,"45a969b0027f"]},"payload":{"lines":[1619,1619],"byte_range":[164817,166186],"five":[1369,0,0,0,"3319729381ee"]}},"value_fingerprint":"d2185cf29d27"},"B":{"key":"B/C09/E07","direction":["B/C09/t_signal","B/C09/t_max"],"auxiliary":["B/C09/slot","B/matrix/I/17"],"input_keys":["B/matrix/I/17"],"visited":[["E04","B/C09/t_signal","DEPENDENCY",true],["E01","B/C09/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/17","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1907,1907],"byte_range":[208629,210274],"five":[1645,1,0,0,"422829b20080"]},"payload":{"lines":[1907,1907],"byte_range":[208690,210271],"five":[1581,0,0,0,"2b604c6aa54b"]}},"value_fingerprint":"d2185cf29d27"},"aligned":{"case":"C09","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"锁定内存字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q09","Q22","Q25"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/t_signal","C09/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":8,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C09.E08": {"A":{"key":"A/C09/E08","direction":["A/C09/c_signal","A/C09/c_cur"],"auxiliary":["A/C09/slot","A/views/I/8/rlim_cur"],"input_keys":["A/views/I/8/rlim_cur"],"visited":[["E05","A/C09/c_signal","DEPENDENCY",true],["E01","A/C09/slot","DEPENDENCY",true],["rlim_cur","A/views/I/8/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1620,1620],"byte_range":[166187,167594],"five":[1407,1,0,0,"456c8576f538"]},"payload":{"lines":[1620,1620],"byte_range":[166202,167593],"five":[1391,0,0,0,"7804890bb963"]}},"value_fingerprint":"4391c707b6eb"},"B":{"key":"B/C09/E08","direction":["B/C09/c_signal","B/C09/c_cur"],"auxiliary":["B/C09/slot","B/matrix/I/16"],"input_keys":["B/matrix/I/16"],"visited":[["E05","B/C09/c_signal","DEPENDENCY",true],["E01","B/C09/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/16","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1908,1908],"byte_range":[210274,211945],"five":[1671,1,0,0,"f7ee3df254fa"]},"payload":{"lines":[1908,1908],"byte_range":[210335,211942],"five":[1607,0,0,0,"b57245316466"]}},"value_fingerprint":"4391c707b6eb"},"aligned":{"case":"C09","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"锁定内存字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q09","Q22","Q25"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/c_signal","C09/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":8,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C09.E09": {"A":{"key":"A/C09/E09","direction":["A/C09/c_signal","A/C09/c_max"],"auxiliary":["A/C09/slot","A/views/I/8/rlim_max"],"input_keys":["A/views/I/8/rlim_max"],"visited":[["E05","A/C09/c_signal","DEPENDENCY",true],["E01","A/C09/slot","DEPENDENCY",true],["rlim_max","A/views/I/8/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1621,1621],"byte_range":[167594,169017],"five":[1423,1,0,0,"ed9b5d26f4e8"]},"payload":{"lines":[1621,1621],"byte_range":[167609,169016],"five":[1407,0,0,0,"a8d8e29216fe"]}},"value_fingerprint":"91f047fd2d55"},"B":{"key":"B/C09/E09","direction":["B/C09/c_signal","B/C09/c_max"],"auxiliary":["B/C09/slot","B/matrix/I/17"],"input_keys":["B/matrix/I/17"],"visited":[["E05","B/C09/c_signal","DEPENDENCY",true],["E01","B/C09/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/17","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1909,1909],"byte_range":[211945,213632],"five":[1687,1,0,0,"e16958478354"]},"payload":{"lines":[1909,1909],"byte_range":[212006,213629],"five":[1623,0,0,0,"0c0568bdd0d4"]}},"value_fingerprint":"91f047fd2d55"},"aligned":{"case":"C09","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"锁定内存字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q09","Q22","Q25"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/c_signal","C09/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":8,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C09.E10": {"A":{"key":"A/C09/E10","direction":["A/C09/t_signal","A/C09/shared_signal"],"auxiliary":["A/C09/c_signal"],"input_keys":[],"visited":[["E04","A/C09/t_signal","DEPENDENCY",true],["E05","A/C09/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1622,1622],"byte_range":[169017,170049],"five":[1032,1,0,0,"dbb5b9f69ef1"]},"payload":{"lines":[1622,1622],"byte_range":[169032,170048],"five":[1016,0,0,0,"1734aeb87ee6"]}},"value_fingerprint":"7d7db9d48b9b"},"B":{"key":"B/C09/E10","direction":["B/C09/t_signal","B/C09/shared_signal"],"auxiliary":["B/C09/c_signal"],"input_keys":[],"visited":[["E04","B/C09/t_signal","DEPENDENCY",true],["E05","B/C09/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1910,1910],"byte_range":[213632,214892],"five":[1260,1,0,0,"83c886b0c86d"]},"payload":{"lines":[1910,1910],"byte_range":[213701,214889],"five":[1188,0,0,0,"29d0de2b8b4c"]}},"value_fingerprint":"7d7db9d48b9b"},"aligned":{"case":"C09","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/t_signal","C09/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","I"]}],"result_events":1,"first_cause":null}}
  "C09.E11": {"A":{"key":"A/C09/E11","direction":["A/C09/c_signal","A/C09/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C09/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1623,1623],"byte_range":[170049,171416],"five":[1367,1,0,0,"6db60f98666f"]},"payload":{"lines":[1623,1623],"byte_range":[170064,171415],"five":[1351,0,0,0,"465c2350acc9"]}},"value_fingerprint":"ab35bb055a9f"},"B":{"key":"B/C09/E11","direction":["B/C09/c_signal","B/C09/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C09/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1911,1911],"byte_range":[214892,216518],"five":[1626,1,0,0,"56c711ef2f16"]},"payload":{"lines":[1911,1911],"byte_range":[214960,216515],"five":[1555,0,0,0,"4bb71d825c86"]}},"value_fingerprint":"ab35bb055a9f"},"aligned":{"case":"C09","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/c_signal","C09/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C09.E12": {"A":{"key":"A/C09/E12","direction":["A/C09/nofile_ulong","A/C09/consumer"],"auxiliary":["A/C09/input/from_uint","A/C09/compare/from_ge_nofile","A/C09/input/flags","A/C09/call/alloc_fd"],"input_keys":["A/C09/input/from_uint","A/C09/compare/from_ge_nofile","A/C09/input/flags","A/C09/call/alloc_fd"],"visited":[["E11","A/C09/nofile_ulong","DEPENDENCY",true],["from_uint","A/C09/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C09/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C09/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C09/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1624,1624],"byte_range":[171416,173399],"five":[1983,1,0,0,"b1764b1fd770"]},"payload":{"lines":[1624,1624],"byte_range":[171431,173398],"five":[1967,0,0,0,"02459c8ad64f"]}},"value_fingerprint":"aee607dc9eda"},"B":{"key":"B/C09/E12","direction":["B/C09/nofile_ulong","B/C09/consumer"],"auxiliary":["B/C09/case_vector/3","B/C09/predicate/upper_bound","B/C09/case_vector/4","B/C09/call/alloc_fd"],"input_keys":["B/C09/case_vector/3","B/C09/predicate/upper_bound","B/C09/case_vector/4","B/C09/call/alloc_fd"],"visited":[["E11","B/C09/nofile_ulong","DEPENDENCY",true],["from_uint","B/C09/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C09/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C09/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C09/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1912,1912],"byte_range":[216518,218857],"five":[2339,1,0,0,"b5aaa35896a9"]},"payload":{"lines":[1912,1912],"byte_range":[216586,218854],"five":[2268,0,0,0,"f14d0a7d9ba6"]}},"value_fingerprint":"aee607dc9eda"},"aligned":{"case":"C09","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[17,1024,2],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C09/nofile_ulong","C09/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":17,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":1024,"end_uint":1024,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[17,1024,2]}],"result_events":1,"first_cause":null}}
  "C10.E01": {"A":{"key":"A/C10/E01","direction":["A/C10/k","A/C10/slot"],"auxiliary":["A/C10/input/k"],"input_keys":["A/C10/input/k"],"visited":[["k","A/C10/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1625,1625],"byte_range":[173399,174380],"five":[981,1,0,0,"78ab6812c8cd"]},"payload":{"lines":[1625,1625],"byte_range":[173414,174379],"five":[965,0,0,0,"98a0618665ac"]}},"value_fingerprint":"df7e67c5f22d"},"B":{"key":"B/C10/E01","direction":["B/C10/k","B/C10/slot"],"auxiliary":["B/C10/case_vector/0"],"input_keys":["B/C10/case_vector/0"],"visited":[["k","B/C10/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1913,1913],"byte_range":[218857,220068],"five":[1211,1,0,0,"aea82a79e4bb"]},"payload":{"lines":[1913,1913],"byte_range":[218910,220065],"five":[1155,0,0,0,"9b246a45e325"]}},"value_fingerprint":"df7e67c5f22d"},"aligned":{"case":"C10","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":9,"index_type":"uint","name":"RLIMIT_AS"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q10","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/k","C10/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C10.E02": {"A":{"key":"A/C10/E02","direction":["A/C10/slot","A/C10/initial_cur"],"auxiliary":["A/views/I/9/rlim_cur"],"input_keys":["A/views/I/9/rlim_cur"],"visited":[["E01","A/C10/slot","DEPENDENCY",true],["initial_cur","A/views/I/9/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1626,1626],"byte_range":[174380,175497],"five":[1117,1,0,0,"a967e4799b23"]},"payload":{"lines":[1626,1626],"byte_range":[174395,175496],"five":[1101,0,0,0,"c6018a5f1d98"]}},"value_fingerprint":"00cd684003e2"},"B":{"key":"B/C10/E02","direction":["B/C10/slot","B/C10/initial_cur"],"auxiliary":["B/matrix/I/18"],"input_keys":["B/matrix/I/18"],"visited":[["E01","B/C10/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/18","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1914,1914],"byte_range":[220068,221392],"five":[1324,1,0,0,"2312804d8077"]},"payload":{"lines":[1914,1914],"byte_range":[220131,221389],"five":[1258,0,0,0,"d831d50d2c57"]}},"value_fingerprint":"00cd684003e2"},"aligned":{"case":"C10","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"地址空间容量","infinite_sentinel":true},"proof_slots":{"actual":["Q10","Q22","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/slot","C10/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C10.E03": {"A":{"key":"A/C10/E03","direction":["A/C10/slot","A/C10/initial_max"],"auxiliary":["A/views/I/9/rlim_max"],"input_keys":["A/views/I/9/rlim_max"],"visited":[["E01","A/C10/slot","DEPENDENCY",true],["initial_max","A/views/I/9/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1627,1627],"byte_range":[175497,176614],"five":[1117,1,0,0,"5cfcc14ecce6"]},"payload":{"lines":[1627,1627],"byte_range":[175512,176613],"five":[1101,0,0,0,"375cd39c5c2f"]}},"value_fingerprint":"f0a6f9523d89"},"B":{"key":"B/C10/E03","direction":["B/C10/slot","B/C10/initial_max"],"auxiliary":["B/matrix/I/19"],"input_keys":["B/matrix/I/19"],"visited":[["E01","B/C10/slot","DEPENDENCY",true],["initial_max","B/matrix/I/19","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1915,1915],"byte_range":[221392,222716],"five":[1324,1,0,0,"55ebbbef95a7"]},"payload":{"lines":[1915,1915],"byte_range":[221455,222713],"five":[1258,0,0,0,"232a6da37d50"]}},"value_fingerprint":"f0a6f9523d89"},"aligned":{"case":"C10","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"地址空间容量","infinite_sentinel":true},"proof_slots":{"actual":["Q10","Q22","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/slot","C10/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C10.E04": {"A":{"key":"A/C10/E04","direction":["A/C10/t","A/C10/t_signal"],"auxiliary":["A/C10/input/t_signal"],"input_keys":["A/C10/input/t_signal"],"visited":[["t_signal","A/C10/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1628,1628],"byte_range":[176614,177599],"five":[985,1,0,0,"13144341b392"]},"payload":{"lines":[1628,1628],"byte_range":[176629,177598],"five":[969,0,0,0,"5b8f57232302"]}},"value_fingerprint":"2c6fd6a119c8"},"B":{"key":"B/C10/E04","direction":["B/C10/t","B/C10/t_signal"],"auxiliary":["B/C10/case_vector/1"],"input_keys":["B/C10/case_vector/1"],"visited":[["t_signal","B/C10/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1916,1916],"byte_range":[222716,223910],"five":[1194,1,0,0,"84e69eb26e25"]},"payload":{"lines":[1916,1916],"byte_range":[222773,223907],"five":[1134,0,0,0,"486b45384dfb"]}},"value_fingerprint":"2c6fd6a119c8"},"aligned":{"case":"C10","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C10.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C10/t","C10/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C10.E05": {"A":{"key":"A/C10/E05","direction":["A/C10/c","A/C10/c_signal"],"auxiliary":["A/C10/input/c_signal"],"input_keys":["A/C10/input/c_signal"],"visited":[["c_signal","A/C10/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1629,1629],"byte_range":[177599,178722],"five":[1123,1,0,0,"1d2361d197c0"]},"payload":{"lines":[1629,1629],"byte_range":[177614,178721],"five":[1107,0,0,0,"62346838517f"]}},"value_fingerprint":"a4857ba4c461"},"B":{"key":"B/C10/E05","direction":["B/C10/c","B/C10/c_signal"],"auxiliary":["B/C10/case_vector/2"],"input_keys":["B/C10/case_vector/2"],"visited":[["c_signal","B/C10/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1917,1917],"byte_range":[223910,225264],"five":[1354,1,0,0,"1162aa4a66ea"]},"payload":{"lines":[1917,1917],"byte_range":[223967,225261],"five":[1294,0,0,0,"3cd9ece18a49"]}},"value_fingerprint":"a4857ba4c461"},"aligned":{"case":"C10","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C10.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C10/c","C10/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C10.c"}],"result_events":1,"first_cause":null}}
  "C10.E06": {"A":{"key":"A/C10/E06","direction":["A/C10/t_signal","A/C10/t_cur"],"auxiliary":["A/C10/slot","A/views/V/9/rlim_cur"],"input_keys":["A/views/V/9/rlim_cur"],"visited":[["E04","A/C10/t_signal","DEPENDENCY",true],["E01","A/C10/slot","DEPENDENCY",true],["rlim_cur","A/views/V/9/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1630,1630],"byte_range":[178722,180071],"five":[1349,1,0,0,"7f8ba4dea0cd"]},"payload":{"lines":[1630,1630],"byte_range":[178737,180070],"five":[1333,0,0,0,"9224bb51c556"]}},"value_fingerprint":"844503200238"},"B":{"key":"B/C10/E06","direction":["B/C10/t_signal","B/C10/t_cur"],"auxiliary":["B/C10/slot","B/matrix/V/18"],"input_keys":["B/matrix/V/18"],"visited":[["E04","B/C10/t_signal","DEPENDENCY",true],["E01","B/C10/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/18","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1918,1918],"byte_range":[225264,226867],"five":[1603,1,0,0,"11fe4dadfdef"]},"payload":{"lines":[1918,1918],"byte_range":[225325,226864],"five":[1539,0,0,0,"c911750bd8ad"]}},"value_fingerprint":"844503200238"},"aligned":{"case":"C10","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":50,"unit":"地址空间容量","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/t_signal","C10/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":9,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C10.E07": {"A":{"key":"A/C10/E07","direction":["A/C10/t_signal","A/C10/t_max"],"auxiliary":["A/C10/slot","A/views/V/9/rlim_max"],"input_keys":["A/views/V/9/rlim_max"],"visited":[["E04","A/C10/t_signal","DEPENDENCY",true],["E01","A/C10/slot","DEPENDENCY",true],["rlim_max","A/views/V/9/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1631,1631],"byte_range":[180071,181430],"five":[1359,1,0,0,"5466a20e8ff1"]},"payload":{"lines":[1631,1631],"byte_range":[180086,181429],"five":[1343,0,0,0,"e0c1ebb3d82b"]}},"value_fingerprint":"f7934226f5c7"},"B":{"key":"B/C10/E07","direction":["B/C10/t_signal","B/C10/t_max"],"auxiliary":["B/C10/slot","B/matrix/V/19"],"input_keys":["B/matrix/V/19"],"visited":[["E04","B/C10/t_signal","DEPENDENCY",true],["E01","B/C10/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/19","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1919,1919],"byte_range":[226867,228480],"five":[1613,1,0,0,"f2ce33c9156e"]},"payload":{"lines":[1919,1919],"byte_range":[226928,228477],"five":[1549,0,0,0,"c55fb32463f7"]}},"value_fingerprint":"f7934226f5c7"},"aligned":{"case":"C10","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":100,"unit":"地址空间容量","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/t_signal","C10/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":9,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C10.E08": {"A":{"key":"A/C10/E08","direction":["A/C10/c_signal","A/C10/c_cur"],"auxiliary":["A/C10/slot","A/views/I/9/rlim_cur"],"input_keys":["A/views/I/9/rlim_cur"],"visited":[["E05","A/C10/c_signal","DEPENDENCY",true],["E01","A/C10/slot","DEPENDENCY",true],["rlim_cur","A/views/I/9/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1632,1632],"byte_range":[181430,182861],"five":[1431,1,0,0,"30046380d1f6"]},"payload":{"lines":[1632,1632],"byte_range":[181445,182860],"five":[1415,0,0,0,"5faea1d3b933"]}},"value_fingerprint":"d2e7000f6127"},"B":{"key":"B/C10/E08","direction":["B/C10/c_signal","B/C10/c_cur"],"auxiliary":["B/C10/slot","B/matrix/I/18"],"input_keys":["B/matrix/I/18"],"visited":[["E05","B/C10/c_signal","DEPENDENCY",true],["E01","B/C10/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/18","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1920,1920],"byte_range":[228480,230175],"five":[1695,1,0,0,"a70a259209d9"]},"payload":{"lines":[1920,1920],"byte_range":[228541,230172],"five":[1631,0,0,0,"44beadd36ee2"]}},"value_fingerprint":"d2e7000f6127"},"aligned":{"case":"C10","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"地址空间容量","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q10","Q22","Q18"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/c_signal","C10/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":9,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C10.E09": {"A":{"key":"A/C10/E09","direction":["A/C10/c_signal","A/C10/c_max"],"auxiliary":["A/C10/slot","A/views/I/9/rlim_max"],"input_keys":["A/views/I/9/rlim_max"],"visited":[["E05","A/C10/c_signal","DEPENDENCY",true],["E01","A/C10/slot","DEPENDENCY",true],["rlim_max","A/views/I/9/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1633,1633],"byte_range":[182861,184308],"five":[1447,1,0,0,"db8a860011f4"]},"payload":{"lines":[1633,1633],"byte_range":[182876,184307],"five":[1431,0,0,0,"7a4caf3047d7"]}},"value_fingerprint":"0641addbf650"},"B":{"key":"B/C10/E09","direction":["B/C10/c_signal","B/C10/c_max"],"auxiliary":["B/C10/slot","B/matrix/I/19"],"input_keys":["B/matrix/I/19"],"visited":[["E05","B/C10/c_signal","DEPENDENCY",true],["E01","B/C10/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/19","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1921,1921],"byte_range":[230175,231886],"five":[1711,1,0,0,"02f476d536c2"]},"payload":{"lines":[1921,1921],"byte_range":[230236,231883],"five":[1647,0,0,0,"2b7e63681ebf"]}},"value_fingerprint":"0641addbf650"},"aligned":{"case":"C10","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"地址空间容量","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q10","Q22","Q18"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/c_signal","C10/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":9,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C10.E10": {"A":{"key":"A/C10/E10","direction":["A/C10/t_signal","A/C10/shared_signal"],"auxiliary":["A/C10/c_signal"],"input_keys":[],"visited":[["E04","A/C10/t_signal","DEPENDENCY",true],["E05","A/C10/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1634,1634],"byte_range":[184308,185342],"five":[1034,1,0,0,"db92b4fdd0e2"]},"payload":{"lines":[1634,1634],"byte_range":[184323,185341],"five":[1018,0,0,0,"ec01a66d4b57"]}},"value_fingerprint":"86b40dc07c7c"},"B":{"key":"B/C10/E10","direction":["B/C10/t_signal","B/C10/shared_signal"],"auxiliary":["B/C10/c_signal"],"input_keys":[],"visited":[["E04","B/C10/t_signal","DEPENDENCY",true],["E05","B/C10/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1922,1922],"byte_range":[231886,233148],"five":[1262,1,0,0,"a02d3bd0785f"]},"payload":{"lines":[1922,1922],"byte_range":[231955,233145],"five":[1190,0,0,0,"ef3402dd3e1b"]}},"value_fingerprint":"86b40dc07c7c"},"aligned":{"case":"C10","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/t_signal","C10/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","I"]}],"result_events":1,"first_cause":null}}
  "C10.E11": {"A":{"key":"A/C10/E11","direction":["A/C10/c_signal","A/C10/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C10/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1635,1635],"byte_range":[185342,186709],"five":[1367,1,0,0,"83d1457ac823"]},"payload":{"lines":[1635,1635],"byte_range":[185357,186708],"five":[1351,0,0,0,"17b1f8535347"]}},"value_fingerprint":"4211a935ba00"},"B":{"key":"B/C10/E11","direction":["B/C10/c_signal","B/C10/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C10/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1923,1923],"byte_range":[233148,234774],"five":[1626,1,0,0,"9de6edd553cb"]},"payload":{"lines":[1923,1923],"byte_range":[233216,234771],"five":[1555,0,0,0,"6250ef7002aa"]}},"value_fingerprint":"4211a935ba00"},"aligned":{"case":"C10","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/c_signal","C10/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C10.E12": {"A":{"key":"A/C10/E12","direction":["A/C10/nofile_ulong","A/C10/consumer"],"auxiliary":["A/C10/input/from_uint","A/C10/compare/from_ge_nofile"],"input_keys":["A/C10/input/from_uint","A/C10/compare/from_ge_nofile"],"visited":[["E11","A/C10/nofile_ulong","DEPENDENCY",true],["from_uint","A/C10/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C10/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1636,1636],"byte_range":[186709,188211],"five":[1502,1,0,0,"b8abbe5012d1"]},"payload":{"lines":[1636,1636],"byte_range":[186724,188210],"five":[1486,0,0,0,"1e77c48e3061"]}},"value_fingerprint":"068f5db4645a"},"B":{"key":"B/C10/E12","direction":["B/C10/nofile_ulong","B/C10/consumer"],"auxiliary":["B/C10/case_vector/3","B/C10/predicate/upper_bound"],"input_keys":["B/C10/case_vector/3","B/C10/predicate/upper_bound"],"visited":[["E11","B/C10/nofile_ulong","DEPENDENCY",true],["from_uint","B/C10/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C10/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1924,1924],"byte_range":[234774,236560],"five":[1786,1,0,0,"527e0a66d3ca"]},"payload":{"lines":[1924,1924],"byte_range":[234842,236557],"five":[1715,0,0,0,"9b71edeb9366"]}},"value_fingerprint":"068f5db4645a"},"aligned":{"case":"C10","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C10/nofile_ulong","C10/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":4095,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C11.E01": {"A":{"key":"A/C11/E01","direction":["A/C11/k","A/C11/slot"],"auxiliary":["A/C11/input/k"],"input_keys":["A/C11/input/k"],"visited":[["k","A/C11/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1637,1637],"byte_range":[188211,189200],"five":[989,1,0,0,"b07fd6d42fe4"]},"payload":{"lines":[1637,1637],"byte_range":[188226,189199],"five":[973,0,0,0,"d56ce84574d9"]}},"value_fingerprint":"44b4722047b2"},"B":{"key":"B/C11/E01","direction":["B/C11/k","B/C11/slot"],"auxiliary":["B/C11/case_vector/0"],"input_keys":["B/C11/case_vector/0"],"visited":[["k","B/C11/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1925,1925],"byte_range":[236560,237779],"five":[1219,1,0,0,"a1cc6a25cadd"]},"payload":{"lines":[1925,1925],"byte_range":[236613,237776],"five":[1163,0,0,0,"8bea666714ba"]}},"value_fingerprint":"44b4722047b2"},"aligned":{"case":"C11","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":10,"index_type":"uint","name":"RLIMIT_LOCKS"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q11","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/k","C11/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C11.E02": {"A":{"key":"A/C11/E02","direction":["A/C11/slot","A/C11/initial_cur"],"auxiliary":["A/views/I/10/rlim_cur"],"input_keys":["A/views/I/10/rlim_cur"],"visited":[["E01","A/C11/slot","DEPENDENCY",true],["initial_cur","A/views/I/10/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1638,1638],"byte_range":[189200,190308],"five":[1108,1,0,0,"e9e4d70843e0"]},"payload":{"lines":[1638,1638],"byte_range":[189215,190307],"five":[1092,0,0,0,"ec157dea3bb0"]}},"value_fingerprint":"d77bce3e1af8"},"B":{"key":"B/C11/E02","direction":["B/C11/slot","B/C11/initial_cur"],"auxiliary":["B/matrix/I/20"],"input_keys":["B/matrix/I/20"],"visited":[["E01","B/C11/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/20","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1926,1926],"byte_range":[237779,239091],"five":[1312,1,0,0,"95b0e7bd788c"]},"payload":{"lines":[1926,1926],"byte_range":[237842,239088],"five":[1246,0,0,0,"8da164eddff8"]}},"value_fingerprint":"d77bce3e1af8"},"aligned":{"case":"C11","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"文件锁数","infinite_sentinel":true},"proof_slots":{"actual":["Q11","Q22","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/slot","C11/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C11.E03": {"A":{"key":"A/C11/E03","direction":["A/C11/slot","A/C11/initial_max"],"auxiliary":["A/views/I/10/rlim_max"],"input_keys":["A/views/I/10/rlim_max"],"visited":[["E01","A/C11/slot","DEPENDENCY",true],["initial_max","A/views/I/10/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1639,1639],"byte_range":[190308,191416],"five":[1108,1,0,0,"c80745016894"]},"payload":{"lines":[1639,1639],"byte_range":[190323,191415],"five":[1092,0,0,0,"7963e399fdc5"]}},"value_fingerprint":"67e2a30cda1a"},"B":{"key":"B/C11/E03","direction":["B/C11/slot","B/C11/initial_max"],"auxiliary":["B/matrix/I/21"],"input_keys":["B/matrix/I/21"],"visited":[["E01","B/C11/slot","DEPENDENCY",true],["initial_max","B/matrix/I/21","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1927,1927],"byte_range":[239091,240403],"five":[1312,1,0,0,"78688bb9c79d"]},"payload":{"lines":[1927,1927],"byte_range":[239154,240400],"five":[1246,0,0,0,"63ac92ea6027"]}},"value_fingerprint":"67e2a30cda1a"},"aligned":{"case":"C11","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"文件锁数","infinite_sentinel":true},"proof_slots":{"actual":["Q11","Q22","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/slot","C11/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C11.E04": {"A":{"key":"A/C11/E04","direction":["A/C11/t","A/C11/t_signal"],"auxiliary":["A/C11/input/t_signal"],"input_keys":["A/C11/input/t_signal"],"visited":[["t_signal","A/C11/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1640,1640],"byte_range":[191416,192401],"five":[985,1,0,0,"1bd796c87a39"]},"payload":{"lines":[1640,1640],"byte_range":[191431,192400],"five":[969,0,0,0,"a9e8213604bd"]}},"value_fingerprint":"ed3c5cf02355"},"B":{"key":"B/C11/E04","direction":["B/C11/t","B/C11/t_signal"],"auxiliary":["B/C11/case_vector/1"],"input_keys":["B/C11/case_vector/1"],"visited":[["t_signal","B/C11/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1928,1928],"byte_range":[240403,241597],"five":[1194,1,0,0,"0dee7c581b59"]},"payload":{"lines":[1928,1928],"byte_range":[240460,241594],"five":[1134,0,0,0,"c641cf4917bd"]}},"value_fingerprint":"ed3c5cf02355"},"aligned":{"case":"C11","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C11.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C11/t","C11/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C11.E05": {"A":{"key":"A/C11/E05","direction":["A/C11/c","A/C11/c_signal"],"auxiliary":["A/C11/input/c_signal"],"input_keys":["A/C11/input/c_signal"],"visited":[["c_signal","A/C11/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1641,1641],"byte_range":[192401,193524],"five":[1123,1,0,0,"a39a45f0ad8e"]},"payload":{"lines":[1641,1641],"byte_range":[192416,193523],"five":[1107,0,0,0,"ec4fa3234b5f"]}},"value_fingerprint":"738cdf721aa2"},"B":{"key":"B/C11/E05","direction":["B/C11/c","B/C11/c_signal"],"auxiliary":["B/C11/case_vector/2"],"input_keys":["B/C11/case_vector/2"],"visited":[["c_signal","B/C11/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1929,1929],"byte_range":[241597,242951],"five":[1354,1,0,0,"b9bfe149fd05"]},"payload":{"lines":[1929,1929],"byte_range":[241654,242948],"five":[1294,0,0,0,"144dc9615949"]}},"value_fingerprint":"738cdf721aa2"},"aligned":{"case":"C11","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C11.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C11/c","C11/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C11.c"}],"result_events":1,"first_cause":null}}
  "C11.E06": {"A":{"key":"A/C11/E06","direction":["A/C11/t_signal","A/C11/t_cur"],"auxiliary":["A/C11/slot","A/views/I/10/rlim_cur"],"input_keys":["A/views/I/10/rlim_cur"],"visited":[["E04","A/C11/t_signal","DEPENDENCY",true],["E01","A/C11/slot","DEPENDENCY",true],["rlim_cur","A/views/I/10/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1642,1642],"byte_range":[193524,194918],"five":[1394,1,0,0,"c2b03ad1a07f"]},"payload":{"lines":[1642,1642],"byte_range":[193539,194917],"five":[1378,0,0,0,"4042fe5edb2a"]}},"value_fingerprint":"6be3cd768114"},"B":{"key":"B/C11/E06","direction":["B/C11/t_signal","B/C11/t_cur"],"auxiliary":["B/C11/slot","B/matrix/I/20"],"input_keys":["B/matrix/I/20"],"visited":[["E04","B/C11/t_signal","DEPENDENCY",true],["E01","B/C11/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/20","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1930,1930],"byte_range":[242951,244601],"five":[1650,1,0,0,"4a03d1fdf1ad"]},"payload":{"lines":[1930,1930],"byte_range":[243012,244598],"five":[1586,0,0,0,"729b41ff7ebf"]}},"value_fingerprint":"6be3cd768114"},"aligned":{"case":"C11","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"文件锁数","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q11","Q22","Q18"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/t_signal","C11/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":10,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C11.E07": {"A":{"key":"A/C11/E07","direction":["A/C11/t_signal","A/C11/t_max"],"auxiliary":["A/C11/slot","A/views/I/10/rlim_max"],"input_keys":["A/views/I/10/rlim_max"],"visited":[["E04","A/C11/t_signal","DEPENDENCY",true],["E01","A/C11/slot","DEPENDENCY",true],["rlim_max","A/views/I/10/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1643,1643],"byte_range":[194918,196320],"five":[1402,1,0,0,"cc58b15cd381"]},"payload":{"lines":[1643,1643],"byte_range":[194933,196319],"five":[1386,0,0,0,"a66a5e31a5e5"]}},"value_fingerprint":"9a3072a7ac34"},"B":{"key":"B/C11/E07","direction":["B/C11/t_signal","B/C11/t_max"],"auxiliary":["B/C11/slot","B/matrix/I/21"],"input_keys":["B/matrix/I/21"],"visited":[["E04","B/C11/t_signal","DEPENDENCY",true],["E01","B/C11/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/21","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1931,1931],"byte_range":[244601,246259],"five":[1658,1,0,0,"8054ae3b5a4e"]},"payload":{"lines":[1931,1931],"byte_range":[244662,246256],"five":[1594,0,0,0,"f7acd67aeb1e"]}},"value_fingerprint":"9a3072a7ac34"},"aligned":{"case":"C11","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"文件锁数","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q11","Q22","Q18"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/t_signal","C11/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":10,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C11.E08": {"A":{"key":"A/C11/E08","direction":["A/C11/c_signal","A/C11/c_cur"],"auxiliary":["A/C11/slot","A/views/V/10/rlim_cur"],"input_keys":["A/views/V/10/rlim_cur"],"visited":[["E05","A/C11/c_signal","DEPENDENCY",true],["E01","A/C11/slot","DEPENDENCY",true],["rlim_cur","A/views/V/10/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1644,1644],"byte_range":[196320,197692],"five":[1372,1,0,0,"dc6cdf8ce2f3"]},"payload":{"lines":[1644,1644],"byte_range":[196335,197691],"five":[1356,0,0,0,"58e2ac69ee47"]}},"value_fingerprint":"a236f151eab5"},"B":{"key":"B/C11/E08","direction":["B/C11/c_signal","B/C11/c_cur"],"auxiliary":["B/C11/slot","B/matrix/V/20"],"input_keys":["B/matrix/V/20"],"visited":[["E05","B/C11/c_signal","DEPENDENCY",true],["E01","B/C11/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/20","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1932,1932],"byte_range":[246259,247885],"five":[1626,1,0,0,"b54a1dad2b89"]},"payload":{"lines":[1932,1932],"byte_range":[246320,247882],"five":[1562,0,0,0,"d037f6ffa549"]}},"value_fingerprint":"a236f151eab5"},"aligned":{"case":"C11","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":52,"unit":"文件锁数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/c_signal","C11/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":10,"signal":"V","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C11.E09": {"A":{"key":"A/C11/E09","direction":["A/C11/c_signal","A/C11/c_max"],"auxiliary":["A/C11/slot","A/views/V/10/rlim_max"],"input_keys":["A/views/V/10/rlim_max"],"visited":[["E05","A/C11/c_signal","DEPENDENCY",true],["E01","A/C11/slot","DEPENDENCY",true],["rlim_max","A/views/V/10/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1645,1645],"byte_range":[197692,199082],"five":[1390,1,0,0,"b4e5ef6d9d35"]},"payload":{"lines":[1645,1645],"byte_range":[197707,199081],"five":[1374,0,0,0,"35d42682fbd5"]}},"value_fingerprint":"8c5d3ee97b96"},"B":{"key":"B/C11/E09","direction":["B/C11/c_signal","B/C11/c_max"],"auxiliary":["B/C11/slot","B/matrix/V/21"],"input_keys":["B/matrix/V/21"],"visited":[["E05","B/C11/c_signal","DEPENDENCY",true],["E01","B/C11/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/21","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1933,1933],"byte_range":[247885,249529],"five":[1644,1,0,0,"0c113a3a3529"]},"payload":{"lines":[1933,1933],"byte_range":[247946,249526],"five":[1580,0,0,0,"00c6197a57d8"]}},"value_fingerprint":"8c5d3ee97b96"},"aligned":{"case":"C11","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":104,"unit":"文件锁数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/c_signal","C11/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":10,"signal":"V","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C11.E10": {"A":{"key":"A/C11/E10","direction":["A/C11/t_signal","A/C11/shared_signal"],"auxiliary":["A/C11/c_signal"],"input_keys":[],"visited":[["E04","A/C11/t_signal","DEPENDENCY",true],["E05","A/C11/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1646,1646],"byte_range":[199082,200116],"five":[1034,1,0,0,"31d9b6488f2b"]},"payload":{"lines":[1646,1646],"byte_range":[199097,200115],"five":[1018,0,0,0,"ccbe88b0d30f"]}},"value_fingerprint":"0715c2b05f38"},"B":{"key":"B/C11/E10","direction":["B/C11/t_signal","B/C11/shared_signal"],"auxiliary":["B/C11/c_signal"],"input_keys":[],"visited":[["E04","B/C11/t_signal","DEPENDENCY",true],["E05","B/C11/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1934,1934],"byte_range":[249529,250791],"five":[1262,1,0,0,"929d0791270f"]},"payload":{"lines":[1934,1934],"byte_range":[249598,250788],"five":[1190,0,0,0,"fcbcb8cb8fa4"]}},"value_fingerprint":"0715c2b05f38"},"aligned":{"case":"C11","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/t_signal","C11/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","V"]}],"result_events":1,"first_cause":null}}
  "C11.E11": {"A":{"key":"A/C11/E11","direction":["A/C11/c_signal","A/C11/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C11/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1647,1647],"byte_range":[200116,201461],"five":[1345,1,0,0,"02c614599abe"]},"payload":{"lines":[1647,1647],"byte_range":[200131,201460],"five":[1329,0,0,0,"1f31a623b909"]}},"value_fingerprint":"0c3c33b985dc"},"B":{"key":"B/C11/E11","direction":["B/C11/c_signal","B/C11/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C11/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1935,1935],"byte_range":[250791,252389],"five":[1598,1,0,0,"eb14bc6cc646"]},"payload":{"lines":[1935,1935],"byte_range":[250859,252386],"five":[1527,0,0,0,"8ca5a9bf9151"]}},"value_fingerprint":"0c3c33b985dc"},"aligned":{"case":"C11","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/c_signal","C11/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C11.E12": {"A":{"key":"A/C11/E12","direction":["A/C11/nofile_ulong","A/C11/consumer"],"auxiliary":["A/C11/input/from_uint","A/C11/compare/from_ge_nofile","A/C11/input/flags","A/C11/call/alloc_fd"],"input_keys":["A/C11/input/from_uint","A/C11/compare/from_ge_nofile","A/C11/input/flags","A/C11/call/alloc_fd"],"visited":[["E11","A/C11/nofile_ulong","DEPENDENCY",true],["from_uint","A/C11/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C11/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C11/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C11/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1648,1648],"byte_range":[201461,203428],"five":[1967,1,0,0,"d2a9f632073a"]},"payload":{"lines":[1648,1648],"byte_range":[201476,203427],"five":[1951,0,0,0,"bd1d31de5f0b"]}},"value_fingerprint":"2cccc6fc1c8e"},"B":{"key":"B/C11/E12","direction":["B/C11/nofile_ulong","B/C11/consumer"],"auxiliary":["B/C11/case_vector/3","B/C11/predicate/upper_bound","B/C11/case_vector/4","B/C11/call/alloc_fd"],"input_keys":["B/C11/case_vector/3","B/C11/predicate/upper_bound","B/C11/case_vector/4","B/C11/call/alloc_fd"],"visited":[["E11","B/C11/nofile_ulong","DEPENDENCY",true],["from_uint","B/C11/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C11/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C11/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C11/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1936,1936],"byte_range":[252389,254712],"five":[2323,1,0,0,"12b432c73e84"]},"payload":{"lines":[1936,1936],"byte_range":[252457,254709],"five":[2252,0,0,0,"f1b18a4a80a1"]}},"value_fingerprint":"2cccc6fc1c8e"},"aligned":{"case":"C11","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[8,64,1],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C11/nofile_ulong","C11/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":8,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":64,"end_uint":64,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[8,64,1]}],"result_events":1,"first_cause":null}}
  "C12.E01": {"A":{"key":"A/C12/E01","direction":["A/C12/k","A/C12/slot"],"auxiliary":["A/C12/input/k"],"input_keys":["A/C12/input/k"],"visited":[["k","A/C12/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1649,1649],"byte_range":[203428,204427],"five":[999,1,0,0,"e600c77436c7"]},"payload":{"lines":[1649,1649],"byte_range":[203443,204426],"five":[983,0,0,0,"7646c794652b"]}},"value_fingerprint":"48329607e6cb"},"B":{"key":"B/C12/E01","direction":["B/C12/k","B/C12/slot"],"auxiliary":["B/C12/case_vector/0"],"input_keys":["B/C12/case_vector/0"],"visited":[["k","B/C12/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1937,1937],"byte_range":[254712,255941],"five":[1229,1,0,0,"66a5284a5273"]},"payload":{"lines":[1937,1937],"byte_range":[254765,255938],"five":[1173,0,0,0,"5663437998e9"]}},"value_fingerprint":"48329607e6cb"},"aligned":{"case":"C12","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":11,"index_type":"uint","name":"RLIMIT_SIGPENDING"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q12","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/k","C12/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C12.E02": {"A":{"key":"A/C12/E02","direction":["A/C12/slot","A/C12/initial_cur"],"auxiliary":["A/views/I/11/rlim_cur"],"input_keys":["A/views/I/11/rlim_cur"],"visited":[["E01","A/C12/slot","DEPENDENCY",true],["initial_cur","A/views/I/11/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1650,1650],"byte_range":[204427,205499],"five":[1072,1,0,0,"58fe54d4842c"]},"payload":{"lines":[1650,1650],"byte_range":[204442,205498],"five":[1056,0,0,0,"9a96137cc9ac"]}},"value_fingerprint":"4e2adaa23106"},"B":{"key":"B/C12/E02","direction":["B/C12/slot","B/C12/initial_cur"],"auxiliary":["B/matrix/I/22"],"input_keys":["B/matrix/I/22"],"visited":[["E01","B/C12/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/22","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1938,1938],"byte_range":[255941,257215],"five":[1274,1,0,0,"9390061faedd"]},"payload":{"lines":[1938,1938],"byte_range":[256004,257212],"five":[1208,0,0,0,"0a758df23af3"]}},"value_fingerprint":"4e2adaa23106"},"aligned":{"case":"C12","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"待决信号数","infinite_sentinel":false},"proof_slots":{"actual":["Q12","Q22","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/slot","C12/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C12.E03": {"A":{"key":"A/C12/E03","direction":["A/C12/slot","A/C12/initial_max"],"auxiliary":["A/views/I/11/rlim_max"],"input_keys":["A/views/I/11/rlim_max"],"visited":[["E01","A/C12/slot","DEPENDENCY",true],["initial_max","A/views/I/11/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1651,1651],"byte_range":[205499,206571],"five":[1072,1,0,0,"db70ee40acd1"]},"payload":{"lines":[1651,1651],"byte_range":[205514,206570],"five":[1056,0,0,0,"7f011aab1bdc"]}},"value_fingerprint":"bdc22032e85d"},"B":{"key":"B/C12/E03","direction":["B/C12/slot","B/C12/initial_max"],"auxiliary":["B/matrix/I/23"],"input_keys":["B/matrix/I/23"],"visited":[["E01","B/C12/slot","DEPENDENCY",true],["initial_max","B/matrix/I/23","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1939,1939],"byte_range":[257215,258489],"five":[1274,1,0,0,"2b3d61268781"]},"payload":{"lines":[1939,1939],"byte_range":[257278,258486],"five":[1208,0,0,0,"607c39ab325d"]}},"value_fingerprint":"bdc22032e85d"},"aligned":{"case":"C12","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"待决信号数","infinite_sentinel":false},"proof_slots":{"actual":["Q12","Q22","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/slot","C12/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C12.E04": {"A":{"key":"A/C12/E04","direction":["A/C12/t","A/C12/t_signal"],"auxiliary":["A/C12/input/t_signal"],"input_keys":["A/C12/input/t_signal"],"visited":[["t_signal","A/C12/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1652,1652],"byte_range":[206571,207556],"five":[985,1,0,0,"0342207843f0"]},"payload":{"lines":[1652,1652],"byte_range":[206586,207555],"five":[969,0,0,0,"0dda7516887a"]}},"value_fingerprint":"d27a032d04c0"},"B":{"key":"B/C12/E04","direction":["B/C12/t","B/C12/t_signal"],"auxiliary":["B/C12/case_vector/1"],"input_keys":["B/C12/case_vector/1"],"visited":[["t_signal","B/C12/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1940,1940],"byte_range":[258489,259683],"five":[1194,1,0,0,"0acb6bb86fe0"]},"payload":{"lines":[1940,1940],"byte_range":[258546,259680],"five":[1134,0,0,0,"74b8f46c1088"]}},"value_fingerprint":"d27a032d04c0"},"aligned":{"case":"C12","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C12.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C12/t","C12/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C12.E05": {"A":{"key":"A/C12/E05","direction":["A/C12/c","A/C12/c_signal"],"auxiliary":["A/C12/input/c_signal"],"input_keys":["A/C12/input/c_signal"],"visited":[["c_signal","A/C12/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1653,1653],"byte_range":[207556,208679],"five":[1123,1,0,0,"531e2fa2212d"]},"payload":{"lines":[1653,1653],"byte_range":[207571,208678],"five":[1107,0,0,0,"5f3e19928626"]}},"value_fingerprint":"3d33aa5a7e3b"},"B":{"key":"B/C12/E05","direction":["B/C12/c","B/C12/c_signal"],"auxiliary":["B/C12/case_vector/2"],"input_keys":["B/C12/case_vector/2"],"visited":[["c_signal","B/C12/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1941,1941],"byte_range":[259683,261037],"five":[1354,1,0,0,"443206c88bbd"]},"payload":{"lines":[1941,1941],"byte_range":[259740,261034],"five":[1294,0,0,0,"139b1c435d23"]}},"value_fingerprint":"3d33aa5a7e3b"},"aligned":{"case":"C12","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C12.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C12/c","C12/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C12.c"}],"result_events":1,"first_cause":null}}
  "C12.E06": {"A":{"key":"A/C12/E06","direction":["A/C12/t_signal","A/C12/t_cur"],"auxiliary":["A/C12/slot","A/views/V/11/rlim_cur"],"input_keys":["A/views/V/11/rlim_cur"],"visited":[["E04","A/C12/t_signal","DEPENDENCY",true],["E01","A/C12/slot","DEPENDENCY",true],["rlim_cur","A/views/V/11/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1654,1654],"byte_range":[208679,210027],"five":[1348,1,0,0,"0debd91887ef"]},"payload":{"lines":[1654,1654],"byte_range":[208694,210026],"five":[1332,0,0,0,"f68951c31e39"]}},"value_fingerprint":"f6d908951980"},"B":{"key":"B/C12/E06","direction":["B/C12/t_signal","B/C12/t_cur"],"auxiliary":["B/C12/slot","B/matrix/V/22"],"input_keys":["B/matrix/V/22"],"visited":[["E04","B/C12/t_signal","DEPENDENCY",true],["E01","B/C12/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/22","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1942,1942],"byte_range":[261037,262635],"five":[1598,1,0,0,"3174c391e46a"]},"payload":{"lines":[1942,1942],"byte_range":[261098,262632],"five":[1534,0,0,0,"a6afd35f4ee0"]}},"value_fingerprint":"f6d908951980"},"aligned":{"case":"C12","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":54,"unit":"待决信号数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/t_signal","C12/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":11,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C12.E07": {"A":{"key":"A/C12/E07","direction":["A/C12/t_signal","A/C12/t_max"],"auxiliary":["A/C12/slot","A/views/V/11/rlim_max"],"input_keys":["A/views/V/11/rlim_max"],"visited":[["E04","A/C12/t_signal","DEPENDENCY",true],["E01","A/C12/slot","DEPENDENCY",true],["rlim_max","A/views/V/11/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1655,1655],"byte_range":[210027,211385],"five":[1358,1,0,0,"31ae69dd7e0f"]},"payload":{"lines":[1655,1655],"byte_range":[210042,211384],"five":[1342,0,0,0,"6923c047079c"]}},"value_fingerprint":"d927a26691b9"},"B":{"key":"B/C12/E07","direction":["B/C12/t_signal","B/C12/t_max"],"auxiliary":["B/C12/slot","B/matrix/V/23"],"input_keys":["B/matrix/V/23"],"visited":[["E04","B/C12/t_signal","DEPENDENCY",true],["E01","B/C12/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/23","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1943,1943],"byte_range":[262635,264243],"five":[1608,1,0,0,"33c7a4446b4a"]},"payload":{"lines":[1943,1943],"byte_range":[262696,264240],"five":[1544,0,0,0,"7fd8ab3b8d31"]}},"value_fingerprint":"d927a26691b9"},"aligned":{"case":"C12","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":108,"unit":"待决信号数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/t_signal","C12/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":11,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C12.E08": {"A":{"key":"A/C12/E08","direction":["A/C12/c_signal","A/C12/c_cur"],"auxiliary":["A/C12/slot","A/views/V/11/rlim_cur"],"input_keys":["A/views/V/11/rlim_cur"],"visited":[["E05","A/C12/c_signal","DEPENDENCY",true],["E01","A/C12/slot","DEPENDENCY",true],["rlim_cur","A/views/V/11/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1656,1656],"byte_range":[211385,212763],"five":[1378,1,0,0,"deb88fcd5502"]},"payload":{"lines":[1656,1656],"byte_range":[211400,212762],"five":[1362,0,0,0,"3cddd0317d1b"]}},"value_fingerprint":"0d85d9161615"},"B":{"key":"B/C12/E08","direction":["B/C12/c_signal","B/C12/c_cur"],"auxiliary":["B/C12/slot","B/matrix/V/22"],"input_keys":["B/matrix/V/22"],"visited":[["E05","B/C12/c_signal","DEPENDENCY",true],["E01","B/C12/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/22","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1944,1944],"byte_range":[264243,265875],"five":[1632,1,0,0,"d333b653655a"]},"payload":{"lines":[1944,1944],"byte_range":[264304,265872],"five":[1568,0,0,0,"1ce11ba549cd"]}},"value_fingerprint":"0d85d9161615"},"aligned":{"case":"C12","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":54,"unit":"待决信号数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/c_signal","C12/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":11,"signal":"V","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C12.E09": {"A":{"key":"A/C12/E09","direction":["A/C12/c_signal","A/C12/c_max"],"auxiliary":["A/C12/slot","A/views/V/11/rlim_max"],"input_keys":["A/views/V/11/rlim_max"],"visited":[["E05","A/C12/c_signal","DEPENDENCY",true],["E01","A/C12/slot","DEPENDENCY",true],["rlim_max","A/views/V/11/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1657,1657],"byte_range":[212763,214159],"five":[1396,1,0,0,"0794436c37b8"]},"payload":{"lines":[1657,1657],"byte_range":[212778,214158],"five":[1380,0,0,0,"f03cda47bb0a"]}},"value_fingerprint":"312aa9454467"},"B":{"key":"B/C12/E09","direction":["B/C12/c_signal","B/C12/c_max"],"auxiliary":["B/C12/slot","B/matrix/V/23"],"input_keys":["B/matrix/V/23"],"visited":[["E05","B/C12/c_signal","DEPENDENCY",true],["E01","B/C12/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/23","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1945,1945],"byte_range":[265875,267525],"five":[1650,1,0,0,"b02a2af47312"]},"payload":{"lines":[1945,1945],"byte_range":[265936,267522],"five":[1586,0,0,0,"09ca8322a560"]}},"value_fingerprint":"312aa9454467"},"aligned":{"case":"C12","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":108,"unit":"待决信号数","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/c_signal","C12/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":11,"signal":"V","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C12.E10": {"A":{"key":"A/C12/E10","direction":["A/C12/t_signal","A/C12/shared_signal"],"auxiliary":["A/C12/c_signal"],"input_keys":[],"visited":[["E04","A/C12/t_signal","DEPENDENCY",true],["E05","A/C12/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1658,1658],"byte_range":[214159,215191],"five":[1032,1,0,0,"a07b3d180d6e"]},"payload":{"lines":[1658,1658],"byte_range":[214174,215190],"five":[1016,0,0,0,"d180fa683cea"]}},"value_fingerprint":"d7112bb59ac6"},"B":{"key":"B/C12/E10","direction":["B/C12/t_signal","B/C12/shared_signal"],"auxiliary":["B/C12/c_signal"],"input_keys":[],"visited":[["E04","B/C12/t_signal","DEPENDENCY",true],["E05","B/C12/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1946,1946],"byte_range":[267525,268785],"five":[1260,1,0,0,"347cd8758080"]},"payload":{"lines":[1946,1946],"byte_range":[267594,268782],"five":[1188,0,0,0,"58d6ef7befe9"]}},"value_fingerprint":"d7112bb59ac6"},"aligned":{"case":"C12","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/t_signal","C12/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","V"]}],"result_events":1,"first_cause":null}}
  "C12.E11": {"A":{"key":"A/C12/E11","direction":["A/C12/c_signal","A/C12/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C12/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1659,1659],"byte_range":[215191,216536],"five":[1345,1,0,0,"480d60f2c3ea"]},"payload":{"lines":[1659,1659],"byte_range":[215206,216535],"five":[1329,0,0,0,"020583a2c0b3"]}},"value_fingerprint":"1328707783f6"},"B":{"key":"B/C12/E11","direction":["B/C12/c_signal","B/C12/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C12/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1947,1947],"byte_range":[268785,270383],"five":[1598,1,0,0,"0946368b8797"]},"payload":{"lines":[1947,1947],"byte_range":[268853,270380],"five":[1527,0,0,0,"37ced2dd7d06"]}},"value_fingerprint":"1328707783f6"},"aligned":{"case":"C12","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/c_signal","C12/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C12.E12": {"A":{"key":"A/C12/E12","direction":["A/C12/nofile_ulong","A/C12/consumer"],"auxiliary":["A/C12/input/from_uint","A/C12/compare/from_ge_nofile"],"input_keys":["A/C12/input/from_uint","A/C12/compare/from_ge_nofile"],"visited":[["E11","A/C12/nofile_ulong","DEPENDENCY",true],["from_uint","A/C12/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C12/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1660,1660],"byte_range":[216536,218034],"five":[1498,1,0,0,"e4a7d534c3a6"]},"payload":{"lines":[1660,1660],"byte_range":[216551,218033],"five":[1482,0,0,0,"5b7c03faf300"]}},"value_fingerprint":"5a2d34510fbc"},"B":{"key":"B/C12/E12","direction":["B/C12/nofile_ulong","B/C12/consumer"],"auxiliary":["B/C12/case_vector/3","B/C12/predicate/upper_bound"],"input_keys":["B/C12/case_vector/3","B/C12/predicate/upper_bound"],"visited":[["E11","B/C12/nofile_ulong","DEPENDENCY",true],["from_uint","B/C12/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C12/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1948,1948],"byte_range":[270383,272165],"five":[1782,1,0,0,"b42321a6cdfc"]},"payload":{"lines":[1948,1948],"byte_range":[270451,272162],"five":[1711,0,0,0,"124dbed12229"]}},"value_fingerprint":"5a2d34510fbc"},"aligned":{"case":"C12","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C12/nofile_ulong","C12/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":64,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C13.E01": {"A":{"key":"A/C13/E01","direction":["A/C13/k","A/C13/slot"],"auxiliary":["A/C13/input/k"],"input_keys":["A/C13/input/k"],"visited":[["k","A/C13/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1661,1661],"byte_range":[218034,219029],"five":[995,1,0,0,"5605a48ac6f3"]},"payload":{"lines":[1661,1661],"byte_range":[218049,219028],"five":[979,0,0,0,"0fbcd0d669dd"]}},"value_fingerprint":"b34f6df7ae38"},"B":{"key":"B/C13/E01","direction":["B/C13/k","B/C13/slot"],"auxiliary":["B/C13/case_vector/0"],"input_keys":["B/C13/case_vector/0"],"visited":[["k","B/C13/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1949,1949],"byte_range":[272165,273390],"five":[1225,1,0,0,"16af2a7759e0"]},"payload":{"lines":[1949,1949],"byte_range":[272218,273387],"five":[1169,0,0,0,"87d3cced6f3c"]}},"value_fingerprint":"b34f6df7ae38"},"aligned":{"case":"C13","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":12,"index_type":"uint","name":"RLIMIT_MSGQUEUE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q13","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/k","C13/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C13.E02": {"A":{"key":"A/C13/E02","direction":["A/C13/slot","A/C13/initial_cur"],"auxiliary":["A/views/I/12/rlim_cur"],"input_keys":["A/views/I/12/rlim_cur"],"visited":[["E01","A/C13/slot","DEPENDENCY",true],["initial_cur","A/views/I/12/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1662,1662],"byte_range":[219029,220111],"five":[1082,1,0,0,"c7e7706935ec"]},"payload":{"lines":[1662,1662],"byte_range":[219044,220110],"five":[1066,0,0,0,"c7390a905f37"]}},"value_fingerprint":"3ba94b3699df"},"B":{"key":"B/C13/E02","direction":["B/C13/slot","B/C13/initial_cur"],"auxiliary":["B/matrix/I/24"],"input_keys":["B/matrix/I/24"],"visited":[["E01","B/C13/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/24","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1950,1950],"byte_range":[273390,274676],"five":[1286,1,0,0,"31afe9dcb026"]},"payload":{"lines":[1950,1950],"byte_range":[273453,274673],"five":[1220,0,0,0,"df3e79d84951"]}},"value_fingerprint":"3ba94b3699df"},"aligned":{"case":"C13","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q13","Q23","Q28","Q19"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/slot","C13/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C13.E03": {"A":{"key":"A/C13/E03","direction":["A/C13/slot","A/C13/initial_max"],"auxiliary":["A/views/I/12/rlim_max"],"input_keys":["A/views/I/12/rlim_max"],"visited":[["E01","A/C13/slot","DEPENDENCY",true],["initial_max","A/views/I/12/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1663,1663],"byte_range":[220111,221193],"five":[1082,1,0,0,"d5d740802061"]},"payload":{"lines":[1663,1663],"byte_range":[220126,221192],"five":[1066,0,0,0,"e132c4c6b3cb"]}},"value_fingerprint":"f0db747ee076"},"B":{"key":"B/C13/E03","direction":["B/C13/slot","B/C13/initial_max"],"auxiliary":["B/matrix/I/25"],"input_keys":["B/matrix/I/25"],"visited":[["E01","B/C13/slot","DEPENDENCY",true],["initial_max","B/matrix/I/25","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1951,1951],"byte_range":[274676,275962],"five":[1286,1,0,0,"e57c6000c6f0"]},"payload":{"lines":[1951,1951],"byte_range":[274739,275959],"five":[1220,0,0,0,"d866a9f66020"]}},"value_fingerprint":"f0db747ee076"},"aligned":{"case":"C13","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q13","Q23","Q28","Q19"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/slot","C13/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C13.E04": {"A":{"key":"A/C13/E04","direction":["A/C13/t","A/C13/t_signal"],"auxiliary":["A/C13/input/t_signal"],"input_keys":["A/C13/input/t_signal"],"visited":[["t_signal","A/C13/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1664,1664],"byte_range":[221193,222178],"five":[985,1,0,0,"dc1bd4e6549e"]},"payload":{"lines":[1664,1664],"byte_range":[221208,222177],"five":[969,0,0,0,"bc13c716e5fc"]}},"value_fingerprint":"87cca0b43146"},"B":{"key":"B/C13/E04","direction":["B/C13/t","B/C13/t_signal"],"auxiliary":["B/C13/case_vector/1"],"input_keys":["B/C13/case_vector/1"],"visited":[["t_signal","B/C13/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1952,1952],"byte_range":[275962,277156],"five":[1194,1,0,0,"c38d5ee732a9"]},"payload":{"lines":[1952,1952],"byte_range":[276019,277153],"five":[1134,0,0,0,"4a92108931b3"]}},"value_fingerprint":"87cca0b43146"},"aligned":{"case":"C13","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C13.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C13/t","C13/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C13.E05": {"A":{"key":"A/C13/E05","direction":["A/C13/c","A/C13/c_signal"],"auxiliary":["A/C13/input/c_signal"],"input_keys":["A/C13/input/c_signal"],"visited":[["c_signal","A/C13/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1665,1665],"byte_range":[222178,223301],"five":[1123,1,0,0,"ea7694741bc9"]},"payload":{"lines":[1665,1665],"byte_range":[222193,223300],"five":[1107,0,0,0,"69ac7e78916b"]}},"value_fingerprint":"42f06689581d"},"B":{"key":"B/C13/E05","direction":["B/C13/c","B/C13/c_signal"],"auxiliary":["B/C13/case_vector/2"],"input_keys":["B/C13/case_vector/2"],"visited":[["c_signal","B/C13/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1953,1953],"byte_range":[277156,278510],"five":[1354,1,0,0,"fba9bd9d1690"]},"payload":{"lines":[1953,1953],"byte_range":[277213,278507],"five":[1294,0,0,0,"b436a08dea88"]}},"value_fingerprint":"42f06689581d"},"aligned":{"case":"C13","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C13.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C13/c","C13/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C13.c"}],"result_events":1,"first_cause":null}}
  "C13.E06": {"A":{"key":"A/C13/E06","direction":["A/C13/t_signal","A/C13/t_cur"],"auxiliary":["A/C13/slot","A/views/I/12/rlim_cur"],"input_keys":["A/views/I/12/rlim_cur"],"visited":[["E04","A/C13/t_signal","DEPENDENCY",true],["E01","A/C13/slot","DEPENDENCY",true],["rlim_cur","A/views/I/12/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1666,1666],"byte_range":[223301,224669],"five":[1368,1,0,0,"3e25fac7f413"]},"payload":{"lines":[1666,1666],"byte_range":[223316,224668],"five":[1352,0,0,0,"cea376a2d919"]}},"value_fingerprint":"2b6484eb4eec"},"B":{"key":"B/C13/E06","direction":["B/C13/t_signal","B/C13/t_cur"],"auxiliary":["B/C13/slot","B/matrix/I/24"],"input_keys":["B/matrix/I/24"],"visited":[["E04","B/C13/t_signal","DEPENDENCY",true],["E01","B/C13/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/24","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1954,1954],"byte_range":[278510,280134],"five":[1624,1,0,0,"55545129683c"]},"payload":{"lines":[1954,1954],"byte_range":[278571,280131],"five":[1560,0,0,0,"f660b1a34c0a"]}},"value_fingerprint":"2b6484eb4eec"},"aligned":{"case":"C13","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q13","Q23","Q19"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/t_signal","C13/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":12,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C13.E07": {"A":{"key":"A/C13/E07","direction":["A/C13/t_signal","A/C13/t_max"],"auxiliary":["A/C13/slot","A/views/I/12/rlim_max"],"input_keys":["A/views/I/12/rlim_max"],"visited":[["E04","A/C13/t_signal","DEPENDENCY",true],["E01","A/C13/slot","DEPENDENCY",true],["rlim_max","A/views/I/12/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1667,1667],"byte_range":[224669,226045],"five":[1376,1,0,0,"6d4dfa2a067f"]},"payload":{"lines":[1667,1667],"byte_range":[224684,226044],"five":[1360,0,0,0,"1e699dc6b465"]}},"value_fingerprint":"3390c7e8a9a2"},"B":{"key":"B/C13/E07","direction":["B/C13/t_signal","B/C13/t_max"],"auxiliary":["B/C13/slot","B/matrix/I/25"],"input_keys":["B/matrix/I/25"],"visited":[["E04","B/C13/t_signal","DEPENDENCY",true],["E01","B/C13/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/25","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1955,1955],"byte_range":[280134,281766],"five":[1632,1,0,0,"9d9b7ef1e20e"]},"payload":{"lines":[1955,1955],"byte_range":[280195,281763],"five":[1568,0,0,0,"26344b4dd26c"]}},"value_fingerprint":"3390c7e8a9a2"},"aligned":{"case":"C13","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q13","Q23","Q19"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/t_signal","C13/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":12,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C13.E08": {"A":{"key":"A/C13/E08","direction":["A/C13/c_signal","A/C13/c_cur"],"auxiliary":["A/C13/slot","A/views/I/12/rlim_cur"],"input_keys":["A/views/I/12/rlim_cur"],"visited":[["E05","A/C13/c_signal","DEPENDENCY",true],["E01","A/C13/slot","DEPENDENCY",true],["rlim_cur","A/views/I/12/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1668,1668],"byte_range":[226045,227443],"five":[1398,1,0,0,"89661b42aee8"]},"payload":{"lines":[1668,1668],"byte_range":[226060,227442],"five":[1382,0,0,0,"abc1a96fb16b"]}},"value_fingerprint":"0285813a3abe"},"B":{"key":"B/C13/E08","direction":["B/C13/c_signal","B/C13/c_cur"],"auxiliary":["B/C13/slot","B/matrix/I/24"],"input_keys":["B/matrix/I/24"],"visited":[["E05","B/C13/c_signal","DEPENDENCY",true],["E01","B/C13/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/24","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1956,1956],"byte_range":[281766,283424],"five":[1658,1,0,0,"099ab6fbacb0"]},"payload":{"lines":[1956,1956],"byte_range":[281827,283421],"five":[1594,0,0,0,"0b2931932057"]}},"value_fingerprint":"0285813a3abe"},"aligned":{"case":"C13","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q13","Q23","Q19"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/c_signal","C13/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":12,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C13.E09": {"A":{"key":"A/C13/E09","direction":["A/C13/c_signal","A/C13/c_max"],"auxiliary":["A/C13/slot","A/views/I/12/rlim_max"],"input_keys":["A/views/I/12/rlim_max"],"visited":[["E05","A/C13/c_signal","DEPENDENCY",true],["E01","A/C13/slot","DEPENDENCY",true],["rlim_max","A/views/I/12/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1669,1669],"byte_range":[227443,228857],"five":[1414,1,0,0,"e20f920478e3"]},"payload":{"lines":[1669,1669],"byte_range":[227458,228856],"five":[1398,0,0,0,"a273bb9cf8ae"]}},"value_fingerprint":"29e9446a70a5"},"B":{"key":"B/C13/E09","direction":["B/C13/c_signal","B/C13/c_max"],"auxiliary":["B/C13/slot","B/matrix/I/25"],"input_keys":["B/matrix/I/25"],"visited":[["E05","B/C13/c_signal","DEPENDENCY",true],["E01","B/C13/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/25","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1957,1957],"byte_range":[283424,285098],"five":[1674,1,0,0,"ff6289677251"]},"payload":{"lines":[1957,1957],"byte_range":[283485,285095],"five":[1610,0,0,0,"4d8a0adc8cff"]}},"value_fingerprint":"29e9446a70a5"},"aligned":{"case":"C13","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q13","Q23","Q19"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/c_signal","C13/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":12,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C13.E10": {"A":{"key":"A/C13/E10","direction":["A/C13/t_signal","A/C13/shared_signal"],"auxiliary":["A/C13/c_signal"],"input_keys":[],"visited":[["E04","A/C13/t_signal","DEPENDENCY",true],["E05","A/C13/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1670,1670],"byte_range":[228857,229889],"five":[1032,1,0,0,"94ac1f64eef8"]},"payload":{"lines":[1670,1670],"byte_range":[228872,229888],"five":[1016,0,0,0,"c198cca24748"]}},"value_fingerprint":"679bb4a4530d"},"B":{"key":"B/C13/E10","direction":["B/C13/t_signal","B/C13/shared_signal"],"auxiliary":["B/C13/c_signal"],"input_keys":[],"visited":[["E04","B/C13/t_signal","DEPENDENCY",true],["E05","B/C13/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1958,1958],"byte_range":[285098,286358],"five":[1260,1,0,0,"8c67a115ca36"]},"payload":{"lines":[1958,1958],"byte_range":[285167,286355],"five":[1188,0,0,0,"32c114aefbfb"]}},"value_fingerprint":"679bb4a4530d"},"aligned":{"case":"C13","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/t_signal","C13/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","I"]}],"result_events":1,"first_cause":null}}
  "C13.E11": {"A":{"key":"A/C13/E11","direction":["A/C13/c_signal","A/C13/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C13/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1671,1671],"byte_range":[229889,231256],"five":[1367,1,0,0,"36fa25e8611c"]},"payload":{"lines":[1671,1671],"byte_range":[229904,231255],"five":[1351,0,0,0,"df61a36f1ff9"]}},"value_fingerprint":"d24dc26fa691"},"B":{"key":"B/C13/E11","direction":["B/C13/c_signal","B/C13/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C13/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1959,1959],"byte_range":[286358,287984],"five":[1626,1,0,0,"c7e7ebff5d8e"]},"payload":{"lines":[1959,1959],"byte_range":[286426,287981],"five":[1555,0,0,0,"76a778e29b13"]}},"value_fingerprint":"d24dc26fa691"},"aligned":{"case":"C13","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/c_signal","C13/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C13.E12": {"A":{"key":"A/C13/E12","direction":["A/C13/nofile_ulong","A/C13/consumer"],"auxiliary":["A/C13/input/from_uint","A/C13/compare/from_ge_nofile"],"input_keys":["A/C13/input/from_uint","A/C13/compare/from_ge_nofile"],"visited":[["E11","A/C13/nofile_ulong","DEPENDENCY",true],["from_uint","A/C13/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C13/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1672,1672],"byte_range":[231256,232758],"five":[1502,1,0,0,"e49d7052e8b6"]},"payload":{"lines":[1672,1672],"byte_range":[231271,232757],"five":[1486,0,0,0,"46f534ae6988"]}},"value_fingerprint":"41e16bbdb7da"},"B":{"key":"B/C13/E12","direction":["B/C13/nofile_ulong","B/C13/consumer"],"auxiliary":["B/C13/case_vector/3","B/C13/predicate/upper_bound"],"input_keys":["B/C13/case_vector/3","B/C13/predicate/upper_bound"],"visited":[["E11","B/C13/nofile_ulong","DEPENDENCY",true],["from_uint","B/C13/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C13/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1960,1960],"byte_range":[287984,289770],"five":[1786,1,0,0,"f96485bc1df3"]},"payload":{"lines":[1960,1960],"byte_range":[288052,289767],"five":[1715,0,0,0,"a254fa719541"]}},"value_fingerprint":"41e16bbdb7da"},"aligned":{"case":"C13","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C13/nofile_ulong","C13/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":1024,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C14.E01": {"A":{"key":"A/C14/E01","direction":["A/C14/k","A/C14/slot"],"auxiliary":["A/C14/input/k"],"input_keys":["A/C14/input/k"],"visited":[["k","A/C14/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1673,1673],"byte_range":[232758,233745],"five":[987,1,0,0,"415aaf5a1371"]},"payload":{"lines":[1673,1673],"byte_range":[232773,233744],"five":[971,0,0,0,"58712706420c"]}},"value_fingerprint":"99df8e9c882b"},"B":{"key":"B/C14/E01","direction":["B/C14/k","B/C14/slot"],"auxiliary":["B/C14/case_vector/0"],"input_keys":["B/C14/case_vector/0"],"visited":[["k","B/C14/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1961,1961],"byte_range":[289770,290987],"five":[1217,1,0,0,"2e234bf78180"]},"payload":{"lines":[1961,1961],"byte_range":[289823,290984],"five":[1161,0,0,0,"1f96c766ca6e"]}},"value_fingerprint":"99df8e9c882b"},"aligned":{"case":"C14","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":13,"index_type":"uint","name":"RLIMIT_NICE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q14","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/k","C14/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C14.E02": {"A":{"key":"A/C14/E02","direction":["A/C14/slot","A/C14/initial_cur"],"auxiliary":["A/views/I/13/rlim_cur"],"input_keys":["A/views/I/13/rlim_cur"],"visited":[["E01","A/C14/slot","DEPENDENCY",true],["initial_cur","A/views/I/13/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1674,1674],"byte_range":[233745,234835],"five":[1090,1,0,0,"87527d7ccb62"]},"payload":{"lines":[1674,1674],"byte_range":[233760,234834],"five":[1074,0,0,0,"12e603cf90f5"]}},"value_fingerprint":"3f99e36113cb"},"B":{"key":"B/C14/E02","direction":["B/C14/slot","B/C14/initial_cur"],"auxiliary":["B/matrix/I/26"],"input_keys":["B/matrix/I/26"],"visited":[["E01","B/C14/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/26","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1962,1962],"byte_range":[290987,292279],"five":[1292,1,0,0,"8338e7c504ff"]},"payload":{"lines":[1962,1962],"byte_range":[291050,292276],"five":[1226,0,0,0,"e2d949bf5850"]}},"value_fingerprint":"3f99e36113cb"},"aligned":{"case":"C14","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"原始 nice 限额标度","infinite_sentinel":false},"proof_slots":{"actual":["Q14","Q23","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/slot","C14/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C14.E03": {"A":{"key":"A/C14/E03","direction":["A/C14/slot","A/C14/initial_max"],"auxiliary":["A/views/I/13/rlim_max"],"input_keys":["A/views/I/13/rlim_max"],"visited":[["E01","A/C14/slot","DEPENDENCY",true],["initial_max","A/views/I/13/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1675,1675],"byte_range":[234835,235925],"five":[1090,1,0,0,"cf34409eb7f9"]},"payload":{"lines":[1675,1675],"byte_range":[234850,235924],"five":[1074,0,0,0,"e427dd0b4880"]}},"value_fingerprint":"186680fa647c"},"B":{"key":"B/C14/E03","direction":["B/C14/slot","B/C14/initial_max"],"auxiliary":["B/matrix/I/27"],"input_keys":["B/matrix/I/27"],"visited":[["E01","B/C14/slot","DEPENDENCY",true],["initial_max","B/matrix/I/27","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1963,1963],"byte_range":[292279,293571],"five":[1292,1,0,0,"a670c6917d46"]},"payload":{"lines":[1963,1963],"byte_range":[292342,293568],"five":[1226,0,0,0,"0d9a29fb9970"]}},"value_fingerprint":"186680fa647c"},"aligned":{"case":"C14","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"原始 nice 限额标度","infinite_sentinel":false},"proof_slots":{"actual":["Q14","Q23","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/slot","C14/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C14.E04": {"A":{"key":"A/C14/E04","direction":["A/C14/t","A/C14/t_signal"],"auxiliary":["A/C14/input/t_signal"],"input_keys":["A/C14/input/t_signal"],"visited":[["t_signal","A/C14/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1676,1676],"byte_range":[235925,236910],"five":[985,1,0,0,"ce47e02a2d1d"]},"payload":{"lines":[1676,1676],"byte_range":[235940,236909],"five":[969,0,0,0,"d399ecebcdc9"]}},"value_fingerprint":"7173e2d97323"},"B":{"key":"B/C14/E04","direction":["B/C14/t","B/C14/t_signal"],"auxiliary":["B/C14/case_vector/1"],"input_keys":["B/C14/case_vector/1"],"visited":[["t_signal","B/C14/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1964,1964],"byte_range":[293571,294765],"five":[1194,1,0,0,"21bb217e269f"]},"payload":{"lines":[1964,1964],"byte_range":[293628,294762],"five":[1134,0,0,0,"1fcd8582707e"]}},"value_fingerprint":"7173e2d97323"},"aligned":{"case":"C14","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C14.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C14/t","C14/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C14.E05": {"A":{"key":"A/C14/E05","direction":["A/C14/c","A/C14/c_signal"],"auxiliary":["A/C14/input/c_signal"],"input_keys":["A/C14/input/c_signal"],"visited":[["c_signal","A/C14/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1677,1677],"byte_range":[236910,238033],"five":[1123,1,0,0,"b573dc75f9de"]},"payload":{"lines":[1677,1677],"byte_range":[236925,238032],"five":[1107,0,0,0,"b75d4056e97c"]}},"value_fingerprint":"a9590dc58297"},"B":{"key":"B/C14/E05","direction":["B/C14/c","B/C14/c_signal"],"auxiliary":["B/C14/case_vector/2"],"input_keys":["B/C14/case_vector/2"],"visited":[["c_signal","B/C14/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1965,1965],"byte_range":[294765,296119],"five":[1354,1,0,0,"1b76d65eeecf"]},"payload":{"lines":[1965,1965],"byte_range":[294822,296116],"five":[1294,0,0,0,"8919eb89b344"]}},"value_fingerprint":"a9590dc58297"},"aligned":{"case":"C14","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C14.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C14/c","C14/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C14.c"}],"result_events":1,"first_cause":null}}
  "C14.E06": {"A":{"key":"A/C14/E06","direction":["A/C14/t_signal","A/C14/t_cur"],"auxiliary":["A/C14/slot","A/views/V/13/rlim_cur"],"input_keys":["A/views/V/13/rlim_cur"],"visited":[["E04","A/C14/t_signal","DEPENDENCY",true],["E01","A/C14/slot","DEPENDENCY",true],["rlim_cur","A/views/V/13/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1678,1678],"byte_range":[238033,239399],"five":[1366,1,0,0,"d54a2538d87e"]},"payload":{"lines":[1678,1678],"byte_range":[238048,239398],"five":[1350,0,0,0,"596a39dfffa1"]}},"value_fingerprint":"54160e780ef2"},"B":{"key":"B/C14/E06","direction":["B/C14/t_signal","B/C14/t_cur"],"auxiliary":["B/C14/slot","B/matrix/V/26"],"input_keys":["B/matrix/V/26"],"visited":[["E04","B/C14/t_signal","DEPENDENCY",true],["E01","B/C14/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/26","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1966,1966],"byte_range":[296119,297735],"five":[1616,1,0,0,"1ac65c0b6f23"]},"payload":{"lines":[1966,1966],"byte_range":[296180,297732],"five":[1552,0,0,0,"e3c8c543365c"]}},"value_fingerprint":"54160e780ef2"},"aligned":{"case":"C14","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":58,"unit":"原始 nice 限额标度","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/t_signal","C14/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":13,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C14.E07": {"A":{"key":"A/C14/E07","direction":["A/C14/t_signal","A/C14/t_max"],"auxiliary":["A/C14/slot","A/views/V/13/rlim_max"],"input_keys":["A/views/V/13/rlim_max"],"visited":[["E04","A/C14/t_signal","DEPENDENCY",true],["E01","A/C14/slot","DEPENDENCY",true],["rlim_max","A/views/V/13/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1679,1679],"byte_range":[239399,240775],"five":[1376,1,0,0,"0ace1fd50492"]},"payload":{"lines":[1679,1679],"byte_range":[239414,240774],"five":[1360,0,0,0,"4a588e824596"]}},"value_fingerprint":"7d298897aa8d"},"B":{"key":"B/C14/E07","direction":["B/C14/t_signal","B/C14/t_max"],"auxiliary":["B/C14/slot","B/matrix/V/27"],"input_keys":["B/matrix/V/27"],"visited":[["E04","B/C14/t_signal","DEPENDENCY",true],["E01","B/C14/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/27","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1967,1967],"byte_range":[297735,299361],"five":[1626,1,0,0,"76433a8e8894"]},"payload":{"lines":[1967,1967],"byte_range":[297796,299358],"five":[1562,0,0,0,"b350bf3735e8"]}},"value_fingerprint":"7d298897aa8d"},"aligned":{"case":"C14","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":116,"unit":"原始 nice 限额标度","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/t_signal","C14/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":13,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C14.E08": {"A":{"key":"A/C14/E08","direction":["A/C14/c_signal","A/C14/c_cur"],"auxiliary":["A/C14/slot","A/views/I/13/rlim_cur"],"input_keys":["A/views/I/13/rlim_cur"],"visited":[["E05","A/C14/c_signal","DEPENDENCY",true],["E01","A/C14/slot","DEPENDENCY",true],["rlim_cur","A/views/I/13/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1680,1680],"byte_range":[240775,242181],"five":[1406,1,0,0,"f9dad0cb0743"]},"payload":{"lines":[1680,1680],"byte_range":[240790,242180],"five":[1390,0,0,0,"cf9ef4c939e2"]}},"value_fingerprint":"86aed8f8ac84"},"B":{"key":"B/C14/E08","direction":["B/C14/c_signal","B/C14/c_cur"],"auxiliary":["B/C14/slot","B/matrix/I/26"],"input_keys":["B/matrix/I/26"],"visited":[["E05","B/C14/c_signal","DEPENDENCY",true],["E01","B/C14/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/26","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1968,1968],"byte_range":[299361,301025],"five":[1664,1,0,0,"4cf9862db281"]},"payload":{"lines":[1968,1968],"byte_range":[299422,301022],"five":[1600,0,0,0,"e47819adcdbb"]}},"value_fingerprint":"86aed8f8ac84"},"aligned":{"case":"C14","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"原始 nice 限额标度","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q14","Q23"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/c_signal","C14/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":13,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C14.E09": {"A":{"key":"A/C14/E09","direction":["A/C14/c_signal","A/C14/c_max"],"auxiliary":["A/C14/slot","A/views/I/13/rlim_max"],"input_keys":["A/views/I/13/rlim_max"],"visited":[["E05","A/C14/c_signal","DEPENDENCY",true],["E01","A/C14/slot","DEPENDENCY",true],["rlim_max","A/views/I/13/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1681,1681],"byte_range":[242181,243603],"five":[1422,1,0,0,"22ad4f6e5cf5"]},"payload":{"lines":[1681,1681],"byte_range":[242196,243602],"five":[1406,0,0,0,"b71444103291"]}},"value_fingerprint":"1c863e685257"},"B":{"key":"B/C14/E09","direction":["B/C14/c_signal","B/C14/c_max"],"auxiliary":["B/C14/slot","B/matrix/I/27"],"input_keys":["B/matrix/I/27"],"visited":[["E05","B/C14/c_signal","DEPENDENCY",true],["E01","B/C14/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/27","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1969,1969],"byte_range":[301025,302705],"five":[1680,1,0,0,"681a6866545d"]},"payload":{"lines":[1969,1969],"byte_range":[301086,302702],"five":[1616,0,0,0,"7bff9f9bae0b"]}},"value_fingerprint":"1c863e685257"},"aligned":{"case":"C14","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"原始 nice 限额标度","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q14","Q23"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/c_signal","C14/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":13,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C14.E10": {"A":{"key":"A/C14/E10","direction":["A/C14/t_signal","A/C14/shared_signal"],"auxiliary":["A/C14/c_signal"],"input_keys":[],"visited":[["E04","A/C14/t_signal","DEPENDENCY",true],["E05","A/C14/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1682,1682],"byte_range":[243603,244637],"five":[1034,1,0,0,"441898d06bcf"]},"payload":{"lines":[1682,1682],"byte_range":[243618,244636],"five":[1018,0,0,0,"f6f8b9ab7d93"]}},"value_fingerprint":"05c38dee6c9d"},"B":{"key":"B/C14/E10","direction":["B/C14/t_signal","B/C14/shared_signal"],"auxiliary":["B/C14/c_signal"],"input_keys":[],"visited":[["E04","B/C14/t_signal","DEPENDENCY",true],["E05","B/C14/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1970,1970],"byte_range":[302705,303967],"five":[1262,1,0,0,"123bb65137e1"]},"payload":{"lines":[1970,1970],"byte_range":[302774,303964],"five":[1190,0,0,0,"b5f371c55e3d"]}},"value_fingerprint":"05c38dee6c9d"},"aligned":{"case":"C14","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/t_signal","C14/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","I"]}],"result_events":1,"first_cause":null}}
  "C14.E11": {"A":{"key":"A/C14/E11","direction":["A/C14/c_signal","A/C14/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C14/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1683,1683],"byte_range":[244637,246004],"five":[1367,1,0,0,"18ef6ecd38cc"]},"payload":{"lines":[1683,1683],"byte_range":[244652,246003],"five":[1351,0,0,0,"5ff63004ee71"]}},"value_fingerprint":"df611e3c7ea0"},"B":{"key":"B/C14/E11","direction":["B/C14/c_signal","B/C14/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C14/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1971,1971],"byte_range":[303967,305593],"five":[1626,1,0,0,"969bccd40d3b"]},"payload":{"lines":[1971,1971],"byte_range":[304035,305590],"five":[1555,0,0,0,"a524758efa67"]}},"value_fingerprint":"df611e3c7ea0"},"aligned":{"case":"C14","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/c_signal","C14/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C14.E12": {"A":{"key":"A/C14/E12","direction":["A/C14/nofile_ulong","A/C14/consumer"],"auxiliary":["A/C14/input/from_uint","A/C14/compare/from_ge_nofile","A/C14/input/flags","A/C14/call/alloc_fd"],"input_keys":["A/C14/input/from_uint","A/C14/compare/from_ge_nofile","A/C14/input/flags","A/C14/call/alloc_fd"],"visited":[["E11","A/C14/nofile_ulong","DEPENDENCY",true],["from_uint","A/C14/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C14/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C14/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C14/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1684,1684],"byte_range":[246004,247983],"five":[1979,1,0,0,"97c7fd1ab2db"]},"payload":{"lines":[1684,1684],"byte_range":[246019,247982],"five":[1963,0,0,0,"2cd3013efd6d"]}},"value_fingerprint":"fb11e6101cad"},"B":{"key":"B/C14/E12","direction":["B/C14/nofile_ulong","B/C14/consumer"],"auxiliary":["B/C14/case_vector/3","B/C14/predicate/upper_bound","B/C14/case_vector/4","B/C14/call/alloc_fd"],"input_keys":["B/C14/case_vector/3","B/C14/predicate/upper_bound","B/C14/case_vector/4","B/C14/call/alloc_fd"],"visited":[["E11","B/C14/nofile_ulong","DEPENDENCY",true],["from_uint","B/C14/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C14/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C14/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C14/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1972,1972],"byte_range":[305593,307928],"five":[2335,1,0,0,"8d26abf58f18"]},"payload":{"lines":[1972,1972],"byte_range":[305661,307925],"five":[2264,0,0,0,"bf5218afd47f"]}},"value_fingerprint":"fb11e6101cad"},"aligned":{"case":"C14","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[0,1024,1],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C14/nofile_ulong","C14/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":0,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":1024,"end_uint":1024,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[0,1024,1]}],"result_events":1,"first_cause":null}}
  "C15.E01": {"A":{"key":"A/C15/E01","direction":["A/C15/k","A/C15/slot"],"auxiliary":["A/C15/input/k"],"input_keys":["A/C15/input/k"],"visited":[["k","A/C15/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1685,1685],"byte_range":[247983,248974],"five":[991,1,0,0,"8ad8c220648e"]},"payload":{"lines":[1685,1685],"byte_range":[247998,248973],"five":[975,0,0,0,"acba7b4f4759"]}},"value_fingerprint":"440fc4c2919c"},"B":{"key":"B/C15/E01","direction":["B/C15/k","B/C15/slot"],"auxiliary":["B/C15/case_vector/0"],"input_keys":["B/C15/case_vector/0"],"visited":[["k","B/C15/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1973,1973],"byte_range":[307928,309149],"five":[1221,1,0,0,"771ce0c3016e"]},"payload":{"lines":[1973,1973],"byte_range":[307981,309146],"five":[1165,0,0,0,"07500949eb47"]}},"value_fingerprint":"440fc4c2919c"},"aligned":{"case":"C15","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":14,"index_type":"uint","name":"RLIMIT_RTPRIO"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q15","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/k","C15/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C15.E02": {"A":{"key":"A/C15/E02","direction":["A/C15/slot","A/C15/initial_cur"],"auxiliary":["A/views/I/14/rlim_cur"],"input_keys":["A/views/I/14/rlim_cur"],"visited":[["E01","A/C15/slot","DEPENDENCY",true],["initial_cur","A/views/I/14/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1686,1686],"byte_range":[248974,250046],"five":[1072,1,0,0,"63d3b67095fc"]},"payload":{"lines":[1686,1686],"byte_range":[248989,250045],"five":[1056,0,0,0,"fb6de1548a03"]}},"value_fingerprint":"ff916c0d191c"},"B":{"key":"B/C15/E02","direction":["B/C15/slot","B/C15/initial_cur"],"auxiliary":["B/matrix/I/28"],"input_keys":["B/matrix/I/28"],"visited":[["E01","B/C15/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/28","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1974,1974],"byte_range":[309149,310423],"five":[1274,1,0,0,"66c37cfc58fb"]},"payload":{"lines":[1974,1974],"byte_range":[309212,310420],"five":[1208,0,0,0,"c61a4d62285c"]}},"value_fingerprint":"ff916c0d191c"},"aligned":{"case":"C15","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"实时优先级","infinite_sentinel":false},"proof_slots":{"actual":["Q15","Q23","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/slot","C15/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C15.E03": {"A":{"key":"A/C15/E03","direction":["A/C15/slot","A/C15/initial_max"],"auxiliary":["A/views/I/14/rlim_max"],"input_keys":["A/views/I/14/rlim_max"],"visited":[["E01","A/C15/slot","DEPENDENCY",true],["initial_max","A/views/I/14/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1687,1687],"byte_range":[250046,251118],"five":[1072,1,0,0,"7c9de422b304"]},"payload":{"lines":[1687,1687],"byte_range":[250061,251117],"five":[1056,0,0,0,"23489b7f4863"]}},"value_fingerprint":"f5f5b84cca98"},"B":{"key":"B/C15/E03","direction":["B/C15/slot","B/C15/initial_max"],"auxiliary":["B/matrix/I/29"],"input_keys":["B/matrix/I/29"],"visited":[["E01","B/C15/slot","DEPENDENCY",true],["initial_max","B/matrix/I/29","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1975,1975],"byte_range":[310423,311697],"five":[1274,1,0,0,"aec803a64bb3"]},"payload":{"lines":[1975,1975],"byte_range":[310486,311694],"five":[1208,0,0,0,"72e9a5982bc1"]}},"value_fingerprint":"f5f5b84cca98"},"aligned":{"case":"C15","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"实时优先级","infinite_sentinel":false},"proof_slots":{"actual":["Q15","Q23","Q28"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/slot","C15/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C15.E04": {"A":{"key":"A/C15/E04","direction":["A/C15/t","A/C15/t_signal"],"auxiliary":["A/C15/input/t_signal"],"input_keys":["A/C15/input/t_signal"],"visited":[["t_signal","A/C15/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1688,1688],"byte_range":[251118,252103],"five":[985,1,0,0,"43a5abceb059"]},"payload":{"lines":[1688,1688],"byte_range":[251133,252102],"five":[969,0,0,0,"0f791dbba0f7"]}},"value_fingerprint":"e97ee1ed1e62"},"B":{"key":"B/C15/E04","direction":["B/C15/t","B/C15/t_signal"],"auxiliary":["B/C15/case_vector/1"],"input_keys":["B/C15/case_vector/1"],"visited":[["t_signal","B/C15/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1976,1976],"byte_range":[311697,312891],"five":[1194,1,0,0,"d06e33e57880"]},"payload":{"lines":[1976,1976],"byte_range":[311754,312888],"five":[1134,0,0,0,"0b11c03b2860"]}},"value_fingerprint":"e97ee1ed1e62"},"aligned":{"case":"C15","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C15.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C15/t","C15/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C15.E05": {"A":{"key":"A/C15/E05","direction":["A/C15/c","A/C15/c_signal"],"auxiliary":["A/C15/input/c_signal"],"input_keys":["A/C15/input/c_signal"],"visited":[["c_signal","A/C15/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1689,1689],"byte_range":[252103,253226],"five":[1123,1,0,0,"065706f11611"]},"payload":{"lines":[1689,1689],"byte_range":[252118,253225],"five":[1107,0,0,0,"fcd262a6abee"]}},"value_fingerprint":"5bc46b581737"},"B":{"key":"B/C15/E05","direction":["B/C15/c","B/C15/c_signal"],"auxiliary":["B/C15/case_vector/2"],"input_keys":["B/C15/case_vector/2"],"visited":[["c_signal","B/C15/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1977,1977],"byte_range":[312891,314245],"five":[1354,1,0,0,"68f22f979023"]},"payload":{"lines":[1977,1977],"byte_range":[312948,314242],"five":[1294,0,0,0,"ca22f915b2f9"]}},"value_fingerprint":"5bc46b581737"},"aligned":{"case":"C15","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C15.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C15/c","C15/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C15.c"}],"result_events":1,"first_cause":null}}
  "C15.E06": {"A":{"key":"A/C15/E06","direction":["A/C15/t_signal","A/C15/t_cur"],"auxiliary":["A/C15/slot","A/views/I/14/rlim_cur"],"input_keys":["A/views/I/14/rlim_cur"],"visited":[["E04","A/C15/t_signal","DEPENDENCY",true],["E01","A/C15/slot","DEPENDENCY",true],["rlim_cur","A/views/I/14/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1690,1690],"byte_range":[253226,254584],"five":[1358,1,0,0,"21a47fd27cb8"]},"payload":{"lines":[1690,1690],"byte_range":[253241,254583],"five":[1342,0,0,0,"6545621d988d"]}},"value_fingerprint":"6f9627bb937f"},"B":{"key":"B/C15/E06","direction":["B/C15/t_signal","B/C15/t_cur"],"auxiliary":["B/C15/slot","B/matrix/I/28"],"input_keys":["B/matrix/I/28"],"visited":[["E04","B/C15/t_signal","DEPENDENCY",true],["E01","B/C15/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/28","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1978,1978],"byte_range":[314245,315857],"five":[1612,1,0,0,"c5de83824131"]},"payload":{"lines":[1978,1978],"byte_range":[314306,315854],"five":[1548,0,0,0,"7cdaf23d0d96"]}},"value_fingerprint":"6f9627bb937f"},"aligned":{"case":"C15","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"实时优先级","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q15","Q23"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/t_signal","C15/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":14,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C15.E07": {"A":{"key":"A/C15/E07","direction":["A/C15/t_signal","A/C15/t_max"],"auxiliary":["A/C15/slot","A/views/I/14/rlim_max"],"input_keys":["A/views/I/14/rlim_max"],"visited":[["E04","A/C15/t_signal","DEPENDENCY",true],["E01","A/C15/slot","DEPENDENCY",true],["rlim_max","A/views/I/14/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1691,1691],"byte_range":[254584,255950],"five":[1366,1,0,0,"403e65ed2221"]},"payload":{"lines":[1691,1691],"byte_range":[254599,255949],"five":[1350,0,0,0,"5e667d871488"]}},"value_fingerprint":"ce7cc730b2dc"},"B":{"key":"B/C15/E07","direction":["B/C15/t_signal","B/C15/t_max"],"auxiliary":["B/C15/slot","B/matrix/I/29"],"input_keys":["B/matrix/I/29"],"visited":[["E04","B/C15/t_signal","DEPENDENCY",true],["E01","B/C15/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/29","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1979,1979],"byte_range":[315857,317477],"five":[1620,1,0,0,"0c8c7ba61f5c"]},"payload":{"lines":[1979,1979],"byte_range":[315918,317474],"five":[1556,0,0,0,"2bb03ba09793"]}},"value_fingerprint":"ce7cc730b2dc"},"aligned":{"case":"C15","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"实时优先级","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q15","Q23"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/t_signal","C15/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":14,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C15.E08": {"A":{"key":"A/C15/E08","direction":["A/C15/c_signal","A/C15/c_cur"],"auxiliary":["A/C15/slot","A/views/V/14/rlim_cur"],"input_keys":["A/views/V/14/rlim_cur"],"visited":[["E05","A/C15/c_signal","DEPENDENCY",true],["E01","A/C15/slot","DEPENDENCY",true],["rlim_cur","A/views/V/14/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1692,1692],"byte_range":[255950,257328],"five":[1378,1,0,0,"2af64191e1b2"]},"payload":{"lines":[1692,1692],"byte_range":[255965,257327],"five":[1362,0,0,0,"1de74b5d445b"]}},"value_fingerprint":"6e8635dfeaed"},"B":{"key":"B/C15/E08","direction":["B/C15/c_signal","B/C15/c_cur"],"auxiliary":["B/C15/slot","B/matrix/V/28"],"input_keys":["B/matrix/V/28"],"visited":[["E05","B/C15/c_signal","DEPENDENCY",true],["E01","B/C15/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/28","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1980,1980],"byte_range":[317477,319109],"five":[1632,1,0,0,"161e0ca24d9c"]},"payload":{"lines":[1980,1980],"byte_range":[317538,319106],"five":[1568,0,0,0,"550ef8310090"]}},"value_fingerprint":"6e8635dfeaed"},"aligned":{"case":"C15","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":60,"unit":"实时优先级","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/c_signal","C15/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":14,"signal":"V","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C15.E09": {"A":{"key":"A/C15/E09","direction":["A/C15/c_signal","A/C15/c_max"],"auxiliary":["A/C15/slot","A/views/V/14/rlim_max"],"input_keys":["A/views/V/14/rlim_max"],"visited":[["E05","A/C15/c_signal","DEPENDENCY",true],["E01","A/C15/slot","DEPENDENCY",true],["rlim_max","A/views/V/14/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1693,1693],"byte_range":[257328,258724],"five":[1396,1,0,0,"6675cc83f1a8"]},"payload":{"lines":[1693,1693],"byte_range":[257343,258723],"five":[1380,0,0,0,"39e5a056cdd7"]}},"value_fingerprint":"e9525e0722cf"},"B":{"key":"B/C15/E09","direction":["B/C15/c_signal","B/C15/c_max"],"auxiliary":["B/C15/slot","B/matrix/V/29"],"input_keys":["B/matrix/V/29"],"visited":[["E05","B/C15/c_signal","DEPENDENCY",true],["E01","B/C15/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/29","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1981,1981],"byte_range":[319109,320759],"five":[1650,1,0,0,"5c9cf13ee85b"]},"payload":{"lines":[1981,1981],"byte_range":[319170,320756],"five":[1586,0,0,0,"6a90a244e68c"]}},"value_fingerprint":"e9525e0722cf"},"aligned":{"case":"C15","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":120,"unit":"实时优先级","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/c_signal","C15/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":14,"signal":"V","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C15.E10": {"A":{"key":"A/C15/E10","direction":["A/C15/t_signal","A/C15/shared_signal"],"auxiliary":["A/C15/c_signal"],"input_keys":[],"visited":[["E04","A/C15/t_signal","DEPENDENCY",true],["E05","A/C15/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1694,1694],"byte_range":[258724,259758],"five":[1034,1,0,0,"ae94e875ea38"]},"payload":{"lines":[1694,1694],"byte_range":[258739,259757],"five":[1018,0,0,0,"afb4660e7dbc"]}},"value_fingerprint":"91446e74dabd"},"B":{"key":"B/C15/E10","direction":["B/C15/t_signal","B/C15/shared_signal"],"auxiliary":["B/C15/c_signal"],"input_keys":[],"visited":[["E04","B/C15/t_signal","DEPENDENCY",true],["E05","B/C15/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1982,1982],"byte_range":[320759,322021],"five":[1262,1,0,0,"a08dda5ea765"]},"payload":{"lines":[1982,1982],"byte_range":[320828,322018],"five":[1190,0,0,0,"a063f556a52c"]}},"value_fingerprint":"91446e74dabd"},"aligned":{"case":"C15","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/t_signal","C15/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","V"]}],"result_events":1,"first_cause":null}}
  "C15.E11": {"A":{"key":"A/C15/E11","direction":["A/C15/c_signal","A/C15/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C15/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1695,1695],"byte_range":[259758,261103],"five":[1345,1,0,0,"31a02d798e72"]},"payload":{"lines":[1695,1695],"byte_range":[259773,261102],"five":[1329,0,0,0,"7f24068f7473"]}},"value_fingerprint":"42f6916724fc"},"B":{"key":"B/C15/E11","direction":["B/C15/c_signal","B/C15/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C15/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1983,1983],"byte_range":[322021,323619],"five":[1598,1,0,0,"241c39767e7b"]},"payload":{"lines":[1983,1983],"byte_range":[322089,323616],"five":[1527,0,0,0,"3b257a33b209"]}},"value_fingerprint":"42f6916724fc"},"aligned":{"case":"C15","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/c_signal","C15/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C15.E12": {"A":{"key":"A/C15/E12","direction":["A/C15/nofile_ulong","A/C15/consumer"],"auxiliary":["A/C15/input/from_uint","A/C15/compare/from_ge_nofile","A/C15/input/flags","A/C15/call/alloc_fd"],"input_keys":["A/C15/input/from_uint","A/C15/compare/from_ge_nofile","A/C15/input/flags","A/C15/call/alloc_fd"],"visited":[["E11","A/C15/nofile_ulong","DEPENDENCY",true],["from_uint","A/C15/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C15/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C15/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C15/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1696,1696],"byte_range":[261103,263074],"five":[1971,1,0,0,"03c122e0b95f"]},"payload":{"lines":[1696,1696],"byte_range":[261118,263073],"five":[1955,0,0,0,"24089fba44fb"]}},"value_fingerprint":"3532c7b78d7c"},"B":{"key":"B/C15/E12","direction":["B/C15/nofile_ulong","B/C15/consumer"],"auxiliary":["B/C15/case_vector/3","B/C15/predicate/upper_bound","B/C15/case_vector/4","B/C15/call/alloc_fd"],"input_keys":["B/C15/case_vector/3","B/C15/predicate/upper_bound","B/C15/case_vector/4","B/C15/call/alloc_fd"],"visited":[["E11","B/C15/nofile_ulong","DEPENDENCY",true],["from_uint","B/C15/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C15/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C15/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C15/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1984,1984],"byte_range":[323619,325946],"five":[2327,1,0,0,"493fe867e75f"]},"payload":{"lines":[1984,1984],"byte_range":[323687,325943],"five":[2256,0,0,0,"7aac29bbad35"]}},"value_fingerprint":"3532c7b78d7c"},"aligned":{"case":"C15","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[63,64,2],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C15/nofile_ulong","C15/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":63,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":64,"end_uint":64,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[63,64,2]}],"result_events":1,"first_cause":null}}
  "C16.E01": {"A":{"key":"A/C16/E01","direction":["A/C16/k","A/C16/slot"],"auxiliary":["A/C16/input/k"],"input_keys":["A/C16/input/k"],"visited":[["k","A/C16/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1697,1697],"byte_range":[263074,264065],"five":[991,1,0,0,"a56464f3b613"]},"payload":{"lines":[1697,1697],"byte_range":[263089,264064],"five":[975,0,0,0,"b3acb2e5b4ec"]}},"value_fingerprint":"2ff04d1b441c"},"B":{"key":"B/C16/E01","direction":["B/C16/k","B/C16/slot"],"auxiliary":["B/C16/case_vector/0"],"input_keys":["B/C16/case_vector/0"],"visited":[["k","B/C16/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1985,1985],"byte_range":[325946,327167],"five":[1221,1,0,0,"ad3d4ae5262c"]},"payload":{"lines":[1985,1985],"byte_range":[325999,327164],"five":[1165,0,0,0,"05ecd7d8bdf3"]}},"value_fingerprint":"2ff04d1b441c"},"aligned":{"case":"C16","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":15,"index_type":"uint","name":"RLIMIT_RTTIME"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q16","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/k","C16/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C16.E02": {"A":{"key":"A/C16/E02","direction":["A/C16/slot","A/C16/initial_cur"],"auxiliary":["A/views/I/15/rlim_cur"],"input_keys":["A/views/I/15/rlim_cur"],"visited":[["E01","A/C16/slot","DEPENDENCY",true],["initial_cur","A/views/I/15/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1698,1698],"byte_range":[264065,265161],"five":[1096,1,0,0,"9e184d4b3fa5"]},"payload":{"lines":[1698,1698],"byte_range":[264080,265160],"five":[1080,0,0,0,"129a5b14ae15"]}},"value_fingerprint":"7316ac741877"},"B":{"key":"B/C16/E02","direction":["B/C16/slot","B/C16/initial_cur"],"auxiliary":["B/matrix/I/30"],"input_keys":["B/matrix/I/30"],"visited":[["E01","B/C16/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/30","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1986,1986],"byte_range":[327167,328467],"five":[1300,1,0,0,"207c70ebbd25"]},"payload":{"lines":[1986,1986],"byte_range":[327230,328464],"five":[1234,0,0,0,"e0a2cdf88d23"]}},"value_fingerprint":"7316ac741877"},"aligned":{"case":"C16","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"微秒","infinite_sentinel":true},"proof_slots":{"actual":["Q16","Q23","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/slot","C16/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C16.E03": {"A":{"key":"A/C16/E03","direction":["A/C16/slot","A/C16/initial_max"],"auxiliary":["A/views/I/15/rlim_max"],"input_keys":["A/views/I/15/rlim_max"],"visited":[["E01","A/C16/slot","DEPENDENCY",true],["initial_max","A/views/I/15/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1699,1699],"byte_range":[265161,266257],"five":[1096,1,0,0,"3c10e98b426e"]},"payload":{"lines":[1699,1699],"byte_range":[265176,266256],"five":[1080,0,0,0,"84e4a332f5d9"]}},"value_fingerprint":"9171ae692035"},"B":{"key":"B/C16/E03","direction":["B/C16/slot","B/C16/initial_max"],"auxiliary":["B/matrix/I/31"],"input_keys":["B/matrix/I/31"],"visited":[["E01","B/C16/slot","DEPENDENCY",true],["initial_max","B/matrix/I/31","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1987,1987],"byte_range":[328467,329767],"five":[1300,1,0,0,"88091155b9bb"]},"payload":{"lines":[1987,1987],"byte_range":[328530,329764],"five":[1234,0,0,0,"6eb32dd9e7de"]}},"value_fingerprint":"9171ae692035"},"aligned":{"case":"C16","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"微秒","infinite_sentinel":true},"proof_slots":{"actual":["Q16","Q23","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/slot","C16/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C16.E04": {"A":{"key":"A/C16/E04","direction":["A/C16/t","A/C16/t_signal"],"auxiliary":["A/C16/input/t_signal"],"input_keys":["A/C16/input/t_signal"],"visited":[["t_signal","A/C16/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1700,1700],"byte_range":[266257,267242],"five":[985,1,0,0,"7e6fda32ac97"]},"payload":{"lines":[1700,1700],"byte_range":[266272,267241],"five":[969,0,0,0,"279d6f1bfe88"]}},"value_fingerprint":"da7e932bfdef"},"B":{"key":"B/C16/E04","direction":["B/C16/t","B/C16/t_signal"],"auxiliary":["B/C16/case_vector/1"],"input_keys":["B/C16/case_vector/1"],"visited":[["t_signal","B/C16/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1988,1988],"byte_range":[329767,330961],"five":[1194,1,0,0,"6df5cee689aa"]},"payload":{"lines":[1988,1988],"byte_range":[329824,330958],"five":[1134,0,0,0,"f035558a2a8e"]}},"value_fingerprint":"da7e932bfdef"},"aligned":{"case":"C16","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C16.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C16/t","C16/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C16.E05": {"A":{"key":"A/C16/E05","direction":["A/C16/c","A/C16/c_signal"],"auxiliary":["A/C16/input/c_signal"],"input_keys":["A/C16/input/c_signal"],"visited":[["c_signal","A/C16/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1701,1701],"byte_range":[267242,268365],"five":[1123,1,0,0,"6520f8254640"]},"payload":{"lines":[1701,1701],"byte_range":[267257,268364],"five":[1107,0,0,0,"db96bd753eda"]}},"value_fingerprint":"4169c7c87081"},"B":{"key":"B/C16/E05","direction":["B/C16/c","B/C16/c_signal"],"auxiliary":["B/C16/case_vector/2"],"input_keys":["B/C16/case_vector/2"],"visited":[["c_signal","B/C16/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1989,1989],"byte_range":[330961,332315],"five":[1354,1,0,0,"6ef4c1bb4742"]},"payload":{"lines":[1989,1989],"byte_range":[331018,332312],"five":[1294,0,0,0,"680b26230d65"]}},"value_fingerprint":"4169c7c87081"},"aligned":{"case":"C16","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C16.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C16/c","C16/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C16.c"}],"result_events":1,"first_cause":null}}
  "C16.E06": {"A":{"key":"A/C16/E06","direction":["A/C16/t_signal","A/C16/t_cur"],"auxiliary":["A/C16/slot","A/views/V/15/rlim_cur"],"input_keys":["A/views/V/15/rlim_cur"],"visited":[["E04","A/C16/t_signal","DEPENDENCY",true],["E01","A/C16/slot","DEPENDENCY",true],["rlim_cur","A/views/V/15/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1702,1702],"byte_range":[268365,269695],"five":[1330,1,0,0,"61a91c652a04"]},"payload":{"lines":[1702,1702],"byte_range":[268380,269694],"five":[1314,0,0,0,"5af616783422"]}},"value_fingerprint":"b2cd6987046b"},"B":{"key":"B/C16/E06","direction":["B/C16/t_signal","B/C16/t_cur"],"auxiliary":["B/C16/slot","B/matrix/V/30"],"input_keys":["B/matrix/V/30"],"visited":[["E04","B/C16/t_signal","DEPENDENCY",true],["E01","B/C16/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/30","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1990,1990],"byte_range":[332315,333895],"five":[1580,1,0,0,"c49d3a17c791"]},"payload":{"lines":[1990,1990],"byte_range":[332376,333892],"five":[1516,0,0,0,"94958beaf2a1"]}},"value_fingerprint":"b2cd6987046b"},"aligned":{"case":"C16","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":62,"unit":"微秒","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/t_signal","C16/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":15,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C16.E07": {"A":{"key":"A/C16/E07","direction":["A/C16/t_signal","A/C16/t_max"],"auxiliary":["A/C16/slot","A/views/V/15/rlim_max"],"input_keys":["A/views/V/15/rlim_max"],"visited":[["E04","A/C16/t_signal","DEPENDENCY",true],["E01","A/C16/slot","DEPENDENCY",true],["rlim_max","A/views/V/15/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1703,1703],"byte_range":[269695,271035],"five":[1340,1,0,0,"68f20ab485a5"]},"payload":{"lines":[1703,1703],"byte_range":[269710,271034],"five":[1324,0,0,0,"8f8f2d54cd5f"]}},"value_fingerprint":"d17b41c0c8a3"},"B":{"key":"B/C16/E07","direction":["B/C16/t_signal","B/C16/t_max"],"auxiliary":["B/C16/slot","B/matrix/V/31"],"input_keys":["B/matrix/V/31"],"visited":[["E04","B/C16/t_signal","DEPENDENCY",true],["E01","B/C16/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/31","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1991,1991],"byte_range":[333895,335485],"five":[1590,1,0,0,"859fd61cdc9d"]},"payload":{"lines":[1991,1991],"byte_range":[333956,335482],"five":[1526,0,0,0,"4c531b1b5014"]}},"value_fingerprint":"d17b41c0c8a3"},"aligned":{"case":"C16","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":124,"unit":"微秒","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/t_signal","C16/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":15,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C16.E08": {"A":{"key":"A/C16/E08","direction":["A/C16/c_signal","A/C16/c_cur"],"auxiliary":["A/C16/slot","A/views/V/15/rlim_cur"],"input_keys":["A/views/V/15/rlim_cur"],"visited":[["E05","A/C16/c_signal","DEPENDENCY",true],["E01","A/C16/slot","DEPENDENCY",true],["rlim_cur","A/views/V/15/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1704,1704],"byte_range":[271035,272395],"five":[1360,1,0,0,"82127d1965dc"]},"payload":{"lines":[1704,1704],"byte_range":[271050,272394],"five":[1344,0,0,0,"20bed1fe3858"]}},"value_fingerprint":"d33ad8d40f84"},"B":{"key":"B/C16/E08","direction":["B/C16/c_signal","B/C16/c_cur"],"auxiliary":["B/C16/slot","B/matrix/V/30"],"input_keys":["B/matrix/V/30"],"visited":[["E05","B/C16/c_signal","DEPENDENCY",true],["E01","B/C16/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/30","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1992,1992],"byte_range":[335485,337099],"five":[1614,1,0,0,"649994100616"]},"payload":{"lines":[1992,1992],"byte_range":[335546,337096],"five":[1550,0,0,0,"b940463077a1"]}},"value_fingerprint":"d33ad8d40f84"},"aligned":{"case":"C16","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":62,"unit":"微秒","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/c_signal","C16/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":15,"signal":"V","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C16.E09": {"A":{"key":"A/C16/E09","direction":["A/C16/c_signal","A/C16/c_max"],"auxiliary":["A/C16/slot","A/views/V/15/rlim_max"],"input_keys":["A/views/V/15/rlim_max"],"visited":[["E05","A/C16/c_signal","DEPENDENCY",true],["E01","A/C16/slot","DEPENDENCY",true],["rlim_max","A/views/V/15/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1705,1705],"byte_range":[272395,273773],"five":[1378,1,0,0,"26ce57889490"]},"payload":{"lines":[1705,1705],"byte_range":[272410,273772],"five":[1362,0,0,0,"1211e8627792"]}},"value_fingerprint":"c29a298f3148"},"B":{"key":"B/C16/E09","direction":["B/C16/c_signal","B/C16/c_max"],"auxiliary":["B/C16/slot","B/matrix/V/31"],"input_keys":["B/matrix/V/31"],"visited":[["E05","B/C16/c_signal","DEPENDENCY",true],["E01","B/C16/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/31","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1993,1993],"byte_range":[337099,338731],"five":[1632,1,0,0,"50405307cbd0"]},"payload":{"lines":[1993,1993],"byte_range":[337160,338728],"five":[1568,0,0,0,"6b47ea54104c"]}},"value_fingerprint":"c29a298f3148"},"aligned":{"case":"C16","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":124,"unit":"微秒","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/c_signal","C16/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":15,"signal":"V","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C16.E10": {"A":{"key":"A/C16/E10","direction":["A/C16/t_signal","A/C16/shared_signal"],"auxiliary":["A/C16/c_signal"],"input_keys":[],"visited":[["E04","A/C16/t_signal","DEPENDENCY",true],["E05","A/C16/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1706,1706],"byte_range":[273773,274805],"five":[1032,1,0,0,"91012c270647"]},"payload":{"lines":[1706,1706],"byte_range":[273788,274804],"five":[1016,0,0,0,"b64968ffb66a"]}},"value_fingerprint":"38e8d4f3c59e"},"B":{"key":"B/C16/E10","direction":["B/C16/t_signal","B/C16/shared_signal"],"auxiliary":["B/C16/c_signal"],"input_keys":[],"visited":[["E04","B/C16/t_signal","DEPENDENCY",true],["E05","B/C16/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1994,1994],"byte_range":[338731,339991],"five":[1260,1,0,0,"9746e753f215"]},"payload":{"lines":[1994,1994],"byte_range":[338800,339988],"five":[1188,0,0,0,"62f36e3a613c"]}},"value_fingerprint":"38e8d4f3c59e"},"aligned":{"case":"C16","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/t_signal","C16/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","V"]}],"result_events":1,"first_cause":null}}
  "C16.E11": {"A":{"key":"A/C16/E11","direction":["A/C16/c_signal","A/C16/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C16/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1707,1707],"byte_range":[274805,276150],"five":[1345,1,0,0,"337d734a77ec"]},"payload":{"lines":[1707,1707],"byte_range":[274820,276149],"five":[1329,0,0,0,"44f748cf51c6"]}},"value_fingerprint":"8eaeb5fef356"},"B":{"key":"B/C16/E11","direction":["B/C16/c_signal","B/C16/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C16/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1995,1995],"byte_range":[339991,341589],"five":[1598,1,0,0,"c3bbc9e3c105"]},"payload":{"lines":[1995,1995],"byte_range":[340059,341586],"five":[1527,0,0,0,"ae6e3b71f775"]}},"value_fingerprint":"8eaeb5fef356"},"aligned":{"case":"C16","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/c_signal","C16/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C16.E12": {"A":{"key":"A/C16/E12","direction":["A/C16/nofile_ulong","A/C16/consumer"],"auxiliary":["A/C16/input/from_uint","A/C16/compare/from_ge_nofile"],"input_keys":["A/C16/input/from_uint","A/C16/compare/from_ge_nofile"],"visited":[["E11","A/C16/nofile_ulong","DEPENDENCY",true],["from_uint","A/C16/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C16/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1708,1708],"byte_range":[276150,277650],"five":[1500,1,0,0,"b42137a71755"]},"payload":{"lines":[1708,1708],"byte_range":[276165,277649],"five":[1484,0,0,0,"7b47b09d3975"]}},"value_fingerprint":"40db32e9f2a5"},"B":{"key":"B/C16/E12","direction":["B/C16/nofile_ulong","B/C16/consumer"],"auxiliary":["B/C16/case_vector/3","B/C16/predicate/upper_bound"],"input_keys":["B/C16/case_vector/3","B/C16/predicate/upper_bound"],"visited":[["E11","B/C16/nofile_ulong","DEPENDENCY",true],["from_uint","B/C16/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C16/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1996,1996],"byte_range":[341589,343373],"five":[1784,1,0,0,"0b32d61986ea"]},"payload":{"lines":[1996,1996],"byte_range":[341657,343370],"five":[1713,0,0,0,"8f48869792e3"]}},"value_fingerprint":"40db32e9f2a5"},"aligned":{"case":"C16","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C16/nofile_ulong","C16/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":4096,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C17.E01": {"A":{"key":"A/C17/E01","direction":["A/C17/k","A/C17/slot"],"auxiliary":["A/C17/input/k"],"input_keys":["A/C17/input/k"],"visited":[["k","A/C17/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1709,1709],"byte_range":[277650,278639],"five":[989,1,0,0,"b8ff89bb7ae1"]},"payload":{"lines":[1709,1709],"byte_range":[277665,278638],"five":[973,0,0,0,"ccda0a2f432b"]}},"value_fingerprint":"53bd6a081bad"},"B":{"key":"B/C17/E01","direction":["B/C17/k","B/C17/slot"],"auxiliary":["B/C17/case_vector/0"],"input_keys":["B/C17/case_vector/0"],"visited":[["k","B/C17/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1997,1997],"byte_range":[343373,344592],"five":[1219,1,0,0,"f08f9d262f4c"]},"payload":{"lines":[1997,1997],"byte_range":[343426,344589],"five":[1163,0,0,0,"e6242d2edb50"]}},"value_fingerprint":"53bd6a081bad"},"aligned":{"case":"C17","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":7,"index_type":"uint","name":"RLIMIT_NOFILE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/k","C17/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C17.E02": {"A":{"key":"A/C17/E02","direction":["A/C17/slot","A/C17/initial_cur"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E01","A/C17/slot","DEPENDENCY",true],["initial_cur","A/views/I/7/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1710,1710],"byte_range":[278639,279720],"five":[1081,1,0,0,"d640e949e7d8"]},"payload":{"lines":[1710,1710],"byte_range":[278654,279719],"five":[1065,0,0,0,"148f7b3b1828"]}},"value_fingerprint":"2653e1274641"},"B":{"key":"B/C17/E02","direction":["B/C17/slot","B/C17/initial_cur"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E01","B/C17/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/14","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1998,1998],"byte_range":[344592,345880],"five":[1288,1,0,0,"32c2d490de5c"]},"payload":{"lines":[1998,1998],"byte_range":[344655,345877],"five":[1222,0,0,0,"1e3305a9142b"]}},"value_fingerprint":"2653e1274641"},"aligned":{"case":"C17","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q26"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/slot","C17/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C17.E03": {"A":{"key":"A/C17/E03","direction":["A/C17/slot","A/C17/initial_max"],"auxiliary":["A/views/I/7/rlim_max"],"input_keys":["A/views/I/7/rlim_max"],"visited":[["E01","A/C17/slot","DEPENDENCY",true],["initial_max","A/views/I/7/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1711,1711],"byte_range":[279720,280801],"five":[1081,1,0,0,"371a18fb202c"]},"payload":{"lines":[1711,1711],"byte_range":[279735,280800],"five":[1065,0,0,0,"413e77489506"]}},"value_fingerprint":"878d1f2a2ffc"},"B":{"key":"B/C17/E03","direction":["B/C17/slot","B/C17/initial_max"],"auxiliary":["B/matrix/I/15"],"input_keys":["B/matrix/I/15"],"visited":[["E01","B/C17/slot","DEPENDENCY",true],["initial_max","B/matrix/I/15","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1999,1999],"byte_range":[345880,347168],"five":[1288,1,0,0,"b5a907522672"]},"payload":{"lines":[1999,1999],"byte_range":[345943,347165],"five":[1222,0,0,0,"9ee0c45efead"]}},"value_fingerprint":"878d1f2a2ffc"},"aligned":{"case":"C17","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4096,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q27"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/slot","C17/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C17.E04": {"A":{"key":"A/C17/E04","direction":["A/C17/t","A/C17/t_signal"],"auxiliary":["A/C17/input/t_signal"],"input_keys":["A/C17/input/t_signal"],"visited":[["t_signal","A/C17/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1712,1712],"byte_range":[280801,281786],"five":[985,1,0,0,"ce42f6688f59"]},"payload":{"lines":[1712,1712],"byte_range":[280816,281785],"five":[969,0,0,0,"515869d16c1f"]}},"value_fingerprint":"c0ea6b6f966f"},"B":{"key":"B/C17/E04","direction":["B/C17/t","B/C17/t_signal"],"auxiliary":["B/C17/case_vector/1"],"input_keys":["B/C17/case_vector/1"],"visited":[["t_signal","B/C17/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2000,2000],"byte_range":[347168,348362],"five":[1194,1,0,0,"e95bb048e22b"]},"payload":{"lines":[2000,2000],"byte_range":[347225,348359],"five":[1134,0,0,0,"fbbbbc48d8fa"]}},"value_fingerprint":"c0ea6b6f966f"},"aligned":{"case":"C17","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C17.t","signal":"Z"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C17/t","C17/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C17.E05": {"A":{"key":"A/C17/E05","direction":["A/C17/c","A/C17/c_signal"],"auxiliary":["A/C17/input/c_signal"],"input_keys":["A/C17/input/c_signal"],"visited":[["c_signal","A/C17/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1713,1713],"byte_range":[281786,282909],"five":[1123,1,0,0,"03457f1ea87c"]},"payload":{"lines":[1713,1713],"byte_range":[281801,282908],"five":[1107,0,0,0,"52ff2c2f2b99"]}},"value_fingerprint":"2752e5f18b85"},"B":{"key":"B/C17/E05","direction":["B/C17/c","B/C17/c_signal"],"auxiliary":["B/C17/case_vector/2"],"input_keys":["B/C17/case_vector/2"],"visited":[["c_signal","B/C17/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2001,2001],"byte_range":[348362,349716],"five":[1354,1,0,0,"e59789c86ea7"]},"payload":{"lines":[2001,2001],"byte_range":[348419,349713],"five":[1294,0,0,0,"c437ddf969ec"]}},"value_fingerprint":"2752e5f18b85"},"aligned":{"case":"C17","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C17.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C17/c","C17/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C17.c"}],"result_events":1,"first_cause":null}}
  "C17.E06": {"A":{"key":"A/C17/E06","direction":["A/C17/t_signal","A/C17/t_cur"],"auxiliary":["A/C17/slot","A/views/Z/7/rlim_cur"],"input_keys":["A/views/Z/7/rlim_cur"],"visited":[["E04","A/C17/t_signal","DEPENDENCY",true],["E01","A/C17/slot","DEPENDENCY",true],["rlim_cur","A/views/Z/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1714,1714],"byte_range":[282909,284250],"five":[1341,1,0,0,"9b529f64a5a0"]},"payload":{"lines":[1714,1714],"byte_range":[282924,284249],"five":[1325,0,0,0,"d5aa577fcac6"]}},"value_fingerprint":"df812013ed75"},"B":{"key":"B/C17/E06","direction":["B/C17/t_signal","B/C17/t_cur"],"auxiliary":["B/C17/slot","B/matrix/Z/14"],"input_keys":["B/matrix/Z/14"],"visited":[["E04","B/C17/t_signal","DEPENDENCY",true],["E01","B/C17/slot","DEPENDENCY",true],["rlim_cur","B/matrix/Z/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2002,2002],"byte_range":[349716,351311],"five":[1595,1,0,0,"6286a0866306"]},"payload":{"lines":[2002,2002],"byte_range":[349777,351308],"five":[1531,0,0,0,"1ea707bbe714"]}},"value_fingerprint":"df812013ed75"},"aligned":{"case":"C17","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/t_signal","C17/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"Z","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C17.E07": {"A":{"key":"A/C17/E07","direction":["A/C17/t_signal","A/C17/t_max"],"auxiliary":["A/C17/slot","A/views/Z/7/rlim_max"],"input_keys":["A/views/Z/7/rlim_max"],"visited":[["E04","A/C17/t_signal","DEPENDENCY",true],["E01","A/C17/slot","DEPENDENCY",true],["rlim_max","A/views/Z/7/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1715,1715],"byte_range":[284250,285599],"five":[1349,1,0,0,"272f65d86f03"]},"payload":{"lines":[1715,1715],"byte_range":[284265,285598],"five":[1333,0,0,0,"d85ac393fbe2"]}},"value_fingerprint":"e44f454575ea"},"B":{"key":"B/C17/E07","direction":["B/C17/t_signal","B/C17/t_max"],"auxiliary":["B/C17/slot","B/matrix/Z/15"],"input_keys":["B/matrix/Z/15"],"visited":[["E04","B/C17/t_signal","DEPENDENCY",true],["E01","B/C17/slot","DEPENDENCY",true],["rlim_max","B/matrix/Z/15","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2003,2003],"byte_range":[351311,352914],"five":[1603,1,0,0,"61b7273eead2"]},"payload":{"lines":[2003,2003],"byte_range":[351372,352911],"five":[1539,0,0,0,"255c7567c03f"]}},"value_fingerprint":"e44f454575ea"},"aligned":{"case":"C17","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":7,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/t_signal","C17/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"Z","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C17.E08": {"A":{"key":"A/C17/E08","direction":["A/C17/c_signal","A/C17/c_cur"],"auxiliary":["A/C17/slot","A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C17/c_signal","DEPENDENCY",true],["E01","A/C17/slot","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1716,1716],"byte_range":[285599,286994],"five":[1395,1,0,0,"737e2d228900"]},"payload":{"lines":[1716,1716],"byte_range":[285614,286993],"five":[1379,0,0,0,"99805cddc1f7"]}},"value_fingerprint":"cdc30c3e2c83"},"B":{"key":"B/C17/E08","direction":["B/C17/c_signal","B/C17/c_cur"],"auxiliary":["B/C17/slot","B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C17/c_signal","DEPENDENCY",true],["E01","B/C17/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2004,2004],"byte_range":[352914,354573],"five":[1659,1,0,0,"53f0af09fdc9"]},"payload":{"lines":[2004,2004],"byte_range":[352975,354570],"five":[1595,0,0,0,"681e4fa36a85"]}},"value_fingerprint":"cdc30c3e2c83"},"aligned":{"case":"C17","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q08","Q21","Q26"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/c_signal","C17/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C17.E09": {"A":{"key":"A/C17/E09","direction":["A/C17/c_signal","A/C17/c_max"],"auxiliary":["A/C17/slot","A/views/I/7/rlim_max"],"input_keys":["A/views/I/7/rlim_max"],"visited":[["E05","A/C17/c_signal","DEPENDENCY",true],["E01","A/C17/slot","DEPENDENCY",true],["rlim_max","A/views/I/7/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1717,1717],"byte_range":[286994,288405],"five":[1411,1,0,0,"035ffaa24ee8"]},"payload":{"lines":[1717,1717],"byte_range":[287009,288404],"five":[1395,0,0,0,"50bc4989bf89"]}},"value_fingerprint":"7d09f95b2094"},"B":{"key":"B/C17/E09","direction":["B/C17/c_signal","B/C17/c_max"],"auxiliary":["B/C17/slot","B/matrix/I/15"],"input_keys":["B/matrix/I/15"],"visited":[["E05","B/C17/c_signal","DEPENDENCY",true],["E01","B/C17/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/15","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2005,2005],"byte_range":[354573,356248],"five":[1675,1,0,0,"c3c977543522"]},"payload":{"lines":[2005,2005],"byte_range":[354634,356245],"five":[1611,0,0,0,"dc269e716684"]}},"value_fingerprint":"7d09f95b2094"},"aligned":{"case":"C17","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4096,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q08","Q21","Q27"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/c_signal","C17/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C17.E10": {"A":{"key":"A/C17/E10","direction":["A/C17/t_signal","A/C17/shared_signal"],"auxiliary":["A/C17/c_signal"],"input_keys":[],"visited":[["E04","A/C17/t_signal","DEPENDENCY",true],["E05","A/C17/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1718,1718],"byte_range":[288405,289439],"five":[1034,1,0,0,"c6f75abb6626"]},"payload":{"lines":[1718,1718],"byte_range":[288420,289438],"five":[1018,0,0,0,"f2448af28414"]}},"value_fingerprint":"7ea8302ddc66"},"B":{"key":"B/C17/E10","direction":["B/C17/t_signal","B/C17/shared_signal"],"auxiliary":["B/C17/c_signal"],"input_keys":[],"visited":[["E04","B/C17/t_signal","DEPENDENCY",true],["E05","B/C17/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[2006,2006],"byte_range":[356248,357510],"five":[1262,1,0,0,"500832cd578f"]},"payload":{"lines":[2006,2006],"byte_range":[356317,357507],"five":[1190,0,0,0,"4e46c0c566a1"]}},"value_fingerprint":"7ea8302ddc66"},"aligned":{"case":"C17","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/t_signal","C17/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["Z","I"]}],"result_events":1,"first_cause":null}}
  "C17.E11": {"A":{"key":"A/C17/E11","direction":["A/C17/c_signal","A/C17/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C17/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1719,1719],"byte_range":[289439,290806],"five":[1367,1,0,0,"924c3bd27954"]},"payload":{"lines":[1719,1719],"byte_range":[289454,290805],"five":[1351,0,0,0,"46bcf64c134b"]}},"value_fingerprint":"a2d320ba58cb"},"B":{"key":"B/C17/E11","direction":["B/C17/c_signal","B/C17/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C17/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2007,2007],"byte_range":[357510,359136],"five":[1626,1,0,0,"f42e9297332e"]},"payload":{"lines":[2007,2007],"byte_range":[357578,359133],"five":[1555,0,0,0,"23cd4fd137da"]}},"value_fingerprint":"a2d320ba58cb"},"aligned":{"case":"C17","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/c_signal","C17/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C17.E12": {"A":{"key":"A/C17/E12","direction":["A/C17/nofile_ulong","A/C17/consumer"],"auxiliary":["A/C17/input/from_uint","A/C17/compare/from_ge_nofile","A/C17/input/flags","A/C17/call/alloc_fd"],"input_keys":["A/C17/input/from_uint","A/C17/compare/from_ge_nofile","A/C17/input/flags","A/C17/call/alloc_fd"],"visited":[["E11","A/C17/nofile_ulong","DEPENDENCY",true],["from_uint","A/C17/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C17/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C17/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C17/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1720,1720],"byte_range":[290806,292785],"five":[1979,1,0,0,"b2be287eab78"]},"payload":{"lines":[1720,1720],"byte_range":[290821,292784],"five":[1963,0,0,0,"251cff272914"]}},"value_fingerprint":"7021d83c394f"},"B":{"key":"B/C17/E12","direction":["B/C17/nofile_ulong","B/C17/consumer"],"auxiliary":["B/C17/case_vector/3","B/C17/predicate/upper_bound","B/C17/case_vector/4","B/C17/call/alloc_fd"],"input_keys":["B/C17/case_vector/3","B/C17/predicate/upper_bound","B/C17/case_vector/4","B/C17/call/alloc_fd"],"visited":[["E11","B/C17/nofile_ulong","DEPENDENCY",true],["from_uint","B/C17/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C17/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C17/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C17/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[2008,2008],"byte_range":[359136,361471],"five":[2335,1,0,0,"59220adf3af9"]},"payload":{"lines":[2008,2008],"byte_range":[359204,361468],"five":[2264,0,0,0,"19095edadc91"]}},"value_fingerprint":"7021d83c394f"},"aligned":{"case":"C17","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[0,1024,1],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C17/nofile_ulong","C17/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":0,"from_type":"uint","from_converted_type":"ulong","nofile":1024,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":1024,"end_uint":1024,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[0,1024,1]}],"result_events":1,"first_cause":null}}
  "C18.E01": {"A":{"key":"A/C18/E01","direction":["A/C18/k","A/C18/slot"],"auxiliary":["A/C18/input/k"],"input_keys":["A/C18/input/k"],"visited":[["k","A/C18/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1721,1721],"byte_range":[292785,293774],"five":[989,1,0,0,"e1e7d8841b93"]},"payload":{"lines":[1721,1721],"byte_range":[292800,293773],"five":[973,0,0,0,"e7cc32e17123"]}},"value_fingerprint":"e80348d2a091"},"B":{"key":"B/C18/E01","direction":["B/C18/k","B/C18/slot"],"auxiliary":["B/C18/case_vector/0"],"input_keys":["B/C18/case_vector/0"],"visited":[["k","B/C18/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2009,2009],"byte_range":[361471,362690],"five":[1219,1,0,0,"42d6639434f6"]},"payload":{"lines":[2009,2009],"byte_range":[361524,362687],"five":[1163,0,0,0,"47627f3cf2c9"]}},"value_fingerprint":"e80348d2a091"},"aligned":{"case":"C18","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":7,"index_type":"uint","name":"RLIMIT_NOFILE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/k","C18/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C18.E02": {"A":{"key":"A/C18/E02","direction":["A/C18/slot","A/C18/initial_cur"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E01","A/C18/slot","DEPENDENCY",true],["initial_cur","A/views/I/7/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1722,1722],"byte_range":[293774,294855],"five":[1081,1,0,0,"d060bc81036b"]},"payload":{"lines":[1722,1722],"byte_range":[293789,294854],"five":[1065,0,0,0,"2e4fb51caadf"]}},"value_fingerprint":"916f1cc52f0e"},"B":{"key":"B/C18/E02","direction":["B/C18/slot","B/C18/initial_cur"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E01","B/C18/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/14","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2010,2010],"byte_range":[362690,363978],"five":[1288,1,0,0,"ce453ec565b7"]},"payload":{"lines":[2010,2010],"byte_range":[362753,363975],"five":[1222,0,0,0,"c217cf8ce764"]}},"value_fingerprint":"916f1cc52f0e"},"aligned":{"case":"C18","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q26"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/slot","C18/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C18.E03": {"A":{"key":"A/C18/E03","direction":["A/C18/slot","A/C18/initial_max"],"auxiliary":["A/views/I/7/rlim_max"],"input_keys":["A/views/I/7/rlim_max"],"visited":[["E01","A/C18/slot","DEPENDENCY",true],["initial_max","A/views/I/7/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1723,1723],"byte_range":[294855,295936],"five":[1081,1,0,0,"861d073b6117"]},"payload":{"lines":[1723,1723],"byte_range":[294870,295935],"five":[1065,0,0,0,"8b8d30ffa7a7"]}},"value_fingerprint":"29f69f25d2e9"},"B":{"key":"B/C18/E03","direction":["B/C18/slot","B/C18/initial_max"],"auxiliary":["B/matrix/I/15"],"input_keys":["B/matrix/I/15"],"visited":[["E01","B/C18/slot","DEPENDENCY",true],["initial_max","B/matrix/I/15","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2011,2011],"byte_range":[363978,365266],"five":[1288,1,0,0,"d6cd3cd42717"]},"payload":{"lines":[2011,2011],"byte_range":[364041,365263],"five":[1222,0,0,0,"9b39f0a48fab"]}},"value_fingerprint":"29f69f25d2e9"},"aligned":{"case":"C18","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4096,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q27"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/slot","C18/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C18.E04": {"A":{"key":"A/C18/E04","direction":["A/C18/t","A/C18/t_signal"],"auxiliary":["A/C18/input/t_signal"],"input_keys":["A/C18/input/t_signal"],"visited":[["t_signal","A/C18/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1724,1724],"byte_range":[295936,296921],"five":[985,1,0,0,"e88642b60c8c"]},"payload":{"lines":[1724,1724],"byte_range":[295951,296920],"five":[969,0,0,0,"eaeb0f17dcc7"]}},"value_fingerprint":"1c29a100bc1e"},"B":{"key":"B/C18/E04","direction":["B/C18/t","B/C18/t_signal"],"auxiliary":["B/C18/case_vector/1"],"input_keys":["B/C18/case_vector/1"],"visited":[["t_signal","B/C18/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2012,2012],"byte_range":[365266,366460],"five":[1194,1,0,0,"f826c2035f5f"]},"payload":{"lines":[2012,2012],"byte_range":[365323,366457],"five":[1134,0,0,0,"a19583ec7344"]}},"value_fingerprint":"1c29a100bc1e"},"aligned":{"case":"C18","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C18.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C18/t","C18/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C18.E05": {"A":{"key":"A/C18/E05","direction":["A/C18/c","A/C18/c_signal"],"auxiliary":["A/C18/input/c_signal"],"input_keys":["A/C18/input/c_signal"],"visited":[["c_signal","A/C18/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1725,1725],"byte_range":[296921,298044],"five":[1123,1,0,0,"44acc2f1e80c"]},"payload":{"lines":[1725,1725],"byte_range":[296936,298043],"five":[1107,0,0,0,"e0fdd05fad63"]}},"value_fingerprint":"0e699dc6fcd8"},"B":{"key":"B/C18/E05","direction":["B/C18/c","B/C18/c_signal"],"auxiliary":["B/C18/case_vector/2"],"input_keys":["B/C18/case_vector/2"],"visited":[["c_signal","B/C18/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2013,2013],"byte_range":[366460,367814],"five":[1354,1,0,0,"3e75b37cf054"]},"payload":{"lines":[2013,2013],"byte_range":[366517,367811],"five":[1294,0,0,0,"3a90eabe7916"]}},"value_fingerprint":"0e699dc6fcd8"},"aligned":{"case":"C18","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C18.c","signal":"Z"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C18/c","C18/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C18.c"}],"result_events":1,"first_cause":null}}
  "C18.E06": {"A":{"key":"A/C18/E06","direction":["A/C18/t_signal","A/C18/t_cur"],"auxiliary":["A/C18/slot","A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E04","A/C18/t_signal","DEPENDENCY",true],["E01","A/C18/slot","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1726,1726],"byte_range":[298044,299409],"five":[1365,1,0,0,"8b5dbe175a98"]},"payload":{"lines":[1726,1726],"byte_range":[298059,299408],"five":[1349,0,0,0,"90a8c3049e47"]}},"value_fingerprint":"fe6ba8d8c8a6"},"B":{"key":"B/C18/E06","direction":["B/C18/t_signal","B/C18/t_cur"],"auxiliary":["B/C18/slot","B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E04","B/C18/t_signal","DEPENDENCY",true],["E01","B/C18/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2014,2014],"byte_range":[367814,369439],"five":[1625,1,0,0,"7b855d547eca"]},"payload":{"lines":[2014,2014],"byte_range":[367875,369436],"five":[1561,0,0,0,"062258e356d9"]}},"value_fingerprint":"fe6ba8d8c8a6"},"aligned":{"case":"C18","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q08","Q21","Q26"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/t_signal","C18/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C18.E07": {"A":{"key":"A/C18/E07","direction":["A/C18/t_signal","A/C18/t_max"],"auxiliary":["A/C18/slot","A/views/I/7/rlim_max"],"input_keys":["A/views/I/7/rlim_max"],"visited":[["E04","A/C18/t_signal","DEPENDENCY",true],["E01","A/C18/slot","DEPENDENCY",true],["rlim_max","A/views/I/7/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1727,1727],"byte_range":[299409,300782],"five":[1373,1,0,0,"96c3e320bdaf"]},"payload":{"lines":[1727,1727],"byte_range":[299424,300781],"five":[1357,0,0,0,"2d23609e0edb"]}},"value_fingerprint":"9d1bda3f9f5d"},"B":{"key":"B/C18/E07","direction":["B/C18/t_signal","B/C18/t_max"],"auxiliary":["B/C18/slot","B/matrix/I/15"],"input_keys":["B/matrix/I/15"],"visited":[["E04","B/C18/t_signal","DEPENDENCY",true],["E01","B/C18/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/15","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2015,2015],"byte_range":[369439,371072],"five":[1633,1,0,0,"c22aa44f4cd7"]},"payload":{"lines":[2015,2015],"byte_range":[369500,371069],"five":[1569,0,0,0,"630661d2d14d"]}},"value_fingerprint":"9d1bda3f9f5d"},"aligned":{"case":"C18","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4096,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q08","Q21","Q27"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/t_signal","C18/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C18.E08": {"A":{"key":"A/C18/E08","direction":["A/C18/c_signal","A/C18/c_cur"],"auxiliary":["A/C18/slot","A/views/Z/7/rlim_cur"],"input_keys":["A/views/Z/7/rlim_cur"],"visited":[["E05","A/C18/c_signal","DEPENDENCY",true],["E01","A/C18/slot","DEPENDENCY",true],["rlim_cur","A/views/Z/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1728,1728],"byte_range":[300782,302153],"five":[1371,1,0,0,"71f495fb2b9c"]},"payload":{"lines":[1728,1728],"byte_range":[300797,302152],"five":[1355,0,0,0,"00a80c0c1b36"]}},"value_fingerprint":"45d0810c0331"},"B":{"key":"B/C18/E08","direction":["B/C18/c_signal","B/C18/c_cur"],"auxiliary":["B/C18/slot","B/matrix/Z/14"],"input_keys":["B/matrix/Z/14"],"visited":[["E05","B/C18/c_signal","DEPENDENCY",true],["E01","B/C18/slot","DEPENDENCY",true],["rlim_cur","B/matrix/Z/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2016,2016],"byte_range":[371072,372701],"five":[1629,1,0,0,"0dc038c252c1"]},"payload":{"lines":[2016,2016],"byte_range":[371133,372698],"five":[1565,0,0,0,"b41ec2cca042"]}},"value_fingerprint":"45d0810c0331"},"aligned":{"case":"C18","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/c_signal","C18/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"Z","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C18.E09": {"A":{"key":"A/C18/E09","direction":["A/C18/c_signal","A/C18/c_max"],"auxiliary":["A/C18/slot","A/views/Z/7/rlim_max"],"input_keys":["A/views/Z/7/rlim_max"],"visited":[["E05","A/C18/c_signal","DEPENDENCY",true],["E01","A/C18/slot","DEPENDENCY",true],["rlim_max","A/views/Z/7/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1729,1729],"byte_range":[302153,303540],"five":[1387,1,0,0,"3ffee7bc42a3"]},"payload":{"lines":[1729,1729],"byte_range":[302168,303539],"five":[1371,0,0,0,"f22cff57e12c"]}},"value_fingerprint":"48559a730cc4"},"B":{"key":"B/C18/E09","direction":["B/C18/c_signal","B/C18/c_max"],"auxiliary":["B/C18/slot","B/matrix/Z/15"],"input_keys":["B/matrix/Z/15"],"visited":[["E05","B/C18/c_signal","DEPENDENCY",true],["E01","B/C18/slot","DEPENDENCY",true],["rlim_max","B/matrix/Z/15","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2017,2017],"byte_range":[372701,374346],"five":[1645,1,0,0,"66b1b6a05fa2"]},"payload":{"lines":[2017,2017],"byte_range":[372762,374343],"five":[1581,0,0,0,"121ae9ae8920"]}},"value_fingerprint":"48559a730cc4"},"aligned":{"case":"C18","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":7,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/c_signal","C18/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"Z","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C18.E10": {"A":{"key":"A/C18/E10","direction":["A/C18/t_signal","A/C18/shared_signal"],"auxiliary":["A/C18/c_signal"],"input_keys":[],"visited":[["E04","A/C18/t_signal","DEPENDENCY",true],["E05","A/C18/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1730,1730],"byte_range":[303540,304574],"five":[1034,1,0,0,"3379d5de8811"]},"payload":{"lines":[1730,1730],"byte_range":[303555,304573],"five":[1018,0,0,0,"62dbaf11e482"]}},"value_fingerprint":"8f2044ac5786"},"B":{"key":"B/C18/E10","direction":["B/C18/t_signal","B/C18/shared_signal"],"auxiliary":["B/C18/c_signal"],"input_keys":[],"visited":[["E04","B/C18/t_signal","DEPENDENCY",true],["E05","B/C18/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[2018,2018],"byte_range":[374346,375608],"five":[1262,1,0,0,"27bf17203343"]},"payload":{"lines":[2018,2018],"byte_range":[374415,375605],"five":[1190,0,0,0,"b87d2619479f"]}},"value_fingerprint":"8f2044ac5786"},"aligned":{"case":"C18","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/t_signal","C18/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","Z"]}],"result_events":1,"first_cause":null}}
  "C18.E11": {"A":{"key":"A/C18/E11","direction":["A/C18/c_signal","A/C18/nofile_ulong"],"auxiliary":["A/views/Z/7/rlim_cur"],"input_keys":["A/views/Z/7/rlim_cur"],"visited":[["E05","A/C18/c_signal","DEPENDENCY",true],["rlim_cur","A/views/Z/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1731,1731],"byte_range":[304574,305917],"five":[1343,1,0,0,"e420eac34187"]},"payload":{"lines":[1731,1731],"byte_range":[304589,305916],"five":[1327,0,0,0,"4cd4c022a794"]}},"value_fingerprint":"96d31b40582a"},"B":{"key":"B/C18/E11","direction":["B/C18/c_signal","B/C18/nofile_ulong"],"auxiliary":["B/matrix/Z/14"],"input_keys":["B/matrix/Z/14"],"visited":[["E05","B/C18/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/Z/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2019,2019],"byte_range":[375608,377204],"five":[1596,1,0,0,"576ba0fa0348"]},"payload":{"lines":[2019,2019],"byte_range":[375676,377201],"five":[1525,0,0,0,"e6128a4e38ce"]}},"value_fingerprint":"96d31b40582a"},"aligned":{"case":"C18","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":0,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/c_signal","C18/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"Z","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C18.E12": {"A":{"key":"A/C18/E12","direction":["A/C18/nofile_ulong","A/C18/consumer"],"auxiliary":["A/C18/input/from_uint","A/C18/compare/from_ge_nofile"],"input_keys":["A/C18/input/from_uint","A/C18/compare/from_ge_nofile"],"visited":[["E11","A/C18/nofile_ulong","DEPENDENCY",true],["from_uint","A/C18/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C18/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1732,1732],"byte_range":[305917,307413],"five":[1496,1,0,0,"fa654208b46e"]},"payload":{"lines":[1732,1732],"byte_range":[305932,307412],"five":[1480,0,0,0,"5db33ff63941"]}},"value_fingerprint":"65dd141ced6b"},"B":{"key":"B/C18/E12","direction":["B/C18/nofile_ulong","B/C18/consumer"],"auxiliary":["B/C18/case_vector/3","B/C18/predicate/upper_bound"],"input_keys":["B/C18/case_vector/3","B/C18/predicate/upper_bound"],"visited":[["E11","B/C18/nofile_ulong","DEPENDENCY",true],["from_uint","B/C18/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C18/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[2020,2020],"byte_range":[377204,378984],"five":[1780,1,0,0,"de891b6cf521"]},"payload":{"lines":[2020,2020],"byte_range":[377272,378981],"five":[1709,0,0,0,"dfb497c3df88"]}},"value_fingerprint":"65dd141ced6b"},"aligned":{"case":"C18","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C18/nofile_ulong","C18/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":0,"from_type":"uint","from_converted_type":"ulong","nofile":0,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C19.E01": {"A":{"key":"A/C19/E01","direction":["A/C19/k","A/C19/slot"],"auxiliary":["A/C19/input/k"],"input_keys":["A/C19/input/k"],"visited":[["k","A/C19/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1733,1733],"byte_range":[307413,308408],"five":[995,1,0,0,"819461dc0b7a"]},"payload":{"lines":[1733,1733],"byte_range":[307428,308407],"five":[979,0,0,0,"da87682d9339"]}},"value_fingerprint":"d95d801b0b25"},"B":{"key":"B/C19/E01","direction":["B/C19/k","B/C19/slot"],"auxiliary":["B/C19/case_vector/0"],"input_keys":["B/C19/case_vector/0"],"visited":[["k","B/C19/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2021,2021],"byte_range":[378984,380209],"five":[1225,1,0,0,"a2345e1aa7f7"]},"payload":{"lines":[2021,2021],"byte_range":[379037,380206],"five":[1169,0,0,0,"ddfc27669149"]}},"value_fingerprint":"d95d801b0b25"},"aligned":{"case":"C19","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":12,"index_type":"uint","name":"RLIMIT_MSGQUEUE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q13","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/k","C19/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C19.E02": {"A":{"key":"A/C19/E02","direction":["A/C19/slot","A/C19/initial_cur"],"auxiliary":["A/views/I/12/rlim_cur"],"input_keys":["A/views/I/12/rlim_cur"],"visited":[["E01","A/C19/slot","DEPENDENCY",true],["initial_cur","A/views/I/12/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1734,1734],"byte_range":[308408,309490],"five":[1082,1,0,0,"63ccfce82323"]},"payload":{"lines":[1734,1734],"byte_range":[308423,309489],"five":[1066,0,0,0,"ce7f949e0beb"]}},"value_fingerprint":"d1656893394a"},"B":{"key":"B/C19/E02","direction":["B/C19/slot","B/C19/initial_cur"],"auxiliary":["B/matrix/I/24"],"input_keys":["B/matrix/I/24"],"visited":[["E01","B/C19/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/24","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2022,2022],"byte_range":[380209,381495],"five":[1286,1,0,0,"c362a4845665"]},"payload":{"lines":[2022,2022],"byte_range":[380272,381492],"five":[1220,0,0,0,"0af16ef2cf7e"]}},"value_fingerprint":"d1656893394a"},"aligned":{"case":"C19","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q13","Q23","Q28","Q19"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/slot","C19/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C19.E03": {"A":{"key":"A/C19/E03","direction":["A/C19/slot","A/C19/initial_max"],"auxiliary":["A/views/I/12/rlim_max"],"input_keys":["A/views/I/12/rlim_max"],"visited":[["E01","A/C19/slot","DEPENDENCY",true],["initial_max","A/views/I/12/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1735,1735],"byte_range":[309490,310572],"five":[1082,1,0,0,"4378e59ba157"]},"payload":{"lines":[1735,1735],"byte_range":[309505,310571],"five":[1066,0,0,0,"dc2d10c27891"]}},"value_fingerprint":"c1c5f487e666"},"B":{"key":"B/C19/E03","direction":["B/C19/slot","B/C19/initial_max"],"auxiliary":["B/matrix/I/25"],"input_keys":["B/matrix/I/25"],"visited":[["E01","B/C19/slot","DEPENDENCY",true],["initial_max","B/matrix/I/25","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2023,2023],"byte_range":[381495,382781],"five":[1286,1,0,0,"cc2c5fcda9bf"]},"payload":{"lines":[2023,2023],"byte_range":[381558,382778],"five":[1220,0,0,0,"245f16105f6a"]}},"value_fingerprint":"c1c5f487e666"},"aligned":{"case":"C19","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q13","Q23","Q28","Q19"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/slot","C19/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C19.E04": {"A":{"key":"A/C19/E04","direction":["A/C19/t","A/C19/t_signal"],"auxiliary":["A/C19/input/t_signal"],"input_keys":["A/C19/input/t_signal"],"visited":[["t_signal","A/C19/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1736,1736],"byte_range":[310572,311557],"five":[985,1,0,0,"c4938b3d1094"]},"payload":{"lines":[1736,1736],"byte_range":[310587,311556],"five":[969,0,0,0,"c30a6ba452bd"]}},"value_fingerprint":"dc93d99278d2"},"B":{"key":"B/C19/E04","direction":["B/C19/t","B/C19/t_signal"],"auxiliary":["B/C19/case_vector/1"],"input_keys":["B/C19/case_vector/1"],"visited":[["t_signal","B/C19/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2024,2024],"byte_range":[382781,383975],"five":[1194,1,0,0,"a3468a012806"]},"payload":{"lines":[2024,2024],"byte_range":[382838,383972],"five":[1134,0,0,0,"d3c0692342c6"]}},"value_fingerprint":"dc93d99278d2"},"aligned":{"case":"C19","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C19.t","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C19/t","C19/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C19.E05": {"A":{"key":"A/C19/E05","direction":["A/C19/c","A/C19/c_signal"],"auxiliary":["A/C19/input/c_signal"],"input_keys":["A/C19/input/c_signal"],"visited":[["c_signal","A/C19/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1737,1737],"byte_range":[311557,312680],"five":[1123,1,0,0,"ab93c638478e"]},"payload":{"lines":[1737,1737],"byte_range":[311572,312679],"five":[1107,0,0,0,"ed35c1689603"]}},"value_fingerprint":"51aef7010de4"},"B":{"key":"B/C19/E05","direction":["B/C19/c","B/C19/c_signal"],"auxiliary":["B/C19/case_vector/2"],"input_keys":["B/C19/case_vector/2"],"visited":[["c_signal","B/C19/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2025,2025],"byte_range":[383975,385329],"five":[1354,1,0,0,"88a6ef5f68c8"]},"payload":{"lines":[2025,2025],"byte_range":[384032,385326],"five":[1294,0,0,0,"eeada381244b"]}},"value_fingerprint":"51aef7010de4"},"aligned":{"case":"C19","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C19.c","signal":"U"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C19/c","C19/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C19.c"}],"result_events":1,"first_cause":null}}
  "C19.E06": {"A":{"key":"A/C19/E06","direction":["A/C19/t_signal","A/C19/t_cur"],"auxiliary":["A/C19/slot","A/views/V/12/rlim_cur"],"input_keys":["A/views/V/12/rlim_cur"],"visited":[["E04","A/C19/t_signal","DEPENDENCY",true],["E01","A/C19/slot","DEPENDENCY",true],["rlim_cur","A/views/V/12/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1738,1738],"byte_range":[312680,314022],"five":[1342,1,0,0,"82ff076aca0c"]},"payload":{"lines":[1738,1738],"byte_range":[312695,314021],"five":[1326,0,0,0,"7fc909311914"]}},"value_fingerprint":"0c3fc8fa2f15"},"B":{"key":"B/C19/E06","direction":["B/C19/t_signal","B/C19/t_cur"],"auxiliary":["B/C19/slot","B/matrix/V/24"],"input_keys":["B/matrix/V/24"],"visited":[["E04","B/C19/t_signal","DEPENDENCY",true],["E01","B/C19/slot","DEPENDENCY",true],["rlim_cur","B/matrix/V/24","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2026,2026],"byte_range":[385329,386921],"five":[1592,1,0,0,"58e3cf228757"]},"payload":{"lines":[2026,2026],"byte_range":[385390,386918],"five":[1528,0,0,0,"93c5344eef7f"]}},"value_fingerprint":"0c3fc8fa2f15"},"aligned":{"case":"C19","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":56,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/t_signal","C19/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":12,"signal":"V","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C19.E07": {"A":{"key":"A/C19/E07","direction":["A/C19/t_signal","A/C19/t_max"],"auxiliary":["A/C19/slot","A/views/V/12/rlim_max"],"input_keys":["A/views/V/12/rlim_max"],"visited":[["E04","A/C19/t_signal","DEPENDENCY",true],["E01","A/C19/slot","DEPENDENCY",true],["rlim_max","A/views/V/12/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1739,1739],"byte_range":[314022,315374],"five":[1352,1,0,0,"f3ada33b1fcc"]},"payload":{"lines":[1739,1739],"byte_range":[314037,315373],"five":[1336,0,0,0,"ffe3693b992a"]}},"value_fingerprint":"a0b08c50e36b"},"B":{"key":"B/C19/E07","direction":["B/C19/t_signal","B/C19/t_max"],"auxiliary":["B/C19/slot","B/matrix/V/25"],"input_keys":["B/matrix/V/25"],"visited":[["E04","B/C19/t_signal","DEPENDENCY",true],["E01","B/C19/slot","DEPENDENCY",true],["rlim_max","B/matrix/V/25","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2027,2027],"byte_range":[386921,388523],"five":[1602,1,0,0,"17df67f40f56"]},"payload":{"lines":[2027,2027],"byte_range":[386982,388520],"five":[1538,0,0,0,"e6b781514f40"]}},"value_fingerprint":"a0b08c50e36b"},"aligned":{"case":"C19","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":112,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/t_signal","C19/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":12,"signal":"V","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C19.E08": {"A":{"key":"A/C19/E08","direction":["A/C19/c_signal","A/C19/c_cur"],"auxiliary":["A/C19/slot","A/views/U/12/rlim_cur"],"input_keys":["A/views/U/12/rlim_cur"],"visited":[["E05","A/C19/c_signal","DEPENDENCY",true],["E01","A/C19/slot","DEPENDENCY",true],["rlim_cur","A/views/U/12/rlim_cur","SINGLE_FIELD",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/views/U/12/rlim_cur","semantic_origin":{"field":"rlim_cur","signal":"U","slot":12},"via":["A/C19/E08"]},"geometry":{"line":{"lines":[1740,1740],"byte_range":[315374,316672],"five":[1298,1,0,0,"f3a1a6c1bd00"]},"payload":{"lines":[1740,1740],"byte_range":[315389,316671],"five":[1282,0,0,0,"64ab40a12622"]}},"value_fingerprint":"7ec6b3f7611c"},"B":{"key":"B/C19/E08","direction":["B/C19/c_signal","B/C19/c_cur"],"auxiliary":["B/C19/slot","B/matrix/U/24"],"input_keys":["B/matrix/U/24"],"visited":[["E05","B/C19/c_signal","DEPENDENCY",true],["E01","B/C19/slot","DEPENDENCY",true],["rlim_cur","B/matrix/U/24","SINGLE_FIELD",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/matrix/U/24","semantic_origin":{"field":"rlim_cur","signal":"U","slot":12},"via":["B/C19/E08"]},"geometry":{"line":{"lines":[2028,2028],"byte_range":[388523,390047],"five":[1524,1,0,0,"e0cd37364ec9"]},"payload":{"lines":[2028,2028],"byte_range":[388584,390044],"five":[1460,0,0,0,"6215a0b18dd8"]}},"value_fingerprint":"7ec6b3f7611c"},"aligned":{"case":"C19","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/c_signal","C19/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",false]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":12,"signal":"U","caller":"rlimit/task_rlimit","model_value_state":"MISSING"}],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"field":"rlim_cur","signal":"U","slot":12},"steps":["C19/E08"]}}}
  "C19.E09": {"A":{"key":"A/C19/E09","direction":["A/C19/c_signal","A/C19/c_max"],"auxiliary":["A/C19/slot","A/views/U/12/rlim_max"],"input_keys":["A/views/U/12/rlim_max"],"visited":[["E05","A/C19/c_signal","DEPENDENCY",true],["E01","A/C19/slot","DEPENDENCY",true],["rlim_max","A/views/U/12/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1741,1741],"byte_range":[316672,318068],"five":[1396,1,0,0,"3450ffdae337"]},"payload":{"lines":[1741,1741],"byte_range":[316687,318067],"five":[1380,0,0,0,"7adc848c051c"]}},"value_fingerprint":"3d3e90cbe698"},"B":{"key":"B/C19/E09","direction":["B/C19/c_signal","B/C19/c_max"],"auxiliary":["B/C19/slot","B/matrix/U/25"],"input_keys":["B/matrix/U/25"],"visited":[["E05","B/C19/c_signal","DEPENDENCY",true],["E01","B/C19/slot","DEPENDENCY",true],["rlim_max","B/matrix/U/25","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2029,2029],"byte_range":[390047,391697],"five":[1650,1,0,0,"445c1a115b50"]},"payload":{"lines":[2029,2029],"byte_range":[390108,391694],"five":[1586,0,0,0,"60d8fa946a41"]}},"value_fingerprint":"3d3e90cbe698"},"aligned":{"case":"C19","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":819200,"unit":"队列字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/c_signal","C19/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":12,"signal":"U","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C19.E10": {"A":{"key":"A/C19/E10","direction":["A/C19/t_signal","A/C19/shared_signal"],"auxiliary":["A/C19/c_signal"],"input_keys":[],"visited":[["E04","A/C19/t_signal","DEPENDENCY",true],["E05","A/C19/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1742,1742],"byte_range":[318068,319102],"five":[1034,1,0,0,"8fbecf1a0684"]},"payload":{"lines":[1742,1742],"byte_range":[318083,319101],"five":[1018,0,0,0,"46629275fbe7"]}},"value_fingerprint":"675d0f97d50b"},"B":{"key":"B/C19/E10","direction":["B/C19/t_signal","B/C19/shared_signal"],"auxiliary":["B/C19/c_signal"],"input_keys":[],"visited":[["E04","B/C19/t_signal","DEPENDENCY",true],["E05","B/C19/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[2030,2030],"byte_range":[391697,392959],"five":[1262,1,0,0,"c1c8d8014b00"]},"payload":{"lines":[2030,2030],"byte_range":[391766,392956],"five":[1190,0,0,0,"c09e103bec63"]}},"value_fingerprint":"675d0f97d50b"},"aligned":{"case":"C19","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/t_signal","C19/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["V","U"]}],"result_events":1,"first_cause":null}}
  "C19.E11": {"A":{"key":"A/C19/E11","direction":["A/C19/c_signal","A/C19/nofile_ulong"],"auxiliary":["A/views/U/7/rlim_cur"],"input_keys":["A/views/U/7/rlim_cur"],"visited":[["E05","A/C19/c_signal","DEPENDENCY",true],["rlim_cur","A/views/U/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1743,1743],"byte_range":[319102,320447],"five":[1345,1,0,0,"b9bb08854041"]},"payload":{"lines":[1743,1743],"byte_range":[319117,320446],"five":[1329,0,0,0,"3e2c972e23f3"]}},"value_fingerprint":"d2729ae42693"},"B":{"key":"B/C19/E11","direction":["B/C19/c_signal","B/C19/nofile_ulong"],"auxiliary":["B/matrix/U/14"],"input_keys":["B/matrix/U/14"],"visited":[["E05","B/C19/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/U/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2031,2031],"byte_range":[392959,394557],"five":[1598,1,0,0,"c13be8b2224b"]},"payload":{"lines":[2031,2031],"byte_range":[393027,394554],"five":[1527,0,0,0,"f10bc8974fdd"]}},"value_fingerprint":"d2729ae42693"},"aligned":{"case":"C19","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/c_signal","C19/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"U","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C19.E12": {"A":{"key":"A/C19/E12","direction":["A/C19/nofile_ulong","A/C19/consumer"],"auxiliary":["A/C19/input/from_uint","A/C19/compare/from_ge_nofile","A/C19/input/flags","A/C19/call/alloc_fd"],"input_keys":["A/C19/input/from_uint","A/C19/compare/from_ge_nofile","A/C19/input/flags","A/C19/call/alloc_fd"],"visited":[["E11","A/C19/nofile_ulong","DEPENDENCY",true],["from_uint","A/C19/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C19/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C19/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C19/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1744,1744],"byte_range":[320447,322418],"five":[1971,1,0,0,"6a996f66ff67"]},"payload":{"lines":[1744,1744],"byte_range":[320462,322417],"five":[1955,0,0,0,"dfde9e0f33d4"]}},"value_fingerprint":"80e51aa35f7f"},"B":{"key":"B/C19/E12","direction":["B/C19/nofile_ulong","B/C19/consumer"],"auxiliary":["B/C19/case_vector/3","B/C19/predicate/upper_bound","B/C19/case_vector/4","B/C19/call/alloc_fd"],"input_keys":["B/C19/case_vector/3","B/C19/predicate/upper_bound","B/C19/case_vector/4","B/C19/call/alloc_fd"],"visited":[["E11","B/C19/nofile_ulong","DEPENDENCY",true],["from_uint","B/C19/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C19/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C19/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C19/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[2032,2032],"byte_range":[394557,396884],"five":[2327,1,0,0,"eccce062537b"]},"payload":{"lines":[2032,2032],"byte_range":[394625,396881],"five":[2256,0,0,0,"6e45db2620c8"]}},"value_fingerprint":"80e51aa35f7f"},"aligned":{"case":"C19","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[63,64,0],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C19/nofile_ulong","C19/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":63,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":64,"end_uint":64,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[63,64,0]}],"result_events":1,"first_cause":null}}
  "C20.E01": {"A":{"key":"A/C20/E01","direction":["A/C20/k","A/C20/slot"],"auxiliary":["A/C20/input/k"],"input_keys":["A/C20/input/k"],"visited":[["k","A/C20/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1745,1745],"byte_range":[322418,323407],"five":[989,1,0,0,"e0ad219b6abf"]},"payload":{"lines":[1745,1745],"byte_range":[322433,323406],"five":[973,0,0,0,"14215fe141a7"]}},"value_fingerprint":"324dcf1f7434"},"B":{"key":"B/C20/E01","direction":["B/C20/k","B/C20/slot"],"auxiliary":["B/C20/case_vector/0"],"input_keys":["B/C20/case_vector/0"],"visited":[["k","B/C20/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2033,2033],"byte_range":[396884,398103],"five":[1219,1,0,0,"4badcf911dfa"]},"payload":{"lines":[2033,2033],"byte_range":[396937,398100],"five":[1163,0,0,0,"c3e398c04936"]}},"value_fingerprint":"324dcf1f7434"},"aligned":{"case":"C20","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":7,"index_type":"uint","name":"RLIMIT_NOFILE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/k","C20/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C20.E02": {"A":{"key":"A/C20/E02","direction":["A/C20/slot","A/C20/initial_cur"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E01","A/C20/slot","DEPENDENCY",true],["initial_cur","A/views/I/7/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1746,1746],"byte_range":[323407,324488],"five":[1081,1,0,0,"e39d8c1aed55"]},"payload":{"lines":[1746,1746],"byte_range":[323422,324487],"five":[1065,0,0,0,"264b0dffd1e4"]}},"value_fingerprint":"eb0ed3c6837a"},"B":{"key":"B/C20/E02","direction":["B/C20/slot","B/C20/initial_cur"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E01","B/C20/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/14","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2034,2034],"byte_range":[398103,399391],"five":[1288,1,0,0,"015c601e8724"]},"payload":{"lines":[2034,2034],"byte_range":[398166,399388],"five":[1222,0,0,0,"0a422bf44470"]}},"value_fingerprint":"eb0ed3c6837a"},"aligned":{"case":"C20","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q26"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/slot","C20/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C20.E03": {"A":{"key":"A/C20/E03","direction":["A/C20/slot","A/C20/initial_max"],"auxiliary":["A/views/I/7/rlim_max"],"input_keys":["A/views/I/7/rlim_max"],"visited":[["E01","A/C20/slot","DEPENDENCY",true],["initial_max","A/views/I/7/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1747,1747],"byte_range":[324488,325569],"five":[1081,1,0,0,"90eb0a7d8077"]},"payload":{"lines":[1747,1747],"byte_range":[324503,325568],"five":[1065,0,0,0,"fcb185705647"]}},"value_fingerprint":"a98bae3297e0"},"B":{"key":"B/C20/E03","direction":["B/C20/slot","B/C20/initial_max"],"auxiliary":["B/matrix/I/15"],"input_keys":["B/matrix/I/15"],"visited":[["E01","B/C20/slot","DEPENDENCY",true],["initial_max","B/matrix/I/15","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2035,2035],"byte_range":[399391,400679],"five":[1288,1,0,0,"14660ccd4abe"]},"payload":{"lines":[2035,2035],"byte_range":[399454,400676],"five":[1222,0,0,0,"8cdea6e0820e"]}},"value_fingerprint":"a98bae3297e0"},"aligned":{"case":"C20","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4096,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q27"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/slot","C20/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C20.E04": {"A":{"key":"A/C20/E04","direction":["A/C20/t","A/C20/t_signal"],"auxiliary":["A/C20/input/t_signal"],"input_keys":["A/C20/input/t_signal"],"visited":[["t_signal","A/C20/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1748,1748],"byte_range":[325569,326554],"five":[985,1,0,0,"7d23853c574d"]},"payload":{"lines":[1748,1748],"byte_range":[325584,326553],"five":[969,0,0,0,"e39aee162eeb"]}},"value_fingerprint":"7c8aa52586e0"},"B":{"key":"B/C20/E04","direction":["B/C20/t","B/C20/t_signal"],"auxiliary":["B/C20/case_vector/1"],"input_keys":["B/C20/case_vector/1"],"visited":[["t_signal","B/C20/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2036,2036],"byte_range":[400679,401873],"five":[1194,1,0,0,"30f0139261e0"]},"payload":{"lines":[2036,2036],"byte_range":[400736,401870],"five":[1134,0,0,0,"4951841859ce"]}},"value_fingerprint":"7c8aa52586e0"},"aligned":{"case":"C20","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C20.t","signal":"U"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C20/t","C20/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C20.E05": {"A":{"key":"A/C20/E05","direction":["A/C20/c","A/C20/c_signal"],"auxiliary":["A/C20/input/c_signal"],"input_keys":["A/C20/input/c_signal"],"visited":[["c_signal","A/C20/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1749,1749],"byte_range":[326554,327677],"five":[1123,1,0,0,"77f0f97c5e1c"]},"payload":{"lines":[1749,1749],"byte_range":[326569,327676],"five":[1107,0,0,0,"794134c30d52"]}},"value_fingerprint":"15d61420aa5a"},"B":{"key":"B/C20/E05","direction":["B/C20/c","B/C20/c_signal"],"auxiliary":["B/C20/case_vector/2"],"input_keys":["B/C20/case_vector/2"],"visited":[["c_signal","B/C20/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2037,2037],"byte_range":[401873,403227],"five":[1354,1,0,0,"bcd0a8557238"]},"payload":{"lines":[2037,2037],"byte_range":[401930,403224],"five":[1294,0,0,0,"e048419a262d"]}},"value_fingerprint":"15d61420aa5a"},"aligned":{"case":"C20","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C20.c","signal":"U"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C20/c","C20/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C20.c"}],"result_events":1,"first_cause":null}}
  "C20.E06": {"A":{"key":"A/C20/E06","direction":["A/C20/t_signal","A/C20/t_cur"],"auxiliary":["A/C20/slot","A/views/U/7/rlim_cur"],"input_keys":["A/views/U/7/rlim_cur"],"visited":[["E04","A/C20/t_signal","DEPENDENCY",true],["E01","A/C20/slot","DEPENDENCY",true],["rlim_cur","A/views/U/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1750,1750],"byte_range":[327677,329020],"five":[1343,1,0,0,"3124bf984105"]},"payload":{"lines":[1750,1750],"byte_range":[327692,329019],"five":[1327,0,0,0,"6fc71622fd9f"]}},"value_fingerprint":"3d372fda509c"},"B":{"key":"B/C20/E06","direction":["B/C20/t_signal","B/C20/t_cur"],"auxiliary":["B/C20/slot","B/matrix/U/14"],"input_keys":["B/matrix/U/14"],"visited":[["E04","B/C20/t_signal","DEPENDENCY",true],["E01","B/C20/slot","DEPENDENCY",true],["rlim_cur","B/matrix/U/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2038,2038],"byte_range":[403227,404824],"five":[1597,1,0,0,"ca2161a87c4a"]},"payload":{"lines":[2038,2038],"byte_range":[403288,404821],"five":[1533,0,0,0,"d4a8b6b6c182"]}},"value_fingerprint":"3d372fda509c"},"aligned":{"case":"C20","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/t_signal","C20/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"U","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C20.E07": {"A":{"key":"A/C20/E07","direction":["A/C20/t_signal","A/C20/t_max"],"auxiliary":["A/C20/slot","A/views/U/7/rlim_max"],"input_keys":["A/views/U/7/rlim_max"],"visited":[["E04","A/C20/t_signal","DEPENDENCY",true],["E01","A/C20/slot","DEPENDENCY",true],["rlim_max","A/views/U/7/rlim_max","SINGLE_FIELD",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/views/U/7/rlim_max","semantic_origin":{"field":"rlim_max","signal":"U","slot":7},"via":["A/C20/E07"]},"geometry":{"line":{"lines":[1751,1751],"byte_range":[329020,330295],"five":[1275,1,0,0,"d17d3456ba3e"]},"payload":{"lines":[1751,1751],"byte_range":[329035,330294],"five":[1259,0,0,0,"fc6da9e154fb"]}},"value_fingerprint":"7c94860752b1"},"B":{"key":"B/C20/E07","direction":["B/C20/t_signal","B/C20/t_max"],"auxiliary":["B/C20/slot","B/matrix/U/15"],"input_keys":["B/matrix/U/15"],"visited":[["E04","B/C20/t_signal","DEPENDENCY",true],["E01","B/C20/slot","DEPENDENCY",true],["rlim_max","B/matrix/U/15","SINGLE_FIELD",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/matrix/U/15","semantic_origin":{"field":"rlim_max","signal":"U","slot":7},"via":["B/C20/E07"]},"geometry":{"line":{"lines":[2039,2039],"byte_range":[404824,406328],"five":[1504,1,0,0,"049a245dec5e"]},"payload":{"lines":[2039,2039],"byte_range":[404885,406325],"five":[1440,0,0,0,"4661500392bc"]}},"value_fingerprint":"7c94860752b1"},"aligned":{"case":"C20","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/t_signal","C20/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",false]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"U","caller":"task_rlimit_max","model_value_state":"MISSING"}],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"field":"rlim_max","signal":"U","slot":7},"steps":["C20/E07"]}}}
  "C20.E08": {"A":{"key":"A/C20/E08","direction":["A/C20/c_signal","A/C20/c_cur"],"auxiliary":["A/C20/slot","A/views/U/7/rlim_cur"],"input_keys":["A/views/U/7/rlim_cur"],"visited":[["E05","A/C20/c_signal","DEPENDENCY",true],["E01","A/C20/slot","DEPENDENCY",true],["rlim_cur","A/views/U/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1752,1752],"byte_range":[330295,331668],"five":[1373,1,0,0,"ef26078eaba4"]},"payload":{"lines":[1752,1752],"byte_range":[330310,331667],"five":[1357,0,0,0,"0bd382f52d54"]}},"value_fingerprint":"a71e9f5e70ac"},"B":{"key":"B/C20/E08","direction":["B/C20/c_signal","B/C20/c_cur"],"auxiliary":["B/C20/slot","B/matrix/U/14"],"input_keys":["B/matrix/U/14"],"visited":[["E05","B/C20/c_signal","DEPENDENCY",true],["E01","B/C20/slot","DEPENDENCY",true],["rlim_cur","B/matrix/U/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2040,2040],"byte_range":[406328,407959],"five":[1631,1,0,0,"6843b673fa50"]},"payload":{"lines":[2040,2040],"byte_range":[406389,407956],"five":[1567,0,0,0,"2578d1443c75"]}},"value_fingerprint":"a71e9f5e70ac"},"aligned":{"case":"C20","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/c_signal","C20/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"U","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C20.E09": {"A":{"key":"A/C20/E09","direction":["A/C20/c_signal","A/C20/c_max"],"auxiliary":["A/C20/slot","A/views/U/7/rlim_max"],"input_keys":["A/views/U/7/rlim_max"],"visited":[["E05","A/C20/c_signal","DEPENDENCY",true],["E01","A/C20/slot","DEPENDENCY",true],["rlim_max","A/views/U/7/rlim_max","SINGLE_FIELD",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/views/U/7/rlim_max","semantic_origin":{"field":"rlim_max","signal":"U","slot":7},"via":["A/C20/E09"]},"geometry":{"line":{"lines":[1753,1753],"byte_range":[331668,332975],"five":[1307,1,0,0,"16394c29b80f"]},"payload":{"lines":[1753,1753],"byte_range":[331683,332974],"five":[1291,0,0,0,"8ef4ce512605"]}},"value_fingerprint":"51796283bfed"},"B":{"key":"B/C20/E09","direction":["B/C20/c_signal","B/C20/c_max"],"auxiliary":["B/C20/slot","B/matrix/U/15"],"input_keys":["B/matrix/U/15"],"visited":[["E05","B/C20/c_signal","DEPENDENCY",true],["E01","B/C20/slot","DEPENDENCY",true],["rlim_max","B/matrix/U/15","SINGLE_FIELD",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/matrix/U/15","semantic_origin":{"field":"rlim_max","signal":"U","slot":7},"via":["B/C20/E09"]},"geometry":{"line":{"lines":[2041,2041],"byte_range":[407959,409497],"five":[1538,1,0,0,"7c795fdbb16a"]},"payload":{"lines":[2041,2041],"byte_range":[408020,409494],"five":[1474,0,0,0,"f217cabf4ce3"]}},"value_fingerprint":"51796283bfed"},"aligned":{"case":"C20","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/c_signal","C20/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",false]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"U","caller":"rlimit_max/task_rlimit_max","model_value_state":"MISSING"}],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"field":"rlim_max","signal":"U","slot":7},"steps":["C20/E09"]}}}
  "C20.E10": {"A":{"key":"A/C20/E10","direction":["A/C20/t_signal","A/C20/shared_signal"],"auxiliary":["A/C20/c_signal"],"input_keys":[],"visited":[["E04","A/C20/t_signal","DEPENDENCY",true],["E05","A/C20/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1754,1754],"byte_range":[332975,334007],"five":[1032,1,0,0,"ac989e344754"]},"payload":{"lines":[1754,1754],"byte_range":[332990,334006],"five":[1016,0,0,0,"c5a68a330bc5"]}},"value_fingerprint":"c58fa64d08e2"},"B":{"key":"B/C20/E10","direction":["B/C20/t_signal","B/C20/shared_signal"],"auxiliary":["B/C20/c_signal"],"input_keys":[],"visited":[["E04","B/C20/t_signal","DEPENDENCY",true],["E05","B/C20/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[2042,2042],"byte_range":[409497,410757],"five":[1260,1,0,0,"c0e6dbb87ada"]},"payload":{"lines":[2042,2042],"byte_range":[409566,410754],"five":[1188,0,0,0,"b389630bb221"]}},"value_fingerprint":"c58fa64d08e2"},"aligned":{"case":"C20","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":true,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/t_signal","C20/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["U","U"]}],"result_events":1,"first_cause":null}}
  "C20.E11": {"A":{"key":"A/C20/E11","direction":["A/C20/c_signal","A/C20/nofile_ulong"],"auxiliary":["A/views/U/7/rlim_cur"],"input_keys":["A/views/U/7/rlim_cur"],"visited":[["E05","A/C20/c_signal","DEPENDENCY",true],["rlim_cur","A/views/U/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1755,1755],"byte_range":[334007,335352],"five":[1345,1,0,0,"cc244175d8b5"]},"payload":{"lines":[1755,1755],"byte_range":[334022,335351],"five":[1329,0,0,0,"bcab4073bea6"]}},"value_fingerprint":"4d48aa563045"},"B":{"key":"B/C20/E11","direction":["B/C20/c_signal","B/C20/nofile_ulong"],"auxiliary":["B/matrix/U/14"],"input_keys":["B/matrix/U/14"],"visited":[["E05","B/C20/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/U/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2043,2043],"byte_range":[410757,412355],"five":[1598,1,0,0,"8b15920f6a57"]},"payload":{"lines":[2043,2043],"byte_range":[410825,412352],"five":[1527,0,0,0,"b7f2841cce8c"]}},"value_fingerprint":"4d48aa563045"},"aligned":{"case":"C20","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/c_signal","C20/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"U","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C20.E12": {"A":{"key":"A/C20/E12","direction":["A/C20/nofile_ulong","A/C20/consumer"],"auxiliary":["A/C20/input/from_uint","A/C20/compare/from_ge_nofile"],"input_keys":["A/C20/input/from_uint","A/C20/compare/from_ge_nofile"],"visited":[["E11","A/C20/nofile_ulong","DEPENDENCY",true],["from_uint","A/C20/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C20/compare/from_ge_nofile","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[1756,1756],"byte_range":[335352,336850],"five":[1498,1,0,0,"8b209974977a"]},"payload":{"lines":[1756,1756],"byte_range":[335367,336849],"five":[1482,0,0,0,"13bd38586b37"]}},"value_fingerprint":"6fa90d456753"},"B":{"key":"B/C20/E12","direction":["B/C20/nofile_ulong","B/C20/consumer"],"auxiliary":["B/C20/case_vector/3","B/C20/predicate/upper_bound"],"input_keys":["B/C20/case_vector/3","B/C20/predicate/upper_bound"],"visited":[["E11","B/C20/nofile_ulong","DEPENDENCY",true],["from_uint","B/C20/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C20/predicate/upper_bound","SOURCE_BRANCH",true]],"root":null,"geometry":{"line":{"lines":[2044,2044],"byte_range":[412355,414137],"five":[1782,1,0,0,"d7609c657897"]},"payload":{"lines":[2044,2044],"byte_range":[412423,414134],"five":[1711,0,0,0,"3ed065098f18"]}},"value_fingerprint":"6fa90d456753"},"aligned":{"case":"C20","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["flags","call_boundary"],"computed":true,"value":{"type":"int","value":-22,"unit":"负 errno","infinite_sentinel":false},"proof_slots":{"actual":["Q42","Q43"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C20/nofile_ulong","C20/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true]],"ops":[{"action":"COMPARE","from_raw":64,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":true},{"action":"EARLY_RETURN","errno":-22,"type":"int"}],"result_events":1,"first_cause":null}}
  "C21.E01": {"A":{"key":"A/C21/E01","direction":["A/C21/k","A/C21/slot"],"auxiliary":["A/C21/input/k"],"input_keys":["A/C21/input/k"],"visited":[["k","A/C21/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1757,1757],"byte_range":[336850,337837],"five":[987,1,0,0,"3d6363fe35c5"]},"payload":{"lines":[1757,1757],"byte_range":[336865,337836],"five":[971,0,0,0,"0406403d1d6e"]}},"value_fingerprint":"04bb4372cb48"},"B":{"key":"B/C21/E01","direction":["B/C21/k","B/C21/slot"],"auxiliary":["B/C21/case_vector/0"],"input_keys":["B/C21/case_vector/0"],"visited":[["k","B/C21/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2045,2045],"byte_range":[414137,415354],"five":[1217,1,0,0,"0dc2b32be650"]},"payload":{"lines":[2045,2045],"byte_range":[414190,415351],"five":[1161,0,0,0,"147948bd6ba6"]}},"value_fingerprint":"04bb4372cb48"},"aligned":{"case":"C21","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":3,"index_type":"uint","name":"RLIMIT_STACK"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q04","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/k","C21/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C21.E02": {"A":{"key":"A/C21/E02","direction":["A/C21/slot","A/C21/initial_cur"],"auxiliary":["A/views/I/3/rlim_cur"],"input_keys":["A/views/I/3/rlim_cur"],"visited":[["E01","A/C21/slot","DEPENDENCY",true],["initial_cur","A/views/I/3/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1758,1758],"byte_range":[337837,338912],"five":[1075,1,0,0,"61fda2ef6e3b"]},"payload":{"lines":[1758,1758],"byte_range":[337852,338911],"five":[1059,0,0,0,"ed18f0997ee8"]}},"value_fingerprint":"d6b580f36cfd"},"B":{"key":"B/C21/E02","direction":["B/C21/slot","B/C21/initial_cur"],"auxiliary":["B/matrix/I/6"],"input_keys":["B/matrix/I/6"],"visited":[["E01","B/C21/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/6","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2046,2046],"byte_range":[415354,416633],"five":[1279,1,0,0,"838372422e5d"]},"payload":{"lines":[2046,2046],"byte_range":[415417,416630],"five":[1213,0,0,0,"8f1c4995049f"]}},"value_fingerprint":"d6b580f36cfd"},"aligned":{"case":"C21","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q04","Q20","Q28","Q24"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/slot","C21/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C21.E03": {"A":{"key":"A/C21/E03","direction":["A/C21/slot","A/C21/initial_max"],"auxiliary":["A/views/I/3/rlim_max"],"input_keys":["A/views/I/3/rlim_max"],"visited":[["E01","A/C21/slot","DEPENDENCY",true],["initial_max","A/views/I/3/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1759,1759],"byte_range":[338912,340011],"five":[1099,1,0,0,"300df0c6fe0a"]},"payload":{"lines":[1759,1759],"byte_range":[338927,340010],"five":[1083,0,0,0,"62b00adb1c93"]}},"value_fingerprint":"8c262d1f43ae"},"B":{"key":"B/C21/E03","direction":["B/C21/slot","B/C21/initial_max"],"auxiliary":["B/matrix/I/7"],"input_keys":["B/matrix/I/7"],"visited":[["E01","B/C21/slot","DEPENDENCY",true],["initial_max","B/matrix/I/7","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2047,2047],"byte_range":[416633,417936],"five":[1303,1,0,0,"38b0e6b35fac"]},"payload":{"lines":[2047,2047],"byte_range":[416696,417933],"five":[1237,0,0,0,"155fc0882643"]}},"value_fingerprint":"8c262d1f43ae"},"aligned":{"case":"C21","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"栈字节","infinite_sentinel":true},"proof_slots":{"actual":["Q04","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/slot","C21/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C21.E04": {"A":{"key":"A/C21/E04","direction":["A/C21/t","A/C21/t_signal"],"auxiliary":["A/C21/input/t_signal"],"input_keys":["A/C21/input/t_signal"],"visited":[["t_signal","A/C21/input/t_signal","CONTRACT_INPUT",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C21/input/t_signal","semantic_origin":{"input":"t_signal"},"via":["A/C21/E04"]},"geometry":{"line":{"lines":[1760,1760],"byte_range":[340011,340853],"five":[842,1,0,0,"873a172d91e9"]},"payload":{"lines":[1760,1760],"byte_range":[340026,340852],"five":[826,0,0,0,"35e2b772f4df"]}},"value_fingerprint":"bb9aad547b8c"},"B":{"key":"B/C21/E04","direction":["B/C21/t","B/C21/t_signal"],"auxiliary":["B/C21/case_vector/1"],"input_keys":["B/C21/case_vector/1"],"visited":[["t_signal","B/C21/case_vector/1","CONTRACT_INPUT",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C21/case_vector/1","semantic_origin":{"input":"t_signal"},"via":["B/C21/E04"]},"geometry":{"line":{"lines":[2048,2048],"byte_range":[417936,418956],"five":[1020,1,0,0,"c500f622271c"]},"payload":{"lines":[2048,2048],"byte_range":[417993,418953],"five":[960,0,0,0,"eab2d49fd721"]}},"value_fingerprint":"bb9aad547b8c"},"aligned":{"case":"C21","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C21/t","C21/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"t_signal"},"steps":["C21/E04"]}}}
  "C21.E05": {"A":{"key":"A/C21/E05","direction":["A/C21/c","A/C21/c_signal"],"auxiliary":["A/C21/input/c_signal"],"input_keys":["A/C21/input/c_signal"],"visited":[["c_signal","A/C21/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1761,1761],"byte_range":[340853,341976],"five":[1123,1,0,0,"cbff341e8697"]},"payload":{"lines":[1761,1761],"byte_range":[340868,341975],"five":[1107,0,0,0,"3158e88ae56e"]}},"value_fingerprint":"4122ede5b072"},"B":{"key":"B/C21/E05","direction":["B/C21/c","B/C21/c_signal"],"auxiliary":["B/C21/case_vector/2"],"input_keys":["B/C21/case_vector/2"],"visited":[["c_signal","B/C21/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2049,2049],"byte_range":[418956,420310],"five":[1354,1,0,0,"d8c8895dca13"]},"payload":{"lines":[2049,2049],"byte_range":[419013,420307],"five":[1294,0,0,0,"d07ea29bcd23"]}},"value_fingerprint":"4122ede5b072"},"aligned":{"case":"C21","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C21.c","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C21/c","C21/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C21.c"}],"result_events":1,"first_cause":null}}
  "C21.E06": {"A":{"key":"A/C21/E06","direction":["A/C21/t_signal","A/C21/t_cur"],"auxiliary":[],"input_keys":[],"visited":[["E04","A/C21/t_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C21/input/t_signal","semantic_origin":{"input":"t_signal"},"via":["A/C21/E04","A/C21/E06"]},"geometry":{"line":{"lines":[1762,1762],"byte_range":[341976,342850],"five":[874,1,0,0,"55a09868f501"]},"payload":{"lines":[1762,1762],"byte_range":[341991,342849],"five":[858,0,0,0,"a3841b335fd5"]}},"value_fingerprint":"9c54db7aaee7"},"B":{"key":"B/C21/E06","direction":["B/C21/t_signal","B/C21/t_cur"],"auxiliary":[],"input_keys":[],"visited":[["E04","B/C21/t_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C21/case_vector/1","semantic_origin":{"input":"t_signal"},"via":["B/C21/E04","B/C21/E06"]},"geometry":{"line":{"lines":[2050,2050],"byte_range":[420310,421387],"five":[1077,1,0,0,"6cb6000824ce"]},"payload":{"lines":[2050,2050],"byte_range":[420371,421384],"five":[1013,0,0,0,"6bc251f4b05c"]}},"value_fingerprint":"9c54db7aaee7"},"aligned":{"case":"C21","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":["E01","rlim_cur"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/t_signal","C21/t_cur"],"visits":[["E04","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"t_signal"},"steps":["C21/E04","C21/E06"]}}}
  "C21.E07": {"A":{"key":"A/C21/E07","direction":["A/C21/t_signal","A/C21/t_max"],"auxiliary":[],"input_keys":[],"visited":[["E04","A/C21/t_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C21/input/t_signal","semantic_origin":{"input":"t_signal"},"via":["A/C21/E04","A/C21/E07"]},"geometry":{"line":{"lines":[1763,1763],"byte_range":[342850,343728],"five":[878,1,0,0,"92d7d2a2817f"]},"payload":{"lines":[1763,1763],"byte_range":[342865,343727],"five":[862,0,0,0,"cc9219522f6d"]}},"value_fingerprint":"a8d5add3aae3"},"B":{"key":"B/C21/E07","direction":["B/C21/t_signal","B/C21/t_max"],"auxiliary":[],"input_keys":[],"visited":[["E04","B/C21/t_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C21/case_vector/1","semantic_origin":{"input":"t_signal"},"via":["B/C21/E04","B/C21/E07"]},"geometry":{"line":{"lines":[2051,2051],"byte_range":[421387,422468],"five":[1081,1,0,0,"d4302db001b8"]},"payload":{"lines":[2051,2051],"byte_range":[421448,422465],"five":[1017,0,0,0,"5f75d1dfc9d5"]}},"value_fingerprint":"a8d5add3aae3"},"aligned":{"case":"C21","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":["E01","rlim_max"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/t_signal","C21/t_max"],"visits":[["E04","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"t_signal"},"steps":["C21/E04","C21/E07"]}}}
  "C21.E08": {"A":{"key":"A/C21/E08","direction":["A/C21/c_signal","A/C21/c_cur"],"auxiliary":["A/C21/slot","A/views/I/3/rlim_cur"],"input_keys":["A/views/I/3/rlim_cur"],"visited":[["E05","A/C21/c_signal","DEPENDENCY",true],["E01","A/C21/slot","DEPENDENCY",true],["rlim_cur","A/views/I/3/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1764,1764],"byte_range":[343728,345117],"five":[1389,1,0,0,"c83e7b2d07ef"]},"payload":{"lines":[1764,1764],"byte_range":[343743,345116],"five":[1373,0,0,0,"c90600dc44a0"]}},"value_fingerprint":"03b7f7550ca3"},"B":{"key":"B/C21/E08","direction":["B/C21/c_signal","B/C21/c_cur"],"auxiliary":["B/C21/slot","B/matrix/I/6"],"input_keys":["B/matrix/I/6"],"visited":[["E05","B/C21/c_signal","DEPENDENCY",true],["E01","B/C21/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/6","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2052,2052],"byte_range":[422468,424117],"five":[1649,1,0,0,"d8459e52a499"]},"payload":{"lines":[2052,2052],"byte_range":[422529,424114],"five":[1585,0,0,0,"9f98078e2af4"]}},"value_fingerprint":"03b7f7550ca3"},"aligned":{"case":"C21","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38","Q04","Q20","Q24"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/c_signal","C21/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":3,"signal":"I","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C21.E09": {"A":{"key":"A/C21/E09","direction":["A/C21/c_signal","A/C21/c_max"],"auxiliary":["A/C21/slot","A/views/I/3/rlim_max"],"input_keys":["A/views/I/3/rlim_max"],"visited":[["E05","A/C21/c_signal","DEPENDENCY",true],["E01","A/C21/slot","DEPENDENCY",true],["rlim_max","A/views/I/3/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1765,1765],"byte_range":[345117,346546],"five":[1429,1,0,0,"469c139d9362"]},"payload":{"lines":[1765,1765],"byte_range":[345132,346545],"five":[1413,0,0,0,"f47459c33a9b"]}},"value_fingerprint":"97012e214385"},"B":{"key":"B/C21/E09","direction":["B/C21/c_signal","B/C21/c_max"],"auxiliary":["B/C21/slot","B/matrix/I/7"],"input_keys":["B/matrix/I/7"],"visited":[["E05","B/C21/c_signal","DEPENDENCY",true],["E01","B/C21/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/7","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2053,2053],"byte_range":[424117,425806],"five":[1689,1,0,0,"06fb60368cbd"]},"payload":{"lines":[2053,2053],"byte_range":[424178,425803],"five":[1625,0,0,0,"302ec3a0baf5"]}},"value_fingerprint":"97012e214385"},"aligned":{"case":"C21","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"栈字节","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38","Q04","Q20","Q18"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/c_signal","C21/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":3,"signal":"I","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C21.E10": {"A":{"key":"A/C21/E10","direction":["A/C21/t_signal","A/C21/shared_signal"],"auxiliary":[],"input_keys":[],"visited":[["E04","A/C21/t_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C21/input/t_signal","semantic_origin":{"input":"t_signal"},"via":["A/C21/E04","A/C21/E10"]},"geometry":{"line":{"lines":[1766,1766],"byte_range":[346546,347373],"five":[827,1,0,0,"0ef1dc3366b1"]},"payload":{"lines":[1766,1766],"byte_range":[346561,347372],"five":[811,0,0,0,"135b2442fb45"]}},"value_fingerprint":"af384a22475a"},"B":{"key":"B/C21/E10","direction":["B/C21/t_signal","B/C21/shared_signal"],"auxiliary":[],"input_keys":[],"visited":[["E04","B/C21/t_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C21/case_vector/1","semantic_origin":{"input":"t_signal"},"via":["B/C21/E04","B/C21/E10"]},"geometry":{"line":{"lines":[2054,2054],"byte_range":[425806,426826],"five":[1020,1,0,0,"b18489fb73d0"]},"payload":{"lines":[2054,2054],"byte_range":[425875,426823],"five":[948,0,0,0,"f358914e601a"]}},"value_fingerprint":"af384a22475a"},"aligned":{"case":"C21","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":["E05"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/t_signal","C21/shared_signal"],"visits":[["E04","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"t_signal"},"steps":["C21/E04","C21/E10"]}}}
  "C21.E11": {"A":{"key":"A/C21/E11","direction":["A/C21/c_signal","A/C21/nofile_ulong"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E05","A/C21/c_signal","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1767,1767],"byte_range":[347373,348740],"five":[1367,1,0,0,"a4417ae68b07"]},"payload":{"lines":[1767,1767],"byte_range":[347388,348739],"five":[1351,0,0,0,"efa0d422f93d"]}},"value_fingerprint":"c2998b25468a"},"B":{"key":"B/C21/E11","direction":["B/C21/c_signal","B/C21/nofile_ulong"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E05","B/C21/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2055,2055],"byte_range":[426826,428452],"five":[1626,1,0,0,"b122a3d7cdfd"]},"payload":{"lines":[2055,2055],"byte_range":[426894,428449],"five":[1555,0,0,0,"c2627e94f241"]}},"value_fingerprint":"c2998b25468a"},"aligned":{"case":"C21","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38","Q21","Q28","Q26"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/c_signal","C21/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C21.E12": {"A":{"key":"A/C21/E12","direction":["A/C21/nofile_ulong","A/C21/consumer"],"auxiliary":["A/C21/input/from_uint"],"input_keys":["A/C21/input/from_uint"],"visited":[["E11","A/C21/nofile_ulong","DEPENDENCY",true],["from_uint","A/C21/input/from_uint","CONTRACT_INPUT",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C21/input/from_uint","semantic_origin":{"input":"from_uint"},"via":["A/C21/E12"]},"geometry":{"line":{"lines":[1768,1768],"byte_range":[348740,349816],"five":[1076,1,0,0,"c27a44e34c66"]},"payload":{"lines":[1768,1768],"byte_range":[348755,349815],"five":[1060,0,0,0,"e6cbccc4590a"]}},"value_fingerprint":"e9548438bce2"},"B":{"key":"B/C21/E12","direction":["B/C21/nofile_ulong","B/C21/consumer"],"auxiliary":["B/C21/case_vector/3"],"input_keys":["B/C21/case_vector/3"],"visited":[["E11","B/C21/nofile_ulong","DEPENDENCY",true],["from_uint","B/C21/case_vector/3","CONTRACT_INPUT",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C21/case_vector/3","semantic_origin":{"input":"from_uint"},"via":["B/C21/E12"]},"geometry":{"line":{"lines":[2056,2056],"byte_range":[428452,429745],"five":[1293,1,0,0,"8c4e4d64e333"]},"payload":{"lines":[2056,2056],"byte_range":[428520,429742],"five":[1222,0,0,0,"b6d0a6b6f44e"]}},"value_fingerprint":"e9548438bce2"},"aligned":{"case":"C21","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["comparison","flags","call_boundary"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C21/nofile_ulong","C21/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"from_uint"},"steps":["C21/E12"]}}}
  "C22.E01": {"A":{"key":"A/C22/E01","direction":["A/C22/k","A/C22/slot"],"auxiliary":["A/C22/input/k"],"input_keys":["A/C22/input/k"],"visited":[["k","A/C22/input/k","CONTRACT_INPUT",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C22/input/k","semantic_origin":{"input":"k"},"via":["A/C22/E01"]},"geometry":{"line":{"lines":[1769,1769],"byte_range":[349816,350610],"five":[794,1,0,0,"ec267e268c4d"]},"payload":{"lines":[1769,1769],"byte_range":[349831,350609],"five":[778,0,0,0,"9bd3c9c265d8"]}},"value_fingerprint":"971176aa0e10"},"B":{"key":"B/C22/E01","direction":["B/C22/k","B/C22/slot"],"auxiliary":["B/C22/case_vector/0"],"input_keys":["B/C22/case_vector/0"],"visited":[["k","B/C22/case_vector/0","CONTRACT_INPUT",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C22/case_vector/0","semantic_origin":{"input":"k"},"via":["B/C22/E01"]},"geometry":{"line":{"lines":[2057,2057],"byte_range":[429745,430739],"five":[994,1,0,0,"fbe4834af2cb"]},"payload":{"lines":[2057,2057],"byte_range":[429798,430736],"five":[938,0,0,0,"a23389daafe5"]}},"value_fingerprint":"971176aa0e10"},"aligned":{"case":"C22","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/k","C22/slot"],"visits":[["k","CONTRACT_INPUT",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"k"},"steps":["C22/E01"]}}}
  "C22.E02": {"A":{"key":"A/C22/E02","direction":["A/C22/slot","A/C22/initial_cur"],"auxiliary":[],"input_keys":[],"visited":[["E01","A/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C22/input/k","semantic_origin":{"input":"k"},"via":["A/C22/E01","A/C22/E02"]},"geometry":{"line":{"lines":[1770,1770],"byte_range":[350610,351443],"five":[833,1,0,0,"deb9903c895d"]},"payload":{"lines":[1770,1770],"byte_range":[350625,351442],"five":[817,0,0,0,"d3721b7187bf"]}},"value_fingerprint":"d52a367989b2"},"B":{"key":"B/C22/E02","direction":["B/C22/slot","B/C22/initial_cur"],"auxiliary":[],"input_keys":[],"visited":[["E01","B/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C22/case_vector/0","semantic_origin":{"input":"k"},"via":["B/C22/E01","B/C22/E02"]},"geometry":{"line":{"lines":[2058,2058],"byte_range":[430739,431768],"five":[1029,1,0,0,"0f956bb7e81a"]},"payload":{"lines":[2058,2058],"byte_range":[430802,431765],"five":[963,0,0,0,"99e6389ffa35"]}},"value_fingerprint":"d52a367989b2"},"aligned":{"case":"C22","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":["initial_cur"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/slot","C22/initial_cur"],"visits":[["E01","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"k"},"steps":["C22/E01","C22/E02"]}}}
  "C22.E03": {"A":{"key":"A/C22/E03","direction":["A/C22/slot","A/C22/initial_max"],"auxiliary":[],"input_keys":[],"visited":[["E01","A/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C22/input/k","semantic_origin":{"input":"k"},"via":["A/C22/E01","A/C22/E03"]},"geometry":{"line":{"lines":[1771,1771],"byte_range":[351443,352276],"five":[833,1,0,0,"e58ee6734007"]},"payload":{"lines":[1771,1771],"byte_range":[351458,352275],"five":[817,0,0,0,"35d55bc97784"]}},"value_fingerprint":"494c1d3d3339"},"B":{"key":"B/C22/E03","direction":["B/C22/slot","B/C22/initial_max"],"auxiliary":[],"input_keys":[],"visited":[["E01","B/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C22/case_vector/0","semantic_origin":{"input":"k"},"via":["B/C22/E01","B/C22/E03"]},"geometry":{"line":{"lines":[2059,2059],"byte_range":[431768,432797],"five":[1029,1,0,0,"de1b313fbc50"]},"payload":{"lines":[2059,2059],"byte_range":[431831,432794],"five":[963,0,0,0,"ae87411ca231"]}},"value_fingerprint":"494c1d3d3339"},"aligned":{"case":"C22","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":["initial_max"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/slot","C22/initial_max"],"visits":[["E01","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"k"},"steps":["C22/E01","C22/E03"]}}}
  "C22.E04": {"A":{"key":"A/C22/E04","direction":["A/C22/t","A/C22/t_signal"],"auxiliary":["A/C22/input/t_signal"],"input_keys":["A/C22/input/t_signal"],"visited":[["t_signal","A/C22/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1772,1772],"byte_range":[352276,353261],"five":[985,1,0,0,"d8186d60fec8"]},"payload":{"lines":[1772,1772],"byte_range":[352291,353260],"five":[969,0,0,0,"f73fd5a60bbb"]}},"value_fingerprint":"a9bece4656b6"},"B":{"key":"B/C22/E04","direction":["B/C22/t","B/C22/t_signal"],"auxiliary":["B/C22/case_vector/1"],"input_keys":["B/C22/case_vector/1"],"visited":[["t_signal","B/C22/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2060,2060],"byte_range":[432797,433991],"five":[1194,1,0,0,"45b65f98bddb"]},"payload":{"lines":[2060,2060],"byte_range":[432854,433988],"five":[1134,0,0,0,"7f07b0b280c9"]}},"value_fingerprint":"a9bece4656b6"},"aligned":{"case":"C22","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C22.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C22/t","C22/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C22.E05": {"A":{"key":"A/C22/E05","direction":["A/C22/c","A/C22/c_signal"],"auxiliary":["A/C22/input/c_signal"],"input_keys":["A/C22/input/c_signal"],"visited":[["c_signal","A/C22/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1773,1773],"byte_range":[353261,354384],"five":[1123,1,0,0,"57acb7ca6ab6"]},"payload":{"lines":[1773,1773],"byte_range":[353276,354383],"five":[1107,0,0,0,"c1ca51f8aaed"]}},"value_fingerprint":"2ccc01cbc0e4"},"B":{"key":"B/C22/E05","direction":["B/C22/c","B/C22/c_signal"],"auxiliary":["B/C22/case_vector/2"],"input_keys":["B/C22/case_vector/2"],"visited":[["c_signal","B/C22/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2061,2061],"byte_range":[433991,435345],"five":[1354,1,0,0,"8c73318ee458"]},"payload":{"lines":[2061,2061],"byte_range":[434048,435342],"five":[1294,0,0,0,"7ea0b69f8c96"]}},"value_fingerprint":"2ccc01cbc0e4"},"aligned":{"case":"C22","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C22.c","signal":"V"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C22/c","C22/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C22.c"}],"result_events":1,"first_cause":null}}
  "C22.E06": {"A":{"key":"A/C22/E06","direction":["A/C22/t_signal","A/C22/t_cur"],"auxiliary":["A/C22/slot"],"input_keys":[],"visited":[["E04","A/C22/t_signal","DEPENDENCY",true],["E01","A/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C22/input/k","semantic_origin":{"input":"k"},"via":["A/C22/E01","A/C22/E06"]},"geometry":{"line":{"lines":[1774,1774],"byte_range":[354384,355330],"five":[946,1,0,0,"7f00201a2293"]},"payload":{"lines":[1774,1774],"byte_range":[354399,355329],"five":[930,0,0,0,"28e6cc1657c4"]}},"value_fingerprint":"737f9ac07d73"},"B":{"key":"B/C22/E06","direction":["B/C22/t_signal","B/C22/t_cur"],"auxiliary":["B/C22/slot"],"input_keys":[],"visited":[["E04","B/C22/t_signal","DEPENDENCY",true],["E01","B/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C22/case_vector/0","semantic_origin":{"input":"k"},"via":["B/C22/E01","B/C22/E06"]},"geometry":{"line":{"lines":[2062,2062],"byte_range":[435345,436515],"five":[1170,1,0,0,"7252db6c7b15"]},"payload":{"lines":[2062,2062],"byte_range":[435406,436512],"five":[1106,0,0,0,"86ba7c1a1bb9"]}},"value_fingerprint":"737f9ac07d73"},"aligned":{"case":"C22","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":["rlim_cur"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/t_signal","C22/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"k"},"steps":["C22/E01","C22/E06"]}}}
  "C22.E07": {"A":{"key":"A/C22/E07","direction":["A/C22/t_signal","A/C22/t_max"],"auxiliary":["A/C22/slot"],"input_keys":[],"visited":[["E04","A/C22/t_signal","DEPENDENCY",true],["E01","A/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C22/input/k","semantic_origin":{"input":"k"},"via":["A/C22/E01","A/C22/E07"]},"geometry":{"line":{"lines":[1775,1775],"byte_range":[355330,356280],"five":[950,1,0,0,"61c5963afcf5"]},"payload":{"lines":[1775,1775],"byte_range":[355345,356279],"five":[934,0,0,0,"0574202aacc8"]}},"value_fingerprint":"da0a716080ae"},"B":{"key":"B/C22/E07","direction":["B/C22/t_signal","B/C22/t_max"],"auxiliary":["B/C22/slot"],"input_keys":[],"visited":[["E04","B/C22/t_signal","DEPENDENCY",true],["E01","B/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C22/case_vector/0","semantic_origin":{"input":"k"},"via":["B/C22/E01","B/C22/E07"]},"geometry":{"line":{"lines":[2063,2063],"byte_range":[436515,437689],"five":[1174,1,0,0,"62985d0349c0"]},"payload":{"lines":[2063,2063],"byte_range":[436576,437686],"five":[1110,0,0,0,"95b3d2d0223d"]}},"value_fingerprint":"da0a716080ae"},"aligned":{"case":"C22","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":["rlim_max"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/t_signal","C22/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"k"},"steps":["C22/E01","C22/E07"]}}}
  "C22.E08": {"A":{"key":"A/C22/E08","direction":["A/C22/c_signal","A/C22/c_cur"],"auxiliary":["A/C22/slot"],"input_keys":[],"visited":[["E05","A/C22/c_signal","DEPENDENCY",true],["E01","A/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C22/input/k","semantic_origin":{"input":"k"},"via":["A/C22/E01","A/C22/E08"]},"geometry":{"line":{"lines":[1776,1776],"byte_range":[356280,357243],"five":[963,1,0,0,"a066f0c2c93d"]},"payload":{"lines":[1776,1776],"byte_range":[356295,357242],"five":[947,0,0,0,"ef65d5653190"]}},"value_fingerprint":"448152494628"},"B":{"key":"B/C22/E08","direction":["B/C22/c_signal","B/C22/c_cur"],"auxiliary":["B/C22/slot"],"input_keys":[],"visited":[["E05","B/C22/c_signal","DEPENDENCY",true],["E01","B/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C22/case_vector/0","semantic_origin":{"input":"k"},"via":["B/C22/E01","B/C22/E08"]},"geometry":{"line":{"lines":[2064,2064],"byte_range":[437689,438878],"five":[1189,1,0,0,"ac99e5eb1363"]},"payload":{"lines":[2064,2064],"byte_range":[437750,438875],"five":[1125,0,0,0,"5eee615006e2"]}},"value_fingerprint":"448152494628"},"aligned":{"case":"C22","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":["rlim_cur"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/c_signal","C22/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"k"},"steps":["C22/E01","C22/E08"]}}}
  "C22.E09": {"A":{"key":"A/C22/E09","direction":["A/C22/c_signal","A/C22/c_max"],"auxiliary":["A/C22/slot"],"input_keys":[],"visited":[["E05","A/C22/c_signal","DEPENDENCY",true],["E01","A/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C22/input/k","semantic_origin":{"input":"k"},"via":["A/C22/E01","A/C22/E09"]},"geometry":{"line":{"lines":[1777,1777],"byte_range":[357243,358214],"five":[971,1,0,0,"b612f6b957a4"]},"payload":{"lines":[1777,1777],"byte_range":[357258,358213],"five":[955,0,0,0,"cb43fcbaad2e"]}},"value_fingerprint":"b4c63f92ba85"},"B":{"key":"B/C22/E09","direction":["B/C22/c_signal","B/C22/c_max"],"auxiliary":["B/C22/slot"],"input_keys":[],"visited":[["E05","B/C22/c_signal","DEPENDENCY",true],["E01","B/C22/slot","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C22/case_vector/0","semantic_origin":{"input":"k"},"via":["B/C22/E01","B/C22/E09"]},"geometry":{"line":{"lines":[2065,2065],"byte_range":[438878,440075],"five":[1197,1,0,0,"ba2c870c5c33"]},"payload":{"lines":[2065,2065],"byte_range":[438939,440072],"five":[1133,0,0,0,"55746053d586"]}},"value_fingerprint":"b4c63f92ba85"},"aligned":{"case":"C22","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":["rlim_max"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/c_signal","C22/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"k"},"steps":["C22/E01","C22/E09"]}}}
  "C22.E10": {"A":{"key":"A/C22/E10","direction":["A/C22/t_signal","A/C22/shared_signal"],"auxiliary":["A/C22/c_signal"],"input_keys":[],"visited":[["E04","A/C22/t_signal","DEPENDENCY",true],["E05","A/C22/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1778,1778],"byte_range":[358214,359248],"five":[1034,1,0,0,"8da9e4f90171"]},"payload":{"lines":[1778,1778],"byte_range":[358229,359247],"five":[1018,0,0,0,"78b490bbc7d9"]}},"value_fingerprint":"32681d03c285"},"B":{"key":"B/C22/E10","direction":["B/C22/t_signal","B/C22/shared_signal"],"auxiliary":["B/C22/c_signal"],"input_keys":[],"visited":[["E04","B/C22/t_signal","DEPENDENCY",true],["E05","B/C22/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[2066,2066],"byte_range":[440075,441337],"five":[1262,1,0,0,"9ee3da36b9bc"]},"payload":{"lines":[2066,2066],"byte_range":[440144,441334],"five":[1190,0,0,0,"b9249b3f6536"]}},"value_fingerprint":"32681d03c285"},"aligned":{"case":"C22","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/t_signal","C22/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","V"]}],"result_events":1,"first_cause":null}}
  "C22.E11": {"A":{"key":"A/C22/E11","direction":["A/C22/c_signal","A/C22/nofile_ulong"],"auxiliary":["A/views/V/7/rlim_cur"],"input_keys":["A/views/V/7/rlim_cur"],"visited":[["E05","A/C22/c_signal","DEPENDENCY",true],["rlim_cur","A/views/V/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1779,1779],"byte_range":[359248,360593],"five":[1345,1,0,0,"a7c508cc0a04"]},"payload":{"lines":[1779,1779],"byte_range":[359263,360592],"five":[1329,0,0,0,"ffcc3821a8e9"]}},"value_fingerprint":"e365d99da8d3"},"B":{"key":"B/C22/E11","direction":["B/C22/c_signal","B/C22/nofile_ulong"],"auxiliary":["B/matrix/V/14"],"input_keys":["B/matrix/V/14"],"visited":[["E05","B/C22/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/V/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2067,2067],"byte_range":[441337,442935],"five":[1598,1,0,0,"9ab314c620e7"]},"payload":{"lines":[2067,2067],"byte_range":[441405,442932],"five":[1527,0,0,0,"5fe3b38e440b"]}},"value_fingerprint":"e365d99da8d3"},"aligned":{"case":"C22","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":64,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/c_signal","C22/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"V","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C22.E12": {"A":{"key":"A/C22/E12","direction":["A/C22/nofile_ulong","A/C22/consumer"],"auxiliary":["A/C22/input/from_uint","A/C22/compare/from_ge_nofile","A/C22/input/flags","A/C22/call/alloc_fd"],"input_keys":["A/C22/input/from_uint","A/C22/compare/from_ge_nofile","A/C22/input/flags","A/C22/call/alloc_fd"],"visited":[["E11","A/C22/nofile_ulong","DEPENDENCY",true],["from_uint","A/C22/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C22/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C22/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C22/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1780,1780],"byte_range":[360593,362560],"five":[1967,1,0,0,"7f6ce1e7e9f9"]},"payload":{"lines":[1780,1780],"byte_range":[360608,362559],"five":[1951,0,0,0,"9a6e0a4c7141"]}},"value_fingerprint":"732496a71f67"},"B":{"key":"B/C22/E12","direction":["B/C22/nofile_ulong","B/C22/consumer"],"auxiliary":["B/C22/case_vector/3","B/C22/predicate/upper_bound","B/C22/case_vector/4","B/C22/call/alloc_fd"],"input_keys":["B/C22/case_vector/3","B/C22/predicate/upper_bound","B/C22/case_vector/4","B/C22/call/alloc_fd"],"visited":[["E11","B/C22/nofile_ulong","DEPENDENCY",true],["from_uint","B/C22/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C22/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C22/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C22/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[2068,2068],"byte_range":[442935,445258],"five":[2323,1,0,0,"693ba55f3fbe"]},"payload":{"lines":[2068,2068],"byte_range":[443003,445255],"five":[2252,0,0,0,"b143dd7074ba"]}},"value_fingerprint":"732496a71f67"},"aligned":{"case":"C22","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[5,64,0],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C22/nofile_ulong","C22/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":5,"from_type":"uint","from_converted_type":"ulong","nofile":64,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":64,"end_uint":64,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[5,64,0]}],"result_events":1,"first_cause":null}}
  "C23.E01": {"A":{"key":"A/C23/E01","direction":["A/C23/k","A/C23/slot"],"auxiliary":["A/C23/input/k"],"input_keys":["A/C23/input/k"],"visited":[["k","A/C23/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1781,1781],"byte_range":[362560,363547],"five":[987,1,0,0,"446db081af51"]},"payload":{"lines":[1781,1781],"byte_range":[362575,363546],"five":[971,0,0,0,"5f3f8aef9dfc"]}},"value_fingerprint":"90fb5aa274b0"},"B":{"key":"B/C23/E01","direction":["B/C23/k","B/C23/slot"],"auxiliary":["B/C23/case_vector/0"],"input_keys":["B/C23/case_vector/0"],"visited":[["k","B/C23/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2069,2069],"byte_range":[445258,446475],"five":[1217,1,0,0,"b1e0933f4e0f"]},"payload":{"lines":[2069,2069],"byte_range":[445311,446472],"five":[1161,0,0,0,"fbbb020fdf19"]}},"value_fingerprint":"90fb5aa274b0"},"aligned":{"case":"C23","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":3,"index_type":"uint","name":"RLIMIT_STACK"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q04","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/k","C23/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C23.E02": {"A":{"key":"A/C23/E02","direction":["A/C23/slot","A/C23/initial_cur"],"auxiliary":["A/views/I/3/rlim_cur"],"input_keys":["A/views/I/3/rlim_cur"],"visited":[["E01","A/C23/slot","DEPENDENCY",true],["initial_cur","A/views/I/3/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1782,1782],"byte_range":[363547,364622],"five":[1075,1,0,0,"4bcb54b2e79c"]},"payload":{"lines":[1782,1782],"byte_range":[363562,364621],"five":[1059,0,0,0,"b589e53c6634"]}},"value_fingerprint":"2ddae217817b"},"B":{"key":"B/C23/E02","direction":["B/C23/slot","B/C23/initial_cur"],"auxiliary":["B/matrix/I/6"],"input_keys":["B/matrix/I/6"],"visited":[["E01","B/C23/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/6","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2070,2070],"byte_range":[446475,447754],"five":[1279,1,0,0,"649af6bbbd94"]},"payload":{"lines":[2070,2070],"byte_range":[446538,447751],"five":[1213,0,0,0,"0850f0cd49cc"]}},"value_fingerprint":"2ddae217817b"},"aligned":{"case":"C23","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q04","Q20","Q28","Q24"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/slot","C23/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C23.E03": {"A":{"key":"A/C23/E03","direction":["A/C23/slot","A/C23/initial_max"],"auxiliary":["A/views/I/3/rlim_max"],"input_keys":["A/views/I/3/rlim_max"],"visited":[["E01","A/C23/slot","DEPENDENCY",true],["initial_max","A/views/I/3/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1783,1783],"byte_range":[364622,365721],"five":[1099,1,0,0,"09dca71ddba3"]},"payload":{"lines":[1783,1783],"byte_range":[364637,365720],"five":[1083,0,0,0,"1bee3525d761"]}},"value_fingerprint":"2463ad9668ca"},"B":{"key":"B/C23/E03","direction":["B/C23/slot","B/C23/initial_max"],"auxiliary":["B/matrix/I/7"],"input_keys":["B/matrix/I/7"],"visited":[["E01","B/C23/slot","DEPENDENCY",true],["initial_max","B/matrix/I/7","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2071,2071],"byte_range":[447754,449057],"five":[1303,1,0,0,"41259599e1fd"]},"payload":{"lines":[2071,2071],"byte_range":[447817,449054],"five":[1237,0,0,0,"d3950fee4ee5"]}},"value_fingerprint":"2463ad9668ca"},"aligned":{"case":"C23","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"栈字节","infinite_sentinel":true},"proof_slots":{"actual":["Q04","Q20","Q28","Q18"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/slot","C23/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C23.E04": {"A":{"key":"A/C23/E04","direction":["A/C23/t","A/C23/t_signal"],"auxiliary":["A/C23/input/t_signal"],"input_keys":["A/C23/input/t_signal"],"visited":[["t_signal","A/C23/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1784,1784],"byte_range":[365721,366706],"five":[985,1,0,0,"a03d7ea58d67"]},"payload":{"lines":[1784,1784],"byte_range":[365736,366705],"five":[969,0,0,0,"11b7dd294f99"]}},"value_fingerprint":"e5b140448dd9"},"B":{"key":"B/C23/E04","direction":["B/C23/t","B/C23/t_signal"],"auxiliary":["B/C23/case_vector/1"],"input_keys":["B/C23/case_vector/1"],"visited":[["t_signal","B/C23/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2072,2072],"byte_range":[449057,450251],"five":[1194,1,0,0,"01bcd4ab3bec"]},"payload":{"lines":[2072,2072],"byte_range":[449114,450248],"five":[1134,0,0,0,"04e2ac829f26"]}},"value_fingerprint":"e5b140448dd9"},"aligned":{"case":"C23","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C23.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C23/t","C23/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C23.E05": {"A":{"key":"A/C23/E05","direction":["A/C23/c","A/C23/c_signal"],"auxiliary":["A/C23/input/c_signal"],"input_keys":["A/C23/input/c_signal"],"visited":[["c_signal","A/C23/input/c_signal","CONTRACT_INPUT",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C23/input/c_signal","semantic_origin":{"input":"c_signal"},"via":["A/C23/E05"]},"geometry":{"line":{"lines":[1785,1785],"byte_range":[366706,367600],"five":[894,1,0,0,"e2d5abdea18c"]},"payload":{"lines":[1785,1785],"byte_range":[366721,367599],"five":[878,0,0,0,"ee58303a438f"]}},"value_fingerprint":"134f9f267905"},"B":{"key":"B/C23/E05","direction":["B/C23/c","B/C23/c_signal"],"auxiliary":["B/C23/case_vector/2"],"input_keys":["B/C23/case_vector/2"],"visited":[["c_signal","B/C23/case_vector/2","CONTRACT_INPUT",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C23/case_vector/2","semantic_origin":{"input":"c_signal"},"via":["B/C23/E05"]},"geometry":{"line":{"lines":[2073,2073],"byte_range":[450251,451329],"five":[1078,1,0,0,"931846aec544"]},"payload":{"lines":[2073,2073],"byte_range":[450308,451326],"five":[1018,0,0,0,"cf573d795ff4"]}},"value_fingerprint":"134f9f267905"},"aligned":{"case":"C23","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C23/c","C23/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"c_signal"},"steps":["C23/E05"]}}}
  "C23.E06": {"A":{"key":"A/C23/E06","direction":["A/C23/t_signal","A/C23/t_cur"],"auxiliary":["A/C23/slot","A/views/I/3/rlim_cur"],"input_keys":["A/views/I/3/rlim_cur"],"visited":[["E04","A/C23/t_signal","DEPENDENCY",true],["E01","A/C23/slot","DEPENDENCY",true],["rlim_cur","A/views/I/3/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1786,1786],"byte_range":[367600,368959],"five":[1359,1,0,0,"1e82fc9625e4"]},"payload":{"lines":[1786,1786],"byte_range":[367615,368958],"five":[1343,0,0,0,"4bf62f3852f3"]}},"value_fingerprint":"8f32e98f66ff"},"B":{"key":"B/C23/E06","direction":["B/C23/t_signal","B/C23/t_cur"],"auxiliary":["B/C23/slot","B/matrix/I/6"],"input_keys":["B/matrix/I/6"],"visited":[["E04","B/C23/t_signal","DEPENDENCY",true],["E01","B/C23/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/6","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2074,2074],"byte_range":[451329,452944],"five":[1615,1,0,0,"91f83477fee6"]},"payload":{"lines":[2074,2074],"byte_range":[451390,452941],"five":[1551,0,0,0,"58d4bfe38731"]}},"value_fingerprint":"8f32e98f66ff"},"aligned":{"case":"C23","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":8388608,"unit":"栈字节","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q04","Q20","Q24"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/t_signal","C23/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":3,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C23.E07": {"A":{"key":"A/C23/E07","direction":["A/C23/t_signal","A/C23/t_max"],"auxiliary":["A/C23/slot","A/views/I/3/rlim_max"],"input_keys":["A/views/I/3/rlim_max"],"visited":[["E04","A/C23/t_signal","DEPENDENCY",true],["E01","A/C23/slot","DEPENDENCY",true],["rlim_max","A/views/I/3/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1787,1787],"byte_range":[368959,370350],"five":[1391,1,0,0,"9ab04630de3f"]},"payload":{"lines":[1787,1787],"byte_range":[368974,370349],"five":[1375,0,0,0,"24ecfb64bdf6"]}},"value_fingerprint":"2def22d851e6"},"B":{"key":"B/C23/E07","direction":["B/C23/t_signal","B/C23/t_max"],"auxiliary":["B/C23/slot","B/matrix/I/7"],"input_keys":["B/matrix/I/7"],"visited":[["E04","B/C23/t_signal","DEPENDENCY",true],["E01","B/C23/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/7","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2075,2075],"byte_range":[452944,454591],"five":[1647,1,0,0,"b94835676608"]},"payload":{"lines":[2075,2075],"byte_range":[453005,454588],"five":[1583,0,0,0,"6c620bb1b9e7"]}},"value_fingerprint":"2def22d851e6"},"aligned":{"case":"C23","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":18446744073709551615,"unit":"栈字节","infinite_sentinel":true},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q04","Q20","Q18"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/t_signal","C23/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":3,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C23.E08": {"A":{"key":"A/C23/E08","direction":["A/C23/c_signal","A/C23/c_cur"],"auxiliary":[],"input_keys":[],"visited":[["E05","A/C23/c_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C23/input/c_signal","semantic_origin":{"input":"c_signal"},"via":["A/C23/E05","A/C23/E08"]},"geometry":{"line":{"lines":[1788,1788],"byte_range":[370350,371241],"five":[891,1,0,0,"d6f022d22278"]},"payload":{"lines":[1788,1788],"byte_range":[370365,371240],"five":[875,0,0,0,"ad5c7d4acae8"]}},"value_fingerprint":"a47fd0c1a414"},"B":{"key":"B/C23/E08","direction":["B/C23/c_signal","B/C23/c_cur"],"auxiliary":[],"input_keys":[],"visited":[["E05","B/C23/c_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C23/case_vector/2","semantic_origin":{"input":"c_signal"},"via":["B/C23/E05","B/C23/E08"]},"geometry":{"line":{"lines":[2076,2076],"byte_range":[454591,455687],"five":[1096,1,0,0,"2f203c624a0b"]},"payload":{"lines":[2076,2076],"byte_range":[454652,455684],"five":[1032,0,0,0,"9d0a69858055"]}},"value_fingerprint":"a47fd0c1a414"},"aligned":{"case":"C23","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":["E01","rlim_cur"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/c_signal","C23/c_cur"],"visits":[["E05","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"c_signal"},"steps":["C23/E05","C23/E08"]}}}
  "C23.E09": {"A":{"key":"A/C23/E09","direction":["A/C23/c_signal","A/C23/c_max"],"auxiliary":[],"input_keys":[],"visited":[["E05","A/C23/c_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C23/input/c_signal","semantic_origin":{"input":"c_signal"},"via":["A/C23/E05","A/C23/E09"]},"geometry":{"line":{"lines":[1789,1789],"byte_range":[371241,372140],"five":[899,1,0,0,"5888e037ce18"]},"payload":{"lines":[1789,1789],"byte_range":[371256,372139],"five":[883,0,0,0,"5392ae3aff2d"]}},"value_fingerprint":"58d3992e1c8b"},"B":{"key":"B/C23/E09","direction":["B/C23/c_signal","B/C23/c_max"],"auxiliary":[],"input_keys":[],"visited":[["E05","B/C23/c_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C23/case_vector/2","semantic_origin":{"input":"c_signal"},"via":["B/C23/E05","B/C23/E09"]},"geometry":{"line":{"lines":[2077,2077],"byte_range":[455687,456791],"five":[1104,1,0,0,"c1a1117a6de1"]},"payload":{"lines":[2077,2077],"byte_range":[455748,456788],"five":[1040,0,0,0,"ebc94af91029"]}},"value_fingerprint":"58d3992e1c8b"},"aligned":{"case":"C23","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":["E01","rlim_max"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/c_signal","C23/c_max"],"visits":[["E05","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"c_signal"},"steps":["C23/E05","C23/E09"]}}}
  "C23.E10": {"A":{"key":"A/C23/E10","direction":["A/C23/t_signal","A/C23/shared_signal"],"auxiliary":["A/C23/c_signal"],"input_keys":[],"visited":[["E04","A/C23/t_signal","DEPENDENCY",true],["E05","A/C23/c_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C23/input/c_signal","semantic_origin":{"input":"c_signal"},"via":["A/C23/E05","A/C23/E10"]},"geometry":{"line":{"lines":[1790,1790],"byte_range":[372140,373062],"five":[922,1,0,0,"519701478885"]},"payload":{"lines":[1790,1790],"byte_range":[372155,373061],"five":[906,0,0,0,"1fe618155c84"]}},"value_fingerprint":"ced88b0c6e07"},"B":{"key":"B/C23/E10","direction":["B/C23/t_signal","B/C23/shared_signal"],"auxiliary":["B/C23/c_signal"],"input_keys":[],"visited":[["E04","B/C23/t_signal","DEPENDENCY",true],["E05","B/C23/c_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C23/case_vector/2","semantic_origin":{"input":"c_signal"},"via":["B/C23/E05","B/C23/E10"]},"geometry":{"line":{"lines":[2078,2078],"byte_range":[456791,457920],"five":[1129,1,0,0,"47e24072e98a"]},"payload":{"lines":[2078,2078],"byte_range":[456860,457917],"five":[1057,0,0,0,"b3b69fd9ec3a"]}},"value_fingerprint":"ced88b0c6e07"},"aligned":{"case":"C23","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/t_signal","C23/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"c_signal"},"steps":["C23/E05","C23/E10"]}}}
  "C23.E11": {"A":{"key":"A/C23/E11","direction":["A/C23/c_signal","A/C23/nofile_ulong"],"auxiliary":[],"input_keys":[],"visited":[["E05","A/C23/c_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C23/input/c_signal","semantic_origin":{"input":"c_signal"},"via":["A/C23/E05","A/C23/E11"]},"geometry":{"line":{"lines":[1791,1791],"byte_range":[373062,373991],"five":[929,1,0,0,"7a04fb98340f"]},"payload":{"lines":[1791,1791],"byte_range":[373077,373990],"five":[913,0,0,0,"0badad9c4e35"]}},"value_fingerprint":"272fbaeeba1d"},"B":{"key":"B/C23/E11","direction":["B/C23/c_signal","B/C23/nofile_ulong"],"auxiliary":[],"input_keys":[],"visited":[["E05","B/C23/c_signal","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C23/case_vector/2","semantic_origin":{"input":"c_signal"},"via":["B/C23/E05","B/C23/E11"]},"geometry":{"line":{"lines":[2079,2079],"byte_range":[457920,459061],"five":[1141,1,0,0,"bb9ddeb2bd52"]},"payload":{"lines":[2079,2079],"byte_range":[457988,459058],"five":[1070,0,0,0,"c863e5a69ed5"]}},"value_fingerprint":"272fbaeeba1d"},"aligned":{"case":"C23","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":["rlim_cur"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/c_signal","C23/nofile_ulong"],"visits":[["E05","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"c_signal"},"steps":["C23/E05","C23/E11"]}}}
  "C23.E12": {"A":{"key":"A/C23/E12","direction":["A/C23/nofile_ulong","A/C23/consumer"],"auxiliary":[],"input_keys":[],"visited":[["E11","A/C23/nofile_ulong","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"A/C23/input/c_signal","semantic_origin":{"input":"c_signal"},"via":["A/C23/E05","A/C23/E11","A/C23/E12"]},"geometry":{"line":{"lines":[1792,1792],"byte_range":[373991,374954],"five":[963,1,0,0,"dd73a7d82333"]},"payload":{"lines":[1792,1792],"byte_range":[374006,374953],"five":[947,0,0,0,"bd8927370949"]}},"value_fingerprint":"c85777a0e410"},"B":{"key":"B/C23/E12","direction":["B/C23/nofile_ulong","B/C23/consumer"],"auxiliary":[],"input_keys":[],"visited":[["E11","B/C23/nofile_ulong","DEPENDENCY",false]],"root":{"kind":"CASE_VALUE_MISSING","source_key":"B/C23/case_vector/2","semantic_origin":{"input":"c_signal"},"via":["B/C23/E05","B/C23/E11","B/C23/E12"]},"geometry":{"line":{"lines":[2080,2080],"byte_range":[459061,460236],"five":[1175,1,0,0,"3cd8f3dd58a6"]},"payload":{"lines":[2080,2080],"byte_range":[459129,460233],"five":[1104,0,0,0,"a311a4d6709a"]}},"value_fingerprint":"c85777a0e410"},"aligned":{"case":"C23","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":["from_uint","comparison","flags","call_boundary"],"computed":false,"value":null,"proof_slots":{"actual":[],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C23/nofile_ulong","C23/consumer"],"visits":[["E11","DEPENDENCY",false]],"ops":[],"result_events":0,"first_cause":{"kind":"CASE_VALUE_MISSING","semantic_origin":{"input":"c_signal"},"steps":["C23/E05","C23/E11","C23/E12"]}}}
  "C24.E01": {"A":{"key":"A/C24/E01","direction":["A/C24/k","A/C24/slot"],"auxiliary":["A/C24/input/k"],"input_keys":["A/C24/input/k"],"visited":[["k","A/C24/input/k","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1793,1793],"byte_range":[374954,375943],"five":[989,1,0,0,"1b9de3b19478"]},"payload":{"lines":[1793,1793],"byte_range":[374969,375942],"five":[973,0,0,0,"75f67450c12d"]}},"value_fingerprint":"f1a86c6da511"},"B":{"key":"B/C24/E01","direction":["B/C24/k","B/C24/slot"],"auxiliary":["B/C24/case_vector/0"],"input_keys":["B/C24/case_vector/0"],"visited":[["k","B/C24/case_vector/0","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2081,2081],"byte_range":[460236,461455],"five":[1219,1,0,0,"973f27b34456"]},"payload":{"lines":[2081,2081],"byte_range":[460289,461452],"five":[1163,0,0,0,"ca2ba0aeb884"]}},"value_fingerprint":"f1a86c6da511"},"aligned":{"case":"C24","edge":"E01","edge_order":1,"ordered_plan":["k"],"unvisited":[],"computed":true,"value":{"type":"resource_slot","value":{"index":7,"index_type":"uint","name":"RLIMIT_NOFILE"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q17"],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/k","C24/slot"],"visits":[["k","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C24.E02": {"A":{"key":"A/C24/E02","direction":["A/C24/slot","A/C24/initial_cur"],"auxiliary":["A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E01","A/C24/slot","DEPENDENCY",true],["initial_cur","A/views/I/7/rlim_cur","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1794,1794],"byte_range":[375943,377024],"five":[1081,1,0,0,"8369ae6132b6"]},"payload":{"lines":[1794,1794],"byte_range":[375958,377023],"five":[1065,0,0,0,"1eb215a33b3e"]}},"value_fingerprint":"0644d1ac2657"},"B":{"key":"B/C24/E02","direction":["B/C24/slot","B/C24/initial_cur"],"auxiliary":["B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E01","B/C24/slot","DEPENDENCY",true],["initial_cur","B/matrix/I/14","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2082,2082],"byte_range":[461455,462743],"five":[1288,1,0,0,"e7f60e09dc17"]},"payload":{"lines":[2082,2082],"byte_range":[461518,462740],"five":[1222,0,0,0,"8055edcdaeaa"]}},"value_fingerprint":"0644d1ac2657"},"aligned":{"case":"C24","edge":"E02","edge_order":2,"ordered_plan":["E01","initial_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q26"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/slot","C24/initial_cur"],"visits":[["E01","DEPENDENCY",true],["initial_cur","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C24.E03": {"A":{"key":"A/C24/E03","direction":["A/C24/slot","A/C24/initial_max"],"auxiliary":["A/views/I/7/rlim_max"],"input_keys":["A/views/I/7/rlim_max"],"visited":[["E01","A/C24/slot","DEPENDENCY",true],["initial_max","A/views/I/7/rlim_max","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1795,1795],"byte_range":[377024,378105],"five":[1081,1,0,0,"4263899ae34f"]},"payload":{"lines":[1795,1795],"byte_range":[377039,378104],"five":[1065,0,0,0,"10fc26dc176d"]}},"value_fingerprint":"115d4bdd0b93"},"B":{"key":"B/C24/E03","direction":["B/C24/slot","B/C24/initial_max"],"auxiliary":["B/matrix/I/15"],"input_keys":["B/matrix/I/15"],"visited":[["E01","B/C24/slot","DEPENDENCY",true],["initial_max","B/matrix/I/15","INITIALIZER_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2083,2083],"byte_range":[462743,464031],"five":[1288,1,0,0,"0eeab06b407a"]},"payload":{"lines":[2083,2083],"byte_range":[462806,464028],"five":[1222,0,0,0,"7e01b82dc4e1"]}},"value_fingerprint":"115d4bdd0b93"},"aligned":{"case":"C24","edge":"E03","edge_order":3,"ordered_plan":["E01","initial_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4096,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q21","Q28","Q27"],"context":["Q28","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/slot","C24/initial_max"],"visits":[["E01","DEPENDENCY",true],["initial_max","INITIALIZER_FIELD",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C24.E04": {"A":{"key":"A/C24/E04","direction":["A/C24/t","A/C24/t_signal"],"auxiliary":["A/C24/input/t_signal"],"input_keys":["A/C24/input/t_signal"],"visited":[["t_signal","A/C24/input/t_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1796,1796],"byte_range":[378105,379090],"five":[985,1,0,0,"0905649b0c43"]},"payload":{"lines":[1796,1796],"byte_range":[378120,379089],"five":[969,0,0,0,"c2487f7ac1e6"]}},"value_fingerprint":"687b86a124c0"},"B":{"key":"B/C24/E04","direction":["B/C24/t","B/C24/t_signal"],"auxiliary":["B/C24/case_vector/1"],"input_keys":["B/C24/case_vector/1"],"visited":[["t_signal","B/C24/case_vector/1","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2084,2084],"byte_range":[464031,465225],"five":[1194,1,0,0,"a0d31800358f"]},"payload":{"lines":[2084,2084],"byte_range":[464088,465222],"five":[1134,0,0,0,"d8a310870f54"]}},"value_fingerprint":"687b86a124c0"},"aligned":{"case":"C24","edge":"E04","edge_order":4,"ordered_plan":["t_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C24.t","signal":"I"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q32"],"context":["Q32","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C24/t","C24/t_signal"],"visits":[["t_signal","CONTRACT_INPUT",true]],"ops":[],"result_events":1,"first_cause":null}}
  "C24.E05": {"A":{"key":"A/C24/E05","direction":["A/C24/c","A/C24/c_signal"],"auxiliary":["A/C24/input/c_signal"],"input_keys":["A/C24/input/c_signal"],"visited":[["c_signal","A/C24/input/c_signal","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[1797,1797],"byte_range":[379090,380213],"five":[1123,1,0,0,"a9c1a96dc7c2"]},"payload":{"lines":[1797,1797],"byte_range":[379105,380212],"five":[1107,0,0,0,"c125c0076991"]}},"value_fingerprint":"469a32ed7ba4"},"B":{"key":"B/C24/E05","direction":["B/C24/c","B/C24/c_signal"],"auxiliary":["B/C24/case_vector/2"],"input_keys":["B/C24/case_vector/2"],"visited":[["c_signal","B/C24/case_vector/2","CONTRACT_INPUT",true]],"root":null,"geometry":{"line":{"lines":[2085,2085],"byte_range":[465225,466579],"five":[1354,1,0,0,"54500ddff3da"]},"payload":{"lines":[2085,2085],"byte_range":[465282,466576],"five":[1294,0,0,0,"f0c7a3a3d2a2"]}},"value_fingerprint":"469a32ed7ba4"},"aligned":{"case":"C24","edge":"E05","edge_order":5,"ordered_plan":["c_signal"],"unvisited":[],"computed":true,"value":{"type":"task_signal_identity","value":{"task":"C24.c","signal":"W"},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q39","Q40","Q32"],"context":["Q39","Q40","Q32","O12","O19","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18"]},"endpoints":["C24/c","C24/c_signal"],"visits":[["c_signal","CONTRACT_INPUT",true]],"ops":[{"action":"RESOLVE_CURRENT","source":"current/get_current","task":"C24.c"}],"result_events":1,"first_cause":null}}
  "C24.E06": {"A":{"key":"A/C24/E06","direction":["A/C24/t_signal","A/C24/t_cur"],"auxiliary":["A/C24/slot","A/views/I/7/rlim_cur"],"input_keys":["A/views/I/7/rlim_cur"],"visited":[["E04","A/C24/t_signal","DEPENDENCY",true],["E01","A/C24/slot","DEPENDENCY",true],["rlim_cur","A/views/I/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1798,1798],"byte_range":[380213,381578],"five":[1365,1,0,0,"8849395041ae"]},"payload":{"lines":[1798,1798],"byte_range":[380228,381577],"five":[1349,0,0,0,"b3d098b9619c"]}},"value_fingerprint":"9f0c6ee6ca24"},"B":{"key":"B/C24/E06","direction":["B/C24/t_signal","B/C24/t_cur"],"auxiliary":["B/C24/slot","B/matrix/I/14"],"input_keys":["B/matrix/I/14"],"visited":[["E04","B/C24/t_signal","DEPENDENCY",true],["E01","B/C24/slot","DEPENDENCY",true],["rlim_cur","B/matrix/I/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2086,2086],"byte_range":[466579,468204],"five":[1625,1,0,0,"ba468dee7583"]},"payload":{"lines":[2086,2086],"byte_range":[466640,468201],"five":[1561,0,0,0,"e0db59ba2a07"]}},"value_fingerprint":"9f0c6ee6ca24"},"aligned":{"case":"C24","edge":"E06","edge_order":6,"ordered_plan":["E04","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":1024,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q33","Q37","Q38","Q08","Q21","Q26"],"context":["Q28","Q29","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/t_signal","C24/t_cur"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"I","caller":"task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C24.E07": {"A":{"key":"A/C24/E07","direction":["A/C24/t_signal","A/C24/t_max"],"auxiliary":["A/C24/slot","A/views/I/7/rlim_max"],"input_keys":["A/views/I/7/rlim_max"],"visited":[["E04","A/C24/t_signal","DEPENDENCY",true],["E01","A/C24/slot","DEPENDENCY",true],["rlim_max","A/views/I/7/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1799,1799],"byte_range":[381578,382951],"five":[1373,1,0,0,"c263bade9565"]},"payload":{"lines":[1799,1799],"byte_range":[381593,382950],"five":[1357,0,0,0,"a0d9a2865702"]}},"value_fingerprint":"c3f06c3e5c17"},"B":{"key":"B/C24/E07","direction":["B/C24/t_signal","B/C24/t_max"],"auxiliary":["B/C24/slot","B/matrix/I/15"],"input_keys":["B/matrix/I/15"],"visited":[["E04","B/C24/t_signal","DEPENDENCY",true],["E01","B/C24/slot","DEPENDENCY",true],["rlim_max","B/matrix/I/15","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2087,2087],"byte_range":[468204,469837],"five":[1633,1,0,0,"c5973a05f9fc"]},"payload":{"lines":[2087,2087],"byte_range":[468265,469834],"five":[1569,0,0,0,"384d114bfd8c"]}},"value_fingerprint":"c3f06c3e5c17"},"aligned":{"case":"C24","edge":"E07","edge_order":7,"ordered_plan":["E04","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4096,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q34","Q37","Q38","Q08","Q21","Q27"],"context":["Q28","Q29","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/t_signal","C24/t_max"],"visits":[["E04","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"I","caller":"task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C24.E08": {"A":{"key":"A/C24/E08","direction":["A/C24/c_signal","A/C24/c_cur"],"auxiliary":["A/C24/slot","A/views/W/7/rlim_cur"],"input_keys":["A/views/W/7/rlim_cur"],"visited":[["E05","A/C24/c_signal","DEPENDENCY",true],["E01","A/C24/slot","DEPENDENCY",true],["rlim_cur","A/views/W/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1800,1800],"byte_range":[382951,384340],"five":[1389,1,0,0,"459de8df16b4"]},"payload":{"lines":[1800,1800],"byte_range":[382966,384339],"five":[1373,0,0,0,"1f3ebe9d0c86"]}},"value_fingerprint":"b6361c8ea51e"},"B":{"key":"B/C24/E08","direction":["B/C24/c_signal","B/C24/c_cur"],"auxiliary":["B/C24/slot","B/matrix/W/14"],"input_keys":["B/matrix/W/14"],"visited":[["E05","B/C24/c_signal","DEPENDENCY",true],["E01","B/C24/slot","DEPENDENCY",true],["rlim_cur","B/matrix/W/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2088,2088],"byte_range":[469837,471484],"five":[1647,1,0,0,"d56eb31e51f4"]},"payload":{"lines":[2088,2088],"byte_range":[469898,471481],"five":[1583,0,0,0,"ab1384c8bd2b"]}},"value_fingerprint":"b6361c8ea51e"},"aligned":{"case":"C24","edge":"E08","edge_order":8,"ordered_plan":["E05","E01","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4294967360,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q35","Q33","Q37","Q38"],"context":["Q28","Q29","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/c_signal","C24/c_cur"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"W","caller":"rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C24.E09": {"A":{"key":"A/C24/E09","direction":["A/C24/c_signal","A/C24/c_max"],"auxiliary":["A/C24/slot","A/views/W/7/rlim_max"],"input_keys":["A/views/W/7/rlim_max"],"visited":[["E05","A/C24/c_signal","DEPENDENCY",true],["E01","A/C24/slot","DEPENDENCY",true],["rlim_max","A/views/W/7/rlim_max","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1801,1801],"byte_range":[384340,385745],"five":[1405,1,0,0,"862396d59ac0"]},"payload":{"lines":[1801,1801],"byte_range":[384355,385744],"five":[1389,0,0,0,"f6dbee1441a1"]}},"value_fingerprint":"418ad22e96ef"},"B":{"key":"B/C24/E09","direction":["B/C24/c_signal","B/C24/c_max"],"auxiliary":["B/C24/slot","B/matrix/W/15"],"input_keys":["B/matrix/W/15"],"visited":[["E05","B/C24/c_signal","DEPENDENCY",true],["E01","B/C24/slot","DEPENDENCY",true],["rlim_max","B/matrix/W/15","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2089,2089],"byte_range":[471484,473147],"five":[1663,1,0,0,"7ac0fbd3feac"]},"payload":{"lines":[2089,2089],"byte_range":[471545,473144],"five":[1599,0,0,0,"a818919e048e"]}},"value_fingerprint":"418ad22e96ef"},"aligned":{"case":"C24","edge":"E09","edge_order":9,"ordered_plan":["E05","E01","rlim_max"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4294967808,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q28","Q36","Q34","Q37","Q38"],"context":["Q28","Q29","Q36","Q34","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/c_signal","C24/c_max"],"visits":[["E05","DEPENDENCY",true],["E01","DEPENDENCY",true],["rlim_max","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_max","slot":7,"signal":"W","caller":"rlimit_max/task_rlimit_max","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C24.E10": {"A":{"key":"A/C24/E10","direction":["A/C24/t_signal","A/C24/shared_signal"],"auxiliary":["A/C24/c_signal"],"input_keys":[],"visited":[["E04","A/C24/t_signal","DEPENDENCY",true],["E05","A/C24/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[1802,1802],"byte_range":[385745,386779],"five":[1034,1,0,0,"bac0eff24bec"]},"payload":{"lines":[1802,1802],"byte_range":[385760,386778],"five":[1018,0,0,0,"e989d6489a67"]}},"value_fingerprint":"9481f4695330"},"B":{"key":"B/C24/E10","direction":["B/C24/t_signal","B/C24/shared_signal"],"auxiliary":["B/C24/c_signal"],"input_keys":[],"visited":[["E04","B/C24/t_signal","DEPENDENCY",true],["E05","B/C24/c_signal","DEPENDENCY",true]],"root":null,"geometry":{"line":{"lines":[2090,2090],"byte_range":[473147,474409],"five":[1262,1,0,0,"598cbe95f118"]},"payload":{"lines":[2090,2090],"byte_range":[473216,474406],"five":[1190,0,0,0,"a2dbed0c76dd"]}},"value_fingerprint":"9481f4695330"},"aligned":{"case":"C24","edge":"E10","edge_order":10,"ordered_plan":["E04","E05"],"unvisited":[],"computed":true,"value":{"type":"bool","value":false,"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":[],"context":["O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/t_signal","C24/shared_signal"],"visits":[["E04","DEPENDENCY",true],["E05","DEPENDENCY",true]],"ops":[{"action":"CONTRACT_IDENTITY_COMPARISON","signals":["I","W"]}],"result_events":1,"first_cause":null}}
  "C24.E11": {"A":{"key":"A/C24/E11","direction":["A/C24/c_signal","A/C24/nofile_ulong"],"auxiliary":["A/views/W/7/rlim_cur"],"input_keys":["A/views/W/7/rlim_cur"],"visited":[["E05","A/C24/c_signal","DEPENDENCY",true],["rlim_cur","A/views/W/7/rlim_cur","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[1803,1803],"byte_range":[386779,388140],"five":[1361,1,0,0,"da303441fd79"]},"payload":{"lines":[1803,1803],"byte_range":[386794,388139],"five":[1345,0,0,0,"fc7b677ca838"]}},"value_fingerprint":"e98077143796"},"B":{"key":"B/C24/E11","direction":["B/C24/c_signal","B/C24/nofile_ulong"],"auxiliary":["B/matrix/W/14"],"input_keys":["B/matrix/W/14"],"visited":[["E05","B/C24/c_signal","DEPENDENCY",true],["rlim_cur","B/matrix/W/14","SINGLE_FIELD",true]],"root":null,"geometry":{"line":{"lines":[2091,2091],"byte_range":[474409,476023],"five":[1614,1,0,0,"55276f0e5e3b"]},"payload":{"lines":[2091,2091],"byte_range":[474477,476020],"five":[1543,0,0,0,"fa0728ca6045"]}},"value_fingerprint":"e98077143796"},"aligned":{"case":"C24","edge":"E11","edge_order":11,"ordered_plan":["E05","rlim_cur"],"unvisited":[],"computed":true,"value":{"type":"ulong","value":4294967360,"unit":"文件号上界","infinite_sentinel":false},"proof_slots":{"actual":["Q08","Q41","Q35","Q33","Q37","Q38"],"context":["Q08","Q28","Q29","Q41","Q35","Q33","Q37","Q38","O14","O16","O01","O02","O03","O04","O05","O06","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/c_signal","C24/nofile_ulong"],"visits":[["E05","DEPENDENCY",true],["rlim_cur","SINGLE_FIELD",true]],"ops":[{"action":"READ_ONCE","argument_member":"rlim_cur","slot":7,"signal":"W","caller":"f_dupfd/rlimit/task_rlimit","model_value_state":"GIVEN"}],"result_events":1,"first_cause":null}}
  "C24.E12": {"A":{"key":"A/C24/E12","direction":["A/C24/nofile_ulong","A/C24/consumer"],"auxiliary":["A/C24/input/from_uint","A/C24/compare/from_ge_nofile","A/C24/input/flags","A/C24/call/alloc_fd"],"input_keys":["A/C24/input/from_uint","A/C24/compare/from_ge_nofile","A/C24/input/flags","A/C24/call/alloc_fd"],"visited":[["E11","A/C24/nofile_ulong","DEPENDENCY",true],["from_uint","A/C24/input/from_uint","CONTRACT_INPUT",true],["comparison","A/C24/compare/from_ge_nofile","SOURCE_BRANCH",true],["flags","A/C24/input/flags","CONTRACT_INPUT",true],["call_boundary","A/C24/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[1804,1804],"byte_range":[388140,390127],"five":[1987,1,0,0,"20c1f3df6774"]},"payload":{"lines":[1804,1804],"byte_range":[388155,390126],"five":[1971,0,0,0,"2d81d71bb5d8"]}},"value_fingerprint":"478ae2e226a4"},"B":{"key":"B/C24/E12","direction":["B/C24/nofile_ulong","B/C24/consumer"],"auxiliary":["B/C24/case_vector/3","B/C24/predicate/upper_bound","B/C24/case_vector/4","B/C24/call/alloc_fd"],"input_keys":["B/C24/case_vector/3","B/C24/predicate/upper_bound","B/C24/case_vector/4","B/C24/call/alloc_fd"],"visited":[["E11","B/C24/nofile_ulong","DEPENDENCY",true],["from_uint","B/C24/case_vector/3","CONTRACT_INPUT",true],["comparison","B/C24/predicate/upper_bound","SOURCE_BRANCH",true],["flags","B/C24/case_vector/4","CONTRACT_INPUT",true],["call_boundary","B/C24/call/alloc_fd","SOURCE_CALL_BOUNDARY",true]],"root":null,"geometry":{"line":{"lines":[2092,2092],"byte_range":[476023,478366],"five":[2343,1,0,0,"473f769be06f"]},"payload":{"lines":[2092,2092],"byte_range":[476091,478363],"five":[2272,0,0,0,"0e3c0ffe48ed"]}},"value_fingerprint":"478ae2e226a4"},"aligned":{"case":"C24","edge":"E12","edge_order":12,"ordered_plan":["E11","from_uint","comparison","flags","call_boundary"],"unvisited":[],"computed":true,"value":{"type":"CALL","value":{"callee":"alloc_fd","parameters":[63,64,2],"types":["uint","uint","uint"]},"unit":null,"infinite_sentinel":false},"proof_slots":{"actual":["Q42"],"context":["Q42","Q43","O06","O15","O01","O02","O03","O04","O05","O07","O08","O09","O10","O11","Q30","Q31","O18","O19"]},"endpoints":["C24/nofile_ulong","C24/consumer"],"visits":[["E11","DEPENDENCY",true],["from_uint","CONTRACT_INPUT",true],["comparison","SOURCE_BRANCH",true],["flags","CONTRACT_INPUT",true],["call_boundary","SOURCE_CALL_BOUNDARY",true]],"ops":[{"action":"COMPARE","from_raw":63,"from_type":"uint","from_converted_type":"ulong","nofile":4294967360,"nofile_type":"ulong","from_ge_nofile":false},{"action":"CONVERT_AND_CALL","ulong_end":4294967360,"end_uint":64,"function":"alloc_fd","types":["uint","uint","uint"],"arguments":[63,64,2]}],"result_events":1,"first_cause":null}}
~~~

## 补证和原始范围

首诊、成员签、集合与报告使用各自时间。255 的五笔正式取数各回到真实返回及签署，提前打开的样单列。旧 I255 表头、分隔与署发各自占原位，逐签表只消费十五个具名签。已发表旧图和旧裁定保全。更早仍缺的原生返回地址继续记待证。

~~~yaml
actual_historical_uses:
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256-review.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: b33d4ac74bd1
  blob: f3b1949a99cd
  key: R254/R255/R256前判
  used_at: 实际前一轮裁定、原文与时点区别
  lines:
  - 180
  - 207
  byte_range:
  - 13608
  - 17983
  five:
  - 4375
  - 28
  - 0
  - 0
  - 1f42aefd9336
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 22362563ee97
  blob: f0862c177dce
  key: I255十五签
  used_at: 表头、分隔和真实15签的独立返查
  lines:
  - 541
  - 557
  byte_range:
  - 148230
  - 152419
  five:
  - 4189
  - 17
  - 0
  - 0
  - 07e1137f2234
- path: agent-workspace/lead/MYOS2-LEAD-002/327-kernel-task-rlimit-views-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: b33d4ac74bd1
  blob: 50a37d12ca4e
  key: 327补证及集合条件
  used_at: 逐一落回相应的实际来源和补证
  lines:
  - 327
  - 387
  byte_range:
  - 30680
  - 40257
  five:
  - 9577
  - 61
  - 0
  - 0
  - 099886a75bf4
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
  ref: refs/heads/claude/dazzling-cori-q0dnyt
  version_short12: bb1d67b47a45
  blob: 3d3553992a45
  key: E254 formal and ordinary
  used_at: 逐字标签计数
  lines:
  - 5187
  - 5641
  byte_range:
  - 76413
  - 92860
  five:
  - 16447
  - 455
  - 0
  - 192
  - 68f559392288
independent_historical_sources:
  summary:
  - 6
  - 5
  - 15
  explicit_open:
    R181-01:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 09e2f34ac907
      blob: 35ba6a779da5
      key: R181-01
      used_at: E直接复开首诊 OPEN 明文
      lines:
      - 192
      - 192
      byte_range:
      - 10498
      - 11859
      five:
      - 1361
      - 1
      - 0
      - 0
      - 2644d8b50cdb
    R181-02:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 09e2f34ac907
      blob: 35ba6a779da5
      key: R181-02
      used_at: E直接复开首诊 OPEN 明文
      lines:
      - 194
      - 194
      byte_range:
      - 11860
      - 12680
      five:
      - 820
      - 1
      - 0
      - 0
      - d519e98273f2
    R185-01:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 8a9405be31cf
      blob: acac50c0ae36
      key: R185-01
      used_at: E直接复开首诊 OPEN 明文
      lines:
      - 262
      - 262
      byte_range:
      - 20854
      - 20930
      five:
      - 76
      - 1
      - 0
      - 0
      - 22102fc210b1
    R186-01:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 0887d2907f15
      blob: 2da8cfcd5815
      key: R186-01
      used_at: E直接复开首诊 OPEN 明文
      lines:
      - 308
      - 308
      byte_range:
      - 29862
      - 29929
      five:
      - 67
      - 1
      - 0
      - 0
      - dd82f4e47f49
    R186-02:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 0887d2907f15
      blob: 2da8cfcd5815
      key: R186-02
      used_at: E直接复开首诊 OPEN 明文
      lines:
      - 314
      - 314
      byte_range:
      - 32067
      - 32140
      five:
      - 73
      - 1
      - 0
      - 0
      - 40e6dd393a07
    R224-01:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: f7e839029ad0
      blob: 720915410e09
      key: R224-01
      used_at: E直接复开首诊 OPEN 明文
      lines:
      - 316
      - 316
      byte_range:
      - 42026
      - 43564
      five:
      - 1538
      - 1
      - 0
      - 0
      - aaef8157cfc4
  separate_R243_clocks:
    first:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 041d0332cc3b
      blob: e3fec1f57ba6
      key: first
      used_at: 成员实际首签
      lines:
      - 231
      - 231
      byte_range:
      - 17995
      - 18442
      five:
      - 447
      - 1
      - 0
      - 0
      - f2996061b16f
    list:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 041d0332cc3b
      blob: e3fec1f57ba6
      key: list
      used_at: 同一首笔在具名账的原位
      lines:
      - 548
      - 548
      byte_range:
      - 93316
      - 93569
      five:
      - 253
      - 1
      - 0
      - 0
      - 5aac9b013c41
    group:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 041d0332cc3b
      blob: e3fec1f57ba6
      key: group
      used_at: 集合原句
      lines:
      - 551
      - 551
      byte_range:
      - 93571
      - 93695
      five:
      - 124
      - 1
      - 0
      - 0
      - b9f9239ff4ed
    report:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 041d0332cc3b
      blob: e3fec1f57ba6
      key: report
      used_at: 报告署发单独记录
      lines:
      - 611
      - 611
      byte_range:
      - 98143
      - 98320
      five:
      - 177
      - 1
      - 0
      - 0
      - 0a3221cc08a6
  sample_stages_255:
    FIRST:
      coordinate_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: FIRST
        used_at: E 本件重新回开对应采样原行
        lines:
        - 789
        - 789
        byte_range:
        - 18894
        - 30752
        five:
        - 11858
        - 1
        - 0
        - 0
        - 22fe9d926f0e
      native_return:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: FIRST
        used_at: 255真实取数返回与取数短签
        lines:
        - 1142
        - 1147
        byte_range:
        - 86101
        - 86245
        five:
        - 144
        - 6
        - 0
        - 0
        - 3903395c81d9
      at: '2026-12-29T13:10:09.274711+08:00'
      signature_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: FIRST
        used_at: 255成员实际署时
        lines:
        - 1067
        - 1067
        byte_range:
        - 84614
        - 84662
        five:
        - 48
        - 1
        - 0
        - 0
        - beffc156cb0a
      P13:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: FIRST
        used_at: 255该次作者签前原笔、近次累计及峰时计量
        lines:
        - 1063
        - 1141
        byte_range:
        - 84447
        - 86101
        five:
        - 1654
        - 79
        - 0
        - 0
        - b4c3fa08a865
      sample_sha256_short12: a471f14dd62f
    D:
      coordinate_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: D
        used_at: E 本件重新回开对应采样原行
        lines:
        - 790
        - 790
        byte_range:
        - 30752
        - 42602
        five:
        - 11850
        - 1
        - 0
        - 0
        - 1a6c0a93029f
      native_return:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: D
        used_at: 255真实取数返回与取数短签
        lines:
        - 1284
        - 1289
        byte_range:
        - 89124
        - 89298
        five:
        - 174
        - 6
        - 0
        - 0
        - 71c4fdc32825
      at: '2026-12-29T13:16:06.480533+08:00'
      signature_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: D
        used_at: 255成员实际署时
        lines:
        - 1231
        - 1231
        byte_range:
        - 88051
        - 88101
        five:
        - 50
        - 1
        - 0
        - 0
        - 43490ca6faef
      P13:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: D
        used_at: 255该次作者签前原笔、近次累计及峰时计量
        lines:
        - 1227
        - 1283
        byte_range:
        - 87894
        - 89124
        five:
        - 1230
        - 57
        - 0
        - 0
        - e5e694c5a768
      sample_sha256_short12: b7c5a8060514
    T:
      coordinate_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: T
        used_at: E 本件重新回开对应采样原行
        lines:
        - 791
        - 791
        byte_range:
        - 42602
        - 54452
        five:
        - 11850
        - 1
        - 0
        - 0
        - b6823769d8e0
      native_return:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: T
        used_at: 255真实取数返回与取数短签
        lines:
        - 1364
        - 1369
        byte_range:
        - 90730
        - 90904
        five:
        - 174
        - 6
        - 0
        - 0
        - 15258f0766b1
      at: '2026-12-29T13:17:13.076489+08:00'
      signature_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: T
        used_at: 255成员实际署时
        lines:
        - 1311
        - 1311
        byte_range:
        - 89657
        - 89707
        five:
        - 50
        - 1
        - 0
        - 0
        - 735402de0c65
      P13:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: T
        used_at: 255该次作者签前原笔、近次累计及峰时计量
        lines:
        - 1307
        - 1363
        byte_range:
        - 89500
        - 90730
        five:
        - 1230
        - 57
        - 0
        - 0
        - 7a76d0147639
      sample_sha256_short12: 740622eb9ec5
    E:
      coordinate_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: E
        used_at: E 本件重新回开对应采样原行
        lines:
        - 792
        - 792
        byte_range:
        - 54452
        - 66302
        five:
        - 11850
        - 1
        - 0
        - 0
        - f1ac9eb22a96
      native_return:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: E
        used_at: 255真实取数返回与取数短签
        lines:
        - 1444
        - 1449
        byte_range:
        - 92333
        - 92507
        five:
        - 174
        - 6
        - 0
        - 0
        - 86c04891d940
      at: '2026-12-29T13:17:57.942756+08:00'
      signature_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: E
        used_at: 255成员实际署时
        lines:
        - 1391
        - 1391
        byte_range:
        - 91260
        - 91310
        five:
        - 50
        - 1
        - 0
        - 0
        - fc93d9dc92e0
      P13:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: E
        used_at: 255该次作者签前原笔、近次累计及峰时计量
        lines:
        - 1387
        - 1443
        byte_range:
        - 91103
        - 92333
        five:
        - 1230
        - 57
        - 0
        - 0
        - 6e564e45bf43
      sample_sha256_short12: 6956ecab6bca
    M:
      coordinate_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: M
        used_at: E 本件重新回开对应采样原行
        lines:
        - 793
        - 793
        byte_range:
        - 66302
        - 78152
        five:
        - 11850
        - 1
        - 0
        - 0
        - f97d118ce161
      native_return:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: M
        used_at: 255真实取数返回与取数短签
        lines:
        - 429
        - 434
        byte_range:
        - 8240
        - 8390
        five:
        - 150
        - 6
        - 0
        - 0
        - c513865af04f
      at: '2026-12-29T13:19:11.684780+08:00'
      signature_source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: M
        used_at: 255成员实际署时
        lines:
        - 380
        - 380
        byte_range:
        - 7469
        - 7515
        five:
        - 46
        - 1
        - 0
        - 0
        - d81655993532
      P13:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: b4b1e59d86a4
        blob: 28d7aee3ae5c
        key: M
        used_at: 255该次作者签前原笔、近次累计及峰时计量
        lines:
        - 377
        - 428
        byte_range:
        - 7329
        - 8240
        five:
        - 911
        - 52
        - 0
        - 0
        - f1c23b037be4
      sample_sha256_short12: 063dac39810d
  old_quote_254:
    P6: 41
    ordinary_location: 14
    source:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
      ref: refs/heads/claude/dazzling-cori-q0dnyt
      version_short12: bb1d67b47a45
      blob: 3d3553992a45
      key: E254 formal and ordinary
      used_at: 逐字标签计数
      lines:
      - 5187
      - 5641
      byte_range:
      - 76413
      - 92860
      five:
      - 16447
      - 455
      - 0
      - 192
      - 68f559392288
    first_heading:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
      ref: refs/heads/claude/dazzling-cori-q0dnyt
      version_short12: bb1d67b47a45
      blob: 3d3553992a45
      key: Q01 heading
      used_at: 首标题／定义版本
      lines:
      - 5184
      - 5186
      byte_range:
      - 76246
      - 76413
      five:
      - 167
      - 3
      - 0
      - 0
      - 5cef56e2a817
    first_label:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
      ref: refs/heads/claude/dazzling-cori-q0dnyt
      version_short12: bb1d67b47a45
      blob: 3d3553992a45
      key: Q01 label
      used_at: 正式标签
      lines:
      - 5187
      - 5187
      byte_range:
      - 76413
      - 76489
      five:
      - 76
      - 1
      - 0
      - 0
      - 364d1fc96c2e
    first_definition:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
      ref: refs/heads/claude/dazzling-cori-q0dnyt
      version_short12: bb1d67b47a45
      blob: 3d3553992a45
      key: Q01 body
      used_at: 正式定义原字
      lines:
      - 5189
      - 5189
      byte_range:
      - 76494
      - 76528
      five:
      - 34
      - 1
      - 0
      - 4
      - d0d3f92e56bf
  actual_I255_rows:
    R253-01:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: R253-01
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 543
      - 543
      byte_range:
      - 148427
      - 148690
      five:
      - 263
      - 1
      - 0
      - 0
      - 53b784bd0e9f
    R254-01:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: R254-01
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 544
      - 544
      byte_range:
      - 148690
      - 148949
      five:
      - 259
      - 1
      - 0
      - 0
      - 75abc8d31429
    R254-02:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: R254-02
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 545
      - 545
      byte_range:
      - 148949
      - 149210
      five:
      - 261
      - 1
      - 0
      - 0
      - e7d008eb349e
    R255-01:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: R255-01
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 546
      - 546
      byte_range:
      - 149210
      - 149469
      five:
      - 259
      - 1
      - 0
      - 0
      - 7d8f3cedbe5d
    D00-253:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: D00-253
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 547
      - 547
      byte_range:
      - 149469
      - 149728
      five:
      - 259
      - 1
      - 0
      - 0
      - eba973a6e2f4
    D00-254:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: D00-254
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 548
      - 548
      byte_range:
      - 149728
      - 149987
      five:
      - 259
      - 1
      - 0
      - 0
      - d0228e9a19db
    D00-255:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: D00-255
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 549
      - 549
      byte_range:
      - 149987
      - 150246
      five:
      - 259
      - 1
      - 0
      - 0
      - 31de5cbbcf99
    TECH:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: TECH
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 550
      - 550
      byte_range:
      - 150246
      - 150523
      five:
      - 277
      - 1
      - 0
      - 0
      - f33e4bbb6043
    FORMAL:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: FORMAL
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 551
      - 551
      byte_range:
      - 150523
      - 150797
      five:
      - 274
      - 1
      - 0
      - 0
      - 7c7b3762837c
    R255-02:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: R255-02
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 552
      - 552
      byte_range:
      - 150797
      - 151063
      five:
      - 266
      - 1
      - 0
      - 0
      - 5b109fe410c6
    D00-255-R2:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: D00-255-R2
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 553
      - 553
      byte_range:
      - 151063
      - 151328
      five:
      - 265
      - 1
      - 0
      - 0
      - 2c574cdc5496
    FORMAL-R2:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: FORMAL-R2
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 554
      - 554
      byte_range:
      - 151328
      - 151608
      five:
      - 280
      - 1
      - 0
      - 0
      - eb551bf30ae8
    R255-02-R2:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: R255-02-R2
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 555
      - 555
      byte_range:
      - 151608
      - 151874
      five:
      - 266
      - 1
      - 0
      - 0
      - c474d8d9f8fe
    D00-255-R3:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: D00-255-R3
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 556
      - 556
      byte_range:
      - 151874
      - 152139
      five:
      - 265
      - 1
      - 0
      - 0
      - d8f309c8ec26
    FORMAL-R3:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 22362563ee97
      blob: f0862c177dce
      key: FORMAL-R3
      used_at: 实际历史个人、集合或裁定签
      lines:
      - 557
      - 557
      byte_range:
      - 152139
      - 152419
      five:
      - 280
      - 1
      - 0
      - 0
      - eb3de671157b
  cut_bad_I255_origin:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: 22362563ee97
    blob: f0862c177dce
    key: 表格分隔行
    used_at: 结构定位
    lines:
    - 542
    - 542
    byte_range:
    - 148370
    - 148427
    five:
    - 57
    - 1
    - 0
    - 0
    - e00cbab24c4e
  native_return:
    ordinal: 692
    physical: 693
    utc: '2026-12-29T07:37:38.749Z'
    sha256_short12: 487bf66d87eb
technical_roots_and_document_summary:
  graphs:
  - 576
  - 534
  - 42
  - 534
  required_sample:
  - 96
  - 80
  - 16
  - 80
  document:
    now:
      EXPLICIT_OPEN: 84
      DIAGNOSIS_INFERRED: 40
      DIRECT_RETURN_WORDING: 32
    through_256_as_recorded:
      明确首退措辞: 36
      文字诊断推定: 42
      显式OPEN: 77
    old_151:
      维持已闭: 145
      本期单签闭合: 3
      本期文档首退: 2
      首退 OPEN: 1
    old_153:
      逐项明文: 105
      逐项文字诊断: 46
      实际独立成员签: 2
    separately_proven_personal_signs: 17
    after_256:
      CLOSED: 153
      OPEN: 3
  technical_against_current:
    editions: 83
    roots: 106
    frozen_fields: 1546
    first_fields: 1541
    criteria: 379
    conditionally_share_identity: 79
    either_direction_sufficiency: 0
  historical_graphs:
    groups: 70
    full:
    - 11526
    - 7254
    - 4272
    - 7398
    sample:
    - 2910
    - 1912
    - 998
    - 1988
  historical_sample:
  - 105
  - 9870
  historical_native_returns_unlocated: 80
original_quote_and_comparison:
  quote_counts:
    '247':
      original_tag_count: 29
      window_count: 29
      ordinary_heading_count: 0
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: 2d007caa6834
          blob: f2733104aad5
          key: '247'
          used_at: 各席原 P6 归属
          lines:
          - 233
          - 236
          byte_range:
          - 5829
          - 5916
          five:
          - 87
          - 4
          - 0
          - 0
          - bc872a5c2e98
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: 2d007caa6834
          blob: 62cc1f9d069d
          key: '247'
          used_at: 各席原 P6 归属
          lines:
          - 8155
          - 8476
          byte_range:
          - 139942
          - 150202
          five:
          - 10260
          - 322
          - 14
          - 242
          - 4074921f8a60
      formal_subset:
      - 28
      - 28
      - 0
      review:
      - 29
      - 28
      - 1
    '248':
      original_tag_count: 36
      window_count: 36
      ordinary_heading_count: 0
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: 773ea4f31cef
          blob: d912c83d761a
          key: '248'
          used_at: 各席原 P6 归属
          lines:
          - 1231
          - 1234
          byte_range:
          - 21461
          - 21548
          five:
          - 87
          - 4
          - 0
          - 0
          - 49d984388481
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: 773ea4f31cef
          blob: 7b22aedffeda
          key: '248'
          used_at: 各席原 P6 归属
          lines:
          - 1072
          - 1400
          byte_range:
          - 33606
          - 44267
          five:
          - 10661
          - 329
          - 0
          - 93
          - aecfd052802f
      formal_subset: null
      review:
      - 36
      - 36
      - 0
    '249':
      original_tag_count: 22
      window_count: 22
      ordinary_heading_count: 2
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: bd9bffee224a
          blob: a0c96d4d2698
          key: '249'
          used_at: 各席原 P6 归属
          lines:
          - 1078
          - 1081
          byte_range:
          - 23001
          - 23088
          five:
          - 87
          - 4
          - 0
          - 0
          - 8bd9b22259b0
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: bd9bffee224a
          blob: 7b62c227b4a1
          key: '249'
          used_at: 各席原 P6 归属
          lines:
          - 33223
          - 33438
          byte_range:
          - 725351
          - 731858
          five:
          - 6507
          - 216
          - 0
          - 103
          - 7c15307c197c
      formal_subset: null
      review:
      - 22
      - 22
      - 0
    '250':
      original_tag_count: 16
      window_count: 16
      ordinary_heading_count: 2
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: 9bb78cf23db5
          blob: f686d413b246
          key: '250'
          used_at: 各席原 P6 归属
          lines:
          - 859
          - 862
          byte_range:
          - 17654
          - 17741
          five:
          - 87
          - 4
          - 0
          - 0
          - 839df36ce253
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: 9bb78cf23db5
          blob: 6c980701b741
          key: '250'
          used_at: 各席原 P6 归属
          lines:
          - 210
          - 334
          byte_range:
          - 4768
          - 8885
          five:
          - 4117
          - 125
          - 0
          - 54
          - 47168b442809
      formal_subset: null
      review:
      - 16
      - 16
      - 0
    '251':
      original_tag_count: 9
      window_count: 9
      ordinary_heading_count: 11
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: da8485a61841
          blob: 046d95cd2a66
          key: '251'
          used_at: 各席原 P6 归属
          lines:
          - 41
          - 44
          byte_range:
          - 1967
          - 2052
          five:
          - 85
          - 4
          - 0
          - 0
          - 63e8e148cd65
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: da8485a61841
          blob: 37e3fd39418c
          key: '251'
          used_at: 各席原 P6 归属
          lines:
          - 1000
          - 1192
          byte_range:
          - 18813
          - 23301
          five:
          - 4488
          - 193
          - 0
          - 114
          - 48db27564953
      formal_subset: null
      review:
      - 9
      - 9
      - 0
    '252':
      original_tag_count: 31
      window_count: 31
      ordinary_heading_count: 14
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: 89d77ef909b3
          blob: 0cd120b670da
          key: '252'
          used_at: 各席原 P6 归属
          lines:
          - 104
          - 107
          byte_range:
          - 3069
          - 3155
          five:
          - 86
          - 4
          - 0
          - 0
          - fb5925488a8b
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: 89d77ef909b3
          blob: bcf2076259ec
          key: '252'
          used_at: 各席原 P6 归属
          lines:
          - 2546
          - 3011
          byte_range:
          - 47261
          - 60198
          five:
          - 12937
          - 466
          - 0
          - 270
          - b8659f87655a
      formal_subset: null
      review:
      - 31
      - 31
      - 0
    '253':
      original_tag_count: 19
      window_count: 19
      ordinary_heading_count: 10
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: fdcd684858e9
          blob: d516a4d65c72
          key: '253'
          used_at: 各席原 P6 归属
          lines:
          - 484
          - 487
          byte_range:
          - 9099
          - 9186
          five:
          - 87
          - 4
          - 0
          - 0
          - 6850e8595981
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: fdcd684858e9
          blob: 73135fab3f75
          key: '253'
          used_at: 各席原 P6 归属
          lines:
          - 2295
          - 2566
          byte_range:
          - 39934
          - 48226
          five:
          - 8292
          - 272
          - 0
          - 118
          - 3976c94c85c2
      formal_subset: null
      review:
      - 19
      - 19
      - 0
    '254':
      original_tag_count: 41
      window_count: 41
      ordinary_heading_count: 14
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: bb1d67b47a45
          blob: 3a1d851b2326
          key: '254'
          used_at: 各席原 P6 归属
          lines:
          - 2194
          - 2197
          byte_range:
          - 32501
          - 32588
          five:
          - 87
          - 4
          - 0
          - 0
          - 46f886db75a1
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: bb1d67b47a45
          blob: 3d3553992a45
          key: '254'
          used_at: 各席原 P6 归属
          lines:
          - 5184
          - 5641
          byte_range:
          - 76246
          - 92860
          five:
          - 16614
          - 458
          - 0
          - 192
          - '705650373158'
      formal_subset: null
      review:
      - 41
      - 41
      - 0
    '255':
      original_tag_count: 53
      window_count: 53
      ordinary_heading_count: 10
      source:
        manifest:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: b4b1e59d86a4
          blob: 28d7aee3ae5c
          key: '255'
          used_at: 各席原 P6 归属
          lines:
          - 757
          - 760
          byte_range:
          - 16070
          - 16157
          five:
          - 87
          - 4
          - 0
          - 0
          - c87205529efb
        actual_execution:
          path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/evidence.md
          ref: refs/heads/claude/dazzling-cori-q0dnyt
          version_short12: b4b1e59d86a4
          blob: ef1dfbefb283
          key: '255'
          used_at: 各席原 P6 归属
          lines:
          - 4834
          - 5559
          byte_range:
          - 82610
          - 104977
          five:
          - 22367
          - 726
          - 0
          - 300
          - 1c9925394fa3
      formal_subset: null
      review:
      - 53
      - 53
      - 0
    '256':
      original_tag_count: 11
      ordinary: 6
      independent:
      - 11
      - 11
      - 0
      source:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/evidence.md
        ref: refs/heads/claude/dazzling-cori-q0dnyt
        version_short12: 4adde1f6674e
        blob: 0189925fc493
        key: Q/O窗口
        used_at: 256 E 的正式与普通原字
        lines:
        - 1609
        - 1794
        byte_range:
        - 607987
        - 615149
        five:
        - 7162
        - 186
        - 0
        - 83
        - a2d0135fc44e
      review:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: b33d4ac74bd1
        blob: f3b1949a99cd
        key: 256独审 P6
        used_at: 256独审重计
        lines:
        - 148
        - 168
        byte_range:
        - 11043
        - 12370
        five:
        - 1327
        - 21
        - 0
        - 0
        - b7c0f80f8f4f
  review_rechecks:
    '245':
      actual_cells: 128
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 05c34fc66ec7
        blob: 79d6e7fabe27
        key: '245'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 202
        - 202
        byte_range:
        - 17291
        - 17756
        five:
        - 465
        - 1
        - 0
        - 0
        - 655088f37c1c
      scope: 规定样
    '246':
      actual_cells: 504
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 69bb35cdb2b7
        blob: 1ce26bc394dd
        key: '246'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 80
        - 80
        byte_range:
        - 3164
        - 3475
        five:
        - 311
        - 1
        - 0
        - 0
        - 8c06372ac45f
      scope: 全格
    '247':
      actual_cells: 448
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 2d92b602ff1a
        blob: b7c6bb58f22e
        key: '247'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 78
        - 78
        byte_range:
        - 3039
        - 3491
        five:
        - 452
        - 1
        - 0
        - 0
        - 38dd9a79dfc9
      scope: 全格
    '248':
      actual_cells: 504
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 22ba66977526
        blob: fdf994784d69
        key: '248'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 75
        - 75
        byte_range:
        - 3151
        - 3683
        five:
        - 532
        - 1
        - 0
        - 0
        - 3bb542aaf479
      scope: 全格
    '249':
      actual_cells: 432
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: f21383539878
        blob: cea3062261ef
        key: '249'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 76
        - 76
        byte_range:
        - 3037
        - 3661
        five:
        - 624
        - 1
        - 0
        - 0
        - d70965527364
      scope: 全格
    '250':
      actual_cells: 432
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 91e36d796a73
        blob: ea5c3bb6a5bf
        key: '250'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 78
        - 78
        byte_range:
        - 3137
        - 3735
        five:
        - 598
        - 1
        - 0
        - 0
        - d996d7b43730
      scope: 全格
    '251':
      actual_cells: 432
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-GPT-ENTRY-EXTENTS-251-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 23427e714412
        blob: 3d62518a2c5c
        key: '251'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 80
        - 80
        byte_range:
        - 3051
        - 3565
        five:
        - 514
        - 1
        - 0
        - 0
        - ab2f1bd21b51
      scope: 全格
    '252':
      actual_cells: 432
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-BPB-GEOMETRY-252-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 2c9f6ef2068c
        blob: 97cb126e184f
        key: '252'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 79
        - 79
        byte_range:
        - 3292
        - 3711
        five:
        - 419
        - 1
        - 0
        - 0
        - bc369da70064
      scope: 全格
    '253':
      actual_cells: 432
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: e0837647b02d
        blob: ba8eed7dcf0a
        key: '253'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 78
        - 78
        byte_range:
        - 3211
        - 3689
        five:
        - 478
        - 1
        - 0
        - 0
        - 9145a6f692ba
      scope: 全格
    '254':
      actual_cells: 432
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 3fbb4955681e
        blob: 419a0ae6a55a
        key: '254'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 205
        - 205
        byte_range:
        - 14314
        - 14850
        five:
        - 536
        - 1
        - 0
        - 0
        - 0db5d7e17da5
      scope: 全格
    '255':
      actual_cells: 432
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 22362563ee97
        blob: f0862c177dce
        key: '255'
        used_at: 具名独审该期实际全比或规定样原文
        lines:
        - 81
        - 81
        byte_range:
        - 3186
        - 3616
        five:
        - 430
        - 1
        - 0
        - 0
        - aca7f2e38084
      scope: 全格
    '256':
      actual_cells: 432
      scope: 全格
      source:
        path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256-review.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: b33d4ac74bd1
        blob: f3b1949a99cd
        key: 256双图结果
        used_at: 256独审实比432
        lines:
        - 119
        - 119
        byte_range:
        - 8429
        - 8894
        five:
        - 465
        - 1
        - 0
        - 0
        - f99c6c384b33
own_signed_sample_order:
- case
- edge
- A
- B
own_sample_coordinates:
  C08.E01:
    A:
      line:
        lines:
        - 1601
        - 1601
        byte_range:
        - 143546
        - 144535
        five:
        - 989
        - 1
        - 0
        - 0
        - 67238844a838
      payload:
        lines:
        - 1601
        - 1601
        byte_range:
        - 143561
        - 144534
        five:
        - 973
        - 0
        - 0
        - 0
        - 7c51b30530d1
    B:
      line:
        lines:
        - 1889
        - 1889
        byte_range:
        - 183156
        - 184375
        five:
        - 1219
        - 1
        - 0
        - 0
        - 89683ea4eda9
      payload:
        lines:
        - 1889
        - 1889
        byte_range:
        - 183209
        - 184372
        five:
        - 1163
        - 0
        - 0
        - 0
        - 97e2d09f5ec2
  C08.E02:
    A:
      line:
        lines:
        - 1602
        - 1602
        byte_range:
        - 144535
        - 145616
        five:
        - 1081
        - 1
        - 0
        - 0
        - a935288f8d99
      payload:
        lines:
        - 1602
        - 1602
        byte_range:
        - 144550
        - 145615
        five:
        - 1065
        - 0
        - 0
        - 0
        - 76d3f63ef418
    B:
      line:
        lines:
        - 1890
        - 1890
        byte_range:
        - 184375
        - 185663
        five:
        - 1288
        - 1
        - 0
        - 0
        - e2fd9c7a2e1a
      payload:
        lines:
        - 1890
        - 1890
        byte_range:
        - 184438
        - 185660
        five:
        - 1222
        - 0
        - 0
        - 0
        - e89fa096af5d
  C08.E03:
    A:
      line:
        lines:
        - 1603
        - 1603
        byte_range:
        - 145616
        - 146697
        five:
        - 1081
        - 1
        - 0
        - 0
        - c586c059cf5b
      payload:
        lines:
        - 1603
        - 1603
        byte_range:
        - 145631
        - 146696
        five:
        - 1065
        - 0
        - 0
        - 0
        - fea3e23ffca1
    B:
      line:
        lines:
        - 1891
        - 1891
        byte_range:
        - 185663
        - 186951
        five:
        - 1288
        - 1
        - 0
        - 0
        - 6487761e9f46
      payload:
        lines:
        - 1891
        - 1891
        byte_range:
        - 185726
        - 186948
        five:
        - 1222
        - 0
        - 0
        - 0
        - 4e4b5c15efe2
  C08.E04:
    A:
      line:
        lines:
        - 1604
        - 1604
        byte_range:
        - 146697
        - 147682
        five:
        - 985
        - 1
        - 0
        - 0
        - 8052e8574f41
      payload:
        lines:
        - 1604
        - 1604
        byte_range:
        - 146712
        - 147681
        five:
        - 969
        - 0
        - 0
        - 0
        - 309ddaf3754e
    B:
      line:
        lines:
        - 1892
        - 1892
        byte_range:
        - 186951
        - 188145
        five:
        - 1194
        - 1
        - 0
        - 0
        - b563260a6268
      payload:
        lines:
        - 1892
        - 1892
        byte_range:
        - 187008
        - 188142
        five:
        - 1134
        - 0
        - 0
        - 0
        - 2f4f37242ef5
  C08.E05:
    A:
      line:
        lines:
        - 1605
        - 1605
        byte_range:
        - 147682
        - 148805
        five:
        - 1123
        - 1
        - 0
        - 0
        - 596f0ad59de9
      payload:
        lines:
        - 1605
        - 1605
        byte_range:
        - 147697
        - 148804
        five:
        - 1107
        - 0
        - 0
        - 0
        - 6b99ad8bb39e
    B:
      line:
        lines:
        - 1893
        - 1893
        byte_range:
        - 188145
        - 189499
        five:
        - 1354
        - 1
        - 0
        - 0
        - 30df40486048
      payload:
        lines:
        - 1893
        - 1893
        byte_range:
        - 188202
        - 189496
        five:
        - 1294
        - 0
        - 0
        - 0
        - 93cf9c0dae78
  C08.E06:
    A:
      line:
        lines:
        - 1606
        - 1606
        byte_range:
        - 148805
        - 150148
        five:
        - 1343
        - 1
        - 0
        - 0
        - e36a01475787
      payload:
        lines:
        - 1606
        - 1606
        byte_range:
        - 148820
        - 150147
        five:
        - 1327
        - 0
        - 0
        - 0
        - ef6eb9e1a068
    B:
      line:
        lines:
        - 1894
        - 1894
        byte_range:
        - 189499
        - 191096
        five:
        - 1597
        - 1
        - 0
        - 0
        - 293d6fd8e0c7
      payload:
        lines:
        - 1894
        - 1894
        byte_range:
        - 189560
        - 191093
        five:
        - 1533
        - 0
        - 0
        - 0
        - 15f2313651c5
  C08.E07:
    A:
      line:
        lines:
        - 1607
        - 1607
        byte_range:
        - 150148
        - 151501
        five:
        - 1353
        - 1
        - 0
        - 0
        - d47ba9d59802
      payload:
        lines:
        - 1607
        - 1607
        byte_range:
        - 150163
        - 151500
        five:
        - 1337
        - 0
        - 0
        - 0
        - 678fa50249a1
    B:
      line:
        lines:
        - 1895
        - 1895
        byte_range:
        - 191096
        - 192703
        five:
        - 1607
        - 1
        - 0
        - 0
        - d0fca14c3391
      payload:
        lines:
        - 1895
        - 1895
        byte_range:
        - 191157
        - 192700
        five:
        - 1543
        - 0
        - 0
        - 0
        - f9c01ade4f37
  C08.E08:
    A:
      line:
        lines:
        - 1608
        - 1608
        byte_range:
        - 151501
        - 152874
        five:
        - 1373
        - 1
        - 0
        - 0
        - 08e90b5697d6
      payload:
        lines:
        - 1608
        - 1608
        byte_range:
        - 151516
        - 152873
        five:
        - 1357
        - 0
        - 0
        - 0
        - ebfb7585a581
    B:
      line:
        lines:
        - 1896
        - 1896
        byte_range:
        - 192703
        - 194334
        five:
        - 1631
        - 1
        - 0
        - 0
        - 3f8d6952c424
      payload:
        lines:
        - 1896
        - 1896
        byte_range:
        - 192764
        - 194331
        five:
        - 1567
        - 0
        - 0
        - 0
        - 4134353a2202
  C08.E09:
    A:
      line:
        lines:
        - 1609
        - 1609
        byte_range:
        - 152874
        - 154265
        five:
        - 1391
        - 1
        - 0
        - 0
        - 14d57f9666be
      payload:
        lines:
        - 1609
        - 1609
        byte_range:
        - 152889
        - 154264
        five:
        - 1375
        - 0
        - 0
        - 0
        - f43d0eb6fede
    B:
      line:
        lines:
        - 1897
        - 1897
        byte_range:
        - 194334
        - 195983
        five:
        - 1649
        - 1
        - 0
        - 0
        - 3f8fb0e4c2ea
      payload:
        lines:
        - 1897
        - 1897
        byte_range:
        - 194395
        - 195980
        five:
        - 1585
        - 0
        - 0
        - 0
        - 9175e832c88a
  C08.E10:
    A:
      line:
        lines:
        - 1610
        - 1610
        byte_range:
        - 154265
        - 155297
        five:
        - 1032
        - 1
        - 0
        - 0
        - 199a1b17dbf3
      payload:
        lines:
        - 1610
        - 1610
        byte_range:
        - 154280
        - 155296
        five:
        - 1016
        - 0
        - 0
        - 0
        - 0143dc4698a5
    B:
      line:
        lines:
        - 1898
        - 1898
        byte_range:
        - 195983
        - 197243
        five:
        - 1260
        - 1
        - 0
        - 0
        - 6cb9263b51f2
      payload:
        lines:
        - 1898
        - 1898
        byte_range:
        - 196052
        - 197240
        five:
        - 1188
        - 0
        - 0
        - 0
        - f01b4de85dcb
  C08.E11:
    A:
      line:
        lines:
        - 1611
        - 1611
        byte_range:
        - 155297
        - 156642
        five:
        - 1345
        - 1
        - 0
        - 0
        - 289ecbfd77d7
      payload:
        lines:
        - 1611
        - 1611
        byte_range:
        - 155312
        - 156641
        five:
        - 1329
        - 0
        - 0
        - 0
        - 33615b6f8644
    B:
      line:
        lines:
        - 1899
        - 1899
        byte_range:
        - 197243
        - 198841
        five:
        - 1598
        - 1
        - 0
        - 0
        - 039457d056ae
      payload:
        lines:
        - 1899
        - 1899
        byte_range:
        - 197311
        - 198838
        five:
        - 1527
        - 0
        - 0
        - 0
        - 2e1605a96891
  C08.E12:
    A:
      line:
        lines:
        - 1612
        - 1612
        byte_range:
        - 156642
        - 158140
        five:
        - 1498
        - 1
        - 0
        - 0
        - 94e1dae8c88e
      payload:
        lines:
        - 1612
        - 1612
        byte_range:
        - 156657
        - 158139
        five:
        - 1482
        - 0
        - 0
        - 0
        - 4345db802969
    B:
      line:
        lines:
        - 1900
        - 1900
        byte_range:
        - 198841
        - 200623
        five:
        - 1782
        - 1
        - 0
        - 0
        - c65c51659697
      payload:
        lines:
        - 1900
        - 1900
        byte_range:
        - 198909
        - 200620
        five:
        - 1711
        - 0
        - 0
        - 0
        - 3e696aa5fd6a
  C19.E01:
    A:
      line:
        lines:
        - 1733
        - 1733
        byte_range:
        - 307413
        - 308408
        five:
        - 995
        - 1
        - 0
        - 0
        - 819461dc0b7a
      payload:
        lines:
        - 1733
        - 1733
        byte_range:
        - 307428
        - 308407
        five:
        - 979
        - 0
        - 0
        - 0
        - da87682d9339
    B:
      line:
        lines:
        - 2021
        - 2021
        byte_range:
        - 378984
        - 380209
        five:
        - 1225
        - 1
        - 0
        - 0
        - a2345e1aa7f7
      payload:
        lines:
        - 2021
        - 2021
        byte_range:
        - 379037
        - 380206
        five:
        - 1169
        - 0
        - 0
        - 0
        - ddfc27669149
  C19.E02:
    A:
      line:
        lines:
        - 1734
        - 1734
        byte_range:
        - 308408
        - 309490
        five:
        - 1082
        - 1
        - 0
        - 0
        - 63ccfce82323
      payload:
        lines:
        - 1734
        - 1734
        byte_range:
        - 308423
        - 309489
        five:
        - 1066
        - 0
        - 0
        - 0
        - ce7f949e0beb
    B:
      line:
        lines:
        - 2022
        - 2022
        byte_range:
        - 380209
        - 381495
        five:
        - 1286
        - 1
        - 0
        - 0
        - c362a4845665
      payload:
        lines:
        - 2022
        - 2022
        byte_range:
        - 380272
        - 381492
        five:
        - 1220
        - 0
        - 0
        - 0
        - 0af16ef2cf7e
  C19.E03:
    A:
      line:
        lines:
        - 1735
        - 1735
        byte_range:
        - 309490
        - 310572
        five:
        - 1082
        - 1
        - 0
        - 0
        - 4378e59ba157
      payload:
        lines:
        - 1735
        - 1735
        byte_range:
        - 309505
        - 310571
        five:
        - 1066
        - 0
        - 0
        - 0
        - dc2d10c27891
    B:
      line:
        lines:
        - 2023
        - 2023
        byte_range:
        - 381495
        - 382781
        five:
        - 1286
        - 1
        - 0
        - 0
        - cc2c5fcda9bf
      payload:
        lines:
        - 2023
        - 2023
        byte_range:
        - 381558
        - 382778
        five:
        - 1220
        - 0
        - 0
        - 0
        - 245f16105f6a
  C19.E04:
    A:
      line:
        lines:
        - 1736
        - 1736
        byte_range:
        - 310572
        - 311557
        five:
        - 985
        - 1
        - 0
        - 0
        - c4938b3d1094
      payload:
        lines:
        - 1736
        - 1736
        byte_range:
        - 310587
        - 311556
        five:
        - 969
        - 0
        - 0
        - 0
        - c30a6ba452bd
    B:
      line:
        lines:
        - 2024
        - 2024
        byte_range:
        - 382781
        - 383975
        five:
        - 1194
        - 1
        - 0
        - 0
        - a3468a012806
      payload:
        lines:
        - 2024
        - 2024
        byte_range:
        - 382838
        - 383972
        five:
        - 1134
        - 0
        - 0
        - 0
        - d3c0692342c6
  C19.E05:
    A:
      line:
        lines:
        - 1737
        - 1737
        byte_range:
        - 311557
        - 312680
        five:
        - 1123
        - 1
        - 0
        - 0
        - ab93c638478e
      payload:
        lines:
        - 1737
        - 1737
        byte_range:
        - 311572
        - 312679
        five:
        - 1107
        - 0
        - 0
        - 0
        - ed35c1689603
    B:
      line:
        lines:
        - 2025
        - 2025
        byte_range:
        - 383975
        - 385329
        five:
        - 1354
        - 1
        - 0
        - 0
        - 88a6ef5f68c8
      payload:
        lines:
        - 2025
        - 2025
        byte_range:
        - 384032
        - 385326
        five:
        - 1294
        - 0
        - 0
        - 0
        - eeada381244b
  C19.E06:
    A:
      line:
        lines:
        - 1738
        - 1738
        byte_range:
        - 312680
        - 314022
        five:
        - 1342
        - 1
        - 0
        - 0
        - 82ff076aca0c
      payload:
        lines:
        - 1738
        - 1738
        byte_range:
        - 312695
        - 314021
        five:
        - 1326
        - 0
        - 0
        - 0
        - 7fc909311914
    B:
      line:
        lines:
        - 2026
        - 2026
        byte_range:
        - 385329
        - 386921
        five:
        - 1592
        - 1
        - 0
        - 0
        - 58e3cf228757
      payload:
        lines:
        - 2026
        - 2026
        byte_range:
        - 385390
        - 386918
        five:
        - 1528
        - 0
        - 0
        - 0
        - 93c5344eef7f
  C19.E07:
    A:
      line:
        lines:
        - 1739
        - 1739
        byte_range:
        - 314022
        - 315374
        five:
        - 1352
        - 1
        - 0
        - 0
        - f3ada33b1fcc
      payload:
        lines:
        - 1739
        - 1739
        byte_range:
        - 314037
        - 315373
        five:
        - 1336
        - 0
        - 0
        - 0
        - ffe3693b992a
    B:
      line:
        lines:
        - 2027
        - 2027
        byte_range:
        - 386921
        - 388523
        five:
        - 1602
        - 1
        - 0
        - 0
        - 17df67f40f56
      payload:
        lines:
        - 2027
        - 2027
        byte_range:
        - 386982
        - 388520
        five:
        - 1538
        - 0
        - 0
        - 0
        - e6b781514f40
  C19.E08:
    A:
      line:
        lines:
        - 1740
        - 1740
        byte_range:
        - 315374
        - 316672
        five:
        - 1298
        - 1
        - 0
        - 0
        - f3a1a6c1bd00
      payload:
        lines:
        - 1740
        - 1740
        byte_range:
        - 315389
        - 316671
        five:
        - 1282
        - 0
        - 0
        - 0
        - 64ab40a12622
    B:
      line:
        lines:
        - 2028
        - 2028
        byte_range:
        - 388523
        - 390047
        five:
        - 1524
        - 1
        - 0
        - 0
        - e0cd37364ec9
      payload:
        lines:
        - 2028
        - 2028
        byte_range:
        - 388584
        - 390044
        five:
        - 1460
        - 0
        - 0
        - 0
        - 6215a0b18dd8
  C19.E09:
    A:
      line:
        lines:
        - 1741
        - 1741
        byte_range:
        - 316672
        - 318068
        five:
        - 1396
        - 1
        - 0
        - 0
        - 3450ffdae337
      payload:
        lines:
        - 1741
        - 1741
        byte_range:
        - 316687
        - 318067
        five:
        - 1380
        - 0
        - 0
        - 0
        - 7adc848c051c
    B:
      line:
        lines:
        - 2029
        - 2029
        byte_range:
        - 390047
        - 391697
        five:
        - 1650
        - 1
        - 0
        - 0
        - 445c1a115b50
      payload:
        lines:
        - 2029
        - 2029
        byte_range:
        - 390108
        - 391694
        five:
        - 1586
        - 0
        - 0
        - 0
        - 60d8fa946a41
  C19.E10:
    A:
      line:
        lines:
        - 1742
        - 1742
        byte_range:
        - 318068
        - 319102
        five:
        - 1034
        - 1
        - 0
        - 0
        - 8fbecf1a0684
      payload:
        lines:
        - 1742
        - 1742
        byte_range:
        - 318083
        - 319101
        five:
        - 1018
        - 0
        - 0
        - 0
        - 46629275fbe7
    B:
      line:
        lines:
        - 2030
        - 2030
        byte_range:
        - 391697
        - 392959
        five:
        - 1262
        - 1
        - 0
        - 0
        - c1c8d8014b00
      payload:
        lines:
        - 2030
        - 2030
        byte_range:
        - 391766
        - 392956
        five:
        - 1190
        - 0
        - 0
        - 0
        - c09e103bec63
  C19.E11:
    A:
      line:
        lines:
        - 1743
        - 1743
        byte_range:
        - 319102
        - 320447
        five:
        - 1345
        - 1
        - 0
        - 0
        - b9bb08854041
      payload:
        lines:
        - 1743
        - 1743
        byte_range:
        - 319117
        - 320446
        five:
        - 1329
        - 0
        - 0
        - 0
        - 3e2c972e23f3
    B:
      line:
        lines:
        - 2031
        - 2031
        byte_range:
        - 392959
        - 394557
        five:
        - 1598
        - 1
        - 0
        - 0
        - c13be8b2224b
      payload:
        lines:
        - 2031
        - 2031
        byte_range:
        - 393027
        - 394554
        five:
        - 1527
        - 0
        - 0
        - 0
        - f10bc8974fdd
  C19.E12:
    A:
      line:
        lines:
        - 1744
        - 1744
        byte_range:
        - 320447
        - 322418
        five:
        - 1971
        - 1
        - 0
        - 0
        - 6a996f66ff67
      payload:
        lines:
        - 1744
        - 1744
        byte_range:
        - 320462
        - 322417
        five:
        - 1955
        - 0
        - 0
        - 0
        - dfde9e0f33d4
    B:
      line:
        lines:
        - 2032
        - 2032
        byte_range:
        - 394557
        - 396884
        five:
        - 2327
        - 1
        - 0
        - 0
        - eccce062537b
      payload:
        lines:
        - 2032
        - 2032
        byte_range:
        - 394625
        - 396881
        five:
        - 2256
        - 0
        - 0
        - 0
        - 6e45db2620c8
  C22.E01:
    A:
      line:
        lines:
        - 1769
        - 1769
        byte_range:
        - 349816
        - 350610
        five:
        - 794
        - 1
        - 0
        - 0
        - ec267e268c4d
      payload:
        lines:
        - 1769
        - 1769
        byte_range:
        - 349831
        - 350609
        five:
        - 778
        - 0
        - 0
        - 0
        - 9bd3c9c265d8
    B:
      line:
        lines:
        - 2057
        - 2057
        byte_range:
        - 429745
        - 430739
        five:
        - 994
        - 1
        - 0
        - 0
        - fbe4834af2cb
      payload:
        lines:
        - 2057
        - 2057
        byte_range:
        - 429798
        - 430736
        five:
        - 938
        - 0
        - 0
        - 0
        - a23389daafe5
  C22.E02:
    A:
      line:
        lines:
        - 1770
        - 1770
        byte_range:
        - 350610
        - 351443
        five:
        - 833
        - 1
        - 0
        - 0
        - deb9903c895d
      payload:
        lines:
        - 1770
        - 1770
        byte_range:
        - 350625
        - 351442
        five:
        - 817
        - 0
        - 0
        - 0
        - d3721b7187bf
    B:
      line:
        lines:
        - 2058
        - 2058
        byte_range:
        - 430739
        - 431768
        five:
        - 1029
        - 1
        - 0
        - 0
        - 0f956bb7e81a
      payload:
        lines:
        - 2058
        - 2058
        byte_range:
        - 430802
        - 431765
        five:
        - 963
        - 0
        - 0
        - 0
        - 99e6389ffa35
  C22.E03:
    A:
      line:
        lines:
        - 1771
        - 1771
        byte_range:
        - 351443
        - 352276
        five:
        - 833
        - 1
        - 0
        - 0
        - e58ee6734007
      payload:
        lines:
        - 1771
        - 1771
        byte_range:
        - 351458
        - 352275
        five:
        - 817
        - 0
        - 0
        - 0
        - 35d55bc97784
    B:
      line:
        lines:
        - 2059
        - 2059
        byte_range:
        - 431768
        - 432797
        five:
        - 1029
        - 1
        - 0
        - 0
        - de1b313fbc50
      payload:
        lines:
        - 2059
        - 2059
        byte_range:
        - 431831
        - 432794
        five:
        - 963
        - 0
        - 0
        - 0
        - ae87411ca231
  C22.E04:
    A:
      line:
        lines:
        - 1772
        - 1772
        byte_range:
        - 352276
        - 353261
        five:
        - 985
        - 1
        - 0
        - 0
        - d8186d60fec8
      payload:
        lines:
        - 1772
        - 1772
        byte_range:
        - 352291
        - 353260
        five:
        - 969
        - 0
        - 0
        - 0
        - f73fd5a60bbb
    B:
      line:
        lines:
        - 2060
        - 2060
        byte_range:
        - 432797
        - 433991
        five:
        - 1194
        - 1
        - 0
        - 0
        - 45b65f98bddb
      payload:
        lines:
        - 2060
        - 2060
        byte_range:
        - 432854
        - 433988
        five:
        - 1134
        - 0
        - 0
        - 0
        - 7f07b0b280c9
  C22.E05:
    A:
      line:
        lines:
        - 1773
        - 1773
        byte_range:
        - 353261
        - 354384
        five:
        - 1123
        - 1
        - 0
        - 0
        - 57acb7ca6ab6
      payload:
        lines:
        - 1773
        - 1773
        byte_range:
        - 353276
        - 354383
        five:
        - 1107
        - 0
        - 0
        - 0
        - c1ca51f8aaed
    B:
      line:
        lines:
        - 2061
        - 2061
        byte_range:
        - 433991
        - 435345
        five:
        - 1354
        - 1
        - 0
        - 0
        - 8c73318ee458
      payload:
        lines:
        - 2061
        - 2061
        byte_range:
        - 434048
        - 435342
        five:
        - 1294
        - 0
        - 0
        - 0
        - 7ea0b69f8c96
  C22.E06:
    A:
      line:
        lines:
        - 1774
        - 1774
        byte_range:
        - 354384
        - 355330
        five:
        - 946
        - 1
        - 0
        - 0
        - 7f00201a2293
      payload:
        lines:
        - 1774
        - 1774
        byte_range:
        - 354399
        - 355329
        five:
        - 930
        - 0
        - 0
        - 0
        - 28e6cc1657c4
    B:
      line:
        lines:
        - 2062
        - 2062
        byte_range:
        - 435345
        - 436515
        five:
        - 1170
        - 1
        - 0
        - 0
        - 7252db6c7b15
      payload:
        lines:
        - 2062
        - 2062
        byte_range:
        - 435406
        - 436512
        five:
        - 1106
        - 0
        - 0
        - 0
        - 86ba7c1a1bb9
  C22.E07:
    A:
      line:
        lines:
        - 1775
        - 1775
        byte_range:
        - 355330
        - 356280
        five:
        - 950
        - 1
        - 0
        - 0
        - 61c5963afcf5
      payload:
        lines:
        - 1775
        - 1775
        byte_range:
        - 355345
        - 356279
        five:
        - 934
        - 0
        - 0
        - 0
        - 0574202aacc8
    B:
      line:
        lines:
        - 2063
        - 2063
        byte_range:
        - 436515
        - 437689
        five:
        - 1174
        - 1
        - 0
        - 0
        - 62985d0349c0
      payload:
        lines:
        - 2063
        - 2063
        byte_range:
        - 436576
        - 437686
        five:
        - 1110
        - 0
        - 0
        - 0
        - 95b3d2d0223d
  C22.E08:
    A:
      line:
        lines:
        - 1776
        - 1776
        byte_range:
        - 356280
        - 357243
        five:
        - 963
        - 1
        - 0
        - 0
        - a066f0c2c93d
      payload:
        lines:
        - 1776
        - 1776
        byte_range:
        - 356295
        - 357242
        five:
        - 947
        - 0
        - 0
        - 0
        - ef65d5653190
    B:
      line:
        lines:
        - 2064
        - 2064
        byte_range:
        - 437689
        - 438878
        five:
        - 1189
        - 1
        - 0
        - 0
        - ac99e5eb1363
      payload:
        lines:
        - 2064
        - 2064
        byte_range:
        - 437750
        - 438875
        five:
        - 1125
        - 0
        - 0
        - 0
        - 5eee615006e2
  C22.E09:
    A:
      line:
        lines:
        - 1777
        - 1777
        byte_range:
        - 357243
        - 358214
        five:
        - 971
        - 1
        - 0
        - 0
        - b612f6b957a4
      payload:
        lines:
        - 1777
        - 1777
        byte_range:
        - 357258
        - 358213
        five:
        - 955
        - 0
        - 0
        - 0
        - cb43fcbaad2e
    B:
      line:
        lines:
        - 2065
        - 2065
        byte_range:
        - 438878
        - 440075
        five:
        - 1197
        - 1
        - 0
        - 0
        - ba2c870c5c33
      payload:
        lines:
        - 2065
        - 2065
        byte_range:
        - 438939
        - 440072
        five:
        - 1133
        - 0
        - 0
        - 0
        - 55746053d586
  C22.E10:
    A:
      line:
        lines:
        - 1778
        - 1778
        byte_range:
        - 358214
        - 359248
        five:
        - 1034
        - 1
        - 0
        - 0
        - 8da9e4f90171
      payload:
        lines:
        - 1778
        - 1778
        byte_range:
        - 358229
        - 359247
        five:
        - 1018
        - 0
        - 0
        - 0
        - 78b490bbc7d9
    B:
      line:
        lines:
        - 2066
        - 2066
        byte_range:
        - 440075
        - 441337
        five:
        - 1262
        - 1
        - 0
        - 0
        - 9ee3da36b9bc
      payload:
        lines:
        - 2066
        - 2066
        byte_range:
        - 440144
        - 441334
        five:
        - 1190
        - 0
        - 0
        - 0
        - b9249b3f6536
  C22.E11:
    A:
      line:
        lines:
        - 1779
        - 1779
        byte_range:
        - 359248
        - 360593
        five:
        - 1345
        - 1
        - 0
        - 0
        - a7c508cc0a04
      payload:
        lines:
        - 1779
        - 1779
        byte_range:
        - 359263
        - 360592
        five:
        - 1329
        - 0
        - 0
        - 0
        - ffcc3821a8e9
    B:
      line:
        lines:
        - 2067
        - 2067
        byte_range:
        - 441337
        - 442935
        five:
        - 1598
        - 1
        - 0
        - 0
        - 9ab314c620e7
      payload:
        lines:
        - 2067
        - 2067
        byte_range:
        - 441405
        - 442932
        five:
        - 1527
        - 0
        - 0
        - 0
        - 5fe3b38e440b
  C22.E12:
    A:
      line:
        lines:
        - 1780
        - 1780
        byte_range:
        - 360593
        - 362560
        five:
        - 1967
        - 1
        - 0
        - 0
        - 7f6ce1e7e9f9
      payload:
        lines:
        - 1780
        - 1780
        byte_range:
        - 360608
        - 362559
        five:
        - 1951
        - 0
        - 0
        - 0
        - 9a6e0a4c7141
    B:
      line:
        lines:
        - 2068
        - 2068
        byte_range:
        - 442935
        - 445258
        five:
        - 2323
        - 1
        - 0
        - 0
        - 693ba55f3fbe
      payload:
        lines:
        - 2068
        - 2068
        byte_range:
        - 443003
        - 445255
        five:
        - 2252
        - 0
        - 0
        - 0
        - b143dd7074ba
  C24.E01:
    A:
      line:
        lines:
        - 1793
        - 1793
        byte_range:
        - 374954
        - 375943
        five:
        - 989
        - 1
        - 0
        - 0
        - 1b9de3b19478
      payload:
        lines:
        - 1793
        - 1793
        byte_range:
        - 374969
        - 375942
        five:
        - 973
        - 0
        - 0
        - 0
        - 75f67450c12d
    B:
      line:
        lines:
        - 2081
        - 2081
        byte_range:
        - 460236
        - 461455
        five:
        - 1219
        - 1
        - 0
        - 0
        - 973f27b34456
      payload:
        lines:
        - 2081
        - 2081
        byte_range:
        - 460289
        - 461452
        five:
        - 1163
        - 0
        - 0
        - 0
        - ca2ba0aeb884
  C24.E02:
    A:
      line:
        lines:
        - 1794
        - 1794
        byte_range:
        - 375943
        - 377024
        five:
        - 1081
        - 1
        - 0
        - 0
        - 8369ae6132b6
      payload:
        lines:
        - 1794
        - 1794
        byte_range:
        - 375958
        - 377023
        five:
        - 1065
        - 0
        - 0
        - 0
        - 1eb215a33b3e
    B:
      line:
        lines:
        - 2082
        - 2082
        byte_range:
        - 461455
        - 462743
        five:
        - 1288
        - 1
        - 0
        - 0
        - e7f60e09dc17
      payload:
        lines:
        - 2082
        - 2082
        byte_range:
        - 461518
        - 462740
        five:
        - 1222
        - 0
        - 0
        - 0
        - 8055edcdaeaa
  C24.E03:
    A:
      line:
        lines:
        - 1795
        - 1795
        byte_range:
        - 377024
        - 378105
        five:
        - 1081
        - 1
        - 0
        - 0
        - 4263899ae34f
      payload:
        lines:
        - 1795
        - 1795
        byte_range:
        - 377039
        - 378104
        five:
        - 1065
        - 0
        - 0
        - 0
        - 10fc26dc176d
    B:
      line:
        lines:
        - 2083
        - 2083
        byte_range:
        - 462743
        - 464031
        five:
        - 1288
        - 1
        - 0
        - 0
        - 0eeab06b407a
      payload:
        lines:
        - 2083
        - 2083
        byte_range:
        - 462806
        - 464028
        five:
        - 1222
        - 0
        - 0
        - 0
        - 7e01b82dc4e1
  C24.E04:
    A:
      line:
        lines:
        - 1796
        - 1796
        byte_range:
        - 378105
        - 379090
        five:
        - 985
        - 1
        - 0
        - 0
        - 0905649b0c43
      payload:
        lines:
        - 1796
        - 1796
        byte_range:
        - 378120
        - 379089
        five:
        - 969
        - 0
        - 0
        - 0
        - c2487f7ac1e6
    B:
      line:
        lines:
        - 2084
        - 2084
        byte_range:
        - 464031
        - 465225
        five:
        - 1194
        - 1
        - 0
        - 0
        - a0d31800358f
      payload:
        lines:
        - 2084
        - 2084
        byte_range:
        - 464088
        - 465222
        five:
        - 1134
        - 0
        - 0
        - 0
        - d8a310870f54
  C24.E05:
    A:
      line:
        lines:
        - 1797
        - 1797
        byte_range:
        - 379090
        - 380213
        five:
        - 1123
        - 1
        - 0
        - 0
        - a9c1a96dc7c2
      payload:
        lines:
        - 1797
        - 1797
        byte_range:
        - 379105
        - 380212
        five:
        - 1107
        - 0
        - 0
        - 0
        - c125c0076991
    B:
      line:
        lines:
        - 2085
        - 2085
        byte_range:
        - 465225
        - 466579
        five:
        - 1354
        - 1
        - 0
        - 0
        - 54500ddff3da
      payload:
        lines:
        - 2085
        - 2085
        byte_range:
        - 465282
        - 466576
        five:
        - 1294
        - 0
        - 0
        - 0
        - f0c7a3a3d2a2
  C24.E06:
    A:
      line:
        lines:
        - 1798
        - 1798
        byte_range:
        - 380213
        - 381578
        five:
        - 1365
        - 1
        - 0
        - 0
        - 8849395041ae
      payload:
        lines:
        - 1798
        - 1798
        byte_range:
        - 380228
        - 381577
        five:
        - 1349
        - 0
        - 0
        - 0
        - b3d098b9619c
    B:
      line:
        lines:
        - 2086
        - 2086
        byte_range:
        - 466579
        - 468204
        five:
        - 1625
        - 1
        - 0
        - 0
        - ba468dee7583
      payload:
        lines:
        - 2086
        - 2086
        byte_range:
        - 466640
        - 468201
        five:
        - 1561
        - 0
        - 0
        - 0
        - e0db59ba2a07
  C24.E07:
    A:
      line:
        lines:
        - 1799
        - 1799
        byte_range:
        - 381578
        - 382951
        five:
        - 1373
        - 1
        - 0
        - 0
        - c263bade9565
      payload:
        lines:
        - 1799
        - 1799
        byte_range:
        - 381593
        - 382950
        five:
        - 1357
        - 0
        - 0
        - 0
        - a0d9a2865702
    B:
      line:
        lines:
        - 2087
        - 2087
        byte_range:
        - 468204
        - 469837
        five:
        - 1633
        - 1
        - 0
        - 0
        - c5973a05f9fc
      payload:
        lines:
        - 2087
        - 2087
        byte_range:
        - 468265
        - 469834
        five:
        - 1569
        - 0
        - 0
        - 0
        - 384d114bfd8c
  C24.E08:
    A:
      line:
        lines:
        - 1800
        - 1800
        byte_range:
        - 382951
        - 384340
        five:
        - 1389
        - 1
        - 0
        - 0
        - 459de8df16b4
      payload:
        lines:
        - 1800
        - 1800
        byte_range:
        - 382966
        - 384339
        five:
        - 1373
        - 0
        - 0
        - 0
        - 1f3ebe9d0c86
    B:
      line:
        lines:
        - 2088
        - 2088
        byte_range:
        - 469837
        - 471484
        five:
        - 1647
        - 1
        - 0
        - 0
        - d56eb31e51f4
      payload:
        lines:
        - 2088
        - 2088
        byte_range:
        - 469898
        - 471481
        five:
        - 1583
        - 0
        - 0
        - 0
        - ab1384c8bd2b
  C24.E09:
    A:
      line:
        lines:
        - 1801
        - 1801
        byte_range:
        - 384340
        - 385745
        five:
        - 1405
        - 1
        - 0
        - 0
        - 862396d59ac0
      payload:
        lines:
        - 1801
        - 1801
        byte_range:
        - 384355
        - 385744
        five:
        - 1389
        - 0
        - 0
        - 0
        - f6dbee1441a1
    B:
      line:
        lines:
        - 2089
        - 2089
        byte_range:
        - 471484
        - 473147
        five:
        - 1663
        - 1
        - 0
        - 0
        - 7ac0fbd3feac
      payload:
        lines:
        - 2089
        - 2089
        byte_range:
        - 471545
        - 473144
        five:
        - 1599
        - 0
        - 0
        - 0
        - a818919e048e
  C24.E10:
    A:
      line:
        lines:
        - 1802
        - 1802
        byte_range:
        - 385745
        - 386779
        five:
        - 1034
        - 1
        - 0
        - 0
        - bac0eff24bec
      payload:
        lines:
        - 1802
        - 1802
        byte_range:
        - 385760
        - 386778
        five:
        - 1018
        - 0
        - 0
        - 0
        - e989d6489a67
    B:
      line:
        lines:
        - 2090
        - 2090
        byte_range:
        - 473147
        - 474409
        five:
        - 1262
        - 1
        - 0
        - 0
        - 598cbe95f118
      payload:
        lines:
        - 2090
        - 2090
        byte_range:
        - 473216
        - 474406
        five:
        - 1190
        - 0
        - 0
        - 0
        - a2dbed0c76dd
  C24.E11:
    A:
      line:
        lines:
        - 1803
        - 1803
        byte_range:
        - 386779
        - 388140
        five:
        - 1361
        - 1
        - 0
        - 0
        - da303441fd79
      payload:
        lines:
        - 1803
        - 1803
        byte_range:
        - 386794
        - 388139
        five:
        - 1345
        - 0
        - 0
        - 0
        - fc7b677ca838
    B:
      line:
        lines:
        - 2091
        - 2091
        byte_range:
        - 474409
        - 476023
        five:
        - 1614
        - 1
        - 0
        - 0
        - 55276f0e5e3b
      payload:
        lines:
        - 2091
        - 2091
        byte_range:
        - 474477
        - 476020
        five:
        - 1543
        - 0
        - 0
        - 0
        - fa0728ca6045
  C24.E12:
    A:
      line:
        lines:
        - 1804
        - 1804
        byte_range:
        - 388140
        - 390127
        five:
        - 1987
        - 1
        - 0
        - 0
        - 20c1f3df6774
      payload:
        lines:
        - 1804
        - 1804
        byte_range:
        - 388155
        - 390126
        five:
        - 1971
        - 0
        - 0
        - 0
        - 2d81d71bb5d8
    B:
      line:
        lines:
        - 2092
        - 2092
        byte_range:
        - 476023
        - 478366
        five:
        - 2343
        - 1
        - 0
        - 0
        - 473f769be06f
      payload:
        lines:
        - 2092
        - 2092
        byte_range:
        - 476091
        - 478363
        five:
        - 2272
        - 0
        - 0
        - 0
        - 0e3c0ffe48ed
~~~

## 三棵树的分支探针

分支身份由完整 ref 和提交对象核定。固定 time 与当前 direct master 的两探针同 Blob，历史 master 的原行分别保留。这里各 Debug/Release 条件均为固定文本。

~~~yaml
time:
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 6019436417ad
  key: CF
  used_at: 固定分支探针原行，分支身份由 ref 和提交对象核定
  lines:
  - 41
  - 41
  byte_range:
  - 1339
  - 1381
  five:
  - 42
  - 1
  - 0
  - 1
  - cbbe2a0a6613
  raw: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 2e9d5b195559
  key: PN
  used_at: 固定分支探针原行，分支身份由 ref 和提交对象核定
  lines:
  - 79
  - 79
  byte_range:
  - 2285
  - 2317
  five:
  - 32
  - 1
  - 0
  - 1
  - fbc05cdd7f27
  raw: "\tthis_cpu = smp_processor_id();\n"
live:
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/master
  version_short12: 265f8a5a04cd
  blob: 6019436417ad
  key: CF
  used_at: 固定分支探针原行，分支身份由 ref 和提交对象核定
  lines:
  - 41
  - 41
  byte_range:
  - 1339
  - 1381
  five:
  - 42
  - 1
  - 0
  - 1
  - cbbe2a0a6613
  raw: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/master
  version_short12: 265f8a5a04cd
  blob: 2e9d5b195559
  key: PN
  used_at: 固定分支探针原行，分支身份由 ref 和提交对象核定
  lines:
  - 79
  - 79
  byte_range:
  - 2285
  - 2317
  five:
  - 32
  - 1
  - 0
  - 1
  - fbc05cdd7f27
  raw: "\tthis_cpu = smp_processor_id();\n"
historical:
- path: mykernel/scripts/options_flags.cmake
  ref: refs/heads/master
  version_short12: e8e60cd19540
  blob: 69f129d529fe
  key: CF
  used_at: 固定分支探针原行，分支身份由 ref 和提交对象核定
  lines:
  - 40
  - 40
  byte_range:
  - 1317
  - 1346
  five:
  - 29
  - 1
  - 0
  - 1
  - c507a180ec1d
  raw: "\t-m64 -mcmodel=large -fPIE \\\n"
- path: mykernel/debug/panic.c
  ref: refs/heads/master
  version_short12: e8e60cd19540
  blob: a66882bf491d
  key: PN
  used_at: 固定分支探针原行，分支身份由 ref 和提交对象核定
  lines:
  - 79
  - 79
  byte_range:
  - 2285
  - 2321
  five:
  - 36
  - 1
  - 0
  - 1
  - 274d8814828a
  raw: "\tthis_cpu = raw_smp_processor_id();\n"
~~~

## 43 个正式定义窗与 19 个普通定位

### Q01 | RLIMIT_CPU

固定 time @ a039d9803ade · Blob 567901b49c2d · L16–16 · 字节 [558, 604) · 含尾五数 46/1/0/5/e05ff5067b06。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_CPU]
~~~c
	#define RLIMIT_CPU			0	/* CPU time in sec */
~~~

### Q02 | RLIMIT_FSIZE

固定 time @ a039d9803ade · Blob 567901b49c2d · L17–17 · 字节 [604, 652) · 含尾五数 48/1/0/4/90f085ac69af。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_FSIZE]
~~~c
	#define RLIMIT_FSIZE		1	/* Maximum filesize */
~~~

### Q03 | RLIMIT_DATA

固定 time @ a039d9803ade · Blob 567901b49c2d · L18–18 · 字节 [652, 697) · 含尾五数 45/1/0/5/2ec0753113b9。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_DATA]
~~~c
	#define RLIMIT_DATA			2	/* max data size */
~~~

### Q04 | RLIMIT_STACK

固定 time @ a039d9803ade · Blob 567901b49c2d · L19–19 · 字节 [697, 743) · 含尾五数 46/1/0/4/c50dfcd0e72d。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_STACK]
~~~c
	#define RLIMIT_STACK		3	/* max stack size */
~~~

### Q05 | RLIMIT_CORE

固定 time @ a039d9803ade · Blob 567901b49c2d · L20–20 · 字节 [743, 793) · 含尾五数 50/1/0/5/4c6cac30787d。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_CORE]
~~~c
	#define RLIMIT_CORE			4	/* max core file size */
~~~

### Q06 | RLIMIT_RSS

固定 time @ a039d9803ade · Blob 567901b49c2d · L23–23 · 字节 [814, 866) · 含尾五数 52/1/0/5/30f171fd686c。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_RSS]
~~~c
	#	define RLIMIT_RSS		5	/* max resident set size */
~~~

### Q07 | RLIMIT_NPROC

固定 time @ a039d9803ade · Blob 567901b49c2d · L27–27 · 字节 [897, 953) · 含尾五数 56/1/0/5/588e3c821729。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_NPROC]
~~~c
	#	define RLIMIT_NPROC		6	/* max number of processes */
~~~

### Q08 | RLIMIT_NOFILE

固定 time @ a039d9803ade · Blob 567901b49c2d · L31–31 · 字节 [985, 1042) · 含尾五数 57/1/0/4/08d5c3b4d3ed。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_NOFILE]
~~~c
	#	define RLIMIT_NOFILE	7	/* max number of open files */
~~~

### Q09 | RLIMIT_MEMLOCK

固定 time @ a039d9803ade · Blob 567901b49c2d · L35–35 · 字节 [1075, 1143) · 含尾五数 68/1/0/4/950961c31813。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_MEMLOCK]
~~~c
	#	define RLIMIT_MEMLOCK	8	/* max locked-in-memory address space */
~~~

### Q10 | RLIMIT_AS

固定 time @ a039d9803ade · Blob 567901b49c2d · L39–39 · 字节 [1171, 1220) · 含尾五数 49/1/0/5/2f7f77aa19f1。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_AS]
~~~c
	#	define RLIMIT_AS		9	/* address space limit */
~~~

### Q11 | RLIMIT_LOCKS

固定 time @ a039d9803ade · Blob 567901b49c2d · L42–42 · 字节 [1229, 1285) · 含尾五数 56/1/0/4/d9b4d260ba96。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_LOCKS]
~~~c
	#define RLIMIT_LOCKS		10	/* maximum file locks held */
~~~

### Q12 | RLIMIT_SIGPENDING

固定 time @ a039d9803ade · Blob 567901b49c2d · L43–43 · 字节 [1285, 1351) · 含尾五数 66/1/0/3/be3ab389da7d。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_SIGPENDING]
~~~c
	#define RLIMIT_SIGPENDING	11	/* max number of pending signals */
~~~

### Q13 | RLIMIT_MSGQUEUE

固定 time @ a039d9803ade · Blob 567901b49c2d · L44–44 · 字节 [1351, 1417) · 含尾五数 66/1/0/4/d85ef21a8fb0。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_MSGQUEUE]
~~~c
	#define RLIMIT_MSGQUEUE		12	/* maximum bytes in POSIX mqueues */
~~~

### Q14 | RLIMIT_NICE

固定 time @ a039d9803ade · Blob 567901b49c2d · L45–46 · 字节 [1417, 1525) · 含尾五数 108/2/0/14/8822679d6fbd。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_NICE]
~~~c
	#define RLIMIT_NICE			13	/* max nice prio allowed to raise to
									   0-39 for nice level 19 .. -20 */
~~~

### Q15 | RLIMIT_RTPRIO

固定 time @ a039d9803ade · Blob 567901b49c2d · L47–47 · 字节 [1525, 1584) · 含尾五数 59/1/0/4/086eff8a37e9。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_RTPRIO]
~~~c
	#define RLIMIT_RTPRIO		14	/* maximum realtime priority */
~~~

### Q16 | RLIMIT_RTTIME

固定 time @ a039d9803ade · Blob 567901b49c2d · L48–48 · 字节 [1584, 1644) · 含尾五数 60/1/0/4/9cc95c56ea86。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIMIT_RTTIME]
~~~c
	#define RLIMIT_RTTIME		15	/* timeout for RT tasks in us */
~~~

### Q17 | RLIM_NLIMITS

固定 time @ a039d9803ade · Blob 567901b49c2d · L49–49 · 字节 [1644, 1670) · 含尾五数 26/1/0/3/e34c7f547b0d。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIM_NLIMITS]
~~~c
	#define RLIM_NLIMITS		16
~~~

### Q18 | RLIM_INFINITY

固定 time @ a039d9803ade · Blob 567901b49c2d · L58–58 · 字节 [1855, 1886) · 含尾五数 31/1/0/3/bdb83b77e421。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::RLIM_INFINITY]
~~~c
	#	define RLIM_INFINITY	(~0UL)
~~~

### Q19 | MQ_BYTES_MAX

固定 time @ a039d9803ade · Blob 567901b49c2d · L63–63 · 字节 [1987, 2017) · 含尾五数 30/1/0/3/b75389e20daf。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::MQ_BYTES_MAX]
~~~c
	#define MQ_BYTES_MAX		819200
~~~

### Q20 | INIT_RLIMITS

固定 time @ a039d9803ade · Blob 567901b49c2d · L69–72 · 字节 [2109, 2338) · 含尾五数 229/4/0/20/d02cfe6f834a。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::INIT_RLIMITS]
~~~c
		[RLIMIT_CPU]		= {  RLIM_INFINITY,  RLIM_INFINITY },	\
		[RLIMIT_FSIZE]		= {  RLIM_INFINITY,  RLIM_INFINITY },	\
		[RLIMIT_DATA]		= {  RLIM_INFINITY,  RLIM_INFINITY },	\
		[RLIMIT_STACK]		= {       _STK_LIM,  RLIM_INFINITY },	\
~~~

### Q21 | INIT_RLIMITS

固定 time @ a039d9803ade · Blob 567901b49c2d · L73–76 · 字节 [2338, 2568) · 含尾五数 230/4/0/20/e4e57c87c4aa。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::INIT_RLIMITS]
~~~c
		[RLIMIT_CORE]		= {              0,  RLIM_INFINITY },	\
		[RLIMIT_RSS]		= {  RLIM_INFINITY,  RLIM_INFINITY },	\
		[RLIMIT_NPROC]		= {              0,              0 },	\
		[RLIMIT_NOFILE]		= {   INR_OPEN_CUR,   INR_OPEN_MAX },	\
~~~

### Q22 | INIT_RLIMITS

固定 time @ a039d9803ade · Blob 567901b49c2d · L77–80 · 字节 [2568, 2803) · 含尾五数 235/4/0/19/353f1f4468c1。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::INIT_RLIMITS]
~~~c
		[RLIMIT_MEMLOCK]	= {    MLOCK_LIMIT,    MLOCK_LIMIT },	\
		[RLIMIT_AS]			= {  RLIM_INFINITY,  RLIM_INFINITY },	\
		[RLIMIT_LOCKS]		= {  RLIM_INFINITY,  RLIM_INFINITY },	\
		[RLIMIT_SIGPENDING]	= {              0,              0 },	\
~~~

### Q23 | INIT_RLIMITS

固定 time @ a039d9803ade · Blob 567901b49c2d · L81–84 · 字节 [2803, 3038) · 含尾五数 235/4/0/19/f44a70a0b8f0。

[VERIFIED mykernel/include/uapi/asm-generic/resource.h::INIT_RLIMITS]
~~~c
		[RLIMIT_MSGQUEUE]	= {   MQ_BYTES_MAX,   MQ_BYTES_MAX },	\
		[RLIMIT_NICE]		= {              0,              0 },	\
		[RLIMIT_RTPRIO]		= {              0,              0 },	\
		[RLIMIT_RTTIME]		= {  RLIM_INFINITY,  RLIM_INFINITY },	\
~~~

### Q24 | _STK_LIM

固定 time @ a039d9803ade · Blob 6a683439847c · L65–65 · 字节 [2076, 2110) · 含尾五数 34/1/0/4/08207ec58e67。

[VERIFIED mykernel/include/uapi/linux/resource.h::_STK_LIM]
~~~c
	#define _STK_LIM			(8*1024*1024)
~~~

### Q25 | MLOCK_LIMIT

固定 time @ a039d9803ade · Blob 6a683439847c · L78–78 · 字节 [2503, 2540) · 含尾五数 37/1/0/4/3589cb2bbe7c。

[VERIFIED mykernel/include/uapi/linux/resource.h::MLOCK_LIMIT]
~~~c
	#define MLOCK_LIMIT			(8*1024*1024)
~~~

### Q26 | INR_OPEN_CUR

固定 time @ a039d9803ade · Blob d923e007ba7b · L37–37 · 字节 [1165, 1234) · 含尾五数 69/1/0/5/07b2b10613b7。

[VERIFIED mykernel/include/uapi/linux/fs.h::INR_OPEN_CUR]
~~~c
	#define INR_OPEN_CUR		1024		/* Initial setting for nfile rlimits */
~~~

### Q27 | INR_OPEN_MAX

固定 time @ a039d9803ade · Blob d923e007ba7b · L38–38 · 字节 [1234, 1298) · 含尾五数 64/1/0/5/7560bc67f9fd。

[VERIFIED mykernel/include/uapi/linux/fs.h::INR_OPEN_MAX]
~~~c
	#define INR_OPEN_MAX		4096		/* Hard limit for nfile rlimits */
~~~

### Q28 | rlimit

固定 time @ a039d9803ade · Blob 6a683439847c · L43–44 · 字节 [1667, 1725) · 含尾五数 58/2/0/6/2aa5039fc48c。

[VERIFIED mykernel/include/uapi/linux/resource.h::rlimit]
~~~c
		__kernel_ulong_t	rlim_cur;
		__kernel_ulong_t	rlim_max;
~~~

### Q29 | signal_struct

固定 time @ a039d9803ade · Blob e715cf681555 · L199–199 · 字节 [5291, 5323) · 含尾五数 32/1/0/4/9ccc0fd4f35b。

[VERIFIED mykernel/lock_IPC/signal/signal_types.h::signal_struct]
~~~c
		rlimit_s		rlim[RLIM_NLIMITS];
~~~

### Q30 | PREFIX_STATIC_INLINE

固定 time @ a039d9803ade · Blob bae21b81b371 · L8–8 · 字节 [103, 148) · 含尾五数 45/1/0/2/a91402f23d19。

[VERIFIED mykernel/include/linux/compiler/myos_debug_option.h::PREFIX_STATIC_INLINE]
~~~c
	#	define PREFIX_STATIC_INLINE static inline
~~~

### Q31 | PREFIX_STATIC_INLINE

固定 time @ a039d9803ade · Blob bae21b81b371 · L13–13 · 字节 [231, 262) · 含尾五数 31/1/0/2/8f47d4a1ce94。

[VERIFIED mykernel/include/linux/compiler/myos_debug_option.h::PREFIX_STATIC_INLINE]
~~~c
	#	define PREFIX_STATIC_INLINE
~~~

### Q32 | task_struct

固定 time @ a039d9803ade · Blob 87518a05fa49 · L352–352 · 字节 [9220, 9241) · 含尾五数 21/1/0/4/ef0983c53c92。

[VERIFIED mykernel/sched/task/task_types.h::task_struct]
~~~c
		signal_s		*signal;
~~~

### Q33 | task_rlimit

固定 time @ a039d9803ade · Blob 6f085938ffa2 · L106–106 · 字节 [2610, 2667) · 含尾五数 57/1/0/3/149c780e0a6f。

[VERIFIED mykernel/sched/task/task.h::task_rlimit]
~~~c
			return READ_ONCE(task->signal->rlim[limit].rlim_cur);
~~~

### Q34 | task_rlimit_max

固定 time @ a039d9803ade · Blob 6f085938ffa2 · L112–112 · 字节 [2755, 2812) · 含尾五数 57/1/0/3/cba9796271dd。

[VERIFIED mykernel/sched/task/task.h::task_rlimit_max]
~~~c
			return READ_ONCE(task->signal->rlim[limit].rlim_max);
~~~

### Q35 | rlimit

固定 time @ a039d9803ade · Blob 6f085938ffa2 · L118–118 · 字节 [2871, 2910) · 含尾五数 39/1/0/3/063ccf654287。

[VERIFIED mykernel/sched/task/task.h::rlimit]
~~~c
			return task_rlimit(current, limit);
~~~

### Q36 | rlimit_max

固定 time @ a039d9803ade · Blob 6f085938ffa2 · L124–124 · 字节 [2973, 3016) · 含尾五数 43/1/0/3/468b36289a86。

[VERIFIED mykernel/sched/task/task.h::rlimit_max]
~~~c
			return task_rlimit_max(current, limit);
~~~

### Q37 | READ_ONCE

固定 time @ a039d9803ade · Blob 43007188d892 · L49–52 · 字节 [1851, 1962) · 含尾五数 111/4/0/30/35a4030a7d6e。

[VERIFIED mykernel/include/linux/kernel/asm-generic/rwonce.h::READ_ONCE]
~~~c
	#	define READ_ONCE(x) ({							\
					compiletime_assert_rwonce_type(x);	\
					__READ_ONCE(x);						\
				})
~~~

### Q38 | __READ_ONCE

固定 time @ a039d9803ade · Blob 43007188d892 · L45–46 · 字节 [1756, 1841) · 含尾五数 85/2/0/8/1277775e9585。

[VERIFIED mykernel/include/linux/kernel/asm-generic/rwonce.h::__READ_ONCE]
~~~c
	#		define __READ_ONCE(x) \
					(*(const volatile __unqual_scalar_typeof(x) *)&(x))
~~~

### Q39 | get_current

固定 time @ a039d9803ade · Blob 159c031d46c2 · L34–34 · 字节 [712, 760) · 含尾五数 48/1/0/2/05e069c0dc29。

[VERIFIED mykernel/arch/x86_64/include/asm/current.h::get_current]
~~~c
		return *this_cpu_ptr(&pcpu_hot.current_task);
~~~

### Q40 | current

固定 time @ a039d9803ade · Blob 159c031d46c2 · L37–37 · 字节 [764, 795) · 含尾五数 31/1/0/1/b09dc218672c。

[VERIFIED mykernel/arch/x86_64/include/asm/current.h::current]
~~~c
	#define current get_current()
~~~

### Q41 | f_dupfd

固定 time @ a039d9803ade · Blob 0dd75836ead2 · L231–231 · 字节 [5234, 5273) · 含尾五数 39/1/0/1/f620751d3dc1。

[VERIFIED mykernel/fs/vfs/file.c::f_dupfd]
~~~c
	ulong nofile = rlimit(RLIMIT_NOFILE);
~~~

### Q42 | f_dupfd

固定 time @ a039d9803ade · Blob 0dd75836ead2 · L233–235 · 字节 [5283, 5360) · 含尾五数 77/3/0/4/55b111749b5b。

[VERIFIED mykernel/fs/vfs/file.c::f_dupfd]
~~~c
	if (from >= nofile)
		return -EINVAL;
	err = alloc_fd(from, nofile, flags);
~~~

### Q43 | EINVAL

固定 time @ a039d9803ade · Blob 8705e60aee51 · L28–28 · 字节 [1067, 1110) · 含尾五数 43/1/0/5/e4a274862462。

[VERIFIED mykernel/include/uapi/asm-generic/errno-base.h::EINVAL]
~~~c
	#define	EINVAL		22	/* Invalid argument */
~~~

### O01 | 通用编号的兼容说明

固定 time @ a039d9803ade · Blob 567901b49c2d · L8–13 · 字节 [169, 552) · 含尾五数 383/6/0/6/50b360710dc8。

普通定位 mykernel/include/uapi/asm-generic/resource.h，不计正式引文。
~~~text
	 * ( Compatibility detail: there are architectures that have
	 *   a different rlimit ID order in the 5-9 range and want
	 *   to keep that order for binary compatibility. The reasons
	 *   are historic and all new rlimits are identical across all
	 *   arches. If an arch has such special order for some rlimits
	 *   then it defines them prior including asm-generic/resource.h. )
~~~

### O02 | 五个编号的已有定义门

固定 time @ a039d9803ade · Blob 567901b49c2d · L22–40 · 字节 [794, 1228) · 含尾五数 434/19/0/33/14da7293e7e2。

普通定位 mykernel/include/uapi/asm-generic/resource.h，不计正式引文。
~~~text
	#ifndef RLIMIT_RSS
	#	define RLIMIT_RSS		5	/* max resident set size */
	#endif

	#ifndef RLIMIT_NPROC
	#	define RLIMIT_NPROC		6	/* max number of processes */
	#endif

	#ifndef RLIMIT_NOFILE
	#	define RLIMIT_NOFILE	7	/* max number of open files */
	#endif

	#ifndef RLIMIT_MEMLOCK
	#	define RLIMIT_MEMLOCK	8	/* max locked-in-memory address space */
	#endif

	#ifndef RLIMIT_AS
	#	define RLIMIT_AS		9	/* address space limit */
	#endif
~~~

### O03 | 资源定义的实际包含行

固定 time @ a039d9803ade · Blob 6a683439847c · L84–85 · 字节 [2663, 2733) · 含尾五数 70/2/0/2/8526da13d98f。

普通定位 mykernel/include/uapi/linux/resource.h，不计正式引文。
~~~text
	// #include <asm/resource.h>
	#include <uapi/asm-generic/resource.h>
~~~

### O04 | rlimit_s 的别名

固定 time @ a039d9803ade · Blob 0db68faa0fcf · L12–12 · 字节 [256, 289) · 含尾五数 33/1/0/1/ad3906895356。

普通定位 mykernel/sched/sched_type_declaration.h，不计正式引文。
~~~text
	typedef struct rlimit rlimit_s;
~~~

### O05 | 原始无符号字段类型条件

固定 time @ a039d9803ade · Blob 0246766d9a75 · L15–18 · 字节 [425, 534) · 含尾五数 109/4/0/10/12b2afd9a362。

普通定位 mykernel/include/uapi/asm-generic/posix_types.h，不计正式引文。
~~~text
	#ifndef __kernel_long_t
		typedef long			__kernel_long_t;
		typedef unsigned long	__kernel_ulong_t;
	#endif
~~~

### O06 | uint 与 ulong

固定 time @ a039d9803ade · Blob ef531baa8317 · L104–105 · 字节 [2367, 2429) · 含尾五数 62/2/0/8/a96364ce9db6。

普通定位 mykernel/include/linux/kernel/types.h，不计正式引文。
~~~text
		typedef unsigned int		uint;
		typedef unsigned long		ulong;
~~~

### O07 | 定义翻译单元入口

固定 time @ a039d9803ade · Blob 3d8b7711a7ab · L1–2 · 字节 [0, 41) · 含尾五数 41/1/0/0/b14138172bbe。 原窗止于文件末尾，原字节无 LF，围栏前换行为排版。

普通定位 mykernel/sched/task/task.c，不计正式引文。
~~~text
#define TASK_DEFINATION
#include "task.h"
~~~

### O08 | DEBUG 声明选择

固定 time @ a039d9803ade · Blob 6f085938ffa2 · L12–12 · 字节 [221, 235) · 含尾五数 14/1/0/1/24c79ab57d31。

普通定位 mykernel/sched/task/task.h，不计正式引文。
~~~text
	#ifdef DEBUG
~~~

### O09 | 四个声明

固定 time @ a039d9803ade · Blob 6f085938ffa2 · L26–33 · 字节 [498, 704) · 含尾五数 206/8/0/16/ce20a668d0e1。

普通定位 mykernel/sched/task/task.h，不计正式引文。
~~~text
		extern ulong
		task_rlimit(const task_s *task, uint limit);
		extern ulong
		task_rlimit_max(const task_s *task, uint limit);
		extern ulong
		rlimit(uint limit);
		extern ulong
		rlimit_max(uint limit);
~~~

### O10 | 定义体编入条件

固定 time @ a039d9803ade · Blob 6f085938ffa2 · L55–55 · 字节 [1226, 1268) · 含尾五数 42/1/0/1/c85323547094。

普通定位 mykernel/sched/task/task.h，不计正式引文。
~~~text
	#if defined(TASK_DEFINATION) || !(DEBUG)
~~~

### O11 | 前缀在两分支的文字

固定 time @ a039d9803ade · Blob bae21b81b371 · L6–14 · 字节 [87, 301) · 含尾五数 214/9/0/10/ab5b9788be93。

普通定位 mykernel/include/linux/compiler/myos_debug_option.h，不计正式引文。
~~~text
	#ifndef DEBUG

	#	define PREFIX_STATIC_INLINE static inline
	#	define PREFIX_STATIC_AWLWAYS_INLINE static __always_inline

	#else /* DEBUG */

	#	define PREFIX_STATIC_INLINE
	#	define PREFIX_STATIC_AWLWAYS_INLINE
~~~

### O12 | 当前槽声明

固定 time @ a039d9803ade · Blob 159c031d46c2 · L19–19 · 字节 [367, 394) · 含尾五数 27/1/0/6/65601fbc368d。

普通定位 mykernel/arch/x86_64/include/asm/current.h，不计正式引文。
~~~text
				task_s		*current_task;
~~~

### O13 | 通用单读宏包含

固定 time @ a039d9803ade · Blob 776d8cf51de2 · L246–246 · 字节 [7775, 7807) · 含尾五数 32/1/0/0/e65428b6b033。

普通定位 mykernel/include/linux/compiler/compiler.h，不计正式引文。
~~~text
#include <asm-generic/rwonce.h>
~~~

### O14 | 宽度静态检查

固定 time @ a039d9803ade · Blob 43007188d892 · L35–38 · 字节 [1409, 1602) · 含尾五数 193/4/0/25/ba595cc96335。

普通定位 mykernel/include/linux/kernel/asm-generic/rwonce.h，不计正式引文。
~~~text
	#	define compiletime_assert_rwonce_type(t)				\
					compiletime_assert(__native_word(t) ||		\
					sizeof(t) == sizeof(long long),				\
			"Unsupported access size for {READ,WRITE}_ONCE().")
~~~

### O15 | alloc_fd 形参

固定 time @ a039d9803ade · Blob 0dd75836ead2 · L129–129 · 字节 [3000, 3054) · 含尾五数 54/1/0/0/153258b49d13。

普通定位 mykernel/fs/vfs/file.c，不计正式引文。
~~~text
static int alloc_fd(uint start, uint end, uint flags)
~~~

### O16 | 独立字段读的注释

固定 time @ a039d9803ade · Blob e715cf681555 · L190–198 · 字节 [4856, 5291) · 含尾五数 435/9/0/18/1773d1cd106b。

普通定位 mykernel/lock_IPC/signal/signal_types.h，不计正式引文。
~~~text
		/*
		 * We don't bother to synchronize most readers of this at all,
		 * because there is no reader checking a limit that actually needs
		 * to get both rlim_cur and rlim_max atomically, and either one
		 * alone is a single word that can safely be read normally.
		 * getrlimit/setrlimit use task_lock(current->group_leader) to
		 * protect this instead of the siglock, because they really
		 * have no need to disable irqs.
		 */
~~~

### O17 | Debug 与 Release 文本

固定 time @ a039d9803ade · Blob 6019436417ad · L16–23 · 字节 [684, 926) · 含尾五数 242/8/0/5/04510170d75f。

普通定位 mykernel/scripts/options_flags.cmake，不计正式引文。
~~~text
if (${CMAKE_BUILD_TYPE} STREQUAL "Debug")
	set(RELEASE_FLAG "-DDEBUG")
	message("${PROMPT} DEBUG ${PROMPT_END}")
else ()
	message("${PROMPT} RELEASE  ${PROMPT_END}")
	set(RELEASE_FLAG "-DRELEASE")
	set(UNUSED_MACRO "-Wunused-macros")
endif()
~~~

### O18 | init_signals 的初值成员

固定 time @ a039d9803ade · Blob 7124adc92a41 · L37–37 · 字节 [1001, 1027) · 含尾五数 26/1/0/5/714795dba32b。

普通定位 mykernel/init/init_task.c，不计正式引文。
~~~text
	.rlim				= INIT_RLIMITS,
~~~

### O19 | init_task 的 signal 初值

固定 time @ a039d9803ade · Blob 7124adc92a41 · L123–123 · 字节 [3731, 3760) · 含尾五数 29/1/0/5/968a6b10e7e0。

普通定位 mykernel/init/init_task.c，不计正式引文。
~~~text
	.signal				= &init_signals,
~~~

