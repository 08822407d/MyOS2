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
date: '2026-12-27'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/evidence.md
open_questions:
- MyOS2:241:U241-01 保留独立技术待证。同一指定构建、PCI 功能、0x0004 的选择事务、三槽原值及直接消费者须另获 Owner 授权和同次原证。另有
  90 个既有技术门各守原条件。
- R241-01、R241-02 的补证须由后续独审逐项重开，D00-241 保持 OPEN。
- 完整本地 P9、项目运行和设备 I/O 均为 NOT_RUN。
followup_id: CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241
role_instances:
  coordinator:
    task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
    canonical: MYOS2-A-X18
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b5dd-f094-7cb2-a7c6-f4b6d058f47d
    canonical: MYOS2-LEAD-002-CODEX-EXEC-101
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b5fa-316f-70d1-8cc0-061cea8dc10a
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-241
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b610-de29-7112-9d4d-b30a007fbea0
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-242
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-101
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-241
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-242
published_by: MYOS2-A-X18
reviewed_exec_short12: 3dbc6507b24f
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 13/13/0
independent_recheck_P6: 13/13/0
independent_report_sha256_short12: 48100fbcfb90
designed_contract_sha256_short12: 32723dc16176
D00:
- R241-01
- R241-02
closed_items: []
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第241批独立技术裁定与主线采纳

第 241 批 PCIe 功率预算十二案通过限定源码验收。两图各 156/104/52/104，三案各 39/27/12/27，五份后签实核 390 格。独审 P6 为 13/13/0。正式退回两项文档。R241-01 涉及 U222 原观察条件，R241-02 涉及 78 项比较的逐门理由。D00-241 签 OPEN。作者冻结 133/0/91/224，审后 133/2/91/226。

MYOS2-A-X18 核同执行提交 3dbc6507b24f、六件范围、作者本人停笔回执与独审署名，采纳独审的限定源码结论和文档退回裁定。R241-01 与 R241-02 分别带入 312 号合同，补证及独立判闭前保留 D00-241 开放。

MYOS2-LEAD-002-CODEX-EXEC-101 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8112821503)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-241 提交。MYOS2-A-X18 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-242 提交[后继合同](../312-kernel-fat32-fsinfo-views-contract.md)。

以下为独审原件，SHA-256 短12 为 `48100fbcfb90`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241
batch: 241
record_type: independent_review_original
evidence_class: 限定源码、普通值、固定六件、原始签账和实际发表回读
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-241
reviewer_task_id: 01a2b5fa-316f-70d1-8cc0-061cea8dc10a
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-27T13:53:39.967838+08:00'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec: 3dbc6507b24f
exec_parent: d061f4e639bd
released_lead: 286e07656387
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
closed_items: []
open_items: &id001
- R241-01
- R241-02
D00: *id001
D00_239: CLOSED
D00_240: EMPTY
D00_241: OPEN
author_P6: 13/13/0
recheck_P6: 13/13/0
author_frozen:
- 133
- 0
- 91
- 224
after_review:
- 133
- 2
- 91
- 226
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- MyOS2:241:U241-01 保留独立技术待证。同一指定构建、PCI 功能、0x0004 的选择事务、三槽原值及直接消费者须另获 Owner 授权和同次原证。另有 90 个既有技术门各守原条件。
- R241-01、R241-02 的补证须由后续独审逐项重开，D00-241 保持 OPEN。
- 完整本地 P9、项目运行和设备 I/O 均为 NOT_RUN。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SLOT-INDICATORS-240-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-pcie-slot-indicators240-reviewed-pcie-power-budget-records241.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/evidence.md
---

# 第 241 批 PCIe 功率预算记录独立审查

第 241 批 PCIe 功率预算十二案通过限定源码验收。两图各 156/104/52/104，三案各 39/27/12/27，五份后签实核 390 格。独审 P6 为 13/13/0。正式退回两项文档。R241-01 涉及 U222 原观察条件，R241-02 涉及 78 项比较的逐门理由。D00-241 签 OPEN。作者冻结 133/0/91/224，审后 133/2/91/226。

技术裁定 PASS_BOUNDED_SOURCE_MODEL。P=0x180 是题给起点。头的低 16 位识别能力 0x0004，选择量 S、记录来源 K、数据字 D 和能力字 C 各自保留有无。代码规定的字段与题表足以判定十二案中四个成组记录。正式裁定 RETURN_DOCUMENTATION。两笔退回涉及判据说明，原有技术门与本批新增技术待证各自保留。

## 文档退回与集合签判

**R241-01 签 OPEN。** 上海 2026-12-27T13:37:52.853344+08:00，首退原件短 SHA 25526c1f7cda。作者认定 U222「该门只凭坐标与访问轨迹可满足」。在初发 D222.L367 的原序映射中，scope 要求实际选择字及显示前缀归属，authorization_needed 要求另授指定构建，evidence_needed 逐笔要求活动源定义、宏与调用分支，同一实例的 b/d/f、寄存器编号、读取来源与时序，以及实际表示、前缀参数和字节。reopen_when 还要求另一具名实例复核字段、分支、表示、字节和先后。只给坐标与访问轨迹仍缺这些证据。

| U222 原比较键 | 原窗 | 原类型 | 值 SHA | 原行 SHA |
| --- | --- | --- | --- | --- |
| scope | D222.L367 | str | fa81af5d090c | 83d85f2133a7 |
| authorization_needed | D222.L367 | str | 3328e7211ae5 | 83d85f2133a7 |
| evidence_needed | D222.L367 | list | 05a283a9d98c | 83d85f2133a7 |
| reopen_when | D222.L367 | str | dba00495fd07 | 83d85f2133a7 |

| 错误签词或转述的原窗 | 含尾 SHA |
| --- | --- |
| COMPARE241.L10235 | 00c6bba14e8a |
| FIRST241.L92 | f01acff153fd |
| FIRST241.L16139 | 00c6bba14e8a |
| D241.L863 | 72dfa09df355 |
| D241.L955 | dd1cf625896a |
| T241.L137 | 2c956d8413b1 |

判闭条件为保留原笔及错句，并列补签 U222 四项原判据和 U241 独立条件，对照上述六处发生位置，核定已授权范围及直接消费所需原证。初次比对返回原生 292，UTC 2026-12-27T05:37:31.488Z，原生行 SHA 567714a64550。精确复开返回 299，首退写成返回 306，原生行 SHA 69a7ddd33924。

**R241-02 签 OPEN。** 上海 2026-12-27T13:47:22.852370+08:00，首退原件短 SHA aabd5f005ee0。C311.L447 要求把旧门的对象、授权、待补证据、阻断和重开条件与本门直接对照，给逐项理由。D241 的 78 条 DISTINCT 均保存了原比较值。其 overlap 全同，difference 去掉原文件名后也全同。对同一旧批里的不同技术门，连文件名都相同。签词只说旧门约束它自己的对象和重开规则，然后重述新门的通用条件。

U174-01 的 unknown 是实际活动头、编译器常量选支、诊断、产物符号与链接，U174-02 的 unknown 是 RTC 实际采样、模式、日历字段、越域或副作用输入。前者重开须固定工具链与产物，后者须设备或调用场景原证。两项在 COMPARE241、FIRST241 与 D241 的 difference 逐字相同。两门均与 0x0004 选中记录不同，但原签没有用这两种具体证据分别说明差异。

| 原门 | 初发原根 | 原值 SHA | 比较原文与后签窗（行 SHA） |
| --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174.L51-67 | 8f7f3b7c4389 | COMPARE241.L153 011d6b7648c4，FIRST241.L6057 011d6b7648c4，D241.L792 0570052b8942 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174.L68-82 | dd82110248ee | COMPARE241.L282 011d6b7648c4，FIRST241.L6186 011d6b7648c4，D241.L793 3458ade6a28d |

判闭条件为按下方门表的 78 项 DISTINCT 逐笔补签，一个限定 ID 对应实际消费的旧键、原值和具体差异。相同的新门要求可共用一处。三份原签的 ID、次序、类型、值和分类须保留，后续独审对每笔原物核验再判。12 项 RELATED 不并入这一集合。78 项统计首次完整返回原生 416（UTC 2026-12-27T05:41:31.074Z，行 SHA f3954f637641），首退写成返回 624（UTC 2026-12-27T05:47:23.177Z，行 SHA 17e096c093ad）。

**D00-241 单独签 OPEN。** 上海 2026-12-27T13:53:39.967822+08:00，成员为 R241-01 和 R241-02。D241.L423、L426 保留作者冻结时的空候选及待审状态。D00-239 由 I239.L755 原签 OPEN，I240.L80、L777 后签 CLOSED。D00-240 由 I240.L777 签 EMPTY。集合不另占限定 ID。

## 发表原件、权限和 G00 至 G04

X18 原处 Owner 轮 01a2b5da-6da0-7641-858a-1e63906db850，原生 1395（2026-12-27T04:55:20.772Z，行 SHA 1e0676f17c02），给出 241–250 十批。签前所读该轮以后的 Owner 后决为空。实际主持与发表为 MYOS2-A-X18，作者 MYOS2-LEAD-002-CODEX-EXEC-101，UUID 01a2b5dd-f094-7cb2-a7c6-f4b6d058f47d，可见 gpt-6.2-sol / max，UNATTESTED。我以本报告所署独审身份复核作者停笔后的固定提交。

原件路径统一以 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/ 为根。本表五数为字节数/LF/CR/TAB/SHA-256 短12。署时为上海时间。

| 件 | 固定文件名 | Git Blob | 五数 | 作者签时 | 签末物理行 |
| --- | --- | --- | --- | --- | --- |
| M241 | MANIFEST.md | bd06d5199693 | 123926/188/0/0/9c16bc669a86 | 2026-12-27T13:19:55.916155+08:00 | 188 |
| T241 | kernel-pcie-power-budget-records.md | d907b0d7f3cf | 135456/149/0/0/5c3be7653fe4 | 2026-12-27T13:18:19.608690+08:00 | 149 |
| A241 | facts-and-boundaries.yaml | 8e2f17e67a05 | 97095/244/0/0/99549a0f8142 | 2026-12-27T13:06:37.506823+08:00 | 244 |
| B241 | kernel-pcie-power-budget-records-paths.dot | 470e627d9c32 | 127451/264/0/0/e704e6aa89c1 | 2026-12-27T13:06:41.195756+08:00 | 264 |
| D241 | deferred-findings.yaml | 797d9ad2d5f1 | 1254175/959/0/0/ed67d0c7e51f | 2026-12-27T13:16:42.918049+08:00 | 959 |
| E241 | evidence.md | 6c26141e9214 | 178779/278/0/35/7442a3ce3c1a | 2026-12-27T13:18:32.169541+08:00 | 278 |

G00 实际查到 PR16 issue/inline/review 为 78/0/1，PR17 为 483/0/30，223 条固定评论、正 822、负 2591。G04 的 PR17 issue 页序为 100/100/100/100/84/0，另两类分别 0 和 30/0，PR16 三类为 78/0、0 和 1/0。两种发表后取回均有 224 条定评、正 823、负 2590。本人逐页核至空页，按 id/body/created_at/updated_at 对照，复核了两 PR 正文的 UTF-16 长度与指纹、旧评论不变、发布标记唯一。

固定 refs/remotes/origin/time、master、agent/MYOS2-LEAD-002、claude/dazzling-cori-q0dnyt 的提交依次为 a039d9803ade、265f8a5a04cd、286e07656387、3dbc6507b24f。执行唯一父 d061f4e639bd。旧 2770 个非树条目的路径、模式、类型、对象均相同，增加本表六件至 2776。六件共 1916882 字节。作者原稿、执行 Git Blob、主线及作者两组实际 active/fixed Contents 与 API Blob（含原始内容回退）逐字节相同。作者 G04 原件 ff4ed32a5aeb，停笔 12e28967aa2e。[发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8112821503)

