---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188
record_type: bounded_source_model_successor_contract
evidence_class: 第187批具名裁定与采纳、固定发布字节、表内原行、固定内核源码和普通整型值模型
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-188
designer_task_id: 01a269eb-d4b3-7641-8930-1eaeefcd83f4
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
coordinator_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
exec_parent_short12: c7ec472fb901
lead_design_base_short12: 0887d2907f15
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: 187 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: PENDING_X14_RELEASE_READBACK_AND_DISPATCH
future_author_assignment: UNASSIGNED
future_author_G00: NOT_TAKEN
future_independent_reviewer: UNASSIGNED
authorized_window:
- 184
- 185
- 186
- 187
- 188
- 189
- 190
stop_before_author: 191
adopted_187_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_187_formal: RETURN_DOCUMENTATION
adopted_review_sha256_short12: add4ad286260
adopted_reviewer_task_id: 01a269e0-a7dd-7bf1-a386-f262c0cb1e1b
D00:
- R187-01
closed_in_187:
- R186-01
- R186-02
inherited_document_closures: 16
inherited_technical_gaps: 32
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/
six:
- MANIFEST.md
- kernel-ata-identify-capacity.md
- facts-and-boundaries.yaml
- kernel-ata-identify-capacity-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md
  contract: agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-fat-alias187-reviewed-ata-capacity188.md
read_channel: mixed
read_channel_detail: 设计者从固定 Git 对象取实际原字节，并独立 GET 四个完整 GitHub ref 及其提交、187 执行六件与同轮发令三件的固定 Contents。两 PR 正文和全页讨论另按执行发表归档复读。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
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
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-bitmap186-reviewed-fat-alias187.md
- agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md
- mykernel/include/linux/drivers/ata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/libata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/include/linux/fs/fat.h
- mykernel/fs/fat/namei_vfat.c
source_locators:
  A: mykernel/include/linux/drivers/ata.h | a039d9803ade | Blob 3914125da6b4 | SHA-256 5a395f378934 | L39–82、L558、L575–584、L686–692、L939–948
  C: mykernel/drivers/ata/libata-core.c | a039d9803ade | Blob 7a887ba536b6 | SHA-256 024bf7b1c0ed | L66–81、L220–225、L291–299、L333
  D: mykernel/include/linux/drivers/libata.h | a039d9803ade | Blob 5dc4e0c52afc | SHA-256 6f97920a0ea2 | L953、L978–980
  T: mykernel/include/linux/kernel/asm-generic/int-ll64.h | a039d9803ade | Blob 101d49bbd30f | SHA-256 e169e4f1c4f8 | L11–21
  U: mykernel/include/uapi/asm-generic/int-ll64.h | a039d9803ade | Blob 14802a5ae5f4 | SHA-256 99eec9bd74a3 | L23–35
  F: mykernel/scripts/options_flags.cmake | a039d9803ade | Blob 6019436417ad | SHA-256 67d64e8ae02f | L16–42
  P: mykernel/debug/panic.c | a039d9803ade | Blob 2e9d5b195559 | SHA-256 08104a5fa836 | L72–81
  H187: mykernel/include/linux/fs/fat.h | a039d9803ade | Blob 2e27019fd65d | SHA-256 14bde1c6a4a9 | L235–243
  V187: mykernel/fs/fat/namei_vfat.c | a039d9803ade | Blob ab8f748f3b82 | SHA-256 6542e80090fd | L159–181
direct_ref_readback:
  start: '2026-12-12T19:05:56+08:00'
  end: '2026-12-12T19:05:59+08:00'
  refs/heads/agent/MYOS2-LEAD-002: 0887d2907f15
  refs/heads/claude/dazzling-cori-q0dnyt: c7ec472fb901
  refs/heads/time: a039d9803ade
  refs/heads/master: 265f8a5a04cd
branch_canary_quotes:
  time:
    F: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    P: "\tthis_cpu = smp_processor_id();"
  historical:
    F: "\t-m64 -mcmodel=large -fPIE \\"
    P: "\tthis_cpu = raw_smp_processor_id();"
  direct:
    F: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    P: "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
guidance_readback:
  project_documents: 16
  work_order_last_line: 610
  common_rules: MA 1.1-r10.359 共用01–14、16全文 L1–572及接收配套
  Mnemosyne: 本批接收、交接和命名适用段
  personal_ledger_count: 28
  personal_ledger_sha256_short12: ad6705d4b8df
