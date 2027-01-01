---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-ATA-STATUS-RETURNS-198"
record_type: "delivery_manifest"
evidence_class: "固定源码定义、正式合同及纯数值重建、对应历史原件"
role: "author"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-58"
author_task_id: "01a274a7-a466-7f91-8d6b-5bdc66e5a380"
produced_by: "gpt-6.2-sol"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
publication_assignment: "01a26a95-55c4-74d2-9dcc-b5e70c61629d"
coordinator_task_id: "01a26a95-55c4-74d2-9dcc-b5e70c61629d"
date: "2026-12-14"
date_timezone: "Asia/Shanghai"
author_binding_receipt: {"assignment": "round-198/dispatches/author.json", "assign_fields": ["canonical", "task_id", "model", "effort", "backend_attestation"], "G00": "round-198/author-g00/verified.json", "G00_fields": ["author_task_id", "author_canonical"], "G00_at": "2026-12-14T21:05:55+08:00"}
phase: 2
base_snapshot: "time（分支名）"
source_pin_short12: "a039d9803ade"
release_contract_short12: "dcf12cf07ceb"
exec_parent_short12: "cc6afad68774"
status: "final"
independent_review: "PENDING"
open_questions: ["R197-01 至 R197-05 文档补正待独审具名裁定。", "MyOS2:198:U198-01 和继承技术项按延期件等待相应记录与权限。", "完整本地 P9 及工程运行阶段为 NOT_RUN。"]
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md", "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml", "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md", "agent-workspace/conventions.md", "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "mykernel/scripts/options_flags.cmake", "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "agent-workspace/README.md", "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md", "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md", "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md", "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md", "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md", "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md", "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md", "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md", "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md", "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md", "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md", "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md", "mykernel/debug/panic.c", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md", "agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md", "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md", "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md", "mykernel/include/linux/drivers/ata.h", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot"]
source_versions:
  C268: {"path": "agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md", "commit_short12": "dcf12cf07ceb", "bytes": 54483, "LF": 347, "git_blob_short12": "7f6dea2ee6ef", "sha256_short12": "91eb3c8b6e89", "identity_fields": [{"role": "合同设计及协调发表", "lines": [7, 16], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L7-L16", "sha256_short12": "d25bf69303a8", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-DESIGN-198", "designer_task_id: 01a27499-595b-7190-b282-b4f669ccf7f4", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED", "publication_assignment: MYOS2-A-X15", "coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "coordinator_model_per_owner: gpt-6.3-astra / ultra"]}]}
  R197: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md", "commit_short12": "dcf12cf07ceb", "bytes": 32813, "LF": 240, "git_blob_short12": "7ed0cf7a9c5f", "sha256_short12": "844a9f031de7", "identity_fields": [{"role": "外层 X15 采纳发表", "lines": [5, 10], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L5-L10", "sha256_short12": "f11a61d6380c", "original_values": ["produced_by: MYOS2-A-X15", "evidence_class: 固定发表回读、独审原件与设计交接", "status: final", "publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）", "model_per_owner: gpt-6.3-astra / ultra", "backend_attestation: UNATTESTED"]}, {"role": "实际四席角色绑定", "lines": [29, 52], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L29-L52", "sha256_short12": "d79abc205c10", "original_values": ["  coordinator:", "    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "    canonical: MYOS2-A-X15", "    client_model: gpt-6.3-astra", "    client_effort: ultra", "    backend_attestation: UNATTESTED", "  author:", "    task_id: 01a27475-ee0e-7131-aebf-272b13f24441", "    canonical: MYOS2-LEAD-002-CODEX-EXEC-57", "    client_model: gpt-6.2-sol", "    client_effort: max", "    backend_attestation: UNATTESTED", "  review:", "    task_id: 01a2748b-fad1-7221-8aff-01d774b53b07", "    canonical: MYOS2-LEAD-002-CODEX-REVIEW-197", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED", "  design:", "    task_id: 01a27499-595b-7190-b282-b4f669ccf7f4", "    canonical: MYOS2-LEAD-002-CODEX-DESIGN-198", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED"]}, {"role": "原件独审和发表角色", "lines": [97, 105], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L97-L105", "sha256_short12": "3f49aa283e44", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-REVIEW-197", "reviewer_task_id: 01a2748b-fad1-7221-8aff-01d774b53b07", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED", "publication_assignment: MYOS2-A-X15", "coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d"]}, {"role": "独审签字", "lines": [240, 240], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L240", "sha256_short12": "40ad56cc8ceb", "original_values": ["独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-197，实例 01a2748b-fad1-7221-8aff-01d774b53b07，客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。"]}]}
  D197: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml", "commit_short12": "cc6afad68774", "bytes": 132481, "LF": 252, "git_blob_short12": "76c29ce79ada", "sha256_short12": "0a54c8e9ff91", "identity_fields": [{"role": "原作者、真实实例、可见配置、发表人", "lines": [7, 14], "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L7-L14", "sha256_short12": "dcc8a126c31e", "original_values": ["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-57\"", "author_task_id: \"01a27475-ee0e-7131-aebf-272b13f24441\"", "produced_by: \"gpt-6.2-sol\"", "client_model: \"gpt-6.2-sol\"", "client_reasoning_effort: \"max\"", "model_per_owner: \"gpt-6.2-sol / max\"", "backend_attestation: \"UNATTESTED\"", "publication_assignment: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\""]}]}
  K197: {"path": "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md", "commit_short12": "dcf12cf07ceb", "bytes": 9824, "LF": 168, "git_blob_short12": "0c53bdadbc0d", "sha256_short12": "a5bb85377e83", "identity_fields": [{"role": "检查点的发表职责", "lines": [5, 10], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L5-L10", "sha256_short12": "f11a61d6380c", "original_values": ["produced_by: MYOS2-A-X15", "evidence_class: 固定发表回读、独审原件与设计交接", "status: final", "publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）", "model_per_owner: gpt-6.3-astra / ultra", "backend_attestation: UNATTESTED"]}, {"role": "实际四席角色绑定", "lines": [31, 54], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L31-L54", "sha256_short12": "d79abc205c10", "original_values": ["  coordinator:", "    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "    canonical: MYOS2-A-X15", "    client_model: gpt-6.3-astra", "    client_effort: ultra", "    backend_attestation: UNATTESTED", "  author:", "    task_id: 01a27475-ee0e-7131-aebf-272b13f24441", "    canonical: MYOS2-LEAD-002-CODEX-EXEC-57", "    client_model: gpt-6.2-sol", "    client_effort: max", "    backend_attestation: UNATTESTED", "  review:", "    task_id: 01a2748b-fad1-7221-8aff-01d774b53b07", "    canonical: MYOS2-LEAD-002-CODEX-REVIEW-197", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED", "  design:", "    task_id: 01a27499-595b-7190-b282-b4f669ccf7f4", "    canonical: MYOS2-LEAD-002-CODEX-DESIGN-198", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED"]}]}
  P02: {"path": "agent-workspace/conventions.md", "commit_short12": "dcf12cf07ceb", "bytes": 6041, "LF": 63, "git_blob_short12": "ca21465d1319", "sha256_short12": "78cf52c177ed", "identity_fields": [{"role": "格式示例，身份字段为占位", "lines": [15, 23], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/conventions.md#L15-L23", "sha256_short12": "77de48c4e39e", "original_values": ["```yaml", "task_id: MYOS2-DR-0NN", "produced_by: <模型/产品名>（如 ChatGPT Pro / GPT-5.x）", "date: 2026-09-0X", "base_snapshot: 实际所读分支 @ commit（期望 time @ a039d980；降级读了 master 就如实写 master @ 63f0785c）", "inputs_read: [实际读过的仓库路径列表]", "status: draft | final", "open_questions: [未解决的问题，可为空]", "```"]}]}
  P02_MASTER: {"path": "agent-workspace/conventions.md", "commit_short12": "265f8a5a04cd", "bytes": 6041, "LF": 63, "git_blob_short12": "ca21465d1319", "sha256_short12": "78cf52c177ed", "identity_fields": [{"role": "元数据模板占位示例", "lines": [15, 23], "target": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L15-L23", "sha256_short12": "77de48c4e39e", "original_values": ["```yaml", "task_id: MYOS2-DR-0NN", "produced_by: <模型/产品名>（如 ChatGPT Pro / GPT-5.x）", "date: 2026-09-0X", "base_snapshot: 实际所读分支 @ commit（期望 time @ a039d980；降级读了 master 就如实写 master @ 63f0785c）", "inputs_read: [实际读过的仓库路径列表]", "status: draft | final", "open_questions: [未解决的问题，可为空]", "```"]}]}
  P03: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "dcf12cf07ceb", "bytes": 10239, "LF": 117, "git_blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "identity_fields": [{"role": "drafted_by", "lines": [8, 8], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L8", "sha256_short12": "2d64ec166893", "original_values": ["drafted_by: claude-fable-5.1@claude-code-vscode（主导会话 MYOS2-LEAD-001）"]}]}
  FLAG_T: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "a039d9803ade", "bytes": 2658, "LF": 84, "git_blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  P00: {"path": "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "commit_short12": "dcf12cf07ceb", "bytes": 90690, "LF": 610, "git_blob_short12": "ddc6117ded77", "sha256_short12": "199d80aca4e3", "identity_fields": [{"role": "YAML 头制作者和 Owner 所报型号", "lines": [6, 7], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L6-L7", "sha256_short12": "b7748e27ea48", "original_values": ["produced_by: \"newest gpt6\"", "model_per_owner: gpt6"]}, {"role": "YAML 头署名来源和适用范围", "lines": [8, 11], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L8-L11", "sha256_short12": "aee425e92353", "original_values": ["produced_by_source: \"Owner 2026-09-07 告知的网页端模型显示名，见 §12 第 1 条；不是本会话直接读取客户端界面。\"", "effort_per_owner: pro", "ios_display_per_owner: \"6 pro\"", "attribution_scope: \"本 YAML 头与 §12 补充登记；原工作令起草者仍见下文 drafted_by，原文保留。\""]}, {"role": "原工作令 drafted_by", "lines": [30, 30], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L30", "sha256_short12": "d0d3542ddcd7", "original_values": ["drafted_by: MYOS2-LEAD-001（本地 Claude Code 主导会话，claude-fable-5.1@claude-code-vscode，2026-09-07）"]}, {"role": "第 31 条设计与发表归属", "lines": [610, 610], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L610", "sha256_short12": "66944dd5601e", "original_values": ["本条由 X14 的临时流程设计子任务（gpt-6.2-astra／Max）起草，X14 核对 Owner 原话和两席归档回执后发表。[五批暂停及 174 合同](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7308086235)"]}]}
  P01: {"path": "agent-workspace/README.md", "commit_short12": "dcf12cf07ceb", "bytes": 4893, "LF": 52, "git_blob_short12": "1deef3891013", "sha256_short12": "3eacc59b473a", "identity_fields": [{"role": "created_by", "lines": [7, 7], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/README.md#L7", "sha256_short12": "878e667ce533", "original_values": ["created_by: claude-fable-5（Mnemosyne 主导会话，代 Owner 搭建）"]}]}
  P04: {"path": "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md", "commit_short12": "dcf12cf07ceb", "bytes": 9294, "LF": 108, "git_blob_short12": "4d22d565ab9e", "sha256_short12": "87611ad53e68", "identity_fields": [{"role": "对话名、制作者和 Owner 型号字段", "lines": [5, 7], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L5-L7", "sha256_short12": "bdf6b54fda2f", "original_values": ["conversation_display_name: \"MYOS2-A-C02 内核分析主线\"", "produced_by: \"newest gpt6\"", "model_per_owner: gpt6"]}]}
  P05: {"path": "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md", "commit_short12": "dcf12cf07ceb", "bytes": 3542, "LF": 41, "git_blob_short12": "a0156f00594d", "sha256_short12": "9fbdaf9a174b", "identity_fields": [{"role": "对话名、produced_by", "lines": [5, 6], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md#L5-L6", "sha256_short12": "e3a01e05815e", "original_values": ["conversation_display_name: \"MYOS2-A-C03 内核分析主线续建\"", "produced_by: \"ChatGPT普通对话（当前后端模型身份未独立认证）\""]}]}
  P06: {"path": "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md", "commit_short12": "dcf12cf07ceb", "bytes": 3392, "LF": 45, "git_blob_short12": "9a8b0d039cef", "sha256_short12": "3c4665950f27", "identity_fields": [{"role": "对话名、制作者和 Owner 型号字段", "lines": [5, 7], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L5-L7", "sha256_short12": "ab8885f4fbc6", "original_values": ["conversation_display_name: MYOS2-A-C03 内核分析主线续建", "produced_by: ChatGPT普通对话；沿用Owner最近报告的主线模型选择gpt pro", "model_per_owner: gpt pro"]}]}
  P07: {"path": "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md", "commit_short12": "dcf12cf07ceb", "bytes": 6281, "LF": 79, "git_blob_short12": "2dd70d822b3b", "sha256_short12": "a60f26834a71", "identity_fields": [{"role": "对话名、unknown 制作者、Owner 所报型号", "lines": [6, 10], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L6-L10", "sha256_short12": "5678a15b4b99", "original_values": ["conversation_display_name: MYOS2-A-C04 内核分析主线续建", "date: 2026-11-05", "produced_by: unknown", "product_surface: ChatGPT普通对话", "model_per_owner: gpt pro（沿用Owner最近报告）"]}]}
  P08: {"path": "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md", "commit_short12": "dcf12cf07ceb", "bytes": 6476, "LF": 68, "git_blob_short12": "3b92828411e5", "sha256_short12": "4170527390d2", "identity_fields": [{"role": "制作者、Owner 所报型号、对话名", "lines": [6, 8], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L6-L8", "sha256_short12": "4234c18afb0d", "original_values": ["produced_by: ChatGPT主线", "model_per_owner: gpt pro（Owner本轮确认）", "conversation_display_name: MYOS2-A-C04 内核分析主线续建"]}]}
  P09: {"path": "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md", "commit_short12": "dcf12cf07ceb", "bytes": 4821, "LF": 58, "git_blob_short12": "ae8f04daa248", "sha256_short12": "e2f8e1ad062d", "identity_fields": [{"role": "对话名、制作者和 Owner 型号字段", "lines": [5, 7], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md#L5-L7", "sha256_short12": "da6fcee738af", "original_values": ["conversation_display_name: MYOS2-A-C06 内核分析主线续建", "produced_by: GPT-6 Astra Pro（模型自报；后台不可独立认证）", "model_per_owner: Pro（Owner本轮明确告知已切换）"]}]}
  P10: {"path": "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md", "commit_short12": "dcf12cf07ceb", "bytes": 5479, "LF": 65, "git_blob_short12": "c84b0e04c524", "sha256_short12": "256e51a561a5", "identity_fields": [{"role": "对话名、制作者和 Owner 型号字段", "lines": [5, 7], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md#L5-L7", "sha256_short12": "fce8a26c1144", "original_values": ["conversation_display_name: MYOS2-A-C06 内核分析主线续建", "produced_by: GPT-6 Astra Pro（模型自报；后台不可独立认证）", "model_per_owner: Pro（沿用Owner对正式验收的选择）"]}]}
  P11: {"path": "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md", "commit_short12": "dcf12cf07ceb", "bytes": 7060, "LF": 68, "git_blob_short12": "a66d24912f6f", "sha256_short12": "94610f2cbccc", "identity_fields": [{"role": "对话名、制作者和 Owner 型号字段", "lines": [5, 7], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md#L5-L7", "sha256_short12": "7c712ad83c33", "original_values": ["conversation_display_name: \"MYOS2-A-C09 内核分析主线续建\"", "produced_by: \"GPT-6.2（模型标识；实际后台与effort未独立认证）\"", "model_per_owner: \"本轮未另行告知选中档位；可用版本按下文Owner报告登记\""]}]}
  P12: {"path": "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md", "commit_short12": "dcf12cf07ceb", "bytes": 15159, "LF": 140, "git_blob_short12": "9ad1f8667620", "sha256_short12": "b48ecd092860", "identity_fields": [{"role": "对话名、制作者和 Owner 型号字段", "lines": [6, 8], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md#L6-L8", "sha256_short12": "5ebdb26f305d", "original_values": ["conversation_display_name: \"MYOS2-A-C10 内核分析主线续建\"", "produced_by: \"GPT-6 Astra Pro（当前系统标识；实际后台与effort未独立认证）\"", "model_per_owner: \"本轮未另行告知选中档位；可用型号沿用193号Owner报告\""]}]}
  P13: {"path": "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md", "commit_short12": "dcf12cf07ceb", "bytes": 4714, "LF": 59, "git_blob_short12": "5f2b12f75534", "sha256_short12": "078c013e797e", "identity_fields": [{"role": "对话名、produced_by", "lines": [5, 6], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L5-L6", "sha256_short12": "2633002f3e27", "original_values": ["conversation_display_name: \"MYOS2-A-C10 内核分析主线续建\"", "produced_by: \"GPT-6 Astra Pro（当前系统标识；实际后台与effort未独立认证）\""]}]}
  P14: {"path": "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md", "commit_short12": "dcf12cf07ceb", "bytes": 10466, "LF": 67, "git_blob_short12": "56dddd4d796d", "sha256_short12": "15df133f06ce", "identity_fields": [{"role": "对话名、制作者和 Owner 型号字段", "lines": [5, 9], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md#L5-L9", "sha256_short12": "ab8508d8a6d8", "original_values": ["conversation_display_name: \"MYOS2-A-C11 内核分析主线续建\"", "date: 2026-11-26", "date_timezone: Asia/Shanghai", "produced_by: \"GPT-6.2（当前系统身份；实际界面档位及后台effort未独立认证）\"", "model_per_owner: \"本轮接收未另行告知；正式独立验收采用最尖端Pro\""]}]}
  P15: {"path": "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md", "commit_short12": "dcf12cf07ceb", "bytes": 14981, "LF": 122, "git_blob_short12": "968a986742bb", "sha256_short12": "5663f6a293fe", "identity_fields": [{"role": "对话名、制作者和 Owner 型号字段", "lines": [5, 9], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md#L5-L9", "sha256_short12": "452a41061f7e", "original_values": ["conversation_display_name: \"MYOS2-A-C12 内核分析主线续建\"", "date: 2026-11-27", "date_timezone: Asia/Shanghai", "produced_by: \"GPT-6 Astra Pro（当前系统身份；实际后台型号及effort未独立认证）\"", "model_per_owner: \"本轮未另行告知；159正式独立验收及后继设计使用Pro\""]}]}
  PAN_T: {"path": "mykernel/debug/panic.c", "commit_short12": "a039d9803ade", "bytes": 6472, "LF": 213, "git_blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  FLAG_H: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "e8e60cd19540", "bytes": 2546, "LF": 78, "git_blob_short12": "69f129d529fe", "sha256_short12": "fb42dce04a4a", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  PAN_H: {"path": "mykernel/debug/panic.c", "commit_short12": "e8e60cd19540", "bytes": 6476, "LF": 213, "git_blob_short12": "a66882bf491d", "sha256_short12": "45f2862ffa29", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  FLAG_M: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "265f8a5a04cd", "bytes": 2658, "LF": 84, "git_blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  PAN_M: {"path": "mykernel/debug/panic.c", "commit_short12": "265f8a5a04cd", "bytes": 6472, "LF": 213, "git_blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  M197: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md", "commit_short12": "cc6afad68774", "bytes": 173302, "LF": 420, "git_blob_short12": "0ef200a86097", "sha256_short12": "63fb278ec012", "identity_fields": [{"role": "原作者、真实实例、可见配置、发表人", "lines": [8, 15], "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L8-L15", "sha256_short12": "dcc8a126c31e", "original_values": ["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-57\"", "author_task_id: \"01a27475-ee0e-7131-aebf-272b13f24441\"", "produced_by: \"gpt-6.2-sol\"", "client_model: \"gpt-6.2-sol\"", "client_reasoning_effort: \"max\"", "model_per_owner: \"gpt-6.2-sol / max\"", "backend_attestation: \"UNATTESTED\"", "publication_assignment: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\""]}]}
  C267: {"path": "agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md", "commit_short12": "5b549d906a7a", "bytes": 76805, "LF": 468, "git_blob_short12": "7ada34eeabcf", "sha256_short12": "8f1df68f1479", "identity_fields": [{"role": "历史合同设计及配置", "lines": [7, 13], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L7-L13", "sha256_short12": "9223f1ec6e6d", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-DESIGN-197", "designer_task_id: 01a27467-d280-7f42-915c-a6733f6b876f", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED"]}, {"role": "历史协调发表人、实例与配置", "lines": [14, 16], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16", "sha256_short12": "0ce45c736d3a", "original_values": ["publication_assignment: MYOS2-A-X15", "coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "coordinator_model_per_owner: gpt-6.3-astra / ultra"]}]}
  R196: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md", "commit_short12": "5b549d906a7a", "bytes": 39623, "LF": 319, "git_blob_short12": "8c744286ab5f", "sha256_short12": "4e2d62127368", "identity_fields": [{"role": "外层 X15 采纳发表", "lines": [5, 10], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L5-L10", "sha256_short12": "f11a61d6380c", "original_values": ["produced_by: MYOS2-A-X15", "evidence_class: 固定发表回读、独审原件与设计交接", "status: final", "publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）", "model_per_owner: gpt-6.3-astra / ultra", "backend_attestation: UNATTESTED"]}, {"role": "实际四席角色绑定", "lines": [29, 52], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L29-L52", "sha256_short12": "447790ec5485", "original_values": ["  coordinator:", "    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "    canonical: MYOS2-A-X15", "    client_model: gpt-6.3-astra", "    client_effort: ultra", "    backend_attestation: UNATTESTED", "  author:", "    task_id: 01a27445-b137-75a0-a88b-cd1e3ae3071f", "    canonical: MYOS2-LEAD-002-CODEX-EXEC-56", "    client_model: gpt-6.2-sol", "    client_effort: max", "    backend_attestation: UNATTESTED", "  review:", "    task_id: 01a27459-d5c3-7740-8624-20601ec38321", "    canonical: MYOS2-LEAD-002-CODEX-REVIEW-196", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED", "  design:", "    task_id: 01a27467-d280-7f42-915c-a6733f6b876f", "    canonical: MYOS2-LEAD-002-CODEX-DESIGN-197", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED"]}, {"role": "历史独审原署", "lines": [95, 102], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L95-L102", "sha256_short12": "138f24e8cd14", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-REVIEW-196", "reviewer_task_id: 01a27459-d5c3-7740-8624-20601ec38321", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED", "publication_assignment: MYOS2-A-X15"]}, {"role": "历史独审签字", "lines": [319, 319], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L319", "sha256_short12": "340292cf5f79", "original_values": ["签署人 MYOS2-LEAD-002-CODEX-REVIEW-196，实例 `01a27459-d5c3-7740-8624-20601ec38321`，可见配置 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。"]}]}
  K196: {"path": "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md", "commit_short12": "5b549d906a7a", "bytes": 9289, "LF": 155, "git_blob_short12": "ceb7173a420a", "sha256_short12": "d18b55e0fc2a", "identity_fields": [{"role": "历史检查点的发表职责", "lines": [5, 10], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L5-L10", "sha256_short12": "f11a61d6380c", "original_values": ["produced_by: MYOS2-A-X15", "evidence_class: 固定发表回读、独审原件与设计交接", "status: final", "publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）", "model_per_owner: gpt-6.3-astra / ultra", "backend_attestation: UNATTESTED"]}, {"role": "历史实际四席绑定", "lines": [31, 54], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L31-L54", "sha256_short12": "447790ec5485", "original_values": ["  coordinator:", "    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "    canonical: MYOS2-A-X15", "    client_model: gpt-6.3-astra", "    client_effort: ultra", "    backend_attestation: UNATTESTED", "  author:", "    task_id: 01a27445-b137-75a0-a88b-cd1e3ae3071f", "    canonical: MYOS2-LEAD-002-CODEX-EXEC-56", "    client_model: gpt-6.2-sol", "    client_effort: max", "    backend_attestation: UNATTESTED", "  review:", "    task_id: 01a27459-d5c3-7740-8624-20601ec38321", "    canonical: MYOS2-LEAD-002-CODEX-REVIEW-196", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED", "  design:", "    task_id: 01a27467-d280-7f42-915c-a6733f6b876f", "    canonical: MYOS2-LEAD-002-CODEX-DESIGN-197", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED"]}]}
  P03_OLD: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "caebeb9420c1", "bytes": 10239, "LF": 117, "git_blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "identity_fields": [{"role": "旧用途所引协议的原起草字段", "lines": [8, 8], "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L8", "sha256_short12": "2d64ec166893", "original_values": ["drafted_by: claude-fable-5.1@claude-code-vscode（主导会话 MYOS2-LEAD-001）"]}]}
  E197: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md", "commit_short12": "cc6afad68774", "bytes": 73264, "LF": 283, "git_blob_short12": "e3583b6a95c9", "sha256_short12": "9c2e2ba3e582", "identity_fields": [{"role": "原作者、真实实例、可见配置、发表人", "lines": [8, 15], "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L8-L15", "sha256_short12": "dcc8a126c31e", "original_values": ["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-57\"", "author_task_id: \"01a27475-ee0e-7131-aebf-272b13f24441\"", "produced_by: \"gpt-6.2-sol\"", "client_model: \"gpt-6.2-sol\"", "client_reasoning_effort: \"max\"", "model_per_owner: \"gpt-6.2-sol / max\"", "backend_attestation: \"UNATTESTED\"", "publication_assignment: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\""]}]}
  ATA: {"path": "mykernel/include/linux/drivers/ata.h", "commit_short12": "a039d9803ade", "bytes": 35708, "LF": 1117, "git_blob_short12": "3914125da6b4", "sha256_short12": "5a395f378934", "identity_fields": [{"role": "源码版权标注", "lines": [4, 5], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L4-L5", "sha256_short12": "c00fe77461c1", "original_values": [" *  Copyright 2003-2004 Red Hat, Inc.  All rights reserved.", " *  Copyright 2003-2004 Jeff Garzik"]}]}
  F197: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml", "commit_short12": "cc6afad68774", "bytes": 41986, "LF": 155, "git_blob_short12": "09efaa3185d1", "sha256_short12": "77fe625b7093", "identity_fields": [{"role": "原作者、真实实例、可见配置、发表人", "lines": [7, 14], "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L7-L14", "sha256_short12": "dcc8a126c31e", "original_values": ["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-57\"", "author_task_id: \"01a27475-ee0e-7131-aebf-272b13f24441\"", "produced_by: \"gpt-6.2-sol\"", "client_model: \"gpt-6.2-sol\"", "client_reasoning_effort: \"max\"", "model_per_owner: \"gpt-6.2-sol / max\"", "backend_attestation: \"UNATTESTED\"", "publication_assignment: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\""]}]}
  G197: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot", "commit_short12": "cc6afad68774", "bytes": 22810, "LF": 96, "git_blob_short12": "375e6b3afbf6", "sha256_short12": "41db81c81f99", "identity_fields": [{"role": "原作者、真实实例、可见配置、发表人", "lines": [9, 16], "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L9-L16", "sha256_short12": "dcc8a126c31e", "original_values": ["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-57\"", "author_task_id: \"01a27475-ee0e-7131-aebf-272b13f24441\"", "produced_by: \"gpt-6.2-sol\"", "client_model: \"gpt-6.2-sol\"", "client_reasoning_effort: \"max\"", "model_per_owner: \"gpt-6.2-sol / max\"", "backend_attestation: \"UNATTESTED\"", "publication_assignment: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\""]}]}
source_uses:
  current_stage_and_pin: {"source": "C268", "lines": [19, 21], "purpose": "本件阶段、基线及固定源码 pin", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L19-L21", "sha256_short12": "f2af4b2c94fd"}
  current_publication_assignment: {"source": "C268", "lines": [14, 16], "purpose": "本窗协调发表人及客户端登记", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L14-L16", "sha256_short12": "0ce45c736d3a"}
  contract: {"source": "C268", "lines": [197, 199], "purpose": "正式 268 的内容与固定题域入口", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L197-L199", "sha256_short12": "2864e40ff401"}
  contract_identity: {"source": "C268", "lines": [7, 16], "purpose": "正式 268 设计和协调发表的原署", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L7-L16", "sha256_short12": "d25bf69303a8"}
  contract_outputs: {"source": "C268", "lines": [320, 335], "purpose": "六件组成、补正与材料规则", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L320-L335", "sha256_short12": "215379a5befa"}
  contract_author_role: {"source": "C268", "lines": [337, 345], "purpose": "本批作者接收、G00 与写后 G04 分工", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L337-L345", "sha256_short12": "46581f72e6a3"}
  acceptance_197: {"source": "R197", "lines": [79, 89], "purpose": "197 技术和正式裁定、采纳、原件、停笔", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L79-L89", "sha256_short12": "e80c38d0a0e4"}
  adoption_identity: {"source": "R197", "lines": [29, 56], "purpose": "197 作者、独审、设计与发表各不同职责", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L29-L56", "sha256_short12": "2cdcbb62b823"}
  original_197: {"source": "R197", "lines": [160, 163], "purpose": "197 具名独审裁定及两席 P6", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L160-L163", "sha256_short12": "e2e65f247cd0", "original_lines": [70, 73]}
  original_197_signature: {"source": "R197", "lines": [240, 240], "purpose": "197 独审本人署名", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L240", "sha256_short12": "40ad56cc8ceb", "original_lines": [150, 150]}
  previous_ledger: {"source": "R197", "lines": [238, 238], "purpose": "197 审后 35/5/47 的原行", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L238", "sha256_short12": "2f7698b52c39", "original_lines": [148, 148]}
  197_ledger: {"source": "D197", "lines": [140, 144], "purpose": "197 作者冻结账原字段", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L140-L144", "sha256_short12": "b4bb920f8118"}
  checkpoint_198: {"source": "K197", "lines": [77, 103], "purpose": "198 发布快照、入口及条件式 2/5", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L77-L103", "sha256_short12": "0e9cffff4d77"}
  startup: {"source": "P02", "lines": [6, 6], "purpose": "公约开工原句", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/conventions.md#L6", "sha256_short12": "35a326e1d050", "data": "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"}
  startup_direct_master: {"source": "P02_MASTER", "lines": [6, 6], "purpose": "实时 master 上的相同启动原句", "target": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6", "sha256_short12": "35a326e1d050", "data": "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"}
  P6_rule: {"source": "P03", "lines": [55, 65], "purpose": "本批采用的 P6 程序", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65", "sha256_short12": "f3b00d9d6555"}
  P9_gate: {"source": "P03", "lines": [77, 93], "purpose": "可读闸门范围", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L93", "sha256_short12": "4b3cc513cb1a"}
  flag_scope: {"source": "FLAG_T", "lines": [29, 35], "purpose": "固定 options_flags 可见的选项上下文", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L29-L35", "sha256_short12": "e12bcbe408d0"}
  rule_00: {"source": "P00", "lines": [1, 610], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L1-L610", "sha256_short12": "199d80aca4e3"}
  rule_01: {"source": "P01", "lines": [1, 52], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/README.md#L1-L52", "sha256_short12": "3eacc59b473a"}
  rule_02: {"source": "P02", "lines": [1, 63], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/conventions.md#L1-L63", "sha256_short12": "78cf52c177ed"}
  rule_03: {"source": "P03", "lines": [1, 117], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L1-L117", "sha256_short12": "3a38f239f4a8"}
  rule_04: {"source": "P04", "lines": [1, 108], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L1-L108", "sha256_short12": "87611ad53e68"}
  rule_05: {"source": "P05", "lines": [1, 41], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md#L1-L41", "sha256_short12": "9fbdaf9a174b"}
  rule_06: {"source": "P06", "lines": [1, 45], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L1-L45", "sha256_short12": "3c4665950f27"}
  rule_07: {"source": "P07", "lines": [1, 79], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L1-L79", "sha256_short12": "a60f26834a71"}
  rule_08: {"source": "P08", "lines": [1, 68], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L1-L68", "sha256_short12": "4170527390d2"}
  rule_09: {"source": "P09", "lines": [1, 58], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md#L1-L58", "sha256_short12": "e2f8e1ad062d"}
  rule_10: {"source": "P10", "lines": [1, 65], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md#L1-L65", "sha256_short12": "256e51a561a5"}
  rule_11: {"source": "P11", "lines": [1, 68], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md#L1-L68", "sha256_short12": "94610f2cbccc"}
  rule_12: {"source": "P12", "lines": [1, 140], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md#L1-L140", "sha256_short12": "b48ecd092860"}
  rule_13: {"source": "P13", "lines": [1, 59], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L1-L59", "sha256_short12": "078c013e797e"}
  rule_14: {"source": "P14", "lines": [1, 67], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md#L1-L67", "sha256_short12": "15df133f06ce"}
  rule_15: {"source": "P15", "lines": [1, 122], "purpose": "本席全文实际读取", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md#L1-L122", "sha256_short12": "5663f6a293fe"}
  FLAG_T: {"source": "FLAG_T", "lines": [32, 32], "purpose": "分支金丝雀原句", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32", "sha256_short12": "eaff0a1510e6", "data": "\t-m64 -mcmodel=kernel -fverbose-asm \\"}
  PAN_T: {"source": "PAN_T", "lines": [79, 79], "purpose": "分支金丝雀原句", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79", "sha256_short12": "fbc05cdd7f27", "data": "\tthis_cpu = smp_processor_id();"}
  FLAG_H: {"source": "FLAG_H", "lines": [32, 32], "purpose": "分支金丝雀原句", "target": "https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32", "sha256_short12": "7d1829eaf4fa", "data": "\t-m64 -mcmodel=large -fverbose-asm \\"}
  PAN_H: {"source": "PAN_H", "lines": [79, 79], "purpose": "分支金丝雀原句", "target": "https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79", "sha256_short12": "274d8814828a", "data": "\tthis_cpu = raw_smp_processor_id();"}
  FLAG_M: {"source": "FLAG_M", "lines": [32, 32], "purpose": "分支金丝雀原句", "target": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32", "sha256_short12": "eaff0a1510e6", "data": "\t-m64 -mcmodel=kernel -fverbose-asm \\"}
  PAN_M: {"source": "PAN_M", "lines": [79, 79], "purpose": "分支金丝雀原句", "target": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79", "sha256_short12": "fbc05cdd7f27", "data": "\tthis_cpu = smp_processor_id();"}
R197_01:
  qualified_id: CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01
  status: 已补正，待独审
  entries:
  - key: author_scope
    original:
      source: M197
      lines:
      - 60
      - 60
      purpose: 197 原用途和原字段
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L60
      sha256_short12: 69e622f240f1
      data:
        source: C267
        lines:
        - 441
        - 456
        field: 六件分工、逐件署名和结果回读条款
        data:
          file: MANIFEST.md
          phase: 2
          deliverables:
          - MANIFEST.md
          - kernel-ata-sct-capabilities.md
          - facts-and-boundaries.yaml
          - kernel-ata-sct-capabilities-paths.dot
          - deferred-findings.yaml
          - evidence.md
        excerpt_sha256_short12: cc9e526f0252
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456
    old_target_role: 各件交付职责
    old_target:
      source: C267
      lines:
      - 441
      - 456
      purpose: 原窗的实际职责约定
      target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456
      sha256_short12: cc9e526f0252
    new_direct:
      phase:
        source: C267
        lines:
        - 19
        - 19
        purpose: 历史 phase 字段
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19
        sha256_short12: ee3cdd491d4a
        data: 2
      file_and_deliverables:
        source: C267
        lines:
        - 443
        - 452
        purpose: 原文件名与六件各自职责
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L443-L452
        sha256_short12: b47fe89ece43
        data:
          file: MANIFEST.md
          deliverables:
          - MANIFEST.md
          - kernel-ata-sct-capabilities.md
          - facts-and-boundaries.yaml
          - kernel-ata-sct-capabilities-paths.dot
          - deferred-findings.yaml
          - evidence.md
  - key: author_boundary
    original:
      source: M197
      lines:
      - 61
      - 61
      purpose: 197 原用途和原字段
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L61
      sha256_short12: cdc0dfdf4135
      data:
        source: C267
        lines:
        - 464
        - 466
        field: G00、写入分工与阶段2条件
        data:
          publisher: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
          execution:
            full_local_P9: NOT_RUN
            project_programs_and_scripts: NOT_RUN
            preprocessing: NOT_RUN
            compilation_and_link: NOT_RUN
            graphviz: NOT_RUN
            VM: NOT_RUN
            device_IO: NOT_RUN
            security_tests: NOT_RUN
            project_runtime: NOT_RUN
        excerpt_sha256_short12: ed2ab6691939
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466
    old_target_role: 作者／发表人操作边界
    old_target:
      source: C267
      lines:
      - 464
      - 466
      purpose: 原窗的实际职责约定
      target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466
      sha256_short12: ed2ab6691939
    new_direct:
      publisher_binding:
        source: C267
        lines:
        - 14
        - 16
        purpose: 规范名、UUID、可见客户端
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16
        sha256_short12: 0ce45c736d3a
        data:
          canonical: MYOS2-A-X15
          task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
          client_selected: gpt-6.3-astra / ultra
      recorded_execution:
        source: M197
        lines:
        - 220
        - 228
        purpose: 197 成品本件运行状态的实际字段
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L220-L228
        sha256_short12: ff23dab80ada
        data:
          full_local_P9: NOT_RUN
          project_programs_and_scripts: NOT_RUN
          preprocessing: NOT_RUN
          compilation_and_link: NOT_RUN
          graphviz: NOT_RUN
          VM: NOT_RUN
          device_IO: NOT_RUN
          security_tests: NOT_RUN
          project_runtime: NOT_RUN
      execution_scope:
        source: C267
        lines:
        - 464
        - 466
        purpose: 原阶段、G00、G04、运行清单与交付职责
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466
        sha256_short12: ed2ab6691939
full_local_P9: "NOT_RUN"
project_programs_and_scripts: "NOT_RUN"
preprocessing: "NOT_RUN"
compilation_and_link: "NOT_RUN"
graphviz: "NOT_RUN"
VM: "NOT_RUN"
device_IO: "NOT_RUN"
security_tests: "NOT_RUN"
project_runtime: "NOT_RUN"
read_channel: "mixed"
read_channel_detail: "本人 GitHub GET 首次 G00；本机固定 Git 对象、原始回读和规则全文。"
personal_guidance_readback: {"entries": 28, "project_documents": 16, "work_order_lines": [1, 610], "MA_common_version": "1.1-r10.359", "MA_common_full_rules": "01–14、16", "Mne_scope": "接收配套及命名局部", "private_read_ledger_sha256_short12": "a1e38153fb77"}
author_G00:
  at: '2026-12-14T21:05:55+08:00'
  publisher_guard_free: true
  refs:
    lead:
      ref: refs/heads/agent/MYOS2-LEAD-002
      commit_short12: dcf12cf07ceb
      tree_short12: e7bd886d2c69
      commit_navigation: https://github.com/08822407d/MyOS2/commit/dcf12cf07ceb
    exec:
      ref: refs/heads/claude/dazzling-cori-q0dnyt
      commit_short12: cc6afad68774
      tree_short12: 1f4165371191
      commit_navigation: https://github.com/08822407d/MyOS2/commit/cc6afad68774
    time:
      ref: refs/heads/time
      commit_short12: a039d9803ade
      tree_short12: fa8d26ffa2cf
      commit_navigation: https://github.com/08822407d/MyOS2/commit/a039d9803ade
    master:
      ref: refs/heads/master
      commit_short12: 265f8a5a04cd
      tree_short12: 6573fbc8756d
      commit_navigation: https://github.com/08822407d/MyOS2/commit/265f8a5a04cd
  historical_master:
    scope: 历史工作树与配对金丝雀
    commit_short12: e8e60cd19540
    tree_short12: 80e16693f6cf
  prs:
    '16':
      url: https://github.com/08822407d/MyOS2/pull/16
      state: open
      draft: false
      counts:
        issue-comments: 35
        reviews: 1
        inline-comments: 0
      page_lengths_through_empty:
        issue-comments:
        - 35
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      body_utf16_length: 65532
      body_fingerprint_short12: 3c8e3dd98087
      fourfield_fingerprint_short12: fb20c6335cd8
    '17':
      url: https://github.com/08822407d/MyOS2/pull/17
      state: open
      draft: true
      counts:
        issue-comments: 397
        reviews: 30
        inline-comments: 0
      page_lengths_through_empty:
        issue-comments:
        - 100
        - 100
        - 100
        - 97
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      body_utf16_length: 65507
      body_fingerprint_short12: e242a2cbaab7
      fourfield_fingerprint_short12: d4768340963b
  short_sha_source: 四条 GitHub GET 完整 ref 和核验后固定对象，公开仅列短 12。
  unique_present_markers: 361
  absent_markers: 434
  author_delivery_marker_hits: 0
  expected_exec_parent_short12: cc6afad68774
  existing_exec_non_tree_entries: 2512
  result_directory_empty: true
  release:
    release: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7699804926
    release_at: '2026-12-14T21:03:41+08:00'
    navigation: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7699808382
    navigation_at: '2026-12-14T21:03:49+08:00'
  current_window:
    window:
    - 196
    - 197
    - 198
    - 199
    - 200
    completed: 2
    X15_designs: 7
    previous_lead_G04_at: '2026-12-14T21:04:17+08:00'
    previous_release_stage: RELEASED_AND_READ_BACK
  formal_material_check: 当前发表件及原六件，分别复取固定 Git 对象并与活动工作副本和既有 API Blob 回读核同。
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
branch_canary_quotes:
  time: {"flags": "\t-m64 -mcmodel=kernel -fverbose-asm \\", "panic": "\tthis_cpu = smp_processor_id();", "matches_of_each_line": {"flags": {"time": 1, "historical_source_master": 0, "direct_master": 1}, "panic": {"time": 1, "historical_source_master": 0, "direct_master": 1}}, "flag_use": "FLAG_T", "panic_use": "PAN_T"}
  historical_source_master: {"flags": "\t-m64 -mcmodel=large -fverbose-asm \\", "panic": "\tthis_cpu = raw_smp_processor_id();", "matches_of_each_line": {"flags": {"time": 0, "historical_source_master": 1, "direct_master": 0}, "panic": {"time": 0, "historical_source_master": 1, "direct_master": 0}}, "flag_use": "FLAG_H", "panic_use": "PAN_H"}
  direct_master: {"flags": "\t-m64 -mcmodel=kernel -fverbose-asm \\", "panic": "\tthis_cpu = smp_processor_id();", "matches_of_each_line": {"flags": {"time": 1, "historical_source_master": 0, "direct_master": 1}, "panic": {"time": 1, "historical_source_master": 0, "direct_master": 1}}, "flag_use": "FLAG_M", "panic_use": "PAN_M"}
canary_status: {"historical_paired_exclusion": "PASS", "live_direct_master_exclusivity": "NOT_MET", "realtime_source_and_master_canary_blobs_equal": true, "branch_discriminator": "完整 ref、commit 及 tree"}
self_check: {"verified_claims": 4, "quotes_reconfirmed": 4, "downgraded_to_inferred": 0}
write_retry_log: "待单写发表"
artifact_bytes:
  kernel-ata-status-returns.md: {"bytes": 66902, "LF": 461, "git_blob_short12": "ea6ff3643842", "sha256_short12": "fbd8045152ad"}
  facts-and-boundaries.yaml: {"bytes": 92877, "LF": 765, "git_blob_short12": "62940e87db39", "sha256_short12": "8fd074d5a52e"}
  kernel-ata-status-returns-paths.dot: {"bytes": 31476, "LF": 299, "git_blob_short12": "2d218d87440e", "sha256_short12": "b309c8a44d2e"}
  deferred-findings.yaml: {"bytes": 100922, "LF": 418, "git_blob_short12": "2e987252e037", "sha256_short12": "fea5f53d413e"}
  evidence.md: {"bytes": 133272, "LF": 774, "git_blob_short12": "c5acd2b77632", "sha256_short12": "8139848947a4"}
frozen_fact_uses:
  covers: {"file": "facts-and-boundaries.yaml", "lines": [432, 432], "purpose": "两路覆盖、类型及值比较的冻结实数", "target": "facts-and-boundaries.yaml#L432", "sha256_short12": "c27ce81c9c44"}
  cases: {"file": "facts-and-boundaries.yaml", "lines": [433, 447], "purpose": "14 个具名输入及带类型的两路回填", "target": "facts-and-boundaries.yaml#L433-L447", "sha256_short12": "dccde526b014"}
  classes: {"file": "facts-and-boundaries.yaml", "lines": [448, 453], "purpose": "五类的各路计数和端点", "target": "facts-and-boundaries.yaml#L448-L453", "sha256_short12": "35eb2fb18685"}
  bits: {"file": "facts-and-boundaries.yaml", "lines": [454, 462], "purpose": "各位各接口的两路统计", "target": "facts-and-boundaries.yaml#L454-L462", "sha256_short12": "113c360350fe"}
  domain: {"file": "facts-and-boundaries.yaml", "lines": [463, 719], "purpose": "256 行两路原字及求值迹线", "target": "facts-and-boundaries.yaml#L463-L719", "sha256_short12": "03eee4b85584"}
four_current_quotes: {"file": "evidence.md", "lines": [631, 681], "purpose": "本批四处实际 P2 标签、原引文及来源", "target": "evidence.md#L631-L681", "sha256_short12": "6ff3788a549d"}
two_frozen_graphs: {"file": "evidence.md", "lines": [686, 757], "purpose": "冻结后实际从两图回读的 52 笔逐边明细", "target": "evidence.md#L686-L757", "sha256_short12": "8ff97ca731a7"}
197_named_original_in_actual_adoption: {"fixed_publication": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md", "matching_copies": 1, "offset_bytes": 4421, "first_physical_line": 91, "last_physical_line": 240, "bytes": 28392, "LF": 150, "sha256_short12": "f5bc8b5821d8", "ranges_relative_to_original": {"original_identity": [7, 15], "author_g04": [24, 27], "verdict_p6": [70, 73], "verdict_ledger": [78, 96], "R196-01": [130, 130], "R196-02": [132, 132], "R196-03": [134, 134], "R197-01": [138, 138], "R197-02": [140, 140], "R197-03": [142, 142], "R197-04": [144, 144], "R197-05": [146, 146], "final_ledger": [148, 148], "signature": [150, 150]}, "ranges_in_adoption_file": {"original_identity": [97, 105], "author_g04": [114, 117], "verdict_p6": [160, 163], "verdict_ledger": [168, 186], "R196-01": [220, 220], "R196-02": [222, 222], "R196-03": [224, 224], "R197-01": [228, 228], "R197-02": [230, 230], "R197-03": [232, 232], "R197-04": [234, 234], "R197-05": [236, 236], "final_ledger": [238, 238], "signature": [240, 240]}}
R197_02:
  qualified_id: CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02
  status: 已补正，待独审
  entries:
    actual_contract:
      original:
        source: M197
        lines:
        - 63
        - 63
        purpose: 旧用途、完整原 data 与实际指向
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L63
        sha256_short12: 8e2a8d125f61
        data:
          source: C267
          lines:
          - 330
          - 342
          field: 实际发表的合同、前签闭及审后账
          data:
            source_pin: a039d9803ade
            lead_published: 5b549d906a7a
            prior: PASS_BOUNDED_SOURCE_MODEL / RETURN_DOCUMENTATION
            D00:
            - R196-01
            - R196-02
            - R196-03
          excerpt_sha256_short12: 76522a390fdb
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L330-L342
      original_scope:
        source: C267
        lines:
        - 330
        - 342
        purpose: 原目标覆盖的内容
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L330-L342
        sha256_short12: 76522a390fdb
      direct_fields:
        source_pin:
          source: C267
          lines:
          - 19
          - 23
          purpose: 历史固定源码 pin
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19-L23
          sha256_short12: c76b3c8d0665
          data: a039d9803ade
        lead_published:
          data: 5b549d906a7a
          commit_object: https://github.com/08822407d/MyOS2/commit/5b549d906a7a
          contract_blob_short12: 7ada34eeabcf
          readback: H3
        prior:
          source: C267
          lines:
          - 56
          - 57
          purpose: 技术与正式裁定原字段
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L56-L57
          sha256_short12: 73dbf156e3a2
          data: PASS_BOUNDED_SOURCE_MODEL / RETURN_DOCUMENTATION
        D00:
          source: C267
          lines:
          - 84
          - 87
          purpose: 三项 D00 的原顺序
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L84-L87
          sha256_short12: b096f499c091
          data:
          - R196-01
          - R196-02
          - R196-03
    prior_adoption:
      original:
        source: M197
        lines:
        - 64
        - 64
        purpose: 旧用途、完整原 data 与实际指向
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L64
        sha256_short12: e2c8824322d4
        data:
          source: R196
          lines:
          - 78
          - 86
          field: 196 独审裁定及 X15 采纳职责
          data:
            technical: PASS_BOUNDED_SOURCE_MODEL
            formal: RETURN_DOCUMENTATION
            author_P6: 4/4/0
            independent_P6: 4/4/0
            closed:
            - R195-01
            - R195-02
            D00:
            - R196-01
            - R196-02
            - R196-03
          excerpt_sha256_short12: ff14a33b04a2
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L78-L86
      original_scope:
        source: R196
        lines:
        - 78
        - 86
        purpose: 原目标覆盖的内容
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L78-L86
        sha256_short12: ff14a33b04a2
      direct_fields:
        technical:
          source: R196
          lines:
          - 58
          - 58
          purpose: 技术裁定字段
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L58
          sha256_short12: 99366701a7fc
          data: PASS_BOUNDED_SOURCE_MODEL
        formal:
          source: R196
          lines:
          - 59
          - 59
          purpose: 正式裁定字段
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L59
          sha256_short12: 468ae8c48fde
          data: RETURN_DOCUMENTATION
        author_P6:
          source: R196
          lines:
          - 60
          - 60
          purpose: 196 原作者 P6
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L60
          sha256_short12: 43e8f8ab97bd
          data: 4/4/0
        independent_P6:
          source: R196
          lines:
          - 61
          - 61
          purpose: 196 独审 P6
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L61
          sha256_short12: 31cca092bed9
          data: 4/4/0
        D00:
          source: R196
          lines:
          - 64
          - 67
          purpose: 当时开放三项
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L64-L67
          sha256_short12: b096f499c091
          data:
          - R196-01
          - R196-02
          - R196-03
        closed:
          source: R196
          lines:
          - 68
          - 70
          purpose: 当时签闭两项
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L68-L70
          sha256_short12: 258d53bc2d04
          data:
          - R195-01
          - R195-02
    actual_checkpoint:
      original:
        source: M197
        lines:
        - 68
        - 68
        purpose: 旧用途、完整原 data 与实际指向
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L68
        sha256_short12: 452550adb6ce
        data:
          source: K196
          lines:
          - 76
          - 96
          field: 196 裁定、267 发令、计数及发表回读入口
          data:
            release_status: RELEASED_AND_READ_BACK
            window_progress: 1/5
          excerpt_sha256_short12: 10348b805235
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L76-L96
      original_scope:
        source: K196
        lines:
        - 76
        - 96
        purpose: 原目标覆盖的内容
        target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L76-L96
        sha256_short12: 10348b805235
      publication:
        original_field:
          source: K196
          lines:
          - 74
          - 74
          purpose: 检查点刊出时的 G04
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L74
          sha256_short12: 807c85ba37bb
          data: PENDING_POST_PUBLICATION
        release:
          release: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7698282868
          release_at: '2026-12-14T20:09:26+08:00'
          navigation: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7698286160
          navigation_at: '2026-12-14T20:09:34+08:00'
        conditional_progress:
          source: K196
          lines:
          - 99
          - 100
          purpose: 发表时的条件式计数
          target: https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L99-L100
          sha256_short12: 8706c8b9e3c4
          data: 1/5
      after_readback:
        release_status: RELEASED_AND_READ_BACK
        readback_at: '2026-12-14T20:10:01+08:00'
        window_progress: 1/5
        status: PASS
        short_commit: 5b549d906a7a
        receipts:
          H1:
            path_relative_to_window: round-196/state.json
            sha256_short12: fa8e4f72bea1
            fields:
              /lead_G04/status: PASS
              /lead_G04/at: '2026-12-14T20:10:01+08:00'
              /lead_G04/commit: 5b549d906a7a
              /lead_G04/comment_url: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7698282868
              /successor/stage: RELEASED_AND_READ_BACK
              /successor/nav_comment: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7698286160
          H2:
            path_relative_to_window: round-196/after-lead/verified.json
            sha256_short12: b1bd64d90ec3
            fields:
              /at: '2026-12-14T20:10:01+08:00'
              /stage: after-lead
              /refs:
                lead: 5b549d906a7a
                exec: c1f4a50dcee0
                time: a039d9803ade
                master: 265f8a5a04cd
              /prs:
                '16':
                  counts:
                    issue-comments: 34
                    inline-comments: 0
                    reviews: 1
                  pages:
                    issue-comments:
                    - 34
                    - 0
                    inline-comments:
                    - 0
                    reviews:
                    - 1
                    - 0
                '17':
                  counts:
                    issue-comments: 395
                    inline-comments: 0
                    reviews: 30
                  pages:
                    issue-comments:
                    - 100
                    - 100
                    - 100
                    - 95
                    - 0
                    inline-comments:
                    - 0
                    reviews:
                    - 30
                    - 0
              /all_prior_discussion_equal: true
          H3:
            path_relative_to_window: round-196/after-lead/objects/verified.json
            sha256_short12: 8cd31454ade7
            fields:
              /commit: 5b549d906a7a
              /files:
              - path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
                blob: 8c744286ab5f
                bytes: 39623
                LF: 319
              - path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md
                blob: ceb7173a420a
                bytes: 9289
                LF: 155
              - path: agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md
                blob: 7ada34eeabcf
                bytes: 76805
                LF: 468
              /fixed_active_API_equal: true
              /old_entries_frozen_or_explicit_append: true
          H4:
            path_relative_to_window: safe-point-after-196.json
            sha256_short12: 507c43740bf9
            fields:
              /window:
              - 196
              - 197
              - 198
              - 199
              - 200
              /completed: 1
              /rounds/0/readback_at: '2026-12-14T20:10:01+08:00'
              /current_designs/X15: 6
R197_03:
  qualified_id: CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03
  status: 已补正，待独审
  original_key: P03_P6
  original:
    source: M197
    lines:
    - 73
    - 73
    purpose: 197 本件原用途、原 data 与原目标
    target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L73
    sha256_short12: b89159473fd5
    data:
      source: P03
      lines:
      - 55
      - 65
      field: 正式短引文重数依据
      data:
        verified_claims: 5
        quotes_reconfirmed: 5
        downgraded_to_inferred: 0
      excerpt_sha256_short12: f3b00d9d6555
      target: https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65
  rule:
    source: P03_OLD
    lines:
    - 55
    - 65
    purpose: 原版本给 n/m/k 的含义以及 m+k=n
    target: https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65
    sha256_short12: f3b00d9d6555
    data: n 为标签数，m 为回源重核数，k 为降级数。m+k=n。
  historical_author:
    source: M197
    lines:
    - 214
    - 214
    purpose: EXEC-57 本人自报
    target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L214
    sha256_short12: 4ea2323e27fd
    data:
      verified_claims: 5
      quotes_reconfirmed: 5
      downgraded_to_inferred: 0
  historical_independent:
    source: R197
    lines:
    - 160
    - 163
    purpose: REVIEW-197 原件相对 L72–73 的两席 P6
    target: https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L160-L163
    sha256_short12: e2e65f247cd0
    data: 5/5/0
    original_lines:
    - 70
    - 73
  remeasured_by_198_author:
    verified_claims: 5
    quotes_reconfirmed: 5
    downgraded_to_inferred: 0
  counts_per_197_file:
    M:
      tag: 0
      inferred: 0
    T:
      tag: 0
      inferred: 0
    F:
      tag: 0
      inferred: 0
    G:
      tag: 0
      inferred: 0
    D:
      tag: 0
      inferred: 0
    E:
      tag: 5
      inferred: 0
  five_actual_quote_windows:
  - id: Q1
    symbol: ata_id_sct_data_tables
    evidence_use:
      source: E197
      lines:
      - 195
      - 199
      purpose: 197 实际标记及原字节引文
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L195-L199
      sha256_short12: 659b72462b56
    source_use:
      source: ATA
      lines:
      - 781
      - 781
      purpose: 固定 ata.h 中的原字节
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L781
      sha256_short12: 44f9680ffec7
    bytes: 61
    TAB: 2
    LF: 1
    sha256_short12: 44f9680ffec7
  - id: Q2
    symbol: ata_id_sct_features_ctrl
    evidence_use:
      source: E197
      lines:
      - 205
      - 209
      purpose: 197 实际标记及原字节引文
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L205-L209
      sha256_short12: 7419f1869016
    source_use:
      source: ATA
      lines:
      - 785
      - 785
      purpose: 固定 ata.h 中的原字节
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L785
      sha256_short12: 934261c05224
    bytes: 61
    TAB: 2
    LF: 1
    sha256_short12: 934261c05224
  - id: Q3
    symbol: ata_id_sct_error_recovery_ctrl
    evidence_use:
      source: E197
      lines:
      - 215
      - 219
      purpose: 197 实际标记及原字节引文
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L215-L219
      sha256_short12: 09f69816dc80
    source_use:
      source: ATA
      lines:
      - 789
      - 789
      purpose: 固定 ata.h 中的原字节
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L789
      sha256_short12: c649dc17a226
    bytes: 61
    TAB: 2
    LF: 1
    sha256_short12: c649dc17a226
  - id: Q4
    symbol: ata_id_sct_long_sector_access
    evidence_use:
      source: E197
      lines:
      - 225
      - 229
      purpose: 197 实际标记及原字节引文
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L225-L229
      sha256_short12: 05a51b1f5107
    source_use:
      source: ATA
      lines:
      - 793
      - 793
      purpose: 固定 ata.h 中的原字节
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L793
      sha256_short12: 068fdc5b29ea
    bytes: 61
    TAB: 2
    LF: 1
    sha256_short12: 068fdc5b29ea
  - id: Q5
    symbol: ata_id_sct_supported
    evidence_use:
      source: E197
      lines:
      - 235
      - 239
      purpose: 197 实际标记及原字节引文
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L235-L239
      sha256_short12: a777eb60c76f
    source_use:
      source: ATA
      lines:
      - 797
      - 797
      purpose: 固定 ata.h 中的原字节
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L797
      sha256_short12: 6485ccc607e9
    bytes: 61
    TAB: 2
    LF: 1
    sha256_short12: 6485ccc607e9
R197_04:
  qualified_id: CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04
  status: 已补正，待独审
  entries:
  - occurrence: 11
    old_target: evidence.md#L125-L130
    old_direct_destination:
      source: E197
      lines:
      - 125
      - 130
      purpose: 旧目标实际只提供引文登记
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130
      sha256_short12: 906a8b3af210
    original_link:
      source: M197
      lines:
      - 376
      - 376
      purpose: 旧正文的这一处可见链接
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L376
      sha256_short12: 72a375979325
      data:
        occurrence: 11
        physical_line: 376
        label: 五个源码短窗及独立图取数
        target: evidence.md#L125-L130
    original_registration:
      source: M197
      lines:
      - 256
      - 256
      purpose: 第同序旧登记
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L256
      sha256_short12: eb07be510c62
      data:
        occurrence: 11
        physical_line: 376
        source_use: formal_sources
        label: 五个源码短窗及独立图取数
        target: evidence.md#L125-L130
    old_formal_sources:
      source: M197
      lines:
      - 200
      - 200
      purpose: 旧键原登记
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L200
      sha256_short12: 8537bb72855f
      data:
        path: evidence.md
        lines:
        - 125
        - 130
        field: 五个正式短窗口径
        excerpt_sha256_short12: 906a8b3af210
        target: evidence.md#L125-L130
    new_direct_quote_data:
      declarations:
        source: E197
        lines:
        - 125
        - 130
        purpose: Q1–Q5 登记
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130
        sha256_short12: 906a8b3af210
      body:
        source: E197
        lines:
        - 193
        - 241
        purpose: 旧 Q1–Q5 五处正文
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241
        sha256_short12: 93e2a2d74890
      windows:
      - id: Q1
        symbol: ata_id_sct_data_tables
        evidence_use:
          source: E197
          lines:
          - 195
          - 199
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L195-L199
          sha256_short12: 659b72462b56
        source_use:
          source: ATA
          lines:
          - 781
          - 781
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L781
          sha256_short12: 44f9680ffec7
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: 44f9680ffec7
      - id: Q2
        symbol: ata_id_sct_features_ctrl
        evidence_use:
          source: E197
          lines:
          - 205
          - 209
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L205-L209
          sha256_short12: 7419f1869016
        source_use:
          source: ATA
          lines:
          - 785
          - 785
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L785
          sha256_short12: 934261c05224
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: 934261c05224
      - id: Q3
        symbol: ata_id_sct_error_recovery_ctrl
        evidence_use:
          source: E197
          lines:
          - 215
          - 219
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L215-L219
          sha256_short12: 09f69816dc80
        source_use:
          source: ATA
          lines:
          - 789
          - 789
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L789
          sha256_short12: c649dc17a226
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: c649dc17a226
      - id: Q4
        symbol: ata_id_sct_long_sector_access
        evidence_use:
          source: E197
          lines:
          - 225
          - 229
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L225-L229
          sha256_short12: 05a51b1f5107
        source_use:
          source: ATA
          lines:
          - 793
          - 793
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L793
          sha256_short12: 068fdc5b29ea
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: 068fdc5b29ea
      - id: Q5
        symbol: ata_id_sct_supported
        evidence_use:
          source: E197
          lines:
          - 235
          - 239
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L235-L239
          sha256_short12: a777eb60c76f
        source_use:
          source: ATA
          lines:
          - 797
          - 797
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L797
          sha256_short12: 6485ccc607e9
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: 6485ccc607e9
    new_direct_graph_data:
      facts-and-boundaries.yaml:
        evidence_fields:
          source: E197
          lines:
          - 123
          - 123
          purpose: 本图原来的 10 笔取数
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L123
          sha256_short12: 999d5bd4d293
        evidence_body:
          source: E197
          lines:
          - 253
          - 262
          purpose: 本图 10 笔逐边正文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L253-L262
          sha256_short12: fa119d91a9e6
        source_graph_edges:
          source: F197
          lines:
          - 151
          - 155
          purpose: 本图五条有向边
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L151-L155
          sha256_short12: 7abd9aa63e78
        samples:
        - case: T02
          W206: '0001'
          edge: G1
          through_edge: false
          bool_return: false
          edge_use:
            source: F197
            lines:
            - 151
            - 151
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L151
            sha256_short12: 32a6834b4414
          case_input_source:
            source: F197
            lines:
            - 44
            - 44
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L44
            sha256_short12: 523a451671f9
          key_lines:
          - 42
          - 37
          - 56
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L780-L782
          evidence_body_row:
            source: E197
            lines:
            - 253
            - 253
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L253
            sha256_short12: a857f5b44105
        - case: T02
          W206: '0001'
          edge: G2
          through_edge: false
          bool_return: false
          edge_use:
            source: F197
            lines:
            - 152
            - 152
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L152
            sha256_short12: 0f220850c85e
          case_input_source:
            source: F197
            lines:
            - 44
            - 44
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L44
            sha256_short12: 523a451671f9
          key_lines:
          - 42
          - 37
          - 59
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L784-L786
          evidence_body_row:
            source: E197
            lines:
            - 254
            - 254
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L254
            sha256_short12: 5f08a3690937
        - case: T02
          W206: '0001'
          edge: G3
          through_edge: false
          bool_return: false
          edge_use:
            source: F197
            lines:
            - 153
            - 153
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L153
            sha256_short12: 59d622e535ba
          case_input_source:
            source: F197
            lines:
            - 44
            - 44
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L44
            sha256_short12: 523a451671f9
          key_lines:
          - 42
          - 37
          - 62
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L788-L790
          evidence_body_row:
            source: E197
            lines:
            - 255
            - 255
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L255
            sha256_short12: 0cfcba2a5ab7
        - case: T02
          W206: '0001'
          edge: G4
          through_edge: false
          bool_return: false
          edge_use:
            source: F197
            lines:
            - 154
            - 154
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L154
            sha256_short12: 69f39e92b1a9
          case_input_source:
            source: F197
            lines:
            - 44
            - 44
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L44
            sha256_short12: 523a451671f9
          key_lines:
          - 42
          - 37
          - 65
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L792-L794
          evidence_body_row:
            source: E197
            lines:
            - 256
            - 256
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L256
            sha256_short12: 74686fee0e0a
        - case: T02
          W206: '0001'
          edge: G5
          through_edge: true
          bool_return: true
          edge_use:
            source: F197
            lines:
            - 155
            - 155
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L155
            sha256_short12: 94c3ef612782
          case_input_source:
            source: F197
            lines:
            - 44
            - 44
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L44
            sha256_short12: 523a451671f9
          key_lines:
          - 42
          - 37
          - 68
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L796-L798
          evidence_body_row:
            source: E197
            lines:
            - 257
            - 257
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L257
            sha256_short12: b8070abe0077
        - case: T08
          W206: 003A
          edge: G1
          through_edge: true
          bool_return: true
          edge_use:
            source: F197
            lines:
            - 151
            - 151
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L151
            sha256_short12: 32a6834b4414
          case_input_source:
            source: F197
            lines:
            - 50
            - 50
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L50
            sha256_short12: a768908527b4
          key_lines:
          - 42
          - 37
          - 56
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L780-L782
          evidence_body_row:
            source: E197
            lines:
            - 258
            - 258
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L258
            sha256_short12: 21aa5d223fe7
        - case: T08
          W206: 003A
          edge: G2
          through_edge: true
          bool_return: true
          edge_use:
            source: F197
            lines:
            - 152
            - 152
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L152
            sha256_short12: 0f220850c85e
          case_input_source:
            source: F197
            lines:
            - 50
            - 50
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L50
            sha256_short12: a768908527b4
          key_lines:
          - 42
          - 37
          - 59
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L784-L786
          evidence_body_row:
            source: E197
            lines:
            - 259
            - 259
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L259
            sha256_short12: 70671aabdf91
        - case: T08
          W206: 003A
          edge: G3
          through_edge: true
          bool_return: true
          edge_use:
            source: F197
            lines:
            - 153
            - 153
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L153
            sha256_short12: 59d622e535ba
          case_input_source:
            source: F197
            lines:
            - 50
            - 50
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L50
            sha256_short12: a768908527b4
          key_lines:
          - 42
          - 37
          - 62
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L788-L790
          evidence_body_row:
            source: E197
            lines:
            - 260
            - 260
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L260
            sha256_short12: af2d29c68f20
        - case: T08
          W206: 003A
          edge: G4
          through_edge: true
          bool_return: true
          edge_use:
            source: F197
            lines:
            - 154
            - 154
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L154
            sha256_short12: 69f39e92b1a9
          case_input_source:
            source: F197
            lines:
            - 50
            - 50
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L50
            sha256_short12: a768908527b4
          key_lines:
          - 42
          - 37
          - 65
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L792-L794
          evidence_body_row:
            source: E197
            lines:
            - 261
            - 261
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L261
            sha256_short12: 9aa19c1b8ad5
        - case: T08
          W206: 003A
          edge: G5
          through_edge: false
          bool_return: false
          edge_use:
            source: F197
            lines:
            - 155
            - 155
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L155
            sha256_short12: 94c3ef612782
          case_input_source:
            source: F197
            lines:
            - 50
            - 50
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L50
            sha256_short12: a768908527b4
          key_lines:
          - 42
          - 37
          - 68
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L796-L798
          evidence_body_row:
            source: E197
            lines:
            - 262
            - 262
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L262
            sha256_short12: bd8ca18b3e33
      kernel-ata-sct-capabilities-paths.dot:
        evidence_fields:
          source: E197
          lines:
          - 124
          - 124
          purpose: 本图原来的 10 笔取数
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L124
          sha256_short12: d05e34721fb7
        evidence_body:
          source: E197
          lines:
          - 270
          - 279
          purpose: 本图 10 笔逐边正文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L270-L279
          sha256_short12: 04ced65187e5
        source_graph_edges:
          source: G197
          lines:
          - 91
          - 95
          purpose: 本图五条有向边
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L91-L95
          sha256_short12: 25f310f9fc67
        samples:
        - case: T02
          W206: '0001'
          edge: G1
          through_edge: false
          bool_return: false
          edge_use:
            source: G197
            lines:
            - 91
            - 91
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L91
            sha256_short12: 656eed77f6cd
          case_input_source:
            source: G197
            lines:
            - 46
            - 46
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L46
            sha256_short12: 523a451671f9
          key_lines:
          - 44
          - 39
          - 58
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L780-L782
          evidence_body_row:
            source: E197
            lines:
            - 270
            - 270
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L270
            sha256_short12: c726e3e77ab2
        - case: T02
          W206: '0001'
          edge: G2
          through_edge: false
          bool_return: false
          edge_use:
            source: G197
            lines:
            - 92
            - 92
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L92
            sha256_short12: 472d13518cf6
          case_input_source:
            source: G197
            lines:
            - 46
            - 46
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L46
            sha256_short12: 523a451671f9
          key_lines:
          - 44
          - 39
          - 59
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L784-L786
          evidence_body_row:
            source: E197
            lines:
            - 271
            - 271
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L271
            sha256_short12: 9dfb22702ef3
        - case: T02
          W206: '0001'
          edge: G3
          through_edge: false
          bool_return: false
          edge_use:
            source: G197
            lines:
            - 93
            - 93
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L93
            sha256_short12: 5730d3cf55a9
          case_input_source:
            source: G197
            lines:
            - 46
            - 46
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L46
            sha256_short12: 523a451671f9
          key_lines:
          - 44
          - 39
          - 60
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L788-L790
          evidence_body_row:
            source: E197
            lines:
            - 272
            - 272
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L272
            sha256_short12: 490e368f84ab
        - case: T02
          W206: '0001'
          edge: G4
          through_edge: false
          bool_return: false
          edge_use:
            source: G197
            lines:
            - 94
            - 94
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L94
            sha256_short12: a4823f826f3c
          case_input_source:
            source: G197
            lines:
            - 46
            - 46
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L46
            sha256_short12: 523a451671f9
          key_lines:
          - 44
          - 39
          - 61
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L792-L794
          evidence_body_row:
            source: E197
            lines:
            - 273
            - 273
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L273
            sha256_short12: 2d36d6eb9c20
        - case: T02
          W206: '0001'
          edge: G5
          through_edge: true
          bool_return: true
          edge_use:
            source: G197
            lines:
            - 95
            - 95
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L95
            sha256_short12: e4fe80905cd3
          case_input_source:
            source: G197
            lines:
            - 46
            - 46
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L46
            sha256_short12: 523a451671f9
          key_lines:
          - 44
          - 39
          - 62
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L796-L798
          evidence_body_row:
            source: E197
            lines:
            - 274
            - 274
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L274
            sha256_short12: b51cee04c321
        - case: T08
          W206: 003A
          edge: G1
          through_edge: true
          bool_return: true
          edge_use:
            source: G197
            lines:
            - 91
            - 91
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L91
            sha256_short12: 656eed77f6cd
          case_input_source:
            source: G197
            lines:
            - 52
            - 52
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L52
            sha256_short12: a768908527b4
          key_lines:
          - 44
          - 39
          - 58
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L780-L782
          evidence_body_row:
            source: E197
            lines:
            - 275
            - 275
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L275
            sha256_short12: 95961331e73a
        - case: T08
          W206: 003A
          edge: G2
          through_edge: true
          bool_return: true
          edge_use:
            source: G197
            lines:
            - 92
            - 92
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L92
            sha256_short12: 472d13518cf6
          case_input_source:
            source: G197
            lines:
            - 52
            - 52
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L52
            sha256_short12: a768908527b4
          key_lines:
          - 44
          - 39
          - 59
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L784-L786
          evidence_body_row:
            source: E197
            lines:
            - 276
            - 276
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L276
            sha256_short12: fd1670061391
        - case: T08
          W206: 003A
          edge: G3
          through_edge: true
          bool_return: true
          edge_use:
            source: G197
            lines:
            - 93
            - 93
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L93
            sha256_short12: 5730d3cf55a9
          case_input_source:
            source: G197
            lines:
            - 52
            - 52
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L52
            sha256_short12: a768908527b4
          key_lines:
          - 44
          - 39
          - 60
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L788-L790
          evidence_body_row:
            source: E197
            lines:
            - 277
            - 277
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L277
            sha256_short12: fd3b7b8d9d39
        - case: T08
          W206: 003A
          edge: G4
          through_edge: true
          bool_return: true
          edge_use:
            source: G197
            lines:
            - 94
            - 94
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L94
            sha256_short12: a4823f826f3c
          case_input_source:
            source: G197
            lines:
            - 52
            - 52
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L52
            sha256_short12: a768908527b4
          key_lines:
          - 44
          - 39
          - 61
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L792-L794
          evidence_body_row:
            source: E197
            lines:
            - 278
            - 278
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L278
            sha256_short12: d68da60683d5
        - case: T08
          W206: 003A
          edge: G5
          through_edge: false
          bool_return: false
          edge_use:
            source: G197
            lines:
            - 95
            - 95
            purpose: 旧图的原边
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L95
            sha256_short12: e4fe80905cd3
          case_input_source:
            source: G197
            lines:
            - 52
            - 52
            purpose: 旧图的原输入值
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L52
            sha256_short12: a768908527b4
          key_lines:
          - 44
          - 39
          - 62
          key_targets:
          - https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L404-L417
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L95
          - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L796-L798
          evidence_body_row:
            source: E197
            lines:
            - 279
            - 279
            purpose: 旧证据逐案取数行
            target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L279
            sha256_short12: 33fedf64d816
  - occurrence: 14
    old_target: evidence.md#L125-L130
    old_direct_destination:
      source: E197
      lines:
      - 125
      - 130
      purpose: 旧目标实际只提供引文登记
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130
      sha256_short12: 906a8b3af210
    original_link:
      source: M197
      lines:
      - 380
      - 380
      purpose: 旧正文的这一处可见链接
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L380
      sha256_short12: b0a0d4a2dd6f
      data:
        occurrence: 14
        physical_line: 380
        label: 五个实际短窗
        target: evidence.md#L125-L130
    original_registration:
      source: M197
      lines:
      - 259
      - 259
      purpose: 第同序旧登记
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L259
      sha256_short12: 6bcf2a03f6a4
      data:
        occurrence: 14
        physical_line: 380
        source_use: formal_sources
        label: 五个实际短窗
        target: evidence.md#L125-L130
    old_formal_sources:
      source: M197
      lines:
      - 200
      - 200
      purpose: 旧键原登记
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L200
      sha256_short12: 8537bb72855f
      data:
        path: evidence.md
        lines:
        - 125
        - 130
        field: 五个正式短窗口径
        excerpt_sha256_short12: 906a8b3af210
        target: evidence.md#L125-L130
    new_direct_quote_data:
      declarations:
        source: E197
        lines:
        - 125
        - 130
        purpose: Q1–Q5 登记
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130
        sha256_short12: 906a8b3af210
      body:
        source: E197
        lines:
        - 193
        - 241
        purpose: 旧 Q1–Q5 五处正文
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241
        sha256_short12: 93e2a2d74890
      windows:
      - id: Q1
        symbol: ata_id_sct_data_tables
        evidence_use:
          source: E197
          lines:
          - 195
          - 199
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L195-L199
          sha256_short12: 659b72462b56
        source_use:
          source: ATA
          lines:
          - 781
          - 781
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L781
          sha256_short12: 44f9680ffec7
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: 44f9680ffec7
      - id: Q2
        symbol: ata_id_sct_features_ctrl
        evidence_use:
          source: E197
          lines:
          - 205
          - 209
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L205-L209
          sha256_short12: 7419f1869016
        source_use:
          source: ATA
          lines:
          - 785
          - 785
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L785
          sha256_short12: 934261c05224
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: 934261c05224
      - id: Q3
        symbol: ata_id_sct_error_recovery_ctrl
        evidence_use:
          source: E197
          lines:
          - 215
          - 219
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L215-L219
          sha256_short12: 09f69816dc80
        source_use:
          source: ATA
          lines:
          - 789
          - 789
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L789
          sha256_short12: c649dc17a226
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: c649dc17a226
      - id: Q4
        symbol: ata_id_sct_long_sector_access
        evidence_use:
          source: E197
          lines:
          - 225
          - 229
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L225-L229
          sha256_short12: 05a51b1f5107
        source_use:
          source: ATA
          lines:
          - 793
          - 793
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L793
          sha256_short12: 068fdc5b29ea
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: 068fdc5b29ea
      - id: Q5
        symbol: ata_id_sct_supported
        evidence_use:
          source: E197
          lines:
          - 235
          - 239
          purpose: 197 实际标记及原字节引文
          target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L235-L239
          sha256_short12: a777eb60c76f
        source_use:
          source: ATA
          lines:
          - 797
          - 797
          purpose: 固定 ata.h 中的原字节
          target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L797
          sha256_short12: 6485ccc607e9
        bytes: 61
        TAB: 2
        LF: 1
        sha256_short12: 6485ccc607e9
R197_correction_entries:
  R197-01: {"manifest_header": "R197_01", "other_artifacts": {"kernel-ata-status-returns.md": {"file": "kernel-ata-status-returns.md", "lines": [90, 90], "purpose": "各件两笔 R197-01", "target": "kernel-ata-status-returns.md#L90", "sha256_short12": "cb666e6a9288"}, "facts-and-boundaries.yaml": {"file": "facts-and-boundaries.yaml", "lines": [89, 89], "purpose": "各件两笔 R197-01", "target": "facts-and-boundaries.yaml#L89", "sha256_short12": "cb666e6a9288"}, "kernel-ata-status-returns-paths.dot": {"file": "kernel-ata-status-returns-paths.dot", "lines": [89, 89], "purpose": "各件两笔 R197-01", "target": "kernel-ata-status-returns-paths.dot#L89", "sha256_short12": "cb666e6a9288"}, "deferred-findings.yaml": {"file": "deferred-findings.yaml", "lines": [44, 44], "purpose": "各件两笔 R197-01", "target": "deferred-findings.yaml#L44", "sha256_short12": "cb666e6a9288"}, "evidence.md": {"file": "evidence.md", "lines": [99, 99], "purpose": "各件两笔 R197-01", "target": "evidence.md#L99", "sha256_short12": "cb666e6a9288"}}}
  R197-02: {"manifest_header": "R197_02"}
  R197-03: {"manifest_header": "R197_03", "evidence": {"file": "evidence.md", "lines": [317, 317], "purpose": "证据件历史 P6 补正入口", "target": "evidence.md#L317", "sha256_short12": "9ff7d7e35737"}}
  R197-04: {"manifest_header": "R197_04"}
  R197-05: {"deferred": {"file": "deferred-findings.yaml", "lines": [218, 218], "purpose": "延期件三个独立入口", "target": "deferred-findings.yaml#L218", "sha256_short12": "e3d733be829a"}}
author_freeze_deferred_ledger: {"closed_documents": 35, "open_documents": 5, "technical_deferred": 48}
P9_readable_gate: {"P9.1": "PASS", "P9.2": "PASS_4_WINDOWS", "P9.3": "PASS", "P9.4": "PASS", "P9.5": "PASS_4_4_0", "P9.6": "N_A_EXTERNAL_CLAIMS", "P9.7": "HISTORICAL_PASS_LIVE_NOT_MET_SEPARATE_REFS", "P9.8": "PASS", "P9.9": "N_A_NO_CODE_ARTIFACT", "P9.10": "N_A_NO_CHANGE_BLOCK", "P9.11": "PASS", "P9.12": "N_A_FILES_READY", "P9.13": "PASS_4_WINDOWS", "full_local_P9": "NOT_RUN"}
body_link_ledger:
- {"occurrence": 1, "physical_line": 2158, "label": "268 固定合同", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L197-L199"}
- {"occurrence": 2, "physical_line": 2158, "label": "全域实数", "target": "facts-and-boundaries.yaml#L432"}
- {"occurrence": 3, "physical_line": 2158, "label": "逐位计数", "target": "facts-and-boundaries.yaml#L454-L462"}
- {"occurrence": 4, "physical_line": 2158, "label": "两图 52 笔实物回读", "target": "evidence.md#L686-L757"}
- {"occurrence": 5, "physical_line": 2165, "label": "kernel-ata-status-returns.md", "target": "kernel-ata-status-returns.md"}
- {"occurrence": 6, "physical_line": 2166, "label": "facts-and-boundaries.yaml", "target": "facts-and-boundaries.yaml"}
- {"occurrence": 7, "physical_line": 2167, "label": "kernel-ata-status-returns-paths.dot", "target": "kernel-ata-status-returns-paths.dot"}
- {"occurrence": 8, "physical_line": 2168, "label": "deferred-findings.yaml", "target": "deferred-findings.yaml"}
- {"occurrence": 9, "physical_line": 2169, "label": "evidence.md", "target": "evidence.md"}
- {"occurrence": 10, "physical_line": 2171, "label": "本批四个实际窗", "target": "evidence.md#L631-L681"}
- {"occurrence": 11, "physical_line": 2171, "label": "当次 P6 规约", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65"}
- {"occurrence": 12, "physical_line": 2175, "label": "198 唯一发令", "target": "https://github.com/08822407d/MyOS2/pull/17#issuecomment-7699804926"}
- {"occurrence": 13, "physical_line": 2175, "label": "PR16 原导航", "target": "https://github.com/08822407d/MyOS2/pull/16#issuecomment-7699808382"}
- {"occurrence": 14, "physical_line": 2175, "label": "同轮检查点原件", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L77-L103"}
- {"occurrence": 15, "physical_line": 2179, "label": "dcf12cf07ceb", "target": "https://github.com/08822407d/MyOS2/commit/dcf12cf07ceb"}
- {"occurrence": 16, "physical_line": 2180, "label": "cc6afad68774", "target": "https://github.com/08822407d/MyOS2/commit/cc6afad68774"}
- {"occurrence": 17, "physical_line": 2181, "label": "a039d9803ade", "target": "https://github.com/08822407d/MyOS2/commit/a039d9803ade"}
- {"occurrence": 18, "physical_line": 2182, "label": "265f8a5a04cd", "target": "https://github.com/08822407d/MyOS2/commit/265f8a5a04cd"}
- {"occurrence": 19, "physical_line": 2183, "label": "e8e60cd19540", "target": "https://github.com/08822407d/MyOS2/commit/e8e60cd19540"}
- {"occurrence": 20, "physical_line": 2187, "label": "PR16", "target": "https://github.com/08822407d/MyOS2/pull/16"}
- {"occurrence": 21, "physical_line": 2188, "label": "PR17", "target": "https://github.com/08822407d/MyOS2/pull/17"}
- {"occurrence": 22, "physical_line": 2190, "label": "time 选项", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32"}
- {"occurrence": 23, "physical_line": 2190, "label": "time panic", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79"}
- {"occurrence": 24, "physical_line": 2190, "label": "历史 master 选项", "target": "https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32"}
- {"occurrence": 25, "physical_line": 2190, "label": "历史 master panic", "target": "https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79"}
- {"occurrence": 26, "physical_line": 2190, "label": "实时 master 选项", "target": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32"}
- {"occurrence": 27, "physical_line": 2190, "label": "实时 master panic", "target": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79"}
- {"occurrence": 28, "physical_line": 2192, "label": "采纳段和原件指纹", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L79-L89"}
- {"occurrence": 29, "physical_line": 2192, "label": "具名末署", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L240"}
- {"occurrence": 30, "physical_line": 2192, "label": "第 197 批回读入口", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L77-L103"}
- {"occurrence": 31, "physical_line": 2192, "label": "实际发令", "target": "https://github.com/08822407d/MyOS2/pull/17#issuecomment-7699804926"}
- {"occurrence": 32, "physical_line": 2196, "label": "原 author_scope", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L60"}
- {"occurrence": 33, "physical_line": 2196, "label": "原六件职责", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456"}
- {"occurrence": 34, "physical_line": 2196, "label": "历史阶段字段", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19"}
- {"occurrence": 35, "physical_line": 2196, "label": "原 author_boundary", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L61"}
- {"occurrence": 36, "physical_line": 2196, "label": "原操作边界", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466"}
- {"occurrence": 37, "physical_line": 2196, "label": "历史发表人、实例和配置", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16"}
- {"occurrence": 38, "physical_line": 2198, "label": "kernel-ata-status-returns.md 的两笔补正", "target": "kernel-ata-status-returns.md#L90"}
- {"occurrence": 39, "physical_line": 2199, "label": "facts-and-boundaries.yaml 的两笔补正", "target": "facts-and-boundaries.yaml#L89"}
- {"occurrence": 40, "physical_line": 2200, "label": "kernel-ata-status-returns-paths.dot 的两笔补正", "target": "kernel-ata-status-returns-paths.dot#L89"}
- {"occurrence": 41, "physical_line": 2201, "label": "deferred-findings.yaml 的两笔补正", "target": "deferred-findings.yaml#L44"}
- {"occurrence": 42, "physical_line": 2202, "label": "evidence.md 的两笔补正", "target": "evidence.md#L99"}
- {"occurrence": 43, "physical_line": 2208, "label": "actual_contract", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L63"}
- {"occurrence": 44, "physical_line": 2208, "label": "原概述", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L330-L342"}
- {"occurrence": 45, "physical_line": 2208, "label": "源码 pin", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19-L23"}
- {"occurrence": 46, "physical_line": 2208, "label": "发表提交", "target": "https://github.com/08822407d/MyOS2/commit/5b549d906a7a"}
- {"occurrence": 47, "physical_line": 2208, "label": "两类原裁定", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L56-L57"}
- {"occurrence": 48, "physical_line": 2208, "label": "三个 D00 短号", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L84-L87"}
- {"occurrence": 49, "physical_line": 2209, "label": "prior_adoption", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L64"}
- {"occurrence": 50, "physical_line": 2209, "label": "X15 原采纳", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L78-L86"}
- {"occurrence": 51, "physical_line": 2209, "label": "196 作者实数", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L60"}
- {"occurrence": 52, "physical_line": 2209, "label": "196 独审实数", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L61"}
- {"occurrence": 53, "physical_line": 2209, "label": "技术裁定", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L58"}
- {"occurrence": 54, "physical_line": 2209, "label": "正式裁定", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L59"}
- {"occurrence": 55, "physical_line": 2209, "label": "原开放项", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L64-L67"}
- {"occurrence": 56, "physical_line": 2209, "label": "原闭项", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L68-L70"}
- {"occurrence": 57, "physical_line": 2210, "label": "actual_checkpoint", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L68"}
- {"occurrence": 58, "physical_line": 2210, "label": "原检查点窗口", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L76-L96"}
- {"occurrence": 59, "physical_line": 2210, "label": "发表时状态字段", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L74"}
- {"occurrence": 60, "physical_line": 2210, "label": "条件式 1/5", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L99-L100"}
- {"occurrence": 61, "physical_line": 2210, "label": "历史发令和时间", "target": "https://github.com/08822407d/MyOS2/pull/17#issuecomment-7698282868"}
- {"occurrence": 62, "physical_line": 2210, "label": "同次 PR16 导航", "target": "https://github.com/08822407d/MyOS2/pull/16#issuecomment-7698286160"}
- {"occurrence": 63, "physical_line": 2214, "label": "原索引用途", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L73"}
- {"occurrence": 64, "physical_line": 2214, "label": "旧协议规则", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65"}
- {"occurrence": 65, "physical_line": 2214, "label": "197 作者自报", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L214"}
- {"occurrence": 66, "physical_line": 2214, "label": "197 独审实数", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L160-L163"}
- {"occurrence": 67, "physical_line": 2214, "label": "证据件独立补正", "target": "evidence.md#L317"}
- {"occurrence": 68, "physical_line": 2216, "label": "Q1 的旧正文", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L195-L199"}
- {"occurrence": 69, "physical_line": 2216, "label": "固定 ata.h 同一原窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L781"}
- {"occurrence": 70, "physical_line": 2217, "label": "Q2 的旧正文", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L205-L209"}
- {"occurrence": 71, "physical_line": 2217, "label": "固定 ata.h 同一原窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L785"}
- {"occurrence": 72, "physical_line": 2218, "label": "Q3 的旧正文", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L215-L219"}
- {"occurrence": 73, "physical_line": 2218, "label": "固定 ata.h 同一原窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L789"}
- {"occurrence": 74, "physical_line": 2219, "label": "Q4 的旧正文", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L225-L229"}
- {"occurrence": 75, "physical_line": 2219, "label": "固定 ata.h 同一原窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L793"}
- {"occurrence": 76, "physical_line": 2220, "label": "Q5 的旧正文", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L235-L239"}
- {"occurrence": 77, "physical_line": 2220, "label": "固定 ata.h 同一原窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L797"}
- {"occurrence": 78, "physical_line": 2224, "label": "旧正文第 11 次", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L376"}
- {"occurrence": 79, "physical_line": 2224, "label": "旧登记", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L256"}
- {"occurrence": 80, "physical_line": 2224, "label": "旧键定义", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L200"}
- {"occurrence": 81, "physical_line": 2224, "label": "旧目的地", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130"}
- {"occurrence": 82, "physical_line": 2224, "label": "五个实际短窗 Q1–Q5", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241"}
- {"occurrence": 83, "physical_line": 2224, "label": "YAML 的 T02/T08 十笔直接字段", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L123"}
- {"occurrence": 84, "physical_line": 2224, "label": "YAML 的 T02/T08 十笔正文", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L253-L262"}
- {"occurrence": 85, "physical_line": 2224, "label": "YAML 原图五边", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L151-L155"}
- {"occurrence": 86, "physical_line": 2224, "label": "DOT 的 T02/T08 十笔直接字段", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L124"}
- {"occurrence": 87, "physical_line": 2224, "label": "DOT 的 T02/T08 十笔正文", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L270-L279"}
- {"occurrence": 88, "physical_line": 2224, "label": "DOT 原图五边", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L91-L95"}
- {"occurrence": 89, "physical_line": 2225, "label": "旧正文第 14 次", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L380"}
- {"occurrence": 90, "physical_line": 2225, "label": "旧登记", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L259"}
- {"occurrence": 91, "physical_line": 2225, "label": "旧键定义", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L200"}
- {"occurrence": 92, "physical_line": 2225, "label": "旧目的地", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130"}
- {"occurrence": 93, "physical_line": 2225, "label": "五个实际短窗 Q1–Q5", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241"}
- {"occurrence": 94, "physical_line": 2229, "label": "U197-01 三字段补正", "target": "deferred-findings.yaml#L218"}
- {"occurrence": 95, "physical_line": 2229, "label": "197 作者冻结账", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L140-L144"}
- {"occurrence": 96, "physical_line": 2229, "label": "197 独审末账", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L238"}
- {"occurrence": 97, "physical_line": 2229, "label": "本批延期件", "target": "deferred-findings.yaml"}
---

# 第 198 批交付索引

同一普通 ATA 状态字节的三个固定返回已在全域双路复算。各 256 个唯一原字、768 项带类型比较差异为零，联合五类，各路 1,024 对逐位计数一致。两图各 14 个节点和 13 条有向边。R197-01 至 R197-05 已逐项补正，等具名独审裁定。 [268 固定合同](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L197-L199) · [全域实数](facts-and-boundaries.yaml#L432) · [逐位计数](facts-and-boundaries.yaml#L454-L462) · [两图 52 笔实物回读](evidence.md#L686-L757)

## 六件与实物摘要

| 文件 | 内容 | 字节 | LF | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- |
| `MANIFEST.md` | 本索引、分支识别、原件和五项补正入口 | 本件 | 本件 | 见作者冻结回执 | 见作者冻结回执 |
| [kernel-ata-status-returns.md](kernel-ata-status-returns.md) | 14 案、五类返回及逐位见证 | 66902 | 461 | `ea6ff3643842` | `fbd8045152ad` |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | 普通值、复算参数、两路 256 行和 YAML 判定图 | 92877 | 765 | `62940e87db39` | `8fd074d5a52e` |
| [kernel-ata-status-returns-paths.dot](kernel-ata-status-returns-paths.dot) | 独立 DOT 判定图 | 31476 | 299 | `2d218d87440e` | `b309c8a44d2e` |
| [deferred-findings.yaml](deferred-findings.yaml) | 逐全 ID 旧账、五项待独审和新技术待证 | 100922 | 418 | `2e987252e037` | `fea5f53d413e` |
| [evidence.md](evidence.md) | 四个逐字源码窗及两图各两案的 13 边取数 | 133272 | 774 | `c5acd2b77632` | `8139848947a4` |

本批 P6 为 4/4/0。作者从成品复点四个标签，并逐窗按固定原字节、TAB 和 LF 回源。 [本批四个实际窗](evidence.md#L631-L681) · [当次 P6 规约](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65)

## 首次 G00 和源版本

2026-12-14T21:05:55+08:00（上海），本席 G00 核回固定合同、候选路径为空、单写锁可用、两 PR 三类讨论翻到空页。PR17 唯一正项 361，零命中负项 434，本席正式交付标记零命中。当前执行父 `cc6afad68774` 有 2512 个非树项，留作发表前比较。 [198 唯一发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7699804926) · [PR16 原导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7699808382) · [同轮检查点原件](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L77-L103)

| 观察对象 | ref 或工作树 | 提交短 12 | 树短 12 |
| --- | --- | --- | --- |
| lead | `refs/heads/agent/MYOS2-LEAD-002` | [dcf12cf07ceb](https://github.com/08822407d/MyOS2/commit/dcf12cf07ceb) | `e7bd886d2c69` |
| exec | `refs/heads/claude/dazzling-cori-q0dnyt` | [cc6afad68774](https://github.com/08822407d/MyOS2/commit/cc6afad68774) | `1f4165371191` |
| time | `refs/heads/time` | [a039d9803ade](https://github.com/08822407d/MyOS2/commit/a039d9803ade) | `fa8d26ffa2cf` |
| master | `refs/heads/master` | [265f8a5a04cd](https://github.com/08822407d/MyOS2/commit/265f8a5a04cd) | `6573fbc8756d` |
| 历史 source-master | 配对金丝雀的历史工作树 | [e8e60cd19540](https://github.com/08822407d/MyOS2/commit/e8e60cd19540) | `80e16693f6cf` |

| PR | 方式 | 顶评/评审/行评 | 正文 UTF-16 长度 |
| --- | --- | --- | --- |
| [PR16](https://github.com/08822407d/MyOS2/pull/16) | Open / Ready | 35/1/0 | 65532 |
| [PR17](https://github.com/08822407d/MyOS2/pull/17) | Open / Draft | 397/30/0 | 65507 |

历史配对的两条原句在各自对象单次命中，交叉零命中。实时 direct master 的两个金丝雀 Blob 与 time 相同，实时排他条件未成立。各分支由完整 ref、提交及树核定。 [time 选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32) · [time panic](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 master 选项](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32) · [历史 master panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [实时 master 选项](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32) · [实时 master panic](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

实际 197 具名独审原件唯一嵌在发表件 L91–240，共 28,392 字节、150 LF，短 12 为 `f5bc8b5821d8`。原件相对行统一按起始偏移转换。197 裁定和 268 实际发表并 G04 后，本窗已计 2/5，X15 为 7。 [采纳段和原件指纹](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L79-L89) · [具名末署](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L240) · [第 197 批回读入口](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L77-L103) · [实际发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7699804926)

## R197-01 各件原职责、阶段及发表人实例

两笔 197 原用途各保留其职责窗，阶段与发表人实例单列直接字段。 [原 author_scope](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L60) · [原六件职责](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456) · [历史阶段字段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19) · [原 author_boundary](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L61) · [原操作边界](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466) · [历史发表人、实例和配置](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16)

- [kernel-ata-status-returns.md 的两笔补正](kernel-ata-status-returns.md#L90)
- [facts-and-boundaries.yaml 的两笔补正](facts-and-boundaries.yaml#L89)
- [kernel-ata-status-returns-paths.dot 的两笔补正](kernel-ata-status-returns-paths.dot#L89)
- [deferred-findings.yaml 的两笔补正](deferred-findings.yaml#L44)
- [evidence.md 的两笔补正](evidence.md#L99)

## R197-02 索引三笔原用途

| 197 索引原登记 | 实际字段 | 独立重取 |
| --- | --- | --- |
| [actual_contract](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L63) | 固定源码 pin、267 发表提交、技术／正式裁定、三个有序短号 | [原概述](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L330-L342) · [源码 pin](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19-L23) · [发表提交](https://github.com/08822407d/MyOS2/commit/5b549d906a7a) · [两类原裁定](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L56-L57) · [三个 D00 短号](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L84-L87) |
| [prior_adoption](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L64) | 196 作者与独审各 4/4/0，原裁定及两组历史事项 | [X15 原采纳](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L78-L86) · [196 作者实数](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L60) · [196 独审实数](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L61) · [技术裁定](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L58) · [正式裁定](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L59) · [原开放项](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L64-L67) · [原闭项](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L68-L70) |
| [actual_checkpoint](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L68) | 发表时 PENDING_POST_PUBLICATION；实际 G04 20:10:01（上海）为 PASS，达 RELEASED_AND_READ_BACK 和 1/5 | [原检查点窗口](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L76-L96) · [发表时状态字段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L74) · [条件式 1/5](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L99-L100) · [历史发令和时间](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7698282868) · [同次 PR16 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7698286160)，完成时点见头部 H1–H4 |

## R197-03 索引的历史 P6

索引旧笔 P03_P6 所写 5/5/0 来自 197 实物。旧协议解释计数规则；197 作者自报、198 逐处重数以及原独审的复核分别保留。 [原索引用途](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L73) · [旧协议规则](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) · [197 作者自报](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L214) · [197 独审实数](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L160-L163) · [证据件独立补正](evidence.md#L317)

- [Q1 的旧正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L195-L199) · [固定 ata.h 同一原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L781)
- [Q2 的旧正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L205-L209) · [固定 ata.h 同一原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L785)
- [Q3 的旧正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L215-L219) · [固定 ata.h 同一原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L789)
- [Q4 的旧正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L225-L229) · [固定 ata.h 同一原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L793)
- [Q5 的旧正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L235-L239) · [固定 ata.h 同一原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L797)

## R197-04 两次旧链接各自的目标

- 第 11 次原标签「五个源码短窗及独立图取数」。 [旧正文第 11 次](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L376) · [旧登记](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L256) · [旧键定义](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L200) · [旧目的地](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130) · [五个实际短窗 Q1–Q5](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241) · [YAML 的 T02/T08 十笔直接字段](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L123) · [YAML 的 T02/T08 十笔正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L253-L262) · [YAML 原图五边](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L151-L155) · [DOT 的 T02/T08 十笔直接字段](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L124) · [DOT 的 T02/T08 十笔正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L270-L279) · [DOT 原图五边](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L91-L95)
- 第 14 次原标签「五个实际短窗」。 [旧正文第 14 次](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L380) · [旧登记](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L259) · [旧键定义](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L200) · [旧目的地](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L125-L130) · [五个实际短窗 Q1–Q5](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241)

## R197-05 与延期账

U197-01 的 256 字题域、旧全域结果与同次证据重开条件各有直接出处。197 作者冻结为 32/3/47，197 独审为 35/5/47，本批作者冻结为 35/5/48。本批文档五项待独审，技术待证新增 MyOS2:198:U198-01。 [U197-01 三字段补正](deferred-findings.yaml#L218) · [197 作者冻结账](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L140-L144) · [197 独审末账](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L238) · [本批延期件](deferred-findings.yaml)

阶段 2 完整本地 P9 和项目运行均为 `NOT_RUN`。当前六件为作者稿，正式发表与本人 G04 待后续办理。
