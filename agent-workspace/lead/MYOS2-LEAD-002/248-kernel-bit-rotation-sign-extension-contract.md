---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178
record_type: kernel_bit_rotation_sign_extension_analysis_contract
evidence_class: 固定 Git 定义、同提交历史资料、主线已采纳的 177 独审原件及有界整数模型
produced_by: gpt-6.2-astra
designer: MYOS2-LEAD-002-CODEX-DESIGN-178
designer_task_id: 01a2362d-51ee-7c50-be45-eb8f4cd03f12
designer_agent_path: /root/designer_177
model_per_owner: gpt-6.2-astra / max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
parent_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
publisher_designated: MYOS2-A-X14
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: MyOS2 time@a039d9803ade，直接 master@e8e60cd19540，lead@1e1ef89a2ac8，执行父 b96fa017a84c
source_pin_short12: a039d9803ade
master_short12: e8e60cd19540
lead_design_base_short12: 1e1ef89a2ac8
exec_parent_short12: b96fa017a84c
phase: 2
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
- Meta-Agent@016ab9422da4:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
- Meta-Agent@b234c6c91a2e:current/behavior-guidance-entry.md
- Meta-Agent@b234c6c91a2e:agent-guidance/model-registry.md
- Mnemosyne@273f02080353:README.md
- Mnemosyne@273f02080353:commands/receive-mnemosyne-handoff.md
- Mnemosyne@273f02080353:current/human-approved-spec.md
- Mnemosyne@273f02080353:notes/registries/project-research-display-name-registry-v0.1.md
- snapshots/guidance/review-kit/README.md
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md
- snapshots/guidance/review-kit/FULL-RULES.md
- snapshots/guidance/reading-ranges.json
- snapshots/guidance/verification.json
- snapshots/guidance/sources.json
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-wide-product176-reviewed-integer-rounding177.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/kernel-integer-rounding.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/evidence.md
- mykernel/include/linux/kernel/bitops.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- snapshots/window-174-178/round-177/state.json
- snapshots/window-174-178/round-177/review-adoption.json
- snapshots/window-174-178/round-177/reviewer-notes/original.md
- snapshots/window-174-178/round-177/after-exec/verified.json
- snapshots/window-174-178/round-177/after-exec/objects/verified.json
- snapshots/window-174-178/round-177/author-stop.json
- snapshots/window-174-178/round-177/dispatches/design.json
input_identities:
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md · Blob ddc6117ded77 · L1–610
- lead@1e1ef89a2ac8:agent-workspace/README.md · Blob 1deef3891013 · L1–52
- lead@1e1ef89a2ac8:agent-workspace/conventions.md · Blob ca21465d1319 · L1–63
- lead@1e1ef89a2ac8:agent-workspace/tasks/00-gpt-task-protocol-v2.md · Blob ebb0e304cf48 · L1–117
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md · Blob 4d22d565ab9e · L1–108
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md · Blob a0156f00594d · L1–41
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md · Blob 9a8b0d039cef · L1–45
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md · Blob 2dd70d822b3b · L1–79
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md · Blob 3b92828411e5 · L1–68
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md · Blob ae8f04daa248 · L1–58
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md · Blob c84b0e04c524 · L1–65
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md · Blob a66d24912f6f · L1–68
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md · Blob 9ad1f8667620 · L1–140
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md · Blob 5f2b12f75534 · L1–59
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md · Blob 56dddd4d796d · L1–67
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md · Blob 968a986742bb · L1–122
- Meta-Agent@016ab9422da4:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md · Blob 5118bd5f0696 · L1–17
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md · Blob adf45318ba17 · L1–35
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md · Blob a2ba14792c3d · L1–33
- Meta-Agent@b234c6c91a2e:current/behavior-guidance-entry.md · Blob 881fd8c1076e · L1–49
- Meta-Agent@b234c6c91a2e:agent-guidance/model-registry.md · Blob 0924de22a54d · L1–94
- Mnemosyne@273f02080353:README.md · Blob 03e50b9c9723 · L1–44
- Mnemosyne@273f02080353:commands/receive-mnemosyne-handoff.md · Blob 4db4a5ceaaff · L1–86
- Mnemosyne@273f02080353:current/human-approved-spec.md · Blob 058bdbbe3ccb · L186–205
- Mnemosyne@273f02080353:notes/registries/project-research-display-name-registry-v0.1.md · Blob 725d789916fb · L445–595
- review-kit@590e4eb16508:snapshots/guidance/review-kit/README.md · SHA-256 2022395d8ee4 · L1–19
- review-kit@590e4eb16508:snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md · SHA-256 8a04c2610fe0 · L1–94
- review-kit@590e4eb16508:snapshots/guidance/review-kit/FULL-RULES.md · SHA-256 c875594cc212 · L1–572
- local:snapshots/guidance/reading-ranges.json · SHA-256 a2489297cf4c · L1–530
- local:snapshots/guidance/verification.json · SHA-256 19cb715bf67f · L1–519
- local:snapshots/guidance/sources.json · SHA-256 f9c6cd46bbd6 · L1–92
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md · Blob b7fcb61c5c4a · L35–41
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md · Blob b826b0f04ff8 · L191–201
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md · Blob b8299bdda6bf · L1–282
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md · Blob faa7e197ef6c · L63–86、L216–226
- lead@1e1ef89a2ac8:agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-wide-product176-reviewed-integer-rounding177.md · Blob a87174a7e24c · L65–120
- exec@b96fa017a84c:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/kernel-integer-rounding.md · Blob 495977e3b439 · L104–130
- exec@b96fa017a84c:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml · Blob 49c4f06742a6 · L281–393、L394–457、L459–493、L494–526、L527–606、L607–699、L700–784、L785–839、L841–875、L876–898、L899–901
- exec@b96fa017a84c:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/evidence.md · Blob e500deb0bbb9 · L458–474
- time@a039d9803ade:mykernel/include/linux/kernel/bitops.h · Blob 4b867c99cee0 · L5–6、L53–71、L113–155
- time@a039d9803ade:mykernel/include/uapi/asm-generic/int-ll64.h · Blob 14802a5ae5f4 · L14–21、L26–35
- time@a039d9803ade:mykernel/scripts/options_flags.cmake · Blob 6019436417ad · L41
- master@e8e60cd19540:mykernel/scripts/options_flags.cmake · Blob 69f129d529fe · L40
- time@a039d9803ade:mykernel/debug/panic.c · Blob 2e9d5b195559 · L79
- master@e8e60cd19540:mykernel/debug/panic.c · Blob a66882bf491d · L79
- master@e8e60cd19540:agent-workspace/conventions.md · Blob ca21465d1319 · L6
- local:snapshots/window-174-178/round-177/state.json · SHA-256 36d911edb953 · L1–171
- local:snapshots/window-174-178/round-177/review-adoption.json · SHA-256 f093913cb1b2 · L1–22
- local:snapshots/window-174-178/round-177/reviewer-notes/original.md · SHA-256 5fafc12648d1 · L1–303
- local:snapshots/window-174-178/round-177/after-exec/verified.json · SHA-256 fbda3265bbf7 · L1–112
- local:snapshots/window-174-178/round-177/after-exec/objects/verified.json · SHA-256 67b706456942 · L1–54
- local:snapshots/window-174-178/round-177/author-stop.json · SHA-256 ad2b00eb5878 · L1–22
- local:snapshots/window-174-178/round-177/dispatches/design.json · SHA-256 a45a1f304c01 · L1–16
read_channel: 本地固定 Git Blob、已归档归属明确的原始证据与归档字节，本人逐段读取、文本及数学核对
adopted_review_sha256_short12: 5fafc12648d1
adopted_technical_verdict: PASS_BOUNDED_SOURCE_MODEL
adopted_formal_verdict: PASS_PENDING_LOCAL
D00: []
inherited_closed_items:
- R173-01
- R174-01
- R175-01
- R175-02
- R176-01
- R176-02
full_local_P9: NOT_RUN
actual_execution: NOT_RUN
status: final
execution_status: PENDING_RELEASE_READBACK_AND_ACTUAL_DISPATCH
open_questions:
- 八项既有技术待证按 177 原条目和重启条件保存。
- 178 题设实现假设与真实活动头、编译器、ABI、产物，以及题外输入、实际调用和运行仍待证。
---

