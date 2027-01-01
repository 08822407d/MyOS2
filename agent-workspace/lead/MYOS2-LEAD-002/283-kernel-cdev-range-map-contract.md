---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-CDEV-RANGE-MAP-213
batch: 213
record_type: successor_contract
evidence_class: 固定源码与旧提交、两次回读、采纳的独审原笔、阶段 2 有界设计
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-213
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-213
design_task_id: 01a28e0e-9776-7283-919a-6cbcfec0ba15
client_model: gpt-6.2-astra
client_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-19'
date_timezone: Asia/Shanghai
status: final
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
exec_parent_short12: 3c125777367a
source_pin_short12: a039d9803ade
base_snapshot: time @ a039d9803ade
phase: 2
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_P6: 0/0/0
design_new_topic_execution: NOT_STARTED
owner_turn: 01a28dbb-f36d-7af1-837b-1b74b87df415
prior_cadence_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
adopted_212_sha256_short12: 9d4655d36cee
window_accounting:
  before_212_publication_readback:
    five_batch: 1/5
    X16: 11
    handover: 11/20
  after_212_and_283_readback:
    five_batch: 2/5
    X16: 12
    handover: 12/20
  after_215_and_216_readback:
    five_batch: 5/5
    X16: 15
    handover: 15/20
    stop_before_author: 216
inputs_read:
- mykernel/drivers/base/map.c
- mykernel/drivers/char/char_dev.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md
- agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md
- agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
- mykernel/include/linux/kernel/kdev_t.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/include/linux/kernel/kobj_map.h
- mykernel/include/linux/device/cdev.h
- mykernel/include/linux/kernel/kobject.h
- mykernel/fs/vfs/dcache.c
- mykernel/drivers/char/tty_io.c
- mykernel/include/uapi/linux/major.h
- mykernel/include/linux/fs/fs.h
- mykernel/include/uapi/asm-generic/errno-base.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md
- mykernel/lib/list/double_list_types.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot
- mykernel/fs/vfs/inode.c
- mykernel/block/bdev.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md
- mykernel/include/linux/block/blk_types.h
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
personal_reading:
  receipt: 28项/13段，本人按实际返回逐段确认
  cohort: 16 项现行项目规范、MA 采用及全文核读、Mne 指定原文、review-kit 配套
  last_confirmed_at: '2026-12-19T19:28:17+08:00'
  sources:
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md L1–610 | 199d80aca4e3
  - 435d601a7cec agent-workspace/README.md L1–52 | 3eacc59b473a
  - 435d601a7cec agent-workspace/conventions.md L1–63 | 78cf52c177ed
  - 435d601a7cec agent-workspace/tasks/00-gpt-task-protocol-v2.md L1–117 | 3a38f239f4a8
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md L1–108 | 87611ad53e68
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md L1–41 | 9fbdaf9a174b
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md L1–45 | 3c4665950f27
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L1–79 | a60f26834a71
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md L1–68 | 4170527390d2
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md L1–58 | e2f8e1ad062d
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md L1–65 | 256e51a561a5
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md L1–68 | 94610f2cbccc
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md L1–140 | b48ecd092860
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md L1–59 | 078c013e797e
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md L1–67 | 15df133f06ce
  - 435d601a7cec agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md L1–122 | 5663f6a293fe
  - Meta-Agent 016ab9422da4 reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md L1–17 | 747381e11a89
  - Meta-Agent 590e4eb16508 reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md L1–35 | d93ef66c34dc
  - Meta-Agent 590e4eb16508 reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md L1–33 | 2895ff5b585b
  - Meta-Agent b234c6c91a2e current/behavior-guidance-entry.md L1–49 | b6f90a7ded46
  - Meta-Agent b234c6c91a2e agent-guidance/model-registry.md L1–94 | d028276fd654
  - Mnemosyne 273f02080353 README.md L1–44 | 6470d9888f7e
  - Mnemosyne 273f02080353 commands/receive-mnemosyne-handoff.md L1–86 | 27c9c8ae49f3
  - Mnemosyne 273f02080353 current/human-approved-spec.md L186–205 | 6565dda20b88
  - Mnemosyne 273f02080353 notes/registries/project-research-display-name-registry-v0.1.md L445–595 | 44623fc0b5cd
  - MA 590e4eb16508 review-kit/README.md L1–19 | 2022395d8ee4
  - MA 590e4eb16508 review-kit/archive/agent-guidance/norm-candidates/README.md L1–94 | 8a04c2610fe0
  - MA 590e4eb16508 review-kit/FULL-RULES.md L1–572 | c875594cc212
open_questions:
- R211-02 仍待新独审按本合同判闭
- R211-03 仍待新独审按本合同判闭
- R212-01 仍待新独审按本合同判闭
- R212-02 仍待新独审按本合同判闭
- R212-03 仍待新独审按本合同判闭
- 62 个旧技术待证各守原门，213 唯一拟增 MyOS2:213:U213-01 待另授权与具体证据。
- 212 三件实际发表提交、公开嵌入偏移和后继首 G00 按其原时点实取。
source_version_format: 固定提交 | 完整文件 Git Blob/原笔身份 | SHA-256 短12 | bytes/LF | 相对路径
source_versions:
  MAP: a039d9803ade | 1a5c2c444442 | b4bcd33843ec | 3192/159 | mykernel/drivers/base/map.c
  CH: a039d9803ade | 3458d28ee4ec | bbe1c9a44034 | 4124/188 | mykernel/drivers/char/char_dev.c
  WO: 435d601a7cec | ddc6117ded77 | 199d80aca4e3 | 90690/610 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  K211: 435d601a7cec | 14c6faea706e | 6b04d3b0cdea | 11422/178 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md
  C282: 435d601a7cec | 83f0730afa2f | 50c5ac27e4a7 | 94862/557 | agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md
  I212: 同次 AD212 的原笔，待发表核嵌入 | 已采纳原笔 | 9d4655d36cee | 64990/386 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md
  C251: 435d601a7cec | 09d94413b4d8 | 1af29e9f1ae5 | 40217/396 | agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
  KD: a039d9803ade | bf05dd06471e | 36d955513261 | 2075/82 | mykernel/include/linux/kernel/kdev_t.h
  TYP: a039d9803ade | ef531baa8317 | 455ddf978d1c | 6524/240 | mykernel/include/linux/kernel/types.h
  LL: a039d9803ade | 101d49bbd30f | e169e4f1c4f8 | 906/41 | mykernel/include/linux/kernel/asm-generic/int-ll64.h
  ULL: a039d9803ade | 14802a5ae5f4 | 99eec9bd74a3 | 874/38 | mykernel/include/uapi/asm-generic/int-ll64.h
  OPT: a039d9803ade | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake
  KM: a039d9803ade | 6679875da5ef | 60ecd1790799 | 631/23 | mykernel/include/linux/kernel/kobj_map.h
  CD: a039d9803ade | ad7007b69529 | 5965ec530984 | 792/34 | mykernel/include/linux/device/cdev.h
  KO: a039d9803ade | c01fab8e15de | 2d06bfca7176 | 7786/226 | mykernel/include/linux/kernel/kobject.h
  DC: a039d9803ade | eca8e13627fa | c6d0e71c1642 | 10660/424 | mykernel/fs/vfs/dcache.c
  TTY: a039d9803ade | 41084fc78b21 | 6066a8ff9738 | 6441/226 | mykernel/drivers/char/tty_io.c
  MAJ: a039d9803ade | 89cbcec1f41d | 30bd41d7171f | 4932/177 | mykernel/include/uapi/linux/major.h
  FS: a039d9803ade | fe527991618b | a05313d1cfc5 | 121597/3508 | mykernel/include/linux/fs/fs.h
  ENO: a039d9803ade | 8705e60aee51 | 14ba3fde1b5a | 1665/42 | mykernel/include/uapi/asm-generic/errno-base.h
  A211: 65bdd0f9361d | a1ecb03dc01a | eb4fa3201939 | 501130/226 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml
  B211: 65bdd0f9361d | d2f10770a688 | 33eaec89777a | 522786/230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot
  E211: 65bdd0f9361d | 0963d801fa76 | f97421678849 | 404739/270 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md
  E212: 3c125777367a | 9c7a4bcf45c5 | 6414c5c740c7 | 1132145/1177 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md
  LT: a039d9803ade | 2ef93df3fe63 | d457017a2713 | 309/17 | mykernel/lib/list/double_list_types.h
  A212: 3c125777367a | 62368b3a7c6a | e22fcbfaadee | 251217/1736 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml
  B212: 3c125777367a | 3bb4229ab357 | 23899779a0c6 | 257588/1769 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot
  IN: a039d9803ade | a8dd59c50412 | 02595a62dbee | 9874/394 | mykernel/fs/vfs/inode.c
  BD: a039d9803ade | 8f675b9d5573 | 3f5fe8bc1c48 | 9504/383 | mykernel/block/bdev.c
  D212: 3c125777367a | 929aa725b8da | 94b0e5417ead | 789007/505 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml
  D211: 65bdd0f9361d | d9c39d4bd39f | 7614e8786fd1 | 919946/201 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
  I211: 435d601a7cec | 原笔，公开嵌入偏移+91 | 71fd23fdcca5 | 57983/356 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
  AD211: 435d601a7cec | e4ba0b1ba871 | 830506b93c13 | 62364/447 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
  D206: f0a53e9be8cc | 82d096df3a93 | 18777c307309 | 405453/692 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
  D210: 70ec23a6e021 | e92eca9bbbae | 88d0507a6ab3 | 834185/187 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
  I206: 70b7e93051d2 | 原笔，公开嵌入偏移+85 | b44527d83335 | 38897/383 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
  I210: 5e5f8bf45a27 | 原笔，公开嵌入偏移+89 | 9e7c827d35ab | 53305/409 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
  AD206: 70b7e93051d2 | ae0f02fc76c5 | 5e1498cbae0d | 43306/468 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
  AD210: 5e5f8bf45a27 | ebb1b27b39db | cc288591642e | 58267/498 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
  M212: 3c125777367a | 52bca07d4b92 | 2226325e76d5 | 44494/230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md
  T212: 3c125777367a | 6442d5c4ccf8 | 6831bb68918e | 46177/210 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md
  BT: a039d9803ade | a376f0aed591 | 7b9303e8ab77 | 17648/543 | mykernel/include/linux/block/blk_types.h
  PRO: 435d601a7cec | ebb0e304cf48 | 3a38f239f4a8 | 10239/117 | agent-workspace/tasks/00-gpt-task-protocol-v2.md
  CONV: 435d601a7cec | ca21465d1319 | 78cf52c177ed | 6041/63 | agent-workspace/conventions.md
  DOPT: 265f8a5a04cd | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake
  HOPT: e8e60cd19540 | 69f129d529fe | fb42dce04a4a | 2546/78 | mykernel/scripts/options_flags.cmake
  PAN: a039d9803ade | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c
  DPAN: 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c
  HPAN: e8e60cd19540 | a66882bf491d | 45f2862ffa29 | 6476/213 | mykernel/debug/panic.c
  RET: 435d601a7cec | 2dd70d822b3b | a60f26834a71 | 6281/79 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
