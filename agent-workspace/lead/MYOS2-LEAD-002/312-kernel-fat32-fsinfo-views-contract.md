---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT32-FSINFO-VIEWS-242
batch: 242
contract_number: 312
record_type: kernel_fat32_fsinfo_views_contract
evidence_class: 固定源码、静态普通值、已发表六件与采纳具名原件
phase: 2
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-242
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-242
designer_task_id: 01a2b610-de29-7112-9d4d-b30a007fbea0
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-27T14:12:52.595130+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 3dbc6507b24f
previous_release_short12: 286e07656387
adopted_review_sha256_short12: 48100fbcfb90
owner_order_turn: 01a2b5da-6da0-7641-858a-1e63906db850
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
sole_publisher: MYOS2-A-X18
future_sole_publisher: MYOS2-A-X18
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- 两项 241 文档退回和 D00-241 各待后继具名独审。
- 91 个原技术门保留各自另授权及实物条件。本题真实卷、活动路径、提示与实际分配消费仍待原证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SLOT-INDICATORS-240-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-pcie-slot-indicators240-reviewed-pcie-power-budget-records241.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/evidence.md
- mykernel/include/linux/fs/fat32.h
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/include/linux/fs/GPT.h
- mykernel/fs/fat/myos_fat32.c
- mykernel/fs/fat/inode.c
- mykernel/fs/fat/namei_vfat.c
- mykernel/include/linux/fs/fat.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
additional_signed_inputs:
- 241 已采纳具名原件 I241，全文、首退两笔、作者首登、交回、停笔及双方发表回读。
- 本席 28 项本人实读。各份版本、范围、全文短签和原生返回按末节及具名读账。
---

# 312　FAT32 FSInfo 的位置、两种字段视图与提示消费

FSInfo 原字节可以出现在槽内，但哪些值真正进入查找空簇，要看具体代码路径。本批合看分区相对位置、两种结构的相同字节、两条超级块路径及一个有界的 FAT 表扫描。第 241 批的两笔文档补证另有各自的原物和审签条件。

## 工作令与发表状态

Owner 原令定位行　MYOS2-A-X18 原处轮 01a2b5da-6da0-7641-858a-1e63906db850，原生 1395，上海 2026-12-27 12:55:20.772，原文「X17已归档。你继续推进10批次分析工作」。241–250 按两个五批窗口推进。原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 定每五批核回暂停、每二十批交接，至 300 或提前全完。

X18 是唯一协调人和未来串行发表人，01a2b338-7bf8-76d3-a879-b443818f3c16，gpt-6.3-astra / ultra。工作令第 30、31 条适用。241 的原暂停及原发布标记留在原评论。本次三件实际发表回读后本窗 1/5、本代 1/20、X18=1，发表前均为 0。沿存 C12=9、C13=1、X14=22、X15=10、X16=20、X17=20。245 裁定与 246 合同回读后先暂停封账，核最新后决及在途，再依该十批令办 246–250。250 裁定及 251 合同回读后停在 251 作者前等 Owner 另令。仅 245、250 两次后继发令带五批暂停正项。260、280 若尚在办，完成收尾与回读后交接。

242 执行状态 READY_FOR_DISPATCH，前提是 241 裁定、检查点及本件同轮完成正式 G04。当前作者与独审 UNASSIGNED，first_G00 为 NOT_TAKEN，首项 NOT_STARTED，结果目录 NOT_CREATED，business_writers 为空。作者应为独立实派 Sol / max，独审与下一合同设计分别实派 Astra / max。各席使用现有订阅，记本人可见配置及 UNATTESTED，签名按真实实例。

## 第 241 批固定原件

C311、AD240、K240 取主线 286e07656387 的 311 号合同、240 裁定及同轮检查点，精确路径见文头。三件全读，AD240 内 I240 位于零起字节 3777、外 L85–912，含内 L1–828，单次嵌入。241 的 I241 整件为 90988 字节、826 行，含尾 SHA-256 短值 48100fbcfb90，末签 L826 摘要 25544a03d0f5。同轮发表后从实际 AD241 定位这 90988 字节，计算字节偏移、外/内行对应与末签，核唯一。其源签 MYOS2-LEAD-002-CODEX-REVIEW-241／01a2b5fa-316f-70d1-8cc0-061cea8dc10a／gpt-6.2-astra / max，上海 13:53:39.967838。X18 已于 13:54:30.590062 采纳。

241 的技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION，作者及独审 P6 各 13/13/0。作者原冻 133/0/91/224，独审后 133/2/91/226。R241-01、R241-02、D00-241 各自 OPEN，D00-239 先 OPEN 后 CLOSED，D00-240 EMPTY。作者 MYOS2-LEAD-002-CODEX-EXEC-101／01a2b5dd-f094-7cb2-a7c6-f4b6d058f47d／gpt-6.2-sol / max。下表原件取执行 3dbc6507b24f 的 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/。

