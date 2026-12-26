---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232
contract_number: 302
batch: 232
phase: 2
record_type: kernel_pci_root_ops_routing_contract
evidence_class: 固定源码、具名裁定与已发表执行件；普通对象与不透明返回的有界验收条件
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-232
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-232
designer_task_id: 01a2affc-cfc9-7b80-8748-dd50f1569288
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T09:48:44.585058+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 93e971b89b89
preceding_release: cc53830f3725
adopted_review_sha256_short12: ea0b80afdeaf
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2afdb-b5a9-7420-8285-46916593c667
execution_status: READY_FOR_DISPATCH
activation: AFTER_SAME_RELEASE_G04_AND_SEPARATE_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
business_writers: []
status: final
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-fat-entry-cursor230-reviewed-vfs-inode-superblock-flags231.md
- 第231批具名独审原件（同轮裁定内嵌）
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml
- U231-first-record.json
- X17 第231至235批原处授权
- 本设计席实派
- 第231批独审回单
- 第231批作者停笔原件
- 本设计席28项读账
- mykernel/drivers/pci/common.c
- mykernel/include/linux/device/pci.h
- mykernel/arch/x86_64/include/asm/pci_x86.h
- mykernel/arch/x86_64/pci/direct.c
- mykernel/drivers/pci/probe.c
- mykernel/include/uapi/asm-generic/errno-base.h
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- mykernel/arch/x86_64/pci/init.c
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/drivers/pci/access.c
- mykernel/arch/x86_64/pci/numachip.c
- mykernel/arch/x86_64/pci/mmconfig_64.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md 内嵌独审 L85–761
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- 第231批已采纳裁定及实际回读
- 第174至230批按原门逐件重开的57份首发件
- 本席已完成的28项规约与指定局部
source_versions: 正文来源表、首件索引、规约实读表。
source_ranges: 物理行自1起，含原行尾。各使用窗、旧登记和独立校正见正文。
open_questions:
- R231-01 三图五格及 D00-231 分别待独立审定。
- 81 个技术待证项各依原授权、所欠实证与重开条件。
- 232 作者待 X17 在 231 裁定、检查点与本合同同轮发表并回读后另行实派。
---

# 302　PCI 根总线的操作表初始化与读写回调选择

第 232 批为维护者核对三个相接的问题。初始化后基础表与扩展表分别指向谁，根总线对一笔读或写选哪张表，调用者取得的整数来自回调还是本地无表分支。题目采用普通表对象、对齐偏移和题设回调返回值，验收到回调参数与包装函数的返回边界。既有 PCI 批次研究类别、落入设备对象的已交付字段，以及功能坐标与显示。本合同把选表和状态码传递一次验收。

## 原令、发表边界与前项裁定

Owner 在 X17 原处用户轮 01a2afdb-b5a9-7420-8285-46916593c667 的原令为“你继续推进下一个5批任务。” 依工作令 §30、§31 及 201 批起五批推进、每二十批交接的原令（201 批起计，原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13），本窗确切范围为 231–235。X17 于 230 封账后依本轮直接授权另派 231。原令卡与绑定副本逐字核同，既载后决为空。X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调与发表。仅现有订阅，后端认证均为 UNATTESTED。

231 作者 MYOS2-LEAD-002-CODEX-EXEC-91（01a2afde-8106-77d0-bc93-a272e57ba1d5，gpt-6.2-sol / max），独审 MYOS2-LEAD-002-CODEX-REVIEW-231（01a2afef-fc1d-7303-889c-5a2e5740414a，gpt-6.2-astra / max），后继设计由本合同末署实例承办。固定执行 93e971b89b89，唯一父 a17d072bca0f，旧 2710 个非树条目逐项保留，新计 2716。提交六件合计 2211740 字节。2026-12-26 上海时间，作者首次 G00 09:05:03，X17 执行发表回读 09:19:13，作者另次 G04 09:20:18，具名停笔 09:20:50.330110。两 PR 三类讨论分别取至末空页。执行回读记录正项各一次共 742 项，负项各零次共 1939 项。[231 作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8081117055)

X17 采纳 I231，技术 PASS_BOUNDED_SOURCE_MODEL，正式文档 RETURN_DOCUMENTATION。作者与独审 P6 各 8/8/0。R230-01、D00-230 各自已签闭。231 作者冻结 122/1/81/204；独审后 123/1/81/205，顺序为已闭文档、开放文档、技术待证、总数。唯一开放文档 R231-01，D00-231 待独立决定。I231 原签 2026-12-26T09:34:04.655+08:00。

231 裁定 `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md`、检查点 `agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-vfs-inode-superblock-flags231-reviewed-pci-root-ops-routing232.md` 和 `agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md` 由 X17 同轮发表，实际 lead G04 后才计本窗 1/5、本代 11/20、X17=11。此前为 0/5、10/20、X17=10。历史 C12=9、C13=1、X14=22、X15=10、X16=20。231 的 TASK_RELEASE 和 FIVE_BATCH_HOLD 已是历史正项，均沿原笔核对。本次新发令只登记 232 的 TASK_RELEASE 和 231 本次审结标记。232 属窗内接续，合同回读后按原令另行派作者，序号 92 仅作未派时查零的预期序号。232 作者及独审未派，首次 G00 未取，结果目录未建，业务写者 0。235 裁定、检查点及 236 合同实际发表回读后达本窗 5/5、本代 15/20、X17=15，停在 236 作者前。若工作继续，240、260、280 各在原席收尾、发表及回读后交接，300 或全部分析提前完成时收束。

## 固定来源与立题复核

仓库 08822407d/MyOS2。L = refs/remotes/origin/agent/MYOS2-LEAD-002，E = refs/remotes/origin/claude/dazzling-cori-q0dnyt，T = refs/remotes/origin/time，M = refs/remotes/origin/master，H 为历史 source-master:HEAD。下表版本、Git Blob、SHA-256 均为各自短十二位，B/LF/CR/TAB 为物理字节、换行、回车、制表；切片包含两端和行尾。键值摘要按原键序、紧凑分隔的非 ASCII 原字 UTF-8 JSON 取值。独立原件以逻辑名和原字节识别。

