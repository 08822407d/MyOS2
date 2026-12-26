---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241
batch: 241
contract_number: 311
phase: 2
record_type: kernel_pcie_power_budget_records_contract
evidence_class: 固定源码、已签原件及给定的整数记录
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-241
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-241
designer_task_id: 01a2b31c-6857-7750-9283-c173a18a52a0
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-27T00:25:06.861586+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: d061f4e639bd
previous_release_short12: 66a504e80238
adopted_review_sha256_short12: 7a5d4d0222fb
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2b1e6-6634-76b0-8e4b-093e7e191f5b
stop_marker: FIVE_BATCH_HOLD
execution_status: HOLD_UNTIL_OWNER_RESUMES
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: 正式完成接任的唯一新端（身份据正式接任与旧端核回原件）
requires_completed_handoff: true
requires_fresh_owner_order_in_successor: true
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/310-kernel-pcie-slot-indicators-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-payload-read-request-sizes239-reviewed-pcie-slot-indicators240.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- I240、具名首笔、独审交回、采纳、双 G04 和停写原件、67 份初发件、两幅图及下文原签索引、本人 28 项规约
source_versions: 按下文提交、路径、Blob 与含行尾短摘要复取原件。
source_ranges: 物理行从一计，原字节含行尾；结构值按保留字段次序的紧凑 UTF-8 JSON 核摘要。
open_questions:
- 审后 90 项技术门各按原观察条件待证。
- 真实功率预算记录与其消费者须有指定构建同次授权和观测。
- 接任、241 首次 G00 及本人业务派单均待各自前置。
---

# 311　PCIe 功率预算记录的选择、字段和系统预算位

维护者在解释一条功率预算记录时，需要知道选的是哪个条目、哪些字段来自同一个数据字，以及“列入系统预算”由哪个寄存器给出。本合同把这三件事合在一次普通静态核查中。只接受指定源码和下表给出的纸面记录。

## 授权与停点

Owner 在 X17 原处第 4706 条用户令（轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b，上海 2026-12-26 18:29:56.470）授权 236–240 五批，并要求完成 240 后按原令办理新老对话交接。第 31 条仅沿用既有订阅与实际可见配置。X16 原令轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 要求每次五批、每二十批交接，至 300 或全部分析提前完成。

240 的裁定、检查点及 311 由当前唯一发表人 MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED）同轮实际发表并完成 G04 后，计数由本窗 4/5、本代 19/20、X17=19 转为 5/5、20/20、X17=20。C12=9、C13=1、X14=22、X15=10、X16=20 分别保留。各席停笔、原件落盘、无在途后，X17 另依原令办理实际交接。若仍有任务，260、280 同节奏交接。

241 在作者前暂停。合同发表只增加 TASK_RELEASE、FIVE_BATCH_HOLD 两个本题正标记。接任双方须留原笔，旧端核回，正式接任的新端才承担协调与未来唯一发表责任。Owner 在该接任端原处另行恢复后才能核派。作者、独审均 UNASSIGNED，首次 G00 为 NOT_TAKEN，首项 NOT_STARTED，结果目录 NOT_CREATED，业务写者为空。任何将来身份按实际派单认定。

## 240 的原签和实际六件

240 技术 PASS_BOUNDED_SOURCE_MODEL，正式 PASS_PENDING_LOCAL。作者及独审的 P6 各为 19/19/0。I239 在当时对 239 签 RETURN_DOCUMENTATION；I240 在原补证上分别签闭 R239-01、R239-02 和 D00-239，并单签 D00-240 EMPTY。240 作者冻结 131/2/90/223，独审后 133/0/90/223。四数依次是已闭文档、开放文档、技术待证、限定 ID。D00 单计。

240 作者 MYOS2-LEAD-002-CODEX-EXEC-100（01a2b2eb-6e12-7411-99e1-63f165ffdbac，gpt-6.2-sol / max，UNATTESTED）。唯一新执行提交 d061f4e639bd，唯一父 543c9318f48f，原树 2764 项保全，六项净增至 2770，六件共 1604843 字节。X17 于上海 23:43:50 回读，作者于 23:48:07 独立回读，23:48:50.186346 具名停笔。[240 唯一正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8096837921)

I240 的具名独审为 MYOS2-LEAD-002-CODEX-REVIEW-240（01a2b30a-e7cd-74e1-8e5f-76e5a24b9ced，gpt-6.2-astra / max，UNATTESTED），X17 已采纳其原件。I240 原文 100669 字节、828 行、含尾 SHA 7a5d4d0222fb，尾签 L828 SHA 2e02777e5c66，上海 2026-12-27 00:06:28.951981。AD240、K240 与本合同须实际同发同核；G00 以发表原件实测包含 I240 的唯一字节偏移、内外物理行换算、完整末签及各自固定指纹，此处不预填发表后事实。

下表的六件均来自执行提交 d061f4e639bd 的 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/。五数为字节/LF/CR/TAB/含尾 SHA 短 12，时间均为上海 2026-12-26。

| 代号及文件 | Blob / 五数 | 作者签时 |
| --- | --- | --- |
| M240 · MANIFEST.md | 874f031084dd · 100199/279/0/0/c6b6a26795fd | 23:35:40.329418 |
| T240 · kernel-pcie-slot-indicators.md | 4fe1a1b10a8a · 109863/203/0/0/cd3b3b57430d | 23:35:29.173299 |
| A240 · facts-and-boundaries.yaml | 9e1a4c9d7a9c · 78725/240/0/0/215c1b4f10ee | 23:22:03.221884 |
| B240 · kernel-pcie-slot-indicators-paths.dot | d379ad25f384 · 105881/270/0/0/6f4be2f5e7a0 | 23:22:03.227415 |
| D240 · deferred-findings.yaml | 647877a061ad · 1037178/971/0/0/4b6ade1640fd | 23:35:11.188216 |
| E240 · evidence.md | 76274f752cb1 · 172997/318/0/44/1e26b564af40 | 23:35:33.910213 |

| 前序固定发令物 | 提交 / Blob | 五数 |
| --- | --- | --- |
| C310 · agent-workspace/lead/MYOS2-LEAD-002/310-kernel-pcie-slot-indicators-contract.md | 66a504e80238 / 40856dda4f63 | 86211/652/0/0/591ff815d05d |
| AD239 · agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md | 66a504e80238 / 72ff0816e4c4 | 100382/890/0/0/61e043d68efb |
| K239 · agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-payload-read-request-sizes239-reviewed-pcie-slot-indicators240.md | 66a504e80238 / 7bd265f3f370 | 13112/191/0/0/067a651bda92 |

I239 在 AD239 的零起字节 3986 唯一出现，内 L1–805 等于外 L86–890，96396 字节，含尾 SHA 695621c57499。I239.L532–753 有 222 行六列，末签 L805。C310 的 Owner、观察、比较、首登各在 L68、551、553、555。240 两张初签无本门编号，签后回读 23:22:06.653306，再实比 89 个原门，FIRST240 于 23:24:36.764624 首登，含尾 SHA d1ed6f76cd45，首二十键与 D240.L950–970 原序同型同值。

240 两图各为 144/99/45/99；V02、V08、V09 各图 36/27/9/27。FIRST240、D240、T240、E240、M240 各自后签复取两图 72 格。T240.L55 有十九个实际用途键，签于 L62；E240.L98 逐项消费，签于 L110；M240.L145 重开五件、L149 重开样本、L168 末签。E240.L124–295 原十九槽逐字可核。

I240.L74、L76、L773 为 R239-01 补证及闭签，涵盖 239 先写编号、88 门/1148 值/299 判据、图样和本次改正时序；D240.L911–929 可反查旧原图和两笔首次记录。I240.L78、L774 与 D240.L930–949 保留 R239-02 的旧 E/T 时序、十九槽实用与修正。I240.L80、L777 单签集合。原退回与后补、两项各自闭签、集合闭签、240 空集合及 U240 的原待证条件各留原身份。

## 题给记录与读法

取同一虚构 PCI 功能、对齐扩展能力起点 P=0x180。H 是给定 32 位扩展头；S 是给定选择字节；K 是数据记录另给的选择号标签；D、C 是给定 32 位无符号数据、能力字。S、K 属 0..255。— 表示缺项，0 是有效原值。只有 H 低十六位为 0x0004 时才解释这组预算槽。记录字段原码来自 D；K 是题给来源信息，源码没有把它编码在 D 中。各列同一案、同一虚构功能；不跨案补缺。

P+4、P+8、P+0xc 依次定位选择量、数据、能力，0x10 是完整布局长度。模型宽度由题设给出。选择量来源和数据归属分别记录，C 的 0 位单独给出系统预算标志。高十一位仍保留在原 D，只对固定宏具名的低二十一位给出解释。原码到瓦数、类型/轨道名称、实测功耗、实际选择器事务、版本兼容和跨条目合计均超出这个固定头所能建立的结论。

