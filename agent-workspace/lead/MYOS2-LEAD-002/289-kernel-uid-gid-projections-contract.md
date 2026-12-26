---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-UID-GID-PROJECTIONS-219
batch: 219
packet: 289
record_type: successor_contract
evidence_class: 固定源码、普通有类型值、历史原件和具名独审
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-219
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-219
design_task_id: 01a2915a-81aa-7c10-a5fc-e24cb7d30762
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
coordination_and_publication: MYOS2-A-X16
parent_thread: 01a2774a-a608-7312-9911-47c115a34886
subscription: existing_only
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: de0a3519c60a
previous_lead_short12: 9f65da6ac127
adopted_independent_original_sha256_short12: f5b4c63283e7
phase: 2
status: frozen_designer_original
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
actual_publication_commit: PENDING_X16_PUBLICATION
actual_lead_G04: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_P6: 0/0/0
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/
six:
- MANIFEST.md
- kernel-uid-gid-projections.md
- facts-and-boundaries.yaml
- kernel-uid-gid-projections-paths.dot
- deferred-findings.yaml
- evidence.md
next_release_inputs:
- agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-mode-attrs218-reviewed-uid-gid-projections219.md
inputs_read:
- mykernel/include/linux/kernel/uidgid.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/fs/fs.h
- mykernel/include/linux/kernel/stat.h
- mykernel/drivers/base/devtmpfs.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-header-fields217-reviewed-fat-mode-attrs218.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- snapshots/window-216-220/round-218/reviewer-notes/original.md
- snapshots/window-216-220/round-217/reviewer-notes/original.md
- snapshots/window-216-220/owner-resume.bound.json
- snapshots/window-216-220/continue-217.json
- snapshots/window-216-220/g00-order.json
- snapshots/window-216-220/resume-check.json
- snapshots/window-216-220/roles-from-218.md
- snapshots/window-216-220/guidance.json
- snapshots/window-216-220/round-218/state.json
- snapshots/window-216-220/round-218/package.json
- snapshots/window-216-220/round-218/dispatches/design.json
- snapshots/window-216-220/round-218/review-handback.json
- snapshots/window-216-220/work-218/author/author-handback.json
- snapshots/window-216-220/round-218/author-stop.json
- snapshots/window-216-220/work-218/author/author-g04.json
- snapshots/window-216-220/round-218/after-exec/verified.json
- snapshots/window-216-220/round-218/after-exec/objects/verified.json
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
open_questions:
- CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 两批两座 24 格的逐项可追溯来源待独审。
- CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 218 的原印时、用量样本、成品及确认时序待后件补正。
- CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 两图各两处 C01 空串须区分类型和键存在。
- 68 项原技术门维持。219 的真实构建、宏状态及数值观察归属待另授。
source_key_format: 版本 | 工作根相对原件或仓库路径 | Git Blob 短12（本机原件同算法） | SHA-256短12 | B | LF。各物理窗以 B/LF/TAB/SHA-256短12 登记，含原行尾。
source_versions:
  U: a039d9803ade | mykernel/include/linux/kernel/uidgid.h | d689b286b997 | 0c10768660f1 | 4536 | 189
  K: a039d9803ade | mykernel/include/linux/kernel/types.h | ef531baa8317 | 455ddf978d1c | 6524 | 240
  P: a039d9803ade | mykernel/include/uapi/asm-generic/posix_types.h | 0246766d9a75 | 7777dfce7eee | 2559 | 101
  I32: a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 | 99eec9bd74a3 | 874 | 38
  F: a039d9803ade | mykernel/include/linux/fs/fs.h | fe527991618b | a05313d1cfc5 | 121597 | 3508
  S: a039d9803ade | mykernel/include/linux/kernel/stat.h | e88b4aadd1dc | 7bf3f7360c7f | 1299 | 50
  V: a039d9803ade | mykernel/drivers/base/devtmpfs.c | 633678e473c0 | 56803d8e838f | 9781 | 445
  ORDER: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 | 199d80aca4e3 | 90690 | 610
  DEFER: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e | 87611ad53e68 | 9294 | 108
  RETRY: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b | a60f26834a71 | 6281 | 79
  RELAY: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 | 078c013e797e | 4714 | 59
  C278: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md | 8d11722107db | 3713126bfad7 | 60743 | 496
  C281: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md | 1d692a452496 | dc5544fabf08 | 101783 | 1034
  PRO: 9f65da6ac127 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 | 3a38f239f4a8 | 10239 | 117
  CONV: 9f65da6ac127 | agent-workspace/conventions.md | ca21465d1319 | 78cf52c177ed | 6041 | 63
  C288: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md | 8c69b05cae85 | b5bd3cffb820 | 47740 | 395
  AD217: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 9121304edeb8 | da68b0cb4214 | 45670 | 470
  K217: 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-header-fields217-reviewed-fat-mode-attrs218.md | b3f244d13c9f | c038bc83962d | 11184 | 183
  OPT_TIME: a039d9803ade | mykernel/scripts/options_flags.cmake | 6019436417ad | 67d64e8ae02f | 2658 | 84
  PAN_TIME: a039d9803ade | mykernel/debug/panic.c | 2e9d5b195559 | 08104a5fa836 | 6472 | 213
  OPT_DIRECT: 265f8a5a04cd | mykernel/scripts/options_flags.cmake | 6019436417ad | 67d64e8ae02f | 2658 | 84
  PAN_DIRECT: 265f8a5a04cd | mykernel/debug/panic.c | 2e9d5b195559 | 08104a5fa836 | 6472 | 213
  OPT_HIST: e8e60cd19540 | mykernel/scripts/options_flags.cmake | 69f129d529fe | fb42dce04a4a | 2546 | 78
  PAN_HIST: e8e60cd19540 | mykernel/debug/panic.c | a66882bf491d | 45f2862ffa29 | 6476 | 213
  I218: signed-local | snapshots/window-216-220/round-218/reviewer-notes/original.md | 1ca88709e880 | f5b4c63283e7 | 42552 | 406
  I217: signed-local | snapshots/window-216-220/round-217/reviewer-notes/original.md | fbb95d5c49c6 | e323736c187a | 41584 | 379
  OWNER: signed-local | snapshots/window-216-220/owner-resume.bound.json | 19c701a9dd06 | 6e0f403ec199 | 1723 | 42
  CONT: signed-local | snapshots/window-216-220/continue-217.json | 6bd7459bf1e3 | 7a5942a72251 | 616 | 12
  ORDER_G00: signed-local | snapshots/window-216-220/g00-order.json | 17f905878f87 | 415860656e02 | 635 | 12
  RESUME: signed-local | snapshots/window-216-220/resume-check.json | 0b2b677d5f6c | 7dabc7171739 | 3346 | 77
  RULE: signed-local | snapshots/window-216-220/roles-from-218.md | 06c7372de0df | 7c4b1f8c2384 | 7069 | 24
  GUIDE: signed-local | snapshots/window-216-220/guidance.json | 83831419acf1 | a7f6c34b74f2 | 6651 | 226
  STATE: signed-local | snapshots/window-216-220/round-218/state.json | 44f89ce780b9 | b860ad06c04a | 15561 | 321
  PACKAGE: signed-local | snapshots/window-216-220/round-218/package.json | 50194ba255d3 | f7f92ad52880 | 446 | 14
  DESIGN: signed-local | snapshots/window-216-220/round-218/dispatches/design.json | d4c714b0f3c5 | 3f53d3f9f8c7 | 545 | 16
  ADOPTION: signed-local | snapshots/window-216-220/round-218/review-handback.json | 346200d9dcfb | 34219a7570e6 | 1590 | 30
  AUTHOR_HANDBACK: signed-local | snapshots/window-216-220/work-218/author/author-handback.json | 1d13cad47845 | bc9b7985fc76 | 1063 | 21
  AUTHOR_STOP: signed-local | snapshots/window-216-220/round-218/author-stop.json | 28e20edad876 | c7ca9546adf8 | 2665 | 103
  AUTHOR_G04: signed-local | snapshots/window-216-220/work-218/author/author-g04.json | c6f092d34196 | 9e51f662a753 | 3797 | 124
  LEAD_G04: signed-local | snapshots/window-216-220/round-218/after-exec/verified.json | ee01629f6797 | 5a781994e883 | 4400 | 238
  OBJECTS_218: signed-local | snapshots/window-216-220/round-218/after-exec/objects/verified.json | e79f67ad9455 | 3246c9c3dea9 | 1792 | 54
  M216: d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/MANIFEST.md | 407b34fbdaed | 8a7977f01cc4 | 21611 | 109
  T216: d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md | cf6eb2b4a45e | 4901bda5ab2f | 235626 | 1255
  A216: d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml | 24deece3c901 | 6deeb30b5ca9 | 244657 | 1359
  B216: d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot | 9ac10766d951 | b5cca1a6ac82 | 264143 | 1285
  D216: d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | cbb2c3667c7d | 72272935a77f | 2152991 | 3771
  E216: d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md | e8f51db56b81 | 46f8924dfb15 | 1404180 | 3269
  M217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/MANIFEST.md | 6dc405f0b7d2 | 599020354568 | 24224 | 85
  T217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields.md | 70f2df89b50a | a50448dcd1d6 | 98838 | 164
  A217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/facts-and-boundaries.yaml | c8f07db2a477 | db3a18602a57 | 71315 | 154
  B217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields-paths.dot | d37746cafb00 | 278b6ba40a14 | 76293 | 138
  D217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 | c3314f23ade2 | 514834 | 127
  E217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/evidence.md | d9642d3fdce2 | 477d24be7737 | 162086 | 336
  M218: de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md | 984112073d3f | 345b5b58743a | 31269 | 265
  T218: de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs.md | 97770cbddb0a | b685785a7367 | 53933 | 273
  A218: de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/facts-and-boundaries.yaml | cce4a9c17283 | d6ebb4c6dc70 | 64425 | 193
  B218: de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs-paths.dot | 6b0fb7628554 | f5c3fd2f7c3f | 80538 | 204
  D218: de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | 34dcb3a025d1 | 97c844b52a87 | 392099 | 462
  E218: de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/evidence.md | e6d9ac56f294 | 7d42969fc4ea | 103872 | 254
  OD211: 65bdd0f9361d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | d9c39d4bd39f | 7614e8786fd1 | 919946 | 201
  OD214: ab5082b86f47 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | 44c196272970 | 11a17f1313d4 | 922839 | 3213
  D215: db74f81d30f9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | a7db623e07f0 | 57a495c5ff25 | 1721828 | 4930
