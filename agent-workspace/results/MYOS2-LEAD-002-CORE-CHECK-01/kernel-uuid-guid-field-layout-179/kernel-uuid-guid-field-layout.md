---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: bounded_source_model_analysis
evidence_class: 固定源码、历史裁定与可复算例表
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
inputs_read:
- mykernel/include/linux/kernel/uuid.h
- mykernel/include/uapi/linux/uuid.h
- mykernel/include/linux/block/efi.h
- mykernel/block/efi.h
- mykernel/include/linux/fs/GPT.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-rotation178-reviewed-uuid179-five-batch-hold.md
- agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
status: final
open_questions:
- MyOS2:179:U179-01　实际活动头、GNU 形参与属性支持、工具链、ABI 和目标对象布局待证。
- MyOS2:179:U179-02　题外实参、真实调用、磁盘、固件与启动行为待证。
- 完整本地 P9 与实际项目运行为 NOT_RUN。
followup_id: CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179
role: 后台执行作者
conversation_display_name: MYOS2-A-X14-author179 标识符字段布局分析
author_task_id: 01a2685f-f88e-7f10-aaee-c57338b7867a
authored_by: MYOS2-LEAD-002-CODEX-EXEC-39
client_model: gpt-6.2-sol
client_reasoning_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
published_by: MYOS2-A-X14
publication_status: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
read_channel: 固定 Git 提交和 Blob 原字节、作者本人发起的只读 GitHub API G00、已归档的回读原件及本机固定规范。
input_identities:
  K:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/linux/kernel/uuid.h
    blob_short12: 6aec9e97cfe5
    physical_lines:
    - - 11
      - 11
    - - 15
      - 34
  U:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/uapi/linux/uuid.h
    blob_short12: d309523e70d6
    physical_lines:
    - - 13
      - 36
  F:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/linux/block/efi.h
    blob_short12: 9b04d6e4aa27
    physical_lines:
    - - 25
      - 25
    - - 61
      - 73
  P:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/block/efi.h
    blob_short12: 1b37e8e462de
    physical_lines:
    - - 20
      - 20
    - - 34
      - 36
    - - 43
      - 45
  G:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/linux/fs/GPT.h
    blob_short12: c06f8c9ab51a
    physical_lines:
    - - 16
      - 17
  T:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob_short12: 14802a5ae5f4
    physical_lines:
    - - 19
      - 27
  contract249:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
    blob_short12: 10e014e37363
    physical_lines:
    - - 1
      - 265
  review178:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
    blob_short12: 8653f1ffce60
    physical_lines:
    - - 1
      - 379
  checkpoint178:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-rotation178-reviewed-uuid179-five-batch-hold.md
    blob_short12: e082343da7dc
    physical_lines:
    - - 1
      - 115
  contract170:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
    blob_short12: 806c73640d6f
    physical_lines:
    - - 35
      - 52
  contract171:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
    blob_short12: b7fcb61c5c4a
    physical_lines:
    - - 35
      - 53
  contract178:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
    blob_short12: afef52b50ef5
    physical_lines:
    - - 1
      - 244
  fat38_evidence:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 44222d7c168a
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md
    blob_short12: ec6c84983d32
    physical_lines:
    - - 35
      - 47
  fat38_report:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 44222d7c168a
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
    blob_short12: 1776683c110b
    physical_lines:
    - - 33
      - 33
---

# UUID、GUID 与 EFI 分区类型的字段顺序

七个给定值的两路结果逐位相同。UUID 将前三个字段各按高字节在先排入数组，GUID 和 EFI 将这三段各按低字节在先排列，尾八字节均保留原序。按数学小端权重，C01 的 SYSTEM 两个半段分别等于 GPT 头的两项固定字面量，C02 的 BASIC_DATA 两个半段分别不同。

## 取值前提

