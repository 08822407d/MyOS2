---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-PME-STATE-FIELDS-238
batch: 238
contract_number: 308
phase: 2
record_type: kernel_pci_pme_state_fields_contract
evidence_class: 固定版本源码、寄存器题值、有界普通整数及具名原件
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-238
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-238
designer_task_id: 01a2b24f-90e1-7320-acbe-22f7ef183464
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T20:41:16.740406+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: e355cab05900
preceding_release: 1746af8b7482
adopted_review_sha256_short12: 785b89570ade
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2b1e6-6634-76b0-8e4b-093e7e191f5b
execution_status: READY_FOR_DISPATCH_AFTER_MAINLINE_READBACK
activation: 237 裁定、检查点、308 合同同次实际发表回读后由 X17 另行实派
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
- agent-workspace/lead/MYOS2-LEAD-002/307-kernel-pci-bridge-address-windows-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-bar-slot-layout236-reviewed-pci-bridge-address-windows237.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/drivers/pci/probe.c
- mykernel/drivers/pci/pci.h
- I237 亲签全文、实发前冻结的采纳状态和具名独审交回
- FIRST237、两份首退、X17 与作者实际回读和作者停写
- 列册 64 件初发物、218 行原签、各案图原文、28 项本人亲读和下表固定分支原件
source_versions: 以别名、逻辑路径和各自固定提交或实际具名原件重开
source_ranges: 物理行从一计，计数和 SHA 含原行尾。类型值用原键序紧凑 UTF-8 JSON。
open_questions:
- R237-01 与 R237-02 各候具名独审，D00-237 独立开放。
- 87 项技术门逐 ID 保留最初权限、判据和重开条件。
- 把静态能力与状态字段归到实际同一功能、观察及其消费者，尚缺该项原证。
---

# 308　PCI 电源管理能力、当前状态编码与 PME 字段

给维护者两个可分别缺席的 16 位观测字和一个查询状态。输出表逐项回答可选低功耗状态是否被声明、哪个状态被声明支持 PME、控制字编码的当前状态、使能位和状态位各为何值。D3cold 在能力字有独立的一位，控制字的二位编码只到 D3hot。十二组有界题值包含单边缺字、零值、二位同时置位、互相独立的能力位以及域外比较。

## 生效条件与实发交接

Owner 在 X17 原生轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b、序号 4706 的原话为“你继续推进下一个5批任务，完成第240批后按原令办理新老对话交接。” 上海 2026-12-26 18:29:56.470。X16 原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 保有每次五批、每二十批交接、到 300 或全部提前完成即止的原令。按第 30、31 条，仅现有订阅。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED）唯一协调和发表。

第 237 批作者 MYOS2-LEAD-002-CODEX-EXEC-97（01a2b226-d91e-7e12-a78e-161d168dae67，gpt-6.2-sol / max，UNATTESTED）。执行 e355cab05900 唯一父 360b02f915bb，原树 2746 项保全，净六新增 2237057 B，实发 2752 项。上海首次 G00 19:43:32，正/负 789/2318、旧定评 211。X17 G04 20:02:06，作者 G04 20:03:17，均 790/2317、定评 212。作者 20:04:44.124954 具名停写。本人回读凭据 49446111c09e，停写原签 159779e9f3d9。[第 237 批发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8092438312)

独审 MYOS2-LEAD-002-CODEX-REVIEW-237（01a2b23d-9e86-71f3-b040-87aeb5fbc3d0，gpt-6.2-astra / max，UNATTESTED）上海 20:23:10.660 末签 I237，X17 采纳。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。十五案的两图各 195/134/61/134，V02/V11/V15 各图 39/31/8/31，P6 作者和独审均 16/16/0。作者冻结 128/1/87/216，审后 129/2/87/218，四数为已闭文档、开放文档、技术待证、限定 ID 总数。R236-01 与 D00-236 分签 CLOSED，D00-235 保持 EMPTY，R237-01、R237-02 与 D00-237 开放。

237 裁定、检查点及 308 合同实际 G04 前为本窗 1/5、本代 16/20、X17=16，成立后为 2/5、17/20、X17=17。238 属 236–240 同一授权窗，待 X17 按真实状态另派，下一个作者序号 98。作者、独审均未派，首次 G00 未取，首项未发起、目录未建，业务写者 0。240 裁定、检查点与 241 合同实际回读后记 5/5、20/20、X17=20，核完后台和在途，依令交接。241 停在派作者前等 Owner 新令。历史 C12=9、C13=1、X14=22、X15=10、X16=20。若分析尚在继续，260、280 同律。

## 固定来源和原签

Git 逻辑源为 08822407d/MyOS2。下列数目依次为字节、LF、CR、TAB，SHA-256 与 Git Blob 各取短12。工作令和公开分支均以实际提交定位。I237 是 X17 已采纳的原报告，未来 AD237 与 K237 须在同次实际发表后核真实提交、完整外层、出现次数、字节偏移、行窗和内签，现未给其预期对象号。

