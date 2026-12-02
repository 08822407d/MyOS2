---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SWAB-TYPED-OBJECTS-172
record_type: user_kernel_analysis_contract
evidence_class: 固定源码、171 主线裁定和 Owner 分工所支持的任务设计
produced_by: MYOS2-A-X14 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time
source_pin_short12: a039d9803ade
exec_parent_short12: 49d0d76e3c26
inputs_read:
  - mykernel/include/uapi/linux/swab.h
  - mykernel/include/linux/kernel/swab.h
  - agent-workspace/conventions.md
  - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  - agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml
status: final
release_gate: UNIQUE_PR17_RELEASE_AND_READBACK
open_questions: []
D00: [R170-01]
---

# 242号合同 · 第172批 · 从标量交换到类型对象和数组

171 已给出五种标量排列的值。172 追踪这些值在类型化接口中如何返回给调用者、如何赋回对象、数组循环如何在有效元素间推进。输出是给定对象上的 C 源码模型，供读者区分只读接口、原位赋值和调用者可见的数组结果。[171 主审与独审原文](reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md)

## R170-01 的最后两个来源清单

在本次新增件中为 `CORE-KERNEL-BYTEORDER-24-48-170::R170-01` 追加两份可独立提取的补录。170 两个原件在 `2779a273de6a`，171 的补录在 `49d0d76e3c26`。逐件列原文件与旧补录的路径、短 Blob、字段和证据。保留 171 已列的有效路径，增列下述已证来源，给出完整清单。两件的 `appended_metadata_fields.inputs_read` 与 `portable_metadata.inputs_read` 应分别一致。同步事实、主文及延期中实际提供的副本或引用，给出集合差、去重数和消费入口。

- 170 主文第 9 行的 169 主审在 `lead@364941dd8452`。第 65 行指向 O15–O18，分别是 `mykernel/include/linux/kernel/types.h`、`mykernel/include/uapi/linux/types.h`、`mykernel/include/linux/kernel/asm-generic/int-ll64.h`、`mykernel/include/uapi/asm-generic/int-ll64.h`。从 171 的 11 项起，核五项新增和最终 16 项。
- 170 证据 O19 的原句出自直接 `master@e8e60cd19540` 的 `agent-workspace/conventions.md`。从 171 的 17 项起，核完整 18 项，并用 170 证据的 13 个正式窗与 53 个普通定位反查覆盖。

主线已接收其他六件元数据补项、消费目录和 G00 时间线，原件继续冻结。这次只处理上述剩余条件。作者提交证据，判闭留给独审后的主线。

## 给定对象与技术范围

固定 `time@a039d9803ade`。主要定义在 `mykernel/include/uapi/linux/swab.h`（Blob `cdb1158ef2ec`）与 `mykernel/include/linux/kernel/swab.h`（Blob `68562875007f`）。给定字节 8 位、unsigned int 32 位，16／32／64 位对象具有相符的无符号类型。各行重新建立自然对齐、已初始化、类型正确的独立数组，元素为稳定的普通值。指针都从该数组的指定元素形成。每行仅有表内操作。数值模型选择无相应架构覆盖、无整字 builtin、标量宏普通函数分支、64 位通用整字路线。其他源码分支标为条件委托。项目真实 typedef、预处理选路及目标机器行为分别登记其证据边界。

1. **类型化读取。** 阅读 `__swab16p`、`__swab32p`、`__swab64p`、`__swahw32p`、`__swahb32p` 五个定义，以及对外别名和所选标量调用链。P 行的 getter 返回什么、从哪个元素取数、返回后数组是什么。对每个值给出位置排列。架构委托或宏展开分别按真实语法登记。物理加载次数无运行证据。
2. **原位交换。** 对同一 P 行，在 getter 之后连续执行两次相应的 s 接口。给出实参元素、内部 p 接口的返回、每次赋值前后和两次完成后的全数组。区分公开宏别名、源码函数调用、值返回和真正的写入语句。解释同一输入在 HW、HB 两种交换下的第一次赋值差异和第二次的结果。
3. **按元素遍历。** 对 A 行单独执行一次对应宽度的 `swabN_array`。列每次条件取到的旧 `words`、后缀自减后值、是否进入循环、当次元素及其旧新值、`buf++` 后的元素下标。以 32 位 unsigned int 解释最后一次假条件的局部计数值。区分局部参数的终态、调用者可见的数组与实际经过赋值的元素。A3 的最终指针位置只作下标记录。逐行给全数组，单列两端经过或保留的元素。

