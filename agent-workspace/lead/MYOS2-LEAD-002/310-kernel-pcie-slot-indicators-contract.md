---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-SLOT-INDICATORS-240
batch: 240
contract_number: 310
phase: 2
record_type: kernel_pcie_slot_indicators_contract
evidence_class: 固定源码、普通整数与具名原件
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-240
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-240
designer_task_id: 01a2b2d1-4be1-7d71-a3f9-b5c01c787110
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T23:05:38.511016+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 543c9318f48f
previous_release_short12: cbee12f2797d
adopted_review_sha256_short12: 695621c57499
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2b1e6-6634-76b0-8e4b-093e7e191f5b
execution_status: READY_FOR_DISPATCH_AFTER_MAINLINE_READBACK
activation: 239 裁定、检查点与 310 实际发表回读后由 X17 另派
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/309-kernel-pcie-payload-read-request-sizes-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-pme-state-fields238-reviewed-pcie-payload-read-request-sizes239.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/access.c
- I239、首退两件及各自定位补签、FIRST239、独审交回、主线采纳、两份 G04 与作者停笔
- 66 份初发 D 及按下表定位的原图和签词、本人 28 项规约
source_versions: 逻辑原件按固定提交、路径、Blob、SHA 或具名原字节识别。
source_ranges: 物理行自 1 起，保留原行尾。值摘要为保留原顺序的 UTF-8 紧凑 JSON。
open_questions:
- R239-01、R239-02 和 D00-239 待后继独审分别具名补判。
- 89 个限定技术门仍依各自原判据待证。插槽的真实读数和直接消费者须另有同源证据。
---

# 310　PCIe 物理插槽号、双指示灯与在位状态

维护者核对插槽记录时，需要知道报告的是哪个物理槽、哪些指示灯在能力字中声明存在，以及状态字里的“当前在位”和“在位变化”各取什么值。第 240 批用同一传统 PCIe 能力下的三个给定整数回答这三个问题。控制字可以说明所见控制编码的含义，实物灯态、变化方向及热插拔动作均须各自的原始观察。

## 授权、上一批实况与本窗停点

Owner 在 X17 原生轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b、序号 4706、上海 2026-12-26 18:29:56.470 直接发令“你继续推进下一个5批任务，完成第240批后按原令办理新老对话交接。” 本席签前核过原处最新后决。X16 原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 定每次五批、每满二十批实际交接，至 300 或全部分析提前完成即止。工作令 §30、§31，阶段 2，只用现有订阅。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED）唯一协调及发表。后台作者 gpt-6.2-sol / max，独审与设计各为 gpt-6.2-astra / max，以实际派单署名。

239 作者 MYOS2-LEAD-002-CODEX-EXEC-99（01a2b2a5-35a5-77d3-b84c-e9d409838023，gpt-6.2-sol / max，UNATTESTED）在上海 22:01:36 亲取首次 G00，原生 229。执行 543c9318f48f 的唯一父 4d0667cc35aa，原树 2758 项逐项保全，新树 2764 项，仅增六个常规文件 1141183 B。PR16 的 issue 评论/行评/reviews 为 76/0/1；PR17 从 479/0/30 到 480/0/30。两 PR 翻至空页，原定评 217→218，正/负标记由 806/2451 到 807/2450。X17 22:23:56、作者 22:25:47 各自 G04，作者 22:26:28.351950 具名停写，原回读 4916c559f209。两次均核活动及固定 Contents、API Blob 和冻结字节。[239 正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8095224949)

独审 MYOS2-LEAD-002-CODEX-REVIEW-239（01a2b2bf-6693-7d20-8b71-b98ad239c7ac，gpt-6.2-astra / max，UNATTESTED）22:44:57.831098 签 I239。X17 已采纳 PASS_BOUNDED_SOURCE_MODEL 及正式 RETURN_DOCUMENTATION。作者与独审 P6 各 19/19/0。R239-01、R239-02 开放，D00-239 于 22:44:57.831088 单独签 OPEN；本次签闭 0 项。按“已闭文档/开放文档/技术待证/限定 ID 总数”，作者冻结 131/0/89/220，审后 131/2/89/222。D00 单计。

239 裁定、检查点、310 合同实际发表回读前为本窗 3/5、本代 18/20、X17=18，成立后为 4/5、19/20、X17=19。240 仍在本令，实派作者才用序号 100。当前两执行角色 UNASSIGNED，首次 G00 NOT_TAKEN，首项 NOT_STARTED，结果目录 NOT_CREATED，业务写者 0。240 的裁定、检查点和 241 合同真实发表回读后才计 5/5、20/20、X17=20。核各席收尾、停笔和无在途，按原令实际交接；241 在派作者前 HOLD_UNTIL_OWNER_RESUMES。历史 C12=9、C13=1、X14=22、X15=10、X16=20。若尚有分析，260、280 同样交接。

## 固定原件和签名

