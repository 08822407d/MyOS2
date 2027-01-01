---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: successor_execution_contract
evidence_class: 固定源码、发表原字节、原生绑定、具名采纳与普通值题设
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
status: final
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
future_author_assignment: UNASSIGNED
future_independent_reviewer: UNASSIGNED
future_author_G00: NOT_TAKEN
future_result_directory_exists_at_exec_parent: false
next_author_hold: false
window:
- 201
- 202
- 203
- 204
- 205
stop_before_author: 206
handover_if_continuing:
- 220
- 240
- 260
- 280
stop_at_or_earlier_completion: 300
owner_direct_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
new_topic_execution_by_designer: NOT_RUN
prior_ledger_columns:
- closed_documents
- open_documents
- technical_deferred
source_range_digest_method: 含行尾的文件原始字节，行号从一开始，首尾均含，SHA-256 短 12
followup_id: CORE-KERNEL-CPU-CAPABILITY-WORDS-204
batch: 204
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-204
designer_task_id: 01a2785b-b885-7d12-bc4f-e52cfbd41e53
source_pin_short12: a039d9803ade
lead_design_base_short12: 76ec37945991
exec_parent_short12: a057d8d960e4
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
current_stage: 203 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
design_freeze_window: 2/5
after_actual_203_and_274_G04: 3/5
historic_counts:
  C12: 9
  C13: 1
  X14: 22
  X15: 10
  X16_at_freeze: 2
  X16_after_actual_G04: 3
prior_reviewed_exec: a057d8d960e4
prior_technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
prior_formal_acceptance: RETURN_DOCUMENTATION
prior_author_P6: 5/5/0
prior_independent_P6: 5/5/0
prior_review_sha256_short12: faa0515f82b9
prior_design_and_release:
  number: 273
  lead: 76ec37945991
  SHA256_short12: 00544aeb257a
prior_author_freeze:
- 58
- 3
- 53
prior_adopted:
- 61
- 5
- 53
successor_author_freeze_required_with_one_new_technical_item:
- 61
- 5
- 54
designer_P6: 0/0/0
inputs_read:
- 工作令、Owner 原生恢复决定及绑定、201–205 窗口规则与本人派单
- guidance 0–27 的正式采用范围和亲读原件，含十六项 MyOS2 规范、采用的 MA 1.1-r10.359 共用全文及配套、Mne 局部
- 固定 273、202 采纳/检查点、203 六件、首次 G00、同一作者 G04、停笔、203 独审与 X16 采纳
- 固定 time、历史 master、direct master 对象与已保存 PR 回包，版本表及本文各具体范围
open_questions:
- CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01
- CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02
- CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03
- CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04
- CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05
- 53 项历史技术待证按各自权限与同实例证据保留，第 204 批合记一个能力字复探技术缺口
design_reading:
  entries: 28
  confirmed_native_groups: 13
  source_order_rows: 1–610
  first_native_return: '2026-12-15T06:20:39.456Z'
  last_native_return: '2026-12-15T06:21:18.106Z'
  last_confirmation: '2026-12-15T14:21:21+08:00'
  missing: []
  ledger_SHA256_short12: fc8929ca4889
prior_author:
  canonical: MYOS2-LEAD-002-CODEX-EXEC-63
  task_id: 01a27832-a013-7821-8521-1052a089b469
  client: gpt-6.2-sol / max
  backend: UNATTESTED
prior_independent_review:
  canonical: MYOS2-LEAD-002-CODEX-REVIEW-203
  task_id: 01a27848-459e-7531-8729-f056a4824803
  client: gpt-6.2-astra / max
  backend: UNATTESTED
prior_designer:
  canonical: MYOS2-LEAD-002-CODEX-DESIGN-203
  task_id: 01a27820-a93e-76a3-b1ef-1157e4cd225e
  client: gpt-6.2-astra / max
  backend: UNATTESTED
