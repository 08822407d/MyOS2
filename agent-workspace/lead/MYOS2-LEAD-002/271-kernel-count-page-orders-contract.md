---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-COUNT-PAGE-ORDERS-201
record_type: bounded_source_model_successor_contract
evidence_class: 固定 Git 源码与发表件、具名裁定、GitHub 只读回取、本机授权原证、普通值题设
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-201
designer_task_id: 01a27549-0dd4-7031-abd5-219fe6052be1
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-15'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
lead_design_base_short12: 42ee771ca3c9
exec_parent_short12: 1e3cea1b4afd
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: 200 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: HOLD_UNTIL_OWNER_RESUMES
future_author_assignment: UNASSIGNED
future_independent_reviewer: UNASSIGNED
future_author_G00: NOT_TAKEN
future_result_directory_exists: false
authorized_window:
- 196
- 197
- 198
- 199
- 200
completed_at_design_freeze: 4/5
after_200_and_271_G04: 5/5
stop_before_author: 201
historical_design_counts:
  C12: 9
  C13: 1
  X14: 22
  X15_at_design_freeze: 9
  X15_after_200_and_271_G04: 10
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-60
reviewed_author_task_id: 01a27523-af3f-7ed1-b8b8-14e800af2e46
reviewed_author_model_per_owner: gpt-6.2-sol / max
reviewed_author_G04: PASS
reviewed_author_G04_at: '2026-12-14T23:44:36+08:00'
reviewed_author_proof_sha256_short12: 19b9fa468cdd
adopted_200_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_200_formal: RETURN_DOCUMENTATION
adopted_reviewer: MYOS2-LEAD-002-CODEX-REVIEW-200
adopted_reviewer_task_id: 01a2753b-2e7b-7a52-a445-60eeeda75e12
adopted_review_sha256_short12: 44b52e167054
closed_in_200:
- R199-01
- R199-02
- R199-03
- R199-04
- R199-05
D00:
- R200-01
- R200-02
- R200-03
- R200-04
after_200_review:
  closed_documents: 49
  open_documents: 4
  technical_deferred: 50
prospective_technical_item_after_resume: MyOS2:201:U201-01
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/
six:
- MANIFEST.md
- kernel-count-page-orders.md
- facts-and-boundaries.yaml
- kernel-count-page-orders-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-byte-case-mapping200-reviewed-count-page-orders201.md
read_channel: mixed
read_channel_detail: 本人核对 Git 固定对象、只读 GitHub GET 的四 ref 与树、两 PR 至空页、正式 270 同轮三件、200 六件及 14 份 time 文件。页常量的 _AC 原定义另由固定 Git 读取。
personal_guidance_readback:
  record: 201 设计席本人私有自检的 rule_read_ledger
  field_lines:
  - 2
  - 419
  canonical_subobject_sha256_short12: 18c7092b8042
  encoding: 字段值的键排序紧凑 UTF-8 JSON
  groups: 9
  items: 28
  project_documents: 16
  work_order_lines:
  - 1
  - 610
  adopted_MA: 1.1-r10.359，共用 01–14 及 16 全文和本项目接收配套
  Mne: 接收及命名的指定局部
  first_group_at: '2026-12-15T00:01:54+08:00'
  last_group_at: '2026-12-15T00:01:54+08:00'
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-cache-settings199-reviewed-byte-case-mapping200.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md
- mykernel/include/linux/kernel/bitops.h
- mykernel/include/linux/kernel/asm-generic/getorder.h
- mykernel/include/linux/kernel/log2.h
- mykernel/arch/x86_64/insns/bitops_arch.h
- mykernel/arch/x86_64/mm/page/page_const_arch.h
- mykernel/include/linux/kernel/asm-generic/bitsperlong.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/bits.h
- mykernel/mm/kmalloc/slab_common.c
- mykernel/include/uapi/linux/const.h
- mykernel/include/linux/kernel/ctype.h
- mykernel/lib/ctype.c
- mykernel/include/linux/lib/string_helpers.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
branch_canary_quotes:
- "\t-m64 -mcmodel=kernel -fverbose-asm \\"
- "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- 恢复后用哪一实际装入对象、常量选支、位宽和页定义对应同次输入及返回，按 MyOS2:201:U201-01 预留条件处理。
- 既有 50 项技术待证各随其原身份和证据条件承接。
adopted_review_original:
  publication_path: "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md"
  sha256_short12: "44b52e167054"
  bytes: 25740
  LF: 150
  line_mode: "下列为独审原件相对物理行。201 首次 G00 从实际同轮发表件唯一匹配整段换算。"
  claims: {"identity":{"lines":[7,16],"sha256_short12":"7a625ed15999","bytes":398,"TAB":0,"LF":10},"decision_and_ledger":{"lines":[36,54],"sha256_short12":"d07d3745ec54","bytes":327,"TAB":0,"LF":19},"200_frozen_six":{"lines":[96,105],"sha256_short12":"b496f32212ee","bytes":2245,"TAB":0,"LF":10},"technical_and_P6":{"lines":[122,128],"sha256_short12":"d1ae25853b83","bytes":3531,"TAB":0,"LF":7},"five_distinct_closures":{"lines":[134,138],"sha256_short12":"7194b58ddbe9","bytes":4126,"TAB":0,"LF":5},"R200-01":{"lines":[142,142],"sha256_short12":"d9d6df141e07","bytes":1170,"TAB":0,"LF":1},"R200-02":{"lines":[144,144],"sha256_short12":"705bfad82f4c","bytes":1112,"TAB":0,"LF":1},"R200-03":{"lines":[146,146],"sha256_short12":"63295df35f57","bytes":996,"TAB":0,"LF":1},"R200-04":{"lines":[148,148],"sha256_short12":"f7e70c22ec6f","bytes":1133,"TAB":0,"LF":1},"signature":{"lines":[150,150],"sha256_short12":"30038388e512","bytes":191,"TAB":0,"LF":1}}
private_receipt_locators:
  199_release_readback: {"logical_record":"199 同轮发表回读","sha256_short12":"af574efca4dc","bytes":30066,"LF":516,"field_windows":[{"purpose":"lead_G04 的时间、提交与 PR17 发令","lines":[417,423],"sha256_short12":"19dc8d2adf69","bytes":318,"TAB":0,"LF":7},{"purpose":"本轮 PR17 发令和 PR16 导航","lines":[513,514],"sha256_short12":"e42f6c0daa96","bytes":181,"TAB":0,"LF":2}]}
  199_closed_window: {"logical_record":"199 窗口封账","sha256_short12":"82d471a8edb7","bytes":6082,"LF":239,"field_windows":[{"purpose":"窗口、完成数、核回时间","lines":[2,11],"sha256_short12":"f49c8e1ec7e2","bytes":151,"TAB":0,"LF":10},{"purpose":"历史设计数与后继状态","lines":[228,238],"sha256_short12":"24a31dd60c78","bytes":329,"TAB":0,"LF":11}]}
  200_author_stop: {"logical_record":"200 作者本人停笔回执","sha256_short12":"1dae3e775051","bytes":3290,"LF":123,"field_windows":[{"purpose":"实际身份、时点、提交、评论、停笔及原证摘要","lines":[2,18],"sha256_short12":"2a489a7e2037","bytes":728,"TAB":0,"LF":17}]}
  200_personal_G04: {"logical_record":"200 作者本人发表后回读","sha256_short12":"19b9fa468cdd","bytes":3823,"LF":124,"field_windows":[{"purpose":"本人、时点与执行 ref","lines":[2,8],"sha256_short12":"cdf0ea71a677","bytes":327,"TAB":0,"LF":7},{"purpose":"评论、作者标记与冻结字节","lines":[120,123],"sha256_short12":"dacbfa2ce8d7","bytes":312,"TAB":0,"LF":4}]}
  200_personal_reading: {"logical_record":"200 作者实读账 read-ledger.json","sha256_short12":"d6d728783ccd","bytes":21743,"LF":581,"field_windows":[{"purpose":"原作者与 28 项","lines":[2,7],"sha256_short12":"62d6bab188fd","bytes":213,"TAB":0,"LF":6},{"purpose":"28 项的各自序号及原范围","lines":[8,317],"sha256_short12":"d00cd073dc39","bytes":10614,"TAB":0,"LF":310},{"purpose":"工作令 1–610","lines":[10,18],"sha256_short12":"abafbbd75216","bytes":332,"TAB":0,"LF":9},{"purpose":"MA 采用版本入口","lines":[186,194],"sha256_short12":"ba7595462179","bytes":456,"TAB":0,"LF":9},{"purpose":"本轮采用的全文入口","lines":[307,315],"sha256_short12":"8face24d5da4","bytes":320,"TAB":0,"LF":9},{"purpose":"九组原字段与各自时点","lines":[318,391],"sha256_short12":"34671e9ff51d","bytes":2803,"TAB":0,"LF":74},{"purpose":"16 项项目规范与采用范围","lines":[580,580],"sha256_short12":"da3fed087bf9","bytes":126,"TAB":0,"LF":1}]}
