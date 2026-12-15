---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-CPU-CACHE-GEOMETRY-203
batch: 203
record_type: successor_execution_contract
evidence_class: 固定源码、发表原字节、原生绑定、具名采纳与普通值题设
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-203
designer_task_id: 01a27820-a93e-76a3-b1ef-1157e4cd225e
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
lead_design_base_short12: 17cb6029fc54
exec_parent_short12: 477102a8ac40
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: 202 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
future_author_assignment: UNASSIGNED
future_independent_reviewer: UNASSIGNED
future_author_G00: NOT_TAKEN
future_result_directory_exists_at_exec_parent: false
next_author_hold: false
design_freeze_window: 1/5
after_actual_202_and_273_G04: 2/5
historic_counts: {C12: 9, C13: 1, X14: 22, X15: 10, X16_at_freeze: 1, X16_after_actual_G04: 2}
window: [201, 202, 203, 204, 205]
stop_before_author: 206
handover_if_continuing: [220, 240, 260, 280]
stop_at_or_earlier_completion: 300
owner_direct_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
new_topic_execution_by_designer: NOT_RUN
prior_reviewed_exec: 477102a8ac40
prior_technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
prior_formal_acceptance: RETURN_DOCUMENTATION
prior_author_P6: 5/5/0
prior_independent_P6: 5/5/0
prior_review_sha256_short12: 901fc5f289b5
prior_design_and_release: {number: 272, lead: 17cb6029fc54, SHA256_short12: 089fa926b3fd}
prior_author: {canonical: MYOS2-LEAD-002-CODEX-EXEC-62, task_id: 01a277f5-aa41-7012-ab6e-276e0d768b68, client: gpt-6.2-sol / max, backend: UNATTESTED}
prior_independent_review: {canonical: MYOS2-LEAD-002-CODEX-REVIEW-202, task_id: 01a2780d-73f5-7270-b39c-360f2ad25f71, client: gpt-6.2-astra / max, backend: UNATTESTED}
prior_ledger_columns: [closed_documents, open_documents, technical_deferred]
prior_author_freeze: [53, 5, 52]
prior_adopted: [58, 3, 52]
successor_author_freeze_required_with_one_new_technical_item: [58, 3, 53]
designer_P6: 0/0/0
source_range_digest_method: 含行尾的文件原始字节，行号从一开始，首尾均含，SHA-256 短 12
inputs_read:
  - 工作令第 31 条及 Owner 在 X16 的现行直接恢复决定、原件、当前绑定
  - 逐项实收 guidance 0–27，包括 MyOS2 十六项、MA 1.1-r10.359 全部指定共用原文及配套、Mne 指定局部
  - 第 202 批实际作者停笔、独审原件和 X16 采纳、第 201 批裁定及 272 实际发表三件
  - 以下固定源码和前批结果，按各自提交对象取原始字节
open_questions:
  - CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01、R202-02、R202-03 待后继逐项补正与独立判闭
  - 52 项历史技术待证按各自原权限和具证范围重开，203 的实际 CPU 调用与存储另记一个组合缺口
