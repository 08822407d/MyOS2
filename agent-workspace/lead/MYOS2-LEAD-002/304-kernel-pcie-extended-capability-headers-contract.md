---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234
batch: 234
contract_number: 304
phase: 2
record_type: kernel_pcie_extended_capability_headers_contract
evidence_class: 以固定源码单行、两种普通值推导、实发原件及具名独审为验收依据
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-234
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-234
designer_task_id: 01a2b062-d07a-7713-956c-8c742c504ad7
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T11:37:14.803630+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 1887885a9b4a
preceding_release: 54addc3422bf
adopted_review_sha256_short12: 93ca053352bc
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2afdb-b5a9-7420-8285-46916593c667
execution_status: READY_FOR_DISPATCH
activation: AFTER_SAME_RELEASE_G04_AND_SEPARATE_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
business_writers: []
next_available_author_sequence: 94
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/303-kernel-ata-queue-depth-tags-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-root-ops-routing232-reviewed-ata-queue-depth-tags233.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/evidence.md
- 第233批具名独审原件、原位退回首笔、独审回单、主线采纳与作者双回读和停笔
- U226-first-record.json
- U227-first-record.json
- U233-first-record.json
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- 工作令、双方原令及本席28项实读、同轮派单
- 表列60份初发技术门原件、旧图的固定原窗与第233批六列独审原签
source_versions: 固定 MyOS2 来源、版本、Blob 及短 SHA 见各表。未发表的本轮独审以其具名原字节固定，发表后另记真实外层定位。
source_ranges: 每个物理行窗从1计，含原始行尾。B/LF/CR/TAB 与原字节 SHA、保序紧凑 UTF-8 JSON 类型值各自核。
open_questions:
- R233-01 待核 2 份首笔、34 个关联和 28 个独立原窗，D00-233 单列。
- 83 个技术门分别依首次授权和证据条件重开。
- 第234批须待X17同轮发表回读后另行实派，设备实际消费者仍待另授原证。
---

# 304　PCIe 扩展能力头的标识、版本、长度与下一偏移

读一份 PCIe 能力记录时，同一位置的十二位在公共头中形成对齐后的下一偏移，在厂商头中保存长度。两个厂商头的低十六位还可能分别代表厂商 ID 和能力 ID。第 234 批要求作者用四种已知角色的普通 32 位值，说明每个字段取自哪个字、哪些原位能从结果还原、哪些原位需另取证。十个宏共用三案实抽样和一个两图检查，维护者可据此复核离线解释字段的结果。

## 原令、实派和上批原件

Owner 在 MYOS2-A-X17 原生轮 01a2afdb-b5a9-7420-8285-46916593c667 的直接原文是“你继续推进下一个5批任务。” 工作令 §30、§31 适用。X16 原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 确定每次五批、每二十批交接、至 300 或提前全部完成。当前窗口为 231–235，现有订阅。MYOS2-A-X17，01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，唯一协调、采纳、发表。客户端配置可核，实际后端 UNATTESTED。

233 作者 MYOS2-LEAD-002-CODEX-EXEC-93，01a2b03f-69ca-7831-80fd-d47814ffd893，gpt-6.2-sol / max。233 独审 MYOS2-LEAD-002-CODEX-REVIEW-233，01a2b054-b787-7681-81ab-3d1056f227a6，gpt-6.2-astra / max。两席 UNATTESTED。本人按第 233 批设计派单署 304 号合同。X17 已采纳第 233 批技术 PASS_BOUNDED_SOURCE_MODEL、正式 RETURN_DOCUMENTATION。作者及独审 P6 各 7/7/0。R232-01 的四组 100 个真实 DOT 属性已签闭。R232-02 的 C302.L431 精确授权句及实际消费键已签闭。D00-232 另有独立已闭签词。R233-01 首登开放，D00-233 另签 OPEN。

233 作者冻结 124/2/83/209，审后 126/1/83/210。四数为已闭文档、开放文档、待证技术和限定 ID 合计。U233-01 已含在 83 内。233 的候选原件、实发执行提交 1887885a9b4a、活动与固定 Contents、API Blob 逐件核同。执行提交唯一父 96d61c257a5b，旧树 2722 个非树项留存，新增六件 2275056 字节，共 2728 项。D233 的活动与固定 Contents 均由原始响应体核回。PR16 的 issue/reviews/行评计页为 70/0、1/0、0，PR17 为 100/100/100/100/68/0、30/0、0。原 G00 精确正项/零命中负项为 758/2063，执行 G04 为 759/2062。X17 于上海 11:07:33 取回，原作者于 11:09:16 另行 G04，11:10:27.879520 具名 STOP_WRITING。[第233批作者原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8083119592)

同一发表由 X17 交付 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md、agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-ata-queue-depth-tags233-reviewed-pcie-extended-capability-headers234.md 和 agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md。三件实际 G04 前为本窗 2/5、本代 12/20、X17=12，之后才计 3/5、13/20、X17=13。234 为窗内下一批，作者、独审 UNASSIGNED，作者序号 94 是下一可用序号。首次 G00 为 NOT_TAKEN，首项未发起，结果目录未建，业务写者为空。235 裁定、检查点与 236 合同同轮回读后为 5/5、15/20、X17=15，停在 236 作者前待 Owner 另令。如仍有任务，240、260、280 实际收尾和回读后交接。历史 C12=9、C13=1、X14=22、X15=10、X16=20。

## 固定证据与选题范围

固定源码 T 为 a039d9803ade，已发主线 L 为 54addc3422bf，已发执行 E 为 1887885a9b4a，直接 master 为 265f8a5a04cd，历史 master 为 e8e60cd19540。表列 Blob 是按 Git 原对象计算的短指纹，字节摘要均用 SHA-256 短 12。物理范围含原行尾，类型值保留键序、取紧凑 UTF-8 JSON。

