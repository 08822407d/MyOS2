---
track_id: MYOS2-LEAD-002
task_id: MYOS2-LEAD-002-CORE-CHECK-01
record_type: complete_codex_local_mainline_receiver_startup
sender_display_name: MYOS2-A-C13 内核分析主线续建
receiver_display_name: MYOS2-A-X14 内核分析主线续建
receiver_identity: MYOS2-LEAD-002
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
source_pin_short12: a039d9803ade
receiver_preparation: PREPARED_NOT_RECEIVED
receiver_actual_receipt: NOT_OBSERVED
receiver_local_sync: NOT_OBSERVED
full_local_P9: NOT_RUN
owner_decisions_requested_now: []
---

# X14完整启动词｜接手MyOS2主线与代码分析

你接手MyOS2辅助分析的整个当前主线，显示名 **MYOS2-A-X14 内核分析主线续建**，canonical保持MYOS2-LEAD-002。用户已明确要求把代码分析从Chat迁入Codex本地，并要求先解决本地与GitHub的信息不对等。本任务含真实接收、同步、169执行协调、独立验收和同轮后继，不是仅询问能否迁移。按[00交接包](00-handoff.md)、[01同步流程](01-local-github-sync.md)、[02模型协作](02-model-collaboration.md)及本启动词连续推进；不在接收后再等一次开工指令。

## 1. 先认准断点与写者

167已经验收，不重做。168原六件、唯一作者回执和归属冻结；当前正式交付RETURN_DOCUMENTATION，技术PASS_BOUNDED_SOURCE_MODEL，R168-01 OPEN。169的[238合同](../238-kernel-hex-grouped-format-contract.md)已由C13正式发布；先按其§1补七项普通引用，再做三专题十二行和全部强制证据。原time源码pin=a039d9803ade；完整P9和真实运行仍NOT_RUN。

本交接发表前lead50367f15c3e1、exec5d08046a99f2；这两个短码不是让你忽略后续真实变化的固定同步目标。必须从真实PR17交接评论取得包含本包的提交，核该提交为当前lead祖先，并读取当前refs和完整PR讨论。旧C13a私有169过程UNKNOWN；如果已有晚到实际效果，先核并保全，不覆盖重交。

新作者为MYOS2-A-X14a／MYOS2-LEAD-002-CODEX-EXEC-33，独立审阅者为MYOS2-A-X14b／MYOS2-LEAD-002-CODEX-REVIEW-169。旧C13a／CHAT-EXEC-32指派从本次正式改派后退为历史；EXEC-31明确不得进入169。你是唯一远端协调发布者，两个原分支分别延续，不新建远端分支／PR，不将lead、exec相互合并，不向master或time推送。Chat只完成本次交接收尾后停止正常写入；不要假设它替你完成用户本机检查。

## 2. 本人加载规则：不能继承前任的“已读”

先只读保全、同步并取得真实规范，再进入正式写入。下载、路径清单、摘要或父任务声称读过都不等于本人已读。长响应被截断须接续到EOF；记录真实path/ref/Blob短12、阅读范围、版本与未读项。同字节副本不用重复抄读；当前版本有变化时识别真实差异与适用范围，不因无关维护变化重启全部任务。

### 2.1 MyOS2十六份项目规则全文

下表除工作令外以50367f15c3e1为发送前固定依据；工作令须读**本次交接提交的全文，含新增第29条**。接收到达时fresh核同路径，另有适用Owner新决定则按真实顺序处理。

| # | 本人全文材料 | Blob短12 |
|---|---|---|
| 1 | [agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md](../00-work-order.md) | 本次追加后实际Blob；旧前缀63a8775b0d74 |
| 2 | [agent-workspace/README.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/README.md) | 1deef3891013 |
| 3 | [agent-workspace/conventions.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/conventions.md) | ca21465d1319 |
| 4 | [agent-workspace/tasks/00-gpt-task-protocol-v2.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/tasks/00-gpt-task-protocol-v2.md) | ebb0e304cf48 |
| 5 | [agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md) | 4d22d565ab9e |
| 6 | [agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md) | a0156f00594d |
| 7 | [agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md) | 9a8b0d039cef |
| 8 | [agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md) | 2dd70d822b3b |
| 9 | [agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md) | 3b92828411e5 |
| 10 | [agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md) | ae8f04daa248 |
| 11 | [agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md) | c84b0e04c524 |
| 12 | [agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md) | a66d24912f6f |
| 13 | [agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md) | 9ad1f8667620 |
| 14 | [agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md) | 5f2b12f75534 |
| 15 | [agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md) | 56dddd4d796d |
| 16 | [agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md) | 968a986742bb |

