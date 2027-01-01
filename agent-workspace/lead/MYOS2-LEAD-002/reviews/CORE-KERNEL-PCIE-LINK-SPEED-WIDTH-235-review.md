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
- agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/evidence.md
open_questions:
- U235-01 待 Owner 另授指定构建、端口及同一采集时点的观察范围，并取得三个有名链路寄存器与直接消费者的对应原证。
- 其余 84 项技术门维持各自初发范围、证据及重开条件。
followup_id: CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b0aa-f251-7f13-942b-d99dc2c13315
    canonical: MYOS2-LEAD-002-CODEX-EXEC-95
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b0c5-60f3-7630-8219-5d6d95684ac8
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-235
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b0d9-1116-7cc0-8aa2-84b631a5adb6
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-236
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-95
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-235
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-236
published_by: MYOS2-A-X17
reviewed_exec_short12: 86f1323a969d
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
author_P6: 13/13/0
independent_recheck_P6: 13/13/0
independent_report_sha256_short12: b31bf20164ce
designed_contract_sha256_short12: 58e0008adf07
D00: []
closed_items:
- R234-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第235批独立技术裁定与主线采纳

第 235 批 PCIe 链路速率与宽度的有界源码模型通过。两图各 132 格，作者及独审 P6 均为 13/13/0。五个旧图格已各自找到唯一正确的具名签行，R234-01 签闭，D00-234 另签闭。正式裁定 PASS_PENDING_LOCAL，审后 128/0/85/213。

本席具名独审原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-95 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8085241318)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-235 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-236 提交[后继合同](../306-kernel-pci-bar-slot-layout-contract.md)。

以下为独审原件，SHA-256 短12 为 `b31bf20164ce`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235
batch: 235
record_type: independent_review_original
evidence_class: 固定头文件、实发六件、原图和具名历史签词的独立复核
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-235
reviewer_task_id: 01a2b0c5-60f3-7630-8219-5d6d95684ac8
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T13:33:38.629+08:00'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec: 86f1323a969d
exec_parent: 18df5fdb3297
released_lead: 5921852b2a59
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
closed_items:
- R234-01
D00: []
D00_233: CLOSED_BY_REVIEW_234
D00_234: CLOSED_BY_REVIEW_235
D00_235: EMPTY
author_P6: 13/13/0
recheck_P6: 13/13/0
P1: PASS
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- U235-01 待 Owner 另授指定构建、端口及同一采集时点的观察范围，并取得三个有名链路寄存器与直接消费者的对应原证。
- 其余 84 项技术门维持各自初发范围、证据及重开条件。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-extended-capability-headers234-reviewed-pcie-link-speed-width235.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/evidence.md
source_versions: 下表依固定提交、原 Blob 和具名首笔定位。
source_ranges: 物理行两端及原行尾均计入。原字节和保序紧凑 UTF-8 JSON 类型值各用 SHA-256 短12。
author_frozen:
- 127
- 1
- 85
- 213
after_review:
- 128
- 0
- 85
- 213
---

# 第 235 批 PCIe 链路速率与宽度独立裁定

第 235 批 PCIe 链路速率与宽度的有界源码模型通过。两图各 132 格，作者及独审 P6 均为 13/13/0。五个旧图格已各自找到唯一正确的具名签行，R234-01 签闭，D00-234 另签闭。正式裁定 PASS_PENDING_LOCAL，审后 128/0/85/213。

技术裁定 PASS_BOUNDED_SOURCE_MODEL 适用于合同十一组给定输入。正式裁定 PASS_PENDING_LOCAL。台账四数依次为已闭文档、开放文档、技术待证和限定 ID 总数。

## 五个原图格的前审归属与两项签闭

D234.L423 的旧数组为 2026/1/0/0 · 142d3a45fca2，旧原键为 /retained_closed/R231_01/remap。先打开各下标的 cell 和 review，再从各自初发图复得原方向、次数、条件与有类型值。以图名、格键、实格行和保序值逐行检索 I233，每格恰好匹配一条签行。

| 下标 · 旧图物理窗 | 格键 · 保序值 SHA | 方向 / 次数 | 旧内外行 · 含尾 SHA | 按格身份选出的内外行 · 含尾 SHA | 上批逐格裁定 | D235 新行 · 行 SHA / 类型值 SHA |
| --- | --- | --- | --- | --- | --- | --- |
| 0 · A226.L152 | /projections/P09/E10 · cc67e3904f1d | create_done → observed / 1 | I233.L443 / AD233.L530 · 5daec9a2f9ec | I233.L442 / AD233.L529 · f009611251b4 | I234.L82 / AD234.L167 | L454 · 81d3aba7adb2/a50a146e2328 |
| 1 · A227.L61 | /cells/V01/E01 · c093c456561c | entry → scan / 1 | I233.L444 / AD233.L531 · 4f3aa6857098 | I233.L443 / AD233.L530 · 5daec9a2f9ec | I234.L83 / AD234.L168 | L455 · e27241d12aee/3d6e3791c7ad |
| 2 · A227.L62 | /cells/V01/E02 · 214283e91e18 | scan → range / 0 | I233.L445 / AD233.L532 · 12d46abf7511 | I233.L444 / AD233.L531 · 4f3aa6857098 | I234.L84 / AD234.L169 | L456 · 4d77c1d9bd37/1bf7aac9d9b8 |
| 3 · A227.L63 | /cells/V01/E03 · b3e3cc405172 | scan → done / 1 | I233.L446 / AD233.L533 · 73942925de7e | I233.L445 / AD233.L532 · 12d46abf7511 | I234.L85 / AD234.L170 | L457 · 84952626486c/9b6960647fd2 |
| 4 · A228.L152 | /cells/V08/E10 · 233000f7aa34 | margin → done / 1 | I233.L447 / AD233.L534 · 01ba4719c80b | I233.L446 / AD233.L533 · 73942925de7e | I234.L86 / AD234.L171 | L458 · 99fa3a7d6211/378dd27e416a |

首四个旧指针取到下一格，第五个旧指针的原字节仅为 LF。旧窗 I233.L443–447 与 AD233.L530–534 均为 174/5/0/0 · d2e379dbe579，正确窗 I233.L442–446 与 AD233.L529–533 均为 217/5/0/0 · 8a23350c9bb5。旧图 P09/E10 为第三次顶层查询接续，V01/E02 在首守卫因零项停止，V08/E10 到达折半终点。R231-01 保留 I232.L704 的具名闭词。

R234FIRST 在 2026-12-26T12:12:35.502+08:00 首登，整件 4758/174/0/0 · 23e6d2b65c72。五项 /rows/0 至 /rows/4 的原错行和纠正行与上述独立查找一致。I233 逐字嵌于 AD233.L88–983，起始字节 3887。I234 逐字嵌于 AD234.L86–872，起始字节 4005，整件 86539/787/0/0 · 77d35209fa8d。字节偏移从零起。

| 原签行 | 发表外层 | 行 SHA | 署名 | 原生实例 | 原签时（上海） |
| --- | --- | --- | --- | --- | --- |
| I233.L896 | AD233.L983 | 98229210bda6 | MYOS2-LEAD-002-CODEX-REVIEW-233 | 01a2b054-b787-7681-81ab-3d1056f227a6 | 2026-12-26T11:25:34.542+08:00 |
| I234.L787 | AD234.L872 | c6b2a8f7bfc2 | MYOS2-LEAD-002-CODEX-REVIEW-234 | 01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0 | 2026-12-26T12:19:26.415+08:00 |

逐项核 I234.L76、82–86、88、90、729 及末签 L787 与发表外层。D235.L452 保存汇总，L454–458 分别保存五项补正。T、E、M 均从本人实签的 D235.L490 重开。以下为三个后签件的真实消费位置，同一物理行内用下标和键区分。

| D235 补正键 | 原格定义或调用旁证数 | T 取用行 | E 取用行 | M 取用行 |
| --- | --- | --- | --- | --- |
| /R234_01_repair/rows/0 | 5 | L29 | L29 | L29 |
| /R234_01_repair/rows/1 | 2 | L29 | L29 | L29 |
| /R234_01_repair/rows/2 | 4 | L29 | L29 | L29 |
| /R234_01_repair/rows/3 | 4 | L29 | L29 | L29 |
| /R234_01_repair/rows/4 | 9 | L29 | L29 | L29 |

R234-01 单独签闭。D235 的五个补正项分别保存实发错指与正确签行，图格身份、两层签字、具名首笔和三个后签件消费全部相符。作者冻结状态为 REPAIRED_PENDING_INDEPENDENT_REVIEW，本次独审签成 CLOSED_BY_REVIEW_235。

D00-234 单独签闭，CLOSED_BY_REVIEW_235。I234.L28–32 的原清单只有 R234-01，L729 为该项首退，L731 单列 D00，L787 为同一独审署名。D235.L450 保留作者审前状态。根据前一条独立闭词，本次签闭 D00-234。D00-235 名下开放文档为零。

## 能力、当前状态与支持向量

固定 time 的 REG 为 mykernel/include/uapi/asm-generic/pci_regs.h，DEV 为 mykernel/include/linux/device/pci.h。REG.L533–541、565–578、676–683 给出三个有名寄存器、字段和位掩码。C、S、V 在同一题给能力起点分别取 +0x0c、+0x12、+0x2c，各输入独立。YT.L17、19 和 UX.L24、27 确定 u16、u32 的底层无符号类型。本题在 32 位 int 的模型下计算，C/V 位运算得 unsigned int，S 从 unsigned short 提升为 int。

由标量掩码 0x0f 与 0x03f0 分别取速率码与六位宽度，再用除以 16 取余 64 回算宽度。V 对六个有名掩码独立测试，再逐位数位展开核对。DEV.L475–480 的 int 枚举值为 0x14 至 0x19。对应 GT/s 为 2.5、5.0、8.0、16.0、32.0、64.0。其原 DWORD 位号为 1 至 6，REG.L535–540 注释的向量内序号为 0 至 5。其余原位保留 v & 0xffffff81。DRV.L259–267 与 L269–277 两组换算逐行均在注释中。

DEV.L442–452 给宽度 0 的保留名称，以及 1、2、4、8、12、16、32 七个正宽度。状态宽度或能力宽度的其他六位数保留原数。给定 S 且速率有名、V 已给时计算成员关系。两宽度均为给定的有名正值时计算协商宽度 ≤ 能力宽度。表内“缺”表示角色未给，“待定”表示比较前提尚缺，∅ 表示 V 已给且有名集合为空。

