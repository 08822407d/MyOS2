---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: bounded_swab_typed_model_report_172
evidence_class: TYPED_SOURCE_MODEL_AND_TWO_DOCUMENTATION_APPENDICES
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-01'
base_snapshot: time（分支名）
inputs_read:
- mykernel/include/uapi/linux/swab.h
- mykernel/include/linux/kernel/swab.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md
- agent-workspace/conventions.md
- mykernel/include/linux/kernel/asm-generic/unaligned.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/lib/digit/hexdump.c
- mykernel/lib/printf/vsprintf.c
- mykernel/include/linux/kernel/hex.h
- mykernel/include/linux/kernel/ctype.h
- mykernel/lib/ctype.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
status: final
open_questions: []
followup_id: CORE-KERNEL-SWAB-TYPED-OBJECTS-172
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
published_by: MYOS2-A-X14
model_client_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
phase: 2
source_pin_short12: a039d9803ade
date_timezone: Asia/Shanghai
corrections_170:
  qualified_id: CORE-KERNEL-BYTEORDER-24-48-170::R170-01
  mainline_close: PENDING
  author_state: TWO_FINAL_LISTS_READY_FOR_MAINLINE_REVIEW
  machine_entry: facts-and-boundaries.yaml#/corrections_170/input_list_patches
---

# 第172批 · 类型对象上的读取、原位交换和遍历

