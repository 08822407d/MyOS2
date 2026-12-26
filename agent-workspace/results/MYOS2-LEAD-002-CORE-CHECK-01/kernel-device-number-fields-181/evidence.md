---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-DEVICE-NUMBER-FIELDS-181
record_type: source_quotes_and_frozen_graph_comparison
evidence_class: 源码定义内原字节、给定数值双算及两份冻结图的独立取数
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-41
author_task_id: 01a268ad-2a8f-7441-9297-72e9daa2e2fb
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status: PENDING_POST_FREEZE
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
read_channel: 本人读取本机固定 Git 原对象、首次 G00 原始回读和本任务冻结候选。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
- mykernel/include/linux/kernel/kdev_t.h
- mykernel/include/uapi/linux/kdev_t.h
- mykernel/include/uapi/linux/major.h
- mykernel/drivers/char/mem.c
- mykernel/drivers/char/tty_io.c
- mykernel/include/linux/block/genhd.h
- mykernel/block/genhd.c
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/device/device.h
- mykernel/scripts/options_flags.cmake
- mykernel/include/linux/device/cdev.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields-paths.dot
input_identities:
  C251:
    path: agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 19b18b7871fe
    blob_short12: 09d94413b4d8
    physical_lines:
    - - 252
      - 321
    - - 381
      - 385
  K:
    path: mykernel/include/linux/kernel/kdev_t.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: bf05dd06471e
    physical_lines:
    - - 1
      - 83
  U:
    path: mykernel/include/uapi/linux/kdev_t.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: fafdb7b139ca
    physical_lines:
    - - 1
      - 15
  J:
    path: mykernel/include/uapi/linux/major.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 89cbcec1f41d
    physical_lines:
    - - 10
      - 23
  M:
    path: mykernel/drivers/char/mem.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 9d5baa47448d
    physical_lines:
    - - 157
      - 181
    - - 184
      - 208
  T:
    path: mykernel/drivers/char/tty_io.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 41084fc78b21
    physical_lines:
    - - 151
      - 176
  G:
    path: mykernel/include/linux/block/genhd.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 6d9b3ba5295b
    physical_lines:
    - - 13
      - 25
    - - 86
      - 98
    - - 146
      - 161
  D:
    path: mykernel/block/genhd.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 605a982b099a
    physical_lines:
    - - 72
      - 117
  Y:
    path: mykernel/include/linux/kernel/types.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: ef531baa8317
    physical_lines:
    - - 5
      - 8
    - - 29
      - 35
  I:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 101d49bbd30f
    physical_lines:
    - - 8
      - 21
  N:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 14802a5ae5f4
    physical_lines:
    - - 12
      - 15
    - - 23
      - 27
  V:
    path: mykernel/include/linux/device/device.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 1c1db1f727e9
    physical_lines:
    - - 482
      - 484
    - - 551
      - 553
    - - 579
      - 580
    - - 825
      - 825
    - - 992
      - 992
  F:
    path: mykernel/scripts/options_flags.cmake
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines:
    - - 1
      - 85
  Q:
    path: mykernel/include/linux/device/cdev.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: ad7007b69529
    physical_lines:
    - - 25
      - 25
  FACT181:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml
    version: 181 作者已冻结候选
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: d27f8feacdc4
    physical_lines:
    - - 375
      - 1070
    - - 1071
      - 1469
  DOT181:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields-paths.dot
    version: 181 作者已冻结候选
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: 76e37d5e8b4f
    physical_lines:
    - - 287
      - 367
status: final
open_questions:
- 实际活动头、整数模型及目标工具链待证。
- 实际登记、设备号、设备创建及后续状态待证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
verified_window_bundle:
  bytes: 1226
  LF: 31
  TAB: 71
  sha256_short12: 5294ddb16f8d
---

# 设备号引文与复算依据

以第 251 号合同的十例为范围。下文将原文、普通源码定位、题设及两份冻结图的取数分别登记。

## 对象与物理行

