---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-DEVICE-NUMBER-FIELDS-181
record_type: bounded_static_analysis
evidence_class: 固定 C 源码、先行记录和题给整数的两路复算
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
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md
input_identities:
  C251:
    path: agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 19b18b7871fe
    blob_short12: 09d94413b4d8
    physical_lines:
    - - 244
      - 287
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
  H07:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 341c0ed276d6
    blob_short12: a208e4ed3c0c
    physical_lines:
    - - 5
      - 5
    - - 255
      - 259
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
  H95:
    path: agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: ee2b7f4f92fc
    blob_short12: 70f344156c84
    physical_lines:
    - - 8
      - 8
    - - 40
      - 49
  H115C:
    path: agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: ee2b7f4f92fc
    blob_short12: 2cc6691f9206
    physical_lines:
    - - 5
      - 5
    - - 72
      - 76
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
status: final
open_questions:
- 实际活动头、整数模型及目标工具链待证。
- 实际登记、设备号、设备创建及后续状态待证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
historical_items_read:
  CORE-USER-BOUNDARIES-07::GAP-U05:
    input_key: H07
    physical_lines:
    - - 255
      - 259
  CORE-USER-REQUEST-HANDOFF-54::RH54-A14:
    input_key: H54
    physical_lines:
    - - 183
      - 189
  CORE-USER-REQUEST-HANDOFF-54::RH54-A16:
    input_key: H54
    physical_lines:
    - - 202
      - 207
  CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95:
    input_key: H95
    physical_lines:
    - - 40
      - 49
  CORE-USER-MEMDEV-SCALAR-IO-115:
    input_key: H115C
    physical_lines:
    - - 72
      - 76
  CORE-USER-MEMDEV-SCALAR-IO-115::MD115-E063:
    input_key: H115E
    physical_lines:
    - - 654
      - 661
  CORE-USER-MEMDEV-SCALAR-IO-115::MD115-E064:
    input_key: H115E
    physical_lines:
    - - 663
      - 670
  CORE-USER-MEMDEV-SCALAR-IO-115::MD115-E065:
    input_key: H115E
    physical_lines:
    - - 672
      - 679
  CORE-USER-MEMDEV-SCALAR-IO-115::MD115-E066:
    input_key: H115E
    physical_lines:
    - - 681
      - 690
  CORE-USER-MEMDEV-SCALAR-IO-115::MD115-E067:
    input_key: H115E
    physical_lines:
    - - 692
      - 701
---

# 字符设备编号与磁盘次设备号

内核头给次号留 20 位，单独使用的 UAPI 头给次号留 8 位。五个字符设备的登记实参沿内核 20 位表达式求值。显式主号的五个磁盘案例中，C02 和 C05 的尾端等于独占上界，均抵达赋号。C03 在区间判断早返，C04 在数量检查早返。以下均为固定 `time` 源码与第 251 号合同给定整数的静态关系。

## 两套字段和类型

| 项目 | K 内部头 `_LINUX_KDEV_T_H` | U UAPI 头 `_UAPI_LINUX_KDEV_T_H` |
| --- | --- | --- |
| 条件 | L2–5 包含 UAPI 头，L7–12 定义核内三式 | L2–5 给出头守卫和 `#ifndef __KERNEL__`，L10–13 给出三式 |
| 次字段 | 20 位，`MINORMASK = ((1U << MINORBITS) - 1)`，值 `0x000fffff`，类型 `unsigned int` | 8 位，掩码字面量 `0xff` 原为 `int` |
| 主号 | `((unsigned int) ((dev) >> MINORBITS))`，显式转换在右移之后 | `((dev)>>8)`，无主号掩码及显式类型转换 |
| 次号 | `((unsigned int) ((dev) & MINORMASK))`，显式转换在按位与之后 | `((dev) & 0xff)`，掩码随无符号操作数转为 `unsigned int` |
| 拼接 | `(((ma) << MINORBITS) \| (mi))` | `((ma)<<8 \| (mi))` |
| 题给解码类型 | 以无符号 32 位值右移或取低位，两个结果均为 `unsigned int` | 以同样的无符号 32 位值右移或取低位，两个结果也均为 `unsigned int` |

