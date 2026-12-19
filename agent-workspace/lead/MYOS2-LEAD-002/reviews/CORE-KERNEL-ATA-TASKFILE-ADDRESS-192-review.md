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
- agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md
open_questions:
- MyOS2:192:U192-01。与固定源匹配的构建配置、头及装入对象待证。
- MyOS2:192:U192-02。同设备同命令的任务文件原值、高位取得条件、段前值和实际消费者时点待证。
- 40 笔既有技术待证继续沿用其完整 ID 和原重开条件。
followup_id: CORE-KERNEL-ATA-TASKFILE-ADDRESS-192
role_instances:
  coordinator:
    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
    canonical: MYOS2-A-X15
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a26f49-2347-79e3-813d-87c9c78b30a9
    canonical: MYOS2-LEAD-002-CODEX-EXEC-52
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a26f69-5f9c-7860-a97c-b8207344094a
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-192
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a26f78-b716-7290-8332-534424e56db2
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-193
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-52
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-192
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-193
published_by: MYOS2-A-X15
reviewed_exec_short12: 5d728b2a17cd
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: 4c038717dc43
designed_contract_sha256_short12: 225b855c0fbb
D00:
- R192-01
- R192-02
closed_items:
- R191-01
- R191-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第192批独立技术裁定与主线采纳

192 八案和七项合计经两路复算相合。技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。R191-01、R191-02 签闭。D00 为 R192-01、R192-02，分别涉及索引四条用途的范围和证据正文一条漏计的链接。P6 为 8/8/0，技术待证 42 笔，完整本地 P9 与项目运行均为 NOT_RUN。

X15 核对正式 262、执行提交 5d728b2a17cd 的六件、作者本人 G04 停笔及 MYOS2-LEAD-002-CODEX-REVIEW-192 的署名原件后，采纳技术裁定 PASS_BOUNDED_SOURCE_MODEL 和正式裁定 RETURN_DOCUMENTATION。旧双图两个入口及七条源码用途分别达到判闭条件，R191-01、R191-02 签闭。R192-01 要求四条索引用途分别指到实际数据，R192-02 要求补记证据 L1498 的中间链接并从原三件复得正文链接数 83、67、160。

MYOS2-LEAD-002-CODEX-EXEC-52 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7672302047)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-192 提交。MYOS2-A-X15 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-193 提交[后继合同](../263-kernel-ata-flush-capability-contract.md)。

以下为独审原件，SHA-256 短12 为 `4c038717dc43`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-TASKFILE-ADDRESS-192
record_type: independent_static_technical_review
evidence_class: 固定 Git、原始回读、署名裁定、两种 YAML 读取器和独立普通值复算
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-192
reviewer_task_id: 01a26f69-5f9c-7860-a97c-b8207344094a
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
lead_short12: 5390b44ae1b7
reviewed_exec_short12: 5d728b2a17cd
reviewed_exec_parent_short12: bca848e9ff22
reviewed_author_task_id: 01a26f49-2347-79e3-813d-87c9c78b30a9
contract_designer_task_id: 01a26f3c-2ed9-79c0-9638-60cf9c5fa448
author_G04: PASS
author_stopped_at: '2026-12-13T20:37:29+08:00'
author_proof_sha256_short12: 9afb7024e897
read_channel: mixed
read_channel_detail: 本人从固定 Git 与本地治理材料读取原字节，从留存 API 原始响应重核 Contents、Blob、分支、两 PR 分页及唯一回执。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- mykernel/drivers/ata/libata-sff.c
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata.h
- mykernel/include/linux/block/blk_types.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- mykernel/include/linux/kernel/log2.h
- agent-workspace/README.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
guidance_readback:
  project_documents: 16
  work_order_last_line: 610
  personal_entries: 28
  MA: MyOS2 已采用 1.1-r10.359 共用 01–14、16 全文及接收配套
  Mne: 指定局部接收、交接及命名
status: final
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
reviewed_author_P6: 8/8/0
independent_recheck_P6: 8/8/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
closed_items:
- R191-01
- R191-02
D00:
- R192-01
- R192-02
deferred_technical_ids: 42
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
open_questions:
- MyOS2:192:U192-01。与固定源匹配的构建配置、头及装入对象待证。
- MyOS2:192:U192-02。同设备同命令的任务文件原值、高位取得条件、段前值和实际消费者时点待证。
- 40 笔既有技术待证继续沿用其完整 ID 和原重开条件。
---

# 第 192 批 ATA 任务文件地址独立裁定

