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
date: '2026-12-27'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/310-kernel-pcie-slot-indicators-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/evidence.md
open_questions:
- MyOS2:240:U240-01 和既有 89 个技术门按各自的原条件待证。新门须有 Owner 对指定构建、同次 PCIe 端口观察的授权、物理槽对应、三个原寄存器字及直接消费者。
- 完整本地 P9 与项目运行均为 NOT_RUN。
followup_id: CORE-KERNEL-PCIE-SLOT-INDICATORS-240
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b2eb-6e12-7411-99e1-63f165ffdbac
    canonical: MYOS2-LEAD-002-CODEX-EXEC-100
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b30a-e7cd-74e1-8e5f-76e5a24b9ced
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-240
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b31c-6857-7750-9283-c173a18a52a0
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-241
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-100
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-240
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-241
published_by: MYOS2-A-X17
reviewed_exec_short12: d061f4e639bd
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
author_P6: 19/19/0
independent_recheck_P6: 19/19/0
independent_report_sha256_short12: 7a5d4d0222fb
designed_contract_sha256_short12: 14b33925ad5c
D00: []
closed_items:
- R239-01
- R239-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第240批独立技术裁定与主线采纳

第 240 批 PCIe 插槽十二案通过限定源码验收。两图各 144/99/45/99，三案各 36/27/9/27，独审 P6 为 19/19/0。R239-01、R239-02 与 D00-239 分别签闭，D00-240 为空。作者冻结 131/2/90/223，审后 133/0/90/223。正式裁定 PASS_PENDING_LOCAL。

本席具名独审原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-100 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8096837921)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-240 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-241 提交[后继合同](../311-kernel-pcie-power-budget-records-contract.md)。

以下为独审原件，SHA-256 短12 为 `7a5d4d0222fb`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-SLOT-INDICATORS-240
batch: 240
record_type: independent_review_original
evidence_class: 阶段二固定源码、实发六件、历史原签及发表回读独立验收
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-240
reviewer_task_id: 01a2b30a-e7cd-74e1-8e5f-76e5a24b9ced
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-27T00:06:28.951981+08:00'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec: d061f4e639bd
exec_parent: 543c9318f48f
released_lead: 66a504e80238
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
closed_items:
- R239-01
- R239-02
open_items: []
D00: []
D00_239: CLOSED
D00_240: EMPTY
author_P6: 19/19/0
recheck_P6: 19/19/0
author_frozen:
- 131
- 2
- 90
- 223
after_review:
- 133
- 0
- 90
- 223
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- MyOS2:240:U240-01 和既有 89 个技术门按各自的原条件待证。新门须有 Owner 对指定构建、同次 PCIe 端口观察的授权、物理槽对应、三个原寄存器字及直接消费者。
- 完整本地 P9 与项目运行均为 NOT_RUN。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/310-kernel-pcie-slot-indicators-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-payload-read-request-sizes239-reviewed-pcie-slot-indicators240.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/access.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/evidence.md
---

# 第 240 批独立审查原件

第 240 批 PCIe 插槽十二案通过限定源码验收。两图各 144/99/45/99，三案各 36/27/9/27，独审 P6 为 19/19/0。R239-01、R239-02 与 D00-239 分别签闭，D00-240 为空。作者冻结 131/2/90/223，审后 133/0/90/223。正式裁定 PASS_PENDING_LOCAL。

技术裁定 PASS_BOUNDED_SOURCE_MODEL。题给能力起点和三个槽字足以解释物理槽号、指示灯控制编码、在位与变化位。完整设备观察仍待 MyOS2:240:U240-01 的新授权。Owner 在 X17 原生序号 4706、用户轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b 授权本窗 236–240，签前复核该轮以后用户后决为空。X17 为唯一协调与发表人。第 240 批同轮三件须由 X17 实际发表、回读和收尾后才到五批停点。第 241 批保持暂停。

## 两笔补证与集合签判

R239-01 签 CLOSED，上海 2026-12-27T00:06:28.951963+08:00。第 239 批作者曾在 A239、B239 各 L25 的图头提前列出 MyOS2:239:U239-01，两行含尾指纹 de09331fa20d、c5928b196c6e，两件原签各在 L83，上海 22:06:00.280840、22:06:00.315382。原生 263 返回已签图，380 返回 FIRST239 初登，初登时 22:13:13.491278，签窗 FIRST239.L20197–20206。D239.L880–900 冻结其有序 20 字段，L901 在 22:18:24.178728 末签。C309.L401 为原观察要求，L403、405、425 分别限定比较、首登及制作次序。RET239-1 首退 2ad44456e4cf 与定位补签 1e11f1863003 维持原字节，原笔物理第 175 行含尾 2f6505184d26，原生 ordinal 174、事件 3e94d89a7503。

本席重开 D240.L911–929 的补证和旧初发原根，将 88 门的 1148 个直属原值及 299 个判据逐一同 FIRST239 的原比较相核。旧两图各 144/96/48/96，V03/V06/V11 各图 36/25/11/25，72 个取样的实际原格、定义或箭头与有序坐标全部相合。FIRST239 的首 20 键与 D239 上述独立根同序同型同值，根摘要 e2678aee322b。本批初签 A、B 全字节均无新门编号，两图分别署时 23:22:03.221884、23:22:03.227415，另次回读在 23:22:06.653306。89 门实比及两图取样后，FIRST240 在 23:24:36.764624 首次具名登记。旧偏差、前后两轮独立的时序以及本轮规范性动作均可从原签重开。

R239-02 签 CLOSED，上海 2026-12-27T00:06:28.951975+08:00。旧 E239.L94 的每槽有 definition、window、claim、symbol、contract、link 六键，L28–59 的目录欠 T239；L93、L105 分别承载图样本和 P6。旧 T239.L52 实载十九个用途，T239.L58、E239.L107 的原署时分别为 22:18:24.314626、22:18:24.492886。原首退 d1877042545e，补签 fba6d5be8cff；107 是发令预读，旧独审 201、236 返回 E 实证，274 返回十九槽独核。D240.L930–949 含各槽从已签 E 的六键、物理原块到已签 T 的实际同号键、签名及 A/B 实用位置。E240 的旧槽索引逐项重开 D240.L948。旧十九引文全部逐字核同，Q19 只用于 DEV.L500–709 内 L529 的三位软件成员，对两图消费数均为 0。新 E 已逐槽接到签在先的 T240，每条的有类型值、实物行尾摘要、图实际位置及用途均可复取。两代槽级实证见下表。

D00-239 单独签 CLOSED，上海 2026-12-27T00:06:28.951977+08:00。I239.L755、L805 是原 OPEN 集合与独审末签；D240.L408–409、L909 保留原两成员，现已分别签闭。D00-240 单独签 EMPTY，上海 2026-12-27T00:06:28.951979+08:00。D240.L407、410 为作者空集合和待审状态，本次独审未发现新的开放文档项。集合均单计。

## 实发六件与原生时序

执行提交 d061f4e639bd 的唯一父为 543c9318f48f。旧执行树 2764 项逐件同 mode、type、对象，新增六个常规文件，实发 1604843 字节，新树 2770 项。lead 66a504e80238、time a039d9803ade、direct master 265f8a5a04cd 与各自完整分支的 commit 身份相符。X17 与作者的活动 Contents、固定 Contents、API Blob 均逐字等于执行提交和作者冻结件。作者 MYOS2-LEAD-002-CODEX-EXEC-100，01a2b2eb-6e12-7411-99e1-63f165ffdbac，gpt-6.2-sol / max，UNATTESTED。X17 的执行 G04 于上海 23:43:50，作者另次 G04 于 23:48:07，具名停笔 2026-12-26T23:48:50.186346+08:00。[PR17 唯一正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8096837921)

| 件 | 原文件 | 固定 Blob · 含尾 SHA | 字节/LF/CR/TAB | 原署时（上海） | 本件来源/原窗/有类型引用 |
| --- | --- | --- | --- | --- | --- |
| A | facts-and-boundaries.yaml | 9e1a4c9d7a9c · 215c1b4f10ee | 78725/240/0/0 | 23:22:03.221884 | 2/57/0 |
| B | kernel-pcie-slot-indicators-paths.dot | d379ad25f384 · 6f4be2f5e7a0 | 105881/270/0/0 | 23:22:03.227415 | 2/57/0 |
| D | deferred-findings.yaml | 647877a061ad · 4b6ade1640fd | 1037178/971/0/0 | 23:35:11.188216 | 182/9225/3033 |
| T | kernel-pcie-slot-indicators.md | 4fe1a1b10a8a · cd3b3b57430d | 109863/203/0/0 | 23:35:29.173299 | 11/229/190 |
| E | evidence.md | 76274f752cb1 · 1e26b564af40 | 172997/318/0/44 | 23:35:33.910213 | 33/382/441 |
| M | MANIFEST.md | 874f031084dd · c6b6a26795fd | 100199/279/0/0 | 23:35:40.329418 | 57/215/169 |

M 按冻结实物回核五个先签件的 Blob、字节、含尾指纹、签署者及时间。本席另核六件与 FIRST240 的 234 个来源别名、每件实际登记的所有物理行窗及合并后 2842 个有类型定位。按原序紧凑 JSON 校验有类型值，并按原行含尾校验物理窗。FIRST240 的来源/行窗/有类型引用为 74/1170/528。

| 原生操作 | 上海时间 | 原件 SHA | 作者序号 · 原生事件 SHA |
| --- | --- | --- | --- |
| A | 2026-12-26T23:22:03.221884+08:00 | 215c1b4f10ee | 283 · 19409ef0fedc |
| B | 2026-12-26T23:22:03.227415+08:00 | 6f4be2f5e7a0 | 283 · 19409ef0fedc |
| 图后独立回读 | 2026-12-26T23:22:06.653306+08:00 | e7c1ffe4e4f5 | 288 · 41d890a44272 |
| 首次技术观察门 | 2026-12-26T23:24:36.764624+08:00 | d1ed6f76cd45 | 320 · a51f74b8c386 |

作者本人首次 G00 在上海 23:19:26，原生 267。G00 六目标未建，发表锁空闲，先前作者已停笔。PR16 从开始至两次 G04 依次为 77 个 issue 评论、0 行评、1 评审；PR17 由 481/0/30 到 482/0/30，评论最后两页由 81/0 到 82/0。正文、原评论四字段、正负标记、独立 direct 评论和空末页均回开；原正负 813/2523，发表后 814/2522，逐一定位的 direct 评论由 220 到 221。

## 十二案、十二边与后签消费

题给的传统 PCIe 0x10 能力始于 0x60，已确认 Slot Implemented。三寄存器分别为 0x74（S/u32）、0x78（C/u16）、0x7a（Z/u16），三字有无独立。A 以位掩码和移位计算，B 从同一题给整数用商、余数和各自的具名表另算。V02 无控制字而电源能力为假，E09 只取存在位便得 ABSENT。V08 两灯控制名 OFF，槽号 8191，PDS/PDC 均真。V09 槽号 0 有值，注意灯能力为真且原控制码为 0，E08 取存在位和原码得 UNNAMED_ZERO。REG.L614–616 的电源控制器另有定义。PDS/PDC 的一次给定值只支持原位与变化标志的四类组合。

| 案 | S/C/Z | 槽号/两能力 | 两码/两名 | 双显示 | PDS/PDC/组合 | 格/实/缺/取 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | ∅ / ∅ / ∅ | ∅/∅/∅ | ∅/∅/∅/∅ | ∅/∅ | ∅/∅/∅ | 12/0/12/0 |
| V02 | 0x00080008 / ∅ / ∅ | 1/T/F | ∅/∅/∅/∅ | ∅/ABSENT | ∅/∅/∅ | 12/4/8/4 |
| V03 | ∅ / 0x0280 / 0x0040 | ∅/∅/∅ | 2/2/BLINK/BLINK | ∅/∅ | T/F/PRESENT_CHANGE_CLEAR | 12/7/5/7 |
| V04 | 0x00000000 / 0x0000 / 0x0000 | 0/F/F | 0/0/∅/∅ | ABSENT/ABSENT | F/F/CLEAR_CHANGE_CLEAR | 12/10/2/10 |
| V05 | 0x00080008 / 0x0340 / 0x0008 | 1/T/F | 1/3/ON/OFF | ON/ABSENT | F/T/CLEAR_CHANGE_SET | 12/12/0/12 |
| V06 | 0x00100010 / 0x0180 / 0x0048 | 2/F/T | 2/1/BLINK/ON | ABSENT/ON | T/T/PRESENT_CHANGE_SET | 12/12/0/12 |
| V07 | 0x00180018 / 0x02c0 / 0x0040 | 3/T/T | 3/2/OFF/BLINK | OFF/BLINK | T/F/PRESENT_CHANGE_CLEAR | 12/12/0/12 |
| V08 | 0xffffffff / 0xffff / 0xffff | 8191/T/T | 3/3/OFF/OFF | OFF/OFF | T/T/PRESENT_CHANGE_SET | 12/12/0/12 |
| V09 | 0x00000018 / 0x0200 / 0x0000 | 0/T/T | 0/2/∅/BLINK | UNNAMED_ZERO/BLINK | F/F/CLEAR_CHANGE_CLEAR | 12/11/1/11 |
| V10 | 0x01280018 / 0x0080 / ∅ | 37/T/T | 2/0/BLINK/∅ | BLINK/UNNAMED_ZERO | ∅/∅/∅ | 12/8/4/8 |
| V11 | 0x00200000 / ∅ / 0x0008 | 4/F/F | ∅/∅/∅/∅ | ABSENT/ABSENT | F/T/CLEAR_CHANGE_SET | 12/8/4/8 |
| V12 | ∅ / ∅ / 0x0000 | ∅/∅/∅ | ∅/∅/∅/∅ | ∅/∅ | F/F/CLEAR_CHANGE_CLEAR | 12/3/9/3 |