五个 p 接口各自返回指定元素的排列值。五行原位例各有两次赋值，末态恢复初始数组。四个数组场景合计赋值六个元素，零词数场景没有进入循环。[242 合同](https://github.com/08822407d/MyOS2/blob/1c25020322d1/agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md)

## corrections_170

`CORE-KERNEL-BYTEORDER-24-48-170::R170-01` 仅余 170 主文与证据各自的来源清单。171 主线已接收其他元数据补项、逐件消费目录和 G00 来源。以下以新增字段替代 171 补录的两个 `inputs_read`，旧文件和旧补录由固定 Blob 查回。`mainline_close=PENDING`。[171 主审与独审](https://github.com/08822407d/MyOS2/blob/1c25020322d1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md)

### 170 主文来源清单

原件为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md`，固定 `exec@2779a273de6a`，Blob `1af874337ff3`。原件开头是 Markdown 标题，原头没有 inputs_read。171 补录固定 `exec@49d0d76e3c26` 的 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml`，Blob `edb863c0902c`。

| 171 原字段 | 原行 | 定位 |
| --- | --- | --- |
| `corrections_170.file_metadata_appendix[1].appended_metadata_fields.inputs_read` | 6831–6842 | P04 |
| `corrections_170.file_metadata_appendix[1].portable_metadata.inputs_read` | 6855–6866 | P05 |

保留 11 项，追加 5 项，去重后 16 项。删除 0 项，合并去重移除 0 项。新增的 appended_metadata_fields.inputs_read 与 portable_metadata.inputs_read 均对应下表的完整序列。

| 次序 | 完整仓库路径 | 来源状态 |
| --- | --- | --- |
| 1 | `agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md` | 171 已列 |
| 2 | `mykernel/include/linux/kernel/asm-generic/unaligned.h` | 171 已列 |
| 3 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md` | 171 已列 |
| 4 | `mykernel/lib/digit/hexdump.c` | 171 已列 |
| 5 | `mykernel/lib/printf/vsprintf.c` | 171 已列 |
| 6 | `mykernel/include/linux/kernel/hex.h` | 171 已列 |
| 7 | `mykernel/include/linux/kernel/ctype.h` | 171 已列 |
| 8 | `mykernel/lib/ctype.c` | 171 已列 |
| 9 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md` | 171 已列 |
| 10 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` | 171 已列 |
| 11 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot` | 171 已列 |
| 12 | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md` | 本批补入 |
| 13 | `mykernel/include/linux/kernel/types.h` | 本批补入 |
| 14 | `mykernel/include/uapi/linux/types.h` | 本批补入 |
| 15 | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | 本批补入 |
| 16 | `mykernel/include/uapi/asm-generic/int-ll64.h` | 本批补入 |

| 补入路径 | 固定来源与 Blob | 固定源行 | 本批定位 |
| --- | --- | --- | --- |
| `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md` | `lead@364941dd8452` `fbd027ce2a66` | 29–45 | P01 / P10 |
| `mykernel/include/linux/kernel/types.h` | `time@a039d9803ade` `ef531baa8317` | 1–8 | P02 / O30 |
| `mykernel/include/uapi/linux/types.h` | `time@a039d9803ade` `a4b78ee2a072` | 1–8 | P02 / O31 |
| `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | `time@a039d9803ade` `101d49bbd30f` | 8–21 | P02 / O32 |
| `mykernel/include/uapi/asm-generic/int-ll64.h` | `time@a039d9803ade` `14802a5ae5f4` | 20–35 | P02 / O33 |

完整补录入口 `facts-and-boundaries.yaml#/corrections_170/input_list_patches/REPORT170/portable_metadata`。延期中的两份同序清单见 `deferred-findings.yaml#/corrections_170/input_list_patches/REPORT170`。

### 170 证据来源清单

原件为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md`，固定 `exec@2779a273de6a`，Blob `50cfa2b6bf1a`。原件开头是 Markdown 标题，原头没有 inputs_read。171 补录固定 `exec@49d0d76e3c26` 的 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml`，Blob `edb863c0902c`。

| 171 原字段 | 原行 | 定位 |
| --- | --- | --- |
| `corrections_170.file_metadata_appendix[5].appended_metadata_fields.inputs_read` | 7310–7327 | P06 |
| `corrections_170.file_metadata_appendix[5].portable_metadata.inputs_read` | 7340–7357 | P07 |

保留 17 项，追加 1 项，去重后 18 项。删除 0 项，合并去重移除 0 项。新增的 appended_metadata_fields.inputs_read 与 portable_metadata.inputs_read 均对应下表的完整序列。

| 次序 | 完整仓库路径 | 来源状态 |
| --- | --- | --- |
| 1 | `agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md` | 171 已列 |
| 2 | `mykernel/include/linux/kernel/asm-generic/unaligned.h` | 171 已列 |
| 3 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md` | 171 已列 |
| 4 | `mykernel/lib/digit/hexdump.c` | 171 已列 |
| 5 | `mykernel/lib/printf/vsprintf.c` | 171 已列 |
| 6 | `mykernel/include/linux/kernel/hex.h` | 171 已列 |
| 7 | `mykernel/include/linux/kernel/ctype.h` | 171 已列 |
| 8 | `mykernel/lib/ctype.c` | 171 已列 |
| 9 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md` | 171 已列 |
| 10 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` | 171 已列 |
| 11 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot` | 171 已列 |
| 12 | `mykernel/include/linux/kernel/types.h` | 171 已列 |
| 13 | `mykernel/include/uapi/linux/types.h` | 171 已列 |
| 14 | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | 171 已列 |
| 15 | `mykernel/include/uapi/asm-generic/int-ll64.h` | 171 已列 |
| 16 | `mykernel/scripts/options_flags.cmake` | 171 已列 |
| 17 | `mykernel/debug/panic.c` | 171 已列 |
| 18 | `agent-workspace/conventions.md` | 本批补入 |

| 补入路径 | 固定来源与 Blob | 固定源行 | 本批定位 |
| --- | --- | --- | --- |
| `agent-workspace/conventions.md` | `master@e8e60cd19540` `ca21465d1319` | 6–6 | P03 / O34 |

完整补录入口 `facts-and-boundaries.yaml#/corrections_170/input_list_patches/EVIDENCE170/portable_metadata`。延期中的两份同序清单见 `deferred-findings.yaml#/corrections_170/input_list_patches/EVIDENCE170`。

170 主文 L9 直接引用 169 主审，L65 引用类型候选链的 O15–O18。170 证据 O19 在 L437–445 引用直接 master 的公约 L6。本席将旧 13 个正式窗和 53 个普通定位逐段与旧 YAML、旧证据围栏和固定 Git 比对。66 段去重得到 16 个直接引用源，原证据清单仅漏公约；补录后 16 个都在。另两项保留的是 240 合同和 169 MANIFEST，作为上下文入口。旧证据的段号、Blob、源行与旧证据行在 `old_locator_coverage` 可逐项查回。

## 给定选择及共用值路线

各行单独使用存活、自然对齐、已初始化且类型正确的数组。入口仅以数组标识和元素下标表示。字节为 8 位，字宽的无符号类型按 GIVEN，计数为 32 位 `unsigned int`。O30–O33 是源中的候选类型链，实际 include 和 typedef 由后一阶段证明。

`p`、`s` 的公开名在 O01 是宏别名。均选无对应架构替代的分支，整字外层选无 builtin，各标量宏选普通函数，64 位标量函数选通用整字路线。O15–O24 记录这些守卫以及其余源码分支，实际预处理选择保持待证。数值字节位置 0 是最低有效字节。反序送位置 `i` 到 `n−1−i`，HW 和 HB 送位置 `i` 分别到 `i xor 2` 和 `i xor 1`。位置表示描述整数，主机内存字节序未作为 GIVEN。O25–O29 给出掩码和移位的完整表达式。

| 规则 | 公开读 | 公开原位 | 标量宏 | 普通函数 | 通用排列 | 数值字节下标 |
| --- | --- | --- | --- | --- | --- | --- |
| R16 | `swab16p` | `swab16s` | `__swab16` | `__fswab16` | `___constant_swab16` | 0→1，1→0 |
| R32 | `swab32p` | `swab32s` | `__swab32` | `__fswab32` | `___constant_swab32` | 0→3，1→2，2→1，3→0 |
| R64 | `swab64p` | `swab64s` | `__swab64` | `__fswab64` | `___constant_swab64` | 0→7，1→6，2→5，3→4，4→3，5→2，6→1，7→0 |
| HW | `swahw32p` | `swahw32s` | `__swahw32` | `__fswahw32` | `___constant_swahw32` | 0→2，1→3，2→0，3→1 |
| HB | `swahb32p` | `swahb32s` | `__swahb32` | `__fswahb32` | `___constant_swahb32` | 0→1，1→0，2→3，3→2 |

## 五行类型化读取

各 P 行先以元素下标 1进入相应 p 接口。签名接收 `const __uN *` 并返回相应宽度的值。给定分支的 `*p` 提供一次元素取值，普通标量函数由值参数取得该值。通用宏中的各项消费该值，外层按值返回。因此下表给出源元素的数值排列和返回时的全数组。O02–O06 与 F01–F05。

| 行 | 初始全数组 | get 返回 | get 后全数组 | 字节去向 |
| --- | --- | --- | --- | --- |
| P16 | `1111 1280 cdef` | `8012` | `1111 1280 cdef` | `0→1 80`，`1→0 12` |
| P32 | `11111111 1234a0b1 cdefcdef` | `b1a03412` | `11111111 1234a0b1 cdefcdef` | `0→3 b1`，`1→2 a0`，`2→1 34`，`3→0 12` |
| P64 | `1111111111111111 0180abcd3456ef09 cdefcdefcdefcdef` | `09ef5634cdab8001` | `1111111111111111 0180abcd3456ef09 cdefcdefcdefcdef` | `0→7 09`，`1→6 ef`，`2→5 56`，`3→4 34`，`4→3 cd`，`5→2 ab`，`6→1 80`，`7→0 01` |
| PHW | `11111111 1234a0b1 cdefcdef` | `a0b11234` | `11111111 1234a0b1 cdefcdef` | `0→2 b1`，`1→3 a0`，`2→0 34`，`3→1 12` |
| PHB | `11111111 1234a0b1 cdefcdef` | `3412b1a0` | `11111111 1234a0b1 cdefcdef` | `0→1 b1`，`1→0 a0`，`2→3 34`，`3→2 12` |

## 五行原位赋值

每一行的 getter 完成后，以相同下标两次调用 s。源码是 `*p = __…p(p);`，内层 p 返回是右式，左式指定该元素，真正的对象写入发生在这条赋值。s 的参数为 `__uN *`，返回类型为 void。P 行的局部访问下标保持 1，首轮的值由不同排列得到。P32、PHW、PHB 对同一初值分别赋 `b1a03412`、`a0b11234`、`3412b1a0`。各规则应用两次均恢复本行原值。两端元素保持其原值。F06–F10 与 O07–O11。

| 行 | 第几次 s | 元素 | 内部 p 返回 | 本次赋值 | 赋值前全数组 | 赋值后全数组 |
| --- | --- | --- | --- | --- | --- | --- |
| P16 | 1 | 1 | `8012` | `1280 → 8012` | `1111 1280 cdef` | `1111 8012 cdef` |
| P16 | 2 | 1 | `1280` | `8012 → 1280` | `1111 8012 cdef` | `1111 1280 cdef` |
| P32 | 1 | 1 | `b1a03412` | `1234a0b1 → b1a03412` | `11111111 1234a0b1 cdefcdef` | `11111111 b1a03412 cdefcdef` |
| P32 | 2 | 1 | `1234a0b1` | `b1a03412 → 1234a0b1` | `11111111 b1a03412 cdefcdef` | `11111111 1234a0b1 cdefcdef` |
| P64 | 1 | 1 | `09ef5634cdab8001` | `0180abcd3456ef09 → 09ef5634cdab8001` | `1111111111111111 0180abcd3456ef09 cdefcdefcdefcdef` | `1111111111111111 09ef5634cdab8001 cdefcdefcdefcdef` |
| P64 | 2 | 1 | `0180abcd3456ef09` | `09ef5634cdab8001 → 0180abcd3456ef09` | `1111111111111111 09ef5634cdab8001 cdefcdefcdefcdef` | `1111111111111111 0180abcd3456ef09 cdefcdefcdefcdef` |
| PHW | 1 | 1 | `a0b11234` | `1234a0b1 → a0b11234` | `11111111 1234a0b1 cdefcdef` | `11111111 a0b11234 cdefcdef` |
| PHW | 2 | 1 | `1234a0b1` | `a0b11234 → 1234a0b1` | `11111111 a0b11234 cdefcdef` | `11111111 1234a0b1 cdefcdef` |
| PHB | 1 | 1 | `3412b1a0` | `1234a0b1 → 3412b1a0` | `11111111 1234a0b1 cdefcdef` | `11111111 3412b1a0 cdefcdef` |
| PHB | 2 | 1 | `1234a0b1` | `3412b1a0 → 1234a0b1` | `11111111 3412b1a0 cdefcdef` | `11111111 1234a0b1 cdefcdef` |

## 四行数组遍历

`while (words--)` 用旧值判断，同时在局部 `unsigned int` 上执行一次后缀自减。旧值非零时以当前 `buf` 进入相应 s，调用结束再执行 `buf++`，下标加一。旧值为零时判断为假，自减结果在 32 位无符号类型中为十进制 4294967295（`ffffffff`）。这仍是局部计数。调用者可观察数组赋值，传入指针和词数按值进入函数。A0 不进循环。A3 最后一次递进得到数组尾后的下标 4，该末态只作下标记录，最终假条件所有动作只涉及局部词数。F11–F13 与 O12–O14。

| 行 | 初态全数组 | 入口下标 | 词数 | 经历赋值的下标 | 两端元素 | 最终全数组 | 局部末下标 | 局部末 words |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A0 | `0f0f 8001 1234 fefe` | 1 | 0 | 空 | `0 0f0f → 0f0f 保留` / `3 fefe → fefe 保留` | `0f0f 8001 1234 fefe` | 1 | `ffffffff` |
| A1 | `0f0f 8001 1234 fefe` | 2 | 1 | 2 | `0 0f0f → 0f0f 保留` / `3 fefe → fefe 保留` | `0f0f 8001 3412 fefe` | 3 | `ffffffff` |
| A2 | `01020304 80000001 aabbccdd 55667788` | 1 | 2 | 1，2 | `0 01020304 → 01020304 保留` / `3 55667788 → 55667788 保留` | `01020304 01000080 ddccbbaa 55667788` | 3 | `ffffffff` |
| A3 | `1111111111111111 0123456789abcdef ff00000000000080 1000200030004000` | 1 | 3 | 1，2，3 | `0 1111111111111111 → 1111111111111111 保留` / `3 1000200030004000 → 0040003000200010 赋值` | `1111111111111111 efcdab8967452301 80000000000000ff 0040003000200010` | 4 | `ffffffff` |

| 行 | 条件序号 | 旧 words | 新 words | 新值十六进制 | 条件 | 访问下标 | 旧元素 → 新元素 | 局部 buf 前 → 后 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A0 | 1 | 0 | 4294967295 | `ffffffff` | 假 | — | — | `1 → 1` |
| A1 | 1 | 1 | 0 | `00000000` | 真 | 2 | `1234 → 3412` | `2 → 3` |
| A1 | 2 | 0 | 4294967295 | `ffffffff` | 假 | — | — | `3 → 3` |
| A2 | 1 | 2 | 1 | `00000001` | 真 | 1 | `80000001 → 01000080` | `1 → 2` |
| A2 | 2 | 1 | 0 | `00000000` | 真 | 2 | `aabbccdd → ddccbbaa` | `2 → 3` |
| A2 | 3 | 0 | 4294967295 | `ffffffff` | 假 | — | — | `3 → 3` |
| A3 | 1 | 3 | 2 | `00000002` | 真 | 1 | `0123456789abcdef → efcdab8967452301` | `1 → 2` |
| A3 | 2 | 2 | 1 | `00000001` | 真 | 2 | `ff00000000000080 → 80000000000000ff` | `2 → 3` |
| A3 | 3 | 1 | 0 | `00000000` | 真 | 3 | `1000200030004000 → 0040003000200010` | `3 → 4` |
| A3 | 4 | 0 | 4294967295 | `ffffffff` | 假 | — | — | `4 → 4` |

## 结果消费

九行在给定分支下合计 21 次元素取值、16 次实际赋值、10 次循环条件和 6 次局部指针推进。图和 facts 共 92 个节点、133 条边。按 guard 查看别名、宏展开、委托、调用返回、实际赋值和推进，再用案例 ID 获得对应数组与事件。这些是 C 源模型计数。活动类型、编译条件、目标机器物理加载或存储次数与实机行为留在延期记录。完整本地 P9 为 `NOT_RUN`。
