---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190
record_type: bounded_source_model_successor_contract
evidence_class: 已采纳的第189批具名裁定、固定源码和既有成果原字节、普通标识字的两套计算
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-190
designer_task_id: 01a26a44-e73f-7552-99df-f06eeb1e3697
produced_by: gpt-6.2-astra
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
exec_parent_short12: e8a607809191
lead_design_base_short12: 476080339aea
direct_master_short12: 265f8a5a04cd
historical_master_short12: e8e60cd19540
status: final
current_stage: 189 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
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
adopted_189_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_189_formal: PASS_PENDING_LOCAL
adopted_reviewer_task_id: 01a26a3a-9ba3-7bf2-9dfc-1fab72e219ef
adopted_review_sha256_short12: ed6f944b806e
D00: []
closed_in_189:
- R188-01
- R188-02
- R188-03
inherited_document_closures: 20
inherited_technical_gaps: 36
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/
six:
- MANIFEST.md
- kernel-ata-sector-geometry.md
- facts-and-boundaries.yaml
- kernel-ata-sector-geometry-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-disk-naming189-reviewed-ata-sector-geometry190.md
  contract: agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
read_channel: mixed
read_channel_detail: 本人 GET 四个完整 ref 及各自提交、189 合同和上轮采纳及检查点、189 执行六件的固定 Contents，与本地固定 Git 对象逐字核对。PR 正文及讨论取自 189 发表后的只读归档。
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
- agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-capacity188-reviewed-ata-disk-naming189.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/evidence.md
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/block/blk_types.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
guidance_readback:
  project_documents: 16
  work_order_last_line: 610
  common_rules: MA 1.1-r10.359 共用01–14、16全文 L1–572 及接收配套
  Mnemosyne: 任务局部的接收、交接与命名
  ledger_items: 28
  ledger_sha256_short12: d4f752d581f3
source_locators_format: 仓库相对路径 | 提交短12 | Git Blob短12 | SHA-256短12 | 字节数 | 原身份物理行 | 本件取数物理行
source_locators:
  I259: agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md | 476080339aea | 692433f67674 | 7e9898755257 | 38779 | 身份 L4、L7 | 取数 L40–50、L163–196、L207–211、L230–258
  S188: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md | 476080339aea | a3f3d9e92faf | 3aaa10cfa317 | 29181 | 身份 L31、L94、L97 | 取数 L79–85、L249–261
  K189: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-capacity188-reviewed-ata-disk-naming189.md | 476080339aea | 3e5e0f22971a | b0c33defa95a | 7954 | 身份 L33 | 取数 L70–84、L88–106
  M189: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/MANIFEST.md | e8a607809191 | 72accaa7a585 | 57b6ff57ce38 | 29591 | 身份 L4、L9 | 取数 L637–650、L652–685
  B189: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md | e8a607809191 | 1f69ab6e1258 | c0c8e1132bd3 | 11353 | 身份 L4、L9 | 取数 L190–211、L213–226
  Y189: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/facts-and-boundaries.yaml | e8a607809191 | a5232bb9b3a9 | f7890cc008a0 | 27700 | 身份 L3、L8 | 取数 L113–128、L739–766、L857–915
  T189: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming-paths.dot | e8a607809191 | 1e7f5dd2c5eb | 4ed20d339e54 | 8770 | 身份 L4、L9 | 取数 L48–92
  D189: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | e8a607809191 | cbf9e9cb4833 | 9a332a0f31e3 | 81932 | 身份 L3、L8 | 取数 L666–719、L752–1306、L1307–2124、L2125–2190
  E189: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/evidence.md | e8a607809191 | f3c388a9df8e | 5cf2ec538f90 | 12937 | 身份 L4、L9 | 取数 L235–324、L326–350
  A: mykernel/include/linux/drivers/ata.h | a039d9803ade | 3914125da6b4 | 5a395f378934 | 35708 | 身份 L30、L83、L85、L645、L656、L676 | 取数 L25–31、L82–86、L645–664、L675–684
  L: mykernel/include/linux/drivers/libata.h | a039d9803ade | 5dc4e0c52afc | 6f97920a0ea2 | 72567 | 身份 L587、L609、L1772 | 取数 L587、L607–613、L1772–1788
  C: mykernel/drivers/ata/libata-core.c | a039d9803ade | 7a887ba536b6 | 024bf7b1c0ed | 14040 | 身份 L110、L126 | 取数 L110–124、L126–143
  B: mykernel/include/linux/block/blk_types.h | a039d9803ade | a376f0aed591 | 7b9303e8ab77 | 17648 | 身份 L33、L36 | 取数 L32–37
  F: mykernel/scripts/options_flags.cmake | a039d9803ade | 6019436417ad | 67d64e8ae02f | 2658 | 身份 L39、L58 | 取数 L16–23、L39–51、L58–70
  P: mykernel/debug/panic.c | a039d9803ade | 2e9d5b195559 | 08104a5fa836 | 6472 | 身份 L79 | 取数 L72–81
  FH: mykernel/scripts/options_flags.cmake | e8e60cd19540 | 69f129d529fe | fb42dce04a4a | 2546 | 身份 L38 | 取数 L40
  PH: mykernel/debug/panic.c | e8e60cd19540 | a66882bf491d | 45f2862ffa29 | 6476 | 身份 L79 | 取数 L79
  FD: mykernel/scripts/options_flags.cmake | 265f8a5a04cd | 6019436417ad | 67d64e8ae02f | 2658 | 身份 L39 | 取数 L41
  PD: mykernel/debug/panic.c | 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 | 6472 | 身份 L79 | 取数 L79
  G18: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 476080339aea | 4d22d565ab9e | 87611ad53e68 | 9294 | 身份 L2、L4 | 取数 L47–62
  G31: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 476080339aea | ddc6117ded77 | 199d80aca4e3 | 90690 | 身份 L2 | 取数 L600–610
  G63: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 476080339aea | 2dd70d822b3b | a60f26834a71 | 6281 | 身份 L2、L4 | 取数 L30–67
  G79: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 476080339aea | 3b92828411e5 | 4170527390d2 | 6476 | 身份 L2、L4 | 取数 L41–59
  PROTO: agent-workspace/tasks/00-gpt-task-protocol-v2.md | 476080339aea | ebb0e304cf48 | 3a38f239f4a8 | 10239 | 身份 L4 | 取数 L13–39、L47–96
  CONV: agent-workspace/conventions.md | 476080339aea | ca21465d1319 | 78cf52c177ed | 6041 | 身份 L6 | 取数 L6
