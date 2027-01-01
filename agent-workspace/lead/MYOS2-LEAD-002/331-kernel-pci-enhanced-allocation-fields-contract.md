---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: pci_enhanced_allocation_first_entry_contract
evidence_class: 固定仓库文本、六件原字节、具名采纳及普通值
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-261
designer_task_id: 01a2c1d7-ccac-73e3-befc-90ed8fd8e6b5
designer_turn_id: 01a2c1d7-d14a-70d0-b0bf-bdc02af2e1bf
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: addbf1b71ada
previous_release_short12: f908be6058f9
followup_id: CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261
phase: 2
batch: 261
contract_number: 331
status: final
owner_order_turn: 01a2bf23-8e6e-7c83-bd01-0322ee910370
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
execution_status: HOLD_UNTIL_OWNER_RESUMES
release_boundary: FIVE_BATCH_HOLD
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X18
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- 00-work-order.md L1–610 199d80aca4e3
- README.md L1–52 3eacc59b473a
- conventions.md L1–63 78cf52c177ed
- 00-gpt-task-protocol-v2.md L1–117 3a38f239f4a8
- 18-deferred-findings-and-resume.md L1–108 87611ad53e68
- 24-chatgpt-specialist-conversation-separation.md L1–41 9fbdaf9a174b
- 28-review-and-next-batch-same-turn.md L1–45 3c4665950f27
- 63-github-write-retry-and-readback.md L1–79 a60f26834a71
- 79-work-package-sizing-and-pro-review.md L1–68 4170527390d2
- 110-owner-communication-and-delivery-continuity.md L1–58 e2f8e1ad062d
- 124-model-routing-and-pro-message-budget.md L1–65 256e51a561a5
- 193-mainline-context-thresholds-and-model-availability.md L1–68 94610f2cbccc
- 194-owner-continuity-and-copyable-return.md L1–140 b48ecd092860
- 198-repository-first-compact-relay.md L1–59 078c013e797e
- 210-mainline-c11-recovery-and-context-thresholds.md L1–67 15df133f06ce
- 223-mainline-c12-recovery-and-context-thresholds.md L1–122 5663f6a293fe
- 49-common-guidance-1.1-r10.359-release.md L1–17 747381e11a89
- 04-pack.md L1–35 d93ef66c34dc
- 05-distribution.md L1–33 2895ff5b585b
- behavior-guidance-entry.md L1–49 b6f90a7ded46
- model-registry.md L1–94 d028276fd654
- README.md L1–44 6470d9888f7e
- receive-mnemosyne-handoff.md L1–86 27c9c8ae49f3
- human-approved-spec.md L186–205 6565dda20b88
- project-research-display-name-registry-v0.1.md L445–595 44623fc0b5cd
- README.md L1–19 2022395d8ee4
- README.md L1–94 8a04c2610fe0
- FULL-RULES.md L1–572 c875594cc212
- agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-dpa-tph-fields259-reviewed-ata-identify-chs-routing260.md
- 260 已采纳具名原稿 54f6ac215763
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/drivers/pci/pci.h
- mykernel/include/linux/kernel/ioport.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
open_questions:
- R254-01
- R255-02
- R258-01
- R258-03
- R260-01
- R260-02
- R260-03
- 指定实际功能的 EA 项与资源采用待证
- 接任原处待 Owner 另令
---

# 第 261 批 · PCI Enhanced Allocation 首项位置、资源属性及低字视图

已定位的传统 PCI 能力可描述一组资源项。对普通头，首项与桥的固定总线信息可能占据同一相对位置。本合同用相同的普通输入同时核对角色、数量、项头及两个低字，使维护者能从结果追到该功能、正确位置和字段单位。

## 暂停、交接与第 260 批裁定

Owner 在 X18 原生轮 01a2bf23-8e6e-7c83-bd01-0322ee910370 仅授 251–260。至 259 三件回读为本窗 4/5、X18 19/20。260 技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。X18 采纳于 2026-12-29T20:47:43.149568+08:00。应由 MYOS2-A-X18 唯一串行发表 260 的具名裁定、本合同、检查点。三件在同一实际提交完成 G04 后才计本窗 5/5、X18 本代 20/20。随后依原令办理 260 正式交接，后续唯一工作关系、收件确认和发表身份据真实手续确定。261 暂停在派工前，等 Owner 在正式接任者本人原处另令。历史 C12/C13/X14/X15/X16/X17 分别 9/1/22/10/20/20。以后每五批核回封账、每二十批按令交接，280 仍有任务则交接，300 或提前全完即止。

当前 261 作者、独审均未派，业务写者为空，首 G00 未取、首项未开始、结果目录未建。发表本合同的责任仍属 X18，正式交接后的发表权依实际唯一绑定。MA 1.1-r10.359、工作令第 30、31 条。主线可见 gpt-6.3-astra / ultra；实派作者 gpt-6.2-sol / max；独审和后继设计各 gpt-6.2-astra / max。仅现有订阅，后台认证 UNATTESTED。

217 的历史顺序照原账保存。自 218 起实派每席亲读 16 项现行规范、MA 全文与接收配套及规定 Mne 局部，共 28 项，按段完整原生返回后逐段另次确认，末段亦确认。作者、独审和设计各从实际发表提交重取当期合同、同轮裁定含具名原文、检查点。恢复或压缩后的第一操作只读查本人进度、最后完整原返、实际断点和最新后决，单独返回后再续。将来落实接任、Owner 恢复及实名派工后，实派作者亲读完成才本人取首次 G00。

## 设计席确实消费的材料

MYOS2-LEAD-002-CODEX-DESIGN-261，原生实例 01a2c1d7-ccac-73e3-befc-90ed8fd8e6b5，轮 01a2c1d7-d14a-70d0-b0bf-bdc02af2e1bf。28 项／13 段，读账 6c31b29d159f，末段零起序 96，确认 2026-12-29T20:48:55+08:00。以下各段按完整文字在本席原生返回中比同。物理行一起，字节半开零起。五数为字节、LF、CR、TAB、含尾 SHA-256 短 12。

| 材料 | 固定定位、Blob／五数 | 本席原返段与零起序 |
| --- | --- | --- |
| C330 | f908be6058f9:agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md · 36acc6ff2e99／91941/511/0/0/aab333898ff1 | 1–341@135，342–449@135，450–511@135 |
| AD259 | f908be6058f9:agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259-review.md · 931b6dca7f92／326002/885/0/0/a77c07e672b9 | 1–399@151，400–597@151，598–649@151，650–700@158，701–746@158，747–781@158，782–811@165，812–835@165，836–885@165 |
| K259 | f908be6058f9:agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-dpa-tph-fields259-reviewed-ata-identify-chs-routing260.md · 240c7d2c4a64／15983/223/0/0/e75edf7374fd | 1–223@135 |
| I260 | I260 已采纳的具名原件 · 00e234d71bd9／364127/1005/0/0/54f6ac215763 | 1–301@174，302–533@174，534–689@174，690–742@202，743–796@202，797–843@202，844–886@211，887–923@211，924–950@211，951–1005@216 |

AD259.L91–885 从第 4524 字节起唯一嵌入 I259；内 Blob 5aab46978298，321478/795/0/0/d07fba5c1857，行差 90。I260 由 MYOS2-LEAD-002-CODEX-REVIEW-260 具名，实例 01a2c1bb-6ec1-75c1-8c57-453ecac208ab、轮 01a2c1bb-78f3-7343-a0b1-b586f614c132。其报告正文签 f05dab083602 与 I260.L1005 规范签 306dcbe31562、签件 c35adf139987、样本 517b3737dc47 及计量行 8c96b7c6c980 各有原件。独审交回另签 712ca567c83b/3f03be702685，样本 7aeae1253708。发表后实派各席从 AD260 切出本原稿，核唯一性、外/内版本、起点、行差、整件及报告落款。

执行 addbf1b71ada，唯一父 d868bdc308dc。原 2884 树项保留，净增六件至 2890。固定及活动 Contents、API Blob、执行检出、候选与 Git 六件逐字节相合，共 6527517 字节。EXEC-120 实例 01a2c193-814f-7230-b2e6-89ef20924a65，轮 01a2c193-91a2-7c82-8883-2a62f8296cd9；20:11:16.007101 交回。X18 G04 20:14:28，PR17 唯一回执 8185086088。作者另轮 01a2c1b9-4495-7cf2-98d1-77373925a021 于 20:16:10 G04 并停笔，凭据 25c09802ca61。260 作者申报一次空设备字节码检查偏离；本期禁止该操作。本席只核前述依据与具名裁定。

| 260 件 | Git Blob · 文件五数 | 本件实际用途、直接物理行 |
| --- | --- | --- |
| M MANIFEST.md | 979f80c34e0b · 106429/993/0/0/fd750e3c6def | 五件、三开工原句、八阶段及总数；L788–795, L797–825, L918–928, L990–993 |
| T kernel-ata-identify-chs-routing.md | ee1d12abf5ad · 189522/1394/0/0/a8f6bbfd8611 | 20 案和 280 笔另算值核双图；L994–1019, L1049–1328, L1391–1394 |
| A facts-and-boundaries.yaml | 995ee062c076 · 273746/1603/0/0/e66af1c03901 | 命名字、端点、本侧有型输出及实际访问；L1287–1307, L1308–1322, L1324–1603 |
| B kernel-ata-identify-chs-routing-paths.dot | 7769a681899e · 332280/1599/0/0/15a5290bb422 | 字节视图、原箭头及双解码载荷；L1297–1318, L1319–1598 |
| D deferred-findings.yaml | d5ac81cbec04 · 4918530/1226/0/0/71708c4882f6 | 原首门、再确认、161 文档成员、109 旧根、直接补证和历史签；L593–594, L652–813, L815–924, L926–940, L1213–1223 |
| E evidence.md | f9a9934a962f · 707010/1216/0/316/7644b24697ce | 280 对原物、取数、值、首因、端点、事件、正式/普通窗；L286–565, L628–770, L771–1088, L1171–1216 |

两图各 280/202/78/228，样本 C02/C03/C07/C12 各 56/34/22/38，均依次为格／有值／空／事件。双侧全量 560/404/156/456，指定 112/68/44/76。本席从 T 的 280 个原值及事件数对 A、B，从 E 的 560 侧实物逐格对候选/实到两端、读取、未访、输出、首因、事件和物理窗。W49 分路 LBA 5、CHS 13、未给 2；CHS 当前 6、默认 7。每图判当前几何的 50 次字读与 39 次成员写分开。260 双方正式 P6 都为 14/14/0，另有 27 普通窗。

## 固定源、选题与可复开定义

经三条完整 ref 核对提交对象。下列三列为 time、直接 master、历史 master 的 Git Blob。CF/PN 各按该版精确行另取。三列证据独立于覆盖面的判断和实际构建。

| 固定 ref | 提交 | CF 与 PN 各一次原窗 |
| --- | --- | --- |
| refs/remotes/origin/time | a039d9803ade | L41 [1339,1381) 42/1/0/1/cbbe2a0a6613；L79 [2285,2317) 32/1/0/1/fbc05cdd7f27 |
| refs/remotes/origin/master | 265f8a5a04cd | L41 [1339,1381) 42/1/0/1/cbbe2a0a6613；L79 [2285,2317) 32/1/0/1/fbc05cdd7f27 |
| refs/heads/master | e8e60cd19540 | L40 [1317,1346) 29/1/0/1/c507a180ec1d；L79 [2285,2321) 36/1/0/1/274d8814828a |

| 代号 | 仓库路径 | 三版 Blob | time 文件五数 |
| --- | --- | --- | --- |
| R | mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d/c94ea649681d/c94ea649681d | 61841/1136/0/2973/2b63a298f700 |
| P | mykernel/drivers/pci/probe.c | e808a2e9aa98/e808a2e9aa98/e808a2e9aa98 | 8664/301/0/389/95278ad0ab1f |
| V | mykernel/include/linux/device/pci.h | ea7f708f9879/ea7f708f9879/ea7f708f9879 | 105777/2815/0/5672/775cc51862f7 |
| D | mykernel/drivers/pci/pci.h | 838b762151d2/838b762151d2/838b762151d2 | 28252/822/0/1120/ad143ff74cdd |
| F | mykernel/include/linux/kernel/ioport.h | 4a2ac2f58b56/4a2ac2f58b56/4a2ac2f58b56 | 13936/353/0/839/846d1a050313 |
| K | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f/101d49bbd30f/101d49bbd30f | 906/41/0/79/e169e4f1c4f8 |
| U | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4/14802a5ae5f4/14802a5ae5f4 | 874/38/0/53/99eec9bd74a3 |
| CF | mykernel/scripts/options_flags.cmake | 6019436417ad/6019436417ad/69f129d529fe | 2658/84/0/87/67d64e8ae02f |
| PN | mykernel/debug/panic.c | 2e9d5b195559/2e9d5b195559/a66882bf491d | 6472/213/0/210/08104a5fa836 |

主线固定提交 f908be6058f9 下 266 份现行/历史编号合同逐份全文检索，按仓库路径顺序 [路径,Blob短12] 紧凑 JSON 加 LF 得目录签 53d2b94f8010。整词 PCI_CAP_ID_EA、PCI_EA_NUM_ENT、PCI_EA_FIRST_ENT、PCI_EA_FIRST_ENT_BRIDGE、PCI_EA_ES、PCI_EA_BEI、PCI_EA_PP、PCI_EA_SP、PCI_EA_WRITABLE、PCI_EA_ENABLE、PCI_EA_BASE、PCI_EA_MAX_OFFSET、PCI_EA_IS_64、PCI_EA_FIELD_MASK、pci_ea_init、IORESOURCE_PCI_EA_BEI 在前合同均无命中。三版 mykernel 固定树对上述整词各有 17 次出现：EA ID 定义之外另被 PCI_CAP_ID_MAX 引用，pci_ea_init 是注释声明，其余命中核定义；同名活动 EA 读者待证。P93–98、111–120、125–126 确有设备头型与多功能位的普通读/保存，属于相邻真实用处。下注明 13 个强制定义内锚和 18 个普通位置。每个 Q 对应本表所列一个宏或函数；E 按仓库相对路径::符号在标签后紧贴 1–5 行定义体内逐字原文，逐项核同该固定版本。不得省略强制锚。类型、枚举全表和相邻定义用 O 另核。本设计无正式引文标签，实际 P6 为 0/0/0。

