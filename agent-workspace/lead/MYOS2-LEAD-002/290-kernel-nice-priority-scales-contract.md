---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-NICE-PRIORITY-SCALES-220
batch: 220
packet: 290
record_type: successor_contract
evidence_class: 固定源码、普通整数、冻结结果与具名独审
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-220
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-220
design_task_id: 01a29193-6e73-7063-ae2a-759f998c83e1
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
parent_thread: 01a2774a-a608-7312-9911-47c115a34886
coordination_and_publication: MYOS2-A-X16
subscription: existing_only
date: '2026-12-20'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 10f03c00a907
previous_lead_short12: 4efb1ded810c
adopted_independent_original_sha256_short12: 656f7706c54e
status: frozen_designer_original
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
actual_publication_commit: PENDING_X16_PUBLICATION
actual_lead_G04: PENDING_POST_PUBLICATION
project_runtime: NOT_RUN
full_local_P9: NOT_RUN
design_P6: 0/0/0
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/
six:
- MANIFEST.md
- kernel-nice-priority-scales.md
- facts-and-boundaries.yaml
- kernel-nice-priority-scales-paths.dot
- deferred-findings.yaml
- evidence.md
next_release_inputs:
- agent-workspace/lead/MYOS2-LEAD-002/290-kernel-nice-priority-scales-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-uid-gid-projections219-reviewed-nice-priority-scales220.md
inputs_read:
- mykernel/sched/runqueue/runqueue_const.h
- mykernel/sched/scheduler/scheduler_const.h
- mykernel/sched/sched_const.h
- mykernel/sched/runqueue/runqueue_macro.h
- mykernel/sched/runqueue/runqueue.h
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/sched/runqueue/runqueue.c
- mykernel/sched/runqueue/runqueue_api.h
- mykernel/sched/task/task_types.h
- mykernel/init/init_task.c
- mykernel/sched/scheduler/scheduler_core.c
- mykernel/kactive/workqueue/workqueue_const.h
- mykernel/kactive/workqueue/workqueue_macro.h
- mykernel/kactive/workqueue/workqueue_types.h
- mykernel/kactive/workqueue/workqueue.c
- mykernel/include/linux/kernel/uidgid.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-mode-attrs218-reviewed-uid-gid-projections219.md
- agent-workspace/lead/MYOS2-LEAD-002/126-user-workqueue-pool-bootstrap-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/189-user-fork-sched-field-inheritance-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md
- snapshots/window-216-220/round-219/reviewer-notes/original.md
- snapshots/window-216-220/owner-resume.bound.json
- snapshots/window-216-220/owner-resume.json
- snapshots/window-216-220/continue-217.json
- snapshots/window-216-220/g00-order.json
- snapshots/window-216-220/resume-check.json
- snapshots/window-216-220/roles-from-218.md
- snapshots/window-216-220/guidance.json
- snapshots/window-216-220/work-219/design/read-ledger.json
- snapshots/window-216-220/round-219/state.json
- snapshots/window-216-220/round-219/package.json
- snapshots/window-216-220/round-219/dispatches/design.json
- snapshots/window-216-220/round-219/review-handback.json
- snapshots/window-216-220/round-219/author-handback.json
- snapshots/window-216-220/work-219/author/author-handback.json
- snapshots/window-216-220/round-219/comment-exec-17-response.json
- snapshots/window-216-220/round-219/after-exec/comment-7879771399.json
- snapshots/window-216-220/round-219/author-stop.json
- snapshots/window-216-220/round-219/after-exec/verified.json
- snapshots/window-216-220/round-219/after-exec/objects/verified.json
open_questions:
- R219-01、R219-02、R219-03 待新作者具名补正、另一实例逐项签结。
- 69 项技术待证按原门继续。一次真实工作线程优先级的归属需要另一授权及同一构建的观测。
- 发表提交、各席的实派、原生用量及首次 G00、G04 留待真实发生。
source_version_fields: [path, version, bytes, git_blob_short12, sha256_short12, physical_lines]
source_versions:
  RC: ["mykernel/sched/runqueue/runqueue_const.h","a039d9803ade",932,"065f0c7fdbd8","42937bf1941a",36]
  SC: ["mykernel/sched/scheduler/scheduler_const.h","a039d9803ade",4534,"e625fde37929","55b6d3815033",129]
  IC: ["mykernel/sched/sched_const.h","a039d9803ade",295,"90efea62f2db","33fb0a38af19",11]
  RM: ["mykernel/sched/runqueue/runqueue_macro.h","a039d9803ade",3633,"7390f3fb4e8e","3d59c233fa34",107]
  RH: ["mykernel/sched/runqueue/runqueue.h","a039d9803ade",1473,"c69e0e4bb890","f256f0b6b21d",86]
  DBG: ["mykernel/include/linux/compiler/myos_debug_option.h","a039d9803ade",359,"bae21b81b371","e2ec4a998830",19]
  RQ: ["mykernel/sched/runqueue/runqueue.c","a039d9803ade",1534,"d4fe250f7f11","2ef054f7ba9b",57]
  API: ["mykernel/sched/runqueue/runqueue_api.h","a039d9803ade",289,"65240b3f11b9","91bd1094dfdb",13]
  TT: ["mykernel/sched/task/task_types.h","a039d9803ade",20618,"87518a05fa49","4ebd33f2c690",760]
  INIT: ["mykernel/init/init_task.c","a039d9803ade",7287,"7124adc92a41","dfd7ec90f5d1",237]
  FK: ["mykernel/sched/scheduler/scheduler_core.c","a039d9803ade",48577,"a210c885bc4f","3ca150bd5399",1644]
  WC: ["mykernel/kactive/workqueue/workqueue_const.h","a039d9803ade",9335,"6033f8865352","400dc5eef0bc",252]
  WM: ["mykernel/kactive/workqueue/workqueue_macro.h","a039d9803ade",2477,"d38f5a22add5","86cae755e0ce",70]
  WT: ["mykernel/kactive/workqueue/workqueue_types.h","a039d9803ade",11592,"e4fe4b9648f8","04e0d066155a",332]
  WQ: ["mykernel/kactive/workqueue/workqueue.c","a039d9803ade",30592,"a8802f845f83","90e24bf47964",1055]
  UID: ["mykernel/include/linux/kernel/uidgid.h","a039d9803ade",4536,"d689b286b997","0c10768660f1",190]
  TF: ["mykernel/scripts/options_flags.cmake","a039d9803ade",2658,"6019436417ad","67d64e8ae02f",85]
  TP: ["mykernel/debug/panic.c","a039d9803ade",6472,"2e9d5b195559","08104a5fa836",214]
  DMF: ["mykernel/scripts/options_flags.cmake","265f8a5a04cd",2658,"6019436417ad","67d64e8ae02f",85]
  DMP: ["mykernel/debug/panic.c","265f8a5a04cd",6472,"2e9d5b195559","08104a5fa836",214]
  HMF: ["mykernel/scripts/options_flags.cmake","e8e60cd19540",2546,"69f129d529fe","fb42dce04a4a",79]
  HMP: ["mykernel/debug/panic.c","e8e60cd19540",6476,"a66882bf491d","45f2862ffa29",214]
  ORDER: ["agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","4efb1ded810c",90690,"ddc6117ded77","199d80aca4e3",610]
  PRO: ["agent-workspace/tasks/00-gpt-task-protocol-v2.md","4efb1ded810c",10239,"ebb0e304cf48","3a38f239f4a8",117]
  CONV: ["agent-workspace/conventions.md","4efb1ded810c",6041,"ca21465d1319","78cf52c177ed",63]
  RETRY: ["agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","4efb1ded810c",6281,"2dd70d822b3b","a60f26834a71",79]
  RELAY: ["agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","4efb1ded810c",4714,"5f2b12f75534","078c013e797e",59]
  C289: ["agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md","4efb1ded810c",47844,"ed6bc0b5f979","343118520c2b",417]
  AD218: ["agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","4efb1ded810c",46482,"436d056b89aa","b7edced5fecf",496]
  K218: ["agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-mode-attrs218-reviewed-uid-gid-projections219.md","4efb1ded810c",11264,"ecec9664398c","e2672f511c99",182]
  C126: ["agent-workspace/lead/MYOS2-LEAD-002/126-user-workqueue-pool-bootstrap-contract.md","4efb1ded810c",15610,"c32e96ef205b","b3c266c8495a",130]
  C189: ["agent-workspace/lead/MYOS2-LEAD-002/189-user-fork-sched-field-inheritance-contract.md","4efb1ded810c",18817,"8f1ef1fe689f","1176dec46041",82]
  C278: ["agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md","4efb1ded810c",60743,"8d11722107db","3713126bfad7",496]
  C281: ["agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md","4efb1ded810c",101783,"1d692a452496","dc5544fabf08",1034]
  C288: ["agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md","4efb1ded810c",47740,"8c69b05cae85","b5bd3cffb820",395]
  T89: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md","10f03c00a907",32929,"7d1d70cfe86c","c7bd53dc92ca",213]
  M219: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md","10f03c00a907",34415,"b6fcbdc2e194","ab1b2c750f3a",208]
  T219: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md","10f03c00a907",25387,"5d5e0dc236fc","1646193dfdb7",130]
  A219: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml","10f03c00a907",171420,"5f9492468d24","ce9aadba939e",124]
  B219: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot","10f03c00a907",198913,"0b7210bf4f75","96f741cb6aa6",140]
  D219: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","10f03c00a907",230627,"299336a5d1dc","5a34a8435425",469]
  E219: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md","10f03c00a907",111362,"2c02b176b750","de150c7cec3e",290]
  M218: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md","de0a3519c60a",31269,"984112073d3f","345b5b58743a",265]
  I219: ["snapshots/window-216-220/round-219/reviewer-notes/original.md","具名本机原件",47579,"2e702b086273","656f7706c54e",342]
  OWNER: ["snapshots/window-216-220/owner-resume.bound.json","具名本机原件",1723,"19c701a9dd06","6e0f403ec199",42]
  OWNER0: ["snapshots/window-216-220/owner-resume.json","具名本机原件",1723,"19c701a9dd06","6e0f403ec199",42]
  CONT: ["snapshots/window-216-220/continue-217.json","具名本机原件",616,"6bd7459bf1e3","7a5942a72251",12]
  GORDER: ["snapshots/window-216-220/g00-order.json","具名本机原件",635,"17f905878f87","415860656e02",12]
  CHECK: ["snapshots/window-216-220/resume-check.json","具名本机原件",3346,"0b2b677d5f6c","7dabc7171739",77]
  ROLES: ["snapshots/window-216-220/roles-from-218.md","具名本机原件",7069,"06c7372de0df","7c4b1f8c2384",24]
  NORM: ["snapshots/window-216-220/guidance.json","具名本机原件",6651,"83831419acf1","a7f6c34b74f2",226]
  READ: ["snapshots/window-216-220/work-219/design/read-ledger.json","具名本机原件",19456,"3bb8050a0537","3234eeeb4835",699]
  ST219: ["snapshots/window-216-220/round-219/state.json","具名本机原件",15985,"84a06dd672dc","738008b0e0eb",323]
  PK219: ["snapshots/window-216-220/round-219/package.json","具名本机原件",471,"8ebda6d08042","dbde192b3c93",14]
  BIND: ["snapshots/window-216-220/round-219/dispatches/design.json","具名本机原件",550,"2d7d2859be83","694e7aa9e35b",16]
  IR: ["snapshots/window-216-220/round-219/review-handback.json","具名本机原件",1647,"39defbc825a4","c6cfeff1b774",30]
  AH: ["snapshots/window-216-220/round-219/author-handback.json","具名本机原件",1374,"4f4580baa1d3","0e7c19d6817e",27]
  AH0: ["snapshots/window-216-220/work-219/author/author-handback.json","具名本机原件",1374,"4f4580baa1d3","0e7c19d6817e",27]
  PR: ["snapshots/window-216-220/round-219/comment-exec-17-response.json","具名本机原件",2717,"33c773e37262","2a5409870fd6",47]
  PRBACK: ["snapshots/window-216-220/round-219/after-exec/comment-7879771399.json","具名本机原件",2717,"33c773e37262","2a5409870fd6",47]
  STOP: ["snapshots/window-216-220/round-219/author-stop.json","具名本机原件",2734,"dddfcb3c8c71","6fe3f0d167bc",105]
  G04: ["snapshots/window-216-220/round-219/after-exec/verified.json","具名本机原件",4448,"c2baa9f4ea22","26d4248e3b3c",241]
  OBJS: ["snapshots/window-216-220/round-219/after-exec/objects/verified.json","具名本机原件",1834,"7c9bf656dca5","9ba7aa6bc78a",54]
