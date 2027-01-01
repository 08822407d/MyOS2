---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: ata_identify_chs_routing_contract
evidence_class: 固定源码、普通识别字、六件原字节及独立裁定
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-260
designer_task_id: 01a2c176-7469-7c61-aa4e-03c1c26ef246
designer_turn_id: 01a2c177-08ee-7522-b671-3f9b60143858
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: d868bdc308dc
previous_release_short12: 245bc71e301a
followup_id: CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260
phase: 2
batch: 260
contract_number: 330
status: final
owner_order_turn: 01a2bf23-8e6e-7c83-bd01-0322ee910370
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
execution_status: READY_FOR_DISPATCH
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
- agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-link-target-speed258-reviewed-pcie-dpa-tph-fields259.md
- 第259批已采纳具名原稿 d07fba5c1857
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/evidence.md
- mykernel/include/linux/drivers/ata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/libata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/drivers/ata/libata.h
- mykernel/drivers/ata/myos_libata.c
- 前期161首诊与109原门各首版、223起原图及236至243早期六件和同轮裁定，见下表
open_questions:
- R254-01、R255-02、R258-01、R258-03 待独立逐项判闭
- D00-254、255、258待逐员后另签，D00-259空组
- 指定设备真实识别视图、宏采用、分路及几何原证待另授
signed_at: '2026-12-29T19:26:50.779579+08:00'
---


# 第 260 批 ATA 识别字能力掩码与 CHS 几何回填


W0 的设备类别、可移除位和 CDB 中断字段，W49 的 DMA、LBA 与两个 IORDY 位，分别返回比较结果或原位权重。只有 W49 的 LBA 掩码进入这里的配置分路。到达 CHS 调用时，顺序验证当前几何，再把选中的三字写回设备结构。本合同把可观察的宏结果、有条件的调用及三次有序写放在同一组普通值内核对。


## 权限、前批原件与实读


Owner 在 X18 原生轮 01a2bf23-8e6e-7c83-bd01-0322ee910370 授权第 251–260 批。第 255 批已封账，第 256–258 批已回读。X18 独审采纳第 259 批后，由 MYOS2-A-X18 唯一串行发表第 259 批裁定、本合同及检查点，三件 G04 通过后为本组 4/5、X18 累计 19/20。第 260 批正常待另派。第 260 批裁定及 261 号批次的合同、检查点同轮发表回读后才达 5/5、20/20，停在第 261 批派工前，等 Owner 原处新令。若仍有后务，第 260、280 批按令交接，300 或更早全完即止。C12、C13、X14、X15、X16、X17 分别为 9、1、22、10、20、20。

现行 MA 1.1-r10.359、工作令 30、31。X18 客户端 gpt-6.3-astra / ultra，实派作者 gpt-6.2-sol / max，独审和后继设计各 gpt-6.2-astra / max，仅现有订阅，后台 UNATTESTED。设计交回时作者及独审均未派，首 G00 未取、首项未始、结果目录未建，业务写者为空。各席在自己的原处逐段确认现行 16 项规范、MA 全文及配套和 Mne 规定局部，共 28 项。恢复或压缩后首操作只读核本人进度、最后完整原返、断点和最新后决，单独返回后再续。保留 217 的 G00 历史顺序，自 218 起实派作者完成规范、实际发表合同、同轮裁定含具名独审全文及检查点的实读并确认末段后，才本人取第一个 G00。

设计 MYOS2-LEAD-002-CODEX-DESIGN-260，实例 01a2c176-7469-7c61-aa4e-03c1c26ef246，原生轮 01a2c177-08ee-7522-b671-3f9b60143858。28 项／13 段读账 90321711ea7d，末段原返序 102、上海确认 2026-12-29T19:03:14+08:00。下表各段已从本席原生返回按含尾原字逐段比同。五数是字节数、LF、CR、TAB、SHA-256 前 12 位，半开字节零起，物理行一起。

| 本席固定实读 | Git Blob／五数 | 完整原生返回的原文行和零起序 |
| --- | --- | --- |
| C329 | 84c7e249d9db · 67376/552/0/0/5d65a10daab1 | 1–340@136，341–552@136 |
| AD258 | c8d1915acd3d · 299826/864/0/0/1243bdaad29d | 1–336@154，337–557@154，558–606@154，607–658@161，659–706@161，707–745@161，746–780@168，781–806@168，807–864@168 |
| K258 | 67cd6f5d6e9d · 16135/235/0/0/e8d5b5771b73 | 1–235@136 |
| I259 已采纳原稿 | 5aab46978298 · 321478/795/0/0/d07fba5c1857 | 1–317@196，318–503@196，504–550@196，551–597@203，598–640@203，641–674@203，675–705@211，706–729@211，730–750@211，751–795@211 |

前三件取唯一发表 245bc71e301a。AD258 的 L95–864 唯一嵌入 I258，共 295183 字节、770 LF，内稿 Blob b185d8151e59、内容签 590ff8b3ff9e，首字节 4643、行差 94。I259 取本轮已采纳原件。260 两席从实际发表的 AD259 唯一截出 I259，另算外路径、版本、内外 Blob、字节、行差、全文含尾五数和具名落款。

259 作者 MYOS2-LEAD-002-CODEX-EXEC-119，实例 01a2c140-2ed1-7902-8939-e7c8c74ffecf，作者轮 01a2c140-3a7d-7c51-820d-6ca12463aa4a。作者 18:30:21.484113 交回。固定执行提交 d868bdc308dc、单父 27a59c9b4da0，保旧 2878、净增六件至 2884；主线、time、直接 master 树项各 2166、1107、1256。PR17 正式交回评论 8182545275。X18 G04 18:33:26，作者另轮 01a2c15c-c399-7a20-8c7b-ca95d80185d2 的 G04 18:34:59，凭据 dbd5be5f271a，18:35:25.007870 显式停笔。时刻均为上海时间。

| 固定六件 | Git Blob | 含尾五数 | 本合同实际用途与直接原窗 |
| --- | --- | --- | --- |
| M259 · MANIFEST.md | 3955764a9db7 | 30978/877/0/0/94bd2af64c02 | 回开五件版本与阶段时序，L857–874，阶段署时及原返见 L867–874。 |
| T259 · kernel-pcie-dpa-tph-fields.md | 447d06091540 | 138658/1609/0/0/cd029bcf3455 | 20 案主表 L1329–1353，240 次独算 L1360–1599，核有型值及事件。 |
| A259 · facts-and-boundaries.yaml | 0c48fcf23ad7 | 199484/1443/0/0/41ec36f6959d | 从本件 L1185–1443 的 240 个 JSON 原格读自己的候选、事件、首因。 |
| B259 · kernel-pcie-dpa-tph-fields-paths.dot | 800be8cddfab | 246839/1427/0/0/0ca4668c7a43 | 从本件 L1168–1426 的 240 个 DOT 箭头及双层字符串还原自己的原格。 |
| D259 · deferred-findings.yaml | 7f3d2d1d8780 | 4441416/1515/0/0/074320b57f6c | 首诊 L517–677，旧根 L783–890，本期首门 L891–915，旧阶段 L1369–1483、旧签 L1498 起。 |
| E259 · evidence.md | 066d2b8ec11d | 550777/3900/0/126/ac09b81a1baa | L2144–2383 的 240 对逐格检查两个物理来源、端点、取数、输出和首因。Q01–Q16 再比定义正文，普通窗另计。 |

六件 5608152 字节。固定 Git、候选原件、执行检出、固定及活动 Contents、API Blob 逐件同字节。T 的 240 格对 A/B 两份实际格的有型值和事件数相同；E 的 480 侧坐标、候选及实到两端、实际访问顺序、有型值或首因及事件均与对应实物相同。259 每侧 240/118/122/118，双侧 480/236/244/236。C03/C09/C16/C20 双侧 96/50/46/50。259 作者、独审正式 P6 各 16/16/0，普通窗 15 个。

259 独审 MYOS2-LEAD-002-CODEX-REVIEW-259，实例 01a2c15e-c565-7bb3-bea3-8a4847487686，轮 01a2c15e-d50c-7ca3-91a5-fb9da9154652。I259.L795 报告样本原返 709/710/d54c57a02b7f，规范签 962682cee9da，签件 3414ac152f19；交回样本另为 716/717/d0bd1ecd49d9，19:00:43.778836 交回，X18 上海 19:01:24.224341 采纳。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。作者冻结 156/5/109/270，独审后 157/4/109/270，均按文档已闭／文档开放／技术待证／总数。R258-02 新签闭，D00-259 原冻结及审后新增均空。实际发布和回读由 X18 另记。


## 固定源码、范围查重与证据槽


三列提交均直接按完整 ref 解析。time 为 refs/remotes/origin/time @ a039d9803ade，直接 master 为 refs/remotes/origin/master @ 265f8a5a04cd，旧 master 为 refs/heads/master @ e8e60cd19540。各席分别复核提交与身份。CF 三版有效 C 选项分别由 L41、L41、L40 取原窗；PN 三版各 L79。time 与直接 master 两处 Blob 相同，旧版使用另一组选项和 raw_smp_processor_id。只有这些原文进入本合同的配置主张。

| 源 | 仓库路径 | 三版 Blob（time／直接／旧） | time 五数 |
| --- | --- | --- | --- |
| A | mykernel/include/linux/drivers/ata.h | 3914125da6b4/3914125da6b4/3914125da6b4 | 35708/1117/0/3255/5a395f378934 |
| C | mykernel/drivers/ata/libata-core.c | 7a887ba536b6/7a887ba536b6/d9e527e6840c | 14040/514/0/660/024bf7b1c0ed |
| L | mykernel/include/linux/drivers/libata.h | 5dc4e0c52afc/5dc4e0c52afc/0991a495a7ba | 72567/2043/0/5463/6f97920a0ea2 |
| I | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f/101d49bbd30f/101d49bbd30f | 906/41/0/79/e169e4f1c4f8 |
| Y | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4/14802a5ae5f4/14802a5ae5f4 | 874/38/0/53/99eec9bd74a3 |
| CF | mykernel/scripts/options_flags.cmake | 6019436417ad/6019436417ad/69f129d529fe | 2658/84/0/87/67d64e8ae02f |
| PN | mykernel/debug/panic.c | 2e9d5b195559/2e9d5b195559/a66882bf491d | 6472/213/0/210/08104a5fa836 |
| DH | mykernel/drivers/ata/libata.h | aeaee12e1274/aeaee12e1274/aeaee12e1274 | 11087/260/0/392/38a7e3ab0e98 |
| MC | mykernel/drivers/ata/myos_libata.c | a0e718a2336a/a0e718a2336a/a0e718a2336a | 11333/451/0/634/6d45c66d746b |

三版、两探针共六次实际原窗。refs/remotes/origin/time CF L41 [1339,1381) 42/1/0/1/cbbe2a0a6613, PN L79 [2285,2317) 32/1/0/1/fbc05cdd7f27；refs/remotes/origin/master CF L41 [1339,1381) 42/1/0/1/cbbe2a0a6613, PN L79 [2285,2317) 32/1/0/1/fbc05cdd7f27；refs/heads/master CF L40 [1317,1346) 29/1/0/1/c507a180ec1d, PN L79 [2285,2321) 36/1/0/1/274d8814828a。

在 245bc71e301a 的 265 份顶层合同按区分大小写的整词逐份检索。七个直接宏中 ata_id_has_lba 在 C258.L219 作容量输入，其他六个宏各 0 份。ata_dev_config_chs 为 0 份。ata_id_current_chs_valid 在 C258.L191、223 关联容量，ata_dev_config_lba 在 C263.L579、614–615 用于 LBA 与刷新位；ata_dev_configure 也见 C261 的多扇区计数。本包追踪两字七种返回值及其对应的实际配置分路、CHS 的五项短路和三项有序回填。各席在本合同之前的固定 lead 版本上分别复搜。