source_ranges:
  U: L15 33/1/1/8776efa0ae8c · L20–30 177/11/10/a6aab9180390 · L32–52 318/21/39/05c744e55a98 · L54–58 151/5/4/760d926831f2 · L60–118 1267/59/60/daf57bcfbfd8 · L120–188 1930/69/125/87eb9c9f3490 · L35 19/1/3/5a2a0991afb5 · L40 19/1/3/44d4bfbba6f8 · L45 13/1/3/f00cecc26446 · L50 13/1/3/f00cecc26446 · L62 48/1/2/7e4cda6e16af · L67 48/1/2/a0df4f80410d · L72 47/1/2/7688348d4546 · L77 47/1/2/9f374c3eb2ec · L82 48/1/2/a6522f34e381 · L87 48/1/2/5fa72842f55a · L92 47/1/2/9f636e4eded0 · L97 47/1/2/3b65643d086f · L102 48/1/2/e7a9929edaa9 · L107 48/1/2/42d4d4186b4b · L112 40/1/2/00c1e101a1d6 · L117 40/1/2/979000b56ec3
  K: L46 25/1/6/476d2340cfe1 · L48–49 68/2/6/5743a04ab44e
  P: L49–52 116/4/8/c89b1950b6c4
  I32: L26–27 59/2/7/c6d2ebfc9541
  F: L18 34/1/1/bb58abc075c4 · L551–552 38/2/12/ed74a6bde932 · L1479–1497 471/19/20/e2ba1289f7d0
  S: L18–21 92/4/3/611814c95614 · L40–41 30/2/8/ed7ff18c48ba
  V: L45–56 219/12/30/bc1437ab6ee3 · L53–54 30/2/8/c567118e0e04 · L109–116 192/8/5/b70539f50811 · L115–116 58/2/2/673d659ae75f
  ORDER: L574 523/1/0/c21fbfce9a6a · L577–610 6559/34/0/c6043d57407f
  DEFER: L41–70 3070/30/0/45ce53d3a0f9
  RETRY: L1–77 6117/77/0/30157b87534e · L74 289/1/0/5b7332ae86e9
  RELAY: L34–59 2560/26/0/21fb344ce1ea
  C278: L385–395 6479/11/0/8a3375e407a4
  C281: L911–924 11019/14/0/ad8f0e290097
  PRO: L1–117 10239/117/0/3a38f239f4a8
  CONV: L3–9 1079/7/0/3347fcb71855 · L6 196/1/0/35a326e1d050
  C288: L1–395 47740/395/0/b5bd3cffb820
  AD217: L1–470 45670/470/0/da68b0cb4214
  K217: L1–183 11184/183/0/c038bc83962d
  OPT_TIME: L41 42/1/1/cbbe2a0a6613
  PAN_TIME: L79 32/1/1/fbc05cdd7f27
  OPT_DIRECT: L41 42/1/1/cbbe2a0a6613
  PAN_DIRECT: L79 32/1/1/fbc05cdd7f27
  OPT_HIST: L40 29/1/1/c507a180ec1d
  PAN_HIST: L79 36/1/1/274d8814828a
  I218: L1–117 5777/117/0/39e959bc24b9 · L118–143 3852/26/0/8e6a35260769 · L144–192 6633/49/0/033188bc8513 · L193–199 2666/7/0/592f2f5502d4 · L201–209 3493/9/0/63776545bfc7 · L211–229 1874/19/0/a181563e869f · L232–402 17663/171/0/005b88ae156a · L399–402 433/4/0/8a148377c4c5 · L404–406 439/3/0/d0f9617fc5b2
  I217: L98 511/1/0/efece52d2865
  OWNER: L1–42 1723/42/0/6e0f403ec199
  CONT: L1–12 616/12/0/7a5942a72251
  ORDER_G00: L1–12 635/12/0/415860656e02
  RESUME: L1–77 3346/77/0/7dabc7171739
  RULE: L1–24 7069/24/0/7c4b1f8c2384
  GUIDE: L1–226 6651/226/0/a7f6c34b74f2
  STATE: L1–321 15561/321/0/b860ad06c04a
  PACKAGE: L1–14 446/14/0/f7f92ad52880
  DESIGN: L1–16 545/16/0/3f53d3f9f8c7
  ADOPTION: L1–30 1590/30/0/34219a7570e6
  AUTHOR_HANDBACK: L1–21 1063/21/0/bc9b7985fc76
  AUTHOR_STOP: L1–103 2665/103/0/c7ca9546adf8
  AUTHOR_G04: L1–124 3797/124/0/9e51f662a753
  LEAD_G04: L1–238 4400/238/0/5a781994e883
  OBJECTS_218: L1–54 1792/54/0/3246c9c3dea9
  M216: L1–109 21611/109/0/8a7977f01cc4
  T216: L1–1255 235626/1255/0/4901bda5ab2f
  A216: L1–1359 244657/1359/0/6deeb30b5ca9
  B216: L1–1285 264143/1285/0/b5cca1a6ac82
  D216: L1–3771 2152991/3771/0/72272935a77f
  E216: L1–3269 1404180/3269/80/46f8924dfb15
  M217: L1–85 24224/85/0/599020354568
  T217: L1–164 98838/164/0/a50448dcd1d6
  A217: L1–154 71315/154/0/db3a18602a57
  B217: L1–138 76293/138/0/278b6ba40a14
  D217: L1–127 514834/127/0/c3314f23ade2
  E217: L1–336 162086/336/11/477d24be7737
  M218: L63 182/1/0/33c902eba96a · L192 365/1/0/359b72a17eed · L265 159/1/0/00006d0b5f04
  T218: L1–273 53933/273/0/b685785a7367
  A218: L1–193 64425/193/0/d6ebb4c6dc70
  B218: L1–204 80538/204/0/f5c3fd2f7c3f
  D218: L208–374 92384/167/0/845c3c5cb51b · L376–442 112050/67/0/ab139360dec9 · L436 10275/1/0/9f2de9f0eead · L455–460 57580/6/0/9297b6f2adf2 · L461 1218/1/0/4f0134a95f8c
  E218: L25 2244/1/0/c24a09ee8eb9 · L27–54 5218/28/0/8aa8a3f082b8 · L55–82 9050/28/0/e64e37afcfed · L83–110 6490/28/0/1206f8ae20ad · L248 400/1/0/aed1f5846d03 · L251 3422/1/0/225d3f1743a2
  OD211: L201 27090/1/0/21e8c5561356
  OD214: L3200 893/1/0/7c7ff8eb5892 · L3202–3213 32183/12/0/48c5b4aa5eb2
  D215: L4917 868/1/0/694ff0864d25 · L4919–4930 69524/12/0/a1eb0dac629d
