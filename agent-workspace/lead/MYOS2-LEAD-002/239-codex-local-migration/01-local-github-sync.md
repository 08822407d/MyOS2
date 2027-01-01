---
task_id: MYOS2-LEAD-002
track_id: MYOS2-LEAD-002
record_type: codex_local_github_sync_and_isolation_protocol
prepared_for: MYOS2-A-X14
receiver_canonical: MYOS2-LEAD-002
author_display_name: MYOS2-A-X14a
author_canonical: MYOS2-LEAD-002-CODEX-EXEC-33
reviewer_display_name: MYOS2-A-X14b
reviewer_canonical: MYOS2-LEAD-002-CODEX-REVIEW-169
produced_by: MYOS2-A-C13主线（内部辅助草拟后由主线阅读全文复核；系统显示GPT-6 Astra Pro）
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: agent/MYOS2-LEAD-002（分支名；以下数值仅为迁移发布前快照）
pre_migration_refs_short12:
  lead: 50367f15c3e1
  exec: 5d08046a99f2
  time: a039d9803ade
  master: e8e60cd19540
fixed_source_pin_short12: a039d9803ade
new_P6: 0/0/0
owner_local_execution: NOT_OBSERVED
status: HANDOFF_PROTOCOL_PENDING_LOCAL_RECEPTION
receipt_path: agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/receipts/01-X14-reception-and-sync.md
owner_decisions_requested_now: []
---

# Codex本地与GitHub同步、隔离及发表规则

**保留旧目录，另建独立clone，四条ref分别接收；Git文件与GitHub讨论分开同步。** 本文件是交接要求，不是Owner本机已经同步的证明。主线X14收到迁移入口后，在已有授权内完成实际接收，并连续推进R168-01补正及169，不再回Chat重复申请执行权限。

迁移只改变工作环境。阶段2、固定源码、原成果冻结、既有写区和独立验收要求保持；项目程序/脚本、预处理、编译、链接、Graphviz、QEMU、实机及真实I/O仍不在本次授权内。Git取证、同步及独立的静态文本核对不等于运行MyOS2。不得因具备本地环境就把P9或运行状态改为通过。

## 1. 分支、角色与历史快照

| 远端ref | 本地用途 | 写入边界 |
|---|---|---|
| refs/heads/master | 默认分支状态及金丝雀对照 | 只读，不推送 |
| refs/heads/time | 固定源码基线来源 | 只读，不推送，不自动升级a039d9803ade |
| refs/heads/agent/MYOS2-LEAD-002 | 规范、审查、发令、接收及检查点 | 原主线授权范围 |
| refs/heads/claude/dazzling-cori-q0dnyt | 分析执行成果及原Draft PR17 | 各批获准新增范围；旧件冻结 |

主线与执行分支各自延续原历史，不因迁移相互合并或合入master。源码读取必须指向固定time快照，不从lead/exec工作目录中的同名源码推定正确基线。PR的base SHA元数据不能代替直接读取的master ref。

X14是唯一协调发布者，串行执行两条原分析分支的提交/推送及GitHub评论发表。X14a承担作者工作；X14b独立读取并审查169，不修改作者工作区、不替作者自签。内部只读分析可以并行，发表不可并行。角色分别记录，不新建远端分支或PR。

上方四个短SHA，以及迁移发布前讨论账的337／5计数，仅是历史快照。**迁移材料的新commit和新评论也必须进入本地接收范围。** 接收目标以届时实时refs、全分页讨论及正式交接入口为准，不能要求远端继续等于这些发布前数值。

## 2. 先盘点旧目录，保全未推工作

接收方先发现真实旧仓库和所有关联worktree，确认仓库身份；不假设当前cwd就是权威目录，不回显远端URL中可能存在的凭据。盘点本地分支、detached HEAD、stash、已暂存/未暂存改动、未跟踪及忽略文件。旧remote-tracking refs可能过时，不能仅凭旧branch提示认定某提交已推或未推。