design_evidence_locators:
  GET: {"logical_record":"201 设计席本机只读回取","field":"actual_design_GitHub_GET","canonical_field_sha256_short12":"22f66d17a0f5","record_lines":[420,926],"locations":{"start":[421,421],"end":[422,422],"refs_commits_trees":[423,460],"GET_files":[461,761],"PR16_status":[765,765],"PR16_state":[764,764],"PR16_counts":[782,786],"PR16_pages":[769,781],"PR17_status":[803,803],"PR17_state":[802,802],"PR17_counts":[824,828],"PR17_pages":[807,823],"historical_positive":[848,848],"historical_negative":[849,849],"release_markers":[851,867],"negative_markers":[868,917],"preserved_200_markers":[919,922],"new_markers_zero":[923,923],"no_previous_positive_repeated":[924,924],"future_author_probe":[925,925]}}
  corpus: {"logical_record":"201 设计席既有合同检索","field":"corpus_checked","canonical_field_sha256_short12":"f958b4f0f6a8","record_lines":[927,941],"count":[930,930],"identifier_hits":[932,939]}
source_versions:
  C270: {"path":"agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md","commit_short12":"42ee771ca3c9","blob_short12":"afa611779a12","sha256_short12":"d46c0d78c55d","bytes":59431,"LF":359,"identity_or_file_header":{"lines":[7,16],"sha256_short12":"807a600db09f","bytes":398,"TAB":0,"LF":10},"identity_lines":[7,9,12]}
  R199: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md","commit_short12":"42ee771ca3c9","blob_short12":"c3d3ef903e06","sha256_short12":"dc14274d3983","bytes":36974,"LF":261,"identity_or_file_header":{"lines":[2,10],"sha256_short12":"56f8e199c733","bytes":350,"TAB":0,"LF":9},"identity_lines":[5,9]}
  CP199: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-cache-settings199-reviewed-byte-case-mapping200.md","commit_short12":"42ee771ca3c9","blob_short12":"04315ce34069","sha256_short12":"acd1d0b10ebc","bytes":10025,"LF":173,"identity_or_file_header":{"lines":[2,10],"sha256_short12":"1c31d8cbae1c","bytes":346,"TAB":0,"LF":9},"identity_lines":[5,9]}
  M200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md","commit_short12":"1e3cea1b4afd","blob_short12":"f36d4239356d","sha256_short12":"2c7bf8284b4c","bytes":114508,"LF":273,"identity_or_file_header":{"lines":[7,16],"sha256_short12":"630ef82d2dec","bytes":370,"TAB":0,"LF":10},"identity_lines":[8,10,13]}
  S200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping.md","commit_short12":"1e3cea1b4afd","blob_short12":"4f12482a9800","sha256_short12":"907a0e615548","bytes":34517,"LF":172,"identity_or_file_header":{"lines":[7,16],"sha256_short12":"630ef82d2dec","bytes":370,"TAB":0,"LF":10},"identity_lines":[8,10,13,46,47,48,49]}
  F200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml","commit_short12":"1e3cea1b4afd","blob_short12":"dd25840500d2","sha256_short12":"b8e75a2f1d6c","bytes":297396,"LF":1184,"identity_or_file_header":{"lines":[7,16],"sha256_short12":"630ef82d2dec","bytes":370,"TAB":0,"LF":10},"identity_lines":[8,10,13,48,49,50,51]}
  G200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping-paths.dot","commit_short12":"1e3cea1b4afd","blob_short12":"ae0aa0c50e9f","sha256_short12":"a3f841747555","bytes":52373,"LF":85,"identity_or_file_header":{"lines":[8,17],"sha256_short12":"31a76209b82c","bytes":437,"TAB":0,"LF":10},"identity_lines":[8,10,13,51,52,53]}
  D200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","commit_short12":"1e3cea1b4afd","blob_short12":"beebd5fe6c80","sha256_short12":"6668aecdfb02","bytes":67022,"LF":166,"identity_or_file_header":{"lines":[7,16],"sha256_short12":"630ef82d2dec","bytes":370,"TAB":0,"LF":10},"identity_lines":[8,10,13]}
  E200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md","commit_short12":"1e3cea1b4afd","blob_short12":"9277d8eaa2a2","sha256_short12":"adf51c36839b","bytes":62434,"LF":195,"identity_or_file_header":{"lines":[7,16],"sha256_short12":"630ef82d2dec","bytes":370,"TAB":0,"LF":10},"identity_lines":[8,10,13,49,50,55]}
  BO: {"path":"mykernel/include/linux/kernel/bitops.h","commit_short12":"a039d9803ade","blob_short12":"4b867c99cee0","sha256_short12":"32c38d217ce8","bytes":8259,"LF":314,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"d5e18cf33a7c","bytes":87,"TAB":0,"LF":3},"identity_lines":[1]}
  GO: {"path":"mykernel/include/linux/kernel/asm-generic/getorder.h","commit_short12":"a039d9803ade","blob_short12":"af126779d473","sha256_short12":"caa81c81ecff","bytes":1292,"LF":48,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"0924f0a117b4","bytes":105,"TAB":0,"LF":3},"identity_lines":[1]}
  LG: {"path":"mykernel/include/linux/kernel/log2.h","commit_short12":"a039d9803ade","blob_short12":"2a356cdf8877","sha256_short12":"8d8ba1089305","bytes":6968,"LF":250,"identity_or_file_header":{"lines":[1,6],"sha256_short12":"a36d547b0c1d","bytes":202,"TAB":0,"LF":6},"identity_lines":[1,4]}
  ARCH: {"path":"mykernel/arch/x86_64/insns/bitops_arch.h","commit_short12":"a039d9803ade","blob_short12":"87ae81db82d1","sha256_short12":"40b7d0f4a43e","bytes":12416,"LF":492,"identity_or_file_header":{"lines":[8,9],"sha256_short12":"ae62c42f1f77","bytes":40,"TAB":2,"LF":2},"identity_lines":[1,9]}
  PAGE: {"path":"mykernel/arch/x86_64/mm/page/page_const_arch.h","commit_short12":"a039d9803ade","blob_short12":"b10e280f26f0","sha256_short12":"e49343eb658e","bytes":3704,"LF":104,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"6747b8c5956f","bytes":101,"TAB":0,"LF":3},"identity_lines":[1]}
  WIDTH: {"path":"mykernel/include/linux/kernel/asm-generic/bitsperlong.h","commit_short12":"a039d9803ade","blob_short12":"56f71a53ad49","sha256_short12":"f52d1af17721","bytes":1172,"LF":33,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"3e5e716ca0ff","bytes":111,"TAB":0,"LF":3},"identity_lines":[1]}
  I64: {"path":"mykernel/include/uapi/asm-generic/int-ll64.h","commit_short12":"a039d9803ade","blob_short12":"14802a5ae5f4","sha256_short12":"99eec9bd74a3","bytes":874,"LF":38,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"6ae337e51681","bytes":92,"TAB":0,"LF":3},"identity_lines":[1]}
  BITS: {"path":"mykernel/include/linux/kernel/bits.h","commit_short12":"a039d9803ade","blob_short12":"cd48aca4a178","sha256_short12":"789a0156b9f9","bytes":1706,"LF":53,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"420008b8266a","bytes":85,"TAB":0,"LF":3},"identity_lines":[1]}
  USE: {"path":"mykernel/mm/kmalloc/slab_common.c","commit_short12":"a039d9803ade","blob_short12":"2ce4f5932db5","sha256_short12":"9cdcd3105363","bytes":7625,"LF":287,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"f7a6a6943e68","bytes":114,"TAB":0,"LF":3},"identity_lines":[1]}
  AC: {"path":"mykernel/include/uapi/linux/const.h","commit_short12":"a039d9803ade","blob_short12":"d8bcaf7e3151","sha256_short12":"1865860ade90","bytes":1091,"LF":38,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"4242d8b1d6d2","bytes":115,"TAB":0,"LF":3},"identity_lines":[1]}
  HC: {"path":"mykernel/include/linux/kernel/ctype.h","commit_short12":"a039d9803ade","blob_short12":"52d748164a42","sha256_short12":"378d9d2301fc","bytes":1990,"LF":77,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"22cce77bcc4f","bytes":85,"TAB":0,"LF":3},"identity_lines":[1]}
  TAB: {"path":"mykernel/lib/ctype.c","commit_short12":"a039d9803ade","blob_short12":"cc61818186e2","sha256_short12":"7e61eafaad23","bytes":1392,"LF":35,"identity_or_file_header":{"lines":[1,6],"sha256_short12":"09238f390949","bytes":113,"TAB":0,"LF":6},"identity_lines":[1,5]}
  STR: {"path":"mykernel/include/linux/lib/string_helpers.h","commit_short12":"a039d9803ade","blob_short12":"a10a8655652a","sha256_short12":"15050fe0cfb0","bytes":3681,"LF":141,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"65b1a9b19a1f","bytes":105,"TAB":0,"LF":3},"identity_lines":[1]}
  OPTT: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"a039d9803ade","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"5430ef700f75","bytes":53,"TAB":0,"LF":3},"identity_lines":[]}
  OPTH: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"e8e60cd19540","blob_short12":"69f129d529fe","sha256_short12":"fb42dce04a4a","bytes":2546,"LF":78,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"5430ef700f75","bytes":53,"TAB":0,"LF":3},"identity_lines":[]}
  OPTM: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"265f8a5a04cd","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"5430ef700f75","bytes":53,"TAB":0,"LF":3},"identity_lines":[]}
  PANT: {"path":"mykernel/debug/panic.c","commit_short12":"a039d9803ade","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"5d6ca1fc27ea","bytes":69,"TAB":0,"LF":3},"identity_lines":[1,5]}
  PANH: {"path":"mykernel/debug/panic.c","commit_short12":"e8e60cd19540","blob_short12":"a66882bf491d","sha256_short12":"45f2862ffa29","bytes":6476,"LF":213,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"5d6ca1fc27ea","bytes":69,"TAB":0,"LF":3},"identity_lines":[1,5]}
  PANM: {"path":"mykernel/debug/panic.c","commit_short12":"265f8a5a04cd","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"5d6ca1fc27ea","bytes":69,"TAB":0,"LF":3},"identity_lines":[1,5]}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","commit_short12":"42ee771ca3c9","blob_short12":"ddc6117ded77","sha256_short12":"199d80aca4e3","bytes":90690,"LF":610,"identity_or_file_header":{"lines":[1,12],"sha256_short12":"d4390a3c7927","bytes":554,"TAB":0,"LF":12},"identity_lines":[6,7]}
  CO: {"path":"agent-workspace/conventions.md","commit_short12":"42ee771ca3c9","blob_short12":"ca21465d1319","sha256_short12":"78cf52c177ed","bytes":6041,"LF":63,"identity_or_file_header":{"lines":[1,3],"sha256_short12":"9ce39a0b136b","bytes":143,"TAB":0,"LF":3},"identity_lines":[17]}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","commit_short12":"42ee771ca3c9","blob_short12":"ebb0e304cf48","sha256_short12":"3a38f239f4a8","bytes":10239,"LF":117,"identity_or_file_header":{"lines":[1,12],"sha256_short12":"8fa7479bb103","bytes":1083,"TAB":0,"LF":12},"identity_lines":[]}
  SIZE: {"path":"agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","commit_short12":"42ee771ca3c9","blob_short12":"3b92828411e5","sha256_short12":"4170527390d2","bytes":6476,"LF":68,"identity_or_file_header":{"lines":[1,12],"sha256_short12":"ee5de08274d1","bytes":494,"TAB":0,"LF":12},"identity_lines":[6,7]}
  C247: {"path":"agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md","commit_short12":"42ee771ca3c9","blob_short12":"b8299bdda6bf","sha256_short12":"6ca72e10e1eb","bytes":34066,"LF":282,"identity_or_file_header":{"lines":[6,12],"sha256_short12":"0bb4409a9f2d","bytes":315,"TAB":0,"LF":7},"identity_lines":[7,9]}
  RETRY: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","commit_short12":"42ee771ca3c9","blob_short12":"2dd70d822b3b","sha256_short12":"a60f26834a71","bytes":6281,"LF":79,"identity_or_file_header":{"lines":[1,12],"sha256_short12":"34a2788979cc","bytes":421,"TAB":0,"LF":12},"identity_lines":[8,10]}
