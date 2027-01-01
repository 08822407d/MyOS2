---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-SCT-CAPABILITIES-197
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码、正式 266 同轮三件、196 六件和已采纳独审原件、本人 GitHub GET、普通值题设
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-197
designer_task_id: 01a27467-d280-7f42-915c-a6733f6b876f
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
lead_design_base_short12: caebeb9420c1
exec_parent_short12: c1f4a50dcee0
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: 196 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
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
completed_at_design_freeze: 0/5
after_196_and_267_G04: 1/5
stop_before_author: 201
historical_design_counts:
  C12: 9
  C13: 1
  X14: 22
  X15_at_design_freeze: 5
  X15_after_196_and_267_G04: 6
  X15_after_200_and_271_G04: 10
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-56
reviewed_author_task_id: 01a27445-b137-75a0-a88b-cd1e3ae3071f
reviewed_author_model_per_owner: gpt-6.2-sol / max
reviewed_author_G04: PASS
reviewed_author_G04_at: '2026-12-14T19:38:46+08:00'
reviewed_author_proof_sha256_short12: 5854ff73847a
adopted_196_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_196_formal: RETURN_DOCUMENTATION
adopted_reviewer: MYOS2-LEAD-002-CODEX-REVIEW-196
adopted_reviewer_task_id: 01a27459-d5c3-7740-8624-20601ec38321
adopted_review_sha256_short12: 480d6a22d0da
adopted_review_original:
  relative_to_contract: reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
  bytes: 35120
  lines: 232
  identity:
  - 8
  - 14
  decision_and_ledger:
  - 87
  - 101
  R195_01_signed: 177
  R195_02_signed: 187
  R196_01:
  - 202
  - 224
  R196_02: 226
  R196_03: 228
  ledger: 230
  signature: 232
  G00: 据实际发表对象以字节定位嵌入原件，分别核 X15 采纳和签署。
closed_in_196:
- R195-01
- R195-02
D00:
- R196-01
- R196-02
- R196-03
after_196_review:
  closed_documents: 32
  open_documents: 3
  technical_deferred: 46