| 案 | 给定 C / S / V | C 速率码 / 最大宽度 | S 速率码 / 协商宽度 | V 有名码升序 | V 其余原位 | 成员 / 宽度关系 | 各图格/经过格/零格/次数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 0x11 / 0x11 / 0x2 | 1 / 1 | 1 / 1 | 1 | 0x0 | 真 / 真 | 12/12/0/12 |
| V02 | 0x106 / 0x84 / 0x52 | 6 / 16 | 4 / 8 | 1/4/6 | 0x0 | 真 / 真 | 12/12/0/14 |
| V03 | 0xc3 / 0x203 / 0x24 | 3 / 12 | 3 / 32 | 2/5 | 0x0 | 假 / 假 | 12/12/0/13 |
| V04 | — / 0xfc07 / 0x101 | 缺 / 缺 | 7 / 0 | ∅ | 0x101 | 待定 / 待定 | 12/4/8/4 |
| V05 | 0xffffffff / — / — | 15 / 63 | 缺 / 缺 | 缺 | 缺 | 待定 / 待定 | 12/2/10/2 |
| V06 | — / 0x310 / — | 缺 / 缺 | 0 / 49 | 缺 | 缺 | 待定 / 待定 | 12/2/10/2 |
| V07 | 0xf0000205 / 0xa0c5 / 0x8000017e | 5 / 32 | 5 / 12 | 1/2/3/4/5/6 | 0x80000100 | 真 / 真 | 12/12/0/17 |
| V08 | — / — / 0x8 | 缺 / 缺 | 缺 / 缺 | 3 | 0x0 | 待定 / 待定 | 12/3/9/3 |
| V09 | 0x22 / 0x42 / — | 2 / 2 | 2 / 4 | 缺 | 缺 | 待定 / 假 | 12/8/4/8 |
| V10 | 0x84 / 0x86 / 0x0 | 4 / 8 | 6 / 8 | ∅ | 0x0 | 假 / 真 | 12/10/2/10 |
| V11 | 0x33 / 0x33 / 0x3 | 3 / 3 | 3 / 3 | 1 | 0x1 | 假 / 待定 | 12/10/2/10 |

V03 的两项比较都实际经过一次，结果均为假。V04 的协商宽度 0 命中 PCIE_LNK_WIDTH_RESRV。V07 的六个速率原位都设置，协商宽度 12 命中 PCIE_LNK_X12。V10 给定 V=0，成员关系为假。V11 的 C、S 速率码 3 对应 8.0 GT/s，V=3 仅给出 2.5 GT/s，并保留位 0。两个宽度 3 均超出有名正值集合。

## 两图逐格与原样本

| 边及真实方向 | B 箭头行 | 全量格/经过格/零格/次数 | 三案格/经过格/零格/次数 |
| --- | --- | --- | --- |
| E01　C_input → C_speed_code | 37 | 11/8/3/8 | 3/2/1/2 |
| E02　C_speed_code → C_speed_name | 49 | 11/7/4/7 | 3/2/1/2 |
| E03　C_input → C_max_width | 61 | 11/8/3/8 | 3/2/1/2 |
| E04　S_input → S_speed_code | 73 | 11/9/2/9 | 3/3/0/3 |
| E05　S_speed_code → S_speed_name | 85 | 11/7/4/7 | 3/2/1/2 |
| E06　S_input → S_width_code | 97 | 11/9/2/9 | 3/3/0/3 |
| E07　S_width_code → S_width_name | 109 | 11/7/4/7 | 3/3/0/3 |
| E08　V_input → V_named_mask | 121 | 11/8/3/8 | 3/3/0/3 |
| E09　V_named_mask → V_modes | 133 | 11/6/5/14 | 3/2/1/8 |
| E10　V_modes → V_highest_named | 145 | 11/6/5/6 | 3/2/1/2 |
| E11　SV_inputs → S_in_V | 157 | 11/6/5/6 | 3/2/1/2 |
| E12　CS_inputs → width_within | 169 | 11/6/5/6 | 3/2/1/2 |

A 实读 /cells/案/边，B 从箭头的 id、尾端和头端解析 132 个 case_Vii 属性。逐格查候选与实际原行、案内相对字节、位段、角色、输入类型和值、终点、命名位探测、经过次数、读写与缺席原因。E11 和 E12 各有两个案内输入坐标。E09 共 14 次实际取位，分布在 6 个经过格。每图 132/87/45/95，固定 V03、V04、V07 各图 36/28/8/34。设备读写及内核写均为空。

| 格 | A 原行 · 行 SHA | B 真属性 · 箭头 / 属性行 · 行 SHA | A / B 保序类型值 SHA | 实际次数 |
| --- | --- | --- | --- | --- |
| V03/E01 | L77 · 2c3b3eb81557 | E01/case_V03 · L37 / L40 · ef339617baea | 3ccbadf6422f / 3ccbadf6422f | 1 |
| V03/E02 | L78 · a961f98ff2f0 | E02/case_V03 · L49 / L52 · 654b3aed4a09 | 0974c2ef7d66 / 0974c2ef7d66 | 1 |
| V03/E03 | L79 · 3b42effffbca | E03/case_V03 · L61 / L64 · 7ada2c43f349 | ca9076bd0155 / ca9076bd0155 | 1 |
| V03/E04 | L80 · 332e7bafd25c | E04/case_V03 · L73 / L76 · 29bb6770c08e | ee3f21282e55 / ee3f21282e55 | 1 |
| V03/E05 | L81 · 4ee63130c8e3 | E05/case_V03 · L85 / L88 · 8ee7ea68f7ce | 2425b81b62c2 / 2425b81b62c2 | 1 |
| V03/E06 | L82 · aab130c89b51 | E06/case_V03 · L97 / L100 · 3fc15ff1850d | 0efa429a0227 / 0efa429a0227 | 1 |
| V03/E07 | L83 · 944a03cba7f7 | E07/case_V03 · L109 / L112 · a61b2e737a34 | 45fb480121b2 / 45fb480121b2 | 1 |
| V03/E08 | L84 · 8f7ff3c822e3 | E08/case_V03 · L121 / L124 · 560404bcbc36 | 10ee4029f738 / 10ee4029f738 | 1 |
| V03/E09 | L85 · f016a0f9db9b | E09/case_V03 · L133 / L136 · 609fbb088f04 | fac02dc28dc1 / fac02dc28dc1 | 2 |
| V03/E10 | L86 · a19a9a49f7e7 | E10/case_V03 · L145 / L148 · efa83dc52bad | 27793c751910 / 27793c751910 | 1 |
| V03/E11 | L87 · 1a9a2acfd4a2 | E11/case_V03 · L157 / L160 · 764814e49ada | ec420344e50c / ec420344e50c | 1 |
| V03/E12 | L88 · ecb77756ff5e | E12/case_V03 · L169 / L172 · 90c7585bc62f | eba299c733d6 / eba299c733d6 | 1 |
| V04/E01 | L90 · df7a54cb7eea | E01/case_V04 · L37 / L41 · 75ffcf842d3b | 2345c5edb277 / 2345c5edb277 | 0 |
| V04/E02 | L91 · 3f49d49a7831 | E02/case_V04 · L49 / L53 · f26a160055bf | 1c3d56aa3e55 / 1c3d56aa3e55 | 0 |
| V04/E03 | L92 · 9d6e062c7e2f | E03/case_V04 · L61 / L65 · e71f25b7b1b9 | d21670cd91f1 / d21670cd91f1 | 0 |
| V04/E04 | L93 · 35444f382b49 | E04/case_V04 · L73 / L77 · 54276107aea7 | 2f58c061c898 / 2f58c061c898 | 1 |
| V04/E05 | L94 · 86d8c503d2e1 | E05/case_V04 · L85 / L89 · 6d7d4c83ff16 | 1f7c269eea55 / 1f7c269eea55 | 0 |
| V04/E06 | L95 · 386740d6e507 | E06/case_V04 · L97 / L101 · 403ebd3e3f4c | 0395681e0d96 / 0395681e0d96 | 1 |
| V04/E07 | L96 · cd918c9188f8 | E07/case_V04 · L109 / L113 · 15351c491052 | 412b48b42cfc / 412b48b42cfc | 1 |
| V04/E08 | L97 · 232378e150f7 | E08/case_V04 · L121 / L125 · fd20f5383a17 | 22b7f60d9f2a / 22b7f60d9f2a | 1 |
| V04/E09 | L98 · e556a6a1b684 | E09/case_V04 · L133 / L137 · 28df981a3139 | 8a823b8ad62e / 8a823b8ad62e | 0 |
| V04/E10 | L99 · e123c5c2d810 | E10/case_V04 · L145 / L149 · 8ec6c14c904c | 770d9aa6a574 / 770d9aa6a574 | 0 |
| V04/E11 | L100 · 7803ce5c3dfb | E11/case_V04 · L157 / L161 · db4646fb8f3d | 897c2a5b4501 / 897c2a5b4501 | 0 |
| V04/E12 | L101 · 7e755722233b | E12/case_V04 · L169 / L173 · bc6bc8c2a06f | 3b11c8563dba / 3b11c8563dba | 0 |
| V07/E01 | L129 · 9563ed96fb17 | E01/case_V07 · L37 / L44 · 75b7a04a84a9 | 3f5ea4b9059e / 3f5ea4b9059e | 1 |
| V07/E02 | L130 · 68dec4d659d0 | E02/case_V07 · L49 / L56 · d0d18fd8b620 | 1ba7e194ebd6 / 1ba7e194ebd6 | 1 |
| V07/E03 | L131 · 5ea45bb60961 | E03/case_V07 · L61 / L68 · 9267bf116a8e | 3ba6138e5d23 / 3ba6138e5d23 | 1 |
| V07/E04 | L132 · 1f8381937664 | E04/case_V07 · L73 / L80 · ad8ee07bb003 | 02041f876e66 / 02041f876e66 | 1 |
| V07/E05 | L133 · 5ec58ac1c7b0 | E05/case_V07 · L85 / L92 · cc7e3022df3a | e0864ad62d24 / e0864ad62d24 | 1 |
| V07/E06 | L134 · 0568af25c056 | E06/case_V07 · L97 / L104 · 431988722256 | 93941455062e / 93941455062e | 1 |
| V07/E07 | L135 · fa55a0b444d2 | E07/case_V07 · L109 / L116 · 3cb473a8bd09 | 0e5f52a14bd0 / 0e5f52a14bd0 | 1 |
| V07/E08 | L136 · fca027e1b980 | E08/case_V07 · L121 / L128 · ea50a4329f3e | 6c509fc2be78 / 6c509fc2be78 | 1 |
| V07/E09 | L137 · dc1e889c4dc1 | E09/case_V07 · L133 / L140 · e5ca6e7710c5 | d4498dc5e700 / d4498dc5e700 | 6 |
| V07/E10 | L138 · 554b7f69d193 | E10/case_V07 · L145 / L152 · b2c93af45f10 | 0c7a33c35d79 / 0c7a33c35d79 | 1 |
| V07/E11 | L139 · 0d03b0ca0024 | E11/case_V07 · L157 / L164 · a2918d83af6f | 25df06ac503b / 25df06ac503b | 1 |
| V07/E12 | L140 · 49d3c10800f4 | E12/case_V07 · L169 / L176 · ac382fbb8fdc | b78c42836dbc / b78c42836dbc | 1 |

