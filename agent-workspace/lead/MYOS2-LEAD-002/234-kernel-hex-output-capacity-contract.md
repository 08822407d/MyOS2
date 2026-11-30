---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
conversation_display_name: MYOS2-A-C12 内核分析主线续建
produced_by: GPT-6 Astra Pro（系统身份；实际后台与effort未独立认证）
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-11-30'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
direct_master_short12: e8e60cd19540
lead_before_publication_short12: 1a1107127328
execution_pin_short12: d2d0132d9c9b
read_channel: GitHub connector；自写有限文本/字节/整数/元数据核验
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
- "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
- "\tthis_cpu = smp_processor_id();"
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
self_check_scope: 主线三件无新增正式源码短窗；作者166的27/27/0独立重核，与旧165的45及旧164的83分账。
full_local_P9: NOT_RUN
actual_G04: PENDING_POST_PUBLICATION
owner_decisions_requested_now: []
mainline_design_count:
  before: 7
  after_first_release167: 8
  first_batches: 160–167
  thresholds:
  - 8
  - 10
historical_counts:
  C11: 8
  C10: 11
followup_id: CORE-KERNEL-HEX-OUTPUT-CAPACITY-167
record_type: bounded_execution_contract
document_number: 234
status: READY
executor_display_name: MYOS2-A-C12c 代码分析执行
executor_identity: MYOS2-LEAD-002-CHAT-EXEC-30
model_per_owner: GPT-6.2 Sol＋Extra／高推理
scenarios: 3
case_rows: 18
D00: []
allowed_result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-output-capacity-167/
allowed_files:
- MANIFEST.md
- kernel-hex-output-capacity.md
- facts-and-boundaries.yaml
- kernel-hex-output-capacity-paths.dot
- deferred-findings.yaml
- evidence.md
predecessor_verdict: 166 PASS_PENDING_LOCAL / PASS_BOUNDED_SOURCE_MODEL
nonblocking_predecessor_note: N166-RECEIVE-FIELD-READING
---

# 234号合同 · 第167批 · 十六进制输出与缓冲容量

**继续由MYOS2-A-C12c 代码分析执行／EXEC-30，使用Owner指定GPT-6.2 Sol＋Extra／高推理，在本人规范刷新与fresh G00通过后，连续完成三专题18行、六件、唯一提交/作者回执及实际G04。** 166已由[本轮主审](reviews/CORE-KERNEL-BOOL-HEX-CONVERSION-166-review.md)裁定PASS_PENDING_LOCAL / PASS_BOUNDED_SOURCE_MODEL，新P6=27/27/0，D00=[]；原165及历史限定保持。无需另等开工。执行后STOP_WRITING，回C12 Pro独审并同轮后继，不自行进入168。

首次设计167令C12累计7→8，触发8批提醒；10批提醒及C11历史8/C10历史11保留。完整来源、普通排重21对象、规范与冻结清单、独立READY及恢复断点在[本轮检查点](checkpoints/2026-11-30-boolhex166-reviewed-hexoutput167.md)。本合同技术§1–6、治理§7–9共同适用，设计端点不代签作者执行。

## 1. 技术增量与限定范围

166处理布尔前缀、单值十六进制分类和成对解码；167沿同一活动源码转向编码输出与容量控制：A以两行分别分析 `hex_byte_pack` 和 `hex_byte_pack_upper` 的两个表索引、两次写入与指针返回；B以三行分析 `bin2hex` 的计数后减、输入指针后增、嵌套pack返回及调用者dst接收；C以十三行分析 `hex_dump_to_buffer` 的row/group归一、前置容量门、逐字节输出、填充、可选ASCII以及两类返回表达式。每个专题均有独立活动定义和独立证据链。