| 边 | A 源→终点 | B 源→终点 | 全量格/实/缺/取 | 样本格/实/缺/取 |
| --- | --- | --- | --- | --- |
| E01 | s → slot | cap32 → physical_number | 12/9/3/9 | 3/3/0/3 |
| E02 | s → has_a | cap32 → attention_exists | 12/9/3/9 | 3/3/0/3 |
| E03 | s → has_p | cap32 → power_exists | 12/9/3/9 | 3/3/0/3 |
| E04 | c → ac | control16 → attention_code | 12/8/4/8 | 3/2/1/2 |
| E05 | c → pc | control16 → power_code | 12/8/4/8 | 3/2/1/2 |
| E06 | ac → an | attention_code → attention_name | 12/6/6/6 | 3/1/2/1 |
| E07 | pc → pn | power_code → power_name | 12/6/6/6 | 3/2/1/2 |
| E08 | has_a,ac,an → ad | attention_exists,attention_code,attention_name → attention_report | 12/8/4/8 | 3/2/1/2 |
| E09 | has_p,pc,pn → pd | power_exists,power_code,power_name → power_report | 12/9/3/9 | 3/3/0/3 |
| E10 | z → current | status16 → presence_level | 12/9/3/9 | 3/2/1/2 |
| E11 | z → changed | status16 → presence_changed | 12/9/3/9 | 3/2/1/2 |
| E12 | current,changed → pair | presence_level,presence_changed → presence_pair | 12/9/3/9 | 3/2/1/2 |

两图各 144 格的候选、来源边、数据类型、存在性、守卫检查次序、实际消费、输出坐标、空因和次数均逐项相符。DOT 的实际箭头和 ordered_nodes 可分别由原文复取。FIRST240、D240、T240、E240、M240 各自按本件的样本键重开 72 格，共 360 次；每件重算原图的全量、逐案、逐边与样本各层汇总。A 的原格键为 /cells/案/边，B 的原属性为 边/case_案。下表的 ∅ 表示缺席，T/F 分别为真/假。

| 图/案/边 | 有序候选 | 实际消费 | 守卫分支 | 输出坐标/型/值 | 空因/次数 | 原格 · 结构 | 原值 SHA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A/V02/E01 | s=524296 | V02/s | VALUE | V02/slot/u13/1 | — / 1 | A240.L99 · A240.L41 | b62618ffee77 |
| A/V02/E02 | s=524296 | V02/s | VALUE | V02/has_a/bool/T | — / 1 | A240.L100 · A240.L42 | 2c957178b7a6 |
| A/V02/E03 | s=524296 | V02/s | VALUE | V02/has_p/bool/F | — / 1 | A240.L101 · A240.L43 | 9af290b187ee |
| A/V02/E04 | c=∅ | ∅ | MISSING_INPUT | V02/ac/u2/∅ | MISSING_SLOT_CONTROL / 0 | A240.L102 · A240.L44 | 49240b212382 |
| A/V02/E05 | c=∅ | ∅ | MISSING_INPUT | V02/pc/u2/∅ | MISSING_SLOT_CONTROL / 0 | A240.L103 · A240.L45 | b389d1ca2995 |
| A/V02/E06 | ac=∅ | ∅ | MISSING_INPUT | V02/an/enum/∅ | MISSING_SLOT_CONTROL / 0 | A240.L104 · A240.L46 | 9cfcb65846cc |
| A/V02/E07 | pc=∅ | ∅ | MISSING_INPUT | V02/pn/enum/∅ | MISSING_SLOT_CONTROL / 0 | A240.L105 · A240.L47 | 08ac4195ac1b |
| A/V02/E08 | has_a=T,ac=∅,an=∅ | ∅ | MISSING_CONTROL_WORD | V02/ad/enum/∅ | MISSING_SLOT_CONTROL / 0 | A240.L106 · A240.L48 | 70557320b760 |
| A/V02/E09 | has_p=F,pc=∅,pn=∅ | V02/has_p | ABSENT | V02/pd/enum/ABSENT | — / 1 | A240.L107 · A240.L49 | a18e0d2db027 |
| A/V02/E10 | z=∅ | ∅ | MISSING_INPUT | V02/current/bool/∅ | MISSING_SLOT_STATUS / 0 | A240.L108 · A240.L50 | 6382a36b2f93 |
| A/V02/E11 | z=∅ | ∅ | MISSING_INPUT | V02/changed/bool/∅ | MISSING_SLOT_STATUS / 0 | A240.L109 · A240.L51 | 52c0d5f5a602 |
| A/V02/E12 | current=∅,changed=∅ | ∅ | MISSING_INPUT | V02/pair/enum/∅ | MISSING_SLOT_STATUS / 0 | A240.L110 · A240.L52 | 27f4f749db93 |
| A/V08/E01 | s=4294967295 | V08/s | VALUE | V08/slot/u13/8191 | — / 1 | A240.L177 · A240.L41 | 958ff12feb1a |
| A/V08/E02 | s=4294967295 | V08/s | VALUE | V08/has_a/bool/T | — / 1 | A240.L178 · A240.L42 | 429709bb943c |
| A/V08/E03 | s=4294967295 | V08/s | VALUE | V08/has_p/bool/T | — / 1 | A240.L179 · A240.L43 | a4d15f06e190 |
| A/V08/E04 | c=65535 | V08/c | VALUE | V08/ac/u2/3 | — / 1 | A240.L180 · A240.L44 | ac0dd93a8ee5 |
| A/V08/E05 | c=65535 | V08/c | VALUE | V08/pc/u2/3 | — / 1 | A240.L181 · A240.L45 | a33abb2337c9 |
| A/V08/E06 | ac=3 | V08/ac | VALUE | V08/an/enum/OFF | — / 1 | A240.L182 · A240.L46 | 68a31ad5c07f |
| A/V08/E07 | pc=3 | V08/pc | VALUE | V08/pn/enum/OFF | — / 1 | A240.L183 · A240.L47 | 4d4c492a92ac |
| A/V08/E08 | has_a=T,ac=3,an=OFF | V08/has_a,V08/ac,V08/an | NAMED | V08/ad/enum/OFF | — / 1 | A240.L184 · A240.L48 | 88e74fe5d6f6 |
| A/V08/E09 | has_p=T,pc=3,pn=OFF | V08/has_p,V08/pc,V08/pn | NAMED | V08/pd/enum/OFF | — / 1 | A240.L185 · A240.L49 | 960f69a7e417 |
| A/V08/E10 | z=65535 | V08/z | VALUE | V08/current/bool/T | — / 1 | A240.L186 · A240.L50 | 163f5c5bb543 |
| A/V08/E11 | z=65535 | V08/z | VALUE | V08/changed/bool/T | — / 1 | A240.L187 · A240.L51 | e2adef594294 |
| A/V08/E12 | current=T,changed=T | V08/current,V08/changed | VALUE | V08/pair/enum/PRESENT_CHANGE_SET | — / 1 | A240.L188 · A240.L52 | e71c63c164e5 |
| A/V09/E01 | s=24 | V09/s | VALUE | V09/slot/u13/0 | — / 1 | A240.L190 · A240.L41 | 5b885ce2c2fc |
| A/V09/E02 | s=24 | V09/s | VALUE | V09/has_a/bool/T | — / 1 | A240.L191 · A240.L42 | 0b2b32ada1c2 |
| A/V09/E03 | s=24 | V09/s | VALUE | V09/has_p/bool/T | — / 1 | A240.L192 · A240.L43 | 56df71e2d2a3 |
| A/V09/E04 | c=512 | V09/c | VALUE | V09/ac/u2/0 | — / 1 | A240.L193 · A240.L44 | c210dd3c1854 |
| A/V09/E05 | c=512 | V09/c | VALUE | V09/pc/u2/2 | — / 1 | A240.L194 · A240.L45 | 1f014c4ae4e2 |
| A/V09/E06 | ac=0 | ∅ | UNNAMED_ZERO | V09/an/enum/∅ | ZERO_HAS_NO_INDICATOR_NAME / 0 | A240.L195 · A240.L46 | 7e300e60c6a4 |
| A/V09/E07 | pc=2 | V09/pc | VALUE | V09/pn/enum/BLINK | — / 1 | A240.L196 · A240.L47 | bffa5ccf26e5 |
| A/V09/E08 | has_a=T,ac=0,an=∅ | V09/has_a,V09/ac | UNNAMED_ZERO | V09/ad/enum/UNNAMED_ZERO | — / 1 | A240.L197 · A240.L48 | 88ba84e944f1 |
| A/V09/E09 | has_p=T,pc=2,pn=BLINK | V09/has_p,V09/pc,V09/pn | NAMED | V09/pd/enum/BLINK | — / 1 | A240.L198 · A240.L49 | a7e1adfee0af |
| A/V09/E10 | z=0 | V09/z | VALUE | V09/current/bool/F | — / 1 | A240.L199 · A240.L50 | 9d7e299eca87 |
| A/V09/E11 | z=0 | V09/z | VALUE | V09/changed/bool/F | — / 1 | A240.L200 · A240.L51 | ce296909765c |
| A/V09/E12 | current=F,changed=F | V09/current,V09/changed | VALUE | V09/pair/enum/CLEAR_CHANGE_CLEAR | — / 1 | A240.L201 · A240.L52 | 2fd04ad5ccc7 |
| B/V02/E01 | cap32=524296 | V02/cap32 | VALUE | V02/physical_number/u13/1 | — / 1 | B240.L104 · B240.L102 | 8882f1dd0343 |
| B/V02/E02 | cap32=524296 | V02/cap32 | VALUE | V02/attention_exists/bool/T | — / 1 | B240.L118 · B240.L116 | 720004d195d7 |
| B/V02/E03 | cap32=524296 | V02/cap32 | VALUE | V02/power_exists/bool/F | — / 1 | B240.L132 · B240.L130 | fe8573867723 |
| B/V02/E04 | control16=∅ | ∅ | MISSING_INPUT | V02/attention_code/u2/∅ | MISSING_SLOT_CONTROL / 0 | B240.L146 · B240.L144 | f9b852fb4098 |
| B/V02/E05 | control16=∅ | ∅ | MISSING_INPUT | V02/power_code/u2/∅ | MISSING_SLOT_CONTROL / 0 | B240.L160 · B240.L158 | c01c392efb2f |
| B/V02/E06 | attention_code=∅ | ∅ | MISSING_INPUT | V02/attention_name/enum/∅ | MISSING_SLOT_CONTROL / 0 | B240.L174 · B240.L172 | 67cc43d355ec |
| B/V02/E07 | power_code=∅ | ∅ | MISSING_INPUT | V02/power_name/enum/∅ | MISSING_SLOT_CONTROL / 0 | B240.L188 · B240.L186 | 2b4a1a0ffe1c |
| B/V02/E08 | attention_exists=T,attention_code=∅,attention_name=∅ | ∅ | MISSING_CONTROL_WORD | V02/attention_report/enum/∅ | MISSING_SLOT_CONTROL / 0 | B240.L202 · B240.L200 | 298f69d620e7 |
| B/V02/E09 | power_exists=F,power_code=∅,power_name=∅ | V02/power_exists | ABSENT | V02/power_report/enum/ABSENT | — / 1 | B240.L216 · B240.L214 | f3953ae84b1a |
| B/V02/E10 | status16=∅ | ∅ | MISSING_INPUT | V02/presence_level/bool/∅ | MISSING_SLOT_STATUS / 0 | B240.L230 · B240.L228 | 51ab6a9ce50f |
| B/V02/E11 | status16=∅ | ∅ | MISSING_INPUT | V02/presence_changed/bool/∅ | MISSING_SLOT_STATUS / 0 | B240.L244 · B240.L242 | fff4100f63b9 |
| B/V02/E12 | presence_level=∅,presence_changed=∅ | ∅ | MISSING_INPUT | V02/presence_pair/enum/∅ | MISSING_SLOT_STATUS / 0 | B240.L258 · B240.L256 | 730041beb8a5 |
| B/V08/E01 | cap32=4294967295 | V08/cap32 | VALUE | V08/physical_number/u13/8191 | — / 1 | B240.L110 · B240.L102 | f29cf0e82cf0 |
| B/V08/E02 | cap32=4294967295 | V08/cap32 | VALUE | V08/attention_exists/bool/T | — / 1 | B240.L124 · B240.L116 | fbfb900c7c3b |
| B/V08/E03 | cap32=4294967295 | V08/cap32 | VALUE | V08/power_exists/bool/T | — / 1 | B240.L138 · B240.L130 | 24079d40bfae |
| B/V08/E04 | control16=65535 | V08/control16 | VALUE | V08/attention_code/u2/3 | — / 1 | B240.L152 · B240.L144 | bf701a946293 |
| B/V08/E05 | control16=65535 | V08/control16 | VALUE | V08/power_code/u2/3 | — / 1 | B240.L166 · B240.L158 | fe3a2a33b6c5 |
| B/V08/E06 | attention_code=3 | V08/attention_code | VALUE | V08/attention_name/enum/OFF | — / 1 | B240.L180 · B240.L172 | 89bc3db50e3e |
| B/V08/E07 | power_code=3 | V08/power_code | VALUE | V08/power_name/enum/OFF | — / 1 | B240.L194 · B240.L186 | 55e770235530 |
| B/V08/E08 | attention_exists=T,attention_code=3,attention_name=OFF | V08/attention_exists,V08/attention_code,V08/attention_name | NAMED | V08/attention_report/enum/OFF | — / 1 | B240.L208 · B240.L200 | 46849ee31c2d |
| B/V08/E09 | power_exists=T,power_code=3,power_name=OFF | V08/power_exists,V08/power_code,V08/power_name | NAMED | V08/power_report/enum/OFF | — / 1 | B240.L222 · B240.L214 | 854addd1ad3c |
| B/V08/E10 | status16=65535 | V08/status16 | VALUE | V08/presence_level/bool/T | — / 1 | B240.L236 · B240.L228 | b44341dfe475 |
| B/V08/E11 | status16=65535 | V08/status16 | VALUE | V08/presence_changed/bool/T | — / 1 | B240.L250 · B240.L242 | 5c69b8830b5e |
| B/V08/E12 | presence_level=T,presence_changed=T | V08/presence_level,V08/presence_changed | VALUE | V08/presence_pair/enum/PRESENT_CHANGE_SET | — / 1 | B240.L264 · B240.L256 | ca5cbfc449ef |
| B/V09/E01 | cap32=24 | V09/cap32 | VALUE | V09/physical_number/u13/0 | — / 1 | B240.L111 · B240.L102 | 00c451fa1f74 |
| B/V09/E02 | cap32=24 | V09/cap32 | VALUE | V09/attention_exists/bool/T | — / 1 | B240.L125 · B240.L116 | ad3dfc9a5221 |
| B/V09/E03 | cap32=24 | V09/cap32 | VALUE | V09/power_exists/bool/T | — / 1 | B240.L139 · B240.L130 | 9df0344073e6 |
| B/V09/E04 | control16=512 | V09/control16 | VALUE | V09/attention_code/u2/0 | — / 1 | B240.L153 · B240.L144 | 3d4670c738da |
| B/V09/E05 | control16=512 | V09/control16 | VALUE | V09/power_code/u2/2 | — / 1 | B240.L167 · B240.L158 | 770b7435e12c |
| B/V09/E06 | attention_code=0 | ∅ | UNNAMED_ZERO | V09/attention_name/enum/∅ | ZERO_HAS_NO_INDICATOR_NAME / 0 | B240.L181 · B240.L172 | 1c0f3499f28c |
| B/V09/E07 | power_code=2 | V09/power_code | VALUE | V09/power_name/enum/BLINK | — / 1 | B240.L195 · B240.L186 | 09a4a1e72bca |
| B/V09/E08 | attention_exists=T,attention_code=0,attention_name=∅ | V09/attention_exists,V09/attention_code | UNNAMED_ZERO | V09/attention_report/enum/UNNAMED_ZERO | — / 1 | B240.L209 · B240.L200 | 1dd2104e1a26 |
| B/V09/E09 | power_exists=T,power_code=2,power_name=BLINK | V09/power_exists,V09/power_code,V09/power_name | NAMED | V09/power_report/enum/BLINK | — / 1 | B240.L223 · B240.L214 | 9273da5b46cc |
| B/V09/E10 | status16=0 | V09/status16 | VALUE | V09/presence_level/bool/F | — / 1 | B240.L237 · B240.L228 | 94720ef928d4 |
| B/V09/E11 | status16=0 | V09/status16 | VALUE | V09/presence_changed/bool/F | — / 1 | B240.L251 · B240.L242 | ca7edf7de6ad |
| B/V09/E12 | presence_level=F,presence_changed=F | V09/presence_level,V09/presence_changed | VALUE | V09/presence_pair/enum/CLEAR_CHANGE_CLEAR | — / 1 | B240.L265 · B240.L256 | 069143329c7a |

