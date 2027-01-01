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
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md
open_questions:
- R208-01、R208-02、R208-03 依本原件列出的独立复核条件分别办理。
- MyOS2:208:U208-01 待 Owner 单独授权、同构建同实例及调用前后有序证据。
- 其余 57 项技术待证各依原 ID 的授权与重开条件。
followup_id: CORE-KERNEL-TMPFS-INODE-CREATION-208
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28cf3-e7d7-7a93-a9b3-5de613fba468
    canonical: MYOS2-LEAD-002-CODEX-EXEC-68
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28d11-c3a2-72a3-8ba8-3ef88130a94c
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-208
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28d25-b1e7-7711-a6cd-bf2a3e1a717f
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-209
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-68
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-208
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-209
published_by: MYOS2-A-X16
reviewed_exec_short12: 00c3e397cfe8
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 25fe0e8a833b
designed_contract_sha256_short12: 1e7fba543abe
D00:
- R208-01
- R208-02
- R208-03
closed_items:
- R207-01
- R207-02
- R207-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第208批独立技术裁定与主线采纳

第 208 批固定模型的 19 案复得显式写 112 笔，其中 100 笔值变、12 笔等值。13 次范围写另有 65 个具名效果。每图 48 格、21 次穿越。三项 R207 签闭。P7 原文止于空行，两图的 F03 历史引据缺本件局部摘要，终点动作的来源栏混列不同入口。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION，审后 72/3/58。

采纳 REVIEW-208 对执行提交 00c3e397cfe8 的具名独立裁定。技术为 PASS_BOUNDED_SOURCE_MODEL，正式为 RETURN_DOCUMENTATION。N/W/S 的显式写、值变、等值写各为 36/30/6、38/35/3、38/35/3。200 个终槽中 142 个写过、139 个净变。每图全量 48/21/27/21，样本 24/9/15/9。作者及独审 P6 均为 6/6/0。R207-01、R207-02、R207-03 分别依两张完整类型表、六处未知前值的条件算式和协议 P3 至 P5 原文核闭。新开 R208-01、R208-02、R208-03，依次补 P7 规则原句的固定出处、F03 在 A/B 内外层历史行的本件摘要、各目录入口实际返回行与图节点导航的区分。208 作者冻结 69/3/58，审后 72/3/58。58 项技术待证各依原门。完整本地 P9 与项目运行为 NOT_RUN。

MYOS2-LEAD-002-CODEX-EXEC-68 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7862616018)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-208 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-209 提交[后继合同](../279-kernel-dcache-directory-cursor-contract.md)。

以下为独审原件，SHA-256 短12 为 `25fe0e8a833b`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TMPFS-INODE-CREATION-208
batch: 208
record_type: independent_technical_review
evidence_class: 阶段 2 固定源码、普通值独立复算、发表对象和保存的 API 原字节
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-208
reviewer_task_id: 01a28d11-c3a2-72a3-8ba8-3ef88130a94c
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T15:12:23+08:00'
phase: 2
status: final
read_channel: mixed
read_channel_detail: 本人原生分段实读、固定 Git、保存的两轮 API 原件和本机署名原笔
base_snapshot: time @ a039d9803ade
source_pin_short12: a039d9803ade
released_lead_short12: f29e226b2445
reviewed_exec_short12: 00c3e397cfe8
exec_parent_short12: b95a7b943914
execution_source: MyOS2 工作令与 Owner 在 X16 原处的本窗直接决定
owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
coordinator: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
publication_assignment: MYOS2-A-X16
contract_designed_by: MYOS2-LEAD-002-CODEX-DESIGN-208
designer_task_id: 01a28ce1-f7b7-7010-bc1c-9f334a0cf41b
result_authored_by: MYOS2-LEAD-002-CODEX-EXEC-68
author_task_id: 01a28cf3-e7d7-7a93-a9b3-5de613fba468
bounded_technical: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01
- CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02
- CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03
closed_by_review:
- CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01
- CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02
- CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03
author_freeze_disposition:
- 69
- 3
- 58
independent_disposition:
- 72
- 3
- 58
full_local_P9: NOT_RUN
runtime: NOT_RUN
recheck_p6: 6/6/0
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md
open_questions:
- R208-01、R208-02、R208-03 依本原件列出的独立复核条件分别办理。
- MyOS2:208:U208-01 待 Owner 单独授权、同构建同实例及调用前后有序证据。
- 其余 57 项技术待证各依原 ID 的授权与重开条件。
---

# 第 208 批 tmpfs 创建与失败配额独立裁定

固定源码和合同夹具的技术裁定为 **PASS_BOUNDED_SOURCE_MODEL**。全部 19 个入口的对象写、条件、返回和 200 个终态槽复算相符。正式文档裁定为 **RETURN_DOCUMENTATION**。本席逐项签闭三项 R207，另开三项 R208。作者冻结账为 69/3/58，独审后为 72 项已闭文档、3 项开放文档、58 项技术待证。

## 实收原件与签署边界

