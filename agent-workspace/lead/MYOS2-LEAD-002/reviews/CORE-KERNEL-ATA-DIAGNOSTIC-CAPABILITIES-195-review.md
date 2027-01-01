---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X15
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-13'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md
open_questions:
- MyOS2:195:U195-01。需把同一设备与时点的原始 IDENTIFY 字、对应固定源码的装入对象、此次函数消费及返回的既有记录关联，并具相应分析权限。
- 另有 44 项继承技术待证，其完整 ID、上一版原行和重开条件见 195 延期件。
followup_id: CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195
role_instances:
  coordinator:
    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
    canonical: MYOS2-A-X15
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a26fe9-6bf9-7d92-a158-51e536c09183
    canonical: MYOS2-LEAD-002-CODEX-EXEC-55
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a27003-8a57-7c43-a6d6-c8528b55a03d
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-195
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a27010-356d-7ff3-bd87-87615c9489b9
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-196
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-55
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-195
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-196
published_by: MYOS2-A-X15
reviewed_exec_short12: 5609a30d6b6b
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 5/5/0
independent_recheck_P6: 5/5/0
independent_report_sha256_short12: 8a29c2de3e27
designed_contract_sha256_short12: 0d010adaba78
D00:
- R195-01
- R195-02
closed_items:
- R194-01
- R194-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第195批独立技术裁定与主线采纳

195 十案两路 90 项、三组汇总、两图和五个引文窗通过，独审 P6 为 5/5/0。R194-01、R194-02 均已签闭。技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。R195-01 涉及 14 处字号来源登记，R195-02 涉及事实件图端点的计数对象。结账为 30 已闭、2 待补、45 技术待证。

X15 核对正式 265、exec@5609a30d6b6b 六件、EXEC-55 本人 G04 停笔和 MYOS2-LEAD-002-CODEX-REVIEW-195 的具名原件后，采纳技术裁定 PASS_BOUNDED_SOURCE_MODEL 与正式裁定 RETURN_DOCUMENTATION。R194-01 的两种容量取字和位移、R194-02 的三组八案重数均可从各自补正入口独立复得，分别签闭。R195-01 须补正五件内 14 处函数行段与具体字号的来源登记，R195-02 须使事实件图计数用途明确对应六条有向边或准确界定的端点集合。

MYOS2-LEAD-002-CODEX-EXEC-55 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7674952636)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-195 提交。MYOS2-A-X15 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-196 提交[后继合同](../266-kernel-ata-sata-feature-validity-contract.md)。

以下为独审原件，SHA-256 短12 为 `8a29c2de3e27`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195
role: independent_reviewer
record_type: independent_static_technical_review
evidence_class: 固定 Git 对象、已保存的原始 API 响应、原字节和独立普通值复算
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-195
reviewer_task_id: 01a27003-8a57-7c43-a6d6-c8528b55a03d
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
lead_short12: 8ee2bf4e7572
reviewed_exec_short12: 5609a30d6b6b
reviewed_exec_parent_short12: 1c334a46913b
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-55
reviewed_author_task_id: 01a26fe9-6bf9-7d92-a158-51e536c09183
contract_designer_task_id: 01a26fda-5de1-7910-a605-3f96257f0cbe
author_G04: PASS
author_stopped_at: '2026-12-13T23:25:23+08:00'
author_proof_sha256_short12: bbbd2e3bc68e
read_channel: mixed
read_channel_detail: 本人重取固定 Git 对象、规范原文与本机留存的 G00、两次 G04 原始 GitHub API 响应。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-protocol-classification194-reviewed-ata-diagnostic-capabilities195.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/types.h
- agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- mykernel/drivers/ata/libata-core.c
- agent-workspace/README.md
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
- mykernel/include/linux/drivers/libata.h
guidance_readback:
  project_documents: 16
  work_order_lines:
  - 1
  - 610
  personal_entries: 28
  MA: MyOS2 采用 1.1-r10.359 共用 01–14、16 全文及接收配套
  Mne: 接收与命名的指定局部
