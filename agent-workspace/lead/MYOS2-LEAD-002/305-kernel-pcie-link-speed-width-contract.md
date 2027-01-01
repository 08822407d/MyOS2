---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235
batch: 235
contract_number: 305
phase: 2
record_type: kernel_pcie_link_speed_width_contract
evidence_class: 固定头文件、普通标量、已发表原字节与具名独审
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-235
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-235
designer_task_id: 01a2b094-d979-7333-9fb8-604f58c27f33
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T12:37:21.475891+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 18df5fdb3297
preceding_release: 32f69d0dab5a
adopted_review_sha256_short12: 77d35209fa8d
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
next_available_author_sequence: 95
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/drivers/pci/pci.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-ata-queue-depth-tags233-reviewed-pcie-extended-capability-headers234.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/evidence.md
- 第 234 批独审原件、首退原笔、独审回单、主线采纳、执行双回读和作者停笔
- U234-first-record.json
- R234-01-first-review.json
- 表列 61 份初发文档、84 门根对象、原图和 212 条具名签词
- 工作令与 28 项本人已确认的实际规范
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
source_versions: 原件表含固定版本、Git Blob 和实际 SHA-256 短12。AD234 待本轮发表后绑定真实提交及内外偏移。
source_ranges: 物理行自 1 计，含两端和原行尾。类型值按保序紧凑 UTF-8 JSON，原字节另计。
open_questions:
- R234-01 的五个前审指针与 D00-234 分别待独立签闭。
- 84 个技术门逐项依自身授权、证据和重开条件保留。
- 235 待 X17 发表回读后另派。实际链路能力、协商状态及消费用途须另有原证。
---

# 305　PCIe 链路速率与宽度的离线解读

第 235 批回答一个维护问题：给定一组带有寄存器角色的数值，哪些速率是能力声明，哪一档是当前状态，链路宽度和驱动枚举各自怎样读。两个标量的速率码 3 表示 8 GT/s，向量值 3 只有一个已命名位，对应 2.5 GT/s。合同在十一案中同时检验三类输入、两项可判的一致性关系和缺少输入时的结果。所有数值都是题给样例。

## 上批裁定与本批权限

Owner 在 MYOS2-A-X17 原生轮 01a2afdb-b5a9-7420-8285-46916593c667 直接授权“你继续推进下一个5批任务。” 本席核到原消息序号 3806，UTC 2026-12-26T00:59:01.477Z，截至上海 2026-12-26T12:37:21.475852+08:00 未见该轮后的直接用户变更。X16 原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 给出每五批推进、每二十批交接、至 300 或提前全部完成的节奏。工作令第 30、31 条，阶段 2，现有订阅。X17 01a291e4-a608-7b33-b178-45ff34624829 是唯一协调、采纳和发表者，客户端 gpt-6.3-astra / ultra，实际后端 UNATTESTED。

234 作者 MYOS2-LEAD-002-CODEX-EXEC-94，01a2b072-6d4b-7f93-9377-9a12ebbeba23，gpt-6.2-sol / max。独审 MYOS2-LEAD-002-CODEX-REVIEW-234，01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0，gpt-6.2-astra / max。双方 UNATTESTED。X17 采纳技术 PASS_BOUNDED_SOURCE_MODEL、正式 RETURN_DOCUMENTATION。234 的 P6 作者与独审各 10/10/0。R233-01 已签闭，D00-233 另签闭。R234-01、D00-234 各自开放。U234-01 已正式首登。234 作者冻结 126/1/84/211，审后 127/1/84/212；四数依次为已闭文档、开放文档、技术待证、限定 ID 合计。

实发提交 18df5fdb3297 的唯一父是 1887885a9b4a。原 2728 个非树项保留，新增六件 2742766 字节，现 2734 项。活动与固定 Contents、原始响应体及 API Blob 已按原回读核同。PR16 的 issue 评论、reviews、行评各页为 71/0、1/0、0。PR17 为 100/100/100/100/70/0、30/0、0。G00 正/负为 767/2124，执行 G04 为 768/2123。X17 于上海 12:01:20 回读，作者 12:02:43 独立回读、12:03:44.063583 停笔。原回执 [第 234 批执行交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8084036742)。

X17 同轮发表 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md、agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-extended-capability-headers234-reviewed-pcie-link-speed-width235.md 和 agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md。实际 G04 前为本窗 3/5、本代 13/20、X17=13，三件发表回读后才为 4/5、14/20、X17=14。235 属本窗最后一批，另派前作者及独审 UNASSIGNED，下一可用作者序号 95，首个 G00 NOT_TAKEN，首项未发起，结果目录未建，业务写者 0。235 裁定、检查点与 236 合同同轮回读后计 5/5、15/20、X17=15，停在 236 作者前等 Owner。若仍有任务，240、260、280 全部落盘和回读后交接，300 或提前全部完成即止。历史 C12=9、C13=1、X14=22、X15=10、X16=20。

## 固定版本与选题查重

T 为 time @ a039d9803ade，直接 master @ 265f8a5a04cd，历史 master @ e8e60cd19540。主线及执行路径分别以 agent-workspace/lead/MYOS2-LEAD-002/ 和 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 起始。B/LF/CR/TAB 为原字节数及三种字符计数。短 SHA 为 SHA-256 前十二位，Blob 单列。

| 原件 | 固定版 | 逻辑原件或包内定位 | Blob | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- |
| REG | a039d9803ade | mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | 61841/1136/0/2973 · 2b63a298f700 |
| DEV | a039d9803ade | mykernel/include/linux/device/pci.h | ea7f708f9879 | 105777/2815/0/5672 · 775cc51862f7 |
| DRV | a039d9803ade | mykernel/drivers/pci/pci.h | 838b762151d2 | 28252/822/0/1120 · ad143ff74cdd |
| YT | a039d9803ade | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f | 906/41/0/79 · e169e4f1c4f8 |
| UX | a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 | 874/38/0/53 · 99eec9bd74a3 |
| C304 | 32f69d0dab5a | agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md | 00f50aa9ad50 | 78879/643/0/0 · 4d3ea4de1438 |
| AD233 | 32f69d0dab5a | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md | 21670cf4c61f | 111331/983/0/0 · 0e9dc9ff6c2b |
| K233 | 32f69d0dab5a | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-ata-queue-depth-tags233-reviewed-pcie-extended-capability-headers234.md | 762768e4f359 | 13204/187/0/0 · b14321c6a934 |
| I233 | 32f69d0dab5a | AD233 的 L88–983，起始字节 3887（从零计） | 7ce1ce36f393 | 107444/896/0/0 · 93ca053352bc |
| I234 | 234 具名原审 | 同轮 AD234 中逐字嵌入的 787 行 | 34f802e3bbd3 | 86539/787/0/0 · 77d35209fa8d |
| FIRST234 | 234 首笔 | U234-first-record.json | 25490d8749b2 | 294866/10563/0/0 · 8fa8ad22c8c9 |
| R234FIRST | 234 首笔 | R234-01-first-review.json | ebcdb4e30273 | 4758/174/0/0 · 23e6d2b65c72 |

第 234 批六件均从执行提交 18df5fdb3297 的 kernel-pcie-extended-capability-headers-234/ 直接打开。下列签行是相应实物的独立签名，包含实际文件名、签署人、时间与客户端。

| 代号 | 文件 | Blob | B/LF/CR/TAB · SHA | 原签行 · 行 SHA | 上海签时 |
| --- | --- | --- | --- | --- | --- |
| M234 | MANIFEST.md | e2bf295a16e6 | 132129/72/0/0 · 97141385954e | L48 · 6cad3113da16 | 2026-12-26T11:57:55.271761+08:00 |
| T234 | kernel-pcie-extended-capability-headers.md | 085fdce7a113 | 97297/68/0/0 · 890727f5428e | L33 · 7c5d76506e10 | 2026-12-26T11:57:54.839851+08:00 |
| A234 | facts-and-boundaries.yaml | 1e868c43d4b4 | 167952/201/0/0 · aae79dafe5d4 | L35 · 47f48113fa54 | 2026-12-26T11:49:09.661100+08:00 |
| B234 | kernel-pcie-extended-capability-headers-paths.dot | 5a7b76f766da | 188889/191/0/0 · 7f34e997b7a5 | L35 · 17b7aebc9382 | 2026-12-26T11:49:09.697987+08:00 |
| D234 | deferred-findings.yaml | b7e19df11492 | 2029913/496/0/0 · e8a6b775ae1d | L496 · dc553b1e3d72 | 2026-12-26T11:56:02.898625+08:00 |
| E234 | evidence.md | b2353a0c5890 | 126586/119/0/23 · e9245f78a4d0 | L34 · 7304e350420a | 2026-12-26T11:57:55.089915+08:00 |