source_range_fields: [first_line, last_line, bytes_including_endings, LF, TAB, sha256_short12]
source_ranges:
  RC: [[18,34,522,17,36,"792d5ce9a6a9"]]
  SC: [[19,21,95,3,12,"2d5c4879d4ca"]]
  IC: [[4,7,146,4,4,"9f2105048e18"]]
  RM: [[97,105,258,9,10,"3f72e86903f2"]]
  RH: [[5,21,281,17,17,"3c8bfe480672"],[29,42,258,14,21,"45410a8fda0c"],[44,51,172,8,17,"bb0b9408009d"],[53,63,260,11,23,"a0429ff09c91"],[84,86,53,2,1,"2a8716c31e7e"],[41,41,33,1,3,"8f0d40c6a0ea"],[50,50,33,1,3,"d9d3a8e300d6"],[62,62,42,1,3,"bb579524173e"]]
  DBG: [[4,16,259,13,12,"38afef4508cc"]]
  RQ: [[1,12,252,12,4,"f392cad1780f"],[13,39,819,27,29,"c7131c382f6d"],[40,57,463,17,15,"26a659e1956b"]]
  API: [[5,11,151,7,4,"bb84a812cc7f"]]
  TT: [[53,61,145,9,36,"535bef2fadc7"]]
  INIT: [[73,83,365,11,41,"51cec25cb81a"]]
  FK: [[630,648,583,19,28,"2354cb7bc644"]]
  WC: [[25,33,363,9,36,"e8c13ccb505a"],[53,55,89,3,8,"c918e65101c7"],[68,76,269,9,29,"ff268c683275"]]
  WM: [[11,20,403,10,64,"47fb5930d8fc"]]
  WT: [[41,45,183,5,34,"e1bd3b45a43c"],[65,73,213,9,13,"e4db021ee0b1"],[178,184,224,7,44,"e09aefdc118d"],[214,217,171,4,16,"245c1bfc97ca"]]
  WQ: [[652,667,397,16,32,"d365621cbe6c"],[681,695,350,15,15,"2708092c2f76"],[700,721,653,22,54,"9d70dbab2721"],[760,765,142,6,4,"c4469a37d8f9"],[782,792,239,11,8,"11d4c89674c5"],[922,936,462,15,11,"e0633cb63639"],[948,973,603,26,39,"1ab4de740cd3"],[975,986,541,12,24,"ea13c75b4217"],[928,928,27,1,1,"2f0cecd7b89f"],[950,950,64,1,1,"7ab037398121"],[719,719,50,1,2,"8a97d0f1945f"]]
  UID: [[29,52,409,24,41,"74609ea97aed"],[32,32,25,1,1,"168ded95baf3"]]
  TF: [[39,42,129,4,3,"9649524c7a3f"],[41,41,42,1,1,"cbbe2a0a6613"]]
  TP: [[77,80,177,4,4,"7d965ab54e18"],[79,79,32,1,1,"fbc05cdd7f27"]]
  DMF: [[41,41,42,1,1,"cbbe2a0a6613"]]
  DMP: [[79,79,32,1,1,"fbc05cdd7f27"]]
  HMF: [[40,40,29,1,1,"c507a180ec1d"]]
  HMP: [[79,79,36,1,1,"274d8814828a"]]
  ORDER: [[577,610,6559,34,0,"c6043d57407f"]]
  PRO: [[15,32,1565,18,0,"320c776031ba"],[55,87,2558,33,0,"cb68d2a5842a"],[88,117,2976,30,0,"8d48091f0b02"]]
  CONV: [[3,9,1079,7,0,"3347fcb71855"],[11,25,437,15,0,"18dc7829051f"]]
  RETRY: [[53,74,2334,22,0,"55bf6a727a34"]]
  RELAY: [[34,59,2560,26,0,"21fb344ce1ea"]]
  C289: [[1,49,1859,49,0,"969db67cc261"],[257,272,3145,16,0,"bae77a4e3333"],[277,290,2142,14,0,"96e0c86a7d8c"],[320,323,218,4,0,"2e90ccb3a17c"],[354,360,1844,7,0,"ce61a580f19f"],[371,379,2819,9,0,"335d4208b7d7"],[381,417,6992,37,0,"fa5d76efface"]]
  AD218: [[1,24,1211,24,0,"e8b733fef408"],[87,96,446,10,0,"4508205d8b25"],[480,496,1819,17,0,"5eb8b4f15184"]]
  K218: [[1,28,1636,28,0,"28e3d4f2bce2"],[159,182,2136,24,0,"6764c1568d4c"]]
  C126: [[78,96,2956,19,0,"ba60484e2de1"]]
  C189: [[59,70,3160,12,0,"0eb184ab61fd"]]
  C278: [[385,395,6479,11,0,"8a3375e407a4"]]
  C281: [[911,924,11019,14,0,"ad8f0e290097"]]
  C288: [[279,283,1688,5,0,"3acb1e787fb0"]]
  T89: [[36,44,3023,9,0,"2e8586ddefed"],[48,56,3413,9,0,"df459c0e415d"],[109,118,1545,10,0,"0324bdf2ee3c"]]
  M219: [[27,63,7666,37,0,"6f71d5301849"],[96,98,267,3,0,"71f4ce78d0b5"],[133,135,225,3,0,"8b7b81643159"],[179,179,124,1,0,"8a3b666d48cc"],[195,195,108,1,0,"842fc9a156fe"],[202,202,57,1,0,"ac3614b0f9b1"],[206,206,191,1,0,"9d7febd4bb1e"]]
  T219: [[27,44,4878,18,0,"cc945797f1ab"],[49,53,757,5,0,"1f565dbb61d9"],[64,68,260,5,0,"02501964fa16"],[83,83,443,1,0,"751a7c0374d8"],[120,125,320,6,0,"531d4ff9a8ce"],[129,129,280,1,0,"d2d17dcc3b90"]]
  A219: [[51,58,68088,8,0,"3435d7ee0abe"],[60,123,94948,64,0,"1d51b5f0c298"],[68,75,11736,8,0,"67e51f87ae9b"],[92,99,12067,8,0,"aba3009cc588"],[116,124,14312,9,0,"52a7bb710176"]]
  B219: [[59,66,79384,8,0,"6a2a537083cb"],[67,138,111052,72,0,"c1bdb9a7d59f"],[139,139,2170,1,0,"30d6ea99202b"]]
  D219: [[208,378,58504,171,0,"9e67595be930"],[380,447,93766,68,0,"a14d471eb64e"],[448,452,1862,5,0,"9fd434913c6a"],[454,461,1548,8,0,"6e3902c8981a"],[463,468,25949,6,0,"ea7058d0a6a2"],[469,469,1121,1,0,"c4fbd28055fc"]]
  E219: [[196,201,25930,6,0,"bbb8b25206ed"],[268,268,339,1,0,"38b843f5cfab"],[271,271,3292,1,0,"3ec40a32a0ef"]]
  M218: [[192,192,365,1,0,"359b72a17eed"],[265,265,159,1,0,"00006d0b5f04"]]
  I219: [[1,29,803,29,0,"13ecc86b3f89"],[77,98,6234,22,0,"fcd657b1c816"],[104,138,6652,35,0,"2a52fcbe7f81"],[140,160,10360,21,0,"b6f2a76db936"],[162,338,18198,177,0,"4d0e1071db74"],[340,342,701,3,0,"fe77bf76e4ce"]]
  OWNER: [[1,42,1723,42,0,"6e0f403ec199"]]
  OWNER0: [[1,42,1723,42,0,"6e0f403ec199"]]
  CONT: [[1,12,616,12,0,"7a5942a72251"]]
  GORDER: [[1,12,635,12,0,"415860656e02"]]
  CHECK: [[1,77,3346,77,0,"7dabc7171739"]]
  ROLES: [[1,24,7069,24,0,"7c4b1f8c2384"]]
  NORM: [[1,226,6651,226,0,"a7f6c34b74f2"]]
  READ: [[1,699,19456,699,0,"3234eeeb4835"]]
  ST219: [[1,323,15985,323,0,"738008b0e0eb"]]
  PK219: [[1,14,471,14,0,"dbde192b3c93"]]
  BIND: [[1,16,550,16,0,"694e7aa9e35b"]]
  IR: [[1,30,1647,30,0,"c6cfeff1b774"]]
  AH: [[15,26,752,12,0,"0dd1e7df9db0"]]
  AH0: [[15,26,752,12,0,"0dd1e7df9db0"]]
  PR: [[1,5,263,5,0,"f444797218f9"],[28,31,957,4,0,"edcbc927ec6b"]]
  PRBACK: [[1,5,263,5,0,"f444797218f9"],[28,31,957,4,0,"edcbc927ec6b"]]
  STOP: [[1,23,994,23,0,"e281444817a9"],[84,84,44,1,0,"4650eb080917"]]
  G04: [[1,35,898,35,0,"16a219743a10"],[228,241,285,14,0,"609718379735"]]
  OBJS: [[1,54,1834,54,0,"9ba7aa6bc78a"]]