FIRST235、D235、T235、E235、M235 各自从已签 A235 与 B235 重开三案端点以及每图 36 个实格，共 360 次后签格引用。各消费方的物理坐标、保序类型值、终点与原图相符。

## 十三槽引文与发表字节

| 槽 | 固定定义 | 源行 | E235 实引行 | 对应边 | 原句 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- | --- |
| Q01 | PCI_EXP_LNKCAP_SLS | REG.L534 | L54 | E01 | 68/1/0/2 · 59fe6438166e |
| Q02 | PCI_EXP_LNKCAP_MLW | REG.L541 | L61 | E03 | 65/1/0/2 · f484b19ad5cd |
| Q03 | PCI_EXP_LNKSTA_CLS | REG.L566 | L68 | E04 | 61/1/0/3 · 085ac78efdee |
| Q04 | PCI_EXP_LNKSTA_NLW | REG.L573 | L75 | E06 | 64/1/0/3 · 43798cfd0298 |
| Q05 | PCI_EXP_LNKSTA_NLW_SHIFT | REG.L578 | L82 | E06 | 76/1/0/2 · 4d6d538438ab |
| Q06 | PCI_EXP_LNKCAP2_SLS_2_5GB | REG.L677 | L89 | E09 | 77/1/0/2 · fbbe4b0de16f |
| Q07 | PCI_EXP_LNKCAP2_SLS_5_0GB | REG.L678 | L96 | E09 | 75/1/0/2 · eeb8c38e2060 |
| Q08 | PCI_EXP_LNKCAP2_SLS_8_0GB | REG.L679 | L103 | E09 | 75/1/0/2 · 5fe19e8b4f7f |
| Q09 | PCI_EXP_LNKCAP2_SLS_16_0GB | REG.L680 | L110 | E09 | 77/1/0/2 · 29421e33a50d |
| Q10 | PCI_EXP_LNKCAP2_SLS_32_0GB | REG.L681 | L117 | E09 | 77/1/0/2 · 193b66c776ce |
| Q11 | PCI_EXP_LNKCAP2_SLS_64_0GB | REG.L682 | L124 | E09 | 77/1/0/2 · 0b64e36f850c |
| Q12 | PCIE_LNK_X12 | DEV.L448 | L131 | E07 | 25/1/0/5 · 2cc454dc4867 |
| Q13 | PCIE_SPEED_64_0GT | DEV.L480 | L138 | E02/E05/E10 | 30/1/0/5 · 97557c628c5f |

每条正式引文的固定路径与真实符号、定义作用域、代码围栏内原行和行尾均已重核。Q12 的 enum 归属在 DEV.L442–452，Q13 在 DEV.L455–482。P6 作者与独审各为 13/13/0。

| 实发件 | Blob / 整件 SHA | B/LF/CR/TAB | 文件签行 | 上海签时 | 逐件 P6 |
| --- | --- | --- | --- | --- | --- |
| MANIFEST.md | a58f7499ead4 / f10c19eae073 | 187295/72/0/0 | L49 | 2026-12-26T13:04:27.831449+08:00 | 0/0/0 |
| kernel-pcie-link-speed-width.md | e235b8b4f25f / 7f6dcece6541 | 103334/77/0/0 | L33 | 2026-12-26T13:02:24.218509+08:00 | 0/0/0 |
| facts-and-boundaries.yaml | b530f43a3701 / 2dafe603bb29 | 219394/192/0/0 | L35 | 2026-12-26T12:53:04.666756+08:00 | 0/0/0 |
| kernel-pcie-link-speed-width-paths.dot | 43d6c8151f81 / 418fbdeb23d6 | 242778/181/0/0 | L35 | 2026-12-26T12:53:04.675525+08:00 | 0/0/0 |
| deferred-findings.yaml | 6b8123553def / 3de898fd7ce3 | 3608166/490/0/0 | L490 | 2026-12-26T13:02:23.579354+08:00 | 0/0/0 |
| evidence.md | ab83dbbe8904 / c9b508c87dd6 | 183764/140/0/34 | L34 | 2026-12-26T13:04:27.527647+08:00 | 13/13/0 |

固定执行提交 86f1323a969d 的唯一父为 18df5fdb3297。旧树 2734 个非树对象的路径、类型、模式与对象逐项保留。六个新增文件合计 4544731 字节，当前共 2740 个非树对象。对两次 G04 的活动、固定 Contents 及 API Blob 逐字重开。D 的活动和固定 Contents 使用原始响应体回退。

| 检查 | 上海时间 | PR16 issue / reviews / 行评分页 | PR17 issue / reviews / 行评分页 | 唯一正项 / 零命中负项 | 直核评论数 |
| --- | --- | --- | --- | --- | --- |
| G00 | 2026-12-26T12:48:19+08:00 | 72/0 · 1/0 · 0 | 100/100/100/100/71/0 · 30/0 · 0 | 775/2187 | 205 |
| X17 | 2026-12-26T13:11:50+08:00 | 72/0 · 1/0 · 0 | 100/100/100/100/72/0 · 30/0 · 0 | 776/2186 | 206 |
| author | 2026-12-26T13:13:06+08:00 | 72/0 · 1/0 · 0 | 100/100/100/100/72/0 · 30/0 · 0 | 776/2186 | 206 |

原 PR 正文、历史评论的 id、正文、创建及更新时间均已核同。PR17 本次只增作者回执 #8085241318。作者在自身 G04 后于 2026-12-26T13:13:51.096132+08:00 签署 STOP_WRITING，回读件短12 464102c6ea6c。独审绑定已发且停笔的六件。[作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8085241318)

## 84 个既有技术门与新首笔

按 I234.L518–729 核 212 条唯一限定 ID 的原序、六列和内外层原字节，整窗 26744/212/0/0 · 9d4a5afc33a2。前 210 项再各按真实 ID 核 I233.L630–839、AD233.L717–926 和 D234.L39–248。U234-01 取当时作者首笔，R234-01 取具名独审首笔。84 门共 61 份初发物、1068 个有序字段。逐门核原范围、授权、证据、阻断、重开和当时签署，布尔、零值、空集与缺项按原类型重开。