| 件及文件名 | Blob | 字节/LF/CR/TAB/含尾 SHA | 末签行 |
| --- | --- | --- | --- |
| M MANIFEST.md | bd06d5199693 | 123926/188/0/0/9c16bc669a86 | L188 · 001f5491ea4c |
| T kernel-pcie-power-budget-records.md | d907b0d7f3cf | 135456/149/0/0/5c3be7653fe4 | L149 · aa6d1a083288 |
| A facts-and-boundaries.yaml | 8e2f17e67a05 | 97095/244/0/0/99549a0f8142 | L244 · b8c209670095 |
| B kernel-pcie-power-budget-records-paths.dot | 470e627d9c32 | 127451/264/0/0/e704e6aa89c1 | L264 · 687de823e842 |
| D deferred-findings.yaml | 797d9ad2d5f1 | 1254175/959/0/0/ed67d0c7e51f | L959 · 171eb80954cc |
| E evidence.md | 6c26141e9214 | 178779/278/0/35/7442a3ce3c1a | L278 · 8a91e7f99d1c |

执行提交唯一父 d061f4e639bd，保全 2770 项后增六件至 2776，共 1916882 字节。X18 于 13:26:48 回读，作者 13:28:01 独立回读、13:29:35.719023 停笔。两份回读各有活动及固定 Contents、API Blob，D 件另核两次原字节。G00 的 PR16 为 78/0/1，PR17 为 483/0/30，223 定评、正 822、负 2591。执行 G04 的 PR17 为 484/0/30，issue 分页 100/100/100/100/84/0，224 定评、正 823、负 2590。后继基线取实发三件后的最新双回读。[241 唯一作者交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8112821503)

241 两图各 156/104/52/104，V02/V07/V12 各 39/27/12/27。首签 A 13:06:37.506823，B 13:06:41.195756，另次回读 13:06:44.244566，比较 13:08:38.030849，首登 13:09:41.582692，再 D、T、E、M。FIRST241 原前 20 键与 D241.L937–957 原序同型同值。功率预算门须另授指定构建及同一功能，实得扩展头、选择事务及索引归属、选择/数据/能力三槽实际偏移、宽度、存在性、原值及同次直接使用。两处阻断分签。

## 题材、固定源码和坐标

time 固定 a039d9803ade，直接 master 265f8a5a04cd，历史 master e8e60cd19540。按完整分支身份及提交取固定文本。下表列源文件缩名，前两版相同，末列为历史版。物理行全按原字节，保留 CRLF、TAB 与文件末尾。

| 源 | 路径 | time / 直接 master Blob | 历史 master Blob |
| --- | --- | --- | --- |
| F | mykernel/include/linux/fs/fat32.h | f03f3c0c1ec7 | f03f3c0c1ec7 |
| U | mykernel/include/uapi/linux/msdos_fs.h | bab4f2fcbc97 | bab4f2fcbc97 |
| G | mykernel/include/linux/fs/GPT.h | c06f8c9ab51a | 3e2f1c7c54a5 |
| M | mykernel/fs/fat/myos_fat32.c | 447307aaa4b1 | 6224f1561032 |
| V | mykernel/fs/fat/inode.c | bd107a4e31a2 | bd107a4e31a2 |
| N | mykernel/fs/fat/namei_vfat.c | ab8f748f3b82 | ab8f748f3b82 |
| H | mykernel/include/linux/fs/fat.h | 2e27019fd65d | 2e27019fd65d |

FSInfo 专名集合为 FSI_LeadSig、FSI_StrucSig、FSI_TrailSig、FSI_Free_Count、FSI_Nxt_Free、FAT_FSINFO_SIG1、FAT_FSINFO_SIG2、fsinfo_sector_infat、BPB_FSInfo、fat_fsinfo、IS_FSINFO。固定主线 286e07656387 的 247 份现存 *-contract.md 全文完整词合查零命中。旧 84 号管分配几何，218 批管属性，224 管首簇，230 管目录项游标。本题把提示原值与实际扫描输入对照。三版 mykernel 全树按上述 11 词取并集，物理命中为 18、18、17。两个现行版各 F.L47/66/68/69/70/72/100/103，U.L82–85，V.L507，M.L72/449/455/457/458。历史 F/U/V 同号，M.L71/446/450/452。每版分别登记每个词的命中（同一行可消费多词）、路径、版本、精窗与原文性质。尤其旧 M.L450–452 把一个扇区直接送入保存区，现 M.L453–459 先给临时缓冲，再按结构长度复制。仅可据文本判别。

设字节 8 位，给定小端、u16/u32/u64 宽度 2/4/8 字节，普通 unsigned int 为 32 位。F 的 packed 结构顺排；U 的 __le32 及数组元素宽 4，题设按 4 字节对齐、无额外填充。两视图各 512 字节，逐区间证明 0–3 首签，4–483 保留，484–487 次签，488–491 自由簇提示，492–495 另一提示；F 的 496–507 保留、508–511 尾字，对应 U 的 reserved2[0..2] 与 reserved2[3]。U 只把 0xffffffff 的自由簇计数标作未知。next_cluster 留其原注语，另一结构是 FSI_Nxt_Free。F 尾字、U 的保留末字及两个签名的作用各按原文；题设的签名匹配只比较前两签。