source_uses:
  RC: "普通 nice 范围、宽度、实时区上界与默认静态优先级算式"
  SC: "另一同值常量定义，核两个头的输入"
  IC: "两个常量头的包含顺序"
  RM: "两个加减默认优先级的宏及适用区间"
  RH: "三个读数函数的声明、条件体和正式引文候选"
  DBG: "前缀选择用 defined 状态，区分体的数值条件"
  RQ: "定义翻译单元、setter 完整体、注释与活动语句"
  API: "set_user_nice 的 void/long 声明"
  TT: "三个 int 优先级和无符号 rt_priority 的各自字段"
  INIT: "init_task 的三个显式初始化与注释中的 policy"
  FK: "fork 邻接注释的证据等级与批界"
  WC: "池种类、标准槽数量、同值枚举的实际使用"
  WM: "两个各自从零开始的半开枚举"
  WT: "worker.task、pool.cpu/flags/attrs 与 attrs.nice 类型"
  WQ: "槽初值、写入属性、命名后缀参数和普通池调用边"
  UID: "R219-02 的固定树全词匹配和限定投影"
  TF: "time 金丝雀一"
  TP: "time 金丝雀二"
  DMF: "现场 master 或历史 master 的独立对象和金丝雀原行"
  DMP: "现场 master 或历史 master 的独立对象和金丝雀原行"
  HMF: "现场 master 或历史 master 的独立对象和金丝雀原行"
  HMP: "现场 master 或历史 master 的独立对象和金丝雀原行"
  ORDER: "30、31 条，授权、角色、停点及实读"
  PRO: "P1–P13、正式引文与交付纪律"
  CONV: "启动抄录与逐件 YAML 头"
  RETRY: "写前、失答、退避和读回原文"
  RELAY: "固定仓库脉络和授权短通知"
  C289: "219 已发合同、同轮入口、历史签署出处和读写先后"
  AD218: "上一轮采纳与嵌入，219 实派时的成套原件"
  K218: "上一轮计数、未派与 G00 状态的当时原文"
  C126: "89 的池启动、命名和 setter 调用导航"
  C189: "137 普通 fork 的字段继承和时间片"
  C278: "tmpfs 新子 inode 的输入"
  C281: "devtmpfs 两类上下文"
  C288: "FAT mode 与 attrs 的导航边界"
  T89: "旧题已覆盖的 attrs、线程与调用点"
  M219: "三处实际主张与整件/用途级出处差异"
  T219: "全词检索、邻题来源与样本导航"
  A219: "case/edge 行与每案及全组计数"
  B219: "case 结点、八条实际箭头与每箭头八个属性行"
  D219: "旧门、同级抽样、原签索引与唯一新技术门"
  E219: "原签署时序及六个成品样本"
  M218: "R219-02 第三项的实际用量采样与原印署名"
  I219: "具名独审、六件、三项新开、六列原签母表及签署"
  OWNER: "Owner 续办原生绑定"
  OWNER0: "恢复 216–220 的原件"
  CONT: "217 原独审续办"
  GORDER: "自 218 先读后首次 G00"
  CHECK: "恢复核查的权限与计数"
  ROLES: "本人角色及 220 停点"
  NORM: "28 项实读目录及版本"
  READ: "本人逐段读账，末段确认"
  ST219: "设计取证当时 REVIEW_ADOPTED，冻结作者、G04 与采纳决定"
  PK219: "本次六件与独审标记"
  BIND: "实名设计实例"
  IR: "独审交回、开放项、裁定与原件摘要"
  AH: "EXEC-79 原单用语、组包三时标及摘要"
  AH0: "原作者原处同字节交回单"
  PR: "PR17 唯一原评身份、正文"
  PRBACK: "回读同一原评"
  STOP: "本人 G04、停笔和当时待主线验收"
  G04: "X16 现场实际回读"
  OBJS: "父提交、前树及六件验证"
