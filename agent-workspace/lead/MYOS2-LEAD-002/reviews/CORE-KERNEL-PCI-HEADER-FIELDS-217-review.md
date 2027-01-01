---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X16
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X16（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/evidence.md
open_questions:
- R217-01 在两图分别补记 E5、E6 的 P L189–195 与实际用途，或把导航和活动取值逐格分明。按 8 案 × 2 边 × 2 图复核。
- R217-02 为 E217 L332 的原签唯一嵌入、索引和历史计数补齐本件实取原物或准确的具名转引。区分 I216 与外层 AD216 的证据范围。
- R217-03 为六份 U217 静态见证补齐真实展示、仅列定位和省略的字段组。两路逐件核 S.helper_returns、X 判据和 48 格的 implementation
  去向。
- 67 个技术待证各按原授权、证据与重开条件保留。U217-01 限同一设备、入口和调用。
followup_id: CORE-KERNEL-PCI-HEADER-FIELDS-217
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf
    canonical: MYOS2-LEAD-002-CODEX-EXEC-77
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28fe9-4cf1-7fc2-8541-2a74bdca7854
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-217
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2911c-8217-7c52-9ff3-4d550a4b96cf
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-218
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-77
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-217
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-218
published_by: MYOS2-A-X16
reviewed_exec_short12: aac6ed240413
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: e323736c187a
designed_contract_sha256_short12: b5bd3cffb820
D00:
- R217-01
- R217-02
- R217-03
closed_items:
- R215-04
- R216-01
- R216-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第217批独立技术裁定与主线采纳

217 PCI 配置头字段与普通、独立扩展长度的有界源码模型通过。每图 64/56/8/56，样本 24/21/3/21。正式文档退回。签闭 R215-04、R216-01、R216-02，新开 R217-01、R217-02、R217-03。审后 97/3/67，共 167 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-77 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7873814458)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-217 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-218 提交[后继合同](../288-kernel-fat-mode-attrs-contract.md)。

以下为独审原件，SHA-256 短12 为 `e323736c187a`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-HEADER-FIELDS-217
batch: 217
record_type: independent_technical_review
evidence_class: 正式固定合同、发表原字节、两图普通值及历史原件独立复核
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-217
reviewer_task_id: 01a28fe9-4cf1-7fc2-8541-2a74bdca7854
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing
publication_assignment: MYOS2-A-X16
phase: 2
date: '2026-12-20'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-20T09:40:06+08:00'
status: final
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_release_short12: fb4ade2a42e6
exec_parent_short12: d4b4805b5cd6
reviewed_exec_short12: aac6ed240413
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-77
reviewed_author_task_id: 01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf
author_frozen_P6: 6/6/0
independent_recheck_P6: 6/6/0
historical_216_P6: 6/6/0
design_P6: 0/0/0
actual_author_G04: PASS
actual_author_G04_at: '2026-12-20T04:04:28+08:00'
actual_author_G04_marker: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7873814458
author_stop: true
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R217-01
- R217-02
- R217-03
closed_items:
- R215-04
- R216-01
- R216-02
input_ledger:
- 94
- 3
- 66
- 163
author_frozen_ledger:
- 94
- 3
- 67
- 164
after_review_ledger:
- 97
- 3
- 67
- 167
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/uapi/asm-generic/pci_regs.h
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-list-range-dequeue216-reviewed-pci-header-fields217.md
- snapshots/window-216-220/round-216/reviewer-notes/original.md
- snapshots/window-211-215/round-215/reviewer-notes/original.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/evidence.md
open_questions:
- R217-01 在两图分别补记 E5、E6 的 P L189–195 与实际用途，或把导航和活动取值逐格分明。按 8 案 × 2 边 × 2 图复核。
- R217-02 为 E217 L332 的原签唯一嵌入、索引和历史计数补齐本件实取原物或准确的具名转引。区分 I216 与外层 AD216 的证据范围。
- R217-03 为六份 U217 静态见证补齐真实展示、仅列定位和省略的字段组。两路逐件核 S.helper_returns、X 判据和 48 格的 implementation 去向。
- 67 个技术待证各按原授权、证据与重开条件保留。U217-01 限同一设备、入口和调用。
---

# 第 217 批 PCI 设备配置头字段与配置长度独立审查

217 PCI 配置头字段与普通、独立扩展长度的有界源码模型通过。每图 64/56/8/56，样本 24/21/3/21。正式文档退回。签闭 R215-04、R216-01、R216-02，新开 R217-01、R217-02、R217-03。审后 97/3/67，共 167 项。 P6 复核为 6/6/0。D00 计三项开放文档，包含在 167 项之内。