| 限定 ID | 原提交 · 初发窗 | 根键 | 字段数 / 根保序值 SHA | 本次比较使用的原判据 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | b1399c949365 · OD174.L51-67 | /evidence_boundaries/0 | 10 / 8f7f3b7c4389 | premises、unknown、reopen_when |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | b1399c949365 · OD174.L68-82 | /evidence_boundaries/1 | 10 / dd82110248ee | premises、unknown、reopen_when |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 3221fd6694e9 · OD175.L527-546 | /evidence_boundaries/0 | 11 / f61fb0ce4690 | premises、unknown、reopen_when |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 3221fd6694e9 · OD175.L547-562 | /evidence_boundaries/1 | 10 / 47066cde47cb | premises、unknown、reopen_when |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | bebc77514916 · OD176.L474-493 | /evidence_boundaries/0 | 10 / 54a253f60c28 | premises、unknown、reopen_when |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | bebc77514916 · OD176.L494-508 | /evidence_boundaries/1 | 10 / 8df9cbf6797d | premises、unknown、reopen_when |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | b96fa017a84c · OD177.L841-875 | /evidence_boundaries/0 | 11 / 8ca506a36211 | premises、unknown、reopen_when |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | b96fa017a84c · OD177.L876-898 | /evidence_boundaries/1 | 11 / 9171b2985fd6 | premises、unknown、reopen_when |
| MyOS2:178:U178-01 | 44222d7c168a · OD178.L472-506 | /evidence_boundaries/0 | 12 / 2bd643613bef | premises、unknown、reopen_when |
| MyOS2:178:U178-02 | 44222d7c168a · OD178.L507-540 | /evidence_boundaries/1 | 12 / 116441e01f78 | premises、unknown、reopen_when |
| MyOS2:178:U178-03 | 44222d7c168a · OD178.L541-569 | /evidence_boundaries/2 | 12 / e72d0750ef4d | premises、unknown、reopen_when |
| MyOS2:178:U178-04 | 44222d7c168a · OD178.L570-602 | /evidence_boundaries/3 | 12 / bfa745a2b46e | premises、unknown、reopen_when |
| MyOS2:179:U179-01 | 6ffe327fdab7 · OD179.L733-773 | /current_evidence_boundaries/0 | 11 / 4a7a30f5305e | premises、unknown、reopen_when |
| MyOS2:179:U179-02 | 6ffe327fdab7 · OD179.L774-814 | /current_evidence_boundaries/1 | 11 / 39b9bd87383a | premises、unknown、reopen_when |
| MyOS2:180:U180-01 | 341c0ed276d6 · OD180.L507-545 | /new_technical_items/0 | 11 / 995ce3ec923b | premises、unknown、reopen_when |
| MyOS2:180:U180-02 | 341c0ed276d6 · OD180.L546-568 | /new_technical_items/1 | 11 / e924ed2b54f8 | premises、unknown、reopen_when |
| MyOS2:181:U181-01 | f604678d9ef1 · OD181.L799-853 | /new_technical_gaps/0 | 12 / 9c8e65a25001 | premises、unknown、reopen_when |
| MyOS2:181:U181-02 | f604678d9ef1 · OD181.L854-904 | /new_technical_gaps/1 | 11 / c7e1dbd6eae1 | premises、unknown、reopen_when |
| MyOS2:182:U182-01 | 792c5000c8c5 · OD182.L777-793 | /new_technical_gaps/0 | 11 / f9f47b6a7550 | premises、unknown、reopen_when |
| MyOS2:182:U182-02 | 792c5000c8c5 · OD182.L794-809 | /new_technical_gaps/1 | 11 / 3d3788020dbc | premises、unknown、reopen_when |
| MyOS2:183:U183-01 | e6afac9fce0a · OD183.L736-754 | /new_technical_gaps/0 | 11 / 0afb35d5afb4 | premises、unknown、reopen_when |
| MyOS2:183:U183-02 | e6afac9fce0a · OD183.L755-770 | /new_technical_gaps/1 | 11 / ca4b72d80ce2 | premises、unknown、reopen_when |
| MyOS2:184:U184-01 | 2c5f2b3a0c4c · OD184.L1088-1098 | /new_technical_gaps/0 | 11 / 8606b5863a0a | premises、unknown、reopen_when |
| MyOS2:184:U184-02 | 2c5f2b3a0c4c · OD184.L1099-1109 | /new_technical_gaps/1 | 11 / 722b5a6623c7 | premises、unknown、reopen_when |
| MyOS2:184:U184-03 | 2c5f2b3a0c4c · OD184.L1110-1120 | /new_technical_gaps/2 | 11 / f149f8e51306 | premises、unknown、reopen_when |
| MyOS2:185:U185-01 | 3e453ef865ee · OD185.L1869-1892 | /new_technical_gaps/0 | 11 / bb24931b2e8d | premises、unknown、reopen_when |
| MyOS2:185:U185-02 | 3e453ef865ee · OD185.L1893-1908 | /new_technical_gaps/1 | 11 / 1d3bf9bb6518 | premises、unknown、reopen_when |
| MyOS2:186:U186-01 | a920ec4d1014 · OD186.L3733-3748 | /new_technical_gaps/0 | 11 / 59eb2c2532dc | premises、unknown、reopen_when |
| MyOS2:186:U186-02 | a920ec4d1014 · OD186.L3749-3764 | /new_technical_gaps/1 | 11 / e186bf0abdf6 | premises、unknown、reopen_when |
| MyOS2:186:U186-03 | a920ec4d1014 · OD186.L3765-3781 | /new_technical_gaps/2 | 11 / 4616ba43d896 | premises、unknown、reopen_when |
| MyOS2:187:U187-01 | c7ec472fb901 · OD187.L908-923 | /new_technical_gaps/0 | 11 / b663144fe8c9 | premises、unknown、reopen_when |
| MyOS2:187:U187-02 | c7ec472fb901 · OD187.L924-939 | /new_technical_gaps/1 | 11 / 35096968716b | premises、unknown、reopen_when |
| MyOS2:188:U188-01 | 40460128d004 · OD188.L930-940 | /new_technical_gaps/0 | 11 / 38f414ec9979 | premises、unknown、reopen_when |
| MyOS2:188:U188-02 | 40460128d004 · OD188.L941-951 | /new_technical_gaps/1 | 11 / d2ef394cb780 | premises、unknown、reopen_when |
| MyOS2:189:U189-01 | e8a607809191 · OD189.L2126-2160 | /new_technical_gaps/0 | 11 / 637a16f5c419 | premises、unknown、reopen_when |
| MyOS2:189:U189-02 | e8a607809191 · OD189.L2161-2189 | /new_technical_gaps/1 | 11 / 5f438cc55ea1 | premises、unknown、reopen_when |
| MyOS2:190:U190-01 | 06c13a4e7176 · OD190.L913-928 | /new_technical_gaps/0 | 11 / b8d34f9f2787 | premises、unknown、reopen_when |
| MyOS2:190:U190-02 | 06c13a4e7176 · OD190.L929-943 | /new_technical_gaps/1 | 11 / 140f472a0385 | premises、unknown、reopen_when |
| MyOS2:191:U191-01 | bca848e9ff22 · OD191.L1920-1936 | /new_technical_gaps/0 | 11 / bb9c87e3c93e | premises、unknown、reopen_when |
| MyOS2:191:U191-02 | bca848e9ff22 · OD191.L1937-1951 | /new_technical_gaps/1 | 11 / 5e438a401f48 | premises、unknown、reopen_when |
| MyOS2:192:U192-01 | 5d728b2a17cd · OD192.L3353-3399 | /new_technical_gaps/0 | 11 / 27fa5756e9f5 | premises、unknown、reopen_when |
| MyOS2:192:U192-02 | 5d728b2a17cd · OD192.L3400-3434 | /new_technical_gaps/1 | 11 / a6d53dc8e1b7 | premises、unknown、reopen_when |
| MyOS2:193:U193-01 | 6d5a42f56122 · OD193.L266 | /new_technical_gaps/0 | 11 / 7706402024c7 | premises、unknown、reopen_when |
| MyOS2:194:U194-01 | 1c334a46913b · OD194.L315 | /new_technical_gaps/0 | 11 / 490b3f3690c5 | premises、unknown、reopen_when |
| MyOS2:195:U195-01 | 5609a30d6b6b · OD195.L233 | /new_technical_gaps/0 | 11 / a0cc8aa31ed4 | premises、unknown、reopen_when |
| MyOS2:196:U196-01 | c1f4a50dcee0 · OD196.L175 | /new_technical_gaps/0 | 11 / aedf8ebdd52e | premises、unknown、reopen_when |
| MyOS2:197:U197-01 | cc6afad68774 · OD197.L252 | /new_technical_gaps/0 | 12 / e8ee4ff11fdf | premises、unknown、reopen_when |
| MyOS2:198:U198-01 | b726e21576be · OD198.L418 | /new_technical_gaps/0 | 14 / 2513944c48ee | premises、premises_source、unknown、reopen_when、reopen_source |
| MyOS2:199:U199-01 | e0e958f2f59d · OD199.L170 | /new_technical_gaps/0 | 13 / 343279a3e580 | source_scope、premises、unknown、reopen_source、reopen_when |
| MyOS2:200:U200-01 | 1e3cea1b4afd · OD200.L166 | /new_technical_gaps/0 | 9 / 8b256f7bd3bd | source_scope、reopen_when |
| MyOS2:201:U201-01 | 98129d5da5ed · OD201.L174 | /new_technical_gaps/0 | 10 / 14e2fa89b303 | reopen_when |
| MyOS2:202:U202-01 | 477102a8ac40 · OD202.L148 | /new_technical_gaps/0 | 9 / 29f61b4e34aa | evidence_needed、reopen_when |
| MyOS2:203:U203-01 | a057d8d960e4 · OD203.L152 | /new_technical_gaps/0 | 11 / 0bbd90029865 | authorization_needed、evidence_needed、reopen_when |
| MyOS2:204:U204-01 | 37f4f7283f87 · OD204.L158 | /new_technical_gaps/0 | 12 / 1a4c5948d3ad | authorization_needed、evidence_needed、reopen_when、scope_origin |
| MyOS2:205:U205-01 | 8a36a195b4bd · OD205.L167 | /new_technical_gaps/0 | 12 / 61720fa0d28d | authorization_needed、evidence_needed、reopen_when、retain_U204_independent_condition |
| MyOS2:206:U206-01 | f0a53e9be8cc · OD206.L683 | /new_technical_gaps/0 | 12 / c32441ab899a | authorization_needed、evidence_needed、reopen_when |
| MyOS2:207:U207-01 | b95a7b943914 · OD207.L1209-1328 | /new_technical_gaps/0 | 10 / 6845e27c2a60 | authorization_needed、evidence_needed、reopen_when |
| MyOS2:208:U208-01 | 00c3e397cfe8 · OD208.L5841 | /history_records/129 | 10 / d33f818b71f6 | reopen_when、authorization_needed、evidence_needed |
| MyOS2:209:U209-01 | c1aa06f3db5c · OD209.L1210 | /new_technical_gaps/0 | 9 / f1b39a7eff9f | reopen_when、evidence_needed |
| MyOS2:210:U210-01 | 70ec23a6e021 · OD210.L187 | /new_technical_gaps/0 | 10 / 004ea9dcd936 | authorization_needed、reopen_when、evidence_needed |
| MyOS2:211:U211-01 | 65bdd0f9361d · OD211.L201 | /new_technical_gap | 10 / 8c43b93fa768 | authorization_needed、reopen_when |
| MyOS2:212:U212-01 | 3c125777367a · OD212.L505 | /new_technical_gap | 11 / fa51fb59e969 | authorization_needed、reopen_when、evidence |
| MyOS2:213:U213-01 | ec37b2660cd3 · OD213.L1976 | /new_technical_gap | 10 / db310495dc9a | authorization_needed、reopen_when、evidence_needed |
| MyOS2:214:U214-01 | ab5082b86f47 · OD214.L3200 | /new_technical_gap/gates | 10 / 79308c4196e0 | authorization_needed、evidence_needed、reopen_when |
| MyOS2:215:U215-01 | db74f81d30f9 · D215.L4917 | /new_technical_gap/gate | 10 / b66822d9a2f5 | authorization_needed、evidence_needed、reopen_when、scope |
| MyOS2:216:U216-01 | d4b4805b5cd6 · D216.L3735 | /new_technical_gap | 11 / 7b4d3df48b24 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:217:U217-01 | aac6ed240413 · D217.L117 | /new_technical_gap | 14 / 60fb208fa4f6 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:218:U218-01 | de0a3519c60a · D218.L461 | /new_technical_gap | 15 / a4b5f1e9db81 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:219:U219-01 | 10f03c00a907 · D219.L469 | /new_technical_gap | 15 / 867cf2a232e8 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:220:U220-01 | b66fb134d84a · D220.L118 | /new_technical_gap | 15 / a315c367aeaf | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:221:U221-01 | 9810123f7254 · D221.L302 | /new_technical_gap | 20 / 6f925db0a783 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:222:U222-01 | bff88e261b48 · D222.L367 | /new_technical_gap | 20 / a6084042f26a | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:223:U223-01 | f87b6085b1a0 · D223.L395 | /new_technical_gap | 22 / 05a2b4941f9f | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:224:U224-01 | 1031eea0aeac · D224.L416 | /new_technical_gap | 22 / 73074900d600 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:225:U225-01 | edd14796a535 · D225.L40 | /new_technical_gap | 22 / 1084b4edd2c7 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:226:U226-01 | 24f58445072b · D226.L43 | /new_technical_gap | 22 / 211c5fea6056 | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:227:U227-01 | 4e2486c25b41 · D227.L41 | /new_technical_gap | 20 / 9251654122be | scope、authorization_needed、evidence_needed、reopen_when |
| MyOS2:228:U228-01 | 653a77340578 · D228.L43 | /new_technical_gap | 20 / 03c696df0804 | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:229:U229-01 | bbab61ed8fc5 · D229.L44 | /new_technical_gap | 20 / b09ec91bb14f | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:230:U230-01 | a17d072bca0f · D230.L43 | /new_technical_gap | 20 / 0055965cf4e1 | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:231:U231-01 | 93e971b89b89 · D231.L44 | /new_technical_gap | 20 / 2e93a17c455e | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:232:U232-01 | 96d61c257a5b · D232.L39 | /new_technical_gap | 20 / b5d39ecf57b4 | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:233:U233-01 | 1887885a9b4a · D233.L460-480 | /new_technical_gap | 20 / 940ec51ef5c9 | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |
| MyOS2:234:U234-01 | 18df5fdb3297 · D234.L455-475 | /new_technical_gap | 20 / ec1c9aa3eefe | scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope |

| 初发件 | 提交 / Blob / 整件 SHA | 原署名关联数 | 独立末签行与原时点 |
| --- | --- | --- | --- |
| OD174 | b1399c949365/c81b9a45724b/398b6196d06c | 5 | 按原有署名字段 |
| OD175 | 3221fd6694e9/a66a6c581707/5ecce74e398f | 6 | 按原有署名字段 |
| OD176 | bebc77514916/77c1375c5c4a/28dcd06f772c | 6 | 按原有署名字段 |
| OD177 | b96fa017a84c/49c4f06742a6/f79eb0bea32a | 6 | 按原有署名字段 |
| OD178 | 44222d7c168a/c55110b0bba0/e3422e41eb11 | 6 | 按原有署名字段 |
| OD179 | 6ffe327fdab7/0366cee79d7c/1aa7483a310e | 9 | 按原有署名字段 |
| OD180 | 341c0ed276d6/441fb44a45b7/f493b3e6e9e5 | 9 | 按原有署名字段 |
| OD181 | f604678d9ef1/3dc3a8a1770b/aa103613d1de | 9 | 按原有署名字段 |
| OD182 | 792c5000c8c5/e4507e5d6c53/cc9d65f15dd7 | 9 | 按原有署名字段 |
| OD183 | e6afac9fce0a/e9a32ec83af6/f90cf6343285 | 9 | 按原有署名字段 |
| OD184 | 2c5f2b3a0c4c/54639bb4ce70/ecb6348da76a | 9 | 按原有署名字段 |
| OD185 | 3e453ef865ee/b0868cf01fcd/ac18921c7d91 | 9 | 按原有署名字段 |
| OD186 | a920ec4d1014/56094b21993c/f10fc78cfaee | 9 | 按原有署名字段 |
| OD187 | c7ec472fb901/9e1ff679245e/ccc0bdf06a36 | 9 | 按原有署名字段 |
| OD188 | 40460128d004/a7234c53395b/40c213b784e2 | 9 | 按原有署名字段 |
| OD189 | e8a607809191/cbf9e9cb4833/9a332a0f31e3 | 9 | 按原有署名字段 |
| OD190 | 06c13a4e7176/d96df92b3c61/4c0e6b702b99 | 9 | 按原有署名字段 |
| OD191 | bca848e9ff22/d4d815625f1d/e15fc8599a69 | 9 | 按原有署名字段 |
| OD192 | 5d728b2a17cd/58841c9fb573/b01ced01cebc | 9 | 按原有署名字段 |
| OD193 | 6d5a42f56122/f88a0a4333ba/63c4238d7a8d | 9 | 按原有署名字段 |
| OD194 | 1c334a46913b/f7244bcd63b3/e1bf4828b866 | 9 | 按原有署名字段 |
| OD195 | 5609a30d6b6b/cf9118a9a75f/920039973601 | 9 | 按原有署名字段 |
| OD196 | c1f4a50dcee0/6a73a3eb70f8/b2bebf2b1a83 | 9 | 按原有署名字段 |
| OD197 | cc6afad68774/76c29ce79ada/0a54c8e9ff91 | 9 | 按原有署名字段 |
| OD198 | b726e21576be/2e987252e037/fea5f53d413e | 9 | 按原有署名字段 |
| OD199 | e0e958f2f59d/7ec8b1f35322/638b82133d74 | 9 | 按原有署名字段 |
| OD200 | 1e3cea1b4afd/beebd5fe6c80/6668aecdfb02 | 9 | 按原有署名字段 |
| OD201 | 98129d5da5ed/3275c3664b30/54578677248f | 9 | 按原有署名字段 |
| OD202 | 477102a8ac40/92c677039d6b/2c80d3477f0d | 9 | 按原有署名字段 |
| OD203 | a057d8d960e4/c5be26050255/24636fd04f4a | 9 | 按原有署名字段 |
| OD204 | 37f4f7283f87/0c80e8b70623/0ac02c128bf1 | 9 | 按原有署名字段 |
| OD205 | 8a36a195b4bd/5c86e7df9055/617f39ab4f3c | 9 | 按原有署名字段 |
| OD206 | f0a53e9be8cc/82d096df3a93/18777c307309 | 9 | 按原有署名字段 |
| OD207 | b95a7b943914/52d13a9cc2a1/1e38ed4e0226 | 9 | 按原有署名字段 |
| OD208 | 00c3e397cfe8/b57b7087955b/dda1739f0f24 | 9 | 按原有署名字段 |
| OD209 | c1aa06f3db5c/688599f4a9fc/8272de7c57d6 | 9 | 按原有署名字段 |
| OD210 | 70ec23a6e021/e92eca9bbbae/88d0507a6ab3 | 9 | 按原有署名字段 |
| OD211 | 65bdd0f9361d/d9c39d4bd39f/7614e8786fd1 | 9 | 按原有署名字段 |
| OD212 | 3c125777367a/929aa725b8da/94b0e5417ead | 9 | 按原有署名字段 |
| OD213 | ec37b2660cd3/9353dd80a875/f3fd0791c6dc | 9 | 按原有署名字段 |
| OD214 | ab5082b86f47/44c196272970/11a17f1313d4 | 9 | 按原有署名字段 |
| D215 | db74f81d30f9/a7db623e07f0/57a495c5ff25 | 9 | 按原有署名字段 |
| D216 | d4b4805b5cd6/cbb2c3667c7d/72272935a77f | 9 | 按原有署名字段 |
| D217 | aac6ed240413/522770f17858/c3314f23ade2 | 10 | 按原有署名字段 |
| D218 | de0a3519c60a/34dcb3a025d1/97c844b52a87 | 10 | 按原有署名字段 |
| D219 | 10f03c00a907/299336a5d1dc/5a34a8435425 | 9 | 按原有署名字段 |
| D220 | b66fb134d84a/43586e51f037/94222f59b7f4 | 9 | 按原有署名字段 |
| D221 | 9810123f7254/1e92fd7efea2/d35909090da6 | 10 | 按原有署名字段 |
| D222 | bff88e261b48/6162a2c185ce/0bf61f3694bb | 10 | 按原有署名字段 |
| D223 | f87b6085b1a0/62bc7bbd29f8/2ccea048c790 | 10 | 按原有署名字段 |
| D224 | 1031eea0aeac/03eb91bfa6d5/1610699ef7b1 | 1 | 按原有署名字段 |
| D225 | edd14796a535/44f958b07364/b84050d1fb73 | 2 | 按原有署名字段 |
| D226 | 24f58445072b/bd9fe22ce6c9/49286b5fe879 | 2 | 按原有署名字段 |
| D227 | 4e2486c25b41/aea4ec745128/c9e509f884dc | 2 | 按原有署名字段 |
| D228 | 653a77340578/3dd9c3427c38/f63fa756cd49 | 2 | 按原有署名字段 |
| D229 | bbab61ed8fc5/fd3b4d568a2e/5da6ab1ea563 | 2 | D229.L397 · 2026-12-21T02:05:11.326682+08:00 |
| D230 | a17d072bca0f/459cf9b5ac2b/46d728d0b888 | 0 | D230.L402 · 2026-12-21T02:51:50.465187+08:00 |
| D231 | 93e971b89b89/9fb8afaa2820/8d2acea289e4 | 0 | D231.L411 · 2026-12-26T09:16:13.177820+08:00 |
| D232 | 96d61c257a5b/850cb82bdc8b/239a9e9833bb | 0 | D232.L4141 · 2026-12-26T10:06:44.604115+08:00 |
| D233 | 1887885a9b4a/907ed5d9a69c/1cfc0387a14b | 0 | D233.L500 · 2026-12-26T11:02:03.722653+08:00 |
| D234 | 18df5fdb3297/b7e19df11492/e8a6b775ae1d | 0 | D234.L496 · 2026-12-26T11:56:02.898625+08:00 |

首 55 件合计 448 项原署名关联。D229–D234 分别重核 L9–18 的十个原字段及各自末签七键。U234-01 的 20 个原字段、83 门 274 项判据均可重开，44 个历史跨行整根在 D234.L27 保留。U235 的首笔对 84 门 279 项判据逐一登记，所有初发根及判据均能从该首笔本身回到实物。

MyOS2:235:U235-01 首时 2026-12-26T12:58:37.533612+08:00，FIRST235 整件 350443/12672/0/0 · 0b3e8b18bd91，Blob 12421fce82d6。首笔于两图签后、D235 之前形成，D235.L465–485 的 20 个字段与之相同。精确授权句 C305.L471 的度量为 325/1/0/0 · dd638c13c9de，实际宽窗 C305.L471–475 为 1420/5/0/0 · 6962843a6b20。另列的实施说明位于 C305.L473。

| 邻近旧门 | 本次核对的证据范围 |
| --- | --- |
| MyOS2:182:U182-01 | 该门取活动翻译单元、头和宏选路、工具链与目标 ABI。235 门取已归属端口的三寄存器与同次直接消费。 |
| MyOS2:182:U182-02 | 该门取 BDF、VH/Hword/S、表状态与类驱动入口结果。235 门取链路能力、协商状态和显式向量及其消费。 |
| MyOS2:217:U217-01 | 该门取 PCI 基本配置八字段、读宽和返回码，独立扩展长度另绑实例。235 门取能力相对位置与链路速率和宽度。 |
| MyOS2:222:U222-01 | 该门取功能坐标、配置选择字、显示前缀和有序观测。235 门取同端口的链路声明、协商字段和集合。 |
| MyOS2:232:U232-01 | 该门取根表、两个槽、所选回调六参及其返回消费。235 门取三个已命名寄存器及链路数值的具体用途。 |
| MyOS2:233:U233-01 | 该门取 ATA 识别字、软件标签和端口槽。235 门取 PCIe 端口的三个链路寄存器和消费。 |
| MyOS2:234:U234-01 | 该门取扩展能力头 C/V/D1/D2 的 DWORD 角色以及标识、长度与下一偏移。235 门取 PCIe 链路能力起点的 +0x0c、+0x12、+0x2c，按声明速度、协商速率和宽度、向量与直接消费者归属。 |