| 案 | H | S | K | D | C | 检查点 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | — | — | — | — | — | 五项缺席 |
| V02 | 00010003 | 2 | 2 | ffffffff | 00000001 | 其他扩展能力带外观相同的负载 |
| V03 | 00010004 | — | — | — | — | 仅匹配头 |
| V04 | 00010004 | 0 | 0 | 00000000 | 00000000 | 零选择、零数据、预算位清 |
| V05 | 00010004 | 3 | 3 | 001fffff | ffffffff | 六字段全满，预算位置 |
| V06 | 20020004 | 3 | 3 | ffe00000 | 00000010 | D 高十一位改变、低位为零 |
| V07 | 00010004 | 2 | 3 | 00012345 | 00000001 | 选择号与来源标签不同 |
| V08 | 00010004 | — | 7 | 001854c2 | 00000001 | 只有来源标签 |
| V09 | 00010004 | 7 | — | 001854c2 | 00000001 | 只有选择号 |
| V10 | 00010004 | 7 | 7 | — | 00000001 | 数据字缺席，C 单独可用 |
| V11 | 00010004 | 7 | 7 | 001854c2 | — | 能力字缺席，字段和对应关系仍可得 |
| V12 | 70020004 | 7 | 7 | c4f854c2 | 00000001 | 上部杂位、同条目、完整报告 |

## 双图与验收口径

A 用掩码和右移，逐案据固定宏得值。B 从同一题表重新取值，按低端位号，以整除和余数或逐位权重表独立还原；六字段按位段重新拼回低 21 位。B 使用自己的节点标识、候选和事件表，直接保存在 DOT 的真实箭头及 case 属性，读文本即可复算。两路分别初签后方可交叉比较。

| 边 | 有序候选节点 | 输出和类型 | 产生条件 |
| --- | --- | --- | --- |
| E01 | H | id:u16 | H 有值，输出低 16 位 |
| E02 | id | is_power:bool | id 已知即输出真或假，错误 ID 是已知假 |
| E03 | is_power,S | selected:u8 | 匹配且 S 有值 |
| E04 | is_power,D | base:u8 | 匹配且 D 有值，位 0..7 |
| E05 | is_power,D | scale:u2 | 匹配且 D 有值，位 8..9 |
| E06 | is_power,D | sub:u3 | 匹配且 D 有值，位 10..12 |
| E07 | is_power,D | state:u2 | 匹配且 D 有值，位 13..14 |
| E08 | is_power,D | kind:u3 | 匹配且 D 有值，位 15..17 |
| E09 | is_power,D | rail:u3 | 匹配且 D 有值，位 18..20 |
| E10 | is_power,C | budget:bool | 匹配且 C 有值，输出位 0 的真假 |
| E11 | base,scale,sub,state,kind,rail | low21:u21 | 六字段全在，按 0/8/10/13/15/18 拼回 |
| E12 | selected,K,D | same:bool | selected、K 与 D 都在，输出 selected==K；不一致为已知假 |
| E13 | selected,low21,budget,same | entry:tuple | 前三值全在且 same 已知为真，输出有序 (选择号,低21位,系统预算布尔) |

每案每边一格，四数按格数/有值/无值/实际产出事件。输出一次计一事件；已知 false、已知零各计有值。每格登记候选和实际消费的有序坐标、检查过的守卫、输出键及类型、缺项原因与次数。跳过时显式保留输入缺席、头错、标签不符或上游缺项；不能把跳过写成数值零。E12 可为已知假，E13 此时无成组记录。两路按实际端点和解码过的 case 属性分别重算每案、每边、全量与样本。

设计验收数为每图 156/104/52/104。固定复开 V02/V07/V12，每图 39/27/12/27，两图实际 78 格。各案有值数依序为 0,2,2,13,13,13,12,10,11,4,11,13。V04 与 V06 检查零字段和高位差异；V07 的字段可读、归属不符；V08/V09 分别缺一种选择来源；V10 的 C 与 V11 的 D 可独立解释。未来数据表仍须独立算出各字段、样本、顺序及缺项。

## 源码、查重与十三个证据槽

三个固定版本的 REG 均为 mykernel/include/uapi/asm-generic/pci_regs.h，对应 time a039d9803ade、直接 master 265f8a5a04cd、历史 master e8e60cd19540。各自 Blob c94ea649681d，五数 61841/1136/0/2973/2b63a298f700。在三版 mykernel 全树逐个匹配下表十三个完整标识符，每版十三行，每词一行，均为 REG 的具名定义。证据件按版本分别列文件、行、字节、行尾及分类。范围仅及这些标识符；可达消费者、数值间接访问、设备存在性仍须实证。

在 66a504e80238 的主线既有合同中，按完整标识符检索本题十二个专名（Q02–Q13）无命中。234 的通用扩展头、232 的配置路由、235 的链路速度/宽度、238 的传统 PM、239 的载荷/请求尺寸和 240 的物理槽与指示灯各有其独立门。更早的 BAR/桥窗、类分派及 BDF 身份仅约束坐标或寻址。这里新增的是选定功率记录、六字段及预算位的同条目关系；不得用同一 BDF 或同名“电源”把不同门合并。

下表每项是一条独立完整的宏定义。设计稿技术 P2/P6 实际 0/0/0。将来仅 E241 逐项正式引文。签在先的 T241 先固定每项的用途、实际位置及类型；E241 每槽再重开其原值与签名。模型题给元数据在图中只登记其实际用处。

| 槽 | 定义 | 固定物理行 | B/LF/CR/TAB/SHA | 命题及实际用途 |
| --- | --- | --- | --- | --- |
| Q01 | PCI_EXT_CAP_ID | [704](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L704) | 55/1/0/3/efa5b88867b2 | 确认头的低十六位；E01 |
| Q02 | PCI_EXT_CAP_ID_PWR | [711](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L711) | 55/1/0/3/be93b6794e61 | 识别功率预算扩展能力；E02 |
| Q03 | PCI_PWR_DSR | [836](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L836) | 54/1/0/4/a396d8f9990b | 给定选择量的相对槽；选择器题设、E03 |
| Q04 | PCI_PWR_DATA | [837](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L837) | 48/1/0/4/841e4245123b | 给定数据字的相对槽；D 题设、E04–E09 |
| Q05 | PCI_PWR_DATA_BASE | [838](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L838) | 65/1/0/3/a17c2b238172 | 基值原码；E04 |
| Q06 | PCI_PWR_DATA_SCALE | [839](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L839) | 69/1/0/2/988e2545bded | 比例原码；E05 |
| Q07 | PCI_PWR_DATA_PM_SUB | [840](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L840) | 72/1/0/2/f0db9aca6f9a | 电源子状态原码；E06 |
| Q08 | PCI_PWR_DATA_PM_STATE | [841](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L841) | 68/1/0/1/f0e25ca4d5bb | 电源状态原码；E07 |
| Q09 | PCI_PWR_DATA_TYPE | [842](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L842) | 62/1/0/2/edfa4a07a625 | 类型原码；E08 |
| Q10 | PCI_PWR_DATA_RAIL | [843](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L843) | 68/1/0/2/358fa34f4c90 | 供电轨原码；E09 |
| Q11 | PCI_PWR_CAP | [844](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L844) | 44/1/0/4/370dc64c48e8 | 能力字的相对槽；C 题设、E10 |
| Q12 | PCI_PWR_CAP_BUDGET | [845](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L845) | 74/1/0/3/fa94a05c1059 | 是否列入系统预算；E10 |
| Q13 | PCI_EXT_CAP_PWR_SIZEOF | [846](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L846) | 37/1/0/2/91c42a79a49b | 相对布局长度；三槽范围题设 |

## 可逐笔重开的历史账

本合同使用直接索引。原物按固定提交、实际仓库路径、Blob、物理窗及含尾摘要重开；结构值保留原键序和类型，另以紧凑 JSON 核对。后继只在一处登记每个原物，其他使用处写对象编号、根键、行窗和实用处。审签必须回到原物，前一代的索引只是查找入口。不要把历代消费图整棵嵌进下一代的同名节点。

I240.L553–775 是本次已采纳的完整六列原账，行序固定，行与行不折叠。第 j 项占内 L552+j；用原限定 ID 唯一核取整行六列和原有 LF，同时保留 I240.L828 与实发 AD240 的内外定位。前 222 项可从 I239.L532–753、AD239.L617–838 和 D240.L416–637 按原序追至上一签，第 223 项由 FIRST240 登记。以下非重叠分段给出起止 ID 和原始整段摘要；在各段内按限定 ID 精确取行，重开所有 223 个逐项签词，不得以区间摘要代签。

| 六列原签窗 | 首项 | 末项 | 原窗 SHA |
| --- | --- | --- | --- |
| I240.L553–576 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 0e024e83c05b |
| I240.L577–600 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 9017fa89c154 |
| I240.L601–624 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 4ec6508488aa |
| I240.L625–648 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | MyOS2:185:U185-02 | 038dcb099fbe |
| I240.L649–672 | MyOS2:186:U186-01 | MyOS2:201:U201-01 | e0b610b8097b |
| I240.L673–696 | MyOS2:202:U202-01 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | da39a1d3d02b |
| I240.L697–720 | MyOS2:212:U212-01 | MyOS2:218:U218-01 | 113aec2cfb0d |
| I240.L721–744 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | e2ff2cd9f366 |
| I240.L745–768 | CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | MyOS2:237:U237-01 | 68c0104e5736 |
| I240.L769–775 | CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | MyOS2:240:U240-01 | cfaee9f380c4 |

