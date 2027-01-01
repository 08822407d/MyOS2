---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-HLIST-MEMBERSHIP-214"
batch: 214
packet: 284
record_type: "successor_contract"
evidence_class: "阶段 2 固定源码、普通有效对象、历史冻结原件和独立签署"
produced_by: "gpt-6.2-astra"
authored_by: "MYOS2-LEAD-002-CODEX-DESIGN-214"
design_task_id: "01a28e42-e5e9-79f2-b699-4da7d97afbea"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
coordination_and_publication: "MYOS2-A-X16"
subscription: "existing"
date: "2026-12-19"
date_timezone: "Asia/Shanghai"
base_snapshot: "time @ a039d9803ade（短12）"
source_pin_short12: "a039d9803ade"
exec_parent_short12: "ec37b2660cd3"
previous_lead_short12: "c65c97b5e1a8"
adopted_independent_original_sha256_short12: "ca7d5728b991"
phase: 2
status: "final"
execution_status: "AWAITING_PUBLICATION_READBACK_AND_DISPATCH"
successor_author: "UNASSIGNED"
successor_independent_review: "UNASSIGNED"
first_G00: "NOT_TAKEN"
result_directory_state: "NOT_CREATED"
published_commit: "PENDING_X16"
actual_G04: "PENDING_PUBLICATION"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
design_P6: "0/0/0"
open_questions: ["R211-02 将 M 的 8 处、T 的 29 处 A 案名单行按用途与真正 result/事件/格子区分。","R211-03 在 D/E 四组外层 AD 消费处核相应 L11–12，并分别复开签署、正式提交与回读时点。","R213-01 回到 W08 A L2963/B L2943 的 kobj_s * NULL，核 E2 两格、两份 27 格样本及 D 见证。","R213-02 区分 25 笔分配旧值未指定、70 笔首次赋值和 595 笔可比写，明确等值计数的分母。","R213-03 核 D L1976 两路五案 examined 空数组与各自实际 1/1/4/3/1 笔，明确完整或省略并保留 U213-01 的观察门。","63 项技术待证维持各自绑定的授权、可信同构建实例、范围及证据门。","MyOS2:214:U214-01 为待证门。判闭须另授真实对象观察范围并交独审。"]
inputs_read: ["Git commit 3c125777367a","Git commit 435d601a7cec","Git commit 5e5f8bf45a27","Git commit 65bdd0f9361d","Git commit 70b7e93051d2","Git commit 70ec23a6e021","Git commit c65c97b5e1a8","Git commit f0a53e9be8cc","agent-workspace/conventions.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/lead/MYOS2-LEAD-002/155-user-timer-wheel-placement-contract.md","agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/tasks/00-gpt-task-protocol-v2.md","mykernel/block/bdev.c","mykernel/debug/panic.c","mykernel/drivers/base/map.c","mykernel/drivers/char/char_dev.c","mykernel/fs/vfs/dcache.c","mykernel/fs/vfs/inode.c","mykernel/include/linux/fs/fs.h","mykernel/include/linux/kernel/asm-generic/rwonce.h","mykernel/lib/lib_type_declaration.h","mykernel/lib/list/double_list_types.h","mykernel/lib/list/hash_list.c","mykernel/lib/list/hash_list.h","mykernel/lib/list/hash_list_macro.h","mykernel/lib/list/hash_list_types.h","mykernel/sched/task/pid.c","mykernel/scripts/options_flags.cmake","mykernel/time/timer/timer.c","snapshots/window-206-210/round-206/after-exec/verified.json","snapshots/window-206-210/round-206/after-lead/verified.json","snapshots/window-206-210/round-210/after-exec/verified.json","snapshots/window-206-210/round-210/after-lead/verified.json","snapshots/window-206-210/work-206/author/author-g04.json","snapshots/window-206-210/work-210/author/author-g04.json","snapshots/window-211-215/owner-resume.bound.json","snapshots/window-211-215/round-211/after-exec/verified.json","snapshots/window-211-215/round-211/after-lead/verified.json","snapshots/window-211-215/round-212/after-exec/verified.json","snapshots/window-211-215/round-212/after-lead/verified.json","snapshots/window-211-215/round-213/after-exec/verified.json","snapshots/window-211-215/round-213/author-g00/verified.json","snapshots/window-211-215/work-211/author/author-g04.json","snapshots/window-211-215/work-212/author/author-g04.json","snapshots/window-211-215/work-213/author/author-g04.json","snapshots/window-211-215/work-213/author/author-stop.json"]
required_reading: [{"name":"00-work-order.md","range":[1,610],"sha256_short12":"199d80aca4e3"},{"name":"README.md","range":[1,52],"sha256_short12":"3eacc59b473a"},{"name":"conventions.md","range":[1,63],"sha256_short12":"78cf52c177ed"},{"name":"00-gpt-task-protocol-v2.md","range":[1,117],"sha256_short12":"3a38f239f4a8"},{"name":"18-deferred-findings-and-resume.md","range":[1,108],"sha256_short12":"87611ad53e68"},{"name":"24-chatgpt-specialist-conversation-separation.md","range":[1,41],"sha256_short12":"9fbdaf9a174b"},{"name":"28-review-and-next-batch-same-turn.md","range":[1,45],"sha256_short12":"3c4665950f27"},{"name":"63-github-write-retry-and-readback.md","range":[1,79],"sha256_short12":"a60f26834a71"},{"name":"79-work-package-sizing-and-pro-review.md","range":[1,68],"sha256_short12":"4170527390d2"},{"name":"110-owner-communication-and-delivery-continuity.md","range":[1,58],"sha256_short12":"e2f8e1ad062d"},{"name":"124-model-routing-and-pro-message-budget.md","range":[1,65],"sha256_short12":"256e51a561a5"},{"name":"193-mainline-context-thresholds-and-model-availability.md","range":[1,68],"sha256_short12":"94610f2cbccc"},{"name":"194-owner-continuity-and-copyable-return.md","range":[1,140],"sha256_short12":"b48ecd092860"},{"name":"198-repository-first-compact-relay.md","range":[1,59],"sha256_short12":"078c013e797e"},{"name":"210-mainline-c11-recovery-and-context-thresholds.md","range":[1,67],"sha256_short12":"15df133f06ce"},{"name":"223-mainline-c12-recovery-and-context-thresholds.md","range":[1,122],"sha256_short12":"5663f6a293fe"},{"name":"49-common-guidance-1.1-r10.359-release.md","range":[1,17],"sha256_short12":"747381e11a89"},{"name":"04-pack.md","range":[1,35],"sha256_short12":"d93ef66c34dc"},{"name":"05-distribution.md","range":[1,33],"sha256_short12":"2895ff5b585b"},{"name":"behavior-guidance-entry.md","range":[1,49],"sha256_short12":"b6f90a7ded46"},{"name":"model-registry.md","range":[1,94],"sha256_short12":"d028276fd654"},{"name":"README.md","range":[1,44],"sha256_short12":"6470d9888f7e"},{"name":"receive-mnemosyne-handoff.md","range":[1,86],"sha256_short12":"27c9c8ae49f3"},{"name":"human-approved-spec.md","range":[186,205],"sha256_short12":"6565dda20b88"},{"name":"project-research-display-name-registry-v0.1.md","range":[445,595],"sha256_short12":"44623fc0b5cd"},{"name":"README.md","range":[1,19],"sha256_short12":"2022395d8ee4"},{"name":"README.md","range":[1,94],"sha256_short12":"8a04c2610fe0"},{"name":"FULL-RULES.md","range":[1,572],"sha256_short12":"c875594cc212"}]
source_index_convention: "物理行从 1 起，含原行尾。各行按实际消费记录；单行 Yaml 键在 37 项投影中只定位。I 数字是具名原笔行；已发表 I 的公共实物用 public_line_offset。Git 版本均短12。保留的本机回执显示私有件的相对位置和含行尾摘要。"
source_versions:
  A211: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml","version":"65bdd0f9361d","git_blob_short12":"a1ecb03dc01a","bytes":501130,"LF":226,"sha256_short12":"eb4fa3201939","kind":"git_blob"}
  A212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml","version":"3c125777367a","git_blob_short12":"62368b3a7c6a","bytes":251217,"LF":1736,"sha256_short12":"e22fcbfaadee","kind":"git_blob"}
  A213: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml","version":"ec37b2660cd3","git_blob_short12":"f7b45f750652","bytes":429576,"LF":3072,"sha256_short12":"8af01894f93a","kind":"git_blob"}
  AD206: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md","version":"70b7e93051d2","git_blob_short12":"ae0f02fc76c5","bytes":43306,"LF":468,"sha256_short12":"5e1498cbae0d","kind":"git_blob"}
  AD210: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md","version":"5e5f8bf45a27","git_blob_short12":"ebb1b27b39db","bytes":58267,"LF":498,"sha256_short12":"cc288591642e","kind":"git_blob"}
  AD211: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","version":"435d601a7cec","git_blob_short12":"e4ba0b1ba871","bytes":62364,"LF":447,"sha256_short12":"830506b93c13","kind":"git_blob"}
  AD212: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","version":"c65c97b5e1a8","git_blob_short12":"4a910f0ea337","bytes":69325,"LF":479,"sha256_short12":"39e48f098e2b","kind":"git_blob"}
  B211: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot","version":"65bdd0f9361d","git_blob_short12":"d2f10770a688","bytes":522786,"LF":230,"sha256_short12":"33eaec89777a","kind":"git_blob"}
  B212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot","version":"3c125777367a","git_blob_short12":"3bb4229ab357","bytes":257588,"LF":1769,"sha256_short12":"23899779a0c6","kind":"git_blob"}
  B213: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot","version":"ec37b2660cd3","git_blob_short12":"34d7273b3e78","bytes":441944,"LF":3055,"sha256_short12":"71a1f230624a","kind":"git_blob"}
  BD: {"path":"mykernel/block/bdev.c","version":"a039d9803ade","git_blob_short12":"8f675b9d5573","bytes":9504,"LF":383,"sha256_short12":"3f5fe8bc1c48","kind":"git_blob"}
  C155: {"path":"agent-workspace/lead/MYOS2-LEAD-002/155-user-timer-wheel-placement-contract.md","version":"c65c97b5e1a8","git_blob_short12":"69f38c477e0e","bytes":15312,"LF":109,"sha256_short12":"66832e795d8c","kind":"git_blob"}
  C283: {"path":"agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md","version":"c65c97b5e1a8","git_blob_short12":"59b2fd277dd4","bytes":99265,"LF":479,"sha256_short12":"d4646982e37e","kind":"git_blob"}
  CH: {"path":"mykernel/drivers/char/char_dev.c","version":"a039d9803ade","git_blob_short12":"3458d28ee4ec","bytes":4124,"LF":188,"sha256_short12":"bbe1c9a44034","kind":"git_blob"}
  CONV: {"path":"agent-workspace/conventions.md","version":"c65c97b5e1a8","git_blob_short12":"ca21465d1319","bytes":6041,"LF":63,"sha256_short12":"78cf52c177ed","kind":"git_blob"}
  CP212: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md","version":"c65c97b5e1a8","git_blob_short12":"8ad8b178be34","bytes":11468,"LF":185,"sha256_short12":"5ad0a50fd7d1","kind":"git_blob"}
  D206: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","version":"f0a53e9be8cc","git_blob_short12":"82d096df3a93","bytes":405453,"LF":692,"sha256_short12":"18777c307309","kind":"git_blob"}
  D210: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","version":"70ec23a6e021","git_blob_short12":"e92eca9bbbae","bytes":834185,"LF":187,"sha256_short12":"88d0507a6ab3","kind":"git_blob"}
  D211: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","version":"65bdd0f9361d","git_blob_short12":"d9c39d4bd39f","bytes":919946,"LF":201,"sha256_short12":"7614e8786fd1","kind":"git_blob"}
  D212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","version":"3c125777367a","git_blob_short12":"929aa725b8da","bytes":789007,"LF":505,"sha256_short12":"94b0e5417ead","kind":"git_blob"}
  D213: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","version":"ec37b2660cd3","git_blob_short12":"9353dd80a875","bytes":586728,"LF":1976,"sha256_short12":"f3fd0791c6dc","kind":"git_blob"}
  DC: {"path":"mykernel/fs/vfs/dcache.c","version":"a039d9803ade","git_blob_short12":"eca8e13627fa","bytes":10660,"LF":424,"sha256_short12":"c6d0e71c1642","kind":"git_blob"}
  DOPT: {"path":"mykernel/scripts/options_flags.cmake","version":"265f8a5a04cd","git_blob_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f","kind":"git_blob"}
  DPAN: {"path":"mykernel/debug/panic.c","version":"265f8a5a04cd","git_blob_short12":"2e9d5b195559","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836","kind":"git_blob"}
  E211: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md","version":"65bdd0f9361d","git_blob_short12":"0963d801fa76","bytes":404739,"LF":270,"sha256_short12":"f97421678849","kind":"git_blob"}
  E212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md","version":"3c125777367a","git_blob_short12":"9c7a4bcf45c5","bytes":1132145,"LF":1177,"sha256_short12":"6414c5c740c7","kind":"git_blob"}
  E213: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md","version":"ec37b2660cd3","git_blob_short12":"48bdf9dbfa88","bytes":421820,"LF":1620,"sha256_short12":"f051ae49f179","kind":"git_blob"}
  EC206: {"path":"Git commit f0a53e9be8cc","version":"f0a53e9be8cc","bytes":328,"LF":9,"sha256_short12":"29f61af5a93c","kind":"git_commit","git_object_short12":"f0a53e9be8cc"}
  EC210: {"path":"Git commit 70ec23a6e021","version":"70ec23a6e021","bytes":328,"LF":9,"sha256_short12":"87ada530ff15","kind":"git_commit","git_object_short12":"70ec23a6e021"}
  EC211: {"path":"Git commit 65bdd0f9361d","version":"65bdd0f9361d","bytes":328,"LF":9,"sha256_short12":"ff16d5e29c52","kind":"git_commit","git_object_short12":"65bdd0f9361d"}
  EC212: {"path":"Git commit 3c125777367a","version":"3c125777367a","bytes":328,"LF":9,"sha256_short12":"b26b6d65a672","kind":"git_commit","git_object_short12":"3c125777367a"}
  FS: {"path":"mykernel/include/linux/fs/fs.h","version":"a039d9803ade","git_blob_short12":"fe527991618b","bytes":121597,"LF":3508,"sha256_short12":"a05313d1cfc5","kind":"git_blob"}
  G00213: {"path":"snapshots/window-211-215/round-213/author-g00/verified.json","version":"retained","bytes":4433,"LF":228,"sha256_short12":"ad3caff0f346","kind":"retained_evidence","git_blob_of_bytes_short12":"a9c96b6a2b26"}
  HC: {"path":"mykernel/lib/list/hash_list.c","version":"a039d9803ade","git_blob_short12":"e401959bc5de","bytes":47,"LF":1,"sha256_short12":"4eaa400cd040","kind":"git_blob"}
  HL: {"path":"mykernel/lib/list/hash_list.h","version":"a039d9803ade","git_blob_short12":"91330c9d43a6","bytes":6895,"LF":287,"sha256_short12":"3941aeba1e7b","kind":"git_blob"}
  HM: {"path":"mykernel/lib/list/hash_list_macro.h","version":"a039d9803ade","git_blob_short12":"b11c0e1e6eba","bytes":2653,"LF":79,"sha256_short12":"ade9bd356040","kind":"git_blob"}
  HOPT: {"path":"mykernel/scripts/options_flags.cmake","version":"e8e60cd19540","git_blob_short12":"69f129d529fe","bytes":2546,"LF":78,"sha256_short12":"fb42dce04a4a","kind":"git_blob"}
  HPAN: {"path":"mykernel/debug/panic.c","version":"e8e60cd19540","git_blob_short12":"a66882bf491d","bytes":6476,"LF":213,"sha256_short12":"45f2862ffa29","kind":"git_blob"}
  HT: {"path":"mykernel/lib/list/hash_list_types.h","version":"a039d9803ade","git_blob_short12":"d3fab0640554","bytes":295,"LF":16,"sha256_short12":"ebf03cddd902","kind":"git_blob"}
  I206: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md","version":"70b7e93051d2","bytes":38897,"LF":383,"sha256_short12":"b44527d83335","kind":"embedded_original","public_line_offset":85,"git_blob_of_bytes_short12":"492810a3db6c"}
  I210: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md","version":"5e5f8bf45a27","bytes":53305,"LF":409,"sha256_short12":"9e7c827d35ab","kind":"embedded_original","public_line_offset":89,"git_blob_of_bytes_short12":"df1ea2d5434c"}
  I211: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","version":"435d601a7cec","bytes":57983,"LF":356,"sha256_short12":"71fd23fdcca5","kind":"embedded_original","public_line_offset":91,"git_blob_of_bytes_short12":"17b9d1499a45"}
  I212: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","version":"c65c97b5e1a8","bytes":64990,"LF":386,"sha256_short12":"9d4655d36cee","kind":"embedded_original","public_line_offset":93,"git_blob_of_bytes_short12":"552b030ece57"}
  I213: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md","version":"same-release","bytes":48697,"LF":339,"sha256_short12":"ca7d5728b991","kind":"signed_original","public_line_offset":"derive from identical original after release","git_blob_of_bytes_short12":"e9667dd94074"}
  IN: {"path":"mykernel/fs/vfs/inode.c","version":"a039d9803ade","git_blob_short12":"a8dd59c50412","bytes":9874,"LF":394,"sha256_short12":"02595a62dbee","kind":"git_blob"}
  LC206: {"path":"Git commit 70b7e93051d2","version":"70b7e93051d2","bytes":408,"LF":10,"sha256_short12":"174f35a26aa7","kind":"git_commit","git_object_short12":"70b7e93051d2"}
  LC210: {"path":"Git commit 5e5f8bf45a27","version":"5e5f8bf45a27","bytes":408,"LF":10,"sha256_short12":"e26201a243f7","kind":"git_commit","git_object_short12":"5e5f8bf45a27"}
  LC211: {"path":"Git commit 435d601a7cec","version":"435d601a7cec","bytes":408,"LF":10,"sha256_short12":"f5eabfa2848f","kind":"git_commit","git_object_short12":"435d601a7cec"}
  LC212: {"path":"Git commit c65c97b5e1a8","version":"c65c97b5e1a8","bytes":408,"LF":10,"sha256_short12":"acb165782a6a","kind":"git_commit","git_object_short12":"c65c97b5e1a8"}
  LT: {"path":"mykernel/lib/list/double_list_types.h","version":"a039d9803ade","git_blob_short12":"2ef93df3fe63","bytes":309,"LF":17,"sha256_short12":"d457017a2713","kind":"git_blob"}
  M213: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md","version":"ec37b2660cd3","git_blob_short12":"7afe3afc38c6","bytes":32517,"LF":289,"sha256_short12":"39da041bb154","kind":"git_blob"}
  MAP: {"path":"mykernel/drivers/base/map.c","version":"a039d9803ade","git_blob_short12":"1a5c2c444442","bytes":3192,"LF":159,"sha256_short12":"b4bcd33843ec","kind":"git_blob"}
  OPT: {"path":"mykernel/scripts/options_flags.cmake","version":"a039d9803ade","git_blob_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f","kind":"git_blob"}
  OWNER: {"path":"snapshots/window-211-215/owner-resume.bound.json","version":"retained","bytes":1723,"LF":42,"sha256_short12":"7395856a83dd","kind":"retained_evidence","git_blob_of_bytes_short12":"6451ea063441"}
  PAN: {"path":"mykernel/debug/panic.c","version":"a039d9803ade","git_blob_short12":"2e9d5b195559","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836","kind":"git_blob"}
  PID: {"path":"mykernel/sched/task/pid.c","version":"a039d9803ade","git_blob_short12":"2e6b8a1510d7","bytes":12400,"LF":512,"sha256_short12":"9dc20318c9a4","kind":"git_blob"}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","version":"c65c97b5e1a8","git_blob_short12":"ebb0e304cf48","bytes":10239,"LF":117,"sha256_short12":"3a38f239f4a8","kind":"git_blob"}
  RET: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","version":"c65c97b5e1a8","git_blob_short12":"2dd70d822b3b","bytes":6281,"LF":79,"sha256_short12":"a60f26834a71","kind":"git_blob"}
  RO: {"path":"mykernel/include/linux/kernel/asm-generic/rwonce.h","version":"a039d9803ade","git_blob_short12":"43007188d892","bytes":3099,"LF":91,"sha256_short12":"91796959785e","kind":"git_blob"}
  STOP: {"path":"snapshots/window-211-215/work-213/author/author-stop.json","version":"retained","bytes":5652,"LF":234,"sha256_short12":"72c38a41b2be","kind":"retained_evidence","git_blob_of_bytes_short12":"05837c5510e0"}
  T213: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md","version":"ec37b2660cd3","git_blob_short12":"679f977359fc","bytes":77976,"LF":578,"sha256_short12":"27fb92938f75","kind":"git_blob"}
  TD: {"path":"mykernel/lib/lib_type_declaration.h","version":"a039d9803ade","git_blob_short12":"6b606cc3a7d2","bytes":532,"LF":24,"sha256_short12":"16e6f0a09860","kind":"git_blob"}
  TM: {"path":"mykernel/time/timer/timer.c","version":"a039d9803ade","git_blob_short12":"753350236555","bytes":26134,"LF":872,"sha256_short12":"46b6a78ddb56","kind":"git_blob"}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","version":"c65c97b5e1a8","git_blob_short12":"ddc6117ded77","bytes":90690,"LF":610,"sha256_short12":"199d80aca4e3","kind":"git_blob"}
  X206: {"path":"snapshots/window-206-210/round-206/after-exec/verified.json","version":"retained","bytes":3823,"LF":202,"sha256_short12":"b939c3c82983","kind":"retained_evidence","git_blob_of_bytes_short12":"45b287e0f0ee"}
  X210: {"path":"snapshots/window-206-210/round-210/after-exec/verified.json","version":"retained","bytes":4015,"LF":214,"sha256_short12":"8f99fc0f6863","kind":"retained_evidence","git_blob_of_bytes_short12":"58c86629922c"}
  X211: {"path":"snapshots/window-211-215/round-211/after-exec/verified.json","version":"retained","bytes":4063,"LF":217,"sha256_short12":"c8ccf6e73b83","kind":"retained_evidence","git_blob_of_bytes_short12":"de85c6e43e08"}
  X212: {"path":"snapshots/window-211-215/round-212/after-exec/verified.json","version":"retained","bytes":4111,"LF":220,"sha256_short12":"564a8a59fdae","kind":"retained_evidence","git_blob_of_bytes_short12":"066ca255aa21"}
  X213: {"path":"snapshots/window-211-215/round-213/after-exec/verified.json","version":"retained","bytes":4160,"LF":223,"sha256_short12":"e1fd29685e4c","kind":"retained_evidence","git_blob_of_bytes_short12":"8fa40dc810e9"}
  Y206: {"path":"snapshots/window-206-210/work-206/author/author-g04.json","version":"retained","bytes":3823,"LF":124,"sha256_short12":"440555303642","kind":"retained_evidence","git_blob_of_bytes_short12":"60512d710603"}
  Y210: {"path":"snapshots/window-206-210/work-210/author/author-g04.json","version":"retained","bytes":3845,"LF":124,"sha256_short12":"add6dab4945a","kind":"retained_evidence","git_blob_of_bytes_short12":"076d19086562"}
  Y211: {"path":"snapshots/window-211-215/work-211/author/author-g04.json","version":"retained","bytes":3871,"LF":124,"sha256_short12":"8a3c41dbc7ab","kind":"retained_evidence","git_blob_of_bytes_short12":"a7ff7f9933ed"}
  Y212: {"path":"snapshots/window-211-215/work-212/author/author-g04.json","version":"retained","bytes":3903,"LF":124,"sha256_short12":"89419004dd01","kind":"retained_evidence","git_blob_of_bytes_short12":"aa47b8f7c62f"}
  Y213: {"path":"snapshots/window-211-215/work-213/author/author-g04.json","version":"retained","bytes":3804,"LF":124,"sha256_short12":"aa3e88a9c963","kind":"retained_evidence","git_blob_of_bytes_short12":"705b95fe3a76"}
  Z206: {"path":"snapshots/window-206-210/round-206/after-lead/verified.json","version":"retained","bytes":3855,"LF":204,"sha256_short12":"b9d6168070cb","kind":"retained_evidence","git_blob_of_bytes_short12":"82d4972521ba"}
  Z210: {"path":"snapshots/window-206-210/round-210/after-lead/verified.json","version":"retained","bytes":4047,"LF":216,"sha256_short12":"56a9b07ed31b","kind":"retained_evidence","git_blob_of_bytes_short12":"445cc32c9d55"}
  Z211: {"path":"snapshots/window-211-215/round-211/after-lead/verified.json","version":"retained","bytes":4095,"LF":219,"sha256_short12":"8f0afa8cef95","kind":"retained_evidence","git_blob_of_bytes_short12":"d53a8e3ed9c8"}
  Z212: {"path":"snapshots/window-211-215/round-212/after-lead/verified.json","version":"retained","bytes":4144,"LF":222,"sha256_short12":"f2c7f3001060","kind":"retained_evidence","git_blob_of_bytes_short12":"d3acb28def13"}
