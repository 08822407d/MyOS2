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
- agent-workspace/lead/MYOS2-LEAD-002/306-kernel-pci-bar-slot-layout-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/evidence.md
open_questions:
- R236-01 待补 D236.L459 所用 C306.L450 的单行出典，再由后继独审分别签 R236-01 和 D00-236。
- U236-01 待 Owner 另授同一指定构建、PCI 功能及同次观察范围，并取得各原字的角色、搭档或 ROM 与直接消费原证。其余 85 项继承技术门按初发条件待证。
followup_id: CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00
    canonical: MYOS2-LEAD-002-CODEX-EXEC-96
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b203-d90b-73c1-b5e8-184a87518297
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-236
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b215-0a61-7da3-a7ee-b0b2eecc8ce7
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-237
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-96
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-236
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-237
published_by: MYOS2-A-X17
reviewed_exec_short12: 360b02f915bb
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 15/15/0
independent_recheck_P6: 15/15/0
independent_report_sha256_short12: a0c478fcb06e
designed_contract_sha256_short12: d11fd6d2f757
D00:
- R236-01
closed_items: []
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第236批独立技术裁定与主线采纳

第 236 批十三案的 PCI BAR 与扩展 ROM 有界数值模型通过，两图各 182/99/83/99，P6 为 15/15/0。D236.L459 使用 C306.L450，本件 L27 缺该单行出典。R236-01 文档退回，D00-236 开放一项，审后 128/1/86/215。

本席具名独审原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-96 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8091319453)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-236 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-237 提交[后继合同](../307-kernel-pci-bridge-address-windows-contract.md)。

以下为独审原件，SHA-256 短12 为 `a0c478fcb06e`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236
batch: 236
record_type: independent_review_original
evidence_class: 合同、固定源码、实发六件与同轮前审原件的独立复算
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-236
reviewer_task_id: 01a2b203-d90b-73c1-b5e8-184a87518297
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T19:19:16.089+08:00'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec: 360b02f915bb
exec_parent: 86f1323a969d
released_lead: 1f153e2b6b2f
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
closed_items: []
D00:
- R236-01
D00_234: CLOSED_BY_REVIEW_235
D00_235: EMPTY
D00_236: OPEN
author_P6: 15/15/0
recheck_P6: 15/15/0
P1: PASS
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- R236-01 待补 D236.L459 所用 C306.L450 的单行出典，再由后继独审分别签 R236-01 和 D00-236。
- U236-01 待 Owner 另授同一指定构建、PCI 功能及同次观察范围，并取得各原字的角色、搭档或 ROM 与直接消费原证。其余 85 项继承技术门按初发条件待证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/306-kernel-pci-bar-slot-layout-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-link-speed-width235-reviewed-pci-bar-slot-layout236.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/evidence.md
source_versions: 固定提交、物理文件、具名原件及 SHA-256 短12 见各表。
source_ranges: 物理行从一开始，区间包含两端及原行尾。类型值摘要取保序紧凑 UTF-8 JSON。
author_frozen:
- 128
- 0
- 86
- 214
after_review:
- 128
- 1
- 86
- 215
first_return:
- CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01
---

# 第 236 批 PCI 地址槽位与扩展 ROM 独立裁定

第 236 批十三案的 PCI BAR 与扩展 ROM 有界数值模型通过，两图各 182/99/83/99，P6 为 15/15/0。D236.L459 使用 C306.L450，本件 L27 缺该单行出典。R236-01 文档退回，D00-236 开放一项，审后 128/1/86/215。

## R236-01　D 的第 450 行出典缺项

D 的新技术门使用四个不同位置。D236.L459 的 /new_technical_gap/related_prior_scope/implementation_rule 是字符串 C306.L450，D236.L27 的 /source_ranges 有 6416 个键。逐键取值时 /source_ranges/C306.L450 缺席。D236.L26 已登记合同固定版 1f153e2b6b2f、Blob 6e4015e08eef、整件短12 58e0008adf07。实发 D 的版本为 360b02f915bb，Blob 4ec1186c6baf，整件短12 639257b28dd8。

| 原用处 | 角色 | B/LF/CR/TAB · 原行 SHA | D236.L27 | 作者首笔的范围登记 |
| --- | --- | --- | --- | --- |
| C306.L448 | 唯一精确授权句 | 364/1/0/0 · 904f9052db32 | 存在 | FIRST236.L6399–6413 |
| C306.L448-452 | 授权、判定与实施宽窗 | 1404/5/0/0 · e0179d824865 | 存在 | FIRST236.L6414–6428 |
| C306.L450 | 比较旧门、签署和冻结条件 | 783/1/0/0 · 5ecb84b8cccf | 缺键 | FIRST236.L6429–6443 |
| C306.L452 | 实施边界原行 | 255/1/0/0 · d8b7896a402c | 存在 | FIRST236.L6444–6458 |

D236.L459 含尾短12 a4e8e78ae077，L27 含尾短12 d2a08582889b。FIRST236.L37 使用同一字符串，短12 628d2de5aa21。FIRST236.L6429–6443 保存 C306.L450 的单行登记，短12 c73755a7d0f6。D236.L462 指至 FIRST236.L23–49 的 /related_prior_scope，原值摘要 39dc01ceb412。五行宽窗可恢复原文，但用 D 的第 450 行精确键查不到本件的单行度量与用途。

本席首次查见于 2026-12-26T19:14:01.574+08:00，原生返回 386。R236-01-first-review.json 具名登记于 2026-12-26T19:15:22.448+08:00，整件短12 5f3beaee95c2。后继补正须保留 D236 原消费和缺键事实，按原合同版本补出单行字节、含尾摘要和作用，并与作者首笔的已存登记相核。后继具名独审据此分别签 R236-01 和 D00-236。

D00-236 单独裁定为 OPEN，名下只有 R236-01。作者冻结时开放文档为零，实际发表后由本独审首次登记此项。D00-235 的原清单为空。R234-01 与 D00-234 分别维持前审各自闭词。

## 十三案的独立复算

普通头可取槽 0–5，桥头可取槽 0–1，位置为 0x10 + 4i。H 的低七位取头型，最高位保留多功能状态。I/O 清低两位并另存原 bit 1。内存类型由 L & 6 决定，预取由 bit 3 决定。编码 0、2 清低四位，编码 6 仍为未命名。编码 4 只在同布局的相邻高字实给时产生 u64。普通头与桥头的扩展 ROM 分别在 0x30 和 0x38，使能、基值及保留位独立结算。

从合同原表提取输入后，本席分别用按位运算及整倍数、商和余数复算。成对地址分别以高半左移再清低四位、以及高半乘 4294967296 加低字的 16 整倍数求得。ROM 分别以掩码和 2048 整倍数求基值。每格另外核实进入条件、未取原因、候选与实际输入的有序坐标、C 类型、值及次数。十三案中“∅”表示缺席，格数为候选、正格、零格、总次数。

| 案 | 合同 | 布局 | 编号 / 字节偏移 | 槽角色 | 内存码 / 预取 | 搭档 | BAR 基值 | ROM 基值/使能/保留或状态 | 双图各自四数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | C306.L164 | normal | 0 / 0x10 | IO | — / — | ∅ | 0x0 u32 | 0x0/假/0x0 | 14/9/5/9 |
| V02 | C306.L165 | normal | 5 / 0x24 | IO | — / — | ∅ | 0xa008 u32 | 0x1800/真/0x400 | 14/9/5/9 |
| V03 | C306.L166 | normal | 1 / 0x14 | MEM64 | 0x4 / 真 | PRESENT | 0x312345000 u64 | 0xa000/真/0x0 | 14/11/3/11 |
| V04 | C306.L167 | bridge | 0 / 0x10 | MEM64 | 0x4 / 假 | PRESENT | 0x70000c000 u64 | 0x800/假/0x0 | 14/11/3/11 |
| V05 | C306.L168 | bridge | 1 / 0x14 | CONTINUATION | — / — | ∅ | — | 0x800/真/0x0 | 14/7/7/7 |
| V06 | C306.L169 | normal | 4 / 0x20 | MEM_BELOW_1M | 0x2 / 假 | ∅ | 0xf2000 u32 | MISSING | 14/7/7/7 |
| V07 | C306.L170 | normal | 2 / 0x18 | MEM32 | 0x0 / 真 | ∅ | 0x5000 u32 | 0x0/真/0x7fe | 14/10/4/10 |
| V08 | C306.L171 | bridge | 1 / 0x14 | MEM64 | 0x4 / 假 | OUTSIDE | — | 0x800/假/0x0 | 14/10/4/10 |
| V09 | C306.L172 | bridge | 2 / — | OUTSIDE_LAYOUT | — / — | ∅ | — | OFFSET_MISMATCH | 14/2/12/2 |
| V10 | C306.L173 | cardbus | 0 / — | UNSUPPORTED_LAYOUT | — / — | ∅ | — | NO_LAYOUT | 14/1/13/1 |
| V11 | C306.L174 | normal | 3 / 0x1c | MEM_UNNAMED | 0x6 / 假 | ∅ | — | 0x1000/假/0x0 | 14/9/5/9 |
| V12 | C306.L175 | normal | 0 / 0x10 | MEM64 | 0x4 / 假 | MISSING | — | MISSING | 14/7/7/7 |
| V13 | C306.L176 | normal | 4 / 0x20 | LOW_WORD_MISSING | — / — | ∅ | — | 0x2800/真/0x0 | 14/6/8/6 |

