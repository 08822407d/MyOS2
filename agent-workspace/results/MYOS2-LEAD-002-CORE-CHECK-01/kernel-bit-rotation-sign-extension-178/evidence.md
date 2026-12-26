---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178
record_type: kernel_bit_rotation_sign_extension_evidence
evidence_class: 定义内原字节、普通定位、独立数学重算与逐边序列化核对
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
- mykernel/include/linux/kernel/bits.h
- mykernel/include/uapi/linux/kernel.h
- mykernel/arch/x86_64/insns/bitops_arch.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/linux/debug/build_bug.h
- mykernel/include/linux/compiler/compiler.h
- mykernel/include/linux/compiler/compiler_types.h
- mykernel/include/linux/compiler/compiler_attributes.h
- mykernel/include/uapi/linux/stddef.h
- mykernel/CMakeLists.txt
- mykernel/scripts/target_kernel.cmake
- mykernel/scripts/options_flags.cmake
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
- key: bits_header
  path: mykernel/include/linux/kernel/bits.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: cd48aca4a178
  read_lines:
  - - 5
    - 6
  - - 13
    - 13
  - - 21
    - 21
- key: uapi_kernel
  path: mykernel/include/uapi/linux/kernel.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7f15a2e29baf
  read_lines:
  - - 5
    - 6
- key: bitops_arch
  path: mykernel/arch/x86_64/insns/bitops_arch.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 87ae81db82d1
  read_lines:
  - - 14
    - 19
- key: types
  path: mykernel/include/linux/kernel/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: ef531baa8317
  read_lines:
  - - 5
    - 8
- key: uapi_types
  path: mykernel/include/uapi/linux/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: a4b78ee2a072
  read_lines:
  - - 5
    - 7
- key: kernel_aliases
  path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 101d49bbd30f
  read_lines:
  - - 11
    - 13
- key: build_bug
  path: mykernel/include/linux/debug/build_bug.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 869abe227472
  read_lines:
  - - 5
    - 5
- key: compiler
  path: mykernel/include/linux/compiler/compiler.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 776d8cf51de2
  read_lines:
  - - 5
    - 9
- key: compiler_types
  path: mykernel/include/linux/compiler/compiler_types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 77c23bdeda76
  read_lines:
  - - 5
    - 5
  - - 77
    - 80
- key: compiler_attributes
  path: mykernel/include/linux/compiler/compiler_attributes.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 84864767a56a
  read_lines:
  - - 51
    - 55
- key: uapi_stddef
  path: mykernel/include/uapi/linux/stddef.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: c183d8b445e6
  read_lines:
  - - 18
    - 20
- key: cmake_top
  path: mykernel/CMakeLists.txt
  branch: time
  commit_short12: a039d9803ade
  blob_short12: eedd78316d7b
  read_lines:
  - - 10
    - 13
  - - 30
    - 35
- key: cmake_kernel
  path: mykernel/scripts/target_kernel.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7374ea803bf3
  read_lines:
  - - 1
    - 5
- key: config_time
  path: mykernel/scripts/options_flags.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  read_lines:
  - - 7
    - 10
  - - 38
    - 51
  - - 57
    - 63
  - - 78
    - 85
