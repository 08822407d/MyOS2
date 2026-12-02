---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-INTEGER-ROUNDING-177
record_type: kernel_integer_rounding_explanation
evidence_class: 固定宏定义、有类型的源表达式与限定整数推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
direct_master_short12: e8e60cd19540
lead_release_short12: 1e1ef89a2ac8
exec_parent_short12: bebc77514916
phase: 2
authored_by: MYOS2-LEAD-002-CODEX-EXEC-37
author_instance_id: 01a23612-48c1-77f3-b65f-7003f448af23
author_agent_path: /root/author_177
client_selected_effort: max
publisher_designated: MYOS2-A-X14
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/asm-generic/div64.h
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
input_identities:
- key: contract177
  path: agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: b8299bdda6bf
  read_lines:
  - - 1
    - 282
- key: math_h
  path: mykernel/include/linux/kernel/math.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: a83a89133d87
  read_lines:
  - - 5
    - 6
  - - 16
    - 34
  - - 48
    - 97
- key: div64_h
  path: mykernel/include/linux/kernel/asm-generic/div64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 0bfc03b66e5f
  read_lines:
  - - 26
    - 27
  - - 30
    - 50
- key: math64_h
  path: mykernel/include/linux/kernel/math64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 597ff38492e5
  read_lines:
  - - 5
    - 7
- key: types_h
  path: mykernel/include/linux/kernel/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: ef531baa8317
  read_lines:
  - - 122
    - 125
- key: int_ll64_h
  path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 101d49bbd30f
  read_lines:
  - - 11
    - 11
  - - 18
    - 21
- key: uapi_int_ll64_h
  path: mykernel/include/uapi/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 14802a5ae5f4
  read_lines:
  - - 26
    - 35
status: final
open_questions:
- 活动头、实际预处理选路、编译器诊断、ABI 和生成产物待证。
- 范围为合同十个普通输入。题外实参和真实运行效果待证。
---

# 内核整数倍数与最接近商

同为取整，两个倍数宏交回和原输入同单位的倍数，两个最近商宏交回整商。前者调整原值到步长的整数边界。后者根据半个除数调整分子，再取一次整商。三条路径的输出含义可从 [事实件](facts-and-boundaries.yaml) 的十行主表回到 [证据件](evidence.md) 的六个定义内引文窗。

本批按固定 `time@a039d9803ade` 文本和合同给定的十个输入推导。实参稳定且无副作用。`int` 与 `unsigned int` 各为 32 位，`unsigned long long` 为无符号 64 位，类型转换、GNU `typeof` 与语句表达式按题设解释。全部算术中间量可表示，带符号整除向零截断。分子、除数、偏置和余数按同一输入单位理解，商为无量纲整数。活动头、编译器诊断、生成指令和题外类型见 [待证件](deferred-findings.yaml)。

## A · 取得任意正步长的相邻倍数

`roundup` 先把步长保存为 `typeof(y) __y`，做 `x + (__y - 1)`，结果先除步长再乘回步长。`rounddown` 则保存 `typeof(x) __x`，取 `__x % y` 后从 `__x` 扣除。这两个宏各自以最后的算术表达式当作结果。定位为 `MyOS2:177:E01`、`MyOS2:177:E02`。

看 `MyOS2:177:A01`。`x=14`、`y=5`，实参与两个保存值都是 `int`。上界算式的偏置为 `5-1=4`，调整得 `18`，整数商 `18/5=3`，再乘回 `5` 得 `15`。下界直接取 `14%5=4`，从 `14` 减得 `10`。偏置、余数和两个结果同原值的单位，`3` 是倍数系数。用原分解 `14=2×5+4` 可独立得到下方第二倍及上方第三倍。整倍数的情形可查同组第二行。

## B · 有符号或普通混合类型的最近商

`DIV_ROUND_CLOSEST` 先将 `x`、`divisor` 各保存在同类型的 `__x`、`__d`。逻辑或从左到右。先查 `((typeof(x))-1)>0`，假时再查 `((typeof(divisor))-1)>0`，两项都假才比较 `(__x>0)==(__d>0)`。条件真选 `(__x + __d/2)/__d`，假选 `(__x - __d/2)/__d`。第三项比较的是两个“严格大于零”判断。顺序及公式见 `MyOS2:177:E03`、`MyOS2:177:E04` 和 [路径图](kernel-integer-rounding-paths.dot)。

看 `MyOS2:177:B03`。`x=7`、`divisor=-2`，实参和缓存都为 `int`。两次 `typeof` 转型后的 `-1` 都小于零，前两项为假。`7>0` 为真，`-2>0` 为假，第三项也假。减枝先向零求 `-2/2=-1`，再求 `7-(-1)=8` 和 `8/(-2)=-4`。这些半步、分子和商均为 `int`。数学幅值分解 `7=3×2+1` 正好半除数，幅值商升至 4，负号恢复后是 −4。四个有符号恰半样例的幅值都增一。

混合例中，无符号那一项将 `-1` 转成 `4294967295U` 后判真。`0U、5` 在第一项短路，`0、5U` 在第二项短路。这两例有符号实参均非负，两个分子都经通常算术转换得到 `2U`，两支类型都是 `unsigned int`，所选枝返回 `0U`。源码 L74–77 同时限定了混合符号实参的适用方向。

## C · 64 位无符号分子的最近商

`DIV_ROUND_CLOSEST_ULL` 缓存正 `unsigned int` 除数 `__d`，将 `__d/2` 加到 `x`，初始化本地 `unsigned long long _tmp`。通用 `do_div(_tmp, __d)` 将除数放入 `uint32_t __base`。余数和商都取调整后的 64 位分子。先将余数存入 `uint32_t __rem`，再写整商回 `_tmp`。本层表达式产出的 `__rem` 随外围调用语句丢弃，外围最后取已经写入的 `_tmp`。两种结果沿图上的余数表达式边和局部写回边各自可追。定位为 `MyOS2:177:E05`、`MyOS2:177:E06`。

看 `MyOS2:177:C02`。输入为 `21474836483ULL` 和 `5U`。`__d` 的半步是 `2U`，按通常算术转换将它转为无符号 64 位再相加，`_tmp` 初值为 `21474836485ULL`。通用宏的基数为 `5`，两个运算按 `uint64_t` 进行，得到商 `4294967297` 和余数 `0`。余数存为 `uint32_t` 后丢弃，商写回后以 `unsigned long long` 返回。原分子 `21474836483=5×4294967296+3`，`2×3>5`，因此从原商加一。`MyOS2:177:C01` 的原余数为 2，处于阈值另一侧。

类型链可由 `math64.h` L5–7、`types.h` L122、124–125、内核 `asm-generic/int-ll64.h` L11、18–21 和 UAPI 对应头 L26–35 追到 `unsigned int`、`unsigned long long`。这些源码别名配合题设位宽说明本模型的转换，构建活动定义另见 U177-01。