| 实际步骤 | 上海时间 | 该步 SHA（如有） |
| --- | --- | --- |
| G00 | 2026-12-27T13:03:26+08:00 | — |
| A | 2026-12-27T13:06:37.506823+08:00 | 99549a0f8142 |
| B | 2026-12-27T13:06:41.195756+08:00 | e704e6aa89c1 |
| A/B 回读 | 2026-12-27T13:06:44.244566+08:00 | 8fb436c5c751 |
| 90 门比较 | 2026-12-27T13:08:38.030849+08:00 | f68734be332c |
| 首登 | 2026-12-27T13:09:41.582692+08:00 | 5f18bb03f56b |
| D | 2026-12-27T13:16:42.918049+08:00 | ed67d0c7e51f |
| T | 2026-12-27T13:18:19.608690+08:00 | 5c3be7653fe4 |
| E | 2026-12-27T13:18:32.169541+08:00 | 7442a3ce3c1a |
| M | 2026-12-27T13:19:55.916155+08:00 | 9c16bc669a86 |
| 发表回读 | 2026-12-27T13:26:48+08:00 | — |
| 作者 G04 | 2026-12-27T13:28:01+08:00 | — |
| 作者停笔 | 2026-12-27T13:29:35.719023+08:00 | — |

作者在 28 项、末段确认和已发表三件实读完毕后本人首次 G00，原生 246。两图初签全部字节未含新门号。另次取回两图原签、两组 156 格和摘要，实际比较 90 门后才登记 FIRST241。M 所列 G04 是成品签时的待办，发表后作者本人 G04 原生 652 及停笔回执已核同。

## 十二案、十三条实际边及五份后签

我从 C311.L115–126 取 H/S/K/D/C，从 REG.L704、L711、L836–846 读宏。A 按掩码和移位，B 从同表按整除与余数分解，再按位权加回。相对布局给出 S 在 0x184、D 在 0x188、C 在 0x18c，右端 0x190。类型分别为 u8/u32/u32，K 是独立题给来源标签。六字段按位 0/8/10/13/15/18、宽 8/2/3/2/3/3 提取，E10 取 C 的位 0，E11 合回低 21 位。E12 要求 selected、K、D 同时有值才比较，E13 要求 same 为真并取得 selected、low21 和 budget。

| 案 | H/S/K/D/C（十六进制） | id/匹配/选择 | base/scale/sub/state/kind/rail | 低21位/预算/同索引 | 输出记录 | 格/有/缺/事件 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | —/—/—/—/— | —/—/— | —/—/—/—/—/— | —/—/— | — | 13/0/13/0 |
| V02 | 0x10003/0x2/0x2/0xffffffff/0x1 | 3/假/— | —/—/—/—/—/— | —/—/— | — | 13/2/11/2 |
| V03 | 0x10004/—/—/—/— | 4/真/— | —/—/—/—/—/— | —/—/— | — | 13/2/11/2 |
| V04 | 0x10004/0x0/0x0/0x0/0x0 | 4/真/0 | 0/0/0/0/0/0 | 0/假/真 | (0, 0, 假) | 13/13/0/13 |
| V05 | 0x10004/0x3/0x3/0x1fffff/0xffffffff | 4/真/3 | 255/3/7/3/7/7 | 2097151/真/真 | (3, 2097151, 真) | 13/13/0/13 |
| V06 | 0x20020004/0x3/0x3/0xffe00000/0x10 | 4/真/3 | 0/0/0/0/0/0 | 0/假/真 | (3, 0, 假) | 13/13/0/13 |
| V07 | 0x10004/0x2/0x3/0x12345/0x1 | 4/真/2 | 69/3/0/1/2/0 | 74565/真/假 | — | 13/12/1/12 |
| V08 | 0x10004/—/0x7/0x1854c2/0x1 | 4/真/— | 194/0/5/2/0/6 | 1594562/真/— | — | 13/10/3/10 |
| V09 | 0x10004/0x7/—/0x1854c2/0x1 | 4/真/7 | 194/0/5/2/0/6 | 1594562/真/— | — | 13/11/2/11 |
| V10 | 0x10004/0x7/0x7/—/0x1 | 4/真/7 | —/—/—/—/—/— | —/真/— | — | 13/4/9/4 |
| V11 | 0x10004/0x7/0x7/0x1854c2/— | 4/真/7 | 194/0/5/2/0/6 | 1594562/—/真 | — | 13/11/2/11 |
| V12 | 0x70020004/0x7/0x7/0xc4f854c2/0x1 | 4/真/7 | 194/0/5/2/0/6 | 1594562/真/真 | (7, 1594562, 真) | 13/13/0/13 |

V02 的假能力结果仍计一次，E03–E10 在头处停止。V04、V06 的零字段及假预算照常成组。V07 的 E12 输出假，E13 留空。V08/V09 各缺一种选择来源，V10 的 C 位可得，V11 的 D 及同索引可得。V12 的高十一位不进入低 21 位，条目为 (7,1594562,真)。

| 边 | A 有序候选 → 输出 | B 真实箭头与行 | B 有序操作数 | 类型 | 每图全量四数 | 每图样本四数 |
| --- | --- | --- | --- | --- | --- | --- |
| E01 | H → id | ext_header → cap_number · B241.L81 | ext_header | u16 | 12/11/1/11 | 3/3/0/3 |
| E02 | id → is_power | cap_number → is_budget_cap · B241.L95 | cap_number | bool | 12/11/1/11 | 3/3/0/3 |
| E03 | is_power,S → selected | is_budget_cap → record_index · B241.L109 | is_budget_cap,selector_byte | u8 | 12/8/4/8 | 3/2/1/2 |
| E04 | is_power,D → base | is_budget_cap → magnitude_field · B241.L123 | is_budget_cap,reading_word | u8 | 12/8/4/8 | 3/2/1/2 |
| E05 | is_power,D → scale | is_budget_cap → scale_field · B241.L137 | is_budget_cap,reading_word | u2 | 12/8/4/8 | 3/2/1/2 |
| E06 | is_power,D → sub | is_budget_cap → substate_field · B241.L151 | is_budget_cap,reading_word | u3 | 12/8/4/8 | 3/2/1/2 |
| E07 | is_power,D → state | is_budget_cap → state_field · B241.L165 | is_budget_cap,reading_word | u2 | 12/8/4/8 | 3/2/1/2 |
| E08 | is_power,D → kind | is_budget_cap → kind_field · B241.L179 | is_budget_cap,reading_word | u3 | 12/8/4/8 | 3/2/1/2 |
| E09 | is_power,D → rail | is_budget_cap → rail_field · B241.L193 | is_budget_cap,reading_word | u3 | 12/8/4/8 | 3/2/1/2 |
| E10 | is_power,C → budget | is_budget_cap → system_flag · B241.L207 | is_budget_cap,limits_word | bool | 12/8/4/8 | 3/2/1/2 |
| E11 | base,scale,sub,state,kind,rail → low21 | magnitude_field → packed_fields · B241.L221 | magnitude_field,scale_field,substate_field,state_field,kind_field,rail_field | u21 | 12/8/4/8 | 3/2/1/2 |
| E12 | selected,K,D → same | record_index → index_agrees · B241.L235 | record_index,origin_tag,reading_word | bool | 12/6/6/6 | 3/2/1/2 |
| E13 | selected,low21,budget,same → entry | record_index → budget_record · B241.L249 | record_index,packed_fields,system_flag,index_agrees | tuple | 12/4/8/4 | 3/1/2/1 |

A241.L75–243 的 156 个结构值和 B241.L81–262 上 13 条真实箭头的 156 个独立 case 属性，按有序候选坐标、类型和值、守卫短路路径、停止点、实际消费、输出坐标及类型、缺席项、原因、事件数共核 312 格。四数为格/有/缺/事件。两图各全量 156/104/52/104，V02/V07/V12 各图分别 13/2/11/2、13/12/1/12、13/13/0/13。

| 消费件 | A 原签/样本索引/端点值 SHA | B 原签/样本索引/端点值 SHA | 实复开 |
| --- | --- | --- | --- |
| FIRST | A241.L244，A241.L59，8427833e94d0 | B241.L264，B241.L59，9cebf4e11037 | 78 |
| D | A241.L244，A241.L59，8427833e94d0 | B241.L264，B241.L59，9cebf4e11037 | 78 |
| T | A241.L244，A241.L59，8427833e94d0 | B241.L264，B241.L59，9cebf4e11037 | 78 |
| E | A241.L244，A241.L59，8427833e94d0 | B241.L264，B241.L59，9cebf4e11037 | 78 |
| M | A241.L244，A241.L59，8427833e94d0 | B241.L264，B241.L59，9cebf4e11037 | 78 |

五件各回到两图原件、签时、实边和固定三案，逐个检查每格的定义或箭头、原行、类型、值及状态。全量与分案/分边/样本四数组分别由真实产出计数重建，T 所列十二案原始输入、所有输出和 D/T/E/M 的两组最终汇总全部相合。

## 定义、引文及分支

在 time a039d9803ade、直接 master 265f8a5a04cd、历史 master e8e60cd19540 的 mykernel 全树分别检索十三个完整词。各有十三条，仅出现于 mykernel/include/uapi/asm-generic/pci_regs.h 的具名定义。三版 REG 同 Blob c94ea649681d，五数 61841/1136/0/2973/2b63a298f700。旧主线 66a504e80238 的 246 份现存合同内，Q02–Q13 十二个专名完整词命中零。

| 槽 | 宏 | 源窗与含尾 SHA | T 同号实用窗 | T 值/物理 SHA | E 标签/逐字行 | 用途、相关边 |
| --- | --- | --- | --- | --- | --- | --- |
| Q01 | PCI_EXT_CAP_ID | REG.L704 · efa5b88867b2 | T241.L50 | 4b821f2a448b / db7294d21859 | E241.L122 / E241.L125 | 数值路径 E01 |
| Q02 | PCI_EXT_CAP_ID_PWR | REG.L711 · be93b6794e61 | T241.L51 | 81f71aeef16f / dd2b694697dd | E241.L134 / E241.L137 | 数值路径 E02 |
| Q03 | PCI_PWR_DSR | REG.L836 · a396d8f9990b | T241.L52 | 41095ede24b4 / 483767aa8d08 | E241.L146 / E241.L149 | 题设坐标 E03 |
| Q04 | PCI_PWR_DATA | REG.L837 · 841e4245123b | T241.L53 | 039e64e49d9d / 6db819115b71 | E241.L158 / E241.L161 | 题设坐标 E04,E05,E06,E07,E08,E09 |
| Q05 | PCI_PWR_DATA_BASE | REG.L838 · a17c2b238172 | T241.L54 | e7a2fc436dcd / 99ac17113da9 | E241.L170 / E241.L173 | 数值路径 E04,E11 |
| Q06 | PCI_PWR_DATA_SCALE | REG.L839 · 988e2545bded | T241.L55 | 7d89a20eebc2 / 0a7d31591e53 | E241.L182 / E241.L185 | 数值路径 E05,E11 |
| Q07 | PCI_PWR_DATA_PM_SUB | REG.L840 · f0db9aca6f9a | T241.L56 | 6b4979c0c9a3 / a0251e3979a1 | E241.L194 / E241.L197 | 数值路径 E06,E11 |
| Q08 | PCI_PWR_DATA_PM_STATE | REG.L841 · f0e25ca4d5bb | T241.L57 | 3d310dc700d6 / d5adf6acb935 | E241.L206 / E241.L209 | 数值路径 E07,E11 |
| Q09 | PCI_PWR_DATA_TYPE | REG.L842 · edfa4a07a625 | T241.L58 | eac6e29cfd9a / bae1e6fc6f3c | E241.L218 / E241.L221 | 数值路径 E08,E11 |
| Q10 | PCI_PWR_DATA_RAIL | REG.L843 · 358fa34f4c90 | T241.L59 | 41954a9c834d / b9e5537bb4b2 | E241.L230 / E241.L233 | 数值路径 E09,E11 |
| Q11 | PCI_PWR_CAP | REG.L844 · 370dc64c48e8 | T241.L60 | 62478b91b1f0 / 83a09b1567cf | E241.L242 / E241.L245 | 题设坐标 E10 |
| Q12 | PCI_PWR_CAP_BUDGET | REG.L845 · fa94a05c1059 | T241.L61 | ce794e4c23a5 / 58698141a122 | E241.L254 / E241.L257 | 数值路径 E10 |
| Q13 | PCI_EXT_CAP_PWR_SIZEOF | REG.L846 · 91c42a79a49b | T241.L62 | 99821ba1afc4 / e587f32d2a31 | E241.L266 / E241.L269 | 题设坐标  |

逐槽核对完整宏原型、参数与表达式、正文命题、E 的逐字物理行（含 TAB/LF）、源链接、定义分类、T 已签原用途的键/值/原行摘要及末签、两图实际使用位置。Q03/Q04/Q11/Q13 用于相对布局，余九项为数值路径。P2 十三项逐条重开，P6 各件原标签 M/T/A/B/D/E 为 0/0/0/0/0/13，独审签 13/13/0。

