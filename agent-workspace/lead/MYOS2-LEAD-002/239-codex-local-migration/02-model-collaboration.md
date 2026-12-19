---
task_id: MYOS2-LEAD-002
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-HEX-GROUPED-FORMAT-169
record_type: codex_local_model_and_collaboration_plan
conversation_display_name: MYOS2-A-C13 内核分析主线续建
receiver_display_name: MYOS2-A-X14 内核分析主线续建
produced_by: MYOS2-A-C13主线（内部协作起草后由主线阅读全文复核；系统显示GPT-6 Astra Pro）
date: '2026-12-01'
date_timezone: Asia/Shanghai
base_snapshot: lead=50367f15c3e1；exec=5d08046a99f2；time=a039d9803ade
status: PREPARED_FOR_LOCAL_RECEIVER
authorization_basis: Owner本轮将MyOS2的Chat代码分析迁移到Codex本地任务的指令；本迁移包记录具体交接与权限
scope: MyOS2项目局部模型建议、角色隔离与串行发布；不修改外仓模型登记
local_receiver_started: NOT_OBSERVED
backend_attestation: UNATTESTED
new_kernel_or_runtime_authority: false
new_paid_api_authority: false
---

# 本地模型与协作分工

一个Codex本地父任务承接主线，分别组织作者和独立审查子任务。父任务是唯一远端发布者，串行操作原lead和exec分支；作者生产本地候选文件，审查者只读检查，三者的实际贡献分别署名。本文为新接收者的执行安排，不代表这些本地实例已经创建、接收或完成加载。

## 1. 身份、旧席和计数

| 角色 | 显示名 | canonical身份 | 本轮责任 |
| --- | --- | --- | --- |
| 父任务主线 | MYOS2-A-X14 内核分析主线续建 | MYOS2-LEAD-002 | 设计与裁定、组织独审、采用有归属的审查结果、唯一远端发布 |
| 本地作者 | MYOS2-A-X14a 代码分析执行 | MYOS2-LEAD-002-CODEX-EXEC-33 | 169六件的有界分析、编写和自检；发表前可修订候选，发表后原件冻结；不直接push或发GitHub评论 |
| 独立审查 | MYOS2-A-X14b 独立验收 | MYOS2-LEAD-002-CODEX-REVIEW-169 | 独立读取固定源码、合同和冻结候选，交回有证据与范围的审查意见；不参与合同设计或成果修订 |

