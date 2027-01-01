---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
record_type: keyboard_scancode_consumption_analysis
evidence_class: 源码固定行、题给结果及历史边界
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-43
author_task_id: 01a2690d-4b78-7e51-9a1c-1844ed3d55d6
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
read_channel: X14 本机固定 Git 对象、本人首次 GitHub GET 与已核原始记录
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
- mykernel/arch/x86_64/myos/keyboard.c
- mykernel/arch/x86_64/include/obsolete/keyboard.h
- mykernel/arch/x86_64/include/obsolete/device.h
- mykernel/drivers/char/myos_tty.c
- mykernel/drivers/char/tty_io.c
- mykernel/include/linux/device/tty.h
- mykernel/include/linux/kernel/bits.h
- mykernel/scripts/options_flags.cmake
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-syscall-stdio-08/user-syscall-stdio.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/completion-ownership.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/81-user-completion-ownership-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
input_identities:
  I183:
    path: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 33b3c5a2c719
    physical_lines: [[2, 27], [249, 268], [272, 302]]
    use: 正式 253 的身份、八例、两路要求与证据规则
  K:
    path: mykernel/arch/x86_64/myos/keyboard.c
    commit_short12: a039d9803ade
    blob_short12: a40b5c7e56b3
    physical_lines: [[9, 24], [73, 86], [133, 141], [146, 165], [167, 279], [284, 424]]
    use: 键盘持久状态、取码契约、解析定义及两张静态表
  H:
    path: mykernel/arch/x86_64/include/obsolete/keyboard.h
    commit_short12: a039d9803ade
    blob_short12: 4cf407b6b28d
    physical_lines: [[23, 30], [48, 49]]
    use: 码宽边界、表尺寸、三种特殊值及 FLAG_BREAK
  D:
    path: mykernel/arch/x86_64/include/obsolete/device.h
    commit_short12: a039d9803ade
    blob_short12: a97a1162420f
    physical_lines: [[20, 23]]
    use: 解析器返回 char 的声明
  T:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines: [[1, 13], [66, 84]]
    use: 入口包含、暂存分配、循环、复制与返回
  F:
    path: mykernel/drivers/char/tty_io.c
    commit_short12: a039d9803ade
    blob_short12: 41084fc78b21
    physical_lines: [[92, 95], [111, 114], [156, 170]]
    use: 两张操作表及各自注册调用
  P:
    path: mykernel/include/linux/device/tty.h
    commit_short12: a039d9803ade
    blob_short12: 24b023cd1a80
    physical_lines: [[526, 530]]
    use: TTY 读回调原型
  B:
    path: mykernel/include/linux/kernel/bits.h
    commit_short12: a039d9803ade
    blob_short12: cd48aca4a178
    physical_lines: [[12, 15]]
    use: 树中的 BITS_PER_BYTE 候选定义
  FLAGS_T:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines: [[1, 85]]
    use: 固定 CMake 文本及 L41 历史金丝雀
  H07:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
    commit_short12: 792c5000c8c5
    blob_short12: a208e4ed3c0c
    physical_lines: [[4, 5], [299, 317]]
    use: 07 的原 ID、控制台读至回调与首次等待
    original_followup_id: CORE-USER-BOUNDARIES-07
    original_followup_line: 4
  H08:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-syscall-stdio-08/user-syscall-stdio.md
    commit_short12: 792c5000c8c5
    blob_short12: e6836e77cdc0
    physical_lines: [[4, 5], [34, 34], [453, 458]]
    use: 08 的原 ID 和 read 系统调用接到回调
    original_followup_id: CORE-USER-SYSCALL-STDIO-08
    original_followup_line: 4
  H53:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/completion-ownership.md
    commit_short12: 792c5000c8c5
    blob_short12: 177d375ddccf
    physical_lines: [[4, 5], [34, 35]]
    use: 53 的原 ID、完成对象与环形缓冲计数
    original_followup_id: CORE-USER-COMPLETION-OWNERSHIP-53
    original_followup_line: 4
  H53E:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/evidence.md
    commit_short12: 792c5000c8c5
    blob_short12: 4bd6fc8848ac
    physical_lines: [[4, 5], [649, 655]]
    use: 53 同一 ID，CO53-C11 的实际引用只到初次取码
    original_followup_id: CORE-USER-COMPLETION-OWNERSHIP-53
    original_followup_line: 4
  H53C:
    path: agent-workspace/lead/MYOS2-LEAD-002/81-user-completion-ownership-contract.md
    commit_short12: 09e2f34ac907
    blob_short12: 896858fcd14d
    physical_lines: [[7, 7], [92, 96]]
    use: 53 合同原 ID 和重复调用的有限范围
    original_followup_id: CORE-USER-COMPLETION-OWNERSHIP-53
    original_followup_line: 7
  H95C:
    path: agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
    commit_short12: 09e2f34ac907
    blob_short12: 70f344156c84
    physical_lines: [[6, 6], [46, 49]]
    use: 95 合同原 ID，内置控制台输出与键盘排除范围
    original_followup_id: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95
    original_followup_line: 6
  '253':
    path: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 33b3c5a2c719
    physical_lines: [[1, 337]]
    use: 正式 253 合同与完整范围
