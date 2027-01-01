---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-DENTRY-TYPE-STATE-205
batch: 205
record_type: successor_execution_contract
evidence_class: 固定源码、冻结成品、具名采纳与普通值模型合同
status: final
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-205
designer_task_id: 01a278a5-8c04-7480-974d-95d277d88bc5
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-15'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
read_channel: mixed
read_channel_detail: 本机固定 Git 原件、已保存 PR/Contents/Blob 回包、原生派单与本人逐段返回。
exec_parent_short12: 37f4f7283f87
lead_design_base_short12: 966254729c45
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
current_stage: 204 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
future_author_assignment: UNASSIGNED
future_independent_reviewer: UNASSIGNED
future_author_G00: NOT_TAKEN
future_result_directory_exists_at_exec_parent: false
new_lead_files_already_at_design_base: false
next_author_hold: false
window:
- 201
- 202
- 203
- 204
- 205
design_freeze_window: 3/5
after_actual_204_and_275_G04: 4/5
historic_counts:
  C12: 9
  C13: 1
  X14: 22
  X15: 10
  X16_at_freeze: 3
  X16_after_actual_G04: 4
stop_before_author: 206
handover_if_continuing:
- 220
- 240
- 260
- 280
stop_at_or_earlier_completion: 300
owner_direct_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
inputs_read:
- Owner 在 X16 的恢复轮、现行读取包及本人派单
- 第 31 条 28 项原文和 13 段本人独立返回
- 274 和 203 采纳、检查点，冻结 204 六件、两次 G04、独审原笔及采纳
- 固定 VFS 实现及声明、相邻历史合同、两类 master 金丝雀
- 四 ref、两 PR、执行及发令原评与保存回包
prior_reviewed_exec: 37f4f7283f87
prior_exec_parent: a057d8d960e4
prior_review_sha256_short12: f998758c71dc
prior_technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
prior_formal_acceptance: RETURN_DOCUMENTATION
prior_author_P6: 5/5/0
prior_independent_P6: 5/5/0
prior_ledger_columns:
- closed_documents
- open_documents
- technical_deferred
prior_author_freeze:
- 61
- 5
- 54
prior_adopted:
- 66
- 1
- 54
successor_author_freeze_required_with_one_new_technical_item:
- 66
- 1
- 55
open_questions:
- CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01
- 继承 54 个技术待证的原证据门槛及真实实例状态
- MyOS2:205:U205-01
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
new_topic_execution_by_designer: NOT_RUN
design_reading:
  items: 28
  segments: 13
  last_entry: 27
  last_line: 572
  missing: []
  ledger_sha256_short12: 52555b980727
source_range_digest_method: 一基物理行，起讫均含，保留原字节及行尾，以 SHA-256 短12公开。
prior_signed_roles:
  author: MYOS2-LEAD-002-CODEX-EXEC-64
  author_task_id: 01a27870-0ac7-79a3-8794-b1e008e5ce21
  review: MYOS2-LEAD-002-CODEX-REVIEW-204
  review_task_id: 01a2788d-d435-7351-be26-848a5491338e
  prior_design: MYOS2-LEAD-002-CODEX-DESIGN-204
  prior_design_task_id: 01a2785b-b885-7d12-bc4f-e52cfbd41e53
fixed_source_versions:
  DC: {"path":"mykernel/fs/vfs/dcache.c","commit_short12":"a039d9803ade","blob_short12":"eca8e13627fa","sha256_short12":"c6d0e71c1642","bytes":10660,"LF":424,"original_header_or_credit":[{"lines":[1,8],"sha256_short12":"0d480a2ab6ad"}]}
  DH: {"path":"mykernel/include/linux/fs/dcache.h","commit_short12":"a039d9803ade","blob_short12":"72fdb5b01968","sha256_short12":"9c0b60332c9b","bytes":13463,"LF":415,"original_header_or_credit":[{"lines":[1,2],"sha256_short12":"e918b4ec7ff4"},{"lines":[20,27],"sha256_short12":"fafc9a52561b"}]}
  FS: {"path":"mykernel/include/linux/fs/fs.h","commit_short12":"a039d9803ade","blob_short12":"fe527991618b","sha256_short12":"a05313d1cfc5","bytes":121597,"LF":3508,"original_header_or_credit":[{"lines":[1,3],"sha256_short12":"0c2c39653d3c"}]}
  ST: {"path":"mykernel/include/uapi/linux/stat.h","commit_short12":"a039d9803ade","blob_short12":"b5e64e382942","sha256_short12":"87110b99a8a1","bytes":7595,"LF":188,"original_header_or_credit":[{"lines":[1,3],"sha256_short12":"8b1e8b7b3aab"}]}
  TY: {"path":"mykernel/include/linux/kernel/types.h","commit_short12":"a039d9803ade","blob_short12":"ef531baa8317","sha256_short12":"455ddf978d1c","bytes":6524,"LF":240,"original_header_or_credit":[{"lines":[1,3],"sha256_short12":"03e50d727c5e"}]}
  KD: {"path":"mykernel/include/linux/kernel/stat.h","commit_short12":"a039d9803ade","blob_short12":"e88b4aadd1dc","sha256_short12":"7bf3f7360c7f","bytes":1299,"LF":50,"original_header_or_credit":[{"lines":[1,6],"sha256_short12":"b8bc5a34bd9c"}]}
  VD: {"path":"mykernel/include/linux/fs/vfs_s_defs.h","commit_short12":"a039d9803ade","blob_short12":"6d97b78b923b","sha256_short12":"8705b046f1d9","bytes":1114,"LF":51,"original_header_or_credit":[{"lines":[1,6],"sha256_short12":"014012adcf8f"}]}
  LIB: {"path":"mykernel/fs/vfs/libfs.c","commit_short12":"a039d9803ade","blob_short12":"42abf318e5f1","sha256_short12":"e3f01f1e2668","bytes":6781,"LF":276,"original_header_or_credit":[{"lines":[1,5],"sha256_short12":"76b318d5d7d3"}]}
  SH: {"path":"mykernel/fs/vfs/shmem.c","commit_short12":"a039d9803ade","blob_short12":"20c907c2f8d7","sha256_short12":"3836854e7cc3","bytes":12127,"LF":478,"original_header_or_credit":[{"lines":[1,15],"sha256_short12":"74ed6d1b707c"}]}
  OPTT: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"a039d9803ade","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"original_header_or_credit":[{"lines":[1,6],"sha256_short12":"738622c7bc1a"}]}
  PANT: {"path":"mykernel/debug/panic.c","commit_short12":"a039d9803ade","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"original_header_or_credit":[{"lines":[1,15],"sha256_short12":"70a4a958b3b4"}]}
  OPTH: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"e8e60cd19540","blob_short12":"69f129d529fe","sha256_short12":"fb42dce04a4a","bytes":2546,"LF":78,"original_header_or_credit":[{"lines":[1,6],"sha256_short12":"738622c7bc1a"}]}
  PANH: {"path":"mykernel/debug/panic.c","commit_short12":"e8e60cd19540","blob_short12":"a66882bf491d","sha256_short12":"45f2862ffa29","bytes":6476,"LF":213,"original_header_or_credit":[{"lines":[1,15],"sha256_short12":"70a4a958b3b4"}]}
  OPTM: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"265f8a5a04cd","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"original_header_or_credit":[{"lines":[1,6],"sha256_short12":"738622c7bc1a"}]}
  PANM: {"path":"mykernel/debug/panic.c","commit_short12":"265f8a5a04cd","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"original_header_or_credit":[{"lines":[1,15],"sha256_short12":"70a4a958b3b4"}]}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","commit_short12":"966254729c45","blob_short12":"ddc6117ded77","sha256_short12":"199d80aca4e3","bytes":90690,"LF":610,"original_header_or_credit":[{"lines":[1,12],"sha256_short12":"d4390a3c7927"},{"lines":[603,610],"sha256_short12":"c96a36548cfc"}]}
  RETRY: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","commit_short12":"966254729c45","blob_short12":"2dd70d822b3b","sha256_short12":"a60f26834a71","bytes":6281,"LF":79,"original_header_or_credit":[{"lines":[1,14],"sha256_short12":"7f66e9646c61"}]}
  RELAY: {"path":"agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","commit_short12":"966254729c45","blob_short12":"5f2b12f75534","sha256_short12":"078c013e797e","bytes":4714,"LF":59,"original_header_or_credit":[{"lines":[1,16],"sha256_short12":"dbc15754fc31"}]}
  C56: {"path":"agent-workspace/lead/MYOS2-LEAD-002/56-user-dentry-lookup-contract.md","commit_short12":"966254729c45","blob_short12":"f4b35c0ce49a","sha256_short12":"9927e81b3a95","bytes":8710,"LF":94,"original_header_or_credit":[{"lines":[1,12],"sha256_short12":"2a2a10201971"}]}
  C58: {"path":"agent-workspace/lead/MYOS2-LEAD-002/58-user-lookup-callback-contract.md","commit_short12":"966254729c45","blob_short12":"d047afe624f2","sha256_short12":"c8d2e0ba3c3b","bytes":10304,"LF":107,"original_header_or_credit":[{"lines":[1,12],"sha256_short12":"10bec20fb526"}]}
  C61: {"path":"agent-workspace/lead/MYOS2-LEAD-002/61-user-inode-init-contract.md","commit_short12":"966254729c45","blob_short12":"000305730909","sha256_short12":"9768fd753666","bytes":12207,"LF":119,"original_header_or_credit":[{"lines":[1,12],"sha256_short12":"6f30221d291b"}]}
  C88: {"path":"agent-workspace/lead/MYOS2-LEAD-002/88-user-vfs-mutation-gates-contract.md","commit_short12":"966254729c45","blob_short12":"cc5d1fdca4e6","sha256_short12":"0af8e06c4513","bytes":12040,"LF":104,"original_header_or_credit":[{"lines":[1,12],"sha256_short12":"41fc59cbc053"}]}
  C274: {"path":"agent-workspace/lead/MYOS2-LEAD-002/274-kernel-cpu-capability-words-contract.md","commit_short12":"966254729c45","blob_short12":"b3b37cf13d67","sha256_short12":"e9a1656885d0","bytes":86061,"LF":406,"original_header_or_credit":[{"lines":[7,13],"sha256_short12":"f1bf56acb24e"},{"lines":[47,51],"sha256_short12":"5c25f442ab5e"}]}
  R203: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md","commit_short12":"966254729c45","blob_short12":"011774eefa07","sha256_short12":"3f312ed175c3","bytes":45260,"LF":273,"original_header_or_credit":[{"lines":[5,11],"sha256_short12":"23d40cc6400b"},{"lines":[95,116],"sha256_short12":"19f80a04aafb"}]}
  K203: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-cpu-cache-geometry203-reviewed-cpu-capability-words204.md","commit_short12":"966254729c45","blob_short12":"9de0c66b10fa","sha256_short12":"febcdffb05d8","bytes":10865,"LF":180,"original_header_or_credit":[{"lines":[5,11],"sha256_short12":"23d40cc6400b"}]}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","commit_short12":"966254729c45","blob_short12":"ebb0e304cf48","sha256_short12":"3a38f239f4a8","bytes":10239,"LF":117,"original_header_or_credit":[{"lines":[1,5],"sha256_short12":"33525f5d7719"}]}
  CV: {"path":"agent-workspace/conventions.md","commit_short12":"966254729c45","blob_short12":"ca21465d1319","sha256_short12":"78cf52c177ed","bytes":6041,"LF":63,"original_header_or_credit":[{"lines":[1,6],"sha256_short12":"d2685970bf04"}]}
  I204: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/MANIFEST.md","commit_short12":"37f4f7283f87","blob_short12":"656f74c28ae0","sha256_short12":"b842f165a0b5","bytes":210363,"LF":158,"original_header_or_credit":[{"lines":[7,16],"sha256_short12":"233964d6ec09"}]}
  H204: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words.md","commit_short12":"37f4f7283f87","blob_short12":"ff54ce34d364","sha256_short12":"e7b8c123b603","bytes":117443,"LF":141,"original_header_or_credit":[{"lines":[7,16],"sha256_short12":"233964d6ec09"}]}
  A204: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/facts-and-boundaries.yaml","commit_short12":"37f4f7283f87","blob_short12":"87e803782f20","sha256_short12":"c6b48c6be430","bytes":716236,"LF":2044,"original_header_or_credit":[{"lines":[7,16],"sha256_short12":"29ce16528732"}]}
  B204: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot","commit_short12":"37f4f7283f87","blob_short12":"2b76461b7c97","sha256_short12":"9fa4872c266d","bytes":716770,"LF":1252,"original_header_or_credit":[{"lines":[7,16],"sha256_short12":"55dc513f0b8b"}]}
  D204: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","commit_short12":"37f4f7283f87","blob_short12":"0c80e8b70623","sha256_short12":"0ac02c128bf1","bytes":121409,"LF":159,"original_header_or_credit":[{"lines":[7,16],"sha256_short12":"29ce16528732"}]}
  E204: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md","commit_short12":"37f4f7283f87","blob_short12":"d7fc8bd5f07c","sha256_short12":"153edc5a8cf1","bytes":202348,"LF":243,"original_header_or_credit":[{"lines":[7,16],"sha256_short12":"233964d6ec09"}]}
