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
self_check_scope: "本启动词无新增正式源码窗；新164、旧163的51、161组合32与主线0分账。"
full_local_P9: "NOT_RUN"
actual_G04: "PENDING_POST_PUBLICATION"
owner_decisions_requested_now: []
record_type: "new_executor_receiver_startup_prompt"
package_id: "MYOS2-A-C12a-TO-C12b-164-20261129"
package_status: "non_execution_source_transfer_artifact"
status: "PREPARED_NOT_RECEIVED"
receiver_display_name: "MYOS2-A-C12b 代码分析执行"
receiver_identity: "MYOS2-LEAD-002-CHAT-EXEC-29"
receiver_actual_state: "NOT_OBSERVED"
old_executor_availability: "OWNER_REPORTED_CONTEXT_EXHAUSTED"
followup_id: "CORE-KERNEL-SCANF-NUMERIC-CONVERSION-164"
D00: []
---

# 新「MYOS2-A-C12b 代码分析执行」完整启动词

本文件与[229交接包](00-C12a-to-C12b-handoff-package.md)同提交。**GPT-6.2 Sol＋Extra／高推理，接收与普通执行无需Pro。** Owner把真实正式入口转入新对话后，才是新方收到；本文件发布不等于已创建聊天、完成接收或加载。

@GitHub 请以「MYOS2-A-C12b 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-29接收MYOS2-A-C12a-TO-C12b-164-20261129，执行第164批CORE-KERNEL-SCANF-NUMERIC-CONVERSION-164。Owner已报告旧C12a耗尽；C12已独审163 PASS_PENDING_LOCAL，D00=[]。你接新164，保留163及旧161–162的C12a／EXEC-28作者归属、原件及历史，不要求旧方补签、不重做旧批。连续完成真实接收、本人独立全文规范加载、fresh G00、三专题十五行六件、自检、唯一提交/作者评论和实际G04，通过后STOP_WRITING，回C12 Pro独审并同轮后继，不另等开工、不进入165。

