---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
record_type: positioned_tty_source_report
evidence_class: 给定七案、四处直接调用、真实显示待证
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-44
author_task_id: 01a26942-658b-7201-9e9b-aa559a90beac
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
status: final
open_questions: [R183-01 在站为 OPEN / 待独立审查。, 实际活动头、工具链和目标 ABI 待证。, 真实诊断调用、帧缓冲步长和格式、并发及实际显示待证。]
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
- mykernel/drivers/char/myos_tty.c
- mykernel/arch/x86_64/myos/keyboard.c
- mykernel/arch/x86_64/include/obsolete/keyboard.h
- mykernel/include/obsolete/printk.h
- mykernel/include/linux/device/tty.h
- mykernel/drivers/char/tty_io.c
- mykernel/klib/font.c
- mykernel/arch/x86_64/myos/LVT_timer.c
- mykernel/arch/x86_64/kernel/hpet.c
- mykernel/init/main.c
- mykernel/lib/printf/vsprintf.c
- mykernel/lib/string/string.c
- mykernel/scripts/options_flags.cmake
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-console-registration-output-95/console-registration-output.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-framebuffer-mapping-96/framebuffer-mapping.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-irq-registration-dispatch-101/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/fixtures/fx_jiffies.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/MANIFEST.md
- agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
input_identities:
  I184:
    path: agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
    commit_short12: bb6bf400ba90
    blob_short12: aa836c756007
    physical_lines:
    - [4, 4]
    - [208, 250]
    use: 七案及过往覆盖的正式约束
    historical_identity:
      followup_id:
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
        physical_line: 4
  T:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines:
    - [6, 16]
    - [66, 84]
    - [86, 110]
    - [112, 172]
    - [174, 240]
    use: 绘字、定点写者、普通路径和 R183-01 的暂存
  K:
    path: mykernel/arch/x86_64/myos/keyboard.c
    commit_short12: a039d9803ade
    blob_short12: a40b5c7e56b3
    physical_lines:
    - [24, 28]
    - [41, 44]
    - [73, 86]
    - [95, 140]
    - [167, 191]
    - [236, 260]
    - [272, 293]
    - [333, 347]
    use: 两处键盘调用、左右 Shift 和固定表项
  KH:
    path: mykernel/arch/x86_64/include/obsolete/keyboard.h
    commit_short12: a039d9803ade
    blob_short12: 4cf407b6b28d
    physical_lines:
    - [23, 30]
    - [48, 49]
    use: 行列尺寸、释放掩码和数组声明
  P:
    path: mykernel/include/obsolete/printk.h
    commit_short12: a039d9803ade
    blob_short12: 8106e4fcb018
    physical_lines:
    - [34, 41]
    - [47, 62]
    use: 颜色、几何、坐标和缓冲指针类型
  TTY:
    path: mykernel/include/linux/device/tty.h
    commit_short12: a039d9803ade
    blob_short12: 24b023cd1a80
    physical_lines:
    - [529, 534]
    use: 三个相关接口原型
  V:
    path: mykernel/drivers/char/tty_io.c
    commit_short12: a039d9803ade
    blob_short12: 41084fc78b21
    physical_lines:
    - [183, 184]
    - [193, 205]
    use: 全局 Pos 的生产处
  F:
    path: mykernel/klib/font.c
    commit_short12: a039d9803ade
    blob_short12: e3953c261e16
    physical_lines:
    - [3, 7]
    - [41, 45]
    - [60, 64]
    - [77, 84]
    use: 按字节下标定位六个字体初始化行
  LVT:
    path: mykernel/arch/x86_64/myos/LVT_timer.c
    commit_short12: a039d9803ade
    blob_short12: ea7efddd45ea
    physical_lines:
    - [16, 19]
    - [31, 41]
    - [43, 53]
    use: 条件、格式、定点参数和源码注册
  HP:
    path: mykernel/arch/x86_64/kernel/hpet.c
    commit_short12: a039d9803ade
    blob_short12: ad0180bcd975
    physical_lines:
    - [523, 537]
    - [539, 554]
    use: 守卫、格式、定点参数和源码注册
  INIT:
    path: mykernel/init/main.c
    commit_short12: a039d9803ade
    blob_short12: 06a900f8d509
    physical_lines:
    - [281, 295]
    use: HPET 调试开关在启动路径中的置真赋值
  FMT:
    path: mykernel/lib/printf/vsprintf.c
    commit_short12: a039d9803ade
    blob_short12: 7a3786ed49c0
    physical_lines:
    - [2775, 2791]
    - [2823, 2847]
    use: 候选格式化实现的终止、返回与 size
  LEN:
    path: mykernel/lib/string/string.c
    commit_short12: a039d9803ade
    blob_short12: cbb2752bc8b2
    physical_lines:
    - [473, 486]
    use: 候选 strlen 的首个 NUL 边界与编译守卫
  FLAGS_T:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines:
    - [1, 85]
    use: 固定选项文本和整行见证
  H95C:
    path: agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 70f344156c84
    physical_lines:
    - [6, 6]
    - [46, 48]
    - [76, 81]
    - [88, 94]
    use: 95 对普通写者的范围，排除定点写者
    historical_identity:
      followup_id:
        value: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95
        physical_line: 6
  H95:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-console-registration-output-95/console-registration-output.md
    commit_short12: e6afac9fce0a
    blob_short12: 275df6f63533
    physical_lines:
    - [4, 4]
    - [23, 27]
    - [59, 75]
    - [111, 123]
    use: 普通写者、字体、对象和行跨度的既有证据边界
    historical_identity:
      followup_id:
        value: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95
        physical_line: 4
  H96:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-framebuffer-mapping-96/framebuffer-mapping.md
    commit_short12: e6afac9fce0a
    blob_short12: 6f5b7651b9e3
    physical_lines:
    - [4, 4]
    - [80, 86]
    use: 行/像素跨度、映射与 95 的旧待证
    historical_identity:
      followup_id:
        value: CORE-USER-FRAMEBUFFER-MAPPING-96
        physical_line: 4
  H101:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-irq-registration-dispatch-101/evidence.md
    commit_short12: e6afac9fce0a
    blob_short12: db62e13ebfac
    physical_lines:
    - [4, 4]
    - [676, 695]
    use: 101 的 LVT 静态调用锚
    historical_identity:
      followup_id:
        value: CORE-USER-IRQ-REGISTRATION-DISPATCH-101
        physical_line: 4
  FX:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/fixtures/fx_jiffies.c
    commit_short12: e6afac9fce0a
    blob_short12: 9893a9731dcd
    physical_lines:
    - [1, 8]
    - [15, 18]
    use: 只读宿主桩及自述来源；只记次数
  FXM:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/MANIFEST.md
    commit_short12: e6afac9fce0a
    blob_short12: ef8b44145152
    physical_lines:
    - [2, 5]
    use: 宿主桩所属核心工单标识，不赋 followup_id
    historical_identity:
      packet_id:
        value: MYOS2-LEAD-002-CORE-CHECK-01
        physical_line: 4
  I183:
    path: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 33b3c5a2c719
    physical_lines:
    - [4, 4]
    - [249, 268]
    use: T02 的 K02 题源
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  B183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md
    commit_short12: e6afac9fce0a
    blob_short12: 4d53fa201e7e
    physical_lines:
    - [4, 4]
    - [158, 175]
    - [185, 193]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  A183:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
    commit_short12: bb6bf400ba90
    blob_short12: 592bce451de7
    physical_lines:
    - [28, 28]
    - [75, 83]
    - [88, 88]
    - [195, 199]
    use: 补正到站身份和必需的审阅门限
    historical_identity:
      adoption_followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 28
      signed_followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 88
