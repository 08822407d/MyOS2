---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码、采纳原件与普通值设计验算
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-179
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-179
publication_assignment: MYOS2-A-X14
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
designer_task_id: 01a23653-2b21-73c2-88dc-4633bd9d84cf
conversation_display_name: MYOS2-A-X14-design179 标识符字段布局合同设计
date: '2026-12-02'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
lead_design_base_short12: 6022f68d8a25
exec_parent_short12: 44222d7c168a
direct_master_short12: e8e60cd19540
read_channel: 本机固定 Git 提交与 Blob、X14 归档 G04 原始响应、固定规范审阅包；字节及普通整数核算。
status: final
execution_status: HOLD_UNTIL_OWNER_RESUMES
authorized_execution_window:
- 174
- 178
seal_condition: 178裁定与249合同同轮远端 G04 后封账5/5并停在179派单前
current_stage: REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
future_author_assignment: UNASSIGNED
future_author_G00: NOT_TAKEN
future_independent_review: NOT_ASSIGNED
adopted_review_sha256_short12: 109071e7cbfc
adopted_178_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_178_formal: PASS_PENDING_LOCAL
adopted_178_open_items: []
adopted_178_closed_items: []
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/
six:
- MANIFEST.md
- kernel-uuid-guid-field-layout.md
- facts-and-boundaries.yaml
- kernel-uuid-guid-field-layout-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-rotation178-reviewed-uuid179-five-batch-hold.md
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
- agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-integer-rounding177-reviewed-rotation178.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
- mykernel/include/linux/kernel/uuid.h
- mykernel/include/uapi/linux/uuid.h
- mykernel/include/linux/block/efi.h
- mykernel/block/efi.h
- mykernel/include/linux/fs/GPT.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
fixed_input_provenance:
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | Blob ddc6117ded77 | L1–610
- lead@6022f68d8a25 | agent-workspace/README.md | Blob 1deef3891013 | L1–52
- lead@6022f68d8a25 | agent-workspace/conventions.md | Blob ca21465d1319 | L1–63
- lead@6022f68d8a25 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | Blob ebb0e304cf48 | L1–117
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | Blob 4d22d565ab9e | L1–108
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | Blob a0156f00594d | L1–41
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | Blob 9a8b0d039cef | L1–45
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | Blob 2dd70d822b3b | L1–79
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | Blob 3b92828411e5 | L1–68
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | Blob ae8f04daa248 | L1–58
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | Blob c84b0e04c524 | L1–65
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | Blob a66d24912f6f | L1–68
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | Blob 9ad1f8667620 | L1–140
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | Blob 5f2b12f75534 | L1–59
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | Blob 56dddd4d796d | L1–67
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | Blob 968a986742bb | L1–122
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md | Blob afef52b50ef5 | L1–244
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md | Blob 806c73640d6f | L35–52
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md | Blob b7fcb61c5c4a | L35–53
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md | Blob 0adca1c82aec | L76–78
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md | Blob a4b8ad10abdf | L79–81
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md | Blob faa7e197ef6c | L79–81
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md | Blob 8db17ee71930 | L76–78,335–347,349–359
- lead@6022f68d8a25 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-integer-rounding177-reviewed-rotation178.md | Blob e33577b31fa2 | L65–90
- exec@44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | Blob c55110b0bba0 | L242–260,262–349,351–470,472–602
- exec@b96fa017a84c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | Blob 49c4f06742a6 | L459–839,841–898
- exec@44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md | Blob ec6c84983d32 | L35–47
- exec@44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md | Blob 1776683c110b | L33
- source-time@a039d9803ade | mykernel/include/linux/kernel/uuid.h | Blob 6aec9e97cfe5 | L11,15–34
- source-time@a039d9803ade | mykernel/include/uapi/linux/uuid.h | Blob d309523e70d6 | L13–36
- source-time@a039d9803ade | mykernel/include/linux/block/efi.h | Blob 9b04d6e4aa27 | L25,61–73
- source-time@a039d9803ade | mykernel/block/efi.h | Blob 1b37e8e462de | L20,34–36,43–45
- source-time@a039d9803ade | mykernel/include/linux/fs/GPT.h | Blob c06f8c9ab51a | L16–17
- source-time@a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | Blob 14802a5ae5f4 | L19–27
- source-master@e8e60cd19540 | agent-workspace/conventions.md | Blob ca21465d1319 | L6
- source-time@a039d9803ade | mykernel/scripts/options_flags.cmake | Blob 6019436417ad | L41
- source-master@e8e60cd19540 | mykernel/scripts/options_flags.cmake | Blob 69f129d529fe | L40
- source-time@a039d9803ade | mykernel/debug/panic.c | Blob 2e9d5b195559 | L79
- source-master@e8e60cd19540 | mykernel/debug/panic.c | Blob a66882bf491d | L79
local_inputs:
- snapshots/window-174-178/round-178/state.json | SHA-256 495e52c3238a | L1–163
- snapshots/window-174-178/round-178/reviewer-notes/original.md | SHA-256 109071e7cbfc | L1–295
- snapshots/window-174-178/round-178/review-adoption.json | SHA-256 6a0d3280dc5e | L1–20
- snapshots/window-174-178/round-178/author-stop.json | SHA-256 b673b633a341 | L1–22
- snapshots/window-174-178/round-178/dispatches/design.json | SHA-256 4251627d1f29 | L1–16
- snapshots/window-174-178/round-178/after-exec/verified.json | SHA-256 15b81ef5ccfb | L1–115
- snapshots/window-174-178/round-178/after-exec/objects/verified.json | SHA-256 93596b2c3a91 | L1–54
- snapshots/window-174-178/ops/README.md | SHA-256 589a44edc15f | L1–46
- snapshots/window-174-178/ops/packets.py | SHA-256 2241f053bf79 | L1–91,169–193,261–337
- snapshots/guidance/reading-ranges.json | SHA-256 a2489297cf4c | L1–530
- snapshots/guidance/verification.json | SHA-256 19cb715bf67f | L1–519
guidance_read:
- Meta-Agent@016ab9422da4:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | SHA-256 747381e11a89 | L1–17
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | SHA-256 d93ef66c34dc | L1–35
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | SHA-256 2895ff5b585b | L1–33
- Meta-Agent@b234c6c91a2e:current/behavior-guidance-entry.md | SHA-256 b6f90a7ded46 | L1–49
- Meta-Agent@b234c6c91a2e:agent-guidance/model-registry.md | SHA-256 d028276fd654 | L1–94
- Mnemosyne@273f02080353:README.md | SHA-256 6470d9888f7e | L1–44
- Mnemosyne@273f02080353:commands/receive-mnemosyne-handoff.md | SHA-256 27c9c8ae49f3 | L1–86
- Mnemosyne@273f02080353:current/human-approved-spec.md | SHA-256 6565dda20b88 | L186–205
- Mnemosyne@273f02080353:notes/registries/project-research-display-name-registry-v0.1.md | SHA-256 44623fc0b5cd | L445–595
- review-kit@590e4eb16508:README.md | SHA-256 2022395d8ee4 | L1–19
- review-kit@590e4eb16508:archive/agent-guidance/norm-candidates/README.md | SHA-256 8a04c2610fe0 | L1–94
- review-kit@590e4eb16508:FULL-RULES.md | SHA-256 c875594cc212 | L1–572
open_questions:
- 178 D00=[]；新开文档退回=[]；本批新判闭=[]。六项既有判闭仍归174、175、176、177各自原裁定。
- 178的四项实现和运行边界、174至177的八项历史待证按各自证据与重启条件继承。
- 实际活动头、宽度、GNU 宏／属性支持、ABI、目标字节序与真实外部状态尚待证。
- 179执行为HOLD；Owner明确恢复后方可实际派单、接收首次G00及核唯一执行父。
---