V01 的 BAR 与 ROM 基值均为零，ROM 使能为假。V02 原 bit 1 为 1。V03 与 V04 的有序低高槽分别为 1/2、0/1，所得地址为 0x312345000、0x70000c000。V05 用前低槽 0 与本高槽 1 定位，当前原字 0x7 作为高字。V07 的零 ROM 基值、真使能和保留位 0x7fe 同时成立。V08 越出桥头的两槽范围，V12 仍有合法伙伴位置，只有高字缺席。V09 只有 E01、E11 为正。V13 的 BAR 原字缺席，ROM 仍输出 0x2800、真及零。

| 固定源 | 版本 / Blob | 物理文件 | 本批复核位置 |
| --- | --- | --- | --- |
| REG | a039d9803ade / c94ea649681d | mykernel/include/uapi/asm-generic/pci_regs.h | L37、78–82、95–111、117–119、130–133、154–158 |
| DEV | a039d9803ade / ea7f708f9879 | mykernel/include/linux/device/pci.h | L114–212 内的 L124–138、145、148–154、185–190 |
| PC | a039d9803ade / 94adb94f7e6f | mykernel/arch/x86_64/myos/MineOS_PCI.c | L57–176 内的 L124、126 |
| PH | a039d9803ade / 2196214e9d7c | mykernel/arch/x86_64/myos/MineOS_PCI.h | L43、46 |
| YT | a039d9803ade / 101d49bbd30f | mykernel/include/linux/kernel/asm-generic/int-ll64.h | L15、19–21 |
| UX | a039d9803ade / 14802a5ae5f4 | mykernel/include/uapi/asm-generic/int-ll64.h | L21、27、31–34 |

REG 的 BAR 掩码后缀为 UL，ROM 掩码为 U。按本合同 u32 原字取相应低 32 位。PC.L124 的高半先提升到 u64，L126 清低四位。桥头 0x18–0x1b 归总线号及次级延时字段。该裁定只覆盖给定的静态输入。

| 边及方向 | A 定义行 / B 箭头行 | 每图全量四数 | 每图三案四数 | 原物依据 |
| --- | --- | --- | --- | --- |
| E01　H → layout | 39 / 40 | 13/13/0/13 | 3/3/0/3 | REG.L78-82、YT.L15、UX.L21 |
| E02　layout → position | 40 / 54 | 13/11/2/11 | 3/2/1/2 | REG.L37、REG.L95-100、DEV.L124-138、DEV.L148-154、REG.L130-133、YT.L19-21、UX.L27 |
| E03　prev → continuation | 41 / 68 | 13/1/12/1 | 3/1/2/1 | REG.L95-100、REG.L101-111、PH.L43 |
| E04　position → low | 42 / 82 | 13/9/4/9 | 3/1/2/1 | REG.L95-100、REG.L101-111、PH.L43 |
| E05　low → space | 43 / 96 | 13/9/4/9 | 3/1/2/1 | REG.L101-111、PH.L43 |
| E06　low → io_base | 44 / 110 | 13/2/11/2 | 3/0/3/0 | REG.L101-111、PH.L43、YT.L19-21、UX.L27 |
| E07　low → mem_fields | 45 / 124 | 13/7/6/7 | 3/1/2/1 | REG.L101-111 |
| E08　mem_fields → single_base | 46 / 138 | 13/2/11/2 | 3/0/3/0 | REG.L101-111、YT.L19-21、UX.L27 |
| E09　mem_fields → partner | 47 / 152 | 13/4/9/4 | 3/1/2/1 | REG.L95-100、DEV.L148-154、REG.L130-133、REG.L101-111、PH.L43 |
| E10　partner → paired_base | 48 / 166 | 13/2/11/2 | 3/1/2/1 | REG.L101-111、PC.L124、PC.L126、PH.L43、PH.L46、YT.L19-21、UX.L27、UX.L31-34 |
| E11　layout → rom_position | 49 / 180 | 13/12/1/12 | 3/3/0/3 | REG.L78-82、REG.L117-119、REG.L154-158、DEV.L145、DEV.L185-190 |
| E12　rom_position → rom_word | 50 / 194 | 13/9/4/9 | 3/2/1/2 | REG.L117-119、REG.L154-158 |
| E13　rom_word → rom_base | 51 / 208 | 13/9/4/9 | 3/2/1/2 | REG.L117-119、YT.L19-21、UX.L27 |
| E14　rom_word → rom_enable | 52 / 222 | 13/9/4/9 | 3/2/1/2 | REG.L117-119 |

A 自 YAML 的真实案键、边键和物理行复开。B 自 14 条有向箭头及 182 个命名属性逐一解码。E09 用低字判定内存 64 位分支，并保存候选搭档位置及其状态。E10 的实际取数列含低字和高字。V05/E03 的实际取数依次为已知前低字与当前高字。

| 三案/边 | A 原格行 · 行 SHA | B 属性 · 箭头行 / 属性行 · 行 SHA | 两图同型值 SHA | 次数 |
| --- | --- | --- | --- | --- |
| V03/E01 | L85 · cea7275f814a | E01/case_V03 · L40 / L43 · 140bce8c2c44 | 678a1b2bfbf1 | 1 |
| V03/E02 | L86 · 0d4e92af5cdc | E02/case_V03 · L54 / L57 · 5b164a679de0 | 11c0b6485cff | 1 |
| V03/E03 | L87 · d00de44c8fc8 | E03/case_V03 · L68 / L71 · 7fdb1f0d59e5 | 464edc639c68 | 0 |
| V03/E04 | L88 · a4799a09e7aa | E04/case_V03 · L82 / L85 · b277ad826f5f | ccaed759ed5d | 1 |
| V03/E05 | L89 · 841ebd186262 | E05/case_V03 · L96 / L99 · e91b587d6dfa | bdece2dd1e82 | 1 |
| V03/E06 | L90 · de8b8db4b9ab | E06/case_V03 · L110 / L113 · d5bedb1483aa | 9f94b9b848f5 | 0 |
| V03/E07 | L91 · cd2211a461a7 | E07/case_V03 · L124 / L127 · a2d3f1f23479 | 0a338a5f58e9 | 1 |
| V03/E08 | L92 · 495b503cc2e8 | E08/case_V03 · L138 / L141 · 7a546fa2c275 | e6633f410a94 | 0 |
| V03/E09 | L93 · 32a03dec64e1 | E09/case_V03 · L152 / L155 · 2dc16f0dca80 | bdff9833cc6a | 1 |
| V03/E10 | L94 · 8fae7fdb00c8 | E10/case_V03 · L166 / L169 · 63d48dfc4f71 | a0e9503ce1bf | 1 |
| V03/E11 | L95 · 46d1775c0e29 | E11/case_V03 · L180 / L183 · 7c380bab2496 | bed192ad7283 | 1 |
| V03/E12 | L96 · b3a073a5ea64 | E12/case_V03 · L194 / L197 · 7f753d8816b1 | 99ef5eafc06b | 1 |
| V03/E13 | L97 · 3b31e748f214 | E13/case_V03 · L208 / L211 · ccfda8ed5271 | 03b7c92cc202 | 1 |
| V03/E14 | L98 · 6a15d8429af3 | E14/case_V03 · L222 / L225 · a174174c6975 | 5b7a5ec7d064 | 1 |
| V05/E01 | L115 · f9c8fd7cea00 | E01/case_V05 · L40 / L45 · b8c152341d0f | a144bf64418a | 1 |
| V05/E02 | L116 · 261b8e3bdc37 | E02/case_V05 · L54 / L59 · 93bd312d687c | 38257b28129e | 1 |
| V05/E03 | L117 · a37a790f3107 | E03/case_V05 · L68 / L73 · 5c90168587ef | 0c034d31ba26 | 1 |
| V05/E04 | L118 · 1621378c38c5 | E04/case_V05 · L82 / L87 · 6dd412583cdb | 97e1e6cb31aa | 0 |
| V05/E05 | L119 · 5ca8277d7c39 | E05/case_V05 · L96 / L101 · ff96bc2a1334 | bec41d010f88 | 0 |
| V05/E06 | L120 · 5ea66ac661b7 | E06/case_V05 · L110 / L115 · d14497d0b8a7 | 4d583215d7f2 | 0 |
| V05/E07 | L121 · 8a2737f8085d | E07/case_V05 · L124 / L129 · 77672aae418d | 1da155e1a392 | 0 |
| V05/E08 | L122 · 72d7c2f51e3c | E08/case_V05 · L138 / L143 · 18d295ca785c | 3bc2cdb3aa7f | 0 |
| V05/E09 | L123 · 7bb613747e8d | E09/case_V05 · L152 / L157 · 35790d68d594 | 6f0046fb9659 | 0 |
| V05/E10 | L124 · a91d27de12f6 | E10/case_V05 · L166 / L171 · 051bae2512cf | a3e654799118 | 0 |
| V05/E11 | L125 · 4597fd7b1e44 | E11/case_V05 · L180 / L185 · a339676aaae3 | a0481694a05a | 1 |
| V05/E12 | L126 · 6d34464157d5 | E12/case_V05 · L194 / L199 · 7069069cb794 | 774d78306215 | 1 |
| V05/E13 | L127 · 2fa040ed4232 | E13/case_V05 · L208 / L213 · dd813d581ecc | 4f6eb5ce83c0 | 1 |
| V05/E14 | L128 · e51fa273977b | E14/case_V05 · L222 / L227 · eeca3c9b50de | 5fec6a4b1e76 | 1 |
| V09/E01 | L175 · ad3d096c2028 | E01/case_V09 · L40 / L49 · e76cb5f9f4ce | 22bc23c10ecc | 1 |
| V09/E02 | L176 · 22a0b7d0650f | E02/case_V09 · L54 / L63 · 4b4dc9402e13 | a372ab9f723f | 0 |
| V09/E03 | L177 · 765cbd7c7a21 | E03/case_V09 · L68 / L77 · 83c8b9fbc75d | 653a9f93c422 | 0 |
| V09/E04 | L178 · 22a2f9f3cc96 | E04/case_V09 · L82 / L91 · 2669a54f748c | 3d311531aa0c | 0 |
| V09/E05 | L179 · 05772fba8cfa | E05/case_V09 · L96 / L105 · 3231dfd420a8 | 6512ba56df18 | 0 |
| V09/E06 | L180 · 6732b65a6d6f | E06/case_V09 · L110 / L119 · cae62175f5e5 | 09d816f96992 | 0 |
| V09/E07 | L181 · e12fa5df8dc8 | E07/case_V09 · L124 / L133 · 30ffb0474a68 | 23d584059201 | 0 |
| V09/E08 | L182 · 5abd3ae83d89 | E08/case_V09 · L138 / L147 · 70a0157750c1 | 387ba18d31df | 0 |
| V09/E09 | L183 · 91c9700054b9 | E09/case_V09 · L152 / L161 · 59190460691e | 46b07da131ca | 0 |
| V09/E10 | L184 · c6a3c5cfe54b | E10/case_V09 · L166 / L175 · 2128e53a0c32 | 29c99385e2de | 0 |
| V09/E11 | L185 · d55f2e16584e | E11/case_V09 · L180 / L189 · 47503a187d10 | e1efbc029cc3 | 1 |
| V09/E12 | L186 · fe54a321837a | E12/case_V09 · L194 / L203 · 490c11d8a7f3 | 277ced48251a | 0 |
| V09/E13 | L187 · 279185c914f3 | E13/case_V09 · L208 / L217 · 2275999d205d | 076081db1ae4 | 0 |
| V09/E14 | L188 · 19e516db360c | E14/case_V09 · L222 / L231 · a12aec59b014 | 4a3b0aa934e5 | 0 |

