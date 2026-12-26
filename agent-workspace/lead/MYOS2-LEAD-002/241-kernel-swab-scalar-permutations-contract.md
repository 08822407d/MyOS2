---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171
record_type: user_kernel_analysis_contract
evidence_class: 170主线裁定后的有界源码任务设计
produced_by: MYOS2-A-X14 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
exec_parent_short12: 2779a273de6a
inputs_read: [mykernel/include/uapi/linux/swab.h, mykernel/include/linux/kernel/swab.h, agent-workspace/conventions.md, agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md, agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md]
status: final
release_gate: UNIQUE_PR17_RELEASE_AND_READBACK
open_questions: []
D00: [R170-01]
---

# 241号合同 · 第171批 · 标量字节反序与组合

170 解释了在给定字节数组中组合窄字段的过程。171 转向标量的字节位置变换，研究 16／32／64 位整字反序、32 位两种局部交换、64 位经两个 32 位值合成。用数值和排列两种独立表示互核。本批只处理给定的纯值和条件源码。[170 主审与独审原文](reviews/CORE-KERNEL-BYTEORDER-24-48-170-review.md)

## 先补 R170-01

在 171 新六件中追加 `corrections_170`，qualified_id 为 `CORE-KERNEL-BYTEORDER-24-48-170::R170-01`。结案由独审后的主线判定。

- 取 `2779a273de6a` 的 170 六件，逐件标旧路径、短 Blob、冻结件实有字段和缺项。为原主文、evidence、DOT 补充可独立读取的元数据，为 MANIFEST 和 deferred 补 `evidence_class`。另列全部六件的名称、覆盖、消费入口及限制，供脱离原目录时定位。补充是带 `supersedes` 的附录。不得声称原件当时已有这些头或写回旧文件。
- G00 按不同来源登记。上一轮物证／元数据分别在 15:19:11／15:19:18。父任务首次 `before-exec` 的命令成功记录和作者 15:28 的结果均指向 15:22:21，作者脚本从该目录读取时间；15:41:04 的写前复核刷新了同名目录。第一次完整分页当时没有另存。按 170 主审的补证说明给出可证明的事项、不能从现存原页重证的事项及依据。不得把后来补取的页面标作早先时点。
- 使用 170 主审、固定旧 Blob 的普通定位和本机 `snapshots/round-170/mainline-notes/G00-provenance.json`、`author-notes/G00-input-reader.py` 及 `X14a-g00.json`。补正含可读文字及可解析索引，普通引文与正式技术窗分别计数。

## 固定整数模型与三专题

固定 `time@a039d9803ade`，主件 `mykernel/include/uapi/linux/swab.h`，Blob `cdb1158ef2ec`。合读 `mykernel/include/linux/kernel/swab.h` 开头的接口别名，Blob `68562875007f`。稳定纯整数，无副作用；字节 8 位，`__u16` 为 unsigned short，`__u32` 为 unsigned int，`__u64` 为 unsigned long long，int 为 32 位。位宽、表示范围与所选分支是 GIVEN，活动 typedef、编译器内建选择、实际架构函数均按证据限定。只列数值的字节位置，不赋予主机内存一个未给定的端序。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/swab.h)

1. 完整分析 `___constant_swab16/32/64`。对每个输入保存源字节到目标字节的映射、掩码、方向和位移，给出各不相交项与整字结果。说明 u16 掩码操作数的整数提升，u32/u64 在给定模型中的无符号运算。重复应用两次应恢复输入，需验证中间值和宽度。
2. 研究 `___constant_swahw32` 和 `___constant_swahb32`。对同一批 32 位输入，逐项区分交换两个半字、交换每个半字内的字节，再独立求两个组合顺序，与整字反序比较。用位置排列解释等式成立的输入范围，并给出一个本批固定值足以区分两种单独交换。
3. 读 `__fswab16/32/64` 和 `__fswahw32/__fswahb32` 全定义。对 64 位分开三个条件路径：架构定义存在时只记录委托，另两条选取无对应架构替代时的通用整字算法与 `__SWAB_64_THRU_32__` 半字合成。对后者列 h、l、二者反序、转回 u64 后的高位项及组合值；内层 `__fswab32` 选择通用实现。外层 `__swab64` 的 builtin、常量选择与普通函数路径以条件绑定记在图／facts，实际预处理和硬件结果待证。

