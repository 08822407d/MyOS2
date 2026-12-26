---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X14
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X14（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md
open_questions:
- MyOS2:183:U183-01，活动翻译单元、实际头、工具链、字符集与 ABI 待证。
- MyOS2:183:U183-02，真实取码、并发、注册、复制结果与用户侧字节待证。
- 二十条继承的技术待证保留原适用前提、影响和重开条件。
followup_id: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
role_instances:
  coordinator:
    task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
    canonical: MYOS2-A-X14
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2690d-4b78-7e51-9a1c-1844ed3d55d6
    canonical: MYOS2-LEAD-002-CODEX-EXEC-43
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2691e-6c7a-7d21-86ba-63306ad785cd
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-183
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2692e-420d-7000-9c65-0f0814ac9661
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-184
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-43
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-183
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-184
published_by: MYOS2-A-X14
reviewed_exec_short12: e6afac9fce0a
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 12/12/0
independent_recheck_P6: 12/12/0
independent_report_sha256_short12: 53dda0c32d53
designed_contract_sha256_short12: 5729088d8a78
D00:
- R183-01
closed_items: []
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第183批独立技术裁定与主线采纳

第 183 批八案共 48 次取码请求、47 个题给返回，18 个字节进入临时缓冲，K08 停在第五次取码。P6 为 12/12/0，两图各 33 个节点、45 条边，跨件字段差异为零。通用边与 K02 专例边使用 row 的含义分歧，R183-01 OPEN。技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。完整本地 P9 与项目运行均为 NOT_RUN。

X14 核对了第183批合同、执行提交 `e6afac9fce0a` 的六件冻结成果、作者本人 G04 停笔回执和 MYOS2-LEAD-002-CODEX-REVIEW-183 具名原件，采纳其技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 与正式裁定 `RETURN_DOCUMENTATION`。本批结束时文档未结项为R183-01，本批判闭项为无。完整本地 P9 和实际运行待证。

MYOS2-LEAD-002-CODEX-EXEC-43 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7647095295)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-183 提交。MYOS2-A-X14 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-184 提交[后继合同](../254-kernel-tty-positioned-output-contract.md)。

以下为独审原件，SHA-256 短12 为 `53dda0c32d53`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
record_type: independent_static_technical_review
evidence_class: 题给序列、固定源码、作者六件、已采纳的前审、远端只读回查与独立静态复算
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
phase: 2
status: final
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-183
reviewer_task_id: 01a2691e-6c7a-7d21-86ba-63306ad785cd
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
current_direct_master_short12: 265f8a5a04cd
lead_short12: 3f423bc3a9b7
reviewed_exec_short12: e6afac9fce0a
reviewed_author_task_id: 01a2690d-4b78-7e51-9a1c-1844ed3d55d6
reviewed_author_stop: true
contract_designer_task_id: 01a26901-ae3f-7f91-a3f6-5c93dd696879
read_channel: 固定原生 Git 对象、原回读字节、本人实核四个远端引用、完整 commit 对象及两 PR 各类全页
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
- agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md
- mykernel/arch/x86_64/myos/keyboard.c
- mykernel/arch/x86_64/include/obsolete/keyboard.h
- mykernel/arch/x86_64/include/obsolete/device.h
- mykernel/drivers/char/myos_tty.c
- mykernel/drivers/char/tty_io.c
- mykernel/include/linux/device/tty.h
- mykernel/include/linux/kernel/bits.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-syscall-stdio-08/user-syscall-stdio.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/completion-ownership.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/81-user-completion-ownership-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md
guidance_readback:
  project_documents: 16
  work_order_last_section: 31
  work_order_last_line: 610
  ma_shared_full_text: 1.1-r10.359 / 01–14、16 / L1–572
  mnemosyne: 项目局部接收与命名
  personal_ledger_entries: 28