FIRST236、D236、T236、E236、M236 每件均实际取两图三案各 42 格，总共 420 个取用键。逐份核对所署原图、终点、箭头或边定义、次数和有类型值。T 与 M 另对回 52 对输入及终点记录，T 的 13 行案例和 14 行边统计已按数值复核。

## 作者冻结、公开字节和引文

| 件 | 正式文件 | B/LF/CR/TAB · SHA | Blob | 签名原行 · SHA | 原签上海时 |
| --- | --- | --- | --- | --- | --- |
| A | facts-and-boundaries.yaml | 133033/248/0/0 · 783129c3ea50 | a40b19c7ed1d | L37 · 7d522ba74765 | 2026-12-26T18:41:46.095634+08:00 |
| B | kernel-pci-bar-slot-layout-paths.dot | 151213/236/0/0 · c24ed8b685c1 | 1d47597772b4 | L37 · 5a702162b1e1 | 2026-12-26T18:41:46.096702+08:00 |
| D | deferred-findings.yaml | 2110718/464/0/0 · 639257b28dd8 | 4ec1186c6baf | L464 · 74958982dc18 | 2026-12-26T18:46:40.718957+08:00 |
| T | kernel-pci-bar-slot-layout.md | 103376/99/0/0 · 5cfcf4e1fb42 | 437f43780698 | L33 · d517d5d12216 | 2026-12-26T18:52:40.194777+08:00 |
| E | evidence.md | 151005/215/0/90 · 55e45c955d7d | 26da79bdc339 | L34 · 5a97019aed9c | 2026-12-26T18:52:40.623080+08:00 |
| M | MANIFEST.md | 163159/87/0/0 · e98bc9b3cd72 | 2d3d9385af99 | L52 · 59a6df45fa50 | 2026-12-26T18:54:19.503184+08:00 |

实发执行提交 360b02f915bb 以 86f1323a969d 为唯一父。2740 个旧非树对象逐一相等，新增 6 个常规文件，共 2812504 字节，执行树为 2746。X17 与作者两套 G04 均对过活动、固定 Contents、API Blob 和候选原物。D 件的两份 Contents 走 raw 内容回读。

G00 于 2026-12-26T18:35:49+08:00 回读。PR16 的评论/行评/评审页数依次为 73/0、0、1/0。PR17 同序为 100/100/100/100/73/0、0、30/0。正/负标记为 783/2251，直取 208 条原评论。

X17 于 2026-12-26T18:59:31+08:00 回读。PR16 的评论/行评/评审页数依次为 73/0、0、1/0。PR17 同序为 100/100/100/100/74/0、0、30/0。正/负标记为 784/2250，直取 209 条原评论。

author 于 2026-12-26T19:00:41+08:00 回读。PR16 的评论/行评/评审页数依次为 73/0、0、1/0。PR17 同序为 100/100/100/100/74/0、0、30/0。正/负标记为 784/2250，直取 209 条原评论。

两份正文与原四字段指纹对回 G00，唯一新评论为 PR17 的 8091319453。作者本人 G04 原生回读序号 577，于 2026-12-26T19:01:34.527542+08:00 正式停笔，证明件短12 0705de940e62。六件冻结先后为 A、B、D、T、E、M，U236 首笔位于 B 与 D 之间。

| 槽 | 固定定义 | 原引 / 定义导航 | 用途 | E 标签 / 围栏内实引行 | B/LF/CR/TAB · 原文 SHA |
| --- | --- | --- | --- | --- | --- |
| Q01 | PCI_HEADER_TYPE_MASK | REG.L79 / REG.L79 | E01 | L83 / L85–85 | 37/1/0/5 · 86d10b4749c3 |
| Q02 | PCI_BASE_ADDRESS_SPACE | REG.L101 / REG.L101 | E05 | L92 / L94–94 | 66/1/0/7 · 882f85b184e5 |
| Q03 | PCI_BASE_ADDRESS_MEM_TYPE_MASK | REG.L104 / REG.L104 | E03/E07 | L101 / L103–103 | 46/1/0/4 · 8a68f3ec5e21 |
| Q04 | PCI_BASE_ADDRESS_MEM_TYPE_32 | REG.L105 / REG.L105 | E08 | L110 / L112–112 | 65/1/0/5 · 717e7a2ec134 |
| Q05 | PCI_BASE_ADDRESS_MEM_TYPE_1M | REG.L106 / REG.L106 | E08 | L119 / L121–121 | 70/1/0/5 · 57a5f21a0f85 |
| Q06 | PCI_BASE_ADDRESS_MEM_TYPE_64 | REG.L107 / REG.L107 | E03/E09 | L128 / L130–130 | 65/1/0/5 · 5d78585c7cad |
| Q07 | PCI_BASE_ADDRESS_MEM_PREFETCH | REG.L108 / REG.L108 | E07 | L137 / L139–139 | 65/1/0/5 · 16994cd230d3 |
| Q08 | PCI_BASE_ADDRESS_MEM_MASK | REG.L109 / REG.L109 | E08/E10 | L146 / L148–148 | 47/1/0/5 · 8f5c41d7f122 |
| Q09 | PCI_BASE_ADDRESS_IO_MASK | REG.L110 / REG.L110 | E06 | L155 / L157–157 | 46/1/0/5 · 90294262c739 |
| Q10 | PCI_ROM_ADDRESS | REG.L117 / REG.L117 | E11 | L164 / L166–166 | 79/1/0/6 · d17e789ab4b9 |
| Q11 | PCI_ROM_ADDRESS_ENABLE | REG.L118 / REG.L118 | E14 | L173 / L175–175 | 39/1/0/5 · df15e869e9a8 |
| Q12 | PCI_ROM_ADDRESS_MASK | REG.L119 / REG.L119 | E13 | L182 / L184–184 | 41/1/0/3 · b18dd6026ae7 |
| Q13 | PCI_ROM_ADDRESS1 | REG.L158 / REG.L158 | E11 | L191 / L193–193 | 78/1/0/3 · 7878681a835a |
| Q14 | analysis_PCI_Config | PC.L124 / PC.L57-176 | E10 | L200 / L202–202 | 88/1/0/3 · ace077531108 |
| Q15 | PCI_base_configuration_space | DEV.L135-138 / DEV.L114-212 | E02 | L209 / L211–214 | 60/4/0/24 · ec24b17321d0 |

P6 按实物分别计数。M/T/A/B/D 各零，E 有 15 个正式标签，15 个围栏与固定版本原物逐字含尾相符，降级为零。P2 另对 15 个整词扫描三棵内核树及五棵文档树。源码命中包含 pci_read_bases 两处被注释的 ROM 调用，各计入原行。相邻 252、287、292、302、304、305 号合同的原题与本批用途分开复核。

| 符号 | time | direct_master | historical_master | lead_235_release | lead_pre235 | exec_235 | exec_prior | lead_236_release |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PCI_HEADER_TYPE_MASK | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_BASE_ADDRESS_SPACE | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_BASE_ADDRESS_MEM_TYPE_MASK | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_BASE_ADDRESS_MEM_TYPE_32 | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_BASE_ADDRESS_MEM_TYPE_1M | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_BASE_ADDRESS_MEM_TYPE_64 | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_BASE_ADDRESS_MEM_PREFETCH | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_BASE_ADDRESS_MEM_MASK | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_BASE_ADDRESS_IO_MASK | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_ROM_ADDRESS | 2/3 | 2/3 | 2/3 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_ROM_ADDRESS_ENABLE | 2/2 | 2/2 | 2/2 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_ROM_ADDRESS_MASK | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_ROM_ADDRESS1 | 2/2 | 2/2 | 2/2 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| analysis_PCI_Config | 2/3 | 2/3 | 2/3 | 4/7 | 4/7 | 6/23 | 6/23 | 5/10 |
| PCI_base_configuration_space | 1/1 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |

| 分支证据 | time / direct / 历史行 SHA | time、direct 对历史各自四格 |
| --- | --- | --- |
| FLAGS | cbbe2a0a6613 / cbbe2a0a6613 / c507a180ec1d | 1/1/0/0、1/1/0/0 |
| PANIC | fbc05cdd7f27 / fbc05cdd7f27 / 274d8814828a | 1/1/0/0、1/1/0/0 |

flags 的 time 和 direct 取 L41，历史 master 取 L40。panic 三份均取 L79。time 为 a039d9803ade、直接 master 为 265f8a5a04cd、历史 master 为 e8e60cd19540。CONV.L6、PROTO.L22、RETRY.L74 均按真实原行重开，含尾短12 依次为 35a326e1d050、face5cd8d85d、5b7332ae86e9。

| 件 | 来源别名 | 登记窗 | 有类型引用次数 | 直接原行引用去重 / 缺登记 |
| --- | --- | --- | --- | --- |
| M | 54 | 274 | 298 | 273 / 0 |
| T | 10 | 163 | 212 | 162 / 0 |
| A | 7 | 49 | 0 | 47 / 0 |
| B | 7 | 49 | 0 | 13 / 0 |
| D | 134 | 6416 | 3910 | 4354 / 1 |
| E | 68 | 387 | 160 | 371 / 0 |
| FIRST236 | 65 | 353 | 507 | 353 / 0 |

六件及首笔共 235 个不同来源别名。对 3846 个去重类型坐标复取原值，并将 3336 个去重原对象键的物理首末行逐一与声明范围比对。有类型引用均相符。命名字段中的直接原行引用另行检查，D236 的独立缺项已列 R236-01。

## 前序签词、原门与本批首笔

I235 在 AD235.L84–834 唯一逐字出现，零起始字节 3743，I235 整件短12 b31bf20164ce。I235.L751 与 AD235.L834 是同一末签，签者 MYOS2-LEAD-002-CODEX-REVIEW-235，01a2b0c5-60f3-7630-8219-5d6d95684ac8，gpt-6.2-astra / max，UNATTESTED，上海 2026-12-26T13:33:38.629+08:00。213 条前签在 I235.L469–681，原窗短12 b2544505da29。每条都核过六列与外层对应行。

| 原格 | 旧误指 · SHA | 纠正原签 · SHA | 上批修正 / 上批逐格核签 |
| --- | --- | --- | --- |
| A226.L152 | I233.L443 · 5daec9a2f9ec | I233.L442 · f009611251b4 | D235.L454 / I235.L76 |
| A227.L61 | I233.L444 · 4f3aa6857098 | I233.L443 · 5daec9a2f9ec | D235.L455 / I235.L77 |
| A227.L62 | I233.L445 · 12d46abf7511 | I233.L444 · 4f3aa6857098 | D235.L456 / I235.L78 |
| A227.L63 | I233.L446 · 73942925de7e | I233.L445 · 12d46abf7511 | D235.L457 / I235.L79 |
| A228.L152 | I233.L447 · 01ba4719c80b | I233.L446 · 73942925de7e | D235.L458 / I235.L80 |

五项原图、具名首笔、发表前后内外签行与 T235/E235/M235 各自 L29 的实际消费均已核同。R234-01 在 I235.L101 / AD235.L184 单独签闭，D00-234 在 I235.L103 / AD235.L186 单独签闭。D00-235 原空数组在 I235.L28，独立确认在 I235.L683 / AD235.L766。

R231-01 沿用 I232.L704。R232-01、R232-02、D00-232 分别沿用 I233.L836、L837、L417。R232-01 四组实际 DOT 属性分别复核 27、27、16、30 项。R233-01、D00-233 分别沿用 I234.L727、L156。从 79 个历史原组重新解出 1518 处关联，其中 1484 处在先，后来 34 处归入 FIRST226、FIRST227 的 28 个物理原窗。继承时保留原签者和原时点。

| 历史批或修正 | A 原窗 · SHA | B 原窗 · SHA | 原三样 | 每图全量 | 每图三样 |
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
| original_235 | A235.L36-192 · a0cea498f4fd | B235.L37-180 · 096eaae466ee | V03/V04/V07 | 132/87/45/95 | 36/28/8/34 |

223–235 与 224 单独修正两图合计重开 2964 个原格。224 修正覆盖后的原 223 各图为 72/32/40/32，三样为 27/12/15/12。235 双图各 132 格、三样各 36 格，五个使用件的 360 次实际消费均对回初发图、箭头或原键与 I235 签行。

| 时点 | 作者冻结 | 当时具名审后 | 签词窗 | 末签原行 · SHA |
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

217 的首次 G00 时序见 AD217.L189，218 起按 AD218.L214 先完成亲读确认再取 G00。

85 个技术门分别回到 62 份初发物，按原型复开 1088 个根字段，其中字符串 712、字典 65、布尔 195、数组 91、整数 25。第一批 55 份原签关联为 448 项，另有 D229 的两项。D229–D235 的每份原件均另核十个头字段与七个尾签键。下表给出本席实际核过的来源，根、判据和当前 D 的具名行可交叉复开。

| 原件 | 固定提交 / Blob | 整件 SHA | 历史签字段数 | 明确末签原行 |
| --- | --- | --- | --- | --- |
| OD174 | b1399c949365 / c81b9a45724b | 398b6196d06c | 5 | 按初发历史字段 |
| OD175 | 3221fd6694e9 / a66a6c581707 | 5ecce74e398f | 6 | 按初发历史字段 |
| OD176 | bebc77514916 / 77c1375c5c4a | 28dcd06f772c | 6 | 按初发历史字段 |
| OD177 | b96fa017a84c / 49c4f06742a6 | f79eb0bea32a | 6 | 按初发历史字段 |
| OD178 | 44222d7c168a / c55110b0bba0 | e3422e41eb11 | 6 | 按初发历史字段 |
| OD179 | 6ffe327fdab7 / 0366cee79d7c | 1aa7483a310e | 9 | 按初发历史字段 |
| OD180 | 341c0ed276d6 / 441fb44a45b7 | f493b3e6e9e5 | 9 | 按初发历史字段 |
| OD181 | f604678d9ef1 / 3dc3a8a1770b | aa103613d1de | 9 | 按初发历史字段 |
| OD182 | 792c5000c8c5 / e4507e5d6c53 | cc9d65f15dd7 | 9 | 按初发历史字段 |
| OD183 | e6afac9fce0a / e9a32ec83af6 | f90cf6343285 | 9 | 按初发历史字段 |
| OD184 | 2c5f2b3a0c4c / 54639bb4ce70 | ecb6348da76a | 9 | 按初发历史字段 |
| OD185 | 3e453ef865ee / b0868cf01fcd | ac18921c7d91 | 9 | 按初发历史字段 |
| OD186 | a920ec4d1014 / 56094b21993c | f10fc78cfaee | 9 | 按初发历史字段 |
| OD187 | c7ec472fb901 / 9e1ff679245e | ccc0bdf06a36 | 9 | 按初发历史字段 |
| OD188 | 40460128d004 / a7234c53395b | 40c213b784e2 | 9 | 按初发历史字段 |
| OD189 | e8a607809191 / cbf9e9cb4833 | 9a332a0f31e3 | 9 | 按初发历史字段 |
| OD190 | 06c13a4e7176 / d96df92b3c61 | 4c0e6b702b99 | 9 | 按初发历史字段 |
| OD191 | bca848e9ff22 / d4d815625f1d | e15fc8599a69 | 9 | 按初发历史字段 |
| OD192 | 5d728b2a17cd / 58841c9fb573 | b01ced01cebc | 9 | 按初发历史字段 |
| OD193 | 6d5a42f56122 / f88a0a4333ba | 63c4238d7a8d | 9 | 按初发历史字段 |
| OD194 | 1c334a46913b / f7244bcd63b3 | e1bf4828b866 | 9 | 按初发历史字段 |
| OD195 | 5609a30d6b6b / cf9118a9a75f | 920039973601 | 9 | 按初发历史字段 |
| OD196 | c1f4a50dcee0 / 6a73a3eb70f8 | b2bebf2b1a83 | 9 | 按初发历史字段 |
| OD197 | cc6afad68774 / 76c29ce79ada | 0a54c8e9ff91 | 9 | 按初发历史字段 |
| OD198 | b726e21576be / 2e987252e037 | fea5f53d413e | 9 | 按初发历史字段 |
| OD199 | e0e958f2f59d / 7ec8b1f35322 | 638b82133d74 | 9 | 按初发历史字段 |
| OD200 | 1e3cea1b4afd / beebd5fe6c80 | 6668aecdfb02 | 9 | 按初发历史字段 |
| OD201 | 98129d5da5ed / 3275c3664b30 | 54578677248f | 9 | 按初发历史字段 |
| OD202 | 477102a8ac40 / 92c677039d6b | 2c80d3477f0d | 9 | 按初发历史字段 |
| OD203 | a057d8d960e4 / c5be26050255 | 24636fd04f4a | 9 | 按初发历史字段 |
| OD204 | 37f4f7283f87 / 0c80e8b70623 | 0ac02c128bf1 | 9 | 按初发历史字段 |
| OD205 | 8a36a195b4bd / 5c86e7df9055 | 617f39ab4f3c | 9 | 按初发历史字段 |
| OD206 | f0a53e9be8cc / 82d096df3a93 | 18777c307309 | 9 | 按初发历史字段 |
| OD207 | b95a7b943914 / 52d13a9cc2a1 | 1e38ed4e0226 | 9 | 按初发历史字段 |
| OD208 | 00c3e397cfe8 / b57b7087955b | dda1739f0f24 | 9 | 按初发历史字段 |
| OD209 | c1aa06f3db5c / 688599f4a9fc | 8272de7c57d6 | 9 | 按初发历史字段 |
| OD210 | 70ec23a6e021 / e92eca9bbbae | 88d0507a6ab3 | 9 | 按初发历史字段 |
| OD211 | 65bdd0f9361d / d9c39d4bd39f | 7614e8786fd1 | 9 | 按初发历史字段 |
| OD212 | 3c125777367a / 929aa725b8da | 94b0e5417ead | 9 | 按初发历史字段 |
| OD213 | ec37b2660cd3 / 9353dd80a875 | f3fd0791c6dc | 9 | 按初发历史字段 |
| OD214 | ab5082b86f47 / 44c196272970 | 11a17f1313d4 | 9 | 按初发历史字段 |
| D215 | db74f81d30f9 / a7db623e07f0 | 57a495c5ff25 | 9 | 按初发历史字段 |
| D216 | d4b4805b5cd6 / cbb2c3667c7d | 72272935a77f | 9 | 按初发历史字段 |
| D217 | aac6ed240413 / 522770f17858 | c3314f23ade2 | 10 | 按初发历史字段 |
| D218 | de0a3519c60a / 34dcb3a025d1 | 97c844b52a87 | 10 | 按初发历史字段 |
| D219 | 10f03c00a907 / 299336a5d1dc | 5a34a8435425 | 9 | 按初发历史字段 |
| D220 | b66fb134d84a / 43586e51f037 | 94222f59b7f4 | 9 | 按初发历史字段 |
| D221 | 9810123f7254 / 1e92fd7efea2 | d35909090da6 | 10 | 按初发历史字段 |
| D222 | bff88e261b48 / 6162a2c185ce | 0bf61f3694bb | 10 | 按初发历史字段 |
| D223 | f87b6085b1a0 / 62bc7bbd29f8 | 2ccea048c790 | 10 | 按初发历史字段 |
| D224 | 1031eea0aeac / 03eb91bfa6d5 | 1610699ef7b1 | 1 | 按初发历史字段 |
| D225 | edd14796a535 / 44f958b07364 | b84050d1fb73 | 2 | 按初发历史字段 |
| D226 | 24f58445072b / bd9fe22ce6c9 | 49286b5fe879 | 2 | 按初发历史字段 |
| D227 | 4e2486c25b41 / aea4ec745128 | c9e509f884dc | 2 | 按初发历史字段 |
| D228 | 653a77340578 / 3dd9c3427c38 | f63fa756cd49 | 2 | 按初发历史字段 |
| D229 | bbab61ed8fc5 / fd3b4d568a2e | 5da6ab1ea563 | 2 | D229.L397 |
| D230 | a17d072bca0f / 459cf9b5ac2b | 46d728d0b888 | 0 | D230.L402 |
| D231 | 93e971b89b89 / 9fb8afaa2820 | 8d2acea289e4 | 0 | D231.L411 |
| D232 | 96d61c257a5b / 850cb82bdc8b | 239a9e9833bb | 0 | D232.L4141 |
| D233 | 1887885a9b4a / 907ed5d9a69c | 1cfc0387a14b | 0 | D233.L500 |
| D234 | 18df5fdb3297 / b7e19df11492 | e8a6b775ae1d | 0 | D234.L496 |
| D235 | 86f1323a969d / 6b8123553def | 3de898fd7ce3 | 0 | D235.L490 |