## 原件、身份与实际顺序

Owner 于 X16 原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48 恢复 216–220。工作令第 30、31 条和 Owner 现行决定为执行源，项目采用 MA 1.1-r10.359。MYOS2-A-X16 为唯一协调及发表人，客户端 gpt-6.3-astra / ultra。作者 MYOS2-LEAD-002-CODEX-EXEC-77，实例 01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf，客户端 gpt-6.2-sol / max。287 设计实例 01a28fc0-f28c-7801-91ec-1c60e0709296。本席 MYOS2-LEAD-002-CODEX-REVIEW-217，实例 01a28fe9-4cf1-7fc2-8541-2a74bdca7854，客户端 gpt-6.2-astra / max。各席实际后台认证均为 UNATTESTED。本人 28 项实读的 13 次完整原生返回与本人派单一致，末次原生序号 102，读至第 28 项 L572。订阅额度中断后，沿用此原笔与实读，仅续做尚缺工作。

同批发令源 lead@fb4ade2a42e6 的 287、AD216、K216 各经固定 Contents、活动 Contents、独立 Blob 和提交原字节复核。I216 原件 38794 B、385 LF、3a80aea1dbf5，完整唯一落于 AD216 L93–477。I216 L219–381 对应 AD216 L311–473，偏移 +92。内签 03:20:23，X16 于 03:37:50 采纳发表，03:38:34 完成该次 G04。达到本窗 1/5、X16 累计 16、换代 16/20。本独审交回后，下一次计数仍取决于主线实际发表和回读。 [287 合同](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md) [216 采纳原件](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md) [216 检查点](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-list-range-dequeue216-reviewed-pci-header-fields217.md)

上海时间 12 月 20 日，217 作者原生调用 47 于 03:39:15.469 发起首次 G00，首段规约于 03:39:48.520 收全，G00 收据为 03:39:51。最后一段于 03:40:36.534 收全，03:40:40 完成确认。合同 L360 所列“独立实读后亲取本人首次 G00”的先后条件未达。窗口角色条目要求作者先取 G00，M217 L63 准确记下遵从该派单的实序。首次门的内容证据成立，实序例外单列。此为原始时点，后来的 Continue 仅用于接续独审。

作者六件署时 04:01:03。冻结成品的本地最终写序为 A、B、D、T、E、M，独立校对 E 头中的 A/B 摘要及每个取值行。作者自检署时 04:01:07。发表前核对 04:02:35，X16 提交 04:02:36、推送 04:02:42，唯一父 d4b4805b5cd6。X16 G04 为 04:03:30，作者本人 G04 为 04:04:28。作者停笔原件与协调封存件相同，引用的作者 G04 依据短摘要 9fa00fe4e1b3，04:05:17 签 STOP_WRITING。本席随后于 04:06:01 受派。冻结件里的待发表、待 G04 和待主线采纳保留作者原时点。 [217 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7873814458)

独立取回前后四路远端 ref 均相同。lead 为 fb4ade2a42e6，exec 为 aac6ed240413，time 为 a039d9803ade，实时 master 为 265f8a5a04cd。PR16/17 均开，原题、正文、草稿标志和归属保持。两 PR 的 base 元数据为 de3bb1df906a。PR16 的 issue 页为 54、0，行评为 0，review 为 1、0。PR17 对应 100、100、100、100、36、0，行评为 0，review 为 30、0。讨论对回发表后原分页，600 个正标记各在指定原评唯一出现，1198 个负标记零次。原 G00 为 599/1199，原 PR17 issue 尾页为 35、0。包括 216 两条发令导航与 217 作者回执的直接对象也对回各自原页。

原执行树 2626 个非树对象保持路径、模式、类型、Blob。新树 2632 个非树对象，差集恰仅合同六件，共 947590 B。以下各行均对回真实活动和固定 Contents、独立 API Blob、执行提交、作者冻结本和协调冻结本。D217、E217 还按两个 Contents ref 分别取 raw。历史 D216、E216 两个 Contents 均返回 encoding=none，各自另路取 raw，分别对回独立 Blob 和作者、X16 两处前批 G04 raw。D216 为 2152991 B、72272935a77f，E216 为 1404180 B、46f8924dfb15。

