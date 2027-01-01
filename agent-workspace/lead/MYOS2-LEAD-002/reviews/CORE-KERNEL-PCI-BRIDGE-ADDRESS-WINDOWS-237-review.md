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
- agent-workspace/lead/MYOS2-LEAD-002/307-kernel-pci-bridge-address-windows-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md
open_questions:
- R237-01 待补 E237 三个固定源码版本各 15 处符号命中的原文件、单行登记、计数及原署名。
- R237-02 待补 U236-01 的 C307.L319、L321、D236.L441–461 与五个原判据，分别纠正首笔空行及 D237 的 85 门指针。
- U237-01 和继承的 86 门按各自最初权限、原证和重开条件待证。
followup_id: CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b226-d91e-7e12-a78e-161d168dae67
    canonical: MYOS2-LEAD-002-CODEX-EXEC-97
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b23d-9e86-71f3-b040-87aeb5fbc3d0
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-237
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b24f-90e1-7320-acbe-22f7ef183464
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-238
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-97
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-237
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-238
published_by: MYOS2-A-X17
reviewed_exec_short12: e355cab05900
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 16/16/0
independent_recheck_P6: 16/16/0
independent_report_sha256_short12: 785b89570ade
designed_contract_sha256_short12: 29b10a062158
D00:
- R237-01
- R237-02
closed_items:
- R236-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第237批独立技术裁定与主线采纳

第 237 批 PCI 桥窗口十五案通过有界源码模型验收。两图各 195/134/61/134，P6 为 16/16/0。R236-01 与 D00-236 分别签闭。符号命中出典及 U236-01 历史索引各退一项，D00-237 开放 R237-01、R237-02，审后 129/2/87/218。

本席具名独审原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-97 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8092438312)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-237 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-238 提交[后继合同](../308-kernel-pci-pme-state-fields-contract.md)。

以下为独审原件，SHA-256 短12 为 `785b89570ade`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237
batch: 237
record_type: independent_review_original
evidence_class: 合同、固定源码、实发六件及原签的阶段二独立核验
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-237
reviewer_task_id: 01a2b23d-9e86-71f3-b040-87aeb5fbc3d0
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T20:23:10.660+08:00'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec: e355cab05900
exec_parent: 360b02f915bb
released_lead: 1746af8b7482
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
closed_items:
- R236-01
D00:
- R237-01
- R237-02
D00_235: EMPTY
D00_236: CLOSED_BY_REVIEW_237
D00_237: OPEN
author_P6: 16/16/0
recheck_P6: 16/16/0
P1: PASS
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- R237-01 待补 E237 三个固定源码版本各 15 处符号命中的原文件、单行登记、计数及原署名。
- R237-02 待补 U236-01 的 C307.L319、L321、D236.L441–461 与五个原判据，分别纠正首笔空行及 D237 的 85 门指针。
- U237-01 和继承的 86 门按各自最初权限、原证和重开条件待证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/307-kernel-pci-bridge-address-windows-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-bar-slot-layout236-reviewed-pci-bridge-address-windows237.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md
source_versions: 提交、原路径、版本、Blob 与含尾摘要见下表及各件独立原窗。
source_ranges: 物理行从 1 起，范围包括两端及行尾。有类型值摘要使用保序紧凑 UTF-8 JSON。
author_frozen:
- 128
- 1
- 87
- 216
after_review:
- 129
- 2
- 87
- 218
first_return:
- CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01
- CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02
---

# 第 237 批 PCI 桥后地址窗口独立裁定

第 237 批 PCI 桥窗口十五案通过有界源码模型验收。两图各 195/134/61/134，P6 为 16/16/0。R236-01 与 D00-236 分别签闭。符号命中出典及 U236-01 历史索引各退一项，D00-237 开放 R237-01、R237-02，审后 129/2/87/218。

技术裁定 PASS_BOUNDED_SOURCE_MODEL。正式裁定 RETURN_DOCUMENTATION。两项退回只涉及可复开的出处。第 237 批作者为 MYOS2-LEAD-002-CODEX-EXEC-97，实例 01a2b226-d91e-7e12-a78e-161d168dae67，可见 gpt-6.2-sol / max，后台认证 UNATTESTED。主线采纳和发表由 MYOS2-A-X17 办理。

## R236-01 的补正与 D00-236 的独立判闭

冻结 D236 的 Blob 为 4ec1186c6baf，内容短12 639257b28dd8。L459 的字符串 /new_technical_gap/related_prior_scope/implementation_rule 仍为 C306.L450。L27 中 /source_ranges 的 6416 键仍缺这一精确键。首退原笔 5f3beaee95c2 由 REVIEW-236 本人于上海 19:15:22.448 签署，见 I236.L70–85、L713、L764。FIRST236.L37 的同型字符串、L23–49 的相关对象和末签均与原笔相合。

| C306 原窗 | 用途 | 含尾 B/LF/CR/TAB · SHA | 冻结 D236 精确键 | FIRST236 实物及含尾 SHA |
| --- | --- | --- | --- | --- |
| C306.L448 | 原门唯一授权 | 364/1/0/0 · 904f9052db32 | 有 | FIRST236.L6399-6413 · 2403753f6d9a |
| C306.L448-452 | 授权和说明宽窗 | 1404/5/0/0 · e0179d824865 | 有 | FIRST236.L6414-6428 · a27e9f709bda |
| C306.L450 | 原门比较、签署和冻结实施规则 | 783/1/0/0 · 5ecb84b8cccf | 缺 | FIRST236.L6429-6443 · c73755a7d0f6 |
| C306.L452 | 原门实施边界 | 255/1/0/0 · d8b7896a402c | 有 | FIRST236.L6444-6458 · 260daa5538fa |

D237.L26 登记 C306 固定提交 1f153e2b6b2f、Blob 6e4015e08eef、全文 58e0008adf07。D237.L27 的 /source_ranges/C306.L450 可单独取值，L457 的 /R236_01_repair/exact_implementation_rule 使用该单行。T、E、M 各自 L28 的 /consumption_index/deferred 同时直取这两个键、D237 冻结签行及各自登记的 C306.L450。FIRST236 于 2026-12-26T18:45:51.761595+08:00 签署，原先四处登记与原字节一致。R236-01 本席独立签 CLOSED。

D00-236 单独签 CLOSED。I236.L27–28 的实际一项清单、L499–713 的 215 行及 L715 的独立 OPEN 原签相合。D237.L34 的唯一成员 R236-01 已具名判闭。U236-01 的构建、配置字角色与直接消费者原证继续待证。

## R237-01　符号命中没有完整的本件单行出处

E237.L28 的 /consumption_index/symbol_search 给出 12 个符号在三个版本的文件数、行数及 definition_path_matches。独立按固定提交在 mykernel 中逐词复搜，三版各有 15 处，计数均相合。E237.L26 的 18 个版本和 L27 的 178 个原窗中，同版单行只能查回 10/45 处。42 个明列的定义文件行号中 32 个缺本版精确原窗。每版另有一处参与计数的驱动私有头声明，位于 mykernel/drivers/pci/pci.h 第 243 行。C307.L348 要求实际消费的原文件、固定版本、精确源窗、含尾摘要及用途。

| 版本 | 提交 | 实查命中 | 明列行号 | 明列缺单行 | 总缺单行 |
| --- | --- | --- | --- | --- | --- |
| time | a039d9803ade | 15 | 14 | 4 | 5 |
| direct_master | 265f8a5a04cd | 15 | 14 | 14 | 15 |
| historical_master | e8e60cd19540 | 15 | 14 | 14 | 15 |

下表按源物归并三个独立提交。每格在对应提交重取源字节。最后一列按 time、direct master、historical master 排列。

| 符号 | 源码位置 | 原行 SHA 短12 | 三版原登记 |
| --- | --- | --- | --- |
| pci_setup_device | 驱动声明 L243 | 1652757bb589 | 缺/缺/缺 |
| pci_setup_device | PROBE L102 | b2ee3207220f | 缺/缺/缺 |
| pci_setup_device | PROBE L111 | f665d57d317f | 缺/缺/缺 |
| pci_setup_device | PROBE L299 | 9850ecc7e032 | 缺/缺/缺 |
| PCI_base_configuration_space | DEV L114 | 63ca98f9f7bb | 缺/缺/缺 |
| PCI_IO_RANGE_TYPE_MASK | REG L136 | de60b2d30310 | 有/缺/缺 |
| PCI_IO_RANGE_TYPE_16 | REG L137 | bf0632175a5e | 有/缺/缺 |
| PCI_IO_RANGE_TYPE_32 | REG L138 | ba6a23c0d599 | 有/缺/缺 |
| PCI_IO_RANGE_MASK | REG L139 | 065aa4bd3b1e | 有/缺/缺 |
| PCI_MEMORY_RANGE_TYPE_MASK | REG L144 | cfbd7f7065ff | 有/缺/缺 |
| PCI_MEMORY_RANGE_MASK | REG L145 | e8ab02c2e561 | 有/缺/缺 |
| PCI_PREF_RANGE_TYPE_MASK | REG L148 | 0428258fb4f0 | 有/缺/缺 |
| PCI_PREF_RANGE_TYPE_32 | REG L149 | 343205656cdd | 有/缺/缺 |
| PCI_PREF_RANGE_TYPE_64 | REG L150 | 7f03fb2bae29 | 有/缺/缺 |
| PCI_PREF_RANGE_MASK | REG L151 | 3c738a93d801 | 有/缺/缺 |

三个版本共 12 个文件版本，E 登记其中三个 time 文件。九个缺登记的文件版本及逐行证据已留首退原笔。应保留 E237 的原值，另件逐版复开全部 45 处并补齐每个命中、原行、整件身份及用途，复核 16 个已吻合的定义内引文。

## R237-02　U236-01 的判据索引与冻结位置

FIRST237.L5264 的 /first_comparison/MyOS2:236:U236-01/original_criteria_index 是 C307.L320。D237.L27 及 FIRST237 的原窗表都把这一行登记为“第236批门初发对象及原根”。它只有一个换行。D237.L342 的 /technical_gates/MyOS2:236:U236-01/frozen_index 另指 D236.L255–340，该窗含前 85 门，按限定 ID 查 U236-01 得零项。同一条记录的 original 根仍可正确复开。

| 位置 | 实物内容 | 含尾 B/LF/CR/TAB · SHA |
| --- | --- | --- |
| C307.L319 | 准确的第 236 批根表行 | 127/1/0/0 · 10ac013df5fb |
| C307.L320 | 被指作根及判据的空行 | 1/1/0/0 · 01ba4719c80b |
| C307.L321 | 五个原判据名称 | 585/1/0/0 · 779465724711 |
| D236.L255-340 | 前 85 门的原表 | 306201/86/0/0 · c086e338134b |
| D236.L441-461 | U236-01 的 20 键原根 | 33974/21/0/0 · df6bdd331424 |
| D237.L342 | 含错误冻结指针的实际记录 | 8969/1/0/0 · 37663aaab7fc |
| FIRST237.L5264 | 首笔中直接使用空行的字段 | 45/1/0/0 · 588e95cfe16c |

| 实际判据 | D236 有型原键 | 固定原窗 | 有类型值 SHA |
| --- | --- | --- | --- |
| scope | /new_technical_gap/scope | D236.L452 | 079ef68c538a |
| authorization_needed | /new_technical_gap/authorization_needed | D236.L453 | ce7edeed482a |
| evidence_needed | /new_technical_gap/evidence_needed | D236.L454 | c4be43e5777e |
| reopen_when | /new_technical_gap/reopen_when | D236.L455 | 6399ed74c33a |
| related_prior_scope | /new_technical_gap/related_prior_scope | D236.L459 | 39dc01ceb412 |