模型取 32 位 `int` 与 `unsigned int`。Y L8、29–32 的非汇编候选 `dev_t` 经 `__kernel_dev_t` 与 `u32`、I L11–19 的 `__u32`、N L14、26–27 的 `unsigned int`，得到无符号 32 位接收类型。五个字符设备和三个到赋号的磁盘案例，拼接使用非负 `int` 实参，左移值与拼接结果都处于 `int` 可表示范围，宏式类型为 `int`。赋入或传给 `dev_t` 时值保持，类型转为该模型的 `unsigned int`。两条拼接式都把原次号直接送入按位或。数学逆算要求次号在本组字段内且主号移位在本题给定位宽及类型下可表示。本模型 U 的解码右移最多保留剩余 24 位，K 剩余 12 位。

F L38–51、57–70、78–85 给出内核 C 选项、`-D__KERNEL__` 字面量与包含目录。表中的 K 情境取 `__KERNEL__` 已定义，U 情境取其未定义且单独用 U 头。一次实际翻译的活动头、宏与 ABI 仍待证。K L14–82 的格式化及多套磁盘编码例子逐行带源码注释，本批计算只取 L7–12。来源键 K/U/F/Y/I/N 均可从本件头部取回。

## 五个具名字符设备

J L11 给出 `MEM_MAJOR=1`，J L19 给出 `TTYAUX_MAJOR=5`。M L170、174、175 无局部配置守卫，三个表项分别把 `null`、`zero`、`full` 与 `null_fops`、`zero_fops`、`full_fops` 放在索引 3、5、7。M L186–206 用 `int minor` 遍历表，复制 `devlist[minor]`，空名在 L194–195 跳过。具名项先给 cdev 设置名字，按 `MKDEV(MEM_MAJOR, minor)` 产生一个局部 `dev_t devt`，初始化对象后调用 `cdev_add(&memdev.cdev, devt, 1)`。其返回非零进入诊断，返回零才把同一个局部 `devt` 交给 `myos_device_create(mem_class, devt, memdev.name)`。循环完毕沿 L206 进入 `tty_init`。

T L151、156–170 给出两个独立对象。B01 的 `tty_cdev` 绑 `tty_fops`，名称是 `tty`。L160 与 L163 两处分别把 `(TTYAUX_MAJOR, 0)` 送入宏。B02 的 `console_cdev` 绑 `console_fops`，名称是 `console`。L167 与 L170 两处分别用 `(TTYAUX_MAJOR, 1)`。两次登记的范围实参都为 1。每个对象各按其登记返回值选诊断或设备创建调用，第二次宏求值属于该对象的零返回分支。两个调用接口的号值形参都是 `dev_t`，见 Q L25、V L992。T 的两处宏求值结果是 `int`，各在传参时转为 `dev_t`。

| 例 | 名称与取数来源 | 主号／次号 | K 表达式／整数算术 | K 解码两路 | U 对照表达式／整数算术 | U 解码两路 |
| --- | --- | ---: | --- | --- | --- | --- |
| A01 | null，J L11、M L170 | 1／3 | `0x00100003`／`0x00100003` | (1,3)／(1,3) | `0x00000103`／`0x00000103` | (1,3)／(1,3) |
| A02 | zero，J L11、M L174 | 1／5 | `0x00100005`／`0x00100005` | (1,5)／(1,5) | `0x00000105`／`0x00000105` | (1,5)／(1,5) |
| A03 | full，J L11、M L175 | 1／7 | `0x00100007`／`0x00100007` | (1,7)／(1,7) | `0x00000107`／`0x00000107` | (1,7)／(1,7) |
| B01 | tty，J L19、T L159–163 | 5／0 | `0x00500000`／`0x00500000` | (5,0)／(5,0) | `0x00000500`／`0x00000500` | (5,0)／(5,0) |
| B02 | console，J L19、T L166–170 | 5／1 | `0x00500001`／`0x00500001` | (5,1)／(5,1) | `0x00000501`／`0x00000501` | (5,1)／(5,1) |

第一路照移位、按位或、按位与原式。第二路用 `major × 2^宽度 + minor` 编码，然后用相同基数取非负整数商和余数。两组每例的编码差均为 0，主次解码差均为 (0,0)。额外以 B02 的 K 号值作 U 的无符号解码输入，两路各得主号 `0x5000`（20480）、次号 1，差为 (0,0)。U 各列只表示同一数对的头文件模型，设备登记消费的是 K 号值。真实用户态库、节点建立及设备 I/O 待证。