| 件 | 发表文件 | Blob 短 12 | SHA-256 短 12 | B | LF | 登记来源数 | 登记窗数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M | MANIFEST.md | 6dc405f0b7d2 | 599020354568 | 24224 | 85 | 24 | 212 |
| T | kernel-pci-header-fields.md | 70f2df89b50a | a50448dcd1d6 | 98838 | 164 | 28 | 680 |
| A | facts-and-boundaries.yaml | c8f07db2a477 | db3a18602a57 | 71315 | 154 | 4 | 38 |
| B | kernel-pci-header-fields-paths.dot | d37746cafb00 | 278b6ba40a14 | 76293 | 138 | 4 | 38 |
| D | deferred-findings.yaml | 522770f17858 | c3314f23ade2 | 514834 | 127 | 24 | 1851 |
| E | evidence.md | d9642d3fdce2 | 477d24be7737 | 162086 | 336 | 26 | 931 |

全部 110 次分件来源登记、3750 个登记窗的整件及含行尾字节统计与原物一致。另对 1675 处 D 的结构定位及 M/T/E 的显式字节标注逐处重算。下面列出从正文反向检查发现的缺口。

## 固定源码、八案与两图

P 为 probe.c，H 为设备 PCI 头，R 为寄存器头。固定版本的短 Blob 分别为 e808a2e9aa98、ea7f708f9879、c94ea649681d。P L9、23、26 为包含关系，H L1387–1389 为声明，H L2802–2807 的 byte、word、dword 宏把设备的 bus、devfn、实际 offset、字节宽度与输出指针送给读回调。这里只消费合同给定的正常完成值。S 的四次输入按序为头 byte（0x0e/1）、类修订 dword（0x08/4）、厂商 word（0x2c/2）、设备 word（0x2e/2）。类型、偏移分别核 H L512–516、536–537、583、599 与 R L71、78、115–116。 [固定实现](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c) [设备头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h) [寄存器头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h)

每案以八字段初值零起算。P L93–98、120、125–126 取头的低七位给 u8 hdr_type，最高位布尔值进入一位的 multifunction。L141 将常量 0xffffffff 写入 u64 dma_mask。L80–85、147、149–150 把低字节给 u8 revision，高 24 位给 unsigned int class。L53–78 的普通长度入口回 int 256，L156 写 cfg_size。L189–194 是注释，L195 空行，L196 对每个正常题设头型调用 L87–91 的两个 word 输出。L242–279 的桥型分支亦处于注释。L282 返回 int 0。P L288–301 用于调用导航。

独立 X 在 P L40–51 以 0x100/4 调用一次。H L916 成功码 0 到 P L50，返回 int 4096。题给 H L919 的 0x86 到 P L46，返回 int 256。两个长度常量来自 R L29–30。Xword 作为题给对照字，长度判据只消费读取返回码。失败案的输出槽写入状态无实证。普通入口 L59–75 中涉及扩展长度的条件和调用均为注释。

| 案 | 原头 | 原类修订 | hdr | multi | revision | class | 厂商 | 设备 | S cfg/返 | X rc/返 | S 改/同 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| W01 | 00 | 01080205 | 00 | 0 | 05 | 010802 | 1234 | 5678 | 256 / 0 | 00 / 4096 | 6 / 2 |
| W02 | 80 | 01080205 | 00 | 1 | 05 | 010802 | 1234 | 5678 | 256 / 0 | 00 / 4096 | 7 / 1 |
| W03 | 01 | 06040002 | 01 | 0 | 02 | 060400 | ab12 | 34cd | 256 / 0 | 86 / 256 | 7 / 1 |
| W04 | 81 | 06040002 | 01 | 1 | 02 | 060400 | ab12 | 34cd | 256 / 0 | 86 / 256 | 8 / 0 |
| W05 | 02 | 06070010 | 02 | 0 | 10 | 060700 | 0021 | 0021 | 256 / 0 | 00 / 4096 | 7 / 1 |
| W06 | 82 | 06070010 | 02 | 1 | 10 | 060700 | 0021 | 0021 | 256 / 0 | 00 / 4096 | 8 / 0 |
| W07 | 80 | 02000000 | 00 | 1 | 00 | 020000 | beef | 0007 | 256 / 0 | 00 / 4096 | 6 / 2 |
| W08 | 80 | 02000000 | 00 | 1 | 00 | 020000 | beef | 0007 | 256 / 0 | 86 / 256 | 6 / 2 |

