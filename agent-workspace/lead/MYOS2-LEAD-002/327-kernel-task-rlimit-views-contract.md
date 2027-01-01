---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: task_rlimit_views_contract
evidence_class: 固定源码普通值、已发表六件、具名独审与原始签件
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-257
designer_task_id: 01a2c097-8565-7e13-98c3-dc9d2ae9202f
designer_turn_id: 01a2c097-8f77-72a3-87d1-bce33a241514
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-29'
signed_at: '2026-12-29T15:11:32.965625+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 4adde1f6674e
previous_release_short12: 22362563ee97
adopted_review_sha256_short12: b1ac2d428f6d
followup_id: CORE-KERNEL-TASK-RLIMIT-VIEWS-257
phase: 2
batch: 257
contract_number: 327
owner_order_turn: 01a2bf23-8e6e-7c83-bd01-0322ee910370
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
subscription: existing_only
status: final
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X18
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/326-kernel-pcie-ptm-clock-roles-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pnp-resource-flags255-reviewed-pcie-ptm-clock-roles256.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/evidence.md
- mykernel/include/uapi/asm-generic/resource.h
- mykernel/include/uapi/linux/resource.h
- mykernel/include/uapi/linux/fs.h
- mykernel/lock_IPC/signal/signal_types.h
- mykernel/sched/task/task_types.h
- mykernel/init/init_task.c
- mykernel/sched/task/task.h
- mykernel/arch/x86_64/include/asm/current.h
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/fs/vfs/file.c
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/include/linux/kernel/types.h
- mykernel/sched/sched_type_declaration.h
- mykernel/sched/task/task.c
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/include/linux/compiler/compiler.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/91-user-fd-control-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/191-user-exec-argument-vectors-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/199-user-exec-argument-limits-contract.md
- I256 具名原件 b1ac2d428f6d、采纳凭据 c2b350b92d1f
- 作者交回 1f3415a46d5a、实际 G04 2b9e430614c2、停笔 ede623ed4960
- 本人 28 项原生实读与工作令第 30、31 条
open_questions:
- R254-01 原始诊断、成员署时与报告署时逐项核回。
- R255-02 五个签前取数和正式出处分别实取。
- R256-01 去除伪签并重建 15 个有序原签。
- D00-254、D00-255、D00-256 按原序及单签复判。
- 指定活动构建、同次任务和 signal 及限额读者与采用仍待实物。
---

# 第 257 批任务资源限额的初值、读取对象与文件号上界

内核在信号对象中存有 16 对限额。看到一个数，还需要知道它属于哪个资源、哪个对象、软值还是硬值。第 257 批把初始化表、显式任务与当前任务的四个读取入口，以及文件号上界的一处消费合在同一批。读者可以沿定点源码回答三个问题。初始文件号软、硬上界为什么分别是 1024、4096？两个任务哪些读数可以指向同一字段？传给下一函数的上界是否仍是比较时的那个无符号长整型值？

## 入口与责任

MYOS2-A-X18 负责唯一协调与串行发表。Owner 在 X18 原处第 01a2bf23-8e6e-7c83-bd01-0322ee910370 轮直接授权 251–260。第 255 批封账后已依据同笔十批令另开 256–260。256 裁定、327 合同、检查点经实际发表及 G04 后计新组 1/5、本代 16/20。257 正常待另派，READY_FOR_DISPATCH，作者与独审均 UNASSIGNED，首 G00 为 NOT_TAKEN，首项 NOT_STARTED，结果目录 NOT_CREATED，业务写者 []。第 260 批裁定、261 合同和检查点发表回读后停在 261 作者派发前，等 Owner 新令。继续有任务则 260、280 批收尾时交接，300 或提前全部完成时停止。此前 X17/X16/X15/X14/C13/C12 各计 20/20/10/22/1/9。

MA 1.1-r10.359 和工作令第 30、31 条适用。每席独立亲读 28 项并逐段确认到末段，另从实际发表提交读 327 合同、同轮 256 裁定含具名独审全文、检查点，完整原生返回须可复开。压缩或恢复时先只读核本人实读进度、最后完整返回、断点和最新后决，单独返回再办。实派作者完成上述内容后亲自首次 G00，保留 217 先 G00 的历史时序和 218 起的现行顺序。X18 可见 gpt-6.3-astra / ultra，作者 gpt-6.2-sol / max，独审与设计各 gpt-6.2-astra / max。各席只用现有订阅，后台认证 UNATTESTED。

## 已核实的第 256 批

本席 28 项分 13 段全数确认，末段第 28 项至 L572。本人读账 9922f787f488。固定主线 refs/heads/agent/MYOS2-LEAD-002 @ 22362563ee97。下表列本席完整原生返回的物理行段及返回序号。AD255 的 I255 内稿在外层 L91–561 唯一逐字嵌入，149022 字节、Blob ef6973a364b8、含尾短签 65fe2987a67f。I256 为本次已采纳的独审原稿，待与本合同同轮发表。

| 原件 | 字节/LF/CR/TAB/含尾短签 | Blob | 整段回读行 @ 原生序号 |
| --- | --- | --- | --- |
| C326 | 38607/276/0/0/962f213241b2 | be79928b2df9 | L1–276@126 |
| AD255 含 I255 | 153421/561/0/0/d0912bbfada3 | f0862c177dce | L1–312@131，L313–407@136，L408–500@141，L501–561@147 |
| K255 | 15214/221/0/0/625300d0cbb6 | 3742d4d49f1f | L1–221@147 |
| I256 | 160544/479/0/0/b1ac2d428f6d | 60a3ad84b118 | L1–234@170，L235–324@177，L325–404@182，L405–479@187 |

执行分支 refs/heads/claude/dazzling-cori-q0dnyt @ 4adde1f6674e，唯一父 b4b1e59d86a4。作者 EXEC-116 于上海 14:06:08 首取 G00，14:31:18.969015 交回。主线执行 G04 于 14:36:39，同一作者另轮于 14:38:34 实际回读，14:38:45.090000 停笔。PR17 交付回执 8176867221，作者交回、G04、停笔字节短签依次为 1f3415a46d5a、2b9e430614c2、ede623ed4960。2860 个旧非树对象全保留，主线/执行/time/直接 master 计 2157/2866/1107/1256。PR16/17 的 issue 评论 93/514、reviews 1/30、行评 0/0，均至空页。正文 UTF-16 长 65532/65507，正文指纹 3c8e3dd980873053/e242a2cbaab799f2，四字段指纹 d80ddfcb597a96c0/ccf4d23998200e2d。

本席对固定提交、作者候选、主线收件、执行检出、作者与主线两套固定/活动 Contents、API Blob 比对全部 5520096 字节。D 的超长 Contents 另使用对应完整字节。下表给出每件实际用到的原文。五数依次为字节、LF、CR、TAB 和含行尾 SHA-256 短 12。