source_uses:
  U/K/P/I32: §2 有类型输入、候选分支、每个返回体，§5 六个固定原引。
  S/F/V: §2 声明、空包装体、V 的两处真实赋值，限定 W08 的来源。
  C278/C281/C288: §2 已交付邻题的范围；C288 另用于 §1 的 218 阅读时序。
  ORDER/CONV/PRO/RETRY/RELAY/DEFER: §1/§4/§5 正式令、引文、延期、读回和通知。
  OPT/PAN: §5 固定 time、现场 direct master 和历史 master 金丝雀。
  OWNER/CONT/ORDER_G00/RESUME/RULE/GUIDE/DESIGN/STATE/PACKAGE/ADOPTION: §1/§5 实际授权、读账、绑定、状态与首门次序。
  C288/AD217/K217/I217/I218: §1 的同轮发表三件和两份独审。I218 L201–209 首开本批补正，L232–402 是 §4 的唯一原序。
  M/T/A/B/D/E216、217: §3 24 格逐对象与逐席位回读，整件登记。M217 L63 按其全件重开。
  M/T/A/B/D/E218: §1 六件已发表字节；M/E/D 及 OD211 在 §3 按窄窗使用，其余整件只核 G04。
  OD214/D215/D216/D217/D218: §4 各代技术原登记和同级样本；余项用 D218 原登记索引可复开。
  AUTHOR_HANDBACK/AUTHOR_STOP/AUTHOR_G04/LEAD_G04/OBJECTS_218: §1/§3.2 两座回读、原作者具名确认与停笔；原生序号另列于 §3.2。