open_questions:
- R187-01 待 188 独审从两个表旁各自取原行，复算七案与十二项合计。
- 沿用 32 条技术待证。ATA 容量计算的活动翻译环境、真实传入的识别字及字段写后值留待相应证据。
published_input_locators:
  agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md: 0887d2907f15 | Blob 2da8cfcd5815 | SHA-256 5d121d16803e | L29 CORE-KERNEL-BITMAP-COMPLEMENT-186 | L76–81、L308–319 | 186 已发表采纳及当时开放的旧两项
  agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-bitmap186-reviewed-fat-alias187.md: 0887d2907f15 | Blob f4f31381c8c5 | SHA-256 0bd07250b50e | L31 CORE-KERNEL-BITMAP-COMPLEMENT-186 | L79–96、L105–112 | 187 发令和历史状态
  agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md: 0887d2907f15 | Blob bac242a091f9 | SHA-256 9dac460c2c29 | L4 CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 | L254–267、L272–309 | 具体旧题设、原窗和表旁定位条款
  agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md: c7ec472fb901 | Blob 0869a8e9617b | SHA-256 fe1709860831 | L4 CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 | L1–4、L658–705 | 发表物身份及最终五件索引
  agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md: c7ec472fb901 | Blob fabccb98618e | SHA-256 89134dc7deba | L4 CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 | L216–232、L308–333 | R187-01 旧七案与合计
  agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml: c7ec472fb901 | Blob 9b85d338e083 | SHA-256 0f882f9f65e0 | L3 CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 | L195–715、L717–728 | 逐案原段和十二个具名字段
  agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot: c7ec472fb901 | Blob cfd28cf2a2b0 | SHA-256 a4f5272db77a | L3 CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 | L1–6、L177–209 | 发表物身份和图的物理区间
  agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml: c7ec472fb901 | Blob 9e1ff679245e | SHA-256 ccc0bdf06a36 | L3 CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 | L277–304、L305–453、L454–905、L907–940 | 旧作者状态、历史签闭及待证、187 新增待证
  agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md: c7ec472fb901 | Blob 556269272049 | SHA-256 9761ef1c8fd2 | L4 CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 | L337–353 | 两原件版本及已存在的 187 辅助读数
project_rules_version: 0887d2907f15 | 16 份现行项目规范按 guidance_readback 所记范围独立取读，逐件原字节记在本席读账
---

# 第 188 批合同　从 ATA 识别字确定设备容量

维护者拿到一组已经解码的 ATA 识别字时，怎样知道内核从哪几个字取得扇区数，为什么退回另一种容量表示？本批将能力判断、两种整数拼接、两组几何乘积和最终字段写入放在一张七案表中。另在新主件的两个旧表旁补齐第 187 批的出处。交付范围为阶段 2 的六件静态分析材料。[容量选择函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L81) · [字段回填](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L333)

## 第 187 批裁定与补正

X14 已采纳 MYOS2-LEAD-002-CODEX-REVIEW-187 的具名原件，原件 SHA-256 短 12 为 `add4ad286260`。技术裁定 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定 `RETURN_DOCUMENTATION`。R186-01、R186-02 已由该席分别判闭。现有文档未结仅 R187-01。187 作者本人在 `exec@c7ec472fb901` 完成 G04，上海时间 18:50:20 停笔。257 合同、186 采纳及发令检查点在 `lead@0887d2907f15` 同轮发表。[187 具名独审与采纳](reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md) · [257 的表旁要求](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L302) · [作者正式交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7650223504)

187 主件 L308 和文件头已登记事实件与版本。七案 L316–322 和汇总 L332 的数据与已发表事实件相符，两张表旁缺各自用到的物理行。188 作者在新主件追加两个小节“R187-01 七案原行”和“R187-01 汇总原行”。原主件和事实件的原身份均为 `CORE-KERNEL-FAT-ALIAS-CHECKSUM-187`，主件在 L4，事实件在 L3。[旧主件头部登记](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L216-L232) · [旧七案表](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L314-L322) · [旧汇总表](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L330-L332)

| 187 固定原件 | 提交 | Git Blob 短 12 | SHA-256 短 12 | 字节 |
| --- | --- | --- | --- | ---: |
| [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md) | c7ec472fb901 | fabccb98618e | 89134dc7deba | 17955 |
| [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml) | c7ec472fb901 | 9b85d338e083 | 0f882f9f65e0 | 36774 |

