---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X18
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X18（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/325-kernel-pnp-resource-flags-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/evidence.md
open_questions:
- R253-01 须给 AD254 的正式引文统计和双图全比各自直接消费的实句。
- R254-01 须从153件首诊与原签时序更正逐项明确 OPEN 的分类。
- R255-01 须使73个空格的成对首因可分别在 A、B 原图回读。
- R255-02 须给251五组原指纹及254历史执行引文计数各自完整的取数窗。
- U255-01 待另授指定活动构建和同次 PnP 描述符、完整 flags 及实际消费者证据。
followup_id: CORE-KERNEL-PNP-RESOURCE-FLAGS-255
role_instances:
  coordinator:
    task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
    canonical: MYOS2-A-X18
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2c02b-8c29-7b80-a5d7-970ebf83a075
    canonical: MYOS2-LEAD-002-CODEX-EXEC-115
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2c042-0891-7720-acd9-528c9b2dd123
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-255
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2c053-00f2-7c41-a1aa-744f61bc3a96
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-256
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-115
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-255
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-256
published_by: MYOS2-A-X18
reviewed_exec_short12: b4b1e59d86a4
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 53/53/0
independent_recheck_P6: 53/53/0
independent_report_sha256_short12: 65fe2987a67f
designed_contract_sha256_short12: 962f213241b2
D00:
- R253-01
- R254-01
- R255-01
- R255-02
closed_items:
- R254-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第255批独立技术裁定与主线采纳

第255批 PnP 资源标志独审，限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。18案双图432格，286有值、146空、286结果事件，四案96/52/44/52。P6 为53/53/0，另10个普通窗。R254-02签闭。R253-01、R254-01续开。首退 R255-01 双图成对首因的图别与 R255-02 历史执行件的样本指纹及引文计数窗。审后文档已闭151、开放4、技术待证105，共260。

MYOS2-A-X18 核同 325 号合同、执行提交 b4b1e59d86a4 六件、作者回读停笔和独审署名。采纳独审最终两员组签 18ab13e3feed 和正式裁定 98ce32fc1350。R254-02 已闭，R253-01、R254-01 续开，R255-01、R255-02 首退，三个集合依各自签署保留。技术结论限于普通给值，U255-01 待证。

MYOS2-LEAD-002-CODEX-EXEC-115 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8175337852)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-255 提交。MYOS2-A-X18 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-256 提交[后继合同](../326-kernel-pcie-ptm-clock-roles-contract.md)。

以下为独审原件，SHA-256 短12 为 `65fe2987a67f`。

# 第255批 PnP 资源标志独立复核

第255批 PnP 资源标志独审，限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。18案双图432格，286有值、146空、286结果事件，四案96/52/44/52。P6 为53/53/0，另10个普通窗。R254-02签闭。R253-01、R254-01续开。首退 R255-01 双图成对首因的图别与 R255-02 历史执行件的样本指纹及引文计数窗。审后文档已闭151、开放4、技术待证105，共260。

独审 MYOS2-LEAD-002-CODEX-REVIEW-255，原生任务 01a2c042-0891-7720-acd9-528c9b2dd123，本轮 01a2c042-1451-7ee3-90b7-09461c363add。派单可见 gpt-6.2-astra / max，仅现有订阅，后台认证 UNATTESTED。Owner 在 X18 的原轮 01a2bf23-8e6e-7c83-bd01-0322ee910370 授权251至260。X18 承担协调、采纳及串行发表。

## 冻结、实读及适用范围

按 §31 本人从原文读毕28项，16项项目规范、工作令至 L610、MA 1.1-r10.359 共用全文与配套及 Mne 局部。13次完整分段确认，末项读至 L572，个人读账短签 2d89d7479107。325合同记作 C325，254发表裁定为 AD254，内嵌独审为 I254，检查点为 K254。固定主线 3fbb4955681e，C325 的312行、AD254 的582行和 K254 的217行均与本人完整原生返回逐字节相同。I254 在 AD254.L90–582，内稿493行、139464字节、短签2c16d4aae240。C325 原生序119；AD254 分段序126、133、138、143、149；K254 在序149单独返回。恢复时已另核断点、最后完整返回及后决。

| 原件 | 仓库路径 | Blob 短12 | 字节／LF／CR／TAB／SHA-256 短12 |
| --- | --- | --- | --- |
| C325 | agent-workspace/lead/MYOS2-LEAD-002/325-kernel-pnp-resource-flags-contract.md | d9f0f3c469e2 | 38532/312/0/0/4b55e216e3c8 |
| AD254 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254-review.md | 419a0ae6a55a | 143939/582/0/0/595181221b0f |
| K254 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcix-read-split-limits254-reviewed-pnp-resource-flags255.md | f714849cee9c | 14897/217/0/0/89fb24b6a087 |

执行结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255，固定执行 b4b1e59d86a4。作者 MYOS2-LEAD-002-CODEX-EXEC-115，01a2c02b-8c29-7b80-a5d7-970ebf83a075，gpt-6.2-sol / max，UNATTESTED。作者首 G00 上海13:02:33，在其末段实读确认之后。X18 执行回读13:22:41，作者另轮本人 G04 2026-12-29T13:24:13+08:00，停笔13:24:27.209170，回执短签 fdededa111b6。旧树2854物件逐项保留，单父 bb1d67b47a45，只新增指定六件，合2860。

按实际字节对作者候选、冻结稿、检出、固定 Git、双方回读的活动与固定 Contents 及 API Blob。大件读取完整原字节。PR16 的 issue 评论92、reviews 1、行评0；PR17 为512、30、0，各类末页为空。两处正文 UTF-16 长度及正文／旧评论四字段指纹分别为65532、3c8e3dd980873053／71d0302504b29461与65507、e242a2cbaab799f2／ec09d7a2b89d0870。执行回读唯一正项942、零命中负项3685。逐页核得255作者标记恰一次。[PR17 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8175337852)

| 代号和实际文件 | Blob 短12 | 字节／LF／CR／TAB／SHA-256 短12 | 输入条目 | 作者署时（上海） |
| --- | --- | --- | ---: | --- |
| M · MANIFEST.md | 28d7aee3ae5c | 92713/1467/0/0/6041411c0505 | 19 | 2026-12-29T13:19:11.684780+08:00 |
| T · kernel-pnp-resource-flags.md | c6abba34ae83 | 62242/3491/0/0/33f58cd94a57 | 71 | 2026-12-29T13:17:13.076489+08:00 |
| A · facts-and-boundaries.yaml | 2d9171234347 | 293963/2520/0/0/3edb5abb7209 | 61 | 2026-12-29T13:06:28.944797+08:00 |
| B · kernel-pnp-resource-flags-paths.dot | 707b33e73e38 | 340257/2528/0/0/0536b2fe7f71 | 61 | 2026-12-29T13:06:33.419862+08:00 |
| D · deferred-findings.yaml | 218fecdbb8f0 | 3103112/29132/0/0/4003c5ec14f2 | 265 | 2026-12-29T13:16:06.480533+08:00 |
| E · evidence.md | ef1dfbefb283 | 365314/5876/0/304/2c60b728b35e | 85 | 2026-12-29T13:17:57.942756+08:00 |

六件4257601字节。M 回开另五件、署时与合计；T 核18行选择和两侧216对原行；A 核输入、定义和216个 YAML 原格；B 逐箭头读取定义和 DOT 引号内外的载荷；D 实开历代首次版本、原键及补证；E 核逐字引证与两侧成品位置。P1 在原字、解码、摘要、文件名核查。P3/P4 固定 H 为 mykernel/include/linux/kernel/ioport.h，V 为 mykernel/lib/printf/vsprintf.c，三版本两 Blob 均为4a2ac2f58b56、7a3786ed49c0。完整 ref 对应 refs/remotes/origin/time @ a039d9803ade、refs/remotes/origin/master @ 265f8a5a04cd、refs/heads/master @ e8e60cd19540。前两者的编译选项和 panic 探针均为 L41/cbbe2a0a6613、L79/fbc05cdd7f27，历史 master 为 L40/c507a180ec1d、L79/274d8814828a。33个 PnP 宏名在上述每棵内核树恰各一处，均在 H。固定 e0837647b02d 的260份既发编号合同复搜这33个整词为零。

## 引证与普通值

P2/P6 按六份实际原稿从标签向定义回查。53个候选均在 E，Q01 在 struct resource 的类型定义内，Q02–Q53 各在本宏定义内。O01–O10 作普通语境，O08–O10 涉及的类型帮助及显示入口是注释。每窗比对版本、定义及原字、半开段、LF/CR/TAB 和指纹。六件正式槽计数依表序0/0/0/0/0/53。

| 槽 | 定义或语境 | 固定源行 | 原字节／LF／CR／TAB／短签 |
| --- | --- | --- | --- |
| Q01 | resource.flags | H.L27 | 24/1/0/4/b345ace5280b |
| Q02 | IORESOURCE_BITS | H.L38 | 65/1/0/8/4046ea2852e7 |
| Q03 | IORESOURCE_TYPE_BITS | H.L40 | 64/1/0/6/ce35fc361827 |
| Q04 | IORESOURCE_IO | H.L41 | 63/1/0/8/e0ac6250c9d0 |
| Q05 | IORESOURCE_MEM | H.L42 | 40/1/0/7/9a8d964546f3 |
| Q06 | IORESOURCE_REG | H.L43 | 63/1/0/8/3a09b3665954 |
| Q07 | IORESOURCE_IRQ | H.L44 | 40/1/0/7/7581fd36522c |
| Q08 | IORESOURCE_DMA | H.L45 | 40/1/0/7/29f8ca13ca70 |
| Q09 | IORESOURCE_BUS | H.L46 | 40/1/0/7/aa0f21868f92 |
| Q10 | IORESOURCE_PREFETCH | H.L48 | 66/1/0/7/fc7b12c3a353 |
| Q11 | IORESOURCE_READONLY | H.L49 | 44/1/0/6/021b0a092745 |
| Q12 | IORESOURCE_CACHEABLE | H.L50 | 44/1/0/5/0e295d82f1a3 |
| Q13 | IORESOURCE_EXT_TYPE_BITS | H.L61 | 77/1/0/5/399c588853cf |
| Q14 | IORESOURCE_SYSRAM | H.L62 | 70/1/0/7/3c35669ff4f8 |
| Q15 | IORESOURCE_SYSRAM_DRIVER_MANAGED | H.L65 | 89/1/0/3/8fec59ef81c6 |
| Q16 | IORESOURCE_SYSRAM_MERGEABLE | H.L66 | 80/1/0/5/d9d9f1b7f1aa |
| Q17 | IORESOURCE_DISABLED | H.L70 | 44/1/0/6/3a8bf3b049c2 |
| Q18 | IORESOURCE_UNSET | H.L71 | 71/1/0/7/3b767d8b1ad0 |
| Q19 | IORESOURCE_BUSY | H.L73 | 84/1/0/8/ff39be9fc9ae |
| Q20 | IORESOURCE_SYSTEM_RAM | H.L76 | 67/1/0/3/8c17c4f9ff22 |
| Q21 | IORESOURCE_IRQ_HIGHEDGE | H.L79 | 41/1/0/3/651f784c701c |
| Q22 | IORESOURCE_IRQ_LOWEDGE | H.L80 | 40/1/0/3/58501eb7322c |
| Q23 | IORESOURCE_IRQ_HIGHLEVEL | H.L81 | 41/1/0/2/da7d7e5a42a2 |
| Q24 | IORESOURCE_IRQ_LOWLEVEL | H.L82 | 41/1/0/3/7895260d0f35 |
| Q25 | IORESOURCE_IRQ_SHAREABLE | H.L83 | 41/1/0/2/570cc362b6c2 |
| Q26 | IORESOURCE_IRQ_OPTIONAL | H.L84 | 41/1/0/3/6c010ddd7f2a |
| Q27 | IORESOURCE_IRQ_WAKECAPABLE | H.L85 | 43/1/0/2/3bb401cb6154 |
| Q28 | IORESOURCE_DMA_TYPE_MASK | H.L88 | 41/1/0/2/0d870a1e5cf6 |
| Q29 | IORESOURCE_DMA_8BIT | H.L89 | 38/1/0/4/563c8ef3d8fe |
| Q30 | IORESOURCE_DMA_8AND16BIT | H.L90 | 41/1/0/2/7bee85f21e4c |
| Q31 | IORESOURCE_DMA_16BIT | H.L91 | 38/1/0/3/34ea3c6e04d2 |
| Q32 | IORESOURCE_DMA_MASTER | H.L93 | 39/1/0/3/41e0ef560a11 |
| Q33 | IORESOURCE_DMA_BYTE | H.L94 | 38/1/0/4/9d25089093d3 |
| Q34 | IORESOURCE_DMA_WORD | H.L95 | 38/1/0/4/a87f9338f1db |
| Q35 | IORESOURCE_DMA_SPEED_MASK | H.L97 | 42/1/0/2/97eb5fd9d76a |
| Q36 | IORESOURCE_DMA_COMPATIBLE | H.L98 | 42/1/0/2/7ef37126d9cf |
| Q37 | IORESOURCE_DMA_TYPEA | H.L99 | 38/1/0/3/70f8d197c2e5 |
| Q38 | IORESOURCE_DMA_TYPEB | H.L100 | 38/1/0/3/e4f756e3ec75 |
| Q39 | IORESOURCE_DMA_TYPEF | H.L101 | 38/1/0/3/26cfecc1dedd |
| Q40 | IORESOURCE_MEM_WRITEABLE | H.L104 | 72/1/0/3/7de38f2b2e9f |
| Q41 | IORESOURCE_MEM_CACHEABLE | H.L105 | 73/1/0/3/828925aff989 |
| Q42 | IORESOURCE_MEM_RANGELENGTH | H.L106 | 77/1/0/3/96826e7f284b |
| Q43 | IORESOURCE_MEM_TYPE_MASK | H.L107 | 41/1/0/2/b608b019eb03 |
| Q44 | IORESOURCE_MEM_8BIT | H.L108 | 38/1/0/4/eb7aebdc28b6 |
| Q45 | IORESOURCE_MEM_16BIT | H.L109 | 38/1/0/3/0bb1119201fe |
| Q46 | IORESOURCE_MEM_8AND16BIT | H.L110 | 41/1/0/2/00fc971adf6b |
| Q47 | IORESOURCE_MEM_32BIT | H.L111 | 38/1/0/3/f9c294ee80e8 |
| Q48 | IORESOURCE_MEM_SHADOWABLE | H.L112 | 75/1/0/3/53ee1720506a |
| Q49 | IORESOURCE_MEM_EXPANSIONROM | H.L113 | 44/1/0/2/3caa7824f7fa |
| Q50 | IORESOURCE_MEM_NONPOSTED | H.L114 | 41/1/0/2/75cf079b2eb4 |
| Q51 | IORESOURCE_IO_16BIT_ADDR | H.L117 | 41/1/0/2/9bc0a77e662f |
| Q52 | IORESOURCE_IO_FIXED | H.L118 | 38/1/0/4/1e67bfce8247 |
| Q53 | IORESOURCE_IO_SPARSE | H.L119 | 38/1/0/3/a37691187e43 |
| O01 | 非汇编条件与声明 | H.L12–18 | 220/7/0/13/1ba3f77b7b95 |
| O02 | 作者对标志和展示的注释 | H.L32–37 | 158/6/0/6/0a476154ce45 |
| O03 | PnP IRQ 标题 | H.L78 | 47/1/0/1/8385598b9ce3 |
| O04 | PnP DMA 标题 | H.L87 | 47/1/0/1/b94a58df6efc |
| O05 | PnP 内存标题 | H.L103 | 54/1/0/1/665e61720e21 |
| O06 | PnP I/O 标题 | H.L116 | 47/1/0/1/4a319c9554eb |
| O07 | PCI ROM/普通 PCI 使用例 | H.L121–127 | 416/7/0/18/6a2fbf9399d1 |
| O08 | 注释中的类型帮助函数 | H.L225–232 | 274/8/0/10/1e7d1ea06ff2 |
| O09 | 注释中的资源显示分支 | V.L1020–1039 | 729/20/0/33/f815ad1b859e |
| O10 | 注释中的 R/r 格式入口 | V.L2315–2317 | 83/3/0/4/e2976bfbcec9 |

P5/P7/P8/P10。模型给定8位字节、32位 int 和 unsigned int、64位 unsigned long。用所选视图的整字 F 与 0x1f00 求精确类型，0300 为 REG。BUS、REG、OTHER 跳过 P，IO/MEM/IRQ/DMA 才读取 P；非 PnP 和缺来源分别处理。低八位先有数值，随后按来源取位。0x80000000 的字面类型为 unsigned int，转换到 unsigned long 保留 b31。IRQ 位0–6各自为布尔；DMA 宽码3是可求值的未命名码，8+16 是离散能力名；内存宽码与其六个低位标志分列；I/O 取低三位。IRQ、DMA、MEM、IO 用于残位的低部掩码依次7f、df、ff、07。整字六标志按 b13、14、15、28、29、31；仅 MEM 再查 b24，真时查 b25、26。