source_ranges:
  "A211:123": {"bytes":1102,"LF":1,"sha256_short12":"3e9d0046ed33","roles":["actual_input"]}
  "A211:34": {"bytes":22604,"LF":1,"sha256_short12":"8bfeb607d161","roles":["actual_input"]}
  "A211:35": {"bytes":56157,"LF":1,"sha256_short12":"2fd63267ae74","roles":["actual_input"]}
  "A211:48": {"bytes":90,"LF":1,"sha256_short12":"3a316bc703c1","roles":["actual_input"]}
  "A212:57": {"bytes":3481,"LF":1,"sha256_short12":"45dd14ce2aca","roles":["actual_input"]}
  "A212:66": {"bytes":3840,"LF":1,"sha256_short12":"e05068582306","roles":["actual_input"]}
  "A212:88": {"bytes":270,"LF":1,"sha256_short12":"5ab76c93f90e","roles":["actual_input"]}
  "A212:894": {"bytes":890,"LF":1,"sha256_short12":"561d4d38efaf","roles":["actual_input"]}
  "A213:1-3072": {"bytes":429576,"LF":3072,"sha256_short12":"8af01894f93a","roles":["actual_input"]}
  "A213:1608": {"bytes":376,"LF":1,"sha256_short12":"5d50c076bd90","roles":["actual_input"]}
  "A213:1611": {"bytes":6,"LF":1,"sha256_short12":"4d472d3ce264","roles":["navigation"]}
  "A213:1612": {"bytes":357,"LF":1,"sha256_short12":"aec325924ad8","roles":["actual_input"]}
  "A213:1614-2398": {"bytes":99113,"LF":785,"sha256_short12":"d85646808f9b","roles":["actual_input"]}
  "A213:1616": {"bytes":115,"LF":1,"sha256_short12":"7d48d95eee92","roles":["actual_input"]}
  "A213:1617": {"bytes":111,"LF":1,"sha256_short12":"4a0769279cbb","roles":["actual_input"]}
  "A213:1619": {"bytes":110,"LF":1,"sha256_short12":"956f977bfe83","roles":["actual_input"]}
  "A213:1620": {"bytes":112,"LF":1,"sha256_short12":"56fd4ab2f52b","roles":["actual_input"]}
  "A213:2396": {"bytes":113,"LF":1,"sha256_short12":"5cf3fba6dc0c","roles":["actual_input"]}
  "A213:2398": {"bytes":103,"LF":1,"sha256_short12":"690fd676eb2c","roles":["actual_input"]}
  "A213:2399": {"bytes":6,"LF":1,"sha256_short12":"9b46f50c1a6f","roles":["navigation"]}
  "A213:2400": {"bytes":4309,"LF":1,"sha256_short12":"038fcf391fce","roles":["actual_input"]}
  "A213:2402-2462": {"bytes":9066,"LF":61,"sha256_short12":"f3f053a39c2a","roles":["actual_input"]}
  "A213:2412": {"bytes":125,"LF":1,"sha256_short12":"f77e9bbf98fc","roles":["actual_input"]}
  "A213:2413": {"bytes":111,"LF":1,"sha256_short12":"ef8dc804716a","roles":["actual_input"]}
  "A213:2418": {"bytes":185,"LF":1,"sha256_short12":"36a18ee66b09","roles":["actual_input"]}
  "A213:2441": {"bytes":172,"LF":1,"sha256_short12":"79e301e224ef","roles":["actual_input"]}
  "A213:2442": {"bytes":160,"LF":1,"sha256_short12":"406a08caf211","roles":["actual_input"]}
  "A213:2453": {"bytes":172,"LF":1,"sha256_short12":"ca3fa91422d0","roles":["actual_input"]}
  "A213:2454": {"bytes":160,"LF":1,"sha256_short12":"63ea303fc754","roles":["actual_input"]}
  "A213:2459": {"bytes":95,"LF":1,"sha256_short12":"de288378ca0d","roles":["actual_input"]}
  "A213:2462": {"bytes":93,"LF":1,"sha256_short12":"11013b2f2072","roles":["actual_input"]}
  "A213:2463": {"bytes":6,"LF":1,"sha256_short12":"6fd9bb3bf162","roles":["navigation"]}
  "A213:2464": {"bytes":4214,"LF":1,"sha256_short12":"57d95be893d2","roles":["actual_input"]}
  "A213:2466-2507": {"bytes":6535,"LF":42,"sha256_short12":"007089cb5a14","roles":["actual_input"]}
  "A213:2508": {"bytes":6,"LF":1,"sha256_short12":"4f7822568ba0","roles":["navigation"]}
  "A213:2509": {"bytes":5162,"LF":1,"sha256_short12":"98badcb0b664","roles":["actual_input"]}
  "A213:2511-2552": {"bytes":6659,"LF":42,"sha256_short12":"c4f16c2a8df3","roles":["actual_input"]}
  "A213:2521-2522": {"bytes":244,"LF":2,"sha256_short12":"8b6b61bec4e1","roles":["actual_input"]}
  "A213:2525-2544": {"bytes":2894,"LF":20,"sha256_short12":"3683e3465566","roles":["actual_input"]}
  "A213:2553": {"bytes":6,"LF":1,"sha256_short12":"d511abcfecf7","roles":["navigation"]}
  "A213:2554": {"bytes":6048,"LF":1,"sha256_short12":"415ad25e4261","roles":["actual_input"]}
  "A213:2556-2607": {"bytes":7767,"LF":52,"sha256_short12":"a382f551c430","roles":["actual_input"]}
  "A213:2566-2567": {"bytes":237,"LF":2,"sha256_short12":"4b808425a735","roles":["actual_input"]}
  "A213:2570-2599": {"bytes":4120,"LF":30,"sha256_short12":"95c6a6065864","roles":["actual_input"]}
  "A213:2608": {"bytes":7,"LF":1,"sha256_short12":"42f6730b0019","roles":["navigation"]}
  "A213:2609": {"bytes":1114,"LF":1,"sha256_short12":"a9f154ced0b5","roles":["actual_input"]}
  "A213:2611-2640": {"bytes":4287,"LF":30,"sha256_short12":"05e84bea7ffb","roles":["actual_input"]}
  "A213:2641": {"bytes":7,"LF":1,"sha256_short12":"c98fcb36d06c","roles":["navigation"]}
  "A213:2642": {"bytes":1434,"LF":1,"sha256_short12":"390011a3c863","roles":["actual_input"]}
  "A213:2644-2673": {"bytes":4363,"LF":30,"sha256_short12":"d9746591d5b8","roles":["actual_input"]}
  "A213:2674": {"bytes":7,"LF":1,"sha256_short12":"74825ec671a1","roles":["navigation"]}
  "A213:2675": {"bytes":1770,"LF":1,"sha256_short12":"c98a0d090bbc","roles":["actual_input"]}
  "A213:2677-2706": {"bytes":4439,"LF":30,"sha256_short12":"ec48740c1771","roles":["actual_input"]}
  "A213:2707": {"bytes":7,"LF":1,"sha256_short12":"fa3e7546ef75","roles":["navigation"]}
  "A213:2708": {"bytes":2290,"LF":1,"sha256_short12":"8bf4cb1c6c6d","roles":["actual_input"]}
  "A213:2710-2761": {"bytes":7201,"LF":52,"sha256_short12":"230924824437","roles":["actual_input"]}
  "A213:2762": {"bytes":7,"LF":1,"sha256_short12":"a214e6867d12","roles":["navigation"]}
  "A213:2763": {"bytes":2213,"LF":1,"sha256_short12":"b0b535ff92df","roles":["actual_input"]}
  "A213:2765-2810": {"bytes":6522,"LF":46,"sha256_short12":"b23b9ee21a99","roles":["actual_input"]}
  "A213:2811": {"bytes":7,"LF":1,"sha256_short12":"c5b84072c425","roles":["navigation"]}
  "A213:2812": {"bytes":2852,"LF":1,"sha256_short12":"90757599edb9","roles":["actual_input"]}
  "A213:2814-2913": {"bytes":13564,"LF":100,"sha256_short12":"f9d9d8b0282f","roles":["actual_input"]}
  "A213:2836-2841": {"bytes":744,"LF":6,"sha256_short12":"d114811b2313","roles":["actual_input"]}
  "A213:2856-2875": {"bytes":2811,"LF":20,"sha256_short12":"c61aa824900c","roles":["actual_input"]}
  "A213:2891-2896": {"bytes":744,"LF":6,"sha256_short12":"16b74c9bad39","roles":["actual_input"]}
  "A213:2905-2913": {"bytes":1190,"LF":9,"sha256_short12":"b7e94e650144","roles":["actual_input"]}
  "A213:2914": {"bytes":7,"LF":1,"sha256_short12":"3a349fd4cc1e","roles":["navigation"]}
  "A213:2915": {"bytes":1120,"LF":1,"sha256_short12":"a7087d60d401","roles":["actual_input"]}
  "A213:2917-2946": {"bytes":4311,"LF":30,"sha256_short12":"6463f8825b51","roles":["actual_input"]}
  "A213:2947": {"bytes":7,"LF":1,"sha256_short12":"7fba46ff65fe","roles":["navigation"]}
  "A213:2948": {"bytes":686,"LF":1,"sha256_short12":"a750102909ab","roles":["actual_input"]}
  "A213:2950-2963": {"bytes":1859,"LF":14,"sha256_short12":"bb839ce0d1b6","roles":["actual_input"]}
  "A213:2956-2963": {"bytes":892,"LF":8,"sha256_short12":"1f5860524999","roles":["actual_input"]}
  "A213:2962-2963": {"bytes":215,"LF":2,"sha256_short12":"ec9483c71d06","roles":["actual_input"]}
  "A213:2964": {"bytes":7,"LF":1,"sha256_short12":"b667bea976c0","roles":["navigation"]}
  "A213:2965": {"bytes":676,"LF":1,"sha256_short12":"354be52a826d","roles":["actual_input"]}
  "A213:2967-2973": {"bytes":1254,"LF":7,"sha256_short12":"0bca99976169","roles":["actual_input"]}
  "A213:2969-2973": {"bytes":580,"LF":5,"sha256_short12":"8f3cc89da0c7","roles":["actual_input"]}
  "A213:2974": {"bytes":7,"LF":1,"sha256_short12":"4e0a3be3f049","roles":["navigation"]}
  "A213:2975": {"bytes":892,"LF":1,"sha256_short12":"b487bbc360e3","roles":["actual_input"]}
  "A213:2977-2995": {"bytes":3177,"LF":19,"sha256_short12":"c373b5921da3","roles":["actual_input"]}
  "A213:2979-2981": {"bytes":391,"LF":3,"sha256_short12":"c4b5471e134b","roles":["actual_input"]}
  "A213:2987-2995": {"bytes":1039,"LF":9,"sha256_short12":"d33bd60dc2d9","roles":["actual_input"]}
  "A213:2996": {"bytes":1234,"LF":1,"sha256_short12":"bbc4e3765031","roles":["actual_input"]}
  "A213:2996-2997": {"bytes":4239,"LF":2,"sha256_short12":"4d0e24db8468","roles":["actual_input"]}
  "A213:2997-2999": {"bytes":3294,"LF":3,"sha256_short12":"fd1bce857593","roles":["actual_input"]}
  "A213:3001-3009": {"bytes":5286,"LF":9,"sha256_short12":"dc79e1fcb516","roles":["actual_input"]}
  "A213:3001-3072": {"bytes":65963,"LF":72,"sha256_short12":"cb13c4ce2121","roles":["actual_input"]}
  "A213:3010-3018": {"bytes":5473,"LF":9,"sha256_short12":"9372a9a3c55b","roles":["actual_input"]}
  "A213:3019-3027": {"bytes":5621,"LF":9,"sha256_short12":"3432c7546da9","roles":["actual_input"]}
  "A213:3028-3036": {"bytes":10214,"LF":9,"sha256_short12":"824916f80ead","roles":["actual_input"]}
  "A213:3037-3045": {"bytes":8710,"LF":9,"sha256_short12":"3946b234660b","roles":["actual_input"]}
  "A213:3046-3054": {"bytes":20821,"LF":9,"sha256_short12":"01a8123f546b","roles":["actual_input"]}
  "A213:3051": {"bytes":1076,"LF":1,"sha256_short12":"9ff681ce1a78","roles":["actual_input"]}
  "A213:3052": {"bytes":1083,"LF":1,"sha256_short12":"1bf809ee3433","roles":["actual_input"]}
  "A213:3054": {"bytes":661,"LF":1,"sha256_short12":"7813773c20bf","roles":["actual_input"]}
  "A213:3055-3063": {"bytes":5286,"LF":9,"sha256_short12":"43b0d6fe0c4a","roles":["actual_input"]}
  "A213:3064-3072": {"bytes":4552,"LF":9,"sha256_short12":"ebc50f7080fb","roles":["actual_input"]}
  "A213:3065": {"bytes":945,"LF":1,"sha256_short12":"79165422a10d","roles":["actual_input"]}
  "AD206:11": {"bytes":19,"LF":1,"sha256_short12":"ec53714c77fb","roles":["actual_input"]}
  "AD206:11-12": {"bytes":48,"LF":2,"sha256_short12":"04656dda081f","roles":["actual_input"]}
  "AD206:12": {"bytes":29,"LF":1,"sha256_short12":"e23cc2e8aef3","roles":["actual_input"]}
  "AD206:30-35": {"bytes":185,"LF":6,"sha256_short12":"f29c22a453b0","roles":["actual_input"]}
  "AD206:403-404": {"bytes":172,"LF":2,"sha256_short12":"6b6f5ae54faf","roles":["actual_input"]}
  "AD206:468": {"bytes":138,"LF":1,"sha256_short12":"cdce4f46a580","roles":["actual_input"]}
  "AD206:82": {"bytes":218,"LF":1,"sha256_short12":"f86b5530f846","roles":["actual_input"]}
  "AD210:11": {"bytes":19,"LF":1,"sha256_short12":"ec53714c77fb","roles":["actual_input"]}
  "AD210:11-12": {"bytes":48,"LF":2,"sha256_short12":"04656dda081f","roles":["actual_input"]}
  "AD210:12": {"bytes":29,"LF":1,"sha256_short12":"e23cc2e8aef3","roles":["actual_input"]}
  "AD210:31-36": {"bytes":185,"LF":6,"sha256_short12":"f29c22a453b0","roles":["actual_input"]}
  "AD210:498": {"bytes":183,"LF":1,"sha256_short12":"867296ee2a8b","roles":["actual_input"]}
  "AD210:86": {"bytes":223,"LF":1,"sha256_short12":"1cd54eb70ff1","roles":["actual_input"]}
  "AD211:11": {"bytes":19,"LF":1,"sha256_short12":"ec53714c77fb","roles":["actual_input"]}
  "AD211:11-12": {"bytes":48,"LF":2,"sha256_short12":"04656dda081f","roles":["actual_input"]}
  "AD211:12": {"bytes":29,"LF":1,"sha256_short12":"e23cc2e8aef3","roles":["actual_input"]}
  "AD211:32-37": {"bytes":185,"LF":6,"sha256_short12":"f29c22a453b0","roles":["actual_input"]}
  "AD211:447": {"bytes":149,"LF":1,"sha256_short12":"60e6073c842a","roles":["actual_input"]}
  "AD211:88": {"bytes":226,"LF":1,"sha256_short12":"b7ac343a17c2","roles":["actual_input"]}
  "AD212:11": {"bytes":19,"LF":1,"sha256_short12":"ec53714c77fb","roles":["actual_input"]}
  "AD212:11-12": {"bytes":48,"LF":2,"sha256_short12":"04656dda081f","roles":["actual_input"]}
  "AD212:12": {"bytes":29,"LF":1,"sha256_short12":"e23cc2e8aef3","roles":["actual_input"]}
  "AD212:33-38": {"bytes":185,"LF":6,"sha256_short12":"f29c22a453b0","roles":["actual_input"]}
  "AD212:479": {"bytes":149,"LF":1,"sha256_short12":"f88535bcf92d","roles":["actual_input"]}
  "AD212:8-14": {"bytes":270,"LF":7,"sha256_short12":"7eff99af76be","roles":["actual_input"]}
  "AD212:90": {"bytes":215,"LF":1,"sha256_short12":"9e9421a8217d","roles":["actual_input"]}
  "B211:127": {"bytes":1101,"LF":1,"sha256_short12":"bb9f695a01e1","roles":["actual_input"]}
  "B211:36": {"bytes":22600,"LF":1,"sha256_short12":"e35cd29d3233","roles":["actual_input"]}
  "B211:37": {"bytes":56157,"LF":1,"sha256_short12":"6b1e577d0802","roles":["actual_input"]}
  "B211:52": {"bytes":93,"LF":1,"sha256_short12":"76790e7ab854","roles":["actual_input"]}
  "B212:59": {"bytes":3481,"LF":1,"sha256_short12":"45dd14ce2aca","roles":["actual_input"]}
  "B212:68": {"bytes":3840,"LF":1,"sha256_short12":"e05068582306","roles":["actual_input"]}
  "B212:90": {"bytes":270,"LF":1,"sha256_short12":"71da8bd7cc9a","roles":["actual_input"]}
  "B212:906": {"bytes":890,"LF":1,"sha256_short12":"561d4d38efaf","roles":["actual_input"]}
  "B213:1-3055": {"bytes":441944,"LF":3055,"sha256_short12":"71a1f230624a","roles":["actual_input"]}
  "B213:1607": {"bytes":378,"LF":1,"sha256_short12":"8a53de19652c","roles":["actual_input"]}
  "B213:1617": {"bytes":358,"LF":1,"sha256_short12":"7607dfa9c984","roles":["actual_input"]}
  "B213:1618-2402": {"bytes":103823,"LF":785,"sha256_short12":"90f9146dfcbe","roles":["actual_input"]}
  "B213:1620": {"bytes":121,"LF":1,"sha256_short12":"24ceebbf32b8","roles":["actual_input"]}
  "B213:1621": {"bytes":117,"LF":1,"sha256_short12":"9b2316766acc","roles":["actual_input"]}
  "B213:1623": {"bytes":116,"LF":1,"sha256_short12":"18fee5a41345","roles":["actual_input"]}
  "B213:1624": {"bytes":118,"LF":1,"sha256_short12":"5a455d495202","roles":["actual_input"]}
  "B213:2400": {"bytes":119,"LF":1,"sha256_short12":"f7a223bb590c","roles":["actual_input"]}
  "B213:2402": {"bytes":109,"LF":1,"sha256_short12":"c1b774170aee","roles":["actual_input"]}
  "B213:2403": {"bytes":4310,"LF":1,"sha256_short12":"0a55c7861e37","roles":["actual_input"]}
  "B213:2404-2464": {"bytes":9432,"LF":61,"sha256_short12":"106876c5c363","roles":["actual_input"]}
  "B213:2414": {"bytes":131,"LF":1,"sha256_short12":"b8a724ce68f7","roles":["actual_input"]}
  "B213:2415": {"bytes":117,"LF":1,"sha256_short12":"e81f7e13f8e8","roles":["actual_input"]}
  "B213:2420": {"bytes":191,"LF":1,"sha256_short12":"b9c1fd92f8eb","roles":["actual_input"]}
  "B213:2443": {"bytes":178,"LF":1,"sha256_short12":"c9228b657af2","roles":["actual_input"]}
  "B213:2444": {"bytes":166,"LF":1,"sha256_short12":"0947104f5095","roles":["actual_input"]}
  "B213:2455": {"bytes":178,"LF":1,"sha256_short12":"de66f84e5ddb","roles":["actual_input"]}
  "B213:2456": {"bytes":166,"LF":1,"sha256_short12":"d9d8ecb7c248","roles":["actual_input"]}
  "B213:2461": {"bytes":101,"LF":1,"sha256_short12":"87399c9f0835","roles":["actual_input"]}
  "B213:2464": {"bytes":99,"LF":1,"sha256_short12":"091d46a8ee2b","roles":["actual_input"]}
  "B213:2465": {"bytes":4215,"LF":1,"sha256_short12":"f2f2883b93dd","roles":["actual_input"]}
  "B213:2466-2507": {"bytes":6787,"LF":42,"sha256_short12":"2fbea6d43769","roles":["actual_input"]}
  "B213:2508": {"bytes":5163,"LF":1,"sha256_short12":"ca292aad4c34","roles":["actual_input"]}
  "B213:2509-2550": {"bytes":6911,"LF":42,"sha256_short12":"4476d777b5ba","roles":["actual_input"]}
  "B213:2519-2520": {"bytes":256,"LF":2,"sha256_short12":"37c6f87e4212","roles":["actual_input"]}
  "B213:2523-2542": {"bytes":3014,"LF":20,"sha256_short12":"ab5814bc3788","roles":["actual_input"]}
  "B213:2551": {"bytes":6049,"LF":1,"sha256_short12":"344a42ebfdce","roles":["actual_input"]}
  "B213:2552-2603": {"bytes":8079,"LF":52,"sha256_short12":"5ea293964b99","roles":["actual_input"]}
  "B213:2562-2563": {"bytes":249,"LF":2,"sha256_short12":"e5c3ed1cbc5f","roles":["actual_input"]}
  "B213:2566-2595": {"bytes":4300,"LF":30,"sha256_short12":"e7fc81ab044c","roles":["actual_input"]}
  "B213:2604": {"bytes":1116,"LF":1,"sha256_short12":"6cf6a0a9b0cc","roles":["actual_input"]}
  "B213:2605-2634": {"bytes":4497,"LF":30,"sha256_short12":"dc803c30f314","roles":["actual_input"]}
  "B213:2635": {"bytes":1436,"LF":1,"sha256_short12":"6032eb31120d","roles":["actual_input"]}
  "B213:2636-2665": {"bytes":4573,"LF":30,"sha256_short12":"b783391794fb","roles":["actual_input"]}
  "B213:2666": {"bytes":1772,"LF":1,"sha256_short12":"9e878edfb957","roles":["actual_input"]}
  "B213:2667-2696": {"bytes":4649,"LF":30,"sha256_short12":"f1c47f9b6628","roles":["actual_input"]}
  "B213:2697": {"bytes":2292,"LF":1,"sha256_short12":"be68276fdc19","roles":["actual_input"]}
  "B213:2698-2749": {"bytes":7565,"LF":52,"sha256_short12":"d51047881d3c","roles":["actual_input"]}
  "B213:2750": {"bytes":2215,"LF":1,"sha256_short12":"b3d5c0538552","roles":["actual_input"]}
  "B213:2751-2796": {"bytes":6844,"LF":46,"sha256_short12":"1e731c2ef0b7","roles":["actual_input"]}
  "B213:2797": {"bytes":2854,"LF":1,"sha256_short12":"9728bb54a619","roles":["actual_input"]}
  "B213:2798-2897": {"bytes":14264,"LF":100,"sha256_short12":"6a17a4b0eb80","roles":["actual_input"]}
  "B213:2820-2825": {"bytes":786,"LF":6,"sha256_short12":"2615031b7813","roles":["actual_input"]}
  "B213:2840-2859": {"bytes":2951,"LF":20,"sha256_short12":"8f8b5f64c35d","roles":["actual_input"]}
  "B213:2875-2880": {"bytes":786,"LF":6,"sha256_short12":"d17e894d30ec","roles":["actual_input"]}
  "B213:2889-2897": {"bytes":1253,"LF":9,"sha256_short12":"2f95e807c5ce","roles":["actual_input"]}
  "B213:2898": {"bytes":1122,"LF":1,"sha256_short12":"062d3bae8995","roles":["actual_input"]}
  "B213:2899-2928": {"bytes":4521,"LF":30,"sha256_short12":"8b32839d2daf","roles":["actual_input"]}
  "B213:2929": {"bytes":688,"LF":1,"sha256_short12":"b28dba27d9d3","roles":["actual_input"]}
  "B213:2930-2943": {"bytes":1957,"LF":14,"sha256_short12":"8e1dc2194210","roles":["actual_input"]}
  "B213:2936-2943": {"bytes":948,"LF":8,"sha256_short12":"e133b4fba5a8","roles":["actual_input"]}
  "B213:2942-2943": {"bytes":229,"LF":2,"sha256_short12":"0659fbb0017a","roles":["actual_input"]}
  "B213:2944": {"bytes":678,"LF":1,"sha256_short12":"b24f40d55240","roles":["actual_input"]}
  "B213:2945-2951": {"bytes":1303,"LF":7,"sha256_short12":"40533c29a634","roles":["actual_input"]}
  "B213:2947-2951": {"bytes":615,"LF":5,"sha256_short12":"48a334c5e186","roles":["actual_input"]}
  "B213:2952": {"bytes":894,"LF":1,"sha256_short12":"b1510d509796","roles":["actual_input"]}
  "B213:2953-2971": {"bytes":3310,"LF":19,"sha256_short12":"04d72d2daddd","roles":["actual_input"]}
  "B213:2955-2957": {"bytes":412,"LF":3,"sha256_short12":"19d785474e61","roles":["actual_input"]}
  "B213:2963-2971": {"bytes":1102,"LF":9,"sha256_short12":"1c22981277be","roles":["actual_input"]}
  "B213:2972": {"bytes":1238,"LF":1,"sha256_short12":"55237f567c4b","roles":["actual_input"]}
  "B213:2972-2973": {"bytes":4247,"LF":2,"sha256_short12":"564d10777f71","roles":["actual_input"]}
  "B213:2973-3054": {"bytes":80046,"LF":82,"sha256_short12":"91c566e305a8","roles":["actual_input"]}
  "B213:2975": {"bytes":716,"LF":1,"sha256_short12":"dfbccec4a88a","roles":["actual_input"]}
  "B213:2976": {"bytes":731,"LF":1,"sha256_short12":"8ccfae9e70a4","roles":["actual_input"]}
  "B213:2977": {"bytes":743,"LF":1,"sha256_short12":"2ececd07ba2e","roles":["actual_input"]}
  "B213:2978": {"bytes":743,"LF":1,"sha256_short12":"a3e946d91a7c","roles":["actual_input"]}
  "B213:2979": {"bytes":743,"LF":1,"sha256_short12":"7a81ead55bb1","roles":["actual_input"]}
  "B213:2980": {"bytes":749,"LF":1,"sha256_short12":"5c9e0aab700c","roles":["actual_input"]}
  "B213:2981": {"bytes":716,"LF":1,"sha256_short12":"a47ca07e944e","roles":["actual_input"]}
  "B213:2982": {"bytes":711,"LF":1,"sha256_short12":"6718cde15025","roles":["actual_input"]}
  "B213:2984": {"bytes":649,"LF":1,"sha256_short12":"2e761764c158","roles":["actual_input"]}
  "B213:2985": {"bytes":664,"LF":1,"sha256_short12":"c08adb13e9c3","roles":["actual_input"]}
  "B213:2986": {"bytes":676,"LF":1,"sha256_short12":"a93ca3dc7ffb","roles":["actual_input"]}
  "B213:2987": {"bytes":1878,"LF":1,"sha256_short12":"ced5a8db9ff5","roles":["actual_input"]}
  "B213:2988": {"bytes":1484,"LF":1,"sha256_short12":"9bc442081a4f","roles":["actual_input"]}
  "B213:2989": {"bytes":4309,"LF":1,"sha256_short12":"a35bc839ddf4","roles":["actual_input"]}
  "B213:2990": {"bytes":649,"LF":1,"sha256_short12":"5262133df505","roles":["actual_input"]}
  "B213:2991": {"bytes":1105,"LF":1,"sha256_short12":"fef72e706371","roles":["actual_input"]}
  "B213:2993": {"bytes":706,"LF":1,"sha256_short12":"90366d628336","roles":["actual_input"]}
  "B213:2994": {"bytes":732,"LF":1,"sha256_short12":"db84a7c721cf","roles":["actual_input"]}
  "B213:2995": {"bytes":752,"LF":1,"sha256_short12":"791385065000","roles":["actual_input"]}
  "B213:2996": {"bytes":2229,"LF":1,"sha256_short12":"7202fa26ec97","roles":["actual_input"]}
  "B213:2997": {"bytes":1750,"LF":1,"sha256_short12":"c2f87e893fc6","roles":["actual_input"]}
  "B213:2998": {"bytes":5231,"LF":1,"sha256_short12":"bb84f5b4aaae","roles":["actual_input"]}
  "B213:2999": {"bytes":706,"LF":1,"sha256_short12":"ff6e0b404bb4","roles":["actual_input"]}
  "B213:3000": {"bytes":1080,"LF":1,"sha256_short12":"a1fbb200f427","roles":["actual_input"]}
  "B213:3002": {"bytes":663,"LF":1,"sha256_short12":"dbb274c4af18","roles":["actual_input"]}
  "B213:3003": {"bytes":678,"LF":1,"sha256_short12":"c14c7458f91d","roles":["actual_input"]}
  "B213:3004": {"bytes":690,"LF":1,"sha256_short12":"8484b0236854","roles":["actual_input"]}
  "B213:3005": {"bytes":2199,"LF":1,"sha256_short12":"732a9e1fa513","roles":["actual_input"]}
  "B213:3006": {"bytes":1697,"LF":1,"sha256_short12":"476da3d0c0aa","roles":["actual_input"]}
  "B213:3007": {"bytes":5168,"LF":1,"sha256_short12":"8441a345825a","roles":["actual_input"]}
  "B213:3008": {"bytes":663,"LF":1,"sha256_short12":"182afd4e5764","roles":["actual_input"]}
  "B213:3009": {"bytes":745,"LF":1,"sha256_short12":"c3a416bb8caa","roles":["actual_input"]}
  "B213:3011": {"bytes":730,"LF":1,"sha256_short12":"10656e513d30","roles":["actual_input"]}
  "B213:3012": {"bytes":756,"LF":1,"sha256_short12":"af32c2c3704b","roles":["actual_input"]}
  "B213:3013": {"bytes":776,"LF":1,"sha256_short12":"24300a513d97","roles":["actual_input"]}
  "B213:3014": {"bytes":2005,"LF":1,"sha256_short12":"ab546bb65543","roles":["actual_input"]}
  "B213:3015": {"bytes":1596,"LF":1,"sha256_short12":"8ddaf3510fa6","roles":["actual_input"]}
  "B213:3016": {"bytes":4597,"LF":1,"sha256_short12":"83bdc0c99bb1","roles":["actual_input"]}
  "B213:3017": {"bytes":730,"LF":1,"sha256_short12":"b9a3fca20ea4","roles":["actual_input"]}
  "B213:3018": {"bytes":664,"LF":1,"sha256_short12":"bc0c7f6ffa09","roles":["actual_input"]}
  "B213:3020": {"bytes":695,"LF":1,"sha256_short12":"289e097d8b27","roles":["actual_input"]}
  "B213:3021": {"bytes":710,"LF":1,"sha256_short12":"a0ff98bc27fa","roles":["actual_input"]}
  "B213:3022": {"bytes":722,"LF":1,"sha256_short12":"269f48bf94b3","roles":["actual_input"]}
  "B213:3023": {"bytes":704,"LF":1,"sha256_short12":"96f5b37b5a80","roles":["actual_input"]}
  "B213:3024": {"bytes":711,"LF":1,"sha256_short12":"ac9689bfce24","roles":["actual_input"]}
  "B213:3025": {"bytes":1243,"LF":1,"sha256_short12":"7873f4af635c","roles":["actual_input"]}
  "B213:3026": {"bytes":695,"LF":1,"sha256_short12":"75683ad24bd0","roles":["actual_input"]}
  "B213:3027": {"bytes":272,"LF":1,"sha256_short12":"6d14ff6626b5","roles":["actual_input"]}
  "B213:3029": {"bytes":754,"LF":1,"sha256_short12":"26dd1a3e20eb","roles":["actual_input"]}
  "B213:3030": {"bytes":784,"LF":1,"sha256_short12":"8882fe5e07ab","roles":["actual_input"]}
  "B213:3031": {"bytes":808,"LF":1,"sha256_short12":"134797ce5d9e","roles":["actual_input"]}
  "B213:3032": {"bytes":764,"LF":1,"sha256_short12":"a3781cdbdd16","roles":["actual_input"]}
  "B213:3033": {"bytes":779,"LF":1,"sha256_short12":"7b6e68b9274e","roles":["actual_input"]}
  "B213:3034": {"bytes":1250,"LF":1,"sha256_short12":"c29fcb1bfa21","roles":["actual_input"]}
  "B213:3035": {"bytes":754,"LF":1,"sha256_short12":"3992a7868c9e","roles":["actual_input"]}
  "B213:3036": {"bytes":278,"LF":1,"sha256_short12":"3a0759b1b7b6","roles":["actual_input"]}
  "B213:3038": {"bytes":676,"LF":1,"sha256_short12":"3b6a716ae705","roles":["actual_input"]}
  "B213:3039": {"bytes":706,"LF":1,"sha256_short12":"c24e97b2064d","roles":["actual_input"]}
  "B213:3040": {"bytes":730,"LF":1,"sha256_short12":"5e095adfa174","roles":["actual_input"]}
  "B213:3041": {"bytes":686,"LF":1,"sha256_short12":"39f8b9ef25a6","roles":["actual_input"]}
  "B213:3042": {"bytes":701,"LF":1,"sha256_short12":"5c8416ab96e9","roles":["actual_input"]}
  "B213:3043": {"bytes":661,"LF":1,"sha256_short12":"3cdf6b900e75","roles":["actual_input"]}
  "B213:3044": {"bytes":676,"LF":1,"sha256_short12":"bf4d4696c95b","roles":["actual_input"]}
  "B213:3045": {"bytes":258,"LF":1,"sha256_short12":"5d314776d647","roles":["actual_input"]}
  "B213:3047": {"bytes":636,"LF":1,"sha256_short12":"06edfd3ccabc","roles":["actual_input"]}
  "B213:3048": {"bytes":651,"LF":1,"sha256_short12":"55a0292b1586","roles":["actual_input"]}
  "B213:3049": {"bytes":663,"LF":1,"sha256_short12":"b9035ff48aad","roles":["actual_input"]}
  "B213:3050": {"bytes":645,"LF":1,"sha256_short12":"5beb1e58d1bd","roles":["actual_input"]}
  "B213:3051": {"bytes":652,"LF":1,"sha256_short12":"afa130ff839a","roles":["actual_input"]}
  "B213:3052": {"bytes":770,"LF":1,"sha256_short12":"184fafc51d12","roles":["actual_input"]}
  "B213:3053": {"bytes":636,"LF":1,"sha256_short12":"0ade759b4785","roles":["actual_input"]}
  "B213:3054": {"bytes":269,"LF":1,"sha256_short12":"46d7d8af9b18","roles":["actual_input"]}
  "BD:153-155": {"bytes":82,"LF":3,"sha256_short12":"5671196eb9e7","roles":["actual_input"]}
  "BD:292": {"bytes":33,"LF":1,"sha256_short12":"96ac23c7f957","roles":["navigation"]}
  "BD:93-97": {"bytes":109,"LF":5,"sha256_short12":"f5705b15ae0d","roles":["navigation"]}
  "C155:87-91": {"bytes":1002,"LF":5,"sha256_short12":"cc96ab332071","roles":["actual_input"]}
  "C283:305-315": {"bytes":3786,"LF":11,"sha256_short12":"fff2be7ebef5","roles":["actual_input"]}
  "C283:315-317": {"bytes":602,"LF":3,"sha256_short12":"1650c676261a","roles":["actual_input"]}
  "C283:366-375": {"bytes":2788,"LF":10,"sha256_short12":"846ac932008b","roles":["actual_input"]}
  "C283:425-429": {"bytes":2991,"LF":5,"sha256_short12":"adaa6f734000","roles":["actual_input"]}
  "C283:433-444": {"bytes":2678,"LF":12,"sha256_short12":"6b3fcf180442","roles":["actual_input"]}
  "C283:468-475": {"bytes":2941,"LF":8,"sha256_short12":"ebe22376102f","roles":["actual_input"]}
  "CH:120-124": {"bytes":78,"LF":5,"sha256_short12":"046aad326c02","roles":["actual_input"]}
  "CONV:6": {"bytes":196,"LF":1,"sha256_short12":"35a326e1d050","roles":["actual_input"]}
  "CP212:8-14": {"bytes":270,"LF":7,"sha256_short12":"7eff99af76be","roles":["actual_input"]}
  "D206:10": {"bytes":26,"LF":1,"sha256_short12":"ddbf02ce9152","roles":["actual_input"]}
  "D206:11": {"bytes":29,"LF":1,"sha256_short12":"4d60afd358c6","roles":["actual_input"]}
  "D206:13": {"bytes":32,"LF":1,"sha256_short12":"48fb0dd3051b","roles":["actual_input"]}
  "D206:24": {"bytes":19,"LF":1,"sha256_short12":"ec53714c77fb","roles":["actual_input"]}
  "D206:25": {"bytes":29,"LF":1,"sha256_short12":"e23cc2e8aef3","roles":["actual_input"]}
  "D206:624-625": {"bytes":4240,"LF":2,"sha256_short12":"0baa5eac78ba","roles":["actual_input"]}
  "D206:7": {"bytes":42,"LF":1,"sha256_short12":"d36373f5cb91","roles":["actual_input"]}
  "D206:8": {"bytes":53,"LF":1,"sha256_short12":"96e73c204441","roles":["actual_input"]}
  "D210:11": {"bytes":28,"LF":1,"sha256_short12":"53efdf15a6f7","roles":["actual_input"]}
  "D210:12": {"bytes":31,"LF":1,"sha256_short12":"7174ddb2fe0e","roles":["actual_input"]}
  "D210:13": {"bytes":34,"LF":1,"sha256_short12":"aba00bd6905e","roles":["actual_input"]}
  "D210:15": {"bytes":19,"LF":1,"sha256_short12":"d66b13d2b31c","roles":["actual_input"]}
  "D210:16": {"bytes":31,"LF":1,"sha256_short12":"fad35e907e27","roles":["actual_input"]}
  "D210:184": {"bytes":2321,"LF":1,"sha256_short12":"1d326ad1633d","roles":["actual_input"]}
  "D210:8": {"bytes":44,"LF":1,"sha256_short12":"90f076bcba86","roles":["actual_input"]}
  "D210:9": {"bytes":55,"LF":1,"sha256_short12":"ed685ab7245c","roles":["actual_input"]}
  "D211:10": {"bytes":28,"LF":1,"sha256_short12":"53efdf15a6f7","roles":["actual_input"]}
  "D211:12": {"bytes":31,"LF":1,"sha256_short12":"7174ddb2fe0e","roles":["actual_input"]}
  "D211:13": {"bytes":34,"LF":1,"sha256_short12":"aba00bd6905e","roles":["actual_input"]}
  "D211:15": {"bytes":19,"LF":1,"sha256_short12":"d66b13d2b31c","roles":["actual_input"]}
  "D211:15-16": {"bytes":50,"LF":2,"sha256_short12":"779d918691c7","roles":["actual_input"]}
  "D211:16": {"bytes":31,"LF":1,"sha256_short12":"fad35e907e27","roles":["actual_input"]}
  "D211:193-194": {"bytes":3922,"LF":2,"sha256_short12":"ed80e1a0e997","roles":["actual_input"]}
  "D211:8": {"bytes":44,"LF":1,"sha256_short12":"0fa7bfd1d040","roles":["actual_input"]}
  "D211:8-10": {"bytes":127,"LF":3,"sha256_short12":"8699f952609d","roles":["actual_input"]}
  "D211:9": {"bytes":55,"LF":1,"sha256_short12":"4ac0943e6178","roles":["actual_input"]}
  "D212:10": {"bytes":28,"LF":1,"sha256_short12":"53efdf15a6f7","roles":["actual_input"]}
  "D212:11": {"bytes":31,"LF":1,"sha256_short12":"7174ddb2fe0e","roles":["actual_input"]}
  "D212:12": {"bytes":34,"LF":1,"sha256_short12":"aba00bd6905e","roles":["actual_input"]}
  "D212:14": {"bytes":19,"LF":1,"sha256_short12":"d66b13d2b31c","roles":["actual_input"]}
  "D212:15": {"bytes":31,"LF":1,"sha256_short12":"fad35e907e27","roles":["actual_input"]}
  "D212:496-497": {"bytes":6826,"LF":2,"sha256_short12":"85772bcf7c6b","roles":["actual_input"]}
  "D212:7": {"bytes":44,"LF":1,"sha256_short12":"50eea328dbd5","roles":["actual_input"]}
  "D212:8": {"bytes":55,"LF":1,"sha256_short12":"ccf009baf2aa","roles":["actual_input"]}
  "D213:1-1976": {"bytes":586728,"LF":1976,"sha256_short12":"f3fd0791c6dc","roles":["actual_input"]}
  "D213:1580": {"bytes":97,"LF":1,"sha256_short12":"5e6b54cf000a","roles":["actual_input"]}
  "D213:1583": {"bytes":97,"LF":1,"sha256_short12":"2dc5f5c2a348","roles":["actual_input"]}
  "D213:1586": {"bytes":97,"LF":1,"sha256_short12":"94a9807cd761","roles":["actual_input"]}
  "D213:1589": {"bytes":97,"LF":1,"sha256_short12":"814e890673ce","roles":["actual_input"]}
  "D213:1775-1778": {"bytes":465,"LF":4,"sha256_short12":"a7d6decd783a","roles":["actual_input"]}
  "D213:1779-1799": {"bytes":19934,"LF":21,"sha256_short12":"479fb8394dde","roles":["actual_input"]}
  "D213:1781": {"bytes":733,"LF":1,"sha256_short12":"a736644d9134","roles":["actual_input"]}
  "D213:1784": {"bytes":738,"LF":1,"sha256_short12":"22e705ef2c39","roles":["actual_input"]}
  "D213:1787": {"bytes":741,"LF":1,"sha256_short12":"cf15938c7bad","roles":["actual_input"]}
  "D213:1790": {"bytes":730,"LF":1,"sha256_short12":"e899c13b0f04","roles":["actual_input"]}
  "D213:1791-1799": {"bytes":4323,"LF":9,"sha256_short12":"f4b08b99d180","roles":["actual_input"]}
  "D213:1801-1948": {"bytes":243919,"LF":148,"sha256_short12":"661575786387","roles":["actual_input"]}
  "D213:1962-1976": {"bytes":27220,"LF":15,"sha256_short12":"eeaddd84001e","roles":["actual_input"]}
  "D213:1968-1975": {"bytes":6636,"LF":8,"sha256_short12":"8bfce56f7428","roles":["actual_input"]}
  "D213:1976": {"bytes":17599,"LF":1,"sha256_short12":"3bf4e4068767","roles":["actual_input"]}
  "DC:108-129": {"bytes":399,"LF":22,"sha256_short12":"de833f38c210","roles":["actual_input"]}
  "DOPT:41": {"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613","roles":["actual_input"]}
  "DPAN:79": {"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27","roles":["actual_input"]}
  "E211:219": {"bytes":394,"LF":1,"sha256_short12":"f68444415db6","roles":["actual_input"]}
  "E211:35": {"bytes":40687,"LF":1,"sha256_short12":"0da8345ff484","roles":["actual_input"]}
  "E211:36": {"bytes":38352,"LF":1,"sha256_short12":"d0b6eb497e28","roles":["actual_input"]}
  "E212:1112": {"bytes":689,"LF":1,"sha256_short12":"dc5719ca4ca4","roles":["actual_input"]}
  "E212:1113": {"bytes":689,"LF":1,"sha256_short12":"5045359a6add","roles":["actual_input"]}
  "E212:1114": {"bytes":640,"LF":1,"sha256_short12":"9d8289e8a838","roles":["actual_input"]}
  "E212:1115": {"bytes":640,"LF":1,"sha256_short12":"882f4ef2a874","roles":["actual_input"]}
  "E212:1116": {"bytes":639,"LF":1,"sha256_short12":"433068ed6c59","roles":["actual_input"]}
  "E212:1140": {"bytes":11946,"LF":1,"sha256_short12":"db248f333a15","roles":["actual_input"]}
  "E212:1167": {"bytes":13720,"LF":1,"sha256_short12":"33695b17a7b8","roles":["actual_input"]}
  "E212:177": {"bytes":367,"LF":1,"sha256_short12":"c59f8d33815c","roles":["actual_input"]}
  "E212:226": {"bytes":269,"LF":1,"sha256_short12":"19f308cccc42","roles":["actual_input"]}
  "E212:622": {"bytes":153,"LF":1,"sha256_short12":"689b37510ed0","roles":["actual_input"]}
  "E212:623": {"bytes":153,"LF":1,"sha256_short12":"a2a25c77319d","roles":["actual_input"]}
  "E212:624": {"bytes":197,"LF":1,"sha256_short12":"d9065caa6ad9","roles":["actual_input"]}
  "E212:625": {"bytes":197,"LF":1,"sha256_short12":"50b34bb069c5","roles":["actual_input"]}
  "E212:626": {"bytes":197,"LF":1,"sha256_short12":"b27b7fff689d","roles":["actual_input"]}
  "E212:889": {"bytes":4238,"LF":1,"sha256_short12":"a8500a60f113","roles":["actual_input"]}
  "E212:890": {"bytes":2227,"LF":1,"sha256_short12":"778b7eb6b45d","roles":["actual_input"]}
  "E212:891": {"bytes":11674,"LF":1,"sha256_short12":"36b6fca135e3","roles":["actual_input"]}
  "E212:892": {"bytes":4257,"LF":1,"sha256_short12":"e792b46a0ae9","roles":["actual_input"]}
  "E212:893": {"bytes":4917,"LF":1,"sha256_short12":"0f3bcc7a7be1","roles":["actual_input"]}
  "E212:894": {"bytes":6467,"LF":1,"sha256_short12":"09f9bb81cbb0","roles":["actual_input"]}
  "E212:910": {"bytes":1012,"LF":1,"sha256_short12":"0cbd00db9f42","roles":["actual_input"]}
  "E212:916": {"bytes":783,"LF":1,"sha256_short12":"b6b8d00bf197","roles":["actual_input"]}
  "E213:1-1620": {"bytes":421820,"LF":1620,"sha256_short12":"f051ae49f179","roles":["actual_input"]}
  "E213:1115": {"bytes":107,"LF":1,"sha256_short12":"1b59ca86de0d","roles":["actual_input"]}
  "E213:1118": {"bytes":107,"LF":1,"sha256_short12":"f93b37af01f6","roles":["actual_input"]}
  "E213:1121": {"bytes":107,"LF":1,"sha256_short12":"c18813607e6d","roles":["actual_input"]}
  "E213:1124": {"bytes":107,"LF":1,"sha256_short12":"823695486ae1","roles":["actual_input"]}
  "E213:1241-1248": {"bytes":173,"LF":8,"sha256_short12":"85446bdb61ce","roles":["actual_input"]}
  "E213:1251-1258": {"bytes":141,"LF":8,"sha256_short12":"1b41f89a59ea","roles":["actual_input"]}
  "E213:1261-1268": {"bytes":186,"LF":8,"sha256_short12":"8c4c80b96066","roles":["actual_input"]}
  "E213:1271-1277": {"bytes":163,"LF":7,"sha256_short12":"4b725b08be50","roles":["actual_input"]}
  "E213:1280-1286": {"bytes":145,"LF":7,"sha256_short12":"4538b0cad41d","roles":["actual_input"]}
  "E213:1289-1294": {"bytes":103,"LF":6,"sha256_short12":"c69224dc48dd","roles":["actual_input"]}
  "E213:1324-1352": {"bytes":41750,"LF":29,"sha256_short12":"d03ffd445332","roles":["actual_input"]}
  "E213:1345": {"bytes":1155,"LF":1,"sha256_short12":"f1cadfa04b02","roles":["actual_input"]}
  "E213:1354-1382": {"bytes":43899,"LF":29,"sha256_short12":"4f0443c49954","roles":["actual_input"]}
  "E213:1375": {"bytes":1239,"LF":1,"sha256_short12":"727e82c1e8c3","roles":["actual_input"]}
  "E213:1386-1399": {"bytes":15354,"LF":14,"sha256_short12":"9c96e2186305","roles":["actual_input"]}
  "E213:1387": {"bytes":1191,"LF":1,"sha256_short12":"d610e6f135be","roles":["actual_input"]}
  "E213:1388": {"bytes":1191,"LF":1,"sha256_short12":"24ec9d23aede","roles":["actual_input"]}
  "E213:1389": {"bytes":1383,"LF":1,"sha256_short12":"d5760cb73ea6","roles":["actual_input"]}
  "E213:1390": {"bytes":1383,"LF":1,"sha256_short12":"3a0a020e9b96","roles":["actual_input"]}
  "E213:1391": {"bytes":1382,"LF":1,"sha256_short12":"9ad6d01e4d4c","roles":["actual_input"]}
  "E213:1392-1399": {"bytes":8574,"LF":8,"sha256_short12":"de205027facf","roles":["actual_input"]}
  "E213:1400-1402": {"bytes":1481,"LF":3,"sha256_short12":"d20e709a58d1","roles":["actual_input"]}
  "E213:1400-1428": {"bytes":14110,"LF":29,"sha256_short12":"efc37e59262f","roles":["actual_input"]}
  "E213:1403-1404": {"bytes":968,"LF":2,"sha256_short12":"1773ca16cde5","roles":["actual_input"]}
  "E213:1405-1416": {"bytes":5924,"LF":12,"sha256_short12":"a2b3e56b236f","roles":["actual_input"]}
  "E213:1417-1419": {"bytes":1488,"LF":3,"sha256_short12":"5a964c6e0b6b","roles":["actual_input"]}
  "E213:1420-1421": {"bytes":1001,"LF":2,"sha256_short12":"f59000cb0d7c","roles":["actual_input"]}
  "E213:1422-1424": {"bytes":1508,"LF":3,"sha256_short12":"bbc0af25a880","roles":["actual_input"]}
  "E213:1425-1425": {"bytes":496,"LF":1,"sha256_short12":"c75ed9f389c4","roles":["actual_input"]}
  "E213:1429-1496": {"bytes":37150,"LF":68,"sha256_short12":"a4437d9dd209","roles":["actual_input"]}
  "E213:1500-1511": {"bytes":15575,"LF":12,"sha256_short12":"68f69abce660","roles":["actual_input"]}
  "E213:1502": {"bytes":738,"LF":1,"sha256_short12":"1fbda6925464","roles":["actual_input"]}
  "E213:1505": {"bytes":727,"LF":1,"sha256_short12":"c97b1655362c","roles":["actual_input"]}
  "E213:1508": {"bytes":730,"LF":1,"sha256_short12":"437885fbc938","roles":["actual_input"]}
  "E213:1511": {"bytes":735,"LF":1,"sha256_short12":"70f2a37b2814","roles":["actual_input"]}
  "E213:1512-1513": {"bytes":6518,"LF":2,"sha256_short12":"4ff5798d4e92","roles":["actual_input"]}
  "EC206:4": {"bytes":59,"LF":1,"sha256_short12":"98aac3becebc","roles":["actual_input"]}
  "EC210:4": {"bytes":59,"LF":1,"sha256_short12":"57000d868ce3","roles":["actual_input"]}
  "EC211:4": {"bytes":59,"LF":1,"sha256_short12":"9ea6dcc5cb7a","roles":["actual_input"]}
  "EC212:4": {"bytes":59,"LF":1,"sha256_short12":"be4448617148","roles":["actual_input"]}
  "FS:1489-1497": {"bytes":239,"LF":9,"sha256_short12":"f0915fda748c","roles":["actual_input"]}
  "G00213:2": {"bytes":37,"LF":1,"sha256_short12":"38035bd13dcf","roles":["actual_input"]}
  "G00213:207": {"bytes":33,"LF":1,"sha256_short12":"b96e470f1770","roles":["actual_input"]}
  "G00213:208": {"bytes":26,"LF":1,"sha256_short12":"8f12c897a7db","roles":["actual_input"]}
  "HC:1-2": {"bytes":47,"LF":1,"sha256_short12":"4eaa400cd040","roles":["actual_input"]}
  "HL:119-121": {"bytes":81,"LF":3,"sha256_short12":"010cecddd725","roles":["actual_input"]}
  "HL:123-132": {"bytes":200,"LF":10,"sha256_short12":"efe40d46fb23","roles":["navigation"]}
  "HL:125-130": {"bytes":130,"LF":6,"sha256_short12":"0afc0c2b3cca","roles":["actual_input"]}
  "HL:125-132": {"bytes":170,"LF":8,"sha256_short12":"71ac5508148a","roles":["actual_input"]}
  "HL:129-131": {"bytes":78,"LF":3,"sha256_short12":"219f09e3e1f0","roles":["actual_input"]}
  "HL:129-132": {"bytes":82,"LF":4,"sha256_short12":"737fba587aed","roles":["actual_input"]}
  "HL:130-131": {"bytes":49,"LF":2,"sha256_short12":"1353751fd966","roles":["actual_input"]}
  "HL:130-132": {"bytes":53,"LF":3,"sha256_short12":"04f11c792f02","roles":["actual_input"]}
  "HL:155-162": {"bytes":143,"LF":8,"sha256_short12":"4f07c47af1e1","roles":["navigation"]}
  "HL:157-158": {"bytes":60,"LF":2,"sha256_short12":"b1582cc6ce1f","roles":["actual_input"]}
  "HL:157-159": {"bytes":80,"LF":3,"sha256_short12":"b075049b96b4","roles":["actual_input"]}
  "HL:157-162": {"bytes":113,"LF":6,"sha256_short12":"d10f13d7617b","roles":["actual_input"]}
  "HL:158-160": {"bytes":73,"LF":3,"sha256_short12":"e0d758a9ef30","roles":["actual_input"]}
  "HL:159-160": {"bytes":44,"LF":2,"sha256_short12":"00e797781acb","roles":["actual_input"]}
  "HL:172-181": {"bytes":263,"LF":10,"sha256_short12":"d5b26e8bf919","roles":["navigation"]}
  "HL:174-181": {"bytes":233,"LF":8,"sha256_short12":"b8d1a8f16c11","roles":["actual_input"]}
  "HL:176-180": {"bytes":149,"LF":5,"sha256_short12":"052861c8a615","roles":["actual_input"]}
  "HL:220-229": {"bytes":248,"LF":10,"sha256_short12":"11701c4cd7b9","roles":["navigation"]}
  "HL:222-229": {"bytes":218,"LF":8,"sha256_short12":"a7993cdc152d","roles":["actual_input"]}
  "HL:223-225": {"bytes":104,"LF":3,"sha256_short12":"37fe573a6958","roles":["actual_input"]}
  "HL:263-267": {"bytes":145,"LF":5,"sha256_short12":"28f626e7a00d","roles":["navigation"]}
  "HL:265-267": {"bytes":115,"LF":3,"sha256_short12":"c65131ab51e8","roles":["actual_input"]}
  "HL:266-266": {"bytes":56,"LF":1,"sha256_short12":"a6d0f193f4f7","roles":["actual_input"]}
  "HL:277-284": {"bytes":196,"LF":8,"sha256_short12":"b8991ca53f34","roles":["navigation"]}
  "HL:279-284": {"bytes":166,"LF":6,"sha256_short12":"7281ffd7ce64","roles":["actual_input"]}
  "HL:280-283": {"bytes":106,"LF":4,"sha256_short12":"cff0438ff091","roles":["actual_input"]}
  "HL:68-69": {"bytes":82,"LF":2,"sha256_short12":"11e2554a1d19","roles":["actual_input"]}
  "HL:69": {"bytes":42,"LF":1,"sha256_short12":"4a9f449d0c1b","roles":["actual_input"]}
  "HL:72": {"bytes":46,"LF":1,"sha256_short12":"21ce60893ae0","roles":["actual_input"]}
  "HL:76": {"bytes":43,"LF":1,"sha256_short12":"7ef5cc2607ec","roles":["actual_input"]}
  "HL:80-83": {"bytes":75,"LF":4,"sha256_short12":"f7ae9e732049","roles":["actual_input"]}
  "HL:95-97": {"bytes":62,"LF":3,"sha256_short12":"d64598340331","roles":["actual_input"]}
  "HM:11-13": {"bytes":65,"LF":3,"sha256_short12":"5d8f1096d91f","roles":["actual_input"]}
  "HM:6-13": {"bytes":198,"LF":8,"sha256_short12":"ed566e3e6559","roles":["actual_input"]}
  "HOPT:40": {"bytes":29,"LF":1,"sha256_short12":"c507a180ec1d","roles":["actual_input"]}
  "HPAN:79": {"bytes":36,"LF":1,"sha256_short12":"274d8814828a","roles":["actual_input"]}
  "HT:8-15": {"bytes":108,"LF":8,"sha256_short12":"da9dc63f755e","roles":["actual_input"]}
  "I206:16": {"bytes":41,"LF":1,"sha256_short12":"fea92c94c9a5","roles":["actual_input"]}
  "I206:318-319": {"bytes":172,"LF":2,"sha256_short12":"6b6f5ae54faf","roles":["actual_input"]}
  "I206:383": {"bytes":138,"LF":1,"sha256_short12":"cdce4f46a580","roles":["actual_input"]}
  "I210:17": {"bytes":41,"LF":1,"sha256_short12":"8471563bdc8b","roles":["actual_input"]}
  "I210:242-381": {"bytes":9598,"LF":140,"sha256_short12":"8976ac2b1870","roles":["actual_input"]}
  "I210:409": {"bytes":183,"LF":1,"sha256_short12":"867296ee2a8b","roles":["actual_input"]}
  "I211:19": {"bytes":41,"LF":1,"sha256_short12":"48558bcd5b93","roles":["actual_input"]}
  "I211:196-339": {"bytes":9920,"LF":144,"sha256_short12":"ffde241da537","roles":["actual_input"]}
  "I211:356": {"bytes":149,"LF":1,"sha256_short12":"60e6073c842a","roles":["actual_input"]}
  "I212:19": {"bytes":41,"LF":1,"sha256_short12":"fe22fa2cc79e","roles":["actual_input"]}
  "I212:206-353": {"bytes":10288,"LF":148,"sha256_short12":"106bb1216428","roles":["actual_input"]}
  "I212:386": {"bytes":149,"LF":1,"sha256_short12":"f88535bcf92d","roles":["actual_input"]}
  "I213:116": {"bytes":1460,"LF":1,"sha256_short12":"af82e137e044","roles":["actual_input"]}
  "I213:116-124": {"bytes":2849,"LF":9,"sha256_short12":"8e29198e4f63","roles":["actual_input"]}
  "I213:124": {"bytes":1006,"LF":1,"sha256_short12":"3bda39e76ab8","roles":["actual_input"]}
  "I213:128": {"bytes":927,"LF":1,"sha256_short12":"b97f48252e48","roles":["actual_input"]}
  "I213:130-140": {"bytes":1819,"LF":11,"sha256_short12":"a68a9af53b6d","roles":["actual_input"]}
  "I213:143": {"bytes":1184,"LF":1,"sha256_short12":"a5b588f18080","roles":["actual_input"]}
  "I213:143-145": {"bytes":2858,"LF":3,"sha256_short12":"1fb0f09d111c","roles":["actual_input"]}
  "I213:143-151": {"bytes":7176,"LF":9,"sha256_short12":"66ea3ca53c88","roles":["actual_input"]}
  "I213:145": {"bytes":1673,"LF":1,"sha256_short12":"ee33d30bd658","roles":["actual_input"]}
  "I213:147-149": {"bytes":2861,"LF":3,"sha256_short12":"ed8718398f10","roles":["actual_input"]}
  "I213:147-151": {"bytes":4317,"LF":5,"sha256_short12":"74818ce3aaec","roles":["actual_input"]}
  "I213:147-160": {"bytes":4795,"LF":14,"sha256_short12":"84128917a036","roles":["actual_input"]}
  "I213:162-166": {"bytes":4708,"LF":5,"sha256_short12":"f205aaa8b5af","roles":["actual_input"]}
  "I213:162-174": {"bytes":10726,"LF":13,"sha256_short12":"e420423b4eaf","roles":["actual_input"]}
  "I213:170": {"bytes":2088,"LF":1,"sha256_short12":"2a996c00091b","roles":["actual_input"]}
  "I213:170-174": {"bytes":5991,"LF":5,"sha256_short12":"d7baa540fa57","roles":["actual_input"]}
  "I213:170-178": {"bytes":6954,"LF":9,"sha256_short12":"095f5a0a59be","roles":["actual_input"]}
  "I213:172": {"bytes":2080,"LF":1,"sha256_short12":"49438d40a6d0","roles":["actual_input"]}
  "I213:174": {"bytes":1821,"LF":1,"sha256_short12":"28e11067c637","roles":["actual_input"]}
  "I213:178-182": {"bytes":1872,"LF":5,"sha256_short12":"01648c39a248","roles":["actual_input"]}
  "I213:178-186": {"bytes":2025,"LF":9,"sha256_short12":"5f306b8af057","roles":["actual_input"]}
  "I213:180": {"bytes":829,"LF":1,"sha256_short12":"d5f72d8a052a","roles":["actual_input"]}
  "I213:186-337": {"bytes":10705,"LF":152,"sha256_short12":"2c31f004f04c","roles":["actual_input"]}
  "I213:26-41": {"bytes":490,"LF":16,"sha256_short12":"694cfaea4f4d","roles":["actual_input"]}
  "I213:328-337": {"bytes":815,"LF":10,"sha256_short12":"e59b0113ae47","roles":["actual_input"]}
  "I213:339": {"bytes":149,"LF":1,"sha256_short12":"0b053e48baae","roles":["actual_input"]}
  "I213:8-41": {"bytes":1084,"LF":34,"sha256_short12":"4931d1d91dd7","roles":["actual_input"]}
  "I213:84-103": {"bytes":4603,"LF":20,"sha256_short12":"3c883180e14b","roles":["actual_input"]}
  "IN:106-113": {"bytes":187,"LF":8,"sha256_short12":"298de92624c8","roles":["actual_input"]}
  "IN:125-137": {"bytes":404,"LF":13,"sha256_short12":"9b37127ad915","roles":["actual_input"]}
  "IN:143-170": {"bytes":548,"LF":28,"sha256_short12":"a829297dbe7d","roles":["navigation"]}
  "IN:85-141": {"bytes":1593,"LF":57,"sha256_short12":"ea6a01d469cc","roles":["navigation"]}
  "IN:89": {"bytes":45,"LF":1,"sha256_short12":"488af972f7e2","roles":["actual_input"]}
  "IN:93-104": {"bytes":334,"LF":12,"sha256_short12":"06eefc3d715f","roles":["actual_input"]}
  "LC206:4": {"bytes":59,"LF":1,"sha256_short12":"837f5d1f3c94","roles":["actual_input"]}
  "LC210:4": {"bytes":59,"LF":1,"sha256_short12":"b0a47c35359a","roles":["actual_input"]}
  "LC211:4": {"bytes":59,"LF":1,"sha256_short12":"a97d4df8ef19","roles":["actual_input"]}
  "LC212:4": {"bytes":59,"LF":1,"sha256_short12":"bca046aeeca3","roles":["actual_input"]}
  "LT:13-16": {"bytes":57,"LF":4,"sha256_short12":"983043009a04","roles":["navigation"]}
  "LT:14": {"bytes":18,"LF":1,"sha256_short12":"b40cc1c285d0","roles":["actual_input"]}
  "M213:1-289": {"bytes":32517,"LF":289,"sha256_short12":"39da041bb154","roles":["actual_input"]}
  "M213:136": {"bytes":586,"LF":1,"sha256_short12":"48c43a2f5538","roles":["actual_input"]}
  "M213:207": {"bytes":224,"LF":1,"sha256_short12":"ddf1d6dd8574","roles":["actual_input"]}
  "M213:257-264": {"bytes":1662,"LF":8,"sha256_short12":"8dc397a9b44d","roles":["actual_input"]}
  "MAP:116": {"bytes":60,"LF":1,"sha256_short12":"a97668e36721","roles":["actual_input"]}
  "MAP:121-124": {"bytes":102,"LF":4,"sha256_short12":"237881528b6c","roles":["actual_input"]}
  "MAP:125-128": {"bytes":84,"LF":4,"sha256_short12":"ca9ff80f66f6","roles":["actual_input"]}
  "MAP:132-134": {"bytes":42,"LF":3,"sha256_short12":"3e7f88ea323a","roles":["actual_input"]}
  "MAP:137": {"bytes":14,"LF":1,"sha256_short12":"15f3cb589ffc","roles":["actual_input"]}
  "MAP:153-157": {"bytes":110,"LF":5,"sha256_short12":"77f05bd48731","roles":["actual_input"]}
  "MAP:54": {"bytes":47,"LF":1,"sha256_short12":"998e5c37eb98","roles":["actual_input"]}
  "MAP:68-72": {"bytes":128,"LF":5,"sha256_short12":"8b7eafb5aafb","roles":["actual_input"]}
  "OPT:41": {"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613","roles":["actual_input"]}
  "OWNER:1-42": {"bytes":1723,"LF":42,"sha256_short12":"7395856a83dd","roles":["actual_input"]}
  "PAN:79": {"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27","roles":["actual_input"]}
  "PID:330-339": {"bytes":218,"LF":10,"sha256_short12":"f69d2eed411b","roles":["actual_input"]}
  "PID:336-339": {"bytes":76,"LF":4,"sha256_short12":"3949d45082cd","roles":["actual_input"]}
  "PID:338": {"bytes":41,"LF":1,"sha256_short12":"69fc4d9f5de7","roles":["actual_input"]}
  "PRO:18-33": {"bytes":1396,"LF":16,"sha256_short12":"0d4767ff2946","roles":["actual_input"]}
  "PRO:18-69": {"bytes":4349,"LF":52,"sha256_short12":"3820b4dc841c","roles":["actual_input"]}
  "PRO:34-41": {"bytes":988,"LF":8,"sha256_short12":"10c07c225a90","roles":["actual_input"]}
  "PRO:34-48": {"bytes":1480,"LF":15,"sha256_short12":"5fcd0103ddb6","roles":["actual_input"]}
  "PRO:49-69": {"bytes":1473,"LF":21,"sha256_short12":"765fe2c429c5","roles":["actual_input"]}
  "PRO:56-66": {"bytes":635,"LF":11,"sha256_short12":"a766f51455f0","roles":["actual_input"]}
  "PRO:69-76": {"bytes":642,"LF":8,"sha256_short12":"e90569fd7baa","roles":["actual_input"]}
  "PRO:73-91": {"bytes":2019,"LF":19,"sha256_short12":"49b171a9c64b","roles":["actual_input"]}
  "PRO:92-117": {"bytes":2573,"LF":26,"sha256_short12":"243faf4d3be1","roles":["actual_input"]}
  "RET:1-79": {"bytes":6281,"LF":79,"sha256_short12":"a60f26834a71","roles":["actual_input"]}
  "RET:40-56": {"bytes":1605,"LF":17,"sha256_short12":"3658429a82fb","roles":["actual_input"]}
  "RET:73-77": {"bytes":750,"LF":5,"sha256_short12":"4b20a3a04946","roles":["actual_input"]}
  "RO:45-52": {"bytes":206,"LF":8,"sha256_short12":"32be8295e64a","roles":["actual_input"]}
  "RO:54-63": {"bytes":265,"LF":10,"sha256_short12":"ecef50d6a358","roles":["actual_input"]}
  "STOP:13": {"bytes":24,"LF":1,"sha256_short12":"cc4dcd0ae9f6","roles":["actual_input"]}
  "STOP:214": {"bytes":51,"LF":1,"sha256_short12":"712ba088d6cb","roles":["actual_input"]}
  "T213:1-578": {"bytes":77976,"LF":578,"sha256_short12":"27fb92938f75","roles":["actual_input"]}
  "T213:412": {"bytes":825,"LF":1,"sha256_short12":"066609614855","roles":["actual_input"]}
  "T213:419": {"bytes":526,"LF":1,"sha256_short12":"55f260879b77","roles":["actual_input"]}
  "T213:420": {"bytes":249,"LF":1,"sha256_short12":"121f7b973959","roles":["actual_input"]}
  "T213:421": {"bytes":249,"LF":1,"sha256_short12":"37722cef440b","roles":["actual_input"]}
  "T213:422": {"bytes":249,"LF":1,"sha256_short12":"32a3374d80fc","roles":["actual_input"]}
  "T213:423": {"bytes":249,"LF":1,"sha256_short12":"c2a50897976e","roles":["actual_input"]}
  "T213:425": {"bytes":301,"LF":1,"sha256_short12":"28848c022081","roles":["actual_input"]}
  "T213:427": {"bytes":658,"LF":1,"sha256_short12":"dfa0a7a2d76c","roles":["actual_input"]}
  "T213:428": {"bytes":658,"LF":1,"sha256_short12":"c4caa7c12138","roles":["actual_input"]}
  "T213:429": {"bytes":658,"LF":1,"sha256_short12":"92b4e6d7f2f0","roles":["actual_input"]}
  "T213:430": {"bytes":658,"LF":1,"sha256_short12":"8dd2eb20ef99","roles":["actual_input"]}
  "T213:431": {"bytes":658,"LF":1,"sha256_short12":"deee5c983517","roles":["actual_input"]}
  "T213:432": {"bytes":658,"LF":1,"sha256_short12":"6cd881e8627c","roles":["actual_input"]}
  "T213:433": {"bytes":658,"LF":1,"sha256_short12":"24f698ad7c1d","roles":["actual_input"]}
  "T213:434": {"bytes":658,"LF":1,"sha256_short12":"48cc210d72c4","roles":["actual_input"]}
  "T213:436": {"bytes":489,"LF":1,"sha256_short12":"108e60970c6e","roles":["actual_input"]}
  "T213:437": {"bytes":333,"LF":1,"sha256_short12":"09f92c3e3e69","roles":["actual_input"]}
  "T213:439": {"bytes":379,"LF":1,"sha256_short12":"2898f6876570","roles":["actual_input"]}
  "T213:482": {"bytes":208,"LF":1,"sha256_short12":"f9fd2a97bc39","roles":["actual_input"]}
  "T213:495": {"bytes":169,"LF":1,"sha256_short12":"94e15a383ff4","roles":["actual_input"]}
  "T213:495-499": {"bytes":810,"LF":5,"sha256_short12":"2dab02e9911e","roles":["actual_input"]}
  "T213:496": {"bytes":153,"LF":1,"sha256_short12":"c36110b7ef65","roles":["actual_input"]}
  "T213:497": {"bytes":139,"LF":1,"sha256_short12":"53e5566b252e","roles":["actual_input"]}
  "T213:498": {"bytes":161,"LF":1,"sha256_short12":"bf9ccf00eaf9","roles":["actual_input"]}
  "T213:499": {"bytes":188,"LF":1,"sha256_short12":"bf10534e358f","roles":["actual_input"]}
  "T213:502": {"bytes":406,"LF":1,"sha256_short12":"d7930a1fde22","roles":["actual_input"]}
  "T213:508": {"bytes":97,"LF":1,"sha256_short12":"97180dc2bad6","roles":["actual_input"]}
  "T213:508-515": {"bytes":795,"LF":8,"sha256_short12":"e53d8961399d","roles":["actual_input"]}
  "T213:509": {"bytes":105,"LF":1,"sha256_short12":"ec299c63d37b","roles":["actual_input"]}
  "T213:510": {"bytes":113,"LF":1,"sha256_short12":"b892234e0c08","roles":["actual_input"]}
  "T213:511": {"bytes":99,"LF":1,"sha256_short12":"3481935860c0","roles":["actual_input"]}
  "T213:512": {"bytes":105,"LF":1,"sha256_short12":"836d0db4314e","roles":["actual_input"]}
  "T213:513": {"bytes":92,"LF":1,"sha256_short12":"e2218997abd8","roles":["actual_input"]}
  "T213:514": {"bytes":103,"LF":1,"sha256_short12":"8fe26ec56390","roles":["actual_input"]}
  "T213:515": {"bytes":81,"LF":1,"sha256_short12":"116664248a6f","roles":["actual_input"]}
  "T213:518": {"bytes":224,"LF":1,"sha256_short12":"01c40d91dbab","roles":["actual_input"]}
  "T213:518-519": {"bytes":629,"LF":2,"sha256_short12":"f547fe3c9673","roles":["actual_input"]}
  "T213:519": {"bytes":405,"LF":1,"sha256_short12":"7ca6e631ce1b","roles":["actual_input"]}
  "T213:523": {"bytes":331,"LF":1,"sha256_short12":"14fd3a82e478","roles":["actual_input"]}
  "T213:527-534": {"bytes":1456,"LF":8,"sha256_short12":"325e386b4f1a","roles":["actual_input"]}
  "T213:542-552": {"bytes":1305,"LF":11,"sha256_short12":"5e4b4a826db3","roles":["actual_input"]}
  "T213:554-561": {"bytes":693,"LF":8,"sha256_short12":"3d6e94b9c71d","roles":["actual_input"]}
  "T213:567-576": {"bytes":917,"LF":10,"sha256_short12":"9f27cc001c32","roles":["actual_input"]}
  "TD:15-17": {"bytes":105,"LF":3,"sha256_short12":"8c5433377a2a","roles":["actual_input"]}
  "TM:120-125": {"bytes":211,"LF":6,"sha256_short12":"19a0b3f5b347","roles":["actual_input"]}
  "TM:123": {"bytes":53,"LF":1,"sha256_short12":"25276e5b607c","roles":["actual_input"]}
  "WO:515-610": {"bytes":17970,"LF":96,"sha256_short12":"86d337d07935","roles":["actual_input"]}
  "X206:2": {"bytes":37,"LF":1,"sha256_short12":"f9ffe1f5d480","roles":["actual_input"]}
  "X210:2": {"bytes":37,"LF":1,"sha256_short12":"0dd80fb15419","roles":["actual_input"]}
  "X211:2": {"bytes":37,"LF":1,"sha256_short12":"155a620d64ac","roles":["actual_input"]}
  "X212:2": {"bytes":37,"LF":1,"sha256_short12":"b9fda1994dcc","roles":["actual_input"]}
  "X213:2": {"bytes":37,"LF":1,"sha256_short12":"13919605b60e","roles":["actual_input"]}
  "X213:208": {"bytes":33,"LF":1,"sha256_short12":"5389f7f7df20","roles":["actual_input"]}
  "X213:209": {"bytes":26,"LF":1,"sha256_short12":"d60b3d3c6a39","roles":["actual_input"]}
  "Y206:3": {"bytes":37,"LF":1,"sha256_short12":"a34ad0ed0df9","roles":["actual_input"]}
  "Y210:3": {"bytes":37,"LF":1,"sha256_short12":"f60c5ee90568","roles":["actual_input"]}
  "Y211:3": {"bytes":37,"LF":1,"sha256_short12":"4713dcf214be","roles":["actual_input"]}
  "Y212:3": {"bytes":37,"LF":1,"sha256_short12":"579850a4fffa","roles":["actual_input"]}
  "Y213:3": {"bytes":37,"LF":1,"sha256_short12":"6db31ba9a803","roles":["actual_input"]}
  "Z206:2": {"bytes":37,"LF":1,"sha256_short12":"b4662d35e10f","roles":["actual_input"]}
  "Z210:2": {"bytes":37,"LF":1,"sha256_short12":"7549f8ec0a47","roles":["actual_input"]}
  "Z211:2": {"bytes":37,"LF":1,"sha256_short12":"36af3face555","roles":["actual_input"]}
  "Z212:2": {"bytes":37,"LF":1,"sha256_short12":"e635e3de0ef8","roles":["actual_input"]}