source_range_format: 起止 | 角色 | bytes/LF | 原始字节 SHA-256 短12。I212 依原笔行号，同次发表后核外层实际偏移。
source_ranges:
  MAP: 23-41 actual_input 308/19 7545d0d6ba46 | 43-56 actual_input 340/14 23835a7444d2 | 43-76 actual_input 705/34 8b075dc54973 | 46-75 actual_input 599/30 8401b90ca9fe | 58-73 actual_input 319/16 279c96302a76 | 58-75 actual_input 362/18 90606ab8efcb | 68-72 actual_input 128/5 8b7eafb5aafb | 108-116 actual_input 219/9 50dcd7f07d9e | 108-138 actual_input 653/31 139f12f0dab3 | 112-137 actual_input 558/26 6d55c1bb5997 | 114-116 actual_input 97/3 7d9c1e654390 | 114-137 actual_input 529/24 72c8574df764 | 116-116 actual_input 60/1 a97668e36721 | 116-121 actual_input 171/6 6c2341f51b81 | 121-122 actual_input 64/2 fb8c879b1458 | 121-123 actual_input 92/3 7c1e72e699c8 | 121-124 actual_input 102/4 237881528b6c | 123-124 actual_input 38/2 20cae61929a1 | 123-130 actual_input 157/8 2cd697389018 | 125-128 actual_input 84/4 ca9ff80f66f6 | 132-133 actual_input 28/2 f2984f096328 | 132-134 actual_input 42/3 3e7f88ea323a | 137-137 actual_input 14/1 15f3cb589ffc | 140-160 actual_input 406/20 dec1882a1290 | 153-157 actual_input 110/5 77f05bd48731
  CH: 30-30 actual_input 29/1 9c87e4622ae6 | 43-51 navigation 214/9 9d7f6bd274aa | 100-104 actual_input 102/5 7c4c59fe41b7 | 116-131 actual_input 244/16 d55c24918140 | 120-124 actual_input 78/5 046aad326c02 | 120-130 actual_input 176/11 3db022edf294 | 178-184 actual_input 243/7 da1c95841f4b | 178-189 actual_input 309/11 ce9fb24c2789
  WO: 515-610 actual_input 17970/96 86d337d07935
  K211: 103-104 actual_input 200/2 d293039f642a
  C282: 367-369 actual_input 895/3 36f7dd21f801 | 399-400 actual_input 2629/2 3398d531efdb | 433-439 actual_input 3859/7 7684d0c803de | 445-454 actual_input 854/10 5b4ba4f25777
  I212: 8-19 actual_input 387/12 fd62de2b8de9 | 28-45 actual_input 435/18 06152e24086b | 89-102 actual_input 3081/14 eb920c5b4052 | 138-140 actual_input 2489/3 96f451e81c3a | 142-148 actual_input 1270/7 ee3450a0b1e0 | 155-169 actual_input 5300/15 c1d7e23048e8 | 169-171 actual_input 3121/3 1297dcbebdb3 | 169-198 actual_input 15799/30 0460ff400a7d | 173-175 actual_input 3544/3 c0c32e88e822 | 179-192 actual_input 3842/14 9c10876b8914 | 194-196 actual_input 2933/3 4587f89229f4 | 198-198 actual_input 2316/1 c977d8e5341c | 200-206 actual_input 1224/7 a172683169c6 | 206-353 actual_input 10288/148 106bb1216428 | 355-355 actual_input 988/1 6eb2f7a25114 | 358-364 actual_input 1442/7 7d96f40d21c5 | 386-386 actual_input 149/1 f88535bcf92d
  C251: 242-250 actual_input 3071/9 d740210dfead | 259-269 actual_input 1106/11 4a8facc4e3d1
  KD: 5-12 actual_input 268/8 80f564437763
  TYP: 28-32 actual_input 100/5 6da2a565398f | 104-104 actual_input 30/1 54f68f383cab | 104-105 actual_input 62/2 a96364ce9db6
  LL: 13-19 actual_input 144/7 32898b06262b
  ULL: 20-27 actual_input 182/8 54017a85a9cc
  OPT: 38-43 actual_input 181/6 097ec61e1864 | 41-41 actual_input 42/1 cbbe2a0a6613 | 57-60 actual_input 125/4 724dc81e3810
  KM: 14-22 actual_input 395/9 84d98361c29e
  CD: 10-17 actual_input 155/8 4f95892b15fe | 25-25 actual_input 42/1 12f05b3f7ef4
  KO: 59-77 actual_input 584/19 b46a3960f8ea
  DC: 108-129 actual_input 399/22 de833f38c210 | 412-424 navigation 259/13 955363ca25ca
  TTY: 151-151 actual_input 38/1 1bc0e0dcf813 | 156-170 actual_input 556/15 0ea4f79e288b
  MAJ: 19-19 actual_input 26/1 a46edf23e170
  FS: 158-158 actual_input 24/1 68097115525d | 569-569 actual_input 18/1 a79b1bd53699 | 581-581 actual_input 19/1 e8b91c512118
  ENO: 18-18 actual_input 40/1 5ad3c59b34cb | 22-22 actual_input 49/1 9f55e9d072e9 | 28-28 actual_input 43/1 e4a274862462
  A211: 34-35 actual_input 78761/2 66851d53a5aa | 48-48 actual_input 90/1 3a316bc703c1 | 123-123 actual_input 1102/1 3e9d0046ed33
  B211: 36-37 actual_input 78757/2 68c7048ecee4 | 52-52 actual_input 93/1 76790e7ab854 | 127-127 actual_input 1101/1 bb9f695a01e1
  E211: 35-36 actual_input 79039/2 3bea3928dd24 | 219-219 actual_input 394/1 f68444415db6
  E212: 177-177 actual_input 367/1 c59f8d33815c | 226-226 actual_input 269/1 19f308cccc42 | 622-626 actual_input 897/5 6759349cad8d | 691-751 actual_input 5588/61 ecd9d9bd105e | 721-728 actual_input 384/8 e8c973a77dbf | 764-796 actual_input 40355/33 c7635764c58a | 804-838 actual_input 84169/35 c1b36f243aca | 1110-1116 actual_input 11197/7 b3870ddebe3f | 1112-1116 actual_input 3297/5 ece482acc0eb | 1117-1170 actual_input 252553/54 202196b60810
  LT: 13-16 navigation 57/4 983043009a04 | 14-14 actual_input 18/1 b40cc1c285d0
  A212: 57-57 actual_input 3481/1 45dd14ce2aca | 66-66 actual_input 3840/1 e05068582306 | 88-88 actual_input 270/1 5ab76c93f90e | 894-894 actual_input 890/1 561d4d38efaf | 1028-1039 actual_input 1364/12 ec3e80c92c7f | 1130-1141 actual_input 1364/12 52a4e846be26 | 1232-1243 actual_input 1364/12 1faaebc57c71 | 1270-1270 actual_input 155/1 749db1952a5e | 1303-1303 actual_input 153/1 637e972bca15 | 1344-1344 actual_input 153/1 637e972bca15 | 1392-1392 actual_input 153/1 7033f99be68b | 1445-1445 actual_input 155/1 668b1edd2ed5 | 1485-1485 actual_input 153/1 7033f99be68b | 1545-1545 actual_input 155/1 3ab2cfaca107 | 1592-1592 actual_input 153/1 eeaa3c19c757 | 1607-1652 actual_input 8991/46 535dd4701ba5 | 1652-1655 actual_input 5461/4 5a9b65277dd8 | 1657-1736 actual_input 43853/80 4d993be0088a | 1658-1658 actual_input 577/1 cb2d19ca1ae8 | 1666-1666 actual_input 477/1 433cf7f4cd81 | 1673-1673 actual_input 387/1 62c664ab9713 | 1675-1675 actual_input 451/1 263f84094a30 | 1683-1683 actual_input 387/1 629cb822a290 | 1685-1685 actual_input 451/1 77ddc7c82112 | 1693-1693 actual_input 389/1 bdf074975e41 | 1695-1695 actual_input 453/1 089782069854 | 1698-1698 actual_input 965/1 b643981481f3 | 1706-1706 actual_input 479/1 abbe93e4ba3f | 1713-1713 actual_input 389/1 732b1b21cf52 | 1715-1715 actual_input 453/1 660ce91181ff | 1718-1718 actual_input 1159/1 74f0b206e13f | 1726-1726 actual_input 479/1 80f1b16c6c19 | 1733-1733 actual_input 389/1 eae06b9ba9ea | 1735-1735 actual_input 453/1 47445c845fb5
  B212: 59-59 actual_input 3481/1 45dd14ce2aca | 68-68 actual_input 3840/1 e05068582306 | 90-90 actual_input 270/1 71da8bd7cc9a | 906-906 actual_input 890/1 561d4d38efaf | 1040-1051 actual_input 1364/12 ec3e80c92c7f | 1142-1153 actual_input 1364/12 52a4e846be26 | 1244-1255 actual_input 1364/12 1faaebc57c71 | 1282-1282 actual_input 155/1 749db1952a5e | 1315-1315 actual_input 153/1 637e972bca15 | 1356-1356 actual_input 153/1 637e972bca15 | 1404-1404 actual_input 153/1 7033f99be68b | 1457-1457 actual_input 155/1 668b1edd2ed5 | 1497-1497 actual_input 153/1 7033f99be68b | 1557-1557 actual_input 155/1 3ab2cfaca107 | 1604-1604 actual_input 153/1 eeaa3c19c757 | 1619-1664 actual_input 8991/46 535dd4701ba5 | 1664-1666 actual_input 5008/3 22704ddda54d | 1679-1768 actual_input 51665/90 9246863e84cb | 1689-1689 actual_input 672/1 b01051d453b7 | 1693-1693 actual_input 1116/1 9a8e72008505 | 1695-1695 actual_input 1338/1 e88143bb812b | 1735-1735 actual_input 462/1 0c398b36fbe1 | 1736-1736 actual_input 462/1 02acc5daf387 | 1737-1737 actual_input 464/1 0c0f83a9a940 | 1739-1739 actual_input 464/1 c5ebe7e4f00d | 1741-1741 actual_input 465/1 f8813bbbad52 | 1753-1753 actual_input 534/1 b658548e2caf | 1754-1754 actual_input 534/1 228ab8dc8977 | 1755-1755 actual_input 536/1 35f04108c423 | 1757-1757 actual_input 536/1 a971101e060e | 1759-1759 actual_input 537/1 7f64e4350169 | 1761-1761 actual_input 560/1 95dcb15005d9 | 1765-1765 actual_input 562/1 793364f3f13d | 1767-1767 actual_input 562/1 2cfcabd3dfea
  IN: 85-141 navigation 1593/57 ea6a01d469cc | 143-170 navigation 548/28 a829297dbe7d | 238-244 actual_input 201/7 e77bd1441b9c | 240-244 actual_input 145/5 abd754d84cbc | 257-259 actual_input 33/3 24b271eaf3db | 279-282 actual_input 77/4 a8a12374dd53 | 301-319 actual_input 438/19 3dc2d25642ba
  BD: 42-50 actual_input 178/9 c73066ceaae8 | 55-58 actual_input 90/4 e5bf23594499 | 93-97 navigation 109/5 f5705b15ae0d | 138-141 actual_input 106/4 084f90945e28 | 151-157 actual_input 167/7 bcf6d0cdab82 | 153-155 actual_input 82/3 5671196eb9e7 | 231-250 actual_input 452/20 796f700f791e | 248-249 actual_input 28/2 51df7e294e47 | 292-292 navigation 33/1 96ac23c7f957
  D212: 7-15 actual_input 317/9 730177da1ae4 | 316-318 actual_input 444/3 e5a1204d0b0f | 332-340 actual_input 3037/9 34bea6725d0d | 342-485 actual_input 365173/144 fefc31ed7e1f | 487-494 actual_input 47562/8 8824bd22a3d8 | 495-497 actual_input 6863/3 843a92d9a711 | 498-505 actual_input 37292/8 1dec1075e559 | 504-504 actual_input 19851/1 9bd8f53f9541 | 505-505 actual_input 12501/1 619b032fd771
  D211: 8-16 actual_input 317/9 194e534a04e9 | 193-194 actual_input 3922/2 ed80e1a0e997
  I211: 9-19 actual_input 360/11 00002da3ab45 | 196-339 actual_input 9920/144 ffde241da537 | 356-356 actual_input 149/1 60e6073c842a
  AD211: 32-37 actual_input 185/6 f29c22a453b0 | 88-88 actual_input 226/1 b7ac343a17c2
  D206: 7-12 actual_input 210/6 da5ba2fcb617 | 24-25 actual_input 48/2 04656dda081f | 624-625 actual_input 4240/2 0baa5eac78ba
  D210: 8-16 actual_input 317/9 67606f499eff | 184-184 actual_input 2321/1 1d326ad1633d
  I206: 8-16 actual_input 315/9 1055b7988f9e | 318-319 actual_input 172/2 6b6f5ae54faf | 383-383 actual_input 138/1 cdce4f46a580
  I210: 9-17 actual_input 315/9 44b50bec47c3 | 242-381 actual_input 9598/140 8976ac2b1870
  AD206: 30-36 actual_input 195/7 6b59071ffac8 | 403-404 actual_input 172/2 6b6f5ae54faf | 468-468 actual_input 138/1 cdce4f46a580
  AD210: 30-36 actual_input 201/7 4c2b11aae66c
  M212: 179-179 actual_input 794/1 0ec7f60665e6 | 183-183 actual_input 794/1 f751a3bdadd0
  T212: 149-165 actual_input 2020/17 223a44354475 | 167-173 actual_input 654/7 bbe9f01bc2cc | 194-194 actual_input 794/1 0ec7f60665e6 | 198-198 actual_input 794/1 f751a3bdadd0
  BT: 49-51 actual_input 80/3 8dde1571589f
  PRO: 34-54 actual_input 2051/21 55e3dd099ab9 | 34-65 actual_input 2773/32 7d1dc67d8e7a | 34-69 actual_input 2953/36 b54b28266600 | 67-91 actual_input 2238/25 a7df40e0c329 | 92-117 actual_input 2573/26 243faf4d3be1
  CONV: 5-9 actual_input 1031/5 42e426bb6bf2 | 6-6 actual_input 196/1 35a326e1d050
  DOPT: 41-41 actual_input 42/1 cbbe2a0a6613
  HOPT: 40-40 actual_input 29/1 c507a180ec1d
  PAN: 79-79 actual_input 32/1 fbc05cdd7f27
  DPAN: 79-79 actual_input 32/1 fbc05cdd7f27
  HPAN: 79-79 actual_input 36/1 274d8814828a
  RET: 1-79 actual_input 6281/79 a60f26834a71 | 40-56 actual_input 1605/17 3658429a82fb | 73-77 actual_input 750/5 4b20a3a04946