| 256 件 / 文件 | Blob | 含尾五数 | 实际消费 |
| --- | --- | --- | --- |
| M / MANIFEST.md | 01e3780d3741 | 33832/587/0/0/6c2991788f2a | L497–509、L511–553、L555–587。六件冻结身份和真实签前取数、各次原生定位 |
| T / kernel-pcie-ptm-clock-roles.md | 0cd04a16077c | 18297/643/0/0/c1f20e8b2dc4 | L603–611、L613–639、L641–643。18 案两端结果和原图行、作者补证用途 |
| A / facts-and-boundaries.yaml | 8ca2489000c4 | 248511/740/0/0/26cdf044169e | L474–486、L487–523、L525–740。12 边、36 个端记录、216 格键和值 |
| B / kernel-pcie-ptm-clock-roles-paths.dot | 649f48f9a66f | 304964/744/0/0/fa8f039989a6 | L473–488、L492–527、L528–743。原箭头、端记录、216 份独立转义载荷 |
| D / deferred-findings.yaml | 23173cb97657 | 4299343/31656/0/0/9b8de417f5a4 | L24857–26118、L26527–26670、L30928–31032、L31034–31188、L31395–31399、L31428。成员补证、技术首根、105 旧根、155 首诊、五次样和署时索引 |
| E / evidence.md | 0189925fc493 | 615149/1794/0/83/da0c5184cda3 | L1351–1574、L1575–1607、L1609–1708、L1710–1794。所有配对格、实际槽用途、历史补证、Q 与 O 原文及探针 |

I256 具名 MYOS2-LEAD-002-CODEX-REVIEW-256，任务 01a2c086-2a91-7150-b7a9-72a6f272206d，轮 01a2c086-41a8-7983-bede-eb04885e0be4。原报告签 c679266666ba，原交回签 acbff948f184，原交回字节短签 97924a5284d7。X18 于上海 14:57:54.615579 采纳，含采纳的交回字节短签 c2b350b92d1f。复签 TECH-R2 为 2cdfcf0e1166，限定 PASS_BOUNDED_SOURCE_MODEL。FORMAL-R2 为 74545d6f5c9b，正式 RETURN_DOCUMENTATION。首签和两次复签依各自实时时序保留。I256.L453–467 为 15 笔成员、集合或裁定签，L475–479 的报告手续及交回另计。

本席重新解 A 的原键、B 每条箭头属性的反转义载荷与方向，比较全部 216 对的输入端、输出端、类型字段、输出及首因有无。每侧 216/166/50/166，C06、C08、C12、C17 每侧 48/36/12/36。作者和独审第 256 批正式引文均 11/11/0，普通窗 6。256 作者冻结 151 闭/4 开/106 技术待证/261，独审后 153/3/106/262。256 的 R253-01、R255-01、D00-253 已闭。其余三个成员及三个集合单列于后。

## 固定来源和可检验的新增范围

| 别名与仓库路径 | refs/remotes/origin/time @ a039d9803ade | refs/remotes/origin/master @ 265f8a5a04cd | refs/heads/master @ e8e60cd19540 |
| --- | --- | --- | --- |
| G / mykernel/include/uapi/asm-generic/resource.h | 567901b49c2d | 567901b49c2d | 567901b49c2d |
| U / mykernel/include/uapi/linux/resource.h | 6a683439847c | 6a683439847c | ae8cd85ca21b |
| F / mykernel/include/uapi/linux/fs.h | d923e007ba7b | d923e007ba7b | d923e007ba7b |
| S / mykernel/lock_IPC/signal/signal_types.h | e715cf681555 | e715cf681555 | a811a3f7a6b2 |
| T / mykernel/sched/task/task_types.h | 87518a05fa49 | 87518a05fa49 | bc61a3850331 |
| I / mykernel/init/init_task.c | 7124adc92a41 | 7124adc92a41 | 2948adfd779f |
| A / mykernel/sched/task/task.h | 6f085938ffa2 | 6f085938ffa2 | 6f085938ffa2 |
| C / mykernel/arch/x86_64/include/asm/current.h | 159c031d46c2 | 159c031d46c2 | 2e486204b164 |
| R / mykernel/include/linux/kernel/asm-generic/rwonce.h | 43007188d892 | 43007188d892 | 43007188d892 |
| D / mykernel/fs/vfs/file.c | 0dd75836ead2 | 0dd75836ead2 | 0dd75836ead2 |
| N / mykernel/include/uapi/asm-generic/errno-base.h | 8705e60aee51 | 8705e60aee51 | 8705e60aee51 |
| K / mykernel/include/uapi/asm-generic/posix_types.h | 0246766d9a75 | 0246766d9a75 | 0246766d9a75 |
| Y / mykernel/include/linux/kernel/types.h | ef531baa8317 | ef531baa8317 | 7c12f60ed15f |
| B / mykernel/sched/sched_type_declaration.h | 0db68faa0fcf | 0db68faa0fcf | 375505034a34 |
| X / mykernel/sched/task/task.c | 3d8b7711a7ab | 3d8b7711a7ab | 3d8b7711a7ab |
| H / mykernel/include/linux/compiler/myos_debug_option.h | bae21b81b371 | bae21b81b371 | bae21b81b371 |
| CC / mykernel/include/linux/compiler/compiler.h | 776d8cf51de2 | 776d8cf51de2 | 776d8cf51de2 |
| CF / mykernel/scripts/options_flags.cmake | 6019436417ad | 6019436417ad | 69f129d529fe |
| PN / mykernel/debug/panic.c | 2e9d5b195559 | 2e9d5b195559 | a66882bf491d |

| 实际 ref | CF 原行与含尾五数 | PN 原行与含尾五数 |
| --- | --- | --- |
| refs/remotes/origin/time | L41 -m64 -mcmodel=kernel -fno-pie -fno-pic \ · 42/1/0/1/cbbe2a0a6613 | L79 this_cpu = smp_processor_id(); · 32/1/0/1/fbc05cdd7f27 |
| refs/remotes/origin/master | L41 -m64 -mcmodel=kernel -fno-pie -fno-pic \ · 42/1/0/1/cbbe2a0a6613 | L79 this_cpu = smp_processor_id(); · 32/1/0/1/fbc05cdd7f27 |
| refs/heads/master | L40 -m64 -mcmodel=large -fPIE \ · 29/1/0/1/c507a180ec1d | L79 this_cpu = raw_smp_processor_id(); · 36/1/0/1/274d8814828a |

分支身份按完整 ref 对应的提交核定。time 与当前 direct master 的两探针同 Blob，历史 master 为另一对。CF.L16–23 限定所见 Debug/Release 选项，条件文字和实际构建分别记账。只在指定普通模型采用非汇编、x86_64 LP64、8 位字节、32 位 uint/int、64 位 ulong 与目标字段的候选定义、通用编号及无先前同名覆盖。DEBUG 未定义时的前缀和定义体、定义 DEBUG 时的声明与 TASK_DEFINATION 选体分别指回 H/A/X。本合同不判定活动目标的头选路、读取原子性或并发观察。

对固定主线全部 262 份编号合同正文逐个整词检索。INIT_RLIMITS、task_rlimit、task_rlimit_max、rlimit_max、RLIM_NLIMITS、MQ_BYTES_MAX、INR_OPEN_CUR、INR_OPEN_MAX、MLOCK_LIMIT 各零处。相同查询在三棵固定 mykernel 树的原位下列。91 号在 L66/68/83 使用 f_dupfd，L66 使用 RLIMIT_NOFILE，主题为文件号复制和引用。191 号 L70、76 与 199 号 L73 使用 _STK_LIM，199 号 L73 还列 rlim_cur。此次验收集中在完整初值表、任务 → signal → 指定下标 → 单一成员、四个读取体，以及软上界在守卫和下个形参中的两种类型。复制、引用计数和后续分配不重做。用代码行注释、声明、有效体及具体合同语境注明查询范围。