每行另有相同的 u64 dma_mask 0x00000000ffffffff。W01/02、03/04、05/06 各只改变最高位，W07/08 只换 X 返回码。W05/06 的两个 0x0021 分属 0x2c 和 0x2e、两次读取及两个目标地址。W03/04 也都实际经过 L196。六个直接关系每案各一次。E3 一格同时观察 revision/class 的两笔赋值，E7/E8 只有一支实际产生终值。零值沿已选边照计，未选边保留实有来源及空终点。

从 A 冻结 YAML 的案键取 64 格，从 B 最终 DOT 的八条实际箭头取首尾，再分别解码 8 × 8 个案属性。用位投影，以及独立的除以 128/256 取商和余数、分槽核对两种方法，按本案本边逐格核来源、终值与类型。每图 64/56/8/56。E1–E6 各 8/8/0/8，E7 为 8/5/3/5，E8 为 8/3/5/3。每图 S/X 各 8 次，S 有 32 次配置读、64 笔赋值（55 改、9 同），X 有 8 次读取，外返共 16 次。W02、W05、W08 每图 24/21/3/21，S 24 笔中 20 改、4 同，X 两成功一回退。M/T/E 汇总、T 的八案逐值，以及两图共六份 D/E 样本的字段、返回、48 个样本格及真实箭头取数全部复核。

P2 正式声明只位于 E。下表逐条核原符号定义内的原始 TAB、空格、末尾 LF、所述有限事实及物理窗。设计 0/0/0，作者 6/6/0，本席复核 6/6/0。

| E 行 | 符号 | P 行 | B | LF | TAB | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- | --- |
| 42 | pci_hdr_type | 96–97 | 74 | 2 | 2 | 1dc37e3e92a9 |
| 52 | pci_setup_device | 125–126 | 77 | 2 | 2 | 305e06f0ea9e |
| 62 | pci_subsystem_ids | 89–90 | 115 | 2 | 2 | 07b2288ceccc |
| 72 | pci_cfg_space_size | 77 | 28 | 1 | 1 | e2e26e5fff5c |
| 81 | pci_cfg_space_size_ext | 45–46 | 98 | 2 | 3 | 5657aefabefd |
| 91 | pci_cfg_space_size_ext | 50 | 32 | 1 | 1 | ae53c6eadc6a |

P1 对六件扫描连续 40 位十六进制、私人绝对路径及敏感字面，全为零命中。P3 从固定 ref/commit 校验 CONV L6、PRO L22 及三对分支哨兵。time 和实时 master 同为 options L41、panic L79，短 Blob 6019436417ad、2e9d5b195559。历史 refs/heads/master 对象 e8e60cd19540 为 L40/L79，短 Blob 69f129d529fe、a66882bf491d。P4/5 的断言限读过的固定文本。P7 的现实归属继续延期，P8 树差集成立。P9 仅做上述静态矩阵。P10 六件、P11 导航、P12 与 182 的既有 revision/class 接口和新增规模、P13 署名均按成品核对。

## 三项旧补正的具名裁定

**R215-04 本次签闭。** 对 C287 §3.1 十二组从 T217 L92–103 各消费行反向返回，又从 D215 L4904–4915、E215 L4183–4194 和两份 214 图原状态、步窗正向回到 T217 及 E217 L203–214。D215 有完整状态与事件，旧 D214 每个保留的是原步键，E215 两个省略数组原值各为 []，实际状态和步载荷须读回原图。T217 L88 及各自来源头已区分直接取值、导航和独立交叉核对。每路 S3/S4/S5 为 9/9/10 步，三份 W 各 19 步，各七格五实二零。每路合计 85 步、旧键留 54 缺 31。两路状态、实际返回、事件值与旧有值副本均逐件一致。37 组、15 动作、4 宏读、12 动作见证以及 U215 每图六份保留。R211-02 的签闭仍属 I215 L138、378，AD215 偏移 +94，K215 L116–117 后决。

| 旧案 | A214 状态 / 步窗 | B214 状态 / 步窗 | 各路步数 | 各路旧留 / 缺 |
| --- | --- | --- | --- | --- |
| S3 | 654 / 656–664 | 647 / 648–656 | 9 | 6 / 3 |
| S4 | 666 / 668–676 | 657 / 658–666 | 9 | 7 / 2 |
| S5 | 678 / 680–689 | 667 / 668–677 | 10 | 8 / 2 |
| W04 | 756 / 758–776 | 735 / 736–754 | 19 | 11 / 8 |
| W06 | 800 / 802–820 | 775 / 776–794 | 19 | 11 / 8 |
| W07 | 822 / 824–842 | 795 / 796–814 | 19 | 11 / 8 |

