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
record_type: independent_bounded_review_with_limited_corrections
followup_id: CORE-KERNEL-SCANF-NUMERIC-CONVERSION-164
status: RETURN
technical_status: CORE_RESULTS_CONFIRMED_EVENT_VALUE_CORRECTION_REQUIRED
returned_scope:
- R164-01
- R164-02
author_identity: MYOS2-A-C12b / MYOS2-LEAD-002-CHAT-EXEC-29
author_reported_P6:
- 83
- 83
- 0
formal_literal_count: 83
P2_accepted_original_windows: 83
literal_P6_equation: PASS
execution_handoff_public_state: RECEIVED_AND_GUIDANCE_RECORD_OBSERVED_WITH_CAPACITY_RECORD_SUPPLEMENT_REQUIRED
---

# 第164批独立验收：主要结果保留，两项限定补正

**原交付裁定RETURN，D00=[R164-01,R164-02]。** [作者7255982355](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7255982355)、固定提交ec46261bcc9e及六件真实存在；十五行的读取、控制、实际状态变化、调用返回、typed写及终点核合，83正式窗全部通过。但51个后缀表达式值字段错误，以及229要求的新席本人能力/容量定性记录缺失，仍需补正。原六件、作者D00=[]历史申报及83/83/0原账冻结保留，不能把当前RETURN倒写回旧件。

同轮发布[231／165](../231-kernel-kstrtox-strict-conversion-contract.md)，仍交同一C12b／EXEC-29。补正放165六件内，与三专题十五行新技术连续完成，不单开返工批次、不重做164全部业务模型、不改源码或旧评论。既有R161-01/02、R159/R123/R152/R155/R158闭合及163阅读限定保持。

## 1. 独立技术复核及可保留的结果

先验证发布164之前、仅从固定源与裸GIVEN建立的独立封存：5870302字节，SHA256四段依次`0d25fa5b51b42fbe`、`c1c4c3f4bae342d1`、`9e23fbe74f298e0c`、`9bf573946fe42cc6`，与230检查点同一原件，未改动。本轮再从固定源逐事件重放作者数据；这是对已封存独立模型的核对，不冒称本轮所有辅助适配器未见作者数据。

主体核验18750项无差异，另有下节51个明确字段错误，分账记录，不能称“164所有字段零错误”。逐项核462次buf/fmt读取、50次ctype表读取、132次ctype函数/宏请求，536个完整条件结果及921个操作数/短路状态；30次size_t后减门；66次helper参数/返回/退出局部，81次函数自身返回；26typed槽、X/N各13次标量写、内部base/result/next分别6/11/13次，另5次skip_atoi间接推进fmt。1455事件的路径、源行、帧、局部变化和数据消费均核，端点如下。

| case | fmt / str | num / 槽 | X / N | W / Wfinal | next | helper base / prefix |
|---|---|---|---|---|---|---|
| A164_01 | 4 / 4 | 1 / 2 | 42 / 4 | -1 / -1 | 4 | 16 / 2 |
| A164_02 | 4 / 3 | 1 / 2 | 8 / 3 | -1 / -1 | 3 | 8 / 0 |
| A164_03 | 4 / 1 | 1 / 2 | 0 / 1 | -1 / -1 | 1 | 8 / 0 |
| A164_04 | 4 / 2 | 1 / 2 | 42 / 2 | -1 / -1 | 2 | 16 / 0 |
| B164_01 | 5 / 1 | 1 / 2 | 0 / 1 | 1 / -1 | 1 | 16 / 2 |
| B164_02 | 5 / 2 | 1 / 2 | 0 / 2 | 2 / -1 | 2 | 16 / 2 |
| B164_03 | 5 / 3 | 1 / 2 | 2 / 3 | 3 / -1 | 3 | 16 / 2 |
| B164_04 | 3 / 0 | 0 / 0 | 99 / -777 | 1 / 1 | UNINIT | None / None |
| B164_05 | 5 / 4 | 1 / 2 | -4 / 4 | 2 / -1 | 4 | 10 / 0 |
| B164_06 | 2 / 0 | 0 / 0 | 99 / -777 | -1 / -1 | UNINIT | None / None |
| C164_01 | 6 / 2 | 1 / 2 | -7 / 2 | -1 / -1 | 2 | 10 / 0 |
| C164_02 | 5 / 2 | 1 / 2 | 42 / 2 | -1 / -1 | 2 | 10 / 0 |
| C164_03 | 5 / 3 | 1 / 2 | -42 / 3 | -1 / -1 | 3 | 10 / 0 |
| C164_04 | 6 / 2 | 1 / 2 | 42 / 2 | -1 / -1 | 2 | 10 / 0 |
| C164_05 | 5 / 2 | 1 / 2 | 42 / 2 | -1 / -1 | 2 | 10 / 0 |

