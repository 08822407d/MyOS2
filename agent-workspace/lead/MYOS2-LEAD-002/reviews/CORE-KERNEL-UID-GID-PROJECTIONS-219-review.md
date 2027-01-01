---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X16
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X16（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md
open_questions:
- R219-01 为 PR17 原评 7879771399 与作者交回短报中的样本范围作具名补正，逐图分别核每案和三案合计。
- R219-02 为 M219 的 P4、邻题导航和 R218-02 摘要补确切出典，分列直接读取与经 T219/E219 的转引。
- R219-03 分清 219 六件已备、成品核回、交回单组包、落盘与独立回读的原生时点及其所证范围。
- 69 项技术待证仍按各自原门重开。U219-01 须获另授并取得同构建、同翻译单元的一次普通比较原始材料。
followup_id: CORE-KERNEL-UID-GID-PROJECTIONS-219
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2916a-8273-7bd1-96cc-515c57a033bf
    canonical: MYOS2-LEAD-002-CODEX-EXEC-79
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a29183-134b-7ea0-a363-0e6c762cbf00
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-219
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a29193-6e73-7063-ae2a-759f998c83e1
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-220
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-79
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-219
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-220
published_by: MYOS2-A-X16
reviewed_exec_short12: 10f03c00a907
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 656f7706c54e
designed_contract_sha256_short12: e584e9387ec2
D00:
- R219-01
- R219-02
- R219-03
closed_items:
- R218-01
- R218-02
- R218-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第219批独立技术裁定与主线采纳

第 219 批 UID/GID 包装值的有界源码模型通过。每图全组 64/48/16/48，各样本 8/6/2/6，三个样本合计 24/18/6/18。正式文档退回。签闭 R218-01/02/03，新开 R219-01/02/03。审后 103 闭、3 开、69 技术待证，共 175 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-79 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7879771399)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-219 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-220 提交[后继合同](../290-kernel-nice-priority-scales-contract.md)。

以下为独审原件，SHA-256 短12 为 `656f7706c54e`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-UID-GID-PROJECTIONS-219
record_type: signed_independent_review
evidence_class: bounded_source_and_frozen_artifact_readback
batch: 219
produced_by: MYOS2-LEAD-002-CODEX-REVIEW-219
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-219
reviewer_task_id: 01a29183-134b-7ea0-a363-0e6c762cbf00
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-20T11:50:30+08:00'
base_snapshot: refs/remotes/origin/time @ a039d9803ade
reviewed_exec: 10f03c00a907
released_lead: 4efb1ded810c
phase: 2
status: final
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R219-01
- R219-02
- R219-03
closed_items:
- R218-01
- R218-02
- R218-03
author_P6: 6/6/0
recheck_P6: 6/6/0
P1: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-mode-attrs218-reviewed-uid-gid-projections219.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md
- mykernel/include/linux/kernel/uidgid.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/drivers/base/devtmpfs.c
- mykernel/include/linux/fs/fs.h
- mykernel/include/linux/kernel/stat.h
- snapshots/window-216-220/round-218/reviewer-notes/original.md
- snapshots/window-216-220/round-219/author-stop.json
- snapshots/window-216-220/owner-resume.bound.json
- snapshots/window-216-220/roles-from-218.md
- snapshots/window-216-220/round-219/dispatches/review.json
- snapshots/window-216-220/work-219/review/read-ledger.json
open_questions:
- R219-01 为 PR17 原评 7879771399 与作者交回短报中的样本范围作具名补正，逐图分别核每案和三案合计。
- R219-02 为 M219 的 P4、邻题导航和 R218-02 摘要补确切出典，分列直接读取与经 T219/E219 的转引。
- R219-03 分清 219 六件已备、成品核回、交回单组包、落盘与独立回读的原生时点及其所证范围。
- 69 项技术待证仍按各自原门重开。U219-01 须获另授并取得同构建、同翻译单元的一次普通比较原始材料。
---

# 第 219 批内核 UID/GID 包装值、投影与比较的独立裁定

**技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。** 第 219 批 UID/GID 包装值的有界源码模型通过。每图全组 64/48/16/48，各样本 8/6/2/6，三个样本合计 24/18/6/18。正式文档退回。签闭 R218-01/02/03，新开 R219-01/02/03。审后 103 闭、3 开、69 技术待证，共 175 项。 D00-218 结清。D00-219 由本席新开的三项文档问题组成。作者原稿冻结时是 100/3/69，作者签闭零项。完整本地 P9 和项目运行均为 NOT_RUN。[作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7879771399)