| 别名 | 逻辑路径或具名原件 | 提交 / Blob | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- |
| M237 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md](https://github.com/08822407d/MyOS2/blob/e355cab05900/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md) | e355cab05900 / 245e8a5bc2e4 | 133469/62/0/0 · 8ccc1ecb259d |
| T237 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md](https://github.com/08822407d/MyOS2/blob/e355cab05900/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md) | e355cab05900 / fe180892493f | 69760/90/0/0 · 7fb9e00ca9f2 |
| A237 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/e355cab05900/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml) | e355cab05900 / 1cabfae56530 | 105398/249/0/0 · 901b6f125fac |
| B237 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot](https://github.com/08822407d/MyOS2/blob/e355cab05900/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot) | e355cab05900 / 568ccd39cf60 | 126262/262/0/0 · f1632935b37b |
| D237 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/e355cab05900/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml) | e355cab05900 / c0d0467dc143 | 1718907/489/0/0 · 59620916def3 |
| E237 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md](https://github.com/08822407d/MyOS2/blob/e355cab05900/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md) | e355cab05900 / 2fd4bf8f37e2 | 83261/188/0/81 · 0555d36e17a7 |
| C307 | [agent-workspace/lead/MYOS2-LEAD-002/307-kernel-pci-bridge-address-windows-contract.md](https://github.com/08822407d/MyOS2/blob/1746af8b7482/agent-workspace/lead/MYOS2-LEAD-002/307-kernel-pci-bridge-address-windows-contract.md) | 1746af8b7482 / 450ed2e055f6 | 56726/428/0/0 · d11fd6d2f757 |
| AD236 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md](https://github.com/08822407d/MyOS2/blob/1746af8b7482/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md) | 1746af8b7482 / a7d12dd6dbc3 | 80297/847/0/0 · 8234ecd09581 |
| K236 | [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-bar-slot-layout236-reviewed-pci-bridge-address-windows237.md](https://github.com/08822407d/MyOS2/blob/1746af8b7482/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-bar-slot-layout236-reviewed-pci-bridge-address-windows237.md) | 1746af8b7482 / 6a66d523b185 | 12618/182/0/0 · 9b9bf4be4fc1 |
| I237 | 第237批独审原稿，提交核回后以 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md 中唯一嵌入原文复开 | 具名原字节 / 8969168b95fd | 84015/812/0/0 · 785b89570ade |
| FIRST237 | U237-first-record.json，EXEC-97 首笔 | 具名原字节 / 78cdf224d9f2 | 503633/19152/0/0 · e4b038cbe22c |
| R1 | R237-01-first-review.json，REVIEW-237 首退 | 具名原字节 / d705a5ae3c42 | 23872/837/0/0 · 12b1d6bc11d9 |
| R2 | R237-02-first-review.json，REVIEW-237 首退 | 具名原字节 / 859a5413192e | 7699/245/0/0 · cc74f873e796 |

I236 在 AD236.L84–847，起始字节 3779，原稿 Blob 251c756f92cc、全文 a0c478fcb06e。I237 与独审交回 d5a05434e232、X17 mainline_verdict 的 SHA、范围、身份、两开一闭相合。取 238 的真实启动点时再重开实际 AD237（含 I237 全文）、K237 和 C308 全文。已发 C307、AD236、K236 保留上表固定版本。

实发六件签名来自同一 EXEC-97 的各次原笔，见 I237.L250–255，逐件从上表原件重取。A237.L249 上海 19:47:33.482756，B237.L38 为 19:47:33.489080，D237.L489 为 19:56:50.108149，T237.L31 为 19:58:41.333965，E237.L31 为 19:58:41.803620，M237.L31 为 19:58:42.046705。首笔介于两图与 D 之间。

| 源码别名 / 路径 | time a039d9803ade | direct master 265f8a5a04cd | historical master e8e60cd19540 | B/LF/CR/TAB |
| --- | --- | --- | --- | --- |
| REG · mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d / 2b63a298f700 | c94ea649681d / 2b63a298f700 | c94ea649681d / 2b63a298f700 | 61841/1136/0/2973 |
| DEV · mykernel/include/linux/device/pci.h | ea7f708f9879 / 775cc51862f7 | ea7f708f9879 / 775cc51862f7 | ea7f708f9879 / 775cc51862f7 | 105777/2815/0/5672 |
| PROBE · mykernel/drivers/pci/probe.c | e808a2e9aa98 / 95278ad0ab1f | e808a2e9aa98 / 95278ad0ab1f | e808a2e9aa98 / 95278ad0ab1f | 8664/301/0/389 |
| PDECL · mykernel/drivers/pci/pci.h | 838b762151d2 / ad143ff74cdd | 838b762151d2 / ad143ff74cdd | 838b762151d2 / ad143ff74cdd | 28252/822/0/1120 |

同一路径的三提交在此四种文件上分别核版本和原字节，表中每格是该版本的 Blob / 全文 SHA。REG 和 DEV 供 238 的题值与字段，PROBE 和 PDECL 供两项文档复开。两个目录内核对历史选题，固定 lead 1746af8b7482 的主线下 951 个叶文件、exec e355cab05900 的本工单结果下 1582 个叶文件。按完整词 PCI_PM_CAP_PME_MASK、PCI_PM_CAP_PME_D3cold、PCI_PM_CTRL_STATE_MASK、PCI_PM_CTRL_PME_ENABLE、PCI_PM_CTRL_PME_STATUS，两个目录文本均零命中。三版 mykernel 各五处，分别为 REG.L246、251、254、256、259 的宏定义。发布 238 E 时将十五个版本化单行、五个符号的各自命中计数和三个文件身份直接入本件索引。

217 解析基本头字段，222 核功能坐标，232 核访问路由，234 核扩展能力头，235 核链路速度/宽度，236 核 BAR 槽和 ROM，237 核桥地址窗口。本包增加同一传统 PM 能力的 PMC/PMCSR 独立观测、五位支持向量与四个可编码状态的对照。工程边界是寄存器内容怎样被解释，真实唤醒、设备电源策略、配置写入及状态迁移仍须独立原证。

## 两字、五种查询状态和十二案

输入为已知能力起点 B、ID、一份属于 B+2 的 PMC 字 P 和一份属于 B+4 的 PMCSR 字 C、查询状态 Q。起点与 ID 已由题给，字可缺席。输入的地址均为十六进制字节偏移、字为 u16、且只读，地址计算使用普通整数。Q=0/1/2/3/4 分别表示 D0、D1、D2、D3hot、D3cold。仅在 ID=01 后归属两偏移，保持两个存在位。错误 ID 时即使原字非零也只记 WRONG_CAP。合格能力下两字都缺为 NO_WORDS，单边仍可形成 CAP_ONLY 或 CTRL_ONLY，双边为 BOTH。

A 从位域向结果推。P 的位 9、10 各给 D1/D2 可选能力。(P & 0xf800) >> 11 得五位向量，分别查询 Q 位和 C 可编码状态所指的一位。C 的低二位得编码 0–3，同时分别读取 0x0100 和 0x8000。两旗共置的布尔值只对这一份 C 成立。Q=4 的控制字相等比较返回 OUT_OF_ENCODING 并不给真假。C 缺席的理由为 MISSING_CTRL，P 缺席为 MISSING_PMC，错误 ID 优先。若 Q 不是 1 或 2，optional_Q 为 NOT_APPLICABLE。非 PM 不展开后续字段。某些可用字段为 0，必须保留数值。

B 从查询结果向输入追，在固定状态名表中选择掩码 0800/1000/2000/4000/8000，分别在 P 的五个原位判定，或把 P 与 C 展开成低位在先的布尔表，再用对应的布尔项、低二位的四项真值表和两位四组合表重建。B 自行算出原始位置和输出值，保留与 A 不同的局部节点和显式等价映射。D3cold 查询仅选能力位 15。当前 C=3 的能力交叉查询只选 P 位 14。不得由支持位、使能/状态组合推导已发起 PME、获准入态、正在 D3cold 或清除状态的语义。

| 案 | B / ID | P / C | Q | 分类 | D1/D2 · 向量 | wake_Q / optional_Q | C态 · E/S · 双置 | 同态 / 当前态的支持 | 正格 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 40 / 05 | ffff / 8103 | 4 | WRONG_CAP | — · — | — / — | — · — · — | — / — | 2 |
| V02 | 44 / 01 | 缺 / 缺 | 0 | NO_WORDS | — · — | — / — | — · — · — | — / — | 3 |
| V03 | 50 / 01 | 0000 / 0000 | 0 | BOTH | 0/0 · 0 | 0 / — | 0 · 0/0 · 0 | 1 / 0 | 11 |
| V04 | 60 / 01 | 1000 / 0101 | 1 | BOTH | 0/0 · 2 | 1 / 0 | 1 · 1/0 · 0 | 1 / 1 | 12 |
| V05 | 70 / 01 | 0200 / 8001 | 1 | BOTH | 1/0 · 0 | 0 / 1 | 1 · 0/1 · 0 | 1 / 0 | 12 |
| V06 | 80 / 01 | 2400 / 8102 | 2 | BOTH | 0/1 · 4 | 1 / 1 | 2 · 1/1 · 1 | 1 / 1 | 12 |
| V07 | 90 / 01 | 4000 / 0003 | 4 | BOTH | 0/0 · 8 | 0 / — | 3 · 0/0 · 0 | — / 1 | 10 |
| V08 | a0 / 01 | 8000 / 8103 | 4 | BOTH | 0/0 · 16 | 1 / — | 3 · 1/1 · 1 | — / 0 | 10 |
| V09 | b0 / 01 | f800 / 缺 | 3 | CAP_ONLY | 0/0 · 31 | 1 / — | — · — · — | — / — | 6 |
| V10 | c0 / 01 | 缺 / 8002 | 2 | CTRL_ONLY | — · — | — / — | 2 · 0/1 · 0 | 1 / — | 7 |
| V11 | d0 / 01 | 8fff / 7efa | 0 | BOTH | 1/1 · 17 | 1 / — | 2 · 0/0 · 0 | 0 / 0 | 11 |
| V12 | e0 / 01 | 6000 / 8103 | 3 | BOTH | 0/0 · 12 | 1 / — | 3 · 1/1 · 1 | 1 / 1 | 11 |

“—”表示该位置没有值，成品须区分上文各原因。十六进制原字之外的结果和向量表均十进制。V04/V05 分别使 D1 可选支持与从 D1 的 PME 支持得相反组合。V07/V08 给相同控制态和查询而互换两种 D3 支持。V09/V10 检查单边，V11 掩去无关位并保留一个可比较的假。每案独立列两物理偏移或不适用、真实存在位、原字段、有序输入、各中间类型、输出和可宣称范围。

| 逻辑边 | 输入到输出 | 取数条件 | 消费 |
| --- | --- | --- | --- |
| E01 | ID → is_pm | 每案 | 以观测 ID 等于 01 产生真假，错误能力也消费一次 |
| E02 | is_pm + base → offsets | 命中 PM | P、C 偏移为 base+2、base+4，各带独立存在位 |
| E03 | P → optional_D1_D2 | PM 且 P 有 | 取位 9 和 10，依序 (D1,D2) |
| E04 | P → vector | PM 且 P 有 | 取位 11 至 15，向量顺序从 D0 到 D3cold |
| E05 | vector + Q → wake_Q | PM 且 P 有 | 查询状态的原支持位，零值也有消费 |
| E06 | optional_D1_D2 + Q → optional_Q | PM 且 P 有且 Q=1 或 2 | 仅选择查询状态的可选能力位 |
| E07 | C → observed | PM 且 C 有 | 低二位给可表示的当前编码 |
| E08 | C → enable_status | PM 且 C 有 | 各取位 8、15，输出有序 (使能,状态) |
| E09 | observed + Q → match | PM 且 C 有且 Q≤3 | 比较两个同域整数；Q=4 标注域外 |
| E10 | enable_status → both_flags | PM 且 C 有 | 两位普通布尔交，仅表两个字段同时置位 |
| E11 | vector + observed → wake_observed | PM 且 P、C 均有 | 查由 C 编码选中的 P 能力位 |
| E12 | case_evidence → result | 每案 | 合并已有值、依赖缺席原因和输入分类，零值保留 |

A、B 各展开 12×12 个候选格。每格保留本图方向、实际端点、候选栈和实际输入的有序坐标、存在门、零次原因、带类型值与 0/1 次。E02 在能力正确即产生两偏移，原字缺席互不阻断。E12 在每案做一次汇总，错误 ID 也有证据。结构箭头可用代表端点，复合输入的全序坐标须能从本格还原。每案下表正格数，负格=12−正格。全量及 V04/V08/V10 三案分别核案、核边、核合计。

| 指标 | E01 | E02 | E03 | E04 | E05 | E06 | E07 | E08 | E09 | E10 | E11 | E12 | 候选/正/零/次数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 全量各图 | 12 | 11 | 9 | 9 | 9 | 3 | 9 | 9 | 7 | 9 | 8 | 12 | 144/107/37/107 |
| 三案各图 | 3 | 3 | 2 | 2 | 2 | 1 | 3 | 3 | 2 | 3 | 2 | 3 | 36/29/7/29 |

## 定义内引文与命名源窗

本合同的设计 P6 为 0/0/0。实派作者的正式 P2 引文计划集中在 E238 的以下 19 槽。每槽按固定 time 原文件内 1–5 个连续物理行逐字重取，保留缩进和行尾，逐条附真实定义、链接、命题与实际后签消费者。表内是定位和摘要。P6 实值由六件终稿重新统计。结构体的物理定义范围为 DEV.L500–709，类型标签 pci_dev 与别名 pci_dev_s 同时标明，546 附近的 current_state 为注释。头文件位域提供形状，实际是否赋值另看活动实现。

| 槽 | 完整定义 | 定义内原窗 | B/LF/CR/TAB · SHA | 用途 |
| --- | --- | --- | --- | --- |
| Q01 | PCI_CAP_ID_PM | [REG.L210](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L210) | 53/1/0/4 · ec44718b6815 | 能力 ID |
| Q02 | PCI_PM_PMC | [REG.L237](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L237) | 54/1/0/4 · eee04077c62e | PMC 偏移 |
| Q03 | PCI_PM_CTRL | [REG.L253](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L253) | 61/1/0/4 · d53e415405e8 | 控制字偏移 |
| Q04 | PCI_PM_CAP_D1 | [REG.L243](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L243) | 61/1/0/4 · b95b52e6d167 | 可选 D1 |
| Q05 | PCI_PM_CAP_D2 | [REG.L244](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L244) | 61/1/0/4 · c1b9a84e63ec | 可选 D2 |
| Q06 | PCI_PM_CAP_PME_MASK | [REG.L246](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L246) | 76/1/0/3 · 7fd7f4a121bd | 完整支持向量 |
| Q07 | PCI_PM_CAP_PME_SHIFT | [REG.L252](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L252) | 69/1/0/3 · 4fabc3846f33 | 向量移位 |
| Q08 | PCI_PM_CAP_PME_D0 | [REG.L247](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L247) | 54/1/0/3 · db29d7c303e0 | D0 查询 |
| Q09 | PCI_PM_CAP_PME_D1 | [REG.L248](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L248) | 54/1/0/3 · 1c21445c5e13 | D1 查询 |
| Q10 | PCI_PM_CAP_PME_D2 | [REG.L249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L249) | 54/1/0/3 · 97b49c9cf07c | D2 查询 |
| Q11 | PCI_PM_CAP_PME_D3hot | [REG.L250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L250) | 63/1/0/3 · b2232e889eeb | D3hot 查询 |
| Q12 | PCI_PM_CAP_PME_D3cold | [REG.L251](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L251) | 65/1/0/3 · 325ec329bf04 | D3cold 查询 |
| Q13 | PCI_PM_CTRL_STATE_MASK | [REG.L254](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L254) | 77/1/0/3 · d67773c0cb7d | 控制态二位 |
| Q14 | PCI_PM_CTRL_PME_ENABLE | [REG.L256](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L256) | 61/1/0/3 · 81317e8a190d | 使能 |
| Q15 | PCI_PM_CTRL_PME_STATUS | [REG.L259](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L259) | 61/1/0/3 · d330da1c09a5 | 状态 |
| Q16 | PCI_D3hot | [DEV.L354](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L354) | 47/1/0/4 · bbd9ecf9e712 | 热态编码 |
| Q17 | PCI_D3cold | [DEV.L355](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L355) | 48/1/0/4 · 3af53794355a | 冷态查询编码 |
| Q18 | pci_dev（typedef struct pci_dev） | [DEV.L548–550](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L548-L550) | 150/3/0/28 · e2add5e78db3 | 软件成员和五位宽 |
| Q19 | pci_dev（typedef struct pci_dev） | [DEV.L552–553](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L552-L553) | 138/2/0/12 · 99c867cc3658 | 两个可选状态的一位成员 |

P2 五个逐位掩码分别查本身定义。DEV.L351–355 另作编码导航，REG.L245 的单个位不得当作五位总掩码。每当正文、搜索或表格以单行声称某语义，逐文件登记该确切行和所用版本。不同提交使用同一 Blob 也各保留真实 ref。原搜索中的声明、注释、定义、调用以其角色入索引。

## 两项文档补正及独审签闭

R237-01 的限定 ID 为 CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01。首见为上海 20:14:55.839、独审原生 344，20:16:59.027 首签 R1。E237.L26/27/28 分别是 18 项文件版本、178 个源窗、/consumption_index/symbol_search。独立重搜三个固定提交 mykernel 内 12 个完整词，均实得 15 行，其中 14 行被旧表直接列为 definition_path_matches，另有一条参与计数的驱动私头声明。三版共 45 个命中、42 个明列，后者缺 32 个精确单行，全体缺 35 行。12 个文件版本内原有 3 个、缺 9 个。

| 原符号 | 命中单行 · 角色 | 含尾 B/LF/CR/TAB · SHA | time/直接/历史原单行 |
| --- | --- | --- | --- |
| pci_setup_device | PDECL.L243 · 驱动声明 | 42/1/0/1 · 1652757bb589 | 0/0/0 |
| pci_setup_device | PROBE.L102 · 函数说明行 | 68/1/0/0 · b2ee3207220f | 0/0/0 |
| pci_setup_device | PROBE.L111 · 函数定义 | 37/1/0/0 · f665d57d317f | 0/0/0 |
| pci_setup_device | PROBE.L299 · 实际调用 | 28/1/0/3 · 9850ecc7e032 | 0/0/0 |
| PCI_base_configuration_space | DEV.L114 · 结构定义 | 45/1/0/1 · 63ca98f9f7bb | 0/0/0 |
| PCI_IO_RANGE_TYPE_MASK | REG.L136 · 宏定义 | 64/1/0/3 · de60b2d30310 | 1/0/0 |
| PCI_IO_RANGE_TYPE_16 | REG.L137 · 宏定义 | 36/1/0/2 · bf0632175a5e | 1/0/0 |
| PCI_IO_RANGE_TYPE_32 | REG.L138 · 宏定义 | 36/1/0/2 · ba6a23c0d599 | 1/0/0 |
| PCI_IO_RANGE_MASK | REG.L139 · 宏定义 | 68/1/0/2 · 065aa4bd3b1e | 1/0/0 |
| PCI_MEMORY_RANGE_TYPE_MASK | REG.L144 · 宏定义 | 44/1/0/1 · cfbd7f7065ff | 1/0/0 |
| PCI_MEMORY_RANGE_MASK | REG.L145 · 宏定义 | 42/1/0/2 · e8ab02c2e561 | 1/0/0 |
| PCI_PREF_RANGE_TYPE_MASK | REG.L148 · 宏定义 | 42/1/0/1 · 0428258fb4f0 | 1/0/0 |
| PCI_PREF_RANGE_TYPE_32 | REG.L149 · 宏定义 | 38/1/0/2 · 343205656cdd | 1/0/0 |
| PCI_PREF_RANGE_TYPE_64 | REG.L150 · 宏定义 | 38/1/0/2 · 7f03fb2bae29 | 1/0/0 |
| PCI_PREF_RANGE_MASK | REG.L151 · 宏定义 | 40/1/0/2 · 3c738a93d801 | 1/0/0 |

三版 15 行各按上表实际 word、相对路径、提交和单行重取。对 E237 原命名键逐个复核 files/lines 与 definition_path_matches。pci_setup_device 每版 2 个文件 4 行，其余 11 词各 1 文件 1 行。time 明列缺 4、全体缺 5，直接与历史各缺 14、15。E238 建 /repairs/R237-01 的逐版本补正，列旧件与新件签者、复开值、旧文件/单行登记布尔、计数、角色、链接与用途。D238 对本项列提出者、条件、原 E 的三键和独立复核证据，T/E/M 各保本件实际消费键。旧 E 的 16 个实引须各自重核，声明及搜索次数另计。独审以全部 45 原行、三个旧计数、九个漏文件、新件各自能独取及旧引文完整为本项签闭条件。

R237-02 的限定 ID 为 CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02。首见上海 20:15:25.461、原生 367，20:16:59.427 首签 R2。保留 FIRST237 与 D237 的两个原消费错误、前者 /first_comparison/MyOS2:236:U236-01/original_criteria_index 以及后者 /technical_gates/MyOS2:236:U236-01/frozen_index，另保两原件 source_ranges 对空行的错误用途和 D237 中仍正确的 original。FIRST237 的本人和实际首时不能由后人替签。

| 原位置 | 用途 | 含尾 B/LF/CR/TAB · SHA |
| --- | --- | --- |
| C307.L319 | U236-01 有型原根导航行 | 127/1/0/0 · 10ac013df5fb |
| C307.L320 | 旧错指，实物只有 LF | 1/1/0/0 · 01ba4719c80b |
| C307.L321 | 五个判据的导航行 | 585/1/0/0 · 779465724711 |
| D236.L255-340 | 旧表 85 门，不含 U236-01 | 306201/86/0/0 · c086e338134b |
| D236.L441-461 | 20 键新原根 /new_technical_gap，值短12 14b06fb8400e | 33974/21/0/0 · df6bdd331424 |
| FIRST237.L5264 | 错指空行的直接字段 | 45/1/0/0 · 588e95cfe16c |
| D237.L27 | 原 source_ranges 对空行的用途 | 1047912/1/0/0 · ff87e8441196 |
| D237.L342 | 该门 frozen_index 错，original 正确 | 8969/1/0/0 · 37663aaab7fc |

| 判据键（前缀 /new_technical_gap/） | U236 初发物理行 · 类型值 SHA | U237 初发物理行 · 类型值 SHA |
| --- | --- | --- |
| scope | D236.L452 · 079ef68c538a | D237.L476 · 9d0b4a87f76b |
| authorization_needed | D236.L453 · ce7edeed482a | D237.L477 · 689daa52a88b |
| evidence_needed | D236.L454 · c4be43e5777e | D237.L478 · 29b2fb48116f |
| reopen_when | D236.L455 · 6399ed74c33a | D237.L479 · 47c62a059088 |
| related_prior_scope | D236.L459 · 39dc01ceb412 | D237.L483 · 61bb21d6a1af |

D238 另建 /repairs/R237-02，登记 FIRST237 原键、两个 source_ranges、D237.L342 的两种指针、D236 原表 85 门/284 判据、实际 U236-01 的 20 键与五个有类型值及 C307 正确两行。FIRST237 里的 C307.L76 是标题，原令是 C307.L78、Owner 原轮及 D237.L487 所指直接用处。若首次技术门实际成立，新首笔的比较表自身也须对既有门使用本表纠正后的确切键和物理行。T/E/M 各自复开其消费的 D238 补正条目、所指原键和真实末签。独审分别反查旧错指、原根、五判据、直接身份、真正消费者以及后签原字节，方可判本项。

以 I237.L761、L762 的各自首退、L764 的 D00 原签为起点。两项分列 OPEN 或具名判闭的理由、时刻、原证、实际消费者。D00-237 只有这两位成员，另作一次集合核对，两项都可签闭才可独立签 CLOSED。任一悬而未决则列出限定 ID，保持 OPEN。作者提交补证，签闭属于其后的独立审查。既有 R236-01 的 I237.L87、759 与 D00-236 的 L89 各自有效，D00-235 的原签见 I235.L683。

## 继承账与可直接复开的原件

I237.L545–762 是固定的 218 行六列具名原签，整窗 31562/218/0/0 · af2f52412aa9，末签 I237.L812 6489d207d4a3。按第一列完整限定 ID 唯一取行，保留其余五列原字、该行含尾摘要、当时署名与签时。I237.L545–759 前 215 个 ID 可与 D237.L41–255 一一对应，L760 是 U237-01 的首登，L761–762 为 R1/R2。D238 后继的原签词必须逐项处理全部 218 项，分别标已闭、开放文档和技术待证。D00 另列。旧报告无某现代头字段时保留其当年实际签法。

下表每行直达初发材料。源路径统一为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/<目录>/deferred-findings.yaml，提交 / Blob / 全文 SHA 逐文件固定。每个门格依次给限定 ID 尾号、原根键、原物理窗、字段数、按原序有型根 SHA、判据个数、D237 直接登记物理行。完整 ID 取 I237 六列表或原对象中的 qualified_id，保留早期限定法。原 C307 只作交叉证，64 件直接从初发提交重开。

| 初发别名 · 目录 | 初发提交 / Blob / SHA | 限定门及直接定位 |
| --- | --- | --- |
| OD174 · kernel-packed-bcd-174 | b1399c949365 / c81b9a45724b / 398b6196d06c | U174-01 /evidence_boundaries/0 L51-67 10键 8f7f3b7c4389 / 3 / 257<br>U174-02 /evidence_boundaries/1 L68-82 10键 dd82110248ee / 3 / 258 |
| OD175 · kernel-rtc-calendar-fields-175 | 3221fd6694e9 / a66a6c581707 / 5ecce74e398f | U175-01 /evidence_boundaries/0 L527-546 11键 f61fb0ce4690 / 3 / 259<br>U175-02 /evidence_boundaries/1 L547-562 10键 47066cde47cb / 3 / 260 |
| OD176 · kernel-wide-product-scaling-176 | bebc77514916 / 77c1375c5c4a / 28dcd06f772c | U176-01 /evidence_boundaries/0 L474-493 10键 54a253f60c28 / 3 / 261<br>U176-02 /evidence_boundaries/1 L494-508 10键 8df9cbf6797d / 3 / 262 |
| OD177 · kernel-integer-rounding-177 | b96fa017a84c / 49c4f06742a6 / f79eb0bea32a | U177-01 /evidence_boundaries/0 L841-875 11键 8ca506a36211 / 3 / 263<br>U177-02 /evidence_boundaries/1 L876-898 11键 9171b2985fd6 / 3 / 264 |
| OD178 · kernel-bit-rotation-sign-extension-178 | 44222d7c168a / c55110b0bba0 / e3422e41eb11 | U178-01 /evidence_boundaries/0 L472-506 12键 2bd643613bef / 3 / 265<br>U178-02 /evidence_boundaries/1 L507-540 12键 116441e01f78 / 3 / 266<br>U178-03 /evidence_boundaries/2 L541-569 12键 e72d0750ef4d / 3 / 267<br>U178-04 /evidence_boundaries/3 L570-602 12键 bfa745a2b46e / 3 / 268 |
| OD179 · kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 / 0366cee79d7c / 1aa7483a310e | U179-01 /current_evidence_boundaries/0 L733-773 11键 4a7a30f5305e / 3 / 269<br>U179-02 /current_evidence_boundaries/1 L774-814 11键 39b9bd87383a / 3 / 270 |
| OD180 · kernel-elf-info-fields-180 | 341c0ed276d6 / 441fb44a45b7 / f493b3e6e9e5 | U180-01 /new_technical_items/0 L507-545 11键 995ce3ec923b / 3 / 271<br>U180-02 /new_technical_items/1 L546-568 11键 e924ed2b54f8 / 3 / 272 |
| OD181 · kernel-device-number-fields-181 | f604678d9ef1 / 3dc3a8a1770b / aa103613d1de | U181-01 /new_technical_gaps/0 L799-853 12键 9c8e65a25001 / 3 / 273<br>U181-02 /new_technical_gaps/1 L854-904 11键 c7e1dbd6eae1 / 3 / 274 |
| OD182 · kernel-pci-class-dispatch-182 | 792c5000c8c5 / e4507e5d6c53 / cc9d65f15dd7 | U182-01 /new_technical_gaps/0 L777-793 11键 f9f47b6a7550 / 3 / 275<br>U182-02 /new_technical_gaps/1 L794-809 11键 3d3788020dbc / 3 / 276 |
| OD183 · kernel-keyboard-scancode-consumption-183 | e6afac9fce0a / e9a32ec83af6 / f90cf6343285 | U183-01 /new_technical_gaps/0 L736-754 11键 0afb35d5afb4 / 3 / 277<br>U183-02 /new_technical_gaps/1 L755-770 11键 ca4b72d80ce2 / 3 / 278 |
| OD184 · kernel-tty-positioned-output-184 | 2c5f2b3a0c4c / 54639bb4ce70 / ecb6348da76a | U184-01 /new_technical_gaps/0 L1088-1098 11键 8606b5863a0a / 3 / 279<br>U184-02 /new_technical_gaps/1 L1099-1109 11键 722b5a6623c7 / 3 / 280<br>U184-03 /new_technical_gaps/2 L1110-1120 11键 f149f8e51306 / 3 / 281 |
| OD185 · kernel-errno-name-lookup-185 | 3e453ef865ee / b0868cf01fcd / ac18921c7d91 | U185-01 /new_technical_gaps/0 L1869-1892 11键 bb24931b2e8d / 3 / 282<br>U185-02 /new_technical_gaps/1 L1893-1908 11键 1d3bf9bb6518 / 3 / 283 |
| OD186 · kernel-bitmap-complement-186 | a920ec4d1014 / 56094b21993c / f10fc78cfaee | U186-01 /new_technical_gaps/0 L3733-3748 11键 59eb2c2532dc / 3 / 284<br>U186-02 /new_technical_gaps/1 L3749-3764 11键 e186bf0abdf6 / 3 / 285<br>U186-03 /new_technical_gaps/2 L3765-3781 11键 4616ba43d896 / 3 / 286 |
| OD187 · kernel-fat-alias-checksum-187 | c7ec472fb901 / 9e1ff679245e / ccc0bdf06a36 | U187-01 /new_technical_gaps/0 L908-923 11键 b663144fe8c9 / 3 / 287<br>U187-02 /new_technical_gaps/1 L924-939 11键 35096968716b / 3 / 288 |
| OD188 · kernel-ata-identify-capacity-188 | 40460128d004 / a7234c53395b / 40c213b784e2 | U188-01 /new_technical_gaps/0 L930-940 11键 38f414ec9979 / 3 / 289<br>U188-02 /new_technical_gaps/1 L941-951 11键 d2ef394cb780 / 3 / 290 |
| OD189 · kernel-ata-disk-naming-189 | e8a607809191 / cbf9e9cb4833 / 9a332a0f31e3 | U189-01 /new_technical_gaps/0 L2126-2160 11键 637a16f5c419 / 3 / 291<br>U189-02 /new_technical_gaps/1 L2161-2189 11键 5f438cc55ea1 / 3 / 292 |
| OD190 · kernel-ata-sector-geometry-190 | 06c13a4e7176 / d96df92b3c61 / 4c0e6b702b99 | U190-01 /new_technical_gaps/0 L913-928 11键 b8d34f9f2787 / 3 / 293<br>U190-02 /new_technical_gaps/1 L929-943 11键 140f472a0385 / 3 / 294 |
| OD191 · kernel-ata-multiple-count-191 | bca848e9ff22 / d4d815625f1d / e15fc8599a69 | U191-01 /new_technical_gaps/0 L1920-1936 11键 bb9c87e3c93e / 3 / 295<br>U191-02 /new_technical_gaps/1 L1937-1951 11键 5e438a401f48 / 3 / 296 |
| OD192 · kernel-ata-taskfile-address-192 | 5d728b2a17cd / 58841c9fb573 / b01ced01cebc | U192-01 /new_technical_gaps/0 L3353-3399 11键 27fa5756e9f5 / 3 / 297<br>U192-02 /new_technical_gaps/1 L3400-3434 11键 a6d53dc8e1b7 / 3 / 298 |
| OD193 · kernel-ata-flush-capability-193 | 6d5a42f56122 / f88a0a4333ba / 63c4238d7a8d | U193-01 /new_technical_gaps/0 L266 11键 7706402024c7 / 3 / 299 |
| OD194 · kernel-ata-protocol-classification-194 | 1c334a46913b / f7244bcd63b3 / e1bf4828b866 | U194-01 /new_technical_gaps/0 L315 11键 490b3f3690c5 / 3 / 300 |
| OD195 · kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b / cf9118a9a75f / 920039973601 | U195-01 /new_technical_gaps/0 L233 11键 a0cc8aa31ed4 / 3 / 301 |
| OD196 · kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 / 6a73a3eb70f8 / b2bebf2b1a83 | U196-01 /new_technical_gaps/0 L175 11键 aedf8ebdd52e / 3 / 302 |
| OD197 · kernel-ata-sct-capabilities-197 | cc6afad68774 / 76c29ce79ada / 0a54c8e9ff91 | U197-01 /new_technical_gaps/0 L252 12键 e8ee4ff11fdf / 3 / 303 |
| OD198 · kernel-ata-status-returns-198 | b726e21576be / 2e987252e037 / fea5f53d413e | U198-01 /new_technical_gaps/0 L418 14键 2513944c48ee / 5 / 304 |
| OD199 · kernel-ata-cache-settings-199 | e0e958f2f59d / 7ec8b1f35322 / 638b82133d74 | U199-01 /new_technical_gaps/0 L170 13键 343279a3e580 / 5 / 305 |
| OD200 · kernel-byte-case-mapping-200 | 1e3cea1b4afd / beebd5fe6c80 / 6668aecdfb02 | U200-01 /new_technical_gaps/0 L166 9键 8b256f7bd3bd / 2 / 306 |
| OD201 · kernel-count-page-orders-201 | 98129d5da5ed / 3275c3664b30 / 54578677248f | U201-01 /new_technical_gaps/0 L174 10键 14e2fa89b303 / 1 / 307 |
| OD202 · kernel-cpu-identity-fields-202 | 477102a8ac40 / 92c677039d6b / 2c80d3477f0d | U202-01 /new_technical_gaps/0 L148 9键 29f61b4e34aa / 2 / 308 |
| OD203 · kernel-cpu-cache-geometry-203 | a057d8d960e4 / c5be26050255 / 24636fd04f4a | U203-01 /new_technical_gaps/0 L152 11键 0bbd90029865 / 3 / 309 |
| OD204 · kernel-cpu-capability-words-204 | 37f4f7283f87 / 0c80e8b70623 / 0ac02c128bf1 | U204-01 /new_technical_gaps/0 L158 12键 1a4c5948d3ad / 4 / 310 |
| OD205 · kernel-dentry-type-state-205 | 8a36a195b4bd / 5c86e7df9055 / 617f39ab4f3c | U205-01 /new_technical_gaps/0 L167 12键 61720fa0d28d / 4 / 311 |
| OD206 · kernel-fs-type-registry-206 | f0a53e9be8cc / 82d096df3a93 / 18777c307309 | U206-01 /new_technical_gaps/0 L683 12键 c32441ab899a / 3 / 312 |
| OD207 · kernel-superblock-statfs-207 | b95a7b943914 / 52d13a9cc2a1 / 1e38ed4e0226 | U207-01 /new_technical_gaps/0 L1209-1328 10键 6845e27c2a60 / 3 / 313 |
| OD208 · kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 / b57b7087955b / dda1739f0f24 | U208-01 /history_records/129 L5841 10键 d33f818b71f6 / 3 / 314 |
| OD209 · kernel-dcache-directory-cursor-209 | c1aa06f3db5c / 688599f4a9fc / 8272de7c57d6 | U209-01 /new_technical_gaps/0 L1210 9键 f1b39a7eff9f / 2 / 315 |
| OD210 · kernel-mount-tree-pathwalk-210 | 70ec23a6e021 / e92eca9bbbae / 88d0507a6ab3 | U210-01 /new_technical_gaps/0 L187 10键 004ea9dcd936 / 3 / 316 |
| OD211 · kernel-devtmpfs-mount-context-211 | 65bdd0f9361d / d9c39d4bd39f / 7614e8786fd1 | U211-01 /new_technical_gap L201 10键 8c43b93fa768 / 2 / 317 |
| OD212 · kernel-block-device-inode-lookup-212 | 3c125777367a / 929aa725b8da / 94b0e5417ead | U212-01 /new_technical_gap L505 11键 fa51fb59e969 / 3 / 318 |
| OD213 · kernel-cdev-range-map-213 | ec37b2660cd3 / 9353dd80a875 / f3fd0791c6dc | U213-01 /new_technical_gap L1976 10键 db310495dc9a / 3 / 319 |
| OD214 · kernel-hlist-membership-214 | ab5082b86f47 / 44c196272970 / 11a17f1313d4 | U214-01 /new_technical_gap/gates L3200 10键 79308c4196e0 / 3 / 320 |
| D215 · kernel-block-capacity-views-215 | db74f81d30f9 / a7db623e07f0 / 57a495c5ff25 | U215-01 /new_technical_gap/gate L4917 10键 b66822d9a2f5 / 4 / 321 |
| D216 · kernel-list-range-dequeue-216 | d4b4805b5cd6 / cbb2c3667c7d / 72272935a77f | U216-01 /new_technical_gap L3735 11键 7b4d3df48b24 / 4 / 322 |
| D217 · kernel-pci-header-fields-217 | aac6ed240413 / 522770f17858 / c3314f23ade2 | U217-01 /new_technical_gap L117 14键 60fb208fa4f6 / 4 / 323 |
| D218 · kernel-fat-mode-attrs-218 | de0a3519c60a / 34dcb3a025d1 / 97c844b52a87 | U218-01 /new_technical_gap L461 15键 a4b5f1e9db81 / 4 / 324 |
| D219 · kernel-uid-gid-projections-219 | 10f03c00a907 / 299336a5d1dc / 5a34a8435425 | U219-01 /new_technical_gap L469 15键 867cf2a232e8 / 4 / 325 |
| D220 · kernel-nice-priority-scales-220 | b66fb134d84a / 43586e51f037 / 94222f59b7f4 | U220-01 /new_technical_gap L118 15键 a315c367aeaf / 4 / 326 |
| D221 · kernel-folio-extent-geometry-221 | 9810123f7254 / 1e92fd7efea2 / d35909090da6 | U221-01 /new_technical_gap L302 20键 6f925db0a783 / 4 / 327 |
| D222 · kernel-pci-function-coordinates-222 | bff88e261b48 / 6162a2c185ce / 0bf61f3694bb | U222-01 /new_technical_gap L367 20键 a6084042f26a / 4 / 328 |
| D223 · kernel-pending-signal-selection-223 | f87b6085b1a0 / 62bc7bbd29f8 / 2ccea048c790 | U223-01 /new_technical_gap L395 22键 05a2b4941f9f / 4 / 329 |
| D224 · kernel-fat-first-cluster-fields-224 | 1031eea0aeac / 03eb91bfa6d5 / 1610699ef7b1 | U224-01 /new_technical_gap L416 22键 73074900d600 / 4 / 330 |
| D225 · kernel-signal-mask-word-edits-225 | edd14796a535 / 44f958b07364 / b84050d1fb73 | U225-01 /new_technical_gap L40 22键 1084b4edd2c7 / 4 / 331 |
| D226 · kernel-workqueue-idle-threshold-226 | 24f58445072b / bd9fe22ce6c9 / 49286b5fe879 | U226-01 /new_technical_gap L43 22键 211c5fea6056 / 4 / 332 |
| D227 · kernel-e820-map-labels-227 | 4e2486c25b41 / aea4ec745128 / c9e509f884dc | U227-01 /new_technical_gap L41 20键 9251654122be / 4 / 333 |
| D228 · kernel-clocksource-conversion-span-228 | 653a77340578 / 3dd9c3427c38 / f63fa756cd49 | U228-01 /new_technical_gap L43 20键 03c696df0804 / 5 / 334 |
| D229 · kernel-ktime-order-predicates-229 | bbab61ed8fc5 / fd3b4d568a2e / 5da6ab1ea563 | U229-01 /new_technical_gap L44 20键 b09ec91bb14f / 5 / 335 |
| D230 · kernel-fat-entry-cursor-230 | a17d072bca0f / 459cf9b5ac2b / 46d728d0b888 | U230-01 /new_technical_gap L43 20键 0055965cf4e1 / 5 / 336 |
| D231 · kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 / 9fb8afaa2820 / 8d2acea289e4 | U231-01 /new_technical_gap L44 20键 2e93a17c455e / 5 / 337 |
| D232 · kernel-pci-root-ops-routing-232 | 96d61c257a5b / 850cb82bdc8b / 239a9e9833bb | U232-01 /new_technical_gap L39 20键 b5d39ecf57b4 / 5 / 338 |
| D233 · kernel-ata-queue-depth-tags-233 | 1887885a9b4a / 907ed5d9a69c / 1cfc0387a14b | U233-01 /new_technical_gap L460-480 20键 940ec51ef5c9 / 5 / 339 |
| D234 · kernel-pcie-extended-capability-headers-234 | 18df5fdb3297 / b7e19df11492 / e8a6b775ae1d | U234-01 /new_technical_gap L455-475 20键 ec1c9aa3eefe / 5 / 340 |
| D235 · kernel-pcie-link-speed-width-235 | 86f1323a969d / 6b8123553def / 3de898fd7ce3 | U235-01 /new_technical_gap L465-485 20键 5d4196bf0a55 / 5 / 341 |
| D236 · kernel-pci-bar-slot-layout-236 | 360b02f915bb / 4ec1186c6baf / 639257b28dd8 | U236-01 /new_technical_gap L441-461 20键 14b06fb8400e / 5 / 342 |
| D237 · kernel-pci-bridge-address-windows-237 | e355cab05900 / c0d0467dc143 / 59620916def3 | U237-01 /new_technical_gap L465-485 20键 174af5241ef6 / 5 / 465–485 |

技术门 87 项、1128 个原序字段、294 个实际比较键。源件 174–236 的 86 门/1108 字段/289 判据在 D237.L256–342，初发路径键为每个完整 ID 下的 original、fields、comparison_criteria，实际文件身份在 D237.L26 的各别名，各原窗含尾指标在 D237.L27。对 U236-01 采用上节纠正后的实际冻结窗。原有 63 件签名索引在 D237.L343–406，早期实际历史签字段合计 450，D229–236 的明确头字段 80、实际末签键 57。D237 自身另核 10 头键、L489 八个末签键。所有旧根按指针逐键复查原类型、原顺序、原值与比较键。原证载有的签名和身份证明追到初发字节。

U237-01 初发根 /new_technical_gap 在 D237.L465–485，20 键，原序有型值 174af5241ef6，物理窗 28005/21/0/0 · 3ba99d4f6807。20 项首登原键在 FIRST237，键序与有类型值对应，实际作者上海 19:50:16.641381 首签，先两图、再首笔、后 D237。D237.L486 的字段索引和 L489 的签时 19:56:50.108149 各自核。原授权 C307.L329、实施比较 L331、范围说明 L333，还有实际宽窗 L327–333。上节五判据都须重开本门自身原件。此门要求另授指定构建、一次同源观察、同一桥的窗口种类、低段与适用的高段偏移、存在性及原字，以及相同闭区间的直接消费者。保持两项阻断不同、author_closed=false。

历史冻结/审后分簿，216–236 的逐批原窗口、末签、两组四数见 I237.L483–503 与 D237.L407–428（其中 236 记录键形不同）。原签类和定位可按 D237.L26 的非嵌入原物或同轮外层与 embedded_in/outer_lines 直接复开。保留 217 的 AD217.L189 和 218 的 AD218.L214 真实先后。237 加入本件 128/1/87/216 → 129/2/87/218。旧闭项见 D237.L435–444、I237.L505–517 的逐项确签。R232-01 四组 27/27/16/30，R233-01 的 1518 引用（1484 原登、34 补登、来自 28 个不同原窗），R234-01 五行错位及逐行校正，恢复按各自初次签闭原证。

223–236 两图的 15 个历史组（含 224 对 223 的独立修正）可由 I237.L521–535 与 D237.L429–434 的方别/组名、源版本、物理窗、边与案键直取 A/B 原物，保持 223 有效修正视图单独核。两方合计 3328 原格、三案合计 1020。236 三案的 420 个后签消费键分件保留。237 新组直接取 A237.L38–248 的 /cells/{案}/{边}、B237.L41–261 对应箭头与 case 属性（同一图中取结构箭头行、对应属性原行）、A 的 L37 和 B 的 L37 摘要。两方新增 390 原格，V02/V11/V15 新增 78 个原格，首笔、D/T/E/M 五个消费端合计 390 个该三案位置。合计 3718 原格、选案 1098 格。复查四数必须能到实际格、箭头或命名属性，修正视图不替换初发件。

历史核对采用固定初发件、原键和精确物理行。每项仍做语义验证。各件实用的原文件/版本/路径、原窗、含尾指标、原签者和确切键在本件可直接寻址。同一来源只登记一次，多个用途并列。按六列签行、技术根字段、命名标量、实际单行消费和图格分别核。宽窗可作导航，不能抵作所称单行。原件永久保留，候选不复制历代 source_versions/source_ranges 的递归对象。

## 本包尚缺的直接观察

要把本合同的 PMC 支持与 PMCSR 状态投影归属于实际设备及消费者，须由 Owner 另授指定构建、同一 PCI 功能的一次同源观察，取得可识别的 PM 能力 ID 与起点、PMC/PMCSR 各自偏移、存在性及原字，并取得针对同一功能和查询状态直接使用支持位、编码或使能/状态字段的消费者原证。

上段是唯一实质授权句。若范围尚未另授，本轮只解释给定字。比较既有 87 门的 294 个原判据，按每个实际限定 ID 判重，重点核 U182-01/02 的构建和类分派、U217-01 的基本头、U222-01 的功能坐标、U232-01 的根回调、U234-01 的扩展头、U235-01 的链路能力、U236-01 的 BAR/ROM、U237-01 的桥窗口。相同证据条件沿用已有 ID。判别新增的实质为同一次 PM 功能的能力字、控制字与查询消费者共同归属，保留 D3cold 能力位与控制字可编码域的差别。实施窗口和这句说明各有各的实际用途。

未来实派作者的 A/B 先各自签定。若存在独立的新门，作者在本人首见时对 87 门逐项比较后首签至多一项，给真实 ID、范围、原时、所需原证、原键、两图三案及两个阻断，D238 再与首笔的全部原序字段、类型和值、签时核同。首笔与 D238 各自注册唯一授权句话的实际单行、本件真正使用的说明行、正确入口原句。若旧门足够，逐项说明复用，新增为零。238 作者只有补证权。冻结四数在新增 0 或 1 时分别为 129/2/87/218 或 129/2/88/219。后继独审独立签词、闭两文档和 D00-237 后另算。

## 六件及真实开工顺序

目标 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/，由 X17 在真实发表回读后另行实派。

| 正式文件 | 须能从冻结字节独立验收的内容 |
| --- | --- |
| facts-and-boundaries.yaml | A。12 案输入、物理偏移、两种存在性、类型和值、12 边、144 个实际消费格和摘要。 |
| kernel-pci-pme-state-fields-paths.dot | B。独立反查、命名状态表和块，按本图节点标真实方向，12 个边号各有 12 个 case 属性。源端多值列有序坐标，从 DOT 原文解析。 |
| deferred-findings.yaml | D。218 个原签 ID、64 件初发物、87 门/294 原判据、两个补正各自独立、D00-237、审前审后和本包若有的新首笔。 |
| kernel-pci-pme-state-fields.md | T。十二案结局、十二条关系，分别从已签 A/B 重开 V04/V08/V10，各图各 36 格。解释 D3hot/D3cold、可选态与 PME、使能与状态的含义和两项补正。 |
| evidence.md | E。19 个计划定义内引文、三版新旧搜索的逐词/逐文件/单行索引、R237-01 的准确补正，用到的 A/B 样本与 D 补正各自原位。 |
| MANIFEST.md | M。末签于其余五件之后，回读每件身份、来源、版本、实际末签、字节和 SHA，每件 P6 与真实原生 P13，核两图每个实际消费的三案及历史签闭依据。 |

每件均有实际身份、UUID、客户端和档位、UNATTESTED、上海时间、证据级别、来源/逐窗、未结、准确物理行和公开短12。A/B 不预引未来首笔或 D。首笔若有再签，D 后 T/E，M 最后。各后签消费者从本件所列独立入口重开两图三案的实格/箭头、R237 两项及所需原签。语义值与结构导航分别登记，按文件直接命名的查询词、搜索行及声明也须登记，源窗有多个用途时按同一物理窗合并。

1. X17 在 237 同次裁定、检查点、308 合同真实发表回读后核最新 Owner 后决、在途、两个断点、写锁并另派。实派本人由阅读进度起始，在原生完整返回逐段确认 28 项及 C308、同轮 AD237（含 I237 全文）、K237。压缩后先单独只读恢复本人最近进度、最后完整返回、实际停点和最新后决，再续办。

2. G00 是实派作者独立的真实首次读取。核四 ref、三固定源码身份、执行父与旧树、先前停写和六目标尚不存在。对原 PR16/17 的正文、issue 评论、行评与 reviews 无 since 翻页到空，旧定评四字段、既有正负标记、唯一作者原回执逐一验证。G01 核启动原句、两枚金丝雀、目录与源窗，记录真实顺序。

3. G02 逐件实签和冻结。G03 从最终原字节重开内容、源版本、各值引用、图格和逐定义引文。P1 查连续四十十六进制、私径和凭据。P2/P6 逐字、范围、链接、定义与命题三关。P3 固定版本，P4 否定须受源和实读选项限定，P5 外部论断分计，P7 原证待证，P8 原物保全。P9 选核 1/2/3/4/5/7/8/9/11/13。6/10/12 各记外部技术断言、源码差分及六新增常规文件。P13 本人签前取可用的原生计数。完整本地 P9、项目程序、编译、预处理、链接、Graphviz、VM、真实 I/O 均 NOT_RUN。

4. 仅 X17 在原 exec 以真实 expected-head、force=false、唯一父和净六新增快进。活动/固定 Contents 与 API Blob 对照，2752 项旧树逐一保全。PR17 写前查重。暂态先查原效果及 Retry-After 或按 63 的 10/20/40 秒，只补缺。X17 完成实际 G04 后，作者本人独立 G04，重核原两 PR、旧评论四字段、唯一正式交付并具名停写。随后 X17 分别实派独审与设计。独审从原件独立计算两图、续核 218 个原签 ID 及各门，分别签技术、正式、两个退回和 D00，各自给真实证据与裁定。

## 分支自检和本人实读

金丝雀计数依次为新行在现行、旧行在历史、旧行在现行、新行在历史的整行匹配数。各版本从自身原文件重新定位。配置文件现行 L41 对历史 L40，panic 两版均 L79。固定 time 的完整 options_flags.cmake 与 CMAKE_C_FLAGS 实际指令仅按文本核，不执行配置。

| 源与版本 | 现行/历史行 | 当前/历史 Blob | 当前/历史原行 SHA | 四格 | 两段原文（JSON 转义） |
| --- | --- | --- | --- | --- | --- |
| mykernel/scripts/options_flags.cmake time | 41/40 | 6019436417ad / 69f129d529fe | cbbe2a0a6613 / c507a180ec1d | 1/1/0/0 | "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\" / "\t-m64 -mcmodel=large -fPIE \\" |
| mykernel/scripts/options_flags.cmake direct_master | 41/40 | 6019436417ad / 69f129d529fe | cbbe2a0a6613 / c507a180ec1d | 1/1/0/0 | "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\" / "\t-m64 -mcmodel=large -fPIE \\" |
| mykernel/debug/panic.c time | 79/79 | 2e9d5b195559 / a66882bf491d | fbc05cdd7f27 / 274d8814828a | 1/1/0/0 | "\tthis_cpu = smp_processor_id();" / "\tthis_cpu = raw_smp_processor_id();" |
| mykernel/debug/panic.c direct_master | 79/79 | 2e9d5b195559 / a66882bf491d | fbc05cdd7f27 / 274d8814828a | 1/1/0/0 | "\tthis_cpu = smp_processor_id();" / "\tthis_cpu = raw_smp_processor_id();" |

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

原件 265f8a5a04cd / ca21465d1319 / 78cf52c177ed，本行 196/1/0/0 · 35a326e1d050。[agent-workspace/conventions.md L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

原件 1746af8b7482 / ebb0e304cf48 / 3a38f239f4a8，本行 61/1/0/0 · face5cd8d85d。[agent-workspace/tasks/00-gpt-task-protocol-v2.md L22](https://github.com/08822407d/MyOS2/blob/1746af8b7482/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

原件 1746af8b7482 / 2dd70d822b3b / a60f26834a71，本行 289/1/0/0 · 5b7332ae86e9。[agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74](https://github.com/08822407d/MyOS2/blob/1746af8b7482/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

本人按授权在原生 13 个返回逐段实读 28 项，最后一段返回 94，下一次确认 99，读账 d526110fd69f。项目规范使用同轮 lead 原件。MA 1.1-r10.359 及配套、Mne 限定范围如下。

| 项 | 逻辑文件 · 版本 | 物理行 | 整件 / 原窗 SHA | 本人原生返回 |
| --- | --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md · 1746af8b7482 | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 34/39/44 |
| 2 | agent-workspace/README.md · 1746af8b7482 | L1–52 | 3eacc59b473a / 3eacc59b473a | 44/49 |
| 3 | agent-workspace/conventions.md · 1746af8b7482 | L1–63 | 78cf52c177ed / 78cf52c177ed | 49 |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md · 1746af8b7482 | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 49 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md · 1746af8b7482 | L1–108 | 87611ad53e68 / 87611ad53e68 | 49 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md · 1746af8b7482 | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 49/54 |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md · 1746af8b7482 | L1–45 | 3c4665950f27 / 3c4665950f27 | 54 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md · 1746af8b7482 | L1–79 | a60f26834a71 / a60f26834a71 | 54 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md · 1746af8b7482 | L1–68 | 4170527390d2 / 4170527390d2 | 54 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md · 1746af8b7482 | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 54 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md · 1746af8b7482 | L1–65 | 256e51a561a5 / 256e51a561a5 | 54 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md · 1746af8b7482 | L1–68 | 94610f2cbccc / 94610f2cbccc | 54/59 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md · 1746af8b7482 | L1–140 | b48ecd092860 / b48ecd092860 | 59 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md · 1746af8b7482 | L1–59 | 078c013e797e / 078c013e797e | 59 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md · 1746af8b7482 | L1–67 | 15df133f06ce / 15df133f06ce | 59/64 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md · 1746af8b7482 | L1–122 | 5663f6a293fe / 5663f6a293fe | 64 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md · 016ab9422da4 | L1–17 | 747381e11a89 / 747381e11a89 | 64 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md · 590e4eb16508 | L1–35 | d93ef66c34dc / d93ef66c34dc | 64/69 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md · 590e4eb16508 | L1–33 | 2895ff5b585b / 2895ff5b585b | 69 |
| 20 | current/behavior-guidance-entry.md · b234c6c91a2e | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 69 |
| 21 | agent-guidance/model-registry.md · b234c6c91a2e | L1–94 | d028276fd654 / d028276fd654 | 69/74 |
| 22 | README.md · 273f02080353 | L1–44 | 6470d9888f7e / 6470d9888f7e | 74 |
| 23 | commands/receive-mnemosyne-handoff.md · 273f02080353 | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 74 |
| 24 | current/human-approved-spec.md · 273f02080353 | L186–205 | 6565dda20b88 / 2bdde7d5727a | 74 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md · 273f02080353 | L445–595 | 44623fc0b5cd / cac638b16b60 | 74/79 |
| 26 | 07-review-kit.tar.gz!README.md · 590e4eb16508 | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 79 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md · 590e4eb16508 | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 79 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md · 590e4eb16508 | L1–572 | c875594cc212 / c875594cc212 | 79/84/89/94 |

| 本人原件阅读 | 逐段实际范围 | 原生序号 · UTC | 含尾原窗 SHA |
| --- | --- | --- | --- |
| C307 | L1–283 | 123 · 2026-12-26T12:26:26.327Z | f277e7d11afa |
| C307 | L284–428 | 128 · 2026-12-26T12:26:31.982Z | 86deb58a0f7b |
| AD236 | L1–415 | 133 · 2026-12-26T12:26:39.743Z | 3606d7d85f9a |
| AD236 | L416–847 | 138 · 2026-12-26T12:26:43.932Z | 5f3f6dbe7e2c |
| K236 | L1–182 | 128 · 2026-12-26T12:26:31.982Z | 9b9bf4be4fc1 |
| I237 | L1–393 | 143 · 2026-12-26T12:26:51.191Z | b986e798cd4d |
| I237 | L394–592 | 174 · 2026-12-26T12:28:58.780Z | 09d452a00535 |
| I237 | L593–812 | 180 · 2026-12-26T12:29:06.495Z | ef0b1447bf27 |

P13 签前本人原生 token_count 序号 432，UTC 2026-12-26T12:40:59.466Z，事件短12 c6ec0086d15d。输入/缓存输入/输出/推理输出/总量，累计 6858856/6508178/35750/5428/6894606，最近 144342/138657/804/663/145146，所见单次最高输入 242356，事件报告窗口 258400。现有订阅，后端型号核验 UNATTESTED。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-238　01a2b24f-90e1-7320-acbe-22f7ef183464　gpt-6.2-astra / max　UNATTESTED　2026-12-26T20:41:16.740406+08:00（上海）。