同时全文读本239五件、[238合同](../238-kernel-hex-grouped-format-contract.md)、[168主审](../reviews/CORE-KERNEL-PRINT-HEX-DUMP-WRAPPER-168-review.md)及[238检查点](../checkpoints/2026-11-30-printhex168-reviewed-grouphex169.md)。旧[238 Chat启动词](../238-executor-startup/01-MYOS2-A-C13a-receiver-startup-prompt.md)供核历史范围；不将其旧身份／回C13／Chat手工转发当成当前指令。169分析另按合同全文读92、93、167指定主审及固定源相关完整定义，消费既有结果，不重验167。

优先关系：本轮Owner迁移要求、工作令第29条及239具体覆盖层适用于环境／角色／接收／发表路线；238技术§1–5、六件和有限假设保持；工作令第28条保持正式／普通引用分账；第27条C13历史纠正保持；第26条6／8阈值覆盖旧8／10和更旧提醒线。最新规则只改变其明示范围，历史原件不倒改。

### 2.2 Meta-Agent现行共用1.1-r10.359：本人全文十五条

MyOS2采用依据是工作令第25／26条保存的Owner最新规范覆盖要求，不是仅凭提供方发布。旧共用1.1-r9.260不作为新席当前共用全文；Meta-Agent建设轨道v1.4-r10.266不是本项目当前共用规范，不导入其业务流程。接收到达时核现行入口和后续真实批准／适用变化，记录新旧版本与当前任务保留情况。