# 第 178 批合同　整数的位旋转与字段符号扩展

第 178 批回答三个相关问题。8 位操作数如何经过整数提升再收回 8 位？按 64 位无符号规则，两端的位如何绕回？同一低位字段选定符号位后怎样成为 32 或 64 位有符号值？题目限于六个标量函数、十组给定的普通输入和六个定义内引文窗。每个专题的实例都可以用第二种整数算法验算。

## 发令依据和历史接续

X14 已采纳 177 独审原件，SHA-256 短12 为 `5fafc12648d1`。在 `claude/dazzling-cori-q0dnyt@b96fa017a84c` 的整数取整六件上，有界技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定为 `PASS_PENDING_LOCAL`。R176-01 的五条旧边及 R176-02 的三个旧行段均已判闭，177 的 D00 为空。177 作者 P6 和独审复核各为 `6/6/0`，独审自身新增正式标签为 `0/0/0`。O08 的两条包含路径已在独审原件记明。177 的真实作者已完成其本人写后 G04 并停写。178 作者须从同次发布的 177 主审、177→178 检查点回读固定发表版本，为每份消费旧裁定的新件记下其真实行段和来源。[177 主审](reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md) · [177→178 检查点](checkpoints/2026-12-02-integer-rounding177-reviewed-rotation178.md) · [177 执行回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7341281995)