| 键 | 完整路径 | 版本 | Git Blob 短 12 | 实际取数物理行 |
| --- | --- | --- | --- | --- |
| C251 | `agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md` | 19b18b7871fe | `09d94413b4d8` | L252–321、L381–385 |
| K | `mykernel/include/linux/kernel/kdev_t.h` | a039d9803ade | `bf05dd06471e` | L1–83 |
| U | `mykernel/include/uapi/linux/kdev_t.h` | a039d9803ade | `fafdb7b139ca` | L1–15 |
| J | `mykernel/include/uapi/linux/major.h` | a039d9803ade | `89cbcec1f41d` | L10–23 |
| M | `mykernel/drivers/char/mem.c` | a039d9803ade | `9d5baa47448d` | L157–181、L184–208 |
| T | `mykernel/drivers/char/tty_io.c` | a039d9803ade | `41084fc78b21` | L151–176 |
| G | `mykernel/include/linux/block/genhd.h` | a039d9803ade | `6d9b3ba5295b` | L13–25、L86–98、L146–161 |
| D | `mykernel/block/genhd.c` | a039d9803ade | `605a982b099a` | L72–117 |
| Y | `mykernel/include/linux/kernel/types.h` | a039d9803ade | `ef531baa8317` | L5–8、L29–35 |
| I | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | a039d9803ade | `101d49bbd30f` | L8–21 |
| N | `mykernel/include/uapi/asm-generic/int-ll64.h` | a039d9803ade | `14802a5ae5f4` | L12–15、L23–27 |
| V | `mykernel/include/linux/device/device.h` | a039d9803ade | `1c1db1f727e9` | L482–484、L551–553、L579–580、L825、L992 |
| F | `mykernel/scripts/options_flags.cmake` | a039d9803ade | `6019436417ad` | L1–85 |
| Q | `mykernel/include/linux/device/cdev.h` | a039d9803ade | `ad7007b69529` | L25 |
| FACT181 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml` | 181 冻结候选，发表待完成 | `d27f8feacdc4` | L375–1070、L1071–1469 |
| DOT181 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields-paths.dot` | 181 冻结候选，发表待完成 | `76e37d5e8b4f` | L287–367 |

## 十六个定义内原窗

每个标签后的围栏使用固定对象的原行，TAB 与 LF 均保留。物理行辅助定位，符号名限定定义体。依 E01–E16 顺序连拼后共有 1226 字节、31 个 LF、71 个 TAB，SHA-256 短 12 为 `5294ddb16f8d`。

### E01　MINORBITS

低字段宽度为 20。

[VERIFIED mykernel/include/linux/kernel/kdev_t.h::MINORBITS]
```c
	#define MINORBITS		20
```

K L7–7，23 字节／1 LF／3 TAB，SHA-256 短 12 `ac071e5e0505`。

### E02　MINORMASK

从无符号一左移 20 位，再减一。

[VERIFIED mykernel/include/linux/kernel/kdev_t.h::MINORMASK]
```c
	#define MINORMASK		((1U << MINORBITS) - 1)
```

K L8–8，44 字节／1 LF／3 TAB，SHA-256 短 12 `e06dd5a98fc0`。

### E03　MAJOR

右移后显式转换为 unsigned int。

[VERIFIED mykernel/include/linux/kernel/kdev_t.h::MAJOR]
```c
	#define MAJOR(dev)		((unsigned int) ((dev) >> MINORBITS))
```

K L10–10，59 字节／1 LF／3 TAB，SHA-256 短 12 `6e0a630cee56`。

### E04　MINOR

掩码运算后显式转换为 unsigned int。

[VERIFIED mykernel/include/linux/kernel/kdev_t.h::MINOR]
```c
	#define MINOR(dev)		((unsigned int) ((dev) & MINORMASK))
```

K L11–11，58 字节／1 LF／3 TAB，SHA-256 短 12 `d84aff1a2418`。

### E05　MKDEV

主号左移，次号直接参与按位或。

[VERIFIED mykernel/include/linux/kernel/kdev_t.h::MKDEV]
```c
	#define MKDEV(ma,mi)	(((ma) << MINORBITS) | (mi))
```

K L12–12，51 字节／1 LF／2 TAB，SHA-256 短 12 `8f5fda4286d2`。

### E06　MAJOR

UAPI 主号右移八位，无附加主号掩码。

[VERIFIED mykernel/include/uapi/linux/kdev_t.h::MAJOR]
```c
	#	define MAJOR(dev)		((dev)>>8)
```

U L10–10，33 字节／1 LF／4 TAB，SHA-256 短 12 `829aa21693bb`。