D240.L638–704 的 original_file_signatures 按每个初发件保存签署字段及物理来源；L705–771 的 original_sources 提供对应合同位置，source_versions 与 source_ranges 记录各原始对象及逐窗指纹。新增 D240 自身头字段按 L9–19（十项，跳过非签字段），八项尾签在 L971。全体历史字段 450，另有头字段 120、尾签字段 89。原件的原类型、值、顺序、物理行、尾签及末日期分别逐项核，无法按后世格式填补早期空字段。

下表提交均属执行分支。相对目录加在 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 后，文件名均为 deferred-findings.yaml。末列依序是早期签字段、明确头字段、明确尾签字段的项数。

| 初发件 | 相对目录 | 提交 / Blob / 含尾 SHA | 原签项数 |
| --- | --- | --- | --- |
| OD174 | kernel-packed-bcd-174 | b1399c949365 / c81b9a45724b / 398b6196d06c | 5/0/0 |
| OD175 | kernel-rtc-calendar-fields-175 | 3221fd6694e9 / a66a6c581707 / 5ecce74e398f | 6/0/0 |
| OD176 | kernel-wide-product-scaling-176 | bebc77514916 / 77c1375c5c4a / 28dcd06f772c | 6/0/0 |
| OD177 | kernel-integer-rounding-177 | b96fa017a84c / 49c4f06742a6 / f79eb0bea32a | 6/0/0 |
| OD178 | kernel-bit-rotation-sign-extension-178 | 44222d7c168a / c55110b0bba0 / e3422e41eb11 | 6/0/0 |
| OD179 | kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 / 0366cee79d7c / 1aa7483a310e | 9/0/0 |
| OD180 | kernel-elf-info-fields-180 | 341c0ed276d6 / 441fb44a45b7 / f493b3e6e9e5 | 9/0/0 |
| OD181 | kernel-device-number-fields-181 | f604678d9ef1 / 3dc3a8a1770b / aa103613d1de | 9/0/0 |
| OD182 | kernel-pci-class-dispatch-182 | 792c5000c8c5 / e4507e5d6c53 / cc9d65f15dd7 | 9/0/0 |
| OD183 | kernel-keyboard-scancode-consumption-183 | e6afac9fce0a / e9a32ec83af6 / f90cf6343285 | 9/0/0 |
| OD184 | kernel-tty-positioned-output-184 | 2c5f2b3a0c4c / 54639bb4ce70 / ecb6348da76a | 9/0/0 |
| OD185 | kernel-errno-name-lookup-185 | 3e453ef865ee / b0868cf01fcd / ac18921c7d91 | 9/0/0 |
| OD186 | kernel-bitmap-complement-186 | a920ec4d1014 / 56094b21993c / f10fc78cfaee | 9/0/0 |
| OD187 | kernel-fat-alias-checksum-187 | c7ec472fb901 / 9e1ff679245e / ccc0bdf06a36 | 9/0/0 |
| OD188 | kernel-ata-identify-capacity-188 | 40460128d004 / a7234c53395b / 40c213b784e2 | 9/0/0 |
| OD189 | kernel-ata-disk-naming-189 | e8a607809191 / cbf9e9cb4833 / 9a332a0f31e3 | 9/0/0 |
| OD190 | kernel-ata-sector-geometry-190 | 06c13a4e7176 / d96df92b3c61 / 4c0e6b702b99 | 9/0/0 |
| OD191 | kernel-ata-multiple-count-191 | bca848e9ff22 / d4d815625f1d / e15fc8599a69 | 9/0/0 |
| OD192 | kernel-ata-taskfile-address-192 | 5d728b2a17cd / 58841c9fb573 / b01ced01cebc | 9/0/0 |
| OD193 | kernel-ata-flush-capability-193 | 6d5a42f56122 / f88a0a4333ba / 63c4238d7a8d | 9/0/0 |
| OD194 | kernel-ata-protocol-classification-194 | 1c334a46913b / f7244bcd63b3 / e1bf4828b866 | 9/0/0 |
| OD195 | kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b / cf9118a9a75f / 920039973601 | 9/0/0 |
| OD196 | kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 / 6a73a3eb70f8 / b2bebf2b1a83 | 9/0/0 |
| OD197 | kernel-ata-sct-capabilities-197 | cc6afad68774 / 76c29ce79ada / 0a54c8e9ff91 | 9/0/0 |
| OD198 | kernel-ata-status-returns-198 | b726e21576be / 2e987252e037 / fea5f53d413e | 9/0/0 |
| OD199 | kernel-ata-cache-settings-199 | e0e958f2f59d / 7ec8b1f35322 / 638b82133d74 | 9/0/0 |
| OD200 | kernel-byte-case-mapping-200 | 1e3cea1b4afd / beebd5fe6c80 / 6668aecdfb02 | 9/0/0 |
| OD201 | kernel-count-page-orders-201 | 98129d5da5ed / 3275c3664b30 / 54578677248f | 9/0/0 |
| OD202 | kernel-cpu-identity-fields-202 | 477102a8ac40 / 92c677039d6b / 2c80d3477f0d | 9/0/0 |
| OD203 | kernel-cpu-cache-geometry-203 | a057d8d960e4 / c5be26050255 / 24636fd04f4a | 9/0/0 |
| OD204 | kernel-cpu-capability-words-204 | 37f4f7283f87 / 0c80e8b70623 / 0ac02c128bf1 | 9/0/0 |
| OD205 | kernel-dentry-type-state-205 | 8a36a195b4bd / 5c86e7df9055 / 617f39ab4f3c | 9/0/0 |
| OD206 | kernel-fs-type-registry-206 | f0a53e9be8cc / 82d096df3a93 / 18777c307309 | 9/0/0 |
| OD207 | kernel-superblock-statfs-207 | b95a7b943914 / 52d13a9cc2a1 / 1e38ed4e0226 | 9/0/0 |
| OD208 | kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 / b57b7087955b / dda1739f0f24 | 9/0/0 |
| OD209 | kernel-dcache-directory-cursor-209 | c1aa06f3db5c / 688599f4a9fc / 8272de7c57d6 | 9/0/0 |
| OD210 | kernel-mount-tree-pathwalk-210 | 70ec23a6e021 / e92eca9bbbae / 88d0507a6ab3 | 9/0/0 |
| OD211 | kernel-devtmpfs-mount-context-211 | 65bdd0f9361d / d9c39d4bd39f / 7614e8786fd1 | 9/0/0 |
| OD212 | kernel-block-device-inode-lookup-212 | 3c125777367a / 929aa725b8da / 94b0e5417ead | 9/0/0 |
| OD213 | kernel-cdev-range-map-213 | ec37b2660cd3 / 9353dd80a875 / f3fd0791c6dc | 9/0/0 |
| OD214 | kernel-hlist-membership-214 | ab5082b86f47 / 44c196272970 / 11a17f1313d4 | 9/0/0 |
| D215 | kernel-block-capacity-views-215 | db74f81d30f9 / a7db623e07f0 / 57a495c5ff25 | 9/0/0 |
| D216 | kernel-list-range-dequeue-216 | d4b4805b5cd6 / cbb2c3667c7d / 72272935a77f | 9/0/0 |
| D217 | kernel-pci-header-fields-217 | aac6ed240413 / 522770f17858 / c3314f23ade2 | 10/0/0 |
| D218 | kernel-fat-mode-attrs-218 | de0a3519c60a / 34dcb3a025d1 / 97c844b52a87 | 10/0/0 |
| D219 | kernel-uid-gid-projections-219 | 10f03c00a907 / 299336a5d1dc / 5a34a8435425 | 9/0/0 |
| D220 | kernel-nice-priority-scales-220 | b66fb134d84a / 43586e51f037 / 94222f59b7f4 | 9/0/0 |
| D221 | kernel-folio-extent-geometry-221 | 9810123f7254 / 1e92fd7efea2 / d35909090da6 | 10/0/0 |
| D222 | kernel-pci-function-coordinates-222 | bff88e261b48 / 6162a2c185ce / 0bf61f3694bb | 10/0/0 |
| D223 | kernel-pending-signal-selection-223 | f87b6085b1a0 / 62bc7bbd29f8 / 2ccea048c790 | 10/0/0 |
| D224 | kernel-fat-first-cluster-fields-224 | 1031eea0aeac / 03eb91bfa6d5 / 1610699ef7b1 | 1/0/0 |
| D225 | kernel-signal-mask-word-edits-225 | edd14796a535 / 44f958b07364 / b84050d1fb73 | 2/0/0 |
| D226 | kernel-workqueue-idle-threshold-226 | 24f58445072b / bd9fe22ce6c9 / 49286b5fe879 | 2/0/0 |
| D227 | kernel-e820-map-labels-227 | 4e2486c25b41 / aea4ec745128 / c9e509f884dc | 2/0/0 |
| D228 | kernel-clocksource-conversion-span-228 | 653a77340578 / 3dd9c3427c38 / f63fa756cd49 | 2/0/0 |
| D229 | kernel-ktime-order-predicates-229 | bbab61ed8fc5 / fd3b4d568a2e / 5da6ab1ea563 | 2/10/7 |
| D230 | kernel-fat-entry-cursor-230 | a17d072bca0f / 459cf9b5ac2b / 46d728d0b888 | 0/10/7 |
| D231 | kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 / 9fb8afaa2820 / 8d2acea289e4 | 0/10/7 |
| D232 | kernel-pci-root-ops-routing-232 | 96d61c257a5b / 850cb82bdc8b / 239a9e9833bb | 0/10/7 |
| D233 | kernel-ata-queue-depth-tags-233 | 1887885a9b4a / 907ed5d9a69c / 1cfc0387a14b | 0/10/7 |
| D234 | kernel-pcie-extended-capability-headers-234 | 18df5fdb3297 / b7e19df11492 / e8a6b775ae1d | 0/10/7 |
| D235 | kernel-pcie-link-speed-width-235 | 86f1323a969d / 6b8123553def / 3de898fd7ce3 | 0/10/7 |
| D236 | kernel-pci-bar-slot-layout-236 | 360b02f915bb / 4ec1186c6baf / 639257b28dd8 | 0/10/8 |
| D237 | kernel-pci-bridge-address-windows-237 | e355cab05900 / c0d0467dc143 / 59620916def3 | 0/10/8 |
| D238 | kernel-pci-pme-state-fields-238 | 4d0667cc35aa / e52b0c25856c / 0efae57de1e3 | 0/10/8 |
| D239 | kernel-pcie-payload-read-request-sizes-239 | 543c9318f48f / 89b0ab70df72 / d58db525a9a0 | 0/10/8 |
| D240 | kernel-pcie-slot-indicators-240 | d061f4e639bd / 647877a061ad / 4b6ade1640fd | 0/10/8 |

