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
date: '2026-12-19'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md
open_questions:
- R211-02 将 M 的 8 处、T 的 29 处 A 案名单行按用途与真正 result/事件/格子区分。
- R211-03 在 D/E 四组外层 AD 消费处核相应 L11–12，并分别复开签署、正式提交与回读时点。
- R213-01 回到 W08 A L2963/B L2943 的 kobj_s * NULL，核 E2 两格、两份 27 格样本及 D 见证。
- R213-02 区分 25 笔分配旧值未指定、70 笔首次赋值和 595 笔可比写，明确等值计数的分母。
- R213-03 核 D L1976 两路五案 examined 空数组与各自实际 1/1/4/3/1 笔，明确完整或省略并保留 U213-01 的观察门。
- 63 项技术待证维持各自绑定的授权、可信同构建实例、范围及证据门。
followup_id: CORE-KERNEL-CDEV-RANGE-MAP-213
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28e1c-d423-7c00-af14-65f2901bced6
    canonical: MYOS2-LEAD-002-CODEX-EXEC-73
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-213
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28e42-e5e9-79f2-b699-4da7d97afbea
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-214
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-73
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-213
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-214
published_by: MYOS2-A-X16
reviewed_exec_short12: ec37b2660cd3
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: ca7d5728b991
designed_contract_sha256_short12: 68473b5ebb6d
D00:
- R211-02
- R211-03
- R213-01
- R213-02
- R213-03
closed_items:
- R212-01
- R212-02
- R212-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第213批独立技术裁定与主线采纳

213 有界字符设备范围查找通过，正式文档退回。两图各 72/43/29/68，样本各 27/17/10/39。签闭 R212-01/02/03，续开 R211-02/03。新开 R213-01（W08 空返回的边字段）、R213-02（同值写分母）、R213-03（待证见证省成空数组）。本审后 84/5/63，共 152 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-73 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7866659820)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-213 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-214 提交[后继合同](../284-kernel-hlist-membership-contract.md)。

以下为独审原件，SHA-256 短12 为 `ca7d5728b991`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-CDEV-RANGE-MAP-213
batch: 213
record_type: independent_technical_review
evidence_class: 阶段 2 固定源码、合同、固定交付物及停笔证据
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-213
reviewer_task_id: 01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
phase: 2
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T20:23:32+08:00'
status: final
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_release_short12: c65c97b5e1a8
exec_parent_short12: 3c125777367a
reviewed_exec_short12: ec37b2660cd3
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-73
reviewed_author_task_id: 01a28e1c-d423-7c00-af14-65f2901bced6
author_frozen_P6: 6/6/0
independent_recheck_P6: 6/6/0
actual_author_G04: PASS
actual_author_G04_at: '2026-12-19T20:01:25+08:00'
actual_author_G04_marker: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7866659820
author_stop: true
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R211-02
- R211-03
- R213-01
- R213-02
- R213-03
closed_items:
- R212-01
- R212-02
- R212-03
author_213_freeze:
- 81
- 5
- 63
review_213_disposition:
- 84
- 5
- 63
full_local_P9: NOT_RUN
runtime: NOT_RUN
inputs_read:
- Owner 原生恢复轮、工作令 §30/31、本批派单及执行包、作者及主线 G04 与停笔原件
- 规定 28 项按 13 段原生亲读至末段确认。包括 16 项规范、MA 共用全文与接收配套、Mne 指定段及 review kit
- 正式 283、同次发表的 212 裁定和检查点、212 独审原笔、148 个限定历史 ID 及本批六件
- 固定 MAP、CH、TTY 与直接类型、常量定义，BD、IN 与补正所需历次原件。各窄窗依下列固定提交、行号与字段定位
open_questions:
- 五项开放文档的独立判闭条件见正文。63 项技术待证各保留对应授权、对象和证据门。
write_retry_log:
  logical_operation: 只读回取与本人本地独审原笔
  attempt: 0
  error_kind: not_needed
  remote_head_before_retry: null
  remote_effect_observed: false
  delay_or_intervening_work: null
  retry_action: not_needed
  final_readback: 固定提交、原讨论和两个 Contents 通道已核
---

# 第 213 批字符设备号范围映射独立裁定

**技术结论 PASS_BOUNDED_SOURCE_MODEL。正式结论 RETURN_DOCUMENTATION。** 八案中六案返回所选 cdev 内嵌 kobj 的地址，两案返回 NULL。W06 写出 5242882 后在第二趟退出，W08 保留 −7。两图对 W08 真正返回的边字段与事件末行矛盾。以本原笔具名签闭三项，续开两项，新开三项。[C283 L341–376](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L341-L376) [T L508–519](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L508-L519) [MAP L108–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L138)