M.L421–459、L499–505 与 N.L297–313、V.L478–515 是不同入口。列明保存的相对扇区、加起点后的参数、传送长度表达式、目标和复制长度。复制字节数不证明传送成功。V.L483–485 是实赋值，H.L80–82 给目的类型；V.L497–514 的零转一、读取、校验、usefree 与提示采用，以及 L556–562 的后续处理均为行注释。追到 M.L65–88 的 FAT 表字、遍历顺序和返回索引，列明两个提示的唯一同句位置及该句性质。两种文件系统类型和源时代不得拼成一次挂载。

## 十二案及双图规则

每行是独立题给的普通值窗口。P/I 为分区起点 u64 与相对扇区 u16；L/S/F/N/T 是 0/484/488/492/508 处的四字节小端切片。表以八位十六进制数值缩写切片，实做时须展开为按地址递增的四字节。比如 01020304 的原字节是 04 03 02 01。A、B 均从展开值开始。J=1 表示题给另一条 V 路径已到三条初始化语句，J=0 表示未到，未知为 —。X、Y 为 M 中题给另一条 FAT 行的相邻两个 u32。所有来源互相独立，空缺保留缺席；地址加法均在 u64 范围内。a=41615252，b=61417272，其他槽值均按十六进制。P/I/J 按十进制。

| 案 | P | I | L | S | F | N | T | J | X | Y |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | — | — | — | — | — | — | — | — | — | — |
| V02 | 2048 | 0 | 00000000 | — | 00000000 | 00000000 | 00000000 | 1 | f0000000 | — |
| V03 | — | 1 | a | — | ffffffff | — | 00000000 | 0 | 00000001 | — |
| V04 | 2048 | 1 | a | b | 00000000 | 00000002 | aa550000 | 1 | 00000001 | 00000000 |
| V05 | 2048 | 1 | a | b | ffffffff | ffffffff | 00000000 | 1 | 00000001 | 00000001 |
| V06 | 4096 | 65535 | a | 00000000 | 00000011 | 00000005 | 12345678 | 0 | 00000000 | 00000000 |
| V07 | 2048 | — | a | b | 00000001 | 00000002 | aa550000 | 1 | 00000001 | — |
| V08 | — | 2 | a | b | 0000000c | 00000005 | 00000000 | 1 | 00000001 | 00000001 |
| V09 | 2048 | 2 | a | b | — | 00000007 | 00000000 | 1 | 00000001 | f0000000 |
| V10 | 2048 | 2 | a | b | 00000001 | — | 00000000 | 0 | — | 00000000 |
| V11 | 2048 | 2 | a | b | 00000007 | 00000009 | — | 1 | 00000000 | 00000001 |
| V12 | 0 | 0 | a | b | 12345678 | 01020304 | deadbeef | 0 | f0000001 | 10000000 |

| 边 | 按序候选及输出 |
| --- | --- |
| E01 | I → rel，零扩展为保存的 u64 相对值，零有效。 |
| E02 | P,rel → addr，给出传送参数的普通 u64 和。 |
| E03 | L → sig1，按给定字节解出 u32。 |
| E04 | S → sig2，独立解出 u32。 |
| E05 | sig1,sig2 → matched，依 U.L84–85 注释中的两项顺序做题给比较。首签缺席则停；首签不等 a 直接产假；相等再消费次签与 b。 |
| E06 | F → rawFree，u32 原值包括全一。 |
| E07 | N → rawNext，u32 原值包括零与全一。 |
| E08 | T → lastWord，保留原 u32 及两视图的字段位置。 |
| E09 | rawFree → hasCount，按源注中未知哨兵判定。全一产假，零产真。 |
| E10 | rawFree,rawNext → hints，两者可得即产二元原值，独立于签名匹配。 |
| E11 | matched,addr,hints,lastWord → record，仅 matched 为真且后三者齐时产 (addr,rawFree,rawNext,lastWord)。这是题设定位记录，一个假匹配不产该记录。 |
| E12 | J → defaults，只在 J=1 时按 V.L483–485 产 (free_clusters,free_clus_valid,prev_free)=(0xffffffff,0,2)。 |
| E13 | X,Y → pairScan，题给 i=1、j=9/10、较早槽低 28 位均非零且已到 j=9。X 低 28 位为零即产索引 137，跳过 Y；否则查 Y，低 28 位为零产 138，均非零产已知枚举 NO_HIT_IN_PAIR。短路所需字缺席则本格缺席。该枚举仅说明两槽结果，函数耗尽全表的返回在 M.L87。 |

A 用按位合成、掩码及顺序守卫。B 用不同命名空间的实际 DOT 有向箭头，按每字节的 256 进位权与除余判低位，按源次序映射自己的端点，直接从题表独立推导。每案逐边保留定义/实箭头、有序候选坐标与类型值、守卫顺序及结论、停点、真正消费坐标、输出坐标/类型/值、缺因及事件数。输入缺席即在该边第一个必需操作数停，短路分支不读取之后的候选。守卫假或缺席时依边定义；产生已知零、假、枚举或元组均为一事件。A/B 双向核物理起点、方向、终点及每个额外操作数，B 将每案属性置于实际箭头内。不要由 A 序列化成 B 或解析后以 A 汇总代算 B。