固定文档树 32f69d0dab5a、54addc3422bf 的本主线目录及 18df5fdb3297、1887885a9b4a 的本工单结果目录，以整词逐一检索下表十三个具名 P2 符号及 PCIE_LNKCAP2_SLS2SPEED，四树各符号均 0 文件/0 行。T、direct 与历史 master 的 mykernel 下，Q01–Q05 各 1/1，Q06–Q11 各 2/2，Q12 为 1/1，Q13 为 2/3，额外的换算名为 1/1。第二文件的向量换算文字带双斜线。作者按其实际 G00 再搜原树及发布后的主线，分别记本合同与新三件的自引用。

- C252　252-kernel-pci-class-dispatch-contract.md，L226 · 8c7d16eb6474，第 182 批合同　PCI 类别字段、名称表与驱动入口。
- C287　287-kernel-pci-header-fields-contract.md，L219 · a58a8f696a63，287 号合同　PCI 设备配置头字段与配置空间长度。
- C292　292-kernel-pci-function-coordinates-contract.md，L176 · 6ccc57867a4c，292 号合同 · 第 222 批 PCI 功能坐标、选择字与显示前缀。
- C302　302-kernel-pci-root-ops-routing-contract.md，L106 · 3559238eedd5，302　PCI 根总线的操作表初始化与读写回调选择。
- C304　304-kernel-pcie-extended-capability-headers-contract.md，L77 · 75893fa57ea9，304　PCIe 扩展能力头的标识、版本、长度与下一偏移。

这些合同分别研究类分派、基本配置头、PCI 功能坐标、根操作表和扩展能力头。本包把正常链路诊断中的能力侧速率码、六位宽度、当前状态、显式速率集合与公开枚举合在一次读证中。

## 三个输入与两种验算

C 为给定 PCI_EXP_LNKCAP 相对 +0x0c 的 u32，S 为 PCI_EXP_LNKSTA 相对 +0x12 的 u16，V 为 PCI_EXP_LNKCAP2 相对 +0x2c 的 u32。输入相互独立，“—”指该角色未给，不读取相邻字。按本题 x86_64 数值模型，u16 是 16 位 unsigned short，u32 是 32 位 unsigned int，int 32 位。YT 与 UX 中的 typedef 按指明版本复开。C/V 的按位结果保留 unsigned int，S 按 C 整数提升后与小的 int 掩码运算得到 int。枚举常量本题数值均可由 int 表示。表中 GT/s 是每秒传输率，车道数单列。

| 源件 | 确切原窗 | B/LF/CR/TAB · SHA |
| --- | --- | --- |
| REG | L533–541 | 652/9/0/14 · efa9346f56dc |
| REG | L565–578 | 973/14/0/30 · 7d34183df9fa |
| REG | L676–683 | 588/8/0/18 · 4ffdd6766c66 |
| DEV | L441–452 | 329/12/0/48 · afc6024c25b6 |
| DEV | L455 | 22/1/0/1 · 95236f8f87d9 |
| DEV | L475–481 | 207/7/0/35 · 2acfb9d163bb |
| DEV | L484–485 | 120/2/0/2 · 55a44f056d19 |
| DRV | L259–267 | 536/9/0/16 · b58b41e85586 |
| DRV | L269–277 | 431/9/0/16 · 1d783a927c1e |
| YT | L16–20 | 105/5/0/15 · f31844a24773 |
| UX | L22–28 | 124/7/0/13 · eaee31c5696e |

A 从 C、S 取低四位速率码及位 9:4 宽度。V 逐一用六个独立掩码测试，保留每个有名原位和所有通过项。B 独立以 16 进制低半字节及其后六位重建 C、S 字段，用六个原位的数位展开重建 V 集合，从 DEV 有名枚举反查 REG 命名行，回代题给原字。两图对 E09 同一格的逐个有名原位、匹配次数、终点集合分别列证；表中最高有名项为合同的离线取数规则。DRV.L259–267、L269–277 是注释，只作源码边界。

| 码 k | C / S / V 原行 | GT/s | V 的掩码 | DEV 枚举行 / 枚举值 |
| --- | --- | --- | --- | --- |
| 1 | REG.L535 / L567 / L677 | 2.5 | 0x2 | DEV.L475 / 0x14 |
| 2 | REG.L536 / L568 / L678 | 5.0 | 0x4 | DEV.L476 / 0x15 |
| 3 | REG.L537 / L569 / L679 | 8.0 | 0x8 | DEV.L477 / 0x16 |
| 4 | REG.L538 / L570 / L680 | 16.0 | 0x10 | DEV.L478 / 0x17 |
| 5 | REG.L539 / L571 / L681 | 32.0 | 0x20 | DEV.L479 / 0x18 |
| 6 | REG.L540 / L572 / L682 | 64.0 | 0x40 | DEV.L480 / 0x19 |

位号按原 DWORD 从 0 计。V 中的掩码从 0x02 到 0x40；REG.L535–540 的注释用向量内序号 0 至 5，两套坐标分开登记。0 或 7–15 的速率码保留原数并记 UNNAMED_SPEED_CODE。有名正宽度为 1、2、4、8、12、16、32，DEV.L443 的 0 对应 PCIE_LNK_WIDTH_RESRV，其余六位码记 UNNAMED_WIDTH。两种 0xff 枚举常量只记录为源码中的哨兵。C 给原最大宽度数字；S 给原协商宽度及能匹配的枚举名称。V 提供已命名掩码、已命名集合和题给其余原位 v & 0xffffff81；有 V 且已命名集合为空，与缺少 V 分别记录。

S_in_V 仅在 S 速率能命名且 V 给定时判断。width_within 仅在 C 与 S 均给定且两个宽度均属七个有名正值时判断。两者产出 true、false 或带具体原因的不可判；非空的 false 和数值零都保留实际计算次数。各案可指出已给定的差异，公示的结论限于题给输入。有名速度枚举为 0x14–0x19，和原速率码分别记。

## 十一案与十二条数据依赖

| 案 | C (u32) | S (u16) | V (u32) | C 码/宽 | S 码/宽 | V 已命名码集合 | 成员 / 宽度关系 | 每图候选/经过格/零格/次数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 0x11 | 0x11 | 0x2 | 1/1 | 1/1 | 1 | 真 / 真 | 12/12/0/12 |
| V02 | 0x106 | 0x84 | 0x52 | 6/16 | 4/8 | 1,4,6 | 真 / 真 | 12/12/0/14 |
| V03 | 0xc3 | 0x203 | 0x24 | 3/12 | 3/32 | 2,5 | 假 / 假 | 12/12/0/13 |
| V04 | — | 0xfc07 | 0x101 | — | 7/0 | ∅ | — / — | 12/4/8/4 |
| V05 | 0xffffffff | — | — | 15/63 | — | — | — / — | 12/2/10/2 |
| V06 | — | 0x310 | — | — | 0/49 | — | — / — | 12/2/10/2 |
| V07 | 0xf0000205 | 0xa0c5 | 0x8000017e | 5/32 | 5/12 | 1,2,3,4,5,6 | 真 / 真 | 12/12/0/17 |
| V08 | — | — | 0x8 | — | — | 3 | — / — | 12/3/9/3 |
| V09 | 0x22 | 0x42 | — | 2/2 | 2/4 | — | — / 假 | 12/8/4/8 |
| V10 | 0x84 | 0x86 | 0x0 | 4/8 | 6/8 | ∅ | 假 / 真 | 12/10/2/10 |
| V11 | 0x33 | 0x33 | 0x3 | 3/3 | 3/3 | 1 | 假 / — | 12/10/2/10 |

V03 同时覆盖速率集合缺项与宽度比较为假。V04 有当前状态与显式空集合，宽度 0 有独立保留名。V05 的六位宽度为 63。V06 的宽度为 49。V07 同时覆盖六个有名速率、宽度 x12 以及两个额外原位。V08 只给向量。V09 缺 V。V10 的 V 是数值零，成员关系可判为假。V11 三个低位数都为 3，C/S 速率得到 8.0 GT/s、V 对应 2.5 GT/s，宽度 3 保留数字。

