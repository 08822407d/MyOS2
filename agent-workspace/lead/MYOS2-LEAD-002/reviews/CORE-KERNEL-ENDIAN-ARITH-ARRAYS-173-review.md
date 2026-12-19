---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173
record_type: independent_mainline_review
evidence_class: 固定 Git 与 GitHub 后验、独立有界源码复核及主线裁定
produced_by: MYOS2-A-X14 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/evidence.md
status: final
open_questions: []
reviewed_commit_short12: 1cd9d0d67812
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R173-01
closed_items: []
independent_reviewer: MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-173
reviewer_client: gpt-6.2-astra / max
author_P6: 10/10/0
independent_recheck_P6: 10/10/0
actual_exec_G04: PASS
lead_writeback_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
successor_execution: HOLD_UNTIL_OWNER_RESUMES
---

# 第173批主线裁定

**173 的二十个数值场景全部通过有界验收，正式裁定 RETURN_DOCUMENTATION。R173-01 限于事实图和 DOT 的 15 条边类型与 2 条分支条件。** [冻结六件](https://github.com/08822407d/MyOS2/tree/1cd9d0d67812/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173) · [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7307461242)

独审从固定源码重建了 12 个加法场景及 8 个数组场景，取得 28 次源码模型元素取值与 28 次赋值。主线按整数加法和独立字节排列核对各模型的输入编码、C 运算结果、赋回值、数组中间态及末态，亦对十个正式窗和四十个普通定位逐字回源。按本批给定模型可消费三专题的数值和数组结果。实际工具链与目标机行为继续列为待证。

主线复查了完整图的 134 个节点及各受影响边的两个端点，从 228 条边中按源节点的含义筛出 15 条。六个加法各有读值和加法结果两个输入，另有一个原位读值和两个复制源元素值；它们把数值传入转换表达式。旧 DOT 与 facts 均将它们标成宏展开。s4 的宏结果来自 __swab32p 的通用分支，s5 的返回值赋回发生在 __swab32s 的通用分支，两条旧记录的条件为空。主线采纳独审的 R173-01，十七条旧边在修正前按此限定消费。172 已关闭的 R170-01 保持结案。

初始 D00 为空是作者接收和冻结时的状态；R173-01 来自本次独审。174 合同列出准确旧边、固定对象和逐项验收条件。该合同的执行须等 Owner 恢复五批节奏。

X14a 编写并自检，父任务 X14 逐字节发表。作者从固定 Git 和父任务取得的 GitHub 原始响应完成本人回读并 STOP_WRITING。X14b 以独立上下文复核固定源码与成品，主线采纳范围见上文。本轮发表 174 合同并核验取件入口，随后工作停在 5/5。174 作者开工待 Owner 恢复。[第174批合同](../244-kernel-packed-bcd-contract.md) · [检查点](../checkpoints/2026-12-01-endian173-reviewed-bcd174-hold.md)

以下保留 X14b 独审原文。原报告的 SHA-256 短12 为 `166997edb0d8`。

---
task_id: MYOS2-LEAD-002-CODEX-REVIEW-173
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173
record_type: independent_review_recommendation
evidence_class: FIXED_SOURCE_MODEL_AND_RETAINED_PUBLICATION_BYTES
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / Max
reviewer: MYOS2-A-X14b
client_selected_effort: max
backend_model_and_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time
source_pin_short12: a039d9803ade
lead_short12: e9f9ccd7c0fe
reviewed_exec_short12: 1cd9d0d67812
only_parent_short12: d4a41069d1f8
inputs_read:
  - agent-workspace/README.md
  - agent-workspace/conventions.md
  - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  - agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
  - agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
  - agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
  - agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
  - agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
  - agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
  - agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
  - agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
  - agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/00-handoff.md
  - agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md
  - agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
  - agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
  - agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
  - agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-TYPED-OBJECTS-172-review.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/MANIFEST.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/deferred-findings.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/evidence.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/MANIFEST.md
  - agent-workspace/tasks/00-gpt-task-protocol-v2.md
  - mykernel/arch/x86_64/include/asm/byteorder.h
  - mykernel/debug/panic.c
  - mykernel/include/linux/compiler/compiler_types.h
  - mykernel/include/linux/kernel/asm-generic/int-ll64.h
  - mykernel/include/linux/kernel/byteorder/big_endian.h
  - mykernel/include/linux/kernel/byteorder/generic.h
  - mykernel/include/linux/kernel/byteorder/little_endian.h
  - mykernel/include/linux/kernel/swab.h
  - mykernel/include/linux/kernel/types.h
  - mykernel/include/uapi/asm-generic/int-ll64.h
  - mykernel/include/uapi/linux/byteorder/big_endian.h
  - mykernel/include/uapi/linux/byteorder/little_endian.h
  - mykernel/include/uapi/linux/swab.h
  - mykernel/include/uapi/linux/types.h
  - mykernel/scripts/options_flags.cmake
  - snapshots/guidance/reading-ranges.json
  - snapshots/guidance/review-kit/FULL-RULES.md
  - snapshots/round-172/after-lead/objects/
  - snapshots/round-172/comment-lead-17-markers.json
  - snapshots/round-172/comment-lead-17-request.json
  - snapshots/round-172/comment-lead-17-response.json
  - snapshots/round-173/package.json
  - snapshots/round-173/state.json
  - snapshots/round-173/author-notes/X14a-prepublication-check.json
  - snapshots/round-173/candidate-exec/
  - snapshots/round-173/author-handback.json
  - snapshots/round-173/initial-g00/
  - snapshots/round-173/before-exec/
  - snapshots/round-173/after-exec/
  - snapshots/round-173/comment-exec-17-response.json
status: final
open_questions:
  - R173-01
technical_recommendation: PASS_BOUNDED_SOURCE_MODEL
formal_recommendation: RETURN_DOCUMENTATION
author_initial_D00: []
suggested_new_D00: [R173-01]
independent_recheck_P1: 0
independent_recheck_P6: 10/10/0
new_review_P6: 0/0/0
full_local_P9: NOT_RUN
---

# 第 173 批独立验收意见

**建议技术裁定 `PASS_BOUNDED_SOURCE_MODEL`，正式交付 `RETURN_DOCUMENTATION`。** 六类编码加法、LE32 原位往返、BE32 分离复制的二十个场景全部通过。十个正式窗、四十个普通定位，以及冻结六件与实际发表的对应关系通过。建议主线登记一项 `CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01`。两份图数据把十五条实参值关系标成宏展开，另有两条结果或返回边漏记源码分支条件。可据正文与逐场景事实消费数值和赋值次数，按类型提取词法路径或跨分支引用这十七条边须等补正。历史 `R170-01` 已由 172 主线判闭。173 合同和作者冻结件的初始 D00 均为空。

## 依据、本人读账与取件

独审席 X14b／CODEX-REVIEW-173。合同设计与成稿由其他席位完成。我在本机 `/home/cheyh/projs/myos2-x14-local` 读取 `repository` 的固定 Git 对象，核 `lead`、`exec`、`source-time`、`source-master` 检出的 HEAD 与跟踪引用。个人客户端选择及本次任务设置均显示 `gpt-6.2-astra / max`。后台实际服务型号与推理强度为 `UNATTESTED`。X14a 在六件中声明以 `gpt-6.2-sol / max` 编写，X14 独占网络采集与远端发表。本报告的复核来自我自己的本机读数。

主线目录 `agent-workspace/lead/MYOS2-LEAD-002/` 下，`243-kernel-endian-arith-arrays-contract.md` L1–74，Blob `bba721868caf`，L42–63 给定对象和输入，L66–74 规定证据、发表、暂停点。`reviews/CORE-KERNEL-SWAB-TYPED-OBJECTS-172-review.md` Blob `0690c4204a10`，我读了新增主审说明并逐字对上 L54–290 内嵌的本人上批原文，原文 SHA-256 短12 `d47e9d69c6ae`。L42–48 是 172 正式裁定及 R170-01 闭案凭据。两件均据 `lead@e9f9ccd7c0fe`。相对上一固定 lead，三项新增为合同、裁定与检查点，原规范文件无变更。[243 合同](https://github.com/08822407d/MyOS2/blob/e9f9ccd7c0fe/agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md) · [172 主审](https://github.com/08822407d/MyOS2/blob/e9f9ccd7c0fe/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-TYPED-OBJECTS-172-review.md)

我依 239 的 `02-model-collaboration.md`（`0352bdb51fce`）复用本人 169–172 同版读账。对照 `snapshots/guidance/reading-ranges.json`（文件 SHA-256 短12 `a2489297cf4c`）的 31 个索引项复核字节标识，并对照 `snapshots/guidance/review-kit/FULL-RULES.md`（`c875594cc212`）逐段比对 15 个原成员。共享版本 `1.1-r10.359`。工作令采用已补读至 L598 的 `00-work-order.md`（`fa214b2e4604`），其中第30条 L577–598 适用于本窗口。`conventions.md`（`ca21465d1319`）、任务协议（`ebb0e304cf48`）、63（`2dd70d822b3b`）与 79（`3b92828411e5`）同版。旧迁移索引在其固定提交校验，工作令另核现版。作者在 MANIFEST L68 起登记的个人阅读另计。新读包括 243、172 主审、173 完整六件、下述固定源码和三阶段原始物证。

发表目录为 `exec@1cd9d0d67812:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/`。下表的文件名同时适用于本报告后文的成品行号。Git Blob 与原始文件 SHA-256 分别计算，均列短12。六件均以 LF 结尾，CR 总数为零。[冻结六件](https://github.com/08822407d/MyOS2/tree/1cd9d0d67812/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173)

| 文件 | Git Blob | SHA-256 | 字节 / LF | 本人核对的用途 |
| --- | --- | --- | ---: | --- |
| `MANIFEST.md` | `d73906af17d1` | `44a5fbae8065` | 25520 / 755 | 接收、读账、G00、目录和作者自检 |
| `kernel-endian-arith-arrays.md` | `06212730e997` | `1602d8cb6299` | 15833 / 164 | 三专题与二十场景正文 |
| `facts-and-boundaries.yaml` | `67436182e088` | `7f284ce7ffc6` | 175867 / 6482 | 条件、逐步事件、图、引文与边界 |
| `kernel-endian-arith-arrays-paths.dot` | `eccc04d24dc0` | `874949d1950a` | 53520 / 398 | 有类型、条件、定位的关系图 |
| `deferred-findings.yaml` | `a77a83324af0` | `9988b9ecd902` | 3827 / 112 | 冻结时的 D00、未证边界 |
| `evidence.md` | `e11ff0a88aa9` | `2f8828770d2d` | 29821 / 914 | 逐窗原文、普通定位及 EOF |

合计 304388 字节、8825 个 LF。逐件解析 Markdown 首部、YAML 根映射及 DOT 首注释，查齐合同 L68 的十一字段及作者、日期、源 pin 和阶段。按表顺序，`inputs_read` 路径数为 35、14、19、8、16、19，逐一解析到固定对象。技术正文清单覆盖 O01–O33 的来源及合同，事实与证据覆盖全部五十处定位，DOT 覆盖其节点和边所引的文件，待证件覆盖两个缺口涉及的文件。MANIFEST L635 起及 L738–745 的六项目录对应冻结文件，L709 给出共同取件目录。归属、定位和目录身份通过，图的消费承诺单独见 R173-01。

## 给定对象与路径

下列源码均用 `time@a039d9803ade`，行号按 Blob 原始物理行。`mykernel/include/linux/kernel/byteorder/generic.h`（`1053028a0d63`，下称 `generic.h`）全文 209 行。L5 引 asm，`mykernel/arch/x86_64/include/asm/byteorder.h`（`5b4b28d5abc9`）L5 实写小端 wrapper。`mykernel/include/linux/kernel/byteorder/little_endian.h`（`9e39612cf7b7`）和同目录 `big_endian.h`（`409bc5c1c3ac`）各在 L5 引对应 UAPI，L11 引通用头。模型 L 采用 `mykernel/include/uapi/linux/byteorder/little_endian.h`（`22ef935d42e7`），模型 B 采用同目录 `big_endian.h`（`c575127647d1`）。B 的依据是合同给定另一套宏。实际活动头与目标机物理端序仍待证。[固定通用头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/byteorder/generic.h)

两个模型各自使用已分配、自然对齐、初始化、正确类型的正常对象。`CHAR_BIT=8`，`int` 与 `unsigned int` 为 32 位，u16、u32、u64 分别采用 `unsigned short`、`unsigned int`、`unsigned long long` 的合同位宽，`size_t` 能表示表内下标。O13–O21 涵盖 `mykernel/include/uapi/linux/types.h`（`a4b78ee2a072`，L25–37）、`mykernel/include/linux/compiler/compiler_types.h`（`77c23bdeda76`，L18–19、35–42、63–71）、`mykernel/include/linux/kernel/types.h`（`ef531baa8317`，L69–72）及两份 `int-ll64.h`（`101d49bbd30f`、`14802a5ae5f4`）。编码类型依原文保存 `__bitwise`，普通数值按无注解副作用的给定条件计算。表内编码均为定宽数值。

从 `generic.h` L88–99 的十二个公开别名出发，比过两份 UAPI L32–43 的二十四条编解码定义。模型 L 的 LE 和模型 B 的 BE 经过类型转换保持数值，另两条方向反序。反序路线用 `mykernel/include/linux/kernel/swab.h`（`68562875007f`）及 `mykernel/include/uapi/linux/swab.h`（`cdb1158ef2ec`，下称 UAPI swab）。其 L106–139 选择值宏，L53–82 定界值函数，L14–35 给出掩码和移位。合同选无相应架构覆盖、无内建、普通非常量分支，64 位走整字分支。我从输入重建各步，通过定宽字节位置逆序和掩码移位交叉计算，然后与序列化的正文及事实逐项比较。[固定 UAPI swab](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/swab.h)

## 专题一 · 编码整数就地加法

`generic.h` 的每个函数从 `*var` 取一次编码，解码后与按值传入的 CPU 加数相加，重编码后对同一对象赋值一次，函数返回 `void`。表中每行的 L、B 为两个独立场景，全部数值均为十六进制。逻辑初值也就是旧编码解码后的值，末列为我从最终对象再次独立解码所得。与正文 L65–84、事实 `cases` L587 起相符。

| 组 | 逻辑初值 + 加数 | 旧编码 L / B | 数学和 | C 加法类型和全宽结果 | 最终对象 L / B | 两模型最终解码 |
| --- | --- | --- | --- | --- | --- | --- |
| L16 | `fffe + 3` | `fffe / feff` | `10001` | int `00010001` | `0001 / 0100` | `0001` |
| L32 | `010203f0 + 23` | `010203f0 / f0030201` | `1020413` | unsigned int `01020413` | `01020413 / 13040201` | `01020413` |
| L64 | `fffffffffffffffe + 5` | `fffffffffffffffe / feffffffffffffff` | `10000000000000003` | unsigned long long `0000000000000003` | `0000000000000003 / 0300000000000000` | `0000000000000003` |
| B16 | `00ff + 31` | `ff00 / 00ff` | `130` | int `00000130` | `3001 / 0130` | `0130` |
| B32 | `ffffffff + 2` | `ffffffff / ffffffff` | `100000001` | unsigned int `00000001` | `01000000 / 00000001` | `00000001` |
| B64 | `0123456789abcdf0 + 21` | `f0cdab8967452301 / 0123456789abcdf0` | `123456789abce11` | unsigned long long `0123456789abce11` | `11ceab8967452301 / 0123456789abce11` | `0123456789abce11` |

16 位两操作数经整数提升后以 int 相加。保持数值的编码宏显式转 `__u16`，反序编码所选路径在调用 `__fswab16(__u16 val)` 时将加法结果转换为形参宽度，随后对已收窄值反序。因而 L16 的 `10001` 在加法后仍可表示，收窄与赋回各有位置。32／64 位保持各自无符号类型，B32 与 L64 已在加法表达式中按字宽取模。六组共十二次对象取值和十二次赋值，独立解码校验另计。

## 专题二 · LE32 原位往返

`generic.h` L170–176 先编码，L162–168 再解码。两遍各从同一原始下标 1 和相同的初始 `unsigned int words` 开始。两套 UAPI L95–96 的实际宏语句在 L 求值并丢弃指针，在 B 把指针传给 `__swab32s`。B 的通用体经 `__swab32p` 取所指值并对同一元素赋值。下表给出两遍返回时的全数组。设 A＝`11223344 01020304 80000001 aabbccdd`，S＝`11223344 04030201 01000080 aabbccdd`。

| 场景 | 每遍旧 words → 新值及真假 | 每遍宏指针求值 / 元素取值 / 元素赋值 | 每遍 buf 终点 | 首遍 / 次遍返回 |
| --- | --- | --- | --- | --- |
| I0.L | `0→ffffffff` 假 | 0 / 0 / 0 | 1 | A / A |
| I0.B | `0→ffffffff` 假 | 0 / 0 / 0 | 1 | A / A |
| I2.L | `2→1` 真、`1→0` 真、`0→ffffffff` 假 | 2 / 0 / 0 | 3 | A / A |
| I2.B | `2→1` 真、`1→0` 真、`0→ffffffff` 假 | 2 / 2 / 2 | 3 | S / A |

I2 的每个真分支在宏语句后才增加局部 buf，访问位置依次是 1、2，下标 3 为末假判断时的指针位置。I2.B 首遍分别写 `04030201`、`01000080`，次遍分别写回 `01020304`、`80000001`。I2.L 虽有四次宏指针求值，所指对象的读写次数均为零。四场景八遍合计十六次条件判断、八次入体、八次宏指针求值、八次指针递增、四次元素取值及四次元素赋值。可据正文 L86–120 和事实逐步记录复核。

## 专题三 · BE32 分离数组复制

`generic.h` L193–199 从 `const u32 *src` 向 `__be32 *dst` 赋值，L201–207 从 `const __be32 *src` 向另一 `u32 *dst` 赋值。三对象独立、有效且互不重叠。定义完整数组如下，每列从左至右为下标 0–3。

| 名称 | 元素 0、1、2、3 |
| --- | --- |
| P，初始 CPU 源 | `01234567 80000001 00ff1122 55555555` |
| D，初始 BE 目的 | `a5a5a5a5 a5a5a5a5 a5a5a5a5 a5a5a5a5` |
| Q，初始 CPU 回读目的 | `cccccccc cccccccc cccccccc cccccccc` |
| DL，L 写入的 BE 目的 | `67452301 01000080 2211ff00 a5a5a5a5` |
| DB，B 写入的 BE 目的 | `01234567 80000001 00ff1122 a5a5a5a5` |
| V，三项回读后的 CPU 目的 | `01234567 80000001 00ff1122 cccccccc` |

| 场景 | 每遍判断与末写位置 | 首遍结束（CPU 源，BE 目的，CPU 回读目的） | 次遍结束（同序） |
| --- | --- | --- | --- |
| C0.L | `i=0` 假，无赋值 | P，D，Q | P，D，Q |
| C0.B | `i=0` 假，无赋值 | P，D，Q | P，D，Q |
| C3.L | `i=0,1,2` 真，`3` 假，末写 2 | P，DL，Q | P，DL，V |
| C3.B | `i=0,1,2` 真，`3` 假，末写 2 | P，DB，Q | P，DB，V |

逐下标比较，L 的三对 CPU→BE 数值为 `01234567→67452301`、`80000001→01000080`、`00ff1122→2211ff00`，回读逐对取反向。B 的三个值各自保持且确实向目的对象赋值。所有方向的参数指针均保持入口位置 0，每个真条件读取一个源元素并写一个目的元素，只有局部 `size_t i` 增加。四场景八遍合计二十次条件判断、十二次入体、十二次索引递增、十二次取值及十二次赋值。核正文 L122–160、事实 `cases` 及 L2836–2850 总表。三专题合计二十八次源码模型元素取值、二十八次源码模型元素赋值，包含末值恢复的实际赋值，计数范围限于源模型。

## 正式窗与普通原文

固定 `generic.h` 的十个完整定义和窗位置依次如下。F01–F06 的函数分别为 LE16、LE32、LE64、BE16、BE32、BE64 加法。

| 标识 | 完整函数物理行 | 逐字节核对的正式窗物理行 |
| --- | --- | --- |
| F01 / F02 / F03 | 146–149 / 151–154 / 156–159 | 148 / 153 / 158 |
| F04 / F05 / F06 | 178–181 / 183–186 / 188–191 | 180 / 185 / 190 |
| F07 / F08 | LE32 解码 162–168 / 编码 170–176 | 164–166 / 172–174 |
| F09 / F10 | BE32 编码 193–199 / 解码 201–207 | 197–198 / 205–206 |

我按 `evidence.md` L49–194、L197–914 的实际标记和代码围栏逐项切片，再对 `facts-and-boundaries.yaml` L5438–5648、L5649–6423 中解出的原文与字段逐项核。固定 Blob、物理起止、连续性、函数归属、原字节、TAB、行尾及是否到 EOF 均一致。正式窗合计 512 字节、16 物理行、16 LF、38 TAB、16 个行首 TAB 的行。普通定位合计 11856 字节、317 物理行、316 LF、588 TAB、238 个行首 TAB 的行。O37 的 `mykernel/scripts/options_flags.cmake` L81–85（`6019436417ad`）末字节是右括号，174 字节、4 LF。O38 的 `generic.h` L207–209 含真实文件终末 LF。

O01–O12 覆盖入口、wrapper、两套标量和原位宏，O13–O21 覆盖注解和类型，O22–O33 覆盖 swab 别名、值函数、指针函数及赋回。O34 的公约启动原句来自直接 master 同版 L6。O35、O36 的两项分支金丝雀分别来自 time 的 flags L41、panic L79，检索直接 master 同路径均无相同原句。O39 据现版工作令 L143–144，O40 据 172 主审 L42–48。六件 P1 逐件为 0。作者 P6 为 10/10/0，我从成品重核也是 10/10/0，十条正式标记全部在证据件。四十个普通定位各自成立。本报告新增正式窗 P6 为 0/0/0。

## R173-01 · 宏展开、实参取值与分支返回

**建议正式退回的范围是事实图与 DOT 中十五条值关系的类型，以及两条结果或返回边的分支条件。** 合同 L66 要求两份表示区分源码调用、宏替换、条件选路、值返回、元素赋值。MANIFEST L742–743 明示可据图确定词法路线并按 guard 消费。我把 DOT 全文解析为 134 节点、228 边、16 种边类型，与事实 L2851–5437 的节点、边 ID、两端、种类、标签、guard 与定位逐项比较，一一相同。问题在两份表示共同的含义。

十五条边的源节点类型为已取的左值数值、C 加法表达式、已取的元素或源元素数值，标签说明把该值交给解码器或编码器，边类型却是 `MACRO_EXPANSION`。例如 DOT L100–101 的 `le16_add_cpu.read` 和 `le16_add_cpu.sum`，经 L308、310 分别连到 `le16_to_cpu` 和 `cpu_to_le16`。固定 `generic.h` L148 的函数体写有两个宏名，预处理替换这些名字，求 `*var` 和求和则给相应展开式提供实参值。按当前类型独取“谁展开宏”会返回已取值节点或加法结果。按数值流阅读时，转换及结果本身正确。下表的事实行号指对应边记录的首行。

| 边 ID 或同前缀的两个后缀 | DOT 行 | 事实行 | 固定源码 |
| --- | --- | --- | --- |
| `le16_add_cpu.decode / .encode` | 308 / 310 | 4696 / 4713 | generic.h L148 |
| `le32_add_cpu.decode / .encode` | 315 / 317 | 4754 / 4771 | generic.h L153 |
| `le64_add_cpu.decode / .encode` | 322 / 324 | 4812 / 4829 | generic.h L158 |
| `be16_add_cpu.decode / .encode` | 329 / 331 | 4870 / 4887 | generic.h L180 |
| `be32_add_cpu.decode / .encode` | 336 / 338 | 4928 / 4945 | generic.h L185 |
| `be64_add_cpu.decode / .encode` | 343 / 345 | 4986 / 5003 | generic.h L190 |
| `s3` | 350 | 5044 | UAPI swab L194 的 `__swab32(*p)` |
| `cpu_to_be32_array.macro` | 385 | 5331 | generic.h L198 |
| `be32_to_cpu_array.macro` | 393 | 5396 | generic.h L206 |

两条分支边另核实如下。相邻的 `s1/s2/s3/s6` 已带相应条件，`s4/s5` 在两份成品均给空 guard。图中 `__swab32p` 是可由不同分支实现的内联函数节点，单边消费需要知道所述结果来自哪一条源码路径。

| 边 | DOT / 事实起行 | 现存关系 | 源码适用条件及依据 |
| --- | --- | --- | --- |
| `s4` | 351 / 5053 | `__swab32 → __swab32p`，宏结果供 p 返回 | `!defined(__arch_swab32p)`。UAPI swab L191–195，L192 走架构返回，L194 是该宏结果。 |
| `s5` | 352 / 5061 | `__swab32p → inplace.s_assignment`，p 的返回值进入 s 的赋值右侧 | `!defined(__arch_swab32s)`。UAPI swab L259–263，L260 走架构函数，L262 才有这次赋值。 |

对给定通用分支，两个条件成立，二十场景无需重算。建议主线补正验收时，在两份表示中从真实宏使用处追踪词法路线，并另外提取实参数据关系。对两条结果或返回边，应可恢复各自的源码条件，按单边或定义明确的继承条件取用均可。核对时可直接按上表定位和查询，冻结作者六件作为原始对照。此项属于 173 新建议，未改写作者空 D00，主线具有实际立项及裁定权。

## 实际发表与 G04

我用本机留存的原始 API 响应重建 PR 与树的证据。下列时间均为 2026-12-01 上海时间，SHA-256 短12 指各目录的 `verified.json`。初次讨论在 `snapshots/round-173/initial-g00/`，17:46:21，`15d59dbbcd63`。初次对象另据 `snapshots/round-172/after-lead/objects/`，17:45:25。X14a 的个人 G00 账记 17:47:54–17:47:55，声明起始共享候选区为空。本人从旧 exec 树独核目标目录尚不存在，初次快照列四个检出均干净。写前 `round-173/before-exec/` 为 17:57:27，`e64caf3cf4e1`。唯一作者回执的创建与更新时间均为 17:57:41。发表后 `round-173/after-exec/objects/` 为 17:57:47，`c409b1e2d697`，`round-173/after-exec/` 为 17:57:55，`98d238b99a42`。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7307461242)

初次与写前的直接 lead、time、master 分别为 `e9f9ccd7c0fe`、`a039d9803ade`、`e8e60cd19540`，exec 为 `d4a41069d1f8`。发表后 exec 为 `1cd9d0d67812`，唯一父 `d4a41069d1f8`。我比过 API commit、compare、四棵递归树及旧 exec 树和本地 Git 对象。一个提交、同目录六个新增，旧 exec 2362 个非树条目的路径、模式、类型、对象号、大小全部保留，新 exec 为 2368。lead 1908 个非树条目，其中上次的 1905 个均保留，time 1107、直接 master 1171。作者本机 17:56:01 验证记录、共享目录 candidate-exec 的候选六件和发布交回清单均可追溯。六件逐一对候选字节、固定提交内容响应、活动分支内容响应、API Blob 的 base64 解码字节、本地检出和 Git Blob。共十八份文件响应均一致。旧 167–172 原件及 167 接续件在原树。合同与作者身份、唯一父、六件文件和发布时间均可复验。

初次与写前 open PR 分页均为 2/0，PR16 为 open、非 draft，PR17 为 open、draft。两条 PR 的缓存 base `de3bb1df906a` 与直接 master ref 分列核对。PR16 issue 评论 10/0、reviews 1/0、inline 0。PR17 issue 评论从 100/100/100/47/0 到 100/100/100/48/0，reviews 30/0、inline 0。两个 PR 正文及旧讨论项复对，PR17 唯一新增为回执 7307461242，已有 347 项的 ID、正文、创建及更新时间相同。PR17 评论四字段指纹 `ad4799a95be3d368 → 80376467c577edc6`。前后直接评论对象 19→20，唯一正标记 143→144，缺席的负标记 66→65。

原发令 PR17#7307155801 含 172 独审及 `D00_170_CLOSED`，另含 173 `TASK_RELEASE` 与 `EXECUTOR_ASSIGNED`。本机 `round-173/package.json` 的 `close_marker` 实为 `null`，本轮只预期 173 作者交付和独审两个负标记。回执后作者标记转为唯一正项，173 独审标记在该取样点仍缺席。作者冻结时的 MANIFEST、待证件留有发表后 `PENDING` 字段。实际 G04 来自后置原始材料。`round-173/author-handback.json` 的六项 Blob 与提交一致，`state.json` 记载 X14a 本人回读通过、`ready_for_mainline_review=true`、`stop_writing=true`。网络原采集归 X14，复核归本席。[本轮正式发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7307155801)

## 可消费范围与余项

可消费固定源的词法引用、条件类型、十二个加法对象结果及八个数组场景的全数组、事件次序与返回状态，以及六件发表身份。图可与上列具体例外一同引用。建议暂缓以该图作为完整的机器可读宏展开和跨分支返回依据，待 R173-01 经主线审定。

`U173-01` 保留活动预处理、头选路、实际 typedef／size_t 位宽及检查器诊断的取证缺口。`U173-02` 保留内建或架构实现、真实布局、物理访存次数、目标设备行为等缺口。完整本地 P9、项目程序或脚本、预处理、编译链接、Graphviz、QEMU、硬件及真实 I/O 均为 `NOT_RUN`。我仅在独立临时目录做静态文本、JSON／YAML／DOT 结构及整数演算核对，从本机读取冻结 Git 对象，并从 X14 留存的原始响应重建远端状态。本席唯一交付为这份独审原文。

工作令第30条以 173 的实际主线裁定及同轮 174 正式入口的成功回读计满本窗口 5/5。该项正式回读归 X14。174 作者开工仍须 Owner 恢复。本报告截至 173 作者发表后的 G04，仅为主线提供本轮裁定依据。
