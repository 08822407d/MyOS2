---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190
batch: 190
record_type: ata_sector_geometry_evidence
evidence_class: P2 八窗原字节和冻结 YAML/DOT 的全字段抽查
authored_by: MYOS2-LEAD-002-CODEX-EXEC-50
author_task_id: 01a26a51-9738-7491-aa06-ec0c749115fd
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
read_channel: mixed
status: final
actual_author_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
preprocessing: NOT_RUN
compile_and_link: NOT_RUN
project_programs_and_scripts: NOT_RUN
graphviz: NOT_RUN
VM: NOT_RUN
real_io: NOT_RUN
safety_tests: NOT_RUN
inputs_read:
- facts-and-boundaries.yaml
- kernel-ata-sector-geometry-paths.dot
- agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
- mykernel/include/linux/drivers/ata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/libata.h
open_questions:
- MyOS2:190:U190-01 的活动配置、实际头文件、翻译和链接证据待取。
- MyOS2:190:U190-02 的实际设备标识、调用、命令字段与观测时点待取。
- 36 笔继承技术待证按原对象和重开条件接续。
input_versions:
  FY:
    path: facts-and-boundaries.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: e40ee1a7e2ab
    sha256_short12: a9ff17784ffe
    bytes: 45474
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 5
      text: 'record_type: ata_sector_geometry_facts'
    - line: 7
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-50'
    uses:
    - data: evidence_index
      lines: [245, 263]
    - data: graph.nodes
      lines: [824, 852]
    - data: graph.edges
      lines: [853, 887]
    - data: offset.subtract 原行
      lines: [871, 871]
    - data: cmd.reinit_size 原行
      lines: [883, 883]
  DT:
    path: kernel-ata-sector-geometry-paths.dot
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 95da0963518c
    sha256_short12: 34ff46611e1f
    bytes: 16490
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 6
      text: 'record_type: ata_sector_geometry_paths'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-50'
    uses:
    - data: 节点
      lines: [65, 92]
    - data: 边
      lines: [93, 126]
    - data: offset.subtract 原行
      lines: [110, 110]
    - data: cmd.reinit_size 原行
      lines: [122, 122]
  I260:
    path: agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
    commit_short12: ff3b64b53be0
    blob_short12: e872bb46c59b
    sha256_short12: 5723a53b89ab
    bytes: 33869
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 7
      text: 'authored_by: MYOS2-LEAD-002-CODEX-DESIGN-190'
    uses:
    - data: 强制原窗、字节、TAB 与 LF 预期
      lines: [218, 231]
  A:
    path: mykernel/include/linux/drivers/ata.h
    commit_short12: a039d9803ade
    blob_short12: 3914125da6b4
    sha256_short12: 5a395f378934
    bytes: 35708
    identity:
    - line: 30
      text: "\t\tATA_SECT_SIZE\t\t\t\t= 512,"
    - line: 83
      text: "\t\tATA_ID_SECTOR_SIZE\t\t\t= 106,"
    - line: 85
      text: "\t\tATA_ID_LOGICAL_SECTOR_SIZE\t= 117,\t/* and 118 */"
    - line: 645
      text: "\tstatic inline u32 ata_id_logical_sector_size(const u16 *id) {"
    - line: 656
      text: "\tstatic inline u8 ata_id_log2_per_physical_sector(const u16 *id) {"
    - line: 676
      text: "\tata_id_logical_sector_offset(const u16 *id, u8 log2_per_phys) {"
    uses:
    - data: E01 正式原字节
      lines: [650, 653]
    - data: E02 正式原字节
      lines: [661, 663]
    - data: E03 正式原字节
      lines: [677, 679]
    - data: E04 正式原字节
      lines: [680, 683]
    - data: E03
      lines: [677, 679]
    - data: E04
      lines: [680, 683]
    - data: A_SIZE
      lines: [25, 31]
    - data: 偏移守卫和返回
      lines: [677, 683]
    - data: ATA_SECT_SIZE 枚举
      lines: [25, 31]
  C:
    path: mykernel/drivers/ata/libata-core.c
    commit_short12: a039d9803ade
    blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    identity:
    - line: 110
      text: unsigned myos_ata_exec_internal(ata_dev_s *dev, ata_tf_s *tf, void *buf ,size_t len)
    - line: 126
      text: int myos_ata_dev_read_id(ata_dev_s *dev, u16 *id)
    uses:
    - data: E05 正式原字节
      lines: [143, 143]
    - data: E06 正式原字节
      lines: [115, 117]
    - data: E08 正式原字节
      lines: [119, 121]
  L:
    path: mykernel/include/linux/drivers/libata.h
    commit_short12: a039d9803ade
    blob_short12: 5dc4e0c52afc
    sha256_short12: 6f97920a0ea2
    bytes: 72567
    identity:
    - line: 587
      text: "\ttypedef struct ata_queued_cmd {"
    - line: 609
      text: "\t\tunsigned int\t\tsect_size;"
    - line: 611
      text: "\t\tunsigned int\t\tnbytes;"
    - line: 1772
      text: "\tstatic inline void ata_qc_reinit(ata_q_cmd_s *qc) {"
    uses:
    - data: E07 正式原字节
      lines: [1781, 1781]
    - data: L_RESET
      lines: [1772, 1788]
    - data: E07
      lines: [1781, 1781]
    - data: L_STRUCT
      lines: [587, 613]
    - data: 实际清零、赋值及初始化
      lines: [1778, 1783]