| 整词 | 旧合同次数 | 源码次数 time/direct/历史 | time 逐处（重复行表示该行两次） |
| --- | --- | --- | --- |
| INIT_RLIMITS | 0 | 2/2/2 | G.L68，I.L37 |
| task_rlimit_max | 0 | 3/3/3 | A.L29,111,124 |
| rlimit_max | 0 | 5/5/5 | mykernel/include/linux/kernel/user_namespace.h.L111,151,157，A.L33,123 |
| RLIM_NLIMITS | 0 | 2/2/2 | G.L49，S.L199 |
| MQ_BYTES_MAX | 0 | 3/3/3 | G.L63,81,81 |
| INR_OPEN_CUR | 0 | 2/2/2 | G.L76，F.L37 |
| INR_OPEN_MAX | 0 | 2/2/2 | G.L76，F.L38 |
| MLOCK_LIMIT | 0 | 3/3/3 | G.L77,77，U.L78 |
| task_rlimit | 0 | 4/4/4 | mykernel/lock_IPC/signal/signal.c.L44，A.L27,105,118 |

| 槽 | 源与符号或普通用途 | 行、半开原字节及含尾五数 |
| --- | --- | --- |
| Q01 | G / RLIMIT_CPU | L16 [558,604) 46/1/0/5/e05ff5067b06 |
| Q02 | G / RLIMIT_FSIZE | L17 [604,652) 48/1/0/4/90f085ac69af |
| Q03 | G / RLIMIT_DATA | L18 [652,697) 45/1/0/5/2ec0753113b9 |
| Q04 | G / RLIMIT_STACK | L19 [697,743) 46/1/0/4/c50dfcd0e72d |
| Q05 | G / RLIMIT_CORE | L20 [743,793) 50/1/0/5/4c6cac30787d |
| Q06 | G / RLIMIT_RSS | L23 [814,866) 52/1/0/5/30f171fd686c |
| Q07 | G / RLIMIT_NPROC | L27 [897,953) 56/1/0/5/588e3c821729 |
| Q08 | G / RLIMIT_NOFILE | L31 [985,1042) 57/1/0/4/08d5c3b4d3ed |
| Q09 | G / RLIMIT_MEMLOCK | L35 [1075,1143) 68/1/0/4/950961c31813 |
| Q10 | G / RLIMIT_AS | L39 [1171,1220) 49/1/0/5/2f7f77aa19f1 |
| Q11 | G / RLIMIT_LOCKS | L42 [1229,1285) 56/1/0/4/d9b4d260ba96 |
| Q12 | G / RLIMIT_SIGPENDING | L43 [1285,1351) 66/1/0/3/be3ab389da7d |
| Q13 | G / RLIMIT_MSGQUEUE | L44 [1351,1417) 66/1/0/4/d85ef21a8fb0 |
| Q14 | G / RLIMIT_NICE | L45–46 [1417,1525) 108/2/0/14/8822679d6fbd |
| Q15 | G / RLIMIT_RTPRIO | L47 [1525,1584) 59/1/0/4/086eff8a37e9 |
| Q16 | G / RLIMIT_RTTIME | L48 [1584,1644) 60/1/0/4/9cc95c56ea86 |
| Q17 | G / RLIM_NLIMITS | L49 [1644,1670) 26/1/0/3/e34c7f547b0d |
| Q18 | G / RLIM_INFINITY | L58 [1855,1886) 31/1/0/3/bdb83b77e421 |
| Q19 | G / MQ_BYTES_MAX | L63 [1987,2017) 30/1/0/3/b75389e20daf |
| Q20 | G / INIT_RLIMITS | L69–72 [2109,2338) 229/4/0/20/d02cfe6f834a |
| Q21 | G / INIT_RLIMITS | L73–76 [2338,2568) 230/4/0/20/e4e57c87c4aa |
| Q22 | G / INIT_RLIMITS | L77–80 [2568,2803) 235/4/0/19/353f1f4468c1 |
| Q23 | G / INIT_RLIMITS | L81–84 [2803,3038) 235/4/0/19/f44a70a0b8f0 |
| Q24 | U / _STK_LIM | L65 [2076,2110) 34/1/0/4/08207ec58e67 |
| Q25 | U / MLOCK_LIMIT | L78 [2503,2540) 37/1/0/4/3589cb2bbe7c |
| Q26 | F / INR_OPEN_CUR | L37 [1165,1234) 69/1/0/5/07b2b10613b7 |
| Q27 | F / INR_OPEN_MAX | L38 [1234,1298) 64/1/0/5/7560bc67f9fd |
| Q28 | U / rlimit | L43–44 [1667,1725) 58/2/0/6/2aa5039fc48c |
| Q29 | S / signal_struct | L199 [5291,5323) 32/1/0/4/9ccc0fd4f35b |
| Q30 | H / PREFIX_STATIC_INLINE | L8 [103,148) 45/1/0/2/a91402f23d19 |
| Q31 | H / PREFIX_STATIC_INLINE | L13 [231,262) 31/1/0/2/8f47d4a1ce94 |
| Q32 | T / task_struct | L352 [9220,9241) 21/1/0/4/ef0983c53c92 |
| Q33 | A / task_rlimit | L106 [2610,2667) 57/1/0/3/149c780e0a6f |
| Q34 | A / task_rlimit_max | L112 [2755,2812) 57/1/0/3/cba9796271dd |
| Q35 | A / rlimit | L118 [2871,2910) 39/1/0/3/063ccf654287 |
| Q36 | A / rlimit_max | L124 [2973,3016) 43/1/0/3/468b36289a86 |
| Q37 | R / READ_ONCE | L49–52 [1851,1962) 111/4/0/30/35a4030a7d6e |
| Q38 | R / __READ_ONCE | L45–46 [1756,1841) 85/2/0/8/1277775e9585 |
| Q39 | C / get_current | L34 [712,760) 48/1/0/2/05e069c0dc29 |
| Q40 | C / current | L37 [764,795) 31/1/0/1/b09dc218672c |
| Q41 | D / f_dupfd | L231 [5234,5273) 39/1/0/1/f620751d3dc1 |
| Q42 | D / f_dupfd | L233–235 [5283,5360) 77/3/0/4/55b111749b5b |
| Q43 | N / EINVAL | L28 [1067,1110) 43/1/0/5/e4a274862462 |
| O01 | G / 通用编号的兼容说明 | L8–13 [169,552) 383/6/0/6/50b360710dc8 |
| O02 | G / 五个编号的已有定义门 | L22–40 [794,1228) 434/19/0/33/14da7293e7e2 |
| O03 | U / 资源定义的实际包含行 | L84–85 [2663,2733) 70/2/0/2/8526da13d98f |
| O04 | B / rlimit_s 的别名 | L12 [256,289) 33/1/0/1/ad3906895356 |
| O05 | K / 原始无符号字段类型条件 | L15–18 [425,534) 109/4/0/10/12b2afd9a362 |
| O06 | Y / uint 与 ulong | L104–105 [2367,2429) 62/2/0/8/a96364ce9db6 |
| O07 | X / 定义翻译单元入口 | L1–2 [0,41) 41/1/0/0/b14138172bbe |
| O08 | A / DEBUG 声明选择 | L12 [221,235) 14/1/0/1/24c79ab57d31 |
| O09 | A / 四个声明 | L26–33 [498,704) 206/8/0/16/ce20a668d0e1 |
| O10 | A / 定义体编入条件 | L55 [1226,1268) 42/1/0/1/c85323547094 |
| O11 | H / 前缀在两分支的文字 | L6–14 [87,301) 214/9/0/10/ab5b9788be93 |
| O12 | C / 当前槽声明 | L19 [367,394) 27/1/0/6/65601fbc368d |
| O13 | CC / 通用单读宏包含 | L246 [7775,7807) 32/1/0/0/e65428b6b033 |
| O14 | R / 宽度静态检查 | L35–38 [1409,1602) 193/4/0/25/ba595cc96335 |
| O15 | D / alloc_fd 形参 | L129 [3000,3054) 54/1/0/0/153258b49d13 |
| O16 | S / 独立字段读的注释 | L190–198 [4856,5291) 435/9/0/18/1773d1cd106b |
| O17 | CF / Debug 与 Release 文本 | L16–23 [684,926) 242/8/0/5/04510170d75f |
| O18 | I / init_signals 的初值成员 | L37 [1001,1027) 26/1/0/5/714795dba32b |
| O19 | I / init_task 的 signal 初值 | L123 [3731,3760) 29/1/0/5/968a6b10e7e0 |