| 三树实查整词 | 每树实际位置（各重查一遍） |
| --- | --- |
| ata_id_is_ata | A.L557 定义 |
| ata_id_removable | A.L562 定义 |
| ata_id_cdb_intr | C.L407 注释，A.L586 定义／C.L407 注释，A.L586 定义／C.L408 注释，A.L586 定义 |
| ata_id_has_dma | A.L559 定义 |
| ata_id_has_lba | C.L68 消费/调用，C.L351 消费/调用，A.L558 定义／C.L68 消费/调用，C.L351 消费/调用，A.L558 定义／C.L69 消费/调用，C.L352 消费/调用，A.L558 定义 |
| ata_id_iordy_disable | A.L573 定义 |
| ata_id_has_iordy | A.L574 定义，A.L985 注释 |
| ata_dev_config_chs | C.L181 定义，C.L356 消费/调用／C.L181 定义，C.L356 消费/调用／C.L182 定义，C.L357 消费/调用 |
| ata_id_current_chs_valid | C.L74 消费/调用，C.L185 消费/调用，A.L939 定义／C.L74 消费/调用，C.L185 消费/调用，A.L939 定义／C.L75 消费/调用，C.L186 消费/调用，A.L939 定义 |
| ata_dev_config_lba | C.L148 定义，C.L352 消费/调用／C.L148 定义，C.L352 消费/调用／C.L149 定义，C.L353 消费/调用 |
| ata_dev_configure | C.L208 注释，C.L220 定义，DH.L68 声明，MC.L415 消费/调用／C.L208 注释，C.L220 定义，DH.L68 声明，MC.L415 消费/调用／C.L209 注释，C.L221 定义，DH.L68 声明，MC.L415 消费/调用 |

A、C 的文件头具名 Red Hat 与 Jeff Garzik，L 及其余文件以各件实有原署和许可登记。Q 规划 14 个真实定义内原窗。E 每个正式标签后紧接对应原字节围栏，保留制表符、行尾、函数或宏的定义范围；标签数、原文实配数、缺项数按实际计。本设计未用正式标签，P6 为 0/0/0。O 的 27 个普通窗服务于类型、索引、上下文及版本，独立计数。

| 槽 | 源 | 精确用途 | 物理行、半开字节及五数 |
| --- | --- | --- | --- |
| Q01 | A | ata_id_is_ata · W0 类型比较 | L557 [18033,18102) 69/1/0/3/8b53b55385e2 |
| Q02 | A | ata_id_removable · W0 可移除位原掩码 | L562 [18377,18440) 63/1/0/2/01d538c20c7f |
| Q03 | A | ata_id_cdb_intr · W0 二位字段相等 | L586 [19255,19324) 69/1/0/3/78ddd0f908c2 |
| Q04 | A | ata_id_has_dma · W49 DMA 原掩码 | L559 [18168,18234) 66/1/0/3/261b72272dc8 |
| Q05 | A | ata_id_has_lba · W49 LBA 原掩码 | L558 [18102,18168) 66/1/0/3/47f6df956cfb |
| Q06 | A | ata_id_iordy_disable · 可禁用位 | L573 [18834,18906) 72/1/0/2/1f02b6f5d4e1 |
| Q07 | A | ata_id_has_iordy · 支持位 | L574 [18906,18975) 69/1/0/3/d4d18d1eeccf |
| Q08 | C | ata_dev_configure 内 id 绑定 | L224 [5570,5596) 26/1/0/1/64bb4faeb5fa |
| Q09 | C | W49 守卫及 LBA 调用 | L351–352 [9230,9291) 61/2/0/5/32e7e3b3c8f2 |
| Q10 | C | CHS 调用 | L355–357 [9317,9360) 43/3/0/7/e76c2bd4fe36 |
| Q11 | C | CHS 内 id 绑定、校验调用 | L183–185 [4555,4619) 64/3/0/2/90f0a5b46b28 |
| Q12 | A | ata_id_current_chs_valid 有序五项 | L943–947 [29797,30104) 307/5/0/28/2b0255febd66 |
| Q13 | C | 当前三字段原序写 | L187–189 [4661,4742) 81/3/0/6/c969080c0958 |
| Q14 | C | 默认三字段原序写 | L192–194 [4780,4852) 72/3/0/9/3f05a5ed74b7 |
| O01 | A | 标头原署和许可 | L1–5 [0,148) 148/5/0/0/0f618888dbd9 |
| O02 | C | 实现文件原署 | L1–10 [0,302) 302/10/0/0/44107cca23f8 |
| O03 | L | 结构声明文件原署 | L1–10 [0,288) 288/10/0/0/262b0c34bb19 |
| O04 | A | 256 字、配置及默认几何索引 | L39–43 [1138,1258) 120/5/0/31/f4fe4fe16111 |
| O05 | A | W49 索引 | L51 [1482,1510) 28/1/0/5/d7a70ccbd9ae |
| O06 | A | W53 和当前三索引 | L54–57 [1570,1682) 112/4/0/21/307e6f35cb34 |
| O07 | L | 三个目的 u16 与字段单位 | L974–976 [34123,34260) 137/3/0/22/25876223f16a |
| O08 | L | 设备内嵌识别数组 | L978–980 [34261,34349) 88/3/0/12/a1773e060a6f |
| O09 | I | 基础类型引入 | L11 [225,264) 39/1/0/0/2074b91d0f6e |
| O10 | I | 非汇编及 u16 别名 | L13–19 [265,409) 144/7/0/19/32898b06262b |
| O11 | Y | 非汇编边界 | L14 [296,318) 22/1/0/1/740c8ad71275 |
| O12 | Y | unsigned short 类型原文 | L23–25 [502,565) 63/3/0/6/64f77c515b28 |
| O13 | C | 外层参数与源对象 | L220–224 [5456,5596) 140/5/0/3/5b84f2ded038 |
| O14 | C | 先前几何归零及容量字段 | L295–298 [7556,7639) 83/4/0/13/c6fea52682d8 |
| O15 | C | 已注释的设备类守卫 | L317–318 [8055,8158) 103/2/0/2/7182b8c9e03f |
| O16 | C | 此前容量及多扇区赋值的位置 | L333–342 [8661,9042) 381/10/0/27/df92bcef130d |
| O17 | C | LBA 被调者签名，本题到调用为止 | L148–150 [3780,3854) 74/3/0/1/667ff9d6241b |
| O18 | A | 校验器 bool 返回声明及注释 | L939–942 [29534,29797) 263/4/0/7/f2b65b741c64 |
| O19 | C | CHS void 声明及设备实参 | L181–183 [4506,4581) 75/3/0/1/a4c8e5c5a602 |
| O20 | C | CHS 尾部与正常结束 | L195–204 [4852,5134) 282/10/0/17/f7f5498eb2c5 |
| O21 | C | 注释中的 CDB 消费 | L407–410 [10829,10951) 122/4/0/10/980bffdd7d5a |
| O22 | A | 注释中的 IORDY 消费 | L976–986 [31058,31425) 367/11/0/21/cf042b016445 |
| O23 | CF | 配置选项原文 | L16–23 [684,926) 242/8/0/5/04510170d75f |
| O24 | CF | 配置探针 | L41 [1339,1381) 42/1/0/1/cbbe2a0a6613 |
| O25 | PN | 诊断文本探针 | L79 [2285,2317) 32/1/0/1/fbc05cdd7f27 |
| O26 | DH | 配置函数声明 | L68 [2539,2586) 47/1/0/1/207e42ccc291 |
| O27 | MC | 源码调用与识别输入来源的限制 | L411–415 [10502,10668) 166/5/0/6/ec0b98c129e5 |


## 给值、独立双图与有型事件


每案给一个只读普通 256×u16 识别视图和一个可写的 ata_dev_s 普通对象，unsigned short 为 16 位、int 为 32 位。W0、W49 的短横线只表示这次材料未给出该字节对，所有派生格记可追溯的模型空因。它不构成设备返回、C 指针越界或驱动中的错误分支。其余题给字稳定、已解码，无副作用。进入 C351 的投影先置 cylinders/heads/sectors 为 0，可回核 C295–298；C333 与 C335–342 的其他成员另计。源数组和目的三槽互不别名。各案都保留 W0、W49 独立的存在位；W0 的值与是否进入外层调用互不推导。

A 从命名字和宏原式解释，直接掩码、相等、短路和三次左值写。B 用独立的低／高字节普通值构造有序视图，W[k]=low+256×high；按除法和取余读 bit、按真值表组合，再用独立区间判定 1≤heads≤16。B 从自己的读取和 DOT 箭头生成数据，不从 A 转码，不使用 Graphviz。W0 的包抽象末端均为 int：is_ata = bit15 清时 1，否则 0；removable 为 0 或 128；cdb_intr 的 bits6:5 恰为 01 时 1。W49 的四个 int 结果按 DMA／LBA／可禁用 IORDY／支持 IORDY，原位权依次为 256、512、1024、2048。0 与 false 都是有值结果。

E01–E09 为独立分析投影，外层驱动在 C351 实际只消耗 E07 的真假。已取得 W49 且 E07 非零时，E10 记录调用目标 ata_dev_config_lba 及 dev，观察止于 C352 的调用边。其余相同对象只有 E07 为 0 时才走 E11 的 ata_dev_config_chs(dev)。E12 携一个 bool 返回和按求值顺序的五项短路记录；W55 先测非零，再独立读同字检查 ≤16。实际检查次序 W53、W54、W55、W55、W56；遇首假立即返回 false 并据此使用默认三字。E13/E14 是模型对三次 u16 赋值的有序记录；CHS 函数返回 void，赋值记录和 C 返回分栏。默认三字未经当前几何校验。即使写前后均为零也按一笔实际赋值计。

| 案 | W0 | W49 | W53／W54／W55／W56（十进制） | W1／W3／W6 | 每侧候选／有值／空／事件 |
| --- | --- | --- | --- | --- | --- |
| C01 | — | — | 1/10/8/63 | 1024/8/32 | 14/0/14/0 |
| C02 | 0x0000 | — | 1/10/8/63 | 1024/8/32 | 14/4/10/4 |
| C03 | 0x80a0 | 0x0f00 | 0/0/17/0 | 1024/8/32 | 14/10/4/10 |
| C04 | 0xffff | 0x0000 | 0/321/8/63 | 1024/8/32 | 14/12/2/14 |
| C05 | 0x0060 | 0x0100 | 1/0/8/63 | 1024/8/32 | 14/12/2/14 |
| C06 | 0x0040 | 0x0400 | 1/11/0/63 | 1024/8/32 | 14/12/2/14 |
| C07 | 0x0020 | 0x0800 | 1/11/17/63 | 1024/8/32 | 14/12/2/14 |
| C08 | 0x00a0 | 0x0c00 | 1/11/16/0 | 1024/8/32 | 14/12/2/14 |
| C09 | 0x8000 | 0x0800 | 1/65535/16/65535 | 1024/8/32 | 14/12/2/14 |
| C10 | 0x0080 | 0x0200 | 1/38/8/16 | 1024/8/32 | 14/10/4/10 |
| C11 | 0xffff | 0xffff | 1/27/8/63 | 1024/8/32 | 14/10/4/10 |
| C12 | — | 0x0000 | 1/1/1/1 | 1024/8/32 | 14/8/6/10 |
| C13 | 0x0001 | 0x00ff | 2/4/8/63 | 1024/8/32 | 14/12/2/14 |
| C14 | 0x8020 | 0xf000 | 65535/4096/16/63 | 1024/8/32 | 14/12/2/14 |
| C15 | 0x00e0 | 0x0500 | 3/777/15/1 | 1024/8/32 | 14/12/2/14 |
| C16 | — | 0x0600 | 1/888/1/1 | 1024/8/32 | 14/6/8/6 |
| C17 | 0x7f9f | 0x0a00 | 1/888/1/1 | 1024/8/32 | 14/10/4/10 |
| C18 | 0x8061 | 0x0900 | 1/88/17/77 | 0/17/0 | 14/12/2/14 |
| C19 | 0x0000 | 0x0000 | 1/400/16/63 | 1024/8/32 | 14/12/2/14 |
| C20 | 0x0000 | 0x8000 | 1/400/16/63 | 1024/8/32 | 14/12/2/14 |
| 边 | 本图候选方向 | 到达守卫 | 结果或动作 | 实际适用源 |
| --- | --- | --- | --- | --- |
| E01 | given→word0 | W0 可见 | u16 主机序 W0 | O04，题给 W0 |
| E02 | word0→is_ata | E01 有值 | int 0 或 1 | Q01、O04 |
| E03 | word0→removable | E01 有值 | int 0 或 128 | Q02、O04 |
| E04 | word0→cdb_intr | E01 有值 | int 0 或 1 | Q03、O04 |
| E05 | given→word49 | W49 可见 | u16 主机序 W49 | O05，题给 W49 |
| E06 | word49→dma | E05 有值 | int 0 或 256 | Q04、O05 |
| E07 | word49→lba | E05 有值 | int 0 或 512 | Q05、O05 |
| E08 | word49→iordy_disable | E05 有值 | int 0 或 1024 | Q06、O05 |
| E09 | word49→iordy | E05 有值 | int 0 或 2048 | Q07、O05 |
| E10 | lba→lba_call | E07 有值且非零 | 模型调用边、dev、int 被调声明，观察止于入口 | Q08–09、O17 |
| E11 | lba→chs_call | E07 已取且为零 | 模型调用边、dev、void 被调声明 | Q08、Q09 的 C351 守卫、Q10、O19 |
| E12 | chs_call→current_valid | E11 到达 | bool；按实际条数列读键与短路首假 | Q11–12、O06、O18 |
| E13 | current_valid→current_writes | E12 为 true | 三笔有序 WRITE(u16)：54/55/56→cylinders/heads/sectors | Q13、O06–08 |
| E14 | current_valid→default_writes | E12 为 false | 三笔有序 WRITE(u16)：1/3/6→cylinders/heads/sectors | Q14、O04、O07–08 |