| 技术限定 ID | 初发根窗 · 原键 | 根字段 / 原型值 SHA | 本次比较原键数 |
| --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174.L51-67 · /evidence_boundaries/0 | 10 / 8f7f3b7c4389 | 3 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174.L68-82 · /evidence_boundaries/1 | 10 / dd82110248ee | 3 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175.L527-546 · /evidence_boundaries/0 | 11 / f61fb0ce4690 | 3 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175.L547-562 · /evidence_boundaries/1 | 10 / 47066cde47cb | 3 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176.L474-493 · /evidence_boundaries/0 | 10 / 54a253f60c28 | 3 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176.L494-508 · /evidence_boundaries/1 | 10 / 8df9cbf6797d | 3 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177.L841-875 · /evidence_boundaries/0 | 11 / 8ca506a36211 | 3 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177.L876-898 · /evidence_boundaries/1 | 11 / 9171b2985fd6 | 3 |
| MyOS2:178:U178-01 | OD178.L472-506 · /evidence_boundaries/0 | 12 / 2bd643613bef | 3 |
| MyOS2:178:U178-02 | OD178.L507-540 · /evidence_boundaries/1 | 12 / 116441e01f78 | 3 |
| MyOS2:178:U178-03 | OD178.L541-569 · /evidence_boundaries/2 | 12 / e72d0750ef4d | 3 |
| MyOS2:178:U178-04 | OD178.L570-602 · /evidence_boundaries/3 | 12 / bfa745a2b46e | 3 |
| MyOS2:179:U179-01 | OD179.L733-773 · /current_evidence_boundaries/0 | 11 / 4a7a30f5305e | 3 |
| MyOS2:179:U179-02 | OD179.L774-814 · /current_evidence_boundaries/1 | 11 / 39b9bd87383a | 3 |
| MyOS2:180:U180-01 | OD180.L507-545 · /new_technical_items/0 | 11 / 995ce3ec923b | 3 |
| MyOS2:180:U180-02 | OD180.L546-568 · /new_technical_items/1 | 11 / e924ed2b54f8 | 3 |
| MyOS2:181:U181-01 | OD181.L799-853 · /new_technical_gaps/0 | 12 / 9c8e65a25001 | 3 |
| MyOS2:181:U181-02 | OD181.L854-904 · /new_technical_gaps/1 | 11 / c7e1dbd6eae1 | 3 |
| MyOS2:182:U182-01 | OD182.L777-793 · /new_technical_gaps/0 | 11 / f9f47b6a7550 | 3 |
| MyOS2:182:U182-02 | OD182.L794-809 · /new_technical_gaps/1 | 11 / 3d3788020dbc | 3 |
| MyOS2:183:U183-01 | OD183.L736-754 · /new_technical_gaps/0 | 11 / 0afb35d5afb4 | 3 |
| MyOS2:183:U183-02 | OD183.L755-770 · /new_technical_gaps/1 | 11 / ca4b72d80ce2 | 3 |
| MyOS2:184:U184-01 | OD184.L1088-1098 · /new_technical_gaps/0 | 11 / 8606b5863a0a | 3 |
| MyOS2:184:U184-02 | OD184.L1099-1109 · /new_technical_gaps/1 | 11 / 722b5a6623c7 | 3 |
| MyOS2:184:U184-03 | OD184.L1110-1120 · /new_technical_gaps/2 | 11 / f149f8e51306 | 3 |
| MyOS2:185:U185-01 | OD185.L1869-1892 · /new_technical_gaps/0 | 11 / bb24931b2e8d | 3 |
| MyOS2:185:U185-02 | OD185.L1893-1908 · /new_technical_gaps/1 | 11 / 1d3bf9bb6518 | 3 |
| MyOS2:186:U186-01 | OD186.L3733-3748 · /new_technical_gaps/0 | 11 / 59eb2c2532dc | 3 |
| MyOS2:186:U186-02 | OD186.L3749-3764 · /new_technical_gaps/1 | 11 / e186bf0abdf6 | 3 |
| MyOS2:186:U186-03 | OD186.L3765-3781 · /new_technical_gaps/2 | 11 / 4616ba43d896 | 3 |
| MyOS2:187:U187-01 | OD187.L908-923 · /new_technical_gaps/0 | 11 / b663144fe8c9 | 3 |
| MyOS2:187:U187-02 | OD187.L924-939 · /new_technical_gaps/1 | 11 / 35096968716b | 3 |
| MyOS2:188:U188-01 | OD188.L930-940 · /new_technical_gaps/0 | 11 / 38f414ec9979 | 3 |
| MyOS2:188:U188-02 | OD188.L941-951 · /new_technical_gaps/1 | 11 / d2ef394cb780 | 3 |
| MyOS2:189:U189-01 | OD189.L2126-2160 · /new_technical_gaps/0 | 11 / 637a16f5c419 | 3 |
| MyOS2:189:U189-02 | OD189.L2161-2189 · /new_technical_gaps/1 | 11 / 5f438cc55ea1 | 3 |
| MyOS2:190:U190-01 | OD190.L913-928 · /new_technical_gaps/0 | 11 / b8d34f9f2787 | 3 |
| MyOS2:190:U190-02 | OD190.L929-943 · /new_technical_gaps/1 | 11 / 140f472a0385 | 3 |
| MyOS2:191:U191-01 | OD191.L1920-1936 · /new_technical_gaps/0 | 11 / bb9c87e3c93e | 3 |
| MyOS2:191:U191-02 | OD191.L1937-1951 · /new_technical_gaps/1 | 11 / 5e438a401f48 | 3 |
| MyOS2:192:U192-01 | OD192.L3353-3399 · /new_technical_gaps/0 | 11 / 27fa5756e9f5 | 3 |
| MyOS2:192:U192-02 | OD192.L3400-3434 · /new_technical_gaps/1 | 11 / a6d53dc8e1b7 | 3 |
| MyOS2:193:U193-01 | OD193.L266 · /new_technical_gaps/0 | 11 / 7706402024c7 | 3 |
| MyOS2:194:U194-01 | OD194.L315 · /new_technical_gaps/0 | 11 / 490b3f3690c5 | 3 |
| MyOS2:195:U195-01 | OD195.L233 · /new_technical_gaps/0 | 11 / a0cc8aa31ed4 | 3 |
| MyOS2:196:U196-01 | OD196.L175 · /new_technical_gaps/0 | 11 / aedf8ebdd52e | 3 |
| MyOS2:197:U197-01 | OD197.L252 · /new_technical_gaps/0 | 12 / e8ee4ff11fdf | 3 |
| MyOS2:198:U198-01 | OD198.L418 · /new_technical_gaps/0 | 14 / 2513944c48ee | 5 |
| MyOS2:199:U199-01 | OD199.L170 · /new_technical_gaps/0 | 13 / 343279a3e580 | 5 |
| MyOS2:200:U200-01 | OD200.L166 · /new_technical_gaps/0 | 9 / 8b256f7bd3bd | 2 |
| MyOS2:201:U201-01 | OD201.L174 · /new_technical_gaps/0 | 10 / 14e2fa89b303 | 1 |
| MyOS2:202:U202-01 | OD202.L148 · /new_technical_gaps/0 | 9 / 29f61b4e34aa | 2 |
| MyOS2:203:U203-01 | OD203.L152 · /new_technical_gaps/0 | 11 / 0bbd90029865 | 3 |
| MyOS2:204:U204-01 | OD204.L158 · /new_technical_gaps/0 | 12 / 1a4c5948d3ad | 4 |
| MyOS2:205:U205-01 | OD205.L167 · /new_technical_gaps/0 | 12 / 61720fa0d28d | 4 |
| MyOS2:206:U206-01 | OD206.L683 · /new_technical_gaps/0 | 12 / c32441ab899a | 3 |
| MyOS2:207:U207-01 | OD207.L1209-1328 · /new_technical_gaps/0 | 10 / 6845e27c2a60 | 3 |
| MyOS2:208:U208-01 | OD208.L5841 · /history_records/129 | 10 / d33f818b71f6 | 3 |
| MyOS2:209:U209-01 | OD209.L1210 · /new_technical_gaps/0 | 9 / f1b39a7eff9f | 2 |
| MyOS2:210:U210-01 | OD210.L187 · /new_technical_gaps/0 | 10 / 004ea9dcd936 | 3 |
| MyOS2:211:U211-01 | OD211.L201 · /new_technical_gap | 10 / 8c43b93fa768 | 2 |
| MyOS2:212:U212-01 | OD212.L505 · /new_technical_gap | 11 / fa51fb59e969 | 3 |
| MyOS2:213:U213-01 | OD213.L1976 · /new_technical_gap | 10 / db310495dc9a | 3 |
| MyOS2:214:U214-01 | OD214.L3200 · /new_technical_gap/gates | 10 / 79308c4196e0 | 3 |
| MyOS2:215:U215-01 | D215.L4917 · /new_technical_gap/gate | 10 / b66822d9a2f5 | 4 |
| MyOS2:216:U216-01 | D216.L3735 · /new_technical_gap | 11 / 7b4d3df48b24 | 4 |
| MyOS2:217:U217-01 | D217.L117 · /new_technical_gap | 14 / 60fb208fa4f6 | 4 |
| MyOS2:218:U218-01 | D218.L461 · /new_technical_gap | 15 / a4b5f1e9db81 | 4 |
| MyOS2:219:U219-01 | D219.L469 · /new_technical_gap | 15 / 867cf2a232e8 | 4 |
| MyOS2:220:U220-01 | D220.L118 · /new_technical_gap | 15 / a315c367aeaf | 4 |
| MyOS2:221:U221-01 | D221.L302 · /new_technical_gap | 20 / 6f925db0a783 | 4 |
| MyOS2:222:U222-01 | D222.L367 · /new_technical_gap | 20 / a6084042f26a | 4 |
| MyOS2:223:U223-01 | D223.L395 · /new_technical_gap | 22 / 05a2b4941f9f | 4 |
| MyOS2:224:U224-01 | D224.L416 · /new_technical_gap | 22 / 73074900d600 | 4 |
| MyOS2:225:U225-01 | D225.L40 · /new_technical_gap | 22 / 1084b4edd2c7 | 4 |
| MyOS2:226:U226-01 | D226.L43 · /new_technical_gap | 22 / 211c5fea6056 | 4 |
| MyOS2:227:U227-01 | D227.L41 · /new_technical_gap | 20 / 9251654122be | 4 |
| MyOS2:228:U228-01 | D228.L43 · /new_technical_gap | 20 / 03c696df0804 | 5 |
| MyOS2:229:U229-01 | D229.L44 · /new_technical_gap | 20 / b09ec91bb14f | 5 |
| MyOS2:230:U230-01 | D230.L43 · /new_technical_gap | 20 / 0055965cf4e1 | 5 |
| MyOS2:231:U231-01 | D231.L44 · /new_technical_gap | 20 / 2e93a17c455e | 5 |
| MyOS2:232:U232-01 | D232.L39 · /new_technical_gap | 20 / b5d39ecf57b4 | 5 |
| MyOS2:233:U233-01 | D233.L460-480 · /new_technical_gap | 20 / 940ec51ef5c9 | 5 |
| MyOS2:234:U234-01 | D234.L455-475 · /new_technical_gap | 20 / ec1c9aa3eefe | 5 |
| MyOS2:235:U235-01 | D235.L465-485 · /new_technical_gap | 20 / 5d4196bf0a55 | 5 |