## 十九项引文、旧槽补证与分支

新槽的 E240.L98 按 /consumption_index/quotes/Qxx 取证，T240.L55 的 /consumption_index/technical_source_windows/Qxx 为实际先签用途，T240.L62 是原签。表中的旧 E239.L94 和 T239.L52 也各用同号 Q 键；Q19 的旧定义为结构声明。当批及旧批的每份引文均重新打开源文件、定义和引文块，下面每行的两次核对均通过。A/B 的主用及后续边在各自原图中另核，E 到 T 的实物行尾 SHA 为 0e69399d1591。

| 槽 | 本题宏及源码位置 · 原行 SHA | 本题 E 标签/引文 | T 用途值 SHA · 图主用/后续 | 旧槽及源码位置 · 原行 SHA | 旧 E 标签/引文 | 旧 T 用途值 SHA · 图数 |
| --- | --- | --- | --- | --- | --- | --- |
| Q01 | PCI_CAP_ID_EXP REG.L225 · 95506c036354 | E240.L130 / E240.L132 | 1ead6b4d8179 · capability_id / — | PCI_CAP_ID_EXP REG.L225 · 95506c036354 | E239.L163 / E239.L165 | cdf0a3bc7d16 · 2 |
| Q02 | PCI_EXP_FLAGS_SLOT REG.L485 · d64a7f906a8a | E240.L139 / E240.L141 | 194fca8bb206 · slot_implemented_mask / — | PCI_EXP_DEVCAP REG.L487 · 70886ad0fea8 | E239.L172 / E239.L174 | 3d991f642469 · 2 |
| Q03 | PCI_EXP_SLTCAP REG.L585 · e65790409d52 | E240.L148 / E240.L150 | a7236e47ad0e · S / — | PCI_EXP_DEVCAP_PAYLOAD REG.L488 · fa7c333e08fc | E239.L181 / E239.L183 | 368629d2c42a · 2 |
| Q04 | PCI_EXP_SLTCAP_AIP REG.L589 · 907f52082b3a | E240.L157 / E240.L159 | 965f4ce53818 · E02 / E08 | PCI_EXP_DEVCTL REG.L500 · 2557c863e66f | E239.L190 / E239.L192 | c7c703f1f060 · 2 |
| Q05 | PCI_EXP_SLTCAP_PIP REG.L590 · fc0be9183ff1 | E240.L166 / E240.L168 | ed062796cb34 · E03 / E09 | PCI_EXP_DEVCTL_PAYLOAD REG.L506 · debcb79dfa2a | E239.L199 / E239.L201 | 5d9283e1e07f · 2 |
| Q06 | PCI_EXP_SLTCAP_PSN REG.L597 · 74ce95560abf | E240.L175 / E240.L177 | 2d182277aa5e · E01 / — | PCI_EXP_DEVCTL_PAYLOAD_128B REG.L507 · 6f2869ed766e | E239.L208 / E239.L210 | 7a62d3426bb4 · 2 |
| Q07 | PCI_EXP_SLTCTL REG.L598 · 15f7f92256aa | E240.L184 / E240.L186 | e3d25bee4839 · C / — | PCI_EXP_DEVCTL_PAYLOAD_256B REG.L508 · 14529c473e9c | E239.L217 / E239.L219 | 7d6b46b9e694 · 2 |
| Q08 | PCI_EXP_SLTCTL_AIC REG.L605 · 221a6c4e2a0d | E240.L193 / E240.L195 | f763f52c04c0 · E04 / E08 | PCI_EXP_DEVCTL_PAYLOAD_512B REG.L509 · b4f00b6197cf | E239.L226 / E239.L228 | 34f28210b7dc · 2 |
| Q09 | PCI_EXP_SLTCTL_ATTN_IND_SHIFT REG.L606 · a05a7f861e7a | E240.L202 / E240.L204 | 561ea10a0652 · E04 / E08 | PCI_EXP_DEVCTL_PAYLOAD_1024B REG.L510 · 4f3aba1bbc26 | E239.L235 / E239.L237 | 95d447956ee4 · 2 |
| Q10 | PCI_EXP_SLTCTL_ATTN_IND_ON REG.L607 · 554a2a2fe40a | E240.L211 / E240.L213 | aad951fce30b · E06 / E08 | PCI_EXP_DEVCTL_PAYLOAD_2048B REG.L511 · dd4b86a3591f | E239.L244 / E239.L246 | d6a8780a8ae6 · 2 |
| Q11 | PCI_EXP_SLTCTL_ATTN_IND_BLINK REG.L608 · 8c9a93b0085b | E240.L220 / E240.L222 | 343c4ae70087 · E06 / E08 | PCI_EXP_DEVCTL_PAYLOAD_4096B REG.L512 · 1ba30de38d2a | E239.L253 / E239.L255 | 7d33b69d652e · 2 |
| Q12 | PCI_EXP_SLTCTL_ATTN_IND_OFF REG.L609 · 5658e59f7254 | E240.L229 / E240.L231 | b04bff4af151 · E06 / E08 | PCI_EXP_DEVCTL_READRQ REG.L517 · 8e60aabdc57a | E239.L262 / E239.L264 | 55aec5bdad05 · 2 |
| Q13 | PCI_EXP_SLTCTL_PIC REG.L610 · acb4116232f0 | E240.L238 / E240.L240 | d82cb614919d · E05 / E09 | PCI_EXP_DEVCTL_READRQ_128B REG.L518 · 36e8fbf700ee | E239.L271 / E239.L273 | 200651ed6eb1 · 2 |
| Q14 | PCI_EXP_SLTCTL_PWR_IND_ON REG.L611 · c46b0b91dc4b | E240.L247 / E240.L249 | 2bdf68d901f9 · E07 / E09 | PCI_EXP_DEVCTL_READRQ_256B REG.L519 · f60ef3058fa6 | E239.L280 / E239.L282 | c7ff90e3bef1 · 2 |
| Q15 | PCI_EXP_SLTCTL_PWR_IND_BLINK REG.L612 · b3441aa3b75b | E240.L256 / E240.L258 | 6b9d5ae3becd · E07 / E09 | PCI_EXP_DEVCTL_READRQ_512B REG.L520 · a312a40cc374 | E239.L289 / E239.L291 | cef3b1f47596 · 2 |
| Q16 | PCI_EXP_SLTCTL_PWR_IND_OFF REG.L613 · d16ed84bf756 | E240.L265 / E240.L267 | 1a9fc8bf49bc · E07 / E09 | PCI_EXP_DEVCTL_READRQ_1024B REG.L521 · 57860a6f51b1 | E239.L298 / E239.L300 | ed527503ffef · 2 |
| Q17 | PCI_EXP_SLTSTA REG.L621 · a604f07e6a2f | E240.L274 / E240.L276 | 46657d9c0562 · Z / — | PCI_EXP_DEVCTL_READRQ_2048B REG.L522 · 48333a29cb0e | E239.L307 / E239.L309 | 970ee23ebf5d · 2 |
| Q18 | PCI_EXP_SLTSTA_PDC REG.L625 · 7e93e6127876 | E240.L283 / E240.L285 | 6be403bddb10 · E11 / E12 | PCI_EXP_DEVCTL_READRQ_4096B REG.L523 · 993a7d777d08 | E239.L316 / E239.L318 | 89eead70df95 · 2 |
| Q19 | PCI_EXP_SLTSTA_PDS REG.L628 · 440397b14f1f | E240.L292 / E240.L294 | 98076dba2cc3 · E10 / E12 | pci_dev DEV.L529 · 6289f84c54b5 | E239.L325 / E239.L327 | f2cfce6c66f0 · 0 |

time、direct master、历史 master 三版分别是 a039d9803ade、265f8a5a04cd、e8e60cd19540；REG 各同 Blob c94ea649681d，ACC 各同 Blob 155667b09528。逐版在 mykernel 按完整词重新检索 14 个字段词，每版有 14 行宏定义和 ACC.L442、470 两个带注释符的 PDS 拼写，合计 48 个位置。旧 lead cbee12f2797d 与旧 exec 543c9318f48f 的 agent-workspace 同词各 0 命中。

| 完整词 | time 原窗 | direct master 原窗 | 历史 master 原窗 | 行 SHA · 用途 |
| --- | --- | --- | --- | --- |
| PCI_EXP_SLTSTA_PDS | ACC.L442 | ACC_direct_master.L442 | ACC_historical_master.L442 | 91c409b19e6f · 注释中的拼写 |
| PCI_EXP_SLTSTA_PDS | ACC.L470 | ACC_direct_master.L470 | ACC_historical_master.L470 | 91c409b19e6f · 注释中的拼写 |
| PCI_EXP_SLTCAP_AIP | REG.L589 | REG_direct_master.L589 | REG_historical_master.L589 | 907f52082b3a · 宏定义 |
| PCI_EXP_SLTCAP_PIP | REG.L590 | REG_direct_master.L590 | REG_historical_master.L590 | fc0be9183ff1 · 宏定义 |
| PCI_EXP_SLTCAP_PSN | REG.L597 | REG_direct_master.L597 | REG_historical_master.L597 | 74ce95560abf · 宏定义 |
| PCI_EXP_SLTCTL_AIC | REG.L605 | REG_direct_master.L605 | REG_historical_master.L605 | 221a6c4e2a0d · 宏定义 |
| PCI_EXP_SLTCTL_ATTN_IND_SHIFT | REG.L606 | REG_direct_master.L606 | REG_historical_master.L606 | a05a7f861e7a · 宏定义 |
| PCI_EXP_SLTCTL_ATTN_IND_ON | REG.L607 | REG_direct_master.L607 | REG_historical_master.L607 | 554a2a2fe40a · 宏定义 |
| PCI_EXP_SLTCTL_ATTN_IND_BLINK | REG.L608 | REG_direct_master.L608 | REG_historical_master.L608 | 8c9a93b0085b · 宏定义 |
| PCI_EXP_SLTCTL_ATTN_IND_OFF | REG.L609 | REG_direct_master.L609 | REG_historical_master.L609 | 5658e59f7254 · 宏定义 |
| PCI_EXP_SLTCTL_PIC | REG.L610 | REG_direct_master.L610 | REG_historical_master.L610 | acb4116232f0 · 宏定义 |
| PCI_EXP_SLTCTL_PWR_IND_ON | REG.L611 | REG_direct_master.L611 | REG_historical_master.L611 | c46b0b91dc4b · 宏定义 |
| PCI_EXP_SLTCTL_PWR_IND_BLINK | REG.L612 | REG_direct_master.L612 | REG_historical_master.L612 | b3441aa3b75b · 宏定义 |
| PCI_EXP_SLTCTL_PWR_IND_OFF | REG.L613 | REG_direct_master.L613 | REG_historical_master.L613 | d16ed84bf756 · 宏定义 |
| PCI_EXP_SLTSTA_PDC | REG.L625 | REG_direct_master.L625 | REG_historical_master.L625 | 7e93e6127876 · 宏定义 |
| PCI_EXP_SLTSTA_PDS | REG.L628 | REG_direct_master.L628 | REG_historical_master.L628 | 440397b14f1f · 宏定义 |

