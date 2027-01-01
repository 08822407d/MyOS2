---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
record_type: source_quotes_and_frozen_graph_comparison
evidence_class: 十二个定义窗、普通定位、独立算术、C04 原件及两份冻结图的字节复取
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-42
author_task_id: 01a268e0-ba91-7372-9b1c-cea516557d67
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
read_channel: 专用检出中的固定 Git 对象与本机作者原记录。远端基线取 GitHub GET 留存。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- mykernel/init/main.c
- mykernel/arch/x86_64/myos/MineOS_PCI.c
- mykernel/arch/x86_64/myos/MineOS_PCI.h
- mykernel/include/linux/device/pci_ids.h
- mykernel/drivers/pci/pci_ids.c
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
- mykernel/block/genhd.c
- mykernel/include/linux/block/genhd.h
- mykernel/include/linux/kernel/kdev_t.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
input_identities:
  G01:
    path: agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: c52b3fdee126
    physical_lines:
    - - 278
      - 297
    symbols_or_role: 八例固定输入、两路及图关系
  G02:
    path: agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: c52b3fdee126
    physical_lines:
    - - 230
      - 258
    - - 299
      - 367
    symbols_or_role: 前轮裁定与补正、证据窗、继承、发表约定
  J:
    path: mykernel/init/main.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 06a900f8d509
    physical_lines:
    - - 261
      - 261
    - - 270
      - 289
    symbols_or_role: kernel_init；scan_PCI_devices 声明、调用及相邻顺序
  M:
    path: mykernel/arch/x86_64/myos/MineOS_PCI.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 94adb94f7e6f
    physical_lines:
    - - 39
      - 46
    - - 57
      - 85
    - - 176
      - 179
    - - 183
      - 219
    symbols_or_role: Read_PCI_Config、analysis_PCI_Config、scan_PCI_devices
  H:
    path: mykernel/arch/x86_64/myos/MineOS_PCI.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 2196214e9d7c
    physical_lines:
    - - 16
      - 35
    - - 69
      - 73
    symbols_or_role: PCI_Header_00；Read_PCI_Config 与 analysis_PCI_Config
  I:
    path: mykernel/include/linux/device/pci_ids.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 337d6cd98111
    physical_lines:
    - - 10
      - 161
    symbols_or_role: pci_ids_s、pci_idnames 声明及表中全部常量
  T:
    path: mykernel/drivers/pci/pci_ids.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 49bf00cecb6a
    physical_lines:
    - - 1
      - 141
    symbols_or_role: PCI_ID_NAME；pci_idnames 全初始化
  R:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: c94ea649681d
    physical_lines:
    - - 38
      - 39
    - - 71
      - 74
    symbols_or_role: PCI_VENDOR_ID、PCI_DEVICE_ID、PCI_CLASS_REVISION 偏移
  G:
    path: mykernel/drivers/pci/probe.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: e808a2e9aa98
    physical_lines:
    - - 80
      - 85
    - - 111
      - 115
    - - 147
      - 150
    symbols_or_role: pci_class、pci_setup_device
  D:
    path: mykernel/include/linux/device/pci.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: ea7f708f9879
    physical_lines:
    - - 500
      - 516
    symbols_or_role: pci_dev::class、pci_dev::revision
  Y:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 101d49bbd30f
    physical_lines:
    - - 11
      - 11
    - - 13
      - 19
    symbols_or_role: u8、u16、u32 候选别名
  N:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 14802a5ae5f4
    physical_lines:
    - - 14
      - 14
    - - 20
      - 27
    symbols_or_role: __u8、__u16、__u32 候选底层类型
  FLAGS_TIME:
    path: mykernel/scripts/options_flags.cmake
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines:
    - - 1
      - 85
    symbols_or_role: CMAKE_C_FLAGS 字节金丝雀及固定配置文本
  C251:
    path: agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 19b18b7871fe
    blob_short12: 09d94413b4d8
    physical_lines:
    - - 273
      - 287
    symbols_or_role: 第 181 批显式磁盘五例及两路要求
  C04D:
    path: mykernel/block/genhd.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 605a982b099a
    physical_lines:
    - - 72
      - 74
    - - 84
      - 94
    - - 106
      - 109
    symbols_or_role: myos_device_add_disk；对象已取、零守卫、后续范围与调用
  C04G:
    path: mykernel/include/linux/block/genhd.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 6d9b3ba5295b
    physical_lines:
    - - 24
      - 24
    - - 94
      - 96
    - - 151
      - 151
    - - 159
      - 161
    symbols_or_role: DISK_MAX_PARTS、gendisk 成员、disk_to_dev、disk_devt
  C04K:
    path: mykernel/include/linux/kernel/kdev_t.h
    branch: time
    commit_short12: a039d9803ade
    blob_short12: bf05dd06471e
    physical_lines:
    - - 7
      - 12
    symbols_or_role: MINORBITS、MINORMASK、主次号算式
  MAIN181:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: f604678d9ef1
    blob_short12: e6a81cadd00f
    physical_lines:
    - - 174
      - 225
    - - 232
      - 282
    - - 324
      - 350
    symbols_or_role: 历史来源表、消费映射、C04 与三项原定位
  FACT181:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: f604678d9ef1
    blob_short12: d27f8feacdc4
    physical_lines:
    - - 939
      - 977
    symbols_or_role: C04 原字段、源序、数值和可达性
  EVID181:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: f604678d9ef1
    blob_short12: 630578d66c02
    physical_lines:
    - - 449
      - 459
    symbols_or_role: C04 两路原证据与表注
  REV181:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 35ba6a779da5
    physical_lines:
    - - 56
      - 86
    - - 186
      - 200
    - - 218
      - 230
    - - 267
      - 295
    symbols_or_role: 主线采纳前言，具名原件两处补正与 C04
  FACT182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
    version: 182 作者冻结原字节
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: ad291d2c0da0
    physical_lines:
    - - 2370
      - 2483
    - - 2485
      - 3022
    symbols_or_role: graph.nodes 与 graph.edges 原行段
  DOT182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
    version: 182 作者冻结原字节
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: c9097f8cd628
    physical_lines:
    - - 176
      - 213
    - - 215
      - 267
    symbols_or_role: 有向图节点及边原语句