每个 E01–E12 非空格各计 1 个结果或调用事件，E13/E14 非空各计 3 个具体写事件，空格为 0 事件。详细的分段读取次数另列。用两种表示逐案重算，每图 20×14 = 280/202/78/228，两图 560/404/156/456。C02/C03/C07/C12 每侧 56/34/22/38，双侧 112/68/44/76。C03 可见 int 128、CDB 判真和 W49 的四种原权；C07 的 W55=17，非零后第二次 W55 检查终止；C12 缺 W0 仍取得 W49=0 并采用当前三字。C09 取 u16 最大值及头数上边界；C08 已过头数上界判断才读到零扇区。C18 的默认三字为 0/17/0，两笔同值零写；C19/C20 只改 W49 高位，宏掩码、分路和写序应相同。所有边保留有值类型、单位、给值与源码键、候选/实到两端、候选/实读/未访键、首个未取源、判断/上游传播链和事件序。空格仍有候选两端。每图用自身键、物理行与半开段原返。

冻结后 E 按 280 对重开 A/B，分别解析有型值、首因及实际字段，B 的箭头端点与内载荷两处再对，记录同案、同边、一致/差异及根因。主表按自己的给值另算每案七个宏值、两种调用、实际守卫读序或未达、三次实际值和目的写、格数／事件数；包括 W0 缺而 W49 可用或反向之例。来源查重后仍分清定义、声明、调用与行注释，C407–410 和 A976–986 仅作注释证据。MC411–415 仅证固定调用形式，不据此判定已得到实际 IDENTIFY 字。


## 四个开放 R 的直接补证与独立判闭


D 中的成员保持原先后决。作者只能补证，须在本件列出首次公开诊断、每次具名判决及当期冻结。独审从各首次发表版重开，同一用途中在先原始记录、后批补据及本次新签分列。I259.L176–229 为本次四个退项、保全项和组的直接受理依据，I259.L761–795 分列成员／组／技术／正式／报告签。以下条件按成员单签，随后另签集合。

**R254-01 · 成员首签的时间与归属。** 重开 76 个单父初版和 161 个完整 ID，逐笔核初诊正文、成员署时/签、原报告落款和后来判闭。保留首诊三类：155 旧笔原 77/36/42，六笔重分后 83/30/42；156 笔为 84/32/40，158 笔为 84/34/40，161 笔为 87/34/40（明写 OPEN／直接首退措辞／依诊断实质）。本席从全部初诊原窗重数。I259 核了 170 个诊断和成员定位，48 笔能另证报告署时。R221-02 的成员只证 2026-12-20，19:04:58 属作者；R239-01 成员另在 AD239.L163，22:32:21.950，原签 2ad44456e4cf，作者 22:13:13.491278 的技术首登记另列。D259.L645–658 涉及以下六件失载时间/签，I259.L180–187 的补表与首次版本分别回开。

| 成员 | 首次发表／外 Blob | 当时成员原窗 | 原成员上海署时／原签 | D259 原行 |
| --- | --- | --- | --- | --- |
| R236-01 | 1746af8b7482/a7d12dd6dbc3 | L166 [8153,8543) 390/1/0/0/fe41998d06d7 | 2026-12-26T19:15:22.448+08:00／5f3beaee95c2 | 645 |
| R237-01 | 5c0d1e365d34/32db96860460 | L235 [13777,13874) 97/1/0/0/170bddc2a212 | 2026-12-26T20:16:59.027+08:00／12b1d6bc11d9 | 646 |
| R237-02 | 5c0d1e365d34/32db96860460 | L236 [13874,13971) 97/1/0/0/a1a338de6fb4 | 2026-12-26T20:16:59.427+08:00／cc74f873e796 | 647 |
| R242-01 | 06253f424db5/88e127c54bf8 | L693 [89893,90126) 233/1/0/0/404123631843 | 2026-12-27T15:14:37.897073+08:00／e0c6349f0557 | 652 |
| R244-01 | 4909d7899add/bee5d0f4515a | L537 [114986,115275) 289/1/0/0/341c5dbe9ae0 | 2026-12-27T18:07:03.045177+08:00／5fd17d8cb303 | 654 |
| R246-01 | 69bb35cdb2b7/1ce26bc394dd | L614 [204108,204431) 323/1/0/0/f8b17a3a78f2 | 2026-12-27T20:52:44.829711+08:00／e6a0bfb3ba8c | 658 |

判闭须把六项分别落实在对应成员的首签栏，用出处、年份、时区及原精度可反查。逐一排查其余 155 项同类错栏；报告日、报告独立时签、初见取证时、成员首签、后续签闭分别据实存。只证日期即留日期，不以报告级、作者级或本次时间填成员。当期保全已有 CLOSED 原判。

**R255-02 · 签前样本的公开原返。** 236–259 共 24 期，每期 FIRST、D、T、E、M 五次，120 笔阶段使用。原 115 笔 10830 格，加 259 五笔各 96，共 11310 格；每期相同的样只计一次是 2262 格。79 笔公开阶段原返可逐次定位，244.FIRST 的一笔为组合返回，另外 40 笔在本席复查的原始公开件仍未定位。以下是本席实际查过的 8×7 原件，版本由各首次执行件及当期裁定取得。表中六列 Blob 固定按 M/T/A/B/D/E。

| 批 | 六件固定提交与六个 Blob | 同轮裁定提交／Blob | 复核到的邻近原证与界限 |
| --- | --- | --- | --- |
| 236 | 360b02f915bb · 2d3d9385af99/437f43780698/a40b19c7ed1d/1d47597772b4/4ec1186c6baf/26da79bdc339 | 1746af8b7482/a7d12dd6dbc3 | D462 的首次技术署名，I290 的作者 G04 序 577；前者有签，后者是发表后回读。 |
| 237 | e355cab05900 · 245e8a5bc2e4/fe180892493f/1cabfae56530/568ccd39cf60/c0d0467dc143/2fd4bf8f37e2 | 5c0d1e365d34/32db96860460 | D452 的嵌入序 386 系 236 成员查见；E29、M29、T29 为版本／格证索引。 |
| 238 | 4d0667cc35aa · fb94ec6c1465/edf66abe704c/6a479e285ceb/8bedc78138a4/e52b0c25856c/fd7445ced63e | cbee12f2797d/ed77eb4c1c32 | D8250 及 E447 的 367、344 关联 237 成员；M426 为各件冻结。 |
| 239 | 543c9318f48f · 160ea92f5665/7d4f9893a0dd/2e0deb527e86/fa95e1935292/89b0ab70df72/9f64ba60c289 | 66a504e80238/72ff0816e4c4 | I171 的 174 是独审成员校正，I888 的 478 为独审 P13。 |
| 240 | d061f4e639bd · 874f031084dd/4fe1a1b10a8a/9e1a4c9d7a9c/d379ad25f384/647877a061ad/76274f752cb1 | 286e07656387/9e9a6d1b4485 | D396 指 Owner 序，D928 为候选原件，I158 为旧退项签闭。 |
| 241 | 3dbc6507b24f · bd06d5199693/d907b0d7f3cf/8e2f17e67a05/470e627d9c32/797d9ad2d5f1/6c26141e9214 | 552830d984fc/ab2c0aa2b58f | D935–936 指 239 成员的原生事件；D956、E90、M132–133 保留图或签件位置。 |
| 242 | 5df11af3e106 · 606f572940d1/963b7169ed38/4b059946ecca/796bbeaa1d07/b598ce42ceb0/b91310349216 | 06253f424db5/88e127c54bf8 | D432、866、906，E51、M167、T107 的版本、格与计量分别可取；P13 事件只证明计量。 |
| 243 | 248f7d64c185 · 97c9c6a2b254/8e9e9bd45947/6af815a11818/795e5c671be8/7f0b35cc318a/cc8ad4416725 | 041d0332cc3b/e3fec1f57ba6 | D494、M175 的 native_graph_A/B 指各图定稿返回，保留各自序号；D952 是版本证。 |

两席各自按期、件、阶段查首次固定六件及同期裁定正文、元数据、取样／签署栏、嵌入物和落款。核别“签前／取数／首次／原生返回／返回序／physical／ordinal／sample_return／P13”等候选实际指谁、哪笔动作和签前/后。对 40 笔分别记原期、全五件阶段、真实范围、所获坐标／样签／署时和未定位字段。可算格、图定稿的工具返回、成员初见、P13 计量、签后交回均不能独自定位一次独立签前阶段取样。旧席私档不作补取路径。244.FIRST 已签上海 17:19:14.366661，该组合返 287 于 09:19:14.380Z，内容签 5af4a351fbc1；245.FIRST 早样 313 与实用 344 分开。保留 255 作废早样，251 的五个原返在 D252.L1338–1342，原坐标另在 L1345–1349。

| 259 阶段 | M259 定稿原窗 | 取数原返序／行／UTC／行签 | 物证签 | 上海署时 |
| --- | --- | --- | --- | --- |
| A | L867 [24426,25216) 790/1/0/0/bc4e9bd30eb4 | 320/321/2026-12-29T10:11:34.555Z/c8dcdcddb021 | 53d266a96c37 | 2026-12-29T18:11:38.342194+08:00 |
| B | L868 [25216,26012) 796/1/0/0/93571d8d0baa | 339/340/2026-12-29T10:11:55.116Z/73c8ce9b92c3 | 00edee7e4fbc | 2026-12-29T18:11:58.949926+08:00 |
| COMPARE | L869 [26012,26810) 798/1/0/0/d13626f7e854 | 344/345/2026-12-29T10:11:59.154Z/bb0fbe5f7ac5 | 4b9fdf78d2c6 | 2026-12-29T18:12:25.080413+08:00 |
| FIRST | L870 [26810,27607) 797/1/0/0/0660d29fed22 | 464/465/2026-12-29T10:20:46.632Z/cd8500524159 | 9bcaae8f6776 | 2026-12-29T18:24:04.127905+08:00 |
| D | L871 [27607,28400) 793/1/0/0/cfaf20c57a1d | 541/542/2026-12-29T10:24:04.201Z/0d5dbbe81ee0 | 9bcaae8f6776 | 2026-12-29T18:24:14.764555+08:00 |
| T | L872 [28400,29189) 789/1/0/0/a40b22ab387f | 558/559/2026-12-29T10:24:21.580Z/b7ad0dc099a1 | 9bcaae8f6776 | 2026-12-29T18:24:34.508260+08:00 |
| E | L873 [29189,29984) 795/1/0/0/d2449be20f9f | 575/576/2026-12-29T10:24:48.075Z/f1a685f698d9 | ce71662b8014 | 2026-12-29T18:26:45.431229+08:00 |
| M | L874 [29984,30779) 795/1/0/0/9043ed9e7aae | 589/590/2026-12-29T10:26:45.772Z/e3dcf6a85a4d | a6e5e9f7e3c0 | 2026-12-29T18:27:06.629489+08:00 |

判闭须各期各阶段用同一受派者原样、可单独定位的当时原生工具返回和真正签署事件，带物理行或保留原版未载、序/时间/字节签、原格键、先后及来源范围。可见阶段签与实际取得时间分别对齐，后出补正保留版次。早期缺一项即保留具体行和缺项，不凭新样本或现时签填旧返回。

**R258-01 · 候选端点、实访与依赖。** 259 已恢复 I259.L194–204 的十条历史 A 末格（225、227、239–243、252–254）。本席再取旧 74 组各自末格原载荷与 3102 个指定样本原段，包括 223 原图和 224 对 223 的独立补正。A241 的 V02/V07/V12 各 E01–E12，从原格及对应本图定义同时恢复 36 个终点。A241.L62–73 的 ordered_nodes 与 output_key 定向；每个候选输入在原格 candidates 内有序，已给值有自己的 output.key，空输出仍从本图定义取终点。V02.E1 的 H→id 在 L91/e6875de8a16b，值为 u16 3；E2 的 id→is_power 为 false，E3 未给结果而终点 selected 存在。V12.E12 在 L242/45e3fc89a651，selected、K、D→same。D259.L1074 原样窗 857ff57d7985 保留作错栏证。

