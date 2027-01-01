---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
conversation_display_name: "MYOS2-A-C12 内核分析主线续建"
produced_by: "GPT-6 Astra Pro（系统身份；实际后台与effort未独立认证）"
actual_backend_model: "UNATTESTED"
actual_reasoning_effort: "UNATTESTED"
date: "2026-11-30"
date_timezone: "Asia/Shanghai"
phase: 2
base_snapshot: "time（分支名）"
source_pin_short12: "a039d9803ade"
direct_master_short12: "e8e60cd19540"
lead_before_publication_short12: "e725433a0aea"
execution_pin_short12: "71004e96c406"
read_channel: "GitHub connector；自写有限文本/字节/元数据核验"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
branch_canary_quotes: ["\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\", "\tthis_cpu = smp_processor_id();"]
self_check: {"verified_claims": 0, "quotes_reconfirmed": 0, "downgraded_to_inferred": 0}
self_check_scope: "本轮仅恢复治理，无新增正式源码窗；00旧前缀、原165的45与旧164的83、166未来作者实际P6分账。"
full_local_P9: "NOT_RUN"
actual_G04: "PENDING_POST_PUBLICATION"
owner_decisions_requested_now: []
followup_id: "CORE-KERNEL-BOOL-HEX-CONVERSION-166"
D00: []
mainline_design_count: {"before_reassignment": 7, "after_reassignment": 7, "first_batches": "160–166", "next_first_release167_reaches": 8, "thresholds": [8, 10]}
historical_counts: {"C11": 8, "C10": 11}
record_type: "new_executor_receiver_startup_prompt"
package_id: "MYOS2-A-C12b-TO-C12c-166-20261130"
package_status: "non_execution_source_transfer_artifact"
status: "PREPARED_NOT_RECEIVED"
receiver_display_name: "MYOS2-A-C12c 代码分析执行"
receiver_identity: "MYOS2-LEAD-002-CHAT-EXEC-30"
receiver_actual_state: "NOT_OBSERVED"
old_executor_availability: "OWNER_REPORTED_CONTEXT_EXHAUSTED"
---

# 新「MYOS2-A-C12c 代码分析执行」完整启动词

本文件与[233恢复包](00-C12b-to-C12c-recovery-package.md)同提交。**GPT-6.2 Sol＋Extra／高推理，接收与普通执行无需Pro。** Owner把本次真实改派入口转入新对话后，才是新方实际收到；本文件不证明聊天已创建、接收或规范加载完成。

@GitHub 请以「MYOS2-A-C12c 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-30接收MYOS2-A-C12b-TO-C12c-166-20261130，继续第166批CORE-KERNEL-BOOL-HEX-CONVERSION-166。Owner报告旧C12b上下文耗尽、166失败；公开远端仍停165交付71004e96c406与166首发e725433a0aea，没有166作者结果。你接原166，保留原165独审、R164两项闭合、旧C12b作者归属与全部旧件/评论，不要求旧方补签，不假设未公开工作已完成。连续完成真实接收、本人独立全文规范加载、fresh G00、三专题十六行六件、自检、唯一提交/作者评论及实际G04；通过后READY_FOR_MAINLINE_REVIEW、STOP_WRITING，回C12 Pro独审和同轮后继，不另等开工、不进入167。

1. 登记上述显示名和canonical身份，本人作当前胜任/容量定性判断；不声称操作聊天UI或保证未来余量。Owner指定模型、系统可见身份、后台/effort分别记，未知UNATTESTED，不自行换档或重复索取已有许可。
2. 从本次真实PR17改派取得实际ID和固定lead；完整读同提交233包、本文、[修订232](../232-kernel-bool-hex-conversion-contract.md)、[原165主审](../reviews/CORE-KERNEL-KSTRTOX-STRICT-CONVERSION-165-review.md)、[原166设计检查点](../checkpoints/2026-11-29-kstrtox165-reviewed-boolhex166.md)、[恢复检查点](../checkpoints/2026-11-30-c12b-to-c12c-recovery-boolhex166.md)及00第24条。业务授权为Owner、00/28及232，本包是非执行源材料。165 PASS_PENDING_LOCAL、R164-01/02文档闭合、原164 RETURN/83和合读限定、N165-ORDINARY-I11及更早已闭项保持，不重审或改署。
3. **本人完整读233§3的16项目规则，共1625 LF。** 00必须是本次同提交含第24条的473 LF/Blob d6073fd09091，不能只读追加或复用旧454 LF；其它15共1152 LF也由本人全文读。截断分段续读至尾，不继承C12b/C12/辅助席已读。198短入口、210/223的8/10与阶段2当前权限适用，不重演阶段0或建分支。
4. **本人完整读233§4的MA有效链。** 当前入口、48采用、47 v1.4-r10.266全文、45归档内同版1.1-r9.260的01–14/16十五全文、模型登记必须完成；建设检查点读当前与后续适用采用段并记真实范围，待议§322不是采用，不沿用旧席2032行已读。到达fresh核refs/实际适用采用，变化则读适用新全文。
5. **本人读当前Mne四局部来源。** 当前master b5ab9c95dc4d；README 03e50b9c9723全文44 LF，receive 4db4a5ceaaff全文86 LF，人工批准规范058bdbbe3ccb全文272 LF，命名2d930f07381e的§7完整L445–584。五profile为项目/MA required、Mne guidance no、receive task_local_only、naming required；Mne自身采用和本地guards不自动导入本业务，不产生外仓写权。
6. 在166 MANIFEST分列execution_handoff_receive、receiver_guidance_load和本人guidance_refresh，记录包ID/非执行源性质、真实入口/lead/授权、新身份/任务/阶段/原分支/六件写区、真实接收时刻及时区或UNKNOWN、实际已读版本/范围/缺项、当前能力/容量/下一步和限制。不得用文件日期或评论时刻代填接收时间；真正完成全部全文才refresh_completed=true，五profile完整，task_local_only/current_task_preserved据实，missing_or_unchecked仅无真实必读缺口才[]。不另发接收评论/第七件。
7. fresh G00按修订232及完整恢复检查点：lead=本次真实发布，exec71004e96c406、timea039d9803ade、直接mastere8e60cd19540；原PR16 Open/Ready、17原标题Open/Draft，各自原head/base、未合并，开放页至空；PR17全页预计328评论、103正逐字逐ID唯一、52负零，不能沿用旧首发327/101/50。165作者7257691681、原166首发7258434853、新改派入口直接双读/分页同文同两时间；165六件三渠道/独算身份、父ec46261bcc9e/一提交六新增；2319执行与1874主线非tree冻结；任意166作者/目录0占用。双time金丝雀/master反验、公约整句实核。
8. 从232固定19源与三专题16裸输入独立回源建模、真实取证与出图；232技术§1–6原字节保留，原READY只支持设计可执行，不代签你的成果。真实类型/提升/依赖与对象生命周期、每个实际读写、完整表达式、后缀旧值/副作用、停止及消费者应可重建，不能把预演表或自写断言当oracle。旧165语义与补正只按既有裁定消费，不重跑旧批。
9. 唯一写区`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bool-hex-conversion-166/`，恰六件：MANIFEST.md、kernel-bool-hex-conversion.md、facts-and-boundaries.yaml、kernel-bool-hex-conversion-paths.dot、deferred-findings.yaml、evidence.md。P1–P13全适用，新P6按自己真实字面计，正式窗1–5原物理行/TAB/EOF/定义归属独核；普通索引分账，旧165的45、旧164的83及主线恢复0不混账。完整本地P9 NOT_RUN，各可达项据实。
10. 写前再fresh查四refs、原两PR/开放页、全评论/树及任意作者/目录占用。未知并行保全不覆盖；只在原exec以71004e96c406为唯一父，expected_sha匹配、force=false，一提交六新增零其它改删，预计2730树项/2325非tree。六件固定提交/活动分支/API Blob回读独算字节/LF/Blob、父/compare及2319旧执行/1874主线冻结后，发表唯一`MYOS2-LEAD-002-CHAT-EXEC-30 / CORE-KERNEL-BOOL-HEX-CONVERSION-166 / FORMAL_DELIVERY`评论。发表快照G04待核、mainline_acceptance=PENDING，不预签。
11. 新评论真实ID双读/全页同文同两时间；103旧正+新作者104、52负零，预计329评论，旧328正文/两时间冻结；refs/PR/开放页、六件三渠道/一父六新增/旧对象再核，真正通过才G04=PASS、READY_FOR_MAINLINE_REVIEW、STOP_WRITING。63先核远端效果再有限10/20/40秒或实质工作间隔恢复，成功不重复，不改发表快照追签，不进入167。
12. 最终一个原生3–6行短块，标题“166｜下面一段转发给 MYOS2-A-C12”，一个真实作者评论完整URL，报告真实交付/P6/D00/G04/停写及必要未知，请C12 Pro独审和同轮后继。完整材料在仓库，Owner不拼长包。C12计7（160–166），本次恢复7→7；167首次发布才8提醒，10提醒继续，C11历史8/C10历史11保持。未来交接传当前完整规范、真实身份/断点/计数和全部口述约定。

仅有限静态分析与自写文本/字节/整数核验；不执行项目C/ASM/脚本、预处理、编译链接、Graphviz、QEMU/实机或真实I/O，不改源码/旧件/旧评论/主线/PR元数据，不新分支/PR、不合并/强推/删除、不跨仓业务写或新增付费API。完整本地P9及实际运行NOT_RUN，实际ABI/字符集/宏/编译转换/链接/对象生产、后台和effort未认证。真实受阻保全断点与最小缺口，未完成的接收/加载/写入/G04均不能签成已完成。
