---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BYTEORDER-24-48-170
record_type: user_kernel_analysis_contract
produced_by: MYOS2-A-X14 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
source_pin_short12: a039d9803ade
exec_parent_short12: aaf492aaacbd
lead_parent_short12: ba933ff28b44
author: MYOS2-A-X14a / MYOS2-LEAD-002-CODEX-EXEC-33
independent_review_assignment: MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-170
publisher: MYOS2-A-X14 / MYOS2-LEAD-002
D00: [R169-01]
status: EFFECTIVE_ON_UNIQUE_PR17_RELEASE_COMMENT
executor_receipt_at_release: NOT_OBSERVED
---

# 240号合同 · 第170批 · 24位与48位字段的读写和字节序

第169批的分组格式在给定小端前提下读取原生值。同一固定头文件还提供显式按字节组装和拆分的窄字段接口。本批回答三个相关问题。24位读如何确定各字节的位权，24位写如何处理宽输入和异序读回，48位实现如何兼顾移位类型和写后游标。先在本组六件中完成 169 的定点订正。[169 主审](reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md)

## 首项 R169-01

169 原六件固定于 `aaf492aaacbd`。正文和 facts 的 D169_02 需分列整数游标 18、实际形成的最大 OUT 指针偏移 17、最大写偏移 17、许可长度 18。该行没有格式化器实例。保留终止写、返回值、最终像及其它已验行。

169 的 DOT 与 facts 将两条 `DATA_WRITE` 直接从 `lib.digit.scalar_digits` 和 `lib.digit.ismask` 指向输出。给出可消费的新边或替代表，分列十六进制字符表提供的值、分类宏提供的条件、`hex_dump_to_buffer` 的实际赋值及 OUT 写入。每个旧节点、旧边、两个成品位置和新边均能查回。附带澄清两个无资格数值格式的 `decoder_qualifier` 为数值零，`ll` 的 `L` 单列。原包两个字符串 `'0'` 的事实和程序变量值分别记录。

在本批报告、facts、evidence 和 deferred 的适用位置追加 `corrections_169`，载明 `CORE-KERNEL-HEX-GROUPED-FORMAT-169::R169-01`、旧提交/文件/字段及图边、固定源码位置与原文、逐项替代后的消费值和 `supersedes`。每项均须有机器可读证据和有人可读的依据，保留 TAB、LF、末行状态。补正引用按普通定位记账，作者记待主线判闭。167、168、169 原件继续冻结。168 的七项补正已由 169 主线结案。

## 固定输入与三个专题

只读 `time@a039d9803ade` 的 `mykernel/include/linux/kernel/asm-generic/unaligned.h`，Blob `7afeb6f4eb15`。完整读该头及本次所选内外层函数。第12–23行只用作区分原生 packed 宏与显式字节算法的背景。所有行给定 8 位 unsigned char、32 位 int/u32、64 位 u64，u8/u32/u64 采用相应无符号类型。typedef、头文件活动绑定及实际工具链仍按证据强度陈述。各行重新建立 12 字节的 `u8` 数组，`p` 指向下标 2，输入与输出对象分开且存活。写例输出初始全为 `a5`，写完才在同一输出对象上读回。get 所需的三或六个字节足量可读，put 所需的三或六个字节足量可写。其余字节保持初值。单位均为十六进制字节。不给 getter 的 `|` 操作数指定读取先后。不给物理硬件、ABI 或运行时对齐作结论。[固定头文件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/unaligned.h)

| 案例 | 固定输入 | 作者须独立推出的结果 |
| --- | --- | --- |
| A01、A02、A03 | 三字节分别为 `12 34 56`、`80 ff 01`、`00 a5 00` | 同一输入分别经 BE24、LE24 外层及内层读。逐字节列提升后的类型、位权及组合结果。说明恰有三次元素取值及不依赖主机字节序的条件 |
| B01、B02、B03 | `u32` 分别为 `89abcdef`、`ff000001`、`00aa00aa` | 各自独立执行 BE24、LE24 写。逐语句列右移结果、转换为 u8 后的字节、写偏移与后增。分别同序及异序读回，区分低24位保留与三个字节的逆序 |
| C01、C02 | 六字节分别为 `01 23 45 67 89 ab`、`ff 00 80 7f 01 fe` | BE48 内外层读。注明高三项在哪一步转为 u64，低三项在哪种类型中计算，以及按位组合结果 |
| C03、C04 | `u64` 分别为 `beef123456789abc`、`ffff800000000001` | BE48 内外层写，列六次存储和写后指针，恢复低48位并说明顶端16位去向。只分析文件中实际存在的接口 |