saved_evidence_versions:
  OWNER: {"location":"owner-resume.bound.json","sha256_short12":"f04cdec1fba7","bytes":1723,"LF":39}
  RESUME: {"location":"resume-check.json","sha256_short12":"4d108c955a93","bytes":3197,"LF":67}
  DISP: {"location":"round-204/dispatches/design.json","sha256_short12":"18eb4fa4fbea","bytes":551,"LF":16}
  STOP: {"location":"round-204/author-stop.json","sha256_short12":"e881bec2cc67","bytes":3362,"LF":129}
  G04: {"location":"round-204/after-exec/verified.json","sha256_short12":"1bd56a85b47d","bytes":3727,"LF":196}
  OBJS: {"location":"round-204/after-exec/objects/verified.json","sha256_short12":"d763d97b0016","bytes":1846,"LF":54}
  V204: {"location":"round-204/review-handback.json","sha256_short12":"efc237f3472c","bytes":2028,"LF":28}
  R204I: {"location":"round-204/reviewer-notes/original.md","sha256_short12":"f998758c71dc","bytes":40402,"LF":307}
  STATE: {"location":"round-204/state.json","sha256_short12":"c707240a4961","bytes":16426,"LF":339}
  READ: {"location":"work-204/design/read-ledger.json","sha256_short12":"52555b980727","bytes":19456,"LF":699}
  LEADREF: {"location":"round-204/after-exec/lead-ref.json","sha256_short12":"9e51ca34d92d","bytes":428,"LF":10}
  EXECREF: {"location":"round-204/after-exec/exec-ref.json","sha256_short12":"4e439dae2cb5","bytes":450,"LF":10}
  TIMEREF: {"location":"round-204/after-exec/time-ref.json","sha256_short12":"18e9ad6929e5","bytes":376,"LF":10}
  MASTERREF: {"location":"round-204/after-exec/master-ref.json","sha256_short12":"c8158acf22f3","bytes":380,"LF":10}
  P7726201996: {"location":"round-204/after-exec/comment-7726201996.json","sha256_short12":"11f77c27db63","bytes":4489,"LF":47}
  P7726204864: {"location":"round-204/after-exec/comment-7726204864.json","sha256_short12":"378c2555ba91","bytes":2224,"LF":47}
  P7726860734: {"location":"round-204/after-exec/comment-7726860734.json","sha256_short12":"9219df8eef0a","bytes":2752,"LF":47}
