---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ELF-INFO-FIELDS-180
record_type: bounded_elf_field_evidence
evidence_class: 八个固定定义原窗、两法重算及两轮成品图逐字段回读
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-40
author_task_id: 01a26888-461a-78c2-95af-461bf6baf941
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
published_by: MYOS2-A-X14
publication_status: PENDING_PUBLICATION_AND_ACTUAL_G04
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
inputs_read:
- mykernel/include/uapi/linux/elf.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
- agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields-paths.dot
input_identities:
  H:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/uapi/linux/elf.h
    blob_short12: eff5e1ff56b8
    physical_lines:
    - - 1
      - 6
    - - 8
      - 23
    - - 119
      - 137
    - - 159
      - 210
  K:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/linux/kernel/types.h
    blob_short12: ef531baa8317
    physical_lines:
    - - 5
      - 8
    - - 101
      - 102
  T:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob_short12: 14802a5ae5f4
    physical_lines:
    - - 14
      - 14
    - - 26
      - 35
  contract:
    branch: agent/MYOS2-LEAD-002
    commit_short12: ee2b7f4f92fc
    path: agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md
    blob_short12: f1afed8f778e
    physical_lines:
    - - 1
      - 307
  review179:
    branch: agent/MYOS2-LEAD-002
    commit_short12: ee2b7f4f92fc
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
    blob_short12: 5b9b564cd19d
    physical_lines:
    - - 1
      - 267
  contract249:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
    blob_short12: 10e014e37363
    physical_lines:
    - - 171
      - 180
    - - 240
      - 249
  old_evidence:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 6ffe327fdab7
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md
    blob_short12: df6706d4fc55
    physical_lines:
    - - 1
      - 380
    - - 635
      - 770
  old_facts:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 6ffe327fdab7
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/facts-and-boundaries.yaml
    blob_short12: 1a1c36f5da48
    physical_lines:
    - - 1473
      - 1833
  old_dot:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 6ffe327fdab7
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout-paths.dot
    blob_short12: ed8070fd4438
    physical_lines:
    - - 217
      - 278
  new_facts:
    branch: 本批冻结候选，正式目标 claude/dazzling-cori-q0dnyt
    version: batch-180 author freeze
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/facts-and-boundaries.yaml
    blob_short12: 438d776d3f65
    sha256_short12: 875fd07e4862
    physical_lines:
    - - 556
      - 833
  new_dot:
    branch: 本批冻结候选，正式目标 claude/dazzling-cori-q0dnyt
    version: batch-180 author freeze
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields-paths.dot
    blob_short12: 9d6763e4ffed
    sha256_short12: 235259374ea5
    physical_lines:
    - - 191
      - 234
read_channel: 本人取固定 Git 提交与 Blob 原字节、只读 GitHub 首次 G00 原始回读及本机固定规范。
status: final
open_questions:
- 活动头、语言模式、位宽、工具链、ABI 及实际对象布局待证。
- 真实 ELF 对象、调用点、题外参数、文件读写及装载或重定位处理待证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
anchor_index:
  E01:
    object: H
    symbol: ELF_ST_BIND
    physical_lines:
    - - 132
      - 132
  E02:
    object: H
    symbol: ELF_ST_TYPE
    physical_lines:
    - - 133
      - 133
  E03:
    object: H
    symbol: ELF32_ST_BIND
    physical_lines:
    - - 134
      - 134
  E04:
    object: H
    symbol: ELF32_ST_TYPE
    physical_lines:
    - - 135
      - 135
  E05:
    object: H
    symbol: ELF64_ST_BIND
    physical_lines:
    - - 136
      - 136
  E06:
    object: H
    symbol: ELF64_ST_TYPE
    physical_lines:
    - - 137
      - 137
  E07:
    object: H
    symbol: ELF64_R_SYM
    physical_lines:
    - - 163
      - 163
  E08:
    object: H
    symbol: ELF64_R_TYPE
    physical_lines:
    - - 164
      - 164
  O01:
    object: H
    physical_lines:
    - - 1
      - 6
    - - 8
      - 23
    supports: 头守卫、包含拼写及 ELF64 基础别名
  O02:
    object: H
    physical_lines:
    - - 119
      - 130
    supports: 三个具名绑定号、七个具名符号类型号
  O03:
    object: H
    physical_lines:
    - - 192
      - 210
    supports: Elf32_Sym 注释块及 Elf64_Sym 声明，包括 unchar st_info
  O04:
    object: K
    physical_lines:
    - - 5
      - 8
    - - 101
      - 102
    supports: 非汇编守卫和 unchar 的 unsigned char 候选定义
  O05:
    object: T
    physical_lines:
    - - 14
      - 14
    - - 26
      - 35
    supports: 条件及候选 32 位 int、unsigned int 与 64 位 long long 拼写
  O06:
    object: H
    physical_lines:
    - - 159
      - 176
    supports: 注释的 ELF32 重定位宏及 Elf32_Rel，实际 Elf64_Rel 的 r_info 与 r_offset
  O07:
    object: H
    physical_lines:
    - - 178
      - 190
    supports: 注释的 Elf32_Rela，实际 Elf64_Rela 的 r_info、r_offset、r_addend
  G01:
    object: contract
    physical_lines:
    - - 208
      - 222
    supports: 题给稳定实参、整数模型、五个字节及数字键
  G02:
    object: contract
    physical_lines:
    - - 212
      - 212
    - - 224
      - 232
    supports: 题给五个 Rel/Rela 值、加数、定宽逆式和键比较范围