| 启动或分支 | 当前原窗/含尾 SHA | 历史原窗/含尾 SHA | 出现次数（当前、历史、反向） |
| --- | --- | --- | --- |
| time/FLAGS | FLAGS.L41 · cbbe2a0a6613 | FLAGS_historical_master.L40 · c507a180ec1d | 1/1/0/0 |
| direct_master/FLAGS | FLAGS_direct_master.L41 · cbbe2a0a6613 | FLAGS_historical_master.L40 · c507a180ec1d | 1/1/0/0 |
| time/PANIC | PANIC.L79 · fbc05cdd7f27 | PANIC_historical_master.L79 · 274d8814828a | 1/1/0/0 |
| direct_master/PANIC | PANIC_direct_master.L79 · fbc05cdd7f27 | PANIC_historical_master.L79 · 274d8814828a | 1/1/0/0 |
| convention | CONV.L6 · 35a326e1d050 | — | 逐字首句 |
| P2 | PROTO.L22 · face5cd8d85d | — | 逐字首句 |
| retry | RETRY.L74 · 5b7332ae86e9 | — | 逐字首句 |

FLAGS.L1–85 最后一行无 LF。L57–70 是选项赋值上下文，L58 是实际赋值。time 和直接 master 的 FLAGS、PANIC 金丝雀各与历史 master 的不同分支配对，源码字节、分支身份、固定定义和配置文字分别核验。

## 原签、原门与历史消费

下列 67 份 D 初发逐件按 C311 的路径和版本回取 Git Blob，验证当时有的历史字段、头、签尾及原键次序。三类项目分别为 450、120、89。OD 表示合同列出的初发原文件。D241.L656–722 的具名字段索引对原件逐一核，L724–790 对原提交与注册窗。

| 初发件 | 位置合同 | 提交 | Blob | 物理文件 SHA | 原历史/头/尾字段 |
| --- | --- | --- | --- | --- | --- |
| OD174 | C311.L201 | b1399c949365 | c81b9a45724b | 398b6196d06c | 5/0/0 |
| OD175 | C311.L202 | 3221fd6694e9 | a66a6c581707 | 5ecce74e398f | 6/0/0 |
| OD176 | C311.L203 | bebc77514916 | 77c1375c5c4a | 28dcd06f772c | 6/0/0 |
| OD177 | C311.L204 | b96fa017a84c | 49c4f06742a6 | f79eb0bea32a | 6/0/0 |
| OD178 | C311.L205 | 44222d7c168a | c55110b0bba0 | e3422e41eb11 | 6/0/0 |
| OD179 | C311.L206 | 6ffe327fdab7 | 0366cee79d7c | 1aa7483a310e | 9/0/0 |
| OD180 | C311.L207 | 341c0ed276d6 | 441fb44a45b7 | f493b3e6e9e5 | 9/0/0 |
| OD181 | C311.L208 | f604678d9ef1 | 3dc3a8a1770b | aa103613d1de | 9/0/0 |
| OD182 | C311.L209 | 792c5000c8c5 | e4507e5d6c53 | cc9d65f15dd7 | 9/0/0 |
| OD183 | C311.L210 | e6afac9fce0a | e9a32ec83af6 | f90cf6343285 | 9/0/0 |
| OD184 | C311.L211 | 2c5f2b3a0c4c | 54639bb4ce70 | ecb6348da76a | 9/0/0 |
| OD185 | C311.L212 | 3e453ef865ee | b0868cf01fcd | ac18921c7d91 | 9/0/0 |
| OD186 | C311.L213 | a920ec4d1014 | 56094b21993c | f10fc78cfaee | 9/0/0 |
| OD187 | C311.L214 | c7ec472fb901 | 9e1ff679245e | ccc0bdf06a36 | 9/0/0 |
| OD188 | C311.L215 | 40460128d004 | a7234c53395b | 40c213b784e2 | 9/0/0 |
| OD189 | C311.L216 | e8a607809191 | cbf9e9cb4833 | 9a332a0f31e3 | 9/0/0 |
| OD190 | C311.L217 | 06c13a4e7176 | d96df92b3c61 | 4c0e6b702b99 | 9/0/0 |
| OD191 | C311.L218 | bca848e9ff22 | d4d815625f1d | e15fc8599a69 | 9/0/0 |
| OD192 | C311.L219 | 5d728b2a17cd | 58841c9fb573 | b01ced01cebc | 9/0/0 |
| OD193 | C311.L220 | 6d5a42f56122 | f88a0a4333ba | 63c4238d7a8d | 9/0/0 |
| OD194 | C311.L221 | 1c334a46913b | f7244bcd63b3 | e1bf4828b866 | 9/0/0 |
| OD195 | C311.L222 | 5609a30d6b6b | cf9118a9a75f | 920039973601 | 9/0/0 |
| OD196 | C311.L223 | c1f4a50dcee0 | 6a73a3eb70f8 | b2bebf2b1a83 | 9/0/0 |
| OD197 | C311.L224 | cc6afad68774 | 76c29ce79ada | 0a54c8e9ff91 | 9/0/0 |
| OD198 | C311.L225 | b726e21576be | 2e987252e037 | fea5f53d413e | 9/0/0 |
| OD199 | C311.L226 | e0e958f2f59d | 7ec8b1f35322 | 638b82133d74 | 9/0/0 |
| OD200 | C311.L227 | 1e3cea1b4afd | beebd5fe6c80 | 6668aecdfb02 | 9/0/0 |
| OD201 | C311.L228 | 98129d5da5ed | 3275c3664b30 | 54578677248f | 9/0/0 |
| OD202 | C311.L229 | 477102a8ac40 | 92c677039d6b | 2c80d3477f0d | 9/0/0 |
| OD203 | C311.L230 | a057d8d960e4 | c5be26050255 | 24636fd04f4a | 9/0/0 |
| OD204 | C311.L231 | 37f4f7283f87 | 0c80e8b70623 | 0ac02c128bf1 | 9/0/0 |
| OD205 | C311.L232 | 8a36a195b4bd | 5c86e7df9055 | 617f39ab4f3c | 9/0/0 |
| OD206 | C311.L233 | f0a53e9be8cc | 82d096df3a93 | 18777c307309 | 9/0/0 |
| OD207 | C311.L234 | b95a7b943914 | 52d13a9cc2a1 | 1e38ed4e0226 | 9/0/0 |
| OD208 | C311.L235 | 00c3e397cfe8 | b57b7087955b | dda1739f0f24 | 9/0/0 |
| OD209 | C311.L236 | c1aa06f3db5c | 688599f4a9fc | 8272de7c57d6 | 9/0/0 |
| OD210 | C311.L237 | 70ec23a6e021 | e92eca9bbbae | 88d0507a6ab3 | 9/0/0 |
| OD211 | C311.L238 | 65bdd0f9361d | d9c39d4bd39f | 7614e8786fd1 | 9/0/0 |
| OD212 | C311.L239 | 3c125777367a | 929aa725b8da | 94b0e5417ead | 9/0/0 |
| OD213 | C311.L240 | ec37b2660cd3 | 9353dd80a875 | f3fd0791c6dc | 9/0/0 |
| OD214 | C311.L241 | ab5082b86f47 | 44c196272970 | 11a17f1313d4 | 9/0/0 |
| D215 | C311.L242 | db74f81d30f9 | a7db623e07f0 | 57a495c5ff25 | 9/0/0 |
| D216 | C311.L243 | d4b4805b5cd6 | cbb2c3667c7d | 72272935a77f | 9/0/0 |
| D217 | C311.L244 | aac6ed240413 | 522770f17858 | c3314f23ade2 | 10/0/0 |
| D218 | C311.L245 | de0a3519c60a | 34dcb3a025d1 | 97c844b52a87 | 10/0/0 |
| D219 | C311.L246 | 10f03c00a907 | 299336a5d1dc | 5a34a8435425 | 9/0/0 |
| D220 | C311.L247 | b66fb134d84a | 43586e51f037 | 94222f59b7f4 | 9/0/0 |
| D221 | C311.L248 | 9810123f7254 | 1e92fd7efea2 | d35909090da6 | 10/0/0 |
| D222 | C311.L249 | bff88e261b48 | 6162a2c185ce | 0bf61f3694bb | 10/0/0 |
| D223 | C311.L250 | f87b6085b1a0 | 62bc7bbd29f8 | 2ccea048c790 | 10/0/0 |
| D224 | C311.L251 | 1031eea0aeac | 03eb91bfa6d5 | 1610699ef7b1 | 1/0/0 |
| D225 | C311.L252 | edd14796a535 | 44f958b07364 | b84050d1fb73 | 2/0/0 |
| D226 | C311.L253 | 24f58445072b | bd9fe22ce6c9 | 49286b5fe879 | 2/0/0 |
| D227 | C311.L254 | 4e2486c25b41 | aea4ec745128 | c9e509f884dc | 2/0/0 |
| D228 | C311.L255 | 653a77340578 | 3dd9c3427c38 | f63fa756cd49 | 2/0/0 |
| D229 | C311.L256 | bbab61ed8fc5 | fd3b4d568a2e | 5da6ab1ea563 | 2/10/7 |
| D230 | C311.L257 | a17d072bca0f | 459cf9b5ac2b | 46d728d0b888 | 0/10/7 |
| D231 | C311.L258 | 93e971b89b89 | 9fb8afaa2820 | 8d2acea289e4 | 0/10/7 |
| D232 | C311.L259 | 96d61c257a5b | 850cb82bdc8b | 239a9e9833bb | 0/10/7 |
| D233 | C311.L260 | 1887885a9b4a | 907ed5d9a69c | 1cfc0387a14b | 0/10/7 |
| D234 | C311.L261 | 18df5fdb3297 | b7e19df11492 | e8a6b775ae1d | 0/10/7 |
| D235 | C311.L262 | 86f1323a969d | 6b8123553def | 3de898fd7ce3 | 0/10/7 |
| D236 | C311.L263 | 360b02f915bb | 4ec1186c6baf | 639257b28dd8 | 0/10/8 |
| D237 | C311.L264 | e355cab05900 | c0d0467dc143 | 59620916def3 | 0/10/8 |
| D238 | C311.L265 | 4d0667cc35aa | e52b0c25856c | 0efae57de1e3 | 0/10/8 |
| D239 | C311.L266 | 543c9318f48f | 89b0ab70df72 | d58db525a9a0 | 0/10/8 |
| D240 | C311.L267 | d061f4e639bd | 647877a061ad | 4b6ade1640fd | 0/10/8 |

90 门的原根按 C311.L273–362 逐一复开，保留 1188 个直属字段及顺序，其中字符串 777、映射 75、布尔 210、数组 96、整数 30。按各门原序重组 309 项比较值。表中根键和旧判据是当时原件，分类栏为作者的本次分组。本人核同 90 项旧门均不能单独证明 0x0004 的同一选择记录、三个实际槽及直接预算消费者。标星的 78 项结论依据均须按 R241-02 补签。