status: final
open_questions:
- U178-01 至 U178-03 涉及活动头、类型宽度、目标工具链及符号转换与负右移的实际规则。
- U178-04 保留题外实参、真实调用与运行待证。
locators:
  MyOS2:178:E01:
    kind: P2_SOURCE_WINDOW
    symbol: rol8
    definition:
      object: bitops
      physical_lines:
      - - 118
        - 121
    source:
      object: bitops
      physical_lines:
      - - 120
        - 120
    definition_sha256_short12: 1cb7998f496b
    quote_sha256_short12: 5a2f910ff0d3
  MyOS2:178:E02:
    kind: P2_SOURCE_WINDOW
    symbol: ror8
    definition:
      object: bitops
      physical_lines:
      - - 128
        - 131
    source:
      object: bitops
      physical_lines:
      - - 130
        - 130
    definition_sha256_short12: 7e456d8ba37c
    quote_sha256_short12: c2ca631b755c
  MyOS2:178:E03:
    kind: P2_SOURCE_WINDOW
    symbol: rol64
    definition:
      object: bitops
      physical_lines:
      - - 58
        - 61
    source:
      object: bitops
      physical_lines:
      - - 60
        - 60
    definition_sha256_short12: 027361616863
    quote_sha256_short12: 21a6c4450fb0
  MyOS2:178:E04:
    kind: P2_SOURCE_WINDOW
    symbol: ror64
    definition:
      object: bitops
      physical_lines:
      - - 68
        - 71
    source:
      object: bitops
      physical_lines:
      - - 70
        - 70
    definition_sha256_short12: d8cc76ce1566
    quote_sha256_short12: 00b2e75cb298
  MyOS2:178:E05:
    kind: P2_SOURCE_WINDOW
    symbol: sign_extend32
    definition:
      object: bitops
      physical_lines:
      - - 140
        - 144
    source:
      object: bitops
      physical_lines:
      - - 142
        - 143
    definition_sha256_short12: 0b37ed9900e3
    quote_sha256_short12: 4b3a56c1d6c9
  MyOS2:178:E06:
    kind: P2_SOURCE_WINDOW
    symbol: sign_extend64
    definition:
      object: bitops
      physical_lines:
      - - 151
        - 155
    source:
      object: bitops
      physical_lines:
      - - 153
        - 154
    definition_sha256_short12: 006732679917
    quote_sha256_short12: dc2530eb50c2
  MyOS2:178:O02:
    kind: SOURCE_LOCATION
    description: 非汇编区的 __u8、__s32/__u32 与两支 __s64/__u64 typedef。
    sources:
    - object: aliases
      physical_lines:
      - - 14
        - 21
      - - 26
        - 35
  MyOS2:178:O04:
    kind: SOURCE_LOCATION
    description: 两个 sign_extend 入口的零基下标约束和完整函数定义。
    sources:
    - object: bitops
      physical_lines:
      - - 133
        - 155
  MyOS2:178:M01:
    kind: GIVEN_MODEL
    description: 8 位字节、32 位 int/unsigned int、64 位 signed/unsigned long long，稳定普通实参。
    sources:
    - object: contract178
      physical_lines:
      - - 170
        - 174
  MyOS2:178:M02:
    kind: GIVEN_IMPLEMENTATION_CONDITION
    description: 二补数位型。无符号左移位型若超出目标有符号范围，条件模型按同宽相同位型解释。
    sources:
    - object: contract178
      physical_lines:
      - - 189
        - 196
  MyOS2:178:M03:
    kind: GIVEN_IMPLEMENTATION_CONDITION
    description: 负有符号右移补符号位，数学模型为除以 2^shift 向下取整。非负值右移的数值为除以 2^shift 的整数商。
    sources:
    - object: contract178
      physical_lines:
      - - 189
        - 196
  MyOS2:178:M04:
    kind: INDEPENDENT_REFERENCE
    description: 从置位源位号 j 直接取 (j+shift) mod w 或 (j-shift) mod w 为目的位号，再重建整数。
    sources:
    - object: contract178
      physical_lines:
      - - 174
        - 187
  MyOS2:178:M05:
    kind: INDEPENDENT_REFERENCE
    description: m = value mod 2^(index+1)。m 的字段符号位为 1 时 m-2^(index+1)，否则 m。任意精度数学整数。
    sources:
    - object: contract178
      physical_lines:
      - - 189
        - 198
  MyOS2:178:M06:
    kind: GIVEN_SAMPLE_RELATION
    description: A01/02 与 B01/02 为逆向配对。A01 返回值与 C01 的输入低字节相等，B03 另用两半复合。
    sources:
    - object: contract178
      physical_lines:
      - - 178
        - 198
  MyOS2:178:A01:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 180
        - 180
  MyOS2:178:A02:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 181
        - 181
  MyOS2:178:A03:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 182
        - 182
  MyOS2:178:B01:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 183
        - 183
  MyOS2:178:B02:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 184
        - 184
  MyOS2:178:B03:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 185
        - 185
  MyOS2:178:C01:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 193
        - 193
  MyOS2:178:C02:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 194
        - 194
  MyOS2:178:C03:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 195
        - 195
  MyOS2:178:C04:
    kind: GIVEN_CASE
    source:
      object: contract178
      physical_lines:
      - - 196
        - 196
  MyOS2:178:O01:
    description: 两个指定的直接包含路径。
    sources:
    - object: bitops
      physical_lines:
      - - 5
        - 6
  MyOS2:178:O03:
    description: 四个旋转入口的签名、word/shift 参数说明及完整定义。
    sources:
    - object: bitops
      physical_lines:
      - - 53
        - 71
      - - 113
        - 131
  MyOS2:178:O05:
    description: 架构头经 types.h 到 UAPI 定宽基础类型的文本包含链。
    sources:
    - object: bitops
      physical_lines:
      - - 21
        - 21
    - object: bitops_arch
      physical_lines:
      - - 19
        - 19
    - object: types
      physical_lines:
      - - 5
        - 8
    - object: uapi_types
      physical_lines:
      - - 5
        - 7
    - object: kernel_aliases
      physical_lines:
      - - 11
        - 13
    - object: aliases
      physical_lines:
      - - 14
        - 21
      - - 26
        - 35
  MyOS2:178:O06:
    description: 两条 compiler.h 文本入口、内核下的 compiler_attributes.h 定义及 UAPI 后备写法。
    sources:
    - object: bitops
      physical_lines:
      - - 5
        - 5
      - - 21
        - 21
    - object: bits_header
      physical_lines:
      - - 21
        - 21
    - object: build_bug
      physical_lines:
      - - 5
        - 5
    - object: bitops_arch
      physical_lines:
      - - 15
        - 15
    - object: compiler
      physical_lines:
      - - 5
        - 9
    - object: compiler_types
      physical_lines:
      - - 5
        - 5
      - - 77
        - 80
    - object: compiler_attributes
      physical_lines:
      - - 55
        - 55
    - object: uapi_stddef
      physical_lines:
      - - 18
        - 20
  MyOS2:178:O07:
    description: CMake 文字中的 ARCH 默认表达、C 标志、头搜索目录列表及 target_include_directories。
    sources:
    - object: cmake_top
      physical_lines:
      - - 10
        - 13
      - - 30
        - 35
    - object: config_time
      physical_lines:
      - - 7
        - 10
      - - 38
        - 51
      - - 57
        - 63
      - - 78
        - 85
    - object: cmake_kernel
      physical_lines:
      - - 1
        - 5
  MyOS2:178:O08:
    description: 与两个指定包含的下层文本关系及字节位数宏。
    sources:
    - object: bits_header
      physical_lines:
      - - 5
        - 6
      - - 13
        - 13
    - object: uapi_kernel
      physical_lines:
      - - 5
        - 6