graph_input_keys: [FY, DT]
---

# 固定源码原窗与双图取数

正式证据为以下八个连续原字节窗。计数按原字节计算，末尾 LF 计入，TAB 保留。源键表中的枚举、字段和宏范围用于定位。 [I260 强制原窗、字节、TAB 与 LF 预期 L218–231](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L218-L231)

| 窗 | 定义符号 | 冻结源 | 字节 | TAB | LF | SHA-256 短12 |
| --- | --- | --- | --- | --- | --- | --- |
| E01 | `ata_id_logical_sector_size` | [A E01 正式原字节 L650–653](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L653) | 183 | 11 | 4 | `13f8c6d44afd` |
| E02 | `ata_id_log2_per_physical_sector` | [A E02 正式原字节 L661–663](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L661-L663) | 105 | 7 | 3 | `1e5c6d2329dd` |
| E03 | `ata_id_logical_sector_offset` | [A E03 正式原字节 L677–679](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L679) | 122 | 7 | 3 | `128de2003760` |
| E04 | `ata_id_logical_sector_offset` | [A E04 正式原字节 L680–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L680-L683) | 75 | 11 | 4 | `eee6668eaee7` |
| E05 | `myos_ata_dev_read_id` | [C E05 正式原字节 L143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) | 60 | 1 | 1 | `c658fb5b3094` |
| E06 | `myos_ata_exec_internal` | [C E06 正式原字节 L115–117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L115-L117) | 50 | 3 | 3 | `55eceae11269` |
| E07 | `ata_qc_reinit` | [L E07 正式原字节 L1781](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1781) | 33 | 2 | 1 | `2b5ad390965c` |
| E08 | `myos_ata_exec_internal` | [C E08 正式原字节 L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121) | 50 | 3 | 3 | `81eee7c25e94` |

### E01

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_logical_sector_size]

```c
		if ((id[ATA_ID_SECTOR_SIZE] & 0xd000) == 0x5000)
			return (((id[ATA_ID_LOGICAL_SECTOR_SIZE+1] << 16)
				+ id[ATA_ID_LOGICAL_SECTOR_SIZE]) * sizeof(u16)) ;
		return ATA_SECT_SIZE;
```

大小门成立才读取高低字并转字节，其余路径返回 ATA_SECT_SIZE。 [A E01 正式原字节 L650–653](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L650-L653)

### E02

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_log2_per_physical_sector]

```c
		if ((id[ATA_ID_SECTOR_SIZE] & 0xe000) == 0x6000)
			return (id[ATA_ID_SECTOR_SIZE] & 0xf);
		return 0;
```

比例门成立才返回 W106 的低四位，其余路径返回 0。 [A E02 正式原字节 L661–663](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L661-L663)

### E03

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_logical_sector_offset]