| 限定 ID | 初发原窗·根键 | 根 SHA/直属项 | 有序比较键 | 比较值 SHA | 作者分类 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174.L51-67 · /evidence_boundaries/0 | 8f7f3b7c4389 / 10 | premises,unknown,reopen_when | cf7922489e40 | DISTINCT* |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174.L68-82 · /evidence_boundaries/1 | dd82110248ee / 10 | premises,unknown,reopen_when | 49dca2753430 | DISTINCT* |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175.L527-546 · /evidence_boundaries/0 | f61fb0ce4690 / 11 | premises,unknown,reopen_when | 82a9d6f1c1cc | DISTINCT* |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175.L547-562 · /evidence_boundaries/1 | 47066cde47cb / 10 | premises,unknown,reopen_when | 361db8df654a | DISTINCT* |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176.L474-493 · /evidence_boundaries/0 | 54a253f60c28 / 10 | premises,unknown,reopen_when | a10748a97d09 | DISTINCT* |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176.L494-508 · /evidence_boundaries/1 | 8df9cbf6797d / 10 | premises,unknown,reopen_when | 15abe3378996 | DISTINCT* |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177.L841-875 · /evidence_boundaries/0 | 8ca506a36211 / 11 | premises,unknown,reopen_when | bcb2619e1668 | DISTINCT* |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177.L876-898 · /evidence_boundaries/1 | 9171b2985fd6 / 11 | premises,unknown,reopen_when | 563ec0a865df | DISTINCT* |
| MyOS2:178:U178-01 | OD178.L472-506 · /evidence_boundaries/0 | 2bd643613bef / 12 | premises,unknown,reopen_when | 254daa79992d | DISTINCT* |
| MyOS2:178:U178-02 | OD178.L507-540 · /evidence_boundaries/1 | 116441e01f78 / 12 | premises,unknown,reopen_when | b6ecf1c36c8a | DISTINCT* |
| MyOS2:178:U178-03 | OD178.L541-569 · /evidence_boundaries/2 | e72d0750ef4d / 12 | premises,unknown,reopen_when | db23f2dcb6f6 | DISTINCT* |
| MyOS2:178:U178-04 | OD178.L570-602 · /evidence_boundaries/3 | bfa745a2b46e / 12 | premises,unknown,reopen_when | b6e7cd233cef | DISTINCT* |
| MyOS2:179:U179-01 | OD179.L733-773 · /current_evidence_boundaries/0 | 4a7a30f5305e / 11 | premises,unknown,reopen_when | 4ad06bd2b3dc | DISTINCT* |
| MyOS2:179:U179-02 | OD179.L774-814 · /current_evidence_boundaries/1 | 39b9bd87383a / 11 | premises,unknown,reopen_when | 59a054fd00ad | DISTINCT* |
| MyOS2:180:U180-01 | OD180.L507-545 · /new_technical_items/0 | 995ce3ec923b / 11 | premises,unknown,reopen_when | b00568eb5292 | DISTINCT* |
| MyOS2:180:U180-02 | OD180.L546-568 · /new_technical_items/1 | e924ed2b54f8 / 11 | premises,unknown,reopen_when | 9e0f45b6728d | DISTINCT* |
| MyOS2:181:U181-01 | OD181.L799-853 · /new_technical_gaps/0 | 9c8e65a25001 / 12 | premises,unknown,reopen_when | cee6ea44bf03 | DISTINCT* |
| MyOS2:181:U181-02 | OD181.L854-904 · /new_technical_gaps/1 | c7e1dbd6eae1 / 11 | premises,unknown,reopen_when | 1329ca53123e | DISTINCT* |
| MyOS2:182:U182-01 | OD182.L777-793 · /new_technical_gaps/0 | f9f47b6a7550 / 11 | premises,unknown,reopen_when | b54af85ee40f | RELATED |
| MyOS2:182:U182-02 | OD182.L794-809 · /new_technical_gaps/1 | 3d3788020dbc / 11 | premises,unknown,reopen_when | 405d498ee7ec | RELATED |
| MyOS2:183:U183-01 | OD183.L736-754 · /new_technical_gaps/0 | 0afb35d5afb4 / 11 | premises,unknown,reopen_when | db922f2d87ef | DISTINCT* |
| MyOS2:183:U183-02 | OD183.L755-770 · /new_technical_gaps/1 | ca4b72d80ce2 / 11 | premises,unknown,reopen_when | 04ea4ad30613 | DISTINCT* |
| MyOS2:184:U184-01 | OD184.L1088-1098 · /new_technical_gaps/0 | 8606b5863a0a / 11 | premises,unknown,reopen_when | 48b94757745c | DISTINCT* |
| MyOS2:184:U184-02 | OD184.L1099-1109 · /new_technical_gaps/1 | 722b5a6623c7 / 11 | premises,unknown,reopen_when | 7474e168a668 | DISTINCT* |
| MyOS2:184:U184-03 | OD184.L1110-1120 · /new_technical_gaps/2 | f149f8e51306 / 11 | premises,unknown,reopen_when | 0d912359210a | DISTINCT* |
| MyOS2:185:U185-01 | OD185.L1869-1892 · /new_technical_gaps/0 | bb24931b2e8d / 11 | premises,unknown,reopen_when | 5e1e50f3ed74 | DISTINCT* |
| MyOS2:185:U185-02 | OD185.L1893-1908 · /new_technical_gaps/1 | 1d3bf9bb6518 / 11 | premises,unknown,reopen_when | d2dd991bd0cb | DISTINCT* |
| MyOS2:186:U186-01 | OD186.L3733-3748 · /new_technical_gaps/0 | 59eb2c2532dc / 11 | premises,unknown,reopen_when | 0053ca0e6c00 | DISTINCT* |
| MyOS2:186:U186-02 | OD186.L3749-3764 · /new_technical_gaps/1 | e186bf0abdf6 / 11 | premises,unknown,reopen_when | 73bc4cb2ba04 | DISTINCT* |
| MyOS2:186:U186-03 | OD186.L3765-3781 · /new_technical_gaps/2 | 4616ba43d896 / 11 | premises,unknown,reopen_when | e06e3f3de1ea | DISTINCT* |
| MyOS2:187:U187-01 | OD187.L908-923 · /new_technical_gaps/0 | b663144fe8c9 / 11 | premises,unknown,reopen_when | 79c1fccf6460 | DISTINCT* |
| MyOS2:187:U187-02 | OD187.L924-939 · /new_technical_gaps/1 | 35096968716b / 11 | premises,unknown,reopen_when | 269f2002ec97 | DISTINCT* |
| MyOS2:188:U188-01 | OD188.L930-940 · /new_technical_gaps/0 | 38f414ec9979 / 11 | premises,unknown,reopen_when | beb04f773a93 | DISTINCT* |
| MyOS2:188:U188-02 | OD188.L941-951 · /new_technical_gaps/1 | d2ef394cb780 / 11 | premises,unknown,reopen_when | d544de1b1960 | DISTINCT* |
| MyOS2:189:U189-01 | OD189.L2126-2160 · /new_technical_gaps/0 | 637a16f5c419 / 11 | premises,unknown,reopen_when | 8cd0470e2fd6 | DISTINCT* |
| MyOS2:189:U189-02 | OD189.L2161-2189 · /new_technical_gaps/1 | 5f438cc55ea1 / 11 | premises,unknown,reopen_when | 0e1d37a90c7c | DISTINCT* |
| MyOS2:190:U190-01 | OD190.L913-928 · /new_technical_gaps/0 | b8d34f9f2787 / 11 | premises,unknown,reopen_when | ade7083e58ff | DISTINCT* |
| MyOS2:190:U190-02 | OD190.L929-943 · /new_technical_gaps/1 | 140f472a0385 / 11 | premises,unknown,reopen_when | b3da7ac81861 | DISTINCT* |
| MyOS2:191:U191-01 | OD191.L1920-1936 · /new_technical_gaps/0 | bb9c87e3c93e / 11 | premises,unknown,reopen_when | 990949ff05a8 | DISTINCT* |
| MyOS2:191:U191-02 | OD191.L1937-1951 · /new_technical_gaps/1 | 5e438a401f48 / 11 | premises,unknown,reopen_when | 4d59c6694690 | DISTINCT* |
| MyOS2:192:U192-01 | OD192.L3353-3399 · /new_technical_gaps/0 | 27fa5756e9f5 / 11 | premises,unknown,reopen_when | 50b5aea311d3 | DISTINCT* |
| MyOS2:192:U192-02 | OD192.L3400-3434 · /new_technical_gaps/1 | a6d53dc8e1b7 / 11 | premises,unknown,reopen_when | 9f4edb8d4772 | DISTINCT* |
| MyOS2:193:U193-01 | OD193.L266 · /new_technical_gaps/0 | 7706402024c7 / 11 | premises,unknown,reopen_when | 15226999491d | DISTINCT* |
| MyOS2:194:U194-01 | OD194.L315 · /new_technical_gaps/0 | 490b3f3690c5 / 11 | premises,unknown,reopen_when | 41fbfb4526e8 | DISTINCT* |
| MyOS2:195:U195-01 | OD195.L233 · /new_technical_gaps/0 | a0cc8aa31ed4 / 11 | premises,unknown,reopen_when | 4136fdd2ad58 | DISTINCT* |
| MyOS2:196:U196-01 | OD196.L175 · /new_technical_gaps/0 | aedf8ebdd52e / 11 | premises,unknown,reopen_when | 61842f861e7b | DISTINCT* |
| MyOS2:197:U197-01 | OD197.L252 · /new_technical_gaps/0 | e8ee4ff11fdf / 12 | premises,unknown,reopen_when | 5eb40968777c | DISTINCT* |
| MyOS2:198:U198-01 | OD198.L418 · /new_technical_gaps/0 | 2513944c48ee / 14 | premises,premises_source,unknown,reopen_when,reopen_source | a510f76d6145 | DISTINCT* |
| MyOS2:199:U199-01 | OD199.L170 · /new_technical_gaps/0 | 343279a3e580 / 13 | source_scope,premises,unknown,reopen_source,reopen_when | 0d99f73f9bc6 | DISTINCT* |
| MyOS2:200:U200-01 | OD200.L166 · /new_technical_gaps/0 | 8b256f7bd3bd / 9 | source_scope,reopen_when | 8500198d5ac8 | DISTINCT* |
| MyOS2:201:U201-01 | OD201.L174 · /new_technical_gaps/0 | 14e2fa89b303 / 10 | reopen_when | 7faf0e0ee523 | DISTINCT* |
| MyOS2:202:U202-01 | OD202.L148 · /new_technical_gaps/0 | 29f61b4e34aa / 9 | evidence_needed,reopen_when | bdd1d76a9eec | DISTINCT* |
| MyOS2:203:U203-01 | OD203.L152 · /new_technical_gaps/0 | 0bbd90029865 / 11 | authorization_needed,evidence_needed,reopen_when | 52c1c42432f5 | DISTINCT* |
| MyOS2:204:U204-01 | OD204.L158 · /new_technical_gaps/0 | 1a4c5948d3ad / 12 | authorization_needed,evidence_needed,reopen_when,scope_origin | 473146e9c7c7 | DISTINCT* |
| MyOS2:205:U205-01 | OD205.L167 · /new_technical_gaps/0 | 61720fa0d28d / 12 | authorization_needed,evidence_needed,reopen_when,retain_U204_independent_condition | 3f067dba754b | DISTINCT* |
| MyOS2:206:U206-01 | OD206.L683 · /new_technical_gaps/0 | c32441ab899a / 12 | authorization_needed,evidence_needed,reopen_when | 21999103f8bf | DISTINCT* |
| MyOS2:207:U207-01 | OD207.L1209-1328 · /new_technical_gaps/0 | 6845e27c2a60 / 10 | authorization_needed,evidence_needed,reopen_when | 0bdf94f925cc | DISTINCT* |
| MyOS2:208:U208-01 | OD208.L5841 · /history_records/129 | d33f818b71f6 / 10 | reopen_when,authorization_needed,evidence_needed | 7e754c2b4863 | DISTINCT* |
| MyOS2:209:U209-01 | OD209.L1210 · /new_technical_gaps/0 | f1b39a7eff9f / 9 | reopen_when,evidence_needed | 24166972b5ba | DISTINCT* |
| MyOS2:210:U210-01 | OD210.L187 · /new_technical_gaps/0 | 004ea9dcd936 / 10 | authorization_needed,reopen_when,evidence_needed | c652d6239f15 | DISTINCT* |
| MyOS2:211:U211-01 | OD211.L201 · /new_technical_gap | 8c43b93fa768 / 10 | authorization_needed,reopen_when | 375bbe52e546 | DISTINCT* |
| MyOS2:212:U212-01 | OD212.L505 · /new_technical_gap | fa51fb59e969 / 11 | authorization_needed,reopen_when,evidence | 02d28afb7d30 | DISTINCT* |
| MyOS2:213:U213-01 | OD213.L1976 · /new_technical_gap | db310495dc9a / 10 | authorization_needed,reopen_when,evidence_needed | 3f3727599d1e | DISTINCT* |
| MyOS2:214:U214-01 | OD214.L3200 · /new_technical_gap/gates | 79308c4196e0 / 10 | authorization_needed,evidence_needed,reopen_when | 57d711389c17 | DISTINCT* |
| MyOS2:215:U215-01 | D215.L4917 · /new_technical_gap/gate | b66822d9a2f5 / 10 | authorization_needed,evidence_needed,reopen_when,scope | 5529b4245b9f | DISTINCT* |
| MyOS2:216:U216-01 | D216.L3735 · /new_technical_gap | 7b4d3df48b24 / 11 | scope,authorization_needed,evidence_needed,reopen_when | e60b242a2005 | DISTINCT* |
| MyOS2:217:U217-01 | D217.L117 · /new_technical_gap | 60fb208fa4f6 / 14 | scope,authorization_needed,evidence_needed,reopen_when | 062fb644965d | RELATED |
| MyOS2:218:U218-01 | D218.L461 · /new_technical_gap | a4b5f1e9db81 / 15 | scope,authorization_needed,evidence_needed,reopen_when | e2303b43be69 | DISTINCT* |
| MyOS2:219:U219-01 | D219.L469 · /new_technical_gap | 867cf2a232e8 / 15 | scope,authorization_needed,evidence_needed,reopen_when | 778b0c3ffffd | DISTINCT* |
| MyOS2:220:U220-01 | D220.L118 · /new_technical_gap | a315c367aeaf / 15 | scope,authorization_needed,evidence_needed,reopen_when | 2f5e85295b3e | DISTINCT* |
| MyOS2:221:U221-01 | D221.L302 · /new_technical_gap | 6f925db0a783 / 20 | scope,authorization_needed,evidence_needed,reopen_when | 3b844a5b3837 | DISTINCT* |
| MyOS2:222:U222-01 | D222.L367 · /new_technical_gap | a6084042f26a / 20 | scope,authorization_needed,evidence_needed,reopen_when | 68b91760ba01 | RELATED |
| MyOS2:223:U223-01 | D223.L395 · /new_technical_gap | 05a2b4941f9f / 22 | scope,authorization_needed,evidence_needed,reopen_when | 7e55dc6aa01c | DISTINCT* |
| MyOS2:224:U224-01 | D224.L416 · /new_technical_gap | 73074900d600 / 22 | scope,authorization_needed,evidence_needed,reopen_when | bedd5b37205a | DISTINCT* |
| MyOS2:225:U225-01 | D225.L40 · /new_technical_gap | 1084b4edd2c7 / 22 | scope,authorization_needed,evidence_needed,reopen_when | 463c70db21c0 | DISTINCT* |
| MyOS2:226:U226-01 | D226.L43 · /new_technical_gap | 211c5fea6056 / 22 | scope,authorization_needed,evidence_needed,reopen_when | f426bc690a8a | DISTINCT* |
| MyOS2:227:U227-01 | D227.L41 · /new_technical_gap | 9251654122be / 20 | scope,authorization_needed,evidence_needed,reopen_when | 5f3de4365db9 | DISTINCT* |
| MyOS2:228:U228-01 | D228.L43 · /new_technical_gap | 03c696df0804 / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 475c28f6758f | DISTINCT* |
| MyOS2:229:U229-01 | D229.L44 · /new_technical_gap | b09ec91bb14f / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | b01fe6133937 | DISTINCT* |
| MyOS2:230:U230-01 | D230.L43 · /new_technical_gap | 0055965cf4e1 / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | a03f2700b74d | DISTINCT* |
| MyOS2:231:U231-01 | D231.L44 · /new_technical_gap | 2e93a17c455e / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 2bef83087faa | DISTINCT* |
| MyOS2:232:U232-01 | D232.L39 · /new_technical_gap | b5d39ecf57b4 / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 1b32de33499a | RELATED |
| MyOS2:233:U233-01 | D233.L460-480 · /new_technical_gap | 940ec51ef5c9 / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 9dab37504946 | DISTINCT* |
| MyOS2:234:U234-01 | D234.L455-475 · /new_technical_gap | ec1c9aa3eefe / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | d5aa3d39bc93 | RELATED |
| MyOS2:235:U235-01 | D235.L465-485 · /new_technical_gap | 5d4196bf0a55 / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | bff8cb831d76 | RELATED |
| MyOS2:236:U236-01 | D236.L441-461 · /new_technical_gap | 14b06fb8400e / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 70f3c4cf5ea4 | RELATED |
| MyOS2:237:U237-01 | D237.L465-485 · /new_technical_gap | 174af5241ef6 / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 74ffe7c599f6 | RELATED |
| MyOS2:238:U238-01 | D238.L8252-8272 · /new_technical_gap | 342720843c7a / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 03c3855441d7 | RELATED |
| MyOS2:239:U239-01 | D239.L880-900 · /new_technical_gap | e2678aee322b / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | 717ed6f3fd1d | RELATED |
| MyOS2:240:U240-01 | D240.L950-970 · /new_technical_gap | f625cb2c471e / 20 | scope,authorization_needed,evidence_needed,reopen_when,related_prior_scope | ba4e732d3eef | RELATED |