---

# 290 号合同 · 第 220 批　nice、静态优先级与工作线程池的请求值

工作令第 30、31 条及 Owner 在 X16 原处的现行决定为执行源。Owner 原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48 恢复 216–220，五批节奏与换代沿用 01a277b3-3e3d-7212-8fe0-8889d75dea13。原生轮 01a2910c-366d-7f42-937a-4dc6a165447b 接续原 217 独审。本项目采用 MA 1.1-r10.359。MYOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）唯一协调和发表。后台作者按实派用 gpt-6.2-sol / max，独审和后继设计分属另外两名 gpt-6.2-astra / max 实例。仅现有订阅，客户端登记以外的后台认证 UNATTESTED。本设计人亲读 28 项、13 段，末段另次确认到第 28 项 L572。[工作令](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610)

## 发表入口和计数

219 由 MYOS2-LEAD-002-CODEX-EXEC-79（01a2916a-8273-7bd1-96cc-515c57a033bf）交六件，M/T/A/B/D/E 各 34415、25387、171420、198913、230627、111362 B，共 772124 B。exec@10f03c00a907 唯一父 de0a3519c60a，2638 个旧非树条目保全，新增六件为 2644。X16 于上海 11:31:44 实际回读，作者本人 11:32:39 另取 G04（凭据短摘要 0e6a06ad8a70），11:33:05 停笔，彼时主线验收 PENDING。I219 由 MYOS2-LEAD-002-CODEX-REVIEW-219（01a29183-134b-7ea0-a363-0e6c762cbf00，gpt-6.2-astra / max）于 11:50:30 具名。X16 已采纳有界技术 PASS_BOUNDED_SOURCE_MODEL、正式 RETURN_DOCUMENTATION。R218-01/02/03 签闭，D00-218 结清。I219 L148、150、152 新开 R219-01/02/03，组成 D00-219。219 作者和独审 P6 分别为 6/6/0。[219 唯一交付原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7879771399)

