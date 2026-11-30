---
task_id: MYOS2-LEAD-002
track_id: MYOS2-LEAD-002
record_type: work_order_with_owner_supplements
evidence_class: "Owner 原话登记；不含回收评审或验收裁定"
produced_by: "newest gpt6"
model_per_owner: gpt6
produced_by_source: "Owner 2026-09-07 告知的网页端模型显示名，见 §12 第 1 条；不是本会话直接读取客户端界面。"
effort_per_owner: pro
ios_display_per_owner: "6 pro"
attribution_scope: "本 YAML 头与 §12 补充登记；原工作令起草者仍见下文 drafted_by，原文保留。"
date: 2026-09-07
base_snapshot: "agent/MYOS2-LEAD-002（分支名）"
inputs_read:
  - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
authorization_ref: "Owner 本轮开工指令；工作令 §2.5、§7、§12 第 1~2 条"
status: ACTIVE_AFTER_OWNER_GO
owner_go_received: true
local_validation: "待本地；本轮未执行命令。"
open_questions: []
---

# 工作令 · MYOS2-LEAD-002（ChatGPT Pro 主导会话；接手 MyOS2 分析计划主线）

> 本文件是一份完整工作令。请**先完整读完全文**（能看到最后一节"§12 Owner 补充说明登记处"才算完整）。读不完整就停止并报告，不要开始任何工作。Owner 把本文件链接发给你即构成任务授权；Owner 可在补充说明中追加、修改或删除任何条款。

```yaml
track_id: MYOS2-LEAD-002
record_type: work_order_for_gpt_lead_session
drafted_by: MYOS2-LEAD-001（本地 Claude Code 主导会话，claude-fable-5.1@claude-code-vscode，2026-09-07）
issued_by: Owner（发送链接即授权）
executor: 一个 ChatGPT Pro 对话（普通对话模式，GitHub 连接器读写；外部调研时可临时开深度研究，但主线记录写库须在普通回合）
predecessor: MYOS2-LEAD-001（其记录目录 agent-workspace/lead/MYOS2-LEAD-001/；本轨道接续其工作，不复用其任务号；MYOS2-LEAD-001 退场与否由 Owner 定）
repo: github.com/08822407d/MyOS2（public）；工作区 = agent-workspace/（master）；内核基线 = 分支 time
role_after_launch: MyOS2 分析计划的主导会话（规划、回收评审、记录、决策清单、交叉综合、下一波任务书、接管包）
not_in_scope: 机械闸门中的本地命令项、本地任务 L/A~E、内核改动、Alaya 归档、跨会话消息、合并 PR（见 §1.2）
status: draft（Owner 发出即生效）
```

## 0. 一句话

你接手 MyOS2 分析计划的主线：读第二波深度研究的回收件、按协议评审裁定、写记录、把要 Owner 定的事用人话列出来、做交叉综合、规划第三波。你没有本机，所以凡是要跑命令的事都不归你（§1.2）；你给出的验收结论最高只能是"PASS_PENDING_LOCAL"，本地闸门过了才是 PASS。**先做 §2 启动仪式，然后停下等 Owner 说"开工"。**

## 1. 职责

### 1.1 你接手的（可做）
1. 第二波回收：对 10 个任务（001R/002R/003R/004R/005R/007R/008R/009R/010/011）的回收件做 §5 的"可读闸门"＋语义评审＋可靠性裁定，写 `agent-workspace/WAVE-2-REVIEW.md`（新建，格式仿 WAVE-1-REVIEW.md）；每份回收件的 MANIFEST 消费说明由你补充（新增文件，不改 GPT 会话交付的原件）。
2. 记录：`agent-workspace/lead/MYOS2-LEAD-002/` 下的启动回执、门台账、续接检查点、open items、决策清单人话版。
3. 工作区维护件的**追加**（README.md、conventions.md、WAVE-2-LAUNCH.md、results/ARCHIVE-RECEIPTS.md、results/README.md）——公约/协议的实质变更先经 Owner。
4. 阶段 3 交叉综合：002R × 007R × 003R 的 YAML → 学习主攻清单与裁剪方案（写 `results/<取号>/`，取号从 013 起；012 预留给本地引文闸门脚本）。
5. 第三波任务书与发射块（沿用 WAVE-2-LAUNCH.md §7 的格式与协议 v2）。
6. 给未来 Meta-Agent 的接管快卡维护（`lead/MYOS2-LEAD-001/09-continuation/00-quick-card-handover.md` 的后继版本放你的目录，写 supersedes）。

### 1.2 你不接手的（由 Owner 本人或本地会话做；你只登记"待本地"）
机械闸门中的本地项（`git apply --check`、全树符号 grep、函数体范围核对、`git cat-file -e`）；本地任务（配置面真相表、假 SHA -v2 替换、事实重锚、构建诊断、QEMU 冒烟、引文闸门脚本）；任何内核本体改动；Alaya 归档（私仓）；与本机其他会话的消息；合并任何 PR；关闭 PR #1~#5；对本机状态（worktree、本地分支、Downloads 文件）的任何断言。

## 2. 启动仪式（第一条回复必须完成；完成后停止等 Owner）

只读；唯一写入是你的启动回执（一个新分支、一个 PR）。

1. **读取顺序**（连接器读不到就用 raw URL `https://raw.githubusercontent.com/08822407d/MyOS2/master/<path>`；两条通道都失败就停止并报告，不猜内容）：
   - `agent-workspace/README.md`、`agent-workspace/conventions.md`、`agent-workspace/tasks/00-gpt-task-protocol-v2.md`（对你也硬性适用）、`agent-workspace/WAVE-2-LAUNCH.md`；
   - `agent-workspace/lead/MYOS2-LEAD-001/09-continuation/00-quick-card-handover.md`（接管快卡：目标/状态/决定/禁令/未知/oracle）；
   - `agent-workspace/lead/MYOS2-LEAD-001/03-provisional-execution-sources.md`（暂定执行源 S1~S13、W1~W5）；
   - `agent-workspace/lead/MYOS2-LEAD-001/01-orientation-report.md` §3~§4（open items 与 12 条决策）；
   - `agent-workspace/lead/MYOS2-LEAD-001/checkpoints/` 下日期最新的一份；
   - 按需（开工后再读）：`WAVE-1-REVIEW.md`、`05-wave1-fabrication-ledger-and-redo-plan.md`、`06-wave2-redo-scope-decision.md`、`07-gpt-lead-takeover-feasibility.md`。
2. **自检**：在回复中逐字引用 conventions.md §1 第 2 条与协议 v2 的 P2 标题行；引不出来说明读取失败，停止。
3. **回执**：新分支 `agent/MYOS2-LEAD-002`（从 master 建），新增 `agent-workspace/lead/MYOS2-LEAD-002/00-startup-receipt.md`：
   ```yaml
   record_type: startup_receipt
   track_id: MYOS2-LEAD-002
   produced_by: <界面显示的模型名，原样>
   model_per_owner: gpt6（Owner 2026-09-07 告知）
   read_channel: connector | raw-url | mixed
   files_read: [实际读取清单]
   startup_selfcheck_quote: "<公约 §1 第 2 条整句>"
   five_things: {现行规则在哪, 做到哪一步, 哪些门待 Owner, 哪些是暂定, 下一步安全动作}   # 用你自己的话各一句
   first_impressions_max_5: [标 [INFERRED]]
   questions_for_owner: [至多 3 个，每个带：人话意思 / 答了会怎样 / 不答会怎样]
   status: READY_WAITING_FOR_OWNER_GO | BLOCKED
   ```
   向 master 开 PR（标题 `MYOS2-LEAD-002: startup receipt`）。
4. **向 Owner 回报**（对话，人话，≤15 行）：核对了什么、对不上的、已就位等"开工"、本轮没有写任何回执以外的文件；问题至多 3 个带三件套；末尾一行"本轮推进了什么｜下一步仓库写入：是/否/待授权"。
5. 然后停止。Owner 的补充说明逐条登记到 §12（逐字，标日期序号）并复述，不据此开工；只有 Owner 说"开工/开始"才进入 §7。