邻近 12 门中，两项 182 分管实际构建分支与类分派。217 涵盖基本头和独立扩展长度 X 的同例选支、读数及返回码。222 另需显示表示和前缀字节。232 是总线路由两槽、回调及返回消费。234 是扩展头起点和 C/V/D1/D2 的原字及下一偏移、长度或标识用途。235 是链路速度宽度，236 是 BAR/ROM 槽与配对，237 是桥窗上下界，238 是传统 PMC/PMCSR，239 是传统设备能力/控制字的载荷与请求大小，240 是端口物理槽、灯和在位消费者。逐门登记的原条件仍有效。

U241 唯一实物授权原句在 C311.L445，比较、首次实施与单签分别在 L447、L449、L451，前序 Owner 原令在 L70。FIRST241（5f18bb03f56b）的首 20 项与 D241.L937–957 同序同型同值，值 SHA ad20b277c540。初登 2026-12-27T13:09:41.582692+08:00。本门要求 Owner 另授指定构建和同一次 PCI 功能观察，取得 0x0004 实际起点与头、一次选择事务的索引和记录归属、三槽偏移/宽度/存在性/原值，以及同次直接消费者对字段和预算位的原证。阻断实际设备推论为真，阻断题给源码模型为假。

第 216–240 批冻结与当批审后为两种历史时点。本席从相应 D 件取当时四数，再从当批签表重计并核签末原行。四数顺序为已闭文档/开放文档/技术待证/限定 ID 总数。

| 批 | 作者原冻 | 独审后 | 原签表 | 原末签 / SHA |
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
| 240 | 131/2/90/223 | 133/0/90/223 | I240.L553-775 | I240.L828 · 2e02777e5c66 |

223–240 原图加 224 补 223 两组。按 38 组原件逐项解码 4582 格、1314 个固定样本格，重取节点/方向、定义或真实箭头、属性、原值、取数、事件以及按案/边各四数。下表每行给出原窗、整窗 SHA、全图/样本四数与逐格原索引 SHA。

| 组 | 原窗 | 含尾 SHA | 全图 | 原样本 | 逐格索引 SHA |
| --- | --- | --- | --- | --- | --- |
| A/original_223 | A223.L48-126 | d86f97f6a5ad | 72/32/40/32 | 27/12/15/12 | bbea2b9f10f8 |
| A/original_224 | A224.L50-128 | 56d37c177e4b | 72/36/36/36 | 27/13/14/13 | a63ff3495ca9 |
| A/correction_224_of_223 | A224.L132-154 | fd360627b49d | 16/12/4/12 | 6/5/1/5 | f0dc215e2016 |
| A/original_225 | A225.L45-123 | 54d0b343006f | 72/30/42/30 | 27/11/16/11 | 8973a717d6e9 |
| A/original_226 | A226.L55-152 | 68fc91667d4b | 90/54/36/54 | 30/19/11/19 | 9d67b133693d |
| A/original_227 | A227.L61-187 | 062c80164c8b | 120/54/66/81 | 45/25/20/44 | 608e6f4b7d1b |
| A/original_228 | A228.L66-152 | f4ddb727ed82 | 80/61/19/61 | 30/23/7/23 | b3a7f7e614ed |
| A/original_229 | A229.L71-199 | 32b41c81618f | 120/95/25/125 | 36/29/7/39 | b56aa01b387a |
| A/original_230 | A230.L55-233 | 6cbc25edd492 | 168/74/94/81 | 42/19/23/22 | 2cbd9c71ec9a |
| A/original_231 | A231.L58-186 | 89f72fdff0e0 | 120/75/45/75 | 36/23/13/23 | 9d64c0311a77 |
| A/original_232 | A232.L53-211 | 2d9617a111a0 | 150/60/90/60 | 45/20/25/20 | 996744fec7e9 |
| A/original_233 | A233.L61-200 | 44b35ce14027 | 130/59/71/59 | 39/21/18/21 | d2c563fa381b |
| A/original_234 | A234.L53-201 | 9c2eeefbe462 | 140/66/74/66 | 42/28/14/28 | 06d2a6ac41c9 |
| A/original_235 | A235.L36-192 | a0cea498f4fd | 132/87/45/95 | 36/28/8/34 | 60e334a79a60 |
| A/original_236 | A236.L38-248 | 684905a21e5e | 182/99/83/99 | 42/20/22/20 | 931821fc32f7 |
| A/original_237 | A237.L38-248 | e6dab407c58f | 195/134/61/134 | 39/31/8/31 | 66456c022c14 |
| A/original_238 | A238.L143-298 | b25ffab2ad68 | 144/107/37/107 | 36/29/7/29 | d97cefad2f4a |
| A/original_239 | A239.L85-240 | 5fc7bbd57c03 | 144/96/48/96 | 36/25/11/25 | e84d08a38a1d |
| B/original_223 | B223.L57-145 | c9ff5a3e23fa | 72/32/40/32 | 27/12/15/12 | a960232b20e5 |
| B/original_224 | B224.L58-146 | 1e1c6911f992 | 72/36/36/36 | 27/13/14/13 | b43b1e8f92e5 |
| B/correction_224_of_223 | B224.L154-172 | cbf73d19b242 | 16/12/4/12 | 6/5/1/5 | 40dbabf67184 |
| B/original_225 | B225.L44-132 | 829ada72ed37 | 72/30/42/30 | 27/11/16/11 | 7639efbd8daa |
| B/original_226 | B226.L52-160 | fe2145bdf024 | 90/54/36/54 | 30/19/11/19 | 04a559c0213f |
| B/original_227 | B227.L52-186 | 1f4970f19188 | 120/54/66/81 | 45/25/20/44 | e31f4b511d1a |
| B/original_228 | B228.L52-141 | e6571adaf476 | 80/61/19/61 | 30/23/7/23 | 3509990404b8 |
| B/original_229 | B229.L65-207 | 4511a9d1409b | 120/95/25/125 | 36/29/7/39 | 877224138880 |
| B/original_230 | B230.L39-220 | 5797ef285347 | 168/74/94/81 | 42/19/23/22 | e359405e573f |
| B/original_231 | B231.L59-190 | d75858b36b36 | 120/75/45/75 | 36/23/13/23 | 924bbd2a0e89 |
| B/original_232 | B232.L38-202 | 1ec613787eeb | 150/60/90/60 | 45/20/25/20 | d4c891c94444 |
| B/original_233 | B233.L48-190 | d682e59eb4c8 | 130/59/71/59 | 39/21/18/21 | ef60ac8297b0 |
| B/original_234 | B234.L37-190 | 1c7ce2951aae | 140/66/74/66 | 42/28/14/28 | c7c19e3e373c |
| B/original_235 | B235.L37-180 | 096eaae466ee | 132/87/45/95 | 36/28/8/34 | dbd191aba641 |
| B/original_236 | B236.L40-235 | 6a2e40bed320 | 182/99/83/99 | 42/20/22/20 | df1525e43c80 |
| B/original_237 | B237.L41-261 | a85ad878ece5 | 195/134/61/134 | 39/31/8/31 | 5fc9e55dde76 |
| B/original_238 | B238.L145-312 | 45ff56daa108 | 144/107/37/107 | 36/29/7/29 | c7ed80324a31 |
| B/original_239 | B239.L102-269 | 7fba3bc17d60 | 144/96/48/96 | 36/25/11/25 | ad2969483476 |
| A/original_240 | A240.L85-240 | c5826a5bd4fe | 144/99/45/99 | 36/27/9/27 | 8f8f084ab6c9 |
| B/original_240 | B240.L102-269 | 6c85a0f13b0b | 144/99/45/99 | 36/27/9/27 | 9e0a18d7123b |

| 后签批 | 五位消费方的直接复开（格） | 逐批合计 |
| --- | --- | --- |
| 236 | FIRST236 84，D236 84，T236 84，E236 84，M236 84 | 420 |
| 237 | FIRST237 78，D237 78，T237 78，E237 78，M237 78 | 390 |
| 238 | FIRST238 72，D238 72，T238 72，E238 72，M238 72 | 360 |
| 239 | FIRST239 72，D239 72，T239 72，E239 72，M239 72 | 360 |
| 240 | FIRST240 72，D240 72，T240 72，E240 72，M240 72 | 360 |