| 行 | 宽度 | 给定纯值 |
| --- | --- | --- |
| A01–A03 | 16 | `00ff`、`8001`、`a55a` |
| B01–B03 | 32 | `01020304`、`80000001`、`00ff00ff` |
| C01–C03 | 64 | `0123456789abcdef`、`ff00000000000080`、`0011223333221100` |

共九个不同输入，B 行同时消费专题二，C 行同时消费专题三。B01 的整字反序为 `04030201`，交换半字为 `03040102`，每个半字内交换为 `02010403`。C01 分半路线的低 32 位反序置于输出高 32 位。正文、结构化值表和图应足以复核所有九行。图边区分宏值贡献、条件、函数调用与返回。本合同只选择有界纯标量值，无数组写入或架构实现执行。

## 证据与六件

正式窗在固定 `mykernel/include/uapi/linux/swab.h` 的对应定义体内。`___constant_swab16` L15–16，`___constant_swab32` L20–23，`___constant_swab64` L27–30、31–34，`___constant_swahw32` L38–39，`___constant_swahb32` L43–44，`__fswab16` L58，`__fswab32` L67，`__fswab64` L73–75、76–78、80，`__fswahw32` L89，`__fswahb32` L98。十三个强制短窗，额外正式窗按实际计入。逐个回读完整定义和每窗原字节，普通定位单列别名、限定选择及退回证据，保留 TAB/LF。条件宏文不作为实际编译结果。

唯一新目录 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/`。六件为 `MANIFEST.md`、`kernel-swab-scalar-permutations.md`、`facts-and-boundaries.yaml`、`kernel-swab-scalar-permutations-paths.dot`、`deferred-findings.yaml`、`evidence.md`。每件在开头保存工作令第144行和公约要求的完整 YAML 归属，DOT 的 YAML 放在首部合法注释。包括 `task_id`、`track_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`；固定分析输入用分支名及单列短12。MANIFEST 给本组六个文件各一行用途、覆盖与消费提示，记录本人读账、原公约启动句、G00 和实际 P1/P6。YAML 两件直接可解析；DOT 与事实的节点、边和类型一致。按 P1 扫描六件，从序列化成品回读每项证明和数值。

## 正式接收和停止边界

X14a／CODEX-EXEC-33 依本合同重新接收，Sol／Max。X14 独占原 lead／exec 的远端发表，X14b／CODEX-REVIEW-171 在发表后以 Astra／Max 独审。本人可复用同版规范的个人已读账，实际读本合同与 170 新主审。核四 ref、PR16/17 正文和全分页、唯一标记、空闲结果目录，初次采集固定于本轮 `initial-g00`，写前与后置各自留存。以原 exec 实际头 `2779a273de6a` 为预期唯一父，一提交六新增。原件冻结、既有对象及讨论逐项核验，异常依 63 先查效果再有限重试。

作者把六件与短指纹在本地可写目录冻结交回。唯一 PR17 作者标记为 `MYOS2-LEAD-002-CODEX-EXEC-33 / CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171 / FORMAL_DELIVERY`。发表快照将实际 G04、主线验收及退回项判闭列为待办。父任务进行固定提交、活动分支及 API Blob 等写后核验，作者本人回读并交回 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。执行与独审各给父任务一个真实短入口。阶段2固定，项目程序、脚本、编译链接、Graphviz、QEMU、硬件及真实 I/O 和完整本地 P9 均未获本批运行授权。五批窗口依工作令第30条继续。[工作令](00-work-order.md)
