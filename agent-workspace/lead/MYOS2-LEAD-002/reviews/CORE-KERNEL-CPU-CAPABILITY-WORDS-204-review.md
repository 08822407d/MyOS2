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
- agent-workspace/lead/MYOS2-LEAD-002/274-kernel-cpu-capability-words-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md
open_questions:
- CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 待逐笔补正冻结 DOT 边取值定位。
- MyOS2:204:U204-01 及 53 项承接技术待证按各项权限与同实例证据条件重开。
followup_id: CORE-KERNEL-CPU-CAPABILITY-WORDS-204
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a27870-0ac7-79a3-8794-b1e008e5ce21
    canonical: MYOS2-LEAD-002-CODEX-EXEC-64
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2788d-d435-7351-be26-848a5491338e
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-204
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a278a5-8c04-7480-974d-95d277d88bc5
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-205
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-64
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-204
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-205
published_by: MYOS2-A-X16
reviewed_exec_short12: 37f4f7283f87
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 5/5/0
independent_recheck_P6: 5/5/0
independent_report_sha256_short12: f998758c71dc
designed_contract_sha256_short12: 92554b1c1a81
D00:
- R204-01
closed_items:
- R203-01
- R203-02
- R203-03
- R203-04
- R203-05
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第204批独立技术裁定与主线采纳

第 204 批 8 个单案、3 个复探在两路各复得 242 个能力末字及 22 个旁字段末值，589 写、203 变。每图 120 格、70 正、50 零、406 次，独取样本各 45/26/19/152。五项 R203 签闭；B 图 47 笔来源指针的根须补正。审后 66/1/54。

采纳 REVIEW-204 对 37f4f7283f87 的具名裁定。技术为 PASS_BOUNDED_SOURCE_MODEL，正式为 RETURN_DOCUMENTATION。作者及独审 P6 均为 5/5/0。两路每路 176 个单案末字、66 个复探末字及 22 个旁字段末值相符，两图各 120/70/50/406，样本各 45/26/19/152。R203-01、R203-02、R203-03、R203-04、R203-05 五项文档签闭。D00 仅 CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01，证据件 B 的 2 个首末定位和 45 笔样本来源指针引用未登记的根。按实体边 record 可独立核回全部数值。后继追加更正并以同一冻结成品逐笔核闭。以已闭文档、开放文档、技术待证排列，作者冻结 61/5/54，独审后 66/1/54。完整本地 P9 与项目运行均为 NOT_RUN。

MYOS2-LEAD-002-CODEX-EXEC-64 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7726860734)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-204 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-205 提交[后继合同](../275-kernel-dentry-type-state-contract.md)。

以下为独审原件，SHA-256 短12 为 `f998758c71dc`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-CPU-CAPABILITY-WORDS-204
batch: 204
record_type: independent_review_original
evidence_class: 固定源码、原回包、普通值复算与具名裁定
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-204
reviewer_task_id: 01a2788d-d435-7351-be26-848a5491338e
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
coordinator_model_per_owner: gpt-6.3-astra / ultra
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-64
reviewed_author_task_id: 01a27870-0ac7-79a3-8794-b1e008e5ce21
author_model_per_owner: gpt-6.2-sol / max
contract_designer: MYOS2-LEAD-002-CODEX-DESIGN-204
designer_task_id: 01a2785b-b885-7d12-bc4f-e52cfbd41e53
date: '2026-12-15'
date_timezone: Asia/Shanghai
status: final
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
actual_release_short12: 966254729c45
reviewed_exec_short12: 37f4f7283f87
parent_exec_short12: a057d8d960e4
read_channel: mixed
read_channel_detail: 本机固定 Git 对象、保存的 PR 与对象回包、本人分段原生返回。
inputs_read:
- 工作令及第31条28项规约原文
- Owner在X16恢复五批的原令和实际派单
- 274及203采纳、检查点和署名原件
- 273原题、203六件和202旧图
- 固定time源码及两种master金丝雀
- 204首次G00、六件、X16与作者G04及停笔
bounded_technical: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_p6: 5/5/0
review_p6: 5/5/0
author_freeze:
- 61
- 5
- 54
independent_disposition:
- 66
- 1
- 54
D00:
- CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01
- 54 个技术待证按各项授权和同实例证据条件重开。
---

# 第 204 批独立核收意见

