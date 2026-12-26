---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-MULTIPLE-COUNT-191
round: 191
record_type: ata_multiple_count_evidence
evidence_class: 八个 P2 原窗、冻结双图、旧调用与逐字段交叉核查
produced_by: gpt-6.2-sol
authored_by: MYOS2-LEAD-002-CODEX-EXEC-51
author_task_id: 01a26f16-0a61-70d0-9ed6-0d30e05884fa
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
contract_release_short12: fd514e880535
exec_parent_short12: 06c13a4e7176
read_channel: mixed
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/kernel/log2.h
- mykernel/drivers/ata/libata-sff.c
- mykernel/include/linux/block/blk_types.h
- facts-and-boundaries.yaml
- mykernel/include/linux/drivers/libata.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot
- mykernel/include/linux/drivers/ata.h
- kernel-ata-multiple-count-paths.dot
status: final
publication_assignment: MYOS2-A-X15
scope: 第 191 批原字节证据和第 190 批两图、调用、索引的定位
open_questions:
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 等待独立裁定。
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 等待独立裁定。
- CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 等待独立裁定。
- MyOS2:191:U191-01。与固定源码相配的生效配置、头路径和已装入对象待证。
- MyOS2:191:U191-02。同一设备的原字、配置前后字段及实际传输消费待证。
input_versions:
  I261:
    path: agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
    version_short12: fd514e880535
    blob_short12: 45ea815d69e5
    sha256_short12: c36e5d9bd5ba
    bytes: 44228
    identity_lines:
    - 4
    - 7
    - 8
    - 15
    uses:
    - {data: 261 的八窗合同与各窗口指纹, lines: [264, 277]}
    - {data: R190-02 的四实参和两边核回条件, lines: [210, 221]}
    - {data: R190-03 的七项直接恢复条件, lines: [223, 237]}
    - {data: FIXTURE (191), lines: [247, 260]}
  PROTO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    version_short12: ff3b64b53be0
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    identity_lines:
    - 4
    uses:
    - {data: P2 定义体与原字节, lines: [22, 32]}
    - {data: P6 计数, lines: [55, 65]}
  Y190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml
    version_short12: 06c13a4e7176
    blob_short12: e40ee1a7e2ab
    sha256_short12: a9ff17784ffe
    bytes: 45474
    identity_lines:
    - 3
    - 5
    - 7
    uses:
    - {data: 190 图的有序证据键定义表, lines: [245, 263]}
    - {data: 旧 C_ID 原行, lines: [257, 257]}
    - {data: 190 键定义, lines: [245, 263]}
    - {data: C01 原行与键表, lines: [742, 751]}
    - {data: C03 原行与键表, lines: [764, 777]}
    - {data: YAML L878, lines: [878, 878]}
    - {data: YAML L885, lines: [885, 885]}
    - {data: YAML L886, lines: [886, 886]}
    - {data: YAML L871, lines: [871, 871]}
    - {data: YAML L883, lines: [883, 883]}
  E190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md
    version_short12: 06c13a4e7176
    blob_short12: 9acf2b0ed5a7
    sha256_short12: 6264c640fe9f
    bytes: 13761
    identity_lines:
    - 4
    - 6
    - 8
    uses:
    - {data: 190 发表证据中核过的两条边, lines: [309, 314]}
    - {data: 190 YAML 图实测版本原登记, lines: [46, 51]}
    - {data: 190 DOT 图实测版本原登记, lines: [70, 75]}
    - {data: 190 两图的键、节点、边原区间, lines: [302, 305]}
    - {data: 旧证据版本原行, lines: [46, 51]}
    - {data: 旧证据版本原行, lines: [70, 75]}
  C:
    path: mykernel/drivers/ata/libata-core.c
    version_short12: a039d9803ade
    blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    identity_lines:
    - 110
    - 126
    - 148
    - 181
    - 220
    uses:
    - {data: ata_dev_configure L295–299, lines: [295, 299]}
    - {data: ata_dev_configure L336–338, lines: [336, 338]}
    - {data: ata_dev_configure L340–342, lines: [340, 342]}
    - {data: myos_ata_dev_read_id L143, lines: [143, 143]}
    - {data: myos_ata_exec_internal L115–117, lines: [115, 117]}
    - {data: myos_ata_exec_internal L119–121, lines: [119, 121]}
    - {data: 实参原行, lines: [143, 143]}
    - {data: 形参原行, lines: [110, 110]}
    - {data: 字段源行, lines: [110, 117]}
    - {data: 字段源行, lines: [119, 119]}
    - {data: 字段源行, lines: [120, 120]}
    - {data: 字段源行, lines: [121, 121]}
    - {data: 选 qc、重置与字段写入, lines: [110, 124]}
    - {data: C_ID (190), lines: [126, 143]}
    - {data: E05 (190), lines: [143, 143]}
    - {data: E06 (190), lines: [115, 117]}
    - {data: E08 (190), lines: [119, 121]}
    - {data: C_QC (190), lines: [110, 117]}
    - {data: E01 (191), lines: [295, 299]}
    - {data: E02 (191), lines: [336, 338]}
    - {data: E03 (191), lines: [340, 342]}
  LOG:
    path: mykernel/include/linux/kernel/log2.h
    version_short12: a039d9803ade
    blob_short12: 2a356cdf8877
    sha256_short12: 8d8ba1089305
    bytes: 6968
    identity_lines:
    - 39
    uses:
    - {data: is_power_of_2 L40, lines: [40, 40]}
    - {data: E04 (191), lines: [40, 40]}
  SFF:
    path: mykernel/drivers/ata/libata-sff.c
    version_short12: a039d9803ade
    blob_short12: 0b4c4c8e3b9a
    sha256_short12: d8082b7064f9
    bytes: 14870
    identity_lines:
    - 519
    uses:
    - {data: ata_pio_sectors L525–528, lines: [525, 528]}
  BK:
    path: mykernel/include/linux/block/blk_types.h
    version_short12: a039d9803ade
    blob_short12: a376f0aed591
    sha256_short12: 7b9303e8ab77
    bytes: 17648
    identity_lines:
    - 33
    - 36
    uses:
    - {data: 两个缺省条件, lines: [32, 37]}
    - {data: B_SHIFT (190), lines: [32, 34]}
    - {data: B_SIZE (190), lines: [35, 37]}
  FY191:
    path: facts-and-boundaries.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: fb89d8504415
    sha256_short12: 0675824dbef9
    bytes: 112623
    identity_lines:
    - 3
    - 5
    - 7
    - 10
    uses:
    - {data: 191 键定义, lines: [898, 913]}
    - {data: 证据键定义表, lines: [898, 913]}
    - {data: 全部事实节点, lines: [1169, 1183]}
    - {data: 全部事实边, lines: [1185, 1201]}
    - {data: DOT 引用的同一证据键定义表, lines: [898, 913]}
    - {data: YAML L1195, lines: [1195, 1195]}
    - {data: YAML L1196, lines: [1196, 1196]}
  L:
    path: mykernel/include/linux/drivers/libata.h
    version_short12: a039d9803ade
    blob_short12: 5dc4e0c52afc
    sha256_short12: 6f97920a0ea2
    bytes: 72567
    identity_lines:
    - 587
    - 932
    - 963
    - 1772
    uses:
    - {data: L_RESET (190), lines: [1772, 1788]}
    - {data: L_STRUCT (190), lines: [587, 613]}
    - {data: E07 (190), lines: [1781, 1781]}
    - {data: FIELD (191), lines: [963, 964]}
  T190:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot
    version_short12: 06c13a4e7176
    blob_short12: 95da0963518c
    sha256_short12: 34ff46611e1f
    bytes: 16490
    identity_lines:
    - 4
    - 6
    - 8
    uses:
    - {data: DOT L117, lines: [117, 117]}
    - {data: DOT L124, lines: [124, 124]}
    - {data: DOT L125, lines: [125, 125]}
    - {data: DOT L110, lines: [110, 110]}
    - {data: DOT L122, lines: [122, 122]}
  A:
    path: mykernel/include/linux/drivers/ata.h
    version_short12: a039d9803ade
    blob_short12: 3914125da6b4
    sha256_short12: 5a395f378934
    bytes: 35708
    identity_lines:
    - 39
    - 48
    - 58
    - 645
    - 656
    - 676
    uses:
    - {data: E03 (190), lines: [677, 679]}
    - {data: E04 (190), lines: [680, 683]}
    - {data: A_SIZE (190), lines: [25, 31]}
  DT191:
    path: kernel-ata-multiple-count-paths.dot
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 642952c8540a
    sha256_short12: 67db02498c69
    bytes: 11384
    identity_lines:
    - 5
    - 7
    - 9
    - 12
    uses:
    - {data: 全部 DOT 节点, lines: [125, 139]}
    - {data: 全部 DOT 边, lines: [140, 156]}
    - {data: DOT L150, lines: [150, 150]}
    - {data: DOT L151, lines: [151, 151]}