---

# 第 178 批的定义内引文与独立复算

以下六窗来自 `time@a039d9803ade` 的 `mykernel/include/linux/kernel/bitops.h`，Blob `4b867c99cee0`。原行摘要与字节计数计入末尾 LF。按 E01–E06 连接得 380 B、8 LF、16 TAB，SHA-256 短12 `960ada0646d7`。

## 六个定义内窗口

### MyOS2:178:E01

完整定义 L118–121，SHA-256 短12 `1cb7998f496b`。引文 L120–120，59 B、1 LF、2 TAB，短12 `5a2f910ff0d3`。

[VERIFIED mykernel/include/linux/kernel/bitops.h::rol8]
```c
		return (word << (shift & 7)) | (word >> ((-shift) & 7));
```

返回式将 word 左移 shift 与 7 的按位与所得的位数，将 word 右移 -shift 与 7 的按位与所得的位数，再对两项按位或。

### MyOS2:178:E02

完整定义 L128–131，SHA-256 短12 `7e456d8ba37c`。引文 L130–130，59 B、1 LF、2 TAB，短12 `c2ca631b755c`。

[VERIFIED mykernel/include/linux/kernel/bitops.h::ror8]
```c
		return (word >> (shift & 7)) | (word << ((-shift) & 7));
```

返回式对 word 的第一项右移使用 shift 与 7 的按位与，第二项左移使用 -shift 与 7 的按位与，再对两项按位或。

### MyOS2:178:E03

完整定义 L58–61，SHA-256 短12 `027361616863`。引文 L60–60，61 B、1 LF、2 TAB，短12 `21a6c4450fb0`。

[VERIFIED mykernel/include/linux/kernel/bitops.h::rol64]
```c
		return (word << (shift & 63)) | (word >> ((-shift) & 63));
```

返回式的左移量来自 shift & 63，右移量来自 (-shift) & 63，两项以按位或合并。

### MyOS2:178:E04