D236 新门根值 14b06fb8400e。先前 85 门在旧表有 284 个判据，另计 U236-01 的五键得 289。五个有类型字段和本次 U237 的技术比较均可复算。后继应在另件保留两处旧指针与空行证据，按实际根、五判据及各自签者重列准确位置，复核后签消费者。首笔另有 C307.L76 的入口标题，D237.L487 已据 C307.L78 与 Owner 原轮明确其用途。

| 首次退回 | 本席首次观测〔上海〕 | 原生返回 | 首退签时〔上海〕 | 首退原件 SHA |
| --- | --- | --- | --- | --- |
| R237-01 | 2026-12-26T20:14:55.839+08:00 | 344 | 2026-12-26T20:16:59.027+08:00 | 12b1d6bc11d9 |
| R237-02 | 2026-12-26T20:15:25.461+08:00 | 367 | 2026-12-26T20:16:59.427+08:00 | cc74f873e796 |

## 固定源码、十五案与两个方向

time 的 REG.L79、L81 定义头型掩码和桥值。PROBE.L120、L125–126 取得头型、提取低七位和多功能位。L242–251 的桥分支及读取调用位于行注释。DEV.L114–212 的活动联合体在 L156–170 给出各对字段，L69–112 属于注释。偏移 0x20 在普通头为 BAR4，在桥头为普通内存窗口基址。两种解释分别由 REG.L99、L142 与 DEV.L137、L160 对应。

| 源件 | 固定路径 | 版本 / Blob | 全文 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- |
| REG | mykernel/include/uapi/asm-generic/pci_regs.h | a039d9803ade / c94ea649681d | 61841/1136/0/2973 · 2b63a298f700 |
| DEV | mykernel/include/linux/device/pci.h | a039d9803ade / ea7f708f9879 | 105777/2815/0/5672 · 775cc51862f7 |
| PROBE | mykernel/drivers/pci/probe.c | a039d9803ade / e808a2e9aa98 | 8664/301/0/389 · 95278ad0ab1f |
| KT | mykernel/include/linux/kernel/asm-generic/int-ll64.h | a039d9803ade / 101d49bbd30f | 906/41/0/79 · e169e4f1c4f8 |
| UT | mykernel/include/uapi/asm-generic/int-ll64.h | a039d9803ade / 14802a5ae5f4 | 874/38/0/53 · 99eec9bd74a3 |

IO 低段 0x1c/0x1d 为 u8，高段 0x30/0x32 为 u16，取 4096 字节粒度。MEM 低段 0x20/0x22 为 u16，粒度 1048576 字节。PREF 低段 0x24/0x26 为 u16，高段 0x28/0x2c 为 u32，粒度同 MEM。A 以字段位宽投影低段掩码，再左移 8 或 16 位。宽模式的两个高字分别左移 16 或 32 位。限址并入粒度减一。B 独立以低段除 16 的商余、高字每单位 16 或 4096 个块取得首末块，末端取下一块首减一。跨度用数学整数，查询地址取整块号。

| 案 | 终态 | 模式 | 基址 | 含末字节的限址 | 跨度 B | 归属 | 每图候选/正/零/取数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | ORDERED | IO16 | 0x2000 | 0x3fff | 8192 | 真 | 13/11/2/11 |
| V02 | ORDERED | IO32 | 0x14000 | 0x26fff | 77824 | 真 | 13/12/1/12 |
| V03 | ORDERED | IO32 | 0xfffff000 | 0xffffffff | 4096 | 真 | 13/12/1/12 |
| V04 | REVERSED | IO16 | 0x3000 | 0x2fff | ∅ | ∅ | 13/9/4/9 |
| V05 | TYPE_MISMATCH | ∅ | ∅ | ∅ | ∅ | ∅ | 13/4/9/4 |
| V06 | ORDERED | MEM32 | 0x80000000 | 0x801fffff | 2097152 | 假 | 13/11/2/11 |
| V07 | ORDERED | MEM32 | 0x0 | 0xffffffff | 4294967296 | 真 | 13/11/2/11 |
| V08 | ORDERED | PREF32 | 0x20000000 | 0x200fffff | 1048576 | 假 | 13/11/2/11 |
| V09 | ORDERED | PREF64 | 0xfff00000 | 0x1000fffff | 2097152 | 真 | 13/12/1/12 |
| V10 | ORDERED | PREF64 | 0xfffffffffff00000 | 0xffffffffffffffff | 1048576 | 真 | 13/12/1/12 |
| V11 | UPPER_MISSING | PREF64 | ∅ | ∅ | ∅ | ∅ | 13/7/6/7 |
| V12 | TYPE_UNMODELED | ∅ | ∅ | ∅ | ∅ | ∅ | 13/4/9/4 |
| V13 | HEADER | ∅ | ∅ | ∅ | ∅ | ∅ | 13/2/11/2 |
| V14 | TYPE_UNMODELED | ∅ | ∅ | ∅ | ∅ | ∅ | 13/4/9/4 |
| V15 | ORDERED | PREF64 | 0x0 | 0xffffffffffffffff | 18446744073709551616 | 真 | 13/12/1/12 |

V04 先判逆序，保留两端；V06、V08 的区间成立而查询为假，E12 各取一次。V08 冗余的两个高字随输入保留，宽高段未消费。V09 跨越 4 GiB。V11 的零基址高字确已给出，限址高字缺席，E06 仍消费一对存在状态。V13 在 CardBus 头型停止。V07、V15 分别覆盖完整 32、64 位域，跨度为最大地址加一。

| 边 | A 有序输入 → 目标 | B 有序输入 → 目标 | B 箭头行 | 各图全量 | 各图三案 |
| --- | --- | --- | --- | --- | --- |
| E01 | H → layout | H → layout | 41 | 15/15/0/15 | 3/3/0/3 |
| E02 | layout → fields | layout → fields | 58 | 15/14/1/14 | 3/3/0/3 |
| E03 | fields → tags | fields → tags | 75 | 15/14/1/14 | 3/3/0/3 |
| E04 | tags → mode | tags → mode | 92 | 15/11/4/11 | 3/3/0/3 |
| E05 | mode → low_parts | mode → low_block_quotients | 109 | 15/11/4/11 | 3/3/0/3 |
| E06 | mode → upper_presence | mode → upper_presence | 126 | 15/6/9/6 | 3/3/0/3 |
| E07 | upper_presence → high_parts | upper_presence → high_block_contributions | 143 | 15/5/10/5 | 3/2/1/2 |
| E08 | mode → high_parts | mode → high_block_contributions | 160 | 15/5/10/5 | 3/0/3/0 |
| E09 | low_parts + high_parts → endpoints | low_block_quotients + high_block_contributions → block_interval_and_endpoints | 177 | 15/10/5/10 | 3/2/1/2 |
| E10 | endpoints → order | block_interval_and_endpoints → block_order | 194 | 15/10/5/10 | 3/2/1/2 |
| E11 | order + endpoints → span | block_order + block_interval_and_endpoints → block_span | 211 | 15/9/6/9 | 3/2/1/2 |
| E12 | order + endpoints + Q → member | block_order + block_interval_and_endpoints + Q → query_block_membership | 228 | 15/9/6/9 | 3/2/1/2 |
| E13 | case_evidence → outcome | case_evidence → outcome | 245 | 15/15/0/15 | 3/3/0/3 |

逐格核各源方向、候选、实际有序输入、上下文、条件、原类型、值、去向、是否进入、原因与次数。B 的 E13 用实际块跨度与查询块判定坐标，也能回到逻辑名。以下三案是两张图的 78 个原格。FIRST237、D、T、E、M 五个消费者各自重新定位，共 390 处。A/B 两列给原行和含行尾摘要。