fixed_source_ranges:
  DC: {"266-285":"ce7949abccfc","268-270":"5e2f41237883","299-328":"1d6f75167b4e","308-312":"ff3f6cfd89de","287-297":"4feb80300d14","292-296":"d118ef47832a","330-334":"5ca2e1b32192","332-333":"b703e7e43e19","19-25":"38c4518a9558","164-191":"78b9cb19fcf4","218-222":"5f3b95bfa8ef","249-255":"bf18d272f790","362-374":"6ad7a3dd0f74","351-360":"6a318fbab26d","299-327":"895edbb63a05","180-191":"98a1a52241c3","266-296":"099569c338d4","299-334":"12ff3062429c","354-357":"7e0d0fa220db","306-308":"fe9bd43b132d","306-317":"1d92dedf4eed","307-315":"73dfae6f4334","308-309":"3790d8d02a7c","309-315":"a80015ac5151","317-322":"20905a05ba0a","301":"e795121ebd44","321-326":"d2531ad5cab4","324-327":"94e8eae4648d","354-360":"f6a08315a571"}
  DH: {"375-378":"2ea82d534e0a","377":"f11097cd2b24","66-87":"47f97589e786","89-105":"4fd5d75f12eb","116-120":"03b7b6df5577","141":"5d325373560d","174":"5b4603bfdcba","192":"80c8f6a569e8","185":"6b1e329d14ab","116-122":"e98f29eaec5c","133-141":"d5ef547b8d4f","152-158":"087cd4776bb2","162-178":"dfc27b3dce28","350-393":"dea57e2d8b8c","350-378":"4d33c335c2a2","166":"0a34be08f552","168":"ab9c71e9919e","153":"4334f6fc6bc4"}
  WO: {"574":"c21fbfce9a6a","589-596":"2d91e5c38112","603-610":"c96a36548cfc","593-596":"7303c59bc67f","603-608":"e208418e0041"}
  OWNER: {"2-15":"295c05a8d507","22-38":"85bcb4ae633d"}
  DISP: {"2-15":"fee3b443fc72"}
  C274: {"47-55":"ae1203499a7e","237-245":"8461d7816b07"}
  R204I: {"7-22":"67e1948d030e","61-68":"6b8952b4e7e5","117-123":"4191cf8fecea","137-141":"0a50e0a7705a","158-160":"a7c0d48f0c7f","117-121":"70e91541382f","119-121":"e60f1ce7d3e9","182-246":"81d5707b3458","248-303":"5d5b8e3b03d6","303-307":"088f31b35307","303-305":"5af0e2dc633c"}
  STOP: {"2-20":"4039a0b61e37","30-32":"30c9c9c1fd09","30-67":"800a3c2e9dc5"}
  G04: {"2-9":"675eb93ab967","2-60":"a6ce438e713e","177-195":"45338915a921"}
  OBJS: {"4-15":"e68828d11fe6"}
  V204: {"2-23":"be48bfa896f4"}
  STATE: {"314-337":"01d652b93cee"}
  P7726860734: {"31":"a564725885d4"}
  D204: {"33-35":"7639f9640ac9","34-36":"968f26447fde","36-96":"22ebd95a3a87","98-102":"bebd7ea213cf","104-156":"b396ecddd146","158":"84abf0e32ef0"}
  P7726201996: {"31":"5311a7377176"}
  P7726204864: {"31":"846f2c3c7691"}
  R203: {"95-116":"19f80a04aafb"}
  K203: {"1-20":"753f525b0f7d"}
  C56: {"44-50":"aa75e4b43bf5","68-76":"5aeea20e9ac0"}
  C58: {"53-61":"cedc822087d8"}
  C61: {"53-61":"7ed90b654c59"}
  C88: {"68-71":"1c96473aaaa7"}
  VD: {"4-6":"9e2a0b507d2e","20-22":"83a85e291818"}
  TY: {"29-36":"b55681b484e3","46":"476d2340cfe1","103-104":"46c8f0d25041"}
  FS: {"545-561":"ffe294576f75","1910-1912":"94624601c282","5-11":"b0203174bf99","532-535":"46b053799b34","2033":"2eb2c2cd0a4e","2084":"771f4d84beea","549-561":"0bea534da774","2027-2033":"5a36ebe417d9","533":"1bdf1ed9ec74","534":"e5c953889847"}
  KD: {"2-7":"9fb6606ab14e"}
  ST: {"7-26":"211fe3c0d2f6","8-15":"432c13e55974","20-25":"3abd83a5dca4","8-13":"193ffc28e46f","22":"65252ceaaa66","21":"ece38bf5093a"}
  OPTT: {"16-23":"04510170d75f","29-49":"ec551727c5c9","29-42":"5c8b32c3ad1d"}
  LIB: {"107-127":"a0b9950fc748","107-125":"2decc897f4bd"}
  SH: {"181-195":"132d58370c79"}
  E204: {"34-35":"990c6908486a","145-189":"f993be486134","197-241":"3321a4db1db6","133-145":"27b2846e6b68","197-211":"67d4eba9d04c","212-226":"745001809caf","227-241":"c42e0f4bb52e"}
  A204: {"1819-2044":"3fa543f05d68"}
  B204: {"1227-1252":"6562755b7d21","1237-1251":"6d10eb69b006"}
  PRO: {"22-32":"9b2b2a2f6711","55-65":"f3b00d9d6555","34-53":"4bd9afd39d46","55-95":"d45e1b21cefa","100-117":"b192a50b93e4","67-95":"95188f258743"}
  CV: {"6":"35a326e1d050"}
  PANT: {"79":"fbc05cdd7f27"}
  OPTH: {"30-40":"6c5df5c3ce1a"}
  PANH: {"79":"274d8814828a"}
  OPTM: {"29-42":"5c8b32c3ad1d"}
  PANM: {"79":"fbc05cdd7f27"}
  TIMEREF: {"2-7":"a82dfef402dd"}
  MASTERREF: {"2-7":"1fc2cc9893d7"}
  LEADREF: {"2-7":"cf8bdc8c69ca"}
  EXECREF: {"2-7":"df41a9139eb9"}
  RETRY: {"40-59":"eb3063c97a79","74":"5b7332ae86e9"}
  RELAY: {"32-45":"bcdd60705d19","47-59":"5bb644147026"}
---

# 第 205 批 · VFS 目录项的操作位、inode 类型与重复绑定

一条目录项写入链决定后续读取者能否看到普通目录、无 lookup 的目录、普通文件或其他类型。请从固定源码解释同一对象在安装操作表、绑定 inode 和再绑定后的可见状态。交付物为普通值模型、两份独立推导和可从成品直接取值的证据。另有第 204 批一项文档补正，原件索引见下表。

## 执行依据、受理范围与批次位置

MyOS2 工作令及 Owner 在 X16 的现行决定为执行源。原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 恢复 201–205。主线 MYOS2-LEAD-002，工单 MYOS2-LEAD-002-CORE-CHECK-01，后继 CORE-KERNEL-DENTRY-TYPE-STATE-205。第 31 条规定作者、独审、设计三席实署并相互分离。各实读现行 16 项 MyOS2 规范、工作令至 L610、MyOS2 正式采用的 MA 1.1-r10.359 共用全文及接收配套、指定 Mne 局部和各自实际材料。每席保留分段原文返回、原生定位、末完整行、缺段及另次确认。压缩先仅恢复，读回内容单独返回后续办。 [WO L574](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574) [WO L589–596](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L589-L596) [WO L603–610](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610) OWNER L2–15（295c05a8d507）