review_item: CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02
---

# ELF 字段证据

八个正式引文各取一个物理行。以下宏式的结论限定到该行的字面职责。参数和表达式类型还须合读相邻声明、候选 typedef 与合同模型。

## 八个固定定义窗

### E01　ELF_ST_BIND

H L132，SHA-256 短12 `88d7c5fbadd9`，36 字节、3 TAB、1 LF。右移四位。

[VERIFIED mykernel/include/uapi/linux/elf.h::ELF_ST_BIND]
```c
	#define ELF_ST_BIND(x)		((x) >> 4)
```

### E02　ELF_ST_TYPE

H L133，SHA-256 短12 `56f502f99cf7`，51 字节、3 TAB、1 LF。显式转为 unsigned int 后以 0xf 取低四位。

[VERIFIED mykernel/include/uapi/linux/elf.h::ELF_ST_TYPE]
```c
	#define ELF_ST_TYPE(x)		(((unsigned int)x) & 0xf)
```

### E03　ELF32_ST_BIND

H L134，SHA-256 短12 `754d41052fa4`，41 字节、2 TAB、1 LF。把实参转交通用绑定宏。

[VERIFIED mykernel/include/uapi/linux/elf.h::ELF32_ST_BIND]
```c
	#define ELF32_ST_BIND(x)	ELF_ST_BIND(x)
```

### E04　ELF32_ST_TYPE

H L135，SHA-256 短12 `c1d1aed2be72`，41 字节、2 TAB、1 LF。把实参转交通用类型宏。

[VERIFIED mykernel/include/uapi/linux/elf.h::ELF32_ST_TYPE]
```c
	#define ELF32_ST_TYPE(x)	ELF_ST_TYPE(x)
```

### E05　ELF64_ST_BIND

H L136，SHA-256 短12 `d69f9e384d58`，41 字节、2 TAB、1 LF。把实参转交通用绑定宏。

[VERIFIED mykernel/include/uapi/linux/elf.h::ELF64_ST_BIND]
```c
	#define ELF64_ST_BIND(x)	ELF_ST_BIND(x)
```

### E06　ELF64_ST_TYPE

H L137，SHA-256 短12 `8c82ac76b863`，41 字节、2 TAB、1 LF。把实参转交通用类型宏。

[VERIFIED mykernel/include/uapi/linux/elf.h::ELF64_ST_TYPE]
```c
	#define ELF64_ST_TYPE(x)	ELF_ST_TYPE(x)
```

### E07　ELF64_R_SYM

H L163，SHA-256 短12 `dbfc69dcb97b`，36 字节、2 TAB、1 LF。右移 32 位。

[VERIFIED mykernel/include/uapi/linux/elf.h::ELF64_R_SYM]
```c
	#define ELF64_R_SYM(i)	((i) >> 32)
```