完整定义 L68–71，SHA-256 短12 `d8cc76ce1566`。引文 L70–70，61 B、1 LF、2 TAB，短12 `00b2e75cb298`。

[VERIFIED mykernel/include/linux/kernel/bitops.h::ror64]
```c
		return (word >> (shift & 63)) | (word << ((-shift) & 63));
```

返回式的右移量来自 shift & 63，左移量来自 (-shift) & 63，两项以按位或合并。

### MyOS2:178:E05

完整定义 L140–144，SHA-256 短12 `0b37ed9900e3`。引文 L142–143，70 B、2 LF、4 TAB，短12 `4b3a56c1d6c9`。

[VERIFIED mykernel/include/linux/kernel/bitops.h::sign_extend32]
```c
		__u8 shift = 31 - index;
		return (__s32)(value << shift) >> shift;
```

将 31 - index 存入局部 __u8 shift。先左移 value，再将完整左移式强制转换为 __s32，随后右移同一个 shift。

### MyOS2:178:E06

完整定义 L151–155，SHA-256 短12 `006732679917`。引文 L153–154，70 B、2 LF、4 TAB，短12 `dc2530eb50c2`。

[VERIFIED mykernel/include/linux/kernel/bitops.h::sign_extend64]
```c
		__u8 shift = 63 - index;
		return (__s64)(value << shift) >> shift;
```

将 63 - index 存入局部 __u8 shift。先左移 value，再将完整左移式强制转换为 __s64，随后右移同一个 shift。

## 源码类型、包含和实现前提

**MyOS2:178:O01、O08。** `bitops.h` L5 是 `<linux/kernel/bits.h>`，L6 是 `<uapi/linux/kernel.h>`。`bits.h` L5–6 接常量头和架构位宽头，L13 定义 `BITS_PER_BYTE 8`。UAPI `kernel.h` L6 引用 `<linux/kernel/const.h>`。这两条包含是头文件上下文。旋转的 7、63 和符号扩展的 31、63 都在六个函数体中直接书写。

**MyOS2:178:O02、O03、O04。** 固定 UAPI 定宽头 L14–21、26–35 声明 `unsigned char`→`__u8`、`signed int`→`__s32`、`unsigned int`→`__u32`。`__GNUC__` 的两支均以 `signed long long` 和 `unsigned long long` 声明 `__s64` 和 `__u64`。这些声明与 O03/O04 的签名结合使用。O04 文件内的文档范围分别是 `0 <= index < 32` 与 `0 <= index < 64`。

**MyOS2:178:O05、O07。** `bitops.h` L21 另有 `<insns/bitops_arch.h>`。固定 x86_64 候选头在 L19 包含 `<linux/kernel/types.h>`，其 L5–8 包含 `<uapi/linux/types.h>`，后者 L5 写 `<asm-generic/int-ll64.h>`。内核候选定宽头 L11 再接到 O02 的 UAPI 头。CMakeLists L10–13、30–35 与 `target_kernel.cmake` L1–5 说明目标使用 `INCLUDE_DIRS`。`options_flags.cmake` L78–85 列出 `include/linux/kernel`、`arch/${ARCH}` 等候选搜索根，L7–10 有 `set(ARCH x86_64)`，L38–51 写有 `-m64` 和 `-mabi=sysv`，L57–63 有内核和目标相关宏。上述为文本路径与配置表达式。实际翻译单元、包含顺序、目标位宽和 ABI 仍由 U178-01 保留待证。

**MyOS2:178:O06。** 固定文本中，从 `bits.h` L21 经 `build_bug.h` L5 到 `<linux/compiler/compiler.h>`，架构候选头 L15 也直接引入它。该头 L5 带入 `compiler_types.h`，后者在非汇编、`__KERNEL__` 条件下于 L80 引入属性头。属性头 L55 将 `__always_inline` 写成 `inline __attribute__((__always_inline__))`。另在 UAPI `stddef.h` L18–20 有该宏未定义时的 `inline` 写法。两个 sign_extend 签名使用这个说明符。两个表达式的有符号转换与右移前提由 M02、M03 建模。活动宏及生成方式归 U178-01。