fixed_source_versions:
  CM: {"path":"mykernel/arch/x86_64/kernel/cpu/common.c","commit_short12":"a039d9803ade","blob_short12":"cae051b123c8","sha256_short12":"e046f52916ef","bytes":18263,"LF":717,"header_lines":"1-5","header_sha256_short12":"c22077e53bc2","header_evidence":[{"line":1,"literal":"// source: linux-6.4.9","line_sha256":"1700d157d508"},{"line":3,"literal":"// SPDX-License-Identifier: GPL-2.0-only","line_sha256":"fe10babeac78"}]}
  ST: {"path":"mykernel/arch/x86_64/processor/processor_types_arch.h","commit_short12":"a039d9803ade","blob_short12":"2599fcb46e53","sha256_short12":"86ceb97370e0","bytes":5911,"LF":221,"header_lines":"1-5","header_sha256_short12":"d830db3d8fdd","header_evidence":[{"line":1,"literal":"/* SPDX-License-Identifier: GPL-2.0 */","line_sha256":"8e13fa8ac739"}]}
  AL: {"path":"mykernel/arch/x86_64/processor/processor_type_declaration_arch.h","commit_short12":"a039d9803ade","blob_short12":"67669f868387","sha256_short12":"3a00cb155d24","bytes":487,"LF":16,"header_lines":"1-7","header_sha256_short12":"10163e426570","header_evidence":[{"line":5,"literal":"/* processor */","line_sha256":"1debd3ecf30c"},{"line":6,"literal":"struct cpuinfo_x86;","line_sha256":"edc8f6ddc8b7"},{"line":7,"literal":"typedef struct cpuinfo_x86 cpuinfo_x86_s;","line_sha256":"e2c4bfaa396c"}]}
  WR: {"path":"mykernel/arch/x86_64/processor/processor_arch.h","commit_short12":"a039d9803ade","blob_short12":"8bd348b75ba8","sha256_short12":"b12d01c02c01","bytes":6112,"LF":280,"header_lines":"1-5","header_sha256_short12":"4aa176dba60c","header_evidence":[{"line":1,"literal":"/* SPDX-License-Identifier: GPL-2.0 */","line_sha256":"8e13fa8ac739"}]}
  DB: {"path":"mykernel/include/linux/compiler/myos_debug_option.h","commit_short12":"a039d9803ade","blob_short12":"bae21b81b371","sha256_short12":"e2ec4a998830","bytes":359,"LF":18,"header_lines":"1-4","header_sha256_short12":"044de2bb9704","header_evidence":[{"line":1,"literal":"#ifndef MYOS_OPTIMIZE_OPTION_H","line_sha256":"bbcbe6eb18ca"},{"line":2,"literal":"#define MYOS_OPTIMIZE_OPTION_H","line_sha256":"b63a2e2cdaa0"}]}
  SU: {"path":"mykernel/arch/x86_64/kernel/setup.c","commit_short12":"a039d9803ade","blob_short12":"6eccf6602440","sha256_short12":"df6865605360","bytes":6985,"LF":255,"header_lines":"1-9","header_sha256_short12":"c0b1d9938560","header_evidence":[{"line":1,"literal":"// source: linux-6.4.9","line_sha256":"1700d157d508"},{"line":3,"literal":"// SPDX-License-Identifier: GPL-2.0-only","line_sha256":"fe10babeac78"},{"line":5,"literal":"*  Copyright (C) 1995  Linus Torvalds","line_sha256":"e87fe904edcb"}]}
  MM: {"path":"mykernel/arch/x86_64/mm/page/mmzone_const_arch.h","commit_short12":"a039d9803ade","blob_short12":"028b218e31cf","sha256_short12":"f8e1063aad62","bytes":5531,"LF":141,"header_lines":"1-3","header_sha256_short12":"4c6a2ca82eec","header_evidence":[{"line":1,"literal":"/* SPDX-License-Identifier: GPL-2.0 */","line_sha256":"8e13fa8ac739"}]}
  UI: {"path":"mykernel/include/uapi/asm-generic/int-ll64.h","commit_short12":"a039d9803ade","blob_short12":"14802a5ae5f4","sha256_short12":"99eec9bd74a3","bytes":874,"LF":38,"header_lines":"1-7","header_sha256_short12":"b798fe2c8d35","header_evidence":[{"line":1,"literal":"/* SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note */","line_sha256":"ad895ff1c1da"}]}
  KI: {"path":"mykernel/include/linux/kernel/asm-generic/int-ll64.h","commit_short12":"a039d9803ade","blob_short12":"101d49bbd30f","sha256_short12":"e169e4f1c4f8","bytes":906,"LF":41,"header_lines":"1-7","header_sha256_short12":"0b922ae6b9b5","header_evidence":[{"line":1,"literal":"/* SPDX-License-Identifier: GPL-2.0 */","line_sha256":"8e13fa8ac739"}]}
  TY: {"path":"mykernel/include/linux/kernel/types.h","commit_short12":"a039d9803ade","blob_short12":"ef531baa8317","sha256_short12":"455ddf978d1c","bytes":6524,"LF":240,"header_lines":"1-6","header_sha256_short12":"4e9f0d27aee1","header_evidence":[{"line":1,"literal":"/* SPDX-License-Identifier: GPL-2.0 */","line_sha256":"8e13fa8ac739"}]}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","commit_short12":"76ec37945991","blob_short12":"ddc6117ded77","sha256_short12":"199d80aca4e3","bytes":90690,"LF":610,"header_lines":"1-10","header_sha256_short12":"56f6f9659e86","credit_evidence":[{"line":6,"literal":"produced_by: \"newest gpt6\"","line_sha256":"78b4d4230fca"},{"line":7,"literal":"model_per_owner: gpt6","line_sha256":"4789febbd251"}]}
  SIZE: {"path":"agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","commit_short12":"76ec37945991","blob_short12":"3b92828411e5","sha256_short12":"4170527390d2","bytes":6476,"LF":68,"header_lines":"1-10","header_sha256_short12":"cc98591e4843","credit_evidence":[{"line":6,"literal":"produced_by: ChatGPT主线","line_sha256":"f1c7432fbf53"},{"line":7,"literal":"model_per_owner: gpt pro（Owner本轮确认）","line_sha256":"e5c82d9eb49d"}]}
  RETRY: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","commit_short12":"76ec37945991","blob_short12":"2dd70d822b3b","sha256_short12":"a60f26834a71","bytes":6281,"LF":79,"header_lines":"1-10","header_sha256_short12":"5075e43cd7ea","credit_evidence":[{"line":8,"literal":"produced_by: unknown","line_sha256":"8d3eb5a97b95"},{"line":10,"literal":"model_per_owner: gpt pro（沿用Owner最近报告）","line_sha256":"fa64d335cb8d"}]}
  CV: {"path":"agent-workspace/conventions.md","commit_short12":"76ec37945991","blob_short12":"ca21465d1319","sha256_short12":"78cf52c177ed","bytes":6041,"LF":63,"header_lines":"1-6","header_sha256_short12":"d2685970bf04","credit_evidence":[{"line":17,"literal":"produced_by: <模型/产品名>（如 ChatGPT Pro / GPT-5.x）","line_sha256":"d2c34e3237ac"}]}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","commit_short12":"76ec37945991","blob_short12":"ebb0e304cf48","sha256_short12":"3a38f239f4a8","bytes":10239,"LF":117,"header_lines":"1-8","header_sha256_short12":"797a0a5628c8"}
  C272: {"path":"agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md","commit_short12":"17cb6029fc54","blob_short12":"90c3b791efa6","sha256_short12":"089fa926b3fd","bytes":71905,"LF":370,"header_lines":"7-16","header_sha256_short12":"d13bcf30b7eb","credit_evidence":[{"line":7,"literal":"authored_by: MYOS2-LEAD-002-CODEX-DESIGN-202","line_sha256":"dcbb3db031c4"},{"line":8,"literal":"designer_task_id: 01a277e0-584a-7f72-bda9-ff6615dd1dd2","line_sha256":"437e2f09ee8e"},{"line":9,"literal":"produced_by: gpt-6.2-astra","line_sha256":"287eb0ea3a21"},{"line":12,"literal":"model_per_owner: gpt-6.2-astra / max","line_sha256":"0e51a4b06738"},{"line":14,"literal":"publication_assignment: MYOS2-A-X16","line_sha256":"b69428db99ab"}]}
  F202: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml","commit_short12":"477102a8ac40","blob_short12":"d26b9988c046","sha256_short12":"2967337d9b9a","bytes":356158,"LF":164,"header_lines":"7-16","header_sha256_short12":"016dca5a469e","credit_evidence":[{"line":7,"literal":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-62\"","line_sha256":"1ffbc74ef120"},{"line":9,"literal":"produced_by: \"gpt-6.2-sol\"","line_sha256":"c13cde7ce7a2"},{"line":12,"literal":"model_per_owner: \"gpt-6.2-sol / max\"","line_sha256":"51d0b0358b29"},{"line":14,"literal":"publication_assignment: \"MYOS2-A-X16\"","line_sha256":"76aadc91c187"}]}
  G202: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot","commit_short12":"477102a8ac40","blob_short12":"8f8dbeb701bb","sha256_short12":"18048cde89f2","bytes":45972,"LF":59,"header_lines":"8-17","header_sha256_short12":"300b8bfeef7c","credit_evidence":[{"line":7,"literal":"// authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-62\"","line_sha256":"5ad977b4bbc6"},{"line":9,"literal":"// produced_by: \"gpt-6.2-sol\"","line_sha256":"bfd401fbeef7"},{"line":12,"literal":"// model_per_owner: \"gpt-6.2-sol / max\"","line_sha256":"04472d04fe14"},{"line":14,"literal":"// publication_assignment: \"MYOS2-A-X16\"","line_sha256":"63c00975b825"}]}
  OPTT: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"a039d9803ade","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"header_lines":"1-3","header_sha256_short12":"5430ef700f75","header_evidence":[{"line":16,"literal":"if (${CMAKE_BUILD_TYPE} STREQUAL \"Debug\")","line_sha256":"d2c9ccf7b1c1"},{"line":17,"literal":"set(RELEASE_FLAG \"-DDEBUG\")","line_sha256":"a9e43b31ee18"}]}
  PANT: {"path":"mykernel/debug/panic.c","commit_short12":"a039d9803ade","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"header_lines":"1-5","header_sha256_short12":"80650482d8e5","header_evidence":[{"line":1,"literal":"// SPDX-License-Identifier: GPL-2.0-only","line_sha256":"fe10babeac78"},{"line":5,"literal":"*  Copyright (C) 1991, 1992  Linus Torvalds","line_sha256":"e034d9b92725"}]}
  OPTH: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"e8e60cd19540","blob_short12":"69f129d529fe","sha256_short12":"fb42dce04a4a","bytes":2546,"LF":78,"header_lines":"1-3","header_sha256_short12":"5430ef700f75","header_evidence":[{"line":16,"literal":"if (${CMAKE_BUILD_TYPE} STREQUAL \"Debug\")","line_sha256":"d2c9ccf7b1c1"},{"line":17,"literal":"set(RELEASE_FLAG \"-DDEBUG\")","line_sha256":"a9e43b31ee18"}]}
  PANH: {"path":"mykernel/debug/panic.c","commit_short12":"e8e60cd19540","blob_short12":"a66882bf491d","sha256_short12":"45f2862ffa29","bytes":6476,"LF":213,"header_lines":"1-5","header_sha256_short12":"80650482d8e5","header_evidence":[{"line":1,"literal":"// SPDX-License-Identifier: GPL-2.0-only","line_sha256":"fe10babeac78"},{"line":5,"literal":"*  Copyright (C) 1991, 1992  Linus Torvalds","line_sha256":"e034d9b92725"}]}
  OPTM: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"265f8a5a04cd","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"header_lines":"1-3","header_sha256_short12":"5430ef700f75","header_evidence":[{"line":16,"literal":"if (${CMAKE_BUILD_TYPE} STREQUAL \"Debug\")","line_sha256":"d2c9ccf7b1c1"},{"line":17,"literal":"set(RELEASE_FLAG \"-DDEBUG\")","line_sha256":"a9e43b31ee18"}]}
  PANM: {"path":"mykernel/debug/panic.c","commit_short12":"265f8a5a04cd","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"header_lines":"1-5","header_sha256_short12":"80650482d8e5","header_evidence":[{"line":1,"literal":"// SPDX-License-Identifier: GPL-2.0-only","line_sha256":"fe10babeac78"},{"line":5,"literal":"*  Copyright (C) 1991, 1992  Linus Torvalds","line_sha256":"e034d9b92725"}]}
  WRIM: {"path":"mykernel/arch/x86_64/processor/processor_arch.c","commit_short12":"a039d9803ade","blob_short12":"f3ac0be3a76d","sha256_short12":"c5f51fcb1958","bytes":61,"LF":1,"header_lines":"1-2","header_sha256_short12":"c5f51fcb1958","header_evidence":[{"line":1,"literal":"#define ARCH_PROCESSOR_DEFINATION","line_sha256":"e6b179b473f8"},{"line":2,"literal":"#include \"processor_arch.h\"","line_sha256":"763b52440fd2"}]}
  FEAT: {"path":"mykernel/arch/x86_64/include/asm/cpufeatures.h","commit_short12":"a039d9803ade","blob_short12":"914664240c15","sha256_short12":"77169b8cc87f","bytes":49741,"LF":911,"header_lines":"1-5","header_sha256_short12":"d9a6965520e6","header_evidence":[{"line":1,"literal":"// source: linux-6.4.9","line_sha256":"1700d157d508"},{"line":3,"literal":"/* SPDX-License-Identifier: GPL-2.0 */","line_sha256":"8e13fa8ac739"}]}
  C273: {"path":"agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md","commit_short12":"76ec37945991","blob_short12":"afde10f78606","sha256_short12":"00544aeb257a","bytes":64139,"LF":287,"header_lines":"7-16","header_sha256_short12":"445bc9969842","credit_evidence":[{"line":8,"literal":"authored_by: MYOS2-LEAD-002-CODEX-DESIGN-203","line_sha256":"1986a726d421"},{"line":9,"literal":"designer_task_id: 01a27820-a93e-76a3-b1ef-1157e4cd225e","line_sha256":"f9eb5b37d49c"},{"line":10,"literal":"produced_by: gpt-6.2-astra","line_sha256":"287eb0ea3a21"},{"line":13,"literal":"model_per_owner: gpt-6.2-astra / max","line_sha256":"0e51a4b06738"},{"line":15,"literal":"publication_assignment: MYOS2-A-X16","line_sha256":"b69428db99ab"}]}
  A202: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md","commit_short12":"76ec37945991","blob_short12":"ef0476943f59","sha256_short12":"e629b6ee3c5d","bytes":41035,"LF":285,"header_lines":"3-13","header_sha256_short12":"dc8ce38c77e6","credit_evidence":[{"line":5,"literal":"produced_by: MYOS2-A-X16","line_sha256":"905b96c554bd"},{"line":8,"literal":"publication_assignment: MYOS2-A-X16（流程核验、采纳和发表）","line_sha256":"bbe386fff7bc"},{"line":9,"literal":"model_per_owner: gpt-6.3-astra / ultra","line_sha256":"ee839dbe0685"}]}
  K202: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-cpu-identity-fields202-reviewed-cpu-cache-geometry203.md","commit_short12":"76ec37945991","blob_short12":"88cb63b39252","sha256_short12":"c6bebeb306b0","bytes":10214,"LF":173,"header_lines":"3-13","header_sha256_short12":"2dd7a46b1006","credit_evidence":[{"line":5,"literal":"produced_by: MYOS2-A-X16","line_sha256":"905b96c554bd"},{"line":8,"literal":"publication_assignment: MYOS2-A-X16（流程核验、采纳和发表）","line_sha256":"bbe386fff7bc"},{"line":9,"literal":"model_per_owner: gpt-6.3-astra / ultra","line_sha256":"ee839dbe0685"}]}
  I203: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md","commit_short12":"a057d8d960e4","blob_short12":"19c49507fb78","sha256_short12":"4ab8015db831","bytes":47766,"LF":76,"header_lines":"7-16","header_sha256_short12":"a17199265d56","credit_evidence":[{"line":8,"literal":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-63\"","line_sha256":"2905fefe75e3"},{"line":10,"literal":"produced_by: \"gpt-6.2-sol\"","line_sha256":"c13cde7ce7a2"},{"line":13,"literal":"model_per_owner: \"gpt-6.2-sol / max\"","line_sha256":"51d0b0358b29"},{"line":15,"literal":"publication_assignment: \"MYOS2-A-X16\"","line_sha256":"76aadc91c187"}]}
  M203: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md","commit_short12":"a057d8d960e4","blob_short12":"a710613c4a7a","sha256_short12":"d19b222fa104","bytes":27514,"LF":74,"header_lines":"7-16","header_sha256_short12":"a17199265d56","credit_evidence":[{"line":8,"literal":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-63\"","line_sha256":"2905fefe75e3"},{"line":10,"literal":"produced_by: \"gpt-6.2-sol\"","line_sha256":"c13cde7ce7a2"},{"line":13,"literal":"model_per_owner: \"gpt-6.2-sol / max\"","line_sha256":"51d0b0358b29"},{"line":15,"literal":"publication_assignment: \"MYOS2-A-X16\"","line_sha256":"76aadc91c187"}]}
  F203: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml","commit_short12":"a057d8d960e4","blob_short12":"6ce84bd808ee","sha256_short12":"d4e36ac3da88","bytes":308638,"LF":214,"header_lines":"7-16","header_sha256_short12":"c12f27a2f424","credit_evidence":[{"line":7,"literal":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-63\"","line_sha256":"2905fefe75e3"},{"line":9,"literal":"produced_by: \"gpt-6.2-sol\"","line_sha256":"c13cde7ce7a2"},{"line":12,"literal":"model_per_owner: \"gpt-6.2-sol / max\"","line_sha256":"51d0b0358b29"},{"line":14,"literal":"publication_assignment: \"MYOS2-A-X16\"","line_sha256":"76aadc91c187"}]}
  G203: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry-paths.dot","commit_short12":"a057d8d960e4","blob_short12":"44d1e834bbba","sha256_short12":"8fdd8e8b5d7f","bytes":211783,"LF":166,"header_lines":"8-17","header_sha256_short12":"8dec3f0438c1","credit_evidence":[{"line":8,"literal":"// authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-63\"","line_sha256":"2aa33af5aa10"},{"line":10,"literal":"// produced_by: \"gpt-6.2-sol\"","line_sha256":"bfd401fbeef7"},{"line":13,"literal":"// model_per_owner: \"gpt-6.2-sol / max\"","line_sha256":"04472d04fe14"},{"line":15,"literal":"// publication_assignment: \"MYOS2-A-X16\"","line_sha256":"63c00975b825"}]}
  D203: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","commit_short12":"a057d8d960e4","blob_short12":"c5be26050255","sha256_short12":"24636fd04f4a","bytes":124323,"LF":152,"header_lines":"7-16","header_sha256_short12":"c12f27a2f424","credit_evidence":[{"line":7,"literal":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-63\"","line_sha256":"2905fefe75e3"},{"line":9,"literal":"produced_by: \"gpt-6.2-sol\"","line_sha256":"c13cde7ce7a2"},{"line":12,"literal":"model_per_owner: \"gpt-6.2-sol / max\"","line_sha256":"51d0b0358b29"},{"line":14,"literal":"publication_assignment: \"MYOS2-A-X16\"","line_sha256":"76aadc91c187"}]}
  E203: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md","commit_short12":"a057d8d960e4","blob_short12":"b155cc3742ed","sha256_short12":"2d6e37fa7d8d","bytes":218569,"LF":329,"header_lines":"7-16","header_sha256_short12":"a17199265d56","credit_evidence":[{"line":8,"literal":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-63\"","line_sha256":"2905fefe75e3"},{"line":10,"literal":"produced_by: \"gpt-6.2-sol\"","line_sha256":"c13cde7ce7a2"},{"line":13,"literal":"model_per_owner: \"gpt-6.2-sol / max\"","line_sha256":"51d0b0358b29"},{"line":15,"literal":"publication_assignment: \"MYOS2-A-X16\"","line_sha256":"76aadc91c187"}]}