| 键 | 路径或具名原件 | ref @ 版 | Blob / SHA | B/LF/CR/TAB |
| --- | --- | --- | --- | --- |
| C301 | agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md | L @ cc53830f3725 | fc0133ef8a8f / 3981a2e6e5e9 | 49319/405/0/0 |
| AD230 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md | L @ cc53830f3725 | b8d5866bdd9f / 314c8cd5b532 | 89696/761/0/0 |
| K230 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-fat-entry-cursor230-reviewed-vfs-inode-superblock-flags231.md | L @ cc53830f3725 | 328a70ee45de / 43e0467198cb | 12232/180/0/0 |
| I231 | 第231批具名独审原件（同轮裁定内嵌） | 本机冻结件 @ ea0b80afdeaf | 1ad0652a544d / ea0b80afdeaf | 118661/799/0/0 |
| M231 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/MANIFEST.md | E @ 93e971b89b89 | 86d17a294ad7 / 253cc59c4086 | 137822/77/0/0 |
| T231 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags.md | E @ 93e971b89b89 | 7906175d682c / 04a35598582d | 69021/79/0/0 |
| A231 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/facts-and-boundaries.yaml | E @ 93e971b89b89 | 5d336f2b289e / da58d840a5ca | 123576/187/0/0 |
| B231 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags-paths.dot | E @ 93e971b89b89 | 134ce42624ab / 6205b33650f9 | 144096/191/0/0 |
| D231 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml | E @ 93e971b89b89 | 9fb8afaa2820 / 8d2acea289e4 | 1645164/411/0/0 |
| E231 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/evidence.md | E @ 93e971b89b89 | 9fa025dbfcd5 / 25124833fa41 | 92061/182/0/45 |
| D230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml | E @ a17d072bca0f | 459cf9b5ac2b / 46d728d0b888 | 1578730/402/0/0 |
| A226 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml | E @ 24f58445072b | 14adb0316843 / 3cda48268d48 | 104327/153/0/0 |
| A227 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml | E @ 4e2486c25b41 | e68da1ed93f2 / a62995a3141f | 68266/188/0/0 |
| A228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml | E @ 653a77340578 | a5f1fdca3e7f / 55bf8f229af5 | 44315/152/0/0 |
| FIRST231 | U231-first-record.json | 本机冻结件 @ cb5b99874aa4 | d812ad0e85cb / cb5b99874aa4 | 149097/6004/0/0 |
| OWNER | X17 第231至235批原处授权 | 本机冻结件 @ 77bca7c12242 | eb9f804c7c56 / 77bca7c12242 | 1820/44/0/0 |
| ASSIGN | 本设计席实派 | 本机冻结件 @ 2cf4b1c1c355 | add2d0d8b65f / 2cf4b1c1c355 | 557/16/0/0 |
| ADOPT | 第231批独审回单 | 本机冻结件 @ 29b9d30ac145 | a579d4dc7e18 / 29b9d30ac145 | 1488/24/0/0 |
| STOP | 第231批作者停笔原件 | 本机冻结件 @ 35350bdde9fa | d3fbc9219047 / 35350bdde9fa | 3449/143/0/0 |
| READ | 本设计席28项读账 | 本机冻结件 @ 103ae3b28733 | 63fb5b71c415 / 103ae3b28733 | 19454/699/0/0 |
| CM | mykernel/drivers/pci/common.c | T @ a039d9803ade | 7269327c8910 / 4df8fe14f758 | 19874/737/0/976 |
| PCI | mykernel/include/linux/device/pci.h | T @ a039d9803ade | ea7f708f9879 / 775cc51862f7 | 105777/2815/0/5672 |
| RAW | mykernel/arch/x86_64/include/asm/pci_x86.h | T @ a039d9803ade | dc3b2d4513c5 / ddcd0ceceda0 | 7413/280/0/363 |
| INIT | mykernel/arch/x86_64/pci/direct.c | T @ a039d9803ade | 53d75938617a / e5a72f016dd2 | 7251/328/0/277 |
| SCAN | mykernel/drivers/pci/probe.c | T @ a039d9803ade | e808a2e9aa98 / 95278ad0ab1f | 8664/301/0/389 |
| ERR | mykernel/include/uapi/asm-generic/errno-base.h | T @ a039d9803ade | 8705e60aee51 / 14ba3fde1b5a | 1665/42/0/176 |
| C252 | agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md | L @ cc53830f3725 | c52b3fdee126 / 1d1782880b42 | 41953/367/0/0 |
| C287 | agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md | L @ cc53830f3725 | dc995d8c48d3 / 71b935743999 | 53800/368/0/0 |
| C292 | agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md | L @ cc53830f3725 | 07697a8febaa / 2cc0622c606f | 90401/484/0/0 |
| CONV | agent-workspace/conventions.md | M @ 265f8a5a04cd | ca21465d1319 / 78cf52c177ed | 6041/63/0/0 |
| PROTO | agent-workspace/tasks/00-gpt-task-protocol-v2.md | L @ cc53830f3725 | ebb0e304cf48 / 3a38f239f4a8 | 10239/117/0/0 |
| RETRY | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | L @ cc53830f3725 | 2dd70d822b3b / a60f26834a71 | 6281/79/0/0 |
| START | mykernel/arch/x86_64/pci/init.c | T @ a039d9803ade | c8b8b87faea6 / e14abbb55b93 | 1261/52/0/32 |
| UX | mykernel/include/uapi/asm-generic/int-ll64.h | T @ a039d9803ade | 14802a5ae5f4 / 99eec9bd74a3 | 874/38/0/53 |
| Y | mykernel/include/linux/kernel/asm-generic/int-ll64.h | T @ a039d9803ade | 101d49bbd30f / e169e4f1c4f8 | 906/41/0/79 |
| ACCESS | mykernel/drivers/pci/access.c | T @ a039d9803ade | 155667b09528 / 45685c61f76a | 16936/588/0/735 |
| NUMA | mykernel/arch/x86_64/pci/numachip.c | T @ a039d9803ade | 53c122df670e / b639749b397f | 3167/127/0/104 |
| MMCFG | mykernel/arch/x86_64/pci/mmconfig_64.c | T @ a039d9803ade | f9cdb87d35bb / 776dfcb19c47 | 3539/151/0/126 |
| A223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml | E @ f87b6085b1a0 | 76dc2f7e2855 / 85ecc6e13877 | 644647/136/0/0 |
| B223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot | E @ f87b6085b1a0 | fefa87fcdca2 / cead844c6285 | 722678/162/0/0 |
| A224 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml | E @ 1031eea0aeac | b3039cec8ecd / c3a620e3bc2a | 324242/154/0/0 |
| B224 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot | E @ 1031eea0aeac | 467724c2489a / f6c63a606845 | 370092/175/0/0 |
| A225 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml | E @ edd14796a535 | ac3ced3f9b49 / 471b56f40846 | 134553/125/0/0 |
| B225 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot | E @ edd14796a535 | 79116dac9f26 / 9fbe032af91e | 150560/136/0/0 |
| B226 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot | E @ 24f58445072b | 0da279ca48d8 / ca428e74eb9e | 117563/162/0/0 |
| B227 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot | E @ 4e2486c25b41 | c366129cf989 / 92b930a12679 | 76069/187/0/0 |
| B228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot | E @ 653a77340578 | 40adea97009d / 0b7ed8795478 | 48981/142/0/0 |
| A229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml | E @ bbab61ed8fc5 | 57830d111610 / 5836e23da4f4 | 71789/199/0/0 |
| B229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot | E @ bbab61ed8fc5 | 5c028e70db94 / 0d505ae747d8 | 80811/209/0/0 |
| A230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml | E @ a17d072bca0f | ab639fdb29da / 5116dd453604 | 106386/233/0/0 |
| B230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot | E @ a17d072bca0f | 80668f1f5ce2 / 4975253fcf45 | 119274/221/0/0 |
| I230 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md 内嵌独审 L85–761 | L @ cc53830f3725 | ae1648cc8ec9 / 14c1d321eb04 | 85928/677/0/0 |
| T_FLAGS | mykernel/scripts/options_flags.cmake | T @ a039d9803ade | 6019436417ad / 67d64e8ae02f | 2658/84/0/87 |
| M_FLAGS | mykernel/scripts/options_flags.cmake | M @ 265f8a5a04cd | 6019436417ad / 67d64e8ae02f | 2658/84/0/87 |
| H_FLAGS | mykernel/scripts/options_flags.cmake | H @ e8e60cd19540 | 69f129d529fe / fb42dce04a4a | 2546/78/0/83 |
| T_PANIC | mykernel/debug/panic.c | T @ a039d9803ade | 2e9d5b195559 / 08104a5fa836 | 6472/213/0/210 |
| M_PANIC | mykernel/debug/panic.c | M @ 265f8a5a04cd | 2e9d5b195559 / 08104a5fa836 | 6472/213/0/210 |
| H_PANIC | mykernel/debug/panic.c | H @ e8e60cd19540 | a66882bf491d / 45f2862ffa29 | 6476/213/0/210 |