Owner 在 X16 原处授权 206–210 本窗，X16 在 EXEC-68 发表后回读及停笔次序下单独绑定本席。28 项规定原文分 13 段由本人逐段接收、下一次确认。末段完整到清单第 28 项 L572。客户端可见 gpt-6.2-astra / max。本人依据工作令、Owner 现行决定、正式 278 号合同及同一发表提交中的 207 独审和检查点作本裁定。[C278 L383](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L383) [K207 L79–99](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md#L79-L99)

| 实发原件 | 提交 | Git Blob | SHA-256 短 12 | 字节 | LF |
|---|---|---|---|---|---|
| C278 | f29e226b2445 | 8d11722107db | 3713126bfad7 | 60743 | 496 |
| AD207 | f29e226b2445 | 3056d3feb7d0 | cee02cbdfbc7 | 38266 | 408 |
| K207 | f29e226b2445 | a3b1fa9e4e8a | f248101d1260 | 9762 | 159 |
| M · MANIFEST.md | 00c3e397cfe8 | 276d32c6a0a0 | 5409629c2de1 | 46218 | 1857 |
| T · kernel-tmpfs-inode-creation.md | 00c3e397cfe8 | 59772867f4a9 | 120760ae40b6 | 57200 | 1777 |
| A · facts-and-boundaries.yaml | 00c3e397cfe8 | 0abf34b47c96 | 6513b98f1524 | 179735 | 2582 |
| B · kernel-tmpfs-inode-creation-paths.dot | 00c3e397cfe8 | b9d46144fda6 | 6faa20235813 | 190837 | 2592 |
| D · deferred-findings.yaml | 00c3e397cfe8 | b57b7087955b | dda1739f0f24 | 364172 | 5850 |
| E · evidence.md | 00c3e397cfe8 | 6eb6fa34c5a4 | 9f46ec65d048 | 118006 | 4334 |

实际发表的 278、207 裁定及检查点，同步复核了 207 执行六件、277 及同轮 206 裁定和检查点。上述三组共 12 件，各从活动 Contents、固定 Contents、API Blob 解码并对固定 Git。I207 的实收和作者交回原笔同为 33,564 字节、322 LF、SHA-256 短 12 为 643094b06afe。在 AD207 中唯一逐字嵌入 L87–408，每行向外偏 86。207 的本地采纳记录在流程推进后整件为 7cfc60fecd0b，设计时记录为 477494dafb96。当前实际使用的 mainline_verdict 段为 L303–323、c2036962c7f4。[AD207 L77–87](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L77-L87) [C278 L467–469](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L467-L469)

作者首次 G00 在 14:19:38，当时 488 个正标记、796 个负探针，PR17 issue-comments 末个非空页为 17 条。X16 执行 G04 在 14:49:16，作者 G04 在 14:50:07，作者于 14:50:42.869763 签署停笔。独立重开两次回读的原始页与对象。提交单父 b95a7b943914，只增合同六路径，旧树 2,572 个非树项各自的类型、模式及对象均相同，新树 2,578 项。候选六件、发表 Git、两轮活动/固定 Contents 与 API Blob 均为相同的 956,168 字节。停笔所指作者 G04 文件短摘要 1544bec034e0。冻结成品记作待发表后回读，停笔原件记实际 G04 通过。

两轮 G04 的 PR16 分页分别为 issue 45/0、review 1/0、inline 0，PR17 为 issue 100/100/100/100/18/0、review 30/0、inline 0。逐个旧讨论对象仍在原顺序。两 PR 为 open。489 个正标记各唯一命中，795 个负标记均未命中。作者交付在 PR17 的同一原回复，X16 负责发表。[PR17 本批原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7862616018)

## 固定源码上的对象写与返回

我从 C278 L393 的种子及 L401–435 的输入表建立具名对象，逐事件更新标量、记录等值写和最后写者。S 组跨步共享对象。之后从 A 的 YAML 与 B 的 DOT 头分别取出实参、前后态、范围投影、事件、返回及各步终槽对照，再对 T 的 19 行及其实际引用的两份案记录复开。固定源的 SH L127 用当前 sb 取得私有对象，L129 由夹具供应 NULL 或有效的嵌入 inode。非空时 L131 写模式、L132 写块数，SHMEM_I 由 vfs_inode 回到容器。L134 一次清零半开区间 [info, &info->vfs_inode)，长度为源程序的 char 指针差。五个有名槽的中间值全为零，随后 seals=1，flags=输入与 0x00200000 按位与。初值 7、0x40、3、4、5 的五个范围效果均改变。[C278 L391–395](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L391-L395) [SH L122–136](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L122-L136) [INFO L18–31](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/shmem_fs.h#L18-L31) [INFO L52–55](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/shmem_fs.h#L52-L55) [OFF L9–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stddef.h#L9-L13)

KIND 用八进制 0170000 掩码。普通文件取 shmem_inode_operations / shmem_file_operations。目录取 shmem_dir_inode_operations / simple_dir_operations，子大小为 2×20。其余给定类型先选 shmem_special_inode_operations，IN L380 做第二次模式写。字符、块分别在 IN L382–383、385–386 选 def_chr_fops、def_blk_fops 并写给定 dev_t。套接字命中 L390–391 的空语句，保留种子 F0 与 0x55。七张表逐一核固定声明、活动初始化器及其地址使用点。DIR 方法以 FS L1918、1922、1924 的三个 int 成员为入口。MODE 条件及内核选项文本从固定定义读取。[MODE L7–26](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L7-L26) [SH L138–156](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L138-L156) [IN L378–395](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L378-L395) [SH L369–404](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L369-L404) [FS L1918–1924](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1918-L1924) [LIB L266–273](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L266-L273) [CHR L95–98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L95-L98) [BLK L268–271](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/fops.c#L268-L271)

create/mkdir 的实参只有父、目录项和 mode，二者传给 mknod 时按位并入类型并令 dev=0。mknod 直传 mode 和 dev，SH L187 总用 VM_NORESERVE。成功时先记局部 error=0，再在 SH L190 写父 i_size，DC L332 对同一子 inode 正常分类，L333 传目录项、子对象及 add_flags，DC L292 写 d_inode。在该投影内 dget 原样返回同一目录项指针，调用者将它丢弃。失败时 SH L155 调 shmem_free_inode，L116 重新从当次 sb 取私有对象，只有 max_inodes 非零才在 L118 加一。构造器返回 NULL，目录方法返回 int -28。L195 的无条件返回先于 out_iput。覆盖的对象写中没有成功扣减配额、时间戳写或 dget 增引用。[SH L114–120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L114-L120) [SH L181–211](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L181-L211) [DC L287–297](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L287-L297) [DC L330–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L334) [DC L351–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L351-L360) [DCH L281–286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286)

| 案 | 入口及父 | 构造 mode | dev / flags | 子 | 外部返回 | 显写/变/等 | 具名范围效果 | 父 size | 当次 free |
|---|---|---|---|---|---|---|---|---|---|
| N01 | direct / N01.P | 0100640 | 0x31/0x200020 | N1 | inode_s * N1 | 6/5/1 | 5 | 60→60 | 5→5 |
| N02 | direct / N02.P | 0040750 | 0x32/0x20 | N2 | inode_s * N2 | 7/6/1 | 5 | 60→60 | 5→5 |
| N03 | direct / N03.P | 0020600 | 0x511/0x0 | N3 | inode_s * N3 | 8/6/2 | 5 | 60→60 | 5→5 |
| N04 | direct / N04.P | 0060640 | 0x822/0x200000 | N4 | inode_s * N4 | 8/7/1 | 5 | 60→60 | 5→5 |
| N05 | direct / N05.P | 0140770 | 0x34/0x200040 | N5 | inode_s * N5 | 6/5/1 | 5 | 60→60 | 5→5 |
| N06 | direct / N06.P | 0100640 | 0x0/0x200000 | NULL | inode_s * NULL | 1/1/0 | 0 | 60→60 | 5→6 |
| N07 | direct / N07.P | 0100640 | 0x0/0x200000 | NULL | inode_s * NULL | 0/0/0 | 0 | 60→60 | 7→7 |
| W01 | create / W01.P | 0100640 | 0x0/0x200000 | C1 | int 0 | 8/7/1 | 5 | 60→80 | 5→5 |
| W02 | mkdir / W02.P | 0040750 | 0x0/0x200000 | C2 | int 0 | 9/9/0 | 5 | 60→80 | 5→5 |
| W03 | mknod / W03.P | 0020600 | 0x511/0x200000 | C3 | int 0 | 10/9/1 | 5 | 60→80 | 5→5 |
| W04 | mknod / W04.P | 0060640 | 0x822/0x200000 | C4 | int 0 | 10/9/1 | 5 | 60→80 | 5→5 |
| W05 | create / W05.P | 0100640 | 0x0/0x200000 | NULL | int -28 | 1/1/0 | 0 | 60→60 | 5→6 |
| W06 | mkdir / W06.P | 0040750 | 0x0/0x200000 | NULL | int -28 | 0/0/0 | 0 | 60→60 | 7→7 |
| S1 | mkdir / P | 0040750 | 0x0/0x200000 | H | int 0 | 9/9/0 | 5 | 60→80 | 5→5 |
| S2 | create / H | 0100640 | 0x0/0x200000 | J | int 0 | 8/7/1 | 5 | 40→60 | 5→5 |
| S3 | mknod / P | 0060640 | 0x822/0x200000 | K | int 0 | 10/9/1 | 5 | 80→100 | 5→5 |
| S4 | mknod / H | 0020600 | 0x511/0x200000 | NULL | int -28 | 1/1/0 | 0 | 60→60 | 5→6 |
| S5 | mkdir / Q | 0040750 | 0x0/0x200000 | NULL | int -28 | 0/0/0 | 0 | 80→80 | 7→7 |
| S6 | mknod / Q | 0020600 | 0x512/0x200000 | L | int 0 | 10/9/1 | 5 | 80→100 | 7→7 |

子初值统一为 mode=0100640、blocks=9、size=321、op=O0、fop=F0、rdev=0x55。i_mode 属 umode_t，i_blocks 属 blkcnt_t，i_size 属 loff_t。表地址分别为 const inode_ops_s * 与 const file_ops_s *，i_rdev 属 dev_t。构造返回 inode_s *，两种特殊/释放助手与 d_instantiate 为 void，dget 为 dentry_s *。A/B 都保留私有前缀后续覆盖前的状态。失败行的子字段不适用。[T L1693–1715](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md#L1693-L1715) [FS L549–553](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L549-L553) [FS L581–590](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L581-L590) [FCTL L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/fcntl.h#L41) [VM L105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/vm_map/vm_map_const.h#L105) [ERR L34](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L34)

| 步 | P / H / Q 大小 | d1 至 d6 写后 | A max/free | B max/free |
|---|---|---|---|---|
| S1 | 60→80 / —→40 / 80→80 | H / NULL / NULL / NULL / NULL / NULL | 16/5→5 | 0/7→7 |
| S2 | 80→80 / 40→60 / 80→80 | H / J / NULL / NULL / NULL / NULL | 16/5→5 | 0/7→7 |
| S3 | 80→100 / 60→60 / 80→80 | H / J / K / NULL / NULL / NULL | 16/5→5 | 0/7→7 |
| S4 | 100→100 / 60→60 / 80→80 | H / J / K / NULL / NULL / NULL | 16/5→6 | 0/7→7 |
| S5 | 100→100 / 60→60 / 80→80 | H / J / K / NULL / NULL / NULL | 16/6→6 | 0/7→7 |
| S6 | 100→100 / 60→60 / 80→100 | H / J / K / NULL / NULL / L | 16/6→6 | 0/7→7 |

H 在 S1 前尚不存在，创建后同一 H 在 S2、S4 作父。P、H、Q 按父身份接受 2、1、1 次发布，分别由 60→100、40→60、80→100 反推。S4 是 A 唯一有配额门命中的失败，S5 的 B.max=0，两块 free 的净增为 1、0。S6 在 B 上成功，L.i_rdev=0x512。S 六步的终态只计一次 H.i_size。[T L1717–1728](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md#L1717-L1728) [C278 L424–437](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L424-L437)

| 组 | 案步 | 显写/变/等 | 范围调用/效果/变/等 | 终槽/写过/净变/写等/未写 | 模式再写/子大小/父大小/d_inode/free |
|---|---|---|---|---|---|
| N | 7 | 36/30/6 | 5/25/25/0 | 76/48/47/1/28 | 3/1/0/0/1 |
| W | 6 | 38/35/3 | 4/20/20/0 | 68/48/47/1/20 | 2/1/4/4/1 |
| S | 6 | 38/35/3 | 4/20/20/0 | 56/46/45/1/10 | 2/1/4/4/1 |
| all | 19 | 112/100/12 | 13/65/65/0 | 200/142/139/3/58 | 7/3/8/8/3 |

每次显式赋值的前值取当时状态。三处“写过而终态等于种子”与 12 笔即时等值写使用不同分母。事件、五个范围投影与终态已分别核 N、W 的独立对象及 S 的唯一对象。六件正文与汇总对得上这些数。[T L1730–1739](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md#L1730-L1739)

## 两张图与六个物理样本案

我从 new_inode 结果、max_inodes 和控制流另建节点序列，再从原文件独立解析 A 的 nodes/edges/coordinates，以及 B 图本体的八个节点定义、八条有向边和每条边的六个 W 属性。读取 B 的 JSON 转义后对照源端、目标端、条件操作数、是否求值、分支、动作对象、实到终点与 typed return。空格分别按源没到及源已到但走另一支计。B 头部的案记录另作调用来源校对。[C278 L443–447](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L443-L447) [A L2506–2582](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/facts-and-boundaries.yaml#L2506-L2582) [B L2528–2592](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation-paths.dot#L2528-L2592)

| 案 | 节点序列 | 终点返回 | 格/正/零/穿越 |
|---|---|---|---|
| W01 | N → I → S → B → OK | int 0 | 8/4/4/4 |
| W02 | N → I → S → B → OK | int 0 | 8/4/4/4 |
| W03 | N → I → S → B → OK | int 0 | 8/4/4/4 |
| W04 | N → I → S → B → OK | int 0 | 8/4/4/4 |
| W05 | N → QG → U → ERR | int -28 | 8/3/5/3 |
| W06 | N → QG → ERR | int -28 | 8/2/6/2 |

E1 至 E8 依次为 N→I、N→QG、I→S、S→B、B→OK、QG→U、QG→ERR、U→ERR。每图共 48/21/27/21。W02、W05、W06 每图共 24/9/15/9，48 个物理样本均从原 A 行和原 B 边属性复读，与 E 保存值相同。节点、边、坐标、选择器、路径、终点和汇总的成品内区间及摘要均实核。节点共有的源导航与逐案终点动作原行之间的问题列 R208-03。[E L4208–4270](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md#L4208-L4270)

## 固定来源、原窗与项目协议

对六件分别从消费处回查 source_versions，切含原行尾的闭区间。在声明的每个区间上核总字节、LF 与短摘要。D 所保留的 U207 双路见证用其原文件版本和 SHA 区分同名 A。另核新成品正文的 GitHub 固定路径/端点及同目录相对行链，当前标签链接均可到 E 的对应锚点。下表的“含重复”同时计已嵌入字段，文件原件摘要和对应区间的解释范围在下文分别裁定。

| 件 | 来源版本数 | 顶层区间 | 来源区间含重复 | 成品区间含重复 | 固定原行链接 | 同目录行链接 | P1 | P2 标签 |
|---|---|---|---|---|---|---|---|---|
| M | 24 | 82 | 135 | 35 | 13 | 0 | 0 | 0 |
| T | 39 | 119 | 119 | 4 | 62 | 42 | 0 | 0 |
| A | 28 | 94 | 97 | 0 | 0 | 0 | 0 | 0 |
| B | 28 | 94 | 97 | 0 | 0 | 0 | 0 | 0 |
| D | 17 | 542 | 1085 | 20 | 0 | 0 | 0 | 0 |
| E | 34 | 135 | 210 | 87 | 44 | 58 | 0 | 6 |

对每一窗独立核固定文件、符号定义体、逐字内容及原 LF/TAB。IN 共 395 个物理行、394 个 LF，末行是定义尾。208 的六个原标签只在 E，独审 P6 为 6/6/0，作者冻结为 6/6/0。207 的六个旧窗口另切，旧原件仍为 6/6/0。下表不重复放置标签。[E L4100–4181](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md#L4100-L4181) [E207 L1284–1360](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md#L1284-L1360)

| 批次 | 符号 | 固定源码行 | 窗口 SHA-256 短 12 | 字节/LF/TAB | 文件 Blob |
|---|---|---|---|---|---|
| 208 | shmem_get_inode | 133–136 | 1073a225024e | 141/4/8 | 20c907c2f8d7 |
| 208 | init_special_inode | 380–383 | dd32c0b3f0f3 | 101/4/6 | a8dd59c50412 |
| 208 | shmem_free_inode | 116–119 | 7e82b340d681 | 96/4/5 | 20c907c2f8d7 |
| 208 | shmem_mknod | 189–193 | 71fea1995a1d | 193/5/10 | 20c907c2f8d7 |
| 208 | shmem_mkdir | 203–205 | 019c45097be1 | 81/3/3 | 20c907c2f8d7 |
| 208 | shmem_create | 210–210 | cfb9269a4f71 | 53/1/1 | 20c907c2f8d7 |
| 207 | init_pseudo | 94–98 | 8a2db1613a38 | 132/5/10 | 42abf318e5f1 |
| 207 | bd_init_fs_context | 85–89 | 8dca963d34af | 141/5/6 | 8f675b9d5573 |
| 207 | pseudo_fs_fill_super | 45–49 | dd14f76f78cf | 177/5/5 | 42abf318e5f1 |
| 207 | shmem_fill_super | 291–294 | c82d596d4cb7 | 118/4/4 | 20c907c2f8d7 |
| 207 | simple_statfs | 30–33 | 4e918b99bfd0 | 104/4/4 | 42abf318e5f1 |
| 207 | shmem_statfs | 167–171 | 13de5ad1c276 | 143/5/8 | 20c907c2f8d7 |

| 完整 ref | 提交 / 树 | options 行及 Blob / 行摘要 | panic L79 Blob / 行摘要 | 两条 time 原行命中 |
|---|---|---|---|---|
| refs/remotes/origin/time | a039d9803ade / fa8d26ffa2cf | L41 6019436417ad / cbbe2a0a6613 | 2e9d5b195559 / fbc05cdd7f27 | 2/2 |
| refs/remotes/origin/master | 265f8a5a04cd / 6573fbc8756d | L41 6019436417ad / cbbe2a0a6613 | 2e9d5b195559 / fbc05cdd7f27 | 2/2 |
| refs/heads/master | e8e60cd19540 / 80e16693f6cf | L40 69f129d529fe / c507a180ec1d | a66882bf491d / 274d8814828a | 0/2 |

历史 master 的 L40 为 large/fPIE，panic 取 raw_smp_processor_id()。time 与实时 direct master 的 L41 为 kernel/fno-pie/fno-pic，panic 取 smp_processor_id()，这两处实际同 Blob，提交与树身份各自可核。P9 的 13 条机械对应另核。P1、路径和行界、六窗计数、规定首句及通道、活动符号、阶段用语和限定交付均有静态记录。补丁与降级拆分条件不适用，外部技术引文及内部检索句柄均为零。MANIFEST 对协议 P1–P13 的原条款索引有 R208-01。完整本地 P9 与项目运行均为 NOT_RUN。[PRO L77–91](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L91) [CV L6](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/conventions.md#L6) [TC1 L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [TC2 L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79)

## 三项 R207 的独立签闭

**R207-01 签闭。** 由 FS L2312–2342 的活动成员及 BD L99–104、SH L431–437 两个实体初始化器重列下表。两个 read_super 都是适合该成员类型的空函数指针。FS L2313 的单行摘要 cbe156cd21f3，61 字节、1 LF。BD 和 SH 两初始化器各有四个显式成员、四个静态聚合缺省成员。旧表在 A207 L2164–2208、B207 L2167–2211，主件、A/B、证据的实际新用处均已打开。bdev_sops 的 statfs 仍在 BD L77 注释内，F03 读其资格时终点 NO_CALLBACK，报告返回不适用。[FS L2312–2342](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2312-L2342) [BD L99–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L99-L104) [SH L431–437](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L431-L437) [BD L76–82](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L82) [T L1754–1767](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md#L1754-L1767) [A L1881–2017](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/facts-and-boundaries.yaml#L1881-L2017) [B L1881–2017](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation-paths.dot#L1881-L2017) [E L4296–4298](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md#L4296-L4298)

| 成员 | FS 行 | 声明类型 | bd_type | shmem_fs_type |
|---|---|---|---|---|
| read_super | 2313 | super_block_s *(*)(GPT_PE_s *, void *) | NULL（缺省） | NULL（缺省） |
| name | 2316 | const char * | bdev（显式 L100） | tmpfs（显式 L433） |
| fs_flags | 2317 | int | 0（缺省） | 8（显式 L436） |
| init_fs_context | 2325 | int (*)(fs_ctxt_s *) | &bd_init_fs_context（显式 L101） | &shmem_init_fs_context（显式 L434） |
| mount | 2326 | dentry_s *(*)(fs_type_s *, int, const char *, void *) | NULL（缺省） | NULL（缺省） |
| kill_sb | 2327 | void (*)(super_block_s *) | &kill_anon_super（显式 L102） | &kill_litter_super（显式 L435） |
| next | 2328 | fs_type_s * | NULL（缺省） | NULL（缺省） |
| fs_supers | 2331 | List_hdr_s | self/self/0（显式 L103） | NULL/NULL/0（缺省） |

self 表示 &bd_type.fs_supers.anchor。fs_supers 三列为 anchor.next、anchor.prev、count。SH L432 的 owner 初始化与类型中的 parameters、owner 和锁键是注释。A/B 对 F03 的历史引据独立成 R208-02，两个初始化器和 I207 L77 的八成员判闭门已经满足。[AD207 L161–163](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L161-L163) [LH L8–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16) [LM L5–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L5-L12)

**R207-02 签闭。** 六处逐一从原 F01/F02/F03 的 direct_assignments 取回。A207 L2377–2379 与 B207 L2344–2346 对应数组下标 9、9、11。原 before 是“题设有效 inode 的原 mode”，after=16768，changed=true。修正的同一 LIB L60 写点每案写 umode_t 一次，S_IFDIR | S_IRUSR | S_IWUSR 得 040600。旧 mode=040600 时等值，旧 mode=0 时值变。在 277 的输入边界真实前值未知。对旧六件逐一执行其原检索式，并在实际使用点复查。模式/F03 命中行数按 M/T/A/B/D/E 为 0/4/7/6/1/1，原 before 字面出现次数为 0/0/3/3/0/0。[LIB L60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L60) [C277 L434–448](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434-L448) [A207 L2377–2379](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2377-L2379) [B207 L2344–2346](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2344-L2346) [T L1769–1771](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation.md#L1769-L1771) [E L4300–4324](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md#L4300-L4324)

旧 A/B 分别重计 F 组 14、14、16、13、9、3、12 笔直接赋值，合计 81。F02 的 pctx.ops 与 pctx.dops 各有一笔夹具写，共两笔。15 次报告另取每次目标 16 槽，C 的写/变/等/保留为 27/24/3/69，P01 为 17/10/7/47，P02 为 22/13/9/58。总计 240 个目标槽，66/47/19/174，另有非目标缓冲区 144 个保留槽。三组未知原模式带来的条件化只作用于对应的值变断言。[AD207 L165–167](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L165-L167)

**R207-03 签闭。** 从 PRO L34–42、44–46、48–53、82 各自重切。P3 的先连接器、后 raw、目录浏览、通道和分支自检，与 207 当时申报的 mixed 及三组金丝雀分别比对。P4 要求先读 options_flags.cmake，按原协议保存适用的原文证据，将否定限于所读快照。旧六件按留存检索式逐件命中 0/1/1/0/19/0 行。逐处复核源码表的条件性缺省值、给定路径未达、同一活动构建三种边界。工作令第 28 条所指 CMake 选项文本用作普通定位。P5 核外部结论 URL/DOI 与来源条件，旧成果使用外部技术结论数为零。M207 L849 写的是 P9/4 行端点核查，保持单列。E207 L1284–1360 六窗逐字复开，不增加本轮标签数。[PRO L34–53](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L53) [PRO L82](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L82) [M207 L846–851](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L846-L851) [TC1 L57–70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L57-L70) [AD207 L169–171](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L169-L171) [E L4326–4334](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md#L4326-L4334)

## 第 208 批开放文档原笔

**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01　P7 的使用点漏掉规则正文。** M 的 source_ranges、P1_to_P13.P7.original 与正文索引实际给 PRO L66–68。该片段为一个标题和两行空行，36 字节、3 LF、4afb877c4b54。读不到输入、找不到证据或出处时记录 open_questions 或停报，以及伪造会使整份作废的规则在 L69，144 字节、1 LF、c7c06dcaf4b5。M 其余 PRO 区间也没有覆盖 L69。规则含义可从固定原件核出，现有使用点缺了它。[M L641–649](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/MANIFEST.md#L641-L649) [M L1218–1220](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/MANIFEST.md#L1218-L1220) [M L1830](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/MANIFEST.md#L1830) [PRO L66–69](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L66-L69) [C278 L473–475](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L473-L475)

判闭须在后继件据原 208 三处逐项回指，把实际条文及本批用处列明，分别给含原 LF 的窄段、短摘要和跳转。可取 PRO L67–69，179 字节、3 LF、8bb8b1d7e473。后继独审须从固定协议复切正文、核成品三处指向同一条文，再判该项。

**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02　两份图件的 F03 历史行缺本件局部摘要。** A、B 的 qualification_source 在物理 L1879–1880 均实际指向 I207:128、AD207:214。已逐字核，这正是 F03 的 bd_init_fs_context、bdev_sops 和 NO_CALLBACK 原段。两件有 I207/AD207 的整件版本，但其 I207 范围只含 L71–85、314–316，AD207 只含 L77–83、161–171、400–402。于是两件均缺这两个实际引用坐标的本件局部字节记录。I207 L128 与外层 L214 含原 LF 同为 1,011 字节、1 LF、fdf1529a3983。T 的另处已载 I207 L128–130。[A L1875–1881](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/facts-and-boundaries.yaml#L1875-L1881) [B L1875–1881](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation-paths.dot#L1875-L1881) [AD207 L214](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L214) [C278 L467–469](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L467-L469)

判闭须对 A、B 分别从原指针回查，保留内层原笔与外层发表的版本关系和 +86 偏移，补两坐标的用途、物理行、原始局部字节/LF/短摘要。后继独审须分别复读两件和两层原文，对四个使用位置给出结果。R207-01 已恢复的两张八成员表和 F03 的资格终点保留各自原签。

**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03　图的终点动作来源合写了不同入口。** A 与 DOT 本体各有六个到达终点的坐标。四个成功格都在 action_source 填 SH:195,204-205,210，两个失败格都填 SH:154-156,185,195,204-205,210。例如 W03/E5 的实际入口是 mknod，目录方法在 SH L195 返回，L204–205 是 mkdir 调用及返回，L210 是 create 的返回。W01/E5、W02/E5 两格的实际外层分别是 L210、L205。失败的 W05/E8、W06/E7 也各自只有一个外层入口。这个栏可作节点共用导航，但无法单凭该格区分当案实际返回行。单案 returns.directory_method 与 call_order 已能复其实际返回，图中六个 int 返回、零格理由及穿越数均已签实。[A L2525–2572](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/facts-and-boundaries.yaml#L2525-L2572) [B L2564–2591](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation-paths.dot#L2564-L2591) [E L4213–4237](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md#L4213-L4237) [SH L181–211](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L181-L211) [C278 L443–447](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L443-L447)

判闭须在后继件分别列两图 W01–W06 实到终点的动作来源，显式区分节点共有导航与案内动作。W01/W05 为 mknod L195 后由 create L210 返回，W02/W06 为 mknod L195 后由 mkdir L204–205 传回，W03/W04 在 mknod L195 结束。失败格另有 SH L156 的 NULL 返回及 L185 的错误值来源。后继独审须对 A 与 DOT 实体各六个终点格及 E 中对应抽样位置，复核实到返回顺序、类型和固定行，并从两图各自重计 48/21/27/21 与样本 24/9/15/9。

## 逐时点与逐 ID 签署

| 时点 | 作者 已闭/开放/待证 | 后审 已闭/开放/待证 |
|---|---|---|
| 204 | 61/5/54 | 66/1/54 |
| 205 | 66/1/55 | 67/2/55 |
| 206 | 67/2/56 | 69/0/56 |
| 207 | 69/0/57 | 69/3/57 |
| 208 | 69/3/58 | 72/3/58 |

D207 既有 69 条已闭与 56 条既有技术项，加 U207-01 共 126 个作者原 ID。I207 为每条原 ID 独立后决，并增开三个文档项，共 129 个。D208 增 U208-01，作者冻结共 130 个。本席从 D208 L5712–5841 对每个 ID 取原字段路径、类键及重开门，逐个同 I207 原行/AD207 发表外层配对，重开对应早期原件。八条旧 R205-02 历史订正从 D208 L5843–5850、D207 L880–887、各 D206 指针和 D204/D205 原字段复核。包括空值、缺键及旧签名的精确状态。D206 的 R205-01/-02 为开放，后由 I206 L318–319、AD206 L403–404 签闭。[D L5711–5850](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml#L5711-L5850) [D207 L880–887](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml#L880-L887) [AD206 L403–404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404)

八条纠正的对象为 R173-01、R174-01、R175-01/-02、R176-01/-02、R179-01/-02。D204、D205 的对应 frozen status、原 signer 字面 null 以及可能缺的键均按实际字段取出。原笔的 author_task_id、reviewer_task_id、reviewed_at 按有/无字段区分，另核每个独审签名行与发表外层。各项授权、证据、重开门沿下表每行的 D208 原字段及其冻结指针保留。

U207-01 的 F03、C03、C06、P01.2 四个见证按其 207 A/B 版本复开，U206-01 的 P02.2/.5/.6/.8/.9、C02、C03 七个及原权限门仍在。U205-01 及其余 54 项各依原门。U208-01 的 N05、W02、S4、S5 各从 A 的真实案段及 DOT 的对应案段重新解析。实机结论须有 Owner 单独授权、同构建/装入与源码归属、同一父/sb/s_fs_info/子嵌入对象/目录项、实际方法及分配分支、按序前后值及真实返回。若取字节或填充，再需同构建布局与生命周期证据。静态范围的通过不解除这些门。[C278 L461–465](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L461-L465) [D L5837–5841](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml#L5837-L5841)

| 限定 ID | 本席决定 | D208 行 | D207 原行起 | I207 / AD207 行 |
|---|---|---|---|---|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 5712 | 754 | 188 / 274 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 5713 | 755 | 189 / 275 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 5714 | 756 | 190 / 276 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 5715 | 757 | 191 / 277 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 5716 | 758 | 192 / 278 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 5717 | 759 | 193 / 279 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 5718 | 760 | 194 / 280 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 5719 | 761 | 195 / 281 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 5720 | 762 | 196 / 282 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 5721 | 763 | 197 / 283 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 5722 | 764 | 198 / 284 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 5723 | 765 | 199 / 285 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 5724 | 766 | 200 / 286 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 5725 | 767 | 201 / 287 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 5726 | 768 | 202 / 288 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 5727 | 769 | 203 / 289 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 5728 | 770 | 204 / 290 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 5729 | 771 | 205 / 291 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 5730 | 772 | 206 / 292 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 5731 | 773 | 207 / 293 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 5732 | 774 | 208 / 294 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 5733 | 775 | 209 / 295 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 5734 | 776 | 210 / 296 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 5735 | 777 | 211 / 297 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 5736 | 778 | 212 / 298 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 5737 | 779 | 213 / 299 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 5738 | 780 | 214 / 300 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 5739 | 781 | 215 / 301 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 5740 | 782 | 216 / 302 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 5741 | 783 | 217 / 303 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 5742 | 784 | 218 / 304 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 5743 | 785 | 219 / 305 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 5744 | 786 | 220 / 306 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 5745 | 787 | 221 / 307 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 5746 | 788 | 222 / 308 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 5747 | 789 | 223 / 309 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 5748 | 790 | 224 / 310 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 5749 | 791 | 225 / 311 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 5750 | 792 | 226 / 312 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 5751 | 793 | 227 / 313 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 5752 | 794 | 228 / 314 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 5753 | 795 | 229 / 315 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 5754 | 796 | 230 / 316 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 5755 | 797 | 231 / 317 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 5756 | 798 | 232 / 318 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 5757 | 799 | 233 / 319 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 5758 | 800 | 234 / 320 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 5759 | 801 | 235 / 321 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 5760 | 802 | 236 / 322 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 5761 | 803 | 237 / 323 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 5762 | 804 | 238 / 324 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 5763 | 805 | 239 / 325 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 5764 | 806 | 240 / 326 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 5765 | 807 | 241 / 327 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 5766 | 808 | 242 / 328 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 5767 | 809 | 243 / 329 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 5768 | 810 | 244 / 330 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 5769 | 811 | 245 / 331 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 5770 | 812 | 246 / 332 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 5771 | 813 | 247 / 333 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 5772 | 814 | 248 / 334 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 5773 | 815 | 249 / 335 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 5774 | 816 | 250 / 336 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 5775 | 817 | 251 / 337 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 5776 | 818 | 252 / 338 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 5777 | 819 | 253 / 339 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 5778 | 820 | 254 / 340 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 5779 | 821 | 255 / 341 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 5780 | 822 | 256 / 342 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 5781 | 823 | 257 / 343 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 5782 | 824 | 258 / 344 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 5783 | 825 | 259 / 345 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 5784 | 826 | 260 / 346 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 5785 | 827 | 261 / 347 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 5786 | 828 | 262 / 348 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 5787 | 829 | 263 / 349 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 5788 | 830 | 264 / 350 |
| MyOS2:178:U178-01 | 维持技术待证 | 5789 | 831 | 265 / 351 |
| MyOS2:178:U178-02 | 维持技术待证 | 5790 | 832 | 266 / 352 |
| MyOS2:178:U178-03 | 维持技术待证 | 5791 | 833 | 267 / 353 |
| MyOS2:178:U178-04 | 维持技术待证 | 5792 | 834 | 268 / 354 |
| MyOS2:179:U179-01 | 维持技术待证 | 5793 | 835 | 269 / 355 |
| MyOS2:179:U179-02 | 维持技术待证 | 5794 | 836 | 270 / 356 |
| MyOS2:180:U180-01 | 维持技术待证 | 5795 | 837 | 271 / 357 |
| MyOS2:180:U180-02 | 维持技术待证 | 5796 | 838 | 272 / 358 |
| MyOS2:181:U181-01 | 维持技术待证 | 5797 | 839 | 273 / 359 |
| MyOS2:181:U181-02 | 维持技术待证 | 5798 | 840 | 274 / 360 |
| MyOS2:182:U182-01 | 维持技术待证 | 5799 | 841 | 275 / 361 |
| MyOS2:182:U182-02 | 维持技术待证 | 5800 | 842 | 276 / 362 |
| MyOS2:183:U183-01 | 维持技术待证 | 5801 | 843 | 277 / 363 |
| MyOS2:183:U183-02 | 维持技术待证 | 5802 | 844 | 278 / 364 |
| MyOS2:184:U184-01 | 维持技术待证 | 5803 | 845 | 279 / 365 |
| MyOS2:184:U184-02 | 维持技术待证 | 5804 | 846 | 280 / 366 |
| MyOS2:184:U184-03 | 维持技术待证 | 5805 | 847 | 281 / 367 |
| MyOS2:185:U185-01 | 维持技术待证 | 5806 | 848 | 282 / 368 |
| MyOS2:185:U185-02 | 维持技术待证 | 5807 | 849 | 283 / 369 |
| MyOS2:186:U186-01 | 维持技术待证 | 5808 | 850 | 284 / 370 |
| MyOS2:186:U186-02 | 维持技术待证 | 5809 | 851 | 285 / 371 |
| MyOS2:186:U186-03 | 维持技术待证 | 5810 | 852 | 286 / 372 |
| MyOS2:187:U187-01 | 维持技术待证 | 5811 | 853 | 287 / 373 |
| MyOS2:187:U187-02 | 维持技术待证 | 5812 | 854 | 288 / 374 |
| MyOS2:188:U188-01 | 维持技术待证 | 5813 | 855 | 289 / 375 |
| MyOS2:188:U188-02 | 维持技术待证 | 5814 | 856 | 290 / 376 |
| MyOS2:189:U189-01 | 维持技术待证 | 5815 | 857 | 291 / 377 |
| MyOS2:189:U189-02 | 维持技术待证 | 5816 | 858 | 292 / 378 |
| MyOS2:190:U190-01 | 维持技术待证 | 5817 | 859 | 293 / 379 |
| MyOS2:190:U190-02 | 维持技术待证 | 5818 | 860 | 294 / 380 |
| MyOS2:191:U191-01 | 维持技术待证 | 5819 | 861 | 295 / 381 |
| MyOS2:191:U191-02 | 维持技术待证 | 5820 | 862 | 296 / 382 |
| MyOS2:192:U192-01 | 维持技术待证 | 5821 | 863 | 297 / 383 |
| MyOS2:192:U192-02 | 维持技术待证 | 5822 | 864 | 298 / 384 |
| MyOS2:193:U193-01 | 维持技术待证 | 5823 | 865 | 299 / 385 |
| MyOS2:194:U194-01 | 维持技术待证 | 5824 | 866 | 300 / 386 |
| MyOS2:195:U195-01 | 维持技术待证 | 5825 | 867 | 301 / 387 |
| MyOS2:196:U196-01 | 维持技术待证 | 5826 | 868 | 302 / 388 |
| MyOS2:197:U197-01 | 维持技术待证 | 5827 | 869 | 303 / 389 |
| MyOS2:198:U198-01 | 维持技术待证 | 5828 | 870 | 304 / 390 |
| MyOS2:199:U199-01 | 维持技术待证 | 5829 | 871 | 305 / 391 |
| MyOS2:200:U200-01 | 维持技术待证 | 5830 | 872 | 306 / 392 |
| MyOS2:201:U201-01 | 维持技术待证 | 5831 | 873 | 307 / 393 |
| MyOS2:202:U202-01 | 维持技术待证 | 5832 | 874 | 308 / 394 |
| MyOS2:203:U203-01 | 维持技术待证 | 5833 | 875 | 309 / 395 |
| MyOS2:204:U204-01 | 维持技术待证 | 5834 | 876 | 310 / 396 |
| MyOS2:205:U205-01 | 维持技术待证 | 5835 | 877 | 311 / 397 |
| MyOS2:206:U206-01 | 维持技术待证 | 5836 | 878 | 312 / 398 |
| MyOS2:207:U207-01 | 维持技术待证 | 5837 | 1209 | 313 / 399 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 本席签闭 | 5838 | — | 314 / 400 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 本席签闭 | 5839 | — | 315 / 401 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 本席签闭 | 5840 | — | 316 / 402 |
| MyOS2:208:U208-01 | 新增技术待证 | 5841 | — | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 新增开放文档 | 本次独审 | — | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 新增开放文档 | 本次独审 | — | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 新增开放文档 | 本次独审 | — | — |

计数以限定 ID 去重，本次逐项签署共 133 项。三项文档补正待后继证据与具名独审。主线采纳、发表及窗口计数由 X16 据实际办理。现有订阅内完成，额度、重置窗口与本人分项用量无可核数字。

MYOS2-LEAD-002-CODEX-REVIEW-208 · 01a28d11-c3a2-72a3-8ba8-3ef88130a94c · gpt-6.2-astra / max · UNATTESTED · 2026-12-19T15:12:23+08:00
