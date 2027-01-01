---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
record_type: source_evidence_and_frozen_graph_roundtrip
evidence_class: 十二窗、八例两路和两个冻结成品图的原字节比较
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
- mykernel/arch/x86_64/myos/keyboard.c
- mykernel/arch/x86_64/include/obsolete/keyboard.h
- mykernel/arch/x86_64/include/obsolete/device.h
- mykernel/drivers/char/myos_tty.c
- mykernel/drivers/char/tty_io.c
- mykernel/include/linux/device/tty.h
- mykernel/include/linux/kernel/bits.h
- agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
- mykernel/scripts/options_flags.cmake
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
input_identities:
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
  I183:
    path: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 33b3c5a2c719
    physical_lines: [[2, 27], [249, 268], [272, 302]]
    use: 正式 253 的身份、八例、两路要求与证据规则
  FLAGS_T:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines: [[1, 85]]
    use: 固定 CMake 文本及 L41 历史金丝雀
  G183_YAML:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
    version: 183 作者冻结候选原字节
    blob_short12: 5a1a5e51327b
    sha256_short12: 17a26948872a
    physical_lines: [[1841, 1939], [1941, 2367]]
    use: 本件实际读取图节点与边；先冻结，再分别解析
  G183_DOT:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
    version: 183 作者冻结候选原字节
    blob_short12: f034459e30d8
    sha256_short12: 2b234b6efa7a
    physical_lines: [[95, 127], [129, 173]]
    use: 本件实际读取图节点与边；先冻结，再分别解析
status: final
open_questions:
- MyOS2:183:U183-01 活动翻译单元、头、字符集和目标 ABI 的证据。
- MyOS2:183:U183-02 字节实际可用性、设备和并发、注册及用户侧复制的观察。
---

# 键盘扫描码的引文与复算证据

输入与取码请求用一基位置。普通表列、平坦下标及 tmpbuf 下标用零基。数值字节用十六进制。 源证据、题设、独立算术模型和运行缺项分别记账。本件十二项为定义体原字节。本批无外部事实引文，普通定位与解释不计为定义窗。 [固定题表与证据规则](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L249)

## 十二个定义体引文

### E01

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
	x = kbd_get_scancode();
	
	if(x == 0xE1)	//pause break;
```

先取得首字节给 x，再判断是否等于 0xe1。 定义 L167–279，引文 L174–176，57 字节、4 TAB、3 LF，含 LF 的 SHA-256 短12 `b0bbbea660dc`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L174)

### E02

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
		key = PAUSEBREAK;
		for(i = 1;i<6;i++)
			if(kbd_get_scancode() != pausebreak_scode[i])
			{
```

先赋 PAUSEBREAK，再从 i=1 起逐次调用取码并与表项比较。 定义 L167–279，引文 L178–181，95 字节、10 TAB、4 LF，含 LF 的 SHA-256 短12 `d1dad4f542ae`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L178)

### E03

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
					if(kbd_get_scancode() == 0x37)
					{
						key = PRINTSCREEN;
						make = 1;
					}
```

第二道匹配为 0x37，成立时写 PRINTSCREEN 和 make=1。外层 0xe0 守卫另见 K L193。 定义 L167–279，引文 L194–198，91 字节、27 TAB、5 LF，含 LF 的 SHA-256 短12 `54bc0449b757`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L194)

### E04

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
				if(kbd_get_scancode() == 0xE0)
					if(kbd_get_scancode() == 0xAA)
					{
						key = PRINTSCREEN;
						make = 0;
```

释放支的嵌套测试依次匹配 0xe0、0xaa，成功后写 PRINTSCREEN 和 make=0。 定义 L167–279，引文 L202–206，119 字节、26 TAB、5 LF，含 LF 的 SHA-256 短12 `b05c0e17dffe`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L202)

### E05

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
			case 0x1d: // press right ctrl
				ctrl_r = 1;
				key = OTHERKEY;
				break;
```

E0 0x1d 支写 ctrl_r=1 并给 key 写 OTHERKEY。 定义 L167–279，引文 L210–213，81 字节、15 TAB、4 LF，含 LF 的 SHA-256 短12 `51ce1ecfa52c`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L210)

### E06

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
		make = (x & FLAG_BREAK ? 0:1);

		keyrow = &keycode_map_normal[(x & 0x7F) * MAP_COLS];
```