design_reading: {entries: 28, confirmed_native_groups: 13, order_lines: 1–610, first_return_Shanghai: '13:16:01.504', last_return_Shanghai: '13:16:33.914', final_confirmation_Shanghai: '13:16:36', missing: [], ledger_SHA256_short12: 848756dd8bce}
fixed_source_versions:
  CM: {"path":"mykernel/arch/x86_64/kernel/cpu/common.c","commit_short12":"a039d9803ade","blob_short12":"cae051b123c8","sha256_short12":"e046f52916ef","bytes":18263,"LF":717,"header_lines":"1-5","header_sha256_short12":"c22077e53bc2"}
  ST: {"path":"mykernel/arch/x86_64/processor/processor_types_arch.h","commit_short12":"a039d9803ade","blob_short12":"2599fcb46e53","sha256_short12":"86ceb97370e0","bytes":5911,"LF":221,"header_lines":"1-5","header_sha256_short12":"d830db3d8fdd"}
  AL: {"path":"mykernel/arch/x86_64/processor/processor_type_declaration_arch.h","commit_short12":"a039d9803ade","blob_short12":"67669f868387","sha256_short12":"3a00cb155d24","bytes":487,"LF":16,"header_lines":"1-7","header_sha256_short12":"10163e426570"}
  CPU: {"path":"mykernel/arch/x86_64/kernel/cpu/cpu.h","commit_short12":"a039d9803ade","blob_short12":"db92f908ec78","sha256_short12":"701f255a283c","bytes":2309,"LF":82,"header_lines":"1-5","header_sha256_short12":"6feaa81f635d"}
  PR: {"path":"mykernel/arch/x86_64/processor/processor_arch.h","commit_short12":"a039d9803ade","blob_short12":"8bd348b75ba8","sha256_short12":"b12d01c02c01","bytes":6112,"LF":280,"header_lines":"1-5","header_sha256_short12":"4aa176dba60c"}
  DB: {"path":"mykernel/include/linux/compiler/myos_debug_option.h","commit_short12":"a039d9803ade","blob_short12":"bae21b81b371","sha256_short12":"e2ec4a998830","bytes":359,"LF":18,"header_lines":"1-4","header_sha256_short12":"044de2bb9704"}
  SU: {"path":"mykernel/arch/x86_64/kernel/setup.c","commit_short12":"a039d9803ade","blob_short12":"6eccf6602440","sha256_short12":"df6865605360","bytes":6985,"LF":255,"header_lines":"1-9","header_sha256_short12":"c0b1d9938560"}
  MM: {"path":"mykernel/arch/x86_64/mm/page/mmzone_const_arch.h","commit_short12":"a039d9803ade","blob_short12":"028b218e31cf","sha256_short12":"f8e1063aad62","bytes":5531,"LF":141,"header_lines":"1-3","header_sha256_short12":"4c6a2ca82eec"}
  UI: {"path":"mykernel/include/uapi/asm-generic/int-ll64.h","commit_short12":"a039d9803ade","blob_short12":"14802a5ae5f4","sha256_short12":"99eec9bd74a3","bytes":874,"LF":38,"header_lines":"1-7","header_sha256_short12":"b798fe2c8d35"}
  KI: {"path":"mykernel/include/linux/kernel/asm-generic/int-ll64.h","commit_short12":"a039d9803ade","blob_short12":"101d49bbd30f","sha256_short12":"e169e4f1c4f8","bytes":906,"LF":41,"header_lines":"1-7","header_sha256_short12":"0b922ae6b9b5"}
  TY: {"path":"mykernel/include/linux/kernel/types.h","commit_short12":"a039d9803ade","blob_short12":"ef531baa8317","sha256_short12":"455ddf978d1c","bytes":6524,"LF":240,"header_lines":"1-6","header_sha256_short12":"4e9f0d27aee1"}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","commit_short12":"17cb6029fc54","blob_short12":"ddc6117ded77","sha256_short12":"199d80aca4e3","bytes":90690,"LF":610,"header_lines":"1-10","header_sha256_short12":"56f6f9659e86"}
  SIZE: {"path":"agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","commit_short12":"17cb6029fc54","blob_short12":"3b92828411e5","sha256_short12":"4170527390d2","bytes":6476,"LF":68,"header_lines":"1-10","header_sha256_short12":"cc98591e4843"}
  RETRY: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","commit_short12":"17cb6029fc54","blob_short12":"2dd70d822b3b","sha256_short12":"a60f26834a71","bytes":6281,"LF":79,"header_lines":"1-10","header_sha256_short12":"5075e43cd7ea"}
  CV: {"path":"agent-workspace/conventions.md","commit_short12":"17cb6029fc54","blob_short12":"ca21465d1319","sha256_short12":"78cf52c177ed","bytes":6041,"LF":63,"header_lines":"1-6","header_sha256_short12":"d2685970bf04"}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","commit_short12":"17cb6029fc54","blob_short12":"ebb0e304cf48","sha256_short12":"3a38f239f4a8","bytes":10239,"LF":117,"header_lines":"1-8","header_sha256_short12":"797a0a5628c8"}
  C272: {"path":"agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md","commit_short12":"17cb6029fc54","blob_short12":"90c3b791efa6","sha256_short12":"089fa926b3fd","bytes":71905,"LF":370,"header_lines":"7-16","header_sha256_short12":"d13bcf30b7eb"}
  A201: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md","commit_short12":"17cb6029fc54","blob_short12":"6be8f1f700b3","sha256_short12":"dfb6d3732ffb","bytes":36767,"LF":257,"header_lines":"3-13","header_sha256_short12":"dc8ce38c77e6"}
  K201: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-count-page-orders201-reviewed-cpu-identity-fields202.md","commit_short12":"17cb6029fc54","blob_short12":"feb6147ad3c4","sha256_short12":"8d077ca7aedf","bytes":10350,"LF":176,"header_lines":"3-13","header_sha256_short12":"2dd7a46b1006"}
  I202: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/MANIFEST.md","commit_short12":"477102a8ac40","blob_short12":"685f2e0806b7","sha256_short12":"cb909263a65b","bytes":60459,"LF":160,"header_lines":"7-16","header_sha256_short12":"a2d4c0467a4b"}
  M202: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields.md","commit_short12":"477102a8ac40","blob_short12":"2dd1321c4f10","sha256_short12":"bf8b24d276db","bytes":47437,"LF":157,"header_lines":"7-16","header_sha256_short12":"a2d4c0467a4b"}
  F202: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml","commit_short12":"477102a8ac40","blob_short12":"d26b9988c046","sha256_short12":"2967337d9b9a","bytes":356158,"LF":164,"header_lines":"7-16","header_sha256_short12":"016dca5a469e"}
  G202: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot","commit_short12":"477102a8ac40","blob_short12":"8f8dbeb701bb","sha256_short12":"18048cde89f2","bytes":45972,"LF":59,"header_lines":"8-17","header_sha256_short12":"300b8bfeef7c"}
  D202: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","commit_short12":"477102a8ac40","blob_short12":"92c677039d6b","sha256_short12":"2c80d3477f0d","bytes":78317,"LF":149,"header_lines":"7-16","header_sha256_short12":"016dca5a469e"}
  E202: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/evidence.md","commit_short12":"477102a8ac40","blob_short12":"68f29a67a4f8","sha256_short12":"2c2f3bacc692","bytes":85999,"LF":220,"header_lines":"7-16","header_sha256_short12":"a2d4c0467a4b"}
  OPTT: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"a039d9803ade","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"header_lines":"1-3","header_sha256_short12":"5430ef700f75"}
  PANT: {"path":"mykernel/debug/panic.c","commit_short12":"a039d9803ade","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"header_lines":"1-5","header_sha256_short12":"80650482d8e5"}
  OPTH: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"e8e60cd19540","blob_short12":"69f129d529fe","sha256_short12":"fb42dce04a4a","bytes":2546,"LF":78,"header_lines":"1-3","header_sha256_short12":"5430ef700f75"}
  PANH: {"path":"mykernel/debug/panic.c","commit_short12":"e8e60cd19540","blob_short12":"a66882bf491d","sha256_short12":"45f2862ffa29","bytes":6476,"LF":213,"header_lines":"1-5","header_sha256_short12":"80650482d8e5"}
  OPTM: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"265f8a5a04cd","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"header_lines":"1-3","header_sha256_short12":"5430ef700f75"}
  PANM: {"path":"mykernel/debug/panic.c","commit_short12":"265f8a5a04cd","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"header_lines":"1-5","header_sha256_short12":"80650482d8e5"}
fixed_source_ranges:
  CM: {"280":"22cffc0e45a8","1-5":"c22077e53bc2","54-66":"f8d9434f8d18","59-60":"a4231f602002","63-65":"337a7538425f","86-90":"7e3bc5c47769","92-97":"03d875d63837","99-106":"e881ab94440a","102-106":"50c7c43834cc","109-121":"97ee8e9e0edd","154-179":"53e5ea641c0c","189-192":"c159f56e0bb9","227-230":"80d77c38e5b5","247-250":"a5b1e89c6a0b","258-267":"9c18a6c0ff9e","269-281":"bda486150cb5","273-277":"c049de521351","283-286":"5b4a6772ac92","309-315":"187f3c345080","317-321":"ba0497aa495b","325-332":"7de14ccf1549","363-377":"84ca181f84a5","384-401":"e1e18244ea56","388-390":"3a8f79af8af7","398-400":"d4d1ad7007b7","406-409":"e5c5663d331b","426-427":"6e6c1f48874f","499-506":"62e5e0408fc6"}
  ST: {"1-5":"d830db3d8fdd","20-26":"de09f0b3ab77","25-26":"f823c76d195e","30-40":"3f009c5b8309","53-57":"d5efbc1efb23","84-86":"292431320643"}
  AL: {"1-7":"10163e426570","5-7":"14358d770430"}
  CPU: {"1-5":"6feaa81f635d","7-20":"59a78e614052","14-18":"52c028a8b795","62-63":"32cae086198b"}
  PR: {"13":"24c79ab57d31","64":"0ccad5aa2044","68":"9013c6981bd3","278":"0ccad5aa2044","1-5":"4aa176dba60c","15-18":"1fcfebc10841","32-35":"a27c7042c504","42-43":"5f50fd7fa0ae","100-111":"b7032841f0b5","166-174":"83bfcc72c0ae","168-174":"1b02f87a401d","190-196":"bd648ad81684"}
  DB: {"1-4":"044de2bb9704","6-16":"517fd4c67f91"}
  SU: {"1-9":"c0b1d9938560","169-175":"1313d3bf862a"}
  MM: {"1-3":"4c6a2ca82eec","135-139":"02034faa3d97"}
  UI: {"1-7":"b798fe2c8d35","20-27":"54017a85a9cc"}
  KI: {"1-7":"0b922ae6b9b5","14-19":"559d731c8a3d"}
  TY: {"1-6":"4e9f0d27aee1","101-105":"df17fd089fb5"}
  WO: {"574":"c21fbfce9a6a","1-10":"56f6f9659e86","589-596":"2d91e5c38112","603-610":"c96a36548cfc"}
  SIZE: {"1-10":"cc98591e4843","39-55":"a9bd6cb7a9e5"}
  RETRY: {"74":"5b7332ae86e9","1-10":"5075e43cd7ea","40-59":"eb3063c97a79","64-79":"715c5ae4497b"}
  CV: {"6":"35a326e1d050","1-6":"d2685970bf04","47-56":"40540de0a836"}
  PRO: {"1-8":"797a0a5628c8","15-32":"320c776031ba","34-53":"4bd9afd39d46","55-95":"d45e1b21cefa","100-117":"b192a50b93e4"}
  C272: {"269":"3d7a4e650272","283":"6427798161c1","303":"9ff8545556fb","7-16":"d13bcf30b7eb","223-229":"de75d8e9d77d","237-245":"393fa78c0782","292-304":"05d546e6b0a5","312-329":"cf3ee97b6756","343-356":"6da85a0e0334","360-368":"2f8d3781e93c"}
  A201: {"3-13":"dc8ce38c77e6","82-90":"63d920ae512a","231-235":"ec3205bd74ac"}
  K201: {"3-13":"2dd7a46b1006","83-104":"99de4e86fce6"}
  I202: {"50":"6b90b9ce3f2c","158":"79fee4012c22","7-16":"a2d4c0467a4b","125-136":"2a4645ce94d4"}
  M202: {"7-16":"a2d4c0467a4b","146-155":"32ead67f16d8"}
  F202: {"42":"d2b821112dee","45":"b64fe6a6e357","52":"a14f8862693c","151":"ae8d49f99560","7-16":"016dca5a469e","44-53":"8bc5826e81f7","139-149":"4e061e3e8a29","150-162":"6fdd2d805fe6","163-164":"80fb4f81f1f0"}
  G202: {"39":"88e650d55f6e","8-17":"300b8bfeef7c","30-35":"1e02267bff1c","37-46":"d4844be1c318","47-58":"e26b5a06629c"}
  D202: {"30":"aba259fa2292","148":"871cf9a129ed","7-16":"016dca5a469e","35-88":"ae1ed6c5c8f4","89-94":"12254d4a7807","95-146":"fe956ac2fdb2","147-148":"2a834081a3e1"}
  E202: {"7-16":"a2d4c0467a4b","110-113":"ef8fb9d4184a","113-160":"fe8813eb71f3","168-215":"6733d5f258ee"}
  OPTT: {"1-3":"5430ef700f75","32-33":"c60bae5a9958"}
  PANT: {"79":"fbc05cdd7f27","1-5":"80650482d8e5"}
  OPTH: {"1-3":"5430ef700f75","32-33":"d5dca5e31582"}
  PANH: {"79":"274d8814828a","1-5":"80650482d8e5"}
  OPTM: {"1-3":"5430ef700f75","32-33":"c60bae5a9958"}
  PANM: {"79":"fbc05cdd7f27","1-5":"80650482d8e5"}
design_evidence_at_review_adoption:
  Owner原令: {"logical_path":"owner-resume.bound.json","sha256_short12":"f04cdec1fba7","bytes":1723,"LF":39,"line_sha256_short12":{"2-10":"912a734eff70","10-39":"ec4d025f143d"}}
  恢复首查: {"logical_path":"resume-check.json","sha256_short12":"4d108c955a93","bytes":3197,"LF":67,"line_sha256_short12":{"2-7":"3cc0629cd065","59-67":"9960d1079623"}}
  设计绑定: {"logical_path":"round-202/dispatches/design.json","sha256_short12":"033b57d702c1","bytes":550,"LF":16,"line_sha256_short12":{"2-15":"4362d486ddf4"}}
  独审交回: {"logical_path":"round-202/review-handback.json","sha256_short12":"70f173f761b4","bytes":2034,"LF":30,"line_sha256_short12":{"2-27":"0ffb2dfdfd5a"}}
  独审原件: {"logical_path":"round-202/reviewer-notes/original.md","sha256_short12":"901fc5f289b5","bytes":36560,"LF":195,"line_sha256_short12":{"174":"4b134f3834d2","175":"6af74244276b","176":"e04a468f53a0","178":"1ceb42842e6f","195":"8acf2a6372a0","7-16":"55329a523a80","28-33":"6c409f5cbf02","166-170":"645b8c618fec"}}
  采纳状态: {"logical_path":"round-202/state.json","sha256_short12":"fc2eaeaa47bc","bytes":16318,"LF":335,"line_sha256_short12":{"2":"64b6fa9b0b2b","175-183":"164b3f103da0","184-197":"de2212df1c2a","308-334":"c543994d0618"}}
  作者停笔: {"logical_path":"round-202/author-stop.json","sha256_short12":"84ae2cbad418","bytes":3324,"LF":124,"line_sha256_short12":{"2-16":"80e1d2c82989"}}
  作者回读: {"logical_path":"work-202/author/author-g04.json","sha256_short12":"b03100fc103a","bytes":3839,"LF":124,"line_sha256_short12":{"2-15":"1055e0560500"}}
  执行物件: {"logical_path":"round-202/after-exec/objects/verified.json","sha256_short12":"1f8fb2b5d999","bytes":1830,"LF":54,"line_sha256_short12":{"2-15":"1d92e2dda5d2","16-53":"d732ea6f6d5e"}}
  执行回读: {"logical_path":"round-202/after-exec/verified.json","sha256_short12":"1baff4359087","bytes":3630,"LF":190,"line_sha256_short12":{"2-9":"9967d609c558","171-190":"f2ba1a66ed23"}}
  201同轮回读: {"logical_path":"round-201/after-lead/verified.json","sha256_short12":"3cb59f0866c0","bytes":3614,"LF":189,"line_sha256_short12":{"2-9":"c911fe8f9132"}}
  设计亲读账: {"logical_path":"work-202/design/read-ledger.json","sha256_short12":"848756dd8bce","bytes":19456,"LF":699,"line_sha256_short12":{"274":"51b8b9f1519a","685":"43d476a8c6e8","687":"5e67f049733c","698":"9fd31f2b7eac","2-7":"a94a3c2d9882","8-261":"a84fc7b7a108","262-697":"555401a2c590"}}
---

# 273 号合同　x86 缓存容量、TLB 计数与地址位宽的来源

第 203 批要回答一个有实际读码价值的问题。看到 `cpuinfo_x86` 中缓存容量、TLB 页计数和三个位宽时，哪些来自当前扩展叶，哪些来自初值，哪些赋值覆盖了同一路径中的前值？统一验收五个字段、两个助手函数和两条初始化入口。第 202 批处理的厂商、签名、型号字符串及按字节计的缓存行对齐仅作历史依据。固定 lead 的主线直接子目录中有 208 份数字开头的合同。检索其全文，`cpu_detect_cache_sizes`、`get_cpu_address_sizes`、`x86_tlbsize`、`x86_cache_size`、`x86_virt_bits`、`x86_cache_bits` 六个完整标识符均零命中。[缓存助手入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L86-L90) [位宽助手](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281) [缓存容量与对齐的不同单位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L53-L57) [前题边界](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L223-L229) [合包依据](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L39-L55)

## 生效位置与版本

Owner 在 X16 原处于上海时间 11:16:05.370 直接恢复 201–205，执行源为 MyOS2 工作令和 Owner 的现行决定。202 执行交付后，主线上海时间 12:53:03 回读，EXEC-62 于 12:53:48 独立 G04 并停笔。固定执行提交 `477102a8ac40` 以 `98129d5da5ed` 为父，逐路径保有 2,536 个原非树项，仅新增六件共 674,342 字节，执行树现有 2,542 项。六件实际 Git、固定 Contents、活动 Contents、API Blob 原字节相符。前一轮 201 裁定、检查点和 272 合同已在 lead `17cb6029fc54` 同轮回读。[202 作者唯一交付原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7723966447) [201 裁定与 272 发令原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7723475070) [同轮导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7723477849) [前检查点](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-count-page-orders201-reviewed-cpu-identity-fields202.md#L83-L104) [前轮采纳及独审原署](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md#L82-L90) [272 设计与发表人](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L7-L16)

本合同封稿时为 202 REVIEW_ADOPTED，本窗 **1/5**、X16 设计 **1**。202 裁定与 273 实际发表且 G04 通过后方计 **2/5**、X16 **2**。C12=9、C13=1、X14=22、X15=10。203 作者和技术独审均待另派，作者首次 G00 为 NOT_TAKEN，203 无 HOLD。当前执行父未见 203 结果目录，当前 lead 未见本轮新增三件。X16 是唯一协调、采纳和发表人。205 裁定与 276 回读后停在 206 作者派发前。分析继续时，220、240、260、280 的角色收尾并回读后各办理交接。满 300 批或全部分析提前完成即停，等 Owner 另令。[五批与换代](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L589-L596) [分席及本人取证](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610)

REVIEW-202 具名原件 `901fc5f289b5` 共 36,560 字节、195 LF。X16 已采纳技术裁定 PASS_BOUNDED_SOURCE_MODEL、正式裁定 RETURN_DOCUMENTATION。202 的 A 组 64 个字段、B 组 576 个存储字节，以及每图 108 个坐标的次数均已复得。作者及独审 P6 各 5/5/0。读本合同的 203 作者、独审分别从**实际发表提交**取本合同、同轮采纳件与检查点。以原件完整字节唯一匹配内嵌文本，登记实际起始行，以相对行换算绝对行。核外层 X16 的决定与内层相对 L7–16、28–33、195 的原署及裁定。下文“独审 L”均指内层相对行。[202 采纳及独审原件](reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md) [同轮检查点](checkpoints/2026-12-15-cpu-identity-fields202-reviewed-cpu-cache-geometry203.md) [作者冻结账](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L30) [旧事实件汇总](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L163-L164) [旧主表与边界](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields.md#L146-L155)

## 三项勘误和分别签闭的条件

旧件均按执行提交 `477102a8ac40` 取数。头部的 I202、M202、F202、G202、D202、E202 对应当时的索引、主表、事实、DOT、延期与证据。203 的每条勘误在其实际使用处留全 ID、旧件固定版本、原字段和取数行、改正前后的字段、独审原件该项、原始见证、新件行及可复查的键。状态为 OPEN_AWAITING_INDEPENDENT_REVIEW。203 独审按全 ID 逐个签 CLOSED 或 OPEN，列复核范围、见证与剩余缺口。原已发表六件保全。

### CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01

独审 L174。202 事实物理 L151–162 有 e01–e12，DOT L47–58 有同号的十二条边。旧 YAML 和旧 DOT 的 `case_field` 各有 28 处级别路径失配，包括 B01–B09 的 e01、e02 共 18 处和 B01 的 e03–e12 共 10 处。每组旧证据各受影响 18 笔。实际层级以 F202 文件根为准。B01 的 YAML 级别在 `/brand_cases/B01/source_A/input/extended_cpuid_level/value`，DOT 路线的级别在 `/brand_cases/B01/slice_B/input/extended_cpuid_level/value`。其他案逐案代入真实键。B01/e01 的两操作数为 2147483651、2147483652，端点 G→X，旧次数 1；B01 正常臂未进入时的零次数也须从早退门槛重建。常量门槛另指 common.c 守卫的原行。[九个案的双路线实存层级](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L44-L53) [旧 YAML 节点](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L139-L149) [旧 YAML 边坐标](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L150-L162) [旧 DOT 节点](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot#L37-L46) [旧 DOT 边坐标](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot#L47-L58) [门槛](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L59-L60) [原图题目](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L312-L329)

203 事实件携带旧事实图的完整勘误，203 DOT 在自身前导元数据中携带旧 DOT 全部勘误，两者分别就地枚举 9×12。接口按 `图版本、案键、边号` 定位，每格留旧边物理行与行摘要、旧案行、旧原字符串、新的实际 JSON Pointer 列表及各操作数、求值规则、条件、源节点、目标节点、次数与零值依据。对 e03 的 load 与 initial_cursors 分列两个可解析路径，对 e09 的两个下标集逐项取值再做原顺序差集；其余按各实际案的旧字段含义定位。任何拼接表达式应拆成真实字段与运算。门槛、数组下标和下标计数的单位分列。两图原记录各自解码，特别核原 DOT 中有向边两端与 record 内字段一致。[独审原件](reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md) [B01 门槛用途](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L151) [原 DOT 的条件、算据及端点](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot#L47-L58)

203 证据件再对旧 E202 的两组原样本分别回到旧冻结图，B01、B03、B04、B07 各十二边，每图 48 笔。以两种旧图分别复取新勘误的路径、原操作数和算得次数，保留每笔旧证据行、新勘误行、图物理行、案行、字段和两端；旧样本与 203 新题样本各自计数。独审从旧图、F202 和 272 原题重做每图 108 格，再用旧 E202 两组各 48 笔隔图抽核，分别报告 28/18 的覆盖、所有未改坐标的实际解析、零格、端点及次数。旧每图 69 个正格、39 个零格、868 次穿越，每个旧样本组 26 个正格、402 次穿越。只有相应路径和算据也逐格成立才可签闭。[旧事实图原样本](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/evidence.md#L113-L160) [旧 DOT 原样本](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/evidence.md#L168-L215) [旧图合计](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L163-L164)

### CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02

独审 L175。I202 L158 把“原账与重开条件”一并连至 D202 L30，I202 L50 的 `direct_source_uses.current_counts` 对延期件同样只列 L30。203 **MANIFEST 的本段正文链接与本件用途表**须各自分别直达旧 D202 L30 的 `/ledger/author_202_freeze` 及 L148 的 `/new_technical_gaps/0`，写清每个键支持什么。前者按其三列次序为 53/5/52。后者完整 ID 为 `MyOS2:202:U202-01`，行摘要 `871cf9a129ed`，含状态、两见证、`evidence_needed`、`reopen_when`。从 `frozen_ordinary_A07.source` 回 F202 L42，复核原叶字、宽族 256、存族字节 0、型号 180。从 `frozen_ordinary_B08.source` 回 F202 L52，复核原 48 字节、前缀 A0 41 A0 42、源零 48、最终写零 4。203 延期件续存该 ID 的原始权限、证据和具证重开范围。独审从索引两处分别进入这两条原行，再沿两条见证取实际原值；分别说明获得相应权限、同版本构建/装入对象、实际入口与选支、同次调用四字及前后字段后哪些主张可复核。普通值见证只支撑其所列字段。[旧索引用途表](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/MANIFEST.md#L50) [旧索引使用段](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/MANIFEST.md#L158) [旧三列账](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L30) [技术项原行及重开条件](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L148) [A07 原事实](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L42) [B08 原事实](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L52)

### CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03

独审 L176。G202 L34 的 PR 版本头只取 L1–5，L35 的 `direct_source_uses["brand_cases.original_words_seeds_and_storage"]` 所引 PR L168–174 属有条件定义。203 **DOT 本件**在旧 W 节点勘误的原用途旁保留旧节点、原版本及原调用，补齐各自可查的条件、声明和定义。L13 的 `#ifdef DEBUG` 管声明 L32–35，区段于 L64 结束。L68 的 `#if defined(ARCH_PROCESSOR_DEFINATION) || !(DEBUG)` 管 L166–174 的定义，于 L278 结束，保留原拼法。另列 PREFIX_STATIC_INLINE 的定义条件、参数顺序、写 EAX=op、ECX=0 及传给底层的四槽。分别说明“宏是否定义”与“宏的值”的来源，实际翻译单元的选择留待证。[旧 DOT 来源及使用处](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot#L30-L35) [旧 W 节点](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot#L39) [声明守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L13) [声明四槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L32-L35) [声明区末](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L64) [定义守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L68) [包装器定义及传参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L166-L174) [定义区末](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L278) [前缀的条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16)

独审只读该 DOT 的本件用途索引逐项开回上述固定行。再以 common.c L63–65 和 272 L292–304 的九案核三个已完成的普通输出叶，80000002、80000003、80000004 的 EAX/EBX/ECX/EDX 各自落入 v[0..3]、v[4..7]、v[8..11]，按原题将十二字与 48 字节、门槛早退案的未消费分开。核 W 在正常臂的支持范围，记录一案四槽原值、其余两叶及来源，验全部九案是否取叶；分别签定普通模型和构建待证的界限。[门槛及三个调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L54-L66) [普通完整返回字的约定](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L269) [九案原题及字节](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L292-L304) [原逐案输入与写区](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L44-L53)

## 五个字段与普通值题面

固定源以 time 为准。C 的 `uint`、`u32`、`__u32` 及返回字在本题按无符号 32 位普通值，`__u8`、`u8` 按无符号 8 位，TLB 的 `int` 按可容纳题中数的 32 位有符号值。所给位宽是模型参数。按结构体直接声明，`x86_cache_size` 单位是源码所写 KB，`x86_tlbsize` 是源码所写 DTLB/ITLB 合计的 4K 页数，`x86_phys_bits`、`x86_virt_bits`、`x86_cache_bits` 单位是位。结构体中另有按字节计的 `x86_cache_alignment`。说明各字段的类型来源、每个算术输入的位宽和单位；内存布局、实际页覆盖量或机器缓存实测值均在具证后另审。[结构别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_type_declaration_arch.h#L5-L7) [TLB 及单位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L25-L26) [位宽和扩展级别](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L30-L40) [容量的单位与对齐](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L53-L57) [cache_bits 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L84-L86) [uint](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L101-L105) [基础无符号类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L27) [内核别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L14-L19)

### G01–G08　扩展叶的字段和写入先后

每案从独立种子开始。为比较两个入口，这组**题设**先投影一次 `cpu_detect_cache_sizes(c)`，按源返回后，再投影一次 `get_cpu_address_sizes(c)`。该次序只定义本组实验的普通值输入，真实入口另用 P 组。n 是对象 `extended_cpuid_level` 初值。五元种子按 `(x86_cache_size, x86_tlbsize, x86_phys_bits, x86_virt_bits, x86_cache_bits)` 顺序写为十进制。寄存器格为八位十六进制原字，表内所有值都提供，包括该案最终未消费的字。05、06、08 均指完整叶 0x80000005、0x80000006、0x80000008。其余未列输出槽在各次四元组中一律取 EAX=A0A0A0A0、EBX=B1B1B1B1、ECX=C2C2C2C2、EDX=D3D3D3D3，再由表中相应格覆盖。这是每个已选叶**返回后**的四字，包装器入参 EAX 和 ECX 的写入另列。[读取 n](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L86-L90) [05 取数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L92-L97) [06 守卫及取数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L99-L106) [08 取数和末次复制](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281) [寄存器槽声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L32-L35) [入参与返回槽的用法](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L166-L174)

| 案 | n | 五元种子 | 05.ECX | 05.EDX | 06.EBX | 06.ECX | 08.EAX |
| --- | --- | --- | --- | --- | --- | --- | --- |
| G01 | 80000004 | (321,−7,37,51,13) | FF010203 | EE040506 | F123F456 | FFFF0001 | AAAA4030 |
| G02 | 80000005 | (700,41,47,57,11) | 12010203 | 24040506 | A123B456 | 0345CDEF | 1234382A |
| G03 | 80000006 | (777,63,40,49,7) | 12010203 | 24040506 | A123B456 | 0345CDEF | 11112233 |
| G04 | 80000006 | (777,63,40,49,7) | 12AABBCC | 24DDEEFF | 5123C456 | 03451234 | EEEE4455 |
| G05 | 80000007 | (0,0,36,48,36) | 00010203 | 00040506 | F000F000 | 00001234 | FEED3421 |
| G06 | 80000008 | (4096,77,35,47,9) | 7F012345 | 8000ABCD | 0123F456 | 0A007777 | DEAD3930 |
| G07 | 80000008 | (11,5,52,57,21) | FF123456 | FF654321 | FFFFFFFF | FFFF0000 | BEEF0000 |
| G08 | 80000009 | (125,18,41,42,43) | 01000000 | 02000000 | 1001E002 | 00010000 | AB12FF01 |

A 路按源码写入顺序，从 05 的两个高字节、06 的 EBX 两个 12 位段和 ECX 高半字，以及 08 的 EAX 两个低端字节取数。记录每道无符号守卫和操作数、消费的叶/输出槽、临时量、累加时真实旧 TLB 值、每次赋值的字段与前后值、两次调用之间及最终五元组。06 的覆盖、05 的清零、08 旁路后的复制均要留事件；值相同的赋值也要记。未消费叶保留输入字并标未消费。守卫没有选择某臂、未写、赋相同值三个状态可区分。[05 写入顺序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L92-L97) [06 的两个掩码和最终取代](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L99-L106) [08 的掩码及尾部赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281)

B 路另从题面建记录，将各原字按位权划成 4 个基数 256 数码；两半各低 12 位用非负整除/余数分别取数，另用按级别区间的状态转移表生成逐次写集与最后一次赋值者。B 路从原字、种子和源行出发，保留中间数码、两段余数、初态和各阶段出态。每案逐字段比 A/B 的值、阶段和来源；以实际成品阐明 G03/G04 的噪声位、G05 相等写、G06 的位宽取数与 P02 中另一处同号叶取数的关系、G07 的零位宽、G08 的高位及字节次序如何受题设约束。不要把非常规位宽改成机器上常见的范围，也不要据此推断实际硬件容量。独审第三次由原题和两个源码体取值，核八案共 40 个末字段及全部阶段写事件。别项数按实数，不将写次数当作发生变化的字段数。

### P01–P04　启动入口与字段归属

每案独立使用所指 G 案种子和字表，进入点前额外给 `extended_cpuid_level=A5A5A5A5`。这组不运行 G 组的合成驱动。为限定可核范围，下表只投影实际文本所列入口至其中 `get_cpu_address_sizes` 返回这一点。早期路径从 `setup_arch` 经 `early_cpu_init`，完整识别路径从 `identify_boot_cpu` 经 `identify_cpu`、`generic_identify`；每案的其他已调用函数只登记与五个字段或扩展级别有关的源句，范围外字段另标。完整路径的 `c_identify` 是返回投影后的条件调用，`c_init` 的注释调用按原状登记。[入口的首次赋值和调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/setup.c#L169-L175) [常量定义与注释备选](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/page/mmzone_const_arch.h#L135-L139) [早期初值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L309-L315) [早期调用次序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L317-L321) [通用识别入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L363-L377) [完整识别初值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L384-L401) [实际回调条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L406-L409) [注释中的 c_init](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L426-L427) [启动 CPU 完整入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L499-L506) [两种不同的回调槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/cpu.h#L14-L18)

| 案 | 入口 | 题面行 | CPUID 扩展最高叶返回 | 投影截点 |
| --- | --- | --- | --- | --- |
| P01 | setup_arch | G02 | G02.n | early_cpu_init 中的位宽助手返回 |
| P02 | setup_arch | G06 | G06.n | 同上 |
| P03 | identify_boot_cpu | G05 | G05.n | generic_identify 中的位宽助手返回 |
| P04 | identify_boot_cpu | G07 | G07.n | 同上 |

`get_cpu_cap` 中取 0x80000000 的 EAX 定义新扩展级别。表中每次 0x80000008 的两个源码调用单独命名。给能力读取 `cap08` 的已完成四字为 CAFE1122、11223344、55667788、99AABBCC；给取位宽的 `width08` 四字用对应 G 案 08.EAX 及前述该叶其余三槽。逐案列各个调用点的选中条件、返回四槽、实际消费槽与写入目标；在旁路时保留给定输入及未消费理由，寄存器出现的时点不能充当字段写入时点。记录能力写入的 EBX/目的数组槽作为辨别调用的旁证，能力位语义超出本题。两次调用的普通字只由各自题设提供。[最高扩展叶的采样和赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L230) [单字助手的声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L42-L43) [单字助手的定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L190-L196) [cap08 取 EBX](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L247-L250) [width08 取 EAX](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281)

按入口把种子、setup 常量、早期/完整默认值、扩展级别先清零再获取、cap08、width08、五字段截点及各字段最后来源逐行列出；仅标出在本路径出现的节点。A 路按调用点序列，B 路从截点各字段向前找最后一个适用写点或原种子，二者分别留实值与源行。四案共 20 个截点末字段，又各有扩展级别及来源。以 `default_init → cpu_detect_cache_sizes` 的确有函数体、`default_cpu.c_init` 的初始化、`this_cpu` 指向初始化、`if(this_cpu->c_identify)` 与注释的 `c_init`，解释凭这一段文本可证的调用边和取不到的动态选支。沿真实入口查出哪个字段有默认赋值，哪个能沿用种子，哪类缓存助手写事件只在 G 的合成题中出现。核直接声明、定义、显式调用、回调槽、注释和假设的区分。结论限定上述投影，在本题的首末点之外保留调用上下文。[默认处理器对象和缓存助手](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L109-L121) [回调类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/cpu.h#L7-L20) [两个助手声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/cpu.h#L62-L63) [早期注释回调](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L325-L332) [完整路径条件调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L406-L409) [完整路径注释的回调](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L426-L427)

## 两图、字段寻址和重新取样

两图只建 G 组合成驱动。节点为 G（05 级别判定）、L1（05 写入）、H6（06 判定）、L2（06 写入）、H8（08 判定）、WIDTH（08 两个位宽写入）、CACHEBITS（物理位宽复制）、DONE（返回）。由一张 YAML 有向图取 A 路，另一张 DOT 取 B 路。下表是接口，不能把两张图的明细或样本共用为一份来源。四个 P 案另外在事实件中保留真实入口顺序。

| 边 | 有向端点 | 触发与直接依据 |
| --- | --- | --- |
| e01 | G → H6 | n 低于 05，略过 L1。[05 守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L92-L97) |
| e02 | G → L1 | n 达 05。[05 守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L92-L97) |
| e03 | L1 → H6 | 完成 05 的两次写入。[两次写入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L92-L97) |
| e04 | H6 → H8 | n 低于 06，缓存助手返回，题设接到第二次助手入口。[缓存返回条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L99-L106) [第二入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281) |
| e05 | H6 → L2 | n 达 06。[06 的门槛](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L99-L106) |
| e06 | L2 → H8 | 完成 06 写入，题设接到第二次入口。[06 写入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L99-L106) [第二入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281) |
| e07 | H8 → CACHEBITS | n 低于 08。[08 旁路及末句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281) |
| e08 | H8 → WIDTH | n 达 08。[08 门槛](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281) |
| e09 | WIDTH → CACHEBITS | 完成两个位宽字段写入。[08 的两次写入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L273-L277) [末句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L280) |
| e10 | CACHEBITS → DONE | 复制物理位宽后返回。[末次赋值和函数末尾](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281) |

各图解析 8 个节点、10 个有向边、7 个不同源、7 个不同目标、入口 G、终点集合 {DONE}，逐图列实数。每图保全 G01–G08×e01–e10 的 80 个坐标和全部零格，以事件或守卫的本案证据算 0/1 次。F203 表示新事实件。每案按 `/cases/<案>/<路线>` 建实际映射，路线键为 A、B。以 G01 为例，`/cases/G01/A/input/n` 与 `/cases/G01/B/input/n` 保留各路 n；`gates/leaf05`、`gates/leaf06`、`gates/leaf08` 各实存 left、op、right、result；`events` 为按发生顺序编号的数组，每项实存 source_site、field、before、after。各图把模板展开为可直接取值的 JSON Pointer，例如 `/cases/G01/B/gates/leaf05/left`，并与 B 路原输入交叉核值。每个引用写完整文件别名、具体案与路线的根指针，引用事件时带实际元素下标或命名键；用定义好的算式将一个或多个实值映射到本边次数。未达写点的零格应能追到使其不可达的本案守卫，避免引用不存在的事件。由此可按坐标追回原数、题面行、源码守卫或写句、方向与次数。

分别冻结两张图的原始字节后，从各成品**重新解析**。证据头列每图实际 Blob、SHA-256 短 12、字节/LF、边和案物理行。分别选 G01、G02、G03、G06 各取 e01–e10，共 40 笔/图，逐笔写图身份、位置、案键、源/目标、字段指针、原操作数、守卫/事件、复算事件次数，保留零。再用全 80 格核对每图的正/零数、穿越和与各案路线末态。事实图、DOT 图、证据的两组新样本、两组 R202-01 旧样本各自引用独立冻结来源。跨文件用数就地留实际版本和行摘要；自引用、循环摘要改用内部已固定的字段与行，最终文件摘要置于后冻件或外部收据。主表和索引的合计从六件最终成品重算并指回实数来源。

## 六件成果与计数

正式派发后交付目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/`。六件各自保有工单、批号、真实作者和实例、可见型号与档位、后台认证 UNATTESTED、发表角色、日期、阶段、实际读取、边界和开放项。每件的每处用数须指向本件的来源版本及具体原字段，包含相对路径、固定提交/Blob、SHA-256 短 12、字节/LF、物理行、用到的值和单位，分列真实身份/版本原署、字段声明、常量定义、调用/写入和题值位置。有文件版权署名时取该行；只有许可证或头文件保护符时说明所能定位的原文。登记原生原笔可披露的逻辑定位，公开只放短摘要。固定物件的用行摘要均按原始行字节（含行尾）计算。[来源纪律](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/conventions.md#L47-L56) [逐件使用处及固定原件](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L343-L356) [证据等级、规模及署名](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L100-L117)

| 成品 | 本件验收 |
| --- | --- |
| MANIFEST.md | 最后冻结，指向其余五件的最终版本、覆盖及短摘要。首次 G00 的时间、真实作者、四 ref/commit/tree、非树计数、目录空缺、单写锁、两 PR 分页与标记逐字段指回其实际主笔或补据。本人规范读账列来源、实收行、首末原生返回与最后确认。直接承担 R202-02 两项出处及两见证。P6 的本轮实数指各成品和五窗原行，另列规则来源。 |
| kernel-cpu-cache-geometry.md | 用两张紧凑表列八组助手及四个入口的值、单位和写者。链接实际案行、五字段两路结果、有差异的中间步骤及重复写入证据，说明回调和取叶的界限。汇总以最终事实件与证据实数为准。 |
| facts-and-boundaries.yaml | 结构化保留全部题面、各自独立的 A/B 过程、全部守卫、写序和阶段末态。每个 G 的十个坐标及完整第一张图、每个 P 的截点/来源从实际键可直接求得。收 R202-01 旧 YAML 的 108 格勘误。 |
| kernel-cpu-cache-geometry-paths.dot | 第二张可从原文解析的有向图，坐标按 B 路回查自身的图原行和 F203 的实际案键，节点和边 ID 不冲突。收 R202-01 旧 DOT 的 108 格勘误及 R202-03 旧 W 原用途的声明、条件、定义、调用和九案证据。旧图勘误写在元数据，保持新图只有题定八节点十边。 |
| deferred-findings.yaml | 按全 ID 续旧已闭、最新三项文档待判、历史技术待证与本题一个合并技术项。三项文档各链接本件勘误入口、旧原件与最近裁定。保留旧时点状态和本时点状态，技术项的权限与重开条件逐 ID 原样追溯。 |
| evidence.md | 新题五个正式逐字窗，两张新图各 40 笔实取的冻结样本，两张旧图各 48 笔 R202-01 样本勘误；各组独立计量。P01–P04 给正、旁路各一条可手复核的完整路径，其他按案行追溯。旧材料引用不计入新五窗。 |

提交前分别冻结事实件与 DOT，从两件实际原始字节取证，再完成证据、主表、延期及索引。审查成品所有明细、合计、零格及终点；逐件重启原链接与字段指针，尤核引用本合同具体案行、两路源语句、可见 Markdown 表和段内的链接。引用将来同轮发表三件时，从实际提交定位。作者冻结时的技术 P6、独审实数、设计稿 P6 按各自原件分开计量。

### 延期账与取证条件

203 作者继承 202 延期件 L36–88 的 53 项既有文档签闭全 ID、L90–94 当时仍开放的五项 R201。五项分取独审原件 L166、167、168、169、170 的签闭，并可回到前一轮采纳原件中的五个开放原 ID。独审 L174、175、176 的三项 R202 在 203 作者账各留 OPEN_AWAITING_INDEPENDENT_REVIEW。技术账逐 ID 取旧延期 L96–146 的 51 项与 L148 的 `MyOS2:202:U202-01`，每项保有历史状态、原证据/路径、所需权限和具证重开条件。因此作者 202 冻结为 53/5/52，202 采纳后 58/3/52，顺序为已闭文档/开放文档/技术待证。[原签闭](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L35-L88) [当时五项开放](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L89-L94) [当时的五项原裁定](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md#L231-L235) [继承技术账](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L95-L146) [第 52 项](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L147-L148) [202 独审逐项具名裁定](reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md)

本题增一个 `MyOS2:203:U203-01`，状态 needs_evidence。以一条有缓存覆盖、TLB 清零再累加的 G 案和一条有两处 08 读取的 P 案，留实际冻结普通值、字段来源、题面行与对象摘要。欲说明实际 CPU 的容量、TLB 或位宽，需相应授权、同一固定构建和装入对象、该 CPU 与可关联的一次入口（区分每个 08 调用点）、当次叶四字、同一结构体各时点与可核的实际调用/回调和写入记录。仅在与所取证据对应的主张上重开。作者冻结账按该一项合并为 **58/3/53**，203 审后账依真实独审，字段和文档勘误各按其证据裁定。[前项的权限、见证与范围](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L148) [缓存覆盖及 TLB 消费点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L99-L106) [第一次 08 调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L247-L250) [第二次 08 调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L269-L281)

### 五个强制证据窗

在 evidence.md 中按 P2 的路径和符号标准格式写正式标签，每处紧跟定义体内的 1–5 行逐字引用（保留制表符、空白、括号、原拼写），重开固定源码核回。五窗位于 `mykernel/arch/x86_64/kernel/cpu/common.c`，范围如下。其余支持材料（含回调类型、默认槽、门槛、条件声明和宏）逐处给固定来源，用普通引用，不增加正式标签。五个强制窗都成立时六件 P6 预期 5/5/0，以实做独立计数；设计者窗口数为 0。[P1、P2 和强制锚点](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L32) [P6 与 P9 计数](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L95)

| 标识符 | 逐字窗支持的唯一小结 |
| --- | --- |
| cpu_detect_cache_sizes | 06 的读字、L2 临时量、TLB 两段和、容量覆盖，窗口 L102–106。[定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L102-L106) |
| get_cpu_address_sizes | 08 的门槛及一对字节赋值，窗口 L273–277。[定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L273-L277) |
| early_cpu_init | 两项位宽预设，取 L309–312 这四行。[早期默认值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L309-L315) |
| get_cpu_cap | 单独的一次 08 取字与 EBX 消费点，L247–250。[定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L247-L250) |
| identify_cpu | 入口容量字段的显式初值，L388–390。[定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L388-L390) |

## 派发、发表与核回

设计依据为原生 Owner 决定及绑定、已发表种子、GitHub 已保存回包和固定 Git 对象。本轮设计从 202 执行 G04 保存点查到四树非树数 lead 1,995、exec 2,542、time 1,107、direct master 1,256。PR16 OPEN/ready，顶评分页 39/0、行评 0、reviews 1/0；PR17 OPEN/draft，顶评分页 100/100/100/100/6/0、行评 0、reviews 30/0。423 个历史正项各有唯一原评，578 个历史负项各为零。按本轮实际提交、PR17 发令和 PR16 导航的顺序，本次发令新增 13 个正标记（202 独审、双裁定、五项 R201 签闭、D00_201 签闭、三项 R202 文档退回及 203 TASK_RELEASE）。49 个负探针在该保存点各零，包含 203 未派席、未交付、未审、未签闭、未 HOLD 及历任候选个人交付；历史 201 的 HOLD、202 原发令和 202 的 EXEC-62 交付仍在各自原评。负项仅供精确检索。[202 交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7723966447) [201/272 同轮发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7723475070) [原主线 PR](https://github.com/08822407d/MyOS2/pull/16) [原执行 PR](https://github.com/08822407d/MyOS2/pull/17)

X16 串行发表 202 采纳件、检查点及 273，并对实际三件、PR17 发令、PR16 导航做 G04。由 X16 正式派 203 作者后，该作者本人取首次 G00，核真实绑定、版本、单写锁、实际四 ref 和 commit/tree、旧执行父 2,542 个非树项、预期六路径空缺、两 PR 正文及分页至空、原有标记和原笔。重开当次发表的 273、同轮 202 采纳和检查点，逐件开固定的 202 六件与唯一作者交付原评。首查各字段列原笔逻辑名、物理行、短摘要和可复核的原值，原笔没有的字段回其实际补据。本人实读 guidance 的 0–27，含 16 项 MyOS2 规范、工作令 L1–610、采用的 MA 1.1-r10.359、规定配套与 Mne 局部。各席记录每次实际返回和末行，截断补齐，压缩后先独立只读恢复。[角色分工和亲读](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610) [前合同现场派单和受限运行](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L360-L368)

203 作者按 G01–G03 完成私有六件、自检与冻结交回，X16 在原执行父采用 expected-head/force=false 串行仅增六件并回读。作者在接到发表通知后本人 G04，对实际 commit/parent/tree、活动及固定 Contents、API Blob、两 PR 到空页、唯一作者回执及本人冻结原件逐件复核，READY_FOR_MAINLINE_REVIEW / STOP_WRITING 后由另席独审。独审从各自固定原字节核题、两路线、两图、五窗、三项 R202 和账本，具名分别判定有界技术结论、正式结论和每个文档 ID；完整本地 P9 为 NOT_RUN 时，即使其余条件全部满足，正式结论上限仍为 PASS_PENDING_LOCAL。[阶段限制](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574) [各席职责](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610) [P6 和 P9](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L95) [核远端与间隔](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L59)

203 作者、独审及协调发表席各实读 63 号全文，执行其任务书必带句。“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。” [63 号原文](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

十三项协议按实登记。P1 六件公开只含短标识、分隔的普通字值及可公开的相对路径。P2/P6 从实际成品重新计五窗；P3、P9 从各自原始通道填 read_channel、启动自检逐字句、分支金丝雀。time 与历史 source-master 的选项 L32、panic L79 互相区分，当前 direct master 的两处与 time 同 Blob，应另核完整 ref 和提交对象。选项行和 `-fno-pie` 在 time 分处 L32、L33，按实际物理行引用。P4 负结论须写检索范围，P5 外部结论须有直接出处，P7–P8 按实记缺口和勘误，P9/P10 按文档六件与实际通道报告，P11–P13 核来源级别、规模及各席原署。阶段 2 只处理固定文本、原始字节和普通值。完整本地 P9、项目程序/脚本、编译预处理、链接、Graphviz、QEMU、真实 I/O 和安全测试均为 NOT_RUN。[读取与否定范围](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L53) [验收条款](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L95) [其余协议](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L100-L117) [启动原句](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/conventions.md#L6) [time 编译选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32-L33) [time panic](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [历史编译选项](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32-L33) [历史 panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) [当前 master 选项](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32-L33) [当前 master panic](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-203，实例 01a27820-a93e-76a3-b1ef-1157e4cd225e，客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。协调、采纳与发表　MYOS2-A-X16 内核分析主线续建，实例 01a2774a-a608-7312-9911-47c115a34886，客户端 gpt-6.3-astra / ultra。