### E07　MINOR

UAPI 用 0xff 取低八位。

[VERIFIED mykernel/include/uapi/linux/kdev_t.h::MINOR]
```c
	#	define MINOR(dev)		((dev) & 0xff)
```

U L11–11，37 字节／1 LF／4 TAB，SHA-256 短 12 `c613e9589c70`。

### E08　MKDEV

UAPI 左移八位后与原次号按位或。

[VERIFIED mykernel/include/uapi/linux/kdev_t.h::MKDEV]
```c
	#	define MKDEV(ma,mi)		((ma)<<8 | (mi))
```

U L12–12，41 字节／1 LF／4 TAB，SHA-256 短 12 `0be2c63fffac`。

### E09　chr_dev_init

设置名、局部 devt 编码、初始化并送入 cdev_add，范围实参为 1。

[VERIFIED mykernel/drivers/char/mem.c::chr_dev_init]
```c
		memdev.cdev.kobj.name = memdev.name;
		dev_t devt = MKDEV(MEM_MAJOR, minor);
		cdev_init(&memdev.cdev, memdev.fops);
		if (cdev_add(&memdev.cdev, devt, 1))
```

M L197–200，158 字节／4 LF／8 TAB，SHA-256 短 12 `5c731b85bec2`。

### E10　tty_init

tty 两处同参的宏调用，以及创建调用的零返回条件。

[VERIFIED mykernel/drivers/char/tty_io.c::tty_init]
```c
	if (cdev_add(&tty_cdev, MKDEV(TTYAUX_MAJOR, 0), 1))
		color_printk(RED, BLACK, "Couldn't register /dev/tty driver\n");
	else
		myos_device_create(tty_class, MKDEV(TTYAUX_MAJOR, 0), "tty");
```

T L160–163，190 字节／4 LF／6 TAB，SHA-256 短 12 `3d5a0020666a`。

### E11　tty_init

console 两处同参的宏调用，以及创建调用的零返回条件。

[VERIFIED mykernel/drivers/char/tty_io.c::tty_init]
```c
	if (cdev_add(&console_cdev, MKDEV(TTYAUX_MAJOR, 1), 1))
		color_printk(RED, BLACK, "Couldn't register /dev/console driver\n");
	else
		myos_device_create(tty_class, MKDEV(TTYAUX_MAJOR, 1), "console");
```

T L167–170，202 字节／4 LF／6 TAB，SHA-256 短 12 `172ffee2a937`。

### E12　DISK_MAX_PARTS

数量上限的源码常量是 256。

[VERIFIED mykernel/include/linux/block/genhd.h::DISK_MAX_PARTS]
```c
	#define DISK_MAX_PARTS			256
```

G L24–24，30 字节／1 LF／4 TAB，SHA-256 短 12 `21c2b3be5b70`。

### E13　myos_device_add_disk

非零主号进入显式分支，零数量先返回 -EINVAL。

[VERIFIED mykernel/block/genhd.c::myos_device_add_disk]
```c
	if (disk->major) {
		if (!disk->minors)
			return -EINVAL;
```

D L84–86，60 字节／3 LF／6 TAB，SHA-256 短 12 `bb3d1b790df3`。

### E14　myos_device_add_disk

数量写回先于区间比较，使用严格大于的早返条件。

[VERIFIED mykernel/block/genhd.c::myos_device_add_disk]
```c
			disk->minors = DISK_MAX_PARTS;
		}
		if (disk->first_minor + disk->minors > MINORMASK + 1)
			return -EINVAL;
```

D L91–94，113 字节／4 LF／10 TAB，SHA-256 短 12 `0647ae5ce2dc`。

### E15　myos_device_add_disk

先给 ddev->devt 赋号，再把 ddev 传给 device_add。

[VERIFIED mykernel/block/genhd.c::myos_device_add_disk]
```c
		ddev->devt = MKDEV(disk->major, disk->first_minor);
	ret = device_add(ddev);
```

D L108–109，79 字节／2 LF／3 TAB，SHA-256 短 12 `71ec451d5331`。

### E16　disk_devt

独立 helper 的返回表达式只使用 major、first_minor 两字段。

[VERIFIED mykernel/include/linux/block/genhd.h::disk_devt]
```c
		return MKDEV(disk->major, disk->first_minor);
```

