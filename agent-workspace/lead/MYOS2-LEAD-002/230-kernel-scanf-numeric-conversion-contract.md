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
lead_before_publication_short12: "8a5d7043450b"
execution_pin_short12: "c6df323d38dc"
read_channel: "GitHub connector；自写有限文本/字节/整数核验"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
branch_canary_quotes: ["\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\", "\tthis_cpu = smp_processor_id();"]
self_check: {"verified_claims": 0, "quotes_reconfirmed": 0, "downgraded_to_inferred": 0}
self_check_scope: "本轮五份新增主线文件及00追加部分不新增正式源码窗；00旧前缀保留。163新51、旧批P6及未来164新P6与主线0分账。"
full_local_P9: "NOT_RUN"
actual_G04: "PENDING_POST_PUBLICATION"
owner_decisions_requested_now: []
record_type: "bounded_execution_contract"
document_number: 230
followup_id: "CORE-KERNEL-SCANF-NUMERIC-CONVERSION-164"
status: "READY_AFTER_FORMAL_RELEASE"
executor_display_name: "MYOS2-A-C12b 代码分析执行"
executor_identity: "MYOS2-LEAD-002-CHAT-EXEC-29"
model_per_owner: "GPT-6.2 Sol＋Extra／高推理；新席独立接收执行无需Pro"
D00: []
scenarios: 3
case_rows: 15
allowed_result_directory: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-numeric-conversion-164/"
allowed_files: ["MANIFEST.md", "kernel-scanf-numeric-conversion.md", "facts-and-boundaries.yaml", "kernel-scanf-numeric-conversion-paths.dot", "deferred-findings.yaml", "evidence.md"]
mainline_design_count_before: 4
mainline_design_count_after_successful_release: 5
---

# 230号合同 · 第164批 · 内核扫描数值转换与typed目标消费

**新对话「MYOS2-A-C12b 代码分析执行」／EXEC-29，GPT-6.2 Sol＋Extra／高推理。** Owner已说明C12a耗尽；按[229交接包](229-executor-continuation/00-C12a-to-C12b-handoff-package.md)和[完整启动词](229-executor-continuation/01-MYOS2-A-C12b-receiver-startup-prompt.md)独立接收、全文加载本人规范，实际读[163主审](reviews/CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163-review.md)、本合同及[完整标记检查点](checkpoints/2026-11-29-scanf163-reviewed-numeric164-c12b.md)，fresh G00后连续完成三专题十五行六件、唯一提交/作者评论和实际G04。通过后READY_FOR_MAINLINE_REVIEW、STOP_WRITING，交C12 Pro独审并同轮安排后继；不另等开工、不进入165。不能使用旧C12a／EXEC-28署名或继承其已读记录。

**D00=[]。** 163 PASS_PENDING_LOCAL，技术PASS_BOUNDED_SOURCE_MODEL；其一项位图请求元数据阅读限定仅随主审保留，不要求改旧件。R161-01/02已文档闭合，161原RETURN/历史P6及组合状态、162和R159/R123/R152/R155/R158既有闭合全保持。

## 1. 技术增量与定点排重

本包沿活动vsscanf数值分派进入simple_strntoll/simple_strntoull，再到_parse_integer_fixup_radix和_parse_integer_limit，核参数、源字节读取、前缀/宽度、内部结果/next和外部typed目标/%n；均为完整有效对象上的小整数条件模型。三个专题分别为A基数/前缀四行、B小宽度与符号六行、C五类typed目标五行。不能用宿主scanf/strtol或外部标准行为当答案。

- 163 [正文](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/kernel-scanf-nonnumeric-conversion.md)和[deferred SN163-NUMERIC/BINDING](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/deferred-findings.yaml)明确留下数值转换及真实绑定；164只补其中本15行小整数子域，不重做163位图/非数值14行，也不闭合更大范围。
- 92 [正文§A](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-integer-format-92/printf-integer-format.md)、[deferred PF92-F03/U01/U02](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-integer-format-92/deferred-findings.yaml)及[主审R92-S01](https://github.com/08822407d/MyOS2/blob/8a5d7043450b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-PRINTF-INTEGER-FORMAT-92-review.md)保留skip_atoi长宽的中间有符号算术、位域和ABI旧结论。本包短宽1/2/3只计算实际阶段，不另起相同根因编号。
- 93 [正文§A/B/C](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-string-pointer-93/printf-string-pointer.md)、[deferred SP93-U06/U08](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-string-pointer-93/deferred-findings.yaml)及[主审R93-S03](https://github.com/08822407d/MyOS2/blob/8a5d7043450b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-PRINTF-STRING-POINTER-93-review.md)属于输出字符串/pointer，保留真实消费/ctype对象/ABI限定，不把输入scanner结果转作输出证明。
- 94 [正文§B](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printk-format-buffer-94/printk-format-buffer.md)、[deferred PK94-F01/U06](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printk-format-buffer-94/deferred-findings.yaml)及[主审R94-S01](https://github.com/08822407d/MyOS2/blob/8a5d7043450b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-PRINTK-FORMAT-BUFFER-94-review.md)曾触及日志前缀base10的simple_strntoull；164聚焦scanner的基数修正、显式小宽及typed消费，不进入日志环、console、零宽或极端溢出，不将其原未知改号关闭。
- 历史[DR-002矩阵lib.digit行](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-DR-002/completeness-matrix.md#L151)和[completeness.yaml的lib.digit段](https://github.com/08822407d/MyOS2/blob/c6df323d38dc/agent-workspace/results/MYOS2-DR-002/completeness.yaml#L1508-L1534)只作旧覆盖线索，未给本15行逐式模型。[DR-002R真实闸门](https://github.com/08822407d/MyOS2/blob/8a5d7043450b/agent-workspace/results/MYOS2-DR-002R/GATE-REPORT-by-LEAD-002.md)是RETURN/incomplete_delivery、technical_truth NOT_ASSESSED；不从旧“核心完整”评价推导本包已通过。

以上为完整当前树及具体正文/deferred/主审选择器的定点排重，不声称穷尽所有历史/私聊。真正走到的路径直接使用_parse_integer_limit；_parse_integer、_kstrtoull、kstrtoull等只为辨别路线而普通只读，不能将kstrtoull的加号或返回码约定移入scanner。

## 2. 固定源、定义归属和必读范围

固定time@a039d9803ade。先读完整定义和必要包含，再取定义内正式短窗；源声明、注释或外层guard不是函数体。

| 文件 | Blob短12 | 字节 / LF / 物理行 | 必读范围与用途 |
|---|---|---:|---|
| [mykernel/lib/printf/vsprintf.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c) | 7a3786ed49c0 | 92585/3612/3612 | 1–47；simple_strntoull53–75、simple_strntoll122–134、skip_atoi150–159、vsscanf3322–3592完整；sscanf3601–3611仅包装定位；相邻simple_strtoull/toll作路线区别 |
| [mykernel/lib/digit/kstrtox.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c) | 9c2dce912b90 | 11275/424/424 | includes；fixup25–39、limit50–86、_parse_integer88–91完整；93–136普通路线辨别，不执行kstrtoull |
| [mykernel/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/kstrtox.h) | f8810320d4b6 | 415/12/12 | 全文；KSTRTOX_OVERFLOW L5独立宏，声明普通定位 |
| [mykernel/include/linux/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/kstrtox.h) | ab2e76a8f634 | 7252/155/155 | 包含及所选数值接口声明，完整只读作路线限制 |
| [mykernel/lib/string/string_helpers.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string_helpers.c) | 413b94ed6939 | 27216/1030/1030 | includes、skip_spaces851–856完整；857 EXPORT在体外 |
| [mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h) | 52d748164a42 | 1990/77/77 | 全文；isdigit43–46、_tolower68–70为函数；__ismask23、isspace33、isxdigit35及实际常量各单宏 |
| [mykernel/lib/ctype.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c) | cc61818186e2 | 1392/35/35 | 全文；_ctype全局表仅普通证据 |
| [mykernel/include/linux/kernel/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h) | 6cf9b01e4068 | 1237/40/41 | 全文；INT_MAX L30是单宏；EOF L41 NONE |
| [mykernel/include/linux/lib/stdarg.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/stdarg.h) | 9a5ad455ce16 | 319/11/11 | 全文；va_arg L8仅builtin映射，不认证ABI |
| [mykernel/include/linux/compiler/compiler.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h) | 776d8cf51de2 | 7840/248/248 | 1–80比较profiling/非profiling候选；所选unlikely L77单宏；不认证实际配置 |
| [mykernel/include/linux/compiler/compiler_attributes.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler_attributes.h) | 84864767a56a | 15066/381/381 | includes及fallthrough197–211；选择候选各独立定义，guard普通 |
| [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad | 2658/84/85 | 全文；P4配置和time金丝雀，EOF NONE单列 |
| [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 | 6472/213/214 | 金丝雀及所在函数，直接master反验 |

必要时沿真实include继续只读定位type/compiler依赖；不能把“不确定是否展开”静默升级成真实调用。div_u64所在溢出分支在本包小值下未到达，只记录其分支未到达，不据此认证其函数实现或引入大整数任务。

强制正式锚必须为定义内部1–5连续原物理行：vsscanf宽度/qualifier/%n优先门、数值switch、跳白/负号/数字门、两种helper调用、H/h/l/L/z/default实际目标写和num/next/return；simple_strntoll负号/预算、simple_strntoull前缀门/rv掩码/endp/return；fixup基数与前缀；limit后减门、digit分类/val>=base、溢出前置门、res/rv/s更新、*p及return；skip_atoi真实完整表达式、skip_spaces和所用ctype函数/单宏、INT_MAX、KSTRTOX_OVERFLOW、va_arg与P4。各独立宏分别引用，不跨两个定义；全局_ctype、声明、EXPORT、条件guard和注释仅普通，不能凑P6。

## 3. 完整共同GIVEN与条件边界

每行从vsscanf直接进入；初始buf/fmt指针偏移0。ASCII；char/signed char为有符号8位，unsigned char/u8为无符号8位，s16/short有符号16位、unsigned short16位，int/unsigned int32位，long/unsigned long/long long/unsigned long long/size_t/ptrdiff_t/指针均64位，其中size_t为无符号、ptrdiff_t为有符号。qualifier赋-1后为255；所选INT_MAX宏在该模型为2147483647。类型模型不认证真实编译器或ABI。

buf/fmt分别由下表精确ASCII字节后追加且只追加一个NUL组成，容量等于列出的含NUL总字节，没有隐藏空间。每行X为表列匹配有效类型、初值99的独立可写对象，N为int32初值-777；buf/fmt/X/N全部存活有效、互不别名、无并发。每行重置；typed槽仅按实际到达的va_arg依序提供[X:所列类型*,N:int*]，取槽和写目标分记，不模拟寄存器/栈。

无符号算术按给定宽度取模。**本有限模型额外选定：** simple_strntoll中对unsigned long long幅值取负，先产生unsigned64模值，再返回long long时按对应二补码有符号值解释（u小于2^63取u，否则u减2^64）。这是明确GIVEN，不以“long long64”暗中代替实现相关转换证明；实际编译转换保持UNKNOWN。所有被写入的最终小值在其目标类型表示范围内；z只选无符号%zu，避免读取未选union成员。

另明确选择compiler.h L77的非profiling unlikely候选：参数单次求值、真假保留、没有额外建模副作用；fallthrough仅注解/no-op。实际预处理、profiling配置、编译器内建和链接均UNKNOWN。普通C条件/逻辑短路按源码；同一表达式无源保证的操作数先后不额外指定。完整对象容纳本轮所有实际读取，包括前缀修正发生在宽度门之前的读取；字段宽度不等于对所有辅助读取的物理边界保证。

## 4. A：基数、前缀与停止字符，四行

| case_id | buf文本 | buf完整hex / 容量 | fmt文本 / 含NUL容量 | X类型 / 字节 |
|---|---|---|---|---|
| A164_01 | `0x2a!` | 30 78 32 61 21 00 / 6 | `%i%n` / 5 | int / 4 |
| A164_02 | `010!` | 30 31 30 21 00 / 5 | `%i%n` / 5 | int / 4 |
| A164_03 | `09!` | 30 39 21 00 / 4 | `%i%n` / 5 | int / 4 |
| A164_04 | `2A!` | 32 41 21 00 / 4 | `%x%n` / 5 | unsigned int / 4 |

逐式区分scanner自己的base、simple_strntoull自己的base副本、fixup通过指针改写的该副本；不可将helper的基数修改写回scanner局部。前缀修正后的cp、prefix_chars与limit真正消费数分别记；未消费的停止字符仍可能被实际读到。A03中进制不接受的数字与普通非数字停止分别按真实判断，不引入标准库规则。

## 5. B：小宽度、符号和跳白，六行

| case_id | buf文本 | buf完整hex / 容量 | fmt文本 / 含NUL容量 | X类型 / 字节 |
|---|---|---|---|---|
| B164_01 | `0x2a!` | 30 78 32 61 21 00 / 6 | `%1i%n` / 6 | int / 4 |
| B164_02 | `0x2a!` | 30 78 32 61 21 00 / 6 | `%2i%n` / 6 | int / 4 |
| B164_03 | `0x2a!` | 30 78 32 61 21 00 / 6 | `%3i%n` / 6 | int / 4 |
| B164_04 | `-42!` | 2D 34 32 21 00 / 5 | `%1d%n` / 6 | int / 4 |
| B164_05 | ` \t-42!` | 20 09 2D 34 32 21 00 / 7 | `%2d%n` / 6 | int / 4 |
| B164_06 | `+42!` | 2B 34 32 21 00 / 5 | `%d%n` / 5 | int / 4 |

B05表中`\t`表示单TAB字节09，完整hex是实际依据。B01/B02/B03比较同一完整输入、不同字段宽度；必须先执行fixup再判断prefix_chars<max_chars，未调用limit时rv保持未初始化且不能读取其数值。B04负号+宽1拒绝发生在后继字符读取和数值helper之前；B05前导空白、负号、数字预算及N总偏移分别记。B06显式加号到达哪个数字门、哪些helper/目标均未到达，由本源码决定。禁止补一个宿主scanf的加号处理。

## 6. C：五类typed目标与%n，五行

| case_id | buf文本 | buf完整hex / 容量 | fmt文本 / 含NUL容量 | X类型 / 字节 |
|---|---|---|---|---|
| C164_01 | `-7!` | 2D 37 21 00 / 4 | `%hhd%n` / 7 | signed char / 1 |
| C164_02 | `42!` | 34 32 21 00 / 4 | `%hu%n` / 6 | unsigned short / 2 |
| C164_03 | `-42!` | 2D 34 32 21 00 / 5 | `%ld%n` / 6 | long / 8 |
| C164_04 | `42!` | 34 32 21 00 / 4 | `%llu%n` / 7 | unsigned long long / 8 |
| C164_05 | `42!` | 34 32 21 00 / 4 | `%zu%n` / 6 | size_t / 8 |

逐例核h/hh、l/ll、z的格式读取、qualifier值及具体va_arg类型，不用实际ABI模拟代替typed请求。负号返回的unsigned模值、给定signed解释及目标窄化各列；value和union当前有效成员分账。X写、num++、next判空/str推进、尾%n取第二槽并写N分别记录；%n本身不增加num。局部result和next的间接写不是外部X/N存储，函数退出后的局部生命周期也不能转成可读外部对象。

## 7. 设计端点与独立执行要求

此表是主线发布前的设计预演端点；作者仍须从固定源和裸GIVEN独立构建逐式事件与检查，不可将表或自己的结果抄作oracle。fmt/str/next均相对原buf或fmt起点；UNINIT表示没有初始化，不是任意数值。W为数值转换结束/拒绝时width，Wfinal为最终源局部；所有行自身返回在L3591。

| 行 | fmt / str | num | 已取槽 | X | N | W / Wfinal | next | helper基数 / prefix |
|---|---|---:|---:|---:|---:|---|---|---|
| A164_01 | 4 / 4 | 1 | 2 | 42 | 4 | -1 / -1 | 4 | 16 / 2 |
| A164_02 | 4 / 3 | 1 | 2 | 8 | 3 | -1 / -1 | 3 | 8 / 0 |
| A164_03 | 4 / 1 | 1 | 2 | 0 | 1 | -1 / -1 | 1 | 8 / 0 |
| A164_04 | 4 / 2 | 1 | 2 | 42 | 2 | -1 / -1 | 2 | 16 / 0 |
| B164_01 | 5 / 1 | 1 | 2 | 0 | 1 | 1 / -1 | 1 | 16 / 2 |
| B164_02 | 5 / 2 | 1 | 2 | 0 | 2 | 2 / -1 | 2 | 16 / 2 |
| B164_03 | 5 / 3 | 1 | 2 | 2 | 3 | 3 / -1 | 3 | 16 / 2 |
| B164_04 | 3 / 0 | 0 | 0 | 99 | -777 | 1 / 1 | UNINIT | 未调用 |
| B164_05 | 5 / 4 | 1 | 2 | -4 | 4 | 2 / -1 | 4 | 10 / 0 |
| B164_06 | 2 / 0 | 0 | 0 | 99 | -777 | -1 / -1 | UNINIT | 未调用 |
| C164_01 | 6 / 2 | 1 | 2 | -7 | 2 | -1 / -1 | 2 | 10 / 0 |
| C164_02 | 5 / 2 | 1 | 2 | 42 | 2 | -1 / -1 | 2 | 10 / 0 |
| C164_03 | 5 / 3 | 1 | 2 | -42 | 3 | -1 / -1 | 3 | 10 / 0 |
| C164_04 | 6 / 2 | 1 | 2 | 42 | 2 | -1 / -1 | 2 | 10 / 0 |
| C164_05 | 5 / 2 | 1 | 2 | 42 | 2 | -1 / -1 | 2 | 10 / 0 |

设计账为13行返回1、2行返回0；13次X标量存储、13次N int存储、26槽。vsscanf的skip_spaces15实例、skip_atoi5实例，simple_strntoll9、simple_strntoull13、fixup13、limit11，_parse_integer实际请求0。内部*p=结果及*endp=cp另账；不是13次“返回码”，也不是目标字节写次数。

作者逐行给出所有源表达式读取（buf/fmt含同址重复、ctype表另账）、真实源path/line、条件/短路、局部pre/post、参数、内部间接写、每次取槽和目标写、返回消费及自身返回。limit中的size_t max_chars--必须保留旧值和新值，旧零时条件失败仍回绕；不能因随后无输入读而删掉这次局部副作用。prefix产生的cp、limit自有s、返回rv掩去高位后的cp和调用者next分别记录；不能把按值helper局部指针直接移进调用者。小数值下溢出前置门实际求值为假、div_u64未调用要有实际轨迹证据，不扩写成整数全域安全结论。

## 8. 六件、图与自检

唯一写区`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-numeric-conversion-164/`，只新增MANIFEST.md、kernel-scanf-numeric-conversion.md、facts-and-boundaries.yaml、kernel-scanf-numeric-conversion-paths.dot、deferred-findings.yaml、evidence.md。MANIFEST完整留新席execution_handoff_receive与receiver_guidance_load实际值、五profile、fresh G00、真实read_channel、P6整数和D00=[]；facts可解析YAML/JSON，封存完整GIVEN、15行逐式事件、读取域/内部和外部写分账、每条返回。正文说明三专题差异，deferred保留qualified历史ID及未认证范围，evidence正式短窗与普通定位分开。

DOT按case隔离，真实有序完整表达式可接LOCAL_CONTROL；同一表达式未定顺序合组。真实直接调用只按已读源列vsscanf→skip_spaces/skip_atoi/simple_strntoll/simple_strntoull、simple_strntoll→simple_strntoull、simple_strntoull→fixup/limit；sscanf→vsscanf仅包装定义关系。helper按值返回、*p/*endp写和调用者赋值使用明确数据关系；条件宏选择与typed槽作CONDITIONAL_BINDING，不把GIVEN写成已认证ABI。未发生的_parse_integer/kstrtoull/div_u64不要画进15行已执行事件链。

P1–P13全适用；P9可达1–8/11/13实核，9无代码/10无补丁/12非降级可NA；完整本地P9仍NOT_RUN。P6逐件实计，1–5物理行、定义归属和原字节分别核，不设引文或问题数量配额。源局部、模型辅助字段、C返回值明确区分，void请求不得伪造函数返回。允许自写有限文本/字节/整数核验，不执行项目C/ASM/脚本、宿主scanf、预处理、编译链接或Graphviz。

## 9. 新席加载、fresh G00与占用门

229列出的16项目规范共1606 LF（新版00 454 LF，Blob d549b653c5a9）必须新C12b本人全文读；MA有效v1.4-r10.266、同版1.1-r9.260十五全文及采用/入口/模型登记和建设适用段也自己实读；Mne current四局部来源自己读，§7命名段完整。主线/旧席已读不能代签；79同版复用只从新席本人此次实际全文读取之后适用。fresh核MA master/建设和Mne master有效版本，有真变化读相应全文，加载不替换164任务。接收、刷新与当前胜任/容量分别记录，缺项据实保留并补读；不猜接收时刻、不冒签后台或effort。

1. 到达取本正式入口真实最终lead；exec=c6df323d38dc、time=a039d9803ade、直接master=e8e60cd19540。原PR16 Open/Ready、17原标题Open/Draft，原head/base master、未合并，开放全分页至空；不新建分支/PR。
2. 163六件固定/活动/API Blob同1186521字节/40813 LF/0 CRLF；单父a3ae7b3feaa7、一提交六新增，旧2301执行保持。新席以当前exec2709项/2307非tree和本主线发布后2102项/1865非tree为全部冻结基线，仅核旧身份/消费限定，不重算已通过163技术或重开R161补正。
3. 本次主线写前322评论/91正，发布同一评论3标记后入场应323评论/94正；40负均零。完整清单见检查点，按逐字/真ID验证，不以总数替代。163作者7255106143、163发令7254609080、本轮新正式入口直接双读并与全分页正文/created_at/updated_at一致。不要新发独立接收评论。
4. 新164结果目录和任意身份164作者在入场必须零；不能只查EXEC-29或有限负表。写前再读四refs、两PR/开放页、全评论与任意作者/目录占用。未知并行变化不覆盖；双time金丝雀、直接master反验、公约原句实际核。

## 10. 唯一发表与实际G04

只在原exec分支以c6df323d38dc为唯一父，expected_sha匹配且force=false，唯一提交恰六新增，无其它改删；预计2716树项/2313非tree。先对固定提交/活动exec/API Blob六件逐字回读、独算Blob/字节/行尾，核父/compare和旧2307执行及全部1865主线冻结，再发表唯一作者评论：

MYOS2-LEAD-002-CHAT-EXEC-29 / CORE-KERNEL-SCANF-NUMERIC-CONVERSION-164 / FORMAL_DELIVERY

发表快照actual_G04=PENDING_POST_PUBLICATION、mainline_acceptance=PENDING；随后新真实ID直接双读/完整分页到空，94旧正加新作者为95、40负零，预计324评论、旧323正文/两时间全部冻结；四refs、原两PR/开放页、六件三渠道、单父六新增及旧对象再核。实际通过后才READY_FOR_MAINLINE_REVIEW、STOP_WRITING；不改已发表快照补签PASS，不进入165。

63先核失败动作是否已实际生效，再首次加三次10/20/40秒或实质工作间隔有限恢复；成功动作不重复。按198最后给一个原生3–6行短块，标题“164｜下面一段转发给 MYOS2-A-C12”，仅一个真实作者入口，请C12使用Pro独审并同轮后继。完整材料放仓库，不让Owner拼接多段规范或重新给开工许可。

## 11. 发布前READY、计数与边界

主线已从固定源及裸GIVEN先独立手推15行封存，候选另建有限模型；独立READY席只收裸GIVEN/固定源码，先封存再比对。三方端点、读取边界和关键副作用一致后才正式发令，READY只证明任务可执行/可审查，不替未来作者签成果或真实运行。实际封存身份与核对结果见同提交检查点。

C12首次成功发布164计4→5（160–164），交接/补正/恢复不加数；C11历史8、C10历史11保持，本代8/10未到。阶段2，新席只写六件及唯一作者评论，不改源码/旧件/旧评论/主线/PR元数据，不新分支/PR、不合并/强推/删除、不跨仓写或新增付费API。完整本地P9、项目程序/脚本、预处理、编译链接、Graphviz、QEMU/实机/真实I/O均NOT_RUN；实际宏/编译转换/链接/ABI、外部调用者/对象、字符集和后台型号/effort未认证。