**R216-01 本次签闭。** 两图八处原入口都确写 C286:751-766。独立还原实际参数，S/S1 的 B..C 对应 C286 L770，C 连续比较的三处实际区间为 B..D、E..F、E..F，均回 C286 L772。按 DL L381–392，六写各在 L384、385、387、388、390、391。八处各以旧槽状态逐步重放，校对写时真实旧值、同值位及新环。

| 操作 | A216 原误指行 | B216 原误指行 | 实取夹具行 | 区间 |
| --- | --- | --- | --- | --- |
| S/S1 | 731 | 700 | 770 | B..C |
| C/C01/range/op1 | 1003 | 951 | 772 | B..D |
| C/C02/tail_head/op1 | 1169 | 1106 | 772 | E..F |
| C/C02/head_tail/op1 | 1263 | 1193 | 772 | E..F |

W01 无准备，其余七案按 C286 L758–764 本行区间及删除目标读两份原图。从旧环逐笔重放准备及删除，再核全部节点槽、计数、实比访问、选边、终点和外返。每图 7 次准备、42 笔写、6 同值，3 次准备全拓扑相同。每图八次删除均以准备后的真实状态进入。T217 L126–141、D217 的 R216_W_operations、E217 L233–248 给两路分别定位。W03 准备后 AEFBCD，删除 E 时访问 A、E，返回 E，终态 AFBCD，计数 5。

**R216-02 本次签闭。** D216 L3737–3750 与 L3751–3764 各 14 份，分别对 A216 的 operation_result、B216 的 DOT // operation 原对象开窗。D217 L88–115 的 28 份见证共 42 操作，bulk 12、delete 10、pop 14、move 6。逐操作用原对象与旧摘要相减，before/after、实际 return、有序 event_ids 均为旧有值。operation、args 及各自 partition_order 或 visited/traversal/terminal 等结果差异由新件分别给值。两路分别对 598 个原步逐叶复算，全部 1196 步依原 ID 顺序保留，旧摘要各步除 ID 外缺 kind 与其余有效载荷。每步固定原行、短摘要、每个嵌套路径及叶类型均可解析，空序列、null、零、布尔分别核对。E217 L287–328 独立回指 42 个动作及步序。四个 W 每路各有八个案级有值格，两路合计 64。S/C 原无 W 格。W03 的区间内 BCD、外 AEF，前后全拓扑不相同，删除终点 DONE_NODE。S4 删除访问 D、E、B，终点 DONE_NULL。U216-01 仍为技术待证。

## 本批开放文档与真实归属

**R217-01 本批新增开放文档。** C287 L334 要求各件的实际用途有本件固定行窗。A217 的八案 E5/E6 在 L43–44、58–59、73–74、88–89、103–104、118–119、133–134、148–149 都把 P:87-91,189-196 列为 implementation。B217 L88–95、98–105 的 16 个案属性同样引用。A 的来源表 L26–28 和 B 的 L27–29 只登记该段的 P196，缺少 P189–195 的 239 B、7 LF、6a007a496377。该段含注释 switch、case、桥条件及空行，L196 才是活动调用。T 的来源登记无法给两份图各自补齐。签闭时须按两图各 8 × 2 处回查，给实际依据登记对应物理窗与用途，或把活动语句与注释导航明确拆分。八案的厂商、设备数值与活动路径已核回。

**R217-02 本批新增开放文档。** E217 L332 主张 I216 整件在 AD216 唯一嵌入，以 I216 L219–381 和 AD216 L311–473 支持 163 项索引。E 本件 L27–31 未列 I216，AD216 仅列 L264–265、274–284、288–305、462–477。索引的 L311–461 未登记，计 15161 B、151 LF、e360a8925f36。E 也没有把这段声明的来源指向 D217 L32 的 review_base，自己的 D217 来源窗不含该行。原签唯一性与数字经本席直接核实。签闭时为 E 本次用途注明整件比对与实际签行，或准确标明据 D217 的具名转引及所取原行，并单列本文导航用途。