| 现行分支窗 · SHA | 历史分支窗 · SHA | 正/正/反/反 |
| --- | --- | --- |
| FLAGS.L41 · cbbe2a0a6613 | FLAGS_historical_master.L40 · c507a180ec1d | 1/1/0/0 |
| FLAGS_direct_master.L41 · cbbe2a0a6613 | FLAGS_historical_master.L40 · c507a180ec1d | 1/1/0/0 |
| PANIC.L79 · fbc05cdd7f27 | PANIC_historical_master.L79 · 274d8814828a | 1/1/0/0 |
| PANIC_direct_master.L79 · fbc05cdd7f27 | PANIC_historical_master.L79 · 274d8814828a | 1/1/0/0 |

启动原句分别在 CONV.L6、PROTO.L22、RETRY.L74，含尾摘要 35a326e1d050、face5cd8d85d、5b7332ae86e9。P4 选项只核 FLAGS.L1–85、L57–70 及赋值 L58。P1 六件和本原件的公开字节通过，P2 逐槽原定义和真实消费通过，P3 固定源和分支身份通过，P5 外部技术断言 0。P6 只计 E 的十九个定义内引文；作者与本席独立结果均为 19/19/0。P7 保留各技术门的授权及重开条件，P8 对照既有树及原签。P9 选核 1/2/3/4/5/7/8/9/11/13，6/10/12 分别为外部技术断言 0、源码差分 0、常规新增 6。完整本地 P9、项目运行与真实设备观察均为 NOT_RUN。

## 初发签名、技术门与历史图

逐个重开 66 份初发件，核签名字段、类型、原值及物理窗。历史签署字段 450 个，另核明确头字段 110 个和尾签字段 81 个。D239 新加十个头字段及八个尾签字段，D239.L901 是该批末签。

| 初发件 | 固定提交 · Blob · 含尾 SHA | 历史/头/尾字段 | 原件日期 |
| --- | --- | --- | --- |
| OD174 | b1399c949365 · c81b9a45724b · 398b6196d06c | 5/0/0 | 2026-12-02 |
| OD175 | 3221fd6694e9 · a66a6c581707 · 5ecce74e398f | 6/0/0 | 2026-12-02 |
| OD176 | bebc77514916 · 77c1375c5c4a · 28dcd06f772c | 6/0/0 | 2026-12-02 |
| OD177 | b96fa017a84c · 49c4f06742a6 · f79eb0bea32a | 6/0/0 | 2026-12-02 |
| OD178 | 44222d7c168a · c55110b0bba0 · e3422e41eb11 | 6/0/0 | 2026-12-02 |
| OD179 | 6ffe327fdab7 · 0366cee79d7c · 1aa7483a310e | 9/0/0 | 2026-12-12 |
| OD180 | 341c0ed276d6 · 441fb44a45b7 · f493b3e6e9e5 | 9/0/0 | 2026-12-12 |
| OD181 | f604678d9ef1 · 3dc3a8a1770b · aa103613d1de | 9/0/0 | 2026-12-12 |
| OD182 | 792c5000c8c5 · e4507e5d6c53 · cc9d65f15dd7 | 9/0/0 | 2026-12-12 |
| OD183 | e6afac9fce0a · e9a32ec83af6 · f90cf6343285 | 9/0/0 | 2026-12-12 |
| OD184 | 2c5f2b3a0c4c · 54639bb4ce70 · ecb6348da76a | 9/0/0 | 2026-12-12 |
| OD185 | 3e453ef865ee · b0868cf01fcd · ac18921c7d91 | 9/0/0 | 2026-12-12 |
| OD186 | a920ec4d1014 · 56094b21993c · f10fc78cfaee | 9/0/0 | 2026-12-12 |
| OD187 | c7ec472fb901 · 9e1ff679245e · ccc0bdf06a36 | 9/0/0 | 2026-12-12 |
| OD188 | 40460128d004 · a7234c53395b · 40c213b784e2 | 9/0/0 | 2026-12-12 |
| OD189 | e8a607809191 · cbf9e9cb4833 · 9a332a0f31e3 | 9/0/0 | 2026-12-12 |
| OD190 | 06c13a4e7176 · d96df92b3c61 · 4c0e6b702b99 | 9/0/0 | 2026-12-12 |
| OD191 | bca848e9ff22 · d4d815625f1d · e15fc8599a69 | 9/0/0 | 2026-12-13 |
| OD192 | 5d728b2a17cd · 58841c9fb573 · b01ced01cebc | 9/0/0 | 2026-12-13 |
| OD193 | 6d5a42f56122 · f88a0a4333ba · 63c4238d7a8d | 9/0/0 | 2026-12-13 |
| OD194 | 1c334a46913b · f7244bcd63b3 · e1bf4828b866 | 9/0/0 | 2026-12-13 |
| OD195 | 5609a30d6b6b · cf9118a9a75f · 920039973601 | 9/0/0 | 2026-12-13 |
| OD196 | c1f4a50dcee0 · 6a73a3eb70f8 · b2bebf2b1a83 | 9/0/0 | 2026-12-14 |
| OD197 | cc6afad68774 · 76c29ce79ada · 0a54c8e9ff91 | 9/0/0 | 2026-12-14 |
| OD198 | b726e21576be · 2e987252e037 · fea5f53d413e | 9/0/0 | 2026-12-14 |
| OD199 | e0e958f2f59d · 7ec8b1f35322 · 638b82133d74 | 9/0/0 | 2026-12-14 |
| OD200 | 1e3cea1b4afd · beebd5fe6c80 · 6668aecdfb02 | 9/0/0 | 2026-12-14 |
| OD201 | 98129d5da5ed · 3275c3664b30 · 54578677248f | 9/0/0 | 2026-12-15 |
| OD202 | 477102a8ac40 · 92c677039d6b · 2c80d3477f0d | 9/0/0 | 2026-12-15 |
| OD203 | a057d8d960e4 · c5be26050255 · 24636fd04f4a | 9/0/0 | 2026-12-15 |
| OD204 | 37f4f7283f87 · 0c80e8b70623 · 0ac02c128bf1 | 9/0/0 | 2026-12-15 |
| OD205 | 8a36a195b4bd · 5c86e7df9055 · 617f39ab4f3c | 9/0/0 | 2026-12-15 |
| OD206 | f0a53e9be8cc · 82d096df3a93 · 18777c307309 | 9/0/0 | 2026-12-19 |
| OD207 | b95a7b943914 · 52d13a9cc2a1 · 1e38ed4e0226 | 9/0/0 | 2026-12-19 |
| OD208 | 00c3e397cfe8 · b57b7087955b · dda1739f0f24 | 9/0/0 | 2026-12-19 |
| OD209 | c1aa06f3db5c · 688599f4a9fc · 8272de7c57d6 | 9/0/0 | 2026-12-19 |
| OD210 | 70ec23a6e021 · e92eca9bbbae · 88d0507a6ab3 | 9/0/0 | 2026-12-19 |
| OD211 | 65bdd0f9361d · d9c39d4bd39f · 7614e8786fd1 | 9/0/0 | 2026-12-19 |
| OD212 | 3c125777367a · 929aa725b8da · 94b0e5417ead | 9/0/0 | 2026-12-19 |
| OD213 | ec37b2660cd3 · 9353dd80a875 · f3fd0791c6dc | 9/0/0 | 2026-12-19 |
| OD214 | ab5082b86f47 · 44c196272970 · 11a17f1313d4 | 9/0/0 | 2026-12-19 |
| D215 | db74f81d30f9 · a7db623e07f0 · 57a495c5ff25 | 9/0/0 | 2026-12-19 |
| D216 | d4b4805b5cd6 · cbb2c3667c7d · 72272935a77f | 9/0/0 | 2026-12-20 |
| D217 | aac6ed240413 · 522770f17858 · c3314f23ade2 | 10/0/0 | 2026-12-20 |
| D218 | de0a3519c60a · 34dcb3a025d1 · 97c844b52a87 | 10/0/0 | 2026-12-20 |
| D219 | 10f03c00a907 · 299336a5d1dc · 5a34a8435425 | 9/0/0 | 2026-12-20 |
| D220 | b66fb134d84a · 43586e51f037 · 94222f59b7f4 | 9/0/0 | 2026-12-20 |
| D221 | 9810123f7254 · 1e92fd7efea2 · d35909090da6 | 10/0/0 | 2026-12-20T19:04:58.742+08:00 |
| D222 | bff88e261b48 · 6162a2c185ce · 0bf61f3694bb | 10/0/0 | 2026-12-20T19:57:11.373+08:00 |
| D223 | f87b6085b1a0 · 62bc7bbd29f8 · 2ccea048c790 | 10/0/0 | 2026-12-20T20:52:26.523+08:00 |
| D224 | 1031eea0aeac · 03eb91bfa6d5 · 1610699ef7b1 | 1/0/0 | 见历史签字段 |
| D225 | edd14796a535 · 44f958b07364 · b84050d1fb73 | 2/0/0 | 见历史签字段 |
| D226 | 24f58445072b · bd9fe22ce6c9 · 49286b5fe879 | 2/0/0 | 见历史签字段 |
| D227 | 4e2486c25b41 · aea4ec745128 · c9e509f884dc | 2/0/0 | 见历史签字段 |
| D228 | 653a77340578 · 3dd9c3427c38 · f63fa756cd49 | 2/0/0 | 见历史签字段 |
| D229 | bbab61ed8fc5 · fd3b4d568a2e · 5da6ab1ea563 | 2/10/7 | 2026-12-21T02:05:11.326682+08:00 |
| D230 | a17d072bca0f · 459cf9b5ac2b · 46d728d0b888 | 0/10/7 | 2026-12-21T02:51:50.465187+08:00 |
| D231 | 93e971b89b89 · 9fb8afaa2820 · 8d2acea289e4 | 0/10/7 | 2026-12-26T09:16:13.177820+08:00 |
| D232 | 96d61c257a5b · 850cb82bdc8b · 239a9e9833bb | 0/10/7 | 2026-12-26T10:06:44.604115+08:00 |
| D233 | 1887885a9b4a · 907ed5d9a69c · 1cfc0387a14b | 0/10/7 | 2026-12-26T11:02:03.722653+08:00 |
| D234 | 18df5fdb3297 · b7e19df11492 · e8a6b775ae1d | 0/10/7 | 2026-12-26T11:56:02.898625+08:00 |
| D235 | 86f1323a969d · 6b8123553def · 3de898fd7ce3 | 0/10/7 | 2026-12-26T13:02:23.579354+08:00 |
| D236 | 360b02f915bb · 4ec1186c6baf · 639257b28dd8 | 0/10/8 | 2026-12-26T18:46:40.718957+08:00 |
| D237 | e355cab05900 · c0d0467dc143 · 59620916def3 | 0/10/8 | 2026-12-26T19:56:50.108149+08:00 |
| D238 | 4d0667cc35aa · e52b0c25856c · 0efae57de1e3 | 0/10/8 | 2026-12-26T21:01:29.539906+08:00 |
| D239 | 543c9318f48f · 89b0ab70df72 · d58db525a9a0 | 0/10/8 | 2026-12-26T22:18:24.178728+08:00 |

D240.L772–861 的 89 门与 C310.L389–477 的初发根逐个核对。1168 个直属值分为 764 字符串、73 映射、207 布尔、95 数组、29 整数。首次比较按原序核完 304 个判据的值，逐一验 FIRST240 的比较与 D240 的冻结决定。下表保留初发键、实物原窗、字段数、根值及判据摘要。