graph_versions:
  YAML:
    path: facts-and-boundaries.yaml
    blob_short12: fb89d8504415
    sha256_short12: 0675824dbef9
    bytes: 112623
    evidence_keys_lines: &id001
    - 898
    - 913
    node_lines:
    - 1169
    - 1183
    edge_lines:
    - 1185
    - 1201
  DOT:
    path: kernel-ata-multiple-count-paths.dot
    blob_short12: 642952c8540a
    sha256_short12: 67db02498c69
    bytes: 11384
    evidence_keys_file: facts-and-boundaries.yaml
    evidence_keys_lines: *id001
    node_lines:
    - 125
    - 139
    edge_lines:
    - 140
    - 156
P6: {verified_claims: 8, quotes_reconfirmed: 8, downgraded_to_inferred: 0}
---

# 第 191 批证据

三个固定源码文件中的八个定义体窗口由 Git Blob 原字节摘取。普通定位、原图字节与案例演算另有对应来源。

## 八个强制窗口

| 窗 | 完整路径和物理行 | 字节 / TAB / LF | SHA-256 短 12 | 所证内容 |
| --- | --- | --- | --- | --- |
| E01 | [ata_dev_configure L295–299](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L295-L299) | 109 / 15 / 5 | `792ac82845d2` | 四个相邻字段的清零与本字段的行注释 |
| E02 | [ata_dev_configure L336–338](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L336-L338) | 145 / 8 / 3 | `62dbe4abb2fa` | 外层短路与两个低字节取值 |
| E03 | [ata_dev_configure L340–342](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L340-L342) | 98 / 12 / 3 | `092d46594642` | 两次幂判定、计数上限与写回 |
| E04 | [is_power_of_2 L40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L40) | 43 / 2 / 1 | `0845050eefa6` | 非零守卫和单一置位判断 |
| E05 | [ata_pio_sectors L525–528](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L525-L528) | 142 / 7 / 4 | `f32cf61ed7cc` | 零值警告与最小值计算均处于行注释内 |
| E06 | [myos_ata_dev_read_id L143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) | 60 / 1 / 1 | `c658fb5b3094` | IDENTIFY 调用的四个有序实参 |
| E07 | [myos_ata_exec_internal L115–117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L115-L117) | 50 / 3 / 3 | `55eceae11269` | 对所选命令设置端口与设备以及调用重置 |
| E08 | [myos_ata_exec_internal L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121) | 50 / 3 / 3 | `81eee7c25e94` | 重置返回后的三个目的字段 |

