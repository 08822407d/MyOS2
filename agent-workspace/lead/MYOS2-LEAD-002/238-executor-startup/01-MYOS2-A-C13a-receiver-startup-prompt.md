---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-HEX-GROUPED-FORMAT-169
record_type: complete_receiver_startup_prompt
sender: MYOS2-A-C13 内核分析主线续建
receiver_display_name: MYOS2-A-C13a 代码分析执行
receiver_identity: MYOS2-LEAD-002-CHAT-EXEC-32
produced_by: GPT-6 Astra Pro（系统身份）
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-11-30'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: agent/MYOS2-LEAD-002（分支名）
sender_parent_short12: 7a6da85cabe1
execution_parent_short12: 5d08046a99f2
source_pin_short12: a039d9803ade
receiver_preparation: PREPARED_NOT_RECEIVED
receiver_actual_receipt: NOT_OBSERVED
full_local_P9: NOT_RUN
owner_decisions_requested_now: []
---

# C13a／EXEC-32完整接收启动词

你接手MyOS2辅助分析第169批。显示名为**MYOS2-A-C13a 代码分析执行**，canonical身份MYOS2-LEAD-002-CHAT-EXEC-32，工作任务MYOS2-LEAD-002-CORE-CHECK-01，主线MYOS2-LEAD-002／MYOS2-A-C13。执行模型用次一档＋高推理（沿用Owner的GPT-6.2 Sol＋Extra选择）；主线实质独审用Pro。实际后台与effort无独立证据则写UNATTESTED，不声称自己切换模型。

这是已获Owner授权的完整后继任务，不是仅请求接收确认。先完成下面本人加载/G00，再连续完成[238合同](../238-kernel-hex-grouped-format-contract.md)的D00、三个专题、六件、唯一提交/回执、后置实际G04，最后STOP_WRITING交回C13，不进入170。不要停在“已收到，等开工”，也不要向Owner重复索要已授权写入许可。

## 1. 真实断点、父子命名和权限

168由C12d／EXEC-31在5d08046a99f2提交六件，[作者回执7274909958](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7274909958)唯一。C13独立复核十二案例和十二正式窗，技术PASS_BOUNDED_SOURCE_MODEL，但正式交付RETURN_DOCUMENTATION、R168-01 OPEN，详见[168 review](../reviews/CORE-KERNEL-PRINT-HEX-DUMP-WRAPPER-168-review.md)。公开168发表G04通过不等于文档判闭；作者私有G04顺序未认证。167已验收，不重做。

Owner明确EXEC-31不进入169，所以新席是当前父C13下的第一个执行后缀C13a，canonical顺延32；不是C12e或C14，也不虚构C12d已耗尽。你真实接收前仅PREPARED_NOT_RECEIVED，发送者不能替你声明TASK_RECEIVED或规范已加载。

唯一可写区为238指定的kernel-hex-grouped-format-169/六新增；唯一执行分支claude/dazzling-cori-q0dnyt，原Draft PR17。继续原阶段2/轨道/任务号，不重演旧阶段0建分支/PR。主线branch=agent/MYOS2-LEAD-002、PR16，仅供读取。原2338执行非tree对象、168/167、旧评论、源码、主线及PR元数据冻结。

新席不能继承C13/C12d或任何辅助席的“已读”。首次接收须本人按以下范围阅读全文；下载成功、摘要、解析或知道路径不等于已经读完。长响应截断须接续到EOF，记录真实path/ref/Blob/范围和版本。

## 2. 十六份MyOS2项目规则：本人全文

以下固定7a6da85cabe1和本次四新增一起组成发送包；到达时fresh核同路径版本。如果主线产生了适用的新决定，读其真实全文并辨清范围，不以无关变化重启已完成阅读，也不把未读新规说成旧规已覆盖。