| 限定 ID | 初发键 · 原窗 | 字段数 · 原值 SHA | 比较原键 | 合同 · 比较原值 SHA |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | /evidence_boundaries/0 · OD174.L51-67 | 10 · 8f7f3b7c4389 | premises, unknown, reopen_when | C310.L389 · cf7922489e40 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | /evidence_boundaries/1 · OD174.L68-82 | 10 · dd82110248ee | premises, unknown, reopen_when | C310.L390 · 49dca2753430 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | /evidence_boundaries/0 · OD175.L527-546 | 11 · f61fb0ce4690 | premises, unknown, reopen_when | C310.L391 · 82a9d6f1c1cc |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | /evidence_boundaries/1 · OD175.L547-562 | 10 · 47066cde47cb | premises, unknown, reopen_when | C310.L392 · 361db8df654a |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | /evidence_boundaries/0 · OD176.L474-493 | 10 · 54a253f60c28 | premises, unknown, reopen_when | C310.L393 · a10748a97d09 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | /evidence_boundaries/1 · OD176.L494-508 | 10 · 8df9cbf6797d | premises, unknown, reopen_when | C310.L394 · 15abe3378996 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | /evidence_boundaries/0 · OD177.L841-875 | 11 · 8ca506a36211 | premises, unknown, reopen_when | C310.L395 · bcb2619e1668 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | /evidence_boundaries/1 · OD177.L876-898 | 11 · 9171b2985fd6 | premises, unknown, reopen_when | C310.L396 · 563ec0a865df |
| MyOS2:178:U178-01 | /evidence_boundaries/0 · OD178.L472-506 | 12 · 2bd643613bef | premises, unknown, reopen_when | C310.L397 · 254daa79992d |
| MyOS2:178:U178-02 | /evidence_boundaries/1 · OD178.L507-540 | 12 · 116441e01f78 | premises, unknown, reopen_when | C310.L398 · b6ecf1c36c8a |
| MyOS2:178:U178-03 | /evidence_boundaries/2 · OD178.L541-569 | 12 · e72d0750ef4d | premises, unknown, reopen_when | C310.L399 · db23f2dcb6f6 |
| MyOS2:178:U178-04 | /evidence_boundaries/3 · OD178.L570-602 | 12 · bfa745a2b46e | premises, unknown, reopen_when | C310.L400 · b6e7cd233cef |
| MyOS2:179:U179-01 | /current_evidence_boundaries/0 · OD179.L733-773 | 11 · 4a7a30f5305e | premises, unknown, reopen_when | C310.L401 · 4ad06bd2b3dc |
| MyOS2:179:U179-02 | /current_evidence_boundaries/1 · OD179.L774-814 | 11 · 39b9bd87383a | premises, unknown, reopen_when | C310.L402 · 59a054fd00ad |
| MyOS2:180:U180-01 | /new_technical_items/0 · OD180.L507-545 | 11 · 995ce3ec923b | premises, unknown, reopen_when | C310.L403 · b00568eb5292 |
| MyOS2:180:U180-02 | /new_technical_items/1 · OD180.L546-568 | 11 · e924ed2b54f8 | premises, unknown, reopen_when | C310.L404 · 9e0f45b6728d |
| MyOS2:181:U181-01 | /new_technical_gaps/0 · OD181.L799-853 | 12 · 9c8e65a25001 | premises, unknown, reopen_when | C310.L405 · cee6ea44bf03 |
| MyOS2:181:U181-02 | /new_technical_gaps/1 · OD181.L854-904 | 11 · c7e1dbd6eae1 | premises, unknown, reopen_when | C310.L406 · 1329ca53123e |
| MyOS2:182:U182-01 | /new_technical_gaps/0 · OD182.L777-793 | 11 · f9f47b6a7550 | premises, unknown, reopen_when | C310.L407 · b54af85ee40f |
| MyOS2:182:U182-02 | /new_technical_gaps/1 · OD182.L794-809 | 11 · 3d3788020dbc | premises, unknown, reopen_when | C310.L408 · 405d498ee7ec |
| MyOS2:183:U183-01 | /new_technical_gaps/0 · OD183.L736-754 | 11 · 0afb35d5afb4 | premises, unknown, reopen_when | C310.L409 · db922f2d87ef |
| MyOS2:183:U183-02 | /new_technical_gaps/1 · OD183.L755-770 | 11 · ca4b72d80ce2 | premises, unknown, reopen_when | C310.L410 · 04ea4ad30613 |
| MyOS2:184:U184-01 | /new_technical_gaps/0 · OD184.L1088-1098 | 11 · 8606b5863a0a | premises, unknown, reopen_when | C310.L411 · 48b94757745c |
| MyOS2:184:U184-02 | /new_technical_gaps/1 · OD184.L1099-1109 | 11 · 722b5a6623c7 | premises, unknown, reopen_when | C310.L412 · 7474e168a668 |
| MyOS2:184:U184-03 | /new_technical_gaps/2 · OD184.L1110-1120 | 11 · f149f8e51306 | premises, unknown, reopen_when | C310.L413 · 0d912359210a |
| MyOS2:185:U185-01 | /new_technical_gaps/0 · OD185.L1869-1892 | 11 · bb24931b2e8d | premises, unknown, reopen_when | C310.L414 · 5e1e50f3ed74 |
| MyOS2:185:U185-02 | /new_technical_gaps/1 · OD185.L1893-1908 | 11 · 1d3bf9bb6518 | premises, unknown, reopen_when | C310.L415 · d2dd991bd0cb |
| MyOS2:186:U186-01 | /new_technical_gaps/0 · OD186.L3733-3748 | 11 · 59eb2c2532dc | premises, unknown, reopen_when | C310.L416 · 0053ca0e6c00 |
| MyOS2:186:U186-02 | /new_technical_gaps/1 · OD186.L3749-3764 | 11 · e186bf0abdf6 | premises, unknown, reopen_when | C310.L417 · 73bc4cb2ba04 |
| MyOS2:186:U186-03 | /new_technical_gaps/2 · OD186.L3765-3781 | 11 · 4616ba43d896 | premises, unknown, reopen_when | C310.L418 · e06e3f3de1ea |
| MyOS2:187:U187-01 | /new_technical_gaps/0 · OD187.L908-923 | 11 · b663144fe8c9 | premises, unknown, reopen_when | C310.L419 · 79c1fccf6460 |
| MyOS2:187:U187-02 | /new_technical_gaps/1 · OD187.L924-939 | 11 · 35096968716b | premises, unknown, reopen_when | C310.L420 · 269f2002ec97 |
| MyOS2:188:U188-01 | /new_technical_gaps/0 · OD188.L930-940 | 11 · 38f414ec9979 | premises, unknown, reopen_when | C310.L421 · beb04f773a93 |
| MyOS2:188:U188-02 | /new_technical_gaps/1 · OD188.L941-951 | 11 · d2ef394cb780 | premises, unknown, reopen_when | C310.L422 · d544de1b1960 |
| MyOS2:189:U189-01 | /new_technical_gaps/0 · OD189.L2126-2160 | 11 · 637a16f5c419 | premises, unknown, reopen_when | C310.L423 · 8cd0470e2fd6 |
| MyOS2:189:U189-02 | /new_technical_gaps/1 · OD189.L2161-2189 | 11 · 5f438cc55ea1 | premises, unknown, reopen_when | C310.L424 · 0e1d37a90c7c |
| MyOS2:190:U190-01 | /new_technical_gaps/0 · OD190.L913-928 | 11 · b8d34f9f2787 | premises, unknown, reopen_when | C310.L425 · ade7083e58ff |
| MyOS2:190:U190-02 | /new_technical_gaps/1 · OD190.L929-943 | 11 · 140f472a0385 | premises, unknown, reopen_when | C310.L426 · b3da7ac81861 |
| MyOS2:191:U191-01 | /new_technical_gaps/0 · OD191.L1920-1936 | 11 · bb9c87e3c93e | premises, unknown, reopen_when | C310.L427 · 990949ff05a8 |
| MyOS2:191:U191-02 | /new_technical_gaps/1 · OD191.L1937-1951 | 11 · 5e438a401f48 | premises, unknown, reopen_when | C310.L428 · 4d59c6694690 |
| MyOS2:192:U192-01 | /new_technical_gaps/0 · OD192.L3353-3399 | 11 · 27fa5756e9f5 | premises, unknown, reopen_when | C310.L429 · 50b5aea311d3 |
| MyOS2:192:U192-02 | /new_technical_gaps/1 · OD192.L3400-3434 | 11 · a6d53dc8e1b7 | premises, unknown, reopen_when | C310.L430 · 9f4edb8d4772 |
| MyOS2:193:U193-01 | /new_technical_gaps/0 · OD193.L266 | 11 · 7706402024c7 | premises, unknown, reopen_when | C310.L431 · 15226999491d |
| MyOS2:194:U194-01 | /new_technical_gaps/0 · OD194.L315 | 11 · 490b3f3690c5 | premises, unknown, reopen_when | C310.L432 · 41fbfb4526e8 |
| MyOS2:195:U195-01 | /new_technical_gaps/0 · OD195.L233 | 11 · a0cc8aa31ed4 | premises, unknown, reopen_when | C310.L433 · 4136fdd2ad58 |
| MyOS2:196:U196-01 | /new_technical_gaps/0 · OD196.L175 | 11 · aedf8ebdd52e | premises, unknown, reopen_when | C310.L434 · 61842f861e7b |
| MyOS2:197:U197-01 | /new_technical_gaps/0 · OD197.L252 | 12 · e8ee4ff11fdf | premises, unknown, reopen_when | C310.L435 · 5eb40968777c |
| MyOS2:198:U198-01 | /new_technical_gaps/0 · OD198.L418 | 14 · 2513944c48ee | premises, premises_source, unknown, reopen_when, reopen_source | C310.L436 · a510f76d6145 |
| MyOS2:199:U199-01 | /new_technical_gaps/0 · OD199.L170 | 13 · 343279a3e580 | source_scope, premises, unknown, reopen_source, reopen_when | C310.L437 · 0d99f73f9bc6 |
| MyOS2:200:U200-01 | /new_technical_gaps/0 · OD200.L166 | 9 · 8b256f7bd3bd | source_scope, reopen_when | C310.L438 · 8500198d5ac8 |
| MyOS2:201:U201-01 | /new_technical_gaps/0 · OD201.L174 | 10 · 14e2fa89b303 | reopen_when | C310.L439 · 7faf0e0ee523 |
| MyOS2:202:U202-01 | /new_technical_gaps/0 · OD202.L148 | 9 · 29f61b4e34aa | evidence_needed, reopen_when | C310.L440 · bdd1d76a9eec |
| MyOS2:203:U203-01 | /new_technical_gaps/0 · OD203.L152 | 11 · 0bbd90029865 | authorization_needed, evidence_needed, reopen_when | C310.L441 · 52c1c42432f5 |
| MyOS2:204:U204-01 | /new_technical_gaps/0 · OD204.L158 | 12 · 1a4c5948d3ad | authorization_needed, evidence_needed, reopen_when, scope_origin | C310.L442 · 473146e9c7c7 |
| MyOS2:205:U205-01 | /new_technical_gaps/0 · OD205.L167 | 12 · 61720fa0d28d | authorization_needed, evidence_needed, reopen_when, retain_U204_independent_condition | C310.L443 · 3f067dba754b |
| MyOS2:206:U206-01 | /new_technical_gaps/0 · OD206.L683 | 12 · c32441ab899a | authorization_needed, evidence_needed, reopen_when | C310.L444 · 21999103f8bf |
| MyOS2:207:U207-01 | /new_technical_gaps/0 · OD207.L1209-1328 | 10 · 6845e27c2a60 | authorization_needed, evidence_needed, reopen_when | C310.L445 · 0bdf94f925cc |
| MyOS2:208:U208-01 | /history_records/129 · OD208.L5841 | 10 · d33f818b71f6 | reopen_when, authorization_needed, evidence_needed | C310.L446 · 7e754c2b4863 |
| MyOS2:209:U209-01 | /new_technical_gaps/0 · OD209.L1210 | 9 · f1b39a7eff9f | reopen_when, evidence_needed | C310.L447 · 24166972b5ba |
| MyOS2:210:U210-01 | /new_technical_gaps/0 · OD210.L187 | 10 · 004ea9dcd936 | authorization_needed, reopen_when, evidence_needed | C310.L448 · c652d6239f15 |
| MyOS2:211:U211-01 | /new_technical_gap · OD211.L201 | 10 · 8c43b93fa768 | authorization_needed, reopen_when | C310.L449 · 375bbe52e546 |
| MyOS2:212:U212-01 | /new_technical_gap · OD212.L505 | 11 · fa51fb59e969 | authorization_needed, reopen_when, evidence | C310.L450 · 02d28afb7d30 |
| MyOS2:213:U213-01 | /new_technical_gap · OD213.L1976 | 10 · db310495dc9a | authorization_needed, reopen_when, evidence_needed | C310.L451 · 3f3727599d1e |
| MyOS2:214:U214-01 | /new_technical_gap/gates · OD214.L3200 | 10 · 79308c4196e0 | authorization_needed, evidence_needed, reopen_when | C310.L452 · 57d711389c17 |
| MyOS2:215:U215-01 | /new_technical_gap/gate · D215.L4917 | 10 · b66822d9a2f5 | authorization_needed, evidence_needed, reopen_when, scope | C310.L453 · 5529b4245b9f |
| MyOS2:216:U216-01 | /new_technical_gap · D216.L3735 | 11 · 7b4d3df48b24 | scope, authorization_needed, evidence_needed, reopen_when | C310.L454 · e60b242a2005 |
| MyOS2:217:U217-01 | /new_technical_gap · D217.L117 | 14 · 60fb208fa4f6 | scope, authorization_needed, evidence_needed, reopen_when | C310.L455 · 062fb644965d |
| MyOS2:218:U218-01 | /new_technical_gap · D218.L461 | 15 · a4b5f1e9db81 | scope, authorization_needed, evidence_needed, reopen_when | C310.L456 · e2303b43be69 |
| MyOS2:219:U219-01 | /new_technical_gap · D219.L469 | 15 · 867cf2a232e8 | scope, authorization_needed, evidence_needed, reopen_when | C310.L457 · 778b0c3ffffd |
| MyOS2:220:U220-01 | /new_technical_gap · D220.L118 | 15 · a315c367aeaf | scope, authorization_needed, evidence_needed, reopen_when | C310.L458 · 2f5e85295b3e |
| MyOS2:221:U221-01 | /new_technical_gap · D221.L302 | 20 · 6f925db0a783 | scope, authorization_needed, evidence_needed, reopen_when | C310.L459 · 3b844a5b3837 |
| MyOS2:222:U222-01 | /new_technical_gap · D222.L367 | 20 · a6084042f26a | scope, authorization_needed, evidence_needed, reopen_when | C310.L460 · 68b91760ba01 |
| MyOS2:223:U223-01 | /new_technical_gap · D223.L395 | 22 · 05a2b4941f9f | scope, authorization_needed, evidence_needed, reopen_when | C310.L461 · 7e55dc6aa01c |
| MyOS2:224:U224-01 | /new_technical_gap · D224.L416 | 22 · 73074900d600 | scope, authorization_needed, evidence_needed, reopen_when | C310.L462 · bedd5b37205a |
| MyOS2:225:U225-01 | /new_technical_gap · D225.L40 | 22 · 1084b4edd2c7 | scope, authorization_needed, evidence_needed, reopen_when | C310.L463 · 463c70db21c0 |
| MyOS2:226:U226-01 | /new_technical_gap · D226.L43 | 22 · 211c5fea6056 | scope, authorization_needed, evidence_needed, reopen_when | C310.L464 · f426bc690a8a |
| MyOS2:227:U227-01 | /new_technical_gap · D227.L41 | 20 · 9251654122be | scope, authorization_needed, evidence_needed, reopen_when | C310.L465 · 5f3de4365db9 |
| MyOS2:228:U228-01 | /new_technical_gap · D228.L43 | 20 · 03c696df0804 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L466 · 475c28f6758f |
| MyOS2:229:U229-01 | /new_technical_gap · D229.L44 | 20 · b09ec91bb14f | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L467 · b01fe6133937 |
| MyOS2:230:U230-01 | /new_technical_gap · D230.L43 | 20 · 0055965cf4e1 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L468 · a03f2700b74d |
| MyOS2:231:U231-01 | /new_technical_gap · D231.L44 | 20 · 2e93a17c455e | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L469 · 2bef83087faa |
| MyOS2:232:U232-01 | /new_technical_gap · D232.L39 | 20 · b5d39ecf57b4 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L470 · 1b32de33499a |
| MyOS2:233:U233-01 | /new_technical_gap · D233.L460-480 | 20 · 940ec51ef5c9 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L471 · 9dab37504946 |
| MyOS2:234:U234-01 | /new_technical_gap · D234.L455-475 | 20 · ec1c9aa3eefe | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L472 · d5aa3d39bc93 |
| MyOS2:235:U235-01 | /new_technical_gap · D235.L465-485 | 20 · 5d4196bf0a55 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L473 · bff8cb831d76 |
| MyOS2:236:U236-01 | /new_technical_gap · D236.L441-461 | 20 · 14b06fb8400e | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L474 · 70f3c4cf5ea4 |
| MyOS2:237:U237-01 | /new_technical_gap · D237.L465-485 | 20 · 174af5241ef6 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L475 · 74ffe7c599f6 |
| MyOS2:238:U238-01 | /new_technical_gap · D238.L8252-8272 | 20 · 342720843c7a | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L476 · 03c3855441d7 |
| MyOS2:239:U239-01 | /new_technical_gap · D239.L880-900 | 20 · e2678aee322b | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | C310.L477 · 717ed6f3fd1d |

