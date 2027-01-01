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
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/evidence.md
open_questions:
- R218-01 为 E218 的两批、两席历史渠道指向可重开的原件，并补齐第 216 批前四件的固定依据，或明确具名转引范围。
- R218-02 以原作者本机原生记录补明 M218 的用量样本、落款和完整成品交回时序。
- R218-03 界定 D218 的显式空值索引，并按 A211、B211 分别核回 C01 的四个非 null 空字符串。
- 68 项技术待证仍按各自原门。U218-01 须另授权并取得同一 FAT 调用的可信資料。
followup_id: CORE-KERNEL-FAT-MODE-ATTRS-218
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2912e-1aac-7733-afd1-a1817ec2c166
    canonical: MYOS2-LEAD-002-CODEX-EXEC-78
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a29147-c70d-79c1-b131-26758a83ae33
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-218
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2915a-81aa-7c10-a5fc-e24cb7d30762
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-219
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-78
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-218
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-219
published_by: MYOS2-A-X16
reviewed_exec_short12: de0a3519c60a
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: f5b4c63283e7
designed_contract_sha256_short12: 343118520c2b
D00:
- R218-01
- R218-02
- R218-03
closed_items:
- R217-01
- R217-02
- R217-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第218批独立技术裁定与主线采纳

218 FAT 模式和私有属性的有界源码模型通过。每图 64/32/32/32，样本 24/12/12/12。文档退回。签闭 R217-01、R217-02、R217-03，新开 R218-01、R218-02、R218-03。审后 100 闭、3 开、68 技术待证，共 171 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-78 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7878978491)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-218 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-219 提交[后继合同](../289-kernel-uid-gid-projections-contract.md)。

以下为独审原件，SHA-256 短12 为 `f5b4c63283e7`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-MODE-ATTRS-218
batch: 218
record_type: independent_technical_review
evidence_class: 固定源码、发表原字、原生读取顺序和具名原签的独立复核
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-218
reviewer_task_id: 01a29147-c70d-79c1-b131-26758a83ae33
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
publication_assignment: MYOS2-A-X16
phase: 2
date: '2026-12-20'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-20T10:48:08+08:00'
status: final
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_release_short12: 9f65da6ac127
exec_parent_short12: aac6ed240413
reviewed_exec_short12: de0a3519c60a
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-78
reviewed_author_task_id: 01a2912e-1aac-7733-afd1-a1817ec2c166
design_P6: 0/0/0
author_frozen_P6: 6/6/0
independent_recheck_P6: 6/6/0
actual_author_G04: PASS
actual_author_G04_at: '2026-12-20T10:27:28+08:00'
actual_author_G04_marker: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7878978491
author_stop: true
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R218-01
- R218-02
- R218-03
closed_items:
- R217-01
- R217-02
- R217-03
input_ledger:
- 97
- 3
- 67
- 167
author_frozen_ledger:
- 97
- 3
- 68
- 168
after_review_ledger:
- 100
- 3
- 68
- 171
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-header-fields217-reviewed-fat-mode-attrs218.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/evidence.md
- mykernel/include/linux/fs/fat.h
- mykernel/include/linux/fs/msdos_fs.h
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/include/linux/kernel/stat.h
- mykernel/include/uapi/linux/stat.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/fs/fs.h
- mykernel/fs/fat/inode.c
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/uapi/asm-generic/pci_regs.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md
- snapshots/window-211-215/round-215/reviewer-notes/original.md
- snapshots/window-216-220/round-216/reviewer-notes/original.md
- snapshots/window-216-220/round-217/reviewer-notes/original.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-list-range-dequeue216-reviewed-pci-header-fields217.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md
- snapshots/window-216-220/round-216/comment-lead-17-response.json
- snapshots/window-216-220/round-216/after-lead/verified.json
- snapshots/window-216-220/round-217/comment-lead-17-response.json
- snapshots/window-216-220/round-217/after-lead/verified.json
- snapshots/window-216-220/owner-resume.bound.json
- snapshots/window-216-220/continue-217.json
- snapshots/window-216-220/roles-from-218.md
open_questions:
- R218-01 为 E218 的两批、两席历史渠道指向可重开的原件，并补齐第 216 批前四件的固定依据，或明确具名转引范围。
- R218-02 以原作者本机原生记录补明 M218 的用量样本、落款和完整成品交回时序。
- R218-03 界定 D218 的显式空值索引，并按 A211、B211 分别核回 C01 的四个非 null 空字符串。
- 68 项技术待证仍按各自原门。U218-01 须另授权并取得同一 FAT 调用的可信資料。
---

