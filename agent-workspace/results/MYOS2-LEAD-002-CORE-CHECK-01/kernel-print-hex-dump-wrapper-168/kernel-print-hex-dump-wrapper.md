# 第168批｜print_hex_dump包装层与输出消费

**范围：** 只核固定GIVEN下的print_hex_dump外层分行、helper调用/返回消费、131字节linebuf、prefix路由、printk格式与实参、指定声明/导出表面及类型差异。167 helper内部模型沿用已验收结果，不重做；不进入printk内部、真实日志设备或真实调用者。

## 1. 外层控制流

1. rowsize不为16或32时先归一为16；给定24的两行因此都以16运行。
2. remaining声明为int并由size_t len初始化；本批len≤63，给定值可安全表示。
3. i从0开始，循环条件为i < len，每轮i += rowsize；ptr+i是该轮输入起点。
4. linelen=min(remaining,rowsize)先求值，随后执行remaining -= rowsize，不是减去linelen。因此最后一轮后remaining可为负数，但i的循环条件已阻止额外迭代。
5. 当前min宏展开为__cmp(x,y,<)，实际__cmp是((x) < (y) ? (x) : (y))。本批实参是无副作用局部变量；__cmp_once虽有定义，但当前min宏没有调用它。
6. 每轮调用一次hex_dump_to_buffer(ptr+i, linelen, rowsize, groupsize, linebuf, sizeof(linebuf), ascii)，再按prefix_type调用一次printk。wrapper不消费helper返回值，也不消费printk返回值。

## 2. 固定容量与helper输出

unsigned char linebuf[32 * 3 + 2 + 32 + 1]容量为131字节；sizeof(linebuf)以size_t传入helper。groupsize固定1，沿用167已验收的helper有限模型：

- ascii=true：ascii_column=rowsize*2+rowsize/groupsize+1=3*rowsize+1；helper返回ascii_column+linelen。
- ascii=false且linelen>0：helper返回3*linelen-1。
- 本批每次helper走正常NUL终止路径；NUL位于返回长度所指索引，实际所需容量为return+1。
- 最大文本长度129字节，最大含NUL需求130字节；相对131字节容量还剩1字节。所有给定行均未触及overflow2。
- 零长度行不进入for循环，不调用helper/printk；linebuf未初始化但没有被消费。

## 3. 五场景十二行

| Case | rowsize输入→有效 | len | prefix_type | ascii | linelen | remaining after | i序列 | helper返回 | 含NUL需求B | printk次数 | 最终i | 最终remaining |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H168_01 | 16 | 0 | 0 | false | [] | [] | [] | [] | [] | 0 | 0 | 0 |
| H168_02 | 16 | 16 | 0 | true | [16] | [0] | [0] | [65] | [66] | 1 | 16 | 0 |
| H168_03 | 16 | 17 | 2 | true | [16,1] | [1,-15] | [0,16] | [65,50] | [66,51] | 2 | 32 | -15 |
| H168_04 | 16 | 31 | 1 | false | [16,15] | [15,-1] | [0,16] | [47,44] | [48,45] | 2 | 32 | -1 |
| H168_05 | 32 | 33 | 1 | true | [32,1] | [1,-31] | [0,32] | [129,98] | [130,99] | 2 | 64 | -31 |
| H168_06 | 32 | 63 | 2 | false | [32,31] | [31,-1] | [0,32] | [95,92] | [96,93] | 2 | 64 | -1 |
| H168_07 | 24→16 | 3 | 0 | false | [3] | [-13] | [0] | [8] | [9] | 1 | 16 | -13 |
| H168_08 | 24→16 | 17 | 0 | true | [16,1] | [1,-15] | [0,16] | [65,50] | [66,51] | 2 | 32 | -15 |
| H168_09 | 16 | 1 | 0 | false | [1] | [-15] | [0] | [2] | [3] | 1 | 16 | -15 |
| H168_10 | 16 | 1 | 1 | false | [1] | [-15] | [0] | [2] | [3] | 1 | 16 | -15 |
| H168_11 | 16 | 1 | 2 | false | [1] | [-15] | [0] | [2] | [3] | 1 | 16 | -15 |
| H168_12 | 16 | 1 | 99 | false | [1] | [-15] | [0] | [2] | [3] | 1 | 16 | -15 |

逐轮linebuf的精确字节文本、NUL偏移、容量余量、printk格式和实参在facts-and-boundaries.yaml逐行保存；其中0x41按小写十六进制表输出为41，ascii区域输出A。例：rowsize32/linelen32/ascii=true时，hex文本95字节、padding 2空格、ASCII 32字节，合计129字节，NUL位于129，含NUL需130字节。

## 4. prefix与printk边界

|prefix_type|含义/路径|格式字符串|本批实参|
|---:|---|---|---|
|0|DUMP_PREFIX_NONE；没有显式case，进入default|%s%s%s\n|level、prefix_str、linebuf|
|1|DUMP_PREFIX_ADDRESS|%s%s%p: %s\n|level、prefix_str、ptr+i、linebuf|
|2|DUMP_PREFIX_OFFSET|%s%s%.8x: %s\n|level、prefix_str、i、linebuf|
|99|未知值，进入default|%s%s%s\n|level、prefix_str、linebuf|

level固定<7>，prefix_str固定hex: 。OFFSET的i为0、16、32时，.8x最小精度分别产生00000000、00000010、00000020。ADDRESS只记IN对象偏移，不伪造实际指针地址。printk调用只表示调用边界，不等同于日志已写入设备。

## 5. 声明、导出与类型观察

- printk.h中DUMP_PREFIX枚举和int printk(const char *fmt, ...)原型为活动代码；helper/print_hex_dump相关原型位于注释中，不冒称活动声明。
- hexdump.c定义非static的print_hex_dump，并在函数体外调用EXPORT_SYMBOL(print_hex_dump)；本快照export.h把EXPORT_SYMBOL(sym)定义为空宏，因此该调用在此源码组合中不生成导出注册文本。真实链接/模块可见性未验证。
- linebuf实际类型为unsigned char[131]，helper形参为char *linebuf。两种指针指向不同且不兼容的字符类型；这是明确的静态类型/诊断候选，不把它扩大为已观察到的编译失败。
- ADDRESS分支将const u8 *实参送入%p；OFFSET分支将int i送入%.8x；各printk分支将unsigned char *linebuf送入%s。printk原型带__printf(1,2)注记，属于格式诊断候选；实际属性展开、编译器诊断及最终构建参数未执行确认。
- options_flags.cmake所读C旗标包含-m64 -mcmodel=kernel -fno-pie -fno-pic、freestanding/nostdlib等；该文件中-Wextra为注释，不能据此推断最终全局警告配置或-Werror状态。

## 6. P2/P6证据口径

237a明确本批为12个正式P2/P6窗口＋7个普通定位引用。19个固定源位置全部读取；普通定位引用保留路径、行范围与原文，不计P6。为满足协议v2 P2，E001/E007及E010/E011/E012/E013/E019的正式引文按真实定义体范围重锚；原合同范围仍在证据账中保留，不改合同。新P6=12/12/0，P1=0。详见evidence.md。

## 7. 边界与未执行项

本模型只覆盖12个GIVEN，不推断任意len/rowsize、真实调用者、实际配置、最终编译诊断、链接/模块导出、printk解析/日志环形缓冲/控制台/设备或I/O。完整本地P9、预处理、编译、链接、Graphviz、QEMU/实机及真实日志输出均NOT_RUN。候选发现留主线裁定；D00=[]；无源码修改。