本题新增一门 MyOS2:240:U240-01。唯一实观条件见 C310.L551，L553 用于比较，L555 用于实施，L68 记录 Owner。FIRST240 的前 20 个有序键与 D240.L950–970（值 SHA f625cb2c471e）逐字义、次序及类型相合，首笔末签在 FIRST240.L17876–17885。模型阻断 false，实物推断阻断 true，作者判闭 false。须收到针对指定构建与同次 PCIe 端口的授权，取得实际能力起点、Slot Implemented、三原槽各自偏移宽度与原字、物理槽对应及实际消费者，方能按原门重开。以下十一项近邻各自原门继续待证。

| 近邻原门 | 与本题的证据边界 |
| --- | --- |
| MyOS2:182:U182-01 | 构建与活动单元约束工具链和选项。它提供构建归属的一部分，仍缺同端口的槽实现、三个插槽寄存器、物理归属和实际消费者。 |
| MyOS2:182:U182-02 | 类分派要求同时定位 BDF、类码、匹配与入口。端口归属及类别可作关联，仍缺槽能力、三原字和直接槽字段使用。 |
| MyOS2:217:U217-01 | 基本头的 Class、Revision、Header Type 等固定字段不包含传统能力相对起点的三个插槽槽位或物理槽映射。 |
| MyOS2:222:U222-01 | BDF、编码和功能坐标是识别端口的先决。它们不回答端口对应哪个物理插槽、哪些指示灯存在和同次 PDS/PDC。 |
| MyOS2:232:U232-01 | 根配置路由的回调、偏移、宽度、原返回与消费者约束访问方法，仍未绑定同一 0x10 能力的三插槽原字与直接字段使用。 |
| MyOS2:234:U234-01 | 扩展链观察以扩展能力头和可能的条件负载为对象。此门的起点属于传统 0x10，另需 Slot Implemented 和插槽寄存器原字。 |
| MyOS2:235:U235-01 | 链路观测用同功能的 Link Capabilities／Link Status 及条件向量说明速度和宽度。当前需要同能力另外三个偏移和槽号、指示灯、PDS/PDC。 |
| MyOS2:236:U236-01 | BAR／ROM 的低槽和条件高搭档约束地址、大小或消费者。那些槽是 BAR 索引，当前的物理插槽号、指示灯和在位须以 PCIe 能力定位。 |
| MyOS2:237:U237-01 | 桥窗的上下字段与区间消费者给转发边界，不给端口到物理槽的对应，也未消费本题的注意或电源指示灯和在位两位。 |
| MyOS2:238:U238-01 | PM 能力 0x01 的 PMC／PMCSR 探查与状态消费者不等于传统 PCIe 0x10 的插槽三字。电源管理状态没有指示灯能力、控制码及实槽在位意义。 |
| MyOS2:239:U239-01 | 同一传统能力已是共同先决。239 的 +0x04/+0x08 及三种字节尺寸的直接消费者不足以提供 +0x14/+0x18/+0x1a、Slot Implemented、物理槽和双灯或两在位位的同次消费者。 |

223–239 的两图及 224 修正共 36 组，按原格与实际结构解码 4294 格，选案 1242 格。逐条核过原键、物理格、定义或实际箭头、方向、计数及原值摘要。236/237/238/239 的五份后签重开选案分别为 420/390/360/360 格。

| 原图组 | 原窗 · SHA | 全量四数 | 选案四数 | 格索引 SHA |
| --- | --- | --- | --- | --- |
| A/original_223 | A223.L48-126 · d86f97f6a5ad | 72/32/40/32 | 27/12/15/12 | bbea2b9f10f8 |
| A/original_224 | A224.L50-128 · 56d37c177e4b | 72/36/36/36 | 27/13/14/13 | a63ff3495ca9 |
| A/correction_224_of_223 | A224.L132-154 · fd360627b49d | 16/12/4/12 | 6/5/1/5 | f0dc215e2016 |
| A/original_225 | A225.L45-123 · 54d0b343006f | 72/30/42/30 | 27/11/16/11 | 8973a717d6e9 |
| A/original_226 | A226.L55-152 · 68fc91667d4b | 90/54/36/54 | 30/19/11/19 | 9d67b133693d |
| A/original_227 | A227.L61-187 · 062c80164c8b | 120/54/66/81 | 45/25/20/44 | 608e6f4b7d1b |
| A/original_228 | A228.L66-152 · f4ddb727ed82 | 80/61/19/61 | 30/23/7/23 | b3a7f7e614ed |
| A/original_229 | A229.L71-199 · 32b41c81618f | 120/95/25/125 | 36/29/7/39 | b56aa01b387a |
| A/original_230 | A230.L55-233 · 6cbc25edd492 | 168/74/94/81 | 42/19/23/22 | 2cbd9c71ec9a |
| A/original_231 | A231.L58-186 · 89f72fdff0e0 | 120/75/45/75 | 36/23/13/23 | 9d64c0311a77 |
| A/original_232 | A232.L53-211 · 2d9617a111a0 | 150/60/90/60 | 45/20/25/20 | 996744fec7e9 |
| A/original_233 | A233.L61-200 · 44b35ce14027 | 130/59/71/59 | 39/21/18/21 | d2c563fa381b |
| A/original_234 | A234.L53-201 · 9c2eeefbe462 | 140/66/74/66 | 42/28/14/28 | 06d2a6ac41c9 |
| A/original_235 | A235.L36-192 · a0cea498f4fd | 132/87/45/95 | 36/28/8/34 | 60e334a79a60 |
| A/original_236 | A236.L38-248 · 684905a21e5e | 182/99/83/99 | 42/20/22/20 | 931821fc32f7 |
| A/original_237 | A237.L38-248 · e6dab407c58f | 195/134/61/134 | 39/31/8/31 | 66456c022c14 |
| A/original_238 | A238.L143-298 · b25ffab2ad68 | 144/107/37/107 | 36/29/7/29 | d97cefad2f4a |
| A/original_239 | A239.L85-240 · 5fc7bbd57c03 | 144/96/48/96 | 36/25/11/25 | e84d08a38a1d |
| B/original_223 | B223.L57-145 · c9ff5a3e23fa | 72/32/40/32 | 27/12/15/12 | a960232b20e5 |
| B/original_224 | B224.L58-146 · 1e1c6911f992 | 72/36/36/36 | 27/13/14/13 | b43b1e8f92e5 |
| B/correction_224_of_223 | B224.L154-172 · cbf73d19b242 | 16/12/4/12 | 6/5/1/5 | 40dbabf67184 |
| B/original_225 | B225.L44-132 · 829ada72ed37 | 72/30/42/30 | 27/11/16/11 | 7639efbd8daa |
| B/original_226 | B226.L52-160 · fe2145bdf024 | 90/54/36/54 | 30/19/11/19 | 04a559c0213f |
| B/original_227 | B227.L52-186 · 1f4970f19188 | 120/54/66/81 | 45/25/20/44 | e31f4b511d1a |
| B/original_228 | B228.L52-141 · e6571adaf476 | 80/61/19/61 | 30/23/7/23 | 3509990404b8 |
| B/original_229 | B229.L65-207 · 4511a9d1409b | 120/95/25/125 | 36/29/7/39 | 877224138880 |
| B/original_230 | B230.L39-220 · 5797ef285347 | 168/74/94/81 | 42/19/23/22 | e359405e573f |
| B/original_231 | B231.L59-190 · d75858b36b36 | 120/75/45/75 | 36/23/13/23 | 924bbd2a0e89 |
| B/original_232 | B232.L38-202 · 1ec613787eeb | 150/60/90/60 | 45/20/25/20 | d4c891c94444 |
| B/original_233 | B233.L48-190 · d682e59eb4c8 | 130/59/71/59 | 39/21/18/21 | ef60ac8297b0 |
| B/original_234 | B234.L37-190 · 1c7ce2951aae | 140/66/74/66 | 42/28/14/28 | c7c19e3e373c |
| B/original_235 | B235.L37-180 · 096eaae466ee | 132/87/45/95 | 36/28/8/34 | dbd191aba641 |
| B/original_236 | B236.L40-235 · 6a2e40bed320 | 182/99/83/99 | 42/20/22/20 | df1525e43c80 |
| B/original_237 | B237.L41-261 · a85ad878ece5 | 195/134/61/134 | 39/31/8/31 | 5fc9e55dde76 |
| B/original_238 | B238.L145-312 · 45ff56daa108 | 144/107/37/107 | 36/29/7/29 | c7ed80324a31 |
| B/original_239 | B239.L102-269 · 7fba3bc17d60 | 144/96/48/96 | 36/25/11/25 | ad2969483476 |

R232-01 的四组修正原属性 27/27/16/30；R233-01 的 1518 个关联含 1484 原登及来自 28 个物理窗的 34 个补登。R234-01 在 A226.L152、A227.L61–63、A228.L152 对应 I233.L442–446 五个实签。R237-01 复搜三版，原 45 命中与 12 个文件版本、42 个明列及其 32 个欠精窗均回核，合计欠 35 个精窗和 9 个文件版本；原 16 个引文逐个核同。R237-02 的 FIRST237.L5264 曾指 C307.L320 空行，D237.L342 曾指旧目录；实际 U236 根 D236.L441–461，C307.L321 给五个比较键。既有独立闭签仍成立。

| 历史项 | 当时具名签词 | 定位 | 原独审尾签 · SHA |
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
| D00-239 | OPEN | I239.L755 | I239.L805 · 6c3bd7a94cd8 |

216–239 的作者原冻与独审后账从对应原件各自重算。217 的 AD217.L189 原记首次 G00 早于末段确认；218 的 AD218.L214 原记先实读、再取 G00。本轮保留原时序。四数依序为已闭文档、开放文档、技术待证、限定 ID 总数。

| 批 | 作者原冻 | 独审后 | 原签词物理窗 | 尾签 · 行 SHA |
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
| 239 | 131/0/89/220 | 131/2/89/222 | I239.L532-753 | I239.L805 · 6c3bd7a94cd8 |

## 本批逐项六列独立签词

I239.L532–753 的 222 个限定 ID 与 AD239.L617–838、I239.L805、D240.L415–637 逐行比对，保留原六列的来源和含尾指纹。本批对两笔原开放文档分别签闭，另有一笔新技术门继续待证。

