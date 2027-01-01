---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239
batch: 239
contract_number: 309
phase: 2
record_type: kernel_pcie_payload_read_request_sizes_contract
evidence_class: 固定源码、题设整数与具名冻结原件
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-239
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-239
designer_task_id: 01a2b291-c97c-7282-b3d9-1941b8fe9428
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T21:53:02.724107+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 4d0667cc35aa
preceding_release: 5c0d1e365d34
adopted_review_sha256_short12: cbeff1b53562
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2b1e6-6634-76b0-8e4b-093e7e191f5b
execution_status: READY_FOR_DISPATCH_AFTER_MAINLINE_READBACK
activation: 238 裁定、检查点与 309 真实发表回读后由 X17 另行实派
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
- agent-workspace/lead/MYOS2-LEAD-002/308-kernel-pci-pme-state-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-bridge-address-windows237-reviewed-pci-pme-state-fields238.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- I238 全文、独审交回、主线采纳、两次发表回读及作者停写
- FIRST238、65 件初发 D、219 行六列原签与 28 项本人规约
source_versions: Git 原件按仓库、固定提交和路径；具名原件按别名和字节摘要。
source_ranges: 物理行从 1 起，含首尾和原行尾。有类型值按原键序紧凑 UTF-8 JSON。
open_questions:
- 88 个既有技术门按原授权、判据和条件待证。
- 给定寄存器的静态尺寸对比与同一真实功能、配置及消费者之间仍缺直接原证。
---

# 309　PCIe 支持负载、配置负载及最大读请求

维护者拿到同一 PCIe 功能的两个寄存器字和一个待比较的字节数时，要能分别判断这项功能声明的负载上限、当前配置的负载上限，以及读请求上限。十二案检验两个配置字段共享同一控制字时的独立性、配置超出声明的情形，以及缺字、零值和未命名编码。输出为现场读数的解释规则，取数和运行另行授权。


## 权限、交接及计数

Owner 在 X17 原生轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b、序号 4706（上海 2026-12-26 18:29:56.470）直接要求“你继续推进下一个5批任务，完成第240批后按原令办理新老对话交接。” X16 原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 保留每次五批、每二十批交接、至 300 或全部分析提前完成即止的原令。按工作令第 30、31 条，仅现有订阅。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED）唯一协调和发表。

238 作者 MYOS2-LEAD-002-CODEX-EXEC-98（01a2b263-b3d8-7ff0-8187-4702f0dd1a2d，gpt-6.2-sol / max，UNATTESTED）。固定执行 4d0667cc35aa 的唯一父 e355cab05900，原 2752 项保全，新增六件 3308615 B，实发 2758 项。上海首次 G00 20:49:33，正/负 798/2386、旧定评 214。X17 G04 21:13:11、作者独立 G04 21:14:25，均为 799/2385、定评 215。作者 21:15:59.093887 签停，原回读 51bd923d3e40。PR16 为 75 条 issue 评论、1 条评审；PR17 从 477 到 478 条 issue 评论，行评 0、评审 30。[238 正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8093870669)

独审 MYOS2-LEAD-002-CODEX-REVIEW-238（01a2b27e-dba2-7bc1-ba26-352e2b1654d6，gpt-6.2-astra / max，UNATTESTED）于上海 21:35:44.247750 签署 I238，X17 已采纳。技术 PASS_BOUNDED_SOURCE_MODEL，正式 PASS_PENDING_LOCAL。R237-01、R237-02 和 D00-237 各有独立闭签，D00-238 为空。作者冻结 129/2/88/219，审后 131/0/88/219。四数依次为已闭文档、开放文档、技术待证和限定 ID 总数，D00 单记。

238 裁定、检查点和本合同同次实际发表回读前为本窗 2/5、本代 17/20、X17=17，成立后为 3/5、18/20、X17=18。239 属 236–240 授权窗，后续实际派作者才用序号 99。设计冻结时作者、独审均未派，首次 G00 未取、首项未发起、结果目录未建、业务写者 0。第 240 批裁定、检查点与 241 合同实发回读后记 5/5、20/20、X17=20，核尽后台和在途后交接，241 派作者前等 Owner 新令。历史 C12=9、C13=1、X14=22、X15=10、X16=20；若分析继续，260、280 同律。


## 固定原件与前次裁定

Git 逻辑源为 08822407d/MyOS2。如下各表 B/LF/CR/TAB 计原始字节与行尾，Git Blob 和 SHA-256 分别写短 12 位。旧 lead 为 5c0d1e365d34，执行为 4d0667cc35aa。各来源只登记一笔。