Q 为未来作者 E 件内 43 个强制 P2 槽。按每行的仓库路径和原符号标记，在定义或初始化体内逐字引 1–5 物理行。Q20–Q23 为同一个 INIT_RLIMITS 宏的四个独立片段，每个片段四行，每个指定初始化项实际归属其中一行。Q41、Q42 同在 f_dupfd，分别支持取数、守卫与传参。init_signals、init_task 的两个结构对象初始化位置作为 O18、O19 普通定位。Q30、Q31 只据两个有效宏定义说明前缀随 Debug 条件选择。Q28 指普通 rlimit 的两个成员，勿把 rlimit64 的独立声明套入本题。每一格记直接实取的定义窗和仅用于静态背景的窗，所有正式、普通输入按最终消费反查。O 窗列普通定位，可按用途分解，P6 单计 Q。设计稿以坐标规定锚点，设计自身标记数为 0/0/0。

## 两个对象、16 个槽与 24 个给值

每案有显式任务 t 和当前任务 c，二者任务标签不同，可共享 signal。给值是稳定无副作用的普通记录。∅ 表示文书没有给该输入或上游未得值，不构造空指针、越界下标或一次真实的读取。所有出现的整数 k 均为 0–15。数字 0、假、软值等于硬值、ULONG_MAX 哨兵均为实值。单个字段的原始值、按资源的计量和作为无限哨兵的解释另列。软硬两次读取按题设分别观察，源码单词读取不提供成对快照。

I 是将 G 中 16 个指定初值按其真实宏和 U 的字段次序展开的稳定 signal 视图。I 单独有初值来源，其他视图是合同给值。V 在 k 槽给 (30+2×(k+1),60+4×(k+1))，唯 k=7 覆盖为 (64,512)。Z 只给槽 7 的 (0,7)。U 视图只给槽 7 的 (64,∅) 和槽 12 的 (∅,819200)。W 视图只给槽 7 的 (4294967360,4294967808)。U 视图与源文件别名 U 由字段语境区分。以下表内 I、V、Z、U、W 为 signal 身份。I 的两个字段均来自指定初始化项，源码给出 init_task.signal 指向 init_signals 并为该对象初始化 rlim。实际当前任务由题设给定。

| k | 标识符 | I 软值 | I 硬值 | 用途或单位 | 初值原行 |
| --- | --- | --- | --- | --- | --- |
| 0 | RLIMIT_CPU | Σ | Σ | 秒 | G.L69 |
| 1 | RLIMIT_FSIZE | Σ | Σ | 文件字节 | G.L70 |
| 2 | RLIMIT_DATA | Σ | Σ | 数据字节 | G.L71 |
| 3 | RLIMIT_STACK | 8388608 | Σ | 栈字节 | G.L72 |
| 4 | RLIMIT_CORE | 0 | Σ | 核心转储字节 | G.L73 |
| 5 | RLIMIT_RSS | Σ | Σ | 驻留内存容量 | G.L74 |
| 6 | RLIMIT_NPROC | 0 | 0 | 进程数 | G.L75 |
| 7 | RLIMIT_NOFILE | 1024 | 4096 | 文件号上界 | G.L76 |
| 8 | RLIMIT_MEMLOCK | 8388608 | 8388608 | 锁定内存字节 | G.L77 |
| 9 | RLIMIT_AS | Σ | Σ | 地址空间容量 | G.L78 |
| 10 | RLIMIT_LOCKS | Σ | Σ | 文件锁数 | G.L79 |
| 11 | RLIMIT_SIGPENDING | 0 | 0 | 待决信号数 | G.L80 |
| 12 | RLIMIT_MSGQUEUE | 819200 | 819200 | 队列字节 | G.L81 |
| 13 | RLIMIT_NICE | 0 | 0 | 原始优先级标度 | G.L82 |
| 14 | RLIMIT_RTPRIO | 0 | 0 | 实时优先级 | G.L83 |
| 15 | RLIMIT_RTTIME | Σ | Σ | 微秒 | G.L84 |

本表单位按 G 的资源用途及 U 的长度常量标示。以原无符号值作为身份和计算基准。Σ 为在模型中以无符号长整型求值的 ~0UL，十进制 18446744073709551615。NICE 为原始优先级限额标度。k 的数据不参加独立的 NOFILE 查询。from、flags 都给 uint，file 为有效普通符号对象，本批终点不消费该对象。