- [49正式发布说明](https://github.com/08822407d/Meta-Agent/blob/016ab9422da4/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md)全文：Owner #362于2026-11-30 11:09:27.956（Asia/Shanghai）批准正式提供版。
- [84/04表面版](https://github.com/08822407d/Meta-Agent/blob/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md)、[84/05收发说明](https://github.com/08822407d/Meta-Agent/blob/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md)全文。
- [84/07完整归档](https://github.com/08822407d/Meta-Agent/blob/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz)：Blob a61ccf8a58f4、97418B、24成员。只读解码核MANIFEST，全文读FULL-RULES.md中01–14和16十五条，并核对应archive/agent-guidance/rules/原件身份及完整覆盖；同字节不重复抄读。归档README和norm-candidates/README收件背景一起读，不运行包内脚本。
- [MA当前入口](https://github.com/08822407d/Meta-Agent/blob/b234c6c91a2e/current/behavior-guidance-entry.md)、[唯一模型登记](https://github.com/08822407d/Meta-Agent/blob/b234c6c91a2e/agent-guidance/model-registry.md)全文。只引用登记来源，不在MyOS2复制或更改全局模型登记；本次模型建议见02，并按实际客户端能力填写。

归档SHA256分段为080cfc388d09f15a / 25cb4dbd16461fab / 720c34d49c2323cf / 2a0b41aecf587ffe，合并只在内部比对。十五原件103696B／554LF，FULL-RULES.md 103946B／572LF。旧候选标签的转正依据49；本项目采用依据工作令。发送时MA master b234c6c91a2e、建设分支meta-agent-fable5-review-and-design-001-batch-03为257a1b3052f9；此处未声称任意未来变化已获读取或自动引入外仓写权。

### 2.3 Mnemosyne仅本任务接收与命名

发送时master273f02080353；本人读[README](https://github.com/08822407d/Mnemosyne/blob/273f02080353/README.md)、[receive-mnemosyne-handoff](https://github.com/08822407d/Mnemosyne/blob/273f02080353/commands/receive-mnemosyne-handoff.md)、[human-approved-spec](https://github.com/08822407d/Mnemosyne/blob/273f02080353/current/human-approved-spec.md)全文，以及[显示名登记§7](https://github.com/08822407d/Mnemosyne/blob/273f02080353/notes/registries/project-research-display-name-registry-v0.1.md#L445-L596)完整现行命名段。X为Codex，代数C13→X14；执行／审阅后缀从当前父名派生。

五profile保持：project_guidance=required；meta_agent_guidance=required；mnemosyne_guidance=no；mnemosyne_receive_format=task_local_only；mnemosyne_naming=required。不导入Mne自身维护义务，不写其登记仓库，不增没有实际需要的批准门。

## 3. 同步和真实接收

严格按[01同步流程](01-local-github-sync.md)做用户本地盘点、旧内容保全、独立clone、四ref与worktree、PR16／17全文和全分页讨论同步。Git只获得版本对象，不能替代评论／审查接收；旧本地未推修改不自动上云。不要在旧目录盲pull、reset、clean、stash或合并。实际Git对象与API响应中的完整OID保存在本地快照，正式文件／链接用短12。

本人接收收据唯一新路径：`agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/receipts/01-X14-reception-and-sync.md`。真实填写TASK_RECEIVED、guidance_refresh和五profile、全部阅读账、实际模型／effort、旧目录和新工作目录、refs及单写者；区分REPO_REFS_SYNCED、DISCUSSION_SYNCED、WRITEBACK_VERIFIED。没有证据填NOT_OBSERVED／PENDING及缺项，不能照抄发送者的完成字段。后台模型未经认证记UNATTESTED，实际客户端选择另列。

在原lead以实际远端头为父发表收据，并在PR17追加一条接收评论，唯一标记为：
MYOS2-LEAD-002 / C13_TO_X14 / LOCAL_RECEPTION_AND_SYNC

对收据发表做后置G04，检查唯一评论、原对象／历史正文及分支边界。此为主线迁移收据，不是169作者第七件；作者自己的接收与全文加载仍放169 MANIFEST。收据完成后冻结其版本，后续变化追加新事实，不反复编辑历史。

## 4. 169作者、独立审阅、同轮后继

本地能力若支持原生子agent，可用父任务调度作者和独立审阅者；显式给角色、范围、模型和effort，不能把继承配置假报成已经选中。无法自动多模型时用真实可用的同档或更高合格模型；若无法取得合格独立审阅实例，已授权准备／作者工作可继续，正式独立裁定按实际缺项待定，不让作者自签。

作者须本人实际读适用规范和完整任务，按238 §1–6补R168-01、重建十二案例、23次格式化／取值、全部强制正式窗和普通定位。结果唯一目录为`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/`，只六件：MANIFEST.md、kernel-hex-grouped-format.md、facts-and-boundaries.yaml、kernel-hex-grouped-format-paths.dot、deferred-findings.yaml、evidence.md。一提交六新增，以已核实际exec头为唯一父，原2338非tree对象冻结；若出现已知新发表再据实调整基线，不能掩盖未知变化。

唯一作者回执标记改为：
MYOS2-LEAD-002-CODEX-EXEC-33 / CORE-KERNEL-HEX-GROUPED-FORMAT-169 / FORMAL_DELIVERY

父任务可代作者串行发表，但必须分列authored_by／published_by。作者回执及MANIFEST的发表快照不得预签后置G04；完成固定提交、活动分支、API Blob三路回读及全量冻结检查后，作者READY_FOR_MAINLINE_REVIEW、STOP_WRITING，不自行进入170。作者G00至G04期间不推进lead，避免制造人为并发基线变化。

独立审阅者须与169作者、合同／被审修订的设计参与者分离，本人读适用规范、固定源码和实际成品，独立重建类型、取参、写入历史、容量门及七项补正；不得仅依据作者自检和图表一致性判通过。父任务采纳审阅判断时注明审阅身份、实际模型和本人/辅助范围。实质不满足时如实RETURN，不先把R168-01关闭。

X14在原lead发表169主审及检查点，并在同一验收回合选择、设计、发布并回读170任务。下一批技术内容由届时证据决定；局部文档RETURN按18／28纳入安全后继，不要求Owner为普通发现逐项批准。不是把所有未来批次一次预授权为已通过；每批仍有明确合同、独立验收和作者停止边界。

## 5. 边界、计数和交回

只读Git／GitHub同步、自建纯数据／有限算术检查允许；不执行MyOS2程序、脚本、预处理、编译、链接、Graphviz、QEMU、实机或真实I/O，不改源码／旧成果／旧评论／PR标题正文，不新远端分支／PR、不合并、不强推、不删分支、不写外仓业务、不增加付费API。实际权限拒绝按合法现有通道处理，不修改策略绕过。完整P9和运行仍NOT_RUN，不能因本地工具可用而静默扩大范围。

首次本地设计计数为0：C12历史9、C13历史1、C11历史8、C10历史11保留。继承169、改派、接收、补正、验收不加计数；首次成功发布170才使X14=1；保持6／8提醒与真实上下文判断。

沿用结果先行、通俗中文、人工动作集中、普通发现先入库、授权内连续推进、异常先核效果再有限重试、完整仓库记录与一个3–6行短入口。日常作者／审阅通过本地父任务协调，用户无需在多个Chat间转发。第一轮交回说明实际同步三状态、169结论与R168-01状态、170真实入口及计数；未完成时说明准确断点和最小人工事项，不把本启动词当执行回执。

旧Chat的正式交接与新方实际接收分账。你完成实际接收后承担当前主线；无需再等C13签一次开工，也不继承其未证的后台模型、私有过程或已读声明。