| # | 本人全文材料 | Blob短12 |
|---|---|---|
| 1 | [agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md) | 63a8775b0d74 |
| 2 | [agent-workspace/README.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/README.md) | 1deef3891013 |
| 3 | [agent-workspace/conventions.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/conventions.md) | ca21465d1319 |
| 4 | [agent-workspace/tasks/00-gpt-task-protocol-v2.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/tasks/00-gpt-task-protocol-v2.md) | ebb0e304cf48 |
| 5 | [agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md) | 4d22d565ab9e |
| 6 | [agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md) | a0156f00594d |
| 7 | [agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md) | 9a8b0d039cef |
| 8 | [agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md) | 2dd70d822b3b |
| 9 | [agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md) | 3b92828411e5 |
| 10 | [agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md) | ae8f04daa248 |
| 11 | [agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md) | c84b0e04c524 |
| 12 | [agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md) | a66d24912f6f |
| 13 | [agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md) | 9ad1f8667620 |
| 14 | [agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md) | 5f2b12f75534 |
| 15 | [agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md) | 56dddd4d796d |
| 16 | [agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md](https://github.com/08822407d/MyOS2/blob/7a6da85cabe1/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md) | 968a986742bb |

00须读全文件（含第26–28条），不能只读结尾。优先关系：本轮Owner明确新席限制及238具体任务＞旧237只限168的EXEC-31复用；00第27条纠正C13；第26条阈值6/8替代210/223历史8/10和193更旧阈值；第28条/237a要求正式与普通定位分账。198的一个3–6行入口覆盖旧长转发样板。18普通发现先入库、28同轮后继、63先核效果有限恢复、79合理合包、124执行/Pro分工继续。

## 3. Meta-Agent共用1.1-r10.359：本人全文十五条

本MyOS2采用权来自00第25/26条记录的Owner要求“你继承这些要求，然后从Meta-Agent项目中读取最新版本agent行为规范覆盖旧版并遵守”；不是只凭提供方发表推定项目采用。旧共用1.1-r9.260不作为新席当前全文；MA建设轨道v1.4-r10.266属于另一适用范围，不引入MyOS2内部工作流。

本人全文读取：

- [49正式发布说明](https://github.com/08822407d/Meta-Agent/blob/016ab9422da4/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md)：Owner #362于2026-11-30 11:09:27.956（Asia/Shanghai）批准正式提供版。
- [84/04表面版](https://github.com/08822407d/Meta-Agent/blob/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md)、[84/05收发说明](https://github.com/08822407d/Meta-Agent/blob/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md)。
- [84/07完整归档](https://github.com/08822407d/Meta-Agent/blob/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz)：Blob a61ccf8a58f4，97418B，24成员；只读解码并核MANIFEST。全文读FULL-RULES.md所含01–14及16十五条，并逐件核对archive/agent-guidance/rules/相应原件身份及合本完整覆盖；相同字节不重复抄读；归档README及norm-candidates/README中的收件背景一起读。不得用十五条摘要代替全文，不得运行包内rebuild/render等脚本。
- [MA当前入口](https://github.com/08822407d/Meta-Agent/blob/b234c6c91a2e/current/behavior-guidance-entry.md)、[唯一模型登记](https://github.com/08822407d/Meta-Agent/blob/b234c6c91a2e/agent-guidance/model-registry.md)全文，用于区分入口/提供版/建设守则及选模约定，不在MyOS2复制登记表。

归档SHA256分段为080cfc388d09f15a / 25cb4dbd16461fab / 720c34d49c2323cf / 2a0b41aecf587ffe；分段为遵守P1，合并只用于内部比对。十五原件103696B/554LF；FULL-RULES.md 103946B/572LF。旧候选标签保留，转正按49，本项目采用按00。

发送时MA master b234c6c91a2e，建设分支meta-agent-fable5-review-and-design-001-batch-03为257a1b3052f9。相对49发布016ab9422da4仅一提交六个orientation/continuation文件变化，未改变此次规范归档；发送者已核比较。到达时fresh核版本及适用采用，不把MA业务维护或自动钩子当MyOS2新增义务，不增加外仓/付费权和无必要的批准门。

## 4. Mnemosyne只作本任务接收/命名依据

固定当前master273f02080353，本人读：

- [README](https://github.com/08822407d/Mnemosyne/blob/273f02080353/README.md)全文；
- [receive-mnemosyne-handoff](https://github.com/08822407d/Mnemosyne/blob/273f02080353/commands/receive-mnemosyne-handoff.md)全文；
- [human-approved-spec](https://github.com/08822407d/Mnemosyne/blob/273f02080353/current/human-approved-spec.md)全文；
- [显示名登记§7](https://github.com/08822407d/Mnemosyne/blob/273f02080353/notes/registries/project-research-display-name-registry-v0.1.md#L445-L596)完整现行命名段，父名派生执行后缀。

五profile：project_guidance=required；meta_agent_guidance=required；mnemosyne_guidance=no；mnemosyne_receive_format=task_local_only；mnemosyne_naming=required。Mne自身维护规则/采用流程不导入MyOS2，不写外仓登记，也不扩大接收格式。

## 5. 技术与发表材料

全文读238、本启动词、168 review、[本轮检查点](../checkpoints/2026-11-30-printhex168-reviewed-grouphex169.md)及真实PR17正式发令评论。168原evidence/facts及237/237a按R168-01范围回读；源文件按合同取得固定time完整相关定义。92/93/167主审的合读限定必须保留，但不重验167或复制历史P6。

启动公约句从当前conventions §1第2条逐字取整句放MANIFEST，不凭本提示复述。金丝雀按协议核time/master的options_flags.cmake、panic.c及conventions真实Blob/原文；否定判断先读配置，并限定所读快照/范围，不把局部缺失扩大成全仓不存在。CMake定位不能伪装正式定义体窗。

fresh G00：直接读取lead/exec/time/master refs、PR16/17实际head/base及状态/正文、完整执行/主线树、新目录/EXEC-32身份和标记占用、全分页评论/已有写入效果。exec预期5d08046a99f2；若不同先核变化归属。无匹配未知并发方才进入唯一写入；发表时始终用expected_sha与force=false，不以PR缓存base SHA代替direct master。

## 6. 连续执行与交回

把真实首次TASK_RECEIVED、十五全文/十六规则阅读账、五profile、G00及本批自检放MANIFEST，不加独立接收文件或评论。接收与guidance_refresh分字段：package_id/status、declared_model_tier、actual_model_tier、re_tier_on_arrival、refresh_completed、current_task_preserved及missing_or_unchecked都按本人实际证据填写，不由发送者预置完成。D00普通quote补正先行后继续三个技术专题；普通候选按18入库，不逐项让Owner决定，局部问题不阻断无依赖增量。

完成唯一六新增和唯一作者回执后，本人重新做当前实际G04，通过才READY_FOR_MAINLINE_REVIEW和STOP_WRITING。发表快照的PENDING_POST_PUBLICATION冻结，后验结果在交回短文据实说明，不追改原评论或让Owner充当验证者。若阻塞，给真实断点、已完成动作和必要最小人工事项，不将未完成写成成功。

禁止源码/旧成果/旧评论/主线/PR元数据修改，新分支/PR、合并、强推、删除、项目程序/脚本/预处理/编译/链接/Graphviz/QEMU/实机/真实I/O、外仓业务写或新增付费API。允许自建纯数据和有限算术核验；完整本地P9及实际运行始终按未执行记NOT_RUN。

C12历史9固定；C13发169成功后计1，6/8未到。执行席接收或补正不增加主线设计数。聊天结果先行、通俗中文，人工动作集中；完整材料存GitHub，双向只转一个真实可复制3–6行入口。交回“169｜下面一段转发给 MYOS2-A-C13”，写真实作者回执链接、短12提交、P1/P6/D00、实际G04及STOP_WRITING，不自行进入170。

本材料发布只代表主线已准备任务，不代表新聊天已创建或接收。Owner将真实入口转入本新席后即按以上授权连续执行。