| 边 | 两图同向的实际端点 | 取值/命名原窗 | 经过规则 | 每图全量 | 每图三样 |
| --- | --- | --- | --- | --- | --- |
| E01 | C_input → C_speed_code | REG.L533–534 | C 存在，原低四位。 | 11/8/3/8 | 3/2/1/2 |
| E02 | C_speed_code → C_speed_name | REG.L535–540、DEV.L475–480 | C 码 1–6 时按字段名匹配一个 GT/s 标识及枚举值。 | 11/7/4/7 | 3/2/1/2 |
| E03 | C_input → C_max_width | REG.L533、541 | C 存在，位 9:4 的无符号数。 | 11/8/3/8 | 3/2/1/2 |
| E04 | S_input → S_speed_code | REG.L565–566 | S 存在，原低四位。 | 11/9/2/9 | 3/3/0/3 |
| E05 | S_speed_code → S_speed_name | REG.L567–572、DEV.L475–480 | S 码 1–6 时命中一个 GT/s 标识及枚举值。 | 11/7/4/7 | 3/2/1/2 |
| E06 | S_input → S_width_code | REG.L565、573、578 | S 存在，(S & 0x03f0) >> 4。 | 11/9/2/9 | 3/3/0/3 |
| E07 | S_width_code → S_width_name | DEV.L442–452、REG.L574–577 | 按 DEV 枚举匹配含 0 在内的八个命名编码。 | 11/7/4/7 | 3/3/0/3 |
| E08 | V_input → V_named_mask | REG.L676–682 | V 存在，六个掩码的并集为 0x7e。 | 11/8/3/8 | 3/3/0/3 |
| E09 | V_named_mask → V_modes | REG.L677–682、DEV.L475–480 | 每个实设的有名位贡献一次，按升序保留码、掩码、速率和枚举值。 | 11/6/5/14 | 3/2/1/8 |
| E10 | V_modes → V_highest_named | REG.L677–682、DEV.L475–480 | 有名集合非空时终点为最高有名速率。 | 11/6/5/6 | 3/2/1/2 |
| E11 | SV_inputs → S_in_V | REG.L566–572、677–682 | S 给定且速率有码名、V 给定时计算集合成员，真或假均经过一次。 | 11/6/5/6 | 3/2/1/2 |
| E12 | CS_inputs → width_within | REG.L541、573、578；DEV.L444–450 | C、S 给定且双方宽度均为七个有名正值之一时，计算 S 宽度 ≤ C 宽度。 | 11/6/5/6 | 3/2/1/2 |

每图 11×12=132 格，全量 132/87/45/95；固定 V03、V04、V07，每图 36/28/8/34。十二个箭头是本合同的值依赖。SV_inputs 绑定 S 的速率码和 V 的有名集合，CS_inputs 绑定 C 和 S 的宽度值，须给出两个来源、角色、案内坐标。E09 一格可有 1–6 次通过；其余每格至多一次。边的权重是离线取值次数，C 宏均为定义常量。所有格记录候选源和实际命中原行、作用域、坐标、操作、输入类型/值、终点、比较前提或未取原因、次数、读写集合。题给输入在同案内各自绑定。设备访存、硬件 I/O 和内核写回均为零。

A235 用独立 YAML 结构逐案逐边保存，B235 用十二条真实有向箭头及每箭头十一条真实 case_Vii 属性保存。B 从原输入和原表独立解，逐个实际箭头识别 id 与两端，再解原始属性名和有类型值；仅靠摘要表不能重建各格。按案、按边、三样按案/边、全量各自重数。A/B 对每一格及两边合成终点比较，保留各自原方法的证据。后签的 D、T、E、M 以及必要的技术首笔，从实签 A/B 分别重开各三案终点及每图 36 个原格，登记真实键/箭头/属性、原行及两类指纹。

## P2 定义槽与实引

| 槽 | 有名定义 | 版本内单行 | 对应边 | 整行 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- |
| Q01 | PCI_EXP_LNKCAP_SLS | REG.L534 | E01 | 68/1/0/2 · 59fe6438166e |
| Q02 | PCI_EXP_LNKCAP_MLW | REG.L541 | E03 | 65/1/0/2 · f484b19ad5cd |
| Q03 | PCI_EXP_LNKSTA_CLS | REG.L566 | E04 | 61/1/0/3 · 085ac78efdee |
| Q04 | PCI_EXP_LNKSTA_NLW | REG.L573 | E06 | 64/1/0/3 · 43798cfd0298 |
| Q05 | PCI_EXP_LNKSTA_NLW_SHIFT | REG.L578 | E06 | 76/1/0/2 · 4d6d538438ab |
| Q06 | PCI_EXP_LNKCAP2_SLS_2_5GB | REG.L677 | E09 | 77/1/0/2 · fbbe4b0de16f |
| Q07 | PCI_EXP_LNKCAP2_SLS_5_0GB | REG.L678 | E09 | 75/1/0/2 · eeb8c38e2060 |
| Q08 | PCI_EXP_LNKCAP2_SLS_8_0GB | REG.L679 | E09 | 75/1/0/2 · 5fe19e8b4f7f |
| Q09 | PCI_EXP_LNKCAP2_SLS_16_0GB | REG.L680 | E09 | 77/1/0/2 · 29421e33a50d |
| Q10 | PCI_EXP_LNKCAP2_SLS_32_0GB | REG.L681 | E09 | 77/1/0/2 · 193b66c776ce |
| Q11 | PCI_EXP_LNKCAP2_SLS_64_0GB | REG.L682 | E09 | 77/1/0/2 · 0b64e36f850c |
| Q12 | PCIE_LNK_X12 | DEV.L448 | E07 | 25/1/0/5 · 2cc454dc4867 |
| Q13 | PCIE_SPEED_64_0GT | DEV.L480 | E02/E05/E10 | 30/1/0/5 · 97557c628c5f |

E235 将十三个实际定义各取一行原引，保留前导 TAB、所有内文及行尾 LF。两个枚举项同时给出所属完整 enum 的起止与有名项的具体行。每条正式验证断言列路径、版本、符号、定义内的原引、语义及本人另次复核；逐件 P6 以实际条数 n/m/k 登记，m+k=n。本设计只指定验收槽，设计稿 P6 为 0/0/0。

## R234-01 的五处补正

234 签定的 D234.L423 原键 /retained_closed/R231_01/remap 有五个元素。实发值把内审和外层行号同时后移一行，首四个指向下一格，第五个指向空行。实发错误与真实指向分开登记。I233 是 32f69d0dab5a 中 AD233 的唯一完整嵌段，外层行号为内层 +87。signed 原行的身份是该行的原格路径与类型值，不由行号相差量代替。

| 下标及旧图实际原窗 | 原键 / 保序值 SHA | 实际方向 / 次数 | 实发内/外行 · 原窗度量 | 正确内/外行 · 原窗度量 | I234 具名逐格行 · 原行 SHA |
| --- | --- | --- | --- | --- | --- |
| 0 · A226.L152 · 1369/1/0/0 · 1c26d04463e4 | /projections/P09/E10 / cc67e3904f1d | create_done → observed / 1 | I233.L443 / AD233.L530 · 43/1/0/0 · 5daec9a2f9ec | I233.L442 / AD233.L529 · 44/1/0/0 · f009611251b4 | L82 · 18dc035883fb |
| 1 · A227.L61 · 367/1/0/0 · c012d594c628 | /cells/V01/E01 / c093c456561c | entry → scan / 1 | I233.L444 / AD233.L531 · 43/1/0/0 · 4f3aa6857098 | I233.L443 / AD233.L530 · 43/1/0/0 · 5daec9a2f9ec | L83 · 4c00416d74c0 |
| 2 · A227.L62 · 192/1/0/0 · 14d99507f24c | /cells/V01/E02 / 214283e91e18 | scan → range / 0 | I233.L445 / AD233.L532 · 43/1/0/0 · 12d46abf7511 | I233.L444 / AD233.L531 · 43/1/0/0 · 4f3aa6857098 | L84 · 8cc91e5b0412 |
| 3 · A227.L63 · 431/1/0/0 · 6118b22cda2c | /cells/V01/E03 / b3e3cc405172 | scan → done / 1 | I233.L446 / AD233.L533 · 44/1/0/0 · 73942925de7e | I233.L445 / AD233.L532 · 43/1/0/0 · 12d46abf7511 | L85 · 63231f0b477e |
| 4 · A228.L152 · 321/1/0/0 · a5544a66213a | /cells/V08/E10 / 233000f7aa34 | margin → done / 1 | I233.L447 / AD233.L534 · 1/1/0/0 · 01ba4719c80b | I233.L446 / AD233.L533 · 44/1/0/0 · 73942925de7e | L86 · dd7c7baae43e |

