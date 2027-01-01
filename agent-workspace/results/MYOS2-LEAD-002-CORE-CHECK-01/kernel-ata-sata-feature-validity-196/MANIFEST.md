---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196"
record_type: "bounded_source_model_manifest"
evidence_class: "固定源码与仓库对象、普通值复算、文档补正"
role: "author"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-56"
author_task_id: "01a27445-b137-75a0-a88b-cd1e3ae3071f"
produced_by: "gpt-6.2-sol"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
publication_assignment: "MYOS2-A-X15"
coordinator_task_id: "01a26a95-55c4-74d2-9dcc-b5e70c61629d"
date: "2026-12-14"
date_timezone: "Asia/Shanghai"
phase: 2
base_snapshot: "time（分支名，短码 a039d9803ade）"
source_pin_short12: "a039d9803ade"
status: "final"
mainline_acceptance: "PENDING"
post_publication_G04: "PENDING_X15_PUBLICATION"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R195-01 的十四笔字号补正与 R195-02 的历史图计数补正均待具名独审分别裁定。", "同一设备及同一时点的 IDENTIFY 两字、装入对象或实际展开处、取值顺序与结果仍待证。其他技术待证的完整 ID 和重开条件见延期件。"]
read_channel: "mixed"
read_channel_detail: "本人 G00 只读 GitHub 响应、固定仓库提交和原始文本、私有普通值复算"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
branch_canary_quotes: {"time": {"flags": "\t-m64 -mcmodel=kernel -fverbose-asm \\", "panic": "\tthis_cpu = smp_processor_id();"}, "historical": {"flags": "\t-m64 -mcmodel=large -fverbose-asm \\", "panic": "\tthis_cpu = raw_smp_processor_id();"}, "direct": {"flags": "\t-m64 -mcmodel=kernel -fverbose-asm \\", "panic": "\tthis_cpu = smp_processor_id();"}}
live_P9_7: "NOT_MET_TIME_AND_DIRECT_MASTER_BLOBS_EQUAL"
self_check: {"verified_claims": 4, "quotes_reconfirmed": 4, "downgraded_to_inferred": 0}
write_retry_log: "not_needed"
guidance_readback: {"project_documents": 16, "work_order_lines": [1, 610], "personal_entries": 28, "MA": "MyOS2 正式采用 1.1-r10.359 的 01–14、16 全文及接收配套", "Mne": "只取接收、交接正确性和命名的任务局部"}
G00: {"initial_capture": "2026-12-14T19:18:41+08:00", "status": "PASS", "prs_16_issue_review_inline": [33, 1, 0], "prs_17_issue_review_inline": [393, 30, 0], "unique_release": 7675439713, "result_directory_empty": true, "publisher_lock_free": true, "author_delivery_marker_count": 0}
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md", "agent-workspace/conventions.md", "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "agent-workspace/README.md", "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md", "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md", "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md", "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md", "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md", "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md", "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md", "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md", "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md", "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md", "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md", "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md", "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md", "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md", "mykernel/scripts/options_flags.cmake", "mykernel/debug/panic.c", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/facts-and-boundaries.yaml", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity-paths.dot", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md"]
input_versions:
  C266: {"path": "agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "85bdc52dde25", "sha256_short12": "0d010adaba78", "bytes": 89896, "LF": 514, "identity_lines": [7, 16], "identity_fields": "266 具名设计者、实例、可见配置和发表职责", "identity_excerpt_sha256_short12": "30db4f0fc8d2"}
  P02: {"path": "agent-workspace/conventions.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "ca21465d1319", "sha256_short12": "78cf52c177ed", "bytes": 6041, "LF": 63, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "1f211dcb3018"}
  P03: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "bytes": 10239, "LF": 117, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "530765f620e6"}
  P00: {"path": "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "ddc6117ded77", "sha256_short12": "199d80aca4e3", "bytes": 90690, "LF": 610, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P01: {"path": "agent-workspace/README.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "1deef3891013", "sha256_short12": "3eacc59b473a", "bytes": 4893, "LF": 52, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "b110a7607ddd"}
  P04: {"path": "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "4d22d565ab9e", "sha256_short12": "87611ad53e68", "bytes": 9294, "LF": 108, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P05: {"path": "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "a0156f00594d", "sha256_short12": "9fbdaf9a174b", "bytes": 3542, "LF": 41, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P06: {"path": "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "9a8b0d039cef", "sha256_short12": "3c4665950f27", "bytes": 3392, "LF": 45, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P07: {"path": "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "2dd70d822b3b", "sha256_short12": "a60f26834a71", "bytes": 6281, "LF": 79, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P08: {"path": "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "3b92828411e5", "sha256_short12": "4170527390d2", "bytes": 6476, "LF": 68, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P09: {"path": "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "ae8f04daa248", "sha256_short12": "e2f8e1ad062d", "bytes": 4821, "LF": 58, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P10: {"path": "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "c84b0e04c524", "sha256_short12": "256e51a561a5", "bytes": 5479, "LF": 65, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P11: {"path": "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "a66d24912f6f", "sha256_short12": "94610f2cbccc", "bytes": 7060, "LF": 68, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P12: {"path": "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "9ad1f8667620", "sha256_short12": "b48ecd092860", "bytes": 15159, "LF": 140, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P13: {"path": "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "5f2b12f75534", "sha256_short12": "078c013e797e", "bytes": 4714, "LF": 59, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P14: {"path": "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "56dddd4d796d", "sha256_short12": "15df133f06ce", "bytes": 10466, "LF": 67, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  P15: {"path": "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "968a986742bb", "sha256_short12": "5663f6a293fe", "bytes": 14981, "LF": 122, "identity_lines": [1, 1], "identity_fields": "MyOS2 固定规则的首物理行", "identity_excerpt_sha256_short12": "f52d711103d5"}
  R195: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "38d8dbf8de5a", "sha256_short12": "589288f04086", "bytes": 38115, "LF": 310, "identity_lines": [94, 101], "identity_fields": "嵌入的 195 独审署名、实例、可见配置和发表职责", "identity_excerpt_sha256_short12": "79fc8489f100"}
  K195: {"path": "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "11b9e4d511dd", "sha256_short12": "26af32dcb071", "bytes": 9085, "LF": 151, "identity_lines": [30, 54], "identity_fields": "X15、195 作者及独审、196 设计者的实例与可见配置", "identity_excerpt_sha256_short12": "86f9e7f68fb0"}
  FROZEN_kernel-ata-sata-feature-validity.md: {"path": "kernel-ata-sata-feature-validity.md", "git_blob_short12": "018c86ab62ab", "sha256_short12": "310fcba3ffe3", "bytes": 87142, "LF": 274, "identity_lines": [8, 16], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  FROZEN_facts-and-boundaries.yaml: {"path": "facts-and-boundaries.yaml", "git_blob_short12": "c0b81d4f79a9", "sha256_short12": "b92d852b4487", "bytes": 64920, "LF": 252, "identity_lines": [7, 15], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  FROZEN_kernel-ata-sata-feature-validity-paths.dot: {"path": "kernel-ata-sata-feature-validity-paths.dot", "git_blob_short12": "28dfa7e5cb99", "sha256_short12": "e4a208515e5f", "bytes": 16411, "LF": 87, "identity_lines": [9, 17], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  FROZEN_deferred-findings.yaml: {"path": "deferred-findings.yaml", "git_blob_short12": "6a73a3eb70f8", "sha256_short12": "b2bebf2b1a83", "bytes": 68588, "LF": 175, "identity_lines": [7, 15], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  FROZEN_evidence.md: {"path": "evidence.md", "git_blob_short12": "743acf778689", "sha256_short12": "2665529b4754", "bytes": 68365, "LF": 252, "identity_lines": [8, 16], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  flags_time: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "a039d9803ade", "git_blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "bytes": 2658, "LF": 84, "identity_lines": [1, 1], "identity_fields": "选项文件首行", "identity_excerpt_sha256_short12": "0d32f9d28e65"}
  panic_time: {"path": "mykernel/debug/panic.c", "commit_short12": "a039d9803ade", "git_blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "bytes": 6472, "LF": 213, "identity_lines": [1, 1], "identity_fields": "panic 源文件首行", "identity_excerpt_sha256_short12": "fe10babeac78"}
  flags_historical: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "e8e60cd19540", "git_blob_short12": "69f129d529fe", "sha256_short12": "fb42dce04a4a", "bytes": 2546, "LF": 78, "identity_lines": [1, 1], "identity_fields": "选项文件首行", "identity_excerpt_sha256_short12": "0d32f9d28e65"}
  panic_historical: {"path": "mykernel/debug/panic.c", "commit_short12": "e8e60cd19540", "git_blob_short12": "a66882bf491d", "sha256_short12": "45f2862ffa29", "bytes": 6476, "LF": 213, "identity_lines": [1, 1], "identity_fields": "panic 源文件首行", "identity_excerpt_sha256_short12": "fe10babeac78"}
  flags_direct: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "265f8a5a04cd", "git_blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "bytes": 2658, "LF": 84, "identity_lines": [1, 1], "identity_fields": "选项文件首行", "identity_excerpt_sha256_short12": "0d32f9d28e65"}
  panic_direct: {"path": "mykernel/debug/panic.c", "commit_short12": "265f8a5a04cd", "git_blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "bytes": 6472, "LF": 213, "identity_lines": [1, 1], "identity_fields": "panic 源文件首行", "identity_excerpt_sha256_short12": "fe10babeac78"}
source_uses:
  contract_identity: {"source": "C266", "lines": [7, 16], "field": "身份", "data": "作者为 DESIGN-196，X15 为协调发表人。", "excerpt_sha256_short12": "30db4f0fc8d2", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L7-L16"}
  contract_delivery: {"source": "C266", "lines": [489, 498], "field": "六件", "data": "本件职能、出处和署名。", "excerpt_sha256_short12": "4a91569327ad", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L489-L498"}
  startup_selfcheck_quote: {"source": "P02", "lines": [6, 6], "field": "公约 §1 第 2 条", "data": "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。", "excerpt_sha256_short12": "35a326e1d050", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/conventions.md#L6"}
  P6: {"source": "P03", "lines": [55, 65], "field": "P6", "data": "所有成品中逐窗计标签、取回窗和降级三项。", "excerpt_sha256_short12": "f3b00d9d6555", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65"}
  canary_interpretation: {"source": "C266", "lines": [508, 510], "field": "分支身份和首 G00", "data": "历史金丝雀互斥，实时 master 与 time 两处同 Blob。固定 ref/commit 单独确认身份。", "excerpt_sha256_short12": "50c641ead182", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L508-L510"}
  personal_rule_read_00: {"source": "P00", "lines": [1, 610], "field": "作者本人实读范围", "data": {"range": [1, 610], "file_sha256_short12": "199d80aca4e3"}, "excerpt_sha256_short12": "199d80aca4e3", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L1-L610"}
  personal_rule_read_01: {"source": "P01", "lines": [1, 52], "field": "作者本人实读范围", "data": {"range": [1, 52], "file_sha256_short12": "3eacc59b473a"}, "excerpt_sha256_short12": "3eacc59b473a", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/README.md#L1-L52"}
  personal_rule_read_02: {"source": "P02", "lines": [1, 63], "field": "作者本人实读范围", "data": {"range": [1, 63], "file_sha256_short12": "78cf52c177ed"}, "excerpt_sha256_short12": "78cf52c177ed", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/conventions.md#L1-L63"}
  personal_rule_read_03: {"source": "P03", "lines": [1, 117], "field": "作者本人实读范围", "data": {"range": [1, 117], "file_sha256_short12": "3a38f239f4a8"}, "excerpt_sha256_short12": "3a38f239f4a8", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L1-L117"}
  personal_rule_read_04: {"source": "P04", "lines": [1, 108], "field": "作者本人实读范围", "data": {"range": [1, 108], "file_sha256_short12": "87611ad53e68"}, "excerpt_sha256_short12": "87611ad53e68", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L1-L108"}
  personal_rule_read_05: {"source": "P05", "lines": [1, 41], "field": "作者本人实读范围", "data": {"range": [1, 41], "file_sha256_short12": "9fbdaf9a174b"}, "excerpt_sha256_short12": "9fbdaf9a174b", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md#L1-L41"}
  personal_rule_read_06: {"source": "P06", "lines": [1, 45], "field": "作者本人实读范围", "data": {"range": [1, 45], "file_sha256_short12": "3c4665950f27"}, "excerpt_sha256_short12": "3c4665950f27", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L1-L45"}
  personal_rule_read_07: {"source": "P07", "lines": [1, 79], "field": "作者本人实读范围", "data": {"range": [1, 79], "file_sha256_short12": "a60f26834a71"}, "excerpt_sha256_short12": "a60f26834a71", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L1-L79"}
  personal_rule_read_08: {"source": "P08", "lines": [1, 68], "field": "作者本人实读范围", "data": {"range": [1, 68], "file_sha256_short12": "4170527390d2"}, "excerpt_sha256_short12": "4170527390d2", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L1-L68"}
  personal_rule_read_09: {"source": "P09", "lines": [1, 58], "field": "作者本人实读范围", "data": {"range": [1, 58], "file_sha256_short12": "e2f8e1ad062d"}, "excerpt_sha256_short12": "e2f8e1ad062d", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md#L1-L58"}
  personal_rule_read_10: {"source": "P10", "lines": [1, 65], "field": "作者本人实读范围", "data": {"range": [1, 65], "file_sha256_short12": "256e51a561a5"}, "excerpt_sha256_short12": "256e51a561a5", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md#L1-L65"}
  personal_rule_read_11: {"source": "P11", "lines": [1, 68], "field": "作者本人实读范围", "data": {"range": [1, 68], "file_sha256_short12": "94610f2cbccc"}, "excerpt_sha256_short12": "94610f2cbccc", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md#L1-L68"}
  personal_rule_read_12: {"source": "P12", "lines": [1, 140], "field": "作者本人实读范围", "data": {"range": [1, 140], "file_sha256_short12": "b48ecd092860"}, "excerpt_sha256_short12": "b48ecd092860", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md#L1-L140"}
  personal_rule_read_13: {"source": "P13", "lines": [1, 59], "field": "作者本人实读范围", "data": {"range": [1, 59], "file_sha256_short12": "078c013e797e"}, "excerpt_sha256_short12": "078c013e797e", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L1-L59"}
  personal_rule_read_14: {"source": "P14", "lines": [1, 67], "field": "作者本人实读范围", "data": {"range": [1, 67], "file_sha256_short12": "15df133f06ce"}, "excerpt_sha256_short12": "15df133f06ce", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md#L1-L67"}
  personal_rule_read_15: {"source": "P15", "lines": [1, 122], "field": "作者本人实读范围", "data": {"range": [1, 122], "file_sha256_short12": "5663f6a293fe"}, "excerpt_sha256_short12": "5663f6a293fe", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md#L1-L122"}
  original_195_adoption: {"source": "R195", "lines": [75, 85], "field": "X15 采纳", "data": "有界技术模型通过、文档退回、两项旧闭合与本批补正。", "excerpt_sha256_short12": "d303f67eff27", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L75-L85"}
  old_original_195: {"source": "R195", "lines": [87, 310], "field": "195 独审原件", "data": "全文 33689 字节、224 LF，SHA-256 短 12 8a29c2de3e27。", "excerpt_sha256_short12": "8a29c2de3e27", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L87-L310"}
  old_check_195: {"source": "K195", "lines": [78, 99], "field": "上窗检查点", "data": "195 采纳及 266 当时暂停。", "excerpt_sha256_short12": "69f2838637dc", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md#L78-L99"}
  body_001: {"source": "FROZEN_kernel-ata-sata-feature-validity.md", "lines": [1, 274], "field": "冻结输入原件", "data": "四定义、三组八案、成组对照与本件三笔补正", "excerpt_sha256_short12": "310fcba3ffe3", "target": "kernel-ata-sata-feature-validity.md#L1-L274", "body_link_label": "kernel-ata-sata-feature-validity.md"}
  body_002: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [1, 252], "field": "冻结输入原件", "data": "带类型明细、分组重数、依赖图、历史边与两项补正入口", "excerpt_sha256_short12": "b92d852b4487", "target": "facts-and-boundaries.yaml#L1-L252", "body_link_label": "facts-and-boundaries.yaml"}
  body_003: {"source": "FROZEN_kernel-ata-sata-feature-validity-paths.dot", "lines": [1, 87], "field": "冻结输入原件", "data": "机器可读的六条有向依赖边、案集、有序键与本件两笔补正", "excerpt_sha256_short12": "e4a208515e5f", "target": "kernel-ata-sata-feature-validity-paths.dot#L1-L87", "body_link_label": "kernel-ata-sata-feature-validity-paths.dot"}
  body_004: {"source": "FROZEN_deferred-findings.yaml", "lines": [1, 175], "field": "冻结输入原件", "data": "按 ID 承接文档处置及技术待证，提供两项独立判闭入口", "excerpt_sha256_short12": "b2bebf2b1a83", "target": "deferred-findings.yaml#L1-L175", "body_link_label": "deferred-findings.yaml"}
  body_005: {"source": "FROZEN_evidence.md", "lines": [1, 252], "field": "冻结输入原件", "data": "四原窗、两成品的实际图字段及十二笔读回", "excerpt_sha256_short12": "2665529b4754", "target": "evidence.md#L1-L252", "body_link_label": "evidence.md"}
  body_006: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [167, 174], "field": "group_rows", "data": "A 的独立重数入口", "excerpt_sha256_short12": "8a8297a98f60", "target": "facts-and-boundaries.yaml#L167-L174", "body_link_label": "A 八案明细"}
  body_007: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [175, 175], "field": "group_summary", "data": "A 的独立重数入口", "excerpt_sha256_short12": "ddf56512bf99", "target": "facts-and-boundaries.yaml#L175", "body_link_label": "A 八项合计"}
  body_008: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [177, 184], "field": "group_contributions", "data": "A 的独立重数入口", "excerpt_sha256_short12": "c7db279281c0", "target": "facts-and-boundaries.yaml#L177-L184", "body_link_label": "A 逐案分子"}
  body_009: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [189, 196], "field": "group_rows", "data": "B 的独立重数入口", "excerpt_sha256_short12": "bff9cf25cb88", "target": "facts-and-boundaries.yaml#L189-L196", "body_link_label": "B 八案明细"}
  body_010: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [197, 197], "field": "group_summary", "data": "B 的独立重数入口", "excerpt_sha256_short12": "ddf56512bf99", "target": "facts-and-boundaries.yaml#L197", "body_link_label": "B 八项合计"}
  body_011: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [199, 206], "field": "group_contributions", "data": "B 的独立重数入口", "excerpt_sha256_short12": "c7db279281c0", "target": "facts-and-boundaries.yaml#L199-L206", "body_link_label": "B 逐案分子"}
  body_012: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [211, 218], "field": "group_rows", "data": "final 的独立重数入口", "excerpt_sha256_short12": "e3f28c8a6199", "target": "facts-and-boundaries.yaml#L211-L218", "body_link_label": "final 八案明细"}
  body_013: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [219, 219], "field": "group_summary", "data": "final 的独立重数入口", "excerpt_sha256_short12": "ddf56512bf99", "target": "facts-and-boundaries.yaml#L219", "body_link_label": "final 八项合计"}
  body_014: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [221, 228], "field": "group_contributions", "data": "final 的独立重数入口", "excerpt_sha256_short12": "c7db279281c0", "target": "facts-and-boundaries.yaml#L221-L228", "body_link_label": "final 逐案分子"}
  body_015: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [121, 124], "field": "R195_01_activity", "data": "CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01", "excerpt_sha256_short12": "d9023de47267", "target": "facts-and-boundaries.yaml#L121-L124", "body_link_label": "事实件补正入口"}
  body_016: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [126, 142], "field": "R195_02_activity", "data": "CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02", "excerpt_sha256_short12": "1eb85cf94e6a", "target": "facts-and-boundaries.yaml#L126-L142", "body_link_label": "事实件补正入口"}
  body_017: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [232, 238], "field": "evidence_keys", "data": "两图各自的实际 evidence_keys 取数行", "excerpt_sha256_short12": "171ee21eeaca", "target": "facts-and-boundaries.yaml#L232-L238", "body_link_label": "evidence_keys"}
  body_018: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [240, 245], "field": "nodes", "data": "两图各自的实际 nodes 取数行", "excerpt_sha256_short12": "0f89eab7771b", "target": "facts-and-boundaries.yaml#L240-L245", "body_link_label": "nodes"}
  body_019: {"source": "FROZEN_facts-and-boundaries.yaml", "lines": [247, 252], "field": "edges", "data": "两图各自的实际 edges 取数行", "excerpt_sha256_short12": "dd2b35978231", "target": "facts-and-boundaries.yaml#L247-L252", "body_link_label": "edges"}
  body_020: {"source": "FROZEN_kernel-ata-sata-feature-validity-paths.dot", "lines": [63, 69], "field": "evidence_keys", "data": "两图各自的实际 evidence_keys 取数行", "excerpt_sha256_short12": "bd102f22867b", "target": "kernel-ata-sata-feature-validity-paths.dot#L63-L69", "body_link_label": "evidence_keys"}
  body_021: {"source": "FROZEN_kernel-ata-sata-feature-validity-paths.dot", "lines": [72, 77], "field": "nodes", "data": "两图各自的实际 nodes 取数行", "excerpt_sha256_short12": "85ad379af200", "target": "kernel-ata-sata-feature-validity-paths.dot#L72-L77", "body_link_label": "nodes"}
  body_022: {"source": "FROZEN_kernel-ata-sata-feature-validity-paths.dot", "lines": [80, 85], "field": "edges", "data": "两图各自的实际 edges 取数行", "excerpt_sha256_short12": "2d5c7bf9faeb", "target": "kernel-ata-sata-feature-validity-paths.dot#L80-L85", "body_link_label": "edges"}
  body_023: {"source": "C266", "lines": [506, 512], "field": "正式发令和首次 G00", "data": "旧暂停、Owner 恢复、绑定与 G00", "excerpt_sha256_short12": "9412ce9252a4", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L506-L512", "body_link_label": "266 号合同及作者接收条件"}
  body_024: {"source": "R195", "lines": [75, 85], "field": "195 采纳", "data": "独审与 X15 分工、两项原退回", "excerpt_sha256_short12": "d303f67eff27", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L75-L85", "body_link_label": "具名独审与 X15 采纳"}
  body_025: {"source": "K195", "lines": [78, 99], "field": "195 和 266 的旧窗收尾", "data": "回读统计、暂停、作者前停点", "excerpt_sha256_short12": "69f2838637dc", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md#L78-L99", "body_link_label": "既有检查点"}
  body_026: {"source": "flags_time", "lines": [32, 32], "field": "flags", "data": "\t-m64 -mcmodel=kernel -fverbose-asm \\", "excerpt_sha256_short12": "eaff0a1510e6", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32", "body_link_label": "time flags"}
  body_027: {"source": "panic_time", "lines": [79, 79], "field": "panic", "data": "\tthis_cpu = smp_processor_id();", "excerpt_sha256_short12": "fbc05cdd7f27", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79", "body_link_label": "time panic"}
  body_028: {"source": "flags_historical", "lines": [32, 32], "field": "flags", "data": "\t-m64 -mcmodel=large -fverbose-asm \\", "excerpt_sha256_short12": "7d1829eaf4fa", "target": "https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32", "body_link_label": "historical flags"}
  body_029: {"source": "panic_historical", "lines": [79, 79], "field": "panic", "data": "\tthis_cpu = raw_smp_processor_id();", "excerpt_sha256_short12": "274d8814828a", "target": "https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79", "body_link_label": "historical panic"}
  body_030: {"source": "flags_direct", "lines": [32, 32], "field": "flags", "data": "\t-m64 -mcmodel=kernel -fverbose-asm \\", "excerpt_sha256_short12": "eaff0a1510e6", "target": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32", "body_link_label": "direct flags"}
  body_031: {"source": "panic_direct", "lines": [79, 79], "field": "panic", "data": "\tthis_cpu = smp_processor_id();", "excerpt_sha256_short12": "fbc05cdd7f27", "target": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79", "body_link_label": "direct panic"}
branch_canary_hit_counts:
  time: {"time": [1, 1], "historical": [0, 0], "direct": [1, 1]}
  historical: {"time": [0, 0], "historical": [1, 1], "direct": [0, 0]}
  direct: {"time": [1, 1], "historical": [0, 0], "direct": [1, 1]}
frozen_other_five:
  kernel-ata-sata-feature-validity.md: {"path": "kernel-ata-sata-feature-validity.md", "git_blob_short12": "018c86ab62ab", "sha256_short12": "310fcba3ffe3", "bytes": 87142, "LF": 274, "identity_lines": [8, 16], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  facts-and-boundaries.yaml: {"path": "facts-and-boundaries.yaml", "git_blob_short12": "c0b81d4f79a9", "sha256_short12": "b92d852b4487", "bytes": 64920, "LF": 252, "identity_lines": [7, 15], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  kernel-ata-sata-feature-validity-paths.dot: {"path": "kernel-ata-sata-feature-validity-paths.dot", "git_blob_short12": "28dfa7e5cb99", "sha256_short12": "e4a208515e5f", "bytes": 16411, "LF": 87, "identity_lines": [9, 17], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  deferred-findings.yaml: {"path": "deferred-findings.yaml", "git_blob_short12": "6a73a3eb70f8", "sha256_short12": "b2bebf2b1a83", "bytes": 68588, "LF": 175, "identity_lines": [7, 15], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
  evidence.md: {"path": "evidence.md", "git_blob_short12": "743acf778689", "sha256_short12": "2665529b4754", "bytes": 68365, "LF": 252, "identity_lines": [8, 16], "identity_fields": "作者及实例、可见配置、后台认证与协调发表职责", "identity_excerpt_sha256_short12": "b2dbf96fb644"}
published_266_readback:
  C266: {"path": "agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "85bdc52dde25", "sha256_short12": "0d010adaba78", "bytes": 89896, "LF": 514, "identity_lines": [7, 16], "identity_fields": "266 具名设计者、实例、可见配置和发表职责", "identity_excerpt_sha256_short12": "30db4f0fc8d2"}
  R195: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "38d8dbf8de5a", "sha256_short12": "589288f04086", "bytes": 38115, "LF": 310, "identity_lines": [94, 101], "identity_fields": "嵌入的 195 独审署名、实例、可见配置和发表职责", "identity_excerpt_sha256_short12": "79fc8489f100"}
  K195: {"path": "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md", "commit_short12": "caebeb9420c1", "git_blob_short12": "11b9e4d511dd", "sha256_short12": "26af32dcb071", "bytes": 9085, "LF": 151, "identity_lines": [30, 54], "identity_fields": "X15、195 作者及独审、196 设计者的实例与可见配置", "identity_excerpt_sha256_short12": "86f9e7f68fb0"}
old_independent_review_original:
  physical_lines: [87, 310]
  sha256_short12: "8a29c2de3e27"
  bytes: 33689
  LF: 224
  matches_named_original: true
  signature_lines: [94, 101]
  decision_lines: [171, 193]
  adoption_lines: [77, 83]
  closed_items_lines: [280, 290]
  R195_01_lines: [294, 304]
  R195_02_lines: [306, 306]
  settlement_and_signature: [308, 310]
---

# 第 196 批 SATA 识别字分析交付

八案、每案十项。两路 80/80 带类型相合，A、B、最终均提供各自的明细与重数。两张图均为六节点六条有向边。S01 与 S04 共十二次边取数，分别从两图核回。R195-01 十四笔和 R195-02 图计数已补正，均待独审。文档已闭、待独审和技术待证账为 30/2/46。

本件固定索引与其余五件的实测字节、Git Blob 短 12、SHA-256 短 12 如下。

| 文件 | 职能 | 字节 | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | ---: | --- | --- |
| MANIFEST.md | 本索引、G00、P1/P6、金丝雀和消费入口 | — | — | — |
| [kernel-ata-sata-feature-validity.md](kernel-ata-sata-feature-validity.md#L1-L274) | 四定义、三组八案、成组对照与本件三笔补正 | 87142 | `018c86ab62ab` | `310fcba3ffe3` |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml#L1-L252) | 带类型明细、分组重数、依赖图、历史边与两项补正入口 | 64920 | `c0b81d4f79a9` | `b92d852b4487` |
| [kernel-ata-sata-feature-validity-paths.dot](kernel-ata-sata-feature-validity-paths.dot#L1-L87) | 机器可读的六条有向依赖边、案集、有序键与本件两笔补正 | 16411 | `28dfa7e5cb99` | `e4a208515e5f` |
| [deferred-findings.yaml](deferred-findings.yaml#L1-L175) | 按 ID 承接文档处置及技术待证，提供两项独立判闭入口 | 68588 | `6a73a3eb70f8` | `b2bebf2b1a83` |
| [evidence.md](evidence.md#L1-L252) | 四原窗、两成品的实际图字段及十二笔读回 | 68365 | `743acf778689` | `2665529b4754` |

## 分组入口

- A。 [A 八案明细](facts-and-boundaries.yaml#L167-L174) · [A 八项合计](facts-and-boundaries.yaml#L175) · [A 逐案分子](facts-and-boundaries.yaml#L177-L184)
- B。 [B 八案明细](facts-and-boundaries.yaml#L189-L196) · [B 八项合计](facts-and-boundaries.yaml#L197) · [B 逐案分子](facts-and-boundaries.yaml#L199-L206)
- final。 [final 八案明细](facts-and-boundaries.yaml#L211-L218) · [final 八项合计](facts-and-boundaries.yaml#L219) · [final 逐案分子](facts-and-boundaries.yaml#L221-L228)

## 历史补正与两图

- `CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01`。 [事实件补正入口](facts-and-boundaries.yaml#L121-L124)
- `CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02`。 [事实件补正入口](facts-and-boundaries.yaml#L126-L142)
- facts-and-boundaries.yaml。 [evidence_keys](facts-and-boundaries.yaml#L232-L238) · [nodes](facts-and-boundaries.yaml#L240-L245) · [edges](facts-and-boundaries.yaml#L247-L252)
- kernel-ata-sata-feature-validity-paths.dot。 [evidence_keys](kernel-ata-sata-feature-validity-paths.dot#L63-L69) · [nodes](kernel-ata-sata-feature-validity-paths.dot#L72-L77) · [edges](kernel-ata-sata-feature-validity-paths.dot#L80-L85)

## 开工读回与限制

本人在上海时间 2026-12-14T19:18:41+08:00 完成首次 G00。四个完整 ref 和提交对象逐一对应 short12 caebeb9420c1/5609a30d6b6b/a039d9803ade/265f8a5a04cd。PR16 顶评/评审/行评为 33/1/0，PR17 为 393/30/0，三类均读至空页。发令唯一，196 结果目录为空，发表者门空闲。本人实际加载 28 个规定范围，MyOS2 采用 MA 1.1-r10.359。 [266 号合同及作者接收条件](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L506-L512) · [具名独审与 X15 采纳](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L75-L85) · [既有检查点](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md#L78-L99)

以固定 time 对历史 master 检查，两侧各自原句各一次、交叉为零。实时 direct master 的两个原始 Blob 均和 time 相同，实时 P9.7 排他条件未成立。完整 ref 和提交对象另行证实基线身份。 [time flags](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32) · [time panic](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [historical flags](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32) · [historical panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [direct flags](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32) · [direct panic](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

本人现交冻结原稿，X15 协调发表。发表后的 G04 仍待本人实际回读。 范围为固定文本、原始字节与普通值。完整本地 P9、项目程序和脚本、预处理、编译、链接、Graphviz、VM、设备 I/O、安全测试及项目运行均为 NOT_RUN。

四个正式标签及其引文已逐窗回源，P6 为 4/4/0。六件的 P1 命中均为 0。