继承 R173-01、R174-01、R175-01、R175-02 的已闭裁定，增加 R176-01、R176-02 的 177 判闭依据。八项技术待证保留原 ID、状态、范围与重启条件。固定的 177 待证件为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml`，执行提交 `b96fa017a84c`，Blob `49c4f06742a6`。该件 L281–393 为作者提交给 177 独审的两项补正，L394–457 为既有历史裁定，两项补正的最终状态取同次 177 主审。每项技术待证可用一个带短对象号和行界的指针保存原条目，读者能从该项直接找回前提、影响、阻塞范围及重启条件。

| 待证项 | 在 177 待证件的原行 |
| --- | --- |
| U174-01、U174-02 | 459–493、494–526 |
| U175-01、U175-02 | 527–606、607–699 |
| U176-01、U176-02 | 700–784、785–839 |
| U177-01、U177-02 | 841–875、876–898 |

选题依据是工作令 79 的完整工作包原则。设计席在 `lead@1e1ef89a2ac8` 的 `agent-workspace/lead/` 与 `exec@b96fa017a84c` 的 `agent-workspace/results/` 分别检索六个完整标识符，两处均为零命中。第 241 合同 L35–41 处理固定字节／半字排列，246 合同 L191–201 处理乘积缩放，247 合同处理整数取整。本批固定源 `time@a039d9803ade` 的六个函数将移位计数或符号位下标作为输入，各自直接产生标量结果。A01 和 C01 共用低字节以便比较变换，函数间的实际调用关系须以源码为准。

## 三个专题的验收数据

共同模型取每字节 8 位，`int` 与 `unsigned int` 为 32 位，`signed long long` 与 `unsigned long long` 为 64 位。所有实参取题给值且稳定无副作用。数值位从最低位 0 编号。源码别名的普通定位为 `mykernel/include/uapi/asm-generic/int-ll64.h`，Blob `14802a5ae5f4`，L14–21、L26–35。该文件给出字符、整型和两种条件拼写下的 64 位别名。每个运算的实际活动头、目标 ABI、编译器选择另记待证。

**A　窄字旋转。** 对 `rol8`、`ror8`，按 `unsigned int` 先算 `-shift`，令 `p = shift & 7`、`c = (-shift) & 7`。两侧的 `word` 均提升为 `int`，左移最大中间量 `255 << 7 = 32640` 仍可表示。先在提升后的类型做两项移位和按位或，函数返回时折回 `__u8`。表中两项按源码书写顺序记录，求值先后无需假定。A03 两个移位计数都是零，两个或操作数可同时等于原字。

**B　宽字旋转。** 对 `rol64`、`ror64` 用 63 取两个计数掩码，计数仍取自 32 位无符号参数。被移的 `word`、两个中间值、或值与返回值保持 64 位无符号，左移在此宽度内模 `2^64`，右移补零。B01 使用超过字宽的计数，B02 把结果转回，B03 在半字宽处互换高、低 32 个数值位。核对 B03 时可由 `低32位 × 2^32 + 高32位` 单独算回。

| 例与入口 | word，shift | 32 位无符号负计数，p，c | 第一项，第二项 | 合并值 → 返回值（十六进制） |
| --- | --- | --- | --- | --- |
| A01 rol8 | 0x96，3 | 0xfffffffd，3，5 | 0x4b0，0x4 | 0x4b4 → 0xb4 |
| A02 ror8 | 0xb4，11 | 0xfffffff5，3，5 | 0x16，0x1680 | 0x1696 → 0x96 |
| A03 ror8 | 0xa5，8 | 0xfffffff8，0，0 | 0xa5，0xa5 | 0xa5 → 0xa5 |
| B01 rol64 | 0x8000000000000003，65 | 0xffffffbf，1，63 | 0x6，0x1 | 0x7 → 0x0000000000000007 |
| B02 ror64 | 0x0000000000000007，1 | 0xffffffff，1，63 | 0x3，0x8000000000000000 | 0x8000000000000003 → 0x8000000000000003 |
| B03 ror64 | 0x0123456789abcdef，32 | 0xffffffe0，32，32 | 0x0000000001234567，0x89abcdef00000000 | 0x89abcdef01234567 → 0x89abcdef01234567 |

A、B 的第二种算法从输入中每个置位位号 `j` 出发。左旋把它放到 `(j + shift) mod w`，右旋放到 `(j − shift) mod w`，按最终位号重建结果。逐例比较源表达式的返回值与独立重建值，另核 A01→A02、B01→B02 的原字回收。以类型与宽度说明 A03 双零计数和 B01 跨最高位的结果如何得到。

**C　字段符号扩展。** 给定 `w=32/64`、`0≤index<w`，源码先以 `int` 求 `w−1−index`，存入 `__u8 shift`。用作移位量时它经整数提升。按宽度 `w` 对无符号 `value` 左移，将完整的左移结果转换为 `__s32` 或 `__s64`，随后才执行有符号右移。条件模型取二补数位型、超出有符号范围时按同一位型解释，负有符号值右移时高位补符号位。明确说明相应目标实现待证，并说明正值和零位移各采用了哪些条件。

| 例和输入 | index → shift | 左移位型 → 转换后的有符号数 | 保留字段，字段符号位 | 有符号返回值／同宽位型 |
| --- | --- | --- | --- | --- |
| C01 sign_extend32(0xa5a500b4) | 7 → 24 | 0xb4000000 → −1275068416 | 0xb4，1 | −76／0xffffffb4 |
| C02 sign_extend32(0xa5a50034) | 7 → 24 | 0x34000000 → 872415232 | 0x34，0 | 52／0x00000034 |
| C03 sign_extend64(0x0000000100000003) | 32 → 31 | 0x8000000180000000 → −9223372030412324864 | 0x100000003，1 | −4294967293／0xffffffff00000003 |
| C04 sign_extend64(0x0000000100000003) | 63 → 0 | 0x0000000100000003 → 4294967299 | 0x100000003，0 | 4294967299／0x0000000100000003 |

独立参照直接取低 `index+1` 位得到 `m`，在字段符号位为 1 时算 `m−2^(index+1)`，为 0 时取 `m`。这里的幂采用任意精度数学整数。分别比较四例的有符号数和同宽位型。用 C01/C02 解释输入高位的去向，以及 C03/C04 同一 64 位输入为何得出符号相反的值。A01 的 `0xb4` 与 C01 的低字节相同，此联系属于题设数据。

## 源定义与 P2 逐字引文

以下均为 `time@a039d9803ade:mykernel/include/linux/kernel/bitops.h`，Git Blob `4b867c99cee0`。定义与引文的摘要为相应连续原字节的 SHA-256 短12，包含末尾 LF。E01–E06 属 `MyOS2:178`。每个正式窗均位于自己的函数本体，逐窗断言限于引用行所显示的操作。签名、类型提升、独立数值算法和实现前提用完整定义、普通类型定位或模型依据说明。

| ID／定义 | 完整定义行／摘要 | 引文行／摘要 | 字节/LF/TAB | 对应操作 |
| --- | --- | --- | ---: | --- |
| E01 rol8 | 118–121／1cb7998f496b | 120／5a2f910ff0d3 | 59/1/2 | 左移按正计数、右移按无符号负计数，用 7 掩码并合并 |
| E02 ror8 | 128–131／7e456d8ba37c | 130／c2ca631b755c | 59/1/2 | 右移按正计数、左移按无符号负计数，用 7 掩码并合并 |
| E03 rol64 | 58–61／027361616863 | 60／21a6c4450fb0 | 61/1/2 | 左旋两项使用 63 计数掩码并合并 |
| E04 ror64 | 68–71／d8cc76ce1566 | 70／00b2e75cb298 | 61/1/2 | 右旋两项使用 63 计数掩码并合并 |
| E05 sign_extend32 | 140–144／0b37ed9900e3 | 142–143／4b3a56c1d6c9 | 70/2/4 | 取 31 减下标，左移结果先转为 __s32 再右移 |
| E06 sign_extend64 | 151–155／006732679917 | 153–154／dc2530eb50c2 | 70/2/4 | 取 63 减下标，左移结果先转为 __s64 再右移 |

六个引文按表序拼接共 380 字节、8 LF、16 TAB，摘要 `960ada0646d7`。符号位下标的文档前提在同文件 L133–155。两个实际包含行在 L5–6。每个使用这些普通定位的件列出自身所用的准确行界。

## 六件成果与直接取数

执行分支唯一新目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/`。在该目录交付以下六件。