saved_evidence_versions:
  G00: {"location":"round-203/author-g00/verified.json","kind":"首次 G00 保存原字节","sha256_short12":"09860234b350","bytes":3951,"LF":198}
  OLDC: {"location":"round-203/author-g00/comment-7723966447.json","kind":"首次 G00 保存原字节","sha256_short12":"a2487fc0e02e","bytes":2819,"LF":47}
  RELC: {"location":"round-203/author-g00/comment-7724767467.json","kind":"首次 G00 保存原字节","sha256_short12":"59c8b77238cb","bytes":4412,"LF":47}
  NAVC: {"location":"round-203/author-g00/comment-7724770169.json","kind":"首次 G00 保存原字节","sha256_short12":"f94c42758651","bytes":2222,"LF":47}
  RL: {"location":"round-203/author-g00/lead-ref.json","kind":"首次 G00 保存原字节","sha256_short12":"cf30d71bf432","bytes":428,"LF":10}
  RE: {"location":"round-203/author-g00/exec-ref.json","kind":"首次 G00 保存原字节","sha256_short12":"552b549b8d0d","bytes":450,"LF":10}
  RT: {"location":"round-203/author-g00/time-ref.json","kind":"首次 G00 保存原字节","sha256_short12":"18e9ad6929e5","bytes":376,"LF":10}
  RM: {"location":"round-203/author-g00/master-ref.json","kind":"首次 G00 保存原字节","sha256_short12":"c8158acf22f3","bytes":380,"LF":10}
  PR16: {"location":"round-203/author-g00/pr-16/pull.json","kind":"首次 G00 保存原字节","sha256_short12":"5644dd515a02","bytes":104265,"LF":363}
  PR17: {"location":"round-203/author-g00/pr-17/pull.json","kind":"首次 G00 保存原字节","sha256_short12":"6c55263a5754","bytes":104316,"LF":363}
  MARK: {"location":"round-203/author-g00/marker-ledger.json","kind":"首次 G00 保存原字节","sha256_short12":"9ceb247a1e4b","bytes":95593,"LF":1057}
  G00X: {"location":"work-203/author/g00-supplement.json","kind":"EXEC-63 绑定的首次 G00 补据","sha256_short12":"4bdf409e2e46","bytes":4889,"LF":215}
  A203I: {"location":"round-203/reviewer-notes/original.md","kind":"REVIEW-203 原生签署；X16 采纳","sha256_short12":"faa0515f82b9","bytes":40408,"LF":179}
  ADOPT: {"location":"round-203/state.json","kind":"设计时点 X16 采纳","sha256_short12":"6ded685535f1","bytes":16356,"LF":336}
  STOP203: {"location":"work-203/author/author-stop.json","kind":"EXEC-63 本人停笔及实际 G04","sha256_short12":"0255b48cedc9","bytes":3205,"LF":125}
  G04OBJ: {"location":"round-203/after-exec/objects/verified.json","kind":"203 执行发表对象回读","sha256_short12":"3da3bf835fac","bytes":1824,"LF":54}
  G04PR: {"location":"round-203/after-exec/verified.json","kind":"203 执行发表 PR 与标记回读","sha256_short12":"09218f7f4539","bytes":3678,"LF":193}
  OWN: {"location":"owner-resume.bound.json","kind":"Owner 在 X16 的直接恢复决定和原生轮","sha256_short12":"f04cdec1fba7","bytes":1723,"LF":39}