### E08　ELF64_R_TYPE

H L164，SHA-256 短12 `c550fccfeb8e`，42 字节、2 TAB、1 LF。以 0xffffffff 取掩码选中的位。

[VERIFIED mykernel/include/uapi/linux/elf.h::ELF64_R_TYPE]
```c
	#define ELF64_R_TYPE(i)	((i)&0xffffffff)
```

依 E01 至 E08 连拼为 329 字节、8 LF、18 TAB，SHA-256 短12 `6545dc229b0d`。

## 普通定位和题给来源

| 锚 | 本件对象和行 | 支持范围 |
| --- | --- | --- |
| O01 | H L1–6、L8–23 | 头守卫、包含拼写及 ELF64 基础别名 |
| O02 | H L119–130 | 三个具名绑定号、七个具名符号类型号 |
| O03 | H L192–210 | Elf32_Sym 注释块及 Elf64_Sym 声明，包括 unchar st_info |
| O04 | K L5–8、L101–102 | 非汇编守卫和 unchar 的 unsigned char 候选定义 |
| O05 | T L14、L26–35 | 条件及候选 32 位 int、unsigned int 与 64 位 long long 拼写 |
| O06 | H L159–176 | 注释的 ELF32 重定位宏及 Elf32_Rel，实际 Elf64_Rel 的 r_info 与 r_offset |
| O07 | H L178–190 | 注释的 Elf32_Rela，实际 Elf64_Rela 的 r_info、r_offset、r_addend |
| G01 | contract L208–222 | 题给稳定实参、整数模型、五个字节及数字键 |
| G02 | contract L212、L224–232 | 题给五个 Rel/Rela 值、加数、定宽逆式和键比较范围 |

## 十例两路重算

st_info 的一路按定义内的右移和掩码，另一路从原拼写的两个字符独立转得两个数。r_info 的一路按两条定义逐位求值，另一路把题给十六进制拼写分成两个八字符组取数。两类分别按 `16×绑定号+符号类型号` 和 `索引×2^32+重定位类型号` 回拼。五键比较只以高半部和题给的五个定宽键参与。以下差量均按左栏减右栏。

| 例 | 题给键 | 原字节 | 源式 绑定／类型 | 字符法 | 源式减字符法 | 反拼／差 | 源码具名项 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A01 | `00000000` | `00` | 0／0 | 0／0 | 0／0 | `00`／0 | STB_LOCAL、STT_NOTYPE |
| A02 | `00000001` | `12` | 1／2 | 1／2 | 0／0 | `12`／0 | STB_GLOBAL、STT_FUNC |
| B01 | `00000002` | `21` | 2／1 | 2／1 | 0／0 | `21`／0 | STB_WEAK、STT_OBJECT |
| B02 | `00000007` | `26` | 2／6 | 2／6 | 0／0 | `26`／0 | STB_WEAK、STT_TLS |
| B03 | `80000001` | `f5` | 15／5 | 15／5 | 0／0 | `f5`／0 | 三项均不匹配、STT_COMMON |

| 例 | Rel／Rela 与题给加数 | 原 `r_info` | 源式 高／低 | 分组法 高／低 | 源式减分组法 | 反拼／差 | 高半部命中 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | `Elf64_Rel` | `0000000100000002` | `00000001`／`00000002` | `00000001`／`00000002` | 0／0 | `0000000100000002`／0 | A02 |
| C02 | `Elf64_Rela`／-3 | `0000000100000002` | `00000001`／`00000002` | `00000001`／`00000002` | 0／0 | `0000000100000002`／0 | A02 |
| C03 | `Elf64_Rela`／9 | `8000000180000000` | `80000001`／`80000000` | `80000001`／`80000000` | 0／0 | `8000000180000000`／0 | B03 |
| C04 | `Elf64_Rel` | `00000007ffffffff` | `00000007`／`ffffffff` | `00000007`／`ffffffff` | 0／0 | `00000007ffffffff`／0 | B02 |
| C05 | `Elf64_Rela`／0 | `0000000300000001` | `00000003`／`00000001` | `00000003`／`00000001` | 0／0 | `0000000300000001`／0 | 给定集合无匹配 |

