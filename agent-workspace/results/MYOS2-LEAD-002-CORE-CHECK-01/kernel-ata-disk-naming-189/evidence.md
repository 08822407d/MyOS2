---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-DISK-NAMING-189
record_type: ata_disk_name_evidence
evidence_class: 固定源码物理字节、两图摘录和历史键表复算
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-49
author_task_id: 01a26a28-8e2e-7493-beb3-447286623c4c
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_lead_short12: 476080339aea
exec_parent_short12: 40460128d004
status: final
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
- mykernel/drivers/ata/myos_libata.c
- mykernel/include/uapi/asm-generic/errno-base.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md
open_questions:
- 实际翻译及项目运行待证。
- R188-01 独立裁定待出。
input_identities:
  I259:
    path: agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
    commit_short12: 476080339aea
    blob_short12: 692433f67674
    sha256_short12: 7e9898755257
    bytes: 38779
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 8
      text: 'designer_task_id: 01a26a1a-e65a-74a2-be4a-25ca39588b55'
    uses:
      r188_01:
      - 171
      - 173
      formal_windows:
      - 217
      - 228
      graph_requirement:
      - 236
      - 243
  D:
    path: mykernel/drivers/ata/myos_libata.c
    commit_short12: a039d9803ade
    blob_short12: a0e718a2336a
    sha256_short12: 6d45c66d746b
    bytes: 11333
    identity:
    - line: 96
      text: "ata_dev_s\tide_devs[MYOS_ATA_MAX_PORTS][ATA_MAX_DEVICES] = {"
    - line: 355
      text: static int myos_ata_format_disk_name(char *prefix,
    - line: 380
      text: int myos_ata_port_probe(ata_dev_s *disk)
    - line: 435
      text: void myos_ata_probe()
    uses:
      definitions:
      - - 355
        - 378
      - - 380
        - 433
      - - 435
        - 452
      windows:
        E01:
        - 358
        - 360
        E02:
        - 364
        - 366
        E03:
        - 367
        - 369
        E04:
        - 370
        - 372
        E05:
        - 374
        - 377
        E06:
        - 442
        - 445
        E07:
        - 394
        - 397
  N:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    commit_short12: a039d9803ade
    blob_short12: 8705e60aee51
    sha256_short12: 14ba3fde1b5a
    bytes: 1665
    identity:
    - line: 28
      text: "\t#define\tEINVAL\t\t22\t/* Invalid argument */"
    uses:
      E08:
      - 28
      - 28
  FY:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/facts-and-boundaries.yaml
    version: 189 冻结原稿（发表提交由作者回执绑定）
    blob_short12: a5232bb9b3a9
    sha256_short12: f7890cc008a0
    bytes: 27700
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
      nodes:
      - 857
      - 914
      edges:
      - 915
      - 1178
      evidence_index:
      - 113
      - 127
      samples:
        name.guard_write:
        - 949
        - 964
        name.guard_einval:
        - 965
        - 975
  DT:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming-paths.dot
    version: 189 冻结原稿（发表提交由作者回执绑定）
    blob_short12: 1e7f5dd2c5eb
    sha256_short12: 4ed20d339e54
    bytes: 8770
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
      nodes:
      - 50
      - 68
      edges:
      - 70
      - 91
      samples:
        name.guard_write:
        - 72
        - 72
        name.guard_einval:
        - 73
        - 73
  F188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml
    commit_short12: 40460128d004
    blob_short12: 371fd1e7ff5f
    sha256_short12: 1a6b548308fe
    bytes: 28395
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-48'
    uses:
      evidence_index:
      - 193
      - 241
      edges:
      - 838
      - 1037
  E188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md
    commit_short12: 40460128d004
    blob_short12: d767e5babd00
    sha256_short12: a1c16d68b840
    bytes: 10772
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-48'
    uses:
      previous_registration:
      - 108
      - 120
      previous_graph_summary:
      - 273
      - 278
  M188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md
    commit_short12: 40460128d004
    blob_short12: 174737907ef3
    sha256_short12: f24d4a26e632
    bytes: 22816
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-48'
    uses:
      previous_registration:
      - 437
      - 451
      previous_graph_summary:
      - 598
      - 602
formal_P6_windows:
- E01
- E02
- E03
- E04
- E05
- E06
- E07
- E08
---

# ATA 名称证据

## 八个正式引文

### E01

[VERIFIED mykernel/drivers/ata/myos_libata.c::myos_ata_format_disk_name]
~~~c
	const int base = 'z' - 'a' + 1;
	char *begin = buf + strlen(prefix);
	char *end = buf + buflen;
~~~

基数为 26。后缀空间起于前缀长度，缓冲末端在数组后一位。 97 字节、3 个 TAB、3 个 LF，SHA-256 短12 `6a8dae6bc2fc`。[D L358–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L358-L360)

### E02

[VERIFIED mykernel/drivers/ata/myos_libata.c::myos_ata_format_disk_name]
~~~c
	p = end - 1;
	*p = '\0';
	unit = base;
~~~

第一笔写入把缓冲末字节置零，换算时以 base 为基数。 40 字节、3 个 TAB、3 个 LF，SHA-256 短12 `888c99437f1c`。[D L364–366](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L364-L366)

### E03

[VERIFIED mykernel/drivers/ata/myos_libata.c::myos_ata_format_disk_name]
~~~c
	do {
		if (p == begin)
			return -EINVAL;
~~~

每轮先检查 p == begin。成立便退出并返回 -EINVAL。 43 字节、6 个 TAB、3 个 LF，SHA-256 短12 `8a0d64bbb17c`。[D L367–369](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L367-L369)

### E04

[VERIFIED mykernel/drivers/ata/myos_libata.c::myos_ata_format_disk_name]
~~~c
		*--p = 'a' + (index % unit);
		index = (index / unit) - 1;
	} while (index >= 0);
~~~

先递减写入指针，再按余数选字母。把商减一，仍非负时进行下一轮。 84 字节、5 个 TAB、3 个 LF，SHA-256 短12 `45d4436cacfc`。[D L370–372](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L370-L372)

### E05

[VERIFIED mykernel/drivers/ata/myos_libata.c::myos_ata_format_disk_name]
~~~c
	memmove(begin, p, end - p);
	memcpy(buf, prefix, strlen(prefix));

	return 0;
~~~

先移动后缀及终止符，再复制前缀的字符并返回 0。 79 字节、3 个 TAB、4 个 LF，SHA-256 短12 `8687b503d3eb`。[D L374–377](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L374-L377)

### E06

[VERIFIED mykernel/drivers/ata/myos_libata.c::myos_ata_probe]
~~~c
			if (ata_devchk(ap, ap->port_no))
			{
				ata_dev_s *disk = &(ide_devs[i][j]);
				myos_ata_port_probe(disk);
~~~

分支成立时把 ide_devs[i][j] 的地址传给 myos_ata_port_probe。 113 字节、14 个 TAB、4 个 LF，SHA-256 短12 `2897bd76d568`。[D L442–445](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L442-L445)

### E07

[VERIFIED mykernel/drivers/ata/myos_libata.c::myos_ata_port_probe]
~~~c
	gd = &disk->gd;
	__myos_init_disk(gd, NULL);

	memcpy(gd->disk_name, disk->name, strlen(disk->name));
~~~

目标为 disk->gd 的 disk_name，复制长度取 strlen(disk->name)。 103 字节、3 个 TAB、4 个 LF，SHA-256 短12 `b6e8f46fa4e7`。[D L394–397](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L394-L397)

### E08

[VERIFIED mykernel/include/uapi/asm-generic/errno-base.h::EINVAL]
~~~c
	#define	EINVAL		22	/* Invalid argument */
~~~

在固定候选头中，EINVAL 宏定义为 22。 43 字节、5 个 TAB、1 个 LF，SHA-256 短12 `e4a274862462`。[N L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28)

## 冻结双图原行

| 图 | 节点 | 边 | 键定义 |
| --- | --- | --- | --- |
| YAML | [FY graph.nodes L857–914](facts-and-boundaries.yaml#L857-L914) | [FY graph.edges L915–1178](facts-and-boundaries.yaml#L915-L1178) | [FY evidence_index L113–127](facts-and-boundaries.yaml#L113-L127) |
| DOT | [DT 节点 L50–68](kernel-ata-disk-naming-paths.dot#L50-L68) | [DT 边 L70–91](kernel-ata-disk-naming-paths.dot#L70-L91) | 由冻结 FY 的 evidence_index 解析 |

冻结图的实体为 19 个节点和 22 条边。YAML 的键表有 14 项，字母模型和探测路径各自成图。两个版本的 Git Blob、SHA-256 短12、字节数及取数行登记在本件头部。

| 抽查边 ID | 条件 | 值 | 案例（原序） | 证据键（原序） | YAML 原行 | DOT 原行 |
| --- | --- | --- | --- | --- | --- | --- |
| `name.guard_write` | `p != begin` | `buf[--p] = 'a' + index % 26` | `N01, N02, N03, N04, N05, N06` | `E03, E04` | [FY name.guard_write L949–964](facts-and-boundaries.yaml#L949-L964) | [DT name.guard_write L72](kernel-ata-disk-naming-paths.dot#L72) |
| `name.guard_einval` | `p == begin` | `return -22` | `N06` | `E03, E08` | [FY name.guard_einval L965–975](facts-and-boundaries.yaml#L965-L975) | [DT name.guard_einval L73](kernel-ata-disk-naming-paths.dot#L73) |

可写边来自写前比较和字母赋值，错误边来自相等守卫及错误号。[D L367–372](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L367-L372) · [N L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28)

## R188-01 图边的证据键

按本件这一行的两个入口分别取旧事实件的键定义和边列表。删键对照只在内存改变定义副本。

| 补正 | 原键表 | 原边表 | 定义／有序引用次数／边数／未解键 | 删除单键后的读数 | 受影响的原边 ID（原序） |
| --- | --- | --- | --- | --- | --- |
| R188-01 | [F188 evidence_index L193–241](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml#L193-L241) | [F188 edges L838–1037](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml#L838-L1037) | 13/76/25/0 | `E09` ／ 25 条边 ／ 缺 1 键 ／ 影响 6 边 | `field.clear_select`、`return.lba4`、`return.lba2`、`return.current_chs`、`return.default_chs`、`field.write_done` |

原统计与登记见 [E188 登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md#L108-L120)、[E188 统计](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md#L273-L278)、[M188 登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md#L437-L451)、[M188 统计](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md#L598-L602)。本件为 证据件 的单独入口，R188-01 为 OPEN，已补正，待独审。
