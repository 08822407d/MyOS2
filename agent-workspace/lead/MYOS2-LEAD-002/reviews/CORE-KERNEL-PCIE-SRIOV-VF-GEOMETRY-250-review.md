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
date: '2026-12-28'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/320-kernel-pcie-sriov-vf-geometry-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/kernel-pcie-sriov-vf-geometry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/kernel-pcie-sriov-vf-geometry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/evidence.md
open_questions:
- R249-01 的源窗边界和紧凑记录的七个字节区间待补证，D00-249 单员 false。
- R250-01 的 37 个字段来源和比较单复述待校正。
- R250-02 的 B 侧 15 个依赖模板及 244 次访问待给本件原键或可逆映射。D00-250 两员 false。
- U250-01 须另授同一构建及 PF 的原始配置、读序、实际关联与真实采用。
followup_id: CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250
role_instances:
  coordinator:
    task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
    canonical: MYOS2-A-X18
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2ba21-d988-7300-a515-9cca04aa7079
    canonical: MYOS2-LEAD-002-CODEX-EXEC-110
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2ba47-7cf9-7d00-b30b-327d31eb187f
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-250
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2ba62-056a-7a51-be1c-45eb32d38f8d
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-251
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-110
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-250
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-251
published_by: MYOS2-A-X18
reviewed_exec_short12: 9bb78cf23db5
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 16/16/0
independent_recheck_P6: 16/16/0
independent_report_sha256_short12: d41265dcec19
designed_contract_sha256_short12: d97fdfcced7b
D00:
- R249-01
- R250-01
- R250-02
closed_items: []
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第250批独立技术裁定与主线采纳

250 限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。432 格及四案 96 格逐格相符，P6 为 16/16/0，另有 2 个普通窗。R249-01 的二十处访问订正与另外十六处上游取值已证，二十处的上级引用均含下一键首行，七个紧凑值缺字节区间。R249-01 与 D00-249 分签续开。新增 R250-01，D 的 37 个历史字段窗跨入下一键。新增 R250-02，B 的 15 个模板、244 次依赖访问登记了 A 侧逻辑键。D00-250 两员 false。U250-01 待同一构建、PF、配置原字与实际采用。独审后 143/3/100/246。

MYOS2-A-X18 核同执行提交 9bb78cf23db5、六件范围、作者本人停笔及独审署名，采纳限定技术通过、正式退回文档的裁定。R249-01 访问订正已证，原证范围仍需精确定位。R250-01、R250-02 分别涉及历史字段范围与图 B 依赖索引。三项及 D00-249、D00-250 依原签保持开放，交 321 号合同逐项补证验收。本轮十批在第 250 批裁定和后继合同回读后暂停，不派第 251 批。

MYOS2-LEAD-002-CODEX-EXEC-110 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8135537566)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-250 提交。MYOS2-A-X18 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-251 提交[后继合同](../321-kernel-gpt-entry-extents-contract.md)。

以下为独审原件，SHA-256 短12 为 `d41265dcec19`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250
batch: 250
record_type: independent_review
phase: 2
status: final
produced_by: MYOS2-LEAD-002-CODEX-REVIEW-250
signed_by: MYOS2-LEAD-002-CODEX-REVIEW-250
native_task_id: 01a2ba47-7cf9-7d00-b30b-327d31eb187f
turn_id: 01a2ba47-85e4-74b2-8a97-a166d6c33eb2
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-28'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
reviewed_exec_short12: 9bb78cf23db5
previous_release_short12: f21383539878
evidence_class: 固定源码、原生回读、有型普通值、具名文档原件
inputs_read:
- 320 号合同
- 249 同轮独审、采纳及检查点
- 250 执行六件及 G04 原件
- 28 项规约
- 各首次发表及具名原件
bounded_technical: PASS_BOUNDED_SOURCE_MODEL
decision: RETURN_DOCUMENTATION
recheck_p6: 16/16/0
ordinary_windows: 2
open_items:
- R249-01
- R250-01
- R250-02
closed_items: []
D00_249:
  R249-01: false
D00_250:
  R250-01: false
  R250-02: false
ledger_after_review:
- 143
- 3
- 100
- 246
open_questions:
- R249-01 的原键边界与紧凑值字节区间
- R250-01 的字段来源及比较单复述
- R250-02 的 B 侧依赖原键
- U250-01 同构建同一 PF 的原始采集和实际采用
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
---

# 第 250 批独立审查　PCIe SR-IOV 的 VF 数量、候选路由号和页尺寸

**限定技术通过，正式文档退回。** 固定执行提交 `9bb78cf23db5` 的两路普通值计算逐格一致。R249-01 续开，D00-249 单员 false。本次首次登记 R250-01、R250-02，D00-250 两员均为 false。独审后为 **143 个已闭文档、3 个开放文档、100 个技术待证，共 246 笔**。

独审 MYOS2-LEAD-002-CODEX-REVIEW-250，任务 01a2ba47-7cf9-7d00-b30b-327d31eb187f，原生轮 01a2ba47-85e4-74b2-8a97-a166d6c33eb2。工作令 31 指定 gpt-6.2-astra / max，实派记录同值，现有订阅，后台实际 UNATTESTED。原作者 MYOS2-LEAD-002-CODEX-EXEC-110，X18 负责流程核验、采纳与发表。以下时间用上海时区，字节窗计 LF、CR、TAB，指纹为含原尾 SHA-256 前十二位。

## 审查入口和实读

Owner 在 X18 原处的十批令覆盖 241–250，额度恢复后的同席续办原轮为 01a2ba09-1141-7460-97c5-10ec59e03fc6。本席从作者已停笔、执行 G04 已过的状态入审。原作者首次 G00 由作者本人取得。五批与二十批的进度以主线后续实际发表回读为计点。

本人读完 28 项规约，覆盖 16 项工程规范、工作令 L1–610、MA 1.1-r10.359 及配套、Mne 指定局部。13 段各有独立完整原生返回，逐段另次确认到末段。读账 9fd4899c7a22，原生序依次为 36、41、46、51、56、61、66、71、76、81、86、91、96。

| 固定发表件 | 字节/LF/CR/TAB/签 | 末行签 | 本席全文原生序 |
| --- | --- | --- | --- |
| 320 号合同 | 45439/369/0/89/eb392cc5c594 | b5587c6b4126 | 116、121 |
| 249 号裁定含独审全文 | 254624/612/0/0/401ea0101c1a | 46d7c09b0754 | 126、131、136、141、146、153、158、183、188 |
| 249 号检查点 | 14095/199/0/0/e4ddacb104e9 | 417afb6f5fbb | 193 |

三件均取自 f21383539878。I249 在 AD249 的 L86–612 逐字唯一嵌入，内外差 85 行。I249.L264–506 的 243 行原账为 31941a5e7312。每个全文分段均按本席原生返回中的字节重新比对。

## 发表对象和作者停笔

单父 bd9bffee224a，新增恰为六件，共 7,154,995 字节。执行旧树的 2,824 个非树对象按路径、模式、类型、对象逐一保留，新树 2,830 个。lead/time/直接 master 为 f21383539878、a039d9803ade、265f8a5a04cd，对应 2,139、1,107、1,256 个非树对象。已从 X18 及作者两次 G04 的分页和对象原件分别重核。

| 件 | Git Blob | 字节/LF/CR/TAB/签 | 末行签 | 作者上海签时 |
| --- | --- | --- | --- | --- |
| M | f686d413b246 | 106623/2057/0/0/d86e9a86c31d | 9c70c2bbadd3 | 2026-12-28 09:26:07.428908 |
| T | 97266aafb9ea | 29803/542/0/0/30be28b0b81d | 8b6b3e460ffe | 2026-12-28 09:23:44.814529 |
| A | 8a2ac7ab3805 | 441264/715/0/0/c8a55ee8bb93 | 9d9bf7704cf8 | 2026-12-28 09:00:23.788815 |
| B | 9bb4cda5aae6 | 524537/708/0/0/6c9a78018336 | 412ca345ccf7 | 2026-12-28 09:00:30.736382 |
| D | a4894c368943 | 4863308/2609/0/0/ed62a2b04864 | 68da07de9fbe | 2026-12-28 09:23:24.709619 |
| E | 6c980701b741 | 1189460/1913/0/54/acf0f2cba228 | 0523478554b7 | 2026-12-28 09:24:10.506069 |

固定及活动 Contents、API Blob 与冻结字节相同。D、E 两份大件均另核固定、活动两侧的实字节。PR16/17 正文 UTF-16 长 65532/65507，PR16 评论页 87、0，审阅 1、0，行评 0。PR17 评论页 100、100、100、100、100、2、0，审阅 30、0，行评 0。保留原评论四字段及次序。896 个正项各唯一，3265 个负项零命中。实发评论 8135537566 的正文签 e436bc90595f，建立与更新同为 01:28:07Z。X18 回读 09:29:10，作者另轮回读 09:30:52，09:32:20.950665 停笔，停笔原件 044c919d7cd6。

## 两路计算和源字

A 以整字掩码、位移和非负算术处理给值。B 以同一 PF 内的小端字节复原，路由将 O 和 j 次 S 的低字节进位计入高字节，页大小按位序倍增。本席从合同十八案重建给值，再分别解码 A 的键、B 的实际十二条箭头及案属性。两侧各 216 格、969 个已访问步骤。逐项核必需、实访与所得次序，未访项、首停和沿依赖继承的最早原因，核坐标、宽度、真假值、空列表和结果事件。

有值序列按 E01…E12 为 17、16、15、15、13、14、15、9、6、14、14、13。每侧 216/161/55/161，两侧 432/322/110/322。C02、C04、C10、C18 每侧 48/35/13/35，两侧 96/70/26/70。下表的路由和页选择均按案重新取值。

| 案 | 每侧有值/缺席 | E08 bus/devfn | E09 候选描述 | E12 页选择 |
| --- | --- | --- | --- | --- |
| C01 | 12/0 | [3,10] | [0,3,10,4660] | ["SUPPORTED",2,16384] |
| C02 | 10/2 | null | null | ["EMPTY",null,null] |
| C03 | 12/0 | [3,11] | [0,3,11,4660] | ["UNSUPPORTED",3,32768] |
| C04 | 12/0 | [3,8] | [7,3,8,4660] | ["SUPPORTED",31,8796093022208] |
| C05 | 11/1 | [3,10] | null | ["MULTI",null,null] |
| C06 | 10/2 | null | null | ["SUPPORTED",2,16384] |
| C07 | 10/2 | null | null | ["SUPPORTED",2,16384] |
| C08 | 1/11 | null | null | null |
| C09 | 0/12 | null | null | null |
| C10 | 3/9 | null | null | null |
| C11 | 10/2 | [3,10] | [0,3,10,4660] | null |
| C12 | 9/3 | null | null | ["SUPPORTED",2,16384] |
| C13 | 9/3 | null | null | ["SUPPORTED",2,16384] |
| C14 | 10/2 | [3,10] | null | ["SUPPORTED",2,16384] |
| C15 | 10/2 | [3,10] | null | ["SUPPORTED",2,16384] |
| C16 | 10/2 | null | null | ["SUPPORTED",0,4096] |
| C17 | 12/0 | [255,255] | [0,255,255,0] | ["SUPPORTED",0,4096] |
| C18 | 10/2 | [3,10] | [7,3,10,4660] | null |

C10 取得 I 后，T 仅有一个字节，首个未供位置为 399。C11 的 U 恰好完整，Y 在边界外。C13 已取得 O 后停在 S 的存在性。C16 在 t=65536 停止，C17 的 t=65535、DID=0 均保留。C04 的第 31 位换算为 8,796,093,022,208 字节。C18 所选 P1 缺 U，E11 仍有 [2]，E12 止于 E10。同址 P0 的给值没有进入这些输出。

R 为 pci_regs.h，P 为 pci.h。time、直接 master、历史 master e8e60cd19540 的 R/P Blob 分别同为 c94ea649681d、ea7f708f9879。三版各在跟踪内核树按 20 个完整标识符重取，均得两文件 23 行，16 条定义、7 条注释。传统能力 ID 0x10 另在 R.L225，扩展 SR-IOV ID 见 R.L723。

| 槽 | 符号或普通定位 | 源行及含尾签 | E 原文行 | T 用途行 |
| --- | --- | --- | --- | --- |
| Q01 | PCI_EXT_CAP_ID | R.L704／efa5b88867b2 | 212 | 376 |
| Q02 | PCI_EXT_CAP_VER | R.L705／8cda69b75d62 | 219 | 377 |
| Q03 | PCI_EXT_CAP_NEXT | R.L706／68b5e0b14bcd | 226 | 378 |
| Q04 | PCI_EXT_CAP_ID_SRIOV | R.L723／932d064c26ef | 233 | 379 |
| Q05 | PCI_SRIOV_CTRL | R.L944／6af679f53c74 | 240 | 380 |
| Q06 | PCI_SRIOV_CTRL_VFE | R.L945／d554c83dd9e1 | 247 | 381 |
| Q07 | PCI_SRIOV_CTRL_MSE | R.L948／95635bd17cab | 254 | 382 |
| Q08 | PCI_SRIOV_CTRL_ARI | R.L949／a21ee28c06fe | 261 | 383 |
| Q09 | PCI_SRIOV_INITIAL_VF | R.L952／121674dde0e9 | 268 | 384 |
| Q10 | PCI_SRIOV_TOTAL_VF | R.L953／9438c3992ec7 | 275 | 385 |
| Q11 | PCI_SRIOV_NUM_VF | R.L954／d42ad54566f2 | 282 | 386 |
| Q12 | PCI_SRIOV_VF_OFFSET | R.L956／ecfb073c9c9e | 289 | 387 |
| Q13 | PCI_SRIOV_VF_STRIDE | R.L957／8ebfbc3c2b39 | 296 | 388 |
| Q14 | PCI_SRIOV_VF_DID | R.L958／233872b04d65 | 303 | 389 |
| Q15 | PCI_SRIOV_SUP_PGSIZE | R.L959／4d94ed42c8a4 | 310 | 390 |
| Q16 | PCI_SRIOV_SYS_PGSIZE | R.L960／7e9e8dd4fbc4 | 317 | 391 |
| O01 | bus/devfn 表示 | P.L249–251／28ed1edfc934 | 323–325 | 392 |
| O02 | 两个 VF 查询的注释 | P.L2455–2456／81ea30b2cd7b | 331–332 | 393 |

M/T/A/B/D/E 的正式分母为 0/0/0/0/0/16，本席 P6 16/16/0，两处普通注释窗另计。E 案级表连同 Q10/Q11 的下游序号守卫中介，共 54 个侧/槽/边组、972 条案记录。本席逐案核直接访问、守卫、步骤顺序、上游投影、输出/事件与未访原因。Q06 遇清位时仍观察到 false。E12 的空、多个、单个页位各有独立分支。

两个分支探针见 options_flags.cmake 的 time.L41／cbbe2a0a6613 与历史 L40／c507a180ec1d、panic.c 的两版 L79／fbc05cdd7f27、274d8814828a。含尾两两交叉各 1/1/0/0。启动原句为 conventions.L6／35a326e1d050、协议 L22／face5cd8d85d、63 号 L74／5b7332ae86e9，协议显示分段已逆回原字。

## 前序订正及 R249-01 续开

重取 bd9bffee224a 的 A249、B249、E249，逐槽核原宏/普通源窗和参与的边，覆盖 24 槽、70 个侧/槽/边组、1260 条案记录。下表为五槽十个案边的双侧原证。十组的原 E 专属案键均误列为未用；D、E 已正确区分访问、已得、产出和未访。

| 槽/案/边 | 实访步骤 | 两侧格行 A/B | 原 E 误列行 A/B | 直接首停 |
| --- | --- | --- | --- | --- |
| Q04/C12/E02 | id=REBAR | 1311/1186 | 26060/26285 | id=REBAR CAPABILITY_ID_DIFFERENT |
| Q05/C11/E03 | C.width | 1299/1204 | 26537/26738 | C.width TRUNCATED_SCALAR |
| Q05/C15/E03 | C.width | 1351/1208 | 26540/26741 | C.present SCALAR_WITNESS_MISSING |
| Q07/C10/E04 | T.width | 1287/1222 | 27868/28057 | T.width TRUNCATED_SCALAR |
| Q07/C11/E04 | T.width | 1300/1223 | 27869/28058 | T.width TRUNCATED_SCALAR |
| Q07/C16/E04 | T.width | 1365/1228 | 27872/28061 | T.present SCALAR_WITNESS_MISSING |
| Q08/C07/E11 | idx<slots | 1255/1352 | 28309/28512 | idx<slots INDEX_OUTSIDE_LAYOUT |
| Q08/C08/E11 | idx<slots | 1268/1353 | 28310/28513 | idx<slots INDEX_OUTSIDE_LAYOUT |
| Q08/C09/E11 | idx<slots | 1281/1354 | 28311/28514 | idx<slots INDEX_OUTSIDE_LAYOUT |
| Q13/C17/E10 | Y.width | 1384/1343 | 30702/30939 | Y.present SCALAR_WITNESS_MISSING |

各侧的五组访问/旧记/已得/未访/有产出依次为 17/16/16/1/16、16/14/15/2/14、16/13/14/2/13、12/9/9/6/9、18/17/18/0/17。额外的十六处为两侧各八处，Q06 在 C10、C16 的 E06 和 C14、C18 的 E08，Q11、Q12 各在 C14、C18 的 E09。均实得上游输入，此后另一步停止。对照 C01 的 ID 相合、C12 实比 2 与 0x15、C13 在上游 E01 止。

D 的独取 f7ec6cbea985，原生 387/388，E 的独取 d9a052b15134，原生 790/791。二者来自不同取数时刻。E 在自己的取数后复开冻结 D，核 63fa6f74e038，原生 796/797。已对旧独审首笔 56f88fdd0e1f 和集合原签 7a412dd36645 分别重开，采纳原件 28c2b3e9ede4 中的 15 个连用键及发布 AD249/K249 可追。

**续开依据。** C320.L232 明定 E249.L26059–26061 的 65/3/0/0/ea35f073b772。D250.L1179／c070d4c33e20 的 old_bucket 却列 L26059–26062、74/4/0/0/cf7761e34662，末行已经进入 B 侧。E250.L1702／a92504827416 的本件独取值及回读沿用了这一范围。old_index_parent 同样多取一行。下表每个侧/槽有两个错误上界，重复于该槽的全部退项。二十处共四十个指针，去重为二十个键。

| 旧 E 侧/槽/边 | 登记的边窗 → 实际边窗 | 登记的 unused 窗 → 实际窗 | 末行实际归属 |
| --- | --- | --- | --- |
| A/Q04/E02 | 25838–26062 → 25838–26061／6544dfeeb4bf | 26059–26062 → 26059–26061／ea35f073b772 | B: |
| A/Q05/E03 | 26341–26541 → 26341–26540／7a1d2c59042c | 26536–26541 → 26536–26540／c361ca838e35 | B: |
| A/Q07/E04 | 27685–27873 → 27685–27872／f1758dce3584 | 27867–27873 → 27867–27872／b430b918ade5 | B: |
| A/Q08/E11 | 28178–28318 → 28178–28317／6374e31a5c93 | 28308–28318 → 28308–28317／bb4e11d76045 | B: |
| A/Q13/E10 | 30467–30703 → 30467–30702／d93368059eaf | 30701–30703 → 30701–30702／dbde86182ee7 | B: |
| B/Q04/E02 | 26063–26287 → 26063–26286／7e0343178b56 | 26284–26287 → 26284–26286／ea35f073b772 | E_physical: |
| B/Q05/E03 | 26542–26742 → 26542–26741／8e1e9381b32f | 26737–26742 → 26737–26741／c361ca838e35 | E_physical: |
| B/Q07/E04 | 27874–28062 → 27874–28061／96d6e815554a | 28056–28062 → 28056–28061／b430b918ade5 | E_physical: |
| B/Q08/E11 | 28381–28521 → 28381–28520／7cbe2b925e60 | 28511–28521 → 28511–28520／bb4e11d76045 | E_physical: |
| B/Q13/E10 | 30704–30940 → 30704–30939／0fd43d6be068 | 30938–30940 → 30938–30939／dbde86182ee7 | E_physical: |

C320.L288 还要求定位单行长对象内的实际字节区间。D、E 的传播记录给出键、原行和有型值，以下七项仅登记整行。按旧原件 UTF-8 字节从零起、右界不含，本席实取如下。

| 具名原件 | 键 | 整行字节 | 值的字节区间 | 值字节签 |
| --- | --- | --- | --- | --- |
| 249 作者自检 | /P6 | 53633 | [174, 247) | 9c233a96d04f |
| 249 作者自检 | /P6_count_by_file | 53633 | [267, 443) | 22a7e0c7916a |
| 249 作者自检 | /graph_measured | 53633 | [45902, 46520) | f32a375885e3 |
| 249 作者自检 | /P2_slots | 53633 | [455, 11687) | 0457cf63d16a |
| 249 作者交回 | /p6 | 1509 | [791, 800) | 8578e684ca2a |
| 249 作者交回 | /public_summary | 1509 | [890, 1507) | d0ac32e99695 |
| 249 作者交回 | /blobs | 1509 | [510, 763) | 168fe20aef96 |

旧件与原签均维持冻结。校正上级原键的范围和紧凑键字节区间后，须由后续独审重核两份各自的消费。R249-01 本席单签 OPEN，随后重开该签，再签 D00-249 的唯一成员 false。

## 本期文档首退

**R250-01　历史技术门的字段原窗跨入下一键。** 本席从 76 份首次技术原件重开 99 个根、351 项有序实质判据和 1,365 个直接字段。类型和值吻合。D250 的 field_origins 有 37 个含尾窗在字段结束后又收进下一兄弟键。涉及 16 份原件、30 门，含 3 项实质 evidence_needed，其余 34 项为其他字段。

