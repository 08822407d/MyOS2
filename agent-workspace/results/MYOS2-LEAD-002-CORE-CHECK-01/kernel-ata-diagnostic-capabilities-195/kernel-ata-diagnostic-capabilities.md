---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195
record_type: diagnostic_capabilities_static_model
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
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/types.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
- agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/MANIFEST.md
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
input_versions:
  I: {"path": "agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "bc9b83706018", "sha256_short12": "476e68889262", "bytes": 71707, "source_identity_lines": [7, 16], "scope": "current_release"}
  WORK_ORDER: {"path": "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "ddc6117ded77", "sha256_short12": "199d80aca4e3", "bytes": 90690, "source_identity_lines": [6, 11], "scope": "fixed_governance_or_history"}
  PROTOCOL: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "bytes": 10239, "source_identity_lines": [5, 10], "scope": "fixed_governance_or_history"}
  A: {"path": "mykernel/include/linux/drivers/ata.h", "commit_short12": "a039d9803ade", "git_blob_short12": "3914125da6b4", "sha256_short12": "5a395f378934", "bytes": 35708, "source_identity_lines": [1, 5], "scope": "fixed_kernel_source"}
  TU16: {"path": "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "git_blob_short12": "101d49bbd30f", "sha256_short12": "e169e4f1c4f8", "bytes": 906, "source_identity_lines": [1, 9], "scope": "fixed_kernel_source"}
  TUU16: {"path": "mykernel/include/uapi/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "git_blob_short12": "14802a5ae5f4", "sha256_short12": "99eec9bd74a3", "bytes": 874, "source_identity_lines": [1, 9], "scope": "fixed_kernel_source"}
  TBOOL: {"path": "mykernel/include/linux/kernel/types.h", "commit_short12": "a039d9803ade", "git_blob_short12": "ef531baa8317", "sha256_short12": "455ddf978d1c", "bytes": 6524, "source_identity_lines": [1, 3], "scope": "fixed_kernel_source"}
  F195: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml", "commit_short12": null, "scope": "same_batch_frozen_x15_commit_pending", "git_blob_short12": "583067c8c3ad", "sha256_short12": "abf232b8590e", "bytes": 29725, "source_identity_lines": [6, 13]}
  R: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "6a34321756c6", "sha256_short12": "1b847d51aea8", "bytes": 34389, "source_identity_lines": [93, 100], "scope": "current_release"}
  I194: {"path": "agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md", "commit_short12": "9fd9d54f51f3", "git_blob_short12": "80dd0d797328", "sha256_short12": "d21473c50737", "bytes": 58588, "source_identity_lines": [7, 16], "scope": "fixed_governance_or_history"}
  F194: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml", "commit_short12": "1c334a46913b", "git_blob_short12": "6867534cb8d1", "sha256_short12": "cc4f43bfa990", "bytes": 44503, "source_identity_lines": [8, 15], "scope": "fixed_governance_or_history"}
  P194: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md", "commit_short12": "1c334a46913b", "git_blob_short12": "0fb797bd171c", "sha256_short12": "09b60a6b3f52", "bytes": 32820, "source_identity_lines": [9, 16], "scope": "fixed_governance_or_history"}
  M194: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/MANIFEST.md", "commit_short12": "1c334a46913b", "git_blob_short12": "6f1f876a1d48", "sha256_short12": "71c9b3a2b26f", "bytes": 54009, "source_identity_lines": [9, 16], "scope": "fixed_governance_or_history"}
  I193: {"path": "agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md", "commit_short12": "9fd9d54f51f3", "git_blob_short12": "3f9a4b965f09", "sha256_short12": "225b855c0fbb", "bytes": 57863, "source_identity_lines": [7, 16], "scope": "fixed_governance_or_history"}
source_uses:
  contract_scope: {"source": "I", "lines": [1241, 1254], "field": "六件、出处和回读职责", "data": "逐件来源、交付内容、两图先冻结和具体数据回读要求。", "excerpt_sha256_short12": "5a28f1ed53ee", "anchors": ["每件头部登记", "冻结时先定事实件"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1241-L1254"}
  role_scope: {"source": "WORK_ORDER", "lines": [600, 610], "field": "§31", "data": "当前角色分工、本人接收、阶段及窗口停点。", "excerpt_sha256_short12": "409b893b1bac", "anchors": ["第31条", "UNATTESTED"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610"}
  P1: {"source": "PROTOCOL", "lines": [15, 20], "field": "P1", "data": "公开对象引文使用短码，全文禁止长十六进制串。", "excerpt_sha256_short12": "389a58e31218", "anchors": ["P1", "前 12 位"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L20"}
  INPUT: {"source": "I", "lines": [1184, 1193], "field": "D01–D10 题值", "data": "十案的原顺序和 W86、W119、W120 三列。", "excerpt_sha256_short12": "16fd05119a72", "anchors": ["| D01 |", "| D10 |"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1184-L1193"}
  N86: {"source": "A", "lines": [77, 77], "field": "ATA_ID_CFS_ENABLE_2", "data": "ATA_ID_CFS_ENABLE_2 的枚举值为 86。", "excerpt_sha256_short12": "ef42e907216e", "anchors": ["ATA_ID_CFS_ENABLE_2", "= 86,"], "body_link_labels": ["W86 枚举"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77"}
  N119: {"source": "A", "lines": [86, 86], "field": "ATA_ID_COMMAND_SET_3", "data": "ATA_ID_COMMAND_SET_3 的枚举值为 119。", "excerpt_sha256_short12": "d1cc3e20eeef", "anchors": ["ATA_ID_COMMAND_SET_3", "= 119,"], "body_link_labels": ["W119 枚举"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86"}
  N120: {"source": "A", "lines": [87, 87], "field": "ATA_ID_COMMAND_SET_4", "data": "ATA_ID_COMMAND_SET_4 的枚举值为 120。", "excerpt_sha256_short12": "71d322a4f148", "anchors": ["ATA_ID_COMMAND_SET_4", "= 120,"], "body_link_labels": ["W120 枚举"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87"}
  GATE: {"source": "A", "lines": [740, 743], "field": "ata_id_has_read_log_dma_ext", "data": "日志函数形参、W86 第 15 位守卫及早退假。", "excerpt_sha256_short12": "7ebfa3e9e126", "anchors": ["const u16 *id", "ATA_ID_CFS_ENABLE_2] & (1 << 15)", "return false;"], "body_link_labels": ["日志守卫"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L740-L743"}
  OR: {"source": "A", "lines": [749, 751], "field": "ata_id_has_read_log_dma_ext", "data": "W119、W120 依次按 0xC008 比较 0x4008，短路或，命中返回真。", "excerpt_sha256_short12": "86f82d734a84", "anchors": ["ATA_ID_COMMAND_SET_3] & 0xC008) == 0x4008 ||", "ATA_ID_COMMAND_SET_4] & 0xC008) == 0x4008", "return true;"], "body_link_labels": ["掩码比较、短路或及真返回", "日志掩码比较"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751"}
  FALL: {"source": "A", "lines": [753, 753], "field": "ata_id_has_read_log_dma_ext", "data": "日志函数末尾的返回语句给出假。", "excerpt_sha256_short12": "52fd7b756595", "anchors": ["return false;"], "body_link_labels": ["日志末尾假返回"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L753"}
  length: {"source": "A", "lines": [39, 39], "field": "ATA_ID_WORDS", "data": "ATA_ID_WORDS 枚举值 256。", "excerpt_sha256_short12": "403488f3820e", "anchors": ["ATA_ID_WORDS", "= 256,"], "body_link_labels": ["256 字枚举"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39"}
  log_definition: {"source": "A", "lines": [740, 754], "field": "ata_id_has_read_log_dma_ext", "data": "日志函数的 const u16 *、bool、三个有序判断与返回。", "excerpt_sha256_short12": "b14165635580", "anchors": ["const u16 *id", "ATA_ID_CFS_ENABLE_2] & (1 << 15)", "return false;", "ATA_ID_COMMAND_SET_3] & 0xC008) == 0x4008 ||", "ATA_ID_COMMAND_SET_4] & 0xC008) == 0x4008", "return true;"], "body_link_labels": ["日志判断的完整定义"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L740-L754"}
  supported_definition: {"source": "A", "lines": [756, 760], "field": "ata_id_has_sense_reporting", "data": "支持函数的 const u16 *、bool、自有门位及 W119 第 6 位掩码。", "excerpt_sha256_short12": "6bce9a96ae08", "anchors": ["ata_id_has_sense_reporting", "const u16 *id", "ATA_ID_CFS_ENABLE_2] & (1 << 15)", "return false;", "return id[ATA_ID_COMMAND_SET_3] & (1 << 6);"], "body_link_labels": ["sense 支持定义", "支持判断"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760"}
  enabled_definition: {"source": "A", "lines": [762, 766], "field": "ata_id_sense_reporting_enabled", "data": "启用函数的 const u16 *、bool、自有门位及 W120 第 6 位掩码。", "excerpt_sha256_short12": "5f9902c1dd47", "anchors": ["ata_id_sense_reporting_enabled", "const u16 *id", "ATA_ID_CFS_ENABLE_2] & (1 << 15)", "return false;", "return id[ATA_ID_COMMAND_SET_4] & (1 << 6);"], "body_link_labels": ["sense 启用定义", "启用判断"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766"}
  u16: {"source": "TU16", "lines": [11, 17], "field": "u16", "data": "内核定宽头连到 UAPI，u16 别名为 __u16。", "excerpt_sha256_short12": "07fa311185cf", "anchors": ["typedef __u16", "u16;"], "body_link_labels": ["u16 内核别名"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17"}
  unsigned_short: {"source": "TUU16", "lines": [23, 24], "field": "__u16", "data": "__u16 的 unsigned short 声明。", "excerpt_sha256_short12": "1a37ebc692f1", "anchors": ["typedef unsigned short", "__u16;"], "body_link_labels": ["__u16 的 unsigned short 声明"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L23-L24"}
  bool: {"source": "TBOOL", "lines": [46, 46], "field": "bool", "data": "bool 是 _Bool 的别名。", "excerpt_sha256_short12": "476d2340cfe1", "anchors": ["typedef _Bool", "bool;"], "body_link_labels": ["bool 的 _Bool 声明"], "target": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46"}
  model_fields: {"source": "I", "lines": [1195, 1208], "field": "输出类型、两路及重数", "data": "九字段次序、null 与整数及布尔值、两路方法、各组八项重数。", "excerpt_sha256_short12": "09b4ec3aacdf", "anchors": ["log_w119,log_w120", "sense119_mask,sense120_mask", "gate_closed,hit119,hit120,no_hit"], "body_link_labels": ["九字段和合计类型"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1195-L1208"}
  model_domain: {"source": "I", "lines": [1180, 1180], "field": "共同输入域", "data": "256 个无符号 16 位普通字，未列字补零，三列的十六进制拼写。", "excerpt_sha256_short12": "d701d5768bbb", "anchors": ["256 个无符号 16 位普通字", "未列的字填零"], "body_link_labels": ["合同输入域"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1180"}
  A_details: {"source": "F195", "lines": [115, 124], "field": "groups.A.rows", "data": "源码掩码 A的十行各自包含原案号、三列输入和九个带类型的输出。", "excerpt_sha256_short12": "9b22d9109fc2", "anchors": ["\"case_id\": \"D01\"", "\"case_id\": \"D10\"", "\"W86\":", "\"sense120_mask\":"], "body_link_labels": ["源码掩码 A的十行"], "target": "facts-and-boundaries.yaml#L115-L124"}
  A_summary: {"source": "F195", "lines": [125, 125], "field": "groups.A.summary", "data": "源码掩码 A从本组十行独立重数的八项合计。", "excerpt_sha256_short12": "20e668f268a6", "anchors": ["\"cases\": 10", "\"gate_closed\": 2", "\"sense_enabled_true\": 3"], "body_link_labels": ["源码掩码 A的八项合计"], "target": "facts-and-boundaries.yaml#L125"}
  A_method: {"source": "F195", "lines": [113, 113], "field": "groups.A.method", "data": "源码掩码 A独立重数所据的计算方法。", "excerpt_sha256_short12": "effbe5373447", "anchors": ["从合同十案取整数。逐函数按原位掩码、比较、短路或和 bool 转换计算，三个门位各从 W86 求。"], "body_link_labels": ["源码掩码 A的方法"], "target": "facts-and-boundaries.yaml#L113"}
  B_details: {"source": "F195", "lines": [131, 140], "field": "groups.B.rows", "data": "位真值 B的十行各自包含原案号、三列输入和九个带类型的输出。", "excerpt_sha256_short12": "9b22d9109fc2", "anchors": ["\"case_id\": \"D01\"", "\"case_id\": \"D10\"", "\"W86\":", "\"sense120_mask\":"], "body_link_labels": ["位真值 B的十行"], "target": "facts-and-boundaries.yaml#L131-L140"}
  B_summary: {"source": "F195", "lines": [141, 141], "field": "groups.B.summary", "data": "位真值 B从本组十行独立重数的八项合计。", "excerpt_sha256_short12": "20e668f268a6", "anchors": ["\"cases\": 10", "\"gate_closed\": 2", "\"sense_enabled_true\": 3"], "body_link_labels": ["位真值 B的八项合计"], "target": "facts-and-boundaries.yaml#L141"}
  B_method: {"source": "F195", "lines": [129, 129], "field": "groups.B.method", "data": "位真值 B独立重数所据的计算方法。", "excerpt_sha256_short12": "20893d1b385d", "anchors": ["重读合同十案。用整数除 2 的位次幂后取余 2 提取位 15、14、3、6。按 (0, 1, 1) 判日志相合，按决策次序投影两个比较，按第 6 位分别得 0 或 64 与布尔值。"], "body_link_labels": ["位真值 B的方法"], "target": "facts-and-boundaries.yaml#L129"}
  final_details: {"source": "F195", "lines": [147, 156], "field": "groups.final.rows", "data": "最终交付行的十行各自包含原案号、三列输入和九个带类型的输出。", "excerpt_sha256_short12": "9b22d9109fc2", "anchors": ["\"case_id\": \"D01\"", "\"case_id\": \"D10\"", "\"W86\":", "\"sense120_mask\":"], "body_link_labels": ["最终交付行的十行", "最终十案"], "target": "facts-and-boundaries.yaml#L147-L156"}
  final_summary: {"source": "F195", "lines": [157, 157], "field": "groups.final.summary", "data": "最终交付行从本组十行独立重数的八项合计。", "excerpt_sha256_short12": "20e668f268a6", "anchors": ["\"cases\": 10", "\"gate_closed\": 2", "\"sense_enabled_true\": 3"], "body_link_labels": ["十案最终八项合计", "最终交付行的八项合计"], "target": "facts-and-boundaries.yaml#L157"}
  final_method: {"source": "F195", "lines": [145, 145], "field": "groups.final.method", "data": "最终交付行独立重数所据的计算方法。", "excerpt_sha256_short12": "04597a39f35a", "anchors": ["保存经 A、B 逐类型对照相合的十案。以此组的完整十行重新扫描出口与三个布尔真值，得自己的八项合计。"], "body_link_labels": ["最终交付行的方法"], "target": "facts-and-boundaries.yaml#L145"}
  R194_02_verdict: {"source": "R", "lines": [259, 261], "field": "CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02", "data": "具名复核的 R194-02 原问题与判闭条件，要求从三组分别回到自己的八行。", "excerpt_sha256_short12": "aa7e8dbbb548", "anchors": ["R194-02 OPEN", "从主表每一组的补正入口"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["具名原裁定与判闭"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md#L259-L261"}
  R194_02_contract: {"source": "I", "lines": [1166, 1176], "field": "CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02", "data": "当前补正的三个目标、九字段类型、计数顺序及独立判闭条件。", "excerpt_sha256_short12": "a515142aea95", "anchors": ["R194-02", "8/3/2/3/2/5/5/3", "某一组缺明细或错连另一组"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["265 补正条款"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1166-L1176"}
  old_count_contract: {"source": "I194", "lines": [637, 638], "field": "194 九字段与三组重数", "data": "三整数、五布尔、完整 callee，三组独立八项重数及各自来源行。", "excerpt_sha256_short12": "039226ab4f32", "anchors": ["protocol_value", "事实件和主表保留三组实测合计及各自的来源行"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["原 264 九项与重数要求"], "target": "https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L637-L638"}
  old_group_headers: {"source": "F194", "lines": [461, 462], "field": "recount_order", "data": "旧重数的原八项顺序。", "excerpt_sha256_short12": "3657a15088fc", "anchors": ["cases", "atapi", "pio", "dma", "ncq", "data", "pio_callee", "dma_callee"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["原八项顺序"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L461-L462"}
  old_final_links: {"source": "P194", "lines": [583, 592], "field": "旧主表最终案行", "data": "旧主表逐案只连最终组的事实行，保留 P01 到 P08 原链接。", "excerpt_sha256_short12": "0db9d12c5cc4", "anchors": ["| P01 |", "| P08 |", "facts-and-boundaries.yaml#L452", "facts-and-boundaries.yaml#L459"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["旧最终表的逐案入口"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L583-L592"}
  old_manifest_route_links: {"source": "M194", "lines": [1292, 1292], "field": "旧索引原导航", "data": "原索引另有 A、B 的两处入口。", "excerpt_sha256_short12": "b86758831258", "anchors": ["#L432-L439", "#L443-L450"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["旧索引的 A、B 入口"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/MANIFEST.md#L1292"}
  old_A_header: {"source": "P194", "lines": [524, 527], "field": "旧主表 A 组头登记", "data": "旧 A 用途和目标行 463。", "excerpt_sha256_short12": "e167919b1223", "anchors": ["- 463", "源码位运算路 A"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["源码位运算 A的原头部"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L524-L527"}
  old_A_row: {"source": "P194", "lines": [601, 601], "field": "旧主表 A 组汇总", "data": "旧 A 汇总的原数字及字面相对链接。", "excerpt_sha256_short12": "7e9584c7ae9a", "anchors": ["facts-and-boundaries.yaml#L463", "| 8 | 3 | 2 | 3 | 2 | 5 | 5 | 3 |"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["源码位运算 A的原汇总行"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L601"}
  old_A_target: {"source": "F194", "lines": [463, 463], "field": "three_recounts.A", "data": "旧 A 链接实际只取得此处已经算好的八个整数。", "excerpt_sha256_short12": "8dc4b1805afd", "anchors": ["\"cases\": 8", "\"dma_callee\": 3"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["源码位运算 A的旧目标实际八项合计"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L463"}
  old_A_details: {"source": "F194", "lines": [432, 439], "field": "194 A 组逐案", "data": "旧 A 自身的八条物理行，含原案序、协议名及全部九项带类型的输出。", "excerpt_sha256_short12": "910bb0a70e5e", "anchors": ["\"case_id\": \"P01\"", "\"case_id\": \"P08\"", "\"protocol\":", "\"dma_mask\":", "\"callee\":"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["源码位运算 A P01–P08 九字段明细"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L432-L439"}
  old_B_header: {"source": "P194", "lines": [528, 531], "field": "旧主表 B 组头登记", "data": "旧 B 用途和目标行 464。", "excerpt_sha256_short12": "e2164eaf7dc5", "anchors": ["- 464", "成员集合路 B"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["成员集合 B的原头部"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L528-L531"}
  old_B_row: {"source": "P194", "lines": [602, 602], "field": "旧主表 B 组汇总", "data": "旧 B 汇总的原数字及字面相对链接。", "excerpt_sha256_short12": "fc78e3759172", "anchors": ["facts-and-boundaries.yaml#L464", "| 8 | 3 | 2 | 3 | 2 | 5 | 5 | 3 |"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["成员集合 B的原汇总行"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L602"}
  old_B_target: {"source": "F194", "lines": [464, 464], "field": "three_recounts.B", "data": "旧 B 链接实际只取得此处已经算好的八个整数。", "excerpt_sha256_short12": "8e9f0565291c", "anchors": ["\"cases\": 8", "\"dma_callee\": 3"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["成员集合 B的旧目标实际八项合计"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L464"}
  old_B_details: {"source": "F194", "lines": [443, 450], "field": "194 B 组逐案", "data": "旧 B 自身的八条物理行，含原案序、协议名及全部九项带类型的输出。", "excerpt_sha256_short12": "910bb0a70e5e", "anchors": ["\"case_id\": \"P01\"", "\"case_id\": \"P08\"", "\"protocol\":", "\"dma_mask\":", "\"callee\":"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["成员集合 B P01–P08 九字段明细"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L443-L450"}
  old_final_header: {"source": "P194", "lines": [532, 535], "field": "旧主表 final 组头登记", "data": "旧 final 用途和目标行 465。", "excerpt_sha256_short12": "ce0102600fc7", "anchors": ["- 465", "最终明细重数"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["最终交付行的原头部"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L532-L535"}
  old_final_row: {"source": "P194", "lines": [603, 603], "field": "旧主表 final 组汇总", "data": "旧 final 汇总的原数字及字面相对链接。", "excerpt_sha256_short12": "6fbe56c1fb7b", "anchors": ["facts-and-boundaries.yaml#L465", "| 8 | 3 | 2 | 3 | 2 | 5 | 5 | 3 |"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["最终交付行的原汇总行"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L603"}
  old_final_target: {"source": "F194", "lines": [465, 465], "field": "three_recounts.final", "data": "旧 final 链接实际只取得此处已经算好的八个整数。", "excerpt_sha256_short12": "9ada0a73a2e2", "anchors": ["\"cases\": 8", "\"dma_callee\": 3"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["最终交付行的旧目标实际八项合计"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L465"}
  old_final_details: {"source": "F194", "lines": [452, 459], "field": "194 final 组逐案", "data": "旧 final 自身的八条物理行，含原案序、协议名及全部九项带类型的输出。", "excerpt_sha256_short12": "910bb0a70e5e", "anchors": ["\"case_id\": \"P01\"", "\"case_id\": \"P08\"", "\"protocol\":", "\"dma_mask\":", "\"callee\":"], "qualified_ids": ["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"], "body_link_labels": ["最终交付行 P01–P08 九字段明细"], "target": "https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L452-L459"}
  U195_rule: {"source": "I", "lines": [1256, 1256], "field": "MyOS2:195:U195-01", "data": "新待证的全 ID、同一设备及时点、装入对象、消费与返回的重开条件。", "excerpt_sha256_short12": "bb930bf9baec", "anchors": ["MyOS2:195:U195-01", "W86/W119/W120", "装入对象", "返回"], "qualified_ids": ["MyOS2:195:U195-01"], "body_link_labels": ["U195-01 的重开条件"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1256"}
  model_pairings: {"source": "I", "lines": [1210, 1210], "field": "对照案", "data": "门位、左右操作数、交换输入、无关位和三个失配案的合同要求。", "excerpt_sha256_short12": "476d619c7792", "anchors": ["D01、D02、D08", "D03 与 D09", "D05、D06 和 D10"], "body_link_labels": ["合同对照案"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1210"}
  topic_scan: {"source": "I", "lines": [1212, 1212], "field": "查重版本、文件域和完整词口径", "data": "规定三个固定集合、限定文件后缀及每词每 LF 行的计数方式。", "excerpt_sha256_short12": "9cece7b183b9", "anchors": ["ata_id_has_read_log_dma_ext", "ata_id_has_sense_reporting", "ata_id_sense_reporting_enabled", "818/3/0", "596/389/186", "205 份 C 源、632 份头文件"], "body_link_labels": ["固定集合及词界"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1212"}
  adjacent_193: {"source": "I193", "lines": [594, 598], "field": "刷新与 W86 位 10", "data": "193 的四个刷新布尔返回、配置题域和 W86 位 10 的对照。", "excerpt_sha256_short12": "c8bb9b509b4e", "anchors": ["normal_support", "W86 第 10 位"], "body_link_labels": ["193 刷新和 W86 第 10 位"], "target": "https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L594-L598"}
  adjacent_194: {"source": "I194", "lines": [624, 638], "field": "194 具名协议分类题域", "data": "194 的协议名、位分类和具名分派，不同于本批三个 IDENTIFY 判断。", "excerpt_sha256_short12": "e878ac6dd215", "anchors": ["ATA_PROT_NODATA", "protocol_value", "callee"], "body_link_labels": ["194 具名协议分类"], "target": "https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L624-L638"}
  input_D01: {"source": "I", "lines": [1184, 1184], "field": "D01", "data": "D01 的原三字依次为 0000、4048、4048。", "excerpt_sha256_short12": "47fea6354e28", "anchors": ["| D01 |", "0000", "4048", "4048"], "body_link_labels": ["D01 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1184"}
  final_D01: {"source": "F195", "lines": [147, 147], "field": "groups.final.rows/D01", "data": "最终 D01 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "997b86728999", "anchors": ["\"case_id\": \"D01\"", "\"log_exit\": \"GATE_CLOSED\""], "body_link_labels": ["D01 最终九字段", "D01 最终值"], "target": "facts-and-boundaries.yaml#L147"}
  input_D02: {"source": "I", "lines": [1185, 1185], "field": "D02", "data": "D02 的原三字依次为 8000、4048、4048。", "excerpt_sha256_short12": "9b9973054852", "anchors": ["| D02 |", "8000", "4048", "4048"], "body_link_labels": ["D02 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1185"}
  final_D02: {"source": "F195", "lines": [148, 148], "field": "groups.final.rows/D02", "data": "最终 D02 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "32ef8639d00e", "anchors": ["\"case_id\": \"D02\"", "\"log_exit\": \"HIT_119\""], "body_link_labels": ["D02 最终九字段", "D02 最终值"], "target": "facts-and-boundaries.yaml#L148"}
  input_D03: {"source": "I", "lines": [1186, 1186], "field": "D03", "data": "D03 的原三字依次为 8000、4008、0000。", "excerpt_sha256_short12": "934a9b353132", "anchors": ["| D03 |", "8000", "4008", "0000"], "body_link_labels": ["D03 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1186"}
  final_D03: {"source": "F195", "lines": [149, 149], "field": "groups.final.rows/D03", "data": "最终 D03 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "47909328f3b4", "anchors": ["\"case_id\": \"D03\"", "\"log_exit\": \"HIT_119\""], "body_link_labels": ["D03 最终九字段", "D03 最终值", "D03 最终值"], "target": "facts-and-boundaries.yaml#L149"}
  input_D04: {"source": "I", "lines": [1187, 1187], "field": "D04", "data": "D04 的原三字依次为 8000、0000、4008。", "excerpt_sha256_short12": "b5b19563c17b", "anchors": ["| D04 |", "8000", "0000", "4008"], "body_link_labels": ["D04 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1187"}
  final_D04: {"source": "F195", "lines": [150, 150], "field": "groups.final.rows/D04", "data": "最终 D04 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "ef25ed573241", "anchors": ["\"case_id\": \"D04\"", "\"log_exit\": \"HIT_120\""], "body_link_labels": ["D04 最终九字段", "D04 最终值"], "target": "facts-and-boundaries.yaml#L150"}
  input_D05: {"source": "I", "lines": [1188, 1188], "field": "D05", "data": "D05 的原三字依次为 8000、C048、0040。", "excerpt_sha256_short12": "19d7cddc9f4c", "anchors": ["| D05 |", "8000", "C048", "0040"], "body_link_labels": ["D05 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1188"}
  final_D05: {"source": "F195", "lines": [151, 151], "field": "groups.final.rows/D05", "data": "最终 D05 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "ad1814d793a2", "anchors": ["\"case_id\": \"D05\"", "\"log_exit\": \"NO_HIT\""], "body_link_labels": ["D05 最终九字段", "D05 最终值"], "target": "facts-and-boundaries.yaml#L151"}
  input_D06: {"source": "I", "lines": [1189, 1189], "field": "D06", "data": "D06 的原三字依次为 8000、0008、4040。", "excerpt_sha256_short12": "d710939fbdd5", "anchors": ["| D06 |", "8000", "0008", "4040"], "body_link_labels": ["D06 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1189"}
  final_D06: {"source": "F195", "lines": [152, 152], "field": "groups.final.rows/D06", "data": "最终 D06 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "e4a166d49553", "anchors": ["\"case_id\": \"D06\"", "\"log_exit\": \"NO_HIT\""], "body_link_labels": ["D06 最终九字段", "D06 最终值", "D06 最终值"], "target": "facts-and-boundaries.yaml#L152"}
  input_D07: {"source": "I", "lines": [1190, 1190], "field": "D07", "data": "D07 的原三字依次为 8000、4040、0008。", "excerpt_sha256_short12": "7d4a7279c46b", "anchors": ["| D07 |", "8000", "4040", "0008"], "body_link_labels": ["D07 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1190"}
  final_D07: {"source": "F195", "lines": [153, 153], "field": "groups.final.rows/D07", "data": "最终 D07 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "904d2c48a241", "anchors": ["\"case_id\": \"D07\"", "\"log_exit\": \"NO_HIT\""], "body_link_labels": ["D07 最终九字段", "D07 最终值"], "target": "facts-and-boundaries.yaml#L153"}
  input_D08: {"source": "I", "lines": [1191, 1191], "field": "D08", "data": "D08 的原三字依次为 7FFF、4048、4048。", "excerpt_sha256_short12": "32b2f5653012", "anchors": ["| D08 |", "7FFF", "4048", "4048"], "body_link_labels": ["D08 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1191"}
  final_D08: {"source": "F195", "lines": [154, 154], "field": "groups.final.rows/D08", "data": "最终 D08 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "3f4f2681642a", "anchors": ["\"case_id\": \"D08\"", "\"log_exit\": \"GATE_CLOSED\""], "body_link_labels": ["D08 最终九字段", "D08 最终值"], "target": "facts-and-boundaries.yaml#L154"}
  input_D09: {"source": "I", "lines": [1192, 1192], "field": "D09", "data": "D09 的原三字依次为 FFFF、7FBF、3FB7。", "excerpt_sha256_short12": "f03b355033a8", "anchors": ["| D09 |", "FFFF", "7FBF", "3FB7"], "body_link_labels": ["D09 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1192"}
  final_D09: {"source": "F195", "lines": [155, 155], "field": "groups.final.rows/D09", "data": "最终 D09 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "b086f9b24d90", "anchors": ["\"case_id\": \"D09\"", "\"log_exit\": \"HIT_119\""], "body_link_labels": ["D09 最终九字段", "D09 最终值"], "target": "facts-and-boundaries.yaml#L155"}
  input_D10: {"source": "I", "lines": [1193, 1193], "field": "D10", "data": "D10 的原三字依次为 8000、4000、0000。", "excerpt_sha256_short12": "bceece65b1bd", "anchors": ["| D10 |", "8000", "4000", "0000"], "body_link_labels": ["D10 题值"], "target": "https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1193"}
  final_D10: {"source": "F195", "lines": [156, 156], "field": "groups.final.rows/D10", "data": "最终 D10 原三字和九字段的普通值与类型。", "excerpt_sha256_short12": "a03df25053fb", "anchors": ["\"case_id\": \"D10\"", "\"log_exit\": \"NO_HIT\""], "body_link_labels": ["D10 最终九字段", "D10 最终值"], "target": "facts-and-boundaries.yaml#L156"}
R194_02_summaries:
  qualified_id: CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02
  status: OPEN
  author_disposition: CORRECTED_AWAITING_INDEPENDENT_REVIEW
  original_output_fields:
  - protocol_value
  - dma_mask
  - data_mask
  - atapi
  - pio
  - dma
  - ncq
  - data
  - callee
  original_summary_order:
  - cases
  - atapi
  - pio
  - dma
  - ncq
  - data
  - pio_callee
  - dma_callee
  groups:
    A:
      header:
        source_use: old_A_header
        lines:
        - 524
        - 527
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L524-L527
      row:
        source_use: old_A_row
        lines:
        - 601
        - 601
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L601
      target:
        source_use: old_A_target
        lines:
        - 463
        - 463
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L463
      details:
        source_use: old_A_details
        lines:
        - 432
        - 439
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L432-L439
      old_original_href: facts-and-boundaries.yaml#L463
      recount:
        cases: 8
        atapi: 3
        pio: 2
        dma: 3
        ncq: 2
        data: 5
        pio_callee: 5
        dma_callee: 3
      recount_case_ids:
        cases:
        - P01
        - P02
        - P03
        - P04
        - P05
        - P06
        - P07
        - P08
        atapi:
        - P06
        - P07
        - P08
        pio:
        - P02
        - P07
        dma:
        - P03
        - P05
        - P08
        ncq:
        - P04
        - P05
        data:
        - P02
        - P03
        - P05
        - P07
        - P08
        pio_callee:
        - P01
        - P02
        - P04
        - P06
        - P07
        dma_callee:
        - P03
        - P05
        - P08
    B:
      header:
        source_use: old_B_header
        lines:
        - 528
        - 531
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L528-L531
      row:
        source_use: old_B_row
        lines:
        - 602
        - 602
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L602
      target:
        source_use: old_B_target
        lines:
        - 464
        - 464
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L464
      details:
        source_use: old_B_details
        lines:
        - 443
        - 450
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L443-L450
      old_original_href: facts-and-boundaries.yaml#L464
      recount:
        cases: 8
        atapi: 3
        pio: 2
        dma: 3
        ncq: 2
        data: 5
        pio_callee: 5
        dma_callee: 3
      recount_case_ids:
        cases:
        - P01
        - P02
        - P03
        - P04
        - P05
        - P06
        - P07
        - P08
        atapi:
        - P06
        - P07
        - P08
        pio:
        - P02
        - P07
        dma:
        - P03
        - P05
        - P08
        ncq:
        - P04
        - P05
        data:
        - P02
        - P03
        - P05
        - P07
        - P08
        pio_callee:
        - P01
        - P02
        - P04
        - P06
        - P07
        dma_callee:
        - P03
        - P05
        - P08
    final:
      header:
        source_use: old_final_header
        lines:
        - 532
        - 535
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L532-L535
      row:
        source_use: old_final_row
        lines:
        - 603
        - 603
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L603
      target:
        source_use: old_final_target
        lines:
        - 465
        - 465
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L465
      details:
        source_use: old_final_details
        lines:
        - 452
        - 459
        target: https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L452-L459
      old_original_href: facts-and-boundaries.yaml#L465
      recount:
        cases: 8
        atapi: 3
        pio: 2
        dma: 3
        ncq: 2
        data: 5
        pio_callee: 5
        dma_callee: 3
      recount_case_ids:
        cases:
        - P01
        - P02
        - P03
        - P04
        - P05
        - P06
        - P07
        - P08
        atapi:
        - P06
        - P07
        - P08
        pio:
        - P02
        - P07
        dma:
        - P03
        - P05
        - P08
        ncq:
        - P04
        - P05
        data:
        - P02
        - P03
        - P05
        - P07
        - P08
        pio_callee:
        - P01
        - P02
        - P04
        - P06
        - P07
        dma_callee:
        - P03
        - P05
        - P08
fixed_term_scan:
  lead_history:
    commit_short12: 9fd9d54f51f3
    scope: agent-workspace/lead/MYOS2-LEAD-002/
    suffix_counts:
      .md: 818
      .yaml: 3
      .dot: 0
    line_counts:
      ata_id_has_read_log_dma_ext: 0
      ata_id_has_sense_reporting: 0
      ata_id_sense_reporting_enabled: 0
    hits: []
  exec_history:
    commit_short12: 1c334a46913b
    scope: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/
    suffix_counts:
      .md: 596
      .yaml: 389
      .dot: 186
    line_counts:
      ata_id_has_read_log_dma_ext: 0
      ata_id_has_sense_reporting: 0
      ata_id_sense_reporting_enabled: 0
    hits: []
  source_time:
    commit_short12: a039d9803ade
    scope: mykernel/
    suffix_counts:
      .c: 205
      .h: 632
    line_counts:
      ata_id_has_read_log_dma_ext: 1
      ata_id_has_sense_reporting: 1
      ata_id_sense_reporting_enabled: 1
    hits:
    - term: ata_id_has_read_log_dma_ext
      path: mykernel/include/linux/drivers/ata.h
      line: 740
      kind: definition_signature
    - term: ata_id_has_sense_reporting
      path: mykernel/include/linux/drivers/ata.h
      line: 756
      kind: definition_signature
    - term: ata_id_sense_reporting_enabled
      path: mykernel/include/linux/drivers/ata.h
      line: 762
      kind: definition_signature
---

# ATA IDENTIFY 的日志读取与 sense reporting

在合同十案中，日志能力为真 4 案，sense reporting 支持与启用各为真 3 案。日志由 W86 的第 15 位开门，先比较 W119，只有左式为假才比较 W120。两个 sense 函数各自判门，再分别读取 W119、W120 的第 6 位。 [日志判断的完整定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L740-L754) · [sense 支持定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) · [sense 启用定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) · [十案最终八项合计](facts-and-boundaries.yaml#L157)

## 输入与求值

每案使用 256 个无符号 16 位普通字，未列的字补零。列中十六进制值保留大写四位。三个函数都取 `const u16 *` 并返回 `bool`。 [合同输入域](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1180) · [256 字枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39) · [u16 内核别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17) · [__u16 的 unsigned short 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L23-L24) · [bool 的 _Bool 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46)

W86、W119、W120 的字号分别由三个枚举项给出。日志比较择取第 15、14、3 位，要求位组合为 (0, 1, 1)。sense 取各自第 6 位的整数掩码 0 或 64，再转布尔。早退或短路导致未取数的列写 `null`。 [W86 枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77) · [W119 枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [W120 枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) · [日志守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L740-L743) · [掩码比较、短路或及真返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [日志末尾假返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L753) · [九字段和合计类型](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1195-L1208)

## 十案最终输入和输出

| 案 | W86 | W119 | W120 | gate | log_w119 | log_w120 | log_return | sense119_mask | sense_supported | sense120_mask | sense_enabled | log_exit | 取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D01 | `0000` | `4048` | `4048` | false | null | null | false | null | false | null | false | `GATE_CLOSED` | [D01 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1184) · [D01 最终九字段](facts-and-boundaries.yaml#L147) |
| D02 | `8000` | `4048` | `4048` | true | true | null | true | 64 | true | 64 | true | `HIT_119` | [D02 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1185) · [D02 最终九字段](facts-and-boundaries.yaml#L148) |
| D03 | `8000` | `4008` | `0000` | true | true | null | true | 0 | false | 0 | false | `HIT_119` | [D03 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1186) · [D03 最终九字段](facts-and-boundaries.yaml#L149) |
| D04 | `8000` | `0000` | `4008` | true | false | true | true | 0 | false | 0 | false | `HIT_120` | [D04 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1187) · [D04 最终九字段](facts-and-boundaries.yaml#L150) |
| D05 | `8000` | `C048` | `0040` | true | false | false | false | 64 | true | 64 | true | `NO_HIT` | [D05 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1188) · [D05 最终九字段](facts-and-boundaries.yaml#L151) |
| D06 | `8000` | `0008` | `4040` | true | false | false | false | 0 | false | 64 | true | `NO_HIT` | [D06 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1189) · [D06 最终九字段](facts-and-boundaries.yaml#L152) |
| D07 | `8000` | `4040` | `0008` | true | false | false | false | 64 | true | 0 | false | `NO_HIT` | [D07 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1190) · [D07 最终九字段](facts-and-boundaries.yaml#L153) |
| D08 | `7FFF` | `4048` | `4048` | false | null | null | false | null | false | null | false | `GATE_CLOSED` | [D08 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1191) · [D08 最终九字段](facts-and-boundaries.yaml#L154) |
| D09 | `FFFF` | `7FBF` | `3FB7` | true | true | null | true | 0 | false | 0 | false | `HIT_119` | [D09 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1192) · [D09 最终九字段](facts-and-boundaries.yaml#L155) |
| D10 | `8000` | `4000` | `0000` | true | false | false | false | 0 | false | 0 | false | `NO_HIT` | [D10 题值](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1193) · [D10 最终九字段](facts-and-boundaries.yaml#L156) |

## 三组汇总

路 A 使用源码掩码。路 B 重读题值并以整除和余数提取各位，独立按真值顺序投影。90 项结果逐类型相合。每组以自己的十行数四个出口和三个布尔真数。每组的四个出口共 10 案，两个命中出口共 4 案。

| 组 | cases | gate_closed | hit119 | hit120 | no_hit | log_true | sense_supported_true | sense_enabled_true | 本组输入与九项输出 | 本组合计 | 本组复算方法 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 源码掩码 A | 10 | 2 | 3 | 1 | 4 | 4 | 3 | 3 | [源码掩码 A的十行](facts-and-boundaries.yaml#L115-L124) | [源码掩码 A的八项合计](facts-and-boundaries.yaml#L125) | [源码掩码 A的方法](facts-and-boundaries.yaml#L113) |
| 位真值 B | 10 | 2 | 3 | 1 | 4 | 4 | 3 | 3 | [位真值 B的十行](facts-and-boundaries.yaml#L131-L140) | [位真值 B的八项合计](facts-and-boundaries.yaml#L141) | [位真值 B的方法](facts-and-boundaries.yaml#L129) |
| 最终交付行 | 10 | 2 | 3 | 1 | 4 | 4 | 3 | 3 | [最终交付行的十行](facts-and-boundaries.yaml#L147-L156) | [最终交付行的八项合计](facts-and-boundaries.yaml#L157) | [最终交付行的方法](facts-and-boundaries.yaml#L145) |

## 成对输入与失配原因

各案的比较顺序见源码守卫、短路或及两个独立 sense 取数。 [合同对照案](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1210) · [最终十案](facts-and-boundaries.yaml#L147-L156) · [日志掩码比较](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [支持判断](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) · [启用判断](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766)

- D01、D02、D08 的 W119、W120 都是 4048。D01 与 D08 的 W86 第 15 位均为零，即使 D08 的低位全为一，三个函数也各自早退。D02 由 W86 第 15 位开门，日志 W119 命中并跳过 W120。独立的启用函数仍读 W120，第 6 位掩码为 64，返回真。 [D01 最终值](facts-and-boundaries.yaml#L147) · [D02 最终值](facts-and-boundaries.yaml#L148) · [D08 最终值](facts-and-boundaries.yaml#L154)
- D03、D04 交换 4008 与 0000，日志命中侧由 W119 变为 W120，两个 sense 结果均为假。 [D03 最终值](facts-and-boundaries.yaml#L149) · [D04 最终值](facts-and-boundaries.yaml#L150)
- D06、D07 交换 0008 与 4040。两案日志都失配。D06 的支持／启用为假／真，D07 为真／假。 [D06 最终值](facts-and-boundaries.yaml#L152) · [D07 最终值](facts-and-boundaries.yaml#L153)
- D03 与 D09 的 W86 第 15 位均为一。两个扩展字的第 15、14、3、6 位分别相同，改变其余位后，九项输出完全相同。 [D03 最终值](facts-and-boundaries.yaml#L149) · [D09 最终值](facts-and-boundaries.yaml#L155)
- D05 的 C048 在 W119 令第 15 位为一，掩码为 C008。W120 的 0040 少第 14、3 位，掩码为 0000。两个 sense 分别从各自的第 6 位得到掩码 64 和真。 [D05 最终值](facts-and-boundaries.yaml#L151)
- D06 的 W119 缺第 14 位，掩码为 0008。W120 缺第 3 位，掩码为 4000。sense 分别从第 6 位得到 0 和 64、假和真。 [D06 最终值](facts-and-boundaries.yaml#L152)
- D10 的 W119 缺第 3 位，掩码为 4000。W120 缺第 14、3 位，掩码为 0000。各自第 6 位为零，两个 sense 掩码均为整数 0，两个返回均为布尔假。 [D10 最终值](facts-and-boundaries.yaml#L156)

## R194-02 三组历史补正

`CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02` 保持 OPEN，作者补正为 `CORRECTED_AWAITING_INDEPENDENT_REVIEW`。下列每行给出旧主表头、旧主表汇总、其原相对目标及本组八行。可以直接从每行取得这一组的案号、协议名、三整数、五布尔和完整 callee。 [具名原裁定与判闭](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md#L259-L261) · [265 补正条款](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1166-L1176) · [原 264 九项与重数要求](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L637-L638) · [原八项顺序](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L461-L462)

| 旧组 | 旧主表头及原汇总 | 原相对目标及其实际合计 | 本组八案九字段 | 本组重数 |
| --- | --- | --- | --- | --- |
| 源码位运算 A | [源码位运算 A的原头部](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L524-L527) · [源码位运算 A的原汇总行](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L601) | `facts-and-boundaries.yaml#L463` · [源码位运算 A的旧目标实际八项合计](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L463) | [源码位运算 A P01–P08 九字段明细](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L432-L439) | 8/3/2/3/2/5/5/3 |
| 成员集合 B | [成员集合 B的原头部](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L528-L531) · [成员集合 B的原汇总行](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L602) | `facts-and-boundaries.yaml#L464` · [成员集合 B的旧目标实际八项合计](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L464) | [成员集合 B P01–P08 九字段明细](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L443-L450) | 8/3/2/3/2/5/5/3 |
| 最终交付行 | [最终交付行的原头部](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L532-L535) · [最终交付行的原汇总行](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L603) | `facts-and-boundaries.yaml#L465` · [最终交付行的旧目标实际八项合计](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L465) | [最终交付行 P01–P08 九字段明细](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L452-L459) | 8/3/2/3/2/5/5/3 |

八项依次为总案数、ATAPI、PIO、DMA、NCQ、数据为真数、完整 PIO 被调名数、完整 DMA 被调名数。每组分别从上表自己的八行重数，与该组旧主表和旧事实件合计八值相合。原汇总只到合计行，旧主表最终逐案另有入口，A 与 B 当时另列于索引。 [旧最终表的逐案入口](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L583-L592) · [旧索引的 A、B 入口](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/MANIFEST.md#L1292)

| 组 | cases | atapi | pio | dma | ncq | data | pio_callee | dma_callee |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 源码位运算 A | P01/P02/P03/P04/P05/P06/P07/P08 | P06/P07/P08 | P02/P07 | P03/P05/P08 | P04/P05 | P02/P03/P05/P07/P08 | P01/P02/P04/P06/P07 | P03/P05/P08 |
| 成员集合 B | P01/P02/P03/P04/P05/P06/P07/P08 | P06/P07/P08 | P02/P07 | P03/P05/P08 | P04/P05 | P02/P03/P05/P07/P08 | P01/P02/P04/P06/P07 | P03/P05/P08 |
| 最终交付行 | P01/P02/P03/P04/P05/P06/P07/P08 | P06/P07/P08 | P02/P07 | P03/P05/P08 | P04/P05 | P02/P03/P05/P07/P08 | P01/P02/P04/P06/P07 | P03/P05/P08 |

具名独审从三行各自取回八条物理行及九字段，保存三组案序、类型与重数，逐项对照旧事实合计和旧主表原链接实际目标。任何组缺行或连到别组，R194-02 仍为 OPEN。

## 固定范围与未证事项

用大小写敏感的完整 ASCII 标识符按 LF 行复查，左右界为字母、数字、下划线之外或行界。每词每行最多计一次。按日志、支持、启用的函数名顺序，lead 历史目录和 exec 旧结果均为 0/0/0，time 的 C 源和头文件为 1/1/1，三个命中分别是定义签名。 [固定集合及词界](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1212) · [193 刷新和 W86 第 10 位](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L594-L598) · [194 具名协议分类](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L624-L638)

结果用于这十份题给 IDENTIFY 普通值。实际设备使用留在 `MyOS2:195:U195-01`。该项重开需要同一设备与时点的原始 IDENTIFY 字、对应固定源码的装入对象、该次相关函数消费和返回的可追溯既有记录。 [U195-01 的重开条件](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1256)

固定文本、原始字节与普通值。完整本地 P9、项目程序与脚本、预处理、编译、链接、Graphviz、VM、真实设备 I/O、安全测试、项目运行均为 NOT_RUN。