| 案/边 | A 原格 | B 原属性 · 箭头/原格 | A / B 值 SHA | 实际取用 | 次数 |
| --- | --- | --- | --- | --- | --- |
| V02/E01 | L54 · 1265b49dd9cc | E01/case_V02 · L41/L43 · 50f9011f5cb9 | 74684cecf8a7 / 74684cecf8a7 | CONSUMED | 1 |
| V02/E02 | L55 · 8f5877589b66 | E02/case_V02 · L58/L60 · 41fa848a03b6 | 333778f5e6fc / 333778f5e6fc | CONSUMED | 1 |
| V02/E03 | L56 · fc9ce81ffe35 | E03/case_V02 · L75/L77 · 6f931371ee78 | 2d7c1e49c62d / 2d7c1e49c62d | CONSUMED | 1 |
| V02/E04 | L57 · 64eb98605a1a | E04/case_V02 · L92/L94 · e492fe928497 | 75ef96e00eee / 75ef96e00eee | CONSUMED | 1 |
| V02/E05 | L58 · c75baccab89b | E05/case_V02 · L109/L111 · f74e6b7fceac | fd186be37865 / b2ad030448f4 | CONSUMED | 1 |
| V02/E06 | L59 · 70dc8661d136 | E06/case_V02 · L126/L128 · 695af4d5b639 | 5df4815a430a / 5df4815a430a | CONSUMED | 1 |
| V02/E07 | L60 · 462745f2b8ad | E07/case_V02 · L143/L145 · 61229a12cc04 | 3b5a9dafbd48 / b1f74a2355f9 | CONSUMED | 1 |
| V02/E08 | L61 · 418b340a319a | E08/case_V02 · L160/L162 · 48a6d4242e10 | 7ecbd99cdc39 / 877c8be8bb9d | NARROW_MODE_REQUIRED | 0 |
| V02/E09 | L62 · 668fde7debe0 | E09/case_V02 · L177/L179 · d0d68821c6ec | 803fdac214b1 / 2bf97c087f59 | CONSUMED | 1 |
| V02/E10 | L63 · 173e48e7f0e2 | E10/case_V02 · L194/L196 · 63bedc11bdb3 | b271497092f1 / 2d79c8e04d4d | CONSUMED | 1 |
| V02/E11 | L64 · 792d2b2ef95e | E11/case_V02 · L211/L213 · d158bc26fdc0 | 918a50ae4cb3 / cf3984c3749a | CONSUMED | 1 |
| V02/E12 | L65 · ce76df203332 | E12/case_V02 · L228/L230 · c2834909fe50 | 02786ffe9cad / 82eedafa300f | CONSUMED | 1 |
| V02/E13 | L66 · 8cb4e59315a4 | E13/case_V02 · L245/L247 · 2888e24df82e | b7951b3e42f6 / bd156c0a6409 | CONSUMED | 1 |
| V11/E01 | L180 · 2453e49448bd | E01/case_V11 · L41/L52 · f58d57e9aa80 | 3246aacf887d / 3246aacf887d | CONSUMED | 1 |
| V11/E02 | L181 · 1c691246dfa3 | E02/case_V11 · L58/L69 · 24a495799994 | d684f2cf9640 / d684f2cf9640 | CONSUMED | 1 |
| V11/E03 | L182 · 026d8f08bbc1 | E03/case_V11 · L75/L86 · 8c55d77a9244 | b54497b9f219 / b54497b9f219 | CONSUMED | 1 |
| V11/E04 | L183 · a32000dbfe43 | E04/case_V11 · L92/L103 · 3b6a46cd0458 | 66810e5fab68 / 66810e5fab68 | CONSUMED | 1 |
| V11/E05 | L184 · d040b0a18d68 | E05/case_V11 · L109/L120 · 72380a768c75 | 37322105eecc / 4ab5d9c8fd5c | CONSUMED | 1 |
| V11/E06 | L185 · b2f8b483bbc1 | E06/case_V11 · L126/L137 · 189f21565aa0 | 080e6d23e514 / 080e6d23e514 | CONSUMED | 1 |
| V11/E07 | L186 · 54c1f8a9e4e8 | E07/case_V11 · L143/L154 · ef1d8cd6a321 | 0686e42db7d5 / 9767f83bd603 | UPPER_MISSING | 0 |
| V11/E08 | L187 · e7a5345ce713 | E08/case_V11 · L160/L171 · bd28329326b6 | 973c1a9a2539 / 85e6410f799c | NARROW_MODE_REQUIRED | 0 |
| V11/E09 | L188 · 9e633adb7f7a | E09/case_V11 · L177/L188 · 4258d9ae4698 | afb2e5f56f61 / 2a18a4a6fd56 | UPPER_MISSING | 0 |
| V11/E10 | L189 · b5c1261413a4 | E10/case_V11 · L194/L205 · a122a8cd433b | 2119ce82acc8 / 5c5b2dffef26 | UPPER_MISSING | 0 |
| V11/E11 | L190 · da60797b9e22 | E11/case_V11 · L211/L222 · 923e8e1fc825 | 1acc20e4a824 / 1a2a26fd2580 | UPPER_MISSING | 0 |
| V11/E12 | L191 · a9b0ea99e32d | E12/case_V11 · L228/L239 · baf6c3f28449 | 144517b95aa0 / 8d5a5eb78bfa | UPPER_MISSING | 0 |
| V11/E13 | L192 · 135630e29b11 | E13/case_V11 · L245/L256 · 69fb196ff3de | 1e9178bfd2dc / 1e9178bfd2dc | CONSUMED | 1 |
| V15/E01 | L236 · a8f32995195c | E01/case_V15 · L41/L56 · 0fd1b5c3f312 | 9881ef9f4388 / 9881ef9f4388 | CONSUMED | 1 |
| V15/E02 | L237 · 051e2d885d52 | E02/case_V15 · L58/L73 · e6bc14508e66 | 6b282b703248 / 6b282b703248 | CONSUMED | 1 |
| V15/E03 | L238 · 0094a17d7dfd | E03/case_V15 · L75/L90 · 12fdb1396e67 | 998f68069d86 / 998f68069d86 | CONSUMED | 1 |
| V15/E04 | L239 · b77e6f895a54 | E04/case_V15 · L92/L107 · 89e4b926d502 | 5c99e4d7258e / 5c99e4d7258e | CONSUMED | 1 |
| V15/E05 | L240 · 46339290a43b | E05/case_V15 · L109/L124 · 931e4e3f719e | 3d99a52366c3 / 4e0312cc780a | CONSUMED | 1 |
| V15/E06 | L241 · ca59c6cd09c9 | E06/case_V15 · L126/L141 · a39b380ed9c4 | 8e7fd00177db / 8e7fd00177db | CONSUMED | 1 |
| V15/E07 | L242 · 468da596630b | E07/case_V15 · L143/L158 · a56a5e709352 | 658e7c33cd16 / 57c989a2a237 | CONSUMED | 1 |
| V15/E08 | L243 · aeb620dd014f | E08/case_V15 · L160/L175 · c7826f10e385 | 8f5b4e597b08 / c33b81b59605 | NARROW_MODE_REQUIRED | 0 |
| V15/E09 | L244 · 0e5e8d804b82 | E09/case_V15 · L177/L192 · 72d8d64cd7d2 | e427833f1f72 / f486486da43d | CONSUMED | 1 |
| V15/E10 | L245 · 7273c59e5309 | E10/case_V15 · L194/L209 · 5ba9c9eb1e0b | e054ab0b7901 / 45371f6401f7 | CONSUMED | 1 |
| V15/E11 | L246 · adeca4278c15 | E11/case_V15 · L211/L226 · dd6f6cda5790 | 742f9fa9ae09 / e051faf1fa2d | CONSUMED | 1 |
| V15/E12 | L247 · eee0534e742a | E12/case_V15 · L228/L243 · a828df1db8b0 | c8301a4cb3cb / 55758aa12edb | CONSUMED | 1 |
| V15/E13 | L248 · fba0a4f498db | E13/case_V15 · L245/L260 · a8910c4b1426 | a0f072bc8721 / b63d359b7b14 | CONSUMED | 1 |

## 六件、引文和发表后回读

| 件 | 文件 | 实发 Blob | B/LF/CR/TAB · SHA | 作者上海签时 | 签行 | 源件/原窗/有类型消费 |
| --- | --- | --- | --- | --- | --- | --- |
| A | facts-and-boundaries.yaml | 1cabfae56530 | 105398/249/0/0 · 901b6f125fac | 2026-12-26T19:47:33.482756+08:00 | 249 | 6/81/0 |
| B | kernel-pci-bridge-address-windows-paths.dot | 568ccd39cf60 | 126262/262/0/0 · f1632935b37b | 2026-12-26T19:47:33.489080+08:00 | 38 | 6/81/0 |
| D | deferred-findings.yaml | c0d0467dc143 | 1718907/489/0/0 · 59620916def3 | 2026-12-26T19:56:50.108149+08:00 | 489 | 137/6008/2540 |
| T | kernel-pci-bridge-address-windows.md | fe180892493f | 69760/90/0/0 · 7fb9e00ca9f2 | 2026-12-26T19:58:41.333965+08:00 | 31 | 9/148/148 |
| E | evidence.md | 2fd4bf8f37e2 | 83261/188/0/81 · 0555d36e17a7 | 2026-12-26T19:58:41.803620+08:00 | 31 | 18/178/139 |
| M | MANIFEST.md | 245e8a5bc2e4 | 133469/62/0/0 · 8ccc1ecb259d | 2026-12-26T19:58:42.046705+08:00 | 31 | 59/282/213 |

190 个别名逐一校验整件原字节与版本。各有类型消费复开 2678 种独立的原键/窗/值组合，2561 个不同有类型结构窗口均覆盖该键的完整物理值。直接字符串地址也逐项查每件自己的索引。R237-01 的命中行以数值数组表示，R237-02 的空行本身有登记，故还要核真实语义和用途。

| 件 | 直接命名次数 | 不同直接原窗 | 未登记字符串窗 |
| --- | --- | --- | --- |
| M | 390 | 280 | 0 |
| T | 284 | 146 | 0 |
| A | 99 | 76 | 0 |
| B | 99 | 76 | 0 |
| D | 4211 | 3083 | 0 |
| E | 278 | 171 | 0 |
| FIRST237 | 666 | 434 | 0 |

P6 据实发六件重新计数。E 有 16 个正式标签，M/T/A/B/D 各零。逐条检查关联到固定源码的链接、本行所在定义、原行尾及代码块。

| 槽 | 有名定义 | 引用原窗 | 定义导航 | 依赖 | 实发 E 标签行 | 原引 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- | --- | --- |
| Q01 | pci_setup_device | PROBE.L125-126 | PROBE.L111-283 | E01 | 41 | 77/2/0/2 · 305e06f0ea9e |
| Q02 | PCI_base_configuration_space | DEV.L156-157 | DEV.L114-212 | E02 | 51 | 35/2/0/12 · 6074ad8b3acd |
| Q03 | PCI_base_configuration_space | DEV.L160-161 | DEV.L114-212 | E02 | 61 | 45/2/0/12 · 76d6afea32f9 |
| Q04 | PCI_base_configuration_space | DEV.L163-164 | DEV.L114-212 | E02 | 71 | 71/2/0/12 · ae5fab9cfe56 |
| Q05 | PCI_base_configuration_space | DEV.L166-167 | DEV.L114-212 | E06/E07 | 81 | 99/2/0/12 · bddfbbe5ef1a |
| Q06 | PCI_base_configuration_space | DEV.L169-170 | DEV.L114-212 | E06/E07 | 91 | 65/2/0/12 · 392bb6fc7994 |
| Q07 | PCI_IO_RANGE_TYPE_MASK | REG.L136 | REG.L136 | E03 | 101 | 64/1/0/3 · de60b2d30310 |
| Q08 | PCI_IO_RANGE_TYPE_16 | REG.L137 | REG.L137 | E04/E08 | 110 | 36/1/0/2 · bf0632175a5e |
| Q09 | PCI_IO_RANGE_TYPE_32 | REG.L138 | REG.L138 | E04/E06 | 119 | 36/1/0/2 · ba6a23c0d599 |
| Q10 | PCI_IO_RANGE_MASK | REG.L139 | REG.L139 | E05 | 128 | 68/1/0/2 · 065aa4bd3b1e |
| Q11 | PCI_MEMORY_RANGE_TYPE_MASK | REG.L144 | REG.L144 | E03 | 137 | 44/1/0/1 · cfbd7f7065ff |
| Q12 | PCI_MEMORY_RANGE_MASK | REG.L145 | REG.L145 | E05 | 146 | 42/1/0/2 · e8ab02c2e561 |
| Q13 | PCI_PREF_RANGE_TYPE_MASK | REG.L148 | REG.L148 | E03 | 155 | 42/1/0/1 · 0428258fb4f0 |
| Q14 | PCI_PREF_RANGE_TYPE_32 | REG.L149 | REG.L149 | E04/E08 | 164 | 38/1/0/2 · 343205656cdd |
| Q15 | PCI_PREF_RANGE_TYPE_64 | REG.L150 | REG.L150 | E04/E06 | 173 | 38/1/0/2 · 7f03fb2bae29 |
| Q16 | PCI_PREF_RANGE_MASK | REG.L151 | REG.L151 | E05 | 182 | 40/1/0/2 · 3c738a93d801 |

平台回执依据本机保存的原字节和固定 Git 对象复读。实发 e355cab05900 唯一父 360b02f915bb，旧树 2746 项全同，仅新增六件共 2237057 B，现有 2752 项。活动和固定 Contents 以及 API Blob 均与实发文件逐字相同；D 的两份 Contents 由对应原始通道取全。PR16/17 的正文、评论四字段、行评和 reviews 均分页至空，前后只增加 PR17 作者回执 8092438312。

| 回读 | 上海时刻 | 正/负标记 | 直取评论数 | PR16 issue/行评/reviews 逐页 | PR17 issue/行评/reviews 逐页 |
| --- | --- | --- | --- | --- | --- |
| G00 | 2026-12-26T19:43:32+08:00 | 789/2318 | 211 | 74/0 · 0 · 1/0 | 100/100/100/100/75/0 · 0 · 30/0 |
| X17 | 2026-12-26T20:02:06+08:00 | 790/2317 | 212 | 74/0 · 0 · 1/0 | 100/100/100/100/76/0 · 0 · 30/0 |
| author | 2026-12-26T20:03:17+08:00 | 790/2317 | 212 | 74/0 · 0 · 1/0 | 100/100/100/100/76/0 · 0 · 30/0 |

作者本人 G00 原生返回 256；X17 与作者分别完成 G04 后，作者于 2026-12-26T20:04:44.124954+08:00 签停笔。作者 G04 原生返回 615。本席检查启动公约 CONV.L6、协议 PROTO.L22、重试纪律 RETRY.L74。time 与 direct master 的 FLAGS 和 PANIC 两个 Blob 分别同物，分别对历史 master 取四格 1/1/0/0。四 ref 的完整对象与本机保存的两套回读相合。