### E01　四个相邻字段的清零与本字段的行注释

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_dev_configure]

```c
	dev->n_sectors		= 0;
	dev->cylinders		= 0;
	dev->heads			= 0;
	dev->sectors		= 0;
	// dev->multi_count	= 0;
```

[ata_dev_configure L295–299](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L295-L299)

### E02　外层短路与两个低字节取值

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_dev_configure]

```c
		if ((dev->id[47] >> 8) == 0x80 && (dev->id[59] & 0x100)) {
			unsigned int max = dev->id[47] & 0xff;
			unsigned int cnt = dev->id[59] & 0xff;
```

[ata_dev_configure L336–338](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L336-L338)

### E03　两次幂判定、计数上限与写回

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_dev_configure]

```c
			if (is_power_of_2(max) && is_power_of_2(cnt))
				if (cnt <= max)
					dev->multi_count = cnt;
```

[ata_dev_configure L340–342](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L340-L342)

### E04　非零守卫和单一置位判断

[VERIFIED mykernel/include/linux/kernel/log2.h::is_power_of_2]

```c
		return (n != 0 && ((n & (n - 1)) == 0));
```

[is_power_of_2 L40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L40)

### E05　零值警告与最小值计算均处于行注释内

[VERIFIED mykernel/drivers/ata/libata-sff.c::ata_pio_sectors]

```c
	// 	WARN_ON_ONCE(qc->dev->multi_count == 0);

	// 	nsect = min((qc->nbytes - qc->curbytes) / qc->sect_size,
	// 		    qc->dev->multi_count);
```

[ata_pio_sectors L525–528](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L525-L528)

### E06　IDENTIFY 调用的四个有序实参

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_dev_read_id]

```c
	myos_ata_exec_internal(dev, &tf, (void *)id, SECTOR_SIZE);
```

[myos_ata_dev_read_id L143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143)