五个旧元素分别保留整件 D234、L423 含尾度量、/remap/下标/cell 和 /review 的原类型原值、原图完整版本与格键、真实边和终点。A226.P09.E10 为第三次顶层查询接续一次，A227.V01.E01 与 E03 各一次，E02 因 nr_entries=0 首守卫为假而零次，A228.V08.E10 到达折半一次。按原格取条件、零因、证据字段及已登记的定义行。

五个旧错误内外行窗同为 174/5/0/0 · d2e379dbe579，五个正确内外行窗同为 217/5/0/0 · 8a23350c9bb5。最后一个旧行 I233.L447/AD233.L534 是 1/1/0/0 · 01ba4719c80b。D234.L423 为 2026/1/0/0 · 142d3a45fca2。R234FIRST 的 /rows/0 至 /rows/4 分别登记原文本和纠正文本，首时上海 2026-12-26T12:12:35.502+08:00。复核 I233.L896 与 AD233.L983 两层同一签字，另核 I234.L76、82–86、88、90、729、787；发表后按完整嵌段确定 AD234 中这些行的真实外层位置。

235 作者在自身 D235 增加五行相互独立的补正记录。每行由冻结旧键指回旧值和旧原窗、由原格身份反查正确签行，并提供新记录在 D235 中的键/实际物理行/值指纹。另存两层原签、两版文档完整身份、独审首登记及外层偏移和原格定义。T235、E235、M235 分别从已签 D235 取五项及汇总，记录自己实取的原键、物理窗、含尾摘要和 D 署名。不同消费方共用同版 D 的不可变源坐标，分别登记自身使用位置。作者只可写 REPAIRED_PENDING_INDEPENDENT_REVIEW。

R234-01 单独签闭须由 235 独审重开五个旧实格、五个实发错行和五个正确签行，独立按格身份选中前审行，逐行验证两层真实签字、版本字节和各后签件实际消费。本项原位于 I234.L729。缺任一组即记录具体下标并留开。D00-234 独立验 I234.L28–32、L729、L731 和 L787，确认该名下仅 R234-01，且它已有本次独立闭词，再另签 CLOSED。任一单项未闭，D00-234 留 OPEN。R231-01 维持 I232.L704 的技术文档闭词，旧证归属与此处新退回各保留原时序。

## 212 条签词与 84 个待证门的直接索引

I234.L518–729 的 212 行是按原序的六列签词，整窗 26744/212/0/0 · 9d4a5afc33a2。全部限定 ID 唯一，第 j 条物理行为 517+j（j=1…212）。原签 I234.L787 为 168/1/0/0 · c6b2a8f7bfc2。发表后的 AD234 用本合同所列 I234 唯一完整字节串确定首行 b、字节偏移及发表 commit、Blob，外层取 b+内行−1，内外逐行等字节。235 作者在自身 D 内以每个限定 ID 为键保留六列、原序、原行、实际外行、含尾指纹及原签。完全相同的原字段以直达不可变原物的索引保存一次。

前 210 项在 I234.L518–727 从 I233.L630–839（AD233.L717–926）和 D234.L39–248 按同一顺序一一重开，各项仍以匹配真实限定 ID 为准。第 211 项 U234-01 在 I234.L728、D234.L455–475 及 FIRST234。第 212 项 R234-01 在 I234.L729、R234FIRST 及 D234.L423。作者冻结 126/1/84/211，审后 127/1/84/212 由 126 个维持文档闭项加 R233-01、新开 R234-01、83 个旧技术门加 U234-01 构成。D00 另签。

读者检索起点按下表分块，每块连续行覆盖全部六列、限定 ID 和原语义，指纹包含原行尾。块内一行一条。工作件按这 212 条实取原值，不把二百余条上审正文再复制成下批合同正文。

| 序号 | I234 原行 | 首项 / 末项 | 原窗 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- |
| 1–20 | L518–537 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 2594/20/0/0 · f7c7ef6935b6 |
| 21–40 | L538–557 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 / CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 2636/20/0/0 · 6154321d66d1 |
| 41–60 | L558–577 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 / CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 2553/20/0/0 · c460187248d8 |
| 61–80 | L578–597 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 / MyOS2:178:U178-03 | 2620/20/0/0 · 0caacac39b5e |
| 81–100 | L598–617 | MyOS2:178:U178-04 / MyOS2:187:U187-01 | 2300/20/0/0 · e4b19f83c9b8 |
| 101–120 | L618–637 | MyOS2:187:U187-02 / MyOS2:201:U201-01 | 2300/20/0/0 · 70d5c41fee90 |
| 121–140 | L638–657 | MyOS2:202:U202-01 / CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 2470/20/0/0 · ee86f6bb6ed5 |
| 141–160 | L658–677 | MyOS2:211:U211-01 / CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 2535/20/0/0 · 38c8e8947e5c |
| 161–180 | L678–697 | MyOS2:216:U216-01 / MyOS2:221:U221-01 | 2490/20/0/0 · d0ca3cb11e10 |
| 181–200 | L698–717 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 / MyOS2:229:U229-01 | 2532/20/0/0 · 11439f784464 |
| 201–212 | L718–729 | CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 / CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 1714/12/0/0 · 3f70d8863aa2 |

初发版本表每件一次。下表目录位于本工单结果根，文件名均为 deferred-findings.yaml。相同初发件下以原键区分不同门。D234.L26/27 分别登记旧源版本、含尾原窗。D234.L256–338 按 83 个限定 ID 给首次实际原键、逐字段类型值与关联，L340–399 给 60 件原署名。第 84 根来自 D234 自身。下表的原根以当前实取初发原文计算，共 61 件、84 根、1068 个有序根字段。

| 初发物 | 执行提交 | 初发目录 | Blob | 整件 B/LF/CR/TAB · SHA |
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
| D234 | 18df5fdb3297 | kernel-pcie-extended-capability-headers-234 | b7e19df11492 | 2029913/496/0/0 · e8a6b775ae1d |