| 案 | k | t/c 绑定 | from/flags | t 软/硬 | c 软/硬 | 独立 NOFILE 软值 | f_dupfd 本题终点 | 每图有值数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | 0 | I/I | 0/0 | Σ/Σ | Σ/Σ | 1024 | A(0,1024,0) | 12 |
| C02 | 1 | V/I | 1024/1 | 34/68 | Σ/Σ | 1024 | R(−22) | 12 |
| C03 | 2 | I/V | 63/2 | Σ/Σ | 36/72 | 64 | A(63,64,2) | 12 |
| C04 | 3 | V/V | 64/0 | 38/76 | 38/76 | 64 | R(−22) | 12 |
| C05 | 4 | I/I | 1023/1 | 0/Σ | 0/Σ | 1024 | A(1023,1024,1) | 12 |
| C06 | 5 | V/I | 1025/2 | 42/84 | Σ/Σ | 1024 | R(−22) | 12 |
| C07 | 6 | I/V | 64/0 | 0/0 | 44/88 | 64 | R(−22) | 12 |
| C08 | 7 | V/V | 65/1 | 64/512 | 64/512 | 64 | R(−22) | 12 |
| C09 | 8 | I/I | 17/2 | 8388608/8388608 | 8388608/8388608 | 1024 | A(17,1024,2) | 12 |
| C10 | 9 | V/I | 4095/0 | 50/100 | Σ/Σ | 1024 | R(−22) | 12 |
| C11 | 10 | I/V | 8/1 | Σ/Σ | 52/104 | 64 | A(8,64,1) | 12 |
| C12 | 11 | V/V | 64/2 | 54/108 | 54/108 | 64 | R(−22) | 12 |
| C13 | 12 | I/I | 1024/0 | 819200/819200 | 819200/819200 | 1024 | R(−22) | 12 |
| C14 | 13 | V/I | 0/1 | 58/116 | 0/0 | 1024 | A(0,1024,1) | 12 |
| C15 | 14 | I/V | 63/2 | 0/0 | 60/120 | 64 | A(63,64,2) | 12 |
| C16 | 15 | V/V | 4096/0 | 62/124 | 62/124 | 64 | R(−22) | 12 |
| C17 | 7 | Z/I | 0/1 | 0/7 | 1024/4096 | 1024 | A(0,1024,1) | 12 |
| C18 | 7 | I/Z | 0/2 | 1024/4096 | 0/7 | 0 | R(−22) | 12 |
| C19 | 12 | V/U | 63/0 | 56/112 | ∅/819200 | 64 | A(63,64,0) | 11 |
| C20 | 7 | U/U | 64/1 | 64/∅ | 64/∅ | 64 | R(−22) | 10 |
| C21 | 3 | ∅/I | ∅/2 | ∅/∅ | 8388608/Σ | 1024 | ∅ | 7 |
| C22 | ∅ | I/V | 5/0 | ∅/∅ | ∅/∅ | 64 | A(5,64,0) | 5 |
| C23 | 3 | I/∅ | 15/1 | 8388608/Σ | ∅/∅ | ∅ | ∅ | 6 |
| C24 | 7 | I/W | 63/2 | 1024/4096 | 4294967360/4294967808 | 4294967360 | A(63,64,2) | 12 |

表中调用简写为 A(start,end,flags)，表示到达 alloc_fd 的参数边界，尚无调用结果。R(−22) 表示 f_dupfd 守卫的实际有符号早返，两类结果分别保存。初值、两任务读数、比较所用 ulong 和传入 uint 是不同字段。C17、C18 改换哪个对象持零软值，得到不同的结果。C19 目标 MSGQUEUE 软值 56，当前该槽软值缺、硬值 819200，独立当前 NOFILE 读得 64。C20 两任务共享 U，两个未知硬值各在自己的读取路径登记。C21 只有 from 缺和目标绑定缺，当前上界 1024 可取。C22 的 k 缺，身份对照与独立 NOFILE 仍成功。C23 当前绑定缺，目标和初值仍可读。C24 比较前使用 4294967360UL，下一函数的 uint end 为 64。合同只规定这次常规值转换。

## 两张可独立回读的有向图

| 边 | 主端点及方向 | 有序依赖与结果 |
| --- | --- | --- |
| E01 | k → 资源槽 | 输入 k。有值时输出 (uint k,资源名)，Q01–Q17。文书缺参是首因。 |
| E02 | 资源槽 → 初始软值 | 先 E01，再按真实名字选指定行和 rlim_cur 位次。输出 ulong 的原值。用 Q20–Q28 中实到条目，Σ 时另据 Q18，涉及 MQ 时另据 Q19。 |
| E03 | 资源槽 → 初始硬值 | 先 E01，取同一指定行的 rlim_max 位次。独立记录与 E02 的异同及各自源。 |
| E04 | t 记录 → t 的 signal | 取 t 的绑定并保留任务名、signal 名。未给实际身份则本格空。Q32 及本案给值，初始声明只作背景。 |
| E05 | c 记录 → c 的 signal | 独立 current → get_current → 给定 c，再取其 signal，返回两种身份。当前 readout 只用给定稳定对象，Q39、Q40、Q32。 |
| E06 | t 的 signal → t 软值 | 先 E04 再 E01，再取该 signal 的第 k 个 rlim_cur。Q29、Q33、Q37/38，I 取对应初值的直接来源。记录 READ_ONCE 的实参、所选成员及 ulong 返回。 |
| E07 | t 的 signal → t 硬值 | 同序 E04、E01，最后取该 signal 的 rlim_max，Q34。软值缺不遮断本路。 |
| E08 | c 的 signal → 当前软值 | 先 E05 再 E01，显出 Q35 调用 Q33，取本次 c 所绑定的 signal、k、rlim_cur。 |
| E09 | c 的 signal → 当前硬值 | 先 E05 再 E01，显出 Q36 调用 Q34，取 c、k、rlim_max，返回 ulong。 |
| E10 | t 的 signal → 身份同异 | 按 E04、E05 次序比较 signal 标签返回 bool。合同对照运算，以实际绑定为据。两个不同任务可以同信号对象。 |
| E11 | c 的 signal → 文件号软上界 | 先 E05，再固定 NOFILE 的 7 号槽，取当前 rlim_cur。独立记录 Q41 调 Q35、Q33 得到的 ulong。此查询不依赖 k 或 E08。 |
| E12 | 文件号软上界 → 消费结果 | 先 E11、后 from。按 uint → ulong 比较，from ≥ nofile 得有符号 int −22。否则再取 flags，实际参数转换到 alloc_fd(uint,uint,uint)，输出 CALL 三实参。Q42、Q43、O15。记录早返的未访后缀和通过分支的调用边界。 |

A 自固定源中的指定初始化项和具名对象直接按 C 单字段寻址建图。B 独立重读原始给值、定义和槽序，按 signal 标签有序铺两列，键为 (signal,2k+列)，列 0 对应软、1 对应硬。I 的两列由原始 16 项逐项组装，V/Z/U/W 从合同普通值重建。该编号为表示索引，不声称对象的真实字节布局。B 以单独的按序查表得到值，E12 以小于分支和低 32 位重算；A 以大于等于分支和无符号转换独立求值。作者须先各自读取源与输入，分别冻结两图。B 的输入、辅助操作数及首因键均须属于 B 表示。不得从一图载荷拷贝另一个表示。

每格留本图原键、案、边序、带图别的主源端点和目标、真正查询的辅助端点、本图坐标和输入键、计算顺序、原类型/转换类型、单位、有值或阻断、直接首因、有序传播链、未访后缀和终点事件。缺输入时按表中的守卫先后停在首因，各独立边继续。FALSE/零仍有一个终点事件。CASE 给值丢失、源分支条件、合同显示运算三者用不同字段。成功格 1 个带值结果事件，失败格 0 个结果事件，读取/比较步骤单独保存。相同字段被两次独立求取要标记两次用途。E11 实际调用路径为 f_dupfd 的 rlimit → task_rlimit，先后与 E08 分立。E12 早返只取 from 和上界，通过时才取 flags 作为第三实参；到调用边界只登记实参及形参类型。此处书写的文书查证顺序不主张 C 的未指定求值次序。

每图 24×12=288 格，267 有值、21 空、267 个结果事件。全比 576/534/42/534。规定 C08、C19、C22、C24 各取全部 E01–E12，每图 48/40/8/40，双图 96/80/16/80。作者从冻结 A 的 YAML 键和值域、B 的实际 DOT 箭头/属性原串与反转义载荷各自获取全部坐标和首因。形式化类型要区分布尔、计数、负 errno、ulong、uint、原始标度及结果标签。真实签前样以案、边顺序、A/B 图顺序明确编码，各给行窗、载荷字节半开、原字/规范值摘要。独审从合同值分路另推并核全部边，抽样只用于每次实际分签。禁止以渲染图片作为图证据。