---

# 定点 TTY 输出的光标与字形

退格移动局部列，擦除时从共享列和局部行取坐标。末列绘完后递增共享行，下一次绘字仍引用局部行。单个 TAB 可以多次绘制，T05 的一字节在原局部行先画两格，再从列零画四格。以下结论限固定源码和七个给定请求。 [定点写者](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L174) · [七个固定请求](https://github.com/08822407d/MyOS2/blob/bb6bf400ba90/agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md#L234)

## 七个请求

格坐标、源下标从零计，字节用十六进制。源读取求值按 C 表达式出现并实际求值的次数统计，同一下标可多次求值。写入计数以题给 32 位元素为单位。每例独立从 6,144 个初值元素开始，均落到函数末尾 `void`。

| 例 | 不同输入下标数／读求值／迭代 | 依次绘字，字节及格坐标 | 末局部／末共享 | 累积写／不同元素 | 末色前景／背景／初值 |
| --- | --- | --- | --- | --- | --- |
| T01 | 0/0/0 | 无 | (5, 1)／(2, 0) | 0/0 | 0/0/0 |
| T02 | 3/12/3 | 21 (1, 1) → 31 (2, 1) → 00 (3, 1) | (4, 1)／(9, 2) | 384/384 | 0/0/0 |
| T03 | 2/6/2 | 20 (2, 2) → 41 (5, 2) | (6, 2)／(2, 1) | 256/256 | 0/0/0 |
| T04 | 2/8/2 | 41 (11, 1) → 42 (0, 1) | (1, 1)／(3, 3) | 256/256 | 0/0/0 |
| T05 | 1/3/6 | 20 (10, 1) → 20 (11, 1) → 20 (0, 1) → 20 (1, 1) → 20 (2, 1) → 20 (3, 1) | (4, 1)／(2, 1) | 768/768 | 0/0/0 |
| T06 | 2/5/2 | 41 (0, 0) | (1, 0)／(8, 1) | 128/128 | 0/0/0 |
| T07 | 3/10/3 | 41 (6, 2) → 20 (6, 2) → 31 (6, 2) | (7, 2)／(6, 1) | 384/128 | 0/0/0 |

### 修改光标或续画时要复看哪些结果

- T03 的退格把局部 `LX` 从 6 变为 5，空格实际用 `SX=2, LY=2`，A 再按 `LX=5, LY=2` 画。若改变擦除横坐标的来源，将改变第一格的元素集合以及是否会被后续 A 覆盖。共享坐标 `SX=2, SY=1` 都保持。 [退格实参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L194)
- T04 的 A 先画在 `(11,1)`。列达到 12 后共享 `SY` 从 2 变为 3，`LX` 清零，`LY` 仍是 1，B 在 `(0,1)`。变更横向回卷的纵向写对象会改变共享行和后续纵向实参，还会影响纵向比较。T06 则由 LF 把 `LY` 从 3 推到 4，经过纵向比较归零，后续 A 画在 `(0,0)`。 [两个判界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L224)
- T05 第一次取输入下标 0，制表余量由 6 降到 5，尾增令 `count=1`。五次续画在长度门左侧为假时由 `line` 保持进循环，每次先令 count 由 1 到 0 再尾增回 1。第二次绘制发生在 `(11,1)`，之后共享 `SY=1` 恰好等于当前 `LY=1`，写入对象是共享 `Pos.YPosition`。改变续画门会影响格数、覆盖、count 和余量终点。 [续画及边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L181)
- T07 中三次依次把 A、空格和 `1` 写到 `(6,2)`。每个字形的两种颜色都写入，最后一笔覆盖同一 128 个元素，剩 19 个前景和 109 个背景。若退格坐标来源或后续光标变化，三笔可能分布到不同格。T02 的空字节处于显式长度内，按普通字节取字体 `00`，形成 128 次背景赋值。 [固定字形 1](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/klib/font.c#L63) · [逐位写色](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L95)

## 四处源码调用

在固定 time 的 `mykernel/` 933 个非树项中，精确词命中五个文件六行。以下四处是调用，另两行是 T L174 定义和 TTY L532 原型。列出的守卫是就近源码条件，实际入口和画面需分别取证。 [原型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/tty.h#L532) · [固定构建文本](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L38)

| 谁调用和何时到达 | 对象、有效内容及实参长度 | 起始格和颜色 |
| --- | --- | --- |
| K L115–121 的 `keyboard_handler` 在取 `x` 后直接进 L95–113 的 `keycode_debug`。键盘初始化 L80–82 提交该 IRQ 回调。 | 32 字节清零数组，格式 `%s : (K:%02x) `。释放位选择 `Key Up` 或 `Key Down`。`strlen(buf)` 取到首个 NUL 前，格式化的返回值未传给写者。 | 释放 `(18,0)`，其余 `(0,0)`，BLACK/GREEN。 [调用处](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L95) |
| K L133–140 的 `keycode_parser` 循环，每次解析调用返回后直接写。L84–86 的启动片段为注释。 | 一个 `char key`，地址 `&key`，长度 1，值来自解析返回，源码形状没有零值过滤。 | `(0,32)`，BLACK/GREEN。线程是否创建、调度、运行待证。 [线程函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L133) |
| HPET 回调 L525–536 执行计数和 `do_timer(1)` 后受 `DEBUG_show_jiffies` 守卫。开关定义为 false，另见启动路径 L291–292 写 true，HP L552–553 给出 IRQ 注册。 | 20 字节清零数组，格式 `(HPET: %08ld)   ` 及当时 `jiffies`，可见前缀受终止字符和容量限制。传 `sizeof(buf)=20`，长度内的 NUL 及剩余字节也会交给写者。 | `(36,0)`，BLACK/GREEN。 [HPET 调用与守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/hpet.c#L524) · [启动路径赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/init/main.c#L291) |
| LVT 回调 L31–40 先增加 `lvt_count`，再检查 `lvt_count % SCALE == 0`，L16 定义 SCALE=100，L48–50 给出注册。 | 30 字节清零数组，格式 `(LVT_timer: %ld)` 及商，可见前缀与实参 `sizeof(buf)=30` 各自计量。长度内残余字节随调用交给写者。 | `(60,0)`，BLACK/GREEN。 [LVT 回调](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/LVT_timer.c#L31) |

定点函数接收按值的 `unsigned int XPosition,YPosition`，从全局 `Pos` 取几何、地址和共享坐标。固定格式化源码候选在 size 内保证到终止字符，所需长度与已存前缀各自计量。画字先于本轮末尾边界调整。真实调用要先有足够的分辨率、跨度、对象和合法整数运算，尤其是调用点指定列 18、36、60 或行 32 时。七例的单写者和紧凑数组由题给定。 [Pos 类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/obsolete/printk.h#L47) · [初始化](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L193) · [终止及返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2780) · [长度定义候选](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L473) · [绘字函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L86)

## 既有覆盖与本批补正

| 原位置及任务标识 | 消费正文 | 本件使用处 |
| --- | --- | --- |
| `CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95` L6 | L46–48 第 95 批范围定义，明确排除定点写者 | 四处调用及既有覆盖。 [历史原件](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md#L6) |
| `CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95` L4 | L23–27、59–75、111–123 普通写者与 Pos.lock、字形、先绘后归一化和步长限制 | 光标与几何。 [历史原件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-console-registration-output-95/console-registration-output.md#L4) |
| `CORE-USER-FRAMEBUFFER-MAPPING-96` L4 | L80–86 可见宽度与物理行距、像素格式及映射预算分列 | 光标与几何。 [历史原件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-framebuffer-mapping-96/framebuffer-mapping.md#L4) |
| `CORE-USER-IRQ-REGISTRATION-DISPATCH-101` L4 | L676–695 LVT 条件及整个 30 字节实参 | LVT 调用。 [历史原件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-irq-registration-dispatch-101/evidence.md#L4) |
| `CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183` L4 | L158–175、185–193 两次 K02 的暂存前缀与复制可见性边界 | T02 题源。 [历史原件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md#L4) |

固定设计基点的同词复查只含 lead 主线子树 789 项和 exec 工单子树 1258 项。前者命中 133 合同，后者命中 101 的源码引文与只数次数的宿主桩，桩所属核心工单 `MYOS2-LEAD-002-CORE-CHECK-01` 在其索引 L4。 [宿主桩文本](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/fixtures/fx_jiffies.c#L15) · [宿主件索引](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/MANIFEST.md#L4)

183 位于扫描码到 `myos_tty_read` 的内部暂存路径。T02 的 `21 31` 由合同作为直接写者输入，与最后一个 00 同按显式长度处理。内部暂存和真实诊断输出之间的字节运输需要独立观察。R183-01 的双图补正候选明确区分零基行号、行起和元素下标，第四、第六次的平坦下标分别为 5 和 4。作者保持 `OPEN / 待独审`。 [K02 固定题表](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L256) · [183 已采纳裁定](https://github.com/08822407d/MyOS2/blob/bb6bf400ba90/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md#L195) · [证据件](evidence.md)

完整本地 P9、项目运行及实际画面为 `NOT_RUN`。