# 第 218 批 FAT 模式和私有属性独立裁定

八个普通夹具在两图、两个内存字段和三个函数终点全部相符。技术裁定为 PASS_BOUNDED_SOURCE_MODEL。正式裁定为 RETURN_DOCUMENTATION。R217-01、R217-02、R217-03 本次签闭。新开三项分别涉及 E218 的历史回读来源、M218 的签署时序和 D218 的空字符串索引。作者冻结为 97 闭文档、3 开文档、68 技术待证，独审后为 **100 闭文档、3 开文档、68 技术待证，共 171 项**。D00 汇集三个开文档 ID。

## 身份、首次 G00 与实际交付

工作令第 30、31 条和 Owner 在 X16 的原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48 授 216–220。Continue 原生轮 01a2910c-366d-7f42-937a-4dc6a165447b 使 217 原独审续办。沿用 MA 1.1-r10.359。X16 是唯一协调和发表者，gpt-6.3-astra / ultra。218 合同设计者 01a2911c-8217-7c52-9ff3-4d550a4b96cf、作者 01a2912e-1aac-7733-afd1-a1817ec2c166（gpt-6.2-sol / max）与独审 01a29147-c70d-79c1-b131-26758a83ae33（gpt-6.2-astra / max）各有原生身份。本席按本人 28 项、13 段读账实读，末段至第 28 项 L572，末段另次确认，读账短摘要 8150e370d19a。现有订阅，后台认证 UNATTESTED。

实际 lead 9f65da6ac127 的父为 fb4ade2a42e6。217 原签 I217 在 AD217 L92–470 唯一完整嵌入，41584 B、379 LF、e323736c187a，零起字节偏移 4086，行偏移 +91。内签上海 09:40:06，PR17 发令 09:59:44，PR16 导航 09:59:51，三对象回读 09:59:57，完整 lead G04 为 10:00:30。K217 L78 保留发表时的待回读字段。217 收尾时为 2/5、17/20。[同轮发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7878649064)

按作者原生零起序号核实，98 返回末段，103 返回全部 13 段确认。123、128 的有编号输出合起来覆盖 C288 L1–395，128、133 覆盖 AD217 L1–470，138 覆盖 K217 L1–183。逐原行比对，三件缺行数均为零。153 于 10:02:34.245 返回三件固定对象和 I217 比对。159 于 10:02:39.782 首次调用本人 G00，217 于 10:03:26.725 返回。G00 原收据记 10:03:17。218 的两项先读条件成立。217 原门实序以 I217 L98 和 M217 L63 为准。

原 PR16 open、非草稿，PR17 open、草稿。两者 base 元数据为 de3bb1df906a。本人重数作者 G00、X16 G04 和作者 G04 的原分页至末空页。G00 时 PR16 的 issue/inline/reviews 为 55/0/1，PR17 为 437/0/30，正项 612 均在指定原评各一次，负项 1246 均为零。发表后 PR16 保持，PR17 为 438/0/30，两套 G04 都是 613 正、1245 负。PR17 的 issue 页从 100、100、100、100、37、0 到 100、100、100、100、38、0，旧讨论逐笔四字段一致。

执行提交 de0a3519c60a 的唯一父为 aac6ed240413。原 2632 个非树条目的路径、mode、type、对象逐项保全，唯一净增为正式目录六件，现为 2638 项。X16 G04 于 10:26:33，原作者另取 G04 于 10:27:28，证明短摘要 9e51f662a753，作者 10:28:18 签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。主线采纳在该时点为 PENDING。随后绑定本独审。 [实际执行回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7878978491)

本人对上表发令三件和下表执行六件各自重开活动 Contents、固定 Contents、API Blob 和提交字节。执行六件再与作者冻稿和本地发表工作树逐字节核同。执行 D、E 两个通道各实留 raw。文件字节合计 726136。