## 三个未闭成员的补证和判闭

**R254-01，首诊、首签、集合及报告时刻。** 首诊版为 3fbb4955681e 的 AD254.L253，成员签 65c32673e911。上期直接首版诊断 155 条，本期再纳第 256 批首退，文档成员共 156。D256.L31034–31188 有原 155 条，历史 151 项旧口径 145/3/2/1、153 项口径 105/46/2，均单列其所指版本。256 原作者把原 155 条写成显式 OPEN 77、明确首退措辞 36、文字推定 42，其中另有具签支持 15。下表的六条原诊断明载 OPEN，原件登记却留空。仅改这六条时已为 83/30/42；该数是指定子更正的复核数。作者仍须逐项回查所有原句及原键，保留单项真假、真实限定 ID、签人、原时刻精度和未能恢复的字段。

| 成员 | 首版提交/Blob | 首诊直接原行、字节及含尾五数 | D256 原错误消费 |
| --- | --- | --- | --- |
| R181-01 | 09e2f34ac907/35ba6a779da5 | L192 [10498,11859) 1361/1/0/0/2644d8b50cdb | L31034 |
| R181-02 | 09e2f34ac907/35ba6a779da5 | L194 [11860,12680) 820/1/0/0/d519e98273f2 | L31035 |
| R185-01 | 8a9405be31cf/acac50c0ae36 | L262 [20854,20930) 76/1/0/0/22102fc210b1 | L31047 |
| R186-01 | 0887d2907f15/2da8cfcd5815 | L308 [29862,29929) 67/1/0/0/dd82f4e47f49 | L31048 |
| R186-02 | 0887d2907f15/2da8cfcd5815 | L314 [32067,32140) 73/1/0/0/40e6dd393a07 | L31049 |
| R224-01 | f7e839029ad0/720915410e09 | L316 [42026,43564) 1538/1/0/0/aaef8157cfc4 | L31147 |

R243-01 的首条与成员集合须分开。041d0332cc3b 的 L231、L548 首登时刻同为 2026-12-27T16:32:00.091344+08:00，首笔 910f24eff91c。L551 为集合中该项 OPEN，L611 为报告署发 16:41:46.210754。D256.L31170 用了 L611 填 first_member_time。R247-01 的原句在 L187，R249-01、R250-01/02 的独立成员签照原版真实位置保留。下表给六个纠正行以外的定位。对每个文档项分列首诊、个人明文、签件（若有）、集合、报告、最近处理及本件消费。只有个人初签或时刻可证时才记为个人初签；只有版日时可记版日。D 的输入/正文及所有下游消费的数、分类、时刻与原笔全同才具判闭条件。I256 的 9aed639331cf 维持 OPEN。

| 成员 | 首版与原证行 | 直接用途 |
| --- | --- | --- |
| R243-01 | 041d0332cc3b / L231/f2996061b16f，L548/5aac9b013c41，L551/b9f9239ff4ed，L611/0a3221cc08a6 | 首登、同次首笔、集合、报告各按原精度 |
| R247-01 | 2d92b602ff1a / L187/2ff5edd4f2aa，L581/fc1417915110 | 实质 OPEN 原句、署时明细 |
| R249-01 | f21383539878 / L234/e7dcda3227ee，L604/58c63a43ad54 | 诊断实句及同版个人签 56f88fdd0e1f |
| R250-01 | 91e36d796a73 / L286/cba1f514e5ed，L640/1730d7a349ed | 诊断实句及个人签 bf9bc443cd2d |
| R250-02 | 91e36d796a73 / L330/e688fbfd9e69，L641/cce130810bf0 | 诊断实句及个人签 b3a406d14833 |

**R255-02，公布签之前已取得的五份样。** 首诊见 AD255.L238–248。I255 最终成员 bc41409f5960，I256 成员 4ffae818c498 续开。D256.L31395–31399 五笔 sampled_at 为空，已填 M255.L789–793 的坐标及取数指纹，却没有同时消费该件的五个真实返回窗和原签时点。M255 的固定执行为 b4b1e59d86a4，Blob 28d7aee3ae5c。表中列坐标原行、各自的取数指纹、原生物理定位、独立署时，细项须回到各自的原字段。

| 255阶段 | 96格坐标窗与材料指纹 | 返回窗 | 实际返回 序/物理/UTC/原行短签 | 原签窗与上海时刻 |
| --- | --- | --- | --- | --- |
| FIRST | L789/22fe9d926f0e，取数 a471f14dd62f | L1142–1147 [86101,86245) 144/6/0/0/3903395c81d9 | 307/308/2026-12-29T05:08:59.354Z/cf64c46b6f4b | L1067/beffc156cb0a 2026-12-29T13:10:09.274711+08:00 |
| D | L790/1a6c0a93029f，取数 b7c5a8060514 | L1284–1289 [89124,89298) 174/6/0/0/71c4fdc32825 | 420/421/2026-12-29T05:14:15.156Z/ed774429cfbd | L1231/43490ca6faef 2026-12-29T13:16:06.480533+08:00 |
| T | L791/b6823769d8e0，取数 740622eb9ec5 | L1364–1369 [90730,90904) 174/6/0/0/15258f0766b1 | 440/441/2026-12-29T05:16:07.158Z/10a4a1acb7e6 | L1311/735402de0c65 2026-12-29T13:17:13.076489+08:00 |
| E | L792/f1ac9eb22a96，取数 6956ecab6bca | L1444–1449 [92333,92507) 174/6/0/0/86c04891d940 | 454/455/2026-12-29T05:17:13.473Z/2b9e7de1fc18 | L1391/fc93d9dc92e0 2026-12-29T13:17:57.942756+08:00 |
| M | L793/f97d118ce161，取数 063dac39810d | L429–434 [8240,8390) 150/6/0/0/c513865af04f | 470/471/2026-12-29T05:17:58.947Z/9c538baa76de | L380/d81655993532 2026-12-29T13:19:11.684780+08:00 |

早开的 96 格在 M255.L1223 单列。251 的五阶段要分别从 89d77ef909b3 的 D252.L1338–1342 取时刻及指纹、L1345–1349 取 96 格坐标，逐对顺序对应。两处行窗分别支撑不同字段。254 的 E254 固定 bb1d67b47a45，从 L5187–5641 实数 41 个 Q 与 14 个 O，五数 16447/455/0/192/68f559392288。完整 Q01 标题起于 L5184，定义在 L5189。补齐各代的每个样本及各消费处的真实返回 UTC/原生序号/物理行/原字短签、两图取数来源、有序坐标/原指纹、实际签署时间及当时用量。按实际物证分别计算每次样本，签前返回早于签署，保留早开但未采用的记录。236–254 原 95 次 8910 格，255 五次共 100 次 9390 格，256 的 FIRST、D、T、E、M 五次各 96 格，延至 105 次 9870 格。256 的 M256.L564–568 各有实际返回、阶段签时、样本计数、值签及阶段收据；本席另回开作者五次实取并逐格查双图原窗。五份原件的字节短签依次 ab03b49765d1、aa325ea091eb、f054b82873cc、31089e09039a、b76dad45e286，五次样的结构化值短签同为 b396d026401a。逐签回到本人当次实取，逐坐标回到双图原字。各实际消费、样本与时序能分别独立重算，且历史引文窗数能分源重数，才具判闭条件。

