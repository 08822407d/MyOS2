---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173
record_type: user_kernel_analysis_contract
evidence_class: 172 主线裁定、固定源码与正常类型对象模型
produced_by: MYOS2-A-X14 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time
source_pin_short12: a039d9803ade
exec_parent_short12: d4a41069d1f8
inputs_read:
  - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  - agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md
  - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-TYPED-OBJECTS-172-review.md
  - mykernel/arch/x86_64/include/asm/byteorder.h
  - mykernel/include/linux/kernel/byteorder/generic.h
  - mykernel/include/linux/kernel/byteorder/little_endian.h
  - mykernel/include/linux/kernel/byteorder/big_endian.h
  - mykernel/include/uapi/linux/byteorder/little_endian.h
  - mykernel/include/uapi/linux/byteorder/big_endian.h
  - mykernel/include/uapi/linux/types.h
  - mykernel/include/linux/compiler/compiler_types.h
  - mykernel/include/linux/kernel/swab.h
  - mykernel/include/uapi/linux/swab.h
status: final
release_gate: UNIQUE_PR17_RELEASE_AND_READBACK
open_questions: []
D00: []
---

# 243号合同 · 第173批 · 编码整数加法和数组转换

172 完成了类型对象的取值、赋回与遍历，R170-01 已关闭。173 研究这些操作在 `byteorder/generic.h` 中怎样组成调用者可见的算术和数组结果。本批是 169–173 五批窗口的第五批。[172 主审](reviews/CORE-KERNEL-SWAB-TYPED-OBJECTS-172-review.md)

## 固定输入与采用的两组条件

固定 `time@a039d9803ade`。主件 `mykernel/include/linux/kernel/byteorder/generic.h` 的 Blob 为 `1053028a0d63`。给定两组互相独立的数值模型，L 取 UAPI `little_endian.h`（`22ef935d42e7`）中的宏，B 取对应 `big_endian.h`（`c575127647d1`）。类型标注按源码保存。在两组模型中，元素都正常分配、自然对齐、初始化并具有正确的无符号类型。字节 8 位，u16、u32、u64 分别对应 unsigned short、unsigned int、unsigned long long，int 和 unsigned int 32 位，size_t 能表示表内全部下标。给定无注解数值副作用的常规编译语义。交换值走与 171／172 相同的有界通用反序分支。

沿定义将公开名字接到所选宏，并核固定 x86_64 的 asm 头第 5 行实际包含哪一个版本。B 是另一个头文件的条件算例，活动构建选路和硬件端序须另有证据。各表的初值及返回均用定宽的数值表示，真实内存布局不在此模型内。[通用接口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/byteorder/generic.h)

## 三个专题和十组输入

1. **六种编码整数就地加法。** 对表中六行分别在 L、B 下追踪同宽的 `leN_add_cpu` 或 `beN_add_cpu`。表给逻辑初值和 CPU 普通加数。先求 `*var` 的编码数值，再列解码值、加法表达式类型和结果、按位宽归约后的逻辑值、重编码及一次赋回后的对象。数学和用任意精度记录，C 表达式用其实际类型记录，区分 16 位提升后在何处收窄，以及 32／64 位无符号加法何时取模。每行最终独立解码以验证可见值。对两条编码路线的中间表达式和函数／宏归属给出固定依据。

   | 行 | 接口 | 逻辑初值 | 加数（十六进制） |
   | --- | --- | --- | --- |
   | L16 | le16_add_cpu | fffe | 3 |
   | L32 | le32_add_cpu | 010203f0 | 23 |
   | L64 | le64_add_cpu | fffffffffffffffe | 5 |
   | B16 | be16_add_cpu | 00ff | 31 |
   | B32 | be32_add_cpu | ffffffff | 2 |
   | B64 | be64_add_cpu | 0123456789abcdf0 | 21 |

