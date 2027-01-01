---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178
record_type: kernel_bit_rotation_sign_extension_analysis
evidence_class: 固定源码与给定模型下的独立整数推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
direct_master_short12: e8e60cd19540
lead_release_short12: 6022f68d8a25
exec_parent_short12: b96fa017a84c
phase: 2
authored_by: MYOS2-LEAD-002-CODEX-EXEC-38
author_instance_id: 01a23639-a227-7320-9459-f05642214ed4
author_agent_path: /root/author_178
conversation_display_name: MYOS2-A-X14-author178 内核位旋转与字段符号扩展
client_selected_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
publisher_designated: MYOS2-A-X14
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
- mykernel/include/linux/kernel/bitops.h
- mykernel/include/uapi/asm-generic/int-ll64.h
input_identities:
- key: contract178
  path: agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: afef52b50ef5
  read_lines:
  - - 1
    - 244
- key: bitops
  path: mykernel/include/linux/kernel/bitops.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 4b867c99cee0
  read_lines:
  - - 5
    - 6
  - - 21
    - 21
  - - 53
    - 71
  - - 113
    - 155
- key: aliases
  path: mykernel/include/uapi/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 14802a5ae5f4
  read_lines:
  - - 14
    - 21
  - - 26
    - 35
status: final
open_questions:
- U178-01 至 U178-03 涉及活动头、类型宽度、目标工具链及符号转换与负右移的实际规则。
- U178-04 保留题外实参、真实调用与运行待证。
---

# 内核整数位旋转与字段符号扩展

`rol8` 与 `ror8` 先让字节参与 `int` 运算，返回时再取低八位。`rol64` 与 `ror64` 在无符号 64 位宽度内完成两端绕回。`sign_extend32` 与 `sign_extend64` 把所选字段的最高位移到整字的最高位，再经有符号转换和右移得到带符号值。[十例数表](facts-and-boundaries.yaml) · [六个源窗与复算](evidence.md)

共同模型（`MyOS2:178:M01`）取 8 位字节、32 位 `int`/`unsigned int` 及 64 位 `signed long long`/`unsigned long long`。实参为合同给定的稳定普通值。位号从最低位 0 算起。下文使用固定 `time@a039d9803ade` 源码。

## A　8 位旋转经过整数提升

`rol8(__u8 word, unsigned int shift)`、`ror8(__u8 word, unsigned int shift)` 都返回 `__u8`。`MyOS2:178:O02` 中的 `__u8` 是 `unsigned char`，其 0–255 可以全部用本模型的 `int` 表示。两项移位各自提升左操作数 `word` 到 `int`。右操作数的 `shift` 和 `-shift` 均为 `unsigned int`，后者按模 `2^32` 取无符号负值。掩码 7 的类型为 `int`，按位与时经通常算术转换成为 `unsigned int`。令 `p = shift & 7`、`c = (-shift) & 7`。左旋以 `p` 左移、`c` 右移，右旋以 `p` 右移、`c` 左移。移位结果类型由提升后的左操作数确定，两项和按位或都是 `int`。即使 255 左移 7，结果也只有 32640。返回转换为 `__u8` 时取模 `2^8`。这两条表达式分别见 `MyOS2:178:E01`、`MyOS2:178:E02`。

`MyOS2:178:A01` 取 `word=0x96`、`shift=3`。无符号负计数为 `0xfffffffd`，掩得 `p=3`、`c=5`。`int` 左移项是 `0x4b0`，右移项是 `0x4`，按位或是 `0x4b4`，函数交回 `0xb4`。直接重建时原置位 1、2、4、7 对应目的位 4、5、7、2。A02 从 `0xb4` 右旋 11，按低三位有效计数 3 转回 `0x96`。A03 的 `shift=8` 令 `p=c=0`，原 `0xa5` 与自身按位或。这一例的源表达式实际使用两次零位移。

## B　64 位旋转保持无符号整字宽度

`rol64(__u64 word, unsigned int shift)`、`ror64(__u64 word, unsigned int shift)` 都返回 `__u64`。这里 `word` 和移位／按位或结果均为 64 位 `unsigned long long`，计数仍为 32 位 `unsigned int`。此组用 63 掩 `shift` 和 `-shift`，得到 `p` 和 `c`。左旋以 `p` 左移和 `c` 右移，右旋反过来。左移按模 `2^64` 保留整字，右移补零。按位或合并后以同型返回。运算分别见 `MyOS2:178:E03`、`MyOS2:178:E04`。

`MyOS2:178:B01` 将 `0x8000000000000003` 左旋 65。`-shift` 为 `0xffffffbf`，掩得 `p=1`、`c=63`。左移项是 `0x6`，输入最高位在左移时移出 64 位。右移项是 `0x1`，这一路把同一原始位送到最低位。合并后交回 `0x0000000000000007`。独立位号法将源位 0、1、63 移到 1、2、0。B02 将该结果右旋一位，最低位经左移 63 回到最高位并恢复原字。B03 的两个计数都为 32，独立半宽复合 `低32位 × 2^32 + 高32位` 给出 `0x89abcdef01234567`。这里比较的是数值位位置，源码运算无需内存字节顺序作为输入。

## C　由下标选择字段符号位

`sign_extend32(__u32 value, int index)` 返回 `__s32`，`sign_extend64(__u64 value, int index)` 返回 `__s64`。取 `w=32` 或 `w=64`。定义先以 `int` 计算 `w-1-index`，在文档的下标范围 `0 <= index < w` 内可存入局部 `__u8 shift`。两次用作移位量时它提升为 `int`。左移依 `value` 的无符号宽度取模 `2^w`，整个左移结果再转换为 `__s32` 或 `__s64`，随后才执行同一计数的有符号右移并以结果类型返回。定义内次序见 `MyOS2:178:E05` 和 `MyOS2:178:E06`，签名和下标见 `MyOS2:178:O04`。

`MyOS2:178:C03` 的 `value=0x0000000100000003`、`index=32`，局部计数为 31。无符号左移位型为 `0x8000000180000000`。题设按同宽相同二补数位型转换，结果为 −9223372030412324864。有符号负右移 31 补符号位，交回 −4294967293，位型 `0xffffffff00000003`。独立法直接取低 33 位 `m=0x100000003`，字段符号位为 1，故从 m 减去 `2^33`。同一输入在 `MyOS2:178:C04` 改用下标 63，两次移位的计数都为 0，整字的第 63 位为 0，转换的值可表示，正值 4294967299 原样返回。

C01 与 C02 左移 24 后，同样的输入高 24 位移出整字。低字节 `0xb4` 与 `0x34` 分别在位 7 给出 1 和 0，所以得到 −76 和 52。A01 的返回字节与 C01 的低字节相同，这是给定样例的数值关系，图中以样例关系边表示。C01、C03 需要超出同宽有符号范围时保持位型及负有符号右移补符号位的两个条件（`MyOS2:178:M02` 和 `MyOS2:178:M03`）。C02 的正值转换可表示，右移按非负值整数商。C04 的正值转换也可表示，零位移保留其值。四例的位型以题设同宽二补数约定报告。

真实构建的活动类型、ABI、目标有符号转换、负值右移及运行待证分别见 `MyOS2:178:U178-01` 至 `MyOS2:178:U178-04`。从参数到返回值、两种独立公式和样例比较，可按 [DOT](kernel-bit-rotation-sign-extension-paths.dot) 边的端点、条件和源锚逐段复原。[待证件](deferred-findings.yaml)