**R256-01，真实的 I255 署时表。** D256 输入 L11622–11635 及直接时序索引 L31428 各把 AD255.L542 的 Markdown 分隔符登记为一次签。该行 [148370,148427)，57/1/0/0/e00cbab24c4e。AD255.L541 为表头。L543–557 的 15 笔依次如下。以列结构、具名签别、合法原时刻、原规范签及对应原件实查，避免另批表内同名签覆盖本批。按原序保留旧签和再签，另指最后有效签。I255.L453–467 与之逐行对应（外层减 90）。L559 为用量说明，L561 是报告签，另有实际交回，分别定位。保留 D256 错误原窗及其历史身份，新 D 的来源表、索引和所有实际消费者只以 15 个真实原签作计量；两层各自可逆、其他标题/分隔/报告亦有正确用途，才具判闭条件。I256.L458 成员首签 0c8e33afeeac。

| 原签别 | 原判 | 原签时刻 | 规范签 | AD255 物理行/含尾短签 |
| --- | --- | --- | --- | --- |
| R253-01 | OPEN | 2026-12-29T13:36:14.828807+08:00 | 23b849b5c69c | L543/53b784bd0e9f |
| R254-01 | OPEN | 2026-12-29T13:36:17.662468+08:00 | 7b6f1c6d5c63 | L544/75abc8d31429 |
| R254-02 | CLOSED | 2026-12-29T13:36:20.245740+08:00 | 1dfe4618a1e5 | L545/e7d008eb349e |
| R255-01 | OPEN | 2026-12-29T13:36:23.771099+08:00 | 64c452c5d34b | L546/7d8f3cedbe5d |
| D00-253 | OPEN | 2026-12-29T13:36:26.886439+08:00 | f09b223979a2 | L547/eba973a6e2f4 |
| D00-254 | OPEN | 2026-12-29T13:36:29.873381+08:00 | 32c60b6a613c | L548/d0228e9a19db |
| D00-255 | OPEN | 2026-12-29T13:36:34.155470+08:00 | 4844f4422f2b | L549/31de5cbbcf99 |
| TECH | PASS_BOUNDED_SOURCE_MODEL | 2026-12-29T13:36:36.784288+08:00 | 3362d026b73d | L550/f33e4bbb6043 |
| FORMAL | RETURN_DOCUMENTATION | 2026-12-29T13:36:42.098583+08:00 | 4b6019e1cd9b | L551/7c7b3762837c |
| R255-02 | OPEN | 2026-12-29T13:38:27.399805+08:00 | f33e85fd8570 | L552/5b109fe410c6 |
| D00-255-R2 | OPEN | 2026-12-29T13:38:30.741216+08:00 | 37b906c3e7e0 | L553/2c574cdc5496 |
| FORMAL-R2 | RETURN_DOCUMENTATION | 2026-12-29T13:38:37.234822+08:00 | b3cae5ddbfd3 | L554/eb551bf30ae8 |
| R255-02-R2 | OPEN | 2026-12-29T13:39:05.459273+08:00 | bc41409f5960 | L555/c474d8d9f8fe |
| D00-255-R3 | OPEN | 2026-12-29T13:39:09.505927+08:00 | 18ab13e3feed | L556/d8f309c8ec26 |
| FORMAL-R3 | RETURN_DOCUMENTATION | 2026-12-29T13:39:14.250776+08:00 | 98ce32fc1350 | L557/eb3de671157b |

| 256 实判 | 原序成员真假及实际规范签/签件短签 | 集合规范签/签件短签 |
| --- | --- | --- |
| D00-253 CLOSED | R253-01 true 5eb78f1f5b42/38e33f0b0522 | 3cbc5e81d8db/747400b62b5f |
| D00-254 OPEN | R254-01 false 9aed639331cf/97473263c1ea，R254-02 true 1dfe4618a1e5/d70542cc111e | f5640b1a33ef/6026fc91bf42 |
| D00-255 OPEN | R255-01 true abed20e3084d/903a162601f4，R255-02 false 4ffae818c498/e3aa01f71742 | 6edc719525f5/7dd45d0db72d |
| D00-256 OPEN | R256-01 false 0c8e33afeeac/f8ab9c52278e | 1ddbf4cf40a9/64eb64df5358 |

D00-254、255、256 原作者的本批成员初冻均为 []。254 原序为 R254-01、R254-02，R254-02 在 I255 单签 1dfe4618a1e5、签件 d70542cc111e；I256 的 90dd9c0eef70 记录复核既闭，不能用它替换原规范签。255 原序为 R255-01、R255-02，区分 R255-02-R2 原版名与当前成员 ID。256 只有 R256-01。作者在新件中分别送补并保持待独审，独审先逐项重开本成员原物和签件、另取本次样、据实签本次成员处理。每个组随后独立重开所有有效成员签实字节和规范值，按原序核真假并单独新取数，再签合取结果。任何未闭成员须在组结论注明，组不增列文档或技术项。R253-01 和 R255-01 的本次已闭原签为 5eb78f1f5b42、abed20e3084d，D00-253 已闭 3cbc5e81d8db。不得按上一期未闭重新首退。

R253-01 的闭证含 216–255 的 40 份外判、23 个唯一内稿以及 253/254 两代 260/282 个原用途，AD254.L205 为独审方法，L234 为作者全比/取样，L143 为正式/普通计数。R255-01 原 216 对中，143 对无首因，73 对各有 A/B 不同地址，分别保留各自 root、via、步骤和原载荷。R254-02 保留 248 图尾 C18.E14 的真正物理格 A248.L700。D00-252 已闭，组签 faed8859d115。245 三员，246/247 各一，248 空组，249 一员，250/251/252 各两员。历史处置、集合单序和本期续判分别记在原生版本。256 裁定发表后从该固定提交的真实外层唯一定位 I256，各取外/内 Blob、行号、半开范围和原字摘要，核至 41 期及 24 个内稿；顺序与总数按实际发表物重算。

## 106 个既有技术门与本题的实证边界

第 256 批入账时为 82 个原版、105 根、1514 个冻结直接字段、1510 个首笔字段、375 个有序判据。本席从原件逐一核其 105 根、每个字段的原始值窗及键窗。新 U256-01 在 D256.L26527–26670 的 current_first_technical_gate。32 个冻结字段，去唯一后附 first_receipt_sha256_short12 后为 31 个首笔字段，4 个有序判据，按原顺序以两空格 JSON 加单 LF 复得 4409 字节、648d0c7c3d96。原作者 14:27:07.802239 首登，独审的待证处置 a23e34a53ede。现有 83 个原版、106 根、1546 冻结字段、1541 首笔字段、379 个有序判据。五条后附短签 U252–U256 各有自己的实际位置。保留各门的父树缺位、首次版本、原根键、字段/判据的类型、顺序、全值及半开范围，区分整行/字段/值窗，核含尾字节和规范值。不要复制历代原账嵌套。

D 对 106 门逐项拿旧原物与此次资源限额题实比。每门列旧门真正要求的证据、本题的实物、可条件共用的精确身份/字段、旧证是否足证新门、新证是否足证旧门、各自仍阻断的具体主张。实际同构建、同任务、同 signal 和时点可在相应旧门中关联，不能用身份推定 rlim 两值或实际调用。U220 的 nice/工人池、U223/U225 的信号位、U256 的 PTM 双端及各自 H/C/T 需各自的原观察。I256 的 84 项分证、21 项条件共用以及零可替代是 PTM 对 105 门的旧口径，本次重新逐门推导。将全部 156 个文档成员和 106 个技术根按完整版六列原账逐项单计，保留原作者冻结、原独审后及本期待审三种状态。

