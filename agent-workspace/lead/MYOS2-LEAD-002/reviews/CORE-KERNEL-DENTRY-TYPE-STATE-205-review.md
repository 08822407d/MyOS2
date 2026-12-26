---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X16
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X16（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-15'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md
open_questions:
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 须从本件的直接固定来源恢复用到的行、范围摘要与用途。
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 须分明八个既闭项的 D204 原状态值和计数分类。
- MyOS2:205:U205-01 及 54 项承接技术待证各按原授权和同实例实证条件重开。
followup_id: CORE-KERNEL-DENTRY-TYPE-STATE-205
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a278b6-dda2-71e3-8d50-73e80e06f6b5
    canonical: MYOS2-LEAD-002-CODEX-EXEC-65
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a278cd-8f9a-7543-be37-4a50658e4211
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-205
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a278e3-85db-7282-b9af-22158b83b94d
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-206
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-65
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-205
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-206
published_by: MYOS2-A-X16
reviewed_exec_short12: 8a36a195b4bd
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 5/5/0
independent_recheck_P6: 5/5/0
independent_report_sha256_short12: 3536dbbc42e1
designed_contract_sha256_short12: b23369e45de0
D00:
- R205-01
- R205-02
closed_items:
- R204-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第205批独立技术裁定与主线采纳

第 205 批两路各复得 60 写、49 变、11 等值写。两图各 120 格、37 正、83 零、37 次穿越。R204-01 的 47 笔更正逐笔命中并签闭。因本件源行摘要覆盖及八条冻结状态字段，正式退回 R205-01、R205-02。审后为 67 个已闭文档、2 个开放文档、55 个技术待证。

采纳 REVIEW-205 对执行提交 8a36a195b4bd 的具名裁定。技术为 PASS_BOUNDED_SOURCE_MODEL，正式为 RETURN_DOCUMENTATION。作者与独审 P6 各为 5/5/0。单案写/变/等值写为 41/37/4，P01 为 4/2/2，P02 为 15/10/5。各图满集 120/37/83/37，C02、C03、C08 样本各 45/13/32/13。签闭 CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01。保留旧裁定及原冻稿，205 作者冻结 66/1/55，独审后 67/2/55。D00 为 CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 和 CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02。前者补 H、E 的三个整段无本件范围摘要的实际出处，并核同六个部分覆盖导航。后者据 D204 原行补明八项旧状态原值与关闭分类。完整本地 P9 和项目运行均为 NOT_RUN。

MYOS2-LEAD-002-CODEX-EXEC-65 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7728415502)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-205 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-206 提交[后继合同](../276-kernel-fs-type-registry-contract.md)。

以下为独审原件，SHA-256 短12 为 `3536dbbc42e1`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-DENTRY-TYPE-STATE-205
record_type: independent_technical_review
evidence_class: 固定版本源码、普通输入复算、冻稿字节和已保存 API 原件
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-205
reviewer_task_id: 01a278cd-8f9a-7543-be37-4a50658e4211
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-15'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-15T16:44:53+08:00'
phase: 2
status: final
base_snapshot: time @ a039d9803ade
read_channel: mixed
execution_source: MyOS2 工作令和 Owner 在 X16 本人原处的现行决定
contract_designed_by: MYOS2-LEAD-002-CODEX-DESIGN-205
designer_task_id: 01a278a5-8c04-7480-974d-95d277d88bc5
result_authored_by: MYOS2-LEAD-002-CODEX-EXEC-65
author_task_id: 01a278b6-dda2-71e3-8d50-73e80e06f6b5
coordinator: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
publication_assignment: MYOS2-A-X16
reviewed_exec_short12: 8a36a195b4bd
exec_parent_short12: 37f4f7283f87
released_lead_short12: 53e9f690119e
source_pin_short12: a039d9803ade
bounded_technical: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02
closed_by_review:
- CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01
author_freeze_disposition:
- 66
- 1
- 55
independent_disposition:
- 67
- 2
- 55
author_P6: 5/5/0
independent_P6: 5/5/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-cpu-capability-words204-reviewed-dentry-type-state205.md
- mykernel/fs/vfs/dcache.c
- mykernel/include/linux/fs/dcache.h
- mykernel/include/linux/fs/fs.h
- mykernel/include/uapi/linux/stat.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/fs/vfs_s_defs.h
- mykernel/fs/vfs/libfs.c
- mykernel/fs/vfs/shmem.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md
open_questions:
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 须从本件的直接固定来源恢复用到的行、范围摘要与用途。
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 须分明八个既闭项的 D204 原状态值和计数分类。
- MyOS2:205:U205-01 及 54 项承接技术待证各按原授权和同实例实证条件重开。
---

# 第 205 批独立技术裁定

第 205 批两路各复得 60 写、49 变、11 等值写。两图各 120 格、37 正、83 零、37 次穿越。R204-01 的 47 笔更正逐笔命中并签闭。因本件源行摘要覆盖及八条冻结状态字段，正式退回 R205-01、R205-02。审后为 67 个已闭文档、2 个开放文档、55 个技术待证。

普通字段技术裁定为 **PASS_BOUNDED_SOURCE_MODEL**。正式裁定为 **RETURN_DOCUMENTATION**。完整本地 P9 为 NOT_RUN。两项 D00 均有可定位的冻稿字段，已证数值可按本报告范围采纳。