90 个技术原门共 1188 个直属有类型值，分别为字符串 777、映射 75、布尔 210、数组 96、整数 30。下表逐门保留初发对象的真实根键、物理窗、根值摘要、直属项数、原序比较键及其整体值摘要。访问时仍须核每个直属键的原值与原型；布尔与整数、空值与缺键、数组顺序分别核对。原有 89 门的逐字段及首次比较回查 D240.L773–861 的 technical_gates、I240.L350–438 及各自初发件。新 U240 的 20 键和 5 判据直接取 D240.L950–970，总比较项数 309。

| 限定 ID | 原根键与原窗 | 值 / 原窗 SHA | 键数 | 比较原键（有序） | 比较值 SHA |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | /evidence_boundaries/0 · OD174.L51-67 | 8f7f3b7c4389 / 56456540ca82 | 10 | premises,unknown,reopen_when | cf7922489e40 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | /evidence_boundaries/1 · OD174.L68-82 | dd82110248ee / 4777fd42503f | 10 | premises,unknown,reopen_when | 49dca2753430 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | /evidence_boundaries/0 · OD175.L527-546 | f61fb0ce4690 / f9ae19f9c959 | 11 | premises,unknown,reopen_when | 82a9d6f1c1cc |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | /evidence_boundaries/1 · OD175.L547-562 | 47066cde47cb / c29f337548a2 | 10 | premises,unknown,reopen_when | 361db8df654a |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | /evidence_boundaries/0 · OD176.L474-493 | 54a253f60c28 / 81d43d608ab2 | 10 | premises,unknown,reopen_when | a10748a97d09 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | /evidence_boundaries/1 · OD176.L494-508 | 8df9cbf6797d / 3cbbccd83692 | 10 | premises,unknown,reopen_when | 15abe3378996 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | /evidence_boundaries/0 · OD177.L841-875 | 8ca506a36211 / 1adf4dc58399 | 11 | premises,unknown,reopen_when | bcb2619e1668 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | /evidence_boundaries/1 · OD177.L876-898 | 9171b2985fd6 / 9202cfcf5af9 | 11 | premises,unknown,reopen_when | 563ec0a865df |
| MyOS2:178:U178-01 | /evidence_boundaries/0 · OD178.L472-506 | 2bd643613bef / 588cf47ee207 | 12 | premises,unknown,reopen_when | 254daa79992d |
| MyOS2:178:U178-02 | /evidence_boundaries/1 · OD178.L507-540 | 116441e01f78 / a8b895ad6c59 | 12 | premises,unknown,reopen_when | b6ecf1c36c8a |
| MyOS2:178:U178-03 | /evidence_boundaries/2 · OD178.L541-569 | e72d0750ef4d / 8cabcfcb68b4 | 12 | premises,unknown,reopen_when | db23f2dcb6f6 |
| MyOS2:178:U178-04 | /evidence_boundaries/3 · OD178.L570-602 | bfa745a2b46e / 8660d3953c3f | 12 | premises,unknown,reopen_when | b6e7cd233cef |
| MyOS2:179:U179-01 | /current_evidence_boundaries/0 · OD179.L733-773 | 4a7a30f5305e / b693c5f7f138 | 11 | premises,unknown,reopen_when | 4ad06bd2b3dc |
| MyOS2:179:U179-02 | /current_evidence_boundaries/1 · OD179.L774-814 | 39b9bd87383a / 731c3e534b2f | 11 | premises,unknown,reopen_when | 59a054fd00ad |
| MyOS2:180:U180-01 | /new_technical_items/0 · OD180.L507-545 | 995ce3ec923b / 697552d90a76 | 11 | premises,unknown,reopen_when | b00568eb5292 |
| MyOS2:180:U180-02 | /new_technical_items/1 · OD180.L546-568 | e924ed2b54f8 / 26e503ca2de4 | 11 | premises,unknown,reopen_when | 9e0f45b6728d |
| MyOS2:181:U181-01 | /new_technical_gaps/0 · OD181.L799-853 | 9c8e65a25001 / 1ec50249dd4a | 12 | premises,unknown,reopen_when | cee6ea44bf03 |
| MyOS2:181:U181-02 | /new_technical_gaps/1 · OD181.L854-904 | c7e1dbd6eae1 / 589d566503fe | 11 | premises,unknown,reopen_when | 1329ca53123e |
| MyOS2:182:U182-01 | /new_technical_gaps/0 · OD182.L777-793 | f9f47b6a7550 / 2b2c5cde6d76 | 11 | premises,unknown,reopen_when | b54af85ee40f |
| MyOS2:182:U182-02 | /new_technical_gaps/1 · OD182.L794-809 | 3d3788020dbc / 111b38787c92 | 11 | premises,unknown,reopen_when | 405d498ee7ec |
| MyOS2:183:U183-01 | /new_technical_gaps/0 · OD183.L736-754 | 0afb35d5afb4 / 416366a97e86 | 11 | premises,unknown,reopen_when | db922f2d87ef |
| MyOS2:183:U183-02 | /new_technical_gaps/1 · OD183.L755-770 | ca4b72d80ce2 / f4db8f7a5d4a | 11 | premises,unknown,reopen_when | 04ea4ad30613 |
| MyOS2:184:U184-01 | /new_technical_gaps/0 · OD184.L1088-1098 | 8606b5863a0a / f067e1e05d03 | 11 | premises,unknown,reopen_when | 48b94757745c |
| MyOS2:184:U184-02 | /new_technical_gaps/1 · OD184.L1099-1109 | 722b5a6623c7 / ecd7329838b4 | 11 | premises,unknown,reopen_when | 7474e168a668 |
| MyOS2:184:U184-03 | /new_technical_gaps/2 · OD184.L1110-1120 | f149f8e51306 / 7955c3a7a7f2 | 11 | premises,unknown,reopen_when | 0d912359210a |
| MyOS2:185:U185-01 | /new_technical_gaps/0 · OD185.L1869-1892 | bb24931b2e8d / bcd81c7cf655 | 11 | premises,unknown,reopen_when | 5e1e50f3ed74 |
| MyOS2:185:U185-02 | /new_technical_gaps/1 · OD185.L1893-1908 | 1d3bf9bb6518 / 3e5c74b88cf8 | 11 | premises,unknown,reopen_when | d2dd991bd0cb |
| MyOS2:186:U186-01 | /new_technical_gaps/0 · OD186.L3733-3748 | 59eb2c2532dc / 559cc037ee23 | 11 | premises,unknown,reopen_when | 0053ca0e6c00 |
| MyOS2:186:U186-02 | /new_technical_gaps/1 · OD186.L3749-3764 | e186bf0abdf6 / 742018361e7a | 11 | premises,unknown,reopen_when | 73bc4cb2ba04 |
| MyOS2:186:U186-03 | /new_technical_gaps/2 · OD186.L3765-3781 | 4616ba43d896 / deff99067b86 | 11 | premises,unknown,reopen_when | e06e3f3de1ea |
| MyOS2:187:U187-01 | /new_technical_gaps/0 · OD187.L908-923 | b663144fe8c9 / 171c4102cb71 | 11 | premises,unknown,reopen_when | 79c1fccf6460 |
| MyOS2:187:U187-02 | /new_technical_gaps/1 · OD187.L924-939 | 35096968716b / 7017848c1caf | 11 | premises,unknown,reopen_when | 269f2002ec97 |
| MyOS2:188:U188-01 | /new_technical_gaps/0 · OD188.L930-940 | 38f414ec9979 / 61798bf7a2ff | 11 | premises,unknown,reopen_when | beb04f773a93 |
| MyOS2:188:U188-02 | /new_technical_gaps/1 · OD188.L941-951 | d2ef394cb780 / 52a8c694e7f2 | 11 | premises,unknown,reopen_when | d544de1b1960 |
| MyOS2:189:U189-01 | /new_technical_gaps/0 · OD189.L2126-2160 | 637a16f5c419 / 7d91989865cc | 11 | premises,unknown,reopen_when | 8cd0470e2fd6 |
| MyOS2:189:U189-02 | /new_technical_gaps/1 · OD189.L2161-2189 | 5f438cc55ea1 / 1bdccdb849c3 | 11 | premises,unknown,reopen_when | 0e1d37a90c7c |
| MyOS2:190:U190-01 | /new_technical_gaps/0 · OD190.L913-928 | b8d34f9f2787 / cf4b5504dec9 | 11 | premises,unknown,reopen_when | ade7083e58ff |
| MyOS2:190:U190-02 | /new_technical_gaps/1 · OD190.L929-943 | 140f472a0385 / e1e5e305c849 | 11 | premises,unknown,reopen_when | b3da7ac81861 |
| MyOS2:191:U191-01 | /new_technical_gaps/0 · OD191.L1920-1936 | bb9c87e3c93e / b6d773508bb7 | 11 | premises,unknown,reopen_when | 990949ff05a8 |
| MyOS2:191:U191-02 | /new_technical_gaps/1 · OD191.L1937-1951 | 5e438a401f48 / a0a4c1a9adc5 | 11 | premises,unknown,reopen_when | 4d59c6694690 |
| MyOS2:192:U192-01 | /new_technical_gaps/0 · OD192.L3353-3399 | 27fa5756e9f5 / 61ecd11e0dca | 11 | premises,unknown,reopen_when | 50b5aea311d3 |
| MyOS2:192:U192-02 | /new_technical_gaps/1 · OD192.L3400-3434 | a6d53dc8e1b7 / e9505acc85e7 | 11 | premises,unknown,reopen_when | 9f4edb8d4772 |
| MyOS2:193:U193-01 | /new_technical_gaps/0 · OD193.L266 | 7706402024c7 / a9a5c78a2bc6 | 11 | premises,unknown,reopen_when | 15226999491d |
| MyOS2:194:U194-01 | /new_technical_gaps/0 · OD194.L315 | 490b3f3690c5 / 68bcd3d05fbc | 11 | premises,unknown,reopen_when | 41fbfb4526e8 |
| MyOS2:195:U195-01 | /new_technical_gaps/0 · OD195.L233 | a0cc8aa31ed4 / 3ac724bd08d8 | 11 | premises,unknown,reopen_when | 4136fdd2ad58 |
| MyOS2:196:U196-01 | /new_technical_gaps/0 · OD196.L175 | aedf8ebdd52e / 93e9c6b2e554 | 11 | premises,unknown,reopen_when | 61842f861e7b |
| MyOS2:197:U197-01 | /new_technical_gaps/0 · OD197.L252 | e8ee4ff11fdf / 44a31fb5f001 | 12 | premises,unknown,reopen_when | 5eb40968777c |
| MyOS2:198:U198-01 | /new_technical_gaps/0 · OD198.L418 | 2513944c48ee / 9850985475bc | 14 | premises,premises_source,unknown,reopen_when,reopen_source | a510f76d6145 |
| MyOS2:199:U199-01 | /new_technical_gaps/0 · OD199.L170 | 343279a3e580 / 48c16976fc83 | 13 | source_scope,premises,unknown,reopen_source,reopen_when | 0d99f73f9bc6 |
| MyOS2:200:U200-01 | /new_technical_gaps/0 · OD200.L166 | 8b256f7bd3bd / cbcc3514c58f | 9 | source_scope,reopen_when | 8500198d5ac8 |
| MyOS2:201:U201-01 | /new_technical_gaps/0 · OD201.L174 | 14e2fa89b303 / c6c452515dd3 | 10 | reopen_when | 7faf0e0ee523 |
| MyOS2:202:U202-01 | /new_technical_gaps/0 · OD202.L148 | 29f61b4e34aa / 871cf9a129ed | 9 | evidence_needed,reopen_when | bdd1d76a9eec |
| MyOS2:203:U203-01 | /new_technical_gaps/0 · OD203.L152 | 0bbd90029865 / e3c29607255d | 11 | authorization_needed,evidence_needed,reopen_when | 52c1c42432f5 |
| MyOS2:204:U204-01 | /new_technical_gaps/0 · OD204.L158 | 1a4c5948d3ad / 84abf0e32ef0 | 12 | authorization_needed,evidence_needed,reopen_when,scope_origin | 473146e9c7c7 |
| MyOS2:205:U205-01 | /new_technical_gaps/0 · OD205.L167 | 61720fa0d28d / e8652db29612 | 12 | authorization_needed,evidence_needed,reopen_when,retain_U204_independent_condition | 3f067dba754b |
| MyOS2:206:U206-01 | /new_technical_gaps/0 · OD206.L683 | c32441ab899a / 7e915d0869d8 | 12 | authorization_needed,evidence_needed,reopen_when | 21999103f8bf |
| MyOS2:207:U207-01 | /new_technical_gaps/0 · OD207.L1209-1328 | 6845e27c2a60 / 8ed20b9ab9c6 | 10 | authorization_needed,evidence_needed,reopen_when | 0bdf94f925cc |
| MyOS2:208:U208-01 | /history_records/129 · OD208.L5841 | d33f818b71f6 / dfd7258f4f33 | 10 | reopen_when,authorization_needed,evidence_needed | 7e754c2b4863 |
| MyOS2:209:U209-01 | /new_technical_gaps/0 · OD209.L1210 | f1b39a7eff9f / 3e8e152ad43e | 9 | reopen_when,evidence_needed | 24166972b5ba |
| MyOS2:210:U210-01 | /new_technical_gaps/0 · OD210.L187 | 004ea9dcd936 / dc942d988a7c | 10 | authorization_needed,reopen_when,evidence_needed | c652d6239f15 |
| MyOS2:211:U211-01 | /new_technical_gap · OD211.L201 | 8c43b93fa768 / 21e8c5561356 | 10 | authorization_needed,reopen_when | 375bbe52e546 |
| MyOS2:212:U212-01 | /new_technical_gap · OD212.L505 | fa51fb59e969 / 619b032fd771 | 11 | authorization_needed,reopen_when,evidence | 02d28afb7d30 |
| MyOS2:213:U213-01 | /new_technical_gap · OD213.L1976 | db310495dc9a / 3bf4e4068767 | 10 | authorization_needed,reopen_when,evidence_needed | 3f3727599d1e |
| MyOS2:214:U214-01 | /new_technical_gap/gates · OD214.L3200 | 79308c4196e0 / 7c7ff8eb5892 | 10 | authorization_needed,evidence_needed,reopen_when | 57d711389c17 |
| MyOS2:215:U215-01 | /new_technical_gap/gate · D215.L4917 | b66822d9a2f5 / 694ff0864d25 | 10 | authorization_needed,evidence_needed,reopen_when,scope | 5529b4245b9f |
| MyOS2:216:U216-01 | /new_technical_gap · D216.L3735 | 7b4d3df48b24 / f5251389869a | 11 | scope,authorization_needed,evidence_needed,reopen_when | e60b242a2005 |
| MyOS2:217:U217-01 | /new_technical_gap · D217.L117 | 60fb208fa4f6 / 7bfa733e546e | 14 | scope,authorization_needed,evidence_needed,reopen_when | 062fb644965d |
| MyOS2:218:U218-01 | /new_technical_gap · D218.L461 | a4b5f1e9db81 / 4f0134a95f8c | 15 | scope,authorization_needed,evidence_needed,reopen_when | e2303b43be69 |
| MyOS2:219:U219-01 | /new_technical_gap · D219.L469 | 867cf2a232e8 / c4fbd28055fc | 15 | scope,authorization_needed,evidence_needed,reopen_when | 778b0c3ffffd |
| MyOS2:220:U220-01 | /new_technical_gap · D220.L118 | a315c367aeaf / 1f37f2fb67bd | 15 | scope,authorization_needed,evidence_needed,reopen_when | 2f5e85295b3e |
| MyOS2:221:U221-01 | /new_technical_gap · D221.L302 | 6f925db0a783 / f2f9f8742b97 | 20 | scope,authorization_needed,evidence_needed,reopen_when | 3b844a5b3837 |
| MyOS2:222:U222-01 | /new_technical_gap · D222.L367 | a6084042f26a / 83d85f2133a7 | 20 | scope,authorization_needed,evidence_needed,reopen_when | 68b91760ba01 |
| MyOS2:223:U223-01 | /new_technical_gap · D223.L395 | 05a2b4941f9f / 7aa15f6b03a5 | 22 | scope,authorization_needed,evidence_needed,reopen_when | 7e55dc6aa01c |
| MyOS2:224:U224-01 | /new_technical_gap · D224.L416 | 73074900d600 / 6e3d503a5491 | 22 | scope,authorization_needed,evidence_needed,reopen_when | bedd5b37205a |
| MyOS2:225:U225-01 | /new_technical_gap · D225.L40 | 1084b4edd2c7 / f7ae2f8afa7d | 22 | scope,authorization_needed,evidence_needed,reopen_when | 463c70db21c0 |
| MyOS2:226:U226-01 | /new_technical_gap · D226.L43 | 211c5fea6056 / bc1f93b071ab | 22 | scope,authorization_needed,evidence_needed,reopen_when | f426bc690a8a |
| MyOS2:227:U227-01 | /new_technical_gap · D227.L41 | 9251654122be / 5a277a45ec9c | 20 | scope,authorization_needed,evidence_needed,reopen_when | 5f3de4365db9 |
| MyOS2:228:U228-01 | /new_technical_gap · D228.L43 | 03c696df0804 / b6be043c02b3 | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 475c28f6758f |
| MyOS2:229:U229-01 | /new_technical_gap · D229.L44 | b09ec91bb14f / 982ee9bada3a | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | b01fe6133937 |
| MyOS2:230:U230-01 | /new_technical_gap · D230.L43 | 0055965cf4e1 / 7842da0ce81f | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | a03f2700b74d |
| MyOS2:231:U231-01 | /new_technical_gap · D231.L44 | 2e93a17c455e / 4a1db84c7b3b | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 2bef83087faa |
| MyOS2:232:U232-01 | /new_technical_gap · D232.L39 | b5d39ecf57b4 / b68a07fa1147 | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 1b32de33499a |
| MyOS2:233:U233-01 | /new_technical_gap · D233.L460-480 | 940ec51ef5c9 / 3e204b809a49 | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 9dab37504946 |
| MyOS2:234:U234-01 | /new_technical_gap · D234.L455-475 | ec1c9aa3eefe / 297e975d3efc | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | d5aa3d39bc93 |
| MyOS2:235:U235-01 | /new_technical_gap · D235.L465-485 | 5d4196bf0a55 / eb5296da3e9c | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | bff8cb831d76 |
| MyOS2:236:U236-01 | /new_technical_gap · D236.L441-461 | 14b06fb8400e / df6bdd331424 | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 70f3c4cf5ea4 |
| MyOS2:237:U237-01 | /new_technical_gap · D237.L465-485 | 174af5241ef6 / 3ba99d4f6807 | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 74ffe7c599f6 |
| MyOS2:238:U238-01 | /new_technical_gap · D238.L8252-8272 | 342720843c7a / 561780e99b54 | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 03c3855441d7 |
| MyOS2:239:U239-01 | /new_technical_gap · D239.L880-900 | e2678aee322b / 3520b25f958c | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 717ed6f3fd1d |
| MyOS2:240:U240-01 | /new_technical_gap · D240.L950-970 | f625cb2c471e / 677afdf239e6 | 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | ba4e732d3eef |

