---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PRINT-HEX-DUMP-WRAPPER-168
conversation_display_name: MYOS2-A-C12 内核分析主线续建
record_type: user_kernel_analysis_contract
produced_by: GPT-6 Astra Pro（系统身份）
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-11-30'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
direct_master_short12: e8e60cd19540
lead_release_short12: c3784c0a9870
execution_parent_short12: c645b279a8cf
executor_display_name: MYOS2-A-C12d 代码分析执行
executor_identity: MYOS2-LEAD-002-CHAT-EXEC-31
execution_branch: claude/dazzling-cori-q0dnyt
pull_request: 17
predecessor: CORE-KERNEL-HEX-OUTPUT-CAPACITY-167
D00: []
mainline_design_count: {before: 8, after: 9, first_batches: "160–168", thresholds: [6, 8]}
historical_counts: {C11: 8, C10: 11}
status: TASK_RELEASED
owner_decisions_requested_now: []
---

# 237号合同｜第168批：print_hex_dump包装层与输出消费

## 0. 目标

在167已验收的`hex_dump_to_buffer`有限模型之上，核对`print_hex_dump`如何把输入对象分行、逐行调用helper、选择prefix格式，并将linebuf交给`printk`。不重做167，不分析printk内部格式解析、日志环形缓冲区、控制台、设备或真实I/O；printk仅作为具有确定格式字符串和实参的外部调用边界。

## 1. 执行席与材料

- 继续现有「MYOS2-A-C12d 代码分析执行」／EXEC-31，同一对话、原执行分支`claude/dazzling-cori-q0dnyt`及原Draft PR17；不新建分支、PR或执行身份。
- 执行沿用Owner指定GPT-6.2 Sol＋Extra／高推理；无需Pro。实际backend/effort未独立认证时记UNATTESTED。
- 复用C12d在同一对话实际完成的16项项目规则及MA 1.1-r10.359十五全文阅读账；写前fresh核身份/版本，若有变化则补读变化文件全文。不得继承其他会话已读。
- fresh G00核lead、exec、time、master、PR16/17和新目录占用。若exec实际head不是c645b279a8cf，先核明变化归属，不盲写。
- 必须读本合同、167独立主审及167原六件中helper容量/返回相关材料；不得把167作者或EXEC-31旧G04当作本批G00。

## 2. 本批范围

1. 外层rowsize归一化、for循环、linelen计算、remaining递减、i递增及ptr+i偏移。
2. 固定linebuf数组大小、每轮传入helper的容量、NUL终止、helper返回值是否被消费。
3. DUMP_PREFIX_NONE、ADDRESS、OFFSET及未知prefix_type的switch路径、printk格式字符串与实参。
4. 每个GIVEN的helper调用次数、每轮linelen、linebuf所需长度、printk调用次数、remaining终值及i序列。
5. 函数声明/导出表面：printk.h枚举、printk原型、注释掉的helper原型、export.h中的EXPORT_SYMBOL定义。
6. unsigned char linebuf[]传给char *形参的指针类型差异；只作静态语言/诊断分析，不宣称真实编译结果。

排除：groupsize 2/4/8、helper的snprintf/get_unaligned分支；printk内部实现；print_hex_dump_bytes；真实调用者完整性；真实链接/模块加载；任何代码修改或执行。

## 3. 固定GIVEN与12行

每行独立重置。IN对象至少有len字节，所有字节均为0x41；ptr=IN+0；level="<7>"；prefix_str="hex: "；groupsize=1；linebuf容量131字节。除表中变化外均按上述值。

| 场景 | Case | rowsize输入 | len | prefix_type | ascii | 预期linelen序列 | 每轮remaining递减后 |
|---|---|---:|---:|---:|---:|---|---|
| A 零长度/整行 | H168_01 | 16 | 0 | 0 | false | [] | [] |
| A 零长度/整行 | H168_02 | 16 | 16 | 0 | true | [16] | [0] |
| B 16字节分行 | H168_03 | 16 | 17 | 2 | true | [16,1] | [1,-15] |
| B 16字节分行 | H168_04 | 16 | 31 | 1 | false | [16,15] | [15,-1] |
| C 32字节分行 | H168_05 | 32 | 33 | 1 | true | [32,1] | [1,-31] |
| C 32字节分行 | H168_06 | 32 | 63 | 2 | false | [32,31] | [31,-1] |
| D 非法rowsize归一 | H168_07 | 24 | 3 | 0 | false | [3] | [-13] |
| D 非法rowsize归一 | H168_08 | 24 | 17 | 0 | true | [16,1] | [1,-15] |
| E prefix分支 | H168_09 | 16 | 1 | 0 | false | [1] | [-15] |
| E prefix分支 | H168_10 | 16 | 1 | 1 | false | [1] | [-15] |
| E prefix分支 | H168_11 | 16 | 1 | 2 | false | [1] | [-15] |
| E prefix分支 | H168_12 | 16 | 1 | 99 | false | [1] | [-15] |

len均≤63，不触及size_t转int边界。remaining最后一轮后可以为负数；若循环已结束且不再消费，不得虚构额外迭代。

## 4. 必须核对的表达式