| 件名 | 可独立取得的内容 |
| --- | --- |
| `MANIFEST.md` | 六件用途及相对路径、作者真实席位与任务 UUID、客户端型号与强度、后端证明状态、本人读账、首次 G00、启动核对、双分支金丝雀、逐件自检与 P6 三计数。 |
| `kernel-bit-rotation-sign-extension.md` | 六个入口各自的输入／中间／返回类型。每专题带读一例，说明窄字提升、宽字绕回及转换与右移次序，引用本批场景、证据及边界 ID。 |
| `facts-and-boundaries.yaml` | 可独取的十行结构化样例及模型边界，每行独立标明函数、输入类型和值、宽度、计数或下标、表列中间量、返回类型和值、独立参照值和差量。含可解析的节点与边。 |
| `kernel-bit-rotation-sign-extension-paths.dot` | 以有向 DOT 独立保存与事实件相同的新运算关系。每条边的端点、稳定 ID、种类、值式、条件、源锚可直接从本件的边语法取出。 |
| `deferred-findings.yaml` | 177 D00 空、六项历史判闭及八项既有待证的逐项指针。本批记真实工具链／类型选择与有符号转换、负值右移的待证条件，以及题外输入、实际调用与运行待证。每项给出已知、未知、影响、阻塞的结论和可观察的重启条件。 |
| `evidence.md` | 六个正式 P2 引文与窄断言、必要普通定位，报告十例第二种算法的独立结果及差量，包含两组旋转逆向核对、B03 的半宽复合、C03/C04 的字段比较及两种图的实际字段差量。 |