236–240 五批共 1890 个后签消费样本，分别重返当期 A/B 实格、签名、指向和原始消费状态。R232-01 四组旧属性逐项 27/27/16/30。R233-01 的 1518 关联含 1484 原登及 28 个补窗内 34 关联。R234-01 的 5 个实签并排比较错行及正行，核原图、原稿、采纳三方。R237-01 的三版旧检索为 45 次、12 文件版本、42 已列、35 欠精窗、9 欠版本，16 条旧引文再对源。R237-02 原错指 C307.L320 空行，正确比较在 L321，D236.L441–461 为实门。

对 R239-01 保留 239 两图初签提前列号的原事实，重对 88 门初比、299 判据、首笔及冻结 20 项，I240 已闭。对 R239-02 回查 19 个旧槽原定义/引文、正文用途、旧 E 的缺项、具名补证、图来源及双方原签，I240 已闭。

| 保留的已闭项或集合 | 实际签窗 | 末签行 / SHA | 既有签词 |
| --- | --- | --- | --- |
| R237-01 | I238.L75，I238.L77，I238.L767 | I238.L823 · 6dc979ff04ef | CLOSED_IN_ORIGINAL_REVIEW |
| R237-02 | I238.L79，I238.L81，I238.L768 | I238.L823 · 6dc979ff04ef | CLOSED_IN_ORIGINAL_REVIEW |
| D00-237 | I238.L102 | I238.L823 · 6dc979ff04ef | CLOSED_IN_ORIGINAL_REVIEW |
| D00-238 | I238.L771 | I238.L823 · 6dc979ff04ef | EMPTY |
| R236-01 | I237.L87，I237.L759 | I237.L812 · 6489d207d4a3 | CLOSED_IN_ORIGINAL_REVIEW |
| D00-236 | I237.L89 | I237.L812 · 6489d207d4a3 | CLOSED_IN_ORIGINAL_REVIEW |
| D00-235 | I235.L683 | I235.L751 · a72b57bc9675 | EMPTY |
| R231-01 | I232.L704 | I232.L958 · 15873018067c | CLOSED_IN_ORIGINAL_REVIEW |
| R232-01 | I233.L836 | I233.L896 · 98229210bda6 | CLOSED_IN_ORIGINAL_REVIEW |
| R232-02 | I233.L837 | I233.L896 · 98229210bda6 | CLOSED_IN_ORIGINAL_REVIEW |
| D00-232 | I233.L417 | I233.L896 · 98229210bda6 | CLOSED_IN_ORIGINAL_REVIEW |
| R233-01 | I234.L727 | I234.L787 · c6b2a8f7bfc2 | CLOSED_IN_ORIGINAL_REVIEW |
| D00-233 | I234.L156 | I234.L787 · c6b2a8f7bfc2 | CLOSED_IN_ORIGINAL_REVIEW |
| R234-01 | I235.L101 | I235.L751 · a72b57bc9675 | CLOSED_IN_ORIGINAL_REVIEW |
| D00-234 | I235.L103 | I235.L751 · a72b57bc9675 | CLOSED_IN_ORIGINAL_REVIEW |
| D00-239 | I239.L755，I240.L80，I240.L777 | I240.L828 · 2e02777e5c66 | CLOSED |
| R239-01 | I240.L74，I240.L773 | I240.L828 · 2e02777e5c66 | CLOSED_IN_ORIGINAL_REVIEW |
| R239-02 | I240.L78，I240.L774 | I240.L828 · 2e02777e5c66 | CLOSED_IN_ORIGINAL_REVIEW |
| D00-240 | I240.L80，I240.L777 | I240.L828 · 2e02777e5c66 | EMPTY |

## 第 241 批独审六列逐笔原账

I240 内 L553–775 对应已发表 AD240 外 L637–859。223 行的原六列、限定 ID、行序及行尾与 D241.L432–654 复刻逐行相等。前 222 行还核 I239、AD239 和 D240 中的当时原签与冻结状态，第 223 行追到 FIRST240。I240 原件 100669 字节、828 行，嵌于 AD240 字节偏移 3777，末签 I240.L828 含尾 SHA 2e02777e5c66。下列每行是本席在本批的独立签词。