U240-01 关联指定构建与同次 PCIe 端口的实槽观测。须有 Owner 对该构建/端口的授权、传统 PCIe 0x10 起点及 Slot Implemented、三个寄存器各自偏移/宽度/存在/原字、物理槽对应及同次指示灯或 PDS/PDC 的直接使用。它以该组条件继续待证；I240.L440–454 对十一近邻另列边界。D240.L950–970 的值 SHA f625cb2c471e，20 键之一 graph_origins 明指已签原图，是初发原值的一部分。可用根键和逐字段指纹引用这整项，不得删值、改型或再内嵌一代历史树。

历代作者原冻和独审后账按对应原签逐批复核。D240.L862–887 保留 216–240 作者态；I240.L522–545 为 216–239 对照，I240.L773–777 为 240 后签。217 先 G00 后末段确认的原事实见 AD217.L189，218 先读后 G00 见 AD218.L214。

| 批 | 作者冻结 | 审后 | 逐签原窗 | 末签 / SHA |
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
| 240 | 131/2/90/223 | 133/0/90/223 | I240.L553–775 | I240.L828 · 2e02777e5c66 |

223–240 每批两图，224 给 223 的两份修正独立保留，共 38 组、4582 格、固定选案 1314 格。下表逐组给出原件提交、相对文件、实际内容窗与摘要、全量和原选案四数；路径以 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 为根。D240.L888–892 还含旧组的原格索引、选案、按案/边分计、原签、修正与后签者；240 新图由本表的原窗和 A240 的 /cells、B240 的实际箭头/case 属性逐项定位。241 作者和独审要重开原物逐格核端点、次序、类型、守卫、有效/缺席、实际消费与签时。