**技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定为 `RETURN_DOCUMENTATION`。** 八组题给字段的两路地址、六处 Markdown 汇总行和三个 YAML 合计键均复算相合。R191-01、R191-02 分别签闭。当前 D00 为 **R192-01、R192-02**，涉及索引四条用途的取数范围和作者正文链接自检的一处漏计。作者与独审的 P6 均为 **8/8/0**。[正式合同与验收条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L261-L272)

## 审阅对象与取证方式

本席为 MYOS2-LEAD-002-CODEX-REVIEW-192，实例 `01a26f69-5f9c-7860-a97c-b8207344094a`。派单显示 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。262 设计实例为 `01a26f3c-2ed9-79c0-9638-60cf9c5fa448`。作者 MYOS2-LEAD-002-CODEX-EXEC-52，实例 `01a26f49-2347-79e3-813d-87c9c78b30a9`，派单显示 `gpt-6.2-sol / max`。MYOS2-A-X15 统一协调和发表。[合同指定的职责及回避](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L280-L283)

本席从固定 Git 对象取得 `lead@5390b44ae1b7` 同轮的 262、191 裁定和检查点。三个对象的 Git Blob 短 12 分别为 `c828c727f65f`、`293a5dd82c8a`、`4bc83b58b4be`。旧裁定从 L89 开始逐字嵌入 30,728 字节的署名原件，SHA-256 短 12 为 `bf5ccb9b97eb`。复核原署名 L7–10 对应发表 L95–98，原裁定 L88–96 对应 L176–184，两项退回分别落在 L263–265 和 L267–269。X15 的采纳与当时 1/5 的交接点可另行定位。[191 裁定与采纳](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L77-L98) · [当时的 D00 及裁定](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L176-L184) · [两项退回原文](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L263-L269) · [同轮检查点](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L80-L101)

作者本人 G00 为上海时间 20:05:52，G04 为 20:37:29。核回作者原停笔证明 SHA-256 短 12 `9afb7024e897`，状态为 `READY_FOR_MAINLINE_REVIEW / STOP_WRITING`。本席复读作者和主线两套留存的固定 Contents、活动 Contents 与 API Blob 原始响应。六件与固定 Git、作者冻结目录及主线接收副本逐字一致，共 430,080 字节。单父提交 `5d728b2a17cd` 相对 `bca848e9ff22` 净增六件，原 2,476 个非树条目的路径、模式、类型和对象均相合，发表后为 2,482 个。[作者唯一正式交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7672302047)

| 已发表成品 | 字节 | Git Blob 短 12 | SHA-256 短 12 |
| --- | ---: | --- | --- |
| `MANIFEST.md` | 59579 | `5df7b98e8c1b` | `7e82662d73d7` |
| `kernel-ata-taskfile-address.md` | 32369 | `a55c1942af6d` | `992a0aa670fa` |
| `facts-and-boundaries.yaml` | 87001 | `80fd805da469` | `51c0c356e0ed` |
| `kernel-ata-taskfile-address-paths.dot` | 14168 | `3276b5282aed` | `a96da15ae75c` |
| `deferred-findings.yaml` | 156313 | `58841c9fb573` | `b01ced01cebc` |
| `evidence.md` | 80650 | `7c2c7fc9216d` | `f5d1535990e5` |

从首轮和停笔时的原始 API 分页都读到空页。PR16 两次均有 29 条顶评、1 条评审、0 条行评。PR17 的顶评从 385 增到 386，评审 30、行评 0，192 的发令标记两次各唯一，作者交付标记从 0 增到 1。四个完整 ref 各指向相应提交对象。固定 time 为 `a039d9803ade`，旧 master 为 `e8e60cd19540`，direct master 为 `265f8a5a04cd`。flags、panic 两个原句在 time 和旧 master 各自本侧均为 1、对侧均为 0。direct master 这两个 Blob 与 time 分别相同，P9.7 的实时排他条件据此记为未满足。[作者所列的金丝雀与范围](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1476-L1482) · [合同的两类分支对照](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L280-L285)

## 八案复算

第一路以 PyYAML 6.0.3 的 `safe_load` 读完整事实件。先依 L263–266 投影四个常规字段，再按外层 flags 的位 0 和内层控制地址选择高三字节，依源码的掩码和移位按位或，两次返回值各自从零起算。48 位高三项在左移 40、32、24 位前均有 u64 转换。第二路以 yaml 2.8.3 的 YAML 1.2 Core 读同一完整原件。用 flags 除 2 的余数、device 除 16 的余数及题给布尔列选字段，从高到低逐字节乘 256 加下一字节。两路均从 262 的八行原题核对 40 格带引号十六进制原拼写及 8 格布尔值。另逐案核事实三组共 72 格固定位宽输出的引号、值与宽度，复核两路追迹中的位或操作数及拼接串。[题给值与双算法](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L229-L244) · [字段与高位守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L256-L282) · [两种地址解码定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L83-L107) · [两路与最终八行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L991-L1030)

