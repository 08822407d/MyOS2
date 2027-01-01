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
- agent-workspace/lead/MYOS2-LEAD-002/339-kernel-apm-bios-views-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/kernel-apm-bios-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/kernel-apm-bios-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/evidence.md
open_questions:
- R255-02
- R258-03
- R262-03
- R265-01
- R265-02
followup_id: CORE-KERNEL-APM-BIOS-VIEWS-269
role_instances:
  coordinator:
    task_id: 01a2c207-c44a-7520-aa66-b4001b613d0c
    canonical: MYOS2-A-X19
    client_model: gpt-6.3-astra
    client_effort: max
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2d0d8-727a-79a1-b1b3-7f3c476c6b02
    canonical: MYOS2-LEAD-002-CODEX-EXEC-129
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2d0f3-482b-74d0-9be0-68f4ca23cf9b
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-269
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2d109-efa1-7c40-aa80-b50110a317ee
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-270
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-129
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-269
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-270
published_by: MYOS2-A-X19
reviewed_exec_short12: 367d0fc19dec
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 17/17/0
independent_recheck_P6: 17/17/0
independent_report_sha256_short12: b6c5e9ac1915
designed_contract_sha256_short12: 8f9bb8515320
D00:
- R255-02
- R258-03
- R262-03
- R265-01
- R265-02
closed_items:
- R268-01
- R268-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第269批独立技术裁定与主线采纳

339 号合同的 APM BIOS 两路独算 324 对全部相符，A/B 实边 339/374。P6 17/17/0，技术定义体 16/16。R268-01、R268-02 关闭，D00-268 全闭。R255-02、R258-03、R262-03、R265-01、R265-02 续开。D00-269 实空，NO_NEW_GATE。裁后 205/5/113/323。

MYOS2-A-X19 核同 339 号合同、执行提交 367d0fc19dec 六件、作者本人 G04 停笔及独审署名，采纳具名独审原判。限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。R268-01 与 R268-02 均闭，D00-268 全闭，D00-269 本批为空。R255-02、R258-03、R262-03、R265-01、R265-02 续开，交第 270 批逐项核实。期末文档已闭 205、开放 5，技术待证保留 113。本批独审的 API 辅助未取得终稿，独审本人独立核毕，未采用该笔。完整本机 P9 与运行未做。

MYOS2-LEAD-002-CODEX-EXEC-129 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8279587456)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-269 提交。MYOS2-A-X19 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-270 提交[后继合同](../340-kernel-efi-boot-map-views-contract.md)。

以下为独审原件，SHA-256 短12 为 `b6c5e9ac1915`。

# 第 269 批 APM BIOS 启动记录与电源代码视图独立审查

独审 MYOS2-LEAD-002-CODEX-REVIEW-269，实例 01a2d0f3-482b-74d0-9be0-68f4ca23cf9b，原生轮 01a2d0f3-5128-7de3-8b38-423131338139。客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。上海时间 2027-01-01T19:31:52.314532+08:00 作成独立原判。

**限定技术 PASS_BOUNDED_SOURCE_MODEL。正式 RETURN_DOCUMENTATION。** A、B 从各自输入得到一致的 324 对结果与 608 次有型展示。R268-01、R268-02 的补证满足各自判闭条件。R255-02、R258-03、R262-03、R265-01、R265-02 续开，照料人为 MYOS2-A-X19。裁后已闭文书 205、开放文书 5、技术待证 113，共 323 项。D00-268 全闭，D00-269 为实空数组。

本人以执行提交 367d0fc19dec、源码 time a039d9803ade 和主线发表 54b869d0e361 为准。技术结论覆盖源码声明、字面宏与下述普通整数模型。编译布局、固件填值、设备状态、能力生效和项目运行均待证，完整本机 P9 为 NOT_RUN。

## 审查依据与冻结实物