**R217-03 本批新增开放文档。** C287 L330 要求 D 的两图六份静态见证按实际写明展示、定位及省略的内容。D217 L120–125 都给出 S 八字段、S/X 返回、X 状态与选支和八个有类型格，也列出逐读、初值/写事件、Xword 与包装器。原图另有 S.helper_returns 的四个有类型条目（含 void 的 no_value）、X.uses_output_word_for_length=false 及每个格的 implementation。六份样本自己的省略说明未覆盖这些字段。以 W02 为例，A217 L51–52、54–61，B217 L128 与 L49、59、69、79、89、99、109、119 均可直接取到。六个样本内 48 个 case_input 确实取自冻结图，分别指合同 L252、255、258。D 的合同登记在 L277–330，不能把图内转携的地址当作 D 直接重开的夹具。签闭只需按六份样本核明哪些值实际显示、哪些端点与行是导航、哪些关键字段留在图中，保留原值或确定的取回位置。U217-01 的技术门与静态数值成立。

MyOS2:217:U217-01 是作者在 04:01:03 初登的 TECHNICAL_DEFERRED / needs_evidence。它限制真实 PCI 调用归属，允许有界普通值继续。Owner 另授指定观察范围后，还须有同一构建、配置、翻译单元、实际装入实现、同设备及 bus/devfn、同一调用和入口、对应 offset/width 上可信已完成的输出与返回码、八字段前后值、时间顺序与实际函数返回。独立 X 须有自己的那次调用资料。另一实例限有证入口与字段重开。

## 旧账的原值与本次签署索引

I216 的 163 个限定 ID 按原序逐行读回，160 行各有 D216/E216 有值项及 I215/AD215 原签列，另三行按首登原件处理。当时作者冻结 89/6/66 共 161，审后原字分类为维持已闭 89、本次签闭 5、续开文档 1、新增开放文档 2、维持技术待证 65、新增技术待证 1。217 作者冻结 94/3/67 共 164、作者签闭零项。本席签闭三项旧文档，并新开三项文档。审后为 97 闭文档、3 开文档、67 技术待证，共 167 项。

D216 L3657–3720 的 64 个原门按 root.source 与 root_key 返回 OD174–OD214 共 41 份原始 YAML，逐字段核类型、实际值与原物理窗，保留原有缺键、null、false 和同级见证。U215 实取 D215 L4917、见证 L4919–4930，U216 实取 D216 L3735、见证 L3737–3764。OD197 L252 为首登，L40 是引述。OD209 L1210 单列授权、证据、重开和两项阻断布尔。OD214 L3200 的门与 L3202–3213 的同级见证须分别开取。原门原时点在本表可按原行回查。

| 批 | 作者冻结 闭/开/技术 | 具名独审后 闭/开/技术 |
| --- | --- | --- |
| 211 | 77/3/61 | 79/4/61 |
| 212 | 79/4/62 | 81/5/62 |
| 213 | 81/5/63 | 84/5/63 |
| 214 | 84/5/64 | 88/3/64 |
| 215 | 88/3/65 | 89/6/65 |
| 216 | 89/6/66 | 94/3/66 |
| 217 | 94/3/67 | 97/3/67 |

下表列出旧签的每个限定 ID、原字、本次签字、原签内外物理行和旧落点。本批增量在表尾。技术门最后一列为最初登记源与物理行。