| 技术限定 ID | I234 签行 | 首次原件及窗 | 首次有序对象键 | 有序键数 / 值 SHA | 根窗 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 587 | OD174.L51–67 | /evidence_boundaries/0 | 10 / 8f7f3b7c4389 | 616/17/0/0 · 56456540ca82 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 588 | OD174.L68–82 | /evidence_boundaries/1 | 10 / dd82110248ee | 684/15/0/0 · 4777fd42503f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 589 | OD175.L527–546 | /evidence_boundaries/0 | 11 / f61fb0ce4690 | 828/20/0/0 · f9ae19f9c959 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 590 | OD175.L547–562 | /evidence_boundaries/1 | 10 / 47066cde47cb | 718/16/0/0 · c29f337548a2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 591 | OD176.L474–493 | /evidence_boundaries/0 | 10 / 54a253f60c28 | 788/20/0/0 · 81d43d608ab2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 592 | OD176.L494–508 | /evidence_boundaries/1 | 10 / 8df9cbf6797d | 727/15/0/0 · 3cbbccd83692 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 593 | OD177.L841–875 | /evidence_boundaries/0 | 11 / 8ca506a36211 | 1103/35/0/0 · 1adf4dc58399 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 594 | OD177.L876–898 | /evidence_boundaries/1 | 11 / 9171b2985fd6 | 1005/23/0/0 · 9202cfcf5af9 |
| MyOS2:178:U178-01 | 595 | OD178.L472–506 | /evidence_boundaries/0 | 12 / 2bd643613bef | 1265/35/0/0 · 588cf47ee207 |
| MyOS2:178:U178-02 | 596 | OD178.L507–540 | /evidence_boundaries/1 | 12 / 116441e01f78 | 1218/34/0/0 · a8b895ad6c59 |
| MyOS2:178:U178-03 | 597 | OD178.L541–569 | /evidence_boundaries/2 | 12 / e72d0750ef4d | 1058/29/0/0 · 8cabcfcb68b4 |
| MyOS2:178:U178-04 | 598 | OD178.L570–602 | /evidence_boundaries/3 | 12 / bfa745a2b46e | 1175/33/0/0 · 8660d3953c3f |
| MyOS2:179:U179-01 | 599 | OD179.L733–773 | /current_evidence_boundaries/0 | 11 / 4a7a30f5305e | 1373/41/0/0 · b693c5f7f138 |
| MyOS2:179:U179-02 | 600 | OD179.L774–814 | /current_evidence_boundaries/1 | 11 / 39b9bd87383a | 1250/41/0/0 · 731c3e534b2f |
| MyOS2:180:U180-01 | 601 | OD180.L507–545 | /new_technical_items/0 | 11 / 995ce3ec923b | 1074/39/0/0 · 697552d90a76 |
| MyOS2:180:U180-02 | 602 | OD180.L546–568 | /new_technical_items/1 | 11 / e924ed2b54f8 | 872/23/0/0 · 26e503ca2de4 |
| MyOS2:181:U181-01 | 603 | OD181.L799–853 | /new_technical_gaps/0 | 12 / 9c8e65a25001 | 1571/55/0/0 · 1ec50249dd4a |
| MyOS2:181:U181-02 | 604 | OD181.L854–904 | /new_technical_gaps/1 | 11 / c7e1dbd6eae1 | 1463/51/0/0 · 589d566503fe |
| MyOS2:182:U182-01 | 605 | OD182.L777–793 | /new_technical_gaps/0 | 11 / f9f47b6a7550 | 720/17/0/0 · 2b2c5cde6d76 |
| MyOS2:182:U182-02 | 606 | OD182.L794–809 | /new_technical_gaps/1 | 11 / 3d3788020dbc | 840/16/0/0 · 111b38787c92 |
| MyOS2:183:U183-01 | 607 | OD183.L736–754 | /new_technical_gaps/0 | 11 / 0afb35d5afb4 | 937/19/0/0 · 416366a97e86 |
| MyOS2:183:U183-02 | 608 | OD183.L755–770 | /new_technical_gaps/1 | 11 / ca4b72d80ce2 | 929/16/0/0 · f4db8f7a5d4a |
| MyOS2:184:U184-01 | 609 | OD184.L1088–1098 | /new_technical_gaps/0 | 11 / 8606b5863a0a | 728/11/0/0 · f067e1e05d03 |
| MyOS2:184:U184-02 | 610 | OD184.L1099–1109 | /new_technical_gaps/1 | 11 / 722b5a6623c7 | 823/11/0/0 · ecd7329838b4 |
| MyOS2:184:U184-03 | 611 | OD184.L1110–1120 | /new_technical_gaps/2 | 11 / f149f8e51306 | 742/11/0/0 · 7955c3a7a7f2 |
| MyOS2:185:U185-01 | 612 | OD185.L1869–1892 | /new_technical_gaps/0 | 11 / bb24931b2e8d | 805/24/0/0 · bcd81c7cf655 |
| MyOS2:185:U185-02 | 613 | OD185.L1893–1908 | /new_technical_gaps/1 | 11 / 1d3bf9bb6518 | 769/16/0/0 · 3e5c74b88cf8 |
| MyOS2:186:U186-01 | 614 | OD186.L3733–3748 | /new_technical_gaps/0 | 11 / 59eb2c2532dc | 690/16/0/0 · 559cc037ee23 |
| MyOS2:186:U186-02 | 615 | OD186.L3749–3764 | /new_technical_gaps/1 | 11 / e186bf0abdf6 | 700/16/0/0 · 742018361e7a |
| MyOS2:186:U186-03 | 616 | OD186.L3765–3781 | /new_technical_gaps/2 | 11 / 4616ba43d896 | 696/17/0/0 · deff99067b86 |
| MyOS2:187:U187-01 | 617 | OD187.L908–923 | /new_technical_gaps/0 | 11 / b663144fe8c9 | 627/16/0/0 · 171c4102cb71 |
| MyOS2:187:U187-02 | 618 | OD187.L924–939 | /new_technical_gaps/1 | 11 / 35096968716b | 716/16/0/0 · 7017848c1caf |
| MyOS2:188:U188-01 | 619 | OD188.L930–940 | /new_technical_gaps/0 | 11 / 38f414ec9979 | 737/11/0/0 · 61798bf7a2ff |
| MyOS2:188:U188-02 | 620 | OD188.L941–951 | /new_technical_gaps/1 | 11 / d2ef394cb780 | 762/11/0/0 · 52a8c694e7f2 |
| MyOS2:189:U189-01 | 621 | OD189.L2126–2160 | /new_technical_gaps/0 | 11 / 637a16f5c419 | 1445/35/0/0 · 7d91989865cc |
| MyOS2:189:U189-02 | 622 | OD189.L2161–2189 | /new_technical_gaps/1 | 11 / 5f438cc55ea1 | 1266/29/0/0 · 1bdccdb849c3 |
| MyOS2:190:U190-01 | 623 | OD190.L913–928 | /new_technical_gaps/0 | 11 / b8d34f9f2787 | 1689/16/0/0 · cf4b5504dec9 |
| MyOS2:190:U190-02 | 624 | OD190.L929–943 | /new_technical_gaps/1 | 11 / 140f472a0385 | 1708/15/0/0 · e1e5e305c849 |
| MyOS2:191:U191-01 | 625 | OD191.L1920–1936 | /new_technical_gaps/0 | 11 / bb9c87e3c93e | 1888/17/0/0 · b6d773508bb7 |
| MyOS2:191:U191-02 | 626 | OD191.L1937–1951 | /new_technical_gaps/1 | 11 / 5e438a401f48 | 1744/15/0/0 · a0a4c1a9adc5 |
| MyOS2:192:U192-01 | 627 | OD192.L3353–3399 | /new_technical_gaps/0 | 11 / 27fa5756e9f5 | 1850/47/0/0 · 61ecd11e0dca |
| MyOS2:192:U192-02 | 628 | OD192.L3400–3434 | /new_technical_gaps/1 | 11 / a6d53dc8e1b7 | 1683/35/0/0 · e9505acc85e7 |
| MyOS2:193:U193-01 | 629 | OD193.L266 | /new_technical_gaps/0 | 11 / 7706402024c7 | 1363/1/0/0 · a9a5c78a2bc6 |
| MyOS2:194:U194-01 | 630 | OD194.L315 | /new_technical_gaps/0 | 11 / 490b3f3690c5 | 1366/1/0/0 · 68bcd3d05fbc |
| MyOS2:195:U195-01 | 631 | OD195.L233 | /new_technical_gaps/0 | 11 / a0cc8aa31ed4 | 921/1/0/0 · 3ac724bd08d8 |
| MyOS2:196:U196-01 | 632 | OD196.L175 | /new_technical_gaps/0 | 11 / aedf8ebdd52e | 856/1/0/0 · 93e9c6b2e554 |
| MyOS2:197:U197-01 | 633 | OD197.L252 | /new_technical_gaps/0 | 12 / e8ee4ff11fdf | 974/1/0/0 · 44a31fb5f001 |
| MyOS2:198:U198-01 | 634 | OD198.L418 | /new_technical_gaps/0 | 14 / 2513944c48ee | 1708/1/0/0 · 9850985475bc |
| MyOS2:199:U199-01 | 635 | OD199.L170 | /new_technical_gaps/0 | 13 / 343279a3e580 | 3799/1/0/0 · 48c16976fc83 |
| MyOS2:200:U200-01 | 636 | OD200.L166 | /new_technical_gaps/0 | 9 / 8b256f7bd3bd | 1021/1/0/0 · cbcc3514c58f |
| MyOS2:201:U201-01 | 637 | OD201.L174 | /new_technical_gaps/0 | 10 / 14e2fa89b303 | 1414/1/0/0 · c6c452515dd3 |
| MyOS2:202:U202-01 | 638 | OD202.L148 | /new_technical_gaps/0 | 9 / 29f61b4e34aa | 3405/1/0/0 · 871cf9a129ed |
| MyOS2:203:U203-01 | 639 | OD203.L152 | /new_technical_gaps/0 | 11 / 0bbd90029865 | 6092/1/0/0 · e3c29607255d |
| MyOS2:204:U204-01 | 640 | OD204.L158 | /new_technical_gaps/0 | 12 / 1a4c5948d3ad | 14133/1/0/0 · 84abf0e32ef0 |
| MyOS2:205:U205-01 | 641 | OD205.L167 | /new_technical_gaps/0 | 12 / 61720fa0d28d | 13488/1/0/0 · e8652db29612 |
| MyOS2:206:U206-01 | 642 | OD206.L683 | /new_technical_gaps/0 | 12 / c32441ab899a | 7179/1/0/0 · 7e915d0869d8 |
| MyOS2:207:U207-01 | 643 | OD207.L1209–1328 | /new_technical_gaps/0 | 10 / 6845e27c2a60 | 3923/120/0/0 · 8ed20b9ab9c6 |
| MyOS2:208:U208-01 | 647 | OD208.L5841 | /history_records/129 | 10 / d33f818b71f6 | 2716/1/0/0 · dfd7258f4f33 |
| MyOS2:209:U209-01 | 651 | OD209.L1210 | /new_technical_gaps/0 | 9 / f1b39a7eff9f | 4649/1/0/0 · 3e8e152ad43e |
| MyOS2:210:U210-01 | 654 | OD210.L187 | /new_technical_gaps/0 | 10 / 004ea9dcd936 | 8498/1/0/0 · dc942d988a7c |
| MyOS2:211:U211-01 | 658 | OD211.L201 | /new_technical_gap | 10 / 8c43b93fa768 | 27090/1/0/0 · 21e8c5561356 |
| MyOS2:212:U212-01 | 662 | OD212.L505 | /new_technical_gap | 11 / fa51fb59e969 | 12501/1/0/0 · 619b032fd771 |
| MyOS2:213:U213-01 | 666 | OD213.L1976 | /new_technical_gap | 10 / db310495dc9a | 17599/1/0/0 · 3bf4e4068767 |
| MyOS2:214:U214-01 | 670 | OD214.L3200 | /new_technical_gap/gates | 10 / 79308c4196e0 | 893/1/0/0 · 7c7ff8eb5892 |
| MyOS2:215:U215-01 | 673 | D215.L4917 | /new_technical_gap/gate | 10 / b66822d9a2f5 | 868/1/0/0 · 694ff0864d25 |
| MyOS2:216:U216-01 | 678 | D216.L3735 | /new_technical_gap | 11 / 7b4d3df48b24 | 944/1/0/0 · f5251389869a |
| MyOS2:217:U217-01 | 681 | D217.L117 | /new_technical_gap | 14 / 60fb208fa4f6 | 1164/1/0/0 · 7bfa733e546e |
| MyOS2:218:U218-01 | 685 | D218.L461 | /new_technical_gap | 15 / a4b5f1e9db81 | 1218/1/0/0 · 4f0134a95f8c |
| MyOS2:219:U219-01 | 689 | D219.L469 | /new_technical_gap | 15 / 867cf2a232e8 | 1121/1/0/0 · c4fbd28055fc |
| MyOS2:220:U220-01 | 693 | D220.L118 | /new_technical_gap | 15 / a315c367aeaf | 1143/1/0/0 · 1f37f2fb67bd |
| MyOS2:221:U221-01 | 697 | D221.L302 | /new_technical_gap | 20 / 6f925db0a783 | 1664/1/0/0 · f2f9f8742b97 |
| MyOS2:222:U222-01 | 700 | D222.L367 | /new_technical_gap | 20 / a6084042f26a | 2003/1/0/0 · 83d85f2133a7 |
| MyOS2:223:U223-01 | 702 | D223.L395 | /new_technical_gap | 22 / 05a2b4941f9f | 18464/1/0/0 · 7aa15f6b03a5 |
| MyOS2:224:U224-01 | 704 | D224.L416 | /new_technical_gap | 22 / 73074900d600 | 23967/1/0/0 · 6e3d503a5491 |
| MyOS2:225:U225-01 | 706 | D225.L40 | /new_technical_gap | 22 / 1084b4edd2c7 | 23533/1/0/0 · f7ae2f8afa7d |
| MyOS2:226:U226-01 | 708 | D226.L43 | /new_technical_gap | 22 / 211c5fea6056 | 28559/1/0/0 · bc1f93b071ab |
| MyOS2:227:U227-01 | 711 | D227.L41 | /new_technical_gap | 20 / 9251654122be | 24401/1/0/0 · 5a277a45ec9c |
| MyOS2:228:U228-01 | 713 | D228.L43 | /new_technical_gap | 20 / 03c696df0804 | 19209/1/0/0 · b6be043c02b3 |
| MyOS2:229:U229-01 | 717 | D229.L44 | /new_technical_gap | 20 / b09ec91bb14f | 63097/1/0/0 · 982ee9bada3a |
| MyOS2:230:U230-01 | 719 | D230.L43 | /new_technical_gap | 20 / 0055965cf4e1 | 50532/1/0/0 · 7842da0ce81f |
| MyOS2:231:U231-01 | 721 | D231.L44 | /new_technical_gap | 20 / 2e93a17c455e | 35215/1/0/0 · 4a1db84c7b3b |
| MyOS2:232:U232-01 | 723 | D232.L39 | /new_technical_gap | 20 / b5d39ecf57b4 | 30433/1/0/0 · b68a07fa1147 |
| MyOS2:233:U233-01 | 726 | D233.L460–480 | /new_technical_gap | 20 / 940ec51ef5c9 | 33430/21/0/0 · 3e204b809a49 |
| MyOS2:234:U234-01 | 728 | D234.L455–475 | /new_technical_gap | 20 / ec1c9aa3eefe | 34831/21/0/0 · 297e975d3efc |

