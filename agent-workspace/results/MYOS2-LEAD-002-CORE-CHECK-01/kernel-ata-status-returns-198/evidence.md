---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-ATA-STATUS-RETURNS-198"
record_type: "evidence"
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
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md", "mykernel/include/linux/drivers/libata.h", "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "mykernel/include/uapi/asm-generic/int-ll64.h", "mykernel/include/linux/drivers/ata.h", "mykernel/include/uapi/asm-generic/errno-base.h", "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md", "agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md", "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md"]
source_versions:
  C268: {"path": "agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md", "commit_short12": "dcf12cf07ceb", "bytes": 54483, "LF": 347, "git_blob_short12": "7f6dea2ee6ef", "sha256_short12": "91eb3c8b6e89", "identity_fields": [{"role": "合同设计及协调发表", "lines": [7, 16], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L7-L16", "sha256_short12": "d25bf69303a8", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-DESIGN-198", "designer_task_id: 01a27499-595b-7190-b282-b4f669ccf7f4", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED", "publication_assignment: MYOS2-A-X15", "coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "coordinator_model_per_owner: gpt-6.3-astra / ultra"]}]}
  LIB: {"path": "mykernel/include/linux/drivers/libata.h", "commit_short12": "a039d9803ade", "bytes": 72567, "LF": 2043, "git_blob_short12": "5dc4e0c52afc", "sha256_short12": "6f97920a0ea2", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  U8: {"path": "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "bytes": 906, "LF": 41, "git_blob_short12": "101d49bbd30f", "sha256_short12": "e169e4f1c4f8", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  UU8: {"path": "mykernel/include/uapi/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "bytes": 874, "LF": 38, "git_blob_short12": "14802a5ae5f4", "sha256_short12": "99eec9bd74a3", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  ATA: {"path": "mykernel/include/linux/drivers/ata.h", "commit_short12": "a039d9803ade", "bytes": 35708, "LF": 1117, "git_blob_short12": "3914125da6b4", "sha256_short12": "5a395f378934", "identity_fields": [{"role": "源码版权标注", "lines": [4, 5], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L4-L5", "sha256_short12": "c00fe77461c1", "original_values": [" *  Copyright 2003-2004 Red Hat, Inc.  All rights reserved.", " *  Copyright 2003-2004 Jeff Garzik"]}]}
  ERR: {"path": "mykernel/include/uapi/asm-generic/errno-base.h", "commit_short12": "a039d9803ade", "bytes": 1665, "LF": 42, "git_blob_short12": "8705e60aee51", "sha256_short12": "14ba3fde1b5a", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  R197: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md", "commit_short12": "dcf12cf07ceb", "bytes": 32813, "LF": 240, "git_blob_short12": "7ed0cf7a9c5f", "sha256_short12": "844a9f031de7", "identity_fields": [{"role": "外层 X15 采纳发表", "lines": [5, 10], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L5-L10", "sha256_short12": "f11a61d6380c", "original_values": ["produced_by: MYOS2-A-X15", "evidence_class: 固定发表回读、独审原件与设计交接", "status: final", "publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）", "model_per_owner: gpt-6.3-astra / ultra", "backend_attestation: UNATTESTED"]}, {"role": "实际四席角色绑定", "lines": [29, 52], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L29-L52", "sha256_short12": "d79abc205c10", "original_values": ["  coordinator:", "    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "    canonical: MYOS2-A-X15", "    client_model: gpt-6.3-astra", "    client_effort: ultra", "    backend_attestation: UNATTESTED", "  author:", "    task_id: 01a27475-ee0e-7131-aebf-272b13f24441", "    canonical: MYOS2-LEAD-002-CODEX-EXEC-57", "    client_model: gpt-6.2-sol", "    client_effort: max", "    backend_attestation: UNATTESTED", "  review:", "    task_id: 01a2748b-fad1-7221-8aff-01d774b53b07", "    canonical: MYOS2-LEAD-002-CODEX-REVIEW-197", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED", "  design:", "    task_id: 01a27499-595b-7190-b282-b4f669ccf7f4", "    canonical: MYOS2-LEAD-002-CODEX-DESIGN-198", "    client_model: gpt-6.2-astra", "    client_effort: max", "    backend_attestation: UNATTESTED"]}, {"role": "原件独审和发表角色", "lines": [97, 105], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L97-L105", "sha256_short12": "3f49aa283e44", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-REVIEW-197", "reviewer_task_id: 01a2748b-fad1-7221-8aff-01d774b53b07", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED", "publication_assignment: MYOS2-A-X15", "coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d"]}, {"role": "独审签字", "lines": [240, 240], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L240", "sha256_short12": "40ad56cc8ceb", "original_values": ["独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-197，实例 01a2748b-fad1-7221-8aff-01d774b53b07，客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。"]}]}
  E197: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md", "commit_short12": "cc6afad68774", "bytes": 73264, "LF": 283, "git_blob_short12": "e3583b6a95c9", "sha256_short12": "9c2e2ba3e582", "identity_fields": [{"role": "原作者、真实实例、可见配置、发表人", "lines": [8, 15], "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L8-L15", "sha256_short12": "dcc8a126c31e", "original_values": ["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-57\"", "author_task_id: \"01a27475-ee0e-7131-aebf-272b13f24441\"", "produced_by: \"gpt-6.2-sol\"", "client_model: \"gpt-6.2-sol\"", "client_reasoning_effort: \"max\"", "model_per_owner: \"gpt-6.2-sol / max\"", "backend_attestation: \"UNATTESTED\"", "publication_assignment: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\""]}]}
  C267: {"path": "agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md", "commit_short12": "5b549d906a7a", "bytes": 76805, "LF": 468, "git_blob_short12": "7ada34eeabcf", "sha256_short12": "8f1df68f1479", "identity_fields": [{"role": "历史合同设计及配置", "lines": [7, 13], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L7-L13", "sha256_short12": "9223f1ec6e6d", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-DESIGN-197", "designer_task_id: 01a27467-d280-7f42-915c-a6733f6b876f", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED"]}, {"role": "历史协调发表人、实例与配置", "lines": [14, 16], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16", "sha256_short12": "0ce45c736d3a", "original_values": ["publication_assignment: MYOS2-A-X15", "coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "coordinator_model_per_owner: gpt-6.3-astra / ultra"]}]}
  P03_OLD: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "caebeb9420c1", "bytes": 10239, "LF": 117, "git_blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "identity_fields": [{"role": "旧用途所引协议的原起草字段", "lines": [8, 8], "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L8", "sha256_short12": "2d64ec166893", "original_values": ["drafted_by: claude-fable-5.1@claude-code-vscode（主导会话 MYOS2-LEAD-001）"]}]}
  M197: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md", "commit_short12": "cc6afad68774", "bytes": 173302, "LF": 420, "git_blob_short12": "0ef200a86097", "sha256_short12": "63fb278ec012", "identity_fields": [{"role": "原作者、真实实例、可见配置、发表人", "lines": [8, 15], "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L8-L15", "sha256_short12": "dcc8a126c31e", "original_values": ["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-57\"", "author_task_id: \"01a27475-ee0e-7131-aebf-272b13f24441\"", "produced_by: \"gpt-6.2-sol\"", "client_model: \"gpt-6.2-sol\"", "client_reasoning_effort: \"max\"", "model_per_owner: \"gpt-6.2-sol / max\"", "backend_attestation: \"UNATTESTED\"", "publication_assignment: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\""]}]}
source_uses:
  current_stage_and_pin: {"source": "C268", "lines": [19, 21], "purpose": "本件阶段、基线及固定源码 pin", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L19-L21", "sha256_short12": "f2af4b2c94fd"}
  current_publication_assignment: {"source": "C268", "lines": [14, 16], "purpose": "本窗协调发表人及客户端登记", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L14-L16", "sha256_short12": "0ce45c736d3a"}
  IN: {"source": "C268", "lines": [267, 283], "purpose": "题域、返回顺序、两路重建及 14 个具名输入", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "sha256_short12": "cff0ff22494b"}
  PAIR: {"source": "C268", "lines": [285, 285], "purpose": "每位 128 对、0→1、合计 1,024 对及见证的要求", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L285", "sha256_short12": "9218983b9d35"}
  A: {"source": "LIB", "lines": [1796, 1802], "purpose": "ac_err_mask 的签名和完整定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "sha256_short12": "4a2441eb951c"}
  W: {"source": "LIB", "lines": [1804, 1810], "purpose": "__ac_err_mask 的签名和完整定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810", "sha256_short12": "29e0389ef57f"}
  R: {"source": "LIB", "lines": [1816, 1825], "purpose": "ata_check_ready 的签名和完整定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "sha256_short12": "023b70353950"}
  U8: {"source": "U8", "lines": [11, 15], "purpose": "包含 UAPI 别名所在文件并声明 u8", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L15", "sha256_short12": "317eb3f03553"}
  UU8: {"source": "UU8", "lines": [20, 21], "purpose": "__u8 的 unsigned char 声明", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L21", "sha256_short12": "fe9f89030706"}
  SB: {"source": "ATA", "lines": [166, 173], "purpose": "ATA_BUSY、DRQ、ERR、DF 的定义行范围", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "sha256_short12": "ba8b3aa12cbd"}
  H: {"source": "LIB", "lines": [439, 439], "purpose": "AC_ERR_HSM 赋值 1 左移 1", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439", "sha256_short12": "196f711aad45", "data": 2}
  D: {"source": "LIB", "lines": [438, 438], "purpose": "AC_ERR_DEV 赋值 1 左移 0", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438", "sha256_short12": "7001ec62a279", "data": 1}
  O: {"source": "LIB", "lines": [446, 446], "purpose": "AC_ERR_OTHER 赋值 1 左移 8", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446", "sha256_short12": "1f20bf50ac9c", "data": 256}
  ND: {"source": "ERR", "lines": [25, 25], "purpose": "ENODEV 宏的实际数值", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25", "sha256_short12": "53f9be7dcfe5", "data": 19}
  FF_COMMENT: {"source": "LIB", "lines": [1820, 1820], "purpose": "设备语义来自这里的注释", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1820", "sha256_short12": "5159a145d618"}
  GRAPH: {"source": "C268", "lines": [296, 318], "purpose": "两图的节点、13 边、条件、键序、计数及两个案例", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L296-L318", "sha256_short12": "fa2e62ebd65f"}
  A_sig: {"source": "LIB", "lines": [1796, 1796], "purpose": "主掩码签名 unsigned int(u8)", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796", "sha256_short12": "490246f4fc40"}
  A_bq: {"source": "LIB", "lines": [1797, 1797], "purpose": "BUSY 或 DRQ 判定的组合与按位与", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1797", "sha256_short12": "96a91f5bff70"}
  A_hsm: {"source": "LIB", "lines": [1798, 1798], "purpose": "主掩码取 HSM", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1798", "sha256_short12": "73d8bf99a967"}
  A_ed: {"source": "LIB", "lines": [1799, 1799], "purpose": "ERR 或 DF 判定的组合与按位与", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1799", "sha256_short12": "0bb25cd81387"}
  A_dev: {"source": "LIB", "lines": [1800, 1800], "purpose": "主掩码取 DEV", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1800", "sha256_short12": "9dea1eb416d4"}
  A_zero: {"source": "LIB", "lines": [1801, 1801], "purpose": "主掩码原返回的字面量零", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1801", "sha256_short12": "cda23152ad99"}
  W_sig: {"source": "LIB", "lines": [1804, 1804], "purpose": "兜底掩码签名 unsigned int(u8)", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804", "sha256_short12": "1bf1b624c4a5"}
  W_mask: {"source": "LIB", "lines": [1806, 1806], "purpose": "调用主掩码及该中间量的 unsigned int 声明", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1806", "sha256_short12": "8745a9c0ec78"}
  W_zero: {"source": "LIB", "lines": [1807, 1807], "purpose": "中间量比较用数字零", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1807", "sha256_short12": "f67c6398de47"}
  W_other: {"source": "LIB", "lines": [1808, 1808], "purpose": "零时取 OTHER", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1808", "sha256_short12": "55ab4a75c274"}
  W_keep: {"source": "LIB", "lines": [1809, 1809], "purpose": "非零时保留 mask", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1809", "sha256_short12": "d8c0459e38e5"}
  R_sig: {"source": "LIB", "lines": [1816, 1816], "purpose": "就绪签名 int(u8)", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816", "sha256_short12": "51f2be710d53"}
  R_busy: {"source": "LIB", "lines": [1817, 1817], "purpose": "BUSY 取位及逻辑非", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1817", "sha256_short12": "5bb0b3081302"}
  R_one: {"source": "LIB", "lines": [1818, 1818], "purpose": "首分支取字面量一", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1818", "sha256_short12": "4222bf0ae3c1"}
  R_ff: {"source": "LIB", "lines": [1821, 1821], "purpose": "字面量 0xff 及整字节比较", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1821", "sha256_short12": "56f6ff3be1ec"}
  R_nd: {"source": "LIB", "lines": [1822, 1822], "purpose": "负号和 ENODEV 的实际使用", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1822", "sha256_short12": "f3df6c526858"}
  R_zero: {"source": "LIB", "lines": [1824, 1824], "purpose": "末分支字面量零", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1824", "sha256_short12": "cda23152ad99"}
  ATA_BUSY: {"source": "ATA", "lines": [166, 166], "purpose": "ATA_BUSY 枚举实际赋值", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166", "sha256_short12": "2957d86770ae", "data": 128}
  ATA_DF: {"source": "ATA", "lines": [168, 168], "purpose": "ATA_DF 枚举实际赋值", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L168", "sha256_short12": "d7b075971c20", "data": 32}
  ATA_DRQ: {"source": "ATA", "lines": [170, 170], "purpose": "ATA_DRQ 枚举实际赋值", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L170", "sha256_short12": "c3c70b021189", "data": 8}
  ATA_ERR: {"source": "ATA", "lines": [173, 173], "purpose": "ATA_ERR 枚举实际赋值", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L173", "sha256_short12": "f49546c30307", "data": 1}
  S01: {"source": "C268", "lines": [275, 275], "purpose": "具名例 S01 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275", "sha256_short12": "35e4bc04f071", "data": "00"}
  S02: {"source": "C268", "lines": [276, 276], "purpose": "具名例 S02 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276", "sha256_short12": "85747dd4826e", "data": "40"}
  S03: {"source": "C268", "lines": [277, 277], "purpose": "具名例 S03 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277", "sha256_short12": "3ceafaa4d845", "data": "01"}
  S04: {"source": "C268", "lines": [278, 278], "purpose": "具名例 S04 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L278", "sha256_short12": "65d1be0d7077", "data": "20"}
  S05: {"source": "C268", "lines": [279, 279], "purpose": "具名例 S05 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L279", "sha256_short12": "17dd01730134", "data": "21"}
  S06: {"source": "C268", "lines": [280, 280], "purpose": "具名例 S06 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280", "sha256_short12": "532232e8f5a6", "data": "08"}
  S07: {"source": "C268", "lines": [281, 281], "purpose": "具名例 S07 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281", "sha256_short12": "c5a53f0d4c0f", "data": "09"}
  S08: {"source": "C268", "lines": [275, 275], "purpose": "具名例 S08 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275", "sha256_short12": "35e4bc04f071", "data": "80"}
  S09: {"source": "C268", "lines": [276, 276], "purpose": "具名例 S09 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276", "sha256_short12": "85747dd4826e", "data": "81"}
  S10: {"source": "C268", "lines": [277, 277], "purpose": "具名例 S10 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277", "sha256_short12": "3ceafaa4d845", "data": "88"}
  S11: {"source": "C268", "lines": [278, 278], "purpose": "具名例 S11 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L278", "sha256_short12": "65d1be0d7077", "data": "A8"}
  S12: {"source": "C268", "lines": [279, 279], "purpose": "具名例 S12 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L279", "sha256_short12": "17dd01730134", "data": "7F"}
  S13: {"source": "C268", "lines": [280, 280], "purpose": "具名例 S13 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280", "sha256_short12": "532232e8f5a6", "data": "FE"}
  S14: {"source": "C268", "lines": [281, 281], "purpose": "具名例 S14 的输入字节", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281", "sha256_short12": "c5a53f0d4c0f", "data": "FF"}
  review_publication: {"source": "R197", "lines": [79, 89], "purpose": "X15 采纳范围、归属及嵌入指纹", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L79-L89", "sha256_short12": "e80c38d0a0e4"}
  review_named_original: {"source": "R197", "lines": [97, 105], "purpose": "197 独审本人、实例及配置", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L97-L105", "sha256_short12": "3f49aa283e44", "original_lines": [7, 15]}
  review_signature: {"source": "R197", "lines": [240, 240], "purpose": "197 独审本人末署", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L240", "sha256_short12": "40ad56cc8ceb", "original_lines": [150, 150]}
  contract: {"source": "C268", "lines": [7, 16], "purpose": "268 作者与协调发表角色分署", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L7-L16", "sha256_short12": "d25bf69303a8"}
  contract_evidence: {"source": "C268", "lines": [267, 294], "purpose": "268 题域、给定案例、算法、配对与证据窗", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L294", "sha256_short12": "f1e22dcba207"}
  phase_2: {"source": "C268", "lines": [343, 345], "purpose": "当前阶段 2 静态授权与交付边界", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L343-L345", "sha256_short12": "6ee290e90ccd"}
R197_01:
  qualified_id: CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01
  status: 已补正，待独审
  entries:
  - key: author_scope
    original:
      source: E197
      lines:
      - 36
      - 36
      purpose: 197 原用途和原字段
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L36
      sha256_short12: 596175b98819
      data:
        source: C267
        lines:
        - 441
        - 456
        field: 六件分工、逐件署名和结果回读条款
        data:
          file: evidence.md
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
          file: evidence.md
          deliverables:
          - MANIFEST.md
          - kernel-ata-sct-capabilities.md
          - facts-and-boundaries.yaml
          - kernel-ata-sct-capabilities-paths.dot
          - deferred-findings.yaml
          - evidence.md
  - key: author_boundary
    original:
      source: E197
      lines:
      - 37
      - 37
      purpose: 197 原用途和原字段
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L37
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
        source: E197
        lines:
        - 111
        - 119
        purpose: 197 成品本件运行状态的实际字段
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L111-L119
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
graph_file_origins:
  facts-and-boundaries.yaml: {"frozen_identity": {"bytes": 92877, "LF": 765, "git_blob_short12": "62940e87db39", "sha256_short12": "8fd074d5a52e"}, "summary": {"nodes": 14, "edges": 13, "distinct_sources": 8, "distinct_targets": 13, "roots": ["status"], "zero_outdegree_terminals": ["ready_nodev", "ready_wait", "ready_yes", "w_dev", "w_hsm", "w_other"], "case_count": 14, "membership_cell_count": 182, "edge_counts": {"E01": 256, "E02": 256, "E03": 192, "E04": 64, "E05": 48, "E06": 16, "E07": 192, "E08": 48, "E09": 16, "E10": 128, "E11": 128, "E12": 1, "E13": 127}}, "key_lines": {"IN": 40, "A": 42, "W": 43, "R": 44, "SB": 47, "H": 48, "D": 49, "O": 50, "ND": 51}, "case_key_lines": {"S01": 75, "S02": 76, "S03": 77, "S04": 78, "S05": 79, "S06": 80, "S07": 81, "S08": 82, "S09": 83, "S10": 84, "S11": 85, "S12": 86, "S13": 87, "S14": 88}, "node_lines": {"status": 738, "bq": 739, "ed": 740, "bz": 741, "ff": 742, "p_hsm": 743, "p_dev": 744, "p_zero": 745, "w_hsm": 746, "w_dev": 747, "w_other": 748, "ready_yes": 749, "ready_nodev": 750, "ready_wait": 751}, "edge_lines": {"E01": 753, "E02": 754, "E03": 755, "E04": 756, "E05": 757, "E06": 758, "E07": 759, "E08": 760, "E09": 761, "E10": 762, "E11": 763, "E12": 764, "E13": 765}, "case_register": {"file": "facts-and-boundaries.yaml", "lines": [75, 88], "purpose": "本图 14 个输入各自的合同原行及字节", "target": "facts-and-boundaries.yaml#L75-L88", "sha256_short12": "2749357ebb24"}, "keys": {"file": "facts-and-boundaries.yaml", "lines": [40, 51], "purpose": "本图 IN/A/W/R/SB/H/D/O/ND 原行", "target": "facts-and-boundaries.yaml#L40-L51", "sha256_short12": "67f616d55e9f"}, "nodes": {"file": "facts-and-boundaries.yaml", "lines": [738, 751], "purpose": "本图 14 个节点，含结果节点类型和值", "target": "facts-and-boundaries.yaml#L738-L751", "sha256_short12": "b5e61fd6ab08"}, "edges": {"file": "facts-and-boundaries.yaml", "lines": [753, 765], "purpose": "本图 13 条有向边，含有序键、成员、条件和全域数", "target": "facts-and-boundaries.yaml#L753-L765", "sha256_short12": "354322e38800"}}
  kernel-ata-status-returns-paths.dot: {"frozen_identity": {"bytes": 31476, "LF": 299, "git_blob_short12": "2d218d87440e", "sha256_short12": "b309c8a44d2e"}, "summary": {"nodes": 14, "edges": 13, "distinct_sources": 8, "distinct_targets": 13, "roots": ["status"], "zero_outdegree_terminals": ["ready_nodev", "ready_wait", "ready_yes", "w_dev", "w_hsm", "w_other"], "case_count": 14, "membership_cell_count": 182, "edge_counts": {"E01": 256, "E02": 256, "E03": 192, "E04": 64, "E05": 48, "E06": 16, "E07": 192, "E08": 48, "E09": 16, "E10": 128, "E11": 128, "E12": 1, "E13": 127}}, "key_lines": {"IN": 42, "A": 43, "W": 44, "R": 45, "SB": 48, "H": 49, "D": 50, "O": 51, "ND": 52}, "case_key_lines": {"S01": 75, "S02": 76, "S03": 77, "S04": 78, "S05": 79, "S06": 80, "S07": 81, "S08": 82, "S09": 83, "S10": 84, "S11": 85, "S12": 86, "S13": 87, "S14": 88}, "node_lines": {"status": 272, "bq": 273, "ed": 274, "bz": 275, "ff": 276, "p_hsm": 277, "p_dev": 278, "p_zero": 279, "w_hsm": 280, "w_dev": 281, "w_other": 282, "ready_yes": 283, "ready_nodev": 284, "ready_wait": 285}, "edge_lines": {"E01": 286, "E02": 287, "E03": 288, "E04": 289, "E05": 290, "E06": 291, "E07": 292, "E08": 293, "E09": 294, "E10": 295, "E11": 296, "E12": 297, "E13": 298}, "case_register": {"file": "kernel-ata-status-returns-paths.dot", "lines": [75, 88], "purpose": "本图 14 个输入各自的合同原行及字节", "target": "kernel-ata-status-returns-paths.dot#L75-L88", "sha256_short12": "2749357ebb24"}, "keys": {"file": "kernel-ata-status-returns-paths.dot", "lines": [42, 52], "purpose": "本图 IN/A/W/R/SB/H/D/O/ND 原行", "target": "kernel-ata-status-returns-paths.dot#L42-L52", "sha256_short12": "9ccacddfd731"}, "nodes": {"file": "kernel-ata-status-returns-paths.dot", "lines": [272, 285], "purpose": "本图 14 个节点，含结果节点类型和值", "target": "kernel-ata-status-returns-paths.dot#L272-L285", "sha256_short12": "49f7f6e5cfb2"}, "edges": {"file": "kernel-ata-status-returns-paths.dot", "lines": [286, 298], "purpose": "本图 13 条有向边，含有序键、成员、条件和全域数", "target": "kernel-ata-status-returns-paths.dot#L286-L298", "sha256_short12": "b77a41e6696d"}}
typed_result_nodes_from_actual_graph:
  facts-and-boundaries.yaml: [{"case_id": "S07", "status": "09", "result_nodes": ["p_hsm", "w_hsm", "ready_yes"], "returns_by_case": [{"c_type": "unsigned int", "value": 2}, {"c_type": "unsigned int", "value": 2}, {"c_type": "int", "value": 1}], "selected_edges": ["E01", "E02", "E03", "E07", "E10"], "graph_row_envelope": [753, 765]}, {"case_id": "S14", "status": "FF", "result_nodes": ["p_hsm", "w_hsm", "ready_nodev"], "returns_by_case": [{"c_type": "unsigned int", "value": 2}, {"c_type": "unsigned int", "value": 2}, {"c_type": "int", "value": -19}], "selected_edges": ["E01", "E02", "E03", "E07", "E11", "E12"], "graph_row_envelope": [753, 765]}]
  kernel-ata-status-returns-paths.dot: [{"case_id": "S07", "status": "09", "result_nodes": ["p_hsm", "w_hsm", "ready_yes"], "returns_by_case": [{"c_type": "unsigned int", "value": 2}, {"c_type": "unsigned int", "value": 2}, {"c_type": "int", "value": 1}], "selected_edges": ["E01", "E02", "E03", "E07", "E10"], "graph_row_envelope": [286, 298]}, {"case_id": "S14", "status": "FF", "result_nodes": ["p_hsm", "w_hsm", "ready_nodev"], "returns_by_case": [{"c_type": "unsigned int", "value": 2}, {"c_type": "unsigned int", "value": 2}, {"c_type": "int", "value": -19}], "selected_edges": ["E01", "E02", "E03", "E07", "E11", "E12"], "graph_row_envelope": [286, 298]}]
graph_case_reads_YAML:
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E01", "source": "status", "target": "bq", "edge_line": 753, "node_lines": [738, 739], "condition": "进入主掩码", "contains_case": true, "domain_count": 256, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [40, 42, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [753, 753], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L753", "sha256_short12": "eb7934f57d9a"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E02", "source": "status", "target": "bz", "edge_line": 754, "node_lines": [738, 741], "condition": "进入就绪判定", "contains_case": true, "domain_count": 256, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [40, 44, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [754, 754], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L754", "sha256_short12": "daf2aced1278"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E03", "source": "bq", "target": "p_hsm", "edge_line": 755, "node_lines": [739, 743], "condition": "BUSY 或 DRQ 置位", "contains_case": true, "domain_count": 192, "evidence_keys": ["IN", "A", "SB", "H"], "evidence_key_lines": [40, 42, 47, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [755, 755], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L755", "sha256_short12": "92ce79308c0d"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E04", "source": "bq", "target": "ed", "edge_line": 756, "node_lines": [739, 740], "condition": "两位均清零，进入 ERR/DF 判定", "contains_case": false, "domain_count": 64, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [40, 42, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [756, 756], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L756", "sha256_short12": "4dba9a523056"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E05", "source": "ed", "target": "p_dev", "edge_line": 757, "node_lines": [740, 744], "condition": "ERR 或 DF 置位", "contains_case": false, "domain_count": 48, "evidence_keys": ["IN", "A", "SB", "D"], "evidence_key_lines": [40, 42, 47, 49], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [757, 757], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L757", "sha256_short12": "18f34ee7d0f6"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E06", "source": "ed", "target": "p_zero", "edge_line": 758, "node_lines": [740, 745], "condition": "两位均清零，返回字面量零", "contains_case": false, "domain_count": 16, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [40, 42, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [758, 758], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L758", "sha256_short12": "c9e3dfe5b7c7"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E07", "source": "p_hsm", "target": "w_hsm", "edge_line": 759, "node_lines": [743, 746], "condition": "包装接收 HSM 值，保留该值", "contains_case": true, "domain_count": 192, "evidence_keys": ["IN", "A", "H", "W"], "evidence_key_lines": [40, 42, 48, 43], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [759, 759], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L759", "sha256_short12": "33a21115c7ba"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E08", "source": "p_dev", "target": "w_dev", "edge_line": 760, "node_lines": [744, 747], "condition": "包装接收 DEV 值，保留该值", "contains_case": false, "domain_count": 48, "evidence_keys": ["IN", "A", "D", "W"], "evidence_key_lines": [40, 42, 49, 43], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [760, 760], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L760", "sha256_short12": "24ba23f10009"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E09", "source": "p_zero", "target": "w_other", "edge_line": 761, "node_lines": [745, 748], "condition": "包装接收零，取 OTHER", "contains_case": false, "domain_count": 16, "evidence_keys": ["IN", "A", "W", "O"], "evidence_key_lines": [40, 42, 43, 50], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [761, 761], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L761", "sha256_short12": "2a5ebfe19812"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E10", "source": "bz", "target": "ready_yes", "edge_line": 762, "node_lines": [741, 749], "condition": "BUSY 清零", "contains_case": true, "domain_count": 128, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [40, 44, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [762, 762], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L762", "sha256_short12": "c96199158758"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E11", "source": "bz", "target": "ff", "edge_line": 763, "node_lines": [741, 742], "condition": "BUSY 置位，进入整字节哨兵判定", "contains_case": false, "domain_count": 128, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [40, 44, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [763, 763], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L763", "sha256_short12": "544d90e63aea"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E12", "source": "ff", "target": "ready_nodev", "edge_line": 764, "node_lines": [742, 750], "condition": "字节等于 FF", "contains_case": false, "domain_count": 1, "evidence_keys": ["IN", "R", "ND"], "evidence_key_lines": [40, 44, 51], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [764, 764], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L764", "sha256_short12": "741c9e8a14f3"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E13", "source": "ff", "target": "ready_wait", "edge_line": 765, "node_lines": [742, 751], "condition": "字节不等于 FF", "contains_case": false, "domain_count": 127, "evidence_keys": ["IN", "R"], "evidence_key_lines": [40, 44], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [765, 765], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L765", "sha256_short12": "48669a6ffda8"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E01", "source": "status", "target": "bq", "edge_line": 753, "node_lines": [738, 739], "condition": "进入主掩码", "contains_case": true, "domain_count": 256, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [40, 42, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [753, 753], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L753", "sha256_short12": "eb7934f57d9a"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E02", "source": "status", "target": "bz", "edge_line": 754, "node_lines": [738, 741], "condition": "进入就绪判定", "contains_case": true, "domain_count": 256, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [40, 44, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [754, 754], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L754", "sha256_short12": "daf2aced1278"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E03", "source": "bq", "target": "p_hsm", "edge_line": 755, "node_lines": [739, 743], "condition": "BUSY 或 DRQ 置位", "contains_case": true, "domain_count": 192, "evidence_keys": ["IN", "A", "SB", "H"], "evidence_key_lines": [40, 42, 47, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [755, 755], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L755", "sha256_short12": "92ce79308c0d"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E04", "source": "bq", "target": "ed", "edge_line": 756, "node_lines": [739, 740], "condition": "两位均清零，进入 ERR/DF 判定", "contains_case": false, "domain_count": 64, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [40, 42, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [756, 756], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L756", "sha256_short12": "4dba9a523056"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E05", "source": "ed", "target": "p_dev", "edge_line": 757, "node_lines": [740, 744], "condition": "ERR 或 DF 置位", "contains_case": false, "domain_count": 48, "evidence_keys": ["IN", "A", "SB", "D"], "evidence_key_lines": [40, 42, 47, 49], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [757, 757], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L757", "sha256_short12": "18f34ee7d0f6"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E06", "source": "ed", "target": "p_zero", "edge_line": 758, "node_lines": [740, 745], "condition": "两位均清零，返回字面量零", "contains_case": false, "domain_count": 16, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [40, 42, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [758, 758], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L758", "sha256_short12": "c9e3dfe5b7c7"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E07", "source": "p_hsm", "target": "w_hsm", "edge_line": 759, "node_lines": [743, 746], "condition": "包装接收 HSM 值，保留该值", "contains_case": true, "domain_count": 192, "evidence_keys": ["IN", "A", "H", "W"], "evidence_key_lines": [40, 42, 48, 43], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [759, 759], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L759", "sha256_short12": "33a21115c7ba"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E08", "source": "p_dev", "target": "w_dev", "edge_line": 760, "node_lines": [744, 747], "condition": "包装接收 DEV 值，保留该值", "contains_case": false, "domain_count": 48, "evidence_keys": ["IN", "A", "D", "W"], "evidence_key_lines": [40, 42, 49, 43], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [760, 760], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L760", "sha256_short12": "24ba23f10009"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E09", "source": "p_zero", "target": "w_other", "edge_line": 761, "node_lines": [745, 748], "condition": "包装接收零，取 OTHER", "contains_case": false, "domain_count": 16, "evidence_keys": ["IN", "A", "W", "O"], "evidence_key_lines": [40, 42, 43, 50], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [761, 761], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L761", "sha256_short12": "2a5ebfe19812"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E10", "source": "bz", "target": "ready_yes", "edge_line": 762, "node_lines": [741, 749], "condition": "BUSY 清零", "contains_case": false, "domain_count": 128, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [40, 44, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [762, 762], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L762", "sha256_short12": "c96199158758"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E11", "source": "bz", "target": "ff", "edge_line": 763, "node_lines": [741, 742], "condition": "BUSY 置位，进入整字节哨兵判定", "contains_case": true, "domain_count": 128, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [40, 44, 47], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [763, 763], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L763", "sha256_short12": "544d90e63aea"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E12", "source": "ff", "target": "ready_nodev", "edge_line": 764, "node_lines": [742, 750], "condition": "字节等于 FF", "contains_case": true, "domain_count": 1, "evidence_keys": ["IN", "R", "ND"], "evidence_key_lines": [40, 44, 51], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [764, 764], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L764", "sha256_short12": "741c9e8a14f3"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E13", "source": "ff", "target": "ready_wait", "edge_line": 765, "node_lines": [742, 751], "condition": "字节不等于 FF", "contains_case": false, "domain_count": 127, "evidence_keys": ["IN", "R"], "evidence_key_lines": [40, 44], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825"], "edge_use": {"file": "facts-and-boundaries.yaml", "lines": [765, 765], "purpose": "本案所核原图有向边", "target": "facts-and-boundaries.yaml#L765", "sha256_short12": "48669a6ffda8"}}
graph_case_reads_DOT:
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E01", "source": "status", "target": "bq", "edge_line": 286, "node_lines": [272, 273], "condition": "进入主掩码", "contains_case": true, "domain_count": 256, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [42, 43, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [286, 286], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L286", "sha256_short12": "087656e5f81c"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E02", "source": "status", "target": "bz", "edge_line": 287, "node_lines": [272, 275], "condition": "进入就绪判定", "contains_case": true, "domain_count": 256, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [42, 45, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [287, 287], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L287", "sha256_short12": "264a96dba6bf"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E03", "source": "bq", "target": "p_hsm", "edge_line": 288, "node_lines": [273, 277], "condition": "BUSY 或 DRQ 置位", "contains_case": true, "domain_count": 192, "evidence_keys": ["IN", "A", "SB", "H"], "evidence_key_lines": [42, 43, 48, 49], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [288, 288], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L288", "sha256_short12": "b3b759acb81b"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E04", "source": "bq", "target": "ed", "edge_line": 289, "node_lines": [273, 274], "condition": "两位均清零，进入 ERR/DF 判定", "contains_case": false, "domain_count": 64, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [42, 43, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [289, 289], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L289", "sha256_short12": "a5aa67ef9cba"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E05", "source": "ed", "target": "p_dev", "edge_line": 290, "node_lines": [274, 278], "condition": "ERR 或 DF 置位", "contains_case": false, "domain_count": 48, "evidence_keys": ["IN", "A", "SB", "D"], "evidence_key_lines": [42, 43, 48, 50], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [290, 290], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L290", "sha256_short12": "e3a0c8c4ec24"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E06", "source": "ed", "target": "p_zero", "edge_line": 291, "node_lines": [274, 279], "condition": "两位均清零，返回字面量零", "contains_case": false, "domain_count": 16, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [42, 43, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [291, 291], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L291", "sha256_short12": "54740f05c7c9"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E07", "source": "p_hsm", "target": "w_hsm", "edge_line": 292, "node_lines": [277, 280], "condition": "包装接收 HSM 值，保留该值", "contains_case": true, "domain_count": 192, "evidence_keys": ["IN", "A", "H", "W"], "evidence_key_lines": [42, 43, 49, 44], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [292, 292], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L292", "sha256_short12": "bef3223c6641"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E08", "source": "p_dev", "target": "w_dev", "edge_line": 293, "node_lines": [278, 281], "condition": "包装接收 DEV 值，保留该值", "contains_case": false, "domain_count": 48, "evidence_keys": ["IN", "A", "D", "W"], "evidence_key_lines": [42, 43, 50, 44], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [293, 293], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L293", "sha256_short12": "0bb251f3b6be"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E09", "source": "p_zero", "target": "w_other", "edge_line": 294, "node_lines": [279, 282], "condition": "包装接收零，取 OTHER", "contains_case": false, "domain_count": 16, "evidence_keys": ["IN", "A", "W", "O"], "evidence_key_lines": [42, 43, 44, 51], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [294, 294], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L294", "sha256_short12": "0a8fea73576c"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E10", "source": "bz", "target": "ready_yes", "edge_line": 295, "node_lines": [275, 283], "condition": "BUSY 清零", "contains_case": true, "domain_count": 128, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [42, 45, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [295, 295], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L295", "sha256_short12": "c9ea183bea7d"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E11", "source": "bz", "target": "ff", "edge_line": 296, "node_lines": [275, 276], "condition": "BUSY 置位，进入整字节哨兵判定", "contains_case": false, "domain_count": 128, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [42, 45, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [296, 296], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L296", "sha256_short12": "177e695b8cf0"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E12", "source": "ff", "target": "ready_nodev", "edge_line": 297, "node_lines": [276, 284], "condition": "字节等于 FF", "contains_case": false, "domain_count": 1, "evidence_keys": ["IN", "R", "ND"], "evidence_key_lines": [42, 45, 52], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [297, 297], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L297", "sha256_short12": "b29a3556b189"}}
- {"case_id": "S07", "status": "09", "case_key_line": 81, "case_contract_line": 281, "edge_id": "E13", "source": "ff", "target": "ready_wait", "edge_line": 298, "node_lines": [276, 285], "condition": "字节不等于 FF", "contains_case": false, "domain_count": 127, "evidence_keys": ["IN", "R"], "evidence_key_lines": [42, 45], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [298, 298], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L298", "sha256_short12": "21b2b405268b"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E01", "source": "status", "target": "bq", "edge_line": 286, "node_lines": [272, 273], "condition": "进入主掩码", "contains_case": true, "domain_count": 256, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [42, 43, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [286, 286], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L286", "sha256_short12": "087656e5f81c"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E02", "source": "status", "target": "bz", "edge_line": 287, "node_lines": [272, 275], "condition": "进入就绪判定", "contains_case": true, "domain_count": 256, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [42, 45, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [287, 287], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L287", "sha256_short12": "264a96dba6bf"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E03", "source": "bq", "target": "p_hsm", "edge_line": 288, "node_lines": [273, 277], "condition": "BUSY 或 DRQ 置位", "contains_case": true, "domain_count": 192, "evidence_keys": ["IN", "A", "SB", "H"], "evidence_key_lines": [42, 43, 48, 49], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [288, 288], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L288", "sha256_short12": "b3b759acb81b"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E04", "source": "bq", "target": "ed", "edge_line": 289, "node_lines": [273, 274], "condition": "两位均清零，进入 ERR/DF 判定", "contains_case": false, "domain_count": 64, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [42, 43, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [289, 289], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L289", "sha256_short12": "a5aa67ef9cba"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E05", "source": "ed", "target": "p_dev", "edge_line": 290, "node_lines": [274, 278], "condition": "ERR 或 DF 置位", "contains_case": false, "domain_count": 48, "evidence_keys": ["IN", "A", "SB", "D"], "evidence_key_lines": [42, 43, 48, 50], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [290, 290], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L290", "sha256_short12": "e3a0c8c4ec24"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E06", "source": "ed", "target": "p_zero", "edge_line": 291, "node_lines": [274, 279], "condition": "两位均清零，返回字面量零", "contains_case": false, "domain_count": 16, "evidence_keys": ["IN", "A", "SB"], "evidence_key_lines": [42, 43, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [291, 291], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L291", "sha256_short12": "54740f05c7c9"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E07", "source": "p_hsm", "target": "w_hsm", "edge_line": 292, "node_lines": [277, 280], "condition": "包装接收 HSM 值，保留该值", "contains_case": true, "domain_count": 192, "evidence_keys": ["IN", "A", "H", "W"], "evidence_key_lines": [42, 43, 49, 44], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [292, 292], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L292", "sha256_short12": "bef3223c6641"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E08", "source": "p_dev", "target": "w_dev", "edge_line": 293, "node_lines": [278, 281], "condition": "包装接收 DEV 值，保留该值", "contains_case": false, "domain_count": 48, "evidence_keys": ["IN", "A", "D", "W"], "evidence_key_lines": [42, 43, 50, 44], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [293, 293], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L293", "sha256_short12": "0bb251f3b6be"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E09", "source": "p_zero", "target": "w_other", "edge_line": 294, "node_lines": [279, 282], "condition": "包装接收零，取 OTHER", "contains_case": false, "domain_count": 16, "evidence_keys": ["IN", "A", "W", "O"], "evidence_key_lines": [42, 43, 44, 51], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [294, 294], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L294", "sha256_short12": "0a8fea73576c"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E10", "source": "bz", "target": "ready_yes", "edge_line": 295, "node_lines": [275, 283], "condition": "BUSY 清零", "contains_case": false, "domain_count": 128, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [42, 45, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [295, 295], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L295", "sha256_short12": "c9ea183bea7d"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E11", "source": "bz", "target": "ff", "edge_line": 296, "node_lines": [275, 276], "condition": "BUSY 置位，进入整字节哨兵判定", "contains_case": true, "domain_count": 128, "evidence_keys": ["IN", "R", "SB"], "evidence_key_lines": [42, 45, 48], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166-L173"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [296, 296], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L296", "sha256_short12": "177e695b8cf0"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E12", "source": "ff", "target": "ready_nodev", "edge_line": 297, "node_lines": [276, 284], "condition": "字节等于 FF", "contains_case": true, "domain_count": 1, "evidence_keys": ["IN", "R", "ND"], "evidence_key_lines": [42, 45, 52], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [297, 297], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L297", "sha256_short12": "b29a3556b189"}}
- {"case_id": "S14", "status": "FF", "case_key_line": 88, "case_contract_line": 281, "edge_id": "E13", "source": "ff", "target": "ready_wait", "edge_line": 298, "node_lines": [276, 285], "condition": "字节不等于 FF", "contains_case": false, "domain_count": 127, "evidence_keys": ["IN", "R"], "evidence_key_lines": [42, 45], "evidence_targets": ["https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283", "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825"], "edge_use": {"file": "kernel-ata-status-returns-paths.dot", "lines": [298, 298], "purpose": "本案所核原图有向边", "target": "kernel-ata-status-returns-paths.dot#L298", "sha256_short12": "21b2b405268b"}}
formal_quote_windows:
- {"id": "Q1", "symbol": "ac_err_mask", "definition_lines": [1796, 1802], "raw_window": {"source": "LIB", "lines": [1797, 1801], "purpose": "正式逐字引文窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1797-L1801", "sha256_short12": "484aaa2f89df"}, "signature": {"source": "LIB", "lines": [1796, 1796], "purpose": "该正式引文符号的签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796", "sha256_short12": "490246f4fc40"}, "contract_quote": {"source": "C268", "lines": [291, 291], "purpose": "合同的原字节指标", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L291", "sha256_short12": "428809bdc0df"}, "bytes": 128, "TAB": 12, "LF": 5, "sha256_short12": "484aaa2f89df"}
- {"id": "Q2", "symbol": "__ac_err_mask", "definition_lines": [1804, 1810], "raw_window": {"source": "LIB", "lines": [1806, 1809], "purpose": "正式逐字引文窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1806-L1809", "sha256_short12": "cdfa6e64d2c3"}, "signature": {"source": "LIB", "lines": [1804, 1804], "purpose": "该正式引文符号的签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804", "sha256_short12": "1bf1b624c4a5"}, "contract_quote": {"source": "C268", "lines": [292, 292], "purpose": "合同的原字节指标", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L292", "sha256_short12": "df50ee309b35"}, "bytes": 99, "TAB": 9, "LF": 4, "sha256_short12": "cdfa6e64d2c3"}
- {"id": "Q3", "symbol": "ata_check_ready", "definition_lines": [1816, 1825], "raw_window": {"source": "LIB", "lines": [1817, 1818], "purpose": "正式逐字引文窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1817-L1818", "sha256_short12": "133986fb2e2a"}, "signature": {"source": "LIB", "lines": [1816, 1816], "purpose": "该正式引文符号的签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816", "sha256_short12": "51f2be710d53"}, "contract_quote": {"source": "C268", "lines": [293, 293], "purpose": "合同的原字节指标", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L293", "sha256_short12": "e18929142538"}, "bytes": 41, "TAB": 5, "LF": 2, "sha256_short12": "133986fb2e2a"}
- {"id": "Q4", "symbol": "ata_check_ready", "definition_lines": [1816, 1825], "raw_window": {"source": "LIB", "lines": [1821, 1824], "purpose": "正式逐字引文窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1821-L1824", "sha256_short12": "c725633694cc"}, "signature": {"source": "LIB", "lines": [1816, 1816], "purpose": "该正式引文符号的签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816", "sha256_short12": "51f2be710d53"}, "contract_quote": {"source": "C268", "lines": [294, 294], "purpose": "合同的原字节指标", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L294", "sha256_short12": "8362e1bd8022"}, "bytes": 54, "TAB": 7, "LF": 4, "sha256_short12": "c725633694cc"}
R197_03:
  qualified_id: CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03
  status: 已补正，待独审
  original_key: measured_P6
  original:
    source: E197
    lines:
    - 77
    - 77
    purpose: 197 本件原用途、原 data 与原目标
    target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L77
    sha256_short12: 371b2f79847e
    data:
      source: P03
      lines:
      - 55
      - 65
      field: 冻结后复计数责任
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
current_model_evidence:
  covers: {"file": "facts-and-boundaries.yaml", "lines": [432, 432], "purpose": "两路覆盖、类型及值比较的冻结实数", "target": "facts-and-boundaries.yaml#L432", "sha256_short12": "c27ce81c9c44"}
  cases: {"file": "facts-and-boundaries.yaml", "lines": [433, 447], "purpose": "14 个具名输入及带类型的两路回填", "target": "facts-and-boundaries.yaml#L433-L447", "sha256_short12": "dccde526b014"}
  classes: {"file": "facts-and-boundaries.yaml", "lines": [448, 453], "purpose": "五类的各路计数和端点", "target": "facts-and-boundaries.yaml#L448-L453", "sha256_short12": "35eb2fb18685"}
  bits: {"file": "facts-and-boundaries.yaml", "lines": [454, 462], "purpose": "各位各接口的两路统计", "target": "facts-and-boundaries.yaml#L454-L462", "sha256_short12": "113c360350fe"}
  domain: {"file": "facts-and-boundaries.yaml", "lines": [463, 719], "purpose": "256 行两路原字及求值迹线", "target": "facts-and-boundaries.yaml#L463-L719", "sha256_short12": "03eee4b85584"}
body_link_ledger:
- {"occurrence": 1, "physical_line": 627, "label": "268 题域与证据窗", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L294"}
- {"occurrence": 2, "physical_line": 627, "label": "冻结全域数据", "target": "facts-and-boundaries.yaml#L463-L719"}
- {"occurrence": 3, "physical_line": 627, "label": "设备含义原注释", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1820"}
- {"occurrence": 4, "physical_line": 627, "label": "设计、实例与协调发表", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L7-L16"}
- {"occurrence": 5, "physical_line": 633, "label": "签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796"}
- {"occurrence": 6, "physical_line": 633, "label": "逐字窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1797-L1801"}
- {"occurrence": 7, "physical_line": 633, "label": "合同指标", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L291"}
- {"occurrence": 8, "physical_line": 647, "label": "签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804"}
- {"occurrence": 9, "physical_line": 647, "label": "逐字窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1806-L1809"}
- {"occurrence": 10, "physical_line": 647, "label": "合同指标", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L292"}
- {"occurrence": 11, "physical_line": 660, "label": "签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816"}
- {"occurrence": 12, "physical_line": 660, "label": "逐字窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1817-L1818"}
- {"occurrence": 13, "physical_line": 660, "label": "合同指标", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L293"}
- {"occurrence": 14, "physical_line": 671, "label": "签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816"}
- {"occurrence": 15, "physical_line": 671, "label": "逐字窗", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1821-L1824"}
- {"occurrence": 16, "physical_line": 671, "label": "合同指标", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L294"}
- {"occurrence": 17, "physical_line": 684, "label": "两案输入原行", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283"}
- {"occurrence": 18, "physical_line": 684, "label": "两图要求", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L296-L318"}
- {"occurrence": 19, "physical_line": 684, "label": "同案带类型三值", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 20, "physical_line": 688, "label": "输入原键", "target": "facts-and-boundaries.yaml#L75-L88"}
- {"occurrence": 21, "physical_line": 688, "label": "取数键表", "target": "facts-and-boundaries.yaml#L40-L51"}
- {"occurrence": 22, "physical_line": 688, "label": "节点物理行", "target": "facts-and-boundaries.yaml#L738-L751"}
- {"occurrence": 23, "physical_line": 688, "label": "边物理行", "target": "facts-and-boundaries.yaml#L753-L765"}
- {"occurrence": 24, "physical_line": 692, "label": "E01 status → bq", "target": "facts-and-boundaries.yaml#L753"}
- {"occurrence": 25, "physical_line": 693, "label": "E02 status → bz", "target": "facts-and-boundaries.yaml#L754"}
- {"occurrence": 26, "physical_line": 694, "label": "E03 bq → p_hsm", "target": "facts-and-boundaries.yaml#L755"}
- {"occurrence": 27, "physical_line": 695, "label": "E04 bq → ed", "target": "facts-and-boundaries.yaml#L756"}
- {"occurrence": 28, "physical_line": 696, "label": "E05 ed → p_dev", "target": "facts-and-boundaries.yaml#L757"}
- {"occurrence": 29, "physical_line": 697, "label": "E06 ed → p_zero", "target": "facts-and-boundaries.yaml#L758"}
- {"occurrence": 30, "physical_line": 698, "label": "E07 p_hsm → w_hsm", "target": "facts-and-boundaries.yaml#L759"}
- {"occurrence": 31, "physical_line": 699, "label": "E08 p_dev → w_dev", "target": "facts-and-boundaries.yaml#L760"}
- {"occurrence": 32, "physical_line": 700, "label": "E09 p_zero → w_other", "target": "facts-and-boundaries.yaml#L761"}
- {"occurrence": 33, "physical_line": 701, "label": "E10 bz → ready_yes", "target": "facts-and-boundaries.yaml#L762"}
- {"occurrence": 34, "physical_line": 702, "label": "E11 bz → ff", "target": "facts-and-boundaries.yaml#L763"}
- {"occurrence": 35, "physical_line": 703, "label": "E12 ff → ready_nodev", "target": "facts-and-boundaries.yaml#L764"}
- {"occurrence": 36, "physical_line": 704, "label": "E13 ff → ready_wait", "target": "facts-and-boundaries.yaml#L765"}
- {"occurrence": 37, "physical_line": 705, "label": "E01 status → bq", "target": "facts-and-boundaries.yaml#L753"}
- {"occurrence": 38, "physical_line": 706, "label": "E02 status → bz", "target": "facts-and-boundaries.yaml#L754"}
- {"occurrence": 39, "physical_line": 707, "label": "E03 bq → p_hsm", "target": "facts-and-boundaries.yaml#L755"}
- {"occurrence": 40, "physical_line": 708, "label": "E04 bq → ed", "target": "facts-and-boundaries.yaml#L756"}
- {"occurrence": 41, "physical_line": 709, "label": "E05 ed → p_dev", "target": "facts-and-boundaries.yaml#L757"}
- {"occurrence": 42, "physical_line": 710, "label": "E06 ed → p_zero", "target": "facts-and-boundaries.yaml#L758"}
- {"occurrence": 43, "physical_line": 711, "label": "E07 p_hsm → w_hsm", "target": "facts-and-boundaries.yaml#L759"}
- {"occurrence": 44, "physical_line": 712, "label": "E08 p_dev → w_dev", "target": "facts-and-boundaries.yaml#L760"}
- {"occurrence": 45, "physical_line": 713, "label": "E09 p_zero → w_other", "target": "facts-and-boundaries.yaml#L761"}
- {"occurrence": 46, "physical_line": 714, "label": "E10 bz → ready_yes", "target": "facts-and-boundaries.yaml#L762"}
- {"occurrence": 47, "physical_line": 715, "label": "E11 bz → ff", "target": "facts-and-boundaries.yaml#L763"}
- {"occurrence": 48, "physical_line": 716, "label": "E12 ff → ready_nodev", "target": "facts-and-boundaries.yaml#L764"}
- {"occurrence": 49, "physical_line": 717, "label": "E13 ff → ready_wait", "target": "facts-and-boundaries.yaml#L765"}
- {"occurrence": 50, "physical_line": 719, "label": "原图节点", "target": "facts-and-boundaries.yaml#L738-L751"}
- {"occurrence": 51, "physical_line": 719, "label": "具名案原值", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 52, "physical_line": 720, "label": "原图节点", "target": "facts-and-boundaries.yaml#L738-L751"}
- {"occurrence": 53, "physical_line": 720, "label": "具名案原值", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 54, "physical_line": 724, "label": "输入原键", "target": "kernel-ata-status-returns-paths.dot#L75-L88"}
- {"occurrence": 55, "physical_line": 724, "label": "取数键表", "target": "kernel-ata-status-returns-paths.dot#L42-L52"}
- {"occurrence": 56, "physical_line": 724, "label": "节点物理行", "target": "kernel-ata-status-returns-paths.dot#L272-L285"}
- {"occurrence": 57, "physical_line": 724, "label": "边物理行", "target": "kernel-ata-status-returns-paths.dot#L286-L298"}
- {"occurrence": 58, "physical_line": 728, "label": "E01 status → bq", "target": "kernel-ata-status-returns-paths.dot#L286"}
- {"occurrence": 59, "physical_line": 729, "label": "E02 status → bz", "target": "kernel-ata-status-returns-paths.dot#L287"}
- {"occurrence": 60, "physical_line": 730, "label": "E03 bq → p_hsm", "target": "kernel-ata-status-returns-paths.dot#L288"}
- {"occurrence": 61, "physical_line": 731, "label": "E04 bq → ed", "target": "kernel-ata-status-returns-paths.dot#L289"}
- {"occurrence": 62, "physical_line": 732, "label": "E05 ed → p_dev", "target": "kernel-ata-status-returns-paths.dot#L290"}
- {"occurrence": 63, "physical_line": 733, "label": "E06 ed → p_zero", "target": "kernel-ata-status-returns-paths.dot#L291"}
- {"occurrence": 64, "physical_line": 734, "label": "E07 p_hsm → w_hsm", "target": "kernel-ata-status-returns-paths.dot#L292"}
- {"occurrence": 65, "physical_line": 735, "label": "E08 p_dev → w_dev", "target": "kernel-ata-status-returns-paths.dot#L293"}
- {"occurrence": 66, "physical_line": 736, "label": "E09 p_zero → w_other", "target": "kernel-ata-status-returns-paths.dot#L294"}
- {"occurrence": 67, "physical_line": 737, "label": "E10 bz → ready_yes", "target": "kernel-ata-status-returns-paths.dot#L295"}
- {"occurrence": 68, "physical_line": 738, "label": "E11 bz → ff", "target": "kernel-ata-status-returns-paths.dot#L296"}
- {"occurrence": 69, "physical_line": 739, "label": "E12 ff → ready_nodev", "target": "kernel-ata-status-returns-paths.dot#L297"}
- {"occurrence": 70, "physical_line": 740, "label": "E13 ff → ready_wait", "target": "kernel-ata-status-returns-paths.dot#L298"}
- {"occurrence": 71, "physical_line": 741, "label": "E01 status → bq", "target": "kernel-ata-status-returns-paths.dot#L286"}
- {"occurrence": 72, "physical_line": 742, "label": "E02 status → bz", "target": "kernel-ata-status-returns-paths.dot#L287"}
- {"occurrence": 73, "physical_line": 743, "label": "E03 bq → p_hsm", "target": "kernel-ata-status-returns-paths.dot#L288"}
- {"occurrence": 74, "physical_line": 744, "label": "E04 bq → ed", "target": "kernel-ata-status-returns-paths.dot#L289"}
- {"occurrence": 75, "physical_line": 745, "label": "E05 ed → p_dev", "target": "kernel-ata-status-returns-paths.dot#L290"}
- {"occurrence": 76, "physical_line": 746, "label": "E06 ed → p_zero", "target": "kernel-ata-status-returns-paths.dot#L291"}
- {"occurrence": 77, "physical_line": 747, "label": "E07 p_hsm → w_hsm", "target": "kernel-ata-status-returns-paths.dot#L292"}
- {"occurrence": 78, "physical_line": 748, "label": "E08 p_dev → w_dev", "target": "kernel-ata-status-returns-paths.dot#L293"}
- {"occurrence": 79, "physical_line": 749, "label": "E09 p_zero → w_other", "target": "kernel-ata-status-returns-paths.dot#L294"}
- {"occurrence": 80, "physical_line": 750, "label": "E10 bz → ready_yes", "target": "kernel-ata-status-returns-paths.dot#L295"}
- {"occurrence": 81, "physical_line": 751, "label": "E11 bz → ff", "target": "kernel-ata-status-returns-paths.dot#L296"}
- {"occurrence": 82, "physical_line": 752, "label": "E12 ff → ready_nodev", "target": "kernel-ata-status-returns-paths.dot#L297"}
- {"occurrence": 83, "physical_line": 753, "label": "E13 ff → ready_wait", "target": "kernel-ata-status-returns-paths.dot#L298"}
- {"occurrence": 84, "physical_line": 755, "label": "原图节点", "target": "kernel-ata-status-returns-paths.dot#L272-L285"}
- {"occurrence": 85, "physical_line": 755, "label": "具名案原值", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 86, "physical_line": 756, "label": "原图节点", "target": "kernel-ata-status-returns-paths.dot#L272-L285"}
- {"occurrence": 87, "physical_line": 756, "label": "具名案原值", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 88, "physical_line": 760, "label": "原 author_scope", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L36"}
- {"occurrence": 89, "physical_line": 760, "label": "原六件职责", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456"}
- {"occurrence": 90, "physical_line": 760, "label": "历史阶段字段", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19"}
- {"occurrence": 91, "physical_line": 760, "label": "原 author_boundary", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L37"}
- {"occurrence": 92, "physical_line": 760, "label": "原操作边界", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466"}
- {"occurrence": 93, "physical_line": 760, "label": "历史发表人、实例和配置", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16"}
- {"occurrence": 94, "physical_line": 764, "label": "旧笔 measured_P6", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L77"}
- {"occurrence": 95, "physical_line": 764, "label": "旧协议 P6 规约", "target": "https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65"}
- {"occurrence": 96, "physical_line": 764, "label": "197 作者实测字段", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L214"}
- {"occurrence": 97, "physical_line": 764, "label": "197 具名独审实数", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L160-L163"}
- {"occurrence": 98, "physical_line": 764, "label": "原独审署名", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L240"}
- {"occurrence": 99, "physical_line": 768, "label": "ata_id_sct_data_tables 原证据", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L195-L199"}
- {"occurrence": 100, "physical_line": 768, "label": "固定 ata.h 原字节", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L781"}
- {"occurrence": 101, "physical_line": 769, "label": "ata_id_sct_features_ctrl 原证据", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L205-L209"}
- {"occurrence": 102, "physical_line": 769, "label": "固定 ata.h 原字节", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L785"}
- {"occurrence": 103, "physical_line": 770, "label": "ata_id_sct_error_recovery_ctrl 原证据", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L215-L219"}
- {"occurrence": 104, "physical_line": 770, "label": "固定 ata.h 原字节", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L789"}
- {"occurrence": 105, "physical_line": 771, "label": "ata_id_sct_long_sector_access 原证据", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L225-L229"}
- {"occurrence": 106, "physical_line": 771, "label": "固定 ata.h 原字节", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L793"}
- {"occurrence": 107, "physical_line": 772, "label": "ata_id_sct_supported 原证据", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L235-L239"}
- {"occurrence": 108, "physical_line": 772, "label": "固定 ata.h 原字节", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L797"}
---

# ATA 状态返回的逐字证据与双图回读

四个正式源码窗各自保留 TAB、行内字节和结尾 LF。具名例及计数来自本批固定题值和冻结事实件，图样例由两份实物分别取数。 [268 题域与证据窗](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L294) · [冻结全域数据](facts-and-boundaries.yaml#L463-L719) · [设备含义原注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1820) · [设计、实例与协调发表](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L7-L16)

## 本批四个正式窗

### Q1 ac_err_mask

128 字节，12 TAB，5 LF，SHA-256 短 12 `484aaa2f89df`。 [签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796) · [逐字窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1797-L1801) · [合同指标](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L291)

[VERIFIED mykernel/include/linux/drivers/libata.h::ac_err_mask]

```c
		if (status & (ATA_BUSY | ATA_DRQ))
			return AC_ERR_HSM;
		if (status & (ATA_ERR | ATA_DF))
			return AC_ERR_DEV;
		return 0;
```

### Q2 __ac_err_mask

99 字节，9 TAB，4 LF，SHA-256 短 12 `cdfa6e64d2c3`。 [签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804) · [逐字窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1806-L1809) · [合同指标](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L292)

[VERIFIED mykernel/include/linux/drivers/libata.h::__ac_err_mask]

```c
		unsigned int mask = ac_err_mask(status);
		if (mask == 0)
			return AC_ERR_OTHER;
		return mask;
```

### Q3 ata_check_ready

41 字节，5 TAB，2 LF，SHA-256 短 12 `133986fb2e2a`。 [签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816) · [逐字窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1817-L1818) · [合同指标](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L293)

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_check_ready]

```c
		if (!(status & ATA_BUSY))
			return 1;
```

### Q4 ata_check_ready

54 字节，7 TAB，4 LF，SHA-256 短 12 `c725633694cc`。 [签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816) · [逐字窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1821-L1824) · [合同指标](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L294)

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_check_ready]

```c
		if (status == 0xff)
			return -ENODEV;

		return 0;
```

## 两个具名案在两图的逐边读取

S07 是 09，S14 是 FF。每图复取 13 条边在两案中的 26 笔成员判断。节点行和键行出自相应图件；键序与其实际固定目标均在本件头部逐笔保留。 [两案输入原行](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283) · [两图要求](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L296-L318) · [同案带类型三值](facts-and-boundaries.yaml#L433-L447)

### 事实 YAML

92877 字节，765 LF，Git Blob 短 12 `62940e87db39`，SHA-256 短 12 `8fd074d5a52e`。 [输入原键](facts-and-boundaries.yaml#L75-L88) · [取数键表](facts-and-boundaries.yaml#L40-L51) · [节点物理行](facts-and-boundaries.yaml#L738-L751) · [边物理行](facts-and-boundaries.yaml#L753-L765)

| 案 | 原字节 | 有向边 | 节点行 | 进入条件 | 经过 | 全域次数 | 键序 | 键行 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S07 | `09` | [E01 status → bq](facts-and-boundaries.yaml#L753) | 738 / 739 | 进入主掩码 | 是 | 256 | IN, A, SB | 40 / 42 / 47 |
| S07 | `09` | [E02 status → bz](facts-and-boundaries.yaml#L754) | 738 / 741 | 进入就绪判定 | 是 | 256 | IN, R, SB | 40 / 44 / 47 |
| S07 | `09` | [E03 bq → p_hsm](facts-and-boundaries.yaml#L755) | 739 / 743 | BUSY 或 DRQ 置位 | 是 | 192 | IN, A, SB, H | 40 / 42 / 47 / 48 |
| S07 | `09` | [E04 bq → ed](facts-and-boundaries.yaml#L756) | 739 / 740 | 两位均清零，进入 ERR/DF 判定 | 否 | 64 | IN, A, SB | 40 / 42 / 47 |
| S07 | `09` | [E05 ed → p_dev](facts-and-boundaries.yaml#L757) | 740 / 744 | ERR 或 DF 置位 | 否 | 48 | IN, A, SB, D | 40 / 42 / 47 / 49 |
| S07 | `09` | [E06 ed → p_zero](facts-and-boundaries.yaml#L758) | 740 / 745 | 两位均清零，返回字面量零 | 否 | 16 | IN, A, SB | 40 / 42 / 47 |
| S07 | `09` | [E07 p_hsm → w_hsm](facts-and-boundaries.yaml#L759) | 743 / 746 | 包装接收 HSM 值，保留该值 | 是 | 192 | IN, A, H, W | 40 / 42 / 48 / 43 |
| S07 | `09` | [E08 p_dev → w_dev](facts-and-boundaries.yaml#L760) | 744 / 747 | 包装接收 DEV 值，保留该值 | 否 | 48 | IN, A, D, W | 40 / 42 / 49 / 43 |
| S07 | `09` | [E09 p_zero → w_other](facts-and-boundaries.yaml#L761) | 745 / 748 | 包装接收零，取 OTHER | 否 | 16 | IN, A, W, O | 40 / 42 / 43 / 50 |
| S07 | `09` | [E10 bz → ready_yes](facts-and-boundaries.yaml#L762) | 741 / 749 | BUSY 清零 | 是 | 128 | IN, R, SB | 40 / 44 / 47 |
| S07 | `09` | [E11 bz → ff](facts-and-boundaries.yaml#L763) | 741 / 742 | BUSY 置位，进入整字节哨兵判定 | 否 | 128 | IN, R, SB | 40 / 44 / 47 |
| S07 | `09` | [E12 ff → ready_nodev](facts-and-boundaries.yaml#L764) | 742 / 750 | 字节等于 FF | 否 | 1 | IN, R, ND | 40 / 44 / 51 |
| S07 | `09` | [E13 ff → ready_wait](facts-and-boundaries.yaml#L765) | 742 / 751 | 字节不等于 FF | 否 | 127 | IN, R | 40 / 44 |
| S14 | `FF` | [E01 status → bq](facts-and-boundaries.yaml#L753) | 738 / 739 | 进入主掩码 | 是 | 256 | IN, A, SB | 40 / 42 / 47 |
| S14 | `FF` | [E02 status → bz](facts-and-boundaries.yaml#L754) | 738 / 741 | 进入就绪判定 | 是 | 256 | IN, R, SB | 40 / 44 / 47 |
| S14 | `FF` | [E03 bq → p_hsm](facts-and-boundaries.yaml#L755) | 739 / 743 | BUSY 或 DRQ 置位 | 是 | 192 | IN, A, SB, H | 40 / 42 / 47 / 48 |
| S14 | `FF` | [E04 bq → ed](facts-and-boundaries.yaml#L756) | 739 / 740 | 两位均清零，进入 ERR/DF 判定 | 否 | 64 | IN, A, SB | 40 / 42 / 47 |
| S14 | `FF` | [E05 ed → p_dev](facts-and-boundaries.yaml#L757) | 740 / 744 | ERR 或 DF 置位 | 否 | 48 | IN, A, SB, D | 40 / 42 / 47 / 49 |
| S14 | `FF` | [E06 ed → p_zero](facts-and-boundaries.yaml#L758) | 740 / 745 | 两位均清零，返回字面量零 | 否 | 16 | IN, A, SB | 40 / 42 / 47 |
| S14 | `FF` | [E07 p_hsm → w_hsm](facts-and-boundaries.yaml#L759) | 743 / 746 | 包装接收 HSM 值，保留该值 | 是 | 192 | IN, A, H, W | 40 / 42 / 48 / 43 |
| S14 | `FF` | [E08 p_dev → w_dev](facts-and-boundaries.yaml#L760) | 744 / 747 | 包装接收 DEV 值，保留该值 | 否 | 48 | IN, A, D, W | 40 / 42 / 49 / 43 |
| S14 | `FF` | [E09 p_zero → w_other](facts-and-boundaries.yaml#L761) | 745 / 748 | 包装接收零，取 OTHER | 否 | 16 | IN, A, W, O | 40 / 42 / 43 / 50 |
| S14 | `FF` | [E10 bz → ready_yes](facts-and-boundaries.yaml#L762) | 741 / 749 | BUSY 清零 | 否 | 128 | IN, R, SB | 40 / 44 / 47 |
| S14 | `FF` | [E11 bz → ff](facts-and-boundaries.yaml#L763) | 741 / 742 | BUSY 置位，进入整字节哨兵判定 | 是 | 128 | IN, R, SB | 40 / 44 / 47 |
| S14 | `FF` | [E12 ff → ready_nodev](facts-and-boundaries.yaml#L764) | 742 / 750 | 字节等于 FF | 是 | 1 | IN, R, ND | 40 / 44 / 51 |
| S14 | `FF` | [E13 ff → ready_wait](facts-and-boundaries.yaml#L765) | 742 / 751 | 字节不等于 FF | 否 | 127 | IN, R | 40 / 44 |

- S07（09）的三处结果节点依接口顺序为 `p_hsm`、`w_hsm`、`ready_yes`，三值 `2/2/1`，类型 `unsigned int / unsigned int / int`。 [原图节点](facts-and-boundaries.yaml#L738-L751) · [具名案原值](facts-and-boundaries.yaml#L433-L447)
- S14（FF）的三处结果节点依接口顺序为 `p_hsm`、`w_hsm`、`ready_nodev`，三值 `2/2/-19`，类型 `unsigned int / unsigned int / int`。 [原图节点](facts-and-boundaries.yaml#L738-L751) · [具名案原值](facts-and-boundaries.yaml#L433-L447)

### 纯文本 DOT

31476 字节，299 LF，Git Blob 短 12 `2d218d87440e`，SHA-256 短 12 `b309c8a44d2e`。 [输入原键](kernel-ata-status-returns-paths.dot#L75-L88) · [取数键表](kernel-ata-status-returns-paths.dot#L42-L52) · [节点物理行](kernel-ata-status-returns-paths.dot#L272-L285) · [边物理行](kernel-ata-status-returns-paths.dot#L286-L298)

| 案 | 原字节 | 有向边 | 节点行 | 进入条件 | 经过 | 全域次数 | 键序 | 键行 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S07 | `09` | [E01 status → bq](kernel-ata-status-returns-paths.dot#L286) | 272 / 273 | 进入主掩码 | 是 | 256 | IN, A, SB | 42 / 43 / 48 |
| S07 | `09` | [E02 status → bz](kernel-ata-status-returns-paths.dot#L287) | 272 / 275 | 进入就绪判定 | 是 | 256 | IN, R, SB | 42 / 45 / 48 |
| S07 | `09` | [E03 bq → p_hsm](kernel-ata-status-returns-paths.dot#L288) | 273 / 277 | BUSY 或 DRQ 置位 | 是 | 192 | IN, A, SB, H | 42 / 43 / 48 / 49 |
| S07 | `09` | [E04 bq → ed](kernel-ata-status-returns-paths.dot#L289) | 273 / 274 | 两位均清零，进入 ERR/DF 判定 | 否 | 64 | IN, A, SB | 42 / 43 / 48 |
| S07 | `09` | [E05 ed → p_dev](kernel-ata-status-returns-paths.dot#L290) | 274 / 278 | ERR 或 DF 置位 | 否 | 48 | IN, A, SB, D | 42 / 43 / 48 / 50 |
| S07 | `09` | [E06 ed → p_zero](kernel-ata-status-returns-paths.dot#L291) | 274 / 279 | 两位均清零，返回字面量零 | 否 | 16 | IN, A, SB | 42 / 43 / 48 |
| S07 | `09` | [E07 p_hsm → w_hsm](kernel-ata-status-returns-paths.dot#L292) | 277 / 280 | 包装接收 HSM 值，保留该值 | 是 | 192 | IN, A, H, W | 42 / 43 / 49 / 44 |
| S07 | `09` | [E08 p_dev → w_dev](kernel-ata-status-returns-paths.dot#L293) | 278 / 281 | 包装接收 DEV 值，保留该值 | 否 | 48 | IN, A, D, W | 42 / 43 / 50 / 44 |
| S07 | `09` | [E09 p_zero → w_other](kernel-ata-status-returns-paths.dot#L294) | 279 / 282 | 包装接收零，取 OTHER | 否 | 16 | IN, A, W, O | 42 / 43 / 44 / 51 |
| S07 | `09` | [E10 bz → ready_yes](kernel-ata-status-returns-paths.dot#L295) | 275 / 283 | BUSY 清零 | 是 | 128 | IN, R, SB | 42 / 45 / 48 |
| S07 | `09` | [E11 bz → ff](kernel-ata-status-returns-paths.dot#L296) | 275 / 276 | BUSY 置位，进入整字节哨兵判定 | 否 | 128 | IN, R, SB | 42 / 45 / 48 |
| S07 | `09` | [E12 ff → ready_nodev](kernel-ata-status-returns-paths.dot#L297) | 276 / 284 | 字节等于 FF | 否 | 1 | IN, R, ND | 42 / 45 / 52 |
| S07 | `09` | [E13 ff → ready_wait](kernel-ata-status-returns-paths.dot#L298) | 276 / 285 | 字节不等于 FF | 否 | 127 | IN, R | 42 / 45 |
| S14 | `FF` | [E01 status → bq](kernel-ata-status-returns-paths.dot#L286) | 272 / 273 | 进入主掩码 | 是 | 256 | IN, A, SB | 42 / 43 / 48 |
| S14 | `FF` | [E02 status → bz](kernel-ata-status-returns-paths.dot#L287) | 272 / 275 | 进入就绪判定 | 是 | 256 | IN, R, SB | 42 / 45 / 48 |
| S14 | `FF` | [E03 bq → p_hsm](kernel-ata-status-returns-paths.dot#L288) | 273 / 277 | BUSY 或 DRQ 置位 | 是 | 192 | IN, A, SB, H | 42 / 43 / 48 / 49 |
| S14 | `FF` | [E04 bq → ed](kernel-ata-status-returns-paths.dot#L289) | 273 / 274 | 两位均清零，进入 ERR/DF 判定 | 否 | 64 | IN, A, SB | 42 / 43 / 48 |
| S14 | `FF` | [E05 ed → p_dev](kernel-ata-status-returns-paths.dot#L290) | 274 / 278 | ERR 或 DF 置位 | 否 | 48 | IN, A, SB, D | 42 / 43 / 48 / 50 |
| S14 | `FF` | [E06 ed → p_zero](kernel-ata-status-returns-paths.dot#L291) | 274 / 279 | 两位均清零，返回字面量零 | 否 | 16 | IN, A, SB | 42 / 43 / 48 |
| S14 | `FF` | [E07 p_hsm → w_hsm](kernel-ata-status-returns-paths.dot#L292) | 277 / 280 | 包装接收 HSM 值，保留该值 | 是 | 192 | IN, A, H, W | 42 / 43 / 49 / 44 |
| S14 | `FF` | [E08 p_dev → w_dev](kernel-ata-status-returns-paths.dot#L293) | 278 / 281 | 包装接收 DEV 值，保留该值 | 否 | 48 | IN, A, D, W | 42 / 43 / 50 / 44 |
| S14 | `FF` | [E09 p_zero → w_other](kernel-ata-status-returns-paths.dot#L294) | 279 / 282 | 包装接收零，取 OTHER | 否 | 16 | IN, A, W, O | 42 / 43 / 44 / 51 |
| S14 | `FF` | [E10 bz → ready_yes](kernel-ata-status-returns-paths.dot#L295) | 275 / 283 | BUSY 清零 | 否 | 128 | IN, R, SB | 42 / 45 / 48 |
| S14 | `FF` | [E11 bz → ff](kernel-ata-status-returns-paths.dot#L296) | 275 / 276 | BUSY 置位，进入整字节哨兵判定 | 是 | 128 | IN, R, SB | 42 / 45 / 48 |
| S14 | `FF` | [E12 ff → ready_nodev](kernel-ata-status-returns-paths.dot#L297) | 276 / 284 | 字节等于 FF | 是 | 1 | IN, R, ND | 42 / 45 / 52 |
| S14 | `FF` | [E13 ff → ready_wait](kernel-ata-status-returns-paths.dot#L298) | 276 / 285 | 字节不等于 FF | 否 | 127 | IN, R | 42 / 45 |

- S07（09）的三处结果节点依接口顺序为 `p_hsm`、`w_hsm`、`ready_yes`，三值 `2/2/1`，类型 `unsigned int / unsigned int / int`。 [原图节点](kernel-ata-status-returns-paths.dot#L272-L285) · [具名案原值](facts-and-boundaries.yaml#L433-L447)
- S14（FF）的三处结果节点依接口顺序为 `p_hsm`、`w_hsm`、`ready_nodev`，三值 `2/2/-19`，类型 `unsigned int / unsigned int / int`。 [原图节点](kernel-ata-status-returns-paths.dot#L272-L285) · [具名案原值](facts-and-boundaries.yaml#L433-L447)

## R197-01 本件两笔补正

两笔 197 原用途各保留其职责窗，阶段与发表人实例单列直接字段。 [原 author_scope](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L36) · [原六件职责](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456) · [历史阶段字段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19) · [原 author_boundary](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L37) · [原操作边界](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466) · [历史发表人、实例和配置](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16)

## R197-03 本件历史 P6 出处

197 原证据行的实测为 5/5/0。旧目标提供变量定义与等式。旧作者自报、198 从 197 六件复数、197 独审复核三项各为 5/5/0，署名保持各自归属。 [旧笔 measured_P6](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L77) · [旧协议 P6 规约](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) · [197 作者实测字段](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L214) · [197 具名独审实数](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L160-L163) · [原独审署名](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md#L240)

| 197 字节窗 | 实测字节 / TAB / LF | 197 证据标签及原引文 | 固定源码行 |
| --- | --- | --- | --- |
| Q1 | 61/2/1 | [ata_id_sct_data_tables 原证据](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L195-L199) | [固定 ata.h 原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L781) |
| Q2 | 61/2/1 | [ata_id_sct_features_ctrl 原证据](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L205-L209) | [固定 ata.h 原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L785) |
| Q3 | 61/2/1 | [ata_id_sct_error_recovery_ctrl 原证据](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L215-L219) | [固定 ata.h 原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L789) |
| Q4 | 61/2/1 | [ata_id_sct_long_sector_access 原证据](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L225-L229) | [固定 ata.h 原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L793) |
| Q5 | 61/2/1 | [ata_id_sct_supported 原证据](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L235-L239) | [固定 ata.h 原字节](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L797) |

本批四窗的冻结计数由索引记录。完整本地 P9 和项目运行仍为 `NOT_RUN`。