本合同由 MYOS2-LEAD-002-CODEX-DESIGN-205（01a278a5-8c04-7480-974d-95d277d88bc5，gpt-6.2-astra / max）设计。设计席实读 28 项、13 段，末项 L572，读账短摘要 52555b980727。X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）独占协调、流程验核、采纳、用量登记与原两分支 PR 的发表。型号、档位按本机实报，后台认证 UNATTESTED。原设计席 DESIGN-204 为 01a2785b-b885-7d12-bc4f-e52cfbd41e53，保留 274 原署。 DISP L2–15（fee3b443fc72） [C274 L47–55](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/274-kernel-cpu-capability-words-contract.md#L47-L55) R204I L7–22（67e1948d030e）

204 作者 EXEC-64（01a27870-0ac7-79a3-8794-b1e008e5ce21，gpt-6.2-sol / max）在 exec 37f4f7283f87 交六件，父 a057d8d960e4，旧树 2,548 项比齐，新树 2,554 项，只增加六件共 2,084,569 字节。X16 的 G04 为上海 15:12:54，作者另次亲取 G04 为 15:13:46，已 STOP_WRITING。204 独审 MYOS2-LEAD-002-CODEX-REVIEW-204（01a2788d-d435-7351-be26-848a5491338e，gpt-6.2-astra / max）的原笔 40,402 字节、307 LF，短摘要 f998758c71dc。X16 已采纳技术 PASS_BOUNDED_SOURCE_MODEL、正式 RETURN_DOCUMENTATION。作者、独审 P6 各 5/5/0。 STOP L2–20（4039a0b61e37） STOP L30–32（30c9c9c1fd09） G04 L2–9（675eb93ab967） OBJS L4–15（e68828d11fe6） V204 L2–23（be48bfa896f4） STATE L314–337（01d652b93cee） P7726860734 L31（a564725885d4） [204 作者交付原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7726860734)

八单案和三复探每路 242 个能力末字、22 个旁字段末值，589 写、203 值变。两张全图各 120 格、70 正、50 零、406 次，两份样本各 45 格、26 正、19 零、152 次。五项 R203 均已由 REVIEW-204 签闭。独审原笔 L119–121 只留下 B 图 47 笔定位的 R204-01。作者按 ID 延续三栏，各阶段顺序为已闭文档、开放文档、技术待证。203 冻结 58/3/53，203 采纳 61/5/53，204 冻结 61/5/54，204 采纳 66/1/54，205 作者冻结要求 66/1/55。 R204I L61–68（6b8952b4e7e5） R204I L117–123（4191cf8fecea） R204I L137–141（0a50e0a7705a） R204I L158–160（a7c0d48f0c7f） [D204 L33–35](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L33-L35)

本设计封稿时窗进度 3/5、X16 设计 3。第 204 批裁定和 275 经同轮实际发表且回读后才计 4/5、X16 设计 4。C12=9、C13=1、X14=22、X15=10。205 作者、独审均未派，首次 G00 为 NOT_TAKEN，205 无 HOLD。X16 待上述回读并正式派 205 作者后，由作者本人取首次 G00。205 裁定与 276 号合同实际回读才计 5/5、X16 设计 5，停在 206 作者派单前。后续如分析未完，220、240、260、280 各批收尾、发表回读后交接；到 300 或提前全部完成即停报、等新决定。用量按角色去重，配额按重置窗分列。 OWNER L22–38（85bcb4ae633d） [WO L593–596](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L593-L596) [WO L603–608](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L608)

作者与独审分别从实际发布本 275 的同一 lead 提交重取合同、[204 裁定](reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md) 和[同轮检查点](checkpoints/2026-12-15-cpu-capability-words204-reviewed-dentry-type-state205.md)。以具名原笔完整字节在裁定中唯一匹配，在各消费件登记实际 commit、Blob、字节/LF、原笔短摘要、嵌入起行和实际外层绝对行。本文的 R204I 行数是原笔相对行，按“外层起行＋原行−1”换算。205 作者首次 G00 独立留存实见两条新发令、导航评论。上一轮 274/203 的实际基线为 lead@966254729c45。 P7726201996 L31（5311a7377176） P7726204864 L31（846f2c3c7691） [C274 L237–245](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/274-kernel-cpu-capability-words-contract.md#L237-L245) [R203 L95–116](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md#L95-L116) [K203 L1–20](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-cpu-cache-geometry203-reviewed-cpu-capability-words204.md#L1-L20) [203 裁定与 274 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7726201996) [对应导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7726204864)

## 选题边界和必须读取的定义

在 lead@966254729c45 的主线目录直接子级，对全部 210 份“数字开头、以 -contract.md 结尾”合同作逐字节子串检索。d_set_d_op、d_flags_for_inode、__d_set_inode_and_type、d_instantiate、d_is_autodir、d_can_lookup、DCACHE_ENTRY_TYPE、IOP_NOFOLLOW、DCACHE_OP_WEAK_REVALIDATE 各零命中。56 验收过 __myos_d_alloc 的初值，88 把它作为名字来源，58 验收 FAT lookup 的实际绑定和对原 dentry 的填充，61 验收 inode 构造与字段初值。本批承接正常初值，集中验收七个操作位、inode 操作缓存、类型替换及读者在再绑定后看见的组合。普通值覆盖真实写入职责，目录扫描、分配器、挂载和路径解析留在各原边界。 [C56 L44–50](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/56-user-dentry-lookup-contract.md#L44-L50) [C56 L68–76](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/56-user-dentry-lookup-contract.md#L68-L76) [C58 L53–61](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/58-user-lookup-callback-contract.md#L53-L61) [C61 L53–61](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/61-user-inode-init-contract.md#L53-L61) [C88 L68–71](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/88-user-vfs-mutation-gates-contract.md#L68-L71)

固定 time@a039d9803ade。所有题值均为单线程、实存普通对象的字段，指针等号指同一符号对象，不造机器地址。所选模型采用 32 位无符号 d_flags、i_flags、umode_t，16 位无符号 i_opflags，数值按标示进制与宽度解释。这是题设的 x86-64 普通值投影。类型别名、字段声明、操作表成员和模式宏须回各自定义。stat.h 的模式宏只在 L7 所给条件成立的文本臂消费，另报该条件为假时这份头对本组名字的贡献。CMake 的 C 与 ASM 两组和 Debug/Release 分开实读，不预处理或断言实际编译产物。 [VD L4–6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/vfs_s_defs.h#L4-L6) [VD L20–22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/vfs_s_defs.h#L20-L22) [TY L29–36](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L29-L36) [TY L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) [TY L103–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L103-L104) [FS L545–561](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L545-L561) [FS L1910–1912](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1910-L1912) [DH L66–87](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L66-L87) [DH L89–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L89-L105) [DC L19–25](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L19-L25) [FS L5–11](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L5-L11) [KD L2–7](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/stat.h#L2-L7) [ST L7–26](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L7-L26) [OPTT L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) [OPTT L29–49](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L29-L49)

1. 成功初始化只取 __myos_d_alloc 的 d_flags、d_inode、d_parent、d_sb、d_op，定位注释中的 s_d_op 设置。d_alloc_pseudo 只在成功普通对象上贡献 NORCU 的种子。实际调用边分别取 simple_lookup 中的长度门、s_d_op 门及 simple_dentry_operations 的 d_delete 初始化，shmem_mknod 中的非空 inode 门，d_make_root 中的非空门和 d_alloc_anon 的正常来源。报告这些实存调用点与后面的显式模型调用的关系，注明符号表成员与执行回调的区别。仅取直接边和正常对象的入口条件，无需递归分配、引用、文件系统查找。 [DC L164–191](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L164-L191) [DC L218–222](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L218-L222) [DC L249–255](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L249-L255) [DC L362–374](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L362-L374) [LIB L107–127](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L107-L127) [SH L181–195](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L181-L195)
2. 取 d_set_d_op 的声明和整个活动定义。分开读 d_op 指针赋值、空 op 提前返回、非空表的七个成员测试及各自的按位或写。按源码次序列 hash、compare、revalidate、weak_revalidate、delete、prune、real 的声明、测试行、写入行、掩码定义行和常量。d_init 与 d_automount 也有成员声明，说明这两项在所读函数体对位的作用。逐写保留写前、所取掩码、写后和等值写。 [DH L89–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L89-L105) [DH L116–120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L116-L120) [DH L141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L141) [DH L174](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L174) [DH L192](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L192) [DC L266–285](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L266-L285)
3. 分开公开 void d_instantiate 的入口守卫、内部 __d_instantiate 的双助手、d_flags_for_inode 的 unsigned 返回和 __d_set_inode_and_type 的指针及缓存写。目录分支的 IOP_LOOKUP 既影响 lookup 成员读取，又可能被写回；非目录分支的 IOP_NOFOLLOW、S_ISREG、S_IFLNK 输入及最终类型需各自定位。将 IS_AUTOMOUNT 的原始掩码值与 C 条件真假、AUTODIR 类型、操作表的 d_automount 成员分别登记。公共空 inode 路径与直接给静态 helper 空指针的函数体答案分别标为 public 与 helper-only，后者不入案件和图计数。 [DH L185](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L185) [DC L287–297](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L287-L297) [DC L299–328](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L299-L328) [DC L330–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L334) [DC L351–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L351-L360) [FS L532–535](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L532-L535) [FS L1910–1912](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1910-L1912) [FS L2033](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2033) [FS L2084](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2084) [ST L8–15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L8-L15) [ST L20–25](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L20-L25)
4. 从 d_flags 的原值依次取清除位和加入值。枚举 DCACHE_ENTRY_TYPE 的七个已命名编码、独立的 DCACHE_FALLTHRU、DCACHE_NEED_AUTOMOUNT、DCACHE_NORCU 及各题给普通位的定义。逐种说明哪些能由本次分类助手生成、哪些可作已存输入直接观察。独立读取 __d_entry_type、d_is_miss、d_is_whiteout、d_can_lookup、d_is_autodir、d_is_dir 的定义及短路执行顺序，区分“查询一个 getter 的返回”与“其在组合 getter 中有无被实际求值”。读至注释区标明活动界限。 [DH L116–122](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L116-L122) [DH L133–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L133-L141) [DH L152–158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L152-L158) [DH L162–178](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L162-L178) [DH L350–393](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L350-L393) [DC L292–296](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L292-L296) [DC L299–327](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L299-L327)

## 八个单案与两个连续复核

每案先登记初始 dentry，再显式调用一次 d_set_d_op(D, op)，然后调用一次 d_instantiate(D, inode_arg)。两次调用之间读取一次 dentry 投影，两个端点也各读一次。七个回调依程序次序记 H/C/R/W/D/P/X，其余对象字段均有效、不在本案写域。表名和符号指针都只用于普通值。N 表示空表指针，Z 为非空表，七项皆空，仅 d_init 与 d_automount 两个额外成员非空。S 为仓内 simple_dentry_operations，实际只有 d_delete，HWR 含 hash、weak_revalidate、revalidate，CPX 含 compare、prune、real，ALL 含七项。除此枚举外其余成员一律空。旧表 OLDOP 是独立有效表，无读取需要。 [DC L266–285](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L266-L285) [DH L89–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L89-L105) [LIB L107–125](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L107-L125)

d_flags、i_opflags、i_flags 列写固定宽度十六进制，i_mode 写八进制，lookup 只给有效 i_op 表的成员存在性。NULL 实参时 inode 各列为“不适用”。C01 初态来自成功普通分配，C06 来自成功 pseudo 分配。其余为明确给定的独立对象投影。所有 D 的 d_parent、d_sb 分别固定为 P、SB 作控制，其中成功分配初始的 P 即 D 自身。每个实参 inode 的 i_op 指向有效的本案只读表（初始身份记 OPS_ 加 inode 标识，P01 第 1 步替换为 OPS_I3B）；输入时表示“有”的 lookup 为可区分的符号函数指针，只观察存在性。C07 的 0x20 为另一个保留观测位。 [DC L180–191](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L180-L191) [DC L249–255](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L249-L255) [FS L549–561](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L549-L561) [FS L2027–2033](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2027-L2033)

| 案 | 初 d_flags | 初 d_op | 初 d_inode | 本次 op | 本次 inode | i_mode | i_opflags | lookup | i_flags |
|---|---|---|---|---|---|---|---|---|---|
| C01 | 00000000 | NULL | NULL | N | NULL | — | — | — | — |
| C02 | 41100000 | OLDOP | NULL | Z | NULL | — | — | — | — |
| C03 | 41000040 | NULL | NULL | HWR | I3 | 0040750 | 0008 | 有 | 00000800 |
| C04 | 01600004 | OLDOP | OLD4 | CPX | I4 | 0040700 | 0001 | 无 | 00000000 |
| C05 | 00120010 | NULL | NULL | ALL | I5 | 0040755 | 0003 | 无 | 00000000 |
| C06 | 40000000 | NULL | NULL | S | I6 | 0100644 | 0008 | 无 | 00000000 |
| C07 | 01300004 | OLDOP | OLD7 | HWR | I7 | 0100600 | 0005 | 有 | 00000820 |
| C08 | 01400008 | OLDOP | OLD8 | S | I8 | 0120777 | 0008 | 有 | 00000000 |

连续复核的每一步也按上述两个公共入口的顺序，取 T0、T1、T2 三个时点；不重置未指定字段。两路各自搬运自身上一步的状态，列本次替换、继承及新关联对象。连续案单独报阶段、步数、前后值、写/变/等值写，双图只计 C01–C08。这个调用序列是题给普通值实验，实际 VFS 生命周期和可达性留待相应证据。

- P01 从本路 C03 的末态开始。第 1 步 op=Z，inode_arg 仍为同一个 I3。只将 I3.i_op 授给另一有效表（lookup 无），I3.i_mode、i_flags、i_opflags 承前；记录本步是否读 lookup。第 2 步 op=N，inode_arg=NULL。跟踪旧七位、d_op、d_inode、已缓存 IOP_LOOKUP、类型、NEED_AUTOMOUNT 及读者，报告两步中 dentry 和 I3 的实际源写和等值写。
- P02 从本路 C04 的末态开始。第 1 步 op=ALL，inode_arg=J（独立对象，i_mode=0100640、i_opflags=0000、i_flags=00000800、i_op 有效且 lookup 无）。第 2 步 op=S，inode_arg=K（另一独立对象，i_mode=0040710、i_opflags=0000、i_flags=00000000、i_op 有效且 lookup 无）。携带完整 D、I4 和 J 的已得状态，明确本步的 type_flags 新值、掩码后的保留位、加入后 d_flags、I4/J/K 的身份和缓存。对照 C04 的同类目录状态，说明普通输入中“该位由本次 inode 新贡献”和“该位从既有 dentry 承接”怎样从记录区分。

A 路按源序记录短路、每个源赋值和存储对象。每个分支给数值操作数、测试结果、是否求值及未到达的直接阻断条件。B 路从本路独立输入先解七个回调的存在性和 dentry 的位域、再由 i_mode 类别和进入时 i_opflags 的真值表求类型、要写的 inode 位和读者，分别合并“保留”和“新贡献”位，凭 B 的本路状态续算 P01/P02。B 的正文或成品应能在遮住 A 时单独取值、复核分支和写事件。步骤中每个真正的字段存储计写 1，写前后不同计变 1，相同计等值写 1。临时变量、测试、函数返回和取投影均不计对象存储。P01 外给 i_op 变化在“外给输入”列，不混入源写。各路列每案、每步及合计，直接从冻结细节重算。 [DC L266–296](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L266-L296) [DC L299–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L299-L334) [DC L351–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L351-L360) [DH L350–378](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L350-L378)

每一 T0/T1/T2 必须给 D 身份、d_flags 全字、类型字段、七项操作位集合、FALLTHRU/NEED_AUTOMOUNT/NORCU、d_op/d_inode 身份、父与 sb 控制、五个布尔读者和 d_is_dir 第二个操作数是否求值。对本案 inode 及连续案受影响的旧 inode 给 i_opflags、i_mode、i_flags、i_op 身份，记录私有助手的 add_flags 或确切旁路，列进入时的输入、存储和等值写。分开建公共 void 返回、静态助手 unsigned 返回和 lookup 成员读取；模型没有实际回调调用。主表每案至少呈现 T1/T2 关键值与一个变化原因，成品 A、B 各自完整承载可机器解析的时点和源引用。

## 两份有向图和原格索引

A 是 facts-and-boundaries.yaml 的独立结构化图，B 是 kernel-dentry-type-state-paths.dot 的实际 DOT 节点、有向边、边 id 与可解码属性。二者刻画 d_instantiate 的“公开入口→分类→存储→void 返回”。操作表安装属于上一阶段，作为每案入口数据列出。逐图保留 9 个显式节点 P、D、K、L、N、T、A、W、R。P 为入口，R 为唯一终点。下表两端相同的有向边须按不同 id 计数。各边每案记录 reached、真值及操作数、穿越次数 0 或 1、旁路原因，跳过的节点不得填成已求值。每条证据把源表达式和掩码/类型定义分别绑定。 [DC L299–328](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L299-L328) [DC L330–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L334) [DC L351–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L351-L360) [DC L292–296](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L292-L296)

| 边 | 有向 | 该边的条件或动作 | 实际源位置 |
|---|---|---|---|
| e01 | P→R | 公开入口的 inode_arg 为空，直接返回 | [DC L351–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L351-L360) |
| e02 | P→D | inode_arg 非空，调用内部实例化并请求分类 | [DC L354–357](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L354-L357) [DC L330–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L334) |
| e03 | D→K | S_ISDIR 真，进入目录缓存测试 | [DC L306–308](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L306-L308) [ST L8–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L8-L13) [ST L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L22) |
| e04 | D→N | S_ISDIR 假，进入非目录缓存测试 | [DC L306–317](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L306-L317) [ST L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L22) |
| e05 | K→A | IOP_LOOKUP 已有，直至共同 automount 检查 | [DC L307–315](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L307-L315) [FS L533](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L533) |
| e06 | K→L | IOP_LOOKUP 尚缺，读取 i_op 的 lookup 成员 | [DC L308–309](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L308-L309) [FS L533](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L533) [FS L1910–1912](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1910-L1912) |
| e07 | L→A | lookup 为空，改选 AUTODIR，走共同尾部 | [DC L309–315](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L309-L315) [DH L166](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L166) |
| e08 | L→A | lookup 非空，将 IOP_LOOKUP 写回，走共同尾部 | [DC L309–315](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L309-L315) [FS L533](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L533) |
| e09 | N→T | IOP_NOFOLLOW 原缺，写回后进入 S_ISREG | [DC L317–322](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L317-L322) [FS L534](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L534) |
| e10 | N→T | IOP_NOFOLLOW 已有，直接进入 S_ISREG | [DC L317–322](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L317-L322) [FS L534](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L534) |
| e11 | T→A | S_ISREG 真，保持初始化的可加入类型 | [DC L301](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L301) [DC L321–326](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L321-L326) [ST L21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L21) |
| e12 | T→A | S_ISREG 假，选 SPECIAL 后进入共同尾部 | [DC L321–326](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L321-L326) [ST L21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L21) [DH L168](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L168) |
| e13 | A→W | IS_AUTOMOUNT 非零，将 NEED_AUTOMOUNT 合入本次分类 | [DC L324–327](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L324-L327) [FS L2033](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2033) [FS L2084](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2084) [DH L153](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L153) |
| e14 | A→W | IS_AUTOMOUNT 为零，返回已有分类 | [DC L324–327](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L324-L327) [FS L2033](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2033) [FS L2084](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2084) |
| e15 | W→R | 存入 inode 和新 d_flags，由公共调用返回 | [DC L292–296](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L292-L296) [DC L330–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L334) [DC L354–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L354-L360) |

每图为 8 案 × 15 条 = 120 格，另样 C02/C03/C08 各 15 条 = 45 格。冻结 A、B 完整字节后才编 evidence 中的两份样本，分别登记两图的实际文件、版本、数据区和边区首末行、含行尾短摘要。分别重算每案及各自全图的格数、正、零、穿越数，另报两份样本的四数。核节点集合、显式有向源与目标、平行边、不同源/目标、每案 P 出与 R 入均 1，其余节点的流入=流出，所有坐标并集正确。对冻结 B 须解析真正的节点、边声明和属性，不运行 Graphviz。两样本逐格记图、案、边号、条件、源/目标、实值、未达或旁路、物理行、行段短摘要、容器的确切根和根内指针。B 的边推荐“物理行＋实际外层 id/端点＋解码 record 根＋记录内指针”，B 的操作数若在头部，单独指定头部声明根和实际物理行。任何自定义路径只有在成品明确声明并能从实体无歧义复建时才有效。样本之外的全图仍由每一实体直接重算，不能把 A 的结果转贴到 B。

## R204-01 的旧原件与逐笔补正

唯一开放文档为 CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01。正式状态 OPEN_AWAITING_INDEPENDENT_REVIEW。E204 头 L34 的两个原格入口和 L197–241 各行 origin.pointer 同指 B204 一个未声明的根。A204 为 YAML 文档，B204 有注释头 YAML 根、另有 15 个 DOT 实体边 record 的 JSON 根。旧 B 的操作数在头部 cases，真实格在粒度为一条边的 record。两个位置可分别重现。“原件”指 exec@37f4f7283f87 的冻结字节，具名裁定指同轮发布的 R204I 及 X16 采纳。E204 头、原样本、A204 成品和 B204 成品均列于本合同版本表。 R204I L117–123（4191cf8fecea） [E204 L34–35](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L34-L35) [E204 L145–189](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L145-L189) [E204 L197–241](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L197-L241) [A204 L1819–2044](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/facts-and-boundaries.yaml#L1819-L2044) [B204 L1227–1252](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot#L1227-L1252)

下表为 47 个合同输入坐标，行号从 1 起，摘要均为含原行行尾的 SHA-256 前 12 位。前两行按 E204 L34 的 /frozen_graph_versions/B/reading_zones/{first_edge_cells,last_edge_cells} 中的 pointer 取原值，余行按 E204 的该行 JSON 的 /origin/pointer 取原值。表内 B 行的每一旧值分别从 B 头和 B 实体 record 解析，均缺 graph_edges。补正选择 B 物理行、核外层 id 和端点、解码 record，再从“新指针”取本案。A 行是同坐标的原对照物理行，A 的完整旧指针仍从 A 的 YAML 文档根解析。首末两项与样本中同坐标的项按各自原出处独立保留。穿越列的括号标出未到达的门。

| 序 | E204 行 / 行摘要 | A204 行 | 冻结 B204 行 / 行摘要 | id · 有向端点 | 旧指针 | record 中新指针 | 穿越 |
|---|---|---|---|---|---|---|---|
| 01 | 34 / 035a5de6412a | 1827 | 1237 / 1624a21c6586 | e01 · F→V | /graph_edges/e01/coordinates/C01 | /coordinates/C01 | 0 |
| 02 | 34 / 035a5de6412a | 2044 | 1251 / 37fe42270bdf | e15 · L→R | /graph_edges/e15/coordinates/C08 | /coordinates/C08 | 1 |
| 03 | 197 / ad7ae1d0d03f | 1828 | 1237 / 1624a21c6586 | e01 · F→V | /graph_edges/e01/coordinates/C02 | /coordinates/C02 | 1 |
| 04 | 198 / 74e44b514ead | 1843 | 1238 / b2cb1cbe4a55 | e02 · F→G7 | /graph_edges/e02/coordinates/C02 | /coordinates/C02 | 0 |
| 05 | 199 / 0a1a7251d816 | 1858 | 1239 / 3338192826ce | e03 · V→G7 | /graph_edges/e03/coordinates/C02 | /coordinates/C02 | 0 |
| 06 | 200 / 6bcd2c3f31fa | 1873 | 1240 / 4a2131282dcf | e04 · V→G7 | /graph_edges/e04/coordinates/C02 | /coordinates/C02 | 1 |
| 07 | 201 / e487c6a1b3c2 | 1888 | 1241 / 48ec897f0584 | e05 · G7→G8 | /graph_edges/e05/coordinates/C02 | /coordinates/C02 | 0 |
| 08 | 202 / 06f87df593dd | 1903 | 1242 / 458c82e55a47 | e06 · G7→G8 | /graph_edges/e06/coordinates/C02 | /coordinates/C02 | 1 |
| 09 | 203 / f2b755dca979 | 1918 | 1243 / 6f1a8bf79d33 | e07 · G8→GA | /graph_edges/e07/coordinates/C02 | /coordinates/C02 | 0 |
| 10 | 204 / 8a9752a6779e | 1933 | 1244 / c3d958f41349 | e08 · G8→GA | /graph_edges/e08/coordinates/C02 | /coordinates/C02 | 1 |
| 11 | 205 / 0a4aaa0d30c3 | 1948 | 1245 / 66504f2c0aa8 | e09 · GA→GF | /graph_edges/e09/coordinates/C02 | /coordinates/C02 | 0 |
| 12 | 206 / fe698b6a021b | 1963 | 1246 / 7e09086bc4cf | e10 · GA→GF | /graph_edges/e10/coordinates/C02 | /coordinates/C02 | 1 |
| 13 | 207 / 52c161a1fb2f | 1978 | 1247 / 51c573e5310c | e11 · GF→L | /graph_edges/e11/coordinates/C02 | /coordinates/C02 | 0 |
| 14 | 208 / 9cff205e1a5a | 1993 | 1248 / 040095a7dc60 | e12 · GF→L | /graph_edges/e12/coordinates/C02 | /coordinates/C02 | 1 |
| 15 | 209 / a9634a7e5041 | 2008 | 1249 / 7ac7318c2bb0 | e13 · L→B | /graph_edges/e13/coordinates/C02 | /coordinates/C02 | 22 |
| 16 | 210 / ddca9f934a8d | 2023 | 1250 / baea5988ea14 | e14 · B→L | /graph_edges/e14/coordinates/C02 | /coordinates/C02 | 22 |
| 17 | 211 / 12260d419a26 | 2038 | 1251 / 37fe42270bdf | e15 · L→R | /graph_edges/e15/coordinates/C02 | /coordinates/C02 | 1 |
| 18 | 212 / 3124146373f0 | 1831 | 1237 / 1624a21c6586 | e01 · F→V | /graph_edges/e01/coordinates/C05 | /coordinates/C05 | 1 |
| 19 | 213 / 8f9b50324bc7 | 1846 | 1238 / b2cb1cbe4a55 | e02 · F→G7 | /graph_edges/e02/coordinates/C05 | /coordinates/C05 | 0 |
| 20 | 214 / ed86f545cd91 | 1861 | 1239 / 3338192826ce | e03 · V→G7 | /graph_edges/e03/coordinates/C05 | /coordinates/C05 | 1 |
| 21 | 215 / d1209a77d3cb | 1876 | 1240 / 4a2131282dcf | e04 · V→G7 | /graph_edges/e04/coordinates/C05 | /coordinates/C05 | 0 |
| 22 | 216 / 3d83020acba4 | 1891 | 1241 / 48ec897f0584 | e05 · G7→G8 | /graph_edges/e05/coordinates/C05 | /coordinates/C05 | 1 |
| 23 | 217 / 3511e75576d5 | 1906 | 1242 / 458c82e55a47 | e06 · G7→G8 | /graph_edges/e06/coordinates/C05 | /coordinates/C05 | 0 |
| 24 | 218 / a21efcf4ed55 | 1921 | 1243 / 6f1a8bf79d33 | e07 · G8→GA | /graph_edges/e07/coordinates/C05 | /coordinates/C05 | 1 |
| 25 | 219 / ae6050926f8c | 1936 | 1244 / c3d958f41349 | e08 · G8→GA | /graph_edges/e08/coordinates/C05 | /coordinates/C05 | 0 |
| 26 | 220 / d534a992835c | 1951 | 1245 / 66504f2c0aa8 | e09 · GA→GF | /graph_edges/e09/coordinates/C05 | /coordinates/C05 | 0 |
| 27 | 221 / f0deab6a334c | 1966 | 1246 / 7e09086bc4cf | e10 · GA→GF | /graph_edges/e10/coordinates/C05 | /coordinates/C05 | 1 |
| 28 | 222 / dc1421635005 | 1981 | 1247 / 51c573e5310c | e11 · GF→L | /graph_edges/e11/coordinates/C05 | /coordinates/C05 | 0 |
| 29 | 223 / 1ed86f75b989 | 1996 | 1248 / 040095a7dc60 | e12 · GF→L | /graph_edges/e12/coordinates/C05 | /coordinates/C05 | 1 |
| 30 | 224 / 950ac53d380a | 2011 | 1249 / 7ac7318c2bb0 | e13 · L→B | /graph_edges/e13/coordinates/C05 | /coordinates/C05 | 22 |
| 31 | 225 / 2837a86f1d68 | 2026 | 1250 / baea5988ea14 | e14 · B→L | /graph_edges/e14/coordinates/C05 | /coordinates/C05 | 22 |
| 32 | 226 / 1d38cace51a9 | 2041 | 1251 / 37fe42270bdf | e15 · L→R | /graph_edges/e15/coordinates/C05 | /coordinates/C05 | 1 |
| 33 | 227 / 34b29daca472 | 1834 | 1237 / 1624a21c6586 | e01 · F→V | /graph_edges/e01/coordinates/C08 | /coordinates/C08 | 0 |
| 34 | 228 / 21a8ad6019c6 | 1849 | 1238 / b2cb1cbe4a55 | e02 · F→G7 | /graph_edges/e02/coordinates/C08 | /coordinates/C08 | 1 |
| 35 | 229 / ce28100edb25 | 1864 | 1239 / 3338192826ce | e03 · V→G7 | /graph_edges/e03/coordinates/C08 | /coordinates/C08 | 0（V 未到达） |
| 36 | 230 / 9d07ca4a6dfd | 1879 | 1240 / 4a2131282dcf | e04 · V→G7 | /graph_edges/e04/coordinates/C08 | /coordinates/C08 | 0（V 未到达） |
| 37 | 231 / e43ddc945a8b | 1894 | 1241 / 48ec897f0584 | e05 · G7→G8 | /graph_edges/e05/coordinates/C08 | /coordinates/C08 | 1 |
| 38 | 232 / fdee1248fc19 | 1909 | 1242 / 458c82e55a47 | e06 · G7→G8 | /graph_edges/e06/coordinates/C08 | /coordinates/C08 | 0 |
| 39 | 233 / f9fa2c5a3c2e | 1924 | 1243 / 6f1a8bf79d33 | e07 · G8→GA | /graph_edges/e07/coordinates/C08 | /coordinates/C08 | 1 |
| 40 | 234 / 4bc5bf541f87 | 1939 | 1244 / c3d958f41349 | e08 · G8→GA | /graph_edges/e08/coordinates/C08 | /coordinates/C08 | 0 |
| 41 | 235 / 65b583bcdc2b | 1954 | 1245 / 66504f2c0aa8 | e09 · GA→GF | /graph_edges/e09/coordinates/C08 | /coordinates/C08 | 1 |
| 42 | 236 / a9076f4e00e3 | 1969 | 1246 / 7e09086bc4cf | e10 · GA→GF | /graph_edges/e10/coordinates/C08 | /coordinates/C08 | 0 |
| 43 | 237 / 98216085f998 | 1984 | 1247 / 51c573e5310c | e11 · GF→L | /graph_edges/e11/coordinates/C08 | /coordinates/C08 | 1 |
| 44 | 238 / b8f20b77e147 | 1999 | 1248 / 040095a7dc60 | e12 · GF→L | /graph_edges/e12/coordinates/C08 | /coordinates/C08 | 0 |
| 45 | 239 / 2aa435219234 | 2014 | 1249 / 7ac7318c2bb0 | e13 · L→B | /graph_edges/e13/coordinates/C08 | /coordinates/C08 | 22 |
| 46 | 240 / 32255b88c4db | 2029 | 1250 / baea5988ea14 | e14 · B→L | /graph_edges/e14/coordinates/C08 | /coordinates/C08 | 22 |
| 47 | 241 / 0b22c3991048 | 2044 | 1251 / 37fe42270bdf | e15 · L→R | /graph_edges/e15/coordinates/C08 | /coordinates/C08 | 1 |

205 作者在 evidence.md 的独立勘误节逐笔留全 ID、目标序位（含首/末、样本序号）、E204 原字段及原行摘要、B 原行及摘要、外层 id/端点、旧指针、尝试的两个根及各自失败结果、实际 record 的键、记录内新指针和解码的案/边/条件/reached/count/bypass。每项另从 A 根读对照格与行摘要，即使源/目标相同也按 id 分开。45 个样本的 B /cases 操作数及 actual_operand_rows 依 B 头各自复开，保存行段、字节摘要、原输入与必要的字段投影；e13/e14 的 23 次条件和 22 个循环步分别取 (i,upper_bound,result) 及 (i,before,clear,after_clear,set,after_set,next_i)，e15 为最后一次条件。区分 e03/e04 在 C08 的直接阻断、零穿越和实际到达的未选边。另列全图 A/B 各 120/70/50/406、样本各 45/26/19/152 的成品复算，旧数值的有效范围按原裁定保留。 [E204 L133–145](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L133-L145) [E204 L197–211](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L197-L211) [E204 L212–226](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L212-L226) [E204 L227–241](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L227-L241) [B204 L1237–1251](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot#L1237-L1251) R204I L117–121（70e91541382f）

事实件给机器可解析勘误集和本件源版本。证据件给独立可单取的 47 笔、真实指针及复测。人读主表和 MANIFEST 分别指到两套实物位置并交待原误、新定位和仍开放状态。延期件只列本项一次及关联的两套改正位置、原审判据和重开条件。两图的自身证据还应能独立解析。本次作者的补正只在 205 六件追加，原 204 六件及其历史状态保全。

仅当 205 独审另从同一固定提交和实际 204 采纳获取原材料，独立核实 2+45 旧值在旧 B 两根均无法解析、实体 B 新值 47/47 均唯一、A 对照 47/47、B 各操作数物理行和投影相同、两图和两样本计量相合、所有消费件的实际定位及签名状态一致，才可逐全 ID 签闭。少一笔、根不明、取错来源、位置/原行摘要或端点/条件/案/计数异，留 OPEN 并具名写明缺口。未来若有与该项固定字节、原定位、映射或签署范围相冲突的新证据，再按同一全 ID 明确重开。本合同原署和上述核题不能代作未来独审判闭。 R204I L119–121（e60f1ce7d3e9）

## 原账与本批技术待证

D204 L36–96 是作者冻结时 61 个已闭文档，L98–102 是当时仍开放的五个 R203，L104–156 和 L158 合计 54 个技术待证。五项后决由 REVIEW-204 分别在 R204I L137、139、141、158、160 签闭。逐项绑定全 ID、原出处、旧状态/原署、后决签名、同轮真实外层行与重开条件。包括 R202 的既有签闭以及此前闭项和技术项本有的权限/数据约束，不猜原未记载的签名。204 独审 L119 首次开放本项，205 作者无签闭权。延期件将 66、1、54 笔原账及新增一件的全 ID、来源和证据各列一次，按类别去重。下列源行连同 R204I 逐条签署为完整输入。 [D204 L34–36](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L34-L36) [D204 L36–96](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L36-L96) [D204 L98–102](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L98-L102) [D204 L104–156](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L104-L156) [D204 L158](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L158) R204I L137–141（0a50e0a7705a） R204I L158–160（a7c0d48f0c7f） R204I L182–246（81d5707b3458） R204I L248–303（5d5b8e3b03d6） R204I L303–307（088f31b35307）

新技术项 MyOS2:205:U205-01 保留目录项、inode 和操作表在某个真实构建、实际入口和同一实例内的绑定/再绑定、缓存和读者时序问题。设 status=needs_evidence，静态题可继续，实态结论受阻。至少从本路 C03 或 C04、P01 或 P02 选出能区分“从旧 dentry 承接”与“本次 inode 贡献”或“缓存跳过成员读取”的输入与数值见证，给各自冻结文件、行、原值和位置。真实重开需 Owner 对相应取证的明确授权以及可关联同一构建与装入对象、同一 dentry/inode、实际前后操作表、inode 字段和类型/读者的有序记录，仅对已有证据的特定字段或时点重开。别把旧 U204 的同 CPU 两次能力探测、两表及写前/清后/置后条件改写成文件系统议题。 [D204 L158](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L158) R204I L303–305（5af0e2dc633c）

## 六件、引文与发表读回

本批唯一结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/。由 X16 在原 exec 分支原 PR17 上仅增以下六件。各件有本件实署和元数据，注明执行源、实际客户端与档位、后台认证、设计/作者/独审/协调角色及实际已经发生的身份和状态。固定输入的每处使用标明本件所登记的源、版本、具体行段、含行尾摘要及用途。跨文件链接须能在实际成果中重开，以真实行段核实内容。实际有原署的给原署实值和具体出处，未具名者按档内可见记录。

| 文件 | 应交付且可单独检查的内容 |
|---|---|
| MANIFEST.md | 六件与消费顺序、版本及字节约定，实际首次 G00、两份金丝雀、两 PR 与原评、读账、单写锁、P1–P13 和三栏账。五个强制锚点的计量、按各自 A/B 格和写事件重出的统计、旧 47 个目标及补正入口。 |
| kernel-dentry-type-state.md | 可读的 8 单案与 P01/P02 四步逐时点对照、实际回调成员与七位、i_opflags 读写、入参/局部/返回、短路、跨步保留和等值写。单列旧 R204-01 原因、改正方法与证据行。 |
| facts-and-boundaries.yaml | 能从本文件独立重建的 A 路全部输入、字段、源写、门、读者和两条承接关系，A 整图、120 格、独立汇总及 R204-01 的 47 笔结构化记录。 |
| kernel-dentry-type-state-paths.dot | B 的独立输入、位域/真值表和字段推导、时点、源写与守卫，实际 DOT 节点、方向、边 id、条件、每格实值及操作数出处。不得依赖 A 的计算中间值或用注释替代实体图。 |
| deferred-findings.yaml | 三栏逐行全 ID、实际原笔/后决/重开门槛，R204-01 及两份本批勘误，U205 的普通值见证与尚缺的真实实例证据。作者冻结 66/1/55，作者关闭数零。 |
| evidence.md | 独立五窗及引文用途，两图冻结实际版本和原格根，两个 45 格样本、本批单案与跨步的重算，旧 47 笔的逐项勘误、原行原字节及消费定位。 |

强制五窗依次如下。标签按 P2 使用仓库路径及所列定义名，后接定义体内 1–5 行逐字原窗，含缩进、换行和标点。各窗只在六件中打一次标签。交付前从固定对象及冻结成品重新核验引文与所支持的具体作用，MANIFEST 计实际标签/复核/降级。五强制项须 5/5/0，其他处用普通可复核出处，避免在其他载体复写标签。 [PRO L22–32](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) [PRO L55–65](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65)

| 窗 | 定义名及体 | 原窗 | 字节 / LF / TAB | 原窗短摘要 | 用途 |
|---|---|---|---|---|---|
| Q1 | d_set_d_op [DC L266–285](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L266-L285) | [DC L268–270](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L268-L270) | 47/3/4 | 5e2f41237883 | 先写操作表指针，空表于测试成员前返回 |
| Q2 | d_flags_for_inode [DC L299–328](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L299-L328) | [DC L308–312](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L308-L312) | 159/5/16 | ff3f6cfd89de | 读取缓存后才查 lookup，选择 AUTODIR 或设置缓存 |
| Q3 | __d_set_inode_and_type [DC L287–297](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L287-L297) | [DC L292–296](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L292-L296) | 150/5/5 | d118ef47832a | 存 inode，清旧类型和 FALLTHRU，加入后存回完整 d_flags |
| Q4 | __d_instantiate [DC L330–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L334) | [DC L332–333](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L332-L333) | 99/2/2 | b703e7e43e19 | 先取分类返回，再将该同一值与 inode 交给写入助手 |
| Q5 | d_is_dir [DH L375–378](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L375-L378) | [DH L377](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L377) | 55/1/2 | f11097cd2b24 | 组合两个读者的短路求值 |

开工自检句逐字取实际 conventions.md §1 第 2 条整句。各席按实登记 read_channel，金丝雀为 time options_flags.cmake 的 C 选项 L41 和 panic.c L79。历史 source-master@e8e60cd19540 与 time 的原 C/ASM 字符不同，panic 调用也不同。direct master@265f8a5a04cd 的这两个完整 Blob 均与 time 相同，身份依实际 refs/heads/{time,master} 各自的 commit/tree 查证。否定检索限定到明确文件、条件文本、快照；推断和已证严格分列。公开六件与摘要扫描连续 40 位十六进制和私有绝对路径，源码符号和数字以短值与分隔符表述。P9 按阶段列授权的文本/字节/普通值核、完整本地 P9=NOT_RUN、运行=NOT_RUN；P11 取正式输入，P12 逐项验覆盖，P13 尊重实际原署。 [CV L6](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/conventions.md#L6) [PRO L34–53](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L53) [PRO L55–95](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L95) [PRO L100–117](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L100-L117) [OPTT L29–42](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L29-L42) [PANT L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [OPTH L30–40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L30-L40) [PANH L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) [OPTM L29–42](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L29-L42) [PANM L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) TIMEREF L2–7（a82dfef402dd） MASTERREF L2–7（1fc2cc9893d7）

执行前从作者本人 G00 重新取得四个完整 ref 与提交对象、树和非树数、实际作者、锁和本轮新查证据，旧执行树与新目录/六名、所有开放 PR、两原 PR 状态、原正文与各类讨论逐页直到空页、正项唯一和负项为零，首次原包及后加补证分别登记。204 作者发表后的已知保存点为 lead 966254729c45、exec 37f4f7283f87、time a039d9803ade、direct master 265f8a5a04cd，四树非树 2,001/2,554/1,107/1,256。PR16 OPEN/ready、未合并，顶评 41/0、行评 0、reviews 1/0。PR17 OPEN/draft、未合并，顶评 100/100/100/100/10/0、行评 0、reviews 30/0。两 PR base 元数据 de3bb1df906a，正 451 各一次、负 655 各零。205 的首次 G00 另用 204/275 发表后现况取证，含原 PR17 正式发令和 PR16 导航；不能把这个已知保存点补填为 205 本人首取。 LEADREF L2–7（cf8bdc8c69ca） EXECREF L2–7（df41a9139eb9） TIMEREF L2–7（a82dfef402dd） MASTERREF L2–7（1fc2cc9893d7） G04 L2–60（a6ce438e713e） OBJS L4–15（e68828d11fe6） STOP L30–67（800a3c2e9dc5） G04 L177–195（45338915a921） [原 lead PR](https://github.com/08822407d/MyOS2/pull/16) [原 exec PR](https://github.com/08822407d/MyOS2/pull/17)

G01–G03 作者在本人私区核普通值、各件元数据和 P1/P6，冻结 A、B，再产证据。从最终原字节解析全部汇总、已报行号、指针、各自输入与实际位置。X16 收稿冻结后在旧 exec 唯一父仅增六件，expected-head、force=false，原 PR17 发唯一具名交付。随后同一作者另取 G04，核 commit/parent/tree、旧树逐项、各件作者原稿/实际提交/活动及固定 Contents/API Blob、两 PR 及原评，实记 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。独审从 275 及 204 采纳/检查点和固定六件另算，不采用作者算出的表作判据。分别签技术与正式裁定、R204-01、全部账和实际发现的 D00。阶段 2 完整本地 P9 未做时，正式验收上限 PASS_PENDING_LOCAL；存在文档缺项按实 RETURN_DOCUMENTATION。X16 核同原署、版本及范围后采纳，再由另一设计席接续 276，实行五批停点。 [WO L574](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574) [WO L603–610](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610) [PRO L67–95](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L95) [RETRY L40–59](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L59)

各席完整实读 63 号，按实际记录 write_retry_log 的操作、尝试、效果、重试和回读。任务书原句为“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。” 198 号要求完整材料由 GitHub 正式原件保存，聊天回件给一个简短可复制入口、真实交付或停写状态和下一停点。稿件、G04、正式裁定分别按实际时点报告。 [RETRY L74](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74) [RELAY L32–45](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L32-L45) [RELAY L47–59](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L47-L59)

阶段 2 允许固定文本、原始字节和普通值的独立核算，完整本地 P9 与项目运行列 NOT_RUN。项目程序、项目脚本、预处理、编译、链接、Graphviz、QEMU、实机、真实 I/O 和安全测试均不在本批执行范围。保持原工作根、两分支两 PR 及本机订阅。 [WO L574](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574)

设计原署 MYOS2-LEAD-002-CODEX-DESIGN-205 · 01a278a5-8c04-7480-974d-95d277d88bc5 · gpt-6.2-astra / max · UNATTESTED。协调与发表 MYOS2-A-X16 · 01a2774a-a608-7312-9911-47c115a34886 · gpt-6.3-astra / ultra。