2. **LE32 原位往返。** I0、I2 各从新的 `u32[4]` 开始，初始 CPU 值依次为 `11223344, 01020304, 80000001, aabbccdd`，起点都是元素 1，words 分别为 0、2。每行每模型先 `cpu_to_le32_array`，再用原始起点和相同初始 words 调 `le32_to_cpu_array`。实际逐次核 `__cpu_to_le32s`、`__le32_to_cpus`。记录宏语句是否求指针、是否取或写所指元素、循环体次数、条件的旧值和自减结果、局部 buf 终点及两遍后的全数组。L、B 在中间元素赋值次数有区别，区分数组值相同和确实执行过赋值。物理访存无实测值。
3. **BE32 分离数组复制。** C0、C3 在 L、B 分别从三个独立、有效且互不重叠的四元素对象开始。CPU 源 `01234567, 80000001, 00ff1122, 55555555`，BE 目的四个元素的初始编码数值均为 `a5a5a5a5`，回读用的 CPU 目的四个元素均为 `cccccccc`。从各自下标 0 开始，len 分别为 0、3。先 `cpu_to_be32_array`，再以其目的为源做 `be32_to_cpu_array`。按方向给每个 i、源值、转换后数值及真正赋值的目的元素，给出两次返回后的三个全数组。说明 len＝0 时的控制流和最后一个有效赋值位置。与专题二比较指针参数、局部索引、元素赋值和调用者可见状态。

六行标量、两行原位、两行分离复制，共十组不同输入模板，每组在两个明确条件下演算，共二十个场景。L16 的数学和为 `10001`，最终解码为 `0001`；C3 在 L 中的首个 BE 目的数值为 `67452301`。可用独立的数值字节排列交叉核对，完整结果和消费边界写入技术件。

## 证据与六件交付

十个强制正式窗均在 `generic.h` 的相应函数定义体内。六个加法为 L148、153、158、180、185、190。两种 LE32 数组为 L164–166、172–174。两种 BE32 数组为 L197–198、205–206。逐一定界完整函数，按 P2 保存原始、连续、1–5 物理行的正式窗。其余普通定位应覆盖两组实际采用的宏、别名、类型、条件来源及端序头入口。实际新增正式窗据实计算 P6。把源代码调用、宏替换、条件选路、值返回与元素赋值在图和事实中分清。所有数据先序列化再从成品校核，MANIFEST 列各件说明、来源与逐项取件路径。

唯一目录 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/`。本批六件为 `MANIFEST.md`、`kernel-endian-arith-arrays.md`、`facts-and-boundaries.yaml`、`kernel-endian-arith-arrays-paths.dot`、`deferred-findings.yaml`、`evidence.md`。每件按工作令和公约自带 YAML 归属，含 `task_id`、`track_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`。对照每件真实消费的路径检查 inputs_read。Markdown 用首部 YAML，YAML 件用根映射，DOT 用合法首部注释。保留本人读账、启动原句、G00 与 P1/P6；D00 初始为空。

## 本轮发令与暂停点

X14a／CODEX-EXEC-33 以 Sol／Max 在正式发令回读后接收，阅读本合同与 172 新主审，本人同版已读可复用。固定首次 G00、写前及后置三套证据，核四条 ref、两 PR 正文和全分页、唯一标记与空写区。执行预期唯一父为 `d4a41069d1f8`。作者把六件、短 Blob 和自检查验交给 X14，父任务独占原分支与 PR 的远端发表。唯一作者标记为 `MYOS2-LEAD-002-CODEX-EXEC-33 / CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173 / FORMAL_DELIVERY`。发表时刻的 G04 待后验，X14 核验固定提交、活动分支、API Blob、旧树及讨论，原作者本人回读并 STOP_WRITING。X14b／CODEX-REVIEW-173 以 Astra／Max 独立审阅，主线在真实裁定后发表 174 合同并回读。

完成上述 174 发令回读即为 5/5，停止派工。174 作者开工须等 Owner 恢复。阶段2原运行权限与完整 P9 的待证状态适用。[工作令第30条](00-work-order.md)