技术裁定 **PASS_BOUNDED_SOURCE_MODEL**。8 个单案、3 个复探，每案 22 个能力字和两个旁字段，与两路成品相合。正式裁定 **RETURN_DOCUMENTATION**。B 图的成品值可由物理行逐格重取；证据件有 47 个指向 B 原格的指针缺少可解析的根。

本人签闭五项 R203。按已闭文档、开放文档、技术待证排列，203 作者冻结 58/3/53，203 采纳 61/5/53，204 作者冻结 61/5/54，本次独审 **66/1/54**。唯一开放文档为 **CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01**。阶段 2 的完整本地 P9 与项目运行均为 NOT_RUN。

## 身份、读账与发表字节

执行依据为 MyOS2 工作令及 Owner 在 X16 的现行决定。原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 恢复 201–205。本人 REVIEW-204（01a2788d-d435-7351-be26-848a5491338e，gpt-6.2-astra / max）独审。274 由 DESIGN-204（01a2785b-b885-7d12-bc4f-e52cfbd41e53，gpt-6.2-astra / max）签署，作者 EXEC-64（01a27870-0ac7-79a3-8794-b1e008e5ce21，gpt-6.2-sol / max）编写六件。MYOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）协调、采纳及发表。客户端与档位据本机订阅和注册回包，后台认证 UNATTESTED。 [工作令第 31 条](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L603-L610) [204 权责](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/274-kernel-cpu-capability-words-contract.md#L237-L255)

本席 28 项规定原文分 13 段全部回传并逐段另次确认，读账摘要 d65abd085aea。含 16 项项目规约、工作令 L1–610、MyOS2 采用的 MA 1.1-r10.359 共用全文及配套、Mne 指定局部；末次读至第 27 项 L572，缺段 0。正式发表 lead 966254729c45 的 274 为 86,061 字节/406 LF（e9a1656885d0），203 采纳件为 45,260/273（3f312ed175c3），检查点为 10,865/180（febcdffb05d8）。REVIEW-203 具名原笔 40,408/179（faa0515f82b9）在外层仅出现一次，自实际 L95 开始。原 L165–167 为外层 L259–261，L171–175 为外层 L265–269，L177 为外层 L271。 [274 承接](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/274-kernel-cpu-capability-words-contract.md#L239-L243) [203 具名原笔](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md#L259-L273) [同轮检查点](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-cpu-cache-geometry203-reviewed-cpu-capability-words204.md#L1-L20)

204 首次 G00 为上海 14:45:51。完整 lead/exec/time/master 各按 ref、commit、tree 核回，非树项 2,001/2,548/1,107/1,256。旧 exec 无本批目录及六个候选路径，锁空闲。PR16 OPEN/Ready、PR17 OPEN/Draft，均未合并。首次顶评分别 41/0 与 100/100/100/100/9/0，行评各 0，reviews 为 1/0 与 30/0；450 正标记各一次、656 负标记各零次。 [两次首次 G00 的原值及出处](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/MANIFEST.md#L72-L116)

执行提交 37f4f7283f87 的唯一父为 a057d8d960e4，只增六件共 2,084,569 字节。逐树比对旧 2,548 个路径、类型、模式和对象，执行新树 2,554 项。固定 Git 原字节与作者原稿、发表候选、活动检出、两次独立捕获的固定 Contents、活动 Contents 及 API Blob 相同。X16 在上海 15:12:54 核回，EXEC-64 在 15:13:46 亲取 G04 并停笔，作者凭据 ce90d057fa49，停笔件 e881bec2cc67。此时 PR17 顶评尾页 10/0，451 正各唯一、655 负各零。作者原收据由 X16 代发。 [发表原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7726860734)

| 固定执行原件 | Blob 短12 | SHA-256 短12 | 字节 | LF |
|---|---|---|---|---|
| [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/MANIFEST.md) | 656f74c28ae0 | b842f165a0b5 | 210363 | 158 |
| [kernel-cpu-capability-words.md](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words.md) | ff54ce34d364 | e7b8c123b603 | 117443 | 141 |
| [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/facts-and-boundaries.yaml) | 87e803782f20 | c6b48c6be430 | 716236 | 2044 |
| [kernel-cpu-capability-words-paths.dot](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot) | 2b76461b7c97 | 9fa4872c266d | 716770 | 1252 |
| [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml) | 0c80e8b70623 | 0ac02c128bf1 | 121409 | 159 |
| [evidence.md](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md) | d7fc8bd5f07c | 153edc5a8cf1 | 202348 | 243 |

## 固定源码与十一案复算

从原枚举逐个排除注释项，启用下标 0–20。NCAPINTS=21、NBUGINTS=1，额外字为 21。cpuinfo_x86_s 的匿名 union 有 __u32 数组与 ulong 对齐成员；两张 __u32 掩码表有相同的上界和源声明对齐属性。basic 为 int，7.0.EAX 与扩展叶各门用无符号原字，power 为 int，题给所选 EDX 在可表示范围。 [类型别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_type_declaration_arch.h#L5-L7) [字段及 union](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L35-L62) [枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L7-L36) [字数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L375-L376) [两表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L123-L125)

源序原写按“叶.寄存槽→目的”核回。01.ECX/EDX→4/0，06.EAX→14，07/0.EBX/ECX/EDX→9/16/18，07/1.EAX→12，0D/1.EAX→10。扩展 00.EAX 总写 extended，01.ECX/EDX→6/1，07.EBX→17，同一次 07.EDX→power 和 20，08.EBX→13，0A.EDX→15，1F.EAX→19。每字按位号 0 至 31，先清后置。 [掩码与基本叶](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L181-L223) [扩展叶及末调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L266) [四寄存槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_types_arch.h#L89-L98)

由 274 的案、候选组与寄存槽公式独立构造四元组，唯 7.0 与扩展 00 的 EAX 依案表替换。一路按源码重放每个实际写，另一路按目的字逆查末个有效生产者，用整除/余数逐位重建 32 位的清后、置后值。逐一比 121 候选组/路的入参、四槽、消费、旁路及真实调用数，176+66 末字/路、22 个旁字段末值/路。两路共 484 个逐字记录；B 的 242 组六条 32 位串均相合。每路 65 次调用。叶写能力字 88 次、旁字段 17 次，清置各 242 次。相应值变 80、15、47、61，计 589 写、203 变、386 等值写。 [题值及判据](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/274-kernel-cpu-capability-words-contract.md#L259-L295) [作者实值](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words.md#L43-L58)

| 案 | 调用 | 原字写 | 旁写 | 清变/置变 | 全写/值变 | 入至末改变字数 | 末 extended/power（十六进制） | 末数组短摘要 |
|---|---|---|---|---|---|---|---|---|
| C01 | 1 | 0 | 1 | 0/0 | 45/1 | 0 | 7FFFFFFF/000007D1 | d493aa6b743a |
| C02 | 2 | 2 | 1 | 6/7 | 47/16 | 8 | 80000000/000007D2 | ea5f653f8af1 |
| C03 | 4 | 5 | 1 | 5/7 | 50/18 | 10 | 80000001/000007D3 | db63a8281496 |
| C04 | 6 | 10 | 2 | 0/0 | 56/12 | 10 | 80000007/10408303 | d5505ea37735 |
| C05 | 8 | 12 | 2 | 6/7 | 58/27 | 13 | 80000008/10508303 | 33ba01b0dd92 |
| C06 | 9 | 13 | 2 | 6/7 | 59/28 | 14 | 8000000A/10608303 | 96eb187e9c56 |
| C07 | 11 | 15 | 2 | 6/7 | 61/30 | 16 | 8000001F/10708303 | ed659a265641 |
| C08 | 9 | 12 | 2 | 6/6 | 58/26 | 14 | 80010000/10808303 | 6800c95cda95 |
| R01 | 2 | 2 | 1 | 5/6 | 47/14 | 2 | 80000000/10708303 | d0deb93e1f80 |
| R02 | 2 | 2 | 1 | 1/7 | 47/11 | 7 | 80000000/10708303 | 43a4be2a4603 |
| R03 | 11 | 15 | 2 | 6/7 | 61/20 | 0 | 8000001F/10708303 | ed659a265641 |

末数组按索引递增，将每个无符号字编码为小端 4 字节，对这 88 字节取 SHA-256 短12。C01 的 basic=−1，仅取扩展 00。C04 的 7.0.EAX=0，C05 为 1；C05 的槽 12 接受原写再由 T 全清。C07/C08 最高扩展叶为 8000001F/80010000；C07 的槽 1、6 来自扩展 01，C08 保留两槽入字，后续扩展 07/08/0A/1F 数值门均选中。C07 的扩展 07.EDX=10708303 给 power 和槽 20，槽 20 清后 00008303、置后 80008303。槽 21 即使无叶写，仍从 4007156C 经 T 到 C0071501。 [手工对照点](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words.md#L85-L91)

R01/R03 携带本路 C07 返回。R02 由完整入口清 22 字与 extended，cpu_detect 取叶 0 刷新 basic=1，power 在该投影保留。R01/R02 有 19 个返回字不同，槽 1 分别 10707303/00000000，槽 21 分别 C0071501/80000001。二者返回 extended/power 均为 80000000/10708303。R03 的全部末字和旁字段都等于入口；槽 13 从 10709105 经 10709101、10709100 回到 10709105。早期清数组在注释中，完整入口清零为活动语句。后部二次强制应用、跨 CPU 交集和 bug 字传播注释在截点之外。 [早期入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L309-L321) [generic_identify](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L363-L370) [完整入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L384-L406) [后部注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L467-L487) [同一启动对象](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L499-L506)

声明臂依 #ifdef DEBUG，定义臂依 defined(ARCH_PROCESSOR_DEFINATION) || !(DEBUG)。只就头内文字且无实现宏，DEBUG 未定义、定义为零、定义非零，分别为 声明关/定义开/前缀 static inline、声明开/定义开/空前缀、声明开/定义关/空前缀。实现文件先定义实现宏再包含头。本处 __cpuid 别名位于声明臂。cpuid 写 ECX=0，cpuid_count 写指定 count，EAX 都取 op；EAX/EDX 包装器各在一次四槽委托后返回对应一槽。 [声明与别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L13-L49) [定义臂及 native 四槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L64-L111) [各包装器体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L166-L220) [实现文件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.c#L1-L2) [前缀](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16)

## 双图、原句与开放文档

从 A 的 graph_nodes/graph_edges 读取节点与边；从 B 的实际 DOT 解码每条外层边、id 与 record 属性。各 9 节点、15 边、8 个不同源及 8 个不同目标，5 对平行边，入口 F、唯一终点 R。每案入场与返回各 1，其他节点入出相等。C01/C08 各 8 正/7 零/50 次，均绕过 V，V 的两条出边各零。其余六案各 9 正/6 零/51 次。循环 e13、e14 各 22 次，e15 在 i=22 返回。两全图各 120 格、70 正、50 零、406 次。另从两份成品各取 C02/C05/C08 各 15 边，分别为 45 格、26 正、19 零、152 次。逐格核连接、条件、源指针、计数、旁路，按原 23 次条件检查和 22 个清置步骤核回循环操作数。 [合同图判据](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/274-kernel-cpu-capability-words-contract.md#L299-L315) [A 原图](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/facts-and-boundaries.yaml#L1819-L2044) [B 实际有向图](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot#L1227-L1252) [四组计量](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L133-L138)

**CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01　OPEN，签署人 MYOS2-LEAD-002-CODEX-REVIEW-204。** 证据件 L34 的 /frozen_graph_versions/B/reading_zones 有两个首末原格定位，L197–241 的 45 个 B 样本各有一个 origin.pointer。47 笔均写 /graph_edges/<边号>/coordinates/<案>。冻结 B 头部有 cases，无 graph_edges；每条边的 record 解码后直接有 edge、source_node、target_node、condition、contract、coordinates。全文无该逻辑根的声明或边 ID 到该根的映射。从这两个实存根逐笔解析，47 笔均失败。依 id 选实际边记录并从 /coordinates/<案> 取值，47 笔均成功。A 的对应 47 笔从实际事实件根均能直接解析。B 的 /cases 操作数指针、物理行及字节摘要均能复算。 [首末定位](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L34) [45 个 B 原指针](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L197-L241) [B 原边](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot#L1237-L1251)

例如证据 L197（ad7ae1d0d03f）指 B L1237（1624a21c6586），e01 的 record 内 /coordinates/C02 可取得 F→V、1 次。L209 指 B L1249（7ac7318c2bb0），e13 为 L→B、22 次。L241 指 B L1251（37fe42270bdf），e15 为 L→R、1 次。后继文档应给出边 ID 加记录内指针，或明确定义并验证实际 15 条边到逻辑根的映射。签闭条件为从冻结 DOT 的原记录逐笔复开两个首末定位及 45 个样本来源，核物理行、原字节摘要、案、端点与计数。 [首格](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L197) [循环格](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L209) [返回格](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L241)

逐字重取 5 个标签后紧跟的原窗，均在所标符号定义体内，制表符、空行、标点、LF 与声明用途一致。作者与独审 P6 均为 5/5/0。 [冻结五窗](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L36-L104)

| 窗 | 定义体及固定行 | 字节/LF/TAB | 行段短摘要 | 实证用途 |
|---|---|---|---|---|
| Q1 | [get_cpu_cap L212–215](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L212-L215) | 171/4/10 | 5f0d7e0a2fc2 | 7/1 调用、EAX 写槽 |
| Q2 | [get_cpu_cap L227–231](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L227-L231) | 131/5/5 | efcb8b2228fb | 扩展级别写回与双门 |
| Q3 | [get_cpu_cap L240–244](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L240-L244) | 164/5/8 | 1989a0c29f3c | 一次返回、EBX 及两处 EDX |
| Q4 | [apply_forced_caps L183–185](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L183-L185) | 140/3/5 | 89fb23f39a1e | 循环内每字先清后置 |
| Q5 | [cpuid_count L182–184](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L182-L184) | 63/3/9 | 4ff376c95762 | op/count 及四槽委托 |

## 五项 R203 逐项签署

以下各项均由 MYOS2-LEAD-002-CODEX-REVIEW-204 独立签闭。每个结论保留 203 作者冻结时的状态、原具名独审以及现行重开条件。若出现与原件、证据内容、作用时点或所据范围冲突的新证据，按相应 ID 重开。 [203 独审原签](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md#L265-L271) [204 作者待判五行](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L98-L102)

**CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01　CLOSED。** 用 273 重建四个 P 截点并对旧两路与本批勘误。P02 早期数组未由活动语句清零，槽 13 的旧字可为 0 或 11223344；同一次 EBX 写分别会改变或保持。P04 完整入口先清全数组，L249 前各可能能力槽为 4、0、14、9、16、18、12、10、6、1、17、20，均未写 13，所以 0→11223344、changed=true。P02/P04 的位宽由另一笔 08 的 EAX 决定，273 未给 L266 使用的两表，掩码后槽值均为 unknown。P01/P03 两笔 08 均旁路。 [273 探测案](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L206-L219) [旧 A/B 原案](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L69-L83) [写槽及强制应用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L247-L266) [补正实值](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words.md#L99-L105)

**CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02　CLOSED。** 旧索引十个共用署名定位均落各原 JSON 的 L1 开括号。重开三条直接原评各 L3/5/8/31、四 ref 的 L2/6/7、两 PR 各自的 ID、URL、账户、正文、head/base、draft/merged、标记原账的实际条目。三条正文行短摘要依次 72f82156db73、bac5562f5e2b、552a3183b961。分别支持 EXEC-62 著/X16 代发，REVIEW-202 与 DESIGN-203 分责/X16 采纳发表，及链接导航。API 账户为 08822407d。203 首次 G00 上海 13:37:23，四树 1,998/2,542/1,107/1,256。PR16/17 正文 UTF-16 长度 65,532/65,507，指纹 3c8e3dd980873053/e242a2cbaab799f2。两 PR 顶评 40/0 和 100/100/100/100/7/0，行评各零、reviews 1/0 与 30/0。436 个正标记各唯一、615 个负标记各零。补据 L200–205 六名、L207/209 当席零命中及锁、L211–212 两个计数均核回。203 作者发表后 437/614、PR17 第五页 8。修后索引分别给出实值、元数据及原署，区分 PR base 与 direct master。 [旧用途](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md#L33-L42) [十份原包的修后实值](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/MANIFEST.md#L94-L116) [202 作者原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7723966447) [202/273 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7724767467) [导航原评](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7724770169)

**CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03　CLOSED。** 索引和主表各自从结构化记录与可见段重开旧人读表 L44–51、L61–64 的 12 个实际值行，对题面、旧 A/B 与现行两件。各自复计两张 203 全图 80/48/32/48、样本 40/22/18/22；两张 202 全图 108/69/39/868、样本 48/26/22/402，四数依次为格/正/零/穿越。每张 202 图的级别路径补正数为全图 28、样本 18；E203 L320–327 八行与原格相同。单独核 D203 L32 的冻结 58/3/53、L95–97 三笔当时开放与各重开规则，再回 203 原独审 L165–167、外层 L259–261 的三笔签闭，审后为 61/5/53。 [旧人读值](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L44-L64) [旧八项计量](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L320-L327) [旧三项状态](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L95-L97) [索引可见值](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/MANIFEST.md#L118-L157) [主表可见值](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words.md#L107-L137)

| 旧案 | 缓存 KiB / TLB 4K 页 / 物理位 / 虚拟位 / 缓存位 | P 扩展级别 |
|---|---|---|
| G01 | 321 / -7 / 37 / 51 / 37 | — |
| G02 | 54 / 0 / 47 / 57 / 47 | — |
| G03 | 837 / 1401 / 40 / 49 / 40 | — |
| G04 | 837 / 1401 / 40 / 49 / 40 | — |
| G05 | 0 / 0 / 36 / 48 / 36 | — |
| G06 | 2560 / 1401 / 48 / 57 / 48 | — |
| G07 | 65535 / 8190 / 0 / 0 / 0 | — |
| G08 | 1 / 3 / 1 / 255 / 1 | — |
| P01 | 700 / 41 / 36 / 48 / 36 | 80000005 |
| P02 | 4096 / 77 / 48 / 57 / 48 | 80000008 |
| P03 | 0 / 0 / 36 / 48 / 36 | 80000007 |
| P04 | 0 / 5 / 0 / 0 / 0 | 80000008 |

**CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04　CLOSED。** 旧延期件 P02 的四笔包装器用途引用未登记的 PR。新延期件注明旧名，在本件登记 WR（Blob 8bd348b75ba8、SHA-256 短12 b12d01c02c01、6,112 字节、280 LF），四份替代定位分别命中 L42–43（5f50fd7fa0ae）、L190–196（bd648ad81684）、L171–173（54a57aa7aeac）两次。P02 的扩展 00 只知 EAX=80000008；cap08 四字 CAFE1122/11223344/55667788/99AABBCC 取 EBX，width08 的 DEAD3930/B1B1B1B1/C2C2C2C2/D3D3D3D3 取 EAX。G06 缓存 4096→255→2560 KiB、TLB 77→0→1401 页、宽 48/57/48 位。P02 缓存 4096、TLB 77、宽 48/57/48。U203 的授权、同实例证据与按具证字段重开条件保留。 [旧见证](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L152) [声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L42-L43) [定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L190-L196) [两处输入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L171-L173) [本件四笔勘误](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L159)

**CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05　CLOSED。** 旧主表、事实和证据的 FEAT 原署均曾写 GPL-2.0-only。新三件各自版本表中，原头 L1 为“// source: linux-6.4.9”，L3 为“/* SPDX-License-Identifier: GPL-2.0 */”。全件 Blob 914664240c15、SHA-256 短12 77169b8cc87f、49,741 字节、911 LF。L1–5 行段为 d9a6965520e6，L3 为 8e13fa8ac739。L9 起枚举至 L22 是槽 13，CM L249 消费扩展 08.EBX。三份旧误署和新三件原署、定义及用途已分别核回。 [原署及枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L1-L22) [实用行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L247-L249) [主表](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words.md#L32-L36) [事实](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/facts-and-boundaries.yaml#L31-L37) [证据](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L32-L37)

## 协议、逐项继承与待证范围

| 协议 | 本席结果 |
|---|---|
| P1 | 六件逐字节扫描 40 个连续十六进制字符及私人绝对路径，命中各 0。base_snapshot 为 time（分支名）。 |
| P2 | 五个强制符号的原窗、函数体边界和所证明的具体用途全部核回，见上表。 |
| P3 | read_channel=mixed。time 的 options L41、panic L79 与历史 master e8e60cd19540 的对应字节相异。direct master 265f8a5a04cd 这两整个文件与 time 同 Blob；分支另由实际 ref、commit、tree 确认。历史 ASM 和 C 选项按各自原行读取。 |
| P4 | 已读 options_flags.cmake 的 Debug/Release 设置、头内守卫与源码注释。选支与缺项断言限定于固定版本、普通输入或已核回原件。 |
| P5 | 文中的结论取自固定仓内源码、合同及发表原件，真实硬件行为列为待证。 |
| P6 | 启动句与 conventions.md §1 第 2 条原字节一致，MANIFEST 的 5/5/0 与实际标签及本席回读一致。 |
| P7 | 按能证的普通值签署技术裁定，并逐例公开不能由所给原指针解析的情形。 |
| P8 | 新目录仅增六件。旧记录有具体原笔、差异及判闭条件，留置原件，另开本批勘误。 |
| P9 | 已核授权的固定字节、标签、来源、实值、图及发表回包。完整本地 P9 为 NOT_RUN。 |
| P10 | 六个公开载体为静态材料。DOT 按文本解析。编译、预处理、链接、项目脚本和 Graphviz 均为 NOT_RUN。 |
| P11 | 使用正式 274 原题、固定源码及既有具名核收源。第一波结论未充作技术事实。 |
| P12 | 核满 8 个 C、3 个 R、2 图、90 样本、5 引文、5 旧勘误及 120 个冻结全 ID，共 6 件。 |
| P13 | 按本机实际登记和对应原署分列 EXEC-64、REVIEW-204、DESIGN-204、X16。后台认证 UNATTESTED。 |

六件共登记 183 项来源版本，归并为 73 个不同来源。逐本件表解析 9,326 笔含源、行段与摘要的结构化使用（含重复），均命中原字节；716 笔引述的 literal 与原行相同。另核实际使用的声明、枚举、寄存槽、门、写入、原署和各处勘误。241 个固定 Git 文件链接及 119 个本批文件行链接重开。上述行段核同与 B 格来源指针的失配分别登记。 [协议原文](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L113)

以下逐行以全 ID 签署原有 61 笔文档与全部 54 笔技术项，五项新签闭及一项新开放已在前节单列。原 58 条闭项照原有状态、已有署名和重开条件维持；三条原 R202 按 REVIEW-203 的实际签闭维持。53 个旧技术项分别与 D203 原记录比全 ID、状态、重开条件及有载明的权限、原见证和证据边界。技术行的裁定适用其对应原条件。 [旧账](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L32-L152) [现行全账及逐条原出处](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L33-L159)

| 原已闭文档全 ID | 本席签署 | D204 实值行 |
|---|---|---|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持原已闭 | 36 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持原已闭 | 37 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持原已闭 | 38 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持原已闭 | 39 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持原已闭 | 40 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持原已闭 | 41 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持原已闭 | 42 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持原已闭 | 43 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持原已闭 | 44 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持原已闭 | 45 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持原已闭 | 46 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持原已闭 | 47 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持原已闭 | 48 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持原已闭 | 49 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持原已闭 | 50 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持原已闭 | 51 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持原已闭 | 52 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持原已闭 | 53 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持原已闭 | 54 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持原已闭 | 55 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持原已闭 | 56 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持原已闭 | 57 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持原已闭 | 58 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持原已闭 | 59 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持原已闭 | 60 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持原已闭 | 61 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持原已闭 | 62 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持原已闭 | 63 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持原已闭 | 64 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持原已闭 | 65 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持原已闭 | 66 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持原已闭 | 67 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持原已闭 | 68 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持原已闭 | 69 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持原已闭 | 70 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持原已闭 | 71 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持原已闭 | 72 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持原已闭 | 73 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持原已闭 | 74 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持原已闭 | 75 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持原已闭 | 76 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持原已闭 | 77 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持原已闭 | 78 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持原已闭 | 79 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持原已闭 | 80 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持原已闭 | 81 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持原已闭 | 82 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持原已闭 | 83 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持原已闭 | 84 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持原已闭 | 85 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持原已闭 | 86 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持原已闭 | 87 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持原已闭 | 88 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持原已闭 | 89 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持原已闭 | 90 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持原已闭 | 91 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持原已闭 | 92 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持原已闭 | 93 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持原已闭 | 94 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持原已闭 | 95 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持原已闭 | 96 |

| 技术待证全 ID | 本席签署 | D204 实值行 |
|---|---|---|
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证及本项门槛 | 104 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证及本项门槛 | 105 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证及本项门槛 | 106 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证及本项门槛 | 107 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证及本项门槛 | 108 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证及本项门槛 | 109 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证及本项门槛 | 110 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证及本项门槛 | 111 |
| MyOS2:178:U178-01 | 维持技术待证及本项门槛 | 112 |
| MyOS2:178:U178-02 | 维持技术待证及本项门槛 | 113 |
| MyOS2:178:U178-03 | 维持技术待证及本项门槛 | 114 |
| MyOS2:178:U178-04 | 维持技术待证及本项门槛 | 115 |
| MyOS2:179:U179-01 | 维持技术待证及本项门槛 | 116 |
| MyOS2:179:U179-02 | 维持技术待证及本项门槛 | 117 |
| MyOS2:180:U180-01 | 维持技术待证及本项门槛 | 118 |
| MyOS2:180:U180-02 | 维持技术待证及本项门槛 | 119 |
| MyOS2:181:U181-01 | 维持技术待证及本项门槛 | 120 |
| MyOS2:181:U181-02 | 维持技术待证及本项门槛 | 121 |
| MyOS2:182:U182-01 | 维持技术待证及本项门槛 | 122 |
| MyOS2:182:U182-02 | 维持技术待证及本项门槛 | 123 |
| MyOS2:183:U183-01 | 维持技术待证及本项门槛 | 124 |
| MyOS2:183:U183-02 | 维持技术待证及本项门槛 | 125 |
| MyOS2:184:U184-01 | 维持技术待证及本项门槛 | 126 |
| MyOS2:184:U184-02 | 维持技术待证及本项门槛 | 127 |
| MyOS2:184:U184-03 | 维持技术待证及本项门槛 | 128 |
| MyOS2:185:U185-01 | 维持技术待证及本项门槛 | 129 |
| MyOS2:185:U185-02 | 维持技术待证及本项门槛 | 130 |
| MyOS2:186:U186-01 | 维持技术待证及本项门槛 | 131 |
| MyOS2:186:U186-02 | 维持技术待证及本项门槛 | 132 |
| MyOS2:186:U186-03 | 维持技术待证及本项门槛 | 133 |
| MyOS2:187:U187-01 | 维持技术待证及本项门槛 | 134 |
| MyOS2:187:U187-02 | 维持技术待证及本项门槛 | 135 |
| MyOS2:188:U188-01 | 维持技术待证及本项门槛 | 136 |
| MyOS2:188:U188-02 | 维持技术待证及本项门槛 | 137 |
| MyOS2:189:U189-01 | 维持技术待证及本项门槛 | 138 |
| MyOS2:189:U189-02 | 维持技术待证及本项门槛 | 139 |
| MyOS2:190:U190-01 | 维持技术待证及本项门槛 | 140 |
| MyOS2:190:U190-02 | 维持技术待证及本项门槛 | 141 |
| MyOS2:191:U191-01 | 维持技术待证及本项门槛 | 142 |
| MyOS2:191:U191-02 | 维持技术待证及本项门槛 | 143 |
| MyOS2:192:U192-01 | 维持技术待证及本项门槛 | 144 |
| MyOS2:192:U192-02 | 维持技术待证及本项门槛 | 145 |
| MyOS2:193:U193-01 | 维持技术待证及本项门槛 | 146 |
| MyOS2:194:U194-01 | 维持技术待证及本项门槛 | 147 |
| MyOS2:195:U195-01 | 维持技术待证及本项门槛 | 148 |
| MyOS2:196:U196-01 | 维持技术待证及本项门槛 | 149 |
| MyOS2:197:U197-01 | 维持技术待证及本项门槛 | 150 |
| MyOS2:198:U198-01 | 维持技术待证及本项门槛 | 151 |
| MyOS2:199:U199-01 | 维持技术待证及本项门槛 | 152 |
| MyOS2:200:U200-01 | 维持技术待证及本项门槛 | 153 |
| MyOS2:201:U201-01 | 维持技术待证及本项门槛 | 154 |
| MyOS2:202:U202-01 | 维持技术待证及本项门槛 | 155 |
| MyOS2:203:U203-01 | 维持技术待证及本项门槛 | 156 |
| MyOS2:204:U204-01 | needs_evidence，同一对象两次能力探测及掩码实态 | 158 |

MyOS2:204:U204-01 的普通值见证为 C07/C08 的族门与数值门，从不同选支重取字、两掩码及末值；另有 R01/R02 槽 1、21 的分歧和相同两旁字段。实际复开须先取得对应权限，证据须能关联同一构建、翻译单元及装入对象，同一实际 CPU、结构体、两次真实入口、逐次叶/子叶与四输出槽、两表及写前/清后/置后/返回状态。只按具证的字、字段、选支或返回值复开。项目运行、VM/QEMU、真实 I/O 和安全测试均为 NOT_RUN。 [U204 见证及重开条件](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L158)

签署人 MYOS2-LEAD-002-CODEX-REVIEW-204，原生实例 01a2788d-d435-7351-be26-848a5491338e，gpt-6.2-astra / max。独审具名原件交 MYOS2-A-X16 核验、采纳及发表。