验收四数为格/有/缺/事件。每图 156/113/43/113，逐案有值数为 0/11/5/13/13/11/9/11/9/8/11/12，E01–13 有值数为 10/8/11/9/10/10/9/10/10/8/3/7/8。固定样本 V02、V03、V12 各图合计 39/28/11/28。核 V02 的相对零和首签短路、V03 全一的已知假与缺次签、V12 的四字节次序及末字归属。FIRST（若有）、D、T、E、M 各自直接重开两图三案 78 格，五签共 390，若复用旧门且无首登则四签 312。作者及独审分别由原普通值复算。

## 十八处取证

下表每个 Q 槽分别对应 T 的有型用途、E 的固定源码逐字 1–5 行、所在完整定义及具体命题。源行 SHA 含原行尾。Q14/15 所证为定义体内那段文字的注释状态；Q17/18 为路径证据。逐槽标明数值、布局或路径，相关边实用点或独立的题设证据。给带固定提交、精确路径、L 锚的可复开源链接。E 写于 T 后，从已署 T 同号键、值、物理行、T 的末签追到实际图格或布局，还原原型、类型、参数及表达式。正文指出源所证的部分和题设补入的前提。各槽在 E 单独标注，其他五件零标签；按出现处独立复核，十八槽均通过才可签 P6 为 18/18/0。

| 槽 | 完整定义 | 原窗 | 含尾 SHA | 命题 |
| --- | --- | --- | --- | --- |
| Q01 | FAT32_FSinfo_s | F.L66–70 | a7648810b61e | 两个签名字和两个提示字 |
| Q02 | FAT32_FSinfo_s | F.L71–73 | 0dd5215e3233 | 尾字及 packed |
| Q03 | fat_boot_fsinfo_s | U.L163–167 | 632a27bc1019 | 两签名与两个 __le32 提示 |
| Q04 | fat_boot_fsinfo_s | U.L168–169 | 72cec19034ce | 末段四个保留字 |
| Q05 | FAT_FSINFO_SIG1 | U.L82 | 8080999ac409 | 首签名常数 |
| Q06 | FAT_FSINFO_SIG2 | U.L83 | 0bbac31048ba | 次签名常数 |
| Q07 | FAT32_BS_s | F.L45–48 | 687e9b60cf4a | 相对槽 I 的宽度和字段身份 |
| Q08 | GPT_PE_s | G.L48 | 690fab8b86dc | 分区起点 P 的宽度 |
| Q09 | read_fat32_superblock | M.L449 | fdda2d38b418 | 保存相对槽 |
| Q10 | read_fat32_superblock | M.L454–458 | 2ad76ff3d06c | 目标位置、传送参数与复制长度 |
| Q11 | FAT_START_ENT | U.L61 | f57651fb0bc7 | 默认前一簇数值 |
| Q12 | fat_fill_super | V.L483–485 | bc2c8d65d9a9 | 三个默认赋值 |
| Q13 | FAT32_find_available_cluster | M.L81–84 | c2a6e8fb6107 | 循环内低 28 位和返回索引 |
| Q14 | fat_fill_super | V.L507–511 | e8dbc82c62fd | 仅注释中拟作签名、选项和提示处理 |
| Q15 | FAT32_find_available_cluster | M.L72 | e273be1097c1 | 两提示同处一条行注释 |
| Q16 | FAT32_SBinfo_s | F.L100–103 | febdf1f02f07 | 保存的相对槽和副本字段 |
| Q17 | vfat_fill_super | N.L299 | 27db136c82e7 | vfat 的填充调用路径 |
| Q18 | FAT32_fs_type | M.L501–503 | f6245b6a45a9 | 另一程序文本的回调槽 |

## 两笔补证和 D00-241

首退原件 RET241_1、RET241_2 分别为 R241-01-first-review.json（25526c1f7cda）与 R241-02-first-review.json（aabd5f005ee0），署名与日期以 I241.L78、98 及原签为准。旧作者比对 COMPARE241 = old-gate-comparison.json（f68734be332c），FIRST241 = U241-first-record.json（5f18bb03f56b），两图回读 graphs-first-readback.json（8fb436c5c751）。在 241 原作者及独审交回包中按上述文件名、签名和摘要直取封存原件。公开成品仅用原件名、署名和短摘要引用本机原笔，对应公开原处见 I241.L76–109、309–398、740–744、826 及下列执行文件。

**R241-01。** 取 222 批首发执行 bff88e261b48 的 kernel-pci-function-coordinates-222/deferred-findings.yaml（Blob 6162a2c185ce）L367 的 /new_technical_gap，四键依原序 scope、authorization_needed、evidence_needed、reopen_when，值短签 fa81af5d090c、3328e7211ae5、05a283a9d98c、dba00495fd07，原行 83d85f2133a7。并列保全当时错句「该门只凭坐标与访问轨迹可满足，当前还须记录标签、数据、能力与消费者。」逐发生点重开 COMPARE241.L10235、FIRST241.L92/L16139、D241.L863/L955、T241.L137，逐点记录实际键、原句与签。写清另授指定构建、活动源/宏/分支、同例 b/d/f 与寄存器号、读取来源与先后、实际表示/前缀参数/字节，另一个具名实例复核。与 D241.L937–957 本人首登的 U241 三槽选择事务和直接消费独立并排，分别说明交集及各自仍缺的原证。作者在 D/T 补签四键全部必要条件及六个发生位置，签署原时点和补证时点。独审重开初发、六处以及两门全条件，逐键判 R241-01。