| 定位 | 固定输入及物理行 | 支持范围 |
| --- | --- | --- |
| MyOS2:178:O01 | `mykernel/include/linux/kernel/bitops.h` L5–6 | 两个指定的直接包含路径。 |
| MyOS2:178:O02 | `mykernel/include/uapi/asm-generic/int-ll64.h` L14–21、L26–35 | 非汇编区的 __u8、__s32/__u32 与两支 __s64/__u64 typedef。 |
| MyOS2:178:O03 | `mykernel/include/linux/kernel/bitops.h` L53–71、L113–131 | 四个旋转入口的签名、word/shift 参数说明及完整定义。 |
| MyOS2:178:O04 | `mykernel/include/linux/kernel/bitops.h` L133–155 | 两个 sign_extend 入口的零基下标约束和完整函数定义。 |
| MyOS2:178:O05 | `mykernel/include/linux/kernel/bitops.h` L21<br>`mykernel/arch/x86_64/insns/bitops_arch.h` L19<br>`mykernel/include/linux/kernel/types.h` L5–8<br>`mykernel/include/uapi/linux/types.h` L5–7<br>`mykernel/include/linux/kernel/asm-generic/int-ll64.h` L11–13<br>`mykernel/include/uapi/asm-generic/int-ll64.h` L14–21、L26–35 | 架构头经 types.h 到 UAPI 定宽基础类型的文本包含链。 |
| MyOS2:178:O06 | `mykernel/include/linux/kernel/bitops.h` L5、L21<br>`mykernel/include/linux/kernel/bits.h` L21<br>`mykernel/include/linux/debug/build_bug.h` L5<br>`mykernel/arch/x86_64/insns/bitops_arch.h` L15<br>`mykernel/include/linux/compiler/compiler.h` L5–9<br>`mykernel/include/linux/compiler/compiler_types.h` L5、L77–80<br>`mykernel/include/linux/compiler/compiler_attributes.h` L55<br>`mykernel/include/uapi/linux/stddef.h` L18–20 | 两条 compiler.h 文本入口、内核下的 compiler_attributes.h 定义及 UAPI 后备写法。 |
| MyOS2:178:O07 | `mykernel/CMakeLists.txt` L10–13、L30–35<br>`mykernel/scripts/options_flags.cmake` L7–10、L38–51、L57–63、L78–85<br>`mykernel/scripts/target_kernel.cmake` L1–5 | CMake 文字中的 ARCH 默认表达、C 标志、头搜索目录列表及 target_include_directories。 |
| MyOS2:178:O08 | `mykernel/include/linux/kernel/bits.h` L5–6、L13<br>`mykernel/include/uapi/linux/kernel.h` L5–6 | 与两个指定包含的下层文本关系及字节位数宏。 |

## 十例的独立数值参照

A、B 从输入的置位位号 `j` 出发。左旋取 `(j + shift) mod w`，右旋取 `(j - shift) mod w`，将各目的位 `k` 的权重 `2^k` 相加。这里的加减使用题设原始计数，避免用源码的负计数掩码作参照的输入。对 C 直接取低 `index+1` 位得到 `m`，当字段最高位为 1 时减 `2^(index+1)`，否则用 m。用任意精度整数算幂，并对 C 的返回值取模 `2^w` 比较同宽位型。差量方向都是源码模型返回减参照。[给定实参及中间量](facts-and-boundaries.yaml)

| 例／入口 | 独立参照过程 | 参照返回值 | 差量 |
| --- | --- | --- | --- |
| MyOS2:178:A01 · `rol8` | 源置位 1、2、4、7 → 目的位 4、5、7、2 | `0xb4` | 0 |
| MyOS2:178:A02 · `ror8` | 源置位 2、4、5、7 → 目的位 7、1、2、4 | `0x96` | 0 |
| MyOS2:178:A03 · `ror8` | 源置位 0、2、5、7 → 原位 | `0xa5` | 0 |
| MyOS2:178:B01 · `rol64` | 源置位 0、1、63 → 目的位 1、2、0 | `0x0000000000000007` | 0 |
| MyOS2:178:B02 · `ror64` | 源置位 0、1、2 → 目的位 63、0、1 | `0x8000000000000003` | 0 |
| MyOS2:178:B03 · `ror64` | 0–31 与 32–63 的置位位号各到对方半部，同一半中的相对位置保持 | `0x89abcdef01234567` | 0 |
| MyOS2:178:C01 · `sign_extend32` | `m=0xb4`，8 位字段，符号位 1，减 `2^8` | `-76／0xffffffb4` | 0／0 |
| MyOS2:178:C02 · `sign_extend32` | `m=0x34`，8 位字段，符号位 0，保留 m | `52／0x00000034` | 0／0 |
| MyOS2:178:C03 · `sign_extend64` | `m=0x100000003`，33 位字段，符号位 1，减 `2^33` | `-4294967293／0xffffffff00000003` | 0／0 |
| MyOS2:178:C04 · `sign_extend64` | `m=0x100000003`，64 位字段，符号位 0，保留 m | `4294967299／0x0000000100000003` | 0／0 |

