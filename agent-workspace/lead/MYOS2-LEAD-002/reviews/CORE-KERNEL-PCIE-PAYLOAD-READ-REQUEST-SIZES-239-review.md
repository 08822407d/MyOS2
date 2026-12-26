---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X17
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X17（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-26'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/309-kernel-pcie-payload-read-request-sizes-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md
open_questions:
- R239-01 的图头先列编号与 R239-02 的逐槽后签用途定位待独立补判。
- MyOS2:239:U239-01 与既有 88 门按各自原条件待证。实际设备三种尺寸的同次归属须另有授权、原字及直接消费者。
- 完整本地 P9 与项目运行均为 NOT_RUN。
followup_id: CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b2a5-35a5-77d3-b84c-e9d409838023
    canonical: MYOS2-LEAD-002-CODEX-EXEC-99
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b2bf-6693-7d20-8b71-b98ad239c7ac
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-239
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b2d1-4be1-7d71-a3f9-b5c01c787110
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-240
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-99
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-239
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-240
published_by: MYOS2-A-X17
reviewed_exec_short12: 543c9318f48f
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 19/19/0
independent_recheck_P6: 19/19/0
independent_report_sha256_short12: 695621c57499
designed_contract_sha256_short12: 591ff815d05d
D00:
- R239-01
- R239-02
closed_items: []
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第239批独立技术裁定与主线采纳

第 239 批 PCIe 三种尺寸的十二案通过限定源码核算。两图各 144/96/48/96，三案各 36/25/11/25，独审 P6 为 19/19/0。正式裁定 RETURN_DOCUMENTATION。R239-01 为两图早于首签列出新门编号，R239-02 为 19 个引文槽欠后签消费定位。D00-239 开放两项。作者冻结 131/0/89/220，独审后 131/2/89/222。

本席具名独审原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-99 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8095224949)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-239 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-240 提交[后继合同](../310-kernel-pcie-slot-indicators-contract.md)。

以下为独审原件，SHA-256 短12 为 `695621c57499`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239
batch: 239
record_type: independent_review_original
evidence_class: 阶段二固定源码、实发六件、历史原签及发布凭证独立核验
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-239
reviewer_task_id: 01a2b2bf-6693-7d20-8b71-b98ad239c7ac
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T22:44:57.831098+08:00'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec: 543c9318f48f
exec_parent: 4d0667cc35aa
released_lead: cbee12f2797d
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
closed_items: []
D00:
- R239-01
- R239-02
D00_235: EMPTY
D00_236: CLOSED_BY_REVIEW_237
D00_237: CLOSED_BY_REVIEW_238
D00_238: EMPTY
D00_239: OPEN
author_P6: 19/19/0
recheck_P6: 19/19/0
P1: PASS
author_frozen:
- 131
- 0
- 89
- 220
after_review:
- 131
- 2
- 89
- 222
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- R239-01 的图头先列编号与 R239-02 的逐槽后签用途定位待独立补判。
- MyOS2:239:U239-01 与既有 88 门按各自原条件待证。实际设备三种尺寸的同次归属须另有授权、原字及直接消费者。
- 完整本地 P9 与项目运行均为 NOT_RUN。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/309-kernel-pcie-payload-read-request-sizes-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-pme-state-fields238-reviewed-pcie-payload-read-request-sizes239.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md
---

# 第 239 批独立审查原件

第 239 批 PCIe 三种尺寸的十二案通过限定源码核算。两图各 144/96/48/96，三案各 36/25/11/25，独审 P6 为 19/19/0。正式裁定 RETURN_DOCUMENTATION。R239-01 为两图早于首签列出新门编号，R239-02 为 19 个引文槽欠后签消费定位。D00-239 开放两项。作者冻结 131/0/89/220，独审后 131/2/89/222。

技术裁定 PASS_BOUNDED_SOURCE_MODEL。固定源码给出传统 PCIe 能力和控制字段。对合同给定的十二组数可计算三个尺寸及查询结果。本批作者由 X17 另席实派，已发表六件并具名停写；本席只签独审。Owner 在 X17 原处第 4706 条授权本窗 236–240，240 的收尾及交接仍按原令。该轮编号 01a2b1e6-6634-76b0-8e4b-093e7e191f5b，本签前复核原生后决为空。正式采纳和发表归 MYOS2-A-X17。

## 两项独立退回

R239-01 · 原件 2ad44456e4cf。A239.L25、B239.L25 均把限定 ID MyOS2:239:U239-01 直接写为待证。两行含尾 SHA 分别为 de09331fa20d、c5928b196c6e；各自 L83 署时 22:06:00.280840、22:06:00.315382。作者原生 263 同时返回两图，380 返回首笔。FIRST239.L2、L10、L20197–20206 的首次具名登记为 22:13:13.491278，原件 SHA 458ff75dbc2d。C309.L401、403、405、425 先给观察条件，要求先签两图、用 88 门实比，再决定复用原 ID 或新登。两图已将尚待决定的新编号列实。R239-01 本席首签 2026-12-26T22:32:21.950+08:00。

R239-01 补判条件。后继另件分别固定两图原 L25、L83、FIRST239 与 D239 的原序、原时、含尾摘要和责任人，注明这次提前用号。逐原根核对 88 门、299 个比较键，重开作者首笔、两图三案和 C309.L401 的独立观察条件。新题两图初签时仅写当时成立的观察条件，新的编号从真实首笔起用。由后继独审对保留下来的原差异和实补分别签判。

R239-02 · 原件 d1877042545e。C309.L152 要求对每一槽列出后签消费。E239.L94 的 /consumption_index/quotes/Q01 至 Q19 均给出定义、原窗、命题、符号、合同、链接六键。E239.L159–328 的十九个原块可以逐字重取，E239.L105 是三数总计。T239.L52 有十九个实际命题消费，E239 未在各槽列出它们，自己的来源目录也未登记 T239。E239.L93 的图样本定位服务于两图 72 格。独审已从 T 的已签原键逐槽重建对照，保留下表 19 项 VERIFIED。R239-02 本席首签 2026-12-26T22:38:31.780+08:00。

R239-02 补判条件。后继用独立另件逐槽连接原 E 的索引、标签、逐字原窗，T 的 /consumption_index/technical_source_windows/Qxx 及 T239.L58 原签，再列实际使用同一原窗的图、假设或边定义。各项给用途、分支、原型键/物理行、含尾摘要、引文复核裁定；Q19 留在结构声明和三位缓存形状。原有十九个引用均继续成立，由后继独审对关联合同项签判。

两笔独审首退均按原字节保存。首见定位另签校正，第一笔的原生日志物理第 175 行为 ordinal 174，UTC 14:31:20.962，事件 3e94d89a7503，校正件 1e11f1863003。第二笔首退中 107 对应同轮发令预读，当前 E 的具体原证在 201（0eafb094ec04）、236（ab2b84c41dc5），十九槽独立复核在 274（b01a50a44d14），校正件 fba6d5be8cff。两次实际首签时间依上文。

## 固定对象与交付边界

实发执行 543c9318f48f 只有父 4d0667cc35aa，原树 2758 项逐项同 mode/type/对象，新树 2764 项，仅六个常规新增文件，合计 1141183 字节。活动 Contents、固定 Contents、API Blob、作者冻结原字节在 X17 与作者两次取回分别核同。作者 MYOS2-LEAD-002-CODEX-EXEC-99，01a2b2a5-35a5-77d3-b84c-e9d409838023，gpt-6.2-sol / max，UNATTESTED。X17 G04 上海 22:23:56，作者 G04 22:25:47，22:26:28.351950 停笔。[PR17 唯一正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8095224949)

作者本人首次 G00 上海 22:01:36，原生序号 229。核 lead cbee12f2797d、exec 父 4d0667cc35aa、time a039d9803ade、direct master 265f8a5a04cd 与历史 master e8e60cd19540。首次未占写锁，结果目录空。两 PR 的正文、issue 评论四字段、行评与评审均翻到空页。PR16 三类为 76/0/1；PR17 为 479/0/30，发表后 480/0/30，评论页从 100/100/100/100/79/0 到 100/100/100/100/80/0。正负标记从 806/2451 到 807/2450，取回的定评从 217 到 218，旧四字段保持。两份发表回读结论一致。

| 件 | 原名 | Blob · 含尾 SHA | 字节/LF/CR/TAB | 署时（上海） | 本件来源/精确窗/有类型消费 |
| --- | --- | --- | --- | --- | --- |
| A | facts-and-boundaries.yaml | 2e0deb527e86 · 945134c621c6 | 69373/240/0/0 | 22:06:00.280840 | 2/48/0 |
| B | kernel-pcie-payload-read-request-sizes-paths.dot | fa95e1935292 · 8d297dad611a | 95754/270/0/0 | 22:06:00.315382 | 2/48/0 |
| D | deferred-findings.yaml | 89b0ab70df72 · d58db525a9a0 | 700218/901/0/0 | 22:18:24.178728 | 169/4503/2870 |
| T | kernel-pcie-payload-read-request-sizes.md | 7d4f9893a0dd · 5468344e1dc2 | 78938/194/0/0 | 22:18:24.314626 | 9/235/168 |
| E | evidence.md | 9f64ba60c289 · 507ace2629ea | 105687/409/0/40 | 22:18:24.492886 | 31/253/156 |
| M | MANIFEST.md | 160ea92f5665 · b888f2886a6f | 91213/211/0/0 | 22:18:24.671932 | 57/224/169 |

本席从固定 Git 字节或具名原物重开 215 个来源别名。六件与 FIRST239 的来源/行窗均逐一核全件 Blob、字节、LF、CR、TAB、SHA；具名值指针还核原型、按原顺序的值、存在的直书值和实际键所在物理范围。FIRST239 为 71/1693/520；合并同一引用后得 2815 个不同的有类型定位。I238 以 AD238.L85–907 唯一嵌入，零起字节 3780，实体 SHA cbeff1b53562，与 238 独审原件相同。C309、AD238、K238 均用已发表 cbee12f2797d。

## 十二案与独立模型

传统能力 0x10 从题给 0x60 起算。能力 u32 在 0x64，控制 u16 在 0x68，两个存在位各自保存。A 对三字段用 0x7、0xe0、0x7000 掩码及移位；B 用商余和三表独立拆解，支持码用合同表，配置及读请求用各自六个源码常量。保留编码 6、7，未命名不产生字节；零码、false 和 EQ 仍产生一次消费。逐格验了有序候选、生产边/原型、守卫、实际坐标、终点及空因；B 还从结构箭头重开首输入、终点、ordered_nodes 和 case 属性。每个后签原件从自己的样本键重开各 72 格。

| 案 | S / C | q 字节 | 支持/配置/请求码 | 三组字节 | 合规/能装负载/能装请求 | 大小/合规且能装/分类 | 本图四数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 缺 / 缺 | 1 | ∅/∅/∅ | ∅/∅/∅ | ∅/∅/∅ | ∅/∅/∅ | 12/0/12/0 |
| V02 | 0x00000004 / 缺 | 512 | 4/∅/∅ | 2048/∅/∅ | ∅/∅/∅ | ∅/∅/∅ | 12/2/10/2 |
| V03 | 缺 / 0x2000 | 128 | ∅/0/2 | ∅/128/512 | ∅/T/T | LT/∅/BOTH | 12/8/4/8 |
| V04 | 0x00000000 / 0x0000 | 129 | 0/0/0 | 128/128/128 | T/F/F | EQ/F/NEITHER | 12/12/0/12 |
| V05 | 0x00000001 / 0x3020 | 256 | 1/1/3 | 256/256/1024 | T/T/T | LT/T/BOTH | 12/12/0/12 |
| V06 | 0x00000002 / 0x1060 | 257 | 2/3/1 | 512/1024/256 | F/T/F | GT/F/P_ONLY | 12/12/0/12 |
| V07 | 0x00000003 / 0x5040 | 513 | 3/2/5 | 1024/512/4096 | T/F/T | LT/F/R_ONLY | 12/12/0/12 |
| V08 | 0x800000fc / 0xcd9f | 2048 | 4/4/4 | 2048/2048/2048 | T/T/T | EQ/T/BOTH | 12/12/0/12 |
| V09 | 0x00000005 / 0x00a0 | 4096 | 5/5/0 | 4096/4096/128 | T/T/F | GT/T/P_ONLY | 12/12/0/12 |
| V10 | 0x00000006 / 0x6040 | 512 | 6/2/6 | ∅/512/∅ | ∅/T/∅ | ∅/∅/∅ | 12/5/7/5 |
| V11 | 0x00000007 / 0x30c0 | 1025 | 7/6/3 | ∅/∅/1024 | ∅/∅/F | ∅/∅/∅ | 12/5/7/5 |
| V12 | 0x00000001 / 0x70e0 | 256 | 1/7/7 | 256/∅/∅ | ∅/∅/∅ | ∅/∅/∅ | 12/4/8/4 |