| 槽 | 固定源、带行尾原窗 | 在本合同和本题的用途 |
| --- | --- | --- |
| Q01 | R L79 [3458,3495) 37/1/0/5/86d10b4749c3 | PCI_HEADER_TYPE_MASK · 头型掩码 |
| Q02 | P L95–97 [2490,2578) 88/3/0/3/ed6f3da387a2 | pci_hdr_type · 有型局部字节、读与返回 |
| Q03 | P L125–126 [3299,3376) 77/2/0/2/305e06f0ea9e | pci_setup_device · 两个不同的保存目的 |
| Q04 | R L209 [9420,9468) 48/1/0/4/9912d3d9e0af | PCI_CAP_LIST_ID · ID 相对偏移 |
| Q05 | R L229 [10557,10617) 60/1/0/4/a30b105cef64 | PCI_CAP_ID_EA · 标准 EA 身份 |
| Q06 | R L370 [17627,17685) 58/1/0/3/6a4f0ae8b2be | PCI_EA_NUM_ENT_MASK · 项数掩码 |
| Q07 | R L374 [17859,17923) 64/1/0/3/3dfec032f335 | PCI_EA_BEI · BEI 掩码 |
| Q08 | R L379 [18059,18091) 32/1/0/2/a105aeac96b1 | PCI_EA_SUB_BUS_SHIFT · subordinate 移位 |
| Q09 | R L390 [18473,18540) 67/1/0/4/7f101d9171bb | PCI_EA_BEI_RESERVED · 编码 15 的解释 |
| Q10 | R L391 [18540,18597) 57/1/0/4/5b3641e020fe | PCI_EA_PP · 主属性掩码 |
| Q11 | R L404 [19313,19375) 62/1/0/4/ebcade1c8dbd | PCI_EA_P_UNAVAILABLE · 属性编码 255 |
| Q12 | R L406 [19447,19511) 64/1/0/4/a597665f75ea | PCI_EA_ENABLE · 项启用位 |
| Q13 | R L411 [19710,19777) 67/1/0/3/8c7b7183f313 | PCI_EA_FIELD_MASK · 两个低字的数值位 |
| O01 | R L3–5 [66,172) 106/3/0/3/10dac27f4700 | 标准头出处与作者 |
| O02 | R L24–37 [635,1120) 485/14/0/25/b7a6f53672fa | 普通视图上限与固定标准头 |
| O03 | P L111–120 [3005,3186) 181/10/0/7/111e844d92d0 | 设备设置入口、实参和读取处 |
| O04 | V L516 [14567,14635) 68/1/0/9/c134aaf00a6f | 保存头类型的 u8 |
| O05 | V L599 [18519,18580) 61/1/0/5/96667057eacf | 多功能成员位 |
| O06 | D L90–92 [3222,3337) 115/3/0/3/9c8e2bc0cd25 | EA 初始化名只见于注释声明 |
| O07 | F L125–127 [4531,4736) 205/3/0/9/8b72e1de2bce | 独立的资源标志名称与定义 |
| O08 | K L14–19 [287,409) 122/6/0/18/559d731c8a3d | 内核无符号 8/16/32 位声明链 |
| O09 | U L20–27 [442,624) 182/8/0/20/54017a85a9cc | UAPI 的 8/16/32 位声明链 |
| O10 | R L78–82 [3412,3604) 192/5/0/26/d4cd76db950d | hdr 偏移、掩码及 0/1/2 三种布局 |
| O11 | R L369–372 [17565,17810) 245/4/0/13/d97f22c85ea2 | 数量字段 +2、掩码和普通/桥首项 +4/+8 |
| O12 | R L373–374 [17810,17923) 113/2/0/6/5bff13ff62f3 | ES 与 BEI 掩码；两个原位段独立 |
| O13 | R L376–379 [17924,18091) 167/4/0/7/7ce57475b494 | 桥固定两总线号、低字节与第二字节及移位 |
| O14 | R L381–390 [18092,18540) 448/10/0/30/dea02238f573 | BEI 0–15 的每段标签和 VF 编码映射 |
| O15 | R L391–392 [18540,18656) 116/2/0/8/e9abccef202c | 主及次属性的不同位段 |
| O16 | R L393–404 [18656,19375) 719/12/0/45/b85c5afeb03a | 属性 0–7、8–252、253–255 的各自分类 |
| O17 | R L405–406 [19375,19511) 136/2/0/7/3573266557ad | 可写 / HwInit 与 Enable 的两独立布尔来源 |
| O18 | R L407–411 [19511,19777) 266/5/0/17/659126b35d1d | Base / MaxOffset 两独立位置、位 0、64 位旗和数值掩码 |

O05 的位域赋值目标与 P126 的 !! 表达式分别定位。F127 的 IORESOURCE_PCI_EA_BEI 为单独的软件资源标志，R374 的 PCI_EA_BEI 是项头内四位掩码。D91 只支持一条注释声明。对每个直接用处，要求三版整词按真实定义、别名引用、活动用处、注释、声明分类到具体物理行；头文件名与其他编号中的同字无实证外推。

相邻题 217/222/232 提供头、功能定位、config ops 背景，236/237/249 可比较 BAR 和桥窗口，250 涉及 VF，253 是标准桥总线字段，255 是 PnP 来源标志，259 为两项扩展能力。共用已证同一功能只足以定位；各题自己的原字、原坐标、实际读者与资源采用另核。本合同合并两种角色、一个首项及其字段，不走能力链或下一项，不补造高字、区间末址、资源长度、赋值、使能效果。

## 输入、双路及判值

每案是一张普通只读配置视图。b 为已给定的传统能力基址；hdr 为 0x0e 的 u8，ID 是 b+0 的 u8，N 是 b+2 的 u8，F 是桥专用 b+4 的普通 u32，H 是候选首项 e+0 的 u32，L/O 分别为 e+4/e+8 的 u32。F 的 b+4 及宽度是本题桥槽给值，R376–379 给掩码，R371–372 给两种首项距离。表中 H/L/O 是带条件的候选槽，只有 e 有本案的实际模型位置才可消费。未访原始给值仍保存；短横为材料缺，独立于字面零、假、保留码或硬件错误。各给值无副作用，八位字节，u8/u16/u32 与模型 32 位 int，有界非负坐标，单位是配置字节。

| 案 | b/hdr/ID/N（十六进制字节） | F / H / L / O（十六进制低字） | 单图 格/值/空/事件 |
| --- | --- | --- | --- |
| C01 | 40/00/14/01 | — / C0FF0002 / 00000000 / 00000000 | 12/11/1/11 |
| C02 | 58/81/14/83 | ABCD3412 / 80FE0153 / 12345002 / 00001FFC | 12/12/0/12 |
| C03 | 78/80/14/3F | — / 40FD0264 / 00030003 / 000000C0 | 12/11/1/11 |
| C04 | B0/01/14/C1 | 10204504 / 80FC037F / 00040000 / 00000103 | 12/12/0/12 |
| C05 | 40/00/14/01 | — / C0080482 / 00050001 / 00000142 | 12/11/1/11 |
| C06 | 58/81/14/83 | 10204706 / 00070593 / 00060002 / 00000181 | 12/12/0/12 |
| C07 | 78/80/14/3F | — / C00606E4 / FFFFFFFE / FFFFFFF3 | 12/11/1/11 |
| C08 | B0/01/14/C1 | 10204908 / 800507FF / 80000001 / 7FFFFFFE | 12/12/0/12 |
| C09 | 40/00/14/01 | — / 40040812 / 00090001 / 00000242 | 12/11/1/11 |
| C10 | 58/81/14/83 | 10204B0A / 8003FC23 / 000A0002 / 00000281 | 12/12/0/12 |
| C11 | 78/80/14/3F | — / C002FD34 / 000B0003 / 000002C0 | 12/11/1/11 |
| C12 | B0/01/14/C1 | 10204D0C / 0001FE4F / 000C0000 / 00000303 | 12/12/0/12 |
| C13 | 40/01/14/01 | — / C000FFA2 / 000D0001 / 00000342 | 12/11/1/11 |
| C14 | 58/81/14/83 | 10204F0E / — / 000E0002 / 00000381 | 12/5/7/5 |
| C15 | 78/80/14/3F | — / 40FE01C4 / — / 000003C0 | 12/9/3/9 |
| C16 | B0/01/14/C1 | 10205110 / 80FD02DF / 00100000 / — | 12/10/2/10 |
| C17 | 40/81/14/C0 | 10205211 / C0FC03F2 / 00110001 / 00000442 | 12/4/8/4 |
| C18 | 58/81/10/83 | 10205312 / 00080463 / 00120002 / 00000481 | 12/2/10/2 |
| C19 | 78/—/14/3F | — / C0070504 / 00130003 / 000004C0 | 12/2/10/2 |
| C20 | B0/02/14/C1 | — / 8006067F / 00140000 / 00000503 | 12/3/9/3 |
| C21 | 40/00/—/01 | — / 40050782 / 00150001 / 00000542 | 12/1/11/1 |
| C22 | 58/01/14/— | 10205716 / 80040893 / 00160002 / 00000581 | 12/3/9/3 |

A 从每个独立 host u8/u32 和掩码、移位求值。B 从另一份按位置展开的低字节在先视图取四个独立八位数，按 256 位权、整除及余数处理；B 不从 A 的结果或载荷生成。两图字段名可不同，实际位置须有各自的无歧义解析规则。双方用 bool 和 u8/u32、坐标、相应元组及单位明确标注，区别源中表达式类型、目的对象与本合同输出类型。无需从实际运行取得这些普通输入。

图中每案 E01–E12 使用下表有序候选。方括号中为给值，其余是本图上游格；常数、原键、角色和位义用同侧固定字节解析。格独立建模：上游本身已有值也不等于下游在本次实际访问它。按表序遇第一项缺失或条件不符就止，登记首个失败谓词、有类型原值及传播路径，后项留未访。每次有型输出记一个静态产值事件，空值记零，bool false、编码 0、两位皆清仍有值。读次数和产值事件分列。

| 格 | 候选有向关系 | 检查／实访顺序 | 输出语义、直接原窗 |
| --- | --- | --- | --- |
| E01 | given → header_role | [hdr] | u8 布局码 hdr & 0x7f 和 bool 多功能位 hdr & 0x80 非零；保留 2 供后守卫。Q01–03、O03–05/O10。 |
| E02 | given → capability_id | [ID] | 已给即回 u8 原码；0x14 和其他码都保留。Q04–05。 |
| E03 | capability_id → entry_count | E02 == 0x14，[N] | 输出 u8 项数 N & 0x3f。0 跳过首项但不阻断独立桥槽。Q05–06、O11。 |
| E04 | header_role → bridge_buses | E01.layout == 1，E02 == 0x14，[F] | u8 secondary = F & 255、u8 subordinate = (F & 0xff00) / 256。保留原 u32 与两个有序字段。Q08、O13。 |
| E05 | header_role → first_offset | E01.layout 属于 0、1，E03 > 0，[b] | 0 型 e=b+4，1 型 e=b+8，输出配置字节坐标 u32；CardBus 已识别而不纳入 EA 两投影。Q01、Q06、O10–11。 |
| E06 | first_offset → entry_word | E05，[H] | 从本案 e 取一个完整 u32。资料缺与从未取得有效 e 具有不同首因。Q06–07、O11–12。 |
| E07 | entry_word → size_indicator | E06 | 输出 u8 ES=H & 7、u8 BEI=(H & 0xf0)/16 和 BEI 类型。0–5 为 BAR0–5；6 桥后资源；7 ENI；8 ROM；9–14 对应 VF BAR0–5；15 保留并按 ENI 对待，仍保留原码 15。ES 是低三位原码。Q07、Q09、O12/O14。 |
| E08 | entry_word → properties | E06 | 保留 u8 PP=(H/256)%256、u8 SP=(H/65536)%256 及各自标签。0/1/2 普通非预取/预取内存/I/O；3/4 为 VF 预取/非预取；5/6/7 桥非预取/预取/I/O；8–252 保留；253/254 保留内存/I/O；255 不可用。独立于 Enable。Q10–11、O15–16。 |
| E09 | entry_word → entry_flags | E06 | bit30 Writable、bit31 Enable 分别转 bool；其余位不进入该对。两者没有实际配置写事件。Q12、O17。 |
| E10 | entry_word → base_low | E06，[L] | 从 e+4 的 u32 取 (u32 L & 0xfffffffc，bool bit1)。位0保留，保留在物理输入而不混入数值或旗。Q13、O18。 |
| E11 | entry_word → max_low | E06，[O] | 从 e+8 的 u32 独立取 (u32 O & 0xfffffffc，bool bit1)。不得把 Base 的宽度旗套给此项。Q13、O18。 |
| E12 | base_low → low_pair | E10，E11 | 两者都实得才给 {base_low,max_low,base_is64,max_is64}，原序四个有型分量。任一高宽旗为真仍只给低部，不能据此指认已分配的区间。 |

E05、E04、E12 有多项依赖。表列一条主箭头，各自仍须在载荷、候选输入键和有序读表中保留所有依赖端点。每图先独立冻结：每格记录真实 case/edge、自己可复开的字段/节点/箭头、稳定有型输入、原式/常数/位权、原位窗、候选和实到首尾、有序访问/取得/未访、首因、输出和每个事件。YAML 映射若含点号须按原映射键取；DOT 必用实际节点或可唯一命中的箭头属性并解码内层 JSON，行注释不得破坏语法。格/字段/原输入及多字段对象在本侧能够独立寻址。

每侧 22×12=264 格、188 有值、76 空、188 事件；双侧 528/376/152/376。固定抽 C02/C07/C15/C18，每侧 48/34/14/34、双侧 96/68/28/68。C02 桥 e=0x60，F 得 0x12、0x34，Base 得 0x12345000/真，MaxLow 得 0x1ffc/假。C07 的两份低位为 0xfffffffc/真、0xfffffff0/真。C15 的 L 缺，E11 独立有值而 E12 在 E10 停。C17 有桥总线字段且数量为零，C18 的 0x10 在 E02 有型返回；C20 的 2 表示有型的 CardBus。C13 独立 F 缺不阻断已有 e 的 H；C21 ID 缺，C22 N 缺但桥槽可读。上述数是设计给值校准，实际交付须由作者与独审各自从冻结成品逐格取得。

## 七个开放成员与逐组复审

260 作者冻结 157 已闭／4 文档开放／110 技术待证／271 合计；具名独审后 157／7／110／274。261 从后者接续。下列每项在 D 列补证，T 或 E 等直接使用者在自己的位置注明该项用途。每位裁定者从原物单独取实样、签时、签件，先签成员再按初发顺序另签组。只有独立具名复审实际满足条件才变更状态；历史版本、当时状态和当时签件保留。

| 260 未闭成员 | I260 直接裁定／原签行 | 当时规范签／签件 |
| --- | --- | --- |
| R254-01 | L167／L975 | 18073d0ce59c/391ac01e2301 |
| R255-02 | L181／L978 | 2593a262956f/04cc88be3e94 |
| R258-01 | L183／L982 | 64a6399cc0bc/7d4ee21e97b2 |
| R258-03 | L185／L984 | 64572bfaf017/f0b7a1a03d65 |
| R260-01 | L187／L972 | 12d5b9a8c587/79046f4f6ef2 |
| R260-02 | L189／L973 | b474fa4c9b24/76d50bc53634 |
| R260-03 | L191／L974 | c46d07e9f626/fb66b767ed26 |

