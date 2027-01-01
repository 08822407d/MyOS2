---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188
record_type: ata_capacity_source_evidence
evidence_class: P2 原字节窗口与两载体独立解析
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-48
author_task_id: 01a269f9-12ad-77a1-a5f2-760fbd8f70ce
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING
publication_exec_commit: PENDING_AT_FREEZE
author_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_lead_short12: 831878d0be43
exec_parent_short12: c7ec472fb901
status: final
inputs_read: [agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md, mykernel/include/linux/drivers/ata.h, mykernel/drivers/ata/libata-core.c,
  agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml, agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/kernel-ata-identify-capacity-paths.dot]
input_identities:
  I258:
    path: agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md
    version: 831878d0be43
    commit_short12: 831878d0be43
    blob_short12: fe76ea68b23b
    sha256_short12: 414671a75c22
    bytes: 35453
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    use: 正式窗口的题定锚点、断言及图核查
    use_lines:
    - - 213
      - 227
    - - 233
      - 244
  A:
    path: mykernel/include/linux/drivers/ata.h
    version: a039d9803ade
    commit_short12: a039d9803ade
    blob_short12: 3914125da6b4
    sha256_short12: 5a395f378934
    bytes: 35708
    identity:
    - line: 39
      text: ATA_ID_WORDS
    - line: 51
      text: ATA_ID_CAPABILITY
    - line: 54
      text: ATA_ID_FIELD_VALID
    - line: 74
      text: ATA_ID_COMMAND_SET_2
    - line: 82
      text: ATA_ID_LBA_CAPACITY_2
    - line: 558
      text: ata_id_has_lba
    - line: 575
      text: ata_id_u32
    - line: 579
      text: ata_id_u64
    - line: 686
      text: ata_id_has_lba48
    - line: 939
      text: ata_id_current_chs_valid
    use: 能力宏、容量宏、CHS 谓词及字下标
    use_lines:
    - - 39
      - 82
    - - 558
      - 558
    - - 575
      - 584
    - - 686
      - 692
    - - 939
      - 948
  C:
    path: mykernel/drivers/ata/libata-core.c
    version: a039d9803ade
    commit_short12: a039d9803ade
    blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    identity:
    - line: 66
      text: ata_id_n_sectors
    - line: 220
      text: ata_dev_configure
    use: 容量返回式和设备字段写入
    use_lines:
    - - 66
      - 81
    - - 220
      - 225
    - - 291
      - 299
    - - 333
      - 333
  Facts188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 371fd1e7ff5f
    sha256_short12: 1a6b548308fe
    bytes: 28395
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    use: 冻结 YAML 图的节点、边及两条摘录
    use_lines:
    - [786, 836]
    - [838, 1037]
  Dot188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/kernel-ata-identify-capacity-paths.dot
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 43454497be17
    sha256_short12: 432f8c816658
    bytes: 9844
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    use: 冻结 DOT 图的节点、边及两条摘录
    use_lines:
    - [45, 61]
    - [62, 86]
open_questions: [R187-01 的两张补正表已提交作者自检，待本批独审分别判定。, 'MyOS2:188:U188-01，活动头文件、有效整数环境及编译链接证据待取。', 'MyOS2:188:U188-02，实参识别字及设备字段两次写入的运行观察待取。']
windows_count: 9
quoted_source_pin_short12: a039d9803ade
---

# 容量路径的源码证据

## 九个正式窗口

各窗给出定义体的原物理行与可从该窗核回的局部断言。字下标取 ATA 头中的标识定义。 [识别字下标](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39-L82)

### E01

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_lba]
```c
	#define ata_id_has_lba(id)		((id)[ATA_ID_CAPABILITY] & (1 << 9))
```

字 49 的第 9 位给出 LBA 分流条件。

[L558](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L558) · 原窗字节／TAB／LF 66/3/1 · SHA-256 短 12 `47f6df956cfb`

### E02

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_lba48]
```c
		if ((id[ATA_ID_COMMAND_SET_2] & 0xC000) != 0x4000)
			return false;
		if (!ata_id_u64(id, ATA_ID_LBA_CAPACITY_2))
			return false;
		return id[ATA_ID_COMMAND_SET_2] & (1 << 10);
```

字 83 高两位先验证为 01，再合成四字检验非零，最后才检查该字第 10 位。

[L687–691](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691) · 原窗字节／TAB／LF 180/12/5 · SHA-256 短 12 `2ba78aa07c7d`

### E03

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_u32]
```c
	#define ata_id_u32(id,n) (					\
				((u32) (id)[(n) + 1] << 16) |	\
				((u32) (id)[(n)])				\
			)
```

两字先转为 u32，高下标字左移 16 位，与低下标字作按位或。

[L575–578](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L575-L578) · 原窗字节／TAB／LF 102/22/4 · SHA-256 短 12 `9cce2c2952f6`