G L160–160，48 字节／1 LF／2 TAB，SHA-256 短 12 `1b4995ce500e`。

## 普通源码定位及题给输入

| ID | 本件固定对象与物理行 | 用途 |
| --- | --- | --- |
| O01 | K L2–12、14–82，U L2–13，F L38–51、57–70、78–85 | 两种守卫、包含关系、额外定义的行注释及 CMake 字面选项。实际翻译待证。 |
| O02 | J L10–23，M L157–181、184–208，T L151–176 | 两个主号、三个下标、空名跳过及五个名字。A 的同一局部值、B 的两处同参式与条件。 |
| O03 | G L13–25、86–98、146–161，D L72–117，V L482、551–553、580、825、992，Q L25 | 三个字段、数量上限、对象与实际形参。区间与赋值证据止于 D L109。 |
| O04 | Y L5–8、29–35，I L8–21，N L12–15、23–27 | 候选 typedef 及非汇编条件。 |
| G01 | C251 L252–271，五行物理表在 L263–267 | 题设的两种头情境、五个稳定数对、定宽与对照方法。 |
| G02 | C251 L273–287，五行物理表在 L279–283 | 显式主号 8、五组首号数量、三对象可取字段与运行范围。 |

## 按位式和整数算术的复算

五个字符设备一路按原源移位及按位或求编码，再以右移和按位与回拆。另一路按字段基数用整数乘加、商余求值。各例分别将 K 和 U 编码放入无符号 32 位变量后回拆。两种拼接的实参均为非负 int，且各自移位与拼接结果处于 int 可表示范围。登记链消费 K 值，调用形参是 dev_t，U 单独使用对应的头情境。

| 例／数对／来源 | K 原式／独立乘加 | K 原式回拆／独立商余 | U 原式／独立乘加 | U 原式回拆／独立商余 | 编码差／回拆差（两组各自） |
| --- | --- | --- | --- | --- | --- |
| A01 null (1,3)，J L11、M L170 | `0x00100003`／`0x00100003` | (1,3)／(1,3) | `0x00000103`／`0x00000103` | (1,3)／(1,3) | 0／(0,0)，0／(0,0) |
| A02 zero (1,5)，J L11、M L174 | `0x00100005`／`0x00100005` | (1,5)／(1,5) | `0x00000105`／`0x00000105` | (1,5)／(1,5) | 0／(0,0)，0／(0,0) |
| A03 full (1,7)，J L11、M L175 | `0x00100007`／`0x00100007` | (1,7)／(1,7) | `0x00000107`／`0x00000107` | (1,7)／(1,7) | 0／(0,0)，0／(0,0) |
| B01 tty (5,0)，J L19、T L160、163 | `0x00500000`／`0x00500000` | (5,0)／(5,0) | `0x00000500`／`0x00000500` | (5,0)／(5,0) | 0／(0,0)，0／(0,0) |
| B02 console (5,1)，J L19、T L167、170 | `0x00500001`／`0x00500001` | (5,1)／(5,1) | `0x00000501`／`0x00000501` | (5,1)／(5,1) | 0／(0,0)，0／(0,0) |

B02 将 `0x00500001` 另送 U 解码。右移八位和以 256 求商各得 20480，掩码与余数各得 1。两路差 (0,0)。两个字符调用点的条件和实参分别取 E10、E11，A 的局部值及其第二处消费取 E09、O02。

磁盘一路按 E13、E14 依序求值。先判数量是否为零，越过数量上限才写回 256。随后由两个 int 字段相加，比较时和转成 unsigned int，右侧为同型的 1048576。另一条以 `min(初始数量, 256) ≤ 2^20 - 首号` 检验半开区间。只有走到赋号才核 E15 和 E16 的两处独立拼接，赋值、helper 返回转换为题设 dev_t。