| 限定 ID | 本次独审签词 | 上一签词或来源 | 实核原签 | 本批证据 | 原行摘要或判据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | I239.L532 / AD239.L617 | D240.L416 | I239 六列原签 2b25d65211e1 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | I239.L533 / AD239.L618 | D240.L417 | I239 六列原签 3bd887f5915d |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | I239.L534 / AD239.L619 | D240.L418 | I239 六列原签 d59bbebbf1b0 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | I239.L535 / AD239.L620 | D240.L419 | I239 六列原签 ef03df0afb77 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | I239.L536 / AD239.L621 | D240.L420 | I239 六列原签 fd5ac9ebaf73 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | I239.L537 / AD239.L622 | D240.L421 | I239 六列原签 f36112004d55 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | I239.L538 / AD239.L623 | D240.L422 | I239 六列原签 88e9e4c7ef21 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | I239.L539 / AD239.L624 | D240.L423 | I239 六列原签 62f9e1e65654 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | I239.L540 / AD239.L625 | D240.L424 | I239 六列原签 9e7caa60f516 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | I239.L541 / AD239.L626 | D240.L425 | I239 六列原签 4ed6ced1b219 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | I239.L542 / AD239.L627 | D240.L426 | I239 六列原签 0020ef4b862e |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | I239.L543 / AD239.L628 | D240.L427 | I239 六列原签 0c8df7bebbea |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | I239.L544 / AD239.L629 | D240.L428 | I239 六列原签 145ea467df05 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | I239.L545 / AD239.L630 | D240.L429 | I239 六列原签 47b77724a3c6 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | I239.L546 / AD239.L631 | D240.L430 | I239 六列原签 0b24e237db3b |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | I239.L547 / AD239.L632 | D240.L431 | I239 六列原签 0652e7379113 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | I239.L548 / AD239.L633 | D240.L432 | I239 六列原签 cb1c68e3abb9 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | I239.L549 / AD239.L634 | D240.L433 | I239 六列原签 77ef9ab9edbd |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | I239.L550 / AD239.L635 | D240.L434 | I239 六列原签 7319147b0900 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | I239.L551 / AD239.L636 | D240.L435 | I239 六列原签 e57ec87bc50d |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | I239.L552 / AD239.L637 | D240.L436 | I239 六列原签 3e222bc75d81 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | I239.L553 / AD239.L638 | D240.L437 | I239 六列原签 ecd8617b71ea |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | I239.L554 / AD239.L639 | D240.L438 | I239 六列原签 71c794c86aa8 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | I239.L555 / AD239.L640 | D240.L439 | I239 六列原签 3981a45313a3 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | I239.L556 / AD239.L641 | D240.L440 | I239 六列原签 4a7f820fa8a9 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | I239.L557 / AD239.L642 | D240.L441 | I239 六列原签 a2d1f108eb3a |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | I239.L558 / AD239.L643 | D240.L442 | I239 六列原签 a337a13bb5c8 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | I239.L559 / AD239.L644 | D240.L443 | I239 六列原签 3baa8da18383 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | I239.L560 / AD239.L645 | D240.L444 | I239 六列原签 6b0b3dc3331c |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | I239.L561 / AD239.L646 | D240.L445 | I239 六列原签 56e5f7927200 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | I239.L562 / AD239.L647 | D240.L446 | I239 六列原签 9a87dd790a4f |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | I239.L563 / AD239.L648 | D240.L447 | I239 六列原签 6c3b8c18c4ac |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | I239.L564 / AD239.L649 | D240.L448 | I239 六列原签 2dfbc45c351d |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | I239.L565 / AD239.L650 | D240.L449 | I239 六列原签 ed21556d7e3d |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | I239.L566 / AD239.L651 | D240.L450 | I239 六列原签 ce6825bec4f3 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | I239.L567 / AD239.L652 | D240.L451 | I239 六列原签 561eb6f2439e |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | I239.L568 / AD239.L653 | D240.L452 | I239 六列原签 a714fabb91a5 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | I239.L569 / AD239.L654 | D240.L453 | I239 六列原签 0d3bdedf18fa |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | I239.L570 / AD239.L655 | D240.L454 | I239 六列原签 51c19e33c5a5 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | I239.L571 / AD239.L656 | D240.L455 | I239 六列原签 3cfb9e300862 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | I239.L572 / AD239.L657 | D240.L456 | I239 六列原签 412bca133442 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | I239.L573 / AD239.L658 | D240.L457 | I239 六列原签 b88defffb537 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | I239.L574 / AD239.L659 | D240.L458 | I239 六列原签 d1c17173330b |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | I239.L575 / AD239.L660 | D240.L459 | I239 六列原签 2acc03e5d5c0 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | I239.L576 / AD239.L661 | D240.L460 | I239 六列原签 d8631708d517 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | I239.L577 / AD239.L662 | D240.L461 | I239 六列原签 975245d2f227 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | I239.L578 / AD239.L663 | D240.L462 | I239 六列原签 891afef1a93d |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | I239.L579 / AD239.L664 | D240.L463 | I239 六列原签 3935385de0be |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | I239.L580 / AD239.L665 | D240.L464 | I239 六列原签 22df958be167 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | I239.L581 / AD239.L666 | D240.L465 | I239 六列原签 a5928bb89694 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | I239.L582 / AD239.L667 | D240.L466 | I239 六列原签 d5196d670012 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | I239.L583 / AD239.L668 | D240.L467 | I239 六列原签 7268bf7e8ffc |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | I239.L584 / AD239.L669 | D240.L468 | I239 六列原签 75e220244c4a |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | I239.L585 / AD239.L670 | D240.L469 | I239 六列原签 23b5a7920873 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | I239.L586 / AD239.L671 | D240.L470 | I239 六列原签 cde8941829d1 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | I239.L587 / AD239.L672 | D240.L471 | I239 六列原签 a0361893ae13 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | I239.L588 / AD239.L673 | D240.L472 | I239 六列原签 d49a446f72b6 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | I239.L589 / AD239.L674 | D240.L473 | I239 六列原签 050e7570871d |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | I239.L590 / AD239.L675 | D240.L474 | I239 六列原签 8e8c789e57f3 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | I239.L591 / AD239.L676 | D240.L475 | I239 六列原签 2fe2dab0ea3c |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | I239.L592 / AD239.L677 | D240.L476 | I239 六列原签 7ce0fe9c1d49 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | I239.L593 / AD239.L678 | D240.L477 | I239 六列原签 9b4070a1e8f6 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | I239.L594 / AD239.L679 | D240.L478 | I239 六列原签 6527bd146c82 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | I239.L595 / AD239.L680 | D240.L479 | I239 六列原签 fe1bd9c4a764 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | I239.L596 / AD239.L681 | D240.L480 | I239 六列原签 bc3b696cc6c8 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | I239.L597 / AD239.L682 | D240.L481 | I239 六列原签 d3e002ad7af2 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | I239.L598 / AD239.L683 | D240.L482 | I239 六列原签 559d56099eca |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | I239.L599 / AD239.L684 | D240.L483 | I239 六列原签 5e5c0db78dc4 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | I239.L600 / AD239.L685 | D240.L484 | I239 六列原签 9f9561fa100e |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | I239.L601 / AD239.L686 | D240.L485 | I239 六列原签 47cb04fdc6b3 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | I239.L602 / AD239.L687 | D240.L486 | I239 六列原签 c4010ea7ecc7 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | I239.L603 / AD239.L688 | D240.L487 | I239 六列原签 44e0ea0293dc |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | I239.L604 / AD239.L689 | D240.L488 | I239 六列原签 bff91a6b9194 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | I239.L605 / AD239.L690 | D240.L489 | I239 六列原签 99229358d039 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | I239.L606 / AD239.L691 | D240.L490 | I239 六列原签 fb835ec0ea9f |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | I239.L607 / AD239.L692 | D240.L491 | I239 六列原签 0b43dec089d8 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | I239.L608 / AD239.L693 | D240.L492 | I239 六列原签 918d76bcace9 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | I239.L609 / AD239.L694 | D240.L493 | I239 六列原签 ca0049b873b2 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | I239.L610 / AD239.L695 | D240.L494 | I239 六列原签 565548a71860 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | I239.L611 / AD239.L696 | D240.L495 | I239 六列原签 c60e1bbd056e |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | I239.L612 / AD239.L697 | D240.L496 | I239 六列原签 81332e1d74ee |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | I239.L613 / AD239.L698 | D240.L497 | I239 六列原签 3da48866ed7e |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | I239.L614 / AD239.L699 | D240.L498 | I239 六列原签 017a047a8f7c |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | I239.L615 / AD239.L700 | D240.L499 | I239 六列原签 74ca2d4ef646 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | I239.L616 / AD239.L701 | D240.L500 | I239 六列原签 3eac5a950af2 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | I239.L617 / AD239.L702 | D240.L501 | I239 六列原签 051998b1ea9f |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | I239.L618 / AD239.L703 | D240.L502 | I239 六列原签 bdb1141655e8 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | I239.L619 / AD239.L704 | D240.L503 | I239 六列原签 58925775b6dd |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | I239.L620 / AD239.L705 | D240.L504 | I239 六列原签 482dfbbd217c |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | I239.L621 / AD239.L706 | D240.L505 | I239 六列原签 48754d93a69b |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | I239.L622 / AD239.L707 | D240.L506 | I239 六列原签 18f4c09443ed |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | I239.L623 / AD239.L708 | D240.L507 | I239 六列原签 16c9dd63037d |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | I239.L624 / AD239.L709 | D240.L508 | I239 六列原签 ad64b9d1673c |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | I239.L625 / AD239.L710 | D240.L509 | I239 六列原签 355e758d60a4 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | I239.L626 / AD239.L711 | D240.L510 | I239 六列原签 fe4792ea37d4 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | I239.L627 / AD239.L712 | D240.L511 | I239 六列原签 0d74819a1c5a |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | I239.L628 / AD239.L713 | D240.L512 | I239 六列原签 2c0f4d6851d8 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | I239.L629 / AD239.L714 | D240.L513 | I239 六列原签 937aba98d184 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | I239.L630 / AD239.L715 | D240.L514 | I239 六列原签 4794afac4da0 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | I239.L631 / AD239.L716 | D240.L515 | I239 六列原签 85cd230dbb6e |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | I239.L632 / AD239.L717 | D240.L516 | I239 六列原签 23c47644a39e |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | I239.L633 / AD239.L718 | D240.L517 | I239 六列原签 c767857c8fb3 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | I239.L634 / AD239.L719 | D240.L518 | I239 六列原签 eda2ff79c01b |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | I239.L635 / AD239.L720 | D240.L519 | I239 六列原签 bec05f7e5b7e |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | I239.L636 / AD239.L721 | D240.L520 | I239 六列原签 6b145385de2b |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | I239.L637 / AD239.L722 | D240.L521 | I239 六列原签 f147ff383a51 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | I239.L638 / AD239.L723 | D240.L522 | I239 六列原签 52ea8647b8d8 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | I239.L639 / AD239.L724 | D240.L523 | I239 六列原签 b3aabcedbf20 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | I239.L640 / AD239.L725 | D240.L524 | I239 六列原签 e471079ac4f1 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | I239.L641 / AD239.L726 | D240.L525 | I239 六列原签 edcee28e8d6b |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | I239.L642 / AD239.L727 | D240.L526 | I239 六列原签 09931545343c |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | I239.L643 / AD239.L728 | D240.L527 | I239 六列原签 a1d9643a21d9 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | I239.L644 / AD239.L729 | D240.L528 | I239 六列原签 966885d837c4 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | I239.L645 / AD239.L730 | D240.L529 | I239 六列原签 7a1c017fd89b |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | I239.L646 / AD239.L731 | D240.L530 | I239 六列原签 f1e7bc2379e3 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | I239.L647 / AD239.L732 | D240.L531 | I239 六列原签 ea5d5f8c0e97 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | I239.L648 / AD239.L733 | D240.L532 | I239 六列原签 e7d262700193 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | I239.L649 / AD239.L734 | D240.L533 | I239 六列原签 b3353387bf81 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | I239.L650 / AD239.L735 | D240.L534 | I239 六列原签 0bd3689aada3 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | I239.L651 / AD239.L736 | D240.L535 | I239 六列原签 bae16aa152b3 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | I239.L652 / AD239.L737 | D240.L536 | I239 六列原签 e49fda9502f1 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | I239.L653 / AD239.L738 | D240.L537 | I239 六列原签 3504cfa98d3f |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | I239.L654 / AD239.L739 | D240.L538 | I239 六列原签 0ac2d9bdc141 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | I239.L655 / AD239.L740 | D240.L539 | I239 六列原签 aaa81a474e28 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | I239.L656 / AD239.L741 | D240.L540 | I239 六列原签 305cf744885b |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | I239.L657 / AD239.L742 | D240.L541 | I239 六列原签 c62677504a7a |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | I239.L658 / AD239.L743 | D240.L542 | I239 六列原签 f205638f5fff |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | I239.L659 / AD239.L744 | D240.L543 | I239 六列原签 5e81ad860724 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | I239.L660 / AD239.L745 | D240.L544 | I239 六列原签 85e8f3615a38 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | I239.L661 / AD239.L746 | D240.L545 | I239 六列原签 912fa25b4fc3 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | I239.L662 / AD239.L747 | D240.L546 | I239 六列原签 1fb675249032 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | I239.L663 / AD239.L748 | D240.L547 | I239 六列原签 70cb56942783 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | I239.L664 / AD239.L749 | D240.L548 | I239 六列原签 d7cb09ef8c26 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | I239.L665 / AD239.L750 | D240.L549 | I239 六列原签 b9cf1009ce0a |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | I239.L666 / AD239.L751 | D240.L550 | I239 六列原签 fa4cb21d8cd8 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | I239.L667 / AD239.L752 | D240.L551 | I239 六列原签 09f9009b637f |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | I239.L668 / AD239.L753 | D240.L552 | I239 六列原签 446502c225f6 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | I239.L669 / AD239.L754 | D240.L553 | I239 六列原签 3bfd9e09cec2 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | I239.L670 / AD239.L755 | D240.L554 | I239 六列原签 6a2465ea5049 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | I239.L671 / AD239.L756 | D240.L555 | I239 六列原签 1b460516abc2 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | I239.L672 / AD239.L757 | D240.L556 | I239 六列原签 e3facf9ae406 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | I239.L673 / AD239.L758 | D240.L557 | I239 六列原签 f05c96eff2ad |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | I239.L674 / AD239.L759 | D240.L558 | I239 六列原签 9cff4b6b1b13 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | I239.L675 / AD239.L760 | D240.L559 | I239 六列原签 7486b0bb88c4 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | I239.L676 / AD239.L761 | D240.L560 | I239 六列原签 67f9907ebcc2 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | I239.L677 / AD239.L762 | D240.L561 | I239 六列原签 d69a304db211 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | I239.L678 / AD239.L763 | D240.L562 | I239 六列原签 cad54042e411 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | I239.L679 / AD239.L764 | D240.L563 | I239 六列原签 5683e968a9ad |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | I239.L680 / AD239.L765 | D240.L564 | I239 六列原签 6f02b854cf2d |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | I239.L681 / AD239.L766 | D240.L565 | I239 六列原签 0c15f03ff490 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | I239.L682 / AD239.L767 | D240.L566 | I239 六列原签 38aa7bc51e24 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | I239.L683 / AD239.L768 | D240.L567 | I239 六列原签 3264b19d4321 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | I239.L684 / AD239.L769 | D240.L568 | I239 六列原签 00ff33ab7c55 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | I239.L685 / AD239.L770 | D240.L569 | I239 六列原签 bf59b839b988 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | I239.L686 / AD239.L771 | D240.L570 | I239 六列原签 f88d35b49331 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | I239.L687 / AD239.L772 | D240.L571 | I239 六列原签 eb971af52f30 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | I239.L688 / AD239.L773 | D240.L572 | I239 六列原签 ccac933bf316 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | I239.L689 / AD239.L774 | D240.L573 | I239 六列原签 f413ff63b789 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | I239.L690 / AD239.L775 | D240.L574 | I239 六列原签 e42a5ecdde53 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | I239.L691 / AD239.L776 | D240.L575 | I239 六列原签 1a4154d1ab31 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | I239.L692 / AD239.L777 | D240.L576 | I239 六列原签 c043f714ad65 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | I239.L693 / AD239.L778 | D240.L577 | I239 六列原签 09e3aba7528e |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | I239.L694 / AD239.L779 | D240.L578 | I239 六列原签 aab6e8e8897b |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | I239.L695 / AD239.L780 | D240.L579 | I239 六列原签 a41010df1a92 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | I239.L696 / AD239.L781 | D240.L580 | I239 六列原签 bfdb2c22a3c8 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | I239.L697 / AD239.L782 | D240.L581 | I239 六列原签 7fb1a5bcead0 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | I239.L698 / AD239.L783 | D240.L582 | I239 六列原签 b61bcb9b00ef |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | I239.L699 / AD239.L784 | D240.L583 | I239 六列原签 c28d5ed43444 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | I239.L700 / AD239.L785 | D240.L584 | I239 六列原签 8377da6b6016 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | I239.L701 / AD239.L786 | D240.L585 | I239 六列原签 2c00d6cfa2dd |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | I239.L702 / AD239.L787 | D240.L586 | I239 六列原签 b0aae3caa1d8 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | I239.L703 / AD239.L788 | D240.L587 | I239 六列原签 de7cd85cc0af |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | I239.L704 / AD239.L789 | D240.L588 | I239 六列原签 0c97db9e04ff |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | I239.L705 / AD239.L790 | D240.L589 | I239 六列原签 fd214784851f |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | I239.L706 / AD239.L791 | D240.L590 | I239 六列原签 3decf9e9098a |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | I239.L707 / AD239.L792 | D240.L591 | I239 六列原签 257f5fa2664b |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | I239.L708 / AD239.L793 | D240.L592 | I239 六列原签 a07078518524 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | I239.L709 / AD239.L794 | D240.L593 | I239 六列原签 a333276f7062 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | I239.L710 / AD239.L795 | D240.L594 | I239 六列原签 3f4f87e063b1 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | I239.L711 / AD239.L796 | D240.L595 | I239 六列原签 47a15960ab1c |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | I239.L712 / AD239.L797 | D240.L596 | I239 六列原签 ccb7166498e3 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | I239.L713 / AD239.L798 | D240.L597 | I239 六列原签 23b594b0e4dd |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | I239.L714 / AD239.L799 | D240.L598 | I239 六列原签 17a2b2e6b5a1 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | I239.L715 / AD239.L800 | D240.L599 | I239 六列原签 af8a1c0ab0d9 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | I239.L716 / AD239.L801 | D240.L600 | I239 六列原签 f67d2f383f75 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | I239.L717 / AD239.L802 | D240.L601 | I239 六列原签 a89dc1cf0bd9 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | I239.L718 / AD239.L803 | D240.L602 | I239 六列原签 c4c3728ed150 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | I239.L719 / AD239.L804 | D240.L603 | I239 六列原签 8182ff427bc4 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | I239.L720 / AD239.L805 | D240.L604 | I239 六列原签 1e3075f22693 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | I239.L721 / AD239.L806 | D240.L605 | I239 六列原签 23103f5ea63d |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | I239.L722 / AD239.L807 | D240.L606 | I239 六列原签 71b8c0cf56f3 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | I239.L723 / AD239.L808 | D240.L607 | I239 六列原签 067361819af5 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | I239.L724 / AD239.L809 | D240.L608 | I239 六列原签 06d5f16b9bb7 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | I239.L725 / AD239.L810 | D240.L609 | I239 六列原签 2771631ac2c7 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | I239.L726 / AD239.L811 | D240.L610 | I239 六列原签 3cd5e3a1a8db |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | I239.L727 / AD239.L812 | D240.L611 | I239 六列原签 71a450598bf5 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | I239.L728 / AD239.L813 | D240.L612 | I239 六列原签 67e587d3cb0b |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | I239.L729 / AD239.L814 | D240.L613 | I239 六列原签 f7ea4a4f412f |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | I239.L730 / AD239.L815 | D240.L614 | I239 六列原签 9887cdb1b266 |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | I239.L731 / AD239.L816 | D240.L615 | I239 六列原签 6656eef1ffd8 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | I239.L732 / AD239.L817 | D240.L616 | I239 六列原签 2d3f79397197 |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | I239.L733 / AD239.L818 | D240.L617 | I239 六列原签 f55fb557de58 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | I239.L734 / AD239.L819 | D240.L618 | I239 六列原签 b0eba3233382 |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | I239.L735 / AD239.L820 | D240.L619 | I239 六列原签 7f1557b32d74 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭 | I239.L736 / AD239.L821 | D240.L620 | I239 六列原签 e3375957214e |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证 | I239.L737 / AD239.L822 | D240.L621 | I239 六列原签 c70703d5385e |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 维持已闭 | I239.L738 / AD239.L823 | D240.L622 | I239 六列原签 c24751b091b6 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 维持已闭 | I239.L739 / AD239.L824 | D240.L623 | I239 六列原签 f9e416ebd579 |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证 | I239.L740 / AD239.L825 | D240.L624 | I239 六列原签 4a0f25d70b2f |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭 | 维持已闭 | I239.L741 / AD239.L826 | D240.L625 | I239 六列原签 22695ddf3926 |
| MyOS2:234:U234-01 | 维持技术待证 | 维持技术待证 | I239.L742 / AD239.L827 | D240.L626 | I239 六列原签 926dc275ee5f |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持已闭 | 维持已闭 | I239.L743 / AD239.L828 | D240.L627 | I239 六列原签 c582d9034337 |
| MyOS2:235:U235-01 | 维持技术待证 | 维持技术待证 | I239.L744 / AD239.L829 | D240.L628 | I239 六列原签 aa02eae55c44 |
| MyOS2:236:U236-01 | 维持技术待证 | 维持技术待证 | I239.L745 / AD239.L830 | D240.L629 | I239 六列原签 931ddbdcc239 |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 维持已闭 | 维持已闭 | I239.L746 / AD239.L831 | D240.L630 | I239 六列原签 651027d5d3e2 |
| MyOS2:237:U237-01 | 维持技术待证 | 维持技术待证 | I239.L747 / AD239.L832 | D240.L631 | I239 六列原签 abf6b765fcb8 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 维持已闭 | 维持已闭 | I239.L748 / AD239.L833 | D240.L632 | I239 六列原签 03484388e541 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 维持已闭 | 维持已闭 | I239.L749 / AD239.L834 | D240.L633 | I239 六列原签 36857cac2c92 |
| MyOS2:238:U238-01 | 维持技术待证 | 维持技术待证 | I239.L750 / AD239.L835 | D240.L634 | I239 六列原签 f8b93dd827e1 |
| MyOS2:239:U239-01 | 维持技术待证 | 本批新增技术待证 | I239.L751 / AD239.L836 | D240.L635 | I239 六列原签 a451a9c448b5 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01 | 本次签闭 | 本批新增开放文档 | I239.L752 / AD239.L837 | D240.L636、D240.L911–929 | I239 六列原签 d146d5212cd2 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02 | 本次签闭 | 本批新增开放文档 | I239.L753 / AD239.L838 | D240.L637、D240.L930–949 | I239 六列原签 225d630b01dd |
| MyOS2:240:U240-01 | 本批新增技术待证 | 作者具名首登 | FIRST240.L10 | D240.L950-970 | C310.L551、89 门 304 判据、两图三案 |

