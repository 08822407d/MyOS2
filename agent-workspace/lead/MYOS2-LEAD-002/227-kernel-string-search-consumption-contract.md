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
lead_before_publication_short12: "927023af4093"
execution_pin_short12: "d58674459758"
read_channel: "GitHub connector；自写有限文本/字节/整数核验"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
branch_canary_quotes: ["\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\", "\tthis_cpu = smp_processor_id();"]
self_check: {"verified_claims": 0, "quotes_reconfirmed": 0, "downgraded_to_inferred": 0}
self_check_scope: "本轮三份新增主线文件不新增正式源码窗；作者原32、下一包新P6及旧161组合阅读分账。"
full_local_P9: "NOT_RUN"
actual_G04: "PENDING_POST_PUBLICATION"
owner_decisions_requested_now: []
record_type: "bounded_execution_contract"
document_number: 227
followup_id: "CORE-KERNEL-STRING-SEARCH-CONSUMPTION-162"
status: "READY_AFTER_FORMAL_RELEASE"
executor_display_name: "MYOS2-A-C12a 代码分析执行"
executor_identity: "MYOS2-LEAD-002-CHAT-EXEC-28"
model_per_owner: "GPT-6.2 Sol＋Extra／高推理；原席继续执行无需Pro"
D00: ["R161-01", "R161-02"]
scenarios: 3
case_rows: 12
allowed_result_directory: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-string-search-consumption-162/"
allowed_files: ["MANIFEST.md", "kernel-string-search-consumption.md", "facts-and-boundaries.yaml", "kernel-string-search-consumption-paths.dot", "deferred-findings.yaml", "evidence.md"]
mainline_design_count_before: 2
mainline_design_count_after_successful_release: 3
---

# 227号合同 · 第162批 · 内核字符串查找和返回消费

**复用原「MYOS2-A-C12a 代码分析执行」／EXEC-28，GPT-6.2 Sol＋Extra／高推理。** 收到本次真实发令后，读[161主审](reviews/CORE-USER-LIBC-COMPARE-READ-ORDER-161-review.md)、本合同和[检查点](checkpoints/2026-11-29-compare161-reviewed-search162.md)，本人规范刷新/fresh G00，先完成D00两项限定文档补正，再连续完成三场景十二行六件、唯一提交/作者回执及实际G04。通过后READY_FOR_MAINLINE_REVIEW、STOP_WRITING，回C12 Pro独审并同轮后继；不另等开工，不进入163，不创建新执行席。

161技术十三行可保留消费，整包RETURN尚未判闭；不得写成161已通过。R159-01及R123/R152/R155/R158既有闭合保持，原161及更早文件/评论全部冻结。

## 1. D00优先：只补R161-01与R161-02

在本162六件中给出独立的D00_correction，状态SUBMITTED_PENDING_MAINLINE；只说明如何与固定d58674459758的161原件组合阅读。原六件不改，不另加第七件或单独接收评论，不代签主线闭合。

### R161-01：两个窗口的确定性替换

目标仅旧161 evidence.md的CR161-E001和CR161-E006。每项记录原文件/Blob/节ID、原quote精确内容与行尾、原source范围/定位整行、替代quote/source范围/行尾/URL，旧值唯一且实际命中才应用：

| ID | 原源范围 | 组合正式窗 | 替代行尾 | 替代URL片段 |
|---|---|---|---|---|
| CR161-E001 | strcmp.c L22–24 | 仅L23的原TAB开头define行 | LF | #L23 |
| CR161-E006 | strncmp.c L23–25 | 仅L24的原TAB开头define行 | LF | #L24 |

保留原正式标签/ID及其余30窗，不把条件开闭指令留在正式宏定义窗内；原普通索引已有guard范围，保持。代码窗各删两条定义外行，定位整行同步成单行源范围（23–23、24–24）、一个LF及对应URL；不存在其它evidence修改。组合仍32正式/32重核/0降级，106物理引文行=104 LF+2 NONE；原32/32/0历史不改，不填32/30/2。补正账用ID/路径/quote字段表达，旧32与本162新正式标签计数分账，避免复述完整旧正式标签造成新P6重复计入。

### R161-02：迟补接收记录

由原接收本人提供可追加到旧MANIFEST的简短记录，明确record_type为late_documentation_supplement、当前补记日期、原接收事件来源。received_at只填可核的原时刻，无法证实写UNKNOWN；不能把产物date或作者评论发表时间猜成接收时刻。

receiver_guidance_load.profile明列五值：project_guidance=required，meta_agent_guidance=required，mnemosyne_guidance=no，mnemosyne_receive_format=task_local_only，mnemosyne_naming=required。刷新后task_local_only/current_task_preserved据实确认，missing_or_unchecked据实列项；真实无必读缺项可[]。引用原MANIFEST L38、L48–69、L93承接已有包ID、授权/权限、本人完整加载表、能力及下一步，不重复整套规范；未知后台/effort不伪装已认证。

这不是重新接收225、重新读已实载同版全文或要求旧C11c补签。162自己的新合同/审查/检查点仍须实际读，规范有变化则读变更全文；不得用补记代替真实缺读。

### 组合阅读的封存与保留

facts中列明四个精确替换单元（两代码窗、两定位整行）及MANIFEST追加文本/分隔规则；从原UTF-8字节读取、各原片段唯一匹配后替换，MANIFEST按原字节加明确给出的追加字符串，不规范化其它行尾。实际重建六件的组合阅读视图，记录每件字节/LF/CRLF、确定性文本指纹及算法；另列原件身份。正文、facts、DOT、deferred四个旧文件必须字节不变；旧MANIFEST保持完全原字节前缀；旧evidence只上述四处替换。旧技术13行/29调用/83读/482事件及图均冻结不重算，不改变既有闭合。

主线下一轮将独立重建并判闭；本轮作者不能自行CLOSED。若本人补记有真实缺项，照实列明并补可完成部分，不能以“已读”空泛保证覆盖缺口。

## 2. 新技术范围与去重依据

三专题为首匹配strchr、末匹配strrchr、有界字节memchr及两个真实直接消费者。这里研究完整有效对象上的源表达式求值、同址重复读取、游标/last、无符号后减及返回指针消费；不重做161的左右比较对象首停、160长度/复制门。

[57正文A1](https://github.com/08822407d/MyOS2/blob/d58674459758/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md)已知strrchr无qstr.len限制、具体宏绑定未知；其DM57-U01真实输入/长度/NUL范围保留，不把该旧事实重编号或在本包关闭。[59正文C](https://github.com/08822407d/MyOS2/blob/d58674459758/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-directory-enumeration-59/directory-enumeration.md)及[主审R59-S01第6条](https://github.com/08822407d/MyOS2/blob/927023af4093/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-DIRECTORY-ENUMERATION-59-review.md)已知verify_dirent_name不拒绝内嵌NUL且受有效输入限制。本包C05/C06仅新增所选memchr内部预算/后增/返回数据到helper条件的明确轨迹；不重做getdents写入、目录槽、别名、真实输入生成或漏洞复现。

deferred以qualified旧ID保持DM57-U01、DE59-F07及其限制；可追加本包有限证据，不改旧状态、不把已有结论算新发现。实际generic选择、真实链接、ABI/字符集/运行留UNKNOWN。本包12行均是给定有效对象上的正常模型路径，不据模型结果认证项目运行。

## 3. 固定源与强制锚

| 固定源文件 | Blob短12 | 字节 / LF / 物理行 | 必读范围 |
|---|---|---|---|
| [mykernel/lib/string/string.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c) | cbb2752bc8b2 | 23528 / 958 / 958 | 1–29；378–395；432–448；871–892 |
| [mykernel/include/linux/lib/string_helpers.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h) | a10a8655652a | 3681 / 141 / 141 | 1–17；完整string_is_terminated |
| [mykernel/fs/vfs/readdir.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c) | 89c17eb48a64 | 4436 / 168 / 169 | 54–105；完整verify_dirent_name，filldir64仅调用定位 |
| [mykernel/include/linux/lib/string.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string.h) | b99203323327 | 10180 / 308 / 308 | 1–10、58–70、memchr声明区；声明/条件只作普通定位 |
| [mykernel/include/uapi/linux/string.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/string.h) | b7051acd53ce | 302 / 11 / 11 | 全文；条件包含只作普通定位 |
| [mykernel/include/uapi/linux/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/limits.h) | bddfd09e4be2 | 911 / 20 / 21 | 全文，PATH_MAX单行定义 |
| [mykernel/include/uapi/asm-generic/errno-base.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h) | 8705e60aee51 | 1665 / 42 / 42 | 全文，EIO单行定义 |
| [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad | 2658 / 84 / 85 | 全文；P4配置和金丝雀 |
| [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 | 6472 / 213 / 214 | panic及金丝雀，直接master反验 |


三generic函数分别有__HAVE_ARCH_STRCHR/STRRCHR/MEMCHR外层guard。选择这些正文是显式条件GIVEN，不能从未注释源码或头文件声明签实际编译链接选择。include、extern、guard和注释均普通定位；正式锚只在真实函数/宏/结构定义内部，P4内核活动配置按协议特例。不要再次把ifndef/endif包进单行宏锚。

强制正式锚：strchr的比较/第二次NUL读/前增/两出口，strrchr的last初始化/同址两次读/更新/包含NUL的后增/返回last，memchr的p初始化/n后减条件/uchar转换与p后增/返回p-1及NULL；两个consumer的完整条件和自身返回；PATH_MAX和EIO实际单行宏；P4配置。声明和类型假设不充作已认证ABI证据。所有短窗1–5连续原物理行，EOF无LF与围栏分隔LF区分。

## 4. 共同GIVEN与事件含义

char为8位有符号，unsigned char为8位，int32，size_t为64位无符号，指针64；仅作为本包类型模型，未认证真实ABI。显式ASCII执行字符集：源码'/'=47(0x2f)，NUL=0。NULL按空指针、true/false按布尔值解释；三个generic正文及两个helper对memchr的绑定被选中。所有所列数组是完整、独立、存活、只读、无并发改写对象；全部明确的物理字节之外无隐藏容量，不讨论无效输入。参数值均可表示，正len转size_t无窄化。

S全部hex为61 2e 62 2e 00、容量5；A/B初始s=S+0，c分别是十进制46/0/120。M全部hex为61 00 2f 00、容量4；C除C01外初始s/name=M+0。内嵌NUL不缩小memchr物理数组。C01起点M+4合法one-past、n0，不推广任意无效指针。

逐源表达式计读，重复同址求值必须分别记；总次数不是独特字节数、CPU载入次数或优化后行为。完整表达式结束时的后增/赋值及条件副作用必须记账，不强定表达式内部机器顺序。所有终态均指返回表达式处/函数退出前，返回后自动局部生命周期结束；callee游标变更不回写caller参数副本。

## 5. A：strchr，三行

源L389先比较*s与(char)c；不等才到L390再次读*s检查NUL；只有该检查不返回才执行++s。匹配返回当前位置，失败返回NULL。

| case_id | 输入 | 预演应核的结果与状态 |
|---|---|---|
| A162_01 | S+0，c46 | 源读3次，L392返回S+1，s=1；不读后面的第二个点 |
| A162_02 | S+0，c0 | 源读9次，L392返回S+4，s=4；终止字节可作为查找目标 |
| A162_03 | S+0，c120 | 源读10次，L391返回NULL，s=4；NUL位置两次读取，不执行其后++s |

## 6. B：strrchr，三行

源L440初始化last=NULL；每轮L442比较读取后可能更新last，L444再次读取并后增s。NUL使条件为假也完成该次后增，局部s形成S+5 one-past；返回的是last。

| case_id | 输入 | 预演应核的结果与状态 |
|---|---|---|
| B162_01 | S+0，c46 | 10读，last依次1、3；L445返回S+3，局部s=5 |
| B162_02 | S+0，c0 | 10读，last更新4；L445返回S+4，局部s=5 |
| B162_03 | S+0，c120 | 10读，last始终NULL；L445返回NULL，局部s=5 |

不能把局部最终s当返回地址，也不能把last最后匹配说成提前停止。各行都包含对终止NUL的比较读和do-while条件读。

## 7. C：memchr与两消费者，六行

源L884先用n旧值决定是否进body，同时执行无符号后减；旧值0的失败条件也把n变成2^64−1。L885读取*p并完成p后增，命中时L886返回p−1。因此预算耗尽和返回指针都不能只读最终游标猜测。

| case_id | 精确入口 | memchr源读 / callee退出前状态 | 本行自身返回 |
|---|---|---|---|
| C162_01 | memchr(M+4,47,0) | 0读，p4、n=2^64−1；只条件失败，无p−1计算 | L889 NULL |
| C162_02 | memchr(M+0,303,4) | uchar(303)=47；3读，p3/n1，callee返回M+2 | L886 M+2 |
| C162_03 | memchr(M+0,120,4) | 4读，p4；末次失败条件后n=2^64−1 | L889 NULL |
| C162_04 | string_is_terminated(M+0,len2) | 调memchr(c0,n2)，2读、p2/n0、callee返回M+1 | helper L16 true |
| C162_05 | verify_dirent_name(M+0,len3) | 长度门通过；调memchr(c47,n3)，3读、p3/n0、返回M+2 | helper L88 −EIO=−5 |
| C162_06 | verify_dirent_name(M+0,len2) | 长度门通过；2读、p2，末失败条件后n=2^64−1、返回NULL | helper L89 0 |

PATH_MAX=4096、EIO=5由所读宏支持并纳入本模型。C04无外部真实调用者保证；C05/C06只从verify helper入口到其出口，不能把此前filldir64的reclen计算或后续写入补进轨迹。C05能越过M[1]的NUL找到M[2]斜线；C06预算2未请求M[2]，不能写成“读过后忽略”。n回绕是给定无符号局部副作用，不自动构成后续大范围读取，更不是已复现漏洞。

本12行预演合计66次源级读取（A22、B30、C14）、12正常模型出口、0目标写；作者必须独立回源建模，不将结果表抄作检查器oracle。

## 8. 六件、图与新证据

唯一写区`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-string-search-consumption-162/`，只新增：MANIFEST.md, kernel-string-search-consumption.md, facts-and-boundaries.yaml, kernel-string-search-consumption-paths.dot, deferred-findings.yaml, evidence.md。D00与新技术在相同六件分节，旧32组合、新本批P6、主线0分账。facts含裸GIVEN/每次源表达式读/判断短路/指针形成/旧n及后减新n/last更新/返回与作用域、caller参数及callee快照。模型图按case隔离，LOCAL_CONTROL只表已说明的相邻事件；真实DIRECT_CALL只有string_is_terminated→memchr、verify_dirent_name→memchr，返回指针数据单独进入caller条件及其自身返回；GIVEN/所选定义绑定与实际调用边分开。strchr/strrchr/memchr不可互相画成直接调用，不补main、设备、FAT或filldir64输出链。

自写有限字节/整数/文本核验允许，不执行仓内C/ASM/项目脚本、宿主同名函数作答案、预处理/编译链接或Graphviz。按18将普通发现及未知入deferred，已知旧项保留qualified_id，不逐项向Owner索取修复决定。

## 9. 原席规范刷新与fresh G00

同一有效C12a可按79复用本人已全文读且同版未变的16项目规则1589 LF、MA有效v1.4-r10.266与共用1.1-r9.260十五全文、Mne任务局部来源；须fresh核当前refs/生效采用，变更则读全文。当前MA master b234c6c91a2e、建设06b783861368，Mne master e581eb9df6c4；读取路径见[225§3–4](https://github.com/08822407d/MyOS2/blob/927023af4093/agent-workspace/lead/MYOS2-LEAD-002/225-executor-continuation/00-C11c-to-C12a-handoff-package.md)。00仍437 LF含22，其他15未变；R161-02补必要记录，不否定已读，也不授权继承别席。新161主审、本227与检查点本人实际读；当前胜任/容量据实判断。

1. 四直接refs：lead为本次正式发令最终提交；exec=d58674459758，time=a039d9803ade，直接master=e8e60cd19540。原PR16 Open/Ready、17原标题Open/Draft、原head/base master且未合并，开放页至空；不能用PR.base_sha替master。
2. PR17无since全分页至空。本轮主线写前318评论/84正；一评论2新后预计319评论/86正，31负为0；逐枚核检查点完整字面及真实ID。161作者7249712207、旧发令7242865720、本次新入口各直接双读并与分页同文同时间。任意162作者和162结果目录入场0，不只查正确EXEC。
3. 161六件固定/活动/API Blob全文同、643572字节/19468 LF/0 CRLF；唯一父80382a714198、一提交六新增，旧2289对象保留。当前执行2695树项/2295非tree作为本次全冻结基线；本次主线预期2093树项/1857非tree全部只读。只核身份与退回消费条件，不重算已保留的161技术模型。
4. 新162写前再核refs/两PR/完整评论/任意作者及目录占用；未知并行写不覆盖。双time金丝雀、直接master反验、公约整句实际核；MANIFEST含read_channel、自检三整数、D00两项提交状态、真实规范刷新/容量及未知边界。

## 10. 发表、G04和短回传

协议v2全部P1–P13适用；P9可达1–8/11/13逐项实核，9无代码/10无补丁/12非降级分别NA。新正式字面P6等式与定义归属均检查，不能以字节命中代替P2；D00旧组合另核32，完整本地P9仍NOT_RUN。

原exec唯一父d58674459758，expected_sha匹配、force=false，一提交六新增零其它改删；先回读固定/活动/API Blob六件、独算字节/行尾/Blob、唯一父/compare、2295旧执行及主线全部冻结，再发唯一作者评论。唯一作者标记：

MYOS2-LEAD-002-CHAT-EXEC-28 / CORE-KERNEL-STRING-SEARCH-CONSUMPTION-162 / FORMAL_DELIVERY

作者回执写真实新批、D00两项SUBMITTED_PENDING_MAINLINE/组合阅读实重建、新P6、权限与限界；发表时actual_G04=PENDING_POST_PUBLICATION、mainline_acceptance=PENDING。随后真实新ID双读/全分页同文同时间，86旧正+新作者=87各一次且ID正确、31负0，预计320评论并读至空，旧319正文/两时间冻结；四refs、原两PR/开放页、六件三渠道、单父六新增及旧对象全核。实际通过才G04=PASS、READY_FOR_MAINLINE_REVIEW、STOP_WRITING，回C12 Pro，不进入163。D00未经主线裁定仍不能CLOSED。

63首次失败先核实际效果，再按首次加三次10/20/40秒或实质工作间隔有限恢复；只读参数/解析修正与写重试分账，成功写不重复。按198最终一个原生3–6行短块，标题“162｜下面一段转发给MYOS2-A-C12”，一个真实作者URL，请Pro独审及同轮后继；完整证据放GitHub。

## 11. READY、计数和限制

主线读真实三定义/两consumer及57/59历史，独立逐行推导；候选有限模型及另一只接收裸GIVEN/固定源的独立模型均已封存，后者未先读候选结果。正式发布前逐行核合本合同，包括ASCII、命中后的p、零预算失败条件后n回绕、返回前/后的局部生命周期；READY不代签作者工作。

C12首次成功发布162计2→3（160、161、162），补正及本轮恢复核验不另加数，C11历史8、C10历史11保持，本代8/10未到。阶段2、不改源码/旧件/旧评论、不新分支/PR、不合并/强推/删除、不跨仓写/新增付费API；预处理、项目C/ASM/脚本、编译链接、Graphviz、QEMU/实机和真实I/O均NOT_RUN。真实宏选择/链接/ABI/运行、后台模型与effort未认证。