以固定 `time@a039d9803ade` 的 K/U/F/P/G/T 原文为依据。M01 的每字节是 8 位，`int`、`unsigned int` 都是 32 位，`unsigned short` 是 16 位，`unsigned char` 是 8 位。A/B 非零例的 `a` 为无符号 32 位，`b/c` 为无符号 16 位并提升为仍非负的 `int`。B03 的无后缀零字面量均能由 `int` 表示。C 两个 `a` 的无后缀十六进制字面量均超出题设的 32 位 `int` 正范围，可由 `unsigned int` 表示，其余字面量可由 `int` 表示。源式从前三段右移或直接取值后与 `0xff` 按位与，尾八项按给定的一字节非负值直接进入元素。实参稳定且无副作用。T L19–27 给出候选无符号类型拼写。活动绑定见 U179-01。

## A　UUID 的分组和数组

K L15–19 宣告 `UUID_SIZE 16` 和 `uuid_t.b[UUID_SIZE]`。K L21–28 的完整定义中，E01 逐项支持下表的位次。K L30–34 给出形状和长度 `36`，末尾 NUL 不计。表内展示末两组分别携带 d0–d1 和 d2–d7，保留字段宽度与前导零。

| 字段 | 数组位置 | K 的右移位数 | U 和 F 各自的右移位数 |
| --- | --- | --- | --- |
| a，32 位 | 0、1、2、3 | 24、16、8、0 | 0、8、16、24 |
| b，16 位 | 4、5 | 8、0 | 0、8 |
| c，16 位 | 6、7 | 8、0 | 0、8 |
| d0…d7 | 8、9、10、11、12、13、14、15 | 逐项取原值 | 逐项取原值 |

右移 0 表示源码直接取字段值后掩码。A02 的 `a=81000081` 的首尾相等，中间也相等。完整复算仍按下标检验每个位置。

## B　字段内反转与兼容转交

U L15–17 给出 `guid_t.b[16]`（O03）。U 自身的 `GUID_INIT` 依 L19–26 展开（E02）。U L28–36 的 `uuid_le` 是 `guid_t` 的本地兼容类型别名。B01 走直接构造，B02 由 `UUID_LE` 经原序实参转交，B03 先由 `NULL_UUID_LE` 提供十一个零字面量，再经同一层转交到 `GUID_INIT`（E03、O04）。

令 B[i] = A[π(i)]，π = `[3,2,1,0,5,4,7,6,8,9,10,11,12,13,14,15]`。前 4、2、2 位各自反向，后八位固定。π 两次应用为恒等。A01/B01 的实际值差异下标是 0–7，A02/B02 只有 4、5。后一对 `a` 为回文排列且 `c` 的两个字节相等，所以这六个位置交换后保留原值。两对在 8–15 全同。B03 的全零数组是固定点。反解时先对 B 或 C 的数组套同一段内反转，再逐字段从高字节在先的位置合成 32/16/16 位值，并按原八个尾字节恢复标签。

## C　两项 EFI 固定元组和 GPT 整数对

P L34–36、L43–45 分别将 SYSTEM 与 BASIC_DATA 两组具体实参转交给 `EFI_GUID`（E05、E06）。其宏体在 F L67–73 自行按前三段低字节先放，再把具名可变形参 `d...` 带入尾八项（E04、O05）。布局与 U 的同型字段顺序相合，源码入口各有自己的宏体。P L20、F L25、K L11 的三个 include 原字面分别指向候选 F、K、U。F L65 把 `efi_guid_t` 声明为带 `__aligned(__alignof__(u32))` 的 `guid_t` 别名。这些行支持静态包含候选与对齐表达式，实际翻译单元和 ABI 待证。

对第 s 段（s 为 0 或 8），用 `Σ(i=0..7, b[s+i]×256^i)`。从原字段另算低段 `a + 2^32×b + 2^48×c` 和高段 `Σ(i=0..7, d[i]×256^i)`。G L16、L17 是各自独立的固定字面定义（O07）。比较按两段各自执行，C01 的四个方法值／参照关系及 C02 的两个不等式如下。

| 例 | 半段 | 位置加权 | 字段公式 | G 的固定字面量 | 与 G 比较 | 加权减公式 |
| --- | --- | --- | --- | --- | --- | --- |
| C01 | 低 | `11d2f81fc12a7328` | `11d2f81fc12a7328` | `0x11D2F81FC12A7328` | 相等 | 0 |
| C01 | 高 | `3bc93ec9a0004bba` | `3bc93ec9a0004bba` | `0x3BC93EC9A0004BBA` | 相等 | 0 |
| C02 | 低 | `4433b9e5ebd0a0a2` | `4433b9e5ebd0a0a2` | `0x11D2F81FC12A7328` | 不等 | 0 |
| C02 | 高 | `c79926b7b668c087` | `c79926b7b668c087` | `0x3BC93EC9A0004BBA` | 不等 | 0 |