| 案 | 控制地址测试 | 写高位 | 段末高位 | 值改变 | 28 位地址 / 十进制 | 48 位地址 / 十进制 | 地址相等 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A01 | 未求值 | 假 | `000000` | 假 | `0000000` / 0 | `000000000000` / 0 | 真 |
| A02 | 未求值 | 假 | `000005` | 假 | `5123456` / 85079126 | `000005123456` / 85079126 | 真 |
| A03 | 假 | 假 | `123405` | 假 | `5123456` / 85079126 | `123405123456` / 20014632678486 | 假 |
| A04 | 真 | 真 | `000005` | 真 | `5123456` / 85079126 | `000005123456` / 85079126 | 真 |
| A05 | 真 | 真 | `800000` | 真 | `0000001` / 1 | `800000000001` / 140737488355329 | 假 |
| A06 | 未求值 | 假 | `00000F` | 假 | `FFFFFFF` / 268435455 | `00000FFFFFFF` / 268435455 | 真 |
| A07 | 真 | 真 | `FFFFFF` | 假 | `FFFFFFF` / 268435455 | `FFFFFFFFFFFF` / 281474976710655 | 假 |
| A08 | 真 | 真 | `000010` | 假 | `0ABCDEF` / 11259375 | `000010ABCDEF` / 279694831 | 假 |

按合同七个键的次序，案数为 8，控制地址求值 5，高位赋值 4，保留 4，赋回等值 2，地址相等 4，48 位地址超出 28 位上限 4。分别从每个解析器的源码路、格式路和最终明细重数，再按物理位置取事实三个汇总键、主表三行和索引三行。每处分别得 **8、5、4、4、2、4、4**。三个 YAML 键都有各自的实值行。[三个 YAML 合计键](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1027-L1030) · [主表三行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L648-L654) · [索引三行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1425-L1433)

A03 与 A04 的唯一题给差别为控制地址是否存在。A03 保留 `123405`，A04 写入 `000005`，28 位地址同为 `5123456`，48 位地址相应改变。A02 单独把 device 从 E5 换为 25，两者低半字节均为 5，两个地址和高位写入状态都与原行相同。该对照未计入八案。A07 和 A08 都执行高位赋值并写回原值。给定相同低 24 位 L，两个计算分别是 D×2²⁴+L 和 H×2²⁴+L，其中 D 是设备低半字节、H 是段末高三字节的数值。相等的充要条件是 H=D，逐案成立的是 A01、A02、A04、A06。[两项对照及逐案等值条件](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1032-L1050) · [八案逐项地址](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L629-L642)

按 ASCII 标识符边界、每词每行至多一次，重新枚举合同固定的三个文件集合。lead 历史主线的 Markdown/YAML/DOT 为 809/3/0 件，exec 历史结果为 587/383/183 件。五词在这两组各为零行。time 的 C/头文件为 205/632 件，`ata_tf_to_lba`、`ata_tf_to_lba48`、`hob_lbal`、`hob_lbah`、`ata_sff_tf_read` 各命中 2、2、4、4、4 行。16 个词与行的对应均对回定义、原型、字段声明或使用、操作表和注释。[检索口径与固定集合](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L223-L225) · [固定扫描的各行身份](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1052-L1087)

## 两项既有退回分别签闭

**R191-01 CLOSED。** 从新索引来源登记和正文各独立开始，均实际读到旧证据版本行、两图范围、C_ID 绑定原行及两条样例边。191 事实件为 112,623 字节，Git Blob／SHA-256 短 12 为 `fb89d8504415`／`0675824dbef9`。191 DOT 为 11,384 字节，短 12 为 `642952c8540a`／`67db02498c69`。两个入口各自恢复四个摘要和两个大小。旧合并入口 L449–463 单独取回时，仍为摘要 0/4、大小 0/2。[来源登记入口](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L992-L1104) · [索引正文入口](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1439-L1456) · [旧证据的两图版本](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L283) · [旧合并入口的实际内容](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463)