## 显式主号与次号半开区间

G L86–98 的 `major`、`first_minor`、`minors` 均为 `int`。本题五行都给出 `major=8` 与可供取字段的 `disk`、`part0`、`ddev`。D L74 先用 G L151 的 `disk_to_dev` 取得 `&disk->part0->bd_device`。D L84 确认非零主号，再于 L85 测零数量。非零时在 L88 检查与 `DISK_MAX_PARTS`（G L24，`int` 256）的关系，若超过，L91 把 256 写回 `disk->minors`。L93 用写回后的有效字段做加法，两个 `int` 的和在给定五行中可表示。右侧 `MINORMASK + 1` 为 `unsigned int`，数值 1048576，比较时左侧非负的 `int` 和转成 `unsigned int`。严格大于才在 L94 返回 `-EINVAL`。

| 例 | 首号／初数 | L91 写回／有效数 | 实际 L93 左侧和、与上界关系 | 独立区间检查 | 执行去向 |
| --- | ---: | ---: | --- | --- | --- |
| C01 | 256／1 | 无／1 | 257，小于 | 1 ≤ 剩余 1048320 | L108 赋值，L109 调用 |
| C02 | 1048575／1 | 无／1 | 1048576，等于 | 1 ≤ 剩余 1 | L108 赋值，L109 调用 |
| C03 | 1048575／2 | 无／2 | 1048577，大于 | 2 > 剩余 1 | L94 早返，L108／109 未到达 |
| C04 | 1048560／0 | 未到达／未进入区间处理 | 不求值 | 数量为零先拒绝 | L86 早返，L108／109 未到达 |
| C05 | 1048320／300 | 256／256 | 1048576，等于 | 256 ≤ 剩余 256 | L108 赋值，L109 调用 |

独立区间算法先判非零，再取有效数量，用 `有效数量 ≤ 2^20 - first_minor` 判断半开区间能否容纳。C04 的数量字段仍为 0，后续有效数量和 C 源的加法均未求值。题给输入的数学和为 1048560。C05 若直接使用 300，形式上的和为 1048620，比上界多 44，会改变区间判定。源路与独立算法的五行去向、实际写回和已求和字段一致，已比较的数值差为零。

| 放行例 | D L108 按位式／独立进位式 | G L160 相同字段的独立比较 | K 回拆两路 |
| --- | --- | --- | --- |
| C01 | `0x00800100`／`0x00800100` | `0x00800100`，差 0 | (8,256)／(8,256) |
| C02 | `0x008fffff`／`0x008fffff` | `0x008fffff`，差 0 | (8,1048575)／(8,1048575) |
| C05 | `0x008fff00`／`0x008fff00` | `0x008fff00`，差 0 | (8,1048320)／(8,1048320) |

通过后 D L106 设置对象名，L108 赋 `ddev->devt`（V L552 的 `dev_t`），L109 把该对象传给 `device_add`（V L825）。赋值与 G L159–161 的 `disk_devt` 是各自的拼接表达式，两图只以“相同字段”标识比较关系。C03/C04 的编码、helper 比较和回拆均未到达。取证止于 L109，动态主号、负号或溢出输入、硬件、扫描和回调均在题给模型之外。

## 与历史记录的重合

| 原条目标识 | 本件固定来源 | 本件消费范围 |
| --- | --- | --- |
| `CORE-USER-BOUNDARIES-07::GAP-U05` | H07 L255–259 | console 的 (5,1) 及已有登记链的定位 |
| `CORE-USER-REQUEST-HANDOFF-54::RH54-A14`、`CORE-USER-REQUEST-HANDOFF-54::RH54-A16` | H54 L183–189、202–207 | `dev_t` 成员及核内 `MAJOR` 的既有取证 |
| `CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95` | H95 L40–49 | 控制台输出、节点发布和视频准备的既有合同范围 |
| `CORE-USER-MEMDEV-SCALAR-IO-115`、`MD115-E063` 至 `MD115-E067` | H115C L72–76、H115E L654–701 | 既有普通读写范围，三个表项与 `chr_dev_init` 的已有引文 |

第 181 批的数值、表达式和条件从表内固定源码重取。新增内容为两套编码逐例对照、五个具名设备的实参及分支、五种显式主号下的磁盘区间与赋值对照。