仅当两图各自冻结、全格比较完成、106 门真实逐项核毕，且仍有独立现实证据缺口，未来发现者才可另取自己当次图样、计量及上海时刻，首签相应 MyOS2:257:U257-01。本合同未首登。若旧门已覆盖，保留其原项。实证重新开启需 Owner 另授指定活动构建的普通只读材料，关联实际选中的编号/结构/读取体及类型、同次两任务与 signal 身份、真实槽和单一成员/单位/原字、各入口实际读者及有类型返回；涉及 f_dupfd 时另取同次 from、flags、当前 NOFILE 实值及实际早返或上下界传参。对两个读数的时序或一致性的主张需要相应同实例记录。

216–256 各期冻结与独审后分类从各自发表件原数核回。223 两张原图、224 对 223 的两张补正分开。历史至 255 的 68 组共 11094/6922/4172/7066、样 2814/1840/974/1916；加入 256 双图后 70 组共 11526/7254/4272/7398、样 2910/1912/998/1988。每组从本身原载荷取全部坐标、末格、样本原位及该期事件语义。245–256 独审全比为 128/504/448/504/432/432/432/432/432/432/432/432。247 作者 29/29/0、独审 29/28/1、正式子集 28/28/0；248–256 正式数依次为 36/22/16/9/31/19/41/53/11，普通定位为 1/2/2/11/14/10/14/10/6。各自的新取样、累计样本和一次性全量比较分开计数。

## 交付、实签和回读

未来正式目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/ 。六件各有规定元数据、具名作者、真实原生任务与轮、型号档位、后台认证、实署时刻和本件实际输入。全部使用仓库相对路径或具名凭据。各原窗以 ref、实提交和 Blob、原键/原行、字节半开、含尾五数登记一次，用本件短键映射到不同使用点，记录具体用途。验收从最终的每一个实际数值反查原物，也从原物正查所有消费处。只作导航、保留的原失误、更正的实际证据、原串、规范值各有清楚身份。

| 文件 | 直接消费和本件验收 |
| --- | --- |
| MANIFEST.md | M 最后从其余五件冻结原字读取版本、签时、用途与汇总。实核开工原句、发布前状态、11 项元数据、P6，以及本件自己的新样。 |
| kernel-task-rlimit-views.md | T 给 16 对指定初值及真实来源，给全部 24 案的四项读取、两任务身份、独立 NOFILE 和 E12 的类型边界，逐行连回两图坐标。用到补证的地方列明具体原证。 |
| facts-and-boundaries.yaml | A 从源与给值取两任务并按具名成员处理。交 12 个定义、每案自有输入、288 格、逐步取值/原因/本图地址/终点，以及预期可独立重核的源窗。 |
| kernel-task-rlimit-views-paths.dot | B 从源与给值独立铺两列、查有序键。DOT 中保留实际箭头、方向、主辅端点及可反转义载荷，288 格的每一步与首因、未访均回到自己。 |
| deferred-findings.yaml | D 交 156 条文档及 106 条原技术门逐项证据、三个未闭成员的修正及三个未闭 D00 的成员原序和判闭条件，区分前判与待独审。先比后首登。有新项时按事实单列。 |
| evidence.md | E 的输入头给 A、B 实际冻结身份和各自的真实取数行及载荷半开段。比较 576 格及每侧自己的首因链，列静态/实际/未访来源、定稿 D/T 的直接用途、43 个定义和 19 个普通定位。 |

先分路获取普通值、建立并独立实签冻结 A、B。COMPARE 之后从两份冻结文件重开全比 576 格，逐门证据亦实取。需要首登才另取 FIRST 的 96 格，留下真实返回后首签。D → T → E → M 各自在签前重取本阶段的同四案 96 格及已冻实物，取到返回和本人近次 P13 后实署，才供后件消费。作者实取合计无 FIRST 为 960 格，有 FIRST 为 1056 格，额外预开和失效样单列。不得把某一次的值摘要当成后来一次的取数凭据。作者和独审分别保留 A/B 的原生取数、首次签、再签、正式签、报告及交回。独审每个新成员、各集合、新技术门处置、限定技术结论、正式结论、报告与交回先取各自当下实证、规定两图样和本人计量，再单独实签。签件原字摘要和规范值摘要均可回开。

P1 检查各公开文、摘要、图、供发表字段和文件名。P2、P6 由各真实标签及其定义体内原引文重数，M 给开工实读原句和三数。P3/P4 核三个版本、真实读通道、两探针及固定构建文本。P5/P7/P8 记录事实边界、必要假设与重开条件，P10 记顺序和类型，P11 为本人实读，P12 为阶段 2。P9 的 1/2/3/4/5/7/8/9/11/13 仅静态文书，6 核回执外引，10 核旧树及净增，12 依交付类别。P13 每次保留本人近次、累计六数和实际输入峰时的近次/累计、上下文限、序号/物理行/UTC/含尾短签。完整本地 P9、项目程序与项目脚本、编译、预处理、链接、Graphviz、VM、实机、真实 I/O、安全测试和密码分析均 NOT_RUN。本文只规定固定源码与普通值的阶段 2 交付。

X18 发表前重核最新后决、四头、在途及唯一写者，单父保旧，按授权净增。发表后分别核原稿、检出、固定提交、固定与活动 Contents、API Blob，必要时取完整原字。两 PR 三类讨论均至空页，核正文长度/指纹、原评论四字段和唯一回执。执行作者另轮亲取 G04，核回后停笔。异常先依 63 号规则核已生效情况。256 执行后旧账 951 正、3775 负。拟发 8 个正项含 256 独审、限定技术、正式退回、R256-01 首退、R253-01 与 R255-01 及 D00-253 签闭和 257 的 TASK_RELEASE。101 项零命中要求，6 个旧负转正，6 个旧负仍在本次要求内，去重预期 959/3864，须实际 G04 确认。已有 256 TASK_RELEASE、FIVE_BATCH_HOLD、EXEC-116 的 FORMAL_DELIVERY 均从本次增量剔除。

设计署名 MYOS2-LEAD-002-CODEX-DESIGN-257，原生任务 01a2c097-8565-7e13-98c3-dc9d2ae9202f，本轮 01a2c097-8f77-72a3-87d1-bce33a241514。可见 gpt-6.2-astra / max，UNATTESTED，仅现有订阅。本人签前已读取原件，设计取数的独立原生返回 428/429/2026-12-29T07:11:29.939Z/46eb1cf890cd。P13 六数依次为输入、缓存输入、缓存写入、输出、推理输出、总计。最近原生 429/430/2026-12-29T07:11:29.939Z/e0f4b1413d6d，近次 219027/217163/0/415/131/219442，累计 8412289/7986814/0/42817/5698/8455106，上下文限 258400。输入峰原生 148/149/2026-12-29T06:59:50.153Z/a1182f89bd87，近次 242590/224743/0/78/0/242668，累计 2842787/2620543/0/3869/801/2846656，上下文限 258400。上海 2026-12-29T15:11:32.965625+08:00。
