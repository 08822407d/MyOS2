---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
record_type: bounded_pci_class_dispatch_analysis
evidence_class: 固定源码、八例独立复算及历史来源补正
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
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/request-handoff.md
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
  H07:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 341c0ed276d6
    blob_short12: a208e4ed3c0c
    physical_lines:
    - - 4
      - 5
    - - 255
      - 259
    symbols_or_role: CORE-USER-BOUNDARIES-07；GAP-U05；tty_init 与 console (5,1)
  H54:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 341c0ed276d6
    blob_short12: 829cd760da15
    physical_lines:
    - - 4
      - 4
    - - 183
      - 189
    - - 202
      - 207
    symbols_or_role: CORE-USER-REQUEST-HANDOFF-54；RH54-A14 与 RH54-A16
  H95:
    path: agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: ee2b7f4f92fc
    blob_short12: 70f344156c84
    physical_lines:
    - - 6
      - 6
    - - 8
      - 8
    - - 40
      - 49
    symbols_or_role: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95；控制台合同主体
  H115C:
    path: agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: ee2b7f4f92fc
    blob_short12: 2cc6691f9206
    physical_lines:
    - - 4
      - 5
    - - 72
      - 76
    symbols_or_role: CORE-USER-MEMDEV-SCALAR-IO-115；三个字符设备的标量读写范围
  H115E:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 341c0ed276d6
    blob_short12: 7e4475968f89
    physical_lines:
    - - 1
      - 3
    - - 654
      - 701
    symbols_or_role: MD115-E063、E064、E065、E066、E067
  O54:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/request-handoff.md
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: f604678d9ef1
    blob_short12: 10c3534b70e9
    physical_lines:
    - - 4
      - 4
    - - 32
      - 36
    symbols_or_role: CORE-USER-REQUEST-HANDOFF-54；H03 NVMe 与 XHCI 的请求交接范围
status: final
open_questions:
- R181-01 与 R181-02 已分别补正，待本批独审逐项裁定。
- 实际活动翻译单元、工具链、候选类型及 ABI 待证。
- 实际配置读值、名称表状态、入口执行与后续设备效果待证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
historical_source_items:
  CORE-USER-BOUNDARIES-07::GAP-U05:
    identity:
      H07: 4
    content:
      H07:
      - - 5
        - 5
      - - 255
        - 259
    prior_use:
      MAIN181: 346
  CORE-USER-REQUEST-HANDOFF-54::RH54-A14:
    identity:
      H54: 4
    content:
      H54:
      - - 183
        - 189
    prior_use:
      MAIN181: 347
  CORE-USER-REQUEST-HANDOFF-54::RH54-A16:
    identity:
      H54: 4
    content:
      H54:
      - - 202
        - 207
    prior_use:
      MAIN181: 347
  CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95:
    identity:
      H95: 6
    content:
      H95:
      - - 8
        - 8
      - - 40
        - 49
    prior_use:
      MAIN181: 348
  CORE-USER-MEMDEV-SCALAR-IO-115:
    identity:
      H115C: 4
    content:
      H115C:
      - - 5
        - 5
      - - 72
        - 76
    prior_use:
      MAIN181: 349
  MD115-E063:
    context:
      H115C: 4
    identity_and_content:
      H115E:
      - - 654
        - 654
      - - 654
        - 661
    prior_use:
      MAIN181: 349
  MD115-E064:
    context:
      H115C: 4
    identity_and_content:
      H115E:
      - - 663
        - 663
      - - 663
        - 670
    prior_use:
      MAIN181: 349
  MD115-E065:
    context:
      H115C: 4
    identity_and_content:
      H115E:
      - - 672
        - 672
      - - 672
        - 679
    prior_use:
      MAIN181: 349
  MD115-E066:
    context:
      H115C: 4
    identity_and_content:
      H115E:
      - - 681
        - 681
      - - 681
        - 690
    prior_use:
      MAIN181: 349
  MD115-E067:
    context:
      H115C: 4
    identity_and_content:
      H115E:
      - - 692
        - 692
      - - 692
        - 701
    prior_use:
      MAIN181: 349
---

# PCI 类别字段、名称表与驱动入口

固定 `time@a039d9803ade`。P02 到达一次 NVMe 初始化入口，P04 到达一次 XHCI 初始化入口。P05、P06 各写名两次，循环内最后一次分别写 `USB UHCI` 与 `IPMI SMIC`。P08 走到终止项时先退出循环，名称 `Undefined` 无写入。结论限定在合同给定配置字、固定表和指定调用点。[合同题设](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L282)

## 字段从哪次读取来