所有对象均有效，所有输入小而有限。本组不选执行 grouped `snprintf`／`get_unaligned`、`print_hex_dump`／`printk` 的路径；C13保留groupsize=8，但必须从实际前置门证明未到grouped分支，不能把“范围不选”当作真实可达性证明。不扩到其它dump输入域、真实设备输出或运行性质。历史及166裁定按本轮主审继承，本技术节不改写旧结果。

## 2. 固定源与必读范围

源固定 `time@a039d9803ade`。下表是十四源的必读范围及已核字节身份，完整路径、Blob与LF/物理行分别登记；必读清单不等于新执行者已读声明。源码中的活动定义与宏绑定均为本有限模型所选源绑定，真实include搜索、配置、预处理、ABI和链接仍未认证。

| 固定源路径 | Blob短12 | bytes / LF / 物理行 | 必读范围及作用 |
|---|---|---:|---|
| [mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h) | 52d748164a42 | 1990 / 77 / 77 | full77; __ismask23/isprint30/isascii37 and relevant constant single macros12–19; table declaration21 ordinary |
| [mykernel/include/linux/compiler/compiler.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h) | 776d8cf51de2 | 7840 / 248 / 248 | full applicable source/header text; macro/typedef/include contexts separated from executed behavior |
| [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | 101d49bbd30f | 906 / 41 / 42 | full42 physical/41LF; candidate include atL11, actual include search UNKNOWN |
| [mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) | ef531baa8317 | 6524 / 240 / 241 | full241 physical/240LF; bool46,size_t71,ulong105 ordinary; actual underlying widths selected GIVEN |
| [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | 14802a5ae5f4 | 874 / 38 / 39 | full39 physical/38LF; ordinary signed/unsigned aliases includingu8 |
| [mykernel/include/uapi/linux/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/types.h) | a4b78ee2a072 | 1984 / 66 / 67 | full67 physical/66LF; literal <asm-generic/int-ll64.h> atL5, candidate resolution only |
| [mykernel/include/linux/kernel/stddef.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/stddef.h) | 73e39f650fb0 | 3449 / 99 / 100 | full applicable source/header text; macro/typedef/include contexts separated from executed behavior |
| [mykernel/include/linux/kernel/kernel.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h) | 427f61c87a95 | 17837 / 509 / 510 | full510 physical/509LF; active hex.h include38; grouped-format declarations ordinary, no real-link certification |
| [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad | 2658 / 84 / 85 | full85physical/84LF; P4 plus timecanary41 |
| [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 | 6472 / 213 / 214 | canary79 plus complete containingpanic definition |
| [mykernel/lib/digit/hexdump.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c) | 44e5a2adf92a | 8661 / 295 / 295 | full295; ordinary hex tablesL17/L19, bin2hex90–97 and full hex_dump_to_buffer130–229; grouped snprintf/get_unaligned and print_hex_dump not analyzed as executed routes |
| [mykernel/include/linux/kernel/hex.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h) | 595df1c69486 | 891 / 35 / 35 | full35; lowerpack11–16, upperpack22–27, exact own macros8/9/19/20; declarations ordinary |
| [mykernel/include/linux/kernel/log2.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h) | 2a356cdf8877 | 6968 / 250 / 250 | full250; is_power_of_2 function38–41, active ulong parameter; other log2/bitops routes excluded |
| [mykernel/lib/ctype.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c) | cc61818186e2 | 1392 / 35 / 35 | full35; exact global _ctype256 values ordinary table, L16 entry32 and L27 entry127; no table row is a function formal anchor |

活动定义为 `hex.h` L11–16的 `hex_byte_pack`、L22–27的 `hex_byte_pack_upper`；`hexdump.c` L90–97的 `bin2hex`、L130–229的 `hex_dump_to_buffer`；`log2.h` L38–41的 `is_power_of_2`。所选宏各自取自身单定义：`hex.h` L8/L9/L19/L20；`ctype.h` L23的 `__ismask`、L30的 `isprint`、L37的 `isascii`，以及需要作宏值结论时L12–19的各单宏。`isprint`实际有 `!= 0`，不能将位掩码的非零中间数直接当最终返回值。

普通索引须列 `hexdump.c` L17/L19的两张十六进制全局表；`ctype.c` L11–35的完整256项 `_ctype`，本组实际访问的32与127分别定位L16与L27。全局表、extern声明、typedef、include、enum、guard均不计函数正式窗。类型候选链仍为 `types.h` L6 → `uapi/linux/types.h` L5 → 已读候选 `linux/kernel/asm-generic/int-ll64.h` L11 → `uapi/asm-generic/int-ll64.h` L20–21；L5字面include为 `<asm-generic/int-ll64.h>`，不能把候选路径冒充真实搜索结果。`types.h` 的bool L46、size_t L71和ulong L105均为普通定位；ulong必须绑定本次unsigned long／unsigned64 GIVEN。

强制正式证据覆盖：两pack的高低位写及自身返回；bin2hex的 `_src` 初始化、count后减、直接调用与dst接收及最终返回；dump的row/len/group归一、除余数与ascii_column、两个前置门、三个group判定、byte循环及三个容量门、trim、ASCII门/填充/ASCII循环、nil与overflow2/overflow1；power helper完整短路表达式；所用宏；P4配置窗和双time金丝雀。dump后半部实际普通定位为group判定159/170/181、byte循环193、三容量门194/198/201、读196、写197/200/203、trim205–206、ASCII门208、填充211–214、ASCII循环216–220、nil223–224、overflow226–228。正式窗仍须1–5原行、同一函数或单宏定义内，不能把198–203六行或133–138六行原样充作一个合规短窗。普通行号清单本身不充当正式引文或P6。

## 3. 共同GIVEN与类型约束

每行直接进入输入表列出的活动定义。每行独立重置；IN物理容量恰等于表列字节个数；所有IN、OUT及只读表对象存活、对齐、彼此不别名，无并发。IN是精确原始二进制字节数组，不是字符串，不额外附加NUL。所有OUT初始逐字节为十六进制7e，即十进制126。linebuflen=0仍配有一个真实可写的单元素OUT；名义许可长度0不能等同于零长度C对象。其它C行OUT物理容量恰等于linebuflen；A/B按表列物理容量。除A02的buf=OUT+1外，所有对象指针起始偏移0。

选择ASCII；char为signed8、unsigned char及u8为unsigned8；bool为 `_Bool`、值0/1、对象大小1；int/unsigned int为signed32/unsigned32；long/unsigned long为signed64/unsigned64；ulong为unsigned long，即unsigned64；size_t为unsigned64。指针表示为对象身份加偏移，选定指针大小64，允许同一有效数组内及恰one-past的形成，解引用另核有效下标。每个实际求值的有符号中间结果都须可表示，否则在该操作前停止。无符号算术按相应位宽模运算。u8/char/bool按本给定域整数提升为signed32，后续usual arithmetic conversions逐项记录；本组nibble位移的被移位值为非负int。

本组对unsigned64返回到int32的转换另给明确模型规则：先 `low32 = value mod 2^32`，low32小于2^31时取low32，否则取low32−2^32。此为本模型的明确GIVEN，真实编译器对此转换的选择UNKNOWN。不能以宿主语言转换、常识ABI或Linux惯例替代它。

选择 `hexdump.c` 的 `hex_asc`／`hex_asc_upper`、`lib/ctype.c` 的 `_ctype` 为稳定只读表；选择所列活动函数和宏作为调用/展开绑定；属性及内联选择不增添本模型副作用。该选择不能升级为真实编译或链接证明。bin2hex/pack没有长度参数，实际写入须由物理容量逐项核定，不能假定它们自动增加终止字节。

## 4. 十八行固定裸输入

十六进制列均是精确字节；OUT未列内容均初始7e。C列顺序为 `len, rowsize, groupsize, linebuflen, ascii`。输入身份冻结于 bare-givens167.json 的 SHA256：`407361129ae793b5 / c353b4f94c78ca72 / f659b314a3cd3b4b / 07b4e3de8bf6aec9`。本表不新增第十九行。

| case | 入口 | IN或按值byte | 参数与物理OUT |
|---|---|---|---|
| A167_01 | hex_byte_pack | byte=af | buf=OUT+0；OUT[2] |
| A167_02 | hex_byte_pack_upper | byte=af | buf=OUT+1；OUT[4] |
| B167_01 | bin2hex | ab | count=0；OUT[1] |
| B167_02 | bin2hex | 00 | count=1；OUT[3] |
| B167_03 | bin2hex | 12 af ff | count=3；OUT[7] |
| C167_01 | hex_dump_to_buffer | 00 | 0,16,1,0,false；物理OUT[1] |
| C167_02 | hex_dump_to_buffer | 00 | 0,16,1,1,false；OUT[1] |
| C167_03 | hex_dump_to_buffer | af 21 | 2,16,1,1,false；OUT[1] |
| C167_04 | hex_dump_to_buffer | af 21 | 2,16,1,2,false；OUT[2] |
| C167_05 | hex_dump_to_buffer | af 21 | 2,16,1,3,false；OUT[3] |
| C167_06 | hex_dump_to_buffer | af 21 | 2,16,1,4,false；OUT[4] |
| C167_07 | hex_dump_to_buffer | af 21 | 2,16,1,6,false；OUT[6] |
| C167_08 | hex_dump_to_buffer | af 21 | 2,16,1,7,false；OUT[7] |
| C167_09 | hex_dump_to_buffer | af 21 | 2,5,0,7,false；OUT[7] |
| C167_10 | hex_dump_to_buffer | 20 7f 80 | 3,16,2,53,true；OUT[53] |
| C167_11 | hex_dump_to_buffer | 20 7f 80 | 3,16,2,51,true；OUT[51] |
| C167_12 | hex_dump_to_buffer | af 21 | 2,32,16,7,false；OUT[7] |
| C167_13 | hex_dump_to_buffer | 00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 | 17,16,8,0,true；物理OUT[1] |

## 5. 设计端点及必须解释的数据依赖

端点由根手推在候选输出前封存，独立候选在未读根手推时另行封存，再作368字段合读一致；此项设计记录不能代替盲READY、作者重建或作者P6。下表是有限设计结论，执行者必须由固定源码重建每个实际节点，不能只复制端点。

| case | 最终OUT（十六进制） | 返回 | 输入字节读偏移顺序 | 外部写次数 | postfix次数 |
|---|---|---|---|---:|---:|
| A167_01 | 61 66 | char*：OUT+2 | 无 | 2 | 2 |
| A167_02 | 7e 41 46 7e | char*：OUT+3 | 无 | 2 | 2 |
| B167_01 | 7e | char*：OUT+0 | 无 | 0 | 1 |
| B167_02 | 30 30 7e | char*：OUT+2 | 0 | 2 | 5 |
| B167_03 | 31 32 61 66 66 66 7e | char*：OUT+6 | 0,1,2 | 6 | 13 |
| C167_01 | 7e | int32：−1，overflow1 | 无 | 0 | 0 |
| C167_02 | 00 | int32：0，nil | 无 | 1 | 0 |
| C167_03 | 00 | int32：5，overflow2 | 无 | 1 | 1 |
| C167_04 | 61 00 | int32：5，overflow2 | 0 | 2 | 2 |
| C167_05 | 61 66 00 | int32：5，overflow2 | 0 | 3 | 3 |
| C167_06 | 61 66 20 00 | int32：5，overflow2 | 0 | 4 | 5 |
| C167_07 | 61 66 20 32 31 00 | int32：5，overflow2 | 0,1 | 6 | 7 |
| C167_08 | 61 66 20 32 31 00 7e | int32：5，nil | 0,1 | 7 | 9 |
| C167_09 | 61 66 20 32 31 00 7e | int32：5，nil | 0,1 | 7 | 9 |
| C167_10 | [0..7]=32 30 20 37 66 20 38 30；[8..49]各20；[50..52]=2e 2e 00 | int32：52，nil | 0,1,2,0,1,2 | 54 | 60 |
| C167_11 | [0..7]=32 30 20 37 66 20 38 30；[8..49]各20；[50]=00 | int32：52，overflow2 | 0,1,2,0 | 52 | 57 |
| C167_12 | 61 66 20 32 31 00 7e | int32：5，nil | 0,1 | 7 | 9 |
| C167_13 | 7e | int32：51，overflow1 | 无 | 0 | 0 |

A须区分两张表、unsigned8提升后mask/shift的int类型、两个旧buf地址和两次buf后增。A01返回one-past合法形成但不可据此继续读；A02只改中间两字节。B01的count旧0仍后减为unsigned64最大值，但门假，无IN读、pack帧或写；B02/B03最后一个旧0门同样后减。B02/B03的_src终态偏移1/3，dst终态2/6；src形参仍偏移0。B03三个嵌套pack分别返回OUT+2/+4/+6，逐次由调用者dst赋值消费，不能把各子帧的buf后增直接当调用者dst已同步变化。A/B末尾7e保持不能被补成NUL。

dump归一必须保留顺序与类型：rowsize先限定16/32，再以含size_t的比较夹len；groupsize按值转换到ulong后进入power helper，非零门短路、`n-1`、按位与、相等及 `_Bool` 返回分开；调用者再作逻辑非与 `||`。C09中rowsize5→16、groupsize0→1；power(0)的 `n-1` 未求值，`groupsize>8`也短路未求值，之后才计算余数，不能虚构除零。C10/C11的power(2)为真，随后len3%2非零使group→1。C12的power(16)为真，`>8`才使group→1，保留rowsize32，ascii_column=97。其余相关普通行ascii_column=49。

`len % groupsize`、`len / groupsize`及 `j < len`须按size_t参与的usual arithmetic conversions取unsigned64；ngroups的赋值转换另列。`rowsize*2+rowsize/groupsize+1`内部为int32，先核有符号中间值再赋值。每个容量门的 `lx+2`先是int32，再与unsigned64 linebuflen比较；不能把加法本身误写为unsigned64。

C01的名义容量0门先于len0门，OUT保持7e；overflow返回 `?:` 的true臂 `ascii_column+len`类型为unsigned64，因此即使只选择false臂，false臂int32的−1也先转换为unsigned64最大值，整个条件表达式再依本GIVEN转换回int32−1。未选择的true臂不执行，但参与确定条件表达式类型。C02经过len0门写一个NUL并直接返回lx=0。C03第一容量门失败，在读取IN之前写NUL；C04/C05依次展示仅高位、完整两位后失败，不能根据最终字符串补读或补写未执行部分。

C06在下一轮第一容量门停止，j=1、lx=4；C07在第二个字节的空格门停止，j=1、lx=6；C08完成两轮后先写尾空格再以lx--回退，nil覆盖同一尾空格为NUL，j=2、lx=5。C07/C08具有相同有效文本与返回数值，却有不同写次数、局部量及退出路径。最终OUT与实际每次写历史分开记账。

C10/C11的hex阶段读0,1,2并写9字节，trim将lx9→8，随后41次填充写OUT[8..48]；第8号元素因此出现再次写入。ASCII阶段C10再读0,1,2，C11只读0即在下一容量门停止。C10最后j=3、lx=52、ch=128；C11最后j=1、lx=51、ch=32。ctype只实际读 `_ctype[32]=160` 和C10中的 `_ctype[127]=8`：mask151使32的中间掩码为128，经 `!=0` 后为int1；127的结果为int0。对128，isascii为假，isprint及 `_ctype[128]`读取均被短路。所选三元臂才求值；char存储转换在最终写入前单列。

C13先len17→16，保留group8，ngroups=2、ascii_column=35；容量0门直达overflow1，返回表达式unsigned64的35+16=51再转int32。j/ch/ret均仍UNINITIALIZED；不进入grouped局部指针声明，不读IN或表，不调用snprintf/get_unaligned，也不写OUT。未初始化局部量只能登记分析状态，不能读出数值。

设计汇总为18入口＋4嵌套pack＋13嵌套power=35函数实例；IN读取25、全局表读取48（hex表45＋ctype表3）、外部写156；postfix185，其中所有pack的buf后增12、B的count后减7和_src后增4、C的lx后增139/lx后减5/j后增18。候选表示另展开4030表达式、1957事件及887次算术检查；这些是该候选的表示统计，不规定作者节点编号或相同粒度的配额。作者须完整覆盖等价语义、每个实际读取/写入/调用、每个实际求值节点及必要跳过证明。

## 6. 六件、图与证据

唯一新增写区为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-output-capacity-167/`，恰六件：`MANIFEST.md`、`kernel-hex-output-capacity.md`、`facts-and-boundaries.yaml`、`kernel-hex-output-capacity-paths.dot`、`deferred-findings.yaml`、`evidence.md`。本批D00=[]，不得增加第七件或另交历史勘误。

MANIFEST记录本人当前规范刷新、当前胜任/容量判断、fresh G00、D00=[]、新P6真实整数及认证边界。facts须为可解析YAML/JSON，包含十八行GIVEN、对象/帧与生命周期、条件每个实际操作数及短路跳过、每个表达式的类型/值/数据依赖、读取与写入、postfix旧表达式值和新局部状态、被消费的子调用返回、终态物理对象和分析用局部量。正文解释三专题的新增结论、相同返回下的写历史差异，以及有限GIVEN对结论的约束；deferred保留所有qualified旧边界并明确本组未证明的更大域/链接/执行；evidence将正式短窗和普通索引分账。

DOT按case隔离。LOCAL_CONTROL仅表示源码确有的完整表达式或分支控制顺序；DIRECT_CALL对应每个实际嵌套调用；RETURN_DATA从各子帧自身返回连到bin2hex的dst赋值或dump的逻辑非消费者。EXPRESSION_DATA等依赖边在schema中定义，连接所选类型转换、运算、地址、表索引及最终消费者，不能将纯二元操作数或函数实参的列表顺序画成C额外规定的求值顺序。`*buf++=...`、`linebuf[lx++]=...`的旧地址/旧下标与后增后的局部状态分离； RHS运算与LHS后增无额外总序，但逻辑短路、本次写发生以及下一完整表达式必须准确。CONDITIONAL_BINDING记录本次选择的类型/宏/声明/表绑定，不冒充真实预处理、ABI或链接。

P1–P13按主线现行规则执行。正式短窗按原字节/TAB/LF/EOF/单定义逐条核回；全局、typedef、include、声明等普通定位不凑P6。作者自主展开可使用自己编写的有限文本/字节/整数核验；不得执行项目C/ASM/脚本、预处理、编译链接、Graphviz、QEMU/实机或真实I/O，不采用宿主转换/显示函数作为oracle。完整本地P9、真实运行、实际后台模型与推理档不能由本静态模型认证。

## 7. 本人规范刷新、当前接收记录与fresh G00

继续使用「MYOS2-A-C12c 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-30，Owner指定GPT-6.2 Sol＋Extra／高推理。不是重新改派，不重做233接收，也不将其他席位的读取当本人已读。到达本次真实正式发令后，先核本人当下胜任/容量及可见型号；这是定性时点判断，没有精确token量测或未来容量保证。后台及effort无独立证据仍UNATTESTED。

本人刷新[233§3–4](233-executor-continuation/00-C12b-to-C12c-recovery-package.md)的16项目规则及现行MA、Mne适用来源；16规则仍1625 LF（00 d6073fd09091／473 LF／62594B，其余15共1152 LF）。79允许本人同一有效会话实际全文读过且版本未变的材料复用，但必须fresh核版本并记本人真实范围；新会话或未读材料必须全文加载，不继承主线/辅助席已读。198仓库全文及双向短入口、210/223的8/10提醒、第24条原分支继续有效。

当前MA master b234c6c91a2e、建设4a6bfc3eac19；有效链为入口881fd8c1076e→48采用03c90e03c950→47 v1.4-r10.266 e3c7e284a6c4，同版1.1-r9.260归档3492039a99ba中01–14、16共15全文。十五原件94545B/530 LF，合并FULL-RULES95293B/550 LF，统计不混用。模型登记0924de22a54d。入场381a98311004的§323及83/04、05仍作已读历史；先核590检查点f7c309c4d59b／2040 LF的L1–35、§324 L2038–2040，以及84/00正式复核全文19 LF、84/01范围全文33 LF、84/04候选包面全文35 LF，明确新共用1.1-r10.359仍待版本/范围批准。末次写前590→4a6只增补#360进度体验记录及导航，检查点c3725f7dce99仍2040 LF、§324和采用段未变；#360明确候选定版仍待决定。47/48/45未改，候选不自动采用。具体固定链接及16规则表见本轮检查点，45只读解码不算执行项目代码。

Mne master b596165ecee9：README03e50b9c9723全文44 LF、接收命令4db4a5ceaaff全文86 LF、人工批准规范058bdbbe3ccb全文272 LF、命名登记2d930f07381e的§7 L445–584；均为本任务局部来源。fresh head若变，按实际适用内容/采用决定核清，不把无关维护提交当新义务或自动阻断。五profile明确project_guidance=required、meta_agent_guidance=required、mnemosyne_guidance=no、mnemosyne_receive_format=task_local_only、mnemosyne_naming=required；Mne自身采用不自动变成本MyOS2业务规范。

MANIFEST当轮显式记录任务接收与本人guidance_refresh：真实234发令URL/ID和固定lead、身份/阶段2/167/原分支、所读路径/版本/实际全文或本人同版复用范围、missing_or_unchecked、current_task_preserved、五profile及其实际状态、refresh_completed、当下胜任/容量、下一步、真实时间及时区或UNKNOWN。对于仍引用的233，明确package_present及package_status=non_execution_source_transfer_artifact，业务执行来源是Owner当前请求、原00/28/第24条与234合同；这不是重新宣称166曾有相同字段。233原接收时间及166原缺键保持历史，不倒填、不追签。不把本轮发令时刻自动当本人接收时刻；缺项确实为空才写[]，全部必读实际完成才refresh_completed=true。此落实主审N166-RECEIVE-FIELD-READING，不构成新D00或重交166。

fresh G00必须完成：

1. 从本次正式评论取得真实发布lead；exec d2d0132d9c9b、time a039d9803ade、直接master e8e60cd19540。原PR16 Open/Ready、PR17原标题Open/Draft、各自原head/base master且未合并，开放分页到空。PR.base_sha不是直接master；PR顶部短导航可以是站内根路径，点击到同一真实评论，旧正文仍须冻结。
2. 166六件按固定提交/活动exec/API Blob三渠道回读，独算Git Blob/UTF-8字节/LF/EOF；总819533B/28880LF，唯一父71004e96c406，compare一提交六新增。旧165及164合读按166主审限定消费，不重跑历史模型或重开闭合项。exec完整2730树项/2325非tree；本次主线发布后预计2115树项/1877非tree，全部作为167入场冻结基线。
3. 发表前329评论/104正/52负零，本轮一条主线评论含两枚新增正后，入场应330评论/106正；本轮增列EXEC-24至29的167错误身份六负，合计58负零。旧104逐字及真实ID、两枚新正和58负完整清单在检查点。作者166入口7265583035、本轮真实发令与恢复入口7259320194直接双读，并与完整分页id/body/created_at/updated_at一致；旧330条全部四字段冻结。167任意身份作者和新结果目录入场为零。
4. 实核公约整句、双time金丝雀及直接master反验；读取本次166主审、检查点及本合同全文，166正文/deferred/MANIFEST全文及六件身份；12历史对象与164–166九件的定点排重按检查点固定路径，不声称穷尽全部历史。
5. 写前再fresh四refs、两PR/开放页、两完整树、全部评论及167任意作者/目录占用；确认无未知并行变化。若有新增成果，保全归属，停受影响写；不覆盖、改署、重发、强推。按63先核实际效果再有限恢复，成功写不重复，不把工具断连等同远端未写。

## 8. 唯一六件提交、作者回执与实际G04

只在原exec分支claude/dazzling-cori-q0dnyt，以d2d0132d9c9b为唯一父、expected_sha匹配、force=false，一次提交恰六新增。预期2737树项/2331非tree；原2325执行对象、全部1877主线对象逐path/mode/type/sha/size不变。不得写内核源码、旧成果、旧评论、lead或PR元数据，不新分支/PR、不合并/强推/删除、不跨仓业务写或新增付费API。

提交后先回读父/compare、六件固定提交/活动exec/API Blob及全部冻结对象，再发唯一PR17顶层作者评论，逐字标记：

MYOS2-LEAD-002-CHAT-EXEC-30 / CORE-KERNEL-HEX-OUTPUT-CAPACITY-167 / FORMAL_DELIVERY

六件与评论的发表快照actual_G04=PENDING_POST_PUBLICATION、mainline_acceptance=PENDING，不提前签PASS。取得真实新评论ID后直接双读并与完整评论分页至空合读，预期331评论、107正逐字真实ID各一次、58负零，旧330条四字段保持。再核四refs、原两PR/开放页、全部旧对象、六件三渠道及唯一父/compare。实际G04通过才READY_FOR_MAINLINE_REVIEW、STOP_WRITING，不修改发表快照追签，不自行进入168。

若工具报错，63要求先核真实效果，只恢复本人已核明相符的缺项；可用10/20/40秒或实质工作间隔有限重试，遇明确拒权不反复尝试。完成后依198给Owner一个原生3–6行可单独转贴短块，标题“167｜下面一段转发给 MYOS2-A-C12”，仅一个真实作者评论URL，报告唯一提交、新P6、D00、实际G04与停止状态，要求C12 Pro独审并同轮后继；完整技术与核验账留仓，无需Owner拼接长包。

## 9. READY、计数与未认证边界

主线在未读候选输出前只据裸GIVEN及固定源封存手推，独立候选另封存后比对；再由未见两路输出的独立READY席先从同一裸输入和fresh源码完整建模并封存，之后才审查本合同和比较。封存身份、实际差异处理、全量核对结果与定点排重在本轮检查点。设计预演与READY均不是作者成果，不代签本人刷新、G00、P6、G04或未来主线验收；作者必须独立建模，不能照抄端点表当oracle。

C12原首次设计160–166共7批；本次167第一次成功发布计7→8，触发8批提醒，10批提醒保留；旧166接续7→7不再计数。C11历史8、C10历史11保持。计数提醒本身不等于上下文耗尽或需要自动开新执行对话；本次继续C12c，当前容量由其本人到达时据实判断。

完整本地P9、项目程序及真实运行NOT_RUN；真实宏展开/编译转换/ABI/包含搜索/链接/对象生产、后台模型/effort未认证。外部宣称的用途、时间或系统安全性质不由本18行证明。所有对象均为有效、小容量、无并发的明确GIVEN，所选算术中间值和实际访问须逐项证明在界内；更大输入域、无效对象及未到达分支不作推断。若发现真实模型错误，保留证据提交主线，不用历史宽泛结论掩盖，也不改写已冻结成果。