| 门 | 原件与键 | 登记窗 → 止于本键的窗 | 混入的下一键 | 正确窗签 | D250 消费行 |
| --- | --- | --- | --- | --- | --- |
| U174-01 | OD174 source_ref | 54–62 → 54–61 | premises | bdb75495d2ed | 1453 |
| U174-02 | OD174 source_ref | 71–77 → 71–76 | premises | 48ec2b93f02d | 1454 |
| U175-01 | OD175 source_ref | 530–540 → 530–539 | premises | dbf53d3de608 | 1455 |
| U175-02 | OD175 source_ref | 550–557 → 550–556 | premises | 2adf5e7d3ae6 | 1456 |
| U176-01 | OD176 source_ref | 477–488 → 477–487 | premises | c6ecbdc766eb | 1457 |
| U176-02 | OD176 source_ref | 497–503 → 497–502 | premises | 84f24cf550ef | 1458 |
| U177-01 | OD177 source_ref | 845–870 → 845–869 | known | 97d917d2bf70 | 1459 |
| U177-02 | OD177 source_ref | 880–893 → 880–892 | known | 8ce1b0bdd19b | 1460 |
| U178-01 | OD178 anchors | 482–490 → 482–489 | source_ref | f3700ba270fa | 1461 |
| U178-02 | OD178 anchors | 517–526 → 517–525 | source_ref | 11284a2bbbe8 | 1462 |
| U178-03 | OD178 anchors | 551–559 → 551–558 | source_ref | 39785c5b3ad3 | 1463 |
| U178-04 | OD178 anchors | 580–590 → 580–589 | source_ref | 8c9a97454603 | 1464 |
| U181-01 | OD181 related_prior_item | 809–817 → 809–816 | source_ref | 8f0b0c563d5f | 1469 |
| U182-01 | OD182 source_refs | 786–793 → 786–792 | reopen_when | 8081f176d9d9 | 1471 |
| U182-02 | OD182 source_refs | 803–809 → 803–808 | reopen_when | f1cf75dd440e | 1472 |
| U183-01 | OD183 source_refs | 744–753 → 744–752 | blocks_static_work | 2c89b163a079 | 1473 |
| U183-02 | OD183 source_refs | 763–769 → 763–768 | blocks_static_work | 7754d8051367 | 1474 |
| U187-01 | OD187 source_refs | 917–923 → 917–922 | reopen_when | b2252465f58f | 1483 |
| U187-02 | OD187 source_refs | 933–939 → 933–938 | reopen_when | 37b5b1a99137 | 1484 |
| U189-01 | OD189 source_refs | 2135–2160 → 2135–2159 | reopen_when | 0b9e1470b957 | 1487 |
| U189-02 | OD189 source_refs | 2170–2189 → 2170–2188 | reopen_when | 4d313c84ec41 | 1488 |
| U190-01 | OD190 source_refs | 922–928 → 922–927 | reopen_when | 68e3cab6841e | 1489 |
| U190-02 | OD190 source_refs | 938–943 → 938–942 | reopen_when | 2752c2a428d4 | 1490 |
| U191-01 | OD191 source_refs | 1929–1936 → 1929–1935 | reopen_when | c328f903e083 | 1491 |
| U191-02 | OD191 source_refs | 1946–1951 → 1946–1950 | reopen_when | b9675e91f92a | 1492 |
| U192-01 | OD192 source_refs | 3362–3399 → 3362–3398 | reopen_when | 2ccd96762491 | 1493 |
| U192-02 | OD192 source_refs | 3409–3434 → 3409–3433 | reopen_when | b5aba4289b7b | 1494 |
| U207-01 | OD207 evidence_needed | 1213–1219 → 1213–1218 | reopen_when | 4f3d6cd8a7ac | 1509 |
| U207-01 | OD207 ordinary_witnesses | 1220–1317 → 1220–1316 | blocks_static_work | 120097cb446b | 1509 |
| U248-01 | D248 P13 | 1779–1818 → 1779–1817 | scope | 32e260cf0244 | 1550 |
| U248-01 | D248 evidence_needed | 1820–1826 → 1820–1825 | reopen_when | b9392b521801 | 1550 |
| U248-01 | D248 criterion_order | 1830–1835 → 1830–1834 | source_comparison | 8be2caf6868d | 1550 |
| U248-01 | D248 source_comparison | 1835–1848 → 1835–1847 | first_sample | 92681dfad37a | 1550 |
| U249-01 | D249 P13 | 5500–5534 → 5500–5533 | scope | 2125a4dee6db | 1551 |
| U249-01 | D249 evidence_needed | 5536–5542 → 5536–5541 | reopen_when | a16ed36f6494 | 1551 |
| U249-01 | D249 source | 5545–5575 → 5545–5574 | comparison_ref | 9aa2ec689562 | 1551 |
| U249-01 | D249 comparison_ref | 5575–5586 → 5575–5585 | first_sample | 5720d24a0397 | 1551 |

例如 D249 的 evidence_needed 实际为 L5536–5541／a16ed36f6494。D250.L1551 把 L5542 的 reopen_when 收入，得到 abf989bec552；该实质判据还进入 D250.L1651 的比较单。按节点各自边界修正来源窗及复述位置，原技术门的判据、类型、真实授权和阻断值均有独立原证。

**R250-02　B 的依赖来源键采用了另一张图的地址。** C320.L113 要求辅助依赖在本格给出输入端点、次序和自己的原键。B 的 15 个定义模板及 244 次 UPSTREAM_RESULT 访问使用 A 的 cells/案/边/output 结构。B 实物按箭头 id、case_案 属性及其 JSON 字段寻址。本席未在 B 找到覆盖这些键的映射声明。

例如 B.L607／3a1b167039be 是 E08 的定义。B.L608／110744fb18a7 的 C01 第四步已经取得 E05 的 [16,2]，存的键为 `["cells","C01","E05","output"]`。B 自身原件在 E05 箭头的 case_C01 属性 B.L548／027f49c51bb8，对应 `["E05","case_C01","output"]`，E 的 Q12 表也能回到后一个键。两图的计算载荷、端点和本次输出有证。对十五个模板及已达依赖补本件可直达的键，或明确给出可逆映射，并从成品逐格验证。

| 依赖来源 | B 中实际访问次数 |
| --- | --- |
| E01 | 18 |
| E02 | 108 |
| E03 | 18 |
| E04 | 18 |
| E05 | 12 |
| E06 | 7 |
| E07 | 18 |
| E08 | 13 |
| E10 | 18 |
| E11 | 14 |

## 技术待证与历次口径

U250-01 为作者比较 99 份原门后首登。具名首笔 ce1c42722c11，上海 09:03:22.439819，原生计量 318/319。D250.L914 起复载原值。授权与证据条件包括指定构建、可识别的同一 PF、全套 H/L/I/T/N/O/S/D/U/Y 的地址宽度、读序与原值，实际 j、PF 和 VF 的关联、标识与页选择的实参、返回与采用者。针对启用、枚举或映射的主张还须同一对象的前后状态。本席维持技术待证，阻断限定静态/运行断言分别为 false/true。

99 门中 81 项对象独立，18 项在同一构建、功能及观察视图获证时可部分共用，等价为零。U182-02、217、222、232 提供身份、坐标或配置回调的候选共同原证。U234 可共用同功能扩展头；U248 的 VC 资源和 U249 的 REBAR 请求各自有寄存器与消费者。U201、U221 的页阶/页跨度隶属软件对象，当前题值的换算本身无法建立设备采集。U247 属同卷 FAT 短项。各门的直接字段共 889 串、96 映射、235 布尔、108 数组、37 整数，其中 U249-01 增 14/4/2/1/0。

前序 56 组图含 224 对 223 的两组更正，逐格重取为 8502/5112/3390/5256，指定样本 2238/1462/776/1538。有多事件格。236–249 的 70 次具名取样为 6510 格；245 至 249 的全图比较分别为 128、504、448、504、432 格。另核 375 份有名原件、18354 个有尾窗和 8364 条前序引用。217 原裁定与 218 后纠正分别保留。

247 的 P6 作者 29/29/0、独审原报 29/28/1、正式子集 28/28/0。248 为 36/36/0 加一普通窗，249 为 22/22/0 加两普通窗。245 三项先空、后三 false，经 false/true/false 至三 true；246 先空、false 再 true；247 先空、false 再 true；248 为具名空数组。已复开 245 的七处原计量及 258820 微秒差、四对十二窗和 138 个首诊，246 的 25 个原出处，以及 247 两侧各 29 槽、33 个传播点、414 个有尾窗、53 个行内字节段及采纳窗。

249 作者冻账 142/1/99/242，独审后 143/1/99/243。250 作者冻账 143/1/100/244。本席增加两个文档首退，对 R249-01 续开，独审后 143/3/100/246。文档集合各自签署，独立于四数。

## 作者分次取样与本席检查


| 阶段 | 作者原生序/行 | 取样原件签 | 格数 |
| --- | --- | --- | --- |
| COMPARE | 271/272 | 05a247cb5171 | 432 |
| FIRST | 317/318 | 52bdbc7f9329 | 96 |
| D | 727/728 | 26126b1bbb44 | 96 |
| T | 763/764 | f8219376b847 | 96 |
| E | 796/797 | e0ace9b88709 | 96 |
| M | 823/824 | 30d318b531e9 | 96 |

本席从两图实物重开上表每一格的实际行、定义行、原值、停止原因、事件数和载荷短签，并同相应原生返回比对。首次比较 432 格，五份分时原件各 96 格，合计 912 格。M 冻结前重开其余五件的完整字节和尾行，之后另核六件。

P1 六件原字与本席公开口径检查。P2/P3 从实际宏、边界、原文围栏和版本核证。P4 核双探针与三句，P5 限固定文本与给值，P6 按真实分母计量。P7/P8 检查授权、具名首笔与账册，P10 逐键逐型，P11 覆盖六件与规约实读，P12 限阶段 2，P13 见各签。P9 静态子项 1/2/3/4/5/7/8/9/11/13。完整本地 P9、项目及脚本运行、预处理、编译、链接、Graphviz、VM、实机、真实 I/O、安全测试和密码分析均为 NOT_RUN。

## 逐笔六列原账

每行对应一个限定 ID。前 243 笔从 I249 逐行对回 AD249 及 D250 的本期消费；前期具名列保留首次署名、时间及前判，首次诊断来自 63 份首审的 138 笔、245–247 的 5 笔与 249 的 1 笔。技术行按首件原根、直接字段和有序判据实核。全表 246 笔。