接收时把各角色与真实本地任务／线程ID绑定。Mne命名§7.3规定Codex类型码为X，§7.4规定序号为主线交接代数、派生用父名后缀，显示名不替代canonical身份；本次C13接至X14，未因换产品重置为X01。新canonical执行身份由MyOS2本迁移安排定义，不冒称Mne规定了CODEX前缀。[命名原文](https://github.com/08822407d/Mnemosyne/blob/273f02080353/notes/registries/project-research-display-name-registry-v0.1.md#L553)

C13a／MYOS2-LEAD-002-CHAT-EXEC-32的[原169发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7277628797)保留历史，迁移后不再作为当前写者；新作者不冒用旧身份。EXEC-31不得进入169。先按迁移包核旧席实际进度：未见公开提交不等于未启动；已存在的文件、提交和作者贡献须保全，再确定剩余工作，不覆盖重交。

C12历史设计数为9，C13历史为1（169已经计入），X14新设计数为0。接收、执行、补正及验收169均不加数；X14首次正式设计并成功发布170后计为1。6／8批提醒继续适用，历史计数不搬入新代，也不倒改。

## 2. 项目局部模型建议

| 工作 | 档位与推理要求 | 本轮建议型号 | 升级或停点 |
| --- | --- | --- | --- |
| 主线设计、关键边界与最终裁定 | 最尖端；Max | gpt-6.2-astra＋max | 保持深度；不以次一档代签正式裁定 |
| 169普通有界分析、候选编写和补正 | 次一档；高推理 | gpt-6.2-sol＋high／xhigh，默认优先xhigh，复杂时可max | 已定题意内完成；前提被推翻或需重大新设计时交父任务裁定 |
| 正式独立语义审查 | 最尖端；Max | gpt-6.2-astra＋max | 新的合格审查实例，不能由作者切模型后代替 |
| 字节、计数、格式、对象与结构一致性 | 确定性机械核对 | 有界自写检查脚本；必要解释由次一档处理 | 不执行项目程序或脚本，不把结构一致性当作语义验收 |

2026-12-01（Asia/Shanghai）读取的[OpenAI模型说明](https://learn.chatgpt.com/docs/models)将6.2 Astra用于需要持续分析的复杂工作、6.2 Sol用于日常工作，并区分单任务深度的Max与借子代理并行的Ultra。本表是按本项目任务性质作出的局部建议，型号和effort必须以接收者本地实际可见、可选及支持的值为准；不默认启用Ultra或自动扩大并发。

MA的[唯一模型登记](https://github.com/08822407d/Meta-Agent/blob/b234c6c91a2e/agent-guidance/model-registry.md)仍保留旧型号映射，本项目不复制、改写它，也不声称MA已更新。按共用规则12第6款，同档或更高档新版且满足推理强度及专项要求可继续；型号名称不同或登记缺项本身不构成停工理由。判断依据包括本地可见能力、Owner选择及上述官方说明，不能只按版本号大小推定档位。实际不足要求或运行中降档，只暂停受影响工作并报告，已授权且不依赖该能力的准备继续。

父、作者与审查者在各自首次及末次回报中分别记录：要求的档位、所选模型、本地可见配置effort、运行记录可核到的实际值及其证据来源。后台无法独立认证时写UNATTESTED，不把配置值冒充后台证明。派发显式写明模型与强度，不让子任务默默继承父任务最尖端。继续订阅内获准工作；不为模型或额度问题自动切换到另付费API。

## 3. 最少并发与工作区隔离

父任务保持统一目标、授权与最终发布。默认一个作者子任务；只有任务可独立分解并有实际收益时，才并行最多两个子任务。两个并行任务应为互不依赖的只读核查，或已隔离的作者与只读核查；同一候选版本的编写和正式审查按冻结点先后进行。禁止在共享可变文件上边改边签审，也不为凑并发另开重复作者。

[官方子代理说明](https://learn.chatgpt.com/docs/agent-configuration/subagents)支持由父线程组织子任务并回收结果，同时提示并行写入的冲突成本；具体可用模型、线程操作及隔离能力由本地接收者实际检查。本文不假定远端聊天工具与本地工具接口相同，不声称配置已经安装或生效。

作者候选使用独立本地目录／工作树；审查输入使用冻结的候选副本或固定提交，源代码始终取time固定对象。Git工作树可以隔开文件检出，但仍共享仓库元数据，不等于权限或审查独立性证明。[官方工作树说明](https://learn.chatgpt.com/docs/environments/git-worktrees)

本地隔离不改变远端目标：lead仍为agent/MYOS2-LEAD-002／PR16，exec仍为claude/dazzling-cori-q0dnyt／Draft PR17；不新建竞争远端分支或PR。只有父任务可远端发表，且lead与exec操作串行。子任务不得通过另一工具、shell或连接器绕过该发布分工。

## 4. 独立性与作者回避

审查者入场先声明是否参与169合同设计、实现、分析资料编写或修订。作者、合同设计参与者及成果修订者不能仅靠换型号、改显示名或重开结果目录，成为相应内容的独立审查者。父任务设计合同后可以组织和采用合格独审，不能把自己的设计端点当成作者成果的独立验算答案。

独审使用独立任务上下文，取得必要授权、当前规范、固定输入和冻结候选；不把作者的中间推理或自检结论预装为可信答案。本人实际加载规范、读取完整相关定义，重新核关键推导与证据。父任务、旧Chat席和其他子任务的已读／已验声明不替代本人读取；同一实例已读同版材料可按身份复用，版本变化按要求补读。

独审可指出问题、证据缺口和验收判据。发表前的候选修订由作者完成；正式发表后原件冻结，任何RETURN只按主线后继合同新增补正，不能回写原六件。独审核补正及受影响结论时保持归属。若独审直接编写或修订了被审内容，则披露该部分参与并另用合格独立审查者；不得把自己的补写同时签为独审通过。

父任务在主线报告中明确内容作者、独立审查者、被审版本、采用范围和自身裁定；不把子任务结束等同验收，也不把代为提交的父任务署作六件内容作者。不同型号可以分工，同厂同模型也可形成符合条件的独立审查；本轮不宣称异族互审。

若本地暂不能形成合格独立审查，保留候选及已完成检查，将正式验收记为PENDING并写清缺少的实例、模型强度、材料或检查；继续已授权接收、取证和候选准备，不伪造PASS，也不为此重复索取已有授权。

## 5. 候选、审查和发布的连续流程

1. 父任务完成真实接收与fresh G00，核旧席进度、身份占用、远端head和当前唯一写权；未发布材料只按实际可取得范围记录。作者按238合同及迁移补充处理剩余工作，167不重做，R168-01仍由主线未来判闭。
2. 作者完成自检后冻结候选六件，交文件清单、内容指纹、覆盖和未做范围。父任务核净差异和旧对象冻结，按获准流程串行提交／推送exec候选并代发唯一作者回执，分列EXEC-33内容作者与父任务发布者身份。改派历史及接续贡献如实列明，不重发成功效果，不代签旧作者。
3. 发表后父任务与作者按真实分工完成实际G04，核固定提交、活动分支和API Blob三路六件一致、唯一提交及回执、原对象／评论和PR边界；作者根据实际证据交回READY_FOR_MAINLINE_REVIEW并STOP_WRITING。父任务不把自己代做的检查冒签成作者本人动作。作者G00至G04期间lead不推进。
4. 正式独审从已经发表的固定169版本和固定time源码入场，本人重建并形成有范围的报告；不得把作者自检或父任务发表回读当作语义验收。若有RETURN，旧六件保持冻结，由主线定点安排后继补正；不要求作者回写原件。
5. 父任务在lead上发布有归属的169裁定、R168-01处理及同轮后继安排，顺序回读确认。未通过项保留RETURN或PENDING，169作者不自行执行170。正常流程无需额外安排一次发表前正式独审。

若父任务亲自改动候选的实质内容，记录其作者参与，并将改动后的版本交独审复核；不能以“只是发布整理”掩盖实质修订。远端写前核expected head，禁止force；失败先查实际效果，再依63号有限恢复。作者、审查和发布状态记入现有MANIFEST、审查记录及检查点，不另建重复父子任务台账。

## 6. 持续边界与规则来源

迁移保持阶段2、固定源码a039d9803ade、原件冻结及普通发现先入库。不改内核源码，不执行项目程序／项目脚本、预处理、编译、链接、Graphviz、QEMU或真实I/O；不合并、强推、删分支、写外仓或新增付费API。有限自写静态核对和本地具备命令能力，不等于完整本地P9或真实运行已完成；验收等级仍按实际证据限定。

继续适用[00工作令及后续Owner说明](../00-work-order.md)、[24职责分离](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md)、[124模型分工](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md)与[238原合同](https://github.com/08822407d/MyOS2/blob/50367f15c3e1/agent-workspace/lead/MYOS2-LEAD-002/238-kernel-hex-grouped-format-contract.md)。本次Owner迁移指令使执行表面和发布分工按本包接续，旧历史记录保留；作者回避、固定证据、唯一写者和运行禁令继续。

MA有效共用版为[1.1-r10.359正式发布](https://github.com/08822407d/Meta-Agent/blob/016ab9422da4/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md)，[全文归档](https://github.com/08822407d/Meta-Agent/blob/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz)内规则08规定独立资格与交付状态分列，规则12规定按工作性质分档和新版同档接续；不将MA建设轨道内部流程或外仓写权导入MyOS2。