| 对象 | 文件 | B | Git Blob 短12 | SHA-256 短12 | 来源数/登记窗数 |
| --- | --- | --- | --- | --- | --- |
| C288 | 288-kernel-fat-mode-attrs-contract.md | 47740 | 8c69b05cae85 | b5bd3cffb820 | 同轮发表 |
| AD217 | CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 45670 | 9121304edeb8 | da68b0cb4214 | 同轮发表 |
| K217 | 2026-12-20-pci-header-fields217-reviewed-fat-mode-attrs218.md | 11184 | b3f244d13c9f | c038bc83962d | 同轮发表 |
| M | MANIFEST.md | 31269 | 984112073d3f | 345b5b58743a | 45/61 |
| T | kernel-fat-mode-attrs.md | 53933 | 97770cbddb0a | b685785a7367 | 35/464 |
| A | facts-and-boundaries.yaml | 64425 | cce4a9c17283 | d6ebb4c6dc70 | 10/49 |
| B | kernel-fat-mode-attrs-paths.dot | 80538 | 6b0fb7628554 | f5c3fd2f7c3f | 10/49 |
| D | deferred-findings.yaml | 392099 | 34dcb3a025d1 | 97c844b52a87 | 57/1155 |
| E | evidence.md | 103872 | e6d9ac56f294 | 7d42969fc4ea | 27/297 |

## 固定源码、两张图与八个普通值

计算固定于 time@a039d9803ade。F 为 mykernel/include/linux/fs/fat.h。F L141–144 取超级块私有指针，L174–177 由 vfs_inode 取私有 inode，L125、130 与 FS L549、561、1383 支持字段归属。U L15、UC L21 给出 u8，TY L35 的 umode_t 是 unsigned int。两掩码是 unsigned short，rodir 是单比特。AT L36–44 的四个 ATTR_UNUSED 成分 08、20、04、02 合成 2e。SM L8、11、13、22 限定类型，S L12 结合 SM L28–42 给三组写位 0222。[固定定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L186)