### E07　对所选命令设置端口与设备以及调用重置

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_exec_internal]

```c
	qc->ap = ap;
	qc->dev = dev;
	ata_qc_reinit(qc);
```

[myos_ata_exec_internal L115–117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L115-L117)

### E08　重置返回后的三个目的字段

[VERIFIED mykernel/drivers/ata/libata-core.c::myos_ata_exec_internal]

```c
	qc->tf = *tf;
	qc->buf = buf;
	qc->nbytes = len;
```

[myos_ata_exec_internal L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121)

## R190-02　四实参与命令行

旧键 C_ID 原用语为“三个参数”。调用行传入四个实参。命令重置返回后，原图的 cmd.resume_fields 表示 tf 和 buf 两个赋值，cmd.write_nbytes 单独表示长度赋值。

| 顺序 | 实参 | 形参 | 去向 | 固定取数 |
| --- | --- | --- | --- | --- |
| 1 | `dev` | `ata_dev_s *dev` | 读取 dev->ap，按 ATA_TAG_INTERNAL 选择 qc，给 qc->dev 赋原设备。 | [实参原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [形参原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [字段源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117) |
| 2 | `&tf` | `ata_tf_s *tf` | 调用者局部 tf 的地址。重置返回后把 *tf 复制到 qc->tf。 | [实参原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [形参原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [字段源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119) |
| 3 | `(void *)id` | `void *buf` | 以调用者的 id 指针作为缓冲。重置返回后把 buf 写入 qc->buf。 | [实参原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [形参原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [字段源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L120) |
| 4 | `SECTOR_SIZE` | `size_t len` | 重置返回后把 len 写入 qc->nbytes。 | [实参原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [形参原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [字段源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L121) |

长度宏保留 SECTOR_SIZE 的拼写。两个缺省宏同时适用时式子为 1 << 9，即 512 B。 [两个缺省条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) · [选 qc、重置与字段写入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124) · [旧 C_ID 原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L257)

下面的有序键来自 190 的证据键表。旧 E05 是调用处，旧 E06 是重置处，旧 E08 是重置返回后的字段写入。 [190 键定义](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L245-L263) · [191 键定义](facts-and-boundaries.yaml#L898-L913)

| 旧命令行 | 函数 | 活动赋值或传参 | 长度来源 | 有序证据键 | 固定事实行 |
| --- | --- | --- | --- | --- | --- |
| C01 | myos_ata_dev_read_id | 初始化局部 ata_tf_s tf；调用 myos_ata_exec_internal(dev, &tf, (void *)id, SECTOR_SIZE)。第三实参是调用方标识数组 id 的缓冲引用，第四实参保留 SECTOR_SIZE。 | 仅当两个默认宏都适用时，SECTOR_SHIFT = 9 且 SECTOR_SIZE = (1 << SECTOR_SHIFT)，据此为 512 B。 | `C_ID, E05, B_SHIFT, B_SIZE` | [C01 原行与键表](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L742-L751) |
| C03 | myos_ata_exec_internal | 拷贝 *tf 到 qc->tf，将 buf 赋给 qc->buf，再执行 qc->nbytes = len，随后源码调用 myos_ata_qc_issue(qc)。 | 在 C01 的调用里，*tf 对应调用方局部任务文件，buf 对应 (void *)id，len 来自 SECTOR_SIZE。两个默认宏适用时此处写入 512 B。 | `C_QC, E08, C_ISSUE, C_ID, E05, L_STRUCT, B_SHIFT, B_SIZE` | [C03 原行与键表](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L764-L777) |

### 旧调用、返回赋值和长度边

| 边 ID | 起点 | 终点 | 类型 | 条件 | 值式 | 有序案例 | 有序证据键 | 事实原行 | DOT 原行 | 原证据键来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cmd.call_identify` | `drivers.ata.identify` | `drivers.ata.internal` | `static_call` | `到达 myos_ata_dev_read_id 的调用语句` | `dev, &tf, (void *)id, SECTOR_SIZE → myos_ata_exec_internal` | `[]` | `C_ID, E05` | [YAML L878](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L878) | [DOT L117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L117) | [C_ID (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143) · [E05 (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) |
| `cmd.resume_fields` | `drivers.ata.reset_sector` | `drivers.ata.write_fields` | `static_assignment` | `ata_qc_reinit(qc) 返回外层后` | `qc->tf = *tf; qc->buf = buf` | `[]` | `E06, L_RESET, E08, C_ID` | [YAML L885](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L885) | [DOT L124](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L124) | [E06 (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L115-L117) · [L_RESET (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [E08 (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121) · [C_ID (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143) |
| `cmd.write_nbytes` | `drivers.ata.write_fields` | `drivers.ata.write_length` | `static_assignment` | `外层完成 tf 和 buf 赋值` | `qc->nbytes = len; IDENTIFY 的 len 来自 SECTOR_SIZE` | `[]` | `E08, C_QC, E05, L_STRUCT, B_SHIFT, B_SIZE` | [YAML L886](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L886) | [DOT L125](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L125) | [E08 (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L121) · [C_QC (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117) · [E05 (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [L_STRUCT (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) · [B_SHIFT (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L34) · [B_SIZE (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L35-L37) |

## R190-03　旧图两条原抽查边

两张旧图均从固定执行提交按原字节取回。逐条解析两图的八个字段和端点。减法边属于两个普通案例，重置边记录源码赋值。

| 边 ID | 起点 | 终点 | 类型 | 条件 | 值式 | 有序案例 | 有序证据键 | 事实原行 | DOT 原行 | 原证据键来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `offset.subtract` | `drivers.ata.offset_first` | `drivers.ata.offset_sub` | `helper_branch` | `first > 0` | `return (1 << e) - first` | `G03, G07` | `E03, E04` | [YAML L871](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L871) | [DOT L110](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L110) | [E03 (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L677-L679) · [E04 (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L680-L683) |
| `cmd.reinit_size` | `drivers.ata.reset_counts` | `drivers.ata.reset_sector` | `static_assignment` | `重置已清零三个长度字段` | `qc->sect_size = ATA_SECT_SIZE` | `[]` | `L_RESET, E07, A_SIZE, L_STRUCT` | [YAML L883](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L883) | [DOT L122](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L122) | [L_RESET (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [E07 (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1781) · [A_SIZE (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L25-L31) · [L_STRUCT (190)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) |

| 旧图 | 字节 | Git Blob 短 12 | SHA-256 短 12 | 版本证据 |
| --- | --- | --- | --- | --- |
| YAML | 45474 | `e40ee1a7e2ab` | `a9ff17784ffe` | [旧证据版本原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L46-L51) |
| DOT | 16490 | `95da0963518c` | `34ff46611e1f` | [旧证据版本原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L70-L75) |

## 本批双图的冻结取数

| 图 | 证据键定义 | 节点 | 边 |
| --- | --- | --- | --- |
| YAML | [证据键定义表](facts-and-boundaries.yaml#L898-L913) | [全部事实节点](facts-and-boundaries.yaml#L1169-L1183) | [全部事实边](facts-and-boundaries.yaml#L1185-L1201) |
| DOT | [DOT 引用的同一证据键定义表](facts-and-boundaries.yaml#L898-L913) | [全部 DOT 节点](kernel-ata-multiple-count-paths.dot#L125-L139) | [全部 DOT 边](kernel-ata-multiple-count-paths.dot#L140-L156) |

分别从成品解析 15 个节点与 17 条边。两条示例边的八个字段如下。

| 边 ID | 起点 | 终点 | 类型 | 条件 | 值式 | 有序案例 | 有序证据键 | 事实原行 | DOT 原行 | 原证据键来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `count.retain` | `drivers.ata.multi_skip` | `drivers.ata.multi_retained` | `model_retention` | `首个守卫失败且本段未写入` | `field_after = old` | `M01, M02, M03, M04, M05, M06` | `FIXTURE, E01, E02, E03, E04` | [YAML L1195](facts-and-boundaries.yaml#L1195) | [DOT L150](kernel-ata-multiple-count-paths.dot#L150) | [FIXTURE (191)](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L247-L260) · [E01 (191)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L295-L299) · [E02 (191)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L336-L338) · [E03 (191)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L340-L342) · [E04 (191)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L40) |
| `count.write` | `drivers.ata.multi_limit` | `drivers.ata.multi_written` | `static_assignment` | `前置门均通过且 cnt <= max` | `dev->multi_count = cnt` | `M07, M08` | `E03, FIELD` | [YAML L1196](facts-and-boundaries.yaml#L1196) | [DOT L151](kernel-ata-multiple-count-paths.dot#L151) | [E03 (191)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L340-L342) · [FIELD (191)](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L963-L964) |

写回边含 M07 和 M08。M08 的新值等于旧值，但发生了赋值。保留边含 M01 至 M06。图上的注释定位仅记源码文字及两处字段的用途。