新门 U236-01 的 20 个原始字段与 FIRST236 逐键同型同值。首时 2026-12-26T18:45:51.761595+08:00，作者 MYOS2-LEAD-002-CODEX-EXEC-96，实例 01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00。首笔整件短12 29d5bcfe6825，D236.L441–461 保存新门、L462 连接首笔，L463 连接两图三案，L464 为作者末签。85 门共 284 个真实原键参与比较。

| 最接近的初发门 | 本次对照用处 |
| --- | --- |
| MyOS2:182:U182-01 | 活动翻译单元、头和宏选路、工具链与 ABI 只能核构建归属，当前证据还要落实到配置槽与消费者。 |
| MyOS2:182:U182-02 | BDF、VH/Hword/S、静态表与类驱动入口覆盖类分派。当前门需地址槽、搭档、ROM 与其消费者。 |
| MyOS2:217:U217-01 | 基本配置八字段、读宽、返回码及扩展长度不含定义每个 BAR 起点或高半角色及消费。 |
| MyOS2:222:U222-01 | 功能坐标、配置选择字和显示前缀可定位同一功能。它们未提供各槽原值及地址或 ROM 消费。 |
| MyOS2:232:U232-01 | 根操作表、读写回调与实参和返回消费确定调用路径。当前门要求功能内配置槽与实际地址含义。 |
| MyOS2:234:U234-01 | C/V/D1/D2 扩展能力头的标识、长度和下一偏移属于独立坐标及消费者。 |
| MyOS2:235:U235-01 | PCIe 能力起点及三个有名链路寄存器用于速率与宽度。当前门取 PCI 配置基本头的地址槽角色、双字和 ROM。 |

U236-01 维持技术待证。实物归属须另授指定构建、PCI 功能及同次观察，取得该功能头型、槽号、原字角色与存在性、搭档或扩展 ROM 和直接消费者的类型、数值与用途。blocks_bounded_source_model=false，blocks_real_execution_inference=true，author_closed=false。

## 第 236 批逐限定 ID 签词