七案小节重现原主件的七行，每行保留该案原别名、长度、两路返回／进位、字节读数、递推、构槽校验、原序号、长槽终态、短槽及总槽。给原表增加一列，单元格内放该行对应的两个固定链接，直接点开即可见旧主件原行和同案事实原段。两个链接的目标如下。

| 案 | 旧主件原行 | 旧事实件原键与物理行 |
| --- | --- | --- |
| C01 | [L316](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L316) | [cases.C01　L195–237](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L195-L237) |
| C02 | [L317](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L317) | [cases.C02　L238–280](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L238-L280) |
| C03 | [L318](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L318) | [cases.C03　L281–365](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L281-L365) |
| C04 | [L319](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L319) | [cases.C04　L366–450](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L366-L450) |
| C05 | [L320](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L320) | [cases.C05　L451–535](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L451-L535) |
| C06 | [L321](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L321) | [cases.C06　L536–620](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L536-L620) |
| C07 | [L322](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L322) | [cases.C07　L621–715](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L621-L715) |

汇总小节单列原表的十二个字段名和值。把下面两个链接放在同一行末的来源格内。原主件的行标签是 `C01–C07 合计`。事实件 L716 是键名，十二个真实数值逐项在 L717–728。[主件 L332](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L332) · [facts-and-boundaries.yaml · totals L717–728](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L717-L728)

**R187-01 的判闭条件。** 188 独审分别只取这两张补正表。按每个来源格的路径、固定提交、起止行和案键取原字节，并核上表两种摘要。从 257 的七个原输入和固定 FAT 函数独立推校验、进位及长短槽，逐字段核新表、旧主行和各案对应事实段。汇总按具名十二列比较三处值与逐案累加。从实物报告行对数 7/7、合计行 1/1、字段 12/12、两端错指及数值差异。再单独检查两张表均有可打开的行段。就算值未变，把 C07 的链接临时换成 C06 的段，检查须识别案键错误。把汇总链接缩到 L727，检查须指出遗漏 `slots_total`。两次对照都只改内存副本。两处均达标才由独审单签，作者标记 `OPEN / 已补正，待独审`。[257 原输入](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L258-L264) · [校验函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L235-L242) · [槽构造](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L159-L181)

## 七组 ATA 识别字

固定 lead 主线目录的 797 份 Markdown 和固定 exec 本工单目录的 575 份 Markdown 中，以完整标识符 `ata_id_n_sectors`、`ata_id_current_chs_valid`、`ATA_ID_LBA_CAPACITY_2` 逐一检索，三者在这两处均为零命中。188 交付的增量是四种容量来源的选择、短路位置、数值形成及写入同一字段的解释。[字下标定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39-L82) · [容量判断](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L81)

**题设。** 每案独立复位。输入是有效、足长、静止的 256 个普通 `u16` 数值，按数组下标给出。题设 `u16/u32/u64` 分别为 16/32/64 位，`int` 为 32 位，CHS 两次乘法中间值均可表示。设有效对象的 `n_sectors` 起值为 9，取 `ata_dev_configure` 中 `id=dev->id`、L295 清零、L333 回填这一段在给定条件下的字段历史。单位为扇区数。输入不涉及线缆字节序、磁盘扇区号或扇区字节数。[数组与字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L953-L979) · [id 来源](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L220-L225) · [候选类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L15-L21) · [基础类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L23-L35)

各案固定 `id[1,3,6]=(20,4,17)`、`id[54]=40`、`id[56]=63`，几何数用十进制。两字容量 `id[60,61]=(0x3456,0x0123)`。下表依次给字 49、83、53、55 以及 100 至 103，未列的数组元素均为零。字 55 是十进制，余列为十六进制。

| 案 | 字 49 | 字 83 | 字 53 | 字 55（磁头数） | 字 100、101、102、103 |
| --- | --- | --- | --- | ---: | --- |
| A01 | 0200 | 4400 | 0001 | 16 | 5678 1234 0001 0000 |
| A02 | 0200 | 0400 | 0001 | 16 | 5678 1234 0001 0000 |
| A03 | 0200 | 4400 | 0001 | 16 | 0000 0000 0000 0000 |
| A04 | 0200 | 4000 | 0001 | 16 | 5678 1234 0001 0000 |
| A05 | 0100 | 4400 | 0001 | 16 | 5678 1234 0001 0000 |
| A06 | 0100 | 4400 | 0001 | 17 | 5678 1234 0001 0000 |
| A07 | 0100 | 4400 | 0000 | 16 | 5678 1234 0001 0000 |