A248、B248 四指定案×14 边再加各自末格，共 114 次取源登记。区分原格的 visited 候选访问、acquired 已取得及各自键和先后。C02.E1 两侧 visited=[H]，acquired 各有一项；A 原载荷 L447/fdd73d9e6fcc，B L420/e096af433911。末格的 A.L700/05d49f36a670、B.L683/1fdbce2a1601 都访问 E05 而 acquired=[]，空集合和未登记字段各有原义。D259 的空 actual_key 摘要 38e0b9de817f 本身不能代表已取得键。判闭须对 223–259 共 76 个按侧原图组（含补正），逐组末格、全部指定样及不同原键模式按每侧原格取定义／箭头、实际用了什么、值或根因、规范编码；多输入保序。两侧和 259 新加的双图各自回取，不让另一侧的方向替本侧作原证。

**R258-03 · 报告签、签件、样本和计量。** AD249.L597 给列头，L600 给 D00-247 规范签 a8b2df33a1cb、P13 行签 58d277d789cf。AD255.L541 为标题，L542 为分隔，L545 的 R254-02 为规范签 1dfe4618a1e5，抽样返回行签 81858d479ce1、样本 e8fe98308138、计量行签 2f7bc18973db。签件字节 d70542cc111e 由后来 AD257.L323、341、346 另证，须保留补据身份。D259.L695 引历史签及待判组，用内稿全文代报告签行。以下三处按首次公开版逐行重开。

| 事项 | 版／外 Blob | 首次公开的直接原窗 | 各栏所证 |
| --- | --- | --- | --- |
| AD255.report | 22362563ee97/f0862c177dce | L561 [152709,153421) 712/1/0/0/5d83481c9f39 | 255 报告规范签 79e3fe00fd07 |
| AD258.report | 245bc71e301a/c8d1915acd3d | L862 [298972,299386) 414/1/0/0/e91d6055d02a | 258 正文 1bc9fd1fffa7／规范签 701f17420c20／签件字节 be5bc15057f2 |
| AD258.report.sample | 245bc71e301a/c8d1915acd3d | L864 [299387,299826) 439/1/0/0/3011dc6ca4f5 | 258 报告样本 12c20027f7cb／返回行签 016b4d1f0baa／P13 行签 621e0cc0a2b3 |

判闭须按表头拆开 255 的 15 签和 258 的 22 签，245–253 九个组、254–259 的组及当期具名报告单列。分别保留每笔成员/组实际规范值、原编码、签件字节摘要、取样原返事件行、所消费的图样摘要、P13 的独立原行，报告正文和报告署名行、整件首版、发表嵌入及行差另列。I259 还须保存 L791 的报告正文短签、L795 的独立报告签及其样、另取交回原返。不把分隔符、缺栏、全件摘要或后版签件写成首版值。原窗切至该列或该行，后版物证另列；六件的直接消费者都能在本件查到自己的版和证位，方可具名签闭。


## 保全及 D00 的逐员、逐组判定


R258-02 在 I259.L206、L649、L775已签闭，规范签／签件 4673bd2561d7/34debca259df。实派席重开 A236、B236 各 42 格（20 成功、22 空、20 事件），两边各 16 个不同成功摘要；40 个成功值实际重解。V03.E1 A.L85/678a1b2bfbf1、B.L43/3de9f52ac189 的 terminal.value 为有型 u8 0、enum normal、bool false，键序排序紧凑 JSON 加 LF 得 428b6c8211cf。231/232 两侧 56 个有值关系的 terminal 原空而 reads/read_sequence 可用。各侧用各自原键和编码复核；保持 R258-02 的原闭。

R254-02 的 A/B248 末格分别 L700/L683、各 252/150/102/150。R255-01 的 216 对每侧 73 个真首因、143 个空首因；R256-01 的 255 表实签 L543–557 共 15；R257-01 两侧 E12 各 11 调用、11 个整数 -22、2 个资料缺，22 调用共 66 个 uint 形参，file.c L129 原签名；R257-02 的 U252 首签前原序 23 字段，7770 字节、a7b95020c19f。各保留其自己的已有闭签，审者逐笔以本批产物取样另签保全。

| 组 | 上一轮按首发顺序的实际成员 | I259 当期组签（规范／件） | 260 的裁定条件 |
| --- | --- | --- | --- |
| D00-254 | R254-01 OPEN，02 已闭 | 4bcaf812f700/e9a103e57412 | 先补六个成员的首签并审全 161 身份精度，保全 02，再按两员单签重判。 |
| D00-255 | R255-01 已闭，02 OPEN | 56b7abe1b953/8d91f519e2b3 | 保全 01；02 的公开阶段原返逐笔满足后才能判两员全闭。 |
| D00-256 | R256-01 已闭 | 4ab1ba2d33de/2bf6da812e69 | 保存原闭；本次保全另签。 |
| D00-257 | R257-01、02 均已闭 | 88b702abe37b/1de21a43d111 | 依序保存两员及组闭。 |
| D00-258 | R258-01 OPEN，02 已闭，03 OPEN | 2c7c573fb639/655a64ad54c2 | 初版及追加 03 前后两个原组签分别保留；01、03 实证过门、02 保全后才判组闭。 |
| D00-259 | 作者 []，独审新增 [] | 28d1cc8e63f7/81d560646792 | 保留 EMPTY 的事实；空组不增加成员、不虚构闭标。 |
| D00-260 | 设计未有成员 | 待实际独审 | 作者冻结原样、独审新发现按初发顺序和实签另列。只有实际发现者在实际时点登记。 |

D00-245–253 原顺序各有 3/1/1/0/1/2/2/2/1 名。保留 D00-248 空组、各期作者原冻结 [] 与审后成员的差别、每个最近有效签、真实追加、更正来源和实际序。259 的四个未闭成员及上述三个未闭组分别补证、分别判闭；未满足的各签 OPEN。


## 原门与本题实证的双向对照


以 I259 的 109 门逐一回开首次增加该路径的执行提交。设计已查 86 个初版的单父树均原缺该路径；在 D259 所存旧索引的 108 门逐一裁取原根、原键/原值半开字节并验五数；新增 U259 再从定稿原根重取。现有 1629 个冻结字段、1621 个首签前字段。388 个旧实质判据键加 U259 的五个动作/重开键共 393 个，U259.scope 另作题域保留；数组内各项仍按原序逐条核。U259 根为 D259.L891–915 [1593105,1683580) 90475/25/0/0/71d712902101。按原序去末附 first_receipt_short12 后以 UTF-8 紧凑 JSON 加单 LF 实取 90336/1/0/0/b061cadc8e16。它由 259 作者 18:24:04.127905 实签，I259 技术待证签 8601b928e3f9/a34c5b4f1eb4。

下表以短编号定位全 ID，首版由对应的 D259 原门行反查确切路径。外键、根、原序字段、归属及每条实质判据均在原件中；摘要对物理原根及下述一个直接原字段分别计。下表“原门所缺”给原字段的有界摘义，省略处回原键，不能据摘义删其判据。所有 109 门的实证状态仍待证。260 的 20 案给的是给定字和静态算式，不能独自交付任何一次实际构建、设备、调用、产物或结果。反向查原门已有证据时，下表列出可能复用的固定式、对象边界或截然独立的对象；只在身份、时点、读者均可证时才记共用，条件相似不算实证通过。