| 行 | 操作、位宽 | 初始数组（十六进制元素） | 起始下标 | 词数 |
| --- | --- | --- | ---: | ---: |
| P16 | 整字，16 | 1111, 1280, cdef | 1 | — |
| P32 | 整字，32 | 11111111, 1234a0b1, cdefcdef | 1 | — |
| P64 | 整字，64 | 1111111111111111, 0180abcd3456ef09, cdefcdefcdefcdef | 1 | — |
| PHW | 交换半字，32 | 11111111, 1234a0b1, cdefcdef | 1 | — |
| PHB | 半字内字节交换，32 | 11111111, 1234a0b1, cdefcdef | 1 | — |
| A0 | 数组，16 | 0f0f, 8001, 1234, fefe | 1 | 0 |
| A1 | 数组，16 | 0f0f, 8001, 1234, fefe | 2 | 1 |
| A2 | 数组，32 | 01020304, 80000001, aabbccdd, 55667788 | 1 | 2 |
| A3 | 数组，64 | 1111111111111111, 0123456789abcdef, ff00000000000080, 1000200030004000 | 1 | 3 |

P32、PHW、PHB 的首轮可分别用 `b1a03412`、`a0b11234`、`3412b1a0` 复核。A0 的所有元素保留。报告还应让读者独立重建九行的完整结果和中间状态。元素计数属于所给源码分支。

## 原始证据、交付与接收

十三个强制正式窗分别位于各自的完整函数体内。UAPI 头的五个 p 依次为 L181、194、207、222、237，五个 s 为 L250、262、275、290、305。kernel 头的三个数组函数为 L26–28、34–36、42–44。别名、条件守卫、被调函数、补录依据及规范等可用普通定位；另设正式窗时按实数计。读完整定义，再逐个校对协议规定的正式标签、原始字节、TAB、终末 LF、包含范围。作者 P1/P6 以序列化后的全部六件为准。

唯一新目录 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172/`。六件为 `MANIFEST.md`、`kernel-swab-typed-objects.md`、`facts-and-boundaries.yaml`、`kernel-swab-typed-objects-paths.dot`、`deferred-findings.yaml`、`evidence.md`。逐件自带公约和工作令要求的来源与归属，字段包括 `task_id`、`track_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`。inputs_read 核到该件实际消费的仓库路径。Markdown 首部 YAML，两份 YAML 根映射，DOT 首部合法注释容纳 YAML。MANIFEST 记录六件各自用途和消费限制、读账、启动原句、实际 G00、P1/P6。事实与图对齐路径和语义，技术、退回与延期的 ID 可直接定位。

X14a／CODEX-EXEC-33（Sol／Max）在正式发令回读后本人接收，阅读 242 和 171 新主审，可据本人记录复用同版规范。单独封存本批首次 G00，写前再取四 ref、两 PR 正文和全分页，核标记与空目录。预期唯一执行父为 `49d0d76e3c26`。作者在本机交回六件、短 Blob 和可回读自检，父任务 X14 独占原分支远端发表。唯一 PR17 作者标记为 `MYOS2-LEAD-002-CODEX-EXEC-33 / CORE-KERNEL-SWAB-TYPED-OBJECTS-172 / FORMAL_DELIVERY`。发表时如实记后置 G04 待办，父任务随后核固定提交、活动分支、API Blob、旧对象和全分页，作者本人回读并 STOP_WRITING。X14b／CODEX-REVIEW-172（Astra／Max）独立检查，X14 作正式裁定及同轮后继安排。阶段2和原运行边界照工作令执行，完整本地 P9 留待有相应授权的阶段。五批窗口及 174 开工前的暂停点见工作令第 30 条。[工作令](00-work-order.md)