```c
		u16 word_209 = id[209];
		if ((log2_per_phys > 1) && (word_209 & 0xc000) == 0x4000) {
			u16 first = word_209 & 0x3fff;
```

先读 W209，指数大于 1 才求标识，标识合格才取 first。 [A E03 正式原字节 L677–679](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L679)

### E04

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_logical_sector_offset]

```c
			if (first > 0)
				return (1 << log2_per_phys) - first;
		}
		return 0;
```

first 正值走减法返回，其余路径走末尾的 0。 [A E04 正式原字节 L680–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L680-L683)

### E05

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_dev_read_id]

```c
	myos_ata_exec_internal(dev, &tf, (void *)id, SECTOR_SIZE);
```

外层把 &tf、(void *)id 和 SECTOR_SIZE 送入命令函数。 [C E05 正式原字节 L143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143)

### E06

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_exec_internal]

```c
	qc->ap = ap;
	qc->dev = dev;
	ata_qc_reinit(qc);
```

端口及设备先给已选 qc，再调用 ata_qc_reinit(qc)。 [C E06 正式原字节 L115–117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L115-L117)

### E07

[VERIFIED mykernel/include/linux/drivers/libata.h::ata_qc_reinit]

```c
		qc->sect_size = ATA_SECT_SIZE;
```

重置对 qc->sect_size 赋枚举常量 ATA_SECT_SIZE。 [L E07 正式原字节 L1781](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1781)

### E08

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_exec_internal]

```c
	qc->tf = *tf;
	qc->buf = buf;
	qc->nbytes = len;
```

重置返回后依序复制任务文件、设置缓冲引用并把 len 写入 nbytes。 [C E08 正式原字节 L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121)

## 冻结双图的读取位置

| 图 | 证据键定义 | 节点 | 边 |
| --- | --- | --- | --- |
| YAML | [FY evidence_index L245–263](facts-and-boundaries.yaml#L245-L263) | [FY graph.nodes L824–852](facts-and-boundaries.yaml#L824-L852) | [FY graph.edges L853–887](facts-and-boundaries.yaml#L853-L887) |
| DOT | [FY evidence_index L245–263](facts-and-boundaries.yaml#L245-L263) | [DT 节点 L65–92](kernel-ata-sector-geometry-paths.dot#L65-L92) | [DT 边 L93–126](kernel-ata-sector-geometry-paths.dot#L93-L126) |

两图的冻结字节数、Git Blob 与 SHA-256 短 12 见本件头部的 FY、DT 版本条目。 图中有 28 个节点、34 条边。

| 边 ID | 起点 | 终点 | 类型 | 条件 | 值式 | 案例（原序） | 证据键（原序） | 固定源码 | 事实原行 | DOT 原行 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `offset.subtract` | `drivers.ata.offset_first` | `drivers.ata.offset_sub` | `helper_branch` | `first > 0` | `return (1 << e) - first` | `G03, G07` | `E03, E04` | [A E03 L677–679](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L679) · [A E04 L680–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L680-L683) | [FY L871](facts-and-boundaries.yaml#L871) | [DT L110](kernel-ata-sector-geometry-paths.dot#L110) |
| `cmd.reinit_size` | `drivers.ata.reset_counts` | `drivers.ata.reset_sector` | `static_assignment` | `重置已清零三个长度字段` | `qc->sect_size = ATA_SECT_SIZE` | `[]` | `L_RESET, E07, A_SIZE, L_STRUCT` | [L L_RESET L1772–1788](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [L E07 L1781](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1781) · [A A_SIZE L25–31](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L25-L31) · [L L_STRUCT L587–613](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) | [FY L883](facts-and-boundaries.yaml#L883) | [DT L122](kernel-ata-sector-geometry-paths.dot#L122) |

减法边的正值门和实际返回值由 E03、E04 支持。重置边的值来自枚举成员，重置先清零长度字段，再写入目的 sect_size。命令边的案例集为空，其条件为固定源码抵达赋值。 [A 偏移守卫和返回 L677–683](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L683) · [L 实际清零、赋值及初始化 L1778–1783](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1778-L1783) · [A ATA_SECT_SIZE 枚举 L25–31](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L25-L31)
