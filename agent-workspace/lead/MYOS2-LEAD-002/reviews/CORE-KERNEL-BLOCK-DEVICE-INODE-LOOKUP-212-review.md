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
- agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md
open_questions:
- R211-02 对齐五笔旧角色投影的正文、消费索引与声明窗，特别是 LT L13–16，并逐一核同批各件明确列作导航的窗口。
- R211-03 从 D211 作者署名和 UUID 原字段、AD206/AD211 外层署名及 I206/I211 内层原签核回每个实际采用的签署层。
- R212-01 按合同给 E2/E7 归还三笔未命中与五笔命中的 find_inode_fast 返回，两图、样本和技术见证重取。
- R212-02 将 C 组三次夹具入口与内部三次调用分别计，统一三案入口、返回及各消费件的统计。
- R212-03 用 BD L153–155 和两图 S3/S5/S7 的字段写，明确正文所述三字段发布顺序。
- 62 项技术待证各自保留原授权与观察门，含 MyOS2:212:U212-01。
followup_id: CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28dea-be2f-7470-8a68-8d81fe301f45
    canonical: MYOS2-LEAD-002-CODEX-EXEC-72
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28e01-7fa4-7250-822c-ebcd50017cb9
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-212
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28e0e-9776-7283-919a-6cbcfec0ba15
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-213
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-72
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-212
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-213
published_by: MYOS2-A-X16
reviewed_exec_short12: 3c125777367a
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 9d4655d36cee
designed_contract_sha256_short12: d4646982e37e
D00:
- R211-02
- R211-03
- R212-01
- R212-02
- R212-03
closed_items:
- R210-03
- R211-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第212批独立技术裁定与主线采纳

212 的有界块设备 inode 构造和查找结果通过，正式文档退回。两图各 80/53/27/85，W01、W04、W07 样本各 30/19/11/32。签闭 R210-03、R211-01。R211-02、R211-03 继续开放，新开 R212-01、R212-02、R212-03。独审后为 81/5/62，共 148 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-72 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865933532)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-212 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-213 提交[后继合同](../283-kernel-cdev-range-map-contract.md)。

以下为独审原件，SHA-256 短12 为 `9d4655d36cee`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212
batch: 212
record_type: independent_technical_review
evidence_class: 阶段 2 固定源码、普通对象和原始字节、作者停笔及发表回读原件
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-212
reviewer_task_id: 01a28e01-7fa4-7250-822c-ebcd50017cb9
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
phase: 2
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T19:26:51+08:00'
status: final
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_release_short12: 435d601a7cec
exec_parent_short12: 65bdd0f9361d
reviewed_exec_short12: 3c125777367a
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-72
reviewed_author_task_id: 01a28dea-be2f-7470-8a68-8d81fe301f45
author_frozen_P6: 6/6/0
independent_recheck_P6: 6/6/0
actual_author_G04: PASS
actual_author_G04_at: '2026-12-19T19:12:19+08:00'
actual_author_G04_marker: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865933532
author_stop: true
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R211-02
- R211-03
- R212-01
- R212-02
- R212-03
closed_items:
- R210-03
- R211-01
author_212_freeze:
- 79
- 4
- 62
review_212_disposition:
- 81
- 5
- 62
full_local_P9: NOT_RUN
runtime: NOT_RUN
inputs_read:
- Owner 在 X16 的本窗直接恢复原令、绑定与恢复核验，第 212 批包、真实派单、主线 G04、作者 G04 与停笔。
- 现行工作令第 30、31 条、16 项项目规范、MA 1.1-r10.359 共用和接收配套、Mne 局部等 28 项，13 个阅读段本人分别原生确认末完整行。
- C282 @ 435d601a7cec / agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md
- AD211 @ 435d601a7cec / agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
- K211 @ 435d601a7cec / agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md
- 执行提交 3c125777367a 六件、两个 G04 的固定 Contents、活动 Contents、API Blob、树及讨论快照。
- 固定 time 的块设备、VFS、嵌入类型、链表、配置、接口与直接消费者。旧 210/211 执行原件、204–211 实际签名和本次使用的独审原行及公开嵌入。
open_questions:
- R211-02 对齐五笔旧角色投影的正文、消费索引与声明窗，特别是 LT L13–16，并逐一核同批各件明确列作导航的窗口。
- R211-03 从 D211 作者署名和 UUID 原字段、AD206/AD211 外层署名及 I206/I211 内层原签核回每个实际采用的签署层。
- R212-01 按合同给 E2/E7 归还三笔未命中与五笔命中的 find_inode_fast 返回，两图、样本和技术见证重取。
- R212-02 将 C 组三次夹具入口与内部三次调用分别计，统一三案入口、返回及各消费件的统计。
- R212-03 用 BD L153–155 和两图 S3/S5/S7 的字段写，明确正文所述三字段发布顺序。
- 62 项技术待证各自保留原授权与观察门，含 MyOS2:212:U212-01。
---

# 第 212 批块设备 inode 入链、登记和查找独立审查

**技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。** S6 已有 I2，号码仍为零。S7 对同一个 A2、I2 完成三次赋值。W07 和 W08 使用相同的 K2，先得到空指针，再得到 A2。两图各有 80 格、53 格正、27 格零、85 次遍历。正式退回的五项及各自判闭条件见下表和逐项裁定。 [C282 L420–456](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L420-L456) [A212 L904–905](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L904-L905) [E212 L797–798](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L797-L798) [E212 L837–838](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L837-L838)

## 原令、正式版本与停笔