**逆向配对。** A01 的 `0xb4` 等于 A02 的输入。最初位号先加 3 再减 11，净位移 −8，在 8 位上回到原位，A02 与 A01 原字的数值差为 0。B01 的 `0x0000000000000007` 也等于 B02 的输入，先加 65 再减 1 的净位移为 64，B02 与 B01 原字差为 0。B01 的原位 63 在左移项越界，由右移项走到位 0。B02 以左移 63 将原位 0 放回位 63。A03 的 p、c 都为 0，两项都为输入，按位或保留这组置位。

**半宽复合。** B03 单独取输入的高半 `0x01234567`、低半 `0x89abcdef`。算 `0x89abcdef × 2^32 + 0x01234567` 得 `0x89abcdef01234567`，与位号法和源码模型返回各差 0。高低指字的数值位次。

**字段对照。** C01/C02 的输入高 24 位相同。左移 24 后高 24 位都越出原 32 位，只留下分别以 1、0 为字段最高位的低字节。C03/C04 使用同一输入 `0x0000000100000003`。C03 的字段宽为 33，位 32 是 1，计算 `4294967299 - 8589934592 = -4294967293`。C04 字段宽 64，位 63 是 0，计算值为 4294967299。两个独立结果之间 C04 减 C03 为 `2^33`。C04 的左移和右移均为零计数，且被转换值可表示。C02 也处在可表示正值范围，右移取非负整数商。两例均不需要超范围转换与负值符号补位条件。C01、C03 在数值上使用两个模型条件。同宽二补数位型依 M02 含义报告。

A01 返回值等于 C01 输入低字节，双侧均为 `0xb4`，相减为 0。这一比较只用给定数据。图中的样例关系边记录逆向配对和相等关系，调用与运行保留至 U178-04。

## 两种图的实取差量

我从冻结候选的 YAML `graph.nodes/edges` 和 DOT 的语句端点、属性分别解析。两份各有 45 个节点、60 条边，按稳定 ID 对上 60 条，共 116 次边来源引用。DOT 缺 0、增 0、字段变更边 0，YAML 与 DOT 重复 ID 分别 0 和 0。节点 ID、标签、专题、角色和类型也分别对上。

| 字段 | 两份对齐 | 差量 |
| --- | ---: | ---: |
| 源端 | 60 | 0 |
| 目标端 | 60 | 0 |
| 边种 | 60 | 0 |
| 值式 | 60 | 0 |
| 条件 | 60 | 0 |
| 源锚（顺序及成员） | 60 | 0 |

下表是从两种载体实际取得的关键边。F 指事实件的 YAML 行段，D 指 DOT 行号。值式中的按位与符号以实际文本为准，表格中的竖线按 Markdown 转义。源锚省略共同前缀 `MyOS2:178:`。