# 第179批合同　UUID、GUID 与 EFI 分区类型常量的字段顺序

**执行暂停，等待 Owner 恢复。** 174–178 是本次授权窗口。X14 在原 lead 同轮发表第178批具名裁定、第249号合同和五批暂停检查点。三件固定提交、活动分支与 API Blob 原字节相符，原 PR16、PR17 讨论和标记完成远端 G04 后，五批封账 5/5。到此停在第179批作者派发之前。设计交回时，178 已采纳，本次 lead 发表和末次 G04 仍待 X14 办理。本窗口不创建、指派或接收任何179作者或独审。本设计席只签署合同。

## 固定输入与承接依据

唯一后继为 `CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179`。设计输入为 `lead@6022f68d8a25`、执行树 `exec@44222d7c168a`、源码 `time@a039d9803ade`、直接 `master@e8e60cd19540`。准备的唯一执行父为 `44222d7c168a`。实际任务创建、作者与回执的身份绑定、首次 G00、单父核准都只在 Owner 明确恢复后的派单与作者接收时办理。设计时无179任务实例、无首次 G00、无179验收结论。

178 独审原件由 MYOS2-LEAD-002-CODEX-REVIEW-178 签署，SHA-256 短12 `109071e7cbfc`，原件 L202–295。X14 已采纳有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`、正式裁定 `PASS_PENDING_LOCAL`。十个算例的固定源码模型相合。178 的 C01、C03 分别需要“超出有符号范围时按同一位型解释”及“负有符号数右移时补符号位”两个实现条件；C02、C04 的对应有符号中间值可表示且非负。178 作者 P6 为 6/6/0，独审对冻结六件的复核为 6/6/0，独审原件新增正式标签为 0/0/0。作者发表后 PR17 回执 #7342336791，X14 执行 G04 为上海 18:21:14，实际 EXEC-38 于 18:21:44 本人 G04 并停笔。完整本地 P9、项目运行和真实外部状态见原裁定 `NOT_RUN`。

178 的 D00 为 []，本批新开与新闭文档退回均为 []。沿用 `exec@44222d7c168a` 的 `kernel-bit-rotation-sign-extension-178/deferred-findings.yaml`，Blob `c55110b0bba0`。从本合同所列结果目录的上一级定位各历史结果目录。源条目如下，保留原批号、裁定者、状态和每项的依据。

| 类别 | 第178批原件行 | 原状态及归属 |
| --- | --- | --- |
| D00；六项历史文档判闭 | L242–260；L262–275、276–289、290–303、304–317、318–333、334–349 | R173-01 在174闭；R174-01 在175闭；R175-01/02 在176闭；R176-01/02 在177闭。各自经当批主审确认，178无重开或新闭 |
| U174-01/02、U175-01/02 | L351–365、366–380、381–395、396–410 | 各自仍 `needs_evidence`，可回查177原件 L459–493、494–526、527–606、607–699 |
| U176-01/02、U177-01/02 | L411–425、426–440、441–455、456–470 | 各自仍 `needs_evidence`，可回查177原件 L700–784、785–839、841–875、876–898 |
| U178-01、U178-02、U178-03、U178-04 | L472–506、507–540、541–569、570–602 | 依次为活动工具链／语言模式／ABI、超范围有符号转换、负有符号右移、题外输入／实际调用／运行。逐项 `needs_evidence` |

177 原件为 `exec@b96fa017a84c:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml`，Blob `49c4f06742a6`。六项判闭分别由固定 lead 中174、175、176、177主审的裁定段确立，短 Blob 与行界见本件来源头。各项只在对应原件的重启条件得到满足时按18号规范办理。后继六件中凡消费历史结论的文件都给该件自己的固定出处和条目 ID。持续待证的技术事实、曾被要求修订的文档、179自己的题设三者分别记录。178 不带待修文档进入179。

## 按79号选择的三个专题

固定 lead 的历批主线材料与固定 exec 的结果树中，按完整标识符查 `UUID_INIT`、`GUID_INIT`、`UUID_LE`、`NULL_UUID_LE`、`EFI_GUID`、`PARTITION_SYSTEM_GUID`、`PARTITION_BASIC_DATA_GUID` 均无命中。再查两项 EFIBOOT 比较名，批38正文 L33 和证据 L35–47 已涉及低／高两项的比较门。240 的工作是24/48位字节序读写，241 处理整数内排列，248 处理旋转和符号扩展。179要回答的是一个具体的对应关系：同一组编号字段经不同宏产生怎样的字节，既有分区常量如何与另一定义的整数对互相校验。三专题分别可验，共用一套固定材料、七例和六件。

**A　字段的书写顺序与 UUID 数组。** 取 `UUID_INIT` 的 a、b、c 和 d0…d7。题给十六进制展示分组为 8-4-4-4-12，最后两组分别给 d0…d1 和 d2…d7。数组下标从0开始。记录 a 的四个移位数与掩码、b 和 c 的高低字节以及尾八项一一对应的位置。另由定宽十六进制字节对分组独立重建16字节，从数组反解原字段和含前导零的题给标签。展示串是题设记录法，源码普通定位 K L30–34 给出形状与长度36。

**B　GUID 字段内倒序和历史拼写。** 对 `GUID_INIT`、`UUID_LE`、`NULL_UUID_LE` 分别标注直接构造、按原实参数序转交和零字段显式转交。按 a 四字节、b 两字节、c 两字节分段转换，d0…d7 保持次序。`uuid_le` 的类型别名及源码兼容说明另作普通定位。令 B[i]=A[π(i)]，π 为 `3,2,1,0,5,4,7,6,8,9,10,11,12,13,14,15`。逐下标核对、复用同一置换还原 A，给两对非零样例的实际差异位置。B03 显示零输入固定点，B02 的回文 a 和相等 c 字节检验“位置互换”与“值实际变化”的区别。

**C　EFI 具名常量和双整数比较。** 先从 P 的两个独立命名宏取完整常量元组，然后依据 F 的 `EFI_GUID(a,b,c,d...)` 分别展开数值位置。F 有自己的宏体，B 的 `GUID_INIT` 仅供独立比较布局。跟随 P L20、F L25、K L11 的三个 include 拼写，记录候选文本关系及 F L65 的 `efi_guid_t` 别名和对齐表达式。按指定数学小端权重分别从 [0…7]、[8…15] 求两个64位值，再与 G 中具名的两个整数独立逐一比较。这是固定数值关系，真实活动头、目标 ABI、有效对齐、对象填充、主机端序、分区内容与启动／磁盘行为均待证。

## 七行常规验收样例

GIVEN 每字节8位，int 和 unsigned int 为32位，unsigned short 为16位，unsigned char 为8位。A/B 的 a 给定为无符号32位值、b/c 为无符号16位值、尾八项为能用一字节表示的非负整数常量；B03 和 C 的源码常量按实际十六进制无后缀拼写解释。所有实参稳定且无副作用。C 两个32位首字段在本模型均为 unsigned int，其余给定常量可由 int 表示。A/B 非零例的 b、c 提升为 int 后仍非负；掩码为 0xff，右移按给定类型取字节。尾八项无移位掩码，在范围内进入对应的 `__u8` 元素。负数、有副作用、超出给定字段的实参及真实编译环境均不作试验。宽整数合成用数学整数，表达式中的幂不表示 C 中的移位操作。

| 例 | 取数入口 | 字段输入（最后二组为八个实参） | 预期数组按下标0…15，从左到右 |
| --- | --- | --- | --- |
| A01 | UUID_INIT | `00112233-4455-6677-8899-aabbccddeeff` | `00 11 22 33 44 55 66 77 88 99 aa bb cc dd ee ff` |
| A02 | UUID_INIT | `81000081-1200-3434-00ff-102030405060` | `81 00 00 81 12 00 34 34 00 ff 10 20 30 40 50 60` |
| B01 | GUID_INIT，取A01字段 | `00112233-4455-6677-8899-aabbccddeeff` | `33 22 11 00 55 44 77 66 88 99 aa bb cc dd ee ff` |
| B02 | UUID_LE → GUID_INIT，取A02字段 | `81000081-1200-3434-00ff-102030405060` | `81 00 00 81 00 12 34 34 00 ff 10 20 30 40 50 60` |
| B03 | NULL_UUID_LE → UUID_LE → GUID_INIT | `00000000-0000-0000-0000-000000000000` | `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` |
| C01 | PARTITION_SYSTEM_GUID → EFI_GUID | `c12a7328-f81f-11d2-ba4b-00a0c93ec93b` | `28 73 2a c1 1f f8 d2 11 ba 4b 00 a0 c9 3e c9 3b` |
| C02 | PARTITION_BASIC_DATA_GUID → EFI_GUID | `ebd0a0a2-b9e5-4433-87c0-68b6b72699c7` | `a2 a0 d0 eb e5 b9 33 44 87 c0 68 b6 b7 26 99 c7` |

每例逐字节以 `floor(x / 256^k) mod 256` 或等价的移位掩码跟随源表达式。第二路从输入字段的固定宽度十六进制字节对取得结果，按各入口的字段内顺序拼接，不借用第一路的数组。七行各自保存两路结果、不同下标集及反解出的原字段。A01/B01 的实际不同下标为 0…7，A02/B02 为 4、5，两对的下标 8…15 全同。

C 两行另列每个半部的 `Σ(v[s+i]×256^i)`，i=0…7，s 为0或8，再从原字段求 `a+2^32×b+2^48×c`、`Σ(d[i]×256^i)`。C01 的两段为 `11d2f81fc12a7328`、`3bc93ec9a0004bba`，与 G 的 LOW、HIGH 分别相等；C02 为 `4433b9e5ebd0a0a2`、`c79926b7b668c087`，与同一原常量对逐项均不等。按两段64位数的低位优先权重分别反排八字节，再接回所给16字节。报告用16位十六进制字符串或无损整数表示每段，保留两项比较，不用浮点舍入值。

## 固定源码、正式证据和普通定位

下表短 Blob 均从 `time@a039d9803ade` 的 Git 对象取得。各文件必须读所列定义**全文**，其后抽取表中对应的定义内物理行。源码行界按 LF 分行，从1起算。

| 代号 | 完整仓内路径 | Git Blob 短12 | 所用正文 |
| --- | --- | --- | --- |
| K | `mykernel/include/linux/kernel/uuid.h` | `6aec9e97cfe5` | L11、15–34，包含关系、uuid_t、字段顺序、展示长度 |
| U | `mykernel/include/uapi/linux/uuid.h` | `d309523e70d6` | L13–36，guid_t、构造、历史别名、全零元组 |
| F | `mykernel/include/linux/block/efi.h` | `9b04d6e4aa27` | L25、65–73，类型表达式和具名可变实参宏 |
| P | `mykernel/block/efi.h` | `1b37e8e462de` | L20、34–36、43–45，两项固定分区类型 |
| G | `mykernel/include/linux/fs/GPT.h` | `c06f8c9ab51a` | L16–17，EFIBOOT_PART_GUID_LOW 和 EFIBOOT_PART_GUID_HIGH 的完整字面值 |
| T | `mykernel/include/uapi/asm-generic/int-ll64.h` | `14802a5ae5f4` | L19–27，候选 __u8、__u16、__u32 拼写；实际活动 typedef 待证 |

完整定义和引文的摘要均为包含最后一个 LF 的原始字节 SHA-256 短12。计数列给出引文字节数、LF 数、TAB 数。坐标和摘要用于取回原文，不能充当原文或证明引文自身未覆盖的断言。

| ID | 唯一符号 | 完整定义、摘要 | P2 原窗、摘要 | 字节/LF/TAB | 可由这段本体直接判断 |
| --- | --- | --- | --- | --- | --- |
| E01 | K::UUID_INIT | 21–28 `a6b679d5d3b5` | 22–26 `54346060248e` | 239/5/41 | 三段字段按移位取高字节在前，尾参数原序 |
| E02 | U::GUID_INIT | 19–26 `9ffa2ea6dd10` | 21–25 `3f6f6ba7df6a` | 229/5/43 | a、b、c 各自低字节在前，尾参数原序 |
| E03 | U::UUID_LE | 30–31 `3ef1eb81c50c` | 30–31 `3ef1eb81c50c` | 116/2/7 | 全部具名实参原序转交 GUID_INIT |
| E04 | F::EFI_GUID | 67–73 `47aa2f62812b` | 68–72 `b1fe50932aef` | 175/5/35 | 低字节先放，c 的高字节后接 d；签名另见 L67 |
| E05 | P::PARTITION_SYSTEM_GUID | 34–36 `ff06af4f84e4` | 35–36 `6c4d8638d5d6` | 101/2/13 | SYSTEM 传给 EFI_GUID 的全部实参 |
| E06 | P::PARTITION_BASIC_DATA_GUID | 43–45 `98f956cc62cc` | 44–45 `26ab4757ee5a` | 100/2/13 | BASIC_DATA 传给 EFI_GUID 的全部实参 |

按 E01…E06 连拼原窗为960字节、21 LF、152 TAB，摘要 `e4e12b68c092`；连拼完整定义为1289字节、31 LF、218 TAB，摘要 `54544e3e0417`。E05 源 L36 的右括号后保留一个空格再换行。普通定位必须包括 K 的结构和长度、U 的结构及 L28–36 全零／兼容来源、F 的类型与签名、P 的包含名、G 两项字面值和 T 的候选拼写。区分宏展开中的实参转交、成员的声明、同值关系和数学重建。结构成员下标是纯值模型，任何实际指针解引用与设备操作均超出合同。

## 六件成果与逐件验收

未来唯一执行目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/`。恢复后的单一作者仅在该目录新增下列六件。固定合同、同时发表的178主审和暂停检查点都按实际发布提交、对象和行段接收。