independent_selfcheck_sha256_short12: 5c56116ffa13
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
reviewed_author_P6: 12/12/0
independent_recheck_P6: 12/12/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
D00:
- R183-01
closed_items: []
full_local_P9: NOT_RUN
actual_project_runtime: NOT_RUN
open_questions:
- MyOS2:183:U183-01，活动翻译单元、实际头、工具链、字符集与 ABI 待证。
- MyOS2:183:U183-02，真实取码、并发、注册、复制结果与用户侧字节待证。
- 二十条继承的技术待证保留原适用前提、影响和重开条件。
---

## 第 183 批具名独审

**有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`。正式裁定 `RETURN_DOCUMENTATION`，D00 一项 `R183-01`。** 八组输入共启动 29 次解析，完成 28 次。48 次取码请求获得 47 个题给字节，暂存 18 个非零字节。七例达到复制调用，K08 停在第五次取码请求。通用图边与 K02 专例图边用同一个 `row` 表示两个数，需要补正文档。十二个定义体引文复核为 12/12/0。完整本地 P9、Graphviz 和项目运行均为 `NOT_RUN`。 [固定题表](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L249) · [执行六件索引](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/MANIFEST.md#L919)

### R183-01　通用边的行起始偏移与专例边的行号，OPEN

`k.guard_zero.value_expr` 把 `(x & 0x7f)*2` 命名为 `row`。对 K02 第四次解析的 `x=02`，代入得到 4。`k02.next_column.value_expr` 在同一对图中写 `row=0x02; column=1; flat_index=5`。这里的行号为 2。两图均包含这对表达式，逐字段比较可以为零差异，同时这两个 `row` 仍不能按同一个量使用。源码将乘积用于 `keyrow` 的数组起始偏移。事实件该次调用的明细已经分别写出 `row_number_zero_based=2`、`row_start=4` 和 `flat_index=5`。若把通用边的 4 代作零基行号再乘 2，会查到下标 9。 [普通表起点与列选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L241) · [K02 明细](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L529) · [事实通用边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L2162) · [事实专例边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L2291) · [DOT 通用边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot#L153) · [DOT 专例边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot#L167)

**判闭条件。** 在后续授权的补正件中，使两种机器可读载体都能以稳定边 ID 回查三个量。零基行号取 `x & 0x7f`，行起始偏移取 `行号 × MAP_COLS`，平坦下标取 `行起始偏移 + column`。一并核 `k.column_value` 的 `h` 所指、K02 第四次的 2／4／5 和第六次的 2／4／4。对补正后的两个实际载体再分读相应字段，证据件定位旧值、改后值及固定源码。183 原提交及两图保留作原证。该项属于图字段的文档补正，八案技术结果均可继续按本审给出的量消费。 [表项与列](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L291) · [事实取列边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L2181) · [原证据的字段摘录](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md#L328)

### 从题表和源码重划八案

先从合同 L249–268 取各自独立的输入、配额和六状态全零起点。按 K L167–279 跟进每一次取码、分支和返回，按 T L66–84 从零计数过滤并截断。再从 H 的掩码、列数、特殊键及 K 的表初始化独立列出普通行、特殊组与非零候选。以这份重划的逐次记录核执行事实件 A 路的取码角色、状态、实际求值及写入位置，逐标量核 B 路和汇总，最后对照主件和证据件的八案表。每例的标量数依序为 104、196、195、153、76、51、130、74，共 979 项，数值差异 0。 [题表与模型前提](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L249) · [固定解析器](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L167) · [固定读回调](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L66) · [作者两路对照](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md#L281)

下表按十六进制列字节。斜线分隔各次解析，方括号内为配额已满后的给定后缀。取码栏为已获／已请求，解析栏为完成／启动。末栏是内部复制长度及在复制与释放正常返回前提下的回调返回值。

| 例与配额 | 各次解析所取字节 | 各次解析返回 | 取码 | 解析 | 暂存顺序（counter） | 复制／回调 |
| --- | --- | --- | --- | --- | --- | --- |
| K01 · 2 | 1e / 9e / 02 | 61 00 31 | 3/3 | 3/3 | 61 31（2） | 2/2 |
| K02 · 2 | 2a / 36 / aa / 02 / b6 / 02 [1e] | 00 00 00 21 00 31 | 6/6 | 6/6 | 21 31（2） | 2/2 |
| K03 · 2 | 1d / 38 / 1e / 9d / b8 / 1e | 00 00 61 00 00 61 | 6/6 | 6/6 | 61 61（2） | 2/2 |
| K04 · 5 | e0 1d / e0 38 / 1e / e0 9d / e0 b8 | 04 04 61 04 04 | 9/9 | 5/5 | 04 04 61 04 04（5） | 5/5 |
| K05 · 2 | e0 2a e0 37 / e0 b7 e0 aa [1e] | 02 02 | 8/8 | 2/2 | 02 02（2） | 2/2 |
| K06 · 1 | e1 1d 45 e1 9d c5 [1e] | 01 | 6/6 | 1/1 | 01（1） | 1/1 |
| K07 · 3 | 48 / e0 48 / 3a / 1e | 38 04 00 61 | 5/5 | 4/4 | 38 04 61（3） | 3/3 |
| K08 · 2 | 1e / e1 1d 45，位置 5 请求中 | 61，第二次无返回 | 4/5 | 1/2 | 61（1） | 均未到达 |

**普通行和左右 Shift。** H 给 128 行、每行两列、释放位 `0x80`。K 的普通行 `02/1d/1e/2a/36/38/3a/48` 依次见 L291、319、320、333、346、348、350、365。K01 的 `9e` 实际读到 `'a'`，默认释放分支才清零。K02 六次取列前左右 Shift 依序为 `00,10,11,01,01,00`，取列表后才处理当前修饰键。六次平坦下标为 84、109、85、5、109、4。第 2、3 次左位已真，`||` 短路，右位的状态可知。`aa` 清左后，`02` 从列 1 得 `'!'`。`b6` 清右后，第二个 `02` 从列 0 得 `'1'`。K03 依次置左 Ctrl、置左 Alt、普通 `1e`、清左 Ctrl、清左 Alt、普通 `1e`，两次均取列 0 的 `'a'`。K07 的普通 `48` 取列 0 字面 `'8'`，扩展 `e0 48` 走默认分支返回 4，普通 `3a` 的两列字面均为零。 [普通行和修饰键](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L236) · [表起点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L286) · [3a 与 48](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L350)

**扩展组和配额。** K04 的四个 E0 对分别置右 Ctrl、置右 Alt、清右 Ctrl、清右 Alt，四次 `make` 仍是局部初值 0，均返回 `OTHERKEY=4` 并写入。K05 两组中，收到第二字节 `2a/b7` 后一定请求本组第三字节。第三字节为 `e0` 才请求第四字节 `37/aa`。两次后缀取值均不再写 `x`，匹配后 `key=PRINTSCREEN=2`、`make=1/0`，持久六态均为零。`key==0` 守卫为假，释放也写 `tmpbuf[1]=02`。K06 先置 `key=PAUSEBREAK=1`，五次后续比较均为相等，源码的 `!=` 均为假，循环至 `i=6`。其 `make` 仍为 0，返回的首个非零值即满额。 [扩展码控制流](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L176) · [特殊值定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/obsolete/keyboard.h#L23) · [Pause 固定表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L284)

**K08 第五次请求。** 第一次解析写入 `tmpbuf[0]=61`。第二次在位置 2 获得 `e1`，位置 3、4 各匹配 `pausebreak_scode[1]` 和 `[2]`。当 `i=3` 时要取总位置 5，表中字面期望 `e1`，给定序列到此缺值。局部 `x=e1, key=1, make=0`，六个持久状态为零。比较没有结果，操作数相对求值次序未指定，不能由期待字面断言此时已求出右操作数。本次解析返回、T 的非零测试、配额后的复制与回调返回都未到达。K 的取码函数有等待、计数检查、取值与尾位置更新，实际可用性和耗时须另取证。 [取码函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L146) · [Pause 尾比较](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L178) · [回调取值点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L71)

**注册和复制。** 固定 D L23 给出解析器的 `char` 原型，P L528 给出读回调的 `ssize_t` 原型，B L13 有八位字节定义。按题设采用 ASCII、足容整数、单一稳定读取者及有效缓冲对象。F 的 `tty_fops.read` 和 `console_fops.read` 均指向 T。初始化分别传各自 cdev，次设备号 0、1，`cdev_add` 返回 0 后才调用创建函数。T 仅在非零时以旧 counter 写入并递增，退出后以 counter 为长度调用复制，返回值存 `cplen`，释放后返回 counter。实际注册、复制返回和用户内存内容待证。 [两张操作表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L92) · [注册条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L156) · [复制与返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L74)

### 冻结双图与证据窗

对事实 YAML 和 DOT 分别解析提交中的原字节。事实图节点 L1841–1939、边 L1941–2367，DOT 节点 L95–127、边 L129–173。每图 33 个节点、45 条边。按 ID 对齐，独查每节点的 id、label、kind 和每边的 id、source、target、kind、condition、value_expr、evidence_keys。证据键按原顺序比。99 个节点字段、315 个边字段跨件差异均为 0，重复 ID、缺项、多项、悬空端点与未解证据键各为 0。21 条 control、10 条 data、4 条 read、2 条 state、8 条 model 均相符。K08 的资料耗尽节点只有一条 model 入边，出边数为 0。逐字段相同与 R183-01 的字段含义均以原件复核。 [冻结事实图](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L1841) · [冻结 DOT](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot#L95) · [原件逐边摘录](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md#L323)

| 题给投影 | 实际边 ID 与图段 | 复核所得 |
| --- | --- | --- |
| K02 | `k02.release_projection`、`k02.next_column`、`k02.first_write`。YAML L2280–2312，DOT L166–168 | `aa` 清左留右，位置 4 的 `02` 从列 1 取下标 5，写 `tmpbuf[0]=21`。中边有序键 I183、E06、E07、OM。 |
| K05 | `k05.suffix_projection`、`k05.release_to_tty`、`k05.second_write`。YAML L2313–2344，DOT L169–171 | 位置 5–8 的释放组匹配，`key=2, make=0`，持久状态不变。非零过滤后在下标 1 写 2，位置 9 未用。后两边的键分别为 I183、E04、OH、OK 和 I183、E10、E11、OK。 |
| K08 | `k08.request_projection`、`k08.input_exhausted`。YAML L2345–2367，DOT L172–173 | `i=3` 请求第五字节，缺返回使第二次解析与复制停在上述边界。末边有序键 I183、E02、OPA、E10、E12。 |

十二个正式引文全部在证据件中。本人把每段代码块与固定 Blob 对应行的原字节逐一相等比较，核定义范围、TAB、末 LF、字节数、散列和直接支持的动作。K 的定义 L167–279，T 的定义 L66–84。 [合同规定的十二窗](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L270) · [执行原始引文](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md#L114)

| 窗 | 源及物理行 | 字节／TAB／LF | SHA-256 短 12 | 直接支持 |
| --- | --- | --- | --- | --- |
| E01 | K L174–176 | 57/4/3 | `b0bbbea660dc` | 首次取值与 E1 入口 |
| E02 | K L178–181 | 95/10/4 | `d1dad4f542ae` | 标记初值，固定尾序列的逐次读取和比较 |
| E03 | K L194–198 | 91/27/5 | `54bc0449b757` | Print Screen 按下的内层匹配与赋值 |
| E04 | K L202–206 | 119/26/5 | `b05c0e17dffe` | Print Screen 释放的两个匹配与赋值 |
| E05 | K L210–213 | 81/15/4 | `51ce1ecfa52c` | 右 Ctrl 按下后写状态和返回标记候选 |
| E06 | K L241–243 | 89/4/3 | `63e149cd9e2b` | 按下或释放条件与双列表行起点 |
| E07 | K L245–248 | 65/7/4 | `8581b78881e7` | 左右 Shift 的或条件与所读列 |
| E08 | K L250–254 | 81/16/5 | `43496781f6b1` | 左 Shift 状态更新及本次键值 |
| E09 | K L272–275 | 51/16/4 | `41465a995c4d` | 常规释放时清空候选 |
| E10 | T L71–74 | 79/6/4 | `24870dc79d09` | 按 count 调解析与判断非零 |
| E11 | T L74–78 | 64/12/5 | `9edc4c0f31a9` | 非零时按原计数下标保存并递增 |
| E12 | T L80–83 | 80/4/4 | `e77b2fa36a2b` | 保存复制返回值，释放，再返回计数 |

### 六件、历史与实时身份

发表执行提交 `e6afac9fce0a` 的唯一父为 `792c5000c8c5`。父树 2,422 个非树项逐路径、模式、类型与对象均保留，新树 2,428 项。新六件共 225,635 字节。本人核作者冻结、上交父线的冻结字节，以及发表后固定提交、活动／固定 Contents 与 Git Blob 的原始回读。每件的来源头按本件实际路径解回，另核短提交、对象或本机摘要、物理行、用途，历史引用再核原 followup_id 的实际物理行。公开 P1 六件均为 0，正式 P6 分布为 0/0/0/0/0/12。 [执行提交](https://github.com/08822407d/MyOS2/commit/e6afac9fce0a) · [作者正式回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7647095295)

| 六件 | 短 Blob | 字节／物理行 | 独立来源路径／定位条目 |
| --- | --- | ---: | ---: |
| `MANIFEST.md` | `3d2e3fd21aec` | 47,564/999 | 79/86 |
| `kernel-keyboard-scancode-consumption.md` | `4d53fa201e7e` | 19,581/206 | 15/16 |
| `facts-and-boundaries.yaml` | `5a1a5e51327b` | 85,663/2,379 | 9/9 |
| `kernel-keyboard-scancode-consumption-paths.dot` | `f034459e30d8` | 14,571/174 | 9/9 |
| `deferred-findings.yaml` | `e9a32ec83af6` | 35,447/783 | 20/20 |
| `evidence.md` | `a73fcbd2e5a8` | 22,809/338 | 11/11 |

主件的维护者示例可由表项和过滤位置直接核回。改普通 `02` 的第二列影响 K02 第四次，改普通 `48` 影响 K07 首个候选。改变特殊值的零／非零还会改变第二道守卫及停止位置。复查 07、08、53 原主件头 L4 及正文 L299–317、453–458、34–35，53 证据 L649–655，81 号合同 L7、92–96，95 的 133 号合同 L6、46–49。前序范围涵盖 TTY 调用、等待、完成量或控制台输出。按设计固定 lead 目录 786 个文件、执行工单目录 1,252 个文件重查，四词 `keycode_map_normal`、`pausebreak_scode`、`FLAG_BREAK`、`PRINTSCREEN` 均为零文件命中。`kbd_parse_scancode` 两处依次 0、5 件。183 新增逐字节消费、状态与列、特殊标记及配额对照。 [主件改表举例](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md#L191) · [旧件原标识与实用行](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md#L195) · [固定检索范围](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L247)

**前序正式裁定。** 182 冻结待证件中 R181-01、R181-02 分别在 L268–283、284–298 为审前 OPEN。已发表 182 主审的原任务标识在 L28，署名和 X14 采纳在 L55–68。具名审查原件在 L86 起与本机署名原字节相等。原审在发表版 L204–217、219–229 分别判闭 C04 提前返回后的求值分界，以及 07/95/115 的原标识和实际消费点定位。183 继承两项已判闭，本审新判闭项为零。更早的 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 回到各自 174、175、176、177、180 的采纳原件。逐一核 ID、裁定者、状态、适用范围和重开条件。 [182 冻结待证件](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L268) · [182 主审原裁定一](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md#L204) · [182 主审原裁定二](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md#L219)

D182 的 18 条继承技术待证与 2 条 182 新项已按 ID、种类、状态、前提、已知、未知、影响、静态／运行限制及重开证据逐条核同。183 增加 `MyOS2:183:U183-01`（活动翻译、头、字符集与 ABI）和 `MyOS2:183:U183-02`（真实设备取码、并发、注册和复制）。共 22 条 `needs_evidence`。183 作者冻结的 D00 为空，本审新增文档项 R183-01。 [183 待证件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml#L735)

**双分支金丝雀。** 选项文件 `mykernel/scripts/options_flags.cmake` 中 time L41 取 `-mcmodel=kernel -fno-pie -fno-pic`、历史 master L40 取 `-mcmodel=large -fPIE`，Blob 为 `6019436417ad/69f129d529fe`，整行摘要 `cbbe2a0a6613/c507a180ec1d`。`mykernel/debug/panic.c` L79 分别调用 `smp_processor_id()` 与 `raw_smp_processor_id()`，Blob 为 `2e9d5b195559/a66882bf491d`，整行摘要 `fbc05cdd7f27/274d8814828a`。固定 time 与历史 master 两处均为本侧 1 次、对侧 0 次。实时 master 与 time 在这两处都同 Blob、同原行，分别为 1/1。P9 第 7 项现行的文本排他条件失效。 [历史与实时见证合同](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L318)

在上海时间 15:22:45 实取四个完整远端引用并与完整 commit 对象核同。`refs/heads/agent/MYOS2-LEAD-002` 为 `3f423bc3a9b7`，`refs/heads/claude/dazzling-cori-q0dnyt` 为 `e6afac9fce0a`，`refs/heads/time` 为 `a039d9803ade`，`refs/heads/master` 为 `265f8a5a04cd`。当前 master 双亲依序为 `e8e60cd19540`、`a039d9803ade`，树 `6573fbc8756d` 中 `agent-workspace/` 的 149 项对应第一父，其余 1,107 项对应第二父。该实时身份采用完整 ref 名及提交对象。 [当前 master](https://github.com/08822407d/MyOS2/commit/265f8a5a04cd)

15:22:52 两 PR 独立只读复查。#16 Open/Ready，#17 Open/Draft，head 分别与 lead/exec 对齐。base 都为 master，PR 元数据所带 base 缓存 `de3bb1df906a`，正文各为 65,532／65,507 个 UTF-16 单元。顶评、提交评审、行评分别读至首个空页，#16 共 20/1/0，#17 共 368/30/0（顶评分页 100、100、100、68、0）。执行作者正式回执只在 #17 顶评命中一次，本审标记零。作者 15:00:38 首次 G00 时新目录为空、发表锁可用，#17 顶评当时 367。发表回读 15:17:15，作者本人 15:18:32 G04 停笔。 [PR16](https://github.com/08822407d/MyOS2/pull/16) · [PR17 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7647095295)

### 署名与阶段

本人按 §31 阅读 16 项项目规则，工作令至 L610。MA 1.1-r10.359 共用十五条全文至 L572，配套发布、接收、路由以及 Mne 的局部接收、命名范围共列 28 项，逐项留原件及实读范围摘要。阶段 2 只消费固定源码和外部文本回读，预处理、项目脚本、编译、链接、设备输入采集、VM、裸机与完整本地 P9 均为 `NOT_RUN`。183 为本窗最后一个执行批，5/5 结算另依实际发表回读，184 沿 `HOLD_UNTIL_OWNER_RESUMES` 停在派作者及首次 G00 之前。 [五批停点](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L333)

独审 `MYOS2-LEAD-002-CODEX-REVIEW-183`，真实派单 UUID `01a2691e-6c7a-7d21-86ba-63306ad785cd`。界面配置 `gpt-6.2-astra / max`，后端独立认证 `UNATTESTED`。253 设计者 UUID `01a26901-ae3f-7f91-a3f6-5c93dd696879`，六件作者 `MYOS2-LEAD-002-CODEX-EXEC-43` 的 UUID 为 `01a2690d-4b78-7e51-9a1c-1844ed3d55d6`、界面配置 `gpt-6.2-sol / max`。三者为不同实例，本人承担本件独审。2026-12-12，上海。