| 限定 ID | 本期处置 | 前判及沿革 | 具名原签 | 首次原证及本期消费 | 本期实证和判据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持文档已闭 | 维持文档已闭。I249.L264／31ee5bbec553＝AD249.L349，I248.L294、I247.L255、I246.L288、I245.L280、I244.L221 | MYOS2-LEAD-002-CODEX-REVIEW-181，01a268c0-55bf-7612-96c7-f02098f66822，原件日期 2026-12-12 | OR181.L192／2644d8b50cdb，Blob 35ba6a779da5，末 31331478f485。D250.L1653／67632c52d122 | R181-01 C04 的独立区间量，OPEN。 固定首号 1048560 距独占上界 1048576 确有 16 个号位。合同要求第二路先判非零，再取有效量检验区间。初数为 0，两路都在数量。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持文档已闭 | 维持文档已闭。I249.L265／ff0cbcf086e0＝AD249.L350，I248.L295、I247.L256、I246.L289、I245.L281、I244.L222 | MYOS2-LEAD-002-CODEX-REVIEW-181，01a268c0-55bf-7612-96c7-f02098f66822，原件日期 2026-12-12 | OR181.L194／d519e98273f2，Blob 35ba6a779da5，末 31331478f485。D250.L1654／d6ee92a051c4 | R181-02 三处历史身份的原文定位，OPEN。 主件 L346、348、349 的三个全限定历史标识均与原件相符，现有正文范围也能复核历史重合。逐件按该主件自己的来源索引，三个头部行均未取。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持文档已闭 | 维持文档已闭。I249.L266／4d64a0cd7715＝AD249.L351，I248.L296、I247.L257、I246.L290、I245.L282、I244.L223 | MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-173，原件日期 2026-12-01 | OR173.L244–246／6dbe76ac132d，Blob a4396779acd4，末 2a547796978b。D250.L1655／b14ad51615ba | R173-01 · 宏展开、实参取值与分支返回 建议正式退回的范围是事实图与 DOT 中十五条值关系的类型，以及两条结果或返回边的分支条件。 合同 L66 要求两份表示区分源码调用、宏。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持文档已闭 | 维持文档已闭。I249.L267／68c1c5e09cd6＝AD249.L352，I248.L297、I247.L258、I246.L291、I245.L283、I244.L224 | MYOS2-LEAD-002-CODEX-REVIEW-174，01a2359d-6fe3-7010-aea0-b180af5f1488，原件日期 2026-12-02 | OR174.L243／aec66a272b0d，Blob 0adca1c82aec，末 14053aa00d42。D250.L1656／12c8c4b0d07b | R174-01 · 待证清单自身漏列两份类型来源。 244 L68 要求逐件来源表与实际消费路径相合，公约 L20 将 inputs_read 定义为实际读过的仓库路径。deferred。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持文档已闭 | 维持文档已闭。I249.L268／cd4602bc8c76＝AD249.L353，I248.L298、I247.L259、I246.L292、I245.L284、I244.L225 | MYOS2-LEAD-002-CODEX-REVIEW-175，01a235c7-23ca-79f1-bce1-39ef7a7256e7，原件日期 2026-12-02 | OR175.L257／f83df07467eb，Blob a4b8ad10abdf，末 b2ecab96bb19。D250.L1657／33986fbd6199 | R175-01 · 局部闰年标志漏写余数等零。 正文 L215 说标志在世纪内年非零时取其模 4，否则取世纪号模 4。事实件的图记录 L1517–1532 与 DOT L208–209 的。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持文档已闭 | 维持文档已闭。I249.L269／3dec3395dc68＝AD249.L354，I248.L299、I247.L260、I246.L293、I245.L285、I244.L226 | MYOS2-LEAD-002-CODEX-REVIEW-175，01a235c7-23ca-79f1-bce1-39ef7a7256e7，原件日期 2026-12-02 | OR175.L259／5b982096b2eb，Blob a4b8ad10abdf，末 b2ecab96bb19。D250.L1658／a0cdda96b407 | R175-02 · 年份重标的加数被记作控制边。 normalize.year_guard 在事实件 L1567–1575 和 DOT L214 都是 GUARD_CONTROL，标签。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持文档已闭 | 维持文档已闭。I249.L270／9c3ce5c7c4d7＝AD249.L355，I248.L300、I247.L261、I246.L294、I245.L286、I244.L227 | MYOS2-LEAD-002-CODEX-REVIEW-176，01a235f6-0bec-7360-90d9-df73018d2eab，原件日期 2026-12-02 | OR176.L220／0143815deb74，Blob faa7e197ef6c，末 8034b917bb36。D250.L1659／e1c92c3dd39e | R176-01 · 证据件的逐边提取记录缺字段值。 246 合同 L170、258 要求证据件记录从两种载体各自提取的五条旧边字段及复算差量。冻结的证据件 L598–615 给出字段名、每份。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持文档已闭 | 维持文档已闭。I249.L271／6545984b0b67＝AD249.L356，I248.L301、I247.L262、I246.L295、I245.L287、I244.L228 | MYOS2-LEAD-002-CODEX-REVIEW-176，01a235f6-0bec-7360-90d9-df73018d2eab，原件日期 2026-12-02 | OR176.L222／b20f3387abd8，Blob faa7e197ef6c，末 8034b917bb36。D250.L1660／f9db9b2b26b6 | R176-02 · 待证件的来源行段有两处缺口。 一处在 inherited_closed_items。该件 L360–369 点用 175 主审 L226–228 说明 R173-01。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持文档已闭 | 维持文档已闭。I249.L272／96356cb0f5a7＝AD249.L357，I248.L302、I247.L263、I246.L296、I245.L288、I244.L229 | MYOS2-LEAD-002-CODEX-REVIEW-179，01a26870-5035-7441-af14-55ae2a1d0aa5，原件日期 2026-12-12 | OR179.L193／27b00f6dd0ab，Blob 5b9b564cd19d，末 3e6b17149d33。D250.L1661／7669838d6559 | R179-01 主件承接了三项历史待证，缺逐项标识。 正文 L226 写“负值转换、负右移与活动工具链边界沿原条目”。同件的 review178 实际指向正确主审，L54–84 也可证 1。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持文档已闭 | 维持文档已闭。I249.L273／b72dc8177332＝AD249.L358，I248.L303、I247.L264、I246.L297、I245.L289、I244.L230 | MYOS2-LEAD-002-CODEX-REVIEW-179，01a26870-5035-7441-af14-55ae2a1d0aa5，原件日期 2026-12-12 | OR179.L195／9890ed8282d7，Blob 5b9b564cd19d，末 3e6b17149d33。D250.L1662／46956ed37ccc | R179-02 证据件的来源头缺少实际解析的两份图。 证据件 L637 明列取数文件，L670、695、720、747 的两侧文件名和示例行界都准确。该件 L13–30 的 inputs_r。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持文档已闭 | 维持文档已闭。I249.L274／d6f608ce085e＝AD249.L359，I248.L304、I247.L265、I246.L298、I245.L290、I244.L231 | MYOS2-LEAD-002-CODEX-REVIEW-183，01a2691e-6c7a-7d21-86ba-63306ad785cd，原件日期 2026-12-12 | OR183.L195–197／47c4e5449bd0，Blob 592bce451de7，末 5bfd99da3482。D250.L1663／0274b20ee175 | R183-01 通用边的行起始偏移与专例边的行号，OPEN k.guard_zero.value_expr 把 (x & 0x7f)2 命名为 row。对 K02 第四次解析的。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持文档已闭 | 维持文档已闭。I249.L275／4bb613877914＝AD249.L360，I248.L305、I247.L266、I246.L299、I245.L291、I244.L232 | MYOS2-LEAD-002-CODEX-REVIEW-184，01a26957-05e2-7752-aa6c-a0ec6fb35144，原件日期 2026-12-12 | OR184.L228／ba8038c65042，Blob 241be1c4ed04，末 f00c9dcdaac5。D250.L1664／ab10eed90b7d | R184-01，OPEN。 主件 L298–304 的末列和事实件 terminal_FG_BG_initial 在 L1864、1882、1900、1918、1934、1952、1970。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持文档已闭 | 维持文档已闭。I249.L276／44ae89bba58e＝AD249.L361，I248.L306、I247.L267、I246.L300、I245.L292、I244.L233 | MYOS2-LEAD-002-CODEX-REVIEW-184，01a26957-05e2-7752-aa6c-a0ec6fb35144，原件日期 2026-12-12 | OR184.L238／309ba8d25122，Blob 241be1c4ed04，末 f00c9dcdaac5。D250.L1665／faee1e3778b9 | R184-02，OPEN。 主件 L311 明说每个字形两色都写入。两图 t07.last_owner.condition 的英文把三次调用和两色合在一句，既可理解为三次合计，也容易被逐次。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持文档已闭 | 维持文档已闭。I249.L277／d9f2b0061b96＝AD249.L362，I248.L307、I247.L268、I246.L301、I245.L293、I244.L234 | MYOS2-LEAD-002-CODEX-REVIEW-185，01a26983-53ab-7113-8fae-b3f743afd342，原件日期 2026-12-12 | OR185.L262–264／103667144fc6，Blob acac50c0ae36，末 2d5376c481f9。D250.L1666／693cb9709a72 | R185-01 消费主表和证据摘录的两件缺少原位版本，OPEN 255 L315 要求每项输入在实际消费它的文件中给出仓库相对路径、固定版本、原物理行和用途。发表证据件 L704–712、7。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持文档已闭 | 维持文档已闭。I249.L278／03c7ea424383＝AD249.L363，I248.L308、I247.L269、I246.L302、I245.L294、I244.L235 | MYOS2-LEAD-002-CODEX-REVIEW-186，01a269b1-a947-7551-be95-1f7eb7f950cd，原件日期 2026-12-12 | OR186.L308–310／3828d51bb025，Blob 2da8cfcd5815，末 2cd8fceb5cca。D250.L1667／2de18723dfed | R186-01 证据正文取数段缺少主表版本入口，OPEN 合同 L330 要求在证据头部和实际读数段各自能定位主表及两图。证据头部 L525–553、611–639 已准确登记主表完整路径、。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持文档已闭 | 维持文档已闭。I249.L279／186acef4f4c8＝AD249.L364，I248.L309、I247.L270、I246.L303、I245.L295、I244.L236 | MYOS2-LEAD-002-CODEX-REVIEW-186，01a269b1-a947-7551-be95-1f7eb7f950cd，原件日期 2026-12-12 | OR186.L314–316／93f95bc5d0b8，Blob 2da8cfcd5815，末 2cd8fceb5cca。D250.L1668／5b749e0edb48 | R186-02 索引所列原行未覆盖其声明的三处导航，OPEN 索引 L438–458 的 M186 记录绑定了正确的主表和版本。其用途及 L736 的索引说明均列有“三处出处导航”。登记。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持文档已闭 | 维持文档已闭。I249.L280／c7d79d658b23＝AD249.L365，I248.L310、I247.L271、I246.L304、I245.L296、I244.L237 | MYOS2-LEAD-002-CODEX-REVIEW-187，01a269e0-a7dd-7bf1-a386-f262c0cb1e1b，原件日期 2026-12-12 | OR187.L206–208／0dee064b8889，Blob d8acff64ffe7，末 22b14ca9d2d8。D250.L1669／e27189ec8469 | R187-01 两张维护表的事实件原行 合同 L302 要求在主件相应表旁登记原行。主件 L308 给出 facts-and-boundaries.yaml 和 cases, tota。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持文档已闭 | 维持文档已闭。I249.L281／08266c92c21a＝AD249.L366，I248.L311、I247.L272、I246.L305、I245.L297、I244.L238 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | OR188.L251／340d89fd0581，Blob a3f3d9e92faf，末 21b879b66c71。D250.L1670／354c2b9d329e | R188-01 OPEN。证据件与索引遗漏图证据键表的取数行。 两件分别报告“未解证据键”为零。25 条边有 76 次引用，使用 13 个不同键。键的定义在事实件 evidence_inde。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持文档已闭 | 维持文档已闭。I249.L282／496a7d16760d＝AD249.L367，I248.L312、I247.L273、I246.L306、I245.L298、I244.L239 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | OR188.L255／5fbc4cbd9cff，Blob a3f3d9e92faf，末 21b879b66c71。D250.L1671／368658f94111 | R188-02 OPEN。两份历史来源的版本记录有值，读账漏列了提供这些值的原行。 本批延期件 L396–418 复用了 187 延期件头部的 A186 L137–149 和 Defer。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持文档已闭 | 维持文档已闭。I249.L283／b95c1580e8be＝AD249.L368，I248.L313、I247.L274、I246.L307、I245.L299、I244.L240 | MYOS2-LEAD-002-CODEX-REVIEW-188，01a26a0e-6e34-7b51-a745-1ab2ffef9412，原件日期 2026-12-12 | OR188.L259／399550f4bbdc，Blob a3f3d9e92faf，末 21b879b66c71。D250.L1672／860cba965959 | R188-03 OPEN。三条历史签闭把当时的判闭检查放在重开栏。 本批延期件 L340、350、360 延续 187 原文。R184-01 和 R184-02 两条，在 185 延期件 L6。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持文档已闭 | 维持文档已闭。I249.L284／2c31493e3cdb＝AD249.L369，I248.L314、I247.L275、I246.L308、I245.L300、I244.L241 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | OR190.L239／35c0d1313273，Blob 5c9b2e4223ce，末 9dca2792a0f9。D250.L1673／a972e23bfb7b | R190-01 OPEN。事实件的原字表示在两种实际读取器间有差异。 PyYAML 6.0.3 将 G02、G03、G04、G08 的 W117 读为字符串 0800，G05 读为字符串 00。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持文档已闭 | 维持文档已闭。I249.L285／4bd8638ebe5f＝AD249.L370，I248.L315、I247.L276、I246.L309、I245.L301、I244.L242 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | OR190.L243／ee80a424f084，Blob 5c9b2e4223ce，末 9dca2792a0f9。D250.L1674／6fb090e023e6 | R190-02 OPEN。证据键 C_ID 的用途把调用写为“三个参数”。 实际语句的四个实参按序为 dev、&tf、(void )id、SECTOR_SIZE。事实命令表和图边保留了原语句。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持文档已闭 | 维持文档已闭。I249.L286／cb558e7ca370＝AD249.L371，I248.L316、I247.L277、I246.L310、I245.L302、I244.L243 | MYOS2-LEAD-002-CODEX-REVIEW-190，01a26a65-68bf-7fe1-8771-9bab23abefda，原件日期 2026-12-12 | OR190.L247／770699ad6b2a，Blob 5c9b2e4223ce，末 9dca2792a0f9。D250.L1675／e96d975cfc80 | R190-03 OPEN。索引的两项具名取数区间缺少所称数据。 第一项在索引 L94–95 将“六件规格、独审核法和发表回读边界”一并指向合同 L259–270。该段含发表规定，独立截取后六个。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持文档已闭 | 维持文档已闭。I249.L287／a509ce716e7c＝AD249.L372，I248.L317、I247.L278、I246.L311、I245.L303、I244.L244 | MYOS2-LEAD-002-CODEX-REVIEW-191，01a26f2c-6447-7380-8146-0994b018ce37，原件日期 2026-12-13 | OR191.L263／a8f5ccd426d9，Blob 293a5dd82c8a，末 3b0a40c3390c。D250.L1676／0e7219106b5d | R191-01 OPEN。本批索引对双图版本的取数入口缺失版本行。 MANIFEST.md L184 的来源登记和 L743 的正文入口均将“双图实测版本、取数范围及示例边”指向 evi。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持文档已闭 | 维持文档已闭。I249.L288／3bd4a58d8f0f＝AD249.L373，I248.L318、I247.L279、I246.L312、I245.L304、I244.L245 | MYOS2-LEAD-002-CODEX-REVIEW-191，01a26f2c-6447-7380-8146-0994b018ce37，原件日期 2026-12-13 | OR191.L267／1408b3e48fef，Blob 293a5dd82c8a，末 3b0a40c3390c。D250.L1677／4dcc6ffbd3d1 | R191-02 OPEN。本批事实件把七个不同源码区间的用途登记为同一组数据。 facts-and-boundaries.yaml L198–201、L261–262、L277 的七条。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持文档已闭 | 维持文档已闭。I249.L289／8bcd749af8ac＝AD249.L374，I248.L319、I247.L280、I246.L313、I245.L305、I244.L246 | MYOS2-LEAD-002-CODEX-REVIEW-192，01a26f69-5f9c-7860-a97c-b8207344094a，原件日期 2026-12-13 | OR192.L268／aab82aa92b57，Blob a2be7b9cf7eb，末 4a7cd33becda。D250.L1678／a9f18b0718ba | R192-01 OPEN。索引把四条具体取数用途登记到单行标题、输入或部分计数。 本席分别从 input_versions..uses 和索引 L1419–1423 表内尝试，只裁取所登。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持文档已闭 | 维持文档已闭。I249.L290／67d1b50ac483＝AD249.L375，I248.L320、I247.L281、I246.L314、I245.L306、I244.L247 | MYOS2-LEAD-002-CODEX-REVIEW-192，01a26f69-5f9c-7860-a97c-b8207344094a，原件日期 2026-12-13 | OR192.L279／06f0c3cdbc7f，Blob a2be7b9cf7eb，末 4a7cd33becda。D250.L1679／1b49c5456d5c | R192-02 OPEN。作者的正文链接复核少计了证据 L1498 的第二个链接。 作者冻结自检短摘要为 cfa956678f68，索引、主表、证据所报链接数为 83、67、159。本席以。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持文档已闭 | 维持文档已闭。I249.L291／53a32f8a5aa7＝AD249.L376，I248.L321、I247.L282、I246.L315、I245.L307、I244.L248 | MYOS2-LEAD-002-CODEX-REVIEW-193，01a26f9d-59ae-7452-b80a-e823c05e2214，原件日期 2026-12-13 | OR193.L264／6eddc732473b，Blob ad3a61f8b018，末 3faaedaa2c6d。D250.L1680／f3e8c2af1280 | R193-01 OPEN。 全 ID 为 。两图的 CAPACITY 键和证据的低阈值样例都把“选 W。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持文档已闭 | 维持文档已闭。I249.L292／583af1fe3225＝AD249.L377，I248.L322、I247.L283、I246.L316、I245.L308、I244.L249 | MYOS2-LEAD-002-CODEX-REVIEW-194，01a26fcd-55f3-7f20-8346-2abc908003e7，原件日期 2026-12-13 | OR194.L255／0aceca4ee197，Blob 6a34321756c6，末 873efd308737。D250.L1681／758e4b230799 | R194-01 OPEN。 完整 ID 为 。194 证据头 input_version。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持文档已闭 | 维持文档已闭。I249.L293／2608acfe7c44＝AD249.L378，I248.L323、I247.L284、I246.L317、I245.L309、I244.L250 | MYOS2-LEAD-002-CODEX-REVIEW-194，01a26fcd-55f3-7f20-8346-2abc908003e7，原件日期 2026-12-13 | OR194.L259／ae2d3adaa11c，Blob 6a34321756c6，末 873efd308737。D250.L1682／0e0b7492e49a | R194-02 OPEN。 完整 ID 为 。264 L638 要求“事实件和主表保留三。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持文档已闭 | 维持文档已闭。I249.L294／a92201e7907f＝AD249.L379，I248.L324、I247.L285、I246.L318、I245.L310、I244.L251 | MYOS2-LEAD-002-CODEX-REVIEW-195，01a27003-8a57-7c43-a6d6-c8528b55a03d，原件日期 2026-12-13 | OR195.L294／c619a0a8b31a，Blob 38d8dbf8de5a，末 656c67717d43。D250.L1683／810670e3d11c | OPEN。 五件内共有 14 处活动来源登记把具体字号归给只含符号的函数行段。OR。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持文档已闭 | 维持文档已闭。I249.L295／e0358d13ba70＝AD249.L380，I248.L325、I247.L286、I246.L319、I245.L311、I244.L252 | MYOS2-LEAD-002-CODEX-REVIEW-195，01a27003-8a57-7c43-a6d6-c8528b55a03d，原件日期 2026-12-13 | OR195.L306／4eea4d1e264f，Blob 38d8dbf8de5a，末 656c67717d43。D250.L1684／2fb8c814486a | OPEN。 事实件 L64 的 source_uses.graph_fields.d。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持文档已闭 | 维持文档已闭。I249.L296／f8f90fac26e2＝AD249.L381，I248.L326、I247.L287、I246.L320、I245.L312、I244.L253 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | OR196.L289／7a151b149eee，Blob 8c744286ab5f，末 340292cf5f79。D250.L1685／6e75ab116167 | OPEN。 索引 L41–55、延期件 L33 和证据件 L34 共 17 笔规范版本登记。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持文档已闭 | 维持文档已闭。I249.L297／5a0dab8ace28＝AD249.L382，I248.L327、I247.L288、I246.L321、I245.L313、I244.L254 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | OR196.L313／5f0f6d86a26b，Blob 8c744286ab5f，末 340292cf5f79。D250.L1686／f8914e5a80bc | OPEN。 延期件 L57 的 adopted_closures.data 把两个带。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持文档已闭 | 维持文档已闭。I249.L298／932318c6aba8＝AD249.L383，I248.L328、I247.L289、I246.L322、I245.L314、I244.L255 | MYOS2-LEAD-002-CODEX-REVIEW-196，01a27459-d5c3-7740-8624-20601ec38321，原件日期 2026-12-14 | OR196.L315／8534fba0b001，Blob 8c744286ab5f，末 340292cf5f79。D250.L1687／c608b1a0e267 | OPEN。 主表 L182 的 body_108.data 同时声称旧范围指向函数以及。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持文档已闭 | 维持文档已闭。I249.L299／bc427f11d2e0＝AD249.L384，I248.L329、I247.L290、I246.L323、I245.L315、I244.L256 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | OR197.L228／b02dc2a4692c，Blob 7ed0cf7a9c5f，末 40ad56cc8ceb。D250.L1688／0b71de584282 | OPEN。六件的阶段和发表实例。 六件各自的 author_scope 写入 phase=2，唯一取。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持文档已闭 | 维持文档已闭。I249.L300／3c25569babd1＝AD249.L385，I248.L330、I247.L291、I246.L324、I245.L316、I244.L257 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | OR197.L230／9828cfdc55eb，Blob 7ed0cf7a9c5f，末 40ad56cc8ceb。D250.L1689／a4df8b7db39f | OPEN。索引三笔历史状态的直接出处。 索引 L63 的 actual_contract 写入 D0。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持文档已闭 | 维持文档已闭。I249.L301／df5395608de1＝AD249.L386，I248.L331、I247.L292、I246.L325、I245.L317、I244.L258 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | OR197.L232／4e27f3507e26，Blob 7ed0cf7a9c5f，末 40ad56cc8ceb。D250.L1690／38e93c7b4498 | OPEN。两笔本轮 P6 实测值的出处。 索引 P03_P6 与证据件 measured_P6 的。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持文档已闭 | 维持文档已闭。I249.L302／907b115b01b4＝AD249.L387，I248.L332、I247.L293、I246.L326、I245.L318、I244.L259 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | OR197.L234／446f578ce899，Blob 7ed0cf7a9c5f，末 40ad56cc8ceb。D250.L1691／a43d1f09466d | OPEN。索引第 11 次正文链接缺少双图取数。 索引 L376 的标签为“五个源码短窗及独立图取数。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持文档已闭 | 维持文档已闭。I249.L303／136d1a65f258＝AD249.L388，I248.L333、I247.L294、I246.L327、I245.L319、I244.L260 | MYOS2-LEAD-002-CODEX-REVIEW-197，01a2748b-fad1-7221-8aff-01d774b53b07，原件日期 2026-12-14 | OR197.L236／e3d3042929af，Blob 7ed0cf7a9c5f，末 40ad56cc8ceb。D250.L1692／117f1e4f3618 | OPEN。U197-01 的题域、已知结果和重开条件。 延期件 L252 的 premises 保存。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持文档已闭 | 维持文档已闭。I249.L304／5cb3f4026d60＝AD249.L389，I248.L334、I247.L295、I246.L328、I245.L320、I244.L261 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | OR198.L266／5fc3247752f4，Blob 18f5b80a8c95，末 d9b93e67ea72。D250.L1693／bab4d8b62f70 | OPEN。主表首段的类型与逐位实数出处。 主表 L349 的第 1 个链接“定型与全域实数”仅到事实件。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持文档已闭 | 维持文档已闭。I249.L305／aa034fb44e9d＝AD249.L390，I248.L335、I247.L296、I246.L329、I245.L321、I244.L262 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | OR198.L268／556d6ecfc2ee，Blob 18f5b80a8c95，末 d9b93e67ea72。D250.L1694／9bef04e64932 | OPEN。事实件 B 路五个分区的源码依据。 B_FF、B_BUSY、B_DRQ、B_DEV、B_ZER。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持文档已闭 | 维持文档已闭。I249.L306／57b83883487a＝AD249.L391，I248.L336、I247.L297、I246.L330、I245.L322、I244.L263 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | OR198.L270／962c9803f48a，Blob 18f5b80a8c95，末 d9b93e67ea72。D250.L1695／3971201abbe6 | 原诊断涉及前批索引的回读时点和计数。本席直接按同版原窗及末签复核，公开保留原窗识别信息。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持文档已闭 | 维持文档已闭。I249.L307／a611b7f18c5e＝AD249.L392，I248.L337、I247.L298、I246.L331、I245.L323、I244.L264 | MYOS2-LEAD-002-CODEX-REVIEW-198，01a274c4-dbc2-7223-9015-50c1890aca9d，原件日期 2026-12-14 | OR198.L272／368d6258130e，Blob 18f5b80a8c95，末 d9b93e67ea72。D250.L1696／9323e6ca2725 | OPEN。四件对 libata.h 的原署登记。 主表 L31、事实 L30、DOT L32、证据 L3。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持文档已闭 | 维持文档已闭。I249.L308／1af1e7d78c2e＝AD249.L393，I248.L338、I247.L299、I246.L332、I245.L324、I244.L265 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | OR199.L251／19fc0df4c88a，Blob c3d3ef903e06，末 ebaf6bc75761。D250.L1697／42b72fcf47f6 | OPEN。六件的两种 master 来源。 六件的 phase_and_pin 分别位于索引 L94、主。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持文档已闭 | 维持文档已闭。I249.L309／654f2cd3304f＝AD249.L394，I248.L339、I247.L300、I246.L333、I245.L325、I244.L266 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | OR199.L253／4bedbf211227，Blob c3d3ef903e06，末 ebaf6bc75761。D250.L1698／bf543bd74b4d | OPEN。索引的合同授权窗与条件式累计。 索引 L147 的 C269_RELEASE_IDENTITY。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持文档已闭 | 维持文档已闭。I249.L310／c1d3933c58b2＝AD249.L395，I248.L340、I247.L301、I246.L334、I245.L326、I244.L267 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | OR199.L255／d36c5c539f34，Blob c3d3ef903e06，末 ebaf6bc75761。D250.L1699／a72897071db4 | OPEN。索引首次 G00 的四树、PR 状态与三个标记。 L238 及 L280–292 给四个树短号。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持文档已闭 | 维持文档已闭。I249.L311／28b22b47f9e2＝AD249.L396，I248.L341、I247.L302、I246.L335、I245.L327、I244.L268 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | OR199.L257／4a9f6234642b，Blob c3d3ef903e06，末 ebaf6bc75761。D250.L1700／bc12dad6d6bd | OPEN。索引的延期明细及两图取数。 索引 L274 第 14 个可见链接“逐条延期与实际账组”经 L1。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持文档已闭 | 维持文档已闭。I249.L312／929a1193e6fd＝AD249.L397，I248.L342、I247.L303、I246.L336、I245.L328、I244.L269 | MYOS2-LEAD-002-CODEX-REVIEW-199，01a27504-9368-78f2-941d-2faac1e90976，原件日期 2026-12-14 | OR199.L259／c384d04ec58e，Blob c3d3ef903e06，末 ebaf6bc75761。D250.L1701／15aab079787b | OPEN。主表和延期件消费同批成品的版本与物理行。 主表 L150–155 的六个 RESULT 键和延。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持文档已闭 | 维持文档已闭。I249.L313／211fc81cc3b1＝AD249.L398，I248.L343、I247.L304、I246.L337、I245.L329、I244.L270 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | OR200.L233／d9d6df141e07，Blob 9371b610718c，末 30038388e512。D250.L1702／aefda41388a2 | OPEN。两路槽位的字段说明。 事实 L55 的 source_slot 说明把字面原表达式和定义行都归入。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持文档已闭 | 维持文档已闭。I249.L314／c2200e998bf1＝AD249.L399，I248.L344、I247.L305、I246.L338、I245.L330、I244.L271 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | OR200.L235／705bfad82f4c，Blob 9371b610718c，末 30038388e512。D250.L1703／50beae45e7d3 | OPEN。索引实测 P6 的依据。 索引 L48 记录正确的 0，L49 的 P6_basis 只。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持文档已闭 | 维持文档已闭。I249.L315／4596b3b8f12d＝AD249.L400，I248.L345、I247.L306、I246.L339、I245.L331、I244.L272 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | OR200.L237／63295df35f57，Blob 9371b610718c，末 30038388e512。D250.L1704／4517dba248ec | OPEN。作者实读账的原笔。 索引 L50 的 personal_guidance 给出 read-led。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持文档已闭 | 维持文档已闭。I249.L316／53f31dba9398＝AD249.L401，I248.L346、I247.L307、I246.L340、I245.L332、I244.L273 | MYOS2-LEAD-002-CODEX-REVIEW-200，01a2753b-2e7b-7a52-a445-60eeeda75e12，原件日期 2026-12-15 | OR200.L239／f7e70c22ec6f，Blob 9371b610718c，末 30038388e512。D250.L1705／b0cd4dbda714 | OPEN。Q1、Q2 说明中返回类型的出处。 证据 L64、74 除算术和返回动作外还声明 unsigne。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持文档已闭 | 维持文档已闭。I249.L317／6ccb2ab4a08b＝AD249.L402，I248.L347、I247.L308、I246.L341、I245.L333、I244.L274 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | OR201.L231／57aae903829b，Blob 6be8f1f700b3，末 cfc2c26da74e。D250.L1706／54090e9cbbbb | 1.  OPEN。 事实 L29 以“域外各字段为空”说明两路窄入口，L32 泛述每入口的推导。实物 C11。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持文档已闭 | 维持文档已闭。I249.L318／b5896896b152＝AD249.L403，I248.L348、I247.L309、I246.L342、I245.L334、I244.L275 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | OR201.L232／d7aacfdbccdd，Blob 6be8f1f700b3，末 cfc2c26da74e。D250.L1707／22bd847f0d79 | 2.  OPEN。 主表 L228 报告 K 外层及内层取真、V 外层取假。该段可见合同链接 L358–36。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持文档已闭 | 维持文档已闭。I249.L319／a27cb6b8200b＝AD249.L404，I248.L349、I247.L310、I246.L343、I245.L335、I244.L276 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | OR201.L233／e875bbd4dd30，Blob 6be8f1f700b3，末 cfc2c26da74e。D250.L1708／6db24d48f347 | 3.  OPEN。 索引 L36 的 first_G00 和 L39 的 personal_guidance。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持文档已闭 | 维持文档已闭。I249.L320／7d68fe4702ea＝AD249.L405，I248.L350、I247.L311、I246.L344、I245.L336、I244.L277 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | OR201.L234／79b10483344c，Blob 6be8f1f700b3，末 cfc2c26da74e。D250.L1709／b59ee96a52be | 4.  OPEN。 主表 L39、事实 L47、延期 L36 对实际消费点 slab_common.c。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持文档已闭 | 维持文档已闭。I249.L321／3232bc10351b＝AD249.L406，I248.L351、I247.L312、I246.L345、I245.L337、I244.L278 | MYOS2-LEAD-002-CODEX-REVIEW-201，01a277ce-2241-7f71-bf0a-d403b175abce，原件日期 2026-12-15 | OR201.L235／be9e03c2b5d6，Blob 6be8f1f700b3，末 cfc2c26da74e。D250.L1710／080379787787 | 5.  OPEN。 事实的 11 个 KLOG 案均把整个 ilog2 宏结果记作 int。以 P04。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持文档已闭 | 维持文档已闭。I249.L322／645bfe7b28eb＝AD249.L407，I248.L352、I247.L313、I246.L346、I245.L338、I244.L279 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | OR202.L264／4b134f3834d2，Blob ef0476943f59，末 8acf2a6372a0。D250.L1711／8ed40aeae497 | 1.  OPEN。 成品事实图的 case_field 使用 source_A.extended_。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持文档已闭 | 维持文档已闭。I249.L323／1dad9dc04bb0＝AD249.L408，I248.L353、I247.L314、I246.L347、I245.L339、I244.L280 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | OR202.L265／6af74244276b，Blob ef0476943f59，末 8acf2a6372a0。D250.L1712／758fd6705127 | 2.  OPEN。 索引 L158 用“原账与重开条件”指向延期 L30，且本件 L50 的 curre。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持文档已闭 | 维持文档已闭。I249.L324／8499e2e7d583＝AD249.L409，I248.L354、I247.L315、I246.L348、I245.L340、I244.L281 | MYOS2-LEAD-002-CODEX-REVIEW-202，01a2780d-73f5-7270-b39c-360f2ad25f71，原件日期 2026-12-15 | OR202.L266／e04a468f53a0，Blob ef0476943f59，末 8acf2a6372a0。D250.L1713／f7c453b4ad00 | 3.  OPEN。 DOT 的 brand_cases.original_words_seeds_an。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持文档已闭 | 维持文档已闭。I249.L325／1b0dd533ea66＝AD249.L410，I248.L355、I247.L316、I246.L349、I245.L341、I244.L282 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | OR203.L265／b33eaca2c8a9，Blob 011774eefa07，末 a1b9cfeac7a4。D250.L1714／739cfdebefb4 | 1.  OPEN。 F203 L74 的 /5 和 L82 的 /c。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持文档已闭 | 维持文档已闭。I249.L326／124968405290＝AD249.L411，I248.L356、I247.L317、I246.L350、I245.L342、I244.L283 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | OR203.L266／cb4debd6c601，Blob 011774eefa07，末 a1b9cfeac7a4。D250.L1715／b2226ada397e | 2.  OPEN。 索引 L38、L40 使用首次 G00 的四 tree/非树数、。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持文档已闭 | 维持文档已闭。I249.L327／79008a252f2c＝AD249.L412，I248.L357、I247.L318、I246.L351、I245.L343、I244.L284 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | OR203.L267／af2795739b19，Blob 011774eefa07，末 a1b9cfeac7a4。D250.L1716／7c803c6a56ba | 3.  OPEN。 I203 L42 的 /counts_from_frozen_artifacts/hu。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持文档已闭 | 维持文档已闭。I249.L328／49c02a1d33b1＝AD249.L413，I248.L358、I247.L319、I246.L352、I245.L344、I244.L285 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | OR203.L268／67becfce931b，Blob 011774eefa07，末 a1b9cfeac7a4。D250.L1717／76496bed624d | 4.  OPEN。 D203 L152 的 /ordinary_。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持文档已闭 | 维持文档已闭。I249.L329／1a1f8185552d＝AD249.L414，I248.L359、I247.L320、I246.L353、I245.L345、I244.L286 | MYOS2-LEAD-002-CODEX-REVIEW-203，01a27848-459e-7531-8729-f056a4824803，原件日期 2026-12-15 | OR203.L269／a67025239f9b，Blob 011774eefa07，末 a1b9cfeac7a4。D250.L1718／30d357da9150 | 5.  OPEN。 主表 L30、事实件 L29、证据件 L30 的 /source_versions/F。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持文档已闭 | 维持文档已闭。I249.L330／a7505c024442＝AD249.L415，I248.L360、I247.L321、I246.L354、I245.L346、I244.L287 | MYOS2-LEAD-002-CODEX-REVIEW-204，01a2788d-d435-7351-be26-848a5491338e，原件日期 2026-12-15 | OR204.L207／c90f6cc0bd63，Blob c3b0f8cdbf09，末 1e00c1cbc889。D250.L1719／27c5a28b7f36 | OPEN，签署人 MYOS2-LEAD-002-CODEX-REVIEW-204。 证据件 L34。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持文档已闭 | 维持文档已闭。I249.L331／08155097cf84＝AD249.L416，I248.L361、I247.L322、I246.L355、I245.L347、I244.L288 | MYOS2-LEAD-002-CODEX-REVIEW-205，01a278cd-8f9a-7543-be37-4a50658e4211，2026-12-15T16:44:53+08:00 | OR205.L285／fc8014fa84b9，Blob 3c65bd5eecca，末 8d666c000e53。D250.L1720／dc8797960454 | OPEN。275 L362 要求每件给实际使用的固定源、版本、行段、含行尾摘要及用途。H L69 引用 i。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持文档已闭 | 维持文档已闭。I249.L332／60010536a56c＝AD249.L417，I248.L362、I247.L323、I246.L356、I245.L348、I244.L289 | MYOS2-LEAD-002-CODEX-REVIEW-205，01a278cd-8f9a-7543-be37-4a50658e4211，2026-12-15T16:44:53+08:00 | OR205.L303／5066e4cd8fba，Blob 3c65bd5eecca，末 8d666c000e53。D250.L1721／7a804732545e | OPEN。D205 L45–52 的 state_at_204_freeze 八处均写 CLOSED。各行。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证。I249.L333／a960c2b459ff＝AD249.L418，I248.L363、I247.L324、I246.L357、I245.L349、I244.L290 | MYOS2-LEAD-002-CODEX-EXEC-34，01a23590-9951-73b0-94e8-20bd5c556891，原件日期 2026-12-02 | OD174@b1399c949365 L51–67／56456540ca82，Blob c81b9a45724b，末 478748cc5580。D250.L1722／b8ce2efa11b5 | BCD 常量、活动头和链接产物给数码解释。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 premises、unknown、reopen_when。 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证。I249.L334／89355bd07b8a＝AD249.L419，I248.L364、I247.L325、I246.L358、I245.L350、I244.L291 | MYOS2-LEAD-002-CODEX-EXEC-34，01a23590-9951-73b0-94e8-20bd5c556891，原件日期 2026-12-02 | OD174@b1399c949365 L68–82／4777fd42503f，Blob c81b9a45724b，末 478748cc5580。D250.L1723／86c945091e57 | RTC 日历编码、运行模式与越域输入属于时钟读者。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 premises、unknown、reopen_when。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证。I249.L335／448e13ac2c3e＝AD249.L420，I248.L365、I247.L326、I246.L359、I245.L351、I244.L292 | MYOS2-LEAD-002-CODEX-EXEC-35，01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76，原件日期 2026-12-02 | OD175@3221fd6694e9 L527–546／f9ae19f9c959，Blob a66a6c581707，末 8a370276a061。D250.L1724／3044cf4d2edc | 时钟正秒转换的活动声明、产物与公历字段。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证。I249.L336／a165e358d766＝AD249.L421，I248.L366、I247.L327、I246.L360、I245.L352、I244.L293 | MYOS2-LEAD-002-CODEX-EXEC-35，01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76，原件日期 2026-12-02 | OD175@3221fd6694e9 L547–562／c29f337548a2，Blob a66a6c581707，末 8a370276a061。D250.L1725／035af48f379e | 负秒、年代、时区和 RTC 三者来自日历采样。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 premises、unknown、reopen_when。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证。I249.L337／07b976f460c0＝AD249.L422，I248.L367、I247.L328、I246.L361、I245.L353、I244.L294 | MYOS2-LEAD-002-CODEX-EXEC-36，01a235e6-b118-7e41-bbda-3a254d9d0298，原件日期 2026-12-02 | OD176@bebc77514916 L474–493／81d43d608ab2，Blob 77c1375c5c4a，末 bb64da2216b6。D250.L1726／877c3352eae3 | 宽乘联合体的有效声明和高低字来自目标 ABI。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 premises、unknown、reopen_when。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证。I249.L338／38d53e916aa1＝AD249.L423，I248.L368、I247.L329、I246.L362、I245.L354、I244.L295 | MYOS2-LEAD-002-CODEX-EXEC-36，01a235e6-b118-7e41-bbda-3a254d9d0298，原件日期 2026-12-02 | OD176@bebc77514916 L494–508／3cbbccd83692，Blob 77c1375c5c4a，末 bb64da2216b6。D250.L1727／93a2838e326b | 有符号缩放实参和除数来自整数调用。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 premises、unknown、reopen_when。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证。I249.L339／d62fc2964e2a＝AD249.L424，I248.L369、I247.L330、I246.L363、I245.L355、I244.L296 | MYOS2-LEAD-002-CODEX-EXEC-37，01a23612-48c1-77f3-b65f-7003f448af23，原件日期 2026-12-02 | OD177@b96fa017a84c L841–875／1adf4dc58399，Blob 49c4f06742a6，末 bb64da2216b6。D250.L1728／cc68590857dc | 整数取整宏展开与有效类型是表达式证据。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证。I249.L340／fdb97dbba03d＝AD249.L425，I248.L370、I247.L331、I246.L364、I245.L356、I244.L297 | MYOS2-LEAD-002-CODEX-EXEC-37，01a23612-48c1-77f3-b65f-7003f448af23，原件日期 2026-12-02 | OD177@b96fa017a84c L876–898／9202cfcf5af9，Blob 49c4f06742a6，末 bb64da2216b6。D250.L1729／d30377d57b89 | 负输入、零步长及副作用限定在原倍数取整调用。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证。I249.L341／d85a6b3a6106＝AD249.L426，I248.L371、I247.L332、I246.L365、I245.L357、I244.L298 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | OD178@44222d7c168a L472–506／588cf47ee207，Blob c55110b0bba0，末 bb64da2216b6。D250.L1730／df1a497639de | 循环移位宏和 typedef 的有效机器位宽。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证。I249.L342／b0701bfed03c＝AD249.L427，I248.L372、I247.L333、I246.L366、I245.L358、I244.L299 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | OD178@44222d7c168a L507–540／a8b895ad6c59，Blob c55110b0bba0，末 bb64da2216b6。D250.L1731／ee9b66fe0e3a | 同宽有符号转换的实参和产物语义。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证。I249.L343／07b9963f133c＝AD249.L428，I248.L373、I247.L334、I246.L367、I245.L359、I244.L300 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | OD178@44222d7c168a L541–569／8cabcfcb68b4，Blob c55110b0bba0，末 bb64da2216b6。D250.L1732／d640c2ab54bd | 负操作数右移对应实现选择，本题页掩码均为非负。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证。I249.L344／0529466dc472＝AD249.L429，I248.L374、I247.L335、I246.L368、I245.L360、I244.L301 | MYOS2-LEAD-002-CODEX-EXEC-38，01a23639-a227-7320-9459-f05642214ed4，原件日期 2026-12-02 | OD178@44222d7c168a L570–602／8660d3953c3f，Blob c55110b0bba0，末 bb64da2216b6。D250.L1733／68eddc0b6700 | 位旋转位序和副作用与 VF 序号的总数/启用数守卫分离。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证。I249.L345／8f4d01f9cf65＝AD249.L430，I248.L375、I247.L336、I246.L369、I245.L361、I244.L302 | MYOS2-LEAD-002-CODEX-EXEC-39，01a2685f-f88e-7f10-aaee-c57338b7867a，原件日期 2026-12-12 | OD179@6ffe327fdab7 L733–773／b693c5f7f138，Blob 0366cee79d7c，末 fddd5274ad36。D250.L1734／2e59dc424979 | GUID 的 GNU 属性、字节对齐和布局。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证。I249.L346／068db4a891b3＝AD249.L431，I248.L376、I247.L337、I246.L370、I245.L362、I244.L303 | MYOS2-LEAD-002-CODEX-EXEC-39，01a2685f-f88e-7f10-aaee-c57338b7867a，原件日期 2026-12-12 | OD179@6ffe327fdab7 L774–814／731c3e534b2f，Blob 0366cee79d7c，末 fddd5274ad36。D250.L1735／21e31d377abe | 固件/分区 GUID 的高低字段及盘面消费者。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证。I249.L347／80111e466a2e＝AD249.L432，I248.L377、I247.L338、I246.L371、I245.L363、I244.L304 | MYOS2-LEAD-002-CODEX-EXEC-40，01a26888-461a-78c2-95af-461bf6baf941，原件日期 2026-12-12 | OD180@341c0ed276d6 L507–545／697552d90a76，Blob 441fb44a45b7，末 daa5e413dace。D250.L1736／301ea3ae5872 | ELF 文件头和编译布局。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证。I249.L348／559d1d90b8aa＝AD249.L433，I248.L378、I247.L339、I246.L372、I245.L364、I244.L305 | MYOS2-LEAD-002-CODEX-EXEC-40，01a26888-461a-78c2-95af-461bf6baf941，原件日期 2026-12-12 | OD180@341c0ed276d6 L546–568／26e503ca2de4，Blob 441fb44a45b7，末 daa5e413dace。D250.L1737／ab63309c5c39 | ELF 符号、装载及重定位消费者。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证。I249.L349／9ae6a4c5c104＝AD249.L434，I248.L379、I247.L340、I246.L373、I245.L365、I244.L306 | MYOS2-LEAD-002-CODEX-EXEC-41，01a268ad-2a8f-7441-9297-72e9daa2e2fb，原件日期 2026-12-12 | OD181@f604678d9ef1 L799–853／1ec50249dd4a，Blob 3dc3a8a1770b，末 a09ed6e7c3fb。D250.L1738／6d0a293529bd | 设备节点 dev_t 的主次号和活动 ABI。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证。I249.L350／72b6575104e2＝AD249.L435，I248.L380、I247.L341、I246.L374、I245.L366、I244.L307 | MYOS2-LEAD-002-CODEX-EXEC-41，01a268ad-2a8f-7441-9297-72e9daa2e2fb，原件日期 2026-12-12 | OD181@f604678d9ef1 L854–904／589d566503fe，Blob 3dc3a8a1770b，末 a09ed6e7c3fb。D250.L1739／02cb70590b97 | 磁盘分区注册及节点回调。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证。I249.L351／5efe8f8daaaa＝AD249.L436，I248.L381、I247.L342、I246.L375、I245.L367、I244.L308 | MYOS2-LEAD-002-CODEX-EXEC-42，01a268e0-ba91-7372-9b1c-cea516557d67，原件日期 2026-12-12 | OD182@792c5000c8c5 L777–793／2b2c5cde6d76，Blob e4507e5d6c53，末 67ab0ab57311。D250.L1740／bbb20de7cc91 | PCI 类分派的活动构建单元和类型依据止于旧类分派；没有同一 PF 的实际配置读取绑定。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证。I249.L352／8b11550b736f＝AD249.L437，I248.L382、I247.L343、I246.L376、I245.L368、I244.L309 | MYOS2-LEAD-002-CODEX-EXEC-42，01a268e0-ba91-7372-9b1c-cea516557d67，原件日期 2026-12-12 | OD182@792c5000c8c5 L794–809／111b38787c92，Blob e4507e5d6c53，末 67ab0ab57311。D250.L1741／fd62b02bd094 | Vendor/Header Type/类码和分类去向。 同一 PF 与观察视图绑定后可共用。BDF 和该次基础配置取数的调用身份。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证。I249.L353／b19dc827a7eb＝AD249.L438，I248.L383、I247.L344、I246.L377、I245.L369、I244.L310 | MYOS2-LEAD-002-CODEX-EXEC-43，01a2690d-4b78-7e51-9a1c-1844ed3d55d6，原件日期 2026-12-12 | OD183@e6afac9fce0a L736–754／416366a97e86，Blob e9a32ec83af6，末 67ab0ab57311。D250.L1742／43bad2fd0465 | 键盘码表及有效字符集。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证。I249.L354／5d26894e6998＝AD249.L439，I248.L384、I247.L345、I246.L378、I245.L370、I244.L311 | MYOS2-LEAD-002-CODEX-EXEC-43，01a2690d-4b78-7e51-9a1c-1844ed3d55d6，原件日期 2026-12-12 | OD183@e6afac9fce0a L755–770／f4db8f7a5d4a，Blob e9a32ec83af6，末 67ab0ab57311。D250.L1743／0340b2d15020 | 键盘 IRQ、队列读者与用户复制。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证。I249.L355／5a5f4cf08136＝AD249.L440，I248.L385、I247.L346、I246.L379、I245.L371、I244.L312 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | OD184@2c5f2b3a0c4c L1088–1098／f067e1e05d03，Blob 54639bb4ce70，末 67ab0ab57311。D250.L1744／f39161b77433 | 终端字符与字形对象的活动布局。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证。I249.L356／028a854ec9b5＝AD249.L441，I248.L386、I247.L347、I246.L380、I245.L372、I244.L313 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | OD184@2c5f2b3a0c4c L1099–1109／ecd7329838b4，Blob 54639bb4ce70，末 67ab0ab57311。D250.L1745／d9ef50459523 | TTY 字符投递顺序、线程和格式化内容。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证。I249.L357／69fea86b57ce＝AD249.L442，I248.L387、I247.L348、I246.L381、I245.L373、I244.L314 | MYOS2-LEAD-002-CODEX-EXEC-44，01a26942-658b-7201-9e9b-aa559a90beac，原件日期 2026-12-12 | OD184@2c5f2b3a0c4c L1110–1120／7955c3a7a7f2，Blob 54639bb4ce70，末 67ab0ab57311。D250.L1746／d20684674843 | 帧缓冲 pitch、容量与像素输出。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证。I249.L358／ab9eae88c05f＝AD249.L443，I248.L388、I247.L349、I246.L382、I245.L374、I244.L315 | MYOS2-LEAD-002-CODEX-EXEC-45，01a26972-8eed-7430-8f08-1902a363ba85，原件日期 2026-12-12 | OD185@3e453ef865ee L1869–1892／bcd81c7cf655，Blob b0868cf01fcd，末 67ab0ab57311。D250.L1747／ba7825af6bc8 | 错误号实际宏及符号诊断。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证。I249.L359／59408956c2fc＝AD249.L444，I248.L389、I247.L350、I246.L383、I245.L375、I244.L316 | MYOS2-LEAD-002-CODEX-EXEC-45，01a26972-8eed-7430-8f08-1902a363ba85，原件日期 2026-12-12 | OD185@3e453ef865ee L1893–1908／3e5c74b88cf8，Blob b0868cf01fcd，末 67ab0ab57311。D250.L1748／a8e6851adf75 | 错误指针、日志格式与输出缓冲。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证。I249.L360／a9528e03f6ec＝AD249.L445，I248.L390、I247.L351、I246.L384、I245.L376、I244.L317 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | OD186@a920ec4d1014 L3733–3748／559cc037ee23，Blob 56094b21993c，末 67ab0ab57311。D250.L1749／2bd3dba67a27 | 内存位图补集的活动定义和数组字长；同样枚举位不构成配置归属。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证。I249.L361／4417fc739e5d＝AD249.L446，I248.L391、I247.L352、I246.L385、I245.L377、I244.L318 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | OD186@a920ec4d1014 L3749–3764／742018361e7a，Blob 56094b21993c，末 67ab0ab57311。D250.L1750／bfe73a7a9757 | 同一内存位图对象、参数与写后状态。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证。I249.L362／c2d93ee63196＝AD249.L447，I248.L392、I247.L353、I246.L386、I245.L378、I244.L319 | MYOS2-LEAD-002-CODEX-EXEC-46，01a2699f-4b9a-7160-97bd-4e844db6f53a，原件日期 2026-12-12 | OD186@a920ec4d1014 L3765–3781／deff99067b86，Blob 56094b21993c，末 67ab0ab57311。D250.L1751／db879ebe82c0 | DEBUG 位库清位和实际写入端。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证。I249.L363／675a616e8da8＝AD249.L448，I248.L393、I247.L354、I246.L387、I245.L379、I244.L320 | MYOS2-LEAD-002-CODEX-EXEC-47，01a269ce-f2df-7c91-9468-50acad4075a6，原件日期 2026-12-12 | OD187@c7ec472fb901 L908–923／171c4102cb71，Blob 9e1ff679245e，末 67ab0ab57311。D250.L1752／3f4e855d8fa2 | FAT 别名校验与活动构建。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证。I249.L364／4b769676bbff＝AD249.L449，I248.L394、I247.L355、I246.L388、I245.L380、I244.L321 | MYOS2-LEAD-002-CODEX-EXEC-47，01a269ce-f2df-7c91-9468-50acad4075a6，原件日期 2026-12-12 | OD187@c7ec472fb901 L924–939／7017848c1caf，Blob 9e1ff679245e，末 67ab0ab57311。D250.L1753／1fb7d4babd58 | 十一字节短别名及磁盘目录槽。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证。I249.L365／d7aa7b7c63e1＝AD249.L450，I248.L395、I247.L356、I246.L389、I245.L381、I244.L322 | MYOS2-LEAD-002-CODEX-EXEC-48，01a269f9-12ad-77a1-a5f2-760fbd8f70ce，原件日期 2026-12-12 | OD188@40460128d004 L930–940／61798bf7a2ff，Blob a7234c53395b，末 f0a8dc08e62e。D250.L1754／851b3b7e5c7e | ATA IDENTIFY 容量的整数 ABI。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证。I249.L366／c62b83dd4f0b＝AD249.L451，I248.L396、I247.L357、I246.L390、I245.L382、I244.L323 | MYOS2-LEAD-002-CODEX-EXEC-48，01a269f9-12ad-77a1-a5f2-760fbd8f70ce，原件日期 2026-12-12 | OD188@40460128d004 L941–951／52a8c694e7f2，Blob a7234c53395b，末 f0a8dc08e62e。D250.L1755／4fee8d744682 | 同一盘 n_sectors 清零和回填。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证。I249.L367／ef80e6dd91d9＝AD249.L452，I248.L397、I247.L358、I246.L391、I245.L383、I244.L324 | MYOS2-LEAD-002-CODEX-EXEC-49，01a26a28-8e2e-7493-beb3-447286623c4c，原件日期 2026-12-12 | OD189@e8a607809191 L2126–2160／7d91989865cc，Blob cbf9e9cb4833，末 f0a8dc08e62e。D250.L1756／addb50ede04a | ATA 命名活动头、字符集。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证。I249.L368／07de2ea51445＝AD249.L453，I248.L398、I247.L359、I246.L392、I245.L384、I244.L325 | MYOS2-LEAD-002-CODEX-EXEC-49，01a26a28-8e2e-7493-beb3-447286623c4c，原件日期 2026-12-12 | OD189@e8a607809191 L2161–2189／1bdccdb849c3，Blob cbf9e9cb4833，末 f0a8dc08e62e。D250.L1757／de4bfbba55a6 | ATA 磁盘枚举序号与槽名复制。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证。I249.L369／e1514a1375e9＝AD249.L454，I248.L399、I247.L360、I246.L393、I245.L385、I244.L326 | MYOS2-LEAD-002-CODEX-EXEC-50，01a26a51-9738-7491-aa06-ec0c749115fd，原件日期 2026-12-12 | OD190@06c13a4e7176 L913–928／cf4b5504dec9，Blob d96df92b3c61，末 11e5dd33b7da。D250.L1758／38772ccace81 | ATA 扇区几何与活动宏。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证。I249.L370／1690d244ea9d＝AD249.L455，I248.L400、I247.L361、I246.L394、I245.L386、I244.L327 | MYOS2-LEAD-002-CODEX-EXEC-50，01a26a51-9738-7491-aa06-ec0c749115fd，原件日期 2026-12-12 | OD190@06c13a4e7176 L929–943／e1e5e305c849，Blob d96df92b3c61，末 11e5dd33b7da。D250.L1759／961f70b34706 | ATA qc、扇区几何及识别字的同次记录。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证。I249.L371／908a976d7ab1＝AD249.L456，I248.L401、I247.L362、I246.L395、I245.L387、I244.L328 | MYOS2-LEAD-002-CODEX-EXEC-51，01a26f16-0a61-70d0-9ed6-0d30e05884fa，原件日期 2026-12-13 | OD191@bca848e9ff22 L1920–1936／b6d773508bb7，Blob d4d815625f1d，末 79015b59890f。D250.L1760／18580343803c | ATA 多扇区能力位与编译产物。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证。I249.L372／6d136bf023f8＝AD249.L457，I248.L402、I247.L363、I246.L396、I245.L388、I244.L329 | MYOS2-LEAD-002-CODEX-EXEC-51，01a26f16-0a61-70d0-9ed6-0d30e05884fa，原件日期 2026-12-13 | OD191@bca848e9ff22 L1937–1951／a0a4c1a9adc5，Blob d4d815625f1d，末 79015b59890f。D250.L1761／ddb1a62f2a7f | ATA W47/W59 与传输计数消费者。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证。I249.L373／5f7b5cdb6682＝AD249.L458，I248.L403、I247.L364、I246.L397、I245.L389、I244.L330 | MYOS2-LEAD-002-CODEX-EXEC-52，01a26f49-2347-79e3-813d-87c9c78b30a9，原件日期 2026-12-13 | OD192@5d728b2a17cd L3353–3399／61ecd11e0dca，Blob 58841c9fb573，末 c2936a38adf4。D250.L1762／5038c6998f7f | ATA taskfile 活动结构与寄存器布局。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证。I249.L374／f357fca4030e＝AD249.L459，I248.L404、I247.L365、I246.L398、I245.L390、I244.L331 | MYOS2-LEAD-002-CODEX-EXEC-52，01a26f49-2347-79e3-813d-87c9c78b30a9，原件日期 2026-12-13 | OD192@5d728b2a17cd L3400–3434／e9505acc85e7，Blob 58841c9fb573，末 c2936a38adf4。D250.L1763／7caab9da219a | ATA HOB 高字节和命令传递次序。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证。I249.L375／91e5dba441e0＝AD249.L460，I248.L405、I247.L366、I246.L399、I245.L391、I244.L332 | MYOS2-LEAD-002-CODEX-EXEC-53，01a26f88-aeea-7cc2-85c2-c59ab2e87268，原件日期 2026-12-13 | OD193@6d5a42f56122 L266／a9a5c78a2bc6，Blob f88a0a4333ba，末 a9a5c78a2bc6。D250.L1764／e95570cf95b7 | 同盘缓存刷新及标志前后值。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证。I249.L376／a91d3c7c8459＝AD249.L461，I248.L406、I247.L367、I246.L400、I245.L392、I244.L333 | MYOS2-LEAD-002-CODEX-EXEC-54，01a26fb9-7420-7490-866e-7b90cf8c630b，原件日期 2026-12-13 | OD194@1c334a46913b L315／68bcd3d05fbc，Blob f7244bcd63b3，末 68bcd3d05fbc。D250.L1765／8857397a7126 | ATA qc 的 protocol 及命令分派消费。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证。I249.L377／9d20d118bb83＝AD249.L462，I248.L407、I247.L368、I246.L401、I245.L393、I244.L334 | MYOS2-LEAD-002-CODEX-EXEC-55，01a26fe9-6bf9-7d92-a158-51e536c09183，原件日期 2026-12-13 | OD195@5609a30d6b6b L233／3ac724bd08d8，Blob cf9118a9a75f，末 3ac724bd08d8。D250.L1766／011b59860517 | 同一 ATA 对象 W120 及诊断返回。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证。I249.L378／65068382c0e2＝AD249.L463，I248.L408、I247.L369、I246.L402、I245.L394、I244.L335 | MYOS2-LEAD-002-CODEX-EXEC-56，01a27445-b137-75a0-a88b-cd1e3ae3071f，原件日期 2026-12-14 | OD196@c1f4a50dcee0 L175／93e9c6b2e554，Blob 6a73a3eb70f8，末 93e9c6b2e554。D250.L1767／f07b0b7b8c3c | SATA W76/W78 与已使能特性投影。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证。I249.L379／109b313b90a8＝AD249.L464，I248.L409、I247.L370、I246.L403、I245.L395、I244.L336 | MYOS2-LEAD-002-CODEX-EXEC-57，01a27475-ee0e-7131-aebf-272b13f24441，原件日期 2026-12-14 | OD197@cc6afad68774 L252／44a31fb5f001，Blob 76c29ce79ada，末 44a31fb5f001。D250.L1768／50ecd49f8509 | ATA W206、SCT 的读者和返回。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 premises、unknown、reopen_when。 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证。I249.L380／12bc85ed8bd1＝AD249.L465，I248.L410、I247.L371、I246.L404、I245.L396、I244.L337 | MYOS2-LEAD-002-CODEX-EXEC-58，01a274a7-a466-7f91-8d6b-5bdc66e5a380，原件日期 2026-12-14 | OD198@b726e21576be L418／9850985475bc，Blob 2e987252e037，末 9850985475bc。D250.L1769／8071a11e87e1 | ATA u8 状态、三个入口与结果。 对象、实参与实际采用须在该门自己的范围取证。 已核 14 个直接字段，实质键 premises、premises_source、unknown、reopen_when、reopen_source。 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证。I249.L381／972f6c9cbd78＝AD249.L466，I248.L411、I247.L372、I246.L405、I245.L397、I244.L338 | MYOS2-LEAD-002-CODEX-EXEC-59，01a274e7-80ca-78b2-a8ea-6f411b9d54e3，原件日期 2026-12-14 | OD199@e0e958f2f59d L170／48c16976fc83，Blob 7ec8b1f35322，末 48c16976fc83。D250.L1770／714c1b85be9d | ATA IDENTIFY 四组字和缓存设置采用。 对象、实参与实际采用须在该门自己的范围取证。 已核 13 个直接字段，实质键 source_scope、premises、unknown、reopen_source、reopen_when。 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证。I249.L382／05be4612973b＝AD249.L467，I248.L412、I247.L373、I246.L406、I245.L398、I244.L339 | MYOS2-LEAD-002-CODEX-EXEC-60，01a27523-af3f-7ed1-b8b8-14e800af2e46，原件日期 2026-12-14 | OD200@1e3cea1b4afd L166／cbcc3514c58f，Blob beebd5fe6c80，末 cbcc3514c58f。D250.L1771／a6967e6a9f82 | 字符映射表和实际大小写转换。 对象、实参与实际采用须在该门自己的范围取证。 已核 9 个直接字段，实质键 source_scope、reopen_when。 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证。I249.L383／5bc91bd474d1＝AD249.L468，I248.L413、I247.L374、I246.L407、I245.L399、I244.L340 | MYOS2-LEAD-002-CODEX-EXEC-61，01a277b6-465d-7ee1-a10c-2bd05650a6b4，原件日期 2026-12-15 | OD201@98129d5da5ed L174／c6c452515dd3，Blob 3275c3664b30，末 c6c452515dd3。D250.L1772／a901158e9187 | 软件页阶及页粒度；4 KiB 约定仅是本题的位换算，同一次采集及单位额外核对。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 reopen_when。 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证。I249.L384／7424c032a21e＝AD249.L469，I248.L414、I247.L375、I246.L408、I245.L400、I244.L341 | MYOS2-LEAD-002-CODEX-EXEC-62，01a277f5-aa41-7012-ab6e-276e0d768b68，原件日期 2026-12-15 | OD202@477102a8ac40 L148／871cf9a129ed，Blob 92c677039d6b，末 28829262002a。D250.L1773／c518315e4ea7 | CPU 叶、四寄存器及输出对象。 对象、实参与实际采用须在该门自己的范围取证。 已核 9 个直接字段，实质键 evidence_needed、reopen_when。 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证。I249.L385／74ce250f0401＝AD249.L470，I248.L415、I247.L376、I246.L409、I245.L401、I244.L342 | MYOS2-LEAD-002-CODEX-EXEC-63，01a27832-a013-7821-8521-1052a089b469，原件日期 2026-12-15 | OD203@a057d8d960e4 L152／e3c29607255d，Blob c5be26050255，末 e3c29607255d。D250.L1774／7a3dc46a573a | CPU 叶 08 缓存几何和页数写入。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 authorization_needed、evidence_needed、reopen_when。 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证。I249.L386／a0bd7d6229de＝AD249.L471，I248.L416、I247.L377、I246.L410、I245.L402、I244.L343 | MYOS2-LEAD-002-CODEX-EXEC-64，01a27870-0ac7-79a3-8794-b1e008e5ce21，原件日期 2026-12-15 | OD204@37f4f7283f87 L158／84abf0e32ef0，Blob 0c80e8b70623，末 5c4528c08c5e。D250.L1775／588528612d50 | CPU 子叶和目标能力位图写入。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 authorization_needed、evidence_needed、reopen_when、scope_origin。 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证。I249.L387／0c231af5f9fd＝AD249.L472，I248.L417、I247.L378、I246.L411、I245.L403、I244.L344 | MYOS2-LEAD-002-CODEX-EXEC-65，01a278b6-dda2-71e3-8d50-73e80e06f6b5，原件日期 2026-12-15 | OD205@8a36a195b4bd L167／e8652db29612，Blob 5c86e7df9055，末 e8652db29612。D250.L1776／44417d4518cc | dentry/inode 和活动操作表的函数调用。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 authorization_needed、evidence_needed、reopen_when、retain_U204_independent_condition。 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证。I249.L388／38b348aba1d3＝AD249.L473，I248.L418、I247.L379、I246.L412、I245.L404、I244.L345 | MYOS2-LEAD-002-CODEX-EXEC-66，01a28c7b-1db8-7093-8c63-00b029d6a914，原件日期 2026-12-19 | OD206@f0a53e9be8cc L683／7e915d0869d8，Blob 82d096df3a93，末 78b5670dc162。D250.L1777／beb1b683ee54 | 文件系统名、登记链及回调。 对象、实参与实际采用须在该门自己的范围取证。 已核 12 个直接字段，实质键 authorization_needed、evidence_needed、reopen_when。 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证。I249.L389／c9babaf8714d＝AD249.L474，I248.L419、I247.L380、I246.L413、I245.L405、I244.L346 | MYOS2-LEAD-002-CODEX-EXEC-67，01a28cb6-a8a5-79d3-895b-1aea941b8084，原件日期 2026-12-19 | OD207@b95a7b943914 L1209–1328／8ed20b9ab9c6，Blob 52d13a9cc2a1，末 649851577f8c。D250.L1778／11941d7f078d | statfs 与超级块、回调、容量字段。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持文档已闭 | 维持文档已闭。I249.L390／62e3876d4cd6＝AD249.L475，I248.L420、I247.L381、I246.L414、I245.L406、I244.L347 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | OR207.L161／3bfd5f5acb41，Blob 3056d3feb7d0，末 97e998753a23。D250.L1779／ecf1843142ac | 两张文件系统类型表漏列成员。 C277 L434 要求完整列出未指定成员。FS L2313 定义活动函。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持文档已闭 | 维持文档已闭。I249.L391／84bda05bd90a＝AD249.L476，I248.L421、I247.L382、I246.L415、I245.L407、I244.L348 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | OR207.L165／01ddc03e3429，Blob 3056d3feb7d0，末 97e998753a23。D250.L1780／c5fa78d23310 | 三例根模式赋值的前值未知。 C277 L436 给有效 inode，L448 把 new_inode。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持文档已闭 | 维持文档已闭。I249.L392／f828feafb703＝AD249.L477，I248.L422、I247.L383、I246.L416、I245.L408、I244.L349 | MYOS2-LEAD-002-CODEX-REVIEW-207，01a28cd1-dd99-7df1-92c3-947883907685，2026-12-19T13:56:56+08:00 | OR207.L169／d92700f9962d，Blob 3056d3feb7d0，末 97e998753a23。D250.L1781／a1623d8f3a21 | MANIFEST 的 P4 填成 P9 第 4 条。 P4 在协议 L44–46 规定否定断言前的配置。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证。I249.L393／e856a4e63d0c＝AD249.L478，I248.L423、I247.L384、I246.L417、I245.L409、I244.L350 | MYOS2-LEAD-002-CODEX-EXEC-68，01a28cf3-e7d7-7a93-a9b3-5de613fba468，原件日期 2026-12-19 | OD208@00c3e397cfe8 L5841／dfd7258f4f33，Blob b57b7087955b，末 d093328de31f。D250.L1782／3d24f159361d | tmpfs 的父子 inode 与配额写入。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 reopen_when、authorization_needed、evidence_needed。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持文档已闭 | 维持文档已闭。I249.L394／5a0d3ca69082＝AD249.L479，I248.L424、I247.L385、I246.L418、I245.L410、I244.L351 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | OR208.L318／d05ef54bc05c，Blob dea239f9cca0，末 a3b63fcfcef3。D250.L1783／49f58c69705c | P7 的使用点漏掉规则正文。 M 的 source_ranges、P1_to_P13.P7.orig。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持文档已闭 | 维持文档已闭。I249.L395／4f7233fafdc5＝AD249.L480，I248.L425、I247.L386、I246.L419、I245.L411、I244.L352 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | OR208.L322／ca807cc7ce1c，Blob dea239f9cca0，末 a3b63fcfcef3。D250.L1784／0172d8b39cbb | 两份图件的 F03 历史行缺本件局部摘要。 A、B 的 qualification_source 在。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持文档已闭 | 维持文档已闭。I249.L396／888556643977＝AD249.L481，I248.L426、I247.L387、I246.L420、I245.L412、I244.L353 | MYOS2-LEAD-002-CODEX-REVIEW-208，01a28d11-c3a2-72a3-8ba8-3ef88130a94c，2026-12-19T15:12:23+08:00 | OR208.L326／7992ece20ab8，Blob dea239f9cca0，末 a3b63fcfcef3。D250.L1785／6c8d73fd7634 | 图的终点动作来源合写了不同入口。 A 与 DOT 本体各有六个到达终点的坐标。四个成功格都在 act。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证。I249.L397／038487f68c6e＝AD249.L482，I248.L427、I247.L388、I246.L421、I245.L413、I244.L354 | MYOS2-LEAD-002-CODEX-EXEC-69，01a28d37-e778-7fe1-a35d-e9b3a0a833b5，原件日期 2026-12-19 | OD209@c1aa06f3db5c L1210／3e8e152ad43e，Blob 688599f4a9fc，末 3e8e152ad43e。D250.L1786／fb78bf02725c | 文件目录游标和邻接条目。 对象、实参与实际采用须在该门自己的范围取证。 已核 9 个直接字段，实质键 reopen_when、evidence_needed。 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持文档已闭 | 维持文档已闭。I249.L398／1f9feeaab352＝AD249.L483，I248.L428、I247.L389、I246.L422、I245.L414、I244.L355 | MYOS2-LEAD-002-CODEX-REVIEW-209，01a28d53-1a81-7ec0-bedc-baffdc73a40f，2026-12-19T16:23:01+08:00 | OR209.L299／92561c08ad87，Blob 79ffcaaee10b，末 f607d20d32a5。D250.L1787／a1cff7dc48e5 | W01 的有序事件在拒单点之后虚列第二次条件判断。 两图明细行均为 L645，A 行短摘要 5。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持文档已闭 | 维持文档已闭。I249.L399／8567f50af7e4＝AD249.L484，I248.L429、I247.L390、I246.L423、I245.L415、I244.L356 | MYOS2-LEAD-002-CODEX-REVIEW-209，01a28d53-1a81-7ec0-bedc-baffdc73a40f，2026-12-19T16:23:01+08:00 | OR209.L303／76154929a59a，Blob 79ffcaaee10b，末 f607d20d32a5。D250.L1788／b4de187e29e1 | 部分逐案实到来源及 W07 的终点动作源混入未达分支。 A/B L617 的 source_b。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证。I249.L400／e61e32edb08b＝AD249.L485，I248.L430、I247.L391、I246.L424、I245.L416、I244.L357 | MYOS2-LEAD-002-CODEX-EXEC-70，01a28d7b-3a98-7651-b460-9144f1e87139，原件日期 2026-12-19 | OD210@70ec23a6e021 L187／dc942d988a7c，Blob e92eca9bbbae，末 dc942d988a7c。D250.L1789／3be2eab44326 | 挂载树、挂载点和路径探测。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 authorization_needed、reopen_when、evidence_needed。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持文档已闭 | 维持文档已闭。I249.L401／f69c81e4e78c＝AD249.L486，I248.L431、I247.L392、I246.L425、I245.L417、I244.L358 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | OR210.L297／62100499cb14，Blob ebb1b27b39db，末 867296ee2a8b。D250.L1790／bcf2d1d1bfc4 | R210-01 · 链头、锚和首结点的取值出处。 A/B 全部 Y 共 29 轮的 probes[].casts.anchor 把 &父.mnt_mounts.anchor 指给 NS。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持文档已闭 | 维持文档已闭。I249.L402／7c2ffcfbebe7＝AD249.L487，I248.L432、I247.L393、I246.L426、I245.L418、I244.L359 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | OR210.L301／bc979a4145b3，Blob ebb1b27b39db，末 867296ee2a8b。D250.L1791／88384c5ae0f6 | R210-02 · E5 把局部赋值计入函数返回。 两图在实际走 E5 时，action.returns 顺列 NS L70 的 mount_s 、L97 的 vfsmount_s 、L9。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持文档已闭 | 维持文档已闭。I249.L403／29d2508f914f＝AD249.L488，I248.L433、I247.L394、I246.L427、I245.L419、I244.L360 | MYOS2-LEAD-002-CODEX-REVIEW-210，01a28d98-b018-7c02-ab4e-7d11f628096f，2026-12-19T17:37:23+08:00 | OR210.L305／82257232c17f，Blob ebb1b27b39db，末 867296ee2a8b。D250.L1792／1255d5408484 | R210-03 · M、T 的直接消费点缺本件行证。 T L64 直接声明 Debug 分支使用 -DDEBUG 并链接 TIME_OPT L16–23。T 的 L32–34 三份清单均未登记。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证。I249.L404／7788db46c860＝AD249.L489，I248.L434、I247.L395、I246.L428、I245.L420、I244.L361 | MYOS2-LEAD-002-CODEX-EXEC-71，01a28dbd-86f2-7950-9888-5d223099585b，原件日期 2026-12-19 | OD211@65bdd0f9361d L201／21e8c5561356，Blob d9c39d4bd39f，末 21e8c5561356。D250.L1793／2c8fee54d8cb | devtmpfs 根复用和清理次序。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 authorization_needed、reopen_when。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持文档已闭 | 维持文档已闭。I249.L405／c2c71bd5e2f4＝AD249.L490，I248.L435、I247.L396、I246.L429、I245.L421、I244.L362 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | OR211.L258／a94f7b55a98a，Blob e4ba0b1ba871，末 60e6073c842a。D250.L1794／21307a3ae499 | R211-01 自动变量的赋值与右值读取。 两份模型在五条实际赋值处只给 kind=read。FC L141 由 fc->fs_private 初始化局部 ctx，DEV L65 由全局挂载的。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持文档已闭 | 维持文档已闭。I249.L406／5a7c559ab0a4＝AD249.L491，I248.L436、I247.L397、I246.L430、I245.L422、I244.L363 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | OR211.L262／1c7c6fb34f9a，Blob e4ba0b1ba871，末 60e6073c842a。D250.L1795／acc6fe7a376a | R211-02 当批消费件的直接出处和可逆取数。 A211 和 B211 各自的 24 个版本清单都没有 ENO，但 04、C01/C03 的实格使用 −22、−12、−1。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持文档已闭 | 维持文档已闭。I249.L407／50e7b347a602＝AD249.L492，I248.L437、I247.L398、I246.L431、I245.L423、I244.L364 | MYOS2-LEAD-002-CODEX-REVIEW-211，01a28dcf-94d1-7d00-987b-78285a7fb6d7，2026-12-19T18:32:03+08:00 | OR211.L266／e889ad3f8d62，Blob e4ba0b1ba871，末 60e6073c842a。D250.L1796／fe6d9cb3abb1 | R211-03 R205 两笔历史裁定的结论字面。 D211 L193、194 的 decision 都写“本席签闭”，两行短摘要 fc1013f7ed12、c2cff3ad8f51。I206。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证。I249.L408／d2fc0955c768＝AD249.L493，I248.L438、I247.L399、I246.L432、I245.L424、I244.L365 | MYOS2-LEAD-002-CODEX-EXEC-72，01a28dea-be2f-7470-8a68-8d81fe301f45，原件日期 2026-12-19 | OD212@3c125777367a L505／619b032fd771，Blob 929aa725b8da，末 619b032fd771。D250.L1797／ad4396ab19bc | 块设备 inode、同号查找和实际绑定。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 authorization_needed、reopen_when、evidence。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持文档已闭 | 维持文档已闭。I249.L409／6ae7f282a28b＝AD249.L494，I248.L439、I247.L400、I246.L433、I245.L425、I244.L366 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | OR212.L272／5e7eb91df8b1，Blob 4a910f0ea337，末 f88535bcf92d。D250.L1798／7118dde4743c | R212-01 本批新增开放文档。 合同 E2/E7 要求 find_inode_fast 的实际返回分别落在锚终止或归属命中的边上。两图的逐案事件有正确的 IN L259 或 L257 返回。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持文档已闭 | 维持文档已闭。I249.L410／f2980998bead＝AD249.L495，I248.L440、I247.L401、I246.L434、I245.L426、I244.L367 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | OR212.L287／7a8082bfae7c，Blob 4a910f0ea337，末 f88535bcf92d。D250.L1799／ab3b00eba8f1 | R212-02 本批新增开放文档。 C01、C02、C03 都是合同直接调用。冻结 C 组的四个 call 行为两次 find_inode_fast、一次在 direct 帧进入 I_BDEV。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持文档已闭 | 维持文档已闭。I249.L411／1cebc02c86cb＝AD249.L496，I248.L441、I247.L402、I246.L435、I245.L427、I244.L368 | MYOS2-LEAD-002-CODEX-REVIEW-212，01a28e01-7fa4-7250-822c-ebcd50017cb9，2026-12-19T19:26:51+08:00 | OR212.L291／c977d8e5341c，Blob 4a910f0ea337，末 f88535bcf92d。D250.L1800／4030f9061bf9 | R212-03 本批新增开放文档。 T212 L149 先列 i_ino、i_rdev、bd_dev，紧接着称 bdev_add “依次写这三处号码”。按这个指代，首尾次序与真实 BD L15。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证。I249.L412／05842de79163＝AD249.L497，I248.L442、I247.L403、I246.L436、I245.L428、I244.L369 | MYOS2-LEAD-002-CODEX-EXEC-73，01a28e1c-d423-7c00-af14-65f2901bced6，原件日期 2026-12-19 | OD213@ec37b2660cd3 L1976／3bf4e4068767，Blob 9353dd80a875，末 3bf4e4068767。D250.L1801／4b1faa481b53 | 字符设备主号范围、槽与回调。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 authorization_needed、reopen_when、evidence_needed。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持文档已闭 | 维持文档已闭。I249.L413／77898826e1f0＝AD249.L498，I248.L443、I247.L404、I246.L437、I245.L429、I244.L370 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | OR213.L264／2a996c00091b，Blob e1447e2002b2，末 0b053e48baae。D250.L1802／44ff6cc69b34 | R213-01 本次新增开放文档。 W08 在 MAP L116 见 p=NULL，E2 从事件 13 负责至事件 14 的顶层返回。A L2963、B L2943 的末行均明确给出 kobj。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持文档已闭 | 维持文档已闭。I249.L414／9fa6270669da＝AD249.L499，I248.L444、I247.L405、I246.L438、I245.L430、I244.L371 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | OR213.L266／49438d40a6d0，Blob e1447e2002b2，末 0b053e48baae。D250.L1803／aab160cedfbf | R213-02 本次新增开放文档。 两图每一笔 write 都用了布尔 equal。S1 事件 17 的 P(Wide,0).get 明记原值为 UNSPECIFIED_KMALLOC_BYT。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持文档已闭 | 维持文档已闭。I249.L415／e9c4a54e5148＝AD249.L500，I248.L445、I247.L406、I246.L439、I245.L431、I244.L372 | MYOS2-LEAD-002-CODEX-REVIEW-213，01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，2026-12-19T20:23:32+08:00 | OR213.L268／28e11067c637，Blob e1447e2002b2，末 0b053e48baae。D250.L1804／ab9cb7f37380 | R213-03 本次新增开放文档。 D L1976 的 U213-01 静态见证给两路 W01、W02、W04、W05、W07 都写入 examined=[]。逐案回到它自身标明的 A L26。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证。I249.L416／e3cbcd509808＝AD249.L501，I248.L446、I247.L407、I246.L440、I245.L432、I244.L373 | MYOS2-LEAD-002-CODEX-EXEC-74，01a28e56-26c6-7781-b55a-d5eaf5d757d1，原件日期 2026-12-19 | OD214@ab5082b86f47 L3200／7c7ff8eb5892，Blob 44c196272970，末 b1c857a4baa7。D250.L1805／5ebdd1b68536 | hlist 的可写前驱槽、迁移及摘链。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持文档已闭 | 维持文档已闭。I249.L417／77a3508d6e1c＝AD249.L502，I248.L447、I247.L408、I246.L441、I245.L433、I244.L374 | MYOS2-LEAD-002-CODEX-REVIEW-214，01a28e76-6090-7291-be9b-20c05c4c1000，2026-12-19T21:41:16+08:00 | OR214.L262／1b30894f23d3，Blob 31535ef4d036，末 831b27e90909。D250.L1806／aaf54ec20d77 | R214-01 本批新增开放文档。 T L1169、1170、1176、1177 把宏实参写成 READ_ONCE(&J.first) 或 READ_ONCE(&K.first)。HL L12。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持文档已闭 | 维持文档已闭。I249.L418／4b1f41586f4e＝AD249.L503，I248.L448、I247.L409、I246.L442、I245.L434、I244.L375 | MYOS2-LEAD-002-CODEX-REVIEW-214，01a28e76-6090-7291-be9b-20c05c4c1000，2026-12-19T21:41:16+08:00 | OR214.L264／0835db67c110，Blob 31535ef4d036，末 831b27e90909。D250.L1807／a0ee8d544cbd | R214-02 本批新增开放文档。 C284 L970 要求 D 在静态见证只留部分步骤时提供 omitted_fields 与完整实物的键。D L3202–3213 每路 S5/。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证。I249.L419／553623fb89fd＝AD249.L504，I248.L449、I247.L410、I246.L443、I245.L435、I244.L376 | MYOS2-LEAD-002-CODEX-EXEC-75，01a28e9e-51c4-7ad3-951b-80f1fa028263，原件日期 2026-12-19 | D215@db74f81d30f9 L4917／694ff0864d25，Blob a7db623e07f0，末 144718435f93。D250.L1808／73e84d463639 | 块容量、扇区单位和分区扫描消费。 对象、实参与实际采用须在该门自己的范围取证。 已核 10 个直接字段，实质键 authorization_needed、evidence_needed、reopen_when、scope。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持文档已闭 | 维持文档已闭。I249.L420／0722de33dbca＝AD249.L505，I248.L450、I247.L411、I246.L444、I245.L436、I244.L377 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | OR215.L301／f3d70f07312c，Blob 270de851754f，末 f5d13492ba92。D250.L1809／2946665d1187 | R215-01 本批新增开放文档。 两图把 IS_ERR_VALUE 的 macro_result 类型填 bool。A 的直接位置为 L602、667、706、779、823、870、986。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持文档已闭 | 维持文档已闭。I249.L421／b5347120809c＝AD249.L506，I248.L451、I247.L412、I246.L445、I245.L437、I244.L378 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | OR215.L303／ca5c342c28a8，Blob 270de851754f，末 f5d13492ba92。D250.L1810／d04f920a5552 | R215-02 本批新增开放文档。 T L350 把 dev_t 8388611、fmode_t 1 写成 C02 调用 disk_scan_partitions 的实参。GH L46 的第一。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持文档已闭 | 维持文档已闭。I249.L422／2b5f3ea8e008＝AD249.L507，I248.L452、I247.L413、I246.L446、I245.L438、I244.L379 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | OR215.L305／df738465767f，Blob 270de851754f，末 f5d13492ba92。D250.L1811／ae2b28334d84 | R215-03 本批新增开放文档。 旧 64 个技术 ID 已逐项重新打开。U197-01 的 D L4797 与 E L4732 都把 OD197 L40 指作原技术待证，路径是 sourc。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持文档已闭 | 维持文档已闭。I249.L423／4ff184b64ba1＝AD249.L508，I248.L453、I247.L414、I246.L447、I245.L439、I244.L380 | MYOS2-LEAD-002-CODEX-REVIEW-215，01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，2026-12-19T22:58:44+08:00 | OR215.L307／036e46a32931，Blob 270de851754f，末 f5d13492ba92。D250.L1812／f0875d4656a7 | R215-04 本批新增开放文档。 T L363 陈述当批已分别取案名、结果、十五个调用、十二个完整动作补正，并陈述新增 U215-01。T L308 的 historic_items 只列。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证。I249.L424／0293807b7920＝AD249.L509，I248.L454、I247.L415、I246.L448、I245.L440、I244.L381 | MYOS2-LEAD-002-CODEX-EXEC-76，01a28f92-1e91-7df3-a458-69e8cd9f1aec，原件日期 2026-12-20 | D216@d4b4805b5cd6 L3735／f5251389869a，Blob cbb2c3667c7d，末 6ae9570a0cef。D250.L1813／1be9ab1cf8d2 | 软件队列移尾和出队对象。 对象、实参与实际采用须在该门自己的范围取证。 已核 11 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持文档已闭 | 维持文档已闭。I249.L425／a5a434166246＝AD249.L510，I248.L455、I247.L416、I246.L449、I245.L441、I244.L382 | MYOS2-LEAD-002-CODEX-REVIEW-216，01a28fad-39db-7711-809f-7c671135caf1，2026-12-20T03:20:23+08:00 | OR216.L280／1e7a30c90db5，Blob 5d0b2f18055f，末 8ba3fb029ff1。D250.L1814／1583586251d8 | 本批新增开放文档。S1、op1、op1、C02/head_tai。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持文档已闭 | 维持文档已闭。I249.L426／b45ab7fdd569＝AD249.L511，I248.L456、I247.L417、I246.L450、I245.L442、I244.L383 | MYOS2-LEAD-002-CODEX-REVIEW-216，01a28fad-39db-7711-809f-7c671135caf1，2026-12-20T03:20:23+08:00 | OR216.L282／b2f2c7ebb4de，Blob 5d0b2f18055f，末 8ba3fb029ff1。D250.L1815／7be2ff327baf | 本批新增开放文档。C286 L885 允许 U216-01 使用摘要及全件键，并要求准确列出省略字段和步骤。D2。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证。I249.L427／187eef50ba99＝AD249.L512，I248.L457、I247.L418、I246.L451、I245.L443、I244.L384 | MYOS2-LEAD-002-CODEX-EXEC-77，01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf，2026-12-20T04:01:03+08:00 | D217@aac6ed240413 L117／7bfa733e546e，Blob 522770f17858，末 ab2a36012674。D250.L1816／55aef214e2af | 八字段及扩展查询长度返回。 同一 PF 与观察视图绑定后可共用。同次同构建的 bus/devfn、原配置空间归属、读取回调身份。 已核 14 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持文档已闭 | 维持文档已闭。I249.L428／615eea1c1bfb＝AD249.L513，I248.L458、I247.L419、I246.L452、I245.L444、I244.L385 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | OR217.L272／29fee60cecc9，Blob 9121304edeb8，末 a30828a307cc。D250.L1817／3785f8f6781d | R217-01 本批新增开放文档。 C287 L334 要求各件的实际用途有本件固定行窗。A217 的八案 E5/E6 在 L43–44、58–59、73–74、88–89、103–104、1。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持文档已闭 | 维持文档已闭。I249.L429／9ac43d16cfc9＝AD249.L514，I248.L459、I247.L420、I246.L453、I245.L445、I244.L386 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | OR217.L274／d5f59ce6774b，Blob 9121304edeb8，末 a30828a307cc。D250.L1818／a2836e8e00e2 | R217-02 本批新增开放文档。 E217 L332 主张 I216 整件在 AD216 唯一嵌入，以 I216 L219–381 和 AD216 L311–473 支持 163 项索引。E。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持文档已闭 | 维持文档已闭。I249.L430／d30c5d4f0b1c＝AD249.L515，I248.L460、I247.L421、I246.L454、I245.L446、I244.L387 | MYOS2-LEAD-002-CODEX-REVIEW-217，01a28fe9-4cf1-7fc2-8541-2a74bdca7854，2026-12-20T09:40:06+08:00 | OR217.L276／103cf0d73b21，Blob 9121304edeb8，末 a30828a307cc。D250.L1819／c86ecf3b9178 | R217-03 本批新增开放文档。 C287 L330 要求 D 的两图六份静态见证按实际写明展示、定位及省略的内容。D217 L120–125 都给出 S 八字段、S/X 返回、X 状态与选。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证。I249.L431／a7660c2438cd＝AD249.L516，I248.L461、I247.L422、I246.L455、I245.L447、I244.L388 | MYOS2-LEAD-002-CODEX-EXEC-78，01a2912e-1aac-7733-afd1-a1817ec2c166，2026-12-20T10:23:55+08:00 | D218@de0a3519c60a L461／4f0134a95f8c，Blob 34dcb3a025d1，末 9b265ca35381。D250.L1820／ddb3d35b0a34 | FAT 的 i_mode、i_attrs 与实际存入。 对象、实参与实际采用须在该门自己的范围取证。 已核 15 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持文档已闭 | 维持文档已闭。I249.L432／dfd2ae5d9169＝AD249.L517，I248.L462、I247.L423、I246.L456、I245.L448、I244.L389 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | OR218.L293／6a3115fd872f，Blob 436d056b89aa，末 eb031003a0d9。D250.L1821／752a0b5f292b | R218-01 本批新增开放文档。 E218 L248、251 报告 216、217 各由原作者和 X16 两套留件回读。L251 是 3422 B、1 LF、225d3f1743a2，列出了。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持文档已闭 | 维持文档已闭。I249.L433／72fa00003168＝AD249.L518，I248.L463、I247.L424、I246.L457、I245.L449、I244.L390 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | OR218.L297／9ef82aeeafc4，Blob 436d056b89aa，末 eb031003a0d9。D250.L1822／631d08de394a | R218-02 本批新增开放文档。 M218 L265 落款上海 10:23:55，原行短摘要 00006d0b5f04。L192 纳入同日 10:23:58.852 的原生用量样本，原行 3。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持文档已闭 | 维持文档已闭。I249.L434／7ae2ddf23a7c＝AD249.L519，I248.L464、I247.L425、I246.L458、I245.L450、I244.L391 | MYOS2-LEAD-002-CODEX-REVIEW-218，01a29147-c70d-79c1-b131-26758a83ae33，2026-12-20T10:48:08+08:00 | OR218.L299／cfd32a3ebf4c，Blob 436d056b89aa，末 eb031003a0d9。D250.L1823／87de69795b7a | R218-03 本批新增开放文档。 D218 L436 的 U211-01 条目可回开 OD211 L201 /new_technical_gap。该行 27090 B、1 LF、21e8c5。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证。I249.L435／dc38bf2a4c52＝AD249.L520，I248.L465、I247.L426、I246.L459、I245.L451、I244.L392 | MYOS2-LEAD-002-CODEX-EXEC-79，01a2916a-8273-7bd1-96cc-515c57a033bf，2026-12-20T11:24:18.411+08:00 | D219@10f03c00a907 L469／c4fbd28055fc，Blob 299336a5d1dc，末 c4fbd28055fc。D250.L1824／f5b770e7a8ce | UID/GID 命名空间的真实投影。 对象、实参与实际采用须在该门自己的范围取证。 已核 15 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持文档已闭 | 维持文档已闭。I249.L436／51bd5f3d99bd＝AD249.L521，I248.L466、I247.L427、I246.L460、I245.L452、I244.L393 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | OR219.L238／f6c6ad8a273f，Blob f2c41e3637b9，末 5b574924bdc6。D250.L1825／da4605798808 | R219-01 本批新增开放文档。 EXEC-79 交回单 public_summary（整单 SHA 短12 0e7c19d6817e）和 PR17 唯一原评 7879771399 都写“三。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持文档已闭 | 维持文档已闭。I249.L437／0cf0788eafbd＝AD249.L522，I248.L467、I247.L428、I246.L461、I245.L453、I244.L394 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | OR219.L240／b02fcf1d181e，Blob f2c41e3637b9，末 5b574924bdc6。D250.L1826／80e4bd61e749 | R219-02 本批新增开放文档。 M219 L195 对整词查询作出“仅指 U L32”的断言，本件 L27–63 的出典表未绑定 U。L202 将 C288 列为导航。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持文档已闭 | 维持文档已闭。I249.L438／474002363c23＝AD249.L523，I248.L468、I247.L429、I246.L462、I245.L454、I244.L395 | MYOS2-LEAD-002-CODEX-REVIEW-219，01a29183-134b-7ea0-a363-0e6c762cbf00，2026-12-20T11:50:30+08:00 | OR219.L242／421ece9462c8，Blob f2c41e3637b9，末 5b574924bdc6。D250.L1827／8915ae888c17 | R219-03 本批新增开放文档。 M219 L206 把六件核回与交回实刻指向作者交回凭据。该单 L21、22 分别载 candidate_prepared_at 11:29:25.736、。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证。I249.L439／8ce14f327e35＝AD249.L524，I248.L469、I247.L430、I246.L463、I245.L455、I244.L396 | MYOS2-LEAD-002-CODEX-EXEC-80，01a291a4-5121-7301-941f-41590d706d24，2026-12-20T12:31:17.520+08:00 | D220@b66fb134d84a L118／1f37f2fb67bd，Blob 43586e51f037，末 1f37f2fb67bd。D250.L1828／99fc68900f21 | worker nice、请求和软件优先级。 对象、实参与实际采用须在该门自己的范围取证。 已核 15 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持文档已闭 | 维持文档已闭。I249.L440／3c540cc76432＝AD249.L525，I248.L470、I247.L431、I246.L464、I245.L456、I244.L397 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | OR220.L347／67516b299f9a，Blob 64be0b268f72，末 b16489ed874c。D250.L1829／548c261b19d5 | R220-01 本批新增开放文档。 T220 L66（2780d44f4fac）称“L705 先把格式传入 format_worker_id”。WQ L652–654 声明接收缓冲、尺寸、wo。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持文档已闭 | 维持文档已闭。I249.L441／c0845af5d7da＝AD249.L526，I248.L471、I247.L432、I246.L465、I245.L457、I244.L398 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | OR220.L349／7b1b5b105f54，Blob 64be0b268f72，末 b16489ed874c。D250.L1830／e6c9ed670977 | R220-02 本批新增开放文档。 D220 L38（c3df84e8d81c）的 old_proof_preserved.original_R218_03 将历史签闭指到“I219 L144。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持文档已闭 | 维持文档已闭。I249.L442／950e175d3014＝AD249.L527，I248.L472、I247.L433、I246.L466、I245.L458、I244.L399 | MYOS2-LEAD-002-CODEX-REVIEW-220，01a291be-2b85-7f01-a924-69858d19dd32，2026-12-20T12:56:28+08:00 | OR220.L351／cc207fb15896，Blob 64be0b268f72，末 b16489ed874c。D250.L1831／d292a404cba3 | R220-03 本批新增开放文档。 D220 L37（6358f908f24e）把 historical_root_anchors 记为 69，同行 roots_per_alias 只有 45。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证。I249.L443／2b065ab09aa3＝AD249.L528，I248.L473、I247.L434、I246.L467、I245.L459、I244.L400 | MYOS2-LEAD-002-CODEX-EXEC-81，01a29312-a14a-72e3-9ca0-8627791b6056，2026-12-20T19:04:58.793+08:00 | D221@9810123f7254 L302／f2f9f8742b97，Blob 1e92fd7efea2，末 4c0c411e2459。D250.L1832／8145d30d0ed1 | folio 头位、阶和页地址跨度；它与设备页掩码属于不同对象，若要并用粒度单位仍须实证。 对象、实参与实际采用须在该门自己的范围取证。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持文档已闭 | 维持文档已闭。I249.L444／b32b6f4ee5aa＝AD249.L529，I248.L474、I247.L435、I246.L468、I245.L460、I244.L401 | MYOS2-LEAD-002-CODEX-REVIEW-221，01a29326-03e4-7ec2-8229-83337870442e，2026-12-20T19:23:54.406+08:00 | OR221.L338／54e4a67a5d8b，Blob 263cbabaad1c，末 47544d5e6d73。D250.L1833／724a26d53456 | R221-01 本批新增开放文档。 两图 H1 在第四个 operation 把位号和地址登记为 enum pageflags、ulong ，并把整个条件式结果登记为 bool。图 A 的。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持文档已闭 | 维持文档已闭。I249.L445／2217f4ae967e＝AD249.L530，I248.L475、I247.L436、I246.L469、I245.L461、I244.L402 | MYOS2-LEAD-002-CODEX-REVIEW-221，01a29326-03e4-7ec2-8229-83337870442e，2026-12-20T19:23:54.406+08:00 | OR221.L344／1d77cc601441，Blob 263cbabaad1c，末 47544d5e6d73。D250.L1834／b0a3c87165e5 | R221-02 本批新增开放文档。 冻结 D221 L302 的 /new_technical_gap/first_recorded_at 为上海 19:04:58.793（该行 f2f9f8。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证。I249.L446／f8d2b055fcc9＝AD249.L531，I248.L476、I247.L437、I246.L470、I245.L462、I244.L403 | MYOS2-LEAD-002-CODEX-EXEC-82，01a29342-5f0e-78b1-b3d7-f4415bd96701，2026-12-20T19:55:19.464+08:00 | D222@bff88e261b48 L367／83d85f2133a7，Blob 6162a2c185ce，末 7a03e5652157。D250.L1835／02cade301be3 | 配置地址选择与打印前缀。 同一 PF 与观察视图绑定后可共用。同一 PF 的域、bus/devfn 与可追的配置选择字坐标，对应 E08 的 p。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持文档已闭 | 维持文档已闭。I249.L447／28cb6e616405＝AD249.L532，I248.L477、I247.L438、I246.L471、I245.L463、I244.L404 | MYOS2-LEAD-002-CODEX-REVIEW-222，01a29356-b07e-7b93-a524-53bd4e871786，2026-12-20T20:17:57.450+08:00 | OR222.L237–239／da571303de76，Blob be1000e11558，末 14905e338469。D250.L1836／1ae781226481 | R222-01 · C3 的实际来源混入注释导航 P L143–145 的三行均是行注释，使用域号和带点号的另一格式模板。该窗 157 B、3 LF、5 TAB，摘要 3d7c927a21f。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证。I249.L448／04289a213b8c＝AD249.L533，I248.L478、I247.L439、I246.L472、I245.L464、I244.L405 | MYOS2-LEAD-002-CODEX-EXEC-83，01a29372-96a7-74a2-855e-ebb2352adf91，2026-12-20T20:47:01.755+08:00 | D223@f87b6085b1a0 L395／7aa15f6b03a5，Blob 62bc7bbd29f8，末 bd7571b9f407。D250.L1837／05654d12557f | 待处理信号码、过滤条件和选中的信号。 对象、实参与实际采用须在该门自己的范围取证。 已核 22 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持文档已闭 | 维持文档已闭。I249.L449／ddf57dc98667＝AD249.L534，I248.L479、I247.L440、I246.L473、I245.L465、I244.L406 | MYOS2-LEAD-002-CODEX-REVIEW-223，01a29388-0050-7c21-9f0f-dfa86ec67c02，2026-12-20T21:11:26.229+08:00 | OR223.L235–237／3238be2c1c4a，Blob 5e9a02bd6940，末 4f71a7882651。D250.L1838／b2d41e70d828 | R223-01 · 入口格的初值、局部类型与读字出处 293 要求把内层初始 int 0、两个原字及过滤逐层追踪，并逐格区分定义和实际消费。A、B 均在八个实取 L1 和四个实取 L4 的 v。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证。I249.L450／f9112edbd39b＝AD249.L535，I248.L480、I247.L441、I246.L474、I245.L466、I244.L407 | MYOS2-LEAD-002-CODEX-EXEC-84，01a293a2-fa5b-78f0-974c-870a76ac0865，2026-12-20T21:36:28.016+08:00 | D224@1031eea0aeac L416／6e3d503a5491，Blob 03eb91bfa6d5，末 0024dfcd7488。D250.L1839／40b9fd9d6eff | FAT 短项首簇半字与大小。 对象、实参与实际采用须在该门自己的范围取证。 已核 22 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持文档已闭 | 维持文档已闭。I249.L451／aaeea5388a98＝AD249.L536，I248.L481、I247.L442、I246.L475、I245.L467、I244.L408 | MYOS2-LEAD-002-CODEX-REVIEW-224，01a293b4-afe2-7703-b02f-032955559976，2026-12-20T21:59:10.227+08:00 | OR224.L316／aaef8157cfc4，Blob 720915410e09，末 a8f1f213ebec。D250.L1840／faec2b03d752 | R224-01（本席首登，OPEN）限于报告对前件已签时刻的出典。T L38 给出 D_frozen_at，T L33 的 D 项仅登记 L42 的 R223_01_status。该原行没有冻结时标。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证。I249.L452／d70b8db23e7e＝AD249.L537，I248.L482、I247.L443、I246.L476、I245.L468、I244.L409 | MYOS2-LEAD-002-CODEX-EXEC-85，01a293cd-2dde-72b1-b120-daf3a098d20e，2026-12-20T22:19:23.910+08:00 | D225@edd14796a535 L40／f7ae2f8afa7d，Blob 44f958b07364，末 9a4967f10fda。D250.L1841／45f502d23d74 | 信号掩码首字编辑及哨兵。 对象、实参与实际采用须在该门自己的范围取证。 已核 22 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持文档已闭 | 维持文档已闭。I249.L453／544b51e800fe＝AD249.L538，I248.L483、I247.L444、I246.L477、I245.L469、I244.L410 | MYOS2-LEAD-002-CODEX-REVIEW-225，01a293df-315e-7132-9b55-152343c92dfa，2026-12-20T22:46:44.195+08:00 | OR225.L327–329／44f789e363f7，Blob 5e72aa415134，末 11fb54909172。D250.L1842／523df9561204 | R225-01 · M、T 的 U225 实际登记出处 本批新增开放文档。 固定 exec edd14796a535 的 M L43 将本批作者冻结账列为 189，M。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证。I249.L454／2a6120a90674＝AD249.L539，I248.L484、I247.L445、I246.L478、I245.L470、I244.L411 | MYOS2-LEAD-002-CODEX-EXEC-86，01a293fc-6e9b-7443-966d-da8e495a920c，2026-12-20T23:13:14.678+08:00 | D226@24f58445072b L43／bc1f93b071ab，Blob bd9fe22ce6c9，末 82c4eac56fc1。D250.L1843／b7a48c2e0811 | 工作池查询、worker 回收及活动条件。 对象、实参与实际采用须在该门自己的范围取证。 已核 22 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持文档已闭 | 维持文档已闭。I249.L455／adbb014b20b4＝AD249.L540，I248.L485、I247.L446、I246.L479、I245.L471、I244.L412 | MYOS2-LEAD-002-CODEX-REVIEW-226，01a29411-bec4-7130-8899-755562716f67，2026-12-20T23:44:52.419+08:00 | OR226.L315／bb8cf887cee8，Blob c1926bb0d6ab，末 e41921add542。D250.L1844／1c386fed425b | R226-01 · 两个首登引注把全文摘要配给了局部行窗。 M226 L63 与 T226 L121 均在本批 U226-01 登记事实旁写 FIRST226 L2–22 f87e69af1a。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持文档已闭 | 维持文档已闭。I249.L456／183ade205a98＝AD249.L541，I248.L486、I247.L447、I246.L480、I245.L472、I244.L413 | MYOS2-LEAD-002-CODEX-REVIEW-226，01a29411-bec4-7130-8899-755562716f67，2026-12-20T23:44:52.419+08:00 | OR226.L325／143b8f31d06b，Blob c1926bb0d6ab，末 e41921add542。D250.L1845／619613e83fd8 | R226-02 · 历史签署索引的精确键解析为不同类型。 D226 L49 的 /0 把 ke。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证。I249.L457／385fa0db82ca＝AD249.L542，I248.L487、I247.L448、I246.L481、I245.L473、I244.L414 | MYOS2-LEAD-002-CODEX-EXEC-87，01a2942f-eed8-7cd1-a93d-402504678354，2026-12-21T00:11:30.993+08:00 | D227@4e2486c25b41 L41／5a277a45ec9c，Blob aea4ec745128，末 03bc4663ba9a。D250.L1846／080d69af4795 | E820 物理地址和内存类型，并非配置空间偏移。 对象、实参与实际采用须在该门自己的范围取证。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持文档已闭 | 维持文档已闭。I249.L458／6eaf06273ae9＝AD249.L543，I248.L488、I247.L449、I246.L482、I245.L474、I244.L415 | MYOS2-LEAD-002-CODEX-REVIEW-227，01a29442-8771-7ca1-9855-47910cbf057e，2026-12-21T00:35:24.641+08:00 | OR227.L277–286／f13018491258，Blob be16a45c9bb1，末 3b412a4eab3a。D250.L1847／8394d42a46d3 | 开放。U227-01 的专题范围与准入条件有文字依据，其中一个标为实际合同依据的行窗只含 LF。固定合同 f136ed。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证。I249.L459／cb75a22b07bd＝AD249.L544，I248.L489、I247.L450、I246.L483、I245.L475、I244.L416 | MYOS2-LEAD-002-CODEX-EXEC-88，01a2945f-02de-7380-96ba-63797f59c4c8，2026-12-21T01:08:35.453+08:00 | D228@653a77340578 L43／b6be043c02b3，Blob 3dd9c3427c38，末 3c7cf68c3208。D250.L1848／d5c34dacc15c | clocksource 周期和纳秒换算。 对象、实参与实际采用须在该门自己的范围取证。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持文档已闭 | 维持文档已闭。I249.L460／2dbbd05799be＝AD249.L545，I248.L490、I247.L451、I246.L484、I245.L476、I244.L417 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | OR228.L335／ccab1745561d，Blob 06d5971f2012，末 19849ea51747。D250.L1849／75f20e1d069f | 构建条件的两处行窗。 T L28–29 的 /source_ranges/CY.L。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持文档已闭 | 维持文档已闭。I249.L461／618079c3cee5＝AD249.L546，I248.L491、I247.L452、I246.L485、I245.L477、I244.L418 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | OR228.L339／3f962ccb981c，Blob 06d5971f2012，末 19849ea51747。D250.L1850／6587699fe249 | 16 项项目规范的完整 ref。 M L26（d110e4c83fe6）/sour。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持文档已闭 | 维持文档已闭。I249.L462／7e0a256e7764＝AD249.L547，I248.L492、I247.L453、I246.L486、I245.L478、I244.L419 | MYOS2-LEAD-002-CODEX-REVIEW-228，01a29474-dbe7-7302-97fe-c183f274476b，2026-12-21T01:30:00.136+08:00 | OR228.L341／f3b708bd47e0，Blob 06d5971f2012，末 19849ea51747。D250.L1851／3eaed5049d09 | 六条金丝雀原行的比较时点。 C298 L281（a61ea0916e08）要求登记。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证。I249.L463／ef753486a773＝AD249.L548，I248.L493、I247.L454、I246.L487、I245.L479、I244.L420 | MYOS2-LEAD-002-CODEX-EXEC-89，01a29493-df40-7b93-a245-220a81502201，2026-12-21T02:05:11.210493+08:00 | D229@bbab61ed8fc5 L44／982ee9bada3a，Blob fd3b4d568a2e，末 a8a9028fab5d。D250.L1852／0a0ab2f83697 | ktime 差值、时基及 int/bool 消费。 对象、实参与实际采用须在该门自己的范围取证。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持文档已闭 | 维持文档已闭。I249.L464／5627fb35386b＝AD249.L549，I248.L494、I247.L455、I246.L488、I245.L480、I244.L421 | MYOS2-LEAD-002-CODEX-REVIEW-229，01a294a7-a7c7-7360-a04a-958b422c9835，2026-12-21T02:25:53.957+08:00 | OR229.L375／4be5691ebe90，Blob 2258dbcbfac9，末 f2a5b1209873。D250.L1853／b65feac86087 | 本席首次登记 ，签为本批新增开放文档。D229 L44 的 /new_technical_gap/rela。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证。I249.L465／c2b63760461f＝AD249.L550，I248.L495、I247.L456、I246.L489、I245.L481、I244.L422 | MYOS2-LEAD-002-CODEX-EXEC-90，01a294c2-3080-7433-97fa-760762b0b96e，2026-12-21T02:51:28.323760+08:00 | D230@a17d072bca0f L43／7842da0ce81f，Blob 459cf9b5ac2b，末 9d4b754a7d07。D250.L1854／549bd5689768 | FAT 游标入口、盘面读取和布尔结果。 对象、实参与实际采用须在该门自己的范围取证。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持文档已闭 | 维持文档已闭。I249.L466／3f05eb4ee3e1＝AD249.L551，I248.L496、I247.L457、I246.L490、I245.L482、I244.L423 | MYOS2-LEAD-002-CODEX-REVIEW-230，01a294d0-e160-7513-9ed7-da2d0ee67d63，2026-12-21T03:08:36.961+08:00 | OR230.L132／ce9e909184f7，Blob b8d5866bdd9f，末 4d4e54965a32。D250.L1855／ddf97a6f90a4 | 本席首次登记 。C300 L408 明定“D229 自身以 /author_signature 与实头各键独立登记。”。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:231:U231-01 | 维持技术待证 | 维持技术待证。I249.L467／f493b663ff76＝AD249.L552，I248.L497、I247.L458、I246.L491、I245.L483、I244.L424 | MYOS2-LEAD-002-CODEX-EXEC-91，01a2afde-8106-77d0-bc93-a272e57ba1d5，2026-12-26T09:14:53.262042+08:00 | D231@93e971b89b89 L44／4a1db84c7b3b，Blob 9fb8afaa2820，末 5d8aa9e7571c。D250.L1856／ba382f0092a3 | VFS inode/superblock 标志和四个消费者。 对象、实参与实际采用须在该门自己的范围取证。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持文档已闭 | 维持文档已闭。I249.L468／c70c7b9f4e38＝AD249.L553，I248.L498、I247.L459、I246.L492、I245.L484、I244.L425 | MYOS2-LEAD-002-CODEX-REVIEW-231，01a2afef-fc1d-7303-889c-5a2e5740414a，2026-12-26T09:34:04.655+08:00 | OR231.L133–135／57baea905937，Blob d450540538dd，末 834a12ce24c9。D250.L1857／96d3b9cae77b | R231-01 D231 三处历史图来源窗缺五格 D231 L408 的三个 /range 原样承接 D230。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:232:U232-01 | 维持技术待证 | 维持技术待证。I249.L469／acc9b310c475＝AD249.L554，I248.L499、I247.L460、I246.L493、I245.L485、I244.L426 | MYOS2-LEAD-002-CODEX-EXEC-92，01a2b00e-34ab-7e13-8a97-2e14298714f9，2026-12-26T10:06:28.313459+08:00 | D232@96d61c257a5b L39／b68a07fa1147，Blob 850cb82bdc8b，末 962b55eb5393。D250.L1858／c3a33cdda01f | 根表选路、六实参与各槽流转。 同一 PF 与观察视图绑定后可共用。同构建同总线的根配置两读写槽、实际回调及读请求归属。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持文档已闭 | 维持文档已闭。I249.L470／4d39865d5622＝AD249.L555，I248.L500、I247.L461、I246.L494、I245.L486、I244.L427 | MYOS2-LEAD-002-CODEX-REVIEW-232，01a2b020-a6d0-7a31-8e63-39cfcc561dd4，2026-12-26T10:28:28.128+08:00 | OR232.L162–164／ce0667f3cd1a，Blob f4a36b28a065，末 15873018067c。D250.L1859／6f05e85c4d63 | R232-01 的原笔与 100 个实际属性键 D232 L4120 的 /retained_historical_graphs/B 整行含尾为 0，SHA 68c7a68。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持文档已闭 | 维持文档已闭。I249.L471／22a66e958e7a＝AD249.L556，I248.L501、I247.L462、I246.L495、I245.L487、I244.L428 | MYOS2-LEAD-002-CODEX-REVIEW-232，01a2b020-a6d0-7a31-8e63-39cfcc561dd4，2026-12-26T10:28:28.128+08:00 | OR232.L280–282／072c8fda31ca，Blob f4a36b28a065，末 15873018067c。D250.L1860／12d815d56487 | R232-02 的授权原句与首笔 C302 L433 明列“引用上段须切实质句及含尾指纹”。上段 L431 是一条完整的授权与同次证据条件，L432 是空行，L433 有独立的作者办理要求。单。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:233:U233-01 | 维持技术待证 | 维持技术待证。I249.L472／70e15216c2a9＝AD249.L557，I248.L502、I247.L463、I246.L496、I245.L488、I244.L429 | MYOS2-LEAD-002-CODEX-EXEC-93，01a2b03f-69ca-7831-80fd-d47814ffd893，2026-12-26T11:00:55.073221+08:00 | D233@1887885a9b4a L460–480／3e204b809a49，Blob 907ed5d9a69c，末 d6d1dd82d8ec。D250.L1861／38a431485b51 | ATA 物理端口的 W78、队列深度与软件标签。 对象、实参与实际采用须在该门自己的范围取证。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持文档已闭 | 维持文档已闭。I249.L473／03501d187ce0＝AD249.L558，I248.L503、I247.L464、I246.L497、I245.L489、I244.L430 | MYOS2-LEAD-002-CODEX-REVIEW-233，01a2b054-b787-7681-81ab-3d1056f227a6，2026-12-26T11:25:34.542+08:00 | OR233.L163–165／eb0daa5cfdde，Blob 21670cf4c61f，末 98229210bda6。D250.L1862／26aeeb3c3d65 | R233-01 首登与独立复现 D233 L332、333 将第 226、227 批的原关联分别指向 D231 L328、329 的 related_original_fields。两组原数据。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:234:U234-01 | 维持技术待证 | 维持技术待证。I249.L474／52aac6056f0c＝AD249.L559，I248.L504、I247.L465、I246.L498、I245.L490、I244.L431 | MYOS2-LEAD-002-CODEX-EXEC-94，01a2b072-6d4b-7f93-9377-9a12ebbeba23，2026-12-26T11:55:39.638757+08:00 | D234@18df5fdb3297 L455–475／297e975d3efc，Blob b7e19df11492，末 dc553b1e3d72。D250.L1863／3cd0dcf98e00 | 受限头查找及 next 终止过程。 同一 PF 与观察视图绑定后可共用。只有实际指向同一 PF 的 0x0010 扩展窗时，复用 b、32 位 H、ID/版本/next、调用归属。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持文档已闭 | 维持文档已闭。I249.L475／484970c51925＝AD249.L560，I248.L505、I247.L466、I246.L499、I245.L491、I244.L432 | MYOS2-LEAD-002-CODEX-REVIEW-234，01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0，2026-12-26T12:19:26.415+08:00 | OR234.L159–161／cd7d52e3f634，Blob 0f10930d4173，末 c6b2a8f7bfc2。D250.L1864／d141df64583c | R234-01 五个旧图格的前审行错位 D234.L423 的 /remap 含五个 cell 和五组 review。该整行 0/。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:235:U235-01 | 维持技术待证 | 维持技术待证。I249.L476／c66c9b141354＝AD249.L561，I248.L506、I247.L467、I246.L500、I245.L492、I244.L433 | MYOS2-LEAD-002-CODEX-EXEC-95，01a2b0aa-f251-7f13-942b-d99dc2c13315，2026-12-26T12:58:37.533612+08:00 | D235@86f1323a969d L465–485／eb5296da3e9c，Blob 6b8123553def，末 1402728775d4。D250.L1865／05a9d776a534 | 传统 0x10 的链路速度/宽度/支持向量。 同一 PF 与观察视图绑定后可共用。同一 PF 若与旧链路所读功能一致，可复用配置来源和功能坐标。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| MyOS2:236:U236-01 | 维持技术待证 | 维持技术待证。I249.L477／aec0e36c0a79＝AD249.L562，I248.L507、I247.L468、I246.L501、I245.L493、I244.L434 | MYOS2-LEAD-002-CODEX-EXEC-96，01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00，2026-12-26T18:45:51.761595+08:00 | D236@360b02f915bb L441–461／df6bdd331424，Blob 4ec1186c6baf，末 74958982dc18。D250.L1866／d9e785c12aa1 | 传统头型、BAR 槽、64 位搭档和 ROM 原字。 同一 PF 与观察视图绑定后可共用。同次同一功能的配置路由、原偏移与视图身份。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 维持文档已闭 | 维持文档已闭。I249.L478／c2a2732fb634＝AD249.L563，I248.L508、I247.L469、I246.L502、I245.L494、I244.L435 | MYOS2-LEAD-002-CODEX-REVIEW-236，01a2b203-d90b-73c1-b5e8-184a87518297，2026-12-26T19:19:16.089+08:00 | OR236.L153–155／c8695fc94e83，Blob a7d12dd6dbc3，末 fb54b3b359fb。D250.L1867／b1a64b348d37 | R236-01 D 的第 450 行出典缺项 D 的新技术门使用四个不同位置。D236.L459 的 /implem。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:237:U237-01 | 维持技术待证 | 维持技术待证。I249.L479／52aebb876220＝AD249.L564，I248.L509、I247.L470、I246.L503、I245.L495、I244.L436 | MYOS2-LEAD-002-CODEX-EXEC-97，01a2b226-d91e-7e12-a78e-161d168dae67，2026-12-26T19:50:16.641381+08:00 | D237@e355cab05900 L465–485／3ba99d4f6807，Blob c0d0467dc143，末 0f80bd3bb53f。D250.L1868／593c0ab74f12 | 桥转发窗低高段和平台消费者。 同一 PF 与观察视图绑定后可共用。只有桥本身与本题 PF 确为同一功能时可复用坐标、角色与视图时点。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 维持文档已闭 | 维持文档已闭。I249.L480／99d4bb791543＝AD249.L565，I248.L510、I247.L471、I246.L504、I245.L496、I244.L437 | MYOS2-LEAD-002-CODEX-REVIEW-237，01a2b23d-9e86-71f3-b040-87aeb5fbc3d0，2026-12-26T20:23:10.660+08:00 | OR237.L177–179／764bb8e008b8，Blob 32db96860460，末 6489d207d4a3。D250.L1869／ade89ced14a6 | R237-01 符号命中没有完整的本件单行出处 E237.L28 的 /consumption_index/symbol_search 给出 12 个符号在三个版本的文件数、行数及 defin。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 维持文档已闭 | 维持文档已闭。I249.L481／09cb67d1fc9f＝AD249.L566，I248.L511、I247.L472、I246.L505、I245.L497、I244.L438 | MYOS2-LEAD-002-CODEX-REVIEW-237，01a2b23d-9e86-71f3-b040-87aeb5fbc3d0，2026-12-26T20:23:10.660+08:00 | OR237.L209–211／7fc166ba3af2，Blob 32db96860460，末 6489d207d4a3。D250.L1870／f62bbd460a38 | R237-02 U236-01 的判据索引与冻结位置 FIRST237.L5264 的 /first_comparison/MyOS2:236:U236-01/original_criteri。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:238:U238-01 | 维持技术待证 | 维持技术待证。I249.L482／43c616812530＝AD249.L567，I248.L512、I247.L473、I246.L506、I245.L498、I244.L439 | MYOS2-LEAD-002-CODEX-EXEC-98，01a2b263-b3d8-7ff0-8187-4702f0dd1a2d，2026-12-26T20:58:40.191626+08:00 | D238@4d0667cc35aa L8252–8272／561780e99b54，Blob e52b0c25856c，末 444ac9856317。D250.L1871／7a6e122ad83f | 传统 0x01 的 PMC、PMCSR 半字及其查询。 同一 PF 与观察视图绑定后可共用。同次同一 PF 的配置读取来源与功能身份。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| MyOS2:239:U239-01 | 维持技术待证 | 维持技术待证。I249.L483／b7079f1d055b＝AD249.L568，I248.L513、I247.L474、I246.L507、I245.L499、I244.L440 | MYOS2-LEAD-002-CODEX-EXEC-99，01a2b2a5-35a5-77d3-b84c-e9d409838023，2026-12-26T22:13:13.491278+08:00 | D239@543c9318f48f L880–900／3520b25f958c，Blob 89b0ab70df72，末 4569b0e1b306。D250.L1872／332cf6bb4030 | 传统 0x10 的负载和读请求尺寸，字段原位和类型独立。 同一 PF 与观察视图绑定后可共用。同次同一 PF 的功能坐标及读取时点。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01 | 维持文档已闭 | 维持文档已闭。I249.L484／32da928bf078＝AD249.L569，I248.L514、I247.L475、I246.L508、I245.L500、I244.L441 | MYOS2-LEAD-002-CODEX-REVIEW-239，01a2b2bf-6693-7d20-8b71-b98ad239c7ac，2026-12-26T22:44:57.831098+08:00 | OR239.L163／e57bd06da93d，Blob 72ff0816e4c4，末 6c3bd7a94cd8。D250.L1873／fde80f371eb1 | R239-01 · 原件 2ad44456e4cf。A239.L25、B239.L25 均把限定 ID MyOS2:239:U239-01 直接写为待证。两行含尾 SHA 分别为 de09331fa2。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02 | 维持文档已闭 | 维持文档已闭。I249.L485／4bb76b739ac5＝AD249.L570，I248.L515、I247.L476、I246.L509、I245.L501、I244.L442 | MYOS2-LEAD-002-CODEX-REVIEW-239，01a2b2bf-6693-7d20-8b71-b98ad239c7ac，2026-12-26T22:44:57.831098+08:00 | OR239.L167–169／f829f264a33b，Blob 72ff0816e4c4，末 6c3bd7a94cd8。D250.L1874／3ac61f06c89b | R239-02 · 原件 d1877042545e。C309.L152 要求对每一槽列出后签消费。E239.L94 的 /Q01 至 Q19 均给出定。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:240:U240-01 | 维持技术待证 | 维持技术待证。I249.L486／327a4c0e070e＝AD249.L571，I248.L516、I247.L477、I246.L510、I245.L502、I244.L443 | MYOS2-LEAD-002-CODEX-EXEC-100，01a2b2eb-6e12-7411-99e1-63f165ffdbac，2026-12-26T23:24:36.764624+08:00 | D240@d061f4e639bd L950–970／677afdf239e6，Blob 647877a061ad，末 5050fb630952。D250.L1875／1e3fd328dcd0 | 传统插槽原字、物理在位与指示。 同一 PF 与观察视图绑定后可共用。实际端口自身为同一 PF 才共用配置视图和位置归属。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| MyOS2:241:U241-01 | 维持技术待证 | 维持技术待证。I249.L487／559b27a147c8＝AD249.L572，I248.L517、I247.L478、I246.L511、I245.L503、I244.L444 | MYOS2-LEAD-002-CODEX-EXEC-101，01a2b5dd-f094-7cb2-a7c6-f4b6d058f47d，2026-12-27T13:09:41.582692+08:00 | D241@3dbc6507b24f L937–957／627b27fbe2c7，Blob 797d9ad2d5f1，末 171eb80954cc。D250.L1876／17a27bf8a8c4 | 0x0004 功率预算选择事务、请求条目及读取次序。 同一 PF 与观察视图绑定后可共用。同次同一 PF 的扩展配置视图和调用来源。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01 | 维持文档已闭 | 维持文档已闭。I249.L488／23950d6ea6b3＝AD249.L573，I248.L518、I247.L479、I246.L512、I245.L504、I244.L445 | MYOS2-LEAD-002-CODEX-REVIEW-241，01a2b5fa-316f-70d1-8cc0-061cea8dc10a，2026-12-27T13:53:39.967838+08:00 | OR241.L164／6d65b85ab3a3，Blob ab2c0aa2b58f，末 25544a03d0f5。D250.L1877／5e6326e53f9a | R241-01 签 OPEN。 上海 2026-12-27T13:37:52.853344+08:00，首退原件短 SHA 25526c1f7cda。作者认定 U222「该门只凭坐标与访问轨迹。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02 | 维持文档已闭 | 维持文档已闭。I249.L489／76ef594f4ea9＝AD249.L574，I248.L519、I247.L480、I246.L513、I245.L505、I244.L446 | MYOS2-LEAD-002-CODEX-REVIEW-241，01a2b5fa-316f-70d1-8cc0-061cea8dc10a，2026-12-27T13:53:39.967838+08:00 | OR241.L184／a527c6dad99b，Blob ab2c0aa2b58f，末 25544a03d0f5。D250.L1878／dea1c8669777 | R241-02 签 OPEN。 上海 2026-12-27T13:47:22.852370+08:00，首退原件短 SHA aabd5f005ee0。C311.L447 要求把旧门的对象、授权。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:242:U242-01 | 维持技术待证 | 维持技术待证。I249.L490／5abf26535ce0＝AD249.L575，I248.L520、I247.L481、I246.L514、I245.L506、I244.L447 | MYOS2-LEAD-002-CODEX-EXEC-102，01a2b626-4a23-7f73-85c6-e1a08bb4b93e，2026-12-27T14:37:12.645596+08:00 | D242@5df11af3e106 L887–907／570d4abb6335，Blob b598ce42ceb0，末 9bd1f8f38a8a。D250.L1879／127c849ed0a7 | 同卷 FSInfo、真实默认初始化和分配表项消费者。 对象、实参与实际采用须在该门自己的范围取证。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01 | 维持文档已闭 | 维持文档已闭。I249.L491／0b8d42a82468＝AD249.L576，I248.L521、I247.L482、I246.L515、I245.L507、I244.L448 | MYOS2-LEAD-002-CODEX-REVIEW-242，01a2b649-8c17-7002-baba-86b5e82018f4，2026-12-27T15:21:24.560323+08:00 | OR242.L230／c6c664524fb8，Blob 88e127c54bf8，末 5314f607ffe3。D250.L1880／1d039b5c0c21 | R242-01 OPEN。 M.L499–505 原窗 7d9b6c799d51，M.L501–503 原行 f6245b6a45a9。fs_type_s FAT32_fs_type = 开始。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:243:U243-01 | 维持技术待证 | 维持技术待证。I249.L492／74667b41d066＝AD249.L577，I248.L522、I247.L483、I246.L516、I245.L508、I244.L449 | MYOS2-LEAD-002-CODEX-EXEC-103，01a2b676-c112-7bb0-9b8d-e752b02c0a46，2026-12-27T15:59:36.399239+08:00 | D243@248f7d64c185 L954–974／2258f5677dab，Blob 7f0b35cc318a，末 f06448194534。D250.L1881／91881ef931ba | 传统 MSI/MSI-X 控制、消息描述、BIR 和向量结果。 同一 PF 与观察视图绑定后可共用。同次同一 PF 的功能与配置原字来源绑定。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01 | 维持文档已闭 | 维持文档已闭。I249.L493／41fa99edd03c＝AD249.L578，I248.L523、I247.L484、I246.L517、I245.L509、I244.L450 | MYOS2-LEAD-002-CODEX-REVIEW-243，01a2b695-bf7d-77a1-b86c-208bd2eac294，2026-12-27T16:41:46.210754+08:00 | OR243.L229–231／0b2c3de738df，Blob e3fec1f57ba6，末 0a3221cc08a6。D250.L1882／91bc3c8d9c55 | 本席首退 R243-01 与 D00-243 R243-01 在本席原生轮首次登记于 2026-12-27T16:32:00.091344+08:00，本人自检首退条目按紧凑 JSON 的短签。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:244:U244-01 | 维持技术待证 | 维持技术待证。I249.L494／d2dbf22cbfde＝AD249.L579，I248.L524、I247.L485、I246.L518、I245.L510、I244.L451 | MYOS2-LEAD-002-CODEX-EXEC-104，01a2b6c2-286b-78e2-b766-5aea96113753，2026-12-27T17:19:14.366661+08:00 | D244@2e03e7f85cb8 L1025–1045／1e824de5c4f6，Blob 7608a74ba5e8，末 32d9b8c33f91。D250.L1883／8b7d05931490 | 传统 PCIe 的设备报告、根控制与角色。 同一 PF 与观察视图绑定后可共用。同次同一 PF 的功能坐标、观察窗和读取者身份。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01 | 维持文档已闭 | 维持文档已闭。I249.L495／e942acd17bd8＝AD249.L580，I248.L525、I247.L486、I246.L519、I245.L511、I244.L452 | MYOS2-LEAD-002-CODEX-REVIEW-244，01a2b6e2-89e8-79c1-837a-4b1c26d9ac98，2026-12-27T18:10:19.919866+08:00 | OR244.L255／aa24ef05ade7，Blob bee5d0f4515a，末 fbca3834dbeb。D250.L1884／22b370c54df8 | R244-01 OPEN，正式文档首退。 D244.L1047（含尾 5e38ef5bd1cd）的 /first_signature_and_sample/sample_references_。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:245:U245-01 | 维持技术待证 | 维持技术待证。I249.L496／c74c3d817951＝AD249.L581，I248.L526、I247.L487、I246.L520、I245.L512 | MYOS2-LEAD-002-CODEX-EXEC-105，01a2b717-2832-70b0-853d-176c536013ec，2026-12-27T18:50:54.359942+08:00 | D245@65de55f7a5ef L586–606／3c5aa8b4f6e9，Blob 9e9a2d64b995，末 29e33702e4ad。D250.L1885／28e202b1d1bb | 另一端、传统 ASPM、CLKREQ 及链路状态。 同一 PF 与观察视图绑定后可共用。PF 是旧物理链路的确切一端时可用该端的 BDF 与同次取数标识。 已核 20 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-01 | 维持文档已闭 | 维持文档已闭。I249.L497／bf2ed5427a08＝AD249.L582，I248.L527、I247.L488、I246.L521、I245.L513 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:26:18.287257+08:00 | REVIEW245.L2–181／375e17f3948b，首审发表 I245.L133／85dc8282f7fb。D250.L1886／77339c25dd5d | 原退涉及签时早于所引 P13。七个原行与真实次序均可回开，247 已单签闭合 a8c3118d261d。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-02 | 维持文档已闭 | 维持文档已闭。I249.L498／d73afe334930＝AD249.L583，I248.L528、I247.L489、I246.L522、I245.L514 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:28:04.538877+08:00 | REVIEW245.L182–439／f84b50fe3dc6，首审发表 I245.L134／7a9b984d61a6。D250.L1887／7c0c9a62a673 | 四对十二窗经 T 的实物消费关系核实，前次保留签 0e7d15bdb313。首次诊断和前判已按本行的固定原件与签署对回。 |
| CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-03 | 维持文档已闭 | 维持文档已闭。I249.L499／7b25f1103b80＝AD249.L584，I248.L529、I247.L490、I246.L523、I245.L515 | MYOS2-LEAD-002-CODEX-REVIEW-245，01a2b733-7b61-71a2-94b7-8c681afc1d9d，01a2b733-965c-7480-ad9f-7c1eb662dd7c，2026-12-27T19:31:40.621903+08:00 | REVIEW245.L3196–4678／21f5960c4a6b，首审发表 I245.L135／dab6a9e5ef19。D250.L1888／ca6982e15f73 | 138个初发诊断向63份原审回取。247 的本笔闭合签 eb24dabff7c0。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:246:U246-01 | 维持技术待证 | 维持技术待证。I249.L500／04f43913676c＝AD249.L585，I248.L530、I247.L491、I246.L524 | MYOS2-LEAD-002-CODEX-EXEC-106，01a2b764-20b1-7943-989e-10bb71f28c02，2026-12-27T20:16:04.779651+08:00 | D246@ac55374e0122 L47／64864d339d21，Blob e42c1a0a24d7，末 4de11cc58a09。D250.L1889／444ce476eddb | 传统 v2 LTR 与 0x18/0x1e 阈值、各自解释者。 同一 PF 与观察视图绑定后可共用。实证相同的功能、构建及连续配置观察视图。 已核 15 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。 |
| CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246::R246-01 | 维持文档已闭 | 维持文档已闭。I249.L501／d469d474a3cf＝AD249.L586，I248.L531、I247.L492、I246.L525 | MYOS2-LEAD-002-CODEX-REVIEW-246，01a2b782-6621-7d71-a196-566d105685f5，01a2b782-7516-7d72-9a5f-68df69063bcb，2026-12-27T20:52:44.829711+08:00 | REVIEW246.L8500–8547／e0ecd0a5d6c4，首审发表 I246.L195／01ba4719c80b。D250.L1890／25c41f3143cc | 25个本机来源在247按批号、原角色与短签回开。保持闭合原签 2686c9c96d30。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:247:U247-01 | 维持技术待证 | 维持技术待证。I249.L502／265d3ff25b8e＝AD249.L587，I248.L532、I247.L493 | MYOS2-LEAD-002-CODEX-EXEC-107，01a2b7af-860a-73c1-9329-14e0f02293ca，01a2b7af-959c-7213-9462-6988be66937b，2026-12-27T21:43:23.044183+08:00 | D247@2d007caa6834 L6519／ef91fd978f03，Blob d075ff8e0d87，末 6976e51813a8。D250.L1891／7559618a91c1 | 同卷 FAT 短项查找、返回 inode 和六个时间字。 对象、实参与实际采用须在该门自己的范围取证。 已核 19 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247::R247-01 | 维持文档已闭 | 本期签闭。I249.L503／f30afbf7a4ed＝AD249.L588，I248.L533、I247.L494 | MYOS2-LEAD-002-CODEX-REVIEW-247，01a2b7d9-6e9d-79d1-87ef-4b9ad6dafbe8，01a2b7d9-8263-7621-82b5-42431cdf3f6c，2026-12-27T22:34:41.782164+08:00。本席 57a2a9549ea0，2026-12-28 01:48:42.779080 | ASC247R.L6043–6147／1e90ff79dd3a，首审发表 I247.L100／2ff5edd4f2aa。D250.L1892／1328f6741daa | 原 Q27 为文件级对象，三项成员绑定。D/E 各自实取采纳档 L8、L19–23 及完整有序数组，29槽和旧传播逐处对齐。成员单签 CLOSED。首次诊断和前判已按本行的固定原件与签署对回。 |
| MyOS2:248:U248-01 | 维持技术待证 | 维持技术待证。I249.L504／ce168c7977e6＝AD249.L589，I248.L534 | MYOS2-LEAD-002-CODEX-EXEC-108，01a2b812-54cd-7193-ab70-66a65bbf1760，01a2b812-661c-7233-843f-3c583c3c044e，2026-12-27T23:31:33.282161+08:00 | D248@773ea4f31cef L1767–2534／d3e6558f2a8a，Blob 78eadfdae6f5，末 0e71c392384d。D250.L1893／6a3637cfa6d1 | 0x0002/0x0009 VC 端口计数、资源项 j 与控制/协商原字。 同一 PF 与观察视图绑定后可共用。同一可识别 PF 的配置采集来源、范围和实际观察次序。 已核 22 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| MyOS2:249:U249-01 | 维持技术待证 | 本期新增技术待证。I249.L505／2e808040d9b2＝AD249.L590 | MYOS2-LEAD-002-CODEX-EXEC-109，01a2b86e-3da8-7441-830b-24441adb3fbe，01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e，2026-12-28 01:09:11.910906 | D249@bd9bffee224a L5488–5650／ecc9db97111c，Blob 80041aa1c29f，末 985d6305b9ae。D250.L1894／c985435c2ddb | 0x0015 H/C/T、传统 Y/Z、大小请求的换算和实际采用。 同一 PF 与观察视图绑定后可共用。同一可识别 PF、构建、配置采集与使用者归属；两个扩展头各自读取。 已核 21 个直接字段，实质键 scope、authorization_needed、evidence_needed、reopen_when。 |
| CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249::R249-01 | 续开文档 | 本期首次开放文档。I249.L506／2e9a2736ae05＝AD249.L591 | MYOS2-LEAD-002-CODEX-REVIEW-249，01a2b891-fce8-7260-ad8e-5d2e3aaf710e，01a2b892-0ad2-7fe2-9db6-731104387aab，2026-12-28 01:57:29.945274。本席 4f98739e763e | I249.L519／56f88fdd0e1f，E249.L26059–26061／ea35f073b772。D250.L1895／ab90be65a4a6 | 二十处实访与十六处上游值已重获。每一退项的两个上级键都含下一键首行，紧凑原件七个值缺字节段。 |
| MyOS2:250:U250-01 | 本期新增技术待证 | 250 作者冻结后首审维持 | MYOS2-LEAD-002-CODEX-EXEC-110，01a2ba21-d988-7300-a515-9cca04aa7079，01a2ba21-e1d0-7582-bf0f-d994efa536c0，2026-12-28T09:03:22.439819+08:00 | 首次具名 ce1c42722c11，D250.L914 起，FIRST 96 格及 99 门比较 | 未取得指定构建、同一 PF、全部配置原字及读取次序、真实 j、目标归属和页选择实际采用。静态/运行断言阻断 false/true。 |
| CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250::R250-01 | 本期首次开放文档 | 作者冻结时本批 D00 为空，独审首诊 | MYOS2-LEAD-002-CODEX-REVIEW-250，01a2ba47-7cf9-7d00-b30b-327d31eb187f，01a2ba47-85e4-74b2-8a97-a166d6c33eb2，2026-12-28T09:54:11.852378+08:00 | D250.L1509、1550、1551，三份原件 evidence_needed 与 reopen_when 的相接行，本席 bf9bc443cd2d | 37 个字段出处跨入下一兄弟键，其中三个属于有序实质条件。 |
| CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250::R250-02 | 本期首次开放文档 | 作者冻结时本批 D00 为空，独审首诊 | MYOS2-LEAD-002-CODEX-REVIEW-250，01a2ba47-7cf9-7d00-b30b-327d31eb187f，01a2ba47-85e4-74b2-8a97-a166d6c33eb2，2026-12-28T09:54:23.521143+08:00 | B250.L607–608、548，E 的 Q12 与 B 实际箭头属性对照，本席 b3a406d14833 | B 的 15 个模板与 244 次依赖访问以 A 形状登记原键，需成品自有寻址或可逆映射。 |