consumption_index:
  "893": {"sources":[["HT:8-15","actual_input"],["HL:125-132","actual_input"],["HL:157-162","actual_input"],["HL:174-181","actual_input"],["HL:222-229","actual_input"],["HL:279-284","actual_input"],["TM:120-125","actual_input"],["PID:330-339","actual_input"]]}
  "898": {"sources":[["WO:515-610","actual_input"],["OWNER:1-42","actual_input"]]}
  "900": {"sources":[["C283:305-315","actual_input"],["AD212:8-14","actual_input"],["CP212:8-14","actual_input"],["G00213:2","actual_input"],["X213:2","actual_input"],["Y213:3","actual_input"],["STOP:214","actual_input"]]}
  "904": {"sources":[["M213:1-289","actual_input"]]}
  "905": {"sources":[["T213:1-578","actual_input"]]}
  "906": {"sources":[["A213:1-3072","actual_input"]]}
  "907": {"sources":[["B213:1-3055","actual_input"]]}
  "908": {"sources":[["D213:1-1976","actual_input"]]}
  "909": {"sources":[["E213:1-1620","actual_input"]]}
  "911": {"sources":[["I213:8-41","actual_input"],["I213:170-178","actual_input"],["I213:339","actual_input"]]}
  "913": {"sources":[["WO:515-610","actual_input"],["C283:315-317","actual_input"]]}
  "915": {"sources":[["C155:87-91","actual_input"],["TM:120-125","actual_input"],["PID:330-339","actual_input"]]}
  "920": {"sources":[["TD:15-17","actual_input"],["HT:8-15","actual_input"],["HM:6-13","actual_input"],["HL:125-132","actual_input"]]}
  "922": {"sources":[["HC:1-2","actual_input"],["HL:68-69","actual_input"],["HL:72","actual_input"],["HL:76","actual_input"],["RO:45-52","actual_input"],["RO:54-63","actual_input"],["TM:120-125","actual_input"],["PID:336-339","actual_input"]]}
  "924": {"sources":[["HM:11-13","actual_input"],["HL:80-83","actual_input"],["HL:174-181","actual_input"],["HL:222-229","actual_input"],["HL:279-284","actual_input"]]}
  "928": {"sources":[["HM:11-13","actual_input"],["HL:80-83","actual_input"]]}
  "929": {"sources":[["HL:69","actual_input"],["HL:174-181","actual_input"]]}
  "930": {"sources":[["HL:72","actual_input"],["HL:222-229","actual_input"]]}
  "931": {"sources":[["HL:69","actual_input"],["HL:174-181","actual_input"]]}
  "932": {"sources":[["HL:279-284","actual_input"]]}
  "933": {"sources":[["HL:72","actual_input"],["HL:222-229","actual_input"]]}
  "934": {"sources":[["HL:279-284","actual_input"]]}
  "936": {"sources":[["HT:8-15","actual_input"],["HL:95-97","actual_input"],["HL:119-121","actual_input"],["HL:125-132","actual_input"],["HL:157-162","actual_input"],["HL:174-181","actual_input"],["HL:222-229","actual_input"],["HL:279-284","actual_input"]]}
  "938": {"sources":[["HL:80-83","actual_input"],["HL:95-97","actual_input"],["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "942": {"sources":[["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "943": {"sources":[["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "944": {"sources":[["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "945": {"sources":[["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "946": {"sources":[["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "947": {"sources":[["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "948": {"sources":[["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "949": {"sources":[["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "951": {"sources":[["TM:120-125","actual_input"],["PID:330-339","actual_input"],["HL:68-69","actual_input"],["HL:119-121","actual_input"],["HL:157-162","actual_input"],["HL:174-181","actual_input"],["HL:265-267","actual_input"],["HL:279-284","actual_input"]]}
  "956": {"sources":[["HL:80-83","actual_input"],["HL:95-97","actual_input"],["HL:125-132","actual_input"],["HL:157-162","actual_input"],["I213:170-174","actual_input"]]}
  "960": {"sources":[["HL:95-97","actual_input"],["HL:157-158","actual_input"]]}
  "961": {"sources":[["HL:157-162","actual_input"]]}
  "962": {"sources":[["HL:125-130","actual_input"],["HL:157-159","actual_input"]]}
  "963": {"sources":[["HL:129-132","actual_input"],["HL:159-160","actual_input"]]}
  "964": {"sources":[["HL:130-131","actual_input"]]}
  "965": {"sources":[["HL:130-132","actual_input"],["HL:159-160","actual_input"]]}
  "966": {"sources":[["HL:80-83","actual_input"],["HL:157-162","actual_input"]]}
  "968": {"sources":[["HL:80-83","actual_input"],["HL:95-97","actual_input"],["HL:125-132","actual_input"],["HL:157-162","actual_input"]]}
  "970": {"sources":[["I213:116-124","actual_input"],["I213:170-174","actual_input"]]}
  "975": {"sources":[["I213:143-145","actual_input"],["E213:1386-1399","actual_input"]]}
  "979": {"sources":[["A211:48","actual_input"],["A211:35","actual_input"],["A211:34","actual_input"],["DC:108-129","actual_input"],["E212:1112","actual_input"],["E213:1387","actual_input"]]}
  "980": {"sources":[["B211:52","actual_input"],["B211:37","actual_input"],["B211:36","actual_input"],["DC:108-129","actual_input"],["E212:1113","actual_input"],["E213:1388","actual_input"]]}
  "981": {"sources":[["A211:123","actual_input"],["A211:35","actual_input"],["A211:34","actual_input"],["LT:14","actual_input"],["E212:1114","actual_input"],["E213:1389","actual_input"],["LT:13-16","navigation"]]}
  "982": {"sources":[["B211:127","actual_input"],["B211:37","actual_input"],["B211:36","actual_input"],["LT:14","actual_input"],["E212:1115","actual_input"],["E213:1390","actual_input"],["LT:13-16","navigation"]]}
  "983": {"sources":[["E211:219","actual_input"],["E211:36","actual_input"],["E211:35","actual_input"],["LT:14","actual_input"],["E212:1116","actual_input"],["E213:1391","actual_input"],["LT:13-16","navigation"]]}
  "985": {"sources":[["DC:108-129","actual_input"],["LT:14","actual_input"],["LT:13-16","navigation"],["A212:894","actual_input"],["B212:906","actual_input"],["A212:88","actual_input"],["B212:90","actual_input"],["E213:1392-1399","actual_input"],["IN:85-141","navigation"],["IN:143-170","navigation"],["BD:93-97","navigation"],["BD:292","navigation"],["A211:35","actual_input"],["A211:34","actual_input"],["E212:1112","actual_input"],["E212:622","actual_input"],["E212:177","actual_input"],["B211:37","actual_input"],["B211:36","actual_input"],["E212:1113","actual_input"],["E212:623","actual_input"],["E212:1114","actual_input"],["E212:624","actual_input"],["E212:226","actual_input"],["E212:1115","actual_input"],["E212:625","actual_input"],["E211:36","actual_input"],["E211:35","actual_input"],["E212:1116","actual_input"],["E212:626","actual_input"],["A212:66","actual_input"],["IN:89","actual_input"],["IN:93-104","actual_input"],["IN:106-113","actual_input"],["IN:125-137","actual_input"],["FS:1489-1497","actual_input"],["A212:57","actual_input"],["B212:68","actual_input"],["B212:59","actual_input"]]}
  "987": {"sources":[["E213:1400-1428","actual_input"],["E213:1429-1496","actual_input"],["I213:143","actual_input"],["E212:916","actual_input"],["E212:1140","actual_input"],["E212:1167","actual_input"]]}
  "991": {"sources":[["E212:889","actual_input"],["E213:1400-1402","actual_input"]]}
  "992": {"sources":[["E212:890","actual_input"],["E213:1403-1404","actual_input"]]}
  "993": {"sources":[["E212:891","actual_input"],["E213:1405-1416","actual_input"]]}
  "994": {"sources":[["E212:892","actual_input"],["E213:1417-1419","actual_input"]]}
  "995": {"sources":[["E212:893","actual_input"],["E213:1420-1421","actual_input"]]}
  "996": {"sources":[["E212:894","actual_input"],["E213:1422-1424","actual_input"]]}
  "997": {"sources":[["E212:910","actual_input"],["E213:1425-1425","actual_input"]]}
  "999": {"sources":[["I213:145","actual_input"],["M213:207","actual_input"],["T213:482","actual_input"],["T213:495-499","actual_input"],["T213:502","actual_input"],["T213:508-515","actual_input"],["T213:518-519","actual_input"],["T213:523","actual_input"]]}
  "1003": {"sources":[["M213:207","actual_input"],["M213:136","actual_input"],["A213:2608","navigation"],["A213:2609","actual_input"],["B213:2604","actual_input"]]}
  "1004": {"sources":[["M213:207","actual_input"],["M213:136","actual_input"],["A213:2641","navigation"],["A213:2642","actual_input"],["B213:2635","actual_input"]]}
  "1005": {"sources":[["M213:207","actual_input"],["M213:136","actual_input"],["A213:2674","navigation"],["A213:2675","actual_input"],["B213:2666","actual_input"]]}
  "1006": {"sources":[["M213:207","actual_input"],["M213:136","actual_input"],["A213:2707","navigation"],["A213:2708","actual_input"],["B213:2697","actual_input"]]}
  "1007": {"sources":[["M213:207","actual_input"],["M213:136","actual_input"],["A213:2762","navigation"],["A213:2763","actual_input"],["B213:2750","actual_input"]]}
  "1008": {"sources":[["M213:207","actual_input"],["M213:136","actual_input"],["A213:2811","navigation"],["A213:2812","actual_input"],["B213:2797","actual_input"]]}
  "1009": {"sources":[["M213:207","actual_input"],["M213:136","actual_input"],["A213:2914","navigation"],["A213:2915","actual_input"],["B213:2898","actual_input"]]}
  "1010": {"sources":[["M213:207","actual_input"],["M213:136","actual_input"],["A213:2947","navigation"],["A213:2948","actual_input"],["B213:2929","actual_input"]]}
  "1011": {"sources":[["T213:482","actual_input"],["T213:412","actual_input"],["A213:2399","navigation"],["A213:2400","actual_input"],["B213:2403","actual_input"]]}
  "1012": {"sources":[["T213:482","actual_input"],["T213:412","actual_input"],["A213:2608","navigation"],["A213:2609","actual_input"],["B213:2604","actual_input"]]}
  "1013": {"sources":[["T213:482","actual_input"],["T213:412","actual_input"],["A213:2641","navigation"],["A213:2642","actual_input"],["B213:2635","actual_input"]]}
  "1014": {"sources":[["T213:482","actual_input"],["T213:412","actual_input"],["A213:2964","navigation"],["A213:2965","actual_input"],["B213:2944","actual_input"]]}
  "1015": {"sources":[["T213:482","actual_input"],["T213:412","actual_input"],["A213:2974","navigation"],["A213:2975","actual_input"],["B213:2952","actual_input"]]}
  "1016": {"sources":[["T213:495","actual_input"],["T213:419","actual_input"],["A213:1611","navigation"],["A213:1612","actual_input"],["B213:1617","actual_input"]]}
  "1017": {"sources":[["T213:496","actual_input"],["T213:420","actual_input"],["A213:2399","navigation"],["A213:2400","actual_input"],["B213:2403","actual_input"]]}
  "1018": {"sources":[["T213:497","actual_input"],["T213:421","actual_input"],["A213:2463","navigation"],["A213:2464","actual_input"],["B213:2465","actual_input"]]}
  "1019": {"sources":[["T213:498","actual_input"],["T213:422","actual_input"],["A213:2508","navigation"],["A213:2509","actual_input"],["B213:2508","actual_input"]]}
  "1020": {"sources":[["T213:499","actual_input"],["T213:423","actual_input"],["A213:2553","navigation"],["A213:2554","actual_input"],["B213:2551","actual_input"]]}
  "1021": {"sources":[["T213:502","actual_input"],["T213:425","actual_input"],["A213:2508","navigation"],["A213:2509","actual_input"],["B213:2508","actual_input"]]}
  "1022": {"sources":[["T213:502","actual_input"],["T213:425","actual_input"],["A213:2553","navigation"],["A213:2554","actual_input"],["B213:2551","actual_input"]]}
  "1023": {"sources":[["T213:508","actual_input"],["T213:427","actual_input"],["A213:2608","navigation"],["A213:2609","actual_input"],["B213:2604","actual_input"]]}
  "1024": {"sources":[["T213:509","actual_input"],["T213:428","actual_input"],["A213:2641","navigation"],["A213:2642","actual_input"],["B213:2635","actual_input"]]}
  "1025": {"sources":[["T213:510","actual_input"],["T213:429","actual_input"],["A213:2674","navigation"],["A213:2675","actual_input"],["B213:2666","actual_input"]]}
  "1026": {"sources":[["T213:511","actual_input"],["T213:430","actual_input"],["A213:2707","navigation"],["A213:2708","actual_input"],["B213:2697","actual_input"]]}
  "1027": {"sources":[["T213:512","actual_input"],["T213:431","actual_input"],["A213:2762","navigation"],["A213:2763","actual_input"],["B213:2750","actual_input"]]}
  "1028": {"sources":[["T213:513","actual_input"],["T213:432","actual_input"],["A213:2811","navigation"],["A213:2812","actual_input"],["B213:2797","actual_input"]]}
  "1029": {"sources":[["T213:514","actual_input"],["T213:433","actual_input"],["A213:2914","navigation"],["A213:2915","actual_input"],["B213:2898","actual_input"]]}
  "1030": {"sources":[["T213:515","actual_input"],["T213:434","actual_input"],["A213:2947","navigation"],["A213:2948","actual_input"],["B213:2929","actual_input"]]}
  "1031": {"sources":[["T213:518","actual_input"],["T213:436","actual_input"],["A213:2608","navigation"],["A213:2609","actual_input"],["B213:2604","actual_input"]]}
  "1032": {"sources":[["T213:518","actual_input"],["T213:436","actual_input"],["A213:2641","navigation"],["A213:2642","actual_input"],["B213:2635","actual_input"]]}
  "1033": {"sources":[["T213:518","actual_input"],["T213:436","actual_input"],["A213:2707","navigation"],["A213:2708","actual_input"],["B213:2697","actual_input"]]}
  "1034": {"sources":[["T213:518","actual_input"],["T213:436","actual_input"],["A213:2762","navigation"],["A213:2763","actual_input"],["B213:2750","actual_input"]]}
  "1035": {"sources":[["T213:518","actual_input"],["T213:436","actual_input"],["A213:2914","navigation"],["A213:2915","actual_input"],["B213:2898","actual_input"]]}
  "1036": {"sources":[["T213:519","actual_input"],["T213:437","actual_input"],["A213:2811","navigation"],["A213:2812","actual_input"],["B213:2797","actual_input"]]}
  "1037": {"sources":[["T213:519","actual_input"],["T213:437","actual_input"],["A213:2947","navigation"],["A213:2948","actual_input"],["B213:2929","actual_input"]]}
  "1038": {"sources":[["T213:523","actual_input"],["T213:439","actual_input"],["A213:2964","navigation"],["A213:2965","actual_input"],["B213:2944","actual_input"]]}
  "1039": {"sources":[["T213:523","actual_input"],["T213:439","actual_input"],["A213:2974","navigation"],["A213:2975","actual_input"],["B213:2952","actual_input"]]}
  "1041": {"sources":[["A213:2947","navigation"],["A213:2948","actual_input"],["B213:2929","actual_input"],["T213:496","actual_input"],["A213:2400","actual_input"],["B213:2403","actual_input"],["T213:482","actual_input"],["A213:2708","actual_input"],["B213:2697","actual_input"],["A213:2915","actual_input"],["B213:2898","actual_input"],["M213:207","actual_input"],["I213:143-145","actual_input"],["I213:162-174","actual_input"],["STOP:13","actual_input"]]}
  "1047": {"sources":[["T213:508","actual_input"],["A213:3001-3009","actual_input"],["B213:2975","actual_input"],["B213:2984","actual_input"],["B213:2993","actual_input"],["B213:3002","actual_input"],["B213:3011","actual_input"],["B213:3020","actual_input"],["B213:3029","actual_input"],["B213:3038","actual_input"],["B213:3047","actual_input"]]}
  "1048": {"sources":[["T213:509","actual_input"],["A213:3010-3018","actual_input"],["B213:2976","actual_input"],["B213:2985","actual_input"],["B213:2994","actual_input"],["B213:3003","actual_input"],["B213:3012","actual_input"],["B213:3021","actual_input"],["B213:3030","actual_input"],["B213:3039","actual_input"],["B213:3048","actual_input"]]}
  "1049": {"sources":[["T213:510","actual_input"],["A213:3019-3027","actual_input"],["B213:2977","actual_input"],["B213:2986","actual_input"],["B213:2995","actual_input"],["B213:3004","actual_input"],["B213:3013","actual_input"],["B213:3022","actual_input"],["B213:3031","actual_input"],["B213:3040","actual_input"],["B213:3049","actual_input"]]}
  "1050": {"sources":[["T213:511","actual_input"],["A213:3028-3036","actual_input"],["B213:2978","actual_input"],["B213:2987","actual_input"],["B213:2996","actual_input"],["B213:3005","actual_input"],["B213:3014","actual_input"],["B213:3023","actual_input"],["B213:3032","actual_input"],["B213:3041","actual_input"],["B213:3050","actual_input"]]}
  "1051": {"sources":[["T213:512","actual_input"],["A213:3037-3045","actual_input"],["B213:2979","actual_input"],["B213:2988","actual_input"],["B213:2997","actual_input"],["B213:3006","actual_input"],["B213:3015","actual_input"],["B213:3024","actual_input"],["B213:3033","actual_input"],["B213:3042","actual_input"],["B213:3051","actual_input"]]}
  "1052": {"sources":[["T213:513","actual_input"],["A213:3046-3054","actual_input"],["B213:2980","actual_input"],["B213:2989","actual_input"],["B213:2998","actual_input"],["B213:3007","actual_input"],["B213:3016","actual_input"],["B213:3025","actual_input"],["B213:3034","actual_input"],["B213:3043","actual_input"],["B213:3052","actual_input"]]}
  "1053": {"sources":[["T213:514","actual_input"],["A213:3055-3063","actual_input"],["B213:2981","actual_input"],["B213:2990","actual_input"],["B213:2999","actual_input"],["B213:3008","actual_input"],["B213:3017","actual_input"],["B213:3026","actual_input"],["B213:3035","actual_input"],["B213:3044","actual_input"],["B213:3053","actual_input"]]}
  "1054": {"sources":[["T213:515","actual_input"],["A213:3064-3072","actual_input"],["B213:2982","actual_input"],["B213:2991","actual_input"],["B213:3000","actual_input"],["B213:3009","actual_input"],["B213:3018","actual_input"],["B213:3027","actual_input"],["B213:3036","actual_input"],["B213:3045","actual_input"],["B213:3054","actual_input"]]}
  "1060": {"sources":[["T213:495","actual_input"],["A213:1616","actual_input"],["B213:1620","actual_input"],["A213:1617","actual_input"],["B213:1621","actual_input"],["A213:1619","actual_input"],["B213:1623","actual_input"],["A213:1620","actual_input"],["B213:1624","actual_input"],["A213:2396","actual_input"],["B213:2400","actual_input"],["A213:2398","actual_input"],["B213:2402","actual_input"]]}
  "1061": {"sources":[["T213:482","actual_input"],["T213:496","actual_input"],["A213:2412","actual_input"],["B213:2414","actual_input"],["A213:2413","actual_input"],["B213:2415","actual_input"],["A213:2441","actual_input"],["B213:2443","actual_input"],["A213:2442","actual_input"],["B213:2444","actual_input"],["A213:2453","actual_input"],["B213:2455","actual_input"],["A213:2454","actual_input"],["B213:2456","actual_input"],["A213:2459","actual_input"],["B213:2461","actual_input"],["A213:2462","actual_input"],["B213:2464","actual_input"]]}
  "1062": {"sources":[["T213:502","actual_input"],["A213:2521-2522","actual_input"],["B213:2519-2520","actual_input"],["A213:2525-2544","actual_input"],["B213:2523-2542","actual_input"]]}
  "1063": {"sources":[["T213:502","actual_input"],["A213:2566-2567","actual_input"],["B213:2562-2563","actual_input"],["A213:2570-2599","actual_input"],["B213:2566-2595","actual_input"]]}
  "1064": {"sources":[["T213:519","actual_input"],["A213:2836-2841","actual_input"],["B213:2820-2825","actual_input"],["A213:2856-2875","actual_input"],["B213:2840-2859","actual_input"],["A213:2891-2896","actual_input"],["B213:2875-2880","actual_input"],["A213:2905-2913","actual_input"],["B213:2889-2897","actual_input"]]}
  "1065": {"sources":[["T213:519","actual_input"],["A213:2956-2963","actual_input"],["B213:2936-2943","actual_input"]]}
  "1066": {"sources":[["T213:482","actual_input"],["T213:523","actual_input"],["A213:2969-2973","actual_input"],["B213:2947-2951","actual_input"]]}
  "1067": {"sources":[["T213:482","actual_input"],["T213:523","actual_input"],["A213:2979-2981","actual_input"],["B213:2955-2957","actual_input"],["A213:2987-2995","actual_input"],["B213:2963-2971","actual_input"]]}
  "1069": {"sources":[["I213:143-145","actual_input"]]}
  "1074": {"sources":[["I213:147-160","actual_input"],["D211:8-10","actual_input"],["D211:15-16","actual_input"],["D213:1779-1799","actual_input"],["E213:1500-1511","actual_input"],["D206:7","actual_input"],["D206:8","actual_input"],["D206:10","actual_input"],["D206:11","actual_input"],["D206:13","actual_input"],["D206:24","actual_input"],["D206:25","actual_input"],["D210:8","actual_input"],["D210:9","actual_input"],["D210:11","actual_input"],["D210:12","actual_input"],["D210:13","actual_input"],["D210:15","actual_input"],["D210:16","actual_input"],["D211:8","actual_input"],["D211:9","actual_input"],["D211:10","actual_input"],["D211:12","actual_input"],["D211:13","actual_input"],["D211:15","actual_input"],["D211:16","actual_input"],["D212:7","actual_input"],["D212:8","actual_input"],["D212:10","actual_input"],["D212:11","actual_input"],["D212:12","actual_input"],["D212:14","actual_input"],["D212:15","actual_input"]]}
  "1078": {"sources":[["D213:1781","actual_input"],["D213:1580","actual_input"],["AD206:30-35","actual_input"],["AD206:11","actual_input"],["AD206:12","actual_input"],["AD206:11-12","actual_input"],["AD206:82","actual_input"]]}
  "1079": {"sources":[["E213:1508","actual_input"],["E213:1121","actual_input"],["AD206:30-35","actual_input"],["AD206:11","actual_input"],["AD206:12","actual_input"],["AD206:11-12","actual_input"],["AD206:82","actual_input"]]}
  "1080": {"sources":[["D213:1784","actual_input"],["D213:1583","actual_input"],["AD210:31-36","actual_input"],["AD210:11","actual_input"],["AD210:12","actual_input"],["AD210:11-12","actual_input"],["AD210:86","actual_input"]]}
  "1081": {"sources":[["E213:1511","actual_input"],["E213:1124","actual_input"],["AD210:31-36","actual_input"],["AD210:11","actual_input"],["AD210:12","actual_input"],["AD210:11-12","actual_input"],["AD210:86","actual_input"]]}
  "1082": {"sources":[["D213:1787","actual_input"],["D213:1586","actual_input"],["AD211:32-37","actual_input"],["AD211:11","actual_input"],["AD211:12","actual_input"],["AD211:11-12","actual_input"],["AD211:88","actual_input"]]}
  "1083": {"sources":[["E213:1502","actual_input"],["E213:1115","actual_input"],["AD211:32-37","actual_input"],["AD211:11","actual_input"],["AD211:12","actual_input"],["AD211:11-12","actual_input"],["AD211:88","actual_input"]]}
  "1084": {"sources":[["D213:1790","actual_input"],["D213:1589","actual_input"],["AD212:33-38","actual_input"],["AD212:11","actual_input"],["AD212:12","actual_input"],["AD212:11-12","actual_input"],["AD212:90","actual_input"]]}
  "1085": {"sources":[["E213:1505","actual_input"],["E213:1118","actual_input"],["AD212:33-38","actual_input"],["AD212:11","actual_input"],["AD212:12","actual_input"],["AD212:11-12","actual_input"],["AD212:90","actual_input"]]}
  "1091": {"sources":[["EC206:4","actual_input"],["X206:2","actual_input"],["Y206:3","actual_input"],["I206:16","actual_input"],["LC206:4","actual_input"],["Z206:2","actual_input"],["I206:383","actual_input"],["AD206:468","actual_input"]]}
  "1092": {"sources":[["EC210:4","actual_input"],["X210:2","actual_input"],["Y210:3","actual_input"],["I210:17","actual_input"],["LC210:4","actual_input"],["Z210:2","actual_input"],["I210:409","actual_input"],["AD210:498","actual_input"]]}
  "1093": {"sources":[["EC211:4","actual_input"],["X211:2","actual_input"],["Y211:3","actual_input"],["I211:19","actual_input"],["LC211:4","actual_input"],["Z211:2","actual_input"],["I211:356","actual_input"],["AD211:447","actual_input"]]}
  "1094": {"sources":[["EC212:4","actual_input"],["X212:2","actual_input"],["Y212:3","actual_input"],["I212:19","actual_input"],["LC212:4","actual_input"],["Z212:2","actual_input"],["I212:386","actual_input"],["AD212:479","actual_input"]]}
  "1096": {"sources":[["I213:147-151","actual_input"],["I206:383","actual_input"],["I210:409","actual_input"],["I211:356","actual_input"],["I212:386","actual_input"],["AD206:468","actual_input"],["AD210:498","actual_input"],["AD211:447","actual_input"],["AD212:479","actual_input"],["I210:242-381","actual_input"],["I211:196-339","actual_input"],["I212:206-353","actual_input"],["I213:186-337","actual_input"],["D213:1791-1799","actual_input"],["D206:7","actual_input"],["D206:8","actual_input"],["D206:10","actual_input"],["D206:11","actual_input"],["D206:13","actual_input"],["D206:24","actual_input"],["D206:25","actual_input"],["D210:8","actual_input"],["D210:9","actual_input"],["D210:11","actual_input"],["D210:12","actual_input"],["D210:13","actual_input"],["D210:15","actual_input"],["D210:16","actual_input"],["D211:8","actual_input"],["D211:9","actual_input"],["D211:10","actual_input"],["D211:12","actual_input"],["D211:13","actual_input"],["D211:15","actual_input"],["D211:16","actual_input"],["D212:7","actual_input"],["D212:8","actual_input"],["D212:10","actual_input"],["D212:11","actual_input"],["D212:12","actual_input"],["D212:14","actual_input"],["D212:15","actual_input"]]}
  "1098": {"sources":[["D206:624-625","actual_input"],["I206:318-319","actual_input"],["AD206:403-404","actual_input"],["D210:184","actual_input"],["D211:193-194","actual_input"],["D212:496-497","actual_input"],["E213:1512-1513","actual_input"],["I213:147-160","actual_input"]]}
  "1103": {"sources":[["MAP:116","actual_input"],["MAP:137","actual_input"],["A213:2962-2963","actual_input"],["B213:2942-2943","actual_input"],["A213:3065","actual_input"],["B213:2991","actual_input"],["E213:1345","actual_input"],["E213:1375","actual_input"],["D213:1976","actual_input"],["I213:170","actual_input"]]}
  "1105": {"sources":[["C283:366-375","actual_input"],["A213:2997-2999","actual_input"],["A213:3001-3072","actual_input"],["B213:2973-3054","actual_input"],["E213:1324-1352","actual_input"],["E213:1354-1382","actual_input"],["D213:1976","actual_input"],["I213:116","actual_input"],["I213:170","actual_input"],["A213:3051","actual_input"],["B213:3025","actual_input"],["A213:3052","actual_input"],["B213:3034","actual_input"],["A213:3054","actual_input"],["B213:3052","actual_input"]]}
  "1110": {"sources":[["MAP:54","actual_input"],["A213:1608","actual_input"],["B213:1607","actual_input"],["A213:2418","actual_input"],["B213:2420","actual_input"],["I213:172","actual_input"]]}
  "1114": {"sources":[["I213:172","actual_input"],["M213:257-264","actual_input"],["T213:527-534","actual_input"],["A213:2996","actual_input"],["B213:2972","actual_input"],["A213:1614-2398","actual_input"],["B213:1618-2402","actual_input"],["A213:2402-2462","actual_input"],["B213:2404-2464","actual_input"],["A213:2466-2507","actual_input"],["B213:2466-2507","actual_input"],["A213:2511-2552","actual_input"],["B213:2509-2550","actual_input"],["A213:2556-2607","actual_input"],["B213:2552-2603","actual_input"]]}
  "1115": {"sources":[["I213:172","actual_input"],["M213:257-264","actual_input"],["T213:527-534","actual_input"],["A213:2996","actual_input"],["B213:2972","actual_input"],["A213:2611-2640","actual_input"],["B213:2605-2634","actual_input"],["A213:2644-2673","actual_input"],["B213:2636-2665","actual_input"],["A213:2677-2706","actual_input"],["B213:2667-2696","actual_input"],["A213:2710-2761","actual_input"],["B213:2698-2749","actual_input"],["A213:2765-2810","actual_input"],["B213:2751-2796","actual_input"],["A213:2814-2913","actual_input"],["B213:2798-2897","actual_input"],["A213:2917-2946","actual_input"],["B213:2899-2928","actual_input"],["A213:2950-2963","actual_input"],["B213:2930-2943","actual_input"]]}
  "1116": {"sources":[["I213:172","actual_input"],["M213:257-264","actual_input"],["T213:527-534","actual_input"],["A213:2996","actual_input"],["B213:2972","actual_input"],["A213:2967-2973","actual_input"],["B213:2945-2951","actual_input"],["A213:2977-2995","actual_input"],["B213:2953-2971","actual_input"]]}
  "1117": {"sources":[["I213:172","actual_input"],["A213:2996","actual_input"],["B213:2972","actual_input"],["M213:257-264","actual_input"],["T213:527-534","actual_input"],["A213:1614-2398","actual_input"],["B213:1618-2402","actual_input"],["A213:2402-2462","actual_input"],["B213:2404-2464","actual_input"],["A213:2466-2507","actual_input"],["B213:2466-2507","actual_input"],["A213:2511-2552","actual_input"],["B213:2509-2550","actual_input"],["A213:2556-2607","actual_input"],["B213:2552-2603","actual_input"],["A213:2611-2640","actual_input"],["B213:2605-2634","actual_input"],["A213:2644-2673","actual_input"],["B213:2636-2665","actual_input"],["A213:2677-2706","actual_input"],["B213:2667-2696","actual_input"],["A213:2710-2761","actual_input"],["B213:2698-2749","actual_input"],["A213:2765-2810","actual_input"],["B213:2751-2796","actual_input"],["A213:2814-2913","actual_input"],["B213:2798-2897","actual_input"],["A213:2917-2946","actual_input"],["B213:2899-2928","actual_input"],["A213:2950-2963","actual_input"],["B213:2930-2943","actual_input"],["A213:2967-2973","actual_input"],["B213:2945-2951","actual_input"],["A213:2977-2995","actual_input"],["B213:2953-2971","actual_input"]]}
  "1119": {"sources":[["M213:257-264","actual_input"],["T213:527-534","actual_input"],["A213:2996-2997","actual_input"],["B213:2972-2973","actual_input"],["I213:124","actual_input"],["I213:172","actual_input"]]}
  "1124": {"sources":[["D213:1976","actual_input"],["I213:174","actual_input"]]}
  "1128": {"sources":[["D213:1976","actual_input"],["A213:2609","actual_input"],["B213:2604","actual_input"]]}
  "1129": {"sources":[["D213:1976","actual_input"],["A213:2642","actual_input"],["B213:2635","actual_input"]]}
  "1130": {"sources":[["D213:1976","actual_input"],["A213:2708","actual_input"],["B213:2697","actual_input"]]}
  "1131": {"sources":[["D213:1976","actual_input"],["A213:2763","actual_input"],["B213:2750","actual_input"]]}
  "1132": {"sources":[["D213:1976","actual_input"],["A213:2915","actual_input"],["B213:2898","actual_input"]]}
  "1133": {"sources":[["D213:1976","actual_input"],["A213:2812","actual_input"],["B213:2797","actual_input"]]}
  "1134": {"sources":[["D213:1976","actual_input"],["A213:2948","actual_input"],["B213:2929","actual_input"]]}
  "1136": {"sources":[["D213:1976","actual_input"],["A213:2400","actual_input"],["B213:2403","actual_input"],["A213:2812","actual_input"],["B213:2797","actual_input"],["A213:2948","actual_input"],["B213:2929","actual_input"],["I213:174","actual_input"],["I213:180","actual_input"]]}
  "1141": {"sources":[["I213:162-166","actual_input"],["I213:178-186","actual_input"],["I213:186-337","actual_input"],["I213:339","actual_input"],["D213:1775-1778","actual_input"],["D213:1801-1948","actual_input"],["D213:1962-1976","actual_input"]]}
  "1143": {"sources":[["I213:162-166","actual_input"],["T213:542-552","actual_input"],["T213:554-561","actual_input"],["T213:567-576","actual_input"],["BD:153-155","actual_input"],["D213:1968-1975","actual_input"]]}
  "1145": {"sources":[["I213:178-186","actual_input"],["I213:328-337","actual_input"],["D213:1775-1778","actual_input"],["D213:1976","actual_input"]]}
  "1147": {"sources":[["I213:147-149","actual_input"],["I213:178-182","actual_input"],["D213:1962-1976","actual_input"],["C283:425-429","actual_input"]]}
  "1149": {"sources":[["HT:8-15","actual_input"],["HL:125-132","actual_input"],["HL:157-162","actual_input"],["HL:279-284","actual_input"],["TM:123","actual_input"],["PID:338","actual_input"],["I213:180","actual_input"]]}
  "1154": {"sources":[["CONV:6","actual_input"],["PRO:69-76","actual_input"],["WO:515-610","actual_input"]]}
  "1158": {"sources":[["PRO:49-69","actual_input"],["C283:433-444","actual_input"]]}
  "1159": {"sources":[["PRO:49-69","actual_input"],["C283:433-444","actual_input"]]}
  "1160": {"sources":[["PRO:49-69","actual_input"],["C283:433-444","actual_input"]]}
  "1161": {"sources":[["PRO:49-69","actual_input"],["C283:433-444","actual_input"]]}
  "1162": {"sources":[["PRO:49-69","actual_input"],["C283:433-444","actual_input"]]}
  "1163": {"sources":[["PRO:49-69","actual_input"],["C283:433-444","actual_input"]]}
  "1165": {"sources":[["PRO:49-69","actual_input"],["I213:128","actual_input"],["I213:143-151","actual_input"],["C283:433-444","actual_input"]]}
  "1167": {"sources":[["PRO:18-69","actual_input"],["PRO:73-91","actual_input"],["PRO:92-117","actual_input"]]}
  "1169": {"sources":[["CONV:6","actual_input"],["PRO:34-41","actual_input"],["PRO:56-66","actual_input"]]}
  "1170": {"sources":[["CONV:6","actual_input"]]}
  "1172": {"sources":[["PRO:18-33","actual_input"],["I213:130-140","actual_input"],["E213:1241-1248","actual_input"],["MAP:153-157","actual_input"],["E213:1251-1258","actual_input"],["CH:120-124","actual_input"],["E213:1261-1268","actual_input"],["MAP:68-72","actual_input"],["E213:1271-1277","actual_input"],["MAP:121-124","actual_input"],["E213:1280-1286","actual_input"],["MAP:125-128","actual_input"],["E213:1289-1294","actual_input"],["MAP:132-134","actual_input"]]}
  "1176": {"sources":[["HL:172-181","navigation"],["HL:176-180","actual_input"]]}
  "1177": {"sources":[["HL:220-229","navigation"],["HL:223-225","actual_input"]]}
  "1178": {"sources":[["HL:123-132","navigation"],["HL:129-131","actual_input"]]}
  "1179": {"sources":[["HL:155-162","navigation"],["HL:158-160","actual_input"]]}
  "1180": {"sources":[["HL:263-267","navigation"],["HL:266-266","actual_input"]]}
  "1181": {"sources":[["HL:277-284","navigation"],["HL:280-283","actual_input"]]}
  "1183": {"sources":[["OPT:41","actual_input"],["DOPT:41","actual_input"],["HOPT:40","actual_input"],["PAN:79","actual_input"],["DPAN:79","actual_input"],["HPAN:79","actual_input"],["PRO:34-48","actual_input"]]}
  "1188": {"sources":[["G00213:207","actual_input"],["G00213:208","actual_input"],["X213:208","actual_input"],["X213:209","actual_input"],["RET:40-56","actual_input"],["WO:515-610","actual_input"]]}
  "1190": {"sources":[["RET:40-56","actual_input"],["I213:84-103","actual_input"],["C283:468-475","actual_input"]]}
  "1192": {"sources":[["RET:1-79","actual_input"]]}
  "1194": {"sources":[["RET:73-77","actual_input"]]}
  "1196": {"sources":[["I213:26-41","actual_input"],["WO:515-610","actual_input"]]}
---

# 第 214 批合同 · hlist 节点的挂接、迁移与摘除

同一节点从单指针表头进入链，整链迁到另一表头，再经节点保存的前驱槽摘除。本合同要求读者在每个有效检查点能回答三个问题：从哪一个头能到达它；其 pprev 指向哪一个实际可写的槽；摘除后哪两个字段被重新初始化。定时器队列和 PID 成员变更分别给出真实调用点。所有输入都是单写者、有限、有效对象的符号夹具。

## 授权、前序原件与同轮发令


Owner 在 X16 原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415 恢复 211–215，承接节奏轮 01a277b3-3e3d-7212-8fe0-8889d75dea13。工作令第 30、31 条、Owner 现行决定及 MA 1.1-r10.359 生效。X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）唯一协调、采纳、发表。设计本人实读 28 项共 13 段，最后一段到 FULL-RULES.md L572，缺口零。仅现有订阅，后台认证 UNATTESTED。

213 的 283 号合同、212 裁定及检查点同在 lead c65c97b5e1a8，按原提交重取三件。EXEC-73（01a28e1c-d423-7c00-af14-65f2901bced6，gpt-6.2-sol / max）19:43:51 亲取首 G00。执行 ec37b2660cd3 的直接父 3c125777367a。上海 20:00:38 X16 核执行 G04，20:01:25 原作者另行 G04，20:01:56 停笔。两个通道的六件活动 Contents、固定 Contents 和 API Blob 均有可解正文，各与实际 Git、冻结件同字节。[213 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7866358863) [作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7866659820)

| 213 冻结原件 | 字节 | LF | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | --- | --- | --- |
| M213 · MANIFEST.md | 32517 | 289 | 7afe3afc38c6 | 39da041bb154 |
| T213 · kernel-cdev-range-map.md | 77976 | 578 | 679f977359fc | 27fb92938f75 |
| A213 · facts-and-boundaries.yaml | 429576 | 3072 | f7b45f750652 | 8af01894f93a |
| B213 · kernel-cdev-range-map-paths.dot | 441944 | 3055 | 34d7273b3e78 | 71a1f230624a |
| D213 · deferred-findings.yaml | 586728 | 1976 | 9353dd80a875 | f3fd0791c6dc |
| E213 · evidence.md | 421820 | 1620 | 48bdf9dbfa88 | f051ae49f179 |

REVIEW-213（01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，gpt-6.2-astra / max，UNATTESTED）在上海 20:23:32 签署 I213，339 行，SHA-256 短 12 为 ca7d5728b991。X16 已采纳。213 有界技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。作者及独审 P6 各 6/6/0。本合同与该裁定、该检查点由 X16 同次发表。发表后用实际新提交重取三件，从全字节定位 I213 的唯一嵌入区和行偏移；尚无该 lead 提交号。[同轮裁定原件](reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md) [同轮检查点](checkpoints/2026-12-19-cdev-range-map213-reviewed-hlist-membership214.md)

284 设计时 2/5、X16=12、换代 12/20。213 裁定、检查点及 284 同次发表且 G04 后才计 3/5、X16=13、13/20。214 无五批暂停，须等三件回读及 X16 另行实派。当前 214 作者、独审均未指派，业务写者为零，首 G00 未取，结果目录未建。215 裁定及 216 合同回读后为 5/5、X16=15、15/20，停在 216 作者派发前。若工作仍在进行，220、240、260、280 批收尾回读后交接，每五批暂停；300 或提前完成全部分析即停。历史 C12=9、C13=1、X14=22、X15=10。

在固定 lead c65c97b5e1a8 本主线目录的 219 个直接子级 *-contract.md 正文按整词检查，hlist_add_head、hlist_add_to_head 仅命中 155 号 L89 的桶内入队。hlist_add_to_behind、hlist_move_list、hlist_del_init、__hlist_del、hlist_unhashed、hlist_is_singular_node 均为零。155 已交付桶选择、定时器标志及最近到期值。284 只沿既有挂接调用看嵌入节点、前驱槽和同一组有效快照，再接入 PID 摘除调用处的实参。

## 固定版本、对象和符号夹具


读取 time@a039d9803ade 的 hash_list_types.h 两个结构和 typedef。HList_hdr_s.first 与 HList_s.next 各存 HList_s *，HList_s.pprev 存 HList_s **。定义表头 H、J、K 与节点 A、B、C、D、U，身份各异且在整个夹具中有效。把 &H.first、&A.next 这样的槽地址，槽内 HList_s * 值，pprev 自身的存储位置，及 *n->pprev 写入的目的分开列出。用 NULL 和有类型的符号地址，避免把字段名当作对象地址。

辨认 hash_list.c L1–2 的定义开关和头内条件，记录 hlist_empty/hlist_add_head/hlist_add_behind 各自的别名与实际函数体。普通读写、READ_ONCE/WRITE_ONCE 的原语与展开位置分别留据。仅按单写者普通值逐次解释，真实处理器并行、定时器到期、PID 其他步骤和调度均在本批静态证明之外。

S0 夹具给三表头、五结点的相关指针字段均已含已知 NULL。随后分别用 INIT_HLIST_HEAD 初始化 H/J/K、用 INIT_HLIST_NODE 初始化 A/B/C/D/U。把初始化输入和真实执行的赋值分列，已知同值写照记。S1–S6 连续；每个 W/C 从表列快照独立复制并保留引用拓扑。迁入头已空，头地址互异，每次挂入均取已初始化的脱链节点，每次指定 prev 均为有效链内结点。

| 快照 | 从前态发起的有效调用 | 要回读的字段或条件 |
| --- | --- | --- |
| S0 | 三个头、五个节点按上段初始化 | 宏与函数入口、每次已知同值写 |
| S1 | hlist_add_head(A,H) | 空头、无旧首节点、A 的两个槽 |
| S2 | hlist_add_behind(B,A) | 插入点原后继和写后的条件 |
| S3 | hlist_add_head(C,H) | 非空头，旧首节点的 pprev |
| S4 | hlist_move_list(H,J) | 两个头及实际首节点，内层链接 |
| S5 | hlist_add_behind(D,C) | 非末节点后插，与 S2 的带条件写分列 |
| S6 | hlist_move_list(H,K) | 空源与空目标，已知同值写和未到达的首节点修正 |

在每个操作返回边界按 H/J/K 各自 first 正向列到 NULL，记录顺序、所属头、成员个数、无重复、每个可达节点的 pprev 和其所指槽当前存入的指针。对所有五个节点记录 next/pprev，对脱链正常态记录 hlist_unhashed。字段写入次序保持源码顺序；仅在操作返回点要求整链关系成立。文本枚举中间写的变化，不在中途假设完整关系。

W01–W08 各直接进入 hlist_del_init(n)，表内字母是新副本相应节点的地址。输出每个内部调用有类型的实参和返回（int、void），原 if 中实际谓词与分支，保存的 next、pprev，改写的真实槽及写序，摘除后两字段和三头链。对 guard 未取分支保留未求值原因；判断 pprev 是否 NULL 与能否从特定头走到该节点分列。求值实际值与用于证明调用入口的证据分列。

| 案 | 独立输入 | 复核焦点 |
| --- | --- | --- |
| W01 | S0, U | 初始化后未挂接 |
| W02 | S1, A | 唯一节点 |
| W03 | S2, B | 有前驱的尾节点 |
| W04 | S3, C | 非空链首，有后继 |
| W05 | S3, A | 链中间两个相邻槽 |
| W06 | S4, C | 迁移后接在新表头 |
| W07 | S5, A | 插入新邻居后的前驱槽 |
| W08 | S5, C | 刚在其后插入的节点及新表头 |

C01 从 S5 复制后对 A 连续两次 hlist_del_init，中间状态是第二次输入。按两次 fixture_entry 记，分别保留内部调用及返回。C02 从 S5 另取副本，将 J 迁到空 K。对迁移前后 C 和 B 各对 J、K 调 hlist_is_singular_node，分列两个子式实测及短路；并在 S1 对 A/H、A/J 单独复核。在 C02 两时点对 J、K 各调 hlist_empty，注明读取了哪个头字段、返回类型为 int。C03 把 timer->entry / base->vectors+idx 对应到 S1 的 A/H，只截取 TM L123；把 task->pid_links[type] 对应到 W05 的 A，只截取 PID L338。两案例保持不同所属容器，记录边界前的实参、目标槽和函数返回，嵌入成员的地址不可替换成外层结构地址。

## 两份图、逐次动作和静态判读


两份图各自从固定定义推导。A 用具名 YAML 节点、真实有向邻接和 case/edge 数值记录。B 用 DOT 真箭头、方向和 edge_id，边上放八案可独立解析的属性。分别保留 S/W/C 的实际入口、内部调用、内返、顶返、测试、实读、实写和未达标记，区分 void 归去、未返回、类型化 NULL 和不适用。每次实写按可比同值、可比异值、旧值未指定、首次赋值四列或给完全等价的显式分母。局部新变量初始化与结构槽改写分表；动作编号、实际目标别名、字段类型、前后值均可复开。

| 边 | 原点 → 终点 | 该边唯一负责的 W 事件段 |
| --- | --- | --- |
| E1 | ENTRY → GUARD | 从夹具入口到调用 hlist_unhashed、读取 pprev、内部 int 返回；guard 对结果取反的分支测试交下一边。 |
| E2 | GUARD → VOID | guard 为假，从未挂接出口完成 hlist_del_init 顶层 void 返回。 |
| E3 | GUARD → UNLINK | guard 为真，进入 __hlist_del，依次保存 next、pprev，写 *pprev。到 if(next) 的测试前为止。 |
| E4 | UNLINK → REINIT | if(next) 为假，完成 __hlist_del 内部 void 返回。 |
| E5 | UNLINK → REPAIR | if(next) 为真，完成对后继的 pprev 赋值。 |
| E6 | REPAIR → REINIT | 带后继的 __hlist_del 结束，内部 void 返回。 |
| E7 | REINIT → VOID | 调 INIT_HLIST_NODE，写两个字段，内部 void 返回，随后完成外层 void 返回。 |

每图 6 节点、7 边、1 个终点，8 案共 56 格。每格列源访问、实取次数、已到未取/未到、实取序号、原条件与实参、实际读写槽/值、嵌套返回及顶层返回、连续事件范围。每条真实动作在该案只归一条实取边。另列每案路径、有序访问、全图每边次数、终点、孤点和汇总分母。M/T 从各自实际消费的 result、事件和格行取数。正格、零格、实遍历与各分支总数留待实算。

冻结 A、B 后，E 分开从各图取 W01/W04/W07 的全 7 边，各 21 格；每格包括零次实取和原因。A 由 YAML 物理行和键读值，B 由箭头两端、edge_id 和案属性反解。两份头分别记图整体 bytes/LF/Blob/SHA、取样表键、真实行号与含行尾摘要、字段投影及省略清单。逐格按原序比对两路计算及 E 的两份正文，不得以一份行号或一份汇总代另一份。D 的静态见证若只保留部分步骤，列 omitted_fields 与到实物的键；空数组只用于确证没有实际元素时。

## R211-02 · 冻结导航与 37 处结果引用


I213 的现行决定为继续开放。原 R211-02 的五个消费点和 212 的旧角色已经核实。214 的 D/E 为每个消费点保留旧登记、真实用途、确切字节及本次补正；M/T 摘要另各指向自己的真实输入。历史原件仍取冻结版本。

| 211 消费行 | 旧索引 / 旧窗登记 | 直接消费 | 导航 | 212 登记 / 213 复开 |
| --- | --- | --- | --- | --- |
| A211:48 | A211:35 / A211:34 | DC:108-129 | 无 | E212:1112 / E213:1387 |
| B211:52 | B211:37 / B211:36 | DC:108-129 | 无 | E212:1113 / E213:1388 |
| A211:123 | A211:35 / A211:34 | LT:14 | LT:13-16 | E212:1114 / E213:1389 |
| B211:127 | B211:37 / B211:36 | LT:14 | LT:13-16 | E212:1115 / E213:1390 |
| E211:219 | E211:36 / E211:35 | LT:14 | LT:13-16 | E212:1116 / E213:1391 |

DC 的 dput 完整定义支撑有效空体，LT L14 才给出 anchor 字段所用类型。212 的 A L894 与 B L906 的 navigation[0…3] 各定位 IN L85–141、L143–170、BD L93–97、L292。将八个投影依各自旧索引和窄窗回取，保持 213 修订原词。

旧 E 的 26 个导航关系按消费位置成组列于下表。每个括号数是 E212 该行 reopened_212 内的数组下标；声明字段取 declared。另三处是 E212 L916、L1140、L1167。旧两图每路六案 errno、各 27 格旧样本与 W03/W02 各路七次访问已复开。W04 的 −12 由夹具回调给出再向上传播。保留触发层、传播层及旧字段原词。

| E212 原行 | declared 下标 | E213 对应实录 |
| --- | --- | --- |
| E212:889 | 1, 8, 13 | E213 L1400–1402 |
| E212:890 | 3, 6 | E213 L1403–1404 |
| E212:891 | 4, 12, 16, 19, 25, 28, 32, 34, 36, 40, 42, 44 | E213 L1405–1416 |
| E212:892 | 6, 8, 13 | E213 L1417–1419 |
| E212:893 | 1, 10 | E213 L1420–1421 |
| E212:894 | 3, 13, 17 | E213 L1422–1424 |
| E212:910 | 0 | E213 L1425–1425 |

213 冻结索引把下表 A 的案名键都列 actual_input。各索引来源值、含 LF 案名与 A.result 必须同时开出。表列的 B 是有值的 case 行。索引列指 M/T 自己的 consumption_index 正文条目；造成缺口的是这条关系指向的 A 键。214 分列旧原字、导航和真实字段，不对 B 批量改角色。

| 消费行 / 索引物理行 | 案 | A 案名（定位） | A 有值行 / B 有值行 | 正文所取字段 |
| --- | --- | --- | --- | --- |
| M213 L207 / L136 | W01 | A213 L2608 | A213 L2609 / B213 L2604 | 顶层有类型返回和 out，按八案汇总 |
| M213 L207 / L136 | W02 | A213 L2641 | A213 L2642 / B213 L2635 | 顶层有类型返回和 out，按八案汇总 |
| M213 L207 / L136 | W03 | A213 L2674 | A213 L2675 / B213 L2666 | 顶层有类型返回和 out，按八案汇总 |
| M213 L207 / L136 | W04 | A213 L2707 | A213 L2708 / B213 L2697 | 顶层有类型返回和 out，按八案汇总 |
| M213 L207 / L136 | W05 | A213 L2762 | A213 L2763 / B213 L2750 | 顶层有类型返回和 out，按八案汇总 |
| M213 L207 / L136 | W06 | A213 L2811 | A213 L2812 / B213 L2797 | 顶层有类型返回和 out，按八案汇总 |
| M213 L207 / L136 | W07 | A213 L2914 | A213 L2915 / B213 L2898 | 顶层有类型返回和 out，按八案汇总 |
| M213 L207 / L136 | W08 | A213 L2947 | A213 L2948 / B213 L2929 | 顶层有类型返回和 out，按八案汇总 |
| T213 L482 / L412 | S1 | A213 L2399 | A213 L2400 / B213 L2403 | 跨主号区间、两个数组单元及实插 |
| T213 L482 / L412 | W01 | A213 L2608 | A213 L2609 / B213 L2604 | 旧快照的同号选择/返回 |
| T213 L482 / L412 | W02 | A213 L2641 | A213 L2642 / B213 L2635 | 新快照的同号选择/返回 |
| T213 L482 / L412 | C01 | A213 L2964 | A213 L2965 / B213 L2944 | 保留号、字段写序、早返 |
| T213 L482 / L412 | C02 | A213 L2974 | A213 L2975 / B213 L2952 | 分配空、写序、两层返值 |
| T213 L495 / L419 | S0 | A213 L1611 | A213 L1612 / B213 L1617 | S0 的共同底节点、255 槽、分配和返回 |
| T213 L496 / L420 | S1 | A213 L2399 | A213 L2400 / B213 L2403 | interval、major_span、n、insertion、链及两层返回 |
| T213 L497 / L421 | S2 | A213 L2463 | A213 L2464 / B213 L2465 | interval、major_span、n、insertion、链及两层返回 |
| T213 L498 / L422 | S3 | A213 L2508 | A213 L2509 / B213 L2508 | interval、major_span、n、insertion、链及两层返回 |
| T213 L499 / L423 | S4 | A213 L2553 | A213 L2554 / B213 L2551 | interval、major_span、n、insertion、链及两层返回 |
| T213 L502 / L425 | S3 | A213 L2508 | A213 L2509 / B213 L2508 | 分配、两循环、所选槽和实际写序 |
| T213 L502 / L425 | S4 | A213 L2553 | A213 L2554 / B213 L2551 | 分配、两循环、所选槽和实际写序 |
| T213 L508 / L427 | W01 | A213 L2608 | A213 L2609 / B213 L2604 | entry、bucket、selected、out、top_return、两图实取计数 |
| T213 L509 / L428 | W02 | A213 L2641 | A213 L2642 / B213 L2635 | entry、bucket、selected、out、top_return、两图实取计数 |
| T213 L510 / L429 | W03 | A213 L2674 | A213 L2675 / B213 L2666 | entry、bucket、selected、out、top_return、两图实取计数 |
| T213 L511 / L430 | W04 | A213 L2707 | A213 L2708 / B213 L2697 | entry、bucket、selected、out、top_return、两图实取计数 |
| T213 L512 / L431 | W05 | A213 L2762 | A213 L2763 / B213 L2750 | entry、bucket、selected、out、top_return、两图实取计数 |
| T213 L513 / L432 | W06 | A213 L2811 | A213 L2812 / B213 L2797 | entry、bucket、selected、out、top_return、两图实取计数 |
| T213 L514 / L433 | W07 | A213 L2914 | A213 L2915 / B213 L2898 | entry、bucket、selected、out、top_return、两图实取计数 |
| T213 L515 / L434 | W08 | A213 L2947 | A213 L2948 / B213 L2929 | entry、bucket、selected、out、top_return、两图实取计数 |
| T213 L518 / L436 | W01 | A213 L2608 | A213 L2609 / B213 L2604 | selected 中具体单元、data/返回对象及 out |
| T213 L518 / L436 | W02 | A213 L2641 | A213 L2642 / B213 L2635 | selected 中具体单元、data/返回对象及 out |
| T213 L518 / L436 | W04 | A213 L2707 | A213 L2708 / B213 L2697 | selected 中具体单元、data/返回对象及 out |
| T213 L518 / L436 | W05 | A213 L2762 | A213 L2763 / B213 L2750 | selected 中具体单元、data/返回对象及 out |
| T213 L518 / L436 | W07 | A213 L2914 | A213 L2915 / B213 L2898 | selected 中具体单元、data/返回对象及 out |
| T213 L519 / L437 | W06 | A213 L2811 | A213 L2812 / B213 L2797 | examined 原序、条件短路、触发返回的出口及 out |
| T213 L519 / L437 | W08 | A213 L2947 | A213 L2948 / B213 L2929 | examined 原序、条件短路、触发返回的出口及 out |
| T213 L523 / L439 | C01 | A213 L2964 | A213 L2965 / B213 L2944 | entry、字段前后、未到分支与分层返回 |
| T213 L523 / L439 | C02 | A213 L2974 | A213 L2975 / B213 L2952 | entry、字段前后、未到分支与分层返回 |

W08 的 A 案名单行 L2947 为 7 字节、1 LF、7fba46ff65fe；A 结果 L2948 为 686 字节、1 LF、a750102909ab。T496 取 S1 的两项插入要到 A2400 / B2403。T482 的“跨两主号返回同一嵌入对象”还要 W04、W07 各自的有值结果；五项补正候选与六中两空是 M207 的不同断言。M 的计数先从八案的有类型返回重新计，作者身份/停写及五项候选分别回原笔。

对 T508–515 的 8 案，箭头数由两路各案的九个 E1…E9 原格取回，不从案名或总表猜测；统计关系的原直接引用也留存。A 在给出的连续九行，B 按真实 DOT 边顺序列出九行，头、箭头和属性各有自己的出处。

| 消费 / 案 | A213 E1…E9 | B213 E1…E9（各数是物理行） |
| --- | --- | --- |
| T213 L508 / W01 | L3001–3009 | 2975, 2984, 2993, 3002, 3011, 3020, 3029, 3038, 3047 |
| T213 L509 / W02 | L3010–3018 | 2976, 2985, 2994, 3003, 3012, 3021, 3030, 3039, 3048 |
| T213 L510 / W03 | L3019–3027 | 2977, 2986, 2995, 3004, 3013, 3022, 3031, 3040, 3049 |
| T213 L511 / W04 | L3028–3036 | 2978, 2987, 2996, 3005, 3014, 3023, 3032, 3041, 3050 |
| T213 L512 / W05 | L3037–3045 | 2979, 2988, 2997, 3006, 3015, 3024, 3033, 3042, 3051 |
| T213 L513 / W06 | L3046–3054 | 2980, 2989, 2998, 3007, 3016, 3025, 3034, 3043, 3052 |
| T213 L514 / W07 | L3055–3063 | 2981, 2990, 2999, 3008, 3017, 3026, 3035, 3044, 3053 |
| T213 L515 / W08 | L3064–3072 | 2982, 2991, 3000, 3009, 3018, 3027, 3036, 3045, 3054 |

时序断言须直接打开其事件。下表给出 A、B 实际事件原行，连续段含相应条件/动作的上下文。两图的事件编号相同，物理偏移各自取实际第一条；以下段为需要读取的事件，后继的每个字段另注明其真正取值的窄行。

| 消费与事项 | A213 事件原行 | B213 事件原行 |
| --- | --- | --- |
| T495 · S0 两次分配与分层返回 | 1616, 1617, 1619, 1620, 2396, 2398 | 1620, 1621, 1623, 1624, 2400, 2402 |
| T482/496 · S1 插入和返回 | 2412, 2413, 2441, 2442, 2453, 2454, 2459, 2462 | 2414, 2415, 2443, 2444, 2455, 2456, 2461, 2464 |
| T502 · S3 分配、循环回位、相等长度处两次写 | 2521-2522, 2525-2544 | 2519-2520, 2523-2542 |
| T502 · S4 分配、填充、回位、遍历及选中槽的两次写 | 2566-2567, 2570-2599 | 2562-2563, 2566-2595 |
| T519 · W06 两趟短路、best/out、回调、重取头与退出 | 2836-2841, 2856-2875, 2891-2896, 2905-2913 | 2820-2825, 2840-2859, 2875-2880, 2889-2897 |
| T519 · W08 检查、耗尽与顶层空返回 | 2956-2963 | 2936-2943 |
| T482/523 · C01 两字段、保留号、未入映射、顶返 | 2969-2973 | 2947-2951 |
| T482/523 · C02 两字段、边界、未入循环与内外返回 | 2979-2981, 2987-2995 | 2955-2957, 2963-2971 |

独立判闭须从冻结 M 与 T 各条索引反查，重得 8+29 个键名差错；逐条在本批真实消费的文件/键保存旧角色、修后角色和 A、B 的有值结果、时序或坐标。全部 37 条均能由冻结字节复开，且 211/212 已核历史角色、传播及样本齐全，方可由独审签闭。作者在 D 中仅列补正候选。

## R211-03 · D/E 八个外层日期消费点及六个独立时点


I213 L147–160 续开。四批均有作者冻结层 D、内层具名独审 I、外层采纳 AD。D211 L8、L9 为 EXEC-71 与原生 UUID，L10 为型号，L15–16 仅到日期/时区。213 的 D/E 已复开这三层，但四个 AD 的外层日期和时区没有在相应消费关系指到外层实际字段。八处都须将 date 和 date_timezone 分别绑定各自 AD 的 L11、L12。每组 L11–12 含行尾恰 48 字节、2 LF、04656dda081f。下表列八个不同消费位置及各层原字节；外层署名块和采纳原句各自保留自己的角色。

| 213 冻稿消费 / 它的索引 | 外层 actor 所在窗 | date / date_timezone 的实际来源 | 采纳原句 | 旧原件定位 |
| --- | --- | --- | --- | --- |
| D213 L1781 / L1580 | AD206 L30–35 | AD206 L11 / L12 | AD206 L82 | 70b7e93051d2 · AD206 |
| E213 L1508 / L1121 | AD206 L30–35 | AD206 L11 / L12 | AD206 L82 | 70b7e93051d2 · AD206 |
| D213 L1784 / L1583 | AD210 L31–36 | AD210 L11 / L12 | AD210 L86 | 5e5f8bf45a27 · AD210 |
| E213 L1511 / L1124 | AD210 L31–36 | AD210 L11 / L12 | AD210 L86 | 5e5f8bf45a27 · AD210 |
| D213 L1787 / L1586 | AD211 L32–37 | AD211 L11 / L12 | AD211 L88 | 435d601a7cec · AD211 |
| E213 L1502 / L1115 | AD211 L32–37 | AD211 L11 / L12 | AD211 L88 | 435d601a7cec · AD211 |
| D213 L1790 / L1589 | AD212 L33–38 | AD212 L11 / L12 | AD212 L90 | c65c97b5e1a8 · AD212 |
| E213 L1505 / L1118 | AD212 L33–38 | AD212 L11 / L12 | AD212 L90 | c65c97b5e1a8 · AD212 |

日期原字段只到日。以下上海时间均在 2026-12-19，各时点按实际原件采集。表格的路径别名来自来源表。执行/采纳提交读 Git commit 的 committer 字段（含时区）；X、Y、Z 分别读主线执行 G04、原作者 G04、主线采纳 G04 的独立原回执 at。内层签署时间读 I 的 reviewed_at 及最终署名。要给出原签时刻须有该层实际有时刻的字段。

| 批 / D·I·AD | 作者执行提交 | X 执行 G04 | Y 作者 G04 | I 签署 | 外层提交 | Z 外层 G04 |
| --- | --- | --- | --- | --- | --- | --- |
| 206 | 12:31:29 (EC206:4) | 12:32:18 (X206:2) | 12:33:12 (Y206:3) | 12:52:21 (I206:16) | 13:10:39 (LC206:4) | 13:11:34 (Z206:2) |
| 210 | 17:15:44 (EC210:4) | 17:16:36 (X210:2) | 17:17:27 (Y210:3) | 17:37:23 (I210:17) | 17:52:49 (LC210:4) | 17:53:46 (Z210:2) |
| 211 | 18:16:30 (EC211:4) | 18:17:22 (X211:2) | 18:18:03 (Y211:3) | 18:32:03 (I211:19) | 18:47:07 (LC211:4) | 18:48:07 (Z211:2) |
| 212 | 19:10:38 (EC212:4) | 19:11:30 (X212:2) | 19:12:19 (Y212:3) | 19:26:51 (I212:19) | 19:41:48 (LC212:4) | 19:42:49 (Z212:2) |

I206、I210、I211、I212 的逐字嵌入分别偏移 +85、+89、+91、+93，末签对应为 I206 L383→AD206 L468，I210 L409→AD210 L498，I211 L356→AD211 L447，I212 L386→AD212 L479。I210 的 140 行、I211 的 144 行、I212 的 148 行限定 ID 和当时决定逐个与同版 AD 嵌入相对；I213 的 152 行及末签在实际发令后同法另测。完整复开 early 八项的 40 个冻结字段，包括缺键、显式 null、原值和原键序。D/E 的旧署名与新的签署原时点均分别列出。

R205 两个限定 ID 各只计一次历史已闭。D206 L624、625 为冻结开放；I206 L318、319 的“本次签闭”分别为 86 字节、1 LF、8aa5b77c299b 和 5e783c903696，与 AD206 L403、404 字节一致。D210 L184 两个嵌套对象保存 D206_open/I206_closed，该层无 decision。D211 L193、194 为“本席签闭”，短值 fc1013f7ed12、c2cff3ad8f51。D212 L496、497、E213 L1512、1513 保留后续消费原笔。独审逐笔检查这两个 ID 的每层决定、各层的原作者/独审/采纳人与日期来源、40 字段和四组时间依据；八个 D/E 日期/时区定位均正确、六列时点有独立原据且保留原精度，才可判闭。

## R213-01 · W08 的空返回要由真实取边负责


固定 MAP L116 的 for 条件在 p=NULL 时耗尽，L137 顶层返 kobj_s * NULL。A213 L2962–2963、B213 L2942–2943 为 W08 第 13–14 号实际事件。A213 L3065（79165422a10d）、B213 L2991（fef72e706371）的 E2 格虽覆盖这些事件，第二次 SCAN 到达、全案第 4 实取仍写 top_return=NOT_RETURNED。E213 L1345、1375 的投影分别为 f1cadfa04b02、727e82c1e8c3。D213 L1976 的 W08 结果是正确的 NULL，也引用这两格。

214 在两路旧证补正中为 E2 的实取访问保存顶层返回类型和值。与 W06 的 E6 顶层 NULL、E7 的内部回调返回、E8 的顶层命中及 E9 的重查分别复核。回取 A/B 全 72 格、43 正、29 零、68 实遍历；E 两份 W04/W06/W08 各 27/17/10/39。保留源访问实序、取边序、事件边界、已到未取/未到。独审从两种图独立反解，每个出口依原定义与事件尾定位，在两份样本的头、选中原格、全部正文及 D 引用见证上逐处核同，才可结项。

## R213-02 · 690 笔写入的四种前态


MAP L54 取得 kmalloc 字节；首次写入分配字段前的旧内容未给。冻结 A L1608、B L1607 的字段规范用 equal；A L2418、B L2420 的 S1 第 17 事件写 P(Wide,0).get，前态 UNSPECIFIED_KMALLOC_BYTES，equal=false。局部首次赋值前态 NOT_ASSIGNED。把这两种情况和可比但不同的已知值逐类列出，两图各以实际写入事件为单位。作者保留旧布尔原值及语义投影。

| 每份冻结图的分组 | 可比同值 | 可比异值 | 分配前态未给 | 首次赋值 | 写入总数 |
| --- | --- | --- | --- | --- | --- |
| S | 0 | 562 | 25 | 24 | 611 |
| W | 0 | 29 | 0 | 43 | 72 |
| C | 0 | 4 | 0 | 3 | 7 |
| 全体 | 0 | 595 | 25 | 70 | 690 |

补正保留每路 611/72/7 原写总数。M/T 不能用 0/690 表示“给定旧值时同值比例”，该可比分母为 595，其余 95 须分 25 与 70。D/E 等实际消费处均按旧来源和新证据核对；不可比旧值的写照实计其后值。独审逐图、逐事件重算全部 690 笔，核 A/B 原组表与 M/T 所有汇总，按行重开已知同值/异值及两类不可比写，方可签闭。

## R213-03 · U213-01 的 examined 见证


D213 L1976 在 A、B 两路为 W01/W02/W04/W05/W07 写入 examined=[]，同字段在 W06/W08 却保存完整，各为 10/1 次。下表从两份结果的实际字段独立取回，P(登记名,数组下标) 标识结点，顺序保持实查。

| 案 | A213 结果 / B213 case | 两原件共同的实查次序 | 每路实查数 |
| --- | --- | --- | --- |
| W01 | L2609 / L2604 | P(Wide,1) | 1 |
| W02 | L2642 / L2635 | P(tty_cdev,0) | 1 |
| W04 | L2708 / L2697 | P(console_cdev,0) → P(tty_cdev,0) → P(Alias,0) → P(Wide,1) | 4 |
| W05 | L2763 / L2750 | P(console_cdev,0) → P(tty_cdev,0) → P(Alias,0) | 3 |
| W07 | L2915 / L2898 | P(Wide,0) | 1 |
| W06 | L2812 / L2797 | P(console_cdev,0) → P(tty_cdev,0) → P(Alias,0) → P(Wide,1) → B0 → P(console_cdev,0) → P(tty_cdev,0) → P(Alias,0) → P(Wide,1) → B0 | 10 |
| W08 | L2948 / L2929 | B0 | 1 |

214 D 静态见证须在两路分别填回五案共 10 次实查，或以显式字段说明该见证未投影 examined 并给出准确取回键及原值。五案逐一核查的不只是长度，含 pass、probe、左右端是否求值、rank、顺序；W05 可见先 console、tty，后 Alias。对所有实际消费者同步检查 selected、桶、best/out、有类型顶返、终点、与 S1 及 W06 的关系；保留 U213-01 的 needs_evidence、原授权及运行门。独审回查两路原格/事件/结果与 D/E 用处，完整、省略和实空相互可辨，才可独立签闭该文档项。

## 限定 ID、待证门与历史签闭


D214 从 I213 L186–337 的 152 个唯一限定 ID 开始，保持原序号、原类别、当时原词、原签署人/时间和 X16 采纳层。原件给的 D213 行及 I212 行须分别打开，三项仅由 I213 新开者保留首次出现处。I213 在实发 AD213 的整字节原笔和偏移都须核回。R212-01/02/03 已由 I213 签闭，继续保留当时独审签署；D00-210 已闭，D00-211 余 R211-02/03，D00-212 此次已闭，D00-213 余 R213-01/02/03。D00 分组不重复计 ID。

三项已闭各留其原证。R212-01 两图各 80/53/27/85、两样各 30/19/11/32，八案分别按内层返回和外层接收处理分界。R212-02 原 call=4 与分层 3 次入口、3 次内调、3 次内返、3 次顶返分列。R212-03 的 BD L153–155 围栏和两图的 S3/S5/S7 各三项写、两种初始/登记状态留原出处。五项补正候选不得再给这三项增加计数。

已闭/开放文档/技术待证按时点计。211 冻结 77/3/61，后审 79/4/61。212 冻结 79/4/62，后审 81/5/62。213 冻结继承 148 项，加 U213-01 后 81/5/63=149，作者签闭零。I213 签闭 3、续开 2、新开 3，后审 84/5/63=152。214 作者仍不签闭五项。另登记 MyOS2:214:U214-01，仅一项新的技术待证，预期冻结 84/5/64=153。任何意外证据差异单列给独审，计数由原行和分类得出。

D214 对原 63 项逐 ID 承接 evidence_needed、authorization_needed、reopen_when、static_witnesses、阻断边界及当时判定，用原层原键、缺键/显式 null/值和键序记账；不把旧文档的签闭换算成运行证据。八个早期 ID 是 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02。U213-01 仍需 Owner 对同一构建、配置、装入实例及具体对象另授观察，保留映射 D、B0、probe、cdev/kobj、登记与回调、out 与两趟或分层返回各自的门。

U214-01 只限定本构建中真实 hlist 成员身份和迁移/摘除的观察。静态见证用两图的 S3/S4/S5 和 W04/W06/W07，另保留实际源调用行 TM L123、PID L338。授权门为 Owner 另授明确的同构建、配置、实例与对象观察范围。证据门为能在该实例辨别头、嵌入节点、前驱可写槽、前后链与摘除返回的可信原始记录。对象、阶段和实操范围相符后交独审判定。当前仅记录 needs_evidence，阻断相关运行断言，后续普通固定文本工作可继续。

## 六件成品、来源契约和验收


本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。只许在实际派单后新增下列六件到 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/。源文、旧件、交接和既有远端记录保持原笔。仅 X16 可按工作令发表。设计席本次不建立该目录。

| 件 | 交付检查 |
| --- | --- |
| MANIFEST.md | M。列六件、身份/日期/订阅/可见型号/后台认证、固定源/读取通道、启动原句、P1–P13 矩阵、各时点、P6 三数、写入重试记录。M 的统计另从两冻图和历史原笔独立追实数。 |
| kernel-hlist-membership.md | T。解释真实调用点和限定模型，列输入、连续状态、所有 W/C 的条件与类型、每步对象所属和字段写序、两图结果与反差，逐处指回有值的槽/事件/格子。 |
| facts-and-boundaries.yaml | A。可解析 YAML、有向邻接和独立事件流，给全 56 格、所有实际/未取/未达关系、快照、W 与对照组、读写分类和统计。 |
| kernel-hlist-membership-paths.dot | B。可解析 DOT 原箭头及 edge_id/各案属性，给完整第二套事件/状态/结果，并从 DOT 的真实方向反解核查。 |
| deferred-findings.yaml | D。完整 152 项与 U214-01、五项补正与分别的判闭门、真实所取图行和技术观察门，保留历史每层原签及字段。 |
| evidence.md | E。仅本件放六个 P2 标签和原窗。从两份冻图各取 21 格，列两份源头、物理坐标、规范化字段及正文。与五项补正相关的源索引、样本、签署和日期各按原件重开。 |

六件各有 task_id、track_id、followup_id、record_type、evidence_class、produced_by、authored_by/原生任务、model_per_owner 与可见 CLI/档位/UNATTESTED、实际日期/时区、base_snapshot、版本、inputs_read、status、open_questions。私有留全摘要，公开给短 12。对每件逐一由成品正文物理行/键建立 consumption_index → 版本/路径 → 所取行段 → 字节数/LF/含行尾 SHA。用途 actual_input 或 navigation 要在本件的该处逐点判断，宽窗定位、案名导航、有值记录、事件和格分别登记。两图互为对照，各件自行声明所用的实际版本，若 D/E/M/T 另引同一断言也另记。

P1 扫私有路径、密钥样式及连续 40 位十六进制。P2 实引定义，P3 分支另验。P4 每条否定性断言指到已读配置或有界夹具；P5 外部事实有可解析出处，P7 缺证列 open_questions，包含规则正文 L69。P6 预期 M/T/A/B/D/E 标签 0/0/0/0/0/6，未来作者、独审各自由最终原字节实数。该设计稿 P6=0/0/0。P8 增量恰六件。P9 按协议 1–13 逐条列静态自检：长串、定义及引文、路径、行端、跨件数字、外源、金丝雀、公约与通道、真实符号、补丁、阶段、降级交付、强制锚点。P10 本次为六文档件，P11 第一波可靠性边界，P12 规模与实际覆盖，P13 可见署名和实际用量。完整本地 P9 和项目运行 NOT_RUN。阶段 2 仅读固定文本和普通符号值；项目程序/项目脚本、编译预处理、链接、Graphviz、QEMU、实机、真实 I/O 和安全测试均 NOT_RUN。

M 的 startup_selfcheck_quote 按 CONV L6 的单行原字含标点、加粗和路径复制，并另列 read_channel 与本机固定 Git、归档 Contents/API 的实有通道细节。
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

六个未来 P2 锚点如下。Q1 支撑头插的四个槽写与旧首条件，Q2 支撑后插的前三笔写，Q3 支撑已保存前驱槽的改写及有后继时的第二笔写，Q4 支撑先判断再摘除/初始化，Q5 支撑单节点谓词的两个子式，Q6 支撑换头及有首时的修正。完整定义与引窗分别重取。每标签后紧接原始连续短围栏，保存 TAB、缩进与末 LF。旧 213 六个标签按 E213 L1241/1251/1261/1271/1280/1289 的围栏分别核定，保持前任 P6；本合同无正式标签。

| 窗及定义 | 定义完整窗 | 实引行 | 字节/LF/TAB | SHA-256 短 12 |
| --- | --- | --- | --- | --- |
| Q1 · hlist_add_to_head | HL L172–181 | L176–180 | 149/5/16 | 052861c8a615 |
| Q2 · hlist_add_to_behind | HL L220–229 | L223–225 | 104/3/9 | 37fe573a6958 |
| Q3 · __hlist_del | HL L123–132 | L129–131 | 78/3/10 | 219f09e3e1f0 |
| Q4 · hlist_del_init | HL L155–162 | L158–160 | 73/3/11 | e0d758a9ef30 |
| Q5 · hlist_is_singular_node | HL L263–267 | L266–266 | 56/1/3 | a6d0f193f4f7 |
| Q6 · hlist_move_list | HL L277–284 | L280–283 | 106/4/13 | cff0438ff091 |

P3 从完整 ref 读到提交。refs/remotes/origin/time @ a039d9803ade、refs/remotes/origin/master @ 265f8a5a04cd 的两处完整 Blob 对应相等。refs/heads/master @ e8e60cd19540 是历史配对组，两处分别不同。M 各逐字登记 flags 与 panic 的 time 特征行，以及三个 ref 的逐项 Blob 和原行核对；固定选项与调用差别按当时版本限定。

## 初查、发表、独立回读和停点


X16 在同一真实发行提交纳入 213 的具名裁定、检查点及本合同，按 expected head 发表并亲自 G04。随后方可实派 214。原作者应先完成各自 28 项规约实读，亲自取得新的 G00，核四个直接 ref、旧树、两原 PR 的 head/base/open/原文及所有讨论、reviews、inline 分页至空页、唯一正项/零次负项、锁/写者及结果目录未建。213 的首 G00 546 正/1011 负，发表执行后 547 正/1010 负，仅作历史基线。214 按其实际首读时点另取，失败保留原笔按 63 号恢复。

G01–G03 作者冻结六件，独立自检每件来源、P1、P6、全格、实写分母、历史门和最终成品的真实字节，按实交回。X16 按当时真实执行父提交、独立原稿与唯一回执发表。X16 与原作者各自作 G04，取实际提交/父/树、活动与固定 Contents、API Blob、冻结候选、两 PR 分页到空及历史不动。逐件比 path/size/LF/完整私有 SHA 和 Blob。Contents 两通道任一 encoding=none 或正文不可解时，该通道在当时实际 ref/commit 下单独取相应 raw 正文，保留原元数据与 raw-content-fixed-<i>.raw 或 raw-content-active-<i>.raw（i 按六件次序从 0 起）。核各实际原字节、摘要、Blob、固定 Git 和另一路 API Blob。不能由空 content 补写字节。原作者 G04 后出具本人停笔回执，再交另一实例独审。

63 号为作者、独审、发表者本人必读。write_retry_log 按逻辑操作实际记录 logical_operation、attempt、error_kind、remote_head_before_retry、remote_effect_observed、delay_or_intervening_work、retry_action、final_readback。确无写入重试记 not_needed，保留工具重发现与实际写请求的区别。

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

214 未执行。技术结论上限为 PASS_BOUNDED_SOURCE_MODEL；正式文档有缺口时 RETURN_DOCUMENTATION，其他门已足而完整本地 P9 未跑时正式通过上限 PASS_PENDING_LOCAL。五项待修只有新独审核过原件、补正与全部实际消费，才可分别具名判闭。X16 负责下一停点的实际发表回读及后续派单。

设计署名　MYOS2-LEAD-002-CODEX-DESIGN-214　01a28e42-e5e9-79f2-b699-4da7d97afbea　gpt-6.2-astra / max　UNATTESTED。仅现有订阅。

固定出处见下列别名。I206/I210/I211/I212 链接到公开嵌入载体，正文原件行号按头部给出的偏移定位。I213 在同轮实际发表后核对嵌入位置。

[A211](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml) · [A212](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml) · [A213](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml) · [AD206](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md) · [AD210](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md) · [AD211](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md) · [AD212](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) · [B211](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot) · [B212](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot) · [B213](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot) · [BD](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c) · [C155](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/155-user-timer-wheel-placement-contract.md) · [C283](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md) · [CH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c) · [CONV](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/conventions.md) · [CP212](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md) · [D206](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml) · [D210](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml) · [D211](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml) · [D212](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml) · [D213](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml) · [DC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c) · [DOPT](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake) · [DPAN](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c) · [E211](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md) · [E212](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md) · [E213](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md) · [EC206](https://github.com/08822407d/MyOS2/commit/f0a53e9be8cc) · [EC210](https://github.com/08822407d/MyOS2/commit/70ec23a6e021) · [EC211](https://github.com/08822407d/MyOS2/commit/65bdd0f9361d) · [EC212](https://github.com/08822407d/MyOS2/commit/3c125777367a) · [FS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h) · [HC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.c) · [HL](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h) · [HM](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list_macro.h) · [HOPT](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake) · [HPAN](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c) · [HT](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list_types.h) · [I206](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md) · [I210](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md) · [I211](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md) · [I212](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md) · [I213](reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md) · [IN](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c) · [LC206](https://github.com/08822407d/MyOS2/commit/70b7e93051d2) · [LC210](https://github.com/08822407d/MyOS2/commit/5e5f8bf45a27) · [LC211](https://github.com/08822407d/MyOS2/commit/435d601a7cec) · [LC212](https://github.com/08822407d/MyOS2/commit/c65c97b5e1a8) · [LT](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h) · [M213](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md) · [MAP](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c) · [OPT](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) · [PAN](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) · [PID](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/pid.c) · [PRO](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/tasks/00-gpt-task-protocol-v2.md) · [RET](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md) · [RO](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h) · [T213](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md) · [TD](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/lib_type_declaration.h) · [TM](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/time/timer/timer.c) · [WO](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md)