---

# 第 219 批　内核 UID/GID 的存储值、配置分支与比较结果

## 1　发令来源、前次独审和本席边界

工作令第 30、31 条和 Owner 在 X16 原处的现行决定为正式执行源。Owner 在原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48（上海 2026-12-20 02:28:03.631）恢复 216–220，五批节奏与换代沿用 01a277b3-3e3d-7212-8fe0-8889d75dea13。Continue 轮 01a2910c-366d-7f42-937a-4dc6a165447b 接续的是 217 原独审。本项目采用 MA 1.1-r10.359。MYOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）唯一协调和发表。仅现有订阅，型号及档位为客户端登记，后台认证 UNATTESTED。本设计席完成 28 项、13 段独立阅读，末项 L572，末段另次确认。[工作令](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610)

218 具名作者 MYOS2-LEAD-002-CODEX-EXEC-78（01a2912e-1aac-7733-afd1-a1817ec2c166，gpt-6.2-sol / max）交六件，共 726136 B。exec@de0a3519c60a 唯一父 aac6ed240413。旧树 2632 个非树条目保全，新增六件成 2638 项。X16 于 10:26:33 回读，作者另于 10:27:28 完成本人 G04，凭据短摘要 9e51f662a753，10:28:18 签 STOP_WRITING，当时主线验收 PENDING。I218 L118–142 分列三件发令与六件执行、各自的回读渠道及两 PR 分页。217 例外留 I217 L98 和 M217 L63。218 实序为末段确认、同次发表三件全文和 I217 核毕，再取首次 G00，作者原生零起 103、123–138、153、159、217 各有职责。不可补做或倒签原门。[218 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7878978491)

218 独审 MYOS2-LEAD-002-CODEX-REVIEW-218（01a29147-c70d-79c1-b131-26758a83ae33，gpt-6.2-astra / max）于上海 10:48:08 签 I218。X16 已采纳 PASS_BOUNDED_SOURCE_MODEL、RETURN_DOCUMENTATION。I218 L193–209 签闭 R217-01/02/03，D00-217 结清，另开 R218-01/02/03，三项组成 D00-218。218 两图各 64 格，32 实取、32 未取、32 次，三个样本各图 24 格、12/12/12。218 设计 P6=0/0/0，作者与独审各 6/6/0。I218 原件以表头相对路径和整件摘要固定。AD218 将由 X16 逐字嵌入。219 实派后在真实发布提交重开 C289、AD218、K218，核内签、唯一整件嵌入、零起字节偏移、物理行偏移和 171 条内外对应，另列外层采纳、发表、检查点原状态、PR17 发令及 PR16 导航和实际 G04。发表前的时间、提交、偏移及 G04 均待实取。

|计数时点|216–220 窗|X16 累计|换代|
|---|---|---|---|
|218 裁定、检查点及 289 合同实际发表与回读之前|2/5|17|17/20|
|上述三件实际发表与回读后|3/5|18|18/20|
|220 裁定、检查点及 221 合同实际发表、回读且各席收尾|5/5|20|20/20|

历史 C12=9、C13=1、X14=22、X15=10。219 无五批暂停。219 作者与独审均未派，首次 G00 未取，结果目录未建。X16 须实际发令才有作者。220 全席收尾后在派 221 作者前暂停，有遗留任务才交接。在第 220、240、260、280 批均按五批停点和二十批换代办理，交接延续暂停。第 300 批或提前完成全部分析即停止。

## 2　有类型的输入、观察点和相邻工作