| 限定 ID | 217 具名结论 | 216 原签 | I216 / AD216 | D216 / E216 或本批原处 | 技术原登 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 219 / 311 | 3484 / 3108 | — |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 220 / 312 | 3485 / 3109 | — |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 221 / 313 | 3486 / 3110 | — |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 222 / 314 | 3487 / 3111 | — |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 223 / 315 | 3488 / 3112 | — |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 224 / 316 | 3489 / 3113 | — |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 225 / 317 | 3490 / 3114 | — |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 226 / 318 | 3491 / 3115 | — |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 227 / 319 | 3492 / 3116 | — |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 228 / 320 | 3493 / 3117 | — |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 229 / 321 | 3494 / 3118 | — |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 230 / 322 | 3495 / 3119 | — |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 231 / 323 | 3496 / 3120 | — |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 232 / 324 | 3497 / 3121 | — |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 233 / 325 | 3498 / 3122 | — |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 234 / 326 | 3499 / 3123 | — |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 235 / 327 | 3500 / 3124 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 236 / 328 | 3501 / 3125 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 237 / 329 | 3502 / 3126 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 238 / 330 | 3503 / 3127 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 239 / 331 | 3504 / 3128 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 240 / 332 | 3505 / 3129 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 241 / 333 | 3506 / 3130 | — |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 242 / 334 | 3507 / 3131 | — |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 243 / 335 | 3508 / 3132 | — |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 244 / 336 | 3509 / 3133 | — |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 245 / 337 | 3510 / 3134 | — |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 246 / 338 | 3511 / 3135 | — |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 247 / 339 | 3512 / 3136 | — |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 248 / 340 | 3513 / 3137 | — |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 249 / 341 | 3514 / 3138 | — |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 250 / 342 | 3515 / 3139 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 251 / 343 | 3516 / 3140 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 252 / 344 | 3517 / 3141 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 253 / 345 | 3518 / 3142 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 254 / 346 | 3519 / 3143 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 255 / 347 | 3520 / 3144 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 256 / 348 | 3521 / 3145 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 257 / 349 | 3522 / 3146 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 258 / 350 | 3523 / 3147 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 259 / 351 | 3524 / 3148 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 260 / 352 | 3525 / 3149 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 261 / 353 | 3526 / 3150 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 262 / 354 | 3527 / 3151 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 263 / 355 | 3528 / 3152 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 264 / 356 | 3529 / 3153 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 265 / 357 | 3530 / 3154 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 266 / 358 | 3531 / 3155 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 267 / 359 | 3532 / 3156 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 268 / 360 | 3533 / 3157 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 269 / 361 | 3534 / 3158 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 270 / 362 | 3535 / 3159 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 271 / 363 | 3536 / 3160 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 272 / 364 | 3537 / 3161 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 273 / 365 | 3538 / 3162 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 274 / 366 | 3539 / 3163 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 275 / 367 | 3540 / 3164 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 276 / 368 | 3541 / 3165 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 277 / 369 | 3542 / 3166 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 278 / 370 | 3543 / 3167 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 279 / 371 | 3544 / 3168 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 280 / 372 | 3545 / 3169 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 281 / 373 | 3546 / 3170 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 282 / 374 | 3547 / 3171 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 283 / 375 | 3548 / 3172 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 284 / 376 | 3549 / 3173 | — |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 285 / 377 | 3550 / 3174 | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 286 / 378 | 3551 / 3175 | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 287 / 379 | 3552 / 3176 | — |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 288 / 380 | 3553 / 3177 | OD174 L51–67 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 289 / 381 | 3554 / 3178 | OD174 L68–82 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 290 / 382 | 3555 / 3179 | OD175 L527–546 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 291 / 383 | 3556 / 3180 | OD175 L547–562 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 292 / 384 | 3557 / 3181 | OD176 L474–493 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 293 / 385 | 3558 / 3182 | OD176 L494–508 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 294 / 386 | 3559 / 3183 | OD177 L841–875 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 295 / 387 | 3560 / 3184 | OD177 L876–898 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 296 / 388 | 3561 / 3185 | OD178 L472–506 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 297 / 389 | 3562 / 3186 | OD178 L507–540 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 298 / 390 | 3563 / 3187 | OD178 L541–569 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 299 / 391 | 3564 / 3188 | OD178 L570–602 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 300 / 392 | 3565 / 3189 | OD179 L733–773 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 301 / 393 | 3566 / 3190 | OD179 L774–814 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 302 / 394 | 3567 / 3191 | OD180 L507–545 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 303 / 395 | 3568 / 3192 | OD180 L546–568 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 304 / 396 | 3569 / 3193 | OD181 L799–853 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 305 / 397 | 3570 / 3194 | OD181 L854–904 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 306 / 398 | 3571 / 3195 | OD182 L777–793 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 307 / 399 | 3572 / 3196 | OD182 L794–809 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 308 / 400 | 3573 / 3197 | OD183 L736–754 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 309 / 401 | 3574 / 3198 | OD183 L755–770 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 310 / 402 | 3575 / 3199 | OD184 L1088–1098 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 311 / 403 | 3576 / 3200 | OD184 L1099–1109 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 312 / 404 | 3577 / 3201 | OD184 L1110–1120 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 313 / 405 | 3578 / 3202 | OD185 L1869–1892 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 314 / 406 | 3579 / 3203 | OD185 L1893–1908 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 315 / 407 | 3580 / 3204 | OD186 L3733–3748 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 316 / 408 | 3581 / 3205 | OD186 L3749–3764 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 317 / 409 | 3582 / 3206 | OD186 L3765–3781 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 318 / 410 | 3583 / 3207 | OD187 L908–923 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 319 / 411 | 3584 / 3208 | OD187 L924–939 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 320 / 412 | 3585 / 3209 | OD188 L930–940 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 321 / 413 | 3586 / 3210 | OD188 L941–951 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 322 / 414 | 3587 / 3211 | OD189 L2126–2160 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 323 / 415 | 3588 / 3212 | OD189 L2161–2189 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 324 / 416 | 3589 / 3213 | OD190 L913–928 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 325 / 417 | 3590 / 3214 | OD190 L929–943 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 326 / 418 | 3591 / 3215 | OD191 L1920–1936 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 327 / 419 | 3592 / 3216 | OD191 L1937–1951 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 328 / 420 | 3593 / 3217 | OD192 L3353–3399 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 329 / 421 | 3594 / 3218 | OD192 L3400–3434 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 330 / 422 | 3595 / 3219 | OD193 L266 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 331 / 423 | 3596 / 3220 | OD194 L315 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 332 / 424 | 3597 / 3221 | OD195 L233 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 333 / 425 | 3598 / 3222 | OD196 L175 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 334 / 426 | 3599 / 3223 | OD197 L252 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 335 / 427 | 3600 / 3224 | OD198 L418 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 336 / 428 | 3601 / 3225 | OD199 L170 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 337 / 429 | 3602 / 3226 | OD200 L166 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 338 / 430 | 3603 / 3227 | OD201 L174 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 339 / 431 | 3604 / 3228 | OD202 L148 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 340 / 432 | 3605 / 3229 | OD203 L152 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 341 / 433 | 3606 / 3230 | OD204 L158 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 342 / 434 | 3607 / 3231 | OD205 L167 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 343 / 435 | 3608 / 3232 | OD206 L683 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 344 / 436 | 3609 / 3233 | OD207 L1209–1328 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 345 / 437 | 3610 / 3234 | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 346 / 438 | 3611 / 3235 | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 347 / 439 | 3612 / 3236 | — |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 348 / 440 | 3613 / 3237 | OD208 L5841 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 349 / 441 | 3614 / 3238 | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 350 / 442 | 3615 / 3239 | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 351 / 443 | 3616 / 3240 | — |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 352 / 444 | 3617 / 3241 | OD209 L1210 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 353 / 445 | 3618 / 3242 | — |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 354 / 446 | 3619 / 3243 | — |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 355 / 447 | 3620 / 3244 | OD210 L187 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 356 / 448 | 3621 / 3245 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 357 / 449 | 3622 / 3246 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 358 / 450 | 3623 / 3247 | — |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 359 / 451 | 3624 / 3248 | OD211 L201 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 360 / 452 | 3625 / 3249 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 361 / 453 | 3626 / 3250 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 362 / 454 | 3627 / 3251 | — |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 363 / 455 | 3628 / 3252 | OD212 L505 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 364 / 456 | 3629 / 3253 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 365 / 457 | 3630 / 3254 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 366 / 458 | 3631 / 3255 | — |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 367 / 459 | 3632 / 3256 | OD213 L1976 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 368 / 460 | 3633 / 3257 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 369 / 461 | 3634 / 3258 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 370 / 462 | 3635 / 3259 | — |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 371 / 463 | 3636 / 3260 | OD214 L3200 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 本次签闭 | 372 / 464 | 3637 / 3261 | — |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 本次签闭 | 373 / 465 | 3638 / 3262 | — |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 374 / 466 | 3639 / 3263 | D215 L4917 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 本次签闭 | 375 / 467 | 3640 / 3264 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 本次签闭 | 376 / 468 | 3641 / 3265 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 本次签闭 | 377 / 469 | 3642 / 3266 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 本次签闭 | 续开文档 | 378 / 470 | 3643 / 3267 | — |
| MyOS2:216:U216-01 | 维持技术待证 | 本批新增技术待证 | 379 / 471 | 3735 / — | D216 L3735 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 本次签闭 | 本批新增开放文档 | 380 / 472 | 本审原笔 | — |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 本次签闭 | 本批新增开放文档 | 381 / 473 | 本审原笔 | — |
| MyOS2:217:U217-01 | 本批新增技术待证 | 本批作者首登 | — | D217 L117 | D217 L117 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |

截至原生计量样本 2026-12-20T01:39:59.908Z，本席累积输入 7859001、其中缓存 7264431、输出 42645，总计 7901646 token。可见单次输入最大 243229，模型窗口 258400。精确驻留峰值、父子去重总耗与计费未测。阶段 2 的完整本地 P9 和项目运行均为 NOT_RUN。本人仅签本独审原件，主线采纳归 X16。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-217　01a28fe9-4cf1-7fc2-8541-2a74bdca7854　gpt-6.2-astra / max　UNATTESTED　2026-12-20T09:40:06+08:00。