**按源码求值。** 从字 49 的第 9 位选择 LBA 或 CHS。LBA 分支依次查字 83 的高两位、四字容量非零、字 83 的第 10 位。按分支取字 100–103 或 60–61。CHS 分支依次查字 53 的最低位、当前柱面与磁头非零、磁头至多 16、每道扇区非零，再用所选三字计算。七案均按判断顺序填写 `真／假／未求值`，注明所取字下标、四字或两字的位权贡献，或 CHS 两次乘法的中间值，随案记录返回及 `9 → 0 → 返回值`。统计四字表达式时包括能力判断中的非零检查与最终取值各自的源码求值。此计数的单位是源码表达式，条件列反映规定控制流。[LBA48 条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L686-L692) · [二字与四字](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L584) · [CHS 短路](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L939-L948)

**独算。** 单独按位号和模除构造能力真值，以决策表选四类候选来源。两字／四字按下标从高向低，以 65,536 为基数连乘累加。几何数按每柱面的磁头数和每道扇区数分组相加。对照每案的来源、值、字段三态。将 A02、A03、A04 并列，解释相同的两字结果分别在哪一关转入。将 A05、A06 并列，核磁头取 16、17 时所选的两组几何字段。A07 显示 CHS 有效位较早截断。两种方法复用题给数组，各自形成选择与数值。

七行主表每案只需一行，含判断序列、所取来源／下标、两种计算的扇区数、两处写入和事实原行。事实件保存中间量。新汇总表只需一行，列案例、四字、两字、当前 CHS、默认 CHS、四字合成求值、两字合成求值、CHS 返回乘积、清零写和结果写十项。按案统计 `CHS 返回乘积`，每个入选的三因数乘积计一次。作者与独审均从最后的七行明细再汇总并反查成品十项，按字段报告差异。

## 九个原字节窗口

仅 `evidence.md` 载正式源码引文。按 P2 逐条给仓库路径、定义符号、原样的 1–5 个物理行及可由该窗口直接核回的断言。保留 TAB、空格、反斜杠和 LF。下表的 A、C 是文件头 `source_locators` 中的实际源文件，都取 `time@a039d9803ade`。[ATA 头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L558) · [ATA 核心](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66)

| 窗口 | 文件及符号 | 物理行 | 字节／TAB／LF | 原窗 SHA-256 短 12 | 断言范围 |
| --- | --- | --- | --- | --- | --- |
| E01 | A · `ata_id_has_lba` | [L558](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L558) | 66/3/1 | `47f6df956cfb` | 字 49 的第 9 位选择 LBA 分支 |
| E02 | A · `ata_id_has_lba48` | [L687–691](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691) | 180/12/5 | `2ba78aa07c7d` | 先验字 83 的有效标记，再验四字非零，最后取支持位 |
| E03 | A · `ata_id_u32` | [L575–578](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578) | 102/22/4 | `9cce2c2952f6` | 两个 16 位字先转为 u32，再移位组合 |
| E04 | A · `ata_id_u64` | [L580–583](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L580-L583) | 138/22/4 | `8374c905bad5` | 四个字依次贡献结果位 48、32、16、0 起的各段 |
| E05 | A · `ata_id_current_chs_valid` | [L943–947](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L943-L947) | 307/28/5 | `2b0255febd66` | 有效位、当前柱面、磁头非零、磁头上限、每道扇区依次短路 |
| E06 | C · `ata_id_n_sectors` | [L68–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L68-L72) | 158/11/5 | `009cb69af3e7` | LBA 分支在两种容量字组之间选取 |
| E07 | C · `ata_id_n_sectors` | [L75–79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L75-L79) | 167/16/5 | `c88bcdc21f6f` | 两个 CHS 返回式各取一组柱面、磁头、每道扇区 |
| E08 | C · `ata_dev_configure` | [L295](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L295) | 22/3/1 | `049d05b46b3d` | 容量字段先清零 |
| E09 | C · `ata_dev_configure` | [L333](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L333) | 41/2/1 | `f8ffcf76d2ff` | 容量计算结果写回同一字段 |

## 六件成品与复核