consumption_index_format: 物理正文行 → 版本符号:实窗:角色；a=actual_input，n=navigation，多个消费行可复用同一源窗。
consumption_index:
  306: MAP:43-76:a MAP:108-138:a CH:100-104:a CH:116-131:a
  310: WO:515-610:a K211:103-104:a
  312: C282:367-369:a I212:89-102:a
  314: I212:28-45:a I212:155-169:a I212:169-198:a I212:200-206:a I212:358-364:a I212:386-386:a
  316: WO:515-610:a
  318: C251:242-250:a C251:259-269:a C282:367-369:a CH:43-51:n
  322: KD:5-12:a TYP:28-32:a LL:13-19:a ULL:20-27:a TYP:104-104:a OPT:38-43:a OPT:57-60:a
  323: MAP:23-41:a KM:14-22:a CD:10-17:a CD:25-25:a KO:59-77:a
  324: MAP:140-160:a CH:30-30:a CH:178-189:a DC:412-424:n
  325: TTY:151-151:a TTY:156-170:a MAJ:19-19:a CH:43-51:n
  329: MAP:43-56:a MAP:58-75:a CH:116-131:a
  341: MAP:108-138:a CH:100-104:a CH:178-184:a
  354: CH:116-131:a MAP:43-56:a FS:158-158:a ENO:18-18:a ENO:22-22:a
  358: MAP:46-75:a MAP:112-137:a CH:100-104:a CH:120-130:a
  364: MAP:108-116:a
  365: MAP:116-116:a MAP:137-137:a
  366: MAP:116-121:a
  367: MAP:116-116:a MAP:121-122:a
  368: MAP:121-123:a
  369: MAP:123-124:a MAP:137-137:a
  370: MAP:123-130:a CH:100-104:a CH:178-184:a
  371: MAP:132-133:a
  372: MAP:114-116:a MAP:132-134:a
  380: I212:169-198:a I212:200-206:a
  384: A211:34-35:a A211:48-48:a A211:123-123:a B211:36-37:a B211:52-52:a B211:127-127:a E211:35-36:a E211:219-219:a E212:1112-1116:a DC:108-129:a LT:14-14:a LT:13-16:n A212:894-894:a B212:906-906:a IN:85-141:n IN:143-170:n BD:93-97:n BD:292-292:n I212:169-171:a
  386: A212:57-57:a A212:66-66:a A212:88-88:a B212:59-59:a B212:68-68:a B212:90-90:a E212:177-177:a E212:226-226:a E212:622-626:a E212:1110-1116:a E212:1117-1170:a D212:504-504:a ENO:18-18:a ENO:22-22:a ENO:28-28:a I212:169-171:a
  390: D211:8-16:a D212:332-340:a I211:9-19:a I211:356-356:a AD211:32-37:a AD211:88-88:a D206:7-12:a D206:24-25:a D210:8-16:a D212:7-15:a I206:8-16:a I210:9-17:a I212:8-19:a I212:386-386:a AD206:30-36:a AD210:30-36:a I212:173-175:a
  392: D206:624-625:a I206:318-319:a AD206:403-404:a I206:383-383:a AD206:468-468:a D210:184-184:a D211:193-194:a D212:495-497:a I212:173-175:a
  394: I210:242-381:a I211:196-339:a I212:206-353:a I212:355-355:a
  398: C282:445-454:a IN:238-244:a IN:257-259:a IN:301-319:a BD:231-250:a I212:179-192:a
  402: A212:1270-1270:a A212:1658-1658:a A212:1666-1666:a B212:1282-1282:a B212:1689-1689:a B212:1761-1761:a
  403: A212:1303-1303:a A212:1673-1673:a A212:1675-1675:a B212:1315-1315:a B212:1735-1735:a B212:1753-1753:a
  404: A212:1344-1344:a A212:1683-1683:a A212:1685-1685:a B212:1356-1356:a B212:1736-1736:a B212:1754-1754:a
  405: A212:1392-1392:a A212:1693-1693:a A212:1695-1695:a B212:1404-1404:a B212:1737-1737:a B212:1755-1755:a
  406: A212:1445-1445:a A212:1698-1698:a A212:1706-1706:a B212:1457-1457:a B212:1693-1693:a B212:1765-1765:a
  407: A212:1485-1485:a A212:1713-1713:a A212:1715-1715:a B212:1497-1497:a B212:1739-1739:a B212:1757-1757:a
  408: A212:1545-1545:a A212:1718-1718:a A212:1726-1726:a B212:1557-1557:a B212:1695-1695:a B212:1767-1767:a
  409: A212:1592-1592:a A212:1733-1733:a A212:1735-1735:a B212:1604-1604:a B212:1741-1741:a B212:1759-1759:a
  411: A212:1652-1655:a A212:1657-1736:a B212:1664-1666:a B212:1679-1768:a E212:764-796:a E212:804-838:a D212:505-505:a I212:138-140:a I212:179-192:a
  415: C282:399-400:a C282:433-439:a IN:301-319:a BD:42-50:a A212:1607-1652:a B212:1619-1664:a M212:179-179:a M212:183-183:a T212:194-194:a T212:198-198:a I212:194-196:a
  417: I212:142-148:a I212:194-196:a
  421: T212:149-165:a T212:167-173:a BD:151-157:a BT:49-51:a FS:569-569:a FS:581-581:a TYP:104-105:a I212:198-198:a
  423: A212:1028-1039:a A212:1130-1141:a A212:1232-1243:a B212:1040-1051:a B212:1142-1153:a B212:1244-1255:a E212:721-728:a
  427: I212:200-206:a I212:206-353:a I212:355-355:a D212:316-318:a D212:342-485:a D212:487-494:a D212:498-505:a
  429: MAP:58-73:a MAP:114-137:a CH:100-104:a I212:355-355:a
  444: PRO:34-69:a PRO:67-91:a CONV:5-9:a
  448: PRO:34-54:a
  452: MAP:140-160:a MAP:153-157:a
  453: CH:116-131:a CH:120-124:a
  454: MAP:43-76:a MAP:68-72:a
  455: MAP:108-138:a MAP:121-124:a
  456: MAP:108-138:a MAP:125-128:a
  457: MAP:108-138:a MAP:132-134:a
  459: E212:691-751:a BD:55-58:a IN:279-282:a BD:138-141:a BD:153-155:a IN:240-244:a BD:248-249:a
  461: OPT:41-41:a DOPT:41-41:a HOPT:40-40:a PAN:79-79:a DPAN:79-79:a HPAN:79-79:a
  463: PRO:34-65:a PRO:67-91:a PRO:92-117:a
  465: CONV:6-6:a
  471: RET:1-79:a WO:515-610:a
  473: I212:89-102:a RET:40-56:a
  475: RET:1-79:a RET:73-77:a