## 179 证据件来源勘误

`CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02` 的原裁定见 `review179` L195–202。`contract249` L247、249 要求由证据件自己登记实际读取的两个图。旧证据件 L13–30 和 L50 起的来源表没有两个图的身份，L637 记有解析用途。本件来源头登记旧证据、旧事实表与旧 DOT 的稳定身份及实际取数范围。以下重新抽取四条旧边，逐字段和原图文本及旧证据所呈示的样本对比。勘误提交第 180 批独审，R179-02 仍开放。

## 179 冻结双图及四条旧边

- `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/facts-and-boundaries.yaml`，6ffe327fdab7，Blob `1a1c36f5da48`，L1473–1833。
- `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout-paths.dot`，6ffe327fdab7，Blob `ed8070fd4438`，L217–278。

两个载体分别解析。以节点 ID 和边 ID 逐项配对，节点比较标签和种类，边比较端点、种类、条件、值式和锚 ID。

```yaml
nodes:
  facts_count: 25
  dot_count: 25
  facts_unique_ids: 25
  dot_unique_ids: 25
  facts_duplicates: []
  dot_duplicates: []
  facts_only: []
  dot_only: []
  field_matches:
    label: 25
    kind: 25
  field_changes: {}
edges:
  facts_count: 33
  dot_count: 33
  facts_unique_ids: 33
  dot_unique_ids: 33
  facts_duplicates: []
  dot_duplicates: []
  facts_only: []
  dot_only: []
  field_matches:
    from: 33
    to: 33
    kind: 33
    condition: 33
    value: 33
    evidence: 33
  field_changes: {}
```

### `B03.null_to_uuid_le`

事实表 L1576–1583，DOT L248。旧证据件引用位于 L670。

```yaml
facts:
  id: B03.null_to_uuid_le
  from: U.NULL_UUID_LE
  to: U.UUID_LE
  kind: macro_argument_forwarding
  condition: B03
  value: (0x00000000,0x0000,0x0000,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00)
  evidence:
  - O04
dot:
  id: B03.null_to_uuid_le
  kind: macro_argument_forwarding
  condition: B03
  value: (0x00000000,0x0000,0x0000,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00)
  evidence:
  - O04
  from: U.NULL_UUID_LE
  to: U.UUID_LE
field_differences: {}
```

### `B.uuid_le_to_guid_init`

事实表 L1584–1591，DOT L249。旧证据件引用位于 L695。

```yaml
facts:
  id: B.uuid_le_to_guid_init
  from: U.UUID_LE
  to: U.GUID_INIT
  kind: macro_argument_forwarding
  condition: B02 或 B03
  value: (a,b,c,d0,d1,d2,d3,d4,d5,d6,d7)
  evidence:
  - E03
dot:
  id: B.uuid_le_to_guid_init
  kind: macro_argument_forwarding
  condition: B02 或 B03
  value: (a,b,c,d0,d1,d2,d3,d4,d5,d6,d7)
  evidence:
  - E03
  from: U.UUID_LE
  to: U.GUID_INIT
field_differences: {}
```

### `C01.low.comparison`

事实表 L1742–1750，DOT L267。旧证据件引用位于 L720。

```yaml
facts:
  id: C01.low.comparison
  from: C01.low.decode
  to: C01.low.compare
  kind: math_value_comparison
  condition: C01
  value: (0x11d2f81fc12a7328 == 0x11D2F81FC12A7328) = true
  evidence:
  - E04
  - O07
dot:
  id: C01.low.comparison
  kind: math_value_comparison
  condition: C01
  value: (0x11d2f81fc12a7328 == 0x11D2F81FC12A7328) = true
  evidence:
  - E04
  - O07
  from: C01.low.decode
  to: C01.low.compare
field_differences: {}
```

### `C02.high.comparison`

事实表 L1817–1825，DOT L276。旧证据件引用位于 L747。