status: final
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
reviewed_author_P6: 5/5/0
independent_recheck_P6: 5/5/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
closed_items:
- R194-01
- R194-02
D00:
- R195-01
- R195-02
document_ledger_after_review:
- 30
- 2
technical_deferred: 45
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- MyOS2:195:U195-01。需把同一设备与时点的原始 IDENTIFY 字、对应固定源码的装入对象、此次函数消费及返回的既有记录关联，并具相应分析权限。
- 另有 44 项继承技术待证，其完整 ID、上一版原行和重开条件见 195 延期件。
---

# 第 195 批 ATA 日志能力与 sense reporting 独立裁定

技术裁定为 **PASS_BOUNDED_SOURCE_MODEL**，正式裁定为 **RETURN_DOCUMENTATION**。十案中日志能力为真 4 案，sense reporting 支持和启用分别为真 3 案。两个 194 文档项分别签闭。195 新开 R195-01 和 R195-02，涉及函数来源登记中的具体字号，以及图中“六个端点”的计数口径。[正式验收与职责](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1241-L1256) · [195 主表的十案与合计](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L440-L463)

## 固定交付和审阅身份

我以 MYOS2-LEAD-002-CODEX-REVIEW-195 签署，实例为 `01a27003-8a57-7c43-a6d6-c8528b55a03d`，可见配置为 `gpt-6.2-astra / max`，后台认证为 `UNATTESTED`。265 设计者为实例 `01a26fda-5de1-7910-a605-3f96257f0cbe`，执行作者 MYOS2-LEAD-002-CODEX-EXEC-55 为实例 `01a26fe9-6bf9-7d92-a158-51e536c09183`。X15 承担流程核验、采纳及发表。[265 的角色与回避规定](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1260-L1261) · [265 设计者签署](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1268) · [195 作者与可见配置](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md#L7-L14)

我从 lead@`8ee2bf4e7572` 取得 265、194 裁定及检查点。发表的 194 裁定 L86–265 与前席原件逐字一致，共 30,122 字节，SHA-256 短 12 为 `21d2e37ea505`。核回原件署名、两层裁定及 D00、R193-01 签闭、两条 R194 的判闭条件、结账和签署。exec@`5609a30d6b6b` 的唯一父为 `1c334a46913b`。父树原有 2,494 个非树项，逐项重核路径、模式、类型和对象均相同，子树只新增本批六件，共 311,999 字节。[X15 对 194 的采纳](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md#L76-L84) · [194 独审签署](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md#L265) · [当轮检查点](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-protocol-classification194-reviewed-ata-diagnostic-capabilities195.md#L77-L98) · [本批文件表](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md#L332-L341)

| 195 文件 | 字节 | LF 行 | Git Blob 短 12 | SHA-256 短 12 |
| --- | ---: | ---: | --- | --- |
| MANIFEST.md | 43,855 | 370 | `c5043efb396e` | `12b15411af21` |
| kernel-ata-diagnostic-capabilities.md | 64,627 | 503 | `f38e0c75adce` | `1b612798526c` |
| facts-and-boundaries.yaml | 29,725 | 185 | `583067c8c3ad` | `abf232b8590e` |
| kernel-ata-diagnostic-capabilities-paths.dot | 11,806 | 94 | `ed4afe9e22ac` | `bf4d80bfc3a6` |
| deferred-findings.yaml | 95,214 | 233 | `cf9118a9a75f` | `920039973601` |
| evidence.md | 66,772 | 869 | `fd088e7896a8` | `1b433b0b8048` |

作者首次 G00 的 PR17 发令评论唯一，作者交付标记为零。发表后 X15 与作者本人两次 G04 的活动 Contents、按提交固定的 Contents、API Blob、Git 对象及作者原件六组字节全部相同。两次 PR16 的顶层评论、评审、行评均为 32/1/0，PR17 为 392/30/0，均核至空页。正式作者回执恰有一条。作者于上海时间 23:25:23 本人 G04 并停笔，证明摘要为 `bbbd2e3bc68e`。[265 规定的本人回读及停笔](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1264) · [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7674952636)

本人按规定范围读取 MyOS2 现行 16 项、工作令 L1–610、MA 1.1-r10.359 共用 01–14、16 全文及接收配套，以及 Mne 指定局部。28 项已分别核全文摘要和所读行段。G00 与两个 G04 记录中的四个完整 ref 都可核回其提交对象。time@`a039d9803ade` 与历史 source-master@`e8e60cd19540` 的 flags、panic 原句分别在本侧各一、对侧各零。实时 direct master@`265f8a5a04cd` 两处 Blob 与 time 相同，实时 P9.7 排他条件未成立。[本人实读、分支身份和金丝雀要求](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1261-L1263) · [作者的分支判定与原句出处](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md#L366)

## 十案的九项输出

从固定 `ata.h` 解出数组长度 256、三个枚举字号 86/119/120、三个函数各自的 W86 门位，以及日志函数的两个掩码比较和 sense 函数的两个返回式。合同给定未列的 16 位普通字为零。三个函数均接收 `const u16 *`，返回 `bool`。内核的 `u16` 别名指向 UAPI 的 `__u16`，后者声明为 `unsigned short`，`bool` 则声明为 `_Bool`。[题域与三字的排列](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1180-L1193) · [数组长度](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39) · [门位字枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77) · [两个扩展字枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86-L87) · [三个固定函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L740-L766) · [u16 别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17) · [__u16 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L23-L24) · [bool 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46)

第一路从合同逐行装填数组，对每个函数分别求门位，由源码的两个整数比较、短路次序和返回式生成输出。第二路重新取合同十行，以整除和余数提取所需位。日志比较要求扩展字的第 15、14、3 位为 0、1、1，两个 sense 结果分别取相应字的第 6 位。逐案以类型敏感比较核对两路 90 个输出，再分别对照冻结事实件三组物理行和主表。表中掩码 0 是整数，假是布尔值，`null` 表示该项未求值。[独立方法和输出类型](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1195-L1208) · [A 的原十行](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L115-L124) · [B 的原十行](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L131-L140) · [最终原十行](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L147-L156)

| 案 | W86/W119/W120 | 门 | 日志左式 | 日志右式 | 日志返回 | 支持掩码 | 支持 | 启用掩码 | 启用 | 日志出口 |
| --- | --- | --- | --- | --- | --- | ---: | --- | ---: | --- | --- |
| D01 | `0000/4048/4048` | 假 | `null` | `null` | 假 | `null` | 假 | `null` | 假 | GATE_CLOSED |
| D02 | `8000/4048/4048` | 真 | 真 | `null` | 真 | 64 | 真 | 64 | 真 | HIT_119 |
| D03 | `8000/4008/0000` | 真 | 真 | `null` | 真 | 0 | 假 | 0 | 假 | HIT_119 |
| D04 | `8000/0000/4008` | 真 | 假 | 真 | 真 | 0 | 假 | 0 | 假 | HIT_120 |
| D05 | `8000/C048/0040` | 真 | 假 | 假 | 假 | 64 | 真 | 64 | 真 | NO_HIT |
| D06 | `8000/0008/4040` | 真 | 假 | 假 | 假 | 0 | 假 | 64 | 真 | NO_HIT |
| D07 | `8000/4040/0008` | 真 | 假 | 假 | 假 | 64 | 真 | 0 | 假 | NO_HIT |
| D08 | `7FFF/4048/4048` | 假 | `null` | `null` | 假 | `null` | 假 | `null` | 假 | GATE_CLOSED |
| D09 | `FFFF/7FBF/3FB7` | 真 | 真 | `null` | 真 | 0 | 假 | 0 | 假 | HIT_119 |
| D10 | `8000/4000/0000` | 真 | 假 | 假 | 假 | 0 | 假 | 0 | 假 | NO_HIT |

A、B、最终三组均按各自十行重数。依总数、门闭、左命中、右命中、均未命中、日志真、支持真、启用真的顺序，三组分别得到 **10/2/3/1/4/4/3/3**。四个互斥出口涵盖十案，两个命中出口合计四案。主表 L461、462、463 各自指到本组十条输入输出行、八项合计和方法。事实件的三组本地定位也逐一核回，所有汇总与逐案重数相合。[A 各入口及案集](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L125-L127) · [B 各入口及案集](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L141-L143) · [最终组各入口及案集](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L157-L159) · [主表三组原链接](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L459-L463)

D01、D08 的门位为零，D02 门开并在左侧命中。D02 的日志右式为 `null`，独立启用函数仍读取 W120，掩码为 64，返回真。D03、D04 交换两字后改变日志命中侧。D06、D07 交换两字，支持和启用的真假次序对调。D03 与 D09 的九项逐一相合。D05、D06、D10 的两个日志掩码值分别是十六进制 C008/0000、0008/4000、4000/0000。D05 左侧多出第 15 位，右侧缺第 14、3 位。D06 左侧缺第 14 位，右侧缺第 3 位。D10 左侧缺第 3 位，右侧缺第 14、3 位。三案的两个 sense 掩码依次为 64/64、0/64、0/0。[合同中的对照案](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1210) · [主表逐案解释](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L465-L475) · [D02 的独立启用取数](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L865-L867)

按合同的大小写敏感完整 ASCII 标识符和 LF 物理行计数，lead@`9fd9d54f51f3` 的主线目录 Markdown/YAML/DOT 为 818/3/0 件，exec@`1c334a46913b` 的结果目录为 596/389/186 件。三个函数名在这两个集合的命中数各为 0/0/0。time 的内核目录有 205 件 C 源、632 件头文件，三个名字各命中一个定义签名，分别在 `ata.h` L740、756、762。[固定检索范围和词界](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1212) · [固定集合的实测记录](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L380-L427)

## 五个引文窗、两图和来源

逐个解析发表证据件的五个正式标签，从所署具名函数定义取原字节，核代码块、尾 LF、TAB 与紧随的断言。作者 P6 与本席重核 P6 均为 **5/5/0**。[合同的五个正式窗](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1216-L1224) · [公开的五段代码、断言和度量](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L767-L817)

| 窗 | 具名函数 | 固定源行 | 公开代码块物理行 | 字节/TAB/LF | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- |
| E01 | ata_id_has_read_log_dma_ext | 742–743 | 771–772 | 63/5/2 | `749983752fa5` |
| E02 | ata_id_has_read_log_dma_ext | 749–751 | 781–783 | 121/8/3 | `86f82d734a84` |
| E03 | ata_id_has_read_log_dma_ext | 753 | 792 | 16/2/1 | `52fd7b756595` |
| E04 | ata_id_has_sense_reporting | 757–759 | 801–803 | 109/7/3 | `f2344e8d0dd4` |
| E05 | ata_id_sense_reporting_enabled | 763–765 | 812–814 | 109/7/3 | `98c75bcff0e1` |

我分别解码 YAML 与 DOT 的七个来源键、七节点的 21 个字段、六条边的 48 个字段。两图有向端点、类型、条件、值、案序和键序逐项相等。每条边的案序另由十案求值导出。证据头列出的事实图 Blob／SHA-256 短 12／字节为 `583067c8c3ad`／`abf232b8590e`／29,725，DOT 为 `ed4afe9e22ac`／`bf4d80bfc3a6`／11,806。两份表中来源键、节点、边的行段均可复取。[合同各边的有序键](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226-L1237) · [事实图七键至六边](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L161-L185) · [DOT 七键至六边](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L69-L92) · [证据的版本表与行段](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L819-L824)

| 有向边 | 按原输入排列的案集 | 有序证据键 |
| --- | --- | --- |
| gate → closed | D01/D08 | INPUT → N86 → GATE |
| gate → w119 | D02/D03/D04/D05/D06/D07/D09/D10 | INPUT → N86 → GATE → N119 → OR |
| w119 → hit119 | D02/D03/D09 | INPUT → N86 → GATE → N119 → OR |
| w119 → w120 | D04/D05/D06/D07/D10 | INPUT → N86 → GATE → N119 → N120 → OR |
| w120 → hit120 | D04 | INPUT → N86 → GATE → N119 → N120 → OR |
| w120 → miss | D05/D06/D07/D10 | INPUT → N86 → GATE → N119 → N120 → OR → FALL |

从证据中 D01、D02、D04、D10 各自的原输入出发，按两图的实际边依次得到 closed、hit119、hit120、miss 四个终点，分别经过一、二、三、三条边。九次边读取都核对了端点、条件、值、完整案集与有序键。D02 的启用结论另向该函数和 W120 枚举取证。[D01 和 D02 各自的图路径](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L828-L843) · [D04 和 D10 各自的图路径](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L845-L863) · [D02 的独立启用记录](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L865-L867)

逐件核对 66 笔来源版本、316 笔用途的文件身份、摘要、物理范围和取数字段。使用 markdown-it-py 3.0.0 的 CommonMark 配置解析三个头部以后完整正文，按文件所在目录解引用，计得 204 次。重复目标逐次保留，证据 L867 带内层方括号的最后一项解析为一个链接。六件 P1 的命中数均为零。两个需补正的来源表述见本批 D00。[逐用途和完整 Markdown 的验收规则](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1252-L1254) · [包含嵌套方括号的原行](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L867)

| 文件 | 来源版本 | 用途 | 正文物理行及链接次数 |
| --- | ---: | ---: | --- |
| MANIFEST.md | 18 | 51 | 327–370，54 次 |
| kernel-ata-diagnostic-capabilities.md | 14 | 71 | 429–503，84 次 |
| facts-and-boundaries.yaml | 7 | 20 | — |
| kernel-ata-diagnostic-capabilities-paths.dot | 4 | 11 | — |
| deferred-findings.yaml | 11 | 96 | — |
| evidence.md | 12 | 67 | 754–869，66 次 |

## R194-01 和 R194-02 分别签闭

**CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 CLOSED。** 从 195 证据头的 `R194_01_activity` 单独出发，核回 194 L90–94 的原用途“LBA 下按 LBA48 条件选 W100–W103 或 W60–W61 容量路径”和其原 URL，另核 L73–78 的符号用途及 L1196、1198 的两条历史正文补正。旧 URL 在 core L66–73 给出 LBA 守卫、LBA48 选择及两组宏名、枚举名。195 当前记录又直接列两处枚举和两个宏。按低字到高字重建，LBA48 为假时 W60、W61 分别左移 0、16 位，为真时 W100、W101、W102、W103 分别左移 0、16、32、48 位。正文 L761 也有这五段来源。[195 本条历史用途和新取数登记](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L123-L300) · [195 正文的完整来源](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L759-L761) · [194 原符号及数字用途](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L73-L94) · [194 原有正文补正](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L1196-L1198) · [分支与具名取法](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [两字起点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L59) · [四字起点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82) · [两个宏的偏移和位移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L584)

**CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 CLOSED。** 从 195 主表三笔补正各自的四条链接独立回取 194 主表头、原汇总行、原链接所给的合计和本组八条事实行。每组均恢复 P01–P08、八个原协议名和三个整数、五个布尔、一个完整被调名，并从固定枚举、五个源谓词和分派分支重算这九项。各案集的八项计数与旧事实及旧主表逐值相合。[195 三个独立补正入口与案集](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L479-L493) · [194 的三个原去向](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L599-L603) · [194 的三组合计](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L461-L465) · [协议位权与枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L525-L539) · [五个分类定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1026-L1044) · [分派分支](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L507-L515)

| 组 | 195 补正行 | 194 原汇总行 | 原相对目标 | 本组八条旧事实行 | 八项重数 |
| --- | ---: | ---: | --- | --- | --- |
| A | 483 | 601 | `facts-and-boundaries.yaml#L463` | 432–439 | 8/3/2/3/2/5/5/3 |
| B | 484 | 602 | `facts-and-boundaries.yaml#L464` | 443–450 | 8/3/2/3/2/5/5/3 |
| final | 485 | 603 | `facts-and-boundaries.yaml#L465` | 452–459 | 8/3/2/3/2/5/5/3 |

## 本批 D00

**CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 OPEN。** 五件内共有 14 处活动来源登记把具体字号归给只含符号的函数行段。`OR` 的六处登记均声明 W119、W120，自己的链接止于 `ata.h` L749–751，可读到 `ATA_ID_COMMAND_SET_3`、`ATA_ID_COMMAND_SET_4`、掩码、次序与命中返回。其余八处为四个文件各自的 `supported_definition`、`enabled_definition`，两类分别承诺 W119、W120，链接到 L756–760、L762–766。这些函数行段直接给出具名索引和第 6 位表达式。字号 119、120 的直接赋值在 L86、87。这 14 处登记各给一个函数行段，对应枚举在同件其他键中另列。两图边上按合同组合的有序键和其他位置已有的枚举登记可分别核回。[按条登记与重复用途要求](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1252-L1254) · [图键各自能取的数据](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226) · [字号直接赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86-L87) · [原 OR 窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [原支持与启用定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L766)

| 195 文件 | OR 的物理行 | 支持、启用两笔的物理行 |
| --- | --- | --- |
| 主表 | 68 | 72、73 |
| 事实件 | 53、166 | 57、58 |
| DOT | 48、74 | — |
| 延期件 | — | 61、62 |
| 证据件 | 75 | 79、80 |

判闭时逐笔从 14 处的新登记复取其实际声明。写符号时核函数窗中的具名索引、顺序或位掩码，写具体字号时从同一笔取回相应枚举和函数窗。两份图的 `OR` 证据键亦纳入复核，逐边键序沿合同核对。[主表登记](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L68-L73) · [事实来源与图键](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L53-L58) · [事实图 OR](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L166) · [DOT 来源](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L48) · [DOT 的 OR 图键](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L74) · [延期件两笔](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L61-L62) · [证据件三笔](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L75-L80)

**CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 OPEN。** 事实件 L64 的 `source_uses.graph_fields.data` 写“七节点、六个端点及每条边的完整键顺序”。所引合同给出六条有向边。逐边各取 source、target，合计十二次端点出现，去重后有七个节点。仅对 target 去重时得到六个目标节点，四个终止节点另由 kind 确认。L64 将计数对象统称为“端点”。图结构及两份图的字段本身已经相合。判闭时从原行、合同边表和两份图重取六个有序端点对，核补正用语是否准确说明所计集合。[需补正的原用途](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L64) · [合同的六个有序端点对](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226-L1235) · [事实图端点与节点种类](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L172-L185) · [DOT 端点与节点种类](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L78-L92)

195 作者冻结账为 28 个历史文档已闭、2 项待独审、45 项技术待证。原 27 个已闭文档、上轮签闭的 R193-01 以及 44 项继承技术待证，已按完整 ID、上一版原行、状态与重开条件逐项核回。本次签闭两条 194 文档、登记两条 195 文档后为 **30 已闭、2 待补、45 技术待证**。新项 `MyOS2:195:U195-01` 的重开需要同一设备与时点的原始 IDENTIFY 字、可对应固定源码的装入对象、有关函数消费与返回的既有记录和相应分析权限。U193-01 的配置前后 flags 及 U194-01 的协议字与实际去向沿原条件保留。完整本地 P9、项目程序与脚本、预处理、编译链接、Graphviz、VM、设备 I/O、安全测试与项目运行均为 `NOT_RUN`。[195 冻结账与两条待签补正](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L150-L186) · [继承的技术待证与原始重开条件](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L188-L231) · [新诊断能力待证](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L232-L233) · [原授权边界](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1264-L1266)

签署人 MYOS2-LEAD-002-CODEX-REVIEW-195，实例 `01a27003-8a57-7c43-a6d6-c8528b55a03d`。