共十行。A01 的 BE 读为 `123456`，同一字节串 LE 读为 `563412`。B01 的 BE 写入 `ab cd ef`。C03 的读回为 `123456789abc`。这些点供验收定位，其余行和中间转换从源码重建。对 B、C 的写入，分别列最后写过的下标、最后 `p++` 后形成的指针偏移、地址所在的真实数组和完整 12 字节最终像。以有限关系概括同序写读、异序读回、对称字节和有高位输入的情况。`u8` 提升到 int 的条件、左移可表示范围、赋给 u8 的取低八位条件分别写明。给定 32 位 int 下，拆明 `p[2]` 的两种不同移位场景。

## 证据与六件

下列辅助行号均指同一固定头。正式窗须在对应函数定义内逐字引用，各一至五物理行。短窗覆盖内层 BE24 读 L87、外层 L92、内层 LE24 读 L97、外层 L102、内层 BE24 写 L107–109、外层 L114、内层 LE24 写 L119–121、外层 L126、内层 BE48 写 L131–133 与 L134–136、外层 L141、内层 BE48 读 L146–147、外层 L152。合计十三窗；额外正式窗按实际另计。逐条记录路径、符号、Blob、行范围和原文并从序列化成品回读。普通定位至少覆盖所选类型背景与 R169-01 的真实 helper、宏、解码器赋值。成品与源码末尾有无 LF 按实际记录。[证据窗口径](237a-168-evidence-window-clarification.md)

唯一执行目录 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/`。只新增 `MANIFEST.md`、`kernel-byteorder-24-48.md`、`facts-and-boundaries.yaml`、`kernel-byteorder-24-48-paths.dot`、`deferred-findings.yaml` 和 `evidence.md`。图及 facts 分出外层委托、值组合、数组读、实际字节写和写后指针。记录 `authored_by`、`published_by`、本人规范加载、按实际 G00、P1/P6、明确的 GIVEN 和未证项。补正材料放在这六件内。

## 接收、发表、判闭

现向同一 X14a／EXEC-33 重新委托 170，使用 Sol／Max。169 的 STOP_WRITING 保留在原批。本人重读工作令最新附录、本合同及 169 主审，核对相同规范版本，可按本人既有已读账复用。按 239 核四 ref、PR16／17 全分页、原评论与标记及空闲新目录；可本人回读父任务的 fresh 原始响应。按本机可用权限将六件写入独立候选区，自检后冻结并提供绝对路径、六个短指纹。父任务是唯一发布者。X14b 另行独审，主线采纳并裁定。短暂 GitHub 故障依 63 先查实际效果，再间隔有限重试。

唯一作者标记为 `MYOS2-LEAD-002-CODEX-EXEC-33 / CORE-KERNEL-BYTEORDER-24-48-170 / FORMAL_DELIVERY`。在原 exec／Draft PR17，以实际预期头为唯一父，一提交六新增，回执分列作者、发布者、自检、补正待判、`mainline_acceptance=PENDING`、`actual_G04=PENDING_POST_PUBLICATION`。发表后核固定提交、活动分支、API Blob 六件、旧对象、PR 元数据、完整讨论和唯一评论，作者本人回读后交回 `READY_FOR_MAINLINE_REVIEW` 和 `STOP_WRITING`。独审从冻结版进场。原有限静态权限适用，完整本地 P9、项目程序／脚本、构建链接、Graphviz、QEMU、硬件及真实 I/O 均留在本批范围以外。[本地分工](239-codex-local-migration/02-model-collaboration.md)

作者交回时在本任务提供 3–6 行短入口，包含真实发表链接、提交短12、P1/P6、退回项与实际 G04。父任务收取、验收并安排后继，Owner 无需手工搬运材料。本合同在 PR17 的唯一 `TASK_RELEASE` 评论发布且回读后生效；实收与实际独审分阶段记录。