- rowsize不是16/32时归一为16。
- `linelen=min(remaining, rowsize)`先求值，然后`remaining -= rowsize`，再调用helper。
- i从0开始，每轮加rowsize；`ptr+i`是该行输入起点。
- linebuf容量：`32*3+2+32+1=131`字节。groupsize1时，ascii=true helper返回长度为`(rowsize*2+rowsize+1)+linelen`；ascii=false且linelen>0时为`3*linelen-1`。结合167已验收的NUL终止行为，核最大长度及NUL位置。
- wrapper是否消费helper返回值；linebuf是否直接作为`%s`传给printk；每轮是否调用一次printk。
- DUMP_PREFIX_NONE=0没有显式case，进入default；ADDRESS=1使用`"%s%s%p: %s\n"`，实参level/prefix_str/ptr+i/linebuf；OFFSET=2使用`"%s%s%.8x: %s\n"`，实参level/prefix_str/i/linebuf；其他值进入default `"%s%s%s\n"`。
- printk返回值是否被消费。不得把printk调用等同于日志已写入设备。

## 5. 接口与类型观察

读取并如实记录：
- print_hex_dump定义及EXPORT_SYMBOL(print_hex_dump)调用；
- printk.h中的DUMP_PREFIX枚举、printk原型、被注释掉的hex_dump_to_buffer/print_hex_dump原型；
- export.h中EXPORT_SYMBOL宏的实际定义；
- min宏实际展开；本批实参是无副作用局部变量；
- options_flags.cmake相关C编译选项；不得从局部片段缺失推断整个构建配置；
- unsigned char数组实参传给char*形参的类型差异。区分C约束/诊断事实与未执行的真实编译；不推断-Werror或构建成功。

接口声明/导出差异与类型差异可登记为deferred/candidate findings，区分源码事实、条件影响和未证链接/编译状态；不得自行修改头文件、export宏或源码。

## 6. 固定源码与19个正式证据窗

固定time路径及窗口：

| ID | 路径 | 行范围 | 锚点 |
|---|---|---:|---|
| E001 | mykernel/lib/digit/hexdump.c | 263–267 | print_hex_dump |
| E002 | mykernel/lib/digit/hexdump.c | 268–272 | print_hex_dump |
| E003 | mykernel/lib/digit/hexdump.c | 274–278 | print_hex_dump |
| E004 | mykernel/lib/digit/hexdump.c | 279–283 | print_hex_dump |
| E005 | mykernel/lib/digit/hexdump.c | 284–288 | print_hex_dump |
| E006 | mykernel/lib/digit/hexdump.c | 289–293 | print_hex_dump |
| E007 | mykernel/lib/digit/hexdump.c | 294–295 | print_hex_dump |
| E008 | mykernel/include/linux/debug/printk.h | 228–230 | DUMP_PREFIX_NONE |
| E009 | mykernel/include/linux/debug/printk.h | 109–111 | printk |
| E010 | mykernel/include/linux/kernel/minmax.h | 29–33 | __cmp |
| E011 | mykernel/include/linux/kernel/minmax.h | 34–35 | __cmp_once |
| E012 | mykernel/include/linux/kernel/minmax.h | 51–52 | min |
| E013 | mykernel/include/linux/kernel/export.h | 5–8 | EXPORT_SYMBOL |
| E014 | mykernel/scripts/options_flags.cmake | 39–43 | CMAKE_C_FLAGS |
| E015 | mykernel/scripts/options_flags.cmake | 47–51 | CMAKE_C_FLAGS |
| E016 | mykernel/scripts/options_flags.cmake | 58–62 | CMAKE_C_FLAGS |
| E017 | mykernel/scripts/options_flags.cmake | 63–67 | CMAKE_C_FLAGS |
| E018 | mykernel/scripts/options_flags.cmake | 68–70 | CMAKE_C_FLAGS |
| E019 | mykernel/lib/digit/hexdump.c | 130–134 | hex_dump_to_buffer |

恰19个正式[VERIFIED]窗口，每窗1–5物理行；逐字核行、TAB、EOF、函数/宏归属及Blob短12。printk.h L232–239的注释原型仅作普通定位，不冒充活动声明或正式定义窗。E019与167 helper证据交叉消费，不把167旧P6重复计入168。

## 7. 六件交付与唯一写入

唯一新目录：
`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/`

仅新增六件：MANIFEST.md、kernel-print-hex-dump-wrapper.md、facts-and-boundaries.yaml、kernel-print-hex-dump-wrapper-paths.dot、deferred-findings.yaml、evidence.md。

写前确认原执行分支当前head、路径空闲、无并行写入及expected head匹配。以当前实际head为唯一父，一提交六新增，force=false。发表唯一作者回执：
`MYOS2-LEAD-002-CHAT-EXEC-31 / CORE-KERNEL-PRINT-HEX-DUMP-WRAPPER-168 / FORMAL_DELIVERY`
不重发167回执，不改167六件、主线文件或PR正文。

## 8. 完成与停止

fresh G00和同会话规范版本复核通过；5场景12行独立重演；19窗逐字通过；facts/DOT/正文、输入/输出/写入/调用统计交叉一致；六件三渠道一致、单父compare一提交六新增、旧对象与旧评论冻结。发表唯一作者回执后重新执行本批实际G04；通过后READY_FOR_MAINLINE_REVIEW、STOP_WRITING，交C12 Pro独立验收，不进入169。

完整本地P9、预处理、编译、链接、Graphviz、QEMU/实机、真实日志输出和I/O均NOT_RUN。禁止源码/头文件/CMake修改、旧件/旧评论/主线修改、分支/PR新建、合并/强推/删除、跨仓业务写或新增付费API。

C12计数8→9；当前阈值6/8，两条提醒线均已达到；本轮补发6批提醒，8批提醒此前已触发。当前无Owner技术决策项。