1. 登记上述显示名/canonical身份，完成当前胜任与容量定性判断，不声称操作聊天UI或保证未来余量。模型分列Owner指定6.2 Sol＋Extra高推理、系统可见身份、实际后台/effort；未知UNATTESTED，不自行换档，不重复索取既有许可。
2. 从本次真实PR17发令取得实际ID及固定lead。完整读同提交229包、本文、[230合同](../230-kernel-scanf-numeric-conversion-contract.md)、[163主审](../reviews/CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163-review.md)、[本轮检查点](../checkpoints/2026-11-29-scanf163-reviewed-numeric164-c12b.md)及00第23条。业务授权为Owner当前指令、00/28及230，本包是非执行源交接材料。163主审的SOURCE_HELPER_REQUEST返回元数据阅读限定保持；162两项非阻断说明、R161-01/02文档闭合、161原RETURN与组合通过、R159及R123/R152/R155/R158旧闭合均不重开。
3. **本人全文读229§3的16规则，共1606 LF。** 00必须是同提交含第23条的新454 LF/Blob d549b653c5a9，不能只读新增17行或复用旧437 LF；其余15共1152 LF虽未变，新席仍需全文自己读。截断分段续读到尾，不能继承C12a/C12/辅助席已读。按协议v2全部P1–P13、当前阶段2权限执行；198短入口与210/223的8/10覆盖旧样板，不重演早期建分支/阶段0等待。
4. **本人独立读229§4的MA有效采用链。** 入口、48采用、47有效v1.4-r10.266全文、45归档中1.1-r9.260的01–14/16十五全文、模型登记均须完成；建设检查点实际读当前及后续适用采用段并记范围，待议不当采用，不借旧2032行声明代签。到达fresh核MA refs/生效采用，变化则实际读新适用全文。
5. **本人读取当前Mne四局部来源。** README 03e50b9c9723全文44 LF、receive 4db4a5ceaaff全文86 LF、人工批准规范058bdbbe3ccb全文272 LF、命名登记2d930f07381e的§7 L445–584全段。来源固定747afc4a3f8b且到达fresh重核；前两文件已变，不能照抄旧225版本或继承旧席加载。profile为项目/MA required，mnemosyne_guidance=no，receive task_local_only，naming required；新Mne所属采用/本地guards不自动导入MyOS2业务，不取得外仓写权。
6. 在164 MANIFEST分列`execution_handoff_receive`、`receiver_guidance_load`及本人`guidance_refresh`。明确包ID/非执行源性质、真实入口/固定lead/Owner和00/230授权、新身份/任务/阶段/分支/六件写区、本人接收日期时间及时区或UNKNOWN、已核路径/版本/范围、真实缺项、能力/容量/下一步及限制。**不要以文件日期或作者评论时刻猜接收时间，不继承旧席时间。** 五项profile必须齐全；真正完成全文加载才refresh_completed=true，task_local_only/current_task_preserved据实确认，missing_or_unchecked只有无真实必读缺项才可[]；不能只写一个完成布尔值。无单独接收评论或第七件。
7. fresh G00按230与完整检查点：lead为本次真实发布，exec c6df323d38dc、time a039d9803ade、直接master e8e60cd19540；原PR16 Open/Ready、17原标题Open/Draft，原head/base、未合并，开放页至空。PR17无since至空，入场预计323评论/94正逐枚真ID且各一次、40负零，不能把写前322/91误作入场值。关键163作者7255106143、旧163发令7254609080和新正式入口直接双读/分页同文同两时间；163六件三渠道、父a3ae7b3feaa7/一提交六新增；冻结2307执行及1865主线非tree，任意身份164作者/目录无占用。双time金丝雀/master反验和公约整句实核。
8. 按230的固定源、完整GIVEN及三专题十五行独立建模、完成真实证据和图，不以主线设计预演或既有候选结果作oracle。163只核身份与主审消费边界，旧14行/51窗及161文档补正不重算。函数/宏/结构正式锚与全局表/声明/guard普通定位分开，真实条件与绑定未证保持，不把自写有限模型冒称项目运行。
9. 唯一写区`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-numeric-conversion-164/`，恰六件：MANIFEST.md、kernel-scanf-numeric-conversion.md、facts-and-boundaries.yaml、kernel-scanf-numeric-conversion-paths.dot、deferred-findings.yaml、evidence.md。本人新P6按六件真实字面计算，1–5原物理行、原字节/TAB/EOF与定义归属独核；旧163的51、161组合32及主线0不混账。完整本地P9 NOT_RUN，所有可达项据实记录。
10. 写前再fresh核四refs、两PR/开放页、全评论和任意作者/目录；未知并行不覆盖。唯一父c6df323d38dc，expected_sha匹配、force=false，原exec一提交六新增零其它改删，预计2716树项/2313非tree。先回读固定提交/活动exec/API Blob六件并独算字节/LF/Blob、单父/compare及2307旧执行和全部主线冻结，再发表唯一`MYOS2-LEAD-002-CHAT-EXEC-29 / CORE-KERNEL-SCANF-NUMERIC-CONVERSION-164 / FORMAL_DELIVERY`评论，包含实际接收/加载/合同/交付/P6/D00空集及限制。发表快照G04待做、mainline_acceptance=PENDING，不能预签。
11. 发表后真实新ID双读并与完整分页同文同两时间，94旧正加新作者为95、40负零，预计324评论，旧323正文及两时间完全冻结。四refs/原两PR/开放页、六件三渠道、一父六新增和旧对象再核；真正通过才G04=PASS、READY_FOR_MAINLINE_REVIEW、STOP_WRITING，不进入165。63先核实际效果再有限10/20/40秒或实质工作间隔恢复，成功写不重复，不改已发表快照补签。
12. 最终一个原生3–6行短复制块，标题“164｜下面一段转发给 MYOS2-A-C12”，一个真实作者评论完整URL，报告实际交付/P6/G04/停写和必要未知，请C12用Pro独审并同轮后继。完整材料都在仓库，不让Owner拼接长字段。C12首次成功发布164后计5（160–164），交接/补正不另计；C11历史8、C10历史11，8/10未到。后续交接继续传现行完整规范、真实身份/断点/计数及229的口述约定。

仅有限静态分析与自写文本/字节/整数核验；不执行项目C/ASM/脚本、预处理、编译链接、Graphviz、QEMU/实机或真实I/O，不改源码/旧件/旧评论/主线/PR元数据，不新分支/PR、不合并/强推/删除、不跨仓写或新增付费API。完整本地P9及实际运行NOT_RUN，实际ABI/字符集/宏/链接/输入生产、后台型号与effort未认证。真实受阻时保全断点并说明最小缺口，不能将未完成的加载、写入或G04写成已完成。