```yaml
facts:
  id: C02.high.comparison
  from: C02.high.decode
  to: C02.high.compare
  kind: math_value_comparison
  condition: C02
  value: (0xc79926b7b668c087 == 0x3BC93EC9A0004BBA) = false
  evidence:
  - E04
  - O07
dot:
  id: C02.high.comparison
  kind: math_value_comparison
  condition: C02
  value: (0xc79926b7b668c087 == 0x3BC93EC9A0004BBA) = false
  evidence:
  - E04
  - O07
  from: C02.high.decode
  to: C02.high.compare
field_differences: {}
```

## 180 冻结双图及三条取数示例

- `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/facts-and-boundaries.yaml`，batch-180 author freeze，Blob `438d776d3f65`，SHA-256 短12 `875fd07e4862`，L556–833。
- `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields-paths.dot`，batch-180 author freeze，Blob `9d6763e4ffed`，SHA-256 短12 `235259374ea5`，L191–234。

两个载体分别解析。以节点 ID 和边 ID 逐项配对，节点比较标签和种类，边比较端点、种类、条件、值式和锚 ID。

```yaml
nodes:
  facts_count: 17
  dot_count: 17
  facts_unique_ids: 17
  dot_unique_ids: 17
  facts_duplicates: []
  dot_duplicates: []
  facts_only: []
  dot_only: []
  field_matches:
    label: 17
    kind: 17
  field_changes: {}
edges:
  facts_count: 23
  dot_count: 23
  facts_unique_ids: 23
  dot_unique_ids: 23
  facts_duplicates: []
  dot_duplicates: []
  facts_only: []
  dot_only: []
  field_matches:
    from: 23
    to: 23
    kind: 23
    condition: 23
    value: 23
    evidence: 23
  field_changes: {}
```

### `B.ELF32_ST_BIND.forward`

事实表 L640–647，DOT L214。

```yaml
facts:
  id: B.ELF32_ST_BIND.forward
  from: H.ELF32_ST_BIND
  to: H.ELF_ST_BIND
  kind: source_macro_forwarding
  condition: B01、B02 或 B03
  value: ELF_ST_BIND(x)，沿用原实参 x
  evidence:
  - E03
dot:
  id: B.ELF32_ST_BIND.forward
  kind: source_macro_forwarding
  condition: B01、B02 或 B03
  value: ELF_ST_BIND(x)，沿用原实参 x
  evidence:
  - E03
  from: H.ELF32_ST_BIND
  to: H.ELF_ST_BIND
field_differences: {}
```

### `C.rela.info_source`

事实表 L733–743，DOT L224。

```yaml
facts:
  id: C.rela.info_source
  from: H.Elf64_Rela.r_info
  to: C.r_info
  kind: source_member_value
  condition: C02、C03 或 C05
  value: 'C02: 0x0000000100000002；C03: 0x8000000180000000；C05: 0x0000000300000001'
  evidence:
  - O01
  - O05
  - O07
  - G02
dot:
  id: C.rela.info_source
  kind: source_member_value
  condition: C02、C03 或 C05
  value: 'C02: 0x0000000100000002；C03: 0x8000000180000000；C05: 0x0000000300000001'
  evidence:
  - O01
  - O05
  - O07
  - G02
  from: H.Elf64_Rela.r_info
  to: C.r_info
field_differences: {}
```

### `C05.key_compare`

事实表 L824–833，DOT L233。

```yaml
facts:
  id: C05.key_compare
  from: C.symbol_index
  to: C.no_match
  kind: math_key_equality
  condition: C05 的高半部，逐个比较五键
  value: 0x00000003 ∉ {0x00000000, 0x00000001, 0x00000002, 0x00000007, 0x80000001}
  evidence:
  - E07
  - G01
  - G02
dot:
  id: C05.key_compare
  kind: math_key_equality
  condition: C05 的高半部，逐个比较五键
  value: 0x00000003 ∉ {0x00000000, 0x00000001, 0x00000002, 0x00000007, 0x80000001}
  evidence:
  - E07
  - G01
  - G02
  from: C.symbol_index
  to: C.no_match
field_differences: {}
```

两份 180 图的仓内目标路径与冻结候选 Blob 均见本件来源头。正式发表后使用实际执行提交逐件回读。以上图核比仅为文本和属性。Graphviz、完整本地 P9 和项目运行为 `NOT_RUN`。