| 例／首号／初数 | 数量写回／有效量 | 源式端点／独立端点 | 余量比较／上界关系 | 源序位置／独立区间去向 | 差量（已求和／是否到赋号） |
| --- | --- | --- | --- | --- | --- |
| C01／256／1 | 无／1 | 257／257 | 余量 1048320／< | L108 赋号、L109 调用／区间容纳 | 0／0 |
| C02／1048575／1 | 无／1 | 1048576／1048576 | 余量 1／= | L108 赋号、L109 调用／区间容纳 | 0／0 |
| C03／1048575／2 | 无／2 | 1048577／1048577 | 余量 1／> | L94 返回 -EINVAL／区间越界 | 0／0 |
| C04／1048560／0 | 未到达／不求值 | 不求值／不求值 | 余量 未到达／不求值 | L86 返回 -EINVAL／零数量先拒绝 | 不适用／0 |
| C05／1048320／300 | 256／256 | 1048576／1048576 | 余量 256／= | L108 赋号、L109 调用／区间容纳 | 0／0 |

C04 只保留题设字段 `minors=0`，题设的原数数学和为 1048560，L93 未执行。C05 原数量 300 的数学和为 1048620，超过上界 44。写回 256 后进入等号放行，其区间结果与用原数量的比较不同。

| 例 | D 赋值两路 | G helper 独立比较／差 | K 回拆两路 |
| --- | --- | --- | --- |
| C01 | `0x00800100`／`0x00800100` | `0x00800100`／0 | (8,256)／(8,256) |
| C02 | `0x008fffff`／`0x008fffff` | `0x008fffff`／0 | (8,1048575)／(8,1048575) |
| C03 | 未到达 | 未到达 | 未到达 |
| C04 | 未到达 | 未到达 | 未到达 |
| C05 | `0x008fff00`／`0x008fff00` | `0x008fff00`／0 | (8,1048320)／(8,1048320) |

## 从两份冻结成品重取图关系

先分别冻结两份成品，再解析事实件的 `graph.nodes` 和 `graph.edges`，以及 DOT 节点与箭头语句。上方对象表的 FACT181 和 DOT181 即实际读取的冻结字节。节点按 ID 比对标签与种类。边按 ID 比对起点、终点、种类、条件、值式和证据键。

| 要素 | YAML 条目／唯一 | DOT 条目／唯一 | YAML／DOT 重复 | YAML／DOT 单侧独有 | 字段差量 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 节点 | 34／34 | 34／34 | 0／0 | 0／0 | 0 |
| 边 | 42／42 | 42／42 | 0／0 | 0／0 | 0 |

| 样本与源码 | 成品物理行 | 边 ID | 起点 | 终点 | 关系种类 | 条件 | 值式 | 证据键 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B02 的登记条件，T L167–170（E11） | FACT181 L1428–1434 | `B02.register_condition` | `t.console_add` | `t.console_create` | `control` | console 的 cdev_add 返回 0 | 进入 console 创建调用的 else 分支 | `E11` |
| B02 的登记条件，T L167–170（E11） | DOT181 L346 | `B02.register_condition` | `t.console_add` | `t.console_create` | `control` | console 的 cdev_add 返回 0 | 进入 console 创建调用的 else 分支 | `E11` |
| C03 的区间早返，D L91–94（E14）、K L8（E02）、合同 L281（G02） | FACT181 L1239–1245 | `C03.range_return` | `d.bound` | `d.range_error` | `control` | C03 的 1048577 > 1048576 | L94 返回 -EINVAL，未到 L108 | `G02 E02 E14` |
| C03 的区间早返，D L91–94（E14）、K L8（E02）、合同 L281（G02） | DOT181 L361 | `C03.range_return` | `d.bound` | `d.range_error` | `control` | C03 的 1048577 > 1048576 | L94 返回 -EINVAL，未到 L108 | `G02 E02 E14` |
| C05 截后数量关系，D L91–94（E14）、G L24（E12）、K L8（E02）、合同 L283（G02）和 O03 | FACT181 L1232–1238 | `C05.effective_range` | `d.effective` | `d.bound` | `data` | C05 L91 写回后到达 L93 | 1048320 + 256 = 1048576，等于上界 | `G02 E02 E12 E14 O03` |
| C05 截后数量关系，D L91–94（E14）、G L24（E12）、K L8（E02）、合同 L283（G02）和 O03 | DOT181 L360 | `C05.effective_range` | `d.effective` | `d.bound` | `data` | C05 L91 写回后到达 L93 | 1048320 + 256 = 1048576，等于上界 | `G02 E02 E12 E14 O03` |

源码读取与取数为静态操作。预处理、编译链接、Graphviz、设备 I/O、VM、实机和项目运行为 `NOT_RUN`。