本包解决一个日常接口问题。目录和文件元数据分别存有 kuid_t、kgid_t。读通用辅助函数时，需要知道结构成员中保存的数值、由条件编译选中的投影、谓词取得的布尔结果分别是什么。C278 L385–395 的 tmpfs 子节点建立、C281 L911–924 的 devtmpfs 挂载上下文和 C288 的 FAT mode/attrs 均留在原题。固定 lead 与 exec 的既有主线文档中已核查本题的投影和比较符号，检索范围见自检。这里合读两类包装值、两支投影、十个二元谓词和两个一元谓词，所有具体结论限于本题的数值与头文件。[固定定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/uidgid.h#L20-L118)

U L20–30 分开登记两个结构及初始化宏，L54–58 为两种类型各自的零和 INVALID 命名常量。K L46、48–49 及 P L49–52 界定 bool 和两条独立 unsigned int 别名链。I32 的定宽声明作为 x86_64 普通 32 位无符号模型的旁证。本合同明确假设 uid_t、gid_t 在夹具中均为此宽，MAX 为 4294967295，PREV 为 4294967294。宏的 -1 存入各自无符号成员，保留初始化表达式、存储类型和规范十进制值。结构类型始终区分，左右只在本家配对。真正的 C 函数返回 _Bool，YAML/DOT 对应的归一值须可还原为布尔；布尔 false、无符号数值 0、空指针和缺键分列。

U L32–52 是 #ifdef。同一宏的形参状态 D1（定义为 1）、D0（定义为 0）、N（未定义）各按题面独立建模。在固定树按完整词检索 CONFIG_MULTIUSER，命中位置限本头 L32。配置文件及 include 的搜索结果不能替代特定翻译单元的编译命令、外部定义或实物。U L120–188 的 namespace 方案均是注释。F L551–552、S L40–41 只作有类型字段的上下文。V L53–54、115–116 是同一真实请求内两个具名零的文本赋值。只在 W08 将这两个左成员作为夹具的来源，右成员及所有比较调用仍是独立建模。场景归属止于这两行及对应字段声明。F L1479–1497 的四个包装体仅有被注释的转换内容，不能给本题提供读回。任务不涉及用户、真实凭据、命名空间映射、访问决策、设备创建或请求执行。

|案|宏状态|UID 左|UID 右|GID 左|GID 右|观察目的|
|---|---|---:|---:|---:|---:|---|
|W01|D1|17|42|70|7|两族方向相反|
|W02|N|17|42|70|7|同一组原值，宏未定义|
|W03|D0|17|42|70|7|宏已定义为零|
|W04|D1|42|42|7|7|两家族成员相等|
|W05|D1|INVALID_UID|PREV|0|INVALID_GID|两端有不同类型的命名哨兵|
|W06|N|INVALID_UID|PREV|0|INVALID_GID|保持同一存储值，选择另一投影|
|W07|D1|65535|65536|65536|65535|越过 16 位，两家族互换|
|W08|D1|GLOBAL_ROOT_UID|17|GLOBAL_ROOT_GID|7|左侧来自 V L115、116 的两个具名赋值|

W01/W02 比同组原值跨分支，W01/W03 比定义值变动，W01/W04 比同一有效分支中的不等与相等。W05/W06 比两个相反方向的 INVALID 在各分支中的存储及返回。W07 的两个家族在 16 位边界上方向相反。W08 区分两个具名零、两个有类型的右值和两个真实赋值点。CONTROL 每一对写明固定量、变动量与受影响输出，不把 W01/W04 描述为只变一个字段。所有案分别从表中初始化，不能把上案结果串作下案输入。题面为普通值或接口自身命名的比较哨兵，不形成对内存和外界的动作。

两个真实标量投影的定义分别是 U L33–36、38–41（成员值）和 L43–46、48–51（返回类型内转换的 0）。五种比较按 eq、gt、gte、lt、lte 固定顺序记录，另对左、右分别调用 valid。逐函数保留全名、入参、静态返回类型、比较运算符、实际取值行及传回值。下表是每个函数内真正消费的物理行，整族范围只是导航。

|家族|选成员|选零|eq|gt|gte|lt|lte|valid|
|---|---:|---:|---:|---:|---:|---:|---:|---:|
|UID|35|45|62|72|82|92|102|112|
|GID|40|50|67|77|87|97|107|117|

A 图从四个各有类型的存储成员正推，选择两组投影，再按上述十二个函数原式独算。B 图从每案的有效支和左右值独立建立两家族三态顺序（小、等、大）并复原五元谓词，另逐侧按同类型最大值独算 valid。每图自行登记本图题面行、所有段的定义/用处和证据。验证 eq 与两方向严格比较互斥完备、gte/lte 与三态的关系及两侧 valid。两个家族不可相互代入。相等结果可以来自投影归零，也可以来自两个相等的已保存成员。验证每输入成员保持初值，内联谓词不改结构。二元谓词每个源式各写两次投影函数调用，一元谓词每次一次；五个二元加两次一元在每案每家族共 12 个源级投影用途。C 的两个操作数求值次序以及实际优化后的指令、动态调用次数均不作断言。

两图采用相同逻辑坐标。SU、SG 为分别封装的左右输入，PU、PG 为有类型的左右投影结果，RU、RG 为五元布尔返回，VU、VG 为左右两项 valid 返回。下列箭头是分析中的值依赖，每个格表示一对或一组值流。它们不宣称七次独立函数调用共用了一次机器读取。

|边|方向|取用条件|本图应能定位的源码|
|---|---|---|---|
|H1|SU → PU|D1 或 D0|U L34–35|
|H2|SU → PU|N|U L44–45|
|H3|SG → PG|D1 或 D0|U L39–40|
|H4|SG → PG|N|U L49–50|
|H5|PU → RU|每案|U L62、72、82、92、102|
|H6|PU → VU|每案|U L112，左右各一个函数结果|
|H7|PG → RG|每案|U L67、77、87、97、107|
|H8|PG → VG|每案|U L117，左右各一个函数结果|

每图每案八个候选格，登记案址、方向、实际源及目标、支、selected、takes、类型和值、实际实现物理行及理由。有两条平行候选边的两端相同，要保留边号。未选格保留候选源、实现和理由，takes=0，未发生的输出显式记 null 和类别；选中而输出 0 或 false 仍是实际取值。H5/H7 的五元返回和 H6/H8 的两项返回保留有序字段名、原函数名及两个输入标量，不准用单个真假掩盖不同的比较。逻辑组被取计 1，避免按五个分量或两端重复计。H5–H8 是输出终点。A 可逐案列格，B 必有可解析的真正有向箭头及每案属性，不能以一串标签代替端点。无顺序的图义分别映回每个源式。

每图全组应有 64 格，实取 48、未取 16、takes 合计 48。另按 W02、W05、W08 抽样，每图 24 格、18/6/18。汇总分别从冻结的 A 和 B 原文取数，核每案每边的选择、全部分量、汇总及两个输入身份，不以 A 的数据生成 B。T、D、E 引用本件真正从哪一张图、哪一物理行重开。B 如把箭头与案属性分开放置，记录两处。新技术门保留两图各三个样本的实值或可无歧义取回的精确键、坐标、摘要，说明实际展示、单纯定位及留在各自原图的字段。

## 3　218 三项开放文档的原笔、补正和独立判闭

按已采纳的 I218 L201–209 逐项处置。原作者仅在后件署补正候选，独审对各项另作判定。旧提交及原独审字句保留。

### R218-01　24 份取件组合各自来自哪里

E218 L248、251 报告 216/217 各六件、每件两套留件。L251 为 3422 B、1 LF、225d3f1743a2。E218 L25、27–54、55–82、83–110 对 216 仅登记 D/E 的固定依据。G04216、G04217 是同轮 lead 回读，不能独自定位 exec 两套留件。独审原判见 I218 L203、205。下表每行同时应用到两座实际根，形成 2×6×2 共 24 格。B/LF 是固定成品全件含行尾；表中的版本、结果目录及有序本名是重开的正式地址。

|批|实取者|相对工作根的唯一对象目录|exec 提交|
|---|---|---|---|
|216|X16|snapshots/window-216-220/round-216/after-exec/objects|d4b4805b5cd6|
|216|原作者|snapshots/window-216-220/work-216/author/author-g04-raw/objects|d4b4805b5cd6|
|217|X16|snapshots/window-216-220/round-217/after-exec/objects|aac6ed240413|
|217|原作者|snapshots/window-216-220/work-217/author/author-g04-raw/objects|aac6ed240413|

216 目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/。217 目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/。活动 ref 为 claude/dazzling-cori-q0dnyt，固定 ref 为该行所在批的完整提交对象。每座原件分开保存两条 Contents 元数据及独立 API Blob。

|批|i|记号|目录内本名|Git Blob 短12|原行|B|SHA-256短12|
|---|---:|---|---|---|---|---:|---|
|216|0|M216|MANIFEST.md|407b34fbdaed|1–109|21611|8a7977f01cc4|
|216|1|T216|kernel-list-range-dequeue.md|cf6eb2b4a45e|1–1255|235626|4901bda5ab2f|
|216|2|A216|facts-and-boundaries.yaml|24deece3c901|1–1359|244657|6deeb30b5ca9|
|216|3|B216|kernel-list-range-dequeue-paths.dot|9ac10766d951|1–1285|264143|b5cca1a6ac82|
|216|4|D216|deferred-findings.yaml|cbb2c3667c7d|1–3771|2152991|72272935a77f|
|216|5|E216|evidence.md|e8f51db56b81|1–3269|1404180|46f8924dfb15|
|217|0|M217|MANIFEST.md|6dc405f0b7d2|1–85|24224|599020354568|
|217|1|T217|kernel-pci-header-fields.md|70f2df89b50a|1–164|98838|a50448dcd1d6|
|217|2|A217|facts-and-boundaries.yaml|c8f07db2a477|1–154|71315|db3a18602a57|
|217|3|B217|kernel-pci-header-fields-paths.dot|d37746cafb00|1–138|76293|278b6ba40a14|
|217|4|D217|deferred-findings.yaml|522770f17858|1–127|514834|c3314f23ade2|
|217|5|E217|evidence.md|d9642d3fdce2|1–336|162086|477d24be7737|

i 为该批 package.json 的六件零起索引。每格重开该座对象根的 commit.json、active-i.json、fixed-i.json、blob-i.json、verified.json，核活动/固定的路径、各自 ref、sha、encoding/size、独立 Blob 的 sha 和原始内容、固定提交对象和正规路径的全件字节。已实际回查的 216 D/E 两座均为两路 Contents encoding=none，必须分别取该座 raw-content-active-i.raw 与 raw-content-fixed-i.raw，然后和独立 Blob、固定提交逐字核；其余按该渠道声明 base64 解码。整件读取可记 L1 至表列 LF 及摘要。分列本件亲取与转引，若转引则写 I218 具名原文行、原见证人、哪座哪件哪条路及其实际证明范围。不能把同一格的姓名称谓、四套相同叶名或转引换作亲取。219 在 E 的实际消费处列这张紧凑索引和每格实际渠道与结果。独审以四个不同根重开 24 格，核 216 前四件的八条归属、216 D/E 的八份分 ref raw、217 的十二格。版本、文件、分路原始字节和消费范围均匹配，才可单项签闭。只列逐件根/索引及校验数据即可。

### R218-02　M218 原落款及实际成品交回的时序

M218 L265 原落款上海 10:23:55（159 B、1 LF、00006d0b5f04），L192 实取样本为 10:23:58.852（365 B、1 LF、359b72a17eed）。在绑定的 EXEC-78 本人原生记录按零起序号重开，时间均为上海同日。478 是原生 token_count，输入 14256405、缓存 13930687、输出 62177、总量 14318582。485 在 10:24:15.116 返回已生成六个文件，各件总和 726136 B。501 在 10:24:40.681 返回交回单检查通过和短摘要 bc9b7985fc76。511 在 10:24:52.541 是该作者在本人原处确认交回的最终答复，同一单、同一总字节数。其后 X16 与作者分别完成 §1 两次 G04，原生 596 在 10:28:35.489 确认同一 STOP_WRITING。M218 仍是原字。实际观察到的生成/确认返回给出了时序证据，不能从工具返回时间虚构一个精确写盘或手签瞬间。

219 在 E（M 以实际用途引用）分别列原签行与效力、原用量行、实名实例与原生序号、两个工具的返回内容所证、原处答复、实际 G04 和停笔。私有原件通过工作令绑定的原会话核对；公开只放可回定位的原生身份、序号、时刻、必要数值和短摘要。若只消费 I218 L207，按具名转引列其证明范围，未在该行出现的原生 511/596 要另取原处或明确另据。独审从两个固定 M 行、同一作者原生 478/485/501/511 和本人交回单核 6 件及摘要，再分别核 G04 和停笔。须能区分旧印时、样本实取、成品报告和具名确认，判定旧印时不足以定位完整 M 的确认。独审方可签闭。219 自身用量实取时间须在署名时间之前或相等，交回单另记生成及核回实刻。保持样本边界，无需使 M 预记未来交回。

### R218-03　U211-01 的四个有类型空串

D218 L436（10275 B、1 LF、9f2de9f0eead）的 exact_key 指回 OD211 L201（27090 B、1 LF、21e8c5561356）根 /new_technical_gap。该根的 static_witnesses 有 14 项。下列路径均接在 /new_technical_gap/static_witnesses/ 之后，每个键都实际存在，值为长度零的 str。

|序号、图、案|确切相对路径一|确切相对路径二|
|---|---|---|
|6，A211，C01|6/context/source_text|6/modeled_mount/mnt_devname/selected_text|
|13，B211，C01|13/context/source_text|13/modeled_mount/mnt_devname/selected_text|

对这两份见证还要核各自 modeled_mount/mnt_devname/copied_octets 是 []，owned_separately 为 true。D218 原摘录列了这些列表和布尔。后件在 D 描明该摘录的覆盖类型、原指针及四个空串的原键/类型/值。允许按四键增补或按摘录界面明示。独审分别在 A211/C01 和 B211/C01 的原见证用键存在检查后读值，核两份的 route、case、四个零长字符串、两份空列表和 true；严格区别字符串、列表/映射、null、布尔、缺键，未见类型只作判别规则。D218 的空值清单覆盖范围明确且四键均可重开才签闭文档。U211-01 仍 TECHNICAL_DEFERRED / needs_evidence。[原门](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201)

## 4　原签台账、当批差量及将来的证据

I218 L232–402 逐行 171 个限定 ID。97 行“维持已闭”、67 行“维持技术待证”、3 行“本次签闭”、1 行“本批新增技术待证”、3 行“本批新增开放文档”。沿原行保留签署词和顺序，登记实际发表的 AD218 对应物理窗、原件短摘要、同一固定提交和唯一嵌入。219 D 以该签本为基础，可一份连续原窗、逐行索引规则及新差量表达，逐行反解须相同。部分来源内字段缺席的保留原貌，不用缩写改写旧限定 ID 或首登人的签词。

216 作者冻账 89/6/66、审后 94/3/66。217 作者冻账 94/3/67、审后 97/3/67。218 作者输入 97/3/67（167），新增 U218-01 成 97/3/68（168）；218 独审签闭三项文档另开三项，成为 100/3/68（171）。219 作者从该原签开始，三项补正状态 PENDING_INDEPENDENT_REVIEW，作者签闭零项。本题只首登一项 MyOS2:219:U219-01，若六件完成则作者冻结 100/3/69（172）。219 独审签结和新开按其实际工作另计。D00-218 不得随交稿自动结清，旧项技术状态不因文档补正变动。

68 项既有技术门由 D218 L376–442 的 67 个限定 ID 及 L461 的 U218-01 组成。沿每个键的 original.source、source_versions 中版本/路径、物理窗、含行尾短摘要及 exact_key 回开原根。在 65 个拆分索引中区分原授权、证据、阻断/允许、角色路径、字段类型、显式空布尔和同级见证；另两项保留完整原门的精确键与值。原门没有的字段不用统一模板补出。U214 取 OD214 L3200 并另取 L3202–3213，U215 取 D215 L4917 和 L4919–4930，U216 取 D216 L3735 和 L3737–3764，U217 取 D217 L117 和 L120–125，U218 取 D218 L461 及 L455–460 两路三样本。有同级见证的根指针连同原同级行、案和图归属登记。219 用可验证的原件指针、既有原签基础和本批差量即可，不必将旧门的全部嵌套字节沿各代复制到六件。独审按限定 ID 从索引重新定位原门及原委托、所需证据和状态；R218-03 的四键属于其独立文档补正。

U219-01 限于实际构建中一次普通 UID 或 GID 数值比较的真实归属。记录由谁、何时首登，授权待 Owner 指定构建、配置和非敏感观察范围。重开须同一构建及翻译单元的配置来源、宏定义状态、选定投影体和谓词/内联用处、同类型左右输入及相应返回的可信原始记录。另一具名实例只在所给记录范围内核回。这个门阻断实际归属推断，允许本批静态普通值。没有范围外取证或实际运行。两图静态见证对准 §2 的三个样本，独立保留四个终点的全部布尔分量和六条实选流、两条未选流。

## 5　交付、证据与先读后取的首门

219 结果六件的正规目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/。每件以协议要求的 YAML 元数据开头，DOT 使用支持的注释头。逐件列本件真正消费的路径、固定提交或具名原件、版本摘要、物理行、含行尾字节摘要和用处。整篇导览与断言实际取值点分别列，成品图的引用使用冻结后实际行。表头的设计取证不代替作者本人的读取。

|文件|成品验收要点|
|---|---|
|MANIFEST.md|列六件、实际派工、两项实读及首次 G00 时序、P1–P13、自检用量，明确采样、署名和交回时刻的界面。列旧树规模与净增。|
|kernel-uid-gid-projections.md|逐家族解释初始化、两支投影、十比较及两个一元函数。给八案完整类型和值、四个结果端点和控制对。按实际用途引用历史补正。|
|facts-and-boundaries.yaml|A 正向图。每案输入、两个投影对象、十四个返回分量、八格有类型依赖和状态、全组及样本汇总。|
|kernel-uid-gid-projections-paths.dot|B 独立三态次序和 valid 推导、实箭头及案数据。分别保留宏状态、输入存储、来源、选中/未选及全部终点。|
|deferred-findings.yaml|171 个原签 ID 的无损索引和增量、三个文档候选、独立判闭条件、68 个旧门的可复开指针与 U219-01、两图抽样。|
|evidence.md|六段体内正式原引，各按协议逐字保留。直接复读已冻结 A、B 的对象版本和实际物理行，重取三份样本×两图。登记三项历史补正的原件、每项的来源与证明界面。|

A、B 分别冻结后才让 M/T/D/E 消费其实际字节。从成品重新解析各处汇总，核四端点、布尔序、候选与实际次数，抽样两图独立。不得使 D/E 相互依赖最终摘要。每一件写自己的实际来源。受派作者的 P2 正式断言集中在 E。设计参考的六个候选窗如下，每窗仅函数体内相应语句。断言的范围只及本行，真实分支和类型用周围行另证。M/T/A/B/D/E 计划正式数 0/0/0/0/0/6。本设计自身 P6=0/0/0，未来作者、独审据实逐笔复核。

|函数与分支|U 物理行|B / LF / TAB / SHA-256短12|限定义句义|
|---|---:|---|---|
|__kuid_val，宏已定义|35|19/1/3/5a2a0991afb5|UID 投影返回入参的成员值。|
|__kgid_val，宏未定义|50|13/1/3/f00cecc26446|GID 投影在本支返回零。|
|uid_eq|62|48/1/2/7e4cda6e16af|比较左右 UID 投影是否相等。|
|gid_gte|87|48/1/2/5fa72842f55a|比较左 GID 投影是否大于或等于右侧。|
|uid_valid|112|40/1/2/00c1e101a1d6|将本 UID 的投影与 uid_t 转换的 -1 作不等比较。|
|gid_valid|117|40/1/2/979000b56ec3|将本 GID 的投影与 gid_t 转换的 -1 作不等比较。|

P1 各件及公开短报扫连续四十位十六进制、私人绝对路径与凭据。启动原句用 CONV L6 原字，P2 标题以 PRO L22 为准；六处正式句核完整定义、原路径、实取 1–5 行、TAB、空格、行尾与来源。P3 核完整 ref 和提交对象，refs/remotes/origin/time@a039d9803ade、现场 refs/remotes/origin/master@265f8a5a04cd、历史 refs/heads/master@e8e60cd19540 分开。time 与现场 master 两个金丝雀为 options_flags.cmake L41（6019436417ad）、panic.c L79（2e9d5b195559）；历史 master 为 L40（69f129d529fe）、L79（a66882bf491d）。PR base 元数据 de3bb1df906a 单列。P4 对配置、否定和调用范围只据实际检索及固定上下文。P5 外部意见回原出处。P6 三数 verified_claims、quotes_reconfirmed、downgraded_to_inferred 由本次实际复读求得，失配按规降级。P7 证据缺口入延期。P8 保旧树加六件。P9 独立复查表列可核的静态材料，完整本地闸及项目运行均 NOT_RUN。P10 交文档，P11 首波仅导航，P12 分列既往规模、增量与未测值，P13 真实署名与原生用量。仅阶段 2 的固定文本、原始字节、普通值，禁止项目运行、项目脚本、编译预处理、链接、Graphviz、QEMU、实机、真实 I/O 或安全测试。

X16 先发表并完成 AD218、K218、C289 的真实回读；继而另次真实派 219 作者。实派作者本人先按现行 28 项独立实读、确认最后一段，再全文亲读同一个实际发表提交的本席合同 C289、同轮裁定 AD218、检查点 K218，核具名 I218 原件。两项阅读完成且结果返回后，才在独立工具调用取本人首次 G00。记录各项实际原生位置和时刻。压缩后第一次操作只读恢复，结果单独返回后续办。首次 G00 核真实 refs/提交、金丝雀、干净工作树、目标目录未建、无在途写和写锁、PR16/17 的 open/draft/head/base、两 PR 的 issue comments、inline comments、reviews 分页到空。历史正项各在指定原评唯一、负项为零。219 设计没有代取 G00。

G01–G03 由真实作者完成、重新打开成品自检、交回冻结六件。X16 唯一发表，原 exec/lead 分支及 PR 上保全旧树，expected-head、force=false。原父、提交、净新增六件及每件字节、Blob、行数据实记录。X16 与原作者分取 G04，核本人冻结原稿、活动 Contents、固定 Contents、API Blob 和固定提交对象。encoding=none 各从本路 ref 取原始内容。核实际 PR 讨论末空页、正项唯一和负项零，原作者签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING 后才另派独审。其独立对照原范围、两图、引文、补正及未结门。技术上限 PASS_BOUNDED_SOURCE_MODEL。文档仍有退回项则 RETURN_DOCUMENTATION；其余静态门已过而完整 P9 未跑时，正式上限 PASS_PENDING_LOCAL。198 号要求固定仓库位置、提交、六件、原回执、未结项，通知按实际授权和渠道。[短通知规定](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L34-L59)

受派者全文实读 63 号，按真实发生的尝试记录 write_retry_log。条款原文如下。[63 号](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

本席原生用量样本截至 2026-12-20T03:03:57.429Z（原生零起 359）。累计输入 4602926、其中缓存 4276377、输出 33500、总量 4636426 token。可见单次输入最大 241135，记录窗口 258400。实际驻留峰值、账户计费及父子去重未测。

设计署名　MYOS2-LEAD-002-CODEX-DESIGN-219　01a2915a-81aa-7c10-a5fc-e24cb7d30762　gpt-6.2-astra / max　UNATTESTED　2026-12-20T11:03:58+08:00（上海）。