| 限定 ID | 本次独审签词 | 上一签词或来源 | 实核原签 | 本批证据 | 原行摘要或判据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | I240.L553 / AD240.L637 | D241.L432 | I240 六列原签 ff24811ed7aa |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | I240.L554 / AD240.L638 | D241.L433 | I240 六列原签 d54abf1acea8 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | I240.L555 / AD240.L639 | D241.L434 | I240 六列原签 9cc8b0cf475a |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | I240.L556 / AD240.L640 | D241.L435 | I240 六列原签 d1cf6291a320 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | I240.L557 / AD240.L641 | D241.L436 | I240 六列原签 386271b67954 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | I240.L558 / AD240.L642 | D241.L437 | I240 六列原签 e9d32f47ed65 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | I240.L559 / AD240.L643 | D241.L438 | I240 六列原签 ac89b1f5c0ac |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | I240.L560 / AD240.L644 | D241.L439 | I240 六列原签 47d2dd5bd518 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | I240.L561 / AD240.L645 | D241.L440 | I240 六列原签 55cef8478ec3 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | I240.L562 / AD240.L646 | D241.L441 | I240 六列原签 d91c5a59c1ba |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | I240.L563 / AD240.L647 | D241.L442 | I240 六列原签 247ce26e2b17 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | I240.L564 / AD240.L648 | D241.L443 | I240 六列原签 30710696773e |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | I240.L565 / AD240.L649 | D241.L444 | I240 六列原签 c5540005fd28 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | I240.L566 / AD240.L650 | D241.L445 | I240 六列原签 401796c4e847 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | I240.L567 / AD240.L651 | D241.L446 | I240 六列原签 ea7145c9e2a7 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | I240.L568 / AD240.L652 | D241.L447 | I240 六列原签 41f207eb8454 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | I240.L569 / AD240.L653 | D241.L448 | I240 六列原签 19d231948c98 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | I240.L570 / AD240.L654 | D241.L449 | I240 六列原签 90996b016540 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | I240.L571 / AD240.L655 | D241.L450 | I240 六列原签 a5c4110efe61 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | I240.L572 / AD240.L656 | D241.L451 | I240 六列原签 efe7bfc19147 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | I240.L573 / AD240.L657 | D241.L452 | I240 六列原签 c65279797a20 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | I240.L574 / AD240.L658 | D241.L453 | I240 六列原签 002dd64742fc |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | I240.L575 / AD240.L659 | D241.L454 | I240 六列原签 7854395e04e3 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | I240.L576 / AD240.L660 | D241.L455 | I240 六列原签 757024b0b144 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | I240.L577 / AD240.L661 | D241.L456 | I240 六列原签 f3b1f571c9d7 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | I240.L578 / AD240.L662 | D241.L457 | I240 六列原签 7320d78773e6 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | I240.L579 / AD240.L663 | D241.L458 | I240 六列原签 f1b35e988283 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | I240.L580 / AD240.L664 | D241.L459 | I240 六列原签 3805cef980dd |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | I240.L581 / AD240.L665 | D241.L460 | I240 六列原签 45eac17ca738 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | I240.L582 / AD240.L666 | D241.L461 | I240 六列原签 5083d3c3ddbe |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | I240.L583 / AD240.L667 | D241.L462 | I240 六列原签 f65b7d0633d1 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | I240.L584 / AD240.L668 | D241.L463 | I240 六列原签 1cbb42368f49 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | I240.L585 / AD240.L669 | D241.L464 | I240 六列原签 674bcdd9bfc2 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | I240.L586 / AD240.L670 | D241.L465 | I240 六列原签 060a966e77a1 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | I240.L587 / AD240.L671 | D241.L466 | I240 六列原签 833e00d145a6 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | I240.L588 / AD240.L672 | D241.L467 | I240 六列原签 ed7af0314a22 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | I240.L589 / AD240.L673 | D241.L468 | I240 六列原签 b1b81e12cbc6 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | I240.L590 / AD240.L674 | D241.L469 | I240 六列原签 459fccd3df97 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | I240.L591 / AD240.L675 | D241.L470 | I240 六列原签 0e1016d98a3b |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | I240.L592 / AD240.L676 | D241.L471 | I240 六列原签 0b70ac905db8 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | I240.L593 / AD240.L677 | D241.L472 | I240 六列原签 4fe583e54124 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | I240.L594 / AD240.L678 | D241.L473 | I240 六列原签 0be8d5d3f8b7 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | I240.L595 / AD240.L679 | D241.L474 | I240 六列原签 657dd3102995 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | I240.L596 / AD240.L680 | D241.L475 | I240 六列原签 60496021a7ba |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | I240.L597 / AD240.L681 | D241.L476 | I240 六列原签 73c9546348f4 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | I240.L598 / AD240.L682 | D241.L477 | I240 六列原签 2d6c19624731 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | I240.L599 / AD240.L683 | D241.L478 | I240 六列原签 0017ebbb972f |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | I240.L600 / AD240.L684 | D241.L479 | I240 六列原签 5a415f339598 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | I240.L601 / AD240.L685 | D241.L480 | I240 六列原签 d6876ba51a18 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | I240.L602 / AD240.L686 | D241.L481 | I240 六列原签 63928dd2ae55 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | I240.L603 / AD240.L687 | D241.L482 | I240 六列原签 2376522f60db |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | I240.L604 / AD240.L688 | D241.L483 | I240 六列原签 8ea95c86f4bf |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | I240.L605 / AD240.L689 | D241.L484 | I240 六列原签 d05084eb0c81 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | I240.L606 / AD240.L690 | D241.L485 | I240 六列原签 50d8f21ac576 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | I240.L607 / AD240.L691 | D241.L486 | I240 六列原签 2e5da235df8f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | I240.L608 / AD240.L692 | D241.L487 | I240 六列原签 b635a99bcb5b |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | I240.L609 / AD240.L693 | D241.L488 | I240 六列原签 5c2fc2cbc00f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | I240.L610 / AD240.L694 | D241.L489 | I240 六列原签 2bf375585728 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | I240.L611 / AD240.L695 | D241.L490 | I240 六列原签 76e04ae24318 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | I240.L612 / AD240.L696 | D241.L491 | I240 六列原签 f08eba62ffab |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | I240.L613 / AD240.L697 | D241.L492 | I240 六列原签 535522751059 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | I240.L614 / AD240.L698 | D241.L493 | I240 六列原签 33f37aea4219 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | I240.L615 / AD240.L699 | D241.L494 | I240 六列原签 074989b3d9c6 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | I240.L616 / AD240.L700 | D241.L495 | I240 六列原签 649e94654d4d |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | I240.L617 / AD240.L701 | D241.L496 | I240 六列原签 2112548168e8 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | I240.L618 / AD240.L702 | D241.L497 | I240 六列原签 7193784b80bb |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | I240.L619 / AD240.L703 | D241.L498 | I240 六列原签 479e9604d6b4 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | I240.L620 / AD240.L704 | D241.L499 | I240 六列原签 2ef1aede9bfa |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | I240.L621 / AD240.L705 | D241.L500 | I240 六列原签 bb7fdda38cca |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | I240.L622 / AD240.L706 | D241.L501 | I240 六列原签 92ff24193f86 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | I240.L623 / AD240.L707 | D241.L502 | I240 六列原签 5ff37a821c87 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | I240.L624 / AD240.L708 | D241.L503 | I240 六列原签 b23bfbe55784 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | I240.L625 / AD240.L709 | D241.L504 | I240 六列原签 5930a33148c2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | I240.L626 / AD240.L710 | D241.L505 | I240 六列原签 8ead8c9e0630 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | I240.L627 / AD240.L711 | D241.L506 | I240 六列原签 6862ca1fceec |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | I240.L628 / AD240.L712 | D241.L507 | I240 六列原签 39b6df6a5bc5 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | I240.L629 / AD240.L713 | D241.L508 | I240 六列原签 5f8dc217ec98 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | I240.L630 / AD240.L714 | D241.L509 | I240 六列原签 d44dfcf044ed |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | I240.L631 / AD240.L715 | D241.L510 | I240 六列原签 b80b6dd9e5d5 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | I240.L632 / AD240.L716 | D241.L511 | I240 六列原签 9e9277d98a69 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | I240.L633 / AD240.L717 | D241.L512 | I240 六列原签 efd46033458f |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | I240.L634 / AD240.L718 | D241.L513 | I240 六列原签 9dcecf7058cb |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | I240.L635 / AD240.L719 | D241.L514 | I240 六列原签 e256e2f431e2 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | I240.L636 / AD240.L720 | D241.L515 | I240 六列原签 ec33231a79b8 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | I240.L637 / AD240.L721 | D241.L516 | I240 六列原签 55051f181408 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | I240.L638 / AD240.L722 | D241.L517 | I240 六列原签 e49b5c9bab88 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | I240.L639 / AD240.L723 | D241.L518 | I240 六列原签 c70193dff150 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | I240.L640 / AD240.L724 | D241.L519 | I240 六列原签 78992838c191 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | I240.L641 / AD240.L725 | D241.L520 | I240 六列原签 730b6d1f31df |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | I240.L642 / AD240.L726 | D241.L521 | I240 六列原签 aa7056d53a63 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | I240.L643 / AD240.L727 | D241.L522 | I240 六列原签 595eba73bca2 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | I240.L644 / AD240.L728 | D241.L523 | I240 六列原签 d9447d595d39 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | I240.L645 / AD240.L729 | D241.L524 | I240 六列原签 8c0095a5d7d5 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | I240.L646 / AD240.L730 | D241.L525 | I240 六列原签 9f370d473dc9 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | I240.L647 / AD240.L731 | D241.L526 | I240 六列原签 a53b644cccc8 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | I240.L648 / AD240.L732 | D241.L527 | I240 六列原签 986a7f756d33 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | I240.L649 / AD240.L733 | D241.L528 | I240 六列原签 a29686c923f3 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | I240.L650 / AD240.L734 | D241.L529 | I240 六列原签 79e0dfe62400 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | I240.L651 / AD240.L735 | D241.L530 | I240 六列原签 71a4842a0e69 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | I240.L652 / AD240.L736 | D241.L531 | I240 六列原签 6e87f0022144 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | I240.L653 / AD240.L737 | D241.L532 | I240 六列原签 777e153c765b |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | I240.L654 / AD240.L738 | D241.L533 | I240 六列原签 380bf869d06e |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | I240.L655 / AD240.L739 | D241.L534 | I240 六列原签 53ee79ac09a8 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | I240.L656 / AD240.L740 | D241.L535 | I240 六列原签 54d9d8cff833 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | I240.L657 / AD240.L741 | D241.L536 | I240 六列原签 6baf4cb96a01 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | I240.L658 / AD240.L742 | D241.L537 | I240 六列原签 1423915bfbb5 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | I240.L659 / AD240.L743 | D241.L538 | I240 六列原签 f3b9d4138aff |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | I240.L660 / AD240.L744 | D241.L539 | I240 六列原签 5581ae923cb8 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | I240.L661 / AD240.L745 | D241.L540 | I240 六列原签 7420107a9fc1 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | I240.L662 / AD240.L746 | D241.L541 | I240 六列原签 0fa282a89cf6 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | I240.L663 / AD240.L747 | D241.L542 | I240 六列原签 e1fd01ed6a60 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | I240.L664 / AD240.L748 | D241.L543 | I240 六列原签 17fdacf3bf99 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | I240.L665 / AD240.L749 | D241.L544 | I240 六列原签 5450d28b9b0e |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | I240.L666 / AD240.L750 | D241.L545 | I240 六列原签 2ae417ef647f |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | I240.L667 / AD240.L751 | D241.L546 | I240 六列原签 767fc7128984 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | I240.L668 / AD240.L752 | D241.L547 | I240 六列原签 c8fb3ffdd0ae |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | I240.L669 / AD240.L753 | D241.L548 | I240 六列原签 e0d6dde2aff5 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | I240.L670 / AD240.L754 | D241.L549 | I240 六列原签 40fcd526800f |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | I240.L671 / AD240.L755 | D241.L550 | I240 六列原签 e4388c2b27c1 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | I240.L672 / AD240.L756 | D241.L551 | I240 六列原签 b335f25f839b |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | I240.L673 / AD240.L757 | D241.L552 | I240 六列原签 a27abba6af34 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | I240.L674 / AD240.L758 | D241.L553 | I240 六列原签 73bedb1b89a3 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | I240.L675 / AD240.L759 | D241.L554 | I240 六列原签 9e9f2729dac5 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | I240.L676 / AD240.L760 | D241.L555 | I240 六列原签 77109c2cb778 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | I240.L677 / AD240.L761 | D241.L556 | I240 六列原签 e3af3debd573 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | I240.L678 / AD240.L762 | D241.L557 | I240 六列原签 ecfbdf9e52a5 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | I240.L679 / AD240.L763 | D241.L558 | I240 六列原签 ba32f5016655 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | I240.L680 / AD240.L764 | D241.L559 | I240 六列原签 78e0dfbf7530 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | I240.L681 / AD240.L765 | D241.L560 | I240 六列原签 c50c9a9c9e21 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | I240.L682 / AD240.L766 | D241.L561 | I240 六列原签 caee59f7ee7e |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | I240.L683 / AD240.L767 | D241.L562 | I240 六列原签 cd02e9f1f8ef |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | I240.L684 / AD240.L768 | D241.L563 | I240 六列原签 b337376b906c |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | I240.L685 / AD240.L769 | D241.L564 | I240 六列原签 dcfd25e2cadf |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | I240.L686 / AD240.L770 | D241.L565 | I240 六列原签 9e58ce00785e |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | I240.L687 / AD240.L771 | D241.L566 | I240 六列原签 da872897c3b3 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | I240.L688 / AD240.L772 | D241.L567 | I240 六列原签 e439501e440e |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | I240.L689 / AD240.L773 | D241.L568 | I240 六列原签 7e37ec06d28f |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | I240.L690 / AD240.L774 | D241.L569 | I240 六列原签 135e94470d87 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | I240.L691 / AD240.L775 | D241.L570 | I240 六列原签 4ed261955250 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | I240.L692 / AD240.L776 | D241.L571 | I240 六列原签 a8dc9e40cdc9 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | I240.L693 / AD240.L777 | D241.L572 | I240 六列原签 d87a60a9ea08 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | I240.L694 / AD240.L778 | D241.L573 | I240 六列原签 b0a6ded49e97 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | I240.L695 / AD240.L779 | D241.L574 | I240 六列原签 617f86008f50 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | I240.L696 / AD240.L780 | D241.L575 | I240 六列原签 ebb4ed1d8979 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | I240.L697 / AD240.L781 | D241.L576 | I240 六列原签 44f74b8ad203 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | I240.L698 / AD240.L782 | D241.L577 | I240 六列原签 885f51beb954 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | I240.L699 / AD240.L783 | D241.L578 | I240 六列原签 d5104dbc240b |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | I240.L700 / AD240.L784 | D241.L579 | I240 六列原签 580dee6e9ad9 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | I240.L701 / AD240.L785 | D241.L580 | I240 六列原签 3ac9bb2fa304 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | I240.L702 / AD240.L786 | D241.L581 | I240 六列原签 069cc3eb85c1 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | I240.L703 / AD240.L787 | D241.L582 | I240 六列原签 13248e7f70fb |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | I240.L704 / AD240.L788 | D241.L583 | I240 六列原签 a45d16351728 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | I240.L705 / AD240.L789 | D241.L584 | I240 六列原签 9993ac2406b6 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | I240.L706 / AD240.L790 | D241.L585 | I240 六列原签 a5557e4ae1f7 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | I240.L707 / AD240.L791 | D241.L586 | I240 六列原签 ce0216ff9e8b |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | I240.L708 / AD240.L792 | D241.L587 | I240 六列原签 fe7e37d1f0bd |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | I240.L709 / AD240.L793 | D241.L588 | I240 六列原签 c7405dffa94f |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | I240.L710 / AD240.L794 | D241.L589 | I240 六列原签 2445ec4c45bc |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | I240.L711 / AD240.L795 | D241.L590 | I240 六列原签 425931797141 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | I240.L712 / AD240.L796 | D241.L591 | I240 六列原签 43c4b69d1d19 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | I240.L713 / AD240.L797 | D241.L592 | I240 六列原签 808a0639d1d1 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | I240.L714 / AD240.L798 | D241.L593 | I240 六列原签 5d693e965eae |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | I240.L715 / AD240.L799 | D241.L594 | I240 六列原签 31ca7344b3f8 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | I240.L716 / AD240.L800 | D241.L595 | I240 六列原签 17ec64891a37 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | I240.L717 / AD240.L801 | D241.L596 | I240 六列原签 8bc91018480a |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | I240.L718 / AD240.L802 | D241.L597 | I240 六列原签 0b3706e34ff1 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | I240.L719 / AD240.L803 | D241.L598 | I240 六列原签 ee5e508453e3 |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | I240.L720 / AD240.L804 | D241.L599 | I240 六列原签 1e800c913c1f |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | I240.L721 / AD240.L805 | D241.L600 | I240 六列原签 644e0baa2a66 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | I240.L722 / AD240.L806 | D241.L601 | I240 六列原签 b10593833cb1 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | I240.L723 / AD240.L807 | D241.L602 | I240 六列原签 48e0cbd3d5c0 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | I240.L724 / AD240.L808 | D241.L603 | I240 六列原签 eca1faf03668 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | I240.L725 / AD240.L809 | D241.L604 | I240 六列原签 b22b06537faa |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | I240.L726 / AD240.L810 | D241.L605 | I240 六列原签 816814694c8f |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | I240.L727 / AD240.L811 | D241.L606 | I240 六列原签 b36980c37b5c |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | I240.L728 / AD240.L812 | D241.L607 | I240 六列原签 12246b5adb3b |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | I240.L729 / AD240.L813 | D241.L608 | I240 六列原签 22511a28f804 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | I240.L730 / AD240.L814 | D241.L609 | I240 六列原签 53d924c064b9 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | I240.L731 / AD240.L815 | D241.L610 | I240 六列原签 eed3121e441b |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | I240.L732 / AD240.L816 | D241.L611 | I240 六列原签 11bc1313a7d5 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | I240.L733 / AD240.L817 | D241.L612 | I240 六列原签 3abdab2d919e |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | I240.L734 / AD240.L818 | D241.L613 | I240 六列原签 c3cc460f35ad |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | I240.L735 / AD240.L819 | D241.L614 | I240 六列原签 8bb1f3ec47e6 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | I240.L736 / AD240.L820 | D241.L615 | I240 六列原签 391c2e22f83a |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | I240.L737 / AD240.L821 | D241.L616 | I240 六列原签 883bf1c2b8fb |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | I240.L738 / AD240.L822 | D241.L617 | I240 六列原签 af07eac12a4b |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | I240.L739 / AD240.L823 | D241.L618 | I240 六列原签 98088ec5126b |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | I240.L740 / AD240.L824 | D241.L619 | I240 六列原签 c44a94ec85bb |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | I240.L741 / AD240.L825 | D241.L620 | I240 六列原签 46ba2f678333 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | I240.L742 / AD240.L826 | D241.L621 | I240 六列原签 a1a10e5bc558 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | I240.L743 / AD240.L827 | D241.L622 | I240 六列原签 a765380b8d43 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | I240.L744 / AD240.L828 | D241.L623 | I240 六列原签 61e8e7270b5f |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | I240.L745 / AD240.L829 | D241.L624 | I240 六列原签 ff347d68fe07 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | I240.L746 / AD240.L830 | D241.L625 | I240 六列原签 eb87a58e9ef2 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | I240.L747 / AD240.L831 | D241.L626 | I240 六列原签 5f2205e259bf |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | I240.L748 / AD240.L832 | D241.L627 | I240 六列原签 d6f084e007c5 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | I240.L749 / AD240.L833 | D241.L628 | I240 六列原签 56ee7f3140f3 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | I240.L750 / AD240.L834 | D241.L629 | I240 六列原签 9eb17393d69c |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | I240.L751 / AD240.L835 | D241.L630 | I240 六列原签 ccfdfd824122 |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | I240.L752 / AD240.L836 | D241.L631 | I240 六列原签 d4a89c93e0bc |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | I240.L753 / AD240.L837 | D241.L632 | I240 六列原签 27be554f5b7e |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | I240.L754 / AD240.L838 | D241.L633 | I240 六列原签 16b9ea27f48b |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 维持已闭 | I240.L755 / AD240.L839 | D241.L634 | I240 六列原签 ec522d084eba |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证 | I240.L756 / AD240.L840 | D241.L635 | I240 六列原签 7f78e35a6c01 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭 | 维持已闭 | I240.L757 / AD240.L841 | D241.L636 | I240 六列原签 bde8ccc9c383 |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证 | I240.L758 / AD240.L842 | D241.L637 | I240 六列原签 50cc3023aabd |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭 | 维持已闭 | I240.L759 / AD240.L843 | D241.L638 | I240 六列原签 1942d28f5f4d |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭 | 维持已闭 | I240.L760 / AD240.L844 | D241.L639 | I240 六列原签 995ad5081eb9 |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证 | I240.L761 / AD240.L845 | D241.L640 | I240 六列原签 965017ca580f |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭 | 维持已闭 | I240.L762 / AD240.L846 | D241.L641 | I240 六列原签 5f4c28ef077e |
| MyOS2:234:U234-01 | 维持技术待证 | 维持技术待证 | I240.L763 / AD240.L847 | D241.L642 | I240 六列原签 b1af357933fb |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持已闭 | 维持已闭 | I240.L764 / AD240.L848 | D241.L643 | I240 六列原签 3173fae6a792 |
| MyOS2:235:U235-01 | 维持技术待证 | 维持技术待证 | I240.L765 / AD240.L849 | D241.L644 | I240 六列原签 0722b93df188 |
| MyOS2:236:U236-01 | 维持技术待证 | 维持技术待证 | I240.L766 / AD240.L850 | D241.L645 | I240 六列原签 826c9915bdad |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 维持已闭 | 维持已闭 | I240.L767 / AD240.L851 | D241.L646 | I240 六列原签 1ac8eae034dc |
| MyOS2:237:U237-01 | 维持技术待证 | 维持技术待证 | I240.L768 / AD240.L852 | D241.L647 | I240 六列原签 9952c7878247 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 维持已闭 | 维持已闭 | I240.L769 / AD240.L853 | D241.L648 | I240 六列原签 f343bc3ee596 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 维持已闭 | 维持已闭 | I240.L770 / AD240.L854 | D241.L649 | I240 六列原签 fa05dcdf2b5d |
| MyOS2:238:U238-01 | 维持技术待证 | 维持技术待证 | I240.L771 / AD240.L855 | D241.L650 | I240 六列原签 f246f07c9208 |
| MyOS2:239:U239-01 | 维持技术待证 | 维持技术待证 | I240.L772 / AD240.L856 | D241.L651 | I240 六列原签 4423188ef154 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01 | 维持已闭 | 本次签闭 | I240.L773 / AD240.L857 | D241.L652 | I240 六列原签 cecdb80304b1 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02 | 维持已闭 | 本次签闭 | I240.L774 / AD240.L858 | D241.L653 | I240 六列原签 dfa0751f354c |
| MyOS2:240:U240-01 | 维持技术待证 | 本批新增技术待证 | I240.L775 / AD240.L859 | D241.L654 | I240 六列原签 8381b2d56593 |
| MyOS2:241:U241-01 | 本批新增技术待证 | 作者具名首登 | FIRST241.L10 | D241.L937–957 | C311.L445，同一选择事务三槽与直接消费者 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01 | 本批新增开放文档 | 独审具名首退 | RET241_1（2026-12-27T13:37:52.853344+08:00） | D222.L367 / T241.L137 | 具名首退 25526c1f7cda |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02 | 本批新增开放文档 | 独审具名首退 | RET241_2（2026-12-27T13:47:22.852370+08:00） | C311.L447 / D241.L792–881 | 具名首退 aabd5f005ee0 |

