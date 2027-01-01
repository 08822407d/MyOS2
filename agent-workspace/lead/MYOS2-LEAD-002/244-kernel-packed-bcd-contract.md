---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PACKED-BCD-174
record_type: user_kernel_analysis_contract
evidence_class: 173 主线验收及同轮后继设计
produced_by: MYOS2-A-X14 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time
source_pin_short12: a039d9803ade
exec_parent_short12: 1cd9d0d67812
inputs_read:
  - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  - agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
  - agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
  - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
  - mykernel/include/linux/kernel/byteorder/generic.h
  - mykernel/include/uapi/linux/swab.h
  - mykernel/include/linux/kernel/bcd.h
  - mykernel/lib/bcd.c
  - mykernel/include/linux/kernel/asm-generic/int-ll64.h
  - mykernel/include/uapi/asm-generic/int-ll64.h
status: final
execution_status: HOLD_UNTIL_OWNER_RESUMES
release_gate: UNIQUE_PR17_RELEASE_AND_READBACK_THEN_FIVE_BATCH_PAUSE
open_questions: []
D00: [R173-01]
---

# 244号合同 · 第174批 · 两位压缩十进制

**任务书已备妥。169–173 五批窗口在本合同回读后暂停。只有 Owner 恢复节奏后，174 才进入作者接收与执行。** 本文件同时保存 173 已发现的图问题和下一批正常数值专题，供恢复时从固定证据接续。[173 主审与独审原文](reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md)

## 恢复后先补 R173-01

针对 `CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01`，在 174 新件增加 `corrections_173`。固定旧执行提交 `1cd9d0d67812`。旧 facts 的 Blob 为 `67436182e088`，DOT 为 `eccc04d24dc0`。以 173 主审中的双文件行表回读旧节点、边及固定源码。旧件冻结。

1. 逐一登记十五条值关系：六个 `{le,be}{16,32,64}_add_cpu` 各自的 `.decode`、`.encode`，以及 `s3`、`cpu_to_be32_array.macro`、`be32_to_cpu_array.macro`。将读到的元素或求和结果进入转换表达式这一关系明确归为实参值流。注明原 ID、两端、原类型、守卫、替代类型和源码位置；给出词法宏名与其替换式的独立入口。用 `le16_add_cpu` 和一个数组例展示筛选结果，验证值流与词法宏关系都能单独取出。
2. 为 `s4`（`__swab32` 的结果供 `__swab32p` 返回）补 `!defined(__arch_swab32p)`，为 `s5`（`__swab32p` 返回值进入外层赋值）补 `!defined(__arch_swab32s)`。根据固定 UAPI swab 头 L190–196、L258–264，解释每个条件属于哪一层。在两种备选分支下逐边验证，允许把从上层到该点的路径条件单列。
3. 为每条修订给出 `supersedes`，结构化勘误、正文及图的可提取修订逐项相符。读者应能从 173 固定图加上补录重建有效图。逐项核验十七个旧 ID、两个文件里的旧值、更新值和其他边的保留。173 已通过的二十个数值场景、元素取值与赋值次数继续按原有界裁定消费。作者记录补正证据；正式判闭留给本批独审及主线。

## 三个技术专题

主读 `time@a039d9803ade` 的 `mykernel/include/linux/kernel/bcd.h`（Blob `bd6628b4b74c`）及 `mykernel/lib/bcd.c`（Blob `34d7c90a9361`）。104 已分析 RTC 字段解码。174 研究独立 BCD 库中的十进制编码、两个半字节的合法性及双向转换关系。给定 u8、unsigned char 均 8 位，int、unsigned int 均 32 位，实参为稳定、无副作用的普通值。所有编码输入均在十进制 0–99 内。