status: final
open_questions:
- R181-01 与 R181-02 已分别补正，待本批独审逐项裁定。
- 实际活动翻译单元、工具链、候选类型及 ABI 待证。
- 实际配置读值、名称表状态、入口执行与后续设备效果待证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
---

# 源码证据、独立算术与两份冻结图复核

十二窗按固定对象的物理行保留原始 TAB、空行和行末 LF。G01、G02 与 O 键用于合同、声明、全表和条件的普通定位。每项可从本件来源索引回取。[合同窗口标准](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L299)

## E01　启动链在给定函数中出现扫描调用点。

[VERIFIED mykernel/init/main.c::kernel_init]
```c
	scan_PCI_devices();
```

J L288–288，21 字节、1 个 TAB、1 个 LF，SHA-256 短12 `f90b6db8a834`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/init/main.c#L288)

## E02　初次读取 ID，低十六位全一时继续枚举。

[VERIFIED mykernel/arch/x86_64/myos/MineOS_PCI.c::scan_PCI_devices]
```c
				value = Read_PCI_Config(bus, device, function, PCI_VENDOR_ID);
				if((value & 0xffff) == 0xffff)	//NVMe_PCI_HBA.VendorID
					continue;
```

M L193–195，141 字节、14 个 TAB、3 个 LF，SHA-256 短12 `d8abfe0a0f04`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L193)

## E03　取得对象并调用头分析，返回后另读类别键。

[VERIFIED mykernel/arch/x86_64/myos/MineOS_PCI.c::scan_PCI_devices]
```c
				struct PCI_Header_00 *PCI_HDR = kzalloc(sizeof(struct PCI_Header_00), GFP_KERNEL);
				analysis_PCI_Config(PCI_HDR, bus, device, function);

				u32 CCSCPIF = Read_PCI_Config(bus, device, function, PCI_CLASS_REVISION) >> 8;
```

M L197–200，228 字节、12 个 TAB、4 个 LF，SHA-256 短12 `c4444908cd4e`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L197)