| 限定 ID | 本次签词 | 前序签词或来源 | I235 / AD235 原行或首笔 | D236 原行 | 复核依据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 469 / 552 | 42 | I235 六列原签 cedd02ed7d01 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 470 / 553 | 43 | I235 六列原签 2edd8dffbffb |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 471 / 554 | 44 | I235 六列原签 d6620372e5b7 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 472 / 555 | 45 | I235 六列原签 66a213bee9b0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 473 / 556 | 46 | I235 六列原签 ab2c6b809216 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 474 / 557 | 47 | I235 六列原签 2d5b03fc0a2c |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 475 / 558 | 48 | I235 六列原签 f6082b26ec09 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 476 / 559 | 49 | I235 六列原签 ffc226f2c439 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 477 / 560 | 50 | I235 六列原签 956edd035a58 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 478 / 561 | 51 | I235 六列原签 5a195d65706d |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 479 / 562 | 52 | I235 六列原签 8caf9399b4d2 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 480 / 563 | 53 | I235 六列原签 0a11b5ac8231 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 481 / 564 | 54 | I235 六列原签 a9743cd41cd3 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 482 / 565 | 55 | I235 六列原签 3571b8a01b17 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 483 / 566 | 56 | I235 六列原签 b11b0352fb37 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 484 / 567 | 57 | I235 六列原签 f2c218b3bc79 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 485 / 568 | 58 | I235 六列原签 4b0ac62a83da |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 486 / 569 | 59 | I235 六列原签 dd0f1a9ceb09 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 487 / 570 | 60 | I235 六列原签 75d0fdec56bf |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 488 / 571 | 61 | I235 六列原签 45e6fd7e0cda |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 489 / 572 | 62 | I235 六列原签 d6fb627d6dc9 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 490 / 573 | 63 | I235 六列原签 c4678fe8e1aa |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 491 / 574 | 64 | I235 六列原签 8b0b7b8a52e5 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 492 / 575 | 65 | I235 六列原签 3e64ba2e7cfd |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 493 / 576 | 66 | I235 六列原签 3a1677722f23 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 494 / 577 | 67 | I235 六列原签 2b856f395722 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 495 / 578 | 68 | I235 六列原签 800bae18fadb |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 496 / 579 | 69 | I235 六列原签 0467dd1cefcd |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 497 / 580 | 70 | I235 六列原签 7f526c308d39 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 498 / 581 | 71 | I235 六列原签 236abdaa1b03 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 499 / 582 | 72 | I235 六列原签 a33d653f99e7 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 500 / 583 | 73 | I235 六列原签 44683ff7c903 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 501 / 584 | 74 | I235 六列原签 6a82c05f3a70 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 502 / 585 | 75 | I235 六列原签 1eec3ee6e085 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 503 / 586 | 76 | I235 六列原签 5e9d0855b555 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 504 / 587 | 77 | I235 六列原签 299414e670ab |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 505 / 588 | 78 | I235 六列原签 8f41013db181 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 506 / 589 | 79 | I235 六列原签 55355ef17dff |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 507 / 590 | 80 | I235 六列原签 90efa46ac0b4 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 508 / 591 | 81 | I235 六列原签 bf4e07cd8757 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 509 / 592 | 82 | I235 六列原签 b6c78580f5ee |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 510 / 593 | 83 | I235 六列原签 bae555f4d6eb |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 511 / 594 | 84 | I235 六列原签 eca5a7395b01 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 512 / 595 | 85 | I235 六列原签 29901e773029 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 513 / 596 | 86 | I235 六列原签 6ebcee116384 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 514 / 597 | 87 | I235 六列原签 6a12615b3ad3 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 515 / 598 | 88 | I235 六列原签 0f60a7a63cf9 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 516 / 599 | 89 | I235 六列原签 dbd67841eb98 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 517 / 600 | 90 | I235 六列原签 6562fa3e786b |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 518 / 601 | 91 | I235 六列原签 08e2f739ed51 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 519 / 602 | 92 | I235 六列原签 e626be3a5354 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 520 / 603 | 93 | I235 六列原签 886c2813d4d1 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 521 / 604 | 94 | I235 六列原签 b074ed40b0b4 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 522 / 605 | 95 | I235 六列原签 67ce9404b125 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 523 / 606 | 96 | I235 六列原签 d04aa1cee2f3 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 524 / 607 | 97 | I235 六列原签 b376720c2f78 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 525 / 608 | 98 | I235 六列原签 8ee7d8a046fe |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 526 / 609 | 99 | I235 六列原签 da2c21504600 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 527 / 610 | 100 | I235 六列原签 e889ec42693f |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 528 / 611 | 101 | I235 六列原签 7a5933984527 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 529 / 612 | 102 | I235 六列原签 7dd49fe99127 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 530 / 613 | 103 | I235 六列原签 7d27dc3f2982 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 531 / 614 | 104 | I235 六列原签 93b236954d50 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 532 / 615 | 105 | I235 六列原签 1afc96cfa608 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 533 / 616 | 106 | I235 六列原签 e38932fa0797 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 534 / 617 | 107 | I235 六列原签 360851adf157 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 535 / 618 | 108 | I235 六列原签 d037ebed18fd |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 536 / 619 | 109 | I235 六列原签 6cd36074240e |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 537 / 620 | 110 | I235 六列原签 7dce468323a0 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 538 / 621 | 111 | I235 六列原签 1b9f8c12fac9 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 539 / 622 | 112 | I235 六列原签 0a6599f8b2b9 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 540 / 623 | 113 | I235 六列原签 b622fab8fb9d |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 541 / 624 | 114 | I235 六列原签 116192654976 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 542 / 625 | 115 | I235 六列原签 68dd2a8dfa51 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 543 / 626 | 116 | I235 六列原签 1748b04bf3c5 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 544 / 627 | 117 | I235 六列原签 c7ef22f4875d |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 545 / 628 | 118 | I235 六列原签 53a89994055e |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 546 / 629 | 119 | I235 六列原签 9e0782913d0c |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 547 / 630 | 120 | I235 六列原签 cb30693944c5 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 548 / 631 | 121 | I235 六列原签 63e68dcdcbc7 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 549 / 632 | 122 | I235 六列原签 3ea245113b66 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 550 / 633 | 123 | I235 六列原签 8443096868bc |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 551 / 634 | 124 | I235 六列原签 83e6c89839b5 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 552 / 635 | 125 | I235 六列原签 357f6eeea174 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 553 / 636 | 126 | I235 六列原签 fae4ee58abd7 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 554 / 637 | 127 | I235 六列原签 a2f4f2cf765e |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 555 / 638 | 128 | I235 六列原签 954dc7aed8bb |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 556 / 639 | 129 | I235 六列原签 aa0c9bdb1fb0 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 557 / 640 | 130 | I235 六列原签 d6dcb5f1a64d |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 558 / 641 | 131 | I235 六列原签 4529795241b0 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 559 / 642 | 132 | I235 六列原签 e106d7bcaf4f |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 560 / 643 | 133 | I235 六列原签 ee3d162fcbc5 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 561 / 644 | 134 | I235 六列原签 590d36288d2d |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 562 / 645 | 135 | I235 六列原签 ea8811d0dbbc |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 563 / 646 | 136 | I235 六列原签 ed409baf67a2 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 564 / 647 | 137 | I235 六列原签 c9be8fa79e69 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 565 / 648 | 138 | I235 六列原签 0518fa1e937b |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 566 / 649 | 139 | I235 六列原签 7e9442c18e8b |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 567 / 650 | 140 | I235 六列原签 f38d124c509f |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 568 / 651 | 141 | I235 六列原签 1b90eaf22af0 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 569 / 652 | 142 | I235 六列原签 28e93ecb6404 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 570 / 653 | 143 | I235 六列原签 344b627c89b9 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 571 / 654 | 144 | I235 六列原签 bdd6adabf6ef |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 572 / 655 | 145 | I235 六列原签 5197f40c1893 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 573 / 656 | 146 | I235 六列原签 6e63deb7726c |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 574 / 657 | 147 | I235 六列原签 ce698df687ff |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 575 / 658 | 148 | I235 六列原签 d37e5206408c |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 576 / 659 | 149 | I235 六列原签 b35354ab286e |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 577 / 660 | 150 | I235 六列原签 60ec09fe000c |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 578 / 661 | 151 | I235 六列原签 a81091b9eb1b |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 579 / 662 | 152 | I235 六列原签 f0a330049c4c |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 580 / 663 | 153 | I235 六列原签 df36214df864 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 581 / 664 | 154 | I235 六列原签 d5d6b23095e3 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 582 / 665 | 155 | I235 六列原签 4c57cd1e6cba |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 583 / 666 | 156 | I235 六列原签 4e0f40ee6d2a |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 584 / 667 | 157 | I235 六列原签 21fa9f1afbe9 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 585 / 668 | 158 | I235 六列原签 5da03467cd25 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 586 / 669 | 159 | I235 六列原签 01346229442d |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 587 / 670 | 160 | I235 六列原签 6e10d9acc100 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 588 / 671 | 161 | I235 六列原签 36c13c9b04fd |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 589 / 672 | 162 | I235 六列原签 0a9618a07803 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 590 / 673 | 163 | I235 六列原签 b3e4b2b9dad7 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 591 / 674 | 164 | I235 六列原签 66869927649d |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 592 / 675 | 165 | I235 六列原签 6a44b67c5dba |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 593 / 676 | 166 | I235 六列原签 9676a499a144 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 594 / 677 | 167 | I235 六列原签 ceb14dcb1d9f |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 595 / 678 | 168 | I235 六列原签 32cac1fd67c1 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 596 / 679 | 169 | I235 六列原签 87a2959466d3 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 597 / 680 | 170 | I235 六列原签 112dea6e3575 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 598 / 681 | 171 | I235 六列原签 4545e3c98c8b |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 599 / 682 | 172 | I235 六列原签 9db07e22c4b9 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 600 / 683 | 173 | I235 六列原签 99c43c8a7d89 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 601 / 684 | 174 | I235 六列原签 28c09f84fef2 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 602 / 685 | 175 | I235 六列原签 648dfd73f2b8 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 603 / 686 | 176 | I235 六列原签 71be6bcec129 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 604 / 687 | 177 | I235 六列原签 1a36291c4fc7 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 605 / 688 | 178 | I235 六列原签 6b0f7088d00f |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 606 / 689 | 179 | I235 六列原签 df1d4d220023 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 607 / 690 | 180 | I235 六列原签 923169b1f761 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 608 / 691 | 181 | I235 六列原签 a31f0ee83009 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 609 / 692 | 182 | I235 六列原签 4e6bce3a48e3 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 610 / 693 | 183 | I235 六列原签 5ad08ba9f171 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 611 / 694 | 184 | I235 六列原签 9a73f3ac6b39 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 612 / 695 | 185 | I235 六列原签 5740a36a4de0 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 613 / 696 | 186 | I235 六列原签 87ae02907ef7 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 614 / 697 | 187 | I235 六列原签 bee4915967cc |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 615 / 698 | 188 | I235 六列原签 79efc3482744 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 616 / 699 | 189 | I235 六列原签 014bd20e7fc1 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 617 / 700 | 190 | I235 六列原签 2ef955dabd5c |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 618 / 701 | 191 | I235 六列原签 b85f57cebded |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 619 / 702 | 192 | I235 六列原签 151b92e33ac2 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 620 / 703 | 193 | I235 六列原签 9ea888de0cd6 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 621 / 704 | 194 | I235 六列原签 70e8f25cb505 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 622 / 705 | 195 | I235 六列原签 c6784112a418 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 623 / 706 | 196 | I235 六列原签 048db2477972 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 624 / 707 | 197 | I235 六列原签 c7699480e0d7 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 625 / 708 | 198 | I235 六列原签 4775a89e8ee5 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 626 / 709 | 199 | I235 六列原签 e94791db9672 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 627 / 710 | 200 | I235 六列原签 b56e5b0fe0c2 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 628 / 711 | 201 | I235 六列原签 0a6647175028 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 629 / 712 | 202 | I235 六列原签 0bca54130011 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 630 / 713 | 203 | I235 六列原签 62e4559526b2 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 631 / 714 | 204 | I235 六列原签 eddca9b351aa |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 632 / 715 | 205 | I235 六列原签 34bcb5371ac4 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 633 / 716 | 206 | I235 六列原签 c44a02080bae |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 634 / 717 | 207 | I235 六列原签 77e5b644a8e8 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 635 / 718 | 208 | I235 六列原签 035158111afa |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 636 / 719 | 209 | I235 六列原签 4d396a1479cb |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 637 / 720 | 210 | I235 六列原签 217279859aac |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 638 / 721 | 211 | I235 六列原签 e092c655e3d0 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 639 / 722 | 212 | I235 六列原签 6c88b92ab39f |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 640 / 723 | 213 | I235 六列原签 7a6f87b9ff21 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 641 / 724 | 214 | I235 六列原签 f12c1639a359 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 642 / 725 | 215 | I235 六列原签 12a59ffe84f6 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 643 / 726 | 216 | I235 六列原签 4f89ecb4869c |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 644 / 727 | 217 | I235 六列原签 b1d53ad9482f |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 645 / 728 | 218 | I235 六列原签 375af188d221 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 646 / 729 | 219 | I235 六列原签 dd33f11e0468 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 647 / 730 | 220 | I235 六列原签 62aa2440952a |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 648 / 731 | 221 | I235 六列原签 02fea9238fdc |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 649 / 732 | 222 | I235 六列原签 cd02349647ca |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 650 / 733 | 223 | I235 六列原签 1edf2d7d9372 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 651 / 734 | 224 | I235 六列原签 c71e45911033 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 652 / 735 | 225 | I235 六列原签 4c05a1e80d56 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 653 / 736 | 226 | I235 六列原签 dab11ef0ca0c |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 654 / 737 | 227 | I235 六列原签 5109e7e1ebde |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 655 / 738 | 228 | I235 六列原签 22f0bb5f7f5b |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 656 / 739 | 229 | I235 六列原签 bef8cf80493f |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 657 / 740 | 230 | I235 六列原签 5e3b4032050b |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 658 / 741 | 231 | I235 六列原签 e0aaf4bb35f6 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 659 / 742 | 232 | I235 六列原签 896edb93a6d8 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | 660 / 743 | 233 | I235 六列原签 fc0493d6393d |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | 661 / 744 | 234 | I235 六列原签 8d29c9f389d4 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | 662 / 745 | 235 | I235 六列原签 534a08343c36 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | 663 / 746 | 236 | I235 六列原签 a3c8ab7b1cc3 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | 664 / 747 | 237 | I235 六列原签 891c467d11da |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | 665 / 748 | 238 | I235 六列原签 bf497478dcd3 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | 666 / 749 | 239 | I235 六列原签 a99399e83938 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | 667 / 750 | 240 | I235 六列原签 8e25b2c28dd5 |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | 668 / 751 | 241 | I235 六列原签 209d2ef84383 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | 669 / 752 | 242 | I235 六列原签 3de1f1c77be0 |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | 670 / 753 | 243 | I235 六列原签 2be006166a27 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | 671 / 754 | 244 | I235 六列原签 a96901d6e692 |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | 672 / 755 | 245 | I235 六列原签 c1b75de380fd |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭 | 673 / 756 | 246 | I235 六列原签 bdfe19bde57e |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证 | 674 / 757 | 247 | I235 六列原签 f3ad623afd3f |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 维持已闭 | 675 / 758 | 248 | I235 六列原签 413d2e4c0ca3 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 维持已闭 | 676 / 759 | 249 | I235 六列原签 f3b8fbc80b85 |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证 | 677 / 760 | 250 | I235 六列原签 72d67deeae4d |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭 | 维持已闭 | 678 / 761 | 251 | I235 六列原签 5cb2847e3c22 |
| MyOS2:234:U234-01 | 维持技术待证 | 维持技术待证 | 679 / 762 | 252 | I235 六列原签 3b905909a433 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持已闭 | 本次签闭 | 680 / 763 | 253 | I235 六列原签 55068b05c3e9 |
| MyOS2:235:U235-01 | 维持技术待证 | 本批新增技术待证 | 681 / 764 | 254 | I235 六列原签 a2e9182bcd70 |
| MyOS2:236:U236-01 | 本批新增技术待证 | 作者具名首登 | FIRST236.L10 | 441–461 | 85 门 284 原判据，C306.L448 与两图三案首笔 |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 本批新增开放文档 | 独审具名首退 | R236-01-first-review.json · 5f3beaee95c2 | 459 / 27 | C306.L450 单行登记缺席，首笔 L6429–6443 已有 |