D00-239 签 CLOSED，两成员 R239-01、R239-02 各自闭签。D00-240 签 EMPTY，新开放成员 0。作者原冻 131/2/90/223，独审后 133/0/90/223。

## 本人实读与末签

本人实读 MyOS2 16 项、MA 1.1-r10.359 共用全文及配套、Mne 指定局部，共 28 项。本人逐段收齐后另次确认，13 段中的最后一段在原生 100 收至 L572，105 独立确认。本人读账 SHA 452587714a9b。作者末段为 94，另次 99 确认；其 C310、AD239、K239 实读均先于本批首次 G00。

| 序 | 原件 | 固定版本 | 实读窗 · 含尾 SHA | 本人原生序号 |
| --- | --- | --- | --- | --- |
| 01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 66a504e80238 | L1–610 · 199d80aca4e3 | 40/45/50 |
| 02 | agent-workspace/README.md | 66a504e80238 | L1–52 · 3eacc59b473a | 50/55 |
| 03 | agent-workspace/conventions.md | 66a504e80238 | L1–63 · 78cf52c177ed | 55 |
| 04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 66a504e80238 | L1–117 · 3a38f239f4a8 | 55 |
| 05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 66a504e80238 | L1–108 · 87611ad53e68 | 55 |
| 06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 66a504e80238 | L1–41 · 9fbdaf9a174b | 55/60 |
| 07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 66a504e80238 | L1–45 · 3c4665950f27 | 60 |
| 08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 66a504e80238 | L1–79 · a60f26834a71 | 60 |
| 09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 66a504e80238 | L1–68 · 4170527390d2 | 60 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 66a504e80238 | L1–58 · e2f8e1ad062d | 60 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 66a504e80238 | L1–65 · 256e51a561a5 | 60 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 66a504e80238 | L1–68 · 94610f2cbccc | 60/65 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 66a504e80238 | L1–140 · b48ecd092860 | 65 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 66a504e80238 | L1–59 · 078c013e797e | 65 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 66a504e80238 | L1–67 · 15df133f06ce | 65/70 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 66a504e80238 | L1–122 · 5663f6a293fe | 70 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | L1–17 · 747381e11a89 | 70 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | L1–35 · d93ef66c34dc | 70/75 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | L1–33 · 2895ff5b585b | 75 |
| 20 | current/behavior-guidance-entry.md | b234c6c91a2e | L1–49 · b6f90a7ded46 | 75 |
| 21 | agent-guidance/model-registry.md | b234c6c91a2e | L1–94 · d028276fd654 | 75/80 |
| 22 | README.md | 273f02080353 | L1–44 · 6470d9888f7e | 80 |
| 23 | commands/receive-mnemosyne-handoff.md | 273f02080353 | L1–86 · 27c9c8ae49f3 | 80 |
| 24 | current/human-approved-spec.md | 273f02080353 | L186–205 · 2bdde7d5727a | 80 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | L445–595 · cac638b16b60 | 80/85 |
| 26 | 07-review-kit.tar.gz!README.md | 590e4eb16508 | L1–19 · 2022395d8ee4 | 85 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | L1–94 · 8a04c2610fe0 | 85 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md | 590e4eb16508 | L1–572 · c875594cc212 | 85/90/95/100 |

C310、同轮 AD239 与 K239 均从 66a504e80238 重开。对应 Blob 分别为 40856dda4f63、72ff0816e4c4、7bd265f3f370，含尾 SHA 分别为 591ff815d05d、61e043d68efb、067a651bda92。I239 原件 96396 字节、805 行，在 AD239 零起字节 3986 唯一出现，内 L1–805 对应外 L86–890，原 SHA 695621c57499。本人以表内七次完整实物返回计读。

| 发令原件实读物理窗 | 含尾 SHA | 本人序号 | UTC · 原生事件 SHA |
| --- | --- | --- | --- |
| C310.L1–235 | 4cdffca0863c | 128 | 2026-12-26T15:51:17.752Z · 755bebeac843 |
| C310.L236–460 | 9087f1a634c9 | 133 | 2026-12-26T15:51:21.720Z · e41d1650e25b |
| C310.L461–652 | 0e316a67d41f | 138 | 2026-12-26T15:51:26.050Z · 9969f11310f8 |
| AD239.L1–300 | e355cb01a699 | 143 | 2026-12-26T15:51:30.918Z · 7636df5f2d2f |
| AD239.L301–600 | 5c092163d4f9 | 148 | 2026-12-26T15:51:35.212Z · 4cafe9760233 |
| AD239.L601–890 | 0e832c5e3e83 | 153 | 2026-12-26T15:51:39.134Z · 1a80c6080da1 |
| K239.L1–191 | 067a651bda92 | 172 | 2026-12-26T15:53:26.396Z · 9de5db8730dd |

作者 M 签前原生 P13 为 531，UTC 2026-12-26T15:35:34.857Z，事件 4211b81a6c77。本席签前 P13 取自原生 455，UTC 2026-12-26T16:03:56.464Z，事件 5956345f40c1。按输入、缓存输入、缓存写入、输出、推理输出、总数计，本席累计 7902965/7516069/0/30145/4386/7933110，最近 170077/167345/0/541/282/170618。可见最高单次输入 249271，可见窗口 258400。

独立审查签署　MYOS2-LEAD-002-CODEX-REVIEW-240　01a2b30a-e7cd-74e1-8e5f-76e5a24b9ced　gpt-6.2-astra / max　UNATTESTED　2026-12-27T00:06:28.951981+08:00（上海）。