D00-241 再核为 OPEN，两项成员均有独立具名首笔。上表闭项 133、开放文档 2、技术待证 91、总数 226。D00 集合单列。

## 实读、成品来源与 P1–P13

共核 235 个来源别名在原件上的五数、Blob 与物理行数。固定六件及首次登记按本件已列来源重算原窗，按物理行、结构键、原有类型、紧凑值 SHA、带行尾 SHA 和必要的逐字值核到 3033 个不同的有型定位。D241 对 U237 比较原值中五个 C307 历史定位作为旧字段内容保全，实际本批所消费的是 D237 对应结构值。

| 成品或首笔 | 来源数 | 登记原窗数 | 有类型引用的出现次数 |
| --- | --- | --- | --- |
| M | 48 | 208 | 161 |
| T | 8 | 215 | 350 |
| A | 2 | 54 | 0 |
| B | 2 | 54 | 0 |
| D | 189 | 9669 | 3426 |
| E | 22 | 220 | 535 |
| FIRST241 | 74 | 1028 | 1832 |

P1 六件及本报告扫描个人绝对路径、凭据标记、连续四十位十六进制。P2/P6 为十三槽逐项签。P3/P4 核定实际分支、配置文字和源码范围。P5 外部技术断言零。P7 保留 91 个观察门。P8 对原冻、后审、当期首笔、文档退回和单独的 D00 各自签到实际原时点。P9 仅选核 1/2/3/4/5/7/8/9/11/13，6 核外部断言，10 核固定源码差分，12 核新增文件及常规功能范围。完整本地 P9、项目程序或脚本、编译/预处理/链接、Graphviz、实机或 VM、真实 I/O、安全测试和密码分析均为 NOT_RUN。本席 Git 写及远端写为零。

本人按 16 项现行项目规范、MA 1.1-r10.359 共用全文及接收配套、Mne 局部完成 28 项分段实读。工作令读至 L610。每段留存完整原生返回后另次确认，末段同样另次确认，读账短 SHA 7aea883462d7。下表原生序号均为日志自身 ordinal，指纹含行尾。

| 材料 | 实读原窗 | 材料 SHA | 原生返回序号 |
| --- | --- | --- | --- |
| 01 00-work-order.md | L1–610 | 199d80aca4e3 | 39/46/51 |
| 02 README.md | L1–52 | 3eacc59b473a | 51/56 |
| 03 conventions.md | L1–63 | 78cf52c177ed | 56 |
| 04 00-gpt-task-protocol-v2.md | L1–117 | 3a38f239f4a8 | 56 |
| 05 18-deferred-findings-and-resume.md | L1–108 | 87611ad53e68 | 56 |
| 06 24-chatgpt-specialist-conversation-separation.md | L1–41 | 9fbdaf9a174b | 56/61 |
| 07 28-review-and-next-batch-same-turn.md | L1–45 | 3c4665950f27 | 61 |
| 08 63-github-write-retry-and-readback.md | L1–79 | a60f26834a71 | 61 |
| 09 79-work-package-sizing-and-pro-review.md | L1–68 | 4170527390d2 | 61 |
| 10 110-owner-communication-and-delivery-continuity.md | L1–58 | e2f8e1ad062d | 61 |
| 11 124-model-routing-and-pro-message-budget.md | L1–65 | 256e51a561a5 | 61 |
| 12 193-mainline-context-thresholds-and-model-availability.md | L1–68 | 94610f2cbccc | 61/66 |
| 13 194-owner-continuity-and-copyable-return.md | L1–140 | b48ecd092860 | 66 |
| 14 198-repository-first-compact-relay.md | L1–59 | 078c013e797e | 66 |
| 15 210-mainline-c11-recovery-and-context-thresholds.md | L1–67 | 15df133f06ce | 66/71 |
| 16 223-mainline-c12-recovery-and-context-thresholds.md | L1–122 | 5663f6a293fe | 71 |
| 17 49-common-guidance-1.1-r10.359-release.md | L1–17 | 747381e11a89 | 71 |
| 18 04-pack.md | L1–35 | d93ef66c34dc | 71/76 |
| 19 05-distribution.md | L1–33 | 2895ff5b585b | 76 |
| 20 behavior-guidance-entry.md | L1–49 | b6f90a7ded46 | 76 |
| 21 model-registry.md | L1–94 | d028276fd654 | 76/81 |
| 22 README.md | L1–44 | 6470d9888f7e | 81 |
| 23 receive-mnemosyne-handoff.md | L1–86 | 27c9c8ae49f3 | 81 |
| 24 human-approved-spec.md | L186–205 | 6565dda20b88 | 81 |
| 25 project-research-display-name-registry-v0.1.md | L445–595 | 44623fc0b5cd | 81/86 |
| 26 README.md | L1–19 | 2022395d8ee4 | 86 |
| 27 README.md | L1–94 | 8a04c2610fe0 | 86 |
| 28 FULL-RULES.md | L1–572 | c875594cc212 | 86/91/96/101 |

| 段 | 原生序号 / UTC | 实读文本 SHA | 原生行 SHA |
| --- | --- | --- | --- |
| 1 | 39 · 2026-12-27T05:30:27.572Z | 31c6e5ab88ad | 46292558101a |
| 2 | 46 · 2026-12-27T05:30:31.707Z | da4de03b7a1e | b49f27b26813 |
| 3 | 51 · 2026-12-27T05:30:35.088Z | 0c17ed41c8f9 | 30e4e500669e |
| 4 | 56 · 2026-12-27T05:30:38.831Z | 4f6a882f263d | 24ba70b38f9a |
| 5 | 61 · 2026-12-27T05:30:42.300Z | 872f560426da | 1798497b1c65 |
| 6 | 66 · 2026-12-27T05:30:46.183Z | a8a485085c8f | 7eb29b53521e |
| 7 | 71 · 2026-12-27T05:30:49.784Z | a846c51386c2 | 07de0dca8fd2 |
| 8 | 76 · 2026-12-27T05:30:53.630Z | 5774ef401773 | bafab4499c13 |
| 9 | 81 · 2026-12-27T05:30:57.436Z | 0a5201571060 | 51692e8dfa1a |
| 10 | 86 · 2026-12-27T05:31:00.929Z | 3d388c97da84 | 76778d548e88 |
| 11 | 91 · 2026-12-27T05:31:04.573Z | 90633d3001da | 2ca9b45f3f4d |
| 12 | 96 · 2026-12-27T05:31:07.995Z | 0450b0268c45 | c13a03af92e3 |
| 13 | 101 · 2026-12-27T05:31:12.719Z | 368e39f44069 | 8242f34efc15 |

| 固定发表原件与物理窗 | 原生序号 / UTC | 原窗 SHA | 原生行 SHA |
| --- | --- | --- | --- |
| C311.L1–176 | 121 · 2026-12-27T05:31:40.591Z | afdfbbf1925f | f58911df1deb |
| C311.L177–379 | 126 · 2026-12-27T05:31:43.584Z | 5f6920ee63f9 | 8a8bc866a36d |
| C311.L380–556 | 131 · 2026-12-27T05:31:46.293Z | 31d4342c4e78 | cfffaf2c0cf1 |
| AD240.L1–250 | 136 · 2026-12-27T05:31:54.748Z | 9dd3934ce535 | 91378826bdf6 |
| AD240.L251–492 | 141 · 2026-12-27T05:31:57.326Z | ad9d9cf40da6 | c28c8c281f37 |
| AD240.L493–710 | 146 · 2026-12-27T05:31:59.652Z | 24f607d53334 | 4e56d8f25f37 |
| AD240.L711–912 | 151 · 2026-12-27T05:32:03.906Z | 055969869f9d | 60491d3ab58b |
| K240.L1–191 | 156 · 2026-12-27T05:32:06.516Z | eb58ce7594e5 | 7ea68fc7ee67 |

C311、AD240、K240 均从主线 286e07656387 的 Blob 取全。AD240 四段包含 I240 全部物理行，逐字和嵌入定位均核回。作者的 13 段实读、三件定件 12 次完整原生返回、G00 原生 246（82c0c2f0e1a0）以及 G04 原生 652（7c9e03daa052）分别核实。作者 M 签前 P13 为原生 501（3682ffa56b49）。

本人签前 P13 原生 742，UTC 2026-12-27T05:53:35.775Z，原生行 SHA ebcc071da6f7。计量依次为输入、缓存输入、缓存写入、输出、推理输出、总数。累计 12832351/12425902/0/50638/6835/12882989，最近 178749/176763/0/260/41/179009，已见最高单次输入 234696，可见窗口 258400。可见配置 gpt-6.2-astra / max，仅现有订阅，UNATTESTED。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-241　01a2b5fa-316f-70d1-8cc0-061cea8dc10a　gpt-6.2-astra / max　UNATTESTED　2026-12-27T13:53:39.967838+08:00（上海）。