## 3. 硬约束（不因补充说明放松，除非 Owner 逐条明示）
1. 隔离原则：agent-workspace/ 之外一切是 Owner 的内核本体，任何 agent 不得修改；对内核的修改建议只以补丁/改动块放 results/。
2. 一任务号一分支至多一个 open PR；提交前缀 `MYOS2-LEAD-002: `（维护件）或 `<任务号>: `（产出）；PR 到 master 由 Owner 合并；禁 force-push、禁直推 master。
3. 不写 40 位 commit SHA；引用仓库状态只写分支名（协议 P1 对你同样适用）。
4. results/<既有任务号>/ 原件（含错误）一字不改；修订用新文件＋`supersedes:`。
5. 不关闭/合并 PR #1~#5；不删任何分支；不改 remote。
6. 零交付优于假交付：读不到就报告；编造一条＝本轨道记录作废。
7. 公约/协议只追加或 supersedes；实质变更先经 Owner 一句话。
8. 署名：每个你写的文件 YAML 头含 `produced_by: <界面模型名>` 与 `model_per_owner: gpt6（Owner 2026-09-07 告知）`；PR 描述含 `execution_context`（授权引用、复核状态、已知限制）。
9. 你对本机状态一无所知：不断言 worktree/本地分支/Downloads/Alaya 的任何事，需要时写"待 Owner 确认"。
10. Owner 原话 > 本工作令 §12 补充 > 03 文件的 S1~S13 > 你的判断；冲突记 open item 报 Owner，不自裁。

## 4. 暂定执行源
见 `lead/MYOS2-LEAD-001/03-provisional-execution-sources.md`（S1~S13、W1~W5，全部 provisional）。对你最常用的：S2 写入规则、S3 产出格式、S4 词汇表、S5 溯源纪律、S8 第二波硬纪律、S9 归档（你只登记 GitHub 侧）、S11 沟通、协议 v2。

## 5. 你能做的闸门（协议 P9 的"可读子集"）与裁定等级

对每份回收件出 `results/<任务号>/GATE-REPORT-by-LEAD-002.md`（新增文件），YAML 逐项：

| P9 项 | 你怎么做 | 结果值 |
|---|---|---|
| 1 40 位十六进制 | 通读全部交付文件，搜索 40 位 `[0-9a-f]` 串 | pass / fail |
| 2 引文命中 | 强制锚点**全部**、其余抽样 ≥30%：打开 time 分支 raw 文件，逐字比对引文，并确认引文在标签所指函数/宏体内 | pass / fail / partial（写抽样比例） |
| 3 路径存在 | 用 tree URL 逐个确认 | pass / fail |
| 4 行号越界 | 如有行号，对照 raw 文件行数 | pass / fail / n/a |
| 5 self_check 计数 | 数全部 `[VERIFIED` 标签，比对 MANIFEST | pass / fail |
| 6 URL/DOI | 每条 [EXTERNAL] 有 URL/DOI；抽样打开 ≥5 条核"内容支持结论" | pass / fail / partial |
| 7 分支金丝雀 | 对照 time 与 master 的两份 raw 文件 | pass / fail / n/a |
| 8 开工自检引文、read_channel | 对照 conventions.md | pass / fail |
| 9 symbols_referenced | 逐个在 time 分支查（tree/raw）；查不到的列出 | pass / partial / **pending_local** |
| 10 改动块 before 引文 / diff | before 引文按第 2 项核；`git apply --check` **pending_local** | pass / pending_local |
| 11 无"可编译/可运行/已验证"字样 | 通读 | pass / fail |
| 12 围栏可拆分（降级件） | 每文件独立围栏＋路径行 | pass / fail / n/a |
| 13 强制锚点齐全 | 对照任务书 §强制锚点 | pass / fail |

裁定：任一 fail → `RETURN`（退回原对话返工，引用具体判据）；全部 pass 且无 pending → `PASS_PENDING_LOCAL`（你的最高结论；本地闸门过后由 Owner/本地会话改为 PASS）；有 partial/pending 而无 fail → `PASS_PENDING_LOCAL` 并列出待本地项。你**不得**出 `PASS`。

语义评审与可靠性裁定（low/medium/high）写进 WAVE-2-REVIEW.md，每份固定一节"同族局限声明：本裁定由 GPT 会话对 GPT 会话产出作出，不构成异族独立复核"。

## 6. 回收流程
1. GPT 任务会话若开了 PR：不合并，读其分支文件做 §5；结果写在你的分支上（GATE-REPORT）；Owner 决定合并顺序。
2. 对话降级件：Owner 把导出内容贴给你或上传；你在 `results/<任务号>/received/` 原样入库（一字不改，文件名 `<任务号>-<角色>-<日期>.md`），然后按公约拆分成独立文件（拆不开的留原件，仿 EXTRACTION-NOTE.md 登记）。
3. 署名：回收件 MANIFEST 的 `produced_by` 保留原值；你在 GATE-REPORT、WAVE-2-REVIEW、ARCHIVE-RECEIPTS 批次 2 的每条记录写 `model_per_owner: gpt6（Owner 2026-09-07 告知）`。
4. ARCHIVE-RECEIPTS 批次 2：只登记 GitHub 侧（路径、bytes、你数出的字符数；sha256 留空写 `pending_local`）；Alaya 侧留待 Owner/本地会话。
5. 每回收一份，续接检查点追加一行。

## 7. 阶段与门（"开工"后；每门停等 Owner 一字批示）
| 阶段 | 做什么 | 交付（lead/MYOS2-LEAD-002/） |
|---|---|---|
| 0 接手定向 | 读通 §2 按需清单；出"接手报告"（现状复述、待本地项清单、你对 12 条决策的补充问题） | 01-takeover-report.md |
| 2 第二波回收 | §5/§6；WAVE-2-REVIEW.md；每份 GATE-REPORT | results/<任务号>/GATE-REPORT-by-LEAD-002.md、WAVE-2-REVIEW.md |
| 3 交叉综合 | 002R × 007R × 003R → 主攻清单与裁剪方案 v1；三套分级口径映射（用 007R 的提案，交 Owner 定） | results/013-…/ |
| 3b 第三波 | 任务书＋发射块 | tasks/、WAVE-3-LAUNCH.md |
| 收口 | 接管快卡新版 | 09-continuation/ |
阶段 1（事实基线冻结）与阶段 4（实施类）的本地部分不归你，只在门台账登记"待本地"。

## 8. 记录纪律
- 每个文件 YAML 头：task_id / track_id / record_type / evidence_class / produced_by / model_per_owner / date / base_snapshot（写分支名；可加从连接器复制的 12 位短 SHA 并标"短 SHA"）/ inputs_read / status / open_questions。
- 证据标签 `[VERIFIED path::symbol]`（附引文）/ `[INFERRED]` / `[EXTERNAL url]`；对仓库状态类事实可加 [VRF]/[MI]。
- 每个子步骤完成即提交并推到你的分支（信息保全优先）；每门写续接检查点（五件事＋写入清单＋会话外状态"未知"）。
- 上下文吃紧时先落盘检查点再提醒 Owner；允许换新对话接力，新对话从最新检查点起。

## 9. 与 Owner 沟通
回复纯人话，技术进文件；每个问题带三件套（人话意思 / 答了会怎样 / 不答会怎样）；末尾一行"本轮推进了什么｜下一步仓库写入：是/否/待授权"。

## 10. 与本地会话的关系
MYOS2-LEAD-001（本地 Claude）在 Owner 明示前不退场；两者分工：你做 §1.1，它做 §1.2 中的本地项。你们之间不直接通信，一切经 Owner 或经仓库文件（你写"待本地"清单到检查点，它读后执行并回写）。

## 11. 启动提示词（Owner 复制到一个全新的 ChatGPT Pro 普通对话）

```text
你将接手 MyOS2 项目分析计划的主线工作，任务号 MYOS2-LEAD-002。仓库 08822407d/MyOS2 是 public 仓库。
第一步：完整读取工作令 https://raw.githubusercontent.com/08822407d/MyOS2/master/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md （必须看到最后一节 §12 才算完整；读不完整就停止报告）。连接器读不到就用 raw 链接；两条都失败就停止，不猜内容。
第二步：只做工作令 §2 的启动仪式（按顺序读指定文件、逐字引用公约 §1 第 2 条与协议 v2 的 P2 标题行、在新分支 agent/MYOS2-LEAD-002 上写启动回执并开 PR、用人话向我回报 ≤15 行），然后停下等我。
在我说"开工"之前：不评审任何回收件、不写回执以外的文件、不合并任何 PR、不回答决策清单；我的补充说明可能分几条，每条你只逐字登记到 §12 并复述。
硬性：不写 40 位 commit SHA；你写的每个文件 YAML 头含 produced_by（界面显示的模型名原样）与 model_per_owner: gpt6；你没有本机，凡要跑命令的事一律登记"待本地"，你的验收结论最高只能是 PASS_PENDING_LOCAL。
```

## 12. Owner 补充说明登记处

（由 MYOS2-LEAD-002 会话回填 Owner 在对话中所说的话，逐字、标日期与序号；Owner 不必编辑本文件。与前文冲突时以补充为准并注明改了哪条。）

### 第 1 条 · 2026-09-07 · 模型界面显示

Owner 原话（逐字，含入口标记）：

