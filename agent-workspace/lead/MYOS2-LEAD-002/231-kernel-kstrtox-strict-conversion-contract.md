---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
conversation_display_name: MYOS2-A-C12 内核分析主线续建
produced_by: GPT-6 Astra Pro（系统身份；实际后台与effort未独立认证）
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-11-29'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
direct_master_short12: e8e60cd19540
lead_before_publication_short12: d1a14e788824
execution_pin_short12: ec46261bcc9e
read_channel: GitHub connector；自写有限文本/字节/整数核验
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
- "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
- "\tthis_cpu = smp_processor_id();"
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
self_check_scope: 本轮三份新增主线文件无新增正式源码窗；164原83、下轮新P6及164补正组合账分别保存。
full_local_P9: NOT_RUN
actual_G04: PENDING_POST_PUBLICATION
owner_decisions_requested_now: []
record_type: bounded_execution_contract_with_D00_overlay
document_number: 231
followup_id: CORE-KERNEL-KSTRTOX-STRICT-CONVERSION-165
status: READY_AFTER_FORMAL_RELEASE
executor_display_name: MYOS2-A-C12b 代码分析执行
executor_identity: MYOS2-LEAD-002-CHAT-EXEC-29
model_per_owner: GPT-6.2 Sol＋Extra／高推理
D00:
- R164-01
- R164-02
scenarios: 3
case_rows: 15
allowed_result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-kstrtox-strict-conversion-165/
allowed_files:
- MANIFEST.md
- kernel-kstrtox-strict-conversion.md
- facts-and-boundaries.yaml
- kernel-kstrtox-strict-conversion-paths.dot
- deferred-findings.yaml
- evidence.md
mainline_design_count_before: 5
mainline_design_count_after_successful_release: 6
---

# 231号合同 · 第165批 · 严格整数转换、返回传播与结果提交

**继续由同一「MYOS2-A-C12b 代码分析执行」／EXEC-29，GPT-6.2 Sol＋Extra／高推理执行。** 先实际读取[164主审](reviews/CORE-KERNEL-SCANF-NUMERIC-CONVERSION-164-review.md)、本合同和[检查点](checkpoints/2026-11-29-scanf164-reviewed-kstrtox165.md)，刷新规范与fresh G00，完成D00两项限定补正后连续完成三专题十五行新技术、六件、唯一提交及作者回执/实际G04。通过后READY_FOR_MAINLINE_REVIEW、STOP_WRITING，回C12 Pro独立验收并同轮后继；不另等开工、不进入166。

## 1. D00=[R164-01,R164-02]：新增合读，不改旧件

164原交付RETURN，十五行主要技术效果和83/83/0正式证据保留。R164-01为51个独立postfix事件expression_result误填新值，R164-02为新席能力/容量判断未记录。具体原事实、稳定选择器、正确旧值及最小补正要求以同提交主审§2/§3为准。原164作者D00=[]只是历史申报，不等于当前主线无补正。

1. 在165 facts中新设独立`corrections_164`区，逐条列原facts Blob短12 d8c0268cd253、case_id、event_id、field=expression_result、原错误值、正确旧值、原本正确的before/after及value_discarded=true，恰51条（K81 19、K82 19、V3584 13）。真实重新读源确认；不能仅用作者旧after机械减1当独立证明。
2. 在内存副本或独立组合阅读对象应用51条，恰这些标量不同；原164读取、状态、槽、实际写、返回、所有端点和图结构保持。定位必须唯一、原值匹配、无漏项/多项/重复，列合读检查结果；不要覆盖原facts，也不重交164全部事件。165正文/evidence解释源码依据和丢弃值未被消费，deferred列待主线判闭。
3. R164-02在165 MANIFEST分历史迟补与当前检查：原164capability/capacity=NOT_RECORDED_IN_ORIGINAL_DELIVERY，历史是否有判断及内容UNKNOWN；原received_at=UNKNOWN保留。本人在165开始时据实定性记录当前模型适档/胜任、容量、current_task和next_action，标记当前时间或UNKNOWN；不追认过去、不承诺剩余token/未来余量。229实际包身份可准确引用，现有完整规范读账不需复制为新加载。
4. 原83正式窗全部通过；原P6保留83/83/0，新P6按165六件真实正式标签另计。旧组合技术结论只在补正覆盖范围内消费；本席只能报告补正已提交/待主线判闭，不自行CLOSED，不以主线设计值当执行成果。