**R254-01 · 成员首登时刻。** 260 已补六个有精度的成员，D260.L781、782、783、788、790、794 分别对应 R236-01、R237-01/02、R242-01、R244-01、R246-01。据 I260.L169–179 和各首版逐笔保全，分开作者签、报告日期、报告署时、成员首次与后签。R233-01 的 AD233 32f69d0dab5a/21670cf4c61f L169 [8155,8495) 340/1/0/0/1a38f388dd55 明载上海 2026-12-26T11:21:53.568+08:00；R234-01 的 AD234 5921852b2a59/0f10930d4173 L161 [7434,7693) 259/1/0/0/0c81a353e553 明载 2026-12-26T12:12:35.502+08:00，首证 23e6d2b65c72。D260.L779、780 的 first_member_time/first_member_signature 均为 null。保留旧空；将实有时刻补入新成员栏，两笔对原签的支持分别取原件，勿将行签充作未载的首签。

76 个历史单父发表版本中的 161 笔首诊、170 个诊断窗与 50 个报告时刻成员行是 I260.L167 的已核范围。原 155 项分类 77/36/42 后更正为 83/30/42；156 为 84/32/40，158 为 84/34/40，161 为 87/34/40，分别是明写 OPEN、直接退、依实质。261 还须从 AD260 实际发表版定位 R260 三项首退、三次初签、原件与外行差，加入后 164 文档，状态 157/7。逐一回开所有 164 首版的首诊原句、成员实际首登者/轮/时区/精度/签及直接出处，依原句重计三类。R221-02 只确证成员日 2026-12-20，两笔 19:04:58 属作者；R239-01 的 AD239.L163 为 22:32:21.950／2ad44456e4cf，U239 另署 22:13:13.491278。AD239.L167 及 AD241.L164、184 的记录字节签 d1877042545e／25526c1f7cda／aabd5f005ee0 分开。在新栏恢复两笔、保全六笔、其余没有可证却漏填或错用报告时刻，方可签闭。

**R255-02 · 五阶段同期公开原返。** 以下是设计席独立重开 236–243 的八组各七份同期原件，按固定首次执行提交的 M/T/A/B/D/E、当期已发表裁定 I 的顺序。逐份全文检索阶段、签前、取数、原生工具返回、原返序和计量等候选，用原坐标及近邻原文判断其角色。表内命中量为本次宽检索的候选词出现次数，不是可用的签前阶段返回数。

| 批 | 六件版本和各 Blob | 同期裁定版本／Blob | 候选词 M/T/A/B/D/E/I | 实际邻近物证 |
| --- | --- | --- | --- | --- |
| 236 | 360b02f915bb · 2d3d9385af99／437f43780698／a40b19c7ed1d／1d47597772b4／4ec1186c6baf／26da79bdc339 | 1746af8b7482/a7d12dd6dbc3 | 116/12/7/7/198/70/2 | D462 登首次技术件；I290 的 G04 序 577 在发表后。 |
| 237 | e355cab05900 · 245e8a5bc2e4／fe180892493f／1cabfae56530／568ccd39cf60／c0d0467dc143／2fd4bf8f37e2 | 5c0d1e365d34/32db96860460 | 118/11/6/6/142/20/5 | D452 指上期首退字段和 386；各件登记的物理行可重数。 |
| 238 | 4d0667cc35aa · fb94ec6c1465／edf66abe704c／6a479e285ceb／8bedc78138a4／e52b0c25856c／fd7445ced63e | cbee12f2797d/ed77eb4c1c32 | 118/19/3/3/156/39/2 | E447 是上期成员补正；367、344 的实际对象在旧期。 |
| 239 | 543c9318f48f · 160ea92f5665／7d4f9893a0dd／2e0deb527e86／fa95e1935292／89b0ab70df72／9f64ba60c289 | 66a504e80238/72ff0816e4c4 | 72/10/3/3/236/32/1 | I171 物理 175／序 174 指独审成员校正，计量另签。 |
| 240 | d061f4e639bd · 874f031084dd／4fe1a1b10a8a／9e1a4c9d7a9c／d379ad25f384／647877a061ad／76274f752cb1 | 286e07656387/9e9a6d1b4485 | 111/25/3/57/219/48/5 | D396 初件含署名及 Owner 序；不提供五次各自的原返。 |
| 241 | 3dbc6507b24f · bd06d5199693／d907b0d7f3cf／8e2f17e67a05／470e627d9c32／797d9ad2d5f1／6c26141e9214 | 552830d984fc/ab2c0aa2b58f | 73/11/3/3/214/42/3 | D935 载 239 成员首返；M132–133 与 E90 可定位原图。 |
| 242 | 5df11af3e106 · 606f572940d1／963b7169ed38／4b059946ecca／796bbeaa1d07／b598ce42ceb0／b91310349216 | 06253f424db5/88e127c54bf8 | 130/33/7/7/256/11/3 | D866 旧补正与阶段图坐标可重数；P13 原行只证明计量。 |
| 243 | 248f7d64c185 · 97c9c6a2b254／8e9e9bd45947／6af815a11818／795e5c671be8／7f0b35cc318a／cc8ad4416725 | 041d0332cc3b/e3fec1f57ba6 | 75/10/0/0/261/10/4 | D494 载 A/B 图定稿原返，各图签与五次阶段取样分列。 |

每期 FIRST/D/T/E/M 五个签前原返共 40 笔，在本席已查公开原件中仍无可独立归属的定位。按期×阶段记录实际固定路径、固定提交、Blob、检索范围、候选被排除的原因、已知格位/阶段签、缺失字段；必要时在有授权的同期公开讨论或新见同版原证查，禁止翻旧席私档、代签或用后算填原返。逐笔所需为原案/阶段、签前源和真实原生事件序/物理行/UTC/原行签、样本内容与所用图及其坐标、当时签件的直接关联。244.FIRST 原签上海 17:19:14.366661，组合返 287 于 09:19:14.380Z／5af4a351fbc1；不能拆造先后。245 早样 313 与实用 344 分列，255 作废早样保留，251 五阶段原签/原返在 D252.L1338–1342，原坐标另在 L1345–1349。

截至 259 的 120 次阶段使用、11310 格、按期去重 2262：79 次可独立定位、1 次组合、40 缺。260 定稿样本的五笔在 M260.L923–927 及 I260.L206–210，另列最初 FIRST 的 D260.L593 和换 B 后 L594 的再确认。加本期每笔 112，至 260 为 125 次／11870 格，按期去重 2374；84 次有独立公开返回、1 次组合、40 未定位只在各自原意内计。新补证须每条可追到签前原返与相应签，不得用同批另一笔抵数。缺一则本成员继续 OPEN。

**R258-01 · 候选、访问与取得。** 历史 223–259 的 76 个图组（含 224 补正 223 的两图）分别核全量 13062/8390/4672/8534，指定 3198/2108/1090/2184。A241 的 V02/V07/V12 × E01–E12 共 36 个终点须从原格和 L62–73 的同侧定义配对，保全已修 10 期 A 末格。248 的四个指定案 C02/C04/C07/C10，每侧各 56 样加末格。D260.L1040–1041 的指定样记录物理窗与 acquired 摘要，D260.L929 给首样和末格，其他每侧各 55 缺 visited 与顺序。设计席从 773ea4f31cef 两份原图重解 114 笔；每侧 56 样中五格确有访问但取得为空。A C07.E7 原载荷 L528/8910ec469861，B L539/2c2651bce029；各先访 E03，其后 j、index_gate 未访，acquired=[]。原字段实际引文窗 A L528 [193307,193324) 17/0/0/0/05b774bd0d52，B L539 [189404,189425) 21/0/0/0/4eddf238a5df。

分别按原编码取各格自己的 ordered、visited、acquired[].check 和原次序、首因、传播、方向、身份；缺字段、显式空数组、未访、已访但取得空和取得有型零须可分别复查。114 含末格另计，首/末物证的来源各自保留。补足 110 格，复核上期全量及 260 两组实际后 78 组共 13622/8794/4828/8990，指定 3310/2176/1134/2260；独审再按 248 自己的指定样重计，只有两侧都能逐格解释访问与取得且既修终点仍可复开，才可签闭。

**R258-03 · 由原表头决定列义。** AD248 22ba66977526/fdf994784d69 L361 [29094,29168) 74/1/0/0/67957092701c 有四列，L366 [29461,29557) 96/1/0/0/7161977f2256 给 D00-248、EMPTY、原签 4ea5836509e4 等值。四个列头依次是「集合／前一具名单签／本次实取成员／本次结果与签」。该行后三列为「D248.L354 作者空数组／本批新增文档成员为空／EMPTY／4ea5836509e4」，末列内部才分状态和签。表格分隔保留为结构。D260.L930 对此组 table_header 与 typed_columns 空、raw_status_field 只为组名。另例 D00-249 的 AD251.L607/610 明列签项为 D00-249、独立处置 CLOSED、规范化 91ebc68fa31a；D260 错把该组号作状态。逐组对 245–260 最初签和有效后判，有多版则分别列头/行和变更缘由。

AD249.L597/600 的 D00-247 规范签 a8b2df33a1cb 与 P13 行签 58d277d789cf 分列。AD255.L541 是表头，542 是分隔，543–557 才是 15 签，545 的 R254-02 规范签 1dfe4618a1e5、取样原返行签 81858d479ce1、样本 e8fe98308138、P13 行签 2f7bc18973db。签件字节 d70542cc111e 另见 AD257.L323、341、346。AD258 的 22 行、AD259 的 19 行、I260 的成员/组/报告对应各自的列；报告预签正文、带署名报告、整件、外嵌、样本、规范签、签件、计量、交回实笔各存。核 255、258、259、260 报告签及取样/计量和后版补证，分清原来未载及后见物证。须逐组抽回各列精确半开窗，以原表列值为状态，摘要不能代替状态；各直接使用者能复开才可闭。

**R260-01 · 两图输入键。** A260.L1361 的 /cells/C03/E07/output 中 C03 并无嵌套子映射；直接可取 /cells/C03.E07/output = {type:int,value:512,unit:null}。B260 记录 C03_E07.payload.output，原物通过唯一箭头 (case=C03,edge=E07) 解开 payload 字符串后取 output，C03.E10 按自己的箭头读取。两侧的 dev 键 /cases/C03/object/dev、C03.projection.dev 在两份旧原物无目标，C330.L220 给本案普通对象；A/B 的三个零值为成员初投影，二者均非指针实物。每侧 240 候选上游、240 实读均可用实际前格的有型输出复核，40 个候选 dev 中 18 次读、22 次不访。

D/E 新增逐侧对照，按原键/原行/原半开字节/原语法、校正后的可执行定位规则、目标窗和有型结果，给所有 280 格中每个候选及实访项可复查的解析。另实存 20 案各自的题给 dev 记录，用 C330.L220、对应 Cxx 行、原图实例投影、原 CALL 实参/实际消费的同身份建立关系；增补的新目标与旧时缺键分列。22 不访项只记条件及候选位置。独审从每侧字节独立重开全部候选、取得及跳过：源缺皆明确，所有恢复项指向真实且唯一的类型/值，首因与事件不增减，才可签闭。

**R260-02 · 保全索引的目标。** D260.L1219 原值 preserved_R255_01 在 L1219 [4776858,4776875) 17/0/0/0/0a1e13d0cfbc；individual_255 在 L1219 [4782467,4782481) 14/0/0/0/4debc554a75b。两字符串各只出现于该指针。前者的实际映射为 /preserved_closed_members/R255_01_root_slots，D260.L1222／5ea1973cfe06，下有 216 对；每侧 73 非空首因、143 原空。后者为 /historical_signature_tables/255，其中 255 是字符串键，D260.L1214 包含 15 笔实际签项，包含成员、组、技术/正式结论及后续更正，按原始 AD255 表头和签行还原。

两处新索引各给根至叶精确路径、键类型、对应的实际值类型/键序、每组源和半开载荷窗，按 216 对×2 原侧和 15 行逐列回开，原错键/旧值凭据保留。当前 D 与直接消费的 M/T/E 各自尝试读取其实际引用；有称用者必须从各自出处到达真实本件目标。既有 R255-01、R256-01 继续按各自的原判闭签保全。索引双向均可解、实际成员内容与原源相合后，独立签本项。

**R260-03 · 合同引文与真实用途。** D260.L929 登 C330.L326–331 [35085,35989) 904/6/0/0/ff0896a6472c 作 A241/248 依据，实际涉及报告样和后续标题。端点与实访要求分别为 C330.L316 [32590,33384) 794/1/0/0/3233b886b41a、L318 [33385,34165) 780/1/0/0/1fc81b07d971；实质小窗分别 L316 [32862,32957) 95/0/0/0/80bd46c685ac、L318 [33464,33545) 81/0/0/0/db68336a85e4。D260.L930 登 C330.L333–347 [35990,38140) 2150/15/0/0/bc50dabfc415 作报告签依据，实际为闭项及 D00。报告条件在 C330.L320–328 [34166,35945) 1779/9/0/0/76f785a9d5a4，含签表条件 L328 [35279,35327) 48/0/0/0/bc4f4652b97e。

对两条所称用途分拆：A241 的源定义和终点、A/B248 的实访/取得分取 L316、318；旧签、取样及计量依 L320 和 L324–328 内各具体句或数据行另取。所有直接使用者各自绑定原件版本、所称事实与含该事实的精确源窗，同时保留原错取段，核正文和新索引两个入口。各原句能支持其唯一用途、独立抽查所有直接消费者后才可签闭。

**已闭成员和 D00。** R254-02 的 248 图末格 A.L700/B.L683、各 252/150/102/150；R255-01 的 216 对；R256-01 的 15 签；R257-01 两侧 E12 各 11 真调用、11 个 int −22 和 2 缺，22 个调用共 66 个 uint 实参，file.c L129 给原形参；R257-02 的 U252 初始 23 字段、7770 字节/a7b95020c19f；R258-02 的 A/B236 指定各 42/20/22/20、16 个不同成功值签、V03.E1 的 428b6c8211cf，及 231/232 的 56 个空终端另有实读。逐件实取原物保全。

| 组 | 冻结与成员、原序 | I260 当期组签（规范／件） | 261 复审 |
| --- | --- | --- | --- |
| D00-254 | R254-01 OPEN、02 已闭 | L986 479e6c2b4d39/2c498c0be6e2 | 01 补证通过且 02 保全后依序全闭 |
| D00-255 | R255-01 已闭、02 OPEN | L987 da9927e8eecc/cacb788795c4 | 01 保全，02 逐阶段原返满足才能全闭 |
| D00-256 | R256-01 已闭 | L988 dd197f90c71c/16df2f8fa982 | 保留有效原闭；本期另签保全 |
| D00-257 | R257-01、02 已闭 | L989 ca6d7eb5a55e/9414f6f43c21 | 两员顺序与原闭保全 |
| D00-258 | R258-01 OPEN、02 已闭、03 OPEN | L990 f52ded3d2a94/2ccfde4409fb | 留首次及追加 03 前后两笔，01、03 均过门且 02 保全才可全闭 |
| D00-259 | 原冻 []、独审新增 [] | L991 79de0cc00ce0/016adde9962e | EMPTY 保留；不增成员或虚构闭判 |
| D00-260 | 原冻 []，独审依次 R260-01、02、03 OPEN | L992 7f5e506c739e/f3fb5c5ca18f | 三个有序成员逐签，全部实证可闭后才可签组闭 |