每门直取原件中范围、授权、证据、重开、阻断有界模型/实证推断、作者闭合位及来源。旧根使用不同字段名，保留原字段或原投影、顺序、类型、父级、旁证和当时署名。布尔 false、数值 0、空集合、未登记要能还原。首 55 个初发件有 448 项原署名关联；D229–D234 各核自己的 L9–18 十个身份字段及末签七键，末签依序 L397、402、411、4141、500、496。原签可重开时间精度不补写。D234 的首时 11:55:39.638757，文档签时 11:56:02.898625，独审签时 12:19:26.415，均为上海。

R233-01 的两份首笔 FIRST226、FIRST227 固定于 D234.L26，34 个关联、28 个独立原窗在 /R233_01_repair/first_originals 与 associations（D234.L431–432），各门类别/复算在 L433–435；312、730、215、79、2、106、53、20、1 合计 1518。D233.L343 的旧 1484 和 D231.L328、329 的原组各自可复开。有本次 I234.L152、154、727 的签闭及 L156 单独 D00-233 闭词；旧 D234.L446–454 为审前冻结。R232-01 的已闭四组 100 个真实 DOT 属性分别为 27、27、16、30，I233.L295–394 与 L836、I234.L482 对照。R232-02 的精确授权 C302.L431 与宽窗 L431–433、I233.L837，D00-232 为 I233.L417/AD233.L504。U233-01 的 C303.L338、L338–340 分开。上述已闭文档原判与独立技术门各留原键。

U234-01 的 20 键及顺序与 FIRST234 的对应原字段一致，范围在同一指定设备、同次采集的扩展能力起点、C/V/D1/D2 字角色、适用位置原始 DWORD、直接消费类型与结果以及下一偏移、长度或标识用途。作者未闭，blocks_bounded_source_model=false、blocks_real_execution_inference=true。C304.L544 精确授权句为 337/1/0/0 · 688991f6555c，宽窗 C304.L544–546 为 1270/3/0/0 · 893fc949819f；首笔 /related_prior_scope/source 与 /related_prior_scope/retained_context 及相应 source_ranges 分指两窗。首笔 83 门、274 项判据与 44 个跨行原根的原窗由 I234.L447–462 及 D234.L27、L477–492 直达。该门须另授现实范围与端到端原证，由独审据各条件定向重开。

235 的 D 将上述根的初发位置、原键、原字段类型、值指纹、原物理窗和各自签名直接登记。相同物理窗按文件版本、原行段去重。若多个角色或首登字段共用一窗，每条逻辑关联仍分别指向其真实源键，并逐项关联到本件的 source_versions/source_ranges。首次技术首笔在实际取得的同名具名原件内定位，公开件只留逻辑名、原 SHA、字段和窗。

## 历史图与冻结时序

每个 A/B 的原始提交同上表同批执行提交。A 文件为 facts-and-boundaries.yaml，B 文件为初发目录去批次尾后加 -paths.dot。D234.L420、421 的 retained_historical_graphs 按 A/B 及下列各组分别存逐案逐边、原三样、源版本和签名或归属。保留每图独立箭头/属性、方向、端点、经过数与零次理由。223 的初始署名按原物归属。