MYOS2-LEAD-002-CODEX-REVIEW-212（01a28e01-7fa4-7250-822c-ebcd50017cb9）依第 31 条独立签署。派单登记 gpt-6.2-astra / max，后台认证 UNATTESTED。只用现有订阅。当前业务指令是本窗 Owner 直接决定和现行工作令，212 主题取自已发表的 C282。本窗截至本次独审的正式进度为 1/5，X16 累计 11，换代 11/20。下一格以本轮裁定、检查点和 213 合同真正发表回读为条件。 [C282 L376–387](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L376-L387)

我重开 lead@435d601a7cec 的三件原文。I211 与 AD211 L92–447 唯一一次逐字节相等，内层 I211 的签署在其 L356，AD211 外层的 X16 和原生绑定在 L32–37。I210 和 I206 的公开嵌入各从 L90、L86 开始，偏移分别为 89、85。 [AD211 L30–48](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L30-L48) [AD211 L85–96](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L85-L96) [AD211 L447](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L447) [K211 L1–22](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md#L1-L22) [C282 L383–387](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L383-L387)

| 原件 | Blob 短 12 | 字节 / LF | SHA-256 短 12 |
| --- | --- | --- | --- |
| [C282](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md) | 83f0730afa2f | 94862 / 557 | 50c5ac27e4a7 |
| [K211](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md) | 14c6faea706e | 11422 / 178 | 6b04d3b0cdea |
| [AD211](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md) | e4ba0b1ba871 | 62364 / 447 | 830506b93c13 |
| I211，公开嵌入 | 原件私存 | 57983 / 356 | 71fd23fdcca5 |

作者 MYOS2-LEAD-002-CODEX-EXEC-72（01a28dea-be2f-7470-8a68-8d81fe301f45）已停笔。作者原 G00 为 18:49:04，主线执行 G04 为 19:11:30，作者独立 G04 为 19:12:19，停笔在 19:12:54，均为上海时间。停笔原件绑定作者回读短 SHA 89419004dd01。作者冻结时 mainline_acceptance=PENDING。本次独审结果待 X16 核稿采纳。[212 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865635000) [执行发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865933532)

执行 parent 65bdd0f9361d → 3c125777367a 是一个提交。两份 G04 原始快照分别重比 fixed Contents、active Contents 和 API Blob，均与 Git blob、本人所见冻结候选同字节。E 超过 1 MiB，fixed 与 active 的元数据均给 encoding=none，我分别按相应取回的真实 raw 字节核对，Blob 另解 base64。旧树 2596 个文件全保留，新树 2602 个，差集恰为下列六件。lead、time、direct master 各有 2025、1107、1256 个文件。

| 执行件 | 文件 | Blob 短 12 | 字节 / LF | SHA-256 短 12 | 来源版本 / 声明窗 / 消费行 |
| --- | --- | --- | --- | --- | --- |
| M | [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md) | 52bca07d4b92 | 44494 / 230 | 2226325e76d5 | 29 / 121 / 53 |
| T | [kernel-block-device-inode-lookup.md](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md) | 6442d5c4ccf8 | 46177 / 210 | 6831bb68918e | 35 / 145 / 41 |
| A | [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml) | 62368b3a7c6a | 251217 / 1736 | e22fcbfaadee | 25 / 159 / 803 |
| B | [kernel-block-device-inode-lookup-paths.dot](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot) | 3bb4229ab357 | 257588 / 1769 | 23899779a0c6 | 25 / 167 / 812 |
| D | [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml) | 929aa725b8da | 789007 / 505 | 94b0e5417ead | 49 / 2534 / 185 |
| E | [evidence.md](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md) | 9c7a4bcf45c5 | 1132145 / 1177 | 6414c5c740c7 | 120 / 1575 / 410 |

PR16 普通评论分页 49/0、评审 1/0、行评 0。PR17 普通评论 100/100/100/100/26/0、评审 30/0、行评 0。两份回读各自从原始评论全文核出登记的 535 个正标记各命中一次且归原评论，963 个负标记零命中。PR17 第 212 批作者回执在原评论 7865933532。

## 从固定源码重建对象、字段和返回

bd_init_fs_context 取 init_pseudo 返回的私有上下文并设 bdev_sops。pseudo_fs_fill_super 选 ctx.ops 为 s_op。alloc_inode 读 s_op、检查其 alloc_inode 槽，再以本次 S 调该回调。建根也走 new_inode。IN L98 赋零，LIB L59 的根号 1 位于注释。S0 从头锚 H 与真实根结点 NR 两向相连开始。Eᵢ 含 bdev 与 vfs_inode 两个不同成员。i_sb_list 在 Iᵢ 内，头部 anchor 在 S.s_inodes 内。 [BD L35–59](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L35-L59) [BD L76–106](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L106) [LIB L40–66](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L40-L66) [SU L157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L157) [IN L91–98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L91-L98) [IN L143–156](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L143-L156)

KD 的 MINORBITS=20。K0、K1、K2、K7 分别为 0x800000、0x800001、0x800010、0x800007，对应十进制 8388608、8388609、8388624、8388615。dev_t 由 u32 得，传入 ilookup 时转换为 unsigned long。partno 形参为 uint8_t，bd_partno 为 u8。i_mode 为 umode_t，S_IFBLK 为八进制 0060000，即 24576。bd_dev 与 i_rdev 为 dev_t，i_ino 为 ulong。bd_inode 指向嵌入 inode，bd_disk、bd_queue 对应盘和请求队列。固定 gendisk 先设 queue 再分配 part0，另在 MKDEV 后调用 bdev_add。S4 对分区号 1 的直接调用来自夹具。 [KD L7–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h#L7-L12) [KT L29–35](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L29-L35) [KT L105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L105) [KT L120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L120) [KI L13–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L13-L19) [UI L20–27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L27) [STAT L12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L12) [BT L49–65](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L49-L65) [FS L549–581](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L549-L581) [GH L106–114](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L106-L114) [GH L147–158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L147-L158)

| 步骤 | 所属盘 / 分区 | 入环顺序及 count | 实际结果 |
| --- | --- | --- | --- |
| S0 | 给定 | R，1 | R.i_sb=S，R.i_ino=0 |
| S1 | D0 / 0 | R，1 | 缓存分配返回 NULL，回调、alloc_inode、new_inode、bdev_alloc 全部返空 |
| S2 | D0 / 0 | R I0，2 | A0 指向 I0 和 Q0，三个号码为 0 |
| S3 | A0 / K0 | R I0，2 | A0.bd_dev、I0.i_rdev、I0.i_ino 依次取 K0，返 void |
| S4 | D0 / 1 | R I0 I1，3 | A1 与 A0 共盘共 Q0，I1 独立且号为 0 |
| S5 | A1 / K1 | R I0 I1，3 | 三处写 K1，A0 仍为 K0 |
| S6 | D1 / 0 | R I0 I1 I2，4 | A2 指向 I2 和 Q1，I2 已入环，号为 0 |
| S7 | A2 / K2 | R I0 I1 I2，4 | 三处写 K2，保留容器、两向邻接及 count |

每个成功容器先只清 bdev 区。inode 旧存储未指定，栈帧首次赋值前未赋值，指针零值按合同的目标表示投影。IN L91、L281 两次写 i_sb。IN L113、BD L135 两次写 i_rdev。INIT_LIST_S 先写新结点 next/prev 指向自身，每次插入随后写 H.prev、新.next、新.prev、旧尾.next，最后写 count+1。三次旧尾依次为 NR、N0、N1；反向序总与正向序相反。三个 i_sb 与三个 i_rdev 等值复写，加上 A0/A2 的 bd_partno 等值写，共八次。 [BD L52–59](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L52-L59) [BD L126–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L126-L157) [IN L85–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L85-L141) [IN L274–290](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L274-L290) [LIST L147–168](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L147-L168) [LIST L187–197](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L187-L197) [LIST L219–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L219-L223) [LIST L662–667](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L662-L667)

| 查找 | 快照 / 号 | 按顺序实读的实体 | 号码 / 锚 / sb 比较 | 遍历 | 顶层 blk_dev_s * |
| --- | --- | --- | --- | --- | --- |
| W01 | S0/K0 | R | 1 / 2 / 0 | 6 | NULL |
| W02 | S3/K0 | R I0 | 2 / 2 / 1 | 8 | A0 |
| W03 | S5/K0 | R I0 | 2 / 2 / 1 | 8 | A0 |
| W04 | S5/K1 | R I0 I1 | 3 / 3 / 1 | 11 | A1 |
| W05 | S5/K7 | R I0 I1 | 3 / 4 / 0 | 12 | NULL |
| W06 | S7/K1 | R I0 I1 | 3 / 3 / 1 | 11 | A1 |
| W07 | S6/K2 | R I0 I1 I2 | 4 / 5 / 0 | 15 | NULL |
| W08 | S7/K2 | R I0 I1 I2 | 4 / 4 / 1 | 14 | A2 |

W 共读 22 个实体号码、做 25 次锚比较，17 个号码失配立即继续。仅 5 次读 i_sb，E6 条件受检 5 次、取边 0 次。锚处只有成员地址比较，实体号和归属均未求值。5 次命中均从原 inode 恢复容器、取 bdev、对同一 inode 调 iput 后返回。3 次未中从 BD L241 返回。W03 未读后续 I1，W06 未读后续 I2。C01 的空头自指，首次锚测试即止，无实体读。C02 在 Sother 独立环得 Ix。C03 在 S4 由 I1 恢复 E1 并取 A1，此时 K1 未发布。 [LM L164–176](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L164-L176) [IN L234–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L234-L260) [IN L301–320](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L301-L320) [BD L231–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L231-L250) [IN L332–349](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L332-L349) [C282 L433–435](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L433-L435)

## 两份图的分母

A 从冻结 YAML 的 coordinates 数组和 adjacency 取数。B 逐个解析真实有向边的源、目的、edge_id 和 W 属性，再解 DOT 字符串与内层 JSON。每图九个节点、十条边、两个终点，零个孤点。八案共 80 格，53 格取边、13 格源到达而零取、14 格源未达；85 次遍历中有 32 次重复取同一案边。按 E1–E10 次数为 8、3、22、17、5、0、5、17、5、3。各案路径、逐边的源访问序号和真实终点已分别与独立环遍历核等。 [A212 L1652–1657](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1652-L1657) [B212 L1664–1687](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1664-L1687) [B212 L1751–1769](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1751-L1769)

各取 W01、W04、W07 十格，共 30 格、19 正、11 零、32 次遍历。A 的样本指针使用实际数组下标，B 用实际源/目的/边号/案属性。两组 30 个真正原行的短摘要、字面、解码值均吻合。W07/W08 另行分别同 S6/S7 快照重开。M L176–190、T L191–198、E 两个样本头和正文、D L505 窄见证均按各自所属成图取数。 [M212 L176–190](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md#L176-L190) [T212 L191–198](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L191-L198) [E212 L763–798](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L763-L798) [E212 L803–838](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L803-L838) [D212 L505](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L505)

| 组 | 原事件 / 实到动作 | 实参 / 转换 / 调用 | 局部写 / 成员读 / 成员写 / 整区写 | 实测条件 / 分层返回 | 未求值条件 |
| --- | --- | --- | --- | --- | --- |
| S，7 步 | 314 / 314 | 27 / 15 / 46 | 26 / 36 / 60 / 3 | 48 / 53（46 内、7 顶） | 0 |
| W，8 案 | 337 / 314 | 32 / 43 / 26 | 62 / 52 / 0 / 0 | 65 / 34（26 内、8 顶） | 23 |
| C，3 案，按冻稿口径 | 36 / 34 | 4 / 4 / 4 | 8 / 4 / 0 / 0 | 4 / 6（3 内、3 顶） | 2 |

S 的调用按四次分配入口逐次重演，含 4 次 alloc_inode、4 次 bdev_alloc_inode、4 次 kmem_cache_alloc、3 次 inode_init_always、3 次 memset、三个完整成功尾插和三次 I_BDEV/BDEV_I 转换。W 的 26 次内部调用为 8 次 ilookup、8 次 find_inode_fast、5 次 BDEV_I、5 次 iput。C 的 4 个原 call 行需按入口与内部职责分开，见 R212-02。 [A212 L1652](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1652) [B212 L1664](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1664)

## 四项前轮补正的独立裁定

**R210-03 本席签闭。** 我从 T210、E210 的 L33 版本与 L34 原数组按原序、原键和原重数逐个回切。T 的 98 项由前审已回切 80 项和遗漏 A5/B13 项组成。E 的 434 项由前审已回切 368 项和遗漏 A29/B37 项组成。每项的范围、含行尾字节、LF、短 SHA 及原用途相等，包含窗和重叠窗均保留原条目。原候选元数据 commit_short12 为 null，旧候选与 70ec23a6e021 的实物 A（567277 字节、188 LF）及 B（581246 字节、184 LF）逐字相等。M/A/B/D 的既有回切数 61/574/574/12 属 211 审时点。 [T210 L33–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L33-L34) [E210 L33–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L33-L34) [E211 L39](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L39) [E212 L846–915](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L846-L915)

M210 L46 只给六件位置。L47/48 两图的分组、全图数据分别核回，L92/93 各为 64/50/14/62，样本 24/19/5/26。L77 从各自 P1–P4 的 call_chain、三条对象写、四邻接、count 和 return_order 重算。L81–83 用每案探测、实体、命中、锚、整对复制和顶层返回。L87/88 用各案 upper 内比较、选择、迭代、父项读取和嵌套探测。本次依旧 M 的列次序所得如下，两路相同。 [M210 L46–48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L46-L48) [M210 L76–93](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L76-L93) [A210 L43–46](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L43-L46) [A210 L57–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L57-L76) [B210 L43–46](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L43-L46) [B210 L57–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L57-L76) [E212 L916–918](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L916-L918)

| 旧 M 行 | 从两图各自原案重算的有序值 |
| --- | --- |
| 77 | 4 / 12 / 16 / 4 / 16 / 8 |
| 81 | 8 / 14 / 9 / 6 / 8 / 8 / 8 |
| 82 | 7 / 10 / 9 / 3 / 7 / 7 / 7 |
| 83 | 4 / 5 / 4 / 1 / 4 / 4 / 4 |
| 87 | 4 / 3 / 3 / 3 / 1 / 2 / 1 / 3 / 1 / 4 |
| 88 | 2 / 1 / 1 / 1 / 0 / 1 / 0 / 2 / 0 / 2 |

**R211-01 本席签闭。** 我按 A211 L53–66、B211 L57–70 所属十四案逐事件分辨右值和左值。DEV L65 一条表达式先读全局 mnt，再读 mnt_sb，每次只新增一笔 s 的局部写。FC L141、DEV L65、FC L150 各 4 笔，SU L446 和 FC L116 各 7 笔，分属其调用栈。W/S/C 分别增加 14/12/0。各案所有原 before=null 的写均按原索引核对；FC L62 未给局部 fc 初值，L65 首赋与已经零分配的指针成员分开，原整数零、false、已知指针保持类型。W06 的 FC L116 原读 receiver=r、field=d_sb 后才写 put_fs_context 自己的 sb。 [FC L57–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L57-L72) [FC L111–118](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L111-L118) [FC L139–153](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L139-L153) [DEV L59–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L59-L68) [SU L423–446](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L423-L446) [E212 L927–942](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L927-L942) [E212 L1015–1030](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L1015-L1030)

W 的旧 591 行变 605，S 的 361 行变 373，C 的 89 行保持 89；C01 有两个直接返回。两图各自的 W05/06/07/08 分别有 2/5/2/5 笔新写进入原实边。每个新增动作按原到达和动作次序带回，W06 的 E6、E9 分属取根和清理。两图仍各为 72/29/43/29，W03/W04/W06 各 27/11/16/11。M211 头和对应表，T211 L76–89，E211 的旧头、分组及样本均能按原类别重建，计数未把新增写当成图遍历。 [A211 L205–208](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L205-L208) [B211 L200](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L200) [B211 L227](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L227) [M211 L78–90](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md#L78-L90) [T211 L76–88](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L76-L88) [E211 L140–151](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L140-L151) [E212 L943–1014](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L943-L1014) [E212 L1031–1102](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L1031-L1102)

**R211-02 继续开放文档。** 每路 6 案的旧 errno 数与直接三行 ENO L18/22/28 吻合。W04 的 −12 是夹具回调结果，经 SU 透传。其余原求值、负 int、long 形参、错误指针各按实走路径。A 的 27 个数值下标与 B 的 27 个真实边属性均唯一；旧 E211 头/正文是原格省去 condition_source 的相同投影，旧字符串保留。D 的 W03 先取得 fc，再在 FC L171 给 fs_private 写 NULL、L172 为真、L173 返 int −12、内 put 后编码，包装器经 IS_ERR/ERR_CAST 早退；W02 在 FC L65 就得到 NULL、L67 编码，在私有回调前返回。每路七个历史见证和两份补充对照均可回到原事件。 [E212 L1110–1111](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L1110-L1111) [ENO L18–28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18-L28) [E212 L1117–1170](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L1117-L1170) [D212 L504](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L504) [FC L169–174](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L169-L174)

未过的是窗口角色。五处旧角色已列，我分别核了原消费、原索引和原窗。E212 L1114/1115/1116 的 direct 为 LT L14，三个正文均另将 LT L13–16 列为 navigation，但同三行 consumption_index 对后者全部记 actual_input，source_ranges 的 roles 也只有 actual_input。L1112/1113 的 DC L108–129 为核空 dput 定义体，可作直接依据。旧五笔中的三个已具体重现矛盾。同批 A L894、B L906 的 projection.navigation 明列 IN L85–141、L143–170、BD L93–97、L292，消费索引和源窗同样只列 actual_input。下一次需对每一消费点分别核定直接证据、导航或兼用，分别从正文、索引和声明窗取回同一角色。已核真的 errno、54 格和 W03/W02 保留原时点。 [C282 L476–482](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L476-L482) [E212 L1112–1116](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L1112-L1116) [LT L13–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L13-L16) [A212 L894](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L894) [B212 L906](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L906)

**R211-03 继续开放文档。** 我逐字比 D206 L624/625 作者冻结、I206 L318/319、AD206 L403/404、D210 L184 与 D211 L193/194。两笔 I206 决定列均为“本次签闭”，各 86 字节、1 LF，短 SHA 为 8aa5b77c299b、5e783c903696；I206 原审签署位于 AD206 L468 的嵌入行，外层 X16 在 AD206 L30–36。D211 冻稿显示“本席签闭”，旧行短 SHA 为 fc1013f7ed12、c2cff3ad8f51。D210 两个中间对象保留 D206_open、I206_closed 及其原键，该层无 decision。两个 R205 仍各计历史已闭一次。 [D206 L624–625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) [AD206 L30–36](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L30-L36) [I206 L318–319](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [AD206 L468](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L468) [D210 L184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184) [D211 L193–194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L194) [D212 L495–497](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L495-L497)

144 个 I211 决定、其中有前案的 140 个 I210 决定均同本次逐 ID 行及其公开嵌入字面一致。八项早期历史字段也能核回明确 null 与缺键。但是 D212 L335 名为 D211_historical_signature，实际只指 D211 L10 的 client_model 字符串，消费索引也只有 L10。D211 的作者在 L8、原生 UUID 在 L9。D212 L336 可找到原审 I211 本人，L337 的 AD211 L88 给采纳归属，但外层原生定位在 AD211 L32–37。对一个冻结时点的型号取值无法核出签署该时点的作者。应逐层绑定真实作者及外层发表人原字段与时间，再核 140/144 项和相关原签；已核准的两处“本次签闭”单独保留。 [D212 L332–340](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L332-L340) [D211 L7–16](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L7-L16) [AD211 L32–37](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L32-L37) [AD211 L88](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L88) [I211 L356](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L447) [C282 L484–494](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L484-L494)

## 212 新开文档项及判闭条件

**R212-01 本批新增开放文档。** 合同 E2/E7 要求 find_inode_fast 的实际返回分别落在锚终止或归属命中的边上。两图的逐案事件有正确的 IN L259 或 L257 返回，但现在全部被划给其后的 E10 或 E9。例如 W01 的 E2 仅覆盖事件 20，事件 23 才从 find_inode_fast 返 NULL，落入 E10 的 21–28。W04 的 E7 覆盖 30–31，返回 I1 的事件 32 落入 E9 的 32–45。下表给出全量实取，表内的 A、B 两个行号分别为合同应属边和冻稿实载返回的边。 [C282 L445–454](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L445-L454) [IN L257–259](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L257-L259) [A212 L1658](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1658) [A212 L1666](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1666) [B212 L1689](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1689) [B212 L1761](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1761)

| 案 | find 返回事件 | 应属边及旧区间 | 实载边及旧区间 | A 事件行 / 两格 | B 事件行 / 两格 |
| --- | --- | --- | --- | --- | --- |
| W01 | 23 | E2 [20, 20] | E10 [21, 28] | 1270 / 1658,1666 | 1282 / 1689,1761 |
| W02 | 25 | E7 [23, 24] | E9 [25, 38] | 1303 / 1673,1675 | 1315 / 1735,1753 |
| W03 | 25 | E7 [23, 24] | E9 [25, 38] | 1344 / 1683,1685 | 1356 / 1736,1754 |
| W04 | 32 | E7 [30, 31] | E9 [32, 45] | 1392 / 1693,1695 | 1404 / 1737,1755 |
| W05 | 37 | E2 [34, 34] | E10 [35, 42] | 1445 / 1698,1706 | 1457 / 1693,1765 |
| W06 | 32 | E7 [30, 31] | E9 [32, 45] | 1485 / 1713,1715 | 1497 / 1739,1757 |
| W07 | 44 | E2 [41, 41] | E10 [42, 49] | 1545 / 1718,1726 | 1557 / 1695,1767 |
| W08 | 39 | E7 [37, 38] | E9 [39, 52] | 1592 / 1733,1735 | 1604 / 1741,1759 |

判闭需从两图自己的事件次序重新划 E2/E7 与 E10/E9 的分界，保留条件未求值、循环终止、ilookup 赋值与返回、外层返回的层次。分别回核 80 格、各边实次、两套 30 格样本头/原格/正文和 D 中 W04、W07、W08 的两路见证。把环中成员位置 NR/Nᵢ 与实际 inode_s * 游标 R/Iᵢ 分字段表示；例如 W01 的 E1 写 cursor_after=NR，而对应局部赋值的值为 R。技术返回值、五命中三未中均有原事件支持。 [A212 L1256–1260](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1256-L1260) [A212 L1657](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1657) [E212 L767–796](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L767-L796) [E212 L807–838](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L807-L838) [D212 L505](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L505)

**R212-02 本批新增开放文档。** C01、C02、C03 都是合同直接调用。冻结 C 组的四个 call 行为两次 find_inode_fast、一次在 direct 帧进入 I_BDEV、一次在 I_BDEV 内调 BDEV_I。前三案各有一次顶层返回，实际内部返回三次。C01/C02 从 ilookup 参数开始计，C03 却把夹具调用入口也计作 call。因此四为原稿 call 行数，同一列混合了一个入口与三个内部调用。A、B 的 C 标签与 M L179/183、T L194/198 均带这份口径。 [C282 L399–400](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L399-L400) [C282 L433–439](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L433-L439) [A212 L1607–1613](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1607-L1613) [A212 L1624–1629](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1624-L1629) [A212 L1643–1652](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1643-L1652) [B212 L1655–1664](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1655-L1664) [M212 L179–183](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md#L179-L183) [T212 L194–198](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L194-L198)

判闭时分别从三案原型及真实输入核三次夹具入口、三次源码内部调用、三个内部返回和三个顶层返回。C01/C02 的内部调用各为一次 find_inode_fast，C03 的内部调用为一次 BDEV_I。可分别保留原统计及更正列。若所有夹具入口均入表，C 组入口为 3、内部为 3；若调用列只计内部，分母为 3。按同一约定分别回到两图事件、S/W/C 表和实际消费件。 [IN L301–319](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L301-L319) [BD L42–50](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L42-L50) [B212 L1619–1664](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1619-L1664)

**R212-03 本批新增开放文档。** T212 L149 先列 i_ino、i_rdev、bd_dev，紧接着称 bdev_add “依次写这三处号码”。按这个指代，首尾次序与真实 BD L153–155 相反。真实顺序是 Aᵢ.bd_dev、Iᵢ.i_rdev、Iᵢ.i_ino，最后一写才将设备号转换为 inode 的 ulong。两图 S3/S5/S7 的事件、结果及 P2 Q4 的字节均给出正确顺序。判闭须在正文独立列出三字段的写序、各自前后值和类型，分开分配后仍为零的三字段与发布的三步，逐案对回两图三段和 Q4。 [T212 L149–154](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L149-L154) [BD L151–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L151-L157) [A212 L1028–1039](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1028-L1039) [A212 L1130–1141](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1130-L1141) [A212 L1232–1243](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1232-L1243) [B212 L1040–1051](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1040-L1051) [B212 L1142–1153](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1142-L1153) [B212 L1244–1255](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1244-L1255) [E212 L721–728](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L721-L728)

## 历史判决与逐 ID 原行

按闭项、开放文档、技术待证的次序，211 作者冻结为 77/3/61，211 具名独审后 79/4/61。212 新增唯一技术项 MyOS2:212:U212-01 后，作者冻结为 79/4/62，共 145，作者签闭 0。本席签闭两个文档项、继续开放两个、另开三个，成为 81/5/62，共 148。旧 R209 及 R210-01/02 的签闭归原席。下表用本席字面列全部 148 个限定 ID，D212 原行和 I211 原行各自指向原时点。 [D212 L316–318](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L316-L318) [D212 L342–505](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L342-L505) [I211 L196–339](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md#L287-L430)

| 限定 ID | 本席处置 | D212 作者原行 | I211 独审原行 |
| --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 342 | 196 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 343 | 197 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 344 | 198 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 345 | 199 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 346 | 200 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 347 | 201 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 348 | 202 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 349 | 203 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 350 | 204 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 351 | 205 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 352 | 206 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 353 | 207 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 354 | 208 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 355 | 209 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 356 | 210 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 357 | 211 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 358 | 212 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 359 | 213 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 360 | 214 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 361 | 215 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 362 | 216 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 363 | 217 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 364 | 218 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 365 | 219 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 366 | 220 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 367 | 221 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 368 | 222 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 369 | 223 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 370 | 224 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 371 | 225 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 372 | 226 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 373 | 227 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 374 | 228 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 375 | 229 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 376 | 230 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 377 | 231 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 378 | 232 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 379 | 233 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 380 | 234 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 381 | 235 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 382 | 236 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 383 | 237 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 384 | 238 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 385 | 239 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 386 | 240 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 387 | 241 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 388 | 242 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 389 | 243 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 390 | 244 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 391 | 245 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 392 | 246 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 393 | 247 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 394 | 248 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 395 | 249 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 396 | 250 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 397 | 251 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 398 | 252 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 399 | 253 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 400 | 254 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 401 | 255 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 402 | 256 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 403 | 257 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 404 | 258 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 405 | 259 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 406 | 260 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 407 | 261 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 408 | 262 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 409 | 263 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 410 | 264 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 411 | 265 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 412 | 266 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 413 | 267 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 414 | 268 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 415 | 269 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 416 | 270 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 417 | 271 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 418 | 272 |
| MyOS2:178:U178-01 | 维持技术待证 | 419 | 273 |
| MyOS2:178:U178-02 | 维持技术待证 | 420 | 274 |
| MyOS2:178:U178-03 | 维持技术待证 | 421 | 275 |
| MyOS2:178:U178-04 | 维持技术待证 | 422 | 276 |
| MyOS2:179:U179-01 | 维持技术待证 | 423 | 277 |
| MyOS2:179:U179-02 | 维持技术待证 | 424 | 278 |
| MyOS2:180:U180-01 | 维持技术待证 | 425 | 279 |
| MyOS2:180:U180-02 | 维持技术待证 | 426 | 280 |
| MyOS2:181:U181-01 | 维持技术待证 | 427 | 281 |
| MyOS2:181:U181-02 | 维持技术待证 | 428 | 282 |
| MyOS2:182:U182-01 | 维持技术待证 | 429 | 283 |
| MyOS2:182:U182-02 | 维持技术待证 | 430 | 284 |
| MyOS2:183:U183-01 | 维持技术待证 | 431 | 285 |
| MyOS2:183:U183-02 | 维持技术待证 | 432 | 286 |
| MyOS2:184:U184-01 | 维持技术待证 | 433 | 287 |
| MyOS2:184:U184-02 | 维持技术待证 | 434 | 288 |
| MyOS2:184:U184-03 | 维持技术待证 | 435 | 289 |
| MyOS2:185:U185-01 | 维持技术待证 | 436 | 290 |
| MyOS2:185:U185-02 | 维持技术待证 | 437 | 291 |
| MyOS2:186:U186-01 | 维持技术待证 | 438 | 292 |
| MyOS2:186:U186-02 | 维持技术待证 | 439 | 293 |
| MyOS2:186:U186-03 | 维持技术待证 | 440 | 294 |
| MyOS2:187:U187-01 | 维持技术待证 | 441 | 295 |
| MyOS2:187:U187-02 | 维持技术待证 | 442 | 296 |
| MyOS2:188:U188-01 | 维持技术待证 | 443 | 297 |
| MyOS2:188:U188-02 | 维持技术待证 | 444 | 298 |
| MyOS2:189:U189-01 | 维持技术待证 | 445 | 299 |
| MyOS2:189:U189-02 | 维持技术待证 | 446 | 300 |
| MyOS2:190:U190-01 | 维持技术待证 | 447 | 301 |
| MyOS2:190:U190-02 | 维持技术待证 | 448 | 302 |
| MyOS2:191:U191-01 | 维持技术待证 | 449 | 303 |
| MyOS2:191:U191-02 | 维持技术待证 | 450 | 304 |
| MyOS2:192:U192-01 | 维持技术待证 | 451 | 305 |
| MyOS2:192:U192-02 | 维持技术待证 | 452 | 306 |
| MyOS2:193:U193-01 | 维持技术待证 | 453 | 307 |
| MyOS2:194:U194-01 | 维持技术待证 | 454 | 308 |
| MyOS2:195:U195-01 | 维持技术待证 | 455 | 309 |
| MyOS2:196:U196-01 | 维持技术待证 | 456 | 310 |
| MyOS2:197:U197-01 | 维持技术待证 | 457 | 311 |
| MyOS2:198:U198-01 | 维持技术待证 | 458 | 312 |
| MyOS2:199:U199-01 | 维持技术待证 | 459 | 313 |
| MyOS2:200:U200-01 | 维持技术待证 | 460 | 314 |
| MyOS2:201:U201-01 | 维持技术待证 | 461 | 315 |
| MyOS2:202:U202-01 | 维持技术待证 | 462 | 316 |
| MyOS2:203:U203-01 | 维持技术待证 | 463 | 317 |
| MyOS2:204:U204-01 | 维持技术待证 | 464 | 318 |
| MyOS2:205:U205-01 | 维持技术待证 | 465 | 319 |
| MyOS2:206:U206-01 | 维持技术待证 | 466 | 320 |
| MyOS2:207:U207-01 | 维持技术待证 | 467 | 321 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 468 | 322 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 469 | 323 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 470 | 324 |
| MyOS2:208:U208-01 | 维持技术待证 | 471 | 325 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 472 | 326 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 473 | 327 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 474 | 328 |
| MyOS2:209:U209-01 | 维持技术待证 | 475 | 329 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 476 | 330 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 477 | 331 |
| MyOS2:210:U210-01 | 维持技术待证 | 478 | 332 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 479 | 333 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 480 | 334 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 本席签闭 | 481 | 335 |
| MyOS2:211:U211-01 | 维持技术待证 | 482 | 336 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 本席签闭 | 483 | 337 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 继续开放文档 | 484 | 338 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 继续开放文档 | 485 | 339 |
| MyOS2:212:U212-01 | 本批新增技术待证 | 505 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 本批新增开放文档 | 本次独审 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 本批新增开放文档 | 本次独审 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 本批新增开放文档 | 本次独审 | — |

八笔 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 的原有字段按 D212 L487–494 逐层比较。U206 至 U211 的窄见证在 D212 L498/504 及各自原图。61 个旧技术项保留本项原门。U212-01 的新见证从双图分别实取 S1 失败、S2/S3 清零入环与登记、S6/S7 及 W07/W08 的同号对照、W04 同盘异号及 C02 的 Sother。实际绑定、对象身份与顺序需 Owner 另授同构建、配置、装入及对象观察范围，取得实际回调、成员和有序字段写及各层返回后按本项判。当前静态材料支持有界推演，独立运行证据门仍开放。 [D212 L486–505](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L486-L505) [C282 L490–496](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L490-L496)

## 引文、分支与协议自检

我从固定源码定义和冻结围栏的原始字节分别重切，含 TAB 和尾 LF。212 六个正式标签均在 E，按 M/T/A/B/D/E 的分布为 0/0/0/0/0/6。作者 P6 和本席独立 P6 各为 6/6/0，即本批六条正式断言、全部六引重核、零降级。旧 210/211 各六条在原围栏另行验，不计本批标签。 [C282 L515–528](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L515-L528) [E212 L691–751](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L691-L751)

| 批次 | 窗口 | 原标签 | 定义选窗 | 字节 / LF / TAB | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- |
| 212 | Q1 | [L693](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L693) | [BD L55–58](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L55-L58) | 90 / 4 / 5 | e5bf23594499 |
| 212 | Q2 | [L703](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L703) | [IN L279–282](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L279-L282) | 77 / 4 / 6 | a8a12374dd53 |
| 212 | Q3 | [L713](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L713) | [BD L138–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L138-L141) | 106 / 4 / 4 | 084f90945e28 |
| 212 | Q4 | [L723](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L723) | [BD L153–155](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L153-L155) | 82 / 3 / 3 | 5671196eb9e7 |
| 212 | Q5 | [L732](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L732) | [IN L240–244](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L240-L244) | 145 / 5 / 11 | abd754d84cbc |
| 212 | Q6 | [L743](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L743) | [BD L248–249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L248-L249) | 28 / 2 / 2 | 51df7e294e47 |
| 211 | Q1 | [L59](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L59) | [FC L92–96](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L92-L96) | 152 / 5 / 5 | 8d52faf90b61 |
| 211 | Q2 | [L72](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L72) | [FC L145–148](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L145-L148) | 138 / 4 / 8 | 0a723de89a74 |
| 211 | Q3 | [L84](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L84) | [DEV L65–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L65-L68) | 69 / 4 / 3 | ac9b85e13c48 |
| 211 | Q4 | [L96](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L96) | [NS L39–40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L39-L40) | 89 / 2 / 4 | 085007f1a844 |
| 211 | Q5 | [L106](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L106) | [NS L180–183](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L180-L183) | 134 / 4 / 10 | e0d77851e93e |
| 211 | Q6 | [L118](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L118) | [FC L122–123](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L122-L123) | 69 / 2 / 3 | 3311a6dc23ea |
| 210 | Q1 | [L66](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L66) | [NS L151–154](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L151-L154) | 179 / 4 / 4 | fd7e93b16908 |
| 210 | Q2 | [L78](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L78) | [LIST L193–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L193-L196) | 95 / 4 / 12 | 32207ca82e6d |
| 210 | Q3 | [L90](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L90) | [NS L66–70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66-L70) | 223 / 5 / 9 | d687e171c0ae |
| 210 | Q4 | [L103](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L103) | [NI L234–237](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L234-L237) | 107 / 4 / 12 | 5d96940e3225 |
| 210 | Q5 | [L115](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L115) | [NI L210–214](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L210-L214) | 111 / 5 / 13 | 675c1eaf25b2 |
| 210 | Q6 | [L128](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L128) | [NI L397–400](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L397-L400) | 66 / 4 / 3 | 030bb9b448be |

P3 重取三个完整 ref 与自身提交、树和两份文件。origin/time@a039d9803ade、origin/master@265f8a5a04cd 的 OPT L41、PAN L79 及各自全 Blob 一致。refs/heads/master@e8e60cd19540 的 HOPT L40 和 HPAN L79 同两处均异。前两组为 kernel/fno-pie/fno-pic 与 smp_processor_id，历史组为 large/fPIE 与 raw_smp_processor_id。LIST 的声明/定义选择取决于条件宏。LC 第二行无尾 LF；物理正文和实际翻译/装入的证据分别记录。 [E212 L753–757](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L753-L757) [OPT L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [HOPT L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [PAN L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [HPAN L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) [DBG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [LIST L138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L138) [LC L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c#L1-L2)

P1 六件逐一扫公开禁串、私有绝对路径与密钥样式。P2/P3 如上。P4 适用固定的正常单线程对象。P5 按消费件重开其来源。P7 覆盖 M 的矩阵、源表与 PRO L69 原句。P8 仅六个新增文件。P9 文本分项依次核连续串、定义/标签、路径、行端点、跨件分母、外部来源、金丝雀、启动/通道、活跃符号/代码条款、补丁适用性、阶段边界、降级围栏适用性、锚点。实查发现的分母、来源及归边问题分别计入上述开放项。P10 为文档与数据件，P11/P12 按本批范围及六件实际尺寸，P13 按本席原生绑定及订阅登记。完整本地 P9=NOT_RUN。项目程序、项目脚本、编译/预处理、Graphviz、QEMU、实机、设备读写和安全测试均为 NOT_RUN。 [M212 L193–230](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md#L193-L230) [PRO L67–91](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L91)

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-212　01a28e01-7fa4-7250-822c-ebcd50017cb9　gpt-6.2-astra / max　UNATTESTED　2026-12-19T19:26:51+08:00