F L206–213 先评 RO，再按实际短路评 DIR、rodir，决定是否清局部 mode 的写位，随后用目录或文件掩码并入类型。C288 L298 把返回的模式恰好一次赋给同一 inode。F L228 嵌套调用一次，L193 早返时 mask 未赋值，其余在 L194/L196 给 mask 补值，L198–200 查询允许写位。hold=1 在 L229 投影 2e，hold=0 在 L231 投影 2f，私有 int 字段初值为 22。ATTR_DIR 进入模式类型，两种私有投影皆去掉该位。F L232 为 void/no_value。CALL L326 的根目录赋值使用 ATTR_DIR、S_IRWXUGO。L333 有提前返回，可达 L343 时才调用保存。CALL L151、167 为活动边界，L153、169–171、187 的相关调用及 F L215–224 为注释。八案的共同串接来自 C288。[288 号题面](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md#L283)

| 案 | 属性/请求 | fmask/dmask/rodir | 夹具写后 i_mode | 实际写位 | 允许写位 | hold int/终点 | i_attrs 后 | 已选边 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| W01 | 0x22/0777 | 0022/0007/0 | 0100755 | 0200 | 0200 | 1/F200 | 0x22 | G1,G5,G6,G8 |
| W02 | 0x23/0777 | 0022/0007/0 | 0100555 | 0000 | 0200 | 1/F200 | 0x22 | G1,G5,G6,G8 |
| W03 | 0x23/0777 | 0222/0007/0 | 0100555 | 0000 | 0000 | 0/F199 | 0x23 | G1,G4,G7,G8 |
| W04 | 0x33/0777 | 0022/0007/0 | 0040770 | 0220 | 未赋值 | 0/F193 | 0x23 | G2,G3,G7,G8 |
| W05 | 0x33/0777 | 0022/0007/1 | 0040550 | 0000 | 0220 | 1/F200 | 0x22 | G2,G5,G6,G8 |
| W06 | 0x33/0777 | 0022/0222/1 | 0040555 | 0000 | 0000 | 0/F199 | 0x23 | G2,G4,G7,G8 |
| W07 | 0x05/0444 | 0000/0007/0 | 0100444 | 0000 | 0222 | 1/F200 | 0x04 | G1,G5,G6,G8 |
| W08 | 0x05/0444 | 0222/0007/0 | 0100444 | 0000 | 0000 | 0/F199 | 0x05 | G1,G4,G7,G8 |

W01→02 加 RO 后清位改值，属性两次均存 22。W02→03 只改文件掩码，同一 0100555、实际写位零，允许位从 0200 到零，私有值由 22 到 23。W04→05 改 rodir，目录早返转掩码赋值，私有值从 23 到 22。W05→06 改目录掩码，结果 0040550 到 0040555，hold 从 1 到 0。W07→08 的 0444 本已无写位，两案都执行清位且局部同值，最终 i_mode 同为 0100444。允许位从 0222 到零，实际私有值 04 到 05。

按 C288 的八行另行正推完整有类型状态，并从实际 B 的八个箭头及其属性重建每格。B 的 72 个用户、组、其他位记录分别对权重、请求位、清位后、掩码及保留位。对两图的各 64 格独立核方向、案址、实现行、次数、理由、源类型和值、仅本边产生的目标状态和值。每案六组状态对照输入、短路、局部模式、夹具前后、hold 分支、save 前后和最终字段。未取目标 null、mask 未赋值、int 零、同值写入和 void 无值各自核回。D218 L455–460 与 E218 L190–195 逐样本各核 48 格，B 的三份样本另指逐位表原行。[图 A](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/facts-and-boundaries.yaml#L64) [图 B](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs-paths.dot#L130)

| 边 | 全组选择案 | 全组格/选/未选/次 | 取样选择案 | 取样格/选/未选/次 |
| --- | --- | --- | --- | --- |
| G1 | W01,W02,W03,W07,W08 | 8/5/3/5 | W02,W08 | 3/2/1/2 |
| G2 | W04,W05,W06 | 8/3/5/3 | W04 | 3/1/2/1 |
| G3 | W04 | 8/1/7/1 | W04 | 3/1/2/1 |
| G4 | W03,W06,W08 | 8/3/5/3 | W08 | 3/1/2/1 |
| G5 | W01,W02,W05,W07 | 8/4/4/4 | W02 | 3/1/2/1 |
| G6 | W01,W02,W05,W07 | 8/4/4/4 | W02 | 3/1/2/1 |
| G7 | W03,W04,W06,W08 | 8/4/4/4 | W04,W08 | 3/2/1/2 |
| G8 | W01,W02,W03,W04,W05,W06,W07,W08 | 8/8/0/8 | W02,W04,W08 | 3/3/0/3 |

每图全组 64/32/32/32，W02、W04、W08 各图 24/12/12/12。全组/样本的 make、hold、save 次数依次为 8/8/8、3/3/3，hold 在 L193/199/200 的终点为 1/3/4、1/1/1，mask 赋值 7、2。局部清位的执行/改/同为 6/4/2、2/1/1，i_mode 写/改/同为 8/8/0、3/3/0，i_attrs 写/改/同为 8/5/3、3/2/1，无值终点为 8、3。A L192–193、B L202–203、M/T/D/E 的 graph_recheck 与三个 Markdown 正文合计均与底格相合。

## 六处正式引文与协议复核

P2 正式断言集中在 E。每处均从固定定义体原字重取，含行尾、缩进及断言范围。六件正式条数 0/0/0/0/0/6，设计 0/0/0，作者 6/6/0，独审 6/6/0。

| 函数 | F 物理行 | B/LF/TAB | SHA-256 短12 | 限定事实 |
| --- | --- | --- | --- | --- |
| fat_make_mode | 206–207 | 92/2/5 | bf46bcf5f176 | 条件成立时清局部三组写位 |
| fat_make_mode | 209–212 | 137/4/10 | e719347f848b | 目录/文件掩码与类型合成返回值 |
| fat_mode_can_hold_ro | 191–194 | 108/4/12 | ad867a40d3ad | 目录 rodir=0 早返，其他目录取补值 |
| fat_mode_can_hold_ro | 195–196 | 43/2/5 | 39e3aa7fcbd3 | 文件分支取文件掩码补值 |
| fat_mode_can_hold_ro | 198–200 | 50/3/7 | f1a883776d84 | 允许写位交集决定 int 0/1 |
| fat_save_attrs | 228–231 | 154/4/10 | 5cfebeb9bc6d | 嵌套返回选择唯一私有字段写入 |

P1 六件和本文按公开短摘要、路径及凭据模式复扫。P3 以完整 ref、提交和树对象核分支。time 和现场 direct master@265f8a5a04cd 的 options_flags.cmake L41、panic.c L79 对应同一对 Blob 6019436417ad、2e9d5b195559。历史 refs/heads/master@e8e60cd19540 的 L40、L79 对应 69f129d529fe、a66882bf491d。P4 的宏与配置结论限所列固定分支。P5、P7 的本件来源及延期见下文。P8 的唯一树差为六件。P9 的引文、坐标、计数、源码文本、启动句和金丝雀可独立重开，完整本地 P9 与项目运行均为 NOT_RUN。P10 交文档，P11 既往题目用于导航，P12 分列静态数值和真实归属，P13 按具名派工与原生样本记。

## 三项旧补正的本次签署

**R217-01 本次签闭。** 从 A217 的 16 个原格、B217 的两个真实箭头和 16 个案属性分别重取。T218 L217–248 的 32 行逐一核过案址、旧 implementation、方向、返回类型和值及 1 次写入。P L189–195 的 239 B、7 LF、6a007a496377 包含六行注释和空行，原图只登记该段的 P196。T218 L211–212 正确区分 P196 的两个活动输出槽，厂商走 P89/R115/H512、寄存器 0x2c，设备走 P90/R116/H513、寄存器 0x2e，H2804–2805 word 宽 2。W05 与 W06 的两个 0x0021 保留两槽。E218 从各图重开样本。[补正逐格表](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/kernel-fat-mode-attrs.md#L205)

**R217-02 本次签闭。** E218 L218、220、223 保留 E217 L332 原声明及其登记缺口。直接对 I216 与 lead@fb4ade2a42e6 的 AD216 整字节，38794 B、385 LF、3a80aea1dbf5 唯一嵌于 AD216 L93–477，字节偏移 4003、行 +92。I216 L219–381 与 AD216 L311–473 的 163 行逐字同序，旧未登记 L311–461 为 15161 B、151 LF、e360a8925f36。216 作者冻结 89/6/66=161，审后 94/3/66=163。R211-02 在 I215 L138、378 本次签闭，I216 L196、361 维持已闭，AD216 L453 为对应外行。E218 直接复开，D217 L32 仅交叉核取数。I216 内签 03:20:23、X16 发令 03:37:50、后续 G04 03:38:34 均按上海时。217 作者仅提三项待审、签闭零项。[原签核对](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/evidence.md#L214)

**R217-03 本次签闭。** D217 L120–125 的两个图各三个样本逐份重开。A 的 S/X 为 L51/52、96/97、141/142，各八格起于 L54、99、144。B 的 S/X 同在 L128、131、134，八个箭头起于 L47，每十行一条，各案属性另取。原见证所显 S 八字段、S/X 返回、X 状态与选支、八格端点/有类型值/次数/理由已核同。D218 L448–453、E218 L230–242 补齐 24 个辅助返回（含六个 void/no_value）、六个 false 以及 48 个 implementation。48 个图携案址均为 C287 L252、255、258，218 新开的原行与旧 D217 的 L277–330 来源登记已分栏。原图的 S.entry、S.return_line、X.entry、X.comparison、X.eq_success 属各案 S/X 原行的上下文。选支行和值可在旧 D 中单独查回。U217-01 技术门按原笔保留。[补正见证](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml#L447)

## 本批文档开放项

**R218-01 本批新增开放文档。** E218 L248、251 报告 216、217 各由原作者和 X16 两套留件回读。L251 是 3422 B、1 LF、225d3f1743a2，列出了 24 个对象/经办组合。E218 L25、27–54、55–82、83–110 仅为 216 的 D/E 登记固定成品。216 的 M/T/A/B 在两套矩阵中占八格，却没有四件的固定路径、Blob、范围和摘要。渠道名加 active-0.json 等叶名也不能在本件内唯一确定两套留件的根；G04216 与 G04217 指向同轮 lead 的回读。此缺口独立于已签闭的 I216 嵌入问题。

本人从各年批的 X16 after-exec/objects 与原作者 author-g04-raw/objects 对了上述 24 格。216 D/E 的活动、固定元数据各为 encoding=none，分 ref 的 raw 与 Blob、提交均一致。D216 为 2152991 B、72272935a77f，E216 为 1404180 B、46f8924dfb15。其余两个批次的常规内容按各自编码解出。216 前四件在 d4b4805b5cd6 的 Blob/SHA-256 短12 依次为 M 407b34fbdaed/8a7977f01cc4、T cf6eb2b4a45e/4901bda5ab2f、A 24deece3c901/6deeb30b5ca9、B 9ac10766d951/b5cca1a6ac82。判闭门为在后件按实际消费补齐可唯一取回的渠道根与物理依据，或明示具名来源及其所证范围，逐格确认 24 项。[原矩阵](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/evidence.md#L248)

**R218-02 本批新增开放文档。** M218 L265 落款上海 10:23:55，原行短摘要 00006d0b5f04。L192 纳入同日 10:23:58.852 的原生用量样本，原行 359b72a17eed。作者原生零起 478 的 token_count 与该样本数值相符。485 于 10:24:15.116 返回六件已生成，501 于 10:24:40.681 返回交回复查通过。作者 G04 已验明这份同一成品。落款时刻早于其中所载的实取样本，不能据该时刻定位完整 M 的最终签署。判闭门为按原生资料分列原落款、用量样本、实际成品生成和具名确认的先后与各自含义，在后件保存更正。[用量](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md#L192) [落款](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md#L265)

**R218-03 本批新增开放文档。** D218 L436 的 U211-01 条目可回开 OD211 L201 /new_technical_gap。该行 27090 B、1 LF、21e8c5561356。原门中 A211、B211 的 C01 分别在 static_witnesses 的索引 6、13。每份 context/source_text 及 modeled_mount/mnt_devname/selected_text 都是实际存在的 str 空串，合计四处。D218 的 explicit_null_boolean_empty 列出了这两份的 copied_octets 空列表及 owned_separately=true，却没有这四个空串，也未说明 empty 所涵盖的类型。原门指针有效，四个值均可取回。判闭门限本条，明确这个摘录的类型范围并给四个空串的原键和值，或将四键列入摘录，再区分 null、空容器、空字符串与缺键。U211-01 技术状态保持。[本批摘录](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml#L436) [原门](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201)

## 技术待证、原签台账及五批停点

I217 L209–375 的 167 个限定 ID 按原序从 AD217 L300–466 和 D218 L208–374 对回。前序 94 项维持已闭及 3 项上次签闭合为 97 已闭，3 项上次新增开放，66 项维持待证加 1 项上次新增技术待证。D218 L376–442 的 67 个技术门按原件和 exact_key 重开，65 份核根字段类型、角色路径、布尔、显式空值和同级见证，两份直接比完整原门。OD174–OD214 共 41 份原件，另取 U215 在 D215 L4917 与 L4919–4930，U216 在 D216 L3735 与 L3737–3764，U217 在 D217 L117 与 L120–125。U214 的 OD214 L3200 与同级 L3202–3213 分取。空字符串摘录的边界见 R218-03。

MyOS2:218:U218-01 由执行作者在 D218 L461 首登，TECHNICAL_DEFERRED / needs_evidence。门内要求 Owner 另授指定 FAT 对象和观察范围，同一构建、配置、翻译单元、实际生效函数或内联调用点、同一超级块/options、inode 与私有对象、输入 attrs/mode、两字段前后值、嵌套次序与所取返回、make 和 save 终点的可信资料。由另一具名实例限有证范围重开。该门阻断实际调用归属，允许有界普通值继续。当前仅作 218 独审。X16 采纳及后继合同另经发表回读后才计本批。220 收尾后停在派发 221 作者之前。

| 批 | 作者冻结 闭/开/技术 | 具名独审后 闭/开/技术 |
| --- | --- | --- |
| 211 | 77/3/61 | 79/4/61 |
| 212 | 79/4/62 | 81/5/62 |
| 213 | 81/5/63 | 84/5/63 |
| 214 | 84/5/64 | 88/3/64 |
| 215 | 88/3/65 | 89/6/65 |
| 216 | 89/6/66 | 94/3/66 |
| 217 | 94/3/67 | 97/3/67 |
| 218 | 97/3/68 | 100/3/68 |

下表按旧签原序保留每个限定 ID 的签署词和物理行，本批首登列在末尾。I217 与 AD217 的固定嵌入另可对内签时间。列 D218 的行均指实际执行提交 de0a3519c60a。

| 限定 ID | 218 具名结论 | 217 原签或本批归属 | I217 / AD217 | D218 或本批出处 | 技术原登 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 209 / 300 | 208 | — |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 210 / 301 | 209 | — |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 211 / 302 | 210 | — |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 212 / 303 | 211 | — |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 213 / 304 | 212 | — |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 214 / 305 | 213 | — |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 215 / 306 | 214 | — |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 216 / 307 | 215 | — |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 217 / 308 | 216 | — |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 218 / 309 | 217 | — |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 219 / 310 | 218 | — |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 220 / 311 | 219 | — |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 221 / 312 | 220 | — |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 222 / 313 | 221 | — |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 223 / 314 | 222 | — |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 224 / 315 | 223 | — |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 225 / 316 | 224 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 226 / 317 | 225 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 227 / 318 | 226 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 228 / 319 | 227 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 229 / 320 | 228 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 230 / 321 | 229 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 231 / 322 | 230 | — |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 232 / 323 | 231 | — |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 233 / 324 | 232 | — |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 234 / 325 | 233 | — |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 235 / 326 | 234 | — |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 236 / 327 | 235 | — |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 237 / 328 | 236 | — |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 238 / 329 | 237 | — |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 239 / 330 | 238 | — |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 240 / 331 | 239 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 241 / 332 | 240 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 242 / 333 | 241 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 243 / 334 | 242 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 244 / 335 | 243 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 245 / 336 | 244 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 246 / 337 | 245 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 247 / 338 | 246 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 248 / 339 | 247 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 249 / 340 | 248 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 250 / 341 | 249 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 251 / 342 | 250 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 252 / 343 | 251 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 253 / 344 | 252 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 254 / 345 | 253 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 255 / 346 | 254 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 256 / 347 | 255 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 257 / 348 | 256 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 258 / 349 | 257 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 259 / 350 | 258 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 260 / 351 | 259 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 261 / 352 | 260 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 262 / 353 | 261 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 263 / 354 | 262 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 264 / 355 | 263 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 265 / 356 | 264 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 266 / 357 | 265 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 267 / 358 | 266 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 268 / 359 | 267 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 269 / 360 | 268 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 270 / 361 | 269 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 271 / 362 | 270 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 272 / 363 | 271 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 273 / 364 | 272 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 274 / 365 | 273 | — |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 275 / 366 | 274 | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 276 / 367 | 275 | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 277 / 368 | 276 | — |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 278 / 369 | 277 | OD174 L51–67 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 279 / 370 | 278 | OD174 L68–82 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 280 / 371 | 279 | OD175 L527–546 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 281 / 372 | 280 | OD175 L547–562 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 282 / 373 | 281 | OD176 L474–493 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 283 / 374 | 282 | OD176 L494–508 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 284 / 375 | 283 | OD177 L841–875 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 285 / 376 | 284 | OD177 L876–898 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 286 / 377 | 285 | OD178 L472–506 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 287 / 378 | 286 | OD178 L507–540 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 288 / 379 | 287 | OD178 L541–569 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 289 / 380 | 288 | OD178 L570–602 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 290 / 381 | 289 | OD179 L733–773 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 291 / 382 | 290 | OD179 L774–814 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 292 / 383 | 291 | OD180 L507–545 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 293 / 384 | 292 | OD180 L546–568 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 294 / 385 | 293 | OD181 L799–853 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 295 / 386 | 294 | OD181 L854–904 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 296 / 387 | 295 | OD182 L777–793 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 297 / 388 | 296 | OD182 L794–809 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 298 / 389 | 297 | OD183 L736–754 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 299 / 390 | 298 | OD183 L755–770 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 300 / 391 | 299 | OD184 L1088–1098 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 301 / 392 | 300 | OD184 L1099–1109 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 302 / 393 | 301 | OD184 L1110–1120 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 303 / 394 | 302 | OD185 L1869–1892 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 304 / 395 | 303 | OD185 L1893–1908 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 305 / 396 | 304 | OD186 L3733–3748 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 306 / 397 | 305 | OD186 L3749–3764 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 307 / 398 | 306 | OD186 L3765–3781 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 308 / 399 | 307 | OD187 L908–923 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 309 / 400 | 308 | OD187 L924–939 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 310 / 401 | 309 | OD188 L930–940 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 311 / 402 | 310 | OD188 L941–951 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 312 / 403 | 311 | OD189 L2126–2160 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 313 / 404 | 312 | OD189 L2161–2189 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 314 / 405 | 313 | OD190 L913–928 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 315 / 406 | 314 | OD190 L929–943 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 316 / 407 | 315 | OD191 L1920–1936 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 317 / 408 | 316 | OD191 L1937–1951 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 318 / 409 | 317 | OD192 L3353–3399 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 319 / 410 | 318 | OD192 L3400–3434 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 320 / 411 | 319 | OD193 L266 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 321 / 412 | 320 | OD194 L315 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 322 / 413 | 321 | OD195 L233 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 323 / 414 | 322 | OD196 L175 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 324 / 415 | 323 | OD197 L252 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 325 / 416 | 324 | OD198 L418 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 326 / 417 | 325 | OD199 L170 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 327 / 418 | 326 | OD200 L166 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 328 / 419 | 327 | OD201 L174 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 329 / 420 | 328 | OD202 L148 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 330 / 421 | 329 | OD203 L152 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 331 / 422 | 330 | OD204 L158 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 332 / 423 | 331 | OD205 L167 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 333 / 424 | 332 | OD206 L683 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 334 / 425 | 333 | OD207 L1209–1328 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 335 / 426 | 334 | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 336 / 427 | 335 | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 337 / 428 | 336 | — |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 338 / 429 | 337 | OD208 L5841 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 339 / 430 | 338 | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 340 / 431 | 339 | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 341 / 432 | 340 | — |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 342 / 433 | 341 | OD209 L1210 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 343 / 434 | 342 | — |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 344 / 435 | 343 | — |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 345 / 436 | 344 | OD210 L187 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 346 / 437 | 345 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 347 / 438 | 346 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 348 / 439 | 347 | — |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 349 / 440 | 348 | OD211 L201 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 350 / 441 | 349 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 351 / 442 | 350 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 352 / 443 | 351 | — |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 353 / 444 | 352 | OD212 L505 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 354 / 445 | 353 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 355 / 446 | 354 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 356 / 447 | 355 | — |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 357 / 448 | 356 | OD213 L1976 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 358 / 449 | 357 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 359 / 450 | 358 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 360 / 451 | 359 | — |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 361 / 452 | 360 | OD214 L3200 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 362 / 453 | 361 | — |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 363 / 454 | 362 | — |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 364 / 455 | 363 | D215 L4917 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 365 / 456 | 364 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 366 / 457 | 365 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 367 / 458 | 366 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 本次签闭 | 368 / 459 | 367 | — |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 369 / 460 | 368 | D216 L3735 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 本次签闭 | 370 / 461 | 369 | — |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 本次签闭 | 371 / 462 | 370 | — |
| MyOS2:217:U217-01 | 维持技术待证 | 本批新增技术待证 | 372 / 463 | 371 | D217 L117 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 本次签闭 | 本批新增开放文档 | 373 / 464 | 372 | — |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 本次签闭 | 本批新增开放文档 | 374 / 465 | 373 | — |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 本次签闭 | 本批新增开放文档 | 375 / 466 | 374 | — |
| MyOS2:218:U218-01 | 本批新增技术待证 | 作者本批首登 | — | 461 | D218 L461 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |

原生用量样本截至 2026-12-20T02:44:59.752Z。本席累计输入 6606955，其中缓存 6251277，输出 35963，总计 6642918 token。可见单次输入最大 236629，记录窗口 258400。账户扣费、父子去重和实际驻留峰值未测。远端写入重试不适用。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-218　01a29147-c70d-79c1-b131-26758a83ae33　gpt-6.2-astra / max　UNATTESTED　2026-12-20T10:48:08+08:00。