| 旧门（D259 行） | 首版提交／Blob、原根物理行和半开字节签 | 原序实质键及一处原字段 | 与 260 的双向实比范围 |
| --- | --- | --- | --- |
| U174-01（783） | b1399c949365/c81b9a45724b /evidence_boundaries/0 L51–67 [2071,2687)/56456540ca82 | premises, unknown, reopen_when。unknown 实际活动头、编译器常量探针选择、诊断、产物符号与链接行为 · 0053d17991df | BCD 字节的常量路径与两位十进制；这里取 W0/W49 二进制位。 |
| U174-02（784） | b1399c949365/c81b9a45724b /evidence_boundaries/1 L68–82 [2687,3371)/4777fd42503f | premises, unknown, reopen_when。unknown 实际 RTC 采样、模式、时间及日历字段有效性；越域与副作用输入行为 · 798ff6e38d65 | BCD 字节的常量路径与两位十进制；这里取 W0/W49 二进制位。 |
| U175-01（785） | 3221fd6694e9/a66a6c581707 /evidence_boundaries/0 L527–546 [17866,18694)/f9ae19f9c959 | premises, unknown, reopen_when。unknown 编译器的诊断、接受状态、预处理的活动声明和生成代码。 · c11083dccfa5 | 历法输入和 rtc_time 字段；CHS 三个成员没有日期含义。 |
| U175-02（786） | 3221fd6694e9/a66a6c581707 /evidence_boundaries/1 L547–562 [18694,19412)/c29f337548a2 | premises, unknown, reopen_when。unknown 负秒、全域年代映射、时区、设备采样和外部状态变化。 · ad5e97ee10b1 | 历法输入和 rtc_time 字段；CHS 三个成员没有日期含义。 |
| U176-01（787） | bebc77514916/77c1375c5c4a /evidence_boundaries/0 L474–493 [14735,15523)/81d43d608ab2 | premises, unknown, reopen_when。unknown 当前工具链活动覆盖门／宏与预处理选路、实际 ABI 的联合体布局、接受、诊断和生成指令。 · 65562a47d99f | 有界整数的位宽可比；不需要旧乘积高半或实际编译选路。 |
| U176-02（788） | bebc77514916/77c1375c5c4a /evidence_boundaries/1 L494–508 [15523,16250)/3cbbccd83692 | premises, unknown, reopen_when。unknown 题外位移、s64 最小值、过宽商、零除数及带副作用实参；设备或外界状态无观察。 · 61a1c87240ee | 有界整数的位宽可比；不需要旧乘积高半或实际编译选路。 |
| U177-01（789） | b96fa017a84c/49c4f06742a6 /evidence_boundaries/0 L841–875 [23193,24296)/1adf4dc58399 | premises, unknown, reopen_when。unknown 各构建实际活动宏、头文件选路、真实编译诊断、ABI、机器指令及生成产物。 · 73007518795b | 算术舍入的输入/返回与 W49 布尔判别分开。 |
| U177-02（790） | b96fa017a84c/49c4f06742a6 /evidence_boundaries/1 L876–898 [24296,25301)/9202cfcf5af9 | premises, unknown, reopen_when。unknown 负数倍数域、零步长或除数、溢出、不同混合符号、窄类型提升、非 32 位除数及带副作用调用的题外行为。真实运行和设备效果待 · 77593841da78 | 算术舍入的输入/返回与 W49 布尔判别分开。 |
| U178-01（791） | 44222d7c168a/c55110b0bba0 /evidence_boundaries/0 L472–506 [15442,16707)/588cf47ee207 | premises, unknown, reopen_when。unknown 实际活动翻译单元、包含搜索路径与顺序、活动 typedef / 宏、编译器及版本/语言模式、实际位宽、ABI、诊断、内联 · 65924029defa | 按位操作同用整数提升，旧符号扩展和旋转结果单独取证。 |
| U178-02（792） | 44222d7c168a/c55110b0bba0 /evidence_boundaries/1 L507–540 [16707,17925)/a8b895ad6c59 | premises, unknown, reopen_when。unknown 活动语言模式与目标编译器对超范围无符号值到同宽有符号值的实际约定、可能的其他结果/诊断，以及实际代码。 · 8cf4f4a5c1fb | 按位操作同用整数提升，旧符号扩展和旋转结果单独取证。 |
| U178-03（793） | 44222d7c168a/c55110b0bba0 /evidence_boundaries/2 L541–569 [17925,18983)/8cabcfcb68b4 | premises, unknown, reopen_when。unknown 活动语言模式和目标对负有符号右移的规则以及实际产物中的移位行为。 · 443b9305c797 | 按位操作同用整数提升，旧符号扩展和旋转结果单独取证。 |
| U178-04（794） | 44222d7c168a/c55110b0bba0 /evidence_boundaries/3 L570–602 [18983,20158)/8660d3953c3f | premises, unknown, reopen_when。unknown 题外类型或实参、越界下标及副作用情形的具体行为、真实调用点/输入来源/活跃路径、软件实际运行与外部状态。设备或真实 I/ · 4145d460ded7 | 按位操作同用整数提升，旧符号扩展和旋转结果单独取证。 |
| U179-01（795） | 6ffe327fdab7/0366cee79d7c /current_evidence_boundaries/0 L733–773 [24564,25937)/b693c5f7f138 | premises, unknown, reopen_when。unknown 活动翻译单元／搜索顺序／头与 typedef、编译器版本和语言模式、GNU 形参和属性的实际支持、诊断、实际 ABI／有 · fd1c9d4da6af | 可共用已证字节序前提；UUID/GUID 字段身份不提供识别字。 |
| U179-02（796） | 6ffe327fdab7/0366cee79d7c /current_evidence_boundaries/1 L774–814 [25937,27187)/731c3e534b2f | premises, unknown, reopen_when。unknown 负值、超域或有副作用实参的调用、实际调用点及输入来源、内存读取／分区解析、磁盘或固件状态、实际启动与设备行为。 · e00155478fbb | 可共用已证字节序前提；UUID/GUID 字段身份不提供识别字。 |
| U180-01（797） | 341c0ed276d6/441fb44a45b7 /new_technical_items/0 L507–545 [14190,15264)/697552d90a76 | premises, unknown, reopen_when。unknown 实际活动头、搜索顺序、语言模式、位宽、编译器与目标版本、ABI、布局、对象表示和诊断。 · 1501697d20e9 | ELF 记录中的位字段和本题识别数组分别定位。 |
| U180-02（798） | 341c0ed276d6/441fb44a45b7 /new_technical_items/1 L546–568 [15264,16136)/26e503ca2de4 | premises, unknown, reopen_when。unknown 实际调用及实参形态、符号表范围、对象字节序和序列化、文件 I/O、装载及重定位动作。 · 8eeedc2f7010 | ELF 记录中的位字段和本题识别数组分别定位。 |
| U181-01（799） | f604678d9ef1/3dc3a8a1770b /new_technical_gaps/0 L799–853 [28375,29946)/1ec50249dd4a | premises, unknown, reopen_when。unknown 实际翻译单元、搜索顺序、活动头及宏、真实编译器与目标 ABI、所得整数布局。UAPI 头对实际用户态库或应用的采用待证。 · f28251b560f0 | 设备号可在同一磁盘已有绑定时导航；号码不能给出 id 或 CHS。 |
| U181-02（800） | f604678d9ef1/3dc3a8a1770b /new_technical_gaps/1 L854–904 [29946,31409)/589d566503fe | premises, unknown, reopen_when。unknown 实际设备、初始化和调用实参、登记结果、节点状态、磁盘 I/O、动态主号、题外负值／溢出、分区扫描和回调。 · f158f52d0f7f | 设备号可在同一磁盘已有绑定时导航；号码不能给出 id 或 CHS。 |
| U182-01（801） | 792c5000c8c5/e4507e5d6c53 /new_technical_gaps/0 L777–793 [31209,31929)/2b2c5cde6d76 | premises, unknown, reopen_when。unknown 活动翻译单元、头与宏的真实选路、编译器及目标 ABI、实际诊断和产物。 · b138fbad74b2 | PCI 控制器与 ATA 设备仅可能有父子身份；原类码表不提供识别视图。 |
| U182-02（802） | 792c5000c8c5/e4507e5d6c53 /new_technical_gaps/1 L794–809 [31929,32769)/111b38787c92 | premises, unknown, reopen_when。unknown 真实 BDF、VH/Hword/S 的读值及读间一致性、活动表和对象状态、实际入口活动、后续注册、I/O 与设备结果。 · cf9039f3ec77 | PCI 控制器与 ATA 设备仅可能有父子身份；原类码表不提供识别视图。 |
| U183-01（803） | e6afac9fce0a/e9a32ec83af6 /new_technical_gaps/0 L736–754 [33286,34223)/416366a97e86 | premises, unknown, reopen_when。unknown 活动翻译单元、实际选用头及宏、真实工具链与参数、执行字符集、目标 ABI 和产物是否对应。 · 2feb2bc69e96 | 键盘取码及字节表没有磁盘设备或 W0/W49 原值。 |
| U183-02（804） | e6afac9fce0a/e9a32ec83af6 /new_technical_gaps/1 L755–770 [34223,35152)/f4db8f7a5d4a | premises, unknown, reopen_when。unknown 真实设备、注册、IRQ、取码可用性、等待时长与唤醒、并发读写、真实 copy_to_user 返回及用户空间观察。 · 111794245403 | 键盘取码及字节表没有磁盘设备或 W0/W49 原值。 |
| U184-01（805） | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/0 L1088–1098 [44411,45139)/f067e1e05d03 | premises, unknown, reopen_when。unknown 活动翻译单元、头、工具链参数、执行字符集、目标 ABI 和实际产物是否对应。 · 69ad2768d954 | TTY 输出字段和几何写的目的对象及消费者各异。 |
| U184-02（806） | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/1 L1099–1109 [45139,45962)/ecd7329838b4 | premises, unknown, reopen_when。unknown IRQ 注册和实际投递、线程的实际启动与调度、计时守卫时间、真实格式化内容和端到端字节传递。 · 94a18cb4149a | TTY 输出字段和几何写的目的对象及消费者各异。 |
| U184-03（807） | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/2 L1110–1120 [45962,46704)/7955c3a7a7f2 | premises, unknown, reopen_when。unknown 真实缓冲地址、容量、pitch、像素格式、并发写者、长位置和硬件实际画面。 · 9bb3087cb48f | TTY 输出字段和几何写的目的对象及消费者各异。 |
| U185-01（808） | 3e453ef865ee/b0868cf01fcd /new_technical_gaps/0 L1869–1892 [60237,61042)/bcd81c7cf655 | premises, unknown, reopen_when。unknown 实际选用翻译单元、编译参数和活动头、平台宏、工具链诊断、目标 ABI 与链接产物。 · e275990b533d | 错误名与配置分路的条件/返回各有源，未取真实错误号。 |
| U185-02（809） | 3e453ef865ee/b0868cf01fcd /new_technical_gaps/1 L1893–1908 [61042,61811)/3e5c74b88cf8 | premises, unknown, reopen_when。unknown 实际到达所需调用关系、ptr 转换值、真正在用的格式规范和缓冲，终端或日志可见结果。 · b6bd212d2985 | 错误名与配置分路的条件/返回各有源，未取真实错误号。 |
| U186-01（810） | a920ec4d1014/56094b21993c /new_technical_gaps/0 L3733–3748 [111276,111966)/559cc037ee23 | premises, unknown, reopen_when。unknown 实际活动头、宏、大小类型、翻译单元和编译链接实际对象。 · a667c742afa7 | 位图操作的字宽只可作用于同构建的模型前提。 |
| U186-02（811） | a920ec4d1014/56094b21993c /new_technical_gaps/1 L3749–3764 [111966,112666)/742018361e7a | premises, unknown, reopen_when。unknown 具体编译器的内联、常量传播及产物调用路线，实际操作数与读写状态。 · 6a08c234e171 | 位图操作的字宽只可作用于同构建的模型前提。 |
| U186-03（812） | a920ec4d1014/56094b21993c /new_technical_gaps/2 L3765–3781 [112666,113362)/deff99067b86 | premises, unknown, reopen_when。unknown 活动 DEBUG／头文件／位操作实现、机器写入、实际集合与缓冲输出。 · bbcfc80abc44 | 位图操作的字宽只可作用于同构建的模型前提。 |
| U187-01（813） | c7ec472fb901/9e1ff679245e /new_technical_gaps/0 L908–923 [41518,42145)/171c4102cb71 | premises, unknown, reopen_when。unknown 实际启用的头、宏、编译器诊断、翻译单元与链接产物。 · 55fb62b53801 | FAT 名称同盘仅可关联卷身份，目录记录不出 ATA 识别字。 |
| U187-02（814） | c7ec472fb901/9e1ff679245e /new_technical_gaps/1 L924–939 [42145,42861)/7017848c1caf | premises, unknown, reopen_when。unknown 实际调用传入的别名字节及长度、短名生成条件、槽缓冲和持久化盘面字节。 · dd0ee90aa95b | FAT 名称同盘仅可关联卷身份，目录记录不出 ATA 识别字。 |
| U188-01（815） | 40460128d004/a7234c53395b /new_technical_gaps/0 L930–940 [43754,44491)/61798bf7a2ff | premises, unknown, reopen_when。unknown 有效编译配置、活动头与宏的展开、整数 ABI、实际翻译单元、编译和链接产物。 · 5324f64e9bd9 | 同设备、同次已解码 id 可交叉定位 W49、W53–56。旧门跟踪 n_sectors，须另证 W0 位义和三笔几何回填；当前算例不证旧容量实读/写。 |
| U188-02（816） | 40460128d004/a7234c53395b /new_technical_gaps/1 L941–951 [44491,45253)/52a8c694e7f2 | premises, unknown, reopen_when。unknown 实际运行进入容量段的设备、经解码的输入识别字、首次写前、清零后和回填后的 n_sectors。 · 2c2dcdb559b4 | 同设备、同次已解码 id 可交叉定位 W49、W53–56。旧门跟踪 n_sectors，须另证 W0 位义和三笔几何回填；当前算例不证旧容量实读/写。 |
| U189-01（817） | e8a607809191/cbf9e9cb4833 /new_technical_gaps/0 L2126–2160 [78938,80383)/7d91989865cc | premises, unknown, reopen_when。unknown 实际启用配置、使用的头与声明、编译器选项与诊断、翻译、对象及链接产物。 · 27178706ab8d | 可按同一 dev 的真实关联共享设备身份；名称来源与三个几何目的槽分别取。 |
| U189-02（818） | e8a607809191/cbf9e9cb4833 /new_technical_gaps/1 L2161–2189 [80383,81649)/1bdccdb849c3 | premises, unknown, reopen_when。unknown 实际探测所取设备与 j、当时源名、初始化及复制前后目的字段全部字节和用户可见名称。 · 3d5f23b49965 | 可按同一 dev 的真实关联共享设备身份；名称来源与三个几何目的槽分别取。 |
| U190-01（819） | 06c13a4e7176/d96df92b3c61 /new_technical_gaps/0 L913–928 [79334,81023)/cf4b5504dec9 | premises, unknown, reopen_when。unknown 实际纳入的翻译单元、头路径和最终宏、编译器和参数、诊断、对象以及链接映射或符号。 · 96d41f4bf8ed | 均可能取同次 IDENTIFY，但 W106、W117–118 和逻辑/物理扇区大小不同于 W0/W49 和 CHS。 |
| U190-02（820） | 06c13a4e7176/d96df92b3c61 /new_technical_gaps/1 L929–943 [81023,82731)/e1e5e305c849 | premises, unknown, reopen_when。unknown 真实设备和该次调用的标识原字、选中的 qc、调用/返回、宏的实际值及字段在不同时间的状态。 · b0244720aa09 | 均可能取同次 IDENTIFY，但 W106、W117–118 和逻辑/物理扇区大小不同于 W0/W49 和 CHS。 |
| U191-01（821） | bca848e9ff22/d4d815625f1d /new_technical_gaps/0 L1920–1936 [107497,109385)/b6d773508bb7 | premises, unknown, reopen_when。unknown 该次构建生效的配置、实际编译参数与头路径、活动定义与已装入的目标对象。 · 151fbfd17f8b | 同次 configure 的 W47/W59 及 multi_count 位于较早片段；未提供本题 W53–56 的判定或三个 u16 写。 |
| U191-02（822） | bca848e9ff22/d4d815625f1d /new_technical_gaps/1 L1937–1951 [109385,111129)/a0a4c1a9adc5 | premises, unknown, reopen_when。unknown 同一设备和同一配置调用的 W47、W59 原字，进入和离开所选段的字段、后续实际消费者、同一次传输的消费量与时点。 · 3656b15b593f | 同次 configure 的 W47/W59 及 multi_count 位于较早片段；未提供本题 W53–56 的判定或三个 u16 写。 |
| U192-01（823） | 5d728b2a17cd/58841c9fb573 /new_technical_gaps/0 L3353–3399 [152533,154383)/61ecd11e0dca | premises, unknown, reopen_when。unknown 与固定源匹配的实际构建配置、使用的头和宏、链接及装入对象身份。 · ae9dba1145b4 | CHS 是可关联的设备几何；taskfile 高低地址字、输入来源与命令实参须另外取得。 |
| U192-02（824） | 5d728b2a17cd/58841c9fb573 /new_technical_gaps/1 L3400–3434 [154383,156066)/e9505acc85e7 | premises, unknown, reopen_when。unknown 同一设备同一命令的任务文件输入、高位取得条件与原读数、入段旧值、实际消费者与时点。 · 7c1fd2d17b17 | CHS 是可关联的设备几何；taskfile 高低地址字、输入来源与命令实参须另外取得。 |
| U193-01（825） | 6d5a42f56122/f88a0a4333ba /new_technical_gaps/0 L266–266 [80661,82024)/a9a5c78a2bc6 | premises, unknown, reopen_when。unknown 实际装入对象以及同一设备在该次配置中的 IDENTIFY 原字和配置前后 flags。 · c26d7b0fa61a | W49 到 C351、C352 的实际调用身份有条件共用；旧门消费刷新功能和 LBA48 等字，此处在 LBA 调用入口止。CHS 分支需独证。 |
| U194-01（826） | 1c334a46913b/f7244bcd63b3 /new_technical_gaps/0 L315–315 [70655,72021)/68bcd3d05fbc | premises, unknown, reopen_when。unknown 一次实际到达 myos_ata_qc_issue 的 qc->tf.protocol 与所选被调者。 · 47dd0aa4e4de | ATA 协议类别取自任务文件；不据此推 W0 类型或 CHS 回填。 |
| U195-01（827） | 5609a30d6b6b/cf9118a9a75f /new_technical_gaps/0 L233–233 [94293,95214)/3ac724bd08d8 | premises, unknown, reopen_when。unknown 一次实际消费时同一设备的 W86、W119、W120，及调用和返回值的对应。 · 59c2c18e8a9c | 可共享同一 id 视图；W86、W119–120 等诊断特性不能代 W0/W49。 |
| U196-01（828） | c1f4a50dcee0/6a73a3eb70f8 /new_technical_gaps/0 L175–175 [67732,68588)/93e9c6b2e554 | premises, unknown, reopen_when。unknown 同一设备时点的 W76/W78、当前装入对象或宏实际展开的入口、各定义消费值与返回。 · 24cf01081bd3 | W76/W78 的 SATA 有效性与 W53&1 不同；同设备也需分别取字。 |
| U197-01（829） | cc6afad68774/76c29ce79ada /new_technical_gaps/0 L252–252 [131507,132481)/44a31fb5f001 | premises, unknown, reopen_when。unknown 某一设备时点 W206、实际装入对象及该次调用确实读取和返回的关联记录。 · 453d694bfaed | 同一 IDENTIFY 可关联；W206 的 SCT 功能原字和消费者独证。 |
| U198-01（830） | b726e21576be/2e987252e037 /new_technical_gaps/0 L418–418 [99214,100922)/9850985475bc | premises, premises_source, unknown, reopen_when, reopen_source。unknown 同设备时点的状态字节、配对装入对象、相应入口是否消费及实返值。 · 60bffd1520c9 | ATA 普通状态字节来自另处；它不提供识别字的类别或选择。 |
| U199-01（831） | e0e958f2f59d/7ec8b1f35322 /new_technical_gaps/0 L170–170 [144354,148153)/48c16976fc83 | source_scope, premises, unknown, reopen_source, reopen_when。unknown 可关联同一设备、同次 IDENTIFY 与装入对象的原四字、当次函数消费与返回、同期缓存实际状态。 · 47685a102b95 | 可条件共享设备和识别用途；缓存支持/启用的原四字不能代入 W49。 |
| U200-01（832） | 1e3cea1b4afd/beebd5fe6c80 /new_technical_gaps/0 L166–166 [66001,67022)/cbcc3514c58f | source_scope, reopen_when。reopen_when 具备相应分析权限并有同一版本、同一次调用可关联的既有记录，能核实际装入对象和对应分类表、调用入口、原始字节或有界源与目标 · e8d137f8c8d7 | 字节大小写表独立于识别字的位序。 |
| U201-01（833） | 98129d5da5ed/3275c3664b30 /new_technical_gaps/0 L174–174 [54542,55956)/c6c452515dd3 | reopen_when。reopen_when 有相应分析权限，并可追到同一固定版本、同次调用的既有记录时，核装入对象、编译后采用的分支或内联形式、当时位宽和页粒度、带 · 633f1c8c51b5 | 页阶参数/返回无 CHS 对象身份。 |
| U202-01（834） | 477102a8ac40/92c677039d6b /new_technical_gaps/0 L148–148 [73614,77019)/871cf9a129ed | evidence_needed, reopen_when。evidence_needed 先具备相应分析权限。取得同一固定版本构建及可定位的装入对象、实际入口与选支。保全同一次调用的叶与 EAX/EBX/ECX · 76f1c22a421a | CPU 叶与设备数组无共同读取接口。 |
| U203-01（835） | a057d8d960e4/c5be26050255 /new_technical_gaps/0 L152–152 [118231,124323)/e3c29607255d | authorization_needed, evidence_needed, reopen_when。evidence_needed 同一固定构建及实装对象、实际 CPU 与可关联的一次入口，分辨每处 08 的当次四槽、选支、可核的实际调用/回调及同一结 · 2d9a4c4a3171 | 缓存几何描述 CPU 层级，柱面、磁头、扇区在磁盘设备成员中。 |
| U204-01（836） | 37f4f7283f87/0c80e8b70623 /new_technical_gaps/0 L158–158 [101214,115347)/84abf0e32ef0 | authorization_needed, evidence_needed, reopen_when, scope_origin。evidence_needed 同一获准构建、翻译单元和装入对象，实际 CPU 和同一结构体，两次实际入口，逐次叶/子叶与四输出槽、两张掩码，以及可定位 · 608f1c87a6e3 | CPU 能力位图和 W49 独立取源。 |
| U205-01（837） | 8a36a195b4bd/5c86e7df9055 /new_technical_gaps/0 L167–167 [185253,198741)/e8652db29612 | authorization_needed, evidence_needed, reopen_when, retain_U204_independent_condition。evidence_needed 可关联到同一构建、翻译单元与装入对象，同一 dentry/inode 的实际调用入口、前后 d_op 与 i_op、i_ · 7495bf58079c | VFS dentry/inode 类型与设备内 id 不共享字段。 |
| U206-01（838） | f0a53e9be8cc/82d096df3a93 /new_technical_gaps/0 L683–683 [372794,379973)/7e915d0869d8 | authorization_needed, evidence_needed, reopen_when。evidence_needed 同一构建、翻译单元与装入对象，同一张表及 type 对象身份、有效名字原字节、登记、注销和读者的有序调用、HEAD/ne · a815364c6fa5 | 文件系统登记项不提供 ata_dev_s 的任何一个字。 |
| U207-01（839） | b95a7b943914/52d13a9cc2a1 /new_technical_gaps/0 L1209–1328 [584098,588021)/8ed20b9ab9c6 | authorization_needed, evidence_needed, reopen_when。evidence_needed 关联同一构建、翻译单元与实际装入对象，证实实际使用的回调实现及资格。；标出同一 dentry、d_sb 对应超块与实际  · 01c1565f8554 | statfs 返回与真实 ATA 几何属不同层，需实证设备映射。 |
| U208-01（840） | 00c3e397cfe8/b57b7087955b /history_records/129 L5841–5841 [336288,339004)/dfd7258f4f33 | reopen_when, authorization_needed, evidence_needed。evidence_needed 把同一构建、翻译单元和真实装入对象连到所用的固定源码或可归属差异。；绑定同一父 inode / sb / s_fs_in · 3b32884d677d | tmpfs 内存对象无磁盘识别原证。 |
| U209-01（841） | c1aa06f3db5c/688599f4a9fc /new_technical_gaps/0 L1210–1210 [515275,519924)/3e8e152ad43e | reopen_when, evidence_needed。evidence_needed 将同一构建、翻译单元、实际装入的回调和列表定义连到对应源码。；绑定同一个 P/SB/H、三个普通子项、两份 file、各 · cbff24fdaa34 | dcache 游标位置与 disk->id 的索引来源不同。 |
| U210-01（842） | 70ec23a6e021/e92eca9bbbae /new_technical_gaps/0 L187–187 [825687,834185)/dc942d988a7c | authorization_needed, reopen_when, evidence_needed。evidence_needed 把同构建、配置、翻译单元及实际装入实现绑定到固定源码。；绑定同一挂载树、各内嵌 vfsmount、目录项、mountpo · b2ca7ba411cb | 挂载路径只能在另有登记链时关联磁盘身份。 |
| U211-01（843） | 65bdd0f9361d/d9c39d4bd39f /new_technical_gap L201–201 [892856,919946)/21e8c5561356 | authorization_needed, reopen_when。reopen_when Owner 另授同构建对象观察权。把源码、配置、翻译单元和装入实现相联，取得同一次调用的类型、ops、参数、有序回调、根 · e9f18ce8ad45 | devtmpfs 挂载上下文不能直接证磁盘识别信息。 |
| U212-01（844） | 3c125777367a/929aa725b8da /new_technical_gap L505–505 [776506,789007)/619b032fd771 | authorization_needed, reopen_when, evidence。reopen_when 绑定固定源码、配置、翻译单元和实际装入实现。实取操作表及回调、分配层实返、容器与 inode 成员关系、链环与类型化号字 · e0ab513c994e | 块设备 inode 可有条件辨认设备，需另建至 ata_dev_s 的同次映射。 |
| U213-01（845） | ec37b2660cd3/9353dd80a875 /new_technical_gap L1976–1976 [569129,586728)/3bf4e4068767 | authorization_needed, reopen_when, evidence_needed。evidence_needed 记录定点代码与实际配置和翻译对象的对应 · 3bfc9f2a1ce9 | 字符设备号范围映射没有此处字段或调用实参。 |
| U214-01（846） | ab5082b86f47/44c196272970 /new_technical_gap/gates L3200–3200 [889743,890636)/7c7ff8eb5892 | authorization_needed, evidence_needed, reopen_when。evidence_needed 辨别实际表头，定时器或任务结构中的嵌入结点，以及结点所存前驱可写槽。 · 69ab9275de30 | 哈希链成员链接及顺序与几何字段无对应读者。 |
| U215-01（847） | db74f81d30f9/a7db623e07f0 /new_technical_gap/gate L4917–4917 [1651416,1652284)/694ff0864d25 | authorization_needed, evidence_needed, reopen_when, scope。scope 只限制实际构建的容量与扫描断言。PC 的直接夹具支持纸面定义消费。 · a6cb36187892 | 块层容量可按同盘关联；容量单位和读取者不能代 ATA 三次写。 |
| U216-01（848） | d4b4805b5cd6/cbb2c3667c7d /new_technical_gap L3735–3735 [1428683,1429627)/f5251389869a | scope, authorization_needed, evidence_needed, reopen_when。scope 真实装入构建中该队列的区间移尾、身份查找、摘除及两端出队归属 · b29c1b3a1dd2 | 链表移除/转移各有自己的有序内存写。 |
| U217-01（849） | aac6ed240413/522770f17858 /new_technical_gap L117–117 [489704,490868)/7bfa733e546e | scope, authorization_needed, evidence_needed, reopen_when。scope 真实机器同一次 PCI 设备设置或单独扩展查询的字段、具体实现与返回归属 · d8310cdf6ea8 | PCI 头与 ATA IDENTIFY 不是同一地址空间；仅可能共享已证控制器身份。 |
| U218-01（850） | de0a3519c60a/34dcb3a025d1 /new_technical_gap L461–461 [390709,391927)/4f0134a95f8c | scope, authorization_needed, evidence_needed, reopen_when。scope 实际同一次普通 FAT 调用的模式转换、夹具对应的 i_mode 与私有 i_attrs 写入归属。 · c85d164eeb02 | FAT 属性、模式取自卷目录项，默认/当前 CHS 取自识别数组。 |
| U219-01（851） | 10f03c00a907/299336a5d1dc /new_technical_gap L469–469 [229506,230627)/c4fbd28055fc | scope, authorization_needed, evidence_needed, reopen_when。scope 实际构建上的一次普通 UID 或 GID 比较的真实归属 · e8c0b18566f8 | 用户和组编号的类型约束不能给磁盘原字。 |
| U220-01（852） | b66fb134d84a/43586e51f037 /new_technical_gap L118–118 [171538,172681)/1f37f2fb67bd | scope, authorization_needed, evidence_needed, reopen_when。scope 一次真实普通 worker 的请求 nice 与该任务实际静态读数的同一调用归属。 · 28f4f9990068 | 调度优先级、worker 名与设备几何各有输入。 |
| U221-01（853） | 9810123f7254/1e92fd7efea2 /new_technical_gap L302–302 [561402,563066)/f2f9f8742b97 | scope, authorization_needed, evidence_needed, reopen_when。scope 一次合法、持有期间稳定的 folio 中实际头位、阶和页数、字节容量、组内页与下一物理 folio 的同一观察归属。 · 25492b6c2ca2 | folio 范围和字节单位不提供柱面或磁头数。 |
| U222-01（854） | bff88e261b48/6162a2c185ce /new_technical_gap L367–367 [864616,866619)/83d85f2133a7 | scope, authorization_needed, evidence_needed, reopen_when。scope 一次普通 PCI 功能坐标、实际选择字和显示前缀在同一选定构建与观察实例中的归属。 · fa81af5d090c | PCI 设备功能坐标仅在确认主控映射后可共用身份。 |
| U223-01（855） | f87b6085b1a0/62bc7bbd29f8 /new_technical_gap L395–395 [2564107,2582571)/7aa15f6b03a5 | scope, authorization_needed, evidence_needed, reopen_when。scope 一字固定模型支持条件和编号。实际构建选体、待处理集归属及选择的真实时序仍需同一实例原始证据。 · 45b04c0c29e6 | 信号选择与识别字位操作只有普通整数模型可比。 |
| U224-01（856） | 1031eea0aeac/03eb91bfa6d5 /new_technical_gap L416–416 [1569217,1593184)/6e3d503a5491 | scope, authorization_needed, evidence_needed, reopen_when。scope 阶段 2 八个有效稳定短项夹具及独立 N L74 投影。实际构建选体和同一短项实例事实待证。 · 2d43a140e23d | FAT 首簇号的两个分字与设备当前三字分别核。 |
| U225-01（857） | edd14796a535/44f958b07364 /new_technical_gap L40–40 [415451,438984)/f7ae2f8afa7d | scope, authorization_needed, evidence_needed, reopen_when。scope 固定源码下八案的首字普通值模型。指定实际构建及同一对象的有序实例证据待取。 · 27617bd11d0a | 信号的两个掩码参数不同于识别的四个原位权。 |
| U226-01（858） | 24f58445072b/bd9fe22ce6c9 /new_technical_gap L43–43 [566703,595262)/bc1f93b071ab | scope, authorization_needed, evidence_needed, reopen_when。scope 固定源码与九个有效稳定池快照的纯查询源模型。指定构建的有效选体、同一实际池中分开三次接口求值及工作线程回收调用可达性均未 · 2d8a49e5ff3d | 工作队列空闲阈值无 ATA 识别/配置调用。 |
| U227-01（859） | 4e2486c25b41/aea4ec745128 /new_technical_gap L41–41 [396086,420487)/5a277a45ec9c | scope, authorization_needed, evidence_needed, reopen_when。scope 八份有效稳定 E820 表的源级区间与分类请求。实证门限于指定构建和同一有效表的诊断请求接收。 · bd677820cb05 | E820 类型和物理范围属于固件表。 |
| U228-01（860） | 653a77340578/3dd9c3427c38 /new_technical_gap L43–43 [545408,564617)/b6be043c02b3 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 该五参接口在指定构建中的同次入口及结果消费。须能同源关联输入、指针条件、已返回 N 与可选周期 C，各保留单位。 · 8c81517fa54d | 时钟源周期、纳秒与几何数无单位互换。 |
| U229-01（861） | bbab61ed8fc5/fd3b4d568a2e /new_technical_gap L44–44 [627051,690148)/982ee9bada3a | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建实际调用有符号纳秒三个接口时，对应入口、同一时基的按值实参和直接 int 或包装 bool 的实际用途。 · 802be927749b | ktime 顺序谓词与 CHS 短路的实参、返回分别定位。 |
| U230-01（862） | a17d072bca0f/459cf9b5ac2b /new_technical_gap L43–43 [657315,707847)/7842da0ce81f | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建选择 FAT 游标四个内联入口，实际同一游标操作顺序、编号及 bool 结果的消费归属待证。 · ece3c85d263b | FAT 表项游标可同盘，不能给出 ATA 识别字。 |
| U231-01（863） | 93e971b89b89/9fb8afaa2820 /new_technical_gap L44–44 [711970,747185)/4a1db84c7b3b | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建中四项 VFS 查询的真实选用、同一 inode 与超级块原标志、各实读顺序和带类型返回值的真实消费者。 · 4d0d3da803fa | VFS 标志的两个来源与本题 W49 的同字不同位分开。 |
| U232-01（864） | 96d61c257a5b/850cb82bdc8b /new_technical_gap L39–39 [42173,72606)/b68a07fa1147 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建中，同一次有效 PCI 总线对象所绑定根表、路由前的基础和扩展槽身份、实际选中成员和回调返回的直接消费。 · 507c3936ee81 | PCI 根操作回调仅可能到控制器；无 IDENTIFY 同次读者证。 |
| U233-01（865） | 1887885a9b4a/907ed5d9a69c /new_technical_gap L460–480 [1612955,1646385)/3e204b809a49 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建中，同一设备识别字 W75/W76/W78 的三个实际消费、有类型返回、软件标签类别和固定端口内部槽直接消费者。 · d0a730f664ef | 可关联同一 ATA 设备和识别视图；W75 队列深度、标签/队列身份仍独立，无法替 W0/W49 或三次 CHS 写。 |
| U234-01（866） | 18df5fdb3297/b7e19df11492 /new_technical_gap L455–475 [1883133,1917964)/297e975d3efc | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建中同一设备同一采集时点的扩展能力起点、C/V/D1/D2 角色、普通字原值与相应有类型结果及其实际用途。 · 0881ba7ac371 | 扩展能力头并非 ATA 识别字，需另证同主控关系。 |
| U235-01（867） | 86f1323a969d/6b8123553def /new_technical_gap L465–485 [3430747,3480493)/eb5296da3e9c | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建中同一端口、同次采集的 PCIe 能力起点，三个有名链路寄存器的存在性与原字，直接消费的类型、数值和用途。 · e5af0c45d0ba | PCIe 速度及宽度不能提供 ATA DMA/IORDY 支持位。 |
| U236-01（868） | 360b02f915bb/4ec1186c6baf /new_technical_gap L441–461 [2039092,2073066)/df6bdd331424 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建和同一 PCI 功能同次配置头布局、BAR 槽号、各原字的角色和存在性、64 位搭档或 ROM 偏移与原值，以及 · 079ef68c538a | 控制器 BAR 或 ROM 与识别源间需要实际对象映射。 |
| U237-01（869） | e355cab05900/c0d0467dc143 /new_technical_gap L465–485 [1685847,1713852)/3ba99d4f6807 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建中同一桥功能与一次同源观察的头型、窗口种类、成对低段与适用的成对高段，及同一区间的直接消费者。 · 9d0b4a87f76b | 桥地址窗与设备的柱面/磁头寻址有不同单位及读者。 |
| U238-01（870） | 4d0667cc35aa/e52b0c25856c /new_technical_gap L8252–8272 [2408663,2439251)/561780e99b54 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建、同一 PCI 功能、一次同源观察中同一 PM 能力的 PMC、PMCSR 字与同查询消费者。 · 0841a4375f86 | PME 状态不能充作 ATA 的设备类别或 IORDY 取值。 |
| U239-01（871） | 543c9318f48f/89b0ab70df72 /new_technical_gap L880–900 [655838,699896)/3520b25f958c | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建和同一 PCIe 功能。绑定传统 0x10 能力起点、Device Capabilities +0x04 u32 · 0f97a7cf8834 | PCIe 负载/读请求大小不同于块设备几何。 |
| U240-01（872） | d061f4e639bd/647877a061ad /new_technical_gap L950–970 [986318,1036855)/677afdf239e6 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建下同一 PCIe 端口与物理插槽，绑定 Slot Implemented、三个实际槽字与同次指示灯或在位字段消费 · aa726fe48176 | 槽指示控制来自 PCIe 功能，W0 可移除位也不能证物理槽状态。 |
| U241-01（873） | 3dbc6507b24f/797d9ad2d5f1 /new_technical_gap L937–957 [1183409,1252111)/627b27fbe2c7 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建下同一 PCI 功能的 0x0004 功率预算条目、同次选择与归属、三槽和直接预算字段消费。 · 95035f7036bb | 功率预算条目/读者另取，不能从 W49 支持位推出。 |
| U242-01（874） | 5df11af3e106/b598ce42ceb0 /new_technical_gap L887–907 [1268715,1309011)/570d4abb6335 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建下同一普通 FAT 卷、活动超块路径与同次分配。核 FSInfo 字节或默认值的来源和实际表项消费。 · f65c62410dfc | FSInfo 是卷实例的字节结构。若已绑定同盘可证身份，不能代 CHS 原字或目的写。 |
| U243-01（875） | 248f7d64c185/7f0b35cc318a /new_technical_gap L954–974 [4278371,4371031)/2258f5677dab | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 指定构建、同一 PCI 功能、同次使用的 MSI 或 MSI-X 能力身份与实际布局，按所选支路关联实际控制、槽位、相对 · 4596050abbb6 | MSI/MSI-X 使能、表和向量不等于 W0 的 CDB 中断比较。 |
| U244-01（876） | 2e03e7f85cb8/7608a74ba5e8 /new_technical_gap L1025–1045 [3766506,3770196)/1e824de5c4f6 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 同一功能的传统 PCIe 0x10 起点，设备报告能力/使能/检测，以及按实际角色分支解释根控制与根能力。 · bb9be6e1d984 | PCIe 报告字段的读者不提供 ATA 识别/配置消费。 |
| U245-01（877） | 65de55f7a5ef/9e9a2d64b995 /new_technical_gap L586–606 [4319431,4323478)/3c5aa8b4f6e9 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 同一物理 PCIe 链路上 E 与 RP 的传统 0x10 能力、L0s/L1 支持/控制、时延原码及 CLKREQ。 · b9e90c0b8413 | 链路功耗控制与 ATA IORDY 两位没有共同语义。 |
| U246-01（878） | ac55374e0122/e42c1a0a24d7 /new_technical_gap L47–47 [471443,473028)/64864d339d21 | scope, authorization_needed, evidence_needed, reopen_when, related_prior_scope。scope 同一题给 PCI 功能的三处能力：传统 0x10 的 v2 LTR，两处独立 0x18、0x1e 的容忍值与阈值。 · db05afc19e7a | 延迟阈值、尺度及读取位置与 W49 原掩码分别核。 |
| U247-01（879） | 2d007caa6834/d075ff8e0d87 /first_technical_gate L6519–6519 [146046,148910)/ef91fd978f03 | scope, authorization_needed, evidence_needed, reopen_when。scope 指定实际构建和 FAT 卷的一条可区分对象链，查找的原短项、返回 inode 私有对象，下一次传入父目录、输出缓冲的目标 · 70804a72ea07 | FAT 短项/私有 inode 同盘需另证；六次字节复制无 ATA 三次写。 |
| U248-01（880） | 773ea4f31cef/78eadfdae6f5 /new_technical_gate L1767–2534 [50688,65626)/d3e6558f2a8a | scope, authorization_needed, evidence_needed, reopen_when。scope 指定构建中一个可区分 PCIe 功能同一配置视图的 VC 端口与所选资源记录及实际读取、采用。 · 0b1598cbe493 | 虚拟通道输入键、资源字段和箭头端点均与新图分别取证。 |
| U249-01（881） | bd9bffee224a/80041aa1c29f /first_technical_gate/original L5488–5650 [111502,116000)/ecc9db97111c | scope, authorization_needed, evidence_needed, reopen_when。scope 指定构建、同一 PCIe 功能和配置视图下 REBAR 第一对 C/T 的大小支持与当前码、同一实例真实请求、本功能传统 · 03a89d7d24f3 | 可变 BAR 的能力和选定大小不能订为几何选择。 |
| U250-01（882） | 9bb78cf23db5/a4894c368943 /first_technical_gate L914–1017 [15503,18438)/fe2b1ad7e49f | scope, authorization_needed, evidence_needed, reopen_when。scope 指定构建中同一 PCIe PF 的 SR-IOV 数量、VF 候选路由/设备号及页尺寸的实际采用。 · dd2394166928 | SR-IOV VF 基址/步长与 ATA 设备实例无直接同一性。 |
| U251-01（883） | da8485a61841/b780abccb88e /first_technical_gate L573–2022 [34546,63159)/96e3cef4a816 | scope, authorization_needed, evidence_needed, reopen_when。scope 指定构建中同一可识别磁盘，其主 GPT 头、表位置、所选项的首末 LBA 与该次分区区间登记的真实采用。 · 26e1c658bc43 | GPT 可同一磁盘；逻辑块和首末 LBA 不等于 ATA 的 CHS 替代来源，须另证 W49 实际分路。 |
| U252-01（884） | 89d77ef909b3/e1b528266625 /first_technical_gate L420–444 [51289,59190)/8a931d876be0 | scope, authorization_needed, evidence_needed, reopen_when。scope 指定构建及同一普通 FAT 卷、挂载实例和缓冲，观察七字段复制、校验返回和几何写入的真实消费。 · df38f3c4847a | FAT BPB 几何源于卷缓冲；若同盘可共身份，七字段和挂载写入不能证 ATA 的三项回填。 |
| U253-01（885） | fdcd684858e9/43c08a41257b /new_gate_record/first_technical_gate L1554–1554 [197912,252258)/7e96d57e4d9a | scope, authorization_needed, evidence_needed, reopen_when。scope 指定 PCI 功能同次只读观察：头原字与保存值、所选0型 BAR2 原字或桥四字节、U/Q 对应的真实总线身份及实际消费 · 90b44d8ccce4 | PCI 类型与桥总线号只能在绑定控制器后关联设备。 |
| U254-01（886） | bb1d67b47a45/04b3cd391ee6 /first_technical_gate/U254-01 L27430–27430 [620025,622701)/f2f9bc3bb4de | scope, authorization_needed, evidence_needed, reopen_when。scope 同一真实功能的 PCI-X 命令与状态（或桥同址字段）和 cfg_size 的采用证据 · 63699ef5bc16 | PCI-X 读/拆分的能力字和 cfg_size 不触及识别数组。 |
| U255-01（887） | b4b1e59d86a4/218fecdbb8f0 /current_first_technical_gate L26722–26860 [476888,480246)/05d90dbaa868 | scope, authorization_needed, evidence_needed, reopen_when。scope 真实 PnP 资源描述符来源、完整 flags 和对应消费者 · dcbb6b76d077 | PnP resource.flags 原字及描述符来源与 W49 掩码不同。 |
| U256-01（888） | 4adde1f6674e/23173cb97657 /current_first_technical_gate L26527–26670 [445745,449543)/deac13f0975f | authorization_needed, same_run_binding, actual_word_evidence, actual_consumers_and_use。scope 本案 P、Q 同一链的指定构建中 PTM 双端角色、原字、同次控制和直接采用 · 67387b23663a | PTM 双端时钟原字和读者不属于 ATA 配置对象。 |
| U257-01（889） | 6d8e66c01b2e/e97715296c4f /current_first_technical_gate L607–768 [39728,43523)/ebe568e6aca1 | authorization_needed, same_run_binding, actual_readers, actual_fd_consumption。actual_readers 实际读者、入口、原字段结果与调用位置 · 8859ef1d55fb | 进程的 rlimit 槽及 f_dupfd 入参不产生磁盘识别字。 |
| U258-01（890） | 27a59c9b4da0/2d9e4ed4b6ea /current_first_technical_gate L881–910 [1563260,1566481)/56f8a901cf95 | authorization_needed, same_port_view, actual_reads, actual_use, reopen_when。scope 同一可区分 PCIe 功能的能力起点、S/K/T/Z 取数与真实采用。阶段2只有固定源码和普通值。 · 1e380ea8ca72 | 传统 PCIe 能力 S/K/T/Z 与 ATA 几何各用自己的视图、位权和读者。 |
| U259-01（891） | d868bdc308dc/7f3d2d1d8780 /current_first_technical_gate L891–915 [1593105,1683580)/71d712902101 | authorization_needed, same_function_view, actual_capability_reads, actual_consumers, reopen_when。scope 指定 PCIe 功能同次 DPA/TPH 采用；L899 [1593471,1593622) 151/1/0/0/4278ec2769b0 | DPA/TPH 需要扩展头、+4 原字、真实读者。控制器 PCI 功能可条件关联磁盘，任一侧实际字段都不由另一侧给出。 |