两次均按登记范围解析到旧事实的 15 个证据键、15 个节点、17 条边，另以 DOT 文本解析旧图。将 L911 的 C_ID 别名接回 L740 原锚，按三个节点字段、八个边字段逐项对齐。以 261 八案重新走各个首停条件并反推出全部旧边的有序案集。旧 `count.retain` 在 YAML L1195／DOT L150，案例为 M01–M06，键序为 FIXTURE、E01、E02、E03、E04。旧 `count.write` 在 L1196／L151，案例 M07、M08，键序 E03、FIELD。端点、种类、条件、值式、案序、键序和键定义与证据表的逐键固定源窗吻合。[事实图的两条旧边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1195-L1196) · [DOT 两条旧边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L150-L151) · [具名样例与逐键出处](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1473-L1490)

**R191-02 CLOSED。** 先取旧事实七项各自的 `uses.data` 和区间，再依次裁取固定源码，核回新事实 L938–944 和证据 L1498–1504。七个原行与四个参数位置的正反向对应均相合。[七项原判闭条件](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L205-L219) · [七条补正及四对参数](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L937-L949) · [证据表与原调用核单](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1492-L1524)

| 旧事实物理行 | 固定源码行 | 可在该段直接复得的数据 |
| --- | --- | --- |
| 198 | libata-core.c 110–117 | 四形参，dev 取 ap，选择内部 qc，保存 ap、dev，进入重置 |
| 199 | libata-core.c 119–124 | 从 *tf、buf、len 依次写 tf、buf、nbytes，随后调用发命令函数 |
| 200 | libata-core.c 126–143 | 局部 tf 声明与初始化，命令、协议、标志配置，最后给出四实参 |
| 201 | libata-core.c 143 | 具名调用和四个实参的原次序 |
| 261 | 公用 libata.h 587–613 | buf、ap、dev、tf、sect_size、nbytes、extrabytes、curbytes 的声明 |
| 262 | 公用 libata.h 1772–1788 | 清零三计数，设 sect_size，初始化 tf，再设 result_tf 两字段 |
| 277 | blk_types.h 32–37 | 两个缺省宏各有独立守卫，两者取缺省时为 512 B |