fixed_source_ranges:
  WO: {"574":"c21fbfce9a6a","589-596":"2d91e5c38112","603-610":"c96a36548cfc"}
  OWN: {"2-10":"912a734eff70"}
  STOP203: {"2-14":"d981896b15d2"}
  G04OBJ: {"4-12":"7e2e958e7a36"}
  ADOPT: {"305-335":"6c6fd9cd70e4"}
  C273: {"7-16":"445bc9969842","193-200":"0ecd9dbc6537","206-219":"31a36cdb550a","213":"e303e0b09c91","217":"ab6cf1069899"}
  A202: {"81-89":"2e2b4a2bd6c2","264-266":"6c50fc58a9da","256-260":"645b8c618fec"}
  K202: {"3-13":"2dd7a46b1006"}
  A203I: {"7-21":"ba5242a1b8f7","28-40":"26c6b928418a","179":"a1b9cfeac7a4","171":"b33eaca2c8a9","172":"cb4debd6c601","173":"af2795739b19","174":"67becfce931b","175":"a67025239f9b","165-167":"1e0ada65f2b0","177":"2518d5cf44c0","171-175":"012f241d0757"}
  I203: {"7-16":"a17199265d56","33":"4f6a8d58eb1b","38":"badd667a1bf7","40":"c6eba98369f6","42":"55951f72fd8f"}
  C272: {"292-306":"79535eea6937"}
  SIZE: {"24-48":"c3caff42316e"}
  AL: {"5-7":"14358d770430"}
  ST: {"20":"f9cb77ffdc65","35-51":"601fa170c580","62":"662fea992470","89-98":"f0f8cc69cd5c"}
  TY: {"101-105":"df17fd089fb5"}
  KI: {"11-19":"b8667f06f3bf"}
  UI: {"20-27":"54017a85a9cc"}
  FEAT: {"1-5":"d9a6965520e6","7-36":"557632746b38","375-376":"4eee814ae0bb","1":"1700d157d508","3":"8e13fa8ac739","7-22":"619c7244e112"}
  CM: {"123-125":"a7af23600afe","189-199":"9379b063146f","201-216":"b67f5a2dc5e5","219-224":"f0018fd59e91","226-237":"e310310be33f","239-250":"55fbfdcfae33","252-266":"0c5179deded1","181-187":"517da211638c","154-179":"53e5ea641c0c","309-321":"c38c369e2c8b","363-377":"84ca181f84a5","384-406":"e283e4b6ea6c","408-412":"a01fa089b674","467-487":"1120c179ffab","499-506":"62e5e0408fc6","181-199":"77b856376ba6","205-224":"e863c077daf9","227-256":"629150b7890d","266":"0d95105af11a","401-406":"23c5639aaf83","227-237":"a308c63632c4","189-224":"49171b61a340","227-250":"12c401539e47","313-321":"277ca55c1737","247-249":"9b296c6b3633","273-281":"7d5595a5d1f5","227-228":"df4cb60c265a","273-280":"bcb4ebe2aca9","212-215":"5f0d7e0a2fc2","227-231":"efcb8b2228fb","240-244":"1989a0c29f3c","183-185":"89fb23f39a1e"}
  WR: {"13-18":"4e977fb7043a","32-49":"cbb781dc4591","64-68":"a1c26ee49a1e","100-111":"b7032841f0b5","166-185":"13cf5c8f124f","190-196":"bd648ad81684","214-220":"3a667b71e2a2","278":"0ccad5aa2044","42-43":"5f50fd7fa0ae","171-173":"54a57aa7aeac","182-184":"4ff376c95762"}
  WRIM: {"1-2":"c5f51fcb1958"}
  DB: {"6-16":"517fd4c67f91"}
  OPTT: {"16-23":"04510170d75f","32-33":"c60bae5a9958","40-41":"9133dc133a4b"}
  F203: {"74-75":"67bce8fd4d23","82-83":"1d8816bef428","70-83":"70229d8db812","37-83":"352b32a72384","85-105":"b639ada36446","107-214":"cccf4b20080e","58-59":"9fefd5bc8c30","29":"71b2a30732ea"}
  M203: {"61-64":"4ca09492cf4c","31":"c976ebcd37e2","40":"49bc231080cf","74":"ef50dc020f24","44-51":"95300bcbd971","30":"44457cddbd7e"}
  MM: {"135-139":"02034faa3d97"}
  SU: {"169-175":"1313d3bf862a"}
  G00: {"2-9":"01e2f5777ef5","177-178":"abb4714c4ce9"}
  G00X: {"2-10":"3dcbe5f24d7a","22-32":"d18acb5ada29","33-43":"608452890958","44-54":"f5d66fb39804","55-66":"2cabd24b5b95","70-87":"2b05d19b9b1a","132-153":"1ee478621b89","198":"af1b50ca5862","200-205":"764a3c578479","207-209":"b657a6e73f75","211-212":"80b330c7d3c0"}
  OLDC: {"3":"46cde2aebecf","5":"3bb7c44bc8b2","8":"a48bdadb1818","31":"72f82156db73"}
  RELC: {"3":"5e84d88e3d32","5":"888369c07a60","8":"a48bdadb1818","31":"bac5562f5e2b"}
  NAVC: {"3":"801c28de6260","5":"a751da517a52","8":"a48bdadb1818","31":"552a3183b961"}
  RL: {"2":"048c35f40609","6-7":"f7dbdac5e3f7"}
  RE: {"2":"67d153f01cd9","6-7":"669fbd2e3398"}
  RT: {"2":"d4b58d35b2e8","6-7":"c7b46f31f8fb"}
  RM: {"2":"f92b4a4b4235","6-7":"ce5acd88af38"}
  PR16: {"3":"3351c3755941","5":"aac0831bf86c","14-15":"c5b6615194e3","19":"a48bdadb1818","39":"d791174e18aa","54":"b6dca34d3eb5","164":"cbf0679b7f72","189":"13ceca8ae196","299":"400bb94f5f94","350-351":"9329997e6822"}
  PR17: {"3":"2a030cc21cbb","5":"dd5038d9c20c","14-15":"aa706d73a34f","19":"a48bdadb1818","39":"15d663cea407","54":"0258005b1b65","164":"b747f0e6d27c","189":"13ceca8ae196","299":"400bb94f5f94","350-351":"90e7d7bf25fd"}
  MARK: {"3-438":"ae448b1036f1","441-1055":"57d6d57fd47c"}
  E203: {"320-327":"4c98bd02c623","123-162":"a7f30cd1aa26","168-207":"109726c38cb4","213-260":"7277260539ad","266-313":"8df552ca8845","30":"d808066c90d3"}
  G203: {"147-166":"f96526412179","38-145":"4868e945ce71"}
  F202: {"151-162":"c069e2b5e2c5"}
  G202: {"47-58":"e26b5a06629c"}
  D203: {"32":"332897f2c014","95-97":"0463318dc635","29-30":"d00af6f4805b","152":"e3c29607255d","36-93":"8e852375a09d","99-150":"fd8a72186f2e","150":"bc5a79166b34"}
  PRO: {"15-53":"89ab23da6fcb","55-95":"d45e1b21cefa","100-117":"b192a50b93e4","15-32":"320c776031ba","34-53":"4bd9afd39d46"}
  CV: {"6":"35a326e1d050"}
  PANT: {"79":"fbc05cdd7f27"}
  OPTH: {"32-33":"d5dca5e31582","39-40":"10a28a02b5b8"}
  PANH: {"79":"274d8814828a"}
  OPTM: {"32-33":"c60bae5a9958","40-41":"9133dc133a4b"}
  PANM: {"79":"fbc05cdd7f27"}
  RETRY: {"40-59":"eb3063c97a79","74":"5b7332ae86e9"}
---

# 274 号合同 · x86 CPU 能力字的采集、强制掩码与复探

## 派发边界与上轮原件

本合同承接 MYOS2-LEAD-002 整线和 MYOS2-LEAD-002-CORE-CHECK-01 执行工单。第 204 批 follow-up 为 CORE-KERNEL-CPU-CAPABILITY-WORDS-204。正式执行源是 MyOS2 工作令及 Owner 在 X16 的现行决定。Owner 原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 恢复 201–205 五批。MyOS2 采用 MA 1.1-r10.359，实读其中共用全文、接收配套及指定的 Mne 局部。第 31 条分设作者、独审、后继设计者，X16 协调、采纳、串行发表。第 205 批裁定与 276 号合同实际 G04 后停在 206 派作者前。若分析继续，220、240、260、280 各轮收尾、发表回读后交接。到 300 或此前全部完成即报告、停办并等新决定。 [WO L574](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574) OWN L2–10（912a734eff70） [WO L589–596](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L589-L596) [WO L603–610](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610)