| 金丝雀 | time / 直接 master / 历史 master 物理行 | 现行行 SHA | 历史行 SHA |
| --- | --- | --- | --- |
| FLAGS | FLAGS_time.L41 / FLAGS_master.L41 / FLAGS_historical.L40 | cbbe2a0a6613 | c507a180ec1d |
| PANIC | PANIC_time.L79 / PANIC_master.L79 / PANIC_historical.L79 | fbc05cdd7f27 | 274d8814828a |

P1 六件公开身份、路径及凭据形态检查通过。P2、P6 按定义核引文。P3 核完整分支对象、金丝雀及启动原句。P4 限定到所见选项、注释和实际赋值。P5 外部技术断言 0。P7 待证依原门。P8 原树、旧退回及冻结件保全。P9 选核 1/2/3/4/5/7/8/9/11/13，完整本地 P9 为 NOT_RUN。P10 源码差分 0，P11 标明证据和阶段，P12 正常文件新增 6。P13 见本席签前用量。项目程序、编译、预处理、链接、Graphviz、VM 和实际 I/O 均为 NOT_RUN。

## 初发记录、历次签词与待证门

215 个冻结前限定 ID 的六列原签在 I236.L499–713，对应 AD236.L582–796，含尾短12 a504ad8b511c。原报告唯一嵌入 AD236.L84–847，零起始字节 3779，整件短12 a0c478fcb06e。下表按初发 D 文件绑定原提交、Blob、全文和签名字段。早期 55 件共 448 个历史签字段，D229 另两项。D229–236 共 80 个明确头字段和 57 个实际尾签键，D236 最后一键为 scope。

| 初发物 | C307 表行 | 固定提交 | Blob | 全文 SHA | 早期原签字段 | 尾签键数 / 原窗 |
| --- | --- | --- | --- | --- | --- | --- |
| OD174 | 257 | b1399c949365 | c81b9a45724b | 398b6196d06c | 5 | 0 / — |
| OD175 | 258 | 3221fd6694e9 | a66a6c581707 | 5ecce74e398f | 6 | 0 / — |
| OD176 | 259 | bebc77514916 | 77c1375c5c4a | 28dcd06f772c | 6 | 0 / — |
| OD177 | 260 | b96fa017a84c | 49c4f06742a6 | f79eb0bea32a | 6 | 0 / — |
| OD178 | 261 | 44222d7c168a | c55110b0bba0 | e3422e41eb11 | 6 | 0 / — |
| OD179 | 262 | 6ffe327fdab7 | 0366cee79d7c | 1aa7483a310e | 9 | 0 / — |
| OD180 | 263 | 341c0ed276d6 | 441fb44a45b7 | f493b3e6e9e5 | 9 | 0 / — |
| OD181 | 264 | f604678d9ef1 | 3dc3a8a1770b | aa103613d1de | 9 | 0 / — |
| OD182 | 265 | 792c5000c8c5 | e4507e5d6c53 | cc9d65f15dd7 | 9 | 0 / — |
| OD183 | 266 | e6afac9fce0a | e9a32ec83af6 | f90cf6343285 | 9 | 0 / — |
| OD184 | 267 | 2c5f2b3a0c4c | 54639bb4ce70 | ecb6348da76a | 9 | 0 / — |
| OD185 | 268 | 3e453ef865ee | b0868cf01fcd | ac18921c7d91 | 9 | 0 / — |
| OD186 | 269 | a920ec4d1014 | 56094b21993c | f10fc78cfaee | 9 | 0 / — |
| OD187 | 270 | c7ec472fb901 | 9e1ff679245e | ccc0bdf06a36 | 9 | 0 / — |
| OD188 | 271 | 40460128d004 | a7234c53395b | 40c213b784e2 | 9 | 0 / — |
| OD189 | 272 | e8a607809191 | cbf9e9cb4833 | 9a332a0f31e3 | 9 | 0 / — |
| OD190 | 273 | 06c13a4e7176 | d96df92b3c61 | 4c0e6b702b99 | 9 | 0 / — |
| OD191 | 274 | bca848e9ff22 | d4d815625f1d | e15fc8599a69 | 9 | 0 / — |
| OD192 | 275 | 5d728b2a17cd | 58841c9fb573 | b01ced01cebc | 9 | 0 / — |
| OD193 | 276 | 6d5a42f56122 | f88a0a4333ba | 63c4238d7a8d | 9 | 0 / — |
| OD194 | 277 | 1c334a46913b | f7244bcd63b3 | e1bf4828b866 | 9 | 0 / — |
| OD195 | 278 | 5609a30d6b6b | cf9118a9a75f | 920039973601 | 9 | 0 / — |
| OD196 | 279 | c1f4a50dcee0 | 6a73a3eb70f8 | b2bebf2b1a83 | 9 | 0 / — |
| OD197 | 280 | cc6afad68774 | 76c29ce79ada | 0a54c8e9ff91 | 9 | 0 / — |
| OD198 | 281 | b726e21576be | 2e987252e037 | fea5f53d413e | 9 | 0 / — |
| OD199 | 282 | e0e958f2f59d | 7ec8b1f35322 | 638b82133d74 | 9 | 0 / — |
| OD200 | 283 | 1e3cea1b4afd | beebd5fe6c80 | 6668aecdfb02 | 9 | 0 / — |
| OD201 | 284 | 98129d5da5ed | 3275c3664b30 | 54578677248f | 9 | 0 / — |
| OD202 | 285 | 477102a8ac40 | 92c677039d6b | 2c80d3477f0d | 9 | 0 / — |
| OD203 | 286 | a057d8d960e4 | c5be26050255 | 24636fd04f4a | 9 | 0 / — |
| OD204 | 287 | 37f4f7283f87 | 0c80e8b70623 | 0ac02c128bf1 | 9 | 0 / — |
| OD205 | 288 | 8a36a195b4bd | 5c86e7df9055 | 617f39ab4f3c | 9 | 0 / — |
| OD206 | 289 | f0a53e9be8cc | 82d096df3a93 | 18777c307309 | 9 | 0 / — |
| OD207 | 290 | b95a7b943914 | 52d13a9cc2a1 | 1e38ed4e0226 | 9 | 0 / — |
| OD208 | 291 | 00c3e397cfe8 | b57b7087955b | dda1739f0f24 | 9 | 0 / — |
| OD209 | 292 | c1aa06f3db5c | 688599f4a9fc | 8272de7c57d6 | 9 | 0 / — |
| OD210 | 293 | 70ec23a6e021 | e92eca9bbbae | 88d0507a6ab3 | 9 | 0 / — |
| OD211 | 294 | 65bdd0f9361d | d9c39d4bd39f | 7614e8786fd1 | 9 | 0 / — |
| OD212 | 295 | 3c125777367a | 929aa725b8da | 94b0e5417ead | 9 | 0 / — |
| OD213 | 296 | ec37b2660cd3 | 9353dd80a875 | f3fd0791c6dc | 9 | 0 / — |
| OD214 | 297 | ab5082b86f47 | 44c196272970 | 11a17f1313d4 | 9 | 0 / — |
| D215 | 298 | db74f81d30f9 | a7db623e07f0 | 57a495c5ff25 | 9 | 0 / — |
| D216 | 299 | d4b4805b5cd6 | cbb2c3667c7d | 72272935a77f | 9 | 0 / — |
| D217 | 300 | aac6ed240413 | 522770f17858 | c3314f23ade2 | 10 | 0 / — |
| D218 | 301 | de0a3519c60a | 34dcb3a025d1 | 97c844b52a87 | 10 | 0 / — |
| D219 | 302 | 10f03c00a907 | 299336a5d1dc | 5a34a8435425 | 9 | 0 / — |
| D220 | 303 | b66fb134d84a | 43586e51f037 | 94222f59b7f4 | 9 | 0 / — |
| D221 | 304 | 9810123f7254 | 1e92fd7efea2 | d35909090da6 | 10 | 0 / — |
| D222 | 305 | bff88e261b48 | 6162a2c185ce | 0bf61f3694bb | 10 | 0 / — |
| D223 | 306 | f87b6085b1a0 | 62bc7bbd29f8 | 2ccea048c790 | 10 | 0 / — |
| D224 | 307 | 1031eea0aeac | 03eb91bfa6d5 | 1610699ef7b1 | 1 | 0 / — |
| D225 | 308 | edd14796a535 | 44f958b07364 | b84050d1fb73 | 2 | 0 / — |
| D226 | 309 | 24f58445072b | bd9fe22ce6c9 | 49286b5fe879 | 2 | 0 / — |
| D227 | 310 | 4e2486c25b41 | aea4ec745128 | c9e509f884dc | 2 | 0 / — |
| D228 | 311 | 653a77340578 | 3dd9c3427c38 | f63fa756cd49 | 2 | 0 / — |
| D229 | 312 | bbab61ed8fc5 | fd3b4d568a2e | 5da6ab1ea563 | 2 | 7 / D229.L397 |
| D230 | 313 | a17d072bca0f | 459cf9b5ac2b | 46d728d0b888 | 0 | 7 / D230.L402 |
| D231 | 314 | 93e971b89b89 | 9fb8afaa2820 | 8d2acea289e4 | 0 | 7 / D231.L411 |
| D232 | 315 | 96d61c257a5b | 850cb82bdc8b | 239a9e9833bb | 0 | 7 / D232.L4141 |
| D233 | 316 | 1887885a9b4a | 907ed5d9a69c | 1cfc0387a14b | 0 | 7 / D233.L500 |
| D234 | 317 | 18df5fdb3297 | b7e19df11492 | e8a6b775ae1d | 0 | 7 / D234.L496 |
| D235 | 318 | 86f1323a969d | 6b8123553def | 3de898fd7ce3 | 0 | 7 / D235.L490 |
| D236 | 319 | 360b02f915bb | 4ec1186c6baf | 639257b28dd8 | 0 | 8 / D236.L464 |

下列 86 门均以固定初发原键重开，涉及 1108 个有序根字段，字符串 725、字典 67、布尔 198、列表 92、整数 26。FIRST237 逐门的 289 项原判据与原值、原类型核合。