## E04　另读 ID 并分别赋高低两个半字。

[VERIFIED mykernel/arch/x86_64/myos/MineOS_PCI.c::analysis_PCI_Config]
```c
	value = Read_PCI_Config(bus,device,function,0x00);
	PCI_HDR->VendorID = value & 0xffff;
	PCI_HDR->DeviceID = (value >> 16) & 0xffff;
```

M L70–72，134 字节、3 个 TAB、3 个 LF，SHA-256 短12 `0985bb374d6b`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L70)

## E05　头字段按位移和掩码分得四个数值字节。

[VERIFIED mykernel/arch/x86_64/myos/MineOS_PCI.c::analysis_PCI_Config]
```c
	value = Read_PCI_Config(bus,device,function,0x08);
	PCI_HDR->RevisionID = value & 0xff;
	PCI_HDR->ProgIF = (value >> 8) & 0xff;
	PCI_HDR->SubClass = (value >> 16) & 0xff;
	PCI_HDR->ClassCode = (value >> 24) & 0xff;
```

M L80–84，216 字节、5 个 TAB、5 个 LF，SHA-256 短12 `96160b3cffcc`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L80)

## E06　通用帮助函数把输出实参接得的完整字返回。

[VERIFIED mykernel/drivers/pci/probe.c::pci_class]
```c
	u32 class;
	pci_read_config_dword(dev, PCI_CLASS_REVISION, &class);
	return class;
```

G L82–84，84 字节、3 个 TAB、3 个 LF，SHA-256 短12 `9693d15586e8`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L82)

## E07　调用帮助函数，给通用对象保存 revision 及三字节 class。

[VERIFIED mykernel/drivers/pci/probe.c::pci_setup_device]
```c
	class = pci_class(dev);

	dev->revision = class & 0xff;
	dev->class = class >> 8;		    /* upper 3 bytes */
```

G L147–150，108 字节、5 个 TAB、4 个 LF，SHA-256 短12 `12ab2ca6dfb1`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L147)

## E08　宏展开分别初始化类值和名字。

[VERIFIED mykernel/drivers/pci/pci_ids.c::PCI_ID_NAME]
```c
#define PCI_ID_NAME(id, str)   { .class = id, .name = str }
```

T L3–3，60 字节、0 个 TAB、1 个 LF，SHA-256 短12 `8dc4fb4a0bfb`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/pci_ids.c#L3)

## E09　零基索引先检查终止值，普通条目再精确比较。

[VERIFIED mykernel/arch/x86_64/myos/MineOS_PCI.c::scan_PCI_devices]
```c
				int idname_idx = 0;
				while ((idname = &pci_idnames[idname_idx])->class != 0xFFFFFF)
				{
					if (CCSCPIF == idname->class)
```

M L203–206，132 字节、17 个 TAB、4 个 LF，SHA-256 短12 `b9f061ac0660`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L203)

## E10　匹配时写名。NVM I/O 精确相等进入 NVMe 调用点。

[VERIFIED mykernel/arch/x86_64/myos/MineOS_PCI.c::scan_PCI_devices]
```c
						PCI_HDR->devtype_name = idname->name;

						if (CCSCPIF == PCI_CLASS_STORAGE_NVM_IO)
							NVMe_init(PCI_HDR);
```

M L208–211，119 字节、19 个 TAB、4 个 LF，SHA-256 短12 `41a329426f17`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L208)

## E11　XHCI 精确相等进入对应调用点。普通条目之后索引继续增长。

[VERIFIED mykernel/arch/x86_64/myos/MineOS_PCI.c::scan_PCI_devices]
```c
						if (CCSCPIF == PCI_CLASS_SERIAL_USB_XHCI)
							XHCI_init(PCI_HDR);
					}

					idname_idx++;
```

M L213–217，102 字节、23 个 TAB、5 个 LF，SHA-256 短12 `0269aa037592`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L213)

## E12　共用类别／修订字偏移为 0x08。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_CLASS_REVISION]
```c
	#define PCI_CLASS_REVISION			0x08	/* High 24 bits are class, low 8 revision */
```

R L71–71，80 字节、5 个 TAB、1 个 LF，SHA-256 短12 `1d8fb238d7a4`。[固定原窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L71)

