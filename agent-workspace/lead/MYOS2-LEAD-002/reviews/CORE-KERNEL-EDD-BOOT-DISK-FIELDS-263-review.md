---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X19
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X19（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / max
backend_attestation: UNATTESTED
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/333-kernel-edd-boot-disk-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/kernel-edd-boot-disk-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/kernel-edd-boot-disk-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/evidence.md
open_questions:
- 四个原开放项及九个新项逐项按独审原稿补证。
- 真实 EDD 记录、签名和盘/路径采用待 U263-01 要求的授权及同次证物。
followup_id: CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263
role_instances:
  coordinator:
    task_id: 01a2c207-c44a-7520-aa66-b4001b613d0c
    canonical: MYOS2-A-X19
    client_model: gpt-6.3-astra
    client_effort: max
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2cf2b-4240-7c53-8da5-3e7f837510e1
    canonical: MYOS2-LEAD-002-CODEX-EXEC-123
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2cf48-d8c6-7bf3-b4c0-376b111987be
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-263
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2cf5d-c0c9-7220-8bea-5c7f94f95de3
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-264
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-123
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-263
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-264
published_by: MYOS2-A-X19
reviewed_exec_short12: 0d1e9e578631
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 21/21/0
independent_recheck_P6: 21/21/0
independent_report_sha256_short12: 62d5cbd61ced
designed_contract_sha256_short12: 999920e502be
D00:
- R255-02
- R258-03
- R262-03
- R262-07
- R263-01
- R263-02
- R263-03
- R263-04
- R263-05
- R263-06
- R263-07
- R263-08
- R263-09
closed_items:
- R261-03
- R262-01
- R262-02
- R262-04
- R262-05
- R262-06
- R262-08
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第263批独立技术裁定与主线采纳

263 限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。独立重算 468 格及 86 个指定原样，P6 21/21/0。七个原文书项闭合，R255-02、R258-03、R262-03、R262-07 续开，R263-01 至 R263-09 首退。裁后 173/13/113/299，MyOS2:263:U263-01 继续待证。

MYOS2-A-X19 核同 333 号合同、执行提交 0d1e9e578631 六件、作者本人 G04 停笔及独审署名，采纳具名独审原判。限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。关闭 R261-03、R262-01、R262-02、R262-04 至 R262-06 及 R262-08，R255-02、R258-03、R262-03 和 R262-07 继续开放。新列 R263-01 至 R263-09，共 13 项交下一批补证。独审按实际冻结件核对作者事后勘误。期末 173 已闭、13 开放、113 技术待证，项目运行与完整本机 P9 未做。

MYOS2-LEAD-002-CODEX-EXEC-123 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8272020268)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-263 提交。MYOS2-A-X19 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-264 提交[后继合同](../334-kernel-statx-metadata-views-contract.md)。

以下为独审原件，SHA-256 短12 为 `62d5cbd61ced`。

# 第 263 批独立审查 · x86 启动参数中的 EDD 磁盘记录

**限定技术 PASS_BOUNDED_SOURCE_MODEL。正式 RETURN_DOCUMENTATION。** 第 262 批采纳后为 166 闭、11 开、112 技术待证、289 总。第 263 批作者冻结为 166/11/113/290。本席关闭七个原文书项、保留四个、首次登记九个，裁后为 **173/13/113/299**。P6 为 **21/21/0**。

具名 MYOS2-LEAD-002-CODEX-REVIEW-263，本人原生实例 01a2cf48-d8c6-7bf3-b4c0-376b111987be，原生轮 01a2cf48-e14e-79a3-8f69-b90a4252d151。第 31 条配置 gpt-6.2-astra / max，后台 UNATTESTED。X19 的实际派单与同一实例相符。批题 `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263`，主线 MYOS2-LEAD-002，跟进 MYOS2-LEAD-002-CORE-CHECK-01。时间采用上海时区，原生日志定位使用 UTC。

## 派单、原件与完整实读

作者 MYOS2-LEAD-002-CODEX-EXEC-123，实例 01a2cf2b-4240-7c53-8da5-3e7f837510e1。单父 0d1e9e578631 ← 9c2161d386f5。PR17 评论 8272020268。作者 G04 于 2027-01-01T11:25:30+08:00 为 PASS，个人回读 781/782/2027-01-01T03:25:35.927Z/9a715094fd5c，2027-01-01T11:25:56.150592+08:00 停笔。G04 证物 e9d5f49778f1，停笔件 f854d1534c87。本席从该已发提交重取以下六件，共 4,305,633 字节。此处五数依次为字节、LF、CR、TAB、含尾 SHA-256 短 12。

| 短名与文件 | Git Blob | 整件五数 |
| --- | --- | --- |
| M · MANIFEST.md | 6f2089bee1ec | 59939/99/0/0/1d3401370b06 |
| T · kernel-edd-boot-disk-fields.md | 3a018bd7cd0d | 52743/115/0/0/d669bedc6f74 |
| A · facts-and-boundaries.yaml | a3f2f1a67d67 | 503298/283/0/0/dcfaa7d94f15 |
| B · kernel-edd-boot-disk-fields-paths.dot | 098ba80e4235 | 824395/1992/0/0/79e099a2c0a2 |
| D · deferred-findings.yaml | 215ebbc6949e | 2612056/833/0/0/0c2c09cad4e4 |
| E · evidence.md | 032c8949cf11 | 253202/610/0/17/22d2c751e915 |

本人的 28 项规约按 13 段实读、逐段核末行。第 1–13 段原生序号为 41, 48, 53, 58, 63, 68, 73, 78, 83, 88, 93, 98, 103。末段到第 28 项第 572 行，读账字节签 b9352519feb4。规约覆盖 16 项项目规范、工作令 L1–610、共用材料与本席规程。随后完整取回 6418f5aa35f7 同发三件。

| 原件 | 完整返回行段 | 原生序/物理行/UTC/原行含尾签 |
| --- | --- | --- |
| C | 1–282 | 140/141/2027-01-01T03:28:02.863Z/a9aa82b120d3 |
| C | 283–422 | 145/146/2027-01-01T03:28:04.969Z/198a3486509a |
| C | 423–447 | 150/151/2027-01-01T03:28:06.933Z/692e92067007 |
| I | 1–245 | 155/156/2027-01-01T03:28:08.897Z/90542a69b63e |
| I | 246–589 | 160/161/2027-01-01T03:28:10.925Z/a8ee12343bbb |
| I | 590–1018 | 165/166/2027-01-01T03:28:12.925Z/60d5354d96d9 |
| I | 1019–1109 | 170/171/2027-01-01T03:28:14.911Z/4a17f8248dea |
| K | 1–256 | 175/176/2027-01-01T03:28:17.275Z/e5d4ca7640e7 |

C 为 333 合同，58096/447/0/0/3db251d6fc04。I 为 262 正式裁定外件，95615/1109/0/0/3e571abfdb73。其内稿在外件 L101–1109，[4432,95615)，91183/1009/0/0/9296b0040b62。K 为 262 检查点，16738/256/0/0/b6d46018dd4c。本文 AD 指正式裁定外件，I 指其具名内稿。

## 固定声明、探针与逐字 P6

固定源码 H 为 mykernel/include/uapi/linux/edd.h，P 为 mykernel/arch/x86_64/include/uapi/asm/bootparam.h，U 为 mykernel/include/uapi/asm-generic/int-ll64.h。H.L173–181 的前缀按声明宽 8 字节，H.L72–171 的参数段宽 74 字节，每条记录 82 字节。P.L143–144、163–167 给出两列计数和独立数组。P.L36 是注释，L37 才是本段的包含。U.L20–35 的别名与 C333.L93 给定的宽度、小端和 packed 约定分别取证。CF、PN 依次是 mykernel/scripts/options_flags.cmake、mykernel/debug/panic.c。

| 完整 ref | 固定提交 | H / P / U Blob | CF 及 PN 直接探针 |
| --- | --- | --- | --- |
| refs/remotes/origin/time | a039d9803ade | 68e60602eec6 / f820532760e9 / 14802a5ae5f4 | CF41 cbbe2a0a6613，PN79 fbc05cdd7f27 |
| refs/remotes/origin/master | 265f8a5a04cd | 68e60602eec6 / f820532760e9 / 14802a5ae5f4 | CF41 cbbe2a0a6613，PN79 fbc05cdd7f27 |
| refs/heads/master | e8e60cd19540 | H、P 指定路径无树项，U 14802a5ae5f4 | CF40 c507a180ec1d、41 194af5c04f16，PN79 274d8814828a |

CF 的前两版取 kernel / fno-pie，历史版的配置在 L40–41；PN 前两版取 smp_processor_id()，历史版取 raw_smp_processor_id()。逐槽比较最终 E 的原文、定义内的 1–5 行、固定路径及符号、命题与消费项。

| 槽 | H 定义符号 | H 原行 | 最终 E 原行 | 同字节五数 |
| --- | --- | --- | --- | --- |
| Q01 | EDDNR | 36/37 | 343/344 | 118/2/0/6/9af668c9a485 |
| Q02 | EDDBUF | 38/38 | 354/354 | 68/1/0/3/46a15138717d |
| Q03 | EDDMAXNR | 39/39 | 364/364 | 73/1/0/2/5bfe6898b6dd |
| Q04 | EDDEXTSIZE | 40/40 | 374/374 | 73/1/0/2/8bfc61f4a0d6 |
| Q05 | EDDPARMSIZE | 41/41 | 384/384 | 23/1/0/0/93485ae669ae |
| Q06 | EDD_MBR_SIG_OFFSET | 50/50 | 394/394 | 71/1/0/0/d7a9c480a9f2 |
| Q07 | EDD_MBR_SIG_BUF | 51/51 | 404/404 | 60/1/0/0/4f4c2db48a0f |
| Q08 | EDD_MBR_SIG_MAX | 52/52 | 414/414 | 74/1/0/0/4a81297de810 |
| Q09 | EDD_MBR_SIG_NR_BUF | 53/54 | 424/425 | 140/2/0/4/305fcaa8faca |
| Q10 | EDD_EXT_FIXED_DISK_ACCESS | 58/58 | 435/435 | 53/1/0/0/e5519b21e128 |
| Q11 | EDD_EXT_DEVICE_LOCKING_AND_EJECTING | 59/59 | 445/445 | 53/1/0/0/1e37dd6e9b33 |
| Q12 | EDD_EXT_ENHANCED_DISK_DRIVE_SUPPORT | 60/60 | 455/455 | 53/1/0/0/4a45f699286a |
| Q13 | EDD_EXT_64BIT_EXTENSIONS | 61/61 | 465/465 | 53/1/0/0/039d8ff7483e |
| Q14 | EDD_INFO_DMA_BOUNDARY_ERROR_TRANSPARENT | 63/63 | 475/475 | 57/1/0/0/dd5ff34f2be0 |
| Q15 | EDD_INFO_GEOMETRY_VALID | 64/64 | 485/485 | 56/1/0/0/d657e08a4549 |
| Q16 | EDD_INFO_REMOVABLE | 65/65 | 495/495 | 56/1/0/0/1fe43c3dfbc6 |
| Q17 | EDD_INFO_WRITE_VERIFY | 66/66 | 505/505 | 56/1/0/0/35da0e56161a |
| Q18 | EDD_INFO_MEDIA_CHANGE_NOTIFICATION | 67/67 | 515/515 | 56/1/0/0/dcb7d68f9960 |
| Q19 | EDD_INFO_LOCKABLE | 68/68 | 525/525 | 56/1/0/0/9dee0785edf8 |
| Q20 | EDD_INFO_NO_MEDIA_PRESENT | 69/69 | 535/535 | 56/1/0/0/0a3386c9be63 |
| Q21 | EDD_INFO_USE_INT13_FN50 | 70/70 | 545/545 | 56/1/0/0/df88c4026e99 |

21 个正式定义共 1361 字节、23 LF、0 CR、17 TAB。实查 P6 21/21/0。普通结构、探针和历史引文另计。

## 20 案和 468 个格的独立复算

本席先按 C333.L115–126、136–150、154–182 给每案建底表、覆盖和删窗。A 从命名标量及本侧已算格执行左至右访问，B 从实际存在的各字节按递增地址和 256 的位权重组。两侧分别从固定成品恢复候选、守卫、实访、取得、未访、上游、主边和辅助边。D 为直接缺，P 为已访问的上游缺，G 为守卫拒绝。每个有型结果发一个事件。脚本只读提交内的文本和数据，未解释 DOT。全部有向实访边 A 454 条、B 695 条。A 的箭头从供给者到消费格，B 的箭头从消费格指向需求。

Z 的记录上限 6、签名上限 16。z+0xD00+0x52i 与 z+0x290+4j 各自终止于 z+0xEEC、z+0x2D0。载荷进入/完整 R 为 15/14，M 为 36/35。F03 的数学乘积为 0x10000000000000002。F05 虽取到 n=0，仍须访问缺值的 f6。T03 的 PCIX 选择 pci，SCSI lun 的 8 字节取 r+[0x42,0x4A)。T06 的 t6 只传播 t4 缺 pci.slot，t5 的独立缺 lun 保留在自身格。

| 案 | 单侧格/有/D/P/G/事件 | T A行 | T B行 | A 原格区间 | B 原格区间 | E 配对行 |
| --- | --- | --- | --- | --- | --- | --- |
| Z01 | 24/18/0/0/6/18 | 62 | 89 | 49–72 | 1062–1168 | 40–63 |
| Z02 | 24/8/0/0/16/8 | 63 | 90 | 73–96 | 1174–1232 | 67–90 |
| Z03 | 24/5/2/0/17/5 | 64 | 91 | 97–120 | 1234–1292 | 94–117 |
| Z04 | 24/24/0/0/0/24 | 65 | 92 | 121–144 | 1294–1412 | 121–144 |
| Z05 | 24/2/1/6/15/2 | 66 | 93 | 145–168 | 1418–1468 | 148–171 |
| Z06 | 24/2/1/16/5/2 | 67 | 94 | 169–192 | 1470–1518 | 175–198 |
| F01 | 7/7/0/0/0/7 | 68 | 95 | 193–199 | 1520–1557 | 202–208 |
| F02 | 7/6/0/0/1/6 | 69 | 96 | 200–206 | 1560–1585 | 212–218 |
| F03 | 7/6/1/0/0/6 | 70 | 97 | 207–213 | 1588–1618 | 222–228 |
| F04 | 7/3/2/2/0/3 | 71 | 98 | 214–220 | 1621–1638 | 232–238 |
| F05 | 7/3/3/1/0/3 | 72 | 99 | 221–227 | 1640–1674 | 242–248 |
| F06 | 7/7/0/0/0/7 | 73 | 100 | 228–234 | 1677–1714 | 252–258 |
| T01 | 6/6/0/0/0/6 | 74 | 101 | 235–240 | 1717–1750 | 262–267 |
| T02 | 6/6/0/0/0/6 | 75 | 102 | 241–246 | 1753–1785 | 271–276 |
| T03 | 6/6/0/0/0/6 | 76 | 103 | 247–252 | 1788–1830 | 280–285 |
| T04 | 6/4/0/1/1/4 | 77 | 104 | 253–258 | 1833–1865 | 289–294 |
| T05 | 6/4/0/1/1/4 | 78 | 105 | 259–264 | 1867–1899 | 298–303 |
| T06 | 6/3/2/1/0/3 | 79 | 106 | 265–270 | 1902–1935 | 307–312 |
| T07 | 6/2/2/2/0/2 | 80 | 107 | 271–276 | 1937–1959 | 316–321 |
| T08 | 6/3/1/2/0/3 | 81 | 108 | 277–282 | 1961–1988 | 325–330 |