| 边 | A 输入 → 终点 | B 输入 → 终点 | 全量四数 | 三案四数 |
| --- | --- | --- | --- | --- |
| E01 | sraw → s | cap32 → supported_code | 12/10/2/10 | 3/2/1/2 |
| E02 | s → sb | supported_code → supported_bytes | 12/8/4/8 | 3/1/2/1 |
| E03 | craw → p | control16 → payload_code | 12/10/2/10 | 3/3/0/3 |
| E04 | p → pb | payload_code → payload_bytes | 12/8/4/8 | 3/2/1/2 |
| E05 | craw → r | control16 → request_code | 12/10/2/10 | 3/3/0/3 |
| E06 | r → rb | request_code → request_bytes | 12/8/4/8 | 3/3/0/3 |
| E07 | sb, pb → ok | supported_bytes, payload_bytes → setting_supported | 12/6/6/6 | 3/1/2/1 |
| E08 | q, pb → fp | query_bytes, payload_bytes → fits_payload | 12/8/4/8 | 3/2/1/2 |
| E09 | q, rb → fr | query_bytes, request_bytes → fits_request | 12/8/4/8 | 3/3/0/3 |
| E10 | pb, rb → rel | payload_bytes, request_bytes → size_order | 12/7/5/7 | 3/2/1/2 |
| E11 | ok, fp → usable | setting_supported, fits_payload → supported_fit | 12/6/6/6 | 3/1/2/1 |
| E12 | fp, fr → cls | fits_payload, fits_request → fit_pair | 12/7/5/7 | 3/2/1/2 |

每图 144/96/48/96，V03、V06、V11 为 36/25/11/25。V06 的配置负载 1024 大于支持 512；查询 257 落在配置限内且超过请求限 256。V11 的配置码 6 无字节，读请求 1024 仍可判定查询 1025 超界。A239.L69、B239.L69 两图摘要经逐格求和与 D/T/E/M 成品相同。T239.L115–186 与 E239.L334–405 的全部取样展示列亦逐格相符。

下表保留两图指定样本的实际消费坐标、终点、原格与原结构行。A 以 /cells/{案}/{边} 为键，B 使用 {边}/case_{案}。每项含尾行与解码后值分别核对。

| 图/案/边 | 有序候选 | 实消费 | 终点/型/值 | 空因 | 次数 | 原格 · 定义或箭头 | 有类型 SHA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A/V03/E01 | sraw=∅ | ∅ | V03/s / u3 / ∅ | MISSING_DEVCAP | 0 | A239.L112 · A239.L41 | 26fe420cb6b2 |
| A/V03/E02 | s=∅ | ∅ | V03/sb / uint / ∅ | MISSING_DEVCAP | 0 | A239.L113 · A239.L42 | b6b27b5320a3 |
| A/V03/E03 | craw=8192 | V03/craw | V03/p / u3 / 0 | — | 1 | A239.L114 · A239.L43 | c92414b83288 |
| A/V03/E04 | p=0 | V03/p | V03/pb / uint / 128 | — | 1 | A239.L115 · A239.L44 | b783da75f45c |
| A/V03/E05 | craw=8192 | V03/craw | V03/r / u3 / 2 | — | 1 | A239.L116 · A239.L45 | 2278ece7d22f |
| A/V03/E06 | r=2 | V03/r | V03/rb / uint / 512 | — | 1 | A239.L117 · A239.L46 | 75f84fc1a2cc |
| A/V03/E07 | sb=∅, pb=128 | ∅ | V03/ok / bool / ∅ | MISSING_DEVCAP | 0 | A239.L118 · A239.L47 | 7465c76d23db |
| A/V03/E08 | q=128, pb=128 | V03/q, V03/pb | V03/fp / bool / T | — | 1 | A239.L119 · A239.L48 | e66fae546915 |
| A/V03/E09 | q=128, rb=512 | V03/q, V03/rb | V03/fr / bool / T | — | 1 | A239.L120 · A239.L49 | 00b1227c2cac |
| A/V03/E10 | pb=128, rb=512 | V03/pb, V03/rb | V03/rel / enum / LT | — | 1 | A239.L121 · A239.L50 | 4a59a421ca19 |
| A/V03/E11 | ok=∅, fp=T | ∅ | V03/usable / bool / ∅ | MISSING_DEVCAP | 0 | A239.L122 · A239.L51 | ab1cc72a57cb |
| A/V03/E12 | fp=T, fr=T | V03/fp, V03/fr | V03/cls / enum / BOTH | — | 1 | A239.L123 · A239.L52 | 5a7834db2b46 |
| A/V06/E01 | sraw=2 | V06/sraw | V06/s / u3 / 2 | — | 1 | A239.L151 · A239.L41 | adea8cb71e78 |
| A/V06/E02 | s=2 | V06/s | V06/sb / uint / 512 | — | 1 | A239.L152 · A239.L42 | 08fe9fd7ea54 |
| A/V06/E03 | craw=4192 | V06/craw | V06/p / u3 / 3 | — | 1 | A239.L153 · A239.L43 | a1a0a7357e3d |
| A/V06/E04 | p=3 | V06/p | V06/pb / uint / 1024 | — | 1 | A239.L154 · A239.L44 | 7d9f47672326 |
| A/V06/E05 | craw=4192 | V06/craw | V06/r / u3 / 1 | — | 1 | A239.L155 · A239.L45 | c09036317e3f |
| A/V06/E06 | r=1 | V06/r | V06/rb / uint / 256 | — | 1 | A239.L156 · A239.L46 | 2bd41e7b5ce8 |
| A/V06/E07 | sb=512, pb=1024 | V06/sb, V06/pb | V06/ok / bool / F | — | 1 | A239.L157 · A239.L47 | ac50a528259a |
| A/V06/E08 | q=257, pb=1024 | V06/q, V06/pb | V06/fp / bool / T | — | 1 | A239.L158 · A239.L48 | dbc11734e816 |
| A/V06/E09 | q=257, rb=256 | V06/q, V06/rb | V06/fr / bool / F | — | 1 | A239.L159 · A239.L49 | 0887306d70cf |
| A/V06/E10 | pb=1024, rb=256 | V06/pb, V06/rb | V06/rel / enum / GT | — | 1 | A239.L160 · A239.L50 | 11a3f75a4295 |
| A/V06/E11 | ok=F, fp=T | V06/ok, V06/fp | V06/usable / bool / F | — | 1 | A239.L161 · A239.L51 | dc9610f73300 |
| A/V06/E12 | fp=T, fr=F | V06/fp, V06/fr | V06/cls / enum / P_ONLY | — | 1 | A239.L162 · A239.L52 | e0cabb454c76 |
| A/V11/E01 | sraw=7 | V11/sraw | V11/s / u3 / 7 | — | 1 | A239.L216 · A239.L41 | cf2bc8ff3010 |
| A/V11/E02 | s=7 | ∅ | V11/sb / uint / ∅ | UNNAMED_SUPPORTED_CODE | 0 | A239.L217 · A239.L42 | d9d19f452899 |
| A/V11/E03 | craw=12480 | V11/craw | V11/p / u3 / 6 | — | 1 | A239.L218 · A239.L43 | c6bc45d2c446 |
| A/V11/E04 | p=6 | ∅ | V11/pb / uint / ∅ | UNNAMED_PAYLOAD_CODE | 0 | A239.L219 · A239.L44 | a56080381f20 |
| A/V11/E05 | craw=12480 | V11/craw | V11/r / u3 / 3 | — | 1 | A239.L220 · A239.L45 | c4407de729df |
| A/V11/E06 | r=3 | V11/r | V11/rb / uint / 1024 | — | 1 | A239.L221 · A239.L46 | 7b504026d491 |
| A/V11/E07 | sb=∅, pb=∅ | ∅ | V11/ok / bool / ∅ | UNNAMED_SUPPORTED_CODE, UNNAMED_PAYLOAD_CODE | 0 | A239.L222 · A239.L47 | 1b36376efc0f |
| A/V11/E08 | q=1025, pb=∅ | ∅ | V11/fp / bool / ∅ | UNNAMED_PAYLOAD_CODE | 0 | A239.L223 · A239.L48 | 4b1a9043572b |
| A/V11/E09 | q=1025, rb=1024 | V11/q, V11/rb | V11/fr / bool / F | — | 1 | A239.L224 · A239.L49 | 03e564da3774 |
| A/V11/E10 | pb=∅, rb=1024 | ∅ | V11/rel / enum / ∅ | UNNAMED_PAYLOAD_CODE | 0 | A239.L225 · A239.L50 | d98036124c71 |
| A/V11/E11 | ok=∅, fp=∅ | ∅ | V11/usable / bool / ∅ | UNNAMED_SUPPORTED_CODE, UNNAMED_PAYLOAD_CODE | 0 | A239.L226 · A239.L51 | 721c662edcf1 |
| A/V11/E12 | fp=∅, fr=F | ∅ | V11/cls / enum / ∅ | UNNAMED_PAYLOAD_CODE | 0 | A239.L227 · A239.L52 | 95aae2abb627 |
| B/V03/E01 | cap32=∅ | ∅ | V03/supported_code / u3 / ∅ | MISSING_DEVCAP | 0 | B239.L105 · B239.L102 | b405ee7f6679 |
| B/V03/E02 | supported_code=∅ | ∅ | V03/supported_bytes / uint / ∅ | MISSING_DEVCAP | 0 | B239.L119 · B239.L116 | 67797fafa718 |
| B/V03/E03 | control16=8192 | V03/control16 | V03/payload_code / u3 / 0 | — | 1 | B239.L133 · B239.L130 | 321990f39ba7 |
| B/V03/E04 | payload_code=0 | V03/payload_code | V03/payload_bytes / uint / 128 | — | 1 | B239.L147 · B239.L144 | 6e661a633185 |
| B/V03/E05 | control16=8192 | V03/control16 | V03/request_code / u3 / 2 | — | 1 | B239.L161 · B239.L158 | 3f9b22f13d48 |
| B/V03/E06 | request_code=2 | V03/request_code | V03/request_bytes / uint / 512 | — | 1 | B239.L175 · B239.L172 | 2ff78a02e837 |
| B/V03/E07 | supported_bytes=∅, payload_bytes=128 | ∅ | V03/setting_supported / bool / ∅ | MISSING_DEVCAP | 0 | B239.L189 · B239.L186 | 6b99f281ab45 |
| B/V03/E08 | query_bytes=128, payload_bytes=128 | V03/query_bytes, V03/payload_bytes | V03/fits_payload / bool / T | — | 1 | B239.L203 · B239.L200 | 5217db2feddd |
| B/V03/E09 | query_bytes=128, request_bytes=512 | V03/query_bytes, V03/request_bytes | V03/fits_request / bool / T | — | 1 | B239.L217 · B239.L214 | 1fc4ea995ab6 |
| B/V03/E10 | payload_bytes=128, request_bytes=512 | V03/payload_bytes, V03/request_bytes | V03/size_order / enum / LT | — | 1 | B239.L231 · B239.L228 | 9fc0b51d7f0e |
| B/V03/E11 | setting_supported=∅, fits_payload=T | ∅ | V03/supported_fit / bool / ∅ | MISSING_DEVCAP | 0 | B239.L245 · B239.L242 | 0db0cce7f123 |
| B/V03/E12 | fits_payload=T, fits_request=T | V03/fits_payload, V03/fits_request | V03/fit_pair / enum / BOTH | — | 1 | B239.L259 · B239.L256 | e6bcbdf84544 |
| B/V06/E01 | cap32=2 | V06/cap32 | V06/supported_code / u3 / 2 | — | 1 | B239.L108 · B239.L102 | 065697e6c507 |
| B/V06/E02 | supported_code=2 | V06/supported_code | V06/supported_bytes / uint / 512 | — | 1 | B239.L122 · B239.L116 | 912b2d15636e |
| B/V06/E03 | control16=4192 | V06/control16 | V06/payload_code / u3 / 3 | — | 1 | B239.L136 · B239.L130 | 2b3508a2a6ab |
| B/V06/E04 | payload_code=3 | V06/payload_code | V06/payload_bytes / uint / 1024 | — | 1 | B239.L150 · B239.L144 | 6c0e0556f7b4 |
| B/V06/E05 | control16=4192 | V06/control16 | V06/request_code / u3 / 1 | — | 1 | B239.L164 · B239.L158 | 87393b7bf43a |
| B/V06/E06 | request_code=1 | V06/request_code | V06/request_bytes / uint / 256 | — | 1 | B239.L178 · B239.L172 | d2828ddf2425 |
| B/V06/E07 | supported_bytes=512, payload_bytes=1024 | V06/supported_bytes, V06/payload_bytes | V06/setting_supported / bool / F | — | 1 | B239.L192 · B239.L186 | ef95da9da871 |
| B/V06/E08 | query_bytes=257, payload_bytes=1024 | V06/query_bytes, V06/payload_bytes | V06/fits_payload / bool / T | — | 1 | B239.L206 · B239.L200 | 59f807d4447d |
| B/V06/E09 | query_bytes=257, request_bytes=256 | V06/query_bytes, V06/request_bytes | V06/fits_request / bool / F | — | 1 | B239.L220 · B239.L214 | a4124a27d872 |
| B/V06/E10 | payload_bytes=1024, request_bytes=256 | V06/payload_bytes, V06/request_bytes | V06/size_order / enum / GT | — | 1 | B239.L234 · B239.L228 | fc483c816be5 |
| B/V06/E11 | setting_supported=F, fits_payload=T | V06/setting_supported, V06/fits_payload | V06/supported_fit / bool / F | — | 1 | B239.L248 · B239.L242 | 957f342eded5 |
| B/V06/E12 | fits_payload=T, fits_request=F | V06/fits_payload, V06/fits_request | V06/fit_pair / enum / P_ONLY | — | 1 | B239.L262 · B239.L256 | 5a924c312b37 |
| B/V11/E01 | cap32=7 | V11/cap32 | V11/supported_code / u3 / 7 | — | 1 | B239.L113 · B239.L102 | 40a5f6c63603 |
| B/V11/E02 | supported_code=7 | ∅ | V11/supported_bytes / uint / ∅ | UNNAMED_SUPPORTED_CODE | 0 | B239.L127 · B239.L116 | b2f5803ab50c |
| B/V11/E03 | control16=12480 | V11/control16 | V11/payload_code / u3 / 6 | — | 1 | B239.L141 · B239.L130 | 0fcac486d474 |
| B/V11/E04 | payload_code=6 | ∅ | V11/payload_bytes / uint / ∅ | UNNAMED_PAYLOAD_CODE | 0 | B239.L155 · B239.L144 | 93c33b0fff9d |
| B/V11/E05 | control16=12480 | V11/control16 | V11/request_code / u3 / 3 | — | 1 | B239.L169 · B239.L158 | 2e347bc6c084 |
| B/V11/E06 | request_code=3 | V11/request_code | V11/request_bytes / uint / 1024 | — | 1 | B239.L183 · B239.L172 | 94539d577c1a |
| B/V11/E07 | supported_bytes=∅, payload_bytes=∅ | ∅ | V11/setting_supported / bool / ∅ | UNNAMED_SUPPORTED_CODE, UNNAMED_PAYLOAD_CODE | 0 | B239.L197 · B239.L186 | 15294e68aed7 |
| B/V11/E08 | query_bytes=1025, payload_bytes=∅ | ∅ | V11/fits_payload / bool / ∅ | UNNAMED_PAYLOAD_CODE | 0 | B239.L211 · B239.L200 | 4fd92c583003 |
| B/V11/E09 | query_bytes=1025, request_bytes=1024 | V11/query_bytes, V11/request_bytes | V11/fits_request / bool / F | — | 1 | B239.L225 · B239.L214 | fd4c319ed8f5 |
| B/V11/E10 | payload_bytes=∅, request_bytes=1024 | ∅ | V11/size_order / enum / ∅ | UNNAMED_PAYLOAD_CODE | 0 | B239.L239 · B239.L228 | 15cbf43f69e1 |
| B/V11/E11 | setting_supported=∅, fits_payload=∅ | ∅ | V11/supported_fit / bool / ∅ | UNNAMED_SUPPORTED_CODE, UNNAMED_PAYLOAD_CODE | 0 | B239.L253 · B239.L242 | 4ec28bf34f7c |
| B/V11/E12 | fits_payload=∅, fits_request=F | ∅ | V11/fit_pair / enum / ∅ | UNNAMED_PAYLOAD_CODE | 0 | B239.L267 · B239.L256 | 2c426f862065 |