| 限定 ID | 初发根键 | 初发物理窗 | 根字段数 | 有类型根值 SHA | 原判据数 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | /evidence_boundaries/0 | OD174.L51-67 | 10 | 8f7f3b7c4389 | 3 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | /evidence_boundaries/1 | OD174.L68-82 | 10 | dd82110248ee | 3 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | /evidence_boundaries/0 | OD175.L527-546 | 11 | f61fb0ce4690 | 3 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | /evidence_boundaries/1 | OD175.L547-562 | 10 | 47066cde47cb | 3 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | /evidence_boundaries/0 | OD176.L474-493 | 10 | 54a253f60c28 | 3 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | /evidence_boundaries/1 | OD176.L494-508 | 10 | 8df9cbf6797d | 3 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | /evidence_boundaries/0 | OD177.L841-875 | 11 | 8ca506a36211 | 3 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | /evidence_boundaries/1 | OD177.L876-898 | 11 | 9171b2985fd6 | 3 |
| MyOS2:178:U178-01 | /evidence_boundaries/0 | OD178.L472-506 | 12 | 2bd643613bef | 3 |
| MyOS2:178:U178-02 | /evidence_boundaries/1 | OD178.L507-540 | 12 | 116441e01f78 | 3 |
| MyOS2:178:U178-03 | /evidence_boundaries/2 | OD178.L541-569 | 12 | e72d0750ef4d | 3 |
| MyOS2:178:U178-04 | /evidence_boundaries/3 | OD178.L570-602 | 12 | bfa745a2b46e | 3 |
| MyOS2:179:U179-01 | /current_evidence_boundaries/0 | OD179.L733-773 | 11 | 4a7a30f5305e | 3 |
| MyOS2:179:U179-02 | /current_evidence_boundaries/1 | OD179.L774-814 | 11 | 39b9bd87383a | 3 |
| MyOS2:180:U180-01 | /new_technical_items/0 | OD180.L507-545 | 11 | 995ce3ec923b | 3 |
| MyOS2:180:U180-02 | /new_technical_items/1 | OD180.L546-568 | 11 | e924ed2b54f8 | 3 |
| MyOS2:181:U181-01 | /new_technical_gaps/0 | OD181.L799-853 | 12 | 9c8e65a25001 | 3 |
| MyOS2:181:U181-02 | /new_technical_gaps/1 | OD181.L854-904 | 11 | c7e1dbd6eae1 | 3 |
| MyOS2:182:U182-01 | /new_technical_gaps/0 | OD182.L777-793 | 11 | f9f47b6a7550 | 3 |
| MyOS2:182:U182-02 | /new_technical_gaps/1 | OD182.L794-809 | 11 | 3d3788020dbc | 3 |
| MyOS2:183:U183-01 | /new_technical_gaps/0 | OD183.L736-754 | 11 | 0afb35d5afb4 | 3 |
| MyOS2:183:U183-02 | /new_technical_gaps/1 | OD183.L755-770 | 11 | ca4b72d80ce2 | 3 |
| MyOS2:184:U184-01 | /new_technical_gaps/0 | OD184.L1088-1098 | 11 | 8606b5863a0a | 3 |
| MyOS2:184:U184-02 | /new_technical_gaps/1 | OD184.L1099-1109 | 11 | 722b5a6623c7 | 3 |
| MyOS2:184:U184-03 | /new_technical_gaps/2 | OD184.L1110-1120 | 11 | f149f8e51306 | 3 |
| MyOS2:185:U185-01 | /new_technical_gaps/0 | OD185.L1869-1892 | 11 | bb24931b2e8d | 3 |
| MyOS2:185:U185-02 | /new_technical_gaps/1 | OD185.L1893-1908 | 11 | 1d3bf9bb6518 | 3 |
| MyOS2:186:U186-01 | /new_technical_gaps/0 | OD186.L3733-3748 | 11 | 59eb2c2532dc | 3 |
| MyOS2:186:U186-02 | /new_technical_gaps/1 | OD186.L3749-3764 | 11 | e186bf0abdf6 | 3 |
| MyOS2:186:U186-03 | /new_technical_gaps/2 | OD186.L3765-3781 | 11 | 4616ba43d896 | 3 |
| MyOS2:187:U187-01 | /new_technical_gaps/0 | OD187.L908-923 | 11 | b663144fe8c9 | 3 |
| MyOS2:187:U187-02 | /new_technical_gaps/1 | OD187.L924-939 | 11 | 35096968716b | 3 |
| MyOS2:188:U188-01 | /new_technical_gaps/0 | OD188.L930-940 | 11 | 38f414ec9979 | 3 |
| MyOS2:188:U188-02 | /new_technical_gaps/1 | OD188.L941-951 | 11 | d2ef394cb780 | 3 |
| MyOS2:189:U189-01 | /new_technical_gaps/0 | OD189.L2126-2160 | 11 | 637a16f5c419 | 3 |
| MyOS2:189:U189-02 | /new_technical_gaps/1 | OD189.L2161-2189 | 11 | 5f438cc55ea1 | 3 |
| MyOS2:190:U190-01 | /new_technical_gaps/0 | OD190.L913-928 | 11 | b8d34f9f2787 | 3 |
| MyOS2:190:U190-02 | /new_technical_gaps/1 | OD190.L929-943 | 11 | 140f472a0385 | 3 |
| MyOS2:191:U191-01 | /new_technical_gaps/0 | OD191.L1920-1936 | 11 | bb9c87e3c93e | 3 |
| MyOS2:191:U191-02 | /new_technical_gaps/1 | OD191.L1937-1951 | 11 | 5e438a401f48 | 3 |
| MyOS2:192:U192-01 | /new_technical_gaps/0 | OD192.L3353-3399 | 11 | 27fa5756e9f5 | 3 |
| MyOS2:192:U192-02 | /new_technical_gaps/1 | OD192.L3400-3434 | 11 | a6d53dc8e1b7 | 3 |
| MyOS2:193:U193-01 | /new_technical_gaps/0 | OD193.L266 | 11 | 7706402024c7 | 3 |
| MyOS2:194:U194-01 | /new_technical_gaps/0 | OD194.L315 | 11 | 490b3f3690c5 | 3 |
| MyOS2:195:U195-01 | /new_technical_gaps/0 | OD195.L233 | 11 | a0cc8aa31ed4 | 3 |
| MyOS2:196:U196-01 | /new_technical_gaps/0 | OD196.L175 | 11 | aedf8ebdd52e | 3 |
| MyOS2:197:U197-01 | /new_technical_gaps/0 | OD197.L252 | 12 | e8ee4ff11fdf | 3 |
| MyOS2:198:U198-01 | /new_technical_gaps/0 | OD198.L418 | 14 | 2513944c48ee | 5 |
| MyOS2:199:U199-01 | /new_technical_gaps/0 | OD199.L170 | 13 | 343279a3e580 | 5 |
| MyOS2:200:U200-01 | /new_technical_gaps/0 | OD200.L166 | 9 | 8b256f7bd3bd | 2 |
| MyOS2:201:U201-01 | /new_technical_gaps/0 | OD201.L174 | 10 | 14e2fa89b303 | 1 |
| MyOS2:202:U202-01 | /new_technical_gaps/0 | OD202.L148 | 9 | 29f61b4e34aa | 2 |
| MyOS2:203:U203-01 | /new_technical_gaps/0 | OD203.L152 | 11 | 0bbd90029865 | 3 |
| MyOS2:204:U204-01 | /new_technical_gaps/0 | OD204.L158 | 12 | 1a4c5948d3ad | 4 |
| MyOS2:205:U205-01 | /new_technical_gaps/0 | OD205.L167 | 12 | 61720fa0d28d | 4 |
| MyOS2:206:U206-01 | /new_technical_gaps/0 | OD206.L683 | 12 | c32441ab899a | 3 |
| MyOS2:207:U207-01 | /new_technical_gaps/0 | OD207.L1209-1328 | 10 | 6845e27c2a60 | 3 |
| MyOS2:208:U208-01 | /history_records/129 | OD208.L5841 | 10 | d33f818b71f6 | 3 |
| MyOS2:209:U209-01 | /new_technical_gaps/0 | OD209.L1210 | 9 | f1b39a7eff9f | 2 |
| MyOS2:210:U210-01 | /new_technical_gaps/0 | OD210.L187 | 10 | 004ea9dcd936 | 3 |
| MyOS2:211:U211-01 | /new_technical_gap | OD211.L201 | 10 | 8c43b93fa768 | 2 |
| MyOS2:212:U212-01 | /new_technical_gap | OD212.L505 | 11 | fa51fb59e969 | 3 |
| MyOS2:213:U213-01 | /new_technical_gap | OD213.L1976 | 10 | db310495dc9a | 3 |
| MyOS2:214:U214-01 | /new_technical_gap/gates | OD214.L3200 | 10 | 79308c4196e0 | 3 |
| MyOS2:215:U215-01 | /new_technical_gap/gate | D215.L4917 | 10 | b66822d9a2f5 | 4 |
| MyOS2:216:U216-01 | /new_technical_gap | D216.L3735 | 11 | 7b4d3df48b24 | 4 |
| MyOS2:217:U217-01 | /new_technical_gap | D217.L117 | 14 | 60fb208fa4f6 | 4 |
| MyOS2:218:U218-01 | /new_technical_gap | D218.L461 | 15 | a4b5f1e9db81 | 4 |
| MyOS2:219:U219-01 | /new_technical_gap | D219.L469 | 15 | 867cf2a232e8 | 4 |
| MyOS2:220:U220-01 | /new_technical_gap | D220.L118 | 15 | a315c367aeaf | 4 |
| MyOS2:221:U221-01 | /new_technical_gap | D221.L302 | 20 | 6f925db0a783 | 4 |
| MyOS2:222:U222-01 | /new_technical_gap | D222.L367 | 20 | a6084042f26a | 4 |
| MyOS2:223:U223-01 | /new_technical_gap | D223.L395 | 22 | 05a2b4941f9f | 4 |
| MyOS2:224:U224-01 | /new_technical_gap | D224.L416 | 22 | 73074900d600 | 4 |
| MyOS2:225:U225-01 | /new_technical_gap | D225.L40 | 22 | 1084b4edd2c7 | 4 |
| MyOS2:226:U226-01 | /new_technical_gap | D226.L43 | 22 | 211c5fea6056 | 4 |
| MyOS2:227:U227-01 | /new_technical_gap | D227.L41 | 20 | 9251654122be | 4 |
| MyOS2:228:U228-01 | /new_technical_gap | D228.L43 | 20 | 03c696df0804 | 5 |
| MyOS2:229:U229-01 | /new_technical_gap | D229.L44 | 20 | b09ec91bb14f | 5 |
| MyOS2:230:U230-01 | /new_technical_gap | D230.L43 | 20 | 0055965cf4e1 | 5 |
| MyOS2:231:U231-01 | /new_technical_gap | D231.L44 | 20 | 2e93a17c455e | 5 |
| MyOS2:232:U232-01 | /new_technical_gap | D232.L39 | 20 | b5d39ecf57b4 | 5 |
| MyOS2:233:U233-01 | /new_technical_gap | D233.L460-480 | 20 | 940ec51ef5c9 | 5 |
| MyOS2:234:U234-01 | /new_technical_gap | D234.L455-475 | 20 | ec1c9aa3eefe | 5 |
| MyOS2:235:U235-01 | /new_technical_gap | D235.L465-485 | 20 | 5d4196bf0a55 | 5 |
| MyOS2:236:U236-01 | /new_technical_gap | D236.L441-461 | 20 | 14b06fb8400e | 5 |

U237-01 的唯一未来授权条件取自 C307.L329，实施比较和边界分别在 L331、L333，宽窗 L327–333。本人重开首笔 e4b038cbe22c 的 20 个原字段、末签与实发 D 的同序同型值。首签位于 A/B 之后、D 之前，为 2026-12-26T19:50:16.641381+08:00。新门要另授指定构建、同一桥功能与一次同源观察，取得两低字及适用两高字的偏移、存在性、原字和同一闭区间的直接消费者。当前技术模型可签，真实设备归属待证。