13行返回1、2行返回0，均在vsscanf L3591。B01/B02基数修正先执行，prefix宽门失败后不调用limit，rv仍UNINIT；B04负号宽1在后继数字读前拒绝；B06加号不走严格kstrtoull逻辑。B03/B05旧零后减仍回绕UINT64_MAX且无下一输入读。19次溢出前置门实际求值为假，div_u64未调用。scanner base、helper按值base、内部结果/next与外部X/N分别保持；负号unsigned64模值到signed64只在明列GIVEN下解释。

DOT实核1480节点、1769边：LOCAL_CONTROL1374、DIRECT_CALL67、RETURN_DATA94、CONDITIONAL_BINDING102、SOURCE_HELPER_REQUEST132。67直接调用边含66实际helper实例和1条sscanf→vsscanf的包装定义关系；不把包装算进15例执行。条件绑定未升级为真实宏/ABI；同一完整表达式没有凭空添加未规定的操作数顺序。facts.aggregate.edges=1534是各case内部边之和；graph.edges总1769另含235定义/绑定/请求关系，口径分开。

## 2. R164-01：独立后缀语句的expression_result误填新值

[原facts](https://github.com/08822407d/MyOS2/blob/ec46261bcc9e/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-numeric-conversion-164/facts-and-boundaries.yaml) 的Blob短12为d8c0268cd253。[kstrtox.c::_parse_integer_limit](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c)的L81 rv++、L82 s++，及[vsprintf.c::vsscanf](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c)的L3584 num++均是后缀式。其C表达式值为更新前值，局部副作用更新后值；这些独立表达式语句的值被丢弃。作者changes.before/after已正确，却把expression_result写成after，共19+19+13=51处。

没有schema例外将expression_result声明为“只表示新状态”；同件C164_01_E18和C164_04_E19的fmt++明确使用旧值。因此这是可确定的字段错误，不能仅以阅读歧义处理。下表facts行号只是辅助定位；正式选择器为固定原Blob＋case_id＋event_id＋字段expression_result，原值必须逐项命中后才应用新增合读映射。

| case_id / event_id | 原facts物理行 | 源位置 | 原错误值 → 正确旧值 | 保留的局部before → after |
|---|---:|---|---|---|
| A164_01 / A164_01_E65 | 1667 | K:81 | 1 → 0 | 0 → 1 |
| A164_01 / A164_01_E66 | 1668 | K:82 | 3 → 2 | 2 → 3 |
| A164_01 / A164_01_E76 | 1678 | K:81 | 2 → 1 | 1 → 2 |
| A164_01 / A164_01_E77 | 1679 | K:82 | 4 → 3 | 3 → 4 |
| A164_01 / A164_01_E97 | 1699 | V:3584 | 1 → 0 | 0 → 1 |
| A164_02 / A164_02_E64 | 1932 | K:81 | 1 → 0 | 0 → 1 |
| A164_02 / A164_02_E65 | 1933 | K:82 | 1 → 0 | 0 → 1 |
| A164_02 / A164_02_E74 | 1942 | K:81 | 2 → 1 | 1 → 2 |
| A164_02 / A164_02_E75 | 1943 | K:82 | 2 → 1 | 1 → 2 |
| A164_02 / A164_02_E84 | 1952 | K:81 | 3 → 2 | 2 → 3 |
| A164_02 / A164_02_E85 | 1953 | K:82 | 3 → 2 | 2 → 3 |
| A164_02 / A164_02_E105 | 1973 | V:3584 | 1 → 0 | 0 → 1 |
| A164_03 / A164_03_E64 | 2205 | K:81 | 1 → 0 | 0 → 1 |
| A164_03 / A164_03_E65 | 2206 | K:82 | 1 → 0 | 0 → 1 |
| A164_03 / A164_03_E86 | 2227 | V:3584 | 1 → 0 | 0 → 1 |
| A164_04 / A164_04_E55 | 2443 | K:81 | 1 → 0 | 0 → 1 |
| A164_04 / A164_04_E56 | 2444 | K:82 | 1 → 0 | 0 → 1 |
| A164_04 / A164_04_E66 | 2454 | K:81 | 2 → 1 | 1 → 2 |
| A164_04 / A164_04_E67 | 2455 | K:82 | 2 → 1 | 1 → 2 |
| A164_04 / A164_04_E86 | 2474 | V:3584 | 1 → 0 | 0 → 1 |
| B164_01 / B164_01_E71 | 2711 | V:3584 | 1 → 0 | 0 → 1 |
| B164_02 / B164_02_E71 | 2948 | V:3584 | 1 → 0 | 0 → 1 |
| B164_03 / B164_03_E73 | 3199 | K:81 | 1 → 0 | 0 → 1 |
| B164_03 / B164_03_E74 | 3200 | K:82 | 3 → 2 | 2 → 3 |
| B164_03 / B164_03_E89 | 3215 | V:3584 | 1 → 0 | 0 → 1 |
| B164_05 / B164_05_E73 | 3606 | K:81 | 1 → 0 | 0 → 1 |
| B164_05 / B164_05_E74 | 3607 | K:82 | 4 → 3 | 3 → 4 |
| B164_05 / B164_05_E89 | 3622 | V:3584 | 1 → 0 | 0 → 1 |
| C164_01 / C164_01_E66 | 3981 | K:81 | 1 → 0 | 0 → 1 |
| C164_01 / C164_01_E67 | 3982 | K:82 | 2 → 1 | 1 → 2 |
| C164_01 / C164_01_E87 | 4002 | V:3584 | 1 → 0 | 0 → 1 |
| C164_02 / C164_02_E56 | 4220 | K:81 | 1 → 0 | 0 → 1 |
| C164_02 / C164_02_E57 | 4221 | K:82 | 1 → 0 | 0 → 1 |
| C164_02 / C164_02_E66 | 4230 | K:81 | 2 → 1 | 1 → 2 |
| C164_02 / C164_02_E67 | 4231 | K:82 | 2 → 1 | 1 → 2 |
| C164_02 / C164_02_E86 | 4250 | V:3584 | 1 → 0 | 0 → 1 |
| C164_03 / C164_03_E63 | 4483 | K:81 | 1 → 0 | 0 → 1 |
| C164_03 / C164_03_E64 | 4484 | K:82 | 2 → 1 | 1 → 2 |
| C164_03 / C164_03_E73 | 4493 | K:81 | 2 → 1 | 1 → 2 |
| C164_03 / C164_03_E74 | 4494 | K:82 | 3 → 2 | 2 → 3 |
| C164_03 / C164_03_E94 | 4514 | V:3584 | 1 → 0 | 0 → 1 |
| C164_04 / C164_04_E60 | 4737 | K:81 | 1 → 0 | 0 → 1 |
| C164_04 / C164_04_E61 | 4738 | K:82 | 1 → 0 | 0 → 1 |
| C164_04 / C164_04_E70 | 4747 | K:81 | 2 → 1 | 1 → 2 |
| C164_04 / C164_04_E71 | 4748 | K:82 | 2 → 1 | 1 → 2 |
| C164_04 / C164_04_E90 | 4767 | V:3584 | 1 → 0 | 0 → 1 |
| C164_05 / C164_05_E56 | 4985 | K:81 | 1 → 0 | 0 → 1 |
| C164_05 / C164_05_E57 | 4986 | K:82 | 1 → 0 | 0 → 1 |
| C164_05 / C164_05_E66 | 4995 | K:81 | 2 → 1 | 1 → 2 |
| C164_05 / C164_05_E67 | 4996 | K:82 | 2 → 1 | 1 → 2 |
| C164_05 / C164_05_E85 | 5014 | V:3584 | 1 → 0 | 0 → 1 |

全部51误值均无consumes引用，也无以它们为生产者的RETURN_DATA出边；未流入条件、目标写、helper返回或终点。其它postfix（含旧零后减）没有同类差异。原状态变化和图结构保留，不能把正确before/after改成“消除自增”，也不能把独立语句的丢弃值伪造为函数返回。

**R164-01 OPEN_DOCUMENTATION_CORRECTION。** 最小补正为165 facts内新增可解析的51条映射，每条带原Blob、case/event/field、原错误值、正确旧值、正确副作用及value_discarded=true；165正文/evidence说明源码依据，deferred登记待主线判闭。对原facts的内存副本应用映射，核恰51处标量变化、其它字段/端点/图与原数据相同；复核选择器无重漏，不能只给“全部减1”而没有逐项对应。不要求重交整个164模型，不改原六件。原83正式窗本身无错，历史P6仍83/83/0；补正涉及新正式短窗时按165新P6真实字面另计。

## 3. R164-02：新席本人能力/容量定性记录缺失

[229§5](https://github.com/08822407d/MyOS2/blob/d1a14e788824/agent-workspace/lead/MYOS2-LEAD-002/229-executor-continuation/00-C12a-to-C12b-handoff-package.md)要求capability/capacity/current_task/next_action，[230§9](https://github.com/08822407d/MyOS2/blob/d1a14e788824/agent-workspace/lead/MYOS2-LEAD-002/230-kernel-scanf-numeric-conversion-contract.md)再次要求接收、刷新与当前胜任/容量分列。[原MANIFEST](https://github.com/08822407d/MyOS2/blob/ec46261bcc9e/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-numeric-conversion-164/MANIFEST.md)L32–33已明确RECEIVED、received_at=UNKNOWN、独立加载、五profile及无缺项；L38只说“不猜后台档位及剩余token”。六件和正式作者全文均无本人当时胜任/容量的等效定性判断，完成15行本身不能倒签曾有此记录。

这是必要记录缺口，不是发现作者实际上不胜任、容量不足或规范未读。固定229链接、RECEIVED、package_kind=non_execution_source和完整规范章节，已实质给出包身份/性质/加载来源；不因package_id、package_present或guidance_refresh键名缺失另设问题。

**R164-02 OPEN_DOCUMENTATION_CORRECTION。** 由同一C12b在165新增迟补说明：原164当时判断在交付中NOT_RECORDED_IN_ORIGINAL_DELIVERY，当时是否判断及具体内容UNKNOWN；保持原received_at=UNKNOWN，不从文件/评论时间倒填。165开工时本人据当前实际情况记录适档/胜任、容量的定性判断、保留的当前任务和下一动作；它是新的当前检查，不追签164历史、不保证剩余token/未来余量。引用已存在的229身份与规范读账即可，不重复本人已实读且同版未变的全文，不增加第七件或接收评论。该新增记录由下轮主线独立验收后判闭，作者不自行关闭。

## 4. 证据、现行规范与冻结实核

文档有限检查1102项零失败：P6确为83/83/0，61函数窗＋17单宏窗＋5P4配置窗，共248原物理行且全部LF；1–5行、原字节/TAB、定义归属、路径/短Blob/固定URL及facts锚全部相符，230强制类别齐全。13普通源索引身份及EOF NONE定位正确，_ctype全局表、声明、EXPORT、guard未凑正式P6。

16项目规范与当前lead逐项身份、1606 LF一致；00仍d549b653c5a9/454 LF。MA master b234c6c91a2e、建设06b783861368与有效采用v1.4-r10.266、同版1.1-r9.260十五全文均未变；归档97301压缩字节/296960 tar字节及各原文身份和作者读账一致。Mne master747afc4a3f8b四任务局部源及五profile正确。本轮核的是公开读取账和来源身份，不能认证作者私有读取过程、后台或effort。C12同一有效会话按79复用本人已读且版本不变的规范。

| 六件 | 字节 | LF | Blob短12 |
|---|---:|---:|---|
| MANIFEST.md | 11200 | 77 | 19be426a3d95 |
| deferred-findings.yaml | 3396 | 80 | 31aeee6a7c8f |
| evidence.md | 31271 | 935 | 8b4d5dd27f54 |
| facts-and-boundaries.yaml | 600153 | 5038 | d8c0268cd253 |
| kernel-scanf-numeric-conversion-paths.dot | 178557 | 3298 | 266b96a6375d |
| kernel-scanf-numeric-conversion.md | 3898 | 37 | 4ba0e9681596 |

总828475字节/9465 LF/0 CRLF；固定提交/活动exec/API Blob三渠道相同，独算Git Blob全部相符。唯一父c6df323d38dc，一提交六新增无其它改删；执行2716树项/2313非tree，旧2307全部冻结；主线2102/1865全部冻结。四refs lead d1a14e788824、exec ec46261bcc9e、time a039d9803ade、直接master e8e60cd19540；原PR16 Open/Ready、17原标题Open/Draft，各自原head/base master、未合并，开放2/0，原正文未变。

评论全分页100/100/100/24/0，共324唯一；旧323正文/created_at/updated_at全部冻结，原指纹e6e25be44927f270，现324指纹6ad03886770d0f14（按[id,body,created_at,updated_at]序列JSON，UTF16 FNV1a64）。95正逐字/真ID各一次、40负零；任意身份164作者仅7255982355；165结果及任意作者未占用。164作者、本轮入场7255455899和163作者7255106143均直接双读与全分页同正文/两时间。双time金丝雀、直接master反验、公约整句实核。根节点186项身份/冻结/汇总检查通过，技术及证据检查另账。

作者转报实际G04=PASS与当前独立远端核查相容；发表快照PENDING_POST_PUBLICATION保持。G04的远端一致性通过不代替事件字段或接收记录验收。本主线发表后的实际G04另行终检，不能预签。

## 5. 既有闭合、后继与权限

163 PASS_PENDING_LOCAL及其位图SOURCE_HELPER_REQUEST外层prior布尔阅读限定保持；R161-01/02 CLOSED_DOCUMENTATION_ONLY、161原RETURN/原P6和组合PASS_PENDING_LOCAL、162及R159-01 CLOSED_DOCUMENTATION_ONLY_WITH_C12_RECONSTRUCTION_NOTE保持。R123/R152/R155/R158不重开。92/93/94各qualified旧ID及DR-002R RETURN/incomplete_delivery、technical_truth NOT_ASSESSED均保持。

165新技术只覆盖完整有效对象的严格kstrtox小值路径；164补正不闭合整数全域、长宽、真实宏/ABI/编译转换/链接/调用者对象等未知。主线同轮三新增与PR短导航/唯一正式评论在既有权限内；不改00、旧执行对象、旧评论或源码。完整本地P9、项目C/ASM/脚本、预处理、编译链接、Graphviz、QEMU/实机及真实I/O仍NOT_RUN，后台/effort UNATTESTED。