**R241-02。** 取 RET241_2./affected_ids 的有序 78 个限定 ID，逐一与 I241.L309–398 标 DISTINCT* 的项对齐，同表 12 项 RELATED 保留旧分类。对该表零起第 j 行，取 COMPARE241./results/<ID>、FIRST241./first_comparison/<ID> 和 D241.L(792+j) 的 /technical_gates/<ID>，依三个原件各自的实际物理行、原分类、原序原值原型、overlap 与 difference、具名原签逐笔定位。再按该行初发根和有序比较键取真正旧条件，保留旧错签，逐项补上已消费的具体旧键和原值、旧门要观察的对象/证据、为何与同一 PCI 功能的 0x0004 选择事务不等、何种另授/实物才能重开。共同的新门四要件只写一处，各行须指出有区分力的旧内容与实际差异。例如 OD174.L51–67 的活动头、常量选支与工具链产物，和 L68–82 的 RTC 模式、日历采样与具体调用场景各有不同的缺证。逐行检验去掉 ID、路径、摘要后的理由是否仍能对应这扇门。文件名/键名替换、仅写“证据不同”、抄旧值再套同一句式，均留开放。独审直接核全部 78 组原件和补签，并交代 12 项为何在集合外；本项的对象是 U241 比旧门，另节的 242 候选须重新比较全 91 门。

**D00-241。** I241.L109、744 原签 OPEN，D241.L423/L426 是前一时点的作者空候选。作者仅交两笔具名补证，保留 241 原成员、原语义、原截止时点；独审对 R241-01、R241-02 各给原物、原判据、本次各自结论，再对集合另给成员布尔与判词。两笔均实闭才可签 D00-241 CLOSED；其余按实签 OPEN。D00-242 当批单签，本期尚未发生的退回与技术门均勿预记。各 D00 独立于限定 ID 四数。

## 原账的直接读法

结果根统一为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/。C311 的完整固定路径见文头，D241 在上表固定执行原件。一个固定原物只登记一次版本、完整路径、Blob、字节/LF/CR/TAB/含尾 SHA、原件末签及实际行窗。结构值直接以「源号、JSON Pointer、原物理行、原型、原值或可无损重开的直接指针、值及行短签」定位；记录键序、数组序、缺键/空值和 bool/int。比对与补证须实际读出旧值，在决定处给所用值和具体理由。相同的原窗可共享，每份后签件分别登记同一原物的实际用处。不得把前代 source_ranges/graph_origins 或整棵结果树递归拷入新一代。

| 对象 | 直接进入原物的办法 | 必核范围 |
| --- | --- | --- |
| 独审逐笔签词 | 在已发 AD241 内以 I241 的整件身份及唯一偏移定位。限定 ID 按原序第 j=1..226 行，内 L516+j，最后 L742；末签 L826。内 L517–739 各追 I240.L553–775、AD240 外 L637–859、D241.L432–654。内 L740 追 FIRST241，L741/742 各追本人的首退原笔。 | 对全 226 条逐字六列/行尾、行短签、两代签词、上下级坐标逐笔建账。历史 223 行加 1 技术和 2 文档。上期冻结原态与独审后态各列。 |
| 68 份初发 D 与原签 | C311.L201–267 直接给 174–240 每份结果目录、执行提交、Blob、摘要；文件均为 deferred-findings.yaml。新增 D241 取上表固定原件。D241.L656–722 可查旧签键，L724–790 可查旧物。各需到初发文件本身核原历史字段及头尾。 | 共 450 个早期历史字段、130 个明确头字段、97 个尾签字段。D241 签头按 L9–19 的当代十键，尾签八项在 L959。没有的字段保留当时状态。 |
| 91 个技术根 | 旧 90 根由 C311.L273–362 提供每一限定 ID 的原件别名、真实根键、物理窗/摘要、有序比较键和摘要。结合 C311.L201–267 或 D241 的 source_versions 直接取初发。第 91 根 D241.L937–957 的 /new_technical_gap，首二十键同 FIRST241，五比较键为 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 | 1208 个直属键值，790 字符串、77 映射、213 布尔、97 数组、31 整数，314 原序判据。每一根和直属值逐项保真，独审回到初发，不把前代摘要当取证。U241 明确两个阻断及重开条件。 |
| 分期冻结与采纳 | D241.L883–908 的当期冻结序列；216–240 的原审表与末签在 C311.L370–394 或 I241.L408–432 逐批给出，AD/I 各别名从 D241./source_versions/<alias> 的 path、version、embedded_in/outer_lines 直取原稿；241 增 I241.L517–742、744、826。 | 216–241 共 26 批的作者原冻与审后四数、实际签行及末签逐项对读；保留 AD217.L189 首 G00 早于末段及 AD218.L214 实读完成后 G00 的原事实。 |
| 40 组历史原图 | C311.L400–437 直接列 223–240 的 A/B 和 224 补 223 两组的执行提交、相对路径及图窗；I241.L438–475 可对旧索引。新增 A241.L75–243、B241.L81–262、两图固定样本 L59、末签各 L244/L264。 | 共 4894 格、1392 样本格。逐组原格、箭头、方向、候选与实际消费、输出/事件、全量/分案/分边/原样本四数及首次修正都要重开。 |
| 历次签后重取 | C311.L439、I241.L479–483 及 D241.L909–913 的 /retained_historical_graphs/prior_consumers 可直达 236–240 的 FIRST/D/T/E/M。241 各自从 FIRST241./graph_origins、D241.L956、T241.L47、E241.L90、M241.L132 指到 A/B 的 V02/V07/V12 真格。 | 236–241 各有五份后签消费记录，逐批 420/390/360/360/360/390，共 2280 个消费格；直接核各签时原图、样本、原签、实际值和用处。 |
| 保留原退、原补和原闭 | D241.L915–933、I241.L489–509 的每一签列与末签，以及 D241.L935–936、I240.L74–80、773–777。 | 保全 R231-01，R232-01 的 27/27/16/30、R232-02，R233-01 的 1518=1484+34 且补窗 28，R234-01 的五签，R236-01，R237-01 旧 45 次/12 文件版本/42 列/35 欠精窗/9 欠版本、16 引文及 R237-02 的 C307 空 L320/正 L321 与 D236.L441–461，R239-01 两图提前列号、88 原门/299 判据与首二十键、R239-02 十九槽旧 E/T 与新补证。原笔及各 D00 逐笔核原签，含 D00-235/238/240 的空集合与 239 的先开后闭。 |

