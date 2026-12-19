---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-STATUS-RETURNS-198
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码、267 同轮三件、197 六件及获采纳的具名独审、原始回读收据、GitHub GET 和本合同的普通值题设
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-198
designer_task_id: 01a27499-595b-7190-b282-b4f669ccf7f4
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-14'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
lead_design_base_short12: 5b549d906a7a
exec_parent_short12: cc6afad68774
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: 197 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: PENDING_X15_RELEASE_READBACK_AND_DISPATCH
future_author_assignment: UNASSIGNED
future_independent_reviewer: UNASSIGNED
future_author_G00: NOT_TAKEN
future_author_route: gpt-6.2-sol / max
future_independent_review_route: gpt-6.2-astra / max
authorized_window:
- 196
- 197
- 198
- 199
- 200
completed_at_design_freeze: 1/5
after_197_and_268_G04: 2/5
stop_before_author: 201
historical_design_counts:
  C12: 9
  C13: 1
  X14: 22
  X15_at_design_freeze: 6
  X15_after_197_and_268_G04: 7
  X15_after_200_and_271_G04: 10
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-57
reviewed_author_task_id: 01a27475-ee0e-7131-aebf-272b13f24441
reviewed_author_model_per_owner: gpt-6.2-sol / max
reviewed_author_G04: PASS
reviewed_author_G04_at: '2026-12-14T20:33:15+08:00'
reviewed_author_proof_sha256_short12: 70708516cf16
adopted_197_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_197_formal: RETURN_DOCUMENTATION
adopted_reviewer: MYOS2-LEAD-002-CODEX-REVIEW-197
adopted_reviewer_task_id: 01a2748b-fad1-7221-8aff-01d774b53b07
adopted_review_sha256_short12: f5bc8b5821d8
adopted_review_original:
  path_relative_to_contract: reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md
  bytes: 28392
  LF: 150
  scope: 原件相对行在正文列明。G00 按实际发表对象取偏移并核指纹。
closed_in_197:
- R196-01
- R196-02
- R196-03
D00:
- R197-01
- R197-02
- R197-03
- R197-04
- R197-05
after_197_review:
  closed_documents: 35
  open_documents: 5
  technical_deferred: 47
prospective_technical_item: MyOS2:198:U198-01
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/
six:
- MANIFEST.md
- kernel-ata-status-returns.md
- facts-and-boundaries.yaml
- kernel-ata-status-returns-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md
read_channel: mixed
read_channel_detail: 固定 Git 对象及本机具名原件，辅以本人 GitHub GET 核四 ref、提交树、固定／活动 Contents、API Blob 与两 PR 全分页。
personal_guidance_readback:
  project_documents: 16
  work_order_range:
  - 1
  - 610
  all_entries: 28
  common: MyOS2 采用 MA 1.1-r10.359，全文 01–14、16 与接收配套。
  Mne: 指定的说明、接收与交接、命名局部。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/drivers/libata.h
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fverbose-asm \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical:
    flags: "\t-m64 -mcmodel=large -fverbose-asm \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct:
    flags: "\t-m64 -mcmodel=kernel -fverbose-asm \\"
    panic: "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- 五项 R197 文档补正分别待 198 作者交付和独审签署。