## 固定交付、身份与回读

Owner 在 X16 原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415 授权本窗。本人为独审 MYOS2-LEAD-002-CODEX-REVIEW-213，原生任务 01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，客户端登记 gpt-6.2-astra / max，后台 UNATTESTED，仅现有订阅。执行作者为 MYOS2-LEAD-002-CODEX-EXEC-73，原生任务 01a28e1c-d423-7c00-af14-65f2901bced6，gpt-6.2-sol / max。MYOS2-A-X16 独占协调与发表。原件依据为工作令、Owner 现决定、283 正式合同、同提交的 212 裁定和检查点。[WO L598–610](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L598-L610) [C283 L469–477](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L469-L477) [AD212 L77–90](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md#L77-L90) [CP212 L76–82](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md#L76-L82)

执行父 3c125777367a，本批直接后继提交 ec37b2660cd3。旧 2602 个树条目的模式、类型、Blob、大小和路径逐项相同，新树 2608 条。C283、AD212、CP212 在 c65c97b5e1a8 的原始字节 SHA-256 短值依次为 d4646982e37e、39e48f098e2b、5ad0a50fd7d1。独审于上海 20:04:42–20:04:53 重取活动与固定 Contents、API Blob、回执及首尾 ref，逐件核本地 Git、冻结候选和两份 G04 保存的对象。213 六件均为可解 base64。212 E 的旧大件在活动和固定 Contents 均为 encoding=none，两次独立取得并分存 raw，逐字比 Git、原 G04 的 API Blob 及两席四份旧 raw。该件 1,132,145 字节，Git Blob 短值 9c7a4bcf45c5，SHA-256 短值 6414c5c740c7。[E L1303–1320](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1303-L1320) [C283 L471–475](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L471-L475)

| 件 | 正式文件 | 字节 | LF | Git Blob 短值 | SHA-256 短值 |
|---|---|---:|---:|---|---|
| M | MANIFEST.md | 32517 | 289 | 7afe3afc38c6 | 39da041bb154 |
| T | kernel-cdev-range-map.md | 77976 | 578 | 679f977359fc | 27fb92938f75 |
| A | facts-and-boundaries.yaml | 429576 | 3072 | f7b45f750652 | 8af01894f93a |
| B | kernel-cdev-range-map-paths.dot | 441944 | 3055 | 34d7273b3e78 | 71a1f230624a |
| D | deferred-findings.yaml | 586728 | 1976 | 9353dd80a875 | f3fd0791c6dc |
| E | evidence.md | 421820 | 1620 | 48bdf9dbfa88 | f051ae49f179 |

作者首 G00 19:43:51，546 个唯一正项、1011 个零次负项。两份 G04 分别为主线 20:00:38、原作者 20:01:25，均为 547/1010。PR16 原议论分页 [50,0]、行评 [0]、评审 [1,0]。PR17 原议论从 [100,100,100,100,27,0] 到 [100,100,100,100,28,0]，行评 [0]、评审 [30,0]。本批正式回执唯一，作者停笔材料与私有证明短值 aa3e88a9c963 核同。作者冻结时的待发表状态和实际停笔分属各自时点。 [PR17 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7866659820)

## 固定源码及两路复算

在 x86-64 LP64 给定模型中，dev_t 沿 __kernel_dev_t、u32、__u32 到 unsigned int。MINORBITS 为 20，MINORMASK 为 1048575。MAJOR 先右移再转换为 unsigned int。S2、S3 用 TTYAUX_MAJOR=5 与 int 字面量，其他 MKDEV 夹具的实参为 unsigned int，W08 直接以 (dev_t)0 进入。登记端 range 为 unsigned long，右端 dev+range−1 使用 64 位无符号运算，out 的差先按 32 位无符号求值，所列结果均在 int 范围内。[KD L5–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h#L5-L12) [TYP L104–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L104-L105) [LL L13–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L13-L19) [ULL L20–27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L27) [MAP L43–56](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L43-L56) [TTY L156–170](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L156-L170)

S0 两次 kzalloc 分别给 D、B0。B0 的 dev=1，int 表达式 ~0 赋给 unsigned long 得 2⁶⁴−1，get=base_probe，data/next 均为 NULL。255 个槽存同一 B0。S1 的 Wide 占 [5242878,5242882]，主号 4、5 分别插 P(Wide,0)、P(Wide,1)。S2 在槽 5 最前插 tty。S3 的 console 与 tty 等长，严格小于条件令 console 在前。S4 的 260%255=5，遍历两个较短结点，把 Alias 插入 tty.next。此时槽 5 的完整链为 console → tty → Alias → Wide 的第二项 → B0。S4 的插入槽是 tty.next，槽头仍为 console。两循环的分配宽度依次 2、1、1、1，均未触发 255 截断。[MAP L43–76](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L43-L76) [MAP L140–160](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L140-L160) [CH L116–131](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L116-L131) [A L2554](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2554) [B L2551](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2551)

我从直接源码重建各次登记前后的链、指针槽和 next，再按当时快照逐案测试左界、右界及 rank。左界已排除时右式未求值。每个查询初始 best=~0UL，out=−7。E7 包含回调的实际返回及接收 kobj，E8 完成成功的顶层返回，E2/E6 完成对应空返回，E9 在回调返空时保留 best/out，重新从槽头装入 p。[MAP L108–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L138) [CH L100–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L100-L104) [CH L178–184](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L178-L184) [C283 L360–374](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L360-L374)

| 案 | 快照和设备号 | 桶 | 实际回调结点 | 顶层 kobj_s * | 最终 out | 实取边次 |
|---|---|---:|---|---|---:|---:|
| W01 | S1，5:0 | 5 | P(Wide,1) | &Wide.kobj | 2 | 5 |
| W02 | S2，5:0 | 5 | P(tty_cdev,0) | &tty_cdev.kobj | 0 | 5 |
| W03 | S3，5:1 | 5 | P(console_cdev,0) | &console_cdev.kobj | 0 | 5 |
| W04 | S4，5:2 | 5 | P(Wide,1) | &Wide.kobj | 4 | 11 |
| W05 | S4，260:8 | 5 | P(Alias,0) | &Alias.kobj | 1 | 9 |
| W06 | S4，5:3 | 5 | B0 | NULL | 5242882 | 24 |
| W07 | S4，4:1048574 | 4 | P(Wide,0) | &Wide.kobj | 0 | 5 |
| W08 | S0，0:0 | 0 | 无 | NULL | -7 | 4 |

W06 首趟底结点更新 best=2⁶⁴−2，base_probe 返 NULL，第二趟再次到 B0 时 rank 等于 best，经 E6 返回。W08 的 B0.dev=1 大于 0，右式未求值，更新 p=NULL 后经 E2 返回。C01、C02 从独立 S4 副本开始，旧 dev=9437191、count=7。C01 已写 (0,1)，cdev_add 直接返 −16。C02 已写 (8388611,2)，kmalloc 返 NULL，kobj_map 与 cdev_add 先后返 −12。两案的 255 个槽及已登记链均保持 S4。[MAP L108–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L108-L138) [CH L120–130](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L120-L130) [ENO L18–22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18-L22) [A L2965](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2965) [A L2975](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2975)

A 从 YAML 邻接与实际坐标行解值。B 直接从九个 DOT 箭头解析端点和 edge_id，两次解码每条边的八个 W 属性。两路各有七节点、两个终点、零孤点。每路 72 格、43 正、29 零、68 次实取，重复 25 次。零格分为已到未取 25 及未到 4。包含两个出边资格的源访问总数为 128。按 E1–E9 实取依次为 8、1、22、14、8、1、7、6、1。两份 W04/W06/W08 样本各 27 格、17 正、10 零、39 次实取，其中重复 22 次、已到未取 6、未到 4。两份证据头、正文、54 个物理来源行、规范化 JSON 摘要及所有 visit 字段逐一相合。正格的事件区间在每案均连续覆盖，W08 E2 的字段矛盾见 R213-01。[A L2996–3001](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2996-L3001) [B L2972–2975](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2972-L2975) [E L1324–1352](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1324-L1352) [E L1354–1382](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1354-L1382)

| 组（每路） | 案数 | 原行 / 实到 | 入口 | 内调 / 内返 | 分配调用 / 返回 | 顶返 | 读 / 写 | 实测 / 未测条件 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| S | 5 | 982 / 981 | 5 | 5 / 5 | 6 / 6 | 5 | 19 / 611 | 306 / 0 |
| W | 8 | 332 / 328 | 8 | 7 / 7 | 0 / 0 | 8 | 99 / 72 | 78 / 4 |
| C | 2 | 26 / 24 | 2 | 1 / 1 | 1 / 1 | 2 | 0 / 7 | 5 / 0 |

按各路实际事件重新分类。实到排除独立 not_reached 及短路未测行，边界分配不展开内部。M 与 T 的逐组字段、两份总表及样本计数逐项核对。已知旧值的同值写共 0，首次赋值及未指定前态的口径见 R213-02。[M L257–264](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md#L257-L264) [T L527–534](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L527-L534) [A L2996–2997](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2996-L2997) [B L2972–2973](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2972-L2973)

## 出典、引文及协议

对 M/T/A/B/D/E 的整件来源、含行尾窄窗、消费行/键和角色分别复算。依次写出四个数，表示版本、不同窄窗、消费位置和来源关系。M 为 20/71/68/138，T 为 33/343/67/628，A 为 16/98/1455/2176，B 为 16/98/1452/1930，D 为 32/1508/201/1564，E 为 50/794/352/1528。各窗 bytes、LF、SHA-256 短值以及声明角色并集的机械复核通过。按正文语义检查发现 R211-02 和 R211-03。[C283 L380–394](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L380-L394) [C283 L433–444](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L433-L444) [M L271–279](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md#L271-L279)

| 正式标签 | 固定定义实引 | bytes / LF / TAB | SHA-256 短值 |
|---|---|---:|---|
| Q1 kobj_map_init | MAP:153-157 | 110 / 5 / 6 | 77f05bd48731 |
| Q2 cdev_add | CH:120-124 | 78 / 5 / 5 | 046aad326c02 |
| Q3 kobj_map | MAP:68-72 | 128 / 5 / 11 | 8b7eafb5aafb |
| Q4 kobj_lookup | MAP:121-124 | 102 / 4 / 10 | 237881528b6c |
| Q5 kobj_lookup | MAP:125-128 | 84 / 4 / 8 | ca9ff80f66f6 |
| Q6 kobj_lookup | MAP:132-134 | 42 / 3 / 7 | 3e7f88ea323a |

六件 P1 扫描通过。新正式标签分布为 0/0/0/0/0/6，独审 P6=6/6/0。E212 六个历史围栏也分别与原 BD/IN 字节吻合，保持旧席计数。P3 重新从全 ref 解析 commit。refs/remotes/origin/time@a039d9803ade 与 refs/remotes/origin/master@265f8a5a04cd 共用 OPT、PAN 的完整 Blob。历史 refs/heads/master@e8e60cd19540 的两份 Blob 各异。前组为 kernel、fno-pie/fno-pic 和 smp_processor_id，后组为 large、fPIE 和 raw_smp_processor_id。P8 的六件增量、CONV L6 启动原句、P7 所用 PRO L69 均已核。P5/P7 的语义缺口列入本次文档项。全部技术结论限于给定源码及普通值。完整本地 P9、项目运行、编译、预处理、链接、Graphviz、QEMU、实机、真实 I/O 和安全测试均为 NOT_RUN。[E L1240–1294](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1240-L1294) [E L1297–1301](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1297-L1301) [PRO L67–69](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69) [CONV L6](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/conventions.md#L6)

## 五项历史补正

**R211-02 继续开放文档。** 原五点已核。A211 L48、B211 L52 直接消费 DC L108–129。A211 L123、B211 L127、E211 L219 直接用 LT L14，L13–16 用于定位。212 两图各自的四个显式导航、旧 E 的 26 个冻结导航登记、另三处定位、旧两路各六案 errno、各 27 个旧样本及 W03/W02 每路七笔已回取。E213 L1387–1428 这批修订所列原字、角色与窄窗可重开。旧 W04 的 −12 来自夹具回调并经上层传播。[E L1387–1399](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1387-L1399) [E L1400–1428](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1400-L1428) [E L1429–1496](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1429-L1496) [I212 L169–171](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md#L262-L264)

新 M L207 的八处、T L482/495–499/502/508–515/518–519/523 的二十九处把 A 的单行案名标为 actual_input。这些物理行只有 YAML 键。例 T L496 登记 A L2399，只有 S1 案名，区间及两项插入在 L2400。T L515、519 和 M L207 登记的 A L2947 原行仅 7 字节，短值 7fba46ff65fe。W08 结果在 A L2948，686 字节，短值 a750102909ab。B 的相应 case 行包含实际值，两路必须各自可核。判闭须区分这些导航行与真正消费的 result/事件/格子，在 M、T 的 37 个关系逐点核回，并保留已核的旧角色。[T L495–499](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L495-L499) [T L508–519](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L508-L519) [M L207](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md#L207) [A L2399–2400](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2399-L2400) [A L2947–2948](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2947-L2948) [B L2929](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2929)

**R211-03 继续开放文档。** D211 的 EXEC-71 署名、UUID 和型号已从原 L8/9/10 重取。D206/210/211/212 的作者、I206/210/211/212 的独审和四个 AD 的外层 X16 均逐层核对。I206/210/211/212 在外层的真实偏移为 +85/+89/+91/+93。I212 最终原签 L386 对应 AD212 L479。I210 的 140 个、I211 的 144 个和 I212 的 148 个限定 ID、决定与各自公开嵌入逐字相同。早期八项的 40 个冻结字段投影逐层验有键、无键、显式 null、值和原键序。[D211 L8–16](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L8-L16) [D L1779–1799](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1779-L1799) [I212 L206–353](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md#L299-L446) [I212 L386](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md#L479) [AD212 L479](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md#L479)

两笔 R205 在 D206 L624/625 为冻结开放。I206 L318/319 的“本次签闭”各 86 字节、1 LF，短值 8aa5b77c299b、5e783c903696，分别等于 AD206 L403/404。D210 L184 两个对象的 D206_open、I206_closed 及嵌套数据均已核，该层缺 decision。D211 L193/194 的原词为“本席签闭”，短值 fc1013f7ed12、c2cff3ad8f51。两个 ID 各计历史已闭一次。[D206 L624–625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) [I206 L318–319](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [AD206 L403–404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [D210 L184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184) [D211 L193–194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L194) [E L1512–1513](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1512-L1513)

四个 AD 的日期与命名时区都在各自原 L11–12，48 字节、2 LF，短值 04656dda081f。D213 L1781/1784/1787/1790 与 E213 L1508/1511/1502/1505 输出了 date/date_timezone，其逐点来源仅含对应外层 coordinator 段及采纳句。两者均未提供这两行。提交时间的数值与 Git 一致，作者冻结文件的日期精度可保留。独审另从每批 G04 回执核出下表的时序。判闭须把四组外层日期/时区原行、采用的实际回读时点及出处接到 D/E 相应消费点，可分别复开作者冻结、独审签署、外层发表与回读。[AD206 L11–12](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L11-L12) [AD210 L11–12](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L11-L12) [AD211 L11–12](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L11-L12) [AD212 L11–12](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md#L11-L12) [E L1500–1511](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1500-L1511)

| 批 | 作者执行提交 | 主线执行 G04 | 作者 G04 | 内层独审签署 | 外层提交 | 外层 G04 |
|---|---|---|---|---|---|---|
| 206 | 12:31:29 | 12:32:18 | 12:33:12 | 12:52:21 | 13:10:39 | 13:11:34 |
| 210 | 17:15:44 | 17:16:36 | 17:17:27 | 17:37:23 | 17:52:49 | 17:53:46 |
| 211 | 18:16:30 | 18:17:22 | 18:18:03 | 18:32:03 | 18:47:07 | 18:48:07 |
| 212 | 19:10:38 | 19:11:30 | 19:12:19 | 19:26:51 | 19:41:48 | 19:42:49 |

表内均为 2026-12-19 上海时间。

**R212-01 本次签闭。** A212 从 YAML、B212 从十条真实 DOT 边各自解出 80 格。每图 53 正、27 零、85 实取，向量 8/3/22/17/5/0/5/17/5/3。两图各自的 W01/W04/W07 样本 30/19/11/32，原 60 个具体投影逐个与 E212 核同。主号查找内层返回的事件号依 W01–W08 为 23、25、25、32、37、32、44、39。三次未命中的 E2/E10 新边界为 W01 20–23/24–28，W05 34–37/38–42，W07 41–44/45–49。五次命中的 E7/E9 为 W02、W03 各 23–25/26–38，W04、W06 各 30–32/33–45，W08 为 37–39/40–52。每案实走边无重复或缺失动作。W01 初始由 H.next 取 NR，以 container_of 得实际 inode_s * R。更新操作分别读成员、转换、写游标，最后比较头锚。D212 三案见证在 A/B 分别回取，分界、内层返回、外层赋值与返回均与源码相符。[IN L238–259](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L238-L259) [IN L301–319](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L301-L319) [T L542–552](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L542-L552) [E L1517–1525](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1517-L1525) [E L1565–1573](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1565-L1573) [D L1968–1975](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1968-L1975)

**R212-02 本次签闭。** 两份旧 C 组各 36 行、34 实到、2 项未测。旧 call 标签共 4 个。C01、C02 各直接进入 ilookup，内部由 IN L307 调 find_inode_fast，内层/顶层分别为 inode_s * 的 NULL/NULL 和 Ix/Ix。C03 直接进入 I_BDEV(I1)，BD L49 内部调 BDEV_I(I1)，内部 bdev_inode_s * E1、顶层 blk_dev_s * A1。故逐案入口/内调/内返/顶返各一路，合计 3/3/3/3。已核两图各案、三组汇总、旧 M/T 原分类与 E/D/T 的分层投影。213 新 S/W/C 的入口/内部调用/边界分配返回另算，详见本审组表。[BD L42–50](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L42-L50) [IN L301–319](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L301-L319) [T L554–561](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L554-L561) [E L1559–1561](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1559-L1561) [E L1607–1609](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1607-L1609) [D L1968](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1968) [D L1972](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1972)

**R212-03 本次签闭。** 旧 BD L153–155 的 Q4 固定围栏为 82 字节、3 LF、3 TAB，短值 5671196eb9e7。逐案读取新 T 的九个写入及两图各九个旧事件。S3 的 A0.bd_dev、I0.i_rdev、I0.i_ino 依次写 8388608，S5 的 A1/I1 同序写 8388609，S7 的 A2/I2 同序写 8388624。前两项为 dev_t，末项为 unsigned long，原值均是相应类型的零。零初始化与登记写入的两种状态一致。[BD L151–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L151-L157) [T L567–576](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L567-L576) [E212 L723–728](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L723-L728) [E L1562–1564](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1562-L1564) [E L1610–1616](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1610-L1616)

## 本批新增文档项

**R213-01 本次新增开放文档。** W08 在 MAP L116 见 p=NULL，E2 从事件 13 负责至事件 14 的顶层返回。A L2963、B L2943 的末行均明确给出 kobj_s * NULL。但 A L3065、B L2991 该格第二次 SCAN 到达、全路径第 4 实次的 top_return 为 NOT_RETURNED。两行短值 79165422a10d、fef72e706371。E L1345、1375 原样投影，短值 f1cadfa04b02、727e82c1e8c3。D L1976 的 W08 结果正确，并引用了这两格。另一条实际空出口 W06 E6 已给 NULL。后继独审须各自从 MAP L116/137、两份事件尾、两图 E2/E6/E7/E8/E9 的实际区间和有类型返回核回，并同步核满两份 27 格的头/原格/正文和 D 的见证，再签闭。原 72/43/29/68 与 27/17/10/39 分母保留。[MAP L132–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L132-L138) [A L2962–2963](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2962-L2963) [B L2942–2943](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2942-L2943) [A L3065](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L3065) [B L2991](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2991) [E L1345](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1345) [E L1375](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1375) [D L1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1976)

**R213-02 本次新增开放文档。** 两图每一笔 write 都用了布尔 equal。S1 事件 17 的 P(Wide,0).get 明记原值为 UNSPECIFIED_KMALLOC_BYTES，却与已知值相异的一笔写共用 equal=false。固定 MAP L54 的 kmalloc 未给旧字节赋值。两图各自共有 25 笔这种写，另有 70 笔 NOT_ASSIGNED 局部首次赋值。说明只说按事件行计算，M/T 的等值写总数没有说明可比旧值的分母。已给定旧值而可比较的 S/W/C 分别为 562/29/4，已知同值均为 0。S 有 25 笔分配旧字节未指定及 24 笔局部首次赋值，W/C 的首次赋值为 43/3。这不影响已知字段的后值、登记和查找结果。判闭须将已知同值、已知异值、未指定前态和首次赋值分列，或明确定义旧布尔为“已证同值”并给出可比/不可比分母。复算两图、M/T 所用统计，使四种口径可以按行重开。[MAP L54–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L54-L63) [A L1608](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L1608) [A L2418](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2418) [B L1607](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L1607) [B L2420](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2420) [M L257–264](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md#L257-L264) [T L527–534](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L527-L534)

**R213-03 本次新增开放文档。** D L1976 的 U213-01 静态见证给两路 W01、W02、W04、W05、W07 都写入 examined=[]。逐案回到它自身标明的 A L2609/2642/2708/2763/2915 与 B L2604/2635/2697/2750/2898，真实检查结点分别为 1、1、4、3、1 个。W05 确实先查 console、tty，才到 Alias。D 的同名字段在 W06、W08 则完整保存 10、1 笔，没有标明其他五案省略该字段。两个来源各有 10 笔实查在 D 的五个空数组中丢失。D 的 selected、out、顶层返回、桶、终点、S1 插入与所引实取边均已核准。判闭须从两份冻结原图逐案还原，完整列出实际 examined，或将省略字段与实查为空明确区分，并核所有实际消费。U213-01 的运行观察门仍为 needs_evidence。 [D L1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1976) [A L2708](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2708) [A L2763](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2763) [B L2697](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2697) [B L2750](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2750) [C283 L429](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L429)

## 台账及恢复条件

211 作者 77/3/61，后审 79/4/61。212 作者 79/4/62，后审 81/5/62。213 作者冻结时继承 148 项，加 U213-01 后为 81/5/63，共 149 项，作者签闭零。本审签闭 3、续开 2、新开 3，后审 84/5/63，共 152 项。D00-210 按原先签闭保持，D00-211 余 R211-02/03，D00-212 三项本次均签闭，D00-213 余 R213-01/02/03。D00 分组不重复计数。[I212 L200–206](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md#L293-L299) [D L1776–1778](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1776-L1778) [D L1962–1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1962-L1976)

62 项旧技术待证逐 ID 保留个别授权与证据门。U213-01 加为第 63 项。A/B 的 S1 两个数组项、同号 W01/W02 的归属、W04/W07 的同 data 不同结点、W05 同桶另一主号、W06 底回调和二趟、W08 原 out 均是静态见证。复开须由 Owner 另授同构建、配置与装入实例的对象观察范围，取得对应实际 D、B0、probe、cdev/kobj 身份、登记/回调顺序及真实 out/分层返回。每项仅在其原定证据到位后交独审判断。[D L1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1976) [C283 L425–429](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L425-L429)

下表沿 I212 原笔次序。D213 行与 I212 原行逐项可重开，新项显示首次出现时点。

| qualified_id | 本次处置 | D213 行 | I212 行 |
|---|---|---:|---:|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 1801 | 206 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 1802 | 207 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 1803 | 208 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 1804 | 209 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 1805 | 210 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 1806 | 211 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 1807 | 212 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 1808 | 213 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 1809 | 214 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 1810 | 215 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 1811 | 216 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 1812 | 217 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 1813 | 218 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 1814 | 219 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 1815 | 220 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 1816 | 221 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 1817 | 222 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 1818 | 223 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 1819 | 224 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 1820 | 225 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 1821 | 226 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 1822 | 227 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 1823 | 228 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 1824 | 229 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 1825 | 230 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 1826 | 231 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 1827 | 232 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 1828 | 233 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 1829 | 234 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 1830 | 235 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 1831 | 236 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 1832 | 237 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 1833 | 238 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 1834 | 239 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 1835 | 240 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 1836 | 241 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 1837 | 242 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 1838 | 243 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 1839 | 244 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 1840 | 245 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 1841 | 246 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 1842 | 247 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 1843 | 248 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 1844 | 249 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 1845 | 250 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 1846 | 251 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 1847 | 252 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 1848 | 253 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 1849 | 254 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 1850 | 255 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 1851 | 256 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 1852 | 257 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 1853 | 258 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 1854 | 259 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 1855 | 260 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 1856 | 261 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 1857 | 262 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 1858 | 263 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 1859 | 264 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 1860 | 265 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 1861 | 266 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 1862 | 267 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 1863 | 268 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 1864 | 269 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 1865 | 270 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 1866 | 271 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 1867 | 272 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 1868 | 273 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 1869 | 274 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 继续技术待证 | 1870 | 275 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 继续技术待证 | 1871 | 276 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 继续技术待证 | 1872 | 277 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 继续技术待证 | 1873 | 278 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 继续技术待证 | 1874 | 279 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 继续技术待证 | 1875 | 280 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 继续技术待证 | 1876 | 281 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 继续技术待证 | 1877 | 282 |
| MyOS2:178:U178-01 | 继续技术待证 | 1878 | 283 |
| MyOS2:178:U178-02 | 继续技术待证 | 1879 | 284 |
| MyOS2:178:U178-03 | 继续技术待证 | 1880 | 285 |
| MyOS2:178:U178-04 | 继续技术待证 | 1881 | 286 |
| MyOS2:179:U179-01 | 继续技术待证 | 1882 | 287 |
| MyOS2:179:U179-02 | 继续技术待证 | 1883 | 288 |
| MyOS2:180:U180-01 | 继续技术待证 | 1884 | 289 |
| MyOS2:180:U180-02 | 继续技术待证 | 1885 | 290 |
| MyOS2:181:U181-01 | 继续技术待证 | 1886 | 291 |
| MyOS2:181:U181-02 | 继续技术待证 | 1887 | 292 |
| MyOS2:182:U182-01 | 继续技术待证 | 1888 | 293 |
| MyOS2:182:U182-02 | 继续技术待证 | 1889 | 294 |
| MyOS2:183:U183-01 | 继续技术待证 | 1890 | 295 |
| MyOS2:183:U183-02 | 继续技术待证 | 1891 | 296 |
| MyOS2:184:U184-01 | 继续技术待证 | 1892 | 297 |
| MyOS2:184:U184-02 | 继续技术待证 | 1893 | 298 |
| MyOS2:184:U184-03 | 继续技术待证 | 1894 | 299 |
| MyOS2:185:U185-01 | 继续技术待证 | 1895 | 300 |
| MyOS2:185:U185-02 | 继续技术待证 | 1896 | 301 |
| MyOS2:186:U186-01 | 继续技术待证 | 1897 | 302 |
| MyOS2:186:U186-02 | 继续技术待证 | 1898 | 303 |
| MyOS2:186:U186-03 | 继续技术待证 | 1899 | 304 |
| MyOS2:187:U187-01 | 继续技术待证 | 1900 | 305 |
| MyOS2:187:U187-02 | 继续技术待证 | 1901 | 306 |
| MyOS2:188:U188-01 | 继续技术待证 | 1902 | 307 |
| MyOS2:188:U188-02 | 继续技术待证 | 1903 | 308 |
| MyOS2:189:U189-01 | 继续技术待证 | 1904 | 309 |
| MyOS2:189:U189-02 | 继续技术待证 | 1905 | 310 |
| MyOS2:190:U190-01 | 继续技术待证 | 1906 | 311 |
| MyOS2:190:U190-02 | 继续技术待证 | 1907 | 312 |
| MyOS2:191:U191-01 | 继续技术待证 | 1908 | 313 |
| MyOS2:191:U191-02 | 继续技术待证 | 1909 | 314 |
| MyOS2:192:U192-01 | 继续技术待证 | 1910 | 315 |
| MyOS2:192:U192-02 | 继续技术待证 | 1911 | 316 |
| MyOS2:193:U193-01 | 继续技术待证 | 1912 | 317 |
| MyOS2:194:U194-01 | 继续技术待证 | 1913 | 318 |
| MyOS2:195:U195-01 | 继续技术待证 | 1914 | 319 |
| MyOS2:196:U196-01 | 继续技术待证 | 1915 | 320 |
| MyOS2:197:U197-01 | 继续技术待证 | 1916 | 321 |
| MyOS2:198:U198-01 | 继续技术待证 | 1917 | 322 |
| MyOS2:199:U199-01 | 继续技术待证 | 1918 | 323 |
| MyOS2:200:U200-01 | 继续技术待证 | 1919 | 324 |
| MyOS2:201:U201-01 | 继续技术待证 | 1920 | 325 |
| MyOS2:202:U202-01 | 继续技术待证 | 1921 | 326 |
| MyOS2:203:U203-01 | 继续技术待证 | 1922 | 327 |
| MyOS2:204:U204-01 | 继续技术待证 | 1923 | 328 |
| MyOS2:205:U205-01 | 继续技术待证 | 1924 | 329 |
| MyOS2:206:U206-01 | 继续技术待证 | 1925 | 330 |
| MyOS2:207:U207-01 | 继续技术待证 | 1926 | 331 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 1927 | 332 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 1928 | 333 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 1929 | 334 |
| MyOS2:208:U208-01 | 继续技术待证 | 1930 | 335 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 1931 | 336 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 1932 | 337 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 1933 | 338 |
| MyOS2:209:U209-01 | 继续技术待证 | 1934 | 339 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 1935 | 340 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 1936 | 341 |
| MyOS2:210:U210-01 | 继续技术待证 | 1937 | 342 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 1938 | 343 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 1939 | 344 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 1940 | 345 |
| MyOS2:211:U211-01 | 继续技术待证 | 1941 | 346 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 1942 | 347 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 继续开放文档 | 1943 | 348 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 继续开放文档 | 1944 | 349 |
| MyOS2:212:U212-01 | 继续技术待证 | 1945 | 350 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 本次签闭 | 1946 | 351 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 本次签闭 | 1947 | 352 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 本次签闭 | 1948 | 353 |
| MyOS2:213:U213-01 | 本批新增技术待证 | 1976 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 本批新增开放文档 | 本次独审 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 本批新增开放文档 | 本次独审 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 本批新增开放文档 | 本次独审 | — |

独审署名　MYOS2-LEAD-002-CODEX-REVIEW-213　01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f　gpt-6.2-astra / max　UNATTESTED　2026-12-19T20:23:32+08:00