| 文件 | 应能直接从该件复核的内容 | 该件实际取数的最低来源 |
| --- | --- | --- |
| `MANIFEST.md` | 全六件名称与用途、本人首次 G00、执行父与空目录、工作令/MA/Mne 个人读账、实署名、canary、逐件 P1、各件正式标签数、P6 三数、完整本地 P9 与运行状态 | 同轮三件；实际派单和 G00 原件；工作令 §30–31、协议及直接 master 公约与双分支两处 canary；本次实际冻结六件 |
| `kernel-uuid-guid-field-layout.md` | A/B/C 各自证据与条件、七行可复算数表、整组字段/下标对应、逆向恢复、两对差异下标、两常量的两次整数比较、真实实现缺口 | K/U/F/P/G/T 指定行、合同算例及技术边界、178主审的实际裁定；若引用历史判闭则直接列当批主审 |
| `facts-and-boundaries.yaml` | 唯一七个 case ID 与入口、a/b/c/d[8]、模型、两路16字节、反解值、差异；C 的两个无损64位结果及两项布尔比较。给出具名节点/边和证据 ID，区分 GIVEN、源字面事实、派生算术、待证 | K/U/F/P/G/T 及合同；历史边界逐项链接原件；记录每个使用的普通定位与取值行段 |
| `kernel-uuid-guid-field-layout-paths.dot` | 合法 DOT 文本的图，从具名输入到数组和比较结果，边列 ID、起点/终点、种类、值式、条件和源锚；用文本解析核对 | 独立读 K/U/F/P/G、合同数学关系和对应类型/别名来源；图上每项源码或参照关系都能回到本件的来源 |
| `deferred-findings.yaml` | 明列178采纳后 D00、旧六项归属和原主审、八项历史 U 与四项 U178；闭项保留完整 ID、原状态及原判闭凭证。每个技术待证项保留完整 ID、种类、状态、前提、已知、未知、影响、静态/运行阻塞范围与重启条件。本批新增仅按实，区分实际工具链/ABI 与题外实际调用 | 178主审及178执行待证件所列**各单项**和177原件；174–177主审核各闭合；K/U/F/P/G/T 与合同支持本件自己的模型边界 |
| `evidence.md` | 六个正式 P2 原窗和各自窄主张，列普通锚，逐例给第二法重建及差量、两种图成品的逐字段核比、P6 回取结果 | 从固定 Blob 独立取得六窗与全部普通定位；从实际序列化的 facts、DOT 重新取节点和边；依据合同和原字段重建七行 |