由调用和形参原行直接配出 dev → ata_dev_s *dev，&tf → ata_tf_s *tf，(void *)id → void *buf，SECTOR_SIZE → size_t len。形参中的设备用于选内部命令，tf 指向的值、buf 指针和 len 在重置返回后分别传给 qc 的 tf、buf、nbytes。旧 C01 与 C03 的有序证据键也对回 190 原行和 191 引用。[固定调用、形参与赋值顺序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L143) · [结构字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) · [重置体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [长度宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) · [旧命令键的对应](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L975-L980)

## 本批两图、引文和历史记录

192 的新图共有 16 个证据键、13 个唯一节点和 16 条唯一边。以事实 YAML 和 DOT 文本分别解析，节点三字段、边八字段、有向端点及有序列表逐一相合。由八个原始输入独立反推所有案集，11 条模型或源码路径边与 5 条空案集的声明及操作表边分别相合。外层标志为假而保留的是 A01、A02、A06。内层控制地址缺失的是 A03，三高字节写入的是 A04、A05、A07、A08。证据从 YAML L1132／DOT L220 抽取 `tf.retain_ctl_missing`，键序 FIXTURE、E05、HOB_SCOPE，从 L1133／L221 抽取 `tf.write_hob`，键序 FIXTURE、E05、E06、E07，均与两图全字段及逐键固定出处相合。索引的图版本、范围和样例入口分别核到证据头和成品原行。[新事实键和图](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1089-L1143) · [新 DOT 图](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address-paths.dot#L203-L231) · [证据头的实测版本与范围](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1246-L1320) · [两条示例及逐键取数](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1526-L1538) · [新索引的图入口](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1458-L1468)

P2 正式锚点只在证据件。逐一打开源码具名定义，用原始字节核对每窗以及紧随的断言。E01 至 E08 的字节／TAB／LF 依次为 144/3/3、104/3/3、143/4/4、148/8/4、70/3/2、126/12/3、48/12/3、51/16/5。全部窗口与合同指纹相合。按六件清单次序，正式锚点为 0、0、0、0、0、8，P1 命中各为零。本席复核了六件共 **87 笔对象版本、548 个登记区间**，并逐条打开三份 Markdown 正文的链接或取回评论及具名锚。下节单列标签与取数区间、作者自检计数的差异。[固定八窗及指纹](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L248-L259) · [八条正式引文和断言](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1358-L1465)

已逐个核对由 191 原件承接的 20 个文档全 ID 和 40 个技术全 ID，连同各记录旧字段、状态、出处和重开条件。191 具名签闭的三个 R190 项按原行和发表行分别核实，192 作者交付时共有 23 个已签闭文档 ID 和两个待独审的 R191 项。本裁定签闭这两个 R191 项。技术待证为 40 个历史 ID 加本批 `MyOS2:192:U192-01`、`MyOS2:192:U192-02`，合计 42 个。前者等待固定源所对应的实际构建配置、头和装入对象，后者等待同设备同命令的入段高位、采样条件、真实消费者和时点。完整本地 P9、项目执行、预处理、编译、链接、Graphviz、VM、真实 I/O 和安全测试均记为 `NOT_RUN`。[191 作者当时的状态与计数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L272-L276) · [192 作者的历史计数](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L709-L724) · [三笔具名签闭](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L1810-L1918) · [新增待证及总状态](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L3352-L3443)

## 本批 D00

**R192-01 OPEN。索引把四条具体取数用途登记到单行标题、输入或部分计数。** 本席分别从 `input_versions.*.uses` 和索引 L1419–1423 表内尝试，只裁取所登记区间。四条在两个起点都能打开相应文件，取回内容如下。第五条 DOT 入口在 L203 命中第一个图节点，图版本和完整范围已在专节独立通过。[五件目录的链接文字与目标](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1416-L1423) · [每项用途的行段规则](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L261-L272)

| 索引来源登记 / 正文 | 标签承诺的数据 | 单行实得 | 可核该数据的原位置 |
| --- | --- | --- | --- |
| L770 / L1419 | 正文和最终地址表 | 主表 L617 仅有标题，八案地址行 0/8 | 主表 L633–642 |
| L256 / L1420 | 七项补正、八案两路、对照、统计、YAML 图 | 事实 L992 只有 A01 的输入 | 七项 L938–944，两路 L1001–1017，对照 L1033–1034，汇总 L1028–1030，图 L1107–1143 |
| L797 / L1422 | 23 笔签闭、2 笔待独审、42 笔技术待证 | 延期件 L717 只给继承签闭数 20 | 同件 L719、L720、L723 分别给 23、2、42 |
| L424 / L1423 | 八个正式短窗、补正证据与两张图的实测 | 证据 L1356 仅有标题，正式窗 0/8，图版本与字节数 0/6 | 八窗 L1360–1465，旧项 L1471–1524，两图版本 L1246–1320 |

判闭条件为独审从补正来源登记和正文四条各自起步，复得标签所列数据。若文件目录采用导航标签，应把具体数据转入逐项命名的固定行段，并在两处直接定位。核八案地址、七项补正及两路与图、23/2/42、八窗及两个图的实际版本和字节数。原来的四个单行落点保留为本次差异依据。[主表的实际地址行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L633-L642) · [延期件的原计数](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L716-L723) · [证据的标题与首窗](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1356-L1371) · [事实的输入和两路起点](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L991-L1010)

**R192-02 OPEN。作者的正文链接复核少计了证据 L1498 的第二个链接。** 作者冻结自检短摘要为 `cfa956678f68`，索引、主表、证据所报链接数为 83、67、159。本席以 markdown-it-py 3.0.0 的 CommonMark 模式解析三份成品去除元数据头后的完整正文，按链接出现次数重数，得 **83、67、160**。证据 L1498 可解析出三个目标，依次为 191 事实 L198、固定 core L110–117、192 事实 L938。中间标签含 `ap->qcmd[ATA_TAG_INTERNAL]`。按作者自检的方括号匹配式复算，该行只识别第一和第三个链接。中间目标在证据正文仅出现一次，在证据来源登记中另有记录。本席已独立核回这个有效链接和源码内容，R191-02 的七项技术核单全部通过。[原始三链接行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1498) · [漏计链接实际打开的源窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117) · [该行对应的七项核单](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L937-L944) · [正文链接逐项复核要求](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L272)

判闭条件为在补正记录中注明三份已发表 Markdown 的固定版本、正文边界和逐次出现的计数口径，保留本批原作者 159 的记录。独审从固定原字节重数至 83、67、160，单独复得 L1498 三个链接及中间目标 L110–117 的字节，并对回该处来源登记。两个 D00 各自由后续具名独审判闭，42 笔技术待证按原 ID 接续。[七项用途所在的证据正文](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1492-L1504)

独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-192，实例 `01a26f69-5f9c-7860-a97c-b8207344094a`。可见配置 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。