由 FLAG_BREAK 算 make，由 x 的低七位选择零基双列表行起点。 定义 L167–279，引文 L241–243，89 字节、4 TAB、3 LF，含 LF 的 SHA-256 短12 `63e149cd9e2b`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L241)

### E07

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
		if(shift_l || shift_r)
			column = 1;

		key = keyrow[column];
```

双 Shift 的或条件把 column 改为 1，之后读选定列。 定义 L167–279，引文 L245–248，65 字节、7 TAB、4 LF，含 LF 的 SHA-256 短12 `8581b78881e7`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L245)

### E08

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
		switch(x & 0x7F)
		{
			case 0x2a:	//SHIFT_L:
				shift_l = make;
				key = 0;
```

左 Shift 按常规行号分派时把 make 写入 shift_l，将本次 key 归零。 定义 L167–279，引文 L250–254，81 字节、16 TAB、5 LF，含 LF 的 SHA-256 短12 `43496781f6b1`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L250)

### E09

[VERIFIED mykernel/arch/x86_64/myos/keyboard.c::kbd_parse_scancode]
```c
			default:
				if(!make)
					key = 0;
				break;
```

普通 switch 默认支只在 !make 时把 key 清零。 定义 L167–279，引文 L272–275，51 字节、16 TAB、4 LF，含 LF 的 SHA-256 短12 `41465a995c4d`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L272)

### E10

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_read]
```c
	while (counter < count)
	{
		char key = kbd_parse_scancode();
		if (key != 0)
```

配额未满才调用解析器，测试该调用返回的 key 是否为零。 定义 L66–84，引文 L71–74，79 字节、6 TAB、4 LF，含 LF 的 SHA-256 短12 `24870dc79d09`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L71)

### E11

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_read]
```c
		if (key != 0)
		{
			tmpbuf[counter] = key;
			counter++;
		}
```

key 非零时才在旧 counter 处写入并递增。 定义 L66–84，引文 L74–78，64 字节、12 TAB、5 LF，含 LF 的 SHA-256 短12 `9edc4c0f31a9`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L74)

### E12

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_read]
```c
	cplen = copy_to_user(buf, tmpbuf, counter);
	kfree(tmpbuf);

	return counter;	
```

从缓冲复制 counter 字节，保存复制返回至 cplen，释放后返回 counter。 定义 L66–84，引文 L80–83，80 字节、4 TAB、4 LF，含 LF 的 SHA-256 短12 `e77b2fa36a2b`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L80)

## 普通定位与来源

| 键 | 固定位置 | 消费范围 |
| --- | --- | --- |
| OH | H L23–30, L48–49 | 0x80 行、两列、三个特殊值 1/2/4、释放掩码 0x80。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/obsolete/keyboard.h#L23) |
| OD | D L20–23 | kbd_parse_scancode 的 char 原型。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/obsolete/device.h#L20) |
| OP | P L526–530 | myos_tty_read 的原型。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/tty.h#L526) |
| OB | B L12–15 | 候选 BITS_PER_BYTE；位宽按题设。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bits.h#L12) |
| OF | F L92–95, L111–114, L156–170 | tty/console 操作表及 cdev_init、cdev_add、条件创建调用。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L92) |
| OG | K L146–165 | 每次取得字节的代码边界，含等待、尾指针及缓冲计数。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L146) |
| OS | K L24, L73–78 | 六个文件域状态、初始化按六个零，案例独立零起。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L24) |
| OK | K L167–174, L176–191, L192–239, L241–279 | 局部初值、首字节及二次守卫、各分支余项、返回。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L167) |
| OPA | K L178–185, L284 | 暂停表意义和循环 i 值。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L178) |
| OM | K L285–290, L291, L319–320, L333, L346, L348–350, L365, L423–424 | 双列表定义与本批每一个实际普通行，末行限表边界。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L285) |
| OT | T L1–13, L66–84 | 回调及其临时缓冲、计数器、过滤、复制、返回。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L1) |
| OFLAGS | FLAGS_T L7–23, L38–51, L57–70, L75–85 | 固定选项和包含路径文本，活动翻译仍待证。 [固定位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L7) |

E0 的后续分支按 K L186–234 回读。二次 `key==0` 的真假及普通表的实际访问分别按 K L236–279 核。K08 在该守卫以前停在模型边界。所有普通表行的原初始化次序从 K L285–424 核定。FLAGS_T 的 CMake 文本没有作为本批活动编译的证据。 [解析定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L167) · [表定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L285)