| 批/补丁 | A 原窗 | A 含尾度量 · SHA | B 箭头/属性原窗 | B 含尾度量 · SHA | 原三样 | 每图全量 | 每图三样 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 223 | A223.L48-126 | 120300/79/0/0 · d86f97f6a5ad | B223.L57-145 | 139540/89/0/0 · c9ff5a3e23fa | N03/N06/N08 | 72/32/40/32 | 27/12/15/12 |
| 224 | A224.L50-128 | 107046/79/0/0 · 56d37c177e4b | B224.L58-146 | 123478/89/0/0 · 1e1c6911f992 | C03/C05/C08 | 72/36/36/36 | 27/13/14/13 |
| 224 对 223 的补丁 | A224.L132-154 | 151033/23/0/0 · fd360627b49d | B224.L154-172 | 176925/19/0/0 · cbf73d19b242 | N03/N06/N08 | 16/12/4/12 | 6/5/1/5 |
| 225 | A225.L45-123 | 101174/79/0/0 · 54d0b343006f | B225.L44-132 | 116925/89/0/0 · 829ada72ed37 | S02/S05/S08 | 72/30/42/30 | 27/11/16/11 |
| 226 | A226.L55-152 | 78612/98/0/0 · 68fc91667d4b | B226.L52-160 | 89899/109/0/0 · fe2145bdf024 | P02/P04/P05 | 90/54/36/54 | 30/19/11/19 |
| 227 | A227.L61-187 | 51156/127/0/0 · 062c80164c8b | B227.L52-186 | 60654/135/0/0 · 1f4970f19188 | V02/V04/V06 | 120/54/66/81 | 45/25/20/44 |
| 228 | A228.L66-152 | 29255/87/0/0 · f4ddb727ed82 | B228.L52-141 | 34934/90/0/0 · e6571adaf476 | V02/V03/V06 | 80/61/19/61 | 30/23/7/23 |
| 229 | A229.L71-199 | 59242/129/0/0 · 32b41c81618f | B229.L65-207 | 69368/143/0/0 · 4511a9d1409b | V01/V02/V03 | 120/95/25/125 | 36/29/7/39 |
| 230 | A230.L55-233 | 72758/179/0/0 · 6cbc25edd492 | B230.L39-220 | 87448/182/0/0 · 5797ef285347 | V01/V03/V05 | 168/74/94/81 | 42/19/23/22 |
| 231 | A231.L58-186 | 90248/129/0/0 · 89f72fdff0e0 | B231.L59-190 | 110146/132/0/0 · d75858b36b36 | V04/V06/V10 | 120/75/45/75 | 36/23/13/23 |
| 232 | A232.L53-211 | 55676/159/0/0 · 2d9617a111a0 | B232.L38-202 | 65331/165/0/0 · 1ec613787eeb | V04/V07/V08 | 150/60/90/60 | 45/20/25/20 |
| 233 | A233.L61-200 | 52905/140/0/0 · 44b35ce14027 | B233.L48-190 | 62552/143/0/0 · d682e59eb4c8 | V02/V03/V08 | 130/59/71/59 | 39/21/18/21 |
| 234 | A234.L53–201 | 134165/149/0/0 · 9c2eeefbe462 | B234.L37–190 | 158938/154/0/0 · 1c7ce2951aae | V02/V04/V07 | 140/66/74/66 | 42/28/14/28 |

224 的修正只覆盖 223 的两条原边，两图补后全量 72/32/40/32、三样 27/12/15/12。234 的 A 第 i 案第 j 边实格 A234.L[52+15(i−1)+j]，键 /cells/Vii/Ejj。B 的箭头 L[37+11(j−1)]、该案真实 case_Vii 属性 L[37+11(j−1)+i]。两图各 14×10 格，均重开正向箭头与真实取数，19 次角色绑定、47 次宏求值。两图独立签行都在 L35。FIRST234、D234.L37、L474、L494–495 与 T/E/M 的 /consumption_index 分别保存两图各三案的原终点与 42 个原格。

冻审总账的两个四元组、签词窗和当时末签用 D234.L401–418 的 /historical_ledger/批次 和 I234.L493–510 复开。每行前者为作者冻结、后者为具名审后；下表给出直接原位置。234 另以 D234.L32 与本轮原审签订。

| 批 | 作者冻结 | 审后 | 冻结原位 | 具名签词原窗 | 末签 |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 | AD216.L311-473 | AD216.L477 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 | AD217.L300-466 | AD217.L470 |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 | AD218.L322-492 | AD218.L496 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 | AD219.L254-428 | AD219.L432 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 | AD220.L371-549 | AD220.L557 |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 | AD221.L373-554 | AD221.L562 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 | AD222.L405-588 | AD222.L738 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 | AD223.L407-592 | AD223.L747 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 | AD224.L425-612 | AD224.L790 |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 | AD225.L469-658 | AD225.L763 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226.L337 | AD226.L455-647 | AD226.L772 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227.L380 | AD227.L410-604 | AD227.L765 |
| 228 | 117/1/78/196 | 118/3/78/199 | D228.L389 | AD228.L467-665 | AD228.L868 |
| 229 | 118/3/79/200 | 121/1/79/201 | D229.L396 | I229.L489-689 | I229.L782 |
| 230 | 121/1/80/202 | 122/1/80/203 | D230.L401 | I230.L378-580 | I230.L677 |
| 231 | 122/1/81/204 | 123/1/81/205 | D231.L410 | I231.L366-570 | I231.L799 |
| 232 | 123/1/82/206 | 124/2/82/208 | D232.L30 | I232.L500-707 | I232.L958 |
| 233 | 124/2/83/209 | 126/1/83/210 | {'key': '/author_frozen_count', 'range': 'D233.L30', 'original_type': 'list', 'value_sha256_short12': '046b437a675f', 'size': 4, 'value': [124, 2, 83, 209]} | I233.L630-839 | {'original_row': 'I233.L896', 'published_row': 'AD233.L983'} |
| 234 | 126/1/84/211 | 127/1/84/212 | D234.L32 | I234.L518–729 | I234.L787 |

217 首次 G00 的原有次序由 AD217.L189 定位；218 起按 AD218.L214，先本人实读、末段独立确认和同轮合同/裁定/检查点全文，再取首次 G00。各批的作者补正时态与后审签闭时态分开。

## 235 技术证据边界

从第 235 批离线标量推及实际链路，须由 Owner 另授指定构建、端口及同一采集时点的观察范围，取得该端 PCIe 能力起点、三个有名寄存器实际存在性及同次原始值，以及直接消费者对声明、协商宽度与速率或集合所取类型、值和用途的对应原证。

作者按 84 个既有门逐一从各自初发原根比较授权、所需证据与重开条件，逐门保存比较使用的真实原键及指纹。同一实证门归原号；仅在实有独立缺证时，新建具名首笔 MyOS2:235:U235-01，实录上海首时、规范身份、原生实例、客户端、UNATTESTED、能力/协商/向量比较的独立用途、两个阻断作用、作者未闭标志及两图三样。重点分别比较 U182 的 PCI 类分派与 ABI、U217 的基本配置头、U222 的功能坐标、U232 的根操作路由、U234 的扩展能力头字角色与长度/标识/偏移用途。两图冻结后才能以实物留首笔。若独立新门为 0，按 0 核算；若新增一门，作者本批审前冻结 127/1/85/213。235 独审据实另计后审。

本节首个自然段为唯一实质授权句，单独一物理行。首笔与 D 各登记该单行及各自实际使用的相邻说明宽窗，分别记录行尾度量、实际源键、类型和值。用真实已发 C305 的版本与行号定位。完整本地 P9、项目运行、真实采集均为 NOT_RUN。

## 235 的交付、回读与停点

目标目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/ 仅在主线另行实派、作者完成本人首次 G00 后新增六件。

| 文件 | 验收所需实物 |
| --- | --- |
| MANIFEST.md | 最后签署。复开其余五件的已签原物、文件版本、原签字节、各自签时和本件实际消费入口；附两图原三案、补正、D00、P6 及 G00。 |
| kernel-pcie-link-speed-width.md | 解释码、掩码、GT/s 名称、枚举值和车道数，用十一案展示成员与宽度关系的已知/未知，指到 A、B、D 的实签内容。 |
| facts-and-boundaries.yaml | 正推图 A，十一案十二边的 132 个真实格，逐案逐边及三案重新核计、署名和实际原窗。 |
| kernel-pcie-link-speed-width-paths.dot | 独立复算图 B，十二个真实箭头与 132 个案属性；桶、方向、终点、两操作数、缺席与掩码实位逐一可解析。 |
| deferred-findings.yaml | 212 条前签、84 门/61 件直接原始索引，五处新补正、另一条 D00 状态、旧冻审时序及技术首笔或 0。 |
| evidence.md | 十三处定义内的单行原引、实际 fenced 行、文件及原窗的度量、分支和启动原证，独立重开实签 A/B/D。 |

