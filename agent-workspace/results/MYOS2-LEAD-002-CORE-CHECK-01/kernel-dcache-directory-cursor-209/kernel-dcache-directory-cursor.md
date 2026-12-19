---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209"
batch: 209
record_type: "bounded_analysis_report"
evidence_class: "阶段2固定源码、原始字节、两路普通值与采用原件"
produced_by: "gpt-6.2-sol"
model_per_owner: "gpt-6.2-sol / max"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-69"
author_task_id: "01a28d37-e778-7fe1-a35d-e9b3a0a833b5"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
backend_attestation: "UNATTESTED"
publication_assignment: "MYOS2-A-X16"
date: "2026-12-19"
date_timezone: "Asia/Shanghai"
base_snapshot: "time（分支名）"
source_pin_short12: "a039d9803ade"
lead_release_short12: "e3dbed8061ab"
exec_parent_short12: "00c3e397cfe8"
phase: 2
status: "final"
publication_state: "AUTHOR_FROZEN_PENDING_PUBLICATION"
actual_G04: "PENDING_POST_PUBLICATION"
mainline_acceptance: "PENDING"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
read_channel: "mixed"
read_channel_detail: "本人分段实读、本人首次 GitHub API G00、固定 Git，另回开保存的活动/固定 Contents 和 API Blob"
open_questions: ["三项 R208 补正待具名独审。","U209-01 的同构建、同实例与按序调用仍待另行授权及证据。"]
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md","mykernel/fs/vfs/shmem.c","mykernel/fs/vfs/libfs.c","mykernel/fs/vfs/readdir.c","mykernel/fs/vfs/dcache.c","mykernel/include/linux/fs/dcache.h","mykernel/include/linux/fs/fs.h","mykernel/include/linux/fs/path.h","mykernel/lib/list/double_list.h","mykernel/lib/list/double_list_types.h","mykernel/lib/list/double_list.c","mykernel/include/linux/compiler/myos_debug_option.h","mykernel/include/linux/kernel/asm-generic/rwonce.h","mykernel/include/uapi/linux/stddef.h","mykernel/scripts/options_flags.cmake","mykernel/include/uapi/asm-generic/errno-base.h","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-directory-enumeration-59/directory-enumeration.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-dir-stream-ls-116/dir-stream-ls.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md"]
source_versions: {"C279":{"path":"agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md","commit_short12":"e3dbed8061ab","blob_short12":"287cb6d09dd9","channel":"fixed Git object","sha256_short12":"1e7fba543abe","bytes":71199,"LF":614,"physical_lines":614},"SH":{"path":"mykernel/fs/vfs/shmem.c","commit_short12":"a039d9803ade","blob_short12":"20c907c2f8d7","channel":"fixed Git object","sha256_short12":"3836854e7cc3","bytes":12127,"LF":478,"physical_lines":479},"LIB":{"path":"mykernel/fs/vfs/libfs.c","commit_short12":"a039d9803ade","blob_short12":"42abf318e5f1","channel":"fixed Git object","sha256_short12":"e3f01f1e2668","bytes":6781,"LF":276,"physical_lines":277},"RE":{"path":"mykernel/fs/vfs/readdir.c","commit_short12":"a039d9803ade","blob_short12":"89c17eb48a64","channel":"fixed Git object","sha256_short12":"72ea581b5d26","bytes":4436,"LF":168,"physical_lines":169},"DC":{"path":"mykernel/fs/vfs/dcache.c","commit_short12":"a039d9803ade","blob_short12":"eca8e13627fa","channel":"fixed Git object","sha256_short12":"c6d0e71c1642","bytes":10660,"LF":424,"physical_lines":424},"DC_H":{"path":"mykernel/include/linux/fs/dcache.h","commit_short12":"a039d9803ade","blob_short12":"72fdb5b01968","channel":"fixed Git object","sha256_short12":"9c0b60332c9b","bytes":13463,"LF":415,"physical_lines":416},"FS":{"path":"mykernel/include/linux/fs/fs.h","commit_short12":"a039d9803ade","blob_short12":"fe527991618b","channel":"fixed Git object","sha256_short12":"a05313d1cfc5","bytes":121597,"LF":3508,"physical_lines":3509},"PATH":{"path":"mykernel/include/linux/fs/path.h","commit_short12":"a039d9803ade","blob_short12":"41adf0cc84bb","channel":"fixed Git object","sha256_short12":"e5def209dc91","bytes":544,"LF":25,"physical_lines":26},"LIST":{"path":"mykernel/lib/list/double_list.h","commit_short12":"a039d9803ade","blob_short12":"6e3e1aa8e724","channel":"fixed Git object","sha256_short12":"b6922e81da76","bytes":19400,"LF":694,"physical_lines":695},"HDR":{"path":"mykernel/lib/list/double_list_types.h","commit_short12":"a039d9803ade","blob_short12":"2ef93df3fe63","channel":"fixed Git object","sha256_short12":"d457017a2713","bytes":309,"LF":17,"physical_lines":18},"LIST_C":{"path":"mykernel/lib/list/double_list.c","commit_short12":"a039d9803ade","blob_short12":"3b9ab682a5e3","channel":"fixed Git object","sha256_short12":"555e8cba7a55","bytes":48,"LF":1,"physical_lines":2},"DBG":{"path":"mykernel/include/linux/compiler/myos_debug_option.h","commit_short12":"a039d9803ade","blob_short12":"bae21b81b371","channel":"fixed Git object","sha256_short12":"e2ec4a998830","bytes":359,"LF":18,"physical_lines":19},"ONCE":{"path":"mykernel/include/linux/kernel/asm-generic/rwonce.h","commit_short12":"a039d9803ade","blob_short12":"43007188d892","channel":"fixed Git object","sha256_short12":"91796959785e","bytes":3099,"LF":91,"physical_lines":91},"CONT":{"path":"mykernel/include/uapi/linux/stddef.h","commit_short12":"a039d9803ade","blob_short12":"c183d8b445e6","channel":"fixed Git object","sha256_short12":"b8e9b13ee928","bytes":2064,"LF":59,"physical_lines":59},"TIME_OPT":{"path":"mykernel/scripts/options_flags.cmake","commit_short12":"a039d9803ade","blob_short12":"6019436417ad","channel":"fixed Git object","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"physical_lines":85},"ERR":{"path":"mykernel/include/uapi/asm-generic/errno-base.h","commit_short12":"a039d9803ade","blob_short12":"8705e60aee51","channel":"fixed Git object","sha256_short12":"14ba3fde1b5a","bytes":1665,"LF":42,"physical_lines":42},"A209":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml","channel":"current author candidate","blob_short12":"6d485acc62f4","sha256_short12":"61504d7b21bb","bytes":244908,"LF":1065,"physical_lines":1065},"B209":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot","channel":"current author candidate","blob_short12":"831f98f05dc0","sha256_short12":"48b75b980ce8","bytes":255569,"LF":1066,"physical_lines":1066},"T208":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md","commit_short12":"00c3e397cfe8","blob_short12":"59772867f4a9","channel":"fixed Git object","sha256_short12":"120760ae40b6","bytes":57200,"LF":1777,"physical_lines":1777},"OLD59":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-directory-enumeration-59/directory-enumeration.md","commit_short12":"00c3e397cfe8","blob_short12":"558050cf8a4d","channel":"fixed Git object","sha256_short12":"143297f49ba2","bytes":15232,"LF":109,"physical_lines":109},"OLD116":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-dir-stream-ls-116/dir-stream-ls.md","commit_short12":"00c3e397cfe8","blob_short12":"6329cdc38ff8","channel":"fixed Git object","sha256_short12":"b9a858b13e6f","bytes":16051,"LF":122,"physical_lines":122},"AD208":{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md","commit_short12":"e3dbed8061ab","blob_short12":"dea239f9cca0","channel":"fixed Git object","sha256_short12":"a23cde6b624c","bytes":54606,"LF":484,"physical_lines":484},"AD207":{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md","commit_short12":"f29e226b2445","blob_short12":"3056d3feb7d0","channel":"fixed Git object","sha256_short12":"cee02cbdfbc7","bytes":38266,"LF":408,"physical_lines":408}}
source_ranges:
  C279:
  - {"source":"C279","lines":[488,494],"sha256_short12":"7fcc722a164d","bytes":5638,"LF":7,"physical_lines":7,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"C279","lines":[498,498],"sha256_short12":"5001ceeb04ee","bytes":1846,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"C279","lines":[502,515],"sha256_short12":"909769d4a100","bytes":2160,"LF":14,"physical_lines":14,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"C279","lines":[519,521],"sha256_short12":"d5c8ecbc5454","bytes":3393,"LF":3,"physical_lines":3,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"C279","lines":[523,544],"sha256_short12":"4369669e4833","bytes":3349,"LF":22,"physical_lines":22,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  SH:
  - {"source":"SH","lines":[147,152],"sha256_short12":"00d0581773b6","bytes":214,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"SH","lines":[147,152],"sha256_short12":"00d0581773b6","bytes":214,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"SH","lines":[151,151],"sha256_short12":"7b9bfe6e83bf","bytes":42,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"SH","lines":[154,156],"sha256_short12":"92eb35787110","bytes":47,"LF":3,"physical_lines":3,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"SH","lines":[185,195],"sha256_short12":"d63f9a092993","bytes":315,"LF":11,"physical_lines":11,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"SH","lines":[185,195],"sha256_short12":"d63f9a092993","bytes":315,"LF":11,"physical_lines":11,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"SH","lines":[204,205],"sha256_short12":"2a51241d3717","bytes":69,"LF":2,"physical_lines":2,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"SH","lines":[204,205],"sha256_short12":"2a51241d3717","bytes":69,"LF":2,"physical_lines":2,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"SH","lines":[210,210],"sha256_short12":"cfb9269a4f71","bytes":53,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"SH","lines":[210,210],"sha256_short12":"cfb9269a4f71","bytes":53,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文中的实际来源"}
  LIB:
  - {"source":"LIB","lines":[130,135],"sha256_short12":"e90cf4348e25","bytes":156,"LF":6,"physical_lines":6,"kind":"navigation","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[130,135],"sha256_short12":"e90cf4348e25","bytes":156,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"LIB","lines":[130,141],"sha256_short12":"35f435deb51a","bytes":250,"LF":12,"physical_lines":12,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIB","lines":[132,134],"sha256_short12":"723d1515cd96","bytes":102,"LF":3,"physical_lines":3,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[137,141],"sha256_short12":"564adf4167e5","bytes":93,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[137,141],"sha256_short12":"564adf4167e5","bytes":93,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"LIB","lines":[139,140],"sha256_short12":"75b7ecd1fb82","bytes":38,"LF":2,"physical_lines":2,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[152,179],"sha256_short12":"777466363f62","bytes":699,"LF":28,"physical_lines":28,"kind":"navigation","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[154,155],"sha256_short12":"e4be92d81e77","bytes":57,"LF":2,"physical_lines":2,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[158,167],"sha256_short12":"bd7c11b3e95e","bytes":284,"LF":10,"physical_lines":10,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[159,167],"sha256_short12":"c65a3c29aeda","bytes":267,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIB","lines":[178,178],"sha256_short12":"1b33cddd1e09","bytes":15,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[229,233],"sha256_short12":"5153592e13a8","bytes":128,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[229,259],"sha256_short12":"28ee823b9a83","bytes":653,"LF":31,"physical_lines":31,"kind":"navigation","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[229,259],"sha256_short12":"28ee823b9a83","bytes":653,"LF":31,"physical_lines":31,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"LIB","lines":[235,243],"sha256_short12":"84512a8f6bc6","bytes":203,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[235,258],"sha256_short12":"7d7212dc19fa","bytes":522,"LF":24,"physical_lines":24,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIB","lines":[245,251],"sha256_short12":"2b6324b3e41f","bytes":189,"LF":7,"physical_lines":7,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIB","lines":[245,256],"sha256_short12":"2fa16ca52ade","bytes":306,"LF":12,"physical_lines":12,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[258,258],"sha256_short12":"cf397231e2af","bytes":11,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[266,273],"sha256_short12":"7df062f4326f","bytes":226,"LF":8,"physical_lines":8,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIB","lines":[266,273],"sha256_short12":"7df062f4326f","bytes":226,"LF":8,"physical_lines":8,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIB","lines":[267,267],"sha256_short12":"1af297b538fe","bytes":28,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"LIB","lines":[268,268],"sha256_short12":"27986db426fd","bytes":31,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"LIB","lines":[269,269],"sha256_short12":"397d085847ac","bytes":31,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"LIB","lines":[270,270],"sha256_short12":"c854a2cadcd9","bytes":29,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"LIB","lines":[271,271],"sha256_short12":"6b243d05792f","bytes":35,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  RE:
  - {"source":"RE","lines":[38,52],"sha256_short12":"68320f9e15ba","bytes":274,"LF":15,"physical_lines":15,"kind":"navigation","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"RE","lines":[38,52],"sha256_short12":"68320f9e15ba","bytes":274,"LF":15,"physical_lines":15,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"RE","lines":[40,41],"sha256_short12":"0cb457b7b3c1","bytes":43,"LF":2,"physical_lines":2,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"RE","lines":[42,48],"sha256_short12":"ec4044296b2b","bytes":161,"LF":7,"physical_lines":7,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"RE","lines":[42,51],"sha256_short12":"96d9200039a5","bytes":180,"LF":10,"physical_lines":10,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"RE","lines":[51,51],"sha256_short12":"f36a1378e632","bytes":13,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"RE","lines":[148,153],"sha256_short12":"8ad8c0266427","bytes":183,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"RE","lines":[148,153],"sha256_short12":"8ad8c0266427","bytes":183,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"正文中的实际来源"}
  DC:
  - {"source":"DC","lines":[108,129],"sha256_short12":"de833f38c210","bytes":399,"LF":22,"physical_lines":22,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC","lines":[108,129],"sha256_short12":"de833f38c210","bytes":399,"LF":22,"physical_lines":22,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"DC","lines":[164,192],"sha256_short12":"e1bf2641cfd6","bytes":673,"LF":29,"physical_lines":29,"kind":"navigation","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC","lines":[164,192],"sha256_short12":"e1bf2641cfd6","bytes":673,"LF":29,"physical_lines":29,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"DC","lines":[166,175],"sha256_short12":"a4ccaf746e67","bytes":252,"LF":10,"physical_lines":10,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC","lines":[177,187],"sha256_short12":"d222d3b4514d","bytes":286,"LF":11,"physical_lines":11,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC","lines":[191,191],"sha256_short12":"685d17dba4b9","bytes":16,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC","lines":[218,222],"sha256_short12":"5f3b95bfa8ef","bytes":115,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC","lines":[218,232],"sha256_short12":"1fcd9b783654","bytes":324,"LF":15,"physical_lines":15,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"DC","lines":[224,232],"sha256_short12":"9a2fec5d8f5e","bytes":208,"LF":9,"physical_lines":9,"kind":"navigation","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC","lines":[226,231],"sha256_short12":"8cdc67ebf429","bytes":160,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  DC_H:
  - {"source":"DC_H","lines":[47,50],"sha256_short12":"35fc9ce8b890","bytes":80,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC_H","lines":[47,50],"sha256_short12":"35fc9ce8b890","bytes":80,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"DC_H","lines":[47,50],"sha256_short12":"35fc9ce8b890","bytes":80,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"DC_H","lines":[67,86],"sha256_short12":"e9f62e8277f4","bytes":819,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC_H","lines":[67,86],"sha256_short12":"e9f62e8277f4","bytes":819,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"DC_H","lines":[167,167],"sha256_short12":"3c31be36a560","bytes":88,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC_H","lines":[167,167],"sha256_short12":"3c31be36a560","bytes":88,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"DC_H","lines":[177,177],"sha256_short12":"ba81d8f343e5","bytes":42,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC_H","lines":[177,177],"sha256_short12":"ba81d8f343e5","bytes":42,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"DC_H","lines":[281,286],"sha256_short12":"be0d20f1859f","bytes":128,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DC_H","lines":[281,286],"sha256_short12":"be0d20f1859f","bytes":128,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"DC_H","lines":[285,285],"sha256_short12":"038f6a363a1d","bytes":17,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  FS:
  - {"source":"FS","lines":[569,569],"sha256_short12":"a79b1bd53699","bytes":18,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[569,569],"sha256_short12":"a79b1bd53699","bytes":18,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"FS","lines":[873,873],"sha256_short12":"a27103c2cf25","bytes":19,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"FS","lines":[873,887],"sha256_short12":"d1d03eb3547a","bytes":370,"LF":15,"physical_lines":15,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[878,878],"sha256_short12":"5f3dae1cd2f4","bytes":20,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"FS","lines":[880,880],"sha256_short12":"3908a26df3ff","bytes":26,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"FS","lines":[887,887],"sha256_short12":"e40080ff9aa7","bytes":25,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"FS","lines":[1807,1815],"sha256_short12":"fc5d89484f46","bytes":266,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[1807,1815],"sha256_short12":"fc5d89484f46","bytes":266,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"FS","lines":[1809,1810],"sha256_short12":"6fc68127f66c","bytes":126,"LF":2,"physical_lines":2,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"FS","lines":[1814,1814],"sha256_short12":"464a50379de4","bytes":14,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"FS","lines":[1858,1876],"sha256_short12":"11c88441aa86","bytes":898,"LF":19,"physical_lines":19,"kind":"navigation","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[1858,1876],"sha256_short12":"11c88441aa86","bytes":898,"LF":19,"physical_lines":19,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"FS","lines":[1862,1862],"sha256_short12":"e70be381a9e4","bytes":53,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"FS","lines":[1862,1863],"sha256_short12":"87a7adebd3ae","bytes":125,"LF":2,"physical_lines":2,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[1863,1863],"sha256_short12":"9a0b5e261afb","bytes":72,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"FS","lines":[1869,1869],"sha256_short12":"65341fe9758b","bytes":52,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[1869,1869],"sha256_short12":"65341fe9758b","bytes":52,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"FS","lines":[1874,1874],"sha256_short12":"744995c81bae","bytes":39,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[1874,1874],"sha256_short12":"744995c81bae","bytes":39,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"FS","lines":[1876,1876],"sha256_short12":"592a6f0f106d","bytes":42,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[1876,1876],"sha256_short12":"592a6f0f106d","bytes":42,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"操作表成员与实际声明"}
  - {"source":"FS","lines":[3455,3468],"sha256_short12":"28aa7c7bad8b","bytes":317,"LF":14,"physical_lines":14,"kind":"navigation","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[3455,3468],"sha256_short12":"28aa7c7bad8b","bytes":317,"LF":14,"physical_lines":14,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"FS","lines":[3457,3465],"sha256_short12":"1a555f61e31b","bytes":227,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"FS","lines":[3457,3467],"sha256_short12":"eb431cdd4b32","bytes":246,"LF":11,"physical_lines":11,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"FS","lines":[3467,3467],"sha256_short12":"66ac03ed6df5","bytes":15,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  PATH:
  - {"source":"PATH","lines":[7,10],"sha256_short12":"0a3b76ea3e54","bytes":73,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"PATH","lines":[7,10],"sha256_short12":"0a3b76ea3e54","bytes":73,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"实际消费的字段类型"}
  LIST:
  - {"source":"LIST","lines":[125,125],"sha256_short12":"dca08247b26e","bytes":49,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[138,138],"sha256_short12":"f4188c94f278","bytes":42,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[147,158],"sha256_short12":"b6a30c39dbee","bytes":267,"LF":12,"physical_lines":12,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[149,152],"sha256_short12":"d5e4c950806c","bytes":100,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[149,152],"sha256_short12":"d5e4c950806c","bytes":100,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[149,158],"sha256_short12":"6f9575ee4ed5","bytes":237,"LF":10,"physical_lines":10,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[155,158],"sha256_short12":"c59cc61897b3","bytes":107,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[162,168],"sha256_short12":"74dc2eef395a","bytes":218,"LF":7,"physical_lines":7,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[162,179],"sha256_short12":"5a1e74dd36ec","bytes":525,"LF":18,"physical_lines":18,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[171,179],"sha256_short12":"0e703e8e0888","bytes":277,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[189,197],"sha256_short12":"05c66633dd4d","bytes":219,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[189,197],"sha256_short12":"05c66633dd4d","bytes":219,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[221,223],"sha256_short12":"21b824ebc559","bytes":98,"LF":3,"physical_lines":3,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[221,223],"sha256_short12":"21b824ebc559","bytes":98,"LF":3,"physical_lines":3,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[235,238],"sha256_short12":"0c92b66ec613","bytes":104,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[235,238],"sha256_short12":"0c92b66ec613","bytes":104,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[255,260],"sha256_short12":"97d371a82032","bytes":133,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[255,260],"sha256_short12":"97d371a82032","bytes":133,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[280,283],"sha256_short12":"fc2a33fc2b07","bytes":91,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[280,283],"sha256_short12":"fc2a33fc2b07","bytes":91,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[366,371],"sha256_short12":"e2fddf3e8620","bytes":141,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[366,371],"sha256_short12":"e2fddf3e8620","bytes":141,"LF":6,"physical_lines":6,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"LIST","lines":[430,432],"sha256_short12":"2d141d3ff9a6","bytes":89,"LF":3,"physical_lines":3,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST","lines":[430,432],"sha256_short12":"2d141d3ff9a6","bytes":89,"LF":3,"physical_lines":3,"kind":"actual_use","used_for":"正文中的实际来源"}
  HDR:
  - {"source":"HDR","lines":[8,11],"sha256_short12":"3bed822c6081","bytes":58,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"实际消费的字段类型"}
  - {"source":"HDR","lines":[8,16],"sha256_short12":"b2fbe231f21b","bytes":116,"LF":9,"physical_lines":9,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"HDR","lines":[13,16],"sha256_short12":"983043009a04","bytes":57,"LF":4,"physical_lines":4,"kind":"actual_use","used_for":"实际消费的字段类型"}
  LIST_C:
  - {"source":"LIST_C","lines":[1,2],"sha256_short12":"555e8cba7a55","bytes":48,"LF":1,"physical_lines":2,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"LIST_C","lines":[1,2],"sha256_short12":"555e8cba7a55","bytes":48,"LF":1,"physical_lines":2,"kind":"actual_use","used_for":"正文中的实际来源"}
  DBG:
  - {"source":"DBG","lines":[6,16],"sha256_short12":"517fd4c67f91","bytes":235,"LF":11,"physical_lines":11,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"DBG","lines":[6,16],"sha256_short12":"517fd4c67f91","bytes":235,"LF":11,"physical_lines":11,"kind":"actual_use","used_for":"正文中的实际来源"}
  ONCE:
  - {"source":"ONCE","lines":[43,52],"sha256_short12":"3f360357c2c4","bytes":233,"LF":10,"physical_lines":10,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"ONCE","lines":[43,63],"sha256_short12":"bdb06e57e9eb","bytes":499,"LF":21,"physical_lines":21,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"ONCE","lines":[54,63],"sha256_short12":"ecef50d6a358","bytes":265,"LF":10,"physical_lines":10,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  CONT:
  - {"source":"CONT","lines":[9,13],"sha256_short12":"f4b64cd6dc11","bytes":264,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"CONT","lines":[9,13],"sha256_short12":"f4b64cd6dc11","bytes":264,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"正文中的实际来源"}
  TIME_OPT:
  - {"source":"TIME_OPT","lines":[16,23],"sha256_short12":"04510170d75f","bytes":242,"LF":8,"physical_lines":8,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  - {"source":"TIME_OPT","lines":[16,23],"sha256_short12":"04510170d75f","bytes":242,"LF":8,"physical_lines":8,"kind":"actual_use","used_for":"正文中的实际来源"}
  - {"source":"TIME_OPT","lines":[57,70],"sha256_short12":"094eff190e52","bytes":402,"LF":14,"physical_lines":14,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  ERR:
  - {"source":"ERR","lines":[26,26],"sha256_short12":"ad36b13392ad","bytes":43,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"状态、声明或具体控制/赋值行"}
  A209:
  - {"source":"A209","lines":[620,624],"sha256_short12":"8b752e08a8e0","bytes":3433,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"本件生命周期开闭值"}
  - {"source":"A209","lines":[626,645],"sha256_short12":"e7f18ae8346b","bytes":2618,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W01 各事件与值"}
  - {"source":"A209","lines":[646,665],"sha256_short12":"a543b74c8a49","bytes":3038,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W02 各事件与值"}
  - {"source":"A209","lines":[666,685],"sha256_short12":"2c24d4c70728","bytes":4052,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W03 各事件与值"}
  - {"source":"A209","lines":[686,705],"sha256_short12":"463531c1d0af","bytes":4838,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W04 各事件与值"}
  - {"source":"A209","lines":[706,725],"sha256_short12":"28bbbb7b8f38","bytes":4570,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W05 各事件与值"}
  - {"source":"A209","lines":[726,745],"sha256_short12":"2f18d1fd6ead","bytes":4011,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W06 各事件与值"}
  - {"source":"A209","lines":[746,765],"sha256_short12":"488165906bd6","bytes":2456,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W07 各事件与值"}
  - {"source":"A209","lines":[766,785],"sha256_short12":"2a86c1b8a22a","bytes":3005,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W08 各事件与值"}
  - {"source":"A209","lines":[786,805],"sha256_short12":"d2b45ee66a23","bytes":5657,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S1 各事件与值"}
  - {"source":"A209","lines":[806,825],"sha256_short12":"2454738dd8ee","bytes":4957,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S2 各事件与值"}
  - {"source":"A209","lines":[826,845],"sha256_short12":"11c475db649a","bytes":4914,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S3 各事件与值"}
  - {"source":"A209","lines":[846,865],"sha256_short12":"920da2824307","bytes":5630,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S4 各事件与值"}
  - {"source":"A209","lines":[866,885],"sha256_short12":"9dc42cb7f4fc","bytes":4403,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S5 各事件与值"}
  - {"source":"A209","lines":[886,905],"sha256_short12":"2f21ac827e7f","bytes":4401,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S6 各事件与值"}
  - {"source":"A209","lines":[906,925],"sha256_short12":"973baab59504","bytes":2860,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S7 各事件与值"}
  - {"source":"A209","lines":[1057,1061],"sha256_short12":"2231c2e56f99","bytes":1865,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"本件汇总复算输入"}
  B209:
  - {"source":"B209","lines":[620,624],"sha256_short12":"677a4179c232","bytes":3448,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"本件生命周期开闭值"}
  - {"source":"B209","lines":[626,645],"sha256_short12":"f1215d458bd8","bytes":2678,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W01 各事件与值"}
  - {"source":"B209","lines":[646,665],"sha256_short12":"5b35e314e35a","bytes":3098,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W02 各事件与值"}
  - {"source":"B209","lines":[666,685],"sha256_short12":"58d2ed2d07b0","bytes":4112,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W03 各事件与值"}
  - {"source":"B209","lines":[686,705],"sha256_short12":"d4f6357b8c90","bytes":4898,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W04 各事件与值"}
  - {"source":"B209","lines":[706,725],"sha256_short12":"b6c20f3d19e6","bytes":4630,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W05 各事件与值"}
  - {"source":"B209","lines":[726,745],"sha256_short12":"0d04663241cc","bytes":4071,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W06 各事件与值"}
  - {"source":"B209","lines":[746,765],"sha256_short12":"63bd81871297","bytes":2516,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W07 各事件与值"}
  - {"source":"B209","lines":[766,785],"sha256_short12":"2854d1cb9e9a","bytes":3065,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"W08 各事件与值"}
  - {"source":"B209","lines":[786,805],"sha256_short12":"022eabac4ddf","bytes":5717,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S1 各事件与值"}
  - {"source":"B209","lines":[806,825],"sha256_short12":"8d766adb353d","bytes":5017,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S2 各事件与值"}
  - {"source":"B209","lines":[826,845],"sha256_short12":"7a975fcd822e","bytes":4974,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S3 各事件与值"}
  - {"source":"B209","lines":[846,865],"sha256_short12":"2d9b795c466f","bytes":5690,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S4 各事件与值"}
  - {"source":"B209","lines":[866,885],"sha256_short12":"f0f82fdde59c","bytes":4463,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S5 各事件与值"}
  - {"source":"B209","lines":[886,905],"sha256_short12":"0277503d1a6a","bytes":4461,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S6 各事件与值"}
  - {"source":"B209","lines":[906,925],"sha256_short12":"87afeeadacf7","bytes":2920,"LF":20,"physical_lines":20,"kind":"actual_use","used_for":"S7 各事件与值"}
  - {"source":"B209","lines":[955,959],"sha256_short12":"cf152b77971d","bytes":1880,"LF":5,"physical_lines":5,"kind":"actual_use","used_for":"本件汇总复算输入"}
  T208:
  - {"source":"T208","lines":[1685,1685],"sha256_short12":"410fdbd59d6f","bytes":1523,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"T208","lines":[1698,1698],"sha256_short12":"f62b242e86ff","bytes":313,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"T208","lines":[1705,1705],"sha256_short12":"9600d650c82c","bytes":312,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"T208","lines":[1710,1710],"sha256_short12":"63ef8432ae73","bytes":309,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  OLD59:
  - {"source":"OLD59","lines":[53,67],"sha256_short12":"a154f9c084cf","bytes":4470,"LF":15,"physical_lines":15,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"OLD59","lines":[53,67],"sha256_short12":"a154f9c084cf","bytes":4470,"LF":15,"physical_lines":15,"kind":"actual_use","used_for":"正文中的实际来源"}
  OLD116:
  - {"source":"OLD116","lines":[87,96],"sha256_short12":"6e8b2451dcbd","bytes":2582,"LF":10,"physical_lines":10,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"OLD116","lines":[87,96],"sha256_short12":"6e8b2451dcbd","bytes":2582,"LF":10,"physical_lines":10,"kind":"actual_use","used_for":"正文中的实际来源"}
  AD208:
  - {"source":"AD208","lines":[318,328],"sha256_short12":"6dcde07f48ab","bytes":5448,"LF":11,"physical_lines":11,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"AD208","lines":[318,328],"sha256_short12":"6dcde07f48ab","bytes":5448,"LF":11,"physical_lines":11,"kind":"actual_use","used_for":"正文中的实际来源"}
  AD207:
  - {"source":"AD207","lines":[214,214],"sha256_short12":"fdf1529a3983","bytes":1011,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文消费的历史接口或定点补正证据"}
  - {"source":"AD207","lines":[214,214],"sha256_short12":"fdf1529a3983","bytes":1011,"LF":1,"physical_lines":1,"kind":"actual_use","used_for":"正文中的实际来源"}
group_totals: {"O":{"calls":4,"open":2,"release":2,"dput_arguments_by_release":[["O3","C"],["O4","D"]]},"W":{"iterate_dir":8,"offers":10,"accepted":5,"rejected":5,"dot_offers":4,"dot_accepted":2,"dot_rejected":2,"ordinary_offers":6,"ordinary_accepted":3,"ordinary_rejected":3,"scan_calls":8,"scan_candidates":6,"scan_NULL":2,"cursor_skips":1,"park":3,"detach":2,"dot_stop":2,"no_cursor":1,"dput_calls":5,"dput_NULL":2,"fpos_value_changes":5,"fpos_equal_writes":3,"fpos_delta":5,"list_slot_writes":26,"list_slot_changes":18,"list_slot_equal_writes":8,"ctx_pos_writes":13,"dput_arguments_by_call":[["W03","a"],["W04","b"],["W05","c"],["W06",null],["W08",null]]},"S":{"iterate_dir":7,"offers":14,"accepted":10,"rejected":4,"dot_offers":4,"dot_accepted":4,"dot_rejected":0,"ordinary_offers":10,"ordinary_accepted":6,"ordinary_rejected":4,"scan_calls":12,"scan_candidates":10,"scan_NULL":2,"cursor_skips":3,"park":4,"detach":2,"dot_stop":0,"no_cursor":1,"dput_calls":6,"dput_NULL":2,"fpos_value_changes":6,"fpos_equal_writes":1,"fpos_delta":10,"list_slot_writes":32,"list_slot_changes":28,"list_slot_equal_writes":4,"ctx_pos_writes":17,"dput_arguments_by_call":[["S1","b"],["S2","a"],["S3","c"],["S4","c"],["S5",null],["S6",null]]},"W+S":{"iterate_dir":15,"offers":24,"accepted":15,"rejected":9,"dot_offers":8,"dot_accepted":6,"dot_rejected":2,"ordinary_offers":16,"ordinary_accepted":9,"ordinary_rejected":7,"scan_calls":20,"scan_candidates":16,"scan_NULL":4,"cursor_skips":4,"park":7,"detach":4,"dot_stop":2,"no_cursor":2,"dput_calls":11,"dput_NULL":4,"fpos_value_changes":11,"fpos_equal_writes":4,"fpos_delta":15,"list_slot_writes":58,"list_slot_changes":46,"list_slot_equal_writes":12,"ctx_pos_writes":30,"dput_arguments_by_call":[["W03","a"],["W04","b"],["W05","c"],["W06",null],["W08",null],["S1","b"],["S2","a"],["S3","c"],["S4","c"],["S5",null],["S6",null]]}}
---

# tmpfs 目录的点项、回调拒收与两个文件的位置

同一个已打开文件再次读取时，数字位置从 file.f_pos 取回，链上的游标决定普通扫描的相对起点。若点项已结束且位置为 2，扫描从目录锚起步。普通项被拒收时，活动游标停在它前面，回调接受时才推进位置。两个文件的数字位置各存一处，共享链上的邻接指针仍可能同时涉及两个游标。 [LIB L235–258](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L235-L258) [RE L42–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L42-L51)

## 入口和取值范围

固定源码目录模式将 inode.i_fop 赋为 simple_dir_operations。文件自己的 f_op 与 f_path.dentry 由本题供应，有效目录项为 P，目录表头为 H。当前输入使用 standalone iterate_dir。旧 59 批的 FAT 与 getdents64 路、116 批的用户 DIR 缓冲各有独立位置字段。实际内核装入、文件绑定过程、系统调用、用户记录打包和并发留在范围之外。 [SH L147–152](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L147-L152) [RE L38–52](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L38-L52) [RE L148–153](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L148-L153) [OLD59 L53–67](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-directory-enumeration-59/directory-enumeration.md#L53-L67) [OLD116 L87–96](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-dir-stream-ls-116/dir-stream-ls.md#L87-L96)

| 表成员 | 类型 | 活动目标 | 在场景中的用途 |
|---|---|---|---|
| open | int (*)(inode_s *,file_s *) | dcache_dir_open | O1/O2 |
| release | int (*)(inode_s *,file_s *) | dcache_dir_close | O3/O4 |
| llseek | loff_t (*)(file_s *,loff_t,int) | dcache_dir_lseek | 导航 |
| read | ssize_t (*)(file_s *,char *,size_t,loff_t *) | generic_read_dir | 导航 |
| iterate_shared | int (*)(file_s *,dir_ctxt_s *) | dcache_readdir | W/S |

原表在 LIB L266–273，成员声明在 FS L1858–1876。普通条目 a/b/c 的 name 是 map/note/log，长度 3/4/3，i_ino 是 101/202/303，d_flags 的普通类型取 0x00400000，d_inode 有效。扫描按 0x20000000 游标位跳过 C/D，再在本夹具有效对象上命中 d!=NULL。活动回调收到当前 ctx、原名字、长度、当前 loff_t 位置、u64 0、unsigned int 0。两点项名分别为 ASCII 2e 与 2e 2e，长度为 1 与 2，也传两个零。普通名实际字节分别为 6d 61 70、6e 6f 74 65、6c 6f 67。qstr.name 的固定声明为 const unsigned char *，回调参数声明为 const char *，本题取给定有效名称字节。 [LIB L266–273](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L266-L273) [FS L1858–1876](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1858-L1876) [DC_H L47–50](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L47-L50) [DC_H L167](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L167) [DC_H L177](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L177) [FS L1809–1810](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1809-L1810) [LIB L159–167](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L159-L167) [LIB L245–251](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L245-L251) [FS L3455–3468](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3455-L3468)

## 四次生命周期调用

| 步 | 方法及实参 | f_pos | private_data | 游标邻接 | 调用及返回 |
|---|---|---|---|---|---|
| O1 | open(P.inode,X) | 0→0 | NULL→C | self/self | 分配 C，int 0 |
| O2 | open(P.inode,Y) | 0→0 | NULL→D | self/self | 分配 D，int 0 |
| O3 | release(P.inode,X) | 5→5 | C→C | self/self | dput(C)，int 0 |
| O4 | release(P.inode,Y) | 5→5 | D→D | self/self | dput(D)，int 0 |

两次分配各得独立 dentry 与独立名字存储。q 是指向斜线字面量且 len=1 的匿名名字，给定清零分配的字符串空间为两字节，只复制 2f，尾字节保留 00。先写长度，flags=0、inode=NULL、parent=自身、sb=SB、op=NULL，child 双向自连，自有 subdirs 的锚自连且 count=0。随后 OR 游标位，dget(P) 在固定体返回 P，parent 改为 P，最后写所属 file 的 private_data。P 的 count=3。两次关闭在 S7 后分别调用 dput(C) 和 dput(D)。固定 dput 的活动体为空。到 release 返回处，两个 f_pos 各为 5，private_data 各保存原指针值。真实引用计数及内存回收留待证。 [DC L164–192](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L164-L192) [DC L218–232](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L218-L232) [DC_H L281–286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286) [LIST L149–158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L149-L158) [LIB L130–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L130-L141) [DC L108–129](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L108-L129)

## 八个独立入口

| 案 | 文件 / K | 位置入→出 | 投递 offset→名字/回调 int | 扫描 p→访问（带游标跳过）→返回 | 环入→出 | 整理 / dput | 终点 | 明细 |
|---|---|---|---|---|---|---|---|---|
| W01 | X/0 | 0→0 | 0→./7 | — | [a,b]→[a,b] | — | DOT_STOP | [A209 L626–645](facts-and-boundaries.yaml#L626-L645) [B209 L626–645](kernel-dcache-directory-cursor-paths.dot#L626-L645) |
| W02 | X/1 | 0→1 | 0→./0, 1→../7 | — | [a,b]→[a,b] | — | DOT_STOP | [A209 L646–665](facts-and-boundaries.yaml#L646-L665) [B209 L646–665](kernel-dcache-directory-cursor-paths.dot#L646-L665) |
| W03 | X/1 | 1→2 | 1→../0, 2→map/7 | H→a→a | [a]→[C,a] | park C,a / a | FIN | [A209 L666–685](facts-and-boundaries.yaml#L666-L685) [B209 L666–685](kernel-dcache-directory-cursor-paths.dot#L666-L685) |
| W04 | X/1 | X:2→3 / Y:3→3 | 2→map/0, 3→note/7 | H→a→a；a→D*,b→b | [a,D,b,c]→[a,D,C,b,c] | park C,b / b | FIN | [A209 L686–705](facts-and-boundaries.yaml#L686-L705) [B209 L686–705](kernel-dcache-directory-cursor-paths.dot#L686-L705) |
| W05 | X/1 | 3→4 | 3→note/0, 4→log/7 | C→b→b；b→c→c | [a,C,b,c]→[a,b,C,c] | park C,c / c | FIN | [A209 L706–725](facts-and-boundaries.yaml#L706-L725) [B209 L706–725](kernel-dcache-directory-cursor-paths.dot#L706-L725) |
| W06 | X/5 | 4→5 | 4→log/0 | C→c→c；c→H→NULL | [a,b,C,c]→[a,b,c] | detach C / NULL | FIN | [A209 L726–745](facts-and-boundaries.yaml#L726-L745) [B209 L726–745](kernel-dcache-directory-cursor-paths.dot#L726-L745) |
| W07 | X/5 | 5→5 | — | — | [a,b,c]→[a,b,c] | — | NO_CURSOR | [A209 L746–765](facts-and-boundaries.yaml#L746-L765) [B209 L746–765](kernel-dcache-directory-cursor-paths.dot#L746-L765) |
| W08 | X/5 | 2→2 | — | H→H→NULL | []→[] | detach C / NULL | FIN | [A209 L766–785](facts-and-boundaries.yaml#L766-L785) [B209 L766–785](kernel-dcache-directory-cursor-paths.dot#L766-L785) |

星号表示该扫描访问并跳过的游标。W01 在点项 0 被拒，第二个点项条件未求值。W02 接收单点再拒双点。W03 从位置 1 接收双点后，以 H 起扫并在 a 前停车。W04 的 D 留在环上，D.next 从 b 写为 C，Y.f_pos 仍为 3。W05 自 C 后接收 b，拒 c 后将 C 移到 c 前。W06 接收 c 再扫描到 H。W07 游标脱链触发 L243，未达 scan 和整理。W08 已 self，仍以 H 扫到 H，实际调用 list_del_init，四个指针写均等值，接着 dput(NULL)。 [LIB L235–258](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L235-L258) [LIST L235–238](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L235-L238) [LIST L280–283](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L280-L283) [LIST L149–152](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L149-L152)

## 同一目录的七次交错读取

| 案 | 文件 / K | 位置入→出 | 投递 offset→名字/回调 int | 扫描 p→访问（带游标跳过）→返回 | 环入→出 | 整理 / dput | 终点 | 明细 |
|---|---|---|---|---|---|---|---|---|
| S1 | X/3 | X:0→3 / Y:0→0 | 0→./0, 1→../0, 2→map/0, 3→note/7 | H→a→a；a→b→b | [a,b,c]→[a,C,b,c] | park C,b / b | FIN | [A209 L786–805](facts-and-boundaries.yaml#L786-L805) [B209 L786–805](kernel-dcache-directory-cursor-paths.dot#L786-L805) |
| S2 | Y/2 | X:3→3 / Y:0→2 | 0→./0, 1→../0, 2→map/7 | H→a→a | [a,C,b,c]→[D,a,C,b,c] | park D,a / a | FIN | [A209 L806–825](facts-and-boundaries.yaml#L806-L825) [B209 L806–825](kernel-dcache-directory-cursor-paths.dot#L806-L825) |
| S3 | X/1 | X:3→4 / Y:2→2 | 3→note/0, 4→log/7 | C→b→b；b→c→c | [D,a,C,b,c]→[D,a,b,C,c] | park C,c / c | FIN | [A209 L826–845](facts-and-boundaries.yaml#L826-L845) [B209 L826–845](kernel-dcache-directory-cursor-paths.dot#L826-L845) |
| S4 | Y/2 | X:4→4 / Y:2→4 | 2→map/0, 3→note/0, 4→log/7 | H→D*,a→a；a→b→b；b→C*,c→c | [D,a,b,C,c]→[a,b,C,D,c] | park D,c / c | FIN | [A209 L846–865](facts-and-boundaries.yaml#L846-L865) [B209 L846–865](kernel-dcache-directory-cursor-paths.dot#L846-L865) |
| S5 | X/2 | X:4→5 / Y:4→4 | 4→log/0 | C→D*,c→c；c→H→NULL | [a,b,C,D,c]→[a,b,D,c] | detach C / NULL | FIN | [A209 L866–885](facts-and-boundaries.yaml#L866-L885) [B209 L866–885](kernel-dcache-directory-cursor-paths.dot#L866-L885) |
| S6 | Y/2 | X:5→5 / Y:4→5 | 4→log/0 | D→c→c；c→H→NULL | [a,b,D,c]→[a,b,c] | detach D / NULL | FIN | [A209 L886–905](facts-and-boundaries.yaml#L886-L905) [B209 L886–905](kernel-dcache-directory-cursor-paths.dot#L886-L905) |
| S7 | X/1 | X:5→5 / Y:5→5 | — | — | [a,b,c]→[a,b,c] | — | NO_CURSOR | [A209 L906–925](facts-and-boundaries.yaml#L906-L925) [B209 L906–925](kernel-dcache-directory-cursor-paths.dot#L906-L925) |

| 步 | C 的前驱/后继 入→出 | D 的前驱/后继 入→出 | H 的前驱/后继 入→出 | 链内节点含 H / 普通项 / 父 count（出口） | X 迄今接收 / 当前保留拒项 | Y 迄今接收 / 当前保留拒项 |
|---|---|---|---|---|---|---|
| S1 | C/C→a/b | D/D→D/D | c/a→c/a | 5 / 3 / 3 | . .. map / b |  / — |
| S2 | a/b→a/b | D/D→H/a | c/a→c/D | 6 / 3 / 3 | . .. map / b | . .. / a |
| S3 | a/b→b/c | H/a→H/a | c/D→c/D | 6 / 3 / 3 | . .. map note / c | . .. / a |
| S4 | b/c→b/D | H/a→C/c | c/D→c/a | 6 / 3 / 3 | . .. map note / c | . .. map note / c |
| S5 | b/D→C/C | C/c→b/c | c/a→c/a | 5 / 3 / 3 | . .. map note log / — | . .. map note / c |
| S6 | C/C→C/C | b/c→D/D | c/a→c/a | 4 / 3 / 3 | . .. map note log / — | . .. map note log / — |
| S7 | C/C→C/C | D/D→D/D | c/a→c/a | 4 / 3 / 3 | . .. map note log / — | . .. map note log / — |

S4 由 Y 打开对象的 pos=2 选 H，先后遇到 D 和 C，拒 c 后把 D 停在 C 后、c 前。S5 的 X 从 C 链元起步，略过相邻 D，接收 c 再到 H。脱开 C 只改相关链指针，D.prev 由 C 变成 b。S6 脱开 D。S7 因 X 的 C 已 self 而早返。两份文件各累计接收 .、..、map、note、log。S7 后父 count=3。明细中每步都有反向环及 H 两端，且逐次验证 next/prev 互逆。

## 位置、整理与返回

外层先把文件位置写到本次新 ctx，覆盖入口 99。点项函数可在 L3459/L3464 返回 false，dcache_readdir 随即在 L236 返回 int 0。点项通过时，pos=2 直接选 H。其余位置才用 READ_ONCE 比较 C/D 自身与它的 next。游标脱链从 L243 返回 int 0。两种早返都仍由外层写 file.f_pos 和返回 0。普通循环把拒收的 int 7 用于 break，停车后 dput(该项)，或在扫描返回 NULL 后实际脱链并 dput(NULL)，共同尾返为 L258 的 int 0。主次顺序、各个实际 typed return 和时点见 A、B 相应案。 [RE L42–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L42-L51) [FS L3457–3467](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3457-L3467) [LIB L235–258](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L235-L258) [LIST L430–432](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L430-L432)

移到拒项前先摘活动游标。摘下先写 next.prev，再写 prev.next。插入先写目标项.prev，再写游标.next、游标.prev，最后写原前驱.next。脱链在摘下之后写本游标的两个 self 指针。这里的原语收的是 List_s 指针，父 List_hdr_s.count 只保留预设的普通项数。LIST_C 先定义 LIST_DEFINATION 再包含头。LIST L138 由该宏定义或 DEBUG 条件放出定义体。选项中 Debug 加 -DDEBUG，另一支加 -DRELEASE。DBG 在 DEBUG 已定义时给空前缀，未定义时给 static inline。READ_ONCE/WRITE_ONCE 的读写只据定义投影普通顺序值。 [LIST L162–179](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L162-L179) [LIST L189–197](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L189-L197) [LIST L221–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L221-L223) [LIST L235–238](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L235-L238) [LIST L255–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L255-L260) [LIST L280–283](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L280-L283) [LIST L366–371](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L366-L371) [LIST_C L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c#L1-L2) [DBG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [TIME_OPT L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) [ONCE L43–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L43-L63) [CONT L9–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stddef.h#L9-L13)

## 两路总数与第 208 批补正

| 组 | 迭代 | 点项投递/接收/拒收 | 普通投递/接收/拒收 | f_pos 变/等值写 | 链指针写/变/等值 | 扫描 / 候选 / NULL / 跳游标 |
|---|---:|---|---|---|---|---|
| W | 8 | 4/2/2 | 6/3/3 | 5/3 | 26/18/8 | 8/6/2/1 |
| S | 7 | 4/4/0 | 10/6/4 | 6/1 | 32/28/4 | 12/10/2/3 |
| W+S | 15 | 8/6/2 | 16/9/7 | 11/4 | 58/46/12 | 20/16/4/4 |

R208-01 的三处新用点落在 MANIFEST 的 source_ranges、分项 P7.original 和正文。R208-02 在 A/B 各自重新登记 F03 的内层审查原笔和外层发表位置。F03 在 bdev_sops 的资格处到 NO_CALLBACK，statfs 返回不适用。R208-03 在 A/B 六个旧格各给实际入口与返回，create 经 SH L210，mkdir 经 L204 接收而由 L205 返回，直接 mknod 从 L195 返回。失败构造器在 L156 返回 inode_s * NULL，再传出 int -28。开放状态等候独审。 [AD208 L318–328](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md#L318-L328) [AD207 L214](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L214) [SH L154–156](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L154-L156) [SH L185–195](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L185-L195) [SH L204–205](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L204-L205) [SH L210](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L210)

完整本地 P9 和项目运行均为 NOT_RUN。实际装入、指针生命周期和有序调用由 U209-01 的门单独保留。