只有某项真实受阻时暂停依赖它的结论，其它安全独立子项按18/79推进；未知并行写入按占用门停止相关写，不擅自改范围。

## 2. 新技术范围与定点排重

164走vsscanf→simple_strntoll/simple_strntoull→fixup/limit，明确没有实际调用_parse_integer、_kstrtoull或kstrtoull。165从四个活动C定义直接入场，增加严格全串接收、错误返回逐层传播和窄目标提交门；共用底层fixup/limit只为证明这些新调用者的实际消费，不重做164的scanner、格式宽度、typed va_arg或%n。

三个专题：A严格unsigned入口的加号/前缀与尾字符五行；B signed入口正负分支及错误传播五行；C u8/s8窄目标成功/范围拒绝/解析失败五行。仅小值、独立完整有效NUL对象，不进入64位累加溢出、极端宽度或真实I/O。

[164正文](https://github.com/08822407d/MyOS2/blob/ec46261bcc9e/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-numeric-conversion-164/kernel-scanf-numeric-conversion.md)及[164 deferred](https://github.com/08822407d/MyOS2/blob/ec46261bcc9e/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-numeric-conversion-164/deferred-findings.yaml)保留SN163-NUMERIC的大域未知；165仅补本15行严格路径。92/93/94的正文、deferred和主审各三件固定身份已对当前树定点核合，分别保留PF92-F03/U01/U02与R92-S01、SP93-U06/U08与R93-S03、PK94-F01/U06与R94-S01；它们分别涉及格式输出、对象/ABI、日志前缀，不是本次严格结果提交证明。[DR-002矩阵lib.digit](https://github.com/08822407d/MyOS2/blob/ec46261bcc9e/agent-workspace/results/MYOS2-DR-002/completeness-matrix.md)及[completeness.yaml的lib.digit段](https://github.com/08822407d/MyOS2/blob/ec46261bcc9e/agent-workspace/results/MYOS2-DR-002/completeness.yaml)只作结构线索；[DR-002R闸门](https://github.com/08822407d/MyOS2/blob/d1a14e788824/agent-workspace/results/MYOS2-DR-002R/GATE-REPORT-by-LEAD-002.md)仍RETURN/incomplete_delivery、technical_truth NOT_ASSESSED，不沿用旧“完整”评价。此为当前树及列明对象的定点排重，不声称穷尽私聊或全部历史。

## 3. 固定源与正式锚范围

固定time@a039d9803ade。先读完整活动定义及真实包含链，再取各定义内部1–5原物理行短窗；注释声明、全局表、外层guard/typedef定位不得冒充函数体。公开kstrtox.h的u8/s8声明在本快照是注释，C定义却为活动文本；本模型直接进入所读定义，不据此认证公共接口可调用、链接或真实运行。

| 文件 | Blob短12 | 字节 / LF / 物理行 | 必读范围与用途 |
|---|---|---:|---|
| [mykernel/lib/digit/kstrtox.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c) | 9c2dce912b90 | 11275/424/424 | 1-111 includes/fixup/limit/_parse_integer/_kstrtoull complete；128-172 kstrtoull/kstrtoll complete；299-328 kstrtou8/kstrtos8 complete；175-297/331-424 ordinary route exclusions only |
| [mykernel/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/kstrtox.h) | f8810320d4b6 | 415/12/12 | entire12lines;KSTRTOX_OVERFLOWsinglemacroL5 |
| [mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h) | 52d748164a42 | 1990/77/77 | entire77lines;_tolower68-70;__ismask23/isxdigit35 single macros |
| [mykernel/lib/ctype.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c) | cc61818186e2 | 1392/35/35 | entire35lines;globaltableordinaryonly |
| [mykernel/include/linux/kernel/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h) | 6cf9b01e4068 | 1237/40/41 | entire41physical/40LF;INT_MAXsinglemacroL30 |
| [mykernel/include/linux/compiler/compiler.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h) | 776d8cf51de2 | 7840/248/248 | 1-80 candidatebranchconditions;unlikelyL77 selectedGIVEN |
| [mykernel/include/linux/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/kstrtox.h) | ab2e76a8f634 | 7252/155/155 | entire file; active public ull/ll declarations; u8/s8 declaration comments ordinary only |
| [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | 101d49bbd30f | 906/41/42 | entire;u8/s8 aliasesL14-15 ordinary |
| [mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) | ef531baa8317 | 6524/240/241 | include1-9;actualapplicablealiascontext ordinary |
| [mykernel/include/linux/lib/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/errno.h) | e58cab61b391 | 1556/35/35 | entire;includeL5 |
| [mykernel/include/uapi/asm-generic/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno.h) | 300dd57bc24b | 5944/123/123 | entire;includeL5 |
| [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | 14802a5ae5f4 | 874/38/39 | entire;signed/unsignedchar aliasesL20-21 ordinary |
| [mykernel/include/uapi/linux/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/errno.h) | 73481623d27e | 36/1/1 | entire1line |
| [mykernel/include/uapi/linux/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/types.h) | a4b78ee2a072 | 1984/66/67 | entire;includeL5 |
| [mykernel/include/uapi/asm-generic/errno-base.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h) | 8705e60aee51 | 1665/42/42 | entire42LF/42physical/EOF_LF;EINVALL28/ERANGEL40singlemacros |
| [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad | 2658/84/85 | 全文；P4与time金丝雀；EOF NONE普通 |
| [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 | 6472/213/214 | 金丝雀及所在函数；直接master反验；EOF NONE普通 |

kstrtox.c强制完整定义：fixup25–39、limit50–86、_parse_integer88–91、_kstrtoull93–111、kstrtoull128–133、kstrtoll151–172、kstrtou8299–312、kstrtos8315–328；其它数值包装/用户拷贝路线只普通辨别，不进入本15行。include链实际候选路径与已选GIVEN分列，不能把存在某typedef当作真实预处理已认证。

强制正式锚：fixup条件/基数副作用/前缀返回；limit后减旧值、字符分类/val门、溢出前置门、res/rv/s、*p与return；_parse_integer实际INT_MAX调用和返回；_kstrtoull两次helper返回/内部_res、overflow/rv==0、尾换行/最终NUL、*res/return；kstrtoull加号/返回；kstrtoll两路线、错误返回、正负范围门和实际写；u8/s8下层错误、窄化比较及成功写/自身返回；实际_tolower函数、__ismask/isxdigit及所用单宏、INT_MAX/KSTRTOX_OVERFLOW/EINVAL/ERANGE/所选unlikely单宏及P4。各宏分开，不跨定义或用被注释声明凑锚。

## 4. 共同GIVEN

每行直接调用表列活动定义，输入s偏移0；精确ASCII字节后追加且只追加一个NUL，容量等于表列含NUL字节数，没有隐藏空间。s是存活有效只读对象；X为表列匹配类型、有效对齐可写对象，初99，和s及其它对象不别名、无并发，每行重置。新自动局部/新调用帧未初始化时记UNINITIALIZED，未赋值不得消费；每次函数调用的同名s/base/rv/tmp/_res分别命名。内部通过指针写_res或tmp不是外部X写；函数退出后局部只保留分析快照，不声称对象仍存活可读。

char/signed char/s8为signed8，unsigned char/u8为unsigned8；int/unsigned int为32位，long long/unsigned long long为64位，size_t为unsigned64、指针64位。ASCII、INT_MAX=2147483647、KSTRTOX_OVERFLOW为bit31，所选EINVAL=22、ERANGE=34。unsigned n位转换按模2^n；**明确额外选择有符号转换模型**：先取u=x mod2^n，再在u小于2^(n−1)时取u，否则取u−2^n，n为64或8。unsigned64一元负号先按64位取模；随后signed cast/赋值再依该GIVEN解释。s8/u8窄化结果按源比较的整数提升/通常算术转换消费，不能把“类型宽度”单独当实现相关转换证明；实际编译转换UNKNOWN。

选择compiler.h L77非profiling unlikely：单次参数求值、真假保留、无额外建模副作用；真实配置/预处理、编译器内建、ABI和链接UNKNOWN。所有case只走表列正常有效对象路径，全部实际读取必须在容量内；不拿字段宽度、宿主strto或外部库规则替源判断。SOURCE表达式值、分析辅助计数、新状态、函数返回和输出写分账；每次postfix记录旧结果与新副作用，即使该表达式值被丢弃也不误填新值。

## 5. 三专题十五行裸输入

| case_id | 入口 | s可读文本 | 精确hex（含NUL）/容量 | base | X类型/字节 |
|---|---|---|---|---:|---|
| A165_01 | kstrtoull | `"+0x2a\n"` | 2b 30 78 32 61 0a 00 / 7 | 0 | unsigned long long / 8 |
| A165_02 | kstrtoull | `"42\n\n"` | 34 32 0a 0a 00 / 5 | 10 | unsigned long long / 8 |
| A165_03 | kstrtoull | `"42 "` | 34 32 20 00 / 4 | 10 | unsigned long long / 8 |
| A165_04 | kstrtoull | `"0x"` | 30 78 00 / 3 | 16 | unsigned long long / 8 |
| A165_05 | kstrtoull | `"09"` | 30 39 00 / 3 | 0 | unsigned long long / 8 |
| B165_01 | kstrtoll | `"-7\n"` | 2d 37 0a 00 / 4 | 10 | long long / 8 |
| B165_02 | kstrtoll | `"+7"` | 2b 37 00 / 3 | 10 | long long / 8 |
| B165_03 | kstrtoll | `"-+7"` | 2d 2b 37 00 / 4 | 10 | long long / 8 |
| B165_04 | kstrtoll | `" 7"` | 20 37 00 / 3 | 10 | long long / 8 |
| B165_05 | kstrtoll | `"-0"` | 2d 30 00 / 3 | 10 | long long / 8 |
| C165_01 | kstrtou8 | `"255"` | 32 35 35 00 / 4 | 10 | u8 / 1 |
| C165_02 | kstrtou8 | `"256"` | 32 35 36 00 / 4 | 10 | u8 / 1 |
| C165_03 | kstrtos8 | `"-128"` | 2d 31 32 38 00 / 5 | 10 | s8 / 1 |
| C165_04 | kstrtos8 | `"-129"` | 2d 31 32 39 00 / 5 | 10 | s8 / 1 |
| C165_05 | kstrtos8 | `"-7!"` | 2d 37 21 00 / 4 | 10 | s8 / 1 |

A的换行是单字节0A，空格是20，hex为精确依据。A01同时观察unsigned入口移过加号、base0前缀修正与单尾换行；A02两换行只允许实际源码一次推进后仍剩字符；A03空格不等价尾换行；A04显式base16前缀之后无数字，完整NUL对象保证读取有效；A05base0的八进制停止与严格尾部要求合读。不能拿164 scanner在首个不合法基数字节停止后的结果当这里的成功返回。

B逐式比较negative直接调用_kstrtoull与nonnegative经kstrtoull的差异；B03负号后的加号不自动获得unsigned入口处理，B04没有skip_spaces，B05负零走到的范围门/写值逐式记录。不得因为输入最终含NUL就省掉中间实际读/错误返回。

C的255/256和−128/−129是小值窄类型边界；范围拒绝来自窄化比较，与64位累加溢出及解析失败区分。C05下层尾字符错误优先返回，未初始化的上层tmp不得拿去cast/比较。成功下层临时写并不保证最终X写，必须列每层return和实际消费者。

## 6. 设计端点与作者独立建模要求

下表是发布前设计预演，不是作者成果。作者必须从固定源和裸GIVEN独立建立完整事件并核合，不拿本表或自己生成的断言作oracle。strict_s是_kstrtoull自身退出时相对原输入的局部偏移；limit_s是_parse_integer_limit自己的停止偏移；两者不写回入口s。strict_rv是底层消费数字数，和各函数int返回码分账。

| case | 返回码 / X | strict_s / limit_s | strict base / rv | X存储次数 |
|---|---|---|---|---:|
| A165_01 | 0 / 42 | 6 / 5 | 16 / 2 | 1 |
| A165_02 | -22 / 99 | 3 / 2 | 10 / 2 | 0 |
| A165_03 | -22 / 99 | 2 / 2 | 10 / 2 | 0 |
| A165_04 | -22 / 99 | 2 / 2 | 16 / 0 | 0 |
| A165_05 | -22 / 99 | 1 / 1 | 8 / 1 | 0 |
| B165_01 | 0 / -7 | 3 / 2 | 10 / 1 | 1 |
| B165_02 | 0 / 7 | 2 / 2 | 10 / 1 | 1 |
| B165_03 | -22 / 99 | 1 / 1 | 10 / 0 | 0 |
| B165_04 | -22 / 99 | 0 / 0 | 10 / 0 | 0 |
| B165_05 | 0 / 0 | 2 / 2 | 10 / 1 | 1 |
| C165_01 | 0 / 255 | 3 / 3 | 10 / 3 | 1 |
| C165_02 | -34 / 99 | 3 / 3 | 10 / 3 | 0 |
| C165_03 | 0 / -128 | 4 / 4 | 10 / 3 | 1 |
| C165_04 | -34 / 99 | 4 / 4 | 10 / 3 | 0 |
| C165_05 | -22 / 99 | 2 / 2 | 10 / 1 | 0 |

设计结果为6行return0、7行−EINVAL、2行−ERANGE，外部X仅6次标量写。88次源buf字节读、1次ctype表读；23个接受数字、38次limit循环体、23次溢出前置门实际假；本包未到div_u64。内部间接写26=base2＋_res15＋下层unsigned tmp7＋signed tmp2，和外部6写分账。89次postfix=38次max_chars--＋23次rv++＋23次limit s++＋3次严格尾换行s++＋2次unsigned加号s++。候选事件粒度不是作者事件数配额。

实际函数实例86含15次入口、_tolower4；嵌套71。分别kstrtoull9、kstrtoll8、kstrtou8 2、kstrtos8 3、_kstrtoull15、fixup15、_parse_integer15、limit15、_tolower4。函数实例/定义关系、宏请求、C返回、内部出参写各自计账；不把ignored或void元数据填成函数结果。

作者须逐例列真实源path/line、每次buf/ctype读取（含同址重复）、条件操作数与短路/完整结果、局部赋值前后、每个postfix旧值及新值、各调用参数/自身返回/消费和内部/外部写。循环体临时c/lc/val每次重新建立作用域，不能把上一轮有值当下一轮仍已初始化。读取尾字符不等于消费该字符；_kstrtoull的s+=rv和可选换行后增、limit局部s分别追踪。

## 7. 六件、图与自检

唯一写区`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-kstrtox-strict-conversion-165/`，恰六件：MANIFEST.md、kernel-kstrtox-strict-conversion.md、facts-and-boundaries.yaml、kernel-kstrtox-strict-conversion-paths.dot、deferred-findings.yaml、evidence.md。D00放同六件中，不新增errata第七件。

MANIFEST须有现行规范刷新账、当前本人能力/容量判断、fresh G00、D00两项已提交待主线判断、新P6真实整数及所有限制；保留229实际接收的固定身份，历史未知不追签。facts可解析YAML/JSON，把D00组合与165十五行分区，封存完整GIVEN/事件/读写/退出。正文说明三专题区别和错误不写X的实际路径；deferred保留所有qualified历史边界和本次待闭事项。evidence正式窗与普通索引分开，D00新引用如有正式标签也计入本批真实P6，不设数量配额。

DOT按case隔离；真实有序完整表达式用LOCAL_CONTROL，同一表达式未规定顺序不得虚排。直接调用图仅按已读活动源；helper RETURN_DATA、自身返回、通过指针写入父帧局部与最终外部X写明区别。特别是_parse_integer转发limit返回，_kstrtoull输出写只有尾部检查通过才发生；kstrtoll正负分支和u8/s8窄门均有真实返回消费。宏/typed候选用CONDITIONAL_BINDING，公开注释声明不画成已经链接/执行的边。D00对旧164图仅保留关联说明，不伪造旧图发生变化。

P1–P13全适用。P9可达1–8/11/13实核，9无代码/10无补丁/12非降级可NA；完整本地P9仍NOT_RUN。新正式短窗1–5原物理行、单定义内部、字节/TAB/EOF及来源分别核；普通typedef/全局/guard不凑正式窗。允许自写有限文本/字节/整数核验，不执行项目C/ASM/脚本、宿主转换函数、预处理、编译链接、Graphviz或真实运行。

## 8. 现行规范、fresh G00与冻结

这是已经实际接收229的同一C12b席，依79只可复用本人已经全文读取且同版未变的规范；不能借主线/他席已读代替。16项目1606 LF、00 d549b653c5a9/454 LF，详细清单仍在[229](229-executor-continuation/00-C12a-to-C12b-handoff-package.md)。MA master b234c6c91a2e、建设06b783861368、有效v1.4-r10.266及同版1.1-r9.260十五全文；Mne master747afc4a3f8b的四任务局部源。本人fresh核当前refs/生效采用；真正变更读适用新全文。project_guidance=required、meta_agent_guidance=required、mnemosyne_guidance=no、mnemosyne_receive_format=task_local_only、mnemosyne_naming=required保持。接收、刷新、当前胜任/容量分账；后台/effort未知不导致重复索取已有许可。

1. 本次真实入口取得最终lead；exec=ec46261bcc9e、time=a039d9803ade、直接master=e8e60cd19540。原PR16 Open/Ready、17原标题Open/Draft，原head/base master、未合并，开放页至空。不从PR.base_sha代直接master。
2. 164六件固定/活动/API Blob逐字及独算Blob，共828475B/9465LF；单父c6df323d38dc、一提交六新增。保留164主审消费限定，旧2307执行对象身份不重做技术；当前exec2716项/2313非tree全部冻结。本轮主线三新增后目标2105项/1868非tree，全部作为入场冻结基线。
3. 本主线写前324评论/95正/40负；同一评论新增164主审和165发令两标记后，作者入场应325评论/97正/45负零。完整逐字/真ID清单见检查点，不能以数量代替。164作者7255982355、164发令7255455899、本轮真实正式入口直接双读并与全分页同正文/created_at/updated_at。
4. 165任意身份作者与结果目录入场应为0，不能只查EXEC-29或有限负表。写前再fresh四refs、两PR/开放页、全评论至空、全树及任意作者占用；未知并行变化不覆盖。双time金丝雀、直接master反验、公约整句实际核。

## 9. 唯一提交、作者回执与实际G04

只在原exec分支以ec46261bcc9e为唯一父、expected_sha匹配且force=false，唯一提交恰六新增无其它改删；预期2723树项/2319非tree。先回读固定提交/活动exec/API Blob六件逐字、独算Blob/字节/LF/EOF、单父/compare及旧2313执行和全部1868主线冻结，再发表唯一作者评论：

MYOS2-LEAD-002-CHAT-EXEC-29 / CORE-KERNEL-KSTRTOX-STRICT-CONVERSION-165 / FORMAL_DELIVERY

发表快照actual_G04=PENDING_POST_PUBLICATION、mainline_acceptance=PENDING；其后真实新ID直接双读及完整分页，97旧正＋新作者=98，45负零，预期326评论，旧325正文/两时间冻结。再核四refs、原两PR/开放页、六件三渠道、父/compare、全部旧对象。实际通过才READY_FOR_MAINLINE_REVIEW、STOP_WRITING；不改已发表快照追签，不进入166。

63按先核实际效果、再有限10/20/40秒或实质工作间隔恢复；成功写不重复。按198最后一个原生3–6行短块，标题“165｜下面一段转发给 MYOS2-A-C12”，只一个真实作者入口，报告补正待裁定、新P6、实际G04及停止状态，请C12 Pro独审并同轮后继。完整材料在仓库，不让Owner手工拼接多个规范包。

## 10. READY、计数与边界

主线先从固定源手推十五行封存，再核独立候选模型；另READY席只接裸GIVEN/固定源，先封存后才读本合同及候选比对。READY必须实际通过后才能正式发令；具体封存身份和结果见同提交检查点。作者仍须本人独立执行本合同，设计READY不代签成果或真实运行。

C12成功首次发布165计5→6（160–165）；交接/补正/重试不加数，C11历史8、C10历史11；本代8/10未到。阶段2、同一C12b普通执行无需Pro，正式实质独审回C12 Pro。仅本六件/唯一作者评论写权；不改源码/旧件/旧评论/lead/PR元数据，不新建分支/PR、不合并/强推/删除、不跨仓业务写或新增付费API。完整本地P9、项目程序/预处理/编译链接/Graphviz/QEMU/实机/真实I/O均NOT_RUN；真实ABI、字符集、宏/编译转换/链接、对象生产及后台/effort UNKNOWN或UNATTESTED。