观察授权行　若需把一个 FSInfo 提示归属真实分配决策，须由 Owner 另授指定构建与同一普通卷/挂载实例的观察，固定实际采用的超级块及扫描代码路径、分区起点与 BPB 相对槽、当次复制或初始化的来源/范围/顺序、相同字节的实布置与提示原值，以及同次分配消费者实际取用的 FAT 项、顺序和结果。另由具名实例核原值与消费者的对应。题给普通数值只支持本文规定的模型。

比较实施行　将观察授权行与上述 91 个初发根逐一比较 314 个有序判据及各自的实物对象、授权、待补原证、两个阻断、重开条件。每行保存具体旧键原值以及由该原值推出的交集和实质差异，分类为等价、相关或独立。特别回原物辨明 187 的别名校验、207 的统计、215 的块容量、218 的模式属性、224 的首簇、230 的目录项与 241 的选择事务。比较 242 的直接卷/消费者要求时，辨别哪些旧证据能用、哪些仍不够。模板换名、按批号猜内容或用一个总分类覆盖多个 ID 均退回。

首次登记行　作者先签完未出现任何本期拟新增限定编号的 A、B 全件，另次重开两图全字节、原签、全格和三案样本后，完成上述 91 门逐笔有型比较并具名留原。等价则复用已有门，新门零；确有独立缺口时仅由实际发现者在本人原处首登至多一项，原时记录身份、UUID、配置、时间、原键值、两项阻断、重开条件、比较结果及两图 78 样本。FIRST 的授权、比较、首登和 Owner 引据须各指上述相应的唯一实际物理行，并核行短签。D→T→E→M 保留首笔原序、原型、原值与签名。242 作者冻结应为 133/2/91/226 或 133/2/92/227；后续独审判定文档与新集合，再按实际结果重计。

## 六件、复查与发表

约定唯一结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/。今后真实派工、实读并完成首次 G00 后一次交以下六件。每件分别写完整任务号、主题号、文种、证据类别、作者与原生任务号、实际模型/档位、UNATTESTED、上海署时、固定基线、状态、未结、该件实际 inputs_read、source_versions、source_ranges。每个具体使用处索引到准确物理窗口和有型键。A/B 初签后的接收、比较、首登各自留原笔。各件中宣称重开须能定位个人真实原生返回。

| 文件 | 该件的责任 |
| --- | --- |
| facts-and-boundaries.yaml | A 首签，包括题给输入、13 条有向定义、156 格及全部分计。 |
| kernel-fat32-fsinfo-views-paths.dot | B 独立原签，读原始小端字节并按位权求值。十三条真实箭头、156 个案属性和分计均可从 DOT 原文本提取。 |
| deferred-findings.yaml | D 具名补正两笔，保全 226 行六列原签、各初发原物、91 门逐笔比较、历史图与闭项签证。逐项保留原签与本批签词。记旧集合、本期状态和真实新增或复用。 |
| kernel-fat32-fsinfo-views.md | T 说明两种结构的坐标、两条构建文本的差异、十二案输入输出及十八个用途键。列两笔补证、逐门原证定位、限证和未结。T 先于 E 签，不预引 E。 |
| evidence.md | E 实取已签 T 与 A/B，逐槽复核十八处原定义和用途、分类、精窗、行尾、类型与值、源链接、T 的逐槽行签及末签；核本件 inputs_read/source_versions/source_ranges 确含实收 T。 |
| MANIFEST.md | M 最后重开其余五份完整字节/Blob/五数、各自签时与末签、两图三案、原笔、P6、自检、原冻及真实 G00 和本人签前原生 P13。实际发表/G04 另待发生后签。 |

作者、独审、设计按项目 16 项现行规范、MA 1.1-r10.359 共用全文与配套、Mne 接收局部共 28 项，各本人逐段保留完整原生返回、另次确认含末段。各本人分段亲读本批真实发表的 C312、AD241（含 I241 全文）及 K241。压缩/恢复首操作只读核个人进度、最后完整返回、实际断点及最新后决，单独返回后另次续办。实际分配前核后决、在途、占锁与旧作者停笔。