---

# 第 213 批　字符设备号范围如何登记，如何按号找回对象

本合同追踪已经给定的字符设备号与 `cdev` 对象。登记一个跨主号范围后，再登记范围内的两个单号，以及散列到同一桶的另一主号。交付应使读者能够从任一指定快照和设备号，直接查到处理该号的范围、回调、嵌入对象和输出下标，或解释一次有界查空的每一步。登记顺序和查找使用同一组快照。[MAP L43–76](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L43-L76) [MAP L108–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L138) [CH L100–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L100-L104) [CH L116–131](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L116-L131)

## 原令、设计依据与交付边界

Owner 在 X16 原生轮 `01a28dbb-f36d-7af1-837b-1b74b87df415` 恢复 211 至 215 批，承接节奏轮 `01a277b3-3e3d-7212-8fe0-8889d75dea13`。依工作令第 30、31 条，X16 为唯一协调、采纳和远端发表人。MyOS2 采用 MA 1.1-r10.359。设计者本人已按原生返回读完 28 项共 13 段，末段止于 FULL-RULES.md 第 572 行。设计署名只覆盖本合同。未指定 213 作者或独审，业务写者为零，首个 G00 尚未取得，结果目录尚未建立。[WO L515–610](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L515-L610) [K211 L103–104](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md#L103-L104)

212 合同与 211 裁定、检查点于 lead `435d601a7cec` 同次发表。212 作者 MYOS2-LEAD-002-CODEX-EXEC-72，原生 `01a28dea-be2f-7470-8a68-8d81fe301f45`，2026-12-19 上海 18:49:04 自取首个 G00。执行提交 `3c125777367a` 的直接父为 `65bdd0f9361d`，六件共 2,520,628 字节。X16 于 19:11:30 作执行 G04，原作者于 19:12:19 另行 G04，19:12:54 停笔。两次回读取回的六件分别可与固定提交原字节比较。两个 Contents 通道对大件 evidence.md 都返回编码 none，索引 5 的各自 raw 正文为 1,132,145 字节。 [212 合同发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865635000) [212 作者正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865933532) [C282 L367–369](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L367-L369) [I212 L89–102](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

212 具名独审 MYOS2-LEAD-002-CODEX-REVIEW-212，原生 `01a28e01-7fa4-7250-822c-ebcd50017cb9`，gpt-6.2-astra / max，UNATTESTED，于上海 19:26:51 签署。X16 已采纳原笔，SHA-256 短 12 为 `9d4655d36cee`。正式结论 RETURN_DOCUMENTATION，有界技术结论 PASS_BOUNDED_SOURCE_MODEL。R210-03、R211-01 已由该席签闭，另有五项文档待独立判定。原作者与该独审 P6 各为 6/6/0。文中 I212 行号属于 386 行原件。发表后从本合同同一实际提交取裁定、检查点与 283，按原件全字节定位嵌入区，再记实际提交及物理偏移。[I212 L28–45](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L155–169](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L169–198](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L200–206](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L358–364](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L386](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

283 设计时为本窗 1/5、X16=11、换代 11/20。212 裁定、检查点和 283 同次发表且 G04 后才计 2/5、X16=12、12/20。213 无五批暂停，由 X16 在回读后另行实派。215 裁定与 216 合同回读后到 5/5、X16=15、15/20，停在派发 216 作者之前。若仍有工作，220、240、260、280 批收尾回读后办理交接，仍每五批停一次，到 300 或全部分析提前完成即停。历史 C12=9、C13=1、X14=22、X15=10。[WO L515–610](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L515-L610)

在 lead `435d601a7cec` 的 218 个既有合同中逐符号查正文，`cdev_add` 命中 251，`kobj_map_init`、`kobj_map`、`kobj_lookup`、`exact_match`、`base_probe` 均无整词命中。251 题追到终端对象、编号及登记实参。早期第 7 批已有控制台登记链的局部消费，第 212 批主体是块设备 inode 环。这里沿同一登记入口继续检查桶内结点的分配、插入和按号返回，保留既有调用点事实。[C251 L242–250](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L242-L250) [C251 L259–269](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L259-L269) [C282 L367–369](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L367-L369) [CH L43–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L43-L51)

## 固定文本、对象和表示

1. 以 time `a039d9803ade` 上的内核内部头为准。夹具采用 x86-64 LP64、32 位 int/unsigned int、64 位 unsigned long。给出 dev_t → __kernel_dev_t → u32 → __u32 → unsigned int 和 count 类型链。每步保留 MKDEV 的实参类型、主次号、十进制/十六进制设备号、无符号运算宽度、区间首尾、主号范围、桶号和下标。内部宏的 MAJOR 在右移后显转 unsigned int。M=MINORMASK。按表达式本身判定加法、减法、比较与传参的类型。[KD L5–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h#L5-L12) [TYP L28–32](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L28-L32) [LL L13–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L13-L19) [ULL L20–27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L27) [TYP L104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L104) [OPT L38–43](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L38-L43) [OPT L57–60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L57-L60)
2. 地图记 D，槽位为 D.probes[j]，j=0…254。区分槽地址、槽中 probe_s 指针、结点本体、其 next 槽、登记 data 所指的 cdev_s、内嵌 kobj_s 和返回的 kobj_s *。初始化所得共同底结点记 B0。每次分配的 probe_s 数组独立，数组第 h 项记 P(登记名,h)，相邻主号对应不同结点，data 可以相同。每个 cdev 对象和下标变量在整个所属夹具中均有效，模拟只用符号地址。[MAP L23–41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L23-L41) [KM L14–22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kobj_map.h#L14-L22) [CD L10–17](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/cdev.h#L10-L17) [CD L25](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/cdev.h#L25) [KO L59–77](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kobject.h#L59-L77)
3. S0 只取 chrdev_init 的这次调用。两次 kzalloc 各返回一个有效对象、给定零初始化，相应空指针字段初始为 NULL。记录调用实参、返回的 D 和 B0、base->dev、range、get、data、next 及所有槽，区分一次共享结点和 255 个索引槽。将 `~0` 作为 int 表达式再赋给 unsigned long，与查找的 `~0UL` 分列。源中分支未走时保留其条件和外部边界。源码定位的 vfs_caches_init→chrdev_init 只用于说明调用点。[MAP L140–160](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L140-L160) [CH L30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L30) [CH L178–189](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L178-L189) [DC L412–424](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L412-L424)
4. TTY 文件中静态 tty_cdev/console_cdev 的对象、名称、操作表及传入的两个单号来自原调用点，夹具截取两次 cdev_add 入口。其余 Wide、Alias、F、G 都是实验表中的正常静态有效对象。给每个对象一个可辨别身份，预置其余字段不变。TTY/console 入口分别已有名字 tty/console、相应 ops，dev=count=0。Wide、Alias 的 dev=count=0。永久有效的 cdev 和独立成功分配是此题的符号前提。打开设备、回调中的真实 I/O、注册表撤销、并行更改、设备节点创建和实际启动次序均在模型之外。[TTY L151](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L151) [TTY L156–170](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L156-L170) [MAJ L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/major.h#L19) [CH L43–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L43-L51)

## 连续的 S 快照、独立查询和对照

每次 S 步先记可变对象原值、调用参数和有类型的返回，再记录变动槽位的完整链和未触动槽集合。未变的共同后缀可引用既存结点 ID。未登记、未求值、未改写、已写同值、NULL 与数字零分别表示。记录每次分配的数量 n、两个循环中 i/p/index 的变化、p 回到数组首、s 所指实际槽、每次比较的短路、先写 p->next 再改 *s 及 map/cdev_add 各自返回。宽度 n 的未触发 255 上限也须从给定区间核出。[MAP L43–56](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L43-L56) [MAP L58–75](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L58-L75) [CH L116–131](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L116-L131)

| 快照 | 从前一状态进入的调用 | 查验点 |
|---|---|---|
| S0 | chrdev_init()。两次分配均成功 | 共用 B0，255 个初始槽和两层返回。 |
| S1 | cdev_add(Wide, MKDEV(4u,M−1u), 5u) | 正常范围跨两个主号，分别追数组单元和同一 data。 |
| S2 | cdev_add(tty_cdev, MKDEV(TTYAUX_MAJOR,0), 1) | 源实参与 count 参数转换，单号与跨主号范围的排序。 |
| S3 | cdev_add(console_cdev, MKDEV(TTYAUX_MAJOR,1), 1) | 等长登记到同一槽，按严格小于的实际结点次序。 |
| S4 | cdev_add(Alias, MKDEV(260u,7u), 2u) | 主号 260 与主号 5 的槽下标相同，按完整设备号辨别归属。 |

所有零初始化的指针采用夹具给定的 NULL 表示。S1–S4 的数组分配均成功。

W 每案独立从表列 S 快照直接调用 `kobj_lookup(D, dev, &out)`。每次重设可写 int out=−7。各次查找仅共享规定快照，不沿用别案下标。核首次槽头选择、结点实次、区间比较两子式是否求值、rank 与 best、通过时 data/get 的读取、写 best 和 out 的时序、回调实参与返回、结果赋值及顶层返回。遇空回调从头重查，分别记录重取的头、仍保留的 best/out、与前趟不同的退出原因。对每次选中报告实际数组项及所属范围，对未写 out 仍保留哨值。[MAP L108–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L138) [CH L100–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L100-L104) [CH L178–184](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L178-L184)

| 案 | 快照 | dev | 查验点 |
|---|---|---|---|
| W01 | S1 | MKDEV(5u,0u) | 跨号后第一次按号取回。 |
| W02 | S2 | MKDEV(5u,0u) | 与 W01 同号、增添单号后的优先范围。 |
| W03 | S3 | MKDEV(5u,1u) | 同槽两个不重叠的单号和嵌入对象。 |
| W04 | S4 | MKDEV(5u,2u) | 宽范围闭区间右端，经过更短结点。 |
| W05 | S4 | MKDEV(260u,8u) | 另一主号的闭区间右端，同桶但对象不同。 |
| W06 | S4 | MKDEV(5u,3u) | 普通空档，底层回调与重入后退出。 |
| W07 | S4 | MKDEV(4u,M−1u) | 宽范围左端，与 W04 的 data 和实际 probe 分别比较。 |
| W08 | S0 | (dev_t)0 | 直接调用查找函数，空初始映射中走完整槽链终止，实查 out。 |

C01、C02 各由 S4 的独立副本直接调用 cdev_add。F/G 起始 dev=MKDEV(9u,7u)、count=7u。C01 取 (F, WHITEOUT_DEV, 1u)。C02 取 (G, MKDEV(8u,3u), 2u)，仅这次 kmalloc 的给定边界返回 NULL。两案各列旧/新 dev、count、分配调用是否到达、位于哪一层的负 int、图槽与原快照的逐项关系。内存分配内部与真实设备请求不展开。各案为普通接口结果的文本推演。[CH L116–131](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L116-L131) [MAP L43–56](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L43-L56) [FS L158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L158) [ENO L18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18) [ENO L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L22)

## 两路有界推演与图的验收

A 从函数体按事件顺序演算，通过对象字段和指针槽重建 S0–S4、W01–W08、C01–C02。B 先由闭区间、跨过的主号、模 255 桶号和按 range 递增且等长新项优先的插入次序，独立恢复每个槽的物理链。再按每案当时的链逐项求值，另算 best/out 和每层返回。必须回到原表达式说明不在区间的短路和未求值右项，不能用逻辑排序跳过真实检查。两路分别保存足以独立复原的 S/W/C 原始事件。按组另计夹具入口、源码内部调用、边界分配调用/返回、内部返回、顶层返回、读写/等值写、条件实测与未测。每个类别定义分母。分配器正文不设虚构事件。[MAP L46–75](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L46-L75) [MAP L112–137](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L112-L137) [CH L100–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L100-L104) [CH L120–130](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L120-L130)

W 条件图有 7 个节点 ENTRY、SCAN、RANGE、BEST、CALL、FOUND、NULL_RETURN，末两者为终点。每一案按下表逐边记录。边拥有的动作按实次分段，特别标内层 probe 函数返回与顶层 kobj_lookup 返回的不同边界。若两个谓词共享一次节点到达，记录两条出边资格。一次实际动作仅归到实际选择的唯一边。

| 边 | 方向 | 本边负责的条件、动作与返回 |
|---|---|---|
| E1 | ENTRY → SCAN | 入口参数、best 的一次初始化、首次按主号取头及赋 p。[MAP L108–116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L116) |
| E2 | SCAN → NULL_RETURN | p==NULL，循环就此结束，直到顶层实际返 NULL。[MAP L116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L116) [MAP L137](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L137) |
| E3 | SCAN → RANGE | p!=NULL，进入当前结点。尚未进行区间判断。[MAP L116–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L116-L121) |
| E4 | RANGE → SCAN | 左端过大或右端过小，保留两子式求值情况。continue 并执行 p=p->next。[MAP L116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L116) [MAP L121–122](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L121-L122) |
| E5 | RANGE → BEST | 两个排除条件均为假，此结点含该号，进入第二个 if。[MAP L121–123](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L121-L123) |
| E6 | BEST → NULL_RETURN | range−1 >= best。break 后在本边完成顶层返 NULL。[MAP L123–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L123-L124) [MAP L137](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L137) |
| E7 | BEST → CALL | rank 可改进，读 data/get、写 best/out，调用实际回调。直到回调实际返回、外层局部 kobj 收到结果为止。[MAP L123–130](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L123-L130) [CH L100–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L100-L104) [CH L178–184](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L178-L184) |
| E8 | CALL → FOUND | kobj 非空，本边完成顶层有类型的指针返回。[MAP L132–133](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L132-L133) |
| E9 | CALL → SCAN | kobj 为空，goto retry，重取头并赋 p。不走本次 for 更新，不重设 best/out。[MAP L114–116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L114-L116) [MAP L132–134](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L132-L134) |

两图分别具有 8×9=72 个具名格，A 用有向邻接和数值坐标，B 从 DOT 的 9 条真实有向边解析 edge_id、端点和每条边的 8 个 W 属性。每格列源访问次数、真实取边次数、各次条件/未测子式、有序事件区间、当前 p 和 next、best/out 前后、回调返回与顶层返回，未达的字段按标明确切含义。对同一次源访问只有一个实际出边。给出逐案、逐边、全图到达/未取/未达、遍历总次数、重复数、两个终点次数、孤点和方向。静态解析两个冻结成品，逐格核同并给出实得分母。每一实际动作在本案事件序中恰归属一次。如 p 从槽头载入，则索引槽、槽中值与 p 本身分列。

E 从两份冻结图分别取 W04/W06/W08 的全部 9 边，各 27 个坐标。还原每格真实物理行、键/属性、该行与规范化字段的短摘要及具体动作。分别说明头、原格及正文的投影规则，在头上明确保留全量字段或列出确切省略字段。冻结 A、B 的 Blob、含行尾字节摘要、物理范围、构图算法分别记录。M/T/D 若使用任何总数或格子，各自指到其真正消费行。按同一登记范围、out 写入、公用底结点、重查保留 best、返回的嵌入对象做两路对照。仅在新案实算之后评定正/零/遍历数。

## 五项开放文档的原件、补正与独立判闭

五项均在 212 具名后审仍开放。每项保存限定 ID、原件/固定版本与原词、旧冻结本来如何记录、213 作者从哪些原行新增实读、补正内容、见证所在的实际消费件、独审条件和实际签署时点。作者只提出补正。I212 已认定的技术结果和已签闭项继续沿用原席与原时间。一个文件的一段原字节可供本件多个字段引用。跨件、跨图、跨时点仍各自指向自己的输入。[I212 L169–198](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L200–206](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

### R211-02　同一消费点的源窗角色

旧五处消费是 A211 L48、B211 L52 的 DC L108–129，A211 L123、B211 L127、E211 L219 的 LT L14。各自的旧 source_ranges 和 consumption_index 分别在 A211 L34/35、B211 L36/37、E211 L35/36，DC/LT 旧窗分类与旧索引字面都须保留。E212 L1112–1116 逐处记录了这五个原点。DC 全定义体是判断 dput 空体的直接字节。LT L14 为直接成员声明，后三笔 E212 正文另用 L13–16 导航，索引与窗却仅列 actual_input。A212 L894、B212 L906 也各自把 IN L85–141、143–170、BD L93–97、292 明列 navigation。[A211 L34–35](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L34-L35) [A211 L48](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L48) [A211 L123](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L123) [B211 L36–37](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L36-L37) [B211 L52](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L52) [B211 L127](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L127) [E211 L35–36](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L35-L36) [E211 L219](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L219) [E212 L1112–1116](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L1112-L1116) [DC L108–129](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L108-L129) [LT L14](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L14) [LT L13–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L13-L16) [A212 L894](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L894) [B212 L906](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L906) [IN L85–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L85-L141) [IN L143–170](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L143-L170) [BD L93–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L93-L97) [BD L292](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L292) [I212 L169–171](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

213 逐消费点给出冻结原格中的原角色、直接依据及理由、导航实用及理由。确实兼用则分别标两种角色。以固定版本、文件、物理起止、字段、消费行与角色为键。相同字节不同用途可共享字节身份，各自保留消费关系。对 212 六件所有声明的导航/兼用（含上述两图的 projection），及 213 六件新登记的导航/兼用逐一回取正文、索引和源窗。三处须能还原同一关系，新稿中每个直接结论接到实际窄行。旧证的 errno 各 6 案、两路原 27 格及 W03/W02 的每路七笔见证保留 I212 已核时点及真路径。W04 的 −12 是夹具回调经上层返回。可以用窄行、键与实读摘要保全，避免把旧样本全量重印。独审从各消费件的实际字节独立枚举包括未列的角色冲突，五原点和本项同类消费全对上才署闭。[A212 L57](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L57) [A212 L66](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L66) [A212 L88](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L88) [B212 L59](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L59) [B212 L68](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L68) [B212 L90](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L90) [E212 L177](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L177) [E212 L226](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L226) [E212 L622–626](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L622-L626) [E212 L1110–1116](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L1110-L1116) [E212 L1117–1170](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L1117-L1170) [D212 L504](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L504) [ENO L18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18) [ENO L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L22) [ENO L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28) [I212 L169–171](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

### R211-03　冻结作者、历史独审和外层发表各有签署依据

D212 L335 的 D211_historical_signature 只打开 D211 L10 的型号。D211 真正的 authored_by 位于 L8、原生 UUID 在 L9，L15–16 给日期与时区。旧字符串和原索引位置仍是历史原值。补正另列 EXEC-71、`01a28dbd-86f2-7950-9888-5d223099585b` 及原有时间精度。I211 最后签署位于原 L356，AD211 外层 X16 定位是 L32–37，采纳语为 L88。还原 D212 L332–340 各层所写与新核原笔的差异。对 D206、D210、D211、D212 作者、I206/I210/I211/I212 独审及对应 AD 的外层分别列规范身份、不同原生任务、型号档位、日期/实有签署时刻、身份字段的确切原行、与正式发表/回读时点的关系。原文只有日期即保留日期，另证时刻明确注明来源。AD212 发表后从实际提交补入外层身份、日期和真实嵌入偏移，设计时只绑定 I212 原笔。[D211 L8–16](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L8-L16) [D212 L332–340](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L332-L340) [I211 L9–19](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L100-L110) [I211 L356](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L447) [AD211 L32–37](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L32-L37) [AD211 L88](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L88) [D206 L7–12](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L7-L12) [D206 L24–25](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L24-L25) [D210 L8–16](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L8-L16) [D212 L7–15](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L7-L15) [I206 L8–16](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L93-L101) [I210 L9–17](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L98-L106) [I212 L8–19](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L386](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [AD206 L30–36](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L30-L36) [AD210 L30–36](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L30-L36) [I212 L173–175](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

R205-01、R205-02 各自保留 D206 开放原行、I206 的“本次签闭”、嵌入 AD206 的对应实字、D210 L184 的 D206_open 和 I206_closed 原键及其实际嵌套值、D211 的“本席签闭”、D212 见证。D210 该层无 decision 键。I206 L318/319 各为 86 字节、1 LF，两行短 SHA-256 分别 8aa5b77c299b、5e783c903696。AD206 的相同行在 L403/404，I206 原签落 AD206 L468。D211 L193/194 分别 fc1013f7ed12、c2cff3ad8f51。两个 R205 各计历史已闭一次。[D206 L624–625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) [I206 L318–319](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [AD206 L403–404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [I206 L383](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L468) [AD206 L468](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L468) [D210 L184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184) [D211 L193–194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L194) [D212 L495–497](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L495-L497) [I212 L173–175](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

独审从原笔和公开嵌入逐字重取，I206/210/211 实际偏移依次是 85/89/91。对应 140 个 I210、144 个 I211、148 个 I212 处置以 qualified_id 对齐原行，不凭同名字段转述。分清作者冻稿、独审原笔和发表人，核时间、原键、缺键与显式 null、字面差异、签署和原件全字节。两项 R205 的回查以及全体随带判决与签署均可按层独立复开，才由新独审签闭 R211-03。[I210 L242–381](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L331-L470) [I211 L196–339](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L287-L430) [I212 L206–353](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L355](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

### R212-01　八案实际返回应由哪条旧边负责

C282 把 find_inode_fast 的链锚终止并返 NULL 交给 E2，把命中并返 inode 交给 E7。旧 A/B 的返回事件有实际源码，归边却落入后续 E10/E9。下表给出 I212 原笔中每案的旧所有者和原格索引。补正按两份图各自的事件流重划连续边界，必须把包括 IN L259/L257 实际返回在内的完整终止/命中段归给 E2/E7。其后 ilookup 的赋值及返回和外层处理仍留在 E10/E9。[C282 L445–454](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L445-L454) [IN L238–244](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L238-L244) [IN L257–259](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L257-L259) [IN L301–319](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L301-L319) [BD L231–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L231-L250) [I212 L179–192](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

| 案 | find 返回事件号 | 应属边原区间 | 冻稿实载边原区间 | A、B 各自的事件原行与两格 |
|---|---:|---|---|---|
| W01 | 23 | E2 [20, 20] | E10 [21, 28] | [A212 L1270](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1270) [A212 L1658](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1658) [A212 L1666](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1666) / [B212 L1282](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1282) [B212 L1689](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1689) [B212 L1761](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1761) |
| W02 | 25 | E7 [23, 24] | E9 [25, 38] | [A212 L1303](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1303) [A212 L1673](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1673) [A212 L1675](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1675) / [B212 L1315](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1315) [B212 L1735](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1735) [B212 L1753](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1753) |
| W03 | 25 | E7 [23, 24] | E9 [25, 38] | [A212 L1344](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1344) [A212 L1683](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1683) [A212 L1685](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1685) / [B212 L1356](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1356) [B212 L1736](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1736) [B212 L1754](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1754) |
| W04 | 32 | E7 [30, 31] | E9 [32, 45] | [A212 L1392](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1392) [A212 L1693](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1693) [A212 L1695](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1695) / [B212 L1404](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1404) [B212 L1737](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1737) [B212 L1755](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1755) |
| W05 | 37 | E2 [34, 34] | E10 [35, 42] | [A212 L1445](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1445) [A212 L1698](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1698) [A212 L1706](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1706) / [B212 L1457](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1457) [B212 L1693](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1693) [B212 L1765](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1765) |
| W06 | 32 | E7 [30, 31] | E9 [32, 45] | [A212 L1485](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1485) [A212 L1713](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1713) [A212 L1715](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1715) / [B212 L1497](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1497) [B212 L1739](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1739) [B212 L1757](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1757) |
| W07 | 44 | E2 [41, 41] | E10 [42, 49] | [A212 L1545](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1545) [A212 L1718](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1718) [A212 L1726](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1726) / [B212 L1557](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1557) [B212 L1695](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1695) [B212 L1767](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1767) |
| W08 | 39 | E7 [37, 38] | E9 [39, 52] | [A212 L1592](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1592) [A212 L1733](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1733) [A212 L1735](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1735) / [B212 L1604](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1604) [B212 L1741](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1741) [B212 L1759](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1759) |

独审须从每一图独立解析全部 8×10 格，再核有向边、实次向量 (8,3,22,17,5,0,5,17,5,3) 及 80/53/27/85（格数/正/零/实遍历）。未求值条件、层次返回与未达/已达未取均保留。A、B 旧 W01/W04/W07 的 30/19/11/32 样本各从头、原格、正文核回。对 D212 的 W04、W07、W08 见证分别重取两图，核其新旧分界与游标。真实 inode_s * 游标 R/Iᵢ、物理成员 NR/Nᵢ、头锚与初始/更新动作分别表示，包括 W01 E1。每个动作在本案实走边恰有一个所有者、无缺漏，分母、各返回及后续消费均核同才署闭。五命中三未中的原有界结论不变。[A212 L1652–1655](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1652-L1655) [A212 L1657–1736](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1657-L1736) [B212 L1664–1666](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1664-L1666) [B212 L1679–1768](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1679-L1768) [E212 L764–796](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L764-L796) [E212 L804–838](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L804-L838) [D212 L505](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L505) [I212 L138–140](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L179–192](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

### R212-02　夹具入口与内部调用统一分栏

C282 的 C01/C02 直接进入 ilookup，内部各调用 find_inode_fast 一次。C03 直接进入 I_BDEV，内部调用 BDEV_I 一次。冻结 A、B 的 C 组各 36 行事件、34 行实到、2 项未测，四个 call 行中混有一次 direct 入口。旧 M L179/183、T L194/198 沿用此口径。保留两图旧 4 和原分类，另做 3 个夹具入口、3 个真正内部调用、3 个内部返回、3 个顶层返回的逐案新列。记录触发位置、实参、返回类型和值，明确 C03 的入口只归入口列。[C282 L399–400](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L399-L400) [C282 L433–439](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L433-L439) [IN L301–319](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L301-L319) [BD L42–50](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L42-L50) [A212 L1607–1652](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1607-L1652) [B212 L1619–1664](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1619-L1664) [M212 L179](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md#L179) [M212 L183](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md#L183) [T212 L194](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L194) [T212 L198](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L198) [I212 L194–196](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

独审从三案各自的原型、夹具调用和原始事件先复算，再对两图、S/W/C 汇总、M/T 及 E/D 各实际消费处重开并对齐。把 34 个实到动作与“事件标签数”“分层调用/返回次数”分列。原统计仍标原时点。新 213 的 S/W/C 采用同一口径，分配边界与源码层也分别列出。只有逐案 3/3/3/3 归属和全部消费处一致才签闭。[I212 L142–148](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L194–196](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

### R212-03　bdev_add 三次写入的先后次序

T212 L149 的字段指代给出与源码相反的首尾。原句及原稿位置保留。T213 的补正正文逐案写出 S3、S5、S7 的三步，勿借前一句字段表代序。对第 i 个设备，先 Aᵢ.bd_dev 由 (dev_t)0 写为 Kᵢ，再 Iᵢ.i_rdev 由 (dev_t)0 写为 Kᵢ，最后 Iᵢ.i_ino 由 (unsigned long)0 写为转换后的 (unsigned long)Kᵢ。三个设备号分别为 (8,0)、(8,1)、(8,16)，对象标为 A0/I0、A1/I1、A2/I2。分配后的零值与后续发布的三次有序字段写逐步分清，其他对象和当前链状态按各时点保留。[T212 L149–165](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L149-L165) [T212 L167–173](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L167-L173) [BD L151–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L151-L157) [BT L49–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L49-L51) [FS L569](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L569) [FS L581](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L581) [TYP L104–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L104-L105) [I212 L198](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

独审逐案依次比对源码 L153–155、两图各三段事件/结果和 E212 Q4 的实际围栏。旧 Q4 为 82 字节、3 LF、3 TAB，短 SHA-256 `5671196eb9e7`。在新技术正文独立读取九个“对象.字段、类型、前值、后值、顺序”，再核原始 A/B及 E 的原始字节、分配与登记两态。九笔与两份旧图和 Q4 全部相符才署闭。[A212 L1028–1039](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1028-L1039) [A212 L1130–1141](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1130-L1141) [A212 L1232–1243](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1232-L1243) [B212 L1040–1051](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1040-L1051) [B212 L1142–1153](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1142-L1153) [B212 L1244–1255](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1244-L1255) [E212 L721–728](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L721-L728)

## 按时点保留台账

闭项/开放文档/技术待证依次记。211 作者 77/3/61，后审 79/4/61。212 作者冻结 79/4/62=145。后审核闭 R210-03、R211-01，续开 R211-02/03，新开 R212-01/02/03，成为 81/5/62=148。D00 的分组状态另列，D00-210 已满足原三项签闭，D00-211 与 D00-212 的未闭条件逐项保留，不额外计数。D213 以 I212 L206–353 全 148 行为起点，保留每个限定 ID 和原类别。原件按版本和窄行/键引用。D212 对 144 个先前 ID 的 L342–485、U212-01 的 L505、仅在 I212 新开的三项分列。将八项早期不齐字段 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 分别保留原层缺键/显式 null/具体值。复查旧技术待证各自的授权、证据、复开与闭合门，原判和原签各保留一次。[I212 L200–206](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L206–353](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [I212 L355](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [D212 L316–318](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L316-L318) [D212 L342–485](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L342-L485) [D212 L487–494](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L487-L494) [D212 L498–505](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L498-L505)

213 只新增 `MyOS2:213:U213-01`，作者冻结预期 81/5/63，共 149，作者签闭 0。该项保持 needs_evidence。新静态见证须分别来自 A/B 自身的跨号两项 P(Wide,h)、W01/W02 同号的归属变化、W04/W07 两端同 data 不同 probe、W05 的同槽不同主号、W06 的底回调与保留 best 的第二趟、W08 原 out 对照。需要 Owner 后续另授同构建、配置和装入实例的对象观察范围，再按本项核实实际表/结点/设备及回调的身份、登记顺序、返回的对象、out 与跨重查的变化。逐项绑定受权真实证据，另席才能判定技术待证。阶段 2 的有界文字结果不满足该门。五项文档各由后来真实独审单签，本设计不预记判闭或通过。[MAP L58–73](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L58-L73) [MAP L114–137](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L114-L137) [CH L100–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L100-L104) [I212 L355](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md)

## 六件正式交付和字节验收

结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/`。只有 X16 实际派单、后继作者本人取得首个 G00 后才进入交付步骤。目录中只新增以下六件，各件的元数据和消费索引都需能从本件成品独立复核。

| 代号 | 文件 | 读者应能从本件取回 |
|---|---|---|
| M | MANIFEST.md | 本批名称及六件清单、读取通道、启动原句、P1–P13、回读/重试状态、实得用量及未证项。按文件来源重算所有出现的 S/W/C、图格和历史总数。 |
| T | kernel-cdev-range-map.md | 按实际表、桶和返回讲清新模型，包含 R212-03 的三组有序改写和旧新分栏。每处使用的统计从所属图或原件取回。 |
| A | facts-and-boundaries.yaml | 结构化 S/W/C 事件和对象快照、第一路有向图、全坐标、逐级计数及只属于本路的输入。可按普通文本取值。 |
| B | kernel-cdev-range-map-paths.dot | 第二路独立区间/插入与游标演算、真实有向边和 W 属性，每步/每案/每组消费的自己的出处。静态读图文本。 |
| D | deferred-findings.yaml | 148 项原判的限定 ID、逐项签署/出处和门，五项补正、自身引用的两路窄见证及唯一新 U213-01。 |
| E | evidence.md | 固定版本和定义、仅本批六条正式引文、P3 三 ref、两图各 27 个真实取样、五项补正的必要原证及索引，区分既有签名和本批新增读取。 |

每件列 task_id、track_id、followup_id、record_type、evidence_class、produced_by、authored_by、原生 task UUID、可见型号/档位、backend_attestation、日期/时区、base_snapshot、inputs_read、status、open_questions。M 写 read_channel 和 read_channel_detail，区分本人亲读、固定 Git 字节、已有 API 快照和真正属于本批本人的 G00/G04。规范、合同与历史裁定均绑定实际提交，各件按实际消费保存版本及哈希、物理行段、窄键、长度/LF 和角色。明细所用的定义、使用、导航与公式原始输入可由该件自身索引重开。表格总数由成品原格独立提取。固定大段同一源窗在一个消费件内只存一份，逐点引用。沿固定出处直接打开历史字节。不要递归复制整份旧头、旧证据或旧文件。[PRO L34–69](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L69) [PRO L67–91](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L91) [CONV L5–9](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/conventions.md#L5-L9)

### 六个拟用的 P2 定义窗与 P3 分支

六条正式标签仅由后继作者放 E，每标签紧跟真实定义体内的连续短围栏，保留 TAB、空行、缩进和最后 LF。新 P2 的位置和字节如下，完整定义与实引从固定对象分开读取。一份定义中的不同约束可有不同实窗和不同断言目标。Q4 核区间与 rank 的两个测试。Q5 核 data/get/best/out 的读写次序。Q6 核回调返值后的顶层成功、重试分流。使用 Q1 解释共同底结点及其初始化，Q2 解释 cdev_add 先写再判保留号，Q3 解释登记插入次序。未来各席独立计算 P6，M/T/A/B/D/E 标签应为 0/0/0/0/0/6，失败保留证据并按协议降级。设计者本次 0/0/0。[PRO L34–54](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L54)

| 窗 | 定义完整范围 | 原引 | 含行尾字节 / LF / TAB | SHA-256 短 12 |
|---|---|---|---:|---|
| Q1 | kobj_map_init [MAP L140–160](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L140-L160) | [MAP L153–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L153-L157) | 110/5/6 | 77f05bd48731 |
| Q2 | cdev_add [CH L116–131](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L116-L131) | [CH L120–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L120-L124) | 78/5/5 | 046aad326c02 |
| Q3 | kobj_map [MAP L43–76](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L43-L76) | [MAP L68–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L68-L72) | 128/5/11 | 8b7eafb5aafb |
| Q4 | kobj_lookup [MAP L108–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L138) | [MAP L121–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L121-L124) | 102/4/10 | 237881528b6c |
| Q5 | kobj_lookup [MAP L108–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L138) | [MAP L125–128](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L125-L128) | 84/4/8 | ca9ff80f66f6 |
| Q6 | kobj_lookup [MAP L108–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L138) | [MAP L132–134](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L132-L134) | 42/3/7 | 3e7f88ea323a |

212 六个原围栏从 E212 各标签 L693、703、713、723、732、743 逐个重切，同固定 BD/IN 的实际原字节相合。只复用旧 Q4 时以实际窄围栏和定义窗定位。其他旧引的原登记和原席计数保持原时点。[E212 L691–751](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L691-L751) [BD L55–58](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L55-L58) [IN L279–282](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L279-L282) [BD L138–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L138-L141) [BD L153–155](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L153-L155) [IN L240–244](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L240-L244) [BD L248–249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L248-L249)

P3 逐一读取完整 ref 与其提交，再验两个文件的全 Blob 与特征行。`refs/remotes/origin/time@a039d9803ade` 与 `refs/remotes/origin/master@265f8a5a04cd` 的 OPT、PAN 两个全 Blob 分别相等。`refs/heads/master@e8e60cd19540` 是历史组，两处全 Blob 均与 time 不同。记录 kernel/fno-pie/fno-pic 对 large/fPIE，smp_processor_id 对 raw_smp_processor_id。固定源内的 CMake 选项与宏文本只支持条件化说明，实际配置、翻译与装入未验证。[OPT L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [DOPT L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) [HOPT L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [PAN L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [DPAN L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) [HPAN L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)

M 的规则矩阵从协议实字出发。P1 扫六件私有路径、40 位连续十六进制和密钥样式。P2 验定义、真实标签和围栏字节。P3 核上列版本。P4 给已求值与范围外的否定条件。P5、P7 逐件追出处，规则矩阵、源清单和实际消费都含 PRO L69。P6 报三数。P8 检查增量恰六件。P9 分项作静态自检，涵盖连续串、定义与标签、路径、物理端点、跨件分母、外部来源、金丝雀、启动/通道、活跃符号/代码件、补丁适用性、阶段边界、降级围栏和强制锚点。P10–P12 各按文档件种、限定分析范围和实际规模记录，P13 按本人绑定、现有订阅与实有用量。完整本地 P9、运行项目程序/脚本、编译、预处理、链接、Graphviz、QEMU、实机、真实 I/O 及安全测试均 NOT_RUN。[PRO L34–65](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L65) [PRO L67–91](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L91) [PRO L92–117](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L92-L117)

M 逐字引用公约启动原句，并另列读通道。[CONV L6](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/conventions.md#L6)

2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

## 发表、回读与停止位置

X16 依 expected head 发表本批裁定、检查点和原体 283。新作者必须等 X16 对三件 G04、实际派单后从本人原处取得首 G00。查四直接 ref、lead/exec 当时父及树、两个原 PR 的 base/head/open、正文/讨论/reviews/inline 到空页、逐个唯一正项/零次负项、写者/锁及目录未建。212 after-exec 的 535/963 是既存时点，后继 G00 按另时点实取。G01–G03 作者冻结六件交回，X16 按实际父、原提交和唯一回执发表。同一作者本人独立 G04，核定正式提交、父、原树不动、恰新增六件、两原 PR 与唯一正式回执后停笔。只在实际独审后签出新的技术和正式结论。阶段 2 有界结论上限 PASS_BOUNDED_SOURCE_MODEL，文档缺口用 RETURN_DOCUMENTATION，符合其余要求而未做完整本地 P9 时正式通过上限 PASS_PENDING_LOCAL。[RET L1–79](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L1-L79) [WO L515–610](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L515-L610)

X16 与原作者两份 G04 各自保存提交/树、活动分支 Contents、固定提交 Contents、API Blob、冻结候选和两 PR 的原始回读，各自核读时间与 ref 漂移。逐件比较 path、size、Blob、字节/LF 与公开短 SHA-256。大件 Contents 出现 encoding=none 或没有可解的正文时，各依其实际原请求的活动 ref 与固定 commit 分别取回 raw 实体，独立保留元数据及 `objects/raw-content-fixed-<索引>.raw`、`objects/raw-content-active-<索引>.raw`，索引从 0 按六件次序。每份回读先验证 raw 的大小、实际 SHA-256 与 Git Blob、固定提交和活动 HEAD，再与单独解出的 API Blob、固定 Git 和冻结原件比字节。两个 raw 取回证据即使内容相同也分件保存。元数据中的 content 为空不能生成替代字节。失败保留该通道状态，依 63 号恢复原操作。[I212 L89–102](reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) [RET L40–56](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L56)

作者、独审、发表人各自完整读 63 号。MANIFEST 或本人正式回执填写 write_retry_log 的 logical_operation、attempt、error_kind、remote_head_before_retry、remote_effect_observed、delay_or_intervening_work、retry_action、final_readback。无故障记 not_needed，区分工具重发现和实际写请求。[RET L1–79](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L1-L79) [RET L73–77](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L73-L77)

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

设计署名　MYOS2-LEAD-002-CODEX-DESIGN-213　01a28e0e-9776-7283-919a-6cbcfec0ba15　gpt-6.2-astra / max　UNATTESTED。主线 MYOS2-A-X16 唯一协调发表。