再将每个半段按 `floor(n/256^i) mod 256` 取 i=0–7，以低段八值接高段八值，C01、C02 各恢复原 16 个下标值。这里的幂和权重是无损整数模型。第38批已记载旧 VFS 路径使用 G 的两个比较名，证据 L35–47 与正文 L33；本批范围从 P/F 的两个值出发，止于与 G 的定值比较。

## 七例逐值对照

| 例 | 入口 | 题给或源元组展示 | 源移位／掩码数组 | 定宽字符对重建 | 差异下标 | 反解展示 |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | UUID_INIT | `00112233-4455-6677-8899-aabbccddeeff` | `00 11 22 33 44 55 66 77 88 99 aa bb cc dd ee ff` | `00 11 22 33 44 55 66 77 88 99 aa bb cc dd ee ff` | [] | `00112233-4455-6677-8899-aabbccddeeff` |
| A02 | UUID_INIT | `81000081-1200-3434-00ff-102030405060` | `81 00 00 81 12 00 34 34 00 ff 10 20 30 40 50 60` | `81 00 00 81 12 00 34 34 00 ff 10 20 30 40 50 60` | [] | `81000081-1200-3434-00ff-102030405060` |
| B01 | GUID_INIT | `00112233-4455-6677-8899-aabbccddeeff` | `33 22 11 00 55 44 77 66 88 99 aa bb cc dd ee ff` | `33 22 11 00 55 44 77 66 88 99 aa bb cc dd ee ff` | [] | `00112233-4455-6677-8899-aabbccddeeff` |
| B02 | UUID_LE → GUID_INIT | `81000081-1200-3434-00ff-102030405060` | `81 00 00 81 00 12 34 34 00 ff 10 20 30 40 50 60` | `81 00 00 81 00 12 34 34 00 ff 10 20 30 40 50 60` | [] | `81000081-1200-3434-00ff-102030405060` |
| B03 | NULL_UUID_LE → UUID_LE → GUID_INIT | `00000000-0000-0000-0000-000000000000` | `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | [] | `00000000-0000-0000-0000-000000000000` |
| C01 | PARTITION_SYSTEM_GUID → EFI_GUID | `c12a7328-f81f-11d2-ba4b-00a0c93ec93b` | `28 73 2a c1 1f f8 d2 11 ba 4b 00 a0 c9 3e c9 3b` | `28 73 2a c1 1f f8 d2 11 ba 4b 00 a0 c9 3e c9 3b` | [] | `c12a7328-f81f-11d2-ba4b-00a0c93ec93b` |
| C02 | PARTITION_BASIC_DATA_GUID → EFI_GUID | `ebd0a0a2-b9e5-4433-87c0-68b6b72699c7` | `a2 a0 d0 eb e5 b9 33 44 87 c0 68 b6 b7 26 99 c7` | `a2 a0 d0 eb e5 b9 33 44 87 c0 68 b6 b7 26 99 c7` | [] | `ebd0a0a2-b9e5-4433-87c0-68b6b72699c7` |

第一路依据三份独立宏体的位移和掩码。第二路从原字段的定宽十六进制对重新切分，然后依字段顺序拼接。七行的每个字节差量均为零。事实件另存 C 的逐项权重、整数差量和两项布尔比较。

第178批已采纳 `PASS_BOUNDED_SOURCE_MODEL`、`PASS_PENDING_LOCAL`，D00 为空，见同次发表的主审 L54–84。其负值转换、负右移与活动工具链边界沿原条目。第179批自身的编译环境、实际对象布置、宿主端序、实际调用、磁盘和启动行为分别见 U179-01、U179-02。完整本地 P9 和项目运行均为 `NOT_RUN`。

署名　MYOS2-LEAD-002-CODEX-EXEC-39　·　2026-12-12　上海时间