两侧各 234/125/109/125，每侧 D/P/G 为 15/32/62。Z03、F02、T03、T06 每侧 43/20/23/20，D/P/G 为 4/1/18。两表分别与 234 条 E.PAIR 的物理案键、两图及 T 原行核回。下表每行对应两侧独立读取的同一格；原行含尾签配合上方对象表即可复开。数值使用十六进制展示，布尔、标签、视图名和元组顺序独立保留。

| 案格 | A 原行/签 | B 原行/签 | 类型 | 本席复算投影 | 空格两侧物理根 | A访/B访/各侧事件 | E行 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Z01.cR | L49/02b6ae1a87d4 | L1062/a66e0bee376a | tuple<u8,u8,bool> | ["0x0","0x0",false] | — | 1/1/1 | 40 |
| Z01.cM | L50/ac04dd76a86f | L1064/80061fbc6566 | tuple<u8,u8,bool> | ["0x10","0x10",false] | — | 1/1/1 | 41 |
| Z01.R[0] | L51/29576a974ee7 | L1066/46da2777e039 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z01.R[0].guard / Z01_R_0.guard | 1/1/0 | 42 |
| Z01.R[1] | L52/a9ff17d5d8cb | L1068/ac5c39c7604c | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z01.R[1].guard / Z01_R_1.guard | 1/1/0 | 43 |
| Z01.R[2] | L53/c06b488b6dd8 | L1070/fba37bba5432 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z01.R[2].guard / Z01_R_2.guard | 1/1/0 | 44 |
| Z01.R[3] | L54/272afcb46776 | L1072/2654720139f1 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z01.R[3].guard / Z01_R_3.guard | 1/1/0 | 45 |
| Z01.R[4] | L55/10f4ec2dfd0d | L1074/2ee589e1456c | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z01.R[4].guard / Z01_R_4.guard | 1/1/0 | 46 |
| Z01.R[5] | L56/3ef902eecf6d | L1076/98d60c5bc6e5 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z01.R[5].guard / Z01_R_5.guard | 1/1/0 | 47 |
| Z01.M[0] | L57/1d69e56fa002 | L1078/cef928a183e7 | u32 | "0x0" | — | 2/5/1 | 48 |
| Z01.M[1] | L58/cd76e53aa5eb | L1084/cb2d9b2fe715 | u32 | "0xA1B2C301" | — | 2/5/1 | 49 |
| Z01.M[2] | L59/5828f45dde58 | L1090/2138c19b77e8 | u32 | "0xA1B2C302" | — | 2/5/1 | 50 |
| Z01.M[3] | L60/8c06fd7d4e71 | L1096/0cae0411e8db | u32 | "0xA1B2C303" | — | 2/5/1 | 51 |
| Z01.M[4] | L61/829cfef5dbb7 | L1102/a7d2025ff1f2 | u32 | "0xA1B2C304" | — | 2/5/1 | 52 |
| Z01.M[5] | L62/2bcd599a8691 | L1108/d39ceb23ef64 | u32 | "0xA1B2C305" | — | 2/5/1 | 53 |
| Z01.M[6] | L63/43fe1b150de5 | L1114/262eb3056617 | u32 | "0xA1B2C306" | — | 2/5/1 | 54 |
| Z01.M[7] | L64/e257f61bb2f9 | L1120/f3982e4b2394 | u32 | "0xA1B2C307" | — | 2/5/1 | 55 |
| Z01.M[8] | L65/7a910ecbef37 | L1126/f6cb30e57753 | u32 | "0xA1B2C308" | — | 2/5/1 | 56 |
| Z01.M[9] | L66/0bc38357b047 | L1132/65a04acc0acb | u32 | "0xA1B2C309" | — | 2/5/1 | 57 |
| Z01.M[10] | L67/ac04f44c749b | L1138/6a3f0edf3091 | u32 | "0xA1B2C30A" | — | 2/5/1 | 58 |
| Z01.M[11] | L68/0207492ddbfc | L1144/99a386a6566c | u32 | "0xA1B2C30B" | — | 2/5/1 | 59 |
| Z01.M[12] | L69/ebe7ab4e397b | L1150/f5c1cb7275d0 | u32 | "0xA1B2C30C" | — | 2/5/1 | 60 |
| Z01.M[13] | L70/031ea5fea22a | L1156/1121a3661dbf | u32 | "0xA1B2C30D" | — | 2/5/1 | 61 |
| Z01.M[14] | L71/92052c427687 | L1162/41773cb94223 | u32 | "0xA1B2C30E" | — | 2/5/1 | 62 |
| Z01.M[15] | L72/810093956d82 | L1168/bfdd838bfd03 | u32 | "0xA1B2C30F" | — | 2/5/1 | 63 |
| Z02.cR | L73/94f6602b54d5 | L1174/98bb2ab38991 | tuple<u8,u8,bool> | ["0x6","0x6",false] | — | 1/1/1 | 67 |
| Z02.cM | L74/2c81986b3183 | L1176/f7a2380eab3a | tuple<u8,u8,bool> | ["0x0","0x0",false] | — | 1/1/1 | 68 |
| Z02.R[0] | L75/8d5e1201dbe5 | L1178/3277b7fc924e | tuple<u8,u8> | ["0x80","0x20"] | — | 3/3/1 | 69 |
| Z02.R[1] | L76/708fcd0136ee | L1182/13ccd994b13d | tuple<u8,u8> | ["0x81","0x21"] | — | 3/3/1 | 70 |
| Z02.R[2] | L77/ee500ed04099 | L1186/f7e716563dc3 | tuple<u8,u8> | ["0x82","0x22"] | — | 3/3/1 | 71 |
| Z02.R[3] | L78/182032089d3a | L1190/e2202f3a736c | tuple<u8,u8> | ["0x83","0x23"] | — | 3/3/1 | 72 |
| Z02.R[4] | L79/428c5baa77da | L1194/b54e0f708740 | tuple<u8,u8> | ["0x84","0x24"] | — | 3/3/1 | 73 |
| Z02.R[5] | L80/5323587ae7bc | L1198/ced366b6e860 | tuple<u8,u8> | ["0x85","0x25"] | — | 3/3/1 | 74 |
| Z02.M[0] | L81/1284483b33f7 | L1202/ca60fc3df03e | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[0].guard / Z02_M_0.guard | 1/1/0 | 75 |
| Z02.M[1] | L82/0905e8d3ce1d | L1204/8254c196f690 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[1].guard / Z02_M_1.guard | 1/1/0 | 76 |
| Z02.M[2] | L83/684f0f228f04 | L1206/fa52a115115a | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[2].guard / Z02_M_2.guard | 1/1/0 | 77 |
| Z02.M[3] | L84/0832bc9de6ff | L1208/992a0fdc387f | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[3].guard / Z02_M_3.guard | 1/1/0 | 78 |
| Z02.M[4] | L85/cac9dab9e8cf | L1210/4b51a6cda090 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[4].guard / Z02_M_4.guard | 1/1/0 | 79 |
| Z02.M[5] | L86/17c93f01c991 | L1212/485f8a369bc0 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[5].guard / Z02_M_5.guard | 1/1/0 | 80 |
| Z02.M[6] | L87/a43784d74000 | L1214/6757b5aa4c88 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[6].guard / Z02_M_6.guard | 1/1/0 | 81 |
| Z02.M[7] | L88/0b7b72b8b93d | L1216/0318e99fa441 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[7].guard / Z02_M_7.guard | 1/1/0 | 82 |
| Z02.M[8] | L89/ae8df3d3c863 | L1218/82efd1ed0f8c | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[8].guard / Z02_M_8.guard | 1/1/0 | 83 |
| Z02.M[9] | L90/84c501d92eeb | L1220/f10e545b486f | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[9].guard / Z02_M_9.guard | 1/1/0 | 84 |
| Z02.M[10] | L91/87091aa54a82 | L1222/f1a5d6b33d89 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[10].guard / Z02_M_10.guard | 1/1/0 | 85 |
| Z02.M[11] | L92/8d039cc6b365 | L1224/aeb967363e00 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[11].guard / Z02_M_11.guard | 1/1/0 | 86 |
| Z02.M[12] | L93/ca69aef345e1 | L1226/bf059a7bcd94 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[12].guard / Z02_M_12.guard | 1/1/0 | 87 |
| Z02.M[13] | L94/62e85729c733 | L1228/225cd6f4aa42 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[13].guard / Z02_M_13.guard | 1/1/0 | 88 |
| Z02.M[14] | L95/d5c960c46dc2 | L1230/136e276a74c1 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[14].guard / Z02_M_14.guard | 1/1/0 | 89 |
| Z02.M[15] | L96/50452667cada | L1232/fc6847d1d959 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z02.M[15].guard / Z02_M_15.guard | 1/1/0 | 90 |
| Z03.cR | L97/218ed5fa80c0 | L1234/1f97ed0cbf78 | tuple<u8,u8,bool> | ["0x2","0x2",false] | — | 1/1/1 | 94 |
| Z03.cM | L98/79da9cfadb71 | L1236/ac83ed8d2934 | tuple<u8,u8,bool> | ["0x3","0x3",false] | — | 1/1/1 | 95 |
| Z03.R[0] | L99/698b1b736dbf | L1238/15f1fd519a27 | tuple<u8,u8> | ["0x80","0x20"] | — | 3/3/1 | 96 |
| Z03.R[1] | L100/cb0c0ee8172b | L1242/8bb40adff21a | tuple<u8,u8> | D(eddbuf[1].device → eddbuf[1].device) | /named_inputs/Z03/eddbuf[1].device / Z03_z_0D52 | 2/2/0 | 97 |
| Z03.R[2] | L101/476fbe24b3d4 | L1245/412a72bb62ed | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.R[2].guard / Z03_R_2.guard | 1/1/0 | 98 |
| Z03.R[3] | L102/03cf30042972 | L1247/7e40d9b63119 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.R[3].guard / Z03_R_3.guard | 1/1/0 | 99 |
| Z03.R[4] | L103/fa580c8eaf2f | L1249/99080fe9ee70 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.R[4].guard / Z03_R_4.guard | 1/1/0 | 100 |
| Z03.R[5] | L104/97c1604c3b1d | L1251/90db3637d3cb | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.R[5].guard / Z03_R_5.guard | 1/1/0 | 101 |
| Z03.M[0] | L105/02fade72b057 | L1253/1cf23137dcb8 | u32 | "0x0" | — | 2/5/1 | 102 |
| Z03.M[1] | L106/193c67661487 | L1259/69def4427152 | u32 | "0xA1B2C301" | — | 2/5/1 | 103 |
| Z03.M[2] | L107/bd13c3294036 | L1265/3ac318afd019 | u32 | D(edd_mbr_sig_buffer[2] → edd_mbr_sig_buffer[2]) | /named_inputs/Z03/edd_mbr_sig_buffer[2] / Z03_z_0298 | 2/2/0 | 104 |
| Z03.M[3] | L108/1e4918978e19 | L1268/571847df604a | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[3].guard / Z03_M_3.guard | 1/1/0 | 105 |
| Z03.M[4] | L109/09644be1d729 | L1270/510bba938111 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[4].guard / Z03_M_4.guard | 1/1/0 | 106 |
| Z03.M[5] | L110/f15a05b6b4bb | L1272/eb3207b236db | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[5].guard / Z03_M_5.guard | 1/1/0 | 107 |
| Z03.M[6] | L111/86b28a5d98b5 | L1274/e532a7697d18 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[6].guard / Z03_M_6.guard | 1/1/0 | 108 |
| Z03.M[7] | L112/2c2214e566ff | L1276/e215ccbbe8a4 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[7].guard / Z03_M_7.guard | 1/1/0 | 109 |
| Z03.M[8] | L113/8156e091ebea | L1278/924e68dda081 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[8].guard / Z03_M_8.guard | 1/1/0 | 110 |
| Z03.M[9] | L114/b92369f2684f | L1280/986b27d80d70 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[9].guard / Z03_M_9.guard | 1/1/0 | 111 |
| Z03.M[10] | L115/f034f3f55749 | L1282/8315f0032809 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[10].guard / Z03_M_10.guard | 1/1/0 | 112 |
| Z03.M[11] | L116/6ec225c9dfde | L1284/2526cf078b13 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[11].guard / Z03_M_11.guard | 1/1/0 | 113 |
| Z03.M[12] | L117/da8e27b38b73 | L1286/c9e7e845376b | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[12].guard / Z03_M_12.guard | 1/1/0 | 114 |
| Z03.M[13] | L118/4a87fe28686d | L1288/77523ab9b3c7 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[13].guard / Z03_M_13.guard | 1/1/0 | 115 |
| Z03.M[14] | L119/2dc48a4bc5ac | L1290/d260b8811199 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[14].guard / Z03_M_14.guard | 1/1/0 | 116 |
| Z03.M[15] | L120/d00ef888c688 | L1292/0ea39b346017 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z03.M[15].guard / Z03_M_15.guard | 1/1/0 | 117 |
| Z04.cR | L121/96a1c468108a | L1294/1db32c6a1fab | tuple<u8,u8,bool> | ["0x7","0x6",true] | — | 1/1/1 | 121 |
| Z04.cM | L122/15ee081abfce | L1296/8b3c8c71a300 | tuple<u8,u8,bool> | ["0x11","0x10",true] | — | 1/1/1 | 122 |
| Z04.R[0] | L123/4c10f7ad7371 | L1298/f092c05f9a55 | tuple<u8,u8> | ["0x80","0x20"] | — | 3/3/1 | 123 |
| Z04.R[1] | L124/1008e4a1b921 | L1302/38003456c15c | tuple<u8,u8> | ["0x81","0x21"] | — | 3/3/1 | 124 |
| Z04.R[2] | L125/fdb33a718be7 | L1306/8916ab68e0c9 | tuple<u8,u8> | ["0x82","0x22"] | — | 3/3/1 | 125 |
| Z04.R[3] | L126/2e7a1ab45ed2 | L1310/1da0d2d4aa58 | tuple<u8,u8> | ["0x83","0x23"] | — | 3/3/1 | 126 |
| Z04.R[4] | L127/1c2b6ed42b7c | L1314/60337ab6fdf7 | tuple<u8,u8> | ["0x84","0x24"] | — | 3/3/1 | 127 |
| Z04.R[5] | L128/02ac20e734ed | L1318/d3df416670b8 | tuple<u8,u8> | ["0x85","0x25"] | — | 3/3/1 | 128 |
| Z04.M[0] | L129/57ea0c0c8c41 | L1322/55c5a27a4bdc | u32 | "0x0" | — | 2/5/1 | 129 |
| Z04.M[1] | L130/e8e6da9fcdbb | L1328/f50505cc0333 | u32 | "0xA1B2C301" | — | 2/5/1 | 130 |
| Z04.M[2] | L131/2603e95d6e1d | L1334/20c16bcc9098 | u32 | "0xA1B2C302" | — | 2/5/1 | 131 |
| Z04.M[3] | L132/58e675884186 | L1340/558ff0d2264c | u32 | "0xA1B2C303" | — | 2/5/1 | 132 |
| Z04.M[4] | L133/9bcb56247ca0 | L1346/049848eb54c0 | u32 | "0xA1B2C304" | — | 2/5/1 | 133 |
| Z04.M[5] | L134/2a86d8fd38f7 | L1352/34e0d9d0f17b | u32 | "0xA1B2C305" | — | 2/5/1 | 134 |
| Z04.M[6] | L135/4d7f181333f9 | L1358/d64eee9e69af | u32 | "0xA1B2C306" | — | 2/5/1 | 135 |
| Z04.M[7] | L136/ffd41571aad4 | L1364/35b7e0f61745 | u32 | "0xA1B2C307" | — | 2/5/1 | 136 |
| Z04.M[8] | L137/139e780d3d7d | L1370/536cd3631d4e | u32 | "0xA1B2C308" | — | 2/5/1 | 137 |
| Z04.M[9] | L138/2233e0b5628f | L1376/793a3ffb126c | u32 | "0xA1B2C309" | — | 2/5/1 | 138 |
| Z04.M[10] | L139/78de01b43684 | L1382/723ffdbfe914 | u32 | "0xA1B2C30A" | — | 2/5/1 | 139 |
| Z04.M[11] | L140/56ae6d5f9eed | L1388/52bcbf2fdc12 | u32 | "0xA1B2C30B" | — | 2/5/1 | 140 |
| Z04.M[12] | L141/b72559cf196b | L1394/68d65600c2ad | u32 | "0xA1B2C30C" | — | 2/5/1 | 141 |
| Z04.M[13] | L142/ad4066445871 | L1400/07f3f2201637 | u32 | "0xA1B2C30D" | — | 2/5/1 | 142 |
| Z04.M[14] | L143/1d13fc75e36b | L1406/f3ba9f402eee | u32 | "0xA1B2C30E" | — | 2/5/1 | 143 |
| Z04.M[15] | L144/109e752bb851 | L1412/12441c921449 | u32 | "0xA1B2C30F" | — | 2/5/1 | 144 |
| Z05.cR | L145/58e25d5bff67 | L1418/b4b38530ac7a | tuple<u8,u8,bool> | D(eddbuf_entries → eddbuf_entries) | /named_inputs/Z05/eddbuf_entries / Z05_z_01E9 | 1/1/0 | 148 |
| Z05.cM | L146/334fe0245415 | L1420/1182eec868f6 | tuple<u8,u8,bool> | ["0x1","0x1",false] | — | 1/1/1 | 149 |
| Z05.R[0] | L147/2db7b739e03a | L1422/1600c32e03d7 | tuple<u8,u8> | P(cR → eddbuf_entries) | /named_inputs/Z05/eddbuf_entries / Z05_z_01E9 | 1/1/0 | 150 |
| Z05.R[1] | L148/c1cae5a8b5cb | L1424/2f14f1e29236 | tuple<u8,u8> | P(cR → eddbuf_entries) | /named_inputs/Z05/eddbuf_entries / Z05_z_01E9 | 1/1/0 | 151 |
| Z05.R[2] | L149/a51ae35ccdb0 | L1426/cd2d941fd285 | tuple<u8,u8> | P(cR → eddbuf_entries) | /named_inputs/Z05/eddbuf_entries / Z05_z_01E9 | 1/1/0 | 152 |
| Z05.R[3] | L150/991817a2158c | L1428/1ac7e9fc931e | tuple<u8,u8> | P(cR → eddbuf_entries) | /named_inputs/Z05/eddbuf_entries / Z05_z_01E9 | 1/1/0 | 153 |
| Z05.R[4] | L151/4d36b77d613a | L1430/91cac35f3fd6 | tuple<u8,u8> | P(cR → eddbuf_entries) | /named_inputs/Z05/eddbuf_entries / Z05_z_01E9 | 1/1/0 | 154 |
| Z05.R[5] | L152/ebd13b057e87 | L1432/c4f9a78a739a | tuple<u8,u8> | P(cR → eddbuf_entries) | /named_inputs/Z05/eddbuf_entries / Z05_z_01E9 | 1/1/0 | 155 |
| Z05.M[0] | L153/869acc5089aa | L1434/5813075d3f3e | u32 | "0x0" | — | 2/5/1 | 156 |
| Z05.M[1] | L154/564a04ee79e1 | L1440/c3f7f6665a57 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[1].guard / Z05_M_1.guard | 1/1/0 | 157 |
| Z05.M[2] | L155/0c03a83fce10 | L1442/da609ba64c61 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[2].guard / Z05_M_2.guard | 1/1/0 | 158 |
| Z05.M[3] | L156/8bfacb4b4b8d | L1444/8f1e21c52213 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[3].guard / Z05_M_3.guard | 1/1/0 | 159 |
| Z05.M[4] | L157/f602eae4bb04 | L1446/fff20c73a43a | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[4].guard / Z05_M_4.guard | 1/1/0 | 160 |
| Z05.M[5] | L158/c7fef254f0fb | L1448/e7357e2ab717 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[5].guard / Z05_M_5.guard | 1/1/0 | 161 |
| Z05.M[6] | L159/e85e3677cece | L1450/6550d89cfa4a | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[6].guard / Z05_M_6.guard | 1/1/0 | 162 |
| Z05.M[7] | L160/a9db22cc8f5e | L1452/eb94eb5f3749 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[7].guard / Z05_M_7.guard | 1/1/0 | 163 |
| Z05.M[8] | L161/dbf7d960b12c | L1454/d8f454a3a26a | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[8].guard / Z05_M_8.guard | 1/1/0 | 164 |
| Z05.M[9] | L162/7e063a54ba1d | L1456/9f2d9ab0d049 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[9].guard / Z05_M_9.guard | 1/1/0 | 165 |
| Z05.M[10] | L163/5c61d92cd13b | L1458/76eab335282e | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[10].guard / Z05_M_10.guard | 1/1/0 | 166 |
| Z05.M[11] | L164/2829d0073577 | L1460/03ce1947b820 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[11].guard / Z05_M_11.guard | 1/1/0 | 167 |
| Z05.M[12] | L165/45276d99616c | L1462/e26d51aab895 | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[12].guard / Z05_M_12.guard | 1/1/0 | 168 |
| Z05.M[13] | L166/1957366891a6 | L1464/99699cf515ea | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[13].guard / Z05_M_13.guard | 1/1/0 | 169 |
| Z05.M[14] | L167/9611d8672dfc | L1466/cdd1d6c7aabb | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[14].guard / Z05_M_14.guard | 1/1/0 | 170 |
| Z05.M[15] | L168/d9031edf0810 | L1468/79246c585c5c | u32 | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z05.M[15].guard / Z05_M_15.guard | 1/1/0 | 171 |
| Z06.cR | L169/f6eecf4e1fd8 | L1470/b78a4d49cb01 | tuple<u8,u8,bool> | ["0x1","0x1",false] | — | 1/1/1 | 175 |
| Z06.cM | L170/f46869e50b48 | L1472/5e145689799b | tuple<u8,u8,bool> | D(edd_mbr_sig_buf_entries → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 176 |
| Z06.R[0] | L171/b219fc58a33d | L1474/d1e66bf705dc | tuple<u8,u8> | ["0x80","0x20"] | — | 3/3/1 | 177 |
| Z06.R[1] | L172/c2c68c6be8d3 | L1478/cdc0de99ee72 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z06.R[1].guard / Z06_R_1.guard | 1/1/0 | 178 |
| Z06.R[2] | L173/d3d36c7e9ad4 | L1480/9e968c2d2b75 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z06.R[2].guard / Z06_R_2.guard | 1/1/0 | 179 |
| Z06.R[3] | L174/6b14696fb65e | L1482/002a946a0c96 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z06.R[3].guard / Z06_R_3.guard | 1/1/0 | 180 |
| Z06.R[4] | L175/dcd6731f1e7b | L1484/cd5127ac6ee4 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z06.R[4].guard / Z06_R_4.guard | 1/1/0 | 181 |
| Z06.R[5] | L176/5be69d186c8a | L1486/5cb863943da9 | tuple<u8,u8> | G(index_in_adopted_count → index_in_adopted_count) | /cells/Z06.R[5].guard / Z06_R_5.guard | 1/1/0 | 182 |
| Z06.M[0] | L177/c0f1e645dd78 | L1488/41b2f3aa6b4c | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 183 |
| Z06.M[1] | L178/7e5acecaab5d | L1490/32240388da39 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 184 |
| Z06.M[2] | L179/456a77beec54 | L1492/8d3b49ec160b | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 185 |
| Z06.M[3] | L180/d8dd0f0051bf | L1494/ed5c2d911231 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 186 |
| Z06.M[4] | L181/4bce769708ed | L1496/307a4cfbd7d8 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 187 |
| Z06.M[5] | L182/a356c3fa163a | L1498/11da0f35089c | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 188 |
| Z06.M[6] | L183/66fd7575815c | L1500/dfcb86fde731 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 189 |
| Z06.M[7] | L184/929de4a99bb8 | L1502/e2bd53b465d8 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 190 |
| Z06.M[8] | L185/74b2773097da | L1504/96089a85a394 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 191 |
| Z06.M[9] | L186/9bda2704b10d | L1506/9a5c34b3fb9a | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 192 |
| Z06.M[10] | L187/29c420dc8f31 | L1508/bb04c2a7de11 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 193 |
| Z06.M[11] | L188/587deaec20c4 | L1510/9a1c4d00f297 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 194 |
| Z06.M[12] | L189/ba51e77148c0 | L1512/544da9415282 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 195 |
| Z06.M[13] | L190/13f77067aae0 | L1514/01cab1ee4ae4 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 196 |
| Z06.M[14] | L191/9b023a3f318f | L1516/a6911684d23b | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 197 |
| Z06.M[15] | L192/2062988aea7c | L1518/f42a69ae4255 | u32 | P(cM → edd_mbr_sig_buf_entries) | /named_inputs/Z06/edd_mbr_sig_buf_entries / Z06_z_01EA | 1/1/0 | 198 |
| F01.f1 | L193/30d61c711be0 | L1520/4958b5363445 | tuple<u16,bool[4],u16> | ["0x5",[true,false,true,false],"0x0"] | — | 1/2/1 | 202 |
| F01.f2 | L194/65da30ca9da1 | L1523/11f2b019641a | tuple<u16,bool[8],u16> | ["0x2",[false,true,false,false,false,false,false,false],"0x0"] | — | 1/2/1 | 203 |
| F01.f3 | L195/5e7c3a975fd3 | L1526/041189d19ca3 | tuple<u16,u8,u8> | ["0x123","0xF","0x3F"] | — | 3/4/1 | 204 |
| F01.f4 | L196/061f656531d1 | L1531/945d924a2584 | tuple<u32,u32,u32> | ["0x102","0x10","0x3F"] | — | 4/13/1 | 205 |
| F01.f5 | L197/231d3084ba6d | L1545/9c671ba5174a | u64 | "0x100000002" | — | 1/8/1 | 206 |
| F01.f6 | L198/1f4c1447cc7f | L1554/be5694cdd57e | u16 | "0x200" | — | 1/2/1 | 207 |
| F01.f7 | L199/8eaf603ff945 | L1557/31e8297167eb | tuple<u64,u16,nonnegative_integer> | ["0x100000002","0x200","0x20000000400"] | — | 2/2/1 | 208 |
| F02.f1 | L200/62814d8c500f | L1560/8f8085932277 | tuple<u16,bool[4],u16> | ["0x800A",[false,true,false,true],"0x8000"] | — | 1/2/1 | 212 |
| F02.f2 | L201/1379c5aac755 | L1563/217f9ad6c320 | tuple<u16,bool[8],u16> | ["0x8081",[true,false,false,false,false,false,false,true],"0x8000"] | — | 1/2/1 | 213 |
| F02.f3 | L202/4b438583b416 | L1566/f19ae3b60203 | tuple<u16,u8,u8> | ["0x123","0xF","0x3F"] | — | 3/4/1 | 214 |
| F02.f4 | L203/0982c5f06fe9 | L1571/1bc8d733a944 | tuple<u32,u32,u32> | G(geometry_bit1 → geometry_bit1) | /cells/F02.f4.guard / F02_f4.guard | 1/1/0 | 215 |
| F02.f5 | L204/a427886c7da4 | L1573/6c60f37df6ce | u64 | "0x100000002" | — | 1/8/1 | 216 |
| F02.f6 | L205/108edd0b7899 | L1582/2268685394c9 | u16 | "0x0" | — | 1/2/1 | 217 |
| F02.f7 | L206/299699ef6a1b | L1585/9bb41db501a3 | tuple<u64,u16,nonnegative_integer> | ["0x100000002","0x0","0x0"] | — | 2/2/1 | 218 |
| F03.f1 | L207/f010c3b8e7e6 | L1588/d58e35847154 | tuple<u16,bool[4],u16> | ["0x0",[false,false,false,false],"0x0"] | — | 1/2/1 | 222 |
| F03.f2 | L208/623fb7b0c7d4 | L1591/d3ca89b102be | tuple<u16,bool[8],u16> | ["0xFF",[true,true,true,true,true,true,true,true],"0x0"] | — | 1/2/1 | 223 |
| F03.f3 | L209/aa24f37c00ef | L1594/e573ff28d058 | tuple<u16,u8,u8> | ["0x123","0xF","0x3F"] | — | 3/4/1 | 224 |
| F03.f4 | L210/497150882664 | L1599/5870926c0d1b | tuple<u32,u32,u32> | D(params.num_default_heads → params.num_default_heads) | /named_inputs/F03/params.num_default_heads / F03_r_0010 | 3/6/0 | 225 |
| F03.f5 | L211/9c80d657cf59 | L1606/f926f8d12d15 | u64 | "0x8000000000000001" | — | 1/8/1 | 226 |
| F03.f6 | L212/f9d69dc3f933 | L1615/7c13e89f3ec1 | u16 | "0x2" | — | 1/2/1 | 227 |
| F03.f7 | L213/4466fd79dad6 | L1618/8bb2398552f6 | tuple<u64,u16,nonnegative_integer> | ["0x8000000000000001","0x2","0x10000000000000002"] | — | 2/2/1 | 228 |
| F04.f1 | L214/e604ea1d7d85 | L1621/22330e7f01cf | tuple<u16,bool[4],u16> | ["0x5",[true,false,true,false],"0x0"] | — | 1/2/1 | 232 |
| F04.f2 | L215/84dcb8b54cc1 | L1624/2c7f5f8d940f | tuple<u16,bool[8],u16> | D(params.info_flags → params.info_flags) | /named_inputs/F04/params.info_flags / F04_r_000A | 1/1/0 | 233 |
| F04.f3 | L216/93ccc76bb37a | L1626/fb5d04cfb87f | tuple<u16,u8,u8> | ["0x123","0xF","0x3F"] | — | 3/4/1 | 234 |
| F04.f4 | L217/495d506ea5c7 | L1631/83e328c7300d | tuple<u32,u32,u32> | P(f2 → params.info_flags) | /named_inputs/F04/params.info_flags / F04_r_000A | 1/1/0 | 235 |
| F04.f5 | L218/4d41eb8b1612 | L1633/e8b9af1fac99 | u64 | D(params.number_of_sectors → params.number_of_sectors) | /named_inputs/F04/params.number_of_sectors / F04_r_0018 | 1/1/0 | 236 |
| F04.f6 | L219/11dfd757d910 | L1635/76adbcf8a755 | u16 | "0x200" | — | 1/2/1 | 237 |
| F04.f7 | L220/9b50337a1e31 | L1638/cdf1e0467ad3 | tuple<u64,u16,nonnegative_integer> | P(f5 → params.number_of_sectors) | /named_inputs/F04/params.number_of_sectors / F04_r_0018 | 1/1/0 | 238 |
| F05.f1 | L221/c89e70a11539 | L1640/0b7be6189f00 | tuple<u16,bool[4],u16> | D(interface_support → interface_support) | /named_inputs/F05/interface_support / F05_r_0002 | 1/1/0 | 242 |
| F05.f2 | L222/c08c62498dcb | L1642/9fa7cc120239 | tuple<u16,bool[8],u16> | ["0x2",[false,true,false,false,false,false,false,false],"0x0"] | — | 1/2/1 | 243 |
| F05.f3 | L223/beaf425cc2c3 | L1645/b00758ddf6d9 | tuple<u16,u8,u8> | D(legacy_max_head → legacy_max_head) | /named_inputs/F05/legacy_max_head / F05_r_0006 | 2/3/0 | 244 |
| F05.f4 | L224/f2858ecef7dc | L1649/8f6b1bf7f30c | tuple<u32,u32,u32> | ["0x102","0x10","0x3F"] | — | 4/13/1 | 245 |
| F05.f5 | L225/8d96c63dc070 | L1663/7e2d15871b2e | u64 | "0x0" | — | 1/8/1 | 246 |
| F05.f6 | L226/f4ea65b8eb44 | L1672/34a1b3c47d93 | u16 | D(params.bytes_per_sector → params.bytes_per_sector) | /named_inputs/F05/params.bytes_per_sector / F05_r_0020 | 1/1/0 | 247 |
| F05.f7 | L227/605d2d51b679 | L1674/be99fef3ac58 | tuple<u64,u16,nonnegative_integer> | P(f6 → params.bytes_per_sector) | /named_inputs/F05/params.bytes_per_sector / F05_r_0020 | 2/2/0 | 248 |
| F06.f1 | L228/a1cff64b6e27 | L1677/08f60e0db65d | tuple<u16,bool[4],u16> | ["0xC",[false,false,true,true],"0x0"] | — | 1/2/1 | 252 |
| F06.f2 | L229/47e4689f7370 | L1680/74b7455382b9 | tuple<u16,bool[8],u16> | ["0x8002",[false,true,false,false,false,false,false,false],"0x8000"] | — | 1/2/1 | 253 |
| F06.f3 | L230/92e8fc0d999f | L1683/8177b7e0d4d6 | tuple<u16,u8,u8> | ["0x123","0xF","0x3F"] | — | 3/4/1 | 254 |
| F06.f4 | L231/295ac6c08992 | L1688/7ba8ef971f90 | tuple<u32,u32,u32> | ["0x0","0x0","0x0"] | — | 4/13/1 | 255 |
| F06.f5 | L232/ad9a5c41af2e | L1702/6d9913ceb481 | u64 | "0x0" | — | 1/8/1 | 256 |
| F06.f6 | L233/0ca5029b45c4 | L1711/00fd617895c7 | u16 | "0x200" | — | 1/2/1 | 257 |
| F06.f7 | L234/53f331dd97f0 | L1714/5f2082d68564 | tuple<u64,u16,nonnegative_integer> | ["0x0","0x200","0x0"] | — | 2/2/1 | 258 |
| T01.t1 | L235/1fe30277e17b | L1717/799b4cb7ffab | tuple<u16,u32,u16,u8> | ["0x4A","0xFFFFFFFF","0xBEDD","0x2C"] | — | 4/9/1 | 262 |
| T01.t2 | L236/d502c3057ec1 | L1727/30e535a35da2 | tuple<u8[4],host_class> | [["0x50","0x43","0x49","0x20"],"PCI"] | — | 4/4/1 | 263 |
| T01.t3 | L237/5406c6adf495 | L1732/b2a11ed8e21c | tuple<u8[8],interface_class> | [["0x41","0x54","0x41","0x20","0x20","0x20","0x20","0x20"],"ATA"] | — | 8/8/1 | 264 |
| T01.t4 | L238/81a29d52c712 | L1741/cfa086c2188f | tuple<pci,tuple<u8,u8,u8,u8>> | ["pci",["0x34","0x12","0x5","0x7"]] | — | 5/5/1 | 265 |
| T01.t5 | L239/fcfc47164cf0 | L1747/c6fd9c18f4a5 | tuple<ata,tuple<u8>> | ["ata",["0x34"]] | — | 2/2/1 | 266 |
| T01.t6 | L240/a8c2c203053b | L1750/a3cada0f5d71 | tuple<tuple<pci,tuple<u8,u8,u8,u8>>,tuple<ata,tuple<u8>>> | [["pci",["0x34","0x12","0x5","0x7"]],["ata",["0x34"]]] | — | 2/2/1 | 267 |
| T02.t1 | L241/56fdf6c714de | L1753/c3f06d4500fc | tuple<u16,u32,u16,u8> | ["0x4A","0xFFFFFFFF","0xBEDD","0x2C"] | — | 4/9/1 | 271 |
| T02.t2 | L242/66a838ea10d0 | L1763/63312f393c5b | tuple<u8[4],host_class> | [["0x49","0x53","0x41","0x20"],"ISA"] | — | 4/4/1 | 272 |
| T02.t3 | L243/87f5a94d63ca | L1768/749f2ea39feb | tuple<u8[8],interface_class> | [["0x41","0x54","0x41","0x50","0x49","0x20","0x20","0x20"],"ATAPI"] | — | 8/8/1 | 273 |
| T02.t4 | L244/b84d7448086a | L1777/ddccef920f9a | tuple<isa,tuple<u16>> | ["isa",["0x1234"]] | — | 2/3/1 | 274 |
| T02.t5 | L245/7f8c756fbc4f | L1781/729e8efb2900 | tuple<atapi,tuple<u8,u8>> | ["atapi",["0x34","0x12"]] | — | 3/3/1 | 275 |
| T02.t6 | L246/5645ed62079b | L1785/0a1aab33b793 | tuple<tuple<isa,tuple<u16>>,tuple<atapi,tuple<u8,u8>>> | [["isa",["0x1234"]],["atapi",["0x34","0x12"]]] | — | 2/2/1 | 276 |
| T03.t1 | L247/1c7d5ca8dfa1 | L1788/03cfb8ee96d0 | tuple<u16,u32,u16,u8> | ["0x4A","0x0","0x0","0x0"] | — | 4/9/1 | 280 |
| T03.t2 | L248/9802eebf3ae0 | L1798/4d4b09843a27 | tuple<u8[4],host_class> | [["0x50","0x43","0x49","0x58"],"PCIX"] | — | 4/4/1 | 281 |
| T03.t3 | L249/3d17590b0d52 | L1803/0c773785589f | tuple<u8[8],interface_class> | [["0x53","0x43","0x53","0x49","0x20","0x20","0x20","0x20"],"SCSI"] | — | 8/8/1 | 282 |
| T03.t4 | L250/cb0d1734f101 | L1812/5a1e367dd9dc | tuple<pci,tuple<u8,u8,u8,u8>> | ["pci",["0x34","0x12","0x5","0x7"]] | — | 5/5/1 | 283 |
| T03.t5 | L251/be9f290fca41 | L1818/cf33d9674ea2 | tuple<scsi,tuple<u16,u64>> | ["scsi",["0x1234","0x123456789ABCDEF"]] | — | 3/11/1 | 284 |
| T03.t6 | L252/e95c4a1256b8 | L1830/1b146dc6ac7c | tuple<tuple<pci,tuple<u8,u8,u8,u8>>,tuple<scsi,tuple<u16,u64>>> | [["pci",["0x34","0x12","0x5","0x7"]],["scsi",["0x1234","0x123456789ABCDEF"]]] | — | 2/2/1 | 285 |
| T04.t1 | L253/4547f9722e0d | L1833/a5f18a74b806 | tuple<u16,u32,u16,u8> | ["0x4A","0xFFFFFFFF","0xBEDD","0x2C"] | — | 4/9/1 | 289 |
| T04.t2 | L254/b0ac2af710d1 | L1843/417adc30286e | tuple<u8[4],host_class> | [["0x50","0x43","0x49","0x0"],"OTHER"] | — | 4/4/1 | 290 |
| T04.t3 | L255/9620dbda7a4b | L1848/989125efbdbb | tuple<u8[8],interface_class> | [["0x52","0x41","0x49","0x44","0x20","0x20","0x20","0x20"],"RAID"] | — | 8/8/1 | 291 |
| T04.t4 | L256/f78b4b4a149d | L1857/59ea3f07ec32 | interface_path_view | G(supported_complete_tag → supported_complete_tag) | /cells/T04.t4.guard / T04_t4.guard | 1/1/0 | 292 |
| T04.t5 | L257/ef04771312e6 | L1859/1dfa636f8449 | tuple<raid,tuple<u32>> | ["raid",["0xCDEF1234"]] | — | 2/5/1 | 293 |
| T04.t6 | L258/ffa0dda0624b | L1865/aac0eec90014 | tuple<interface_path_view,device_path_view> | P(t4 → supported_complete_tag) | /cells/T04.t4.guard / T04_t4.guard | 1/1/0 | 294 |
| T05.t1 | L259/90713c3f1c04 | L1867/e6ee6b1b3817 | tuple<u16,u32,u16,u8> | ["0x4A","0xFFFFFFFF","0xBEDD","0x2C"] | — | 4/9/1 | 298 |
| T05.t2 | L260/6458807ab957 | L1877/ede70c42d473 | tuple<u8[4],host_class> | [["0x50","0x43","0x49","0x20"],"PCI"] | — | 4/4/1 | 299 |
| T05.t3 | L261/2af9d78b0339 | L1882/ad9f530cb0e3 | tuple<u8[8],interface_class> | [["0x41","0x54","0x41","0x0","0x20","0x20","0x20","0x20"],"OTHER"] | — | 8/8/1 | 300 |
| T05.t4 | L262/20b618c6781d | L1891/d6a9ae022090 | tuple<pci,tuple<u8,u8,u8,u8>> | ["pci",["0x34","0x12","0x5","0x7"]] | — | 5/5/1 | 301 |
| T05.t5 | L263/e80b73ad5c73 | L1897/9b3c4b9e6b5b | device_path_view | G(supported_complete_tag → supported_complete_tag) | /cells/T05.t5.guard / T05_t5.guard | 1/1/0 | 302 |
| T05.t6 | L264/75f50a0532d6 | L1899/e28e50c509bc | tuple<interface_path_view,device_path_view> | P(t5 → supported_complete_tag) | /cells/T05.t5.guard / T05_t5.guard | 2/2/0 | 303 |
| T06.t1 | L265/cc26eecdcac6 | L1902/1a639f72ee69 | tuple<u16,u32,u16,u8> | ["0x4A","0xFFFFFFFF","0xBEDD","0x2C"] | — | 4/9/1 | 307 |
| T06.t2 | L266/7490f2f16f60 | L1912/fe43d9e109b6 | tuple<u8[4],host_class> | [["0x50","0x43","0x49","0x20"],"PCI"] | — | 4/4/1 | 308 |
| T06.t3 | L267/962f309ef776 | L1917/21d68cb9cbd8 | tuple<u8[8],interface_class> | [["0x53","0x43","0x53","0x49","0x20","0x20","0x20","0x20"],"SCSI"] | — | 8/8/1 | 309 |
| T06.t4 | L268/401b843229eb | L1926/b79283206113 | tuple<pci,tuple<u8,u8,u8,u8>> | D(params.interface_path.pci.slot → params.interface_path.pci.slot) | /named_inputs/T06/params.interface_path.pci.slot / T06_r_0039 | 3/3/0 | 310 |
| T06.t5 | L269/0591d2448499 | L1930/b13790d8f1b6 | tuple<scsi,tuple<u16,u64>> | D(params.device_path.scsi.lun → params.device_path.scsi.lun) | /named_inputs/T06/params.device_path.scsi.lun / T06_r_0042 | 3/4/0 | 311 |
| T06.t6 | L270/bb33a318b0a2 | L1935/b1ab548439a0 | tuple<interface_path_view,device_path_view> | P(t4 → params.interface_path.pci.slot) | /named_inputs/T06/params.interface_path.pci.slot / T06_r_0039 | 1/1/0 | 312 |
| T07.t1 | L271/3857545236b8 | L1937/6652e2157aa2 | tuple<u16,u32,u16,u8> | D(params.dpte_ptr → params.dpte_ptr) | /named_inputs/T07/params.dpte_ptr / T07_r_0022 | 2/3/0 | 316 |
| T07.t2 | L272/b685c811e88d | L1941/2363c313c441 | tuple<u8[4],host_class> | D(params.host_bus_type[2] → params.host_bus_type[2]) | /named_inputs/T07/params.host_bus_type[2] / T07_r_002E | 3/3/0 | 317 |
| T07.t3 | L273/ad1ed0fae22e | L1945/d4765585fb7a | tuple<u8[8],interface_class> | [["0x53","0x41","0x54","0x41","0x20","0x20","0x20","0x20"],"SATA"] | — | 8/8/1 | 318 |
| T07.t4 | L274/cc28159a6912 | L1954/72fbeb8b17eb | interface_path_view | P(t2 → params.host_bus_type[2]) | /named_inputs/T07/params.host_bus_type[2] / T07_r_002E | 1/1/0 | 319 |
| T07.t5 | L275/e816636c65c3 | L1956/bd4fb9abcf9f | tuple<sata,tuple<u8>> | ["sata",["0x34"]] | — | 2/2/1 | 320 |
| T07.t6 | L276/7930a15d2cc0 | L1959/a6bd7ce50ebc | tuple<interface_path_view,device_path_view> | P(t4 → params.host_bus_type[2]) | /named_inputs/T07/params.host_bus_type[2] / T07_r_002E | 1/1/0 | 321 |
| T08.t1 | L277/c581f7333002 | L1961/5839a04ffb83 | tuple<u16,u32,u16,u8> | ["0x4A","0xFFFFFFFF","0xBEDD","0x2C"] | — | 4/9/1 | 325 |
| T08.t2 | L278/80551d60c749 | L1971/9cc8381fa4dc | tuple<u8[4],host_class> | [["0x49","0x53","0x41","0x20"],"ISA"] | — | 4/4/1 | 326 |
| T08.t3 | L279/c02ba4b1c22c | L1976/3bd5519edfd2 | tuple<u8[8],interface_class> | D(params.interface_type[4] → params.interface_type[4]) | /named_inputs/T08/params.interface_type[4] / T08_r_0034 | 5/5/0 | 327 |
| T08.t4 | L280/9c53b46bafbf | L1982/c68969c19323 | tuple<isa,tuple<u16>> | ["isa",["0x1234"]] | — | 2/3/1 | 328 |
| T08.t5 | L281/c37fa705a7d8 | L1986/f51af96a6867 | device_path_view | P(t3 → params.interface_type[4]) | /named_inputs/T08/params.interface_type[4] / T08_r_0034 | 1/1/0 | 329 |
| T08.t6 | L282/a44484d7e22e | L1988/12f23f83674e | tuple<interface_path_view,device_path_view> | P(t5 → params.interface_type[4]) | /named_inputs/T08/params.interface_type[4] / T08_r_0034 | 2/2/0 | 330 |


## 历史出处、两图和技术门

本人从 D.source_catalog 的 342 个固定提交和仓库相对路径逐个复开 blob 及整件五数，共 193548752 字节。D 中含原对象、半开字节和五数的 4274 条显式源窗逐条与物理行界、含尾字节比对。此数含重复消费。D 的登记值“verified_public_windows_before_catalog”以及 AD262 的旧审计总数属于各自原审。

对 223–262 的 82 张历版原图按其本版事件字段直接计全图，按既定选样逐格实取 3518 样。在 225 直接复核两端，在 232 直接复核内值。223 原件和 224 的补图独立计。旧全图 14710/9692/5018/9888，指定样 3518/2348/1170/2432。加本期两图后 84 版，全图 **15178/9942/5236/10138**，指定样 **3604/2388/1216/2472**。

| 侧与历史版 | 原图四数 | 指定样四数 | 原物理窗 |
| --- | --- | --- | --- |
| A/original_223 | 72/32/40/32 | 27/12/15/12 | f87b6085b1a0:76dc2f7e2855 L48–126 d86f97f6a5ad |
| A/original_224 | 72/36/36/36 | 27/13/14/13 | 1031eea0aeac:b3039cec8ecd L50–128 56d37c177e4b |
| A/correction_224_of_223 | 16/12/4/12 | 6/5/1/5 | 1031eea0aeac:b3039cec8ecd L132–154 fd360627b49d |
| A/original_225 | 72/30/42/30 | 27/11/16/11 | edd14796a535:ac3ced3f9b49 L45–123 54d0b343006f |
| A/original_226 | 90/54/36/54 | 30/19/11/19 | 24f58445072b:14adb0316843 L55–152 68fc91667d4b |
| A/original_227 | 120/54/66/81 | 45/25/20/44 | 4e2486c25b41:e68da1ed93f2 L61–187 062c80164c8b |
| A/original_228 | 80/61/19/61 | 30/23/7/23 | 653a77340578:a5f1fdca3e7f L66–152 f4ddb727ed82 |
| A/original_229 | 120/95/25/125 | 36/29/7/39 | bbab61ed8fc5:57830d111610 L71–199 32b41c81618f |
| A/original_230 | 168/74/94/81 | 42/19/23/22 | a17d072bca0f:ab639fdb29da L55–233 6cbc25edd492 |
| A/original_231 | 120/75/45/75 | 36/23/13/23 | 93e971b89b89:5d336f2b289e L58–186 89f72fdff0e0 |
| A/original_232 | 150/60/90/60 | 45/20/25/20 | 96d61c257a5b:dd5e41c76aa5 L53–211 2d9617a111a0 |
| A/original_233 | 130/59/71/59 | 39/21/18/21 | 1887885a9b4a:b3d408232433 L61–200 44b35ce14027 |
| A/original_234 | 140/66/74/66 | 42/28/14/28 | 18df5fdb3297:1e868c43d4b4 L53–201 9c2eeefbe462 |
| A/original_235 | 132/87/45/95 | 36/28/8/34 | 86f1323a969d:b530f43a3701 L36–192 a0cea498f4fd |
| A/original_236 | 182/99/83/99 | 42/20/22/20 | 360b02f915bb:a40b19c7ed1d L38–248 684905a21e5e |
| A/original_237 | 195/134/61/134 | 39/31/8/31 | e355cab05900:1cabfae56530 L38–248 e6dab407c58f |
| A/original_238 | 144/107/37/107 | 36/29/7/29 | 4d0667cc35aa:6a479e285ceb L143–298 b25ffab2ad68 |
| A/original_239 | 144/96/48/96 | 36/25/11/25 | 543c9318f48f:2e0deb527e86 L85–240 5fc7bbd57c03 |
| B/original_223 | 72/32/40/32 | 27/12/15/12 | f87b6085b1a0:fefa87fcdca2 L57–145 c9ff5a3e23fa |
| B/original_224 | 72/36/36/36 | 27/13/14/13 | 1031eea0aeac:467724c2489a L58–146 1e1c6911f992 |
| B/correction_224_of_223 | 16/12/4/12 | 6/5/1/5 | 1031eea0aeac:467724c2489a L154–172 cbf73d19b242 |
| B/original_225 | 72/30/42/30 | 27/11/16/11 | edd14796a535:79116dac9f26 L44–132 829ada72ed37 |
| B/original_226 | 90/54/36/54 | 30/19/11/19 | 24f58445072b:0da279ca48d8 L52–160 fe2145bdf024 |
| B/original_227 | 120/54/66/81 | 45/25/20/44 | 4e2486c25b41:c366129cf989 L52–186 1f4970f19188 |
| B/original_228 | 80/61/19/61 | 30/23/7/23 | 653a77340578:40adea97009d L52–141 e6571adaf476 |
| B/original_229 | 120/95/25/125 | 36/29/7/39 | bbab61ed8fc5:5c028e70db94 L65–207 4511a9d1409b |
| B/original_230 | 168/74/94/81 | 42/19/23/22 | a17d072bca0f:80668f1f5ce2 L39–220 5797ef285347 |
| B/original_231 | 120/75/45/75 | 36/23/13/23 | 93e971b89b89:134ce42624ab L59–190 d75858b36b36 |
| B/original_232 | 150/60/90/60 | 45/20/25/20 | 96d61c257a5b:7dc96a15eb1c L38–202 1ec613787eeb |
| B/original_233 | 130/59/71/59 | 39/21/18/21 | 1887885a9b4a:545e6d3639c6 L48–190 d682e59eb4c8 |
| B/original_234 | 140/66/74/66 | 42/28/14/28 | 18df5fdb3297:5a7b76f766da L37–190 1c7ce2951aae |
| B/original_235 | 132/87/45/95 | 36/28/8/34 | 86f1323a969d:43d6c8151f81 L37–180 096eaae466ee |
| B/original_236 | 182/99/83/99 | 42/20/22/20 | 360b02f915bb:1d47597772b4 L40–235 6a2e40bed320 |
| B/original_237 | 195/134/61/134 | 39/31/8/31 | e355cab05900:568ccd39cf60 L41–261 a85ad878ece5 |
| B/original_238 | 144/107/37/107 | 36/29/7/29 | 4d0667cc35aa:8bedc78138a4 L145–312 45ff56daa108 |
| B/original_239 | 144/96/48/96 | 36/25/11/25 | 543c9318f48f:fa95e1935292 L102–269 7fba3bc17d60 |
| A/original_240 | 144/99/45/99 | 36/27/9/27 | d061f4e639bd:9e1a4c9d7a9c L85–240 c5826a5bd4fe |
| B/original_240 | 144/99/45/99 | 36/27/9/27 | d061f4e639bd:d379ad25f384 L102–269 6c85a0f13b0b |
| A/original_241 | 156/104/52/104 | 39/27/12/27 | 3dbc6507b24f:8e2f17e67a05 L75–243 a096c73c152c |
| B/original_241 | 156/104/52/104 | 39/27/12/27 | 3dbc6507b24f:470e627d9c32 L81–262 0cc876e3f685 |
| A/original_242 | 156/113/43/113 | 39/28/11/28 | 5df11af3e106:4b059946ecca L61–229 1bef758050e6 |
| B/original_242 | 156/113/43/113 | 39/28/11/28 | 5df11af3e106:796bbeaa1d07 L73–254 7494e3a619a3 |
| A/original_243 | 208/79/129/79 | 52/29/23/29 | 248f7d64c185:6af815a11818 L30–267 31237222aff3 |
| B/original_243 | 208/79/129/79 | 52/29/23/29 | 248f7d64c185:795e5c671be8 L33–266 4dcb4901611b |
| A/original_244 | 208/144/64/144 | 52/43/9/43 | 2e03e7f85cb8:8b66e3b4472e L29–239 8662347c5912 |
| B/original_244 | 208/144/64/144 | 52/43/9/43 | 2e03e7f85cb8:c5dee10ef66b L34–279 cdd5172bef98 |
| A/original_245 | 288/182/106/182 | 64/41/23/41 | 65de55f7a5ef:f49254b636de L32–322 b1627d3beac1 |
| B/original_245 | 288/182/106/182 | 64/41/23/41 | 65de55f7a5ef:6256f56448c8 L62–381 470a55fa7839 |
| A/original_246 | 252/166/86/166 | 56/39/17/39 | ac55374e0122:3934e7562507 L206–494 4ccce7e843e2 |
| B/original_246 | 252/166/86/166 | 56/39/17/39 | ac55374e0122:c7cc573ecb31 L235–501 5fce0521dc54 |
| A/original_247 | 224/130/94/130 | 56/35/21/35 | 2d007caa6834:72e26f6e2368 L443–699 e1577620afcf |
| B/original_247 | 224/130/94/130 | 56/35/21/35 | 2d007caa6834:4dedc68a6a44 L446–684 879c4f40a276 |
| A/original_248 | 252/150/102/150 | 56/43/13/43 | 773ea4f31cef:a9a9365af4a4 L416–700 8df72abbb9c1 |
| B/original_248 | 252/150/102/150 | 56/43/13/43 | 773ea4f31cef:1a76299bfb92 L418–684 264a61caddcd |
| A/original_249 | 216/158/58/158 | 48/38/10/38 | bd9bffee224a:d4a0faf71714 L1–1400 34642ebe16b4 |
| B/original_249 | 216/158/58/158 | 48/38/10/38 | bd9bffee224a:67d181cb39eb L1–1384 115d9f2d30f1 |
| A/original_250 | 216/161/55/161 | 48/35/13/35 | 9bb78cf23db5:8a2ac7ab3805 L1–715 c8a55ee8bb93 |
| B/original_250 | 216/161/55/161 | 48/35/13/35 | 9bb78cf23db5:9bb4cda5aae6 L1–708 6c9a78018336 |
| A/original_251 | 216/141/75/141 | 48/35/13/35 | da8485a61841:29d2743cb010 L1–1013 5bb31bae8ce6 |
| B/original_251 | 216/141/75/141 | 48/35/13/35 | da8485a61841:f515f8a2d137 L1–996 6a4c2eb2faa4 |
| A/original_252 | 216/162/54/162 | 48/30/18/30 | 89d77ef909b3:7664a0795ddf L1–2358 01ca4664f0a5 |
| B/original_252 | 216/162/54/162 | 48/30/18/30 | 89d77ef909b3:b4c75cda68c4 L1–2368 ce91c4d7fab5 |
| A/original_253 | 216/163/53/163 | 48/38/10/38 | fdcd684858e9:006814fab794 L1–1443 75d97f1dfac1 |
| B/original_253 | 216/163/53/163 | 48/38/10/38 | fdcd684858e9:dea43b0a4179 L1–1442 322e7f4f8954 |
| A/original_254 | 216/135/81/135 | 48/25/23/25 | bb1d67b47a45:c27b5e21bb43 L1–2804 d18be833abaf |
| B/original_254 | 216/135/81/135 | 48/25/23/25 | bb1d67b47a45:0884b986269f L1–2787 13ee5f4d0ec6 |
| A/original_255 | 216/143/73/143 | 48/26/22/26 | b4b1e59d86a4:2d9171234347 L1–2520 3edb5abb7209 |
| B/original_255 | 216/143/73/143 | 48/26/22/26 | b4b1e59d86a4:707b33e73e38 L1–2528 0536b2fe7f71 |
| A/original_256 | 216/166/50/166 | 48/36/12/36 | 4adde1f6674e:8ca2489000c4 L525–740 0f4900e38702 |
| B/original_256 | 216/166/50/166 | 48/36/12/36 | 4adde1f6674e:649f48f9a66f L528–743 341372548341 |
| A/original_257 | 288/267/21/267 | 48/40/8/40 | 6d8e66c01b2e:9e7373d949a6 L1517–1804 80ca45a91faf |
| B/original_257 | 288/267/21/267 | 48/40/8/40 | 6d8e66c01b2e:70e0e05dfe1b L1805–2092 6a1414829946 |
| A/original_258 | 240/183/57/183 | 48/33/15/33 | 27a59c9b4da0:9b314b0336a5 L241–480 8d16cadf71b9 |
| B/original_258 | 240/183/57/183 | 48/33/15/33 | 27a59c9b4da0:1e4787b3770e L556–795 b90e49455746 |
| A/original_259 | 240/118/122/118 | 48/25/23/25 | d868bdc308dc:0c48fcf23ad7 L1185–1443 62283809611c |
| B/original_259 | 240/118/122/118 | 48/25/23/25 | d868bdc308dc:800be8cddfab L1168–1426 a897b4122dc0 |
| A/original_260 | 280/202/78/228 | 56/34/22/38 | addbf1b71ada:995ee062c076 L1324–1603 b87064a683db |
| B/original_260 | 280/202/78/228 | 56/34/22/38 | addbf1b71ada:7769a681899e L1319–1598 ee3d287638c4 |
| A/original_261 | 264/188/76/188 | 48/34/14/34 | 4522ca84c753:9f061edb1190 L552–815 58efecd47ef5 |
| B/original_261 | 264/188/76/188 | 48/34/14/34 | 4522ca84c753:47709ba5c8e0 L706–969 8a6630150434 |
| A/original_262 | 280/261/19/261 | 56/52/4/52 | 9c2161d386f5:c9ae1acb2ba1 L1742–2040 696ead0b469a |
| B/original_262 | 280/261/19/261 | 56/52/4/52 | 9c2161d386f5:e920f3c98166 L1232–2341 1f04ecd05d58 |

原 177 个文书限定 ID 的证据类别为 95 个 EXPLICIT_OPEN、40 个 DIAGNOSIS_INFERRED、34 个 DIRECT_RETURN_WORDING、8 个 CURRENT_EXPLICIT_RETURN。原 112 门中，前 110 门在 87 个首对象，载有 1658 个字段；剥离 252–260 各一个后附字段，首序合计 1649 个。261 的 13 个首字段与 262 的 14 个首字段分门核对。U263-01 为第 113 个技术待证。

| 历史期 | 当期作者冻结 | 独审采纳 | 作者原窗 | 独审来源窗 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | d4b4805b5cd6:cbb2c3667c7d L3480 0f8c69a23cf9 | fb4ade2a42e6:5d0b2f18055f L311–473 30fd0336eb30 |
| 217 | 94/3/67/164 | 97/3/67/167 | aac6ed240413:522770f17858 L25 fabe5fb0a5c6 | 9f65da6ac127:9121304edeb8 L300–466 f311df14a706 |
| 218 | 97/3/68/168 | 100/3/68/171 | de0a3519c60a:34dcb3a025d1 L202 b58ed7be8cc4 | 4efb1ded810c:436d056b89aa L322–492 005b88ae156a |
| 219 | 100/3/69/172 | 103/3/69/175 | 10f03c00a907:299336a5d1dc L201 84b56fa6e192 | 4b8a76aaa23b:f2c41e3637b9 L254–428 d0759f4a8c69 |
| 220 | 103/3/70/176 | 106/3/70/179 | b66fb134d84a:43586e51f037 L33 5edff3a4e1f5 | 0de5284423b3:64be0b268f72 L371–549 678b918d5843 |
| 221 | 106/3/71/180 | 109/2/71/182 | 9810123f7254:1e92fd7efea2 L37 f3f44c2140ef | 2fd93f4a9be7:263cbabaad1c L373–554 b7ded3b833b3 |
| 222 | 109/2/72/183 | 111/1/72/184 | bff88e261b48:6162a2c185ce L39 9f5b3c1692c8 | d5076b113920:be1000e11558 L405–588 f5293da3885f |
| 223 | 111/1/73/185 | 112/1/73/186 | f87b6085b1a0:62bc7bbd29f8 L39 04eca9c3d612 | 030112e58c5a:5e9a02bd6940 L407–592 602f2ece3b94 |
| 224 | 112/1/74/187 | 113/1/74/188 | 1031eea0aeac:03eb91bfa6d5 L38 493a9a52dbae | f7e839029ad0:720915410e09 L425–612 7849ca1a2208 |
| 225 | 113/1/75/189 | 114/1/75/190 | edd14796a535:44f958b07364 L32 656724f3dfcd | 189fa8eb9d48:5e72aa415134 L469–658 82f9a78920e1 |
| 226 | 114/1/76/191 | 115/2/76/193 | 24f58445072b:bd9fe22ce6c9 L337 71a9aeea8e87 | f136ed264db4:c1926bb0d6ab L455–647 afdc4c48c5a5 |
| 227 | 115/2/77/194 | 117/1/77/195 | 4e2486c25b41:aea4ec745128 L380 051a86676eb5 | 9f45df56fa73:be16a45c9bb1 L410–604 26681aa606a5 |
| 228 | 117/1/78/196 | 118/3/78/199 | 653a77340578:3dd9c3427c38 L389 b5914c84958f | 4ebd588472de:06d5971f2012 L467–665 f73a1e97a9fe |
| 229 | 118/3/79/200 | 121/1/79/201 | bbab61ed8fc5:fd3b4d568a2e L396 81fb41c919ab | 4196f1a33f6c:2258dbcbfac9 L575–775 3719a2bd777e |
| 230 | 121/1/80/202 | 122/1/80/203 | a17d072bca0f:459cf9b5ac2b L401 383d4d3432e4 | cc53830f3725:b8d5866bdd9f L462–664 5b2a8e852744 |
| 231 | 122/1/81/204 | 123/1/81/205 | 93e971b89b89:9fb8afaa2820 L410 ab182cc5915d | eedaccd8a4c3:d450540538dd L451–655 40a74a984117 |
| 232 | 123/1/82/206 | 124/2/82/208 | 96d61c257a5b:850cb82bdc8b L30 18e456508cc2 | 54addc3422bf:f4a36b28a065 L586–793 4d45aebde0c2 |
| 233 | 124/2/83/209 | 126/1/83/210 | 1887885a9b4a:907ed5d9a69c L30 58a5cf816bbf | 32f69d0dab5a:21670cf4c61f L717–926 f5105615c567 |
| 234 | 126/1/84/211 | 127/1/84/212 | 18df5fdb3297:b7e19df11492 L32 12b2eafd074f | 5921852b2a59:0f10930d4173 L603–814 9d4a5afc33a2 |
| 235 | 127/1/85/213 | 128/0/85/213 | 86f1323a969d:6b8123553def L32 c9e87ccaef1a | 1f153e2b6b2f:c147150955a2 L552–764 b2544505da29 |
| 236 | 128/0/86/214 | 128/1/86/215 | 360b02f915bb:4ec1186c6baf L32 f3e354c5f107 | 1746af8b7482:a7d12dd6dbc3 L582–796 a504ad8b511c |
| 237 | 128/1/87/216 | 129/2/87/218 | e355cab05900:c0d0467dc143 L32 baa14fc630fe | 5c0d1e365d34:32db96860460 L631–848 af2f52412aa9 |
| 238 | 129/2/88/219 | 131/0/88/219 | 4d0667cc35aa:e52b0c25856c L7822 991235f908b9 | cbee12f2797d:ed77eb4c1c32 L635–853 0d1ffac59cab |
| 239 | 131/0/89/220 | 131/2/89/222 | 543c9318f48f:89b0ab70df72 L378 5f91016bc4c7 | 66a504e80238:72ff0816e4c4 L617–838 a6b187eb30f9 |
| 240 | 131/2/90/223 | 133/0/90/223 | d061f4e639bd:647877a061ad L404 3c4dc190c251 | 286e07656387:9e9a6d1b4485 L637–859 7d87803ae773 |
| 241 | 133/0/91/224 | 133/2/91/226 | 3dbc6507b24f:797d9ad2d5f1 L420 e922c412f1bf | 552830d984fc:ab2c0aa2b58f L603–828 0147aa53c4a1 |
| 242 | 133/2/92/227 | 135/1/92/228 | 5df11af3e106:b598ce42ceb0 L437 16449caf4703 | 06253f424db5:88e127c54bf8 L466–693 3214552cb49f |
| 243 | 135/1/93/229 | 135/2/93/230 | 248f7d64c185:7f0b35cc318a L485 a7d2da2b5386 | 041d0332cc3b:e3fec1f57ba6 L319–548 6b484be3a806 |
| 244 | 135/2/94/231 | 137/1/94/232 | 2e03e7f85cb8:7608a74ba5e8 L490 5b2d0b13fa21 | 4909d7899add:bee5d0f4515a L306–537 f3125764adbe |
| 245 | 137/1/95/233 | 138/3/95/236 | 65de55f7a5ef:9e9a2d64b995 L28 9dfb3dab8a9b | 05c34fc66ec7:79d6e7fabe27 L369–604 1c5ca520fb3b |
| 246 | 138/3/96/237 | 139/3/96/238 | ac55374e0122:e42c1a0a24d7 L38 ecfff98ed74d | 69bb35cdb2b7:1ce26bc394dd L377–614 0b97101361f9 |
| 247 | 139/3/97/239 | 142/1/97/240 | 2d007caa6834:d075ff8e0d87 L6507–6511 ff3f666d964f | 2d92b602ff1a:b7c6bb58f22e L342–581 fe4145249ed5 |
| 248 | 142/1/98/241 | 142/1/98/241 | 773ea4f31cef:78eadfdae6f5 L338–342 a13cdc7d1be1 | 22ba66977526:fdf994784d69 L378–618 b5ae005755cf |
| 249 | 142/1/99/242 | 143/1/99/243 | bd9bffee224a:80041aa1c29f L338–342 b350f26d5a7d | f21383539878:cea3062261ef L349–591 31941a5e7312 |
| 250 | 143/1/100/244 | 143/3/100/246 | 9bb78cf23db5:a4894c368943 L747–773 0df7c801d259 | 91e36d796a73:ea5c3bb6a5bf L381–626 f304cb965e7e |
| 251 | 143/3/101/247 | 145/3/101/249 | da8485a61841:b780abccb88e L460–464 aee311a9a05f | 23427e714412:3d62518a2c5c L353–601 7865292efb7d |
| 252 | 145/3/102/250 | 148/2/102/252 | 89d77ef909b3:e1b528266625 L395–397 54229ad84ea7 | 2c9f6ef2068c:97cb126e184f L361–612 b81ac34746f3 |
| 253 | 148/2/103/253 | 148/3/103/254 | fdcd684858e9:43c08a41257b L1456–1460 c2ff3aaa5813 | e0837647b02d:ba8eed7dcf0a L305–558 0be1f6f1360e |
| 254 | 148/3/104/255 | 150/3/104/257 | bb1d67b47a45:04b3cd391ee6 L27220–27224 eec0244ea64a | 3fbb4955681e:419a0ae6a55a L301–557 726b5b7163b7 |
| 255 | 150/3/105/258 | 151/4/105/260 | b4b1e59d86a4:218fecdbb8f0 L26581–26585 5edfcc43f109 | 22362563ee97:f0862c177dce L274–533 5f0c7604da2f |
| 256 | 151/4/106/261 | 153/3/106/262 | 4adde1f6674e:23173cb97657 L26108–26112 dbd581336c0a | b33d4ac74bd1:f3b1949a99cd L273–534 275d882c61f5 |
| 257 | 153/3/107/263 | 153/5/107/265 | 6d8e66c01b2e:e97715296c4f L587–591 b2639a9b170c | 9d7768a63e9a:3188adce5dae L360–624 23ba24708c10 |
| 258 | 153/5/108/266 | 156/5/108/269 | 27a59c9b4da0:2d9e4ed4b6ea L426 b3d63ca6199c | 245bc71e301a:c8d1915acd3d L557–825 ad4d657d47e7 |
| 259 | 156/5/109/270 | 157/4/109/270 | d868bdc308dc:7f3d2d1d8780 L427 96aab62455a3 | f908be6058f9:931b6dca7f92 L580–849 7ffc78ff774b |
| 260 | 157/4/110/271 | 157/7/110/274 | addbf1b71ada:d5ac81cbec04 L441–445 29aeaf239e61 | 1847ed96246d:71cd82e50906 L785–1059 6062084ff57a |
| 261 | 157/7/111/275 | 161/8/111/280 | 4522ca84c753:6cf9cb1fdc73 L363–366 e445f21ef611 | 2c2bee720590:4bcf530567a6 L126–130 03ab67fe058f |
| 262 | 161/8/112/281 | 166/11/112/289 | 9c2161d386f5:a1230dec4266 L461–464 7e1b5a3119d3 | AD262 L1095 879bdf35b6f7（冻结指向 L1093） |

216–261 各组已发表的采纳对照列与本次所列两组四数逐项核同。原载体的大段原窗是判定出处，部分没有直接连写四数的单行；逐期对照所用的列在 AD262 原表。247 的作者 P6 29/29/0、独审 29/28/1、正式子集 28/28/0 各按原版。262 原五阶段累计至 135 笔、12910 格、逐期去重 2582，个人可定位/组合/缺返为 94/1/40。本期 FIRST/D/T/E/M 五笔各取 86，新合计 140 笔、13340 格、逐期去重 2668，可定位/组合/缺返 99/1/40。作者 A/B/COMPARE 的 234/234/468 全取另列。

### 作者原签与本期门


| 作者阶段 | 真实签时 | 取样四数 | 样签 | 签前原返 | 规范/签件 |
| --- | --- | --- | --- | --- | --- |
| A | 2027-01-01T11:05:47.811688+08:00 | 234/125/109/125 | f1b61b369a7c | 289/290/2027-01-01T03:05:44.768Z/7ed6da9f231d | 18fb3315491d/59d931f320fb |
| B | 2027-01-01T11:05:53.819696+08:00 | 234/125/109/125 | 00f68275f0b8 | 299/300/2027-01-01T03:05:50.804Z/4d99a73e22d3 | 9a21df66c805/ff6ac579f0be |
| COMPARE | 2027-01-01T11:05:59.724185+08:00 | 468/250/218/250 | 2996de5d534c | 309/310/2027-01-01T03:05:56.880Z/3efd9aa1e037 | a75f355a31e6/0e2ae0af5866 |
| FIRST | 2027-01-01T11:06:05.808947+08:00 | 86/40/46/40 | 91a60fb258a5 | 319/320/2027-01-01T03:06:02.745Z/c00c7da1affa | a9bd4b22673c/5517f0cd8127 |
| D | 2027-01-01T11:19:30.633795+08:00 | 86/40/46/40 | 5301e0897bee | 575/576/2027-01-01T03:19:27.590Z/f8aac0614544 | 2af360e79ec1/5316b9799ef4 |
| T | 2027-01-01T11:19:37.225009+08:00 | 86/40/46/40 | fde35c98a2be | 585/586/2027-01-01T03:19:34.345Z/6624a2f836f0 | d164f5755788/bac6e4c75468 |
| E | 2027-01-01T11:19:50.139641+08:00 | 86/40/46/40 | 5364692769c2 | 605/606/2027-01-01T03:19:47.461Z/2bdc6ba16502 | 81e008e5b431/c3bc90be74c8 |
| M | 2027-01-01T11:20:18.328663+08:00 | 86/40/46/40 | e0a120013c4e | 629/630/2027-01-01T03:20:15.487Z/785492d68827 | f790cbae1cdc/cb9966a39d39 |
| M_FINAL | 2027-01-01T11:21:45.922780+08:00 | 86/40/46/40 | 5a2a57732740 | 653/654/2027-01-01T03:21:42.585Z/8df32674f070 | 49fd05f86378/b5db14d8c8f3 |

保留 MyOS2:263:U263-01。FIRST 在 COMPARE 后对 86 格及 15 项完整门签署，载荷 1567/1/0/0/0ac61d4e5c41，源序、两种签与原返有据。另授权同一活动构建、同次启动、原 boot_params、两计数/数组、填充者与消费者实访及盘/路径身份后，方可判实际采用。

本期作者 FIRST 的比较前序 a75f355a31e6，完整门 15 字段的物理签时为 11:06:05.808947，签前原返 319/320/03:06:02.745Z/c00c7da1affa。作者 G04 在发表之后另作回读。原门的真实机器、活动构建、设备身份及实际采用仍待另行授权的同次证物。

## 十一项原开放文书


**R255-02 · OPEN**　236–243 的 8×5 个签前个人原返仍缺。D 的 56 个公开原件可复开，244.FIRST 为组合返回，后日从公开件取样无法补这 40 个原事件。按期、阶段保留各自缺额。
限定 ID `CORE-KERNEL-PNP-RESOURCE-FLAGS-255::R255-02`。本次具名签于 2027-01-01T11:43:16.732289+08:00。

**R258-03 · OPEN**　17 组的 171 条可解析表行及 AD245.L225、AD246.L279/287 的三笔正文能复开。AD247 的 D00-247/245/246 正文仍须逐版挂原人、成员、时间与表签。仅指定三笔早期正文还不能证明各组完整。
限定 ID `CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258::R258-03`。本次具名签于 2027-01-01T11:43:16.732748+08:00。

**R261-03 · CLOSED**　E261.L292–303 的 T 入口、两张表的 44 行、22 个 E 案记录和双侧 132 个 E10/E11/E12 原格逐一对回类型、值及首因。C02 的两张表在 L810/835，A573–575、B727–729 的 E12 依次为 0x12345000、0x1FFC、true、false。
限定 ID `CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-03`。本次具名签于 2027-01-01T11:43:16.733074+08:00。

**R262-01 · CLOSED**　从 D262.L187411 的首序 14 项重组 3693/1/0/0/4b106199713a。I262 的原实签表区分 FIRST 02:53:49.067995 签两图 112 格，D 03:08:57.758680 首次含整门，03:12:41.361466 为之后说明。C332.L257 是设计，AD262 的独判在后。
限定 ID `CORE-KERNEL-SCREEN-INFO-FIELDS-262::R262-01`。本次具名签于 2027-01-01T11:43:16.733387+08:00。

**R262-02 · CLOSED**　专项以全 ID 对回 AD233.L169、AD234.L161，首诊原文分别载上海 11:21:53.568、12:12:35.502，原行签 1a38f388dd55、0c81a353e553。该专项确立毫秒，D 成员目录继承的批前日期仍只表示旧载体精度。
限定 ID `CORE-KERNEL-SCREEN-INFO-FIELDS-262::R262-02`。本次具名签于 2027-01-01T11:43:16.733689+08:00。

**R262-03 · OPEN**　冻结根核回 D245.L31、D246.L41、D251.L459、D252.L404、D253.L1461 五个空数组。250 六件按专名、同义文书、邻组与签尾复查，D250.L740 属前组，L2609 是尾签，AD250.L642 属后审。仍缺可明确归属于当期作者的原根。
限定 ID `CORE-KERNEL-SCREEN-INFO-FIELDS-262::R262-03`。本次具名签于 2027-01-01T11:43:16.733974+08:00。

**R262-04 · CLOSED**　D261.L1093–1107 整根 3312/15/0/0/307b0137f025，13 个有序字段逐项对应 L1094–1106，有序紧凑 JSON 加 LF 为 3204/1/0/0/09b655f747af。L1107 比较字段另存。
限定 ID `CORE-KERNEL-SCREEN-INFO-FIELDS-262::R262-04`。本次具名签于 2027-01-01T11:43:16.734263+08:00。

**R262-05 · CLOSED**　直接读取 A225 和 B225 各 27 格的 actual_tail、actual_head，并同候选和物理箭头分别核对。每侧 11 对有值、16 组双 null；S02.E1 为 [input,ready]，有序无尾短签 48ddcea195b0。
限定 ID `CORE-KERNEL-SCREEN-INFO-FIELDS-262::R262-05`。本次具名签于 2027-01-01T11:43:16.734545+08:00。

**R262-06 · CLOSED**　在 A232、B232 的五个原格先取 terminal，再取 value，两层类型、是否存在与无尾签逐个核同。值序 −22、null、9、null、−22；内值签 33f88a451fd4、74234e98afe7、19581e27de7c。每侧全 150/60/90/60，样 45/20/25/20。
限定 ID `CORE-KERNEL-SCREEN-INFO-FIELDS-262::R262-06`。本次具名签于 2027-01-01T11:43:16.734824+08:00。

**R262-07 · OPEN**　四件已补 C332.L111、134 并定位 C03；A/B 的 C_RULE、C_CASE 对应正确。D263.L50 的 T/E 项把 old_rule_key 写成 C332_CASE、old_case_key 写成 C332_RULE。T262.L32、E262.L33 是案窗 L136–161，T262.L51、E262.L52 是规则窗 L113–130。仍须把原键、原义逐件配正。
限定 ID `CORE-KERNEL-SCREEN-INFO-FIELDS-262::R262-07`。本次具名签于 2027-01-01T11:43:16.735106+08:00。

**R262-08 · CLOSED**　从 D262.L456–459、461–464 重取两组四数 161/8/111/280、161/8/112/281；T262 的 A2379/2384/2388/2396、B2404/2409/2413/2421 八行全值逐项核同。原阶段所签整件和旧样窗另留。
限定 ID `CORE-KERNEL-SCREEN-INFO-FIELDS-262::R262-08`。本次具名签于 2027-01-01T11:43:16.735393+08:00。

## 原闭项保全


**R254-02 · CLOSED_PRESERVED**　248 每侧 57 个原样，C07.E7/8/9/10/12 确实访问无值上游；该访问与获得值两列可分别重开。
限定 ID `CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254::R254-02`。本次具名签于 2027-01-01T11:43:16.735675+08:00。

**R255-01 · CLOSED_PRESERVED**　255 每侧 216 原样分别计输出有/空 143/73，首因有/空 73/143；每个格的两栏直接出自各侧。
限定 ID `CORE-KERNEL-PNP-RESOURCE-FLAGS-255::R255-01`。本次具名签于 2027-01-01T11:43:16.735955+08:00。

**R256-01 · CLOSED_PRESERVED**　AD255.L542 分隔行独列，L543–557 的 15 行均为署名数据，各有原窗。
限定 ID `CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256::R256-01`。本次具名签于 2027-01-01T11:43:16.736238+08:00。

**R257-01 · CLOSED_PRESERVED**　旧 fd 拒绝/调用格每侧 E12 的 24 样中 11 个 CALL、11 个负 int、2 个空；11 个 CALL 的三个参数各为 uint。
限定 ID `CORE-KERNEL-TASK-RLIMIT-VIEWS-257::R257-01`。本次具名签于 2027-01-01T11:43:16.736517+08:00。

**R257-02 · CLOSED_PRESERVED**　U252 首签前 23 项按序重组，含尾 7770/1/0/0/a7b95020c19f。后附字段和首序分别保留。
限定 ID `CORE-KERNEL-TASK-RLIMIT-VIEWS-257::R257-02`。本次具名签于 2027-01-01T11:43:16.736798+08:00。

**R258-02 · CLOSED_PRESERVED**　236 每侧 42 样的 20 个有值、22 个空、20 事件，保留 16 组类型组合与原序；V03.E1 的 terminal/value 短签 1c8008314dfe。
限定 ID `CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258::R258-02`。本次具名签于 2027-01-01T11:43:16.737079+08:00。

**R260-03 · CLOSED_PRESERVED**　保全 AD262 纠正的 C330 物理出处。对应已闭，于本期目录中保留其判次。
限定 ID `CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260::R260-03`。本次具名签于 2027-01-01T11:43:16.737365+08:00。

**R261-01 · CLOSED_PRESERVED**　T262.L2505 的五类声明/实参对应 ioport.h L125–127、pci.h L2802–2803、pci_regs.h L225–233。逐项按 AD262 的限定闭签保全。
限定 ID `CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-01`。本次具名签于 2027-01-01T11:43:16.737650+08:00。

**R261-02 · CLOSED_PRESERVED**　保全 AD262 对六项×259/260/261 三版共 18 条原签的复核，所载原表头、列和时刻各从当期原件取。
限定 ID `CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-02`。本次具名签于 2027-01-01T11:43:16.737935+08:00。

**R261-04 · CLOSED_PRESERVED**　保全 22 案每侧 E10/E11 的 44 格。28 实取、2 访缺、14 短路，C07.E10 低位清除与 bit1 结果可回原判。
限定 ID `CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-04`。本次具名签于 2027-01-01T11:43:16.738219+08:00。

**R261-05 · CLOSED_PRESERVED**　保全 time、直接 master 与历史 master 的 CF/PN 探针原判和 261 的 P6 13/13/0。
限定 ID `CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-05`。本次具名签于 2027-01-01T11:43:16.738504+08:00。

## 本次首次退件


**R263-01 · OPEN**　D263.L38 及 262 裁后四数的 origin 指 AD262.L1093 / I262.L993，实际是 API 取舍段。四数 166/11/112/289 在 AD262.L1095 / I262.L995，[93852,94332)，480/1/0/0/879bdf35b6f7。两处均须补正。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-01`。本次具名签于 2027-01-01T11:43:16.738791+08:00。

**R263-02 · OPEN**　M263 阶段六数缓存写栏为 null；正式勘误按同一计量位置给出 A/B/COMPARE/FIRST/D/T/E/M/M_FINAL 最近、峰值处 last 与 total 的 cache_write_input_tokens=0。可对回七个头部阶段、M 尾签和授权转交的 M_FINAL 身份。作者事后说明不改冻结原字节；需把修正值与同位计量指针入正式补证。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-02`。本次具名签于 2027-01-01T11:43:16.739074+08:00。

**R263-03 · OPEN**　A263.L250、B263.L1812 的 T03.t4.guard 匹配类 PCIX，selected_view 也写 PCIX；C333.L162、alternative_arms.PCIX.member、输出值及 T263.L50 均选 pci。保留原标签，另把被选 union 成员标明 pci；两侧已取四分量正确。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-03`。本次具名签于 2027-01-01T11:43:16.739361+08:00。

**R263-04 · OPEN**　E 的 48 条 T 组 PAIR.contract 等同 A 的键表，B 的原格还列 T_bytes。对实际访问 union 载荷的格，漏掉 C333.L171 的 B 侧字节底表。例 E263.L284 / B263.L1818 的 T03.t5，id 用 40–41、lun 用 42–49。须列每侧实际使用条款，或说明共同与本侧专用项。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-04`。本次具名签于 2027-01-01T11:43:16.739647+08:00。

**R263-05 · OPEN**　D263.L214–216 对 R260-01/02/03 的 author、native_ids、time 均空。AD260.L100 有实派独审 REVIEW-260 与本人原生身份，L1067/1068/1069 的独立首签为上海 20:23:56.416467、20:34:39.721188、20:36:34.466012。补三条原诊、本人和首签，保留原精度。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-05`。本次具名签于 2027-01-01T11:43:16.739931+08:00。

**R263-06 · OPEN**　D263.L216–218、220–221 的 latest_adopted_status 对五个已闭成员仍写 OPEN，同时 latest_262.status 写 CLOSED。前一列单独合计 161/16，AD262 裁后为 166/11。给冻结旧列标明所属期，当前列与相应签行逐一对正。保全旧版及原来的五笔闭签。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-06`。本次具名签于 2027-01-01T11:43:16.740211+08:00。

**R263-07 · OPEN**　API 候选 L9 指出 M263.L40 的前两项把 refs/remotes/origin/time 配到 2c2bee720590。本人复开 time=a039d9803ade，两路径当时均无树项；2c2bee720590 具两文件，原句字节与短签均对。须补实际分支与提交角色。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-07`。本次具名签于 2027-01-01T11:43:16.740496+08:00。

**R263-08 · OPEN**　API 候选 L10–11 指引。本席复开 T263.L25、M263.L55，另见 E263.L25/28 的 20 个案的共用 use 均只写 B，A 同案确有命名给值及覆盖。F 的按 r 定位见 C333.L132，标签两块起点见 L158，需把实际依赖的表头与数值窗配齐。L93 已含宽度小端，候选称 L91 的部分不采。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-08`。本次具名签于 2027-01-01T11:43:16.740777+08:00。

**R263-09 · OPEN**　API 候选 L12 指引。T263.L56 只有 E 文件入口，两张表在 L62–81、89–108 只列图行、四数、值或逻辑首因，缺各案 E 配对行/键及 B 侧实际坐标。例 B 表 Z03 的两个根在 z+D52、z+298，T06 在 r+39、r+42，原 B、E 均能取到。这些表位按 C333.L407 应可从 T 直接复开。
限定 ID `CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263::R263-09`。本次具名签于 2027-01-01T11:43:16.741061+08:00。

## D00 分组

各组成员真假按本次裁定，空组保留为空。第 263 批作者 D00 是空数组，本席另登的新组如下。

| 组 | 本次组判 | 逐成员真假 |
| --- | --- | --- |
| D00-245 | CLOSED_PRESERVED | {"R245-01":true,"R245-02":true,"R245-03":true} |
| D00-246 | CLOSED_PRESERVED | {"R246-01":true} |
| D00-247 | CLOSED_PRESERVED | {"R247-01":true} |
| D00-248 | EMPTY | {} |
| D00-249 | CLOSED_PRESERVED | {"R249-01":true} |
| D00-250 | CLOSED_PRESERVED | {"R250-01":true,"R250-02":true} |
| D00-251 | CLOSED_PRESERVED | {"R251-01":true,"R251-02":true} |
| D00-252 | CLOSED_PRESERVED | {"R252-01":true,"R252-02":true} |
| D00-253 | CLOSED_PRESERVED | {"R253-01":true} |
| D00-254 | CLOSED_PRESERVED | {"R254-01":true,"R254-02":true} |
| D00-255 | OPEN | {"R255-01":true,"R255-02":false} |
| D00-256 | CLOSED_PRESERVED | {"R256-01":true} |
| D00-257 | CLOSED_PRESERVED | {"R257-01":true,"R257-02":true} |
| D00-258 | OPEN | {"R258-01":true,"R258-02":true,"R258-03":false} |
| D00-259 | EMPTY | {} |
| D00-260 | CLOSED_PRESERVED | {"R260-01":true,"R260-02":true,"R260-03":true} |
| D00-261 | CLOSED | {"R261-01":true,"R261-02":true,"R261-03":true,"R261-04":true,"R261-05":true} |
| D00-262 | OPEN | {"R262-01":true,"R262-02":true,"R262-03":false,"R262-04":true,"R262-05":true,"R262-06":true,"R262-07":false,"R262-08":true} |
| D00-263 | OPEN | {"R263-01":false,"R263-02":false,"R263-03":false,"R263-04":false,"R263-05":false,"R263-06":false,"R263-07":false,"R263-08":false,"R263-09":false} |


## 交叉核对的归属与取舍

本席先独立形成技术通过、正式退件、七闭四开及六个新项的原判，原返 436/437/2027-01-01T03:38:17.228Z/070dbffd5cc0。随后读 X19 另行委托的 OpenAI Responses API 独审核对候选，内容签 b9407163250f，回执 fe6b8b4c6684，模型 gpt-6.2-astra / max。API 输入 72097、缓存命中 0、缓存写 72094、输出 24217（含推理 20032），合计 96314。费用估算 1.689644 美元，实扣未见。本席的读样和用量另计。

采纳候选 L9 的 ref 配对错误为 R263-07。采纳 L10、L11 的案用途和两处表头出处，并从 T/M 追至 E，列为 R263-08。L91 是标题，宽度与字节序在 L93，原窗已覆盖。采纳 L12 的 T→E 对读问题为 R263-09，实际根键从 B、E 复开。候选识别的 F03 宽乘积、T06 左至右传播等均按本人两图重算。候选 L78 合计 1362 字节；本人逐个重开 E 的 21 槽，原文相加为 1361 字节、23 LF、17 TAB。关于 262 四件的提示以本席 D.L50 及四个旧件取到的实键为准。候选未提供的旧史、两图原验和个人签署均由本人处理。作者事后勘误的 R263-01、02 以原件和允许转交的同位计量摘证核定，未打开他席原生日志。

## P1–P13 与独立签表


| 项目 | 本席核定 |
| --- | --- |
| P1 | 六件、原稿及拟交回摘要按公开字段检查。公开摘要使用短签。 |
| P2 / P6 | 21 个定义槽从 E 重开，与 H 宏行逐字核同，P6 21/21/0。 |
| P3 / P4 | 三版 ref、H/P/U 树项及 CF/PN 探针分列。两处开工原句的 ref 归属见 R263-07。 |
| P5 / P7 | 声明和普通给值各按其来源，真实构建和本次启动的盘归属仍待证。 |
| P8 | 原六件、原裁定和事后更正保留各自时间和字节。 |
| P9 / P12 | 限定阶段 2 的固定文本、普通值及文书核对。完整本机 P9 与项目运行 NOT_RUN。 |
| P10 | 468 格实算。有型值、首缺和访问边核同；T03 的 selected_view 单列 R263-03。 |
| P11 | 本席 28 项、13 段及同发三件有个人原返；作者本人的 G00 和 G04 分职。 |
| P13 | 下列各签均保留最近和峰值事件及当时累计，含 cache_write_input_tokens。 |

每笔签前重新打开已发表的 A、B 实件，单独取四案双侧 86 格，并另取当项原证。每个样本保留物理行、半开字节、原行签、类型、守卫、实访/已取/未访、实际箭头、终极首因、值及事件。相同内容的四案按样本内容签复用存储。每笔的原生返回和签署位置独立。样本内容签 d855e375049f。下表的时刻是本次实际签时。规范短签取排序键紧凑 UTF-8 JSON 不加尾 LF；签件短签取纳入规范签、按实际键序缩进二格并加 LF 的 UTF-8 原字节。

| 项与判定 | 本人签署时间 | 签前原生序/物理行/UTC/行签 | 原证数 | 原证集合签 | 规范/签件 | 计量 |
| --- | --- | --- | --- | --- | --- | --- |
| R255-02 OPEN | 2027-01-01T11:43:16.732289+08:00 | 534/535/2027-01-01T03:42:44.083Z/8e8e9e8699d2 | 203 | 16648d6a945a | d603a67ad83a/f742525280fe | P01 |
| R258-03 OPEN | 2027-01-01T11:43:16.732748+08:00 | 540/541/2027-01-01T03:42:44.086Z/348570df5ffc | 1480 | 12f6c4a49195 | f06ea2194d8f/35ba5420b03b | P01 |
| R261-03 CLOSED | 2027-01-01T11:43:16.733074+08:00 | 535/536/2027-01-01T03:42:44.084Z/f44c065b34f3 | 205 | 7adc98a2a2ea | 2c4407001cb6/ed553050249f | P01 |
| R262-01 CLOSED | 2027-01-01T11:43:16.733387+08:00 | 538/539/2027-01-01T03:42:44.085Z/0657781bb12c | 17 | ef4632eefa69 | 25f2bb2d090c/c1a279c90323 | P01 |
| R262-02 CLOSED | 2027-01-01T11:43:16.733689+08:00 | 543/544/2027-01-01T03:42:44.087Z/1d89bfdcc2f6 | 8 | be3db17e2408 | a6d053bfcaca/339898e824f4 | P01 |
| R262-03 OPEN | 2027-01-01T11:43:16.733974+08:00 | 545/546/2027-01-01T03:42:44.088Z/11bac0671e2f | 17 | 7545135aa2bd | 69ddffdcf10a/5f40c01b401f | P01 |
| R262-04 CLOSED | 2027-01-01T11:43:16.734263+08:00 | 546/547/2027-01-01T03:42:44.088Z/f03b03e5c76d | 20 | ea66deb481a6 | 915451f30bdf/429c5c8c0862 | P01 |
| R262-05 CLOSED | 2027-01-01T11:43:16.734545+08:00 | 536/537/2027-01-01T03:42:44.084Z/60cb0161bc19 | 57 | 6337d1963a1f | 5d271ecda571/709223125c69 | P01 |
| R262-06 CLOSED | 2027-01-01T11:43:16.734824+08:00 | 539/540/2027-01-01T03:42:44.086Z/34fa04b6611f | 13 | c87d577e0c68 | 56a4ad0d5c4e/2e6c6594517b | P01 |
| R262-07 OPEN | 2027-01-01T11:43:16.735106+08:00 | 544/545/2027-01-01T03:42:44.087Z/06bd9b625b5a | 33 | 5640935fd30b | 014dc235dcb3/e570dfbc9e3e | P01 |
| R262-08 CLOSED | 2027-01-01T11:43:16.735393+08:00 | 542/543/2027-01-01T03:42:44.087Z/264bb47ad594 | 15 | bfd95c1c73fc | 32b9798e5f26/44581b224389 | P01 |
| R254-02 CLOSED_PRESERVED | 2027-01-01T11:43:16.735675+08:00 | 541/542/2027-01-01T03:42:44.086Z/e2ebcb385ec8 | 117 | 7398a28b7552 | 5ae5694c1941/8a7e4978311e | P01 |
| R255-01 CLOSED_PRESERVED | 2027-01-01T11:43:16.735955+08:00 | 537/538/2027-01-01T03:42:44.085Z/e449bdb46b0e | 435 | 7ee9728ffac7 | 6809b8c2395a/53f00aa6f751 | P01 |
| R256-01 CLOSED_PRESERVED | 2027-01-01T11:43:16.736238+08:00 | 547/548/2027-01-01T03:42:44.088Z/26b83bf2843a | 19 | 7124005c7bcf | 9dbb6bea175c/7b833520e0d0 | P01 |
| R257-01 CLOSED_PRESERVED | 2027-01-01T11:43:16.736517+08:00 | 548/549/2027-01-01T03:42:44.088Z/1316d55da60f | 51 | d3b77cecaef6 | 99b497e6932d/d31f17c3981f | P01 |
| R257-02 CLOSED_PRESERVED | 2027-01-01T11:43:16.736798+08:00 | 549/550/2027-01-01T03:42:44.089Z/f5b00fd6bb3c | 4 | 24489cfd370c | 28fd3bf27ba2/46c7ae7d945e | P01 |
| R258-02 CLOSED_PRESERVED | 2027-01-01T11:43:16.737079+08:00 | 552/553/2027-01-01T03:42:44.089Z/2fbf59ca1cc5 | 87 | f2cc196d175b | 7b12036ce33c/23a7482b96c6 | P01 |
| R260-03 CLOSED_PRESERVED | 2027-01-01T11:43:16.737365+08:00 | 551/552/2027-01-01T03:42:44.089Z/dc5001197e8e | 2 | 3b93aa21e7c3 | c3d07a52f29e/4f0802258419 | P01 |
| R261-01 CLOSED_PRESERVED | 2027-01-01T11:43:16.737650+08:00 | 550/551/2027-01-01T03:42:44.089Z/2ca33482eeee | 2 | b0c095a69fb3 | 4111cf993aa1/a904f7e7005b | P01 |
| R261-02 CLOSED_PRESERVED | 2027-01-01T11:43:16.737935+08:00 | 556/557/2027-01-01T03:42:44.091Z/590b22a88c10 | 2 | 9ce36a9fc963 | 76cea2dadfc3/9c2d1f44d27f | P01 |
| R261-04 CLOSED_PRESERVED | 2027-01-01T11:43:16.738219+08:00 | 553/554/2027-01-01T03:42:44.090Z/e484df0350f1 | 2 | 38dfb3c00cbc | 5550243c3819/4e30435df970 | P01 |
| R261-05 CLOSED_PRESERVED | 2027-01-01T11:43:16.738504+08:00 | 554/555/2027-01-01T03:42:44.090Z/ddcb6f084c22 | 2 | 7e5cb5da3e7a | 6ad1c3b655ed/353a85645857 | P01 |
| R263-01 OPEN | 2027-01-01T11:43:16.738791+08:00 | 555/556/2027-01-01T03:42:44.090Z/99d9e9712dda | 5 | ae79a33cbd46 | cb4b642dae8b/52d62a1b6253 | P01 |
| R263-02 OPEN | 2027-01-01T11:43:16.739074+08:00 | 557/558/2027-01-01T03:42:44.091Z/ffaa3d86cd91 | 5 | 17b3b5aa119b | da38d1a82eb1/ef139e353662 | P01 |
| R263-03 OPEN | 2027-01-01T11:43:16.739361+08:00 | 558/559/2027-01-01T03:42:44.091Z/eed0cb65f036 | 6 | cb85b19e16e5 | 71d18efb7795/01ab65c9da3f | P01 |
| R263-04 OPEN | 2027-01-01T11:43:16.739647+08:00 | 559/560/2027-01-01T03:42:44.091Z/e59ca6412359 | 6 | 93c2932c5d71 | 05c18471e0e2/4dfe9cb6ed27 | P01 |
| R263-05 OPEN | 2027-01-01T11:43:16.739931+08:00 | 560/561/2027-01-01T03:42:44.091Z/8240b8002fda | 4 | 790df50aef6d | df97dd524553/b22b1efe10e9 | P01 |
| R263-06 OPEN | 2027-01-01T11:43:16.740211+08:00 | 563/564/2027-01-01T03:42:44.092Z/1135f8e0fadd | 4 | dbd892202c61 | 2651cf448ca3/ced487cbb24e | P01 |
| R263-07 OPEN | 2027-01-01T11:43:16.740496+08:00 | 561/562/2027-01-01T03:42:44.092Z/df4058dd526d | 4 | 822fe67ec5c0 | 6316adfb973e/e0501f343df9 | P01 |
| R263-08 OPEN | 2027-01-01T11:43:16.740777+08:00 | 562/563/2027-01-01T03:42:44.092Z/aa9d814dda28 | 10 | ea1d11a1ebb2 | ea9b1188f02e/52a30775b304 | P01 |
| R263-09 OPEN | 2027-01-01T11:43:16.741061+08:00 | 564/565/2027-01-01T03:42:44.092Z/b986abadedd3 | 7 | dce9ccc0dfab | 2816eb28d9f4/8abbce9ee222 | P01 |
| U263-01 AWAITING_AUTHORIZED_SAME_EVENT_EVIDENCE | 2027-01-01T11:43:16.741346+08:00 | 565/566/2027-01-01T03:42:44.093Z/e71b5c9b0d9b | 3 | a4627ef2789b | f02e49a1af60/caeaf2c8011e | P01 |
| TECH PASS_BOUNDED_SOURCE_MODEL | 2027-01-01T11:43:16.741629+08:00 | 567/568/2027-01-01T03:42:44.093Z/7bc28fc7e0b5 | 50 | aa2290f847d8 | 88d22c8914d5/feb9a20a2952 | P01 |
| FORMAL RETURN_DOCUMENTATION | 2027-01-01T11:43:16.741911+08:00 | 566/567/2027-01-01T03:42:44.093Z/95645062bfc5 | 50 | 66e103f57b82 | d5313423ab1b/8f7b10564c29 | P01 |
| D00-245 CLOSED_PRESERVED | 2027-01-01T11:43:16.742194+08:00 | 569/570/2027-01-01T03:42:44.094Z/937fb9c1d5b7 | 5 | 423561f1b1ff | e9b66ee103eb/c02114cc9f23 | P01 |
| D00-246 CLOSED_PRESERVED | 2027-01-01T11:43:16.742477+08:00 | 568/569/2027-01-01T03:42:44.094Z/ca5dddcf3586 | 5 | 247a95eed940 | 7c97aeb72da8/c56172b94c90 | P01 |
| D00-247 CLOSED_PRESERVED | 2027-01-01T11:43:16.742756+08:00 | 571/572/2027-01-01T03:42:44.095Z/2fb73aaac6ca | 5 | 0b9aa63193b2 | 315590c0bf25/74f015aab8de | P01 |
| D00-248 EMPTY | 2027-01-01T11:43:16.743034+08:00 | 573/574/2027-01-01T03:42:44.096Z/0995cbc23645 | 5 | 05ba112defc0 | 89a71842a232/a174731e0613 | P01 |
| D00-249 CLOSED_PRESERVED | 2027-01-01T11:43:16.743313+08:00 | 570/571/2027-01-01T03:42:44.094Z/9cba3953ecf5 | 5 | e0c095c2ec00 | bf5884f76ef1/5d197a2e6ecb | P01 |
| D00-250 CLOSED_PRESERVED | 2027-01-01T11:43:16.743590+08:00 | 575/576/2027-01-01T03:42:44.096Z/b8559fc0b6e6 | 7 | bfad5a49f182 | afdf565b0928/d83ecc104769 | P01 |
| D00-251 CLOSED_PRESERVED | 2027-01-01T11:43:16.743867+08:00 | 572/573/2027-01-01T03:42:44.095Z/e4c855309bcd | 5 | 332b21a3de9d | 6fd795501215/11c642947913 | P01 |
| D00-252 CLOSED_PRESERVED | 2027-01-01T11:43:16.744146+08:00 | 574/575/2027-01-01T03:42:44.096Z/be2890c012bf | 5 | 54ac2a86a111 | 128fb5e134c4/da0646b6ed39 | P01 |
| D00-253 CLOSED_PRESERVED | 2027-01-01T11:43:16.744427+08:00 | 576/577/2027-01-01T03:42:44.097Z/7855e80b8b62 | 5 | 12742466bf60 | ee006475ca98/673422b305b6 | P01 |
| D00-254 CLOSED_PRESERVED | 2027-01-01T11:43:16.744704+08:00 | 582/583/2027-01-01T03:42:44.099Z/1191d841b256 | 5 | 54d5ec479025 | d11026406727/1c126c1432cb | P01 |
| D00-255 OPEN | 2027-01-01T11:43:16.744980+08:00 | 581/582/2027-01-01T03:42:44.098Z/1839eac183ff | 5 | 0be4210b5111 | 04aa740dd67b/c99966eaf215 | P01 |
| D00-256 CLOSED_PRESERVED | 2027-01-01T11:43:16.745258+08:00 | 577/578/2027-01-01T03:42:44.097Z/73f5eeaa2563 | 5 | 3a1d6ee08857 | 816963b5ab3a/1ca7180fe1be | P01 |
| D00-257 CLOSED_PRESERVED | 2027-01-01T11:43:16.745535+08:00 | 579/580/2027-01-01T03:42:44.098Z/f583f3a3ad3b | 5 | 276a5923e91e | c7fd6e1740ce/73b3be4f708b | P01 |
| D00-258 OPEN | 2027-01-01T11:43:16.745809+08:00 | 578/579/2027-01-01T03:42:44.097Z/117d171f7488 | 5 | 0b9a03bab470 | f8990f040467/eec2022eeade | P01 |
| D00-259 EMPTY | 2027-01-01T11:43:16.746084+08:00 | 583/584/2027-01-01T03:42:44.099Z/c357952ecaeb | 5 | 814226270627 | 5cbc42570d22/857cf3738661 | P01 |
| D00-260 CLOSED_PRESERVED | 2027-01-01T11:43:16.746363+08:00 | 580/581/2027-01-01T03:42:44.098Z/8c8d8b5f287b | 5 | 4654e88aac8f | 342bb384f619/b69dc02532a7 | P01 |
| D00-261 CLOSED | 2027-01-01T11:43:16.746643+08:00 | 584/585/2027-01-01T03:42:44.100Z/227e234a2152 | 5 | 918978b443a2 | 99c85bf23b7e/7fc116b92321 | P01 |
| D00-262 OPEN | 2027-01-01T11:43:16.746920+08:00 | 585/586/2027-01-01T03:42:44.100Z/aa6b88c96837 | 4 | 703f098ccf23 | 31e470e68ec1/e1df9498a37e | P01 |
| D00-263 OPEN | 2027-01-01T11:43:16.747200+08:00 | 586/587/2027-01-01T03:42:44.100Z/65efa876106d | 1 | bd06eea87486 | 05688e1bd4a0/e13ba2ea6bef | P01 |

下列六数为输入、缓存命中、缓存写、输出、推理输出、合计。容量和计量依本人客户端实际返回；共享同次计量事件的签项使用同一栏。

| 计量 | 签前最近、该次六数及当时累计 | 截至签时最大单次输入、该次六数及当时累计 |
| --- | --- | --- |
| P01 | 600/601/2027-01-01T03:43:06.841Z/7f3ea880fd2a；单次 159920/159056/0/191/49/160111；累计 8927779/8527197/0/37218/6328/8964997；容量 258400 | 192/193/2027-01-01T03:28:54.438Z/bcdb570b97bc；单次 247263/238574/0/882/110/248145；累计 3964318/3716517/0/4928/693/3969246；容量 258400 |

限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。开放项 R255-02、R258-03、R262-03、R262-07、R263-01 至 R263-09。保留 U263-01。裁后 173/13/113/299。本席原稿由 X19 后续独立决定是否采纳。

## REPORT 正文实签

签前打开本人正文，含尾五数为 87060/720/0/0/6214ff18a2af。本段随签附于正文之后。

| 项 | 本人签时 | 签前原生序/物理行/UTC/原行签 | 四案样 | 直接证物数/签 | 规范/签件 |
| --- | --- | --- | --- | --- | --- |
| REPORT | 2027-01-01T11:46:58.896938+08:00 | 666/667/2027-01-01T03:46:45.589Z/744bf0f9d126 | d855e375049f | 51/596f2a295bdb | 3cd214a6f990/df7c0dfae169 |

REPORT 的 P13 最近事件为 665/666/2027-01-01T03:46:45.588Z/a8c9999b0ec1，当次 173897/172582/0/620/281/174517，累计 10427798/10013212/0/47292/8264/10475090。峰值事件 192/193/2027-01-01T03:28:54.438Z/bcdb570b97bc，当次 247263/238574/0/882/110/248145，当时累计 3964318/3716517/0/4928/693/3969246。