| 最近原门 | 边界比较 |
| --- | --- |
| MyOS2:182:U182-01 | 活动翻译单元、宏、工具链、ABI 与构建产物可证版本归属，覆盖不到同次窗口四寄存器及区间消费。 |
| MyOS2:182:U182-02 | BDF、VH/Hword/S、活动表与类入口用来核真实类分派，即使同次采集也缺窗口低端、对应高段与区间消费。 |
| MyOS2:217:U217-01 | 同一调用、offset/width、返回码和八个基本头字段可定配置身份，原列亦另处理扩展长度，未给带种类归属的四个窗口字及端点消费。 |
| MyOS2:222:U222-01 | b/d/f、选择字、表示和显示前缀定位桥功能及其访问，缺成对低段与适用高段的同次原字、窗口数量及成员结果的消费。 |
| MyOS2:232:U232-01 | 基础/扩展两个根回调槽、实际成员、六实参及返回直接消费描述路由，此处另需同一窗口族的成对字段和下游闭区间消费。 |
| MyOS2:234:U234-01 | PCIe 扩展头的能力起点 C/V/D1/D2、DWORD 角色和下一偏移属于另一组字段，未给桥头窗口低段与适用高段。 |
| MyOS2:235:U235-01 | 同端口的链路能力、协商状态与支持速度向量消费，未取得同桥窗口的基址、限址和双端点消费。 |
| MyOS2:236:U236-01 | 同一 PCI 功能及同次头型、原字存在性和直接消费者的归属标准可沿用。旧门的 BAR 槽/高搭档和 ROM 建单个基值或 ROM 位，不含窗口两低段、两条件高段或闭区间跨度/成员的消费者。桥头 0x20 与普通头 BAR4 相同只涉及位置。 |

| 批 | 作者冻结 | 原审后 | 原签词全集 | 原末签 · 含尾 SHA |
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

| 既有已闭项 | 原签位置 · 含尾 SHA | 当时签者 | 当时末签 |
| --- | --- | --- | --- |
| R231-01 | I232.L704 · 94142d7d1a45 | MYOS2-LEAD-002-CODEX-REVIEW-232 | I232.L958 |
| R232-01 | I233.L836 · 5904b76843b0 | MYOS2-LEAD-002-CODEX-REVIEW-233 | I233.L896 |
| R232-02 | I233.L837 · 92cbb0d084b1 | MYOS2-LEAD-002-CODEX-REVIEW-233 | I233.L896 |
| D00-232 | I233.L417 · 23aaf9e06abf | MYOS2-LEAD-002-CODEX-REVIEW-233 | I233.L896 |
| R233-01 | I234.L727 · 20c699abe749 | MYOS2-LEAD-002-CODEX-REVIEW-234 | I234.L787 |
| D00-233 | I234.L156 · f6ee390539a9 | MYOS2-LEAD-002-CODEX-REVIEW-234 | I234.L787 |
| R234-01 | I235.L101 · 031bdddba121 | MYOS2-LEAD-002-CODEX-REVIEW-235 | I235.L751 |
| D00-234 | I235.L103 · 4b4d3ac7cf97 | MYOS2-LEAD-002-CODEX-REVIEW-235 | I235.L751 |
| D00-235 | I235.L683 · df384fd19860 | MYOS2-LEAD-002-CODEX-REVIEW-235 | I235.L751 |

历史 R232-01 四组原属性重开 27、27、16、30 个。R233-01 的 1518 处引用重新追至原物，1484 处旧登记与 34 处补登分计，后者来自 28 个不同原窗。R234-01 的五行旧错位和校正行逐行复开。217 的首次 G00 保留原时序（AD217.L189）；218 的先实读再 G00 见 AD218.L214。

| 历史组 | 图 A 原窗 · SHA | 图 B 原窗 · SHA | 各图全量 | 各图三案 |
| --- | --- | --- | --- | --- |
| original_223 | A223.L48-126 · d86f97f6a5ad | B223.L57-145 · c9ff5a3e23fa | 72/32/40/32 | 27/12/15/12 |
| original_224 | A224.L50-128 · 56d37c177e4b | B224.L58-146 · 1e1c6911f992 | 72/36/36/36 | 27/13/14/13 |
| correction_224_of_223 | A224.L132-154 · fd360627b49d | B224.L154-172 · cbf73d19b242 | 16/12/4/12 | 6/5/1/5 |
| original_225 | A225.L45-123 · 54d0b343006f | B225.L44-132 · 829ada72ed37 | 72/30/42/30 | 27/11/16/11 |
| original_226 | A226.L55-152 · 68fc91667d4b | B226.L52-160 · fe2145bdf024 | 90/54/36/54 | 30/19/11/19 |
| original_227 | A227.L61-187 · 062c80164c8b | B227.L52-186 · 1f4970f19188 | 120/54/66/81 | 45/25/20/44 |
| original_228 | A228.L66-152 · f4ddb727ed82 | B228.L52-141 · e6571adaf476 | 80/61/19/61 | 30/23/7/23 |
| original_229 | A229.L71-199 · 32b41c81618f | B229.L65-207 · 4511a9d1409b | 120/95/25/125 | 36/29/7/39 |
| original_230 | A230.L55-233 · 6cbc25edd492 | B230.L39-220 · 5797ef285347 | 168/74/94/81 | 42/19/23/22 |
| original_231 | A231.L58-186 · 89f72fdff0e0 | B231.L59-190 · d75858b36b36 | 120/75/45/75 | 36/23/13/23 |
| original_232 | A232.L53-211 · 2d9617a111a0 | B232.L38-202 · 1ec613787eeb | 150/60/90/60 | 45/20/25/20 |
| original_233 | A233.L61-200 · 44b35ce14027 | B233.L48-190 · d682e59eb4c8 | 130/59/71/59 | 39/21/18/21 |
| original_234 | A234.L53-201 · 9c2eeefbe462 | B234.L37-190 · 1c7ce2951aae | 140/66/74/66 | 42/28/14/28 |
| original_235 | A235.L36-192 · a0cea498f4fd | B235.L37-180 · 096eaae466ee | 132/87/45/95 | 36/28/8/34 |
| original_236 | A236.L38-248 · 684905a21e5e | B236.L40-235 · 6a2e40bed320 | 182/99/83/99 | 42/20/22/20 |

223–235 的 14 组含 224 修正 223 的独立组，两图共 2964 原格。236 另 364 格。合计 3328 格，图 A、B 分别 1664；1020 个选案格回查原行。224 修正重叠后的 223 视图单独验证。236 两图 V03/V05/V09 的 420 个首笔、D、T、E、M 消费位置全部重取，已与 I236 逐格原签对照。

## 本席逐限定 ID 签词

每行给出唯一限定 ID、本席签词、上次具名原签类别、原始签行及同轮外层、D237 实物行与原证摘要。已闭、开放文档、技术待证分别单计。