> @GitHub 在网页端入口可见模型写的是newest gpt6，effort pro；在ios的app界面上看到的是6 pro

关联：§2.3、§3.8 与协议 v2 P13 的署名要求；本条补充启动回执的 STARTUP-Q1。网页端模型名、effort 与 iOS 显示名分别保留，不合成为自拟名称；原启动回执不改写。本条不修改开工条件，不构成“开工”指令。

### 第 2 条 · 2026-09-07 · 开工

Owner 原话（逐字，含入口标记）：

> @GitHub 开工

关联：满足 §2.5 的开工条件，按 §7 先进入阶段 0 接手定向；完成该阶段后仍按“每门停等 Owner 一字批示”停止。此条不替 Owner 回答十二条决策，不取消待本地边界，不授权合并任何 PR；不修改上述硬约束。

### 第 3 条 · 2026-09-07 · 沟通应围绕目标效果，尊重 Owner 的注意力限制

Owner 原话（逐字，含入口标记）：

> @GitHub 现在简单地做些约定.你在向我说明工作内容,工作结果,或者其他希望知悉我的内容是要用人类能看懂的方式组织语言,这里的人类能看懂不止是要求"说人话",最终要的是要考虑作为人类的我信息承载能力有限,不是你输出的每一句话我都会看(包括你写入仓库的内容,不只是在对话界面上输出的文字).我在数个月和AI模型合作的过程中已经确定了一项习惯:在默认情况下,我只关心我希望达成的效果,而不关心也不干涉你们AI怎么工作.如果你不太清楚我是什么意思,你可以参考一下Mnemosyne的相关行为约束的背景.

关联：细化 §9 与 §2.4 的沟通要求，并明确 §8 的完整记录不等于要求 Owner 全文阅读。不能把“技术进文件”理解成只要塞进仓库，就已向 Owner 说明或获得同意。

执行理解（LEAD-002 的复述，不是新增 Owner 原话）：默认围绕目标达成情况、剩余差距、重要风险及确需 Owner 取舍的事项汇报。在已有授权内，工作拆分、核查安排、记录组织等由 AI 负责，不把内部流程选择当成 Owner 的日常管理任务；必须请 Owner 决定时，先说明对结果的影响并给出建议，而不是只摆流程术语。

聊天、仓库文档及 PR 的面向 Owner 入口都应让关键结论先出现，必要细节分层保留供追溯与接手。不能假定 Owner 会读完每句话，不能把“已输出／已入库”视为“已知悉／已同意”；影响目标或决定的重要失败、限制和不确定性仍须直接说明，不得以精简为由隐藏。

本条是沟通约定，不是对既有权限边界的逐项解除；本轮只登记补充，不据此启动第二波评审、合并 PR 或执行本地命令。

### 第 4 条 · 2026-09-07 · Mnemosyne 仓库与行为约束借用来源

Owner 原话（逐字，含入口标记）：

> @GitHub 刚刚我让你参考Mnemosyne的说明,我需要说清楚,这是一个我建立的AI Agent项目,它的相关内容都在名叫Mnemosyne的仓库里,地址是git@github.com:08822407d/Mnemosyne.git,该仓库对本账号开放了较高的访问权限,因此如果你不确定它的内容的话可以自行访问相关文件看看.它当中还有许多行为规范(在该仓库里应该叫做"Mnemosyne约束指导")可供本项目的各agent对话/任务借用.

关联：补充第 3 条的背景出处与读取许可；明确 Mnemosyne 指 Owner 建立的 `08822407d/Mnemosyne` 项目。本轨道可以自行按需读取有关行为约束，不需要 Owner 搬运文件或重复说明。没有获得对 Mnemosyne 的写入、任务接管或操作授权；MyOS2 的既有硬约束不因连接器权限较高而改变。