direct_source_uses:
  C270: [["270 的五批窗口与计数条件",34,50,"d4780e13abaa"],["270 的字节及字符串范围",279,291,"a373c0fa457e"],["270 设计时点及两个条件数",34,50,"d4780e13abaa"],["270 对实取来源和历史续账的要求",332,347,"1d168bcd8d35"],["各件按使用处登记来源",332,345,"1f9ff39c7034"],["私有原笔可披露的定位字段",345,345,"978ec9eda018"],["私有材料公开定位范围",345,345,"978ec9eda018"],["两图分别从实物取边的前例",328,330,"648fbdfe5513"],["逐件来源、物理行与成品次序",332,345,"1f9ff39c7034"]]
  WO: [["五批停点和用量登记",595,596,"6ab046c3bf48"],["分席及实际回读",604,607,"0f80b00e26a7"],["五批回读及停点",595,596,"6ab046c3bf48"],["实际派单与收据",604,607,"0f80b00e26a7"],["本窗计数与停靠规则",589,595,"438bb9276088"],["分席、读账和恢复程序",603,608,"e208418e0041"],["各席职责",604,607,"0f80b00e26a7"],["阶段 2 边界",574,574,"c21fbfce9a6a"]]
  BO: [["位长入口",40,46,"735d0a3e4824"],["两种宽度的计数入口",157,182,"ffdb0e64368c"],["fls_long 的宽度选择及返回声明",157,162,"4d11cc24a686"],["位长入口签名与取值",40,45,"a91b71e531b6"],["窄计数声明和返回",164,170,"1bc0ac5a0f66"],["长计数声明、转换和返回",178,183,"81bf3e0d053f"],["位长输入",40,46,"735d0a3e4824"],["两种计数输入",164,183,"cbb02d067c0f"],["位长是否减一的直接实现",40,46,"735d0a3e4824"],["零值、前减、宽度及返回",157,182,"ffdb0e64368c"],["计数为零时的各自处理",164,182,"af197cdddf8a"],["长计数阶及输入声明",172,183,"ff0db7cbe9b2"],["L40–41",40,41,"94c4417c7255"],["L44–45",44,45,"ba1ec8074eb4"],["L164–165",164,165,"c1b9af7cc103"],["L166–169",166,169,"9f0f0ae81f7b"],["L178–179",178,179,"bb24055df49d"],["L180–182",180,182,"e3cf313cb6a7"]]
  GO: [["页阶的用途、输入边界和两条源码路线",24,44,"73afac500362"],["页阶声明与常量选择",29,38,"185e266b35d9"],["字节页阶声明和两个分支",29,43,"3cb67864e34c"],["外层常量路径及调用表达式",29,38,"185e266b35d9"],["非恒定路径的减、移与调用",40,43,"0509bf698041"],["零字节的接口边界和文本分支",24,38,"a05a7ea7ddf2"],["另一条文本路径",40,43,"0509bf698041"],["页阶的最小粒度及定义域",14,27,"f60bc1532698"],["L29–30",29,30,"d106e0cd16ca"],["L40–43",40,43,"0509bf698041"],["定义域及源码路径",24,44,"73afac500362"],["页阶的所有模型支路",24,44,"73afac500362"],["已知接口与条件路径",24,44,"73afac500362"]]
  USE: [["字节实参与阶数消费者",260,269,"c1ab3679ad6a"],["字节型实参与消费者位置",265,268,"ac80126ba9e8"],["实际消费者所需的关联范围",265,268,"ac80126ba9e8"]]
  C247: [["247 的整数取整范围",203,210,"03969f621445"]]
  SIZE: [["按技术增量合包",39,51,"9d5cfc0f7343"]]
  R199: [["199 采纳、署名与嵌入起点",80,92,"03363313686e"],["199 原件末段",249,261,"13251d623909"]]
  CP199: [["检查点当时的回读字段",76,80,"7a881f216d8f"],["同轮计数条件",103,104,"d3ec43b09e7b"]]
  M200: [["200 作者首次 G00",159,183,"5b4f35534749"],["MANIFEST.md",7,16,"630ef82d2dec"],["200 索引的实测字段与规则字段",48,49,"4c790a6bb450"],["索引实际登记的证据与图数据段",209,223,"b88874720a32"],["原 personal_guidance 字段",50,50,"a2495db65462"],["200 作者实读与首次 G00 的不同字段",50,54,"2e1667abc2ad"]]
  S200: [["kernel-byte-case-mapping.md",7,16,"630ef82d2dec"]]
  F200: [["facts-and-boundaries.yaml",7,16,"630ef82d2dec"],["原说明字段",55,55,"bdd25cd54d66"],["A 原数组及起点",75,76,"459ea5ab7aef"],["A 原数组末端",330,331,"2800e7ce8f32"],["B 原数组及起点",623,624,"d362806add51"],["B 原数组末端",878,879,"470bf3a7c388"],["A 的 41 原行",141,141,"6e46ea3a61ee"],["B 的 41 原行",689,689,"e7db22eeed12"]]
  G200: [["kernel-byte-case-mapping-paths.dot",8,17,"31a76209b82c"]]
  D200: [["deferred-findings.yaml",7,16,"630ef82d2dec"],["200 作者冻结账与当时 D00",56,62,"35d44a91e68b"],["200 作者时点及待审 ID",56,62,"35d44a91e68b"],["第一组及后一组表头",63,104,"ceb5c14a0bfa"],["另四项签闭与五项待独审",104,114,"608e72d80cea"],["49 项已有技术待证",115,164,"9f90eb7dc255"],["200 新增项和原重开条件",165,166,"d6c7de8b69c3"]]
  E200: [["evidence.md",7,16,"630ef82d2dec"],["L66",66,66,"70cc9f2da34f"],["L68–69",68,69,"6451e7fb9316"],["L76",76,76,"aa47dde07da5"],["L78–79",78,79,"9faf26713b8a"],["L86",86,86,"a47f42ba9acf"],["L88–90",88,90,"aab16304bda8"],["L97",97,97,"79d23505ecde"],["L99–101",99,101,"4b62ee3fd4b6"],["200 Q1 的类型说明及原窗",62,69,"52f825b2b080"],["200 Q2 的类型说明及原窗",72,79,"faf80df23e03"]]
  TAB: [["物理表行及第 2 槽",20,20,"a9f5970da0cf"]]
  HC: [["上类位定义",12,12,"a9c32006773c"],["十六进制数字位定义",18,18,"57ec8ab7c81b"],["L57–58",57,58,"6451e7fb9316"],["L51–52",51,52,"9faf26713b8a"],["upper 类型、参数与符号",55,56,"4aedb7d54620"],["upper 算术和返回",57,58,"6451e7fb9316"],["lower 类型、参数与符号",49,50,"66a46e2482bb"],["lower 算术和返回",51,52,"9faf26713b8a"]]
  PRO: [["P6 计数规则",55,65,"f3b00d9d6555"],["正式定义体锚点",21,32,"32b87bcf2563"],["全件计数规则",55,65,"f3b00d9d6555"],["输入规模、身份与验收口径",108,117,"8e97dd04ca2a"],["P9 实际验收及适用项",76,95,"7d2d7db4ce9e"],["快照与定义体",15,32,"320c776031ba"],["实测计数",55,65,"f3b00d9d6555"],["P9 编号",76,95,"7d2d7db4ce9e"]]
  STR: [["L95–97",95,97,"aab16304bda8"],["L102–104",102,104,"4b62ee3fd4b6"]]
  BITS: [["字节位数",13,13,"b1e84432b50e"]]
  I64: [["32、64 位命名类型及底层类型",26,35,"bbd809109d4e"]]
  WIDTH: [["长字位数",7,7,"9d0fa8a4590c"]]
  PAGE: [["页常量来源",6,10,"f457a2fb7d10"],["页移位常量",8,10,"42eef1e678c0"]]
  AC: [["C 常量后缀的定义",16,21,"99d68494af78"]]
  ARCH: [["fls 的计数约定和声明",193,205,"5cc9cbea8dd3"],["32 位源码注释、约束和加一",208,223,"a1566ee57b55"],["fls64 的计数约定和声明",226,239,"4535ad595093"],["64 位源码初值、约束和加一",239,249,"e376ae8a8f25"],["32 位位置约定",196,205,"718f40dc546f"],["64 位位置约定",229,238,"99105149258f"],["fls64 注释、签名及返回",229,249,"651e7acf19cf"],["VFLS 使用的位置约定",229,238,"99105149258f"],["32 位文本的零值条件",208,223,"a1566ee57b55"],["64 位文本的零值条件",239,249,"e376ae8a8f25"]]
  LG: [["ilog2 的常量守卫及两个操作数",149,156,"eeded87aa6b1"],["KLOG 内使用的算式",149,155,"2e69f64ebeb5"]]
  CO: [["项目出处纪律",35,53,"24bb94a153fb"],["作者启动自检原句",6,6,"35a326e1d050"]]
  OPTT: [["time 选项",32,32,"eaff0a1510e6"]]
  PANT: [["time panic",79,79,"fbc05cdd7f27"]]
  OPTH: [["历史 master 选项",32,32,"7d1829eaf4fa"]]
  PANH: [["历史 master panic",79,79,"274d8814828a"]]
  OPTM: [["direct master 选项",32,32,"eaff0a1510e6"]]
  PANM: [["direct master panic",79,79,"fbc05cdd7f27"]]
  RETRY: [["发表后的远端核回和有限重试",51,79,"3500dfa125ab"]]