245–253 的九个原组依次有 3/1/1/0/1/2/2/2/1 员；D00-248 为 EMPTY。原冻、追加、更正、签闭和各自原作者/轮/实刻分别取证。D00-261 只随将来作者实际冻结与独审实际逐笔新增，前后两次分别记。不得在本合同预填一项。

## 110 个旧技术门与当前可证范围

D260.L816–924 所指的 109 个旧原根分属 86 份首次执行件。本席回到各首发提交和首次文件，按原键次复核 1629 个冻结直属字段的键及值字节窗，按当时首签前的原序计 1621 个、实质判据 393 个。U260-01 的第一登记在 D260.L593（首件 3395de5ea931），L594 是修订 B 后的重认，不代替最早一笔。现有 110 门，87 份首发延期件。

下表用每个全 ID 对应一条根；给出首次提交/Blob、根的物理行及含尾原窗签、全组实质字段的规范意义短签、一个本门特有的原证要求和与 EA 的双向边界。按原物的根字段次序和已载实例，区分 auth、构建、对象、原字、读写序及采用，实际不存在的字段留缺。原根路径为结果基目录、首次主题后缀及 deferred-findings.yaml。前 109 行的精确全路径、原键与原字段窗可从下表最后列给出的 D260 单行 root.root_source 与 direct_criteria.fields 取出，必须再到该首次 Git 原件验证值、编码、行和字节。最后一行直接取本期初根。用一次根表、稳定键和逐件明确消费窗即可，避免复制数代总账。