第 203 批执行提交 a057d8d960e4，父 477102a8ac40，仅增加六件。EXEC-63 实交 938,593 字节，在 13:57:55（上海）亲取 G04，READY_FOR_MAINLINE_REVIEW / STOP_WRITING。REVIEW-203 的具名原件 40,408 字节、179 LF，SHA-256 短值 faa0515f82b9。X16 已采纳技术裁定 PASS_BOUNDED_SOURCE_MODEL、正式裁定 RETURN_DOCUMENTATION。G01–G08 共 40 个助手末字段，P01–P04 共 20 个截点字段和 4 个扩展级别。每张新图 80 格，48 正、32 零、48 次。作者与独审 P6 各 5/5/0。本轮设计封稿时窗进度 2/5、X16 设计 2。203 裁定与 274 三件实际发表且 G04 通过后才计 3/5、X16 设计 3。历史 C12=9、C13=1、X14=22、X15=10。204 尚未派作者、独审，首次 G00 为 NOT_TAKEN，无 HOLD。 [203 执行原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7725202334) STOP203 L2–14（d981896b15d2） G04OBJ L4–12（7e2e958e7a36） ADOPT L305–335（6c6fd9cd70e4） [C273 L7–16](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L7-L16) [A202 L81–89](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md#L81-L89) [K202 L3–13](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-cpu-identity-fields202-reviewed-cpu-cache-geometry203.md#L3-L13)

204 作者与独审须从各自实收的**实际发表提交**重新取本合同、[203 采纳件](reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md) 和 [同轮检查点](checkpoints/2026-12-15-cpu-cache-geometry203-reviewed-cpu-capability-words204.md)。以具名独审全文字节在外层唯一匹配，验摘要，实记外层采纳和内层起始行。以下“独审 L”指内嵌原件相对物理行，落笔时换算实际提交绝对行。原署见独审 L7–21、179，裁定见 L28–40、165–175、177。 A203I L7–21（ba5242a1b8f7） A203I L28–40（26c6b928418a） A203I L179（a1b9cfeac7a4） 273 由 DESIGN-203 原署，203 六件由 EXEC-63 原署，技术独审由 REVIEW-203 原署，X16 代发表。此前 202 三项在 203 独审 L165、166、167 分别签闭，各保留原全 ID、判闭依据和重开条件。 [C273 L7–16](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L7-L16) [I203 L7–16](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md#L7-L16) [A202 L264–266](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md#L264-L266) [202/273 发令原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7724767467) [202/273 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7724770169)

## 题目范围与固定源

固定 time@a039d9803ade。在设计基线 lead@76ec37945991 的主线目录直接子级，共 209 份以数字开头、以 -contract.md 结尾的正式合同。在这组原文中，get_cpu_cap 仅见 272、273，apply_forced_caps、cpu_caps_cleared、cpu_caps_set、x86_capability、CPUID_7_1_EAX、CPUID_8000_001F_EAX、x86_power 均无整词命中。272 的主问题是身份字段与品牌缓冲区，273 的主问题是容量、页数与地址位宽，在两次 08 取数时仅借用了一个能力槽。204 合并探测的叶/子叶到字槽映射、两掩码对全部槽的先后作用、同一对象复探三个相依问题。它们共享一组入口、状态和源字，检验哪些值仍可继承及哪些被重写。仅复算下列勘误所需的既有几何记录。 [C272 L292–306](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L292-L306) [C273 L193–200](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L193-L200) [C273 L206–219](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L206-L219) [SIZE L24–48](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L24-L48)

cpuinfo_x86_s 是 struct cpuinfo_x86 的类型别名。以接收该类型指针的函数为入口。分别登记 signed int basic、__u32 extended、22 个 __u32 能力字与 int x86_power，核共享 union 的数组声明和对齐文本，不推断对象实际地址。列 uint / __u32 / u32 的定义链和四寄存槽的顺序。cpufeatures.h 应依原拼写从 CPUID_1_EDX=0 连续编号至最后一个启用项，列出 21 个能力字的枚举名与下标、额外 1 个字的下标及本题地位。注释行须与启用的枚举分辨。逻辑字区间由 NCAPINTS、NBUGINTS 单独取源。两张掩码表以源声明、长度和对齐属性为证据，题给的表内容仅供普通值验算。 [AL L5–7](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_type_declaration_arch.h#L5-L7) [ST L20](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L20) [ST L35–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L35-L51) [ST L62](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L62) [ST L89–98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L89-L98) [TY L101–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L101-L105) [KI L11–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L19) [UI L20–27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L27) [FEAT L1–5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L1-L5) [FEAT L7–36](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L7-L36) [FEAT L375–376](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L375-L376) [CM L123–125](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L123-L125)

逐点分开基本级别的带符号比较、7.0.EAX 的无符号子叶门、扩展叶族掩码测试与已存 extended 的无符号数值门。每次调用列叶、子叶输入、四输出、实际消耗的寄存器、枚举槽和其它目的字段。一个返回字可有两个目的地，仍是一笔调用。跟到无条件写 extended 和末尾活动调用 apply_forced_caps。记录对同一字先清后置与掩码相交的优先次序。逐项登记原数组索引和使用语句。 [CM L189–199](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L189-L199) [CM L201–216](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L201-L216) [CM L219–224](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L219-L224) [CM L226–237](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L226-L237) [CM L239–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L239-L250) [CM L252–266](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L252-L266) [CM L181–187](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L181-L187)

包装器有条件声明与条件定义。记录 DEBUG 未定义、定义为零、定义非零，以及实现文件定义 ARCH_PROCESSOR_DEFINATION 的情形。核声明守卫和原型，定义守卫两端、前缀、原始输出槽与 op/count 输入。cpuid_eax、cpuid_edx 各自调用四槽助手并仅返回一槽。cpuid 的 ECX 输入为 0，cpuid_count 的输入为指定 count。源码文字只能证明这些关系，具体翻译单元、装入实例和硬件响应分别待证。 [WR L13–18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L13-L18) [WR L32–49](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L32-L49) [WR L64–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L64-L68) [WR L100–111](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L100-L111) [WR L166–185](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L166-L185) [WR L190–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L190-L196) [WR L214–220](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L214-L220) [WR L278](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L278) [WRIM L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.c#L1-L2) [DB L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [OPTT L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23)

early 路径中数组清零在注释内，extended 清零、cpu_detect 和 get_cpu_cap 处于活动代码。完整 identify_boot_cpu→identify_cpu 路径在进入 generic_identify 前对整个能力数组清零，后者清 extended，调用 cpu_detect 再调用 get_cpu_cap。完整路径后部还有注释中的二次 apply、公共交集及末槽传播。核源区分各条语句。204 的复探在第二次 get_cpu_cap 返回截断，其他初始化、回调和任何 CPU 间合并在题外。 [CM L154–179](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L154-L179) [CM L309–321](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L309-L321) [CM L363–377](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L363-L377) [CM L384–406](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L384-L406) [CM L408–412](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L408-L412) [CM L467–487](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L467-L487) [CM L499–506](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L499-L506)

## 普通输入与两种推导

C01–C08 各起一份独立对象。i 为案序 1 至 8，w 为字下标 0 至 21。十六进制量均写为 8 位无符号字，所有取反和位运算限 32 位。初始 capability[w] = 0x40000000 | (i << 16) | (w << 8) | ((17*w+i) mod 256)。初始 x86_power = 2000+i（十进制），初始 extended = 0x13570000+i。basic 为表列十进制有符号数。无符号字赋给 power 的候选值全部在此模型的有符号 int 正值范围内。无取样自本机的值。

| 案 | basic | 7.0 EAX（十进制） | 80000000.0 EAX（十六进制） | 掩码组 |
|---|---:|---:|---|---|
| C01 | −1 | 0 | 7FFFFFFF | 全零 |
| C02 | 1 | 1 | 80000000 | T |
| C03 | 6 | 0 | 80000001 | T |
| C04 | 7 | 0 | 80000007 | 全零 |
| C05 | 7 | 1 | 80000008 | T |
| C06 | 12 | 2 | 8000000A | T |
| C07 | 13 | 1 | 8000001F | T |
| C08 | 13 | 0 | 80010000 | T |

候选返回组 j=1..11 依次为（叶/子叶，两者均十六进制）01/0、06/0、07/0、07/1、0D/1、80000000/0、80000001/0、80000007/0、80000008/0、8000000A/0、8000001F/0。r=0,1,2,3 依次为 EAX、EBX、ECX、EDX。每组每槽的原字为 0x10000000 + (i << 20) + (j << 12) + 0x0101*r。只将 j=3 的 EAX 与 j=6 的 EAX 替换为上表相应列。旁路组保留候选四字和旁路原因，实际源事件为零。包装器内部四槽与上层调用属同一组普通输入。第二次探测相同叶号的取字按下文的第二案，不用上一次输出代替。 [WR L166–185](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L166-L185) [WR L190–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L190-L196) [WR L214–220](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L214-L220)

| T 的字下标 | cleared[w] | set[w] |
|---:|---|---|
| 0 | C0000000 | 80000001 |
| 4 | 0000FFFF | 00000004 |
| 9 | 00FF00FF | 00010001 |
| 12 | FFFFFFFF | 00000000 |
| 13 | 0000000F | 00000005 |
| 14 | 00000000 | 00800000 |
| 20 | FFFF0000 | 80000001 |
| 21 | 800000FF | 80000001 |

T 中未列字的 cleared、set 均为零，“全零”组的两表全部为零。每案的四个截点是进入助手、所有受门控赋值之后且尚未强制掩码、每个字清掩码后的中间值、该字置掩码后的返回值。中间数组是汇集逐字清后值的投影，循环的实际次序为单字清、置、再到下一字。extended、power 分别记入、门内写及返回。单个字段输出、被调用、发生写入、值发生变化各自记账。零掩码的复合赋值也登记对应的源操作，明确以源码抽象语义计量。每一处 old、raw、cleared、final、written、changed 与来源在本件可解析，题面未给的历史外部量标 unknown。

| 复探 | 同一对象第一段 | 第二段入口与取数 | 必留截点 |
|---|---|---|---|
| R01 | 完成 C07 | 直接再次进入 get_cpu_cap，调用者指定 C02 的 basic、四字和掩码 | 携第一段返回的全数组、power、extended 进入。对照独立 C02 的不同初值，追到第二次返回 |
| R02 | 完成 C07 | identify_boot_cpu 以同一对象为 boot_cpu_data，identify_cpu→generic_identify→get_cpu_cap。cpu_detect 的叶 0 EAX=1，随后助手使用 C02 的四字和掩码 | 记全数组清零前后、extended 清零、basic 刷新、第二次入/出。cpu_detect 的其它效果在投影外 |
| R03 | 完成 C07 | 直接再次进入 get_cpu_cap，两次均使用 C07 的全部参数及 T，携第一次返回状态 | 逐字辨认再次执行的源写、数值保持或改变、相交掩码及两个旁字段。对照 R01、R02 |

R01、R03 为合成的连续助手调用。R02 只截取有明文的完整入口前缀。复探中第二次绝不重新套用单案的种子公式。所有案均给出可复核的选支表、逐字结果与每一处写前后，单案 8×22、复探第二段 3×22 个末字，另核每案两个旁字段。作者依实际明细统计各类写事件与值变化。合同规定输入和验收维度，答案由被派作者求得。

A 路依源序演算各门、实际调用和写事件，每步保留旧值、原字或掩码、写后、是否改变、源行及本案字段指针，最后从完整事件重放 22 个字与两个旁字段。B 路另从原题、枚举和源条件为各字推导末个有效生产者。无生产者保留入口字。逐位按 raw 位、clear 位和 set 位的真值决定中间位和末位，独立合成 32 位值。两个旁字段从各自写条件反推，复探由本路第一段返回独立续算。B 保留选/未选的依据、逆查到的寄存槽、位判式及入/出，不复制 A 的事件表。逐案逐字交叉检查。独审由合同原字、源码和枚举第三次重取，核实相等写与无写、C04/C05 子叶门、C07/C08 族与数值门、末槽及 R01/R02 清零边界。 [CM L181–199](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L181-L199) [CM L205–224](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L205-L224) [CM L227–256](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L256) [CM L266](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L266) [CM L401–406](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L401-L406)

## 双图与计量

事实件中存 A 图和独立 A 数据。DOT 中存 B 图及足以复核 B 格的本件独立数据。二者分别取题面八个 C 案，只投影扩展门与掩码循环。入口 F 承接无条件 level00 返回并已写 extended。V 为 ext01 内门。G7、G8、GA、GF 为后续四个数值门。L 为循环条件。B 为当次字的清、置与增量。R 为助手返回。九个节点，八个源节点、八个目标节点，唯一终点 R。基本叶、复探、原包装器内部各自另列表。 [CM L227–237](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L237) [CM L239–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L239-L250) [CM L252–266](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L252-L266) [CM L181–187](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L181-L187)

| 边 ID | 有向端点 | 必须可以复核的选支 |
|---|---|---|
| e01 / e02 | F→V / F→G7 | 家族高半字等式成立 / 不成立 |
| e03 / e04 | V→G7 / V→G7 | 到达 V 且选 ext01 / 到达 V 且旁路 |
| e05 / e06 | G7→G8 / G7→G8 | 选 ext07 / 旁路 |
| e07 / e08 | G8→GA / G8→GA | 选 ext08 / 旁路 |
| e09 / e10 | GA→GF / GA→GF | 选 ext0A / 旁路 |
| e11 / e12 | GF→L / GF→L | 选 ext1F / 旁路，随后进入活动的掩码过程 |
| e13 | L→B | 循环条件为真，一次对应一个有效下标 |
| e14 | B→L | 同一下标的两笔掩码操作完成，进入下一次条件检查 |
| e15 | L→R | 循环条件为假，返回 |

DOT 以非 strict 的 digraph 保留同端点、不同条件的有向边。每图每案 15 格，共 120 格。每格都有本图、案、边、source/target、条件、实际操作数、对应源行、0 或计数、可解的本图本案 JSON Pointer。e03/e04 未到 V 时，两格均由 F 的本案的掩码比较操作数和旁路理由支持。e13/e14 分别还要能列出所有访问下标、清和置的两组操作数、增量，e15 指末次条件的下标与上界。声明的节点、不同源、不同目标、终点、边 ID、平行边数、正格/零格/穿越总数另从每个实际成品复算。按每案验证进出计数与返回，零格不能省略。

从 A 成品按 C02、C05、C08 各完整 15 边取 45 格，再独立从 B 的实际 DOT 取同三案 45 格。在 evidence 中分别列实际端点、有序坐标、操作数、值所在本图原字段/物理行与 SHA-256 短值。逐格核回。其余每图 75 格在原件可查。四组统计分别对应 A/B 两张全图与两套样本。证据头存两张冻结图的实际 Blob、SHA-256 短值、字节、LF 和可回取区域。主表与索引均将“全图”指向全图实值，将“样本”指向样本实值。再从各自原格复计。正/零及总穿越数均由成果求得。

## 五项文档补正与独立判闭

以下五项均从 203 独审原件相对 L171–175 原笔继承。作者不得自行签闭。204 各更正采用“原全 ID、固定旧文件与位置、旧值/旧出处、修正后值/出处、证明、验收人和重开条件”字段。源 SHA-256 使用实际物理行原字节含原行尾。独审逐全 ID 亲开各目标件的原用途、可见出处、具名独审原笔和证据，按下列条件分别签 CLOSED 或说明缺项继续 OPEN。互相独立，某一项通过不代签其他项。

### CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 · 写事件与值变化

独审 L171。A203I L171（b33eaca2c8a9） F203 的 /cases/P02/A/events/5 和 /cases/P04/A/events/5 都将 before 写作 null、changed 写作 true、after 为 0x11223344。更正在 204 事实件逐案记录原事件，并在主表和证据给出可见回指。P02 的早期能力清零是注释。273 的 P 输入只给五字段与原 extended。在槽 13 的两个容许旧值 0 与 0x11223344 下，赋值都发生，改变与否分别成立与不成立。该案实际即时旧值及是否改变均为 unknown。P04 先全数组清零，按 enum 从零重数至 CPUID_8000_0008_EBX，再列 L189–247 各前写目的槽排除 13，证明原 0、写入 0x11223344、发生写及发生变化。将 L249 的原始赋值与 L266 后的掩码分开，273 没有给两张掩码表。 [F203 L74–75](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L74-L75) [F203 L82–83](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L82-L83) [C273 L206–219](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L206-L219) [FEAT L7–36](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L7-L36) [CM L189–224](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L189-L224) [CM L227–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L250) [CM L266](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L266) [CM L313–321](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L313-L321) [CM L384–406](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L384-L406)

独审用 273 原题独立重建四个 P 截点，逐案核两次 08 的选择/旁路、各次四槽与取用、数组写旁证、五末字段及 extended。两条路线分别与冻结成品核回。检查 0x11223344 是能力处 EBX，位宽处是另一次 EAX。仅当 P02 的两个容许初态与 P04 的清零、槽号、前写链都可重得，四截点原结论单位及来源一致，才可签闭。 [C273 L193–200](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L193-L200) [C273 L206–219](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L206-L219) [M203 L61–64](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L61-L64) [F203 L70–83](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L70-L83) [CM L247–249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L247-L249) [CM L273–281](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L273-L281) [MM L135–139](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/page/mmzone_const_arch.h#L135-L139) [SU L169–175](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/setup.c#L169-L175)

### CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 · 首次 G00 的字段与署名

独审 L172。A203I L172（cb4debd6c601） 旧索引 /source_versions 中十份原包的 credit_lines 指向相同的 L1 左花括号。I203 的 first_G00 与 direct_source_uses/G00_object_supplement 另有只落键名、数组起始行的定位。204 索引须在本件结构化来源与读者可见处更正这些字段，原件逻辑名、时间、完整版本私存/公开短摘要、实际物理行与行摘要、字段路径、原值、证据类别逐笔可解。十份旧别名依次为 OLD_COMMENT、NEW_RELEASE、NAV、REF_lead、REF_exec、REF_time、REF_master、PR16、PR17、MARKERS。203 的首次原笔是 G00，补据为其作者的 G00X。两者的字段来自哪里就登记哪里。下表内的本机原件名以本窗口为根，可凭日期、提交、短摘要和原回包查回。 [I203 L33](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md#L33) [I203 L38](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md#L38) [I203 L40](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md#L40) G00 L2–9（01e2f5777ef5） G00X L2–10（3dcbe5f24d7a）

| 回查对象 | 要从值行恢复的内容 |
|---|---|
| 首次四树 | G00X 四段各自核完整 ref、commit、tree、非树计数，按 lead、exec、time、direct master 为 1,998、2,542、1,107、1,256。exec 为 477102a8ac40、tree 3552b8904f2e。另以四个原 ref 及对应 commit/tree 对象独立确认。 G00X L22–32（d18acb5ada29） G00X L33–43（608452890958） G00X L44–54（f5d66fb39804） G00X L55–66（2cabd24b5b95） |
| PR 与门 | 16 OPEN/ready 顶评 40/0、行评 0、reviews 1/0，17 OPEN/draft 顶评 100/100/100/100/7/0、行评 0、reviews 30/0。同时核 merged、各自正文长度和指纹、六名、目录、单写锁、当席交付命中零、436/615。 G00X L70–87（2b05d19b9b1a） G00X L132–153（1ee478621b89） G00X L198（af1b50ca5862） G00X L200–205（764a3c578479） G00X L207–209（b657a6e73f75） G00X L211–212（80b330c7d3c0） G00 L177–178（abb4714c4ce9） |
| 三条原评 | 三份直接回包的 L3 URL、L5 ID、L8 API login（08822407d）、L31 正文各重新取原值及单行摘要。第一条正文支撑 EXEC-62 及 X16 代发。第二条正文分别核 REVIEW-202、DESIGN-203 原署与 X16 代发。第三条是导航到发令和 273，直接证据仅支持导航用途，具体具名角色回其原件。三份正文原行短摘要依次为 72f82156db73、bac5562f5e2b、552a3183b961。 OLDC L3（46cde2aebecf） OLDC L5（3bb7c44bc8b2） OLDC L8（a48bdadb1818） OLDC L31（72f82156db73） RELC L3（5e84d88e3d32） RELC L5（888369c07a60） RELC L8（a48bdadb1818） RELC L31（bac5562f5e2b） NAVC L3（801c28de6260） NAVC L5（a751da517a52） NAVC L8（a48bdadb1818） NAVC L31（552a3183b961） |
| 四 ref | REF_lead、REF_exec、REF_time、REF_master 各在自身 L2 读 ref、L6 读 object.sha、L7 读 type。该结构见证分支指针，以原对象再找 commit/tree。 RL L2（048c35f40609） RL L6–7（f7dbdac5e3f7） RE L2（67d153f01cd9） RE L6–7（669fbd2e3398） RT L2（d4b58d35b2e8） RT L6–7（c7b46f31f8fb） RM L2（f92b4a4b4235） RM L6–7（ce5acd88af38） |
| 两 PR | 每份自身开 ID、URL、number、state、账户、body、head.ref/sha、base.ref/sha、draft/merged。原 JSON 的 ID 在 L3、URL 在 L5，另外依次在 L14、15、19、39、54、164、189、299、350–351。按本件各自字段定位。PR base.sha 是该回包的元数据，另从 direct master ref 取其实际头。 PR16 L3（3351c3755941） PR16 L5（aac0831bf86c） PR16 L14–15（c5b6615194e3） PR16 L19（a48bdadb1818） PR16 L39（d791174e18aa） PR16 L54（b6dca34d3eb5） PR16 L164（cbf0679b7f72） PR16 L189（13ceca8ae196） PR16 L299（400bb94f5f94） PR16 L350–351（9329997e6822） PR17 L3（2a030cc21cbb） PR17 L5（dd5038d9c20c） PR17 L14–15（aa706d73a34f） PR17 L19（a48bdadb1818） PR17 L39（15d663cea407） PR17 L54（0258005b1b65） PR17 L164（b747f0e6d27c） PR17 L189（13ceca8ae196） PR17 L299（400bb94f5f94） PR17 L350–351（90e7d7bf25fd） |
| 标记原账 | MARKERS 原 JSON 的正项键/评论 ID 与负项无命中，分别从原数组或映射的实际条目重数，再核 G00 实数和补据。标记原账、四 ref、两 PR 的信用限定为回包结构及实值。 MARK L3–438（ae448b1036f1） MARK L441–1055（57d6d57fd47c） G00 L177–178（abb4714c4ce9） G00X L211–212（80b330c7d3c0） |

独审核 10 份原包、G00、G00X 与实际含值位置，对每个坏用途和原署重新取值/计数，确认修后索引结构化字段、可见引用与原值相合。区别首次 13:37:23 的 436/615、PR17 第五页 7 条，与执行发表后 G04 的 437/614、该页 8 条。203 首次 G00 沿用原笔。仅全部可解且用途不越出各原件所证才判闭。 [202 作者原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7723966447) [202/273 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7724767467) [导航原评](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7724770169)

### CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 · 原表、图量和逐项状态

独审 L173。A203I L173（af2795739b19） I203 /counts_from_frozen_artifacts/human_tables 原落 M203 L40 节名。M203 的结构化用途与末段可见“实际证据计量”“旧项状态和重开规则”也须分别补到存值行。204 索引、主表**两件各自**在机器用途及读者可见段内区分下列四种来源，逐个挂值与目标指针。 [I203 L42](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md#L42) [M203 L31](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L31) [M203 L40](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L40) [M203 L74](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L74)

| 用途 | 原值与实值出处 |
|---|---|
| 人读明细 | 8 条 G 行为 M203 L44–51。4 条 P 行为 L61–64。两个各自原行段摘要 95300bcbd971、4ca09492cf4c。逐行从题面、A/B 和冻结结构化结果核回。 [M203 L44–51](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L44-L51) [M203 L61–64](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L61-L64) [C273 L193–200](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L193-L200) [C273 L206–219](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L206-L219) [F203 L37–83](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L37-L83) |
| 全图与样本 | E203 L320–327 共八行，行段摘要 4c98bd02c623。每图按 格/正/零/穿越 计数，203 全图两行各 80/48/32/48，样本两行各 40/22/18/22。旧 202 两全图各 108/69/39/868，旧样本各 48/26/22/402。旧引用纠正数分别 28/全图、18/样本。按两个原图与新旧样本各自复计，表与实际格双向可查。 [E203 L320–327](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L320-L327) [F203 L85–105](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L85-L105) [G203 L147–166](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry-paths.dot#L147-L166) [F202 L151–162](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L151-L162) [G202 L47–58](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot#L47-L58) [F203 L107–214](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L107-L214) [G203 L38–145](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry-paths.dot#L38-L145) [E203 L123–162](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L123-L162) [E203 L168–207](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L168-L207) [E203 L213–260](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L213-L260) [E203 L266–313](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L266-L313) |
| 冻结三列 | 单独取 D203 /ledger 的 58/3/53（闭文档/开文档/技术待证）及其作用时刻，L32 行摘要 332897f2c014。 [D203 L32](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L32) |
| 个别状态 | 单独取 D203 L95–97 三笔的全 ID、当时状态和各自重开条件，行段摘要 0463318dc635。再回 203 独审原件 L165–167 的三笔具名签闭。 [D203 L95–97](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L95-L97) [A202 L264–266](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md#L264-L266) |

独审在两件中分别沿结构化与可见链接重取 12 人读行、8 图计量行、三列与三笔状态/条件。由原案与两路核明细，由各自全图/样本格核计量，区分作者冻结和独审签闭时刻。四类内容均有实值出处方可判闭。保留上一轮签闭原笔。

### CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 · 延期件自身的四笔包装器用途

独审 L174。A203I L174（67becfce931b） D203 的 /new_technical_gaps/0/ordinary_P02/calls 中四笔 PR 没有在本件版本表注册。204 延期件为该旧别名登记命名空间与固定 time 文件 mykernel/arch/x86_64/processor/processor_arch.h，Blob 8bd348b75ba8、SHA-256 短值 b12d01c02c01、6,112 字节、280 LF。各指针可从该延期件自身起查。level00.wrapper_declaration 指 L42–43，行摘要 5f50fd7fa0ae。level00.wrapper_body 指 L190–196，bd648ad81684。cap08.wrapper_input.source 与 width08.wrapper_input.source 是两个调用实例，各自指 L171–173，54a57aa7aeac。 [D203 L29–30](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L29-L30) [D203 L152](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L152) [WR L42–43](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L42-L43) [WR L190–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L190-L196) [WR L171–173](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L171-L173)

独审对照 P02 题面、203 原事实和两个 08 的源调用，重取 level00 的 EAX=80000008、其余三槽在 273 未给。cap08 四槽 CAFE1122、11223344、55667788、99AABBCC，消耗 EBX。width08 四槽 DEAD3930、B1B1B1B1、C2C2C2C2、D3D3D3D3，消耗 EAX。核位宽以位为单位、容量以 KiB、TLB 计数按页及 G06 原见证，核 U203-01 的授权、同实例证据和按具证字段重开条件。四处版本、值行、字与见证均由 D204 可复核才能签闭该文档项。技术项保留。 [C273 L213](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L213) [C273 L217](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L217) [F203 L74–75](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L74-L75) [F203 L58–59](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L58-L59) [CM L227–228](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L228) [CM L247–249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L247-L249) [CM L273–280](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L273-L280) [D203 L152](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L152)

### CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 · 三件各自记录能力头的原署

独审 L175。A203I L175（a67025239f9b） M203 L30、F203 L29、E203 L30 的 /source_versions/FEAT/identity_or_credit 曾写 GPL-2.0-only。204 主表、事实件、证据件各自更正前身记录、同时核本件每次消费该头的出处。三者各自在本件来源表列固定 cpufeatures.h 的原 L1 “// source: linux-6.4.9”、L3 “/* SPDX-License-Identifier: GPL-2.0 */”，列全文件 Blob 914664240c15、短 SHA-256 77169b8cc87f、49,741 字节、911 LF，L1–5 行摘要 d9a6965520e6、L3 行摘要 8e13fa8ac739。另以 L7–22 重数到槽 13 并对 L249 使用点。独审批回三份旧来源头，逐件从三份新来源头、枚举定义与实际使用抵达固定原字节并重算，各件署名文字与原件一致才判闭。此项是原署文字核对。 [M203 L30](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L30) [F203 L29](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L29) [E203 L30](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L30) [FEAT L1](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L1) [FEAT L3](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L3) [FEAT L1–5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L1-L5) [FEAT L7–22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L7-L22) [CM L247–249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L247-L249)

## 账本和六件交付

范围为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/，仅下列六件。每件独立具备 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、date、base_snapshot、inputs_read、status、open_questions，列本人原署、真实实例、实收客户端档位、后台认证事实、技术与发表责任。凡用源码的本件均存完整仓内路径、固定提交、Blob、原文件 SHA-256/字节/LF、原署值行和具体用到的声明、定义、常量与使用句，各自标行段、含行尾短摘要。凡用作者/独审/设计原件的本件登记相应人的原署和 X16 的采纳或代发。每一个“来源+行段”都能在**当前件自身版本表**解析。正文链接与结构化字段都落实际值行。固定提交只用短值。 [PRO L15–53](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L53) [PRO L55–95](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L95) [PRO L100–117](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L100-L117)

| 文件 | 各件检验内容 |
|---|---|
| MANIFEST.md | 最后冻结。列六件、其余五件终版的 Blob/SHA-256 短值/字节/LF、源/题面覆盖、实读账、实际本批首次 G00 的 ref/commit/tree/旧树/空缺/锁/PR/原评/标记及各字段原值行。结构化与可见处承担 R203-02、R203-03，并给本批正/零/次数与实际样本、输出值来源。 |
| kernel-cpu-capability-words.md | 读者表。逐 C、逐 R 列实际选中叶、末字变化及负责的源、掩码冲突字、两个旁字段、复探分歧和证据入口。逐项呈现 R203-01、03、05 在本件所属更正。全图、样本、旧表与账分别挂其含值行。 |
| facts-and-boundaries.yaml | 独立发起 A 运算。保留各案完整输入、变量类型、源门、源序事件、22 字所有阶段、两个旁字段、第二段状态、终态及 A 图。承担 R203-01 两条旧事件和 R203-05 本件原署。事实/静态推导/题设与未证分层。 |
| kernel-cpu-capability-words-paths.dot | B 图及独立逆求数据，含四寄存槽、本案条件、逐字末生产者、按位变换、R01–R03 第二段状态及所有边的本件指针。文件头元数据可解析，DOT 只读纯文本。作者、独审分别检查语法结构、节点/边/终点及与 B 数值一致。 |
| deferred-findings.yaml | 按全 ID 逐条承接已闭文档、五个 R203 开放项与 53 个既有技术项，另加下述一个技术项，核原权限、状态、旧见证、重开条件。承担 R203-04 四笔本件修正，列 R203-01 至 05 各自新证据的本件定位。 |
| evidence.md | 逐源证明和五个强制引用，A/B 差异复核，冻结两图后取实值、两组 45 格与四组汇总，及 R203-01 至 05 各自证据入口。在本件独立更正 R203-05 来源头。逐案给条件、原字与实际写前后，证据可追到各自来源与成品。 |

三列以已闭文档、开放文档、技术待证排序。203 作者冻结为 58/3/53。D203 原有 58 个已闭条目在 L36–93，三个当时开放条目在 L95–97。按 203 独审 L165–167 的逐项签名，CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01、CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02、CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 转入已闭，逐项保留原重开规则。203 审后为 61/5/53，五项开放均为本合同所列 R203。技术旧账在 D203 L99–150、152，各条用原限定。其中 MyOS2:202:U202-01 与 MyOS2:203:U203-01 各存原普通见证与真实取证条件。 A203I L165–167（1e0ada65f2b0） A203I L177（2518d5cf44c0） [D203 L32](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L32) [D203 L36–93](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L36-L93) [D203 L95–97](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L95-L97) [D203 L99–150](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L99-L150) [D203 L152](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L152) [A202 L256–260](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md#L256-L260)

204 作者冻结目标是 61/5/54。仅新增 MyOS2:204:U204-01，将“所选构建下同一对象的能力取字、强制掩码、复探前后实态”合记一项技术待证。给两个可复核普通值见证，从 C07/C08 的 ext01 族门与数值门各取实际原字、下标、两掩码与结果，从 R01/R02 选至少一处随入口清零而分歧的字并核两旁字段。逐案给数据源条件、能力字单位与位编号。仅在新增相应授权并能关联同一构建/翻译单元及装入对象、实际 CPU/同一结构体、真实两次入口、逐次叶/子叶与四槽、两表和相关写前/中/后状态时，按实际具证的字、字段、选支或返回值重开。固定位图、源码推导、前项勘误和编译宏文本都不能确认真实实例。独审从原账比全 ID 集合及状态、查重、分别核签五个待判和 54 个技术项的原条件，实际审后数由独审和 X16 记录。 [D203 L150](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L150) [D203 L152](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L152) [CM L181–187](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L181-L187) [CM L227–256](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L256) [CM L401–406](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L401-L406)

## 原句、G00 与发表回读

作者只在 evidence.md 放五个 P2 强制标签，格式、原句长度及紧随标签的布局按协议。每个标签的路径、函数名及连续 1–5 行须与真实定义体一致。按窗口原字节回查制表符、空行和标点。标签用 path::symbol，行号辅助重开固定源。其余源证使用普通引用。技术 P6 对实际六件计量，全部通过时预期 5/5/0。设计稿 0/0/0。 [PRO L15–32](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L32) [PRO L55–95](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L95)

| 标签须指的函数 | 窗口 | 证明范围 |
|---|---|---|
| get_cpu_cap | [CM L212–215](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L212-L215) | 子叶索引、调用和目标槽 |
| get_cpu_cap | [CM L227–231](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L231) | 探测最大扩展叶、存储与双门 |
| get_cpu_cap | [CM L240–244](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L240-L244) | 一次调用与 EBX/EDX 三次使用 |
| apply_forced_caps | [CM L183–185](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L183-L185) | 下标上界、清与置的顺序 |
| cpuid_count | [WR L182–184](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L182-L184) | EAX、ECX 输入与四槽委托 |

执行前本人按工作令第 31 条实读 28 项指定原文，包括 16 项 MyOS2、工作令 L1–610、MyOS2 采用 MA 1.1-r10.359 的规定共用全文与配套、Mne 局部及本席实际材料。各席记原版本、原生返回、完整行段和末行，截断补读。自然压缩后先作只读恢复，等恢复内容单独返回再继续。P1 公开六件扫描连续 40 个十六进制字符及私人绝对路径。普通字分隔。P3/P9 按实际通道保留启动自检逐字句、read_channel 和两份金丝雀。P4 写明否定检索范围，P5 外部结论指原件，P7/P8 依实记缺口与勘误，P9/P10 如实列六件、阶段及运行状态，P11–P13 核来源级别、合包及原署。 [WO L603–610](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610) [CV L6](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/conventions.md#L6) [PRO L34–53](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L53) [PRO L55–95](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L95) [PRO L100–117](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L100-L117)

分支自检必须指到两个不同 build 块。time 在 ASM L32 为 -mcmodel=kernel、L33 为 -fno-pie，在 C L41 同行有 -mcmodel=kernel 与 -fno-pie。panic.c L79 为 smp_processor_id。历史 source-master 的 ASM 在 L32 为 -mcmodel=large、L33 为 -D__KERNEL__，C L40 为 -mcmodel=large -fPIE。panic.c L79 为 raw_smp_processor_id。当前 direct master@265f8a5a04cd 两处与 time 同 Blob，各自完整 ref、commit、tree 要独查。 [OPTT L32–33](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32-L33) [OPTT L40–41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L40-L41) [PANT L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [OPTH L32–33](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32-L33) [OPTH L39–40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L39-L40) [PANH L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) [OPTM L32–33](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32-L33) [OPTM L40–41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L40-L41) [PANM L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

203 exec G04 保存点为 lead 76ec37945991、exec a057d8d960e4、time a039d9803ade、direct master 265f8a5a04cd，四树非树数 1,998、2,548、1,107、1,256。PR16 OPEN/ready 顶评 40/0，行评 0、reviews 1/0。PR17 OPEN/draft 顶评 100/100/100/100/8/0，行评 0、reviews 30/0。437 个历史正标记各唯一，614 负标记各为零。该点 204 结果路径及本轮新增三件均未出现。X16 在当前 lead 父串行仅增 203 采纳、检查点、274，PR17 发令，PR16 导航，以实际提交、返回和原帖 G04。203 独审、双裁定、三 R202 及 D00_202 已闭、五 R203 开放退回、204 TASK_RELEASE 分别落发令原笔。203、204 均无新的 HOLD 或作者自判闭。第 201 批历史 HOLD 保留其原处。 [203 交付原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7725202334) [原主线 PR](https://github.com/08822407d/MyOS2/pull/16) [原执行 PR](https://github.com/08822407d/MyOS2/pull/17)

待此轮发表回读并正式派本批作者，本人取首次 G00。核派单身份、单写锁、四 ref/commit/tree（每个非树条目数）、旧执行父与全部原路径、204 目录/六名均空、两 PR 正文和各类讨论逐页到空页、原有及新增正/负标记、唯一原评。首次 G00 的原时间、原回包与补据分开。取 203 六件、作者本人 G04 与停笔、具名采纳/设计/检查点，在每一实际使用处重开固定发表字节。完成 G01–G03 的私有六件、自检与冻结交回，由 X16 串行在 exec 原父仅增六件。发表后同一作者另取 G04，核本人六件、实际 commit/parent/tree、旧树逐项、活动与固定 Contents、API Blob、两 PR 及唯一作者交付原评，READY_FOR_MAINLINE_REVIEW / STOP_WRITING 后才转独审。独审各自重取 274、203 采纳和检查点及六件原字节，复核普通值、图、五窗、五项全 ID。技术、正式、逐项文档、技术待证分别签署，完整本地 P9 为 NOT_RUN 时正式结论上限 PASS_PENDING_LOCAL，有文档缺项则按实 RETURN_DOCUMENTATION。 [WO L574](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574) [WO L603–610](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610) [RETRY L40–59](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L59) [PRO L55–95](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L95)

63 号任务书必带句逐字照录。 “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。” 作者、独审与协调发表席各自实读原文。 [RETRY L74](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

阶段 2 限固定文本、原始字节与普通值。本设计的完整本地 P9、项目运行、新题执行均为 NOT_RUN。204 不执行项目程序或项目脚本、预处理、编译、链接、Graphviz、QEMU、真实 I/O 或安全测试。DESIGN-204 只交本合同原稿，X16 负责发表回读和后续独立派席。 [WO L574](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574) [WO L603–610](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610)

设计原署 MYOS2-LEAD-002-CODEX-DESIGN-204 · 01a2785b-b885-7d12-bc4f-e52cfbd41e53 · gpt-6.2-astra / max · UNATTESTED。协调与发表 MYOS2-A-X16 · 01a2774a-a608-7312-9911-47c115a34886 · gpt-6.3-astra / ultra。