---

# 271 号合同　内核计数阶数与字节页阶

**201 批暂停在派作者之前。** 196–200 窗在本稿冻结时为 4/5。200 裁定与本合同由 X15 同轮发表并分别完成 G04 后才计 5/5。201 的执行状态为 HOLD_UNTIL_OWNER_RESUMES。作者与独审尚未指派，作者首次 G00 尚未取得，结果目录尚未建立。C12、C13、X14 历史设计数分为 9、1、22，X15 此时为 9，同轮回读后为 10。[270 的五批窗口与计数条件](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L34-L50) [五批停点和用量登记](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L595-L596) [分席及实际回读](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L604-L607)

内核中，元素个数和内存字节数都可以换算为“阶”。混用两种单位会使同一个返回数失去意义。201 先检验一个计数的二进制位长与容纳该计数的最小二次幂指数何时相同，再比较 32 位与 64 位入口在共同取值范围内的结果，最后从给定字节数求能容纳它的最小页阶。kmalloc_large 的源码将 size 送入 get_order，将所得阶数传给 alloc_pages，本合同追到这个实参为止。[位长入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L40-L46) [两种宽度的计数入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L157-L182) [页阶的用途、输入边界和两条源码路线](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L24-L44) [字节实参与阶数消费者](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slab_common.c#L260-L269)

在 lead@42ee771ca3c9 的主线目录直接子项中，我读取了 206 份文件名以数字起始、以 -contract.md 结束的合同。按完整标识符检索 get_bitmask_order、get_count_order、get_count_order_long、get_order，四项均为零命中。相近的 247 验收整数倍数和最近商，270 验收大小写表映射与循环终止。本批用同一组位宽和页粒度验收四个入口，限定两张输入表及一处调用定位。[247 的整数取整范围](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md#L203-L210) [270 的字节及字符串范围](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L279-L291) [按技术增量合包](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L39-L51)

## 接续的原件与时点

正式 270、199 采纳件及检查点的固定提交为 42ee771ca3c9。三个 Git Blob 短 12 分别为 afa611779a12、c3d3ef903e06、04315ce34069。199 原独审 32,663 字节在采纳件 L92–261 唯一整段匹配。270 设计时为 3/5，X15 为 8。其检查点的 lead 回读字段保留发表时的待核状态。实际 199/270 回读为上海时间 2026-12-14 23:19:46，随后封账为 4/5、X15 为 9。本机 199 同轮回读和封账的最小取证位置列在合同头。[270 设计时点及两个条件数](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L34-L50) [199 采纳、署名与嵌入起点](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md#L80-L92) [199 原件末段](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md#L249-L261) [检查点当时的回读字段](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-cache-settings199-reviewed-byte-case-mapping200.md#L76-L80) [同轮计数条件](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-cache-settings199-reviewed-byte-case-mapping200.md#L103-L104) [270 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7703889150) [PR16 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7703893187)

200 发表六件固定在 exec@1e3cea1b4afd。与唯一父 e0e958f2f59d 逐路径、模式、种类和对象比对，2,524 个旧非树项逐项相同，新增恰为六件，合计 628,250 字节，树中现有 2,530 项。EXEC-60 于上海时间 2026-12-14 23:44:36 完成其本人 G04 并停笔，原证短摘要 19b9fa468cdd。下表指向各件原署，版本、字节数和 LF 可由各自原件复取。[200 作者首次 G00](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L159-L183) [200 执行提交与父](https://github.com/08822407d/MyOS2/commit/1e3cea1b4afd) [EXEC-60 唯一正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7704644387)

| 200 成品与具名来源 | Git Blob 短 12 | SHA-256 短 12 | 字节 | LF |
| --- | --- | --- | ---: | ---: |
| [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L7-L16) | f36d4239356d | 2c7bf8284b4c | 114,508 | 273 |
| [kernel-byte-case-mapping.md](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping.md#L7-L16) | 4f12482a9800 | 907a0e615548 | 34,517 | 172 |
| [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L7-L16) | dd25840500d2 | b8e75a2f1d6c | 297,396 | 1,184 |
| [kernel-byte-case-mapping-paths.dot](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping-paths.dot#L8-L17) | ae0aa0c50e9f | a3f841747555 | 52,373 | 85 |
| [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L7-L16) | beebd5fe6c80 | 6668aecdfb02 | 67,022 | 166 |
| [evidence.md](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L7-L16) | 9277d8eaa2a2 | adf51c36839b | 62,434 | 195 |

X15 已采纳 REVIEW-200 的技术裁定 PASS_BOUNDED_SOURCE_MODEL 和正式裁定 RETURN_DOCUMENTATION。200 六件的 P6 与独审复核均为 4/4/0。R199-01 至 R199-05 分别签闭，R200-01 至 R200-04 分别开放。独审原件为 25,740 字节、150 LF，SHA-256 短 12 为 44b52e167054。原件相对 L36–54 给结论与台账，L134–138 为五项签闭，L142、144、146、148 为本次四项退回。恢复后从同轮实际采纳件唯一匹配整段原字节，将这些相对行换算为真实发表物理行，并分别核外层采纳与内层署名。 [200 具名裁定和采纳](reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md) [200 作者冻结账与当时 D00](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L56-L62) [270 对实取来源和历史续账的要求](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L332-L347)

## 四项独立文档补正

四项全前缀均为 CORE-KERNEL-BYTE-CASE-MAPPING-200::。恢复后的作者在 201 的对应成品附具勘误，四项各记 OPEN_AWAITING_INDEPENDENT_REVIEW。独审逐个全 ID 在自己署名下写出原用途、独立重取的字段、依据及判闭或保留的理由。200 原件、原署及其原结论继续作为定版依据。 [四项退回原件](reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md) [各件按使用处登记来源](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L332-L345)

### R200-01　两路槽位实际保存了哪些字段

在 201 的 facts-and-boundaries.yaml 单列历史补正，索引直接导航到这处。200 事实件 L55 的 source_slot 对两路给了一句说明。分别解析 A_slots（L75–331）与 B_slots（L623–879）的键集合和原下标，重数各 256 笔。A 有 b、syntax、mask、table_line_slot、definition_lines，B 有 b、mask、table_line_slot、definition_lines。逐路说明哪些值在记录内可直接取到，哪些值要按其位置回固定表取到。[原说明字段](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L55) [A 原数组及起点](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L75-L76) [A 原数组末端](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L330-L331) [B 原数组及起点](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L623-L624) [B 原数组末端](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L878-L879)

以十六进制 41 作同槽见证。A 原行给字面式 _U|_X 及十进制掩码 65。B 原行给掩码 65、L20 的第 2 槽、两项定义行 L12 与 L18。根据 B 自己的定位到 ctype.c L20 第 2 槽重新取得字面式，再从 ctype.h 两个分别的定义行复得掩码。核回两路字段集、原行和独立定位后方可签闭。补正保留 B 原记录的字段集合。[A 的 41 原行](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L141) [B 的 41 原行](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L689) [物理表行及第 2 槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L20) [上类位定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L12) [十六进制数字位定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L18)

### R200-02　从索引的 P6 实测值回到四处原窗

201 索引从 200 索引 L48 的 self_check 及 L49 的 P6_basis 起笔。后者给计数规则。按冻结六件原字节实数正式标签，依交付次序为 0、0、0、0、0、4，再由下表逐项核符号、标签、定义体、TAB 和末尾 LF。201 索引应从这项实测陈述直接定位六件各自版本、四个标签和窗口。两个图取样区各有自己的用途。作者核回四个原窗，独审重复全六件计数与原字节对比，分别得出 4/4/0 方可签闭。[200 索引的实测字段与规则字段](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L48-L49) [索引实际登记的证据与图数据段](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L209-L223) [P6 计数规则](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65)

| 200 原窗 | 200 证据标签 | 200 证据原字节 | 固定 time 定义体 | 字节 / TAB / LF | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- |
| Q1 __toupper | [L66](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L66) | [L68–69](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L68-L69) | [L57–58](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L57-L58) | 44 / 4 / 2 | 6451e7fb9316 |
| Q2 __tolower | [L76](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L76) | [L78–79](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L78-L79) | [L51–52](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L51-L52) | 44 / 4 / 2 | 9faf26713b8a |
| Q3 string_upper | [L86](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L86) | [L88–90](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L88-L90) | [L95–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h#L95-L97) | 54 / 7 / 3 | aab16304bda8 |
| Q4 string_lower | [L97](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L97) | [L99–101](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L99-L101) | [L102–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h#L102-L104) | 54 / 7 / 3 | 4b62ee3fd4b6 |

### R200-03　从索引的作者实读声明追回私有原账

201 索引在历史 personal_guidance 用途处登记 200 作者原账的逻辑名 read-ledger.json、短摘要 d6d728783ccd、21,743 字节、581 LF，以及下列字段的原物理行。原账由有本机读取权限的经办席按摘要取回。L2–7 绑定作者、实例、轮次和 required_entries。L8–317 有序号 0–27 的 28 项，其中 0–15 为 16 项项目规范。首项 L10–18 给工作令和 L1–610 的范围。16–20 对应 MA 接收配套，21–24 对应 Mne 局部，25–27 对应审阅包与共用全文。采用的发布版本可从条目 16 的 L186–194 重取，配套全文从条目 27 的 L307–315 定位。L580 给项目采用范围。将条目、范围与九组各自的时点合在原用途下核对。MyOS2 实际采用的共用版本为 1.1-r10.359。[原 personal_guidance 字段](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L50) [私有原笔可披露的定位字段](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L345) [200 独审的原账核实](reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md)

| 200 原账组内编号 | 组字段原行 | 时点字段原行 | 原值（上海时间） |
| --- | --- | --- | --- |
| 0–0 | L320–325 | L325 | 2026-12-14T23:20:56.788236+08:00 |
| 1–3 | L328–333 | L333 | 2026-12-14T23:20:56.807853+08:00 |
| 4–7 | L336–341 | L341 | 2026-12-14T23:20:56.825553+08:00 |
| 8–11 | L344–349 | L349 | 2026-12-14T23:20:56.841525+08:00 |
| 12–15 | L352–357 | L357 | 2026-12-14T23:20:56.860968+08:00 |
| 16–20 | L360–365 | L365 | 2026-12-14T23:20:56.879088+08:00 |
| 21–24 | L368–373 | L373 | 2026-12-14T23:20:56.895947+08:00 |
| 25–26 | L376–381 | L381 | 2026-12-14T23:20:56.915147+08:00 |
| 27–27 | L384–389 | L389 | 2026-12-14T23:20:56.932659+08:00 |

九个时间均为原字段 captured_local_mtime，表示当时读取的组输出文件修改时间。200 作者首次 G00 另有独立时点。201 作者和独审各自在获准本机读取原账，逐组核原字段与保留输出的短摘要和时间，能从 201 索引重得 16、28、工作令及采用范围后才可签闭。公开材料仅留逻辑名、短摘要、计数、原字段行和相应时点。完整摘要、原账、转录、实际目录及配套项目内部正文均留在本机。若原账或权限缺失，登记受影响字段并保留开放状态。[200 作者实读与首次 G00 的不同字段](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L50-L54) [私有材料公开定位范围](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L345)

### R200-04　Q1 和 Q2 的返回类型及函数体各有直接出处

201 的 evidence.md 在独立的历史勘误处逐项注明 200 原说明、声明与原窗。Q1 的说明在证据 L64，原类型 unsigned char、参数 c 的类型和函数名从 ctype.h L55–56 取得，声明短摘要 4aedb7d54620。条件、算术和 return 从 L57–58 取得。Q2 的说明在证据 L74，声明在 ctype.h L49–50，短摘要 66a46e2482bb，条件、算术和 return 在 L51–52。两处均核旧证据声明的实际用途、对应签名字段、函数体原动作与各自短摘要，才可签闭。旧窗口在本项沿用普通定位，新一批 P6 单独实数。[200 Q1 的类型说明及原窗](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L62-L69) [upper 类型、参数与符号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L55-L56) [upper 算术和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L57-L58) [200 Q2 的类型说明及原窗](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L72-L79) [lower 类型、参数与符号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L49-L50) [lower 算术和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L51-L52)

## 普通值模型与题值

本题取八位字节、32 位 unsigned int、64 位 unsigned long 与 unsigned long long。函数形参按其声明记录。比较位宽、常量、返回类型和调用处，各自使用直接依据。题设采用固定 x86 页常量 PAGE_SHIFT 为 12，每页 4,096 字节，在 C 记法下 _AC(1,UL) 形成相应常量。get_order 的小值比较用的是函数体里的 1UL 和 PAGE_SHIFT。[字节位数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bits.h#L13) [32、64 位命名类型及底层类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L26-L35) [长字位数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/bitsperlong.h#L7) [页常量来源](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/page/page_const_arch.h#L6-L10) [C 常量后缀的定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/const.h#L16-L21) [页阶声明与常量选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L29-L38)

对 fls、fls64，题设采用相应源码注释的计数约定，输入零时为零，正值时给从 1 起算的最高置位位置。字面源码中的内汇编、输入输出约束、零值相关说明和最终加一各自定位。此处将位置函数作为普通整数关系，真实 CPU、编译器选择与装入对象归入待证。fls_long 按 sizeof(l) 在两个入口间选择，其声明返回 unsigned int。三个计数入口及字节页阶入口分别按自己的 int 返回记录。[fls 的计数约定和声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L193-L205) [32 位源码注释、约束和加一](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L208-L223) [fls64 的计数约定和声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L226-L239) [64 位源码初值、约束和加一](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L239-L249) [fls_long 的宽度选择及返回声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L157-L162) [位长入口签名与取值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L40-L45) [窄计数声明和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L164-L170) [长计数声明、转换和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L178-L183) [字节页阶声明和两个分支](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L29-L43)

### 元素数与位长

表中数字为非负整数，0x 前缀表示十六进制。各案均送入长计数入口。原数可表示为 unsigned int 时，另送入位长入口和窄计数入口。其余两格记 OUTSIDE_U32，保留原数、位宽和原因。每个入口使用相同原数的独立副本。窄类型的截断值未列入题域。[位长输入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L40-L46) [两种计数输入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L164-L183)

| 案 | 元素个数 n |
| --- | ---: |
| C01 | 0 |
| C02 | 1 |
| C03 | 2 |
| C04 | 3 |
| C05 | 4 |
| C06 | 5 |
| C07 | 0x7FFFFFFF |
| C08 | 0x80000000 |
| C09 | 0x80000001 |
| C10 | 0xFFFFFFFF |
| C11 | 0x0000000100000000 |
| C12 | 0x0000000100000001 |
| C13 | 0x8000000000000000 |
| C14 | 0xFFFFFFFFFFFFFFFF |

A 路从各入口定义按实际表达式次序记录原类型、有无零值早退、是否执行前减、传入哪一位置函数、该调用的参数与类型、返回值和类型。位置函数用本宽度的逐位扫描实现。B 路只读本表和位宽。它用独立的递增自然数幂区间得到位长，用能容纳正计数的最小二次幂指数得到两个计数阶。零输入另按各入口的源约定建项。两路互不取用对方行或汇总。逐案对照适用性、带类型返回及第一处差异，区分早退与位置函数接收零。将可共同进入窄、宽计数的结果分别对回，并从原案说明位长与计数阶在零、正二次幂和其他正数上的关系。大幂的上下界在数学整数中构造，记录数值和位宽域。[位长是否减一的直接实现](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L40-L46) [零值、前减、宽度及返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L157-L182) [32 位位置约定](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L196-L205) [64 位位置约定](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L229-L238)

### 字节到最小页阶

| 案 | 字节数 s |
| --- | ---: |
| P01 | 0 |
| P02 | 1 |
| P03 | 4095 |
| P04 | 4096 |
| P05 | 4097 |
| P06 | 8191 |
| P07 | 8192 |
| P08 | 8193 |
| P09 | 12288 |
| P10 | 0x0000000100000000 |
| P11 | 0x0000100000000000 |
| P12 | 0x0000100000000001 |
| P13 | 0x8000000000000000 |
| P14 | 0xFFFFFFFFFFFFFFFF |

每案分别测算两种明确给定的源码选择 K、V。K 指题设令外层常量谓词为真，在调用 ilog2 时也取其常量选支。V 指外层谓词为假，依次记录无符号减一、按 PAGE_SHIFT 右移和传入 fls64 的值。K 记录已求值守卫、是否进入小值返回、是否调用 ilog2，以及实际求得的中间值。ilog2 的小值分支和 clzll 分支从本宏原文定位，后者按 64 位非零输入的前导零计数建模。中间值记录输入类型、转换、移位个数和返回声明。两个选择是合同设定，实际构建走哪一条按待证保存。[外层常量路径及调用表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L29-L38) [非恒定路径的减、移与调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L40-L43) [ilog2 的常量守卫及两个操作数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L149-L156) [页移位常量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/page/page_const_arch.h#L8-L10) [fls64 注释、签名及返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L229-L249)

P01 的 s 为零。get_order 接口文档在原行明示零输入的结果不在定义域。两路都给该案的域状态 OUTSIDE_DOCUMENTED_DOMAIN，数值结果留空。单列源码中常量零分支及非常量表达式的位置、可见操作和返回类型，不把这个域外案计入最小页阶等式或数值合计。元素数为零的两个计数入口仍按自己的定义处理。[零字节的接口边界和文本分支](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L24-L38) [另一条文本路径](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L40-L43) [计数为零时的各自处理](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L164-L182)

对每个正 s，B 路直接用自然数整除与余数构造所需页数 p，再从 1 页开始依次倍增，取首个覆盖 p 的页数及其指数 k。证实覆盖性和最小性，k 为零时单独标记下界，k 大于零时记录上一档容量。以 p 为独立长计数输入重取其计数阶，和 K、V 的页阶核对。B 不读取 A 的前减、移位、最高位或选支表。保留 s、商、余数、p、k、覆盖页数与字节数的单位。中间容量使用数学整数，源入口的带宽数值另存。比对三个结果的值、返回类型和域状态。主表逐案展示两个模式、页数与覆盖区间，举出一组跨页边界和一组跨二次幂页数边界的见证，各自回指冻结事实原行。[页阶的最小粒度及定义域](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L14-L27) [长计数阶及输入声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L172-L183) [字节型实参与消费者位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slab_common.c#L265-L268)

事实件保存两路各自的原输入、推导与逐案结果。主表汇总按入口和位宽重数适用、域外、零值早退、传入零的位置函数调用、值与类型一致或不一致的格数。字节部分按 K、V 分开重数文档域外、小值返回、ilog2 调用和 fls64 调用，独立统计非空结果数、覆盖性、最小性以及同 p 的长计数一致数。没有执行的操作记为空，并给所处支路。验证时从最终事实逐案字段重算主表每一个汇总，与第二路独立结果及最终可见表格再核一次。

## 四处正式引文与两张有向图

201 作者把四个正式定义体标签及其代码窗放在 evidence.md。每个标签紧跟本符号的 1–5 行原文，保留 TAB、空行及末尾 LF。声明和出处在相邻的普通行单独登记，说明中的返回类型、形参类型、数字或常量各有自己的直接依据。Q4 取非常量路径，其常量选支另引原行。设计稿本身实测 P6 为 0/0/0。[正式定义体锚点](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L21-L32) [全件计数规则](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65)

| 窗 | 符号 | 声明 | 未来定义体原窗 | 字节 / TAB / LF | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- |
| Q1 | get_bitmask_order | [L40–41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L40-L41) | [L44–45](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L44-L45) | 93 / 5 / 2 | ba1ec8074eb4 |
| Q2 | get_count_order | [L164–165](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L164-L165) | [L166–169](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L166-L169) | 56 / 7 / 4 | 9f0f0ae81f7b |
| Q3 | get_count_order_long | [L178–179](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L178-L179) | [L180–182](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L180-L182) | 59 / 7 / 3 | e3cf313cb6a7 |
| Q4 | get_order | [L29–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L29-L30) | [L40–43](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L40-L43) | 59 / 9 / 4 | 0509bf698041 |

两张有向图都描述字节题域。每个 P 案分 K、V 两坐标，每个坐标独立从 IN 开始。OUTSIDE 是合同域终点，KEND 和 VEND 是各自有值的 int 终点。KSMALL、KLOG 分别表示常量小值和一般值路径，VDEC、VSHIFT、VFLS 表示非常量路径中的三个动作。图为定义域与普通值选支的表示。真实现场没有纳入这两张图。[定义域及源码路径](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L24-L44) [KLOG 内使用的算式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L149-L155) [VFLS 使用的位置约定](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L229-L238)

| 边 | 起点 → 终点 | 计入条件与边证据 |
| --- | --- | --- |
| E01 | IN → OUTSIDE | 该坐标的 s 在文档零值边界，以题值、单位与接口原行为证。 |
| E02 | IN → KTEST | s 在定义域且模式为 K，以原案、K 假设及外层判断为证。 |
| E03 | IN → VDEC | s 在定义域且模式为 V，以原案、V 假设及源码减一为证。 |
| E04 | KTEST → KSMALL | K 的小值比较为真，取 s、阈值、比较行及 PAGE_SHIFT 定义。 |
| E05 | KTEST → KLOG | K 的小值比较为假，取 s、阈值、ilog2 使用行与宏原行。 |
| E06 | KSMALL → KEND | 小值返回，取 return 原行、返回类型声明与该案返回。 |
| E07 | KLOG → KEND | 一般式返回，取本案减一、ilog2 选择、PAGE_SHIFT、加法与各定义。 |
| E08 | VDEC → VSHIFT | V 的无符号减一完成并进入右移，取原宽度、两行原式与减后值。 |
| E09 | VSHIFT → VFLS | 将移后数送入 fls64，取 PAGE_SHIFT、调用位置、参数及位置约定。 |
| E10 | VFLS → VEND | 用 fls64 关系返回 int，取位置关系、本案实际值及两层返回声明。 |

每图应有 10 个节点、10 条边、7 个不同的有出边节点、9 个不同目标、1 个零入度入口及 3 个零出度终点。分别从 YAML 和 DOT 自己的节点、端点与拓扑重取这些数。每条边在全部 14×2 个案／模式坐标中分别给 0 或 1，实际证据键要能取得该坐标的合同输入、已求值的源码行和必要的定义或类型。分支未到达时也保留坐标和未经过的依据。事实图、DOT 图各自核过端点、证据和全表后再互比。不得使用 Graphviz。[页阶的所有模型支路](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L24-L44) [两图分别从实物取边的前例](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L328-L330)

两图先冻结。证据件头用各自最终 Blob、短 SHA-256、字节、LF 及节点和边的实际物理行登记。分别在每张成品图重取 P01/K、P02/K、P05/K、P05/V 的全部十条边，每图 40 笔。每笔包括本图物理行与行短摘要、案、模式、边号、源与目标、实际 0/1、所用原案和理由。两组样本分别来自各自的成品。对照事实的逐案路径后再互比。主表或索引如报告取样数，直接指向相应证据记录及该图的实际版本。

## 六件交付与待证台账

恢复并取得实际派单后，作者的唯一结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/`。六件均自带主工单、批号、身份与真实实例、客户端型号档位、后台认证、发表人、阶段、固定输入、类型与开放项。每件只登记实际消费的来源，给出本件可解析的路径、固定提交、Blob、短 SHA-256、字节、LF、能取得的原署名或版本标头。来源表可复用，使用处写明本件字段与用途，定位到能直接取出该值的原行或原槽。合同题值、类型声明、函数体、常量定义和用于汇总的成品明细按各自用途登记。[项目出处纪律](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/conventions.md#L35-L53) [逐件来源、物理行与成品次序](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L332-L345) [输入规模、身份与验收口径](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L108-L117)

| 201 文件 | 成品内容与取证要求 |
| --- | --- |
| MANIFEST.md | 最后冻结。登记首次 G00 的真实 ref、commit/tree、两 PR、标记、执行父及目标目录，规约实读、金丝雀、启动原句、P6、其他五件的实际版本和导航。承接 R200-02、R200-03，并直接导航 R200-01、R200-04。索引自己的 P6 从本轮六件和本轮四个原窗重得。 |
| kernel-count-page-orders.md | 两张输入表的实际结果、单位、类型、差异、域外边界、容量上下界与跨界见证。所有汇总直接回到实际事实件和对应物理行。 |
| facts-and-boundaries.yaml | A、B 的独立原案和推导、逐入口返回、K/V 轨迹及分组实数，第一张图和 R200-01。逐路字段说明能与本路保存的实际键一一核对。 |
| kernel-count-page-orders-paths.dot | 可用原文本解析的第二张有向图。每边有自己的节点、端点、条件、实取证据键、全案两模式及其 0/1。 |
| deferred-findings.yaml | 原文档与技术待证逐全 ID 续接，各 ID 的状态、重开条件、原笔行及本次原件。四项文档补正留给独审。新增技术项使用本批冻结的普通值见证，并标明实际行为的证据条件。 |
| evidence.md | 四个本批正式定义体窗与各自声明位置，两张成品图各 40 笔独立取样，R200-04 另列普通历史定位。索引实测 P6 直接指向本件的实际标签、代码段与对应固定源码。 |

200 作者冻结账为 44 项已闭文档、5 项待独审文档、50 项技术待证。五组原记录依次为 40、4、5、49、1 项，合计 99 个不同全 ID。前两组合为当时的 44，第三组的五项由 REVIEW-200 分别签闭。采纳后为 **49 已闭、4 开放、50 技术待证**。201 承接这五项的原签闭及四个新开放全 ID，已有技术 50 项逐条承接各自的状态、原物理行和重开条件，含 MyOS2:200:U200-01 对同版本、同次调用的实际对象、输入和结果的条件。[200 作者时点及待审 ID](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L56-L62) [第一组及后一组表头](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L63-L104) [另四项签闭与五项待独审](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L104-L114) [49 项已有技术待证](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L115-L164) [200 新增项和原重开条件](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L165-L166) [200 独审的五项签闭和四项开放](reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md)

MyOS2:201:U201-01 仅预留给恢复后作者。在完成本题后，记录 needs_evidence，已知部分从本次事实原行各取一个计数见证和一个正字节页阶见证。若取得相应分析权限及可回到同一固定版本、同一调用的既有证据，记录承载该入口的装入对象、编译后实际采用的分支或内联形式、位宽与页粒度、带单位的输入及可观察返回或上游实参，再仅依其覆盖范围复审。对真实指令与零值输入的行为，另需具可关联的实际对象与观测。域外零字节始终保留接口文档边界。若恢复后只新增这一项，预计作者冻结时为 49/4/51。本轮设计冻结的技术待证数为 50。[已知接口与条件路径](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L24-L44) [32 位文本的零值条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L208-L223) [64 位文本的零值条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L239-L249) [实际消费者所需的关联范围](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slab_common.c#L265-L268)

## 五批停点与恢复条件

本席在上海时间 00:05:54 至 00:06:30 只读 GET 四条完整 ref、各自提交与递归树。lead、exec、time、direct master 的非树项分别为 1,989、2,530、1,107、1,256。270 同轮三件、200 六件及设计取材的 14 份固定 time 文件分别比对活动 Contents、固定 Contents、API Blob 和本机 Git 原字节。PR16 为 OPEN/Ready，有 37 条顶评、1 份 review、0 条行评。PR17 为 OPEN/Draft，有 402 条顶评、30 份 review、0 条行评。两 PR 的各类讨论分别取到空页。用 PR17 顶评原文逐字重数，历史 392 个正项各命中一次，504 个负项各为零。此次取样的起止、四树、两 PR 计数和标记核验各有本机实取字段，见合同头的 design_evidence_locators。源分支 time@a039d9803ade 与历史 source-master@e8e60cd19540 两处金丝雀各自精确命中，对方行均零次。direct master@265f8a5a04cd 的两个 Blob 与 time 相同，分支身份以各自完整 ref 和提交树确认。[time 选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32) [time panic](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [历史 master 选项](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32) [历史 master panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) [direct master 选项](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32) [direct master panic](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) [PR16](https://github.com/08822407d/MyOS2/pull/16) [PR17](https://github.com/08822407d/MyOS2/pull/17)

201 在同轮发令上的正项为 TASK_RELEASE 和 FIVE_BATCH_HOLD。200 的 TASK_RELEASE 和 EXEC-60 正式交付已分别存在于各自原评。本轮发令的 15 个提议正项在设计时均为零，48 个负项亦均为零。201 的 EXECUTOR_ASSIGNED、通用 FORMAL_DELIVERY 及未派作者精确标记 MYOS2-LEAD-002-CODEX-EXEC-61 / CORE-KERNEL-COUNT-PAGE-ORDERS-201 / FORMAL_DELIVERY 均作零命中探针。其中带编号标记只用于核零。实际作者须等 Owner 恢复后由 X15 绑定。 [200 发令原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7703889150) [200 作者原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7704644387) [五批回读及停点](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L595-L596) [实际派单与收据](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L604-L607)

X15 是唯一远端发表人。200 的裁定、271 和检查点在原 lead 串行发表，随后实际回读。回读通过才按本窗 5/5 及 X15 累计 10 封账，暂停在 201 作者之前。201 的工作只在 Owner 明确恢复、X15 重新核单写与暂停收据并另行实际派单后开始。新实例亲读现行项目 16 项、工作令 L1–610、MyOS2 采用的 MA 1.1-r10.359 共用全文与接收配套、Mne 指定局部及本席材料，分别在私有账留原字段与实读时间。[本窗计数与停靠规则](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L589-L595) [分席、读账和恢复程序](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L608)

届时作者首次 G00 自己重取 271、同一实际发表提交的 200 采纳和检查点、200 六件、暂停和恢复依据、四个 ref 及提交树、PR16 与 PR17 的正文及各类讨论至空页。核实际标记、执行父 1e3cea1b4afd、2,530 个既有非树对象和结果目录空缺。G01–G03 完成后由 X15 收稿并单写发表。作者本人另取 G04，核活动及固定 Contents、API Blob、旧树、两 PR 及唯一作者回执，再交 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。另席独审重取所有题值、两路结果、两图、四个原窗和四项文档补正，分列技术与正式裁定。完整本地 P9 未运行时，满足其余要求的正式上限为 PASS_PENDING_LOCAL。[各席职责](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L604-L607) [P9 实际验收及适用项](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L76-L95) [发表后的远端核回和有限重试](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L51-L79)

本题适用 P1–P13。按固定成品检查短摘要、快照、来源路径与行界、四个强制引文、实测 P6、两种 master 的金丝雀与启动原句。用支持表格的 CommonMark 解析最终可见导航，核标签、目标、次序与所支持的实际字段。技术取材限固定源码、原字节和自建普通值数据。完整本地 P9、项目程序及脚本、预处理、编译链接、Graphviz、VM、真实 I/O、安全测试与项目运行均为 NOT_RUN。写入范围及权限沿用阶段 2。[快照与定义体](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L32) [实测计数](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) [P9 编号](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L76-L95) [作者启动自检原句](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/conventions.md#L6) [阶段 2 边界](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574)

设计签署人 MYOS2-LEAD-002-CODEX-DESIGN-201，实例 01a27549-0dd4-7031-abd5-219fe6052be1，客户端 gpt-6.2-astra / max。协调与发表归 MYOS2-A-X15，实例 01a26a95-55c4-74d2-9dcc-b5e70c61629d，客户端 gpt-6.3-astra / ultra。后台认证 UNATTESTED。
