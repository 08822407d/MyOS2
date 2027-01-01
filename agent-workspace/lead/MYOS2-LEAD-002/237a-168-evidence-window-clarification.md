---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: bounded_task_contract_evidence_window_clarification
parent_contract: 237-kernel-print-hex-dump-wrapper-contract.md
conversation_display_name: "MYOS2-A-C13 内核分析主线续建"
date: 2026-11-30
date_timezone: Asia/Shanghai
produced_by: "GPT-6 Astra Pro（系统身份；实际后台/effort未独立认证）"
base_snapshot: "agent/MYOS2-LEAD-002（分支名）"
parent_short12: 679bc1faaf4d
phase: 2
status: TASK_CLARIFICATION_PUBLISHED
scope_change: false
technical_case_change: false
formal_P2_P6_windows: 12
ordinary_source_locators: 7
owner_decisions_requested_now: []
---

# 237a号补充｜第168批P2/P6证据窗口分类澄清

## 1. 原合同保持

237号合同的19个源位置、5个场景12行、GIVEN、技术范围、六件结果目录、执行席C12d／EXEC-31、原执行分支和停止条件均保持。原合同不覆盖、不改写；本文件是随原合同共同读取的窄范围澄清。

## 2. P2正式窗口与普通定位分账

MyOS2 tasks/00-gpt-task-protocol-v2.md P2要求每条[VERIFIED]引用包含路径、函数名/宏名/唯一标识符、逐字1–5行，并且引文必须在该符号定义体内部（协议列明函数体、宏定义、结构体定义）。据此，将237 §6的19处固定材料分类如下：

| 类别 | ID | 数量 | 处理 |
|---|---|---:|---|
| P2正式定义体窗口 | E001–E007 | 7 | print_hex_dump函数体，计入P6 |
| P2正式定义体窗口 | E010–E012 | 3 | __cmp、__cmp_once、min宏定义，计入P6 |
| P2正式定义体窗口 | E013 | 1 | EXPORT_SYMBOL宏定义，计入P6 |
| P2正式定义体窗口 | E019 | 1 | hex_dump_to_buffer函数体，计入P6 |
| 普通定位引用 | E008 | 1 | DUMP_PREFIX枚举声明；保留定位和原文，不计P6 |
| 普通定位引用 | E009 | 1 | printk函数原型声明；不是函数定义体，不计P6 |
| 普通定位引用 | E014–E018 | 5 | CMAKE_C_FLAGS的CMake赋值片段；保留配置定位，不计P6 |

因此本批固定输入为**19处源材料 = 12个P2/P6正式窗口 + 7个普通定位引用**。执行者仍需逐一读取19处材料；普通定位引用应在evidence.md单列路径、物理行、逐字片段和用途，但不得用[VERIFIED]标签伪装为正式P2窗口，不得计入self_check.quotes_reconfirmed或P6正式窗数。

## 3. 不变事项

- 三个技术专题、5场景12行、GIVEN和预期linelen/remaining序列不变。
- 仍分析print_hex_dump外层分行、固定linebuf、prefix分支、printk调用/格式/实参、声明/导出及类型差异。
- 仍新增原六件到237指定目录，原执行者C12d／EXEC-31、原执行分支及PR17不变。
- 原167六件、167主审、C12d接续记录、所有历史评论冻结。
- 不执行项目代码、脚本、预处理、编译、链接、Graphviz、QEMU、实机或真实I/O。
- 实际G04通过后STOP_WRITING，不自行进入169；交C13主线Pro独立验收。

此补充不新增批次、不改变C12历史计数，也不增加C13计数。