## 引文与分支复核

Q01–Q18 是 REG 宏定义，Q19 的 DEV.L529 在 DEV.L500–709 的 pci_dev 定义内。五件零条、E 十九条，作者和本席 P6 各为 19/19/0。表中 T 的 T239.L52 均打开 /consumption_index/technical_source_windows 下对应 Q 键，E 的 E239.L94 均打开 /consumption_index/quotes 下对应 Q 键。图原键列出实际使用这些行的边定义或共同假设，表中登记的后签连接是本席核出的补证。

| 槽 · 定义 | 固定原窗/定义 | 含尾 SHA | E 标签/逐字块 | 两图原键行及具名后签 | 逐槽结论 |
| --- | --- | --- | --- | --- | --- |
| Q01 · PCI_CAP_ID_EXP | REG.L225 | 95506c036354 | E239.L163 / L165 | A239.L34，B239.L34，T239.L52 / Q01 | VERIFIED |
| Q02 · PCI_EXP_DEVCAP | REG.L487 | 70886ad0fea8 | E239.L172 / L174 | A239.L34，B239.L34，T239.L52 / Q02 | VERIFIED |
| Q03 · PCI_EXP_DEVCAP_PAYLOAD | REG.L488 | fa7c333e08fc | E239.L181 / L183 | A239.L41，B239.L41，T239.L52 / Q03 | VERIFIED |
| Q04 · PCI_EXP_DEVCTL | REG.L500 | 2557c863e66f | E239.L190 / L192 | A239.L34，B239.L34，T239.L52 / Q04 | VERIFIED |
| Q05 · PCI_EXP_DEVCTL_PAYLOAD | REG.L506 | debcb79dfa2a | E239.L199 / L201 | A239.L43，B239.L43，T239.L52 / Q05 | VERIFIED |
| Q06 · PCI_EXP_DEVCTL_PAYLOAD_128B | REG.L507 | 6f2869ed766e | E239.L208 / L210 | A239.L44，B239.L44，T239.L52 / Q06 | VERIFIED |
| Q07 · PCI_EXP_DEVCTL_PAYLOAD_256B | REG.L508 | 14529c473e9c | E239.L217 / L219 | A239.L44，B239.L44，T239.L52 / Q07 | VERIFIED |
| Q08 · PCI_EXP_DEVCTL_PAYLOAD_512B | REG.L509 | b4f00b6197cf | E239.L226 / L228 | A239.L44，B239.L44，T239.L52 / Q08 | VERIFIED |
| Q09 · PCI_EXP_DEVCTL_PAYLOAD_1024B | REG.L510 | 4f3aba1bbc26 | E239.L235 / L237 | A239.L44，B239.L44，T239.L52 / Q09 | VERIFIED |
| Q10 · PCI_EXP_DEVCTL_PAYLOAD_2048B | REG.L511 | dd4b86a3591f | E239.L244 / L246 | A239.L44，B239.L44，T239.L52 / Q10 | VERIFIED |
| Q11 · PCI_EXP_DEVCTL_PAYLOAD_4096B | REG.L512 | 1ba30de38d2a | E239.L253 / L255 | A239.L44，B239.L44，T239.L52 / Q11 | VERIFIED |
| Q12 · PCI_EXP_DEVCTL_READRQ | REG.L517 | 8e60aabdc57a | E239.L262 / L264 | A239.L45，B239.L45，T239.L52 / Q12 | VERIFIED |
| Q13 · PCI_EXP_DEVCTL_READRQ_128B | REG.L518 | 36e8fbf700ee | E239.L271 / L273 | A239.L46，B239.L46，T239.L52 / Q13 | VERIFIED |
| Q14 · PCI_EXP_DEVCTL_READRQ_256B | REG.L519 | f60ef3058fa6 | E239.L280 / L282 | A239.L46，B239.L46，T239.L52 / Q14 | VERIFIED |
| Q15 · PCI_EXP_DEVCTL_READRQ_512B | REG.L520 | a312a40cc374 | E239.L289 / L291 | A239.L46，B239.L46，T239.L52 / Q15 | VERIFIED |
| Q16 · PCI_EXP_DEVCTL_READRQ_1024B | REG.L521 | 57860a6f51b1 | E239.L298 / L300 | A239.L46，B239.L46，T239.L52 / Q16 | VERIFIED |
| Q17 · PCI_EXP_DEVCTL_READRQ_2048B | REG.L522 | 48333a29cb0e | E239.L307 / L309 | A239.L46，B239.L46，T239.L52 / Q17 | VERIFIED |
| Q18 · PCI_EXP_DEVCTL_READRQ_4096B | REG.L523 | 993a7d777d08 | E239.L316 / L318 | A239.L46，B239.L46，T239.L52 / Q18 | VERIFIED |
| Q19 · pci_dev | DEV.L529 / DEV.L500-709 | 6289f84c54b5 | E239.L325 / L327 | T239.L52 / Q19 | VERIFIED |

固定 REG 三版同 Blob c94ea649681d、SHA 2b63a298f700，DEV 同 Blob ea7f708f9879、SHA 775cc51862f7。八个词各版逐字独搜，每词每版一行，三版共 24。四行接口拼写带原注释符，pcie_mpss 是软件缓存位域。对先前主线 954 件和执行目录 1588 件另作八词与六个文字标签检索，两组均零命中。

| 完整词 | time 窗 | direct master 窗 | 历史 master 窗 | 用途 · 三版原行 SHA |
| --- | --- | --- | --- | --- |
| pcie_mpss | DEV.L529 | DEV_direct_master.L529 | DEV_historical_master.L529 | 设备结构体位域 · 6289f84c54b5 |
| pcie_get_readrq | DEV.L1482 | DEV_direct_master.L1482 | DEV_historical_master.L1482 | 原行注释接口 · 88dba59deac2 |
| pcie_set_readrq | DEV.L1483 | DEV_direct_master.L1483 | DEV_historical_master.L1483 | 原行注释接口 · 4e2c8127bfde |
| pcie_get_mps | DEV.L1484 | DEV_direct_master.L1484 | DEV_historical_master.L1484 | 原行注释接口 · 54b0f648a4c4 |
| pcie_set_mps | DEV.L1485 | DEV_direct_master.L1485 | DEV_historical_master.L1485 | 原行注释接口 · dfab836a46a1 |
| PCI_EXP_DEVCAP_PAYLOAD | REG.L488 | REG_direct_master.L488 | REG_historical_master.L488 | 支持域命名掩码定义 · fa7c333e08fc |
| PCI_EXP_DEVCTL_PAYLOAD | REG.L506 | REG_direct_master.L506 | REG_historical_master.L506 | 配置域命名掩码定义 · debcb79dfa2a |
| PCI_EXP_DEVCTL_READRQ | REG.L517 | REG_direct_master.L517 | REG_historical_master.L517 | 读请求域命名掩码定义 · 8e60aabdc57a |

| P3 金丝雀 | 现行/历史原窗 | 现行/历史行 SHA | 四数 |
| --- | --- | --- | --- |
| FLAGS | FLAGS.L41 / FLAGS_historical_master.L40 | cbbe2a0a6613 / c507a180ec1d | 1/1/0/0 |
| FLAGS_direct_master | FLAGS_direct_master.L41 / FLAGS_historical_master.L40 | cbbe2a0a6613 / c507a180ec1d | 1/1/0/0 |
| PANIC | PANIC.L79 / PANIC_historical_master.L79 | fbc05cdd7f27 / 274d8814828a | 1/1/0/0 |
| PANIC_direct_master | PANIC_direct_master.L79 / PANIC_historical_master.L79 | fbc05cdd7f27 / 274d8814828a | 1/1/0/0 |

P4 的证据范围为固定三版源码及 FLAGS.L1–85；全件 2658/84/0/87 · 67d64e8ae02f，实际选项在 L57–70，赋值起行 L58。启动三句逐字回取 CONV.L6、PROTO.L22、RETRY.L74，含尾摘要 35a326e1d050、face5cd8d85d、5b7332ae86e9。P1 六件、六件发表原笔与本独审公开原件均核。P5 外部技术断言 0，P9 的 6/10/12 分别为外部断言 0、源码差分 0、常规新增 6；选核 1/2/3/4/5/7/8/9/11/13。P7 保全每门授权和重开条件，P8 保全既有树、既有字节与原签。完整本地 P9 与运行 NOT_RUN；阶段二仅固定文本和普通整数。

## 65 件初发文件及 88 门比较

以 C309.L204–268 的固定初发件逐一查对象、签字段和文件归属。最早 55 件 448 个历史签字段，另有 D229 的两项；D229–238 另有 100 个明确头字段、73 个尾签字段。不同代的原签形状分别保留。