| 旧全 ID | 首次版本/Blob、根、行／原窗签 | 所有实质条件的值签 | 该门的原证要求（节录） | 对 EA 的可复用前提及反向边界、精确来源入口 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | b1399c949365/c81b9a45724b /evidence_boundaries/0 L51–67／56456540ca82 | premises=5245250c1708,unknown=7312061d53fc,reopen_when=9b642b41784f | unknown · 实际活动头、编译器常量探针选择、诊断、产物符号与链接行为 | 只共用八位无符号值。BCD 十位/个位和有效性不给 EA 属性或 BEI，C07 的低位也不给 BCD 输入。 D260.L816 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | b1399c949365/c81b9a45724b /evidence_boundaries/1 L68–82／4777fd42503f | premises=cc061876eecf,unknown=61ea30aa2a8f,reopen_when=c17ccd93d226 | unknown · 实际 RTC 采样、模式、时间及日历字段有效性；越域与副作用输入行为 | 只共用八位无符号值。BCD 十位/个位和有效性不给 EA 属性或 BEI，C07 的低位也不给 BCD 输入。 D260.L817 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 3221fd6694e9/a66a6c581707 /evidence_boundaries/0 L527–546／f9ae19f9c959 | premises=d30acf8e8d61,unknown=e851f47fd025,reopen_when=b0b1465bd693 | unknown · 编译器的诊断、接受状态、预处理的活动声明和生成代码。 | 秒值与日历分解需要日期和时区。EA 表只列配置偏移，计量时刻不能作 RTC 的输入。 D260.L818 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 3221fd6694e9/a66a6c581707 /evidence_boundaries/1 L547–562／c29f337548a2 | premises=1e9f061d7bd1,unknown=bfe0c6c1b7d8,reopen_when=1d655ffbfe5a | unknown · 负秒、全域年代映射、时区、设备采样和外部状态变化。 | 秒值与日历分解需要日期和时区。EA 表只列配置偏移，计量时刻不能作 RTC 的输入。 D260.L819 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | bebc77514916/77c1375c5c4a /evidence_boundaries/0 L474–493／81d43d608ab2 | premises=2903dcd16fd8,unknown=67ca07a831db,reopen_when=922dcaf366d8 | unknown · 当前工具链活动覆盖门／宏与预处理选路、实际 ABI 的联合体布局、接受、诊断和生成指令。 | 同宽非负乘积可作算术校核。EA 的 256 位权展开没有旧乘积的高半、缩放或调用实参。 D260.L820 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | bebc77514916/77c1375c5c4a /evidence_boundaries/1 L494–508／3cbbccd83692 | premises=f3788e6ea86b,unknown=b158263172e6,reopen_when=64c2c94a372f | unknown · 题外位移、s64 最小值、过宽商、零除数及带副作用实参；设备或外界状态无观察。 | 同宽非负乘积可作算术校核。EA 的 256 位权展开没有旧乘积的高半、缩放或调用实参。 D260.L821 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | b96fa017a84c/49c4f06742a6 /evidence_boundaries/0 L841–875／1adf4dc58399 | premises=14837b6c5314,unknown=785004cc37f4,reopen_when=ddd1b7a07343 | unknown · 各构建实际活动宏、头文件选路、真实编译诊断、ABI、机器指令及生成产物。 | 两路可校核小整数商余。EA 的除 16/256 提取没有旧门的步长、舍入边界和采用者。 D260.L822 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | b96fa017a84c/49c4f06742a6 /evidence_boundaries/1 L876–898／9202cfcf5af9 | premises=c1b9772f3d1d,unknown=f6ba82d60710,reopen_when=d151a5921799 | unknown · 负数倍数域、零步长或除数、溢出、不同混合符号、窄类型提升、非 32 位除数及带副作用调用的题外行为。真实运行和设备效果待证。 | 两路可校核小整数商余。EA 的除 16/256 提取没有旧门的步长、舍入边界和采用者。 D260.L823 |
| MyOS2:178:U178-01 | 44222d7c168a/c55110b0bba0 /evidence_boundaries/0 L472–506／588cf47ee207 | premises=909ab6f7dd4d,unknown=d0c336fc68d6,reopen_when=ccd020653c01 | unknown · 实际活动翻译单元、包含搜索路径与顺序、活动 typedef / 宏、编译器及版本/语言模式、实际位宽、ABI、诊断、内联和机器代码。 | 可核无符号掩码的普通结果。EA 的位选没有循环移位或符号扩展，旧带符号条件也不证 EA 视图。 D260.L824 |
| MyOS2:178:U178-02 | 44222d7c168a/c55110b0bba0 /evidence_boundaries/1 L507–540／a8b895ad6c59 | premises=a5c65c2c99b1,unknown=54f9bf5cf46b,reopen_when=5964fa007577 | unknown · 活动语言模式与目标编译器对超范围无符号值到同宽有符号值的实际约定、可能的其他结果/诊断，以及实际代码。 | 可核无符号掩码的普通结果。EA 的位选没有循环移位或符号扩展，旧带符号条件也不证 EA 视图。 D260.L825 |
| MyOS2:178:U178-03 | 44222d7c168a/c55110b0bba0 /evidence_boundaries/2 L541–569／8cabcfcb68b4 | premises=b88ba05fd995,unknown=7f317e4d8bb3,reopen_when=d634e566a208 | unknown · 活动语言模式和目标对负有符号右移的规则以及实际产物中的移位行为。 | 可核无符号掩码的普通结果。EA 的位选没有循环移位或符号扩展，旧带符号条件也不证 EA 视图。 D260.L826 |
| MyOS2:178:U178-04 | 44222d7c168a/c55110b0bba0 /evidence_boundaries/3 L570–602／8660d3953c3f | premises=7b2bdb13b950,unknown=b2c3b5527275,reopen_when=850405a4ceee | unknown · 题外类型或实参、越界下标及副作用情形的具体行为、真实调用点/输入来源/活跃路径、软件实际运行与外部状态。设备或真实 I/O 没有观察。 | 可核无符号掩码的普通结果。EA 的位选没有循环移位或符号扩展，旧带符号条件也不证 EA 视图。 D260.L827 |
| MyOS2:179:U179-01 | 6ffe327fdab7/0366cee79d7c /current_evidence_boundaries/0 L733–773／b693c5f7f138 | premises=a9383da5d8db,unknown=81d6a1226de4,reopen_when=da59e0622180 | unknown · 活动翻译单元／搜索顺序／头与 typedef、编译器版本和语言模式、GNU 形参和属性的实际支持、诊断、实际 ABI／有效对齐、sizeof、填充、… | 可共用已证低字节序。UUID/GUID 的字段次序和对象内存位置各有原证，EA 低字不能确立其身份。 D260.L828 |
| MyOS2:179:U179-02 | 6ffe327fdab7/0366cee79d7c /current_evidence_boundaries/1 L774–814／731c3e534b2f | premises=318205332092,unknown=a369b467ceec,reopen_when=12176bb69b10 | unknown · 负值、超域或有副作用实参的调用、实际调用点及输入来源、内存读取／分区解析、磁盘或固件状态、实际启动与设备行为。 | 可共用已证低字节序。UUID/GUID 的字段次序和对象内存位置各有原证，EA 低字不能确立其身份。 D260.L829 |
| MyOS2:180:U180-01 | 341c0ed276d6/441fb44a45b7 /new_technical_items/0 L507–545／697552d90a76 | premises=950d8e8b0e60,unknown=25a3887ec93a,reopen_when=cc0330140890 | unknown · 实际活动头、搜索顺序、语言模式、位宽、编译器与目标版本、ABI、布局、对象表示和诊断。 | ELF 信息字段与 EA 头均可分位。ELF 类别、符号索引或重定位类型不能定位 PCI 功能，EA 输出也无 ELF 对象。 D260.L830 |
| MyOS2:180:U180-02 | 341c0ed276d6/441fb44a45b7 /new_technical_items/1 L546–568／26e503ca2de4 | premises=024efe5d5466,unknown=55b2b9aed27f,reopen_when=2b154be8abe9 | unknown · 实际调用及实参形态、符号表范围、对象字节序和序列化、文件 I/O、装载及重定位动作。 | ELF 信息字段与 EA 头均可分位。ELF 类别、符号索引或重定位类型不能定位 PCI 功能，EA 输出也无 ELF 对象。 D260.L831 |
| MyOS2:181:U181-01 | f604678d9ef1/3dc3a8a1770b /new_technical_gaps/0 L799–853／1ec50249dd4a | premises=deedb24b11bf,unknown=b4ec0a33ec5b,reopen_when=0130eeff28d6 | unknown · 实际翻译单元、搜索顺序、活动头及宏、真实编译器与目标 ABI、所得整数布局。UAPI 头对实际用户态库或应用的采用待证。 | 已绑定到控制器时设备号只可导航。EA 配置的能力地址不能推出主次设备号及登记，设备号不带 EA 原字。 D260.L832 |
| MyOS2:181:U181-02 | f604678d9ef1/3dc3a8a1770b /new_technical_gaps/1 L854–904／589d566503fe | premises=22621dbfb591,unknown=73059fa1cfbc,reopen_when=9fa12eecad2c | unknown · 实际设备、初始化和调用实参、登记结果、节点状态、磁盘 I/O、动态主号、题外负值／溢出、分区扫描和回调。 | 已绑定到控制器时设备号只可导航。EA 配置的能力地址不能推出主次设备号及登记，设备号不带 EA 原字。 D260.L833 |
| MyOS2:182:U182-01 | 792c5000c8c5/e4507e5d6c53 /new_technical_gaps/0 L777–793／2b2c5cde6d76 | premises=af2df930dfab,unknown=ef775ba5d454,reopen_when=7ccad089bd91 | unknown · 活动翻译单元、头与宏的真实选路、编译器及目标 ABI、实际诊断和产物。 | 同功能且同一视图时可借 BDF 及头身份。类码和派发表不带 0x14 能力位置及原字，EA 不能证该表实际命中。 D260.L834 |
| MyOS2:182:U182-02 | 792c5000c8c5/e4507e5d6c53 /new_technical_gaps/1 L794–809／111b38787c92 | premises=cee138ce65db,unknown=ace23aad1ebb,reopen_when=42a443fe9c53 | unknown · 真实 BDF、VH/Hword/S 的读值及读间一致性、活动表和对象状态、实际入口活动、后续注册、I/O 与设备结果。 | 同功能且同一视图时可借 BDF 及头身份。类码和派发表不带 0x14 能力位置及原字，EA 不能证该表实际命中。 D260.L835 |
| MyOS2:183:U183-01 | e6afac9fce0a/e9a32ec83af6 /new_technical_gaps/0 L736–754／416366a97e86 | premises=c9d326a2d888,unknown=a557ed7e00a4,reopen_when=22e0bdb7481f | unknown · 活动翻译单元、实际选用头及宏、真实工具链与参数、执行字符集、目标 ABI 和产物是否对应。 | 扫描码是键盘字节流。其消费次序无 EA 功能或能力定位，本题低字节不触发键盘读者。 D260.L836 |
| MyOS2:183:U183-02 | e6afac9fce0a/e9a32ec83af6 /new_technical_gaps/1 L755–770／f4db8f7a5d4a | premises=8ae8c0eb9aae,unknown=6bf4c36352b2,reopen_when=c2022860138a | unknown · 真实设备、注册、IRQ、取码可用性、等待时长与唤醒、并发读写、真实 copy_to_user 返回及用户空间观察。 | 扫描码是键盘字节流。其消费次序无 EA 功能或能力定位，本题低字节不触发键盘读者。 D260.L837 |
| MyOS2:184:U184-01 | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/0 L1088–1098／f067e1e05d03 | premises=311469a1899d,unknown=7f73ecdd4f9d,reopen_when=5ecdd51088ce | unknown · 活动翻译单元、头、工具链参数、执行字符集、目标 ABI 和实际产物是否对应。 | TTY 的前景、背景和字符覆盖绑定像素。EA 输入没有帧缓冲及有序写，TTY 记录也无配置槽。 D260.L838 |
| MyOS2:184:U184-02 | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/1 L1099–1109／ecd7329838b4 | premises=e5cb13ddbb95,unknown=bae5c00ed213,reopen_when=644d30f5b1b4 | unknown · IRQ 注册和实际投递、线程的实际启动与调度、计时守卫时间、真实格式化内容和端到端字节传递。 | TTY 的前景、背景和字符覆盖绑定像素。EA 输入没有帧缓冲及有序写，TTY 记录也无配置槽。 D260.L839 |
| MyOS2:184:U184-03 | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/2 L1110–1120／7955c3a7a7f2 | premises=2f2929612a86,unknown=43cf6168ff0b,reopen_when=d55cb7a79c8d | unknown · 真实缓冲地址、容量、pitch、像素格式、并发写者、长位置和硬件实际画面。 | TTY 的前景、背景和字符覆盖绑定像素。EA 输入没有帧缓冲及有序写，TTY 记录也无配置槽。 D260.L840 |
| MyOS2:185:U185-01 | 3e453ef865ee/b0868cf01fcd /new_technical_gaps/0 L1869–1892／bcd81c7cf655 | premises=984bd3ca555c,unknown=65f49564b9fb,reopen_when=af649eefaaee | unknown · 实际选用翻译单元、编译参数和活动头、平台宏、工具链诊断、目标 ABI 与链接产物。 | errno 取名需要实参和映射表。EA 保留属性码按 R 的定义解释，不能据相同数值取错误名。 D260.L841 |
| MyOS2:185:U185-02 | 3e453ef865ee/b0868cf01fcd /new_technical_gaps/1 L1893–1908／3e5c74b88cf8 | premises=bfc9bf646126,unknown=3a5fa14aeca3,reopen_when=76ca8621edde | unknown · 实际到达所需调用关系、ptr 转换值、真正在用的格式规范和缓冲，终端或日志可见结果。 | errno 取名需要实参和映射表。EA 保留属性码按 R 的定义解释，不能据相同数值取错误名。 D260.L842 |
| MyOS2:186:U186-01 | a920ec4d1014/56094b21993c /new_technical_gaps/0 L3733–3748／559cc037ee23 | premises=ec175ca88747,unknown=7ac5c4eae70a,reopen_when=ba2619b753d9 | unknown · 实际活动头、宏、大小类型、翻译单元和编译链接实际对象。 | 位图要求字宽、数组和实际位操作。EA 的低字掩码是一笔标量投影，不提供原位图的读写。 D260.L843 |
| MyOS2:186:U186-02 | a920ec4d1014/56094b21993c /new_technical_gaps/1 L3749–3764／742018361e7a | premises=5a7eb8a0becf,unknown=8ed1e1698fdd,reopen_when=b860c3df3c0a | unknown · 具体编译器的内联、常量传播及产物调用路线，实际操作数与读写状态。 | 位图要求字宽、数组和实际位操作。EA 的低字掩码是一笔标量投影，不提供原位图的读写。 D260.L844 |
| MyOS2:186:U186-03 | a920ec4d1014/56094b21993c /new_technical_gaps/2 L3765–3781／deff99067b86 | premises=090a32a2faa1,unknown=be2c0f027e67,reopen_when=a63716813416 | unknown · 活动 DEBUG／头文件／位操作实现、机器写入、实际集合与缓冲输出。 | 位图要求字宽、数组和实际位操作。EA 的低字掩码是一笔标量投影，不提供原位图的读写。 D260.L845 |
| MyOS2:187:U187-01 | c7ec472fb901/9e1ff679245e /new_technical_gaps/0 L908–923／171c4102cb71 | premises=5b7c4f115ea3,unknown=adf4b96a6286,reopen_when=18b5fca1943c | unknown · 实际启用的头、宏、编译器诊断、翻译单元与链接产物。 | FAT 短名取目录项的 11 字节。若实际磁盘连本控制器可借设备身份，目录项与 EA 原字仍各自取得。 D260.L846 |
| MyOS2:187:U187-02 | c7ec472fb901/9e1ff679245e /new_technical_gaps/1 L924–939／7017848c1caf | premises=48eb8a064436,unknown=13713eea5f0d,reopen_when=5a1f78ecec7d | unknown · 实际调用传入的别名字节及长度、短名生成条件、槽缓冲和持久化盘面字节。 | FAT 短名取目录项的 11 字节。若实际磁盘连本控制器可借设备身份，目录项与 EA 原字仍各自取得。 D260.L847 |
| MyOS2:188:U188-01 | 40460128d004/a7234c53395b /new_technical_gaps/0 L930–940／61798bf7a2ff | premises=96ca1b7fb401,unknown=199f49f6e727,reopen_when=fcda3a948cf6 | unknown · 有效编译配置、活动头与宏的展开、整数 ABI、实际翻译单元、编译和链接产物。 | 同控制器与 ATA 设备已对应时可导航。容量取识别数组和 n_sectors，EA 标志和低位不表示介质容量。 D260.L848 |
| MyOS2:188:U188-02 | 40460128d004/a7234c53395b /new_technical_gaps/1 L941–951／52a8c694e7f2 | premises=35d0012665f3,unknown=e07777f5bd24,reopen_when=ca9a1bc31850 | unknown · 实际运行进入容量段的设备、经解码的输入识别字、首次写前、清零后和回填后的 n_sectors。 | 同控制器与 ATA 设备已对应时可导航。容量取识别数组和 n_sectors，EA 标志和低位不表示介质容量。 D260.L849 |
| MyOS2:189:U189-01 | e8a607809191/cbf9e9cb4833 /new_technical_gaps/0 L2126–2160／7d91989865cc | premises=c59b60b7936e,unknown=3dec3119e29a,reopen_when=82b78b17e11a | unknown · 实际启用配置、使用的头与声明、编译器选项与诊断、翻译、对象及链接产物。 | 磁盘名称需要设备实例和命名字节。EA 的 BEI 即使对应 BAR 也不产生盘名，盘名不定位能力记录。 D260.L850 |
| MyOS2:189:U189-02 | e8a607809191/cbf9e9cb4833 /new_technical_gaps/1 L2161–2189／1bdccdb849c3 | premises=2c3191b7f757,unknown=f45deafb3404,reopen_when=5925d846a52b | unknown · 实际探测所取设备与 j、当时源名、初始化及复制前后目的字段全部字节和用户可见名称。 | 磁盘名称需要设备实例和命名字节。EA 的 BEI 即使对应 BAR 也不产生盘名，盘名不定位能力记录。 D260.L851 |
| MyOS2:190:U190-01 | 06c13a4e7176/d96df92b3c61 /new_technical_gaps/0 L913–928／cf4b5504dec9 | premises=917b8a35b862,unknown=cc40f1a83929,reopen_when=5f63225de15c | unknown · 实际纳入的翻译单元、头路径和最终宏、编译器和参数、诊断、对象以及链接映射或符号。 | 扇区大小、偏移和长度来自 ATA 字。条件关联设备后仍需各自原字，EA Base/MaxOffset 不给扇区单位。 D260.L852 |
| MyOS2:190:U190-02 | 06c13a4e7176/d96df92b3c61 /new_technical_gaps/1 L929–943／e1e5e305c849 | premises=7d9867d3b5ee,unknown=4139109ebb7d,reopen_when=00d87282f142 | unknown · 真实设备和该次调用的标识原字、选中的 qc、调用/返回、宏的实际值及字段在不同时间的状态。 | 扇区大小、偏移和长度来自 ATA 字。条件关联设备后仍需各自原字，EA Base/MaxOffset 不给扇区单位。 D260.L853 |
| MyOS2:191:U191-01 | bca848e9ff22/d4d815625f1d /new_technical_gaps/0 L1920–1936／b6d773508bb7 | premises=9155144a6715,unknown=05233effcec3,reopen_when=3dcd7f8613a4 | unknown · 该次构建生效的配置、实际编译参数与头路径、活动定义与已装入的目标对象。 | ATA 多扇区计数由识别字和 taskfile 采用。EA 数量是能力项数，任何数值相等都不证明同一读者。 D260.L854 |
| MyOS2:191:U191-02 | bca848e9ff22/d4d815625f1d /new_technical_gaps/1 L1937–1951／a0a4c1a9adc5 | premises=c0dbe76c74b6,unknown=c058f4893f81,reopen_when=263083f8d1e3 | unknown · 同一设备和同一配置调用的 W47、W59 原字，进入和离开所选段的字段、后续实际消费者、同一次传输的消费量与时点。 | ATA 多扇区计数由识别字和 taskfile 采用。EA 数量是能力项数，任何数值相等都不证明同一读者。 D260.L855 |
| MyOS2:192:U192-01 | 5d728b2a17cd/58841c9fb573 /new_technical_gaps/0 L3353–3399／61ecd11e0dca | premises=ed28731efe41,unknown=9a1be504700c,reopen_when=6406a575cb38 | unknown · 与固定源匹配的实际构建配置、使用的头和宏、链接及装入对象身份。 | ATA taskfile 的 LBA 字节和 EA 的资源低字在不同地址空间。控制器绑定仅可导航。 D260.L856 |
| MyOS2:192:U192-02 | 5d728b2a17cd/58841c9fb573 /new_technical_gaps/1 L3400–3434／e9505acc85e7 | premises=94a1e8ab7099,unknown=f3969b33fb85,reopen_when=f3b8f4cba37e | unknown · 同一设备同一命令的任务文件输入、高位取得条件与原读数、入段旧值、实际消费者与时点。 | ATA taskfile 的 LBA 字节和 EA 的资源低字在不同地址空间。控制器绑定仅可导航。 D260.L857 |
| MyOS2:193:U193-01 | 6d5a42f56122/f88a0a4333ba /new_technical_gaps/0 L266–266／a9a5c78a2bc6 | premises=1b2ff83bd1a6,unknown=c26d7b0fa61a,reopen_when=f6e63474ba7d | unknown · 实际装入对象以及同一设备在该次配置中的 IDENTIFY 原字和配置前后 flags。 | 刷新能力位与实际命令入口各自取证。EA 的 Enable 仅属于这条能力项，不能证刷新或相反。 D260.L858 |
| MyOS2:194:U194-01 | 1c334a46913b/f7244bcd63b3 /new_technical_gaps/0 L315–315／68bcd3d05fbc | premises=4cb675717a23,unknown=47dd0aa4e4de,reopen_when=9ad1f547c7fa | unknown · 一次实际到达 myos_ata_qc_issue 的 qc->tf.protocol 与所选被调者。 | ATA 协议类别的原始枚举与方法须独立确定。EA PP/SP 的属性分类不参与该选择。 D260.L859 |
| MyOS2:195:U195-01 | 5609a30d6b6b/cf9118a9a75f /new_technical_gaps/0 L233–233／3ac724bd08d8 | premises=1e9c68791e36,unknown=59c2c18e8a9c,reopen_when=0ca0f24229a1 | unknown · 一次实际消费时同一设备的 W86、W119、W120，及调用和返回值的对应。 | ATA 诊断支持和启用来自配对识别字。EA 主次属性是独立字节，不能恢复诊断读者或字段。 D260.L860 |
| MyOS2:196:U196-01 | c1f4a50dcee0/6a73a3eb70f8 /new_technical_gaps/0 L175–175／93e9c6b2e554 | premises=f491aaee1bee,unknown=24cf01081bd3,reopen_when=e5c2ee329af1 | unknown · 同一设备时点的 W76/W78、当前装入对象或宏实际展开的入口、各定义消费值与返回。 | SATA 支持、启用及有效性守卫与 EA 能力 ID、项计数字段的所属视图不同。 D260.L861 |
| MyOS2:197:U197-01 | cc6afad68774/76c29ce79ada /new_technical_gaps/0 L252–252／44a31fb5f001 | premises=6187fc4ccedb,unknown=453d694bfaed,reopen_when=66144a3f2a32 | unknown · 某一设备时点 W206、实际装入对象及该次调用确实读取和返回的关联记录。 | SCT 来自 W206；条件关联同一控制器也不会产生磁盘标识字。EA 的 mask 只用于当前能力记录。 D260.L862 |
| MyOS2:198:U198-01 | b726e21576be/2e987252e037 /new_technical_gaps/0 L418–418／9850985475bc | premises=bf038daacbfd,premises_source=536a8e80d66c,unknown=60bffd1520c9,reopen_when=8fc92faeec5b,reopen_source=d18e9c296f55 | unknown · 同设备时点的状态字节、配对装入对象、相应入口是否消费及实返值。 | ATA 状态和错误返回具有自己的优先级。EA 文本可分属性保留码，但没有状态寄存器实返或传播。 D260.L863 |
| MyOS2:199:U199-01 | e0e958f2f59d/7ec8b1f35322 /new_technical_gaps/0 L170–170／48c16976fc83 | source_scope=5ceb3e080acc,premises=2ea603b977cf,unknown=47685a102b95,reopen_source=c368db61fd68,reopen_when=81ea7bd982cf | unknown · 可关联同一设备、同次 IDENTIFY 与装入对象的原四字、当次函数消费与返回、同期缓存实际状态。 | 缓存设置取 ATA 字及设置谓词。EA Writable/Enable 的两位不表示磁盘缓存启用或设备实际行为。 D260.L864 |
| MyOS2:200:U200-01 | 1e3cea1b4afd/beebd5fe6c80 /new_technical_gaps/0 L166–166／cbcc3514c58f | source_scope=3b831afbcf78,reopen_when=e8d137f8c8d7 | reopen_when · 具备相应分析权限并有同一版本、同一次调用可关联的既有记录，能核实际装入对象和对应分类表、调用入口、原始字节或有界源与目标内容及可观察的转换结果。按具… | 字符大小写映射使用字节表。EA 属性虽可为 0x41，却没有字符类型或表访问；旧字符无 EA 坐标。 D260.L865 |
| MyOS2:201:U201-01 | 98129d5da5ed/3275c3664b30 /new_technical_gaps/0 L174–174／c6c452515dd3 | reopen_when=633f1c8c51b5 | reopen_when · "有相应分析权限，并可追到同一固定版本、同次调用的既有记录时，核装入对象、编译后采用的分支或内联形式、当时位宽和页粒度、带单位的当次输入与返回或上游… | 页阶数、向上取整与分配尺寸另证。EA 低字遮位不足以提供字节长度或页数，页数也不定位 EA 项。 D260.L866 |
| MyOS2:202:U202-01 | 477102a8ac40/92c677039d6b /new_technical_gaps/0 L148–148／871cf9a129ed | evidence_needed=76f1c22a421a,reopen_when=92e004e91e8b | evidence_needed · 先具备相应分析权限。取得同一固定版本构建及可定位的装入对象、实际入口与选支。保全同一次调用的叶与 EAX/EBX/ECX/EDX 原字、当次结构体的… | CPU 厂商和型号取 CPUID 叶。普通 32 位拆字可复核算法，各叶和 PCI 功能不能互给原证。 D260.L867 |
| MyOS2:203:U203-01 | a057d8d960e4/c5be26050255 /new_technical_gaps/0 L152–152／e3c29607255d | authorization_needed=b6c1e8c36da5,evidence_needed=2d9a4c4a3171,reopen_when=c9b27110bff0 | evidence_needed · 同一固定构建及实装对象、实际 CPU 与可关联的一次入口，分辨每处 08 的当次四槽、选支、可核的实际调用/回调及同一结构体逐时点的写入记录。 | CPU 缓存组路和线长另取 CPUID。EA ES 是三位原码，布局结果不能推出缓存几何。 D260.L868 |
| MyOS2:204:U204-01 | 37f4f7283f87/0c80e8b70623 /new_technical_gaps/0 L158–158／84abf0e32ef0 | authorization_needed=e142eff9f631,evidence_needed=608f1c87a6e3,reopen_when=592f244f07bf,scope_origin=3b4407505b84 | evidence_needed · 同一获准构建、翻译单元和装入对象，实际 CPU 和同一结构体，两次实际入口，逐次叶/子叶与四输出槽、两张掩码，以及可定位写前、清后、置后和返回状态。 | CPU 能力位须定位特性字和活动构建。EA 布尔位及读者不能从 CPU 特性得到或证明它。 D260.L869 |
| MyOS2:205:U205-01 | 8a36a195b4bd/5c86e7df9055 /new_technical_gaps/0 L167–167／e8652db29612 | authorization_needed=f6624051729f,evidence_needed=7495bf58079c,reopen_when=ce836cbdadb0,retain_U204_independent_condition=0da7d83ddb5f | evidence_needed · 可关联到同一构建、翻译单元与装入对象，同一 dentry/inode 的实际调用入口、前后 d_op 与 i_op、i_opflags/i_mode… | dentry 类型来自缓存对象状态。EA 能力项独立于 VFS 对象，不能由其类别认定文件类型。 D260.L870 |
| MyOS2:206:U206-01 | f0a53e9be8cc/82d096df3a93 /new_technical_gaps/0 L683–683／7e915d0869d8 | authorization_needed=4f637f93fe72,evidence_needed=a815364c6fa5,reopen_when=974aa7f0f490 | evidence_needed · 同一构建、翻译单元与装入对象，同一张表及 type 对象身份、有效名字原字节、登记、注销和读者的有序调用、HEAD/next 槽、fs_supers… | 文件系统类型登记和查找须实证类型表与名字。EA 归属需要 PCI 功能和能力基址，两表无同键。 D260.L871 |
| MyOS2:207:U207-01 | b95a7b943914/52d13a9cc2a1 /new_technical_gaps/0 L1209–1328／8ed20b9ab9c6 | authorization_needed=3736f82c369c,evidence_needed=a5f402f8aa3a,reopen_when=1e2626e31672 | evidence_needed · - 关联同一构建、翻译单元与实际装入对象，证实实际使用的回调实现及资格。 - 标出同一 dentry、d_sb 对应超块与实际 s_op、statf… | statfs 需要 superblock 及输出字段。EA 低位视图没有块或文件计数，文件系统统计也不给 EA 原字。 D260.L872 |
| MyOS2:208:U208-01 | 00c3e397cfe8/b57b7087955b /history_records/129 L5841–5841／dfd7258f4f33 | reopen_when=c312edede522,authorization_needed=5a08f3bc4663,evidence_needed=3b32884d677d | evidence_needed · ["把同一构建、翻译单元和真实装入对象连到所用的固定源码或可归属差异。","绑定同一父 inode / sb / s_fs_info / 子嵌入对象… | tmpfs inode 创建与实例字段不进入 EA 资料。共用普通整数单位不提供相同对象或事件。 D260.L873 |
| MyOS2:209:U209-01 | c1aa06f3db5c/688599f4a9fc /new_technical_gaps/0 L1210–1210／3e8e152ad43e | reopen_when=6e3b0e40aef3,evidence_needed=cbff24fdaa34 | evidence_needed · ["将同一构建、翻译单元、实际装入的回调和列表定义连到对应源码。","绑定同一个 P/SB/H、三个普通子项、两份 file、各自 cursor 与… | dcache 目录游标及遍历对象与 PCI 能力项视图有不同身份。首项偏移不表示游标实际移动。 D260.L874 |
| MyOS2:210:U210-01 | 70ec23a6e021/e92eca9bbbae /new_technical_gaps/0 L187–187／dc942d988a7c | authorization_needed=b32cf3e6ecd3,reopen_when=e9374f5927a9,evidence_needed=b2ca7ba411cb | evidence_needed · ["把同构建、配置、翻译单元及实际装入实现绑定到固定源码。","绑定同一挂载树、各内嵌 vfsmount、目录项、mountpoint、SB、锚与链… | mount 树路径遍历需要挂载点和父子关系。EA 的桥角色只说明本题布局，不能证实际挂载关系。 D260.L875 |
| MyOS2:211:U211-01 | 65bdd0f9361d/d9c39d4bd39f /new_technical_gap L201–201／21e8c5561356 | authorization_needed=7b3d2e0d182d,reopen_when=e9f18ce8ad45 | reopen_when · Owner 另授同构建对象观察权。把源码、配置、翻译单元和装入实现相联，取得同一次调用的类型、ops、参数、有序回调、根、超级块、外层与嵌入挂载、清… | devtmpfs 的挂载上下文、返回和名字需原观察。设备节点与功能的独立绑定至多帮助导航到配置身份。 D260.L876 |
| MyOS2:212:U212-01 | 3c125777367a/929aa725b8da /new_technical_gap L505–505／619b032fd771 | authorization_needed=dce54f8f1fcd,reopen_when=e0ab513c994e,evidence=71dcefbc0a37 | reopen_when · 绑定固定源码、配置、翻译单元和实际装入实现。实取操作表及回调、分配层实返、容器与 inode 成员关系、链环与类型化号字段的写入时序、同号登记前后查… | 块设备 inode 查找依赖块设备号和映射。EA 资源要额外绑定控制器和能力项，两方向均需另证对象。 D260.L877 |
| MyOS2:213:U213-01 | ec37b2660cd3/9353dd80a875 /new_technical_gap L1976–1976／3bf4e4068767 | authorization_needed=50cedbd38119,reopen_when=475c153d28a0,evidence_needed=3bfc9f2a1ce9 | evidence_needed · ["记录定点代码与实际配置和翻译对象的对应", "辨认 D、槽址、B0、各 P 结点及 next、cdev 和内嵌 kobj 的身份", "比较跨主… | 字符设备区间登记按设备号范围。EA 低地址位并非该范围的起止，名称登记不能反推出配置字。 D260.L878 |
| MyOS2:214:U214-01 | ab5082b86f47/44c196272970 /new_technical_gap/gates L3200–3200／7c7ff8eb5892 | authorization_needed=2223b1fc2ade,evidence_needed=69ab9275de30,reopen_when=9988e329dd0c | evidence_needed · ["辨别实际表头，定时器或任务结构中的嵌入结点，以及结点所存前驱可写槽。", "记录迁移前后的头、链与前驱槽，以及摘除前后链、结点字段和调用返回。"… | hlist 需要节点身份与有序指针写。EA 模型只取独立标量和元组，不能给予链表所有权。 D260.L879 |
| MyOS2:215:U215-01 | db74f81d30f9/a7db623e07f0 /new_technical_gap/gate L4917–4917／694ff0864d25 | authorization_needed=0d594e136fe8,evidence_needed=843942e28c12,reopen_when=1c4b2d7ac92b,scope=a6cb36187892 | evidence_needed · ["可信同实例原始记录可区分 G.part0、另一分区和 I0/Ip 的对象身份。", "分别取得扇区数、字节读数和 inode.i_size，记录… | 块设备容量读视图以扇区、大小和设备为证。EA MaxOffset 低位单独不能换算容量，后者也不识别 EA。 D260.L880 |
| MyOS2:216:U216-01 | d4b4805b5cd6/cbb2c3667c7d /new_technical_gap L3735–3735／f5251389869a | scope=b29c1b3a1dd2,authorization_needed=b813f8e90b4d,evidence_needed=f127f6833ccd,reopen_when=190257e08e92 | evidence_needed · ["绑定同一构建、配置、翻译单元和实际装入实现到固定源码。", "绑定同一队列锚及各普通节点、连续区间端点和查询节点身份。", "提供同次各操作的可… | 队列区间移尾和两端出队要节点和写序。EA 首项坐标是普通配置偏移，不能充当队列节点。 D260.L881 |
| MyOS2:217:U217-01 | aac6ed240413/522770f17858 /new_technical_gap L117–117／7bfa733e546e | scope=d8310cdf6ea8,authorization_needed=231a24e2c606,evidence_needed=2e5aeaf7731e,reopen_when=8f4081d48259 | evidence_needed · ["同一构建、配置、翻译单元及实际装入实现的原始身份。","同一设备、bus/devfn、同一次调用及实际经过的入口。","对应该处 offset/… | 同功能同次观察可共享头类型与多功能位，P93–97/120/125–126 支持这项静态交集；EA 的 ID、数目和各字另证。 D260.L882 |
| MyOS2:218:U218-01 | de0a3519c60a/34dcb3a025d1 /new_technical_gap L461–461／4f0134a95f8c | scope=c85d164eeb02,authorization_needed=5c97a6b15926,evidence_needed=6a482bf5805c,reopen_when=34e46699c154 | evidence_needed · ["同一构建、配置、翻译单元、实际生效函数或内联调用点。", "同一超级块、sbi options、inode 以及所属私有对象。", "请求模式、… | FAT 模式和属性在目录项及 inode；EA 属性在配置首项。实际绑定磁盘也不能把两种属性当作同一字段。 D260.L883 |
| MyOS2:219:U219-01 | 10f03c00a907/299336a5d1dc /new_technical_gap L469–469／c4fbd28055fc | scope=e8c0b18566f8,authorization_needed=483cf3302803,evidence_needed=2626e737cd2d,reopen_when=88baf0727e0f | evidence_needed · ["同一构建和翻译单元的配置来源、CONFIG_MULTIUSER 实际定义状态。", "所选投影体及同一谓词函数或内联使用的可定位原始记录。", … | UID/GID 要各自类型、配置和比较调用。EA 标识类别在 PCI 命名空间，没有进程或者凭证读者。 D260.L884 |
| MyOS2:220:U220-01 | b66fb134d84a/43586e51f037 /new_technical_gap L118–118／1f37f2fb67bd | scope=28f4f9990068,authorization_needed=a86448795a06,evidence_needed=cdb7bd9558be,reopen_when=4487ebfc3f24 | evidence_needed · ["同一构建的翻译单元、宏选择及装入的 setter 和 task_nice 体。", "普通池种类、槽和 attrs；同一成功 worker 与 … | nice 和优先级的映射用任务和 worker。EA 代码和优先级无共同输入，不能双向代证。 D260.L885 |
| MyOS2:221:U221-01 | 9810123f7254/1e92fd7efea2 /new_technical_gap L302–302／f2f9f8742b97 | scope=25492b6c2ca2,authorization_needed=20a0ed15a6a6,evidence_needed=8e6b8f316cfb,reopen_when=d1b64f5baaba | evidence_needed · ["指定构建实际选择的宏、定义体和装入的作用域。", "同一稳定持有的物理段及可归属的首槽、相邻有效 folio 身份和顺序。", "相连时序内的真… | folio 的页数及区间以页对象和页号为证。EA 的低位遮罩无法给页数，页区间也不能定位 EA 首项。 D260.L886 |
| MyOS2:222:U222-01 | bff88e261b48/6162a2c185ce /new_technical_gap L367–367／83d85f2133a7 | scope=fa81af5d090c,authorization_needed=3328e7211ae5,evidence_needed=05a283a9d98c,reopen_when=dba00495fd07 | evidence_needed · ["固定构建实际纳入的源定义、宏与调用分支。", "可归属到同一构建和观察实例的普通非敏感 b/d/f 与寄存器编号、字段读取来源和时序。", "当… | 同一功能的总线与 devfn 可条件复用。它们不给标准能力基址或原字，EA 自身也没有枚举这对坐标。 D260.L887 |
| MyOS2:223:U223-01 | f87b6085b1a0/62bc7bbd29f8 /new_technical_gap L395–395／7aa15f6b03a5 | scope=45b04c0c29e6,authorization_needed=0be2e005492b,evidence_needed=50db0412e6aa,reopen_when=2f1f799b2180 | evidence_needed · ["同一固定构建的 signal 与位操作定义来源及生效选体原始证据。", "能归属同一任务和共享信号对象的三个原始字、同一屏蔽字及当时的类型槽。"… | 待传递信号从任务和信号集合选择。EA 属性值及 Enable 不是信号编号或调度结果。 D260.L888 |
| MyOS2:224:U224-01 | 1031eea0aeac/03eb91bfa6d5 /new_technical_gap L416–416／6e3d503a5491 | scope=2d43a140e23d,authorization_needed=af0631657a6d,evidence_needed=36a51fc50f67,reopen_when=82643f5beed1 | evidence_needed · ["同一指定构建的小端、packed 结构、候选 __le16/__le32/u64/loff_t 类型及三处实际选体的原始依据。","按一份有来源… | FAT 首簇高低字段归属于目录项。EA 的低位和 64 位旗不可作簇号，卷身份须另绑到同一设备。 D260.L889 |
| MyOS2:225:U225-01 | edd14796a535/44f958b07364 /new_technical_gap L40–40／f7ae2f8afa7d | scope=27617bd11d0a,authorization_needed=8de4e3f4d9de,evidence_needed=3253265ba389,reopen_when=ab6fb53c1fb3 | evidence_needed · ["指定同一构建的 __KERNEL__、__x86_64__、非 ILP32、非汇编、unsigned long/字节宽度、_NSIG_WORDS… | 信号屏蔽字的增删需要任务字及位序。EA 的只读两旗没有屏蔽写入，旧屏蔽位也不给配置字。 D260.L890 |
| MyOS2:226:U226-01 | 24f58445072b/bd9fe22ce6c9 /new_technical_gap L43–43／bc1f93b071ab | scope=2d8a49e5ff3d,authorization_needed=fa44c2f605f9,evidence_needed=3d464ef8c28b,reopen_when=9002e71363af | evidence_needed · ["指定 x86_64 LP64 构建的实际 DEBUG 定义及数值、头文件的 DEFINATION 门和选中定义，以及 bool、uint、ulo… | worker 空闲阈值依赖池、计数和时刻。EA 项数不能作空闲数量，阈值也不识别 PCI 能力。 D260.L891 |
| MyOS2:227:U227-01 | 4e2486c25b41/aea4ec745128 /new_technical_gap L41–41／5a277a45ec9c | scope=bd677820cb05,authorization_needed=4c550bf7af15,evidence_needed=f6c0d9393b31,reopen_when=20b0b0da176c | evidence_needed · ["Owner 指定的构建身份、目标的基本整数位宽、enum e820_type 的实际兼容类型、按值传入 printk 的变参类型，以及活动 pr… | E820 内存图与 EA 可能都涉及范围。要断言相同映射须各取地址和归属；本题仅给 EA 低部及旗。 D260.L892 |
| MyOS2:228:U228-01 | 653a77340578/3dd9c3427c38 /new_technical_gap L43–43／b6be043c02b3 | scope=8c81517fa54d,authorization_needed=752b68a77b04,evidence_needed=4b08df5f272c,reopen_when=9471482bcfa3,related_prior_scope=610007dd9019 | evidence_needed · ["固定构建标识、实际类型位宽与选择的 do_div、min 及换算体、可把目标函数与调用点对应的链接原证。","同一次有效调用的稳定 mult、m… | clocksource 转换跨度源于掩码、乘数和移位。EA 掩码选低地址有效位，不提供该时钟的单位或频率。 D260.L893 |
| MyOS2:229:U229-01 | bbab61ed8fc5/fd3b4d568a2e /new_technical_gap L44–44／982ee9bada3a | scope=802be927749b,authorization_needed=b89a6fac1228,evidence_needed=de882dcfa852,reopen_when=fabf73d73dc2,related_prior_scope=64e528778795 | evidence_needed · ["指定构建的声明、定义、修饰、整数类型及链接或内联来源。", "同次调用者、同一时基上两个稳定纳秒实参及对应返回值。", "直接三值和两个包装布尔… | ktime 比较需要两个有型时刻。EA 字是稳定配置给值，取样签时不是这些函数的输入。 D260.L894 |
| MyOS2:230:U230-01 | a17d072bca0f/459cf9b5ac2b /new_technical_gap L43–43／7842da0ce81f | scope=ece3c85d263b,authorization_needed=2e973343df02,evidence_needed=7bd9c4c02bd0,reopen_when=82d93ec0daae,related_prior_scope=babad4c25168 | evidence_needed · ["可定位到同一构建的翻译单元、启用头和四入口实际选体或内联位置。", "同一有效对象与操作次序，合法、非敏感的成员前后值和上界来源。", "同次 … | FAT 表项游标要卷、簇、表缓冲及偏移。EA 的能力相对地址不能证明游标或相反。 D260.L895 |
| MyOS2:231:U231-01 | 93e971b89b89/9fb8afaa2820 /new_technical_gap L44–44／4a1db84c7b3b | scope=4d0d3da803fa,authorization_needed=28ff8e011fd2,evidence_needed=e74fbec21d85,reopen_when=7c4df3305248,related_prior_scope=022ea6c6b4d3 | evidence_needed · ["有权查阅的固定构建、启用头、翻译单元与实际入口或宏展开对应，分别定位四项查询。","同一有效 inode 和其 i_sb 超级块，实际 s_fl… | VFS inode、超级块标志有各自持有者。EA Writable/Enable 不表示只读挂载，挂载标志不表示 EA 访问。 D260.L896 |
| MyOS2:232:U232-01 | 96d61c257a5b/850cb82bdc8b /new_technical_gap L39–39／b68a07fa1147 | scope=507c3936ee81,authorization_needed=a886c82ee323,evidence_needed=5271ed34951f,reopen_when=78998ff71117,related_prior_scope=ea540bdfbcd4 | evidence_needed · ["指定构建中的活动定义与调用位置，以及同一次有效总线对象和实际根表绑定。", "路由判断以前的两槽身份、实际选择的槽与成员以及真实六个带类型实参。… | 同一 PCI 功能时，已证根总线、ops 及读返回可作取得背景。仍需 EA ID、实际位置、读序和采用，字段投影不能证明调用路由。 D260.L897 |
| MyOS2:233:U233-01 | 1887885a9b4a/907ed5d9a69c /new_technical_gap L460–480／3e204b809a49 | scope=d0a730f664ef,authorization_needed=e6b108791eaa,evidence_needed=84c70901852a,reopen_when=bc491a26e728,related_prior_scope=b3caf5d98d81 | evidence_needed · ["同一设备与同一时点的 W75、W76、W78 原始值及设备、端口身份", "同次实际消费者、参数与有类型结果", "同次相关端口的实际标签类别、… | ATA 队列标签和深度归设备及队列。EA 项数、BEI 或属性不表示队列深度；若关联控制器须原证。 D260.L898 |
| MyOS2:234:U234-01 | 18df5fdb3297/b7e19df11492 /new_technical_gap L455–475／297e975d3efc | scope=0881ba7ac371,authorization_needed=068c42bde1af,evidence_needed=a832372d4849,reopen_when=962fa6e533d7,related_prior_scope=85f1caa857f7 | evidence_needed · ["指定构建、同一设备，同一采集时点及该次能力起点与有名头字的角色", "适用相对位置的原始 DWORD 及与实际直接消费者入参类型、调用结果的对应… | 这一旧门是 PCIe 扩展头及 next。EA 是标准 ID=0x14、单字节 ID；只有已证同功能可共享，不能套扩展 H 格式。 D260.L899 |
| MyOS2:235:U235-01 | 86f1323a969d/6b8123553def /new_technical_gap L465–485／eb5296da3e9c | scope=e5af0c45d0ba,authorization_needed=17716855ba18,evidence_needed=eab75a76a1d7,reopen_when=a3cf3cb1b6c5,related_prior_scope=a78d89f60478 | evidence_needed · ["同一采集时点该端口的能力起点，+0x0c、+0x12、+0x2c 各自实际存在性和同次原字。", "该端口能力速率及宽度、协商速率及宽度、向量的… | 链路速度和宽度从 PCIe 能力的独立字读取。共享 BDF 时 EA 也只给当前记录，不给物理链路状态。 D260.L900 |
| MyOS2:236:U236-01 | 360b02f915bb/4ec1186c6baf /new_technical_gap L441–461／df6bdd331424 | scope=079ef68c538a,authorization_needed=ce7edeed482a,evidence_needed=c4be43e5777e,reopen_when=6399ed74c33a,related_prior_scope=39dc01ceb412 | evidence_needed · ["同一功能同次配置头布局及带归属的 BAR 槽号与原字。", "64 位搭档或扩展 ROM 的实际偏移、存在性与原值。", "所归属地址或 ROM… | 普通 BAR 槽与 BEI=0…5 有编号交集。须同功能、同槽独立映射后再比较；C02 的 BEI=5 不能推出 BAR5 原字或分配。 D260.L901 |
| MyOS2:237:U237-01 | e355cab05900/c0d0467dc143 /new_technical_gap L465–485／3ba99d4f6807 | scope=9d0b4a87f76b,authorization_needed=689daa52a88b,evidence_needed=29b2fb48116f,reopen_when=47c62a059088,related_prior_scope=61bb21d6a1af | evidence_needed · ["指定构建、同一桥功能与一次同源观察的原始身份，含同次头型及窗口种类。", "相应成对低段与适用的成对高段各自准确偏移、字段角色、存在性及原始字。… | 桥窗口和 EA 桥属性可关联同一桥。传统桥基址限址与 EA Base/Max 低部来源和位权不同，须独立读证。 D260.L902 |
| MyOS2:238:U238-01 | 4d0667cc35aa/e52b0c25856c /new_technical_gap L8252–8272／561780e99b54 | scope=0841a4375f86,authorization_needed=9232939e7892,evidence_needed=2a2a7c471908,reopen_when=ec1047206cb7,related_prior_scope=2d9a203be1b2 | evidence_needed · ["指定构建、同一功能、同一次观察、PM 能力 ID 和可归属起点的直接记录。", "PMC 与 PMCSR 各自偏移、独立存在性与 16 位原字，… | PME 能力及状态写回使用 PM 能力。EA Enable/Writable 与 PME 所处位置及动作不同，只可借已证功能身份。 D260.L903 |
| MyOS2:239:U239-01 | 543c9318f48f/89b0ab70df72 /new_technical_gap L880–900／3520b25f958c | scope=0f97a7cf8834,authorization_needed=5c95b711ce4b,evidence_needed=9a0f5869c8d9,reopen_when=ea357fa9c776,related_prior_scope=fef38d38735b | evidence_needed · ["Owner 的本次另授权和指定构建标识，及同一次观察的功能坐标和传统 PCIe 能力起点。", "能力和控制两槽分别记录实际偏移、宽度、存在性及… | MPS/MRRS 属 PCIe 设备控制。EA 属性和 ES 不是载荷/请求大小，二者须各取同次正确原字。 D260.L904 |
| MyOS2:240:U240-01 | d061f4e639bd/647877a061ad /new_technical_gap L950–970／677afdf239e6 | scope=aa726fe48176,authorization_needed=af894ec4dc06,evidence_needed=407b12a8827a,reopen_when=15b7eafbc8ee,related_prior_scope=3f4ea7b61b99 | evidence_needed · ["Owner 对指定构建、端口和同次真实观察的另行授权，构建标识和端口坐标。","该端口的传统 PCIe 0x10 能力起点、Slot Imple… | 插槽指示灯需槽能力与控制状态。EA 的 Enable 在项头，与实体槽状态或实际灯无直接取数关系。 D260.L905 |
| MyOS2:241:U241-01 | 3dbc6507b24f/797d9ad2d5f1 /new_technical_gap L937–957／627b27fbe2c7 | scope=95035f7036bb,authorization_needed=ecdce0a01520,evidence_needed=5fdf512f9fa9,reopen_when=88f7434bfdce,related_prior_scope=3a4cbadf5e54 | evidence_needed · ["Owner 对指定构建和同一 PCI 功能此次观察的另行授权、构建标识和功能身份。","该功能的真实扩展能力 0x0004 起点及同次头字。",… | 功率预算数据和选择寄存器有读序。EA 主/次属性和记录低字独立于功率读者；同功能只共享身份。 D260.L906 |
| MyOS2:242:U242-01 | 5df11af3e106/b598ce42ceb0 /new_technical_gap L887–907／570d4abb6335 | scope=f65c62410dfc,authorization_needed=cf018b3d138d,evidence_needed=f4c64078eb0e,reopen_when=e49979c9ed52,related_prior_scope=c3481fb2b78c | evidence_needed · ["Owner 另行授权该项观察，指定有效构建，并有同一普通卷／挂载实例及当次分配的原始身份。","实际采用的超级块与扫描路径，分区起点、BPB 相… | FAT32 FSInfo 源为卷缓冲和签名。EA 属 PCI 配置，需控制器—盘—卷链才可导航，各自原字不相推。 D260.L907 |
| MyOS2:243:U243-01 | 248f7d64c185/7f0b35cc318a /new_technical_gap L954–974／2258f5677dab | scope=4596050abbb6,authorization_needed=61e22c443faa,evidence_needed=2181a8e5b571,reopen_when=121e19eb14e8,related_prior_scope=718d46688859 | evidence_needed · ["Owner 对指定构建和同一 PCI 功能一次普通观察另授，给构建身份和该功能身份。","所选传统能力 05 或 11、功能实际能力起点、控制字… | MSI/MSI-X 的 BIR 可与 EA BEI 的普通 BAR 编号条件关联。需同功能、真实 BAR、同一表归属；编号相同不证消息或表项。 D260.L908 |
| MyOS2:244:U244-01 | 2e03e7f85cb8/7608a74ba5e8 /new_technical_gap L1025–1045／1e824de5c4f6 | scope=bb9be6e1d984,authorization_needed=71c5462517a5,evidence_needed=94e8cc2f9942,reopen_when=a2d0c400d65e,related_prior_scope=7d979bad6a16 | evidence_needed · 绑定实际功能、构建、基址、寄存器宽度/偏移/原始字节与取得顺序，按主张分别取 D/C/S 或 F/R0/H，见对应直接消费者。 | 报告字段是独立能力及消费者。EA 的可写/启用位不能证明报告使能或任何报告动作。 D260.L909 |
| MyOS2:245:U245-01 | 65de55f7a5ef/9e9a2d64b995 /new_technical_gap L586–606／3c5aa8b4f6e9 | scope=b9e90c0b8413,authorization_needed=0de4c201c1f5,evidence_needed=b44efccfd2c6,reopen_when=23c2dcf460f4,related_prior_scope=153bffdeae8b | evidence_needed · 记录两端 BDF/角色/配对，各自能力 ID 和基址，实际 D/C/T 的端别、宽度、偏移、原字节、取得次序与直接消费者。 | 链路电源字段属于端口，EA 属性属于单项。即使 BDF 已绑定，也须分别取端口视图和分配记录。 D260.L910 |
| MyOS2:246:U246-01 | ac55374e0122/e42c1a0a24d7 /new_technical_gap L47–47／64864d339d21 | scope=db05afc19e7a,authorization_needed=adba9a4cb502,evidence_needed=bdc18742fb75,reopen_when=e7eac3a2d9f2,related_prior_scope=6b82b239da0a | evidence_needed · 记录功能 BDF/路径、B0/B1/B2、K/F/C/T、H/S/N、J/Q 的宽度、偏移、原字节、同窗读序及实际消费者。 | LTR/L1.2 时间阈值有比例和单位，EA ES、地址低位及两个布尔量没有时间单位。 D260.L911 |
| MyOS2:247:U247-01 | 2d007caa6834/d075ff8e0d87 /first_technical_gate L6519–6519／ef91fd978f03 | scope=70804a72ea07,authorization_needed=a12a931cdab3,evidence_needed=546bd022ceb8,reopen_when=122c4c30980b | evidence_needed · ["固定构建、翻译单元、选中的目录操作表、入口和只读取样权限。","同一可区分卷，定位输入目录项、查得 inode 与其私有对象的身份、入口实际完成… | FAT 日期、时间和时区派生以有效目录项为证。EA 的低部是配置标量，不能产生目录时标。 D260.L912 |
| MyOS2:248:U248-01 | 773ea4f31cef/78eadfdae6f5 /new_technical_gate L1767–2534／d3e6558f2a8a | scope=85adbceb317d,authorization_needed=54cb7af04866,evidence_needed=5e52d54bd74b,reopen_when=6bb8e64b01d4 | evidence_needed · - 指定构建和该 PCIe 功能的可区分 BDF 或等效物理身份；同一配置视图、观察时点和读取次序。 - 同一功能的扩展能力起点、头原字与宽度，及 … | 虚拟通道端口/资源记录与 EA 首项都按布局取字。需要独立 capability ID 和对应原码；前一图访问次序不能当本图依赖。 D260.L913 |
| MyOS2:249:U249-01 | bd9bffee224a/80041aa1c29f /first_technical_gate/original L5488–5650／ecc9db97111c | scope=772257ba6eca,authorization_needed=48a5b6410aef,evidence_needed=491d5849122b,reopen_when=45c1f33d6031 | evidence_needed · - 同一实际构建、活跃调用者、可区分功能身份和有序观察视图。 - 该功能 0x0015 扩展的 b、完整 H；同一窗口 C 和 T 的各自坐标、宽度… | Resizable BAR 支持集合、当前码与请求可条件绑定到 EA BEI 指示的同一 BAR。仅有 BEI 或 ES 都不能给支持集合与当前分配。 D260.L914 |
| MyOS2:250:U250-01 | 9bb78cf23db5/a4894c368943 /first_technical_gate L914–1017／fe2b1ad7e49f | scope=238d567bf186,authorization_needed=3cdde4b4365b,evidence_needed=4626a87292f3,reopen_when=2e0a79927ad4 | evidence_needed · - 同一实际构建、可区分的 PF（段、bus、devfn）、活动读者及有序配置观察视图。 - 该 PF 的 SR-IOV 扩展 b、H，以及 L/I… | EA 的 VF BAR0–5 对应编码 9–14，有同一 PF/VF 关系才可借其身份。旧 SR-IOV 数量、步长及页尺寸不证 EA 记录和采用。 D260.L915 |
| MyOS2:251:U251-01 | da8485a61841/b780abccb88e /first_technical_gate L573–2022／96e3cef4a816 | scope=d62521a963bd,authorization_needed=f6bae52729d4,evidence_needed=075ebf4a05ab,reopen_when=7dc00ec98184 | evidence_needed · - 指定活动构建、实际头与项类型及活动读取链，绑定可识别磁盘、实例、逻辑块字节数、容量及单位。 - 同一次可区分 GPT 视图，取得实际主头、项数组… | GPT 的区间属于盘 LBA。EA 首项和资源低位若要对应磁盘控制器须额外证据；不能把低字换成 GPT 逻辑区间。 D260.L916 |
| MyOS2:252:U252-01 | 89d77ef909b3/e1b528266625 /first_technical_gate L420–444／8a931d876be0 | scope=df38f3c4847a,authorization_needed=52a6f10a2a82,evidence_needed=e39b9da49645,reopen_when=4533df058019 | evidence_needed · ["同一活动构建、调用身份、可归属卷、挂载及实际读到的缓冲来源和先后。","七字段在一个已定位视图中的完整原字、宽度、成员位置与端序，实际 BPB … | FAT BPB 提供卷几何和校验返回。EA 首项既不含这些字段又没有挂载对象，双方只能经实证控制器/磁盘关系导航。 D260.L917 |
| MyOS2:253:U253-01 | fdcd684858e9/43c08a41257b /new_gate_record/first_technical_gate L1554–1554／7e96d57e4d9a | scope=90b44d8ccce4,authorization_needed=3eaec6b4d94f,evidence_needed=9376dbfc0a87,reopen_when=36388bd6a07c | evidence_needed · ["实际功能身份和同一次配置视图", "实际配置来源、读序、返回及头原字与两个保存值", "目标布局的 0x18–0x1b 四个原字节及采用位置",… | 可共享同桥的标准头字节。EA 固定 secondary/subordinate 来自本题桥槽；配置 0x18–0x1b 的总线号及软件总线对象另证。 D260.L918 |
| MyOS2:254:U254-01 | bb1d67b47a45/04b3cd391ee6 /first_technical_gate/U254-01 L27430–27430／f2f9bc3bb4de | scope=63699ef5bc16,authorization_needed=2536ff90f6dc,evidence_needed=3a2a6ead4709,reopen_when=1add12110943 | evidence_needed · ["同一构建中的目标功能身份、标准头原字、能力ID及有效定位的来源与返回", "所选 +2/+4 的原 u16/u32、读取来源与返回、布局及命令／… | PCI-X 和 EA 均可在同一标准能力链，ID 分别 7 和 20。PCI-X +2/+4 命令状态与 EA 数量/首项分开取。 D260.L919 |
| MyOS2:255:U255-01 | b4b1e59d86a4/218fecdbb8f0 /current_first_technical_gate L26722–26860／05d90dbaa868 | scope=664210679183,authorization_needed=96440aeeb820,evidence_needed=177d9c631b49,reopen_when=82f1d5a67625 | evidence_needed · ["指定构建及同次资源对象身份与描述符原记录", "同一 resource.flags 的实际类型、完整原标志字和 PnP 来源直接证据", "实际… | IORESOURCE_PCI_EA_BEI 仅是资源标志名字，PnP flags 有自己的描述符、命名空间、实际解释者。EA 头 BEI 数不能直接写入该 flags。 D260.L920 |
| MyOS2:256:U256-01 | 4adde1f6674e/23173cb97657 /current_first_technical_gate L26527–26670／deac13f0975f | authorization_needed=79647967dd76,same_run_binding=d8df0468ce65,actual_word_evidence=7a56a173037d,actual_consumers_and_use=3d4242be4c92 | actual_consumers_and_use · 实际读取者、各自字段和双端采用结果 | PTM 要两端时钟能力及精度。不论同一个 PCI 功能，EA 单条能力与另一端、时间字段和采用均无直接证据。 D260.L921 |
| MyOS2:257:U257-01 | 6d8e66c01b2e/e97715296c4f /current_first_technical_gate L607–768／ebe568e6aca1 | authorization_needed=950176edef4c,same_run_binding=f9eca6df4cd8,actual_readers=ba05b63d7bac,actual_fd_consumption=512c7fd9bfe0 | actual_readers · 实际读者、入口、原字段结果与调用位置 | 软硬 rlimit 和 fd 分配取进程槽和实参；EA 的 MaxOffset 名称不能证限制值或 fd 调用。 D260.L922 |
| MyOS2:258:U258-01 | 27a59c9b4da0/2d9e4ed4b6ea /current_first_technical_gate L881–910／56f8a901cf95 | authorization_needed=caeeb3dafefc,same_port_view=3a79c882e6ce,actual_reads=2d6fb9554710,actual_use=690c6b04a503,reopen_when=39b15bba903d | actual_reads · 各主张关联 S、K、T、Z 各自偏移、宽度、出现状态、原字和读取顺序。真实取得与静态有值分开。 | 链路 target/current 速码和 Flit 等属于传统 PCIe 能力。EA 自己的标准 ID、首项及低位不可由同一功能的速码推出。 D260.L923 |
| MyOS2:259:U259-01 | d868bdc308dc/7f3d2d1d8780 /current_first_technical_gate L891–915／71d712902101 | authorization_needed=4336f12fd671,same_function_view=4760656f1baf,actual_capability_reads=95e974051cc5,actual_consumers=a68ae9097555,reopen_when=3d609aad8c4c | actual_capability_reads · ["分别取得 DPA、TPH 对应的真实 +4 读宽、偏移、原字与返回或取得状态，保留同次顺序。", "只认实际存在并按该位置取得的字。真实前缀、子… | DPA/TPH 是扩展能力，各自的 +4 需扩展起点及读者。EA 标准能力的 +4 在两个角色有不同意义，不能共用地址或实际消费者。 D260.L924 |
| MyOS2:260:U260-01 | addbf1b71ada/d5ac81cbec04 /current_first_technical_gate L593–593／f9fc683a86ab | authorization_needed=98d4319a61f9,same_device_view=d868e892208f,actual_words_and_consumers=a48523fd84f0,route_and_ordered_writes=8a5f77ade727,reopen_when=ba8dc815db3f | actual_words_and_consumers · 取 W0/W49 有效原字、七次分别主张的活动读者和实返 int 及其使用，区分比较结果 0/1 和原掩码 128/256/512/1024/204… | ATA 普通设备及 W0/W49、CHS 有序三写可能由同一 PCI 控制器管理。须另证父子身份；EA 的桥/首项及 Base 低字不给 ATA 识别、路由和三写，ATA 也不给 EA 记录。 D260.L593 |

261 的实派两席须各自回开上述 110 根，逐字段保留原始/首签前序列、枚举或文本/容器类型、正确处理锚别名、编码/签和各实质条件的原文。U252–259 的后附字段和 U256 的三个别名仍分列；U252 首签前 23 字段原序、紧凑 UTF-8 JSON 加 LF 得 7770/a7b95020c19f。D260.L593 的首次实际署时 20:00:41.020751，原返 633/634，规范签 e733edb440b2、签件 3aebffe03167；M260.L923 是后续定稿重认，不能回填首登。逐门按旧有门槛对本题的 R/P 定义、实给普通值及双图已证字段列出实际可共有的原对象/必要条件和证据差额，反向说明 EA 不能满足旧门的哪一条。发现者从已比较的证据出发决定复用或新增，不能以 ID 数、一个公共授权模板或仅收字段摘要充当判闭。

若要求断言现实中 EA 首项被采用，须由 Owner 另授针对同一活动构建和指定普通功能的一次非敏感观察；取得活动定义、功能/BDF、同次配置基址与原 ID、头类型、计数、桥槽和所选项的有序读结果、源/宽度/完整值、读者、实际资源和消费者。声称完整 64 位地址、MaxOffset、区间长度或真实分配时各须独证对应高字、布局、单位、解码和实际采用。W0/W49 或传统 BAR、PnP/软件 flags 等只能按上表的身份条件相连。当前给值可证字段投影。只有实际两图定稿且全量比较后，实际发现者确有独立缺口时才在当时先取本批四案、确认原返与本人 P13、实际署名首登。无新发现则无新签。

## 六件、实际签署与核回

结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/ 。须由将来实派作者实际制作。M/T/A/B/D/E 是本合同引用下表文件的别名；每件自己的输入表只列该件实际展开的原出处。

| 件名 | 本件交回前须能独立重取的内容 |
| --- | --- |
| MANIFEST.md | 在 M 内列其他五件的真实固定版本、所用原行和签别；核三条开工原句、实际首次 G00、启停和两轮裁定的计量。从定稿的五件取数、签 M。 |
| kernel-pci-enhanced-allocation-fields.md | T 从 22 行给值另算 264 格及全部类型/标签。给出每案、每边、各守卫分类汇总，能回开对应位段和对象；在 T 中对两图的计数、选样及差异列实际原键和窗。 |
| facts-and-boundaries.yaml | A 核 264 个 YAML 格、全部 host 输入与实际原键，区分有型零、源缺、未选、未访、传播；当前阶段签取本侧全量。 |
| kernel-pci-enhanced-allocation-fields-paths.dot | B 核同维度 264 个真实 DOT 箭头和自己的小端字节；方向首尾、候选、实访及低字的两旗按该图自身原始载荷取证。行注释、转义及相邻引号按原字节验证，毋须运行 Graphviz。 |
| deferred-findings.yaml | D 用全 ID 六列保存 164 个文档成员、110 个旧技术门和本期真实增量。每个开放 R、已闭保全、每组 D00 独立原证/判闭；稳定精确索引代替层层嵌入历史整件。 |
| evidence.md | E 从已定稿 A/B 各列 Git Blob、含尾五数及原物位置。逐对解开所有 264 对的键、实际箭头/端点、值或首因、访问顺序及事件。逐条实施 13 个定义内强制锚和 18 个普通窗，列三版逐词命中、六次探针、适用的真实消费者。 |

每件对每个外来字段或事实，从自身使用处依实际固定 ref/提交、仓库路径、真实原署/身份证位、Blob、准确物理行与半开字节、原始编码和含尾五数重开。导航到整个表的范围不能证明某一列的值；原始输入、单行 JSON 的字段/元素及有转义字符串要给精确子窗或可验证解析器。原证保存一次，引用者明确根、键和自己的消费位置即可。历史原账按全 ID 给六列：身份、首次性状和历次状态、首发人/轮/实际时刻与精度、当期处置、首次及最近判据的直接证位、该门与本题双向实证。

216–260 共 45 期按期独立核作者冻结、同轮独审后的四数。216–259 共 27 份唯一内嵌原稿；260 外件发表后核内外字节及实际行差后再计第 28 份，分开直接发表原件。223–260 的 78 组原图及指定样以各自两端、原载荷、访问、取得、事件逐组核实。保留原 223、224 补正和多事件旧格。245 独审抽样 128；246–260 当期独审全取格数依次为 504/448/504/432/432/432/432/432/432/432/432/576/480/480/560。247 作者 29/29/0、独审 29/28/1、正式子集 28/28/0；248–260 正式槽 36/22/16/9/31/19/41/53/11/43/42/16/14，普通窗 1/2/2/11/14/10/14/10/6/19/16/15/27。阶段使用账、按期去重样和每席自取样分别计。

顺序是先取数，再实签。A、B 各独立重开本侧 264 格、保留完整原返后才签。COMPARE 再从两份最终原物重取全部 528 格；任何后改均需以最终原物重新比较并如实保留原先事件。若确有新门，FIRST 在原比较后另取双侧四案 96 格。D、T、E、M 各自签前再次实际取该 96 格及本件所用原物、已冻结前件，分别留下独立取样原返，后取本人最新计量和上海当时实刻。各件回读冻结后才交回。独审自己从最终原物全解 528 格以及 110 根、164 成员；对各开放项、保全项、新发现、技术门、D00、技术/正式判定、报告与交回逐笔重新取本批四案和所用物证，返回后才实签。后继设计在实际受到委派后，对合同与交回也须分别从本期已采纳原稿、六件、交回与停笔及四案取样。

P13 每笔保存本人零起序、物理行、UTC、含尾原行签、样本签、规范值签和最终签件字节签。最近及累计六数依次为输入、缓存输入、缓存写入、输出、推理输出、总计。投入峰值取截至该笔的最大单次输入原事件，两组六数同时列，另列可见上下文限。原首登、原样、后版重认、报告正文签、整件嵌入、交回不能互填。

实际恢复后 M 从当期实际发表提交亲取 conventions.md 的开工自检、00-gpt-task-protocol-v2.md 的 P2 标题和 63-github-write-retry-and-readback.md 的重试核回原句。历史入口分别 L6/35a326e1d050、L22/face5cd8d85d、L74/5b7332ae86e9，核实该期原句、字节、用途、自己的首次 G00 后再记录。P1 核公开成品/摘要/路径名；P2/P6 独立按定义正文逐字复验正式引文 n/m/k，普通窗另列；P3/P4 实查三版分支/源与两个探针各三次；P5/P7/P8 限定旧证、题给和待证；P10 验两侧方向、数据、控制、值型、首因及端点；P11 具名实读；P12 阶段 2；P13 如上。P9 的 1/2/3/4/5/7/8/9/11/13 核文书，6 核正式交回外引，10 核父树及净增，12 核材料类别。完整本机 P9、项目程序/项目脚本、预处理/编译/链接、字节码检查（含空设备）、Graphviz、模拟/VM、实机、真实 I/O、安全测试和密码分析均 NOT_RUN。

实际发表只由当时实名的唯一串行发表人按 63 办。核单父、旧树不动与净增件数、固定和活动 Contents、Git 与 API Blob、本地原件；两 PR 三讨论各分页到空页，逐条旧评论身份/时点/原字与唯一新增回执。作者另轮自行 G04 后显式 STOP_WRITING，再由独审单独判。主线核采纳后当期裁定、后继合同、检查点同轮发表并实际回读。

260 执行后基线 986 正／4143 负。三件发表计划 5 个新正：260 INDEPENDENT_REVIEW、PASS_BOUNDED_SOURCE_MODEL、RETURN_DOCUMENTATION；261 TASK_RELEASE、FIVE_BATCH_HOLD。两列表与旧正交集为 0；115 个计划零命中项，3 项从原负按实转正，105 项新增负，条件推算 991 正／4245 负。均须 X18 实际 G04 核回才成立。无 EXECUTOR_ASSIGNED 或新业务写者。第 261 批 execution_status 为 HOLD_UNTIL_OWNER_RESUMES。

## 设计席署名

MYOS2-LEAD-002-CODEX-DESIGN-261，原生实例 01a2c1d7-ccac-73e3-befc-90ed8fd8e6b5，原生轮 01a2c1d7-d14a-70d0-b0bf-bdc02af2e1bf。本人只签本合同的设计，正文原字 104468 字节／b8fc89e32cbe。2026-12-29T21:09:52.600730+08:00，取样原返 512/513/2026-12-29T13:09:44.921Z/6ac9dd5884c2，样本 9874c1c6d403，两侧各 56/34/22/38。规范签 56a2a343effa，签件字节 bd9157af2d20。

P13 最近事件 513/514/2026-12-29T13:09:44.921Z/4e3f287d1eb2，最近六数 227724/225099/0/64/23/227788，累计 9546302/9112498/0/49946/9774/9596248。截至本笔的最大单次输入事件 175/176/2026-12-29T12:50:35.793Z/25032514b6b8，峰时最近 240040/224772/0/88/36/240128，峰时累计 3067657/2847859/0/4956/1911/3072613。上下文限 258400。