| 限定 ID | 本次签词 | 此前类别 | 原签或首笔 | 冻结取数位置 | 原证 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | I236.L499 / AD236.L582 | D237.L41 | I236 六列原签 6d2363fc240a |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | I236.L500 / AD236.L583 | D237.L42 | I236 六列原签 59eb4a6b86e3 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | I236.L501 / AD236.L584 | D237.L43 | I236 六列原签 1ba941473363 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | I236.L502 / AD236.L585 | D237.L44 | I236 六列原签 e66027ed3719 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | I236.L503 / AD236.L586 | D237.L45 | I236 六列原签 c547ad693490 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | I236.L504 / AD236.L587 | D237.L46 | I236 六列原签 2c432030a5c6 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | I236.L505 / AD236.L588 | D237.L47 | I236 六列原签 6e1984827896 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | I236.L506 / AD236.L589 | D237.L48 | I236 六列原签 09fcdd47d5d2 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | I236.L507 / AD236.L590 | D237.L49 | I236 六列原签 b72c11930689 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | I236.L508 / AD236.L591 | D237.L50 | I236 六列原签 ec32702f9e29 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | I236.L509 / AD236.L592 | D237.L51 | I236 六列原签 ac64a60464c7 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | I236.L510 / AD236.L593 | D237.L52 | I236 六列原签 579ebe74ccb3 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | I236.L511 / AD236.L594 | D237.L53 | I236 六列原签 949f44d0c9ba |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | I236.L512 / AD236.L595 | D237.L54 | I236 六列原签 2dc681c5802b |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | I236.L513 / AD236.L596 | D237.L55 | I236 六列原签 dc4f5e43a205 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | I236.L514 / AD236.L597 | D237.L56 | I236 六列原签 005abc8ce78e |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | I236.L515 / AD236.L598 | D237.L57 | I236 六列原签 ae84405e212a |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | I236.L516 / AD236.L599 | D237.L58 | I236 六列原签 4d28a3cbed1c |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | I236.L517 / AD236.L600 | D237.L59 | I236 六列原签 2ca2544eba5b |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | I236.L518 / AD236.L601 | D237.L60 | I236 六列原签 ae11bbf806c3 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | I236.L519 / AD236.L602 | D237.L61 | I236 六列原签 48797e6574c3 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | I236.L520 / AD236.L603 | D237.L62 | I236 六列原签 46ad55dfb54f |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | I236.L521 / AD236.L604 | D237.L63 | I236 六列原签 44f409d3dab7 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | I236.L522 / AD236.L605 | D237.L64 | I236 六列原签 70547f2dd102 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | I236.L523 / AD236.L606 | D237.L65 | I236 六列原签 694474995433 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | I236.L524 / AD236.L607 | D237.L66 | I236 六列原签 5cbc9fac10ef |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | I236.L525 / AD236.L608 | D237.L67 | I236 六列原签 ca18efb0d541 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | I236.L526 / AD236.L609 | D237.L68 | I236 六列原签 dc04ffca07bd |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | I236.L527 / AD236.L610 | D237.L69 | I236 六列原签 28ce2f42e9d3 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | I236.L528 / AD236.L611 | D237.L70 | I236 六列原签 9a1335906fe9 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | I236.L529 / AD236.L612 | D237.L71 | I236 六列原签 ba96dd0075d2 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | I236.L530 / AD236.L613 | D237.L72 | I236 六列原签 cec9d9422216 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | I236.L531 / AD236.L614 | D237.L73 | I236 六列原签 6d4ef5ec8426 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | I236.L532 / AD236.L615 | D237.L74 | I236 六列原签 5b246d914404 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | I236.L533 / AD236.L616 | D237.L75 | I236 六列原签 3d5116fafddb |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | I236.L534 / AD236.L617 | D237.L76 | I236 六列原签 0d3378c52ffb |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | I236.L535 / AD236.L618 | D237.L77 | I236 六列原签 dbe1ba0316a0 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | I236.L536 / AD236.L619 | D237.L78 | I236 六列原签 d55209034519 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | I236.L537 / AD236.L620 | D237.L79 | I236 六列原签 20512ce8f943 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | I236.L538 / AD236.L621 | D237.L80 | I236 六列原签 33d148f8c4dd |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | I236.L539 / AD236.L622 | D237.L81 | I236 六列原签 52eb8881365c |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | I236.L540 / AD236.L623 | D237.L82 | I236 六列原签 8be0257f13c3 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | I236.L541 / AD236.L624 | D237.L83 | I236 六列原签 f6dfb4b8fb1b |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | I236.L542 / AD236.L625 | D237.L84 | I236 六列原签 8271212c39a3 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | I236.L543 / AD236.L626 | D237.L85 | I236 六列原签 2777c3c0c399 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | I236.L544 / AD236.L627 | D237.L86 | I236 六列原签 188780d75284 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | I236.L545 / AD236.L628 | D237.L87 | I236 六列原签 d835d925e93a |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | I236.L546 / AD236.L629 | D237.L88 | I236 六列原签 a351b40d0458 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | I236.L547 / AD236.L630 | D237.L89 | I236 六列原签 80ffba3bed58 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | I236.L548 / AD236.L631 | D237.L90 | I236 六列原签 704c9fcea24f |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | I236.L549 / AD236.L632 | D237.L91 | I236 六列原签 6f23d9215a30 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | I236.L550 / AD236.L633 | D237.L92 | I236 六列原签 77f03b9252ce |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | I236.L551 / AD236.L634 | D237.L93 | I236 六列原签 c1f19fc7832b |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | I236.L552 / AD236.L635 | D237.L94 | I236 六列原签 96c0bec74858 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | I236.L553 / AD236.L636 | D237.L95 | I236 六列原签 39533516ec58 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | I236.L554 / AD236.L637 | D237.L96 | I236 六列原签 da0a3e6ac8a3 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | I236.L555 / AD236.L638 | D237.L97 | I236 六列原签 b8896abeed9f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | I236.L556 / AD236.L639 | D237.L98 | I236 六列原签 57394ce980aa |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | I236.L557 / AD236.L640 | D237.L99 | I236 六列原签 9a9bc4c401a2 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | I236.L558 / AD236.L641 | D237.L100 | I236 六列原签 8b56139759ce |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | I236.L559 / AD236.L642 | D237.L101 | I236 六列原签 30b82576cd4d |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | I236.L560 / AD236.L643 | D237.L102 | I236 六列原签 8edbde28d256 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | I236.L561 / AD236.L644 | D237.L103 | I236 六列原签 36fd155464b8 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | I236.L562 / AD236.L645 | D237.L104 | I236 六列原签 27ef2e6fbe5d |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | I236.L563 / AD236.L646 | D237.L105 | I236 六列原签 40dbf0488c47 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | I236.L564 / AD236.L647 | D237.L106 | I236 六列原签 19e38ff38f04 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | I236.L565 / AD236.L648 | D237.L107 | I236 六列原签 00f8fa2b0e9f |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | I236.L566 / AD236.L649 | D237.L108 | I236 六列原签 ddcd865eaac5 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | I236.L567 / AD236.L650 | D237.L109 | I236 六列原签 2ccef83d7fba |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | I236.L568 / AD236.L651 | D237.L110 | I236 六列原签 0c84ec9d400c |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | I236.L569 / AD236.L652 | D237.L111 | I236 六列原签 6977c8eb2a0d |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | I236.L570 / AD236.L653 | D237.L112 | I236 六列原签 8cc192cf44cb |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | I236.L571 / AD236.L654 | D237.L113 | I236 六列原签 6c03064cd2af |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | I236.L572 / AD236.L655 | D237.L114 | I236 六列原签 0bd2b70baaa5 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | I236.L573 / AD236.L656 | D237.L115 | I236 六列原签 e4221d1af4a8 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | I236.L574 / AD236.L657 | D237.L116 | I236 六列原签 440b2ad85fc3 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | I236.L575 / AD236.L658 | D237.L117 | I236 六列原签 ac995ff50d30 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | I236.L576 / AD236.L659 | D237.L118 | I236 六列原签 723863eca5e6 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | I236.L577 / AD236.L660 | D237.L119 | I236 六列原签 7e795b6fd82a |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | I236.L578 / AD236.L661 | D237.L120 | I236 六列原签 032a175e8097 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | I236.L579 / AD236.L662 | D237.L121 | I236 六列原签 1e252b2899c0 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | I236.L580 / AD236.L663 | D237.L122 | I236 六列原签 5e081ef7f0af |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | I236.L581 / AD236.L664 | D237.L123 | I236 六列原签 0343351f2029 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | I236.L582 / AD236.L665 | D237.L124 | I236 六列原签 9328ba75caa9 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | I236.L583 / AD236.L666 | D237.L125 | I236 六列原签 a7468e95763e |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | I236.L584 / AD236.L667 | D237.L126 | I236 六列原签 8f0bf8ff016f |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | I236.L585 / AD236.L668 | D237.L127 | I236 六列原签 ddb47ab55f8c |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | I236.L586 / AD236.L669 | D237.L128 | I236 六列原签 67b7b4e148ec |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | I236.L587 / AD236.L670 | D237.L129 | I236 六列原签 57d59bf592b6 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | I236.L588 / AD236.L671 | D237.L130 | I236 六列原签 ed4c13b7c176 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | I236.L589 / AD236.L672 | D237.L131 | I236 六列原签 37e426204121 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | I236.L590 / AD236.L673 | D237.L132 | I236 六列原签 e8810808fb0d |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | I236.L591 / AD236.L674 | D237.L133 | I236 六列原签 ed1ddb0872e5 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | I236.L592 / AD236.L675 | D237.L134 | I236 六列原签 390599e3ddae |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | I236.L593 / AD236.L676 | D237.L135 | I236 六列原签 01c65013fdcf |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | I236.L594 / AD236.L677 | D237.L136 | I236 六列原签 d91736fa9d08 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | I236.L595 / AD236.L678 | D237.L137 | I236 六列原签 eea8475464a2 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | I236.L596 / AD236.L679 | D237.L138 | I236 六列原签 160052e39798 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | I236.L597 / AD236.L680 | D237.L139 | I236 六列原签 1c8b967f825f |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | I236.L598 / AD236.L681 | D237.L140 | I236 六列原签 a78ac52ce887 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | I236.L599 / AD236.L682 | D237.L141 | I236 六列原签 c2d6460b109b |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | I236.L600 / AD236.L683 | D237.L142 | I236 六列原签 e00c4eb78754 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | I236.L601 / AD236.L684 | D237.L143 | I236 六列原签 646a61818a65 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | I236.L602 / AD236.L685 | D237.L144 | I236 六列原签 f81243426737 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | I236.L603 / AD236.L686 | D237.L145 | I236 六列原签 63267a83056f |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | I236.L604 / AD236.L687 | D237.L146 | I236 六列原签 6f1f3cb87b47 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | I236.L605 / AD236.L688 | D237.L147 | I236 六列原签 df5b1af62a5e |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | I236.L606 / AD236.L689 | D237.L148 | I236 六列原签 caa1a726afcf |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | I236.L607 / AD236.L690 | D237.L149 | I236 六列原签 96745f9dc6ab |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | I236.L608 / AD236.L691 | D237.L150 | I236 六列原签 03b056b2c149 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | I236.L609 / AD236.L692 | D237.L151 | I236 六列原签 dbc268f5d037 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | I236.L610 / AD236.L693 | D237.L152 | I236 六列原签 27ba51ab5ca8 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | I236.L611 / AD236.L694 | D237.L153 | I236 六列原签 1052a3189e28 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | I236.L612 / AD236.L695 | D237.L154 | I236 六列原签 b39a585d2444 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | I236.L613 / AD236.L696 | D237.L155 | I236 六列原签 580aebdd142d |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | I236.L614 / AD236.L697 | D237.L156 | I236 六列原签 40c7bf73426d |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | I236.L615 / AD236.L698 | D237.L157 | I236 六列原签 a574071d5c1b |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | I236.L616 / AD236.L699 | D237.L158 | I236 六列原签 42d64e5ca0b8 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | I236.L617 / AD236.L700 | D237.L159 | I236 六列原签 969804dbcb3d |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | I236.L618 / AD236.L701 | D237.L160 | I236 六列原签 9ac128f6d711 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | I236.L619 / AD236.L702 | D237.L161 | I236 六列原签 36d743cb42f6 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | I236.L620 / AD236.L703 | D237.L162 | I236 六列原签 85a8a0412145 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | I236.L621 / AD236.L704 | D237.L163 | I236 六列原签 3dee8ccf2ffc |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | I236.L622 / AD236.L705 | D237.L164 | I236 六列原签 0d12a604edf0 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | I236.L623 / AD236.L706 | D237.L165 | I236 六列原签 7e653d446cb1 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | I236.L624 / AD236.L707 | D237.L166 | I236 六列原签 e92f840bfaf9 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | I236.L625 / AD236.L708 | D237.L167 | I236 六列原签 bd78bfd3cda6 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | I236.L626 / AD236.L709 | D237.L168 | I236 六列原签 74b5e3a0bc0c |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | I236.L627 / AD236.L710 | D237.L169 | I236 六列原签 57d627ab27d9 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | I236.L628 / AD236.L711 | D237.L170 | I236 六列原签 dd8cbb6c99cc |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | I236.L629 / AD236.L712 | D237.L171 | I236 六列原签 125bdc1e36b4 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | I236.L630 / AD236.L713 | D237.L172 | I236 六列原签 2e3cd52637b7 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | I236.L631 / AD236.L714 | D237.L173 | I236 六列原签 a1833a83a3ee |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | I236.L632 / AD236.L715 | D237.L174 | I236 六列原签 fb76dc4841ee |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | I236.L633 / AD236.L716 | D237.L175 | I236 六列原签 1aaf189324a6 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | I236.L634 / AD236.L717 | D237.L176 | I236 六列原签 bcec00a068b5 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | I236.L635 / AD236.L718 | D237.L177 | I236 六列原签 2b362bd423f3 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | I236.L636 / AD236.L719 | D237.L178 | I236 六列原签 69c0aeba6dcf |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | I236.L637 / AD236.L720 | D237.L179 | I236 六列原签 5c12e75a605a |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | I236.L638 / AD236.L721 | D237.L180 | I236 六列原签 e1803dada908 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | I236.L639 / AD236.L722 | D237.L181 | I236 六列原签 790b95a67f4b |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | I236.L640 / AD236.L723 | D237.L182 | I236 六列原签 62f6eccbe445 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | I236.L641 / AD236.L724 | D237.L183 | I236 六列原签 04668cfd7c47 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | I236.L642 / AD236.L725 | D237.L184 | I236 六列原签 1c3ef42ca856 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | I236.L643 / AD236.L726 | D237.L185 | I236 六列原签 b80a1e25cd7b |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | I236.L644 / AD236.L727 | D237.L186 | I236 六列原签 487943144244 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | I236.L645 / AD236.L728 | D237.L187 | I236 六列原签 74217bbfad70 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | I236.L646 / AD236.L729 | D237.L188 | I236 六列原签 c4d6a445e73f |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | I236.L647 / AD236.L730 | D237.L189 | I236 六列原签 772107036153 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | I236.L648 / AD236.L731 | D237.L190 | I236 六列原签 ffee1db3e711 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | I236.L649 / AD236.L732 | D237.L191 | I236 六列原签 5594fde4be46 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | I236.L650 / AD236.L733 | D237.L192 | I236 六列原签 d0f418547148 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | I236.L651 / AD236.L734 | D237.L193 | I236 六列原签 2687d78ffcae |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | I236.L652 / AD236.L735 | D237.L194 | I236 六列原签 f5462644e422 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | I236.L653 / AD236.L736 | D237.L195 | I236 六列原签 06c5348268c2 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | I236.L654 / AD236.L737 | D237.L196 | I236 六列原签 0106b03a8c83 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | I236.L655 / AD236.L738 | D237.L197 | I236 六列原签 e36094c9171e |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | I236.L656 / AD236.L739 | D237.L198 | I236 六列原签 0703fe526723 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | I236.L657 / AD236.L740 | D237.L199 | I236 六列原签 ec9c2a76ddc5 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | I236.L658 / AD236.L741 | D237.L200 | I236 六列原签 4aa634c0fb1f |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | I236.L659 / AD236.L742 | D237.L201 | I236 六列原签 c82b7f8f44d7 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | I236.L660 / AD236.L743 | D237.L202 | I236 六列原签 454515a31e07 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | I236.L661 / AD236.L744 | D237.L203 | I236 六列原签 7f7f2947e38b |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | I236.L662 / AD236.L745 | D237.L204 | I236 六列原签 3be6e5d2c20f |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | I236.L663 / AD236.L746 | D237.L205 | I236 六列原签 97c41490d442 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | I236.L664 / AD236.L747 | D237.L206 | I236 六列原签 75cc99411462 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | I236.L665 / AD236.L748 | D237.L207 | I236 六列原签 fc686d61295e |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | I236.L666 / AD236.L749 | D237.L208 | I236 六列原签 fe7db98f20db |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | I236.L667 / AD236.L750 | D237.L209 | I236 六列原签 58022bd04b4d |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | I236.L668 / AD236.L751 | D237.L210 | I236 六列原签 f031f06c7e3f |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | I236.L669 / AD236.L752 | D237.L211 | I236 六列原签 eb9127a89750 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | I236.L670 / AD236.L753 | D237.L212 | I236 六列原签 deb2b77f9689 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | I236.L671 / AD236.L754 | D237.L213 | I236 六列原签 2808b03e0f53 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | I236.L672 / AD236.L755 | D237.L214 | I236 六列原签 5818f17132ad |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | I236.L673 / AD236.L756 | D237.L215 | I236 六列原签 6369e93a5ca3 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | I236.L674 / AD236.L757 | D237.L216 | I236 六列原签 de7cacfaaef0 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | I236.L675 / AD236.L758 | D237.L217 | I236 六列原签 aa04f90b0cd0 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | I236.L676 / AD236.L759 | D237.L218 | I236 六列原签 db551fd93405 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | I236.L677 / AD236.L760 | D237.L219 | I236 六列原签 e88accda9aef |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | I236.L678 / AD236.L761 | D237.L220 | I236 六列原签 abc918724997 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | I236.L679 / AD236.L762 | D237.L221 | I236 六列原签 6cf0b176c5b3 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | I236.L680 / AD236.L763 | D237.L222 | I236 六列原签 09e10a5b9c10 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | I236.L681 / AD236.L764 | D237.L223 | I236 六列原签 51a9cfaa7bc0 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | I236.L682 / AD236.L765 | D237.L224 | I236 六列原签 bfd5c28afe79 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | I236.L683 / AD236.L766 | D237.L225 | I236 六列原签 fd8490e50193 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | I236.L684 / AD236.L767 | D237.L226 | I236 六列原签 772c3e0dad06 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | I236.L685 / AD236.L768 | D237.L227 | I236 六列原签 82712c2d8a37 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | I236.L686 / AD236.L769 | D237.L228 | I236 六列原签 c9c7cf010889 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | I236.L687 / AD236.L770 | D237.L229 | I236 六列原签 00e320c4dda5 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | I236.L688 / AD236.L771 | D237.L230 | I236 六列原签 9448483f2b7f |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | I236.L689 / AD236.L772 | D237.L231 | I236 六列原签 b6f1bbcc3947 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | I236.L690 / AD236.L773 | D237.L232 | I236 六列原签 b0cfb44b905f |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | I236.L691 / AD236.L774 | D237.L233 | I236 六列原签 2efca9e141d3 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | I236.L692 / AD236.L775 | D237.L234 | I236 六列原签 6fccae9b53d3 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | I236.L693 / AD236.L776 | D237.L235 | I236 六列原签 4e1e82737904 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | I236.L694 / AD236.L777 | D237.L236 | I236 六列原签 3c7243b89374 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | I236.L695 / AD236.L778 | D237.L237 | I236 六列原签 f14bd3cd56e6 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | I236.L696 / AD236.L779 | D237.L238 | I236 六列原签 0b841481ae73 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | I236.L697 / AD236.L780 | D237.L239 | I236 六列原签 0258c2437266 |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | I236.L698 / AD236.L781 | D237.L240 | I236 六列原签 c7c483d48d27 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | I236.L699 / AD236.L782 | D237.L241 | I236 六列原签 2ae367eefea7 |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | I236.L700 / AD236.L783 | D237.L242 | I236 六列原签 bb994a04be8f |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | I236.L701 / AD236.L784 | D237.L243 | I236 六列原签 37c4105003ce |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | I236.L702 / AD236.L785 | D237.L244 | I236 六列原签 1168232356f0 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭 | I236.L703 / AD236.L786 | D237.L245 | I236 六列原签 7e8e7acddcac |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证 | I236.L704 / AD236.L787 | D237.L246 | I236 六列原签 816fbaf3fc39 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 维持已闭 | I236.L705 / AD236.L788 | D237.L247 | I236 六列原签 ca6e7874f11b |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 维持已闭 | I236.L706 / AD236.L789 | D237.L248 | I236 六列原签 c9bb3815c08b |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证 | I236.L707 / AD236.L790 | D237.L249 | I236 六列原签 eec2f7a50833 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭 | 维持已闭 | I236.L708 / AD236.L791 | D237.L250 | I236 六列原签 4cdb3625f9b6 |
| MyOS2:234:U234-01 | 维持技术待证 | 维持技术待证 | I236.L709 / AD236.L792 | D237.L251 | I236 六列原签 c9afefa8f1b3 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持已闭 | 维持已闭 | I236.L710 / AD236.L793 | D237.L252 | I236 六列原签 8a8e17d05ad0 |
| MyOS2:235:U235-01 | 维持技术待证 | 维持技术待证 | I236.L711 / AD236.L794 | D237.L253 | I236 六列原签 b8d688dfcdeb |
| MyOS2:236:U236-01 | 维持技术待证 | 本批新增技术待证 | I236.L712 / AD236.L795 | D237.L254 | I236 六列原签 37e8b7f2e49c |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 本次签闭 | 本批新增开放文档 | I236.L713 / AD236.L796 | D237.L255 | I236 六列原签 1a0c03bd105a |
| MyOS2:237:U237-01 | 本批新增技术待证 | 作者具名首登 | FIRST237.L10 | D237.L465-485 | C307.L329、86 门 289 判据与两图三案 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 本批新增开放文档 | 本席具名首退 | R237-01-first-review.json · 12b1d6bc11d9 | E237.L26–28 | 三版命中单行及来源 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 本批新增开放文档 | 本席具名首退 | R237-02-first-review.json · cc74f873e796 | FIRST237.L5264 / D237.L342 | 空行判据索引、旧 85 门范围 |