| 别名 | 逻辑原件 | 提交 / Blob | B/LF/CR/TAB · SHA | 签名定位 |
| --- | --- | --- | --- | --- |
| M238 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md](https://github.com/08822407d/MyOS2/blob/4d0667cc35aa/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md) | 4d0667cc35aa / fb94ec6c1465 | 147804/456/0/0 · 4adb88577d83 | M238.L436 |
| T238 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md](https://github.com/08822407d/MyOS2/blob/4d0667cc35aa/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md) | 4d0667cc35aa / edf66abe704c | 89602/363/0/0 · 1672e6fc5b06 | T238.L265 |
| A238 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/4d0667cc35aa/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml) | 4d0667cc35aa / 6a479e285ceb | 177532/299/0/0 · 6f85def0c156 | A238.L299 |
| B238 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot](https://github.com/08822407d/MyOS2/blob/4d0667cc35aa/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot) | 4d0667cc35aa / 8bedc78138a4 | 247937/313/0/0 · 57f7e5602d02 | B238.L142 |
| D238 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/4d0667cc35aa/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml) | 4d0667cc35aa / e52b0c25856c | 2439573/8273/0/0 · 0efae57de1e3 | D238.L8273 |
| E238 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md](https://github.com/08822407d/MyOS2/blob/4d0667cc35aa/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md) | 4d0667cc35aa / fd7445ced63e | 206167/650/0/98 · 01101685d0dc | E238.L450 |
| C308 | [agent-workspace/lead/MYOS2-LEAD-002/308-kernel-pci-pme-state-fields-contract.md](https://github.com/08822407d/MyOS2/blob/5c0d1e365d34/agent-workspace/lead/MYOS2-LEAD-002/308-kernel-pci-pme-state-fields-contract.md) | 5c0d1e365d34 / 246d9dfc0545 | 58667/422/0/0 · 29b10a062158 | C308.L422 |
| AD237 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md](https://github.com/08822407d/MyOS2/blob/5c0d1e365d34/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md) | 5c0d1e365d34 / 32db96860460 | 87918/898/0/0 · 5f09cb55c94c | AD237.L898 |
| K237 | [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-bridge-address-windows237-reviewed-pci-pme-state-fields238.md](https://github.com/08822407d/MyOS2/blob/5c0d1e365d34/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-bridge-address-windows237-reviewed-pci-pme-state-fields238.md) | 5c0d1e365d34 / bc6806ccb2ca | 13023/192/0/0 · 15eb526c5db1 | K237.L1-192 全件 |
| I237 | AD237 中唯一嵌入原件，字节偏移 3903，外层 L87–898 | 具名原字节 / 8969168b95fd | 84015/812/0/0 · 785b89570ade | I237.L812 |
| I238 | 本轮采纳的独审原件，待从实际 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md 唯一嵌入重新定位 | 具名原字节 / 9c528ffcb16c | 85415/823/0/0 · cbeff1b53562 | I238.L823 |
| FIRST238 | U238-first-record.json，EXEC-98 本人首登 | 具名原字节 / e77e19cc022f | 430310/15224/0/0 · 15009b4020b9 | FIRST238.L15214-15223 |

I238 的冻结逐字稿、独审交回和 X17 采纳摘要相合。未来 239 实派作者从实际新 lead 重新读取 309、AD238（含 I238 全件）及 K238。须测得外层首尾、原件唯一出现次数、零起字节偏移、原件与外层物理行换算及内签。设计阶段保留同次原稿身份；实际发表提交、AD238 与 K238 的 Blob 由后续真实 G04 填入。

238 六件各自署名与时间见 I238.L268–273。A、B 原签上海 20:55:15.059445 / 20:55:15.076539；首笔 20:58:40.191626；D 于 21:01:29.539906，T、E、M 依次为 21:10:11.145640、21:10:13.822113、21:10:16.576914。两图各 144/107/37/107，V04/V08/V10 各图 36/29/7/29。作者和独审 P6 各 19/19/0。

R237-01 见 I238.L75、77、767 与 D238.L8249。首退 R237-01-first-review.json 的 SHA 为 12b1d6bc11d9，三版共 45 个实际命中；旧稿 42 个明列中 32 个欠本版单行，全 45 中欠 35，12 个文件版本中欠 9。E237 的三处实际键按首行分隔符计为 L27、L28、L29。R237-02 见 I238.L79、81、85–91、768 与 D238.L8250，首退 R237-02-first-review.json 的 SHA 为 cc74f873e796。C307.L319 是 U236 原门索引、L320 是空行、L321 才有五个比较键；D236.L255–340 仅有 85 门 284 判据，U236 原根在 D236.L441–461。FIRST237.L5264 与 D237.L342 的旧指向以原文保留。D00-237 在 I238.L102 独立闭签、D00-238 在 L771 单签 EMPTY。旧 R236-01、D00-236 的闭签及 D00-235 空签亦见该两处和 I237.L87、89、759，I235.L683。既闭文档保持已闭。


## 给定寄存器与两条尺寸约束

限定传统 PCIe 能力 ID=0x10、题设起点 0x60，两个观测槽分别为基址加 0x04（Device Capabilities，u32）与加 0x08（Device Control，u16）。所有输入是已经解出的无符号整数。两个槽各有独立存在位，零为有效读数。q 是 1 至 4096 的正整数字节计数。源头 REG 只给支持字段掩码及控制字段的带名尺寸；把支持字段的 0–5 映到同一组字节是本合同的模型约定。编码 6、7 在所列固定表中无字节名，保留原码，缺字与无名分列原因。

图 A 对三处字段独立按掩码移位，0–5 取 128 × 2 的编码次方。图 B 对原整数按 8、32、4096 的商余数拆位，再查两张由各自六个命名常量构成的表。支持码另查约定表。用独立的码序关系和边界查表还原各布尔结论。枚举和布尔值保留本型，0、false 和 EQ 都是已消费结果。

| 边 | A 有序输入 → 终点 | B 有序输入 → 终点 | 结果型 | 条件及计算 |
| --- | --- | --- | --- | --- |
| E01 | sraw → s | cap32 → supported_code | u3 | S 有字，S & 7。 |
| E02 | s → sb | supported_code → supported_bytes | uint | s 在 0–5，取对应字节。 |
| E03 | craw → p | control16 → payload_code | u3 | C 有字，(C & 0x00e0) >> 5。 |
| E04 | p → pb | payload_code → payload_bytes | uint | p 在 0–5，按配置负载表。 |
| E05 | craw → r | control16 → request_code | u3 | C 有字，(C & 0x7000) >> 12。 |
| E06 | r → rb | request_code → request_bytes | uint | r 在 0–5，按读请求表。 |
| E07 | sb,pb → ok | supported_bytes,payload_bytes → setting_supported | bool | 两字节值齐备，pb ≤ sb。 |
| E08 | q,pb → fp | query_bytes,payload_bytes → fits_payload | bool | pb 已知，q ≤ pb。 |
| E09 | q,rb → fr | query_bytes,request_bytes → fits_request | bool | rb 已知，q ≤ rb。 |
| E10 | pb,rb → rel | payload_bytes,request_bytes → size_order | enum | 两者齐备，比较 pb 对 rb，LT/EQ/GT。 |
| E11 | ok,fp → usable | setting_supported,fits_payload → supported_fit | bool | 两个布尔值齐备，ok 且 fp。 |
| E12 | fp,fr → cls | fits_payload,fits_request → fit_pair | enum | 两个布尔值齐备，按真假得到 BOTH/P_ONLY/R_ONLY/NEITHER。 |

A 的 sraw/craw 对应 B 的 cap32/control16，q 对应 query_bytes。每格分别写本图的案号、边号、有序候选坐标、实际消费坐标、守卫、输出原型和值、缺席原因、取数次数。合流边在 DOT 的主箭头使用表中第一个输入到终点，并以有序属性逐个列齐所有输入节点及其键；候选集、实际证据和结构箭头各自可回查。具备条件取一次，缺先决取零次。q 是纯题值；查询分类不会约束设备实际发包、读事务或吞吐。

| 案 | S 原字 / C 原字 | q B | s/p/r 码 | sb/pb/rb 字节 | ok/fp/fr | rel/usable/cls | 本图四数 |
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

T/F 为布尔值，∅ 表示该终点没有已知值。原码 6、7 的终点保留数字。每图四数依次为总格、消费格、跳过格、取数次数。V03、V06、V11 为三个指定样本，各图逐格列真实输入与终点。V06 体现配置可以高于能力且查询仍落在配置上限内；V11 体现未命名负载不妨碍读请求给出 false。V08 的非目标位须从两份原字独立消去。

| 原始格集合 | E01 | E02 | E03 | E04 | E05 | E06 | E07 | E08 | E09 | E10 | E11 | E12 | 本图四数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 12 案各图实取消费次数 | 10 | 8 | 10 | 8 | 10 | 8 | 6 | 8 | 8 | 7 | 6 | 7 | 144/96/48/96 |
| 三案各图实取消费次数 | 2 | 1 | 3 | 2 | 3 | 3 | 1 | 2 | 3 | 2 | 1 | 2 | 36/25/11/25 |


## 定义内证据与选题查重

设计原件的技术 P6 为 0/0/0。正式 E239 计划 19 个定义内 P2 槽，逐个从固定 time 原件重取缩进、内容和行尾，列定义、命题、固定链接、后签消费和 P6 逐条裁定。前 18 槽各是单行宏，Q19 在 struct pci_dev（别名 pci_dev_s，DEV.L500–709）定义内，载明缓存位域形状。DEV.L1482–1485 四行均带原行注释符，各自只作接口拼写来源。

| 源码（逻辑路径） | time a039d9803ade Blob/SHA | direct master 265f8a5a04cd Blob/SHA | historical master e8e60cd19540 Blob/SHA | B/LF/CR/TAB |
| --- | --- | --- | --- | --- |
| REG · mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d / 2b63a298f700 | c94ea649681d / 2b63a298f700 | c94ea649681d / 2b63a298f700 | 61841/1136/0/2973 |
| DEV · mykernel/include/linux/device/pci.h | ea7f708f9879 / 775cc51862f7 | ea7f708f9879 / 775cc51862f7 | ea7f708f9879 / 775cc51862f7 | 105777/2815/0/5672 |
| 槽 | 完整定义 | 固定原窗 | B/LF/CR/TAB · SHA | 本题用途 |
| --- | --- | --- | --- | --- |
| Q01 | PCI_CAP_ID_EXP | [REG.L225](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L225) | 49/1/0/4 · 95506c036354 | 传统 PCIe 能力标识 |
| Q02 | PCI_EXP_DEVCAP | [REG.L487](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L487) | 56/1/0/4 · 70886ad0fea8 | 能力偏移 |
| Q03 | PCI_EXP_DEVCAP_PAYLOAD | [REG.L488](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L488) | 67/1/0/2 · fa7c333e08fc | 支持的三位编码 |
| Q04 | PCI_EXP_DEVCTL | [REG.L500](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L500) | 51/1/0/4 · 2557c863e66f | 控制偏移 |
| Q05 | PCI_EXP_DEVCTL_PAYLOAD | [REG.L506](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L506) | 63/1/0/3 · debcb79dfa2a | 配置负载掩码 |
| Q06 | PCI_EXP_DEVCTL_PAYLOAD_128B | [REG.L507](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L507) | 61/1/0/1 · 6f2869ed766e | 配置负载字节映射 |
| Q07 | PCI_EXP_DEVCTL_PAYLOAD_256B | [REG.L508](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L508) | 61/1/0/1 · 14529c473e9c | 配置负载字节映射 |
| Q08 | PCI_EXP_DEVCTL_PAYLOAD_512B | [REG.L509](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L509) | 61/1/0/1 · b4f00b6197cf | 配置负载字节映射 |
| Q09 | PCI_EXP_DEVCTL_PAYLOAD_1024B | [REG.L510](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L510) | 63/1/0/1 · 4f3aba1bbc26 | 配置负载字节映射 |
| Q10 | PCI_EXP_DEVCTL_PAYLOAD_2048B | [REG.L511](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L511) | 63/1/0/1 · dd4b86a3591f | 配置负载字节映射 |
| Q11 | PCI_EXP_DEVCTL_PAYLOAD_4096B | [REG.L512](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L512) | 63/1/0/1 · 1ba30de38d2a | 配置负载字节映射 |
| Q12 | PCI_EXP_DEVCTL_READRQ | [REG.L517](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L517) | 67/1/0/3 · 8e60aabdc57a | 读请求掩码 |
| Q13 | PCI_EXP_DEVCTL_READRQ_128B | [REG.L518](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L518) | 61/1/0/1 · 36e8fbf700ee | 读请求字节映射 |
| Q14 | PCI_EXP_DEVCTL_READRQ_256B | [REG.L519](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L519) | 61/1/0/1 · f60ef3058fa6 | 读请求字节映射 |
| Q15 | PCI_EXP_DEVCTL_READRQ_512B | [REG.L520](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L520) | 61/1/0/1 · a312a40cc374 | 读请求字节映射 |
| Q16 | PCI_EXP_DEVCTL_READRQ_1024B | [REG.L521](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L521) | 62/1/0/1 · 57860a6f51b1 | 读请求字节映射 |
| Q17 | PCI_EXP_DEVCTL_READRQ_2048B | [REG.L522](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L522) | 62/1/0/1 · 48333a29cb0e | 读请求字节映射 |
| Q18 | PCI_EXP_DEVCTL_READRQ_4096B | [REG.L523](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L523) | 62/1/0/1 · 993a7d777d08 | 读请求字节映射 |
| Q19 | pci_dev / pci_dev_s | [DEV.L529](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L529) | 60/1/0/8 · 6289f84c54b5 | 软件缓存成员 pcie_mpss 三位，赋值另证 |

在 5c0d1e365d34 主线 954 个叶文件和 4d0667cc35aa 本工单成果 1588 个叶文件中，按下表八个完整词逐一检索，均为零；另搜 Max_Read_Request_Size、Max_Payload_Size、read request size、maximum payload size、max payload size、MRRS（忽略大小写），两处亦为零。217 基本头、222 功能坐标、232 根回调、234 扩展能力头、235 链路宽速、236 BAR/ROM、237 桥窗、238 PM 字均不含本题三种尺寸的两层比较。

| 完整词 | 三版各自的实际单行 | 每版命中 | 源码角色及含尾行 SHA |
| --- | --- | --- | --- |
| PCI_EXP_DEVCAP_PAYLOAD | REG@a039d9803ade.L488 / REG@265f8a5a04cd.L488 / REG@e8e60cd19540.L488 | 1/1/1 | 命名掩码定义 · fa7c333e08fc |
| PCI_EXP_DEVCTL_PAYLOAD | REG@a039d9803ade.L506 / REG@265f8a5a04cd.L506 / REG@e8e60cd19540.L506 | 1/1/1 | 命名掩码定义 · debcb79dfa2a |
| PCI_EXP_DEVCTL_READRQ | REG@a039d9803ade.L517 / REG@265f8a5a04cd.L517 / REG@e8e60cd19540.L517 | 1/1/1 | 命名掩码定义 · 8e60aabdc57a |
| pcie_mpss | DEV@a039d9803ade.L529 / DEV@265f8a5a04cd.L529 / DEV@e8e60cd19540.L529 | 1/1/1 | 设备结构体位域 · 6289f84c54b5 |
| pcie_get_readrq | DEV@a039d9803ade.L1482 / DEV@265f8a5a04cd.L1482 / DEV@e8e60cd19540.L1482 | 1/1/1 | 原行注释接口 · 88dba59deac2 |
| pcie_set_readrq | DEV@a039d9803ade.L1483 / DEV@265f8a5a04cd.L1483 / DEV@e8e60cd19540.L1483 | 1/1/1 | 原行注释接口 · 4e2c8127bfde |
| pcie_get_mps | DEV@a039d9803ade.L1484 / DEV@265f8a5a04cd.L1484 / DEV@e8e60cd19540.L1484 | 1/1/1 | 原行注释接口 · 54b0f648a4c4 |
| pcie_set_mps | DEV@a039d9803ade.L1485 / DEV@265f8a5a04cd.L1485 / DEV@e8e60cd19540.L1485 | 1/1/1 | 原行注释接口 · dfab836a46a1 |

每个未来消费件给其实际使用的各版原路径、固定提交/Blob、确切行、含尾指标及用途。搜索单行、定义引文、声明与注释按各自角色核实，导航宽窗另记。同一原窗可合并用途。REG 和 DEV 的原件见上表。


## 219 个原签和 88 项待证的直接索引

以 I238.L551–769 为当前 219 个限定 ID 的六列原签，原窗 31888/219/0/0 · 0d1ffac59cab，具名末签 I238.L823。同次 AD238 发表后，用唯一嵌入偏移把每个原行映到实际外层。I238 第 i 行（551≤i≤768）的第 1 列是 ID，第 2 列是本次签词，第 3 列为前类，第 4 列给原签，第 5 列为 D238 原位，第 6 列给原证。前 218 行分别与 I237 第 i−6 行、AD237 第 i+80 行、D238 第 i+7280 行逐 ID 重合；新门在 I238.L769、FIRST238.L10、D238.L8252–8272。129 项维持已闭、2 项本次签闭、87 项维持技术待证、1 项新增技术待证。D00 原笔保持各自成员及签时。

下表 ORIGIN 以 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 为公共路径前缀，每一行指向本任务最初发表的文件。最后一列从 D238 当前实发副本逐键还原历史签名，保留存在的字段而逐一对照原键、物理窗、原序、原类型和值。前 64 件的 450 个早期签字段、90 个明确头字段和 65 个末签键见 D238.L8138–8201。D238 自身另核 10 个实名头键及 L8273 的 8 个末签键。

| 原件别名 | 初发提交 / Blob / 全文 SHA | ORIGIN 相对路径 | 签字段直接入口 |
| --- | --- | --- | --- |
| OD174 | b1399c949365 / c81b9a45724b / 398b6196d06c | kernel-packed-bcd-174/deferred-findings.yaml | D238.L8138 |
| OD175 | 3221fd6694e9 / a66a6c581707 / 5ecce74e398f | kernel-rtc-calendar-fields-175/deferred-findings.yaml | D238.L8139 |
| OD176 | bebc77514916 / 77c1375c5c4a / 28dcd06f772c | kernel-wide-product-scaling-176/deferred-findings.yaml | D238.L8140 |
| OD177 | b96fa017a84c / 49c4f06742a6 / f79eb0bea32a | kernel-integer-rounding-177/deferred-findings.yaml | D238.L8141 |
| OD178 | 44222d7c168a / c55110b0bba0 / e3422e41eb11 | kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | D238.L8142 |
| OD179 | 6ffe327fdab7 / 0366cee79d7c / 1aa7483a310e | kernel-uuid-guid-field-layout-179/deferred-findings.yaml | D238.L8143 |
| OD180 | 341c0ed276d6 / 441fb44a45b7 / f493b3e6e9e5 | kernel-elf-info-fields-180/deferred-findings.yaml | D238.L8144 |
| OD181 | f604678d9ef1 / 3dc3a8a1770b / aa103613d1de | kernel-device-number-fields-181/deferred-findings.yaml | D238.L8145 |
| OD182 | 792c5000c8c5 / e4507e5d6c53 / cc9d65f15dd7 | kernel-pci-class-dispatch-182/deferred-findings.yaml | D238.L8146 |
| OD183 | e6afac9fce0a / e9a32ec83af6 / f90cf6343285 | kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | D238.L8147 |
| OD184 | 2c5f2b3a0c4c / 54639bb4ce70 / ecb6348da76a | kernel-tty-positioned-output-184/deferred-findings.yaml | D238.L8148 |
| OD185 | 3e453ef865ee / b0868cf01fcd / ac18921c7d91 | kernel-errno-name-lookup-185/deferred-findings.yaml | D238.L8149 |
| OD186 | a920ec4d1014 / 56094b21993c / f10fc78cfaee | kernel-bitmap-complement-186/deferred-findings.yaml | D238.L8150 |
| OD187 | c7ec472fb901 / 9e1ff679245e / ccc0bdf06a36 | kernel-fat-alias-checksum-187/deferred-findings.yaml | D238.L8151 |
| OD188 | 40460128d004 / a7234c53395b / 40c213b784e2 | kernel-ata-identify-capacity-188/deferred-findings.yaml | D238.L8152 |
| OD189 | e8a607809191 / cbf9e9cb4833 / 9a332a0f31e3 | kernel-ata-disk-naming-189/deferred-findings.yaml | D238.L8153 |
| OD190 | 06c13a4e7176 / d96df92b3c61 / 4c0e6b702b99 | kernel-ata-sector-geometry-190/deferred-findings.yaml | D238.L8154 |
| OD191 | bca848e9ff22 / d4d815625f1d / e15fc8599a69 | kernel-ata-multiple-count-191/deferred-findings.yaml | D238.L8155 |
| OD192 | 5d728b2a17cd / 58841c9fb573 / b01ced01cebc | kernel-ata-taskfile-address-192/deferred-findings.yaml | D238.L8156 |
| OD193 | 6d5a42f56122 / f88a0a4333ba / 63c4238d7a8d | kernel-ata-flush-capability-193/deferred-findings.yaml | D238.L8157 |
| OD194 | 1c334a46913b / f7244bcd63b3 / e1bf4828b866 | kernel-ata-protocol-classification-194/deferred-findings.yaml | D238.L8158 |
| OD195 | 5609a30d6b6b / cf9118a9a75f / 920039973601 | kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | D238.L8159 |
| OD196 | c1f4a50dcee0 / 6a73a3eb70f8 / b2bebf2b1a83 | kernel-ata-sata-feature-validity-196/deferred-findings.yaml | D238.L8160 |
| OD197 | cc6afad68774 / 76c29ce79ada / 0a54c8e9ff91 | kernel-ata-sct-capabilities-197/deferred-findings.yaml | D238.L8161 |
| OD198 | b726e21576be / 2e987252e037 / fea5f53d413e | kernel-ata-status-returns-198/deferred-findings.yaml | D238.L8162 |
| OD199 | e0e958f2f59d / 7ec8b1f35322 / 638b82133d74 | kernel-ata-cache-settings-199/deferred-findings.yaml | D238.L8163 |
| OD200 | 1e3cea1b4afd / beebd5fe6c80 / 6668aecdfb02 | kernel-byte-case-mapping-200/deferred-findings.yaml | D238.L8164 |
| OD201 | 98129d5da5ed / 3275c3664b30 / 54578677248f | kernel-count-page-orders-201/deferred-findings.yaml | D238.L8165 |
| OD202 | 477102a8ac40 / 92c677039d6b / 2c80d3477f0d | kernel-cpu-identity-fields-202/deferred-findings.yaml | D238.L8166 |
| OD203 | a057d8d960e4 / c5be26050255 / 24636fd04f4a | kernel-cpu-cache-geometry-203/deferred-findings.yaml | D238.L8167 |
| OD204 | 37f4f7283f87 / 0c80e8b70623 / 0ac02c128bf1 | kernel-cpu-capability-words-204/deferred-findings.yaml | D238.L8168 |
| OD205 | 8a36a195b4bd / 5c86e7df9055 / 617f39ab4f3c | kernel-dentry-type-state-205/deferred-findings.yaml | D238.L8169 |
| OD206 | f0a53e9be8cc / 82d096df3a93 / 18777c307309 | kernel-fs-type-registry-206/deferred-findings.yaml | D238.L8170 |
| OD207 | b95a7b943914 / 52d13a9cc2a1 / 1e38ed4e0226 | kernel-superblock-statfs-207/deferred-findings.yaml | D238.L8171 |
| OD208 | 00c3e397cfe8 / b57b7087955b / dda1739f0f24 | kernel-tmpfs-inode-creation-208/deferred-findings.yaml | D238.L8172 |
| OD209 | c1aa06f3db5c / 688599f4a9fc / 8272de7c57d6 | kernel-dcache-directory-cursor-209/deferred-findings.yaml | D238.L8173 |
| OD210 | 70ec23a6e021 / e92eca9bbbae / 88d0507a6ab3 | kernel-mount-tree-pathwalk-210/deferred-findings.yaml | D238.L8174 |
| OD211 | 65bdd0f9361d / d9c39d4bd39f / 7614e8786fd1 | kernel-devtmpfs-mount-context-211/deferred-findings.yaml | D238.L8175 |
| OD212 | 3c125777367a / 929aa725b8da / 94b0e5417ead | kernel-block-device-inode-lookup-212/deferred-findings.yaml | D238.L8176 |
| OD213 | ec37b2660cd3 / 9353dd80a875 / f3fd0791c6dc | kernel-cdev-range-map-213/deferred-findings.yaml | D238.L8177 |
| OD214 | ab5082b86f47 / 44c196272970 / 11a17f1313d4 | kernel-hlist-membership-214/deferred-findings.yaml | D238.L8178 |
| D215 | db74f81d30f9 / a7db623e07f0 / 57a495c5ff25 | kernel-block-capacity-views-215/deferred-findings.yaml | D238.L8179 |
| D216 | d4b4805b5cd6 / cbb2c3667c7d / 72272935a77f | kernel-list-range-dequeue-216/deferred-findings.yaml | D238.L8180 |
| D217 | aac6ed240413 / 522770f17858 / c3314f23ade2 | kernel-pci-header-fields-217/deferred-findings.yaml | D238.L8181 |
| D218 | de0a3519c60a / 34dcb3a025d1 / 97c844b52a87 | kernel-fat-mode-attrs-218/deferred-findings.yaml | D238.L8182 |
| D219 | 10f03c00a907 / 299336a5d1dc / 5a34a8435425 | kernel-uid-gid-projections-219/deferred-findings.yaml | D238.L8183 |
| D220 | b66fb134d84a / 43586e51f037 / 94222f59b7f4 | kernel-nice-priority-scales-220/deferred-findings.yaml | D238.L8184 |
| D221 | 9810123f7254 / 1e92fd7efea2 / d35909090da6 | kernel-folio-extent-geometry-221/deferred-findings.yaml | D238.L8185 |
| D222 | bff88e261b48 / 6162a2c185ce / 0bf61f3694bb | kernel-pci-function-coordinates-222/deferred-findings.yaml | D238.L8186 |
| D223 | f87b6085b1a0 / 62bc7bbd29f8 / 2ccea048c790 | kernel-pending-signal-selection-223/deferred-findings.yaml | D238.L8187 |
| D224 | 1031eea0aeac / 03eb91bfa6d5 / 1610699ef7b1 | kernel-fat-first-cluster-fields-224/deferred-findings.yaml | D238.L8188 |
| D225 | edd14796a535 / 44f958b07364 / b84050d1fb73 | kernel-signal-mask-word-edits-225/deferred-findings.yaml | D238.L8189 |
| D226 | 24f58445072b / bd9fe22ce6c9 / 49286b5fe879 | kernel-workqueue-idle-threshold-226/deferred-findings.yaml | D238.L8190 |
| D227 | 4e2486c25b41 / aea4ec745128 / c9e509f884dc | kernel-e820-map-labels-227/deferred-findings.yaml | D238.L8191 |
| D228 | 653a77340578 / 3dd9c3427c38 / f63fa756cd49 | kernel-clocksource-conversion-span-228/deferred-findings.yaml | D238.L8192 |
| D229 | bbab61ed8fc5 / fd3b4d568a2e / 5da6ab1ea563 | kernel-ktime-order-predicates-229/deferred-findings.yaml | D238.L8193 |
| D230 | a17d072bca0f / 459cf9b5ac2b / 46d728d0b888 | kernel-fat-entry-cursor-230/deferred-findings.yaml | D238.L8194 |
| D231 | 93e971b89b89 / 9fb8afaa2820 / 8d2acea289e4 | kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml | D238.L8195 |
| D232 | 96d61c257a5b / 850cb82bdc8b / 239a9e9833bb | kernel-pci-root-ops-routing-232/deferred-findings.yaml | D238.L8196 |
| D233 | 1887885a9b4a / 907ed5d9a69c / 1cfc0387a14b | kernel-ata-queue-depth-tags-233/deferred-findings.yaml | D238.L8197 |
| D234 | 18df5fdb3297 / b7e19df11492 / e8a6b775ae1d | kernel-pcie-extended-capability-headers-234/deferred-findings.yaml | D238.L8198 |
| D235 | 86f1323a969d / 6b8123553def / 3de898fd7ce3 | kernel-pcie-link-speed-width-235/deferred-findings.yaml | D238.L8199 |
| D236 | 360b02f915bb / 4ec1186c6baf / 639257b28dd8 | kernel-pci-bar-slot-layout-236/deferred-findings.yaml | D238.L8200 |
| D237 | e355cab05900 / c0d0467dc143 / 59620916def3 | kernel-pci-bridge-address-windows-237/deferred-findings.yaml | D238.L8201 |
| D238 | 4d0667cc35aa / e52b0c25856c / 0efae57de1e3 | kernel-pci-pme-state-fields-238/deferred-findings.yaml | D238.L8273 |

每门的“原根”是前表初发件的 JSON 指针和实际物理窗。“字段索引”是 D238 逐门记录，内含 original、fields 和 comparison_criteria。fields 逐键给原指针、类型、含尾原窗及有类型值摘要，在对应初发件取原值；比较只使用下表所列该门原键，按原序实核。最后一行采用 D238 自身原根，由紧随的逐字段表直接取值。按原序 UTF-8 紧凑 JSON 算值摘要，行尾另核。总计 65 件、88 门、1148 个根直属字段（751 字符串、71 映射、204 布尔、94 数组、28 整数）、299 个原判据。

| 限定 ID | 初发指针 · 物理窗 | 字段数 / 有类型根 SHA | 比较判据（原键序） | 字段索引 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | /evidence_boundaries/0 · OD174.L51-67 | 10 / 8f7f3b7c4389 | premises, unknown, reopen_when | D238.L8050 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | /evidence_boundaries/1 · OD174.L68-82 | 10 / dd82110248ee | premises, unknown, reopen_when | D238.L8051 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | /evidence_boundaries/0 · OD175.L527-546 | 11 / f61fb0ce4690 | premises, unknown, reopen_when | D238.L8052 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | /evidence_boundaries/1 · OD175.L547-562 | 10 / 47066cde47cb | premises, unknown, reopen_when | D238.L8053 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | /evidence_boundaries/0 · OD176.L474-493 | 10 / 54a253f60c28 | premises, unknown, reopen_when | D238.L8054 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | /evidence_boundaries/1 · OD176.L494-508 | 10 / 8df9cbf6797d | premises, unknown, reopen_when | D238.L8055 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | /evidence_boundaries/0 · OD177.L841-875 | 11 / 8ca506a36211 | premises, unknown, reopen_when | D238.L8056 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | /evidence_boundaries/1 · OD177.L876-898 | 11 / 9171b2985fd6 | premises, unknown, reopen_when | D238.L8057 |
| MyOS2:178:U178-01 | /evidence_boundaries/0 · OD178.L472-506 | 12 / 2bd643613bef | premises, unknown, reopen_when | D238.L8058 |
| MyOS2:178:U178-02 | /evidence_boundaries/1 · OD178.L507-540 | 12 / 116441e01f78 | premises, unknown, reopen_when | D238.L8059 |
| MyOS2:178:U178-03 | /evidence_boundaries/2 · OD178.L541-569 | 12 / e72d0750ef4d | premises, unknown, reopen_when | D238.L8060 |
| MyOS2:178:U178-04 | /evidence_boundaries/3 · OD178.L570-602 | 12 / bfa745a2b46e | premises, unknown, reopen_when | D238.L8061 |
| MyOS2:179:U179-01 | /current_evidence_boundaries/0 · OD179.L733-773 | 11 / 4a7a30f5305e | premises, unknown, reopen_when | D238.L8062 |
| MyOS2:179:U179-02 | /current_evidence_boundaries/1 · OD179.L774-814 | 11 / 39b9bd87383a | premises, unknown, reopen_when | D238.L8063 |
| MyOS2:180:U180-01 | /new_technical_items/0 · OD180.L507-545 | 11 / 995ce3ec923b | premises, unknown, reopen_when | D238.L8064 |
| MyOS2:180:U180-02 | /new_technical_items/1 · OD180.L546-568 | 11 / e924ed2b54f8 | premises, unknown, reopen_when | D238.L8065 |
| MyOS2:181:U181-01 | /new_technical_gaps/0 · OD181.L799-853 | 12 / 9c8e65a25001 | premises, unknown, reopen_when | D238.L8066 |
| MyOS2:181:U181-02 | /new_technical_gaps/1 · OD181.L854-904 | 11 / c7e1dbd6eae1 | premises, unknown, reopen_when | D238.L8067 |
| MyOS2:182:U182-01 | /new_technical_gaps/0 · OD182.L777-793 | 11 / f9f47b6a7550 | premises, unknown, reopen_when | D238.L8068 |
| MyOS2:182:U182-02 | /new_technical_gaps/1 · OD182.L794-809 | 11 / 3d3788020dbc | premises, unknown, reopen_when | D238.L8069 |
| MyOS2:183:U183-01 | /new_technical_gaps/0 · OD183.L736-754 | 11 / 0afb35d5afb4 | premises, unknown, reopen_when | D238.L8070 |
| MyOS2:183:U183-02 | /new_technical_gaps/1 · OD183.L755-770 | 11 / ca4b72d80ce2 | premises, unknown, reopen_when | D238.L8071 |
| MyOS2:184:U184-01 | /new_technical_gaps/0 · OD184.L1088-1098 | 11 / 8606b5863a0a | premises, unknown, reopen_when | D238.L8072 |
| MyOS2:184:U184-02 | /new_technical_gaps/1 · OD184.L1099-1109 | 11 / 722b5a6623c7 | premises, unknown, reopen_when | D238.L8073 |
| MyOS2:184:U184-03 | /new_technical_gaps/2 · OD184.L1110-1120 | 11 / f149f8e51306 | premises, unknown, reopen_when | D238.L8074 |
| MyOS2:185:U185-01 | /new_technical_gaps/0 · OD185.L1869-1892 | 11 / bb24931b2e8d | premises, unknown, reopen_when | D238.L8075 |
| MyOS2:185:U185-02 | /new_technical_gaps/1 · OD185.L1893-1908 | 11 / 1d3bf9bb6518 | premises, unknown, reopen_when | D238.L8076 |
| MyOS2:186:U186-01 | /new_technical_gaps/0 · OD186.L3733-3748 | 11 / 59eb2c2532dc | premises, unknown, reopen_when | D238.L8077 |
| MyOS2:186:U186-02 | /new_technical_gaps/1 · OD186.L3749-3764 | 11 / e186bf0abdf6 | premises, unknown, reopen_when | D238.L8078 |
| MyOS2:186:U186-03 | /new_technical_gaps/2 · OD186.L3765-3781 | 11 / 4616ba43d896 | premises, unknown, reopen_when | D238.L8079 |
| MyOS2:187:U187-01 | /new_technical_gaps/0 · OD187.L908-923 | 11 / b663144fe8c9 | premises, unknown, reopen_when | D238.L8080 |
| MyOS2:187:U187-02 | /new_technical_gaps/1 · OD187.L924-939 | 11 / 35096968716b | premises, unknown, reopen_when | D238.L8081 |
| MyOS2:188:U188-01 | /new_technical_gaps/0 · OD188.L930-940 | 11 / 38f414ec9979 | premises, unknown, reopen_when | D238.L8082 |
| MyOS2:188:U188-02 | /new_technical_gaps/1 · OD188.L941-951 | 11 / d2ef394cb780 | premises, unknown, reopen_when | D238.L8083 |
| MyOS2:189:U189-01 | /new_technical_gaps/0 · OD189.L2126-2160 | 11 / 637a16f5c419 | premises, unknown, reopen_when | D238.L8084 |
| MyOS2:189:U189-02 | /new_technical_gaps/1 · OD189.L2161-2189 | 11 / 5f438cc55ea1 | premises, unknown, reopen_when | D238.L8085 |
| MyOS2:190:U190-01 | /new_technical_gaps/0 · OD190.L913-928 | 11 / b8d34f9f2787 | premises, unknown, reopen_when | D238.L8086 |
| MyOS2:190:U190-02 | /new_technical_gaps/1 · OD190.L929-943 | 11 / 140f472a0385 | premises, unknown, reopen_when | D238.L8087 |
| MyOS2:191:U191-01 | /new_technical_gaps/0 · OD191.L1920-1936 | 11 / bb9c87e3c93e | premises, unknown, reopen_when | D238.L8088 |
| MyOS2:191:U191-02 | /new_technical_gaps/1 · OD191.L1937-1951 | 11 / 5e438a401f48 | premises, unknown, reopen_when | D238.L8089 |
| MyOS2:192:U192-01 | /new_technical_gaps/0 · OD192.L3353-3399 | 11 / 27fa5756e9f5 | premises, unknown, reopen_when | D238.L8090 |
| MyOS2:192:U192-02 | /new_technical_gaps/1 · OD192.L3400-3434 | 11 / a6d53dc8e1b7 | premises, unknown, reopen_when | D238.L8091 |
| MyOS2:193:U193-01 | /new_technical_gaps/0 · OD193.L266 | 11 / 7706402024c7 | premises, unknown, reopen_when | D238.L8092 |
| MyOS2:194:U194-01 | /new_technical_gaps/0 · OD194.L315 | 11 / 490b3f3690c5 | premises, unknown, reopen_when | D238.L8093 |
| MyOS2:195:U195-01 | /new_technical_gaps/0 · OD195.L233 | 11 / a0cc8aa31ed4 | premises, unknown, reopen_when | D238.L8094 |
| MyOS2:196:U196-01 | /new_technical_gaps/0 · OD196.L175 | 11 / aedf8ebdd52e | premises, unknown, reopen_when | D238.L8095 |
| MyOS2:197:U197-01 | /new_technical_gaps/0 · OD197.L252 | 12 / e8ee4ff11fdf | premises, unknown, reopen_when | D238.L8096 |
| MyOS2:198:U198-01 | /new_technical_gaps/0 · OD198.L418 | 14 / 2513944c48ee | premises, premises_source, unknown, reopen_when, reopen_source | D238.L8097 |
| MyOS2:199:U199-01 | /new_technical_gaps/0 · OD199.L170 | 13 / 343279a3e580 | source_scope, premises, unknown, reopen_source, reopen_when | D238.L8098 |
| MyOS2:200:U200-01 | /new_technical_gaps/0 · OD200.L166 | 9 / 8b256f7bd3bd | source_scope, reopen_when | D238.L8099 |
| MyOS2:201:U201-01 | /new_technical_gaps/0 · OD201.L174 | 10 / 14e2fa89b303 | reopen_when | D238.L8100 |
| MyOS2:202:U202-01 | /new_technical_gaps/0 · OD202.L148 | 9 / 29f61b4e34aa | evidence_needed, reopen_when | D238.L8101 |
| MyOS2:203:U203-01 | /new_technical_gaps/0 · OD203.L152 | 11 / 0bbd90029865 | authorization_needed, evidence_needed, reopen_when | D238.L8102 |
| MyOS2:204:U204-01 | /new_technical_gaps/0 · OD204.L158 | 12 / 1a4c5948d3ad | authorization_needed, evidence_needed, reopen_when, scope_origin | D238.L8103 |
| MyOS2:205:U205-01 | /new_technical_gaps/0 · OD205.L167 | 12 / 61720fa0d28d | authorization_needed, evidence_needed, reopen_when, retain_U204_independent_condition | D238.L8104 |
| MyOS2:206:U206-01 | /new_technical_gaps/0 · OD206.L683 | 12 / c32441ab899a | authorization_needed, evidence_needed, reopen_when | D238.L8105 |
| MyOS2:207:U207-01 | /new_technical_gaps/0 · OD207.L1209-1328 | 10 / 6845e27c2a60 | authorization_needed, evidence_needed, reopen_when | D238.L8106 |
| MyOS2:208:U208-01 | /history_records/129 · OD208.L5841 | 10 / d33f818b71f6 | reopen_when, authorization_needed, evidence_needed | D238.L8107 |
| MyOS2:209:U209-01 | /new_technical_gaps/0 · OD209.L1210 | 9 / f1b39a7eff9f | reopen_when, evidence_needed | D238.L8108 |
| MyOS2:210:U210-01 | /new_technical_gaps/0 · OD210.L187 | 10 / 004ea9dcd936 | authorization_needed, reopen_when, evidence_needed | D238.L8109 |
| MyOS2:211:U211-01 | /new_technical_gap · OD211.L201 | 10 / 8c43b93fa768 | authorization_needed, reopen_when | D238.L8110 |
| MyOS2:212:U212-01 | /new_technical_gap · OD212.L505 | 11 / fa51fb59e969 | authorization_needed, reopen_when, evidence | D238.L8111 |
| MyOS2:213:U213-01 | /new_technical_gap · OD213.L1976 | 10 / db310495dc9a | authorization_needed, reopen_when, evidence_needed | D238.L8112 |
| MyOS2:214:U214-01 | /new_technical_gap/gates · OD214.L3200 | 10 / 79308c4196e0 | authorization_needed, evidence_needed, reopen_when | D238.L8113 |
| MyOS2:215:U215-01 | /new_technical_gap/gate · D215.L4917 | 10 / b66822d9a2f5 | authorization_needed, evidence_needed, reopen_when, scope | D238.L8114 |
| MyOS2:216:U216-01 | /new_technical_gap · D216.L3735 | 11 / 7b4d3df48b24 | scope, authorization_needed, evidence_needed, reopen_when | D238.L8115 |
| MyOS2:217:U217-01 | /new_technical_gap · D217.L117 | 14 / 60fb208fa4f6 | scope, authorization_needed, evidence_needed, reopen_when | D238.L8116 |
| MyOS2:218:U218-01 | /new_technical_gap · D218.L461 | 15 / a4b5f1e9db81 | scope, authorization_needed, evidence_needed, reopen_when | D238.L8117 |
| MyOS2:219:U219-01 | /new_technical_gap · D219.L469 | 15 / 867cf2a232e8 | scope, authorization_needed, evidence_needed, reopen_when | D238.L8118 |
| MyOS2:220:U220-01 | /new_technical_gap · D220.L118 | 15 / a315c367aeaf | scope, authorization_needed, evidence_needed, reopen_when | D238.L8119 |
| MyOS2:221:U221-01 | /new_technical_gap · D221.L302 | 20 / 6f925db0a783 | scope, authorization_needed, evidence_needed, reopen_when | D238.L8120 |
| MyOS2:222:U222-01 | /new_technical_gap · D222.L367 | 20 / a6084042f26a | scope, authorization_needed, evidence_needed, reopen_when | D238.L8121 |
| MyOS2:223:U223-01 | /new_technical_gap · D223.L395 | 22 / 05a2b4941f9f | scope, authorization_needed, evidence_needed, reopen_when | D238.L8122 |
| MyOS2:224:U224-01 | /new_technical_gap · D224.L416 | 22 / 73074900d600 | scope, authorization_needed, evidence_needed, reopen_when | D238.L8123 |
| MyOS2:225:U225-01 | /new_technical_gap · D225.L40 | 22 / 1084b4edd2c7 | scope, authorization_needed, evidence_needed, reopen_when | D238.L8124 |
| MyOS2:226:U226-01 | /new_technical_gap · D226.L43 | 22 / 211c5fea6056 | scope, authorization_needed, evidence_needed, reopen_when | D238.L8125 |
| MyOS2:227:U227-01 | /new_technical_gap · D227.L41 | 20 / 9251654122be | scope, authorization_needed, evidence_needed, reopen_when | D238.L8126 |
| MyOS2:228:U228-01 | /new_technical_gap · D228.L43 | 20 / 03c696df0804 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8127 |
| MyOS2:229:U229-01 | /new_technical_gap · D229.L44 | 20 / b09ec91bb14f | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8128 |
| MyOS2:230:U230-01 | /new_technical_gap · D230.L43 | 20 / 0055965cf4e1 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8129 |
| MyOS2:231:U231-01 | /new_technical_gap · D231.L44 | 20 / 2e93a17c455e | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8130 |
| MyOS2:232:U232-01 | /new_technical_gap · D232.L39 | 20 / b5d39ecf57b4 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8131 |
| MyOS2:233:U233-01 | /new_technical_gap · D233.L460-480 | 20 / 940ec51ef5c9 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8132 |
| MyOS2:234:U234-01 | /new_technical_gap · D234.L455-475 | 20 / ec1c9aa3eefe | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8133 |
| MyOS2:235:U235-01 | /new_technical_gap · D235.L465-485 | 20 / 5d4196bf0a55 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8134 |
| MyOS2:236:U236-01 | /new_technical_gap · D236.L441-461 | 20 / 14b06fb8400e | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8135 |
| MyOS2:237:U237-01 | /new_technical_gap · D237.L465-485 | 20 / 174af5241ef6 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8136 |
| MyOS2:238:U238-01 | /new_technical_gap · D238.L8252-8272 | 20 / 342720843c7a | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope | D238.L8252-8272 |

U238-01 的五个原比较判据依次为 scope（D238.L8263）、authorization_needed（L8264）、evidence_needed（L8265）、reopen_when（L8266）、related_prior_scope（L8270）。直接恢复唯一原授权 C308.L324、对照说明 L326、实施条件 L328、Owner 原令 L72。其余 87 门仍从原门本身核。

| U238 原键 | 首笔真实原窗 | D238 具体行 | 原类型 / 有类型 SHA |
| --- | --- | --- | --- |
| qualified_id | FIRST238.L2 | D238.L8253 | str / 0cb045bd025b |
| category | FIRST238.L3 | D238.L8254 | str / ddab716fe462 |
| status | FIRST238.L4 | D238.L8255 | str / 6f73d6d0d3a9 |
| first_recorded_by | FIRST238.L5 | D238.L8256 | str / 1ef42c5231a0 |
| first_recorded_task_id | FIRST238.L6 | D238.L8257 | str / bcbc743a84a1 |
| client_model | FIRST238.L7 | D238.L8258 | str / b6e3e7135ae9 |
| client_reasoning_effort | FIRST238.L8 | D238.L8259 | str / 9f8bce6a0f46 |
| backend_attestation | FIRST238.L9 | D238.L8260 | str / b34aae2a3a1a |
| first_recorded_at | FIRST238.L10 | D238.L8261 | str / 01af3ebd61bc |
| date_timezone | FIRST238.L11 | D238.L8262 | str / 368378ead383 |
| scope | FIRST238.L12 | D238.L8263 | str / 0841a4375f86 |
| authorization_needed | FIRST238.L13 | D238.L8264 | str / 9232939e7892 |
| evidence_needed | FIRST238.L14-18 | D238.L8265 | list / 2a2a7c471908 |
| reopen_when | FIRST238.L19 | D238.L8266 | str / ec1047206cb7 |
| blocks_bounded_source_model | FIRST238.L20 | D238.L8267 | bool / fcbcf165908d |
| blocks_real_execution_inference | FIRST238.L21 | D238.L8268 | bool / b5bea41b6c62 |
| author_closed | FIRST238.L22 | D238.L8269 | bool / fcbcf165908d |
| related_prior_scope | FIRST238.L23-117 | D238.L8270 | dict / 2d9a203be1b2 |
| graph_origins | FIRST238.L118-2221 | D238.L8271 | dict / 51ec56bf2c1e |
| sample_count | FIRST238.L2222 | D238.L8272 | int / 4e07408562be |

U238 的两个阻断字段各按实际布尔值保留。blocks_bounded_source_model=false、blocks_real_execution_inference=true、author_closed=false。首签 FIRST238.L10、L15214–15223，D238.L8261 的原首时和 L8273 的文档末签单计。原门针对同一功能同次 PM 能力的 PMC/PMCSR 及同一查询消费者。

各批冻结及审后四数独立重开。216–237 用 D238.L8203–8224 的批号键和 I238.L520–541 的逐批实签行；目录映射在 D238.L27–175，各别名有原提交、完整路径、首物理行和嵌入偏移（如适用）。238 的冻结 D238.L7822，审后 I238.L771、六列实签 L551–769、末签 L823。217 原时序在 AD217.L189，218 在 AD218.L214。签名索引和冻结计数各有原笔。

223–237 连同 224 对 223 的修正，D238.L8226（A）/L8227（B）保留 32 组实际原图，{组}/original_cells 按 L8234 的八列直接定位原格和箭头。两图共 3718 格、选案 1098 格。本次再加 238 的两图 288 格、选案 72 格，共 4006/1170。A238 的边定义 L115–126、摘要 L127、/cells/Vxx/Exx 在 L143–298 的按案映射；B238 摘要 L127，按边主箭头为 L145+14×(边序−1)，case 属性位于该箭头之后第案序行。A238.L299、B238.L142 为各自原签。V04/V08/V10 须回读每格实际箭头、端点、值和 0/1 次数。

236/237 三案的五份后签消费分别为 420/390 格，入口 D238.L8232、L8233。238 的 FIRST238.L118 起的 /graph_origins、D238.L8271、T238.L259、E238.L439、M238.L424 各有 A/B 三案 72 个实际消费点，共 360。各自用 /A 或 /B、/endpoints/{案}/cells/{边} 打开实际两图。R232-01 的 27/27/16/30 个老属性，R233-01 的 1518 引用（1484 原登、来自 28 原窗的 34 个补登），R234-01 的五条逐行校正见 D238.L8235、I238.L492–515 及各自原签。R237 两项与集合按本合同前文分别复开原凭。

六件各记实际消费的来源。历史完整映射只要逐普通键可稳定直达原物，就在本批 D 保留一份规范化目录。其余各件保留自己的实际消费坐标和独立签章。既有版本、签词与技术判据逐项实核，旧件原字节继续可重开。逐代重复的 source_versions、source_ranges 与相同整份图包均以固定原件和精确键/行引用。


## 本题直接观察的权限和独立比较

要把本题计算的支持负载、配置负载和读请求上限归属于真实设备及消费者，须由 Owner 另授指定构建、同一 PCIe 功能的一次同源观察，取得该功能传统 PCIe 能力起点及 Device Capabilities、Device Control 各自偏移、存在性、原字，并取得同次直接消费者对能力负载、配置负载或读请求字段的实际使用与字节单位。

本段是实施比较说明。对 88 项/299 判据逐限定 ID 读取，重点比对 U182-01/02（构建和类分派）、U217-01（基本头）、U222-01（坐标）、U232-01（根回调）、U234-01（扩展头）、U235-01（链路速度宽度）、U236-01（BAR 与 ROM）、U237-01（桥窗）、U238-01（PMC、PMCSR 及查询）。单有同一功能或“能力和控制字”字样不足以证明等价。分别列实物、偏移、字段、单位、直接消费者与原所需授权。

实际派任后，作者先签本批 A、B。若上述观察条件已被旧门完整覆盖，以原限定 ID 复用，新增为 0。若存在独立缺口，亲见时至多首签一项，再入 D，经原序逐键核类型、值、首签时、两种阻断与两图三案。作者负责原证和补证，判闭留给独立审查。唯一实质授权在本节首句。D239 作者冻结在新增 0/1 时分别为 131/0/88/219 或 131/0/89/220。候选不得先设新 U 或开放文档。


## 六件与后续办理

同一目的目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/。本合同属设计冻结。实派前保留 UNASSIGNED、NOT_TAKEN、NOT_STARTED、NOT_CREATED 和空写者数组。

| 结果原名 | 验收内容 |
| --- | --- |
| MANIFEST.md | M。最后签署；对前五件实际身份、原签时、SHA、Blob、字节、P6 及本人的实际 P13 作末次复读，直接打开已签两图三案。 |
| kernel-pcie-payload-read-request-sizes.md | T。十二案与十二条关系，说明支持/配置/读请求角色、编码与字节、查询真假、能力缺席与超出声明。每个选案各图 12 格独立取回。 |
| facts-and-boundaries.yaml | A。按掩码移位的实现，12 案×12 边，逐格坐标、有序输入、类型、输出与每案/每边汇总。 |
| kernel-pcie-payload-read-request-sizes-paths.dot | B。独立按商余和枚举表反查，用本图实际箭头方向、节点与原始 case 属性保存每个有序候选及实际输入；每边十二属性。DOT 只读文本。 |
| deferred-findings.yaml | D。219 行六列签词、冻结与审后两簿、65 件初发物、88 个技术门、1148 字段及 299 原判据都可直达。若有独立首登，先核本人原签及两图实格。 |
| evidence.md | E。19 个定义内引文、三个固定版本的 24 个精确搜索命中；按每件实际消费登记名称、物理行、分支、逐字窗口及摘要；后签直接核三案两图。 |

1. 238 的裁定、检查点、309 合同真实发表回读后，X17 查最新 Owner 后决、在途、写锁、首项和首次 G00；另行实派。作者由实读进度起始，逐段完整收到并亲自确认 28 项、当轮 309、AD238（含 I238 全文）、K238。压缩首操作单独只读恢复本人进度、最后完整返回、真实断点、双方后决。

2. G00 从实派者本人原生读取起算。核 lead、exec、time、master 四 ref、三版源码、固定父 4d0667cc35aa 与原树 2758 项、前作者停笔、六目标不存在。PR16/17 按正文、issue 评论、行评、reviews 无 since 翻至空页，旧定评四字段、正负标记和唯一前回执逐一核。G01 取实际启动原句、两枚分支金丝雀、输入文件与关键原窗。

3. G02 先 A/B 各自独立实签，有独立缺口才由作者亲签首笔，然后 D、T/E、末件 M。各件署真实规范身份、UUID、型号/档位、UNATTESTED、上海原时、范围和出处。G03 从冻结的六件逐项反解、选核、复算、比原图与定义。P1 查连续四十十六进制、私有绝对路径和凭据。P2/P6 核逐字、范围、固定链接和实际命题，P3 固定版本，P4 否定限实读源码与选项，P5 外部技术断言单计，P7 待证原门，P8 保全原物。P9 选核 1/2/3/4/5/7/8/9/11/13；6/10/12 分记外部断言、源码差分、常规新增。P13 取本人签前真实原生用量。阶段 2 的完整本地 P9、项目程序、预处理、编译、链接、Graphviz、VM、真实 I/O 及安全测试均 NOT_RUN。

4. X17 唯一发表。以真实 expected-head、force=false、唯一父及净六新增快进，逐项保全 2758 原项。活动/固定 Contents、API Blob 和冻结作者原件相对照；必要时取对应原始字节。PR17 写前查重，暂态先查原笔，按 Retry-After 或 63 号 10/20/40 秒仅补缺。X17 实际 G04 后，同一作者独立核两 PR、固定对象和唯一正式交付，具名停写。再由 X17 实派独审及后继设计，分别验收和设计。下次同轮裁定、检查点和合同以当时实物为准。


## 分支、启动原句与本人阅读

金丝雀四数顺序为新行在现行、旧行在历史、旧行在现行、新行在历史。固定 time 与 direct master 对同一历史提交分别搜整行，P4 只在固定源码及实读选项内成立。

| 原路径及版本 | 现行/历史行 | 现行/历史 Blob | 现行/历史行 SHA | 四数 |
| --- | --- | --- | --- | --- |
| mykernel/scripts/options_flags.cmake · time | 41/40 | 6019436417ad / 69f129d529fe | cbbe2a0a6613 / c507a180ec1d | 1/1/0/0 |
| mykernel/scripts/options_flags.cmake · direct_master | 41/40 | 6019436417ad / 69f129d529fe | cbbe2a0a6613 / c507a180ec1d | 1/1/0/0 |
| mykernel/debug/panic.c · time | 79/79 | 2e9d5b195559 / a66882bf491d | fbc05cdd7f27 / 274d8814828a | 1/1/0/0 |
| mykernel/debug/panic.c · direct_master | 79/79 | 2e9d5b195559 / a66882bf491d | fbc05cdd7f27 / 274d8814828a | 1/1/0/0 |

FLAGS 全件 L1–85 2658/84/0/87 · 67d64e8ae02f，CMAKE_C_FLAGS 实际指令 L57–70，赋值起行 L58。下列三句从当前各自原件逐字重取，保留原位置。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

原件 265f8a5a04cd / ca21465d1319 / 78cf52c177ed，本行 196/1/0/0 · 35a326e1d050。[agent-workspace/conventions.md L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

原件 5c0d1e365d34 / ebb0e304cf48 / 3a38f239f4a8，本行 61/1/0/0 · face5cd8d85d。[agent-workspace/tasks/00-gpt-task-protocol-v2.md L22](https://github.com/08822407d/MyOS2/blob/5c0d1e365d34/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

原件 5c0d1e365d34 / 2dd70d822b3b / a60f26834a71，本行 289/1/0/0 · 5b7332ae86e9。[agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74](https://github.com/08822407d/MyOS2/blob/5c0d1e365d34/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

本人 MYOS2-LEAD-002-CODEX-DESIGN-239 由本人进度起始，在原生 13 段（40,45,50,55,60,65,70,75,80,85,90,95,100）亲读 28 项，最后一段到 FULL-RULES.md L572，下次独立确认 105，读账 eb6a5dcb8c0e。工作令完整 L1–610、16 项项目规范、MA 1.1-r10.359 和接收配套、Mne 指定局部按下表恢复。

| 读项 · 原逻辑名 | 固定版本 | 原物理范围 · 含尾 SHA | 原生返回 |
| --- | --- | --- | --- |
| 01 · agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 5c0d1e365d34 | L1-610 · 199d80aca4e3 | 40/45/50 |
| 02 · agent-workspace/README.md | 5c0d1e365d34 | L1-52 · 3eacc59b473a | 50/55 |
| 03 · agent-workspace/conventions.md | 5c0d1e365d34 | L1-63 · 78cf52c177ed | 55 |
| 04 · agent-workspace/tasks/00-gpt-task-protocol-v2.md | 5c0d1e365d34 | L1-117 · 3a38f239f4a8 | 55 |
| 05 · agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 5c0d1e365d34 | L1-108 · 87611ad53e68 | 55 |
| 06 · agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 5c0d1e365d34 | L1-41 · 9fbdaf9a174b | 55/60 |
| 07 · agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 5c0d1e365d34 | L1-45 · 3c4665950f27 | 60 |
| 08 · agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 5c0d1e365d34 | L1-79 · a60f26834a71 | 60 |
| 09 · agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 5c0d1e365d34 | L1-68 · 4170527390d2 | 60 |
| 10 · agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 5c0d1e365d34 | L1-58 · e2f8e1ad062d | 60 |
| 11 · agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 5c0d1e365d34 | L1-65 · 256e51a561a5 | 60 |
| 12 · agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 5c0d1e365d34 | L1-68 · 94610f2cbccc | 60/65 |
| 13 · agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 5c0d1e365d34 | L1-140 · b48ecd092860 | 65 |
| 14 · agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5c0d1e365d34 | L1-59 · 078c013e797e | 65 |
| 15 · agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 5c0d1e365d34 | L1-67 · 15df133f06ce | 65/70 |
| 16 · agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 5c0d1e365d34 | L1-122 · 5663f6a293fe | 70 |
| 17 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | L1-17 · 747381e11a89 | 70 |
| 18 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | L1-35 · d93ef66c34dc | 70/75 |
| 19 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | L1-33 · 2895ff5b585b | 75 |
| 20 · current/behavior-guidance-entry.md | b234c6c91a2e | L1-49 · b6f90a7ded46 | 75 |
| 21 · agent-guidance/model-registry.md | b234c6c91a2e | L1-94 · d028276fd654 | 75/80 |
| 22 · README.md | 273f02080353 | L1-44 · 6470d9888f7e | 80 |
| 23 · commands/receive-mnemosyne-handoff.md | 273f02080353 | L1-86 · 27c9c8ae49f3 | 80 |
| 24 · current/human-approved-spec.md | 273f02080353 | L186-205 · 2bdde7d5727a | 80 |
| 25 · notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | L445-595 · cac638b16b60 | 80/85 |
| 26 · 07-review-kit.tar.gz!README.md | 590e4eb16508 | L1-19 · 2022395d8ee4 | 85 |
| 27 · 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | L1-94 · 8a04c2610fe0 | 85 |
| 28 · 07-review-kit.tar.gz!FULL-RULES.md | 590e4eb16508 | L1-572 · c875594cc212 | 85/90/95/100 |

| 本人读到的原件全文范围 | 物理窗 SHA | 原生序号 | UTC · 原生事件 SHA |
| --- | --- | --- | --- |
| C308.L1-238 | 410d4ee65f1c | 127 | 2026-12-26T13:38:53.278Z · b4d5613d02fe |
| C308.L239-422 | a65d4ac0c8ec | 133 | 2026-12-26T13:38:58.364Z · 2a2a48fc7105 |
| K237.L1-192 | 15eb526c5db1 | 133 | 2026-12-26T13:38:58.364Z · 2a2a48fc7105 |
| AD237.L1-392 | 3e207dfe9eb0 | 138 | 2026-12-26T13:39:02.496Z · 119bbd468346 |
| AD237.L393-624 | f235961e9202 | 143 | 2026-12-26T13:39:08.506Z · 057accd20a59 |
| AD237.L625-898 | f49f8e865bbb | 148 | 2026-12-26T13:39:12.433Z · e35023a8afe9 |
| I238.L1-291 | f82a83fe6ade | 156 | 2026-12-26T13:39:20.633Z · cee533c086aa |
| I238.L292-544 | b093c4e129b3 | 164 | 2026-12-26T13:39:30.133Z · 70a7100c1e0a |
| I238.L545-823 | fe273d6dd67b | 183 | 2026-12-26T13:41:25.410Z · e404eed6c2b6 |

原生序号 4706 的 Owner 原令事件 d3289daadc86 已核，截至本签无后来原处用户变更。本人签前 P13 原生序号 412，UTC 2026-12-26T13:53:00.682Z，事件 ae0a19f05f9e。顺序为输入、缓存输入、缓存写入、输出、推理输出、总数。累计 5983621/5645815/0/36630/5577/6020251，最近 131988/131021/0/81/37/132069，已见最高单次输入 241596，窗口 258400。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-239　01a2b291-c97c-7282-b3d9-1941b8fe9428　gpt-6.2-astra / max　UNATTESTED　2026-12-26T21:53:02.724107+08:00（上海）。