- 47 项历史技术待证保留原 ID、状态和重开条件。
- 新 U198-01 需要同设备时点的状态字节、装入对象、实际消费与返回的既有记录，以及相应分析权限。
input_versions:
  P00: {"path": "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "commit_short12": "5b549d906a7a", "blob_short12": "ddc6117ded77", "sha256_short12": "199d80aca4e3", "bytes": 90690, "LF": 610, "identity_windows": [{"range": [6, 7], "role_or_field": "YAML 头制作者和 Owner 所报型号", "sha256_short12": "b7748e27ea48"}, {"range": [8, 11], "role_or_field": "YAML 头署名来源和适用范围", "sha256_short12": "aee425e92353"}, {"range": [30, 30], "role_or_field": "原工作令 drafted_by", "sha256_short12": "d0d3542ddcd7"}, {"range": [610, 610], "role_or_field": "第 31 条设计与发表归属", "sha256_short12": "66944dd5601e"}]}
  P01: {"path": "agent-workspace/README.md", "commit_short12": "5b549d906a7a", "blob_short12": "1deef3891013", "sha256_short12": "3eacc59b473a", "bytes": 4893, "LF": 52, "identity_windows": [{"range": [7, 7], "role_or_field": "created_by", "sha256_short12": "878e667ce533"}]}
  P02: {"path": "agent-workspace/conventions.md", "commit_short12": "5b549d906a7a", "blob_short12": "ca21465d1319", "sha256_short12": "78cf52c177ed", "bytes": 6041, "LF": 63, "identity_windows": [{"range": [15, 23], "role_or_field": "格式示例，身份字段为占位", "sha256_short12": "77de48c4e39e"}]}
  P03: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "5b549d906a7a", "blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "bytes": 10239, "LF": 117, "identity_windows": [{"range": [8, 8], "role_or_field": "drafted_by", "sha256_short12": "2d64ec166893"}]}
  P04: {"path": "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md", "commit_short12": "5b549d906a7a", "blob_short12": "4d22d565ab9e", "sha256_short12": "87611ad53e68", "bytes": 9294, "LF": 108, "identity_windows": [{"range": [5, 7], "role_or_field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "bdf6b54fda2f"}]}
  P05: {"path": "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md", "commit_short12": "5b549d906a7a", "blob_short12": "a0156f00594d", "sha256_short12": "9fbdaf9a174b", "bytes": 3542, "LF": 41, "identity_windows": [{"range": [5, 6], "role_or_field": "对话名、produced_by", "sha256_short12": "e3a01e05815e"}]}
  P06: {"path": "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md", "commit_short12": "5b549d906a7a", "blob_short12": "9a8b0d039cef", "sha256_short12": "3c4665950f27", "bytes": 3392, "LF": 45, "identity_windows": [{"range": [5, 7], "role_or_field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "ab8885f4fbc6"}]}
  P07: {"path": "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md", "commit_short12": "5b549d906a7a", "blob_short12": "2dd70d822b3b", "sha256_short12": "a60f26834a71", "bytes": 6281, "LF": 79, "identity_windows": [{"range": [6, 10], "role_or_field": "对话名、unknown 制作者、Owner 所报型号", "sha256_short12": "5678a15b4b99"}]}
  P08: {"path": "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md", "commit_short12": "5b549d906a7a", "blob_short12": "3b92828411e5", "sha256_short12": "4170527390d2", "bytes": 6476, "LF": 68, "identity_windows": [{"range": [6, 8], "role_or_field": "制作者、Owner 所报型号、对话名", "sha256_short12": "4234c18afb0d"}]}
  P09: {"path": "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md", "commit_short12": "5b549d906a7a", "blob_short12": "ae8f04daa248", "sha256_short12": "e2f8e1ad062d", "bytes": 4821, "LF": 58, "identity_windows": [{"range": [5, 7], "role_or_field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "da6fcee738af"}]}
  P10: {"path": "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md", "commit_short12": "5b549d906a7a", "blob_short12": "c84b0e04c524", "sha256_short12": "256e51a561a5", "bytes": 5479, "LF": 65, "identity_windows": [{"range": [5, 7], "role_or_field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "fce8a26c1144"}]}
  P11: {"path": "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md", "commit_short12": "5b549d906a7a", "blob_short12": "a66d24912f6f", "sha256_short12": "94610f2cbccc", "bytes": 7060, "LF": 68, "identity_windows": [{"range": [5, 7], "role_or_field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "7c712ad83c33"}]}
  P12: {"path": "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md", "commit_short12": "5b549d906a7a", "blob_short12": "9ad1f8667620", "sha256_short12": "b48ecd092860", "bytes": 15159, "LF": 140, "identity_windows": [{"range": [6, 8], "role_or_field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "5ebdb26f305d"}]}
  P13: {"path": "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md", "commit_short12": "5b549d906a7a", "blob_short12": "5f2b12f75534", "sha256_short12": "078c013e797e", "bytes": 4714, "LF": 59, "identity_windows": [{"range": [5, 6], "role_or_field": "对话名、produced_by", "sha256_short12": "2633002f3e27"}]}
  P14: {"path": "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md", "commit_short12": "5b549d906a7a", "blob_short12": "56dddd4d796d", "sha256_short12": "15df133f06ce", "bytes": 10466, "LF": 67, "identity_windows": [{"range": [5, 9], "role_or_field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "ab8508d8a6d8"}]}
  P15: {"path": "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md", "commit_short12": "5b549d906a7a", "blob_short12": "968a986742bb", "sha256_short12": "5663f6a293fe", "bytes": 14981, "LF": 122, "identity_windows": [{"range": [5, 9], "role_or_field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "452a41061f7e"}]}
  C267: {"path": "agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md", "commit_short12": "5b549d906a7a", "blob_short12": "7ada34eeabcf", "sha256_short12": "8f1df68f1479", "bytes": 76805, "LF": 468, "identity_windows": [{"range": [7, 13], "role_or_field": "合同设计、实例及其客户端登记", "sha256_short12": "9223f1ec6e6d"}, {"range": [14, 16], "role_or_field": "协调发表人、实例、配置", "sha256_short12": "0ce45c736d3a"}]}
  R196: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md", "commit_short12": "5b549d906a7a", "blob_short12": "8c744286ab5f", "sha256_short12": "4e2d62127368", "bytes": 39623, "LF": 319, "identity_windows": [{"range": [5, 10], "role_or_field": "采纳稿制作者与发表职责", "sha256_short12": "f11a61d6380c"}, {"range": [29, 52], "role_or_field": "四个实际实例", "sha256_short12": "447790ec5485"}, {"range": [95, 102], "role_or_field": "嵌入独审原件的身份", "sha256_short12": "138f24e8cd14"}, {"range": [319, 319], "role_or_field": "独审末署", "sha256_short12": "340292cf5f79"}]}
  K196: {"path": "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md", "commit_short12": "5b549d906a7a", "blob_short12": "ceb7173a420a", "sha256_short12": "d18b55e0fc2a", "bytes": 9289, "LF": 155, "identity_windows": [{"range": [5, 10], "role_or_field": "检查点制作者与发表职责", "sha256_short12": "f11a61d6380c"}, {"range": [31, 54], "role_or_field": "四个实际实例", "sha256_short12": "447790ec5485"}]}
  M: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md", "commit_short12": "cc6afad68774", "blob_short12": "0ef200a86097", "sha256_short12": "63fb278ec012", "bytes": 173302, "LF": 420, "identity_windows": [{"range": [8, 15], "role_or_field": "六件原作者、本人实例、客户端登记和发表人实例", "sha256_short12": "dcc8a126c31e"}]}
  T: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md", "commit_short12": "cc6afad68774", "blob_short12": "8fdef908c3b4", "sha256_short12": "0fb930314a75", "bytes": 105101, "LF": 315, "identity_windows": [{"range": [8, 15], "role_or_field": "六件原作者、本人实例、客户端登记和发表人实例", "sha256_short12": "dcc8a126c31e"}]}
  F: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml", "commit_short12": "cc6afad68774", "blob_short12": "09efaa3185d1", "sha256_short12": "77fe625b7093", "bytes": 41986, "LF": 155, "identity_windows": [{"range": [7, 14], "role_or_field": "六件原作者、本人实例、客户端登记和发表人实例", "sha256_short12": "dcc8a126c31e"}]}
  G: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot", "commit_short12": "cc6afad68774", "blob_short12": "375e6b3afbf6", "sha256_short12": "41db81c81f99", "bytes": 22810, "LF": 96, "identity_windows": [{"range": [9, 16], "role_or_field": "六件原作者、本人实例、客户端登记和发表人实例", "sha256_short12": "dcc8a126c31e"}]}
  D: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml", "commit_short12": "cc6afad68774", "blob_short12": "76c29ce79ada", "sha256_short12": "0a54c8e9ff91", "bytes": 132481, "LF": 252, "identity_windows": [{"range": [7, 14], "role_or_field": "六件原作者、本人实例、客户端登记和发表人实例", "sha256_short12": "dcc8a126c31e"}]}
  E: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md", "commit_short12": "cc6afad68774", "blob_short12": "e3583b6a95c9", "sha256_short12": "9c2e2ba3e582", "bytes": 73264, "LF": 283, "identity_windows": [{"range": [8, 15], "role_or_field": "六件原作者、本人实例、客户端登记和发表人实例", "sha256_short12": "dcc8a126c31e"}]}
  ATA: {"path": "mykernel/include/linux/drivers/ata.h", "commit_short12": "a039d9803ade", "blob_short12": "3914125da6b4", "sha256_short12": "5a395f378934", "bytes": 35708, "LF": 1117}
  LIB: {"path": "mykernel/include/linux/drivers/libata.h", "commit_short12": "a039d9803ade", "blob_short12": "5dc4e0c52afc", "sha256_short12": "6f97920a0ea2", "bytes": 72567, "LF": 2043}
  ERR: {"path": "mykernel/include/uapi/asm-generic/errno-base.h", "commit_short12": "a039d9803ade", "blob_short12": "8705e60aee51", "sha256_short12": "14ba3fde1b5a", "bytes": 1665, "LF": 42}
  U8: {"path": "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "blob_short12": "101d49bbd30f", "sha256_short12": "e169e4f1c4f8", "bytes": 906, "LF": 41}
  UU8: {"path": "mykernel/include/uapi/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "blob_short12": "14802a5ae5f4", "sha256_short12": "99eec9bd74a3", "bytes": 874, "LF": 38}
  P03_OLD: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "caebeb9420c1", "blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "bytes": 10239, "LF": 117, "identity_windows": [{"range": [8, 8], "role_or_field": "drafted_by", "sha256_short12": "2d64ec166893"}]}
  FLAG_T: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "a039d9803ade", "blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "bytes": 2658, "LF": 84}
  PAN_T: {"path": "mykernel/debug/panic.c", "commit_short12": "a039d9803ade", "blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "bytes": 6472, "LF": 213}
  FLAG_H: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "e8e60cd19540", "blob_short12": "69f129d529fe", "sha256_short12": "fb42dce04a4a", "bytes": 2546, "LF": 78}
  PAN_H: {"path": "mykernel/debug/panic.c", "commit_short12": "e8e60cd19540", "blob_short12": "a66882bf491d", "sha256_short12": "45f2862ffa29", "bytes": 6476, "LF": 213}
  FLAG_M: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "265f8a5a04cd", "blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "bytes": 2658, "LF": 84}
  PAN_M: {"path": "mykernel/debug/panic.c", "commit_short12": "265f8a5a04cd", "blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "bytes": 6472, "LF": 213}
---

# 268 号合同　同一 ATA 状态字节的错误掩码与就绪返回

给定同一个状态字节，主错误掩码、兜底错误掩码和就绪检查分别返回什么？这组三个接口提供了区分错误类别、等待条件与特殊状态 FF 的依据。第 198 批把三种接口放在同一张普通值对照表上，保留返回类型和实际选中的分支。197 的输入是 IDENTIFY 字 206，输出为五个 SCT 布尔值。本批输入是一个状态字节，输出为两个无符号整数和一个有符号整数。[197 的输入与输出](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L390-L392) · [两种错误掩码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1810) · [就绪检查](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825)

对照 lead@5b549d906a7a 主线目录中 203 份编号合同，检索 ac_err_mask（含 __ac_err_mask）及 ata_check_ready，命中合同数为零。该批将三个定义作为一个工作包，以同字节的联合返回和逐位影响回答一个工程问题。[项目的工作包粒度及判断要求](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L45-L68)

## 本轮裁定与工作进度

197 作者 MYOS2-LEAD-002-CODEX-EXEC-57 的六件固定在 exec@cc6afad68774，合计 548,944 字节。唯一父 c1f4a50dcee0 的 2,506 个非树项按路径、模式、类型与对象逐项保留，新增六件后共有 2,512 项。本人核回其停笔收据及 G04 原证，上海时间 20:33:15 通过，原证 SHA-256 短 12 为 70708516cf16。PR17 的正式交付回执是发表时的原件。[197 成品索引](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L378-L388) · [EXEC-57 正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7698981335)

MYOS2-LEAD-002-CODEX-REVIEW-197 独立签署技术裁定 PASS_BOUNDED_SOURCE_MODEL 和正式裁定 RETURN_DOCUMENTATION。X15 已采纳。作者与独审 P6 各为 5/5/0。R196-01、02、03 已分别签闭，197 审后为 35 项文档已闭、5 项文档待补、47 项技术待证。本合同以 28,392 字节、150 行、SHA-256 短 12 为 f5bc8b5821d8 的具名原件为准。198 作者首次 G00 从实际发表的同轮裁定中取该段原字节，要求唯一匹配，再将下表的原件相对行转换为实际发表件物理行。X15 的采纳段及四席绑定在外层取。 [197 同轮裁定与具名原件](reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md)

| 197 独审原件内的内容 | 原件相对行 |
| --- | --- |
| 独审身份、实例及分工。旧作者身份、本人 G04 | 7–15、24–27 |
| 技术、正式裁定和两席 P6。审后状态 | 70–73、78–96 |
| 三条 R196 各自具名签闭 | 130、132、134 |
| 五条 R197 各自全 ID、原值、判闭要求 | 138、140、142、144、146 |
| 审后结账及末署 | 148、150 |

当前五批窗已完成 **1/5**，X15 已计 **6** 批。197 裁定、检查点和 268 由 X15 同轮串行发表，两项实际 G04 后才计 **2/5**、X15 累计 **7**。198 在当次回读后由 X15 另行绑定作者并取首次 G00。200 裁定与 271 合同均实际回读后才累计 5/5、X15 为 10，停在 201 作者派发前。历史设计数 C12=9、C13=1、X14=22。已完成的一批及其结束时点取自下列本机封账凭据。 [196 裁定与 267 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7698282868) · [五批节奏、分工及计数职责](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L592-L607)

## 五项待补的直接证据

本节“原笔”均出自 exec@cc6afad68774 的 197 成品。“267、196 采纳、196 检查点”均出自 lead@5b549d906a7a。P03 旧用途保留其实际引用版本 caebeb9420c1。每项保留完整历史 ID 前缀 CORE-KERNEL-ATA-SCT-CAPABILITIES-197::。198 作者补正后将五项分别登记为待独审。独审逐项给出全 ID、结论、支持行及本人署名。

### R197-01　六件的阶段和发表人实例

在 198 对应各件的补正入口核 197 同名职责文件的两个原用途，合计十二笔。每笔保存旧内容所在的文件、键、行、字段、原值、原目标及该目标实际支持的职责。阶段 2 的直接字段为 267 L19，X15 规范名、发表人 UUID 和客户端登记为 267 L14–16。原 author_scope 的文件及六件分工继续回到 L441–456，原 author_boundary 的阶段工作边界和交付职责回到 L464–466。两个用途各自能追到对应原行和新增的直接取值，且输出与原值相同，才满足本项。[X15 绑定及阶段字段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L19) · [原六件分工](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456) · [原操作边界](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466)

| 197 原件 | author_scope | author_boundary | 两笔的实际位置 |
| --- | ---: | ---: | --- |
| 索引 | 60 | 61 | [索引两行](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L60-L61) |
| 主表 | 37 | 38 | [主表两行](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L37-L38) |
| 事实 YAML | 33 | 34 | [事实件两行](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L33-L34) |
| DOT | 35 | 36 | [DOT 两行](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L35-L36) |
| 延期件 | 32 | 33 | [延期件两行](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L32-L33) |
| 证据件 | 36 | 37 | [证据件两行](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L36-L37) |

### R197-02　索引的三笔历史状态

| 197 索引原用途 | 独立判闭所需的核对 |
| --- | --- |
| L63 actual_contract | 复取原 data、267 L330–342 的概述及发表提交本身。D00 的 R196-01、02、03 按原顺序回到 267 L84–87。若逐字段转述原 data，再分别给出源码 pin、正式技术／文档裁定的原字段。[actual_contract 原笔](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L63) · [固定源码 pin](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19-L23) · [历史技术与正式裁定](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L56-L57) · [D00 三个短号](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L84-L87) · [原概述](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L330-L342) |
| L64 prior_adoption | 分别提取 196 作者 P6、独审 P6，各为 4/4/0，字段分别在采纳稿 L60、61。原目标 L78–86 保存独审说明和 X15 采纳。若转述原 D00、已闭或裁定，再取原头相应字段。[prior_adoption 原笔](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L64) · [两席 P6、裁定及两组事项](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L57-L72) · [原采纳段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L78-L86) |
| L68 actual_checkpoint | 分栏记发表时点和回读完成时点。原检查点 L74 为 PENDING_POST_PUBLICATION，L76–96 为发令入口和原说明，L100 写条件式 1/5。完成时点取本机下列封账凭据，交叉核发令评论 ID、同一提交与原导航。[actual_checkpoint 原笔](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L68) · [发表时的主线 G04 状态](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L73-L76) · [原检查点取数窗](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L76-L96) · [条件计数](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L99-L100) · [原导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7698286160) |

196 封账凭据以窗口内相对路径和 JSON 字段定位。198 自检记录完整私有指纹，成品可写凭据编号、短摘要和下列字段。逐项核状态、上海时间、同一提交、四 ref、三件实物和 1/5。公开发令评论记录发令时点。

| 凭据 | 窗口内路径 | SHA-256 短 12 | 直接字段及用途 |
| --- | --- | --- | --- |
| H1 | round-196/state.json | fa8e4f72bea1 | /lead_G04/status、/lead_G04/at、/lead_G04/commit、/lead_G04/comment_url、/successor/stage。完成的主线 G04 与接续状态。 |
| H2 | round-196/after-lead/verified.json | b1bd64d90ec3 | /at、/stage、/refs、/prs、/all_prior_discussion_equal。同次四 ref、讨论及回读时点。 |
| H3 | round-196/after-lead/objects/verified.json | 8cd31454ade7 | /commit、/files、/fixed_active_API_equal、/old_entries_frozen_or_explicit_append。相同提交、三件对象和原树。 |
| H4 | safe-point-after-196.json | 507c43740bf9 | /window、/completed、/rounds/0/readback_at、/current_designs/X15。五批范围、1 次完成和 X15 的 6。 |

第三笔据实重取 RELEASED_AND_READ_BACK、20:10:01 及 1/5。第一笔、第二笔、第三笔都能从自己的补正入口分字段重做，才满足 R197-02。

### R197-03　P6 规约和 197 实测

分别还原索引 L73 的 P03_P6 和证据 L77 的 measured_P6。两笔原 data 都写 5/5/0，原目标都去旧版协议 L55–65。给每笔各列两条出处，或将规约用途的 data 缩为 n、m、k 的定义及等式，再给该笔的实测独立入口。核人须在 197 六件重新计数，五处都在证据正文。逐块按 TAB、空行及 LF 比回固定 ata.h L781、785、789、793、797，再与 197 索引 L214 声明及独审原件 L72–73 对账。分别记录作者自报、重新计数、独审复核，各自归属。198 自己的四个合同引文在另一张账上。两笔均可独立复得五个声明、五次回源、零降级时满足本项。[旧索引 P6 原笔](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L73) · [旧证据 P6 原笔](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L77) · [原目标的规约和等式](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) · [197 作者自检字段](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L214) · [197 五个实际标签与引文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241) · [197 的五个固定定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L780-L798)

### R197-04　索引第 11 次和第 14 次链接

从 197 索引最终正文按 CommonMark 表格解析，以物理顺序找到第 11 次 L376 和第 14 次 L380，两次目标均为 evidence.md#L125-L130。原登记为 L256 与 L259，formal_sources 旧键在 L200。分别保存两次标签、目标、物理行和原登记。第 11 次承诺“五个源码短窗及独立图取数”，须在 **这一处** 给出五个引文窗和两图取数的直接入口。第 14 次只承诺“五个实际短窗”。允许分别链接原五窗、两份图的样例字段及正文，或者为合并标签设置确实含两类内容的目的地。验收从第 11 次复得 Q1–Q5、事实图和 DOT 各 T02/T08 的 10 笔，再从第 14 次复得五窗，按两次可见标签各自核验。其他位置的链接单独计。[formal_sources 旧定义](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L200) · [两次登记及附近顺序](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L256-L259) · [两个实际标签](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L374-L380) · [五个引文登记](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130) · [两图实际取数](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L122-L124) · [两图逐边样例正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L247-L279)

### R197-05　U197-01 的题域、实测和重开

197 延期件 L252 的旧 source_use 为 L40 的 new_gap_contract，旧目标 267 L342。自 U197-01 这一笔分出三个入口。premises 复取 267 L392 的 256 个无符号 16 位字，W206 可变、其余 255 字为零。known 回取 197 事实件 L79–86 中的两路定义、全域实测及 L110–142 的 32 类明细。reopen_when 回取旧原笔与 267 L342，保留相应分析权限、同设备和时点的 W206、配对装入对象、有关函数当次消费与返回的可追溯既有记录。重开条件、原 ID MyOS2:197:U197-01、原状态 needs_evidence 逐字核对。独审核到这三条各自的直接证据后签文档项 R197-05。技术项继续另账登记。[U197-01 的原字段](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L251-L252) · [旧来源键](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L40) · [旧技术项和重开条件](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L342) · [普通值题域](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L392) · [两路定义和全域实测](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L79-L86) · [32 类明细](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L110-L142)

## 198 的固定题域

输入为不可变的一个 u8 普通值 status，取十六进制 00 至 FF。输出顺序固定为 ac_err_mask、__ac_err_mask、ata_check_ready。每列保存 C 声明的类型和值。主掩码的位运算中间量、条件的真值、兜底函数消费的 unsigned int 掩码和就绪检查的 int 返回分栏。模型中用 tagged value 或独立 type/value 字段，让负数、零和正数的类型都可回读。[u8 别名及引入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L15) · [__u8 的声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L21) · [两个 unsigned int 的签名与完整定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1810) · [int 的签名与完整定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825)

状态位 BUSY、DRQ、ERR、DF 取自 ata.h 的具名枚举。AC_ERR_HSM、AC_ERR_DEV、AC_ERR_OTHER 分别取 libata.h 的具名枚举。ENODEV 的数值从 errno-base.h 的定义取，就绪函数体提供负号和判定。数字 0、1 以及哨兵 0xff 回各自使用的表达式。作者须找出让兜底结果超过一个字节的具名输入，从 AC_ERR_OTHER 的赋值和实际输出说明该列所需的整数表示。把源码注释的设备含义和普通值模型的已知范围分开记录。[状态位的实际赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173) · [完成错误枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L436-L446) · [ENODEV 赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25) · [主掩码优先次序与零值替换](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1810) · [就绪返回、哨兵及原注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825)

| ID | status（十六进制） | ID | status（十六进制） |
| --- | --- | --- | --- |
| S01 | 00 | S08 | 80 |
| S02 | 40 | S09 | 81 |
| S03 | 01 | S10 | 88 |
| S04 | 20 | S11 | A8 |
| S05 | 21 | S12 | 7F |
| S06 | 08 | S13 | FE |
| S07 | 09 | S14 | FF |

**两路重建。** A 按三个完整函数体的顺序，从状态位和返回常量的具名赋值取值，记录首个命中分支、遇到的中间量、未求值的后续判断、三个带类型返回。包装函数据 A 的主掩码处理。B 独立枚举八个 0/1 位，用位权加法重建字节，按互斥条件分区，直接为每个区给出三个带类型结果。区分全八位为一与同样带 BUSY 的其他输入。B 的判定、结果表及遍历独立于 A 的返回、分支函数、表和图。逐字比较两路各 256 个唯一字节、遗漏和重复、768 项带类型比较及差异。通过条件为遗漏、重复与逐项差异全为零，分类互斥且覆盖 256 个字节。任何差异均保留最小原字、两路结果和消费的定义，供独审重建。输出联合三元组的实际类别、各类计数和最小／最大原字。把端点代回两路。具名 14 案从两次独立结果中回填，解释 00/40、01/09、08/88、80/81、7F/FF、FE/FF 的具体分支差异。[错误分支及包装消费](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1810) · [就绪分支次序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825)

**一位变化。** 对每个位 j=0…7，将 j 位为零的每个原字与只把 j 位置一的相邻字配对。每位 128 对，合计 1,024 对，不计反向重复。逐位逐列记录返回值变化对数、未变化对数、最小变化见证对及两端返回值。没有变化记零和空见证。分别从 A、B 重取，三列的计数与分类、具名例、端点见证交叉核回。尤其检验孤立字节 FF 对每个位的影响。哪一列确有变化，由全域结果填写。结果可用于解释同一状态在就绪和错误两类接口下的不同含义。

**证据窗。** 下面四个窗均取自 libata.h 中列明符号的定义体。每窗单独一个 P2 正式标签、紧随一段逐字代码。同一符号的两个窗分别计数。函数签名、枚举赋值及 errno 数值另取上文各自原行。198 的预期为四个强制标签，实际 P6 以六件冻结后重新计数、从固定源码比对所得为准。

| 键 | libata.h 中的符号 | 原字节窗 | 字节/TAB/LF | SHA-256 短 12 |
| --- | --- | --- | --- | --- |
| Q1 | ac_err_mask | [L1797–1801](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1797-L1801) | 128/12/5 | 484aaa2f89df |
| Q2 | __ac_err_mask | [L1806–1809](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1806-L1809) | 99/9/4 | cdfa6e64d2c3 |
| Q3 | ata_check_ready | [L1817–1818](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1817-L1818) | 41/5/2 | 133986fb2e2a |
| Q4 | ata_check_ready | [L1821–1824](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1821-L1824) | 54/7/4 | c725633694cc |

## 两张判定图

事实 YAML 和 DOT 各保存一张独立可解析的有向图。每张图列 14 个节点和下表 13 条有向边。节点包括起点 status，判断 bq、ed、bz、ff，主掩码值 p_hsm、p_dev、p_zero，兜底结果 w_hsm、w_dev、w_other，就绪结果 ready_yes、ready_nodev、ready_wait。每个节点记 id、kind 和 label，结果节点另列接口、C 类型与整数值。每次把同一个字节送入主掩码和就绪判定两个入口。兜底消费主掩码。图中每条边记录 id、source、target、condition、case_ids、domain_count、evidence_keys。case_ids 按 S01…S14 顺序，只列实际经过该边的例。domain_count 是 256 个字节中经过该边的数量。

键 IN 取本合同实际发表件的题域与 14 个输入。A、W、R 取三个完整定义，SB 取四个状态位赋值，H、D、O 分别取对应错误枚举，ND 取 ENODEV 数值。各图独立登记键的提交、文件、实际物理行和用途。判断和返回表达式的取值落在函数定义，数值常量回到各自的定义。[A 主掩码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802) · [W 兜底掩码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810) · [R 就绪检查](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825) · [SB 状态位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173) · [H](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439) · [D](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438) · [O](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446) · [ND](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25)

| 边 | 有向端点 | 经过条件 | 有序键 |
| --- | --- | --- | --- |
| E01 | status → bq | 进入主掩码 | IN,A,SB |
| E02 | status → bz | 进入就绪判定 | IN,R,SB |
| E03 | bq → p_hsm | BUSY 或 DRQ 置位 | IN,A,SB,H |
| E04 | bq → ed | 两位均清零，进入 ERR/DF 判定 | IN,A,SB |
| E05 | ed → p_dev | ERR 或 DF 置位 | IN,A,SB,D |
| E06 | ed → p_zero | 两位均清零，返回字面量零 | IN,A,SB |
| E07 | p_hsm → w_hsm | 包装接收 HSM 值，保留该值 | IN,A,H,W |
| E08 | p_dev → w_dev | 包装接收 DEV 值，保留该值 | IN,A,D,W |
| E09 | p_zero → w_other | 包装接收零，取 OTHER | IN,A,W,O |
| E10 | bz → ready_yes | BUSY 清零 | IN,R,SB |
| E11 | bz → ff | BUSY 置位，进入整字节哨兵判定 | IN,R,SB |
| E12 | ff → ready_nodev | 字节等于 FF | IN,R,ND |
| E13 | ff → ready_wait | 字节不等于 FF | IN,R |

两图分别核 source 去重、target 去重、起点、零出度终点、分支互斥与覆盖、每边的全域计数、每一笔具名案的成员资格和键序。各图实际应有 8 个不同 source、13 个不同 target、1 个起点、6 个终点。status 的两条出边各有 256 次。主掩码的三个 p 节点向包装层传值，另六个结果节点是终点。独立重建每图全部 13×14 项具名案成员判断。固定两案 S07（09）和 S14（FF），证据件逐案分别取两份原图的 13 条边，记边行、两端节点、原输入、条件、是否经过、全域数、实际键序及目标，逐图对回主掩码、兜底、就绪三列。每图留 26 笔具名样例。先冻结两图，再从实物取两套 Blob 和 SHA-256 短 12、字节数、键表／节点／边物理行。DOT 只作文本解析。

## 六件交付与审阅

结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/`。每件含本件作者、实际 UUID、客户端型号与档位、后台认证、发表职责、日期时区、阶段、状态、实际使用的版本/字段和待证。历史来源以单件原署及其物理行核人。本次实测以本次原始值和计数核数。版本可在各件登记一次，以键引用。每个主张在使用处保留能够取得该值的入口。纯导航以真实可见标签说明去向。同一 URL 的不同标签按各自承诺验收。复合陈述把字段拆到直接证据，当前数值、旧版用途和规约各自注明。公开文件中的短摘要统一为 12 位。[逐件署名和整件实测规则](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L454-L456) · [取证与事实纪律](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/conventions.md#L50-L56)

| 文件 | 内容和独立验收入口 |
| --- | --- |
| MANIFEST.md | 版本和实际 G00、三组金丝雀、启动原句、P1、实测 P6 与五件实物摘要。列六件导航，完成本件两笔 R197-01、R197-02 三笔、R197-03 的索引笔、R197-04 两次链接及五项补正入口。最后冻结。 |
| kernel-ata-status-returns.md | 三接口、14 案、重要对照、联合分类及逐位影响。每项汇总能从本组逐案/全域细表和运算定义复得。本件两笔 R197-01。 |
| facts-and-boundaries.yaml | 两路算法、原输入、带类型输出、分支标签、全域类别／遗漏／差异、单个位的配对统计与见证、第一张图。本件两笔 R197-01。列可独立重造全部 256 行及 1,024 对的参数和明细或确定性表示。 |
| kernel-ata-status-returns-paths.dot | 第二张图，保留完整节点、边、消耗的题值与键目标。本件两笔 R197-01。 |
| deferred-findings.yaml | 保留 197 审后 35/5/47。逐 ID 记录原状态、出处与物理行、当前处置、重开条件。32 项旧文档闭项保留，另三条 R196 分别引用 197 独审原件的签闭行。五条 R197 分别登记。46 条早先技术待证与 U197-01 各保留。本件两笔 R197-01 及 R197-05。 |
| evidence.md | 四个正式引文、冻结双图的原字节及两案逐边取数，本件两笔 R197-01、R197-03 的证据笔。区别 197 历史五窗与 198 本批四窗，普通值实测、设备注释和署名彼此可定位。 |

新增技术待证 MyOS2:198:U198-01。普通状态字节和三种静态返回的题域以本合同为依据，已知结果取 198 事实件最终实测。具体设备、时点、所用状态字节、配对的装入对象以及实际涉及的入口及其返回，须有可关联的既有记录及相应分析权限才重开。各接口的实际消费分别记，未观测的入口可保留未知。预计 198 作者冻结时为 35 项文档已闭、5 项待独审、48 项技术待证。分别保存 197 作者冻结 32/3/47、197 独审 35/5/47 和 198 作者账的来源，不代后继独审签闭。[197 作者原冻结账](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L140-L144) · [旧文档逐项记录](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L167-L203) · [技术待证逐项记录](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L204-L252) · [197 具名签闭及新事项原件](reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md)

使用带表格的 CommonMark 解析冻结后全部三个 Markdown 正文与实际物理行，逐次核对标签和目标，含重复 URL 与标签内的方括号。来源表按实际使用范围去重，正文每次用途仍可独立核实。若多个原值来自不同地方，分别列行或同一记录内给字段到源的对应。证据件及主表从各图最终字节分别取数。索引从五件最终字节重取摘要。独审从源和上述成品重建结果，分开签五项补正、技术裁定、正式裁定及审后 D00。[物理行、来源和冻结后解析](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L454-L456)

## 派单、发表和读回

198 作者经 X15 绑定后本人实读 16 项项目规则，含工作令 L1–610，MyOS2 现行采用的 MA 1.1-r10.359 共用 01–14、16 全文及接收配套，Mne 指定局部和本人实际材料，逐项留读账。作者取首次 G00，读取 268 的实际 lead 提交、同轮 197 采纳及具名独审、检查点和 exec@cc6afad68774 六件。亲核四条完整 ref 与提交树、PR16/17 正文和顶评/评审/行评到空页，唯一任务发令和原导航，单写权、本人绑定交付标记零命中、空结果目录、该 exec 唯一预期父与原 2,512 个非树项。独审回避参与本合同设计与成果撰写的实例。[角色分工与独立接收](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L607) · [首次 G00、停笔和交回](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466)

本次设计于上海时间 20:52:20–20:52:39 用 GitHub GET 核四条完整 ref 和提交树、267 同轮三件及 197 六件的固定与活动 Contents、API Blob。PR16 开启、Ready，顶评/评审/行评为 34/1/0。PR17 开启、Draft，为 396/30/0，各类翻到空页。time@a039d9803ade 与历史 source-master@e8e60cd19540 的两条金丝雀各在本版出现一次、交叉零次。实时 direct master@265f8a5a04cd 的这两个 Blob 与 time 相同。实时排他检验条件未成立，完整分支 ref 与 commit/tree 分别立账。[time 编译选项原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32) · [time panic 原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 master 选项](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32) · [历史 master panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [实时 master 选项](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32) · [实时 master panic](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) · [PR16](https://github.com/08822407d/MyOS2/pull/16) · [PR17](https://github.com/08822407d/MyOS2/pull/17)

本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。受限可读闸门包括 P9.1 的 P1、P9.2/13 的四个原窗、P9.3/4 的版本和行段、P9.5 的六件实数、P9.6 的来源、P9.7 的历史配对与实时条件、P9.8 的启动原句和读取渠道、P9.11 的运行措辞。其余按产出形态逐项登记适用性。完整本地 P9、项目程序和脚本、预处理、编译链接、Graphviz、VM、设备 I/O、安全测试及项目运行保持 NOT_RUN。每个席位可在本机核固定文本、原始字节及普通值。[P2 锚点](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) · [P6 规约](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) · [P9 条目](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L93) · [启动原句](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/conventions.md#L6)

G01–G03 完成后，作者只交冻结六件、自检及交回单。X15 核原树、唯一父、内容和回执后单写发表。暂态写入先查实际效果并按 63 有限重试。作者复取本人原稿、固定及活动 Contents、API Blob、两 PR 讨论和唯一作者回执，完成本人 G04 后交 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。X15 随后绑定独审。198 作者和独审均待绑定，客户端路线分别为 Sol / max 和 Astra / max，后台身份 UNATTESTED。主线按席位和窗口记用量。[暂态写入及核回](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L79) · [停笔、独审、同轮发令和计数](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L594-L607)

设计签署人 MYOS2-LEAD-002-CODEX-DESIGN-198，实例 01a27499-595b-7190-b282-b4f669ccf7f4，客户端登记 gpt-6.2-astra / max。协调发表人 MYOS2-A-X15，实例 01a26a95-55c4-74d2-9dcc-b5e70c61629d，客户端登记 gpt-6.3-astra / ultra。后台认证 UNATTESTED。