G00 仅实派作者本人在以上完成后首次取得。逐一核 refs/remotes/origin/time、refs/remotes/origin/master、refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/claude/dazzling-cori-q0dnyt 及各自提交对象，目标目录六件 absent、3dbc6507b24f 为唯一执行预期父、2776 项旧树，含真实后继同发的三件与其 G04。PR16/17 各取两份正文、issue 评论、行评、评审，无 since 翻至空页；定评四字段 id/body/created_at/updated_at、正文 UTF-16 长度及指纹、实际唯一正项和缺席负项逐项复核。历史 241 TASK_RELEASE、FIVE_BATCH_HOLD、FORMAL_DELIVERY 均循原发表证据核，不参与本轮新增标记。后继作者尚无唯一交付。

G01 从原件取三条启动原句。conventions.md L6（265f8a5a04cd，行短签 35a326e1d050），tasks/00-gpt-task-protocol-v2.md L22（286e07656387，face5cd8d85d），lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74（同提交，5b7332ae86e9），路径均从 agent-workspace/ 起算。列出精确原句与来源。核 mykernel/scripts/options_flags.cmake 的 time/直接 master 全件 2658/84/0/87/67d64e8ae02f，末行无 LF，L57–70 为 CMAKE_C_FLAGS 文脉、赋值 L58。该件现 L41 与历史 L40（Blob 6019436417ad/69f129d529fe，行短签 cbbe2a0a6613/c507a180ec1d）；mykernel/debug/panic.c 的现/旧 L79（Blob 2e9d5b195559/a66882bf491d，行短签 fbc05cdd7f27/274d8814828a）。两条当前分支分别对历史原行重核出现数 1/1/0/0。另逐版交代本题 11 词及不同的 M/G 原字节，代码文本与真实选编分别签。

G02 按两图、另次双图回读、实比原门、按需首登、D、T、E、M 的顺序取证。G03 从六份最终文件独立重建并查所有汇总，按每边每案、每个补证及每份签后消费记录核对。P1 私径/凭据/长哈希逐件自检；P2 原定义 1–5 行，P3/P4 固定源/分支/配置文脉，P5 列外部技术断言数，P6 核 M/T/A/B/D/E=0/0/0/0/0/18；P7 限证及原门，P8 签账，P9 选核 1/2/3/4/5/7/8/9/11/13，6、10、12 分别核外部断言、固定源码差分和普通新增。适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。M 按原字段列 read_channel、branch_canary_quotes、startup_selfcheck_quote、symbols_referenced 及 self_check.verified_claims/quotes_reconfirmed/downgraded_to_inferred。P10 核有无代码或脚本交付，P11 如用第一波仅取结构/名称，P12 以六件及规定窗为界；遇缺原料在覆盖表和 open_questions 记实。P13 的 produced_by 按界面原样署名，另取本人签前原生计量、模型窗口和最高单次输入。选核、作者自检与独审各用本人证据。完整本地 P9、项目及其脚本、预处理/编译/链接、Graphviz、实机/VM、真实设备或文件系统 I/O、安全测试、密码分析均 NOT_RUN。阶段 2 只用固定文本和普通值。

主线唯一发表按 expected-head、force=false、单父快进，保全旧树路径/模式/类型/Blob，只增加六件普通文件。发表者与作者分别按固定提交、活动/固定 Contents 和 API Blob 重取六份冻结字节，大件另取原始字节。PR17 唯一作者标记；每次写后不明先查原笔，仅在确未落盘时按 Retry-After 或 63 号 10/20/40 秒重试，保留冲突和实际回读。主线、作者各取真实 G04，作者具名停笔后才派独审。独审从普通值和固定源独立复算、逐个重开全部历史签笔和两项补证，以具名原稿分别签技术裁定、正式判词和各集合。其裁定、检查点和下一合同同轮实际发表回读后计数。

## 设计者实读与签署

本席签的是 242 后继设计。实读材料 28 项/13 段，含工作令 L1–610 和 MA 正式共用全文至 FULL-RULES.md L572。读账 c05b1135b023，各段另次确认，完整末段原生 91，完成确认 96。下表为固定原件各段的本席完整原生返回，每个范围可据源短签重新逐字命中。241 六件均取固定执行原物，配对作者原稿、双方活动/固定/API 数据、首退/首登原件、交回及停笔。