以下命令模板由Codex在真实路径确定后逐步使用；本文件未在Owner本机执行。状态命令采用Git官方建议的无可选锁模式，以避免为状态优化写回旧index。参见[git-status](https://git-scm.com/docs/git-status)：

> Scripts running status in the background should consider using git --no-optional-locks status (see git[1] for details).

```bash
git --no-optional-locks -C "$MYOS2_LEGACY_REPO" status --porcelain=v2 --branch --untracked-files=all
git --no-optional-locks -C "$MYOS2_LEGACY_REPO" worktree list --porcelain
git -C "$MYOS2_LEGACY_REPO" for-each-ref --format='%(refname) %(objectname)' refs/heads refs/stash
git -C "$MYOS2_LEGACY_REPO" diff --binary --no-ext-diff --no-textconv
git -C "$MYOS2_LEGACY_REPO" diff --cached --binary --no-ext-diff --no-textconv
```

差异、清单和必要原文件副本保存到旧工作目录之外的本地快照目录。diff不包含未跟踪文件，Git提交备份也不包含全部工作区内容；两者分别保全。盘点命令依据另见[git-diff](https://git-scm.com/docs/git-diff)及[git-for-each-ref](https://git-scm.com/docs/git-for-each-ref)。

旧目录原地只读留存：不在其中fetch/pull、切换分支、reset、clean、stash、rebase或删除文件/分支，不把本地独有内核改动混入固定基线。脏改或未推提交本身不阻断新clone接收；先隔离保全。若独有资料影响现行规范、源码基线或某批是否已完成，暂停依赖该项的结论并核明，避免重复工作。

必要时从新clone只读导入旧分支到未占用的本地归档ref，供比较，不推送此归档命名空间：

```bash
git -C "$MYOS2_HUB" fetch --no-tags "$MYOS2_LEGACY_REPO" \
  "refs/heads/*:refs/archive/legacy-$MYOS2_SESSION_ID/*"
```

此项只覆盖旧本地分支；stash和detached HEAD按盘点结果另行保全。不能将它当作旧目录全部内容的备份。旧目录始终保留。

## 3. 新clone及四个worktree

选择位于所有旧worktree及其Git目录之外、尚未占用的新绝对根目录。建议包含repository、lead、exec、source-time、source-master、snapshots和locks。repository只作同步枢纽；快照放在Git跟踪树之外。已存在的目录或本地分支先检查，不使用覆盖选项。

依据[git-clone](https://git-scm.com/docs/git-clone)的--no-checkout说明“Do not checkout HEAD after the clone is complete.”：

```bash
git clone --no-checkout --origin origin \
  https://github.com/08822407d/MyOS2.git "$MYOS2_HUB"
```

使用独立正常clone，不用mirror或与旧仓库共享对象的借用方式。不自动运行Codex环境setup、项目hooks、submodule初始化或项目脚本；若检出会触发这类执行，先保留no-checkout状态，用Git对象只读取得文本，选用不触发项目执行的合法方式建立工作副本。不要为同步修改全局权限策略。精确获取四条ref：

```bash
git -C "$MYOS2_HUB" fetch --no-tags origin \
  refs/heads/master:refs/remotes/origin/master \
  refs/heads/time:refs/remotes/origin/time \
  refs/heads/agent/MYOS2-LEAD-002:refs/remotes/origin/agent/MYOS2-LEAD-002 \
  refs/heads/claude/dazzling-cori-q0dnyt:refs/remotes/origin/claude/dazzling-cori-q0dnyt

git -C "$MYOS2_HUB" ls-remote --exit-code origin \
  refs/heads/master \
  refs/heads/time \
  refs/heads/agent/MYOS2-LEAD-002 \
  refs/heads/claude/dazzling-cori-q0dnyt
```

按[git-ls-remote](https://git-scm.com/docs/git-ls-remote)读取远端ref及提交ID，并核恰有四个预期ref、各一条且与本地捕获对象一致；命令成功退出不代表四条一定全部存在。与GitHub API直接ref及交接入口交叉核对。运行时使用完整OID进行相等/祖先关系比较；正式项目文档只写实际复制的短12，原始API快照留本地，不直接入正式交付。

MYOS2_FIXED_SOURCE_OID由实际对象解析并核对a039d9803ade得到，不猜补哈希；若time已前进，保留原pin，核明变化后才消费，不能静默换成新源码。

按[git-worktree](https://git-scm.com/docs/git-worktree)创建本地同名跟踪分支及独立工作树；官方给出的跟踪形式为git worktree add --track -b <branch> <path> <remote>/<branch>。

```bash
git -C "$MYOS2_HUB" worktree add --track -b agent/MYOS2-LEAD-002 \
  "$MYOS2_LEAD_WT" refs/remotes/origin/agent/MYOS2-LEAD-002

git -C "$MYOS2_HUB" worktree add --track -b claude/dazzling-cori-q0dnyt \
  "$MYOS2_EXEC_WT" refs/remotes/origin/claude/dazzling-cori-q0dnyt

git -C "$MYOS2_HUB" worktree add --detach \
  "$MYOS2_TIME_WT" "$MYOS2_FIXED_SOURCE_OID"

git -C "$MYOS2_HUB" worktree add --detach \
  "$MYOS2_MASTER_WT" refs/remotes/origin/master
```

不创建新远端分支。worktree各有HEAD/index，但共享refs和对象，Git写动作仍由X14串行执行。worktree lock仅防管理清理、移动和删除，不禁止编辑文件；time/master只读由任务边界及前后差异检查落实，不能把lock当作文件写保护。

## 4. 每次开工的刷新与分叉处理

先保存旧的本地/远端OID快照，再fetch并逐条比较新旧头及祖先关系。注意[git-fetch](https://git-scm.com/docs/git-fetch)明确：refs/{tags,heads}之外的ref更新，即使无+或force也可能接受非快进。因此fetch成功不证明没有远端历史改写。

| 同一分支本地与远端关系 | 处理 |
|---|---|
| 相同 | 继续任务预检 |
| 本地无独有提交，仅落后且工作区干净 | 核明远端推进归属后，可显式快进到已核同一分支OID |
| 本地领先 | 保留本地提交，核其归属及是否待发表；不reset丢弃 |
| 双方分叉或未知并发头 | 暂停该分支写入，保全候选并核明；不自动merge/rebase/force |
| 基线或规范来源变化 | 暂停依赖项，核明实际影响；不盲换输入、不停掉无关安全取证 |

同一分支的本地快进可使用git merge --ff-only <已核OID>，不得省略目标而隐式消费未知upstream，更不得在lead与exec之间使用它。[git-merge](https://git-scm.com/docs/git-merge)对--ff-only规定：不能快进时拒绝并非零退出。普通pull不作为本移交的同步步骤。

## 5. GitHub讨论也必须全量接收

clone/fetch不携带GitHub评论。每次正式接收及重要发表前，分别读取PR16/17元数据和完整正文、Conversation的issue comments、inline review comments、review submissions；各集合全部分页。接收还必须直接回读迁移入口及关键唯一marker对应的评论。

可以使用本地已有GitHub插件，或[gh api](https://cli.github.com/manual/gh_api)。官方分页说明要求逐页读取，--slurp将各页收集到外层数组。PR17示例，PR16同样处理：

```bash
gh api --method GET 'repos/08822407d/MyOS2/pulls/17'
gh api --method GET --paginate --slurp \
  'repos/08822407d/MyOS2/issues/17/comments?per_page=100'
gh api --method GET --paginate --slurp \
  'repos/08822407d/MyOS2/pulls/17/comments?per_page=100'
gh api --method GET --paginate --slurp \
  'repos/08822407d/MyOS2/pulls/17/reviews?per_page=100'
```

原始响应保存到本地快照目录，记录抓取时间、集合类型、分页、唯一ID和created/updated。按现行四字段/指纹口径比较历史评论，识别新增、修改和删除；不能只看末页、摘要或按创建时间取增量。旧评论冻结，后继以新评论追加。PR正文已近容量上限，沿用追加评论导航，不为迁移重写正文。

API权限不足、限流或分页缺失时，不能将讨论接收记为完成；保全已取数据，继续不依赖缺失资料的工作，暂停相关发表。未经实际读取，不认证另一环境的私有G04过程。

## 6. 单写者发表与回读

X14持有新同步区的发布互斥状态，记录持有者及当前目标分支；未知旧锁先核明，不自动清除。该本地互斥不等于GitHub服务器锁；Chat退出写入、本地发布者唯一及远端头检查必须同时成立。

每次写前记录目标分支实际头EXPECTED_REMOTE_OID，确认工作区/提交属于当前任务、父提交正确、无未知并行写入。只显式暂存获准路径，不用全仓批量暂存掩入旧改动。发表前检查净差异、父数、文件集合和旧件冻结要求。

推送前重新查询实际远端；只有仍等于预期头且拟提交基于该头时，才执行普通push：

```bash
git -C "$MYOS2_HUB" ls-remote --exit-code origin "refs/heads/$MYOS2_TARGET_BRANCH"

git -C "$MYOS2_WRITE_WT" push --porcelain origin \
  "HEAD:refs/heads/$MYOS2_TARGET_BRANCH"
```

两条之间必须完成实际头比较，不是连续盲跑模板。MYOS2_TARGET_BRANCH只能是两条原分析分支。禁止force、带+的push refspec、mirror、删除ref、向master/time推送或自行合并PR。

[git-push](https://git-scm.com/docs/git-push)对branch默认只允许快进。普通push能阻止通常的分叉覆盖，但“推前查询＋普通push”不是原子expected-head CAS；不得夸大其并发保证。发表后再次读取远端ref、固定commit文件及PR状态，确认落地的是预期提交。

评论使用唯一marker，发表前查重；长正文从准确文本文件或结构化参数提交，发表后按真实ID回读。push与评论非同一事务，分别记账。结果不明时遵守63号：先查远端效果；已存在就继续回读，未出现且仍在原基点才按既定有限规则重试；第三个头、未知评论或并发变化先核明，不重复发表。

## 7. 接收收据与后续循环

实际接收收据只写到主线：

`agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/receipts/01-X14-reception-and-sync.md`

三项状态初始均为待实际核验，不预填通过：

| 状态字段 | 完成条件 |
|---|---|
| REPO_REFS_SYNCED | 四条实时ref已取得并与本地捕获对象核对；固定源码身份、原目录保全、分支隔离及本地独有工作处置清楚 |
| DISCUSSION_SYNCED | 两PR元数据、正文、各讨论集合全分页取得；迁移新增commit/comment和唯一入口均已消费 |
| WRITEBACK_VERIFIED | 本地接收发表及随后每次成果发表的实际commit、唯一评论已分别回读；不以写前准备冒充完成 |

收据记录真实路径、工具版本、读取时刻、四ref短12、工作区状态、旧资料保全范围、规范版本/加载账、讨论计数及分页、发表ID、未完成项。完整OID仅在运行时及本地原始快照中使用。收据在自身发表前不能预签自己的发表后回读；发表后的实际终检另外记录于对应回执/后继检查点，不回写冻结作者快照。

每次新批开工执行“refs刷新＋讨论刷新＋前批状态核对”；每次发表执行“远端头检查＋限定写入＋提交回读＋唯一评论回读”。X14a和X14b都从当次固定输入读取，不以旧离线目录或另一席位的已读声明替代本人工作。

## 8. 迁移后的连续任务及停止条件

不必先在Chat执行169。X14实际接收后，按交接总入口与169合同连续完成：规范加载和同步、R168-01补正、169三个技术专题与六件、X14b独立验收、主线裁定及同轮后继。168原件和原作者归属不变，R168-01仅在独立验收合格后判闭；167不重做。若169已有正式发布，保留历史，以迁移记录说明本地角色接续，不重复制造首次发令。

只有真实风险或权限/输入问题才暂停相关动作：仓库身份不符或ref缺失；固定源码不可取得或金丝雀不符；未知并行写者/脏改/分叉；影响当前结论的未核本地独有材料；讨论不完整或关键回执异常；拟写入越界；push或评论效果无法确认；访问或策略拒绝且无合法替代通道。先保全断点并核明，其他安全独立工作继续；不为已获授权的169再次索取Chat许可。

当前本文件只证明迁移方案已经准备。Owner本机同步、X14真实接收、作者执行、独立验收和发表后终检均必须由本地实际证据另记，不能由本Chat预签。