十行完整数字只需在事实件保存一次。宽值可用约定一致的 `0x` 字符串、十进制有符号字符串或无损整数，给出编码方式，独立消费者无需从自然语言拆分多个字段。批内标识如 `MyOS2:178:A01`、`MyOS2:178:E01` 可直接解引用。图中体现正／负计数如何各自进入对应的移位，或值怎样收回为 8 位或保持 64 位，C 图体现下标决定的移位量同时进入左右两次移位，左移数据先经带符号转换。运算关系、题设条件和独立公式各有可识别的类型。模型用来解释的位号重排、符号条件、例间逆向配对须标明其依据。图的尺寸以能从参数沿到返回值为准，可共享确实相同的节点或边，条件能区分不同入口。作者冻结后独立解析 YAML 和 DOT，按边 ID 核端点、边种、值式、条件、源锚，报缺、增、变更与重复 ID 的实数。

每件分别具有公约 §2 的十一项来源头，另有本批 followup_id、实际作者席位和 UUID、可见型号／档位、后端 `UNATTESTED`。Markdown 用 YAML 前置头，两个 YAML 用根字段，DOT 用合法起始注释。逐件 `inputs_read` 对应实际读取的仓内路径，另列该件能解析的分支、短提交、短 Blob 和足以支持本件各事实的行界。同件的源锚、历史条目和发表三件与逐件对象表一致。跨文件指向有明确批号与目标 ID，历史原文可按 18 号规范逐项导航。不得以目录、另一件的总清单或其他实例的阅读代替本件的出处。