U235-01 维持技术待证。另授范围须落实到同一指定构建、端口和采集时点。原证须同时覆盖 PCIe 能力起点，三个寄存器的存在性及原始值，直接消费者对声明、协商速率与宽度、向量所取的类型、数值与用途。blocks_bounded_source_model=false，blocks_real_execution_inference=true，author_closed=false。

## 既有闭项、旧图与历史时序

R233-01 维持 I234.L727 的闭词。D233.L343 旧聚合为 1484，另从 D231 原关联逐项核 FIRST226、FIRST227 各 17 处、各 14 个独立物理窗。合计 34 处、28 窗，复得 1518 处。每项实际原键、类型值、原组和当前登记均核同。D00-233 维持 I234.L156 的单独闭词。

| 历史关联类别 | 实数 |
| --- | --- |
| original_roles | 312 |
| explicit_boolean_zero_empty | 730 |
| direct_gate_fields | 215 |
| D229_original_index | 79 |
| original_parent | 2 |
| sibling_witnesses | 106 |
| first_recorded_fields | 53 |
| projected_root_type_check | 20 |
| author_old_projection | 1 |

| 原批或修正 | A 原窗 · SHA | B 原窗 · SHA | 原三样 | 每图全量 | 每图三样 |
| --- | --- | --- | --- | --- | --- |
| original_223 | A223.L48-126 · d86f97f6a5ad | B223.L57-145 · c9ff5a3e23fa | N03/N06/N08 | 72/32/40/32 | 27/12/15/12 |
| original_224 | A224.L50-128 · 56d37c177e4b | B224.L58-146 · 1e1c6911f992 | C03/C05/C08 | 72/36/36/36 | 27/13/14/13 |
| correction_224_of_223 | A224.L132-154 · fd360627b49d | B224.L154-172 · cbf73d19b242 | N03/N06/N08 | 16/12/4/12 | 6/5/1/5 |
| original_225 | A225.L45-123 · 54d0b343006f | B225.L44-132 · 829ada72ed37 | S02/S05/S08 | 72/30/42/30 | 27/11/16/11 |
| original_226 | A226.L55-152 · 68fc91667d4b | B226.L52-160 · fe2145bdf024 | P02/P04/P05 | 90/54/36/54 | 30/19/11/19 |
| original_227 | A227.L61-187 · 062c80164c8b | B227.L52-186 · 1f4970f19188 | V02/V04/V06 | 120/54/66/81 | 45/25/20/44 |
| original_228 | A228.L66-152 · f4ddb727ed82 | B228.L52-141 · e6571adaf476 | V02/V03/V06 | 80/61/19/61 | 30/23/7/23 |
| original_229 | A229.L71-199 · 32b41c81618f | B229.L65-207 · 4511a9d1409b | V01/V02/V03 | 120/95/25/125 | 36/29/7/39 |
| original_230 | A230.L55-233 · 6cbc25edd492 | B230.L39-220 · 5797ef285347 | V01/V03/V05 | 168/74/94/81 | 42/19/23/22 |
| original_231 | A231.L58-186 · 89f72fdff0e0 | B231.L59-190 · d75858b36b36 | V04/V06/V10 | 120/75/45/75 | 36/23/13/23 |
| original_232 | A232.L53-211 · 2d9617a111a0 | B232.L38-202 · 1ec613787eeb | V04/V07/V08 | 150/60/90/60 | 45/20/25/20 |
| original_233 | A233.L61-200 · 44b35ce14027 | B233.L48-190 · d682e59eb4c8 | V02/V03/V08 | 130/59/71/59 | 39/21/18/21 |
| original_234 | A234.L53-201 · 9c2eeefbe462 | B234.L37-190 · 1c7ce2951aae | V02/V04/V07 | 140/66/74/66 | 42/28/14/28 |

224 修正按两条原边的实际属性覆盖，补后 72/32/40/32，三样 27/12/15/12。234 的 140 格按原案原边复开，19 次角色绑定、47 次宏求值；FIRST234、D234、T234、E234、M234 每方各取两图各 42 个样本格，共 420 次。

R232-01 维持 I233.L836 的闭词。按冻结四组原记录逐项解 100 个真实 DOT 属性，分别为 27、27、16、30，含实际箭头、属性左名、格值及前审行。R232-02 维持 I233.L837 的闭词，D00-232 的独立闭词见 I233.L417 / AD233.L504。

| 已留原界 | 确切授权句 · 原窗度量 | 当时宽窗 · 原窗度量 |
| --- | --- | --- |
| R232_02 | C302.L431 · 280/1/0/0 · d5f2a330a267 | C302.L431-433 · 844/3/0/0 · 22437da444a2 |
| U233_exact_window | C303.L338 · 311/1/0/0 · 4cc8d2208fb9 | C303.L338-340 · 1326/3/0/0 · 09305624714e |
| U234_exact_window | C304.L544 · 337/1/0/0 · 688991f6555c | C304.L544-546 · 1270/3/0/0 · 893fc949819f |

| 批 | 作者冻结 | 具名审后 | 冻结原位 | 签词窗 | 末签原行 · SHA |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 | AD216.L311-473 | AD216.L477 · 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 | AD217.L300-466 | AD217.L470 · a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 | AD218.L322-492 | AD218.L496 · eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 | AD219.L254-428 | AD219.L432 · 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 | AD220.L371-549 | AD220.L557 · b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 | AD221.L373-554 | AD221.L562 · 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 | AD222.L405-588 | AD222.L738 · 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 | AD223.L407-592 | AD223.L747 · 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 | AD224.L425-612 | AD224.L790 · a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 | AD225.L469-658 | AD225.L763 · 11fb54909172 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226.L337 | AD226.L455-647 | AD226.L772 · e41921add542 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227.L380 | AD227.L410-604 | AD227.L765 · 3b412a4eab3a |
| 228 | 117/1/78/196 | 118/3/78/199 | D228.L389 | AD228.L467-665 | AD228.L868 · 19849ea51747 |
| 229 | 118/3/79/200 | 121/1/79/201 | D229.L396 | I229.L489-689 | I229.L782 · f2a5b1209873 |
| 230 | 121/1/80/202 | 122/1/80/203 | D230.L401 | I230.L378-580 | I230.L677 · 4d4e54965a32 |
| 231 | 122/1/81/204 | 123/1/81/205 | D231.L410 | I231.L366-570 | I231.L799 · 834a12ce24c9 |
| 232 | 123/1/82/206 | 124/2/82/208 | D232.L30 | I232.L500-707 | I232.L958 · 15873018067c |
| 233 | 124/2/83/209 | 126/1/83/210 | D233.L30 | I233.L630-839 | I233.L896 · 98229210bda6 |
| 234 | 126/1/84/211 | 127/1/84/212 | D234.L32 | I234.L518-729 | I234.L787 · c6b2a8f7bfc2 |

217 的首次 G00 原次序见 AD217.L189。218 起按 AD218.L214 先实读及末段确认，再取首次 G00。235 作者冻结 127/1/85/213。本次将一项开放文档转为签闭，85 项技术待证按各自原门保持。

## 逐限定 ID 的具名签词