双图分别用各自18份输入和12条定义重算。逐格核主方向、有序依赖、访问值、实际类型和单位、首空与传播、未访、结果事件。两侧各216/143/73/143，样各48/26/22/26。每侧540个有序步骤中实得309、守卫不符74、未访140、访空17；显式给值实取48、未访4、访空2，未选视图字段引用432。每侧90个静态类型关联。由槽、案、边独立重算所有来源类别，与 E 的反向索引对照。B 的载荷半开窗含外层字符串引号，反转义后再解 JSON；A 按 YAML 实际类型复开。C02/C11/C18 的低字节均 a5，分别产出 IRQ、I/O、DMA。C06 宽码3与残位20，C08 的低位可写与整字只读并存；C12 的缺 P 未访，C16 实访 P，C17 首缺 F。

| 案／视图 | 来源及整字 | 类型／布局 | 分组有值边 | 残位 | RAM | 单图有值／空 |
| --- | --- | --- | --- | --- | --- | --- |
| C01/V0 | PNP / 00000400 | 1024/IRQ / IRQ | E06 0/0/0/0/0/0/0 | 00 | NOT_MEM | 9/3 |
| C02/V1 | PNP / 800004a5 | 1024/IRQ / IRQ | E06 1/0/1/0/0/1/0 | 80 | NOT_MEM | 9/3 |
| C03/V0 | PNP / 00000800 | 2048/DMA / DMA | E07 0/8/0/COMPATIBLE/0/0/0 | 00 | NOT_MEM | 9/3 |
| C04/V1 | PNP / 100008cd | 2048/DMA / DMA | E07 1/8+16/3/F/1/1/0 | 00 | NOT_MEM | 9/3 |
| C05/V0 | PNP / 0000089e | 2048/DMA / DMA | E07 2/16/2/B/1/1/1 | 00 | NOT_MEM | 9/3 |
| C06/V1 | PNP / 20000863 | 2048/DMA / DMA | E07 3/UNNAMED_3/1/A/0/0/0 | 20 | NOT_MEM | 9/3 |
| C07/V0 | PNP / 01000200 | 512/MEM / MEM | E08 0/8/0/0/0/0/0/0 | 00 | SYSTEM_RAM/0/0 | 9/3 |
| C08/V1 | PNP / 8700c2ff | 512/MEM / MEM | E08 3/32/1/1/1/1/1/1 | 00 | SYSTEM_RAM/1/1 | 9/3 |
| C09/V0 | PNP / 00002210 | 512/MEM / MEM | E08 2/8+16/0/0/0/0/0/0 | 00 | MEM_NO_SYSRAM | 9/3 |
| C10/V1 | PNP / 00000208 | 512/MEM / MEM | E08 1/16/0/0/0/0/0/0 | 00 | MEM_NO_SYSRAM | 9/3 |
| C11/V0 | PNP / 000001a5 | 256/IO / IO | E09 1/0/1 | a0 | NOT_MEM | 9/3 |
| C12/V1 | ? / 000003a5 | 768/REG / NO_PNP_LAYOUT | ∅ | ∅ | NOT_MEM | 7/5 |
| C13/V0 | ? / 000010a5 | 4096/BUS / NO_PNP_LAYOUT | ∅ | ∅ | NOT_MEM | 7/5 |
| C14/V1 | PNP / 000005a5 | 1280/OTHER / NO_PNP_LAYOUT | ∅ | ∅ | NOT_MEM | 7/5 |
| C15/V0 | PCI / 000002a5 | 512/MEM / OTHER_ORIGIN | ∅ | ∅ | MEM_NO_SYSRAM | 7/5 |
| C16/V1 | ? / 000004a5 | 1024/IRQ / ∅ | ∅ | ∅ | NOT_MEM | 6/6 |
| C17/V0 | PNP / ? | ∅ / ∅ | ∅ | ∅ | ∅ | 1/11 |
| C18/V1 | PNP / 000008a5 | 2048/DMA / DMA | E07 1/8+16/2/B/1/0/0 | 20 | NOT_MEM | 9/3 |

## 既有补证及当期首诊

**R253-01 续开。** 四组历史外层／内稿的 Blob 依次 c147150955a2/a0c5c2dec01d、ed77eb4c1c32/9c528ffcb16c、9e9a6d1b4485/11b91111cbf7、fdf994784d69/be16d6747d0c。重查216–253共38期及21个内嵌统计窗、D254对AD253的260笔明示用途。序259已经从 AD253.L248 的单 LF 改为 L247／I253.L160，384/1/0/0/241186430c62。源句逐字给出 R253-01=false。输入和消费同窗，旧空行只作纠正对照。新增 AD254 外层 Blob 419a0ae6a55a，内稿 Blob 85f86a4534ff，真实统计外 L301–557 对内 L212–468。

C325.L261–263 还要求核新增发表件的每个具名用途。D.L11752、28850 的“254 引文与普通定位实计”指 AD254.L147–154，只含 Q01–Q08，531/8/0/0/c07b38bddc27。真正给出两份41/41/0及另14窗的是 AD254.L143／I254.L54，397/1/0/0/8e75a831f948。D.L11738、29119 的“作者与独审全格比对”指 AD254.L224–229，482/6/0/0/9a9f8477b954，只有 C12–C17。全比方法与单图216/135/81/135见 AD254.L205／I254.L116，536/1/0/0/0db5d7e17da5。须将 D 的输入、两处消费和 E 的补证结论逐键复开到实句。

**R254-01 续开。** 151个旧 first_status 的145/3/2/1个原值仍可复开，加本期承接的两条首诊合153笔。R181-01 在09e2f34ac907.L192 明载 OPEN；R251 两项在23427e714412.L319、335 明载 OPEN。已闭项维持各自原判。D、E 本期给105项逐项明文、46项文字诊断、2项独立成员签。逐一回首版时，在所谓文字诊断中找到下列明确的逐项判决。

| 首次成员 | D255 行 | 实际首版／判决行 | 原行短签与署时证据 |
| --- | ---: | --- | --- |
| R243-01 | 28163 | 041d0332cc3b.L551 | b9f9239ff4ed · 2026-12-27T16:41:46.210754+08:00 · 六列共 230 个限定 ID。R242-01 OPEN，R243-01 OPEN。D00-242 OPEN，D00-243 OPEN。公开审后四数 135/2/93/230。 |
| R249-01 | 28170 | f21383539878.L604 | 58c63a43ad54 · 2026-12-28 01:57:29.945274 · ／ R249-01 OPEN／56f88fdd0e1f ／ 2026-12-28 01:57:29.945274 ／ 701/702/2026-12-27T17:57:18.940Z/aafc971d6ce7 ／ 143330/141196… |
| R250-01 | 28171 | 91e36d796a73.L640 | 1730d7a349ed · 2026-12-28T09:54:11.852378+08:00 · ／ R250-01 OPEN ／ 2026-12-28 09:54:11.852378 ／ bf9bc443cd2d ／ 711/712/2026-12-28T01:54:03.830Z/1790a78a5391 ／ 185763/1855… |
| R250-02 | 28172 | 91e36d796a73.L641 | cce130810bf0 · 2026-12-28T09:54:23.521143+08:00 · ／ R250-02 OPEN ／ 2026-12-28 09:54:23.521143 ／ b3a406d14833 ／ 718/719/2026-12-28T01:54:11.868Z/006a490f70c5 ／ 185940/1857… |

R249-01 原签56f88fdd0e1f，R250-01/02 原签 bf9bc443cd2d、b3a406d14833。R243-01 的首版统计语句同样点名 OPEN。D255 的这四项都写 literal=null，E.L5864沿用这组分类。另见 R247-01 的 D.L28169 给足时刻却留 time_source 空；首版2d92b602ff1a.L187 保留实际时分秒，日期可结合该版署日。判闭需逐项从具名原件区分明载状态、单签、集合和归类，按当时可见精度记时，再由实际后判和 D 定稿回查。

**R254-02 CLOSED。** 从 D254 输入223和历史消费回到固定执行773ea4f31cef 的 A248，Blob a9a9365af4a4。旧 L416–699 只有251/150/101/150。当前 D 的输入与直接消费均指 L416–700，[6872,476225)，469353/285/0/0/8df72abbb9c1。C18.E14／L700 为[474389,476225)，1836/1/0/0/be8c756c819d，output=null、0事件；先缺 E05，根为 F0 的 PC 标量凭据缺项。L701 是汇总。全数252/150/102/150；C02、04、07、10 为56/43/13/43。66组均按老版实际事件字段和当期规定样从实格重解，以 case/edge 查唯一性、坐标及末格。旧64组10230/6366/3864/6510，样2622/1738/884/1814；新增254两图432/270/162/270，样96/50/46/50。合10662/6636/4026/6780与2718/1788/930/1864。223两原图及224的两份纠正各自独立计入。

**R255-01 首退 OPEN。** C325.L255要求 E 分别以两张定稿图的实际坐标核对首空链。E.L5637–5856 的 paired_cells 为每对给 A、B 行和各自载荷，但共用 first_cause，payload_match=true。每侧143个有值格的首因都是 null。73个空格分别含56条守卫首因、17条访空或传播首因。共有字段中这73个根均带 A 限定键，同 B 实物逐笔不相等。例 E.L5647／A.L2294／B.L2404 的 C01.E07 为布局守卫；E.L5825／A.L2487／B.L2377 的 C16.E05 为 V1.P；E.L5844／A.L2507／B.L2525 的 C17.E12 从 E03 经 E02 传到 V0.F。以 C17 为例，E 给 A.inputs.C17.views.V0.F、A.cells.C17.E03/E02，而 B 原字三处均带 B。当前 E 只说明解码方法。需分别存本图键，或声明可逆的中性表示、把各侧 root 与 via 按原坐标还原；再逐格核两侧73个首因、143个空首因及匹配位。两图自身的值、步序和空因均已直接复算一致。

**R255-02 首退 OPEN。** C325.L279 要求分列各期执行件的实计、原样和真实签。D.L28628–28632 对251五次各96格给出指纹，输入和直接消费均只指 D252 的坐标表 L1345–1349。坐标能逐项重数，取数时刻与原指纹另在同版89d77ef909b3 的 L1338–1342。

| 251签前样 | 指纹所在 D252 行／行短签 | 96格坐标所在 D252 行／行短签 | 原取数指纹 |
| --- | --- | --- | --- |
| FIRST | 1338/32d52ce39e95 | 1345/083716294b0b | d16068fd5bd0 |
| D | 1339/8ce95cb590e6 | 1346/9128033f70a4 | e8f6792b62a6 |
| T | 1340/ccb677466648 | 1347/2245db80d6ce | d32ef31173d2 |
| E | 1341/0e213235b453 | 1348/3ca28cbe3af0 | 1f3e488717a5 |
| M | 1342/c5267d9bd1e4 | 1349/c77c4531d15a | d9b77bfeb237 |

另有 D.L26440、28869 的“41正式与14普通段”，指执行 bb1d67b47a45 的 E254.L5189–5641，[76494,92860)，只覆盖40个正式标签。首个 Q01 标签在 L5187，[76413,76489)，76/1/0/0/364d1fc96c2e；L5189 是宏的引文字面。E254全件正式数确为41。此项核执行件样本和标签，R253-01 核发表裁定的内外语义。须同时给五次样本的原键坐标与签时指纹窗、将 E254 计数窗扩至首个标签，并在输入与直接消费内复核95次签前样、247–254的历史 P6。

**D00。** 252作者原冻 []，首判两员 false，单签3a12a56f5ea8/dad8a388982d，组08f981e2ff32。253续开两员61906dcc144e/358d37190638，组d4d606ae977e；254两员签闭 cabdfd3b4e81/4a93d2f3ff3b，组faed8859d115。维持已闭。253作者原冻 []，I253 的 R253-01=false/c3fe5efc52ba，组738e3bb5b847；I254 续开7a22753ceef8，组c0e527ebd871。254原冻 []，首判 R254-01=false/65c32673e911、R254-02=false/fc7c69be7f75，组9c5fe4385905。255作者原冻 []。

| 本次集合 | 按原序重开所得成员、值／规范签／签件原字短签 | 有效组签 |
| --- | --- | --- |
| D00-253 | R253-01=false/23b849b5c69c/edc3bbc6984a | f09b223979a2 |
| D00-254 | R254-01=false/7b6f1c6d5c63/7b201dda390f，R254-02=true/1dfe4618a1e5/d70542cc111e | 32c60b6a613c |
| D00-255 | R255-01=false/64c452c5d34b/bcde9c4653a0，R255-02=false/bc41409f5960/6223d12522a6 | 18ab13e3feed |

245三成员、246及247各一、248空组、249一、250及251各两的已决状态均按原账延续。255的第一份一员组签形成后又发现执行件计量窗问题。其初次个人取证附件缺少所读目标明细，随后重新打开六处来源并取新样，重新签成员、两员组及正式裁定。各时点分列于末表，最终两员组18ab13e3feed，正式裁定98ce32fc1350。

## 技术待证与历期原账

216–254共39期，分别回开执行冻结字段和当时具名审后表。254作者148/3/104/255，审后150/3/104/257。255作者150/3/105/258，独审后151/4/105/260；D00独立列签。217原首 G00 早于规约末段确认，218起保持先完成本人实读再取首 G00。247原作者29/29/0、独审29/28/1、正式子集28/28/0；248–254分别36、22、16、9、31、19、41个正式窗，均同数回证、降级0；普通窗依次1、2、2、11、14、10、14。245–254独立全比128、504、448、504、432、432、432、432、432、432。236–254签前样95次8910格。255作者先比较432格，FIRST、D、T、E、M 各新取96格，签前共912格，另一次提前打开的96格未作正式签样。

81个首次执行版本、104个原技术根，与153个文档项一一对回首次发表和前判。实开父树核首版缺位，逐根取根键、1485个直接字段的原字、类型和完整节点值。1482个首笔字段，U252/253/254各附后加短签；371个原序判据中13个较大的关联对象以类型及规范摘要引用，已回到同节点完整比对。旧门与当前 PnP 归属有94个独立、10个有条件共用身份、0个等价，两方向均不足以判闭。U217/253/254 各需自己的 PCI 头或能力及实际消费者，U227 只在固件范围确属同一区间时可共用身份，U218/252 的 FAT 证据独立。

MyOS2:255:U255-01 在 D.L26722–26860 首签，原作者13:10:09.274711，剔除后附短签按原字段顺序、两空格缩进和一个 LF 复得原收据3821字节、fb3dcdc421e3。待 Owner 另授指定活动构建及非敏感只读材料，把同次 PnP 描述符身份、完整 resource.flags 原字与类型、实际解释者、字段和结果归属于同一实例。真实设备采用阻断，普通给值已验。

### 逐项六列

按 AD254 六列原账的257个限定 ID 逐一读原行，另加 U255-01 及本席两项首诊，合260。表中“首版”版本可按 D 的同 ID 首次出处取仓库路径及 Blob，L 属该首版；AD254.L 属3fbb4955681e，D.L 属 b4b1e59d86a4。每个 U 的旧证门仍独立阻断原题的实际采用，当前仍缺前段列明的同次 PnP 原证。