## 独审原生计量和署名

各笔均先取本独审线程的 P13，再取上海实签时刻。序号从零、物理行从一计，有尾签对应原生事件原行。最近与累计六数依次为输入、缓存输入、缓存写入、输出、推理输出及合计。

| 事项及判决 | 上海实签 | 本席原签 | P13 序/行/UTC/有尾签 | 最近六数 | 累计六数 | 峰值/可见上下文限 |
| --- | --- | --- | --- | --- | --- | --- |
| R249-01 OPEN | 2026-12-28 09:53:41.381946 | 4f98739e763e | 679/680/2026-12-28T01:53:21.868Z/fd552256880c | 183158/182827/0/578/217/183736 | 14151617/13734056/0/39080/6301/14190697 | 246395/258400 |
| D00-249 OPEN {"R249-01":false} | 2026-12-28 09:53:46.199302 | 4acd13fdee68 | 686/687/2026-12-28T01:53:41.399Z/28bd22055336 | 183972/183155/0/858/271/184830 | 14335589/13917211/0/39938/6572/14375527 | 246395/258400 |
| D00-245 CLOSED {"R245-01":true,"R245-02":true,"R245-03":true} | 2026-12-28 09:53:50.453945 | d01b2dafcbdc | 691/692/2026-12-28T01:53:46.216Z/d07437284982 | 184916/183969/0/145/0/185061 | 14520505/14101180/0/40083/6572/14560588 | 246395/258400 |
| D00-246 CLOSED {"R246-01":true} | 2026-12-28 09:53:54.299361 | b58f7e86b140 | 696/697/2026-12-28T01:53:50.470Z/b7c8ebace525 | 185147/184913/0/126/0/185273 | 14705652/14286093/0/40209/6572/14745861 | 246395/258400 |
| D00-247 CLOSED {"R247-01":true} | 2026-12-28 09:53:59.002314 | ebabf28f45fb | 701/702/2026-12-28T01:53:54.316Z/5ff8c16c8c09 | 185359/185144/0/107/0/185466 | 14891011/14471237/0/40316/6572/14931327 | 246395/258400 |
| D00-248 EMPTY [] | 2026-12-28 09:54:03.812625 | 77b33e5105e6 | 706/707/2026-12-28T01:53:59.019Z/11232a2a2215 | 185554/185356/0/119/0/185673 | 15076565/14656593/0/40435/6572/15117000 | 246395/258400 |
| R250-01 OPEN | 2026-12-28 09:54:11.852378 | bf9bc443cd2d | 711/712/2026-12-28T01:54:03.830Z/1790a78a5391 | 185763/185551/0/87/0/185850 | 15262328/14842144/0/40522/6572/15302850 | 246395/258400 |
| R250-02 OPEN | 2026-12-28 09:54:23.521143 | b3a406d14833 | 718/719/2026-12-28T01:54:11.868Z/006a490f70c5 | 185940/185760/0/295/57/186235 | 15448268/15027904/0/40817/6629/15489085 | 246395/258400 |
| D00-250 OPEN {"R250-01":false,"R250-02":false} | 2026-12-28 09:54:27.855666 | f8f85d5bb1e0 | 723/724/2026-12-28T01:54:23.542Z/9ada314b9a32 | 186323/185937/0/427/0/186750 | 15634591/15213841/0/41244/6629/15675835 | 246395/258400 |
| TECHNICAL PASS_BOUNDED_SOURCE_MODEL | 2026-12-28 09:54:35.924391 | ad61adcad88d | 728/729/2026-12-28T01:54:27.872Z/53ad9119ffb8 | 186838/186320/0/121/0/186959 | 15821429/15400161/0/41365/6629/15862794 | 246395/258400 |
| FORMAL RETURN_DOCUMENTATION | 2026-12-28 09:54:44.897320 | ed7a9b9a155b | 733/734/2026-12-28T01:54:35.943Z/e5da0b0955ff | 187050/186835/0/204/0/187254 | 16008479/15586996/0/41569/6629/16050048 | 246395/258400 |
| REPORT SIGNED | 2026-12-28 09:58:49.387833 | 123b512418aa | 804/805/2026-12-28T01:58:44.634Z/7fe3e3c05c13 | 201040/200246/0/719/147/201759 | 17945378/17509875/0/52343/8348/17997721 | 246395/258400 |

报告签时峰值输入 246395，对应 159/160，2026-12-28T01:34:53.806Z，有尾签 f7f7413f7140。

独审署名 MYOS2-LEAD-002-CODEX-REVIEW-250，原生任务 01a2ba47-7cf9-7d00-b30b-327d31eb187f，原生轮 01a2ba47-85e4-74b2-8a97-a166d6c33eb2。技术签 ad61adcad88d，正式签 ed7a9b9a155b，报告签 123b512418aa。