1. X17 在同次 AD234、K234 和 C305 实际发表 G04 后核授权、两端后决、在途、锁及空写者，另行实派。作者先在本人位置留进度，逐段完整接收并另次确认 28 项规范、同版本 AD234（含 I234 全文）、K234、C305 和真实交付。压缩后首操作只读核本人进度、最后完整原生返回、最新后决、实际断点，独立返回后才续办。

2. 作者本人首次 G00 核四个原 ref 和执行父、原树、空目录、原作者停笔和写锁。两 PR 的正文、issue 评论、reviews、行评逐页读至空，核原评论四字段和正/负标记、唯一回执。G01 固定源、普通数值、完整同轮三件、分支双证与启动引文，记录每件真实取证范围。

3. G02 依次独立冻结 A/B、需要时的实际首笔、D、T/E、最后 M。G03 从真实成品重新解析两图、逐案逐边与抽样；核 R234-01 五项、D00-234、前审 212 项、原门及每件真实来源。每件具名、真实 UUID、产生者、客户端与档位、UNATTESTED、上海独立签时、证据类别、状态、固定版/原窗/输入及开放问题、实际使用键。各不同原窗只登记一次，同窗多义依对应原角色分别索引。DOT 采用可解析的头注释。

4. P1 检私人路径、凭据及连续四十位十六进制。P2 与 P6 逐件计有名定义、可原样复开的引文和降级数。P9 的 1/2/3/4/5/7/8/9/11/13 核身份来源、路径范围、实引、两处分支差别、启动行、真实符号和模型边界；6/10/12 据实记外部技术断言、改码差分和常规文件。P7 留证据门、P8 冻结原文、P13 取本人原生实际用量。核验限固定源码、已授权原件和普通标量，完整本地 P9 及项目运行 NOT_RUN。

5. X17 唯一发表，按 63 号使用 expected-head、force=false。G04 核旧树完整、父、六件真实活动/固定 Contents（必要时原始响应体）及 API Blob、两 PR 各通道至空页、旧评论四字段、回执及标记。暂态先核原笔效果，再按初次加 10/20/40 秒及 Retry-After 实等重试。作者另次亲取 G04 后 STOP_WRITING，主线才另派独审。独审从原图、原始签行、位数和实物独立复算，分别签技术、文档、退回单项和 D00。其后 235 裁定、检查点与 236 合同同轮发表并回读，才停在 236 作者前，等 Owner 新令。

## 分支实证与启动原引

对 time 与历史 master、直接 master 与历史 master，分别按“现行在新版／旧行在旧版／旧行在新版／现行在旧版”全行比对，FLAGS 和 PANIC 各为 1/1/0/0。源文件的 TAB、LF 在下表以 JSON 转义展示。

| 固定文件 | 版本 / 物理行 | Blob / 整件 SHA | 原行（JSON） | 含尾 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- |
| mykernel/scripts/options_flags.cmake | a039d9803ade / L41 | 6019436417ad / 67d64e8ae02f | <code>"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"</code> | 42/1/0/1 · cbbe2a0a6613 |
| mykernel/scripts/options_flags.cmake | 265f8a5a04cd / L41 | 6019436417ad / 67d64e8ae02f | <code>"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"</code> | 42/1/0/1 · cbbe2a0a6613 |
| mykernel/scripts/options_flags.cmake | e8e60cd19540 / L40 | 69f129d529fe / fb42dce04a4a | <code>"\t-m64 -mcmodel=large -fPIE \\\n"</code> | 29/1/0/1 · c507a180ec1d |
| mykernel/debug/panic.c | a039d9803ade / L79 | 2e9d5b195559 / 08104a5fa836 | <code>"\tthis_cpu = smp_processor_id();\n"</code> | 32/1/0/1 · fbc05cdd7f27 |
| mykernel/debug/panic.c | 265f8a5a04cd / L79 | 2e9d5b195559 / 08104a5fa836 | <code>"\tthis_cpu = smp_processor_id();\n"</code> | 32/1/0/1 · fbc05cdd7f27 |
| mykernel/debug/panic.c | e8e60cd19540 / L79 | a66882bf491d / 45f2862ffa29 | <code>"\tthis_cpu = raw_smp_processor_id();\n"</code> | 36/1/0/1 · 274d8814828a |

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

CONV　196/1/0/0 · 35a326e1d050。[agent-workspace/conventions.md L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

PROTO　61/1/0/0 · face5cd8d85d。[agent-workspace/tasks/00-gpt-task-protocol-v2.md L22](https://github.com/08822407d/MyOS2/blob/32f69d0dab5a/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

RETRY　289/1/0/0 · 5b7332ae86e9。[agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74](https://github.com/08822407d/MyOS2/blob/32f69d0dab5a/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

M235 的 startup_selfcheck_quote 取直接 master 的 CONV 实句，read_channel 记本人实际渠道；PROTO 和 RETRY 记录对应固定版本。上表的验证时间用于合同设计，作者、独审按各自真实时间重核。

## 本人实读与设计签署

本席 28 项 13 段先完整收到、另次确认，末段原生序号 100，末段另次确认 105，末行 FULL-RULES.md.L572。本人读账短指纹 e6aacec9769e。工作令、MA 1.1-r10.359 及 Mne 适用部分按实际段回开。

| 序 | 实读规范逻辑位置 | 实读行 | 整件 / 实读范围 SHA | 本人完整返回序号 |
| --- | --- | --- | --- | --- |
| 1 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 40,45,50 |
| 2 | 32f69d0dab5a · agent-workspace/README.md | L1–52 | 3eacc59b473a / 3eacc59b473a | 50,55 |
| 3 | 32f69d0dab5a · agent-workspace/conventions.md | L1–63 | 78cf52c177ed / 78cf52c177ed | 55 |
| 4 | 32f69d0dab5a · agent-workspace/tasks/00-gpt-task-protocol-v2.md | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 55 |
| 5 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | L1–108 | 87611ad53e68 / 87611ad53e68 | 55 |
| 6 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 55,60 |
| 7 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | L1–45 | 3c4665950f27 / 3c4665950f27 | 60 |
| 8 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | L1–79 | a60f26834a71 / a60f26834a71 | 60 |
| 9 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | L1–68 | 4170527390d2 / 4170527390d2 | 60 |
| 10 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 60 |
| 11 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | L1–65 | 256e51a561a5 / 256e51a561a5 | 60 |
| 12 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | L1–68 | 94610f2cbccc / 94610f2cbccc | 60,65 |
| 13 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | L1–140 | b48ecd092860 / b48ecd092860 | 65 |
| 14 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | L1–59 | 078c013e797e / 078c013e797e | 65 |
| 15 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | L1–67 | 15df133f06ce / 15df133f06ce | 65,70 |
| 16 | 32f69d0dab5a · agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | L1–122 | 5663f6a293fe / 5663f6a293fe | 70 |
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

| 实发或具名原件 | 本人完整读段 | 读段 SHA | 原生序号与 UTC |
| --- | --- | --- | --- |
| C304 | L1–371 | 4630242332ec | 128 · 2026-12-26T04:22:46.672Z |
| C304 | L372–643 | 5eec3ebbdbe4 | 133 · 2026-12-26T04:22:50.909Z |
| AD233 | L1–452 | d88678e87e60 | 138 · 2026-12-26T04:22:55.053Z |
| AD233 | L453–803 | 48076883b970 | 143 · 2026-12-26T04:22:59.271Z |
| AD233 | L804–983 | 773c714b56e7 | 148 · 2026-12-26T04:23:05.094Z |
| K233 | L1–187 | b14321c6a934 | 148 · 2026-12-26T04:23:05.094Z |
| I234 | L1–291 | 7d3db99f4fc4 | 174 · 2026-12-26T04:25:04.195Z |
| I234 | L292–513 | 3500fc718393 | 179 · 2026-12-26T04:25:07.394Z |
| I234 | L514–787 | dc5679957f92 | 184 · 2026-12-26T04:25:11.103Z |

本人原生 token_count 序号 392，UTC 2026-12-26T04:35:08.684Z，事件短指纹 8d5caf05fb20。输入、其中缓存、输出、其中推理、合计依次为累计 6699785/6302030/31003/6258/6730788，最近一次 194416/189436/350/43/194766，截至该点单次输入峰值 239396，报告窗口 258400。

合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-235　01a2b094-d979-7333-9fb8-604f58c27f33　gpt-6.2-astra / max　UNATTESTED　2026-12-26T12:37:21.475891+08:00（上海）。