| 原图组 | 固定提交及相对文件 | 实际物理窗 / SHA | 全量 | 选案 |
| --- | --- | --- | --- | --- |
| A/original_223 | f87b6085b1a0 · kernel-pending-signal-selection-223/facts-and-boundaries.yaml | A223.L48-126 · d86f97f6a5ad | 72/32/40/32 | 27/12/15/12 |
| A/original_224 | 1031eea0aeac · kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml | A224.L50-128 · 56d37c177e4b | 72/36/36/36 | 27/13/14/13 |
| A/correction_224_of_223 | 1031eea0aeac · kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml | A224.L132-154 · fd360627b49d | 16/12/4/12 | 6/5/1/5 |
| A/original_225 | edd14796a535 · kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml | A225.L45-123 · 54d0b343006f | 72/30/42/30 | 27/11/16/11 |
| A/original_226 | 24f58445072b · kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml | A226.L55-152 · 68fc91667d4b | 90/54/36/54 | 30/19/11/19 |
| A/original_227 | 4e2486c25b41 · kernel-e820-map-labels-227/facts-and-boundaries.yaml | A227.L61-187 · 062c80164c8b | 120/54/66/81 | 45/25/20/44 |
| A/original_228 | 653a77340578 · kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml | A228.L66-152 · f4ddb727ed82 | 80/61/19/61 | 30/23/7/23 |
| A/original_229 | bbab61ed8fc5 · kernel-ktime-order-predicates-229/facts-and-boundaries.yaml | A229.L71-199 · 32b41c81618f | 120/95/25/125 | 36/29/7/39 |
| A/original_230 | a17d072bca0f · kernel-fat-entry-cursor-230/facts-and-boundaries.yaml | A230.L55-233 · 6cbc25edd492 | 168/74/94/81 | 42/19/23/22 |
| A/original_231 | 93e971b89b89 · kernel-vfs-inode-superblock-flags-231/facts-and-boundaries.yaml | A231.L58-186 · 89f72fdff0e0 | 120/75/45/75 | 36/23/13/23 |
| A/original_232 | 96d61c257a5b · kernel-pci-root-ops-routing-232/facts-and-boundaries.yaml | A232.L53-211 · 2d9617a111a0 | 150/60/90/60 | 45/20/25/20 |
| A/original_233 | 1887885a9b4a · kernel-ata-queue-depth-tags-233/facts-and-boundaries.yaml | A233.L61-200 · 44b35ce14027 | 130/59/71/59 | 39/21/18/21 |
| A/original_234 | 18df5fdb3297 · kernel-pcie-extended-capability-headers-234/facts-and-boundaries.yaml | A234.L53-201 · 9c2eeefbe462 | 140/66/74/66 | 42/28/14/28 |
| A/original_235 | 86f1323a969d · kernel-pcie-link-speed-width-235/facts-and-boundaries.yaml | A235.L36-192 · a0cea498f4fd | 132/87/45/95 | 36/28/8/34 |
| A/original_236 | 360b02f915bb · kernel-pci-bar-slot-layout-236/facts-and-boundaries.yaml | A236.L38-248 · 684905a21e5e | 182/99/83/99 | 42/20/22/20 |
| A/original_237 | e355cab05900 · kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml | A237.L38-248 · e6dab407c58f | 195/134/61/134 | 39/31/8/31 |
| A/original_238 | 4d0667cc35aa · kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml | A238.L143-298 · b25ffab2ad68 | 144/107/37/107 | 36/29/7/29 |
| A/original_239 | 543c9318f48f · kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml | A239.L85-240 · 5fc7bbd57c03 | 144/96/48/96 | 36/25/11/25 |
| B/original_223 | f87b6085b1a0 · kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot | B223.L57-145 · c9ff5a3e23fa | 72/32/40/32 | 27/12/15/12 |
| B/original_224 | 1031eea0aeac · kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot | B224.L58-146 · 1e1c6911f992 | 72/36/36/36 | 27/13/14/13 |
| B/correction_224_of_223 | 1031eea0aeac · kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot | B224.L154-172 · cbf73d19b242 | 16/12/4/12 | 6/5/1/5 |
| B/original_225 | edd14796a535 · kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot | B225.L44-132 · 829ada72ed37 | 72/30/42/30 | 27/11/16/11 |
| B/original_226 | 24f58445072b · kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot | B226.L52-160 · fe2145bdf024 | 90/54/36/54 | 30/19/11/19 |
| B/original_227 | 4e2486c25b41 · kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot | B227.L52-186 · 1f4970f19188 | 120/54/66/81 | 45/25/20/44 |
| B/original_228 | 653a77340578 · kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot | B228.L52-141 · e6571adaf476 | 80/61/19/61 | 30/23/7/23 |
| B/original_229 | bbab61ed8fc5 · kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot | B229.L65-207 · 4511a9d1409b | 120/95/25/125 | 36/29/7/39 |
| B/original_230 | a17d072bca0f · kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot | B230.L39-220 · 5797ef285347 | 168/74/94/81 | 42/19/23/22 |
| B/original_231 | 93e971b89b89 · kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags-paths.dot | B231.L59-190 · d75858b36b36 | 120/75/45/75 | 36/23/13/23 |
| B/original_232 | 96d61c257a5b · kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing-paths.dot | B232.L38-202 · 1ec613787eeb | 150/60/90/60 | 45/20/25/20 |
| B/original_233 | 1887885a9b4a · kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags-paths.dot | B233.L48-190 · d682e59eb4c8 | 130/59/71/59 | 39/21/18/21 |
| B/original_234 | 18df5fdb3297 · kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers-paths.dot | B234.L37-190 · 1c7ce2951aae | 140/66/74/66 | 42/28/14/28 |
| B/original_235 | 86f1323a969d · kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width-paths.dot | B235.L37-180 · 096eaae466ee | 132/87/45/95 | 36/28/8/34 |
| B/original_236 | 360b02f915bb · kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout-paths.dot | B236.L40-235 · 6a2e40bed320 | 182/99/83/99 | 42/20/22/20 |
| B/original_237 | e355cab05900 · kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot | B237.L41-261 · a85ad878ece5 | 195/134/61/134 | 39/31/8/31 |
| B/original_238 | 4d0667cc35aa · kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot | B238.L145-312 · 45ff56daa108 | 144/107/37/107 | 36/29/7/29 |
| B/original_239 | 543c9318f48f · kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot | B239.L102-269 · 7fba3bc17d60 | 144/96/48/96 | 36/25/11/25 |
| A/original_240 | d061f4e639bd · kernel-pcie-slot-indicators-240/facts-and-boundaries.yaml | A240.L85-240 · c5826a5bd4fe | 144/99/45/99 | 36/27/9/27 |
| B/original_240 | d061f4e639bd · kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators-paths.dot | B240.L102-269 · 6c85a0f13b0b | 144/99/45/99 | 36/27/9/27 |