实派作者与独审按每门自己的条件原序分别对照。每个子判据列原键、原值类型、键窗及止于本值的半开段、原编码和身份、实有本题见证与仍缺证项、反方向原门能提供的具体片段及其边界。U256 的 YAML alias 在完整原文上下文解析；U252–259 的首签序列、末附签与冻结全根分记。对于大根只登记精确值窗、物理行、截取编码和可据以重建的原键，避免把几 MB 上一代对象再次包入新门。遇不同字段的序列/别名/多行，仍须重开原值验证；统一的相同状态串不足作比较。

把本题用于真实设备时需 Owner 另授指定活动构建、可归属的普通 ATA 设备和同次非敏感既有原证范围。须取得实际装入的宏与 helper 版本、有效识别数据的对象/时点、原 W0/W49 和主机序来源，各个主张对应的实际宏读者及有类型返回；若主张配置分路，再取同次 dev、C351 守卫和值及实际选中的函数。CHS 路径另需 W53–56 的短路实际顺序、所选三个源字、三个目的成员身份及按原序写前/写后 u16 和消费者。W0 设备类别位不能证明配置入口是否被调用，CHS 数值不能推出当前实际容量、介质能力、CDB 中断或 DMA/IORDY 运行状态。

A 与 B 各自签定并独立重开全量比较后，实际发现者逐门比较上述证据差额。有对应旧门就按实复用。仅当实证存在独立缺口时，作者才在该时点另取双侧指定四案、记录原生返回、本人 P13、当时上海实刻并首次具名登记；此前图稿与计划栏只写观察条件。D00-260 作者原冻、独审新增及后续处置分别计。期初 157/4/109/270；若确实另首登一个技术门且无其他真实变化则作者冻结 157/4/110/271；独审再按真实成员变化记账。