唯一目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/`。按下表顺序冻结。相同计算明细在事实件保留一份。读取同批文件的成品在自己头部列直接来源的仓库相对路径、Git Blob 与 SHA-256 短 12、字节数、原身份键、身份行和实际取数行。跨批文件同时标固定提交。正文中表格的“原行”格链接到对应文件及确切数据行，指向同批文件时可用同目录相对链接和物理行锚。文件名和两个摘要足以绑定发表前的同批字节，实际发表提交由本人 G04 补入外置回执。

| 冻结成品 | 本件内容与直接取数位置 |
| --- | --- |
| `facts-and-boundaries.yaml` | 从 258 题设和源码建立 `cases`、`totals`、图节点及边。保留七个命名案、九个判断及两路数值。在图中标示字 49 分流、字 83 的三项条件、当前 CHS 的条件、四种容量来源及前后字段写入。 |
| `kernel-ata-identify-capacity-paths.dot` | 取冻结事实件的节点、边两段。各节点列 `id,label,kind`，各边列 `id,source,target,kind,condition,value_expr,case_ids,evidence_keys`。用共享分支边表达条件和所经案例，保留列表顺序。 |
| `kernel-ata-identify-capacity.md` | 新七案表每案末列直接指向事实件的本案数据行。新合计行末列直接指向其十项合计。另载 R187-01 的旧七案、旧合计两张补正表，每行两端如前。旧表、新表的数值在主件各出现一次。 |
| `evidence.md` | 放九窗。头部各列事实件、DOT 的最终双摘要及节点和边的实际行。在图复核处给出两种载体的可定位行，仅摘两条边，例如 A02 提前转两字和 A06 转默认 CHS。分别从实际两件解析同一边的值和案例集合。 |
| `deferred-findings.yaml` | 从冻结新主件取 R187-01 的两张表的真实数据行，给出状态、独审条件。历史项取固定 187 延期件与本轮发表的具名签署。另列本题新技术待证。 |
| `MANIFEST.md` | 最后从上述五个成品各取实际版本及用途行。对主件分列两张新表与两张旧补正表的实际行。对两图分别给节点／边区间。索引本身由外置收据绑定。 |

**逐件核实。** 六件各填实际 `task_id, track_id, followup_id, record_type, evidence_class, produced_by, model_per_owner, date, base_snapshot, inputs_read, status, open_questions`，作者署本人规范身份、后台实例 UUID、可见型号与档位、认证状态、发表人。Markdown 用 YAML 前置头，YAML 用根字段，DOT 用顶部可解析注释。按每件正文、图、表和自检实际读取过的固定输入逐项检查。已发布项目原件标版本、原身份／符号和物理行，实际读到的私有材料另记私有读账。将导航和实际取数的用途写清。上游改动后按依赖更新直接消费者的版本与行号。

**复核方式。** 作者自检与停笔后的独审分别从冻结六件按实际行读取，明细对主表 7/7、合计 1/1（十字段），另报旧补正 7/7、1/1（十二字段）。每次检查表内链接先解出文件、版本、物理行，再核该段确有指定案键和全部字段。验证索引的每个用途所列范围覆盖真实取数行。分别解析事实件和 DOT 的全量节点、边、证据键与实际附加字段。先查重复 ID、缺端点和未解证据键，再按 ID 逐字段核含嵌套值与列表顺序。图的工程语义由独审从固定源码和七案另核，包括四种结果均可达、每条有条件的边包含恰当案例、两次容量写入的位置。记真实条数和差异。证据与索引只需给检验结论和抽样入口。

历史文档签闭共 16 项。187 延期件的 `inherited_document_closures` 有 14 项，另两项 R186-01、R186-02 的签闭分别在 187 具名原件 L145、L147。嵌入采纳文后的物理行于发表时实取。技术待证为 187 延期件的 30 条继承项加 U187-01、U187-02，共 32 条。延期件逐条保留完整原 ID、类别／状态、原签署或证据版本、该条实际行或唯一键，以及重开条件。共享版本表可复用。沿每条定点应能还原前提、已知、未知、影响、静态／运行边界。新列 `MyOS2:188:U188-01`（活动头、翻译环境与链接产物）和 `MyOS2:188:U188-02`（实参识别字、写入前后设备字段）。分别写明可重开的具体证据。[历史签闭](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L305-L453) · [继承技术项](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L454-L905) · [187 的两项新增](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L907-L940) · [187 签署](reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md)

## 分支证据、交付与验收

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P1 对六件和公开摘要检查连续 40 位十六进制与私人绝对路径。P2、P6、P9.1–5 及 P9.13 逐窗核定义体、原字节与断言，按六件清单顺序正式标签数应为 0、0、0、0、0、9，九窗核回时 P6 为 9/9/0。P3、P9.7–8 取分支证据、读取通道和公约整句。P4 及 P5、P9.6 限所取文件和检索范围，外部主张按协议定位。P7 记录缺口，P8 在新批成品内追加补正，P9.9–12 及 P10–P13 按材料种类、出处、数量和署名核验。完整本地 P9、预处理、编译链接、项目程序／脚本、Graphviz、VM、实机、真实 I/O 与安全测试均为 `NOT_RUN`。[协议](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/tasks/00-gpt-task-protocol-v2.md) · [工作令第 31 条](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610)

设计席在上海时间 19:05:56 至 19:05:59 独立 GET 四个完整引用及各自提交，逐项核树与父序。lead、exec、time、direct master 的短 SHA 依次为 `0887d2907f15`、`c7ec472fb901`、`a039d9803ade`、`265f8a5a04cd`。历史金丝雀中，time 与旧 master `e8e60cd19540` 的 flags（L41/L40）、panic（两侧 L79）分别本侧 1 次、对侧 0 次。实时 master 的对应两个 Blob 与 time 同一，原句均两头各 1 次。direct master 树 `6573fbc8756d` 的工作区 149 项来自第一父旧 master，其余 1,107 项来自第二父 time。P9.7 的实时文本排他条件失效，实时身份取完整 ref 和提交。[time 的 flags](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [旧 master 的 flags](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [time 的 panic](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [旧 master 的 panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [实时 master 提交](https://github.com/08822407d/MyOS2/commit/265f8a5a04cd)

187 发表归档时间为上海时间 18:49:50。两 PR 正文长度分别为 65,532、65,507 个 UTF-16 单元，缓存 base 提交均为 `de3bb1df906a`。#16 Open/Ready，顶评／评审／行评 24/1/0。#17 Open/Draft，376/30/0，顶评分页 100、100、100、76、0。各类讨论均已读到首个空页。该归档与设计席独立取回的九份固定 Contents 各有取证时刻。G00 以届时实取结果为准。[PR 16](https://github.com/08822407d/MyOS2/pull/16) · [PR 17](https://github.com/08822407d/MyOS2/pull/17)

1. X14 在原 lead／PR 发表 187 具名采纳、258 及检查点并回读。窗口现为 3/7，X14 首发设计计数 18。本轮三件真实发表并完成 G04 后计 4/7、19，188 作者仍另待实名派单。

2. X14 按第 31 条另派 `gpt-6.2-sol / max` 作者。作者本人读现行 16 项与工作令至 L610、MA 共用十五条全文及接收配套、Mne 适用局部、本批实际发表的合同、采纳和检查点。本人首次 G00 按新 lead 取三件、核具名原件摘要、四个完整 ref 与提交、PR 正文及三类讨论至空页、唯一任务发令和本人正式交付标记此前为零，核唯一执行父 `c7ec472fb901`、空结果目录与单写锁。身份或基线漂移时先保全，核受影响对象。

3. 作者 G01–G03 私下冻结六件及自检，交 X14。X14 是唯一正式写者，写前再核头、讨论、锁。单父 `c7ec472fb901` 现有 2,452 个非树项，仅增新目录六件，`force=false`。按 63 号先核远端效果，再在暂态失败时按约 10、20、40 秒恢复并遵守服务间隔。发表后原作者本人重取实际提交及父、活动／固定 Contents 和 API Blob、旧树、两 PR 全页讨论与唯一正式回执，完成 G04 及 `READY_FOR_MAINLINE_REVIEW / STOP_WRITING`，主线验收此时 PENDING。[暂态写入规程](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L39-L66)

4. 作者停笔后，X14 另派未参与 188 设计、写作或修订的 `gpt-6.2-astra / max` 独审。独审从发表对象独立复核，对技术结论、正式裁定、R187-01 和 D00 分别署名。主线核署名、对象及范围后采纳，再由另一设计者起草后继。窗口到 190 批裁定与 191 合同发表并回读后以 7/7 暂停，停在第 191 批作者派单之前。

设计署名 `MYOS2-LEAD-002-CODEX-DESIGN-188`，实际后台实例 `01a269eb-d4b3-7641-8930-1eaeefcd83f4`，派单可见 `gpt-6.2-astra / max`。主线发表人 `MYOS2-A-X14`，实例 `01a22f30-ddbe-7641-aeca-413102bb53f7`，派单登记 `gpt-6.3-astra / ultra`。后台独立认证 `UNATTESTED`。