## 普通定位

| 键 | 所用输入及物理行 | 用途 |
| --- | --- | --- |
| G01 | G01 L278–297 | 给定 BDF、V/VH/Hword/S，Gword 同 Hword 数值及条件 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L278) |
| G02 | G02 L234–258, L334–358 | 两项文档补正及双图复取 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L230) |
| O01 | J L261, L270–289 | 启动路径与声明位置 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/init/main.c#L261) |
| O02 | M L39–46, L57–85, L176–179, L183–219 | 读取接口范围，头分析返回、候选循环及未展开部分 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L39) |
| O03 | H L21, L26–35, L69–73 | 头 ID 类型、四个字节成员及写名指针 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.h#L16) |
| O04 | I L14–18, L23–161 | 表元素声明及全量常量；同值组、特判值与附近键 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci_ids.h#L10) |
| O05 | T L5–141 | 有序名字初始化、两处同值组及终止项 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/pci_ids.c#L1) |
| O06 | R L38–39, L71–74 | ID 与类别字段的偏移宏 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L38) |
| O07 | D L500–516 | 通用对象的 class 与 revision 类型 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L500) |
| O08 | Y L11, L13–19 | u8/u32 候选别名 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11) |
| O09 | N L14, L20–27 | 底层候选无符号类型 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L14) |
| O10 | G L80–85, L111–115, L147–150 | 通用 helper 函数与上层定义，用题给输出字条件化 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L80) |
| O11 | FLAGS_TIME L1–85 | 固定选项文件的配置范围，未作活动翻译判断 [固定源码或合同](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L1) |

## 八例的可复算记录

