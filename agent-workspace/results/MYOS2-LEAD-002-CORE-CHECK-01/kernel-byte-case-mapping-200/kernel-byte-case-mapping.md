---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-BYTE-CASE-MAPPING-200"
record_type: "byte_case_mapping_report"
evidence_class: "固定源码、普通值模型、已发表历史字节和本席实读凭据"
status: "final"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-60"
author_task_id: "01a27523-af3f-7ed1-b8b8-14e800af2e46"
produced_by: "gpt-6.2-sol"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
publication_assignment: "MYOS2-A-X15"
coordinator_task_id: "01a26a95-55c4-74d2-9dcc-b5e70c61629d"
coordinator_model_per_owner: "gpt-6.3-astra / ultra"
date: "2026-12-14"
date_timezone: "Asia/Shanghai"
phase: 2
base_snapshot: "time（分支名）"
source_pin_short12: "a039d9803ade"
release_contract_short12: "42ee771ca3c9"
exec_parent_short12: "e0e958f2f59d"
historical_source_master_short12: "e8e60cd19540"
direct_master_short12: "265f8a5a04cd"
publication_status: "FROZEN_AUTHOR_CANDIDATE_PENDING_X15"
independent_review: "PENDING"
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","round-200/dispatches/author.json","facts-and-boundaries.yaml","mykernel/include/linux/kernel/ctype.h","mykernel/lib/ctype.c","mykernel/include/linux/lib/string_helpers.h","mykernel/include/linux/kernel/bits.h","evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/kernel-ata-cache-settings.md","agent-workspace/lead/MYOS2-LEAD-002/269-kernel-ata-cache-settings-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/facts-and-boundaries.yaml"]
open_questions: ["R199-01 至 R199-05 已提供逐项补正，等待第 200 批独审具名裁定。","MyOS2:200:U200-01 对应已装入对象、分类表、调用和观察值，技术证据继续待补。"]
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
project_programs_and_scripts: "NOT_RUN"
preprocessing: "NOT_RUN"
compilation_and_link: "NOT_RUN"
graphviz: "NOT_RUN"
VM: "NOT_RUN"
device_IO: "NOT_RUN"
security_tests: "NOT_RUN"
scope_and_identity: {"contract":{"source":"C270","lines":[19,25],"sha256_short12":"0bd6f1ec3218"},"work_order":{"source":"ORDER","lines":[604,610],"sha256_short12":"c64f72951170"},"assigned_author":{"source":"DISPATCH200","lines":[2,17],"sha256_short12":"5cf60129fc85"}}
source_versions:
  C270: {"path":"agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md","class":"fixed_git_blob","bytes":59431,"LF":359,"sha256_short12":"d46c0d78c55d","commit_short12":"42ee771ca3c9","git_blob_short12":"afa611779a12","identity":[{"purpose":"设计、配置和发表","lines":[7,16],"sha256_short12":"807a600db09f","fields":["authored_by: MYOS2-LEAD-002-CODEX-DESIGN-200","designer_task_id: 01a27513-69ed-7440-a0ce-dc4f59e1a077","produced_by: gpt-6.2-astra","client_model: gpt-6.2-astra","client_reasoning_effort: max","model_per_owner: gpt-6.2-astra / max","backend_attestation: UNATTESTED","publication_assignment: MYOS2-A-X15","coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d","coordinator_model_per_owner: gpt-6.3-astra / ultra"]}]}
  ORDER: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","class":"fixed_git_blob","bytes":90690,"LF":610,"sha256_short12":"199d80aca4e3","commit_short12":"42ee771ca3c9","git_blob_short12":"ddc6117ded77","identity":[{"purpose":"原模型及 Owner 来源","lines":[6,8],"sha256_short12":"688d9a090834","fields":["produced_by: \"newest gpt6\"","model_per_owner: gpt6","produced_by_source: \"Owner 2026-09-07 告知的网页端模型显示名，见 §12 第 1 条；不是本会话直接读取客户端界面。\""]},{"purpose":"原起草","lines":[30,30],"sha256_short12":"d0d3542ddcd7","fields":["drafted_by: MYOS2-LEAD-001（本地 Claude Code 主导会话，claude-fable-5.1@claude-code-vscode，2026-09-07）"]},{"purpose":"第31条起草与发表","lines":[610,610],"sha256_short12":"66944dd5601e","fields":["本条由 X14 的临时流程设计子任务（gpt-6.2-astra／Max）起草，X14 核对 Owner 原话和两席归档回执后发表。[五批暂停及 174 合同](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7308086235)"]}]}
  DISPATCH200: {"path":"round-200/dispatches/author.json","class":"local_receipt","bytes":641,"LF":17,"sha256_short12":"233ea7369e2c","identity":[{"purpose":"当前作者绑定与可见客户端配置","lines":[2,7],"sha256_short12":"7089cd255954","fields":["  \"task_id\": \"01a27523-af3f-7ed1-b8b8-14e800af2e46\",","  \"agent_path\": \"/root/author_200\",","  \"model\": \"gpt-6.2-sol\",","  \"effort\": \"max\",","  \"thread_parent\": \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\",","  \"spawn_edge_status\": \"open\","]},{"purpose":"角色、范围及后台认证","lines":[12,16],"sha256_short12":"a9ae57af4507","fields":["  \"canonical\": \"MYOS2-LEAD-002-CODEX-EXEC-60\",","  \"batch\": 200,","  \"followup_id\": \"CORE-KERNEL-BYTE-CASE-MAPPING-200\",","  \"backend_attestation\": \"UNATTESTED\",","  \"marker\": \"MYOS2-LEAD-002-CODEX-EXEC-60 / CORE-KERNEL-BYTE-CASE-MAPPING-200 / FORMAL_DELIVERY\""]}]}
  FACT: {"path":"facts-and-boundaries.yaml","class":"same_batch_frozen_author_bytes_pending_publication","bytes":297396,"LF":1184,"sha256_short12":"b8e75a2f1d6c","git_blob_short12":"dd25840500d2","publication_commit":"PENDING_X15","identity":[{"purpose":"当前作者、实例、可见客户端配置与 X15 发表责任","lines":[8,17],"sha256_short12":"f14155bc42cb","fields":["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-60\"","author_task_id: \"01a27523-af3f-7ed1-b8b8-14e800af2e46\"","produced_by: \"gpt-6.2-sol\"","client_model: \"gpt-6.2-sol\"","client_reasoning_effort: \"max\"","model_per_owner: \"gpt-6.2-sol / max\"","backend_attestation: \"UNATTESTED\"","publication_assignment: \"MYOS2-A-X15\"","coordinator_task_id: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\"","coordinator_model_per_owner: \"gpt-6.3-astra / ultra\""]}]}
  H: {"path":"mykernel/include/linux/kernel/ctype.h","class":"fixed_git_blob","bytes":1990,"LF":77,"sha256_short12":"378d9d2301fc","commit_short12":"a039d9803ade","git_blob_short12":"52d748164a42","identity":[{"purpose":"文件许可和保护宏，原头无个人署名","lines":[1,3],"sha256_short12":"22cce77bcc4f","fields":["/* SPDX-License-Identifier: GPL-2.0 */","#ifndef _LINUX_CTYPE_H","#define _LINUX_CTYPE_H"]}]}
  TAB: {"path":"mykernel/lib/ctype.c","class":"fixed_git_blob","bytes":1392,"LF":35,"sha256_short12":"7e61eafaad23","commit_short12":"a039d9803ade","git_blob_short12":"cc61818186e2","identity":[{"purpose":"文件许可、原路径和 Linus Torvalds 版权","lines":[1,6],"sha256_short12":"09238f390949","fields":["// SPDX-License-Identifier: GPL-2.0","/*"," *  linux/lib/ctype.c"," *"," *  Copyright (C) 1991, 1992  Linus Torvalds"," */"]}]}
  STR: {"path":"mykernel/include/linux/lib/string_helpers.h","class":"fixed_git_blob","bytes":3681,"LF":141,"sha256_short12":"15050fe0cfb0","commit_short12":"a039d9803ade","git_blob_short12":"a10a8655652a","identity":[{"purpose":"文件许可和保护宏，原头无个人署名","lines":[1,3],"sha256_short12":"65b1a9b19a1f","fields":["/* SPDX-License-Identifier: GPL-2.0 */","#ifndef _LINUX_STRING_HELPERS_H_","#define _LINUX_STRING_HELPERS_H_"]}]}
  BITS: {"path":"mykernel/include/linux/kernel/bits.h","class":"fixed_git_blob","bytes":1706,"LF":53,"sha256_short12":"789a0156b9f9","commit_short12":"a039d9803ade","git_blob_short12":"cd48aca4a178","identity":[{"purpose":"文件许可和保护宏","lines":[1,3],"sha256_short12":"420008b8266a","fields":["/* SPDX-License-Identifier: GPL-2.0 */","#ifndef __LINUX_BITS_H","#define __LINUX_BITS_H"]}]}
  EVID: {"path":"evidence.md","class":"same_batch_frozen_author_bytes_pending_publication","bytes":62434,"LF":195,"sha256_short12":"adf51c36839b","git_blob_short12":"9277d8eaa2a2","publication_commit":"PENDING_X15","identity":[{"purpose":"当前作者、实例、可见客户端配置与 X15 发表责任","lines":[8,17],"sha256_short12":"f14155bc42cb","fields":["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-60\"","author_task_id: \"01a27523-af3f-7ed1-b8b8-14e800af2e46\"","produced_by: \"gpt-6.2-sol\"","client_model: \"gpt-6.2-sol\"","client_reasoning_effort: \"max\"","model_per_owner: \"gpt-6.2-sol / max\"","backend_attestation: \"UNATTESTED\"","publication_assignment: \"MYOS2-A-X15\"","coordinator_task_id: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\"","coordinator_model_per_owner: \"gpt-6.3-astra / ultra\""]}]}
  T199: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/kernel-ata-cache-settings.md","class":"fixed_git_blob","bytes":88251,"LF":280,"sha256_short12":"4b168fd0e2d2","commit_short12":"e0e958f2f59d","git_blob_short12":"5d78b4a95284","identity":[{"purpose":"作者原署、后台实例、配置及 X15 发表","lines":[8,17],"sha256_short12":"d100bfd4092c","fields":["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-59\"","author_task_id: \"01a274e7-80ca-78b2-a8ea-6f411b9d54e3\"","produced_by: \"gpt-6.2-sol\"","client_model: \"gpt-6.2-sol\"","client_reasoning_effort: \"max\"","model_per_owner: \"gpt-6.2-sol / max\"","backend_attestation: \"UNATTESTED\"","publication_assignment: \"MYOS2-A-X15\"","coordinator_task_id: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\"","coordinator_model_per_owner: \"gpt-6.3-astra / ultra\""]}]}
  C269: {"path":"agent-workspace/lead/MYOS2-LEAD-002/269-kernel-ata-cache-settings-contract.md","class":"fixed_git_blob","bytes":48035,"LF":305,"sha256_short12":"08f66f5c7f86","commit_short12":"5777d7682374","git_blob_short12":"4b04094514dd","identity":[{"purpose":"设计、配置和发表","lines":[7,16],"sha256_short12":"60eea54ce3d3","fields":["authored_by: MYOS2-LEAD-002-CODEX-DESIGN-199","designer_task_id: 01a274d7-3e3d-72d3-aba4-e70ab7e39b25","produced_by: gpt-6.2-astra","client_model: gpt-6.2-astra","client_reasoning_effort: max","model_per_owner: gpt-6.2-astra / max","backend_attestation: UNATTESTED","publication_assignment: MYOS2-A-X15","coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d","coordinator_model_per_owner: gpt-6.3-astra / ultra"]}]}
  REVIEW199: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md","class":"fixed_git_blob","bytes":36974,"LF":261,"sha256_short12":"dc14274d3983","commit_short12":"42ee771ca3c9","git_blob_short12":"c3d3ef903e06","identity":[{"purpose":"外层 X15 采纳与配置","lines":[5,10],"sha256_short12":"f11a61d6380c","fields":["produced_by: MYOS2-A-X15","evidence_class: 固定发表回读、独审原件与设计交接","status: final","publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）","model_per_owner: gpt-6.3-astra / ultra","backend_attestation: UNATTESTED"]},{"purpose":"内嵌 REVIEW-199 签署身份与配置","lines":[98,106],"sha256_short12":"911926524246","fields":["authored_by: MYOS2-LEAD-002-CODEX-REVIEW-199","reviewer_task_id: 01a27504-9368-78f2-941d-2faac1e90976","produced_by: gpt-6.2-astra","client_model: gpt-6.2-astra","client_reasoning_effort: max","model_per_owner: gpt-6.2-astra / max","backend_attestation: UNATTESTED","publication_assignment: MYOS2-A-X15","coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d"]},{"purpose":"独审末署","lines":[261,261],"sha256_short12":"ebaf6bc75761","fields":["独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-199，实例 01a27504-9368-78f2-941d-2faac1e90976。客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。协调发表归 MYOS2-A-X15。"]}]}
  F199: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/facts-and-boundaries.yaml","class":"fixed_git_blob","bytes":331251,"LF":808,"sha256_short12":"970ab5dea301","commit_short12":"e0e958f2f59d","git_blob_short12":"c0d6a4862263","identity":[{"purpose":"作者原署、后台实例、配置及 X15 发表","lines":[7,16],"sha256_short12":"d100bfd4092c","fields":["authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-59\"","author_task_id: \"01a274e7-80ca-78b2-a8ea-6f411b9d54e3\"","produced_by: \"gpt-6.2-sol\"","client_model: \"gpt-6.2-sol\"","client_reasoning_effort: \"max\"","model_per_owner: \"gpt-6.2-sol / max\"","backend_attestation: \"UNATTESTED\"","publication_assignment: \"MYOS2-A-X15\"","coordinator_task_id: \"01a26a95-55c4-74d2-9dcc-b5e70c61629d\"","coordinator_model_per_owner: \"gpt-6.3-astra / ultra\""]}]}