adopted_review_original:
  review_relative_to_contract: reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md
  stage: 189 具名原稿已冻结，同轮发表提交和发表行由190首次G00实取
  sha256_short12: ed6f944b806e
  bytes: 22607
  reviewer_instance: 01a26a3a-9ba3-7bf2-9dfc-1fab72e219ef
  identity_lines:
  - 4
  - 7
  - 8
  verdict_lines:
  - 89
  - 90
  - 91
  - 92
  - 93
  - 94
  - 95
  - 107
  three_closure_lines:
  - 141
  - 143
  - 152
  history_summary_line: 175
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical:
    flags: "\t-m64 -mcmodel=large -fPIE \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
open_questions:
- 既有36笔技术待证继承原ID和证据触发条件。
- 活动配置、头文件、翻译、对象及链接证据待取得。
- 真实设备标识、活动调用以及命令字段与时间证据待取得。
---

# 第 190 批合同　从 ATA 标识字读出扇区大小与对齐偏移

一块盘报告的逻辑扇区占多少字节，一个物理扇区含几个逻辑扇区，逻辑扇区零点到下一个物理边界又隔多远，这三个数来自不同字段。本批把三个读取函数作为一组，用八份普通字数组复算它们的返回值。再沿一处命令初始化调用，查清 `sect_size` 和 `nbytes` 的赋值来源，供以后判断驱动是否真的采用了设备报告的几何参数。[字节大小与比例指数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L645-L664) · [对齐偏移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L675-L684) · [命令初始化](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [调用处](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124)

189 的执行提交为 `e8a607809191`，六件共 172,283 字节，原作者于上海时间 20:28:41 完成本人 G04 并停笔。X14 已采纳独审的 `PASS_BOUNDED_SOURCE_MODEL` 和 `PASS_PENDING_LOCAL`，P6 为 8/8/0，R188-01、R188-02、R188-03 均已签闭，D00 为空。189 的六组名称和四个探测源名、188 的容量计数分别有各自的对象。本批从 IDENTIFY 的 106、117、118、209 字直接取数。[189 名称结果](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md#L196-L211) · [四个探测源名](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md#L213-L222) · [188 容量与交接](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L163-L167) · [189 具名裁定及采纳](reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md) · [作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7651567424)

在 `lead@476080339aea` 的主线目录核了 803 份 Markdown、3 份 YAML，在 `exec@e8a607809191` 的本工单目录核了 581 份 Markdown、379 份 YAML、181 份 DOT。逐个匹配下表三个完整标识符，两个历史集合均为零命中。固定 `time@a039d9803ade` 的 `mykernel/` 下共 837 份 C 文件和头文件，每个标识符各命中下表一处。作者保留固定提交、目录、后缀、文件数、完整词匹配方法及这三行。这里的清点限于这些文本，活动翻译单元和链接关系另有待证项。[逻辑大小定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L645) · [比例指数定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L656) · [偏移定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L676) · [候选 C 选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L51) · [候选配置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L70)

| 函数 | 给定输入 | 返回量和单位 |
| --- | --- | --- |
| `ata_id_logical_sector_size` | 标识字数组 | 每个逻辑扇区的字节数 |
| `ata_id_log2_per_physical_sector` | 同一标识字数组 | 每个物理扇区所含逻辑扇区数的以二为底的指数 |
| `ata_id_logical_sector_offset` | 同一数组和上项所得指数，由题设传入 | 对齐偏移，以逻辑扇区为单位 |

## 八份输入

每行单独建一个含 256 个 `u16` 普通值的数组，索引从零起，未列字均为零。表内四列为十六进制字值，`W117` 是低字、`W118` 是高字。题设采用 8 位字节、16 位 `u16`、32 位 `int` 和可表示这些结果的无符号返回类型，`sizeof(u16)=2`。各例 `W118` 为 0 或 1，移位、加法、乘法和减法均在可表示范围内。每个进入减法的样本满足 `0 < first < 2^e`。第二路用于这些题给样本。[标识字索引](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L82-L86) · [候选默认大小](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L25-L31) · [组合顺序与返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L653)

| 案例 | W106 | W117 | W118 | W209 |
| --- | --- | --- | --- | --- |
| G01 | 4000 | 0100 | 0000 | 4003 |
| G02 | 5000 | 0800 | 0000 | 4001 |
| G03 | 6003 | 0800 | 0000 | 4001 |
| G04 | 7003 | 0800 | 0000 | 4000 |
| G05 | 6001 | 0080 | 0000 | 4001 |
| G06 | 7002 | 0000 | 0001 | 8001 |
| G07 | 7002 | 0200 | 0000 | 4003 |
| G08 | 3003 | 0800 | 0000 | 4001 |

**源码路径。** 先分别取两个大小函数的掩码结果、真假分支和实际返回。大小走扩展字段时，列 W118、W117、组合后的字数以及折成的字节数，默认时写明常量来源。比例栏分别列指数 `e` 和派生的逻辑扇区数 `2^e`。偏移函数进入时先读取 W209，再依源码短路次序记录指数门、标识门、`first` 和正值门。没有求值的操作标为“未求值”。对每案并列三个函数返回值和三个带单位的派生量，字段顺序为 `logical_bytes, log2_per_phys, logical_per_physical, physical_bytes, offset_logical_sectors, offset_bytes`。后两种字节换算分别是大小乘比例、大小乘偏移。[大小](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L653) · [指数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L661-L663) · [偏移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L683)

**格式独立复算。** 另一条路线将 W106 按 16384、4096 的商余分出高两位标识和两位特性，在表中分别决定使用默认字数或 W117 与 65536 倍 W118，决定使用零指数或低四位。分别记录 W209 的高两位标识及低十四位余数。对合法标识且比例至少为四的这些样本，从余数向前数至第一个对齐点，余数为零时距离取零。其余走零偏移。该路线从原始四个字起算。独审另由题设重建，逐案对齐六个具名结果及所走分支。G02 和 G03 分别只打开一个特性，G04 同时打开两个特性且首位置零，G05 指数恰为一，G06 的长度只有高字非零，W209 的标识也发生变化，G07 产生非零偏移，G08 保留两个特性位但更换 W106 标识。[W106 的两个独立掩码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L645-L664) · [W209 的有效条件和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L675-L684)

两路各自给主表八个具名计数 `cases, size_from_words, size_default, exp_from_word, exp_default, offset_body, offset_subtractions, offset_zero_outputs`。`offset_body` 只计两个外层条件均成立、执行 `first` 赋值的样本。`offset_subtractions` 只计实际走减法返回的样本。`offset_zero_outputs` 以最终返回值计。其余计数按各函数实际选择的分支计。八行明细、两路合计及最终主表的合计在成品冻结后逐项对回。主表突出 G03、G04 的逻辑扇区大小和对齐结果，另从 G05、G06 指出是哪一个守卫决定偏移为零。任取一处对齐结果都能顺着本行引用回到对应的四个输入。

## 静态命令路径

用一张三行表列明读取标识、重置命令和返回后写长度。第一行保留 `myos_ata_dev_read_id` 传入的 `SECTOR_SIZE` 原拼写。第二行从上层函数选中的 `qc` 到 `ata_qc_reinit(qc)`，再到 `qc->sect_size = ATA_SECT_SIZE`，引用枚举成员的 512 及目的字段。第三行说明外层随后拷贝任务文件、交给 `qc->buf` 的对象及 `qc->nbytes = len` 的来源。三个表行各自直接给调用与赋值所需的固定行。`blk_types.h` 中两条默认宏都适用时，`SECTOR_SIZE` 可按 `1 << 9` 得 512。将这个前提与枚举成员的固定值分列。几何案例中给偏移函数传指数属于题设组合。图上用不同种类的边表示题设传值、辅助函数源码分支与上述真实存在的静态调用或字段赋值。[读取调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143) · [选取命令及传值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124) · [重置时赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1778-L1783) · [命令字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L607-L613) · [枚举成员](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L30) · [两个条件宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37)

## 八个强制取证窗口

在 `evidence.md` 按顺序从固定源码复制以下八窗。正式标签写仓库相对路径及定义符号，每窗 1 至 5 个连续物理行。表中的原始字节数含末尾 LF，TAB 不展开。逐窗对回定义体、原字节及其实际支持的断言。源码索引和常量另按上文定点登记。

| 窗 | 来源与定义符号 | 固定原行 | 字节／TAB／LF | SHA-256 短 12 | 用途 |
| --- | --- | --- | --- | --- | --- |
| E01 | A · `ata_id_logical_sector_size` | [L650–653](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L653) | 183/11/4 | `13f8c6d44afd` | 掩码成立时拼接 118、117 两个字并折成字节，其余返回常量。 |
| E02 | A · `ata_id_log2_per_physical_sector` | [L661–663](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L661-L663) | 105/7/3 | `1e5c6d2329dd` | 掩码成立时返回低四位，其余返回零。 |
| E03 | A · `ata_id_logical_sector_offset` | [L677–679](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L679) | 122/7/3 | `128de2003760` | 先取第 209 字，指数与有效标识均合格时取低十四位。 |
| E04 | A · `ata_id_logical_sector_offset` | [L680–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L680-L683) | 75/11/4 | `eee6668eaee7` | 正的 first 进入减法分支，其余路径可到末尾零返回。 |
| E05 | C · `myos_ata_dev_read_id` | [L143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) | 60/1/1 | `c658fb5b3094` | 读标识的静态调用以 SECTOR_SIZE 作长度实参。 |
| E06 | C · `myos_ata_exec_internal` | [L115–117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L115-L117) | 50/3/3 | `55eceae11269` | 给选中的命令设置端口、设备，再调用重新初始化。 |
| E07 | L · `ata_qc_reinit` | [L1781](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1781) | 33/2/1 | `2b5ad390965c` | 重新初始化向命令的 sect_size 写 ATA_SECT_SIZE。 |
| E08 | C · `myos_ata_exec_internal` | [L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121) | 50/3/3 | `81eee7c25e94` | 返回调用方后复制任务文件、缓冲引用及外层传入的长度。 |

## 历史记录按原 ID 承接

190 开始时有 **20 笔文档签闭、36 笔技术待证、0 笔待补正文档项**。前 17 笔签闭由 189 延期件逐项接回，逐项保留原来的状态字段。再把下列三条由 189 作者等待独审的记录对应到 189 独审的实际签闭。189 的固定执行文件保留作者成稿当时的 OPEN。190 的历史导航登记实际裁定并链接到同轮发表的采纳文件。作者在 260 发表后从实际提交重取采纳文件，定位所嵌原稿内容和实际物理行。原稿 SHA-256 短 12 为 `ed6f944b806e`，原稿的行号用于查找，不预填同轮发表文件中的行号。[17 条历史签闭](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L752-L1306) · [待裁定的三条原记录](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L666-L719) · [189 实际采纳入口](reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md) · [项目延期登记](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L47-L56)

| 历史项 | 189 延期件原条目 | 189 具名独审原稿实际签闭行 | 190 保存的对应关系 |
| --- | --- | ---: | --- |
| R188-01 | [两件各自的证据定义及边表](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L667-L688) | 141 | 13 个定义、76 次有序引用、25 条边与删 E09 的结果。 |
| R188-02 | [两笔版本的原登记和复用](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L689-L704) | 143 | 两件各自的两笔历史记录、六类字段及必要身份行。 |
| R188-03 | [三条签闭背景及重开依据](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L705-L719) | 152 | 原判闭条件、签署者、已签结果与后续重开触发各有独立出处。 |

36 笔源自 189 延期件的 34 笔继承项和两笔新增项。沿用每项完整 ID、原状态、来源版本、原条目及重开条件，按物理行或文件内唯一键直接取回原有前提、已知、未知及对静态和运行结论的影响。`MANIFEST.md` 链到实际冻结的延期件及三个新承接的签闭条目。独审核完整 ID 集、20／36 两类计数、三条实际签署、原件指纹和能重新审理的条件。既有固定证据可按 18 号增量方式引用。190 另登记 `MyOS2:190:U190-01` 的有效配置、头文件选择、翻译和链接产物，`MyOS2:190:U190-02` 的实际设备所报标识字、调用、命令字段与观测时间。为两项分别写足以更新判断的证据。按本表范围，36 笔继承项加 2 笔新增项合计 38 笔，独审再从冻结明细复算。[34 笔继承技术项](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L1307-L2124) · [189 两笔新增及合计](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L2125-L2190) · [增量与重开约定](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L49-L62)

## 六件成果及独审核法

结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/`。新目录内交付下列六件。每件独立填写任务号、主线号、批次、文件类型、证据类、实际作者及实例、可见型号／档位、后台认证、日期、固定分支、实读输入、状态与待证。来源表可在本件内为同一版本只写一次路径、固定提交、Git Blob 与 SHA-256 短 12、字节数、原身份行，在每个实际消费处按该键给数据名和物理行。同批来源使用冻结件实测指纹和相对路径，跨批使用固定提交，尚待发表的 189 独审由实际发表提交定位。私有自检记录每个成品实际从哪些原行取了哪项数据。下面采用冻结次序。[上一批的逐件取数要求](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L230-L245) · [任务协议](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L13-L39)

| 成品 | 本件的可核结果 |
| --- | --- |
| `facts-and-boundaries.yaml` | 八组原字、两套推算、逐门结果、八项合计、三行调用资料及证据键表。图节点用 `id,label,kind`，图边用 `id,source,target,kind,condition,value_expr,case_ids,evidence_keys`。案例边记录实际经过的案例，命令路径以静态条件作标识。每个证据键指向本件登记的固定符号和原行。 |
| `kernel-ata-sector-geometry-paths.dot` | 从冻结事实件对应节点、边的物理行生成，完整保留节点与边字段及有序列表。按 DOT 文本解析。 |
| `kernel-ata-sector-geometry.md` | 一张八案表，行含实际输入入口、六个输出和对应的冻结事实行。紧接八项具名合计，随后给出三行命令路径及各自来源。列出三符号的有界清点。 |
| `evidence.md` | 头部实测并登记两张已冻结图的双摘要、字节及取数区间。分别列事实件键定义、节点、边的真实范围，DOT 列实际节点、边范围。八个原窗后抽查一次减法返回边和一次重新初始化赋值边，分别指出两图的实际行、边 ID、来源和全部字段。 |
| `deferred-findings.yaml` | D00 为空，历史 20 条签闭及 36 条技术记录逐条可追，三笔新增承接签闭的原状态、实际签署及新定位单列。190 两项技术待证的证据条件和范围各自成行。 |
| `MANIFEST.md` | 最后冻结。列五件实测版本及本件实际取数处，索引八案、八项计数、三行命令资料、两图和历史签闭行。登记 `branch_canary_quotes`、`startup_selfcheck_quote`、`read_channel` 和 `self_check`。 |

独审先从已发表主表和两套路线逐案重取 8×6 个结果，复算 8 个计数，再核三行命令资料中每个字段与原语句。另从 YAML、DOT 成品各自解析整个图，核节点和边 ID 唯一、端点存在、全部字段、条件、有序案例和证据键逐一相等，证据表能解析每一次引用。从每案行程回推实际经过的图边，逐边核覆盖案例。对静态调用路径复核其源代码行及赋值方向。检查每个消费者登记的区间是否确实包括所用数据、定义或原身份。主表报告和私有自检以成品复读所得为准。

## 发表、回读与本轮停点

190 是本轮第七个执行批。本合同仍待 X14 随 189 裁定和检查点发表并完成实际 G04。当前窗口已完成 5/7，X14 首发设计计数为 20。189 裁定与 260 正式发表、回读后计为 6/7、21。达到 7/7 的条件是 190 已裁定、191 合同已发表，并已回读两件。届时停在 191 作者派单前。[发布与后继同轮](28-review-and-next-batch-same-turn.md) · [角色及实际 G04](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610)

1. X14 核本人原稿、189 独审原件和实际分支头，按原有 lead 与 PR 16／17 发表三件。新的 `gpt-6.2-sol / max` 作者在单独派单后本人接收 16 项项目规则、工作令至 L610、MA 共用 1.1-r10.359 十五条全文与接收配套、Mne 局部接收及命名材料。首次 G00 从实际发表提交重取 189 采纳、260 和检查点，核原件摘要、四个完整 ref 与提交对象、两 PR 正文及三类讨论至空页、发令评论唯一、本人交付标记零命中，确认唯一执行父 `e8a607809191`、原执行树 2,464 个非树条目、新目录为空及单写锁。
2. 作者 G01–G03 在私有位置完成六件与自检。X14 在原 exec 分支、PR 17 发表。写前复核头、旧树、讨论及写区，预期单父上只增新目录六件，`force=false`。暂态失败先核远端实际效果，按 63 号在约 10、20、40 秒间隔内恢复，并遵守服务端间隔。作者本人 G04 核实际提交与父、活动及固定 Contents、API Blob、旧树、两 PR 正文和三类讨论到空页、本人唯一回执，回交 `READY_FOR_MAINLINE_REVIEW / STOP_WRITING`。主线验收仍待独审。[写入恢复与回读](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L30-L67)
3. X14 单独派一名未参与本批设计、写作或修订的 `gpt-6.2-astra / max` 独审，独立复建技术结果、分别裁定技术与正式结论以及本批 D00。另一设计席根据采纳裁定设计 191。X14 回读 190 裁定与 191 合同后按 Owner 指定暂停，191 的作者席保持未派。

设计席于上海时间 20:43:52 至 20:43:55 本人取回四个完整 ref 及提交对象，并逐字核了 189 发表时的 lead 三件、exec 六件，共九份固定 Contents。lead、exec、time 和 direct master 的短号依次是 `476080339aea`、`e8a607809191`、`a039d9803ade`、`265f8a5a04cd`。189 执行发表归档的 PR 16 为 Open/Ready，PR 17 为 Open/Draft，顶评／评审／行评分别是 26/1/0、380/30/0，首个空页已在归档中核实。两条金丝雀的 time 与历史 master 原句各自本侧一次、对侧零次。direct master 的两文件与 time 同 Blob，实时分支身份由完整 ref 和提交对象核定。完整本地 P9、预处理、编译链接、项目程序及脚本、Graphviz、VM、真实 I/O、安全测试及项目运行均为 `NOT_RUN`。执行协议 P1–P13 适用。P1 全公开件及摘要零命中，P2／P6 按八窗核定义与逐字原文，按合同头部六件次序计数为 0、0、0、0、0、8。八窗回源相合时 P6 为 8/8/0。P9.7 的历史原句与实时 ref 分别登记。[time 选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [历史 master 选项](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [time panic](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 master panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [当前 master 选项](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [当前 master panic](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

设计署名 `MYOS2-LEAD-002-CODEX-DESIGN-190`，实例 `01a26a44-e73f-7552-99df-f06eeb1e3697`，派单可见 `gpt-6.2-astra / max`。唯一正式发表人为 `MYOS2-A-X14`，实例 `01a22f30-ddbe-7641-aeca-413102bb53f7`，派单登记 `gpt-6.3-astra / ultra`。后台认证 `UNATTESTED`。