| 初发 | 初发提交 · Blob · SHA | 历史/头/尾签字段 | 原尾签窗 |
| --- | --- | --- | --- |
| OD174 | b1399c949365 · c81b9a45724b · 398b6196d06c | 5/0/0 | 历史原字段 |
| OD175 | 3221fd6694e9 · a66a6c581707 · 5ecce74e398f | 6/0/0 | 历史原字段 |
| OD176 | bebc77514916 · 77c1375c5c4a · 28dcd06f772c | 6/0/0 | 历史原字段 |
| OD177 | b96fa017a84c · 49c4f06742a6 · f79eb0bea32a | 6/0/0 | 历史原字段 |
| OD178 | 44222d7c168a · c55110b0bba0 · e3422e41eb11 | 6/0/0 | 历史原字段 |
| OD179 | 6ffe327fdab7 · 0366cee79d7c · 1aa7483a310e | 9/0/0 | 历史原字段 |
| OD180 | 341c0ed276d6 · 441fb44a45b7 · f493b3e6e9e5 | 9/0/0 | 历史原字段 |
| OD181 | f604678d9ef1 · 3dc3a8a1770b · aa103613d1de | 9/0/0 | 历史原字段 |
| OD182 | 792c5000c8c5 · e4507e5d6c53 · cc9d65f15dd7 | 9/0/0 | 历史原字段 |
| OD183 | e6afac9fce0a · e9a32ec83af6 · f90cf6343285 | 9/0/0 | 历史原字段 |
| OD184 | 2c5f2b3a0c4c · 54639bb4ce70 · ecb6348da76a | 9/0/0 | 历史原字段 |
| OD185 | 3e453ef865ee · b0868cf01fcd · ac18921c7d91 | 9/0/0 | 历史原字段 |
| OD186 | a920ec4d1014 · 56094b21993c · f10fc78cfaee | 9/0/0 | 历史原字段 |
| OD187 | c7ec472fb901 · 9e1ff679245e · ccc0bdf06a36 | 9/0/0 | 历史原字段 |
| OD188 | 40460128d004 · a7234c53395b · 40c213b784e2 | 9/0/0 | 历史原字段 |
| OD189 | e8a607809191 · cbf9e9cb4833 · 9a332a0f31e3 | 9/0/0 | 历史原字段 |
| OD190 | 06c13a4e7176 · d96df92b3c61 · 4c0e6b702b99 | 9/0/0 | 历史原字段 |
| OD191 | bca848e9ff22 · d4d815625f1d · e15fc8599a69 | 9/0/0 | 历史原字段 |
| OD192 | 5d728b2a17cd · 58841c9fb573 · b01ced01cebc | 9/0/0 | 历史原字段 |
| OD193 | 6d5a42f56122 · f88a0a4333ba · 63c4238d7a8d | 9/0/0 | 历史原字段 |
| OD194 | 1c334a46913b · f7244bcd63b3 · e1bf4828b866 | 9/0/0 | 历史原字段 |
| OD195 | 5609a30d6b6b · cf9118a9a75f · 920039973601 | 9/0/0 | 历史原字段 |
| OD196 | c1f4a50dcee0 · 6a73a3eb70f8 · b2bebf2b1a83 | 9/0/0 | 历史原字段 |
| OD197 | cc6afad68774 · 76c29ce79ada · 0a54c8e9ff91 | 9/0/0 | 历史原字段 |
| OD198 | b726e21576be · 2e987252e037 · fea5f53d413e | 9/0/0 | 历史原字段 |
| OD199 | e0e958f2f59d · 7ec8b1f35322 · 638b82133d74 | 9/0/0 | 历史原字段 |
| OD200 | 1e3cea1b4afd · beebd5fe6c80 · 6668aecdfb02 | 9/0/0 | 历史原字段 |
| OD201 | 98129d5da5ed · 3275c3664b30 · 54578677248f | 9/0/0 | 历史原字段 |
| OD202 | 477102a8ac40 · 92c677039d6b · 2c80d3477f0d | 9/0/0 | 历史原字段 |
| OD203 | a057d8d960e4 · c5be26050255 · 24636fd04f4a | 9/0/0 | 历史原字段 |
| OD204 | 37f4f7283f87 · 0c80e8b70623 · 0ac02c128bf1 | 9/0/0 | 历史原字段 |
| OD205 | 8a36a195b4bd · 5c86e7df9055 · 617f39ab4f3c | 9/0/0 | 历史原字段 |
| OD206 | f0a53e9be8cc · 82d096df3a93 · 18777c307309 | 9/0/0 | 历史原字段 |
| OD207 | b95a7b943914 · 52d13a9cc2a1 · 1e38ed4e0226 | 9/0/0 | 历史原字段 |
| OD208 | 00c3e397cfe8 · b57b7087955b · dda1739f0f24 | 9/0/0 | 历史原字段 |
| OD209 | c1aa06f3db5c · 688599f4a9fc · 8272de7c57d6 | 9/0/0 | 历史原字段 |
| OD210 | 70ec23a6e021 · e92eca9bbbae · 88d0507a6ab3 | 9/0/0 | 历史原字段 |
| OD211 | 65bdd0f9361d · d9c39d4bd39f · 7614e8786fd1 | 9/0/0 | 历史原字段 |
| OD212 | 3c125777367a · 929aa725b8da · 94b0e5417ead | 9/0/0 | 历史原字段 |
| OD213 | ec37b2660cd3 · 9353dd80a875 · f3fd0791c6dc | 9/0/0 | 历史原字段 |
| OD214 | ab5082b86f47 · 44c196272970 · 11a17f1313d4 | 9/0/0 | 历史原字段 |
| D215 | db74f81d30f9 · a7db623e07f0 · 57a495c5ff25 | 9/0/0 | 历史原字段 |
| D216 | d4b4805b5cd6 · cbb2c3667c7d · 72272935a77f | 9/0/0 | 历史原字段 |
| D217 | aac6ed240413 · 522770f17858 · c3314f23ade2 | 10/0/0 | 历史原字段 |
| D218 | de0a3519c60a · 34dcb3a025d1 · 97c844b52a87 | 10/0/0 | 历史原字段 |
| D219 | 10f03c00a907 · 299336a5d1dc · 5a34a8435425 | 9/0/0 | 历史原字段 |
| D220 | b66fb134d84a · 43586e51f037 · 94222f59b7f4 | 9/0/0 | 历史原字段 |
| D221 | 9810123f7254 · 1e92fd7efea2 · d35909090da6 | 10/0/0 | 历史原字段 |
| D222 | bff88e261b48 · 6162a2c185ce · 0bf61f3694bb | 10/0/0 | 历史原字段 |
| D223 | f87b6085b1a0 · 62bc7bbd29f8 · 2ccea048c790 | 10/0/0 | 历史原字段 |
| D224 | 1031eea0aeac · 03eb91bfa6d5 · 1610699ef7b1 | 1/0/0 | 历史原字段 |
| D225 | edd14796a535 · 44f958b07364 · b84050d1fb73 | 2/0/0 | 历史原字段 |
| D226 | 24f58445072b · bd9fe22ce6c9 · 49286b5fe879 | 2/0/0 | 历史原字段 |
| D227 | 4e2486c25b41 · aea4ec745128 · c9e509f884dc | 2/0/0 | 历史原字段 |
| D228 | 653a77340578 · 3dd9c3427c38 · f63fa756cd49 | 2/0/0 | 历史原字段 |
| D229 | bbab61ed8fc5 · fd3b4d568a2e · 5da6ab1ea563 | 2/10/7 | ['/author_signature', 'D229.L397', 'dict', '80c457f9760e', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-89', 'task_id': '01a29493-df40-7b93-a245-220a81502201', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-21T02:05:11.326682+08:00', 'document': 'deferred-findings.yaml'}] |
| D230 | a17d072bca0f · 459cf9b5ac2b · 46d728d0b888 | 0/10/7 | ['/author_signature', 'D230.L402', 'dict', '0cfe3d104198', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-90', 'task_id': '01a294c2-3080-7433-97fa-760762b0b96e', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-21T02:51:50.465187+08:00', 'document': 'deferred-findings.yaml'}] |
| D231 | 93e971b89b89 · 9fb8afaa2820 · 8d2acea289e4 | 0/10/7 | ['/author_signature', 'D231.L411', 'dict', '5b145a2f1d81', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-91', 'task_id': '01a2afde-8106-77d0-bc93-a272e57ba1d5', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-26T09:16:13.177820+08:00', 'document': 'deferred-findings.yaml'}] |
| D232 | 96d61c257a5b · 850cb82bdc8b · 239a9e9833bb | 0/10/7 | ['/author_signature', 'D232.L4141', 'dict', 'd1a0e62bdb71', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-92', 'task_id': '01a2b00e-34ab-7e13-8a97-2e14298714f9', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-26T10:06:44.604115+08:00', 'document': 'deferred-findings.yaml'}] |
| D233 | 1887885a9b4a · 907ed5d9a69c · 1cfc0387a14b | 0/10/7 | ['/author_signature', 'D233.L500', 'dict', 'ef6ba33c996e', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-93', 'task_id': '01a2b03f-69ca-7831-80fd-d47814ffd893', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-26T11:02:03.722653+08:00', 'document': 'deferred-findings.yaml'}] |
| D234 | 18df5fdb3297 · b7e19df11492 · e8a6b775ae1d | 0/10/7 | ['/author_signature', 'D234.L496', 'dict', 'bc0e66ffdfb5', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-94', 'task_id': '01a2b072-6d4b-7f93-9377-9a12ebbeba23', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-26T11:56:02.898625+08:00', 'document': 'deferred-findings.yaml'}] |
| D235 | 86f1323a969d · 6b8123553def · 3de898fd7ce3 | 0/10/7 | ['/author_signature', 'D235.L490', 'dict', '6c86d5be7b23', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-95', 'task_id': '01a2b0aa-f251-7f13-942b-d99dc2c13315', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-26T13:02:23.579354+08:00', 'document': 'deferred-findings.yaml'}] |
| D236 | 360b02f915bb · 4ec1186c6baf · 639257b28dd8 | 0/10/8 | ['/author_signature', 'D236.L464', 'dict', '020aaa202fcc', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-96', 'task_id': '01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-26T18:46:40.718957+08:00', 'date_timezone': 'Asia/Shanghai', 'scope': 'deferred-findings.yaml'}] |
| D237 | e355cab05900 · c0d0467dc143 · 59620916def3 | 0/10/8 | ['/author_signature', 'D237.L489', 'dict', '00c5dbae2378', {'authored_by': 'MYOS2-LEAD-002-CODEX-EXEC-97', 'task_id': '01a2b226-d91e-7e12-a78e-161d168dae67', 'client_model': 'gpt-6.2-sol', 'client_reasoning_effort': 'max', 'backend_attestation': 'UNATTESTED', 'signed_at': '2026-12-26T19:56:50.108149+08:00', 'date_timezone': 'Asia/Shanghai', 'scope': 'deferred-findings.yaml'}] |
| D238 | 4d0667cc35aa · e52b0c25856c · 0efae57de1e3 | 0/10/8 | D238.L8273 |

逐门取初发值及原类型，再与 FIRST239 的逐判据比较、D238/239 的冻结索引及 C309.L274–361 原序表核合。1148 个直属值为 751 字符串、71 映射、204 布尔、94 数组、28 整数，共 299 个比较判据。下表保留根指针、字段数及本门比较原键。

| 限定 ID | 初发根 · 物理窗 | 字段/有类型 SHA | 比较原键 | 合同 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | /evidence_boundaries/0 · OD174.L51-67 | 10 / 8f7f3b7c4389 | premises, unknown, reopen_when | C309.L274 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | /evidence_boundaries/1 · OD174.L68-82 | 10 / dd82110248ee | premises, unknown, reopen_when | C309.L275 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | /evidence_boundaries/0 · OD175.L527-546 | 11 / f61fb0ce4690 | premises, unknown, reopen_when | C309.L276 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | /evidence_boundaries/1 · OD175.L547-562 | 10 / 47066cde47cb | premises, unknown, reopen_when | C309.L277 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | /evidence_boundaries/0 · OD176.L474-493 | 10 / 54a253f60c28 | premises, unknown, reopen_when | C309.L278 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | /evidence_boundaries/1 · OD176.L494-508 | 10 / 8df9cbf6797d | premises, unknown, reopen_when | C309.L279 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | /evidence_boundaries/0 · OD177.L841-875 | 11 / 8ca506a36211 | premises, unknown, reopen_when | C309.L280 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | /evidence_boundaries/1 · OD177.L876-898 | 11 / 9171b2985fd6 | premises, unknown, reopen_when | C309.L281 |
| MyOS2:178:U178-01 | /evidence_boundaries/0 · OD178.L472-506 | 12 / 2bd643613bef | premises, unknown, reopen_when | C309.L282 |
| MyOS2:178:U178-02 | /evidence_boundaries/1 · OD178.L507-540 | 12 / 116441e01f78 | premises, unknown, reopen_when | C309.L283 |
| MyOS2:178:U178-03 | /evidence_boundaries/2 · OD178.L541-569 | 12 / e72d0750ef4d | premises, unknown, reopen_when | C309.L284 |
| MyOS2:178:U178-04 | /evidence_boundaries/3 · OD178.L570-602 | 12 / bfa745a2b46e | premises, unknown, reopen_when | C309.L285 |
| MyOS2:179:U179-01 | /current_evidence_boundaries/0 · OD179.L733-773 | 11 / 4a7a30f5305e | premises, unknown, reopen_when | C309.L286 |
| MyOS2:179:U179-02 | /current_evidence_boundaries/1 · OD179.L774-814 | 11 / 39b9bd87383a | premises, unknown, reopen_when | C309.L287 |
| MyOS2:180:U180-01 | /new_technical_items/0 · OD180.L507-545 | 11 / 995ce3ec923b | premises, unknown, reopen_when | C309.L288 |
| MyOS2:180:U180-02 | /new_technical_items/1 · OD180.L546-568 | 11 / e924ed2b54f8 | premises, unknown, reopen_when | C309.L289 |
| MyOS2:181:U181-01 | /new_technical_gaps/0 · OD181.L799-853 | 12 / 9c8e65a25001 | premises, unknown, reopen_when | C309.L290 |
| MyOS2:181:U181-02 | /new_technical_gaps/1 · OD181.L854-904 | 11 / c7e1dbd6eae1 | premises, unknown, reopen_when | C309.L291 |
| MyOS2:182:U182-01 | /new_technical_gaps/0 · OD182.L777-793 | 11 / f9f47b6a7550 | premises, unknown, reopen_when | C309.L292 |
| MyOS2:182:U182-02 | /new_technical_gaps/1 · OD182.L794-809 | 11 / 3d3788020dbc | premises, unknown, reopen_when | C309.L293 |
| MyOS2:183:U183-01 | /new_technical_gaps/0 · OD183.L736-754 | 11 / 0afb35d5afb4 | premises, unknown, reopen_when | C309.L294 |
| MyOS2:183:U183-02 | /new_technical_gaps/1 · OD183.L755-770 | 11 / ca4b72d80ce2 | premises, unknown, reopen_when | C309.L295 |
| MyOS2:184:U184-01 | /new_technical_gaps/0 · OD184.L1088-1098 | 11 / 8606b5863a0a | premises, unknown, reopen_when | C309.L296 |
| MyOS2:184:U184-02 | /new_technical_gaps/1 · OD184.L1099-1109 | 11 / 722b5a6623c7 | premises, unknown, reopen_when | C309.L297 |
| MyOS2:184:U184-03 | /new_technical_gaps/2 · OD184.L1110-1120 | 11 / f149f8e51306 | premises, unknown, reopen_when | C309.L298 |
| MyOS2:185:U185-01 | /new_technical_gaps/0 · OD185.L1869-1892 | 11 / bb24931b2e8d | premises, unknown, reopen_when | C309.L299 |
| MyOS2:185:U185-02 | /new_technical_gaps/1 · OD185.L1893-1908 | 11 / 1d3bf9bb6518 | premises, unknown, reopen_when | C309.L300 |
| MyOS2:186:U186-01 | /new_technical_gaps/0 · OD186.L3733-3748 | 11 / 59eb2c2532dc | premises, unknown, reopen_when | C309.L301 |
| MyOS2:186:U186-02 | /new_technical_gaps/1 · OD186.L3749-3764 | 11 / e186bf0abdf6 | premises, unknown, reopen_when | C309.L302 |
| MyOS2:186:U186-03 | /new_technical_gaps/2 · OD186.L3765-3781 | 11 / 4616ba43d896 | premises, unknown, reopen_when | C309.L303 |
| MyOS2:187:U187-01 | /new_technical_gaps/0 · OD187.L908-923 | 11 / b663144fe8c9 | premises, unknown, reopen_when | C309.L304 |
| MyOS2:187:U187-02 | /new_technical_gaps/1 · OD187.L924-939 | 11 / 35096968716b | premises, unknown, reopen_when | C309.L305 |
| MyOS2:188:U188-01 | /new_technical_gaps/0 · OD188.L930-940 | 11 / 38f414ec9979 | premises, unknown, reopen_when | C309.L306 |
| MyOS2:188:U188-02 | /new_technical_gaps/1 · OD188.L941-951 | 11 / d2ef394cb780 | premises, unknown, reopen_when | C309.L307 |
| MyOS2:189:U189-01 | /new_technical_gaps/0 · OD189.L2126-2160 | 11 / 637a16f5c419 | premises, unknown, reopen_when | C309.L308 |
| MyOS2:189:U189-02 | /new_technical_gaps/1 · OD189.L2161-2189 | 11 / 5f438cc55ea1 | premises, unknown, reopen_when | C309.L309 |
| MyOS2:190:U190-01 | /new_technical_gaps/0 · OD190.L913-928 | 11 / b8d34f9f2787 | premises, unknown, reopen_when | C309.L310 |
| MyOS2:190:U190-02 | /new_technical_gaps/1 · OD190.L929-943 | 11 / 140f472a0385 | premises, unknown, reopen_when | C309.L311 |
| MyOS2:191:U191-01 | /new_technical_gaps/0 · OD191.L1920-1936 | 11 / bb9c87e3c93e | premises, unknown, reopen_when | C309.L312 |
| MyOS2:191:U191-02 | /new_technical_gaps/1 · OD191.L1937-1951 | 11 / 5e438a401f48 | premises, unknown, reopen_when | C309.L313 |
| MyOS2:192:U192-01 | /new_technical_gaps/0 · OD192.L3353-3399 | 11 / 27fa5756e9f5 | premises, unknown, reopen_when | C309.L314 |
| MyOS2:192:U192-02 | /new_technical_gaps/1 · OD192.L3400-3434 | 11 / a6d53dc8e1b7 | premises, unknown, reopen_when | C309.L315 |
| MyOS2:193:U193-01 | /new_technical_gaps/0 · OD193.L266 | 11 / 7706402024c7 | premises, unknown, reopen_when | C309.L316 |
| MyOS2:194:U194-01 | /new_technical_gaps/0 · OD194.L315 | 11 / 490b3f3690c5 | premises, unknown, reopen_when | C309.L317 |
| MyOS2:195:U195-01 | /new_technical_gaps/0 · OD195.L233 | 11 / a0cc8aa31ed4 | premises, unknown, reopen_when | C309.L318 |
| MyOS2:196:U196-01 | /new_technical_gaps/0 · OD196.L175 | 11 / aedf8ebdd52e | premises, unknown, reopen_when | C309.L319 |
| MyOS2:197:U197-01 | /new_technical_gaps/0 · OD197.L252 | 12 / e8ee4ff11fdf | premises, unknown, reopen_when | C309.L320 |
| MyOS2:198:U198-01 | /new_technical_gaps/0 · OD198.L418 | 14 / 2513944c48ee | premises, premises_source, unknown, reopen_when, reopen_source | C309.L321 |
| MyOS2:199:U199-01 | /new_technical_gaps/0 · OD199.L170 | 13 / 343279a3e580 | source_scope, premises, unknown, reopen_source, reopen_when | C309.L322 |
| MyOS2:200:U200-01 | /new_technical_gaps/0 · OD200.L166 | 9 / 8b256f7bd3bd | source_scope, reopen_when | C309.L323 |
| MyOS2:201:U201-01 | /new_technical_gaps/0 · OD201.L174 | 10 / 14e2fa89b303 | reopen_when | C309.L324 |
| MyOS2:202:U202-01 | /new_technical_gaps/0 · OD202.L148 | 9 / 29f61b4e34aa | evidence_needed, reopen_when | C309.L325 |
| MyOS2:203:U203-01 | /new_technical_gaps/0 · OD203.L152 | 11 / 0bbd90029865 | authorization_needed, evidence_needed, reopen_when | C309.L326 |
| MyOS2:204:U204-01 | /new_technical_gaps/0 · OD204.L158 | 12 / 1a4c5948d3ad | authorization_needed, evidence_needed, reopen_when, scope_origin | C309.L327 |
| MyOS2:205:U205-01 | /new_technical_gaps/0 · OD205.L167 | 12 / 61720fa0d28d | authorization_needed, evidence_needed, reopen_when, retain_U204_independent_condition | C309.L328 |
| MyOS2:206:U206-01 | /new_technical_gaps/0 · OD206.L683 | 12 / c32441ab899a | authorization_needed, evidence_needed, reopen_when | C309.L329 |
| MyOS2:207:U207-01 | /new_technical_gaps/0 · OD207.L1209-1328 | 10 / 6845e27c2a60 | authorization_needed, evidence_needed, reopen_when | C309.L330 |
| MyOS2:208:U208-01 | /history_records/129 · OD208.L5841 | 10 / d33f818b71f6 | reopen_when, authorization_needed, evidence_needed | C309.L331 |
| MyOS2:209:U209-01 | /new_technical_gaps/0 · OD209.L1210 | 9 / f1b39a7eff9f | reopen_when, evidence_needed | C309.L332 |
| MyOS2:210:U210-01 | /new_technical_gaps/0 · OD210.L187 | 10 / 004ea9dcd936 | authorization_needed, reopen_when, evidence_needed | C309.L333 |
| MyOS2:211:U211-01 | /new_technical_gap · OD211.L201 | 10 / 8c43b93fa768 | authorization_needed, reopen_when | C309.L334 |
| MyOS2:212:U212-01 | /new_technical_gap · OD212.L505 | 11 / fa51fb59e969 | authorization_needed, reopen_when, evidence | C309.L335 |
| MyOS2:213:U213-01 | /new_technical_gap · OD213.L1976 | 10 / db310495dc9a | authorization_needed, reopen_when, evidence_needed | C309.L336 |
| MyOS2:214:U214-01 | /new_technical_gap/gates · OD214.L3200 | 10 / 79308c4196e0 | authorization_needed, evidence_needed, reopen_when | C309.L337 |
| MyOS2:215:U215-01 | /new_technical_gap/gate · D215.L4917 | 10 / b66822d9a2f5 | authorization_needed, evidence_needed, reopen_when, scope | C309.L338 |
| MyOS2:216:U216-01 | /new_technical_gap · D216.L3735 | 11 / 7b4d3df48b24 | scope, authorization_needed, evidence_needed, reopen_when | C309.L339 |
| MyOS2:217:U217-01 | /new_technical_gap · D217.L117 | 14 / 60fb208fa4f6 | scope, authorization_needed, evidence_needed, reopen_when | C309.L340 |
| MyOS2:218:U218-01 | /new_technical_gap · D218.L461 | 15 / a4b5f1e9db81 | scope, authorization_needed, evidence_needed, reopen_when | C309.L341 |
| MyOS2:219:U219-01 | /new_technical_gap · D219.L469 | 15 / 867cf2a232e8 | scope, authorization_needed, evidence_needed, reopen_when | C309.L342 |
| MyOS2:220:U220-01 | /new_technical_gap · D220.L118 | 15 / a315c367aeaf | scope, authorization_needed, evidence_needed, reopen_when | C309.L343 |
| MyOS2:221:U221-01 | /new_technical_gap · D221.L302 | 20 / 6f925db0a783 | scope, authorization_needed, evidence_needed, reopen_when | C309.L344 |
| MyOS2:222:U222-01 | /new_technical_gap · D222.L367 | 20 / a6084042f26a | scope, authorization_needed, evidence_needed, reopen_when | C309.L345 |
| MyOS2:223:U223-01 | /new_technical_gap · D223.L395 | 22 / 05a2b4941f9f | scope, authorization_needed, evidence_needed, reopen_when | C309.L346 |
| MyOS2:224:U224-01 | /new_technical_gap · D224.L416 | 22 / 73074900d600 | scope, authorization_needed, evidence_needed, reopen_when | C309.L347 |
| MyOS2:225:U225-01 | /new_technical_gap · D225.L40 | 22 / 1084b4edd2c7 | scope, authorization_needed, evidence_needed, reopen_when | C309.L348 |
| MyOS2:226:U226-01 | /new_technical_gap · D226.L43 | 22 / 211c5fea6056 | scope, authorization_needed, evidence_needed, reopen_when | C309.L349 |
| MyOS2:227:U227-01 | /new_technical_gap · D227.L41 | 20 / 9251654122be | scope, authorization_needed, evidence_needed, reopen_when | C309.L350 |
| MyOS2:228:U228-01 | /new_technical_gap · D228.L43 | 20 / 03c696df0804 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L351 |
| MyOS2:229:U229-01 | /new_technical_gap · D229.L44 | 20 / b09ec91bb14f | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L352 |
| MyOS2:230:U230-01 | /new_technical_gap · D230.L43 | 20 / 0055965cf4e1 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L353 |
| MyOS2:231:U231-01 | /new_technical_gap · D231.L44 | 20 / 2e93a17c455e | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L354 |
| MyOS2:232:U232-01 | /new_technical_gap · D232.L39 | 20 / b5d39ecf57b4 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L355 |
| MyOS2:233:U233-01 | /new_technical_gap · D233.L460-480 | 20 / 940ec51ef5c9 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L356 |
| MyOS2:234:U234-01 | /new_technical_gap · D234.L455-475 | 20 / ec1c9aa3eefe | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L357 |
| MyOS2:235:U235-01 | /new_technical_gap · D235.L465-485 | 20 / 5d4196bf0a55 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L358 |
| MyOS2:236:U236-01 | /new_technical_gap · D236.L441-461 | 20 / 14b06fb8400e | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L359 |
| MyOS2:237:U237-01 | /new_technical_gap · D237.L465-485 | 20 / 174af5241ef6 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L360 |
| MyOS2:238:U238-01 | /new_technical_gap · D238.L8252-8272 | 20 / 342720843c7a | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C309.L361 |

重点另验 U182-01/02 的构建/类分派、U217 基本头、U222 功能坐标、U232 根回调、U234 扩展头、U235 链路、U236 BAR/ROM、U237 桥窗和 U238 电源管理。U238 曾要求 PMC、PMCSR、被查电源状态及其直接消费者，原授权 C308.L324；C308.L326 为比较说明、L328 为实施条件、L72 为当时 Owner 原令。FIRST238 与 D238.L8252–8272 的 20 字段逐一同值。上述旧门的实物、偏移、字段及消费者均有各自范围。

U239-01 的独立技术待证继续成立。只有 C309.L401 要求对指定构建的同一功能作同次观察，把传统能力起点、Device Capabilities 与 Device Control 的实际偏移、存在性和原字，以及同次实际消费者对支持/配置/读请求字段的使用和字节单位绑在一起。FIRST239 的 20 个字段与 D239.L880–900 原型、次序及值相合，根值 SHA e2678aee322b。模型阻断 false，现实推断阻断 true，作者判闭 false。两图与后签三案核同。新增技术 1 项，共 89 门。

## 历史图与逐批原签

223–237 的 32 组直接从原图解码 3718 格、选案 1098 格，含 224 对 223 的原修正。另独立解码 238 的两图 288 格、选案 72 格，共 34 组 4006/1170。每项复核实际键、物理格、定义或箭头、方向、次数和有类型值 SHA。236、237、238 各自五份后签的三案消费为 420、390、360，逐原键复取。238 的取样为 V04/V08/V10，各图 36/29/7/29，A238.L299、B238.L142 为原签。

| 原图组 | 格原窗 · 含尾 SHA | 全量四数 | 选案四数 |
| --- | --- | --- | --- |
| A/original_223 | A223.L48-126 · d86f97f6a5ad | 72/32/40/32 | 27/12/15/12 |
| B/original_223 | B223.L57-145 · c9ff5a3e23fa | 72/32/40/32 | 27/12/15/12 |
| A/original_224 | A224.L50-128 · 56d37c177e4b | 72/36/36/36 | 27/13/14/13 |
| B/original_224 | B224.L58-146 · 1e1c6911f992 | 72/36/36/36 | 27/13/14/13 |
| A/correction_224_of_223 | A224.L132-154 · fd360627b49d | 16/12/4/12 | 6/5/1/5 |
| B/correction_224_of_223 | B224.L154-172 · cbf73d19b242 | 16/12/4/12 | 6/5/1/5 |
| A/original_225 | A225.L45-123 · 54d0b343006f | 72/30/42/30 | 27/11/16/11 |
| B/original_225 | B225.L44-132 · 829ada72ed37 | 72/30/42/30 | 27/11/16/11 |
| A/original_226 | A226.L55-152 · 68fc91667d4b | 90/54/36/54 | 30/19/11/19 |
| B/original_226 | B226.L52-160 · fe2145bdf024 | 90/54/36/54 | 30/19/11/19 |
| A/original_227 | A227.L61-187 · 062c80164c8b | 120/54/66/81 | 45/25/20/44 |
| B/original_227 | B227.L52-186 · 1f4970f19188 | 120/54/66/81 | 45/25/20/44 |
| A/original_228 | A228.L66-152 · f4ddb727ed82 | 80/61/19/61 | 30/23/7/23 |
| B/original_228 | B228.L52-141 · e6571adaf476 | 80/61/19/61 | 30/23/7/23 |
| A/original_229 | A229.L71-199 · 32b41c81618f | 120/95/25/125 | 36/29/7/39 |
| B/original_229 | B229.L65-207 · 4511a9d1409b | 120/95/25/125 | 36/29/7/39 |
| A/original_230 | A230.L55-233 · 6cbc25edd492 | 168/74/94/81 | 42/19/23/22 |
| B/original_230 | B230.L39-220 · 5797ef285347 | 168/74/94/81 | 42/19/23/22 |
| A/original_231 | A231.L58-186 · 89f72fdff0e0 | 120/75/45/75 | 36/23/13/23 |
| B/original_231 | B231.L59-190 · d75858b36b36 | 120/75/45/75 | 36/23/13/23 |
| A/original_232 | A232.L53-211 · 2d9617a111a0 | 150/60/90/60 | 45/20/25/20 |
| B/original_232 | B232.L38-202 · 1ec613787eeb | 150/60/90/60 | 45/20/25/20 |
| A/original_233 | A233.L61-200 · 44b35ce14027 | 130/59/71/59 | 39/21/18/21 |
| B/original_233 | B233.L48-190 · d682e59eb4c8 | 130/59/71/59 | 39/21/18/21 |
| A/original_234 | A234.L53-201 · 9c2eeefbe462 | 140/66/74/66 | 42/28/14/28 |
| B/original_234 | B234.L37-190 · 1c7ce2951aae | 140/66/74/66 | 42/28/14/28 |
| A/original_235 | A235.L36-192 · a0cea498f4fd | 132/87/45/95 | 36/28/8/34 |
| B/original_235 | B235.L37-180 · 096eaae466ee | 132/87/45/95 | 36/28/8/34 |
| A/original_236 | A236.L38-248 · 684905a21e5e | 182/99/83/99 | 42/20/22/20 |
| B/original_236 | B236.L40-235 · 6a2e40bed320 | 182/99/83/99 | 42/20/22/20 |
| A/original_237 | A237.L38-248 · e6dab407c58f | 195/134/61/134 | 39/31/8/31 |
| B/original_237 | B237.L41-261 · a85ad878ece5 | 195/134/61/134 | 39/31/8/31 |
| A/original_238 | A238.L143-298 · b25ffab2ad68 | 144/107/37/107 | 36/29/7/29 |
| B/original_238 | B238.L145-312 · 45ff56daa108 | 144/107/37/107 | 36/29/7/29 |

R232-01 四组原属性分别为 27/27/16/30。R233-01 的 1518 处关联逐键对过，1484 原登，34 处从 28 个原窗补登。R234-01 的五个纠正直接回到 A226.L152、A227.L61–63、A228.L152，原签 I233 的正确物理行依次为 442、443、444、445、446。

R237-01 原退 12b1d6bc11d9；E237 的来源版本、范围和消费三键在 L27/28/29。复搜三版 12 词，45 个实际命中、12 个文件版本，42 个明列中 32 个欠确切窗，全部 45 中欠 35，原欠 9 个文件版本。原 E 的 16 个引文块逐字复核。R237-02 原退 cc74f873e796；旧 FIRST237.L5264 指 C307.L320 空行，D237.L342 的 D236.L255–340 只容旧 85 门/284 键。U236 的实际根 D236.L441–461，C307.L319 给原索引、L321 明列五个判据。本次保留 I238 对两项和 D00-237 的闭签，D00-238 仍为 EMPTY。

| 旧签 | 原处结论 | 实际物理原窗 | 独审原签 · 含尾 SHA |
| --- | --- | --- | --- |
| R237-01 | CLOSED_IN_ORIGINAL_REVIEW | I238.L75、I238.L77、I238.L767 | I238.L823 · 6dc979ff04ef |
| R237-02 | CLOSED_IN_ORIGINAL_REVIEW | I238.L79、I238.L81、I238.L768 | I238.L823 · 6dc979ff04ef |
| D00-237 | CLOSED_IN_ORIGINAL_REVIEW | I238.L102 | I238.L823 · 6dc979ff04ef |
| D00-238 | EMPTY | I238.L771 | I238.L823 · 6dc979ff04ef |
| R236-01 | CLOSED_IN_ORIGINAL_REVIEW | I237.L87、I237.L759 | I237.L812 · 6489d207d4a3 |
| D00-236 | CLOSED_IN_ORIGINAL_REVIEW | I237.L89 | I237.L812 · 6489d207d4a3 |
| D00-235 | EMPTY | I235.L683 | I235.L751 · a72b57bc9675 |
| R231-01 | CLOSED_IN_ORIGINAL_REVIEW | I232.L704 | I232.L958 · 15873018067c |
| R232-01 | CLOSED_IN_ORIGINAL_REVIEW | I233.L836 | I233.L896 · 98229210bda6 |
| R232-02 | CLOSED_IN_ORIGINAL_REVIEW | I233.L837 | I233.L896 · 98229210bda6 |
| D00-232 | CLOSED_IN_ORIGINAL_REVIEW | I233.L417 | I233.L896 · 98229210bda6 |
| R233-01 | CLOSED_IN_ORIGINAL_REVIEW | I234.L727 | I234.L787 · c6b2a8f7bfc2 |
| D00-233 | CLOSED_IN_ORIGINAL_REVIEW | I234.L156 | I234.L787 · c6b2a8f7bfc2 |
| R234-01 | CLOSED_IN_ORIGINAL_REVIEW | I235.L101 | I235.L751 · a72b57bc9675 |
| D00-234 | CLOSED_IN_ORIGINAL_REVIEW | I235.L103 | I235.L751 · a72b57bc9675 |

216–238 每批从该批作者实际冻结和对应具名独审签列分别计数。217 的历史 G00 时序原笔保留，自 218 起按完整实读并确认后的首次 G00 办理。238 作者冻结 129/2/88/219，独审后 131/0/88/219，以下按已闭文档/开放文档/技术待证/限定 ID 计。

| 批 | 作者原冻 | 该批审后 | 六列签词原窗 | 独审尾签 · 行 SHA |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | AD216.L311-473 | AD216.L477 · 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | AD217.L300-466 | AD217.L470 · a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | AD218.L322-492 | AD218.L496 · eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | AD219.L254-428 | AD219.L432 · 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | AD220.L371-549 | AD220.L557 · b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | AD221.L373-554 | AD221.L562 · 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | AD222.L405-588 | AD222.L738 · 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | AD223.L407-592 | AD223.L747 · 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | AD224.L425-612 | AD224.L790 · a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | AD225.L469-658 | AD225.L763 · 11fb54909172 |
| 226 | 114/1/76/191 | 115/2/76/193 | AD226.L455-647 | AD226.L772 · e41921add542 |
| 227 | 115/2/77/194 | 117/1/77/195 | AD227.L410-604 | AD227.L765 · 3b412a4eab3a |
| 228 | 117/1/78/196 | 118/3/78/199 | AD228.L467-665 | AD228.L868 · 19849ea51747 |
| 229 | 118/3/79/200 | 121/1/79/201 | I229.L489-689 | I229.L782 · f2a5b1209873 |
| 230 | 121/1/80/202 | 122/1/80/203 | I230.L378-580 | I230.L677 · 4d4e54965a32 |
| 231 | 122/1/81/204 | 123/1/81/205 | I231.L366-570 | I231.L799 · 834a12ce24c9 |
| 232 | 123/1/82/206 | 124/2/82/208 | I232.L500-707 | I232.L958 · 15873018067c |
| 233 | 124/2/83/209 | 126/1/83/210 | I233.L630-839 | I233.L896 · 98229210bda6 |
| 234 | 126/1/84/211 | 127/1/84/212 | I234.L518-729 | I234.L787 · c6b2a8f7bfc2 |
| 235 | 127/1/85/213 | 128/0/85/213 | I235.L469-681 | I235.L751 · a72b57bc9675 |
| 236 | 128/0/86/214 | 128/1/86/215 | I236.L499-713 | I236.L764 · fb54b3b359fb |
| 237 | 128/1/87/216 | 129/2/87/218 | I237.L545-762 | I237.L812 · 6489d207d4a3 |
| 238 | 129/2/88/219 | 131/0/88/219 | I238.L551-769 | I238.L823 · 6dc979ff04ef |

## 本批逐项六列独立签词

I238.L551–769 的 219 条签词逐 ID 与 AD238.L635–853、D239.L390–608、此前原签和 I238.L823 比对。新增一门技术与两笔本次发现列在末三行。D00 集合另行签判。

| 限定 ID | 本次独审签词 | 上一签词或来源 | 实核原签 | 本批证据 | 原行摘要或判据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | I238.L551 / AD238.L635 | D239.L390 | I238 六列原签 d08bb80b006d |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | I238.L552 / AD238.L636 | D239.L391 | I238 六列原签 ad0a92c20ed6 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | I238.L553 / AD238.L637 | D239.L392 | I238 六列原签 dd252a744ac3 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | I238.L554 / AD238.L638 | D239.L393 | I238 六列原签 46eee2e7d12a |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | I238.L555 / AD238.L639 | D239.L394 | I238 六列原签 4604094c66fc |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | I238.L556 / AD238.L640 | D239.L395 | I238 六列原签 0eb58586409a |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | I238.L557 / AD238.L641 | D239.L396 | I238 六列原签 79a7b9e9e859 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | I238.L558 / AD238.L642 | D239.L397 | I238 六列原签 94334d1b69d8 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | I238.L559 / AD238.L643 | D239.L398 | I238 六列原签 a649631cda30 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | I238.L560 / AD238.L644 | D239.L399 | I238 六列原签 8daf0d007c41 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | I238.L561 / AD238.L645 | D239.L400 | I238 六列原签 2b8adeefac62 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | I238.L562 / AD238.L646 | D239.L401 | I238 六列原签 970a1b545239 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | I238.L563 / AD238.L647 | D239.L402 | I238 六列原签 7283148b6d6f |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | I238.L564 / AD238.L648 | D239.L403 | I238 六列原签 994ed5d5d266 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | I238.L565 / AD238.L649 | D239.L404 | I238 六列原签 24c0f3fe8603 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | I238.L566 / AD238.L650 | D239.L405 | I238 六列原签 72d7f02bd5a7 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | I238.L567 / AD238.L651 | D239.L406 | I238 六列原签 d75ffcda53a4 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | I238.L568 / AD238.L652 | D239.L407 | I238 六列原签 ab6681d22b92 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | I238.L569 / AD238.L653 | D239.L408 | I238 六列原签 0671dd796e05 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | I238.L570 / AD238.L654 | D239.L409 | I238 六列原签 7cbe87bda562 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | I238.L571 / AD238.L655 | D239.L410 | I238 六列原签 d62993a4e0b1 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | I238.L572 / AD238.L656 | D239.L411 | I238 六列原签 ff79c2d40047 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | I238.L573 / AD238.L657 | D239.L412 | I238 六列原签 9f69d8c0ab09 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | I238.L574 / AD238.L658 | D239.L413 | I238 六列原签 f5fcf8c06b9a |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | I238.L575 / AD238.L659 | D239.L414 | I238 六列原签 a0dd65516e64 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | I238.L576 / AD238.L660 | D239.L415 | I238 六列原签 0c0fb847b96b |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | I238.L577 / AD238.L661 | D239.L416 | I238 六列原签 3cb3a277fd43 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | I238.L578 / AD238.L662 | D239.L417 | I238 六列原签 06b524cde694 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | I238.L579 / AD238.L663 | D239.L418 | I238 六列原签 b58aa75e7dbc |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | I238.L580 / AD238.L664 | D239.L419 | I238 六列原签 ac80bcc6548d |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | I238.L581 / AD238.L665 | D239.L420 | I238 六列原签 4003eb67c34b |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | I238.L582 / AD238.L666 | D239.L421 | I238 六列原签 313053401c29 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | I238.L583 / AD238.L667 | D239.L422 | I238 六列原签 5b35a1abf651 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | I238.L584 / AD238.L668 | D239.L423 | I238 六列原签 f515745ba687 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | I238.L585 / AD238.L669 | D239.L424 | I238 六列原签 f657b337ff8e |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | I238.L586 / AD238.L670 | D239.L425 | I238 六列原签 b9d9a24805fc |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | I238.L587 / AD238.L671 | D239.L426 | I238 六列原签 4a5e31e52bd5 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | I238.L588 / AD238.L672 | D239.L427 | I238 六列原签 d35cfae7e822 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | I238.L589 / AD238.L673 | D239.L428 | I238 六列原签 176817ebe764 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | I238.L590 / AD238.L674 | D239.L429 | I238 六列原签 1d181ee1f393 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | I238.L591 / AD238.L675 | D239.L430 | I238 六列原签 a23ca26a0b9d |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | I238.L592 / AD238.L676 | D239.L431 | I238 六列原签 41eb570e7382 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | I238.L593 / AD238.L677 | D239.L432 | I238 六列原签 cc46cd09b7b4 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | I238.L594 / AD238.L678 | D239.L433 | I238 六列原签 81d63c1dc2d0 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | I238.L595 / AD238.L679 | D239.L434 | I238 六列原签 8773a05ab4b6 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | I238.L596 / AD238.L680 | D239.L435 | I238 六列原签 a1167bd4b8c9 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | I238.L597 / AD238.L681 | D239.L436 | I238 六列原签 b01c0a134342 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | I238.L598 / AD238.L682 | D239.L437 | I238 六列原签 89c6dcea7c3d |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | I238.L599 / AD238.L683 | D239.L438 | I238 六列原签 3b842a111a8f |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | I238.L600 / AD238.L684 | D239.L439 | I238 六列原签 86e5c728f11f |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | I238.L601 / AD238.L685 | D239.L440 | I238 六列原签 007f285fe816 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | I238.L602 / AD238.L686 | D239.L441 | I238 六列原签 80f9bc3b3860 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | I238.L603 / AD238.L687 | D239.L442 | I238 六列原签 29e7c546449d |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | I238.L604 / AD238.L688 | D239.L443 | I238 六列原签 3761a1c99b1c |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | I238.L605 / AD238.L689 | D239.L444 | I238 六列原签 668402d98223 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | I238.L606 / AD238.L690 | D239.L445 | I238 六列原签 2b3b810a8f85 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | I238.L607 / AD238.L691 | D239.L446 | I238 六列原签 3a178b422478 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | I238.L608 / AD238.L692 | D239.L447 | I238 六列原签 7d634b1b842e |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | I238.L609 / AD238.L693 | D239.L448 | I238 六列原签 dc7be3e98ff1 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | I238.L610 / AD238.L694 | D239.L449 | I238 六列原签 9ab06729d492 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | I238.L611 / AD238.L695 | D239.L450 | I238 六列原签 8278f7b121c4 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | I238.L612 / AD238.L696 | D239.L451 | I238 六列原签 3724ff35ce22 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | I238.L613 / AD238.L697 | D239.L452 | I238 六列原签 6b8ae034f781 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | I238.L614 / AD238.L698 | D239.L453 | I238 六列原签 f89277d50e09 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | I238.L615 / AD238.L699 | D239.L454 | I238 六列原签 44f593d43952 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | I238.L616 / AD238.L700 | D239.L455 | I238 六列原签 b2af1a9b7537 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | I238.L617 / AD238.L701 | D239.L456 | I238 六列原签 b49eb66dad80 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | I238.L618 / AD238.L702 | D239.L457 | I238 六列原签 325446fa7bf3 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | I238.L619 / AD238.L703 | D239.L458 | I238 六列原签 3daa07fafd03 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | I238.L620 / AD238.L704 | D239.L459 | I238 六列原签 e7362a258031 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | I238.L621 / AD238.L705 | D239.L460 | I238 六列原签 2db918b22b5f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | I238.L622 / AD238.L706 | D239.L461 | I238 六列原签 6767f1ba8d29 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | I238.L623 / AD238.L707 | D239.L462 | I238 六列原签 31e9f336dc88 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | I238.L624 / AD238.L708 | D239.L463 | I238 六列原签 83a47599e2ee |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | I238.L625 / AD238.L709 | D239.L464 | I238 六列原签 979f55099a3c |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | I238.L626 / AD238.L710 | D239.L465 | I238 六列原签 5b0d6c4740ea |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | I238.L627 / AD238.L711 | D239.L466 | I238 六列原签 d7c666b9217e |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | I238.L628 / AD238.L712 | D239.L467 | I238 六列原签 4190761f5de1 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | I238.L629 / AD238.L713 | D239.L468 | I238 六列原签 0b1a9b69ee66 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | I238.L630 / AD238.L714 | D239.L469 | I238 六列原签 ee3c7ef7e053 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | I238.L631 / AD238.L715 | D239.L470 | I238 六列原签 cce873e6d76e |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | I238.L632 / AD238.L716 | D239.L471 | I238 六列原签 3e1ec748b345 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | I238.L633 / AD238.L717 | D239.L472 | I238 六列原签 9399b2f824b5 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | I238.L634 / AD238.L718 | D239.L473 | I238 六列原签 2073632ecabd |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | I238.L635 / AD238.L719 | D239.L474 | I238 六列原签 539adad1a193 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | I238.L636 / AD238.L720 | D239.L475 | I238 六列原签 ec936625181e |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | I238.L637 / AD238.L721 | D239.L476 | I238 六列原签 a08a957e2311 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | I238.L638 / AD238.L722 | D239.L477 | I238 六列原签 0ca0dd7be1cc |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | I238.L639 / AD238.L723 | D239.L478 | I238 六列原签 d83591a3683d |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | I238.L640 / AD238.L724 | D239.L479 | I238 六列原签 0bf099624635 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | I238.L641 / AD238.L725 | D239.L480 | I238 六列原签 706700fb6239 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | I238.L642 / AD238.L726 | D239.L481 | I238 六列原签 106bfdabfa51 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | I238.L643 / AD238.L727 | D239.L482 | I238 六列原签 df77ec105652 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | I238.L644 / AD238.L728 | D239.L483 | I238 六列原签 60639a2a7a8d |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | I238.L645 / AD238.L729 | D239.L484 | I238 六列原签 e473510f81bf |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | I238.L646 / AD238.L730 | D239.L485 | I238 六列原签 dd9775183c0a |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | I238.L647 / AD238.L731 | D239.L486 | I238 六列原签 3cd5440a909b |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | I238.L648 / AD238.L732 | D239.L487 | I238 六列原签 bc11859062b2 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | I238.L649 / AD238.L733 | D239.L488 | I238 六列原签 20a3413d4855 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | I238.L650 / AD238.L734 | D239.L489 | I238 六列原签 daa38fdc937b |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | I238.L651 / AD238.L735 | D239.L490 | I238 六列原签 390c40656416 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | I238.L652 / AD238.L736 | D239.L491 | I238 六列原签 a51eeffd0495 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | I238.L653 / AD238.L737 | D239.L492 | I238 六列原签 44e20e1b5078 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | I238.L654 / AD238.L738 | D239.L493 | I238 六列原签 136141602f39 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | I238.L655 / AD238.L739 | D239.L494 | I238 六列原签 c0e069292e14 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | I238.L656 / AD238.L740 | D239.L495 | I238 六列原签 675fc819da61 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | I238.L657 / AD238.L741 | D239.L496 | I238 六列原签 385d8231ccb5 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | I238.L658 / AD238.L742 | D239.L497 | I238 六列原签 3fc7c5fb7e2b |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | I238.L659 / AD238.L743 | D239.L498 | I238 六列原签 cfc2175a20fb |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | I238.L660 / AD238.L744 | D239.L499 | I238 六列原签 4bc2a41d6213 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | I238.L661 / AD238.L745 | D239.L500 | I238 六列原签 d74a9d8ddd0e |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | I238.L662 / AD238.L746 | D239.L501 | I238 六列原签 c29229bff571 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | I238.L663 / AD238.L747 | D239.L502 | I238 六列原签 d0821e87552d |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | I238.L664 / AD238.L748 | D239.L503 | I238 六列原签 6ac40ae941d1 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | I238.L665 / AD238.L749 | D239.L504 | I238 六列原签 bb5b0f7a2beb |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | I238.L666 / AD238.L750 | D239.L505 | I238 六列原签 2a7e2da1b515 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | I238.L667 / AD238.L751 | D239.L506 | I238 六列原签 08100c282b54 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | I238.L668 / AD238.L752 | D239.L507 | I238 六列原签 9d27eeb28dd3 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | I238.L669 / AD238.L753 | D239.L508 | I238 六列原签 f6d0b9004ec1 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | I238.L670 / AD238.L754 | D239.L509 | I238 六列原签 62194b0f107e |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | I238.L671 / AD238.L755 | D239.L510 | I238 六列原签 b5d4f6f3bda3 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | I238.L672 / AD238.L756 | D239.L511 | I238 六列原签 62d44ca345af |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | I238.L673 / AD238.L757 | D239.L512 | I238 六列原签 7d65c9e88e23 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | I238.L674 / AD238.L758 | D239.L513 | I238 六列原签 6f8323d42add |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | I238.L675 / AD238.L759 | D239.L514 | I238 六列原签 acdd11be7415 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | I238.L676 / AD238.L760 | D239.L515 | I238 六列原签 c945a17d12fe |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | I238.L677 / AD238.L761 | D239.L516 | I238 六列原签 9abf734f2ae7 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | I238.L678 / AD238.L762 | D239.L517 | I238 六列原签 0ac701071262 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | I238.L679 / AD238.L763 | D239.L518 | I238 六列原签 1d1278ec8b87 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | I238.L680 / AD238.L764 | D239.L519 | I238 六列原签 b7c1f4088964 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | I238.L681 / AD238.L765 | D239.L520 | I238 六列原签 0f98fd515f00 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | I238.L682 / AD238.L766 | D239.L521 | I238 六列原签 4a2441dacee4 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | I238.L683 / AD238.L767 | D239.L522 | I238 六列原签 df3d7b514cd5 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | I238.L684 / AD238.L768 | D239.L523 | I238 六列原签 f68943a676ed |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | I238.L685 / AD238.L769 | D239.L524 | I238 六列原签 4b92a9915abb |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | I238.L686 / AD238.L770 | D239.L525 | I238 六列原签 76c4a99a1465 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | I238.L687 / AD238.L771 | D239.L526 | I238 六列原签 c3bba9d0ee52 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | I238.L688 / AD238.L772 | D239.L527 | I238 六列原签 63ca02d4b814 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | I238.L689 / AD238.L773 | D239.L528 | I238 六列原签 efd4acc937d2 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | I238.L690 / AD238.L774 | D239.L529 | I238 六列原签 d71ad908baea |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | I238.L691 / AD238.L775 | D239.L530 | I238 六列原签 02b05f11bfcb |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | I238.L692 / AD238.L776 | D239.L531 | I238 六列原签 134778e20625 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | I238.L693 / AD238.L777 | D239.L532 | I238 六列原签 831b39b18979 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | I238.L694 / AD238.L778 | D239.L533 | I238 六列原签 3e5692e61dc4 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | I238.L695 / AD238.L779 | D239.L534 | I238 六列原签 84b076d2796b |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | I238.L696 / AD238.L780 | D239.L535 | I238 六列原签 0cae0ebe36cf |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | I238.L697 / AD238.L781 | D239.L536 | I238 六列原签 3f30ff3fd2d9 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | I238.L698 / AD238.L782 | D239.L537 | I238 六列原签 ac39f63095d9 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | I238.L699 / AD238.L783 | D239.L538 | I238 六列原签 b478c4258323 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | I238.L700 / AD238.L784 | D239.L539 | I238 六列原签 297ec31ea953 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | I238.L701 / AD238.L785 | D239.L540 | I238 六列原签 93954cab2fba |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | I238.L702 / AD238.L786 | D239.L541 | I238 六列原签 bb33cb14f386 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | I238.L703 / AD238.L787 | D239.L542 | I238 六列原签 01373d70322c |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | I238.L704 / AD238.L788 | D239.L543 | I238 六列原签 4085d564b8b7 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | I238.L705 / AD238.L789 | D239.L544 | I238 六列原签 541dc41040d5 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | I238.L706 / AD238.L790 | D239.L545 | I238 六列原签 59ec8f28911f |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | I238.L707 / AD238.L791 | D239.L546 | I238 六列原签 70d9db25696b |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | I238.L708 / AD238.L792 | D239.L547 | I238 六列原签 9b68dab0fec9 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | I238.L709 / AD238.L793 | D239.L548 | I238 六列原签 0b0e9aa67bd6 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | I238.L710 / AD238.L794 | D239.L549 | I238 六列原签 76feabd0fced |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | I238.L711 / AD238.L795 | D239.L550 | I238 六列原签 a7853f256a67 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | I238.L712 / AD238.L796 | D239.L551 | I238 六列原签 6a472042a915 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | I238.L713 / AD238.L797 | D239.L552 | I238 六列原签 caced0b8881e |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | I238.L714 / AD238.L798 | D239.L553 | I238 六列原签 d7b07d5ff3ea |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | I238.L715 / AD238.L799 | D239.L554 | I238 六列原签 a7f4970722ba |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | I238.L716 / AD238.L800 | D239.L555 | I238 六列原签 10c2ac2cb821 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | I238.L717 / AD238.L801 | D239.L556 | I238 六列原签 43e9cd6cd91c |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | I238.L718 / AD238.L802 | D239.L557 | I238 六列原签 3b55a33c8c9d |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | I238.L719 / AD238.L803 | D239.L558 | I238 六列原签 36f5d39ea53f |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | I238.L720 / AD238.L804 | D239.L559 | I238 六列原签 f9699879636e |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | I238.L721 / AD238.L805 | D239.L560 | I238 六列原签 171eefd5b69d |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | I238.L722 / AD238.L806 | D239.L561 | I238 六列原签 518d4df77ed8 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | I238.L723 / AD238.L807 | D239.L562 | I238 六列原签 d90b21fedf14 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | I238.L724 / AD238.L808 | D239.L563 | I238 六列原签 9edc38355ac1 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | I238.L725 / AD238.L809 | D239.L564 | I238 六列原签 7ff2cb25fdd1 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | I238.L726 / AD238.L810 | D239.L565 | I238 六列原签 73e870b6f1d2 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | I238.L727 / AD238.L811 | D239.L566 | I238 六列原签 57611d63fa61 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | I238.L728 / AD238.L812 | D239.L567 | I238 六列原签 714411c03e2b |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | I238.L729 / AD238.L813 | D239.L568 | I238 六列原签 ed2110be6723 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | I238.L730 / AD238.L814 | D239.L569 | I238 六列原签 7b985e3a91c8 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | I238.L731 / AD238.L815 | D239.L570 | I238 六列原签 b739f41c5d34 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | I238.L732 / AD238.L816 | D239.L571 | I238 六列原签 57fbe4a9c6d5 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | I238.L733 / AD238.L817 | D239.L572 | I238 六列原签 dab13e5d3105 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | I238.L734 / AD238.L818 | D239.L573 | I238 六列原签 22369534a8d2 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | I238.L735 / AD238.L819 | D239.L574 | I238 六列原签 47d130a011cd |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | I238.L736 / AD238.L820 | D239.L575 | I238 六列原签 6ad7fcc94d9a |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | I238.L737 / AD238.L821 | D239.L576 | I238 六列原签 3ab54a1326d1 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | I238.L738 / AD238.L822 | D239.L577 | I238 六列原签 bee8b4eb0352 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | I238.L739 / AD238.L823 | D239.L578 | I238 六列原签 69aba3e6c3c4 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | I238.L740 / AD238.L824 | D239.L579 | I238 六列原签 e92991c65634 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | I238.L741 / AD238.L825 | D239.L580 | I238 六列原签 29dbaa7d52ea |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | I238.L742 / AD238.L826 | D239.L581 | I238 六列原签 3bdd1fefd738 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | I238.L743 / AD238.L827 | D239.L582 | I238 六列原签 4e04dbdaf35d |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | I238.L744 / AD238.L828 | D239.L583 | I238 六列原签 3a71309a1665 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | I238.L745 / AD238.L829 | D239.L584 | I238 六列原签 8270e2de15e4 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | I238.L746 / AD238.L830 | D239.L585 | I238 六列原签 3573a77fce98 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | I238.L747 / AD238.L831 | D239.L586 | I238 六列原签 c4baf7d4d1dd |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | I238.L748 / AD238.L832 | D239.L587 | I238 六列原签 c9ab3f8d3607 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | I238.L749 / AD238.L833 | D239.L588 | I238 六列原签 c583eaf9247e |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | I238.L750 / AD238.L834 | D239.L589 | I238 六列原签 56bcab257187 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | I238.L751 / AD238.L835 | D239.L590 | I238 六列原签 692283b8009b |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | I238.L752 / AD238.L836 | D239.L591 | I238 六列原签 b9377967ae16 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | I238.L753 / AD238.L837 | D239.L592 | I238 六列原签 2234a57692f8 |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | I238.L754 / AD238.L838 | D239.L593 | I238 六列原签 9ba2493de47c |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭 | I238.L755 / AD238.L839 | D239.L594 | I238 六列原签 ba45ba46946a |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证 | I238.L756 / AD238.L840 | D239.L595 | I238 六列原签 2bb1d4d377c8 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 维持已闭 | I238.L757 / AD238.L841 | D239.L596 | I238 六列原签 ee4d2173c6ee |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 维持已闭 | I238.L758 / AD238.L842 | D239.L597 | I238 六列原签 a090c6a9a943 |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证 | I238.L759 / AD238.L843 | D239.L598 | I238 六列原签 bfd8c1204663 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭 | 维持已闭 | I238.L760 / AD238.L844 | D239.L599 | I238 六列原签 eefa43ca4ab7 |
| MyOS2:234:U234-01 | 维持技术待证 | 维持技术待证 | I238.L761 / AD238.L845 | D239.L600 | I238 六列原签 d6cfd5a0850b |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持已闭 | 维持已闭 | I238.L762 / AD238.L846 | D239.L601 | I238 六列原签 f38062f95727 |
| MyOS2:235:U235-01 | 维持技术待证 | 维持技术待证 | I238.L763 / AD238.L847 | D239.L602 | I238 六列原签 c50d521b17cb |
| MyOS2:236:U236-01 | 维持技术待证 | 维持技术待证 | I238.L764 / AD238.L848 | D239.L603 | I238 六列原签 2c30dd078da2 |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 维持已闭 | 维持已闭 | I238.L765 / AD238.L849 | D239.L604 | I238 六列原签 a4eb2a5a654a |
| MyOS2:237:U237-01 | 维持技术待证 | 维持技术待证 | I238.L766 / AD238.L850 | D239.L605 | I238 六列原签 97107ae94982 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 维持已闭 | 本次签闭 | I238.L767 / AD238.L851 | D239.L606 | I238 六列原签 915b78b60e95 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 维持已闭 | 本次签闭 | I238.L768 / AD238.L852 | D239.L607 | I238 六列原签 dc498f19c041 |
| MyOS2:238:U238-01 | 维持技术待证 | 本批新增技术待证 | I238.L769 / AD238.L853 | D239.L608 | I238 六列原签 bce8f660a883 |
| MyOS2:239:U239-01 | 本批新增技术待证 | 作者具名首登 | FIRST239.L10 | D239.L880-900 | C309.L401、88 门 299 判据、两图三案 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01 | 本批新增开放文档 | 本席首次签退 | R239-01 原笔 2ad44456e4cf | A239/B239 各 L25、L83 | C309.L405 · 图头先列新编号 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02 | 本批新增开放文档 | 本席首次签退 | R239-02 原笔 d1877042545e | E239.L94、L105、L159–328 | C309.L152 · 缺槽级后签消费 |

D00-239 单独签 OPEN，上海 2026-12-26T22:44:57.831088+08:00。作者在 D239.L381 留空并待独审，前次 D00-238 已签 EMPTY。本批新增的开放文档为 R239-01、R239-02；其限定 ID 见末两行。作者冻结 131/0/89/220，独立审后 131/2/89/222。

## 本人实读、用量与末签

本席从本人私有读账起始，亲读 28 项，逐段收齐再在后次原生操作确认。共 13 段，末段读至共用全文 L572；原生序号 97 返回，102 独立确认，读账 SHA 21a0a5db4119。按固定包各自指定范围读取；16 项 MyOS 正式规范及共用 MA 1.1-r10.359 与接收配套、Mne 指定局部实读如下。

| 序 | 原件 | 版本 | 范围 · 含尾 SHA | 本人原生序号 |
| --- | --- | --- | --- | --- |
| 01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | cbee12f2797d | L1–610 · 199d80aca4e3 | 37,42,47 |
| 02 | agent-workspace/README.md | cbee12f2797d | L1–52 · 3eacc59b473a | 47,52 |
| 03 | agent-workspace/conventions.md | cbee12f2797d | L1–63 · 78cf52c177ed | 52 |
| 04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | cbee12f2797d | L1–117 · 3a38f239f4a8 | 52 |
| 05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | cbee12f2797d | L1–108 · 87611ad53e68 | 52 |
| 06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | cbee12f2797d | L1–41 · 9fbdaf9a174b | 52,57 |
| 07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | cbee12f2797d | L1–45 · 3c4665950f27 | 57 |
| 08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | cbee12f2797d | L1–79 · a60f26834a71 | 57 |
| 09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | cbee12f2797d | L1–68 · 4170527390d2 | 57 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | cbee12f2797d | L1–58 · e2f8e1ad062d | 57 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | cbee12f2797d | L1–65 · 256e51a561a5 | 57 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | cbee12f2797d | L1–68 · 94610f2cbccc | 57,62 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | cbee12f2797d | L1–140 · b48ecd092860 | 62 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | cbee12f2797d | L1–59 · 078c013e797e | 62 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | cbee12f2797d | L1–67 · 15df133f06ce | 62,67 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | cbee12f2797d | L1–122 · 5663f6a293fe | 67 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | L1–17 · 747381e11a89 | 67 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | L1–35 · d93ef66c34dc | 67,72 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | L1–33 · 2895ff5b585b | 72 |
| 20 | current/behavior-guidance-entry.md | b234c6c91a2e | L1–49 · b6f90a7ded46 | 72 |
| 21 | agent-guidance/model-registry.md | b234c6c91a2e | L1–94 · d028276fd654 | 72,77 |
| 22 | README.md | 273f02080353 | L1–44 · 6470d9888f7e | 77 |
| 23 | commands/receive-mnemosyne-handoff.md | 273f02080353 | L1–86 · 27c9c8ae49f3 | 77 |
| 24 | current/human-approved-spec.md | 273f02080353 | L186–205 · 2bdde7d5727a | 77 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | L445–595 · cac638b16b60 | 77,82 |
| 26 | 07-review-kit.tar.gz!README.md | 590e4eb16508 | L1–19 · 2022395d8ee4 | 82 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | L1–94 · 8a04c2610fe0 | 82 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md | 590e4eb16508 | L1–572 · c875594cc212 | 82,87,92,97 |

同轮发令三件各自从固定提交读完。AD238 已完整包含 I238.L1–823 的原笔。下列六段均为完整原生返回，截去的同轮预读未计入。

| 固定全文原窗 | 含尾 SHA | 本人序号 | UTC · 原生事件 SHA |
| --- | --- | --- | --- |
| C309.L1–204 | d0ce2a13c13e | 114 | 2026-12-26T14:28:39.666Z · 9f03bec9dfa9 |
| C309.L205–502 | 87fef555b710 | 119 | 2026-12-26T14:28:43.505Z · a6bb1765889e |
| AD238.L1–375 | 224ac27f9da7 | 124 | 2026-12-26T14:28:48.242Z · 3fbd8b602215 |
| AD238.L376–640 | b802cc499c5a | 129 | 2026-12-26T14:28:53.009Z · 8269dc2ca4e2 |
| AD238.L641–907 | 6b02efdb4098 | 134 | 2026-12-26T14:28:57.672Z · 40bccd675933 |
| K238.L1–187 | 4875dffded8e | 139 | 2026-12-26T14:29:01.729Z · 0b5d42a65bec |

作者 13 段与本人两套原生收据各自复验。作者 106 确认，实读 309、AD238、K238 后首次 G00。其 M 末签前 P13 原生 472、UTC 14:18:16.939、事件 33f06c113b62。本席实际签前 P13 取自本席原生序号 478，UTC 2026-12-26T14:42:28.721Z，事件 a58cf72ac161。按输入、缓存输入、缓存写入、输出、推理输出、总数依次为累计 8304128/7932384/0/31530/3459/8335658，最近 164238/162373/0/39/0/164277，可见最高单次输入 239748，窗口 258400。

独立审查签署　MYOS2-LEAD-002-CODEX-REVIEW-239　01a2b2bf-6693-7d20-8b71-b98ad239c7ac　gpt-6.2-astra / max　UNATTESTED　2026-12-26T22:44:57.831098+08:00（上海）。