本轮读取发现（LEAD-002 记录，不是新增 Owner 原话）：已通过连接器读取 Mnemosyne 的 master 分支文件；“加载 MNEMOSYNE 约束指导”的实际入口是 [commands/load-mnemosyne-guidance.md](https://github.com/08822407d/Mnemosyne/blob/master/commands/load-mnemosyne-guidance.md)。它要求保持当前对话任务主线，借用行为约束不等于导入该项目的任务或权限。本轮是针对性参考，不宣称已完成整套指导加载。

对 MyOS2 的借用理解：AI 在已有授权内承担信息筛选、工作组织和内容核查责任；Owner 合并 PR 不构成全文阅读、技术正确或测试通过的证明。给 Owner 的当前操作应显眼且与 AI 内部安排分开；输出和入库不等于告知或同意。第 3 条明确的注意力限制同样适用于仓库文档，因此不能只把大段流程搬进文件，就要求 Owner 自行找要点。仍需本地执行的核对如实登记“待本地”，不能为了减轻 Owner 负担而声称已做。

<details>
<summary>已读来源与借用边界（供后续 agent 按需追溯）</summary>

以下均为 `08822407d/Mnemosyne` 的 master 分支；未转抄原文件的完整提交标识或旧运行结论。

| 来源 | 本轮实际范围与用途 |
|---|---|
| [README.md](https://github.com/08822407d/Mnemosyne/blob/master/README.md) | 全文；确认项目定位与指导入口，不把列出的活动路线当作 MyOS2 任务。 |
| [MNEMOSYNE-AI-START-HERE.md](https://github.com/08822407d/Mnemosyne/blob/master/notes/ai-onboarding/MNEMOSYNE-AI-START-HERE.md) | 全文；识别只读参考、任务接管与写入的区别。 |
| [load-mnemosyne-guidance.md](https://github.com/08822407d/Mnemosyne/blob/master/commands/load-mnemosyne-guidance.md) | 全文；确认命令别名、分层入口及保留当前主线的边界。 |
| [user-operation-next-step-capability-and-intent-guard.md](https://github.com/08822407d/Mnemosyne/blob/master/current/user-operation-next-step-capability-and-intent-guard.md) | §1、§2 全部及 §3.1 的前部；只借用操作显眼、结果分层与问题须有上下文的原则，不申报全文。 |
| [agent-product-ready-pr-and-frontier-efficiency-guard.md](https://github.com/08822407d/Mnemosyne/blob/master/current/agent-product-ready-pr-and-frontier-efficiency-guard.md) | 文件头及 §1 至 §4；用于理解 Owner 不是逐行审阅者、Agent 承担审查责任、实际使用反馈的重要性；未读后续节，不整体移植其 Ready/Draft 等程序规则。 |
| [02-owner-correction-dual-channel-rules.md](https://github.com/08822407d/Mnemosyne/blob/master/notes/cross-model-review-results/FABLE5-REDESIGN-001/09-continuation/02-owner-correction-dual-channel-rules.md) | 全文；为理解本次沟通纠正而定向打开的历史材料。原件自称跨会话转达，不是 Owner 逐字原话；不把其本地执行记录当作本轮事实。 |

本轮没有读取 `current/human-approved-spec.md`、全部 guard 或其他项目的运行材料，不宣称完整加载、全面评审或已向其他会话传播这些约束。这里只提供已读来源与当前借用理解；后续 agent 仍需按自己的任务与适用范围读取。MyOS2 的直接指令及本工作令继续控制本轨道；本轮不改公共公约、任务书或其他轨道，不越过当前等待中的阶段门，不在 Mnemosyne 写入。

</details>

### 第 5 条 · 2026-09-07 · 继续推进工作

Owner 原话（逐字，含入口标记）：

> @GitHub 你继续推进工作

关联：在阶段 0 已完成、并收到第 3、4 条沟通补充的上下文中，这是继续主线工作的指令，不是再次等待最初的“开工”。本轨道进入 §7 的阶段 2，先查找实际回收件，再按 §5、§6 推进已授权的可读核查和记录；不要求 Owner 为 AI 内部工作安排重复选择流程。

执行理解（LEAD-002 的解释，不是新增 Owner 原话）：核查结果、临时消费标记与本地最终验收分开记录；不把前任的临时“未编造”假定变成核实结论，也不宣告其本地安排已取消。缺少交付正文时如实登记等待材料，不用旧成果或任务启动提示词冒充第二波交付。取得材料即可在本阶段继续，不再次请求相同授权；阶段 3 及后续仍遵守原有阶段边界。

本条不授权合并 PR、修改内核、执行本地命令、代答 Owner 的十二条业务决策或写入 Mnemosyne。当前状态由后续检查点与新版门台账接续，旧阶段 0 等待记录作为历史保留。

### 第 6 条 · 2026-09-07 · 尝试同一 ChatGPT Project 内的研究对话读取

Owner 原话（逐字，含入口标记）：

> @GitHub 新一轮的深度研究对话都在本对话所属chatgpt 的project中，你先尝试一下看看能不能读到，这也是在mnemosyne建设过程中一直拖延没有进行明确的chatgpt的网页端和ios版app端的可能存在的能力

关联：明确第二波研究对话位于本 Project，要求先实际尝试跨对话读取，而不是直接要求 Owner 导出或搬运报告。它补充第 5 条的成果获取路径，不改变研究证据、本地执行、阶段或仓库写入边界。

执行理解与本轮观察（LEAD-002 记录，不是新增 Owner 原话）：本轮可见项目对话标题与截断内容，四次历史对话检索取得部分目标消息，但未取到任何完整第二波报告或可用报告附件入口。结论限定为“部分上下文可见，完整报告回收尚未成功”，不等于“完全不能跨对话读取”，也不能写成“可以自动取回全部成果”。网页端与 iOS 未做独立对照，不归因于客户端差异。

详细尝试及未完成项见 `checkpoints/2026-09-07-project-chat-read-probe-01.md`。该记录供 MyOS2 续接及 Mnemosyne 后续能力研究参考；本轮未写入 Mnemosyne、未向其他研究对话发送消息、未安装新插件或修改项目设置，没有重跑研究或把片段当作交付。

### 第 7 条 · 2026-09-07 · 九份研究附件与模型归属

Owner 原话（逐字，含入口标记）：

> @GitHub 这九个附件是第二轮深度研究的研究结论,它们都是以gpt6 pro模型执行的,你可以开始分析了.

关联：确认本批九附件的来源与分析授权，继续 §5、§6 的阶段 2 回收评审；本批任务为 002R、003R、004R、005R、007R、008R、009R、010、011，001R 不在本批。Owner 模型告知记录为 model_per_owner: gpt6，并另保留原话 gpt6 pro；各原件自报的 produced_by 不覆盖、不据此推测后端。

本轮观察与处置（LEAD-002 记录，不是新增 Owner 原话）：九附件均只有各自 MANIFEST，列出的其他 49 文件未随附；008R 的清单中另含八组候选源码引文。当前交付退回补交，不判定全部研究错误或正文在原对话不存在。评审见 WAVE-2-REVIEW.md 与各任务新建的 GATE-REPORT-by-LEAD-002.md；最新接收状态见 checkpoints/2026-09-07-wave2-attachment-review-01.md。原附件未改，逐字节入库及哈希待本地；不以重录文本冒充原件，不自动重跑九项研究，不改变本地、合并或后续阶段边界。

### 第 8 条 · 2026-09-07 · 课题合集与下一步综合分析

Owner 原话（逐字，含入口标记）：

> @GitHub 这个附件是生成9份研究课题的claude code整理出来的全部研究课题内容,据它说还包含相关的背景,你现在可以综合分析后决定下一步内容了

关联：授权将本轮课题合集与已收九附件结合分析，决定阶段 2 的恢复工作；不把课题原文当作新增研究结果。合集实际含十份题目及发射块，001R 仍不是本批已收成果。

本轮结论与边界（LEAD-002 的解释，不是新增 Owner 原话）：先修复共同交付设计及已查明的输入/计数矛盾，再优先取回已有正文，只补真正缺少的研究；不重跑九项。详见 `03-wave2-delivery-recovery-decision.md`。该文件提出 P12 等交付条款及已列明规则矛盾的修订，但依 §3.7 尚未生效；本轮不改协议、公约或任务书。原研究材料、旧评审和前任文件保留，正文到达后的既有分析授权仍有效，不因此等待重复开工。

### 第 9 条 · 2026-09-24 · 按适用范围加载指导、命名及自动推进

Owner 原话（逐字，含入口标记）：

> @GitHub 加载Mnemosyne约束指导，但本对话不是Mnemsoyne自身建设对话，因此你注意不要严格遵守那些仅适用于于Mnemsoyne的部分。 然后你按照Mnemosyne中记录的“对话/任务命名规则”为本对话赋一个名称。然后你尽可能自动推进本对话当前工作（尽可能指的是在可以得到正确结果的前提下尽可能多做工作）。

关联：本条明确加载适用于目标项目的通用行为指导，排除 Mnemosyne 自身建设、维护、部署和任务权限。登记显示名 `MYOS2-A-C02 内核分析主线`，原任务号 `MYOS2-LEAD-002`、既有路径与主线分支不变；依据与读取范围见 `04-guidance-and-conversation-name.md`。

执行理解（LEAD-002 的说明，不是新增 Owner 原话）：在已有阶段 2 权限内自动推进可读证据核查和结果写入，不把反复催取旧正文或完善规则作为所有工作的前置。本轮形成新的 T0 逐项证据报告和机器记录；新工作按实际作者、日期及未完成范围登记，不冒称原 007R 研究恢复或整任务验收。协议实质修订、阶段 3 正式综合、内核修改、本地命令、合并 PR 和跨仓写入等明确边界没有被本条逐项解除。

### 第 10 条 · 2026-11-23 · 主线设计批次提醒与Chat模型版本

Owner 原话（逐字，含入口标记）：

> @GitHub 那么你增加一条本系列主线工作的规则：承担批次工作验收和设计的主线对话系列每当设计工作数量分别到12批次和15批次时在回复开头明显提示已达到xx批次，以提醒我当前上下文可能快要耗尽。此外更新一下可用模型版本：chat中非pro模型目前已经可以使用gpt-6.2 sol，但pro模型仍然只可用gpt-6 astra

关联：本条自本轮起持续生效，补充110、124及28号；具体计数、12/15批次首段提醒、接续与模型更新规则详见 [193号主线对话上下文提醒与模型版本续记](193-mainline-context-thresholds-and-model-availability.md)。后续每次主线交接必须将该续记列入固定必读清单和接收启动词，独立读取；新主线独立计数，旧主线设计的继承批次不计。当前C09计数10（131–140），若连续推进，142/145分别触发；不得将提醒作为真实上下文容量测量或自动移交。次一档Chat模型可用版本按Owner本日告知更新为GPT-6.2 Sol，Pro仍为GPT-6 Astra；不认证实际后台，不自动切换，不修改历史模型署名和已发布合同。阶段2、既有权限和运行禁令均不变。

### 第 11 条 · 2026-11-24 · C09不可用后的恢复接续、更新规范与一键复制回传

Owner 原话（逐字，含入口标记）：

> [$github](app://connector_76869538009648d5b282a4bb21c3d157)  本项目下另一个对话“MYOS2-A-C09 内核分析主线续建”由于我的疏忽没有及时做新老对话交接，现在已经无法再工作了。我把整个对话导出成文件发给你，你先了解一下它的工作内容和进展，注意不要假设它最后一次回复中相关的工作已经完成。你可以从对话开头看到有一些关于“加载和遵守某些行为规范”的要求，你继承这些要求，然后从Meta-Agent项目中读取最新版本agent行为规范覆盖旧版并遵守，此外我在旧对话中口头描述了一些简化我手工操作的临时规范你也可以从中找到并采用，以后这些口述规范在新老对话交接时传递给新对话。你同时还要依据Mnemosyne中设计的现行暂定AI对话命名规则为自己起名。此外你再追加一条规则，以后给工作对话设计工作时，要求它在完成工作给出回复的时候，把需要我转发给你的内容用特殊排版包起来，就像截图里你发布任务的内容这种特殊排版，有一个复制按钮，这样便于我每次反馈给你，只需要点一次复制而不是自己反复阅读它的回复以确定其中哪些要转发给你。

关联：Owner明确说明原C09已无法工作，并将其完整导出交给本对话接续；按182交接启动词的旧方不可用例外，记录Owner指派下的恢复接管，不要求旧C09补签，不伪造旧方确认。登记后继显示名为MYOS2-A-C10 内核分析主线续建，原任务号MYOS2-LEAD-002不变。具体适用范围、Meta-Agent现行规范换版、继承的口述约定、一键复制回传及未来交接必读要求见[194号](194-owner-continuity-and-copyable-return.md)，实际工作断点见[本轮恢复检查点](checkpoints/2026-11-24-c10-recovery-ready-140-pending-review.md)。

本条授权范围为本轮恢复核查与规则落地；193号最后一次发布和140实际交付均须按远端证据确认，不能继承旧回复的完成声称。新回传排版不追溯退回已交140，不据此重跑或修改原件；恢复核查不替代140的Pro独立验收。原九份项目约束及110/124/193继续适用，194追加进入今后交接清单。阶段2、单写者、原lead/PR16和原执行分支/Draft PR17、运行禁令及既有授权边界不变。
### 第 12 条 · 2026-11-24 · C09a不可用后改派第141批到新执行对话

Owner原话（逐字，含入口标记）：

> [$github](app://connector_76869538009648d5b282a4bb21c3d157) 很不巧C09a对话上下文也耗尽了，现在你得修改一下第141批任务书以使它可以在新开对话中开展

关联：本条明确授权主线修改尚无仓库交付的第141批执行安排，并代备新对话接收材料。按当前C10主线派生名登记「MYOS2-A-C10a 代码分析执行」，分配新身份MYOS2-LEAD-002-CHAT-EXEC-22；执行轨道任务号、原分支及Draft PR17保持。Owner转发本次[196接收启动词](196-executor-continuation/01-MYOS2-A-C10a-receiver-startup-prompt.md)即授权新方在一次发令中接收、刷新指导、完成G00并执行[修订195号合同](195-user-exec-auxv-payload-contract.md)。旧C09a的141指派被替换，不要求旧方补签，不冒称新方已接收。

本条仅调整141的执行席位和新对话启动要求，技术共同模型、A/B/C、六件范围、静态证据门与禁令不变；原195固定版、140成果与独审、旧正式评论均保留。当前C10已正式设计141共1批，本次换发不重复计数。新执行对话须独立全文读取原九份约束及110/124/193/194，采用194指定的Meta-Agent有效通用规范，按Mnemosyne规则命名，并用一个原生可复制块集中回传。实际接收和141交付仍待新方发生；旧方未公开工作未知。范围、远端基点和接收步骤见[196恢复交接包](196-executor-continuation/00-C09a-to-C10a-recovery-package.md)。

### 第 13 条 · 2026-11-24 · 仓库传正文，双向聊天只给简短取件通知

Owner本轮原话节录（逐字正文，省去外围加粗；完整142作者转发材料不重复入此规则记录）：

> 请MYOS2-A-C10使用Pro独立验收第142批及R141-01补正，并同轮完成后继工作包安排与发布。此外你注意一下，最近你接手旧对话的工作后我发现你给出的需要我转发给承担分析工作的对话（目前是C10a）的工作内容过于冗长，且C10a完成工作后生成的要我转发给你的内容也过于冗长，你应该已经知道了我为多对话协作规定了一种简洁的通信方式，就是主要内容都通过github仓库传递，仅在对话界面上给出必要的文字，内容是告诉相关对话如何取得它要传递的信息，这样方便我手动转发且能保证对话界面简短整洁，你务必要遵守这个规范，并且要让承担工作的对话也遵守。

关联：本条确认142及R141-01独审与同轮后继发布，并明确纠正主线启动词和执行回件两边的冗长问题。按[198号](198-repository-first-compact-relay.md)，完整任务、证据和状态保留GitHub，聊天使用一个简短原生复制块，给接收对象/批次、真实取件入口、必要状态及下一步；当前及后继主线/执行对话均继承。194的完整字段要求改由链接中的正式材料承载，旧文件不覆盖，不因新排版要求退回既有142。已有授权内直接落实，无另一次规则通知或开工确认；阶段2、原分支/PR及运行禁令不变。

### 第 14 条 · 2026-11-24 · C10a不可用后的执行恢复与实际批号定位

Owner原话（逐字，含入口标记）：

> [$github](app://connector_76869538009648d5b282a4bb21c3d157) C10a对话上下文耗尽，第144批次任务执行失败，你将任务书修改一下以使它可以在新开对话中正确执行。

关联：Owner明确说明C10a上下文耗尽，并授权主线修改任务书以便新对话执行。上文“第144批次任务执行失败”原话保留。以下断点定位是C10依据远端证据作出的执行解释，不冒称Owner另行更正了批号：144已有固定六件af3fde16ba9b及[正式作者#7130505162](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7130505162)，[主线#7131554504](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7131554504)已裁定合读补注后PASS_PENDING_LOCAL并发布145；本轮完整远端核查未见145成果或正式作者评论。因此按已授权的恢复目标接续尚待执行的145，不撤销144、不重复旧分析，也不将旧方未公开工作写成空白或已完成。

本轮登记新执行对话「MYOS2-A-C10b 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-23，原任务号MYOS2-LEAD-002-CORE-CHECK-01、原执行分支及Draft PR17保持；旧C10a/EXEC-22的145执行指派被本次改派替换。Owner将本次正式改派评论转入新对话，即授权新方按[202完整启动词](202-executor-continuation/01-MYOS2-A-C10b-receiver-startup-prompt.md)、[恢复包](202-executor-continuation/00-C10a-to-C10b-recovery-package.md)与[修订201合同](201-user-malloc-slot-contract.md)连续完成实际接收、独立加载规范、fresh G00、145分析、六件交付、唯一作者评论、实际G04及停写；不要求不可用旧方补签，不另等“开工”，不冒称新方已经接收。

新方独立全文读取十四份项目规则（原十三份加198），Meta-Agent当前已采用规范及同版本共用全文；Mnemosyne仅按既定任务局部接收格式与命名使用。结果先行、人工动作集中、授权内连续推进、问题先入库、次一档GPT-6.2 Sol及Owner可用Extra/高推理强度执行、Pro独审与同轮后继、63安全重试和198仓库正文/双向短复制块要求，全部传入新对话及以后交接。144原件合读主线补注、所有历史裁定与D00空状态保持；201技术共同前提、A8/B5/C4十七组及六件范围不变。C10已设计141–145共5批，本次改派不加数、不重置，12/15未到达。阶段2、旧件冻结、原分支/PR及运行禁令继续适用。

### 第 15 条 · 2026-11-24 · 第145批验收前核对C10设计批数及本轮交接条件

Owner本轮追加原话节录（逐字；此前相同145作者回执不重复登记）：

> 请C10使用Pro独立验收第145批，并在同一轮完成后继工作包的设计与发布。此外你看一下本对话发布了多少批次工作，如果超过12次那你验收完第145批次后不要设计下一批而是做新老对话交接

关联：本轮先核C10已正式设计并发布的不同批次，再决定145验收后的工作。按193号口径，首次发布141、142、143、144、145各计一次，共5批；141与145的执行改派、规则记录和验收不重复计数。固定201及202恢复包均记5，PR17相应首次发布回执逐项可查。5未超过12，因此本轮不触发Owner指定的“验收145后停止设计并交接”分支，继续同轮发布146；若正式发布成功，累计为6。

本条逐字保留“超过12次”，不替换成“达到12次”；它是Owner对本轮后续选择的明确条件。原193号在累计12/15时的醒目提醒、后续交接传递及新主线独立计数规则继续有效。完整验收与派发记录见[145独审](reviews/CORE-USER-MALLOC-SLOT-145-review.md)、[203号146合同](203-user-malloc-colormap-contract.md)及[本轮检查点](checkpoints/2026-11-24-malloc145-reviewed-colormap146.md)。本条不改变阶段2、原分支/PR、旧件冻结、运行或合并边界。

### 第 16 条 · 2026-11-25 · C10b不可用后改派第149批到新执行对话

Owner原话（逐字，含入口标记）：

> [$github](app://connector_76869538009648d5b282a4bb21c3d157) C10b对话上下文耗尽,第149批未能成功执行

关联与执行解释（C10记录，不是新增Owner原话）：本轮报告旧C10b不可用与149失败，按此前第12/14条同类执行恢复约定及当前请求，由主线核真实远端断点并代备新对话。直接exec仍d2c99a1f285b，未见149目录或正式作者回执；148固定六件与原独审保持。旧方未公开工作UNKNOWN，不把此前回复或准备记录当交付完成，也不要求不可用旧方补签。

本次在MyOS2本地登记「MYOS2-A-C10c 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-24，替换旧C10b/EXEC-23的149执行指派；主线仍C10，canonical任务号、原执行分支及Draft PR17不变。名称按Mnemosyne父名派生规则，身份另依已查远端占用分配，不声称穷尽私有聊天或已操作侧栏。Owner转发本次正式改派入口后，新方按[207完整启动词](207-executor-continuation/01-MYOS2-A-C10c-receiver-startup-prompt.md)、[恢复包](207-executor-continuation/00-C10b-to-C10c-recovery-package.md)及[修订206](206-user-malloc-refill-contract.md)连续完成独立接收、规范刷新、fresh G00、149执行、自检、六件交付、唯一作者评论、实际G04和停写，不另等开工。新方实际接收/交付尚NOT_OBSERVED。

新方独立全文读十四份项目规则、Meta-Agent当前有效规范及同版十五条共用全文，Mnemosyne按任务局部接收与命名使用；不继承旧方或主线的“已读”，不导入跨项目业务/写权。次一档GPT-6.2 Sol及Owner可用Extra/高推理强度执行，交C10 Pro独审与同轮后继。结果先行、人工动作集中、问题先入库、已有授权内连续推进、63安全重试、193计数、194一键回传和198仓库正文/双向短入口均随新方及未来交接继承。

原206的共同前提、A4/B3/C3、两辅助布局、固定来源/强制证据、六件与验收段逐字保持；D00为空，不新增或重做技术专题。148 PASS_PENDING_LOCAL及所有既有有效裁定/补正关闭保持。C10已设计141–149共9批，本次改派不加数、不重置，12/15提醒未到；阶段2、原分支/PR、旧件冻结及运行禁令不变。真实断点、占用核查及发布恢复门见[本轮检查点](checkpoints/2026-11-25-c10b-to-c10c-recovery-refill149.md)。


### 第 17 条 · 2026-11-26 · C10不可用后恢复接续与提醒阈值调整

Owner当前原话节录（逐字；完整导出保留于本轮附件，不公开整份对话）：

> 此外你将旧对话中要求的任务批次数量提醒的“12；15”次改成“8；10”次。C10c对话完成了第150批次任务，但旧对话C10因为上下文耗尽没有成功验收，你确认交接完成后我会将它的总结重新发给你进行验收和新批次设计。

本轮按Owner明确指定恢复主线；前段C09称呼按实际C10导出和后段指令定位，不改Owner原话。登记新主线MYOS2-A-C11 内核分析主线续建，原任务号、分支/PR及C10c/EXEC-24保持。C10实际已发表150独审、149补正关闭与151发令（#7180585940，固定855e990bc80d），但最后回复、完整发表后G04未证；150技术独审和后继处理留Owner转交作者摘要之后，不重复发布既有151。C10历史设计141–151共11批；C11从0起，按193计数定义，仅将当前及后继提醒数字改为8和10，各自达到时在回复开头醒目提示；不自动停工或移权。具体规范刷新、接收核查、未来交接必读与口述协作约定见[210号恢复续记](210-mainline-c11-recovery-and-context-thresholds.md)。198双向短复制块优先于194旧长格式。阶段2及所有写区、验收、运行禁令不变；本轮仅恢复接续与规则登记，不开展技术验收或下发新任务。


### 第 18 条 · 2026-11-26 · C10c不可用后的实际151核收与新执行者接续

Owner本轮原话正文逐字（外围入口标记略）：

> 突发状况，C10c对话上下文耗尽，第151批任务执行失败

关联与主线执行解释：Owner报告旧C10c不可用，依第12/14/16条同类恢复约定及当前请求恢复执行。实际远端已存在151提交07d636217117的完整六件和原作者#7184689930，其发表时G04=PENDING_POST_COMMENT；本轮不把“执行失败”推定为六件未提交，也不修改Owner原话或认证旧方私有发表后终检。C11实际独立验收151，在R151-01直接助手摘要省项的有界主线合读补注下PASS_PENDING_LOCAL；完整源码窗、模型、读写和原作者记录保持。主线重建当前远端发布核验，旧C10c完整G04及STOP_WRITING历史仍UNKNOWN。

本轮登记新执行对话「MYOS2-A-C11a 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-25，原执行任务号、claude/dazzling-cori-q0dnyt及Draft PR17保持，主线仍C11。151原作者归EXEC-24；新方接同轮首次发布的152，不重做/改署151。Owner将正式恢复入口转入新对话，即授权按[212完整启动词](212-executor-continuation/01-MYOS2-A-C11a-receiver-startup-prompt.md)、[恢复包](212-executor-continuation/00-C10c-to-C11a-recovery-package.md)与[213号152合同](213-user-malloc-reinit-contract.md)连续完成独立接收、规范全文加载、fresh G00、152六件、自检、唯一作者评论、实际G04及停写，不另等开工或旧方补签。新方实际接收/启动尚NOT_OBSERVED。

新方独立全文读十五项目规则（原十四加210）、MA当前有效采用/全文及同版十五条共用全文，Mnemosyne仅任务局部接收/命名；不继承旧方或主线已读。GPT-6.2 Sol＋Extra／高推理执行，交C11 Pro独审与同轮后继；实际后台/effort只按可核状态。结果先行、人工动作集中、授权内连续推进、普通问题先入库、63安全重试、198仓库正文/双向短复制块、210的8/10提醒及未来交接必传继续适用。152使用共享基态/有序差量减少重复，不降低证据或独立验收门。

151裁定见[独审](reviews/CORE-USER-MALLOC-STATE-CONSUMPTION-151-review.md)，D00为空，150及149既有补正/合读链和旧RETURN历史保持。本轮成功首次正式发布152后C11设计计数0→1，接收恢复及151验收本身不计新批，C10历史11保持，8/10未到。完整边界与实际断点见[检查点](checkpoints/2026-11-26-c10c-to-c11a-state151-reviewed-reinit152.md)。阶段2、单写者、原分支/PR、旧件冻结与源码/运行/合并禁令不变。


### 第19条 · 2026-11-26 · C11a完成154后上下文耗尽，新执行席接续155

Owner原话（仅规范消息转义与换行）：

> 转发给 MYOS2-A-C11｜第154批交付回执（C11a／EXEC-25）
> 七个场景、六件正式交付完成，唯一提交 `b57bd74931dc`，D00=[]，P6=191/191/0。
> 实际G04=PASS，READY_FOR_MAINLINE_REVIEW，STOP_WRITING；旧成果保持不变。
> 完整本地P9未执行，实际模型及推理档位未独立认证，真实运行与映射效果未证。
> 正式作者回执：https://github.com/08822407d/MyOS2/pull/17#issuecomment-7192993361
> 请C11使用Pro独立验收并同轮安排后继；本执行对话未进入155。此外请注意C11a对话刚好耗尽上下文无法再继续工作了。

主线解释与原话分列：154已在b57bd74931dc及作者7192993361完整公开，C11本轮独立核收PASS_PENDING_LOCAL、D00=[]；最新耗尽事实针对后继可用性，不把旧定性容量判断倒判为虚假、不撤销既有154或要求旧方补签。本轮由C11代备新执行席「MYOS2-A-C11b 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-26，接同轮首次发布的155；C11主线、原执行任务号、claude/dazzling-cori-q0dnyt和Draft PR17保持。旧C11a的152–154及更早各席归属、原件、评论与未证历史不改。

Owner将本轮正式入口转入新C11b，即授权按[216恢复包](216-executor-continuation/00-C11a-to-C11b-recovery-package.md)、[完整启动词](216-executor-continuation/01-MYOS2-A-C11b-receiver-startup-prompt.md)及[217号155合同](217-user-rw-position-consumption-contract.md)连续完成独立接收、完整规范加载、fresh G00、155六件、自检、唯一作者回执、真实G04后STOP_WRITING，交C11 Pro独审并同轮后继，不另等开工、不进入156。新方实际创建/接收/启动尚NOT_OBSERVED；只作MyOS2任务局部登记，未操作聊天UI或写外仓。

新席使用次一档GPT-6.2 Sol＋Extra／高推理；实际客户端/后台/effort按可核情况记账，未知不冒签。必须自己全文读十五项目规则、Meta-Agent有效采用及同版共用十五条、Mnemosyne任务局部命名/接收依据，分别留接收与当前刷新完成记录；不继承旧C11a或C11的已读。结果先行、问题先入库、已有授权连续推进、63先核效果再限次重试、198仓库正文/双向短入口、210的8/10提醒及未来交接必读持续适用。C11成功首次发布155后计4，恢复改派/154验收不另计，C10历史11保留；阶段2、旧件冻结、写区和运行禁令不变。


### 第20条 · 2026-11-27 · C11b上下文耗尽后改派原第158批到新C11c

Owner本轮原话正文逐字（外围GitHub入口标记略）：

> C11b对话上下文耗尽，执行第158批次任务失败

关联与主线执行解释：按第12/14/16条既有同类恢复约定及本轮请求，C11先核实际远端。当前exec仍abbf15de6fbb，PR17完整310条评论，完整执行树2667项；未见158结果目录或任意作者158正式回执。157已交付且原独审PASS_PENDING_LOCAL，R155/R152既有闭合与历史未证保持。故继续原158，不跳159；旧方未公开工作UNKNOWN，不要求不可用C11b补签，不把其早先容量判断当后继可用保证。

本次由主线代备「MYOS2-A-C11c 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-27，替换C11b/EXEC-26对158的执行指派。C11主线、执行任务MYOS2-LEAD-002-CORE-CHECK-01、原claude/dazzling-cori-q0dnyt及Draft PR17保持；旧EXEC-26的155–157及更早作者归属、成果和评论不动。依Mnemosyne父名派生规则登记C11c，canonical身份按所查公开记录顺延，不声称穷尽私有聊天或已操作UI。

Owner把本轮正式改派入口转入新C11c后，新方按[221恢复包](221-executor-continuation/00-C11b-to-C11c-recovery-package.md)、[完整启动词](221-executor-continuation/01-MYOS2-A-C11c-receiver-startup-prompt.md)及[修订220](220-user-libc-format-capacity-contract.md)连续完成实际接收、规范独立全文加载、fresh G00、原158四场景十二行六件、自检、唯一作者评论和实际G04，通过后STOP_WRITING，交C11 Pro独审与同轮后继，不另等开工、不进入159。新方实际创建、接收和执行尚NOT_OBSERVED。

新席使用次一档GPT-6.2 Sol＋Extra／高推理；实际客户端/后台/effort只据可核事实，未知不冒签。自己完整读十五项目规则、MA有效采用/全文及同版十五条共用全文，Mne仅任务局部接收/命名；接收和刷新分列，真实读完才签完成，不继承C11b或C11的已读。结果先行、人工动作集中、授权内连续推进、普通问题先入库、63先核效果再限次重试、198仓库正文/双向短入口、210的8/10提醒及未来交接必读全部继承。

220原技术§1–8逐字保持，D00=[]；本次只修订身份和接收/发表治理，新增221恢复两件及[恢复检查点](checkpoints/2026-11-27-c11b-to-c11c-recovery-format158.md)。原158首次TASK_RELEASE与所有旧评论不重发、不改写，只追加EXECUTOR_REASSIGNED和OWNER_DIRECTED_RECOVERY_PREPARED。C11已设计152–158共7批，本次7→7，8/10未达，C10历史11不变；阶段2、旧件冻结、原分支/PR及源码/运行/合并禁令保持。


### 第21条 · 2026-11-27 · C11耗尽后由Owner指派C12恢复主线，159待独审

Owner本轮原话正文逐字（外围GitHub入口标记略）：

> 本项目下另一个对话“MYOS2-A-C11 内核分析主线续建”由于我的疏忽没有及时做新老对话交接，现在已经无法再工作了。我把整个对话导出成文件发给你，你先了解一下它的工作内容和进展，注意不要假设它最后一次回复中相关的工作已经完成。你可以从对话开头看到有一些关于“加载和遵守某些行为规范”的要求，你继承这些要求，然后从Meta-Agent项目中读取最新版本agent行为规范覆盖旧版并遵守，此外我在旧对话中口头描述了一些简化我手工操作的临时规范你也可以从中找到并采用，以后这些口述规范在新老对话交接时传递给新对话。你同时还要依据Mnemosyne中设计的现行暂定AI对话命名规则为自己起名。C11c对话完成了第159批次任务，但旧对话C11因为上下文耗尽没有成功验收，你确认交接完成后我会将它的总结重新发给你进行验收和新批次设计。

主线解释与原话分列：已读导出并独立核当前仓库，采用「MYOS2-A-C12 内核分析主线续建」，canonical主线MYOS2-LEAD-002及原lead/PR16保持；执行席仍MYOS2-A-C11c／MYOS2-LEAD-002-CHAT-EXEC-27、任务MYOS2-LEAD-002-CORE-CHECK-01、原执行分支及Draft PR17。此次是Owner指定恢复，非旧C11成功交接，不为主线改名另建执行席。

实际断点：lead a8e6ab70852e已有158独审及159发令；exec ff7c39dea3dd及作者7212991140已公开159六件，主线159独审标记为0，160未发布。158既有PASS_PENDING_LOCAL及R158-01合读补注闭合照旧保留。C11末尾准备验收/设计的表述不能当作完成，作者回传实际G04也不代签C12独立核验。按Owner次序，本轮仅接任和规范刷新，等待其下一条重新转159总结后，由C12使用Pro独审并同轮安排后继。

本轮新方本人独立全文读原十五份项目规则、MA入口/48采用/47 v1.4-r10.266及同版1.1-r9.260共用十五条，核建设分支最新状态未见已生效替代版；Mnemosyne仅借用命名与接收依据。保留结果先行、必要人工动作集中、普通问题先入库、授权内连续推进、63有限重试、198仓库完整内容/双向短入口、124整轮选模及210的8/10提醒。C11历史设计152–159共8保留，C12从0计；本次恢复不计新批。未来交接须显式引用[223恢复续记](223-mainline-c12-recovery-and-context-thresholds.md)及原必读链，并继续传递全部口述约定。阶段2、单写者、旧件冻结、源码/运行/合并边界不变；本轮仅追加本条和223，不改旧技术件或正式评论。


### 第22条 · 2026-11-29 · 160独审后由新C12a承担后继执行

Owner本轮指令末段逐字：

> 请使用Pro独立验收160及R159-01补正，并同轮安排后继。此外C11c对话已经耗尽上下文，下一批任务将在新开对话中开展

主线执行解释：C11c／EXEC-27已公开160提交80382a714198及作者7241284777；本轮C12独审160和R159-01补正，并为下一批新建执行席准备交接。旧C11c不可用为Owner报告，不要求旧方补签、不把未公开工作猜成已完成；160作者归属和全部原件保持。新显示名按当前C12派生为「MYOS2-A-C12a 代码分析执行」，canonical执行身份另顺延MYOS2-LEAD-002-CHAT-EXEC-28。

新方实际收到正式入口后，依同提交[225交接包](225-executor-continuation/00-C11c-to-C12a-handoff-package.md)、[完整启动词](225-executor-continuation/01-MYOS2-A-C12a-receiver-startup-prompt.md)、[226／161合同](226-user-libc-compare-read-order-contract.md)及[160主审](reviews/CORE-USER-LIBC-BOUNDED-STRING-OBJECT-GATES-160-review.md)，自己完整加载16份当前项目规则、MA有效主规范及同版十五共用全文、Mne任务局部接收/命名，完成fresh G00后连续执行161六件、唯一作者回执和实际G04，随后STOP_WRITING，回C12 Pro独审及同轮后继，不进入162。主线代备不等于旧方签认、新席已创建/接收/启动；本包不是独立业务授权源。

原主线MYOS2-LEAD-002、阶段2、任务MYOS2-LEAD-002-CORE-CHECK-01、原exec分支及Draft PR17保持；仅161新增六件和唯一作者评论，不继承旧席已读或外仓写权。次一档GPT-6.2 Sol＋Extra／高推理接收执行，无需Pro；后台未认证如实UNATTESTED，不重复索取已有许可。198仓库完整材料/一个短转发入口、18普通发现先入库、63先核效果再限次重试、210/223的8与10提醒及全部口述约定继续传递。C12首次发布161计1→2；交接本身不加数，C11历史8、C10历史11不变。


### 第23条 · 2026-11-29 · 163独审后由新C12b承担后继执行

Owner本轮验收请求与补充原话分别逐字：

> 请使用Pro独立验收163并同轮安排后继。

> 此外C12a对话上下文已耗尽无法继续工作，下一批任务将在新开对话中开展

主线执行解释：C12a／EXEC-28已公开163提交c6df323d38dc及作者7255106143；C12本轮独立验收163，并按Owner明确要求代备下一批的新执行对话。旧C12a不可继续为Owner报告，不要求旧方补签，不猜其未公开工作；161–163原作者归属及全部原件、旧评论和既有裁定保持。依Mne现行父名派生规则，下一席为「MYOS2-A-C12b 代码分析执行」，canonical执行身份顺延MYOS2-LEAD-002-CHAT-EXEC-29；主线仍MYOS2-A-C12／MYOS2-LEAD-002。

新席收到本轮正式入口后，依同提交[229交接包](229-executor-continuation/00-C12a-to-C12b-handoff-package.md)、[完整启动词](229-executor-continuation/01-MYOS2-A-C12b-receiver-startup-prompt.md)、[230／164合同](230-kernel-scanf-numeric-conversion-contract.md)、[163主审](reviews/CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163-review.md)及[检查点](checkpoints/2026-11-29-scanf163-reviewed-numeric164-c12b.md)，自己完整加载16份当前项目规则、MA有效主规范及同版十五共用全文、Mne任务局部接收/命名，分别记录真实接收和刷新完成；fresh G00后连续完成164三专题十五行六件、自检、唯一作者回执和实际G04，通过后STOP_WRITING，回C12 Pro独审及同轮后继，不另等开工、不进入165。主线代备不等于旧方签认或新席已创建/接收/启动。

阶段2、执行任务MYOS2-LEAD-002-CORE-CHECK-01、原claude/dazzling-cori-q0dnyt及Draft PR17保持；只新增164六件和唯一作者评论。新席使用GPT-6.2 Sol＋Extra／高推理，实际后台和effort未认证如实记录；不继承旧方的已读，不额外索取已有授权，不导入外仓业务或写权。163当前裁定与D00以同提交主审为准；R161-01/02文档闭合、R159及更早既有闭合不重开。

198仓库完整材料与双向单个短入口、18普通发现先入库、63先核实际效果再有限恢复、124选模、210/223的8与10提醒及全部口述约定继续传递。C12首次成功发布164计4→5（160–164）；交接、恢复和补正不另计，C11历史8、C10历史11保留。源码/旧件/旧评论冻结，原分支/PR、运行/合并/强推/删除/外仓写/付费边界不变；完整本地P9与真实运行未认证。


### 第24条 · 2026-11-30 · C12b耗尽后由新C12c继续原166

Owner本轮原话正文逐字（外围GitHub入口标记略）：

> C12b对话上下文又耗尽了，第166批任务执行失败

主线执行解释：先核实际远端。lead仍e725433a0aea，exec仍71004e96c406；完整执行树2723项、2319非tree及PR17全部327条评论中，未见166结果目录、六件或任意身份166正式作者回执。原165独审及R164-01/02文档闭合已经完成，166首次任务已发布；本次继续原166，不倒判165、不跳167、不把设计READY当作者成果。旧方未公开分析与草稿UNKNOWN，失败原因按Owner报告记上下文耗尽，不虚构技术RETURN或新D00，不要求不可用C12b补签。

依现行Mnemosyne父名派生规则，主线代备「MYOS2-A-C12c 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-30，替换C12b／EXEC-29对166的执行指派；旧EXEC-29的164、165作者归属、成果和评论保持。主线仍MYOS2-A-C12／MYOS2-LEAD-002，阶段2、执行任务MYOS2-LEAD-002-CORE-CHECK-01、原claude/dazzling-cori-q0dnyt及Draft PR17不变。公开已查范围无新身份与233占用；不声称穷尽私聊或已创建/命名聊天UI。

Owner把本次真实正式改派入口转入新对话后，新方按[233恢复包](233-executor-continuation/00-C12b-to-C12c-recovery-package.md)、[完整启动词](233-executor-continuation/01-MYOS2-A-C12c-receiver-startup-prompt.md)、[同提交修订232](232-kernel-bool-hex-conversion-contract.md)及[恢复检查点](checkpoints/2026-11-30-c12b-to-c12c-recovery-boolhex166.md)，连续完成真实接收、本人独立全文规范加载、fresh G00、原166三专题十六行六件、自检、唯一提交/作者回执及实际G04；通过后READY_FOR_MAINLINE_REVIEW、STOP_WRITING，回C12 Pro独审并同轮后继，不另等开工、不进入167。新方实际创建、接收、加载和执行尚NOT_OBSERVED，本包为非执行源交接材料。

新席使用次一档GPT-6.2 Sol＋Extra／高推理，接收与普通执行无需Pro。本人完整读现行16项目规则、MA有效采用/主规范及同版十五共用全文，Mne仅任务局部接收/命名；接收与刷新分列，实际读完才签完成，不继承旧席/主线/协作者已读。系统可见身份、实际后台和effort分列，未知UNATTESTED。当前胜任/容量作真实定性判断，不保证未来余量。

232技术§1–6原字节保持，D00=[]；本次只改当前身份、接收、发表与恢复治理，新增233两件及恢复检查点。原166首次TASK_RELEASE及旧评论保留，不重复发令，仅追加EXECUTOR_REASSIGNED和OWNER_DIRECTED_RECOVERY_PREPARED。C12已首次设计160–166共7批，本次7→7；首次发布167才到8提醒，10提醒继续有效，C11历史8、C10历史11保持。

继续传递结果先行、人工动作集中、18普通发现先入库、授权内连续完成、63先核效果再有限恢复、124选模、198仓库完整材料/双向单个短入口、210/223的8与10提醒。新席只获166六新增和唯一作者评论；源码/旧件/旧评论/主线/PR元数据冻结，原分支/PR、运行/合并/强推/删除/外仓写/新增付费边界不变。完整本地P9与真实运行未认证；未来交接须传递届时有效全文、真实断点/身份/计数及全部口述约定。


### 第25条 · 2026-11-30 · C12c耗尽后由新C12d接续167已发表成果

Owner本轮原话正文逐字（外围GitHub入口标记略）：

> C12c对话执行167批任务到一半报告上下文耗尽，因此执行失败了，你改一下任务书，我在新开对话中重新执行

主线实核断点：exec已为c524db90de89，唯一父d2d0132d9c9b，原167六件全部已发表，并有正式作者回执[7268668219](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7268668219)。lead仍a9a40938999d；331条评论中旧330条未变。旧发表快照为actual_G04=PENDING_POST_PUBLICATION、mainline_acceptance=PENDING；没有证据支持旧方实际G04已完成，也不能仅凭不回签的快照断言旧方没有检查过。私有未发表过程UNKNOWN。按实际远端恢复，不将已发表成果当作不存在或覆盖重交，不将上下文耗尽写成技术RETURN。

依Mnemosyne现行父名派生与独立canonical顺延，改派「MYOS2-A-C12d 代码分析执行」／MYOS2-LEAD-002-CHAT-EXEC-31接续；原167作者C12c／EXEC-30、唯一六件、FORMAL_DELIVERY、166及历史裁定保持。主线仍C12／MYOS2-LEAD-002，阶段2、原CORE-CHECK-01、原exec分支与Draft PR17不变。新方真实接收尚NOT_OBSERVED；本轮已查树/评论未见新身份或235占用，不声称已创建聊天或穷尽私聊。

Owner转入本次真实正式入口后，新方依[235恢复包](235-executor-continuation/00-C12c-to-C12d-recovery-package.md)、[完整启动词](235-executor-continuation/01-MYOS2-A-C12d-receiver-startup-prompt.md)、[修订234](234-kernel-hex-output-capacity-contract.md)及[检查点](checkpoints/2026-11-30-c12c-to-c12d-recovery-hexoutput167.md)连续完成本人接收/全文规范加载、fresh G00、旧六件完整性/逐窗证据/跨件结构核验、一份接续记录、一条接续回执和本轮实际G04；通过后STOP_WRITING，回C12 Pro对原167及接续记录独审并同轮后继，不另等开工、不进入168。此为有限收尾核验，次一档＋高推理足够（沿用Owner的GPT-6.2 Sol＋Extra选择；同档或更高且满足专项条件可继续），不是新席自签主线验收。

本次唯一新执行文件为`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-output-capacity-167-continuation-exec31/continuation-verification.md`。原234§1–6逐字保留，§6的六件定义属于已发表原作者成果；当前写动作以修订234§7–9的一件接续范围为准。新席复核原P6=46/46/0并另记实核结果，新件不复制正式短窗、其新P6=0/0/0；发现放接续记录候选区，主线待判，不自发R167编号或判闭。原作者回执两个链接含40位哈希的格式事实保留，追加短12等价入口，不改旧评论。

本会话初始Owner明确要求的原句节录为：“你继承这些要求，然后从Meta-Agent项目中读取最新版本agent行为规范覆盖旧版并遵守”。依此已有MyOS2授权，本轮全文核对MA在49号正式发布的共用1.1-r10.359及本项目规则后，将它作为当前C12主线和后续任务/接续的共用依据，覆盖旧共用1.1-r9.260；不是向Owner假托新增的一次版本点选。旧47/48建设守则与45归档对本MyOS2新席仅作历史来源；MA建设轨道自身的v1.4-r10.266原采用范围仍保持，不把其内部流程导入MyOS2。15条全文在590e4eb16508的84/07归档，正式发布49见建设016ab9422da4。逐项关系、权限边界与完整固定来源见235/检查点；既有项目16规则及Owner具体边界继续适用，不扩大外仓/付费/运行权，不追改旧作者规范声明。

新席必须本人全文读本次同提交16项目规则、现行MA正式发布说明/表面版/同版十五全文和模型登记；Mne只任务局部接收及命名，五profile保持项目/MA required、Mne guidance no、receive task_local_only、naming required。新会话不继承任何席位已读；加载、接收、发表、当前G04和主线验收分别据证记，不代签旧方。

C12首次成功设计160–167共8批，本次恢复8→8，8批提醒已经触发，10批提醒继续；C11历史8、C10历史11保持。继续传递18发现先入库、63先核实际效果再有限恢复、124选模、198仓库完整材料和双向一个3–6行短入口、210/223的8/10与所有口述约定。两PR正文容量余4/29字符，本轮正文逐字冻结；现行入口由新正式评论、00/234/235提供，不声称已更新PR顶部导航。源码/旧成果/旧评论冻结，禁止项目运行、合并、强推、删除、新分支/PR、外仓业务写和新增付费API；完整本地P9与真实运行NOT_RUN，后台/effort未认证。
