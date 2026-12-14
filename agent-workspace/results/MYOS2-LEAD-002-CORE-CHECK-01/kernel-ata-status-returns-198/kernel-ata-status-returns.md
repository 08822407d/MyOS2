---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-ATA-STATUS-RETURNS-198"
record_type: "bounded_source_model"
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
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md", "mykernel/include/linux/drivers/libata.h", "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "mykernel/include/uapi/asm-generic/int-ll64.h", "mykernel/include/linux/drivers/ata.h", "mykernel/include/uapi/asm-generic/errno-base.h", "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md", "agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md"]
source_versions:
  C268: {"path": "agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md", "commit_short12": "dcf12cf07ceb", "bytes": 54483, "LF": 347, "git_blob_short12": "7f6dea2ee6ef", "sha256_short12": "91eb3c8b6e89", "identity_fields": [{"role": "合同设计及协调发表", "lines": [7, 16], "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L7-L16", "sha256_short12": "d25bf69303a8", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-DESIGN-198", "designer_task_id: 01a27499-595b-7190-b282-b4f669ccf7f4", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED", "publication_assignment: MYOS2-A-X15", "coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "coordinator_model_per_owner: gpt-6.3-astra / ultra"]}]}
  LIB: {"path": "mykernel/include/linux/drivers/libata.h", "commit_short12": "a039d9803ade", "bytes": 72567, "LF": 2043, "git_blob_short12": "5dc4e0c52afc", "sha256_short12": "6f97920a0ea2", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  U8: {"path": "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "bytes": 906, "LF": 41, "git_blob_short12": "101d49bbd30f", "sha256_short12": "e169e4f1c4f8", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  UU8: {"path": "mykernel/include/uapi/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "bytes": 874, "LF": 38, "git_blob_short12": "14802a5ae5f4", "sha256_short12": "99eec9bd74a3", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  ATA: {"path": "mykernel/include/linux/drivers/ata.h", "commit_short12": "a039d9803ade", "bytes": 35708, "LF": 1117, "git_blob_short12": "3914125da6b4", "sha256_short12": "5a395f378934", "identity_fields": [{"role": "源码版权标注", "lines": [4, 5], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L4-L5", "sha256_short12": "c00fe77461c1", "original_values": [" *  Copyright 2003-2004 Red Hat, Inc.  All rights reserved.", " *  Copyright 2003-2004 Jeff Garzik"]}]}
  ERR: {"path": "mykernel/include/uapi/asm-generic/errno-base.h", "commit_short12": "a039d9803ade", "bytes": 1665, "LF": 42, "git_blob_short12": "8705e60aee51", "sha256_short12": "14ba3fde1b5a", "identity_scope": "固定源码对象。所用声明以符号与行段识别。"}
  T197: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md", "commit_short12": "cc6afad68774", "bytes": 105101, "LF": 315, "git_blob_short12": "8fdef908c3b4", "sha256_short12": "0fb930314a75", "identity_fields": [{"role": "原作者、真实实例、可见配置、发表人", "lines": [8, 15], "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L8-L15", "sha256_short12": "dcc8a126c31e", "original_values": ["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-57\"", "author_task_id: \"01a27475-ee0e-7131-aebf-272b13f24441\"", "produced_by: \"gpt-6.2-sol\"", "client_model: \"gpt-6.2-sol\"", "client_reasoning_effort: \"max\"", "model_per_owner: \"gpt-6.2-sol / max\"", "backend_attestation: \"UNATTESTED\"", "publication_assignment: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\""]}]}
  C267: {"path": "agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md", "commit_short12": "5b549d906a7a", "bytes": 76805, "LF": 468, "git_blob_short12": "7ada34eeabcf", "sha256_short12": "8f1df68f1479", "identity_fields": [{"role": "历史合同设计及配置", "lines": [7, 13], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L7-L13", "sha256_short12": "9223f1ec6e6d", "original_values": ["authored_by: MYOS2-LEAD-002-CODEX-DESIGN-197", "designer_task_id: 01a27467-d280-7f42-915c-a6733f6b876f", "produced_by: gpt-6.2-astra", "client_model: gpt-6.2-astra", "client_reasoning_effort: max", "model_per_owner: gpt-6.2-astra / max", "backend_attestation: UNATTESTED"]}, {"role": "历史协调发表人、实例与配置", "lines": [14, 16], "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16", "sha256_short12": "0ce45c736d3a", "original_values": ["publication_assignment: MYOS2-A-X15", "coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d", "coordinator_model_per_owner: gpt-6.3-astra / ultra"]}]}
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
R197_01:
  qualified_id: CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01
  status: 已补正，待独审
  entries:
  - key: author_scope
    original:
      source: T197
      lines:
      - 37
      - 37
      purpose: 197 原用途和原字段
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L37
      sha256_short12: 3d5c2c3d6ed5
      data:
        source: C267
        lines:
        - 441
        - 456
        field: 六件分工、逐件署名和结果回读条款
        data:
          file: kernel-ata-sct-capabilities.md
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
          file: kernel-ata-sct-capabilities.md
          deliverables:
          - MANIFEST.md
          - kernel-ata-sct-capabilities.md
          - facts-and-boundaries.yaml
          - kernel-ata-sct-capabilities-paths.dot
          - deferred-findings.yaml
          - evidence.md
  - key: author_boundary
    original:
      source: T197
      lines:
      - 38
      - 38
      purpose: 197 原用途和原字段
      target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L38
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
        source: T197
        lines:
        - 38
        - 38
        purpose: 197 成品本件运行状态的实际字段
        target: https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L38
        sha256_short12: cdc0dfdf4135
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
frozen_fact_uses:
  covers: {"file": "facts-and-boundaries.yaml", "lines": [432, 432], "purpose": "两路覆盖、类型及值比较的冻结实数", "target": "facts-and-boundaries.yaml#L432", "sha256_short12": "c27ce81c9c44"}
  cases: {"file": "facts-and-boundaries.yaml", "lines": [433, 447], "purpose": "14 个具名输入及带类型的两路回填", "target": "facts-and-boundaries.yaml#L433-L447", "sha256_short12": "dccde526b014"}
  classes: {"file": "facts-and-boundaries.yaml", "lines": [448, 453], "purpose": "五类的各路计数和端点", "target": "facts-and-boundaries.yaml#L448-L453", "sha256_short12": "35eb2fb18685"}
  bits: {"file": "facts-and-boundaries.yaml", "lines": [454, 462], "purpose": "各位各接口的两路统计", "target": "facts-and-boundaries.yaml#L454-L462", "sha256_short12": "113c360350fe"}
  domain: {"file": "facts-and-boundaries.yaml", "lines": [463, 719], "purpose": "256 行两路原字及求值迹线", "target": "facts-and-boundaries.yaml#L463-L719", "sha256_short12": "03eee4b85584"}
graph_readback_from_actual_files:
  facts-and-boundaries.yaml: {"frozen_identity": {"bytes": 92877, "LF": 765, "git_blob_short12": "62940e87db39", "sha256_short12": "8fd074d5a52e"}, "summary": {"nodes": 14, "edges": 13, "distinct_sources": 8, "distinct_targets": 13, "roots": ["status"], "zero_outdegree_terminals": ["ready_nodev", "ready_wait", "ready_yes", "w_dev", "w_hsm", "w_other"], "case_count": 14, "membership_cell_count": 182, "edge_counts": {"E01": 256, "E02": 256, "E03": 192, "E04": 64, "E05": 48, "E06": 16, "E07": 192, "E08": 48, "E09": 16, "E10": 128, "E11": 128, "E12": 1, "E13": 127}}, "key_lines": {"IN": 40, "A": 42, "W": 43, "R": 44, "SB": 47, "H": 48, "D": 49, "O": 50, "ND": 51}, "case_key_lines": {"S01": 75, "S02": 76, "S03": 77, "S04": 78, "S05": 79, "S06": 80, "S07": 81, "S08": 82, "S09": 83, "S10": 84, "S11": 85, "S12": 86, "S13": 87, "S14": 88}, "node_lines": {"status": 738, "bq": 739, "ed": 740, "bz": 741, "ff": 742, "p_hsm": 743, "p_dev": 744, "p_zero": 745, "w_hsm": 746, "w_dev": 747, "w_other": 748, "ready_yes": 749, "ready_nodev": 750, "ready_wait": 751}, "edge_lines": {"E01": 753, "E02": 754, "E03": 755, "E04": 756, "E05": 757, "E06": 758, "E07": 759, "E08": 760, "E09": 761, "E10": 762, "E11": 763, "E12": 764, "E13": 765}, "case_register": {"file": "facts-and-boundaries.yaml", "lines": [75, 88], "purpose": "本图 14 个输入各自的合同原行及字节", "target": "facts-and-boundaries.yaml#L75-L88", "sha256_short12": "2749357ebb24"}, "keys": {"file": "facts-and-boundaries.yaml", "lines": [40, 51], "purpose": "本图 IN/A/W/R/SB/H/D/O/ND 原行", "target": "facts-and-boundaries.yaml#L40-L51", "sha256_short12": "67f616d55e9f"}, "nodes": {"file": "facts-and-boundaries.yaml", "lines": [738, 751], "purpose": "本图 14 个节点，含结果节点类型和值", "target": "facts-and-boundaries.yaml#L738-L751", "sha256_short12": "b5e61fd6ab08"}, "edges": {"file": "facts-and-boundaries.yaml", "lines": [753, 765], "purpose": "本图 13 条有向边，含有序键、成员、条件和全域数", "target": "facts-and-boundaries.yaml#L753-L765", "sha256_short12": "354322e38800"}}
  kernel-ata-status-returns-paths.dot: {"frozen_identity": {"bytes": 31476, "LF": 299, "git_blob_short12": "2d218d87440e", "sha256_short12": "b309c8a44d2e"}, "summary": {"nodes": 14, "edges": 13, "distinct_sources": 8, "distinct_targets": 13, "roots": ["status"], "zero_outdegree_terminals": ["ready_nodev", "ready_wait", "ready_yes", "w_dev", "w_hsm", "w_other"], "case_count": 14, "membership_cell_count": 182, "edge_counts": {"E01": 256, "E02": 256, "E03": 192, "E04": 64, "E05": 48, "E06": 16, "E07": 192, "E08": 48, "E09": 16, "E10": 128, "E11": 128, "E12": 1, "E13": 127}}, "key_lines": {"IN": 42, "A": 43, "W": 44, "R": 45, "SB": 48, "H": 49, "D": 50, "O": 51, "ND": 52}, "case_key_lines": {"S01": 75, "S02": 76, "S03": 77, "S04": 78, "S05": 79, "S06": 80, "S07": 81, "S08": 82, "S09": 83, "S10": 84, "S11": 85, "S12": 86, "S13": 87, "S14": 88}, "node_lines": {"status": 272, "bq": 273, "ed": 274, "bz": 275, "ff": 276, "p_hsm": 277, "p_dev": 278, "p_zero": 279, "w_hsm": 280, "w_dev": 281, "w_other": 282, "ready_yes": 283, "ready_nodev": 284, "ready_wait": 285}, "edge_lines": {"E01": 286, "E02": 287, "E03": 288, "E04": 289, "E05": 290, "E06": 291, "E07": 292, "E08": 293, "E09": 294, "E10": 295, "E11": 296, "E12": 297, "E13": 298}, "case_register": {"file": "kernel-ata-status-returns-paths.dot", "lines": [75, 88], "purpose": "本图 14 个输入各自的合同原行及字节", "target": "kernel-ata-status-returns-paths.dot#L75-L88", "sha256_short12": "2749357ebb24"}, "keys": {"file": "kernel-ata-status-returns-paths.dot", "lines": [42, 52], "purpose": "本图 IN/A/W/R/SB/H/D/O/ND 原行", "target": "kernel-ata-status-returns-paths.dot#L42-L52", "sha256_short12": "9ccacddfd731"}, "nodes": {"file": "kernel-ata-status-returns-paths.dot", "lines": [272, 285], "purpose": "本图 14 个节点，含结果节点类型和值", "target": "kernel-ata-status-returns-paths.dot#L272-L285", "sha256_short12": "49f7f6e5cfb2"}, "edges": {"file": "kernel-ata-status-returns-paths.dot", "lines": [286, 298], "purpose": "本图 13 条有向边，含有序键、成员、条件和全域数", "target": "kernel-ata-status-returns-paths.dot#L286-L298", "sha256_short12": "b77a41e6696d"}}
case_routes_from_each_graph:
  facts-and-boundaries.yaml: [{"case_id": "S07", "status": "09", "result_nodes": ["p_hsm", "w_hsm", "ready_yes"], "returns_by_case": [{"c_type": "unsigned int", "value": 2}, {"c_type": "unsigned int", "value": 2}, {"c_type": "int", "value": 1}], "selected_edges": ["E01", "E02", "E03", "E07", "E10"], "graph_row_envelope": [753, 765]}, {"case_id": "S14", "status": "FF", "result_nodes": ["p_hsm", "w_hsm", "ready_nodev"], "returns_by_case": [{"c_type": "unsigned int", "value": 2}, {"c_type": "unsigned int", "value": 2}, {"c_type": "int", "value": -19}], "selected_edges": ["E01", "E02", "E03", "E07", "E11", "E12"], "graph_row_envelope": [753, 765]}]
  kernel-ata-status-returns-paths.dot: [{"case_id": "S07", "status": "09", "result_nodes": ["p_hsm", "w_hsm", "ready_yes"], "returns_by_case": [{"c_type": "unsigned int", "value": 2}, {"c_type": "unsigned int", "value": 2}, {"c_type": "int", "value": 1}], "selected_edges": ["E01", "E02", "E03", "E07", "E10"], "graph_row_envelope": [286, 298]}, {"case_id": "S14", "status": "FF", "result_nodes": ["p_hsm", "w_hsm", "ready_nodev"], "returns_by_case": [{"c_type": "unsigned int", "value": 2}, {"c_type": "unsigned int", "value": 2}, {"c_type": "int", "value": -19}], "selected_edges": ["E01", "E02", "E03", "E07", "E11", "E12"], "graph_row_envelope": [286, 298]}]
body_link_ledger:
- {"occurrence": 1, "physical_line": 349, "label": "定型与全域实数", "target": "facts-and-boundaries.yaml#L432"}
- {"occurrence": 2, "physical_line": 353, "label": "题域和案例", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283"}
- {"occurrence": 3, "physical_line": 353, "label": "u8 的引入和别名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L15"}
- {"occurrence": 4, "physical_line": 353, "label": "unsigned char 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L21"}
- {"occurrence": 5, "physical_line": 353, "label": "主签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796"}
- {"occurrence": 6, "physical_line": 353, "label": "兜底签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804"}
- {"occurrence": 7, "physical_line": 353, "label": "就绪签名", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816"}
- {"occurrence": 8, "physical_line": 357, "label": "BUSY 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166"}
- {"occurrence": 9, "physical_line": 357, "label": "DRQ 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L170"}
- {"occurrence": 10, "physical_line": 357, "label": "组合与测试", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1797"}
- {"occurrence": 11, "physical_line": 358, "label": "ERR 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L173"}
- {"occurrence": 12, "physical_line": 358, "label": "DF 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L168"}
- {"occurrence": 13, "physical_line": 358, "label": "组合与测试", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1799"}
- {"occurrence": 14, "physical_line": 359, "label": "主掩码完整定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802"}
- {"occurrence": 15, "physical_line": 359, "label": "HSM 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439"}
- {"occurrence": 16, "physical_line": 359, "label": "DEV 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438"}
- {"occurrence": 17, "physical_line": 359, "label": "零的使用", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1801"}
- {"occurrence": 18, "physical_line": 360, "label": "中间量声明和调用", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1806"}
- {"occurrence": 19, "physical_line": 360, "label": "零比较", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1807"}
- {"occurrence": 20, "physical_line": 360, "label": "替换表达式", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1808"}
- {"occurrence": 21, "physical_line": 360, "label": "OTHER 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446"}
- {"occurrence": 22, "physical_line": 360, "label": "保留表达式", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1809"}
- {"occurrence": 23, "physical_line": 361, "label": "BUSY 测试", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1817"}
- {"occurrence": 24, "physical_line": 361, "label": "1 的使用", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1818"}
- {"occurrence": 25, "physical_line": 361, "label": "哨兵使用", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1821"}
- {"occurrence": 26, "physical_line": 361, "label": "负号", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1822"}
- {"occurrence": 27, "physical_line": 361, "label": "ENODEV 定义", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25"}
- {"occurrence": 28, "physical_line": 361, "label": "末项 0", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1824"}
- {"occurrence": 29, "physical_line": 363, "label": "具名案和原值", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 30, "physical_line": 363, "label": "OTHER 赋值", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446"}
- {"occurrence": 31, "physical_line": 363, "label": "兜底消费", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810"}
- {"occurrence": 32, "physical_line": 363, "label": "设备解释的原注释", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1820"}
- {"occurrence": 33, "physical_line": 367, "label": "14 案源表、类型和迹线", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 34, "physical_line": 367, "label": "全域 256 行明细", "target": "facts-and-boundaries.yaml#L463-L719"}
- {"occurrence": 35, "physical_line": 371, "label": "S01", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275"}
- {"occurrence": 36, "physical_line": 372, "label": "S02", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276"}
- {"occurrence": 37, "physical_line": 373, "label": "S03", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277"}
- {"occurrence": 38, "physical_line": 374, "label": "S04", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L278"}
- {"occurrence": 39, "physical_line": 375, "label": "S05", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L279"}
- {"occurrence": 40, "physical_line": 376, "label": "S06", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280"}
- {"occurrence": 41, "physical_line": 377, "label": "S07", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281"}
- {"occurrence": 42, "physical_line": 378, "label": "S08", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275"}
- {"occurrence": 43, "physical_line": 379, "label": "S09", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276"}
- {"occurrence": 44, "physical_line": 380, "label": "S10", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277"}
- {"occurrence": 45, "physical_line": 381, "label": "S11", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L278"}
- {"occurrence": 46, "physical_line": 382, "label": "S12", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L279"}
- {"occurrence": 47, "physical_line": 383, "label": "S13", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280"}
- {"occurrence": 48, "physical_line": 384, "label": "S14", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281"}
- {"occurrence": 49, "physical_line": 386, "label": "S01 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275"}
- {"occurrence": 50, "physical_line": 386, "label": "S02 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276"}
- {"occurrence": 51, "physical_line": 386, "label": "同案计算", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 52, "physical_line": 387, "label": "S03 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277"}
- {"occurrence": 53, "physical_line": 387, "label": "S07 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281"}
- {"occurrence": 54, "physical_line": 387, "label": "同案计算", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 55, "physical_line": 388, "label": "S06 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280"}
- {"occurrence": 56, "physical_line": 388, "label": "S10 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277"}
- {"occurrence": 57, "physical_line": 388, "label": "同案计算", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 58, "physical_line": 389, "label": "S08 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275"}
- {"occurrence": 59, "physical_line": 389, "label": "S09 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276"}
- {"occurrence": 60, "physical_line": 389, "label": "同案计算", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 61, "physical_line": 390, "label": "S12 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L279"}
- {"occurrence": 62, "physical_line": 390, "label": "S14 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281"}
- {"occurrence": 63, "physical_line": 390, "label": "同案计算", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 64, "physical_line": 391, "label": "S13 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280"}
- {"occurrence": 65, "physical_line": 391, "label": "S14 题值", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281"}
- {"occurrence": 66, "physical_line": 391, "label": "同案计算", "target": "facts-and-boundaries.yaml#L433-L447"}
- {"occurrence": 67, "physical_line": 395, "label": "比较实数", "target": "facts-and-boundaries.yaml#L432"}
- {"occurrence": 68, "physical_line": 395, "label": "联合分类细表", "target": "facts-and-boundaries.yaml#L448-L453"}
- {"occurrence": 69, "physical_line": 395, "label": "两路逐字明细", "target": "facts-and-boundaries.yaml#L463-L719"}
- {"occurrence": 70, "physical_line": 407, "label": "配对口径", "target": "https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L285"}
- {"occurrence": 71, "physical_line": 407, "label": "两路统计、见证及 FF 端点", "target": "facts-and-boundaries.yaml#L454-L462"}
- {"occurrence": 72, "physical_line": 436, "label": "同位 FF 两路端点", "target": "facts-and-boundaries.yaml#L454-L462"}
- {"occurrence": 73, "physical_line": 436, "label": "就绪分支与匹配顺序", "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825"}
- {"occurrence": 74, "physical_line": 451, "label": "键表", "target": "facts-and-boundaries.yaml#L40-L51"}
- {"occurrence": 75, "physical_line": 451, "label": "节点", "target": "facts-and-boundaries.yaml#L738-L751"}
- {"occurrence": 76, "physical_line": 451, "label": "边", "target": "facts-and-boundaries.yaml#L753-L765"}
- {"occurrence": 77, "physical_line": 452, "label": "本图有向边及具名成员", "target": "facts-and-boundaries.yaml#L753-L765"}
- {"occurrence": 78, "physical_line": 453, "label": "本图有向边及具名成员", "target": "facts-and-boundaries.yaml#L753-L765"}
- {"occurrence": 79, "physical_line": 454, "label": "键表", "target": "kernel-ata-status-returns-paths.dot#L42-L52"}
- {"occurrence": 80, "physical_line": 454, "label": "节点", "target": "kernel-ata-status-returns-paths.dot#L272-L285"}
- {"occurrence": 81, "physical_line": 454, "label": "边", "target": "kernel-ata-status-returns-paths.dot#L286-L298"}
- {"occurrence": 82, "physical_line": 455, "label": "本图有向边及具名成员", "target": "kernel-ata-status-returns-paths.dot#L286-L298"}
- {"occurrence": 83, "physical_line": 456, "label": "本图有向边及具名成员", "target": "kernel-ata-status-returns-paths.dot#L286-L298"}
- {"occurrence": 84, "physical_line": 460, "label": "原 author_scope", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L37"}
- {"occurrence": 85, "physical_line": 460, "label": "原六件职责", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456"}
- {"occurrence": 86, "physical_line": 460, "label": "历史阶段字段", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19"}
- {"occurrence": 87, "physical_line": 460, "label": "原 author_boundary", "target": "https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L38"}
- {"occurrence": 88, "physical_line": 460, "label": "原操作边界", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466"}
- {"occurrence": 89, "physical_line": 460, "label": "历史发表人、实例和配置", "target": "https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16"}
---

# 同一 ATA 状态字节的错误掩码与就绪返回

256 个状态字节给出五类联合返回。两个错误接口各受 bit 0、3、5、7 影响。就绪接口在 bit 7 的全部 128 个配对上改变，在其他每个位只因末端为 FF 改变一次。输出按 `unsigned int / unsigned int / int` 排列。 [定型与全域实数](facts-and-boundaries.yaml#L432)

## 普通值、固定定义与分支

同一不可变 `u8 status` 取 00 至 FF，分别进入主掩码和就绪判定。两个掩码返回 `unsigned int`，就绪返回 `int`。 [题域和案例](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L267-L283) · [u8 的引入和别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L15) · [unsigned char 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L21) · [主签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796) · [兜底签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804) · [就绪签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816)

| 表达式或分支 | 源码赋值或返回 | 直接出处 |
| --- | --- | --- |
| BUSY / DRQ | 位 7 / 位 3，掩码 0x80 / 0x08，组合 0x88 | [BUSY 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L166) · [DRQ 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L170) · [组合与测试](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1797) |
| ERR / DF | 位 0 / 位 5，掩码 0x01 / 0x20，组合 0x21 | [ERR 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L173) · [DF 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L168) · [组合与测试](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1799) |
| 主掩码 | BUSY 或 DRQ 先命中，取 HSM=2；其余再查 ERR 或 DF，命中取 DEV=1；末项返回字面量 0。 | [主掩码完整定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1802) · [HSM 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L439) · [DEV 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L438) · [零的使用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1801) |
| 兜底掩码 | 接收主掩码的 unsigned int；零比较命中则取 OTHER=256，其余保留 mask。 | [中间量声明和调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1806) · [零比较](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1807) · [替换表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1808) · [OTHER 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446) · [保留表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1809) |
| 就绪检查 | BUSY 清零返回 1；BUSY 置位时比较整字节 FF，相等取 −ENODEV=−19，其余返回 0。 | [BUSY 测试](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1817) · [1 的使用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1818) · [哨兵使用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1821) · [负号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1822) · [ENODEV 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L25) · [末项 0](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1824) |

S01（00）和 S02（40）的主掩码均为零，兜底返回 `0x100`，表示 256 需要至少九个二进制数值位。就绪返回的 1 来自 BUSY 清零。源码注释将 FF 解释为设备缺席或未就绪。具体设备状态和调用的关联记录列作待证。 [具名案和原值](facts-and-boundaries.yaml#L433-L447) · [OTHER 赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L446) · [兜底消费](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1804-L1810) · [设备解释的原注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1820)

## 双路具名案

A 顺读三个定义，记录实际命中的分支和中间量。B 穷举八位向量后按五个互斥条件直接定出三值。下表两列分别回填；C 类型按表前固定列序。逐案中间量记录保存在事实件。 [14 案源表、类型和迹线](facts-and-boundaries.yaml#L433-L447) · [全域 256 行明细](facts-and-boundaries.yaml#L463-L719)

| 案 | status | A 三值 | B 三值 | A 首个命中节点 | B 分区 |
| --- | --- | --- | --- | --- | --- |
| [S01](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275) | `00` | `0/256/1` | `0/256/1` | p_zero → w_other → ready_yes | B_ZERO |
| [S02](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276) | `40` | `0/256/1` | `0/256/1` | p_zero → w_other → ready_yes | B_ZERO |
| [S03](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277) | `01` | `1/1/1` | `1/1/1` | p_dev → w_dev → ready_yes | B_DEV |
| [S04](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L278) | `20` | `1/1/1` | `1/1/1` | p_dev → w_dev → ready_yes | B_DEV |
| [S05](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L279) | `21` | `1/1/1` | `1/1/1` | p_dev → w_dev → ready_yes | B_DEV |
| [S06](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280) | `08` | `2/2/1` | `2/2/1` | p_hsm → w_hsm → ready_yes | B_DRQ |
| [S07](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281) | `09` | `2/2/1` | `2/2/1` | p_hsm → w_hsm → ready_yes | B_DRQ |
| [S08](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275) | `80` | `2/2/0` | `2/2/0` | p_hsm → w_hsm → ready_wait | B_BUSY |
| [S09](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276) | `81` | `2/2/0` | `2/2/0` | p_hsm → w_hsm → ready_wait | B_BUSY |
| [S10](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277) | `88` | `2/2/0` | `2/2/0` | p_hsm → w_hsm → ready_wait | B_BUSY |
| [S11](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L278) | `A8` | `2/2/0` | `2/2/0` | p_hsm → w_hsm → ready_wait | B_BUSY |
| [S12](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L279) | `7F` | `2/2/1` | `2/2/1` | p_hsm → w_hsm → ready_yes | B_DRQ |
| [S13](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280) | `FE` | `2/2/0` | `2/2/0` | p_hsm → w_hsm → ready_wait | B_BUSY |
| [S14](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281) | `FF` | `2/2/-19` | `2/2/-19` | p_hsm → w_hsm → ready_nodev | B_FF |

- `00/40`　S01/S02只差 bit 6；两条错误分支均未命中，兜底用 OTHER，BUSY 清零返回 1。 [S01 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275) · [S02 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276) · [同案计算](facts-and-boundaries.yaml#L433-L447)
- `01/09`　S03 仅 ERR，主掩码和兜底均为 DEV。S07 增加 DRQ，先命中 HSM；两者就绪仍为 1。 [S03 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277) · [S07 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281) · [同案计算](facts-and-boundaries.yaml#L433-L447)
- `08/88`　S06 由 DRQ 取 HSM 且返回就绪 1。S10 增加 BUSY，两个错误掩码保留 HSM，就绪转为 0。 [S06 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280) · [S10 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L277) · [同案计算](facts-and-boundaries.yaml#L433-L447)
- `80/81`　两例 BUSY 都置位。S09 新增 ERR，主掩码已在第一判断命中，ERR/DF 判断两案都空；就绪均为 0。 [S08 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L275) · [S09 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L276) · [同案计算](facts-and-boundaries.yaml#L433-L447)
- `7F/FF`　S12 有 DRQ，BUSY 为零而直接返回 1。S14 置 BUSY 后到整字节哨兵并返回 −19；两个掩码均保留 HSM。 [S12 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L279) · [S14 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281) · [同案计算](facts-and-boundaries.yaml#L433-L447)
- `FE/FF`　同有 BUSY，最后置 ERR 仍保留 HSM。只有 FF 的整字节比较命中，返回从 0 变到 −19。 [S13 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L280) · [S14 题值](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L281) · [同案计算](facts-and-boundaries.yaml#L433-L447)

## 联合分类和全域比较

两路各取 256 个唯一原字，重复和遗漏各为 0。在同字节的同一接口下共比 768 个带类型输出，值、类型的差异各为 0。各类端点均代回两路。 [比较实数](facts-and-boundaries.yaml#L432) · [联合分类细表](facts-and-boundaries.yaml#L448-L453) · [两路逐字明细](facts-and-boundaries.yaml#L463-L719)

| 类别 | 三值 | A 数量 | A 原字最小–最大 | B 数量 | B 原字最小–最大 |
| --- | --- | --- | --- | --- | --- |
| C01 | `0/256/1` | 16 | 00–56 | 16 | 00–56 |
| C02 | `1/1/1` | 48 | 01–77 | 48 | 01–77 |
| C03 | `2/2/1` | 64 | 08–7F | 64 | 08–7F |
| C04 | `2/2/0` | 127 | 80–FE | 127 | 80–FE |
| C05 | `2/2/-19` | 1 | FF–FF | 1 | FF–FF |

## 逐位配对

对 j=0…7 分别遍历 j 位为零的 x，再把这一位设为一。每路每位 128 对，各路合计 1,024 对。最小见证按该位原端 x 从小到大取首次改变，空表示该接口这位没有变化。 [配对口径](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L285) · [两路统计、见证及 FF 端点](facts-and-boundaries.yaml#L454-L462)

| j | 接口 | A 变化 / 不变 | B 变化 / 不变 | A 最小变化见证 | B 最小变化见证 |
| --- | --- | --- | --- | --- | --- |
| 0 | `ac_err_mask` | 16/112 | 16/112 | `00` → `01`，`0` → `1` | `00` → `01`，`0` → `1` |
| 0 | `__ac_err_mask` | 16/112 | 16/112 | `00` → `01`，`256` → `1` | `00` → `01`，`256` → `1` |
| 0 | `ata_check_ready` | 1/127 | 1/127 | `FE` → `FF`，`0` → `-19` | `FE` → `FF`，`0` → `-19` |
| 1 | `ac_err_mask` | 0/128 | 0/128 | 空 | 空 |
| 1 | `__ac_err_mask` | 0/128 | 0/128 | 空 | 空 |
| 1 | `ata_check_ready` | 1/127 | 1/127 | `FD` → `FF`，`0` → `-19` | `FD` → `FF`，`0` → `-19` |
| 2 | `ac_err_mask` | 0/128 | 0/128 | 空 | 空 |
| 2 | `__ac_err_mask` | 0/128 | 0/128 | 空 | 空 |
| 2 | `ata_check_ready` | 1/127 | 1/127 | `FB` → `FF`，`0` → `-19` | `FB` → `FF`，`0` → `-19` |
| 3 | `ac_err_mask` | 64/64 | 64/64 | `00` → `08`，`0` → `2` | `00` → `08`，`0` → `2` |
| 3 | `__ac_err_mask` | 64/64 | 64/64 | `00` → `08`，`256` → `2` | `00` → `08`，`256` → `2` |
| 3 | `ata_check_ready` | 1/127 | 1/127 | `F7` → `FF`，`0` → `-19` | `F7` → `FF`，`0` → `-19` |
| 4 | `ac_err_mask` | 0/128 | 0/128 | 空 | 空 |
| 4 | `__ac_err_mask` | 0/128 | 0/128 | 空 | 空 |
| 4 | `ata_check_ready` | 1/127 | 1/127 | `EF` → `FF`，`0` → `-19` | `EF` → `FF`，`0` → `-19` |
| 5 | `ac_err_mask` | 16/112 | 16/112 | `00` → `20`，`0` → `1` | `00` → `20`，`0` → `1` |
| 5 | `__ac_err_mask` | 16/112 | 16/112 | `00` → `20`，`256` → `1` | `00` → `20`，`256` → `1` |
| 5 | `ata_check_ready` | 1/127 | 1/127 | `DF` → `FF`，`0` → `-19` | `DF` → `FF`，`0` → `-19` |
| 6 | `ac_err_mask` | 0/128 | 0/128 | 空 | 空 |
| 6 | `__ac_err_mask` | 0/128 | 0/128 | 空 | 空 |
| 6 | `ata_check_ready` | 1/127 | 1/127 | `BF` → `FF`，`0` → `-19` | `BF` → `FF`，`0` → `-19` |
| 7 | `ac_err_mask` | 64/64 | 64/64 | `00` → `80`，`0` → `2` | `00` → `80`，`0` → `2` |
| 7 | `__ac_err_mask` | 64/64 | 64/64 | `00` → `80`，`256` → `2` | `00` → `80`，`256` → `2` |
| 7 | `ata_check_ready` | 128/0 | 128/0 | `00` → `80`，`1` → `0` | `00` → `80`，`1` → `0` |

每位仅有一对以 FF 为置一端。两个错误接口在这八对的两端都返回 2。就绪接口的 FF 端均为 −19。j=0 至 6 的原端均返回 0；j=7 的原端 7F 返回 1。其中 j=7 另外 127 对均由 1 变为 0。 [同位 FF 两路端点](facts-and-boundaries.yaml#L454-L462) · [就绪分支与匹配顺序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825)

| j | FF 的单比特配对 | A 原端 → FF 的三值 | B 原端 → FF 的三值 |
| --- | --- | --- | --- |
| 0 | `FE` → `FF` | `2/2/0` → `2/2/-19` | `2/2/0` → `2/2/-19` |
| 1 | `FD` → `FF` | `2/2/0` → `2/2/-19` | `2/2/0` → `2/2/-19` |
| 2 | `FB` → `FF` | `2/2/0` → `2/2/-19` | `2/2/0` → `2/2/-19` |
| 3 | `F7` → `FF` | `2/2/0` → `2/2/-19` | `2/2/0` → `2/2/-19` |
| 4 | `EF` → `FF` | `2/2/0` → `2/2/-19` | `2/2/0` → `2/2/-19` |
| 5 | `DF` → `FF` | `2/2/0` → `2/2/-19` | `2/2/0` → `2/2/-19` |
| 6 | `BF` → `FF` | `2/2/0` → `2/2/-19` | `2/2/0` → `2/2/-19` |
| 7 | `7F` → `FF` | `2/2/1` → `2/2/-19` | `2/2/1` → `2/2/-19` |

## 冻结双图

- `facts-and-boundaries.yaml` 有 14 个节点、13 条边、8 个不同 source、13 个不同 target、1 个起点和 6 个零出度终点。 [键表](facts-and-boundaries.yaml#L40-L51) · [节点](facts-and-boundaries.yaml#L738-L751) · [边](facts-and-boundaries.yaml#L753-L765)
  - S07（09）经过 E01、E02、E03、E07、E10，三个结果 `2/2/1`。 [本图有向边及具名成员](facts-and-boundaries.yaml#L753-L765)
  - S14（FF）经过 E01、E02、E03、E07、E11、E12，三个结果 `2/2/-19`。 [本图有向边及具名成员](facts-and-boundaries.yaml#L753-L765)
- `kernel-ata-status-returns-paths.dot` 有 14 个节点、13 条边、8 个不同 source、13 个不同 target、1 个起点和 6 个零出度终点。 [键表](kernel-ata-status-returns-paths.dot#L42-L52) · [节点](kernel-ata-status-returns-paths.dot#L272-L285) · [边](kernel-ata-status-returns-paths.dot#L286-L298)
  - S07（09）经过 E01、E02、E03、E07、E10，三个结果 `2/2/1`。 [本图有向边及具名成员](kernel-ata-status-returns-paths.dot#L286-L298)
  - S14（FF）经过 E01、E02、E03、E07、E11、E12，三个结果 `2/2/-19`。 [本图有向边及具名成员](kernel-ata-status-returns-paths.dot#L286-L298)

## R197-01 本件两笔补正

两笔 197 原用途各保留其职责窗，阶段与发表人实例单列直接字段。 [原 author_scope](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L37) · [原六件职责](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L441-L456) · [历史阶段字段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L19) · [原 author_boundary](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L38) · [原操作边界](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L464-L466) · [历史发表人、实例和配置](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L16)