## 身份、执行依据及原件

工作令第 30、31 条及 Owner 在 X16 原处的决定给出本轮执行范围。恢复 216–220 的原生轮为 01a28f8f-9d6b-75d3-944c-69430bd76e48，01a2910c-366d-7f42-937a-4dc6a165447b 接续 217 原独审。遵循项目现行 MA 1.1-r10.359。X16 为唯一协调、发表人。其身份为 MYOS2-A-X16，01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra。C289 设计席 MYOS2-LEAD-002-CODEX-DESIGN-219，01a2915a-81aa-7c10-a5fc-e24cb7d30762，gpt-6.2-astra / max。执行席 MYOS2-LEAD-002-CODEX-EXEC-79，01a2916a-8273-7bd1-96cc-515c57a033bf，gpt-6.2-sol / max。本席 MYOS2-LEAD-002-CODEX-REVIEW-219　01a29183-134b-7ea0-a363-0e6c762cbf00　gpt-6.2-astra / max　UNATTESTED。各席使用现有订阅，可见型号来自派单绑定。后台认证 UNATTESTED。[C289 L259](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L259)

本人已按原派单读完 28 项、13 段，末项为 FULL-RULES.md L572，末段独立确认，读账 SHA-256 短12 为 c093294b9885。固定取回 C289、同轮 AD218、K218、I218 及执行六件。下表 SHA 均为物理原字节 SHA-256 短12，字节数包含原行尾。

| 原件 | 固定提交 | Blob | 字节 | LF | SHA |
| --- | --- | --- | ---: | ---: | --- |
| C289 | 4efb1ded810c | ed6bc0b5f979 | 47844 | 417 | 343118520c2b |
| AD218 | 4efb1ded810c | 436d056b89aa | 46482 | 496 | b7edced5fecf |
| K218 | 4efb1ded810c | ecec9664398c | 11264 | 182 | e2672f511c99 |
| I218 | I218 具名原件 | 1ca88709e880 | 42552 | 406 | f5b4c63283e7 |
| M | 10f03c00a907 | b6fcbdc2e194 | 34415 | 208 | ab1b2c750f3a |
| T | 10f03c00a907 | 5d5e0dc236fc | 25387 | 130 | 1646193dfdb7 |
| A | 10f03c00a907 | 5f9492468d24 | 171420 | 124 | ce9aadba939e |
| B | 10f03c00a907 | 0b7210bf4f75 | 198913 | 140 | 96f741cb6aa6 |
| D | 10f03c00a907 | 299336a5d1dc | 230627 | 469 | 5a34a8435425 |
| E | 10f03c00a907 | 2c02b176b750 | 111362 | 290 | de150c7cec3e |

