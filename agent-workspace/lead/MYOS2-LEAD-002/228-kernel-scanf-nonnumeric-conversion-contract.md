---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
conversation_display_name: "MYOS2-A-C12 内核分析主线续建"
produced_by: "GPT-6 Astra Pro（系统身份；实际后台与effort未独立认证）"
actual_backend_model: "UNATTESTED"
actual_reasoning_effort: "UNATTESTED"
date: "2026-11-29"
date_timezone: "Asia/Shanghai"
phase: 2
base_snapshot: "time（分支名）"
source_pin_short12: "a039d9803ade"
direct_master_short12: "e8e60cd19540"
lead_before_publication_short12: "1c1696080fe6"
execution_pin_short12: "a3ae7b3feaa7"
read_channel: "GitHub connector；自写有限文本/字节/整数核验"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
branch_canary_quotes: ["\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\", "\tthis_cpu = smp_processor_id();"]
self_check: {"verified_claims": 0, "quotes_reconfirmed": 0, "downgraded_to_inferred": 0}
self_check_scope: "本轮三份主线文件不新增正式源码窗；162新13、161组合32、下一包新P6与主线0分账。"
full_local_P9: "NOT_RUN"
actual_G04: "PENDING_POST_PUBLICATION"
owner_decisions_requested_now: []
record_type: "bounded_execution_contract"
document_number: 228
followup_id: "CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163"
status: "READY_AFTER_FORMAL_RELEASE"
executor_display_name: "MYOS2-A-C12a 代码分析执行"
executor_identity: "MYOS2-LEAD-002-CHAT-EXEC-28"
model_per_owner: "GPT-6.2 Sol＋Extra／高推理；原席继续执行无需Pro"
D00: []
scenarios: 3
case_rows: 14
allowed_result_directory: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/"
allowed_files: ["MANIFEST.md", "kernel-scanf-nonnumeric-conversion.md", "facts-and-boundaries.yaml", "kernel-scanf-nonnumeric-conversion-paths.dot", "deferred-findings.yaml", "evidence.md"]
mainline_design_count_before: 3
mainline_design_count_after_successful_release: 4
---

# 228号合同 · 第163批 · 内核扫描非数值转换与写入账

**复用原「MYOS2-A-C12a 代码分析执行」／EXEC-28，GPT-6.2 Sol＋Extra／高推理。** 收到本轮正式入口后实际读取[162主审](reviews/CORE-KERNEL-STRING-SEARCH-CONSUMPTION-162-review.md)、本合同及[完整标记与冻结检查点](checkpoints/2026-11-29-search162-reviewed-scanf163.md)，本人规范刷新、fresh G00，连续完成三专题十四行、六件、唯一提交/作者评论和实际G04。通过后READY_FOR_MAINLINE_REVIEW、STOP_WRITING，回C12 Pro独审并同轮安排后继；不另等开工，不进入164，不创建新席。

**D00=[]。** R161-01/R161-02已由本轮主线实际组合重建判CLOSED_DOCUMENTATION_ONLY，161组合及162均PASS_PENDING_LOCAL。原161 RETURN/32/32/0与全部旧原件不改。162主审的普通索引与冗余占位字段阅读限定保留，不要求作者重写162或再次做161技术。R159及R123/R152/R155/R158既有闭合保持。

## 1. 技术增量和历史排重

本包从活动vsscanf入口研究输入消费、格式推进、typed变参取槽、输出对象写入及num/%n分账，三专题为A空白/字面与%c、B%s、C正/反字符集合。所有给定对象有效；有些格式被本实现提前拒绝，仍只沿真实源码到自身返回。不能用宿主scanf或外部标准的结果替代本实现。

- [92正文§A](https://github.com/08822407d/MyOS2/blob/a3ae7b3feaa7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-integer-format-92/printf-integer-format.md)、[真实deferred](https://github.com/08822407d/MyOS2/blob/a3ae7b3feaa7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-integer-format-92/deferred-findings.yaml)的PF92-F03、PF92-U01/U02与[主审R92-S01](https://github.com/08822407d/MyOS2/blob/1c1696080fe6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-PRINTF-INTEGER-FORMAT-92-review.md#L68-L82)已分析printf宽度/精度、位域/变参及skip_atoi的中间算术。163仅使用2/3/4等安全短宽度，不重开长数字溢出或把旧根因改号；计算保留先乘、加字符编码、再减48的真实阶段。
- [93正文§A/B/C](https://github.com/08822407d/MyOS2/blob/a3ae7b3feaa7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-string-pointer-93/printf-string-pointer.md)、[deferred SP93-U06/U08](https://github.com/08822407d/MyOS2/blob/a3ae7b3feaa7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-string-pointer-93/deferred-findings.yaml)及[主审R93-S03](https://github.com/08822407d/MyOS2/blob/1c1696080fe6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-PRINTF-STRING-POINTER-93-review.md)属于vsnprintf输出字符/字符串及pointer后缀。163是vsscanf的输入与目标写入；旧ABI、对象生产及输出缺口不因此闭合。
- [94正文§B](https://github.com/08822407d/MyOS2/blob/a3ae7b3feaa7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printk-format-buffer-94/printk-format-buffer.md)、[deferred PK94-U06](https://github.com/08822407d/MyOS2/blob/a3ae7b3feaa7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printk-format-buffer-94/deferred-findings.yaml)及[主审R94-S01](https://github.com/08822407d/MyOS2/blob/1c1696080fe6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-PRINTK-FORMAT-BUFFER-94-review.md)保留日志前缀/simple_strntoull及旧算术限定。本包不进入数值转换、日志环、console或设备链。

以上是有具体正文/deferred/主审选择器的定点排重，不声称穷尽所有历史。161左右比较、162首末/有界查找以及57/59旧消费结论也不重做。string.c的strspn/strcspn/strpbrk/strsep候选正文整段注释，未将它们当活动实现启动；选用此处真实活动的vsscanf集合转换。

## 2. 固定源、定义范围和证据角色

均固定time@a039d9803ade；读取完整vsscanf与下面实际范围，再独核短窗。核心定义与依赖如下：

| 文件 | Blob短12 | 字节 / LF / 物理行 | 必读范围与角色 |
|---|---|---:|---|
| [mykernel/lib/printf/vsprintf.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c) | 7a3786ed49c0 | 92585/3612/3612 | 1–40；skip_atoi 150–159；vsscanf 3322–3592完整；sscanf 3601–3611仅真实包装关系 |
| [mykernel/lib/string/string_helpers.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string_helpers.c) | 413b94ed6939 | 27216/1030/1030 | includes及skip_spaces 851–856完整；857 EXPORT在函数外 |
| [mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h) | 52d748164a42 | 1990/77/77 | 全文；isspace/__ismask、isdigit、_tolower及所用常量 |
| [mykernel/lib/ctype.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c) | cc61818186e2 | 1392/35/35 | 全文；全局_ctype表只作普通证据，禁止充作函数/宏/结构正式窗 |
| [mykernel/include/linux/kernel/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h) | 6cf9b01e4068 | 1237/40/41 | 全文；USHRT_MAX/SHRT_MAX两独立宏定义；EOF无LF |
| [mykernel/include/linux/lib/stdarg.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/stdarg.h) | 9a5ad455ce16 | 319/11/11 | 全文；builtin映射不能认证实际va_list布局或ABI |
| [mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) | ef531baa8317 | 6524/240/241 | 1–32及相关类型定位；DECLARE_BITMAP为26–27双行宏，不带外层guard |
| [mykernel/include/linux/kernel/bitops.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h) | 4b867c99cee0 | 8259/314/314 | 1–23；BITS_PER_TYPE/BITS_TO_LONGS及架构包含 |
| [mykernel/include/linux/lib/bitmap.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/bitmap.h) | 1a6df8f6c9e4 | 24516/604/604 | includes、small_const_nbits依赖、144–145声明、352–359完整bitmap_complement |
| [mykernel/lib/bitmap.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/bitmap.c) | c702f5858fa5 | 51447/1550/1550 | includes、83–88完整__bitmap_complement；89 EXPORT不入函数窗 |
| [mykernel/arch/x86_64/insns/bitops_arch.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h) | 87ae81db82d1 | 12416/492/492 | 1–36、50–65、104–112、277–286、313–322、468–489；宏/DEBUG/架构体仅定位绑定限制，不执行ASM |
| [mykernel/arch/x86_64/insns/bitops_arch.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.c) | 612d721977ef | 59/1/2 | 全文；只说明定义宏与include，不认证构建选择 |
| [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad | 2658/84/85 | 全文，P4配置和金丝雀 |
| [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 | 6472/213/214 | 金丝雀与所在函数，直接master反验 |

形式上像函数的宏请求不自动成为已证明的运行调用，DEBUG、编译器常量选择、预处理、链接和ASM效果保持UNKNOWN。bitmap模型按§3明确的叶子契约GIVEN工作。必要时从真实include继续只读定位，但不扩展成位图/架构实现验收。

强制正式锚限定义内部1–5连续原行：vsscanf空白与字面比较、抑制分支遇到左括号返回、宽度初始化/解析/拒绝、%n在输入NUL门之前、%c复制与前减短路、%s跳白/复制条件/补NUL/num、集合取槽/宽度门/集合形成/空集门/取反与去NUL/非空首匹配/复制与尾NUL、统一return；skip_atoi完整表达式及isdigit、_tolower、skip_spaces函数；所用__ismask/isspace/SHRT_MAX/DECLARE_BITMAP宏及P4。宏定义取自身，不带ifndef/endif；单独声明、EXPORT、注释、全局表和未选运行绑定均普通定位。不要把一块5行窗跨两个独立宏定义当单宏归属。

## 3. 完整共同GIVEN

ASCII；char有符号8位，unsigned char/u8为8位，s16/short为有符号16位，int32，unsigned long/size_t/指针64位。由所选宏和该类型模型SHRT_MAX=32767，qualifier的-1赋u8为255。仅是本包条件模型，不是项目ABI认证。

下表buf和fmt均为所示ASCII文本加且仅加一个NUL的完整、独立、存活、只读对象，初始指针偏移0；没有隐藏容量。每行另有独立可写D[6]，全部初值hex 5A，以及独立int对象N初值-777；D、N、buf、fmt互不别名且无并发改写。每行重新初始化。va_list只抽象为按到达的va_arg顺序提供指定typed槽，取槽不等于已写目标；不模拟寄存器/栈ABI。除A04/C06只给[N:int*]外，其余给[D:char*,N:int*]。

选中本vsscanf、skip_atoi、skip_spaces、ctype头和_ctype表正文。集合工作区是256位、4×64位unsigned long的数学位图：初始化全零，set/clear/test仅作用于给定有效bit，complement对四word逐一取反；取反随后清bit0。此为显式叶子契约GIVEN，源宏到真实机器实现的有效性未认证；不从DEBUG未核导出真实运行已可用。不把本地set工作区的形成/变化与D/N目标存储混账。

所有输入宽度2/3/4均在int与s16范围内；本包不进入数字数值转换、负号、长宽度溢出或numeric qualifier写入。%n的差值是同一有效buf内的偏移且可由int表示。D物理容量逐行覆盖模型写入，不能据此保证任意真实输入安全。

## 4. A：空白、字面和%c，四行

| case_id | buf文本 | fmt文本 | typed槽 | 本行关注 |
|---|---|---|---|---|
| A163_01 | ` a` | `%c%n` | D,N | %c本身不跳过前导空白；无尾NUL写 |
| A163_02 | ` a` | ` %c%n` | D,N | 格式空白与输入空白的两个skip_spaces调用 |
| A163_03 | `ab` | `%3c%n` | D,N | 剩余输入少于宽度；短路与num/%n分离 |
| A163_04 | `y` | `x%n` | N | 字面不匹配仍完成两侧后增，未进入转换/取槽 |

字面比较L3349的fmt与str两操作数相互求值顺序未指定；记为同一完整表达式内的无序组，均发生一次读和后增，不能画出源码保证的fmt读先于str读。复制赋值的源读取与目的地址后增同样以完整表达式效果登记，不人为排序源未保证的子操作；对象互不别名不等于机器顺序已证。

## 5. B：%s跳白、宽度及空输入，四行

| case_id | buf文本 | fmt文本 | typed槽 | 本行关注 |
|---|---|---|---|---|
| B163_01 | 一个空格后一个TAB（hex20 09） | `%s%n` | D,N | 初始非NUL进入%s，跳白后已到NUL |
| B163_02 | `abc ` | `%2s%n` | D,N | 宽度旧零条件失败仍发生有符号后减 |
| B163_03 | `ab cd` | `%4s%n` | D,N | 空白短路发生在宽度后减之前 |
| B163_04 | 空文本，仅NUL | `%s%n` | D,N | 输入NUL门在dispatch/va_arg之前 |

L3436按*str、!isspace、field_width--的短路次序求值，不能把跳白后空串与初始空串混为同一路径。D中复制字节、终止NUL写和保持初值的后缀逐项记录；N写只在实际到达%n发生。不得由num=1反推一定复制过一个非NUL字节。

## 6. C：正/反集合、拒绝门和取槽，六行

| case_id | buf文本 | fmt文本 | typed槽 | 本行关注 |
|---|---|---|---|---|
| C163_01 | `abbaX` | `%3[ab]%n` | D,N | 正集合、重复成员和宽度停止 |
| C163_02 | `ab:c` | `%3[^:]%n` | D,N | 取反后排除NUL，分隔符先于宽度停止 |
| C163_03 | `b` | `%3[a-c]%n` | D,N | 连字符为普通集合成员，不用区间语义 |
| C163_04 | `ab` | `%[ab]%n` | D,N | 未给宽度；D槽已取而D尚未写 |
| C163_05 | `a` | `%2[]%n` | D,N | 空字符集合拒绝，关闭括号位置未推进 |
| C163_06 | `ab` | `%*3[ab]%n` | N | 抑制分支遇左括号立即返回，未进宽度解析或集合体 |

逐例给出解析到的成员bit/取反状态、输入首次匹配检查和循环短路，区分“取D槽”“形成局部位图”“写D”“增加num”“执行%n”五个动作。C03–06的拒绝状态不可写成模型未建立，也不改写成宿主scanf行为。

## 7. 设计预演的端点，作者须自行回源建模

下表D为全部6字节hex；未写后缀仍5A。fmt/str为返回前相对起点偏移；num是本函数自身返回。W为主数据转换结束或拒绝时field_width，Wfinal为函数最终返回前该局部；尾随%n会重新初始化width为-1，不能用Wfinal覆盖先前转换账。UNINIT指未执行该局部初始化，禁止读取其数值。

| 行 | fmt / str | num | 已取槽 | D全部6字节 | N | W / Wfinal | return源行 |
|---|---|---:|---:|---|---:|---|---:|
| A163_01 | 4 / 1 | 1 | 2 | 20 5A 5A 5A 5A 5A | 1 | 0 / -1 | 3591 |
| A163_02 | 5 / 2 | 1 | 2 | 61 5A 5A 5A 5A 5A | 2 | 0 / -1 | 3591 |
| A163_03 | 5 / 2 | 1 | 2 | 61 62 5A 5A 5A 5A | 2 | 1 / -1 | 3591 |
| A163_04 | 1 / 1 | 0 | 0 | 5A 5A 5A 5A 5A 5A | -777 | UNINIT / UNINIT | 3591 |
| B163_01 | 4 / 2 | 1 | 2 | 00 5A 5A 5A 5A 5A | 2 | 32767 / -1 | 3591 |
| B163_02 | 5 / 2 | 1 | 2 | 61 62 00 5A 5A 5A | 2 | -1 / -1 | 3591 |
| B163_03 | 5 / 2 | 1 | 2 | 61 62 00 5A 5A 5A | 2 | 2 / -1 | 3591 |
| B163_04 | 1 / 0 | 0 | 0 | 5A 5A 5A 5A 5A 5A | -777 | -1 / -1 | 3591 |
| C163_01 | 8 / 3 | 1 | 2 | 61 62 62 00 5A 5A | 3 | -1 / -1 | 3591 |
| C163_02 | 8 / 2 | 1 | 2 | 61 62 00 5A 5A 5A | 2 | 1 / -1 | 3591 |
| C163_03 | 7 / 0 | 0 | 1 | 5A 5A 5A 5A 5A 5A | -777 | 3 / 3 | 3487 |
| C163_04 | 2 / 0 | 0 | 1 | 5A 5A 5A 5A 5A 5A | -777 | -1 / -1 | 3466 |
| C163_05 | 3 / 0 | 0 | 1 | 5A 5A 5A 5A 5A 5A | -777 | 2 / 2 | 3476 |
| C163_06 | 3 / 0 | 0 | 0 | 5A 5A 5A 5A 5A 5A | -777 | UNINIT / UNINIT | 3367 |

预演合计14个自身返回，8行num=1、6行num=0；D目标字节赋值18次、N的int赋值8次，typed槽消费19次。这里只计D/N目标赋值，不包含位图工作区、局部变量赋值、读取或机器存储指令。所有指针与局部终态都是返回表达式处/函数退出前，函数退出后自动局部生命周期结束；调用者D/N作为外部存活对象可保留最终像。返回值放独立RETURN_VALUE，不在“源码局部快照”混放同名未更新占位字段。

作者必须从固定源/GIVEN独立得到事件和检查器，不能将本表或自己的结果抄为oracle。逐求值记录buf/fmt字节读取（含同址重复）、ctype查表另账、短路/跳转、skip_spaces/skip_atoi参数及返回、width旧新值、va_arg实际请求、D/N每次存储、集合叶子操作和自身出口；宏展开/源参数值读取与buf/fmt对象读取不同层级，不混成CPU载入次数。原始事件需注明真实path/line，不得把case标签行或注释行充作相邻表达式。不得无依据强定同一表达式中的子操作先后。

## 8. 六件与图

唯一写区`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/`，只新增MANIFEST.md, kernel-scanf-nonnumeric-conversion.md, facts-and-boundaries.yaml, kernel-scanf-nonnumeric-conversion-paths.dot, deferred-findings.yaml, evidence.md。MANIFEST含本人接续/规范刷新、fresh G00、真实read_channel、P6整数、D00=[]、权限与容量；facts为可解析YAML/JSON，封存完整GIVEN、14行事件/写入、每条返回及读取分账；正文解释A/B/C差别；deferred保留qualified旧ID及实际新未知；evidence正式与普通定位分开。

DOT按case隔离，已建立相邻控制只接明确有序事件；同一表达式内无序读取放同一组或节点，不以序号暗示未证明顺序。真实源码直接调用可列vsscanf→skip_spaces/skip_atoi及sscanf→vsscanf（后者仅包装关系，非14行事件）；宏/位图请求用独立SOURCE_HELPER_REQUEST或CONDITIONAL_BINDING，数学结果注为GIVEN叶子，不画成已认证的架构运行调用。没有数值转换/日志/设备/真实输入生产链。自写有限文本、字节、整数和位集合模型允许；不执行项目C/ASM/项目脚本、宿主scanf、预处理、编译链接或Graphviz。

## 9. 原席刷新、fresh G00和写前占用门

同一有效C12a可按79复用本人已全文读且同版未变的16项目规范1589 LF（00 437 LF含22）、MA v1.4-r10.266及共用1.1-r9.260十五全文、Mne任务局部接收/命名。实际路径和采纳来源见[225§3–4](https://github.com/08822407d/MyOS2/blob/927023af4093/agent-workspace/lead/MYOS2-LEAD-002/225-executor-continuation/00-C11c-to-C12a-handoff-package.md)；fresh核当前refs/有效采用，有变化读变更全文；新162主审、本228和检查点本人实际读。五个接收profile、task_local_only/current_task_preserved/missing_or_unchecked按本人真实情况记录；不是新接收225，不猜历史接收时刻，不要求重复本人已实载同版全文。MA master b234c6c91a2e/建设06b783861368、Mne e581eb9df6c4是本轮实核，不能替代下一轮fresh。

1. 直接refs：lead为本次发令真实最终提交；exec=a3ae7b3feaa7，time=a039d9803ade，直接master=e8e60cd19540。原PR16 Open/Ready、17原标题Open/Draft，原head/base master未合并；开放全分页到空。PR.base_sha不替代直接master。
2. 本主线写前320唯一评论/87正；本次同一评论新增主审、D00_161_CLOSED、163发令三枚后，入场应321评论/90正，35负零。按检查点每枚字面/真ID核，不用仅总数。关键162作者7254186664、旧发令7253084257、本新正式入口直接双读并与完整分页同文同两时间；不带since读到空。163任意作者和结果目录入场必须0，不能只查正确EXEC。
3. 当前162六件固定/活动/API Blob全文一致，268237字节/8185 LF/0 CRLF；一父d58674459758/一提交六新增，旧2295执行保留。当前exec2702项/2301非tree全部冻结；本主线成功后预计2096项/1860非tree全部只读。只核旧身份和主审消费口径，不重算已通过的162技术或已闭合D00。
4. 新写入前重新核四refs、两PR/开放页、全评论、任意作者与目录；未知并行变化不覆盖。双time金丝雀、直接master反验、公约整句实际核。只读查找/解析纠偏与写入重试分账。

## 10. 发表与实际G04

协议v2全P1–P13适用；P9可达1–8/11/13逐项实核，9无代码、10无补丁、12非降级NA。正式P6字面按六件实计，1–5行、定义体归属和原字节三者都检查，不以一个通过替另两个。没有引文/问题数量配额；全局表只普通，不混入P6。完整本地P9仍NOT_RUN。

原exec唯一父a3ae7b3feaa7，expected_sha匹配、force=false，唯一提交六新增零其它改删；预计2709树项/2307非tree。先固定提交/活动exec/API Blob六件回读，独算字节/行尾/Blob、单父/compare及2301旧执行和全部主线冻结，再发表唯一作者评论：

MYOS2-LEAD-002-CHAT-EXEC-28 / CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163 / FORMAL_DELIVERY

发表时actual_G04=PENDING_POST_PUBLICATION、mainline_acceptance=PENDING；随后真实新ID双读、完整分页，90旧正加新作者为91、35负零，预计322评论并读至空，旧321正文/两时间全部冻结。四refs、原两PR/开放页、六件三渠道、单父六新增和旧对象再核；实际通过才READY_FOR_MAINLINE_REVIEW、STOP_WRITING。不要改已发表快照补签PASS，不自行进入164。

63先核失败动作实际效果，再首次加三次10/20/40秒或实质工作间隔有限恢复；成功动作不重复。按198最终一个原生3–6行短块，标题“163｜下面一段转发给MYOS2-A-C12”，仅一个真实作者入口，请Pro独审及同轮后继；完整材料放仓库。

## 11. READY、计数与边界

主线已先完整读真实核心定义和条件依赖、定点历史排重，并在未看候选结果前独立手推14行端点封存；候选另行有限模型，独立READY席仅收裸GIVEN/固定源并先封存。最终版本逐行比对后才正式发令；READY不代签未来作者成果、真实运行或未认证的叶子绑定。

C12首次成功发布163计3→4（160、161、162、163），D00与恢复核验不另加数；C11历史8、C10历史11保持，本代8/10未到。阶段2、只写六件和唯一作者评论；不改源码/旧件/旧评论，不新分支/PR、不合并/强推/删除，不跨仓写或新增付费API。完整本地P9、项目C/ASM/脚本、预处理、编译链接、Graphviz、QEMU/实机及真实I/O均NOT_RUN；实际宏/DEBUG/链接/ABI/字符集/外部输入、机器位图效果、后台型号与effort未认证。