六件均带公约 §2 的十一项来源头：task_id、track_id、record_type、evidence_class、produced_by、model_per_owner、date、base_snapshot、inputs_read、status、open_questions。前两项固定为 `MYOS2-LEAD-002-CORE-CHECK-01` 和 `MYOS2-LEAD-002`。各件再写 followup_id、本人真实角色与后台 UUID、实际可见客户端型号/档位与后端证明状态、authored_by 和 published_by 的不同责任。Markdown 用 YAML 前置头，两件 YAML 用根字段，DOT 用合法首部注释。每件的 inputs_read 列自身实际使用的仓内文件，配合分支、短提交、短 Blob、足以支持自己各项主张的真实行界；外部于仓库的本地原件另列路径与摘要。历史接续、六窗、辅助类型与来源行界都能从消费它的具体文件单独解析。导航到六件的 MANIFEST 总表不能代替各件的实际来源。

两图都覆盖 B03 经两层转交、两项 P 常量到 F 的转交、K/U/F 字段的值来源、C01/C02 两段数学解码和分别与 G 比较。G 的两项是独立固定常量。不要画 F 调用 U、真实内存读写或硬件调用。事实表与 DOT 冻结后分别解析，以边 ID 对齐起讫、种类、条件、精确值式和证据锚，核节点 ID、重复、双方缺／增及字段变化。证据件列两边实取条目数、差集及实际字段，举 B03 转交、C01 低段相等和 C02 高段不等各一条，两侧都给真实来源文件及行号。数表和两种图分别核；数目的巧合不能说明字段或取值相同。

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P1 为六件逐文件扫连续40位大小写十六进制字符，零命中方收。引文只在 evidence.md 出现正式 VERIFIED 标签，对应完整仓内路径::宏名，每个标签后紧接原文围栏。每个强制窗1–5物理行，全保留 TAB、空格、续行符、LF，普通定位另列。P6 从六个冻结成品重新识别所有标签，再从固定对象独立获取原字节和完整定义边界；按上表文件顺序计数应为 0、0、0、0、0、6。仅六窗全部相符时，未来作者才能实报 verified_claims、quotes_reconfirmed、downgraded_to_inferred 为 6、6、0。强制窗不能降级或以隔壁定义、参数释义或摘要代交。此合同本身新增正式标签为0。