---

# 内核单字节大小写映射与字符串终止字节

固定 time 上，按八位 unsigned char 和 ASCII 普通值求值。大写重复映射在 FF 失配。小写重复映射覆盖全域且成立。以 _L 为定义域的大写后小写在 DF 与 FF 失配。所有数值均为源码模型输出。 [普通值前提](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L281-L287) [A 路四项性质](facts-and-boundaries.yaml#L69-L72) [B 路四项性质](facts-and-boundaries.yaml#L617-L620)

## 标量定义与两路覆盖

toupper 走 __toupper，测试 _L 并在命中时减去 a−A。tolower 走 __tolower，测试 _U 并在命中时减去 A−a。每一步用当前 unsigned char 转为 int 下标，比较表达式给 int，返回类型为 unsigned char。源码头限定了 EOF。 [表声明与 int 下标](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L21-L23) [八个位定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L12-L19) [islower 判位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L29) [isupper 判位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L34) [两项签名、算式、返回与宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L49-L62) [EOF 说明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L7-L10) [BITS_PER_BYTE](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bits.h#L13) [原分类表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L11-L35)

每路覆盖 256 个原字节。1,536 对列值在返回类型、数值、各步索引和条件上均一致。2,560 对步骤的原掩码、使用的字符差与返回值一致。 [带类型对照字段](facts-and-boundaries.yaml#L57) [两路与组合规则](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L283-L287)

### 组合性质

| 路 | 性质 | 定义域数 | 成立 | 失配 | 最小失配 | 最小成立 | 明细 |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |
| A | U(U(b))=U(b) | 256 | 255 | 1 | b=FF，应为 DF，实为 BF | b=00，应为 00，实为 00 | [性质原行](facts-and-boundaries.yaml#L69) |
| A | L(L(b))=L(b) | 256 | 256 | 0 | ∅ | b=00，应为 00，实为 00 | [性质原行](facts-and-boundaries.yaml#L70) |
| A | U(L(b))=b on _U | 56 | 56 | 0 | ∅ | b=41，应为 41，实为 41 | [性质原行](facts-and-boundaries.yaml#L71) |
| A | L(U(b))=b on _L | 58 | 56 | 2 | b=DF，应为 DF，实为 BF | b=61，应为 61，实为 61 | [性质原行](facts-and-boundaries.yaml#L72) |
| B | U(U(b))=U(b) | 256 | 255 | 1 | b=FF，应为 DF，实为 BF | b=00，应为 00，实为 00 | [性质原行](facts-and-boundaries.yaml#L617) |
| B | L(L(b))=L(b) | 256 | 256 | 0 | ∅ | b=00，应为 00，实为 00 | [性质原行](facts-and-boundaries.yaml#L618) |
| B | U(L(b))=b on _U | 56 | 56 | 0 | ∅ | b=41，应为 41，实为 41 | [性质原行](facts-and-boundaries.yaml#L619) |
| B | L(U(b))=b on _L | 58 | 56 | 2 | b=DF，应为 DF，实为 BF | b=61，应为 61，实为 61 | [性质原行](facts-and-boundaries.yaml#L620) |

### 全域分组

| 路 | 十六进制范围 | _U | _L | 两位皆空 | U 实改 | L 实改 | 明细 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| A | 00–1F | 0 | 0 | 32 | 0 | 0 | [分组原行](facts-and-boundaries.yaml#L59) |
| A | 20–3F | 0 | 0 | 32 | 0 | 0 | [分组原行](facts-and-boundaries.yaml#L60) |
| A | 40–5F | 26 | 0 | 6 | 0 | 26 | [分组原行](facts-and-boundaries.yaml#L61) |
| A | 60–7F | 0 | 26 | 6 | 26 | 0 | [分组原行](facts-and-boundaries.yaml#L62) |
| A | 80–9F | 0 | 0 | 32 | 0 | 0 | [分组原行](facts-and-boundaries.yaml#L63) |
| A | A0–BF | 0 | 0 | 32 | 0 | 0 | [分组原行](facts-and-boundaries.yaml#L64) |
| A | C0–DF | 30 | 1 | 1 | 1 | 30 | [分组原行](facts-and-boundaries.yaml#L65) |
| A | E0–FF | 0 | 31 | 1 | 31 | 0 | [分组原行](facts-and-boundaries.yaml#L66) |
| A | 00–FF | 56 | 58 | 142 | 58 | 56 | [合计原行](facts-and-boundaries.yaml#L67) |
| B | 00–1F | 0 | 0 | 32 | 0 | 0 | [分组原行](facts-and-boundaries.yaml#L607) |
| B | 20–3F | 0 | 0 | 32 | 0 | 0 | [分组原行](facts-and-boundaries.yaml#L608) |
| B | 40–5F | 26 | 0 | 6 | 0 | 26 | [分组原行](facts-and-boundaries.yaml#L609) |
| B | 60–7F | 0 | 26 | 6 | 26 | 0 | [分组原行](facts-and-boundaries.yaml#L610) |
| B | 80–9F | 0 | 0 | 32 | 0 | 0 | [分组原行](facts-and-boundaries.yaml#L611) |
| B | A0–BF | 0 | 0 | 32 | 0 | 0 | [分组原行](facts-and-boundaries.yaml#L612) |
| B | C0–DF | 30 | 1 | 1 | 1 | 30 | [分组原行](facts-and-boundaries.yaml#L613) |
| B | E0–FF | 0 | 31 | 1 | 31 | 0 | [分组原行](facts-and-boundaries.yaml#L614) |
| B | 00–FF | 56 | 58 | 142 | 58 | 56 | [合计原行](facts-and-boundaries.yaml#L615) |

### 指定边界字节

| b | 原表位和行内槽 | U | L | U(U) | L(L) | L(U) | U(L) | 两路轨迹 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 00 | _C (08) [L12 槽 1](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L12) | 00 | 00 | 00 | 00 | 00 | 00 | [A](facts-and-boundaries.yaml#L333) [B](facts-and-boundaries.yaml#L881) |
| 41 | _U\|_X (41) [L20 槽 2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L20) | 41 | 61 | 41 | 61 | 61 | 41 | [A](facts-and-boundaries.yaml#L398) [B](facts-and-boundaries.yaml#L946) |
| 61 | _L\|_X (42) [L24 槽 2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L24) | 41 | 61 | 41 | 61 | 61 | 41 | [A](facts-and-boundaries.yaml#L430) [B](facts-and-boundaries.yaml#L978) |
| BF | _P (10) [L31 槽 16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L31) | BF | BF | BF | BF | BF | BF | [A](facts-and-boundaries.yaml#L524) [B](facts-and-boundaries.yaml#L1072) |
| C0 | _U (01) [L32 槽 1](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L32) | C0 | E0 | C0 | E0 | E0 | C0 | [A](facts-and-boundaries.yaml#L525) [B](facts-and-boundaries.yaml#L1073) |
| D6 | _U (01) [L33 槽 7](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L33) | D6 | F6 | D6 | F6 | F6 | D6 | [A](facts-and-boundaries.yaml#L547) [B](facts-and-boundaries.yaml#L1095) |
| D7 | _P (10) [L33 槽 8](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L33) | D7 | D7 | D7 | D7 | D7 | D7 | [A](facts-and-boundaries.yaml#L548) [B](facts-and-boundaries.yaml#L1096) |
| D8 | _U (01) [L33 槽 9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L33) | D8 | F8 | D8 | F8 | F8 | D8 | [A](facts-and-boundaries.yaml#L549) [B](facts-and-boundaries.yaml#L1097) |
| DE | _U (01) [L33 槽 15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L33) | DE | FE | DE | FE | FE | DE | [A](facts-and-boundaries.yaml#L555) [B](facts-and-boundaries.yaml#L1103) |
| DF | _L (02) [L33 槽 16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L33) | BF | DF | BF | DF | BF | BF | [A](facts-and-boundaries.yaml#L556) [B](facts-and-boundaries.yaml#L1104) |
| E0 | _L (02) [L34 槽 1](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L34) | C0 | E0 | C0 | E0 | E0 | C0 | [A](facts-and-boundaries.yaml#L557) [B](facts-and-boundaries.yaml#L1105) |
| F6 | _L (02) [L35 槽 7](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L35) | D6 | F6 | D6 | F6 | F6 | D6 | [A](facts-and-boundaries.yaml#L579) [B](facts-and-boundaries.yaml#L1127) |
| F7 | _P (10) [L35 槽 8](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L35) | F7 | F7 | F7 | F7 | F7 | F7 | [A](facts-and-boundaries.yaml#L580) [B](facts-and-boundaries.yaml#L1128) |
| F8 | _L (02) [L35 槽 9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L35) | D8 | F8 | D8 | F8 | F8 | D8 | [A](facts-and-boundaries.yaml#L581) [B](facts-and-boundaries.yaml#L1129) |
| FE | _L (02) [L35 槽 15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L35) | DE | FE | DE | FE | FE | DE | [A](facts-and-boundaries.yaml#L587) [B](facts-and-boundaries.yaml#L1135) |
| FF | _L (02) [L35 槽 16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L35) | DF | FF | BF | FF | DF | DF | [A](facts-and-boundaries.yaml#L588) [B](facts-and-boundaries.yaml#L1136) |

在 C0–D6、D8–DE，先转小写，再由 _L 回到原字节。D7 与 F7 的槽位是 _P。DF 的 _L 槽令 U 落到 _P 的 BF，后续 L 保持 BF。FF 的 _L 槽令首次 U 落到 DF，第二次 U 转成 BF，而 L(U) 留在 DF。 [BF 所在末槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L31) [C0 起连续 U 槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L32) [D7 和 DF 的实际槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L33) [F7 和 FF 的实际槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L35) [DF 两步](facts-and-boundaries.yaml#L556) [FF 两步](facts-and-boundaries.yaml#L588)

## 两个字符串入口

每案每模式使用一份独立的 src 和初始全 7E 的 dst。两循环在赋值完整表达式后求值条件，转换用的读和条件用的读具有同一原 src 下标，分别记账。首零进入转换并写入终止字节，随后条件使 src 后增且终止。目标从 dst[1] 起写，最左保护为dst[0]。以下是 C 抽象表达式的位置和取值。机器读取次数与次序留在 U200-01。 [数组边界和原题](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L291-L304) [upper 入、写、条件及终点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h#L93-L98) [lower 入、写、条件及终点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h#L100-L105)

| 案/模式 | 原 src 和最终 dst（十六进制） | 转换／条件读下标 | 目标写入 | 末 src／dst，返回 | src 未访问 | 左／右保护 | 两路原行 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C01/U | 00 61 42 00 31 21 → 7E 00 7E 7E 7E 7E 7E 7E | 0／0 | 1=00 | 1／2，void | 1,2,3,4,5 | 0=7E／2=7E,3=7E,4=7E,5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L590) [B](facts-and-boundaries.yaml#L1138) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L295) |
| C01/L | 00 61 42 00 31 21 → 7E 00 7E 7E 7E 7E 7E 7E | 0／0 | 1=00 | 1／2，void | 1,2,3,4,5 | 0=7E／2=7E,3=7E,4=7E,5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L591) [B](facts-and-boundaries.yaml#L1139) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L295) |
| C02/U | 61 00 7A 41 21 00 → 7E 41 00 7E 7E 7E 7E 7E | 0,1／0,1 | 1=41,2=00 | 2／3，void | 2,3,4,5 | 0=7E／3=7E,4=7E,5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L592) [B](facts-and-boundaries.yaml#L1140) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L296) |
| C02/L | 61 00 7A 41 21 00 → 7E 61 00 7E 7E 7E 7E 7E | 0,1／0,1 | 1=61,2=00 | 2／3，void | 2,3,4,5 | 0=7E／3=7E,4=7E,5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L593) [B](facts-and-boundaries.yaml#L1141) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L296) |
| C03/U | 41 00 5A 61 21 00 → 7E 41 00 7E 7E 7E 7E 7E | 0,1／0,1 | 1=41,2=00 | 2／3，void | 2,3,4,5 | 0=7E／3=7E,4=7E,5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L594) [B](facts-and-boundaries.yaml#L1142) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L297) |
| C03/L | 41 00 5A 61 21 00 → 7E 61 00 7E 7E 7E 7E 7E | 0,1／0,1 | 1=61,2=00 | 2／3，void | 2,3,4,5 | 0=7E／3=7E,4=7E,5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L595) [B](facts-and-boundaries.yaml#L1143) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L297) |
| C04/U | 61 42 7A 00 41 00 → 7E 41 42 5A 00 7E 7E 7E | 0,1,2,3／0,1,2,3 | 1=41,2=42,3=5A,4=00 | 4／5，void | 4,5 | 0=7E／5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L596) [B](facts-and-boundaries.yaml#L1144) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L298) |
| C04/L | 61 42 7A 00 41 00 → 7E 61 62 7A 00 7E 7E 7E | 0,1,2,3／0,1,2,3 | 1=61,2=62,3=7A,4=00 | 4／5，void | 4,5 | 0=7E／5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L597) [B](facts-and-boundaries.yaml#L1145) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L298) |
| C05/U | 41 62 5A 00 61 00 → 7E 41 42 5A 00 7E 7E 7E | 0,1,2,3／0,1,2,3 | 1=41,2=42,3=5A,4=00 | 4／5，void | 4,5 | 0=7E／5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L598) [B](facts-and-boundaries.yaml#L1146) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L299) |
| C05/L | 41 62 5A 00 61 00 → 7E 61 62 7A 00 7E 7E 7E | 0,1,2,3／0,1,2,3 | 1=61,2=62,3=7A,4=00 | 4／5，void | 4,5 | 0=7E／5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L599) [B](facts-and-boundaries.yaml#L1147) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L299) |
| C06/U | 30 20 7F 21 2F 00 → 7E 30 20 7F 21 2F 00 7E | 0,1,2,3,4,5／0,1,2,3,4,5 | 1=30,2=20,3=7F,4=21,5=2F,6=00 | 6／7，void | ∅ | 0=7E／7=7E | [A](facts-and-boundaries.yaml#L600) [B](facts-and-boundaries.yaml#L1148) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L300) |
| C06/L | 30 20 7F 21 2F 00 → 7E 30 20 7F 21 2F 00 7E | 0,1,2,3,4,5／0,1,2,3,4,5 | 1=30,2=20,3=7F,4=21,5=2F,6=00 | 6／7，void | ∅ | 0=7E／7=7E | [A](facts-and-boundaries.yaml#L601) [B](facts-and-boundaries.yaml#L1149) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L300) |
| C07/U | 7A 5A 7A 5A 61 00 → 7E 5A 5A 5A 5A 41 00 7E | 0,1,2,3,4,5／0,1,2,3,4,5 | 1=5A,2=5A,3=5A,4=5A,5=41,6=00 | 6／7，void | ∅ | 0=7E／7=7E | [A](facts-and-boundaries.yaml#L602) [B](facts-and-boundaries.yaml#L1150) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L301) |
| C07/L | 7A 5A 7A 5A 61 00 → 7E 7A 7A 7A 7A 61 00 7E | 0,1,2,3,4,5／0,1,2,3,4,5 | 1=7A,2=7A,3=7A,4=7A,5=61,6=00 | 6／7，void | ∅ | 0=7E／7=7E | [A](facts-and-boundaries.yaml#L603) [B](facts-and-boundaries.yaml#L1151) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L301) |
| C08/U | 61 42 7A 00 7F 21 → 7E 41 42 5A 00 7E 7E 7E | 0,1,2,3／0,1,2,3 | 1=41,2=42,3=5A,4=00 | 4／5，void | 4,5 | 0=7E／5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L604) [B](facts-and-boundaries.yaml#L1152) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L302) |
| C08/L | 61 42 7A 00 7F 21 → 7E 61 62 7A 00 7E 7E 7E | 0,1,2,3／0,1,2,3 | 1=61,2=62,3=7A,4=00 | 4／5，void | 4,5 | 0=7E／5=7E,6=7E,7=7E | [A](facts-and-boundaries.yaml#L605) [B](facts-and-boundaries.yaml#L1153) [题值](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L302) |

### 每路线逐模式合计

| 路/模式 | 调用 | 迭代 | 转换读／取表／条件读 | src／dst 后增 | 写／终止 | 条件真／假 | 未读源／左保／右保 | 算术 | 明细 |
| --- | ---: | ---: | --- | --- | --- | --- | --- | ---: | --- |
| A/U | 8 | 29 | 29/29/29 | 29/29 | 29/8 | 21/8 | 19/8/27 | 9 | [该路合计原行](facts-and-boundaries.yaml#L73) |
| A/L | 8 | 29 | 29/29/29 | 29/29 | 29/8 | 21/8 | 19/8/27 | 7 | [该路合计原行](facts-and-boundaries.yaml#L73) |
| B/U | 8 | 29 | 29/29/29 | 29/29 | 29/8 | 21/8 | 19/8/27 | 9 | [该路合计原行](facts-and-boundaries.yaml#L621) |
| B/L | 8 | 29 | 29/29/29 | 29/29 | 29/8 | 21/8 | 19/8/27 | 7 | [该路合计原行](facts-and-boundaries.yaml#L621) |

两路独立对比 16 次调用的 272 个结构化字段，差异为零。C04 和 C08 同模式的前缀读、条件、写入、终点和保护一致，两个后缀分别保留在案卷。 [带类型对照字段](facts-and-boundaries.yaml#L57) [A 路 C04/C08 对照](facts-and-boundaries.yaml#L74) [B 路 C04/C08 对照](facts-and-boundaries.yaml#L622) [正式引文与图样本](evidence.md)

## R199-01 与 R199-05 原笔补正

<!-- R199_01 -->
```jsonl
{"qualified_id":"CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01","status":"OPEN_AWAITING_INDEPENDENT_REVIEW","old_use":{"source":"T199","lines":[54,54],"sha256_short12":"a6c2a84c8644"},"old_entry":"phase_and_pin","old_purpose":"阶段、time pin 及历史、实时 master 辨别","old_cited_scope":{"source":"C269","lines":[19,23],"sha256_short12":"cdc1eeb56c02"},"phase":{"value":2,"basis":{"source":"C269","lines":[19,19],"sha256_short12":"ee3cdd491d4a"}},"base_snapshot":{"value":"time（分支名）","basis":{"source":"C269","lines":[20,20],"sha256_short12":"e58f42dab6fc"}},"fixed_source":{"value":"a039d9803ade","basis":{"source":"C269","lines":[21,21],"sha256_short12":"0a79e63f1455"}},"design_base":{"value":"dcf12cf07ceb","basis":{"source":"C269","lines":[22,22],"sha256_short12":"291e9d1f9a57"}},"execution_parent":{"value":"b726e21576be","basis":{"source":"C269","lines":[23,23],"sha256_short12":"fc788048ac01"}},"historical_source_master":{"value":"e8e60cd19540","basis":{"source":"C269","lines":[24,24],"sha256_short12":"dd7e8d94143d"},"use":"历史金丝雀对照提交"},"direct_master_at_199_G00":{"value":"265f8a5a04cd","basis":{"source":"C269","lines":[25,25],"sha256_short12":"feb7049caa98"},"use":"199 首次 G00 的直接 master"},"combined_master_span":{"source":"C269","lines":[24,25],"sha256_short12":"458dad4874a8"},"review_open":{"source":"REVIEW199","lines":[251,251],"sha256_short12":"19fc0df4c88a"},"requirement":{"source":"C270","lines":[201,212],"sha256_short12":"cd200dfdbe89"}}
```

<!-- R199_05_MAIN -->
```jsonl
{"qualified_id":"CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05","status":"OPEN_AWAITING_INDEPENDENT_REVIEW","review_open":{"source":"REVIEW199","lines":[259,259],"sha256_short12":"c384d04ec58e"},"requirement":{"source":"C270","lines":[247,277],"sha256_short12":"03ba0fff9e7f"},"old_registry":{"source":"T199","lines":[37,54],"sha256_short12":"294911bd737d"},"consumed_frozen_file":"F199","consumed_original_author":{"source":"F199","lines":[7,16],"sha256_short12":"d100bfd4092c"},"fields":{"RESULT_TOTALS":{"old_use":{"source":"T199","lines":[150,150],"sha256_short12":"526df285fcd1"},"old_purpose":"本批两路覆盖、类型及值比较、填充比较","actual_consumed":{"source":"F199","lines":[166,166],"sha256_short12":"c9740828d66a"}},"RESULT_CLASSES":{"old_use":{"source":"T199","lines":[151,151],"sha256_short12":"7e5337b55210"},"old_purpose":"本批逐联合三元组投影数、A/B 实例数和最小 K","actual_consumed":{"source":"F199","lines":[205,212],"sha256_short12":"b76d8c23c242"}},"RESULT_GROUP_A":{"old_use":{"source":"T199","lines":[152,152],"sha256_short12":"645a60b06dd3"},"old_purpose":"A 路按 p、q 及联合分组的门与读数计数","actual_consumed":{"source":"F199","lines":[214,238],"sha256_short12":"e5a622787843"}},"RESULT_GROUP_B":{"old_use":{"source":"T199","lines":[153,153],"sha256_short12":"fa312b83ea73"},"old_purpose":"B 路按 p、q 及联合分组的门与读数计数","actual_consumed":{"source":"F199","lines":[240,264],"sha256_short12":"e5a622787843"}},"RESULT_ALGEBRA":{"old_use":{"source":"T199","lines":[154,154],"sha256_short12":"56d265323b7d"},"old_purpose":"投影和不用位组合空间的代数数值","actual_consumed":{"source":"F199","lines":[151,151],"sha256_short12":"bcc57d3e4596"}},"RESULT_NAMED":{"old_use":{"source":"T199","lines":[155,155],"sha256_short12":"35f542a3d5f7"},"old_purpose":"本批十个具名例与两种填充的实际明细","actual_consumed":{"source":"F199","lines":[203,203],"sha256_short12":"800cb57f2a3c"}}}}
```

[199 主表原用途和版本登记](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/kernel-ata-cache-settings.md#L37-L54) [199 主表六个 RESULT 键](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/kernel-ata-cache-settings.md#L150-L155) [被消费的 199 事实成品原署](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/facts-and-boundaries.yaml#L7-L16) [R199-05 具名退回](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md#L259)