236、237、238、239、240 各有 FIRST、D、T、E、M 五份当期后签消费，逐批分别为 420、390、360、360、360 格（共 1890）。236–239 从 D240 的 retained_historical_graphs/prior_consumers 直达当期签件、原图真格/定义/箭头和样本，逐条核签、位置、类型、守卫和来源。240 由 FIRST240 /graph_origins、D240 /new_technical_gap/graph_origins、T240.L53、E240.L97、M240.L149 各自直达 V02/V08/V09 的两图 72 个实格；相关原件签于 A/B L83、D L971、T L62、E L110、M L168。

闭项原签目录 D240.L893–909、I240.L496–516；各条以生效时的具名签列为准，之后的签词附在原笔旁。保留 R231-01；R232-01 四组属性 27/27/16/30、R232-02 与 D00-232；R233-01 的 1518 关联（1484 原登、28 窗补 34）及 D00-233；R234-01 五个实签与 D00-234、D00-235 EMPTY；R236-01 与 D00-236；R237-01 的旧检索 45 命中、12 文件版本、42 明列与 35 欠精窗/9 欠版本、16 引文，R237-02 的 C307.L320 空行与 L321 正确比较、D236.L441–461 真根，以及 D00-237 CLOSED、D00-238 EMPTY。I239.L755 的 D00-239 原 OPEN、I240.L80/L777 的后续 CLOSED 和 D00-240 EMPTY 并列。其他旧闭项逐笔以完整六列表重开原签。

## 新增观察的准入与首笔

唯一实物观察条件：若要把功率字段及系统预算标志归属实际条目，须由 Owner 另授指定构建、同次同一 PCI 功能的观察，取得功能身份、扩展能力 0x0004 的实际起点及头、同一选择事务的索引和记录归属、三个相对槽各自实际偏移/宽度/存在性及原值，并有同次直接消费者解释数据字段和预算位的原证据。

逐门比较：以本合同上文 90 个初发根及 309 个比较键为准，逐键核原值、类型、次序与物理窗，再把本条独立观察条件和原门的对象、授权、待补证据、阻断、重开条件直接对照。特别说明 182 的构建及类分派、217 基本头、222 的 BDF、232 根配置路由、234 扩展头、235–240 各自不同寄存器与 U240 的具名实槽条件。仅同一总线或同一寄存器相对偏移不能判等。每项标等价、可关联或有独立差异，并给逐项理由与消费的原键。

首笔实施：先在无新限定编号的两份原图内署名，另次打开两件核全内容和摘要，再比较所有原门。等价则复用原门、新增零；确有独立缺口时，由真实发现者在本人原处首次具名登记至多一项，保留实际时点、身份、UUID、配置、两个阻断维度、重开条件、逐门比较和原值、两图三案 78 格及原签。首次笔只在实际发现时产生，禁止预占编号和预签。D→T→E→M 均沿用这份首笔的原键顺序、值、类型、具名和时间。

FIRST 的授权定位须指向上面唯一实物观察条件的实际物理行；另列比较说明、首笔实施、Owner 原令所在的不同真实行。每个后签件的直接索引均须能独立回到原件、图定义、签行和样本。技术门 0 或 1 个新增时，241 作者原冻候选四数依次为 133/0/90/223 或 133/0/91/224。D00-240 由 I240 具名签空；新集合与新成员由当批独审按实单判。先前裁定不随 241 的纸面输入重判。

## 交付、独审与恢复手续

241 唯一约定结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/。目前状态为 NOT_CREATED。未来在真实授权及本人 G00 后一次交六个新常规文件；六件各有独立身份、任务 UUID、实际配置和 UNATTESTED、上海原始签时、实际 inputs_read/source_versions/source_ranges/consumption_index 及精确物理原窗。

| 原文件名 | 先后与验收责任 |
| --- | --- |
| MANIFEST.md | M 最后签，重开另五件全字节、Blob、五数、签行/签时、A/B 各三案 39 格、原笔与风险账、P6、实际 G00、本人签前原生 P13。 |
| kernel-pcie-power-budget-records.md | T 在 D 后、E 前签，解释选择量、六字段、预算及是否可组成记录，列十二案、两图实用、独立差异。十三个同号技术用途键各给原型、固定定义、物理窗、用途及两图实用，便于 E 后签逐槽消费。 |
| facts-and-boundaries.yaml | A 用位操作。列类型化原输入、13 个边定义及全 156 格，保留候选/实际输入、守卫、端点、缺因、次数、样本和汇总；首次文件全字节不出现尚未首登的编号。 |
| kernel-pcie-power-budget-records-paths.dot | B 用整除与位权从题表自算，在真实 DOT 箭头给节点、候选顺序、输出类型和十二案属性。每条属性直接解码、跳过也留原位。保存本人分立的首次签名及另次回读。 |
| deferred-findings.yaml | D 保留 223 行六列签词、67 份初发及原签、90 门 1188 直属值/309 判据、各代原冻/审后和图/后签原索引。登记真实比较及新门（如有）。逐项保全既闭与旧开放当时原签，D00 另计。 |
| evidence.md | E 在 T 已署后逐槽将准确命题接到十三个固定宏定义内的逐字行（含 TAB/LF）、源版本、链接和 T 同号用途的真实键/值/行摘要/签时；对两图实际使用或仅题设分别定位。三版本查重、启动与分支实证独立记录。 |

E241 的 inputs_read、source_versions、source_ranges 须登记真实已签的 T241，Q01–Q13 各自重开 T 的同号用途及真实图格或题设、原型、值摘要、物理行摘要和具名末签。T 不提前引用 E。FIRST（如有）、D、T、E、M 各自直接重开 V02/V07/V12 两图 78 格；有首登为五份 390 格，无首登为四份 312 格。利用同一固定对象的引用去重时仍须按每个消费人和每个样本分别核证、签明实际内容。

启办前由完成正式接任的新端核同双方原笔、旧端核回和最新后决，收到 Owner 在该端原处另下恢复令后才分配；每席按工作令 31 用原订阅、记录实际可见型号/档位与 UNATTESTED。作者与独审是后续分别实派的独立身份。本人先开读账、逐段亲收并另次确认全部 28 项，亲取已发 C311、AD240（含 I240 全文）与 K240 全文，核停写、在途、锁、最新回读和后决。遇压缩，首操作只读恢复进度、末次完整返回、断点和后决，结果单独返回，再另次续办。