| 限定 ID | 本次签词 | 上次签词或来源 | 前审内 / 外行或首笔 | D235 索引原行 | 本次复核依据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 518 / 603 | 40 | I234 六列原签 04cdd73dd376 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 519 / 604 | 41 | I234 六列原签 54b62ed051cf |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 520 / 605 | 42 | I234 六列原签 0e4294e3d97e |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 521 / 606 | 43 | I234 六列原签 d136b7e2fb3c |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 522 / 607 | 44 | I234 六列原签 7c2a66964549 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 523 / 608 | 45 | I234 六列原签 4f66ccacfea5 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 524 / 609 | 46 | I234 六列原签 4a2b0d7f38c2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 525 / 610 | 47 | I234 六列原签 542b4a7b4bea |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 526 / 611 | 48 | I234 六列原签 c4b4e51d00a3 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 527 / 612 | 49 | I234 六列原签 c4505e9530fd |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 528 / 613 | 50 | I234 六列原签 1e47f2ca7273 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 529 / 614 | 51 | I234 六列原签 b24bf9b1bf06 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 530 / 615 | 52 | I234 六列原签 a10708a4c9af |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 531 / 616 | 53 | I234 六列原签 8a5264b43c3e |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 532 / 617 | 54 | I234 六列原签 6beaea7ac2ac |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 533 / 618 | 55 | I234 六列原签 2e09bbe2554a |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 534 / 619 | 56 | I234 六列原签 ad11908deadc |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 535 / 620 | 57 | I234 六列原签 77d8668e47d6 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 536 / 621 | 58 | I234 六列原签 dfccd607ad7a |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 537 / 622 | 59 | I234 六列原签 322f57f43f30 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 538 / 623 | 60 | I234 六列原签 782a5cfcce65 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 539 / 624 | 61 | I234 六列原签 ed771bdea2fd |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 540 / 625 | 62 | I234 六列原签 0663f42048ca |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 541 / 626 | 63 | I234 六列原签 6021b5cefff6 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 542 / 627 | 64 | I234 六列原签 5559674ee81e |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 543 / 628 | 65 | I234 六列原签 3ed33d67978b |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 544 / 629 | 66 | I234 六列原签 90372b3b51b6 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 545 / 630 | 67 | I234 六列原签 be41f620e19f |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 546 / 631 | 68 | I234 六列原签 c221d9c9cb66 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 547 / 632 | 69 | I234 六列原签 0371b4072b19 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 548 / 633 | 70 | I234 六列原签 5b2ba0a145f9 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 549 / 634 | 71 | I234 六列原签 18ae28af13c9 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 550 / 635 | 72 | I234 六列原签 1a065121082d |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 551 / 636 | 73 | I234 六列原签 87cd8fe40620 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 552 / 637 | 74 | I234 六列原签 4cbaec78d1df |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 553 / 638 | 75 | I234 六列原签 8842e34ea2a1 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 554 / 639 | 76 | I234 六列原签 2618d9ed8ed1 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 555 / 640 | 77 | I234 六列原签 c2254f53ff00 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 556 / 641 | 78 | I234 六列原签 d1493e572804 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 557 / 642 | 79 | I234 六列原签 f449389ea289 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 558 / 643 | 80 | I234 六列原签 1a1af50a06e9 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 559 / 644 | 81 | I234 六列原签 e7efdc872c5d |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 560 / 645 | 82 | I234 六列原签 5e3da3020e75 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 561 / 646 | 83 | I234 六列原签 5450f2400d11 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 562 / 647 | 84 | I234 六列原签 0ff8153b58ec |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 563 / 648 | 85 | I234 六列原签 98710afaf668 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 564 / 649 | 86 | I234 六列原签 619e700416ac |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 565 / 650 | 87 | I234 六列原签 9865de491d56 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 566 / 651 | 88 | I234 六列原签 6633ff5924c2 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 567 / 652 | 89 | I234 六列原签 cc1e99e03ba9 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 568 / 653 | 90 | I234 六列原签 8fe9b4ec310c |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 569 / 654 | 91 | I234 六列原签 1cf9dc347b4d |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 570 / 655 | 92 | I234 六列原签 a88094472544 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 571 / 656 | 93 | I234 六列原签 a9a42f050c13 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 572 / 657 | 94 | I234 六列原签 3c9e33670058 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 573 / 658 | 95 | I234 六列原签 80ff3bfb91a1 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 574 / 659 | 96 | I234 六列原签 6a53e95fb011 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 575 / 660 | 97 | I234 六列原签 5bf1282ba551 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 576 / 661 | 98 | I234 六列原签 7a577ca855f4 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 577 / 662 | 99 | I234 六列原签 1b26020b1602 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 578 / 663 | 100 | I234 六列原签 29efdef508bb |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 579 / 664 | 101 | I234 六列原签 ad9802d1f2e5 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 580 / 665 | 102 | I234 六列原签 01e6b18cfd01 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 581 / 666 | 103 | I234 六列原签 c13fee5d0610 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 582 / 667 | 104 | I234 六列原签 b429b06b3086 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 583 / 668 | 105 | I234 六列原签 402ff80b7f18 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 584 / 669 | 106 | I234 六列原签 4549839b5d6a |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 585 / 670 | 107 | I234 六列原签 9adec7a0f099 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 586 / 671 | 108 | I234 六列原签 a54f27b91d5a |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 587 / 672 | 109 | I234 六列原签 3e55aa246fa2 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 588 / 673 | 110 | I234 六列原签 7896fab05522 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 589 / 674 | 111 | I234 六列原签 177465354c5d |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 590 / 675 | 112 | I234 六列原签 520f75d08ae9 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 591 / 676 | 113 | I234 六列原签 96f76237e0ed |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 592 / 677 | 114 | I234 六列原签 9d8fbec4130b |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 593 / 678 | 115 | I234 六列原签 87e809eb3962 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 594 / 679 | 116 | I234 六列原签 b87c1b13133a |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 595 / 680 | 117 | I234 六列原签 6e53bc4f9e35 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 596 / 681 | 118 | I234 六列原签 e6ecbcbe2db7 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 597 / 682 | 119 | I234 六列原签 3f87f6c9d54e |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 598 / 683 | 120 | I234 六列原签 e5b77abb86c4 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 599 / 684 | 121 | I234 六列原签 8b53eec226d1 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 600 / 685 | 122 | I234 六列原签 b27f9d9340e5 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 601 / 686 | 123 | I234 六列原签 91cfc505a0cb |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 602 / 687 | 124 | I234 六列原签 2bc3fa4329c8 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 603 / 688 | 125 | I234 六列原签 4bc9b046e6fc |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 604 / 689 | 126 | I234 六列原签 4f5c585043d5 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 605 / 690 | 127 | I234 六列原签 53bca2d5f461 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 606 / 691 | 128 | I234 六列原签 ae482f3590c7 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 607 / 692 | 129 | I234 六列原签 cb517d0d1061 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 608 / 693 | 130 | I234 六列原签 f751f1bf99b0 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 609 / 694 | 131 | I234 六列原签 923085bdae47 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 610 / 695 | 132 | I234 六列原签 3cc0afd06da5 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 611 / 696 | 133 | I234 六列原签 f84927c0b65c |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 612 / 697 | 134 | I234 六列原签 ff572d5fe4be |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 613 / 698 | 135 | I234 六列原签 d699ac3237da |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 614 / 699 | 136 | I234 六列原签 b66b95cfd1f8 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 615 / 700 | 137 | I234 六列原签 92e783d2cac4 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 616 / 701 | 138 | I234 六列原签 33ef8b0d3cba |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 617 / 702 | 139 | I234 六列原签 52020e436204 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 618 / 703 | 140 | I234 六列原签 267e32acc1ec |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 619 / 704 | 141 | I234 六列原签 3173229f9333 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 620 / 705 | 142 | I234 六列原签 864eed63f147 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 621 / 706 | 143 | I234 六列原签 f68d524fa311 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 622 / 707 | 144 | I234 六列原签 88803ce7ac21 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 623 / 708 | 145 | I234 六列原签 f10715e0aa19 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 624 / 709 | 146 | I234 六列原签 6c3b6781b5de |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 625 / 710 | 147 | I234 六列原签 002dcaded730 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 626 / 711 | 148 | I234 六列原签 b87b01dd3e8d |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 627 / 712 | 149 | I234 六列原签 486dec1614f0 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 628 / 713 | 150 | I234 六列原签 ef48dd1eb668 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 629 / 714 | 151 | I234 六列原签 e621738c1184 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 630 / 715 | 152 | I234 六列原签 8804dd6aecf1 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 631 / 716 | 153 | I234 六列原签 4bda6df0c52f |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 632 / 717 | 154 | I234 六列原签 a032735feec5 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 633 / 718 | 155 | I234 六列原签 03906b3594e8 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 634 / 719 | 156 | I234 六列原签 ee318682cc61 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 635 / 720 | 157 | I234 六列原签 98e17828fdc3 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 636 / 721 | 158 | I234 六列原签 9b6b388233bb |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 637 / 722 | 159 | I234 六列原签 2c9da4503964 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 638 / 723 | 160 | I234 六列原签 71b62adbcb2a |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 639 / 724 | 161 | I234 六列原签 1400cb68a9ba |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 640 / 725 | 162 | I234 六列原签 7edaa436cc32 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 641 / 726 | 163 | I234 六列原签 1061af6e14df |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 642 / 727 | 164 | I234 六列原签 c513ab4d7036 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 643 / 728 | 165 | I234 六列原签 191b0466e224 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 644 / 729 | 166 | I234 六列原签 116536d0ee5f |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 645 / 730 | 167 | I234 六列原签 60f043e07056 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 646 / 731 | 168 | I234 六列原签 65473015247b |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 647 / 732 | 169 | I234 六列原签 24f66d072a1d |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 648 / 733 | 170 | I234 六列原签 b2ad04bdf55d |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 649 / 734 | 171 | I234 六列原签 755c885a18ea |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 650 / 735 | 172 | I234 六列原签 9163d9fbfd59 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 651 / 736 | 173 | I234 六列原签 f0c0d41ab091 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 652 / 737 | 174 | I234 六列原签 89da6b99c79c |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 653 / 738 | 175 | I234 六列原签 759b5f0b7612 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 654 / 739 | 176 | I234 六列原签 614fa82b5acd |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 655 / 740 | 177 | I234 六列原签 11f356bebca4 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 656 / 741 | 178 | I234 六列原签 c118cb9ff375 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 657 / 742 | 179 | I234 六列原签 f9adefe5b7c2 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 658 / 743 | 180 | I234 六列原签 e1b9c4b49889 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 659 / 744 | 181 | I234 六列原签 48abbae85446 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 660 / 745 | 182 | I234 六列原签 f26e087c73c8 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 661 / 746 | 183 | I234 六列原签 4755e426ad5b |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 662 / 747 | 184 | I234 六列原签 56a3b7a29df7 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 663 / 748 | 185 | I234 六列原签 953b3cbaa5df |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 664 / 749 | 186 | I234 六列原签 b13a8b035aad |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 665 / 750 | 187 | I234 六列原签 b4dca16c1206 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 666 / 751 | 188 | I234 六列原签 7f969200282b |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 667 / 752 | 189 | I234 六列原签 560cb79a1adb |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 668 / 753 | 190 | I234 六列原签 cab2647dc17f |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 669 / 754 | 191 | I234 六列原签 a3e9df3a8b58 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 670 / 755 | 192 | I234 六列原签 8015057a5083 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 671 / 756 | 193 | I234 六列原签 49d3998ad0b8 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 672 / 757 | 194 | I234 六列原签 fc9335de4f11 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 673 / 758 | 195 | I234 六列原签 4218e97742b0 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 674 / 759 | 196 | I234 六列原签 c675c44c5ce1 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 675 / 760 | 197 | I234 六列原签 d557b226c912 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 676 / 761 | 198 | I234 六列原签 99dd5eeda2c4 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 677 / 762 | 199 | I234 六列原签 474640f9425b |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 678 / 763 | 200 | I234 六列原签 fa235cc1f1cd |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 679 / 764 | 201 | I234 六列原签 d1bea20b67bb |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 680 / 765 | 202 | I234 六列原签 b45641c4cd8e |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 681 / 766 | 203 | I234 六列原签 895e0c9835fa |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 682 / 767 | 204 | I234 六列原签 f973c2f3ff58 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 683 / 768 | 205 | I234 六列原签 cb7d0c7a4ed8 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 684 / 769 | 206 | I234 六列原签 0cfb806fae5c |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 685 / 770 | 207 | I234 六列原签 e5aadb90899a |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 686 / 771 | 208 | I234 六列原签 4f601615e037 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 687 / 772 | 209 | I234 六列原签 c3976045e17b |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 688 / 773 | 210 | I234 六列原签 f0552fd834ab |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 689 / 774 | 211 | I234 六列原签 e3f2fb36685d |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 690 / 775 | 212 | I234 六列原签 a5cb41973b9c |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 691 / 776 | 213 | I234 六列原签 680b76baa1ca |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 692 / 777 | 214 | I234 六列原签 2d995ac080f2 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 693 / 778 | 215 | I234 六列原签 b21407411a13 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 694 / 779 | 216 | I234 六列原签 b630cc02f145 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 695 / 780 | 217 | I234 六列原签 0b54d83c9198 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 696 / 781 | 218 | I234 六列原签 e2e13c6419e4 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 697 / 782 | 219 | I234 六列原签 cb0a28a13d57 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 698 / 783 | 220 | I234 六列原签 b1369098374f |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 699 / 784 | 221 | I234 六列原签 f1af16c1e58b |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 700 / 785 | 222 | I234 六列原签 1c35adfe66d4 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 701 / 786 | 223 | I234 六列原签 91003ce028db |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 702 / 787 | 224 | I234 六列原签 acd02096d8b0 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 703 / 788 | 225 | I234 六列原签 66e7d62ff86d |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 704 / 789 | 226 | I234 六列原签 c63bd6e60c27 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 705 / 790 | 227 | I234 六列原签 5592de0f4bd2 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 706 / 791 | 228 | I234 六列原签 55558a7c669a |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 707 / 792 | 229 | I234 六列原签 fa3a284028d1 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 708 / 793 | 230 | I234 六列原签 65a0c3f680c4 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | 709 / 794 | 231 | I234 六列原签 df8c18e87551 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | 710 / 795 | 232 | I234 六列原签 52989ad3fd67 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | 711 / 796 | 233 | I234 六列原签 9760121e0cf6 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | 712 / 797 | 234 | I234 六列原签 8904569d8a78 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | 713 / 798 | 235 | I234 六列原签 16d84456584d |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | 714 / 799 | 236 | I234 六列原签 f1488e0c8172 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | 715 / 800 | 237 | I234 六列原签 22c41a416185 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | 716 / 801 | 238 | I234 六列原签 12ec7a2f54b5 |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | 717 / 802 | 239 | I234 六列原签 6bb89cfb4a0a |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | 718 / 803 | 240 | I234 六列原签 6e882d4e0809 |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | 719 / 804 | 241 | I234 六列原签 136a779e691e |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | 720 / 805 | 242 | I234 六列原签 2bcaf0aafdc5 |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | 721 / 806 | 243 | I234 六列原签 ab6f827b33d1 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭 | 722 / 807 | 244 | I234 六列原签 928263ebb693 |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证 | 723 / 808 | 245 | I234 六列原签 4e1d66667aa4 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 维持已闭 | 724 / 809 | 246 | I234 六列原签 607674342416 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 维持已闭 | 725 / 810 | 247 | I234 六列原签 074b72752270 |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证 | 726 / 811 | 248 | I234 六列原签 fdac3c53c0d0 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭 | 本次签闭 | 727 / 812 | 249 | I234 六列原签 20c699abe749 |
| MyOS2:234:U234-01 | 维持技术待证 | 本批新增技术待证 | 728 / 813 | 250 | I234 六列原签 83024d01ac17 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 本次签闭 | 本批新增开放文档 | 729 / 814 | 251 | I234 六列原签 8953bd10200b，D235.L454–458 五格逐项核签 |
| MyOS2:235:U235-01 | 本批新增技术待证 | 作者具名首登 | FIRST235.L10 | 465–485 | 84 门 279 项原判据，C305.L471 与双图六份样本端点 |