## 两路逐案复算

A 路逐个按 C 源的控制顺序从首字节读到返回，手工确定匹配、前后状态、出值及每次继续还是结束。B 路从 H 取数组尺寸及值，实取 K 中普通表逐行两项、Pause 序列、E0 的具名分支与默认键。B 路分组后用除 128 的商余重建 make 与行号，以两 Shift 之和是否大于零来选列，另对候选流执行配额和非零过滤。B 的分组超出配额时不作为实际消费。完整规范化的对照范围是每次输入位置、字节、请求与返回、make/key、状态、表索引及选中值、写入索引／计数和请求小计，共 979 个标量，差异为 0。局部说明型字段由上述结果加固定定位生成。详情在事实件各例的 `path_a_source_order` 与 `path_b_grouped`。 [两路要求与前提](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L249) · [尺寸及常量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/obsolete/keyboard.h#L23) · [原字面表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L284)

| 例 | 核对标量 | 差异 | B 路独立分段（读完的字节） | B 路返回列 |
| --- | ---: | ---: | --- | --- |
| K01 | 104 | 0 | `1e / 9e / 02` | 61 / 00 / 31 |
| K02 | 196 | 0 | `2a / 36 / aa / 02 / b6 / 02` | 00 / 00 / 00 / 21 / 00 / 31 |
| K03 | 195 | 0 | `1d / 38 / 1e / 9d / b8 / 1e` | 00 / 00 / 61 / 00 / 00 / 61 |
| K04 | 153 | 0 | `e0 1d / e0 38 / 1e / e0 9d / e0 b8` | 04 / 04 / 61 / 04 / 04 |
| K05 | 76 | 0 | `e0 2a e0 37 / e0 b7 e0 aa` | 02 / 02 |
| K06 | 51 | 0 | `e1 1d 45 e1 9d c5` | 01 |
| K07 | 130 | 0 | `48 / e0 48 / 3a / 1e` | 38 / 04 / 00 / 61 |
| K08 | 74 | 0 | `1e / e1 1d 45` | 61 / 尚无返回 |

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

- **K02**。A 路取码分组 `2a / 36 / aa / 02 / b6 / 02`。前三组先读 `2a` 行 0 列下标 84、`36` 行 1 列下标 109、`2a` 行 1 列下标 85，再写六状态中 Shift 对 `(1,0)/(1,1)/(0,1)`。第四组按此状态查 `02` 的 `'1'/'!'`，零基列 1、平坦下标 5，得 `21` 写下标 0。第五组读 `36` 行 1 列下标 109，再清右 shift。第六组查同一 `02` 的列 0、下标 4，得 `31` 写下标 1。解析返回 `00 00 00 21 00 31`，计数序列 0、0、0、1、1、2，尾字节 1e 在位置 7。B 路从 `aa / 128` 得商 1 余数 42，并算 `02` 在当前 Shift 和为 1 的情况下落下标 5；从 `b6` 的商 1 余数 54 清后，下一次落下标 4。 [K02 的题给字节](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L256) · [两次 Shift 与选列的根据](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L241)
- **K05**。第一次 x 由 `e0` 改为 `2a`，检查位置 3、4 的 `e0 37`；第二次 x 由 `e0` 改为 `b7`，检查位置 7、8 的 `e0 aa`。另两次取值不重写 x。两次分别写局部 make 为 1、0，key=2 使实际第二道 `key==0` 为假，六持久状态全零。B 路匹配两个四字节组，候选均为 `02`，索引 0、1，计数 1、2，位置 9 的 `1e` 未消费。两次源式的普通 make／普通行、列、数组读取均未求值。 [K05 的题给字节](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L259) · [两次嵌套匹配与守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L192) · [暂存更新](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L73)
- **K08**。第一次实际返回 `61` 并写索引 0。第二次取得位置 2 的 `e1`，先写本地 `key=1`，按 i=1、2 取得位置 3 的 `1d` 和位置 4 的 `45`，两次不等谓词均为假。i=3 时请求位置 5，表项 `pausebreak_scode[3]` 的字面是 `e1`。B 路把该组识别为 E1 扫描段的已给前缀，等待同一位置的返回。第 5 个请求无题给返回，操作数相对求值时序未定，比较结果无值；i=4、5 与第二轮 key 守卫均未到达。这时 `x=e1, i=3, key=1, make=0`，六持久状态全零。未进入第二次 TTY 非零测试，先前 `counter=1`，复制调用／返回结果、释放及 TTY 返回式都未到达。 [K08 的题给字节](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L262) · [暂停的逐项比较](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L178) · [读外层](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L71)

## 两份冻结成品图

两份图先写定并设只读，再从两个成品文件分别取回字节。YAML 用 YAML 解析并用物理节点标记定位，DOT 用限定声明语法逐行读取，Graphviz 为 `NOT_RUN`。按稳定 ID 核节点 id、label、kind，边 id、source、target、kind、condition、value_expr 与 evidence_keys。证据键按有序列表比较，DOT 的空格间隔拆成列表后不排序。

| 成品 | 节点 | 边 | 重复 ID | 悬空端点 | 未解证据键 | 缺字段／多字段 | 边内重复证据键 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| yaml | 33 | 45 | 0 | 0 | 0 | 0／0 | 0 |
| dot | 33 | 45 | 0 | 0 | 0 | 0／0 | 0 |

- nodes 共比较 99 个字段（含 ID）。YAML 单侧 0，DOT 单侧 0，差异 0。
- edges 共比较 315 个字段（含 ID）。YAML 单侧 0，DOT 单侧 0，差异 0。

两个图的五种边来自各自成品。data 10、control 21、read 4、state 2、model 8。前三处案例投影沿真实读码、判断与写入标出题给阶段。建模边用 `model`，一般源中的控制分派用 `control`。K08 缺输入节点只有建模入边。

| 实际图段 | YAML 物理行 | DOT 物理行 | source → target／kind | condition | value_expr | 有序证据键 |
| --- | --- | --- | --- | --- | --- | --- |
| `k02.release_projection` | L2280–2290 | L166 | `kbd.left` → `case.k02.left_release`／model | K02 call 3; input position 3 = aa; prior shift=(1,1) | shift_l=0; shift_r=1; key=0 | I183 E06 E07 E08 |
| `k02.next_column` | L2291–2301 | L167 | `case.k02.left_release` → `case.k02.digit`／model | K02 call 4; input position 4 = 02; shift=(0,1) | row=0x02; column=1; flat_index=5 | I183 E06 E07 OM |
| `k02.first_write` | L2302–2312 | L168 | `case.k02.digit` → `case.k02.write`／model | K02 call 4; ordinary return 0x21 != 0 | tmpbuf[0]=0x21; counter 0 -> 1 | I183 E07 OM E11 |
| `k05.suffix_projection` | L2313–2322 | L169 | `kbd.print` → `case.k05.release`／model | K05 call 2 positions 5..8 | both nested comparisons pass | I183 E04 OK |
| `k05.release_to_tty` | L2323–2333 | L170 | `case.k05.release` → `case.k05.result`／model | K05 release match, if(key==0) false | key=0x02; make=0; six persistent states unchanged | I183 E04 OH OK |
| `k05.second_write` | L2334–2344 | L171 | `case.k05.result` → `case.k05.write`／model | K05 call 2 returned nonzero; prior counter=1 | tmpbuf[1]=0x02; counter 1 -> 2; input position 9 unused | I183 E10 E11 OK |
| `k08.request_projection` | L2345–2355 | L172 | `kbd.pause_tail` → `case.k08.request`／model | K08 call 2; i=3 after two successful tail comparisons | fifth total get request; expected table byte 0xe1 | I183 E02 OPA OG |
| `k08.input_exhausted` | L2356–2367 | L173 | `case.k08.request` → `case.k08.await`／model | K08 position 5 has no supplied return | i=3, x=0xe1, key=0x01 local, make=0; no completed comparison, parser return, copy or callback return | I183 E02 OPA E10 E12 |

K02 的普通列边还可直接查 K L241–248、252–255 与表行 L291；K05 的真实释放匹配和二次判断在 K L201–208、236、278，非零写入在 T L73–78；K08 请求来自 K L178–185，期望字节为 L284，取码返回边界 K L146–165，未完成读停在 T L73。

冻结事实件短 Blob `5a1a5e51327b`，冻结 DOT 短 Blob `f034459e30d8`。各自完整相对路径、SHA-256 短摘要和实际节点、边行段均在本件来源头。