P9 第1–5、13项分别核 P1、定义内逐字原窗、来源路径、行界和实际标签计数，以及强制锚齐备。第6项如用外源须有可解析出处，内部检索句柄零；第7、8项取实际 read_channel、startup_selfcheck_quote 和 branch_canary_quotes。启动原句取直接 `master@e8e60cd19540:agent-workspace/conventions.md` §1 第2条 L6。两分支各取 `mykernel/scripts/options_flags.cmake` 的 time L41／直接 master L40，以及 `mykernel/debug/panic.c` 的两侧 L79。逐段原始行字节摘要依次为 `cbbe2a0a6613`、`c507a180ec1d`、`fbc05cdd7f27`、`274d8814828a`，各侧全行本侧命中、对侧零命中。第9、10、12项按纯分析、无补丁、实际交付形态逐条记录适用性；第11项约束实际编译或运行的陈述。完整本地 P9 及实际运行记 `NOT_RUN`。仅允许固定文本、原始字节与普通值核算；项目程序、项目脚本、预处理、编译、链接、Graphviz、QEMU、实机、真实 I/O、漏洞复现与攻击路径均不在任务权限内。

## 发表、恢复和实署名

1. X14 在 `lead@6022f68d8a25` 之后同轮仅增加本合同、第178批主审和五批暂停检查点，保留旧树和原 PR 既有讨论。原 PR17 登记178的 INDEPENDENT_REVIEW、PASS_BOUNDED_SOURCE_MODEL、PASS_PENDING_LOCAL 及179的 TASK_RELEASE、FIVE_BATCH_HOLD；原 PR16 仅作导航。179 的 EXECUTOR_ASSIGNED、FORMAL_DELIVERY、INDEPENDENT_REVIEW 及其任何裁定在本次发表后应为零命中。往批闭项保留原批归属，不再生成判闭标记。按63号只在核对实际远端效果后有限恢复，同一标记只计一次；按198号回传可复制的单一短入口。
2. 174–178 在末批裁定与后继合同远端 G04 成功后封账5/5，X14 停笔暂停。第179批执行保持 HOLD。恢复前 X14 不派、不建、不绑定179作者或独审，不开展首次 G00 或创建执行成果。以后只有 Owner 明确恢复才可核暂停账、单写权、工作树和最新头，再由 X14 为新窗口真实派单。计划角色型号依 §31，实际指派须分别记录；本合同不预占任何179作者或独审实例。
3. 恢复派单后的新作者必须本人接收同轮三件和规范，从实际固定头采首次 G00。确定 time、直接 master、已回读的 lead 发令头与唯一 exec 父 `44222d7c168a`，核目标目录为空、写锁可用、旧执行树和全部讨论冻结。核原 PR16 Open/Ready、PR17 Open/Draft，两 PR 正文、顶评、reviews、行评逐类读到空页，自己的正式交付标记写前零命中。临写前再取活动头和原讨论。实际头、父或范围不符，停在该写入前核清，不替换计划父或补造 G00。
4. 待实际作者本人冻结六件和 P1/P6、SHA/Blob 短12、总字节、自检原件后，X14 方可按真实身份仅代发表六件。执行提交仅一个已核父，原执行树2398个非树条目逐项保留，正式作者回执唯一。原作者本人另外核固定提交、活动分支、API Blob 与原两 PR 全分页，交 READY_FOR_MAINLINE_REVIEW、mainline_acceptance=PENDING、STOP_WRITING。此后才可独立派新审阅者；其与作者、本设计者分属不同实例，按冻结材料自算七例、重取六窗、核双图及历史条目，另出实际技术裁定。X14 只核流程、采纳并发表，设计席不执行或审阅179。
5. 本设计者为 `MYOS2-LEAD-002-CODEX-DESIGN-179`，显示名“MYOS2-A-X14-design179 标识符字段布局合同设计”，实际后台 `01a23653-2b21-73c2-88dc-4633bd9d84cf`，客户端登记 `gpt-6.2-astra / max`，后台型号与强度独立证明 `UNATTESTED`。本人实读现行16项项目规范，工作令截至 §31 L610；MA 共用 1.1-r10.359 合本 L1–572 及对应接收分发原件；Mne 局部接收与命名原件；248、178主审、 G04 与固定历史；本人来源见本件头和本地设计交接。X14 主对话 `01a22f30-ddbe-7641-aeca-413102bb53f7` 客户端登记 `gpt-6.2-astra / ultra`，独立后台证明 `UNATTESTED`。本席交回即停，发表权在 X14。

署名　MYOS2-LEAD-002-CODEX-DESIGN-179　·　2026-12-02　上海时间