1. **编码的商余数及类型。** 从 `bin2bcd` 的两个候选分支分别回到 `const_bin2bcd` 和 `_bin2bcd`。逐个列十位商、个位余数、左移项、合成值、函数返回窄化及宏表达式最终类型。类型证明分别使用普通 int 和 unsigned int 的等值输入；说明 `__builtin_constant_p((u8)(x))` 的转换位置，并区分被选分支和条件表达式经通常算术转换后的类型。实际编译器选择仍为未证。
2. **BCD 字节的合法性。** 追踪 `bcd_is_valid`、`const_bcd_is_valid` 的两个数位条件与 `&&` 的短路。对八位值按低位数位与高位数位分组，计算有效编码数及两种拒绝路径的数量，以两个数位各自的取值数证明总数覆盖 256 个字节。对只作判定的样例列左式、右式是否求值与结果。此谓词回答数字编码是否合法，RTC 采样与日历范围沿用 104 的已有边界。
3. **解码、往返和次序。** 阅读 `bcd2bin`、`const_bcd2bin`、`_bcd2bin`。对合法字节和合法十进制数分别证明两个方向的往返，说明编码的两个半字节与十进制两数位如何对应。以整数等式和给定行互验。在个位 9 到下一组个位 0 的转换处列出编码数值间距，并验证合法编码的数值排序是否保留十进制顺序。说明宏、函数的返回类型和合法输入下的值域。

| 类别 | 给定值 | 记录方式 |
| --- | --- | --- |
| 十进制编码行 | 0、1、9、10、19、20、42、90、99 | 同一正常值分别按 int、unsigned int 推导编码，按 unsigned char 视图解码并往返 |
| 仅作判定的原始字节 | `00`、`59`、`99`、`0a`、`a0`、`fa` | 核高低数位及短路，保留谓词逻辑而不把无效数位送入后续转换 |

9→10 的编码数值为 `09`→`10`，42 的编码为 `42`（十六进制），解码回十进制 42。证据用正常纯整数和组合计数，所有样例均与真实设备无关。[固定 BCD 头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bcd.h)

## 证据、六件及后续接收

七个强制正式窗为 BCD 头 `bcd2bin` L8–9、`bin2bcd` L13–14、`const_bcd2bin` L19、`const_bin2bcd` L20、`const_bcd_is_valid` L21，以及 bcd.c 的 `_bcd2bin` L6、`_bin2bcd` L10。单行宏以完整宏定义包含其替换表。其余抽样、别名、类型、修订旧边与 RTC 历史依据单列普通定位。依合同读取完整定义，在序列化成品中对齐真实短 Blob、原始连续行、TAB、LF、明确的正式标签、P1/P6。使用实际函数、宏、表达式值和条件来标图中关系。

唯一新目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/`。六件为 `MANIFEST.md`、`kernel-packed-bcd.md`、`facts-and-boundaries.yaml`、`kernel-packed-bcd-paths.dot`、`deferred-findings.yaml`、`evidence.md`。工作令与公约规定的逐件 YAML 来源头完整可解析，包括 `task_id`、`track_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`；DOT 首部采用合法注释。MANIFEST 列全六件用途、覆盖、限制和本人读账、启动原句及 G00。每个来源表核到实际消费路径。独立验收须能从固定库函数、宏和旧图重建各项结论。

恢复后预定作者 X14a／CODEX-EXEC-33（Sol／Max），独审 X14b／CODEX-REVIEW-174（Astra／Max），父任务 X14 单写者。作者先读本合同、173 主审与同版规范，重新采集不可覆盖的首次 G00，核四 ref、两 PR 完整正文及全分页、单写者、空结果目录，预期唯一执行父为 `1cd9d0d67812`。以后分别保留写前和发表后原页。作者冻结六件并交回短 Blob 和自检；唯一未来作者标记为 `MYOS2-LEAD-002-CODEX-EXEC-33 / CORE-KERNEL-PACKED-BCD-174 / FORMAL_DELIVERY`。父任务核验原分支新提交、旧树与两 PR，作者本人回读后停止写入，再独审、裁定。阶段2及完整本地 P9 待证。当前暂停点只完成合同发布和回读。[工作令第30条](00-work-order.md)