## 验收、发表与五批窗口

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P1 对六件分别查连续 40 位大小写十六进制字符，命中应为零。输出版标、短提交、短 Blob 和短内容摘要均用短12。P2 的正式标签仅置于 `evidence.md`，每个完整仓内路径和真实函数名标签后立即接围栏代码块，逐字保存本合同表内 1–2 个物理行、TAB、空格和 LF，再陈述该窗支持的具体操作。其他五件使用普通证据 ID。P6 从冻结文件重新识别所有标签，逐窗与另取固定 Blob 的完整定义及指定原字节比对，按六件顺序计数目标为 0、0、0、0、0、6。仅在六窗均通过时可报本批作者 `verified_claims=6`、`quotes_reconfirmed=6`、`downgraded_to_inferred=0`。将历史作者数、独审复核数与本人的计数分列。

按 P9 第 1–5、13 项检查逐件 P1、元数据、路径和主张对应的本体内引文。第 6–8 项记录真实 `read_channel`、出处、`startup_selfcheck_quote` 和 `branch_canary_quotes`。本人从直接 `master@e8e60cd19540` 的 `agent-workspace/conventions.md` §1 第 2 条 L6 取完整启动原句，两侧分别从 `mykernel/scripts/options_flags.cmake` 的 time L41／master L40 与 `mykernel/debug/panic.c` 的 time L79／master L79 取整物理行，核本侧命中且对侧零命中。四行摘要依次为 `cbbe2a0a6613`、`c507a180ec1d`、`fbc05cdd7f27`、`274d8814828a`。按第 9–12 项逐项说明分析文档适用性。完整本地 P9、实际运行记 `NOT_RUN`。阶段 2 可核固定文本、原始字节和普通整数数学，项目程序／项目脚本、预处理、编译、链接、Graphviz、QEMU、实机和实际 I/O 均为 `NOT_RUN`。

1. X14 在原 lead 分支同次仅加本 248 合同、177 主审和 177→178 检查点，原 PR17 唯一标记登记 177 独审、实际裁定和判闭、178 任务发布，原 PR16 作导航。待三件固定提交、活动分支文件、API Blob 与原 PR 全部分页写后 G04 通过，主线可真实派单给新作者 `MYOS2-LEAD-002-CODEX-EXEC-38`（可见 `gpt-6.2-sol / max`）。发布前的合同原件状态为待发表回读与实际派单。
2. 新作者本人按实际派单接收同次三件及规范原文。从本人首次 G00 固定 time、直接 master、lead 发令头与执行父，确认目标目录为空、单写者可用，逐类读原 PR16 Open/Ready、PR17 Open/Draft 的正文、顶评、reviews 和行评至空页。冻结既有执行树与讨论，确认作者正式回执在写前零命中。临写前复核最新头与讨论。来源读取、实际尝试和有限恢复按 63 号记录。
3. 作者自核、冻结六件并交真实 UUID、六个 Git Blob 短12、总字节、P1/P6、自检原件和摘要。X14 为唯一发表者，在执行分支以 `b96fa017a84c` 为单父、仅加新六件，核旧 2,392 个非树条目及原讨论，原 PR17 唯一正式回执归实际 EXEC-38。原作者与代发表者分别署名。同一作者本人随后核固定提交、活动分支、API Blob 及原 PR 全分页回读，交 `READY_FOR_MAINLINE_REVIEW`、`mainline_acceptance=PENDING`、`STOP_WRITING`。
4. 178 的技术独审须另派独立于作者及本设计席的真实新实例（可见 `gpt-6.2-astra / max`）。独审另算十例、重取六个定义内引文、解析冻结的两种图、逐件抽回来源和历史状态，出具新的实际裁定。178 为本五批窗口最后一个已授权执行批次。178 裁定与 179 合同由主线同轮发表，两者最终回读后暂停。179 合同标明 `HOLD_UNTIL_OWNER_RESUMES`，179 作者派单等待业主恢复。
5. 设计原件由 `MYOS2-LEAD-002-CODEX-DESIGN-178` 本人签署，真实任务 `01a2362d-51ee-7c50-be45-eb8f4cd03f12`，可见 `gpt-6.2-astra / max`，后台独立证明 `UNATTESTED`。本人实读现行 16 项主线规范（工作令截至 §31），MA 1.1-r10.359 合本 L1–572 及接收、分发原件，Mne 局部接收与项目命名条款。读账、固定出处和验算收据存于设计交接。设计原件提交的发表计数为零。

署名　MYOS2-LEAD-002-CODEX-DESIGN-178　·　2026-12-02　上海时间