| 原件 | 版本 | 逻辑位置 | Git Blob | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- |
| REG | a039d9803ade | [mykernel/include/uapi/asm-generic/pci_regs.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h) | c94ea649681d | 61841/1136/0/2973 · 2b63a298f700 |
| YT | a039d9803ade | [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | 101d49bbd30f | 906/41/0/79 · e169e4f1c4f8 |
| UX | a039d9803ade | [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | 14802a5ae5f4 | 874/38/0/53 · 99eec9bd74a3 |
| C303 | 54addc3422bf | [agent-workspace/lead/MYOS2-LEAD-002/303-kernel-ata-queue-depth-tags-contract.md](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/lead/MYOS2-LEAD-002/303-kernel-ata-queue-depth-tags-contract.md) | f7f657bc2c27 | 59185/446/0/0 · 34d38a8b8709 |
| AD232 | 54addc3422bf | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md) | f4a36b28a065 | 114375/1044/0/0 · f29d138e9572 |
| K232 | 54addc3422bf | [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-root-ops-routing232-reviewed-ata-queue-depth-tags233.md](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-root-ops-routing232-reviewed-ata-queue-depth-tags233.md) | 1b400af792dd | 12611/187/0/0 · c7d6b3af662e |
| I232 | 54addc3422bf | AD232 的 L87–1044，内层偏移 3888 字节 | 9f8002d69079 | 110487/958/0/0 · 2c769b4ee5fa |
| I233 | 233 原笔 | 第233批签定独审全文 | 7ce1ce36f393 | 107444/896/0/0 · 93ca053352bc |
| FIRST226 | 226 首笔 | U226-first-record.json | 0b2f0e2d837e | 55719/2191/0/0 · f87e69af1a46 |
| FIRST227 | 227 首笔 | U227-first-record.json | 34bbd2345f90 | 85384/3834/0/0 · 8a17a3dbced3 |
| FIRST233 | 233 首笔 | U233-first-record.json | b5b8fbbc4940 | 281255/10898/0/0 · aceb142a985d |
| R233 首笔 | 233 独审 | R233-01-first-review.json | 6a963b48acac | 15660/664/0/0 · 27d43c24cfee |

| 233 实发件 | E 上的结果目录内文件 | Git Blob | B/LF/CR/TAB · SHA | 署名物理行 / 签时（上海） |
| --- | --- | --- | --- | --- |
| M233 | MANIFEST.md | ccdfb820e5e8 | 129705/89/0/0 · 260f7fee2355 | 47 / 2026-12-26T11:02:56.528359+08:00 |
| T233 | kernel-ata-queue-depth-tags.md | 6b72839054d5 | 94357/79/0/0 · 51110d93b1cb | 33 / 2026-12-26T11:02:38.380858+08:00 |
| A233 | facts-and-boundaries.yaml | b3d408232433 | 72031/200/0/0 · 5a1e91223806 | 34 / 2026-12-26T10:53:31.153884+08:00 |
| B233 | kernel-ata-queue-depth-tags-paths.dot | 545e6d3639c6 | 80140/191/0/0 · df582814931c | 34 / 2026-12-26T10:53:38.406842+08:00 |
| D233 | deferred-findings.yaml | 907ed5d9a69c | 1738966/500/0/0 · 1cfc0387a14b | 500 / 2026-12-26T11:02:03.722653+08:00 |
| E233 | evidence.md | 789179cf7e62 | 159857/235/0/19 · ee23435cfc7d | 35 / 2026-12-26T11:02:55.054243+08:00 |

六件共用仓库目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/。I232 在 AD232 全文按原字节唯一出现，内外层物理行对应差 86。234 的实派作者须在同一已发表的新 lead 版本中重开 AD233 与 K233 和本合同，以 107444 字节 I233 全文 SHA 及具名末签定位唯一内嵌偏移，并逐项记录实际内外物理行。设计签时尚待此次发表。

本人在两代已发主线和两代执行树的 agent-workspace 逐词核过整词文件数与命中物理行数。固定源码限 mykernel，十个宏各只有一处活动定义。两条类型标识另有各一处注释。首位 C 的宏实参固定为单个已绑定的 u32 标识符。作者 G00 时另列当前 304 自引用及任何新增直接消费者。

| 大小写整词 | lead eedaccd8a4c3 | lead 54addc3422bf | exec 96d61c257a5b | exec 1887885a9b4a | mykernel a039d9803ade |
| --- | --- | --- | --- | --- | --- |
| PCI_EXT_CAP_ID | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_EXT_CAP_VER | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_EXT_CAP_NEXT | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_VNDR_HEADER_ID | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_VNDR_HEADER_REV | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_VNDR_HEADER_LEN | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_DVSEC_HEADER1_VID | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_DVSEC_HEADER1_REV | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_DVSEC_HEADER1_LEN | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_DVSEC_HEADER2_ID | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| PCI_EXT_CAP_ID_VNDR | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| PCI_EXT_CAP_ID_DVSEC | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |

| 相邻合同 | 当时的技术范围 | 标题原行含尾 SHA |
| --- | --- | --- |
| [agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md L226](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L226) | 第 182 批合同　PCI 类别字段、名称表与驱动入口 | 8c7d16eb6474 |
| [agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md L219](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md#L219) | 287 号合同　PCI 设备配置头字段与配置空间长度 | a58a8f696a63 |
| [agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md L176](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L176) | 292 号合同 · 第 222 批 PCI 功能坐标、选择字与显示前缀 | 6ccc57867a4c |
| [agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md L106](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md#L106) | 302　PCI 根总线的操作表初始化与读写回调选择 | 3559238eedd5 |

182 的初发技术门在 PCI 类字段与入口，217 在基本配置头和配置空间长度，222 在功能地址、选择与显示，232 在根操作表与回调路由。各自原门见下方限定 ID 表。234 读取公共、VSEC、DVSEC 三类固定头字段的映射、类型和可逆部分。能力枚举、寄存器实际值和设备配置访问均在普通值模型外。

## 输入口径与独立验算

每一行都是有限的假设输入。C 代表扩展能力公共头，无符号 32 位普通字位于能力起点。V 代表厂商自定义头，相对起点 +4。D1 为指定厂商头第一字 +4，D2 为第二字 +8。类型常量见 REG.L718、L738，偏移见 REG.L856、L1092、L1096。每案显式给各自角色。并列角色表示分别对不同的有名普通字求值，互不隐式连线。特设的 V07 在四个独立角色给出相同数值以供比较。宏定义本身从实参取位，宏调用中每个实参标识符只求值一次。对十案不求解任何硬件地址，不模拟访问或跟随 NEXT。

YT.L19 及 UX.L27 给出 u32 → __u32 → unsigned int。模型为 x86_64，unsigned int 32 位。输入及十个整数表达式结果均为 unsigned int，位移按无符号数求值，目标层次另列，不作布尔归一。C 的三个结果依次为扩展能力 ID、版本和下一偏移。V 的三个结果为厂商自定义能力 ID、修订和长度。D1 的三个结果为厂商 ID、修订和长度。D2 仅返回低十六位的指定能力 ID。

| P2 槽 | 符号 | REG 定义及原引 | 原行 B/LF/CR/TAB · SHA | 实际用途 |
| --- | --- | --- | --- | --- |
| Q01 | PCI_EXT_CAP_ID | L704 | 55/1/0/3 · efa5b88867b2 | C 的能力 ID，位 15..0 |
| Q02 | PCI_EXT_CAP_VER | L705 | 57/1/0/3 · 8cda69b75d62 | C 的版本，位 19..16 |
| Q03 | PCI_EXT_CAP_NEXT | L706 | 59/1/0/2 · 68b5e0b14bcd | C 的下一偏移，位 31..22 移至结果 11..2，低两位为 0 |
| Q04 | PCI_VNDR_HEADER_ID | L857 | 47/1/0/2 · cc565649dcf9 | V 的厂商自定义能力 ID，位 15..0 |
| Q05 | PCI_VNDR_HEADER_REV | L858 | 53/1/0/2 · b3e2f5650a30 | V 的修订，位 19..16 |
| Q06 | PCI_VNDR_HEADER_LEN | L859 | 55/1/0/2 · c8c7ac2b6acd | V 的长度，位 31..20 全保留 |
| Q07 | PCI_DVSEC_HEADER1_VID | L1093 | 50/1/0/2 · 68157a9c35f2 | D1 的厂商 ID，位 15..0 |
| Q08 | PCI_DVSEC_HEADER1_REV | L1094 | 55/1/0/2 · 19444b32cc34 | D1 的修订，位 19..16 |
| Q09 | PCI_DVSEC_HEADER1_LEN | L1095 | 57/1/0/2 · d0bb76814801 | D1 的长度，位 31..20 全保留 |
| Q10 | PCI_DVSEC_HEADER2_ID | L1097 | 50/1/0/3 · f05ad23327d6 | D2 的指定能力 ID，位 15..0 |

E234 每槽在有名宏的定义体内取对应一整原行。保留制表符和 LF，逐项与实发 E 的 fenced 原引字节比对。十槽预期总数 10/10/0，冻结时再由作者和独审分别填写实数。设计文本 P6 为 0/0/0。Q03 的右移量为 20，随后与 0xffc 求交。Q06、Q09 同为右移 20，随后与 0xfff 求交。

| 案 | 输入的四个独立角色（十六进制） | C ID/版本/NEXT | V ID/修订/长度 | D1 VID/修订/长度 | D2 ID | 非零路径格 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | C=00000000 | 0 / 0 / 0 | — | — | — | 4 |
| V02 | C=003f0023 | 23 / f / 0 | — | — | — | 4 |
| V03 | C=1052000b，V=1052ab34 | b / 2 / 104 | ab34 / 2 / 105 | — | — | 8 |
| V04 | C=fff10023，D1=fff1000b，D2=89abbeef | 23 / 1 / ffc | — | b / 1 / fff | beef | 10 |
| V05 | V=ffffffff | — | ffff / f / fff | — | — | 4 |
| V06 | D1=0000ffff，D2=12340000 | — | — | ffff / 0 / 0 | 0 | 6 |
| V07 | C=fffaffff，V=fffaffff，D1=fffaffff，D2=fffaffff | ffff / a / ffc | ffff / a / fff | ffff / a / fff | ffff | 14 |
| V08 | D2=ffff55aa | — | — | — | 55aa | 2 |
| V09 | C=80400004 | 4 / 0 / 804 | — | — | — | 4 |
| V10 | C=80630023，D1=00191234，D2=00004321 | 23 / 3 / 804 | — | 1234 / 9 / 1 | 4321 | 10 |

表中输入与输出都是十六进制，经过次数用十进制。横线代表本案未提供该角色。V01 的三次输出均为数值零、三条宏求值边均经过。V02 的公共头取到能力 ID 0x23，原高十二位为 3，NEXT 为 0，该案没有 D1 或 D2 输入。V03 的 0x105 分别给出 NEXT=0x104 和长度=0x105。V04 的厂商 ID 0x000b 与 D2 的 0xbeef 来源各异。V08 单独测试 D2 高十六位与目的值无关。V09、V10 的公共头原高十二位 0x804、0x806 回到同一 NEXT=0x804，能力 ID 和版本仍各按自己的位段求出。

A 从原定义的右移和掩码正推。B 从输出所需的原位倒推，各自生成案例、图和计数。独立验算公共头的一组输出时，固定 ID、版本和已清低两位的 NEXT，原字的低 20 位由 ID、版本唯一给定，原位 31..22 由 NEXT 的 11..2 唯一给定，原位 21..20 有四种组合。V 或 D1 的三项恰好覆盖 32 位，给定三项只有一个原字。D2 单项保留低十六位，给定结果可以有 65536 种高半字。以上计数限于每个角色单独的 32 位值。B 逐案验证题给原字属于该输出原像，并在格内记录原位集合、低两位或高半字的处理、实际取值和终点。两法使用相同输入及资源版本，各自生成推导，独审从原定义重新核对。

## 两图的格、取样与数量

| 边 | 依赖方向 | 候选固定源码 | 含义 | 十案候选/非零/零/次数 | 三案候选/非零/零/次数 |
| --- | --- | --- | --- | --- | --- |
| E01 | C_input → C_word | REG.L703-706 | 已给定角色与标量的模型输入 | 10/7/3/7 | 3/3/0/3 |
| E02 | C_word → C_ID | REG.L704 | C 的能力 ID，位 15..0 | 10/7/3/7 | 3/3/0/3 |
| E03 | C_word → C_version | REG.L705 | C 的版本，位 19..16 | 10/7/3/7 | 3/3/0/3 |
| E04 | C_word → C_next | REG.L706 | C 的下一偏移，位 31..22 移至结果 11..2，低两位为 0 | 10/7/3/7 | 3/3/0/3 |
| E05 | V_input → V_word | REG.L855-856 | 已给定角色与标量的模型输入 | 10/3/7/3 | 3/1/2/1 |
| E06 | V_word → V_id | REG.L857 | V 的厂商自定义能力 ID，位 15..0 | 10/3/7/3 | 3/1/2/1 |
| E07 | V_word → V_revision | REG.L858 | V 的修订，位 19..16 | 10/3/7/3 | 3/1/2/1 |
| E08 | V_word → V_length | REG.L859 | V 的长度，位 31..20 全保留 | 10/3/7/3 | 3/1/2/1 |
| E09 | D1_input → D1_word | REG.L1091-1092 | 已给定角色与标量的模型输入 | 10/4/6/4 | 3/2/1/2 |
| E10 | D1_word → D1_vid | REG.L1093 | D1 的厂商 ID，位 15..0 | 10/4/6/4 | 3/2/1/2 |
| E11 | D1_word → D1_revision | REG.L1094 | D1 的修订，位 19..16 | 10/4/6/4 | 3/2/1/2 |
| E12 | D1_word → D1_length | REG.L1095 | D1 的长度，位 31..20 全保留 | 10/4/6/4 | 3/2/1/2 |
| E13 | D2_input → D2_word | REG.L1096 | 已给定角色与标量的模型输入 | 10/5/5/5 | 3/2/1/2 |
| E14 | D2_word → D2_id | REG.L1097 | D2 的指定能力 ID，位 15..0 | 10/5/5/5 | 3/2/1/2 |

两图均为十四条依赖边、十案，每图 140/66/74/66。固定三样 V02、V04、V07 每图 42/28/14/28。输入绑定边经过 19 次，十个取值宏合计求值 47 次。47 由公共 21、VSEC 9、D1 12、D2 5 构成。绑定边是模型坐标，始终单列。每次已启用宏的实参取值一次，硬件读写、输入标量写回与跨角色跳转次数均为零。有效值 0 须保留其 unsigned int 类型和经过次数。未启用格须写明该角色未给，实际求值次数为 0，输出使用有名称的缺席状态。

A 的每格用 /cells/Vii/Ejj 原键。B 必须是实际有向箭头，每箭头有唯一 id 和十个独立 case_Vii 属性。每格写案、边、方向、角色、代号和相对偏移、候选源和实际原行、输入与输出类型和原值、具体掩码/所需位段、遍历次数、缺席原因、终点、实际写入空表。两个方向的自有证据可以使用不同字段，公共格按明确映射比较。独审核原 DOT 的左侧属性和实际端点，两层 JSON 若有则分别拆解。全量与三样按图、案、边分别复算，不能以摘要推格。后签件回读两张已签图的 2×3 份样本，采样指针携原键、源版、格行和含尾 SHA、类型值短指纹。

## R233-01 单项补正与 D00-233 独立签闭

I233.L76–126 首登的是两份历史首笔的直接引证缺口。D233.L332、333 的 /technical_gates/限定ID/original_related_groups 分别通向 D231.L328、329 的 /technical_gates/限定ID/related_original_fields。原组类型都是 dict，保序值 SHA 分别为 36001f8e1d1d、898a97ef349b。D233.L26 的 source_versions 少两份首笔，L27 的 source_ranges 少 28 个独立物理窗，L343 的 verified_related_descriptors 为整数 1484，含尾 39/1/0/0 · d8383840fae0。L344–345 保留同期 D232.L4037–4041 的旧聚合。D226.L43 和 D227.L41 各自的原发表根仍各在自己的位置。作者保持这些原值及语义，只在 D234 增列直接版本、原窗、原字段关联与复算后新值。

D232.L103、105 是 FIRST226、FIRST227 的旧版本登记。本人从两份真正首笔取其字节，以 D231 两个原组的外层 key 和 original.range 配对，逐个核类型、值、原笔行尾和取用位置。下表两份首笔共用相同的 17 个关联后缀；每个列的实际范围均以自己首笔为前缀。表中指纹前为原键保序类型值，后为原物理窗含尾数据。各自重用同一物理行时仍要保留每处关联。

| 旧原组路径后缀 | 首笔实际根键 | 类型 | FIRST226 物理窗 · 值 SHA · B/LF/CR/TAB 及物理 SHA | FIRST227 同口径 |
| --- | --- | --- | --- | --- |
| /original_roles/授权/0 | /authorization_needed | str | FIRST226.L16 · fa44c2f605f9 · 111/1/0/0 · 3a3b6ddd6e45 | FIRST227.L16 · 4c550bf7af15 · 97/1/0/0 · 9a880a2e4d3f |
| /original_roles/所需证据/0 | /evidence_needed | list | FIRST226.L17-21 · 3d464ef8c28b · 679/5/0/0 · 40d5248d5e05 | FIRST227.L17-21 · f6c0d9393b31 · 561/5/0/0 · 332caac488d6 |
| /original_roles/重开条件/0 | /reopen_when | str | FIRST226.L22 · 9002e71363af · 193/1/0/0 · c6583c0bceae | FIRST227.L22 · 20b0b0da176c · 171/1/0/0 · cd1d0dd76725 |
| /explicit_boolean_zero_empty/0 | /author_closed | bool | FIRST226.L12 · fcbcf165908d · 26/1/0/0 · 5d9fa6ffbbd3 | FIRST227.L12 · fcbcf165908d · 26/1/0/0 · 5d9fa6ffbbd3 |
| /explicit_boolean_zero_empty/1 | /blocks_bounded_source_model | bool | FIRST226.L13 · fcbcf165908d · 40/1/0/0 · 1c376017ad71 | FIRST227.L13 · fcbcf165908d · 40/1/0/0 · 1c376017ad71 |
| /explicit_boolean_zero_empty/2 | /blocks_real_execution_inference | bool | FIRST226.L14 · b5bea41b6c62 · 43/1/0/0 · d15a3b254144 | FIRST227.L14 · b5bea41b6c62 · 43/1/0/0 · d15a3b254144 |
| /direct_gate_fields/scope | /scope | str | FIRST226.L15 · 2d8a49e5ff3d · 300/1/0/0 · f8c9662c1000 | FIRST227.L15 · bd677820cb05 · 144/1/0/0 · fdf4ebf110f6 |
| /direct_gate_fields/authorization_needed | /authorization_needed | str | FIRST226.L16 · fa44c2f605f9 · 111/1/0/0 · 3a3b6ddd6e45 | FIRST227.L16 · 4c550bf7af15 · 97/1/0/0 · 9a880a2e4d3f |
| /direct_gate_fields/evidence_needed | /evidence_needed | list | FIRST226.L17-21 · 3d464ef8c28b · 679/5/0/0 · 40d5248d5e05 | FIRST227.L17-21 · f6c0d9393b31 · 561/5/0/0 · 332caac488d6 |
| /direct_gate_fields/reopen_when | /reopen_when | str | FIRST226.L22 · 9002e71363af · 193/1/0/0 · c6583c0bceae | FIRST227.L22 · 20b0b0da176c · 171/1/0/0 · cd1d0dd76725 |
| /direct_gate_fields/status | /status | str | FIRST226.L4 · 0246baef5688 · 30/1/0/0 · e5bb4cd04ff6 | FIRST227.L4 · 0246baef5688 · 30/1/0/0 · e5bb4cd04ff6 |
| /first_recorded_fields/first_recorded_by | /first_recorded_by | str | FIRST226.L5 · df54acf21769 · 55/1/0/0 · 025dd34e5446 | FIRST227.L5 · 1b962d41a85c · 55/1/0/0 · 32b960a4be00 |
| /first_recorded_fields/first_recorded_task_id | /first_recorded_task_id | str | FIRST226.L6 · ac76c2b39628 · 68/1/0/0 · 2c17d76ab126 | FIRST227.L6 · 2d7d6572f609 · 68/1/0/0 · 485723a36bd5 |
| /first_recorded_fields/first_recorded_at | /first_recorded_at | str | FIRST226.L7 · f3683d3f8441 · 56/1/0/0 · 49ec97a9915f | FIRST227.L7 · 682cc8b829b3 · 56/1/0/0 · 1e63afc83296 |
| /first_recorded_fields/first_recorded_client | /first_recorded_client | str | FIRST226.L8 · b6e3e7135ae9 · 42/1/0/0 · 4b6cf63e9176 | FIRST227.L8 · b6e3e7135ae9 · 42/1/0/0 · 4b6cf63e9176 |
| /first_recorded_fields/first_recorded_effort | /first_recorded_effort | str | FIRST226.L9 · 9f8bce6a0f46 · 34/1/0/0 · ac56ced912a7 | FIRST227.L9 · 9f8bce6a0f46 · 34/1/0/0 · ac56ced912a7 |
| /first_recorded_fields/first_recorded_backend | /first_recorded_backend | str | FIRST226.L10 · b34aae2a3a1a · 42/1/0/0 · 40a4ecf79af7 | FIRST227.L10 · b34aae2a3a1a · 42/1/0/0 · 40a4ecf79af7 |

两组分别有 3 个权限/所需证据/重开关联、3 个显式布尔、5 个直接门字段、6 个首登签署字段。每组 17 项、14 个独立物理窗，所以共有 34 项、28 窗。复核全部原组得到 1518 项，其中角色 312、显式布尔/零空 730、旁证 106、原父 2、直接门字段 215、D229 原索引 79、初登字段 53、投影类型核验 20、原作者投影 1。前三类按各自原值保留，包含 34 项中对应的 6 个角色与 6 个布尔。键与范围的纯定位叶有独立索引意义，不充当另外的有类型关联。实算 1484 个既有登记加 34 个缺项等于 1518。D234 单列冻结 1484、实际 1518 和 28 个新增物理窗。

R233-01 的判闭条件是 D234 两个原版都可独立查、两组各 17 条原键/角色/类型值及含尾物理窗可逐项核回、D233 和 D231 旧证可重开、1518 项可从原关联和首笔直接独立复算，并且使用该补正的后签 T/E/M 各有自己实际取用的已签 D234 字段。实际独审需将 I233.L91–124 的 34 行逐行匹配，核 I233.L839 的首登签词与 L896 的具名末签。作者至多记 REPAIRED_PENDING_INDEPENDENT_REVIEW。D00-233 的来源是 I233.L28–33、L841。仅在 R233-01 得到真实独立签闭且 D00-233 名下没有其他开放文档后，独审另写 D00-233 的单独闭词。若任一条件欠缺，写清定位与差量，单项和汇总分别具名留开。技术门 U226-01、U227-01 继续依各自原授权和原证重开。

## 历史签词、首发门与两图的直接索引

下表逐一给出全部 60 份首发文件的版本、真实对象与含尾文件指纹。路径前缀统一为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/。每份原件先核初发签名。D233.L347–405 的 59 份历史签名索引携旧字段或头尾签，I233.L454–512 可核。首 55 份合计 448 处具名关联。D229–D233 的各十个表头签署/版本字段和七项末签见自己的原位，L397/L402/L411/L4141/L500 各自独立。若早期初发件缺精确时点，保留其原可得性。

| 件 | 初发提交 | 初发目录（文件均为 deferred-findings.yaml） | Git Blob | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | kernel-packed-bcd-174 | c81b9a45724b | 3411/84/0/0 · 398b6196d06c |
| OD175 | 3221fd6694e9 | kernel-rtc-calendar-fields-175 | a66a6c581707 | 19412/562/0/0 · 5ecce74e398f |
| OD176 | bebc77514916 | kernel-wide-product-scaling-176 | 77c1375c5c4a | 16324/511/0/0 · 28dcd06f772c |
| OD177 | b96fa017a84c | kernel-integer-rounding-177 | 49c4f06742a6 | 25375/901/0/0 · f79eb0bea32a |
| OD178 | 44222d7c168a | kernel-bit-rotation-sign-extension-178 | c55110b0bba0 | 27938/952/0/0 · e3422e41eb11 |
| OD179 | 6ffe327fdab7 | kernel-uuid-guid-field-layout-179 | 0366cee79d7c | 27675/833/0/0 · 1aa7483a310e |
| OD180 | 341c0ed276d6 | kernel-elf-info-fields-180 | 441fb44a45b7 | 16136/568/0/0 · f493b3e6e9e5 |
| OD181 | f604678d9ef1 | kernel-device-number-fields-181 | 3dc3a8a1770b | 31409/904/0/0 · aa103613d1de |
| OD182 | 792c5000c8c5 | kernel-pci-class-dispatch-182 | e4507e5d6c53 | 33042/821/0/0 · cc9d65f15dd7 |
| OD183 | e6afac9fce0a | kernel-keyboard-scancode-consumption-183 | e9a32ec83af6 | 35447/783/0/0 · f90cf6343285 |
| OD184 | 2c5f2b3a0c4c | kernel-tty-positioned-output-184 | 54639bb4ce70 | 47082/1135/0/0 · ecb6348da76a |
| OD185 | 3e453ef865ee | kernel-errno-name-lookup-185 | b0868cf01fcd | 62106/1921/0/0 · ac18921c7d91 |
| OD186 | a920ec4d1014 | kernel-bitmap-complement-186 | 56094b21993c | 113657/3794/0/0 · f10fc78cfaee |
| OD187 | c7ec472fb901 | kernel-fat-alias-checksum-187 | 9e1ff679245e | 43125/951/0/0 · ccc0bdf06a36 |
| OD188 | 40460128d004 | kernel-ata-identify-capacity-188 | a7234c53395b | 45338/955/0/0 · 40c213b784e2 |
| OD189 | e8a607809191 | kernel-ata-disk-naming-189 | cbf9e9cb4833 | 81932/2201/0/0 · 9a332a0f31e3 |
| OD190 | 06c13a4e7176 | kernel-ata-sector-geometry-190 | d96df92b3c61 | 82973/945/0/0 · 4c0e6b702b99 |
| OD191 | bca848e9ff22 | kernel-ata-multiple-count-191 | d4d815625f1d | 111371/1953/0/0 · e15fc8599a69 |
| OD192 | 5d728b2a17cd | kernel-ata-taskfile-address-192 | 58841c9fb573 | 156313/3443/0/0 · b01ced01cebc |
| OD193 | 6d5a42f56122 | kernel-ata-flush-capability-193 | f88a0a4333ba | 82024/266/0/0 · 63c4238d7a8d |
| OD194 | 1c334a46913b | kernel-ata-protocol-classification-194 | f7244bcd63b3 | 72021/315/0/0 · e1bf4828b866 |
| OD195 | 5609a30d6b6b | kernel-ata-diagnostic-capabilities-195 | cf9118a9a75f | 95214/233/0/0 · 920039973601 |
| OD196 | c1f4a50dcee0 | kernel-ata-sata-feature-validity-196 | 6a73a3eb70f8 | 68588/175/0/0 · b2bebf2b1a83 |
| OD197 | cc6afad68774 | kernel-ata-sct-capabilities-197 | 76c29ce79ada | 132481/252/0/0 · 0a54c8e9ff91 |
| OD198 | b726e21576be | kernel-ata-status-returns-198 | 2e987252e037 | 100922/418/0/0 · fea5f53d413e |
| OD199 | e0e958f2f59d | kernel-ata-cache-settings-199 | 7ec8b1f35322 | 148153/170/0/0 · 638b82133d74 |
| OD200 | 1e3cea1b4afd | kernel-byte-case-mapping-200 | beebd5fe6c80 | 67022/166/0/0 · 6668aecdfb02 |
| OD201 | 98129d5da5ed | kernel-count-page-orders-201 | 3275c3664b30 | 55956/174/0/0 · 54578677248f |
| OD202 | 477102a8ac40 | kernel-cpu-identity-fields-202 | 92c677039d6b | 78317/149/0/0 · 2c80d3477f0d |
| OD203 | a057d8d960e4 | kernel-cpu-cache-geometry-203 | c5be26050255 | 124323/152/0/0 · 24636fd04f4a |
| OD204 | 37f4f7283f87 | kernel-cpu-capability-words-204 | 0c80e8b70623 | 121409/159/0/0 · 0ac02c128bf1 |
| OD205 | 8a36a195b4bd | kernel-dentry-type-state-205 | 5c86e7df9055 | 198741/167/0/0 · 617f39ab4f3c |
| OD206 | f0a53e9be8cc | kernel-fs-type-registry-206 | 82d096df3a93 | 405453/692/0/0 · 18777c307309 |
| OD207 | b95a7b943914 | kernel-superblock-statfs-207 | 52d13a9cc2a1 | 588021/1328/0/0 · 1e38ed4e0226 |
| OD208 | 00c3e397cfe8 | kernel-tmpfs-inode-creation-208 | b57b7087955b | 364172/5850/0/0 · dda1739f0f24 |
| OD209 | c1aa06f3db5c | kernel-dcache-directory-cursor-209 | 688599f4a9fc | 519924/1210/0/0 · 8272de7c57d6 |
| OD210 | 70ec23a6e021 | kernel-mount-tree-pathwalk-210 | e92eca9bbbae | 834185/187/0/0 · 88d0507a6ab3 |
| OD211 | 65bdd0f9361d | kernel-devtmpfs-mount-context-211 | d9c39d4bd39f | 919946/201/0/0 · 7614e8786fd1 |
| OD212 | 3c125777367a | kernel-block-device-inode-lookup-212 | 929aa725b8da | 789007/505/0/0 · 94b0e5417ead |
| OD213 | ec37b2660cd3 | kernel-cdev-range-map-213 | 9353dd80a875 | 586728/1976/0/0 · f3fd0791c6dc |
| OD214 | ab5082b86f47 | kernel-hlist-membership-214 | 44c196272970 | 922839/3213/0/0 · 11a17f1313d4 |
| D215 | db74f81d30f9 | kernel-block-capacity-views-215 | a7db623e07f0 | 1721828/4930/0/0 · 57a495c5ff25 |
| D216 | d4b4805b5cd6 | kernel-list-range-dequeue-216 | cbb2c3667c7d | 2152991/3771/0/0 · 72272935a77f |
| D217 | aac6ed240413 | kernel-pci-header-fields-217 | 522770f17858 | 514834/127/0/0 · c3314f23ade2 |
| D218 | de0a3519c60a | kernel-fat-mode-attrs-218 | 34dcb3a025d1 | 392099/462/0/0 · 97c844b52a87 |
| D219 | 10f03c00a907 | kernel-uid-gid-projections-219 | 299336a5d1dc | 230627/469/0/0 · 5a34a8435425 |
| D220 | b66fb134d84a | kernel-nice-priority-scales-220 | 43586e51f037 | 172681/118/0/0 · 94222f59b7f4 |
| D221 | 9810123f7254 | kernel-folio-extent-geometry-221 | 1e92fd7efea2 | 563231/303/0/0 · d35909090da6 |
| D222 | bff88e261b48 | kernel-pci-function-coordinates-222 | 6162a2c185ce | 866918/369/0/0 · 0bf61f3694bb |
| D223 | f87b6085b1a0 | kernel-pending-signal-selection-223 | 62bc7bbd29f8 | 2582941/397/0/0 · 2ccea048c790 |
| D224 | 1031eea0aeac | kernel-fat-first-cluster-fields-224 | 03eb91bfa6d5 | 1593474/417/0/0 · 1610699ef7b1 |
| D225 | edd14796a535 | kernel-signal-mask-word-edits-225 | 44f958b07364 | 1186135/377/0/0 · b84050d1fb73 |
| D226 | 24f58445072b | kernel-workqueue-idle-threshold-226 | bd9fe22ce6c9 | 1721572/338/0/0 · 49286b5fe879 |
| D227 | 4e2486c25b41 | kernel-e820-map-labels-227 | aea4ec745128 | 902952/381/0/0 · c9e509f884dc |
| D228 | 653a77340578 | kernel-clocksource-conversion-span-228 | 3dd9c3427c38 | 1100025/390/0/0 · f63fa756cd49 |
| D229 | bbab61ed8fc5 | kernel-ktime-order-predicates-229 | fd3b4d568a2e | 1270950/397/0/0 · 5da6ab1ea563 |
| D230 | a17d072bca0f | kernel-fat-entry-cursor-230 | 459cf9b5ac2b | 1578730/402/0/0 · 46d728d0b888 |
| D231 | 93e971b89b89 | kernel-vfs-inode-superblock-flags-231 | 9fb8afaa2820 | 1645164/411/0/0 · 8d2acea289e4 |
| D232 | 96d61c257a5b | kernel-pci-root-ops-routing-232 | 850cb82bdc8b | 1386207/4141/0/0 · 239a9e9833bb |
| D233 | 1887885a9b4a | kernel-ata-queue-depth-tags-233 | 907ed5d9a69c | 1738966/500/0/0 · 1cfc0387a14b |

210 个限定 ID 由 I233 的六列原签 L630–839 固定。下表以原 ID、原签行及含尾 SHA 为主键；技术门另给初发文件原范围、键、保序字段数/值 SHA。D233.L39–246 为前 208 项的作者冻结索引，对应 I232.L500–707、AD232.L586–793。第 209、210 条分别在当前独审首签 U233-01 和 R233-01。234 作者给每个 ID 保留六列原值、冻结行、来源及签词和真实末签。对未变项可按精确版本、物理窗、键和短指纹复开同一不可变原物，每个不同原窗只登记一次；确有差量的关联单列。初发根共有 1048 个有序字段，其中 59 份 82 门为 1028，D233 增 20；各原键及关联分别保留原类型、值、顺序、父子、旁证、授权、证据、两个阻断作用与重开条件，零、空值及缺字段各自据实。

| 限定 ID | I233 六列原签行 · 原行 SHA | 本次签词 | 技术门的发布原窗和实际根键 · 有序字段数 / 值 SHA |
| --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 630 · 0f95f8b5259f | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 631 · a5821e81f221 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 632 · 5911157e16e6 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 633 · 8173cbe4121b | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 634 · e987eae0e09a | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 635 · 0f1e8f114869 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 636 · 61446f78b14e | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 637 · 9b5631c26361 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 638 · 8bd3df7ea6e1 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 639 · 1529f446dd60 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 640 · 530786e0a916 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 641 · dccf7eff797f | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 642 · f51e784379ab | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 643 · f417b67d40bc | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 644 · 302b0b6efd0c | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 645 · f20e31b8a73a | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 646 · dd2325fc471d | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 647 · aa25b277cb6d | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 648 · 37ce53fbdc4e | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 649 · 7d03017c20aa | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 650 · d28380d1c435 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 651 · 385cbaede85e | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 652 · 135a2145b9bf | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 653 · 95216192486c | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 654 · fc3500b7bf2c | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 655 · 67ed3fe30271 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 656 · 99addaf120b7 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 657 · bb8b5854ef12 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 658 · 91b601bdd174 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 659 · c50d2538ed06 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 660 · 980a77416b17 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 661 · 9db2458d9263 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 662 · 01310aedcb3c | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 663 · 8c3785a4d09f | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 664 · aaf5acb9e049 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 665 · 5350c950e79e | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 666 · b70b10bfdd42 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 667 · 7686dea56f82 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 668 · a67cf5f94932 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 669 · 0e48da866e7c | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 670 · 4664a5885ceb | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 671 · efee17fca97c | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 672 · 0bcf36dd21f0 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 673 · b360595cf8fd | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 674 · fceca06a0e09 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 675 · e12032af70f7 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 676 · 0cba7e18a37c | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 677 · be3c0eb221e0 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 678 · bf8138c61bf1 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 679 · ce073d68e17d | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 680 · ee7c055490f1 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 681 · 2a07656e3735 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 682 · 2a8b9fceb056 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 683 · 97982b58cb58 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 684 · c6bb9bd99333 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 685 · dc1bc8aeb7e2 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 686 · 897190d13866 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 687 · 8ba226d2a22a | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 688 · 3cf0c8089d3f | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 689 · 1b9d235b3b14 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 690 · 1622df9be674 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 691 · 11de26cfd0a0 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 692 · c459a02051c1 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 693 · ca634518c77b | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 694 · ed019b2dafb2 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 695 · 4bf999ed9945 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 696 · 6f9ba2de3a31 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 697 · 5188607f6f1f | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 698 · 0267c64e5cf0 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 699 · 9e32c53829e1 | 维持技术待证 | OD174.L51-67 /evidence_boundaries/0 · 10 / 8f7f3b7c4389 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 700 · 3763dad833fb | 维持技术待证 | OD174.L68-82 /evidence_boundaries/1 · 10 / dd82110248ee |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 701 · 1f5d2f3eee5f | 维持技术待证 | OD175.L527-546 /evidence_boundaries/0 · 11 / f61fb0ce4690 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 702 · 2c7f5ddbe560 | 维持技术待证 | OD175.L547-562 /evidence_boundaries/1 · 10 / 47066cde47cb |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 703 · 6afb65203e69 | 维持技术待证 | OD176.L474-493 /evidence_boundaries/0 · 10 / 54a253f60c28 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 704 · af3174cf4c65 | 维持技术待证 | OD176.L494-508 /evidence_boundaries/1 · 10 / 8df9cbf6797d |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 705 · fe9a07fbe5e7 | 维持技术待证 | OD177.L841-875 /evidence_boundaries/0 · 11 / 8ca506a36211 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 706 · 238b1eeb653d | 维持技术待证 | OD177.L876-898 /evidence_boundaries/1 · 11 / 9171b2985fd6 |
| MyOS2:178:U178-01 | 707 · bfd693140ea9 | 维持技术待证 | OD178.L472-506 /evidence_boundaries/0 · 12 / 2bd643613bef |
| MyOS2:178:U178-02 | 708 · d6058d132869 | 维持技术待证 | OD178.L507-540 /evidence_boundaries/1 · 12 / 116441e01f78 |
| MyOS2:178:U178-03 | 709 · bf2db4eed24c | 维持技术待证 | OD178.L541-569 /evidence_boundaries/2 · 12 / e72d0750ef4d |
| MyOS2:178:U178-04 | 710 · b5d12feb3e1c | 维持技术待证 | OD178.L570-602 /evidence_boundaries/3 · 12 / bfa745a2b46e |
| MyOS2:179:U179-01 | 711 · ad4931e0c125 | 维持技术待证 | OD179.L733-773 /current_evidence_boundaries/0 · 11 / 4a7a30f5305e |
| MyOS2:179:U179-02 | 712 · ae0353869721 | 维持技术待证 | OD179.L774-814 /current_evidence_boundaries/1 · 11 / 39b9bd87383a |
| MyOS2:180:U180-01 | 713 · 8caec46af360 | 维持技术待证 | OD180.L507-545 /new_technical_items/0 · 11 / 995ce3ec923b |
| MyOS2:180:U180-02 | 714 · cf46765214a1 | 维持技术待证 | OD180.L546-568 /new_technical_items/1 · 11 / e924ed2b54f8 |
| MyOS2:181:U181-01 | 715 · 0d2b424d09d9 | 维持技术待证 | OD181.L799-853 /new_technical_gaps/0 · 12 / 9c8e65a25001 |
| MyOS2:181:U181-02 | 716 · 8f1236492639 | 维持技术待证 | OD181.L854-904 /new_technical_gaps/1 · 11 / c7e1dbd6eae1 |
| MyOS2:182:U182-01 | 717 · ac57c52a71e9 | 维持技术待证 | OD182.L777-793 /new_technical_gaps/0 · 11 / f9f47b6a7550 |
| MyOS2:182:U182-02 | 718 · 2b1f20842ff5 | 维持技术待证 | OD182.L794-809 /new_technical_gaps/1 · 11 / 3d3788020dbc |
| MyOS2:183:U183-01 | 719 · c6cae18cb3c9 | 维持技术待证 | OD183.L736-754 /new_technical_gaps/0 · 11 / 0afb35d5afb4 |
| MyOS2:183:U183-02 | 720 · c57e24c8d8e7 | 维持技术待证 | OD183.L755-770 /new_technical_gaps/1 · 11 / ca4b72d80ce2 |
| MyOS2:184:U184-01 | 721 · 979128e86d09 | 维持技术待证 | OD184.L1088-1098 /new_technical_gaps/0 · 11 / 8606b5863a0a |
| MyOS2:184:U184-02 | 722 · bbaf91e58ded | 维持技术待证 | OD184.L1099-1109 /new_technical_gaps/1 · 11 / 722b5a6623c7 |
| MyOS2:184:U184-03 | 723 · ee44ab2edf61 | 维持技术待证 | OD184.L1110-1120 /new_technical_gaps/2 · 11 / f149f8e51306 |
| MyOS2:185:U185-01 | 724 · c2de894bf3ad | 维持技术待证 | OD185.L1869-1892 /new_technical_gaps/0 · 11 / bb24931b2e8d |
| MyOS2:185:U185-02 | 725 · b803264a0dd0 | 维持技术待证 | OD185.L1893-1908 /new_technical_gaps/1 · 11 / 1d3bf9bb6518 |
| MyOS2:186:U186-01 | 726 · 22115dcca830 | 维持技术待证 | OD186.L3733-3748 /new_technical_gaps/0 · 11 / 59eb2c2532dc |
| MyOS2:186:U186-02 | 727 · 30ed0b017f18 | 维持技术待证 | OD186.L3749-3764 /new_technical_gaps/1 · 11 / e186bf0abdf6 |
| MyOS2:186:U186-03 | 728 · d6e8cec98990 | 维持技术待证 | OD186.L3765-3781 /new_technical_gaps/2 · 11 / 4616ba43d896 |
| MyOS2:187:U187-01 | 729 · 0d0649975578 | 维持技术待证 | OD187.L908-923 /new_technical_gaps/0 · 11 / b663144fe8c9 |
| MyOS2:187:U187-02 | 730 · ef9fa6236492 | 维持技术待证 | OD187.L924-939 /new_technical_gaps/1 · 11 / 35096968716b |
| MyOS2:188:U188-01 | 731 · 34fe81232519 | 维持技术待证 | OD188.L930-940 /new_technical_gaps/0 · 11 / 38f414ec9979 |
| MyOS2:188:U188-02 | 732 · ccf9a4ef49d8 | 维持技术待证 | OD188.L941-951 /new_technical_gaps/1 · 11 / d2ef394cb780 |
| MyOS2:189:U189-01 | 733 · 1aa88dfd4669 | 维持技术待证 | OD189.L2126-2160 /new_technical_gaps/0 · 11 / 637a16f5c419 |
| MyOS2:189:U189-02 | 734 · c8ef9fc306f9 | 维持技术待证 | OD189.L2161-2189 /new_technical_gaps/1 · 11 / 5f438cc55ea1 |
| MyOS2:190:U190-01 | 735 · 1d2003b9bdde | 维持技术待证 | OD190.L913-928 /new_technical_gaps/0 · 11 / b8d34f9f2787 |
| MyOS2:190:U190-02 | 736 · 21169ad52492 | 维持技术待证 | OD190.L929-943 /new_technical_gaps/1 · 11 / 140f472a0385 |
| MyOS2:191:U191-01 | 737 · 4e1e563153c0 | 维持技术待证 | OD191.L1920-1936 /new_technical_gaps/0 · 11 / bb9c87e3c93e |
| MyOS2:191:U191-02 | 738 · ce72e2b459aa | 维持技术待证 | OD191.L1937-1951 /new_technical_gaps/1 · 11 / 5e438a401f48 |
| MyOS2:192:U192-01 | 739 · 8c7ac72b6d3d | 维持技术待证 | OD192.L3353-3399 /new_technical_gaps/0 · 11 / 27fa5756e9f5 |
| MyOS2:192:U192-02 | 740 · 18525012806f | 维持技术待证 | OD192.L3400-3434 /new_technical_gaps/1 · 11 / a6d53dc8e1b7 |
| MyOS2:193:U193-01 | 741 · df10fcc180bc | 维持技术待证 | OD193.L266 /new_technical_gaps/0 · 11 / 7706402024c7 |
| MyOS2:194:U194-01 | 742 · 0c7a666779cf | 维持技术待证 | OD194.L315 /new_technical_gaps/0 · 11 / 490b3f3690c5 |
| MyOS2:195:U195-01 | 743 · a3b7875198f2 | 维持技术待证 | OD195.L233 /new_technical_gaps/0 · 11 / a0cc8aa31ed4 |
| MyOS2:196:U196-01 | 744 · f070fdb65e5e | 维持技术待证 | OD196.L175 /new_technical_gaps/0 · 11 / aedf8ebdd52e |
| MyOS2:197:U197-01 | 745 · b273b1af4a19 | 维持技术待证 | OD197.L252 /new_technical_gaps/0 · 12 / e8ee4ff11fdf |
| MyOS2:198:U198-01 | 746 · fbd97069273f | 维持技术待证 | OD198.L418 /new_technical_gaps/0 · 14 / 2513944c48ee |
| MyOS2:199:U199-01 | 747 · f254ebe42cca | 维持技术待证 | OD199.L170 /new_technical_gaps/0 · 13 / 343279a3e580 |
| MyOS2:200:U200-01 | 748 · 38ef01a9e123 | 维持技术待证 | OD200.L166 /new_technical_gaps/0 · 9 / 8b256f7bd3bd |
| MyOS2:201:U201-01 | 749 · 90dd0b245085 | 维持技术待证 | OD201.L174 /new_technical_gaps/0 · 10 / 14e2fa89b303 |
| MyOS2:202:U202-01 | 750 · afb07d25305e | 维持技术待证 | OD202.L148 /new_technical_gaps/0 · 9 / 29f61b4e34aa |
| MyOS2:203:U203-01 | 751 · d04cfb8a91fd | 维持技术待证 | OD203.L152 /new_technical_gaps/0 · 11 / 0bbd90029865 |
| MyOS2:204:U204-01 | 752 · 7a2d9b427d80 | 维持技术待证 | OD204.L158 /new_technical_gaps/0 · 12 / 1a4c5948d3ad |
| MyOS2:205:U205-01 | 753 · 668c3703ef6d | 维持技术待证 | OD205.L167 /new_technical_gaps/0 · 12 / 61720fa0d28d |
| MyOS2:206:U206-01 | 754 · 45a5b72d7835 | 维持技术待证 | OD206.L683 /new_technical_gaps/0 · 12 / c32441ab899a |
| MyOS2:207:U207-01 | 755 · a459a8d192c2 | 维持技术待证 | OD207.L1209-1328 /new_technical_gaps/0 · 10 / 6845e27c2a60 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 756 · 0d1e7b71558d | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 757 · dc527096e519 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 758 · a96fb9abfec5 | 维持已闭 | 见本条六列原签 |
| MyOS2:208:U208-01 | 759 · ac5a78ced83b | 维持技术待证 | OD208.L5841 /history_records/129 · 10 / d33f818b71f6 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 760 · d8235e7d8c22 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 761 · 078c45c18317 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 762 · df6ac69326e6 | 维持已闭 | 见本条六列原签 |
| MyOS2:209:U209-01 | 763 · 9435655bea51 | 维持技术待证 | OD209.L1210 /new_technical_gaps/0 · 9 / f1b39a7eff9f |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 764 · 1c302a89c44a | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 765 · b3982e073ee5 | 维持已闭 | 见本条六列原签 |
| MyOS2:210:U210-01 | 766 · a1f54a7c6777 | 维持技术待证 | OD210.L187 /new_technical_gaps/0 · 10 / 004ea9dcd936 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 767 · 2bf359cb662f | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 768 · 7ea8b7021bc3 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 769 · be0f5c19d24c | 维持已闭 | 见本条六列原签 |
| MyOS2:211:U211-01 | 770 · ed52a45c3de9 | 维持技术待证 | OD211.L201 /new_technical_gap · 10 / 8c43b93fa768 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 771 · f75d157e126e | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 772 · 10ffc6c67e39 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 773 · 62aac6a05be3 | 维持已闭 | 见本条六列原签 |
| MyOS2:212:U212-01 | 774 · 8aeddab82116 | 维持技术待证 | OD212.L505 /new_technical_gap · 11 / fa51fb59e969 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 775 · a67e4943851c | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 776 · 6731f899831b | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 777 · 970321455b39 | 维持已闭 | 见本条六列原签 |
| MyOS2:213:U213-01 | 778 · f84016437955 | 维持技术待证 | OD213.L1976 /new_technical_gap · 10 / db310495dc9a |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 779 · d2a8fd6c22ed | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 780 · 0bc6559d7a53 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 781 · f1b0190a0f18 | 维持已闭 | 见本条六列原签 |
| MyOS2:214:U214-01 | 782 · 76b633edee33 | 维持技术待证 | OD214.L3200 /new_technical_gap/gates · 10 / 79308c4196e0 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 783 · b21c890efa0f | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 784 · 94467418ba70 | 维持已闭 | 见本条六列原签 |
| MyOS2:215:U215-01 | 785 · 09ff4d09958e | 维持技术待证 | D215.L4917 /new_technical_gap/gate · 10 / b66822d9a2f5 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 786 · ac3419caeaa8 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 787 · acac3959b11d | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 788 · 5b2d7e111470 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 789 · b606e9c93b14 | 维持已闭 | 见本条六列原签 |
| MyOS2:216:U216-01 | 790 · 67ad15688515 | 维持技术待证 | D216.L3735 /new_technical_gap · 11 / 7b4d3df48b24 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 791 · cf82ac1f40f6 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 792 · fc7155fd85c3 | 维持已闭 | 见本条六列原签 |
| MyOS2:217:U217-01 | 793 · 618135cf4d02 | 维持技术待证 | D217.L117 /new_technical_gap · 14 / 60fb208fa4f6 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 794 · db2124ccdd5d | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 795 · 6f001f0e4975 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 796 · c9de2ad16b8e | 维持已闭 | 见本条六列原签 |
| MyOS2:218:U218-01 | 797 · 17c0a625fdea | 维持技术待证 | D218.L461 /new_technical_gap · 15 / a4b5f1e9db81 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 798 · c911a6c434b7 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 799 · 44c03be71f2a | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 800 · 3d06f4257e23 | 维持已闭 | 见本条六列原签 |
| MyOS2:219:U219-01 | 801 · dc1fb2a9cded | 维持技术待证 | D219.L469 /new_technical_gap · 15 / 867cf2a232e8 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 802 · 1f4ee18f8372 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 803 · 2e066cd736b3 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 804 · 27904bcaa6e0 | 维持已闭 | 见本条六列原签 |
| MyOS2:220:U220-01 | 805 · 5593bfc9533a | 维持技术待证 | D220.L118 /new_technical_gap · 15 / a315c367aeaf |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 806 · c01aaa846677 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 807 · c2b97959824b | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 808 · 4584b71cfdf7 | 维持已闭 | 见本条六列原签 |
| MyOS2:221:U221-01 | 809 · ed7a6bf239a9 | 维持技术待证 | D221.L302 /new_technical_gap · 20 / 6f925db0a783 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 810 · 18c3087fcab6 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 811 · f786986d1010 | 维持已闭 | 见本条六列原签 |
| MyOS2:222:U222-01 | 812 · 94e088f897af | 维持技术待证 | D222.L367 /new_technical_gap · 20 / a6084042f26a |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 813 · 5d998201da8c | 维持已闭 | 见本条六列原签 |
| MyOS2:223:U223-01 | 814 · 23e26972ed58 | 维持技术待证 | D223.L395 /new_technical_gap · 22 / 05a2b4941f9f |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 815 · 2519ff1e3fdb | 维持已闭 | 见本条六列原签 |
| MyOS2:224:U224-01 | 816 · f81750ceb659 | 维持技术待证 | D224.L416 /new_technical_gap · 22 / 73074900d600 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 817 · 0a44c502ac28 | 维持已闭 | 见本条六列原签 |
| MyOS2:225:U225-01 | 818 · 821dc0e90bad | 维持技术待证 | D225.L40 /new_technical_gap · 22 / 1084b4edd2c7 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 819 · 84c91d594d83 | 维持已闭 | 见本条六列原签 |
| MyOS2:226:U226-01 | 820 · 4f429eb40df0 | 维持技术待证 | D226.L43 /new_technical_gap · 22 / 211c5fea6056 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 821 · 125b6c5a4c5f | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 822 · a146b637670b | 维持已闭 | 见本条六列原签 |
| MyOS2:227:U227-01 | 823 · 281678944edc | 维持技术待证 | D227.L41 /new_technical_gap · 20 / 9251654122be |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 824 · c645ecb7f52e | 维持已闭 | 见本条六列原签 |
| MyOS2:228:U228-01 | 825 · 40b63d6c71a2 | 维持技术待证 | D228.L43 /new_technical_gap · 20 / 03c696df0804 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 826 · 312ccfd6db04 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 827 · 8b7fc844ee16 | 维持已闭 | 见本条六列原签 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 828 · e09c1800eb16 | 维持已闭 | 见本条六列原签 |
| MyOS2:229:U229-01 | 829 · 2043eee89561 | 维持技术待证 | D229.L44 /new_technical_gap · 20 / b09ec91bb14f |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 830 · 3a416b38c4b6 | 维持已闭 | 见本条六列原签 |
| MyOS2:230:U230-01 | 831 · 83409a52c71b | 维持技术待证 | D230.L43 /new_technical_gap · 20 / 0055965cf4e1 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 832 · 04333b6ae4e6 | 维持已闭 | 见本条六列原签 |
| MyOS2:231:U231-01 | 833 · 88e221aa89bb | 维持技术待证 | D231.L44 /new_technical_gap · 20 / 2e93a17c455e |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 834 · 3605f0063ea6 | 维持已闭 | 见本条六列原签 |
| MyOS2:232:U232-01 | 835 · e83ff09de01d | 维持技术待证 | D232.L39 /new_technical_gap · 20 / b5d39ecf57b4 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 836 · 5904b76843b0 | 本次签闭 | 见本条六列原签 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 837 · 92cbb0d084b1 | 本次签闭 | 见本条六列原签 |
| MyOS2:233:U233-01 | 838 · 9c9eb75e5121 | 本批新增技术待证 | D233.L460-480 /new_technical_gap · 20 / 940ec51ef5c9 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 839 · 086e2746ccc5 | 本批新增开放文档 | 见本条六列原签 |

独审 233 的具名末签 I233.L896 含尾 168/1/0/0 · 98229210bda6，六列全窗含尾 28837/210/0/0 · f5105615c567。冻结/审后台账从 I233.L605–621 逐批复开 216–232，233 另列 124/2/83/209 → 126/1/83/210。217 首次 G00 与读完的实际先后见 AD217.L189，218 起按 AD218.L214 先实读及另次确认，再由作者取得首次 G00。

旧 R231-01 漏五格的切片及原签见 I233.L438–447，仍闭。I233.L292–394 保有 R232-01 的 100 个属性映射和原方向，旧值、实际左侧属性、箭头、原始案与末级索引回 D233.L440。B223、B224、B226 和 224 修 223 的属性名称与冻结的 case_ 记法原样分列；补丁旧边 L1/L4 与实箭头 L1_R223/L4_R223 分开。I233.L398–417 和 D233.L446–450 保有 R232-02 的 C302.L431 精确单行、L431–433 原宽窗、两份冻结消费源以及 D00-232 的另签。不可将已闭文档改为本批开放项。

| 原批 | A 原格窗 · SHA | B 箭头及原属性窗 · SHA | 原三样 | 每图全量 · 三样 |
| --- | --- | --- | --- | --- |
| 223 | A223.L48-126 · d86f97f6a5ad | B223.L57-145 · c9ff5a3e23fa | N03/N06/N08 | 72/32/40/32 · 27/12/15/12 |
| 224 | A224.L50-128 · 56d37c177e4b | B224.L58-146 · 1e1c6911f992 | C03/C05/C08 | 72/36/36/36 · 27/13/14/13 |
| 225 | A225.L45-123 · 54d0b343006f | B225.L44-132 · 829ada72ed37 | S02/S05/S08 | 72/30/42/30 · 27/11/16/11 |
| 226 | A226.L55-152 · 68fc91667d4b | B226.L52-160 · fe2145bdf024 | P02/P04/P05 | 90/54/36/54 · 30/19/11/19 |
| 227 | A227.L61-187 · 062c80164c8b | B227.L52-186 · 1f4970f19188 | V02/V04/V06 | 120/54/66/81 · 45/25/20/44 |
| 228 | A228.L66-152 · f4ddb727ed82 | B228.L52-141 · e6571adaf476 | V02/V03/V06 | 80/61/19/61 · 30/23/7/23 |
| 229 | A229.L71-199 · 32b41c81618f | B229.L65-207 · 4511a9d1409b | V01/V02/V03 | 120/95/25/125 · 36/29/7/39 |
| 230 | A230.L55-233 · 6cbc25edd492 | B230.L39-220 · 5797ef285347 | V01/V03/V05 | 168/74/94/81 · 42/19/23/22 |
| 231 | A231.L58-186 · 89f72fdff0e0 | B231.L59-190 · d75858b36b36 | V04/V06/V10 | 120/75/45/75 · 36/23/13/23 |
| 232 | A232.L53-211 · 2d9617a111a0 | B232.L38-202 · 1ec613787eeb | V04/V07/V08 | 150/60/90/60 · 45/20/25/20 |
| 233 | A233.L61-200 · 44b35ce14027 | B233.L48-190 · d682e59eb4c8 | V02/V03/V08 | 130/59/71/59 · 39/21/18/21 |

224 修 223 原补丁另取 A224.L132–154、B224.L154–172，分别为 fd360627b49d、cbf73d19b242。补丁 16/12/4/12、三样 6/5/1/5，合成 223 为 72/32/40/32、三样 27/12/15/12。每个历史图保留案、边、方向、真实源键、全量与三样的读值条件，已改正的四组用 D233.L440 直接映射。其余各批原始出处可从 D233.L425、426 的每组原版和窗口打开。

最近的 A233 中边定义 L35+j，Vii/Ejj 对应原格 L61+14(i−1)+j，i、j 从 1 计。B233 的第 j 个箭头 L48+11(j−1)，其第 i 案实际 case_Vii 属性再加 i。两图摘要/原签各 L33/34。本人分别打开 130 个实际 YAML 格及对应 130 个 DOT 属性，对比原方向与遍历。固定三样 V02、V03、V08 各图 39/21/18/21。D233.L37、498、499，FIRST233 的 /graph_origins，以及 T233/E233/M233 的已签消费入口须各按真实字段另记。U233-01 的 D233.L460–480 原根含尾 3e204b809a49、有序20键值 940ec51ef5c9，属作者首时 11:00:55.073221，文件签时 11:02:03.722653。FIRST233.L46/47 与 D233.L487/488 各依实际键保留 C303.L338 精确单行及原宽窗 C303.L338–340。

## 第 234 批技术待证的独立门槛

从第 234 批普通字字段模型推及实际 PCIe 设备能力记录，须由 Owner 另授指定构建及同一设备同一采集时点的观察范围，并有该次能力起点与字角色、适用位置的原始 DWORD、实际直接消费者的入参类型与结果，以及该结果对应的偏移、长度或标识用途原证。

作者先按 83 个原门各自的授权、所需证据、重开条件比较新主张。重点比较 182 的 PCI 类识别、217 的配置头与空间长度、222 的功能位置、232 的根表路由、233 的 ATA 设备队列与端口槽。按实际重合归原 ID。确有独立缺证才在两张本批图签定后按首次发生时点新登，记录规范身份、原生实例、实际客户端及档位、UNATTESTED、本地上海时间、权限、证据、有界模型及实证推断的分别阻断、作者未闭、原图各三样和逐门比较。新门的授权取本节前一段实质句独占物理行，含尾度量、路径、类型值、直接消费键另存。正文宽窗是另一个索引。先冻 A/B，再取实签两图，必要时签首笔，再签 D、T/E、最后 M，各记录自身签时。若本批无独立新门记 0；任何变化均实计，不能预先加一。作者维持全部继承技术状态。

## 六件、发表前提与回读

在 X17 另派且作者取得首次 G00 后，六件才可在 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/ 新增。

| 文件 | 可从实物验收的内容 |
| --- | --- |
| MANIFEST.md | 最后具名签定。核另五件实际 Blob、SHA、签名行、时点与取用键。列 A/B 两组各三样、D 的单项和汇总状态、分支双证、启动原引及全件 P6。 |
| kernel-pcie-extended-capability-headers.md | 面向维护者解释 NEXT 与长度、三种 ID 和实际字段角色，用十案说明数据来源、原像和定型终点。实读已签 A/B/D 的真实消费键。 |
| facts-and-boundaries.yaml | A 正推十案十四边，逐边逐案 140 个独立可解 YAML 格、两级计数和原三案。真实签时及原始字段单列。 |
| kernel-pcie-extended-capability-headers-paths.dot | B 以输出原位倒推十案，用十四条实际箭头及 140 个原属性表达方向、原像与缺席。逐格恢复后可核全部与抽样。 |
| deferred-findings.yaml | D 单列 210 条前签、83 门原根、60 个出处和各自原署名。R233-01 补两版、28 个窗/34 处及 1518 复算；D00-233 单列待独审，附当时技术首笔或 0。 |
| evidence.md | E 核实十个 P2 定义内的单行、含尾指纹、作用和实引计数。各自回读 A/B 原三案及 D 签定的补正键。 |

1. X17 独立核本轮裁定、检查点、304 同一实际发表版、真实 G04、在途、锁、授权、后决与零业务写者，再另派作者。作者须先在自己的本机私有原处留阅读进度，逐段实读并另次确认 28 项规约、同一已发表的 AD233 含 I233 全文、K233、304 和各席实物。作者本人在末段另次确认后首次 G00。各席压缩恢复的首操作须只读核进度、最后完整原生返回、最新后决和真实断点，结果独立返回。实读、原顺序及真实首时各自留证。
2. G00 由实派作者核四个完整 ref、预期 parent、所有旧非树项、目标目录空、旧端停笔、零写者及锁。按两 PR 的正文、issue、reviews、行评逐页至空，保留旧评论四字段、原回执唯一和旧正/负标记。固定文档检索加列发令合同和新三件的自引用。G01 按固定原件、实际字节、十个定义、近期相邻主题及历史直接原键取证。
3. G02 按本合同形成 A/B、独立首笔（如有）、D、T/E、M。G03 从六个实际成品重新解析，独立做 140×2 格、两张三样、逐件源版/原窗/键、R233-01 与 D00-233、原签及 P1/P6 自检。每件写完整任务标识、本人规范身份、真实 UUID、产生者、客户端/档位/认证、上海签时、证据类型、状态、固定版本、输入、开放问题和实际消费索引。DOT 用可解析行注释。图键、范围、字节和类型值从本件所取的原物核回。
4. P9 项 1/2/3/4/5/7/8/9/11/13 逐项核 P1、锚在有名定义、路径与行、实引计数、分支双证/启动引文、真实符号、范围及十槽齐全。P6 的 verified_claims、quotes_reconfirmed、downgraded_to_inferred 三项用实际整数，m+k=n，各件和合计分列。第 6/10/12 项据实说明外部技术断言、代码差分及常规文件交付的适用情况。P7 保留缺证，P8 冻结原件。P13 用本人当时原生计数。P1 核私有路径、凭据及连续四十位十六进制。所有公开稿具名。规定的核验方式为固定源码与已授权原件的普通静态读证，项目运行、完整本地 P9 均 NOT_RUN。
5. X17 依据 63 号以 expected-head 与 force=false 唯一发表六件。G04 查父、六件新增及旧对象、活动/固定 Contents 或原始响应、API Blob、PR16/17 至空页、旧页不可变字段、唯一回执与精确标记。作者本人另次回读 G04 并签 STOP_WRITING 后才另派独审。独审自行核两模型、原图、史项、P2/P6、R233-01、D00-233 与本批技术及文档判词，X17 采纳后与后继合同同轮发表。暂态差错先查原笔成效，按 63 号的初次加 10/20/40 秒及 Retry-After 处理，留下实等、发生次序、原 head 与回读。遇未知改动，查对应原笔。

### 分支与启动原证

比较以 refs/remotes/origin/time、refs/remotes/origin/master、历史检出 HEAD 各自完整身份取文件。FLAGS 与 PANIC 各自对 TIME/HIST、DIRECT/HIST 按“现行在现版、旧行在旧版、旧行在现版、现行在旧版”全行计数，均为 1/1/0/0。本表显示含 TAB/LF 的 JSON 字符串。作者在自己 G00 后重查。

| 组 | 固定文件与行 | Blob / 整件 SHA | 原行（JSON） | 含尾度量 · SHA | 上海完成时刻 |
| --- | --- | --- | --- | --- | --- |
| FLAGS | [mykernel/scripts/options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | 6019436417ad / 67d64e8ae02f | <code>"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"</code> | 42/1/0/1 · cbbe2a0a6613 | 2026-12-26T11:37:12.685432+08:00 |
| FLAGS | [mykernel/scripts/options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | 6019436417ad / 67d64e8ae02f | <code>"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"</code> | 42/1/0/1 · cbbe2a0a6613 | 2026-12-26T11:37:12.685432+08:00 |
| FLAGS | [mykernel/scripts/options_flags.cmake L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) | 69f129d529fe / fb42dce04a4a | <code>"\t-m64 -mcmodel=large -fPIE \\\n"</code> | 29/1/0/1 · c507a180ec1d | 2026-12-26T11:37:12.685432+08:00 |
| PANIC | [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | 2e9d5b195559 / 08104a5fa836 | <code>"\tthis_cpu = smp_processor_id();\n"</code> | 32/1/0/1 · fbc05cdd7f27 | 2026-12-26T11:37:12.698496+08:00 |
| PANIC | [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) | 2e9d5b195559 / 08104a5fa836 | <code>"\tthis_cpu = smp_processor_id();\n"</code> | 32/1/0/1 · fbc05cdd7f27 | 2026-12-26T11:37:12.698496+08:00 |
| PANIC | [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) | a66882bf491d / 45f2862ffa29 | <code>"\tthis_cpu = raw_smp_processor_id();\n"</code> | 36/1/0/1 · 274d8814828a | 2026-12-26T11:37:12.698496+08:00 |

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

CONV　196/1/0/0 · 35a326e1d050。[agent-workspace/conventions.md L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

PROTO　61/1/0/0 · face5cd8d85d。[agent-workspace/tasks/00-gpt-task-protocol-v2.md L22](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

RETRY　289/1/0/0 · 5b7332ae86e9。[agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74](https://github.com/08822407d/MyOS2/blob/54addc3422bf/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

M 的 startup_selfcheck_quote 用直接 master 的 CONV 原句，read_channel 写实际渠道。PROTO 和 RETRY 分别登记各自确切版本与原行。下一批的实际签时、发布 commit、PR 回执号和运行情况由其原实例据实登记。

## 本人实读与设计签署

本席实读 28 项，13 组先返回后另次确认。末组原生序号 100，终段确认序号 105，私人读账指纹 795c1dd22c53。规约原件按逻辑文件名及版本复开。本批模型以现有订阅可见配置为准。

| 项 | 固定版本及逻辑文件 | 实读行 | 全文 / 实读 SHA | 完整返回序号 |
| --- | --- | --- | --- | --- |
| 1 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 40,45,50 |
| 2 | 54addc3422bf · agent-workspace/README.md | L1–52 | 3eacc59b473a / 3eacc59b473a | 50,55 |
| 3 | 54addc3422bf · agent-workspace/conventions.md | L1–63 | 78cf52c177ed / 78cf52c177ed | 55 |
| 4 | 54addc3422bf · agent-workspace/tasks/00-gpt-task-protocol-v2.md | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 55 |
| 5 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | L1–108 | 87611ad53e68 / 87611ad53e68 | 55 |
| 6 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 55,60 |
| 7 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | L1–45 | 3c4665950f27 / 3c4665950f27 | 60 |
| 8 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | L1–79 | a60f26834a71 / a60f26834a71 | 60 |
| 9 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | L1–68 | 4170527390d2 / 4170527390d2 | 60 |
| 10 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 60 |
| 11 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | L1–65 | 256e51a561a5 / 256e51a561a5 | 60 |
| 12 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | L1–68 | 94610f2cbccc / 94610f2cbccc | 60,65 |
| 13 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | L1–140 | b48ecd092860 / b48ecd092860 | 65 |
| 14 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | L1–59 | 078c013e797e / 078c013e797e | 65 |
| 15 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | L1–67 | 15df133f06ce / 15df133f06ce | 65,70 |
| 16 | 54addc3422bf · agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | L1–122 | 5663f6a293fe / 5663f6a293fe | 70 |
| 17 | 016ab9422da4 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | L1–17 | 747381e11a89 / 747381e11a89 | 70 |
| 18 | 590e4eb16508 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | L1–35 | d93ef66c34dc / d93ef66c34dc | 70,75 |
| 19 | 590e4eb16508 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | L1–33 | 2895ff5b585b / 2895ff5b585b | 75 |
| 20 | b234c6c91a2e · current/behavior-guidance-entry.md | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 75 |
| 21 | b234c6c91a2e · agent-guidance/model-registry.md | L1–94 | d028276fd654 / d028276fd654 | 75,80 |
| 22 | 273f02080353 · README.md | L1–44 | 6470d9888f7e / 6470d9888f7e | 80 |
| 23 | 273f02080353 · commands/receive-mnemosyne-handoff.md | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 80 |
| 24 | 273f02080353 · current/human-approved-spec.md | L186–205 | 6565dda20b88 / 2bdde7d5727a | 80 |
| 25 | 273f02080353 · notes/registries/project-research-display-name-registry-v0.1.md | L445–595 | 44623fc0b5cd / cac638b16b60 | 80,85 |
| 26 | 590e4eb16508 · 07-review-kit.tar.gz!README.md | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 85 |
| 27 | 590e4eb16508 · 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 85 |
| 28 | 590e4eb16508 · 07-review-kit.tar.gz!FULL-RULES.md | L1–572 | c875594cc212 / c875594cc212 | 85,90,95,100 |

| 角色原件 | 实读物理行 | 含尾 SHA | 本人完整返回序号与 UTC |
| --- | --- | --- | --- |
| C303 | L1–240 | 7033f47d8db6 | 121 · 2026-12-26T03:27:43.907Z |
| C303 | L241–446 | 0e94aadc3a59 | 127 · 2026-12-26T03:27:49.383Z |
| AD232 | L1–390 | bb78cc153ce5 | 132 · 2026-12-26T03:27:51.295Z |
| AD232 | L391–760 | 79718f148f3e | 137 · 2026-12-26T03:27:53.274Z |
| AD232 | L761–1044 | cb95ae6c572c | 142 · 2026-12-26T03:27:55.586Z |
| K232 | L1–187 | c7d6b3af662e | 127 · 2026-12-26T03:27:49.383Z |
| I233 | L1–300 | 95902b8d6025 | 170 · 2026-12-26T03:29:20.676Z |
| I233 | L301–610 | f7dd9edb3265 | 175 · 2026-12-26T03:29:22.562Z |
| I233 | L611–896 | d91b4166322e | 180 · 2026-12-26T03:29:24.402Z |

本席签前本人原生 token_count 序号 390，UTC 2026-12-26T03:37:11.534Z，事件行去尾 SHA a2aca5dce3b6。依次列输入、其中缓存、输出、其中推理、合计。累计 7169728/6758382/33150/4893/7202878，该次 207828/202358/127/69/207955，截至该笔单次输入峰值 239511，所报窗口 258400。

合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-234　01a2b062-d07a-7713-956c-8c742c504ad7　gpt-6.2-astra / max　UNATTESTED　2026-12-26T11:37:14.803630+08:00（上海）。