### E04

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_u64]
```c
				((u64) (id)[(n) + 3] << 48) |	\
				((u64) (id)[(n) + 2] << 32) |	\
				((u64) (id)[(n) + 1] << 16) |	\
				((u64) (id)[(n) + 0])			\
```

四字先转为 u64，下标从 n+3 至 n+0 分别贡献位 48、32、16、0 开始的段。

[L580–583](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L580-L583) · 原窗字节／TAB／LF 138/22/4 · SHA-256 短 12 `8374c905bad5`

### E05

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_current_chs_valid]
```c
		return (id[ATA_ID_FIELD_VALID] & 1) &&	/* Current translation valid */
				id[ATA_ID_CUR_CYLS] &&			/* cylinders in current translation */
				id[ATA_ID_CUR_HEADS] &&			/* heads in current translation */
				id[ATA_ID_CUR_HEADS] <= 16 &&
				id[ATA_ID_CUR_SECTORS];			/* sectors in current translation */
```

当前 CHS 依次要求有效位、柱面非零、磁头非零、磁头至多 16、每道扇区非零。

[L943–947](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L943-L947) · 原窗字节／TAB／LF 307/28/5 · SHA-256 短 12 `2b0255febd66`

### E06

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_id_n_sectors]
```c
	if (ata_id_has_lba(id)) {
		if (ata_id_has_lba48(id))
			return ata_id_u64(id, ATA_ID_LBA_CAPACITY_2);
		else
			return ata_id_u32(id, ATA_ID_LBA_CAPACITY);
```

进入 LBA 分支后，仅在 LBA48 谓词为真时以四字取值，否则以两字取值。

[L68–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L68-L72) · 原窗字节／TAB／LF 158/11/5 · SHA-256 短 12 `009cb69af3e7`

### E07

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_id_n_sectors]
```c
			return id[ATA_ID_CUR_CYLS] * id[ATA_ID_CUR_HEADS] *
				   id[ATA_ID_CUR_SECTORS];
		else
			return id[ATA_ID_CYLS] * id[ATA_ID_HEADS] *
				   id[ATA_ID_SECTORS];
```

两个返回式分别使用当前和默认的柱面数、磁头数、每道扇区数。

[L75–79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L75-L79) · 原窗字节／TAB／LF 167/16/5 · SHA-256 短 12 `c88bcdc21f6f`

### E08

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_dev_configure]
```c
	dev->n_sectors		= 0;
```

此处将设备的 n_sectors 赋值为零。

[L295](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L295) · 原窗字节／TAB／LF 22/3/1 · SHA-256 短 12 `049d05b46b3d`

### E09

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_dev_configure]
```c
		dev->n_sectors = ata_id_n_sectors(id);
```

此处调用容量函数并把结果赋给同一 n_sectors 字段。

[L333](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L333) · 原窗字节／TAB／LF 41/2/1 · SHA-256 短 12 `f8ffcf76d2ff`

## 双图实物取数

| 载体 | 路径 | 版本 | Git Blob 短 12 | SHA-256 短 12 | 字节 | 身份行 | 节点 | 边 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| YAML | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml` | `FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION` | `371fd1e7ff5f` | `1a6b548308fe` | 28395 | L3 | [L786–836](facts-and-boundaries.yaml#L786-L836) | [L838–1037](facts-and-boundaries.yaml#L838-L1037) |
| DOT | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/kernel-ata-identify-capacity-paths.dot` | `FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION` | `43454497be17` | `432f8c816658` | 9844 | L3 | [L45–61](kernel-ata-identify-capacity-paths.dot#L45-L61) | [L62–86](kernel-ata-identify-capacity-paths.dot#L62-L86) |

| 记录 | 每份条数 | 每份字段数 | 两侧差异 |
| --- | --- | --- | --- |
| nodes | 17 | 51 | 0 |
| edges | 25 | 200 | 0 |

两边单独解析。重复 ID、无端点、未解证据键和按 ID 比对的字段差异均为零。以下两条边来自相同 ID 的实际字段，案集合按原顺序。Graphviz 为 `NOT_RUN`。

| 边 ID | YAML 原行 | DOT 原行 | 端点 | 类型 | 条件 | 值表达式 | 案集合 | 证据键 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `word83_valid.false` | [L878–885](facts-and-boundaries.yaml#L878-L885) | [L67](kernel-ata-identify-capacity-paths.dot#L67) | `drivers.ata.word83_valid` → `drivers.ata.lba2` | source_branch | 假 · id[83] 的高两位为 01 | `(id[83] & 0xC000) == 0x4000` | A02 | A、E02、E06 |
| `current_heads_limit.false` | [L974–981](facts-and-boundaries.yaml#L974-L981) | [L79](kernel-ata-identify-capacity-paths.dot#L79) | `drivers.ata.current_heads_limit` → `drivers.ata.default_chs` | source_branch | 假 · id[55] 不超过 16 | `id[55] <= 16` | A06 | A、E05、E07 |