## 逐期账与六件交付


D 按全 ID 保留六列：首次性状与历次冻结/裁定、实际首发人/轮及时间精度、当期处置、首次及最近判据的直接证位、旧判据与本期/反向实证（ID 独立为一列）。实核全部 161 个文档成员、109 个原技术门。216–259 共 44 期，按期分列作者冻结/同批独审后两份四数；216–258 的 26 份可唯一嵌原稿分别实际截取，259 发表后再核该版能唯一嵌入，届时合计 27，249–252 等直接发表的原件仍按原形取。对同一份报表内层签及外层发表行差逐件验，不用跨期固定常数。

223–258 的 74 个原图组合（含 224 的补正）全量 12582/8154/4428/8298，指定 3102/2058/1044/2134。加 259 两张定稿后 76 组，全量 13062/8390/4672/8534，指定 3198/2108/1090/2184。旧案允许同格多事件；先从每侧实际端点、原读与事件数重计，再比各期整图/指定样，分开作者实样、独审抽样与全复算。245 独审抽样 128 格，246–259 的当期独审实取依次为 504/448/504/432/432/432/432/432/432/432/432/576/480/480。247 作者 29/29/0，独审 29/28/1，正式子集 28/28/0；248–259 正式槽 36/22/16/9/31/19/41/53/11/43/42/16，普通窗 1/2/2/11/14/10/14/10/6/19/16/15。阶段 120 笔的 11310 格另账。将上期计数和首版原证、当期新做的计量分开。