D00-234 已另签 CLOSED_BY_REVIEW_235。D00-235 为空，审后 128/0/85/213。

## 本人实读、原分支与核验界限

Owner 在 X17 原生轮 01a2afdb-b5a9-7420-8285-46916593c667、序号 3806 授权推进 231–235。工作令第 30、31 条和现有订阅适用。X17 01a291e4-a608-7b33-b178-45ff34624829 唯一协调、采纳和发表，客户端 gpt-6.3-astra / ultra。235 作者 MYOS2-LEAD-002-CODEX-EXEC-95，01a2b0aa-f251-7f13-942b-d99dc2c13315，gpt-6.2-sol / max。本独审身份列于署名，以上后端均为 UNATTESTED。

| 规范项 | 逻辑文件 · 固定版 | 实读行 | 全文 / 原段 SHA | 本人完整返回序号 |
| --- | --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md · 5921852b2a59 | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 46/51/56 |
| 2 | agent-workspace/README.md · 5921852b2a59 | L1–52 | 3eacc59b473a / 3eacc59b473a | 56/61 |
| 3 | agent-workspace/conventions.md · 5921852b2a59 | L1–63 | 78cf52c177ed / 78cf52c177ed | 61 |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md · 5921852b2a59 | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 61 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md · 5921852b2a59 | L1–108 | 87611ad53e68 / 87611ad53e68 | 61 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md · 5921852b2a59 | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 61/66 |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md · 5921852b2a59 | L1–45 | 3c4665950f27 / 3c4665950f27 | 66 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md · 5921852b2a59 | L1–79 | a60f26834a71 / a60f26834a71 | 66 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md · 5921852b2a59 | L1–68 | 4170527390d2 / 4170527390d2 | 66 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md · 5921852b2a59 | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 66 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md · 5921852b2a59 | L1–65 | 256e51a561a5 / 256e51a561a5 | 66 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md · 5921852b2a59 | L1–68 | 94610f2cbccc / 94610f2cbccc | 66/71 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md · 5921852b2a59 | L1–140 | b48ecd092860 / b48ecd092860 | 71 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md · 5921852b2a59 | L1–59 | 078c013e797e / 078c013e797e | 71 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md · 5921852b2a59 | L1–67 | 15df133f06ce / 15df133f06ce | 71/76 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md · 5921852b2a59 | L1–122 | 5663f6a293fe / 5663f6a293fe | 76 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md · 016ab9422da4 | L1–17 | 747381e11a89 / 747381e11a89 | 76 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md · 590e4eb16508 | L1–35 | d93ef66c34dc / d93ef66c34dc | 76/81 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md · 590e4eb16508 | L1–33 | 2895ff5b585b / 2895ff5b585b | 81 |
| 20 | current/behavior-guidance-entry.md · b234c6c91a2e | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 81 |
| 21 | agent-guidance/model-registry.md · b234c6c91a2e | L1–94 | d028276fd654 / d028276fd654 | 81/86 |
| 22 | README.md · 273f02080353 | L1–44 | 6470d9888f7e / 6470d9888f7e | 86 |
| 23 | commands/receive-mnemosyne-handoff.md · 273f02080353 | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 86 |
| 24 | current/human-approved-spec.md · 273f02080353 | L186–205 | 6565dda20b88 / 2bdde7d5727a | 86 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md · 273f02080353 | L445–595 | 44623fc0b5cd / cac638b16b60 | 86/91 |
| 26 | 07-review-kit.tar.gz!README.md · 590e4eb16508 | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 91 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md · 590e4eb16508 | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 91 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md · 590e4eb16508 | L1–572 | c875594cc212 / c875594cc212 | 91/96/101/106 |

本人 28 项共 13 段，每段完整接收后另次确认。末段序号 106，另次确认 111，本人读账 cc42ac517820。作者末段 87，另次确认 92，上批实际回执另次返回 136，首次 G00 独立返回 196。

| 同轮固定件 | 发布提交 / Blob | 本人完整行段 · 返回序号 · 原窗 SHA | 作者完整返回序号 |
| --- | --- | --- | --- |
| C305 | 5921852b2a59 / 3648d0d16427 | L1–358 · 136 · fb6c80215191、L359–576 · 141 · d67dc6dc5a2f | 109/99/104 |
| AD234 | 5921852b2a59 / 0f10930d4173 | L1–427 · 146 · 40e6d92dcc57、L428–771 · 151 · 3402bb9def91、L772–872 · 156 · bd24262cfc42 | 109/114/119/124 |
| K234 | 5921852b2a59 / 2b39925207df | L1–185 · 175 · c25a617ea3b8 | 129 |

| 分支差别 | time / direct / 历史原行 | time 与历史四计数 | direct 与历史四计数 | 现行 / 历史行 SHA |
| --- | --- | --- | --- | --- |
| flags | a039d9803ade L41 / 265f8a5a04cd L41 / e8e60cd19540 L40 | 1/1/0/0 | 1/1/0/0 | cbbe2a0a6613 / c507a180ec1d |
| panic | a039d9803ade L79 / 265f8a5a04cd L79 / e8e60cd19540 L79 | 1/1/0/0 | 1/1/0/0 | fbc05cdd7f27 / 274d8814828a |

启动原引分别从 CONV.L6、PROTO.L22、RETRY.L74 复开，含尾 SHA 为 35a326e1d050、face5cd8d85d、5b7332ae86e9。14 个整词在八个固定树范围核查文件数、行数及命中原行。三棵内核树 Q01–Q05 各 1/1，Q06–Q11 各 2/2，Q12 为 1/1，Q13 为 2/3，额外的换算名为 1/1。四棵上次文档树各项均零。当前主线另记录合同发表后的自身引用。核过 252、287、292、302、304 号相邻合同的原题行。

| 件 | 登记来源 | 含尾物理窗 | 类型引用出现次数 |
| --- | --- | --- | --- |
| M | 60 | 343 | 315 |
| T | 9 | 202 | 131 |
| A | 5 | 88 | 0 |
| B | 5 | 88 | 0 |
| D | 135 | 6922 | 9312 |
| E | 65 | 357 | 146 |
| FIRST235 | 64 | 330 | 447 |

六件及技术首笔共核 206 个来源别名、8123 个去重类型坐标。6737 个去重的原对象键及声明行窗已逐一与实际首末行比对。T、E、M 显示的历史签行从已签 D 的五行补正取用，各记录含尾源窗及 D 署名。P1 公开路径和凭据形态检查通过。

选核 P9 条目 1/2/3/4/5/7/8/9/11/13，包括身份、实引、两处分支差异、启动句、符号、模型及原生用量。第 6 项外部技术断言为零，第 10 项源码变更为零，第 12 项核六个新增常规文件。P7 记录待证条件，P8 按实发字节冻结。完整本地 P9、项目运行及真实 I/O 均为 NOT_RUN。

P13 本人原生计数事件 545，2026-12-26T05:31:06.590Z，事件短12 0f2958ab6d66。累计输入、其中缓存、输出、其中推理及总计为 9908659/9489567/34522/5442/9943181，最近一笔同序为 174587/173360/516/280/175103。已见单次最高输入 251678，报告窗口 258400。作者 M235 所引事件 357、事件短12 1be826b066b2 已核原笔。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-235　01a2b0c5-60f3-7630-8219-5d6d95684ac8　gpt-6.2-astra / max　UNATTESTED　2026-12-26T13:33:38.629+08:00（上海）。