本人收到并逐段确认 28 项现行材料的 13 段完整原返，读账短签 54f35f8bd741。另按正文顺序实读 339 合同 578 行、268 采纳及含署名原审 915 行、检查点 256 行，共十段，随后逐段以固定字节核回，短签 2e999fa0b3ea。已发裁定 L100–915 的 816 行与原审短签 5572714f5753 相符。 [339 号合同](https://github.com/08822407d/MyOS2/blob/54b869d0e361/agent-workspace/lead/MYOS2-LEAD-002/339-kernel-apm-bios-views-contract.md) · [268 号裁定及完整原件](https://github.com/08822407d/MyOS2/blob/54b869d0e361/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NVME-IDENTIFY-VIEWS-268-review.md) · [268 号检查点](https://github.com/08822407d/MyOS2/blob/54b869d0e361/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2027-01-01-nvme-identify-views268-reviewed-apm-bios-views269.md)

本人重读作者 EXEC-129 的 G04 及停笔原件，交付提交的唯一父提交为 9b8eaa64e1dd，旧树 2,938 个非树条目的路径、模式和对象 ID 均保留。新树 2,944 个非树条目，只增下列六件，共 5,404,201 字节。主线 G04 时间为 19:09:30，作者本人 G04 为 19:10:41，停笔为 19:11:44.430679。后两件的短签分别为 3b9984cf758f、9c21998f645b。固定及活动 Contents 与 API Blob 一致性据双方回执核同。PR16 核到空页的 issue/行评/reviews 为 106/0/1，PR17 为 540/0/30。本人独立复开本机固定树、Blob 和父子净差异。 [作者交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8279587456)

| 固定件 | Git Blob | 字节 / LF / CR / TAB / SHA-256 短12 | 头部实际版本 / 物理窗 / 用途 |
| --- | --- | --- | --- |
| [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/MANIFEST.md) | df698e63aa7d | 60898/226/0/5/672b0b05c38e | 47/89/104 |
| [kernel-apm-bios-views.md](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/kernel-apm-bios-views.md) | ee8db49149b4 | 17066/172/0/0/791409012282 | 3/22/22 |
| [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/facts-and-boundaries.yaml) | 1cec68cb69cf | 342115/891/0/0/98cf356c01b5 | 3/30/30 |
| [kernel-apm-bios-views-paths.dot](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/kernel-apm-bios-views-paths.dot) | 6fa156e244ad | 497068/942/0/0/5ce9c238cb2a | 3/30/30 |
| [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/deferred-findings.yaml) | 411f9aad541d | 3529637/1596/0/0/b60879dabc21 | 426/2529/3531 |
| [evidence.md](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/evidence.md) | 6c3d7206126b | 957417/528/0/48/2f055b91c67c | 8/144/171 |

逐件检查专有元数据、公开字段、六件全域原字节以及各来源版本、实际行、半开字节、LF/CR/TAB 与短签。E 的 3,062 个节点或实箭头位置和 858 条叶来源关系均回到冻结行。D 的 426 个直接版本有 2,529 窗、3,531 项用途。另从 D268 的原索引逐项核同 363 个历史版本、4,178 个物理窗与 6,077 项原用途，各物理窗重新取字节。

## 从两份底表复算

我先从 H26–34 的声明依次得到 version、cseg、offset、cseg_16、dseg、flags、cseg_len、cseg_16_len、dseg_len。八个 __u16 与一个 __u32 合计 20 个逻辑字节。以 Z123 的 0x040 为起点，九段的有序边界为 040、042、044、048、04a、04c、04e、050、052、054，最后一项与 Z124 的 _pad2 注记相接。Z168 的 packed 修饰外层。time 与现行 master 的 H/Z Blob 分别是 510d558bfcc2、f820532760e9，历史 master e8e60cd19540 的固定树没有此两路径。另按三 ref 复开 CF、PN 的辨版行。 [九个内嵌成员](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/apm_bios.h#L25-L35) · [外层注记](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L121-L125)

A 只取十六进制整量、自己的覆盖列与固定 H；B 只取十进制模板与分量，offset 以低16＋65536×高16合成，d、p 以低8＋256×高8合成。两路分别从 H 的五段宏构造字典，B 的代码、设备定义按逆序查。A 的 L、M 用掩码，B 用余数与整除后乘 256。A 的能力位与各掩码相与，B 逐位用商及余数。x 在各路独立保留 p 的高八位。先分别产出原叶、候选、实访、未访、格、带型展示与有向边，再按（案，列）配对。F2–F5 各仅三格。 [各侧底表及覆盖](https://github.com/08822407d/MyOS2/blob/54b869d0e361/agent-workspace/lead/MYOS2-LEAD-002/339-kernel-apm-bios-views-contract.md#L186-L233) · [逐列规则](https://github.com/08822407d/MyOS2/blob/54b869d0e361/agent-workspace/lead/MYOS2-LEAD-002/339-kernel-apm-bios-views-contract.md#L235-L251)

以 F1–F5 的代码 1 验证五域分流，得到 APM_STATE_STANDBY、APM_STATE_ENABLE、APM_STATE_ENGAGE、APM_SYS_STANDBY、APM_DISABLED。F6 的 0 命中 APM_SUCCESS，F7 的 0x53 命中 APM_NO_ERROR。F8 的错误码 4 和设备 0x00ff 均得到有型 UNLISTED，其 L/M 为 00ff/0000，能力真位为 1、3、5、7，x 为 8000。F9 的事件 0x0e 与整设备 8000 分别命中 APM_HIBERNATION_RESUME、APM_DEVICE_BATTERY。F10 的 0x40 与 0001 分别命中 APM_STATE_OEM_DEV、APM_DEVICE_ALL。

M1 的 B 先获 offset 低量 22136，再于高量直接停，三个长度仍完整。M2 只失去 flags。M3 的 N 于 t 停，c 自己有值 1，N 的 c 后缀没有箭头。M4 的 N 已访 t=0，再于 c 停。M5 的 B 首访 d.low 即停，d.high=1 作为未访候选保留，I/L/M 都追到同一叶。M6 的 B 已取 p.low=129，再缺 p.high；八个位和 x 都传播同根，展示为空。

A 的实边按供应者到消费格核，B 的 DOT 声明按文字解析节点和实体箭头，对照消费格到供应者的实际端点、序数、实访类型、值和根。B 的 200 个声明叶中，M5.d.high 从未形成实边。A 有 164 个声明叶。完整 648 格和 713 条实边均核到固定物理行；对每案每列另以 E 配对行验证 T 案行、原始表头、列、值、覆盖、宏或完整查询域。 [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/facts-and-boundaries.yaml) · [kernel-apm-bios-views-paths.dot](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/kernel-apm-bios-views-paths.dot) · [evidence.md](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/evidence.md#L48-L373)

| 案 | 每侧格/V/D/P/空/展示 | A 原叶边/上游边/实边 | B 原叶边/上游边/实边 | 每侧整数零/真/假/UNLISTED |
| --- | --- | --- | --- | --- |
| F1 | 26/26/0/0/0/26 | 13/14/27 | 16/14/30 | 1/2/6/1 |
| F2 | 3/3/0/0/0/3 | 2/2/4 | 2/2/4 | 0/0/0/0 |
| F3 | 3/3/0/0/0/3 | 2/2/4 | 2/2/4 | 0/0/0/0 |
| F4 | 3/3/0/0/0/3 | 2/2/4 | 2/2/4 | 0/0/0/0 |
| F5 | 3/3/0/0/0/3 | 2/2/4 | 2/2/4 | 0/0/0/0 |
| F6 | 26/26/0/0/0/26 | 13/14/27 | 16/14/30 | 15/0/8/0 |
| F7 | 26/26/0/0/0/26 | 13/14/27 | 16/14/30 | 1/8/0/0 |
| F8 | 26/26/0/0/0/26 | 13/14/27 | 16/14/30 | 1/4/4/2 |
| F9 | 26/26/0/0/0/26 | 13/14/27 | 16/14/30 | 2/4/4/0 |
| F10 | 26/26/0/0/0/26 | 13/14/27 | 16/14/30 | 3/4/4/0 |
| M1 | 26/25/1/0/1/25 | 13/14/27 | 16/14/30 | 1/2/6/1 |
| M2 | 26/25/1/0/1/25 | 13/14/27 | 16/14/30 | 1/2/6/1 |
| M3 | 26/24/1/1/2/24 | 13/13/26 | 16/13/29 | 0/2/6/1 |
| M4 | 26/24/1/1/2/24 | 13/14/27 | 16/14/30 | 1/2/6/1 |
| M5 | 26/22/1/3/4/22 | 13/14/27 | 15/14/29 | 1/2/6/0 |
| M6 | 26/16/1/9/10/16 | 13/14/27 | 16/14/30 | 1/0/0/1 |
| whole | 324/304/6/14/20/304 | 164/175/339 | 199/175/374 | 28/32/56/8 |
| sample | 104/88/3/13/16/88 | 52/55/107 | 63/55/118 | 3/8/16/4 |

另以相同顺序汇总 26 列，对照 T、A、B 的逐列汇总均相符。四个指定样 F8/M3/M5/M6 合计每侧 104 格，双图共 208 格、176 个有型结果、32 个空值、176 次展示、225 条实边。每次签署所取实物还包括相应 104 个 E 对行。 [kernel-apm-bios-views.md](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/kernel-apm-bios-views.md#L108-L160)

## 引文、定义体与两项判闭

六件实际前缀扫描依 M/T/A/B/D/E 为 1/0/0/0/0/16。M126 的协议题名与已发布协议 L22 的完整原行相同。逐槽重取标签、开栏、源码各行、含尾 LF 的闭栏，独审 P6 17/17/0。E 的 16 槽另核实际父定义、原窗及断言，定义体 16/16。

| 槽 | 冻结 E 标签到闭栏 | 源与父符号 | 源物理行 |
| --- | --- | --- | --- |
| Q01 | L380–387，948977–949124，39df039d63db | H.apm_bios_info | 26–30 |
| Q02 | L392–398，949392–949534，a5eb1e6b1cba | H.apm_bios_info | 31–34 |
| Q03 | L403–407，949809–949975，2ba4c3d81de6 | Z.boot_params | 123–124 |
| Q04 | L412–415，950234–950345，cb5b38714bc6 | H.APM_STATE_STANDBY | 42 |
| Q05 | L420–423，950577–950686，7b98229412b6 | H.APM_STATE_ENABLE | 51 |
| Q06 | L428–431，950918–951027，76331c3971b7 | H.APM_STATE_ENGAGE | 54 |
| Q07 | L436–439，951259–951367，d57ad4c9740f | H.APM_SYS_STANDBY | 59 |
| Q08 | L444–447，951599–951699，7003b42b3bd8 | H.APM_DISABLED | 78 |
| Q09 | L452–455，951931–952029，c5c003485ee2 | H.APM_SUCCESS | 77 |
| Q10 | L460–463，952264–952364，d02e99df6361 | H.APM_NO_ERROR | 90 |
| Q11 | L468–471，952600–952709，1f3c38719ec9 | H.APM_DEVICE_CLASS | 109 |
| Q12 | L476–479，952965–953073，0f8ffea7a060 | H.APM_DEVICE_MASK | 110 |
| Q13 | L484–487，953328–953441，df1a863951ab | H.APM_DEVICE_OLD_ALL | 108 |
| Q14 | L492–495，953694–953816，465a2cdf5eb8 | H.APM_CAP_GLOBAL_STANDBY | 121 |
| Q15 | L500–503，954075–954238，4cb832d844d8 | H.APM_CAP_RESUME_SUSPEND_PCMCIA | 128 |
| Q16 | L508–512，954604–954767，ba484e89ebdd | C.NVMe_IOqueue_init | 603–604 |

**R268-01 CLOSED。** 338 原合同 Q05、E268 L221–226 和 C268 L42–44 的三行原字节一致，512 的文件作用域初值由 L44 支持。旧 Q05 的父符号标注不能涵盖前两句。新 E269 Q16 在 NVMe_IOqueue_init 的 L556–643 函数体内取 L603–604。第一句以 ASQ_Identify_NS1 的地址调用提交函数，把结果写给 curr_AsqEnt，下一句以同一变量调用等待函数。旧 Q14 的 L605 另证块长赋值。新 Q16 在 269 只计一次，268 原 P6 15/15/0、定义体 13/14 按原期保全。M、E、D 的原补证和 M 的登记逐字可复。 [evidence.md](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/evidence.md#L507-L520) · [父体内相邻三行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L603-L605)

**R268-02 CLOSED。** 从 M 自己三个 ref 的来源登记逐笔复取旧前缀、无尾 LF 的末物理行和整件。time a039d9803ade 与 master 265f8a5a04cd 的 Blob 均为 6602a0c42fcf。L1–642 是 [0,17662)，L643 是 [17662,17663)，拼合短签 71d0bf8291d3。历史 master e8e60cd19540 的 Blob 为 767b22c0b316，L1–625 是 [0,17068)，L626 是 [17068,17069)，拼合短签 127b6a16f255。三笔末行各一字节 7d、零 LF，短签 d10b36aa74a5。三个版本的前缀与尾行共同覆盖完整对象。 [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/MANIFEST.md#L204-L214)

## 五项续开文书及历史归属

**R255-02 OPEN。** 逐期回到 236–243 的 FIRST/D/T/E/M，共 40 笔。32 笔缺原阶段时间，40 笔均缺同阶段的原生返回和配对签。56 个后期旁证与 244.FIRST 的 104/86/18/86 单列。须对每一笔补回原人、轮、可证时间、实际样本、原返及两签。

**R258-03 OPEN。** 已逐版复开 17 组 171 份原表行及同版表头，另查 19 个首判。29 版为直接 JSON，142 版按原列表文字保存，87 版缺原生栏。保留每版成员次序和时间精度；判闭以 171 笔各自可证的原返、原人原轮、原时与两签为准。

**R262-03 OPEN。** 第 250 批固定提交 9bb78cf23db5 的 M/D/E/A/B/T 有旧索引所列 4/38/13/3/3/4 个命中行。本次逐件复跑补证列明的七个字面检索词，各得 2/1/0/0/0/1 行。五个其他批次 245、246、251、252、253 的空数组与 250 同轮后审均有各自证据。250 作者初冻时的候选根、字段原值、同阶段签时仍缺，三者及各自原证齐备可判闭。

**R265-01 OPEN。** 复开阶段签来源、旧 266.M/M_FINAL、268.D 当期签和 268 的分图见证。到 268 的原四阶段账共 160 阶段，另按原栏有 15,252 格、3,146 样、119 个原定位、1 个合并、40 个未定位。265 当期原身份栏缺作者或任务 30、缺原轮 135，94 个已有定位仍无原轮。须按当期真实先后补齐 40 笔实取、原时及身份。

**R265-02 OPEN。** 共 210 个限定文书 ID。205 个旧员中 185 个原首数组字面为 []，267、268 另增 3、2。219 个物理首诊窗覆盖 210 个 ID。R181-02 的早期原审在 09e2f34ac907、Blob 35ba6a779da5、L194，整行 820 字节，保留该次开放措辞。本次对每员分别回核后来原审、采纳与可定位首证。199 员仍有至少一类原生或同期签证缺口，其中 192 员缺原阶段签引用，13 员缺原生身份证物，6 员缺原时精度，8 员缺独立首证定位，缺类可重合。须逐员核齐首次本人、轮、原判、原时精度、第一证物及同期原返与签。 [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/367d0fc19dec/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-apm-bios-views-269/deferred-findings.yaml)

216–268 的 53 期、94 图版分别核原序，含 223 原版及 224 对 223 的订正。按格/有型/空/展示，原全域共 16816/11198/5618/11394，指定样为 4082/2706/1376/2790。268 的双图增量为 280/240/40/240，指定样为 120/86/34/86。保全 110 个有原首序的技术门、87 个原对象、1,658 项首序字段，其中 9 项直接补证。U261-01、U262-01、U263-01 的 13、14、15 项依各自原序。113 项技术待证仍为 DEFERRED_NEEDS_EVIDENCE，阶段 2 无新增技术门，FIRST 为 NOT_APPLICABLE_NO_CANDIDATE。

D00 以成员原序裁定。旧 24 组由 17 全闭、2 空、5 开放转成 18 全闭、2 空、4 开放。新增 269 实空组后为 25 组，18 全闭、3 空、4 开放。245–261 的 171 版与 19 首判、264–268 的 20/21/22/23/24 份当时组版均保留。旧组当时判词和本期判词分列。

| 组 | 独判 | 成员按原序 |
| --- | --- | --- |
| D00-245 | CLOSED | R245-01=true，R245-02=true，R245-03=true |
| D00-246 | CLOSED | R246-01=true |
| D00-247 | CLOSED | R247-01=true |
| D00-248 | EMPTY | [] |
| D00-249 | CLOSED | R249-01=true |
| D00-250 | CLOSED | R250-01=true，R250-02=true |
| D00-251 | CLOSED | R251-01=true，R251-02=true |
| D00-252 | CLOSED | R252-01=true，R252-02=true |
| D00-253 | CLOSED | R253-01=true |
| D00-254 | CLOSED | R254-01=true，R254-02=true |
| D00-255 | OPEN | R255-01=true，R255-02=false |
| D00-256 | CLOSED | R256-01=true |
| D00-257 | CLOSED | R257-01=true，R257-02=true |
| D00-258 | OPEN | R258-01=true，R258-02=true，R258-03=false |
| D00-259 | EMPTY | [] |
| D00-260 | CLOSED | R260-01=true，R260-02=true，R260-03=true |
| D00-261 | CLOSED | R261-01=true，R261-02=true，R261-03=true，R261-04=true，R261-05=true |
| D00-262 | OPEN | R262-01=true，R262-02=true，R262-03=false，R262-04=true，R262-05=true，R262-06=true，R262-07=true，R262-08=true |
| D00-263 | CLOSED | R263-01=true，R263-02=true，R263-03=true，R263-04=true，R263-05=true，R263-06=true，R263-07=true，R263-08=true，R263-09=true |
| D00-264 | CLOSED | R264-01=true，R264-02=true，R264-03=true，R264-04=true，R264-05=true，R264-06=true，R264-07=true，R264-08=true |
| D00-265 | OPEN | R265-01=false，R265-02=false，R265-03=true，R265-04=true，R265-05=true，R265-06=true |
| D00-266 | CLOSED | R266-01=true，R266-02=true，R266-03=true，R266-04=true，R266-05=true |
| D00-267 | CLOSED | R267-01=true，R267-02=true，R267-03=true |
| D00-268 | CLOSED | R268-01=true，R268-02=true |
| D00-269 | EMPTY | [] |

## 独立性、现场与签署

此次独判先行冻结，短签 47e1a03a4edf，规范签与含尾签件为 085bd2654c22/1cc6e4cd87ec。之后读 X19 提供的独审 API 加工回执。HTTP 200 后未取得最终响应、可复查响应 ID、候选或用量。计费未知，未重投，采纳数为零。本人只使用固定原物、原规和自己的交叉复算作出上述裁定。

P1 对六件、待公开字段与此原稿用相同规则核查。P2 逐槽核父体。P3/P4 核固定和历史树、三 ref 的两个辨版文本及缺路径。P5/P7/P10 对两套独立普通值逐项复算。P6 在六件扫描实际前缀。P8 保留原档分期。P9 为 NOT_RUN。P11 为本人完整实读。P12 限定静态原文与普通值。P13 按当次原生 token_count 取最近与单次输入峰值。作者 A、B、COMPARE、D、T、E、M、M_FINAL 的规范签及原键序含尾签件均重算一致，M_FINAL 绑定 M 全部 60,898 字节。作者签署依据为已交回固定证物。

## 逐项实际重开与独判双签

每笔重新打开 F8、M3、M5、M6 的两个固定图与 E，对 263/286/104 个 A/B/E 原窗重新取字节，同时另开本项证物。A/B 的窗口包含声明叶、格及实箭头，E 的 104 窗按配对键排列。下表 774 笔涵盖 210 个文书 ID、113 个技术项、53 期、94 图版、171 个早期组版、19 个首判、86 个 264–267 历史组版、24 个 268 后续组、269 实空组、新门及两项总裁定。这里的 774 是独审取证笔数。

原返点记作“序/物理行/块中第几笔”。同一块按连续槽位回传，每笔承诺本项实际重开的完整记录，样本短签 b4b70bd9557d。每笔签前另取最新和输入峰值 P13。原生时间、含尾行签见下方块表，证物列给件数与本笔字节集合短签。规范签按排序键紧凑 UTF-8 无尾 LF；再将该短签列入原序两空格 JSON，以单尾 LF 得签件。

| 原生序/物理行 | UTC | 含尾行签 |
| --- | --- | --- |
| 655/656 | 2027-01-01T11:31:27.601Z | 7c19ba212d48 |
| 656/657 | 2027-01-01T11:31:27.602Z | 17c94f3a32ae |
| 657/658 | 2027-01-01T11:31:27.602Z | de076aa00b33 |
| 658/659 | 2027-01-01T11:31:27.603Z | d2a55a58e7be |
| 659/660 | 2027-01-01T11:31:27.603Z | ff483db954e8 |
| 660/661 | 2027-01-01T11:31:27.603Z | f01e43031856 |
| 661/662 | 2027-01-01T11:31:27.604Z | cb18b297b71b |
| 662/663 | 2027-01-01T11:31:27.604Z | ef24f2c9f861 |
| 663/664 | 2027-01-01T11:31:27.604Z | bcb6fb766ce6 |
| 664/665 | 2027-01-01T11:31:27.605Z | 4aa30bd14ffc |
| 665/666 | 2027-01-01T11:31:27.605Z | 795115150e0e |
| 666/667 | 2027-01-01T11:31:27.606Z | 27d8b5b3941b |
| 667/668 | 2027-01-01T11:31:27.606Z | 70c3d6fa2205 |
| 668/669 | 2027-01-01T11:31:27.606Z | 530856426fd7 |
| 669/670 | 2027-01-01T11:31:27.607Z | 7e6b508ea4e8 |
| 670/671 | 2027-01-01T11:31:27.607Z | 47ec93a970d2 |
| 671/672 | 2027-01-01T11:31:27.607Z | b45469e61244 |
| 672/673 | 2027-01-01T11:31:27.608Z | ca8bb388957d |
| 673/674 | 2027-01-01T11:31:27.608Z | efb49ebdfb13 |
| 674/675 | 2027-01-01T11:31:27.608Z | f6da29ac65b5 |
| 675/676 | 2027-01-01T11:31:27.608Z | 35b7b0eff2b0 |
| 676/677 | 2027-01-01T11:31:27.609Z | f05e4e475c10 |

逐项签时最近 P13 为 683/684/2027-01-01T11:31:31.986Z/bce5e1bb1bbd，容量 258400，当次 162598/155208/0/143/27/162741，累计 10740201/10340387/0/40289/8696/10780490。

截至逐项签时单次输入峰值 P13 为 190/191/2027-01-01T11:14:35.015Z/7305e61cd90d，容量 258400，当次 242056/228495/0/32/0/242088，累计 3348926/3106394/0/4801/941/3353727。

| 项目 | 独判 | 上海时刻 | 原返点 | 证物数及摘要 | 规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| R181-01 | CLOSED_PRESERVED | 19:31:52.282024 | 655/656/1 | 11/a18af7698643 | 245853ca87f2/36d80a0b9faa |
| R181-02 | CLOSED_PRESERVED | 19:31:52.282105 | 655/656/2 | 10/13623c0c7d4b | 6f7a4cb1be64/282832420fde |
| R173-01 | CLOSED_PRESERVED | 19:31:52.282150 | 655/656/3 | 8/192ca37bc45a | 679dedc71b0f/2e8b6d83a43d |
| R174-01 | CLOSED_PRESERVED | 19:31:52.282187 | 655/656/4 | 11/773ec0273348 | cbc44b1159e5/26a74024840b |
| R175-01 | CLOSED_PRESERVED | 19:31:52.282231 | 655/656/5 | 12/14654cc3a67e | 6a81c25f1ca6/bb0d3118b9b5 |
| R175-02 | CLOSED_PRESERVED | 19:31:52.282268 | 655/656/6 | 11/86122ced5413 | b7455f5ce246/5b154199a152 |
| R176-01 | CLOSED_PRESERVED | 19:31:52.282306 | 655/656/7 | 10/3ae1a1933fff | 686c6d9f4d9b/51feeffb38a6 |
| R176-02 | CLOSED_PRESERVED | 19:31:52.282340 | 655/656/8 | 11/a87e446fb88f | e84baf67bb6b/b8e9ad35e97c |
| R179-01 | CLOSED_PRESERVED | 19:31:52.282373 | 655/656/9 | 11/a24b929ed31b | 0e644c39de7b/998f352e075e |
| R179-02 | CLOSED_PRESERVED | 19:31:52.282405 | 655/656/10 | 11/5e0b3eeb6546 | bc5f50af9f60/b108103a7a95 |
| R183-01 | CLOSED_PRESERVED | 19:31:52.282439 | 655/656/11 | 14/d12a50734ded | 3a885d015ed6/9081f23d4307 |
| R184-01 | CLOSED_PRESERVED | 19:31:52.282472 | 655/656/12 | 11/cba63583dc2c | 7e9ea32eb02e/11357f96349e |
| R184-02 | CLOSED_PRESERVED | 19:31:52.282507 | 655/656/13 | 12/48eea8697130 | 520a58ff9f4f/f23f1f9883a9 |
| R185-01 | CLOSED_PRESERVED | 19:31:52.282541 | 655/656/14 | 11/a64129509a3f | d7f10b65bb93/8cd42860693c |
| R186-01 | CLOSED_PRESERVED | 19:31:52.282574 | 655/656/15 | 12/b774e4a1998d | cbcdd6522ccd/fc867a67dac6 |
| R186-02 | CLOSED_PRESERVED | 19:31:52.282660 | 655/656/16 | 12/43b96649e29d | 1b1fbe36872b/7fdc3f6a8261 |
| R187-01 | CLOSED_PRESERVED | 19:31:52.282693 | 655/656/17 | 11/acb0191ef38b | 75acf6d47b94/35eaaf6d5407 |
| R188-01 | CLOSED_PRESERVED | 19:31:52.282726 | 655/656/18 | 13/2d7f569770f3 | 92d803d3a732/e8771c9a1810 |
| R188-02 | CLOSED_PRESERVED | 19:31:52.282760 | 655/656/19 | 14/ba32479b224c | 34b190149d57/d26ea40eb478 |
| R188-03 | CLOSED_PRESERVED | 19:31:52.282794 | 655/656/20 | 15/0f533024a208 | fad6fc932b7e/05bf17c38ba8 |
| R190-01 | CLOSED_PRESERVED | 19:31:52.282828 | 655/656/21 | 14/8a677f74a199 | 981bb4fd6419/55f1e9646251 |
| R190-02 | CLOSED_PRESERVED | 19:31:52.282860 | 655/656/22 | 12/50d7fd3daf34 | a629c4975fe9/c34130b91417 |
| R190-03 | CLOSED_PRESERVED | 19:31:52.282894 | 655/656/23 | 14/9dba09e780fd | 705b16f0dcba/8fb5d230bdb2 |
| R191-01 | CLOSED_PRESERVED | 19:31:52.282926 | 655/656/24 | 12/5f2f90b76ed9 | e19e8e8ef845/1dceb17d49be |
| R191-02 | CLOSED_PRESERVED | 19:31:52.282960 | 655/656/25 | 13/c416c1337498 | 522888f785f5/3bc76d53aa2e |
| R192-01 | CLOSED_PRESERVED | 19:31:52.282994 | 655/656/26 | 10/98f3b1709661 | 1abce7c47086/7e9507c172ea |
| R192-02 | CLOSED_PRESERVED | 19:31:52.283028 | 655/656/27 | 12/33133aa8e2d5 | a6b5ba80d2b6/05ee74f072c2 |
| R193-01 | CLOSED_PRESERVED | 19:31:52.283061 | 655/656/28 | 13/21d4bd4be7dc | 1a1705a51574/f1b490029835 |
| R194-01 | CLOSED_PRESERVED | 19:31:52.283095 | 655/656/29 | 11/4a675b87b659 | 6d53eb69c0f4/6a16e6e6fb0f |
| R194-02 | CLOSED_PRESERVED | 19:31:52.283128 | 655/656/30 | 13/33a12ddc5c11 | 9db52d268db0/a546c4b998f5 |
| R195-01 | CLOSED_PRESERVED | 19:31:52.283161 | 655/656/31 | 13/9fe3705566d7 | 4e7b9e140593/aab51000d64e |
| R195-02 | CLOSED_PRESERVED | 19:31:52.283193 | 655/656/32 | 12/cd340bbc2016 | fb443d3de24b/0872301eb45b |
| R196-01 | CLOSED_PRESERVED | 19:31:52.283229 | 655/656/33 | 12/86b4e65f6a33 | 6407cd5ed865/250d8278263d |
| R196-02 | CLOSED_PRESERVED | 19:31:52.283262 | 655/656/34 | 12/5f13bd5432a5 | 332a7beb9ecd/09b8616214aa |
| R196-03 | CLOSED_PRESERVED | 19:31:52.283294 | 655/656/35 | 12/90967acef134 | 0d936cfa9807/da2df8600341 |
| R197-01 | CLOSED_PRESERVED | 19:31:52.283328 | 655/656/36 | 15/f57cf65be287 | df72757d28db/c10b315825c1 |
| R197-02 | CLOSED_PRESERVED | 19:31:52.283360 | 656/657/1 | 13/137b7e7be903 | 1f7a736d4f3c/4ef7c6f9ec85 |
| R197-03 | CLOSED_PRESERVED | 19:31:52.283393 | 656/657/2 | 13/8ff825b7f6e7 | 547ad9ee50b5/00a933fb373b |
| R197-04 | CLOSED_PRESERVED | 19:31:52.283430 | 656/657/3 | 12/6e8127050e4f | 0cd7ec1f3dd2/ed0285cf4025 |
| R197-05 | CLOSED_PRESERVED | 19:31:52.283463 | 656/657/4 | 14/446318b433db | e9934486ba2a/0fa546742dfe |
| R198-01 | CLOSED_PRESERVED | 19:31:52.283496 | 656/657/5 | 12/23cf0aef0ce0 | 811fb50a48b3/994ace7f88c2 |
| R198-02 | CLOSED_PRESERVED | 19:31:52.283529 | 656/657/6 | 12/f053ea282c7f | 952b1dd8b890/f3c421c0d31b |
| R198-03 | CLOSED_PRESERVED | 19:31:52.283563 | 656/657/7 | 8/faa4719719f9 | ca3fcf3cdc97/6c5c86dd00af |
| R198-04 | CLOSED_PRESERVED | 19:31:52.283596 | 656/657/8 | 15/e4640463f0ec | d86568139e9d/796b1832c60d |
| R199-01 | CLOSED_PRESERVED | 19:31:52.283628 | 656/657/9 | 15/0321ef93309a | 0a6308962f02/b1c08d6d0090 |
| R199-02 | CLOSED_PRESERVED | 19:31:52.283662 | 656/657/10 | 10/c93d101fb71f | 65166dfd44cc/29e603d249d8 |
| R199-03 | CLOSED_PRESERVED | 19:31:52.283694 | 656/657/11 | 12/31e50dcfcdc4 | 7f841f9072ab/83310613ee72 |
| R199-04 | CLOSED_PRESERVED | 19:31:52.283727 | 656/657/12 | 16/ae0b9d2a9e3e | af085b9ae902/a1c2219bbc20 |
| R199-05 | CLOSED_PRESERVED | 19:31:52.283759 | 656/657/13 | 17/18a475a407c1 | 7262b3fab312/9ff5152eb382 |
| R200-01 | CLOSED_PRESERVED | 19:31:52.283792 | 656/657/14 | 12/503b34fcefb1 | 3003d63636aa/d825a2b04df0 |
| R200-02 | CLOSED_PRESERVED | 19:31:52.283824 | 656/657/15 | 11/8c74aaab9e02 | f4a428496c6c/3bb84e83fe2d |
| R200-03 | CLOSED_PRESERVED | 19:31:52.283856 | 656/657/16 | 10/18a52ffcfb87 | 21e788413f37/25b2a112ad82 |
| R200-04 | CLOSED_PRESERVED | 19:31:52.283889 | 656/657/17 | 12/05a52dfe14b6 | 94e2a10e4dc2/425913e79c90 |
| R201-01 | CLOSED_PRESERVED | 19:31:52.283921 | 656/657/18 | 12/f61eb5140b2c | caaf7657ca9c/bd3244559835 |
| R201-02 | CLOSED_PRESERVED | 19:31:52.283954 | 656/657/19 | 12/d4f1d8f60622 | e50e53d37ab7/a9dcf9924524 |
| R201-03 | CLOSED_PRESERVED | 19:31:52.283988 | 656/657/20 | 11/d459cbc1ab4a | e23fa5dc5591/440f91a08e5e |
| R201-04 | CLOSED_PRESERVED | 19:31:52.284020 | 656/657/21 | 13/813494d47037 | 387489a9066d/80ef423c25af |
| R201-05 | CLOSED_PRESERVED | 19:31:52.284052 | 656/657/22 | 13/69a0fa654877 | ce35217b9ad3/1d62e229be9f |
| R202-01 | CLOSED_PRESERVED | 19:31:52.284085 | 656/657/23 | 14/60e0734c831a | 04177f465301/d3c57f10a720 |
| R202-02 | CLOSED_PRESERVED | 19:31:52.284118 | 656/657/24 | 14/9759e30f778d | 9a6a6a7bcb60/7738a0114830 |
| R202-03 | CLOSED_PRESERVED | 19:31:52.284151 | 656/657/25 | 15/f60f73c3a2f5 | b6b4150dc88b/54351c90b2ee |
| R203-01 | CLOSED_PRESERVED | 19:31:52.284184 | 656/657/26 | 15/e4e4eb920a97 | ea5614d7251f/4d06ef098dae |
| R203-02 | CLOSED_PRESERVED | 19:31:52.284216 | 656/657/27 | 11/4d1fcb7730df | caba5a2bb88a/f9a6eac918b5 |
| R203-03 | CLOSED_PRESERVED | 19:31:52.284251 | 656/657/28 | 16/dd4103286ece | 369aa094b014/aef4f80d758b |
| R203-04 | CLOSED_PRESERVED | 19:31:52.284283 | 656/657/29 | 14/ea6ba71c5f51 | 0833d802ec7b/a26087afef81 |
| R203-05 | CLOSED_PRESERVED | 19:31:52.284316 | 656/657/30 | 12/3ee6c2a0ccc7 | 99f39eef44f8/48b96ccf7a4c |
| R204-01 | CLOSED_PRESERVED | 19:31:52.284349 | 656/657/31 | 11/d5069735c062 | 90ddcb6bc368/a9489a15d038 |
| R205-01 | CLOSED_PRESERVED | 19:31:52.284381 | 656/657/32 | 11/8ac612c00424 | 3af2ba06d2b7/ffb61e0425f2 |
| R205-02 | CLOSED_PRESERVED | 19:31:52.284413 | 656/657/33 | 11/24bfc95ed66d | 124d6e2a66cf/72eed7a14588 |
| R207-01 | CLOSED_PRESERVED | 19:31:52.284446 | 656/657/34 | 14/2007003d0f75 | e919b079c19c/b701131f766c |
| R207-02 | CLOSED_PRESERVED | 19:31:52.284478 | 656/657/35 | 12/f56a0ca5be2a | e75d8e8f38b2/60e2835ad569 |
| R207-03 | CLOSED_PRESERVED | 19:31:52.284512 | 656/657/36 | 13/2d95e46dc455 | f831c1eb41d4/b665fa5e5103 |
| R208-01 | CLOSED_PRESERVED | 19:31:52.284544 | 658/659/1 | 13/7c6c98cbc505 | b8911eafee02/5cad6fa22635 |
| R208-02 | CLOSED_PRESERVED | 19:31:52.284576 | 658/659/2 | 12/5f482453a391 | 97199cea9586/224bef077cde |
| R208-03 | CLOSED_PRESERVED | 19:31:52.284609 | 658/659/3 | 13/b74244f723d1 | 7874d8fb70f8/3c81221463ca |
| R209-01 | CLOSED_PRESERVED | 19:31:52.284642 | 658/659/4 | 12/015cf080c81b | ac7456f37c5e/871d8c950f5a |
| R209-02 | CLOSED_PRESERVED | 19:31:52.284675 | 658/659/5 | 13/5b1e178f140b | 7216eeb42521/5942db28792d |
| R210-01 | CLOSED_PRESERVED | 19:31:52.284707 | 658/659/6 | 16/13332675d213 | 737dc406a9cc/4db5111ce382 |
| R210-02 | CLOSED_PRESERVED | 19:31:52.284741 | 658/659/7 | 16/8172945c93f5 | c0ecd79ae8f3/7c80eccc661c |
| R210-03 | CLOSED_PRESERVED | 19:31:52.284774 | 658/659/8 | 16/d99eeca27e06 | 0f7bf7fc2e15/7261ed3d5a14 |
| R211-01 | CLOSED_PRESERVED | 19:31:52.284807 | 658/659/9 | 20/6a9bd435fb19 | 267870a938de/346b69918ccf |
| R211-02 | CLOSED_PRESERVED | 19:31:52.284840 | 658/659/10 | 20/99b4a6fb2b5b | 0941e38a5bc3/d034b4801544 |
| R211-03 | CLOSED_PRESERVED | 19:31:52.284872 | 658/659/11 | 14/79b5da0b317e | 91e4c45dfc58/127169829426 |
| R212-01 | CLOSED_PRESERVED | 19:31:52.284904 | 658/659/12 | 14/caa1cb07ed02 | 74958273e30a/7cb49ff7dd3d |
| R212-02 | CLOSED_PRESERVED | 19:31:52.284937 | 658/659/13 | 16/061840c98299 | 103b024bf7a3/83fd590bd6f5 |
| R212-03 | CLOSED_PRESERVED | 19:31:52.284972 | 658/659/14 | 17/5451ae7dacde | a967411aab97/0c927d1c57c0 |
| R213-01 | CLOSED_PRESERVED | 19:31:52.285004 | 658/659/15 | 16/7c082e5a057d | 80b2dd273216/df1799ae0db5 |
| R213-02 | CLOSED_PRESERVED | 19:31:52.285037 | 658/659/16 | 15/65725d026c7b | 37d372ed3344/e7b86a334330 |
| R213-03 | CLOSED_PRESERVED | 19:31:52.285070 | 658/659/17 | 14/3f44fdd54d57 | 1118bb7dce1e/84a53c2f029d |
| R214-01 | CLOSED_PRESERVED | 19:31:52.285103 | 658/659/18 | 15/0e69ac9bd1d6 | c122182718f6/34e648980d2b |
| R214-02 | CLOSED_PRESERVED | 19:31:52.285136 | 658/659/19 | 13/abc205f4b6bb | 995f27d19a44/195805341216 |
| R215-01 | CLOSED_PRESERVED | 19:31:52.285169 | 658/659/20 | 12/10dcd62c107b | 9dd0c000449d/b5227bd6f6eb |
| R215-02 | CLOSED_PRESERVED | 19:31:52.285202 | 658/659/21 | 12/4680f3aeb621 | 2892e3ebbde2/8cba3aeb7a00 |
| R215-03 | CLOSED_PRESERVED | 19:31:52.285238 | 658/659/22 | 13/34ca6ade9f8f | b0053fa63ded/99a4d76a5949 |
| R215-04 | CLOSED_PRESERVED | 19:31:52.285271 | 658/659/23 | 12/d72be6444425 | 3f53c65eedf3/20534e7ed5c2 |
| R216-01 | CLOSED_PRESERVED | 19:31:52.285305 | 658/659/24 | 8/d89fe4aa2c83 | 217aa0d8f395/b64bb6cd808a |
| R216-02 | CLOSED_PRESERVED | 19:31:52.285340 | 658/659/25 | 8/d81534251b49 | 3185f0953581/da9617618084 |
| R217-01 | CLOSED_PRESERVED | 19:31:52.285373 | 658/659/26 | 8/a3f4d8948a66 | 896614b3a628/8bb24e5519b8 |
| R217-02 | CLOSED_PRESERVED | 19:31:52.285405 | 658/659/27 | 8/927a9d2703e2 | 31b583254a4e/c24e9cdc4791 |
| R217-03 | CLOSED_PRESERVED | 19:31:52.285438 | 658/659/28 | 8/17470d0abefa | 7e2a55d58094/a4b6461617fa |
| R218-01 | CLOSED_PRESERVED | 19:31:52.285471 | 658/659/29 | 8/6a884e846f6c | a048bdda2797/f3a776c64451 |
| R218-02 | CLOSED_PRESERVED | 19:31:52.285504 | 658/659/30 | 10/6edc4eb0956c | 8df0c5060d8d/efda1e09dd70 |
| R218-03 | CLOSED_PRESERVED | 19:31:52.285537 | 658/659/31 | 10/4766fa949b1e | 31aec2f6c2a9/af97ae53ad5c |
| R219-01 | CLOSED_PRESERVED | 19:31:52.285571 | 658/659/32 | 11/20d63986c514 | b70561985a46/e339c39852b7 |
| R219-02 | CLOSED_PRESERVED | 19:31:52.285605 | 658/659/33 | 14/fe2ba21444e2 | 69ba0a1c56a8/e4ccebe250c4 |
| R219-03 | CLOSED_PRESERVED | 19:31:52.285639 | 658/659/34 | 10/380d8d8b0d25 | 6806dd906cbf/674cbc0a4db1 |
| R220-01 | CLOSED_PRESERVED | 19:31:52.285672 | 658/659/35 | 11/2d50d68a24fe | 151942f8bd47/f4f41d72543b |
| R220-02 | CLOSED_PRESERVED | 19:31:52.285705 | 658/659/36 | 10/9b6c2a6f15fa | e582a64dae7f/18abc44d489e |
| R220-03 | CLOSED_PRESERVED | 19:31:52.285738 | 657/658/1 | 11/135b3cf03369 | 39f238fba7be/e96e23d5eaf2 |
| R221-01 | CLOSED_PRESERVED | 19:31:52.285771 | 657/658/2 | 14/575b9ed70328 | 8516054673b3/191dfeae2beb |
| R221-02 | CLOSED_PRESERVED | 19:31:52.285806 | 657/658/3 | 11/57c8758df95f | 43a603be66fd/0f4ebbfcca41 |
| R222-01 | CLOSED_PRESERVED | 19:31:52.285839 | 657/658/4 | 16/4771060d1ed9 | 1bfa10c9a702/036da09c9898 |
| R223-01 | CLOSED_PRESERVED | 19:31:52.285873 | 657/658/5 | 14/50e143979afe | 75faaee5f7f5/6cfee2974024 |
| R224-01 | CLOSED_PRESERVED | 19:31:52.285907 | 657/658/6 | 14/915942f20577 | 1e42bd7afeb7/c2d23f4668f4 |
| R225-01 | CLOSED_PRESERVED | 19:31:52.285941 | 657/658/7 | 12/38b4b231c79e | 1e787bc4b1b9/509c90f96cae |
| R226-01 | CLOSED_PRESERVED | 19:31:52.285974 | 657/658/8 | 8/4f6e6dce624c | 1646ef355b84/a1689802a22b |
| R226-02 | CLOSED_PRESERVED | 19:31:52.286007 | 657/658/9 | 8/2595fa530b2b | d98ee9c2669c/2a131fd0aff1 |
| R227-01 | CLOSED_PRESERVED | 19:31:52.286040 | 657/658/10 | 8/f0e1b08b698a | 455f99385287/afecb72df71c |
| R228-01 | CLOSED_PRESERVED | 19:31:52.286074 | 657/658/11 | 8/e3127332f4b9 | 01c8aa2addab/519296c74384 |
| R228-02 | CLOSED_PRESERVED | 19:31:52.286107 | 657/658/12 | 8/70397ac50bc0 | e6f4c8122d95/787a39a14bd0 |
| R228-03 | CLOSED_PRESERVED | 19:31:52.286141 | 657/658/13 | 8/60a475d14dc8 | 4ff091dfec8b/09b4816519f4 |
| R229-01 | CLOSED_PRESERVED | 19:31:52.286174 | 657/658/14 | 8/11cfed110b2a | e33221ca2300/ac042d7ff2cd |
| R230-01 | CLOSED_PRESERVED | 19:31:52.286207 | 657/658/15 | 8/dec3b6312ea3 | 08ec3c46fb5d/46a4bd3f5b41 |
| R231-01 | CLOSED_PRESERVED | 19:31:52.286243 | 657/658/16 | 10/9103cd820fb5 | c4e744d9d932/b265da698d63 |
| R232-01 | CLOSED_PRESERVED | 19:31:52.286276 | 657/658/17 | 8/fc49ad68cce2 | c8733d982bd9/e8cd962a6041 |
| R232-02 | CLOSED_PRESERVED | 19:31:52.286310 | 657/658/18 | 8/43d8530f56e2 | adffaf843afd/67742a78bbae |
| R233-01 | CLOSED_PRESERVED | 19:31:52.286344 | 657/658/19 | 8/b71c51acecef | 97f7b98cda6b/f54728719a0b |
| R234-01 | CLOSED_PRESERVED | 19:31:52.286377 | 657/658/20 | 8/dfd65e97edb6 | cae5ad1f0ecc/55d62215d250 |
| R236-01 | CLOSED_PRESERVED | 19:31:52.286410 | 657/658/21 | 8/e086017e55a8 | 564cbf52e547/e81a8ded90a3 |
| R237-01 | CLOSED_PRESERVED | 19:31:52.286443 | 657/658/22 | 8/e4254326047d | b1605102d6df/b2643f9c2845 |
| R237-02 | CLOSED_PRESERVED | 19:31:52.286476 | 657/658/23 | 8/cbaf10f9bbbe | b2c653ba3443/504605de9d98 |
| R239-01 | CLOSED_PRESERVED | 19:31:52.286508 | 657/658/24 | 8/95f5cfe95002 | 0eada08ae8a7/a43cb32b0d49 |
| R239-02 | CLOSED_PRESERVED | 19:31:52.286541 | 657/658/25 | 8/1a65c4ce19c7 | d9ddc6542891/16188ac537e4 |
| R241-01 | CLOSED_PRESERVED | 19:31:52.286575 | 657/658/26 | 8/ec536cf2b816 | 0663b310cc1c/195898846171 |
| R241-02 | CLOSED_PRESERVED | 19:31:52.286608 | 657/658/27 | 8/8d90501592df | f7c416b2b98b/17ab28016cb7 |
| R242-01 | CLOSED_PRESERVED | 19:31:52.286642 | 657/658/28 | 11/9b3d5cdbf2bb | 59e6849c8cba/3b32015ff59e |
| R243-01 | CLOSED_PRESERVED | 19:31:52.286675 | 657/658/29 | 9/c22801cc9a40 | 27e15cdd14ad/edd443f68280 |
| R244-01 | CLOSED_PRESERVED | 19:31:52.286708 | 657/658/30 | 8/d7b7d56cdca1 | f8428a18e10f/48d2e31459e2 |
| R245-01 | CLOSED_PRESERVED | 19:31:52.286741 | 657/658/31 | 8/7ddb8c2d49cf | 82924982544e/bb4be8b38c18 |
| R245-02 | CLOSED_PRESERVED | 19:31:52.286774 | 657/658/32 | 8/842e7d44ae1e | c8afc942379c/63472f7b934e |
| R245-03 | CLOSED_PRESERVED | 19:31:52.286807 | 657/658/33 | 8/2e11f9442e42 | e46bfaa955b8/9cca96144004 |
| R246-01 | CLOSED_PRESERVED | 19:31:52.286839 | 657/658/34 | 9/b05eef367fca | 0c21bd32b52d/dad9bec80e78 |
| R247-01 | CLOSED_PRESERVED | 19:31:52.286872 | 657/658/35 | 8/815175be200e | 63a608ed6e99/9beb28bfa7ea |
| R249-01 | CLOSED_PRESERVED | 19:31:52.286905 | 657/658/36 | 9/81a20960a6cd | b54b27991fb9/23782b9f2785 |
| R250-01 | CLOSED_PRESERVED | 19:31:52.286938 | 663/664/1 | 9/a21b3c5dd2c1 | 3adefe913818/bf2757bcff97 |
| R250-02 | CLOSED_PRESERVED | 19:31:52.286972 | 663/664/2 | 9/91cc40e84084 | 53c952b01124/d59fae80d20d |
| R251-01 | CLOSED_PRESERVED | 19:31:52.287006 | 663/664/3 | 8/fd39677af151 | 2267d6c5222a/261006017e27 |
| R251-02 | CLOSED_PRESERVED | 19:31:52.287038 | 663/664/4 | 8/4b2825b0d2d5 | b1f24465ed23/e4893544586d |
| R252-01 | CLOSED_PRESERVED | 19:31:52.287071 | 663/664/5 | 8/c25dee1b68a2 | fc3b9b2b2193/56f4bf6b7ab7 |
| R252-02 | CLOSED_PRESERVED | 19:31:52.287104 | 663/664/6 | 8/91cf6260f02c | 0689f727a5e6/ae48df32c1f5 |
| R253-01 | CLOSED_PRESERVED | 19:31:52.287137 | 663/664/7 | 9/06988f554e81 | 185e06651220/9f5a8180d588 |
| R254-01 | CLOSED_PRESERVED | 19:31:52.287174 | 663/664/8 | 9/8babec9da491 | fe1ba9ff142d/6540b4fff377 |
| R254-02 | CLOSED_PRESERVED | 19:31:52.287206 | 663/664/9 | 11/b947e81974fa | 9107731e5141/6bd07c03a12c |
| R255-01 | CLOSED_PRESERVED | 19:31:52.287242 | 663/664/10 | 10/471db8a972d7 | de7363a93f5d/b5a7c6645305 |
| R255-02 | OPEN | 19:31:52.287274 | 663/664/11 | 12/7a288a79146c | c2e363a78bd9/5b15a7a3ecfc |
| R256-01 | CLOSED_PRESERVED | 19:31:52.287310 | 663/664/12 | 11/084b3e9749db | bc3408b4aae1/d67564cdd471 |
| R257-01 | CLOSED_PRESERVED | 19:31:52.287343 | 663/664/13 | 10/d2d488026848 | 5afc84a73f18/c09d41fe2488 |
| R257-02 | CLOSED_PRESERVED | 19:31:52.287377 | 663/664/14 | 10/6e389eb6072e | 3ebcbf9d83b0/4e28ba9ecc90 |
| R258-01 | CLOSED_PRESERVED | 19:31:52.287410 | 663/664/15 | 8/0c78821cdd1f | c391a3a9b80f/34157603d141 |
| R258-02 | CLOSED_PRESERVED | 19:31:52.287442 | 663/664/16 | 10/54055c1e3458 | 33db7f60a7e7/e999146b9a54 |
| R258-03 | OPEN | 19:31:52.287476 | 663/664/17 | 13/d6cc8eebbe9a | c926d80617af/399e5e7ee271 |
| R260-01 | CLOSED_PRESERVED | 19:31:52.287510 | 663/664/18 | 10/c669185d688b | cb5477a5a495/8d9638828e33 |
| R260-02 | CLOSED_PRESERVED | 19:31:52.287543 | 663/664/19 | 10/80b8ad173e1d | e3375b7b0c5e/0c33b954c561 |
| R260-03 | CLOSED_PRESERVED | 19:31:52.287575 | 663/664/20 | 14/2baeba1e78b2 | 5a183939d68d/84dd88e1346c |
| R261-01 | CLOSED_PRESERVED | 19:31:52.287608 | 663/664/21 | 12/41fd83aa92e9 | 56b1670b7dbe/332ff7bf8270 |
| R261-02 | CLOSED_PRESERVED | 19:31:52.287642 | 663/664/22 | 12/5888788c60ca | 5ba2870db586/ee51efdda60f |
| R261-03 | CLOSED_PRESERVED | 19:31:52.287675 | 663/664/23 | 10/859dd6b66fa6 | 1f3957a0b5a6/c7ab007aece3 |
| R261-04 | CLOSED_PRESERVED | 19:31:52.287713 | 663/664/24 | 12/4b6db4b622ac | fd245e1609be/5f675d971773 |
| R261-05 | CLOSED_PRESERVED | 19:31:52.287747 | 663/664/25 | 12/2fe26ffa501b | 6bc2b609543f/6b6df1675b57 |
| R262-01 | CLOSED_PRESERVED | 19:31:52.287782 | 663/664/26 | 10/a0ede7bb92bb | 16e219314d88/f4adfc70065a |
| R262-02 | CLOSED_PRESERVED | 19:31:52.287815 | 663/664/27 | 10/bb51325faed1 | 383c50fb5ddf/0ed727df135f |
| R262-03 | OPEN | 19:31:52.287848 | 663/664/28 | 13/f7a0178020e9 | b1c0b553e01f/8859a82c008b |
| R262-04 | CLOSED_PRESERVED | 19:31:52.287881 | 663/664/29 | 10/a049cb636c58 | a67e95df11b1/90dc45c78549 |
| R262-05 | CLOSED_PRESERVED | 19:31:52.287914 | 663/664/30 | 10/68ee538a9584 | 7031c1e4a2f9/36bc8350e764 |
| R262-06 | CLOSED_PRESERVED | 19:31:52.287947 | 663/664/31 | 10/4ac2eebd7245 | ee761407d5fd/50f3a3ad948e |
| R262-07 | CLOSED_PRESERVED | 19:31:52.287980 | 663/664/32 | 11/edddc72fab8c | b9bf413d6268/74fb0d7c21b5 |
| R262-08 | CLOSED_PRESERVED | 19:31:52.288014 | 663/664/33 | 10/d999709716f2 | 50a268fd1ee3/e09af8a5d945 |
| R263-01 | CLOSED_PRESERVED | 19:31:52.288047 | 663/664/34 | 12/5c9adbfa3303 | c5dfe9078003/57dae02c3f3e |
| R263-02 | CLOSED_PRESERVED | 19:31:52.288081 | 663/664/35 | 12/afe461f4852b | 5ece717ff1bb/7a3117f7e760 |
| R263-03 | CLOSED_PRESERVED | 19:31:52.288114 | 663/664/36 | 12/fa2a4bf477da | 56cdb8813c08/1b96a911e6a4 |
| R263-04 | CLOSED_PRESERVED | 19:31:52.288147 | 659/660/1 | 12/0a617898c01d | 71588ea36b8c/8ac4f66e49ea |
| R263-05 | CLOSED_PRESERVED | 19:31:52.288181 | 659/660/2 | 12/5a9b5971768b | c4fd7fcbfffa/8a2fe8ea6730 |
| R263-06 | CLOSED_PRESERVED | 19:31:52.288214 | 659/660/3 | 12/792315d04eed | 5257322f489d/81d54f5bb7f6 |
| R263-07 | CLOSED_PRESERVED | 19:31:52.288249 | 659/660/4 | 12/c72d8b7235da | add1e70ce7ae/b3ac873fde06 |
| R263-08 | CLOSED_PRESERVED | 19:31:52.288282 | 659/660/5 | 12/5c0156c55da5 | b7ac54ed7273/38aa140a369a |
| R263-09 | CLOSED_PRESERVED | 19:31:52.288316 | 659/660/6 | 12/55f4f83d50dc | b0f937d41953/2b434499d315 |
| R264-01 | CLOSED_PRESERVED | 19:31:52.288349 | 659/660/7 | 7/3cf8faf07229 | 1a0c5ae81ca5/40c43fc1617f |
| R264-02 | CLOSED_PRESERVED | 19:31:52.288382 | 659/660/8 | 7/2b5fae27a68e | 3890b1552686/3ce90324bbe2 |
| R264-03 | CLOSED_PRESERVED | 19:31:52.288416 | 659/660/9 | 7/8c69479c8e13 | b68bc9898493/19f22bcbfce6 |
| R264-04 | CLOSED_PRESERVED | 19:31:52.288449 | 659/660/10 | 7/46fdbb264b82 | e3f755e51268/5c90442aa5b5 |
| R264-05 | CLOSED_PRESERVED | 19:31:52.288482 | 659/660/11 | 7/b9fb3083c1eb | a6963d95721e/7021cda5e60a |
| R264-06 | CLOSED_PRESERVED | 19:31:52.288515 | 659/660/12 | 7/bd68f5a11181 | 31cd0909e330/dc2e65cd68c5 |
| R264-07 | CLOSED_PRESERVED | 19:31:52.288548 | 659/660/13 | 7/956d3f067e14 | 6aeafd3c545c/2aacab110557 |
| R264-08 | CLOSED_PRESERVED | 19:31:52.288581 | 659/660/14 | 7/39b718c03a94 | 290fe9f65bd2/6703d6d8ddb6 |
| R265-01 | OPEN | 19:31:52.288613 | 659/660/15 | 10/b581621599b4 | 6d03e8e29726/36d3b5c34c06 |
| R265-02 | OPEN | 19:31:52.288648 | 659/660/16 | 10/f1aaa272d098 | 5b65950dfdb6/2e726c2af833 |
| R265-03 | CLOSED_PRESERVED | 19:31:52.288681 | 659/660/17 | 8/a7ec8a92a363 | 19a0ab2c9e01/b58cc724b6cd |
| R265-04 | CLOSED_PRESERVED | 19:31:52.288714 | 659/660/18 | 8/482d15cc2484 | 48fdfb059436/03b353339187 |
| R265-05 | CLOSED_PRESERVED | 19:31:52.288747 | 659/660/19 | 8/55a6ac0cf3f2 | 00104b7ce2cb/a2a99a68aae7 |
| R265-06 | CLOSED_PRESERVED | 19:31:52.288780 | 659/660/20 | 8/da773317bf58 | d6d7acdf6a35/546d262ef284 |
| R266-01 | CLOSED_PRESERVED | 19:31:52.288813 | 659/660/21 | 6/4ba845b802c5 | 1621cdd8a1f6/337e8477117b |
| R266-02 | CLOSED_PRESERVED | 19:31:52.288846 | 659/660/22 | 6/6a2659189b99 | cb01e4f89902/f7553110aa0a |
| R266-03 | CLOSED_PRESERVED | 19:31:52.288880 | 659/660/23 | 6/5045cff08e16 | bbaeee04349c/8298ceb90209 |
| R266-04 | CLOSED_PRESERVED | 19:31:52.288913 | 659/660/24 | 6/6873ff533536 | 44c3e5d072fe/f25ca8a6f1ef |
| R266-05 | CLOSED_PRESERVED | 19:31:52.288946 | 659/660/25 | 6/f7a2464a09f5 | 07f2149f97bd/c4522483463a |
| R267-01 | CLOSED_PRESERVED | 19:31:52.288981 | 659/660/26 | 6/491f31c7e6c2 | 1f94bcf67200/e0337f1eeeb3 |
| R267-02 | CLOSED_PRESERVED | 19:31:52.289014 | 659/660/27 | 6/8019ac47dacb | 3cda99453d1f/37dc8a38b070 |
| R267-03 | CLOSED_PRESERVED | 19:31:52.289046 | 659/660/28 | 6/24e536d2085a | 1f44ba01a470/949cde13f687 |
| R268-01 | CLOSED | 19:31:52.289078 | 659/660/29 | 16/f21c664628b3 | 5afaccaf7ee5/5edcdb6bcd4e |
| R268-02 | CLOSED | 19:31:52.289115 | 659/660/30 | 16/5ef13b670347 | 43bbc2f7276e/490196cfbbee |
| U174-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289148 | 659/660/31 | 10/6c08835fb5e9 | c197cb65432f/c6ad1dfb2194 |
| U174-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289182 | 659/660/32 | 10/4446d2072f79 | fef20e2339e0/0ea68187b449 |
| U175-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289216 | 659/660/33 | 10/c209f1c747d9 | 1073d14e6b67/a2ddb129d79a |
| U175-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289253 | 659/660/34 | 10/b0513d610a1b | 47c6b78554e8/e9bde931cb70 |
| U176-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289286 | 659/660/35 | 10/e3f7a658d981 | 8340a4baef3c/e85428d0b2cc |
| U176-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289320 | 659/660/36 | 10/64373da338b5 | 072d3eb97103/b16afb425a06 |
| U177-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289353 | 660/661/1 | 10/cc6815ccd5e8 | da3731d10535/2916380c86da |
| U177-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289386 | 660/661/2 | 10/4d0f8664981f | b7ea25370430/cf6c207bd5f2 |
| U178-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289419 | 660/661/3 | 10/4231b75f0ab6 | 3d9248f69945/08c67d21e6b1 |
| U178-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289452 | 660/661/4 | 10/8f391992a764 | 1feaee379a39/3c533ab0aefe |
| U178-03 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289485 | 660/661/5 | 10/d9f7dac6250e | fba9313494ba/1593a323f133 |
| U178-04 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289521 | 660/661/6 | 10/13e7c26b06ed | f465e423f83d/91cab3e3503f |
| U179-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289556 | 660/661/7 | 10/95bba07eedcd | 399cc6efc97e/4c22d533fc7f |
| U179-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289592 | 660/661/8 | 10/d6e3fcf175f6 | e063cadf1e99/4dfcc064d1fd |
| U180-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289626 | 660/661/9 | 10/03e633d0e70f | ab868a5dbac0/563c8be0aab5 |
| U180-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289660 | 660/661/10 | 10/a15a6b866f83 | a6ce01adde1e/ce327418fded |
| U181-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289693 | 660/661/11 | 10/86bd2d6f4a40 | eea026650eab/82bb370bd827 |
| U181-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289727 | 660/661/12 | 10/37ce6ffb56a8 | b58f7dbeae8c/59b4f8d92bb9 |
| U182-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289759 | 660/661/13 | 10/ff3a0d3b3d45 | d7c058acfcaf/2f0054564ccd |
| U182-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289791 | 660/661/14 | 10/c42ba9af6cfb | 5d418abe4c5e/a46c18c38545 |
| U183-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289824 | 660/661/15 | 10/fce551c54c0b | 22f5b9fd8f55/df25372378e4 |
| U183-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289858 | 660/661/16 | 10/ed66be27d137 | d3ec19113f9b/30839246d262 |
| U184-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289891 | 660/661/17 | 10/9d856df1f667 | 54869b6b3df8/accc7b9f30eb |
| U184-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289923 | 660/661/18 | 10/437581842f3c | f60302ebfef7/4657fc937892 |
| U184-03 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289956 | 660/661/19 | 10/99b453fa8cf8 | 1b75c9b9ce6d/cf2c56ae2f43 |
| U185-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.289990 | 660/661/20 | 10/b256581e57ae | 78839a82fe8a/d79c0d3d8327 |
| U185-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290023 | 660/661/21 | 10/06d92c7683e0 | 741211b0c2ff/8d923927cb00 |
| U186-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290056 | 660/661/22 | 10/ebbc21b9ce6e | f6c906d8aed3/9159d439e8c5 |
| U186-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290089 | 660/661/23 | 10/178230dee2dd | 27ec850e8725/b37b387ace1b |
| U186-03 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290122 | 660/661/24 | 10/1f87a91b61e7 | ee1c31fed978/c934c4e48ef9 |
| U187-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290154 | 660/661/25 | 10/f4f610e51b44 | 0e43528ada37/50aa4b7a1795 |
| U187-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290189 | 660/661/26 | 10/abe87ea4245d | e415ed1d1bc6/a00e588776b3 |
| U188-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290225 | 660/661/27 | 10/9db348bed73d | 4c2cbd00fc66/a3404c200712 |
| U188-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290258 | 660/661/28 | 10/8e79e51c0639 | d4e79679e932/87b3dd059899 |
| U189-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290291 | 660/661/29 | 10/619b6b9f1635 | cfecc753c3a5/1decb094dd03 |
| U189-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290325 | 660/661/30 | 10/5d867bb7bd73 | da2b5b931261/b3001f8a3cae |
| U190-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290358 | 660/661/31 | 10/7a19f7ae0ca0 | ccbc961cc41a/481dbfe2350c |
| U190-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290391 | 660/661/32 | 10/381a99c2133f | 4fcfb8fb10d4/92954a022370 |
| U191-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290424 | 660/661/33 | 10/84e2eae38b97 | 1824189378a7/a1053cd217e9 |
| U191-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290468 | 660/661/34 | 10/c16984c767a3 | 2bf70c18023c/e3b746e347dd |
| U192-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290501 | 660/661/35 | 10/546c5aa9fb4f | 9a40649c0f6a/9544e1ed35e2 |
| U192-02 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290533 | 660/661/36 | 10/a3bc43787047 | db8767490f48/af60c096b41a |
| U193-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290570 | 664/665/1 | 10/0bf4ae66a598 | 993d9572e43f/04474ef050ab |
| U194-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290605 | 664/665/2 | 10/df21b9db200b | f8c78b538619/3dc88ddf8466 |
| U195-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290638 | 664/665/3 | 10/e805de87dd55 | 8c11678458ae/9e1f0a45a3b5 |
| U196-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290672 | 664/665/4 | 10/f98e65354008 | 1faaab8233e8/46195e3a05d6 |
| U197-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290706 | 664/665/5 | 10/ca8a12ba1edb | 0d816d7e6719/fcedf50110db |
| U198-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290739 | 664/665/6 | 10/7789c6688965 | 130d808edb60/3b30b20c78aa |
| U199-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290772 | 664/665/7 | 10/d6097bb4af5c | 6bdf64fdb12b/685f2badec16 |
| U200-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290805 | 664/665/8 | 10/ae69d4dae5b9 | f4de7ee8f54a/ca985f668ef8 |
| U201-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290838 | 664/665/9 | 10/0c82f6406b43 | ee8b68785e5f/73ecfcebe758 |
| U202-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290871 | 664/665/10 | 10/06da27ad0dd3 | 6f36d73a91e6/5e0f914457b0 |
| U203-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290903 | 664/665/11 | 10/23c51f4b0cf1 | c8575c385888/2209b3794c37 |
| U204-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290936 | 664/665/12 | 10/6e080fd457d9 | 2cb01b218b9d/bda933d25568 |
| U205-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.290968 | 664/665/13 | 10/1d58370a58d5 | 23cdd3952805/149dc01ce793 |
| U206-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291002 | 664/665/14 | 10/d2225f61a211 | d0a5b7832ac7/4df4c8a31609 |
| U207-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291034 | 664/665/15 | 10/cdd530f08cad | d71cf4a902f3/729598476519 |
| U208-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291067 | 664/665/16 | 10/e0907a9c2cd7 | 65a6fb6e72ee/95f616ddc458 |
| U209-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291099 | 664/665/17 | 10/9dfdfbc3758e | ffc5ad3ee0ef/0cfbdda5e706 |
| U210-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291131 | 664/665/18 | 10/a069d9594da7 | 39e5e9e2d77e/b32f82d8c2db |
| U211-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291164 | 664/665/19 | 10/ed2b25e173a1 | 04127c7bac99/0beebb8069f0 |
| U212-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291197 | 664/665/20 | 10/5c33116bd109 | ed23aa1ab44f/6d4818069680 |
| U213-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291234 | 664/665/21 | 10/3e6ffc75b6f3 | b369805f9ff1/a0d2da6d7814 |
| U214-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291271 | 664/665/22 | 10/351b5e1a4f75 | f0382ca66784/2a9e1b84aea5 |
| U215-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291303 | 664/665/23 | 10/7743a20aa4e2 | 8616696f8a50/503a28496e07 |
| U216-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291337 | 664/665/24 | 10/54866205ffa5 | 0d7ec1627c8f/ac57b5703524 |
| U217-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291370 | 664/665/25 | 10/498061fe36ee | 0e305134292d/b2d0d16f79ce |
| U218-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291403 | 664/665/26 | 10/455ac286b164 | 4fa0a7adcda2/a1842f7e8705 |
| U219-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291438 | 664/665/27 | 10/b79e76a83fbc | 28aa779eb448/998d0d57083e |
| U220-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291470 | 664/665/28 | 10/982ab649581c | bbf400b9c306/b2bcd7bb81c0 |
| U221-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291504 | 664/665/29 | 10/501cdbe99409 | f5374ccdb788/95b2e3b99757 |
| U222-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291547 | 664/665/30 | 10/4ead168c14ce | 7c52699ae79c/0f0c96255580 |
| U223-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291580 | 664/665/31 | 10/416f6bc1cc1e | 9cfdce8eda9e/7366a87fed26 |
| U224-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291613 | 664/665/32 | 10/bd7cc5538f8f | fe4fe0b0ec99/011d40b14d44 |
| U225-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291647 | 664/665/33 | 10/3ed979cf1f1a | 5644bbcc3678/63f4ead4fa3f |
| U226-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291681 | 664/665/34 | 10/add5ad06476b | 6d7e4c706382/e35b2db8845c |
| U227-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291714 | 664/665/35 | 10/f4dca1b6fe87 | cf45d4499a0d/bf013af23b47 |
| U228-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291747 | 664/665/36 | 10/4f840c33d08b | 55eeab1e8430/daea12739393 |
| U229-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291781 | 661/662/1 | 10/dbb12867bd74 | 8aaf4822e88e/af2aa73ce80e |
| U230-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291813 | 661/662/2 | 10/a9bba582209a | ac63ecd28121/b7e032a77f7d |
| U231-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291847 | 661/662/3 | 10/0b5e0dca091d | 08ac67320cf3/8f27479b2179 |
| U232-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291880 | 661/662/4 | 10/95bf85652155 | 6818a482cf88/c80d4e280305 |
| U233-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291912 | 661/662/5 | 10/6cdb0e68395f | 463e5ce9faac/7ce5c7e72ad7 |
| U234-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291945 | 661/662/6 | 10/8c22acd1a07e | 83ce22b5be0a/599b2a927153 |
| U235-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.291978 | 661/662/7 | 10/4ead26db1c01 | 0e2a49b6bc96/9a2bed3d6292 |
| U236-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292013 | 661/662/8 | 10/9067fa080e82 | 134b85f9a507/52531646ffe8 |
| U237-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292047 | 661/662/9 | 10/2df95b4bfa52 | a9f9dbee1660/d0124100ad56 |
| U238-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292081 | 661/662/10 | 10/6cf5e1ce623f | c6609cc79477/9ee2f96375cc |
| U239-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292114 | 661/662/11 | 10/4cf48a4b2cd1 | 2b55ca29c237/3492c3dfaea0 |
| U240-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292146 | 661/662/12 | 10/6f8293a1afa6 | 88f2b87e1975/64c5e1c1207d |
| U241-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292179 | 661/662/13 | 10/a376533e7315 | e5d7e7aaa309/f453496cfb81 |
| U242-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292212 | 661/662/14 | 10/b6b0fc3250fa | df62f391743d/cad94960baad |
| U243-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292248 | 661/662/15 | 10/ae37935bf6c8 | 5a5c0ef79286/8d1fcf380af8 |
| U244-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292280 | 661/662/16 | 10/0123b963f72c | b050a26c3eeb/905263304005 |
| U245-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292313 | 661/662/17 | 10/298a13170027 | 7377fe507f99/5f4d02aa0aa0 |
| U246-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292349 | 661/662/18 | 10/9456f21502a4 | baf31f3d2a8e/d738c9a63b55 |
| U247-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292382 | 661/662/19 | 10/9e32ea58ab8c | ad42265d1c99/1bea25fa5a20 |
| U248-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292414 | 661/662/20 | 10/0fdd0595c23e | 9f6fc8f1b5e1/52259d154e28 |
| U249-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292447 | 661/662/21 | 10/075d2db31cdc | cfdeb534afff/9f00f764c626 |
| U250-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292480 | 661/662/22 | 10/87a4a46b7c45 | 15e70d227c15/62e81362e5ca |
| U251-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292513 | 661/662/23 | 10/88cd74a34f87 | 1eaf20c685fa/a83482d690d6 |
| U252-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292545 | 661/662/24 | 10/8be59939019a | d706eb1db74e/cb0de9e0ce71 |
| U253-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292578 | 661/662/25 | 10/ad5d3e9f88f7 | 91f6933ed1f7/cae6146fdb37 |
| U254-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292611 | 661/662/26 | 10/63e03b97c1e6 | 784135802b29/2d0385ab19ba |
| U255-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292646 | 661/662/27 | 10/017e66a9b0a1 | b3e0600d5d26/d4404aaa27d0 |
| U256-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292679 | 661/662/28 | 10/db73b7a1cb76 | 798e4c9353e3/07fcc9409523 |
| U257-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292714 | 661/662/29 | 10/1671b83b6f7f | 873a6d9e17a0/78722b630cc2 |
| U258-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292747 | 661/662/30 | 10/af329655dddc | b5d4c5b034ad/ac221e83f646 |
| U259-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292780 | 661/662/31 | 10/433f524e8ee4 | 22952bff645a/c4cd6fa60f63 |
| U260-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292812 | 661/662/32 | 10/dd3cde3a9553 | 9c1bce2a39d1/e5323ec46bc8 |
| U261-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292845 | 661/662/33 | 24/9011660461a5 | 4b0650bf39b6/8c04db4750dc |
| U262-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292878 | 661/662/34 | 22/9c3cd9e02598 | ef29341443fd/1d87e83c180d |
| U263-01 | DEFERRED_NEEDS_EVIDENCE | 19:31:52.292912 | 661/662/35 | 11/0e286ae4cd87 | 7350f3d51033/7230f7d340af |
| PERIOD-216 | PRESERVED | 19:31:52.292944 | 661/662/36 | 4/1ac9e39751ea | cb0d06c3af4c/e5ecd1d73a3c |
| PERIOD-217 | PRESERVED | 19:31:52.292978 | 662/663/1 | 4/17eb5d94030b | 88dfa78b0731/c8a648c6255f |
| PERIOD-218 | PRESERVED | 19:31:52.293013 | 662/663/2 | 4/c81da84ca2a6 | 87a40f87cfce/0a114923df4d |
| PERIOD-219 | PRESERVED | 19:31:52.293046 | 662/663/3 | 4/623ca79e676b | 25ff4abfaf70/031f99a8af09 |
| PERIOD-220 | PRESERVED | 19:31:52.293078 | 662/663/4 | 4/90f2d755cec9 | 7db7f65e5f30/045db7ae015e |
| PERIOD-221 | PRESERVED | 19:31:52.293111 | 662/663/5 | 4/a57cd65ccad4 | ae154e51e20c/7e06eed5d5b0 |
| PERIOD-222 | PRESERVED | 19:31:52.293144 | 662/663/6 | 4/4ec419c3d374 | fae05958ba3f/9180d185d984 |
| PERIOD-223 | PRESERVED | 19:31:52.293176 | 662/663/7 | 4/123057354074 | d74960b81077/296b9d19ca3f |
| PERIOD-224 | PRESERVED | 19:31:52.293209 | 662/663/8 | 4/ec50674ead82 | da7cce654c20/1fec1fd81edb |
| PERIOD-225 | PRESERVED | 19:31:52.293245 | 662/663/9 | 4/37749d4f1f79 | e33e87bdcf9d/703c21043150 |
| PERIOD-226 | PRESERVED | 19:31:52.293277 | 662/663/10 | 4/a30eb3e573f3 | 54e7da9b4ef9/ed21cad03623 |
| PERIOD-227 | PRESERVED | 19:31:52.293310 | 662/663/11 | 4/8b6ac8bb719d | 4a86934722fa/be26d37c34eb |
| PERIOD-228 | PRESERVED | 19:31:52.293344 | 662/663/12 | 4/2d283121fb56 | 2875335e17e1/ff8fb9e0303f |
| PERIOD-229 | PRESERVED | 19:31:52.293378 | 662/663/13 | 4/7ecfc30e51ae | 508c7e1ff9a2/e6156a451ffe |
| PERIOD-230 | PRESERVED | 19:31:52.293414 | 662/663/14 | 4/76dcf66be802 | 70ad290f48ff/0e6bd937268d |
| PERIOD-231 | PRESERVED | 19:31:52.293447 | 662/663/15 | 4/a5c8ba54ee9f | 68864f47871f/30260e8f13dc |
| PERIOD-232 | PRESERVED | 19:31:52.293480 | 662/663/16 | 4/79b09626b701 | f9dc11b44f91/e3c6e64af693 |
| PERIOD-233 | PRESERVED | 19:31:52.293512 | 662/663/17 | 4/3f80651455d7 | 99f4eaa900d4/163ab2da3607 |
| PERIOD-234 | PRESERVED | 19:31:52.293545 | 662/663/18 | 4/4095d15b487f | 545adb0ed77b/2086d8d4961d |
| PERIOD-235 | PRESERVED | 19:31:52.293577 | 662/663/19 | 4/578ca3518478 | 9bef2d20dda1/dfa591c1855f |
| PERIOD-236 | PRESERVED | 19:31:52.293609 | 662/663/20 | 4/231e87be646e | 392e15944d63/03c6c43e889c |
| PERIOD-237 | PRESERVED | 19:31:52.293641 | 662/663/21 | 4/1a113d635b4f | c747aca6c9b8/ef2e23f1c725 |
| PERIOD-238 | PRESERVED | 19:31:52.293675 | 662/663/22 | 4/4d7431df53ab | 5891f7e15e0c/3bad6b0392f9 |
| PERIOD-239 | PRESERVED | 19:31:52.293708 | 662/663/23 | 4/741303603566 | 78cfffe8cf70/d352f1e72821 |
| PERIOD-240 | PRESERVED | 19:31:52.293741 | 662/663/24 | 4/d34d5bf74f23 | b0bb9f1f035d/e910c1699ff1 |
| PERIOD-241 | PRESERVED | 19:31:52.293773 | 662/663/25 | 4/f86467819897 | 36e0c2e8c02b/f3f7be93e642 |
| PERIOD-242 | PRESERVED | 19:31:52.293806 | 662/663/26 | 4/a6308d2f94c8 | 76042fd5dc7f/290101c07103 |
| PERIOD-243 | PRESERVED | 19:31:52.293840 | 662/663/27 | 4/607f9eae2819 | 3f8df9aedff6/5b43f9460dec |
| PERIOD-244 | PRESERVED | 19:31:52.293873 | 662/663/28 | 4/8359ec91a61a | 697914928e53/f9d2a2a64edf |
| PERIOD-245 | PRESERVED | 19:31:52.293905 | 662/663/29 | 4/ebca1d524585 | 7b9508377b3a/4edebb5ac714 |
| PERIOD-246 | PRESERVED | 19:31:52.293937 | 662/663/30 | 4/60751871ebed | 30a78960261f/dea5a8ba6e8a |
| PERIOD-247 | PRESERVED | 19:31:52.293969 | 662/663/31 | 4/dae326aefd84 | a56c91ca03ac/32e2a5904622 |
| PERIOD-248 | PRESERVED | 19:31:52.294003 | 662/663/32 | 4/edbe4ddba785 | b48b83ed8f47/7e92ecfb6dc9 |
| PERIOD-249 | PRESERVED | 19:31:52.294035 | 662/663/33 | 4/17a45595dbd9 | dd828f3b9eb9/e814cac74d51 |
| PERIOD-250 | PRESERVED | 19:31:52.294067 | 662/663/34 | 4/565990948fd7 | b7b031eaa9a4/783d1b2b6784 |
| PERIOD-251 | PRESERVED | 19:31:52.294101 | 662/663/35 | 4/b240c39adf39 | 7fce832720b2/bcf21dfccf04 |
| PERIOD-252 | PRESERVED | 19:31:52.294133 | 662/663/36 | 4/437a357760ec | 08552e7b8f74/86209e30aad2 |
| PERIOD-253 | PRESERVED | 19:31:52.294165 | 665/666/1 | 4/1a01d7df3832 | 0a29ea1c0c7f/004f43f0ac8f |
| PERIOD-254 | PRESERVED | 19:31:52.294197 | 665/666/2 | 4/128fdbf6a813 | defb86191d0e/708c05236bb7 |
| PERIOD-255 | PRESERVED | 19:31:52.294233 | 665/666/3 | 4/6ff4c276a8ca | b9c7df66ac9b/afbf281d34f6 |
| PERIOD-256 | PRESERVED | 19:31:52.294265 | 665/666/4 | 4/83e29a30d2cc | 1d7b25544c4c/5135fc7358d1 |
| PERIOD-257 | PRESERVED | 19:31:52.294298 | 665/666/5 | 4/b4e7b72cc0e9 | edf8d12b0a85/0329a9610c08 |
| PERIOD-258 | PRESERVED | 19:31:52.294331 | 665/666/6 | 4/900db12739be | 70d999ec53cf/d7a8a01cdab0 |
| PERIOD-259 | PRESERVED | 19:31:52.294364 | 665/666/7 | 4/3e3f0150f38f | a39d8e271bf9/e7dcb5485b0b |
| PERIOD-260 | PRESERVED | 19:31:52.294397 | 665/666/8 | 4/3d139b16c2d2 | 846298ec1d5a/7c95a8e2d278 |
| PERIOD-261 | PRESERVED | 19:31:52.294433 | 665/666/9 | 4/4afa8e817c89 | ff4e79f2830a/f71cfad214bc |
| PERIOD-262 | PRESERVED | 19:31:52.294466 | 665/666/10 | 4/85d707538a7c | aa88ac41ef3c/cf0d6644631b |
| PERIOD-263 | PRESERVED | 19:31:52.294499 | 665/666/11 | 4/95f625820621 | 9d3c5d7335ff/190ffb747f80 |
| PERIOD-264 | PRESERVED | 19:31:52.294532 | 665/666/12 | 3/213105fda223 | 938678be2a02/43de781aa690 |
| PERIOD-265 | PRESERVED | 19:31:52.294565 | 665/666/13 | 2/80ac8ca6e6d1 | 4fdeeb7caa1e/64393499dedc |
| PERIOD-266 | PRESERVED | 19:31:52.294599 | 665/666/14 | 3/f26cc3ca8478 | 07147a638e2c/4f8de44a9ffc |
| PERIOD-267 | PRESERVED | 19:31:52.294632 | 665/666/15 | 10/8e6cb625162d | f769977c0c57/989052ecc0ba |
| PERIOD-268 | PRESERVED | 19:31:52.294666 | 665/666/16 | 2/b3aa0d3815db | 8c3732df0880/84cbaa93b8db |
| GRAPH-A/original_223 | PRESERVED | 19:31:52.294698 | 665/666/17 | 3/b98c042e4471 | ea4b45da9923/c0a9be1d6461 |
| GRAPH-A/original_224 | PRESERVED | 19:31:52.294732 | 665/666/18 | 3/01b2a51d1758 | c2e8285e39ea/37c25201e987 |
| GRAPH-A/correction_224_of_223 | PRESERVED | 19:31:52.294765 | 665/666/19 | 3/d16f7a069d71 | 83658dcfe9e2/291203822e0e |
| GRAPH-A/original_225 | PRESERVED | 19:31:52.294801 | 665/666/20 | 3/b79d00f88617 | 4fa76ac8cdff/a4f46aa0ef94 |
| GRAPH-A/original_226 | PRESERVED | 19:31:52.294835 | 665/666/21 | 3/0f494efa1a8e | 57c24fb44f57/c8e6896feebf |
| GRAPH-A/original_227 | PRESERVED | 19:31:52.294868 | 665/666/22 | 3/4077276e51fb | a342e66596aa/920046c8a845 |
| GRAPH-A/original_228 | PRESERVED | 19:31:52.294902 | 665/666/23 | 3/741b0be3c3e9 | 4060732fdaff/b2a23c01bf22 |
| GRAPH-A/original_229 | PRESERVED | 19:31:52.294935 | 665/666/24 | 3/e18b0ba71bf6 | 9473b59a27c5/df8a12458f27 |
| GRAPH-A/original_230 | PRESERVED | 19:31:52.294968 | 665/666/25 | 3/22205d9dc7fb | e37413c8613a/7cd1909ad3be |
| GRAPH-A/original_231 | PRESERVED | 19:31:52.295003 | 665/666/26 | 3/fb0c01ad86c6 | fdc64a3ef4e2/e5e795d3952f |
| GRAPH-A/original_232 | PRESERVED | 19:31:52.295037 | 665/666/27 | 3/c904f4c144bd | 6cde71e50fb8/fba0de070fbf |
| GRAPH-A/original_233 | PRESERVED | 19:31:52.295069 | 665/666/28 | 3/dc3bb65eb4f8 | d6a98950ddec/1708dbddfa88 |
| GRAPH-A/original_234 | PRESERVED | 19:31:52.295102 | 665/666/29 | 3/e3072e0916da | de97336746fa/6a1e71144411 |
| GRAPH-A/original_235 | PRESERVED | 19:31:52.295134 | 665/666/30 | 3/269a0b40d29c | 2adf379d3154/b39b662178df |
| GRAPH-A/original_236 | PRESERVED | 19:31:52.295167 | 665/666/31 | 3/c858f8656078 | 60f31ea70e3f/ade62b04917e |
| GRAPH-A/original_237 | PRESERVED | 19:31:52.295200 | 665/666/32 | 3/61070972c8f2 | b00102319a65/fccbf7bfd541 |
| GRAPH-A/original_238 | PRESERVED | 19:31:52.295236 | 665/666/33 | 3/c5b4ba43eb26 | d2cac1490bec/3225057322a0 |
| GRAPH-A/original_239 | PRESERVED | 19:31:52.295269 | 665/666/34 | 3/2a67e333064e | 6f3e74032320/d770810a11e0 |
| GRAPH-B/original_223 | PRESERVED | 19:31:52.295302 | 665/666/35 | 3/0abbb3fe7b3f | 7ab11294e58e/bd1d331f4dda |
| GRAPH-B/original_224 | PRESERVED | 19:31:52.295336 | 665/666/36 | 3/25f8d695bbe5 | 1bba312e53df/1371aa2bfb2d |
| GRAPH-B/correction_224_of_223 | PRESERVED | 19:31:52.295369 | 670/671/1 | 3/43f929b6e2b2 | 075d5bf2e2bb/3baea697d3b4 |
| GRAPH-B/original_225 | PRESERVED | 19:31:52.295402 | 670/671/2 | 3/605988aeba08 | ba8bbf720424/640a3b0a03c0 |
| GRAPH-B/original_226 | PRESERVED | 19:31:52.295436 | 670/671/3 | 3/02de293762c5 | 10b5fe23595c/6ac7c6334ab8 |
| GRAPH-B/original_227 | PRESERVED | 19:31:52.295468 | 670/671/4 | 3/5adb25999f8e | 8599e9d2544c/e411f9d19e99 |
| GRAPH-B/original_228 | PRESERVED | 19:31:52.295504 | 670/671/5 | 3/71a669c2eaed | 5a57b38cf1ae/382bed09438f |
| GRAPH-B/original_229 | PRESERVED | 19:31:52.295538 | 670/671/6 | 3/4df281fa6cb5 | e2de37fd7c59/52a734e43d69 |
| GRAPH-B/original_230 | PRESERVED | 19:31:52.295571 | 670/671/7 | 3/da4b166e78fc | e0beabcae3b6/d4513dae0765 |
| GRAPH-B/original_231 | PRESERVED | 19:31:52.295604 | 670/671/8 | 3/9145b80bef05 | b9c6bfc8c20d/74cc3f4e7f44 |
| GRAPH-B/original_232 | PRESERVED | 19:31:52.295638 | 670/671/9 | 3/360c7d83473f | cab51f4c7c57/c0d661cc01dc |
| GRAPH-B/original_233 | PRESERVED | 19:31:52.295672 | 670/671/10 | 3/3a10f18c647a | 56557e95edc5/4715d6fb97e6 |
| GRAPH-B/original_234 | PRESERVED | 19:31:52.295705 | 670/671/11 | 3/28ed39689d3c | a44a3df6d9ea/6e29d8259328 |
| GRAPH-B/original_235 | PRESERVED | 19:31:52.295738 | 670/671/12 | 3/47c85c17c1b9 | 3814daba4c1c/adfe8576de8f |
| GRAPH-B/original_236 | PRESERVED | 19:31:52.295771 | 670/671/13 | 3/687bbb2825a1 | 750ba7a54f52/3b22f306e6e0 |
| GRAPH-B/original_237 | PRESERVED | 19:31:52.295804 | 670/671/14 | 3/ad353bde312d | 464793eecf02/67c3adf32236 |
| GRAPH-B/original_238 | PRESERVED | 19:31:52.295838 | 670/671/15 | 3/ae734a7d5760 | 97a68ce28984/28728d45175f |
| GRAPH-B/original_239 | PRESERVED | 19:31:52.295885 | 670/671/16 | 3/d1fd3ee64b8b | 65accd273406/626acc6b3aeb |
| GRAPH-A/original_240 | PRESERVED | 19:31:52.295918 | 670/671/17 | 3/605c964c8fbc | 324373ce915e/c9db813b6192 |
| GRAPH-B/original_240 | PRESERVED | 19:31:52.295951 | 670/671/18 | 3/846bdf7ffc44 | ad463271c090/dfcb2fe63a8e |
| GRAPH-A/original_241 | PRESERVED | 19:31:52.295984 | 670/671/19 | 3/6d92b01a54b7 | 98bded8f9b9f/d84d1dda020e |
| GRAPH-B/original_241 | PRESERVED | 19:31:52.296018 | 670/671/20 | 3/da357b4eb009 | a9c8d7d7cc90/a914aebd7249 |
| GRAPH-A/original_242 | PRESERVED | 19:31:52.296051 | 670/671/21 | 3/cb7d0526bb0a | f41e1c1c2186/cbc6c58be255 |
| GRAPH-B/original_242 | PRESERVED | 19:31:52.296084 | 670/671/22 | 3/53a8fa48c25b | cff5b8551315/67b32b88661f |
| GRAPH-A/original_243 | PRESERVED | 19:31:52.296117 | 670/671/23 | 3/2716ec65d3ae | 43729d51d083/33b5c6effe49 |
| GRAPH-B/original_243 | PRESERVED | 19:31:52.296150 | 670/671/24 | 3/711bb26965ff | 975775e812d5/19cac0369ffe |
| GRAPH-A/original_244 | PRESERVED | 19:31:52.296182 | 670/671/25 | 3/add32cd27b4e | df01ac2d3e6f/31d5f589a813 |
| GRAPH-B/original_244 | PRESERVED | 19:31:52.296215 | 670/671/26 | 3/e9bdc5b8015b | 936d68cf4f2c/47e1baf21bb9 |
| GRAPH-A/original_245 | PRESERVED | 19:31:52.296256 | 670/671/27 | 3/eaac5ed603b1 | 24d14fd4e361/8ba7edf6810f |
| GRAPH-B/original_245 | PRESERVED | 19:31:52.296293 | 670/671/28 | 3/04664589a2e3 | b90c236c37b3/e72f725401f6 |
| GRAPH-A/original_246 | PRESERVED | 19:31:52.296329 | 670/671/29 | 3/1f2bb910141b | ce5f9f644b05/68cf36fab892 |
| GRAPH-B/original_246 | PRESERVED | 19:31:52.296367 | 670/671/30 | 3/cf07ea1c003c | 79a828078887/00fc4b3ad722 |
| GRAPH-A/original_247 | PRESERVED | 19:31:52.296402 | 670/671/31 | 3/ba5c476d47af | 9685d7adb3ea/42c27eca69c2 |
| GRAPH-B/original_247 | PRESERVED | 19:31:52.296438 | 670/671/32 | 3/3a2efa6fe784 | dafb66485141/1810a57db70d |
| GRAPH-A/original_248 | PRESERVED | 19:31:52.296472 | 670/671/33 | 3/ccf870704e67 | 16b5c660b4ba/decb3b643c00 |
| GRAPH-B/original_248 | PRESERVED | 19:31:52.296505 | 670/671/34 | 3/145d191ca2ae | f5aaa84daceb/ab0bd14e846d |
| GRAPH-A/original_249 | PRESERVED | 19:31:52.296539 | 670/671/35 | 3/c4928c17db71 | b91c4620f3ab/5919b80a2e51 |
| GRAPH-B/original_249 | PRESERVED | 19:31:52.296573 | 670/671/36 | 3/f6743a15e33a | 5653096c178b/0fac5a24b7f7 |
| GRAPH-A/original_250 | PRESERVED | 19:31:52.296607 | 666/667/1 | 3/feabd88d32f2 | 25c9506a790c/563d8d17bb0a |
| GRAPH-B/original_250 | PRESERVED | 19:31:52.296641 | 666/667/2 | 3/5d157c397b10 | 7b5afcda8519/00695902aa06 |
| GRAPH-A/original_251 | PRESERVED | 19:31:52.296675 | 666/667/3 | 3/2e99a4f5f893 | 818036587d1f/d4a6fe226c60 |
| GRAPH-B/original_251 | PRESERVED | 19:31:52.296710 | 666/667/4 | 3/4eb55167b2bf | de46390d73b5/f0e840b56217 |
| GRAPH-A/original_252 | PRESERVED | 19:31:52.296744 | 666/667/5 | 3/3da4e6f30ed3 | 5a3592e45020/b5ebb4ea24c5 |
| GRAPH-B/original_252 | PRESERVED | 19:31:52.296777 | 666/667/6 | 3/a5f77b0528cf | 10e971248ff8/2d958c81cba2 |
| GRAPH-A/original_253 | PRESERVED | 19:31:52.296809 | 666/667/7 | 3/2551351cb36a | 365994d3031d/8abac05fb7bd |
| GRAPH-B/original_253 | PRESERVED | 19:31:52.296843 | 666/667/8 | 3/cecdfc477052 | 3644e794cb3d/cba6a34698f6 |
| GRAPH-A/original_254 | PRESERVED | 19:31:52.296876 | 666/667/9 | 3/efca1b44a3bb | a069851b2a1b/398d3a13cf78 |
| GRAPH-B/original_254 | PRESERVED | 19:31:52.296911 | 666/667/10 | 3/38e9ef45ccbd | 64e74fa95724/70c181a26179 |
| GRAPH-A/original_255 | PRESERVED | 19:31:52.296944 | 666/667/11 | 3/12f4ce84df28 | 8a3fbe7129bd/e4e7880b6d8b |
| GRAPH-B/original_255 | PRESERVED | 19:31:52.296979 | 666/667/12 | 3/5c6210904dfb | c98b8bdba898/bda4385f4eed |
| GRAPH-A/original_256 | PRESERVED | 19:31:52.297013 | 666/667/13 | 3/328377377d8b | e33b4a94eb5e/b4ac3ce73940 |
| GRAPH-B/original_256 | PRESERVED | 19:31:52.297047 | 666/667/14 | 3/a833652391b1 | cf8df88d8209/ae0c039836ad |
| GRAPH-A/original_257 | PRESERVED | 19:31:52.297080 | 666/667/15 | 3/652d9dc5a534 | 418b2e483214/142f7fd73467 |
| GRAPH-B/original_257 | PRESERVED | 19:31:52.297115 | 666/667/16 | 3/1091c4dde343 | f65e51a6f511/2892579ad74d |
| GRAPH-A/original_258 | PRESERVED | 19:31:52.297148 | 666/667/17 | 3/385c7a49e437 | d699ef3b96c7/8eab42f9a997 |
| GRAPH-B/original_258 | PRESERVED | 19:31:52.297182 | 666/667/18 | 3/cd36f4664ab8 | 9228c516a1d0/6b52bda7a5f5 |
| GRAPH-A/original_259 | PRESERVED | 19:31:52.297214 | 666/667/19 | 3/0648d72b0de9 | 02eb9d9ffd19/69f660e907ec |
| GRAPH-B/original_259 | PRESERVED | 19:31:52.297250 | 666/667/20 | 3/4455bf4bdae1 | 17497ab94166/bed00cb56ed8 |
| GRAPH-A/original_260 | PRESERVED | 19:31:52.297283 | 666/667/21 | 3/42e90638af7d | b99fb386b9f3/22b476d8fff2 |
| GRAPH-B/original_260 | PRESERVED | 19:31:52.297316 | 666/667/22 | 3/dbb9c623c3a2 | dbff10d0f456/52bd264390bb |
| GRAPH-A/original_261 | PRESERVED | 19:31:52.297349 | 666/667/23 | 3/41fe62be3956 | a1d7489c7663/7400c9a6eb3b |
| GRAPH-B/original_261 | PRESERVED | 19:31:52.297383 | 666/667/24 | 3/da8a7cfd3455 | 5053c8fb10dd/c9db4a261c95 |
| GRAPH-A/original_262 | PRESERVED | 19:31:52.297416 | 666/667/25 | 3/213545a5202e | e38afb969644/95174e5e061e |
| GRAPH-B/original_262 | PRESERVED | 19:31:52.297449 | 666/667/26 | 3/f3b7ab560adc | 1b97e4e8675f/a3d3cc85f682 |
| GRAPH-A/original_263 | PRESERVED | 19:31:52.297483 | 666/667/27 | 3/a056b8e48dff | 771d650ab4fc/d2fa837a5677 |
| GRAPH-B/original_263 | PRESERVED | 19:31:52.297517 | 666/667/28 | 3/0687658c643c | 844113572b30/5682c4b24dfc |
| GRAPH-A/original_264 | PRESERVED | 19:31:52.297550 | 666/667/29 | 3/114431f37303 | d2c214cac715/999b4299f49c |
| GRAPH-B/original_264 | PRESERVED | 19:31:52.297583 | 666/667/30 | 3/c825afc55419 | 86a34eccf4de/7a6731625c71 |
| GRAPH-A/original_265 | PRESERVED | 19:31:52.297616 | 666/667/31 | 2/dda99839f419 | d6f6a5b390ef/c56ce351b032 |
| GRAPH-A/original_266 | PRESERVED | 19:31:52.297651 | 666/667/32 | 2/a47c1a04cc7e | 19ed4c3aa355/3c81a9568e1d |
| GRAPH-B/original_265 | PRESERVED | 19:31:52.297684 | 666/667/33 | 2/34e7fd3ccea7 | 25fcfac978cd/049e2a4d43d4 |
| GRAPH-B/original_266 | PRESERVED | 19:31:52.297718 | 666/667/34 | 2/a84c9f1241fb | b74e9faf6d2f/b5764acea172 |
| GRAPH-A/original_267 | PRESERVED | 19:31:52.297751 | 666/667/35 | 2/bd17cd223558 | 2ac106fb5615/7cc78f7d5176 |
| GRAPH-B/original_267 | PRESERVED | 19:31:52.297784 | 666/667/36 | 2/0d0ec20ebc3a | 590f832d0001/59342bac58a2 |
| GRAPH-A/original_268 | PRESERVED | 19:31:52.297817 | 668/669/1 | 2/5dd350969243 | b97d5653c509/58d01a97df30 |
| GRAPH-B/original_268 | PRESERVED | 19:31:52.297850 | 668/669/2 | 2/94066b2e7573 | 80dc6f9a332b/db3aab5d6c0f |
| R258.D00-245.2c2bee720590.1 | ORIGINAL_EDITION | 19:31:52.297883 | 668/669/3 | 4/0ba27bc509a8 | 2903cb9dd352/75d4cfccadf6 |
| R258.D00-245.2c2bee720590.2 | ORIGINAL_EDITION | 19:31:52.297919 | 668/669/4 | 4/efd8cb84f3e4 | e1f632c86980/51a8dd13e206 |
| R258.D00-245.1847ed96246d.3 | ORIGINAL_EDITION | 19:31:52.297953 | 668/669/5 | 4/18c71e32f150 | 2e9c065649cd/690b876d3049 |
| R258.D00-245.2d92b602ff1a.4 | ORIGINAL_EDITION | 19:31:52.297986 | 668/669/6 | 4/3a9311115f34 | 166ad658d882/42ceedcb29e2 |
| R258.D00-245.22ba66977526.5 | ORIGINAL_EDITION | 19:31:52.298019 | 668/669/7 | 4/13203ef25313 | c863b60eb07e/e5b3990d974a |
| R258.D00-245.22ba66977526.6 | ORIGINAL_EDITION | 19:31:52.298055 | 668/669/8 | 4/94ad44aa47fe | 1d65580e849d/71f05c3fcbbf |
| R258.D00-245.f21383539878.7 | ORIGINAL_EDITION | 19:31:52.298088 | 668/669/9 | 4/7e7b01d5b04f | a1b7386300f6/db77022cf16c |
| R258.D00-245.91e36d796a73.8 | ORIGINAL_EDITION | 19:31:52.298123 | 668/669/10 | 4/d0fa2c3993d2 | 549877f537c5/bcb9cff34003 |
| R258.D00-245.23427e714412.9 | ORIGINAL_EDITION | 19:31:52.298157 | 668/669/11 | 4/121b4f80c45f | 4df10ed72fd1/39dbc78c79a9 |
| R258.D00-246.2c2bee720590.10 | ORIGINAL_EDITION | 19:31:52.298191 | 668/669/12 | 4/7a1ef0dbdf3c | fe557b184c9f/2b0db0df60be |
| R258.D00-246.2c2bee720590.11 | ORIGINAL_EDITION | 19:31:52.298226 | 668/669/13 | 4/3fd92eab8a76 | 74758e48b3b6/fd2525d12ce2 |
| R258.D00-246.1847ed96246d.12 | ORIGINAL_EDITION | 19:31:52.298260 | 668/669/14 | 4/31ce04822e8d | ebe2931ebe99/cd4446c7455b |
| R258.D00-246.2d92b602ff1a.13 | ORIGINAL_EDITION | 19:31:52.298293 | 668/669/15 | 4/59646651c972 | 70f628007635/5817a516c0e3 |
| R258.D00-246.22ba66977526.14 | ORIGINAL_EDITION | 19:31:52.298327 | 668/669/16 | 4/7ab1893dc88f | 9eda338637b7/f56b82156149 |
| R258.D00-246.22ba66977526.15 | ORIGINAL_EDITION | 19:31:52.298360 | 668/669/17 | 4/8e00f7a94fde | c252bdd96a6b/8b1d128c25be |
| R258.D00-246.f21383539878.16 | ORIGINAL_EDITION | 19:31:52.298395 | 668/669/18 | 4/e4d06615715d | efbb825229bc/d71069b8def3 |
| R258.D00-246.91e36d796a73.17 | ORIGINAL_EDITION | 19:31:52.298429 | 668/669/19 | 4/c0c7e3361cfa | b1a846ae9c0a/6ee602056ed6 |
| R258.D00-246.23427e714412.18 | ORIGINAL_EDITION | 19:31:52.298463 | 668/669/20 | 4/883f578abd6d | f5ea2a6ce7f6/303b3b30ac6d |
| R258.D00-247.2c2bee720590.19 | ORIGINAL_EDITION | 19:31:52.298496 | 668/669/21 | 4/191d7353b03e | beab481903c5/773533e8c14f |
| R258.D00-247.2c2bee720590.20 | ORIGINAL_EDITION | 19:31:52.298529 | 668/669/22 | 4/ee7c9b24b88b | 4424f7bc836f/87a2ab326983 |
| R258.D00-247.2c2bee720590.21 | ORIGINAL_EDITION | 19:31:52.298562 | 668/669/23 | 4/873ec14af68e | fe229182f757/60dec82ebd50 |
| R258.D00-247.1847ed96246d.22 | ORIGINAL_EDITION | 19:31:52.298595 | 668/669/24 | 4/f3ce68544f2c | ac2cc8a2f13d/9819e413af41 |
| R258.D00-247.2d92b602ff1a.23 | ORIGINAL_EDITION | 19:31:52.298628 | 668/669/25 | 4/6aec62f3aa76 | c589b72ff808/a98ee4c47976 |
| R258.D00-247.22ba66977526.24 | ORIGINAL_EDITION | 19:31:52.298661 | 668/669/26 | 4/ea737a61b7a6 | 5a741af1d0fb/07b607fd4e5d |
| R258.D00-247.22ba66977526.25 | ORIGINAL_EDITION | 19:31:52.298694 | 668/669/27 | 4/32f03e256be1 | dd8ec21fe035/5ad40bbc8350 |
| R258.D00-247.f21383539878.26 | ORIGINAL_EDITION | 19:31:52.298730 | 668/669/28 | 4/5bc0ea7624f5 | ed3fb801a973/db97510751c9 |
| R258.D00-247.91e36d796a73.27 | ORIGINAL_EDITION | 19:31:52.298764 | 668/669/29 | 4/c49b2f886ca8 | 18b9941d4599/05f5cdb1988c |
| R258.D00-247.23427e714412.28 | ORIGINAL_EDITION | 19:31:52.298798 | 668/669/30 | 4/e54fbbf5794b | f9a40c29baeb/b9f8fa81a750 |
| R258.D00-248.2c2bee720590.29 | ORIGINAL_EDITION | 19:31:52.298832 | 668/669/31 | 4/f59ad450a50c | ba9ba244c729/91edc49735dd |
| R258.D00-248.2c2bee720590.30 | ORIGINAL_EDITION | 19:31:52.298865 | 668/669/32 | 4/b6b0e31b05a4 | 86674a1e67c4/cebd538a11c3 |
| R258.D00-248.1847ed96246d.31 | ORIGINAL_EDITION | 19:31:52.298898 | 668/669/33 | 4/c786049e2815 | f9189acf96e5/bff7a87e9901 |
| R258.D00-248.22ba66977526.32 | ORIGINAL_EDITION | 19:31:52.298932 | 668/669/34 | 4/e98d4d2a359e | 9c1202209fb1/2d8f951da0bc |
| R258.D00-248.22ba66977526.33 | ORIGINAL_EDITION | 19:31:52.298966 | 668/669/35 | 4/91e36d754cb2 | bf9d4c94af2a/b7582d4642d4 |
| R258.D00-248.f21383539878.34 | ORIGINAL_EDITION | 19:31:52.298999 | 668/669/36 | 4/2ee11ca1a60c | db19721677af/db4ace6d248c |
| R258.D00-248.91e36d796a73.35 | ORIGINAL_EDITION | 19:31:52.299032 | 676/677/1 | 4/30dbde35ce22 | 38b42992f4b8/d010d466302f |
| R258.D00-248.23427e714412.36 | ORIGINAL_EDITION | 19:31:52.299067 | 676/677/2 | 4/a379f46abf4e | 4fa2776a711e/6d3a1f5824f2 |
| R258.D00-249.2c2bee720590.37 | ORIGINAL_EDITION | 19:31:52.299100 | 676/677/3 | 4/19bf0a4281ef | efcad5c1c1ac/0b12d3f44c17 |
| R258.D00-249.2c2bee720590.38 | ORIGINAL_EDITION | 19:31:52.299139 | 676/677/4 | 4/b0cff3c9966a | bf75ee02ec75/3649ee70694a |
| R258.D00-249.2c2bee720590.39 | ORIGINAL_EDITION | 19:31:52.299174 | 676/677/5 | 4/c69ce38909b8 | 641769796021/0331947d2a4b |
| R258.D00-249.1847ed96246d.40 | ORIGINAL_EDITION | 19:31:52.299207 | 676/677/6 | 4/520baa8b7091 | 84f7a0e56ca4/78e6d43c06de |
| R258.D00-249.f21383539878.41 | ORIGINAL_EDITION | 19:31:52.299242 | 676/677/7 | 4/3cf5ab27e15c | 17b8eb61db50/311e306c174f |
| R258.D00-249.91e36d796a73.42 | ORIGINAL_EDITION | 19:31:52.299275 | 676/677/8 | 4/17373601819b | 8f42c41e71a6/ea1b4574e7e1 |
| R258.D00-249.23427e714412.43 | ORIGINAL_EDITION | 19:31:52.299309 | 676/677/9 | 4/3332051490bd | ce0fc7ae3832/b37ac27ed61e |
| R258.D00-249.23427e714412.44 | ORIGINAL_EDITION | 19:31:52.299343 | 676/677/10 | 4/b33b590aeb24 | 03cbd011b6ee/e490f4979615 |
| R258.D00-249.23427e714412.45 | ORIGINAL_EDITION | 19:31:52.299377 | 676/677/11 | 4/d45ea38a7041 | c74c0e862387/ecd4e55d5398 |
| R258.D00-249.23427e714412.46 | ORIGINAL_EDITION | 19:31:52.299412 | 676/677/12 | 4/fb8d88c8b5be | a3ca1ad6baa6/faf66d3b8f6c |
| R258.D00-249.23427e714412.47 | ORIGINAL_EDITION | 19:31:52.299445 | 676/677/13 | 4/66a2205a9c6b | cd9d598a917c/e995ea959b99 |
| R258.D00-249.2c9f6ef2068c.48 | ORIGINAL_EDITION | 19:31:52.299478 | 676/677/14 | 4/61fdcd5b8fb8 | f32b0ef19966/35673ab9dc44 |
| R258.D00-249.2c9f6ef2068c.49 | ORIGINAL_EDITION | 19:31:52.299511 | 676/677/15 | 4/e7c1f341b59a | 607e1560b9cf/9a0148432d58 |
| R258.D00-249.2c9f6ef2068c.50 | ORIGINAL_EDITION | 19:31:52.299544 | 676/677/16 | 4/1ebe40b42e71 | 04e5324c73ab/7f5b107fb198 |
| R258.D00-249.2c9f6ef2068c.51 | ORIGINAL_EDITION | 19:31:52.299577 | 676/677/17 | 4/da2aac4c5a1c | 117597a8e72e/9ae587682d06 |
| R258.D00-250.2c2bee720590.52 | ORIGINAL_EDITION | 19:31:52.299611 | 676/677/18 | 4/eb2c9df4f2dd | 8114b12c6b62/50291f0db562 |
| R258.D00-250.2c2bee720590.53 | ORIGINAL_EDITION | 19:31:52.299644 | 676/677/19 | 4/09c2087c0bc5 | 03e0b4a82c51/f81067b8ebcc |
| R258.D00-250.2c2bee720590.54 | ORIGINAL_EDITION | 19:31:52.299677 | 676/677/20 | 4/f49ae51df023 | 1071c56d5a94/b11d22a68624 |
| R258.D00-250.1847ed96246d.55 | ORIGINAL_EDITION | 19:31:52.299711 | 676/677/21 | 4/07ceae14c31a | 8e967b36d47e/7be3e90c76f0 |
| R258.D00-250.91e36d796a73.56 | ORIGINAL_EDITION | 19:31:52.299747 | 676/677/22 | 4/3c651f415505 | 5d30b99d907c/fc22fc80229c |
| R258.D00-250.23427e714412.57 | ORIGINAL_EDITION | 19:31:52.299780 | 676/677/23 | 4/a179f90e5e0f | 7022a0ad39ba/08b89bdc12cf |
| R258.D00-250.2c9f6ef2068c.58 | ORIGINAL_EDITION | 19:31:52.299815 | 676/677/24 | 4/40c14a953607 | a839502cd113/d931df903d2b |
| R258.D00-250.2c9f6ef2068c.59 | ORIGINAL_EDITION | 19:31:52.299850 | 676/677/25 | 4/15b3f2beb29d | 162a120728dc/927ec2559625 |
| R258.D00-250.2c9f6ef2068c.60 | ORIGINAL_EDITION | 19:31:52.299883 | 676/677/26 | 4/da3abbc97718 | facda1c3349c/ff8064138e16 |
| R258.D00-251.2c2bee720590.61 | ORIGINAL_EDITION | 19:31:52.299916 | 676/677/27 | 4/df96707846e6 | b048d31f3e0c/1f05f2f57c44 |
| R258.D00-251.2c2bee720590.62 | ORIGINAL_EDITION | 19:31:52.299951 | 676/677/28 | 4/530a4119e83a | f60764771afe/6f4c52685d51 |
| R258.D00-251.2c2bee720590.63 | ORIGINAL_EDITION | 19:31:52.299985 | 676/677/29 | 4/0d31f006ceba | dae0f44ba9cc/c31e988a4d18 |
| R258.D00-251.1847ed96246d.64 | ORIGINAL_EDITION | 19:31:52.300018 | 676/677/30 | 4/b5eb2c69d061 | 3141e3cd6bd6/46cca022b9ae |
| R258.D00-251.23427e714412.65 | ORIGINAL_EDITION | 19:31:52.300051 | 676/677/31 | 4/10e6010a12d4 | ed218f55e278/1303e6f3cf43 |
| R258.D00-251.2c9f6ef2068c.66 | ORIGINAL_EDITION | 19:31:52.300085 | 676/677/32 | 4/dd3fbb39f1c0 | 2868057e3790/952a0026b761 |
| R258.D00-251.2c9f6ef2068c.67 | ORIGINAL_EDITION | 19:31:52.300118 | 676/677/33 | 4/2c4e6f2a22f6 | cd00ccc995ba/174c23153a33 |
| R258.D00-251.2c9f6ef2068c.68 | ORIGINAL_EDITION | 19:31:52.300151 | 676/677/34 | 4/1b741ef0ccdc | c1f494a08ed0/f34630262866 |
| R258.D00-252.2c2bee720590.69 | ORIGINAL_EDITION | 19:31:52.300185 | 676/677/35 | 4/12ebe27eb99c | 3e239b3a2252/1dc035e2dede |
| R258.D00-252.2c2bee720590.70 | ORIGINAL_EDITION | 19:31:52.300218 | 676/677/36 | 4/2654512982a0 | 3e06cb5f6dbc/51bec1bf1802 |
| R258.D00-252.2c2bee720590.71 | ORIGINAL_EDITION | 19:31:52.300255 | 671/672/1 | 4/7741e0d6bdbf | de44f2a0ee67/a18540d42a55 |
| R258.D00-252.1847ed96246d.72 | ORIGINAL_EDITION | 19:31:52.300288 | 671/672/2 | 4/8793e5fcd712 | 57245f98ed8e/9a7066bab665 |
| R258.D00-252.2c9f6ef2068c.73 | ORIGINAL_EDITION | 19:31:52.300321 | 671/672/3 | 4/247e09157b35 | 235e1c821d7b/812411ab1bfa |
| R258.D00-252.2c9f6ef2068c.74 | ORIGINAL_EDITION | 19:31:52.300355 | 671/672/4 | 4/581f84856b26 | a0cfe040d51c/eb3e8b545d7c |
| R258.D00-252.2c9f6ef2068c.75 | ORIGINAL_EDITION | 19:31:52.300388 | 671/672/5 | 4/2cc0a287f17f | 9d6d67ab8ce7/dd3b17841fe9 |
| R258.D00-252.e0837647b02d.76 | ORIGINAL_EDITION | 19:31:52.300422 | 671/672/6 | 4/b97f0b9cc51d | 66c534db3e77/ab900f914adc |
| R258.D00-252.e0837647b02d.77 | ORIGINAL_EDITION | 19:31:52.300455 | 671/672/7 | 4/4d3f479b8d60 | 8a387b0f3a99/7dc29c2fa9b1 |
| R258.D00-252.3fbb4955681e.78 | ORIGINAL_EDITION | 19:31:52.300487 | 671/672/8 | 4/bf1272767e4d | 04b9a2041ba6/4cd50ed1d27b |
| R258.D00-252.3fbb4955681e.79 | ORIGINAL_EDITION | 19:31:52.300520 | 671/672/9 | 4/6091ce478d81 | b5a12e5b4bd4/46b73216aa4e |
| R258.D00-253.2c2bee720590.80 | ORIGINAL_EDITION | 19:31:52.300556 | 671/672/10 | 4/9b5a423c7a75 | 907f320ec5ce/30ece01cf01f |
| R258.D00-253.2c2bee720590.81 | ORIGINAL_EDITION | 19:31:52.300589 | 671/672/11 | 4/d46f723b5ce1 | 94cdced0496b/333af490e409 |
| R258.D00-253.2c2bee720590.82 | ORIGINAL_EDITION | 19:31:52.300623 | 671/672/12 | 4/f929580f2a61 | e4b849c21e6e/9e2830d616ef |
| R258.D00-253.1847ed96246d.83 | ORIGINAL_EDITION | 19:31:52.300656 | 671/672/13 | 4/800819a2bba4 | 13d9c26de94f/fd8f3318e7d1 |
| R258.D00-253.245bc71e301a.84 | ORIGINAL_EDITION | 19:31:52.300690 | 671/672/14 | 4/8b6653f5c7d8 | d4a438feeb21/0bc07d1cedbe |
| R258.D00-253.22362563ee97.85 | ORIGINAL_EDITION | 19:31:52.300723 | 671/672/15 | 4/313af29e56c9 | 0535ca77a1d1/51af326151a6 |
| R258.D00-253.22362563ee97.86 | ORIGINAL_EDITION | 19:31:52.300757 | 671/672/16 | 4/c8f38bb51848 | 2691e5832975/bbe3fc345f26 |
| R258.D00-253.e0837647b02d.87 | ORIGINAL_EDITION | 19:31:52.300790 | 671/672/17 | 4/665879685ac5 | fde36082308b/0783fc155fc9 |
| R258.D00-253.e0837647b02d.88 | ORIGINAL_EDITION | 19:31:52.300823 | 671/672/18 | 4/d66b78888aab | ec51fff0713c/ea061a53747e |
| R258.D00-253.3fbb4955681e.89 | ORIGINAL_EDITION | 19:31:52.300856 | 671/672/19 | 4/3c57a1c877b6 | 6cf5b0da2079/a2f946b412ab |
| R258.D00-253.3fbb4955681e.90 | ORIGINAL_EDITION | 19:31:52.300891 | 671/672/20 | 4/86c622ddfb9d | 96b6556b79a0/a215a0f7dd37 |
| R258.D00-253.b33d4ac74bd1.91 | ORIGINAL_EDITION | 19:31:52.300925 | 671/672/21 | 4/3a0eb7c332df | 995a7bc8b6b3/23a16668c6ed |
| R258.D00-253.b33d4ac74bd1.92 | ORIGINAL_EDITION | 19:31:52.300958 | 671/672/22 | 4/cc5a2f36e606 | 82d7243fde16/572001a2eea6 |
| R258.D00-254.2c2bee720590.93 | ORIGINAL_EDITION | 19:31:52.300991 | 671/672/23 | 4/e3d2872d1c49 | 96da402fae43/2b02e2337599 |
| R258.D00-254.2c2bee720590.94 | ORIGINAL_EDITION | 19:31:52.301024 | 671/672/24 | 4/0e993344db0f | d3421460e4cc/5d064c80c2d0 |
| R258.D00-254.2c2bee720590.95 | ORIGINAL_EDITION | 19:31:52.301058 | 671/672/25 | 4/7b1be535e393 | 171b076a758c/5a5cdfbd18e3 |
| R258.D00-254.1847ed96246d.96 | ORIGINAL_EDITION | 19:31:52.301093 | 671/672/26 | 4/febfa6d8d084 | 6e427697d52d/5239c50961a5 |
| R258.D00-254.1847ed96246d.97 | ORIGINAL_EDITION | 19:31:52.301125 | 671/672/27 | 4/b9261404b8ad | a07300a898fe/da50a1e2b899 |
| R258.D00-254.f908be6058f9.98 | ORIGINAL_EDITION | 19:31:52.301159 | 671/672/28 | 4/eeea43c3f3e1 | a4007aa34920/2fcc20f68073 |
| R258.D00-254.f908be6058f9.99 | ORIGINAL_EDITION | 19:31:52.301193 | 671/672/29 | 4/74b7e269f089 | a05f5e1976f0/e708c567b355 |
| R258.D00-254.245bc71e301a.100 | ORIGINAL_EDITION | 19:31:52.301230 | 671/672/30 | 4/f71e5c230434 | e9688547dbd1/bfb1741bca6d |
| R258.D00-254.245bc71e301a.101 | ORIGINAL_EDITION | 19:31:52.301264 | 671/672/31 | 4/9dd885735f52 | d616a92bd70b/7e3e952bd588 |
| R258.D00-254.245bc71e301a.102 | ORIGINAL_EDITION | 19:31:52.301299 | 671/672/32 | 4/b7ae16aff06c | b8c312de5972/6ee81864a4e5 |
| R258.D00-254.245bc71e301a.103 | ORIGINAL_EDITION | 19:31:52.301333 | 671/672/33 | 4/87e5f776228a | 8537b86e7d8d/09a226276cf7 |
| R258.D00-254.22362563ee97.104 | ORIGINAL_EDITION | 19:31:52.301367 | 671/672/34 | 4/cde640b04685 | ac7c567ea94b/27dc8f23b881 |
| R258.D00-254.22362563ee97.105 | ORIGINAL_EDITION | 19:31:52.301400 | 671/672/35 | 4/3c7279f5dca2 | 0b0bf3adf30f/c83bb137c244 |
| R258.D00-254.3fbb4955681e.106 | ORIGINAL_EDITION | 19:31:52.301435 | 671/672/36 | 4/538758826aa7 | 7f48a24e4f1c/c7ef54147341 |
| R258.D00-254.3fbb4955681e.107 | ORIGINAL_EDITION | 19:31:52.301468 | 672/673/1 | 4/79d1cf52121d | ff01abe9b01c/7395f2684ffe |
| R258.D00-254.b33d4ac74bd1.108 | ORIGINAL_EDITION | 19:31:52.301502 | 672/673/2 | 4/a1a0ac4432ad | 7a84a3f2bb18/d6a108e88229 |
| R258.D00-254.b33d4ac74bd1.109 | ORIGINAL_EDITION | 19:31:52.301535 | 672/673/3 | 4/84caddaa4921 | e99c5420f1da/c8d7ede34566 |
| R258.D00-254.9d7768a63e9a.110 | ORIGINAL_EDITION | 19:31:52.301569 | 672/673/4 | 4/fc0f2adca842 | ae5ebd1458a2/32eb8eba371f |
| R258.D00-255.2c2bee720590.111 | ORIGINAL_EDITION | 19:31:52.301602 | 672/673/5 | 4/eeee72b8e67d | 9126bee8450a/bc138074cb36 |
| R258.D00-255.2c2bee720590.112 | ORIGINAL_EDITION | 19:31:52.301636 | 672/673/6 | 4/32b28560f87f | 5e6309d48697/857eee14b500 |
| R258.D00-255.1847ed96246d.113 | ORIGINAL_EDITION | 19:31:52.301670 | 672/673/7 | 4/1c4b249feeb9 | f8822a863bfc/f7616ededa80 |
| R258.D00-255.1847ed96246d.114 | ORIGINAL_EDITION | 19:31:52.301704 | 672/673/8 | 4/7890b2ea238f | 3753889fee19/4767e09eb07c |
| R258.D00-255.f908be6058f9.115 | ORIGINAL_EDITION | 19:31:52.301737 | 672/673/9 | 4/5b87139051b1 | 3a7d4c4d9ef1/139b9dcca5bb |
| R258.D00-255.f908be6058f9.116 | ORIGINAL_EDITION | 19:31:52.301771 | 672/673/10 | 4/0f7773ea290f | 89968d94c219/023f7529656e |
| R258.D00-255.245bc71e301a.117 | ORIGINAL_EDITION | 19:31:52.301814 | 672/673/11 | 4/240df69bd6d2 | cb13f6b2d234/86a3cb71d81a |
| R258.D00-255.245bc71e301a.118 | ORIGINAL_EDITION | 19:31:52.301847 | 672/673/12 | 4/3e06b7408c60 | 0549904fb818/abdf8d526805 |
| R258.D00-255.245bc71e301a.119 | ORIGINAL_EDITION | 19:31:52.301880 | 672/673/13 | 4/ddb16caedcb2 | 3f240c73f961/29b81f3b5a6e |
| R258.D00-255.245bc71e301a.120 | ORIGINAL_EDITION | 19:31:52.301914 | 672/673/14 | 4/9a2eb8a3c349 | 855a27e3849d/823a0e90570e |
| R258.D00-255.245bc71e301a.121 | ORIGINAL_EDITION | 19:31:52.301949 | 672/673/15 | 4/5186cab21643 | 410399ce7a07/f8f40b1b21ed |
| R258.D00-255.22362563ee97.122 | ORIGINAL_EDITION | 19:31:52.301983 | 672/673/16 | 4/158643342817 | b90de265f068/97ed4f1e0ac8 |
| R258.D00-255.22362563ee97.123 | ORIGINAL_EDITION | 19:31:52.302021 | 672/673/17 | 4/77e13ef16f4a | ddd790bd9aec/0602691b3674 |
| R258.D00-255.22362563ee97.124 | ORIGINAL_EDITION | 19:31:52.302058 | 672/673/18 | 4/7be372385614 | 8daae9f33774/65779f45ac0a |
| R258.D00-255.22362563ee97.125 | ORIGINAL_EDITION | 19:31:52.302092 | 672/673/19 | 4/810ae2d2e946 | 3443ee7a672c/873b99e26db2 |
| R258.D00-255.b33d4ac74bd1.126 | ORIGINAL_EDITION | 19:31:52.302128 | 672/673/20 | 4/c05cd8f15020 | 7a7841d7cf64/267f87b258a3 |
| R258.D00-255.b33d4ac74bd1.127 | ORIGINAL_EDITION | 19:31:52.302162 | 672/673/21 | 4/765030163094 | aee2357fa3e3/0c9b17d0b99e |
| R258.D00-255.9d7768a63e9a.128 | ORIGINAL_EDITION | 19:31:52.302196 | 672/673/22 | 4/50dbbaf652ee | 8f6e86923e8e/48c681c0d50a |
| R258.D00-256.2c2bee720590.129 | ORIGINAL_EDITION | 19:31:52.302231 | 672/673/23 | 4/e23ad66c199a | cc6db323dbec/131d608be6fe |
| R258.D00-256.2c2bee720590.130 | ORIGINAL_EDITION | 19:31:52.302265 | 672/673/24 | 4/551cee89a260 | 89eead9e1d10/951b862abe87 |
| R258.D00-256.2c2bee720590.131 | ORIGINAL_EDITION | 19:31:52.302298 | 672/673/25 | 4/ea4cf98bc498 | 5dde4e0836af/7660774fec75 |
| R258.D00-256.1847ed96246d.132 | ORIGINAL_EDITION | 19:31:52.302331 | 672/673/26 | 4/b84d5a8d772a | 0e9523b422a7/6c5dc802a5d7 |
| R258.D00-256.1847ed96246d.133 | ORIGINAL_EDITION | 19:31:52.302365 | 672/673/27 | 4/0a4f6d5f9a88 | 954a033f93d0/8be507ace224 |
| R258.D00-256.f908be6058f9.134 | ORIGINAL_EDITION | 19:31:52.302399 | 672/673/28 | 4/c921899898e9 | 19efad4ce9ca/228593a96f1d |
| R258.D00-256.f908be6058f9.135 | ORIGINAL_EDITION | 19:31:52.302434 | 672/673/29 | 4/5f9ea9e50771 | 4bc7c4c243e1/5d539cf1f2f7 |
| R258.D00-256.245bc71e301a.136 | ORIGINAL_EDITION | 19:31:52.302468 | 672/673/30 | 4/bdc4125bcfbd | d4617954dbbf/7ab408410246 |
| R258.D00-256.245bc71e301a.137 | ORIGINAL_EDITION | 19:31:52.302502 | 672/673/31 | 4/095ab184744f | 54c699f046a9/cb900b0ad3b4 |
| R258.D00-256.b33d4ac74bd1.138 | ORIGINAL_EDITION | 19:31:52.302535 | 672/673/32 | 4/ce6c0cb007ce | 29351811d07c/da4adfbd9459 |
| R258.D00-256.b33d4ac74bd1.139 | ORIGINAL_EDITION | 19:31:52.302568 | 672/673/33 | 4/3a1f6f073d04 | b8fb803d14b4/31bae9e05126 |
| R258.D00-256.9d7768a63e9a.140 | ORIGINAL_EDITION | 19:31:52.302601 | 672/673/34 | 4/285494b2be59 | 2100be3733da/0e451a998899 |
| R258.D00-257.2c2bee720590.141 | ORIGINAL_EDITION | 19:31:52.302635 | 672/673/35 | 4/8d51ed0e33fe | 863bf2e46e07/061fa3a6841b |
| R258.D00-257.2c2bee720590.142 | ORIGINAL_EDITION | 19:31:52.302668 | 672/673/36 | 4/07015e2267ef | 6b511c0f30b9/f91381723b02 |
| R258.D00-257.2c2bee720590.143 | ORIGINAL_EDITION | 19:31:52.302701 | 667/668/1 | 4/b28b11be62f4 | 6d457ffe19a4/a7cd0cf1b1b3 |
| R258.D00-257.1847ed96246d.144 | ORIGINAL_EDITION | 19:31:52.302735 | 667/668/2 | 4/c992892045e5 | 46989e6ab496/4a16f95956b6 |
| R258.D00-257.1847ed96246d.145 | ORIGINAL_EDITION | 19:31:52.302768 | 667/668/3 | 4/cbfdd9775503 | a3c86ad76435/d989e4d25f5b |
| R258.D00-257.f908be6058f9.146 | ORIGINAL_EDITION | 19:31:52.302803 | 667/668/4 | 4/8c72ed872866 | 88d19d87f1bd/fbc49d180e09 |
| R258.D00-257.f908be6058f9.147 | ORIGINAL_EDITION | 19:31:52.302835 | 667/668/5 | 4/daf839edb77f | 51b8d40bea23/c39d50a630cd |
| R258.D00-257.245bc71e301a.148 | ORIGINAL_EDITION | 19:31:52.302868 | 667/668/6 | 4/2638bcdd17a5 | e195c05fff7c/05c1db9c32f2 |
| R258.D00-257.245bc71e301a.149 | ORIGINAL_EDITION | 19:31:52.302901 | 667/668/7 | 4/bccea103fe67 | 41bd9a9bdb98/94c8bf8eee6b |
| R258.D00-257.9d7768a63e9a.150 | ORIGINAL_EDITION | 19:31:52.302934 | 667/668/8 | 4/b404b378423f | 87a7ac9825bd/a5ede283b899 |
| R258.D00-258.2c2bee720590.151 | ORIGINAL_EDITION | 19:31:52.302968 | 667/668/9 | 4/63730a9fa6be | d11bfd3cdbeb/d25f4a73c603 |
| R258.D00-258.2c2bee720590.152 | ORIGINAL_EDITION | 19:31:52.303001 | 667/668/10 | 4/7925817f2d20 | d1532cacd5e2/4e79f900a2c5 |
| R258.D00-258.1847ed96246d.153 | ORIGINAL_EDITION | 19:31:52.303037 | 667/668/11 | 4/5e255711721b | c12a10357b08/0b7e0b1868ab |
| R258.D00-258.1847ed96246d.154 | ORIGINAL_EDITION | 19:31:52.303071 | 667/668/12 | 4/a353b29d0bfd | 99ca6c36c2eb/1102fb95d634 |
| R258.D00-258.f908be6058f9.155 | ORIGINAL_EDITION | 19:31:52.303104 | 667/668/13 | 4/f17189c6f90e | 277243b64e07/273e2e82a448 |
| R258.D00-258.f908be6058f9.156 | ORIGINAL_EDITION | 19:31:52.303139 | 667/668/14 | 4/d7c62ce7f67e | 017c6c180d9d/bf4bb137c3df |
| R258.D00-258.245bc71e301a.157 | ORIGINAL_EDITION | 19:31:52.303172 | 667/668/15 | 4/1cf1bfab8f08 | fb683b36052e/f2c203e9d601 |
| R258.D00-258.245bc71e301a.158 | ORIGINAL_EDITION | 19:31:52.303205 | 667/668/16 | 4/0507921911f1 | 9be720c5bdc8/bba0b480ca0e |
| R258.D00-258.245bc71e301a.159 | ORIGINAL_EDITION | 19:31:52.303241 | 667/668/17 | 4/8c5458fd22f2 | dbb4ac90734a/b8a0fe570871 |
| R258.D00-259.2c2bee720590.160 | ORIGINAL_EDITION | 19:31:52.303277 | 667/668/18 | 4/ad59b525534a | 1c08c876d374/2123ccc78cc6 |
| R258.D00-259.2c2bee720590.161 | ORIGINAL_EDITION | 19:31:52.303313 | 667/668/19 | 4/9f85766d7149 | 7c10d2851bbf/aa1b15e49c38 |
| R258.D00-259.1847ed96246d.162 | ORIGINAL_EDITION | 19:31:52.303347 | 667/668/20 | 4/7cc8a803f9f9 | 3325f0aed1c6/b64c325c3f8d |
| R258.D00-259.1847ed96246d.163 | ORIGINAL_EDITION | 19:31:52.303382 | 667/668/21 | 4/402a42c51729 | 1885936e2e0e/674f4c3f96e4 |
| R258.D00-259.f908be6058f9.164 | ORIGINAL_EDITION | 19:31:52.303415 | 667/668/22 | 4/d92db1b3dc37 | 23778f839828/7c1ac90b911c |
| R258.D00-259.f908be6058f9.165 | ORIGINAL_EDITION | 19:31:52.303450 | 667/668/23 | 4/a42bdb177459 | 8b2d1353d914/d1df9bfb6d0d |
| R258.D00-260.2c2bee720590.166 | ORIGINAL_EDITION | 19:31:52.303484 | 667/668/24 | 4/240f0a8da715 | b6ddafa842f4/596e02be59f9 |
| R258.D00-260.2c2bee720590.167 | ORIGINAL_EDITION | 19:31:52.303518 | 667/668/25 | 4/6cdad19d7822 | d56003252cec/82af9d254f28 |
| R258.D00-260.1847ed96246d.168 | ORIGINAL_EDITION | 19:31:52.303552 | 667/668/26 | 4/70606e8cb14b | 3fdda72dee5b/7ca537adebb6 |
| R258.D00-260.1847ed96246d.169 | ORIGINAL_EDITION | 19:31:52.303585 | 667/668/27 | 4/dfa6fb0fd520 | d067875c9a9f/9619e55c94ab |
| R258.D00-261.2c2bee720590.170 | ORIGINAL_EDITION | 19:31:52.303619 | 667/668/28 | 4/914baff885db | e6603bba74b5/fe91fc42e0c7 |
| R258.D00-261.2c2bee720590.171 | ORIGINAL_EDITION | 19:31:52.303656 | 667/668/29 | 4/bc91f8905562 | a029212bb860/4683285588eb |
| FIRST.D00-245 | ORIGINAL_FIRST | 19:31:52.303689 | 667/668/30 | 5/f3ea43da79cc | 99019cee2b66/0080bce6b785 |
| FIRST.D00-246 | ORIGINAL_FIRST | 19:31:52.303723 | 667/668/31 | 5/ffcf4729d010 | e64fbe85dd69/ff668ac9a5e4 |
| FIRST.D00-247 | ORIGINAL_FIRST | 19:31:52.303756 | 667/668/32 | 2/342a00994e76 | cd3d81b3e401/de5c52b5b89b |
| FIRST.D00-248 | ORIGINAL_FIRST | 19:31:52.303790 | 667/668/33 | 6/cdfb7ce227bf | 65061890625f/56b60c9ab2c8 |
| FIRST.D00-249 | ORIGINAL_FIRST | 19:31:52.303824 | 667/668/34 | 3/2b290cb1cf86 | 94ec8666098b/31cacaa53dce |
| FIRST.D00-250 | ORIGINAL_FIRST | 19:31:52.303857 | 667/668/35 | 3/8b8ea5b81297 | 904e5548029e/b7795b0efd2b |
| FIRST.D00-251 | ORIGINAL_FIRST | 19:31:52.303890 | 667/668/36 | 3/5c7cb6a7aefd | 752af050910d/d903383da0a1 |
| FIRST.D00-252 | ORIGINAL_FIRST | 19:31:52.303924 | 675/676/1 | 5/0f5a8bb95ea0 | fe2f69928a49/f0d7db980bdd |
| FIRST.D00-253 | ORIGINAL_FIRST | 19:31:52.303957 | 675/676/2 | 4/3a0b55d12eb0 | b083156b0320/d650454fdad3 |
| FIRST.D00-254 | ORIGINAL_FIRST | 19:31:52.303990 | 675/676/3 | 3/96dcef5d75a7 | 29db590b2bc0/6e7d2292f081 |
| FIRST.D00-255 | ORIGINAL_FIRST | 19:31:52.304024 | 675/676/4 | 5/cceb61b940f5 | 78daa5cebfee/8586275064f1 |
| FIRST.D00-256 | ORIGINAL_FIRST | 19:31:52.304057 | 675/676/5 | 4/1d170ea672bb | f1a436b2f5cd/7aa50d90c0b1 |
| FIRST.D00-257 | ORIGINAL_FIRST | 19:31:52.304090 | 675/676/6 | 2/1c11141afece | b002353f5c3a/f52515f45d03 |
| FIRST.D00-258 | ORIGINAL_FIRST | 19:31:52.304124 | 675/676/7 | 5/91a8e045b7e1 | ba0c25d2d93b/94a0ee3f3010 |
| FIRST.D00-259 | ORIGINAL_FIRST | 19:31:52.304158 | 675/676/8 | 5/5877fa812859 | 1af34e1a38da/85209e3894d7 |
| FIRST.D00-260 | ORIGINAL_FIRST | 19:31:52.304192 | 675/676/9 | 5/040abf118936 | 926e09bde48e/e876895e34ca |
| FIRST.D00-261 | ORIGINAL_FIRST | 19:31:52.304228 | 675/676/10 | 3/0480032e6808 | 0091ad23dfde/1cca90120546 |
| FIRST.D00-262 | ORIGINAL_FIRST | 19:31:52.304263 | 675/676/11 | 5/1ad69af9e36d | a6defdb30c02/454a0cfda8b5 |
| FIRST.D00-263 | ORIGINAL_FIRST | 19:31:52.304296 | 675/676/12 | 3/0006b053d6e5 | dd7873ba1f0c/1593cb91b429 |
| D00-245@264 | CLOSED_PRESERVED | 19:31:52.304329 | 675/676/13 | 1/ed11e5e33093 | 28b59ef4387e/dee021acecfd |
| D00-246@264 | CLOSED_PRESERVED | 19:31:52.304362 | 675/676/14 | 1/ed11e5e33093 | 4468c39f97f6/9c2c57893b91 |
| D00-247@264 | CLOSED_PRESERVED | 19:31:52.304395 | 675/676/15 | 1/ed11e5e33093 | 34acd9690ebd/5d89806e8bc3 |
| D00-248@264 | EMPTY | 19:31:52.304429 | 675/676/16 | 1/ed11e5e33093 | c9b4cd12a40c/b6fe58167f7f |
| D00-249@264 | CLOSED_PRESERVED | 19:31:52.304463 | 675/676/17 | 1/ed11e5e33093 | 30b04d4bb30a/1723e31dd253 |
| D00-250@264 | CLOSED_PRESERVED | 19:31:52.304497 | 675/676/18 | 1/ed11e5e33093 | 73e127670bdf/2145007027d8 |
| D00-251@264 | CLOSED_PRESERVED | 19:31:52.304530 | 675/676/19 | 1/ed11e5e33093 | a221d38fada3/952aa605a1eb |
| D00-252@264 | CLOSED_PRESERVED | 19:31:52.304562 | 675/676/20 | 1/ed11e5e33093 | 52f04c66dc5f/ceacca7c8536 |
| D00-253@264 | CLOSED_PRESERVED | 19:31:52.304596 | 675/676/21 | 1/ed11e5e33093 | ef22bea821dd/f3be82f2a9e1 |
| D00-254@264 | CLOSED_PRESERVED | 19:31:52.304628 | 675/676/22 | 1/ed11e5e33093 | 49a4664da32f/5677af0f7131 |
| D00-255@264 | OPEN | 19:31:52.304661 | 675/676/23 | 1/ed11e5e33093 | 5542312b7104/9866049665a2 |
| D00-256@264 | CLOSED_PRESERVED | 19:31:52.304694 | 675/676/24 | 1/ed11e5e33093 | 1e8eda1d35c4/00894afe7542 |
| D00-257@264 | CLOSED_PRESERVED | 19:31:52.304727 | 675/676/25 | 1/ed11e5e33093 | a12376f627d9/3888f3d7bdac |
| D00-258@264 | OPEN | 19:31:52.304760 | 675/676/26 | 1/ed11e5e33093 | 3db3b0c34a80/3ce869af4db3 |
| D00-259@264 | EMPTY | 19:31:52.304793 | 675/676/27 | 1/ed11e5e33093 | f4f50b10fe66/11b5e8783a0d |
| D00-260@264 | CLOSED_PRESERVED | 19:31:52.304827 | 675/676/28 | 1/ed11e5e33093 | 3ae020ff8a5c/aa6223790181 |
| D00-261@264 | CLOSED_PRESERVED | 19:31:52.304862 | 675/676/29 | 1/ed11e5e33093 | 5b4e816286aa/8cc58b801154 |
| D00-262@264 | OPEN | 19:31:52.304899 | 675/676/30 | 1/ed11e5e33093 | efd3b65788e0/a3a914f0b6be |
| D00-263@264 | OPEN | 19:31:52.304933 | 675/676/31 | 1/ed11e5e33093 | b0a603cb3918/c98990bf709f |
| D00-264@264 | OPEN | 19:31:52.304968 | 675/676/32 | 1/ed11e5e33093 | acf491515532/48604aa2f3e5 |
| D00-245@265 | CLOSED_PRESERVED | 19:31:52.305001 | 675/676/33 | 1/ed11e5e33093 | 78df8da4bb9a/578af7dfebf9 |
| D00-246@265 | CLOSED_PRESERVED | 19:31:52.305033 | 675/676/34 | 1/ed11e5e33093 | f1d45ddc3703/f0dbef38b276 |
| D00-247@265 | CLOSED_PRESERVED | 19:31:52.305067 | 675/676/35 | 1/ed11e5e33093 | 659574c54290/5073345d5be6 |
| D00-248@265 | EMPTY | 19:31:52.305099 | 675/676/36 | 1/ed11e5e33093 | 5994e143bc09/66b067e18ca4 |
| D00-249@265 | CLOSED_PRESERVED | 19:31:52.305132 | 673/674/1 | 1/ed11e5e33093 | e50660cdf450/caa3cfdbb846 |
| D00-250@265 | CLOSED_PRESERVED | 19:31:52.305167 | 673/674/2 | 1/ed11e5e33093 | db939c2fcfcd/bf64f2185c82 |
| D00-251@265 | CLOSED_PRESERVED | 19:31:52.305202 | 673/674/3 | 1/ed11e5e33093 | 32906fe2e1f7/d75dc2f3317f |
| D00-252@265 | CLOSED_PRESERVED | 19:31:52.305237 | 673/674/4 | 1/ed11e5e33093 | 4b321edc535e/904fdb994ecb |
| D00-253@265 | CLOSED_PRESERVED | 19:31:52.305270 | 673/674/5 | 1/ed11e5e33093 | 4a3552590b79/a0b5c8bdcd39 |
| D00-254@265 | CLOSED_PRESERVED | 19:31:52.305303 | 673/674/6 | 1/ed11e5e33093 | 888dbab3b217/4f5de2c5cb79 |
| D00-255@265 | OPEN | 19:31:52.305335 | 673/674/7 | 1/ed11e5e33093 | d126302c4270/4920f993d36a |
| D00-256@265 | CLOSED_PRESERVED | 19:31:52.305368 | 673/674/8 | 1/ed11e5e33093 | 0812637a518b/cb40b9e7d580 |
| D00-257@265 | CLOSED_PRESERVED | 19:31:52.305401 | 673/674/9 | 1/ed11e5e33093 | 11e717776bf1/5fd6ef6ecf26 |
| D00-258@265 | OPEN | 19:31:52.305433 | 673/674/10 | 1/ed11e5e33093 | f64244ce5fc8/0aaa2d2763a9 |
| D00-259@265 | EMPTY | 19:31:52.305467 | 673/674/11 | 1/ed11e5e33093 | 5016a29625ff/895ed9a82a0f |
| D00-260@265 | CLOSED_PRESERVED | 19:31:52.305501 | 673/674/12 | 1/ed11e5e33093 | b149f78621d5/df2c6d29ca99 |
| D00-261@265 | CLOSED_PRESERVED | 19:31:52.305534 | 673/674/13 | 1/ed11e5e33093 | b87a5efa95be/4ede43a04ea0 |
| D00-262@265 | OPEN | 19:31:52.305567 | 673/674/14 | 1/ed11e5e33093 | c25c6b4a4436/f80b1a6d4e9c |
| D00-263@265 | OPEN | 19:31:52.305601 | 673/674/15 | 1/ed11e5e33093 | f43ea299d356/275d74931968 |
| D00-264@265 | OPEN | 19:31:52.305634 | 673/674/16 | 1/ed11e5e33093 | ca3eadc1bbf8/026c2ba6408d |
| D00-265@265 | OPEN | 19:31:52.305667 | 673/674/17 | 1/ed11e5e33093 | b48aa30c88c1/2da1e22bc4bb |
| D00-245@266 | CLOSED | 19:31:52.305700 | 673/674/18 | 3/701eb5c69663 | 0d33fc6af9a6/3a5cbf6701b3 |
| D00-246@266 | CLOSED | 19:31:52.305733 | 673/674/19 | 3/fdb05d01440f | ec5ca9d78530/d2b07f57ca78 |
| D00-247@266 | CLOSED | 19:31:52.305766 | 673/674/20 | 3/95c5245ec236 | a277a11fe32e/da9046fde058 |
| D00-248@266 | EMPTY | 19:31:52.305799 | 673/674/21 | 3/ba97535a215e | acdb4dd04d88/e0f826132cf2 |
| D00-249@266 | CLOSED | 19:31:52.305833 | 673/674/22 | 3/e8be1cc67eca | ce53b6b3b324/a2fa3b227c1d |
| D00-250@266 | CLOSED | 19:31:52.305866 | 673/674/23 | 3/1f967748ba80 | 178bb6befca8/67ab779bcefd |
| D00-251@266 | CLOSED | 19:31:52.305898 | 673/674/24 | 3/0351b7d271d2 | bd7a970c9ad0/cc0a1826d008 |
| D00-252@266 | CLOSED | 19:31:52.305930 | 673/674/25 | 3/1116d009777f | 0198105a153d/fa221eccd994 |
| D00-253@266 | CLOSED | 19:31:52.305963 | 673/674/26 | 3/6fc34933bb57 | edcbc8e194de/3d71b82fba96 |
| D00-254@266 | CLOSED | 19:31:52.305995 | 673/674/27 | 3/646c0fb66ccd | a9f9fee3a959/ea970830cf0a |
| D00-255@266 | OPEN | 19:31:52.306028 | 673/674/28 | 3/e1162473761f | af4bc43bc869/59e4c6d8bcdc |
| D00-256@266 | CLOSED | 19:31:52.306060 | 673/674/29 | 3/815f5dac6398 | 24c6788efd29/0f0dbdca7a0a |
| D00-257@266 | CLOSED | 19:31:52.306094 | 673/674/30 | 3/c5de13b34be1 | 07fd961e9c81/7b6edfd56d4e |
| D00-258@266 | OPEN | 19:31:52.306127 | 673/674/31 | 3/c7ae810cf4a7 | 41f2693b710f/2d9f6c9c8fd8 |
| D00-259@266 | EMPTY | 19:31:52.306161 | 673/674/32 | 3/9559c21115b3 | 9d2bf07e47af/5324eeeee2c3 |
| D00-260@266 | CLOSED | 19:31:52.306193 | 673/674/33 | 3/dc532244757d | 955fde7b77ce/7210ebc32dcb |
| D00-261@266 | CLOSED | 19:31:52.306229 | 673/674/34 | 3/9182198a4368 | 940503f00514/e48ab1fe93fc |
| D00-262@266 | OPEN | 19:31:52.306262 | 673/674/35 | 3/ce72dbf78121 | 73cd09946ae9/ab85f8228378 |
| D00-263@266 | CLOSED | 19:31:52.306296 | 673/674/36 | 3/5635e58307fa | de9599cb5c6b/0ed3b3ebc057 |
| D00-264@266 | CLOSED | 19:31:52.306329 | 674/675/1 | 3/c64a06a9ab71 | f85f706e9be8/6ea84183fd45 |
| D00-265@266 | OPEN | 19:31:52.306361 | 674/675/2 | 3/5b6dee90773c | 8175b119c15f/1a70110214c9 |
| D00-266@266 | OPEN | 19:31:52.306394 | 674/675/3 | 3/de0a4688b59c | f1de68ba24dc/8e362dbaf656 |
| D00-245@267 | CLOSED | 19:31:52.306426 | 674/675/4 | 3/63155b4d293f | cb96921516ad/10edcfc93372 |
| D00-246@267 | CLOSED | 19:31:52.306458 | 674/675/5 | 3/a03e7e4b4e3f | 1a541bf4d371/6cfb92aac6ec |
| D00-247@267 | CLOSED | 19:31:52.306492 | 674/675/6 | 3/50aa3e1d548c | af0f972c0e86/f996d191a5eb |
| D00-248@267 | EMPTY | 19:31:52.306525 | 674/675/7 | 3/c6016a4fb7ac | f51a2f89d33a/ed283b07645c |
| D00-249@267 | CLOSED | 19:31:52.306558 | 674/675/8 | 3/f73b7afc1a43 | f8fe25e6a1c0/d3c169088ecc |
| D00-250@267 | CLOSED | 19:31:52.306590 | 674/675/9 | 3/e5e89c7dbde5 | 3cc365acff4f/e33a728bd913 |
| D00-251@267 | CLOSED | 19:31:52.306622 | 674/675/10 | 3/a468358a2c7c | 19e1bbee8885/cb58e68eeedb |
| D00-252@267 | CLOSED | 19:31:52.306656 | 674/675/11 | 3/195eef37f8a1 | 2e5621ea21c3/dfb4cc3785da |
| D00-253@267 | CLOSED | 19:31:52.306690 | 674/675/12 | 3/c2bb25970047 | 1c1cf826f5c8/4ae24fd65296 |
| D00-254@267 | CLOSED | 19:31:52.306723 | 674/675/13 | 3/4fc9951fa072 | e5329cd23513/cc2fcc8ef018 |
| D00-255@267 | OPEN | 19:31:52.306756 | 674/675/14 | 3/90253fe8e11b | 35179640bcda/3354d4ab0f4b |
| D00-256@267 | CLOSED | 19:31:52.306789 | 674/675/15 | 3/5836ad6fdd7e | c8fbf7a55047/7a1bdf8dbb0e |
| D00-257@267 | CLOSED | 19:31:52.306823 | 674/675/16 | 3/ff5509717bd4 | 5f08f3c882a8/1db74a0174b1 |
| D00-258@267 | OPEN | 19:31:52.306855 | 674/675/17 | 3/825b51c0675d | a6bc7c89d2b0/72f89cafc2d8 |
| D00-259@267 | EMPTY | 19:31:52.306890 | 674/675/18 | 3/fccc9e46cf71 | fc09c1451fea/842a0790ec5b |
| D00-260@267 | CLOSED | 19:31:52.306922 | 674/675/19 | 3/0afb30b4a82f | 5cac69dc41cb/3deab0ba0031 |
| D00-261@267 | CLOSED | 19:31:52.306955 | 674/675/20 | 3/522c7961fba2 | 530f218debdf/ef9b4d09acec |
| D00-262@267 | OPEN | 19:31:52.306987 | 674/675/21 | 3/b1e768ebdbe7 | 3fd9eea5e957/2bb9ba5a4b5c |
| D00-263@267 | CLOSED | 19:31:52.307021 | 674/675/22 | 3/ef456a2be53c | c96b1282038b/3ccecdda39fc |
| D00-264@267 | CLOSED | 19:31:52.307054 | 674/675/23 | 3/d9fd54b196d7 | 4593252781a1/01a69b5e1198 |
| D00-265@267 | OPEN | 19:31:52.307088 | 674/675/24 | 3/b51e2a70cb5a | bfa5f40fb0ca/67f74e9a9d92 |
| D00-266@267 | OPEN | 19:31:52.307120 | 674/675/25 | 3/2d955366484c | c743dde5b3b5/b810a1005ee3 |
| D00-267@267 | OPEN | 19:31:52.307154 | 674/675/26 | 3/83883a6b0b05 | d6b1ae530bcc/f0498199d1b1 |
| D00-245 | CLOSED | 19:31:52.307188 | 674/675/27 | 6/a804eaa25531 | b2f99593dc1c/ef328748e95a |
| D00-246 | CLOSED | 19:31:52.307223 | 674/675/28 | 4/d0313d2159dc | e9dde1342138/e88cee1ae439 |
| D00-247 | CLOSED | 19:31:52.307256 | 674/675/29 | 4/1bf03da918e8 | 0b243bd47688/e66d18b39718 |
| D00-248 | EMPTY | 19:31:52.307292 | 674/675/30 | 3/a5a3b4e2ef3d | a13cc9eb1a77/08e6307fef8c |
| D00-249 | CLOSED | 19:31:52.307325 | 674/675/31 | 4/1c752b27040e | 099c536e7493/7458a4e56258 |
| D00-250 | CLOSED | 19:31:52.307357 | 674/675/32 | 5/458b4a418b1b | 9a7be685baed/8ebcabe0b486 |
| D00-251 | CLOSED | 19:31:52.307390 | 674/675/33 | 5/0601b9871991 | 9381041d6067/7b68108064a8 |
| D00-252 | CLOSED | 19:31:52.307423 | 674/675/34 | 5/3ac191dcf665 | bceea7affcc5/ebe581264781 |
| D00-253 | CLOSED | 19:31:52.307455 | 674/675/35 | 4/ec669aa382e6 | 436f7015156e/68cbcd616459 |
| D00-254 | CLOSED | 19:31:52.307489 | 674/675/36 | 5/9d46bff74222 | f604e64ce2ed/83a723af4465 |
| D00-255 | OPEN | 19:31:52.307522 | 669/670/1 | 5/fbecb91f95d3 | 5611af339c62/b17d7ddc954a |
| D00-256 | CLOSED | 19:31:52.307555 | 669/670/2 | 4/9eda5bc707f6 | cdc951eb2434/139584ea7a2b |
| D00-257 | CLOSED | 19:31:52.307587 | 669/670/3 | 5/d9141308f476 | f8bfec8df2df/84cfe0a03994 |
| D00-258 | OPEN | 19:31:52.307620 | 669/670/4 | 6/be64356b160b | 12c94ef67eb3/11abdff1a2bb |
| D00-259 | EMPTY | 19:31:52.307652 | 669/670/5 | 3/3b72a6c514fb | 2b19fd5868b0/d1fac4bbc95b |
| D00-260 | CLOSED | 19:31:52.307684 | 669/670/6 | 6/98647901bd55 | cdbd637eae3b/4106c8300b28 |
| D00-261 | CLOSED | 19:31:52.307721 | 669/670/7 | 8/208935f961e0 | e190b217ca74/75e9749a4b99 |
| D00-262 | OPEN | 19:31:52.307755 | 669/670/8 | 11/8cdaa9aaed34 | e5bee02e7816/189c5e7d95a0 |
| D00-263 | CLOSED | 19:31:52.307788 | 669/670/9 | 12/96868569a1a0 | ec260f19800b/0e7dd8c8a5fc |
| D00-264 | CLOSED | 19:31:52.307823 | 669/670/10 | 11/251268b63363 | 89f01fbe5c54/9624e42a57ad |
| D00-265 | OPEN | 19:31:52.307856 | 669/670/11 | 9/7ad4fe1721b1 | 321e495245da/45b90c1e38a0 |
| D00-266 | CLOSED | 19:31:52.307891 | 669/670/12 | 8/05b9fd154d34 | 40bd18114ead/addc282d2d99 |
| D00-267 | CLOSED | 19:31:52.307923 | 669/670/13 | 6/9614cf6dc92d | a9b7f9ced7af/879f6a18ff2d |
| D00-268 | CLOSED | 19:31:52.307956 | 669/670/14 | 5/766db80d6964 | 3cd02cdd8b79/12a70d9fbe84 |
| D00-269 | EMPTY | 19:31:52.307989 | 669/670/15 | 2/5c00a3e4407c | 938374158ff0/5b29d8bfc607 |
| NEW_GATE | NO_NEW_GATE | 19:31:52.308021 | 669/670/16 | 3/bea789415a4e | e57ac22898c5/d094ae90b5db |
| TECHNICAL | PASS_BOUNDED_SOURCE_MODEL | 19:31:52.308055 | 669/670/17 | 9/57485f2919b2 | a3a84e8de8de/a8c08b0d2097 |
| FORMAL | RETURN_DOCUMENTATION | 19:31:52.308088 | 669/670/18 | 13/e975dffd7b01 | efe6782d744c/98fe2fdc6678 |

## 正文签署

MYOS2-LEAD-002-CODEX-REVIEW-269，上海 2027-01-01T19:35:22.535720+08:00。签前正文 108,814 字节、短签 6fc0e4b587a5。本人另行复开四案双图的 208 格、225 条实边、E 的 104 对行及正文、逐项判件、六件、作者本人 G04/停笔及主线 G04。原返 724/725/2027-01-01T11:34:49.623Z/5901c9fd99f1。样本 b4b70bd9557d，证物集合 17/842b62851be7，规范签 ab73d28b7a1d，含尾签件 6b8218bba82f。

最近 P13 为 739/740/2027-01-01T11:35:11.180Z/50fd13ca6c86，容量 258400，当次 174011/173108/0/99/35/174110，累计 12082463/11671212/0/50680/10527/12133143。

单次输入峰值 P13 为 190/191/2027-01-01T11:14:35.015Z/7305e61cd90d，容量 258400，当次 242056/228495/0/32/0/242088，累计 3348926/3106394/0/4801/941/3353727。