结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/ 。仅实派后本期交付下列六件。每件有独立输入版本和真实使用范围，每个外部事实在使用者自己的消费点能回到固定提交、Blob、原署/实际出处、物理行和半开原窗含尾短签。正文、表格、图、结构字段若直接消费不同来源，就在各自位置绑定。正式链接锚、图语法、YAML/P13 各按其实际类别校核。

| 件名 | 在该件必须独立复得的数据 |
| --- | --- |
| MANIFEST.md | M 列 T/A/B/D/E 五件实际版本/用途、两图原格区、阶段消费和时序、三条开工原句、授权与回读边界，最后从全部五件冻结原物取数。 |
| kernel-ata-identify-chs-routing.md | T 从本件给值另算 20 案、两字七个返回、两路径及三次具体写，列 280 份复算坐标、可逆来源与实际汇总。 |
| facts-and-boundaries.yaml | A 独立保存 host u16 视图和七个原式、实际短路、三写，280 格逐格端点、输入键、已读／未访、首因、类型值/事件，保留本图自身的字节位置。 |
| kernel-ata-identify-chs-routing-paths.dot | B 独立给低高字节及算术判定、实际箭头、同 280 格可复解载荷；以本图真实端点/坐标、访问键与事件证 B，独立于 A。 |
| deferred-findings.yaml | D 登 161 个文档成员、109 旧门与本批真实变化。四个 R 和各 D00 逐笔补证、逐组判定；分别保存原始版/字段窗、不同编码与双方比较。历史表可用精确原索引免嵌套复制。 |
| evidence.md | E 两份已签图均先冻结，各列实物 Git Blob、含尾五数、原格范围及指定四案；逐一解开 280 对的本侧输出、方向、首因、读键与事件。每条 Q 紧贴原定义，再列 27 个普通窗、三树整词、六探针、实际消费者。 |

A、B 草图各自先重取本侧全量 280 格、留原生返回后分别签定；COMPARE 从两份最终固定原物另开 560 格，留下 404 有值、156 空及 456 事件的实数与两侧差异。若有新的真实首登，FIRST 先重新取两图 C02/C03/C07/C12。D、T、E、M 各在自己签前另取这 112 格，并实际取自己消费的成品、原证、版本及工具返回，然后取本人当前 P13 和上海实刻再签。五次同样本仍有五条独立返回。阶段/成员/组/报告/交回分开；未发生的 FIRST 不造空签。独审另做 560 格全量，单个退回/保全/技术门/组/技术与正式裁定/报告/交回的每一笔均重新由本席原物取四案后实签。后继设计同理需读本次已采纳原稿、真实六件、交回和停笔，分别为设计及交回重取本批四案与当时 P13。

P13 以各自首次取得样本的原生工具返回、相应阶段的最新计量、当时峰值原行和当时上海实签为不同对象。各行保留零起序、物理行、UTC、含尾行签。计量依次为 input_tokens、cached_input_tokens、cache_write_input_tokens、output_tokens、reasoning_output_tokens、total_tokens，列最近六数、累计六数、截至当笔的投入峰值两组六数及可见上下文。区分值规范化签、签件字节签、样本签、原返行签与计量行签。已冻结成品每次重开、不改原签；禁先签后取样或用他席计量。

M 的三条开工原句在实际同轮发表提交，从 conventions.md 的开工自检、00-gpt-task-protocol-v2.md 的 P2 标题、63-github-write-retry-and-readback.md 的重试核回规定亲取。旧锚 L6/35a326e1d050、L22/face5cd8d85d、L74/5b7332ae86e9 是追溯入口，须重开当期全文并登记逐字原句、源行及实际首次 G00。规范逐条 P1–P13 在本件消费点落实。P1 对公共内容、摘要、发表字段及文件名查验；P2/P6 区分定义内逐字引文与普通出处；P3/P4 查三版本全 ref 和差异处六次探针；P5/P7/P8 限旧证、给值和未结；P10 实核两端、类型、单位、读取、动作及空因；P11 本席实读；P12 阶段 2。P9 分项 1/2/3/4/5/7/8/9/11/13 核文书，6 核交回外引，10 核旧树及净增，12 核材料类别。完整本机 P9、运行项目或项目脚本、编译/预处理/链接、字节码检查、Graphviz、VM/模拟、实机、真实 I/O、安全测试、密码分析均 NOT_RUN。

X18 为唯一发表人，按执行旧树与净增六件、固定及活动 Contents、API Blob/固定 Git/本地原件、两 PR 三讨论各分页至空页、旧评论身份/时间/原文及唯一新评论、可追溯发表时点做串行 63 读回。实际作者在新轮自行做 G04 并停笔后才另派独审；X18 核采纳具名原稿后，依实际窗口另办三件发表与完整回读。任何差异依原笔查清后再继续。当前由设计交回只产生合同候选，未取后继 G00。

259 执行后基线 980 正、4051 负。本轮实际发行计划 5 个新正项，分别为 259 的 INDEPENDENT_REVIEW、PASS_BOUNDED_SOURCE_MODEL、RETURN_DOCUMENTATION、R258_02_CLOSED 和 260 的 TASK_RELEASE。107 条本轮负项已与既有正项交叉筛清，发布成功后的推算为 985 正、4144 负，须以 X18 实际 G04 为准。本合同正常 READY_FOR_DISPATCH；261 才按窗暂停。


## 具名设计实签


MYOS2-LEAD-002-CODEX-DESIGN-260，任务 01a2c176-7469-7c61-aa4e-03c1c26ef246，原生轮 01a2c177-08ee-7522-b671-3f9b60143858，上海 2026-12-29T19:26:50.779579+08:00。本席签前另开 A259/B259 定稿四案，双侧 96/50/46/50，样本原返 565/566/2026-12-29T11:26:48.116Z/7288387f1648；实际样签 0922ec6b6d73。

P13 最近原行 566/567/2026-12-29T11:26:48.117Z/de1a3bb42875，近次 209649/206310/0/244/190/209893，累计 10714703/10289362/0/53526/9281/10768229；峰值原行 169/170/2026-12-29T11:04:49.592Z/d088f4353ec4，峰时近次 248482/229875/0/47/0/248529、峰时累计 3123328/2889791/0/4682/1263/3128010，可见限 258400。设计只签本合同。