| 边 ID | F／D 行 | 源端 → 目标端 | 边种 | 值式 | 条件 | 源锚 |
| --- | --- | --- | --- | --- | --- | --- |
| `A.rol_left_count` | 1297–1304／352 | `A.p` → `A.left` | `SHIFT_COUNT` | `left_count = p` | `rol8` | E01 |
| `A.rol_right_count` | 1305–1312／353 | `A.c` → `A.right` | `SHIFT_COUNT` | `right_count = c` | `rol8` | E01 |
| `A.ror_right_count` | 1313–1320／354 | `A.p` → `A.right` | `SHIFT_COUNT` | `right_count = p` | `ror8` | E02 |
| `A.ror_left_count` | 1321–1328／355 | `A.c` → `A.left` | `SHIFT_COUNT` | `left_count = c` | `ror8` | E02 |
| `A.return` | 1347–1357／358 | `A.or` → `A.result` | `RETURN_CONVERSION` | `return = or mod 2^8 (__u8)` | `rol8 or ror8` | E01、E02、O02、M01 |
| `B.rol_left_count` | 1441–1448／368 | `B.p` → `B.left` | `SHIFT_COUNT` | `left_count = p` | `rol64` | E03 |
| `B.rol_right_count` | 1449–1456／369 | `B.c` → `B.right` | `SHIFT_COUNT` | `right_count = c` | `rol64` | E03 |
| `B.ror_right_count` | 1457–1464／370 | `B.p` → `B.right` | `SHIFT_COUNT` | `right_count = p` | `ror64` | E04 |
| `B.ror_left_count` | 1465–1472／371 | `B.c` → `B.left` | `SHIFT_COUNT` | `left_count = c` | `ror64` | E04 |
| `B.return` | 1491–1501／374 | `B.or` → `B.result` | `TYPE_PRESERVATION` | `return = or (__u64)` | `rol64 or ror64` | E03、E04、O02、M01 |
| `C.left_count` | 1581–1589／384 | `C.shift_promoted` → `C.left_unsigned` | `SHIFT_COUNT` | `left count = promoted shift` | `sign_extend32 or sign_extend64; 0 <= index < w` | E05、E06 |
| `C.cast32` | 1590–1597／385 | `C.left_unsigned` → `C.signed_cast` | `SOURCE_VALUE` | `v = (__s32)u` | `sign_extend32; 0 <= index < 32` | E05 |
| `C.cast64` | 1598–1605／386 | `C.left_unsigned` → `C.signed_cast` | `SOURCE_VALUE` | `v = (__s64)u` | `sign_extend64; 0 <= index < 64` | E06 |
| `C.cast_dependency` | 1606–1613／387 | `C.cast_model` → `C.signed_cast` | `MODEL_CONDITION` | `v = u - 2^w if u exceeds the signed maximum` | `sign_extend32 or sign_extend64; 0 <= index < w; u >= 2^(w-1)` | M02 |
| `C.right_value` | 1614–1622／388 | `C.signed_cast` → `C.right_signed` | `SOURCE_VALUE` | `r = v >> shift` | `sign_extend32 or sign_extend64; 0 <= index < w` | E05、E06 |
| `C.right_count` | 1623–1631／389 | `C.shift_promoted` → `C.right_signed` | `SHIFT_COUNT` | `right count = promoted shift` | `sign_extend32 or sign_extend64; 0 <= index < w` | E05、E06 |
| `C.right_dependency` | 1632–1639／390 | `C.shift_model` → `C.right_signed` | `MODEL_CONDITION` | `r = floor(v / 2^shift)` | `sign_extend32 or sign_extend64; 0 <= index < w; v < 0` | M03 |
| `C.ref_signed_negative` | 1689–1696／397 | `C.field` → `C.reference` | `INDEPENDENT_REFERENCE` | `r_ref = m - 2^(index+1)` | `sign_extend32 or sign_extend64; 0 <= index < w; s = 1` | M05 |
| `A.inverse_pair` | 1732–1742／402 | `A01.return` → `A02.input` | `SAMPLE_RELATION` | `A02.word = A01.return; +3-11 = 0 mod 8` | `A01 then A02` | A01、A02、M04、M06 |
| `B.inverse_pair` | 1743–1753／403 | `B01.return` → `B02.input` | `SAMPLE_RELATION` | `B02.word = B01.return; +65-1 = 0 mod 64` | `B01 then B02` | B01、B02、M04、M06 |
| `B.half_width_check` | 1754–1763／404 | `B03.halves` → `B03.reference` | `INDEPENDENT_REFERENCE` | `low32 * 2^32 + high32` | `B03; shift = 32` | B03、M04、M06 |
| `A.C_shared_byte` | 1764–1773／405 | `A01.return` → `C01.low_byte` | `SAMPLE_RELATION` | `A01.return = C01.value mod 2^8` | `given A01 and C01 inputs` | A01、C01、M06 |

A、B 的实线运算边记录参数、两个计数和两个中间项进入返回表达式。符号扩展的两条计数边来自同一个已提升的局部量，右移的数据来自有符号转换节点。点线标识目标实现条件。虚线表示数学参照或题设样例关系，可用各自的 M 锚或样例 ID 解读。
[事实件](facts-and-boundaries.yaml) · [DOT 图](kernel-bit-rotation-sign-extension-paths.dot)