第一路在 V 初筛通过时，按 M 的位移、掩码和守卫逐条扫描。第二路从 V 的 65536 取余开始，用整数商余独立拆字段，并按 `256^2 * ClassCode + 256 * SubClass + ProgIF` 合成头类别。通用 Gword 从同一给定值独立取 `divmod(Gword,256)` 并回合，执行关系见代码证据。两个查表过程分别按线性 while 与独立有序多值索引复算。独立表解析从 I 的实际十六进制常量和 T 的逐项文本建立关系，两路全部 97 条和终止行的顺序、值、索引、名称、原常量行相等。普通值共 95 个，未解析数 0，标识清单为空。每个正常完成查表的候选经历 97 个可比较表项，随后在 `索引 97、T L140` 查得终止类值 `0xffffff`。G01 的 P01 没有 Gword。[定义全集](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci_ids.h#L23) · [初始化](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/pci_ids.c#L5) · [遍历](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L203)

| 例 | V mod 65536 | VH 回合 | Hword 回合 | S 回合 | Gword 回合 | G revision / class | S 相对 H 的类差 / 低字节差 |
| --- | ---: | --- | --- | --- | --- | --- | --- |
| P01 | 0xffff | NOT_REACHED | NOT_REACHED | NOT_REACHED | NOT_REACHED | NOT_REACHED / NOT_REACHED | NOT_EVALUATED |
| P02 | 0x1234 | 0x56781234 | 0x01080221 | 0x01080221 | 0x01080221 | 0x21 / 0x010802 | [0, 0] |
| P03 | 0x1234 | 0x56781234 | 0x01080301 | 0x010803fe | 0x01080301 | 0x01 / 0x010803 | [0, 253] |
| P04 | 0x1234 | 0x4321abcd | 0x01080211 | 0x0c033022 | 0x01080211 | 0x11 / 0x010802 | [719662, 17] |
| P05 | 0x0001 | 0x12340001 | 0x0c0300ab | 0x0c0300ab | 0x0c0300ab | 0xab / 0x0c0300 | [0, 0] |
| P06 | 0x0001 | 0x12340001 | 0x0c070010 | 0x0c070010 | 0x0c070010 | 0x10 / 0x0c0700 | [0, 0] |
| P07 | 0x0001 | 0x12340001 | 0x0c0331a5 | 0x0c0331a5 | 0x0c0331a5 | 0xa5 / 0x0c0331 | [0, 0] |
| P08 | 0x0001 | 0x12340001 | 0xffffff37 | 0xffffff37 | 0xffffff37 | 0x37 / 0xffffff | [0, 0] |

| 例 | S 的独立键 / 余数 | 有序命中（零基索引 / T 行） | 名称序列与最后写值 | 每个特判求值、为真及入口次数（NVMe/XHCI） | 两路差及来源 |
| --- | --- | --- | --- | --- | --- |
| P01 | NOT_REACHED / NOT_REACHED | NOT_REACHED | NOT_REACHED | NOT_REACHED | 守卫差 0。后续未求值。E02 |
| P02 | 0x010802 / 0x21 | 8/L15 NVM IO | NVM IO；末写 NVM IO | 1/1；1/0；1/0 | 字段及计数差 0，索引与名称序列相合。E03–E12、O04/O05/O07 |
| P03 | 0x010803 / 0xfe | 9/L16 NVM Admin | NVM Admin；末写 NVM Admin | 1/1；0/0；0/0 | 字段及计数差 0，索引与名称序列相合。E03–E12、O04/O05/O07 |
| P04 | 0x0c0330 / 0x22 | 77/L106 USB XHCI | USB XHCI；末写 USB XHCI | 1/1；0/1；0/1 | 字段及计数差 0，索引与名称序列相合。E03–E12、O04/O05/O07 |
| P05 | 0x0c0300 / 0xab | 73/L102 USB、74/L103 USB UHCI | USB → USB UHCI；末写 USB UHCI | 2/2；0/0；0/0 | 字段及计数差 0，索引与名称序列相合。E03–E12、O04/O05/O07 |
| P06 | 0x0c0700 / 0x10 | 81/L110 IPMI、82/L111 IPMI SMIC | IPMI → IPMI SMIC；末写 IPMI SMIC | 2/2；0/0；0/0 | 字段及计数差 0，索引与名称序列相合。E03–E12、O04/O05/O07 |
| P07 | 0x0c0331 / 0xa5 | ∅ | ∅；末写 NO_WRITE_IN_LOOP | 0/0；0/0；0/0 | 字段及计数差 0，索引与名称序列相合。E03–E12、O04/O05/O07 |
| P08 | 0xffffff / 0x37 | ∅ | ∅；末写 NO_WRITE_IN_LOOP | 0/0；0/0；0/0 | 字段及计数差 0，索引与名称序列相合。E03–E12、O04/O05/O07 |

NVM I/O 与 Admin 的普通条目分别由 I L35、36 解析为 `0x010802`、`0x010803`，对应 T L15、16。XHCI 为 I L132、T L106。P07 的键 `0x0c0331` 经全部普通项精确比较无匹配，它介于 XHCI 和 USB Device `0x0c03fe` 之间，邻项分别在 I L132–133、T L106–107。P08 虽取等于终止类值的键，普通 `CCSCPIF == idname->class` 比较在该次守卫中未到达。P07/P08 的名称先前值题设未给，P01 未进入查表。[相关宏值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci_ids.h#L128) · [普通与终止项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/pci_ids.c#L102)

| 同值键 | 宏原位与展开 | 表行及零基索引 | 源序和独立有序表共同写入 |
| --- | --- | --- | --- |
| 0x0c0300 | I L128 PCI_CLASS_SERIAL_USB=0x0c0300；I L129 PCI_CLASS_SERIAL_USB_UHCI=0x0c0300 | T L102/73；T L103/74 | USB → USB UHCI |
| 0x0c0700 | I L136 PCI_CLASS_SERIAL_IPMI=0x0c0700；I L137 PCI_CLASS_SERIAL_IPMI_SMIC=0x0c0700 | T L110/81；T L111/82 | IPMI → IPMI SMIC |

## R181-01　C04 补正

C251 L282 的主号 8、首号 1048560、请求数 0 保持。C04D L74 取到对象，L84–86 先判零并返回。C04G L94–96 给字段类型，L151 给对象取得式，C04K L7–8 给 20 位独占容量的数学依据。独立区间路在非零守卫处停止。静态可算量单列，两路在守卫之后的有效量和余量均标未求值。181 原事实 L964 和原证据 L456 由各自原件辨认，独审的发表版 L192 明定补正范围。[原题](https://github.com/08822407d/MyOS2/blob/19b18b7871fe/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L282) · [零数量守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L84) · [181 原事实](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml#L964) · [181 原证据](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md#L456) · [发表版裁定](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md#L192)

```yaml
R181_01_C04_correction:
  qualified_id: CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01
  case: C04
  status: OPEN
  author_disposition: PENDING_INDEPENDENT_REVIEW
  input:
    major: 8
    first_minor: 1048560
    minors: 0
  field_types:
    major: int
    first_minor: int
    minors: int
  mathematics:
    origin: C251 题给值的数学运算与 C04K 独占容量。两路的实际控制流求值见各自记录。
    input_sum: 1048560
    capacity: 1048576
    capacity_minus_input_first: 16
  source_order:
    physical_order:
    - 74
    - 84
    - 85
    - 86
    object_obtained: true
    explicit_major_guard_taken: true
    zero_count_guard_taken: true
    early_return: -EINVAL
    return_line: 86
    count_writeback: false
    minors_field_after_path: 0
    effective_count: NOT_EVALUATED
    remaining_capacity: NOT_EVALUATED
    quantity_within_remaining: NOT_EVALUATED
    source_sum: NOT_EVALUATED
    c_addition_type: NOT_EVALUATED
    c_comparison_types: NOT_EVALUATED
    comparison_upper_bound: NOT_EVALUATED
    comparison_relation: NOT_EVALUATED
    reached_devt_assignment: false
    reached_device_add_call: false
    assigned_number: NOT_EVALUATED
    helper_comparison: NOT_EVALUATED
    kernel_decode: NOT_EVALUATED
  independent_interval:
    first_step: 先判数量非零
    nonzero_guard_passed: false
    early_reject: ZERO_COUNT
    effective_count: NOT_EVALUATED
    remaining_capacity: NOT_EVALUATED
    quantity_within_remaining: NOT_EVALUATED
    reached_devt_assignment: false
  field_deltas:
    assignment_reach_source_minus_independent: 0
    effective_count: NOT_EVALUATED
    remaining_capacity: NOT_EVALUATED
    quantity_within_remaining: NOT_EVALUATED
    source_sum: NOT_EVALUATED
    assigned_number: NOT_EVALUATED
    helper_comparison: NOT_EVALUATED
  evidence_keys:
    contract:
      G02:
      - - 234
        - 246
      C251:
      - - 273
        - 287
    source:
      C04D:
      - - 72
        - 74
      - - 84
        - 94
      - - 106
        - 109
      C04G:
      - - 24
        - 24
      - - 94
        - 96
      - - 151
        - 151
      - - 159
        - 161
      C04K:
      - - 7
        - 12
    prior_files:
      MAIN181:
      - - 329
        - 329
      - - 332
        - 332
      - - 340
        - 340
      FACT181:
      - - 939
        - 977
      EVID181:
      - - 449
        - 459
    published_review:
      REV181:
      - - 76
        - 86
      - - 188
        - 192
      - - 220
        - 230
```

## 两份冻结图的逐字段回读

分别从作者冻结后的事实件 YAML 根下 `graph` 与 DOT 的引号属性和两端语句取值。下表的物理行分别在两个原件内。执行提交由之后 G04 绑定。节点按 ID 核对 id、label、kind。边按 ID 核对 id、source、target、kind、condition、value_expr、evidence_keys，证据键按记录顺序核对。

| 原件 | Git Blob 短12 | 节点物理行 | 边物理行 | 节点 / 边 | 重复节点 / 边 | 悬空端点 / 未解证据键 |
| --- | --- | --- | --- | --- | --- | --- |
| facts-and-boundaries.yaml | ad291d2c0da0 | L2370–2483 | L2485–3022 | 38/53 | 0/0 | 0/0 |
| kernel-pci-class-dispatch-paths.dot | c9097f8cd628 | L176–213 | L215–267 | 38/53 | 0/0 | 0/0 |

| 对象 | 仅 YAML | 仅 DOT | 各字段差异数 |
| --- | ---: | ---: | --- |
| nodes | 0 | 0 | id=0，label=0，kind=0 |
| edges | 0 | 0 | id=0，source=0，target=0，kind=0，condition=0，value_expr=0，evidence_keys=0 |

下面的每条边从两个原件分别提取。P04 保留两次读值分离及实际调用点，P05 取第二次写名，P08 取终止判定。

| 边 / 原件物理行 | 起点 → 终点 | 种类 | 条件 | 值式 | 证据键 |
| --- | --- | --- | --- | --- | --- |
| `p04.same_word` · YAML L2879–2889 | `m.h` → `p04.same` | model_comparison | P04 使用同一给定值 | Hword=Gword=0x01080211 | G01 E05 E06 E07 |
| `p04.same_word` · DOT L256–256 | `m.h` → `p04.same` | model_comparison | P04 使用同一给定值 | Hword=Gword=0x01080211 | G01 E05 E06 E07 |
| `p04.to_generic` · YAML L2890–2900 | `p04.same` → `g.word` | model_comparison | P04 独立 G 路的输出条件 | Gword=0x01080211；G class=0x010802，revision=0x11 | G01 E06 E07 O07 |
| `p04.to_generic` · DOT L257–257 | `p04.same` → `g.word` | model_comparison | P04 独立 G 路的输出条件 | Gword=0x01080211；G class=0x010802，revision=0x11 | G01 E06 E07 O07 |
| `p04.separate_read` · YAML L2901–2910 | `m.s` → `m.key` | data | P04；头分析已返回且 S=0x0c033022 | S >> 8 = 0x0c0330；舍弃 0x22 | G01 E03 E12 |
| `p04.separate_read` · DOT L258–258 | `m.s` → `m.key` | data | P04；头分析已返回且 S=0x0c033022 | S >> 8 = 0x0c0330；舍弃 0x22 | G01 E03 E12 |
| `p04.xh_call` · YAML L2911–2923 | `m.xh_pred` → `m.xh_call` | call | P04；S 的键匹配 T L106 且等于 0x0c0330 | M L214 到达 XHCI_init 一次；NVMe 入口零次 | G01 E09 E10 E11 O04 O05 |
| `p04.xh_call` · DOT L259–259 | `m.xh_pred` → `m.xh_call` | call | P04；S 的键匹配 T L106 且等于 0x0c0330 | M L214 到达 XHCI_init 一次；NVMe 入口零次 | G01 E09 E10 E11 O04 O05 |
| `p05.second_write` · YAML L2949–2961 | `m.name` → `p05.second` | data | P05；键 0x0c0300，索引 74，T L103 | devtype_name=USB UHCI；循环内最后一次写名 | G01 E09 E10 E11 O04 O05 |
| `p05.second_write` · DOT L262–262 | `m.name` → `p05.second` | data | P05；键 0x0c0300，索引 74，T L103 | devtype_name=USB UHCI；循环内最后一次写名 | G01 E09 E10 E11 O04 O05 |
| `p08.sentinel_guard` · YAML L3000–3010 | `t.end_guard` → `p08.sentinel` | control | P08；索引 97，T L140，idname->class == 0xFFFFFF | CCSCPIF=0xffffff；while 条件为假，跳过普通比较和名称写入 | G01 E03 E09 O05 |
| `p08.sentinel_guard` · DOT L266–266 | `t.end_guard` → `p08.sentinel` | control | P08；索引 97，T L140，idname->class == 0xFFFFFF | CCSCPIF=0xffffff；while 条件为假，跳过普通比较和名称写入 | G01 E03 E09 O05 |
| `p08.exit` · YAML L3011–3022 | `p08.sentinel` → `t.stop` | control | P08 终止行守卫为假 | 本候选没有写 Undefined，两个入口次数为 0 | G01 E09 E10 E11 O05 |
| `p08.exit` · DOT L267–267 | `p08.sentinel` → `t.stop` | control | P08 终止行守卫为假 | 本候选没有写 Undefined，两个入口次数为 0 | G01 E09 E10 E11 O05 |

Graphviz、设备访问、项目脚本和运行均为 `NOT_RUN`。静态对照止于头和通用成员赋值、循环文字赋值与驱动入口调用点。