`kernel_init` 的 J L288 调用 MineOS 扫描器。对于本次候选，M L193 取 V，L194–195 只用 `V & 0xffff`，等于 `0xffff` 时继续下个候选。通过后，M L197–198 取得头对象并调用头分析。头分析在 L70 同一 BDF 另读 VH，按 `VH & 0xffff` 和 `(VH >> 16) & 0xffff` 写 VendorID 与 DeviceID。L75 有其他字段读取，L80 才读 Hword，L81–84 依次用 `(Hword >> n) & 0xff`（n=0、8、16、24）写 RevisionID、ProgIF、SubClass、ClassCode。头分析正常返回后 M L200 再读 S，取 `S >> 8` 作键，舍去 S 的低八位。R L38、71 分别定位两个配置偏移。H L21、26–35 是头成员声明。Y L15、17、19 和 N L21、24、27 是候选整数类型来源。模型使用约定的 32、16、8 位无符号数及有效对象。[启动调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/init/main.c#L288) · [头分析与扫描](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L193) · [类别偏移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L71)

G 路另以给定等值的 Gword 为数值对照。G L147 调用 `pci_class`，后者在 L83 把 `&class` 交给 `pci_read_config_dword`，L84 返回该输出。题设该实参被写入 Gword，G L149 将 `Gword & 0xff` 写到 D L515 的 `revision`，G L150 将 `Gword >> 8` 写到 D L514 的 `class`。比较使用相同数值，MineOS 头读取和通用路径的两个实际调用链分别建图。[通用 helper](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L82) · [通用成员](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L514)

## 八例逐项结果

表内的位元组顺序为 RevisionID、ProgIF、SubClass、ClassCode。名字栏列全部写入，末名为循环最后一次写入。命中项用零基索引/T 物理行表示。每次普通命中各求值一次两个独立条件，两处的真次数和调用点到达次数逐例相同。右栏显示条件真次数、调用次数，顺序都是 NVMe/XHCI。[合同八例](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L282) · [表循环与两处特殊入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L203)

| 例 | V 的低半字及控制 | VH 写入 Vendor/Device | Hword 四字节 | S 键及舍去低字节 | 命中项及写名 | 最后写名 | 条件真次数；调用次数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | 0xffff · 继续下一候选 | NOT_REACHED | NOT_REACHED | NOT_REACHED | NOT_REACHED | NOT_REACHED | NOT_REACHED |
| P02 | 0x1234 · 通过 | 0x1234/0x5678 | 0x21/0x02/0x08/0x01 | 0x010802/0x21 | 8/L15 NVM IO | NVM IO | 1/0；1/0 |
| P03 | 0x1234 · 通过 | 0x1234/0x5678 | 0x01/0x03/0x08/0x01 | 0x010803/0xfe | 9/L16 NVM Admin | NVM Admin | 0/0；0/0 |
| P04 | 0x1234 · 通过 | 0xabcd/0x4321 | 0x11/0x02/0x08/0x01 | 0x0c0330/0x22 | 77/L106 USB XHCI | USB XHCI | 0/1；0/1 |
| P05 | 0x0001 · 通过 | 0x0001/0x1234 | 0xab/0x00/0x03/0x0c | 0x0c0300/0xab | 73/L102 USB、74/L103 USB UHCI | USB UHCI | 0/0；0/0 |
| P06 | 0x0001 · 通过 | 0x0001/0x1234 | 0x10/0x00/0x07/0x0c | 0x0c0700/0x10 | 81/L110 IPMI、82/L111 IPMI SMIC | IPMI SMIC | 0/0；0/0 |
| P07 | 0x0001 · 通过 | 0x0001/0x1234 | 0xa5/0x31/0x03/0x0c | 0x0c0331/0xa5 | ∅ | NO_WRITE_IN_LOOP | 0/0；0/0 |
| P08 | 0x0001 · 通过 | 0x0001/0x1234 | 0x37/0xff/0xff/0xff | 0xffffff/0x37 | ∅ | NO_WRITE_IN_LOOP | 0/0；0/0 |

独立纯算术路用 `V % 65536` 判首筛，以 65536 的商余还原 VH，以 256 的逐次商余还原 Hword，以 `S // 256` 和 `S % 256` 还原 S 的键和舍去的字节。进一步用 `ClassCode*65536 + SubClass*256 + ProgIF` 对照 G 的 class，以 `class*256 + revision` 回合 Gword。两路对七个进入主体的样例，其字段差、普通比较及调用计数差均为 0，名称与匹配索引序列逐项相等。P01 两路首筛相合，后续字段与循环均未进入，Gword 未题给。P07、P08 的空命中序列均表示循环执行而无写名，先前名称题设未给。结构化表保留每字段和计数差量。[模型前提](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L280)

| 例 | Gword | G revision / class | H 三高字节重组 | G 相对 H 的两项差 |
| --- | --- | --- | --- | --- |
| P01 | NOT_GIVEN | NOT_REACHED / NOT_REACHED | NOT_REACHED | NOT_REACHED/NOT_REACHED |
| P02 | 0x01080221 | 0x21 / 0x010802 | 0x010802 | 0/0 |
| P03 | 0x01080301 | 0x01 / 0x010803 | 0x010803 | 0/0 |
| P04 | 0x01080211 | 0x11 / 0x010802 | 0x010802 | 0/0 |
| P05 | 0x0c0300ab | 0xab / 0x0c0300 | 0x0c0300 | 0/0 |
| P06 | 0x0c070010 | 0x10 / 0x0c0700 | 0x0c0700 | 0/0 |
| P07 | 0x0c0331a5 | 0xa5 / 0x0c0331 | 0x0c0331 | 0/0 |
| P08 | 0xffffff37 | 0x37 / 0xffffff | 0xffffff | 0/0 |

P03 的 Hword 与 S 分别为 `0x01080301` 和 `0x010803fe`，都给类键 `0x010803`。低位 revision/舍去值不同，分派只命中表项 NVM Admin。P04 的 V 高半字为 `0xffff`，低半字 `0x1234` 通过筛选。随后从 VH `0x4321abcd` 写入 `0xabcd` 与 `0x4321`，从 Hword `0x01080211` 写类 `0x010802` 与 revision `0x11`。Gword 另取相同数值，G 类仍为 `0x010802`。扫描器取 S `0x0c033022` 的键 `0x0c0330`，命中 USB XHCI 并到达 M L214。[相关读数](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L286) · [分派条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L208)

## 表序与维护含义

固定表有 97 个普通项、95 个不同普通键，另有零基索引 97、T L140 的终止项。每个完成扫描的候选做 97 次普通精确比较和 98 次终止守卫检查。I 和 T 的标识全部可解析。选择普通项的规则是从零开始，先过终止条件，再比较三字节键。M L217 每次普通迭代递增，包含发生匹配的迭代。固定表的两个同值组如下。[类常量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci_ids.h#L128) · [表项顺序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/pci_ids.c#L102) · [递增与退出](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L203)

| 键 | 常量及 I 行 | T 表项行与零基索引 | 名称写入顺序 |
| --- | --- | --- | --- |
| 0x0c0300 | PCI_CLASS_SERIAL_USB L128 → PCI_CLASS_SERIAL_USB_UHCI L129 | L102/73 → L103/74 | USB → USB UHCI |
| 0x0c0700 | PCI_CLASS_SERIAL_IPMI L136 → PCI_CLASS_SERIAL_IPMI_SMIC L137 | L110/81 → L111/82 | IPMI → IPMI SMIC |

两处初始化入口都处在普通匹配的分支内。`PCI_CLASS_STORAGE_NVM_IO` 与 `PCI_CLASS_STORAGE_NVM_ADMIN` 值分别是 `0x010802` 和 `0x010803`。XHCI 只接受完整 `0x0c0330`。P07 的 `0x0c0331` 在固定表的普通项中无匹配，两个逐命中的条件均未取值。P08 的 S 产生 `0xffffff`，到终止索引时守卫为假。表内若新增同值普通项，它在顺序中再触发一次名称赋值。若新增键恰是这两个特殊值之一，每个额外同值匹配会增加一次该调用点的到达，条件是前面的调用按题给前提返回。运行时名称、调用内状态、外设活动、实际翻译单元和 ABI 待证。固定 CMake 文本 L38–70/L78–85 提供候选选项和包含路径。[特殊常量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci_ids.h#L35) · [终止行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/pci_ids.c#L140) · [选项文本](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L38)

## R181-02 历史任务标识及其原文

第 181 批独审认定三个旧标识准确，对应头行超出当时主件自身的已用来源范围。以下逐项把原头及原消费内容接回本件自己的对象索引。作者已补正，留待独审判定。H54 原有标识和 H115E 五个引文 ID 的定位同样保留。[发表版独审](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md#L194) · [181 主件的消费映射](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md#L344)

| 本件输入键 | 逐字原头 | 一并保留的原内容及 181 消费 |
| --- | --- | --- |
| H07 L4 | `followup_id: CORE-USER-BOUNDARIES-07` | L5、L255–259。GAP-U05 和 console (5,1) 的登记链，181 主件 L346。 [固定原头](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md#L4) |
| H95 L6 | `followup_id: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95` | L8、L40–49。内置输出、控制台对象与节点发布、视频准备的合同范围，181 主件 L348。 [固定原头](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md#L6) |
| H115C L4 | `followup_id: CORE-USER-MEMDEV-SCALAR-IO-115` | L5、L72–76。三个字符设备普通标量读写、位置及结果比较的合同范围，181 主件 L349。 [固定原头](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md#L4) |
| H54 L4 | `followup_id: CORE-USER-REQUEST-HANDOFF-54` | L183–189 的 RH54-A14 为 device_s.devt，L202–207 的 RH54-A16 为核内 MAJOR，181 主件 L347。[头与两条取证](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md#L4) |
| H115E L1–3 | `MD115-E063` 至 `MD115-E067` | L654–661、663–670、672–679、681–690、692–701 依序给 null、zero、full、chr_dev_init 的初始化与登记，181 主件 L349。[五条原证据](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md#L654) |

既有请求交接主件 O54 L4、32–36（`CORE-USER-REQUEST-HANDOFF-54`）涵盖 NVMe 与 XHCI 请求通知的终点和运行限界。本批承接其对象背景，本批的新证据取自 M/T/I/R/G 的类别和入口调用点。R181-01 的 C04 补正以同键记录分别交到事实件和证据件。两项各自等待裁定。[54 请求交接范围](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/request-handoff.md#L32) · [两个文档补正](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L234)