| 本人原窗 | 含尾 SHA | 原生序号 | UTC / 原生行 SHA |
| --- | --- | --- | --- |
| C311.L1–268 | bbc457f9f2cd | 130 | 2026-12-27T05:56:42.923Z · d03f0a736a7c |
| C311.L269–446 | a74cc42a9f75 | 135 | 2026-12-27T05:56:45.777Z · 96c1aa78b384 |
| C311.L447–556 | 729b323b6029 | 140 | 2026-12-27T05:56:48.856Z · 2a22cce3eb72 |
| AD240.L1–304 | af550a0ccecc | 145 | 2026-12-27T05:56:52.287Z · cf043c34256d |
| AD240.L305–515 | 3b23d9625de4 | 150 | 2026-12-27T05:56:55.825Z · 7001ee6f75cc |
| AD240.L516–734 | 94bc518d7dcc | 155 | 2026-12-27T05:56:58.728Z · 77173f89295b |
| AD240.L735–912 | 95d8909217e8 | 160 | 2026-12-27T05:57:02.664Z · d735ab6f44d3 |
| K240.L1–191 | eb58ce7594e5 | 165 | 2026-12-27T05:57:05.666Z · 3f73a146baa0 |
| I241.L1–310 | a3d69452df2f | 191 | 2026-12-27T05:59:12.617Z · 42a0e0b6ad79 |
| I241.L311–531 | 7d1db0400a94 | 196 | 2026-12-27T05:59:18.515Z · aafcb6907890 |
| I241.L532–718 | 80d430861d95 | 201 | 2026-12-27T05:59:21.198Z · 7048beabf986 |
| I241.L719–826 | c72f770d7529 | 206 | 2026-12-27T05:59:23.977Z · 4cc55ded04d9 |

| 读项 | 版本 | 物理窗 | 文件 SHA | 个人原生序号 |
| --- | --- | --- | --- | --- |
| 01 00-work-order.md | 286e07656387 | L1–610 | 199d80aca4e3 | 31/36/41 |
| 02 README.md | 286e07656387 | L1–52 | 3eacc59b473a | 41/46 |
| 03 conventions.md | 286e07656387 | L1–63 | 78cf52c177ed | 46 |
| 04 00-gpt-task-protocol-v2.md | 286e07656387 | L1–117 | 3a38f239f4a8 | 46 |
| 05 18-deferred-findings-and-resume.md | 286e07656387 | L1–108 | 87611ad53e68 | 46 |
| 06 24-chatgpt-specialist-conversation-separation.md | 286e07656387 | L1–41 | 9fbdaf9a174b | 46/51 |
| 07 28-review-and-next-batch-same-turn.md | 286e07656387 | L1–45 | 3c4665950f27 | 51 |
| 08 63-github-write-retry-and-readback.md | 286e07656387 | L1–79 | a60f26834a71 | 51 |
| 09 79-work-package-sizing-and-pro-review.md | 286e07656387 | L1–68 | 4170527390d2 | 51 |
| 10 110-owner-communication-and-delivery-continuity.md | 286e07656387 | L1–58 | e2f8e1ad062d | 51 |
| 11 124-model-routing-and-pro-message-budget.md | 286e07656387 | L1–65 | 256e51a561a5 | 51 |
| 12 193-mainline-context-thresholds-and-model-availability.md | 286e07656387 | L1–68 | 94610f2cbccc | 51/56 |
| 13 194-owner-continuity-and-copyable-return.md | 286e07656387 | L1–140 | b48ecd092860 | 56 |
| 14 198-repository-first-compact-relay.md | 286e07656387 | L1–59 | 078c013e797e | 56 |
| 15 210-mainline-c11-recovery-and-context-thresholds.md | 286e07656387 | L1–67 | 15df133f06ce | 56/61 |
| 16 223-mainline-c12-recovery-and-context-thresholds.md | 286e07656387 | L1–122 | 5663f6a293fe | 61 |
| 17 49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | L1–17 | 747381e11a89 | 61 |
| 18 04-pack.md | 590e4eb16508 | L1–35 | d93ef66c34dc | 61/66 |
| 19 05-distribution.md | 590e4eb16508 | L1–33 | 2895ff5b585b | 66 |
| 20 MA current/behavior-guidance-entry.md | b234c6c91a2e | L1–49 | b6f90a7ded46 | 66 |
| 21 model-registry.md | b234c6c91a2e | L1–94 | d028276fd654 | 66/71 |
| 22 Mne/README.md | 273f02080353 | L1–44 | 6470d9888f7e | 71 |
| 23 receive-mnemosyne-handoff.md | 273f02080353 | L1–86 | 27c9c8ae49f3 | 71 |
| 24 Mne/human-approved-spec.md | 273f02080353 | L186–205 | 6565dda20b88 | 71 |
| 25 Mne/project-research-display-name-registry-v0.1.md | 273f02080353 | L445–595 | 44623fc0b5cd | 71/76 |
| 26 07-review-kit.tar.gz!README.md | 590e4eb16508 | L1–19 | 2022395d8ee4 | 76 |
| 27 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | L1–94 | 8a04c2610fe0 | 76 |
| 28 07-review-kit.tar.gz!FULL-RULES.md | 590e4eb16508 | L1–572 | c875594cc212 | 76/81/86/91 |

实际签前 P13 原生 439（UTC 2026-12-27T06:12:32.360Z，原生行 1b50e72e0e7e），累计 7713642/7317306/0/40435/9698/7754077，最近 189663/181863/0/898/773/190561，最高单次输入 241912，窗口 258400。累计和最近六数顺序为输入、缓存输入、缓存写入、输出、推理输出、总数。本席无 Git 或远端写入，第 242 批执行尚未开始。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-242　01a2b610-de29-7112-9d4d-b30a007fbea0　gpt-6.2-astra / max　UNATTESTED　2026-12-27T14:12:52.595130+08:00（上海）。