D00-236 单独签 OPEN。作者冻结 128/0/86/214，独审后 128/1/86/215。四数依次为已闭文档、开放文档、技术待证、限定 ID 总数。

## 规范、同轮原件与原生用量

Owner 在 X17 原生轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b、序号 4706 授权推进 236–240，240 完成后依原令交接。核至本席署名前，所查原处没有后续用户变更。工作令第 30、31 条适用。X17 01a291e4-a608-7b33-b178-45ff34624829 唯一协调、采纳和发表，客户端 gpt-6.3-astra / ultra。作者与独审均沿用现有订阅。

| 项 | 逻辑文件 · 固定版 | 实读行 | 全文 / 段 SHA | 本人原生返回 |
| --- | --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md · 1f153e2b6b2f | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 39/44/49 |
| 2 | agent-workspace/README.md · 1f153e2b6b2f | L1–52 | 3eacc59b473a / 3eacc59b473a | 49/54 |
| 3 | agent-workspace/conventions.md · 1f153e2b6b2f | L1–63 | 78cf52c177ed / 78cf52c177ed | 54 |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md · 1f153e2b6b2f | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 54 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md · 1f153e2b6b2f | L1–108 | 87611ad53e68 / 87611ad53e68 | 54 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md · 1f153e2b6b2f | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 54/59 |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md · 1f153e2b6b2f | L1–45 | 3c4665950f27 / 3c4665950f27 | 59 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md · 1f153e2b6b2f | L1–79 | a60f26834a71 / a60f26834a71 | 59 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md · 1f153e2b6b2f | L1–68 | 4170527390d2 / 4170527390d2 | 59 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md · 1f153e2b6b2f | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 59 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md · 1f153e2b6b2f | L1–65 | 256e51a561a5 / 256e51a561a5 | 59 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md · 1f153e2b6b2f | L1–68 | 94610f2cbccc / 94610f2cbccc | 59/64 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md · 1f153e2b6b2f | L1–140 | b48ecd092860 / b48ecd092860 | 64 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md · 1f153e2b6b2f | L1–59 | 078c013e797e / 078c013e797e | 64 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md · 1f153e2b6b2f | L1–67 | 15df133f06ce / 15df133f06ce | 64/69 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md · 1f153e2b6b2f | L1–122 | 5663f6a293fe / 5663f6a293fe | 69 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md · 016ab9422da4 | L1–17 | 747381e11a89 / 747381e11a89 | 69 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md · 590e4eb16508 | L1–35 | d93ef66c34dc / d93ef66c34dc | 69/74 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md · 590e4eb16508 | L1–33 | 2895ff5b585b / 2895ff5b585b | 74 |
| 20 | current/behavior-guidance-entry.md · b234c6c91a2e | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 74 |
| 21 | agent-guidance/model-registry.md · b234c6c91a2e | L1–94 | d028276fd654 / d028276fd654 | 74/79 |
| 22 | README.md · 273f02080353 | L1–44 | 6470d9888f7e / 6470d9888f7e | 79 |
| 23 | commands/receive-mnemosyne-handoff.md · 273f02080353 | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 79 |
| 24 | current/human-approved-spec.md · 273f02080353 | L186–205 | 6565dda20b88 / 2bdde7d5727a | 79 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md · 273f02080353 | L445–595 | 44623fc0b5cd / cac638b16b60 | 79/84 |
| 26 | 07-review-kit.tar.gz!README.md · 590e4eb16508 | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 84 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md · 590e4eb16508 | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 84 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md · 590e4eb16508 | L1–572 | c875594cc212 / c875594cc212 | 84/89/94/99 |

共 28 项，按 13 段逐一完整接收。本人末段序号 99，另次确认 104，读账短12 77528f8fe5a9。作者末段 100，另次确认 105，本人首次 G00 独立返回 227。

| 同轮固定件 | 固定版 / Blob | 本人实读窗、原生序号及原窗 SHA |
| --- | --- | --- |
| C306 | 1f153e2b6b2f / 6e4015e08eef | L1–260 · 120 · a051e9a02930、L261–550 · 125 · 6ca487eb791a |
| AD235 | 1f153e2b6b2f / c147150955a2 | L1–370 · 130 · 06699f38d9b5、L371–630 · 135 · aae77b70693c、L631–834 · 140 · 9f05374c1209 |
| K235 | 1f153e2b6b2f / 841bb6698bf1 | L1–184 · 140 · ea89e41a3d29 |

P1 逐件审查公开路径及凭据形态。P2、P6 已对回固定源码内原引。P7 登记待证原门，P8 对发表字节冻结。P9 选核 1/2/3/4/5/7/8/9/11/13。第 6 项外部技术断言为零，第 10 项源码差分为零，第 12 项新增六个常规文件。完整本地 P9、项目运行和真实 I/O 均为 NOT_RUN。

P13 署名前本人原生计数事件 473，UTC 2026-12-26T11:16:55.233Z，事件正文短12 ce89e09d6c31。输入、其中缓存、输出、其中推理、总计依次为 7429333/7038851/32155/4322/7461488，最近一笔同序为 162297/161509/234/0/162531。已见单次最高输入 235432，事件所报窗口 258400。作者 M236 的事件 411 及短12 782fc09bf7f3 已核本人原笔。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-236　01a2b203-d90b-73c1-b5e8-184a87518297　gpt-6.2-astra / max　UNATTESTED　2026-12-26T19:19:16.089+08:00（上海）。