|实际计数时点|216–220|X16 累计|换代|
|---|---:|---:|---:|
|219 裁定、检查点和 290 合同发表并回读之前|3/5|18|18/20|
|上述三件实际发表、回读之后|4/5|19|19/20|
|220 裁定、检查点与 221 合同发表、回读且全部角色收尾|5/5|20|20/20|

历史 C12=9、C13=1、X14=22、X15=10。220 无五批暂停，只有 X16 成套发表、核回并另行实派才进入执行。此刻作者及独审未派、首次 G00 未取、结果目录未建。220 的工作和回读全部完成后停在派 221 之前。有遗留任务时才由 X16 办理新老对话交接，接任沿用暂停。后续如仍有任务，240、260、280 同理，第 300 批或提前完成全部分析即停。

## 新增工程问题和输入

一条工作线程记录同时可能出现 nice 的文字标记、传给 setter 的参数和任务自身的静态优先级。220 须给读者一套可以分别重算这三者的坐标。旧 C126 L78–96、T89 L40、44、54、56 已讲池槽、线程成功分支、后缀和 set_user_nice 调用；C189 L60–70 讲 fork 的时间片及记账。220 在这些边上加入普通 nice 的两组互逆式、独立任务字段读数及请求前后字段保持条件。设计时在固定 lead@4efb1ded810c 的主线目录和 exec@10f03c00a907 的工单结果目录分别整词检索 nice_to_rlimit、rlimit_to_nice、task_nice、NICE_TO_PRIO、PRIO_TO_NICE，两个目录匹配文件均为 0。检索边界以此两棵树及五个标识符为限。[既有池启动结果](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md#L36-L56)

**刻度与声明。** RC L18–34 和 SC L19–21 的同名常量取同值，IC L4–7 给包含次序。先由常量求 NICE_WIDTH、MAX_RT_PRIO、MAX_PRIO、DEFAULT_PRIO，再从 RM L97–105、RH L35–63 求 n→p→n 和 n→r→n。n 是普通 int nice，范围 −20…19。p 是 int 静态优先级，r 是 long 的 rlimit 风格整数。解释两组反函数的参数、返回类型、端点、单位步长、单调方向，并逐个覆盖 40 个普通 n。可存一份 40 行或复原规则、边界行与计数，独审必须独立核遍 40 组。交叉检验 p+r=140 及两个往返恒等。rlimit_to_nice 的形参名 prio 对应 r 刻度。init_task 在 INIT L73–83 的 prio/static_prio/normal_prio 有三个单独的显式赋值，另算其值和题设观察 task_nice 的读数。[换算函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/runqueue/runqueue.h#L33-L63)

逐案分开读 RM 两个宏、RH 中 long/long/int 三个体与 TT L55–58。RH L12 的 extern 组看 DEBUG 是否定义，L33 的函数体看 RUNQUEUE_DEFINATION 或 DEBUG 的数值条件，DBG L6–15 的前缀看是否定义。对“未定义、定义为 0、定义为 1”与有无 RUNQUEUE_DEFINATION 做 3×2 小表，分别报声明、体、PREFIX_STATIC_INLINE 的拼写。RQ L1–2 的定义单元单列。函数式算术只在假设相应体可用的分支演算。对实际编译选择、二进制、外部调用者和调度时长均留原门。

**线程池请求。** WC L29、54、73，WM L11–20 与 WQ L948–973 决定每种池两槽、i 的两次归零、std_nice 的次序。核标准槽取的枚举和值、对象身份及适用前提。WC L72 的同值枚举单列。对每案，假设所需属性对象可用，init_worker_pool 成功、路径正常、pool.cpu=2，worker.id=7，id_buf 足够。保留 WQ L922–936 写 attrs.nice 的位置、WQ L652–667 的格式串和后缀实参、L700–721 普通池有效 task 下的传参。BH 案只观察分支跳过的三个端点。CPU 非负是本题夹具，cpu<0 和 pool=NULL 的格式串只作边界定位。只叙述格式串和实参。WQ L975–986 的系统队列实例、WC 的枚举及标准高优槽分别有各自来源。

**请求和字段读数。** API L9 给 void set_user_nice(task_s *, long)。RQ L6–56 活动体中只有局部声明，回到调用方时该体内对给定任务字段的写入次数为零。标注两处 static_prio 赋值的注释位置、真实导出行及 FK L630–648 的注释边界。对每个普通池案，供应调用前的有效任务 Q 和下表字段，除本局部被审体无其他字段写。记录 long 请求值、void 回返和 Q 四字段前/后。然后题设另作一次 task_nice(Q) 观察，回到 RH L62 实际读的成员。逐件区分代码中实际调用、题设观察和纯代数推演。完整 worker 名称、调度分派、权限决定、系统启动和实物行为均在本题静态范围外。[setter 全体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/runqueue/runqueue.c#L6-L57)

|案|池|标准槽 i|独立换算 n|普通池 Q 初始 (prio, static_prio, normal_prio, rt_priority)|
|---|---|---:|---:|---|
|T01|CPU|0|-20|(119,120,123,0)|
|T02|CPU|1|-20|(119,120,123,0)|
|T03|BH|1|-20|无本案 worker task|
|T04|CPU|0|0|(119,100,123,0)|
|T05|CPU|0|0|(119,139,123,0)|
|T06|CPU|0|0|(125,139,114,0)|
|T07|CPU|1|19|(120,120,120,0)|
|T08|BH|0|19|无本案 worker task|

每案独立开始。T01/T02 只改池槽。T02/T03 以相同标准槽和 n 比池种。T04/T05 只改 static_prio。T05/T06 保持 static_prio 改另外两个 int 字段。三个域的数值即使恰好相同也用各自的类型和来源。相同的空字符串实参、BH 分支未到达和 C 的 void 返回保留三种状态。

## 两份独立图和验收量

每图都把案例、语义坐标、端点和证据物理窗写在能单独解析的冻结文件里。A 自上而下从 n 和池槽计算；B 独立从 C290 八行题面及源码常量出发，以 40 个相邻整数的秩、逆序秩、源函数读数及池分支构造实际 DOT 箭头。秩法可从 p 的低端 100 和 r 的高端 40 按 n 距 −20 的整数步数推进，恢复时反求该步数，再从同一 n 低端复原。B 自行建立八案和每个端点，禁从 A 的对象、落盘值或汇总派生。两个符号表达式与按秩法须各自说明。共同的语义键 H1–H8 如下，结构编码可以不同。

|键|方向|源级取数或有类型端点|在哪些案实取|
|---|---|---|---|
|H1|输入 n → p|RM 的 NICE_TO_PRIO，int 静态刻度|全部|
|H2|p → 恢复的 nP|RM 的 PRIO_TO_NICE，int|全部|
|H3|输入 n → r|RH 的 nice_to_rlimit，int 转 long，返回 long|全部|
|H4|r → 恢复的 nR|RH 的 rlimit_to_nice，long|全部|
|H5|标准槽 i → 池属性 q|std_nice[i] 经 int 形参写 pool->attrs->nice|全部|
|H6|q → 命名后缀实参|有效的字符串 “H” 或长度零的字符串|CPU 案|
|H7|q → setter 的请求|同一任务 Q、int 到 long 的实参和 void 回返|CPU 案|
|H8|调用后的 Q.static_prio → 题设读数|task_nice 的 int，附四字段前后与 setter 任务字段写入数|CPU 案|

候选格按（案、H 键）计。实取时 take=1，未到分支时为 0，计的是图中的依赖一次。条件先后、来源和目标都保留，空串、数值零、无实际源、void 各按类型存。多列值用一个有标签的端点呈现，表中 H7 的调用和 H8 的追加观察分别归属。每图 8 案×8 键。验收顺序固定为候选格/实取/未取/次数；CPU 单案 8/8/0/8，BH 单案 8/5/3/5，全图 64/58/6/58。两图分别按键、按案、按池和全组复算。抽 T02、T03、T05，各图逐案应为 8/8/0/8、8/5/3/5、8/8/0/8，仅此三案在一张图内合计 24/21/3/21。E、D 对两份冻结图各自记录三案的题面行、节点、实箭头/明细键、方向、具体输入、四个换算结果及 q、后缀、请求和读数八个端点，附 Q 四字段的可用性与值，分别复算。完整证据只需一处，另一件可给固定同级窗、案别及规则。不得形成 D/E 相互最终摘要依赖，也不得把图 B 只写成图 A 的说明。

## D00-219 的具名补正与独审签结

三个候选各在 220 新件给旧断言、原件身份、新说法、证据范围和 220 作者责任。将三项保持 PENDING_INDEPENDENT_REVIEW，分别由另一实例开原件判闭。旧六件、旧原评、原签、原生时标原样封存。

**R219-01　原评里的“各”。** EXEC-79 原单 AH0 与绑定件 AH 字节相同（短摘要 0e7c19d6817e）。两份 PR 取件 PR、PRBACK 指 #7879771399，同一评论，正文和交回单 L20 都写“三个样本各 24/18/6/18”。220 E 的具名勘误指回原单、原评、I219 L148 与 exec@10f03c00a907 的 A219/B219 原件。表格以图为行、W02/W05/W08/三案合计/全图为列。A 和 B 各自三案的每个单案均 8/6/2/6，三案在一张图合计 24/18/6/18，全张图 64/48/16/48。列值含义始终为候选格、实取、未取、次数。作者交回摘要、待发短报以及引用这一数值的任一文件沿用“每张图、每个案、同图三案合计”三个分母，历史 219 的总量与 220 的设计量分开。[原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7879771399)

独审从 A219 L51–58 的 case 与 H1–H8 明细重建，W02 用 L68–75，W05 用 L92–99，W08 用 L116–123。B219 case 为 L60、63、66，第 h 条箭头起始 67+9×(h−1)，W02/W05/W08 属性各偏移 +2/+5/+8，解析箭头端点、转义内层值和 selected/takes。两图各自逐案、合并三案、核全图，再对照 A219 L124、B219 L139、T219 L120–125、D219 L463–468、E219 L196–201。逐字确认旧误句，再查新件、交回和本批实发摘要的分母。三者一致后由独审单独签 R219-01，发表前的预计评论保留待回读。

**R219-02　说明文件的三类出典。** 在 220 M 与 E 写一张三行或三组的逐点对照，逐项标旧 M219 断言、220 直接重开的原件、经 T219/E219 引述的原句和其证明界面。每件只声明自己实际取过的材料。给路径/版本、导航窗、断言实取行和含行尾短摘要。M219 L27–63 没有 UID、C278、C281、C288 的实际键，L96–98 只列 T/D/E 全件，L133–135 的用途为清单及汇总。

|M219 的实际用处|220 的查证责任|
|---|---|
|L195 的“整词仅指 U L32”|time@a039d9803ade 全树按完整词查 CONFIG_MULTIUSER，列唯一文件和 UID L32 原行，L32–52 只给条件及两体。T219 L29、44、83 是相应头和旧作者断言。查询限定固定树，宏的真实取效另待证。|
|L202 三个邻题|T219 L36–38、51–53、66–68、129 把别名系到 lead@4efb1ded810c 的 C278 L385–395、C281 L911–924、C288 L279–283。逐项写各自主题，只作导航。|
|L179 提到前任署名时序|C289 L358 要求 M 交代实际用途。E219 L268、271 的具名见证给 M218 L265 10:23:55 原印时、L192 10:23:58.852 用量样本及各自的证明界面。独审原签见 I219 L142、150。已闭 R218-02 原签沿用。|

独审重取 M219 三处原断言与原头、U、三个旧合同、T219/E219 的指定行及 M218 两行、C289 旧要求，并在新 M、E 看实际消费字段。若新 M 仅经 E 或 T 引用，署明中介的冻结版、精确窗口、其实际指向的源根及可证命题。若新 M 直接重开就列直接根。核完三行、声明逐件一致才可签 R219-02。

**R219-03　交回单写成时可观察到什么。** M219 L206 指向作者交回凭据。AH L21 的 candidate_prepared_at=11:29:25.736、L22 的 candidate_readback_at=11:29:25.731、L26 的 receipt_checked_at=11:29:25.737 均为上海时间。同笔原生归属 EXEC-79 的 UUID 见首节，以下序号零起，摘要为含行尾原生记录 SHA-256 短 12。原生只取该笔四处并注明观察边界，公开件给定位和摘要。

|原生号|原行摘要|观察|
|---:|---|---|
|440|1e1b1a204e64|生成代码先 validate 六件并保存 selfcheck，取 begin=.736 组包。保存前核 selfcheck 和六件再取 .737，随后才 save 交回单及同调用再开。|
|451|490ea1121aca|11:29:11.915 已返回六件文件名和尺寸，足以定位当时已有六件。|
|466|7ebd7791e09a|11:29:28.174 已返回冻结 772124 B、交回摘要 0e7c19d6817e。|
|475|59653ce2c1ba|另一次调用于 11:29:49.440 返回同一摘要，内载读取时标 11:29:49.429。|

220 E 逐点区分六件已备、六件核回（.731）、开始组包（.736）、保存前对六件与自检的复核（.737）、已保存原单的首次返回与独立重开。签名人引用 I219 L152，禁止从回报反推确切写盘毫秒。就本批另核采样、文内署名、六件冻结、构造交回单与其独立回读。冻结后的事实可记入该作者后到的独立原生回报或 G04/停笔凭据。独审逐个核四个原生号和摘要、按行重开原单、证明六件及已写交回单的分界，并对照 220 新件与本批交回原笔，才可签 R219-03。

## 原签母表、历史技术门及本题未结

I219 L164–338 的 175 条按六列原样签署，原序及字段语义取 L162–163。用这个连续原窗、行序到限定 ID 的确定映射和当批差量可无损引用。220 作者先从同一真实发表提交取得本合同、AD219、K219，验证 I219 唯一完整嵌入 AD219，记录原件短摘要、内外起始行及字节偏移并逐行对应。旧词由原行保留，严禁把旧“本次签闭”改写成新签名。ST219 取设计当时的 REVIEW_ADOPTED 版本，精确 UTF-8 字节可从本席私有 selfcheck.json 的 observed_state_utf8 还原，后来的协调状态另行登记。175 行的签词计为 100 维持已闭、68 维持技术待证、3 本次签闭、1 本批新增技术待证、3 本批新增开放文档。216 作者冻结 89/6/66、审后 94/3/66，217 作者冻结 94/3/67、审后 97/3/67，218 作者冻结 97/3/68、审后 100/3/68。219 作者由 100/3/68（171）新增 U219-01 成 100/3/69（172），独审签结及新开后 103/3/69（175）。冻结态、审后态和发表回读分别登记。

D219 L380–447 的 68 个原门按 original.source、原文件版本/路径、物理窗含行尾摘要、exact_key 开原根，L469 的 MyOS2:219:U219-01 加入后共 69 项。每个原有类型、限定键、开始人/时刻（原件有才列）、独立判闭门、Owner 所需授权、证据、阻断/允许范围均可从固定原根解出。沿 65 个拆分索引、U216/U217 的完整原门和 U218 的原始首登记分别处理；角色缺席仍缺席。核原件而非只按 ID 计数。U214/215/216/217/218 分别保留同级见证 12/12/28/6/6 的真实根键；U219 保留 D219 L463–468 两图三案例同级见证与 L469 首登原文。D219 L452、454–461 中 U211 四个零长字符串及同级非空/布尔仍按原类型，R218-03 的历史签闭保留。几代嵌套无需逐项展开抄进每一份新图。D220 用一套紧凑索引保存根版本、定位规则、摘要、同级键及增量；独审须就每个限定 ID 重新解析根和相应同级字段。任何一项无法反解，单独列缺口。

220 仅拟首登 MyOS2:220:U220-01，范围为一次真实普通 worker 的请求 nice 与该任务实际静态读数能否归到同一调用。须由未来实派者在首登时留姓名、实例和时标，status=needs_evidence，允许本题普通值模型。重开要 Owner 指定构建和非敏感观测范围，取得同一构建的翻译单元/宏选择、pool 种类与槽/属性、同一成功 worker/task 身份、请求和本地 setter 体、相连时序中任务四字段前后及实际读数，另由具名独审核同对象与观察范围。本合同只列重开条件。若 220 六件完成并实际首登该一项，作者冻结为 103/3/70（176），作者签闭零项。三项文档候选仍待独审。220 的正式签闭、退回和审后总数以其本人原件另计。

## 六件、证据与读写顺序

结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/ 。所有成品各有协议元数据，MD 以 YAML 头、DOT 以支持的注释头、YAML 以顶层字段记本件实际消费的出典。所在文件给实际路径、分支/固定提交或具名原件、版本及行段含行尾摘要、具体用途。整件导航摘要不能替代某个陈述的实取行。先冻结 A、B，再由 T、D、E、M 核各自用到的成品，按单向顺序处理交叉引用。

|文件|职责|
|---|---|
|MANIFEST.md|六件状态、真实派工、两项实读和首次 G00 的实序、逐件消费说明、P1–P13、用量边界与署名。对 R219-02 三类用处逐点绑定原行，交付后时点另取。|
|kernel-nice-priority-scales.md|三种刻度、40 个普通值的互逆、两个控制分支、真实读写位置、八案及四个控制对。解释 init_task、BH 与 CPU 观察范围。|
|facts-and-boundaries.yaml|图 A 单独记录有类型端点、原始字段、H1–H8、候选/实取、逐案逐键及总计。|
|kernel-nice-priority-scales-paths.dot|图 B 从同题面与实际源码独立构造，可解析的真箭头与按案属性，能够单独恢复全部端点、三类池分支观察与总计。|
|deferred-findings.yaml|175 行原签可逆母表及首登差量、69 项原门、三个文档候选、两图三个样本的定位与 U220-01。|
|evidence.md|六个函数体内实际引文、两张已冻结图的独立样本、三个旧缺口的具名补正及出处，记录实际独立回查。|

E 的六个强制正式 P2 体内窗口如下。每个例子只证该语句，用邻行另证条件、实参、声明和上下文。受派作者直接按固定原字节取 1–5 行，完整保留空白、TAB、结束行、路径与符号。M/T/A/B/D/E 的计划分布为 0/0/0/0/0/6。独审复查须从本次冻结件实际匹配，新旧 P6 分开。设计 P6 为 0/0/0。

|源及符号|原行|B / LF / TAB / SHA-256 短12|限定义句义|
|---|---:|---|---|
|RH::nice_to_rlimit|41|33/1/3/8f0d40c6a0ea|由普通 nice 得到 rlimit 风格整数。|
|RH::rlimit_to_nice|50|33/1/3/d9d3a8e300d6|由 rlimit 风格整数恢复 nice。|
|RH::task_nice|62|42/1/3/bb579524173e|读 p 的 static_prio 并调用反向宏。|
|WQ::workqueue_init_early|950|64/1/1/7ab037398121|标准两槽数组初值为零及 HIGHPRI_NICE_LEVEL。|
|WQ::init_cpu_worker_pool|928|27/1/1/2f0cecd7b89f|接收的 int nice 写入本池 attrs 成员。|
|WQ::create_worker|719|50/1/2/8a97d0f1945f|用当前 worker 的任务与本池属性调用 setter。|

同轮三件由 X16 先发表且 G04。220 作者被真正派发后，本人先完成现行 28 项规范、13 段最后确认，并从同一实际发表提交全文亲读本席 C290、同轮 AD219、K219 及核 I219 原件。上述两项实读须先各自得到完整返回，随后由本人另次调用首次 G00，并记录原生号、时间及真实结论。压缩后第一次操作仅作只读恢复，结果单独返回后再续。设计席不代取首门。219 之前 C289/AD218/K218 三件版本见表头，217 原始次序例外存原笔，自 218 生效的次序沿用。

G00 核 refs/remotes/origin/time@a039d9803ade、refs/remotes/origin/master@265f8a5a04cd、历史 source-master 的 refs/heads/master@e8e60cd19540 的完整 ref、提交对象、两个金丝雀、干净工作树、目标目录不存在、写锁、在途和真实指派。TF L41、TP L79 与现场 DMF/DMP 同 Blob；历史 HMF L40、HMP L79 分开。PR base 是 de3bb1df906a。PR16 开放非草稿、head 为 agent/MYOS2-LEAD-002；PR17 开放草稿、head 为 claude/dazzling-cori-q0dnyt，两者 base=master，均须重新实取。两 PR 的 issue comments、inline comments、reviews 各分页到空，正标在原评唯一、负标为零。首次取件、派发、历史正项和当前新增动作分别计数。

G01–G03 只许阶段 2 固定文本、原字节及普通值，用私有分析工具做算术与解析。禁止执行项目程序或脚本、编译、预处理、链接、Graphviz、实机、QEMU、真实 I/O、安全测试与漏洞查找。P1 核公开成品与短报；P2 核定义体内原引；P3 同时用 ref、提交和金丝雀；P4 查条件与否定的固定范围；P5 外来结论须回原出处；P6 从实际成品复算三数及 CONV L6 的启动原句；P7 证据不足入延期；P8 保旧树只增六件；P9 记可核静态项，完整本地 P9 与项目运行 NOT_RUN；P10 文档交付；P11 首波仅导航；P12 分规模、增量和未测量；P13 据实际记录姓名、模型、档位、原生用量边界与签署。全套逐件复开，重新解析末稿全部汇总与数值并与独立重算对比，再交回。作者冻结包已写成的事实需有独立工具回报。

只由 X16 按 expected-head / force=false 写既有 exec/lead 分支与原 PR。逐一核写前父提交、本次净变动、旧树和独立固定原件。X16 与作者本人各自 G04，核活动 Contents、固定 Contents、API Blob、固定提交、讨论末空页及正负标，encoding=none 回到各自 ref 的原始字节。原作者签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING 后另派独审。独审按新六件、实际引文和两个图、三项判闭门、69 个旧技术门逐一签。技术上限 PASS_BOUNDED_SOURCE_MODEL。有文档缺口按 RETURN_DOCUMENTATION；其他静态门过且完整 P9 未跑时正式上限 PASS_PENDING_LOCAL。198 号短通知只在已有授权和渠道下由指定人办理。220 收尾与 221 合同成功回读后立即执行五批暂停与换代条件。

发表者与实派作者全文实读 63 号，按实际过程留 write_retry_log。本条保留原句。[写入重试规定](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

本席用量样本止于 2026-12-20T04:04:29.053Z，原生零起 315。累计输入 4334857、其中缓存 4003465、输出 29813、总量 4364670 token。单次输入可见最大 248569，记录窗口 258400。账户计费、父子去重、实际驻留峰值未测。

设计署名　MYOS2-LEAD-002-CODEX-DESIGN-220　01a29193-6e73-7063-ae2a-759f998c83e1　gpt-6.2-astra / max　UNATTESTED　2026-12-20T12:05:01+08:00（上海）。
