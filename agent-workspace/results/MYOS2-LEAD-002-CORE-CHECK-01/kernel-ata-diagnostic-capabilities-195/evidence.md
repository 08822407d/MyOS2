---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195
record_type: byte_evidence_and_correction
evidence_class: 固定文本、原始字节、普通值与具名历史裁定
authored_by: MYOS2-LEAD-002-CODEX-EXEC-55
author_task_id: 01a26fe9-6bf9-7d92-a158-51e536c09183
produced_by: gpt-6.2-sol
client_model: gpt-6.2-sol
client_reasoning_effort: max
model_per_owner: gpt-6.2-sol / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
author_delivery_state: FROZEN_AWAITING_X15_PUBLICATION
mainline_acceptance: PENDING
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 作者补正，待具名独审判闭。
- CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 作者补正，待具名独审判闭。
- MyOS2:195:U195-01 同一设备与时点的原始 IDENTIFY 字、对应固定源码的装入对象、该次相关函数消费和返回的可追溯既有记录。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/ata.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/types.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot
input_versions:
  I: {"path": "agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "bc9b83706018", "sha256_short12": "476e68889262", "bytes": 71707, "source_identity_lines": [7, 16], "scope": "current_release"}
  WORK_ORDER: {"path": "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "ddc6117ded77", "sha256_short12": "199d80aca4e3", "bytes": 90690, "source_identity_lines": [6, 11], "scope": "fixed_governance_or_history"}
  PROTOCOL: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "bytes": 10239, "source_identity_lines": [5, 10], "scope": "fixed_governance_or_history"}
  C: {"path": "mykernel/drivers/ata/libata-core.c", "commit_short12": "a039d9803ade", "git_blob_short12": "7a887ba536b6", "sha256_short12": "024bf7b1c0ed", "bytes": 14040, "source_identity_lines": [1, 6], "scope": "fixed_kernel_source"}
  A: {"path": "mykernel/include/linux/drivers/ata.h", "commit_short12": "a039d9803ade", "git_blob_short12": "3914125da6b4", "sha256_short12": "5a395f378934", "bytes": 35708, "source_identity_lines": [1, 5], "scope": "fixed_kernel_source"}
  E194: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md", "commit_short12": "1c334a46913b", "git_blob_short12": "3f66351ffd66", "sha256_short12": "53cf7c5e9eca", "bytes": 59001, "source_identity_lines": [9, 16], "scope": "fixed_governance_or_history"}
  R: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "6a34321756c6", "sha256_short12": "1b847d51aea8", "bytes": 34389, "source_identity_lines": [93, 100], "scope": "current_release"}
  TU16: {"path": "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "git_blob_short12": "101d49bbd30f", "sha256_short12": "e169e4f1c4f8", "bytes": 906, "source_identity_lines": [1, 9], "scope": "fixed_kernel_source"}
  TUU16: {"path": "mykernel/include/uapi/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "git_blob_short12": "14802a5ae5f4", "sha256_short12": "99eec9bd74a3", "bytes": 874, "source_identity_lines": [1, 9], "scope": "fixed_kernel_source"}
  TBOOL: {"path": "mykernel/include/linux/kernel/types.h", "commit_short12": "a039d9803ade", "git_blob_short12": "ef531baa8317", "sha256_short12": "455ddf978d1c", "bytes": 6524, "source_identity_lines": [1, 3], "scope": "fixed_kernel_source"}
  F195: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml", "commit_short12": null, "scope": "same_batch_frozen_x15_commit_pending", "git_blob_short12": "583067c8c3ad", "sha256_short12": "abf232b8590e", "bytes": 29725, "source_identity_lines": [6, 13]}
  G195: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot", "commit_short12": null, "scope": "same_batch_frozen_x15_commit_pending", "git_blob_short12": "ed4afe9e22ac", "sha256_short12": "bf4d80bfc3a6", "bytes": 11806, "source_identity_lines": [7, 14]}
source_uses:
  contract_scope: {"source": "I", "lines": [1241, 1254], "field": "六件、出处和回读职责", "data": "逐件来源、交付内容、两图先冻结和具体数据回读要求。", "excerpt_sha256_short12": "5a28f1ed53ee", "anchors": ["每件头部登记", "冻结时先定事实件"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1241-L1254"}
  role_scope: {"source": "WORK_ORDER", "lines": [600, 610], "field": "§31", "data": "当前角色分工、本人接收、阶段及窗口停点。", "excerpt_sha256_short12": "409b893b1bac", "anchors": ["第31条", "UNATTESTED"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610"}
  P1: {"source": "PROTOCOL", "lines": [15, 20], "field": "P1", "data": "公开对象引文使用短码，全文禁止长十六进制串。", "excerpt_sha256_short12": "389a58e31218", "anchors": ["P1", "前 12 位"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L20"}
  capacity_core: {"source": "C", "lines": [66, 73], "field": "ata_id_n_sectors", "data": "LBA 守卫、内层 LBA48、两种取字宏与枚举名的选择。", "excerpt_sha256_short12": "c4cb7062bba4", "anchors": ["ata_id_has_lba(id)", "ata_id_has_lba48(id)", "ata_id_u64(id, ATA_ID_LBA_CAPACITY_2)", "ata_id_u32(id, ATA_ID_LBA_CAPACITY)"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["原 URL 给出的 LBA 守卫及宏和枚举选择", "LBA48 选用的两种宏与枚举名"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73"}
  capacity_60: {"source": "A", "lines": [59, 59], "field": "ATA_ID_LBA_CAPACITY", "data": "两字起点枚举值 60。", "excerpt_sha256_short12": "9759c23d234e", "anchors": ["ATA_ID_LBA_CAPACITY", "= 60,"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["两字起点 60"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59"}
  capacity_100: {"source": "A", "lines": [82, 82], "field": "ATA_ID_LBA_CAPACITY_2", "data": "四字起点枚举值 100。", "excerpt_sha256_short12": "62cbae0b190d", "anchors": ["ATA_ID_LBA_CAPACITY_2", "= 100,"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["四字起点 100"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82"}
  capacity_u32: {"source": "A", "lines": [575, 578], "field": "ata_id_u32", "data": "n 与 n+1 的两字贡献，位移 0 和 16。", "excerpt_sha256_short12": "9cce2c2952f6", "anchors": ["#define ata_id_u32", "(n) + 1] << 16", "(id)[(n)]"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["两字偏移及位移"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578"}
  capacity_u64: {"source": "A", "lines": [579, 584], "field": "ata_id_u64", "data": "n+0、n+1、n+2、n+3 的四字贡献和 0、16、32、48 位移。", "excerpt_sha256_short12": "928eb5417a09", "anchors": ["#define ata_id_u64", "(n) + 3] << 48", "(n) + 2] << 32", "(n) + 1] << 16", "(n) + 0]"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["四字偏移及位移"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L579-L584"}
  old_symbol_use: {"source": "E194", "lines": [73, 78], "field": "input_versions.C.uses 符号层", "data": "此前单列的符号用途和 core URL。", "excerpt_sha256_short12": "1dd001718cac", "anchors": ["ata_id_n_sectors", "取容量的条件／枚举／宏", "#L66-L73"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["旧符号层用途"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L73-L78"}
  old_numeric_use: {"source": "E194", "lines": [90, 94], "field": "input_versions.C.uses 数字层", "data": "194 活动数字用途的原话、物理行和原 URL。", "excerpt_sha256_short12": "fa7bab9ddc84", "anchors": ["LBA 下按 LBA48 条件选 W100–W103 或 W60–W61 容量路径", "#L66-L73"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["历史原数字用途及链接"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L90-L94"}
  old_body_193_reg: {"source": "E194", "lines": [1196, 1196], "field": "E193-reg", "data": "R193-01 当时的证据正文登记，含枚举和宏出处。", "excerpt_sha256_short12": "e07c5d00cad7", "anchors": ["E193-reg", "#L59", "#L82", "#L575-L578", "#L579-L584"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["旧正文 E193-reg"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L1196"}
  old_body_193_f06: {"source": "E194", "lines": [1198, 1198], "field": "E193-f06", "data": "R193-01 当时的 F06 正文登记，含完整出处。", "excerpt_sha256_short12": "561f7bd00f6d", "anchors": ["E193-f06", "#L59", "#L82", "#L575-L578", "#L579-L584"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["旧正文 E193-f06"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L1198"}
  R194_01_verdict: {"source": "R", "lines": [255, 257], "field": "CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01", "data": "具名裁定原件的 R194-01 退回和判闭条件。", "excerpt_sha256_short12": "35b3f5b918a0", "anchors": ["R194-01 OPEN", "判闭时保留上述 194 原行"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["具名原退回与判闭"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md#L255-L257"}
  R194_01_contract: {"source": "I", "lines": [1158, 1164], "field": "CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01", "data": "265 的活动头补正及分别判闭条款。", "excerpt_sha256_short12": "aa6b02220c9b", "anchors": ["R194-01", "0、16、32、48", "独审单签 R194-01"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01"], "body_link_labels": ["265 活动头条款"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1158-L1164"}
  INPUT: {"source": "I", "lines": [1184, 1193], "field": "D01–D10 题值", "data": "十案的原顺序和 W86、W119、W120 三列。", "excerpt_sha256_short12": "16fd05119a72", "anchors": ["| D01 |", "| D10 |"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1184-L1193"}
  N86: {"source": "A", "lines": [77, 77], "field": "ATA_ID_CFS_ENABLE_2", "data": "ATA_ID_CFS_ENABLE_2 的枚举值为 86。", "excerpt_sha256_short12": "ef42e907216e", "anchors": ["ATA_ID_CFS_ENABLE_2", "= 86,"], "body_link_labels": ["W86 枚举"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77"}
  N119: {"source": "A", "lines": [86, 86], "field": "ATA_ID_COMMAND_SET_3", "data": "ATA_ID_COMMAND_SET_3 的枚举值为 119。", "excerpt_sha256_short12": "d1cc3e20eeef", "anchors": ["ATA_ID_COMMAND_SET_3", "= 119,"], "body_link_labels": ["W119 枚举"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86"}
  N120: {"source": "A", "lines": [87, 87], "field": "ATA_ID_COMMAND_SET_4", "data": "ATA_ID_COMMAND_SET_4 的枚举值为 120。", "excerpt_sha256_short12": "71d322a4f148", "anchors": ["ATA_ID_COMMAND_SET_4", "= 120,"], "body_link_labels": ["W120 枚举", "W120 直接字号"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87"}
  GATE: {"source": "A", "lines": [740, 743], "field": "ata_id_has_read_log_dma_ext", "data": "日志函数形参、W86 第 15 位守卫及早退假。", "excerpt_sha256_short12": "7ebfa3e9e126", "anchors": ["const u16 *id", "ATA_ID_CFS_ENABLE_2] & (1 << 15)", "return false;"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L740-L743"}
  OR: {"source": "A", "lines": [749, 751], "field": "ata_id_has_read_log_dma_ext", "data": "W119、W120 依次按 0xC008 比较 0x4008，短路或，命中返回真。", "excerpt_sha256_short12": "86f82d734a84", "anchors": ["ATA_ID_COMMAND_SET_3] & 0xC008) == 0x4008 ||", "ATA_ID_COMMAND_SET_4] & 0xC008) == 0x4008", "return true;"], "body_link_labels": ["日志的短路或"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751"}
  FALL: {"source": "A", "lines": [753, 753], "field": "ata_id_has_read_log_dma_ext", "data": "日志函数末尾的返回语句给出假。", "excerpt_sha256_short12": "52fd7b756595", "anchors": ["return false;"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L753"}
  length: {"source": "A", "lines": [39, 39], "field": "ATA_ID_WORDS", "data": "ATA_ID_WORDS 枚举值 256。", "excerpt_sha256_short12": "403488f3820e", "anchors": ["ATA_ID_WORDS", "= 256,"], "body_link_labels": ["字数"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39"}
  log_definition: {"source": "A", "lines": [740, 754], "field": "ata_id_has_read_log_dma_ext", "data": "日志函数的 const u16 *、bool、三个有序判断与返回。", "excerpt_sha256_short12": "b14165635580", "anchors": ["const u16 *id", "ATA_ID_CFS_ENABLE_2] & (1 << 15)", "return false;", "ATA_ID_COMMAND_SET_3] & 0xC008) == 0x4008 ||", "ATA_ID_COMMAND_SET_4] & 0xC008) == 0x4008", "return true;"], "body_link_labels": ["日志签名和定义体"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L740-L754"}
  supported_definition: {"source": "A", "lines": [756, 760], "field": "ata_id_has_sense_reporting", "data": "支持函数的 const u16 *、bool、自有门位及 W119 第 6 位掩码。", "excerpt_sha256_short12": "6bce9a96ae08", "anchors": ["ata_id_has_sense_reporting", "const u16 *id", "ATA_ID_CFS_ENABLE_2] & (1 << 15)", "return false;", "return id[ATA_ID_COMMAND_SET_3] & (1 << 6);"], "body_link_labels": ["支持签名和定义体"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760"}
  enabled_definition: {"source": "A", "lines": [762, 766], "field": "ata_id_sense_reporting_enabled", "data": "启用函数的 const u16 *、bool、自有门位及 W120 第 6 位掩码。", "excerpt_sha256_short12": "5f9902c1dd47", "anchors": ["ata_id_sense_reporting_enabled", "const u16 *id", "ATA_ID_CFS_ENABLE_2] & (1 << 15)", "return false;", "return id[ATA_ID_COMMAND_SET_4] & (1 << 6);"], "body_link_labels": ["启用签名和定义体", "sense 启用的门、掩码与返回"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766"}
  u16: {"source": "TU16", "lines": [11, 17], "field": "u16", "data": "内核定宽头连到 UAPI，u16 别名为 __u16。", "excerpt_sha256_short12": "07fa311185cf", "anchors": ["typedef __u16", "u16;"], "body_link_labels": ["u16 别名"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17"}
  unsigned_short: {"source": "TUU16", "lines": [23, 24], "field": "__u16", "data": "__u16 的 unsigned short 声明。", "excerpt_sha256_short12": "1a37ebc692f1", "anchors": ["typedef unsigned short", "__u16;"], "body_link_labels": ["__u16 声明"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L23-L24"}
  bool: {"source": "TBOOL", "lines": [46, 46], "field": "bool", "data": "bool 是 _Bool 的别名。", "excerpt_sha256_short12": "476d2340cfe1", "anchors": ["typedef _Bool", "bool;"], "body_link_labels": ["bool 声明"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46"}
  P2: {"source": "PROTOCOL", "lines": [22, 32], "field": "P2 引文规则", "data": "定义体内 1–5 行逐字窗和直接断言。", "excerpt_sha256_short12": "9b2b2a2f6711", "anchors": ["逐字引文 1~5 行", "该符号的定义体内部"], "body_link_labels": ["定义体证据要求"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32"}
  contract_p2: {"source": "I", "lines": [1216, 1224], "field": "五个正式窗", "data": "五个定义体窗和原字节、TAB、LF、摘要的验收值。", "excerpt_sha256_short12": "d784c649b15d", "anchors": ["749983752fa5", "86f82d734a84", "52fd7b756595", "f2344e8d0dd4", "98c75bcff0e1"], "body_link_labels": ["五窗的合同身份和度量"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1216-L1224"}
  F195_keys: {"source": "F195", "lines": [161, 167], "field": "evidence_keys", "data": "七个取数键，各自的版本、行段和可取数据。", "excerpt_sha256_short12": "70f60f70cf5c", "anchors": ["INPUT", "N86", "N119", "N120", "GATE", "OR", "FALL"], "body_link_labels": ["facts-and-boundaries.yaml 七键"], "target": "facts-and-boundaries.yaml#L161-L167"}
  F195_nodes: {"source": "F195", "lines": [172, 178], "field": "graph.nodes", "data": "三个判断节点和四个终点，各自 id、label、kind。", "excerpt_sha256_short12": "6749207129e0", "anchors": ["gate", "w119", "w120", "closed", "hit119", "hit120", "miss"], "body_link_labels": ["facts-and-boundaries.yaml 七节点"], "target": "facts-and-boundaries.yaml#L172-L178"}
  F195_edges: {"source": "F195", "lines": [180, 185], "field": "graph.edges", "data": "六条有向边的端点、条件、值、案序和有序证据键。", "excerpt_sha256_short12": "79704f9d85d9", "anchors": ["gate_closed", "w120_miss"], "body_link_labels": ["facts-and-boundaries.yaml 六条边"], "target": "facts-and-boundaries.yaml#L180-L185"}
  G195_keys: {"source": "G195", "lines": [69, 75], "field": "evidence_keys", "data": "七个取数键，各自的版本、行段和可取数据。", "excerpt_sha256_short12": "07dc472a6c30", "anchors": ["INPUT", "N86", "N119", "N120", "GATE", "OR", "FALL"], "body_link_labels": ["kernel-ata-diagnostic-capabilities-paths.dot 七键"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L69-L75"}
  G195_nodes: {"source": "G195", "lines": [78, 84], "field": "graph.nodes", "data": "三个判断节点和四个终点，各自 id、label、kind。", "excerpt_sha256_short12": "2c067de4fb50", "anchors": ["gate", "w119", "w120", "closed", "hit119", "hit120", "miss"], "body_link_labels": ["kernel-ata-diagnostic-capabilities-paths.dot 七节点"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L78-L84"}
  G195_edges: {"source": "G195", "lines": [87, 92], "field": "graph.edges", "data": "六条有向边的端点、条件、值、案序和有序证据键。", "excerpt_sha256_short12": "b734af1c6870", "anchors": ["gate_closed", "w120_miss"], "body_link_labels": ["kernel-ata-diagnostic-capabilities-paths.dot 六条边"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L87-L92"}
  E01: {"source": "A", "lines": [742, 743], "field": "ata_id_has_read_log_dma_ext", "data": "ATA_ID_CFS_ENABLE_2 的第 15 位为零时，日志函数从守卫返回假。", "excerpt_sha256_short12": "749983752fa5", "anchors": ["if (!(id[ATA_ID_CFS_ENABLE_2] & (1 << 15)))"], "body_link_labels": ["E01 固定原窗"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L742-L743"}
  E02: {"source": "A", "lines": [749, 751], "field": "ata_id_has_read_log_dma_ext", "data": "两个带掩码的相等式通过短路或相连，左式先求值，或式命中后返回真。", "excerpt_sha256_short12": "86f82d734a84", "anchors": ["if ((id[ATA_ID_COMMAND_SET_3] & 0xC008) == 0x4008 ||"], "body_link_labels": ["E02 固定原窗"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751"}
  E03: {"source": "A", "lines": [753, 753], "field": "ata_id_has_read_log_dma_ext", "data": "函数末尾的返回语句给出假。", "excerpt_sha256_short12": "52fd7b756595", "anchors": ["return false;"], "body_link_labels": ["E03 固定原窗"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L753"}
  E04: {"source": "A", "lines": [757, 759], "field": "ata_id_has_sense_reporting", "data": "门位为零提前返回假，门位为一时对 ATA_ID_COMMAND_SET_3 求第 6 位掩码。", "excerpt_sha256_short12": "f2344e8d0dd4", "anchors": ["if (!(id[ATA_ID_CFS_ENABLE_2] & (1 << 15)))"], "body_link_labels": ["E04 固定原窗"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L757-L759"}
  E05: {"source": "A", "lines": [763, 765], "field": "ata_id_sense_reporting_enabled", "data": "门位为零提前返回假，门位为一时对 ATA_ID_COMMAND_SET_4 求第 6 位掩码。", "excerpt_sha256_short12": "98c75bcff0e1", "anchors": ["if (!(id[ATA_ID_CFS_ENABLE_2] & (1 << 15)))"], "body_link_labels": ["E05 固定原窗"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L763-L765"}
  input_D01: {"source": "I", "lines": [1184, 1184], "field": "D01", "data": "D01 的原三字依次为 0000、4048、4048。", "excerpt_sha256_short12": "47fea6354e28", "anchors": ["| D01 |", "0000", "4048", "4048"], "body_link_labels": ["D01 固定输入"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1184"}
  case_D01: {"source": "F195", "lines": [147, 147], "field": "groups.final.rows/D01", "data": "D01 三输入与九输出，比较短路和独立 sense 字段。", "excerpt_sha256_short12": "997b86728999", "anchors": ["\"case_id\": \"D01\"", "\"log_w120\":", "\"sense120_mask\":"], "body_link_labels": ["D01 最终九字段"], "target": "facts-and-boundaries.yaml#L147"}
  F195_D01_gate_closed: {"source": "F195", "lines": [180, 180], "field": "graph.edges/gate_closed", "data": "D01 对应的 gate 到 closed 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "4b5b147a1d46", "anchors": ["\"gate_closed\"", "gate == false", "false", "D01", "INPUT", "N86", "GATE"], "body_link_labels": ["F195 gate_closed"], "target": "facts-and-boundaries.yaml#L180"}
  G195_D01_gate_closed: {"source": "G195", "lines": [87, 87], "field": "graph.edges/gate_closed", "data": "D01 对应的 gate 到 closed 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "e12acb721de2", "anchors": ["\"gate_closed\"", "gate == false", "false", "D01", "INPUT", "N86", "GATE"], "body_link_labels": ["G195 gate_closed"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L87"}
  input_D02: {"source": "I", "lines": [1185, 1185], "field": "D02", "data": "D02 的原三字依次为 8000、4048、4048。", "excerpt_sha256_short12": "9b9973054852", "anchors": ["| D02 |", "8000", "4048", "4048"], "body_link_labels": ["D02 固定输入", "D02 原输入"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1185"}
  case_D02: {"source": "F195", "lines": [148, 148], "field": "groups.final.rows/D02", "data": "D02 三输入与九输出，比较短路和独立 sense 字段。", "excerpt_sha256_short12": "32ef8639d00e", "anchors": ["\"case_id\": \"D02\"", "\"log_w120\":", "\"sense120_mask\":"], "body_link_labels": ["D02 最终九字段", "D02 最终输出 [log_w120]、sense120_mask、sense_enabled"], "target": "facts-and-boundaries.yaml#L148"}
  F195_D02_gate_open: {"source": "F195", "lines": [181, 181], "field": "graph.edges/gate_open", "data": "D02 对应的 gate 到 w119 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "352dabbd79d5", "anchors": ["\"gate_open\"", "gate == true", "(W119 & 0xC008) == 0x4008", "D02", "INPUT", "N86", "GATE", "N119", "OR"], "body_link_labels": ["F195 gate_open"], "target": "facts-and-boundaries.yaml#L181"}
  G195_D02_gate_open: {"source": "G195", "lines": [88, 88], "field": "graph.edges/gate_open", "data": "D02 对应的 gate 到 w119 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "b547a5ec8b9b", "anchors": ["\"gate_open\"", "gate == true", "(W119 & 0xC008) == 0x4008", "D02", "INPUT", "N86", "GATE", "N119", "OR"], "body_link_labels": ["G195 gate_open"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L88"}
  F195_D02_w119_hit: {"source": "F195", "lines": [182, 182], "field": "graph.edges/w119_hit", "data": "D02 对应的 w119 到 hit119 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "8c6d5fb31a5d", "anchors": ["\"w119_hit\"", "log_w119 == true", "true", "D02", "INPUT", "N86", "GATE", "N119", "OR"], "body_link_labels": ["F195 w119_hit"], "target": "facts-and-boundaries.yaml#L182"}
  G195_D02_w119_hit: {"source": "G195", "lines": [89, 89], "field": "graph.edges/w119_hit", "data": "D02 对应的 w119 到 hit119 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "0407ab0bd1e6", "anchors": ["\"w119_hit\"", "log_w119 == true", "true", "D02", "INPUT", "N86", "GATE", "N119", "OR"], "body_link_labels": ["G195 w119_hit"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L89"}
  input_D04: {"source": "I", "lines": [1187, 1187], "field": "D04", "data": "D04 的原三字依次为 8000、0000、4008。", "excerpt_sha256_short12": "b5b19563c17b", "anchors": ["| D04 |", "8000", "0000", "4008"], "body_link_labels": ["D04 固定输入"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1187"}
  case_D04: {"source": "F195", "lines": [150, 150], "field": "groups.final.rows/D04", "data": "D04 三输入与九输出，比较短路和独立 sense 字段。", "excerpt_sha256_short12": "ef25ed573241", "anchors": ["\"case_id\": \"D04\"", "\"log_w120\":", "\"sense120_mask\":"], "body_link_labels": ["D04 最终九字段"], "target": "facts-and-boundaries.yaml#L150"}
  F195_D04_gate_open: {"source": "F195", "lines": [181, 181], "field": "graph.edges/gate_open", "data": "D04 对应的 gate 到 w119 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "352dabbd79d5", "anchors": ["\"gate_open\"", "gate == true", "(W119 & 0xC008) == 0x4008", "D04", "INPUT", "N86", "GATE", "N119", "OR"], "body_link_labels": ["F195 gate_open"], "target": "facts-and-boundaries.yaml#L181"}
  G195_D04_gate_open: {"source": "G195", "lines": [88, 88], "field": "graph.edges/gate_open", "data": "D04 对应的 gate 到 w119 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "b547a5ec8b9b", "anchors": ["\"gate_open\"", "gate == true", "(W119 & 0xC008) == 0x4008", "D04", "INPUT", "N86", "GATE", "N119", "OR"], "body_link_labels": ["G195 gate_open"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L88"}
  F195_D04_w119_fallthrough: {"source": "F195", "lines": [183, 183], "field": "graph.edges/w119_fallthrough", "data": "D04 对应的 w119 到 w120 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "53d1737df5e9", "anchors": ["\"w119_fallthrough\"", "log_w119 == false", "(W120 & 0xC008) == 0x4008", "D04", "INPUT", "N86", "GATE", "N119", "N120", "OR"], "body_link_labels": ["F195 w119_fallthrough"], "target": "facts-and-boundaries.yaml#L183"}
  G195_D04_w119_fallthrough: {"source": "G195", "lines": [90, 90], "field": "graph.edges/w119_fallthrough", "data": "D04 对应的 w119 到 w120 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "a2287b687b5a", "anchors": ["\"w119_fallthrough\"", "log_w119 == false", "(W120 & 0xC008) == 0x4008", "D04", "INPUT", "N86", "GATE", "N119", "N120", "OR"], "body_link_labels": ["G195 w119_fallthrough"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L90"}
  F195_D04_w120_hit: {"source": "F195", "lines": [184, 184], "field": "graph.edges/w120_hit", "data": "D04 对应的 w120 到 hit120 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "6fdcead46d8a", "anchors": ["\"w120_hit\"", "log_w120 == true", "true", "D04", "INPUT", "N86", "GATE", "N119", "N120", "OR"], "body_link_labels": ["F195 w120_hit"], "target": "facts-and-boundaries.yaml#L184"}
  G195_D04_w120_hit: {"source": "G195", "lines": [91, 91], "field": "graph.edges/w120_hit", "data": "D04 对应的 w120 到 hit120 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "a2c780b84069", "anchors": ["\"w120_hit\"", "log_w120 == true", "true", "D04", "INPUT", "N86", "GATE", "N119", "N120", "OR"], "body_link_labels": ["G195 w120_hit"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L91"}
  input_D10: {"source": "I", "lines": [1193, 1193], "field": "D10", "data": "D10 的原三字依次为 8000、4000、0000。", "excerpt_sha256_short12": "bceece65b1bd", "anchors": ["| D10 |", "8000", "4000", "0000"], "body_link_labels": ["D10 固定输入"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1193"}
  case_D10: {"source": "F195", "lines": [156, 156], "field": "groups.final.rows/D10", "data": "D10 三输入与九输出，比较短路和独立 sense 字段。", "excerpt_sha256_short12": "a03df25053fb", "anchors": ["\"case_id\": \"D10\"", "\"log_w120\":", "\"sense120_mask\":"], "body_link_labels": ["D10 最终九字段"], "target": "facts-and-boundaries.yaml#L156"}
  F195_D10_gate_open: {"source": "F195", "lines": [181, 181], "field": "graph.edges/gate_open", "data": "D10 对应的 gate 到 w119 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "352dabbd79d5", "anchors": ["\"gate_open\"", "gate == true", "(W119 & 0xC008) == 0x4008", "D10", "INPUT", "N86", "GATE", "N119", "OR"], "body_link_labels": ["F195 gate_open"], "target": "facts-and-boundaries.yaml#L181"}
  G195_D10_gate_open: {"source": "G195", "lines": [88, 88], "field": "graph.edges/gate_open", "data": "D10 对应的 gate 到 w119 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "b547a5ec8b9b", "anchors": ["\"gate_open\"", "gate == true", "(W119 & 0xC008) == 0x4008", "D10", "INPUT", "N86", "GATE", "N119", "OR"], "body_link_labels": ["G195 gate_open"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L88"}
  F195_D10_w119_fallthrough: {"source": "F195", "lines": [183, 183], "field": "graph.edges/w119_fallthrough", "data": "D10 对应的 w119 到 w120 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "53d1737df5e9", "anchors": ["\"w119_fallthrough\"", "log_w119 == false", "(W120 & 0xC008) == 0x4008", "D10", "INPUT", "N86", "GATE", "N119", "N120", "OR"], "body_link_labels": ["F195 w119_fallthrough"], "target": "facts-and-boundaries.yaml#L183"}
  G195_D10_w119_fallthrough: {"source": "G195", "lines": [90, 90], "field": "graph.edges/w119_fallthrough", "data": "D10 对应的 w119 到 w120 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "a2287b687b5a", "anchors": ["\"w119_fallthrough\"", "log_w119 == false", "(W120 & 0xC008) == 0x4008", "D10", "INPUT", "N86", "GATE", "N119", "N120", "OR"], "body_link_labels": ["G195 w119_fallthrough"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L90"}
  F195_D10_w120_miss: {"source": "F195", "lines": [185, 185], "field": "graph.edges/w120_miss", "data": "D10 对应的 w120 到 miss 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "dad6074cb9f9", "anchors": ["\"w120_miss\"", "log_w120 == false", "false", "D10", "INPUT", "N86", "GATE", "N119", "N120", "OR", "FALL"], "body_link_labels": ["F195 w120_miss"], "target": "facts-and-boundaries.yaml#L185"}
  G195_D10_w120_miss: {"source": "G195", "lines": [92, 92], "field": "graph.edges/w120_miss", "data": "D10 对应的 w120 到 miss 边，含八个边字段及其案序与键序。", "excerpt_sha256_short12": "ffbbdc2d0373", "anchors": ["\"w120_miss\"", "log_w120 == false", "false", "D10", "INPUT", "N86", "GATE", "N119", "N120", "OR", "FALL"], "body_link_labels": ["G195 w120_miss"], "target": "kernel-ata-diagnostic-capabilities-paths.dot#L92"}
R194_01_activity:
  qualified_id: CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01
  status: OPEN
  author_disposition: CORRECTED_AWAITING_INDEPENDENT_REVIEW
  historical_usage:
    old_numeric_use:
      source: E194
      lines:
      - 90
      - 94
      field: input_versions.C.uses 数字层
      data: 194 活动数字用途的原话、物理行和原 URL。
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md
      commit_short12: 1c334a46913b
      git_blob_short12: 3f66351ffd66
      sha256_short12: 53cf7c5e9eca
      bytes: 59001
      target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L90-L94
    original_data: LBA 下按 LBA48 条件选 W100–W103 或 W60–W61 容量路径
    original_url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73
    original_target_actual_scope:
      source: C
      lines:
      - 66
      - 73
      field: ata_id_n_sectors
      data: LBA 守卫、内层 LBA48、两种取字宏与枚举名的选择。
      path: mykernel/drivers/ata/libata-core.c
      commit_short12: a039d9803ade
      git_blob_short12: 7a887ba536b6
      sha256_short12: 024bf7b1c0ed
      bytes: 14040
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73
    old_separate_symbol_use:
      source: E194
      lines:
      - 73
      - 78
      field: input_versions.C.uses 符号层
      data: 此前单列的符号用途和 core URL。
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md
      commit_short12: 1c334a46913b
      git_blob_short12: 3f66351ffd66
      sha256_short12: 53cf7c5e9eca
      bytes: 59001
      target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L73-L78
    old_body_corrections:
    - source: E194
      lines:
      - 1196
      - 1196
      field: E193-reg
      data: R193-01 当时的证据正文登记，含枚举和宏出处。
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md
      commit_short12: 1c334a46913b
      git_blob_short12: 3f66351ffd66
      sha256_short12: 53cf7c5e9eca
      bytes: 59001
      target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L1196
    - source: E194
      lines:
      - 1198
      - 1198
      field: E193-f06
      data: R193-01 当时的 F06 正文登记，含完整出处。
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md
      commit_short12: 1c334a46913b
      git_blob_short12: 3f66351ffd66
      sha256_short12: 53cf7c5e9eca
      bytes: 59001
      target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L1198
  active_usage:
    field: LBA 下按 LBA48 选择的容量路径
    model_conditions:
      outer_guard: ata_id_has_lba(id)
      choice: ata_id_has_lba48(id)
    words_low_to_high_and_shifts:
      LBA48_false:
      - word: 60
        left_shift: 0
      - word: 61
        left_shift: 16
      LBA48_true:
      - word: 100
        left_shift: 0
      - word: 101
        left_shift: 16
      - word: 102
        left_shift: 32
      - word: 103
        left_shift: 48
    complete_independent_sources:
    - source: C
      lines:
      - 66
      - 73
      field: ata_id_n_sectors
      data: LBA 守卫、内层 LBA48、两种取字宏与枚举名的选择。
      path: mykernel/drivers/ata/libata-core.c
      commit_short12: a039d9803ade
      git_blob_short12: 7a887ba536b6
      sha256_short12: 024bf7b1c0ed
      bytes: 14040
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73
    - source: A
      lines:
      - 59
      - 59
      field: ATA_ID_LBA_CAPACITY
      data: 两字起点枚举值 60。
      path: mykernel/include/linux/drivers/ata.h
      commit_short12: a039d9803ade
      git_blob_short12: 3914125da6b4
      sha256_short12: 5a395f378934
      bytes: 35708
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59
    - source: A
      lines:
      - 82
      - 82
      field: ATA_ID_LBA_CAPACITY_2
      data: 四字起点枚举值 100。
      path: mykernel/include/linux/drivers/ata.h
      commit_short12: a039d9803ade
      git_blob_short12: 3914125da6b4
      sha256_short12: 5a395f378934
      bytes: 35708
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82
    - source: A
      lines:
      - 575
      - 578
      field: ata_id_u32
      data: n 与 n+1 的两字贡献，位移 0 和 16。
      path: mykernel/include/linux/drivers/ata.h
      commit_short12: a039d9803ade
      git_blob_short12: 3914125da6b4
      sha256_short12: 5a395f378934
      bytes: 35708
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578
    - source: A
      lines:
      - 579
      - 584
      field: ata_id_u64
      data: n+0、n+1、n+2、n+3 的四字贡献和 0、16、32、48 位移。
      path: mykernel/include/linux/drivers/ata.h
      commit_short12: a039d9803ade
      git_blob_short12: 3914125da6b4
      sha256_short12: 5a395f378934
      bytes: 35708
      target: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L579-L584
  verdict_original_and_contract:
  - source: R
    lines:
    - 255
    - 257
    field: CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01
    data: 具名裁定原件的 R194-01 退回和判闭条件。
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
    commit_short12: 8ee2bf4e7572
    git_blob_short12: 6a34321756c6
    sha256_short12: 1b847d51aea8
    bytes: 34389
    target: https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md#L255-L257
  - source: I
    lines:
    - 1158
    - 1164
    field: CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01
    data: 265 的活动头补正及分别判闭条款。
    path: agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
    commit_short12: 8ee2bf4e7572
    git_blob_short12: bc9b83706018
    sha256_short12: 476e68889262
    bytes: 71707
    target: https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1158-L1164
  closure_condition: 独审从此笔独立核回历史原用途与目标范围，逐项重建两种分支、两个枚举起点及两个宏各字的低到高顺序和移位。与 L73–78 的旧符号层、两处 R193-01 旧正文用途分别对回，再检查每处涉及同样数字的活动用途。通过后单独具名判闭该全 ID。
graph_versions:
  F195:
    version:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
      commit_short12: null
      scope: same_batch_frozen_x15_commit_pending
      git_blob_short12: 583067c8c3ad
      sha256_short12: abf232b8590e
      bytes: 29725
      source_identity_lines:
      - 6
      - 13
    key_lines:
    - 161
    - 167
    node_lines:
    - 172
    - 178
    edge_lines:
    - 180
    - 185
    source_uses:
    - F195_keys
    - F195_nodes
    - F195_edges
  G195:
    version:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot
      commit_short12: null
      scope: same_batch_frozen_x15_commit_pending
      git_blob_short12: ed4afe9e22ac
      sha256_short12: bf4d80bfc3a6
      bytes: 11806
      source_identity_lines:
      - 7
      - 14
    key_lines:
    - 69
    - 75
    node_lines:
    - 78
    - 84
    edge_lines:
    - 87
    - 92
    source_uses:
    - G195_keys
    - G195_nodes
    - G195_edges
log_path_samples:
  D01:
    input:
      source: I
      lines:
      - 1184
      - 1184
      field: D01
      data: D01 的原三字依次为 0000、4048、4048。
      path: agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
      commit_short12: 8ee2bf4e7572
      git_blob_short12: bc9b83706018
      sha256_short12: 476e68889262
      bytes: 71707
      target: https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1184
    final_row:
      source: F195
      lines:
      - 147
      - 147
      field: groups.final.rows/D01
      data: D01 三输入与九输出，比较短路和独立 sense 字段。
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
      commit_short12: null
      git_blob_short12: 583067c8c3ad
      sha256_short12: abf232b8590e
      bytes: 29725
      target: facts-and-boundaries.yaml#L147
    edges:
      gate_closed:
        id: gate_closed
        source: gate
        target: closed
        kind: return
        condition: gate == false
        value_expr: 'false'
        case_ids:
        - D01
        - D08
        evidence_keys:
        - INPUT
        - N86
        - GATE
        readbacks:
          F195:
            source_use: F195_D01_gate_closed
            lines:
            - 180
            - 180
            target: facts-and-boundaries.yaml#L180
          G195:
            source_use: G195_D01_gate_closed
            lines:
            - 87
            - 87
            target: kernel-ata-diagnostic-capabilities-paths.dot#L87
  D02:
    input:
      source: I
      lines:
      - 1185
      - 1185
      field: D02
      data: D02 的原三字依次为 8000、4048、4048。
      path: agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
      commit_short12: 8ee2bf4e7572
      git_blob_short12: bc9b83706018
      sha256_short12: 476e68889262
      bytes: 71707
      target: https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1185
    final_row:
      source: F195
      lines:
      - 148
      - 148
      field: groups.final.rows/D02
      data: D02 三输入与九输出，比较短路和独立 sense 字段。
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
      commit_short12: null
      git_blob_short12: 583067c8c3ad
      sha256_short12: abf232b8590e
      bytes: 29725
      target: facts-and-boundaries.yaml#L148
    edges:
      gate_open:
        id: gate_open
        source: gate
        target: w119
        kind: evaluate
        condition: gate == true
        value_expr: (W119 & 0xC008) == 0x4008
        case_ids:
        - D02
        - D03
        - D04
        - D05
        - D06
        - D07
        - D09
        - D10
        evidence_keys:
        - INPUT
        - N86
        - GATE
        - N119
        - OR
        readbacks:
          F195:
            source_use: F195_D02_gate_open
            lines:
            - 181
            - 181
            target: facts-and-boundaries.yaml#L181
          G195:
            source_use: G195_D02_gate_open
            lines:
            - 88
            - 88
            target: kernel-ata-diagnostic-capabilities-paths.dot#L88
      w119_hit:
        id: w119_hit
        source: w119
        target: hit119
        kind: return
        condition: log_w119 == true
        value_expr: 'true'
        case_ids:
        - D02
        - D03
        - D09
        evidence_keys:
        - INPUT
        - N86
        - GATE
        - N119
        - OR
        readbacks:
          F195:
            source_use: F195_D02_w119_hit
            lines:
            - 182
            - 182
            target: facts-and-boundaries.yaml#L182
          G195:
            source_use: G195_D02_w119_hit
            lines:
            - 89
            - 89
            target: kernel-ata-diagnostic-capabilities-paths.dot#L89
  D04:
    input:
      source: I
      lines:
      - 1187
      - 1187
      field: D04
      data: D04 的原三字依次为 8000、0000、4008。
      path: agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
      commit_short12: 8ee2bf4e7572
      git_blob_short12: bc9b83706018
      sha256_short12: 476e68889262
      bytes: 71707
      target: https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1187
    final_row:
      source: F195
      lines:
      - 150
      - 150
      field: groups.final.rows/D04
      data: D04 三输入与九输出，比较短路和独立 sense 字段。
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
      commit_short12: null
      git_blob_short12: 583067c8c3ad
      sha256_short12: abf232b8590e
      bytes: 29725
      target: facts-and-boundaries.yaml#L150
    edges:
      gate_open:
        id: gate_open
        source: gate
        target: w119
        kind: evaluate
        condition: gate == true
        value_expr: (W119 & 0xC008) == 0x4008
        case_ids:
        - D02
        - D03
        - D04
        - D05
        - D06
        - D07
        - D09
        - D10
        evidence_keys:
        - INPUT
        - N86
        - GATE
        - N119
        - OR
        readbacks:
          F195:
            source_use: F195_D04_gate_open
            lines:
            - 181
            - 181
            target: facts-and-boundaries.yaml#L181
          G195:
            source_use: G195_D04_gate_open
            lines:
            - 88
            - 88
            target: kernel-ata-diagnostic-capabilities-paths.dot#L88
      w119_fallthrough:
        id: w119_fallthrough
        source: w119
        target: w120
        kind: evaluate
        condition: log_w119 == false
        value_expr: (W120 & 0xC008) == 0x4008
        case_ids:
        - D04
        - D05
        - D06
        - D07
        - D10
        evidence_keys:
        - INPUT
        - N86
        - GATE
        - N119
        - N120
        - OR
        readbacks:
          F195:
            source_use: F195_D04_w119_fallthrough
            lines:
            - 183
            - 183
            target: facts-and-boundaries.yaml#L183
          G195:
            source_use: G195_D04_w119_fallthrough
            lines:
            - 90
            - 90
            target: kernel-ata-diagnostic-capabilities-paths.dot#L90
      w120_hit:
        id: w120_hit
        source: w120
        target: hit120
        kind: return
        condition: log_w120 == true
        value_expr: 'true'
        case_ids:
        - D04
        evidence_keys:
        - INPUT
        - N86
        - GATE
        - N119
        - N120
        - OR
        readbacks:
          F195:
            source_use: F195_D04_w120_hit
            lines:
            - 184
            - 184
            target: facts-and-boundaries.yaml#L184
          G195:
            source_use: G195_D04_w120_hit
            lines:
            - 91
            - 91
            target: kernel-ata-diagnostic-capabilities-paths.dot#L91
  D10:
    input:
      source: I
      lines:
      - 1193
      - 1193
      field: D10
      data: D10 的原三字依次为 8000、4000、0000。
      path: agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
      commit_short12: 8ee2bf4e7572
      git_blob_short12: bc9b83706018
      sha256_short12: 476e68889262
      bytes: 71707
      target: https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1193
    final_row:
      source: F195
      lines:
      - 156
      - 156
      field: groups.final.rows/D10
      data: D10 三输入与九输出，比较短路和独立 sense 字段。
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
      commit_short12: null
      git_blob_short12: 583067c8c3ad
      sha256_short12: abf232b8590e
      bytes: 29725
      target: facts-and-boundaries.yaml#L156
    edges:
      gate_open:
        id: gate_open
        source: gate
        target: w119
        kind: evaluate
        condition: gate == true
        value_expr: (W119 & 0xC008) == 0x4008
        case_ids:
        - D02
        - D03
        - D04
        - D05
        - D06
        - D07
        - D09
        - D10
        evidence_keys:
        - INPUT
        - N86
        - GATE
        - N119
        - OR
        readbacks:
          F195:
            source_use: F195_D10_gate_open
            lines:
            - 181
            - 181
            target: facts-and-boundaries.yaml#L181
          G195:
            source_use: G195_D10_gate_open
            lines:
            - 88
            - 88
            target: kernel-ata-diagnostic-capabilities-paths.dot#L88
      w119_fallthrough:
        id: w119_fallthrough
        source: w119
        target: w120
        kind: evaluate
        condition: log_w119 == false
        value_expr: (W120 & 0xC008) == 0x4008
        case_ids:
        - D04
        - D05
        - D06
        - D07
        - D10
        evidence_keys:
        - INPUT
        - N86
        - GATE
        - N119
        - N120
        - OR
        readbacks:
          F195:
            source_use: F195_D10_w119_fallthrough
            lines:
            - 183
            - 183
            target: facts-and-boundaries.yaml#L183
          G195:
            source_use: G195_D10_w119_fallthrough
            lines:
            - 90
            - 90
            target: kernel-ata-diagnostic-capabilities-paths.dot#L90
      w120_miss:
        id: w120_miss
        source: w120
        target: miss
        kind: return
        condition: log_w120 == false
        value_expr: 'false'
        case_ids:
        - D05
        - D06
        - D07
        - D10
        evidence_keys:
        - INPUT
        - N86
        - GATE
        - N119
        - N120
        - OR
        - FALL
        readbacks:
          F195:
            source_use: F195_D10_w120_miss
            lines:
            - 185
            - 185
            target: facts-and-boundaries.yaml#L185
          G195:
            source_use: G195_D10_w120_miss
            lines:
            - 92
            - 92
            target: kernel-ata-diagnostic-capabilities-paths.dot#L92
---

# 诊断判断的原字节和求值图

## R194-01 活动来源头补正

本件头的 `R194_01_activity` 单列历史原用途、原 URL 所给的条件与具名符号，以及补正后用于取回字号、偏移和位移的完整依据。这是独立于 R193-01 两条旧正文补正的现行用途。 [历史原数字用途及链接](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L90-L94) · [旧符号层用途](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L73-L78) · [原 URL 给出的 LBA 守卫及宏和枚举选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [旧正文 E193-reg](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L1196) · [旧正文 E193-f06](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L1198) · [具名原退回与判闭](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md#L255-L257) · [265 活动头条款](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1158-L1164)

LBA 成立时，LBA48 为假取 W60、W61，分别贡献 0、16 位。LBA48 为真取 W100、W101、W102、W103，分别贡献 0、16、32、48 位。同一组来源中的 core 给分支和符号，枚举给起点，两个宏分别给相对字号与左移量。 [LBA48 选用的两种宏与枚举名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [两字起点 60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59) · [四字起点 100](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82) · [两字偏移及位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578) · [四字偏移及位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L579-L584)

## 五个定义体短窗

逐字窗口的字节数含原 TAB 与结尾 LF。三个字号、字数、签名和类型别名都作普通定位。 [五窗的合同身份和度量](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1216-L1224) · [定义体证据要求](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) · [字数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39) · [W86 枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77) · [W119 枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [W120 枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) · [日志签名和定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L740-L754) · [支持签名和定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) · [启用签名和定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) · [u16 别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17) · [__u16 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L23-L24) · [bool 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46)

### E01

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_read_log_dma_ext]
```c
		if (!(id[ATA_ID_CFS_ENABLE_2] & (1 << 15)))
			return false;
```

ATA_ID_CFS_ENABLE_2 的第 15 位为零时，日志函数从守卫返回假。 字节/TAB/LF 为 63/5/2，SHA-256 短 12 为 `749983752fa5`。 [E01 固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L742-L743)

### E02

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_read_log_dma_ext]
```c
		if ((id[ATA_ID_COMMAND_SET_3] & 0xC008) == 0x4008 ||
			(id[ATA_ID_COMMAND_SET_4] & 0xC008) == 0x4008)
			return true;
```

两个带掩码的相等式通过短路或相连，左式先求值，或式命中后返回真。 字节/TAB/LF 为 121/8/3，SHA-256 短 12 为 `86f82d734a84`。 [E02 固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751)

### E03

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_read_log_dma_ext]
```c
		return false;
```

函数末尾的返回语句给出假。 字节/TAB/LF 为 16/2/1，SHA-256 短 12 为 `52fd7b756595`。 [E03 固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L753)

### E04

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_sense_reporting]
```c
		if (!(id[ATA_ID_CFS_ENABLE_2] & (1 << 15)))
			return false;
		return id[ATA_ID_COMMAND_SET_3] & (1 << 6);
```

门位为零提前返回假，门位为一时对 ATA_ID_COMMAND_SET_3 求第 6 位掩码。 字节/TAB/LF 为 109/7/3，SHA-256 短 12 为 `f2344e8d0dd4`。 [E04 固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L757-L759)

### E05

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_sense_reporting_enabled]
```c
		if (!(id[ATA_ID_CFS_ENABLE_2] & (1 << 15)))
			return false;
		return id[ATA_ID_COMMAND_SET_4] & (1 << 6);
```

门位为零提前返回假，门位为一时对 ATA_ID_COMMAND_SET_4 求第 6 位掩码。 字节/TAB/LF 为 109/7/3，SHA-256 短 12 为 `98c75bcff0e1`。 [E05 固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L763-L765)

## 两图冻结位置

| 图 | Git Blob 短 12 | SHA-256 短 12 | 字节 | 取数键 | 节点 | 有向边 |
| --- | --- | --- | ---: | --- | --- | --- |
| `facts-and-boundaries.yaml` | 583067c8c3ad | abf232b8590e | 29725 | [facts-and-boundaries.yaml 七键](facts-and-boundaries.yaml#L161-L167) | [facts-and-boundaries.yaml 七节点](facts-and-boundaries.yaml#L172-L178) | [facts-and-boundaries.yaml 六条边](facts-and-boundaries.yaml#L180-L185) |
| `kernel-ata-diagnostic-capabilities-paths.dot` | ed4afe9e22ac | bf4d80bfc3a6 | 11806 | [kernel-ata-diagnostic-capabilities-paths.dot 七键](kernel-ata-diagnostic-capabilities-paths.dot#L69-L75) | [kernel-ata-diagnostic-capabilities-paths.dot 七节点](kernel-ata-diagnostic-capabilities-paths.dot#L78-L84) | [kernel-ata-diagnostic-capabilities-paths.dot 六条边](kernel-ata-diagnostic-capabilities-paths.dot#L87-L92) |

两图同样按门位、W119、W120 的求值顺序组织。下列每案从自己的原输入行出发，对照事实图与 DOT 的每条实际有向边。根到终点只包含日志函数的比较。

### 日志样例 D01

D01 的 W86/W119/W120 为 `0000/4048/4048`，出口为 `GATE_CLOSED`。 [D01 固定输入](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1184) · [D01 最终九字段](facts-and-boundaries.yaml#L147)

| 边 | 条件 | 值或下一比较 | 完整案序 | 证据键顺序 | 两图实际边行 |
| --- | --- | --- | --- | --- | --- |
| `gate_closed` gate → closed | `gate == false` | `false` | D01/D08 | INPUT → N86 → GATE | [F195 gate_closed](facts-and-boundaries.yaml#L180) · [G195 gate_closed](kernel-ata-diagnostic-capabilities-paths.dot#L87) |

### 日志样例 D02

D02 的 W86/W119/W120 为 `8000/4048/4048`，出口为 `HIT_119`。 [D02 固定输入](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1185) · [D02 最终九字段](facts-and-boundaries.yaml#L148)

| 边 | 条件 | 值或下一比较 | 完整案序 | 证据键顺序 | 两图实际边行 |
| --- | --- | --- | --- | --- | --- |
| `gate_open` gate → w119 | `gate == true` | `(W119 & 0xC008) == 0x4008` | D02/D03/D04/D05/D06/D07/D09/D10 | INPUT → N86 → GATE → N119 → OR | [F195 gate_open](facts-and-boundaries.yaml#L181) · [G195 gate_open](kernel-ata-diagnostic-capabilities-paths.dot#L88) |
| `w119_hit` w119 → hit119 | `log_w119 == true` | `true` | D02/D03/D09 | INPUT → N86 → GATE → N119 → OR | [F195 w119_hit](facts-and-boundaries.yaml#L182) · [G195 w119_hit](kernel-ata-diagnostic-capabilities-paths.dot#L89) |

### 日志样例 D04

D04 的 W86/W119/W120 为 `8000/0000/4008`，出口为 `HIT_120`。 [D04 固定输入](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1187) · [D04 最终九字段](facts-and-boundaries.yaml#L150)

| 边 | 条件 | 值或下一比较 | 完整案序 | 证据键顺序 | 两图实际边行 |
| --- | --- | --- | --- | --- | --- |
| `gate_open` gate → w119 | `gate == true` | `(W119 & 0xC008) == 0x4008` | D02/D03/D04/D05/D06/D07/D09/D10 | INPUT → N86 → GATE → N119 → OR | [F195 gate_open](facts-and-boundaries.yaml#L181) · [G195 gate_open](kernel-ata-diagnostic-capabilities-paths.dot#L88) |
| `w119_fallthrough` w119 → w120 | `log_w119 == false` | `(W120 & 0xC008) == 0x4008` | D04/D05/D06/D07/D10 | INPUT → N86 → GATE → N119 → N120 → OR | [F195 w119_fallthrough](facts-and-boundaries.yaml#L183) · [G195 w119_fallthrough](kernel-ata-diagnostic-capabilities-paths.dot#L90) |
| `w120_hit` w120 → hit120 | `log_w120 == true` | `true` | D04 | INPUT → N86 → GATE → N119 → N120 → OR | [F195 w120_hit](facts-and-boundaries.yaml#L184) · [G195 w120_hit](kernel-ata-diagnostic-capabilities-paths.dot#L91) |

### 日志样例 D10

D10 的 W86/W119/W120 为 `8000/4000/0000`，出口为 `NO_HIT`。 [D10 固定输入](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1193) · [D10 最终九字段](facts-and-boundaries.yaml#L156)

| 边 | 条件 | 值或下一比较 | 完整案序 | 证据键顺序 | 两图实际边行 |
| --- | --- | --- | --- | --- | --- |
| `gate_open` gate → w119 | `gate == true` | `(W119 & 0xC008) == 0x4008` | D02/D03/D04/D05/D06/D07/D09/D10 | INPUT → N86 → GATE → N119 → OR | [F195 gate_open](facts-and-boundaries.yaml#L181) · [G195 gate_open](kernel-ata-diagnostic-capabilities-paths.dot#L88) |
| `w119_fallthrough` w119 → w120 | `log_w119 == false` | `(W120 & 0xC008) == 0x4008` | D04/D05/D06/D07/D10 | INPUT → N86 → GATE → N119 → N120 → OR | [F195 w119_fallthrough](facts-and-boundaries.yaml#L183) · [G195 w119_fallthrough](kernel-ata-diagnostic-capabilities-paths.dot#L90) |
| `w120_miss` w120 → miss | `log_w120 == false` | `false` | D05/D06/D07/D10 | INPUT → N86 → GATE → N119 → N120 → OR → FALL | [F195 w120_miss](facts-and-boundaries.yaml#L185) · [G195 w120_miss](kernel-ata-diagnostic-capabilities-paths.dot#L92) |

## D02 的独立 sense 启用

D02 的 W119 与 W120 都是 4048。日志在 W119 命中，短路后的 `log_w120` 为 `null`。独立启用函数从自己的 W86 第 15 位守卫通过，依 COMMAND_SET_4 识别 W120，取其第 6 位得整数 64，转布尔后为真。 [D02 原输入](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1185) · [日志的短路或](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [W120 直接字号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) · [sense 启用的门、掩码与返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) · [D02 最终输出 [log_w120]、sense120_mask、sense_enabled](facts-and-boundaries.yaml#L148)

图只跟踪日志判断。设备实际发令、数据传输和错误报告进展仍属待证。