| 限定 ID | 首诊及最近处置 | 原署人、原生身份及署时 | 本席处置 | 首版／前判／本件消费坐标 | 判据及实物 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-181，01a268c0-55bf-7612-96c7-f02098f66822，原件日期 2026-12-12 | 维持已闭 | 09e2f34ac907/35ba6a779da5 L192/2644d8b50cdb；AD254.L301；D.L28027 | R181-01 C04 的独立区间量，OPEN。 固定首号 1048560 距独占上界 1048576 确有 16 个号位。合同…。原具名已闭；维持后判。 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-181，01a268c0-55bf-7612-96c7-f02098f66822，原件日期 2026-12-12 | 维持已闭 | 09e2f34ac907/35ba6a779da5 L194/d519e98273f2；AD254.L302；D.L28028 | R181-02 三处历史身份的原文定位，OPEN。 主件 L346、348、349 的三个全限定历史标识均与原件相符，现有正文范…。原具名已闭；维持后判。 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-173，原件日期 2026-12-01 | 维持已闭 | 9f88faad1f52/a4396779acd4 L244–246/6dbe76ac132d；AD254.L303；D.L28029 | ## R173-01 · 宏展开、实参取值与分支返回 建议正式退回的范围是事实图与 DOT 中十五条值关系的类型，以及两条结果或…。原具名已闭；维持后判。 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-174，01a2359d-6fe3-7010-aea0-b180af5f1488，原件日期 2026-12-02 | 维持已闭 | 1f892c961e2c/0adca1c82aec L243/aec66a272b0d；AD254.L304；D.L28030 | R174-01 · 待证清单自身漏列两份类型来源。 244 L68 要求逐件来源表与实际消费路径相合，公约 L20 将 inpu…。原具名已闭；维持后判。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-175，01a235c7-23ca-79f1-bce1-39ef7a7256e7，原件日期 2026-12-02 | 维持已闭 | a2dbc69c5058/a4b8ad10abdf L257/f83df07467eb；AD254.L305；D.L28031 | R175-01 · 局部闰年标志漏写余数等零。 正文 L215 说标志在世纪内年非零时取其模 4，否则取世纪号模 4。事实件的图…。原具名已闭；维持后判。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-175，01a235c7-23ca-79f1-bce1-39ef7a7256e7，原件日期 2026-12-02 | 维持已闭 | a2dbc69c5058/a4b8ad10abdf L259/5b982096b2eb；AD254.L306；D.L28032 | R175-02 · 年份重标的加数被记作控制边。 normalize.year_guard 在事实件 L1567–1575 和 …。原具名已闭；维持后判。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-176，01a235f6-0bec-7360-90d9-df73018d2eab，原件日期 2026-12-02 | 维持已闭 | 1e1ef89a2ac8/faa7e197ef6c L220/0143815deb74；AD254.L307；D.L28033 | R176-01 · 证据件的逐边提取记录缺字段值。 246 合同 L170、258 要求证据件记录从两种载体各自提取的五条旧边字…。原具名已闭；维持后判。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-176，01a235f6-0bec-7360-90d9-df73018d2eab，原件日期 2026-12-02 | 维持已闭 | 1e1ef89a2ac8/faa7e197ef6c L222/b20f3387abd8；AD254.L308；D.L28034 | R176-02 · 待证件的来源行段有两处缺口。 一处在 inherited_closed_items。该件 L360–369 …。原具名已闭；维持后判。 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-179，01a26870-5035-7441-af14-55ae2a1d0aa5，原件日期 2026-12-12 | 维持已闭 | ee2b7f4f92fc/5b9b564cd19d L193/27b00f6dd0ab；AD254.L309；D.L28035 | R179-01 主件承接了三项历史待证，缺逐项标识。 正文 L226 写“负值转换、负右移与活动工具链边界沿原条目”。同件的 r…。原具名已闭；维持后判。 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-179，01a26870-5035-7441-af14-55ae2a1d0aa5，原件日期 2026-12-12 | 维持已闭 | ee2b7f4f92fc/5b9b564cd19d L195/9890ed8282d7；AD254.L310；D.L28036 | R179-02 证据件的来源头缺少实际解析的两份图。 证据件 L637 明列取数文件，L670、695、720、747 的两侧文…。原具名已闭；维持后判。 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-183，01a2691e-6c7a-7d21-86ba-63306ad785cd，原件日期 2026-12-12 | 维持已闭 | bb6bf400ba90/592bce451de7 L195–197/47c4e5449bd0；AD254.L311；D.L28037 | ### R183-01 通用边的行起始偏移与专例边的行号，OPEN k.guard_zero.value_expr 把 (x &…。原具名已闭；维持后判。 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-184，01a26957-05e2-7752-aa6c-a0ec6fb35144，原件日期 2026-12-12 | 维持已闭 | ac29315d3aa9/241be1c4ed04 L228/ba8038c65042；AD254.L312；D.L28038 | R184-01，OPEN。 主件 L298–304 的末列和事实件 terminal_FG_BG_initial 在 L1864…。原具名已闭；维持后判。 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-184，01a26957-05e2-7752-aa6c-a0ec6fb35144，原件日期 2026-12-12 | 维持已闭 | ac29315d3aa9/241be1c4ed04 L238/309ba8d25122；AD254.L313；D.L28039 | R184-02，OPEN。 主件 L311 明说每个字形两色都写入。两图 t07.last_owner.condition 的英…。原具名已闭；维持后判。 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-185，01a26983-53ab-7113-8fae-b3f743afd342，原件日期 2026-12-12 | 维持已闭 | 8a9405be31cf/acac50c0ae36 L262–264/103667144fc6；AD254.L314；D.L28040 | ### R185-01 消费主表和证据摘录的两件缺少原位版本，OPEN 255 L315 要求每项输入在实际消费它的文件中给出仓…。原具名已闭；维持后判。 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-186，01a269b1-a947-7551-be95-1f7eb7f950cd，原件日期 2026-12-12 | 维持已闭 | 0887d2907f15/2da8cfcd5815 L308–310/3828d51bb025；AD254.L315；D.L28041 | ### R186-01 证据正文取数段缺少主表版本入口，OPEN 合同 L330 要求在证据头部和实际读数段各自能定位主表及两图…。原具名已闭；维持后判。 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-186，01a269b1-a947-7551-be95-1f7eb7f950cd，原件日期 2026-12-12 | 维持已闭 | 0887d2907f15/2da8cfcd5815 L314–316/93f95bc5d0b8；AD254.L316；D.L28042 | ### R186-02 索引所列原行未覆盖其声明的三处导航，OPEN 索引 L438–458 的 M186 记录绑定了正确的主表…。原具名已闭；维持后判。 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-187，01a269e0-a7dd-7bf1-a386-f262c0cb1e1b，原件日期 2026-12-12 | 维持已闭 | 831878d0be43/d8acff64ffe7 L206–208/0dee064b8889；AD254.L317；D.L28043 | ### R187-01 两张维护表的事实件原行 合同 L302 要求在主件相应表旁登记原行。主件 L308 给出 facts-a…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | 维持已闭 | 476080339aea/a3f3d9e92faf L251/340d89fd0581；AD254.L318；D.L28044 | R188-01 OPEN。证据件与索引遗漏图证据键表的取数行。 两件分别报告“未解证据键”为零。25 条边有 76 次引用，使用…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | 维持已闭 | 476080339aea/a3f3d9e92faf L255/5fbc4cbd9cff；AD254.L319；D.L28045 | R188-02 OPEN。两份历史来源的版本记录有值，读账漏列了提供这些值的原行。 本批延期件 L396–418 复用了 187…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | 维持已闭 | 476080339aea/a3f3d9e92faf L259/399550f4bbdc；AD254.L320；D.L28046 | R188-03 OPEN。三条历史签闭把当时的判闭检查放在重开栏。 本批延期件 L340、350、360 延续 187 原文。R…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | 维持已闭 | fd514e880535/5c9b2e4223ce L239/35c0d1313273；AD254.L321；D.L28047 | R190-01 OPEN。事实件的原字表示在两种实际读取器间有差异。 PyYAML 6.0.3 将 G02、G03、G04、G0…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | 维持已闭 | fd514e880535/5c9b2e4223ce L243/ee80a424f084；AD254.L322；D.L28048 | R190-02 OPEN。证据键 C_ID 的用途把调用写为“三个参数”。 实际语句的四个实参按序为 dev、&tf、(void…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | 维持已闭 | fd514e880535/5c9b2e4223ce L247/770699ad6b2a；AD254.L323；D.L28049 | R190-03 OPEN。索引的两项具名取数区间缺少所称数据。 第一项在索引 L94–95 将“六件规格、独审核法和发表回读边界…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-191，01a26f2c-6447-7380-8146-0994b018ce37，原件日期 2026-12-13 | 维持已闭 | 5390b44ae1b7/293a5dd82c8a L263/a8f5ccd426d9；AD254.L324；D.L28050 | R191-01 OPEN。本批索引对双图版本的取数入口缺失版本行。 MANIFEST.md L184 的来源登记和 L743 的…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-191，01a26f2c-6447-7380-8146-0994b018ce37，原件日期 2026-12-13 | 维持已闭 | 5390b44ae1b7/293a5dd82c8a L267/1408b3e48fef；AD254.L325；D.L28051 | R191-02 OPEN。本批事实件把七个不同源码区间的用途登记为同一组数据。 facts-and-boundaries.yam…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-192，01a26f69-5f9c-7860-a97c-b8207344094a，原件日期 2026-12-13 | 维持已闭 | 6187c9b07a86/a2be7b9cf7eb L268/aab82aa92b57；AD254.L326；D.L28052 | R192-01 OPEN。索引把四条具体取数用途登记到单行标题、输入或部分计数。 本席分别从 input_versions.*.…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-192，01a26f69-5f9c-7860-a97c-b8207344094a，原件日期 2026-12-13 | 维持已闭 | 6187c9b07a86/a2be7b9cf7eb L279/06f0c3cdbc7f；AD254.L327；D.L28053 | R192-02 OPEN。作者的正文链接复核少计了证据 L1498 的第二个链接。 作者冻结自检短摘要为 cfa956678f6…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-193，01a26f9d-59ae-7452-b80a-e823c05e2214，原件日期 2026-12-13 | 维持已闭 | 9fd9d54f51f3/ad3a61f8b018 L264/6eddc732473b；AD254.L328；D.L28054 | R193-01 OPEN。 全 ID 为 CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-194，01a26fcd-55f3-7f20-8346-2abc908003e7，原件日期 2026-12-13 | 维持已闭 | 8ee2bf4e7572/6a34321756c6 L255/0aceca4ee197；AD254.L329；D.L28055 | R194-01 OPEN。 完整 ID 为 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-19…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-194，01a26fcd-55f3-7f20-8346-2abc908003e7，原件日期 2026-12-13 | 维持已闭 | 8ee2bf4e7572/6a34321756c6 L259/ae2d3adaa11c；AD254.L330；D.L28056 | R194-02 OPEN。 完整 ID 为 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-19…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-195，01a27003-8a57-7c43-a6d6-c8528b55a03d，原件日期 2026-12-13 | 维持已闭 | caebeb9420c1/38d8dbf8de5a L294/c619a0a8b31a；AD254.L331；D.L28057 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 OPEN。 五件内共有…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-195，01a27003-8a57-7c43-a6d6-c8528b55a03d，原件日期 2026-12-13 | 维持已闭 | caebeb9420c1/38d8dbf8de5a L306/4eea4d1e264f；AD254.L332；D.L28058 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 OPEN。 事实件 L…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | 维持已闭 | 5b549d906a7a/8c744286ab5f L289/7a151b149eee；AD254.L333；D.L28059 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 OPEN。 索引 L41–…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | 维持已闭 | 5b549d906a7a/8c744286ab5f L313/5f0f6d86a26b；AD254.L334；D.L28060 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 OPEN。 延期件 L57…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | 维持已闭 | 5b549d906a7a/8c744286ab5f L315/8534fba0b001；AD254.L335；D.L28061 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 OPEN。 主表 L182…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb/7ed0cf7a9c5f L228/b02dc2a4692c；AD254.L336；D.L28062 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 OPEN。六件的阶段和发表实例。 六…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb/7ed0cf7a9c5f L230/9828cfdc55eb；AD254.L337；D.L28063 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 OPEN。索引三笔历史状态的直接出处…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb/7ed0cf7a9c5f L232/4e27f3507e26；AD254.L338；D.L28064 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 OPEN。两笔本轮 P6 实测值的出…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb/7ed0cf7a9c5f L234/446f578ce899；AD254.L339；D.L28065 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 OPEN。索引第 11 次正文链接缺…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | 维持已闭 | dcf12cf07ceb/7ed0cf7a9c5f L236/e3d3042929af；AD254.L340；D.L28066 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 OPEN。U197-01 的题域、已…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | 维持已闭 | 5777d7682374/18f5b80a8c95 L266/5fc3247752f4；AD254.L341；D.L28067 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 OPEN。主表首段的类型与逐位实数出处。…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | 维持已闭 | 5777d7682374/18f5b80a8c95 L268/556d6ecfc2ee；AD254.L342；D.L28068 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 OPEN。事实件 B 路五个分区的源码依…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | 维持已闭 | 5777d7682374/18f5b80a8c95 L270/962c9803f48a；AD254.L343；D.L28069 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 OPEN。索引所报 197 回读完成时点…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | 维持已闭 | 5777d7682374/18f5b80a8c95 L272/368d6258130e；AD254.L344；D.L28070 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 OPEN。四件对 libata.h 的原…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9/c3d3ef903e06 L251/19fc0df4c88a；AD254.L345；D.L28071 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 OPEN。六件的两种 master 来源…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9/c3d3ef903e06 L253/4bedbf211227；AD254.L346；D.L28072 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 OPEN。索引的合同授权窗与条件式累计。…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9/c3d3ef903e06 L255/d36c5c539f34；AD254.L347；D.L28073 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 OPEN。索引首次 G00 的四树、PR…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9/c3d3ef903e06 L257/4a9f6234642b；AD254.L348；D.L28074 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 OPEN。索引的延期明细及两图取数。 索…。原具名已闭；维持后判。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | 维持已闭 | 42ee771ca3c9/c3d3ef903e06 L259/c384d04ec58e；AD254.L349；D.L28075 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 OPEN。主表和延期件消费同批成品的版本…。原具名已闭；维持后判。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | 维持已闭 | d2e3f4811b40/9371b610718c L233/d9d6df141e07；AD254.L350；D.L28076 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 OPEN。两路槽位的字段说明。 事实 L5…。原具名已闭；维持后判。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | 维持已闭 | d2e3f4811b40/9371b610718c L235/705bfad82f4c；AD254.L351；D.L28077 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 OPEN。索引实测 P6 的依据。 索引 …。原具名已闭；维持后判。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | 维持已闭 | d2e3f4811b40/9371b610718c L237/63295df35f57；AD254.L352；D.L28078 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 OPEN。作者实读账的原笔。 索引 L50…。原具名已闭；维持后判。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | 维持已闭 | d2e3f4811b40/9371b610718c L239/f7e70c22ec6f；AD254.L353；D.L28079 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 OPEN。Q1、Q2 说明中返回类型的出处…。原具名已闭；维持后判。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54/6be8f1f700b3 L231/57aae903829b；AD254.L354；D.L28080 | 1. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 OPEN。 事实 L29 以“域外各…。原具名已闭；维持后判。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54/6be8f1f700b3 L232/d7aacfdbccdd；AD254.L355；D.L28081 | 2. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 OPEN。 主表 L228 报告 K…。原具名已闭；维持后判。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54/6be8f1f700b3 L233/e875bbd4dd30；AD254.L356；D.L28082 | 3. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 OPEN。 索引 L36 的 fir…。原具名已闭；维持后判。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54/6be8f1f700b3 L234/79b10483344c；AD254.L357；D.L28083 | 4. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 OPEN。 主表 L39、事实 L4…。原具名已闭；维持后判。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | 维持已闭 | 17cb6029fc54/6be8f1f700b3 L235/be9e03c2b5d6；AD254.L358；D.L28084 | 5. CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 OPEN。 事实的 11 个 KLO…。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | 维持已闭 | 76ec37945991/ef0476943f59 L264/4b134f3834d2；AD254.L359；D.L28085 | 1. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 OPEN。 成品事实图的 cas…。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | 维持已闭 | 76ec37945991/ef0476943f59 L265/6af74244276b；AD254.L360；D.L28086 | 2. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 OPEN。 索引 L158 用“…。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | 维持已闭 | 76ec37945991/ef0476943f59 L266/e04a468f53a0；AD254.L361；D.L28087 | 3. CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 OPEN。 DOT 的 bran…。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45/011774eefa07 L265/b33eaca2c8a9；AD254.L362；D.L28088 | 1. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 OPEN。 F203 L74 的 …。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45/011774eefa07 L266/cb4debd6c601；AD254.L363；D.L28089 | 2. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 OPEN。 索引 L38、L40 …。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45/011774eefa07 L267/af2795739b19；AD254.L364；D.L28090 | 3. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 OPEN。 I203 L42 的 …。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45/011774eefa07 L268/67becfce931b；AD254.L365；D.L28091 | 4. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 OPEN。 D203 L152 的…。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | 维持已闭 | 966254729c45/011774eefa07 L269/a67025239f9b；AD254.L366；D.L28092 | 5. CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 OPEN。 主表 L30、事实件 …。原具名已闭；维持后判。 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-204，01a2788d-d435-7351-be26-848a5491338e，原件日期 2026-12-15 | 维持已闭 | 53e9f690119e/c3b0f8cdbf09 L207/c90f6cc0bd63；AD254.L367；D.L28093 | CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 OPEN，签署人 MYOS2-LEA…。原具名已闭；维持后判。 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-205，01a278cd-8f9a-7543-be37-4a50658e4211，2026-12-15T16:44:53+08:00 | 维持已闭 | ab7c231e3cc5/3c65bd5eecca L285/fc8014fa84b9；AD254.L368；D.L28094 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 OPEN。275 L362 要求每件给实际…。原具名已闭；维持后判。 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-205，01a278cd-8f9a-7543-be37-4a50658e4211，2026-12-15T16:44:53+08:00 | 维持已闭 | ab7c231e3cc5/3c65bd5eecca L303/5066e4cd8fba；AD254.L369；D.L28095 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 OPEN。D205 L45–52 的 st…。原具名已闭；维持后判。 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-34，01a23590-9951-73b0-94e8-20bd5c556891，原件日期 2026-12-02 | 技术待证 | b1399c949365/c81b9a45724b /evidence_boundaries/0 L51–67/56456540ca82；AD254.L370；D.L27922 | 实际活动头、编译器常量探针选择、诊断、产物符号与链接行为。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-34，01a23590-9951-73b0-94e8-20bd5c556891，原件日期 2026-12-02 | 技术待证 | b1399c949365/c81b9a45724b /evidence_boundaries/1 L68–82/4777fd42503f；AD254.L371；D.L27923 | 实际 RTC 采样、模式、时间及日历字段有效性；越域与副作用输入行为。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-35，01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76，原件日期 2026-12-02 | 技术待证 | 3221fd6694e9/a66a6c581707 /evidence_boundaries/0 L527–546/f9ae19f9c959；AD254.L372；D.L27924 | 编译器的诊断、接受状态、预处理的活动声明和生成代码。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-35，01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76，原件日期 2026-12-02 | 技术待证 | 3221fd6694e9/a66a6c581707 /evidence_boundaries/1 L547–562/c29f337548a2；AD254.L373；D.L27925 | 负秒、全域年代映射、时区、设备采样和外部状态变化。。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-36，01a235e6-b118-7e41-bbda-3a254d9d0298，原件日期 2026-12-02 | 技术待证 | bebc77514916/77c1375c5c4a /evidence_boundaries/0 L474–493/81d43d608ab2；AD254.L374；D.L27926 | 当前工具链活动覆盖门／宏与预处理选路、实际 ABI 的联合体布局、接受、诊断和生成指令。。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-36，01a235e6-b118-7e41-bbda-3a254d9d0298，原件日期 2026-12-02 | 技术待证 | bebc77514916/77c1375c5c4a /evidence_boundaries/1 L494–508/3cbbccd83692；AD254.L375；D.L27927 | 题外位移、s64 最小值、过宽商、零除数及带副作用实参；设备或外界状态无观察。。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-37，01a23612-48c1-77f3-b65f-7003f448af23，原件日期 2026-12-02 | 技术待证 | b96fa017a84c/49c4f06742a6 /evidence_boundaries/0 L841–875/1adf4dc58399；AD254.L376；D.L27928 | 各构建实际活动宏、头文件选路、真实编译诊断、ABI、机器指令及生成产物。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-37，01a23612-48c1-77f3-b65f-7003f448af23，原件日期 2026-12-02 | 技术待证 | b96fa017a84c/49c4f06742a6 /evidence_boundaries/1 L876–898/9202cfcf5af9；AD254.L377；D.L27929 | 负数倍数域、零步长或除数、溢出、不同混合符号、窄类型提升、非 32 位除数及带副作用调用的题外行为。真实运行和设备效果待证。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:178:U178-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | 技术待证 | 44222d7c168a/c55110b0bba0 /evidence_boundaries/0 L472–506/588cf47ee207；AD254.L378；D.L27930 | 实际活动翻译单元、包含搜索路径与顺序、活动 typedef / 宏、编译器及版本/语言模式、实际位宽、ABI、诊断、内联和机器代码。。当前题与此物证独立。 双向证据不足；12字段、3判据。 |
| MyOS2:178:U178-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | 技术待证 | 44222d7c168a/c55110b0bba0 /evidence_boundaries/1 L507–540/a8b895ad6c59；AD254.L379；D.L27931 | 活动语言模式与目标编译器对超范围无符号值到同宽有符号值的实际约定、可能的其他结果/诊断，以及实际代码。。当前题与此物证独立。 双向证据不足；12字段、3判据。 |
| MyOS2:178:U178-03 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | 技术待证 | 44222d7c168a/c55110b0bba0 /evidence_boundaries/2 L541–569/8cabcfcb68b4；AD254.L380；D.L27932 | 活动语言模式和目标对负有符号右移的规则以及实际产物中的移位行为。。当前题与此物证独立。 双向证据不足；12字段、3判据。 |
| MyOS2:178:U178-04 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | 技术待证 | 44222d7c168a/c55110b0bba0 /evidence_boundaries/3 L570–602/8660d3953c3f；AD254.L381；D.L27933 | 题外类型或实参、越界下标及副作用情形的具体行为、真实调用点/输入来源/活跃路径、软件实际运行与外部状态。设备或真实 I/O 没有观察。。当前题与此物证独立。 双向证据不足；12字段、3判据。 |
| MyOS2:179:U179-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-39，01a2685f-f88e-7f10-aaee-c57338b7867a，原件日期 2026-12-12 | 技术待证 | 6ffe327fdab7/0366cee79d7c /current_evidence_boundaries/0 L733–773/b693c5f7f138；AD254.L382；D.L27934 | 活动翻译单元／搜索顺序／头与 typedef、编译器版本和语言模式、GNU 形参和属性的实际支持、诊断、实际 ABI／有效对齐、sizeof、填充、对象表示与目标机器端序。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:179:U179-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-39，01a2685f-f88e-7f10-aaee-c57338b7867a，原件日期 2026-12-12 | 技术待证 | 6ffe327fdab7/0366cee79d7c /current_evidence_boundaries/1 L774–814/731c3e534b2f；AD254.L383；D.L27935 | 负值、超域或有副作用实参的调用、实际调用点及输入来源、内存读取／分区解析、磁盘或固件状态、实际启动与设备行为。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:180:U180-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-40，01a26888-461a-78c2-95af-461bf6baf941，原件日期 2026-12-12 | 技术待证 | 341c0ed276d6/441fb44a45b7 /new_technical_items/0 L507–545/697552d90a76；AD254.L384；D.L27936 | 实际活动头、搜索顺序、语言模式、位宽、编译器与目标版本、ABI、布局、对象表示和诊断。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:180:U180-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-40，01a26888-461a-78c2-95af-461bf6baf941，原件日期 2026-12-12 | 技术待证 | 341c0ed276d6/441fb44a45b7 /new_technical_items/1 L546–568/26e503ca2de4；AD254.L385；D.L27937 | 实际调用及实参形态、符号表范围、对象字节序和序列化、文件 I/O、装载及重定位动作。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:181:U181-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-41，01a268ad-2a8f-7441-9297-72e9daa2e2fb，原件日期 2026-12-12 | 技术待证 | f604678d9ef1/3dc3a8a1770b /new_technical_gaps/0 L799–853/1ec50249dd4a；AD254.L386；D.L27938 | 实际翻译单元、搜索顺序、活动头及宏、真实编译器与目标 ABI、所得整数布局。UAPI 头对实际用户态库或应用的采用待证。。当前题与此物证独立。 双向证据不足；12字段、3判据。 |
| MyOS2:181:U181-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-41，01a268ad-2a8f-7441-9297-72e9daa2e2fb，原件日期 2026-12-12 | 技术待证 | f604678d9ef1/3dc3a8a1770b /new_technical_gaps/1 L854–904/589d566503fe；AD254.L387；D.L27939 | 实际设备、初始化和调用实参、登记结果、节点状态、磁盘 I/O、动态主号、题外负值／溢出、分区扫描和回调。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:182:U182-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-42，01a268e0-ba91-7372-9b1c-cea516557d67，原件日期 2026-12-12 | 技术待证 | 792c5000c8c5/e4507e5d6c53 /new_technical_gaps/0 L777–793/2b2c5cde6d76；AD254.L388；D.L27940 | 活动翻译单元、头与宏的真实选路、编译器及目标 ABI、实际诊断和产物。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:182:U182-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-42，01a268e0-ba91-7372-9b1c-cea516557d67，原件日期 2026-12-12 | 技术待证 | 792c5000c8c5/e4507e5d6c53 /new_technical_gaps/1 L794–809/111b38787c92；AD254.L389；D.L27941 | 真实 BDF、VH/Hword/S 的读值及读间一致性、活动表和对象状态、实际入口活动、后续注册、I/O 与设备结果。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:183:U183-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-43，01a2690d-4b78-7e51-9a1c-1844ed3d55d6，原件日期 2026-12-12 | 技术待证 | e6afac9fce0a/e9a32ec83af6 /new_technical_gaps/0 L736–754/416366a97e86；AD254.L390；D.L27942 | 活动翻译单元、实际选用头及宏、真实工具链与参数、执行字符集、目标 ABI 和产物是否对应。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:183:U183-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-43，01a2690d-4b78-7e51-9a1c-1844ed3d55d6，原件日期 2026-12-12 | 技术待证 | e6afac9fce0a/e9a32ec83af6 /new_technical_gaps/1 L755–770/f4db8f7a5d4a；AD254.L391；D.L27943 | 真实设备、注册、IRQ、取码可用性、等待时长与唤醒、并发读写、真实 copy_to_user 返回及用户空间观察。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:184:U184-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | 技术待证 | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/0 L1088–1098/f067e1e05d03；AD254.L392；D.L27944 | 活动翻译单元、头、工具链参数、执行字符集、目标 ABI 和实际产物是否对应。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:184:U184-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | 技术待证 | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/1 L1099–1109/ecd7329838b4；AD254.L393；D.L27945 | IRQ 注册和实际投递、线程的实际启动与调度、计时守卫时间、真实格式化内容和端到端字节传递。。同次同一终端输入设备若有直接资源登记与接收者关联，可共用 IRQ 资源对象及所属设备身份；实际投递仍单独取。 双向证据不足；11字段、3判据。 |
| MyOS2:184:U184-03 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | 技术待证 | 2c5f2b3a0c4c/54639bb4ce70 /new_technical_gaps/2 L1110–1120/7955c3a7a7f2；AD254.L394；D.L27946 | 真实缓冲地址、容量、pitch、像素格式、并发写者、长位置和硬件实际画面。。若同一构建和时点证明显存窗口与 PnP 内存描述符为同一区间，可共用起止范围身份；图元几何不证明 flags。 双向证据不足；11字段、3判据。 |
| MyOS2:185:U185-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-45，01a26972-8eed-7430-8f08-1902a363ba85，原件日期 2026-12-12 | 技术待证 | 3e453ef865ee/b0868cf01fcd /new_technical_gaps/0 L1869–1892/bcd81c7cf655；AD254.L395；D.L27947 | 实际选用翻译单元、编译参数和活动头、平台宏、工具链诊断、目标 ABI 与链接产物。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:185:U185-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-45，01a26972-8eed-7430-8f08-1902a363ba85，原件日期 2026-12-12 | 技术待证 | 3e453ef865ee/b0868cf01fcd /new_technical_gaps/1 L1893–1908/3e5c74b88cf8；AD254.L396；D.L27948 | 实际到达所需调用关系、ptr 转换值、真正在用的格式规范和缓冲，终端或日志可见结果。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:186:U186-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | 技术待证 | a920ec4d1014/56094b21993c /new_technical_gaps/0 L3733–3748/559cc037ee23；AD254.L397；D.L27949 | 实际活动头、宏、大小类型、翻译单元和编译链接实际对象。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:186:U186-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | 技术待证 | a920ec4d1014/56094b21993c /new_technical_gaps/1 L3749–3764/742018361e7a；AD254.L398；D.L27950 | 具体编译器的内联、常量传播及产物调用路线，实际操作数与读写状态。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:186:U186-03 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | 技术待证 | a920ec4d1014/56094b21993c /new_technical_gaps/2 L3765–3781/deff99067b86；AD254.L399；D.L27951 | 活动 DEBUG／头文件／位操作实现、机器写入、实际集合与缓冲输出。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:187:U187-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-47，01a269ce-f2df-7c91-9468-50acad4075a6，原件日期 2026-12-12 | 技术待证 | c7ec472fb901/9e1ff679245e /new_technical_gaps/0 L908–923/171c4102cb71；AD254.L400；D.L27952 | 实际启用的头、宏、编译器诊断、翻译单元与链接产物。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:187:U187-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-47，01a269ce-f2df-7c91-9468-50acad4075a6，原件日期 2026-12-12 | 技术待证 | c7ec472fb901/9e1ff679245e /new_technical_gaps/1 L924–939/7017848c1caf；AD254.L401；D.L27953 | 实际调用传入的别名字节及长度、短名生成条件、槽缓冲和持久化盘面字节。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:188:U188-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-48，01a269f9-12ad-77a1-a5f2-760fbd8f70ce，原件日期 2026-12-12 | 技术待证 | 40460128d004/a7234c53395b /new_technical_gaps/0 L930–940/61798bf7a2ff；AD254.L402；D.L27954 | 有效编译配置、活动头与宏的展开、整数 ABI、实际翻译单元、编译和链接产物。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:188:U188-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-48，01a269f9-12ad-77a1-a5f2-760fbd8f70ce，原件日期 2026-12-12 | 技术待证 | 40460128d004/a7234c53395b /new_technical_gaps/1 L941–951/52a8c694e7f2；AD254.L403；D.L27955 | 实际运行进入容量段的设备、经解码的输入识别字、首次写前、清零后和回填后的 n_sectors。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:189:U189-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-49，01a26a28-8e2e-7493-beb3-447286623c4c，原件日期 2026-12-12 | 技术待证 | e8a607809191/cbf9e9cb4833 /new_technical_gaps/0 L2126–2160/7d91989865cc；AD254.L404；D.L27956 | 实际启用配置、使用的头与声明、编译器选项与诊断、翻译、对象及链接产物。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:189:U189-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-49，01a26a28-8e2e-7493-beb3-447286623c4c，原件日期 2026-12-12 | 技术待证 | e8a607809191/cbf9e9cb4833 /new_technical_gaps/1 L2161–2189/1bdccdb849c3；AD254.L405；D.L27957 | 实际探测所取设备与 j、当时源名、初始化及复制前后目的字段全部字节和用户可见名称。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:190:U190-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-50，01a26a51-9738-7491-aa06-ec0c749115fd，原件日期 2026-12-12 | 技术待证 | 06c13a4e7176/d96df92b3c61 /new_technical_gaps/0 L913–928/cf4b5504dec9；AD254.L406；D.L27958 | 实际纳入的翻译单元、头路径和最终宏、编译器和参数、诊断、对象以及链接映射或符号。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:190:U190-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-50，01a26a51-9738-7491-aa06-ec0c749115fd，原件日期 2026-12-12 | 技术待证 | 06c13a4e7176/d96df92b3c61 /new_technical_gaps/1 L929–943/e1e5e305c849；AD254.L407；D.L27959 | 真实设备和该次调用的标识原字、选中的 qc、调用/返回、宏的实际值及字段在不同时间的状态。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:191:U191-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-51，01a26f16-0a61-70d0-9ed6-0d30e05884fa，原件日期 2026-12-13 | 技术待证 | bca848e9ff22/d4d815625f1d /new_technical_gaps/0 L1920–1936/b6d773508bb7；AD254.L408；D.L27960 | 该次构建生效的配置、实际编译参数与头路径、活动定义与已装入的目标对象。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:191:U191-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-51，01a26f16-0a61-70d0-9ed6-0d30e05884fa，原件日期 2026-12-13 | 技术待证 | bca848e9ff22/d4d815625f1d /new_technical_gaps/1 L1937–1951/a0a4c1a9adc5；AD254.L409；D.L27961 | 同一设备和同一配置调用的 W47、W59 原字，进入和离开所选段的字段、后续实际消费者、同一次传输的消费量与时点。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:192:U192-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-52，01a26f49-2347-79e3-813d-87c9c78b30a9，原件日期 2026-12-13 | 技术待证 | 5d728b2a17cd/58841c9fb573 /new_technical_gaps/0 L3353–3399/61ecd11e0dca；AD254.L410；D.L27962 | 与固定源匹配的实际构建配置、使用的头和宏、链接及装入对象身份。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:192:U192-02 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-52，01a26f49-2347-79e3-813d-87c9c78b30a9，原件日期 2026-12-13 | 技术待证 | 5d728b2a17cd/58841c9fb573 /new_technical_gaps/1 L3400–3434/e9505acc85e7；AD254.L411；D.L27963 | 同一设备同一命令的任务文件输入、高位取得条件与原读数、入段旧值、实际消费者与时点。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:193:U193-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-53，01a26f88-aeea-7cc2-85c2-c59ab2e87268，原件日期 2026-12-13 | 技术待证 | 6d5a42f56122/f88a0a4333ba /new_technical_gaps/0 L266/a9a5c78a2bc6；AD254.L412；D.L27964 | 实际装入对象以及同一设备在该次配置中的 IDENTIFY 原字和配置前后 flags。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:194:U194-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-54，01a26fb9-7420-7490-866e-7b90cf8c630b，原件日期 2026-12-13 | 技术待证 | 1c334a46913b/f7244bcd63b3 /new_technical_gaps/0 L315/68bcd3d05fbc；AD254.L413；D.L27965 | 一次实际到达 myos_ata_qc_issue 的 qc->tf.protocol 与所选被调者。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:195:U195-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-55，01a26fe9-6bf9-7d92-a158-51e536c09183，原件日期 2026-12-13 | 技术待证 | 5609a30d6b6b/cf9118a9a75f /new_technical_gaps/0 L233/3ac724bd08d8；AD254.L414；D.L27966 | 一次实际消费时同一设备的 W86、W119、W120，及调用和返回值的对应。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:196:U196-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-56，01a27445-b137-75a0-a88b-cd1e3ae3071f，原件日期 2026-12-14 | 技术待证 | c1f4a50dcee0/6a73a3eb70f8 /new_technical_gaps/0 L175/93e9c6b2e554；AD254.L415；D.L27967 | 同一设备时点的 W76/W78、当前装入对象或宏实际展开的入口、各定义消费值与返回。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:197:U197-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-57，01a27475-ee0e-7131-aebf-272b13f24441，原件日期 2026-12-14 | 技术待证 | cc6afad68774/76c29ce79ada /new_technical_gaps/0 L252/44a31fb5f001；AD254.L416；D.L27968 | 某一设备时点 W206、实际装入对象及该次调用确实读取和返回的关联记录。。当前题与此物证独立。 双向证据不足；12字段、3判据。 |
| MyOS2:198:U198-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-58，01a274a7-a466-7f91-8d6b-5bdc66e5a380，原件日期 2026-12-14 | 技术待证 | b726e21576be/2e987252e037 /new_technical_gaps/0 L418/9850985475bc；AD254.L417；D.L27969 | 同设备时点的状态字节、配对装入对象、相应入口是否消费及实返值。。当前题与此物证独立。 双向证据不足；14字段、5判据。 |
| MyOS2:199:U199-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-59，01a274e7-80ca-78b2-a8ea-6f411b9d54e3，原件日期 2026-12-14 | 技术待证 | e0e958f2f59d/7ec8b1f35322 /new_technical_gaps/0 L170/48c16976fc83；AD254.L418；D.L27970 | 可关联同一设备、同次 IDENTIFY 与装入对象的原四字、当次函数消费与返回、同期缓存实际状态。。当前题与此物证独立。 双向证据不足；13字段、5判据。 |
| MyOS2:200:U200-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-60，01a27523-af3f-7ed1-b8b8-14e800af2e46，原件日期 2026-12-14 | 技术待证 | 1e3cea1b4afd/beebd5fe6c80 /new_technical_gaps/0 L166/cbcc3514c58f；AD254.L419；D.L27971 | 具备相应分析权限并有同一版本、同一次调用可关联的既有记录，能核实际装入对象和对应分类表、调用入口、原始字节或有界源与目标内容及可观察的转换结果。按具证入口、操作和时点裁定。。当前题与此物证独立。 双向证据不足；9字段、2判据。 |
| MyOS2:201:U201-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-61，01a277b6-465d-7ee1-a10c-2bd05650a6b4，原件日期 2026-12-15 | 技术待证 | 98129d5da5ed/3275c3664b30 /new_technical_gaps/0 L174/c6c452515dd3；AD254.L420；D.L27972 | 有相应分析权限，并可追到同一固定版本、同次调用的既有记录时，核装入对象、编译后采用的分支或内联形式、当时位宽和页粒度、带单位的当次输入与返回或上游实参。仅按具证路径复审。真实指…。当前题与此物证独立。 双向证据不足；10字段、1判据。 |
| MyOS2:202:U202-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-62，01a277f5-aa41-7012-ab6e-276e0d768b68，原件日期 2026-12-15 | 技术待证 | 477102a8ac40/92c677039d6b /new_technical_gaps/0 L148/871cf9a129ed；AD254.L421；D.L27973 | 先具备相应分析权限。取得同一固定版本构建及可定位的装入对象、实际入口与选支。保全同一次调用的叶与 EAX/EBX/ECX/EDX 原字、当次结构体的初值、字段和缓冲区末态及可关…。当前题与此物证独立。 双向证据不足；9字段、2判据。 |
| MyOS2:203:U203-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-63，01a27832-a013-7821-8521-1052a089b469，原件日期 2026-12-15 | 技术待证 | a057d8d960e4/c5be26050255 /new_technical_gaps/0 L152/e3c29607255d；AD254.L422；D.L27974 | 同一固定构建及实装对象、实际 CPU 与可关联的一次入口，分辨每处 08 的当次四槽、选支、可核的实际调用/回调及同一结构体逐时点的写入记录。。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| MyOS2:204:U204-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-64，01a27870-0ac7-79a3-8794-b1e008e5ce21，原件日期 2026-12-15 | 技术待证 | 37f4f7283f87/0c80e8b70623 /new_technical_gaps/0 L158/84abf0e32ef0；AD254.L423；D.L27975 | 同一获准构建、翻译单元和装入对象，实际 CPU 和同一结构体，两次实际入口，逐次叶/子叶与四输出槽、两张掩码，以及可定位写前、清后、置后和返回状态。。当前题与此物证独立。 双向证据不足；12字段、4判据。 |
| MyOS2:205:U205-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-65，01a278b6-dda2-71e3-8d50-73e80e06f6b5，原件日期 2026-12-15 | 技术待证 | 8a36a195b4bd/5c86e7df9055 /new_technical_gaps/0 L167/e8652db29612；AD254.L424；D.L27976 | 可关联到同一构建、翻译单元与装入对象，同一 dentry/inode 的实际调用入口、前后 d_op 与 i_op、i_opflags/i_mode/i_flags、分类值、观…。当前题与此物证独立。 双向证据不足；12字段、4判据。 |
| MyOS2:206:U206-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-66，01a28c7b-1db8-7093-8c63-00b029d6a914，原件日期 2026-12-19 | 技术待证 | f0a53e9be8cc/82d096df3a93 /new_technical_gaps/0 L683/7e915d0869d8；AD254.L425；D.L27977 | 同一构建、翻译单元与装入对象，同一张表及 type 对象身份、有效名字原字节、登记、注销和读者的有序调用、HEAD/next 槽、fs_supers 前后值、可归因的实际返回码…。当前题与此物证独立。 双向证据不足；12字段、3判据。 |
| MyOS2:207:U207-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-67，01a28cb6-a8a5-79d3-895b-1aea941b8084，原件日期 2026-12-19 | 技术待证 | b95a7b943914/52d13a9cc2a1 /new_technical_gaps/0 L1209–1328/8ed20b9ab9c6；AD254.L426；D.L27978 | 关联同一构建、翻译单元与实际装入对象，证实实际使用的回调实现及资格。，标出同一 dentry、d_sb 对应超块与实际 s_op、statfs 成员和回调指针。，shmem 路…。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | 维持已闭 | f29e226b2445/3056d3feb7d0 L161/3bfd5f5acb41；AD254.L427；D.L28096 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 · 两张文件系统类型表漏列成员。 C277…。原具名已闭；维持后判。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | 维持已闭 | f29e226b2445/3056d3feb7d0 L165/01ddc03e3429；AD254.L428；D.L28097 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 · 三例根模式赋值的前值未知。 C277 …。原具名已闭；维持后判。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | 维持已闭 | f29e226b2445/3056d3feb7d0 L169/d92700f9962d；AD254.L429；D.L28098 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 · MANIFEST 的 P4 填成 P9…。原具名已闭；维持后判。 |
| MyOS2:208:U208-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-68，01a28cf3-e7d7-7a93-a9b3-5de613fba468，原件日期 2026-12-19 | 技术待证 | 00c3e397cfe8/b57b7087955b /history_records/129 L5841/dfd7258f4f33；AD254.L430；D.L27979 | 把同一构建、翻译单元和真实装入对象连到所用的固定源码或可归属差异。，绑定同一父 inode / sb / s_fs_info / 子嵌入对象 / dentry 与同一可观察生命…。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | 维持已闭 | e3dbed8061ab/dea239f9cca0 L318/d05ef54bc05c；AD254.L431；D.L28099 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 P7 的使用点漏掉规则正文。 M 的…。原具名已闭；维持后判。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | 维持已闭 | e3dbed8061ab/dea239f9cca0 L322/ca807cc7ce1c；AD254.L432；D.L28100 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 两份图件的 F03 历史行缺本件局部…。原具名已闭；维持后判。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | 维持已闭 | e3dbed8061ab/dea239f9cca0 L326/7992ece20ab8；AD254.L433；D.L28101 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 图的终点动作来源合写了不同入口。 A…。原具名已闭；维持后判。 |
| MyOS2:209:U209-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-69，01a28d37-e778-7fe1-a35d-e9b3a0a833b5，原件日期 2026-12-19 | 技术待证 | c1aa06f3db5c/688599f4a9fc /new_technical_gaps/0 L1210/3e8e152ad43e；AD254.L434；D.L27980 | 将同一构建、翻译单元、实际装入的回调和列表定义连到对应源码。，绑定同一个 P/SB/H、三个普通子项、两份 file、各自 cursor 与每次 ctx 的身份和有效生命周期。…。当前题与此物证独立。 双向证据不足；9字段、2判据。 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-209，01a28d53-1a81-7ec0-bedc-baffdc73a40f，2026-12-19T16:23:01+08:00 | 维持已闭 | c851c1021562/79ffcaaee10b L299/92561c08ad87；AD254.L435；D.L28102 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 W01 的有序事件在拒单点之后…。原具名已闭；维持后判。 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-209，01a28d53-1a81-7ec0-bedc-baffdc73a40f，2026-12-19T16:23:01+08:00 | 维持已闭 | c851c1021562/79ffcaaee10b L303/76154929a59a；AD254.L436；D.L28103 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 部分逐案实到来源及 W07 的…。原具名已闭；维持后判。 |
| MyOS2:210:U210-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-70，01a28d7b-3a98-7651-b460-9144f1e87139，原件日期 2026-12-19 | 技术待证 | 70ec23a6e021/e92eca9bbbae /new_technical_gaps/0 L187/dc942d988a7c；AD254.L437；D.L27981 | 把同构建、配置、翻译单元及实际装入实现绑定到固定源码。，绑定同一挂载树、各内嵌 vfsmount、目录项、mountpoint、SB、锚与链节点、nd.root/path 的身…。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | 维持已闭 | 5e5f8bf45a27/ebb1b27b39db L297/62100499cb14；AD254.L438；D.L28104 | R210-01 · 链头、锚和首结点的取值出处。 A/B 全部 W/L/Y 共 29 轮的 probes[].casts.anc…。原具名已闭；维持后判。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | 维持已闭 | 5e5f8bf45a27/ebb1b27b39db L301/bc979a4145b3；AD254.L439；D.L28105 | R210-02 · E5 把局部赋值计入函数返回。 两图在实际走 E5 时，action.returns 顺列 NS L70 的…。原具名已闭；维持后判。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | 维持已闭 | 5e5f8bf45a27/ebb1b27b39db L305/82257232c17f；AD254.L440；D.L28106 | R210-03 · M、T 的直接消费点缺本件行证。 T L64 直接声明 Debug 分支使用 -DDEBUG 并链接 TIM…。原具名已闭；维持后判。 |
| MyOS2:211:U211-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-71，01a28dbd-86f2-7950-9888-5d223099585b，原件日期 2026-12-19 | 技术待证 | 65bdd0f9361d/d9c39d4bd39f /new_technical_gap L201/21e8c5561356；AD254.L441；D.L27982 | Owner 另授同构建对象观察权。把源码、配置、翻译单元和装入实现相联，取得同一次调用的类型、ops、参数、有序回调、根、超级块、外层与嵌入挂载、清理调用和对象有效期。根复用与…。当前题与此物证独立。 双向证据不足；10字段、2判据。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | 维持已闭 | 435d601a7cec/e4ba0b1ba871 L258/a94f7b55a98a；AD254.L442；D.L28107 | R211-01 自动变量的赋值与右值读取。 两份模型在五条实际赋值处只给 kind=read。FC L141 由 fc->fs_…。原具名已闭；维持后判。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | 维持已闭 | 435d601a7cec/e4ba0b1ba871 L262/1c7c6fb34f9a；AD254.L443；D.L28108 | R211-02 当批消费件的直接出处和可逆取数。 A211 和 B211 各自的 24 个版本清单都没有 ENO，但 W01/0…。原具名已闭；维持后判。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | 维持已闭 | 435d601a7cec/e4ba0b1ba871 L266/e889ad3f8d62；AD254.L444；D.L28109 | R211-03 R205 两笔历史裁定的结论字面。 D211 L193、194 的 decision 都写“本席签闭”，两行短摘…。原具名已闭；维持后判。 |
| MyOS2:212:U212-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-72，01a28dea-be2f-7470-8a68-8d81fe301f45，原件日期 2026-12-19 | 技术待证 | 3c125777367a/929aa725b8da /new_technical_gap L505/619b032fd771；AD254.L445；D.L27983 | 绑定固定源码、配置、翻译单元和实际装入实现。实取操作表及回调、分配层实返、容器与 inode 成员关系、链环与类型化号字段的写入时序、同号登记前后查找返回。比较须用同一构建和可…。当前题与此物证独立。 双向证据不足；11字段、3判据。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | 维持已闭 | c65c97b5e1a8/4a910f0ea337 L272/5e7eb91df8b1；AD254.L446；D.L28110 | R212-01 本批新增开放文档。 合同 E2/E7 要求 find_inode_fast 的实际返回分别落在锚终止或归属命中的…。原具名已闭；维持后判。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | 维持已闭 | c65c97b5e1a8/4a910f0ea337 L287/7a8082bfae7c；AD254.L447；D.L28111 | R212-02 本批新增开放文档。 C01、C02、C03 都是合同直接调用。冻结 C 组的四个 call 行为两次 find_…。原具名已闭；维持后判。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | 维持已闭 | c65c97b5e1a8/4a910f0ea337 L291/c977d8e5341c；AD254.L448；D.L28112 | R212-03 本批新增开放文档。 T212 L149 先列 i_ino、i_rdev、bd_dev，紧接着称 bdev_add…。原具名已闭；维持后判。 |
| MyOS2:213:U213-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-73，01a28e1c-d423-7c00-af14-65f2901bced6，原件日期 2026-12-19 | 技术待证 | ec37b2660cd3/9353dd80a875 /new_technical_gap L1976/3bf4e4068767；AD254.L449；D.L27984 | 记录定点代码与实际配置和翻译对象的对应，辨认 D、槽址、B0、各 P 结点及 next、cdev 和内嵌 kobj 的身份，比较跨主号登记、同号优先结点变化、同桶另一主号、区间…。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | 维持已闭 | 00e629e46a3a/e1447e2002b2 L264/2a996c00091b；AD254.L450；D.L28113 | R213-01 本次新增开放文档。 W08 在 MAP L116 见 p=NULL，E2 从事件 13 负责至事件 14 的顶层…。原具名已闭；维持后判。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | 维持已闭 | 00e629e46a3a/e1447e2002b2 L266/49438d40a6d0；AD254.L451；D.L28114 | R213-02 本次新增开放文档。 两图每一笔 write 都用了布尔 equal。S1 事件 17 的 P(Wide,0).g…。原具名已闭；维持后判。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | 维持已闭 | 00e629e46a3a/e1447e2002b2 L268/28e11067c637；AD254.L452；D.L28115 | R213-03 本次新增开放文档。 D L1976 的 U213-01 静态见证给两路 W01、W02、W04、W05、W07 …。原具名已闭；维持后判。 |
| MyOS2:214:U214-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-74，01a28e56-26c6-7781-b55a-d5eaf5d757d1，原件日期 2026-12-19 | 技术待证 | ab5082b86f47/44c196272970 /new_technical_gap/gates L3200/7c7ff8eb5892；AD254.L453；D.L27985 | 辨别实际表头，定时器或任务结构中的嵌入结点，以及结点所存前驱可写槽。，记录迁移前后的头、链与前驱槽，以及摘除前后链、结点字段和调用返回。，取得能回到相同构建、配置、阶段、实际对…。当前题与此物证独立。 双向证据不足；10字段、3判据。 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-214，01a28e76-6090-7291-be9b-20c05c4c1000，2026-12-19T21:41:16+08:00 | 维持已闭 | 37b5348b63c1/31535ef4d036 L262/1b30894f23d3；AD254.L454；D.L28116 | R214-01 本批新增开放文档。 T L1169、1170、1176、1177 把宏实参写成 READ_ONCE(&J.fir…。原具名已闭；维持后判。 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-214，01a28e76-6090-7291-be9b-20c05c4c1000，2026-12-19T21:41:16+08:00 | 维持已闭 | 37b5348b63c1/31535ef4d036 L264/0835db67c110；AD254.L455；D.L28117 | R214-02 本批新增开放文档。 C284 L970 要求 D 在静态见证只留部分步骤时提供 omitted_fields 与…。原具名已闭；维持后判。 |
| MyOS2:215:U215-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-75，01a28e9e-51c4-7ad3-951b-80f1fa028263，原件日期 2026-12-19 | 技术待证 | db74f81d30f9/a7db623e07f0 /new_technical_gap/gate L4917/694ff0864d25；AD254.L456；D.L27986 | 只限制实际构建的容量与扫描断言。PC 的直接夹具支持纸面定义消费。。当前题与此物证独立。 双向证据不足；10字段、4判据。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | 维持已闭 | 10d0cab62e60/270de851754f L301/f3d70f07312c；AD254.L457；D.L28118 | R215-01 本批新增开放文档。 两图把 IS_ERR_VALUE 的 macro_result 类型填 bool。A 的直接…。原具名已闭；维持后判。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | 维持已闭 | 10d0cab62e60/270de851754f L303/ca5c342c28a8；AD254.L458；D.L28119 | R215-02 本批新增开放文档。 T L350 把 dev_t 8388611、fmode_t 1 写成 C02 调用 dis…。原具名已闭；维持后判。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | 维持已闭 | 10d0cab62e60/270de851754f L305/df738465767f；AD254.L459；D.L28120 | R215-03 本批新增开放文档。 旧 64 个技术 ID 已逐项重新打开。U197-01 的 D L4797 与 E L473…。原具名已闭；维持后判。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | 维持已闭 | 10d0cab62e60/270de851754f L307/036e46a32931；AD254.L460；D.L28121 | R215-04 本批新增开放文档。 T L363 陈述当批已分别取案名、结果、十五个调用、十二个完整动作补正，并陈述新增 U21…。原具名已闭；维持后判。 |
| MyOS2:216:U216-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-76，01a28f92-1e91-7df3-a458-69e8cd9f1aec，原件日期 2026-12-20 | 技术待证 | d4b4805b5cd6/cbb2c3667c7d /new_technical_gap L3735/f5251389869a；AD254.L461；D.L27987 | 真实装入构建中该队列的区间移尾、身份查找、摘除及两端出队归属。当前题与此物证独立。 双向证据不足；11字段、4判据。 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-216，01a28fad-39db-7711-809f-7c671135caf1，2026-12-20T03:20:23+08:00 | 维持已闭 | fb4ade2a42e6/5d0b2f18055f L280/1e7a30c90db5；AD254.L462；D.L28122 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 本批新增开放文档。S1、C01/rang…。原具名已闭；维持后判。 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-216，01a28fad-39db-7711-809f-7c671135caf1，2026-12-20T03:20:23+08:00 | 维持已闭 | fb4ade2a42e6/5d0b2f18055f L282/b2f2c7ebb4de；AD254.L463；D.L28123 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 本批新增开放文档。C286 L885 允…。原具名已闭；维持后判。 |
| MyOS2:217:U217-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-77，01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf，2026-12-20T04:01:03+08:00 | 技术待证 | aac6ed240413/522770f17858 /new_technical_gap L117/7bfa733e546e；AD254.L464；D.L27988 | 真实机器同一次 PCI 设备设置或单独扩展查询的字段、具体实现与返回归属。若原证显式把 PCI 功能与该 PnP 资源描述符关联，可共用设备身份与时点；标准头和能力查询不声明 PnP 来源。 双向证据不足；14字段、4判据。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | 维持已闭 | 9f65da6ac127/9121304edeb8 L272/29fee60cecc9；AD254.L465；D.L28124 | R217-01 本批新增开放文档。 C287 L334 要求各件的实际用途有本件固定行窗。A217 的八案 E5/E6 在 L4…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | 维持已闭 | 9f65da6ac127/9121304edeb8 L274/d5f59ce6774b；AD254.L466；D.L28125 | R217-02 本批新增开放文档。 E217 L332 主张 I216 整件在 AD216 唯一嵌入，以 I216 L219–3…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | 维持已闭 | 9f65da6ac127/9121304edeb8 L276/103cf0d73b21；AD254.L467；D.L28126 | R217-03 本批新增开放文档。 C287 L330 要求 D 的两图六份静态见证按实际写明展示、定位及省略的内容。D217 …。原具名已闭；维持后判。 |
| MyOS2:218:U218-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-78，01a2912e-1aac-7733-afd1-a1817ec2c166，2026-12-20T10:23:55+08:00 | 技术待证 | de0a3519c60a/34dcb3a025d1 /new_technical_gap L461/4f0134a95f8c；AD254.L468；D.L27989 | 实际同一次普通 FAT 调用的模式转换、夹具对应的 i_mode 与私有 i_attrs 写入归属。。当前题与此物证独立。 双向证据不足；15字段、4判据。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | 维持已闭 | 4efb1ded810c/436d056b89aa L293/6a3115fd872f；AD254.L469；D.L28127 | R218-01 本批新增开放文档。 E218 L248、251 报告 216、217 各由原作者和 X16 两套留件回读。L25…。原具名已闭；维持后判。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | 维持已闭 | 4efb1ded810c/436d056b89aa L297/9ef82aeeafc4；AD254.L470；D.L28128 | R218-02 本批新增开放文档。 M218 L265 落款上海 10:23:55，原行短摘要 00006d0b5f04。L19…。原具名已闭；维持后判。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | 维持已闭 | 4efb1ded810c/436d056b89aa L299/cfd32a3ebf4c；AD254.L471；D.L28129 | R218-03 本批新增开放文档。 D218 L436 的 U211-01 条目可回开 OD211 L201 /new_tech…。原具名已闭；维持后判。 |
| MyOS2:219:U219-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-79，01a2916a-8273-7bd1-96cc-515c57a033bf，2026-12-20T11:24:18.411+08:00 | 技术待证 | 10f03c00a907/299336a5d1dc /new_technical_gap L469/c4fbd28055fc；AD254.L472；D.L27990 | 实际构建上的一次普通 UID 或 GID 比较的真实归属。当前题与此物证独立。 双向证据不足；15字段、4判据。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | 维持已闭 | 4b8a76aaa23b/f2c41e3637b9 L238/f6c6ad8a273f；AD254.L473；D.L28130 | R219-01 本批新增开放文档。 EXEC-79 交回单 public_summary（整单 SHA 短12 0e7c19d6…。原具名已闭；维持后判。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | 维持已闭 | 4b8a76aaa23b/f2c41e3637b9 L240/b02fcf1d181e；AD254.L474；D.L28131 | R219-02 本批新增开放文档。 M219 L195 对整词查询作出“仅指 U L32”的断言，本件 L27–63 的出典表未…。原具名已闭；维持后判。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | 维持已闭 | 4b8a76aaa23b/f2c41e3637b9 L242/421ece9462c8；AD254.L475；D.L28132 | R219-03 本批新增开放文档。 M219 L206 把六件核回与交回实刻指向作者交回凭据。该单 L21、22 分别载 can…。原具名已闭；维持后判。 |
| MyOS2:220:U220-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-80，01a291a4-5121-7301-941f-41590d706d24，2026-12-20T12:31:17.520+08:00 | 技术待证 | b66fb134d84a/43586e51f037 /new_technical_gap L118/1f37f2fb67bd；AD254.L476；D.L27991 | 一次真实普通 worker 的请求 nice 与该任务实际静态读数的同一调用归属。。当前题与此物证独立。 双向证据不足；15字段、4判据。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | 维持已闭 | 0de5284423b3/64be0b268f72 L347/67516b299f9a；AD254.L477；D.L28133 | R220-01 本批新增开放文档。 T220 L66（2780d44f4fac）称“L705 先把格式传入 format_wor…。原具名已闭；维持后判。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | 维持已闭 | 0de5284423b3/64be0b268f72 L349/7b1b5b105f54；AD254.L478；D.L28134 | R220-02 本批新增开放文档。 D220 L38（c3df84e8d81c）的 old_proof_preserved.or…。原具名已闭；维持后判。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | 维持已闭 | 0de5284423b3/64be0b268f72 L351/cc207fb15896；AD254.L479；D.L28135 | R220-03 本批新增开放文档。 D220 L37（6358f908f24e）把 historical_root_anchor…。原具名已闭；维持后判。 |
| MyOS2:221:U221-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-81，01a29312-a14a-72e3-9ca0-8627791b6056，2026-12-20T19:04:58.793+08:00 | 技术待证 | 9810123f7254/1e92fd7efea2 /new_technical_gap L302/f2f9f8742b97；AD254.L480；D.L27992 | 一次合法、持有期间稳定的 folio 中实际头位、阶和页数、字节容量、组内页与下一物理 folio 的同一观察归属。。当前题与此物证独立。 双向证据不足；20字段、4判据。 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-221，01a29326-03e4-7ec2-8229-83337870442e，2026-12-20T19:23:54.406+08:00 | 维持已闭 | 2fd93f4a9be7/263cbabaad1c L338/54e4a67a5d8b；AD254.L481；D.L28136 | R221-01 本批新增开放文档。 两图 H1 在第四个 operation 把位号和地址登记为 enum pageflags、…。原具名已闭；维持后判。 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-221，01a29326-03e4-7ec2-8229-83337870442e，2026-12-20T19:23:54.406+08:00 | 维持已闭 | 2fd93f4a9be7/263cbabaad1c L344/1d77cc601441；AD254.L482；D.L28137 | R221-02 本批新增开放文档。 冻结 D221 L302 的 /new_technical_gap/first_record…。原具名已闭；维持后判。 |
| MyOS2:222:U222-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-82，01a29342-5f0e-78b1-b3d7-f4415bd96701，2026-12-20T19:55:19.464+08:00 | 技术待证 | bff88e261b48/6162a2c185ce /new_technical_gap L367/83d85f2133a7；AD254.L483；D.L27993 | 一次普通 PCI 功能坐标、实际选择字和显示前缀在同一选定构建与观察实例中的归属。。当前题与此物证独立。 双向证据不足；20字段、4判据。 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-222，01a29356-b07e-7b93-a524-53bd4e871786，2026-12-20T20:17:57.450+08:00 | 维持已闭 | d5076b113920/be1000e11558 L237–239/da571303de76；AD254.L484；D.L28138 | ### R222-01 · C3 的实际来源混入注释导航 P L143–145 的三行均是行注释，使用域号和带点号的另一格式模板…。原具名已闭；维持后判。 |
| MyOS2:223:U223-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-83，01a29372-96a7-74a2-855e-ebb2352adf91，2026-12-20T20:47:01.755+08:00 | 技术待证 | f87b6085b1a0/62bc7bbd29f8 /new_technical_gap L395/7aa15f6b03a5；AD254.L485；D.L27994 | 一字固定模型支持条件和编号。实际构建选体、待处理集归属及选择的真实时序仍需同一实例原始证据。。当前题与此物证独立。 双向证据不足；22字段、4判据。 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-223，01a29388-0050-7c21-9f0f-dfa86ec67c02，2026-12-20T21:11:26.229+08:00 | 维持已闭 | 030112e58c5a/5e9a02bd6940 L235–237/3238be2c1c4a；AD254.L486；D.L28139 | ## R223-01 · 入口格的初值、局部类型与读字出处 293 要求把内层初始 int 0、两个原字及过滤逐层追踪，并逐格区…。原具名已闭；维持后判。 |
| MyOS2:224:U224-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-84，01a293a2-fa5b-78f0-974c-870a76ac0865，2026-12-20T21:36:28.016+08:00 | 技术待证 | 1031eea0aeac/03eb91bfa6d5 /new_technical_gap L416/6e3d503a5491；AD254.L487；D.L27995 | 阶段 2 八个有效稳定短项夹具及独立 N L74 投影。实际构建选体和同一短项实例事实待证。。当前题与此物证独立。 双向证据不足；22字段、4判据。 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-224，01a293b4-afe2-7703-b02f-032955559976，2026-12-20T21:59:10.227+08:00 | 维持已闭 | f7e839029ad0/720915410e09 L316/aaef8157cfc4；AD254.L488；D.L28140 | R224-01（本席首登，OPEN）限于报告对前件已签时刻的出典。T L38 给出 D_frozen_at，T L33 的 D …。原具名已闭；维持后判。 |
| MyOS2:225:U225-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-85，01a293cd-2dde-72b1-b120-daf3a098d20e，2026-12-20T22:19:23.910+08:00 | 技术待证 | edd14796a535/44f958b07364 /new_technical_gap L40/f7ae2f8afa7d；AD254.L489；D.L27996 | 固定源码下八案的首字普通值模型。指定实际构建及同一对象的有序实例证据待取。。当前题与此物证独立。 双向证据不足；22字段、4判据。 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-225，01a293df-315e-7132-9b55-152343c92dfa，2026-12-20T22:46:44.195+08:00 | 维持已闭 | 189fa8eb9d48/5e72aa415134 L327–329/44f789e363f7；AD254.L490；D.L28141 | ## R225-01 · M、T 的 U225 实际登记出处 本批新增开放文档。 固定 exec edd14796a535 的 …。原具名已闭；维持后判。 |
| MyOS2:226:U226-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-86，01a293fc-6e9b-7443-966d-da8e495a920c，2026-12-20T23:13:14.678+08:00 | 技术待证 | 24f58445072b/bd9fe22ce6c9 /new_technical_gap L43/bc1f93b071ab；AD254.L491；D.L27997 | 固定源码与九个有效稳定池快照的纯查询源模型。指定构建的有效选体、同一实际池中分开三次接口求值及工作线程回收调用可达性均未取得实证。选体与纯查询有序原证是本条门的范围。回收另查活…。当前题与此物证独立。 双向证据不足；22字段、4判据。 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-226，01a29411-bec4-7130-8899-755562716f67，2026-12-20T23:44:52.419+08:00 | 维持已闭 | f136ed264db4/c1926bb0d6ab L315/bb8cf887cee8；AD254.L492；D.L28142 | R226-01 · 两个首登引注把全文摘要配给了局部行窗。 M226 L63 与 T226 L121 均在本批 U226-01 …。原具名已闭；维持后判。 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-226，01a29411-bec4-7130-8899-755562716f67，2026-12-20T23:44:52.419+08:00 | 维持已闭 | f136ed264db4/c1926bb0d6ab L325/143b8f31d06b；AD254.L493；D.L28143 | R226-02 · 历史签署索引的精确键解析为不同类型。 D226 L49 的 /original_source_signatu…。原具名已闭；维持后判。 |
| MyOS2:227:U227-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-87，01a2942f-eed8-7cd1-a93d-402504678354，2026-12-21T00:11:30.993+08:00 | 技术待证 | 4e2486c25b41/aea4ec745128 /new_technical_gap L41/5a277a45ec9c；AD254.L494；D.L27998 | 八份有效稳定 E820 表的源级区间与分类请求。实证门限于指定构建和同一有效表的诊断请求接收。。同一构建、同一区间且能建立关联时可共用固件范围身份；E820 类型、消费者与 PnP 来源及原标志字分别取实。 双向证据不足；20字段、4判据。 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-227，01a29442-8771-7ca1-9855-47910cbf057e，2026-12-21T00:35:24.641+08:00 | 维持已闭 | 9f45df56fa73/be16a45c9bb1 L277–286/f13018491258；AD254.L495；D.L28144 | CORE-KERNEL-E820-MAP-LABELS-227::R227-01 开放。U227-01 的专题范围与准入条件有文…。原具名已闭；维持后判。 |
| MyOS2:228:U228-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-88，01a2945f-02de-7380-96ba-63797f59c4c8，2026-12-21T01:08:35.453+08:00 | 技术待证 | 653a77340578/3dd9c3427c38 /new_technical_gap L43/b6be043c02b3；AD254.L496；D.L27999 | 该五参接口在指定构建中的同次入口及结果消费。须能同源关联输入、指针条件、已返回 N 与可选周期 C，各保留单位。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | 维持已闭 | 4ebd588472de/06d5971f2012 L335/ccab1745561d；AD254.L497；D.L28145 | CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 · 构建条件的两处行窗…。原具名已闭；维持后判。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | 维持已闭 | 4ebd588472de/06d5971f2012 L339/3f962ccb981c；AD254.L498；D.L28146 | CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 · 16 项项目规范的…。原具名已闭；维持后判。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | 维持已闭 | 4ebd588472de/06d5971f2012 L341/f3b708bd47e0；AD254.L499；D.L28147 | CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 · 六条金丝雀原行的比…。原具名已闭；维持后判。 |
| MyOS2:229:U229-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-89，01a29493-df40-7b93-a245-220a81502201，2026-12-21T02:05:11.210493+08:00 | 技术待证 | bbab61ed8fc5/fd3b4d568a2e /new_technical_gap L44/982ee9bada3a；AD254.L500；D.L28000 | 指定构建实际调用有符号纳秒三个接口时，对应入口、同一时基的按值实参和直接 int 或包装 bool 的实际用途。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 首版新增开放；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-229，01a294a7-a7c7-7360-a04a-958b422c9835，2026-12-21T02:25:53.957+08:00 | 维持已闭 | 4196f1a33f6c/2258dbcbfac9 L375/4be5691ebe90；AD254.L501；D.L28148 | 本席首次登记 CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01，签为本批新增开放文…。原具名已闭；维持后判。 |
| MyOS2:230:U230-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-90，01a294c2-3080-7433-97fa-760762b0b96e，2026-12-21T02:51:28.323760+08:00 | 技术待证 | a17d072bca0f/459cf9b5ac2b /new_technical_gap L43/7842da0ce81f；AD254.L502；D.L28001 | 指定构建选择 FAT 游标四个内联入口，实际同一游标操作顺序、编号及 bool 结果的消费归属待证。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-230，01a294d0-e160-7513-9ed7-da2d0ee67d63，2026-12-21T03:08:36.961+08:00 | 维持已闭 | cc53830f3725/b8d5866bdd9f L132/ce9e909184f7；AD254.L503；D.L28149 | 本席首次登记 CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01。C300 L408 明定“D2…。原具名已闭；维持后判。 |
| MyOS2:231:U231-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-91，01a2afde-8106-77d0-bc93-a272e57ba1d5，2026-12-26T09:14:53.262042+08:00 | 技术待证 | 93e971b89b89/9fb8afaa2820 /new_technical_gap L44/4a1db84c7b3b；AD254.L504；D.L28002 | 指定构建中四项 VFS 查询的真实选用、同一 inode 与超级块原标志、各实读顺序和带类型返回值的真实消费者。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-231，01a2afef-fc1d-7303-889c-5a2e5740414a，2026-12-26T09:34:04.655+08:00 | 维持已闭 | eedaccd8a4c3/d450540538dd L133–135/57baea905937；AD254.L505；D.L28150 | ## R231-01 D231 三处历史图来源窗缺五格 D231 L408 的三个 /retained_historical_g…。原具名已闭；维持后判。 |
| MyOS2:232:U232-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-92，01a2b00e-34ab-7e13-8a97-2e14298714f9，2026-12-26T10:06:28.313459+08:00 | 技术待证 | 96d61c257a5b/850cb82bdc8b /new_technical_gap L39/b68a07fa1147；AD254.L506；D.L28003 | 指定构建中，同一次有效 PCI 总线对象所绑定根表、路由前的基础和扩展槽身份、实际选中成员和回调返回的直接消费。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-232，01a2b020-a6d0-7a31-8e63-39cfcc561dd4，2026-12-26T10:28:28.128+08:00 | 维持已闭 | 54addc3422bf/f4a36b28a065 L162–164/ce0667f3cd1a；AD254.L507；D.L28151 | ## R232-01 的原笔与 100 个实际属性键 D232 L4120 的 /retained_historical_gra…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-232，01a2b020-a6d0-7a31-8e63-39cfcc561dd4，2026-12-26T10:28:28.128+08:00 | 维持已闭 | 54addc3422bf/f4a36b28a065 L280–282/072c8fda31ca；AD254.L508；D.L28152 | ## R232-02 的授权原句与首笔 C302 L433 明列“引用上段须切实质句及含尾指纹”。上段 L431 是一条完整的授…。原具名已闭；维持后判。 |
| MyOS2:233:U233-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-93，01a2b03f-69ca-7831-80fd-d47814ffd893，2026-12-26T11:00:55.073221+08:00 | 技术待证 | 1887885a9b4a/907ed5d9a69c /new_technical_gap L460–480/3e204b809a49；AD254.L509；D.L28004 | 指定构建中，同一设备识别字 W75/W76/W78 的三个实际消费、有类型返回、软件标签类别和固定端口内部槽直接消费者。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-233，01a2b054-b787-7681-81ab-3d1056f227a6，2026-12-26T11:25:34.542+08:00 | 维持已闭 | 32f69d0dab5a/21670cf4c61f L163–165/eb0daa5cfdde；AD254.L510；D.L28153 | ## R233-01 首登与独立复现 D233 L332、333 将第 226、227 批的原关联分别指向 D231 L328、…。原具名已闭；维持后判。 |
| MyOS2:234:U234-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-94，01a2b072-6d4b-7f93-9377-9a12ebbeba23，2026-12-26T11:55:39.638757+08:00 | 技术待证 | 18df5fdb3297/b7e19df11492 /new_technical_gap L455–475/297e975d3efc；AD254.L511；D.L28005 | 指定构建中同一设备同一采集时点的扩展能力起点、C/V/D1/D2 角色、普通字原值与相应有类型结果及其实际用途。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-234，01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0，2026-12-26T12:19:26.415+08:00 | 维持已闭 | 5921852b2a59/0f10930d4173 L159–161/cd7d52e3f634；AD254.L512；D.L28154 | ## R234-01 五个旧图格的前审行错位 D234.L423 的 /retained_closed/R231_01/rema…。原具名已闭；维持后判。 |
| MyOS2:235:U235-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-95，01a2b0aa-f251-7f13-942b-d99dc2c13315，2026-12-26T12:58:37.533612+08:00 | 技术待证 | 86f1323a969d/6b8123553def /new_technical_gap L465–485/eb5296da3e9c；AD254.L513；D.L28006 | 指定构建中同一端口、同次采集的 PCIe 能力起点，三个有名链路寄存器的存在性与原字，直接消费的类型、数值和用途。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| MyOS2:236:U236-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-96，01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00，2026-12-26T18:45:51.761595+08:00 | 技术待证 | 360b02f915bb/4ec1186c6baf /new_technical_gap L441–461/df6bdd331424；AD254.L514；D.L28007 | 指定构建和同一 PCI 功能同次配置头布局、BAR 槽号、各原字的角色和存在性、64 位搭档或 ROM 偏移与原值，以及对应直接消费者。。仅直接关联同次 BAR 对应设备及同一资源范围时可共用身份；BAR 原字及低位与 PnP 属性各有编码。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-236，01a2b203-d90b-73c1-b5e8-184a87518297，2026-12-26T19:19:16.089+08:00 | 维持已闭 | 1746af8b7482/a7d12dd6dbc3 L153–155/c8695fc94e83；AD254.L515；D.L28155 | ## R236-01 D 的第 450 行出典缺项 D 的新技术门使用四个不同位置。D236.L459 的 /new_techn…。原具名已闭；维持后判。 |
| MyOS2:237:U237-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-97，01a2b226-d91e-7e12-a78e-161d168dae67，2026-12-26T19:50:16.641381+08:00 | 技术待证 | e355cab05900/c0d0467dc143 /new_technical_gap L465–485/3ba99d4f6807；AD254.L516；D.L28008 | 指定构建中同一桥功能与一次同源观察的头型、窗口种类、成对低段与适用的成对高段，及同一区间的直接消费者。。直接关联同次桥记录和同一 I/O 或内存范围时可共用范围身份；窗口转发与 PnP 布局另需各自证据。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-237，01a2b23d-9e86-71f3-b040-87aeb5fbc3d0，2026-12-26T20:23:10.660+08:00 | 维持已闭 | 5c0d1e365d34/32db96860460 L177–179/764bb8e008b8；AD254.L517；D.L28156 | ## R237-01 符号命中没有完整的本件单行出处 E237.L28 的 /consumption_index/symbol_…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-237，01a2b23d-9e86-71f3-b040-87aeb5fbc3d0，2026-12-26T20:23:10.660+08:00 | 维持已闭 | 5c0d1e365d34/32db96860460 L209–211/7fc166ba3af2；AD254.L518；D.L28157 | ## R237-02 U236-01 的判据索引与冻结位置 FIRST237.L5264 的 /first_comparison…。原具名已闭；维持后判。 |
| MyOS2:238:U238-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-98，01a2b263-b3d8-7ff0-8187-4702f0dd1a2d，2026-12-26T20:58:40.191626+08:00 | 技术待证 | 4d0667cc35aa/e52b0c25856c /new_technical_gap L8252–8272/561780e99b54；AD254.L519；D.L28009 | 指定构建、同一 PCI 功能、一次同源观察中同一 PM 能力的 PMC、PMCSR 字与同查询消费者。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| MyOS2:239:U239-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-99，01a2b2a5-35a5-77d3-b84c-e9d409838023，2026-12-26T22:13:13.491278+08:00 | 技术待证 | 543c9318f48f/89b0ab70df72 /new_technical_gap L880–900/3520b25f958c；AD254.L520；D.L28010 | 指定构建和同一 PCIe 功能。绑定传统 0x10 能力起点、Device Capabilities +0x04 u32、Device Control +0x08 u16 的读…。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-239，01a2b2bf-6693-7d20-8b71-b98ad239c7ac，2026-12-26T22:44:57.831098+08:00 | 维持已闭 | 66a504e80238/72ff0816e4c4 L163/e57bd06da93d；AD254.L521；D.L28158 | R239-01 · 原件 2ad44456e4cf。A239.L25、B239.L25 均把限定 ID MyOS2:239:U2…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02 | 首版逐项文字诊断，见集合／首退；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-239，01a2b2bf-6693-7d20-8b71-b98ad239c7ac，2026-12-26T22:44:57.831098+08:00 | 维持已闭 | 66a504e80238/72ff0816e4c4 L167–169/f829f264a33b；AD254.L522；D.L28159 | R239-02 · 原件 d1877042545e。C309.L152 要求对每一槽列出后签消费。E239.L94 的 /con…。原具名已闭；维持后判。 |
| MyOS2:240:U240-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-100，01a2b2eb-6e12-7411-99e1-63f165ffdbac，2026-12-26T23:24:36.764624+08:00 | 技术待证 | d061f4e639bd/647877a061ad /new_technical_gap L950–970/677afdf239e6；AD254.L523；D.L28011 | 指定构建下同一 PCIe 端口与物理插槽，绑定 Slot Implemented、三个实际槽字与同次指示灯或在位字段消费者。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| MyOS2:241:U241-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-101，01a2b5dd-f094-7cb2-a7c6-f4b6d058f47d，2026-12-27T13:09:41.582692+08:00 | 技术待证 | 3dbc6507b24f/797d9ad2d5f1 /new_technical_gap L937–957/627b27fbe2c7；AD254.L524；D.L28012 | 指定构建下同一 PCI 功能的 0x0004 功率预算条目、同次选择与归属、三槽和直接预算字段消费。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-241，01a2b5fa-316f-70d1-8cc0-061cea8dc10a，2026-12-27T13:53:39.967838+08:00 | 维持已闭 | 552830d984fc/ab2c0aa2b58f L164/6d65b85ab3a3；AD254.L525；D.L28160 | R241-01 签 OPEN。 上海 2026-12-27T13:37:52.853344+08:00，首退原件短 SHA 25…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-241，01a2b5fa-316f-70d1-8cc0-061cea8dc10a，2026-12-27T13:53:39.967838+08:00 | 维持已闭 | 552830d984fc/ab2c0aa2b58f L184/a527c6dad99b；AD254.L526；D.L28161 | R241-02 签 OPEN。 上海 2026-12-27T13:47:22.852370+08:00，首退原件短 SHA aa…。原具名已闭；维持后判。 |
| MyOS2:242:U242-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-102，01a2b626-4a23-7f73-85c6-e1a08bb4b93e，2026-12-27T14:37:12.645596+08:00 | 技术待证 | 5df11af3e106/b598ce42ceb0 /new_technical_gap L887–907/570d4abb6335；AD254.L527；D.L28013 | 指定构建下同一普通 FAT 卷、活动超块路径与同次分配。核 FSInfo 字节或默认值的来源和实际表项消费。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-242，01a2b649-8c17-7002-baba-86b5e82018f4，2026-12-27T15:21:24.560323+08:00 | 维持已闭 | 06253f424db5/88e127c54bf8 L230/c6c664524fb8；AD254.L528；D.L28162 | R242-01 OPEN。 M.L499–505 原窗 7d9b6c799d51，M.L501–503 原行 f6245b6a4…。原具名已闭；维持后判。 |
| MyOS2:243:U243-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-103，01a2b676-c112-7bb0-9b8d-e752b02c0a46，2026-12-27T15:59:36.399239+08:00 | 技术待证 | 248f7d64c185/7f0b35cc318a /new_technical_gap L954–974/2258f5677dab；AD254.L529；D.L28014 | 指定构建、同一 PCI 功能、同次使用的 MSI 或 MSI-X 能力身份与实际布局，按所选支路关联实际控制、槽位、相对坐标及直接字段消费者。。同一设备及中断接收者有直接关联时可共用身份；MSI/MSI-X 数据与 PnP IRQ 的触发标志各需取证。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01 | 首版逐项 OPEN，L551；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-243，01a2b695-bf7d-77a1-b86c-208bd2eac294，2026-12-27T16:41:46.210754+08:00 | 维持已闭 | 041d0332cc3b/e3fec1f57ba6 L229–231/0b2c3de738df；AD254.L530；D.L28163 | ## 本席首退 R243-01 与 D00-243 R243-01 在本席原生轮首次登记于 2026-12-27T16:32:0…。原具名已闭；维持后判。 |
| MyOS2:244:U244-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-104，01a2b6c2-286b-78e2-b766-5aea96113753，2026-12-27T17:19:14.366661+08:00 | 技术待证 | 2e03e7f85cb8/7608a74ba5e8 /new_technical_gap L1025–1045/1e824de5c4f6；AD254.L531；D.L28015 | 同一功能的传统 PCIe 0x10 起点，设备报告能力/使能/检测，以及按实际角色分支解释根控制与根能力。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-244，01a2b6e2-89e8-79c1-837a-4b1c26d9ac98，2026-12-27T18:10:19.919866+08:00 | 维持已闭 | 4909d7899add/bee5d0f4515a L255/aa24ef05ade7；AD254.L532；D.L28164 | R244-01 OPEN，正式文档首退。 D244.L1047（含尾 5e38ef5bd1cd）的 /first_signatu…。原具名已闭；维持后判。 |
| MyOS2:245:U245-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-105，01a2b717-2832-70b0-853d-176c536013ec，2026-12-27T18:50:54.359942+08:00 | 技术待证 | 65de55f7a5ef/9e9a2d64b995 /new_technical_gap L586–606/3c5aa8b4f6e9；AD254.L533；D.L28016 | 同一物理 PCIe 链路上 E 与 RP 的传统 0x10 能力、L0s/L1 支持/控制、时延原码及 CLKREQ。。当前题与此物证独立。 双向证据不足；20字段、5判据。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:26:18.287257+08:00 | 维持已闭 | 05c34fc66ec7/79d6e7fabe27 L222/85dc8282f7fb；AD254.L534；D.L28165 | R245-01 OPEN。 首签 2026-12-27T19:26:18.287257+08:00，首退值签 8b1bf3847…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:28:04.538877+08:00 | 维持已闭 | 05c34fc66ec7/79d6e7fabe27 L223/7a9b984d61a6；AD254.L535；D.L28166 | R245-02 OPEN。 首签 2026-12-27T19:28:04.538877+08:00，首退值签 02506e3f5…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-03 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:31:40.621903+08:00 | 维持已闭 | 05c34fc66ec7/79d6e7fabe27 L224/dab6a9e5ef19；AD254.L536；D.L28167 | R245-03 OPEN。 首签 2026-12-27T19:31:40.621903+08:00，首退值签 6a341ef06…。原具名已闭；维持后判。 |
| MyOS2:246:U246-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-106，01a2b764-20b1-7943-989e-10bb71f28c02，2026-12-27T20:16:04.779651+08:00 | 技术待证 | ac55374e0122/e42c1a0a24d7 /new_technical_gap L47/64864d339d21；AD254.L537；D.L28017 | 同一题给 PCI 功能的三处能力：传统 0x10 的 v2 LTR，两处独立 0x18、0x1e 的容忍值与阈值。。当前题与此物证独立。 双向证据不足；15字段、5判据。 |
| CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246::R246-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-246，01a2b782-6621-7d71-a196-566d105685f5，01a2b782-7516-7d72-9a5f-68df69063bcb，2026-12-27T20:52:44.829711+08:00 | 维持已闭 | 69bb35cdb2b7/1ce26bc394dd L283/bc610a471189；AD254.L538；D.L28168 | R246-01 OPEN，公开 D 件登记本机封存路径。 D.L12 / 5ba38ef7250b 的 source_versi…。原具名已闭；维持后判。 |
| MyOS2:247:U247-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-107，01a2b7af-860a-73c1-9329-14e0f02293ca，01a2b7af-959c-7213-9462-6988be66937b，2026-12-27T21:43:23.044183+08:00 | 技术待证 | 2d007caa6834/d075ff8e0d87 /first_technical_gate L6519/ef91fd978f03；AD254.L539；D.L28018 | 指定实际构建和 FAT 卷的一条可区分对象链，查找的原短项、返回 inode 私有对象，下一次传入父目录、输出缓冲的目标短项。。当前题与此物证独立。 双向证据不足；19字段、4判据。 |
| CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247::R247-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-247，01a2b7d9-6e9d-79d1-87ef-4b9ad6dafbe8，01a2b7d9-8263-7621-82b5-42431cdf3f6c，2026-12-27T22:34:41.782164+08:00。本席 57a2a9549ea0，2026-12-28 01:48:42.779080 | 维持已闭 | 2d92b602ff1a/b7c6bb58f22e L187/2ff5edd4f2aa；AD254.L540；D.L28169 | R247-01 OPEN。 Q27 的源 Blob 9b834043d7c7，L199–203 的 116 字节短签 635a3…。原具名已闭；维持后判。 |
| MyOS2:248:U248-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-108，01a2b812-54cd-7193-ab70-66a65bbf1760，01a2b812-661c-7233-843f-3c583c3c044e，2026-12-27T23:31:33.282161+08:00 | 技术待证 | 773ea4f31cef/78eadfdae6f5 /new_technical_gate L1767–2534/d3e6558f2a8a；AD254.L541；D.L28019 | 指定构建中一个可区分 PCIe 功能同一配置视图的 VC 端口与所选资源记录及实际读取、采用。。当前题与此物证独立。 双向证据不足；22字段、4判据。 |
| MyOS2:249:U249-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-109，01a2b86e-3da8-7441-830b-24441adb3fbe，01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e，2026-12-28 01:09:11.910906 | 技术待证 | bd9bffee224a/80041aa1c29f /first_technical_gate/original L5488–5650/ecc9db97111c；AD254.L542；D.L28020 | 指定构建、同一 PCIe 功能和配置视图下 REBAR 第一对 C/T 的大小支持与当前码、同一实例真实请求、本功能传统所选 BAR 槽及采用。。若明确关联到同次同一资源对象可共用资源身份；可调容量与 PnP 原标志字分开。 双向证据不足；21字段、4判据。 |
| CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249::R249-01 | 首版逐项 OPEN，L604；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-249，01a2b891-fce8-7260-ad8e-5d2e3aaf710e，01a2b892-0ad2-7fe2-9db6-731104387aab，2026-12-28 01:57:29.945274。本席 4f98739e763e | 维持已闭 | f21383539878/cea3062261ef L234/e7dcda3227ee；AD254.L543；D.L28170 | E249 的 source_quote_index 对 A、B 都把五类已实际用到的来源记入 unused。最直接的一格是 C1…。原具名已闭；维持后判。 |
| MyOS2:250:U250-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-110，01a2ba21-d988-7300-a515-9cca04aa7079，01a2ba21-e1d0-7582-bf0f-d994efa536c0，2026-12-28T09:03:22.439819+08:00 | 技术待证 | 9bb78cf23db5/a4894c368943 /first_technical_gate L914–1017/fe2b1ad7e49f；AD254.L544；D.L28021 | 指定构建中同一 PCIe PF 的 SR-IOV 数量、VF 候选路由/设备号及页尺寸的实际采用。。当前题与此物证独立。 双向证据不足；21字段、4判据。 |
| CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250::R250-01 | 首版逐项 OPEN，L640；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-250，01a2ba47-7cf9-7d00-b30b-327d31eb187f，01a2ba47-85e4-74b2-8a97-a166d6c33eb2，2026-12-28T09:54:11.852378+08:00 | 维持已闭 | 91e36d796a73/ea5c3bb6a5bf L286/cba1f514e5ed；AD254.L545；D.L28171 | R250-01 历史技术门的字段原窗跨入下一键。 本席从 76 份首次技术原件重开 99 个根、351 项有序实质判据和 1,3…。原具名已闭；维持后判。 |
| CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250::R250-02 | 首版逐项 OPEN，L641；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-250，01a2ba47-7cf9-7d00-b30b-327d31eb187f，01a2ba47-85e4-74b2-8a97-a166d6c33eb2，2026-12-28T09:54:23.521143+08:00 | 维持已闭 | 91e36d796a73/ea5c3bb6a5bf L330/e688fbfd9e69；AD254.L546；D.L28172 | R250-02 B 的依赖来源键采用了另一张图的地址。 C320.L113 要求辅助依赖在本格给出输入端点、次序和自己的原键。B…。原具名已闭；维持后判。 |
| MyOS2:251:U251-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-111，01a2bf28-bd26-7de2-a86e-649e68273210，01a2bf28-c8af-7863-8c09-f54f07576d11，2026-12-29T08:28:28.539768+08:00 | 技术待证 | da8485a61841/b780abccb88e /first_technical_gate L573–2022/96e3cef4a816；AD254.L547；D.L28022 | 指定构建中同一可识别磁盘，其主 GPT 头、表位置、所选项的首末 LBA 与该次分区区间登记的真实采用。。当前题与此物证独立。 双向证据不足；22字段、4判据。 |
| CORE-KERNEL-GPT-ENTRY-EXTENTS-251::R251-01 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-251，01a2bf44-b903-75e0-b07b-3501005100e5，01a2bf44-c167-7c52-a6da-8b9570c484dc，2026-12-29T09:04:54.616576+08:00 | 维持已闭 | 23427e714412/3d62518a2c5c L319/9a98ea3aeb46；AD254.L548；D.L28173 | R251-01 OPEN。C321.L411 要求按旧具名原件重建签名，并用原键定位历史整节点。D、E 把249的成员与集合两个…。原具名已闭；维持后判。 |
| CORE-KERNEL-GPT-ENTRY-EXTENTS-251::R251-02 | 首版OPEN；254 维持已闭 | MYOS2-LEAD-002-CODEX-REVIEW-251，01a2bf44-b903-75e0-b07b-3501005100e5，01a2bf44-c167-7c52-a6da-8b9570c484dc，2026-12-29T09:04:58.358472+08:00 | 维持已闭 | 23427e714412/3d62518a2c5c L335/a8d137294d25；AD254.L549；D.L28174 | R251-02 OPEN。D251.L4737（679755274c3b）的六列账为 R246-01 登记首次发表 I246.L…。原具名已闭；维持后判。 |
| MyOS2:252:U252-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-112，01a2bf6d-2caf-76e0-b8ed-8b9642bce006，01a2bf6d-35b1-7ac3-9a34-37c5e7d22c53，2026-12-29T09:40:55.564846+08:00 | 技术待证 | 89d77ef909b3/e1b528266625 /first_technical_gate L420–444/8a931d876be0；AD254.L550；D.L28023 | 指定构建及同一普通 FAT 卷、挂载实例和缓冲，观察七字段复制、校验返回和几何写入的真实消费。。当前题与此物证独立。 双向证据不足；24字段、4判据。 |
| CORE-KERNEL-FAT-BPB-GEOMETRY-252::R252-01 | 首版OPEN；254 本期签闭 | MYOS2-LEAD-002-CODEX-REVIEW-252，01a2bf82-c712-76a2-9146-502bb145d27e，01a2bf82-d094-7aa3-a901-fcc085e29c3b，2026-12-29T10:08:04.226268+08:00 | 维持已闭 | 2c9f6ef2068c/97cb126e184f L322–329/8a0329567c95；AD254.L551；D.L28175 | R252-01 OPEN。 C322.L456 要求逐笔回源并用精确短键代替传抄上代整份索引，L472 要求给出本件实际消费。D…。原具名已闭；维持后判。 |
| CORE-KERNEL-FAT-BPB-GEOMETRY-252::R252-02 | 首版OPEN；254 本期签闭 | MYOS2-LEAD-002-CODEX-REVIEW-252，01a2bf82-c712-76a2-9146-502bb145d27e，01a2bf82-d094-7aa3-a901-fcc085e29c3b，2026-12-29T10:08:06.531917+08:00 | 维持已闭 | 2c9f6ef2068c/97cb126e184f L331–339/5cb74a139399；AD254.L552；D.L28176 | R252-02 OPEN。 C322.L117、231–253、468–472 要求把源码实际操作、取到的模型值与未访后继分清。…。原具名已闭；维持后判。 |
| MyOS2:253:U253-01 | 初版技术缺口；254 维持技术待证 | MYOS2-LEAD-002-CODEX-EXEC-113，01a2bfa4-5209-7821-9da1-dd9f1b2a574a，01a2bfa4-5e18-70d0-b9dd-f511d4051d41，2026-12-29T10:53:10.926648+08:00 | 技术待证 | fdcd684858e9/43c08a41257b /new_gate_record/first_technical_gate L1554/7e96d57e4d9a；AD254.L553；D.L28024 | 指定 PCI 功能同次只读观察：头原字与保存值、所选0型 BAR2 原字或桥四字节、U/Q 对应的真实总线身份及实际消费者。只有同次原件已将 PCI 桥功能与该资源记录绑定才能共用所属身份；桥总线号及头字段不提供 PnP flags。 双向证据不足；25字段、4判据。 |
| CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253::R253-01 | 首版OPEN；254 续开 | MYOS2-LEAD-002-CODEX-REVIEW-253，01a2bfbe-aceb-73e3-a278-c9638e0be97b，01a2bfbe-ea92-7091-979f-65bb429c8aac，2026-12-29T11:32:25.749971+08:00 | OPEN，本期单签 23b849b5c69c | e0837647b02d/ba8eed7dcf0a L238–247/3fe2e8134048；AD254.L554；D.L28177 | R253-01 首次文档退项，OPEN。 D 的四个 inputs_read 项把外层发表版和路径与内嵌原稿的 Blob 配在一…。253 原序已修正。新增254发表件的两项历史用处未落在实际总数及复算说明的原窗。 |
| MyOS2:254:U254-01 | 初版技术缺口；254 新增技术待证 | MYOS2-LEAD-002-CODEX-EXEC-114，01a2bff4-3ca3-7f40-bbbd-2e393477d9e2，01a2bff4-4aaf-7a73-8be8-a7d1271bf714，2026-12-29T12:11:13.261406+08:00 | 技术待证 | bb1d67b47a45/04b3cd391ee6 /first_technical_gate/U254-01 L27430/f2f9bc3bb4de；AD254.L555；D.L28025 | 同一真实功能的 PCI-X 命令与状态（或桥同址字段）和 cfg_size 的采用证据。同一次的 PCI-X 功能身份有明确的资源来源映射时可共用所属对象；能力原字和 cfg_size 不能替代描述符身份与使用。 双向证据不足；28字段、4判据。 |
| CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254::R254-01 | 首版OPEN；254 首退 OPEN | MYOS2-LEAD-002-CODEX-REVIEW-254，01a2c009-d2bb-7452-aa65-ddc174e5cb61，01a2c009-dbe9-7543-9e3f-59e84d429839，2026-12-29T12:37:29.627138+08:00 | OPEN，本期单签 7b6f1c6d5c63 | 3fbb4955681e/419a0ae6a55a L253/bccfe8424932；AD254.L556；D.L28178 | R254-01 OPEN，首退。 C324.L345 要求分别保留文档首诊、上次实际判决、原署时序及本次处置。D.L27889–…。151条原错值已保留，153项已与首版和上轮复核。至少四笔“文字诊断”仍遗漏原版的逐项 OPEN 明文，三笔可直接复开原成员签。 |
| CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254::R254-02 | 首版OPEN；254 首退 OPEN | MYOS2-LEAD-002-CODEX-REVIEW-254，01a2c009-d2bb-7452-aa65-ddc174e5cb61，01a2c009-dbe9-7543-9e3f-59e84d429839，2026-12-29T12:37:31.989924+08:00 | CLOSED，本期单签 1dfe4618a1e5 | 3fbb4955681e/419a0ae6a55a L255/9939b524e10d；AD254.L557；D.L28179 | R254-02 OPEN，首退。 D.L26898–26923 输入第223项和 L28083 的 A/original_248…。A248 输入和直接消费均包含 C18.E14。按各期载荷、事件定义及规定样逐一重计66组，末格、全数和原样均已核同。 |
| MyOS2:255:U255-01 | 255作者 FIRST；首笔fb3dcdc421e3 | MYOS2-LEAD-002-CODEX-EXEC-115，01a2c02b-8c29-7b80-a5d7-970ebf83a075，01a2c02b-993c-7da3-a230-50408d044df1，2026-12-29T13:10:09.274711+08:00 | 技术待证 | 本执行 D.L26722–26860／fb3dcdc421e3 | Owner另授范围及对象、同次来源、完整 flags、解释者与采用结果四项判据。 |
| CORE-KERNEL-PNP-RESOURCE-FLAGS-255::R255-01 | 作者初冻空组；本期首退 | MYOS2-LEAD-002-CODEX-REVIEW-255，01a2c042-0891-7720-acd9-528c9b2dd123，01a2c042-1451-7ee3-90b7-09461c363add，2026-12-29T13:36:23.771099+08:00 | OPEN，64c452c5d34b | E.L5647、5825、5844与所列 A/B 原行 | E 的成对首因字段只给 A 限定键。逐格回开 B，73个空格的根键均属 B。原图量值、守卫、事件及空因传递在分别解析时正确。 |
| CORE-KERNEL-PNP-RESOURCE-FLAGS-255::R255-02 | 作者初冻空组；本期首退 | MYOS2-LEAD-002-CODEX-REVIEW-255，01a2c042-0891-7720-acd9-528c9b2dd123，01a2c042-1451-7ee3-90b7-09461c363add，2026-12-29T13:39:05.459273+08:00 | OPEN，bc41409f5960 | D.L28628–28632、28869／D252.L1338–1349、E254.L5187 | 复开五组各96格的坐标窗及各自原指纹窗、254的40/41标记，补齐个人证据件后重签 R255-02。 |

## 本人分签及本批停点

P9 的1/2/3/4/5/7/8/9/11/13按静态文书核对，6核回执外引，10核旧树和六件净增，12按交付类别核。P11 为本人亲读与原件复开，P12 阶段2。完整本地 P9、项目程序及脚本、编译、预处理、链接、Graphviz、VM、实机、真实 I/O、安全测试及密码分析均为 NOT_RUN。待 X18 同轮裁定、256合同和检查点发表回读后封本组5/5，届时本代15/20；在256作者派发前核账，依原十批令另组恢复。本席只交此次独审，采纳与下一份合同另有具名责任人。

P13 六数按输入、缓存输入、缓存写入、输出、推理输出、总计记。近次和累计依各签时原生记录，峰值另列。每签另从两份实物读取规定四案96/52/44/52。原生引用按序号／物理行／UTC／短签；表中签别后缀保留独立复核和更正的真实先后。

| 签别 | 实判 | 上海署时 | 规范签 | 取数返回／材料短签 | P13原生记录 | 近次六数 | 累计六数 | 上下文限 |
| --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| R253-01 | OPEN | 2026-12-29T13:36:14.828807+08:00 | 23b849b5c69c | 493/494/2026-12-29T05:36:12.073Z/8645fc345696 · e66bdd5cd146 | 494/495/2026-12-29T05:36:12.074Z/b926bf321056 | 143626/142361/0/2449/147/146075 | 8178109/7798077/0/31961/3188/8210070 | 258400 |
| R254-01 | OPEN | 2026-12-29T13:36:17.662468+08:00 | 7b6f1c6d5c63 | 498/499/2026-12-29T05:36:14.944Z/1bab6330eb03 · 49247e906720 | 499/500/2026-12-29T05:36:14.944Z/dd4a8dbb9b06 | 146182/143623/0/48/0/146230 | 8324291/7941700/0/32009/3188/8356300 | 258400 |
| R254-02 | CLOSED | 2026-12-29T13:36:20.245740+08:00 | 1dfe4618a1e5 | 503/504/2026-12-29T05:36:17.772Z/81858d479ce1 · e8fe98308138 | 504/505/2026-12-29T05:36:17.773Z/2f7bc18973db | 146393/146179/0/48/0/146441 | 8470684/8087879/0/32057/3188/8502741 | 258400 |
| R255-01 | OPEN | 2026-12-29T13:36:23.771099+08:00 | 64c452c5d34b | 508/509/2026-12-29T05:36:20.379Z/a3b56f7ea7c0 · c2041fb72ff2 | 509/510/2026-12-29T05:36:20.380Z/91a0e959a983 | 146594/146390/0/48/0/146642 | 8617278/8234269/0/32105/3188/8649383 | 258400 |
| D00-253 | OPEN | 2026-12-29T13:36:26.886439+08:00 | f09b223979a2 | 513/514/2026-12-29T05:36:23.873Z/dd6d5ba748c6 · 03a47a7a15af | 514/515/2026-12-29T05:36:23.874Z/b196072b1cd9 | 146799/146591/0/48/0/146847 | 8764077/8380860/0/32153/3188/8796230 | 258400 |
| D00-254 | OPEN | 2026-12-29T13:36:29.873381+08:00 | 32c60b6a613c | 518/519/2026-12-29T05:36:26.981Z/59b28938b00b · 9eb315f14c1a | 519/520/2026-12-29T05:36:26.982Z/64e68a56c4e3 | 146977/146796/0/48/0/147025 | 8911054/8527656/0/32201/3188/8943255 | 258400 |
| D00-255 | OPEN | 2026-12-29T13:36:34.155470+08:00 | 4844f4422f2b | 523/524/2026-12-29T05:36:29.977Z/a663634582d0 · 90e8d2d935a0 | 524/525/2026-12-29T05:36:29.978Z/ca9d8d8b2c38 | 147162/146974/0/48/0/147210 | 9058216/8674630/0/32249/3188/9090465 | 258400 |
| TECH | PASS_BOUNDED_SOURCE_MODEL | 2026-12-29T13:36:36.784288+08:00 | 3362d026b73d | 528/529/2026-12-29T05:36:34.277Z/a66548212a52 · 230ff571e04a | 529/530/2026-12-29T05:36:34.277Z/f5d2d2e6bcff | 147347/147159/0/46/0/147393 | 9205563/8821789/0/32295/3188/9237858 | 258400 |
| FORMAL | RETURN_DOCUMENTATION | 2026-12-29T13:36:42.098583+08:00 | 4b6019e1cd9b | 533/534/2026-12-29T05:36:36.907Z/4e694277d9b6 · a1bc5f3ceb21 | 534/535/2026-12-29T05:36:36.907Z/618088e69617 | 147543/147344/0/45/0/147588 | 9353106/8969133/0/32340/3188/9385446 | 258400 |
| R255-02 | OPEN | 2026-12-29T13:38:27.399805+08:00 | f33e85fd8570 | 610/611/2026-12-29T05:38:23.053Z/6b472d6280ca · 6c309dcc08fd | 611/612/2026-12-29T05:38:23.054Z/09cd7426d177 | 157384/156044/0/1081/221/158465 | 11028352/10634505/0/38004/4910/11066356 | 258400 |
| D00-255-R2 | OPEN | 2026-12-29T13:38:30.741216+08:00 | 37b906c3e7e0 | 615/616/2026-12-29T05:38:27.493Z/a3ea65bb9442 · 66a772aa96b3 | 616/617/2026-12-29T05:38:27.493Z/79e0109e5a58 | 158672/157381/0/50/0/158722 | 11187024/10791886/0/38054/4910/11225078 | 258400 |
| FORMAL-R2 | RETURN_DOCUMENTATION | 2026-12-29T13:38:37.234822+08:00 | b3cae5ddbfd3 | 620/621/2026-12-29T05:38:30.863Z/d3ef20abc981 · b155f04d93b4 | 621/622/2026-12-29T05:38:30.864Z/786a3548cf1f | 158874/158669/0/51/0/158925 | 11345898/10950555/0/38105/4910/11384003 | 258400 |
| R255-02-R2 | OPEN | 2026-12-29T13:39:05.459273+08:00 | bc41409f5960 | 644/645/2026-12-29T05:39:02.481Z/28fa90d653c6 · 9a8e91ca8690 | 645/646/2026-12-29T05:39:02.481Z/1a7fd3e329e4 | 161269/160134/0/172/0/161441 | 11985926/11588176/0/39582/5085/12025508 | 258400 |
| D00-255-R3 | OPEN | 2026-12-29T13:39:09.505927+08:00 | 18ab13e3feed | 649/650/2026-12-29T05:39:05.558Z/3cd1c9460e0f · 84f528119169 | 650/651/2026-12-29T05:39:05.558Z/920d518ea3e7 | 161567/161266/0/52/0/161619 | 12147493/11749442/0/39634/5085/12187127 | 258400 |
| FORMAL-R3 | RETURN_DOCUMENTATION | 2026-12-29T13:39:14.250776+08:00 | 98ce32fc1350 | 654/655/2026-12-29T05:39:09.651Z/e7ee3f2908ad · cba8ef7ba804 | 655/656/2026-12-29T05:39:09.651Z/9d36580c1ef2 | 161771/161564/0/51/0/161822 | 12309264/11911006/0/39685/5085/12348949 | 258400 |

以上各签采用的本人输入峰值均为 159/160/2026-12-29T05:26:21.641Z/3ddfa2d91cc4，近次 243983/230324/0/618/180/244601，累计 3068077/2823533/0/3891/593/3071968，上下文限 258400。最终有效成员签、集合签、技术和正式签以上文逐项标明者为准。

报告签 2026-12-29T13:42:01.466801+08:00，规范签 79e3fe00fd07。本人 MYOS2-LEAD-002-CODEX-REVIEW-255，原生任务 01a2c042-0891-7720-acd9-528c9b2dd123，原生轮 01a2c042-1451-7ee3-90b7-09461c363add，gpt-6.2-astra / max，UNATTESTED。签前回开六件和上述各签，两侧四案96/52/44/52。原生返回 713/714/2026-12-29T05:41:53.645Z/9ba78aad397f，材料短签 7a6bd2802d9a。P13 714/715/2026-12-29T05:41:53.646Z/ea6ea17768a4，近次 174717/173697/0/98/55/174815，累计 13664772/13253496/0/49935/5747/13714707，上下文限 258400。峰值 159/160/2026-12-29T05:26:21.641Z/3ddfa2d91cc4，近次 243983/230324/0/618/180/244601，累计 3068077/2823533/0/3891/593/3071968，限 258400。