C289、AD218、K218 同轮发表，发布提交的唯一父为 9f65da6ac127。I218 由 REVIEW-218 于上海 10:48:08 签署，原稿 406 行，在 AD218 中唯一完整出现于零起字节 3930、物理 L91–496。内签 L406 对应外部 L496，171 条签词的 I218 L232–402 对应 AD218 L322–492，两窗同为 17663 B，SHA 005b88ae156a。外层采纳见 AD218 L55–89。K218 发表时记录 PENDING_POST_PUBLICATION。PR17 发令 7879461620 于 11:05:45、PR16 导航 7879463183 于 11:05:52，随后原件回读 11:05:59，lead G04 11:06:31。当时计 3/5、X16 累计 18、18/20。[AD218 L55](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L55) [K218 L59](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-mode-attrs218-reviewed-uid-gid-projections219.md#L59) [E L210](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md#L210) [PR17 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7879461620) [PR16 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7879463183)

本席在 EXEC-79 原生记录逐行比对发表三件同字节的编号行。末段返回 109 于 11:07:48.770，最后确认 114 于 11:07:51.862，读账短摘要 6ae1676bf57e。127、134 有 C289 的全部 417 行和补读，139、144 合为 AD218 全部 496 行，149 为 K218 全部 182 行。157 于 11:08:40.597 核完版本、I218 与唯一嵌入。随后独立调用 166 于 11:08:49.514 首取作者 G00，实收 11:09:26，197 于 11:09:28.301 返回。217 的旧实序按 I217 L98 与 M217 L63，218 后的修订在本次得到执行。[M L142](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L142) [C289 L407](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L407)

## 六件接收、两席 G04 与协议

执行提交 10f03c00a907 唯一父 de0a3519c60a。亲核旧树 2638 项的路径、对象及模式全部相等，仅六条正规新增成 2644 项。M、T、A、B、D、E 分别为 MANIFEST、主题正文、YAML 图、DOT 图、延期件与证据件，总计 772124 B。lead、time、现场直取 master 的非树项为 2046、1107、1256。各件取回 X16 与 EXEC-79 两套活动 Contents、固定 Contents、独立 API Blob，逐字对作者冻结稿、X16 冻结件与提交对象。另由本席在两条实际分支以活动、固定、Blob 三路分别取回执行六件和同轮三件。对当前 A/B/D/E 的活动和固定 Contents 各自保留一份原始字节，八份均与其提交 Blob 相同。九件本席 Contents 均为 base64。X16 于 11:31:44 完成执行 G04，作者另于 11:32:39 完成，作者凭据短摘要 0e6a06ad8a70，11:33:05 签停笔，彼时主线验收 PENDING。[六件固定目录](https://github.com/08822407d/MyOS2/tree/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219)

G00、发表前、X16 执行 G04、作者 G04 均核 PR 元数据和讨论至空页。PR16 开放非草稿、PR17 开放草稿，各自 head 在固定 lead/exec 上，base API 为 de3bb1df906a。PR16 的 issue 评论/行评/reviews 为 56/0/1，issue 页 56,0。PR17 原 439/0/30，issue 页 100,100,100,100,39,0，发表后 440/0/30，末两个页为 40,0。两 PR 行评页均为 0，reviews 分别 1,0 和 30,0。PR16/17 正文 UTF-16 长度为 65532/65507，指纹分别 3c8e3dd980873053/e242a2cbaab799f2。逐原评论的 id、正文、创建及更新时间相同，PR16 四字段指纹 757b8c51a6bb2e93，PR17 从 e6080ee763b04d20 到 89d3962aa05c088d，仅增作者原评 7879771399。原 624 个正项各在原评唯一、1295 负项零，后两座均为 625/1294。首次作者 G00 见四工作树干净、目标未建、无发表锁、作者标记零。来源提交上证据采集限于静态原件和既存回读。

P1 六件及短报各未检出禁项。P2 开工引句与 CONV L6、标题与 PRO L22 原字一致。P3 重开 refs/remotes/origin/time@a039d9803ade、refs/remotes/origin/master@265f8a5a04cd、历史 refs/heads/master@e8e60cd19540 及提交对象。前两者 options_flags.cmake L41/panic.c L79 的 Blob 为 6019436417ad/2e9d5b195559，历史 L40/L79 为 69f129d529fe/a66882bf491d。四个不同原行含尾 SHA 分别 cbbe2a0a6613/fbc05cdd7f27 与 c507a180ec1d/274d8814828a。P4 在固定树整词查得 CONFIG_MULTIUSER 一处 U L32。P5 据项目原件核说法。P6 表见下。P7 把实际构建留原门，P8 逐项保树。P9 本席复核资料列明的字节与有界模型。P10 项目程序、脚本、预处理、编译、链接、Graphviz、QEMU、实机、真实 I/O 均为 NOT_RUN。P11 邻题仅导航。P12 独计原签、作者增量与本席增量。P13 本席实录用量及署名在末尾。[M L144](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L144) [T L83](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md#L83) [C289 L405](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L405)

逐件重开 inputs_read、source_versions、source_ranges、source_uses 的实际地址与每个物理窗，含行尾、TAB、字节和短摘要。M/T/A/B/D/E 依次 36/73、14/118、6/32、6/32、56/181、32/130（来源数/窗口数）。本席确认了已列各窗的物理值。M 的两类断言和旧时序转引的定位缺口列入 R219-02。

## 固定源码和两个独立值模型

U 是 time@a039d9803ade 的 mykernel/include/linux/kernel/uidgid.h。U L20–30 分开保存 kuid_t/uid_t 与 kgid_t/gid_t，由两个初始化宏各写自己的 val。K L46、48–49 与 P L49–52 界定 bool、两条 unsigned int 类型链。32 位宽是 C289 的普通值假设，I32 L26–27 为定宽旁证。INVALID 各以 -1 转入本族无符号成员，成为 4294967295。U L32 为 #ifdef，D1 与 D0 都选 UID L35、GID L40 成员支，N 选 L45、50 各自的类型零。W08 只有两左零分别来自 V 的两条具名赋值，V L53–54、115–116 可回开。F L551–552、S L40–41 仅给字段类型，F L1479–1497 的转换语句及 U L120–188 的 namespace 段均在注释中。[U L20](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/uidgid.h#L20) [K L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) [P L49](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/posix_types.h#L49) [I32 L26](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L26) [V L115](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L115) [F L1479](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1479) [S L40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/stat.h#L40)

本席由 289 的八行普通输入，对两图分别检查每案原成员、左右两侧投影与每个有类型的布尔结果。A 从成员按所选函数式算，B 的生成原笔 248 另读相同题面，用三态顺序与小于本族最大值求 valid。共享记录格式，B 独立取得输入与返回。两图均与本席按固定定义重算相符。下表 RU/RG 顺序为 eq、gt、gte、lt、lte，VU/VG 为左、右，T/F 是布尔真/假。表中数值均为对应家族标量。[C289 L283](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L283) [A L51](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml#L51) [B L59](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot#L59) [T L97](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md#L97)

| 案与宏 | UID 保存→投影 | GID 保存→投影 | RU | RG | VU | VG |
| --- | --- | --- | --- | --- | --- | --- |
| W01 D1 | 17/42 → 17/42 | 70/7 → 70/7 | F F F T T | F T T F F | T T | T T |
| W02 N | 17/42 → 0/0 | 70/7 → 0/0 | T F T F T | T F T F T | T T | T T |
| W03 D0 | 17/42 → 17/42 | 70/7 → 70/7 | F F F T T | F T T F F | T T | T T |
| W04 D1 | 42/42 → 42/42 | 7/7 → 7/7 | T F T F T | T F T F T | T T | T T |
| W05 D1 | 4294967295/4294967294 → 4294967295/4294967294 | 0/4294967295 → 0/4294967295 | F T T F F | F F F T T | F T | T F |
| W06 N | 4294967295/4294967294 → 0/0 | 0/4294967295 → 0/0 | T F T F T | T F T F T | T T | T T |
| W07 D1 | 65535/65536 → 65535/65536 | 65536/65535 → 65536/65535 | F F F T T | F T T F F | T T | T T |
| W08 D1 | 0/17 → 0/17 | 0/7 → 0/7 | F F F T T | F F F T T | T T | T T |

W01/W02 只换宏条件。W01/W03 同为已定义。W01/W04 固定两个右值，两个左值改为各自右值。W05/W06 保留两种类型的哨兵，各自的 valid 在 N 支对投影零求值。W07 跨越 16 位边界而保持大数，W08 两个独立右值来自题面。所有案保留输入结构，五元组满足等、严格大、严格小的互斥完备以及非严格关系，每案每族五次二元与两次一元逻辑调用、12 次源式投影用途。完整图各族 96 次、样本合计 36 次。未观察动态调用。

H1/H2 为 SU→PU，H3/H4 为 SG→PG，成员组分别取 U L34–35/39–40，零组取 L44–45/49–50，每对恰选一条。H5/H7 从投影到五元 RU/RG，分别取 U L62/72/82/92/102 与 L67/77/87/97/107。H6/H8 到两侧 VU/VG，取 L112/117。逐格核两端、候选源与实际源、条件、类型、selected、takes、输入、输出，以及 DOT 的实际箭头和另行案属性。未选的 16 格各图保留候选和显式 null，选中的零和 false 保有类型。全组每图 RU/RG 各 40 个布尔、VU/VG 各 16 个。三样本各图 RU/RG 各 15、VU/VG 各 6。

A 的案行 L51–58，边按案各八行 L60–123，汇总 L124。B 的案行 L59–66，H1–H8 箭头依次 L67、76、85、94、103、112、121、130，每箭头后八行是八案属性，汇总 L139。逐图由格生成总表，整图 64/48/16/48，每案 8/6/2/6，W02/W05/W08 合计 24/18/6/18。三案内 H1/H3 各选 W05/W08；H2/H4 各选 W02；H5–H8 三案全选。D L463–468、E L196–201 的六份见证逐一回到两图各自案行、实际边、准确子键和 SHA，四组终点及每见证八格相符。M、T、E 的人读表和 M/T/D/E 两套机器汇总均与重算一致。[A L124](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml#L124) [B L139](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot#L139) [D L463](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L463) [E L196](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md#L196)

## 正式引文 P6

六件正式数依 M/T/A/B/D/E 为 0/0/0/0/0/6，作者、独审各 6/6/0，设计稿 0/0/0。下表由 U 和 E 实际原行比较所得。六条均在对应定义体内，原路径与符号相符。

| 符号 | U 定义 | U 原行 | E 引文行 | 字节/LF/TAB | SHA |
| --- | --- | ---: | ---: | --- | --- |
| __kuid_val | 33–36 | 35 | 138 | 19/1/3 | 5a2a0991afb5 |
| __kgid_val | 48–51 | 50 | 146 | 13/1/3 | f00cecc26446 |
| uid_eq | 60–63 | 62 | 154 | 48/1/2 | 7e4cda6e16af |
| gid_gte | 85–88 | 87 | 162 | 48/1/2 | 5fa72842f55a |
| uid_valid | 110–113 | 112 | 170 | 40/1/2 | 00c1e101a1d6 |
| gid_valid | 115–118 | 117 | 178 | 40/1/2 | 979000b56ec3 |

## D00-218 的三个签闭决定

**R218-01 本次签闭。** 本席从 216、217 各批 X16 的 round-N/after-exec/objects 与原作者的 work-N/author/author-g04-raw/objects 分别重开四套对象根。逐根核 package、commit、verified，逐格按真文件索引核活动与固定 Contents 的路径、ref、编码、大小、Blob 和实际字节，独立 Blob 再对固定提交。24 格共 72 个渠道。216 前四件八格均重新归属至各座，M/T/A/B 的 Blob/SHA 为 407b34fbdaed/8a7977f01cc4、cf6eb2b4a45e/4901bda5ab2f、24deece3c901/6deeb30b5ca9、9ac10766d951/b5cca1a6ac82。216 D/E 各座活动、固定均为 encoding=none，八个独立 raw 各自与提交相等，D/E 分别 2152991 B、1404180 B。217 的两座十二格均按各路实际 base64 取字节。E219 L222–225 定位四根，L232 给十二件固定身份，L239–262 每格有实际渠道物理窗和内容摘要。[E L218](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md#L218) [E L235](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md#L235)

**R218-02 本次签闭。** E219 L268、271 区分 M218 L265 上海 10:23:55 原印时与 L192 的 10:23:58.852 原生用量，二行 SHA 分别 00006d0b5f04、359b72a17eed。按绑定的 EXEC-78 原生零起号核 478 的数值、485 在 10:24:15.116 返回六件总 726136 B、501 在 10:24:40.681 返回交回单 bc9b7985fc76、511 在 10:24:52.541 的具名终答。X16、旧作者 G04 分别在 10:26:33、10:27:28，10:28:18 停笔、596 于 10:28:35.489 回执。旧印时只定位所载落款，完整成品的确认由后续实录定位。原 R218-02 的 218 时序已补实。219 自身样本 434 于 11:27:42.511，在 M219 L208 的 11:27:55.868 之前。M219 的引用定位和本批交回单时标分别列本次独立新项。[M218 L265](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md#L265) [E L268](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md#L268) [M L208](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L208)

**R218-03 本次签闭。** OD211@65bdd0f9361d L201 的 /new_technical_gap/static_witnesses 有 14 项。索引 6 是 A211/C01，13 是 B211/C01。两者各有 context/source_text 和 modeled_mount/mnt_devname/selected_text，四键实际存在，值均为零长 str。两份 copied_octets 为 list 类型的 []，两份 owned_separately 为布尔 true。D218 L436 的旧摘录列出后二者，D219 L452 明示摘录类型覆盖，L454–461 与 E219 L280–287 逐键列实。U211-01 原门继续 needs_evidence。[OD211 L201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201) [D218 L436](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml#L436) [D L452](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L452) [E L280](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md#L280)

## D00-219 的三个开放文档项

**R219-01 本批新增开放文档。** EXEC-79 交回单 public_summary（整单 SHA 短12 0e7c19d6817e）和 PR17 唯一原评 7879771399 都写“三个样本各 24/18/6/18”。每图 W02、W05、W08 各自实际都是 8/6/2/6，将三案合在一张图才有 24/18/6/18。原评在 G00 后唯一新增，六件数据与两图样本本身正确。判闭需在后件具名指回同一单和原评，分别写出两图逐案与三案合计，由独审从两图冻结明细核两遍，不编辑或重发历史原评。[A L124](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml#L124) [B L139](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot#L139) [T L120](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md#L120) [原作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7879771399)

**R219-02 本批新增开放文档。** M219 L195 对整词查询作出“仅指 U L32”的断言，本件 L27–63 的出典表未绑定 U。L202 将 C278/C281/C288 列为导航，三别名同样未在 M 内列为直接来源。可从本席重开的 T219 L83、129 及其来源头复核原义。M219 L96–98 对 T/D/E 只列全件，L133–135 的使用说明只指六件清单和图汇总。M219 L179 提到原作者签署时序，也只给出 E 整件身份，C289 L358 要求 M 按实际用途引用这项补正。E219 L268、271 已有相应具名见证。判闭需按 M 的三类用处逐点给出原行和冻结版本，直接取件时登记直接出处，转引时标明 T219 或 E219 的实际窗口、符号/查询范围、证明到哪一层。重开 U、三个旧合同、T219/E219 后可逐点复现即可。[M L96](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L96) [M L133](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L133) [M L195](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L195) [T L83](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md#L83) [E L268](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md#L268) [C289 L358](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L358)

**R219-03 本批新增开放文档。** M219 L206 把六件核回与交回实刻指向作者交回凭据。该单 L21、22 分别载 candidate_prepared_at 11:29:25.736、candidate_readback_at 11:29:25.731，L26 载 receipt_checked_at 11:29:25.737。绑定的 EXEC-79 原生 440 显示，.736 取时在六件核回并保存 selfcheck 后，开始组装交回字典。.737 在检查六件、selfcheck 后取得，随后才保存交回单并重新打开。该数不能定位已保存交回单的独立回读。原生 451 于 11:29:11.915 已返回当前六件的文件名和尺寸，466 于 11:29:28.174 返回冻结 772124 B、交回摘要 0e7c19d6817e，475 于 11:29:49.440 返回独立重开结果，内载实际读取时标 11:29:49.429 和相同摘要。原生 440/451/466/475 原行 SHA 分别 1e1b1a204e64、490ea1121aca、7ebd7791e09a、59653ce2c1ba。判闭需后件引用这一笔原单和原生结果，分别标明六件已备、六件核回、组包取时、交回单生成与已写单回读的观察边界。按实际返回定位可复核时序即可，不从工具返回虚构精确写盘瞬间。[M L206](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L206) [C289 L358](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L358)

## 技术门及原签台账

本席从 D219 L208–378 对齐 I218 L232–402 的六个旧字段、限定 ID、签词、顺序及逐行字节。原 171 行按词为 97 维持已闭、67 维持技术待证、3 本次签闭、1 本批新增技术待证、3 本批新增开放文档。D219 L380–447 的 68 个旧技术门全部按 original.source、版本、物理窗和 exact_key 开原件。65 个拆分索引重开原字段类型、所列角色及显式值索引，另两项整门 U216/U217 与原值逐字段、逐类型相等，U218 另对首登人与时刻。可定位的角色指针共 291 个，逐项复核旧摘录所列 715 个显式值。U214 同级见证 12，U215 的两图逐案 12，U216 的 28、U217 的 6、U218 的 6，各自回到原文件和键。门的缺席角色按原表留空，U211 的四个空串另见 R218-03。上述记录均继续 needs_evidence。[D L379](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L379) [D L447](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L447)

MyOS2:219:U219-01 由 EXEC-79 于上海 11:24:18.411 首登。Owner 另授指定构建、配置及非敏感观察范围后，再取得同一翻译单元的配置和实际宏状态、所选投影与谓词/内联处、同类型左右数值、投影及真实返回，另一具名实例可据同一次普通比较的资料核归属。此项阻断实物归属推断，允许本批静态模型。[D L469](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L469)

216 的作者冻结为 89/6/66，审后 94/3/66。217 作者冻结为 94/3/67，审后 97/3/67。218 作者冻结为 97/3/68，审后 100/3/68。219 作者仅新增 U219-01，冻结 100/3/69。本席签闭三个旧文档项，新增三个文档项，签后 103/3/69 共 175 项。表中的 I218/AD218 为原签对应行，D219 列是本批作者索引或首登原件。“旧词或归属”保留上席原签。更早六字段原文可在注明的 I218/AD218 与对应 D219 行逐字重开。

| 限定 ID | 本席签词 | 旧词或归属 | I218 / AD218 | D219 或本审 | 技术初门 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 232 / 322 | 208 | — |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 233 / 323 | 209 | — |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 234 / 324 | 210 | — |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 235 / 325 | 211 | — |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 236 / 326 | 212 | — |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 237 / 327 | 213 | — |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 238 / 328 | 214 | — |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 239 / 329 | 215 | — |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 240 / 330 | 216 | — |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 241 / 331 | 217 | — |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 242 / 332 | 218 | — |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 243 / 333 | 219 | — |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 244 / 334 | 220 | — |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 245 / 335 | 221 | — |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 246 / 336 | 222 | — |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 247 / 337 | 223 | — |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 248 / 338 | 224 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 249 / 339 | 225 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 250 / 340 | 226 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 251 / 341 | 227 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 252 / 342 | 228 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 253 / 343 | 229 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 254 / 344 | 230 | — |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 255 / 345 | 231 | — |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 256 / 346 | 232 | — |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 257 / 347 | 233 | — |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 258 / 348 | 234 | — |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 259 / 349 | 235 | — |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 260 / 350 | 236 | — |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 261 / 351 | 237 | — |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 262 / 352 | 238 | — |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 263 / 353 | 239 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 264 / 354 | 240 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 265 / 355 | 241 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 266 / 356 | 242 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 267 / 357 | 243 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 268 / 358 | 244 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 269 / 359 | 245 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 270 / 360 | 246 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 271 / 361 | 247 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 272 / 362 | 248 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 273 / 363 | 249 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 274 / 364 | 250 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 275 / 365 | 251 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 276 / 366 | 252 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 277 / 367 | 253 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 278 / 368 | 254 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 279 / 369 | 255 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 280 / 370 | 256 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 281 / 371 | 257 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 282 / 372 | 258 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 283 / 373 | 259 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 284 / 374 | 260 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 285 / 375 | 261 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 286 / 376 | 262 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 287 / 377 | 263 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 288 / 378 | 264 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 289 / 379 | 265 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 290 / 380 | 266 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 291 / 381 | 267 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 292 / 382 | 268 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 293 / 383 | 269 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 294 / 384 | 270 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 295 / 385 | 271 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 296 / 386 | 272 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 297 / 387 | 273 | — |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 298 / 388 | 274 | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 299 / 389 | 275 | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 300 / 390 | 276 | — |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 301 / 391 | 277 | OD174 L51–67 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 302 / 392 | 278 | OD174 L68–82 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 303 / 393 | 279 | OD175 L527–546 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 304 / 394 | 280 | OD175 L547–562 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 305 / 395 | 281 | OD176 L474–493 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 306 / 396 | 282 | OD176 L494–508 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 307 / 397 | 283 | OD177 L841–875 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 308 / 398 | 284 | OD177 L876–898 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 309 / 399 | 285 | OD178 L472–506 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 310 / 400 | 286 | OD178 L507–540 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 311 / 401 | 287 | OD178 L541–569 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 312 / 402 | 288 | OD178 L570–602 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 313 / 403 | 289 | OD179 L733–773 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 314 / 404 | 290 | OD179 L774–814 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 315 / 405 | 291 | OD180 L507–545 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 316 / 406 | 292 | OD180 L546–568 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 317 / 407 | 293 | OD181 L799–853 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 318 / 408 | 294 | OD181 L854–904 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 319 / 409 | 295 | OD182 L777–793 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 320 / 410 | 296 | OD182 L794–809 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 321 / 411 | 297 | OD183 L736–754 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 322 / 412 | 298 | OD183 L755–770 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 323 / 413 | 299 | OD184 L1088–1098 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 324 / 414 | 300 | OD184 L1099–1109 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 325 / 415 | 301 | OD184 L1110–1120 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 326 / 416 | 302 | OD185 L1869–1892 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 327 / 417 | 303 | OD185 L1893–1908 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 328 / 418 | 304 | OD186 L3733–3748 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 329 / 419 | 305 | OD186 L3749–3764 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 330 / 420 | 306 | OD186 L3765–3781 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 331 / 421 | 307 | OD187 L908–923 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 332 / 422 | 308 | OD187 L924–939 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 333 / 423 | 309 | OD188 L930–940 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 334 / 424 | 310 | OD188 L941–951 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 335 / 425 | 311 | OD189 L2126–2160 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 336 / 426 | 312 | OD189 L2161–2189 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 337 / 427 | 313 | OD190 L913–928 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 338 / 428 | 314 | OD190 L929–943 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 339 / 429 | 315 | OD191 L1920–1936 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 340 / 430 | 316 | OD191 L1937–1951 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 341 / 431 | 317 | OD192 L3353–3399 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 342 / 432 | 318 | OD192 L3400–3434 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 343 / 433 | 319 | OD193 L266 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 344 / 434 | 320 | OD194 L315 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 345 / 435 | 321 | OD195 L233 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 346 / 436 | 322 | OD196 L175 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 347 / 437 | 323 | OD197 L252 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 348 / 438 | 324 | OD198 L418 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 349 / 439 | 325 | OD199 L170 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 350 / 440 | 326 | OD200 L166 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 351 / 441 | 327 | OD201 L174 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 352 / 442 | 328 | OD202 L148 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 353 / 443 | 329 | OD203 L152 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 354 / 444 | 330 | OD204 L158 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 355 / 445 | 331 | OD205 L167 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 356 / 446 | 332 | OD206 L683 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 357 / 447 | 333 | OD207 L1209–1328 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 358 / 448 | 334 | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 359 / 449 | 335 | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 360 / 450 | 336 | — |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 361 / 451 | 337 | OD208 L5841 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 362 / 452 | 338 | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 363 / 453 | 339 | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 364 / 454 | 340 | — |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 365 / 455 | 341 | OD209 L1210 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 366 / 456 | 342 | — |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 367 / 457 | 343 | — |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 368 / 458 | 344 | OD210 L187 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 369 / 459 | 345 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 370 / 460 | 346 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 371 / 461 | 347 | — |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 372 / 462 | 348 | OD211 L201 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 373 / 463 | 349 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 374 / 464 | 350 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 375 / 465 | 351 | — |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 376 / 466 | 352 | OD212 L505 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 377 / 467 | 353 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 378 / 468 | 354 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 379 / 469 | 355 | — |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 380 / 470 | 356 | OD213 L1976 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 381 / 471 | 357 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 382 / 472 | 358 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 383 / 473 | 359 | — |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 384 / 474 | 360 | OD214 L3200 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 385 / 475 | 361 | — |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 386 / 476 | 362 | — |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 387 / 477 | 363 | D215 L4917 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 388 / 478 | 364 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 389 / 479 | 365 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 390 / 480 | 366 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 391 / 481 | 367 | — |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 392 / 482 | 368 | D216 L3735 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 393 / 483 | 369 | — |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 394 / 484 | 370 | — |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 395 / 485 | 371 | D217 L117 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 本次签闭 | 396 / 486 | 372 | — |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 本次签闭 | 397 / 487 | 373 | — |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 本次签闭 | 398 / 488 | 374 | — |
| MyOS2:218:U218-01 | 维持技术待证 | 本批新增技术待证 | 399 / 489 | 375 | D218 L461 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 本次签闭 | 本批新增开放文档 | 400 / 490 | 376 | — |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 本次签闭 | 本批新增开放文档 | 401 / 491 | 377 | — |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 本次签闭 | 本批新增开放文档 | 402 / 492 | 378 | — |
| MyOS2:219:U219-01 | 本批新增技术待证 | 作者本批首登 | — | 469 | D219 L469 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |

本席原生用量样本零起 409，截至 2026-12-20T03:50:26.774Z。累计输入 5700937，其中缓存 5360244，输出 38677，总量 5739614 token。已观察单次输入最大 244468，记录窗口 258400。账户计费、父子去重、实际驻留峰值未测。本席仅阶段 2 取件与本地核算，远端写入尝试为零。当前为 219 独审交回。经 X16 采纳、下一合同实际发表和回读后才计 4/5、19/20。220 裁定及 221 合同发表回读、各席收尾后才计 5/5、20/20，并停在派 221 作者前。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-219　01a29183-134b-7ea0-a363-0e6c762cbf00　gpt-6.2-astra / max　UNATTESTED　2026-12-20T11:50:30+08:00。