status: final
open_questions:
- MyOS2:183:U183-01 活动翻译单元、头、字符集和目标 ABI 的证据。
- MyOS2:183:U183-02 字节实际可用性、设备和并发、注册及用户侧复制的观察。
---

# 键盘扫描码怎样进入 TTY 读缓冲

七组给定输入填满了读配额。重叠的两个 Shift 必须都释放，数字键才从 `!` 恢复为 `1`。右 Ctrl、右 Alt 的按下和释放各占一个字节，Print Screen 的释放也占一个字节。第八组在第二次解析的第 5 个全局取码请求处耗尽给定输入，临时缓冲里已有一个 `61`。本批结论止于提供给复制函数的内部字节和回调返回表达式。 [已发布题设](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L249) · [解析器](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L167) · [TTY 读回调](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L66)

| 例 | count | 给定字节 | 已获得／已请求 | 解析启动／完成 | 暂存前缀 | 未用给定后缀 | counter | 复制长度／回调返回值 |
| --- | ---: | --- | ---: | ---: | --- | --- | ---: | --- |
| K01 | 2 | `1e 9e 02` | 3／3 | 3／3 | `61 31` | 空 | 2 | 2／2 |
| K02 | 2 | `2a 36 aa 02 b6 02 1e` | 6／6 | 6／6 | `21 31` | 1e | 2 | 2／2 |
| K03 | 2 | `1d 38 1e 9d b8 1e` | 6／6 | 6／6 | `61 61` | 空 | 2 | 2／2 |
| K04 | 5 | `e0 1d e0 38 1e e0 9d e0 b8` | 9／9 | 5／5 | `04 04 61 04 04` | 空 | 5 | 5／5 |
| K05 | 2 | `e0 2a e0 37 e0 b7 e0 aa 1e` | 8／8 | 2／2 | `02 02` | 1e | 2 | 2／2 |
| K06 | 1 | `e1 1d 45 e1 9d c5 1e` | 6／6 | 1／1 | `01` | 1e | 1 | 1／1 |
| K07 | 3 | `48 e0 48 3a 1e` | 5／5 | 4／4 | `38 04 61` | 空 | 3 | 3／3 |
| K08 | 2 | `1e e1 1d 45` | 4／5 | 2／1 | `61` | 空 | 1 | 未到达／未到达 |