G00 仅实派作者本人可取。完整比对 refs/remotes/origin/time、refs/remotes/origin/master、refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/claude/dazzling-cori-q0dnyt，核实 240 裁定/检查点/311 三件实发并回读、d061f4e639bd 为执行唯一期望父、原树 2770 项、目标六件 absent、占锁和在途。PR16 与 17 各取正文、issue 评论、行评和评审，无 since 翻至空页。固定评论 id/body/created_at/updated_at 逐项核，按最后实发基线重扫正负标记，包括旧作者唯一交付及未来作者交付尚无。

截至 240 执行 G04，PR16 的 issue/inline/reviews 为 77/0/1；PR17 为 482/0/30，issue 页 100/100/100/100/82/0；直接定评 221，正 814、负 2522。此前 PR17 为 481、定评 220、正 813、负 2523。此为执行原笔；240 后合同/导航评论以 X17 随后的实际发表和独立回读为后继基线，不预填次数、提交或评论号。

G01 重取启动原句、分支金丝雀与涉及定义。G02 先 A、B 冻结和分别回读，再实比旧门、按需首笔，随后 D、T、E、M。G03 从六份最终原字节重新解析，按每案、边、每个后签者和 Q 槽核实际值及去向，逐一核各处最新汇总。作者和独审各自用固定源复算，限源码通过及正式判词分别签；完整本地 P9、项目及其脚本、预处理/编译/链接、Graphviz、VM、真实 I/O、安全测试与密码分析均 NOT_RUN。

P1 各件检查私径、凭据、连续四十位十六进制。P2 锚定完整宏定义内原文、原命题及已签 T 的真实用途；P3 固定源，P4 只及实读代码和选项，P5 单列外部技术断言，P6 逐件标签数 M/T/A/B/D/E=0/0/0/0/0/13，实际同核后才签 13/13/0。P7 保留观察门，P8 保全原签，P9 选核 1/2/3/4/5/7/8/9/11/13，6/10/12 分别核外部断言、源码差分和常规新增。P13 取本人签前真实原生用量，公开用短摘要。

正式接任完成且收到恢复令后，唯一新端方可按 expected-head、force=false、单父快进及原树逐项保全发表未来结果。核净增六件，活动/固定 Contents、Blob 与冻结原字节合验；大件用实得原始字节补核。PR17 仅发一笔唯一交付。写后遇疑先查原笔，确未落盘才按 Retry-After 或 63 号 10/20/40 秒安排重试，记录冲突与结果。发表人与实派作者各自另次 G04，作者具名停笔；其后才派独审并同轮发布裁定、检查点、下一合同。

## 分支、启动及本人实读

固定 FLAGS=mykernel/scripts/options_flags.cmake（time 全件 2658/84/0/87/67d64e8ae02f，物理 L1–85，CMAKE_C_FLAGS 块 L57–70、赋值行 L58）；PANIC=mykernel/debug/panic.c。四项核对依序为当行在当版、旧行在旧版、旧行在当版、当行在旧版。直接 master 与 time 分别核，历史 master 作配对。

| 现行版/文件 | 现/旧行 | 现/旧 Blob | 现/旧行 SHA | 四数 |
| --- | --- | --- | --- | --- |
| time · mykernel/scripts/options_flags.cmake | 41/40 | 6019436417ad/69f129d529fe | cbbe2a0a6613/c507a180ec1d | 1/1/0/0 |
| direct_master · mykernel/scripts/options_flags.cmake | 41/40 | 6019436417ad/69f129d529fe | cbbe2a0a6613/c507a180ec1d | 1/1/0/0 |
| time · mykernel/debug/panic.c | 79/79 | 2e9d5b195559/a66882bf491d | fbc05cdd7f27/274d8814828a | 1/1/0/0 |
| direct_master · mykernel/debug/panic.c | 79/79 | 2e9d5b195559/a66882bf491d | fbc05cdd7f27/274d8814828a | 1/1/0/0 |

G01 的三句原文、原位置与实物指纹如下。完整规则以固定版为准。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

agent-workspace/conventions.md L6，提交 265f8a5a04cd / Blob ca21465d1319，全件 6041/63/0/0/78cf52c177ed，原行 196/1/0/0/35a326e1d050。[6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

agent-workspace/tasks/00-gpt-task-protocol-v2.md L22，提交 66a504e80238 / Blob ebb0e304cf48，全件 10239/117/0/0/3a38f239f4a8，原行 61/1/0/0/face5cd8d85d。[22](https://github.com/08822407d/MyOS2/blob/66a504e80238/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74，提交 66a504e80238 / Blob 2dd70d822b3b，全件 6281/79/0/0/a60f26834a71，原行 289/1/0/0/5b7332ae86e9。[74](https://github.com/08822407d/MyOS2/blob/66a504e80238/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

本人实读 MyOS2 16 项含工作令 L1–610，MA 正式 1.1-r10.359 共用全文及配套、Mne 接收命名局部，合计 28 项。十三段由本席依次收至原尾并另次确认，末段至 FULL-RULES.md L572，原生 94 收齐、99 确认，读账 dcd4463479f1。下表摘要为实际所读原窗，版本和原包成员按原件拆列。

| 序 | 原件/包成员 | 版本 | 原窗 / SHA | 实读原生号 |
| --- | --- | --- | --- | --- |
| 01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 66a504e80238 | L1–610 · 199d80aca4e3 | 34/39/44 |
| 02 | agent-workspace/README.md | 66a504e80238 | L1–52 · 3eacc59b473a | 44/49 |
| 03 | agent-workspace/conventions.md | 66a504e80238 | L1–63 · 78cf52c177ed | 49 |
| 04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 66a504e80238 | L1–117 · 3a38f239f4a8 | 49 |
| 05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 66a504e80238 | L1–108 · 87611ad53e68 | 49 |
| 06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 66a504e80238 | L1–41 · 9fbdaf9a174b | 49/54 |
| 07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 66a504e80238 | L1–45 · 3c4665950f27 | 54 |
| 08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 66a504e80238 | L1–79 · a60f26834a71 | 54 |
| 09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 66a504e80238 | L1–68 · 4170527390d2 | 54 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 66a504e80238 | L1–58 · e2f8e1ad062d | 54 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 66a504e80238 | L1–65 · 256e51a561a5 | 54 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 66a504e80238 | L1–68 · 94610f2cbccc | 54/59 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 66a504e80238 | L1–140 · b48ecd092860 | 59 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 66a504e80238 | L1–59 · 078c013e797e | 59 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 66a504e80238 | L1–67 · 15df133f06ce | 59/64 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 66a504e80238 | L1–122 · 5663f6a293fe | 64 |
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

本席从同轮固定对象重开三件，另亲读 I240 全文。表中每段可在本席原生返回中逐字命中。C310 的宽段另收 430–440 与 440–496，以补齐显示。

| 原件 / 实读物理窗 | 含尾 SHA | 本席原生号 | UTC / 原生行 SHA |
| --- | --- | --- | --- |
| C310.L1–244 | 4b0913d6154d | 125 | 2026-12-26T16:10:34.496Z · d211b2c48fe1 |
| C310.L245–652 | d077150d8b4d | 130 | 2026-12-26T16:10:39.027Z · 9c3319e76965 |
| C310.L440–496 | cf17373c0435 | 138 | 2026-12-26T16:10:45.771Z · ed7e5270d7a0 |
| AD239.L1–350 | 44d740fcc652 | 138 | 2026-12-26T16:10:45.771Z · ed7e5270d7a0 |
| C310.L430–440 | 0e2d637f2f92 | 146 | 2026-12-26T16:10:50.933Z · 7d9f46935a8f |
| AD239.L351–610 | 97ecd64d2622 | 146 | 2026-12-26T16:10:50.933Z · 7d9f46935a8f |
| AD239.L611–890 | f8d39329592f | 151 | 2026-12-26T16:10:55.668Z · 86e6da628a25 |
| K239.L1–191 | 067a651bda92 | 156 | 2026-12-26T16:10:59.232Z · 0ab1f67f42ec |
| I240.L1–272 | 07661430cf82 | 163 | 2026-12-26T16:11:04.846Z · 26f3d588b7d7 |
| I240.L273–546 | 3c0fce1bdc73 | 180 | 2026-12-26T16:12:56.218Z · 180b4dc78ab1 |
| I240.L547–828 | c1e653d43a17 | 185 | 2026-12-26T16:13:02.519Z · 94521de21338 |

本人签前 P13 原生 442，UTC 2026-12-26T16:24:58.183Z，原生行含尾 SHA 0aba1cd3552d。依次为输入、缓存输入、缓存写入、输出、推理输出、总数；累计 7470421/7079503/0/36816/6003/7507237；最近 181397/177533/0/518/344/181915；已见最高单次输入 244956，可见窗口 258400。Owner 原处用户令核至第 4706 条，接任与恢复仍按上列条件。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-241　01a2b31c-6857-7750-9283-c173a18a52a0　gpt-6.2-astra / max　UNATTESTED　2026-12-27T00:25:06.861586+08:00（上海）。