prospective_technical_item: MyOS2:197:U197-01
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/
six:
- MANIFEST.md
- kernel-ata-sct-capabilities.md
- facts-and-boundaries.yaml
- kernel-ata-sct-capabilities-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md
read_channel: mixed
read_channel_detail: 本人直接读取固定 Git、规范及具名原件，同时以 GitHub GET 核当时 ref、commit/tree 标识、固定 Contents、两 PR 与全分页。
personal_guidance_readback:
  project_documents: 16
  work_order_physical_range:
  - 1
  - 610
  all_entries: 28
  common_guidance: MyOS2 采用 1.1-r10.359，共用 01–14、16 全文和接收配套。
  Mne: 任务局部接收、交接和登记原文。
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
- agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/stddef.h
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
- R196-01、R196-02、R196-03 的 197 作者补正待独审分别判闭。
- 46 条继承技术待证按原全 ID、状态及重开条件留账。
- 同一设备时点的 W206、配对装入对象及实际消费和返回需既有记录和相应权限。
input_versions:
  P00: {"path": "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "ddc6117ded77", "sha256_short12": "199d80aca4e3", "bytes": 90690, "LF": 610, "identity": [{"lines": [6, 7], "field": "YAML 头制作者和 Owner 所报型号", "sha256_short12": "b7748e27ea48"}, {"lines": [8, 11], "field": "YAML 头署名来源和适用范围", "sha256_short12": "aee425e92353"}, {"lines": [30, 30], "field": "原工作令 drafted_by", "sha256_short12": "d0d3542ddcd7"}, {"lines": [610, 610], "field": "第 31 条设计与发表归属", "sha256_short12": "66944dd5601e"}]}
  P01: {"path": "agent-workspace/README.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "1deef3891013", "sha256_short12": "3eacc59b473a", "bytes": 4893, "LF": 52, "identity": [{"lines": [7, 7], "field": "created_by", "sha256_short12": "878e667ce533"}]}
  P02: {"path": "agent-workspace/conventions.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "ca21465d1319", "sha256_short12": "78cf52c177ed", "bytes": 6041, "LF": 63, "identity": [], "identity_note": "L15–23 是示例头。此件只取实际公约条文和模板身份。"}
  P03: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "bytes": 10239, "LF": 117, "identity": [{"lines": [8, 8], "field": "drafted_by", "sha256_short12": "2d64ec166893"}]}
  P04: {"path": "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "4d22d565ab9e", "sha256_short12": "87611ad53e68", "bytes": 9294, "LF": 108, "identity": [{"lines": [5, 7], "field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "bdf6b54fda2f"}]}
  P05: {"path": "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "a0156f00594d", "sha256_short12": "9fbdaf9a174b", "bytes": 3542, "LF": 41, "identity": [{"lines": [5, 6], "field": "对话名、produced_by", "sha256_short12": "e3a01e05815e"}]}
  P06: {"path": "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "9a8b0d039cef", "sha256_short12": "3c4665950f27", "bytes": 3392, "LF": 45, "identity": [{"lines": [5, 7], "field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "ab8885f4fbc6"}]}
  P07: {"path": "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "2dd70d822b3b", "sha256_short12": "a60f26834a71", "bytes": 6281, "LF": 79, "identity": [{"lines": [6, 10], "field": "对话名、unknown 制作者、Owner 所报型号", "sha256_short12": "5678a15b4b99"}]}
  P08: {"path": "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "3b92828411e5", "sha256_short12": "4170527390d2", "bytes": 6476, "LF": 68, "identity": [{"lines": [6, 8], "field": "制作者、Owner 所报型号、对话名", "sha256_short12": "4234c18afb0d"}]}
  P09: {"path": "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "ae8f04daa248", "sha256_short12": "e2f8e1ad062d", "bytes": 4821, "LF": 58, "identity": [{"lines": [5, 7], "field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "da6fcee738af"}]}
  P10: {"path": "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "c84b0e04c524", "sha256_short12": "256e51a561a5", "bytes": 5479, "LF": 65, "identity": [{"lines": [5, 7], "field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "fce8a26c1144"}]}
  P11: {"path": "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "a66d24912f6f", "sha256_short12": "94610f2cbccc", "bytes": 7060, "LF": 68, "identity": [{"lines": [5, 7], "field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "7c712ad83c33"}]}
  P12: {"path": "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "9ad1f8667620", "sha256_short12": "b48ecd092860", "bytes": 15159, "LF": 140, "identity": [{"lines": [6, 8], "field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "5ebdb26f305d"}]}
  P13: {"path": "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "5f2b12f75534", "sha256_short12": "078c013e797e", "bytes": 4714, "LF": 59, "identity": [{"lines": [5, 6], "field": "对话名、produced_by", "sha256_short12": "2633002f3e27"}]}
  P14: {"path": "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "56dddd4d796d", "sha256_short12": "15df133f06ce", "bytes": 10466, "LF": 67, "identity": [{"lines": [5, 9], "field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "ab8508d8a6d8"}]}
  P15: {"path": "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "968a986742bb", "sha256_short12": "5663f6a293fe", "bytes": 14981, "LF": 122, "identity": [{"lines": [5, 9], "field": "对话名、制作者和 Owner 型号字段", "sha256_short12": "452a41061f7e"}]}
  C266: {"path": "agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "85bdc52dde25", "sha256_short12": "0d010adaba78", "bytes": 89896, "LF": 514, "identity": [{"lines": [7, 16], "field": "设计署名、实例和协调发表", "sha256_short12": "30db4f0fc8d2"}]}
  R195: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "38d8dbf8de5a", "sha256_short12": "589288f04086", "bytes": 38115, "LF": 310, "identity": [{"lines": [5, 10], "field": "X15 发表及配置", "sha256_short12": "f11a61d6380c"}, {"lines": [29, 37], "field": "协调实例", "sha256_short12": "812b0d9c52e3"}, {"lines": [94, 101], "field": "嵌入的独审身份、实例与发表职责", "sha256_short12": "79fc8489f100"}]}
  K195: {"path": "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "11b9e4d511dd", "sha256_short12": "26af32dcb071", "bytes": 9085, "LF": 151, "identity": [{"lines": [5, 10], "field": "X15 发表及配置", "sha256_short12": "f11a61d6380c"}, {"lines": [30, 36], "field": "协调实例", "sha256_short12": "1e3d93f8f0ec"}]}
  M: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md", "commit_short12": "c1f4a50dcee0", "git_blob_short12": "35c2557ae324", "sha256_short12": "1994cfde93f5", "bytes": 42022, "LF": 190, "identity": [{"lines": [8, 16], "field": "作者、实例、可见配置、认证状态及协调发表", "sha256_short12": "b2dbf96fb644"}]}
  T: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md", "commit_short12": "c1f4a50dcee0", "git_blob_short12": "018c86ab62ab", "sha256_short12": "310fcba3ffe3", "bytes": 87142, "LF": 274, "identity": [{"lines": [8, 16], "field": "作者、实例、可见配置、认证状态及协调发表", "sha256_short12": "b2dbf96fb644"}]}
  F: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml", "commit_short12": "c1f4a50dcee0", "git_blob_short12": "c0b81d4f79a9", "sha256_short12": "b92d852b4487", "bytes": 64920, "LF": 252, "identity": [{"lines": [7, 15], "field": "作者、实例、可见配置、认证状态及协调发表", "sha256_short12": "b2dbf96fb644"}]}
  G: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot", "commit_short12": "c1f4a50dcee0", "git_blob_short12": "28dfa7e5cb99", "sha256_short12": "e4a208515e5f", "bytes": 16411, "LF": 87, "identity": [{"lines": [9, 17], "field": "作者、实例、可见配置、认证状态及协调发表", "sha256_short12": "b2dbf96fb644"}]}
  D: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml", "commit_short12": "c1f4a50dcee0", "git_blob_short12": "6a73a3eb70f8", "sha256_short12": "b2bebf2b1a83", "bytes": 68588, "LF": 175, "identity": [{"lines": [7, 15], "field": "作者、实例、可见配置、认证状态及协调发表", "sha256_short12": "b2dbf96fb644"}]}
  E: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md", "commit_short12": "c1f4a50dcee0", "git_blob_short12": "743acf778689", "sha256_short12": "2665529b4754", "bytes": 68365, "LF": 252, "identity": [{"lines": [8, 16], "field": "作者、实例、可见配置、认证状态及协调发表", "sha256_short12": "b2dbf96fb644"}]}
  T195: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md", "commit_short12": "5609a30d6b6b", "git_blob_short12": "f38e0c75adce", "sha256_short12": "1b612798526c", "bytes": 64627, "LF": 503, "identity": [{"lines": [7, 14], "field": "195 作者、实例、配置及发表", "sha256_short12": "a3d0cbeb21ad"}]}
  ATA: {"path": "mykernel/include/linux/drivers/ata.h", "commit_short12": "a039d9803ade", "git_blob_short12": "3914125da6b4", "sha256_short12": "5a395f378934", "bytes": 35708, "LF": 1117, "identity": [{"lines": [4, 5], "field": "原件著作权行", "sha256_short12": "c00fe77461c1"}]}
  U16: {"path": "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "git_blob_short12": "101d49bbd30f", "sha256_short12": "e169e4f1c4f8", "bytes": 906, "LF": 41, "identity": [], "identity_note": "固定源码类型／常量声明，按提交和 Blob 识别。"}
  UU: {"path": "mykernel/include/uapi/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "git_blob_short12": "14802a5ae5f4", "sha256_short12": "99eec9bd74a3", "bytes": 874, "LF": 38, "identity": [], "identity_note": "固定源码类型／常量声明，按提交和 Blob 识别。"}
  BOOL: {"path": "mykernel/include/linux/kernel/types.h", "commit_short12": "a039d9803ade", "git_blob_short12": "ef531baa8317", "sha256_short12": "455ddf978d1c", "bytes": 6524, "LF": 240, "identity": [], "identity_note": "固定源码类型／常量声明，按提交和 Blob 识别。"}
  TF: {"path": "mykernel/include/linux/kernel/stddef.h", "commit_short12": "a039d9803ade", "git_blob_short12": "73e39f650fb0", "sha256_short12": "9095ea85270e", "bytes": 3449, "LF": 99, "identity": [], "identity_note": "固定源码类型／常量声明，按提交和 Blob 识别。"}
  FLAGS_t: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "a039d9803ade", "git_blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "bytes": 2658, "LF": 84, "identity": []}
  PANIC_t: {"path": "mykernel/debug/panic.c", "commit_short12": "a039d9803ade", "git_blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "bytes": 6472, "LF": 213, "identity": [{"lines": [5, 5], "field": "原件著作权行", "sha256_short12": "e034d9b92725"}]}
  FLAGS_h: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "e8e60cd19540", "git_blob_short12": "69f129d529fe", "sha256_short12": "fb42dce04a4a", "bytes": 2546, "LF": 78, "identity": []}
  PANIC_h: {"path": "mykernel/debug/panic.c", "commit_short12": "e8e60cd19540", "git_blob_short12": "a66882bf491d", "sha256_short12": "45f2862ffa29", "bytes": 6476, "LF": 213, "identity": [{"lines": [5, 5], "field": "原件著作权行", "sha256_short12": "e034d9b92725"}]}
  FLAGS_d: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "265f8a5a04cd", "git_blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "bytes": 2658, "LF": 84, "identity": []}
  PANIC_d: {"path": "mykernel/debug/panic.c", "commit_short12": "265f8a5a04cd", "git_blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "bytes": 6472, "LF": 213, "identity": [{"lines": [5, 5], "field": "原件著作权行", "sha256_short12": "e034d9b92725"}]}
source_uses:
  U01: {"source": "ATA", "lines": [768, 798], "field": "W206 注释和五个函数定义", "excerpt_sha256_short12": "cce8dd7a3989", "sites": [332]}
  U02: {"source": "P06", "lines": [24, 42], "field": "裁定与后继发令同轮的项目约定", "excerpt_sha256_short12": "5597a0163dd9", "sites": [334]}
  U03: {"source": "C266", "lines": [7, 16], "field": "266 的设计、实例和发表人", "excerpt_sha256_short12": "30db4f0fc8d2", "sites": [338]}
  U04: {"source": "K195", "lines": [98, 112], "field": "旧窗收束和 196 发令标记", "excerpt_sha256_short12": "b09ed55e1dcf", "sites": [338]}
  U05: {"source": "M", "lines": [156, 167], "field": "196 六件索引与五件摘要", "excerpt_sha256_short12": "e26bb957b44c", "sites": [338]}
  U06: {"source": "F", "lines": [164, 219], "field": "196 三组八案及各自汇总", "excerpt_sha256_short12": "5a3716efdf61", "sites": [340]}
  U07: {"source": "G", "lines": [71, 85], "field": "196 DOT 的节点与有向边", "excerpt_sha256_short12": "a424eb2df7b4", "sites": [340]}
  U08: {"source": "E", "lines": [164, 210], "field": "196 四个源窗和引文", "excerpt_sha256_short12": "c72d334188c3", "sites": [340]}
  U09: {"source": "M", "lines": [190, 190], "field": "196 作者 P6 实测行", "excerpt_sha256_short12": "146efa5307b4", "sites": [340]}
  U10: {"source": "D", "lines": [90, 94], "field": "196 作者的 D00 与冻结账数", "excerpt_sha256_short12": "4eb69cb36df2", "sites": [342]}
  U11: {"source": "D", "lines": [95, 124], "field": "30 条已有文档闭项", "excerpt_sha256_short12": "007bffcb51af", "sites": [342]}
  U12: {"source": "D", "lines": [125, 127], "field": "作者处的两条 R195 历史状态", "excerpt_sha256_short12": "a05ebfcea260", "sites": [342]}
  U13: {"source": "D", "lines": [128, 173], "field": "45 条继承技术待证", "excerpt_sha256_short12": "12d2981fc831", "sites": [342]}
  U14: {"source": "D", "lines": [174, 175], "field": "U196-01 的原记录和重开条件", "excerpt_sha256_short12": "9855d37183af", "sites": [342]}
  U15: {"source": "P04", "lines": [30, 75], "field": "延期登记和接续规则", "excerpt_sha256_short12": "5125dcc66fe7", "sites": [342]}
  U16: {"source": "M", "lines": [41, 55], "field": "MANIFEST 的 15 个身份入口", "excerpt_sha256_short12": "1a2a9d82acc8", "sites": [348]}
  U17: {"source": "D", "lines": [33, 33], "field": "延期件 P04 的旧身份行登记", "excerpt_sha256_short12": "134bff52e3af", "sites": [348]}
  U18: {"source": "E", "lines": [34, 34], "field": "证据件 P03 的旧身份行登记", "excerpt_sha256_short12": "4f0c8db12596", "sites": [348]}
  U19: {"source": "M", "lines": [41, 41], "field": "MANIFEST L41", "excerpt_sha256_short12": "4f0c8db12596", "sites": [352]}
  U20: {"source": "P03", "lines": [8, 8], "field": "drafted_by，L8", "excerpt_sha256_short12": "2d64ec166893", "sites": [352, 368]}
  U21: {"source": "M", "lines": [42, 42], "field": "MANIFEST L42", "excerpt_sha256_short12": "7655a66ac817", "sites": [353]}
  U22: {"source": "P00", "lines": [6, 7], "field": "produced_by、model_per_owner，L6–7", "excerpt_sha256_short12": "b7748e27ea48", "sites": [353]}
  U23: {"source": "M", "lines": [43, 43], "field": "MANIFEST L43", "excerpt_sha256_short12": "fbf4f688e549", "sites": [354]}
  U24: {"source": "P01", "lines": [7, 7], "field": "created_by，L7", "excerpt_sha256_short12": "878e667ce533", "sites": [354]}
  U25: {"source": "M", "lines": [44, 44], "field": "MANIFEST L44", "excerpt_sha256_short12": "134bff52e3af", "sites": [355]}
  U26: {"source": "P04", "lines": [5, 7], "field": "conversation_display_name、produced_by、model_per_owner，L5–7", "excerpt_sha256_short12": "bdf6b54fda2f", "sites": [355, 367]}
  U27: {"source": "M", "lines": [45, 45], "field": "MANIFEST L45", "excerpt_sha256_short12": "86768435d55d", "sites": [356]}
  U28: {"source": "P05", "lines": [5, 6], "field": "conversation_display_name、produced_by，L5–6", "excerpt_sha256_short12": "e3a01e05815e", "sites": [356]}
  U29: {"source": "M", "lines": [46, 46], "field": "MANIFEST L46", "excerpt_sha256_short12": "22a2046ed475", "sites": [357]}
  U30: {"source": "P06", "lines": [5, 7], "field": "conversation_display_name、produced_by、model_per_owner，L5–7", "excerpt_sha256_short12": "ab8885f4fbc6", "sites": [357]}
  U31: {"source": "M", "lines": [47, 47], "field": "MANIFEST L47", "excerpt_sha256_short12": "2028029bab0a", "sites": [358]}
  U32: {"source": "P07", "lines": [6, 10], "field": "conversation_display_name、produced_by、model_per_owner，L6–10", "excerpt_sha256_short12": "5678a15b4b99", "sites": [358]}
  U33: {"source": "M", "lines": [48, 48], "field": "MANIFEST L48", "excerpt_sha256_short12": "4a91d06f88b1", "sites": [359]}
  U34: {"source": "P08", "lines": [6, 8], "field": "produced_by、model_per_owner、conversation_display_name，L6–8", "excerpt_sha256_short12": "4234c18afb0d", "sites": [359]}
  U35: {"source": "M", "lines": [49, 49], "field": "MANIFEST L49", "excerpt_sha256_short12": "c35a40fa5c52", "sites": [360]}
  U36: {"source": "P09", "lines": [5, 7], "field": "conversation_display_name、produced_by、model_per_owner，L5–7", "excerpt_sha256_short12": "da6fcee738af", "sites": [360]}
  U37: {"source": "M", "lines": [50, 50], "field": "MANIFEST L50", "excerpt_sha256_short12": "dba7afff99dd", "sites": [361]}
  U38: {"source": "P10", "lines": [5, 7], "field": "conversation_display_name、produced_by、model_per_owner，L5–7", "excerpt_sha256_short12": "fce8a26c1144", "sites": [361]}
  U39: {"source": "M", "lines": [51, 51], "field": "MANIFEST L51", "excerpt_sha256_short12": "7b2a780e9c65", "sites": [362]}
  U40: {"source": "P11", "lines": [5, 7], "field": "conversation_display_name、produced_by、model_per_owner，L5–7", "excerpt_sha256_short12": "7c712ad83c33", "sites": [362]}
  U41: {"source": "M", "lines": [52, 52], "field": "MANIFEST L52", "excerpt_sha256_short12": "c3dc61d3225d", "sites": [363]}
  U42: {"source": "P12", "lines": [6, 8], "field": "conversation_display_name、produced_by、model_per_owner，L6–8", "excerpt_sha256_short12": "5ebdb26f305d", "sites": [363]}
  U43: {"source": "M", "lines": [53, 53], "field": "MANIFEST L53", "excerpt_sha256_short12": "7829c8f0ee5b", "sites": [364]}
  U44: {"source": "P13", "lines": [5, 6], "field": "conversation_display_name、produced_by，L5–6", "excerpt_sha256_short12": "2633002f3e27", "sites": [364]}
  U45: {"source": "M", "lines": [54, 54], "field": "MANIFEST L54", "excerpt_sha256_short12": "d63a92e2937d", "sites": [365]}
  U46: {"source": "P14", "lines": [5, 9], "field": "conversation_display_name、produced_by、model_per_owner，L5–9", "excerpt_sha256_short12": "ab8508d8a6d8", "sites": [365]}
  U47: {"source": "M", "lines": [55, 55], "field": "MANIFEST L55", "excerpt_sha256_short12": "0c46583c4429", "sites": [366]}
  U48: {"source": "P15", "lines": [5, 9], "field": "conversation_display_name、produced_by、model_per_owner，L5–9", "excerpt_sha256_short12": "452a41061f7e", "sites": [366]}
  U49: {"source": "D", "lines": [33, 33], "field": "延期件 L33", "excerpt_sha256_short12": "134bff52e3af", "sites": [367]}
  U50: {"source": "E", "lines": [34, 34], "field": "证据件 L34", "excerpt_sha256_short12": "4f0c8db12596", "sites": [368]}
  U51: {"source": "P00", "lines": [6, 11], "field": "工作令 YAML 头的型号出处和适用范围", "excerpt_sha256_short12": "1555d6229511", "sites": [370]}
  U52: {"source": "P00", "lines": [30, 30], "field": "原工作令 drafted_by", "excerpt_sha256_short12": "d0d3542ddcd7", "sites": [370]}
  U53: {"source": "P00", "lines": [610, 610], "field": "第 31 条起草与发表署名", "excerpt_sha256_short12": "66944dd5601e", "sites": [370]}
  U54: {"source": "P02", "lines": [13, 23], "field": "公约的示例头和占位字段", "excerpt_sha256_short12": "4f099be1c587", "sites": [370]}
  U55: {"source": "D", "lines": [57, 57], "field": "adopted_closures 的原值及单目标", "excerpt_sha256_short12": "81355a092d7a", "sites": [374]}
  U56: {"source": "R195", "lines": [67, 69], "field": "采纳头的闭项短号", "excerpt_sha256_short12": "e83e4018cec5", "sites": [374]}
  U57: {"source": "R195", "lines": [282, 282], "field": "具名签闭 R194-01 的全 ID", "excerpt_sha256_short12": "9535d25af3c0", "sites": [374]}
  U58: {"source": "R195", "lines": [284, 284], "field": "具名签闭 R194-02 的全 ID", "excerpt_sha256_short12": "38873d288ad0", "sites": [374]}
  U59: {"source": "R195", "lines": [94, 101], "field": "两条历史签闭原件的署名与实例", "excerpt_sha256_short12": "79fc8489f100", "sites": [374]}
  U60: {"source": "D", "lines": [61, 62], "field": "196 延期件的两笔原行索引", "excerpt_sha256_short12": "25211c6a10f8", "sites": [374]}
  U61: {"source": "D", "lines": [123, 124], "field": "196 延期件已闭历史两项", "excerpt_sha256_short12": "4efd93d2f393", "sites": [374]}
  U62: {"source": "T", "lines": [182, 182], "field": "body_108 原用途、范围及目标", "excerpt_sha256_short12": "cd75282c5d53", "sites": [380]}
  U63: {"source": "T", "lines": [272, 272], "field": "正文给出的三笔补正导航", "excerpt_sha256_short12": "dea4176f8b6d", "sites": [380]}
  U64: {"source": "T195", "lines": [68, 68], "field": "OR，L68", "excerpt_sha256_short12": "d55db5f10d76", "sites": [384]}
  U65: {"source": "ATA", "lines": [749, 751], "field": "两个具名索引的掩码比较、短路或与真返回", "excerpt_sha256_short12": "86f82d734a84", "sites": [384]}
  U66: {"source": "T", "lines": [184, 184], "field": "M195_68，L184", "excerpt_sha256_short12": "4d3858a68b3e", "sites": [384]}
  U67: {"source": "ATA", "lines": [86, 86], "field": "W119 枚举赋值", "excerpt_sha256_short12": "d1cc3e20eeef", "sites": [384, 385]}
  U68: {"source": "ATA", "lines": [87, 87], "field": "W120 枚举赋值", "excerpt_sha256_short12": "71d322a4f148", "sites": [384, 386]}
  U69: {"source": "T195", "lines": [72, 72], "field": "supported_definition，L72", "excerpt_sha256_short12": "13909dfcf0dc", "sites": [385]}
  U70: {"source": "ATA", "lines": [756, 760], "field": "支持函数的签名、守卫与末项", "excerpt_sha256_short12": "6bce9a96ae08", "sites": [385]}
  U71: {"source": "T", "lines": [185, 185], "field": "M195_72，L185", "excerpt_sha256_short12": "4b2ac087de19", "sites": [385]}
  U72: {"source": "ATA", "lines": [77, 77], "field": "W86 枚举赋值", "excerpt_sha256_short12": "ef42e907216e", "sites": [385, 386]}
  U73: {"source": "T195", "lines": [73, 73], "field": "enabled_definition，L73", "excerpt_sha256_short12": "22c647331ae8", "sites": [386]}
  U74: {"source": "ATA", "lines": [762, 766], "field": "启用函数的签名、守卫与末项", "excerpt_sha256_short12": "5f9902c1dd47", "sites": [386]}
  U75: {"source": "T", "lines": [186, 186], "field": "M195_73，L186", "excerpt_sha256_short12": "b23b675fe5e0", "sites": [386]}
  U76: {"source": "ATA", "lines": [39, 39], "field": "256 字的枚举", "excerpt_sha256_short12": "403488f3820e", "sites": [392]}
  U77: {"source": "ATA", "lines": [95, 95], "field": "字 206 的枚举赋值", "excerpt_sha256_short12": "8b8573b51f7c", "sites": [392, 439]}
  U78: {"source": "U16", "lines": [11, 17], "field": "u16 的 __u16 别名及引入", "excerpt_sha256_short12": "07fa311185cf", "sites": [392]}
  U79: {"source": "UU", "lines": [24, 24], "field": "__u16 的 unsigned short 声明", "excerpt_sha256_short12": "d1c87cffe432", "sites": [392]}
  U80: {"source": "BOOL", "lines": [46, 46], "field": "bool 的 _Bool 声明", "excerpt_sha256_short12": "476d2340cfe1", "sites": [392]}
  U81: {"source": "TF", "lines": [10, 13], "field": "内核头中 false 和 true 的值", "excerpt_sha256_short12": "8109d8ef436b", "sites": [392]}
  U82: {"source": "ATA", "lines": [780, 782], "field": "ata_id_sct_data_tables 定义和签名", "excerpt_sha256_short12": "89871cab986a", "sites": [396]}
  U83: {"source": "ATA", "lines": [781, 781], "field": "Q1 返回式 L781", "excerpt_sha256_short12": "44f9680ffec7", "sites": [396]}
  U84: {"source": "ATA", "lines": [784, 786], "field": "ata_id_sct_features_ctrl 定义和签名", "excerpt_sha256_short12": "33c58f70ce27", "sites": [397]}
  U85: {"source": "ATA", "lines": [785, 785], "field": "Q2 返回式 L785", "excerpt_sha256_short12": "934261c05224", "sites": [397]}
  U86: {"source": "ATA", "lines": [788, 790], "field": "ata_id_sct_error_recovery_ctrl 定义和签名", "excerpt_sha256_short12": "3df0a52b5dd8", "sites": [398]}
  U87: {"source": "ATA", "lines": [789, 789], "field": "Q3 返回式 L789", "excerpt_sha256_short12": "c649dc17a226", "sites": [398]}
  U88: {"source": "ATA", "lines": [792, 794], "field": "ata_id_sct_long_sector_access 定义和签名", "excerpt_sha256_short12": "2b13fb4f30a8", "sites": [399]}
  U89: {"source": "ATA", "lines": [793, 793], "field": "Q4 返回式 L793", "excerpt_sha256_short12": "068fdc5b29ea", "sites": [399]}
  U90: {"source": "ATA", "lines": [796, 798], "field": "ata_id_sct_supported 定义和签名", "excerpt_sha256_short12": "3001955bac65", "sites": [400]}
  U91: {"source": "ATA", "lines": [797, 797], "field": "Q5 返回式 L797", "excerpt_sha256_short12": "6485ccc607e9", "sites": [400]}
  U92: {"source": "ATA", "lines": [770, 778], "field": "字 206 原注释中各位的名称", "excerpt_sha256_short12": "d7f7237f133f", "sites": [402, 419, 421]}
  U93: {"source": "P03", "lines": [22, 32], "field": "P2 定义体内引文与强制锚点", "excerpt_sha256_short12": "9b2b2a2f6711", "sites": [402]}
  U94: {"source": "P03", "lines": [55, 65], "field": "P6 冻结后实测核数", "excerpt_sha256_short12": "f3b00d9d6555", "sites": [402]}
  U95: {"source": "ATA", "lines": [780, 798], "field": "五个函数的签名、取位及返回形式", "excerpt_sha256_short12": "6ebeeaa437da", "sites": [421, 429]}
  U96: {"source": "C266", "lines": [438, 459], "field": "266 的 W76/W78 题域与查重口径", "excerpt_sha256_short12": "e693a7ac568d", "sites": [425]}
  U97: {"source": "P08", "lines": [39, 55], "field": "工程增量与批量的项目原则", "excerpt_sha256_short12": "a9bd6cb7a9e5", "sites": [425]}
  U98: {"source": "C266", "lines": [472, 483], "field": "两图各自的键与冻结后从两图取数", "excerpt_sha256_short12": "0c9246bfa678", "sites": [439]}
  U99: {"source": "C266", "lines": [498, 498], "field": "逐件署名和按用途取证", "excerpt_sha256_short12": "b1953c247f6b", "sites": [454]}
  U100: {"source": "P02", "lines": [50, 56], "field": "出处、物理行和事实标注", "excerpt_sha256_short12": "d14ede40a160", "sites": [454]}
  U101: {"source": "C266", "lines": [500, 500], "field": "冻结后实际解析正文与实物", "excerpt_sha256_short12": "fe1bad1dfd2a", "sites": [456]}
  U102: {"source": "P02", "lines": [25, 30], "field": "矩阵、双图和冻结交付格式", "excerpt_sha256_short12": "277058315a12", "sites": [456]}
  U103: {"source": "FLAGS_t", "lines": [32, 32], "field": "time 的 flags 原句", "excerpt_sha256_short12": "eaff0a1510e6", "sites": [460]}
  U104: {"source": "PANIC_t", "lines": [79, 79], "field": "time 的 panic 原句", "excerpt_sha256_short12": "fbc05cdd7f27", "sites": [460]}
  U105: {"source": "FLAGS_h", "lines": [32, 32], "field": "历史 master 的 flags 原句", "excerpt_sha256_short12": "7d1829eaf4fa", "sites": [460]}
  U106: {"source": "PANIC_h", "lines": [79, 79], "field": "历史 master 的 panic 原句", "excerpt_sha256_short12": "274d8814828a", "sites": [460]}
  U107: {"source": "FLAGS_d", "lines": [32, 32], "field": "实时 master 的 flags 原句", "excerpt_sha256_short12": "eaff0a1510e6", "sites": [460]}
  U108: {"source": "PANIC_d", "lines": [79, 79], "field": "实时 master 的 panic 原句", "excerpt_sha256_short12": "fbc05cdd7f27", "sites": [460]}
  U109: {"source": "P00", "lines": [592, 608], "field": "分工、单写、计数及五批停点", "excerpt_sha256_short12": "d86a70d6a7eb", "sites": [462, 464, 466]}
  U110: {"source": "C266", "lines": [510, 512], "field": "本人 G00、发表后 G04 和工作边界", "excerpt_sha256_short12": "fa806cedc926", "sites": [464]}
  U111: {"source": "P02", "lines": [6, 6], "field": "公约启动检查词的实际原句", "excerpt_sha256_short12": "35a326e1d050", "sites": [466]}
  U112: {"source": "P03", "lines": [77, 89], "field": "本地 P9 各机械闸门", "excerpt_sha256_short12": "0d50431b7408", "sites": [466]}
  U113: {"source": "P07", "lines": [40, 79], "field": "暂态写入后的读回和有限重试", "excerpt_sha256_short12": "35b0166b5fe3", "sites": [466]}
publication_inputs:
  R1: {"label": "196 同轮具名裁定与 X15 采纳", "target": "reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md", "sites": [334, 340, 388]}
  R2: {"label": "EXEC-56 唯一正式回执", "target": "https://github.com/08822407d/MyOS2/pull/17#issuecomment-7697481314", "sites": [338, 462]}
  R3: {"label": "PR16", "target": "https://github.com/08822407d/MyOS2/pull/16", "sites": [460]}
  R4: {"label": "PR17", "target": "https://github.com/08822407d/MyOS2/pull/17", "sites": [460]}
  R5: {"label": "旧窗 196 发令和五批暂停原回执", "target": "https://github.com/08822407d/MyOS2/pull/17#issuecomment-7675439713", "sites": [462]}
---

# 267 号合同　ATA 识别字 206 的 SCT 能力读数

给定一个 ATA IDENTIFY 字 206，内核头文件中的五个函数分别返回什么？总支持位为零时，各子功能仍由哪些位决定？第 197 批要给出从原字到五个布尔结果的映射，说明哪些不同原字具有相同的五项读数。工程用途是解释同一识别字的多种能力报告。结论限于固定定义和普通数值，设备的实际报告另立待证项。[W206 注释和五个函数定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L768-L798)

196 已有具名裁定。源码模型通过，三处文档出处待补。197 作者应从下面三个独立入口写补正，判闭由其后独审签署。X15 是本窗唯一协调、采纳和发表人。当前完成 **0/5**，196 裁定与本合同同轮发表且均完成 G04 后才计 **1/5**，X15 累计设计数由 5 至 6。197 作者待该次回读后由 X15 单独绑定。[196 同轮具名裁定与 X15 采纳](reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md) · [裁定与后继发令同轮的项目约定](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L24-L42)

## 原件与交接

本席复取 lead@caebeb9420c1 的 266、195 主审和检查点，exec@c1f4a50dcee0 的 196 六件。EXEC-56 的原稿共 347,448 字节。其唯一父 5609a30d6b6b 的 2,500 个非树项逐项保留，新增六件。作者本人于上海时间 2026-12-14 19:38:46 完成 G04 并停笔，原证 SHA-256 短 12 为 5854ff73847a。[266 的设计、实例和发表人](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L7-L16) · [旧窗收束和 196 发令标记](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md#L98-L112) · [196 六件索引与五件摘要](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L156-L167) · [EXEC-56 唯一正式回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7697481314)

审阅者为 MYOS2-LEAD-002-CODEX-REVIEW-196，实例 01a27459-d5c3-7740-8624-20601ec38321。X15 采纳其技术裁定 PASS_BOUNDED_SOURCE_MODEL、正式裁定 RETURN_DOCUMENTATION。作者及独审 P6 均为 4/4/0。八案的 80 项同值同类型，两个旧文档项 R195-01、R195-02 分别签闭。197 作者首次 G00 从 267 实际发表提交定位同轮主审的 X15 采纳段，再以独审原件的 35,120 字节、232 行和 SHA-256 短 12 480d6a22d0da 截取嵌入原件。原件相对行 8–14 是署名、实例和配置，87–101 是复核、裁定、未闭项和账数，177、187 是两条旧项签闭，202–224、226、228 是三项补正，230 结账，232 具名。将原件相对行映到实际发表文件物理行。[196 三组八案及各自汇总](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml#L164-L219) · [196 DOT 的节点与有向边](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot#L71-L85) · [196 四个源窗和引文](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L164-L210) · [196 作者 P6 实测行](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L190) · [196 同轮具名裁定与 X15 采纳](reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md)

196 作者冻结账为 30 项文档已闭、2 项待审、46 项技术待证。197 起始账采用 196 审后 **32/3/46**。保留原件逐 ID 的状态、出处和重开条件。30 个旧闭项及随后签闭的两个 R195 分列，三项 R196 的作者处置写“已补正，待独审”。每条原有技术待证按原 ID 承接，其中 45 条继承、1 条是 MyOS2:196:U196-01。197 新增 MyOS2:197:U197-01，重开须具有同一设备和时点的 W206、可与固定源码配对的实际装入对象、各有关函数当次消费与返回的既有记录，并注明相应分析权限。按本合同的普通值范围，预计 197 作者冻结账为 **32/3/47**。[196 作者的 D00 与冻结账数](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L90-L94) · [30 条已有文档闭项](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L95-L124) · [作者处的两条 R195 历史状态](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L125-L127) · [45 条继承技术待证](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L128-L173) · [U196-01 的原记录和重开条件](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L174-L175) · [延期登记和接续规则](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L30-L75)

## 三项出处补正

### R196-01　十七笔规范身份登记

完整 ID 为 CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01。以 196 MANIFEST 的 15 笔、延期件 P04 与证据件 P03 为各自入口，在 197 同名文件分别作 15、1、1 笔补正。每笔用自己的源键和原行，回取 196 原登记里的路径、版本、旧 identity_lines 和身份说明，读取它指向的原规范 L1，再逐字段登记同一固定规范的实际署名原行、原值和取数范围。用“各件原行＋源键”区别同名项。下面的旧键与署名列均来自各自原件。[MANIFEST 的 15 个身份入口](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L41-L55) · [延期件 P04 的旧身份行登记](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L33) · [证据件 P03 的旧身份行登记](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L34)

| 196 成品和原登记 | 规范键 | 原件署名字段与取数行 |
| --- | --- | --- |
| [MANIFEST L41](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L41) | P03 | [drafted_by，L8](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L8) |
| [MANIFEST L42](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L42) | P00 | [produced_by、model_per_owner，L6–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L6-L7) |
| [MANIFEST L43](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L43) | P01 | [created_by，L7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/README.md#L7) |
| [MANIFEST L44](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L44) | P04 | [conversation_display_name、produced_by、model_per_owner，L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L5-L7) |
| [MANIFEST L45](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L45) | P05 | [conversation_display_name、produced_by，L5–6](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md#L5-L6) |
| [MANIFEST L46](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L46) | P06 | [conversation_display_name、produced_by、model_per_owner，L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L5-L7) |
| [MANIFEST L47](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L47) | P07 | [conversation_display_name、produced_by、model_per_owner，L6–10](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L6-L10) |
| [MANIFEST L48](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L48) | P08 | [produced_by、model_per_owner、conversation_display_name，L6–8](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L6-L8) |
| [MANIFEST L49](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L49) | P09 | [conversation_display_name、produced_by、model_per_owner，L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md#L5-L7) |
| [MANIFEST L50](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L50) | P10 | [conversation_display_name、produced_by、model_per_owner，L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md#L5-L7) |
| [MANIFEST L51](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L51) | P11 | [conversation_display_name、produced_by、model_per_owner，L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md#L5-L7) |
| [MANIFEST L52](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L52) | P12 | [conversation_display_name、produced_by、model_per_owner，L6–8](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md#L6-L8) |
| [MANIFEST L53](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L53) | P13 | [conversation_display_name、produced_by，L5–6](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L5-L6) |
| [MANIFEST L54](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L54) | P14 | [conversation_display_name、produced_by、model_per_owner，L5–9](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md#L5-L9) |
| [MANIFEST L55](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L55) | P15 | [conversation_display_name、produced_by、model_per_owner，L5–9](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md#L5-L9) |
| [延期件 L33](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L33) | P04 | [conversation_display_name、produced_by、model_per_owner，L5–7](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L5-L7) |
| [证据件 L34](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L34) | P03 | [drafted_by，L8](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L8) |

判闭条件为独审从 17 个新入口逐笔重建。15 个不同规范各自可回取，P03、P04 的两份使用分别计数，14 笔旧 L1 是 YAML 起始符，3 笔是标题。P07 的 produced_by 原值为 unknown，对话名与 Owner 所报型号分字段记录。P00 L6–7 限 YAML 头与补充登记，其原工作令起草人和第 31 条设计、发表另有明示行。P02 是格式模板，按模板在本件实际用途登记。原规范没有实例字段时如实记缺省。三件补正都能从各自入口取得原值、范围和实际身份后，独审方可签闭这一全 ID。[工作令 YAML 头的型号出处和适用范围](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L6-L11) · [原工作令 drafted_by](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L30) · [第 31 条起草与发表署名](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L610) · [公约的示例头和占位字段](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/conventions.md#L13-L23)

### R196-02　采纳短号及历史签闭

完整 ID 为 CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02。197 延期件单设一笔，入口是 196 延期件 L57 的 adopted_closures，核其原 data 两条全 ID、单个原 URL 及实际去向。原 URL 落到 195 发表裁定 L67–69，只取 closed_items 与两个短号。另由 195 裁定 L282 和 L284 分别取 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 CLOSED、CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 CLOSED，并取该原件具名署名。196 延期件 L61、62 与 L123、124 可作旁证。[adopted_closures 的原值及单目标](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L57) · [采纳头的闭项短号](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L67-L69) · [具名签闭 R194-01 的全 ID](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L282) · [具名签闭 R194-02 的全 ID](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L284) · [两条历史签闭原件的署名与实例](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L94-L101) · [196 延期件的两笔原行索引](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L61-L62) · [196 延期件已闭历史两项](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L123-L124)

独审从这一笔补正分别取“短号列表”“第一条独审全 ID 及签闭”“第二条独审全 ID 及签闭”，核对三组直接出处的顺序、原值和身份。各自固定行能支持本组所称字段，且该笔覆盖两条签闭，才能单独签闭 R196-02。

### R196-03　主表旧用途及其三笔新补正

完整 ID 为 CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03。197 主表在一处指回 196 主表 L182 的 body_108，保存其旧 field、data、单一 target 和目标实际所含三条用途。196 L272 是正文导航。此处把三条旧用途与三条 196 补正并排列出，各自的一组直接目标分别取原用途、旧定义、196 新登记和所用枚举。[body_108 原用途、范围及目标](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L182) · [正文给出的三笔补正导航](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L272)

| 195 原用途 | 旧 URL 的定义内容 | 196 补正和新登记所取字号 |
| --- | --- | --- |
| [OR，L68](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L68) | [两个具名索引的掩码比较、短路或与真返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) | [M195_68，L184](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L184) · [W119 枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [W120 枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| [supported_definition，L72](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L72) | [支持函数的签名、守卫与末项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) | [M195_72，L185](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L185) · [W86 枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77) · [W119 枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) |
| [enabled_definition，L73](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L73) | [启用函数的签名、守卫与末项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) | [M195_73，L186](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L186) · [W86 枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77) · [W120 枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |

独审从主表这一笔走完三行，核对旧键 OR、supported_definition、enabled_definition 的实际字段与函数窗，以及 M195_68、M195_72、M195_73 的 new_direct_uses、amended_word_sources。OR 的额外取数按 W119、W120 排序，支持一行按 W86、W119，启用一行按 W86、W120。旧用途、三笔新用途及各自所称数字和函数行均可从本笔直达，才签闭 R196-03。R195-01 的历史签闭引用 196 独审原件相对行 177，依原裁定保留。[196 同轮具名裁定与 X15 采纳](reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md)

## 197 的固定题域

输入是 256 个不可变的无符号 16 位普通值。W206 是题字，其他 255 字固定为零。五个返回位次依次记为 tables、features、recovery、long_sector、support。Q1 至 Q5 的函数名、返回类型、具名取字和位号在下表分别定位。表中英文短名是本合同的列键。字 206 来自 ATA_ID_SCT_CMD_XPORT 的枚举赋值，字数、u16 别名、unsigned short 声明、bool 别名与真值枚举分别向原处取数。[256 字的枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39) · [字 206 的枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95) · [u16 的 __u16 别名及引入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17) · [__u16 的 unsigned short 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L24) · [bool 的 _Bool 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) · [内核头中 false 和 true 的值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/stddef.h#L10-L13)

| 列 | 固定符号及签名 | 位 | 函数体内正式引文窗 | 原字节/TAB/LF | SHA-256 短 12 |
| --- | --- | ---: | --- | ---: | --- |
| tables | [ata_id_sct_data_tables 定义和签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L780-L782) | 5 | [Q1 返回式 L781](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L781) | 61/2/1 | `44f9680ffec7` |
| features | [ata_id_sct_features_ctrl 定义和签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L784-L786) | 4 | [Q2 返回式 L785](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L785) | 61/2/1 | `934261c05224` |
| recovery | [ata_id_sct_error_recovery_ctrl 定义和签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L788-L790) | 3 | [Q3 返回式 L789](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L789) | 61/2/1 | `c649dc17a226` |
| long_sector | [ata_id_sct_long_sector_access 定义和签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L792-L794) | 1 | [Q4 返回式 L793](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L793) | 61/2/1 | `068fdc5b29ea` |
| support | [ata_id_sct_supported 定义和签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L796-L798) | 0 | [Q5 返回式 L797](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L797) | 61/2/1 | `6485ccc607e9` |

各窗只以该函数体内的返回式为正式 P2 引文。证据件五个正式标签后紧跟原窗逐字代码块，保留 TAB 和末 LF。具体字号向枚举行取，功能名和注释中的位义向 W206 位说明取，类型向签名及类型原件取。本合同的设计 P6 为 0/0/0，作者和独审另按实际六件标签和引文重数。[字 206 原注释中各位的名称](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L770-L778) · [P2 定义体内引文与强制锚点](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) · [P6 冻结后实测核数](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65)

| 案号 | W206 四位十六进制 |
| --- | --- |
| T01 | `0000` |
| T02 | `0001` |
| T03 | `0002` |
| T04 | `0004` |
| T05 | `0008` |
| T06 | `0010` |
| T07 | `0020` |
| T08 | `003A` |
| T09 | `003B` |
| T10 | `003F` |
| T11 | `FFFF` |
| T12 | `FFC4` |

T01 是零值。T02–T07 各只置低六位中的一位。T08 与 T09 只改总支持位，T09 与 T10 只改注释中的 Write Same 位，T10 与 T11 只改高位。T01 与 T12 的差异组合了 Write Same 位与高位。作者说明每组对照怎样影响五个返回，并将位 2 的注释与五个选定实现所读位分别登记。全一字也按五个函数各自定义求值。记录位 0 为零而其他选定位为一的题例，以及仅位 0 为一的题例。[字 206 原注释中各位的名称](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L770-L778)

**A 路**从五个原返回式分别读取字和掩码，每个 seed 保留五个整数掩码结果和条件运算符转换为函数返回类型后的五个 YAML 布尔值。用同样五个定义对所有普通 W206 值遍历，顺次从 0 至 65535。**B 路**从五个有名功能与注释的位号对应关系独立生成五位布尔向量，将五位的值放在相应十六进制字位。其余 11 个自由位按升序分配到位 2、6…15，把这些位的所有赋值与五位向量组合，按原字建立查找。B 用整数除法、余数与位权加法，不抄 A 的掩码表、计算列或计数。逐原字比较五个布尔类型和值，另核 B 的原字覆盖数、重号和缺号。验收按 65,536 个不同原字、327,680 项带类型比较计，五位向量应有 32 类，每类有 2,048 个不同原字。位图解释依据五个具名返回，注释只提供独立映射的字段说明。[五个函数的签名、取位及返回形式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L780-L798) · [字 206 原注释中各位的名称](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L770-L778)

**交付口径。** 12 个题例各记录输入、A 的五个整数掩码、A 与 B 的五项布尔返回及类别码。类别码按上述列序从高到低排列，即权重 16、8、4、2、1。这是交付编码。事实件的题例字段用 id、w206_hex、a_masks、a_flags、b_flags、code，三个五元组均服从上述列序。每个类别一行，分类字段用 code、flags、count_A、min_A、max_A、count_B、min_B、max_B。计数和码为整数，题字与分类端点用引号包住的四位大写十六进制。按类别码排序，逐行核两路的计数与端点，报告两路各自的类数、总数、逐原字比较数和不一致数。独审重新从题域和源窗生成两套映射，检查每个原字唯一归类，回取每类两端确实给该五元组。结论注明总支持位与子功能的实际依赖关系、可被五个读数区分的位和读数相同的输入类。固定结果只需 12 行案例和各类计数表。公共正文给出代表例、关键对照和机读表入口，私有自检保存全域复核方法与计数。

设计查重的三个集合为 lead@caebeb9420c1 的 agent-workspace/lead/MYOS2-LEAD-002/、exec@c1f4a50dcee0 的 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 和 time@a039d9803ade 的 mykernel/。按 .md/.yaml/.dot 取前两者计 824/3/0 和 602/393/188，按 .c/.h 取后者计 205/632。按五个完整函数名取区分大小写的 ASCII 词界，每个词每物理行计一次，历史两组各为 0/0/0/0/0，固定源码组为 1/1/1/1/1，分别落在上表的函数定义行。196 的 W76/W78 有效性和八案为本轮前置研究。197 的产物回答 W206 的全部普通输入对应哪些五功能读数，以及相同读数覆盖哪些输入。[266 的 W76/W78 题域与查重口径](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L438-L459) · [工程增量与批量的项目原则](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L39-L55)

## 双图与取数

事实 YAML 和 DOT 各自保存一张输入依赖图。节点有 id、label、kind，w206 是一个输入，五个返回节点是 tables、features、recovery、long_sector 和 support。下表五对有向端点各出现一次，source 去重 1 个，target 去重 5 个。五个结果节点也各是终点。每条边有 id、source、target、bit、return_symbol、true_case_ids、evidence_keys。true_case_ids 按 T01–T12 原序只列该边返回真的题例。输入字与布尔返回是不同字段。两图的键都在本件解析到自己的取数目标。[五个函数的签名、取位及返回形式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L780-L798)

| 有向边 | 位 | 有序证据键 |
| --- | ---: | --- |
| w206 → tables | 5 | INPUT, N206, Q1 |
| w206 → features | 4 | INPUT, N206, Q2 |
| w206 → recovery | 3 | INPUT, N206, Q3 |
| w206 → long_sector | 1 | INPUT, N206, Q4 |
| w206 → support | 0 | INPUT, N206, Q5 |

INPUT 在 **267 实际发表提交**的输入表定位，N206 指枚举，Q1…Q5 各指本合同所列完整函数定义，含签名和原返回式。证据件另把正式引文准确收窄到所列单行。两图均用直接链接或可解析键取得每次消费的题值、数字字号和实际表达式。先冻结事实件与 DOT，再从其两份原字节各自取 Git Blob、SHA-256 短 12、字节数、键表行、节点行及边行。从 T02 与 T08 各自的原输入重取两图五条边的真实端点、位、函数、成员资格和键序，分别核该案五项输出。两案总计每图 10 次边取数。各图独立验证所有题例的 true_case_ids，两个具名样例在证据件给出可逐边读回的记录。[字 206 的枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95) · [两图各自的键与冻结后从两图取数](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L472-L483)

## 六件与提交顺序

预定结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/`。分工如下。

| 文件 | 交付及直接验收入口 |
| --- | --- |
| MANIFEST.md | 导航到题例、全域分类与计数、双图、三条补正。登记本件 15 笔旧规范身份和本人实际 G00、P1/P6、金丝雀、启动检查词，冻结时回取其余五件的实际 Blob、SHA-256 短 12 和字节数。 |
| kernel-ata-sct-capabilities.md | 描述五个函数、12 个题值的返回及成组对照，连接分类表与结论所用各行。在一处落实 R196-03 的三个旧／新用途与直接来源。 |
| facts-and-boundaries.yaml | 保存 12 个实际题值与两路带类型结果、分类表和全域对比统计，另存双图之一。每个汇总有本组明细或可复算的题域、取数、类型和参数。 |
| kernel-ata-sct-capabilities-paths.dot | 按上述字段保存第二份有向图，给出本件直接消费的题值和源码位置。 |
| deferred-findings.yaml | 每个历史全 ID 的原状态、原物理行、当前处置及重开条件，三条 R196 的独立判闭入口。本件补 P04，同时从 L57 的原用途独立落实 R196-02。登记 U197-01 的既有证据条件。 |
| evidence.md | 收五个正式原窗、本件 P03 补正、两图实际字节与字段行，并分别保留 T02、T08 在每图每边的核对。 |

每件签本件作者、真实实例、可见型号和档位、后台认证、发表职责、日期时区、阶段、读入版本、证据类别、状态及待证。对有署名的实际来源，记录其自身的真实字段和对应物理行，区分设计、作者、独审、采纳、发表、Owner 报告值与历史原件未记录值。对源码按固定提交、路径、Blob 和行段定位，署名仅按原件性质记载。登记每笔用途实际主张的字段、原值及其各自来源。重复读同一原件可复用版本键。每次对外引用的用途仍须可回到它自己的取数行。[逐件署名和按用途取证](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L498) · [出处、物理行和事实标注](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/conventions.md#L50-L56)

独审按六件冻结字节检验。分别重读 YAML 与 DOT 的字段、各组汇总下的逐案数据和完备题域。以支持表格的 CommonMark 解析三个 Markdown 完整正文，核物理位置、每次链接的标签及目标。同 URL 多次出现分别核，含内层方括号的标签按实际解析处理。证据、主表等全部直接消费入口可从自己的成品重取，索引最后冻结。旧项的作者补正与独审签闭分别归属。独审核清三项后分别署结论，另列技术裁定、正式裁定及当时 D00。[冻结后实际解析正文与实物](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L500) · [矩阵、双图和冻结交付格式](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/conventions.md#L25-L30)

## 发表与工作窗

设计冻结时 196 的 exec 已 G04，196 主线裁定及 267 的 lead G04 待办。固定内核基线 time@a039d9803ade，历史 source-master@e8e60cd19540 仅用于配对金丝雀。两个历史摘录在各自分支单次出现、在另一侧零次。实时 direct master@265f8a5a04cd 的两处 Blob 与 time 相同，实时 P9.7 排他条件未成立。身份以完整 ref 和 commit/tree 对应关系区分。本人于上海时间 19:58:37–19:58:50 只读 GitHub，核回四个 ref 与提交树、266 同轮三件和 196 六件的固定 Contents。PR16 开启且 Ready，顶评/评审/行评 33/1/0，PR17 开启且 Draft，394/30/0，三类均翻到空页。[time 的 flags 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32) · [time 的 panic 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 master 的 flags 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32) · [历史 master 的 panic 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [实时 master 的 flags 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32) · [实时 master 的 panic 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) · [PR16](https://github.com/08822407d/MyOS2/pull/16) · [PR17](https://github.com/08822407d/MyOS2/pull/17)

当前授权涵盖 196–200 五批。历史设计数 C12=9、C13=1、X14=22。旧窗 196 TASK_RELEASE 与 FIVE_BATCH_HOLD 在历史原回执各命中一次，196 作者的正式交付也有独立原回执。Owner 直接恢复后的本窗计数另记。本次 197 只发布合同，作者、独审均待绑定。X15 同轮串行发表 196 采纳与独审原件、检查点和本合同，两项实际 G04 后进入 197 作者派单。200 裁定及 201 合同均实际回读，才累计本窗 5/5 和 X15 设计总数 10，停在 201 作者派单前。[旧窗 196 发令和五批暂停原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7675439713) · [EXEC-56 唯一正式回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7697481314) · [分工、单写、计数及五批停点](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L592-L608)

197 实际派单后，作者本人实读 16 项 MyOS2 现行规范、工作令第 1–610 行、MyOS2 正式采用的 MA 1.1-r10.359 共用 01–14、16 全文和配套、Mne 指定局部及本人材料，留独立读账。G00 复取四完整 ref 与提交树、两 PR 正文及三类讨论到空页、实际唯一 267 发令和原导航、单写权、本人绑定交付标记零命中，按实际发表提交重取同轮三件及 196 六件。核 exec 预期唯一父为 c1f4a50dcee0、原 2,506 项非树完整、197 结果路径空。X15 绑定 Sol / max 作者，另派回避本合同设计和撰写的 Astra / max 独审。各席实填所见配置和 UNATTESTED。后继作者的预期回执仅列于发令交回单零命中项，首次 G00 以实际绑定为准。[分工、单写、计数及五批停点](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L592-L608) · [本人 G00、发表后 G04 和工作边界](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L510-L512)

按 P1–P13 交付，阶段 2 只用固定文本、原始字节和自建普通值检查。全量本地 P9、项目程序、项目脚本、预处理与编译链接、Graphviz、VM、设备 I/O、安全测试及运行均记 NOT_RUN。G01–G03 后作者先交冻结稿和自检，X15 核唯一父、旧树、六件范围及回执后单写发表。写入暂态按 63 先核实际效果再作有限重试。作者从原稿、固定与活动 Contents、API Blob、两 PR 完整讨论、唯一正式回执做本人 G04，交 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。X15 核收后交独审，令牌及额度由协调席按轮与窗口实记。[公约启动检查词的实际原句](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/conventions.md#L6) · [本地 P9 各机械闸门](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L89) · [暂态写入后的读回和有限重试](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L79) · [分工、单写、计数及五批停点](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L592-L608)

设计签署人 MYOS2-LEAD-002-CODEX-DESIGN-197，实例 01a27467-d280-7f42-915c-a6733f6b876f，可见 gpt-6.2-astra / max。协调发表人 MYOS2-A-X15，实例 01a26a95-55c4-74d2-9dcc-b5e70c61629d，可见 gpt-6.3-astra / ultra。后台认证 UNATTESTED。