## 原件、签署与时点

本人 MYOS2-LEAD-002-CODEX-REVIEW-205（01a278cd-8f9a-7543-be37-4a50658e4211），可见客户端 gpt-6.2-astra / max。275 合同原署 MYOS2-LEAD-002-CODEX-DESIGN-205（01a278a5-8c04-7480-974d-95d277d88bc5），客户端 gpt-6.2-astra / max。执行六件原署 MYOS2-LEAD-002-CODEX-EXEC-65（01a278b6-dda2-71e3-8d50-73e80e06f6b5），客户端 gpt-6.2-sol / max。三席后台认证均为 UNATTESTED。MyOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886）负责核同、采纳与发表，可见客户端 gpt-6.3-astra / ultra。

依据为 MyOS2 工作令第 31 条及 Owner 在 X16 原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 的现行决定。独审个人读账含 28 项、13 次完整原生返回，末项 27 至 L572，账摘要 cdf5c7836ac3。本人按固定 lead 读完 275 合同 393 行、204 采纳 395 行及检查点 167 行。独审原笔 307 行、40,402 字节、摘要 f998758c71dc，与采纳 L89–395 原字节相同。 [275 合同](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md) · [204 采纳](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md#L77-L89) · [204 检查点](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-cpu-capability-words204-reviewed-dentry-type-state205.md).

| 原件 | Git Blob 短 12 | SHA-256 短 12 | 字节 | LF |
|---|---|---|---:|---:|
| [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/MANIFEST.md) | f507e83def3f | dec40fb8fa06 | 58,342 | 122 |
| [kernel-dentry-type-state.md](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md) | 897f1fe3a313 | 580f6af1e807 | 66,892 | 103 |
| [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/facts-and-boundaries.yaml) | 0a6b43946f64 | a76d1e409e20 | 385,776 | 594 |
| [kernel-dentry-type-state-paths.dot](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state-paths.dot) | 005da97592db | ede2bc4d4c83 | 184,939 | 324 |
| [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml) | 5c86e7df9055 | 617f39ab4f3c | 198,741 | 167 |
| [evidence.md](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md) | bc5d7b16263d | d50c51b07e9a | 359,608 | 299 |

六件共 1,254,298 字节。固定 exec 8a36a195b4bd 只有父 37f4f7283f87，旧 2,554 个非树对象按路径、mode、类型和对象号全留，新树 2,560 项。个人候选、主线冻结候选、实际执行工作树、固定提交、两组独立保存的活动 Contents、固定 Contents 和 API Blob 均已比较原字节。作者首次 G00 为上海时间 16:01:47，主线 G04 为 16:22:01，作者本人 G04 为 16:22:59，停笔回执 975b18f0c03b 指向证明 d63535f438b8。作者已 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。 [作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7728415502)。

| ref | G00 提交/非树 | G04 提交/非树 |
|---|---|---|
| lead | 53e9f690119e / 2004 | 53e9f690119e / 2004 |
| exec | 37f4f7283f87 / 2554 | 8a36a195b4bd / 2560 |
| time | a039d9803ade / 1107 | a039d9803ade / 1107 |
| master | 265f8a5a04cd / 1256 | 265f8a5a04cd / 1256 |

PR16 为 open/ready，PR17 为 open/draft。两者 base 元数据 de3bb1df906a。PR16 顶评两次均为 42/0，行评 0，reviews 1/0。PR17 顶评从 100/100/100/100/11/0 至 100/100/100/100/12/0，行评 0，reviews 30/0。旧评论的 ID、正文、创建和更新时间逐项一致。PR16 正文 UTF-16 长 65,532，指纹 3c8e3dd980873053，四字段指纹 d74047f9e2d26871。PR17 正文长 65,507，指纹 e242a2cbaab799f2，四字段指纹由 70379a37d89a8c31 至 f21df60a173381f8。正/负标记从 462/690 到 463/689，正项各一次，负项零命中。 [正式发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7727882862) · [主线导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7727886067)。

## 普通值与两图

以合同 L250–262 的单案与连续输入为起点，一路按固定 C 语句顺序记录写入，另一路按位集合与缓存真值表推导。A 从 YAML 根取值，B 将前导逐行注释解为 YAML，再独立解析 9 条实际节点和 15 条有向边及 record。每路 36 个时点，含 84 个成员测试格、96 个实例化守卫格、每次存储前后值、等值写、旧 inode 的未知字段、d_parent、d_sb、实际返回和短路读者。人读表的 12 行和证据的 12 行另取核同。 [输入及连续性](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md#L244-L266) · [人读三时点](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L83-L94) · [证据计数](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md#L121-L132)。

| 案步 | d_flags T0 → T1 → T2 | 末 d_op / d_inode | 实参缓存前→后 | 写 / 变 / 等 | T2 类型 |
|---|---|---|---|---|---|
| C01 | 00000000 → 00000000 → 00000000 | NULL / NULL | — | 1/0/1 | MISS |
| C02 | 41100000 → 41100000 → 41100000 | Z / NULL | — | 1/1/0 | WHITEOUT |
| C03 | 41000040 → 41000845 → 40220845 | HWR / I3 | 0008→000A | 7/7/0 | DIRECTORY |
| C04 | 01600004 → 05600016 → 04300016 | CPX / I4 | 0001→0001 | 6/6/0 | AUTODIR |
| C05 | 00120010 → 0412081F → 0422081F | ALL / I5 | 0003→0003 | 10/9/1 | DIRECTORY |
| C06 | 40000000 → 40000008 → 40400008 | S / I6 | 0008→000C | 5/5/0 | REGULAR |
| C07 | 01300004 → 01300805 → 00420805 | HWR / I7 | 0005→0005 | 6/5/1 | REGULAR |
| C08 | 01400008 → 01400008 → 00500008 | S / I8 | 0008→000C | 5/4/1 | SPECIAL |
| P01.1 | 40220845 → 40220845 → 40220845 | Z / I3 | 000A→000A | 3/1/2 | DIRECTORY |
| P01.2 | 40220845 → 40220845 → 40220845 | NULL / I3 | — | 1/1/0 | DIRECTORY |
| P02.1 | 04300016 → 0430081F → 0442081F | ALL / J | 0000→0004 | 11/7/4 | REGULAR |
| P02.2 | 0442081F → 0442081F → 0432081F | S / K | 0000→0000 | 4/3/1 | AUTODIR |

安装、分类和存储三个阶段依次为 38/29/9、4/4/0、18/16/2。普通分配将父项设为自身，成功 pseudo 分配产生 NORCU。安装顺序 H/C/R/W/D/P/X 的声明在 DH L93、94–95、91、92、96、99、103，测试与写各占 DC L271–284 的相邻两行。对应掩码为 00000001、00000002、00000004、00000800、00000008、00000010、04000000。Z 的 d_init 与 d_automount 有值，设置函数此处只判断上述七项。S 仅有 d_delete，取值为 always_delete_dentry。 [赋值及七项条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L266-L285) · [成员声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L89-L105) · [S 的原始初始化](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L107-L125)。

公共空 inode 跳过内部助手，helper-only 空参得 unsigned MISS。非空入口先从 i_mode 分类，目录使用 IOP_LOOKUP=0002，非目录使用 IOP_NOFOLLOW=0004 及 S_ISREG。C08 的八进制 0120777 得 SPECIAL。i_flags 的 00000800 判非零后才贡献目录项的 00020000。类型清除掩码为 01700000，保留掩码为 FE8FFFFF。七个命名编码按 MISS 至 SYMLINK 分别为 0 至 6 左移 20 位。五个活动读者分别取 MISS、WHITEOUT、DIRECTORY、AUTODIR 及目录组合；d_can_lookup 为真时组合右侧跳过。指针写入、类型合入及 void 返回均有固定调用点。 [分类、写回及调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L287-L360) · [类型编码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L162-L178) · [读者及注释边界](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L350-L393)。

C03 首次用 I3 的 lookup，0008→000A，输出 00220000。P01.1 更换 i_op 后缓存仍为 000A，此时跳过 lookup，d_inode、d_flags 两笔等值写。P01.2 将 d_op 写为 NULL，I3 保留。P02.1 的 J 贡献 00420000，其缓存至 0004。P02.2 的 K 产生 00300000，旧 d_flags 清位后为 0402081F，终值 0432081F；I4/J/K 缓存为 0001/0004/0000。C04 同为 AUTODIR，终值 04300016。上述见证落实到两份成品的 16 个字段位置，各有两条原值定位。[U205 见证](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml#L167)。

两图入口 P、终点 R。八个不同源节点、八个不同目标节点。L→A、N→T、T→A、A→W 各有两条不同条件的边。每案 P 出和 R 入各一，其余节点流量守恒。C01 至 C08 的穿越数为 1、1、6、6、5、6、6、6。两路各有 120 个格、37 正、83 零和 37 次穿越。C02、C03、C08 两样本分别为 45/13/32/13。每一格分别核了门的实值、是否求值、选择、次数、直接阻断、条件指针和源/目标。[A 图数据](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/facts-and-boundaries.yaml#L303-L542) · [B 实体图](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state-paths.dot#L299-L324) · [A 样本](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md#L141-L185) · [B 样本](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md#L193-L237)。

## R204-01 的历史更正及本席签署

**CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01　CLOSED**。204 冻结六件与后来的 204 独审原笔、已采纳外层保持各自原署和时点。原 B 两个首末定位及 45 个样本定位均把整图路径用在边 record；对 B 版头试 47 次、对特定边 record 试 47 次，各 47 次缺 graph_edges。逐笔取物理边、外层 id/两端、解码键、案号、条件、reached/count/bypass 和根内 /coordinates 指针，47 笔唯一。A 文档根另取 47 笔并核原行摘要。205 的 A、E 两处勘误与 275 的 47 行坐标相符。 [逐笔判据](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md#L298-L352) · [A 勘误](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/facts-and-boundaries.yaml#L548-L594) · [E 勘误](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md#L250-L296)。

A、B 从 204 冻结图各重算 120/70/50/406，原样本 C02/C05/C08 各 45/26/19/152。样本每路各重取 79 处操作数行及其用途。e13/e14 的每个循环有 23 次条件和 22 个清置步，按 i、上界、判断或写前、清掩码、清后、置掩码、置后、next_i 重新投影。e15 重取 i=22 的假条件。C08 的 family 门为假，V 未到达，e03/e04 因直接上游阻断均为零。已到达但选另一条平行边的零格另按实记。原证据版头和样本、A 的独取行和 B 实体行均可回到冻结物。 [旧 E 版头](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L34) · [旧 E 样本](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L197-L241) · [旧 B 实体](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot#L1237-L1251)。

| 序 | 275 行 | E204 行 | A204 行 | B204 行 | 案 / 边 | 端点 | 到达 / 次数 | A / B 操作数行段数 |
|---:|---:|---:|---:|---:|---|---|---|---|
| 01 | 300 | 34 | 1827 | 1237 | C01 / e01 | F→V | 1 / 0 | 0 / 0 |
| 02 | 301 | 34 | 2044 | 1251 | C08 / e15 | L→R | 1 / 1 | 0 / 0 |
| 03 | 302 | 197 | 1828 | 1237 | C02 / e01 | F→V | 1 / 1 | 1 / 1 |
| 04 | 303 | 198 | 1843 | 1238 | C02 / e02 | F→G7 | 1 / 0 | 1 / 1 |
| 05 | 304 | 199 | 1858 | 1239 | C02 / e03 | V→G7 | 1 / 0 | 2 / 2 |
| 06 | 305 | 200 | 1873 | 1240 | C02 / e04 | V→G7 | 1 / 1 | 2 / 2 |
| 07 | 306 | 201 | 1888 | 1241 | C02 / e05 | G7→G8 | 1 / 0 | 2 / 2 |
| 08 | 307 | 202 | 1903 | 1242 | C02 / e06 | G7→G8 | 1 / 1 | 2 / 2 |
| 09 | 308 | 203 | 1918 | 1243 | C02 / e07 | G8→GA | 1 / 0 | 2 / 2 |
| 10 | 309 | 204 | 1933 | 1244 | C02 / e08 | G8→GA | 1 / 1 | 2 / 2 |
| 11 | 310 | 205 | 1948 | 1245 | C02 / e09 | GA→GF | 1 / 0 | 2 / 2 |
| 12 | 311 | 206 | 1963 | 1246 | C02 / e10 | GA→GF | 1 / 1 | 2 / 2 |
| 13 | 312 | 207 | 1978 | 1247 | C02 / e11 | GF→L | 1 / 0 | 2 / 2 |
| 14 | 313 | 208 | 1993 | 1248 | C02 / e12 | GF→L | 1 / 1 | 2 / 2 |
| 15 | 314 | 209 | 2008 | 1249 | C02 / e13 | L→B | 1 / 22 | 2 / 2 |
| 16 | 315 | 210 | 2023 | 1250 | C02 / e14 | B→L | 1 / 22 | 2 / 2 |
| 17 | 316 | 211 | 2038 | 1251 | C02 / e15 | L→R | 1 / 1 | 1 / 1 |
| 18 | 317 | 212 | 1831 | 1237 | C05 / e01 | F→V | 1 / 1 | 1 / 1 |
| 19 | 318 | 213 | 1846 | 1238 | C05 / e02 | F→G7 | 1 / 0 | 1 / 1 |
| 20 | 319 | 214 | 1861 | 1239 | C05 / e03 | V→G7 | 1 / 1 | 2 / 2 |
| 21 | 320 | 215 | 1876 | 1240 | C05 / e04 | V→G7 | 1 / 0 | 2 / 2 |
| 22 | 321 | 216 | 1891 | 1241 | C05 / e05 | G7→G8 | 1 / 1 | 2 / 2 |
| 23 | 322 | 217 | 1906 | 1242 | C05 / e06 | G7→G8 | 1 / 0 | 2 / 2 |
| 24 | 323 | 218 | 1921 | 1243 | C05 / e07 | G8→GA | 1 / 1 | 2 / 2 |
| 25 | 324 | 219 | 1936 | 1244 | C05 / e08 | G8→GA | 1 / 0 | 2 / 2 |
| 26 | 325 | 220 | 1951 | 1245 | C05 / e09 | GA→GF | 1 / 0 | 2 / 2 |
| 27 | 326 | 221 | 1966 | 1246 | C05 / e10 | GA→GF | 1 / 1 | 2 / 2 |
| 28 | 327 | 222 | 1981 | 1247 | C05 / e11 | GF→L | 1 / 0 | 2 / 2 |
| 29 | 328 | 223 | 1996 | 1248 | C05 / e12 | GF→L | 1 / 1 | 2 / 2 |
| 30 | 329 | 224 | 2011 | 1249 | C05 / e13 | L→B | 1 / 22 | 2 / 2 |
| 31 | 330 | 225 | 2026 | 1250 | C05 / e14 | B→L | 1 / 22 | 2 / 2 |
| 32 | 331 | 226 | 2041 | 1251 | C05 / e15 | L→R | 1 / 1 | 1 / 1 |
| 33 | 332 | 227 | 1834 | 1237 | C08 / e01 | F→V | 1 / 0 | 1 / 1 |
| 34 | 333 | 228 | 1849 | 1238 | C08 / e02 | F→G7 | 1 / 1 | 1 / 1 |
| 35 | 334 | 229 | 1864 | 1239 | C08 / e03 | V→G7 | 0 / 0 | 1 / 1 |
| 36 | 335 | 230 | 1879 | 1240 | C08 / e04 | V→G7 | 0 / 0 | 1 / 1 |
| 37 | 336 | 231 | 1894 | 1241 | C08 / e05 | G7→G8 | 1 / 1 | 2 / 2 |
| 38 | 337 | 232 | 1909 | 1242 | C08 / e06 | G7→G8 | 1 / 0 | 2 / 2 |
| 39 | 338 | 233 | 1924 | 1243 | C08 / e07 | G8→GA | 1 / 1 | 2 / 2 |
| 40 | 339 | 234 | 1939 | 1244 | C08 / e08 | G8→GA | 1 / 0 | 2 / 2 |
| 41 | 340 | 235 | 1954 | 1245 | C08 / e09 | GA→GF | 1 / 1 | 2 / 2 |
| 42 | 341 | 236 | 1969 | 1246 | C08 / e10 | GA→GF | 1 / 0 | 2 / 2 |
| 43 | 342 | 237 | 1984 | 1247 | C08 / e11 | GF→L | 1 / 1 | 2 / 2 |
| 44 | 343 | 238 | 1999 | 1248 | C08 / e12 | GF→L | 1 / 0 | 2 / 2 |
| 45 | 344 | 239 | 2014 | 1249 | C08 / e13 | L→B | 1 / 22 | 2 / 2 |
| 46 | 345 | 240 | 2029 | 1250 | C08 / e14 | B→L | 1 / 22 | 2 / 2 |
| 47 | 346 | 241 | 2044 | 1251 | C08 / e15 | L→R | 1 / 1 | 1 / 1 |

两套勘误的实际值、署名、作者冻结前开放状态及消费位置一致。本席于本次独审签闭旧 R204-01。与旧字节、原定位、映射或签署范围冲突的可信新证据，沿同一全 ID 重开。

## 本批开放的文档补正

**CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01　OPEN**。275 L362 要求每件给实际使用的固定源、版本、行段、含行尾摘要及用途。H L69 引用 inode 字段、L71 引用 lookup 成员，E L242 引用 204 采纳内的具名退回与判据。三个外链均可打开且支持所述内容，但在消费件内，登记于同一来源名下的行段均未覆盖这些原行。H 的 FS 版本和文件摘要齐全，登记的五组 FS 行为 532–535、1413、2027、2033、2084。E 有独审原笔 117–123 及嵌入偏移，并有 AD204 L77–87；消费的 AD204 L207–209 仍缺该外层源的本件行段摘要。五个强制窗全部逐字相同。 [本件来源要求](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md#L362) · [H 的来源登记](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L38-L40) · [E 的来源登记](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md#L40-L45)。

另逐项检查三个 Markdown 成品中全部 78 个固定 Git 行链接。36 个与登记段相同，33 个完整落在更宽的登记段内。余下 9 个列于下表。三个整段缺口构成本项判开依据；另外六个导航链接与登记段只有部分重合，其中含语句间空行、注释或旧采纳上下文。允许按实际使用段登记，或把宽导航另标清楚。

| 消费件、行 | 实际源及区间 | 独取该区间 SHA-256 短 12 | 消费件内覆盖 |
|---|---|---|---|
| [M L93](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/MANIFEST.md#L93) | [OPTM L29–42](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L29-L42) | 5c8b32c3ad1d | 部分覆盖 |
| [H L51](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L51) | [DC L330–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L360) | 3a9b82c740ba | 部分覆盖 |
| [H L69](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L69) | [FS L545–561](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L545-L561) | ffe294576f75 | 整段未覆盖 |
| [H L69](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L69) | [ST L7–42](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L7-L42) | cb27199608df | 部分覆盖 |
| [H L69](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L69) | [OPTT L16–49](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L49) | 6578d348588a | 部分覆盖 |
| [H L71](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L71) | [FS L1910–1912](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1910-L1912) | 94624601c282 | 整段未覆盖 |
| [H L73](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L73) | [DC L287–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L287-L334) | 198b9bbc4a19 | 部分覆盖 |
| [H L103](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L103) | [AD204 L77–87](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md#L77-L87) | 1cea9bb9962d | 部分覆盖 |
| [E L242](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md#L242) | [AD204 L207–209](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md#L207-L209) | e60f1ce7d3e9 | 整段未覆盖 |

判闭须在后继获准文档逐处绑定实际消费件及行、固定来源、所用范围、含行尾摘要和用途，并从同一固定版本独立回取。各处链接及物理原行须能复开，源引文与五窗账分别核。

**CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02　OPEN**。D205 L45–52 的 state_at_204_freeze 八处均写 CLOSED。各行给出的 D204 指针和摘要确实指向正确全 ID，但 D204 的 status 字段有五种更具体的原字面值。D205 同行的 status 保存了这些原值，后决仍把八笔计入已闭。需要界定的是专门标作上批冻结状态的字段。 [逐项绑定旧状态](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md#L356) · [D205 八行](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml#L45-L52) · [D204 八行](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L38-L45)。

| 全 ID | D205 行 / D204 行 | D204.status 原值 | 后决原笔 / 外层行 |
|---|---|---|---|
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 45 / 38 | INHERITED_CLOSED | 188 / 276 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 46 / 39 | CLOSED_BY_ADOPTED_175_REVIEW | 189 / 277 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 47 / 40 | CLOSED_BY_ADOPTED_176_REVIEW | 190 / 278 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 48 / 41 | CLOSED_BY_ADOPTED_176_REVIEW | 191 / 279 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 49 / 42 | CLOSED_BY_ADOPTED_177_REVIEW | 192 / 280 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 50 / 43 | CLOSED_BY_ADOPTED_177_REVIEW | 193 / 281 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 51 / 44 | CLOSED_BY_ADOPTED_180_REVIEW | 194 / 282 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 52 / 45 | CLOSED_BY_ADOPTED_180_REVIEW | 195 / 283 |

判闭须按八个全 ID 复取 D204 原始状态、签名、物理行及摘要，将原状态与 CLOSED 计数分类明确分列或提供无歧义的逐项映射。八项继续按原后决计入已闭，D00 新笔只补来源记录。

## 源码、引用与阶段自检

固定 time a039d9803ade。dentry_s、dentry_ops_s、inode_s、inode_ops_s、super_block_s 的声明来自 vfs_s_defs.h，引入链为 dcache.c → fs.h → kernel/stat.h → uapi/linux/stat.h。d_flags 为 unsigned int，i_flags 为 uint，i_mode 为 umode_t，i_opflags 为 ushort。位宽 32/32/32/16 是 275 的题设。模式宏的供给受 stat.h L7 守卫限制。配置文字按 Debug/Release、C/ASM 分组，ASM 的 __ASSEMBLY__、ASM_FILE 和 C 后置 __KERNEL__、__x86_64__ 分别定位。两个原文金丝雀在历史 e8e60cd19540 为 large/fPIE 和 raw_smp_processor_id；time 为 kernel/fno-pie/fno-pic 和 smp_processor_id，当前 direct master 265f8a5a04cd 两个完整 Blob 均同 time。 [类型别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/vfs_s_defs.h#L1-L22) · [inode 字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L545-L561) · [类型宽度的声明依据](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L103-L104) · [模式守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L7-L26) · [C 与 ASM 选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L70)。

固定 simple_lookup 的长度门取 NAME_MAX=255、ENAMETOOLONG=36，长度通过且 s_d_op 为 NULL 时安装 S。shmem_mknod 的非空 inode 和 d_make_root 的双层非空门是实际相邻调用点。后者经普通 d_alloc_anon 来源。DC L189 的默认表安装在注释中。C07 的 i_flags 位 00000020 为 S_NOQUOTA，其 automount 原掩码为 00000800。 [simple_lookup](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L107-L128) · [NAME_MAX](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/limits.h#L12) · [ENAMETOOLONG](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno.h#L8) · [shmem_mknod](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L181-L195) · [d_make_root](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L362-L374) · [两个 inode 标志](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2027-L2033)。

| 窗 | 定义与本人复取行 | E 标签行 | 字节 / LF / TAB | 原窗短摘要 | 实际作用 |
|---|---|---:|---|---|---|
| Q1 | [d_set_d_op](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L268-L270) | 56 | 47/3/4 | 5e2f41237883 | 先写表指针，空表提前返回 |
| Q2 | [d_flags_for_inode](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L308-L312) | 67 | 159/5/16 | ff3f6cfd89de | 先查缓存，再按 lookup 分支 |
| Q3 | [__d_set_inode_and_type](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L292-L296) | 80 | 150/5/5 | d118ef47832a | 先存 inode，清旧类型和 FALLTHRU，合入后存 flags |
| Q4 | [__d_instantiate](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L332-L333) | 93 | 99/2/2 | b703e7e43e19 | 分类返回值传入同次存储 |
| Q5 | [d_is_dir](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L377) | 103 | 55/1/2 | f11097cd2b24 | 目录组合的短路读取 |

| 件 | 源版本数 | 结构化源范围使用次数 | 跨件范围使用次数 | P1 命中 |
|---|---:|---:|---:|---:|
| MANIFEST.md | 41 | 75 | 6 | 0 |
| kernel-dentry-type-state.md | 24 | 45 | 122 | 0 |
| facts-and-boundaries.yaml | 26 | 924 | 0 | 0 |
| kernel-dentry-type-state-paths.dot | 18 | 485 | 0 | 0 |
| deferred-findings.yaml | 14 | 623 | 34 | 0 |
| evidence.md | 41 | 906 | 184 | 0 |

上述已登记范围的字节摘要、各来源文件的长度、LF、Git Blob、原署或身份行字面均已复开。296 个可从本件头部解码的跨件指针另核物理范围，B 边记录按实体单独核验。来源范围缺记见 R205-01。

| 条款 | 独审结果 |
|---|---|
| P1 | 六件、公开摘要与本独审的短值及私有路径扫描合格。 |
| P2 | 五个标签各出现一次，位置、符号定义体及所支持的动作已核。 |
| P3 | 固定 Git 对象与已保存 API 原包混合回读，历史与当前 master 身份分别核过。 |
| P4 | 源码守卫和配置文本分组核实，条件为假时该 stat.h 分支不提供题中模式宏。 |
| P5 | 技术依据为固定源码、合同普通值和冻结图，外部事实输入为零。 |
| P6 | 开工自检句逐字核 conventions.md L6。作者 5/5/0，本席 5/5/0。 |
| P7 | OLD4、OLD7、OLD8 的未知字段保留；55 项技术缺口各按实证条件保留。 |
| P8 | 历史提交及具名原笔回读成立，新增文档勘误按 R205-01、R205-02 分列。 |
| P9 | 阶段 2 固定文本、字节和普通值已核。完整本地 P9、项目运行均为 NOT_RUN。 |
| P10 | 六件均为静态资料，DOT 取实际文本声明。 |
| P11 | 采用现行工作令、Owner 本轮、275 和正式原件。 |
| P12 | 八单案、两组四步、九节点十五边、两路各 45 样本、旧 47 笔及六件已核。正式文档余两项。 |
| P13 | 设计、作者、独审、协调和发表分别具名，历史签署回到原始行。 |

## 逐全 ID 裁定

D204 冻结为 61/5/54。R203 五项的 REVIEW-204 判闭原笔为 L137、139、141、158、160，其采纳外层为 L225、227、229、246、248。204 原笔 L119、外层 L207 开出 R204-01，采纳后为 66/1/54。205 作者在 D205 加入 U205-01，冻结为 66/1/55，作者签闭数为零。下表每行由 REVIEW-205 在本报告同一署名下裁定。旧项的授权、证据门和重开条件沿所列 D205 和 D204 行复开。此前未记录签名处按原件保留。[原冻结账](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L34-L158) · [本批冻结账](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml#L40-L167)。

| 全 ID | 本席裁定 | D205 行 | D204 原行 | REVIEW-204 原行 / 采纳外层行 |
|---|---|---:|---:|---|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 43 | 36 | 186 / 274 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 44 | 37 | 187 / 275 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 45 | 38 | 188 / 276 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 46 | 39 | 189 / 277 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 47 | 40 | 190 / 278 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 48 | 41 | 191 / 279 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 49 | 42 | 192 / 280 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 50 | 43 | 193 / 281 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 51 | 44 | 194 / 282 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 52 | 45 | 195 / 283 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 53 | 46 | 196 / 284 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 54 | 47 | 197 / 285 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 55 | 48 | 198 / 286 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 56 | 49 | 199 / 287 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 57 | 50 | 200 / 288 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 58 | 51 | 201 / 289 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 59 | 52 | 202 / 290 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 60 | 53 | 203 / 291 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 61 | 54 | 204 / 292 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 62 | 55 | 205 / 293 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 63 | 56 | 206 / 294 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 64 | 57 | 207 / 295 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 65 | 58 | 208 / 296 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 66 | 59 | 209 / 297 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 67 | 60 | 210 / 298 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 68 | 61 | 211 / 299 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 69 | 62 | 212 / 300 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 70 | 63 | 213 / 301 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 71 | 64 | 214 / 302 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 72 | 65 | 215 / 303 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 73 | 66 | 216 / 304 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 74 | 67 | 217 / 305 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 75 | 68 | 218 / 306 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 76 | 69 | 219 / 307 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 77 | 70 | 220 / 308 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 78 | 71 | 221 / 309 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 79 | 72 | 222 / 310 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 80 | 73 | 223 / 311 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 81 | 74 | 224 / 312 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 82 | 75 | 225 / 313 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 83 | 76 | 226 / 314 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 84 | 77 | 227 / 315 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 85 | 78 | 228 / 316 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 86 | 79 | 229 / 317 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 87 | 80 | 230 / 318 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 88 | 81 | 231 / 319 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 89 | 82 | 232 / 320 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 90 | 83 | 233 / 321 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 91 | 84 | 234 / 322 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 92 | 85 | 235 / 323 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 93 | 86 | 236 / 324 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 94 | 87 | 237 / 325 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 95 | 88 | 238 / 326 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 96 | 89 | 239 / 327 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 97 | 90 | 240 / 328 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 98 | 91 | 241 / 329 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 99 | 92 | 242 / 330 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 100 | 93 | 243 / 331 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 101 | 94 | 244 / 332 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 102 | 95 | 245 / 333 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 103 | 96 | 246 / 334 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 104 | 98 | 137 / 225 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 105 | 99 | 139 / 227 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 106 | 100 | 141 / 229 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 107 | 101 | 158 / 246 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 108 | 102 | 160 / 248 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 本次签闭 | 110 | — | 119 / 207 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 112 | 104 | 250 / 338 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 113 | 105 | 251 / 339 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 114 | 106 | 252 / 340 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 115 | 107 | 253 / 341 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 116 | 108 | 254 / 342 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 117 | 109 | 255 / 343 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 118 | 110 | 256 / 344 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 119 | 111 | 257 / 345 |
| MyOS2:178:U178-01 | 维持技术待证 | 120 | 112 | 258 / 346 |
| MyOS2:178:U178-02 | 维持技术待证 | 121 | 113 | 259 / 347 |
| MyOS2:178:U178-03 | 维持技术待证 | 122 | 114 | 260 / 348 |
| MyOS2:178:U178-04 | 维持技术待证 | 123 | 115 | 261 / 349 |
| MyOS2:179:U179-01 | 维持技术待证 | 124 | 116 | 262 / 350 |
| MyOS2:179:U179-02 | 维持技术待证 | 125 | 117 | 263 / 351 |
| MyOS2:180:U180-01 | 维持技术待证 | 126 | 118 | 264 / 352 |
| MyOS2:180:U180-02 | 维持技术待证 | 127 | 119 | 265 / 353 |
| MyOS2:181:U181-01 | 维持技术待证 | 128 | 120 | 266 / 354 |
| MyOS2:181:U181-02 | 维持技术待证 | 129 | 121 | 267 / 355 |
| MyOS2:182:U182-01 | 维持技术待证 | 130 | 122 | 268 / 356 |
| MyOS2:182:U182-02 | 维持技术待证 | 131 | 123 | 269 / 357 |
| MyOS2:183:U183-01 | 维持技术待证 | 132 | 124 | 270 / 358 |
| MyOS2:183:U183-02 | 维持技术待证 | 133 | 125 | 271 / 359 |
| MyOS2:184:U184-01 | 维持技术待证 | 134 | 126 | 272 / 360 |
| MyOS2:184:U184-02 | 维持技术待证 | 135 | 127 | 273 / 361 |
| MyOS2:184:U184-03 | 维持技术待证 | 136 | 128 | 274 / 362 |
| MyOS2:185:U185-01 | 维持技术待证 | 137 | 129 | 275 / 363 |
| MyOS2:185:U185-02 | 维持技术待证 | 138 | 130 | 276 / 364 |
| MyOS2:186:U186-01 | 维持技术待证 | 139 | 131 | 277 / 365 |
| MyOS2:186:U186-02 | 维持技术待证 | 140 | 132 | 278 / 366 |
| MyOS2:186:U186-03 | 维持技术待证 | 141 | 133 | 279 / 367 |
| MyOS2:187:U187-01 | 维持技术待证 | 142 | 134 | 280 / 368 |
| MyOS2:187:U187-02 | 维持技术待证 | 143 | 135 | 281 / 369 |
| MyOS2:188:U188-01 | 维持技术待证 | 144 | 136 | 282 / 370 |
| MyOS2:188:U188-02 | 维持技术待证 | 145 | 137 | 283 / 371 |
| MyOS2:189:U189-01 | 维持技术待证 | 146 | 138 | 284 / 372 |
| MyOS2:189:U189-02 | 维持技术待证 | 147 | 139 | 285 / 373 |
| MyOS2:190:U190-01 | 维持技术待证 | 148 | 140 | 286 / 374 |
| MyOS2:190:U190-02 | 维持技术待证 | 149 | 141 | 287 / 375 |
| MyOS2:191:U191-01 | 维持技术待证 | 150 | 142 | 288 / 376 |
| MyOS2:191:U191-02 | 维持技术待证 | 151 | 143 | 289 / 377 |
| MyOS2:192:U192-01 | 维持技术待证 | 152 | 144 | 290 / 378 |
| MyOS2:192:U192-02 | 维持技术待证 | 153 | 145 | 291 / 379 |
| MyOS2:193:U193-01 | 维持技术待证 | 154 | 146 | 292 / 380 |
| MyOS2:194:U194-01 | 维持技术待证 | 155 | 147 | 293 / 381 |
| MyOS2:195:U195-01 | 维持技术待证 | 156 | 148 | 294 / 382 |
| MyOS2:196:U196-01 | 维持技术待证 | 157 | 149 | 295 / 383 |
| MyOS2:197:U197-01 | 维持技术待证 | 158 | 150 | 296 / 384 |
| MyOS2:198:U198-01 | 维持技术待证 | 159 | 151 | 297 / 385 |
| MyOS2:199:U199-01 | 维持技术待证 | 160 | 152 | 298 / 386 |
| MyOS2:200:U200-01 | 维持技术待证 | 161 | 153 | 299 / 387 |
| MyOS2:201:U201-01 | 维持技术待证 | 162 | 154 | 300 / 388 |
| MyOS2:202:U202-01 | 维持技术待证 | 163 | 155 | 301 / 389 |
| MyOS2:203:U203-01 | 维持技术待证 | 164 | 156 | 302 / 390 |
| MyOS2:204:U204-01 | 维持技术待证 | 165 | 158 | 303 / 391 |
| MyOS2:205:U205-01 | 新增技术待证 | 167 | — | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 本次开放文档 | — | — | 本席原笔 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 本次开放文档 | — | — | 本席原笔 |

U204-01 仍须获准的同一 CPU、构建、装入对象、两次入口和掩码写前/清后/置后证据。U205-01 须 Owner 授予相应实态取证权限，并能关联同一构建与装入对象、同一 dentry/inode、实际入口、前后操作表、缓存、类型及读写时序。以上 55 项继续为 needs_evidence。

本席远端写入次数与重试次数均为零。X16 依本原笔办理采纳，后继设计待主线派单。205 裁定与 276 合同发表并经 G04 回读后才计 5/5，并在 206 作者派发前暂停。

具名签署　MYOS2-LEAD-002-CODEX-REVIEW-205 · 01a278cd-8f9a-7543-be37-4a50658e4211 · gpt-6.2-astra / max · UNATTESTED · 2026-12-15T16:44:53+08:00。