C252 L276、C287 L241–243、C292 L196–198 各自记类别分派、配置读数后写入设备头、功能坐标与显示。C287 已用 SCAN 的绑定附近作导航，承接的是已经交付的字段值。此次直接查安装时保留哪个表、哪一路短路求值及读写实参的身份。 [C252 L276–276](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L276-L276) [C287 L241–243](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md#L241-L243) [C292 L196–198](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L196-L198)

实查前 L@4196f1a33f6c、L@cc53830f3725、前 E@a17d072bca0f、E@93e971b89b89 各固定提交的 agent-workspace 全文本，以下七词逐词均为 0 文件、0 物理行。T 固定 mykernel 用同样区分大小写的整词检索，计唯一文件及物理行。下列清单包括声明、注释和定义，后继须分类重取，另列自身真实 G00 lead 的本合同命中。

| 整词 | T 文件 | T 行 | 固定文件与行 |
| --- | --- | --- | --- |
| pci_read | 1 | 2 | CM 53,76 |
| pci_write | 1 | 2 | CM 64,77 |
| pci_root_ops | 3 | 5 | RAW 66；CM 75,475；SCAN 288,298 |
| raw_pci_ops | 5 | 19 | RAW 125；INIT 277,287,298,313,326；START 35,42；NUMA 124；CM 30,36,37,46,47,57,58,68,69,506 |
| raw_pci_ext_ops | 6 | 17 | RAW 126；INIT 278,284；START 42；MMCFG 121；NUMA 124；CM 31,38,39,48,49,59,60,70,71,506,723 |
| pci_direct_init | 3 | 4 | RAW 135,138；INIT 270；START 40 |
| pci_domain_nr | 4 | 10 | ACCESS 164；CM 55,56,66,67,662；SCAN 143；PCI 1981,1991,2144 |

下列稀疏窗只作固定检索的原证。按所列行次升序拼接原始行（含尾，每行一次）计算列末四数与 SHA。单句断言须另取连续的实引窗。

| 源码卡 | 匹配物理行的有序并集 | 拼接原字节 B/LF/CR/TAB · SHA |
| --- | --- | --- |
| RAW | 66,125,126,135,138 | 209/5/0/2 · 83bfd9ef78aa |
| INIT | 270,277,278,284,287,298,313,326 | 282/8/0/12 · 2305eaf5bff0 |
| START | 35,40,42 | 134/3/0/3 · 4577a14deedc |
| MMCFG | 121 | 34/1/0/1 · dfd5b20dc4ae |
| NUMA | 124 | 57/1/0/1 · a439f9e8cfff |
| ACCESS | 164 | 46/1/0/3 · 0b4c45a12922 |
| CM | 30,31,36,37,38,39,46,47,48,49,53,55,56,57,58,59,60,64,66,67,68,69,70,71,75,76,77,475,506,662,723 | 1676/31/0/38 · 9550725f7849 |
| SCAN | 143,288,298 | 139/3/0/4 · f320fe00e44d |
| PCI | 1981,1991,2144 | 181/3/0/3 · 659abdc424da |

SCAN L293–299 是真实源中的绑定位置。CM L30–31 为两个表指针定义，L33–51 为已注释的同类代码。活动路由在 CM L53–78。START L40 为 pci_direct_init 的调用文本，INIT L270–288 才是本合同选取的安装体；INIT L326 的另一处赋值只作范围识别。PCI L1981 的活动体总返回 0。CM 中 domain 分支保留原表达式。没有给非零域另造有效样例。

## 普通功能与十个验收输入

每案独立。读为 R、写为 W，各只取一次对应的根表成员。C 指稳定的 pci_direct_conf1 表，B 与 X 分别是另两个有效且具备两成员的题设表，∅ 为空。初始化列为 1 时按 INIT L270–288 先单次推导，参数 type 给 1；本段活动语句直接写 C，已有扩展表返回，无扩展表则也写 C。列为 0 时直接取题设前态。SCAN 的绑定在本题作为进入根表的先决条件，不逐案模拟总线扫描。模型中没有并发写者。

对第 i 案（1 起），bus->number 给 unsigned char 的 i，devfn 给 unsigned int 的 2i，where、size 给表列 int。读有独立有效 u32 槽 R_i，初值 i，输入为它的指针；写值给 u32 的 1000+i。RAW L118–123 的六参数须逐个对实参，标明域与总线号的无符号值、未改的 devfn、where、size，以及最后一个参数的地址身份或标量值。以 Y L19、UX L27 核 u32。域函数从本固定体得 0，不读 bus 成员；只在所选回调的参数处取 bus->number。返回 int 即原回调给定值，选不到表时由包装体生成 -EINVAL（ERR L28）。读回调的副作用和读槽调用后值在黑盒边界止证。没有调用的读路才可由包装体推断槽保留。写路止于按值传入。源码字段取值与整句条件求值分别登账，保持 C 对函数实参求值次序的自由。

| 案 | 方向 | 先初始化 | 基础/扩展前态 | where / size | 题设回调 int | 后态 | 选中来源 | 包装 int | 非零边数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | R | 0 | B / X | 0 / 4 | 7 | B / X | 基础 | 7 | 5 |
| V02 | W | 0 | B / X | 255 / 1 | -5 | B / X | 基础 | -5 | 5 |
| V03 | R | 0 | ∅ / X | 254 / 2 | 13 | ∅ / X | 扩展 | 13 | 6 |
| V04 | R | 0 | ∅ / ∅ | 252 / 4 | 无调用 | ∅ / ∅ | 本地 | -22 | 6 |
| V05 | W | 0 | B / X | 256 / 4 | 0 | B / X | 扩展 | 0 | 5 |
| V06 | W | 0 | B / ∅ | 256 / 4 | 无调用 | B / ∅ | 本地 | -22 | 5 |
| V07 | R | 1 | ∅ / ∅ | 252 / 4 | 9 | C / C | 基础 | 9 | 7 |
| V08 | W | 1 | B / X | 256 / 2 | -22 | C / X | 扩展 | -22 | 7 |
| V09 | R | 1 | B / ∅ | 512 / 1 | 3 | C / C | 扩展 | 3 | 7 |
| V10 | W | 1 | ∅ / X | 16 / 4 | 11 | C / X | 基础 | 11 | 7 |

V02 与 V05 分别从 255 与 256 观察分界。V03 低偏移基础为空时回落到扩展。V07、V09 的两表最后同指 C，须区分所取的槽位、所选指针与所调成员。V04 与 V08 均得 -22，一笔由本地构造，另一笔保留扩展回调的有类型原值。V07、V08 又区分补装与保留扩展。V04 是两表皆空的读路，无回调、无 bus->number 取值，读槽 R_4 保留原值 4。

## 两份独立的有向图

A 从安装与读写两段的真实语句按案推导。B 从最终可用表集合及低/高偏移区间先逆向判定唯一的返回来源，再依据安装前态还原经过和赋值。两种推导独立，B 以真实 DOT 箭头承载边，案属性属于该条箭头。先各自成形再交叉比对。初始化与调用是题设串行的两个片段，两者由明确的后态/前态相接。图中的 root_read/root_write 是契约观察入口，return_int 是包装体返回。

| 边 | 方向 | 何时经过 | 定义或实引行 | 十案经过 |
| --- | --- | --- | --- | --- |
| E01 | init → base_installed | 有初始化，基础指针赋 C | INIT 270–277 | 4 |
| E02 | base_installed → ext_kept | 初始化且原扩展表存在，返回 | INIT 278–279 | 2 |
| E03 | base_installed → ext_installed | 初始化且原扩展表空，赋 C 后返回 | INIT 278、284–285 | 2 |
| E04 | root_read → domain | 本案取读成员，domain 取 0 | CM 53、56、76；PCI 1981 | 5 |
| E05 | root_write → domain | 本案取写成员，domain 取 0 | CM 64、67、77；PCI 1981 | 5 |
| E06 | domain → offset_test | 原 domain 等于 0，继续比较偏移 | CM 57 或 68 | 10 |
| E07 | offset_test → base_test | where 小于 256，求基础表指针 | CM 57 或 68 | 6 |
| E08 | offset_test → ext_test | where 至少 256，跳过基础表取扩展条件 | CM 57、59 或 68、70 | 4 |
| E09 | base_test → base_call | 基础指针存在，取本方向成员及实参 | CM 57–58 或 68–69 | 4 |
| E10 | base_test → ext_test | 基础指针为空，转查扩展 | CM 57、59 或 68、70 | 2 |
| E11 | ext_test → ext_call | 扩展指针存在，取本方向成员及实参 | CM 59–60 或 70–71 | 4 |
| E12 | ext_test → local_error | 扩展指针为空，得到本地负 EINVAL | CM 59、61 或 70、72；ERR 28 | 2 |
| E13 | base_call → return_int | 基础回调的约定 int 直接返回 | CM 58 或 69 | 4 |
| E14 | ext_call → return_int | 扩展回调的约定 int 直接返回 | CM 60 或 71 | 4 |
| E15 | local_error → return_int | 无回调，传出本地 -22 | CM 61 或 72；ERR 28 | 2 |

每图 10×15 格，依次计候选坐标、非零、零、经过数，每图 150/60/90/60。V04、V07、V08 分别手算全部 15 格，三样每图 45/20/25/20。每案一次根调用，全体读写各 5 笔，基础/扩展/本地各 4/4/2。安装基础写 4 次，扩展写 2 次、保留 2 次。保留时原扩展指针可实读但没有写。逐案登记实际来源、可用候选、按条件求值或跳过的表、选择及回调成员的读取、参数、写入、终点及其类型。短路跳过的全局表指针与本地返回时跳过的总线号要与值为零分开。实际 C 抽象表达式的再次取指针与表成员读取不得误计为机器访存次数。

每格有同一案号、真实边与方向、激活条件、经过数、实读原值/写前后、实际和候选出处、有类型终点。零格给具体原因，实际源与操作为空。A 的正文键、B 的箭头与案属性各有独立物理索引。签定两件后再读其每个坐标；记录原签、时间、逐案逐边和三样实值。A 与 B 均须能独立复算，样本由各自已签成品取出，后写件用短索引回指该份实体。

## 源码原窗与 P2 引文

本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。八个强制 P2 槽分别标记其固定相对路径::符号，紧跟 1–5 行实际定义体内的逐字引文。表内文件代号由来源表展开。各槽只断言所引原句足以支持的事实。后续作者在 evidence.md 按固定对象原缩进和行尾逐一重取；其他五件引用已登记的相同物理键，自己另作 VERIFIED 者另记原引。设计 P6 为 0/0/0。

| 槽 | 固定文件::符号与定义 | 逐字候选窗及含尾物理指纹 | 命题 |
| --- | --- | --- | --- |
| Q01 | INIT::pci_direct_init · L270–288 | INIT L277–279 · 69/3/0/7 · 32e1b38cb3dd | 先赋基础表，已存在扩展表则立即返回。 |
| Q02 | INIT::pci_direct_init · L270–288 | INIT L284–285 · 49/2/0/4 · 4fac9bfdf557 | 将扩展指针置为 C，随即返回。 |
| Q03 | SCAN::myos_scan_pci_devices · L289–302 | SCAN L298 · 34/1/0/3 · 98d9a60993a2 | 本地总线的 ops 指针赋为根表地址。 |
| Q04 | PCI::pci_domain_nr · L1981–1981 | PCI L1981 · 63/1/0/1 · 042ca82e0145 | 本固定内联定义的 domain 为 0。 |
| Q05 | CM::pci_read · L53–62 | CM L57–58 · 124/2/0/3 · cd4b8e0d03d0 | 小偏移且基础表存在时按读成员传指针并返回。 |
| Q06 | CM::pci_read · L53–62 | CM L59–61 · 119/3/0/4 · e9edbcf71594 | 其余读路先查扩展表，未选中时本地负 EINVAL。 |
| Q07 | CM::pci_write · L64–73 | CM L68–69 · 125/2/0/3 · ebe7e70bba7b | 小偏移且基础表存在时按写成员按值传递并返回。 |
| Q08 | CM::pci_write · L64–73 | CM L70–72 · 120/3/0/4 · 05f6efdba225 | 其余写路按扩展表返回或本地负 EINVAL。 |

| 实际来源 | 用途与固定链接 |
| --- | --- |
| CM L30–31 · 100/2/0/0 · 2fcca0c01d58 | 两张原始表 [CM L30–31](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/common.c#L30-L31) |
| CM L33–51 · 707/19/0/18 · 7be6c18e357d | 注释对照 [CM L33–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/common.c#L33-L51) |
| CM L53–62 · 464/10/0/9 · 70076c922b07 | 读包装完整体 [CM L53–62](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/common.c#L53-L62) |
| CM L64–73 · 467/10/0/9 · 32b41d7e231e | 写包装完整体 [CM L64–73](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/common.c#L64-L73) |
| CM L75–78 · 70/4/0/4 · 3de907c31070 | 根表 [CM L75–78](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/common.c#L75-L78) |
| PCI L836 · 58/1/0/7 · 9688215945b5 | 总线 ops 指针 [PCI L836–836](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L836-L836) |
| PCI L840 · 43/1/0/6 · 18165c9f51a2 | 总线号类型 [PCI L840–840](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L840-L840) |
| PCI L950–956 · 362/7/0/16 · 42e0d5a247b2 | 根表成员签名 [PCI L950–956](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L950-L956) |
| PCI L1981 · 63/1/0/1 · 042ca82e0145 | 域值 [PCI L1981–1981](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L1981-L1981) |
| RAW L118–126 · 341/9/0/10 · 65cdd711bbca | 原始回调六参数与表声明 [RAW L118–126](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/pci_x86.h#L118-L126) |
| INIT L88–91 · 96/4/0/4 · e3a91ccb7084 | C 的成员绑定 [INIT L88–91](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/pci/direct.c#L88-L91) |
| INIT L270–288 · 490/19/0/30 · 92bbf59a98ef | 安装体及已注释条件 [INIT L270–288](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/pci/direct.c#L270-L288) |
| INIT L326–327 · 45/2/0/2 · 8d31dd732add | 另一处赋表与返回 [INIT L326–327](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/pci/direct.c#L326-L327) |
| START L40 · 24/1/0/1 · 65cee02ceb6a | 初始化真实调用文字 [START L40–40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/pci/init.c#L40-L40) |
| SCAN L293–299 · 169/7/0/21 · 04f8ce2ce84b | 内存中 bus、number 与 ops 绑定 [SCAN L293–299](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L293-L299) |
| ERR L28 · 43/1/0/5 · e4a274862462 | EINVAL 数值 [ERR L28–28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28-L28) |
| Y L19 · 21/1/0/3 · 6a95b7c2b4c7 | u32 别名 [Y L19–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L19-L19) |
| UX L27 · 30/1/0/3 · f9ff53293ba0 | 底层 unsigned int [UX L27–27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L27-L27) |
| C252 L276 · 1162/1/0/0 · 1ddb1c561335 | 类别分派旧范围 [C252 L276–276](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L276-L276) |
| C287 L241–243 · 1717/3/0/0 · 8b60a5a90472 | 读数已交付的旧范围 [C287 L241–243](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md#L241-L243) |
| C292 L196–198 · 2215/3/0/0 · 920da19cd964 | 坐标和表示的旧范围 [C292 L196–198](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L196-L198) |

## R231-01 的三个独立补正入口

I231 L48–68、570、572、799 是缺口的具名首笔、签词、D00 决定与署名。C301 L299–305、334–349 要求每件实际消费的历史来源能复开整图和样本。D230 与 D231 保留原笔。D232 的补正按 A226、A227、A228 分作三条。每条同时保留 D230 L400 的 /retained_historical_graphs/A/original_N/origin 原值、D231 L408 同根 /range 原值、D231 L27 /source_ranges/原范围键 的完整对象。三处实值和原键类型各自记录。源版本、Blob、整件指纹见来源表。原窗与完整坐标集合须分别复算。

| 旧入口 | 含尾物理窗 | 实质用处 |
| --- | --- | --- |
| D230 | D230 L400 · 37144/1/0/0 · 1a31d8ccc94c | 三旧窗的 origin 字符串 |
| D231 | D231 L408 · 27924/1/0/0 · 12c863cd4c90 | A 三根的 range 字符串与原索引 |
| D231 | D231 L27 · 614743/1/0/0 · 31e0c5274196 | 三条物理窗登记与同源样本 |
| I231 | I231 L570 · 189/1/0/0 · 3afedae4e0ab | R231-01 首签行 |
| I231 | I231 L572 · 261/1/0/0 · 67ea11cb1e3e | D00-231 开放项 |
| I231 | I231 L799 · 168/1/0/0 · 834a12ce24c9 | 独审末签 |

| 图 | 两代原字符串 | 串值 / 登记对象 SHA | 原窗 B/LF/CR/TAB · SHA | 只用原窗四数 | 实际格首末（含中间案头） | 全图四数 | 三样与四数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A226 | A226.L50-151 | 5cc40a9cda6d / a98c76258ca3 | 77756/102/0/0 · 993232c3f21f | 89/53/36/53 | A226 L55–152 · 78612/98/0/0 · 68fc91667d4b | 90/54/36/54 | P02,P04,P05 · 30/19/11/19 |
| A227 | A227.L64-187 | b77e2c46df59 / 8ee1ca19ab5c | 50166/124/0/0 · a2ae9e47e23c | 117/52/65/79 | A227 L61–187 · 51156/127/0/0 · 062c80164c8b | 120/54/66/81 | V02,V04,V06 · 45/25/20/44 |
| A228 | A228.L54-151 | 0e392f2b6a1f / 95c8512f747b | 30234/98/0/0 · 327dfd03d2cb | 79/60/19/60 | A228 L66–152 · 29255/87/0/0 · f4ddb727ed82 | 80/61/19/61 | V02,V03,V06 · 30/23/7/23 |

| 实格 | 原 YAML 键 | 原格类型及值 SHA | 经过字段类型及值 SHA | 次数 | 端点 | 含尾物理指纹 |
| --- | --- | --- | --- | --- | --- | --- |
| A226 L152 | /projections/P09/E10 | dict[13] · cc67e3904f1d | /takes · int · 6b86b273ff34 | 1 | create_done → observed | 1369/1/0/0 · 1c26d04463e4 |
| A227 L61 | /cells/V01/E01 | dict[7] · c093c456561c | /takes · list[1] · 17ced5e40713 | 1 | entry → scan | 367/1/0/0 · c012d594c628 |
| A227 L62 | /cells/V01/E02 | dict[7] · 214283e91e18 | /takes · list[0] · 4f53cda18c2b | 0 | scan → range | 192/1/0/0 · 14d99507f24c |
| A227 L63 | /cells/V01/E03 | dict[7] · b3e3cc405172 | /takes · list[1] · e2ef31990ce0 | 1 | scan → done | 431/1/0/0 · 6118b22cda2c |
| A228 L152 | /cells/V08/E10 | dict[11] · 233000f7aa34 | /count · int · 6b86b273ff34 | 1 | margin → done | 321/1/0/0 · a5544a66213a |

A226 从 /projections/P01/E1 到 /projections/P09/E10，以原 E1…E10 拼法逐案枚举。A227 从 /cells/V01/E01 到 /cells/V08/E15，次数是 takes 原列表长度。V01/E02 的显式空列表仍占一格。其方向从同图 /edges/{E01,E02,E03} 的 tail/head 重取，分别在 A227 L44–46。A228 从 /cells/V01/E01 到 /cells/V08/E10，以原整型 count 计次。每条补正独立重开已登窗与原样窗的并集、被漏格和完整坐标集合，复算逐案、逐边、三样与全量。整窗含案头，计数按实际坐标筛选。补后分别守住 90/54/36/54、120/54/66/81、80/61/19/61。

D232 在实件中给三条路径各自的源版、原字符串与类型、旧登记对象原键及值、完整实格与原行、五格各自的真正经过字段及实际消费。T232、E232、M232 按写作先后回读已签 D232 的三条补正和尾签，以及各自断言实际引用的 A 原窗。A232、B232 两件只列签时已经具备的来源。E232 给三条对照的取数结果，M232 按最终签件核齐。固定样本、窗口、指纹、字段类型、零格及端点缺任一所需原凭，相应子项仍开放。

作者标 REPAIRED_PENDING_INDEPENDENT_REVIEW，作者判闭数为零。232 停笔后另一具名独审须从两代冻结登记及三份 A 逐一重新解析，独立给三处旧/新四数、五格各自的经过和三样，核 D232、T232、E232、M232 的实际最终引用。独审对 R231-01 单独签词，随后按 R231 文档开放集合及上次 D00-231 记录另作一笔 D00-231 决定。原 R230-01 和 D00-230 已签闭。技术 81 门依各自实证单列。

## 205 项签词、81 个技术门及原签索引

以完整匹配定位同轮正式裁定 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md 内嵌 I231（118661 字节、799 LF，Blob/SHA 1ad0652a544d/ea0b80afdeaf）。本合同冻结时该裁定待同轮发表。实派后从实际同轮 lead 提交找原件唯一完整字节匹配，登记外层行偏移、内外整件与各行含尾指纹，回读最终裁定、合同及检查点。AD230 内 I230 的实际偏移 3768 字节，外层 L85–761，I230 首行等于外层 L85。

I231 六列签词为 L366–570。1 起序号 i 的限定 ID、当次签词、前签／来源、前审或首笔、D231 所在行及本次复核依据均取 I231 L365+i，终签 L799。前 203 行各可回 D231 L48+i /historical_signed_rows/{原限定ID}、I230 L377+i、AD230 L461+i，逐键读原签者、原版、原顺序和原值。I231 第 204 行是 U231-01 的首签，第 205 行是 R231-01 的首签。R230-01 原六列在 I231 L568 已转本次签闭。D00 另见 L572，205 个限定 ID 独立计数。

| 固定源与原边界 | 用途 |
| --- | --- |
| I231 L48–68 · 3335/21/0/0 · 99821479d2ff | 三图五格首笔及原修复条件 |
| I231 L202–221 · 2791/20/0/0 · 94841baee9dd | R230-01 和 D00-230 分签 |
| I231 L230–309 · 10339/80/0/0 · 02229e068b79 | 前 80 门一门一行、原件与原指针 |
| I231 L311–313 · 943/3/0/0 · 96abea004028 | U230 原门与 U231 首笔条件 |
| I231 L328–342 · 1185/15/0/0 · de8054cf7ecf | 216–230 作者冻结、审后、签行 |
| I231 L348–358 · 1016/11/0/0 · b0fff8b32320 | 历史各图与修补归属 |
| I231 L366–570 · 26612/205/0/0 · 40a74a984117 | 205 条具名原签 |
| I231 L569–570 · 349/2/0/0 · 1867affeb82e | 本批 U 与 R 两条新增签词 |
| I231 L572 · 261/1/0/0 · 67ea11cb1e3e | 审后四数与本批类数 |
| I231 L799 · 168/1/0/0 · 834a12ce24c9 | 独审签字 |
| D231 L26–28 · 660764/3/0/0 · f3fdd3dd5d78 | 源版本、物理窗与消费索引 |
| D231 L39–45 · 78126/7/0/0 · a7403a7d4aac | 当图、首笔、上次补正及新增门 |
| D231 L49–251 · 169523/203/0/0 · b07b95e43859 | 前 203 签词的作者冻结索引 |
| D231 L253–332 · 486478/80/0/0 · 17356b22b16b | 80 个初始技术门的原根、键序及差异索引 |
| D231 L334–390 · 119885/57/0/0 · 7f8a294a5613 | 57 件各自首次发表源与原签索引 |
| D231 L392–406 · 9551/15/0/0 · 72fbe0e93b3f | 216–230 每批作者冻结、独审、署名 |
| D231 L408–411 · 56583/4/0/0 · 061aabd23068 | A/B 历史图、冻结四数与文件尾签 |

老技术门第 j 个（1 起）取 I231 L229+j 和 D231 L252+j /technical_gates/{限定ID}，经 original 的 key/range 和 root_fields 到首次发布文件。下表文件名均为 deferred-findings.yaml。完整路径为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 加表中子目录、斜杠和文件名，执行 ref 为 E。I231 的一门一行表同列原根类型、实际原窗和指纹。下表直接指向首次发布件。

| 首件 | 执行结果子目录 | 固定执行 | Blob / SHA | I231 门原行 | D231 门原行 | D231 署名卡/自签 |
| --- | --- | --- | --- | --- | --- | --- |
| OD174 | kernel-packed-bcd-174 | b1399c949365 | c81b9a45724b / 398b6196d06c | 230–231 | 253–254 | 334 |
| OD175 | kernel-rtc-calendar-fields-175 | 3221fd6694e9 | a66a6c581707 / 5ecce74e398f | 232–233 | 255–256 | 335 |
| OD176 | kernel-wide-product-scaling-176 | bebc77514916 | 77c1375c5c4a / 28dcd06f772c | 234–235 | 257–258 | 336 |
| OD177 | kernel-integer-rounding-177 | b96fa017a84c | 49c4f06742a6 / f79eb0bea32a | 236–237 | 259–260 | 337 |
| OD178 | kernel-bit-rotation-sign-extension-178 | 44222d7c168a | c55110b0bba0 / e3422e41eb11 | 238–241 | 261–264 | 338 |
| OD179 | kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 | 0366cee79d7c / 1aa7483a310e | 242–243 | 265–266 | 339 |
| OD180 | kernel-elf-info-fields-180 | 341c0ed276d6 | 441fb44a45b7 / f493b3e6e9e5 | 244–245 | 267–268 | 340 |
| OD181 | kernel-device-number-fields-181 | f604678d9ef1 | 3dc3a8a1770b / aa103613d1de | 246–247 | 269–270 | 341 |
| OD182 | kernel-pci-class-dispatch-182 | 792c5000c8c5 | e4507e5d6c53 / cc9d65f15dd7 | 248–249 | 271–272 | 342 |
| OD183 | kernel-keyboard-scancode-consumption-183 | e6afac9fce0a | e9a32ec83af6 / f90cf6343285 | 250–251 | 273–274 | 343 |
| OD184 | kernel-tty-positioned-output-184 | 2c5f2b3a0c4c | 54639bb4ce70 / ecb6348da76a | 252–254 | 275–277 | 344 |
| OD185 | kernel-errno-name-lookup-185 | 3e453ef865ee | b0868cf01fcd / ac18921c7d91 | 255–256 | 278–279 | 345 |
| OD186 | kernel-bitmap-complement-186 | a920ec4d1014 | 56094b21993c / f10fc78cfaee | 257–259 | 280–282 | 346 |
| OD187 | kernel-fat-alias-checksum-187 | c7ec472fb901 | 9e1ff679245e / ccc0bdf06a36 | 260–261 | 283–284 | 347 |
| OD188 | kernel-ata-identify-capacity-188 | 40460128d004 | a7234c53395b / 40c213b784e2 | 262–263 | 285–286 | 348 |
| OD189 | kernel-ata-disk-naming-189 | e8a607809191 | cbf9e9cb4833 / 9a332a0f31e3 | 264–265 | 287–288 | 349 |
| OD190 | kernel-ata-sector-geometry-190 | 06c13a4e7176 | d96df92b3c61 / 4c0e6b702b99 | 266–267 | 289–290 | 350 |
| OD191 | kernel-ata-multiple-count-191 | bca848e9ff22 | d4d815625f1d / e15fc8599a69 | 268–269 | 291–292 | 351 |
| OD192 | kernel-ata-taskfile-address-192 | 5d728b2a17cd | 58841c9fb573 / b01ced01cebc | 270–271 | 293–294 | 352 |
| OD193 | kernel-ata-flush-capability-193 | 6d5a42f56122 | f88a0a4333ba / 63c4238d7a8d | 272 | 295 | 353 |
| OD194 | kernel-ata-protocol-classification-194 | 1c334a46913b | f7244bcd63b3 / e1bf4828b866 | 273 | 296 | 354 |
| OD195 | kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b | cf9118a9a75f / 920039973601 | 274 | 297 | 355 |
| OD196 | kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 | 6a73a3eb70f8 / b2bebf2b1a83 | 275 | 298 | 356 |
| OD197 | kernel-ata-sct-capabilities-197 | cc6afad68774 | 76c29ce79ada / 0a54c8e9ff91 | 276 | 299 | 357 |
| OD198 | kernel-ata-status-returns-198 | b726e21576be | 2e987252e037 / fea5f53d413e | 277 | 300 | 358 |
| OD199 | kernel-ata-cache-settings-199 | e0e958f2f59d | 7ec8b1f35322 / 638b82133d74 | 278 | 301 | 359 |
| OD200 | kernel-byte-case-mapping-200 | 1e3cea1b4afd | beebd5fe6c80 / 6668aecdfb02 | 279 | 302 | 360 |
| OD201 | kernel-count-page-orders-201 | 98129d5da5ed | 3275c3664b30 / 54578677248f | 280 | 303 | 361 |
| OD202 | kernel-cpu-identity-fields-202 | 477102a8ac40 | 92c677039d6b / 2c80d3477f0d | 281 | 304 | 362 |
| OD203 | kernel-cpu-cache-geometry-203 | a057d8d960e4 | c5be26050255 / 24636fd04f4a | 282 | 305 | 363 |
| OD204 | kernel-cpu-capability-words-204 | 37f4f7283f87 | 0c80e8b70623 / 0ac02c128bf1 | 283 | 306 | 364 |
| OD205 | kernel-dentry-type-state-205 | 8a36a195b4bd | 5c86e7df9055 / 617f39ab4f3c | 284 | 307 | 365 |
| OD206 | kernel-fs-type-registry-206 | f0a53e9be8cc | 82d096df3a93 / 18777c307309 | 285 | 308 | 366 |
| OD207 | kernel-superblock-statfs-207 | b95a7b943914 | 52d13a9cc2a1 / 1e38ed4e0226 | 286 | 309 | 367 |
| OD208 | kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 | b57b7087955b / dda1739f0f24 | 287 | 310 | 368 |
| OD209 | kernel-dcache-directory-cursor-209 | c1aa06f3db5c | 688599f4a9fc / 8272de7c57d6 | 288 | 311 | 369 |
| OD210 | kernel-mount-tree-pathwalk-210 | 70ec23a6e021 | e92eca9bbbae / 88d0507a6ab3 | 289 | 312 | 370 |
| OD211 | kernel-devtmpfs-mount-context-211 | 65bdd0f9361d | d9c39d4bd39f / 7614e8786fd1 | 290 | 313 | 371 |
| OD212 | kernel-block-device-inode-lookup-212 | 3c125777367a | 929aa725b8da / 94b0e5417ead | 291 | 314 | 372 |
| OD213 | kernel-cdev-range-map-213 | ec37b2660cd3 | 9353dd80a875 / f3fd0791c6dc | 292 | 315 | 373 |
| OD214 | kernel-hlist-membership-214 | ab5082b86f47 | 44c196272970 / 11a17f1313d4 | 293 | 316 | 374 |
| D215 | kernel-block-capacity-views-215 | db74f81d30f9 | a7db623e07f0 / 57a495c5ff25 | 294 | 317 | 375 |
| D216 | kernel-list-range-dequeue-216 | d4b4805b5cd6 | cbb2c3667c7d / 72272935a77f | 295 | 318 | 376 |
| D217 | kernel-pci-header-fields-217 | aac6ed240413 | 522770f17858 / c3314f23ade2 | 296 | 319 | 377 |
| D218 | kernel-fat-mode-attrs-218 | de0a3519c60a | 34dcb3a025d1 / 97c844b52a87 | 297 | 320 | 378 |
| D219 | kernel-uid-gid-projections-219 | 10f03c00a907 | 299336a5d1dc / 5a34a8435425 | 298 | 321 | 379 |
| D220 | kernel-nice-priority-scales-220 | b66fb134d84a | 43586e51f037 / 94222f59b7f4 | 299 | 322 | 380 |
| D221 | kernel-folio-extent-geometry-221 | 9810123f7254 | 1e92fd7efea2 / d35909090da6 | 300 | 323 | 381 |
| D222 | kernel-pci-function-coordinates-222 | bff88e261b48 | 6162a2c185ce / 0bf61f3694bb | 301 | 324 | 382 |
| D223 | kernel-pending-signal-selection-223 | f87b6085b1a0 | 62bc7bbd29f8 / 2ccea048c790 | 302 | 325 | 383 |
| D224 | kernel-fat-first-cluster-fields-224 | 1031eea0aeac | 03eb91bfa6d5 / 1610699ef7b1 | 303 | 326 | 384 |
| D225 | kernel-signal-mask-word-edits-225 | edd14796a535 | 44f958b07364 / b84050d1fb73 | 304 | 327 | 385 |
| D226 | kernel-workqueue-idle-threshold-226 | 24f58445072b | bd9fe22ce6c9 / 49286b5fe879 | 305 | 328 | 386 |
| D227 | kernel-e820-map-labels-227 | 4e2486c25b41 | aea4ec745128 / c9e509f884dc | 306 | 329 | 387 |
| D228 | kernel-clocksource-conversion-span-228 | 653a77340578 | 3dd9c3427c38 / f63fa756cd49 | 307 | 330 | 388 |
| D229 | kernel-ktime-order-predicates-229 | bbab61ed8fc5 | fd3b4d568a2e / 5da6ab1ea563 | 308 | 331 | 389 |
| D230 | kernel-fat-entry-cursor-230 | a17d072bca0f | 459cf9b5ac2b / 46d728d0b888 | 309 | 332 | 390 |
| D231 | kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 | 9fb8afaa2820 / 8d2acea289e4 | 312、569 | 44–45；FIRST231 | 9–18、411 |

本席从首次发布的 57 件重开前 80 个原根的 988 个有序根字段。D231 自身另增 20 个，现合 58 件、81 根、1008 个根字段。D231 L43 保留原统计范围。前 55 件的原签关联 448 项，D229 旧签列表两项、D229 和 D230 各自实头与尾签保留独立层次。D231 L42 的两个 D230→D229 旧列表索引、D229 L9–18 的十个实头键及 L397 尾签依原值保留。D231 L389、390 中 D229、D230 的 file_signature 各有 head_fields、header_window、tail_signature、tail_fields，重开 D230 L9–18、402。D231 自己 L9–18 的十个有类型头键与 L411 的七键尾签也独立登记。署名人、实例、客户端、认证、日期、签时和首时分别取实键。历史 312 处原角色、730 处显式布尔/零/空、106 处旁证、2 个父节点的计数按原统计对象保留。

D231 L44 /new_technical_gap 原 20 键的原序值 SHA 为 2e93a17c455e。另从 FIRST231 的 20 个同名根键与 D231 L45 /new_technical_first_original/fields/{字段} 三方复读。FIRST231 另有自己实际的 source_versions 与 source_ranges。FIRST231 L2–22 保留首时、身份、权限与所需证据，L23–893 列旧门差量，L894–2265 是两图实样入口，L2266 是六样的明确计数。原首时 2026-12-26T09:14:53.262042+08:00，D231 实签 09:16:13.177820+08:00。U231-01 的 author_closed=false、blocks_bounded_source_model=false、blocks_real_execution_inference=true 分别保留。只有 Owner 另授指定构建及同次有效 inode/超级块原始位值、四个查询的真实选择、带类型返回与相应实际消费者证据，才按该原门判可重开。

保留 216–230 每批独立的作者冻结、开放集合、审后、各类签词、原签。217 原审记有 G00 启动与全文返回的真实先后，218 起为作者完成本人实读与确认后才取首次 G00。D231 L392–406 各条固连原作者件、公开裁定和对应时点，I231 L328–342、344 与旧件双向核。231 新增 D231 L33、410–411 的 122/1/81/204、I231 L362–572 与 L799 的 123/1/81/205。232 作者按 231 审后集合逐项承接，列实际新增量与冻结四数；具名独审之后逐 ID 签词及分开统计。

每件只登记自己实际消费的原件与键。未变旧项用一行限定 ID、冻结版、文件键/物理行、原值类型和短指纹，共用固定版本表和确定的逐行换算。需要旧值时读原根，只展开有差量的字段和实证。原件缺键、显式 false/0、空表、空列表及字符串分别登记，保留父键、索引顺序、具名签词、原权限、需证和重开条件。D232 的索引须能独立定位每个初始文件、字段、两层签名与来历。上代全量 source_versions、source_ranges、样本 JSON 及自身旧投影以固定原件索引复用，保持本批材料可重开。

第 232 批能否从静态路由推及实际调用，取决于 Owner 另授特定构建的证据范围，并取得同一次有效总线对象的实际根表绑定、当时两张操作表在选择前的身份、实际所选成员、传递参数及其返回值的直接消费者。

232 实派作者先逐门核 81 个原授权、缺证与重开条件，特别比较 182 的类别分派、217 的设备头和 222 的功能坐标。已有同门则沿原 ID 登记本次证据。真实独立新增才当时具名首登，保存原 ID、首者、UUID、配置、时刻、两个阻断布尔、真实权限、所需同次原证、同旧门的差量与重开条件。引用上段须切实质句及含尾指纹。先冻结 A232、B232，首笔从已签两图独立取各三样；D232 将首笔键、文件签时和自签独立登记。无新增记 0。

## 历史两图的直接取数位置

A 的给定窗从首个到末个实格，按原案优先的 YAML 层解析。B 的窗从首条实际箭头到末条箭头的最后一案属性，按真实箭头和案属性解析。下面每一行均从该版原文件重取；完整路径、提交及整件指纹见来源表。各边标签按来源保留 E1/E01、L1 等原拼法。每次取格都保留原方向、实值、经过列表或整数、显式零与直接来源。样本行仍要按案号与边取齐。D231 L408–409 的历史索引指回此前原件；R231-01 三处冻结旧窗和当前补正并列保留。

| 原件 | 实际键/箭头 | 实际坐标覆盖窗 · 含尾指纹 | 三样原案 | 全窗四数 | 样本四数 |
| --- | --- | --- | --- | --- | --- |
| A223 | projections | A223 L48–126 · 120300/79/0/0 · d86f97f6a5ad | N03,N06,N08 | 72/32/40/32 | 27/12/15/12 |
| B223 | DOT | B223 L57–145 · 139540/89/0/0 · c9ff5a3e23fa | N03,N06,N08 | 72/32/40/32 | 27/12/15/12 |
| A224 | projections | A224 L50–128 · 107046/79/0/0 · 56d37c177e4b | C03,C05,C08 | 72/36/36/36 | 27/13/14/13 |
| A224 | R223_01 | A224 L132–154 · 151033/23/0/0 · fd360627b49d | N03,N06,N08 | 16/12/4/12 | 6/5/1/5 |
| B224 | DOT | B224 L58–146 · 123478/89/0/0 · 1e1c6911f992 | C03,C05,C08 | 72/36/36/36 | 27/13/14/13 |
| B224 | L1_R223/L4_R223 | B224 L154–172 · 176925/19/0/0 · cbf73d19b242 | N03,N06,N08 | 16/12/4/12 | 6/5/1/5 |
| A225 | projections | A225 L45–123 · 101174/79/0/0 · 54d0b343006f | S02,S05,S08 | 72/30/42/30 | 27/11/16/11 |
| B225 | DOT | B225 L44–132 · 116925/89/0/0 · 829ada72ed37 | S02,S05,S08 | 72/30/42/30 | 27/11/16/11 |
| A226 | projections | A226 L55–152 · 78612/98/0/0 · 68fc91667d4b | P02,P04,P05 | 90/54/36/54 | 30/19/11/19 |
| B226 | DOT | B226 L52–160 · 89899/109/0/0 · fe2145bdf024 | P02,P04,P05 | 90/54/36/54 | 30/19/11/19 |
| A227 | cells | A227 L61–187 · 51156/127/0/0 · 062c80164c8b | V02,V04,V06 | 120/54/66/81 | 45/25/20/44 |
| B227 | DOT | B227 L52–186 · 60654/135/0/0 · 1f4970f19188 | V02,V04,V06 | 120/54/66/81 | 45/25/20/44 |
| A228 | cells | A228 L66–152 · 29255/87/0/0 · f4ddb727ed82 | V02,V03,V06 | 80/61/19/61 | 30/23/7/23 |
| B228 | DOT | B228 L52–141 · 34934/90/0/0 · e6571adaf476 | V02,V03,V06 | 80/61/19/61 | 30/23/7/23 |
| A229 | cells | A229 L71–199 · 59242/129/0/0 · 32b41c81618f | V01,V02,V03 | 120/95/25/125 | 36/29/7/39 |
| B229 | DOT | B229 L65–207 · 69368/143/0/0 · 4511a9d1409b | V01,V02,V03 | 120/95/25/125 | 36/29/7/39 |
| A230 | cells | A230 L55–233 · 72758/179/0/0 · 6cbc25edd492 | V01,V03,V05 | 168/74/94/81 | 42/19/23/22 |
| B230 | DOT | B230 L39–220 · 87448/182/0/0 · 5797ef285347 | V01,V03,V05 | 168/74/94/81 | 42/19/23/22 |
| A231 | cells | A231 L58–186 · 90248/129/0/0 · 89f72fdff0e0 | V04,V06,V10 | 120/75/45/75 | 36/23/13/23 |
| B231 | DOT | B231 L59–190 · 110146/132/0/0 · d75858b36b36 | V04,V06,V10 | 120/75/45/75 | 36/23/13/23 |

224 对 223 的补正是 A 的 R223_01 和 B 的 L1_R223、L4_R223，两图各 8 案×2 边=16 格。用案号及去掉修正后缀的同一原边 ID 替换 223 原图对应格，再同其余 56 格合算，各图全量 72/32/40/32，三样 27/12/15/12。223 自身和 224 的本题图各保留原签。后继引用历史图时，按原版表中实际格与样本取数，给原件真实消费键和行尾指纹。

231 两图均 120/75/45/75，V04、V06、V10 每图 36/23/13/23。每图原始 i_sb/s_flags/i_flags 读取 40/40/15，成员写 0。A231 L31 为 summary，L187 为 author_signature，边定义 L32+j、实际格 L57+13(i−1)+j。B231 L31 为 summary，L32 是原签，箭头 L59+11(j−1)，对应案属性在其后第 i 行。i、j 从 1 起。对 231 的已冻结两图，D231 L39–40 已登记两图、各签和 72 个样本坐标，D231 L44 的 graph_origins、FIRST231 L894–2265 的两图六样、E231 L32–35、42–45 及后续逐样行各自重开。M231/T231/E231 最终署名和实际消费独立回读，作者冻结与审后保留各自时点。

| 231 实件的实质原窗 | 用途 |
| --- | --- |
| M231 L59–77 · 1981/19/0/0 · 75efce5922ed | 作者六件、两图与冻结记录 |
| T231 L42–79 · 3175/38/0/0 · 95b1ee74af7b | 四项与十案、两图汇总及签名 |
| A231 L31–45 · 4315/15/0/0 · 530b6b648b39 | YAML 汇总与实际边定义 |
| A231 L187 · 296/1/0/0 · ee121bf6c106 | A 原签 |
| B231 L31–33 · 930/3/0/0 · a3885bfb881b | DOT 汇总、原签、图体 |
| D231 L410–411 · 329/2/0/0 · b0872a05bf0e | 冻结四数与真实尾签 |
| E231 L32–37 · 44611/6/0/0 · 7a37fc684a19 | 两图、补正与原签 |
| E231 L42–80 · 4000/39/0/0 · e73e8ad3925d | 原图汇总与样本核证 |
| E231 L105–182 · 1851/78/0/45 · aedbfa7bd80e | 八个固定原引与证据签字 |
| FIRST231 L2–22 · 1380/21/0/0 · 5a5ca972b9e8 | U231 首时与重开条件 |
| FIRST231 L894–2265 · 37514/1372/0/0 · 996ff79c2ecf | 首笔实际 A/B 样本键 |
| FIRST231 L2266 · 21/1/0/0 · 2412a571d622 | 首笔样本数 |

## 分支身份、规约与发表条件

本席从完整远端 ref 分别打开 T、M，另从历史检出的 HEAD 打开 H，先核三者固定提交。每组独立完成当前行在当前、历史行在历史、历史行在当前、当前行在历史四向整行计数；T/H 与 M/H 各为 1/1/0/0。M 与 T 恰同 Blob，直接 master 的 ref 与历史 master 的 HEAD 各自按原版本登记。以下上海时间在该组两次比较结束后取得。后继作者和独审各自重取。

| 组 | 版本 | 实引窗 | 逐字值（JSON 字符串） | 本席组核时刻 |
| --- | --- | --- | --- | --- |
| FLAGS | T | T_FLAGS L41 · 42/1/0/1 · cbbe2a0a6613 | "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n" | 2026-12-26T09:48:39.364166+08:00 |
| FLAGS | M | M_FLAGS L41 · 42/1/0/1 · cbbe2a0a6613 | "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n" | 2026-12-26T09:48:39.364166+08:00 |
| FLAGS | H | H_FLAGS L40 · 29/1/0/1 · c507a180ec1d | "\t-m64 -mcmodel=large -fPIE \\\n" | 2026-12-26T09:48:39.364166+08:00 |
| PANIC | T | T_PANIC L79 · 32/1/0/1 · fbc05cdd7f27 | "\tthis_cpu = smp_processor_id();\n" | 2026-12-26T09:48:39.374191+08:00 |
| PANIC | M | M_PANIC L79 · 32/1/0/1 · fbc05cdd7f27 | "\tthis_cpu = smp_processor_id();\n" | 2026-12-26T09:48:39.374191+08:00 |
| PANIC | H | H_PANIC L79 · 36/1/0/1 · 274d8814828a | "\tthis_cpu = raw_smp_processor_id();\n" | 2026-12-26T09:48:39.374191+08:00 |

启动时由本人重新打开直接 master 公约与协议 v2 的下列原行，分别留实引物理窗。63 号重试按真实远端是否已写成判断，通常首次加三次、10/20/40 秒，明确 Retry-After 优先。唯一发表人记录 logical_operation、attempt、error_kind、remote_head_before_retry、remote_effect_observed、delay_or_intervening_work、retry_action、final_readback。未知并行修改停在原笔核回。

CONV L6 · 196/1/0/0 · 35a326e1d050 [CONV L6–6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6-L6)

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

PROTO L22 · 61/1/0/0 · face5cd8d85d [PROTO L22–22](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L22)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

RETRY L74 · 289/1/0/0 · 5b7332ae86e9 [RETRY L74–74](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74-L74)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

## 六件、独立验收与接续

232 实派后的唯一新增结果前缀为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/。六件在同一目录，按依赖分时冻结。

| 六件 | 应能由本件直接核回的内容 |
| --- | --- |
| MANIFEST.md | M 最后签，核另五件真实头尾签键、签时、文件 Blob/SHA，各图三样与 D232 三条补正及四数。 |
| kernel-pci-root-ops-routing.md | T 解释从安装、选择到 int 返回的十案、短路及 V04/V08 同值且来源不同，实引已签 A/B/D。 |
| facts-and-boundaries.yaml | A 按语句、按案建图，15 个原边和 150 格。完整可解析的 YAML、原始类型、读写和终点。 |
| kernel-pci-root-ops-routing-paths.dot | B 以独立表选择推导，真实 DOT 箭头及案属性承载 150 格、方向、实参和状态来源。 |
| deferred-findings.yaml | D 保留 205 签词、81 门、58 份首发原件与新增差量。三项历史来源补正和 D00-231 分开待审。 |
| evidence.md | E 承载正式原引与实际物理指纹。重开已签 A/B 的各三样、D 的三条补正，逐件回核。 |

每件均有可解析的 task_id、track_id、followup_id、record_type、evidence_class、status、produced_by、model_per_owner、真实作者/实例与客户端档位、UNATTESTED、date、date_timezone、base_snapshot、inputs_read、open_questions。Markdown 用头块，A/D 用 YAML，B 用可解析注释头及真实箭头。每件的 source_versions、source_ranges 和消费索引只列自己实用者，含公开相对路径、完整 ref/固定版、原文件 Blob/SHA、含尾切片 B/LF/CR/TAB、SHA、支持命题的实际键名、类型及用途。逐一核定义、使用与导航的实际边界。M 最后取五件，自己的最终 Blob 在独立交回及回读登记。

1. X17 同轮原件发表与 lead G04 完成后核 Owner 最新后决、235 停点、当前原笔、在途和锁，再另行实派 232。各席依工作令 §31 独立亲读当时 28 项规范及本人实际材料。先留本人进度，按原生完整返回逐段确认。每次压缩先单独只读恢复该进度、最后完整返回、真正断点及最新后决。实派作者在首次 G00 前另从同一已发表 lead 提交重取本合同、231 裁定含嵌入独审全文及检查点全文，留原生返回位置。

2. G00 由已实派作者本人首次取得，查实四 ref、执行父与完整树、旧非树条目、唯一绑定、停笔、无在途、发表锁空闲、目标目录空；PR16/17 的状态、正文原字节、旧评论四字段，issue 评论、review、inline 分页至空。正式标记每项正一次、负零次。231 既有任务发令和暂停仍是历史正项，232 首次 G00 只能来自本人后续真实操作。

3. G01 从有效固定源取对象、声明、定义、真实条件、调用点和旧实件。G02 依两条独立方法冻结 A/B，分别重开实际图的 150 个坐标与 45 个样本格。实际出现独立缺口时，再按原门条件作当时首笔。之后据实签 D、T、E、M，后签件以真实字节复读自己使用的上游，补正和签名均从最终成品解析。

4. G03 按案、按边、按图独立验收和手算三样，检查 255/256、扩展保留、双槽同表、相同返回值不同来源、读指针与写值。逐件核原窗、真实指针和补正。P1 每件及公开摘要零私径、连续四十位十六进制命中零。P2 对实际 VERIFIED 引文切原窗。P6 逐件并合计 verified_claims、quotes_reconfirmed、downgraded_to_inferred。M 的 self_check 记录合计，startup_selfcheck_quote 与 branch_canary_quotes 按上述原句和真实分支重取，read_channel 依实际固定对象通道登记。P4 明确命中范围与源码配置依据，P11 的旧第一波只作定位，本题依当前固定源码。P5 如实标出外部结论出处，本题的普通值前提单列。P7 缺原证记 open_questions，P8 前件和具名旧签保持冻结。P10 在本合同六件文档范围内无待运行程序。P12 记录实际覆盖和降级。P13 署显示型号，另记 Owner 档位和本席实际累计／缓存／推理、末次用量、单次输入峰值和窗口。P9 第 1–5、7–9、11、13 项对适用文档逐项作静态等价核，外部引用、代码改动与对话降级按实际有无登记。完整本地 P9 单列。

5. 阶段 2 的项目运行与完整本地 P9 均为 NOT_RUN。原工作范围限固定文本、文档原字节及纸面普通值。项目程序和脚本、预处理、编译、链接、Graphviz、VM、实机、真实 I/O、安全测试及密码分析均在本阶段范围外。X17 仅在原两分支与两 PR 按 expected-head、force=false 发表。执行分支只增六件并核旧树，作者发表后本人另次 G04，核固定 Contents、活动 Contents、API Blob、评论及唯一回执，对需要的大件取 raw 实际回读后具名 STOP_WRITING。随后独立实派审阅，逐项给技术裁定、正式文档裁定、具名签词、R231-01 与 D00-231 的独立决定。X17 核回处理本窗后续。

## 本席实读与签署

工作令 L1–610 以及规范 16 项、MA 共用 1.1-r10.359 全文及接收配套、Mne 指定局部，共 28 项、本席 13 段原生完整返回。下表用本席实际确认记录。

| 项 | 来源 | 实际逻辑件 | Blob / SHA | 本席亲读含尾窗 | 本席返回序号 |
| --- | --- | --- | --- | --- | --- |
| 1 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 / 199d80aca4e3 | L1–610 · 90690/610/0/0 · 199d80aca4e3 | 40/45/50 |
| 2 | MyOS2 @ cc53830f3725 | agent-workspace/README.md | 1deef3891013 / 3eacc59b473a | L1–52 · 4893/52/0/0 · 3eacc59b473a | 50/55 |
| 3 | MyOS2 @ cc53830f3725 | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | L1–63 · 6041/63/0/0 · 78cf52c177ed | 55 |
| 4 | MyOS2 @ cc53830f3725 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | L1–117 · 10239/117/0/0 · 3a38f239f4a8 | 55 |
| 5 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e / 87611ad53e68 | L1–108 · 9294/108/0/0 · 87611ad53e68 | 55 |
| 6 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | a0156f00594d / 9fbdaf9a174b | L1–41 · 3542/41/0/0 · 9fbdaf9a174b | 55/60 |
| 7 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 9a8b0d039cef / 3c4665950f27 | L1–45 · 3392/45/0/0 · 3c4665950f27 | 60 |
| 8 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | L1–79 · 6281/79/0/0 · a60f26834a71 | 60 |
| 9 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 3b92828411e5 / 4170527390d2 | L1–68 · 6476/68/0/0 · 4170527390d2 | 60 |
| 10 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | ae8f04daa248 / e2f8e1ad062d | L1–58 · 4821/58/0/0 · e2f8e1ad062d | 60 |
| 11 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | c84b0e04c524 / 256e51a561a5 | L1–65 · 5479/65/0/0 · 256e51a561a5 | 60 |
| 12 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | a66d24912f6f / 94610f2cbccc | L1–68 · 7060/68/0/0 · 94610f2cbccc | 60/65 |
| 13 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 9ad1f8667620 / b48ecd092860 | L1–140 · 15159/140/0/0 · b48ecd092860 | 65 |
| 14 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 / 078c013e797e | L1–59 · 4714/59/0/0 · 078c013e797e | 65 |
| 15 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 56dddd4d796d / 15df133f06ce | L1–67 · 10466/67/0/0 · 15df133f06ce | 65/70 |
| 16 | MyOS2 @ cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 968a986742bb / 5663f6a293fe | L1–122 · 14981/122/0/0 · 5663f6a293fe | 70 |
| 17 | Meta-Agent @ 016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 5118bd5f0696 / 747381e11a89 | L1–17 · 3703/17/0/0 · 747381e11a89 | 70 |
| 18 | Meta-Agent @ 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | adf45318ba17 / d93ef66c34dc | L1–35 · 8179/35/0/0 · d93ef66c34dc | 70/75 |
| 19 | Meta-Agent @ 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | a2ba14792c3d / 2895ff5b585b | L1–33 · 4787/33/0/0 · 2895ff5b585b | 75 |
| 20 | Meta-Agent @ b234c6c91a2e | current/behavior-guidance-entry.md | 881fd8c1076e / b6f90a7ded46 | L1–49 · 5777/49/0/0 · b6f90a7ded46 | 75 |
| 21 | Meta-Agent @ b234c6c91a2e | agent-guidance/model-registry.md | 0924de22a54d / d028276fd654 | L1–94 · 18054/94/0/0 · d028276fd654 | 75/80 |
| 22 | Mnemosyne @ 273f02080353 | README.md | 03e50b9c9723 / 6470d9888f7e | L1–44 · 9030/44/0/0 · 6470d9888f7e | 80 |
| 23 | Mnemosyne @ 273f02080353 | commands/receive-mnemosyne-handoff.md | 4db4a5ceaaff / 27c9c8ae49f3 | L1–86 · 5563/86/0/0 · 27c9c8ae49f3 | 80 |
| 24 | Mnemosyne @ 273f02080353 | current/human-approved-spec.md | 058bdbbe3ccb / 6565dda20b88 | L186–205 · 3366/20/0/0 · 2bdde7d5727a | 80 |
| 25 | Mnemosyne @ 273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | 725d789916fb / 44623fc0b5cd | L445–595 · 14228/151/0/0 · cac638b16b60 | 80/85 |
| 26 | MA 共用审阅包 @ 590e4eb16508 | 07-review-kit.tar.gz!README.md | 674f0eddb672 / 2022395d8ee4 | L1–19 · 2607/19/0/0 · 2022395d8ee4 | 85 |
| 27 | MA 共用审阅包 @ 590e4eb16508 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | bf1aa1bcdd26 / 8a04c2610fe0 | L1–94 · 7073/94/0/0 · 8a04c2610fe0 | 85 |
| 28 | MA 共用审阅包 @ 590e4eb16508 | 07-review-kit.tar.gz!FULL-RULES.md | f418cf329390 / c875594cc212 | L1–572 · 103946/572/0/0 · c875594cc212 | 85/90/95/100 |

| 已完整实读的原件 | 各段物理原行与本席原生返回序号 |
| --- | --- |
| C301 | L1–216（128），L217–405（133） |
| AD230 | L1–280（138），L281–520（143），L521–761（148） |
| K230 | L1–180（153） |
| I231 | L1–201（160），L202–360（181），L361–491（190），L492–633（199），L634–799（208） |

末段原生返回序号 100，本人另次确认，末段落账 2026-12-26T09:36:01+08:00；读账 SHA 103ae3b28733。恢复时在本人原处重新核过最后完整返回、原令及已采纳结论。设计席仅交本合同，采纳及发表留 X17。

本席 P13 取签署前实际 token_count，原生序号 440，UTC 2026-12-26T01:48:10.947Z，事件去尾字节 SHA 17120f27b2e0。累计输入 8479839（含缓存 8050466），输出 41216（含推理 6674），合计 8521055。该次输入/缓存/输出/含推理/总数 228264/212378/720/625/228984。截至该事件单次输入峰值 236348，所报窗口 258400。

合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-232　01a2affc-cfc9-7b80-8748-dd50f1569288　gpt-6.2-astra / max　UNATTESTED　2026-12-26T09:48:44.585058+08:00（上海）。