输入与取码请求用一基位置。普通表列、平坦下标及 tmpbuf 下标用零基。数值字节用十六进制。 每例独立从六个零状态开始，固定源码 L73–78 给出初始化字面，题设定义每例起点。初始化是否实际调用、设备待多久、哪些字节确实到达、临时缓冲是否传到用户空间都需要运行证据。案例看同一读取者，暂存对象有效并遵从题给 ASCII 与八位字节，整数可表示数值。 `tty_fops.read`、`console_fops.read` 都指向 `myos_tty_read`。在 `tty_init` 中二者分别传给各自的 `cdev_init`，`cdev_add` 请求 `MKDEV(TTYAUX_MAJOR,0/1)` 各一个，只有返回 0 才抵达对应的 `myos_device_create`。 [两张表和注册调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L92) · [初始化守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L156) · [原型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/tty.h#L528)

## 普通码与 Shift

在普通分支，代码先看 `x & FLAG_BREAK` 算本次 make，再用 `x & 0x7F` 找行。当前左右 Shift 决定第一列或第二列，随后才处理本次修饰键赋值与返回清零。表列初值 0，任一 Shift 位非零才取列 1。Ctrl、Alt 位各自可更新，本次选列式只读取两个 Shift 位。K01 的 `9e` 与 `1e` 都实际读取行 `1e` 的 `'a'`，常规释放再把它清零。K03 左 Ctrl 与左 Alt 的四次动作各返回 0，两个 `1e` 都读列 0。K07 的普通 `48` 读 `'8'`，`3a` 读到两列都是零的表项。 [普通双列和状态更新](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L236) · [a 表项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L320) · [普通 48 表项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L365) · [3a 的零表项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L350)

K02 的 `2a`、`36` 把 Shift 对变为 `(1,0)`、`(1,1)`，`aa` 读行 `2a` 的列 1 后清左键，留下 `(0,1)`。下一枚 `02` 读取列 1，平坦下标 5，得 `!` 即 `21`，存入 `tmpbuf[0]`。随后 `b6` 清右键，第二枚 `02` 读取列 0，平坦下标 4，得 `1` 即 `31`，存入 `tmpbuf[1]`。配额在第 6 个字节结束，题给位置 7 的 `1e` 未消费。表中有副作用的修饰键仍先读列，再由 switch 将返回清零。 [K02 原输入](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L256) · [02 的两项字面](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L291) · [选择和赋值的先后](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L245)

## 扩展码与非零过滤

K04 依次用 `e0 1d`、`e0 38`、`1e`、`e0 9d`、`e0 b8`。四个扩展动作分别写 `ctrl_r=1`、`alt_r=1`、`ctrl_r=0`、`alt_r=0`，各得数值 4，普通 `1e` 往第三个位置写 `61`。这四个扩展分支的 make 保持局部初值 0。K07 的 `e0 48` 在 switch 默认支得数值 4，进入数组需要的 `key == 0` 判定为假。普通 `48` 和扩展 `e0 48` 的两次返回分别为 `38` 与 `04`。 [E0 右侧与默认分支](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L210) · [特殊返回常数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/obsolete/keyboard.h#L27)

K05 的 `e0 2a e0 37` 与 `e0 b7 e0 aa` 各先读首两字节，再逐次检查两个后续字节。两组匹配各写本地 `key=PRINTSCREEN` 即 2，且分别写本地 `make=1`、`make=0`。下方第二次判断 `key == 0` 均为假，普通行、列和持久修饰键分支均未进入。两次各向 TTY 提交 `02`，第二次是释放。第 8 字节后配额已满，末尾 `1e` 留在给定序列。 [K05 原输入](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L259) · [嵌套检查和第二道判断](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L186) · [非零写入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L71)

K06 先读 `e1`，把局部 key 设为 1。按顺序取后五字节 `1d 45 e1 9d c5`，与表下标 1–5 逐个匹配。循环结束时 `i=6`，make 保持初值 0，普通分支被跳过，返回的 `01` 立即填满配额。题给位置 7 的 `1e` 留下。 [E1 的控制流](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L174) · [暂停匹配表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L284)

## 未完成的取码与复制边界

K08 的首枚 `1e` 完成解析，`tmpbuf[0]=61`、`counter=1`。第二次解析取得 `e1`，已设局部 `key=1`，跟进的 `1d`、`45` 分别匹配表下标 1、2。第 5 个总取码请求对应 `i=3` 的表项，写在固定表里的期望值为 `e1`。题设未给这个请求的返回字节，比较没有结果。此时解析局部 `x=e1, i=3, key=1, make=0`，持久六状态是全零。该次循环的 `key==0`、解析器返回、TTY 非零测试与第二次写入、复制及回调返回都未到达。源式的两操作数相对求值次序未在本模型强行指定。这里的取码共提出五次、获得四个字节，解析启动两次、完成一次。 [K08 原输入](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L262) · [暂停循环](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L178) · [等待与取码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L146) · [循环和复制边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L71)

另外七例的 `counter < count` 变假，传给 `copy_to_user(buf,tmpbuf,counter)` 的长度等于表中的配额。它的返回保存在 `cplen`，本函数接着释放临时缓冲，以 `return counter` 返回。题设仅允许运算到正常返回，复制返回具体值及用户地址中的实际字节未获观察。此处的 counter 是临时缓冲产出量。 [复制、释放及返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L80)

## 修改表项时影响哪些样例

改普通行 `02` 的第二列会先影响 K02 位置 4 这次候选，改第一列会同时涉及 K01 和 K02 的最后一次数字候选。普通 `48` 表项的修改影响 K07 的第一个候选，扩展 `e0 48` 经默认分支取 `OTHERKEY`。修改 `PRINTSCREEN` 的非零值会直接改变 K05 提交的两个字节。若将特殊值改为零，`key==0` 还会改变后续路径，需重算普通分支及配额停止点。修改 TTY 的非零过滤则可改变终止前的取码次数。静态配置已查到固定选项，该分析未把树中文本等同于活动编译配置。 [普通与扩展共用的第二道判断](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L236) · [特殊值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/obsolete/keyboard.h#L27) · [配额条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L71) · [固定编译选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L38)

## 既有工作与本批新范围

| 输入键 | 原任务标识及头行 | 本件所用正文 |
| --- | --- | --- |
| H07 | `CORE-USER-BOUNDARIES-07` L4 | 控制台读到 myos_tty_read、初取字节与等待边界；第 299–317 行。 [原标识](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md#L4) · [正文](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md#L299) |
| H08 | `CORE-USER-SYSCALL-STDIO-08` L4 | 从系统调用分派到 file_ops 回调；第 34、453–458 行。 [原标识](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-syscall-stdio-08/user-syscall-stdio.md#L4) · [正文](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-syscall-stdio-08/user-syscall-stdio.md#L453) |
| H53 | `CORE-USER-COMPLETION-OWNERSHIP-53` L4 | 完成对象、等待队列头计数、键盘缓冲计数各有归属；第 34–35 行。 [原标识](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/completion-ownership.md#L4) · [正文](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/completion-ownership.md#L34) |
| H53E | `CORE-USER-COMPLETION-OWNERSHIP-53` L4 | 旧窗 CO53-C11 的引用到首次取码；第 649–655 行。 [原标识](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/evidence.md#L4) · [正文](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/evidence.md#L649) |
| H53C | `CORE-USER-COMPLETION-OWNERSHIP-53` L7 | 旧合同把解析上游限于证明重复调用的直接位置；第 92–96 行。 [原标识](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/81-user-completion-ownership-contract.md#L7) · [正文](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/81-user-completion-ownership-contract.md#L92) |
| H95C | `CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95` L6 | 旧合同涵盖内置控制台登记和输出，明定键盘不在专题内；第 46–49 行。 [原标识](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md#L6) · [正文](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md#L46) |

本批独立重算了每个分支的实际取码位置、本地值和非零写入。按固定的设计 lead 本主线目录 786 路径、正式执行父本工单目录 1,252 路径逐字检索，两处对 `keycode_map_normal`、`pausebreak_scode`、`FLAG_BREAK`、`PRINTSCREEN` 各为零文件命中。对 `kbd_parse_scancode` 的相同搜索分别为 0 和 5。此结论仅指固定路径及精确词，旧成果供范围导航。本批逐次表及两路全结果在事实件，十二个定义体窗和双图原字节核验在证据件。 [本批所用前序索引](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L245)