| 别名 | 逻辑原件 | 提交或身份 / Blob | B/LF/CR/TAB/SHA | 原签定位（上海） |
| --- | --- | --- | --- | --- |
| C309 | [agent-workspace/lead/MYOS2-LEAD-002/309-kernel-pcie-payload-read-request-sizes-contract.md](https://github.com/08822407d/MyOS2/blob/cbee12f2797d/agent-workspace/lead/MYOS2-LEAD-002/309-kernel-pcie-payload-read-request-sizes-contract.md) | cbee12f2797d / 0cc877dd00fd | 62947/502/0/0/9ce8ca5e813b | L502 |
| AD238 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md](https://github.com/08822407d/MyOS2/blob/cbee12f2797d/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md) | cbee12f2797d / ed77eb4c1c32 | 89195/907/0/0/9a044d4c0c0b | L85–907 内嵌 I238；末签 L907 |
| K238 | [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-pme-state-fields238-reviewed-pcie-payload-read-request-sizes239.md](https://github.com/08822407d/MyOS2/blob/cbee12f2797d/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-pme-state-fields238-reviewed-pcie-payload-read-request-sizes239.md) | cbee12f2797d / 9b382b72b744 | 13351/187/0/0/4875dffded8e | 全文 L1–187 |
| M239 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md](https://github.com/08822407d/MyOS2/blob/543c9318f48f/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md) | 543c9318f48f / 160ea92f5665 | 91213/211/0/0/b888f2886a6f | L165 · 22:18:24.671932 |
| T239 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md](https://github.com/08822407d/MyOS2/blob/543c9318f48f/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md) | 543c9318f48f / 7d4f9893a0dd | 78938/194/0/0/5468344e1dc2 | L58 · 22:18:24.314626 |
| A239 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/543c9318f48f/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml) | 543c9318f48f / 2e0deb527e86 | 69373/240/0/0/945134c621c6 | L83 · 22:06:00.280840 |
| B239 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot](https://github.com/08822407d/MyOS2/blob/543c9318f48f/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot) | 543c9318f48f / fa95e1935292 | 95754/270/0/0/8d297dad611a | L83 · 22:06:00.315382 |
| D239 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/543c9318f48f/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml) | 543c9318f48f / 89b0ab70df72 | 700218/901/0/0/d58db525a9a0 | L901 · 22:18:24.178728 |
| E239 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md](https://github.com/08822407d/MyOS2/blob/543c9318f48f/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md) | 543c9318f48f / 9f64ba60c289 | 105687/409/0/40/507ace2629ea | L107 · 22:18:24.492886 |
| I239 | 采纳的独审原件，待从 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md 的实际发表对象定位 | 具名原件 / 27211e8aa09a | 96396/805/0/0/695621c57499 | L805 |
| FIRST239 | U239-first-record.json | 具名原件 / 461ffe8a34ce | 395888/20207/0/0/458ff75dbc2d | L20197–20206 |
| RET239-1 | R239-01-first-review.json | 具名原件 / 10a33cce6a1c | 3234/103/0/0/2ad44456e4cf | 首签 22:32:21.950 |
| LOC239-1 | R239-01-native-locator.json | 具名原件 / d8d95d645b3f | 806/20/0/0/1e11f1863003 | 定位补签 22:36:55.057 |
| RET239-2 | R239-02-first-review.json | 具名原件 / 17c4005db9d5 | 19559/899/0/0/d1877042545e | 首签 22:38:31.780 |
| LOC239-2 | R239-02-native-locator.json | 具名原件 / b12b4fb23be1 | 1202/31/0/0/fba6d5be8cff | 定位补签 22:38:54.308 |

I238 在 AD238 中唯一出现，零起字节 3780；内 L1–823 对应外 L85–907，内签 L823。240 实派作者须从实际新 lead 打开 310、同轮 AD239（含 I239.L1–805）和 K239 全文，实测 I239 的唯一嵌入、零起偏移、内外物理行与内签。AD239、K239 的新提交及其 Blob 在本设计签时尚待实际发表。后续按实物填入。

## 三个寄存器的解释规则

题给同一 PCIe 功能、传统能力 ID 0x10、起点 0x60，题设已独立确认 Slot Implemented。S 是起点加 0x14 的无符号 32 位 Slot Capabilities，C 是加 0x18 的无符号 16 位 Slot Control，Z 是加 0x1a 的无符号 16 位 Slot Status，对应 0x74、0x78、0x7a。三槽各自有存在位；∅ 为未提供，0 为有效原字。这里不读取设备。PDS/PDC 只给本字的一对位，不能从单一样本判定插入、拔出、时间顺序或边沿次数。

A 独立按掩码和移位，B 对 S、C、Z 原字独立作整除和取余，再以各自三个固定命名常量反查。PSN = (S >> 19) & 8191；AIP/PIP 为 S 的第 3/4 位。注意控制码为 C 第 7:6 位，电源控制码为 C 第 9:8 位。两表各自命名 1/2/3 为 ON/BLINK/OFF，0 在这两组三个常量中无名。REG.L614–616 的电源控制器是另一个字段，其零值不可移作指示灯名。PDS、PDC 为 Z 第 6、3 位。显示 ABSENT 指能力位为假；UNNAMED_ZERO 指能力为真且看到了控制零码。两词是本合同对资料的分类。设备真实发光、在位历史和配置写入均在本题以外。

| 边 | A 有序源 → 终点 | B 有序源 → 终点 | 结果型 | 输出条件 | 定义槽 |
| --- | --- | --- | --- | --- | --- |
| E01 | s → slot | cap32 → physical_number | u13 | S 有字，取高十三位。 | Q06 |
| E02 | s → has_a | cap32 → attention_exists | bool | S 有字，取第 3 位。 | Q04 |
| E03 | s → has_p | cap32 → power_exists | bool | S 有字，取第 4 位。 | Q05 |
| E04 | c → ac | control16 → attention_code | u2 | C 有字，取注意控制两位；零也是结果。 | Q08/Q09 |
| E05 | c → pc | control16 → power_code | u2 | C 有字，取电源指示控制两位。 | Q13 |
| E06 | ac → an | attention_code → attention_name | enum | 仅码 1–3 产生其带名枚举。 | Q10–Q12 |
| E07 | pc → pn | power_code → power_name | enum | 仅码 1–3 产生其带名枚举。 | Q14–Q16 |
| E08 | has_a,ac,an → ad | attention_exists,attention_code,attention_name → attention_report | enum | 依下文优先级，逐分支列实际输入。 | Q04/Q08–Q12 |
| E09 | has_p,pc,pn → pd | power_exists,power_code,power_name → power_report | enum | 独立依电源存在位、控制码与其名字。 | Q05/Q13–Q16 |
| E10 | z → current | status16 → presence_level | bool | Z 有字，取 PDS。 | Q19 |
| E11 | z → changed | status16 → presence_changed | bool | Z 有字，取 PDC。 | Q18 |
| E12 | current,changed → pair | presence_level,presence_changed → presence_pair | enum | 两位齐备，按有序真值对作四种文字投影。 | Q18/Q19 |

E08、E09 的有序候选为存在位、原码、名字。存在位为假，只实取存在位，输出 ABSENT。为真且码为 0，只实取存在位、原码，输出 UNNAMED_ZERO。为真且码有名，实取三者，输出该名字。缺存在位，或存在位真但控制未给，结论缺席，实际取数为 0，列守卫检查及缺少的先决。各边每成功产出一次计一次取数，无论该次有几个前驱；实际坐标按上述分支逐个列。false、槽号 0、控制码 0 都是有类型的值。图 B 的实际箭头从第一个候选指向终点，有序属性列全输入；各案属性分别保存候选、实取、守卫、缺席原因、输出与次数。

| 案 | S / C / Z | E01–03 槽号/两能力 | E04–07 两码/两名 | E08–09 两显示 | E10–12 在位/变化/组合 | 本图格/实/缺/取 |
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

| 逐边消费格/取数（各图） | E01 | E02 | E03 | E04 | E05 | E06 | E07 | E08 | E09 | E10 | E11 | E12 | 四数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 全十二案 | 9 | 9 | 9 | 8 | 8 | 6 | 6 | 8 | 9 | 9 | 9 | 9 | 144/99/45/99 |
| V02、V08、V09 | 3 | 3 | 3 | 2 | 2 | 1 | 2 | 2 | 3 | 2 | 2 | 2 | 36/27/9/27 |

V02 检验无控制字时仍能报告一种不具备的指示灯；V08 检验全一噪声、最大槽号和两状态位同时为真；V09 将有效槽号零与注意控制零码分别保存。每个后签原件亲开两份已签图，各自重算这三案 36 格。全量、各案、各边、样本、样本各案/各边均从基础格重建。两种取数方法的原料分别是题给整数，不能从对方画好的格或汇总反推。

## 固定源码、查重与十九个证据槽

本合同技术 P6 为 0/0/0。下表是将来 E240 的十九项查证任务。每项给独立宏的完整定义内原行，保留首 TAB、各原字节及 LF。按真实用途写成命题，另在已签 T240 中逐槽登记其用途和签时。E240 逐槽实际消费对应已签 T240 的键及原窗。原定义、题给输入、后签使用各有独立定位。

| 版本 / 提交 | 逻辑原件 | Blob | B/LF/CR/TAB/SHA |
| --- | --- | --- | --- |
| time / a039d9803ade | REG · mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | 61841/1136/0/2973/2b63a298f700 |
| time / a039d9803ade | ACC · mykernel/drivers/pci/access.c | 155667b09528 | 16936/588/0/735/45685c61f76a |
| direct_master / 265f8a5a04cd | REG · mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | 61841/1136/0/2973/2b63a298f700 |
| direct_master / 265f8a5a04cd | ACC · mykernel/drivers/pci/access.c | 155667b09528 | 16936/588/0/735/45685c61f76a |
| historical_master / e8e60cd19540 | REG · mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | 61841/1136/0/2973/2b63a298f700 |
| historical_master / e8e60cd19540 | ACC · mykernel/drivers/pci/access.c | 155667b09528 | 16936/588/0/735/45685c61f76a |

| 槽 | 完整宏定义 | 定义内单行 | B/LF/CR/TAB/SHA | 用途 | 图中用处 |
| --- | --- | --- | --- | --- | --- |
| Q01 | PCI_CAP_ID_EXP | [225](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L225) | 49/1/0/4/95506c036354 | 传统 PCIe 能力标识 | 三字题设 |
| Q02 | PCI_EXP_FLAGS_SLOT | [485](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L485) | 59/1/0/3/d64a7f906a8a | 合同给定 Slot Implemented；限定槽适用，三原字仍可独立缺席 | 三字题设 |
| Q03 | PCI_EXP_SLTCAP | [585](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L585) | 54/1/0/4/e65790409d52 | Capabilities 的相对偏移 | 能力槽题设 |
| Q04 | PCI_EXP_SLTCAP_AIP | [589](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L589) | 74/1/0/2/907f52082b3a | 注意指示灯存在位 | E02 |
| Q05 | PCI_EXP_SLTCAP_PIP | [590](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L590) | 70/1/0/2/fc0be9183ff1 | 电源指示灯存在位 | E03 |
| Q06 | PCI_EXP_SLTCAP_PSN | [597](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L597) | 67/1/0/2/74ce95560abf | 物理槽号掩码，0 与未知分别表示 | E01 |
| Q07 | PCI_EXP_SLTCTL | [598](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L598) | 49/1/0/4/15f7f92256aa | Control 的相对偏移 | 控制槽题设 |
| Q08 | PCI_EXP_SLTCTL_AIC | [605](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L605) | 70/1/0/3/221a6c4e2a0d | 注意指示灯控制掩码 | E04 |
| Q09 | PCI_EXP_SLTCTL_ATTN_IND_SHIFT | [606](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L606) | 79/1/0/1/a05a7f861e7a | 注意指示灯移位 | E04 |
| Q10 | PCI_EXP_SLTCTL_ATTN_IND_ON | [607](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L607) | 76/1/0/1/554a2a2fe40a | 注意指示灯 ON 原码 | E06 |
| Q11 | PCI_EXP_SLTCTL_ATTN_IND_BLINK | [608](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L608) | 82/1/0/1/8c9a93b0085b | 注意指示灯 BLINK 原码 | E06 |
| Q12 | PCI_EXP_SLTCTL_ATTN_IND_OFF | [609](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L609) | 77/1/0/1/5658e59f7254 | 注意指示灯 OFF 原码 | E06 |
| Q13 | PCI_EXP_SLTCTL_PIC | [610](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L610) | 66/1/0/3/acb4116232f0 | 电源指示灯控制掩码 | E05 |
| Q14 | PCI_EXP_SLTCTL_PWR_IND_ON | [611](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L611) | 72/1/0/1/c46b0b91dc4b | 电源指示灯 ON 原码 | E07 |
| Q15 | PCI_EXP_SLTCTL_PWR_IND_BLINK | [612](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L612) | 78/1/0/1/b3441aa3b75b | 电源指示灯 BLINK 原码 | E07 |
| Q16 | PCI_EXP_SLTCTL_PWR_IND_OFF | [613](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L613) | 73/1/0/1/d16ed84bf756 | 电源指示灯 OFF 原码 | E07 |
| Q17 | PCI_EXP_SLTSTA | [621](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L621) | 48/1/0/4/a604f07e6a2f | Status 的相对偏移 | 状态槽题设 |
| Q18 | PCI_EXP_SLTSTA_PDC | [625](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L625) | 66/1/0/3/7e93e6127876 | 在位变化标志 PDC | E11 |
| Q19 | PCI_EXP_SLTSTA_PDS | [628](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L628) | 64/1/0/3/440397b14f1f | 在位状态 PDS | E10 |

选题查重以完整词按字母、数字和下划线的边界匹配。下表为十四个本题特有字段词的全部命中。固定三版 mykernel 树各 16 处，合计 48 处。旧 lead@cbee12f2797d 和 exec@543c9318f48f 的 agent-workspace 同十四词各 0。第 217、222、232、234–239 批已分别研究基本头、坐标、根配置读、扩展能力头、链路、BAR、桥窗、PM 状态和负载/读请求。239 的 REG.L487/500 是设备能力/控制；本题取 REG.L585/598/621 的插槽能力/控制/状态，按三槽新关系合包。

| 完整词 | time | direct master | historical master | 实际用途 |
| --- | --- | --- | --- | --- |
| PCI_EXP_SLTSTA_PDS | ACC.L442 · 91c409b19e6f | ACC.L442 · 91c409b19e6f | ACC.L442 · 91c409b19e6f | 注释中的拼写 |
| PCI_EXP_SLTSTA_PDS | ACC.L470 · 91c409b19e6f | ACC.L470 · 91c409b19e6f | ACC.L470 · 91c409b19e6f | 注释中的拼写 |
| PCI_EXP_SLTCAP_AIP | REG.L589 · 907f52082b3a | REG.L589 · 907f52082b3a | REG.L589 · 907f52082b3a | 宏定义 |
| PCI_EXP_SLTCAP_PIP | REG.L590 · fc0be9183ff1 | REG.L590 · fc0be9183ff1 | REG.L590 · fc0be9183ff1 | 宏定义 |
| PCI_EXP_SLTCAP_PSN | REG.L597 · 74ce95560abf | REG.L597 · 74ce95560abf | REG.L597 · 74ce95560abf | 宏定义 |
| PCI_EXP_SLTCTL_AIC | REG.L605 · 221a6c4e2a0d | REG.L605 · 221a6c4e2a0d | REG.L605 · 221a6c4e2a0d | 宏定义 |
| PCI_EXP_SLTCTL_ATTN_IND_SHIFT | REG.L606 · a05a7f861e7a | REG.L606 · a05a7f861e7a | REG.L606 · a05a7f861e7a | 宏定义 |
| PCI_EXP_SLTCTL_ATTN_IND_ON | REG.L607 · 554a2a2fe40a | REG.L607 · 554a2a2fe40a | REG.L607 · 554a2a2fe40a | 宏定义 |
| PCI_EXP_SLTCTL_ATTN_IND_BLINK | REG.L608 · 8c9a93b0085b | REG.L608 · 8c9a93b0085b | REG.L608 · 8c9a93b0085b | 宏定义 |
| PCI_EXP_SLTCTL_ATTN_IND_OFF | REG.L609 · 5658e59f7254 | REG.L609 · 5658e59f7254 | REG.L609 · 5658e59f7254 | 宏定义 |
| PCI_EXP_SLTCTL_PIC | REG.L610 · acb4116232f0 | REG.L610 · acb4116232f0 | REG.L610 · acb4116232f0 | 宏定义 |
| PCI_EXP_SLTCTL_PWR_IND_ON | REG.L611 · c46b0b91dc4b | REG.L611 · c46b0b91dc4b | REG.L611 · c46b0b91dc4b | 宏定义 |
| PCI_EXP_SLTCTL_PWR_IND_BLINK | REG.L612 · b3441aa3b75b | REG.L612 · b3441aa3b75b | REG.L612 · b3441aa3b75b | 宏定义 |
| PCI_EXP_SLTCTL_PWR_IND_OFF | REG.L613 · d16ed84bf756 | REG.L613 · d16ed84bf756 | REG.L613 · d16ed84bf756 | 宏定义 |
| PCI_EXP_SLTSTA_PDC | REG.L625 · 7e93e6127876 | REG.L625 · 7e93e6127876 | REG.L625 · 7e93e6127876 | 宏定义 |
| PCI_EXP_SLTSTA_PDS | REG.L628 · 440397b14f1f | REG.L628 · 440397b14f1f | REG.L628 · 440397b14f1f | 宏定义 |

三版 ACC.L442、470 分属带原行注释符的 pcie_capability_read_word（L413–445）和 pcie_capability_read_dword（L448–473）文本；两处均拼写 PDS。它们提供文本搜索命中，缺席输入仍按题给存在位处理。每个版本每个实际用到的文件在本件自己的 inputs_read、source_versions、source_ranges 中列出；同一 SHA 的两处命中保留两个单行定位。十九个宏定义的逐字证据与搜索导航分开登记。

## 两笔退回分别补证、分别签判

R239-01 的旧时序。RET239-1 在上海 22:32:21.950 具名首退，LOC239-1 保留原笔物理第 175 行及其含尾摘要 2f6505184d26，补签指回原生 ordinal 174、UTC 14:31:20.962、事件 3e94d89a7503。C309.L401 是唯一真实观察条件，L403 是比较，L405 为首登实施，L425 为制作次序，L69 为 Owner 原令。A239、B239 各自 L25 已在图头列 MyOS2:239:U239-01，原行摘要 de09331fa20d、c5928b196c6e；两份 L83 早签为 22:06:00.280840 / 22:06:00.315382（作者返回 263）。首次合法登记 FIRST239.L2、10、20197–20206，22:13:13.491278（作者返回 380），原签值 254e58f72c22。D239.L880–900 是有序 20 字段的独立根，值摘要 e2678aee322b，D239.L901 末签 22:18:24.178728。I239.L78、80、86、433、751、752、755、805 给判据、关联及原签。两图先列编号是历史文档偏差。技术门本身继续成立。

D240 的 R239-01 补正块另取原笔、定位补签、两图、首登、D239 及独审。记录原件每处身份、时刻、原键、字节窗摘要及对应规范。按 239 当时的界限，逐初发根重开 88 门、1148 个直属原值和 299 个原比较键，核 FIRST239.first_comparison 的每一项、两图三案的 72 个实际格，以及首笔与 D239 的 20 个字段。每个选案按两图原格、真实箭头或定义、坐标和终点复验；A/B 各为 144/96/48/96，V03、V06、V11 各图合计 36/25/11/25。分别核初发时比较、239 当前保留技术门、240 本题的比较。在 240 初签 A/B 的题头、open_questions、正文、节点和注释中只写未编号的观察条件。另次回读初签两物并检查全文。240 实派独审复核两图到首笔的真实时序、239 的实补及 240 的原笔后，可对 R239-01 单独签 CLOSED，否则单列 OPEN 与所缺证据。作者只记补正完成的证据。

R239-02 的旧消费。RET239-2 在上海 22:38:31.780 具名首退。LOC239-2 补签载明 107 是早先发令全文预读，实际 E 的具体证据在 201（0eafb094ec04）、236（ab2b84c41dc5），十九槽独核在 274（b01a50a44d14）。C309.L152、193、419、425 与 I239.L82、84、86、220–242、753、755、805 为规范和签判。旧 E239.L94 的 Q01–Q19 各只有 definition、window、claim、symbol、contract、link，E239.L28–59 的来源目录未列 T239；L93 为图样本，L105 为 P6。T239 自身 L52 已有十九项真实用途，T239.L58、E239.L107 分别署于 22:18:24.314626、22:18:24.492886。旧十九个引文的独立判定均保留。

| 旧槽/符号 | 旧定义/逐字原窗 SHA | E239 块/标签/引文 | T239.L52 实际键/值摘要 | A239、B239 实际消费键 |
| --- | --- | --- | --- | --- |
| Q01 PCI_CAP_ID_EXP | REG.L225 / REG.L225 · 95506c036354 | L159–166 / L163 / L165 | Q01 · cdf0a3bc7d16 | A.L34 /consumption_index/contract_assumptions_and_expected_counts / B.L34 /consumption_index/contract_assumptions_and_expected_counts |
| Q02 PCI_EXP_DEVCAP | REG.L487 / REG.L487 · 70886ad0fea8 | L168–175 / L172 / L174 | Q02 · 3d991f642469 | A.L34 /consumption_index/contract_assumptions_and_expected_counts / B.L34 /consumption_index/contract_assumptions_and_expected_counts |
| Q03 PCI_EXP_DEVCAP_PAYLOAD | REG.L488 / REG.L488 · fa7c333e08fc | L177–184 / L181 / L183 | Q03 · 368629d2c42a | A.L41 /edge_definitions/E01 / B.L41 /edge_definitions/E01 |
| Q04 PCI_EXP_DEVCTL | REG.L500 / REG.L500 · 2557c863e66f | L186–193 / L190 / L192 | Q04 · c7c703f1f060 | A.L34 /consumption_index/contract_assumptions_and_expected_counts / B.L34 /consumption_index/contract_assumptions_and_expected_counts |
| Q05 PCI_EXP_DEVCTL_PAYLOAD | REG.L506 / REG.L506 · debcb79dfa2a | L195–202 / L199 / L201 | Q05 · 5d9283e1e07f | A.L43 /edge_definitions/E03 / B.L43 /edge_definitions/E03 |
| Q06 PCI_EXP_DEVCTL_PAYLOAD_128B | REG.L507 / REG.L507 · 6f2869ed766e | L204–211 / L208 / L210 | Q06 · 7a62d3426bb4 | A.L44 /edge_definitions/E04 / B.L44 /edge_definitions/E04 |
| Q07 PCI_EXP_DEVCTL_PAYLOAD_256B | REG.L508 / REG.L508 · 14529c473e9c | L213–220 / L217 / L219 | Q07 · 7d6b46b9e694 | A.L44 /edge_definitions/E04 / B.L44 /edge_definitions/E04 |
| Q08 PCI_EXP_DEVCTL_PAYLOAD_512B | REG.L509 / REG.L509 · b4f00b6197cf | L222–229 / L226 / L228 | Q08 · 34f28210b7dc | A.L44 /edge_definitions/E04 / B.L44 /edge_definitions/E04 |
| Q09 PCI_EXP_DEVCTL_PAYLOAD_1024B | REG.L510 / REG.L510 · 4f3aba1bbc26 | L231–238 / L235 / L237 | Q09 · 95d447956ee4 | A.L44 /edge_definitions/E04 / B.L44 /edge_definitions/E04 |
| Q10 PCI_EXP_DEVCTL_PAYLOAD_2048B | REG.L511 / REG.L511 · dd4b86a3591f | L240–247 / L244 / L246 | Q10 · d6a8780a8ae6 | A.L44 /edge_definitions/E04 / B.L44 /edge_definitions/E04 |
| Q11 PCI_EXP_DEVCTL_PAYLOAD_4096B | REG.L512 / REG.L512 · 1ba30de38d2a | L249–256 / L253 / L255 | Q11 · 7d33b69d652e | A.L44 /edge_definitions/E04 / B.L44 /edge_definitions/E04 |
| Q12 PCI_EXP_DEVCTL_READRQ | REG.L517 / REG.L517 · 8e60aabdc57a | L258–265 / L262 / L264 | Q12 · 55aec5bdad05 | A.L45 /edge_definitions/E05 / B.L45 /edge_definitions/E05 |
| Q13 PCI_EXP_DEVCTL_READRQ_128B | REG.L518 / REG.L518 · 36e8fbf700ee | L267–274 / L271 / L273 | Q13 · 200651ed6eb1 | A.L46 /edge_definitions/E06 / B.L46 /edge_definitions/E06 |
| Q14 PCI_EXP_DEVCTL_READRQ_256B | REG.L519 / REG.L519 · f60ef3058fa6 | L276–283 / L280 / L282 | Q14 · c7ff90e3bef1 | A.L46 /edge_definitions/E06 / B.L46 /edge_definitions/E06 |
| Q15 PCI_EXP_DEVCTL_READRQ_512B | REG.L520 / REG.L520 · a312a40cc374 | L285–292 / L289 / L291 | Q15 · cef3b1f47596 | A.L46 /edge_definitions/E06 / B.L46 /edge_definitions/E06 |
| Q16 PCI_EXP_DEVCTL_READRQ_1024B | REG.L521 / REG.L521 · 57860a6f51b1 | L294–301 / L298 / L300 | Q16 · ed527503ffef | A.L46 /edge_definitions/E06 / B.L46 /edge_definitions/E06 |
| Q17 PCI_EXP_DEVCTL_READRQ_2048B | REG.L522 / REG.L522 · 48333a29cb0e | L303–310 / L307 / L309 | Q17 · 970ee23ebf5d | A.L46 /edge_definitions/E06 / B.L46 /edge_definitions/E06 |
| Q18 PCI_EXP_DEVCTL_READRQ_4096B | REG.L523 / REG.L523 · 993a7d777d08 | L312–319 / L316 / L318 | Q18 · 89eead70df95 | A.L46 /edge_definitions/E06 / B.L46 /edge_definitions/E06 |
| Q19 pci_dev | DEV.L500-709 / DEV.L529 · 6289f84c54b5 | L321–328 / L325 / L327 | Q19 · f2cfce6c66f0 | A/B 均无对应使用 |

表中 T239.L52 的完整前缀是 /consumption_index/technical_source_windows/，E239.L94 是 /consumption_index/quotes/，各接本行 Q 号。块坐标覆盖本槽至围栏闭合，最后一槽 E239.L321–328。原签与数字键分列，Q19 限 DEV.L500–709 的 struct pci_dev（成员 L529，三位 pcie_mpss），不产生原图消费。240 作者在 D240 的 R239-02 独立补正和 E240 的旧槽索引按行连接两个已签物：旧 E 的目录缺口、原槽六键、物理块/标签/逐字行，旧 T 的实际键/精准行/原签，固定源码原窗、分支、用途与两图确有的边或假设。各槽列原类型、值摘要、行摘要及署名，零消费有据可查。须重开十九项实物，逐条作出原引文裁定。旧 E 保留原字节。240 独审以 19/19 的完整对应和本题新槽的后签实测，单独判 R239-02 可闭或仍开。

D00-239 只含以上二笔。D240 保留 I239.L755 的 OPEN 原签，分别交 R239-01、R239-02，之后由独审对 D00-239 再作一笔独立判定。两项各自签闭才可签该集合 CLOSED；一项或两项补证不足则保留相应 OPEN 成员并报告其阻断。新增 D00-240 的作者初始可空、始终待审；独审依据本次实际新发现独立签 EMPTY 或 OPEN，不把 239 旧项重复开为 240。两项都闭亦不得顺带关闭既有技术门。

## 历史签词与技术门的直接索引

D240 按限定 ID 保留 222 份六列原签。第 i 行的原文就位于 I239.L(531+i)，i 从 1 至 222；由本合同的 I239 全件摘要和下列逐行含尾 SHA 校验。物理行、短号只作导航，键必须取该行第一列完整限定 ID。每一列均按原序/原词存值或按稳定原件直接取回。旧签、旧冻结、当时独审、新补正和未来裁定各有自己的位置。作者交件时保留当前 131/2/89/222，除实际新登技术门外按原分类结转。

| 六列原件物理行 | 按行排列的 ID 尾号与含尾 SHA |
| --- | --- |
| I239.L532–537 | R181-01 2b25d65211e1 · R181-02 3bd887f5915d · R173-01 d59bbebbf1b0 · R174-01 ef03df0afb77 · R175-01 fd5ac9ebaf73 · R175-02 f36112004d55 |
| I239.L538–543 | R176-01 88e9e4c7ef21 · R176-02 62f9e1e65654 · R179-01 9e7caa60f516 · R179-02 4ed6ced1b219 · R183-01 0020ef4b862e · R184-01 0c8df7bebbea |
| I239.L544–549 | R184-02 145ea467df05 · R185-01 47b77724a3c6 · R186-01 0b24e237db3b · R186-02 0652e7379113 · R187-01 cb1c68e3abb9 · R188-01 77ef9ab9edbd |
| I239.L550–555 | R188-02 7319147b0900 · R188-03 e57ec87bc50d · R190-01 3e222bc75d81 · R190-02 ecd8617b71ea · R190-03 71c794c86aa8 · R191-01 3981a45313a3 |
| I239.L556–561 | R191-02 4a7f820fa8a9 · R192-01 a2d1f108eb3a · R192-02 a337a13bb5c8 · R193-01 3baa8da18383 · R194-01 6b0b3dc3331c · R194-02 56e5f7927200 |
| I239.L562–567 | R195-01 9a87dd790a4f · R195-02 6c3b8c18c4ac · R196-01 2dfbc45c351d · R196-02 ed21556d7e3d · R196-03 ce6825bec4f3 · R197-01 561eb6f2439e |
| I239.L568–573 | R197-02 a714fabb91a5 · R197-03 0d3bdedf18fa · R197-04 51c19e33c5a5 · R197-05 3cfb9e300862 · R198-01 412bca133442 · R198-02 b88defffb537 |
| I239.L574–579 | R198-03 d1c17173330b · R198-04 2acc03e5d5c0 · R199-01 d8631708d517 · R199-02 975245d2f227 · R199-03 891afef1a93d · R199-04 3935385de0be |
| I239.L580–585 | R199-05 22df958be167 · R200-01 a5928bb89694 · R200-02 d5196d670012 · R200-03 7268bf7e8ffc · R200-04 75e220244c4a · R201-01 23b5a7920873 |
| I239.L586–591 | R201-02 cde8941829d1 · R201-03 a0361893ae13 · R201-04 d49a446f72b6 · R201-05 050e7570871d · R202-01 8e8c789e57f3 · R202-02 2fe2dab0ea3c |
| I239.L592–597 | R202-03 7ce0fe9c1d49 · R203-01 9b4070a1e8f6 · R203-02 6527bd146c82 · R203-03 fe1bd9c4a764 · R203-04 bc3b696cc6c8 · R203-05 d3e002ad7af2 |
| I239.L598–603 | R204-01 559d56099eca · R205-01 5e5c0db78dc4 · R205-02 9f9561fa100e · U174-01 47cb04fdc6b3 · U174-02 c4010ea7ecc7 · U175-01 44e0ea0293dc |
| I239.L604–609 | U175-02 bff91a6b9194 · U176-01 99229358d039 · U176-02 fb835ec0ea9f · U177-01 0b43dec089d8 · U177-02 918d76bcace9 · U178-01 ca0049b873b2 |
| I239.L610–615 | U178-02 565548a71860 · U178-03 c60e1bbd056e · U178-04 81332e1d74ee · U179-01 3da48866ed7e · U179-02 017a047a8f7c · U180-01 74ca2d4ef646 |
| I239.L616–621 | U180-02 3eac5a950af2 · U181-01 051998b1ea9f · U181-02 bdb1141655e8 · U182-01 58925775b6dd · U182-02 482dfbbd217c · U183-01 48754d93a69b |
| I239.L622–627 | U183-02 18f4c09443ed · U184-01 16c9dd63037d · U184-02 ad64b9d1673c · U184-03 355e758d60a4 · U185-01 fe4792ea37d4 · U185-02 0d74819a1c5a |
| I239.L628–633 | U186-01 2c0f4d6851d8 · U186-02 937aba98d184 · U186-03 4794afac4da0 · U187-01 85cd230dbb6e · U187-02 23c47644a39e · U188-01 c767857c8fb3 |
| I239.L634–639 | U188-02 eda2ff79c01b · U189-01 bec05f7e5b7e · U189-02 6b145385de2b · U190-01 f147ff383a51 · U190-02 52ea8647b8d8 · U191-01 b3aabcedbf20 |
| I239.L640–645 | U191-02 e471079ac4f1 · U192-01 edcee28e8d6b · U192-02 09931545343c · U193-01 a1d9643a21d9 · U194-01 966885d837c4 · U195-01 7a1c017fd89b |
| I239.L646–651 | U196-01 f1e7bc2379e3 · U197-01 ea5d5f8c0e97 · U198-01 e7d262700193 · U199-01 b3353387bf81 · U200-01 0bd3689aada3 · U201-01 bae16aa152b3 |
| I239.L652–657 | U202-01 e49fda9502f1 · U203-01 3504cfa98d3f · U204-01 0ac2d9bdc141 · U205-01 aaa81a474e28 · U206-01 305cf744885b · U207-01 c62677504a7a |
| I239.L658–663 | R207-01 f205638f5fff · R207-02 5e81ad860724 · R207-03 85e8f3615a38 · U208-01 912fa25b4fc3 · R208-01 1fb675249032 · R208-02 70cb56942783 |
| I239.L664–669 | R208-03 d7cb09ef8c26 · U209-01 b9cf1009ce0a · R209-01 fa4cb21d8cd8 · R209-02 09f9009b637f · U210-01 446502c225f6 · R210-01 3bfd9e09cec2 |
| I239.L670–675 | R210-02 6a2465ea5049 · R210-03 1b460516abc2 · U211-01 e3facf9ae406 · R211-01 f05c96eff2ad · R211-02 9cff4b6b1b13 · R211-03 7486b0bb88c4 |
| I239.L676–681 | U212-01 67f9907ebcc2 · R212-01 d69a304db211 · R212-02 cad54042e411 · R212-03 5683e968a9ad · U213-01 6f02b854cf2d · R213-01 0c15f03ff490 |
| I239.L682–687 | R213-02 38aa7bc51e24 · R213-03 3264b19d4321 · U214-01 00ff33ab7c55 · R214-01 bf59b839b988 · R214-02 f88d35b49331 · U215-01 eb971af52f30 |
| I239.L688–693 | R215-01 ccac933bf316 · R215-02 f413ff63b789 · R215-03 e42a5ecdde53 · R215-04 1a4154d1ab31 · U216-01 c043f714ad65 · R216-01 09e3aba7528e |
| I239.L694–699 | R216-02 aab6e8e8897b · U217-01 a41010df1a92 · R217-01 bfdb2c22a3c8 · R217-02 7fb1a5bcead0 · R217-03 b61bcb9b00ef · U218-01 c28d5ed43444 |
| I239.L700–705 | R218-01 8377da6b6016 · R218-02 2c00d6cfa2dd · R218-03 b0aae3caa1d8 · U219-01 de7cd85cc0af · R219-01 0c97db9e04ff · R219-02 fd214784851f |
| I239.L706–711 | R219-03 3decf9e9098a · U220-01 257f5fa2664b · R220-01 a07078518524 · R220-02 a333276f7062 · R220-03 3f4f87e063b1 · U221-01 47a15960ab1c |
| I239.L712–717 | R221-01 ccb7166498e3 · R221-02 23b594b0e4dd · U222-01 17a2b2e6b5a1 · R222-01 af8a1c0ab0d9 · U223-01 f67d2f383f75 · R223-01 a89dc1cf0bd9 |
| I239.L718–723 | U224-01 c4c3728ed150 · R224-01 8182ff427bc4 · U225-01 1e3075f22693 · R225-01 23103f5ea63d · U226-01 71b8c0cf56f3 · R226-01 067361819af5 |
| I239.L724–729 | R226-02 06d5f16b9bb7 · U227-01 2771631ac2c7 · R227-01 3cd5e3a1a8db · U228-01 71a450598bf5 · R228-01 67e587d3cb0b · R228-02 f7ea4a4f412f |
| I239.L730–735 | R228-03 9887cdb1b266 · U229-01 6656eef1ffd8 · R229-01 2d3f79397197 · U230-01 f55fb557de58 · R230-01 b0eba3233382 · U231-01 7f1557b32d74 |
| I239.L736–741 | R231-01 e3375957214e · U232-01 c70703d5385e · R232-01 c24751b091b6 · R232-02 f9e416ebd579 · U233-01 4a0f25d70b2f · R233-01 22695ddf3926 |
| I239.L742–747 | U234-01 926dc275ee5f · R234-01 c582d9034337 · U235-01 aa02eae55c44 · U236-01 931ddbdcc239 · R236-01 651027d5d3e2 · U237-01 abf6b765fcb8 |
| I239.L748–753 | R237-01 03484388e541 · R237-02 36857cac2c92 · U238-01 f8b93dd827e1 · U239-01 a451a9c448b5 · R239-01 d146d5212cd2 · R239-02 225d630b01dd |

219 个旧 ID 同序可直达 I238.L551–769、AD238.L635–853、D239.L390–608；I239.L751 是新技术门，L752、753 是两项文档退回，L755 为集合原签，L805 为全文原签。D239.L381–386 写当时作者空簿和 D00-235–238 的历史状态。R237-01、R237-02、D00-237 在 I238.L75/77/767、L79/81/768、L102 各有闭签，D00-238 在 L771 签 EMPTY；R236-01 与 D00-236 在 I237.L87/759、L89 闭签，D00-235 在 I235.L683 签 EMPTY。其余既闭各自按 I239.L478–496、D239.L863–878 的原限定 ID 和独审保全。

各批冻结及审后双账的原件路径、提交和嵌入关系直接见 D239.L27–196 的 source_versions 对应批号别名；相应精确窗在 L197–366，批号键在 L830–854。216 的 163 条签词原为五列，217–239 各依六列原签；按各自物理列恢复。原作者待独审的字样属于其冻结时点。

| 批 | 当时作者冻结 | 当时审后 | 冻结原键 | 原签词窗 | 原签与含尾 SHA |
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
| 235 | 127/1/85/213 | 128/0/85/213 | D235.L32 | I235.L469-681 | I235.L751 · a72b57bc9675 |
| 236 | 128/0/86/214 | 128/1/86/215 | D236.L32 | I236.L499-713 | I236.L764 · fb54b3b359fb |
| 237 | 128/1/87/216 | 129/2/87/218 | D237.L32 | I237.L545-762 | I237.L812 · 6489d207d4a3 |
| 238 | 129/2/88/219 | 131/0/88/219 | D238.L7822 | I238.L551-769 | I238.L823 · 6dc979ff04ef |
| 239 | 131/0/89/220 | 131/2/89/222 | D239.L378 | I239.L532-753 | I239.L805 · 6c3bd7a94cd8 |

217 实序单记。AD217.L189 载 12 月 20 日上海 03:39:15.469 已发起首次 G00，03:39:48.520 收全规约首段，03:39:51 出 G00 收据，03:40:36.534 收全末段，03:40:40 确认。该门的内容证据与次序例外各自保留。218 在 AD218.L214 载 98/103 完成读账、153 取齐同轮三件和原独审、159 才发起首次 G00；自 218 依此执行，继续操作不重置历史门。

66 件技术门初发原件如下。每行原文件均为结果目录下该批的 deferred-findings.yaml，路径还原为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/〈下列目录〉/deferred-findings.yaml。文件别名与 D239 的 source_versions、source_ranges 及签名索引同键。原签列历史字段/明确头字段/有名尾签字段三种原形；最早文件依原来具备的字段保全，不补造实例、时间或尾签。

| 初发 | 目录 | 首次提交 | Blob · 文件 SHA | 签字段 | 签名目录或原处 |
| --- | --- | --- | --- | --- | --- |
| OD174 | kernel-packed-bcd-174 | b1399c949365 | c81b9a45724b · 398b6196d06c | 5/0/0 | D239.L610 |
| OD175 | kernel-rtc-calendar-fields-175 | 3221fd6694e9 | a66a6c581707 · 5ecce74e398f | 6/0/0 | D239.L611 |
| OD176 | kernel-wide-product-scaling-176 | bebc77514916 | 77c1375c5c4a · 28dcd06f772c | 6/0/0 | D239.L612 |
| OD177 | kernel-integer-rounding-177 | b96fa017a84c | 49c4f06742a6 · f79eb0bea32a | 6/0/0 | D239.L613 |
| OD178 | kernel-bit-rotation-sign-extension-178 | 44222d7c168a | c55110b0bba0 · e3422e41eb11 | 6/0/0 | D239.L614 |
| OD179 | kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 | 0366cee79d7c · 1aa7483a310e | 9/0/0 | D239.L615 |
| OD180 | kernel-elf-info-fields-180 | 341c0ed276d6 | 441fb44a45b7 · f493b3e6e9e5 | 9/0/0 | D239.L616 |
| OD181 | kernel-device-number-fields-181 | f604678d9ef1 | 3dc3a8a1770b · aa103613d1de | 9/0/0 | D239.L617 |
| OD182 | kernel-pci-class-dispatch-182 | 792c5000c8c5 | e4507e5d6c53 · cc9d65f15dd7 | 9/0/0 | D239.L618 |
| OD183 | kernel-keyboard-scancode-consumption-183 | e6afac9fce0a | e9a32ec83af6 · f90cf6343285 | 9/0/0 | D239.L619 |
| OD184 | kernel-tty-positioned-output-184 | 2c5f2b3a0c4c | 54639bb4ce70 · ecb6348da76a | 9/0/0 | D239.L620 |
| OD185 | kernel-errno-name-lookup-185 | 3e453ef865ee | b0868cf01fcd · ac18921c7d91 | 9/0/0 | D239.L621 |
| OD186 | kernel-bitmap-complement-186 | a920ec4d1014 | 56094b21993c · f10fc78cfaee | 9/0/0 | D239.L622 |
| OD187 | kernel-fat-alias-checksum-187 | c7ec472fb901 | 9e1ff679245e · ccc0bdf06a36 | 9/0/0 | D239.L623 |
| OD188 | kernel-ata-identify-capacity-188 | 40460128d004 | a7234c53395b · 40c213b784e2 | 9/0/0 | D239.L624 |
| OD189 | kernel-ata-disk-naming-189 | e8a607809191 | cbf9e9cb4833 · 9a332a0f31e3 | 9/0/0 | D239.L625 |
| OD190 | kernel-ata-sector-geometry-190 | 06c13a4e7176 | d96df92b3c61 · 4c0e6b702b99 | 9/0/0 | D239.L626 |
| OD191 | kernel-ata-multiple-count-191 | bca848e9ff22 | d4d815625f1d · e15fc8599a69 | 9/0/0 | D239.L627 |
| OD192 | kernel-ata-taskfile-address-192 | 5d728b2a17cd | 58841c9fb573 · b01ced01cebc | 9/0/0 | D239.L628 |
| OD193 | kernel-ata-flush-capability-193 | 6d5a42f56122 | f88a0a4333ba · 63c4238d7a8d | 9/0/0 | D239.L629 |
| OD194 | kernel-ata-protocol-classification-194 | 1c334a46913b | f7244bcd63b3 · e1bf4828b866 | 9/0/0 | D239.L630 |
| OD195 | kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b | cf9118a9a75f · 920039973601 | 9/0/0 | D239.L631 |
| OD196 | kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 | 6a73a3eb70f8 · b2bebf2b1a83 | 9/0/0 | D239.L632 |
| OD197 | kernel-ata-sct-capabilities-197 | cc6afad68774 | 76c29ce79ada · 0a54c8e9ff91 | 9/0/0 | D239.L633 |
| OD198 | kernel-ata-status-returns-198 | b726e21576be | 2e987252e037 · fea5f53d413e | 9/0/0 | D239.L634 |
| OD199 | kernel-ata-cache-settings-199 | e0e958f2f59d | 7ec8b1f35322 · 638b82133d74 | 9/0/0 | D239.L635 |
| OD200 | kernel-byte-case-mapping-200 | 1e3cea1b4afd | beebd5fe6c80 · 6668aecdfb02 | 9/0/0 | D239.L636 |
| OD201 | kernel-count-page-orders-201 | 98129d5da5ed | 3275c3664b30 · 54578677248f | 9/0/0 | D239.L637 |
| OD202 | kernel-cpu-identity-fields-202 | 477102a8ac40 | 92c677039d6b · 2c80d3477f0d | 9/0/0 | D239.L638 |
| OD203 | kernel-cpu-cache-geometry-203 | a057d8d960e4 | c5be26050255 · 24636fd04f4a | 9/0/0 | D239.L639 |
| OD204 | kernel-cpu-capability-words-204 | 37f4f7283f87 | 0c80e8b70623 · 0ac02c128bf1 | 9/0/0 | D239.L640 |
| OD205 | kernel-dentry-type-state-205 | 8a36a195b4bd | 5c86e7df9055 · 617f39ab4f3c | 9/0/0 | D239.L641 |
| OD206 | kernel-fs-type-registry-206 | f0a53e9be8cc | 82d096df3a93 · 18777c307309 | 9/0/0 | D239.L642 |
| OD207 | kernel-superblock-statfs-207 | b95a7b943914 | 52d13a9cc2a1 · 1e38ed4e0226 | 9/0/0 | D239.L643 |
| OD208 | kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 | b57b7087955b · dda1739f0f24 | 9/0/0 | D239.L644 |
| OD209 | kernel-dcache-directory-cursor-209 | c1aa06f3db5c | 688599f4a9fc · 8272de7c57d6 | 9/0/0 | D239.L645 |
| OD210 | kernel-mount-tree-pathwalk-210 | 70ec23a6e021 | e92eca9bbbae · 88d0507a6ab3 | 9/0/0 | D239.L646 |
| OD211 | kernel-devtmpfs-mount-context-211 | 65bdd0f9361d | d9c39d4bd39f · 7614e8786fd1 | 9/0/0 | D239.L647 |
| OD212 | kernel-block-device-inode-lookup-212 | 3c125777367a | 929aa725b8da · 94b0e5417ead | 9/0/0 | D239.L648 |
| OD213 | kernel-cdev-range-map-213 | ec37b2660cd3 | 9353dd80a875 · f3fd0791c6dc | 9/0/0 | D239.L649 |
| OD214 | kernel-hlist-membership-214 | ab5082b86f47 | 44c196272970 · 11a17f1313d4 | 9/0/0 | D239.L650 |
| D215 | kernel-block-capacity-views-215 | db74f81d30f9 | a7db623e07f0 · 57a495c5ff25 | 9/0/0 | D239.L651 |
| D216 | kernel-list-range-dequeue-216 | d4b4805b5cd6 | cbb2c3667c7d · 72272935a77f | 9/0/0 | D239.L652 |
| D217 | kernel-pci-header-fields-217 | aac6ed240413 | 522770f17858 · c3314f23ade2 | 10/0/0 | D239.L653 |
| D218 | kernel-fat-mode-attrs-218 | de0a3519c60a | 34dcb3a025d1 · 97c844b52a87 | 10/0/0 | D239.L654 |
| D219 | kernel-uid-gid-projections-219 | 10f03c00a907 | 299336a5d1dc · 5a34a8435425 | 9/0/0 | D239.L655 |
| D220 | kernel-nice-priority-scales-220 | b66fb134d84a | 43586e51f037 · 94222f59b7f4 | 9/0/0 | D239.L656 |
| D221 | kernel-folio-extent-geometry-221 | 9810123f7254 | 1e92fd7efea2 · d35909090da6 | 10/0/0 | D239.L657 |
| D222 | kernel-pci-function-coordinates-222 | bff88e261b48 | 6162a2c185ce · 0bf61f3694bb | 10/0/0 | D239.L658 |
| D223 | kernel-pending-signal-selection-223 | f87b6085b1a0 | 62bc7bbd29f8 · 2ccea048c790 | 10/0/0 | D239.L659 |
| D224 | kernel-fat-first-cluster-fields-224 | 1031eea0aeac | 03eb91bfa6d5 · 1610699ef7b1 | 1/0/0 | D239.L660 |
| D225 | kernel-signal-mask-word-edits-225 | edd14796a535 | 44f958b07364 · b84050d1fb73 | 2/0/0 | D239.L661 |
| D226 | kernel-workqueue-idle-threshold-226 | 24f58445072b | bd9fe22ce6c9 · 49286b5fe879 | 2/0/0 | D239.L662 |
| D227 | kernel-e820-map-labels-227 | 4e2486c25b41 | aea4ec745128 · c9e509f884dc | 2/0/0 | D239.L663 |
| D228 | kernel-clocksource-conversion-span-228 | 653a77340578 | 3dd9c3427c38 · f63fa756cd49 | 2/0/0 | D239.L664 |
| D229 | kernel-ktime-order-predicates-229 | bbab61ed8fc5 | fd3b4d568a2e · 5da6ab1ea563 | 2/10/7 | D239.L665 |
| D230 | kernel-fat-entry-cursor-230 | a17d072bca0f | 459cf9b5ac2b · 46d728d0b888 | 0/10/7 | D239.L666 |
| D231 | kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 | 9fb8afaa2820 · 8d2acea289e4 | 0/10/7 | D239.L667 |
| D232 | kernel-pci-root-ops-routing-232 | 96d61c257a5b | 850cb82bdc8b · 239a9e9833bb | 0/10/7 | D239.L668 |
| D233 | kernel-ata-queue-depth-tags-233 | 1887885a9b4a | 907ed5d9a69c · 1cfc0387a14b | 0/10/7 | D239.L669 |
| D234 | kernel-pcie-extended-capability-headers-234 | 18df5fdb3297 | b7e19df11492 · e8a6b775ae1d | 0/10/7 | D239.L670 |
| D235 | kernel-pcie-link-speed-width-235 | 86f1323a969d | 6b8123553def · 3de898fd7ce3 | 0/10/7 | D239.L671 |
| D236 | kernel-pci-bar-slot-layout-236 | 360b02f915bb | 4ec1186c6baf · 639257b28dd8 | 0/10/8 | D239.L672 |
| D237 | kernel-pci-bridge-address-windows-237 | e355cab05900 | c0d0467dc143 · 59620916def3 | 0/10/8 | D239.L673 |
| D238 | kernel-pci-pme-state-fields-238 | 4d0667cc35aa | e52b0c25856c · 0efae57de1e3 | 0/10/8 | D239.L674 |
| D239 | kernel-pcie-payload-read-request-sizes-239 | 543c9318f48f | 89b0ab70df72 · d58db525a9a0 | 0/10/8 | D239.L9–19,901 |

65 件旧签历史字段 450、明确头 100、尾字段 73；加入 D239 的头 10、尾 8 后合计 450/110/81。D239 尾签为 /author_signature 的实际八键。早期字段、晚期头与末签依初发原键逐项恢复，不能用后继抄本作首次责任人。范围与值按原型校验，保留有序对象、数组、布尔及零。

89 个技术门共 1168 个直属值，分为 764 字符串、73 映射、207 布尔、95 数组、29 整数。304 个比较判据依原序。下表逐限定 ID 直索初发根，以对应原键获取完整值。旧 88 门在 D239.L742–829 各一行，/technical_gates/〈限定 ID〉/fields、comparison_criteria 保留每一原字段的 JSON 指针、原类型、物理窗与有类型值 SHA。根摘要用原有键序的 UTF-8 紧凑 JSON。单行同时承载多个键时仍须精确到原键、所属文件及该物理行。

| 限定 ID | 初发原键 · 原物理窗 | 直属数 / 根值 SHA | 逐门比较原键 | 直接目录 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | /evidence_boundaries/0 · OD174.L51-67 | 10 / 8f7f3b7c4389 | premises, unknown, reopen_when | D239.L742 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | /evidence_boundaries/1 · OD174.L68-82 | 10 / dd82110248ee | premises, unknown, reopen_when | D239.L743 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | /evidence_boundaries/0 · OD175.L527-546 | 11 / f61fb0ce4690 | premises, unknown, reopen_when | D239.L744 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | /evidence_boundaries/1 · OD175.L547-562 | 10 / 47066cde47cb | premises, unknown, reopen_when | D239.L745 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | /evidence_boundaries/0 · OD176.L474-493 | 10 / 54a253f60c28 | premises, unknown, reopen_when | D239.L746 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | /evidence_boundaries/1 · OD176.L494-508 | 10 / 8df9cbf6797d | premises, unknown, reopen_when | D239.L747 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | /evidence_boundaries/0 · OD177.L841-875 | 11 / 8ca506a36211 | premises, unknown, reopen_when | D239.L748 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | /evidence_boundaries/1 · OD177.L876-898 | 11 / 9171b2985fd6 | premises, unknown, reopen_when | D239.L749 |
| MyOS2:178:U178-01 | /evidence_boundaries/0 · OD178.L472-506 | 12 / 2bd643613bef | premises, unknown, reopen_when | D239.L750 |
| MyOS2:178:U178-02 | /evidence_boundaries/1 · OD178.L507-540 | 12 / 116441e01f78 | premises, unknown, reopen_when | D239.L751 |
| MyOS2:178:U178-03 | /evidence_boundaries/2 · OD178.L541-569 | 12 / e72d0750ef4d | premises, unknown, reopen_when | D239.L752 |
| MyOS2:178:U178-04 | /evidence_boundaries/3 · OD178.L570-602 | 12 / bfa745a2b46e | premises, unknown, reopen_when | D239.L753 |
| MyOS2:179:U179-01 | /current_evidence_boundaries/0 · OD179.L733-773 | 11 / 4a7a30f5305e | premises, unknown, reopen_when | D239.L754 |
| MyOS2:179:U179-02 | /current_evidence_boundaries/1 · OD179.L774-814 | 11 / 39b9bd87383a | premises, unknown, reopen_when | D239.L755 |
| MyOS2:180:U180-01 | /new_technical_items/0 · OD180.L507-545 | 11 / 995ce3ec923b | premises, unknown, reopen_when | D239.L756 |
| MyOS2:180:U180-02 | /new_technical_items/1 · OD180.L546-568 | 11 / e924ed2b54f8 | premises, unknown, reopen_when | D239.L757 |
| MyOS2:181:U181-01 | /new_technical_gaps/0 · OD181.L799-853 | 12 / 9c8e65a25001 | premises, unknown, reopen_when | D239.L758 |
| MyOS2:181:U181-02 | /new_technical_gaps/1 · OD181.L854-904 | 11 / c7e1dbd6eae1 | premises, unknown, reopen_when | D239.L759 |
| MyOS2:182:U182-01 | /new_technical_gaps/0 · OD182.L777-793 | 11 / f9f47b6a7550 | premises, unknown, reopen_when | D239.L760 |
| MyOS2:182:U182-02 | /new_technical_gaps/1 · OD182.L794-809 | 11 / 3d3788020dbc | premises, unknown, reopen_when | D239.L761 |
| MyOS2:183:U183-01 | /new_technical_gaps/0 · OD183.L736-754 | 11 / 0afb35d5afb4 | premises, unknown, reopen_when | D239.L762 |
| MyOS2:183:U183-02 | /new_technical_gaps/1 · OD183.L755-770 | 11 / ca4b72d80ce2 | premises, unknown, reopen_when | D239.L763 |
| MyOS2:184:U184-01 | /new_technical_gaps/0 · OD184.L1088-1098 | 11 / 8606b5863a0a | premises, unknown, reopen_when | D239.L764 |
| MyOS2:184:U184-02 | /new_technical_gaps/1 · OD184.L1099-1109 | 11 / 722b5a6623c7 | premises, unknown, reopen_when | D239.L765 |
| MyOS2:184:U184-03 | /new_technical_gaps/2 · OD184.L1110-1120 | 11 / f149f8e51306 | premises, unknown, reopen_when | D239.L766 |
| MyOS2:185:U185-01 | /new_technical_gaps/0 · OD185.L1869-1892 | 11 / bb24931b2e8d | premises, unknown, reopen_when | D239.L767 |
| MyOS2:185:U185-02 | /new_technical_gaps/1 · OD185.L1893-1908 | 11 / 1d3bf9bb6518 | premises, unknown, reopen_when | D239.L768 |
| MyOS2:186:U186-01 | /new_technical_gaps/0 · OD186.L3733-3748 | 11 / 59eb2c2532dc | premises, unknown, reopen_when | D239.L769 |
| MyOS2:186:U186-02 | /new_technical_gaps/1 · OD186.L3749-3764 | 11 / e186bf0abdf6 | premises, unknown, reopen_when | D239.L770 |
| MyOS2:186:U186-03 | /new_technical_gaps/2 · OD186.L3765-3781 | 11 / 4616ba43d896 | premises, unknown, reopen_when | D239.L771 |
| MyOS2:187:U187-01 | /new_technical_gaps/0 · OD187.L908-923 | 11 / b663144fe8c9 | premises, unknown, reopen_when | D239.L772 |
| MyOS2:187:U187-02 | /new_technical_gaps/1 · OD187.L924-939 | 11 / 35096968716b | premises, unknown, reopen_when | D239.L773 |
| MyOS2:188:U188-01 | /new_technical_gaps/0 · OD188.L930-940 | 11 / 38f414ec9979 | premises, unknown, reopen_when | D239.L774 |
| MyOS2:188:U188-02 | /new_technical_gaps/1 · OD188.L941-951 | 11 / d2ef394cb780 | premises, unknown, reopen_when | D239.L775 |
| MyOS2:189:U189-01 | /new_technical_gaps/0 · OD189.L2126-2160 | 11 / 637a16f5c419 | premises, unknown, reopen_when | D239.L776 |
| MyOS2:189:U189-02 | /new_technical_gaps/1 · OD189.L2161-2189 | 11 / 5f438cc55ea1 | premises, unknown, reopen_when | D239.L777 |
| MyOS2:190:U190-01 | /new_technical_gaps/0 · OD190.L913-928 | 11 / b8d34f9f2787 | premises, unknown, reopen_when | D239.L778 |
| MyOS2:190:U190-02 | /new_technical_gaps/1 · OD190.L929-943 | 11 / 140f472a0385 | premises, unknown, reopen_when | D239.L779 |
| MyOS2:191:U191-01 | /new_technical_gaps/0 · OD191.L1920-1936 | 11 / bb9c87e3c93e | premises, unknown, reopen_when | D239.L780 |
| MyOS2:191:U191-02 | /new_technical_gaps/1 · OD191.L1937-1951 | 11 / 5e438a401f48 | premises, unknown, reopen_when | D239.L781 |
| MyOS2:192:U192-01 | /new_technical_gaps/0 · OD192.L3353-3399 | 11 / 27fa5756e9f5 | premises, unknown, reopen_when | D239.L782 |
| MyOS2:192:U192-02 | /new_technical_gaps/1 · OD192.L3400-3434 | 11 / a6d53dc8e1b7 | premises, unknown, reopen_when | D239.L783 |
| MyOS2:193:U193-01 | /new_technical_gaps/0 · OD193.L266 | 11 / 7706402024c7 | premises, unknown, reopen_when | D239.L784 |
| MyOS2:194:U194-01 | /new_technical_gaps/0 · OD194.L315 | 11 / 490b3f3690c5 | premises, unknown, reopen_when | D239.L785 |
| MyOS2:195:U195-01 | /new_technical_gaps/0 · OD195.L233 | 11 / a0cc8aa31ed4 | premises, unknown, reopen_when | D239.L786 |
| MyOS2:196:U196-01 | /new_technical_gaps/0 · OD196.L175 | 11 / aedf8ebdd52e | premises, unknown, reopen_when | D239.L787 |
| MyOS2:197:U197-01 | /new_technical_gaps/0 · OD197.L252 | 12 / e8ee4ff11fdf | premises, unknown, reopen_when | D239.L788 |
| MyOS2:198:U198-01 | /new_technical_gaps/0 · OD198.L418 | 14 / 2513944c48ee | premises, premises_source, unknown, reopen_when, reopen_source | D239.L789 |
| MyOS2:199:U199-01 | /new_technical_gaps/0 · OD199.L170 | 13 / 343279a3e580 | source_scope, premises, unknown, reopen_source, reopen_when | D239.L790 |
| MyOS2:200:U200-01 | /new_technical_gaps/0 · OD200.L166 | 9 / 8b256f7bd3bd | source_scope, reopen_when | D239.L791 |
| MyOS2:201:U201-01 | /new_technical_gaps/0 · OD201.L174 | 10 / 14e2fa89b303 | reopen_when | D239.L792 |
| MyOS2:202:U202-01 | /new_technical_gaps/0 · OD202.L148 | 9 / 29f61b4e34aa | evidence_needed, reopen_when | D239.L793 |
| MyOS2:203:U203-01 | /new_technical_gaps/0 · OD203.L152 | 11 / 0bbd90029865 | authorization_needed, evidence_needed, reopen_when | D239.L794 |
| MyOS2:204:U204-01 | /new_technical_gaps/0 · OD204.L158 | 12 / 1a4c5948d3ad | authorization_needed, evidence_needed, reopen_when, scope_origin | D239.L795 |
| MyOS2:205:U205-01 | /new_technical_gaps/0 · OD205.L167 | 12 / 61720fa0d28d | authorization_needed, evidence_needed, reopen_when, retain_U204_independent_condition | D239.L796 |
| MyOS2:206:U206-01 | /new_technical_gaps/0 · OD206.L683 | 12 / c32441ab899a | authorization_needed, evidence_needed, reopen_when | D239.L797 |
| MyOS2:207:U207-01 | /new_technical_gaps/0 · OD207.L1209-1328 | 10 / 6845e27c2a60 | authorization_needed, evidence_needed, reopen_when | D239.L798 |
| MyOS2:208:U208-01 | /history_records/129 · OD208.L5841 | 10 / d33f818b71f6 | reopen_when, authorization_needed, evidence_needed | D239.L799 |
| MyOS2:209:U209-01 | /new_technical_gaps/0 · OD209.L1210 | 9 / f1b39a7eff9f | reopen_when, evidence_needed | D239.L800 |
| MyOS2:210:U210-01 | /new_technical_gaps/0 · OD210.L187 | 10 / 004ea9dcd936 | authorization_needed, reopen_when, evidence_needed | D239.L801 |
| MyOS2:211:U211-01 | /new_technical_gap · OD211.L201 | 10 / 8c43b93fa768 | authorization_needed, reopen_when | D239.L802 |
| MyOS2:212:U212-01 | /new_technical_gap · OD212.L505 | 11 / fa51fb59e969 | authorization_needed, reopen_when, evidence | D239.L803 |
| MyOS2:213:U213-01 | /new_technical_gap · OD213.L1976 | 10 / db310495dc9a | authorization_needed, reopen_when, evidence_needed | D239.L804 |
| MyOS2:214:U214-01 | /new_technical_gap/gates · OD214.L3200 | 10 / 79308c4196e0 | authorization_needed, evidence_needed, reopen_when | D239.L805 |
| MyOS2:215:U215-01 | /new_technical_gap/gate · D215.L4917 | 10 / b66822d9a2f5 | authorization_needed, evidence_needed, reopen_when, scope | D239.L806 |
| MyOS2:216:U216-01 | /new_technical_gap · D216.L3735 | 11 / 7b4d3df48b24 | scope, authorization_needed, evidence_needed, reopen_when | D239.L807 |
| MyOS2:217:U217-01 | /new_technical_gap · D217.L117 | 14 / 60fb208fa4f6 | scope, authorization_needed, evidence_needed, reopen_when | D239.L808 |
| MyOS2:218:U218-01 | /new_technical_gap · D218.L461 | 15 / a4b5f1e9db81 | scope, authorization_needed, evidence_needed, reopen_when | D239.L809 |
| MyOS2:219:U219-01 | /new_technical_gap · D219.L469 | 15 / 867cf2a232e8 | scope, authorization_needed, evidence_needed, reopen_when | D239.L810 |
| MyOS2:220:U220-01 | /new_technical_gap · D220.L118 | 15 / a315c367aeaf | scope, authorization_needed, evidence_needed, reopen_when | D239.L811 |
| MyOS2:221:U221-01 | /new_technical_gap · D221.L302 | 20 / 6f925db0a783 | scope, authorization_needed, evidence_needed, reopen_when | D239.L812 |
| MyOS2:222:U222-01 | /new_technical_gap · D222.L367 | 20 / a6084042f26a | scope, authorization_needed, evidence_needed, reopen_when | D239.L813 |
| MyOS2:223:U223-01 | /new_technical_gap · D223.L395 | 22 / 05a2b4941f9f | scope, authorization_needed, evidence_needed, reopen_when | D239.L814 |
| MyOS2:224:U224-01 | /new_technical_gap · D224.L416 | 22 / 73074900d600 | scope, authorization_needed, evidence_needed, reopen_when | D239.L815 |
| MyOS2:225:U225-01 | /new_technical_gap · D225.L40 | 22 / 1084b4edd2c7 | scope, authorization_needed, evidence_needed, reopen_when | D239.L816 |
| MyOS2:226:U226-01 | /new_technical_gap · D226.L43 | 22 / 211c5fea6056 | scope, authorization_needed, evidence_needed, reopen_when | D239.L817 |
| MyOS2:227:U227-01 | /new_technical_gap · D227.L41 | 20 / 9251654122be | scope, authorization_needed, evidence_needed, reopen_when | D239.L818 |
| MyOS2:228:U228-01 | /new_technical_gap · D228.L43 | 20 / 03c696df0804 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L819 |
| MyOS2:229:U229-01 | /new_technical_gap · D229.L44 | 20 / b09ec91bb14f | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L820 |
| MyOS2:230:U230-01 | /new_technical_gap · D230.L43 | 20 / 0055965cf4e1 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L821 |
| MyOS2:231:U231-01 | /new_technical_gap · D231.L44 | 20 / 2e93a17c455e | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L822 |
| MyOS2:232:U232-01 | /new_technical_gap · D232.L39 | 20 / b5d39ecf57b4 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L823 |
| MyOS2:233:U233-01 | /new_technical_gap · D233.L460-480 | 20 / 940ec51ef5c9 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L824 |
| MyOS2:234:U234-01 | /new_technical_gap · D234.L455-475 | 20 / ec1c9aa3eefe | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L825 |
| MyOS2:235:U235-01 | /new_technical_gap · D235.L465-485 | 20 / 5d4196bf0a55 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L826 |
| MyOS2:236:U236-01 | /new_technical_gap · D236.L441-461 | 20 / 14b06fb8400e | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L827 |
| MyOS2:237:U237-01 | /new_technical_gap · D237.L465-485 | 20 / 174af5241ef6 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L828 |
| MyOS2:238:U238-01 | /new_technical_gap · D238.L8252-8272 | 20 / 342720843c7a | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L829 |
| MyOS2:239:U239-01 | /new_technical_gap · D239.L880-900 | 20 / e2678aee322b | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D239.L880–900 |

U239-01 的五个比较原键依次是 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。下表为 20 个直属字段的初发键；其中五键各自接原根 /new_technical_gap。FIRST239 与 D239 的字段顺序、类型和值逐项相合。FIRST239 用其首笔顶层同名键，D239 的直属键为 /new_technical_gap/〈字段〉。

| 字段 | D239 物理原行 | FIRST239 物理窗 | 原型 / 值摘要 | 比较 |
| --- | --- | --- | --- | --- |
| qualified_id | L881 | FIRST239.L2 | str / ed13d65de38b |  |
| category | L882 | FIRST239.L3 | str / 963a72be5eec |  |
| status | L883 | FIRST239.L4 | str / 44c13fb0657d |  |
| first_recorded_by | L884 | FIRST239.L5 | str / f61480439ce8 |  |
| first_recorded_task_id | L885 | FIRST239.L6 | str / 5756d309fb7d |  |
| client_model | L886 | FIRST239.L7 | str / b6e3e7135ae9 |  |
| client_reasoning_effort | L887 | FIRST239.L8 | str / 9f8bce6a0f46 |  |
| backend_attestation | L888 | FIRST239.L9 | str / b34aae2a3a1a |  |
| first_recorded_at | L889 | FIRST239.L10 | str / 2aec219b89ac |  |
| date_timezone | L890 | FIRST239.L11 | str / 368378ead383 |  |
| scope | L891 | FIRST239.L12 | str / 0f97a7cf8834 | 是 |
| authorization_needed | L892 | FIRST239.L13 | str / 5c95b711ce4b | 是 |
| evidence_needed | L893 | FIRST239.L14-18 | list / 9a0f5869c8d9 | 是 |
| reopen_when | L894 | FIRST239.L19 | str / ea357fa9c776 | 是 |
| blocks_bounded_source_model | L895 | FIRST239.L20 | bool / fcbcf165908d |  |
| blocks_real_execution_inference | L896 | FIRST239.L21 | bool / b5bea41b6c62 |  |
| author_closed | L897 | FIRST239.L22 | bool / fcbcf165908d |  |
| related_prior_scope | L898 | FIRST239.L23-114 | dict / fef38d38735b | 是 |
| graph_origins | L899 | FIRST239.L115-3526 | dict / a2e97968e41d |  |
| sample_count | L900 | FIRST239.L3527 | int / 872261620421 |  |

U239-01 的唯一真实观察权限原句为 C309.L401。原比较 C309.L403、实施 C309.L405、Owner C309.L69、旧 88 门目录 C309.L274–361；D239.L880–900 单列新根和上述五项，旧目录不含本门。D239.L895–897 的模型阻断 false、现实推断阻断 true、作者判闭 false，D239.L900 的 sample_count 为 72；FIRST239.L3528–7028、7029–7041 各是旧比较和计数。该门保持原“同一传统能力的两个尺寸槽、三种字节上限与直接消费者”。

历史图按直接原图恢复。223–237 的 A/B 加 224 修正共 32 组，每组索引在 D239.L855–862 的 retained_historical_graphs，以及 D238 对应解码行。每个原格索引八列依次为 case、edge、原数据键、格物理行、定义或箭头原行、方向、次数、原值 SHA。D238 的直接初发身份见上表；A/B 各批的 repo/path/ref/commit/Blob 在 D239.source_versions 的原别名中直接打开。238 用 D239 的 original_238；239 用已发表原图。下表逐组列原窗。读取每格及每案/边、样本、拥有者和终点，核在原物中的单元，保留 224 对 223 的修正。

| 组 | 原图物理窗 · 含尾 SHA | 全图四数 | 选案四数 |
| --- | --- | --- | --- |
| A/original_223 | A223.L48-126 · d86f97f6a5ad | 72/32/40/32 | 27/12/15/12 |
| A/original_224 | A224.L50-128 · 56d37c177e4b | 72/36/36/36 | 27/13/14/13 |
| A/correction_224_of_223 | A224.L132-154 · fd360627b49d | 16/12/4/12 | 6/5/1/5 |
| A/original_225 | A225.L45-123 · 54d0b343006f | 72/30/42/30 | 27/11/16/11 |
| A/original_226 | A226.L55-152 · 68fc91667d4b | 90/54/36/54 | 30/19/11/19 |
| A/original_227 | A227.L61-187 · 062c80164c8b | 120/54/66/81 | 45/25/20/44 |
| A/original_228 | A228.L66-152 · f4ddb727ed82 | 80/61/19/61 | 30/23/7/23 |
| A/original_229 | A229.L71-199 · 32b41c81618f | 120/95/25/125 | 36/29/7/39 |
| A/original_230 | A230.L55-233 · 6cbc25edd492 | 168/74/94/81 | 42/19/23/22 |
| A/original_231 | A231.L58-186 · 89f72fdff0e0 | 120/75/45/75 | 36/23/13/23 |
| A/original_232 | A232.L53-211 · 2d9617a111a0 | 150/60/90/60 | 45/20/25/20 |
| A/original_233 | A233.L61-200 · 44b35ce14027 | 130/59/71/59 | 39/21/18/21 |
| A/original_234 | A234.L53-201 · 9c2eeefbe462 | 140/66/74/66 | 42/28/14/28 |
| A/original_235 | A235.L36-192 · a0cea498f4fd | 132/87/45/95 | 36/28/8/34 |
| A/original_236 | A236.L38-248 · 684905a21e5e | 182/99/83/99 | 42/20/22/20 |
| A/original_237 | A237.L38-248 · e6dab407c58f | 195/134/61/134 | 39/31/8/31 |
| A/original_238 | A238.L143-298 · b25ffab2ad68 | 144/107/37/107 | 36/29/7/29 |
| A/original_239 | A239.L85-240 · 5fc7bbd57c03 | 144/96/48/96 | 36/25/11/25 |
| B/original_223 | B223.L57-145 · c9ff5a3e23fa | 72/32/40/32 | 27/12/15/12 |
| B/original_224 | B224.L58-146 · 1e1c6911f992 | 72/36/36/36 | 27/13/14/13 |
| B/correction_224_of_223 | B224.L154-172 · cbf73d19b242 | 16/12/4/12 | 6/5/1/5 |
| B/original_225 | B225.L44-132 · 829ada72ed37 | 72/30/42/30 | 27/11/16/11 |
| B/original_226 | B226.L52-160 · fe2145bdf024 | 90/54/36/54 | 30/19/11/19 |
| B/original_227 | B227.L52-186 · 1f4970f19188 | 120/54/66/81 | 45/25/20/44 |
| B/original_228 | B228.L52-141 · e6571adaf476 | 80/61/19/61 | 30/23/7/23 |
| B/original_229 | B229.L65-207 · 4511a9d1409b | 120/95/25/125 | 36/29/7/39 |
| B/original_230 | B230.L39-220 · 5797ef285347 | 168/74/94/81 | 42/19/23/22 |
| B/original_231 | B231.L59-190 · d75858b36b36 | 120/75/45/75 | 36/23/13/23 |
| B/original_232 | B232.L38-202 · 1ec613787eeb | 150/60/90/60 | 45/20/25/20 |
| B/original_233 | B233.L48-190 · d682e59eb4c8 | 130/59/71/59 | 39/21/18/21 |
| B/original_234 | B234.L37-190 · 1c7ce2951aae | 140/66/74/66 | 42/28/14/28 |
| B/original_235 | B235.L37-180 · 096eaae466ee | 132/87/45/95 | 36/28/8/34 |
| B/original_236 | B236.L40-235 · 6a2e40bed320 | 182/99/83/99 | 42/20/22/20 |
| B/original_237 | B237.L41-261 · a85ad878ece5 | 195/134/61/134 | 39/31/8/31 |
| B/original_238 | B238.L145-312 · 45ff56daa108 | 144/107/37/107 | 36/29/7/29 |
| B/original_239 | B239.L102-269 · 7fba3bc17d60 | 144/96/48/96 | 36/25/11/25 |

36 组 4294 格，选案 1242 格。236、237、238、239 各有五份后签消费，对应 420/390/360/360 个有类型定位。239 用 FIRST239、D239、T239、E239、M239 实际的 graph_origins（D 为 /new_technical_gap/graph_origins）、/consumption_index/graphs（T）、/consumption_index/graph_sample_origins（E、M）；取各自已签原字及 /endpoints/案/cells/边。先前 34 组的接受依据及 R232-01 四组 27/27/16/30、R233-01 的 1518 关联（1484 原登、34 补登、28 单独原窗）、R234-01 五个纠正、R237 两笔补签见 I239.L435–478。各旧项直接用已冻结源及原键重开，可复用同一来源字典一次，保留完整责任、窗和实际值。

## 本题独立观察、比较和首登

要把本题的槽号、指示能力与控制编码、在位状态与变化位归属于真实插槽，须由 Owner 另授指定构建及同次被观察 PCIe 端口，取得实际能力起点和 Slot Implemented、三个寄存器各自偏移/宽度/有无/原整数、该端口到物理槽的同源对应，以及同次直接消费者实际使用的指示灯字段或两个在位位和用途。

逐 89 门的 304 个原比较键检查上述观察的等价性，列每门直接原值、原授权、既有实物、当前所缺及理由。重点逐项对照 U182-01/02 构建/类分派、U217-01 基本头、U222-01 功能坐标、U232-01 配置路由、U234-01 扩展头、U235-01 链路、U236-01 BAR、U237-01 桥窗、U238-01 PM 和 U239-01 三种尺寸。同属 PCIe 功能只给关联线索；槽能力、物理编号、注意/电源指示字段与 PDS/PDC 直接用途须有本题所列原证。

先签无新编号的两图并回读，再从初发原门独立判断是否重复。若等价，复用原限定 ID，新登 0 项；若亲见独立的技术缺口，按实际首次发现时点、至多另签一项，再写入 D。首笔列 Owner 原令和上文唯一观察条件的精确物理行、比较说明行与实施行、逐门比较、阻断、重开、两已签图三案实格和原签。新限定 ID 从这笔首签才出现。D240 初冻分别为 131/2/89/222 或 131/2/90/223；两种情形作者均保留两文档 OPEN。实观授权仍须 Owner 另下，不把合同题例当设备观测。

## 六件、实派及验收

唯一结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/。内含下列六个新常规文件。每件独立列实际消费的来源和版本、精确物理窗、所用键及用途、原型和行尾摘要。署名为该件真实作者、任务 UUID、可见型号及档位、UNATTESTED、上海原时。首次署名的前序证据只能来自已签原物。

| 原文件名 | 责任和验收 |
| --- | --- |
| MANIFEST.md | M 最后签。逐件重开另五物，复算其身份、SHA、Blob、B/LF/CR/TAB 和签时，重取 A、B 各三案原格，核旧文档补正的两个各自定位与 D00 开放。记录亲读、实际 G00 和本人签前 P13。 |
| kernel-pcie-slot-indicators.md | T 在 D 后先于 E 签。解释三槽、双灯、状态/变化四种组合。列十二案、关系、实际源和 19 个 /consumption_index/technical_source_windows/Qxx；各键实际持有其命题、用途、路径、固定版本、确切行与值摘要，取两原图、已签 D 的三案与补证。 |
| facts-and-boundaries.yaml | A 由给定原字按位计算。逐案各边列候选坐标、实际有序输入、守卫、终点、原型、原因和次数，汇总全量与三案。初签时只描述无编号的新观察条件。 |
| kernel-pcie-slot-indicators-paths.dot | B 用商余和查表自算，DOT 原文字面可读。每条实际箭头、有序完整输入、终点、类型和十二个 case 属性可分别解码；每个跳过分支保留原因。初签时同样核全文。 |
| deferred-findings.yaml | D 核原始 222 行签词、66 份初发和其原签、89 门/1168 原值/304 判据、历代直接索引。R239-01 与 R239-02 分别补证并保持开放，D00-239 单计。逐字、原序、原型复核首笔和已签两图的原格。 |
| evidence.md | E 在 T 已签后签。十九个源码引文逐槽确证，附三个版本十四词四十八处结果。每个新 Q 槽除定义、逐字窗、符号、命题、固定链接和用途外，还直接指向已签 T240 的同号实际用途键、T 的物理行、行及值 SHA、全件标识和 T 原签物理窗/原型、时间、责任。记录两原图三案和旧十九槽补正。 |

E240 先将已签 T240 登入本件实际 inputs_read/source_versions/source_ranges；核 Q01–Q19 与已签 T 的 19 项一一对应，逐行登记 T 的真实用途、各件确有的边或题设及其直接位置。只出现原图样本、总计或 T 的一条全局目录不能替代任何一槽的后签使用。T 不引用其后才产生的 E。初发新门若为 0，则 D、T、E、M 各自实核 A/B 三案；若实际首登，则首笔加入这四份原件，五份分别核 72 格。已取签时与字节摘要须能独立重开。

1. 239 同轮三件真实发表并回读后，X17 核最新后决、占锁、在途、上批停笔、240 六路径未建，另实派作者。实派者先在本人原处开读账，逐段完整收到并后次确认 28 项及末段，亲取 C310、AD239 含 I239 全文、K239。压缩后先单独只读恢复进度、末次完整返回、断点、后决，再另次续办。先期账不是接任、派单或首次业务操作。

2. G00 由实派作者本人亲取。核完整 refs/remotes/origin/time、refs/remotes/origin/master、refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/claude/dazzling-cori-q0dnyt 与固定提交。核旧 exec 543c9318f48f 为唯一预期父、原树 2764 项、六目标和写锁状态；PR16、PR17 正文与 issue 评论、行评、评审无 since 翻到空页。旧定评四字段 id、body、created_at、updated_at 逐项核验；正负标记保留逐项证据，上批唯一交付已存在，240 本人交付尚无。G01 逐字核启动原句、两枚金丝雀、源码及所用选项。

3. G02 次序为 A、B 各自初签及独立回读 → 89 门实比 → 视实际需要具名首登 → D → T → E → M。G03 从冻结成品重新解析六件、两个图的每案/边和三案、全部后签消费、源与首笔、各处最终汇总、技术/文档两项独立结论。P1 全六件连续四十位十六进制、私有路径及凭据均零；P2 逐字/原单元/命题/真实后签使用，P3 固定源，P4 限实读代码及选项，P5 外部技术断言单计，P6 仅 E 的十九个正式槽。逐件标签数为 0/0/0/0/0/19；只有实际复核十九项全同才记 19/19/0。P7 维持技术原门，P8 保全历史原物，P9 选核 1/2/3/4/5/7/8/9/11/13，6/10/12 分别核外部断言、源码差分和常规新增。P13 记本人签前原生用量。完整本地 P9、项目程序和项目脚本、预处理、编译、链接、Graphviz、VM、真实 I/O 及安全测试均 NOT_RUN。

4. 仅 X17 按真实 expected-head、force=false 和唯一父快进，保全 2764 原项，净增本批六件。活动及固定 Contents、API Blob、作者冻结原字节逐一核同。PR17 去重，暂态先查原笔，只对缺项按 Retry-After 或 63 号 10/20/40 秒复核重试。X17 先作实际 G04，同一作者另次独立 G04、确认证据和唯一正式交付，具名停笔。X17 再实派当批独审和后继设计。240 裁定、检查点、241 合同同次实发并回读，各席交回且无在途时 5/5、20/20，按 Owner 原令办理实际新老对话交接；241 首次 G00 保持未取、业务写者空，等新端另令。

## 分支控制、本人实读与签署

两枚配对分支金丝雀按完整提交/路径读取。四数依次为新行在现行、旧行在历史、旧行在现行、新行在历史；direct master 与 time 两处对象相同，历史 master 才能逐行配对辨别。固定 time 的 FLAGS 全件物理 L1–85，字节/LF/CR/TAB/SHA 为 2658/84/0/87/67d64e8ae02f；CMAKE_C_FLAGS 实际块 L57–70，赋值起行 L58。

| 分支 | 逻辑文件 | 现行/历史行 | 现/历 Blob | 现/历行 SHA | 四数 |
| --- | --- | --- | --- | --- | --- |
| time | mykernel/scripts/options_flags.cmake | 41/40 | 6019436417ad/69f129d529fe | cbbe2a0a6613/c507a180ec1d | 1/1/0/0 |
| direct_master | mykernel/scripts/options_flags.cmake | 41/40 | 6019436417ad/69f129d529fe | cbbe2a0a6613/c507a180ec1d | 1/1/0/0 |
| time | mykernel/debug/panic.c | 79/79 | 2e9d5b195559/a66882bf491d | fbc05cdd7f27/274d8814828a | 1/1/0/0 |
| direct_master | mykernel/debug/panic.c | 79/79 | 2e9d5b195559/a66882bf491d | fbc05cdd7f27/274d8814828a | 1/1/0/0 |

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

原件 265f8a5a04cd / ca21465d1319 · 78cf52c177ed，该行 196/1/0/0/35a326e1d050。[agent-workspace/conventions.md L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

原件 cbee12f2797d / ebb0e304cf48 · 3a38f239f4a8，该行 61/1/0/0/face5cd8d85d。[agent-workspace/tasks/00-gpt-task-protocol-v2.md L22](https://github.com/08822407d/MyOS2/blob/cbee12f2797d/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

原件 cbee12f2797d / 2dd70d822b3b · a60f26834a71，该行 289/1/0/0/5b7332ae86e9。[agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74](https://github.com/08822407d/MyOS2/blob/cbee12f2797d/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

本人以规范身份 MYOS2-LEAD-002-CODEX-DESIGN-240 在本席原生对话亲读 28 项和本轮实际材料。13 段原生返回 34,39,44,49,54,59,64,69,74,79,84,89,94，末段至 FULL-RULES.md L572，后次原生 99 确认。读账 d2aa7b782cac。下表的原窗摘要含原有行尾；对共用包保留实际成员名。本轮 16 项项目规范含工作令 L1–610，MA 为正式 1.1-r10.359，Mne 按派单的接收及命名治理局部实读。

| 序 | 原件/成员 | 版本 | 实读原窗/SHA | 本人原生序号 |
| --- | --- | --- | --- | --- |
| 01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | cbee12f2797d | L1–610 · 199d80aca4e3 | 34/39/44 |
| 02 | agent-workspace/README.md | cbee12f2797d | L1–52 · 3eacc59b473a | 44/49 |
| 03 | agent-workspace/conventions.md | cbee12f2797d | L1–63 · 78cf52c177ed | 49 |
| 04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | cbee12f2797d | L1–117 · 3a38f239f4a8 | 49 |
| 05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | cbee12f2797d | L1–108 · 87611ad53e68 | 49 |
| 06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | cbee12f2797d | L1–41 · 9fbdaf9a174b | 49/54 |
| 07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | cbee12f2797d | L1–45 · 3c4665950f27 | 54 |
| 08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | cbee12f2797d | L1–79 · a60f26834a71 | 54 |
| 09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | cbee12f2797d | L1–68 · 4170527390d2 | 54 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | cbee12f2797d | L1–58 · e2f8e1ad062d | 54 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | cbee12f2797d | L1–65 · 256e51a561a5 | 54 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | cbee12f2797d | L1–68 · 94610f2cbccc | 54/59 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | cbee12f2797d | L1–140 · b48ecd092860 | 59 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | cbee12f2797d | L1–59 · 078c013e797e | 59 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | cbee12f2797d | L1–67 · 15df133f06ce | 59/64 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | cbee12f2797d | L1–122 · 5663f6a293fe | 64 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | L1–17 · 747381e11a89 | 64 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | L1–35 · d93ef66c34dc | 64/69 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | L1–33 · 2895ff5b585b | 69 |
| 20 | current/behavior-guidance-entry.md | b234c6c91a2e | L1–49 · b6f90a7ded46 | 69 |
| 21 | agent-guidance/model-registry.md | b234c6c91a2e | L1–94 · d028276fd654 | 69/74 |
| 22 | README.md | 273f02080353 | L1–44 · 6470d9888f7e | 74 |
| 23 | commands/receive-mnemosyne-handoff.md | 273f02080353 | L1–86 · 27c9c8ae49f3 | 74 |
| 24 | current/human-approved-spec.md | 273f02080353 | L186–205 · 2bdde7d5727a | 74 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | L445–595 · cac638b16b60 | 74/79 |
| 26 | 07-review-kit.tar.gz!README.md | 590e4eb16508 | L1–19 · 2022395d8ee4 | 79 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | L1–94 · 8a04c2610fe0 | 79 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md | 590e4eb16508 | L1–572 · c875594cc212 | 79/84/89/94 |

同轮全文自固定提交重取，I239 为采纳的冻结独审原字节。每段均在本席原生完整返回。

| 原件与物理范围 | 含尾 SHA | 本人原生序号 | UTC · 原生事件 SHA |
| --- | --- | --- | --- |
| C309.L1–185 | d09123aea4aa | 113 | 2026-12-26T14:48:06.034Z · 6c716b0a2ec2 |
| C309.L186–502 | e652f5e4668c | 118 | 2026-12-26T14:48:15.491Z · 5d0c4d46fc79 |
| AD238.L1–390 | 2c457ac05cda | 123 | 2026-12-26T14:48:20.177Z · c16b88808a4f |
| AD238.L391–643 | e05baac8cfab | 128 | 2026-12-26T14:48:24.759Z · fcc9d4e6f213 |
| AD238.L644–907 | 7b7ca4931e3b | 133 | 2026-12-26T14:48:29.473Z · 1ab729699ded |
| K238.L1–187 | 4875dffded8e | 138 | 2026-12-26T14:48:34.570Z · a4228417686d |
| I239.L1–300 | fcc0e37a5b17 | 145 | 2026-12-26T14:48:40.774Z · 038ba87f5bc5 |
| I239.L301–548 | 68793365cba4 | 150 | 2026-12-26T14:48:44.570Z · 3c758c1f365e |
| I239.L549–805 | 8dd5bbc2430e | 169 | 2026-12-26T14:50:39.995Z · ffe075bd041a |

本人签前 P13 取自本席原生 453，UTC 2026-12-26T15:05:19.065Z，事件 0ea3c7b46a3d。按输入、缓存输入、缓存写入、输出、推理输出、总数依序，累计 8923240/8514728/0/42143/6819/8965383，最近 197158/196437/0/121/52/197279，已见最高单次输入 247353，窗口 258400。Owner 原令截至本签为 X17 原处第 4706 条，UTC 2026-12-26T10:29:56.470Z。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-240　01a2b2d1-4be1-7d71-a3f9-b5c01c787110　gpt-6.2-astra / max　UNATTESTED　2026-12-26T23:05:38.511016+08:00（上海）。