D00-237 单独签 OPEN。开放清单为 R237-01、R237-02。作者冻结 128/1/87/216，R236-01 签闭后已闭文档 129，再计两项新开放文档，独审后 129/2/87/218。

## 本席实读与签署

本轮 Owner 原生序号 4706，原轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b。本席在已绑定的独审位置完成 28 项 13 段，末段实际返回 94，另次确认 99，本人读账短12 2bcc195d130f。作者本人也有逐段独立原笔，末段和确认分别为 100 和 105。

| 本席实读 | 规范逻辑文件 | 固定版本 | 实际行窗 | 整件 / 行窗短12 | 本席原生返回 |
| --- | --- | --- | --- | --- | --- |
| GUIDE01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 1746af8b7482 | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 34/39/44 |
| GUIDE02 | agent-workspace/README.md | 1746af8b7482 | L1–52 | 3eacc59b473a / 3eacc59b473a | 44/49 |
| GUIDE03 | agent-workspace/conventions.md | 1746af8b7482 | L1–63 | 78cf52c177ed / 78cf52c177ed | 49 |
| GUIDE04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 1746af8b7482 | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 49 |
| GUIDE05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 1746af8b7482 | L1–108 | 87611ad53e68 / 87611ad53e68 | 49 |
| GUIDE06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 1746af8b7482 | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 49/54 |
| GUIDE07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 1746af8b7482 | L1–45 | 3c4665950f27 / 3c4665950f27 | 54 |
| GUIDE08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 1746af8b7482 | L1–79 | a60f26834a71 / a60f26834a71 | 54 |
| GUIDE09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 1746af8b7482 | L1–68 | 4170527390d2 / 4170527390d2 | 54 |
| GUIDE10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 1746af8b7482 | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 54 |
| GUIDE11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 1746af8b7482 | L1–65 | 256e51a561a5 / 256e51a561a5 | 54 |
| GUIDE12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 1746af8b7482 | L1–68 | 94610f2cbccc / 94610f2cbccc | 54/59 |
| GUIDE13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 1746af8b7482 | L1–140 | b48ecd092860 / b48ecd092860 | 59 |
| GUIDE14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 1746af8b7482 | L1–59 | 078c013e797e / 078c013e797e | 59 |
| GUIDE15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 1746af8b7482 | L1–67 | 15df133f06ce / 15df133f06ce | 59/64 |
| GUIDE16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 1746af8b7482 | L1–122 | 5663f6a293fe / 5663f6a293fe | 64 |
| GUIDE17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | L1–17 | 747381e11a89 / 747381e11a89 | 64 |
| GUIDE18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | L1–35 | d93ef66c34dc / d93ef66c34dc | 64/69 |
| GUIDE19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | L1–33 | 2895ff5b585b / 2895ff5b585b | 69 |
| GUIDE20 | current/behavior-guidance-entry.md | b234c6c91a2e | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 69 |
| GUIDE21 | agent-guidance/model-registry.md | b234c6c91a2e | L1–94 | d028276fd654 / d028276fd654 | 69/74 |
| GUIDE22 | README.md | 273f02080353 | L1–44 | 6470d9888f7e / 6470d9888f7e | 74 |
| GUIDE23 | commands/receive-mnemosyne-handoff.md | 273f02080353 | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 74 |
| GUIDE24 | current/human-approved-spec.md | 273f02080353 | L186–205 | 6565dda20b88 / 2bdde7d5727a | 74 |
| GUIDE25 | notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | L445–595 | 44623fc0b5cd / cac638b16b60 | 74/79 |
| GUIDE26 | 07-review-kit.tar.gz!README.md | 590e4eb16508 | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 79 |
| GUIDE27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 79 |
| GUIDE28 | 07-review-kit.tar.gz!FULL-RULES.md | 590e4eb16508 | L1–572 | c875594cc212 / c875594cc212 | 79/84/89/94 |

| 实发原件 | 实际原窗 | 本席原生返回〔UTC〕 | 含尾短12 |
| --- | --- | --- | --- |
| C307 | L1–220 | 113 · 2026-12-26T12:06:42.506Z | 2dadbf451fed |
| C307 | L221–428 | 118 · 2026-12-26T12:06:46.393Z | 83e37b583d1f |
| AD236 | L1–354 | 123 · 2026-12-26T12:06:50.565Z | 7bf8d5220682 |
| AD236 | L355–616 | 128 · 2026-12-26T12:06:54.759Z | 65416f39e3ab |
| AD236 | L617–847 | 133 · 2026-12-26T12:07:00.847Z | 56ebf158241e |
| K236 | L1–182 | 133 · 2026-12-26T12:07:00.847Z | 9b9bf4be4fc1 |

P13 本席签前原生 token_count 序号 539，UTC 2026-12-26T12:20:38.860Z，事件短12 52f29714305c。输入、其中缓存、输出、其中推理、合计依次为累计 8810155/8415563/31431/4340/8841586，最近一笔 160729/159343/42/0/160771；截至该事件单次最高输入 240220，事件报告窗口 258400。作者 M237 的原生序号 497、签前用量及事件 069b957b246c 亦已核回。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-237　01a2b23d-9e86-71f3-b040-87aeb5fbc3d0　gpt-6.2-astra / max　UNATTESTED　2026-12-26T20:23:10.660+08:00（上海）。
