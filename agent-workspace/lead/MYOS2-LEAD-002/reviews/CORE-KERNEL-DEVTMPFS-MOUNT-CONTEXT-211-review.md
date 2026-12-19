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
- agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md
open_questions:
- R210-03 补齐旧 T、E 登记的 18、66 个同版成图窗口，以及旧 M 正文的实际消费行。
- R211-01 分列自动变量赋值、右值成员读取和首次赋值前状态，两路复核逐案事件、图格与抽样。
- R211-02 补当批消费件的错误常量直接出处、窗口角色、按图类型可逆的格定位，以及 D 中 W03 私有分配失败条件。
- R211-03 分别恢复两项 R205 历史裁定的逐字措辞、原签名、冻结格与后决层。
- 包括 MyOS2:211:U211-01 在内的 61 个技术待证项各保留本项授权和证据门。
followup_id: CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28dbd-86f2-7950-9888-5d223099585b
    canonical: MYOS2-LEAD-002-CODEX-EXEC-71
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28dcf-94d1-7d00-987b-78285a7fb6d7
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-211
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28ddc-94df-7b40-8325-921c06b98a60
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-212
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-71
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-211
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-212
published_by: MYOS2-A-X16
reviewed_exec_short12: 65bdd0f9361d
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 71fd23fdcca5
designed_contract_sha256_short12: 50c5ac27e4a7
D00:
- R210-03
- R211-01
- R211-02
- R211-03
closed_items:
- R210-01
- R210-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第211批独立技术裁定与主线采纳

211 的 devtmpfs 有界调用结果通过，正式文档退回。两图各 72/29/43/29，W03、W04、W06 样本各 27/11/16/11。R210-01、R210-02 分别签闭。R210-03 继续开放。新开 R211-01、R211-02、R211-03。独审后 79/4/61，共 144 项。

具名独审意见供 MYOS2-A-X16 核稿采纳。211 的 devtmpfs 有界调用结果通过，正式文档退回。两图各 72/29/43/29，W03、W04、W06 样本各 27/11/16/11。R210-01、R210-02 分别签闭。R210-03 继续开放。新开 R211-01、R211-02、R211-03。独审后 79/4/61，共 144 项。

MYOS2-LEAD-002-CODEX-EXEC-71 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865252496)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-211 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-212 提交[后继合同](../282-kernel-block-device-inode-lookup-contract.md)。

以下为独审原件，SHA-256 短12 为 `71fd23fdcca5`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211
batch: 211
record_type: independent_technical_review
evidence_class: 阶段 2 固定源码、普通有效输入、冻结原件、原始字节与发布回读
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-211
reviewer_task_id: 01a28dcf-94d1-7d00-987b-78285a7fb6d7
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
phase: 2
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T18:32:03+08:00'
status: final
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_release_short12: 5e5f8bf45a27
exec_parent_short12: 70ec23a6e021
reviewed_exec_short12: 65bdd0f9361d
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-71
reviewed_author_task_id: 01a28dbd-86f2-7950-9888-5d223099585b
author_frozen_P6: 6/6/0
independent_recheck_P6: 6/6/0
actual_author_G04: PASS
actual_author_G04_at: '2026-12-19T18:18:03+08:00'
actual_author_G04_marker: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865252496
author_stop: true
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R210-03
- R211-01
- R211-02
- R211-03
closed_items:
- R210-01
- R210-02
author_211_freeze:
- 77
- 3
- 61
review_211_disposition:
- 79
- 4
- 61
full_local_P9: NOT_RUN
runtime: NOT_RUN
inputs_read:
- MyOS2 工作令第 30、31 条、现行 16 项规范、MA 1.1-r10.359 共用及接收材料、Mne 局部等 28 项，13 段均已本人原生确认。
- 本窗 Owner 在 X16 的直接恢复令、绑定、恢复核验、本席派单及作者本人 G04 与停笔回执。
- C281 @ 5e5f8bf45a27 / agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md
- AD210 @ 5e5f8bf45a27 / agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
- K210 @ 5e5f8bf45a27 / agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-mount-tree-pathwalk210-reviewed-devtmpfs-mount-context211.md
- 211 固定执行提交六件；210 固定执行原件、签署原稿和 204–210 已存历史原件及其各自窄行。
- 固定 time 下 devtmpfs、上下文、shmem、超级块、挂载、目录项、链表、标志、错误定义及原构型文本。
open_questions:
- R210-03 补齐旧 T、E 登记的 18、66 个同版成图窗口，以及旧 M 正文的实际消费行。
- R211-01 分列自动变量赋值、右值成员读取和首次赋值前状态，两路复核逐案事件、图格与抽样。
- R211-02 补当批消费件的错误常量直接出处、窗口角色、按图类型可逆的格定位，以及 D 中 W03 私有分配失败条件。
- R211-03 分别恢复两项 R205 历史裁定的逐字措辞、原签名、冻结格与后决层。
- 包括 MyOS2:211:U211-01 在内的 61 个技术待证项各保留本项授权和证据门。
---

# 第 211 批 devtmpfs 上下文、取根与挂载实例独立审查

**技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。** 在给定成功分配与取根边界内，两种同名类型通过各自的函数槽选择初始化与取根路径。公开类型从既有超级块取根，每次成功构造都产生新的外层 mount。两份图、三步连续调用和直接调用的返回相符。文档须补正四个开放项，其中一个自 210 延续。

## 原件、身份与范围

独审由 MYOS2-LEAD-002-CODEX-REVIEW-211（01a28dcf-94d1-7d00-987b-78285a7fb6d7，gpt-6.2-astra / max，后台认证 UNATTESTED）签署。作者为 MYOS2-LEAD-002-CODEX-EXEC-71（01a28dbd-86f2-7950-9888-5d223099585b，gpt-6.2-sol / max）。主线由 MYOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）协调、采纳和发表。281 合同的设计者为 MYOS2-LEAD-002-CODEX-DESIGN-211。规范、配套及本人角色读账为 28 项、13 段，末项读至第 572 行。原令和同轮发表的 210 裁定、检查点、281 合同构成本次依据。

合同、210 裁定、检查点同在 5e5f8bf45a27，SHA-256 短 12 依次为 dc5544fabf08、cc288591642e、2e4a0b359df8。210 独审原稿 9e7c827d35ab 在外层裁定仅出现一次，原稿第 1 行对应外层第 90 行。其签署人是 MYOS2-LEAD-002-CODEX-REVIEW-210（01a28d98-b018-7c02-ab4e-7d11f628096f）。210 的实际已采纳状态为有界技术通过、文档退回、77/3/60。[C281 L895-909](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L895-L909) [AD210 L80-98](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L80-L98) [K210 L58-83](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-mount-tree-pathwalk210-reviewed-devtmpfs-mount-context211.md#L58-L83)

作者首次 G00 为上海时间 17:59:44。执行提交 65bdd0f9361d 的直接父为 70ec23a6e021，变更仅含六件新增。主线执行 G04 在 18:17:22，作者本人 G04 在 18:18:03，其独立取回凭据 8a3c41dbc7ab 与实际对象和 refs 一致。作者于 18:18:23 交回并停笔。六件固定 Git Blob 与作者候选逐字节一致。作者 G04 的旧对象比较数为 2590，新增后为 2596，两 PR 页走到空页，正标 524、负标 917，本笔回执唯一。[作者发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865252496)

| 211 原件 | 代号 | Git Blob 短 12 | SHA-256 短 12 | 字节 / LF |
|---|---|---|---|---:|
| [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md) | M211 | 1a592853bca7 | a42eadf6e0c5 | 47183 / 94 |
| [kernel-devtmpfs-mount-context.md](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md) | T211 | a2d750fa3fcf | 4a4dadf7ee4a | 70296 / 115 |
| [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml) | A211 | a1ecb03dc01a | eb4fa3201939 | 501130 / 226 |
| [kernel-devtmpfs-mount-context-paths.dot](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot) | B211 | d2f10770a688 | 33eaec89777a | 522786 / 230 |
| [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml) | D211 | d9c39d4bd39f | 7614e8786fd1 | 919946 / 201 |
| [evidence.md](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md) | E211 | 0963d801fa76 | f97421678849 | 404739 / 270 |

总计 2,466,080 字节。time 的树为 fa8d26ffa2cf，直接跟踪 master 的树为 6573fbc8756d（265f8a5a04cd），历史本地 master 的树为 80e16693f6cf（e8e60cd19540）。按三个完整 ref 开提交、树和源码 Blob。options_flags.cmake 和 panic.c 两窗分别在 time 与直接 master 同文，历史 master 分别是 large/fPIE 和 raw_smp_processor_id。2026-12-19 Owner 在 X16 的后决恢复 211–215，本席仅办理 211 独审。

## 八个包装调用、三个连续调用和三个直接调用

两种对象的名字内容均为 devtmpfs。I 的 init 槽已有 shmem_init_fs_context，私有 ctx.mode 取 0777 | 01000 = 01777。P 的 init 槽为 NULL，FC L94 选 legacy_init_fs_context。成功后才置 need_free。fs_context_for_mount 以空 reference、原 flags、零 mask、FS_CONTEXT_FOR_MOUNT(0) 进入，get_filesystem 直接返同一类型指针。SU L428 优先检查现成的根。空根时通过 ops 调 get_tree，I 的 get_tree_nodev(fc,shmem_fill_super) 由约定提供 int 及成功根。P 以 type、sb_flags、fc.source、legacy_data 调 mount，后两参在这些夹具中均为 NULL。DEV L65 由驱动全局嵌入挂载取 mnt_sb，L68 经 dget(s->s_root) 返回，FC L153 写 fc->root。[DEV L59-86](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L59-L86) [FC L57-104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L57-L104) [FC L139-181](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L139-L181) [REG L40-46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/filesystems.c#L40-L46) [SH L309-330](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L309-L330) [SH L417-429](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L417-L429) [CT L106-113](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs_context.h#L106-L113) [DH L281-286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286) [SU L428-446](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L428-L446)

| 案 | 有界返回（vfsmount_s *）与观察 | 内 / 外 put |
|---|---|---:|
| W01 | type=NULL，在 NS L206 编码 −EINVAL，即 −22 | 0 / 0 |
| W02 | FC L65 分配 NULL，L67 编码 −ENOMEM，即 −12，包装以 ERR_CAST 返同一错误 | 0 / 0 |
| W03 | P 的 FC 已分配，legacy 私有分配 NULL，FC L172 真、L173 返 int −12，L103 内部清理后才编码。need_free=false | 1 / 0 |
| W04 | I 取根边界 int −12，SU L436 返回，NS L195 传 long 编码，包装清理时根空并调 shmem_free_fc | 0 / 1 |
| W05 | I 成功，返回 &W05.M.mnt，根 rI、超级块 sI、mnt_flags=0，name/data 传到包装入口 | 0 / 1 |
| W06 | P 收到 flags=4227072。旧 G.mnt_root=q，新根 r 来自 G.mnt_sb=S 的 S.s_root，q 与 r 不同，q.d_sb=r.d_sb=S。新挂载 mnt_flags=16384 | 0 / 1 |
| W07 | kern_mount(I) 取 I.name，传 SB_KERNMOUNT 和空 data。返回 &W07.M.mnt，根 rI，mnt_flags=16384 | 0 / 1 |
| W08 | P 的旧根与新根同为 r、超级块同为 S，两次所指的外层挂载对象不同，mnt_flags=0 | 0 / 1 |

IS_ERR 测编码区，ERR_PTR 以 long 转 void *，PTR_ERR 返 long，ERR_CAST 接 const void * 再返 void *。有效 P 回调没有走 PTR_ERR 错误返回。在 C01，SU L429 先以 int 返 −EBUSY（−16）。C03 在直接构造入口 NS L171 编码 −EINVAL。普通输入的编码错误与 NULL 均按符号值处理。[ERR L15-39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L15-L39) [ERR L59-63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L59-L63) [ENO L18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18) [ENO L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L22) [ENO L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28) [SU L428-436](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L428-L436) [NS L166-196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L166-L196) [NS L198-223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L198-L223)

S1 于 DEV L411 建 opts，L413 初始化 I.fs_supers，L415 将成功的 &M1.mnt 指给驱动全局。S2 用 P、0、alias、NULL 得 &M2.mnt。S3 经 kern_mount(P) 得 &M3.mnt。后两步的全局始终为 &M1.mnt。三者两两同根 rI、同超级块 sI、各以本 mount 为父，自身挂载点均为 rI。返回指针、外层 mount、名字缓冲区、子链锚、嵌入子结点各异。标志按 S1、S2、S3 顺序为 0、0、16384。DEV L421 是登记 P 的导航，S2、S3 源于合同。[DEV L409-421](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L409-L421) [C281 L941-943](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L941-L943) [NS L676-681](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L676-L681) [A211 L61-67](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L61-L67) [B211 L65-71](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L65-L71)

C01 在先前 fc.root=r 的同一 fc 先得 ERR_PTR(−16)，无取根回调。随后直接构造成功，保留有效空串指针，分配 1 字节，先写下标 0 的 NUL，复制 0 字节。C02 直接取 vol-A，分配 6 字节，先写下标 5 的 NUL，再复制 5 字节，标志置 16384。C03 根空，直接编码 −22，未选择名字。三案合计四个顶层返回、两个新 mount，均由直接调用者保有上下文。包装成功时 fc.source=NULL，内置 none 分配 5 字节，先在下标 4 写 NUL，再复制 4 字节。[C281 L947-953](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L947-L953) [NS L27-46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L27-L46) [NS L166-186](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L166-L186) [A211 L64-66](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L64-L66) [B211 L68-70](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L68-L70)

SB_SILENT=32768 属超级块标志，SB_KERNMOUNT=1<<22，NS L177 仅测试后一位，命中后把 MNT_INTERNAL=0x4000 直接写入 vfsmount 标志。构造写 mnt_sb、mnt_root、mnt_mountpoint、mnt_parent。链头先写 count=0，再令 anchor.next、prev 各指自身；嵌入 mnt_child.next、prev 亦各指自身。LIST L138 给头内定义的条件，LC L1 定义相应宏、L2 引头并且原文件末行没有 LF。DBG L6–16 给 DEBUG 与符号前缀，Debug 条件的 -DDEBUG 进入 C flags。ONCE L61–62 做类型断言并经 L56 的 volatile 左值写；实际构建选定的翻译单元和宏展开仍待证。[FS L1269](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1269) [FS L1272](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1272) [VH L55](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/mount.h#L55) [NS L177-186](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L177-L186) [LT L8-16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16) [LIST L138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L138) [LIST L149-158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L149-L158) [LC L1-2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c#L1-L2) [DBG L6-16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [ONCE L54-63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L54-L63) [TIME_OPT L16-23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) [TIME_OPT L39-40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L40)

put_fs_context 有根才取 d_sb、调 dput 并清空 root，随后按 need_free、ops、free 三门短路。W03 在第一门停，P 正常路径在空 free 槽停，I 调 shmem 的 free。put_filesystem、kfree(NULL source)、kfree(fc) 逐次计入实际调用。固定 dget 返回输入，dput 固定定义没有活动引用计数更新。四个包装成功实例和三次 S 成功均只观察释放前上下文与返回挂载。[FC L111-133](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L111-L133) [SH L314-330](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L314-L330) [REG L44-46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/filesystems.c#L44-L46) [DH L281-286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286) [DC L108-129](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L108-L129)

| 两路各自复算 | 案数 | 创建 | 内 put / 外 put | 取根回调 / dput / kfree | 直接顶层返回 |
|---|---:|---:|---:|---:|---:|
| W | 8 | 4 | 1 / 5 | 5 / 4 / 12 | 0 |
| S | 3 | 3 | 0 / 3 | 3 / 3 / 6 | 0 |
| C | 3 | 2 | 0 / 0 | 0 / 0 / 0 | 4 |

## 两图的实边、终点与冻结取样

A 逐行解 YAML 坐标，B 从 DOT 的 src、dst、edge_id 及八个具名字符串属性解出各自坐标。十个节点、九条有向边、零孤点。下表的边次为从源节点走到返回的实序。零格区分源未到和已到后走另一边，已达的无谓词边保留未求值。W07 的图终点在包装 NS L223，完整案件还含外层 kern_mount 的 NS L679 局部赋值及 L680 返回。[C281 L957-961](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L957-L961) [A211 L124-153](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L124-L153) [B211 L129-149](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L129-L149)

| 案 | 到达边次 | 终点 | 坐标 / 正 / 零 / 穿越 |
|---|---|---|---|
| W01 | E1 | BAD_TYPE | 9 / 1 / 8 / 1 |
| W02 | E2 → E3 | BAD_FC | 9 / 2 / 7 / 2 |
| W03 | E2 → E3 | BAD_FC | 9 / 2 / 7 / 2 |
| W04 | E2 → E4 → E5 → E8 | DONE_ERR | 9 / 4 / 5 / 4 |
| W05 | E2 → E4 → E6 → E7 → E9 | DONE_OK | 9 / 5 / 4 / 5 |
| W06 | E2 → E4 → E6 → E7 → E9 | DONE_OK | 9 / 5 / 4 / 5 |
| W07 | E2 → E4 → E6 → E7 → E9 | DONE_OK | 9 / 5 / 4 / 5 |
| W08 | E2 → E4 → E6 → E7 → E9 | DONE_OK | 9 / 5 / 4 / 5 |

| 边 | 实方向 | 取边数 / 8 |
|---|---|---:|
| E1 | TYPE → BAD_TYPE | 1 |
| E2 | TYPE → INIT | 7 |
| E3 | INIT → BAD_FC | 2 |
| E4 | INIT → GET | 5 |
| E5 | GET → PUT_ERR | 1 |
| E6 | GET → MAKE | 4 |
| E7 | MAKE → PUT_OK | 4 |
| E8 | PUT_ERR → DONE_ERR | 1 |
| E9 | PUT_OK → DONE_OK | 4 |

两图全量各为 72/29/43/29。BAD_TYPE、BAD_FC、DONE_ERR、DONE_OK 的入数依次 1/2/1/4。样本 W03、W04、W06 各为 9/2/7/2、9/4/5/4、9/5/4/5，合计 27/11/16/11。已独立重取 E211 两组头各 27 格、正文各 27 格，核同每个已抄字段、物理行、含行尾字节数和短摘要。M/T 的两路汇总表、M/E 的两路字段同本体相符。逻辑定位与事件归类的缺口分别在下文。[A211 L155-226](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L155-L226) [B211 L149-229](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L149-L229) [E211 L40-47](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L40-L47) [E211 L157-183](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L157-L183) [E211 L189-215](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L189-L215) [M211 L78-90](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md#L78-L90) [T211 L76-91](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L76-L91)

## 第 210 批三项逐项裁定

**R210-01 本席签闭。** 旧 A/B 各自的 W、L、Y 实体探测原格与 211 补正逐轮配对，共 14/10/5 轮。首次非锚为 7/7/2，实际候选 9/9/4，命中 6/3/1。NS L62 从嵌入 vfsmount 恢复父 mount（47 字节、49e1e691c491），L63 取 &父.mnt_mounts 为 List_hdr_s *（42、b22d29a53133）。LT L14 定义嵌入 List_s anchor（18、b40cc1c285d0）。NS L66 取 anchor.next 并同 &anchor 比较（94、6475b7b535b3），非锚才由 L68 的 mnt_child 恢复 mount（48、daaeb44b6322）。这五窗各含 1 LF。两路八格 W/E2 各有 14 次访问；七次非锚时旧 candidate_node/mount 仍为 null，真实首结点保存于 probe_cursor_or_anchor 和 first_candidate_or_anchor。W03、W06、W07 的 E2 各 2、3、1 次，旧 E 的双头和对应正文与实际格逐访问相符。W06 首值依序是 C.child、D.child、D.锚。旧投影与更正后的层次可分别复开。[AD210 L297-299](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L297-L299) [A210 L132](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L132) [B210 L124](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L124) [A210 L156](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L156) [B210 L127](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L127) [E210 L47-48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L47-L48) [E211 L223-243](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L223-L243) [A211 L73-102](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L73-L102) [B211 L77-106](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L77-L106) [NS L62-68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L62-L68) [LT L14](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L14)

**R210-02 本席签闭。** 旧八格 E5 的实际命中数按 W01 至 W08 为 0/1/1/0/1/2/0/1，每路各 6。W03 第一候选不匹配、第二候选命中，W04 到 CMP 走另一边，W07 未到 CMP。新件保留旧三栏返回，再列 NS L70 内层 mount_s * 返回、L95 写 child_mnt、L96 测真、L97 写局部 m、L99 外层返 vfsmount_s *。L97 为 23 字节/1 LF/4c8f0620a391，L99 为 11/1/e936510a825d。E4 的八次锚终止经 L72 内层返 NULL、L96 假、L99 外层返 NULL，L94 的 m=NULL 初值在内层调用之前，L97 未行。分别核两路旧 probe 的 lookup_mnt_set 和 lookup_mnt；两套旧 E 的头和 E4、E5 正文各覆盖 W03/W06/W07，E5 每路实中三次。[AD210 L301-303](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L301-L303) [NS L70-72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L70-L72) [NS L94-99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L94-L99) [A210 L135](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L135) [B210 L151](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L151) [A210 L159](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L159) [B210 L154](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L154) [E210 L200-223](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L200-L223) [E210 L229-252](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L229-L252) [A211 L103-121](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L103-L121) [B211 L107-125](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L107-L125) [E211 L223-243](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L223-L243)

**R210-03 继续开放。** T211 L105–109 和 E211 L247–251 已恢复旧 T210 L53、62、64、85、122 的指定直接输入。例如尾结点读取在 LIST L222，配置窗 TIME_OPT L16–23 为 242 字节/8 LF/04510170d75f，旧 E209 的两份头及两份正文均有原行。旧 M 中 P/W/L/Y 的计数与两图 64/50/14/62、样本 24/19/5/26 均可从原件复得。尚缺两类消费证据。[AD210 L305-307](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L305-L307) [C281 L979-984](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L979-L984) [T211 L105-113](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L105-L113) [E211 L245-255](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L245-L255) [LIST L222](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L222) [TIME_OPT L16-23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23)

其一，E211 L39 的 T210、E210 两栏均把 A210、B210 标为未取得原登记的相同版本，并分别登记回切了 80、368 个窗。原 T210 的清单有 98 个窗，漏 5 个 A 窗和 13 个 B 窗；原 E210 有 434 个窗，漏 29 个 A 窗和 37 个 B 窗。本席从 70ec23a6e021 与旧作者候选逐字节复开，A210 的 Blob 0f972fef7d0a、SHA bfc5ae2d7877、567277 字节/188 LF，B210 的 Blob 580b4ee51675、SHA a53b14814ceb、581246 字节/184 LF，均与 T210、E210 自己的登记吻合。漏列的 18 和 66 个窗口亦逐一吻合。M210/A210/B210/D210 其余声明修复登记数分别为 61/574/574/12。[E211 L39](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L39) [T210 L32-34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L32-L34) [E210 L32-34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L32-L34) [C281 L981-984](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L981-L984)

其二，补正仅将 M210 的第 46、47、48、92、93 行作为独立消费入口。L77、81–83、87–88 也在正文直接消费 P/W/L/Y 的组结果。L77 的物理窗为 33 字节/1 LF/c98c76798b7f。P1–P4 各自三次挂载字段写、四次邻接写、一次 count 写，源在 A210 和 B210 各 L43–46。T211 L110 与 E211 L252 给出了两份 L77 汇总及各组首例，A/B L42–76 仍只列导航，正文上述六行各自对应的字段、原窄行未逐行补齐。**判闭门**为逐件恢复旧 T 的 98 窗与旧 E 的 434 窗，补上 18 与 66 的同版实证，再把 M 各正文消费行分别接到两路实际计数或格的固定物理行、字段、含行尾摘要与用途。新记录与原已签的 R210-01、02、R209 两项分账。[M210 L73-93](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L73-L93) [A210 L43-46](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L43-L46) [B210 L43-46](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L43-L46) [T211 L110-113](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L110-L113) [E211 L252-255](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L252-L255)

## 第 211 批新增开放文档项

**R211-01　自动变量的赋值与右值读取。** 两份模型在五条实际赋值处只给 kind=read。FC L141 由 fc->fs_private 初始化局部 ctx，DEV L65 由全局挂载的 mnt_sb 初始化局部 s，FC L150 由 root->d_sb 给局部 sb 赋值。W06、W08、S2、S3 各遇这三处。SU L446 与 FC L116 分别给两个不同栈帧的 sb 赋值，W05–W08 及 S1–S3 共七次成功路径各遇这两处。每路共 4+4+4+7+7=26 个局部赋值未单列。以 W06 为例，A211 L58 和 B211 L62 均把 FC L116 记成 read sb，同时写明 receiver=r、field=d_sb；源行为 sb = fc->root->d_sb，23 字节/1 LF/102e6c124eef。现有模型能给出 S 这个值，事件统计仅归入 read。FC L141、DEV L65、FC L150、SU L446 单行短摘要依次为 f460b8cf344e、c1508978ae13、0290d32cdd87、c7fa0d9cc208。W06 的 A/E6、E9 在 L205/208，B 的同格在 L200/227，E 双份抽样也应随两路核。另在 FC L65 首次写刚声明的自动变量 fc 时，before:null 与真正零分配的指针成员共用表示，FC L62 本无初值。[C281 L917-922](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L917-L922) [FC L61-65](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L61-L65) [FC L115-118](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L115-L118) [FC L139-153](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L139-L153) [DEV L65-68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L65-L68) [SU L446](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L446) [A211 L58](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L58) [B211 L62](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L62) [A211 L205](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L205) [A211 L208](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L208) [B211 L200](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L200) [B211 L227](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L227)

**R211-01 判闭门。** 从两份各自的十四案分别列右值来源、左值自动变量、函数栈帧、类型、先后与赋值后值，复核上述每路 26 处并检查同类首次赋值。显式区分未赋值、NULL、整数零及已知原值。由两份更正后的实到动作分别重算事件分类、W 图对应格与 W03/W04/W06 样本，再同 M/T/E 所消费的分母及结果核对。

**R211-02　当批消费件的直接出处和可逆取数。** A211 和 B211 各自的 24 个版本清单都没有 ENO，但 W01/02/03/04、C01/C03 的实格使用 −22、−12、−16。源码位点使用宏名，ERR 仅定义编码转换。T211 已独立登记 ENO L18、22、28，三窗分别为 40/1/5ad3c59b34cb、49/1/9f55e9d072e9、43/1/e4a274862462。另核 3408 个当批登记窗，字节与摘要一致。有五条消费角色冲突：A211 L48 及 B211 L52 对 DC L108–129，A211 L123、B211 L127、E211 L219 对 LT L14，在消费索引记 actual_input，在源窗记 navigation。两份 E 样本头的 54 个 origin.pointer 都用 /coordinates/W案/E边。A 是数组，例如 W03/E1 的实际位置为 /coordinates/18（A211 L173）；B 是 TYPE → BAD_TYPE 的 E1 边中 W03 属性（B211 L152）。两份物理行及摘要正确，逻辑字段不能直接按所写路径取回。[C281 L939](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L939) [C281 L961](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L961) [C281 L998](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L998) [A211 L32-48](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L32-L48) [B211 L33-52](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L33-L52) [E211 L46-47](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L46-L47) [A211 L173](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L173) [B211 L152](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L152) [T211 L34-36](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L34-L36) [ENO L18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18) [ENO L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L22) [ENO L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28)

D211 L201 的 U211-01 见证包括两路各七案。W03 的 selected_actions 仅列 FC L96、L103、NS L210，快照保留空 fs_private；本项要求的私有分配失败条件存在 A211 L55、B211 L59 的事件里：FC L171 写 NULL，L172 的 fc->fs_private == NULL 为真，L173 返 int −12。D 所取的三个动作省去了这组决定性值。**R211-02 判闭门。** 从各消费件分别逆查所用三个错误常量及编码处，逐条对齐五处源窗的用途；两路各 27 格分别依各自数据结构重新开到唯一格、正确的物理行和原字节，复核头及正文。D 单列 W03 两路从成功 FC 分配到私有失败、内 put 与外层编码返回的原字段和实值，以 W02 的 FC 分配失败对照。U211-01 的运行证据门保持开放。[C281 L994](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L994) [D211 L201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201) [A211 L54-55](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L54-L55) [B211 L58-59](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L58-L59) [FC L170-176](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L170-L176)

**R211-03　R205 两笔历史裁定的结论字面。** D211 L193、194 的 decision 都写“本席签闭”，两行短摘要 fc1013f7ed12、c2cff3ad8f51。I206 L318、319 的结论列原字都是“本次签闭”，各 86 字节/1 LF，短摘要依次 8aa5b77c299b、5e783c903696。AD206 L403、404 与对应 I206 原行逐字节相等。D206 L624、625 为作者冻结时待审格，I206 是 MYOS2-LEAD-002-CODEX-REVIEW-206（01a28c94-b819-7bc0-8a53-d0896face415）的后判，外层由 X16 发表。D211 正确保留了结论方向、原行指纹和各自时点，但展示的决定词发生替换。**判闭门**为两项分别按来源保留 decision 的原字段和值、待审冻结格、I206 原签署和 AD206 发表处。包括 D210 L184 的中间转述须按其自身实有键值对照。复查其他历史决定的字面及签名归属，本席已核的 I210 140 行原结论不得混入新时点。[C281 L988-990](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L988-L990) [D206 L624-625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) [AD206 L403-404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [AD206 L468](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L468) [D210 L184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184) [D211 L193-194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L194)

## 历史签名、待证与逐项签出

D210 原有 136 项和该批新 U210-01 可逐项复开。前审在 140 行中分别签出 75 项维持已闭、2 项当次签闭、59 项维持技术待证、1 项新增技术待证、3 项新增开放文档。D211 L39–178 与 I210 L242–381（AD210 L331–470）逐 ID 对照，顺序及决定字面一致。140 组无重复，保留原有键、缺键和 JSON 值类型。八个老冻结字段按 D210 L176–183、D209 L1197–1204 及 D208 至 D204 的原行逐层核有无、null、布尔及数值等原值；实际历史签名按各自层次保留。R209-01、02 的 D210 冻结仍待审，I210 L376/377 后签闭。[D210 L173-187](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L173-L187) [D209 L1197-1204](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1197-L1204) [D211 L39-178](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L39-L178) [D211 L183-194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L183-L194) [AD210 L331-470](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L331-L470)

| 批 | 作者冻结（已闭 / 开放文档 / 技术待证） | 独审后 |
|---|---:|---:|
| 204 | 61/5/54 | 66/1/54 |
| 205 | 66/1/55 | 67/2/55 |
| 206 | 67/2/56 | 69/0/56 |
| 207 | 69/0/57 | 69/3/57 |
| 208 | 69/3/58 | 72/3/58 |
| 209 | 72/3/59 | 75/2/59 |
| 210 | 75/2/60 | 77/3/60 |
| 211 | 77/3/61 | 79/4/61 |

本批作者 77/3/61，共 141 项，作者签闭零。本席从三项 R210 中签闭两项、维持一项，新开三项文档，审后为 **79/4/61，共 144 项**。立项仅新增一个技术待证 MyOS2:211:U211-01。旧 U206 的 P02.2/.5/.6/.8/.9、C02、C03，U207 的 F03/C03/C06/P01.2，U208 的 N05/W02/S4/S5，U209 的 W03/W06/S4/S5，U210 的两路 P2 写与状态、W06/W07/L5 各有所据。U210 两路分别重开旧 A/B L44、50、62、63、70。U211 的未来门为 Owner 另授相同构建对象观察，把源码、配置、翻译单元与装入实现相联，取得同一次调用中有序的类型、ops、实参、返回、清理与对象身份和存续证据。共享 sb/root 与外层 mount 身份分验。各项当时的授权和证据门分开保留。[C281 L988-994](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L988-L994) [A210 L44](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L44) [A210 L50](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L50) [A210 L62-63](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L62-L63) [A210 L70](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L70) [B210 L44](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L44) [B210 L50](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L50) [B210 L62-63](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L62-L63) [B210 L70](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L70) [D211 L195-201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L195-L201)

| 限定 ID | 本席处置 | D211 作者原行 | I210 独审原行 |
|---|---|---:|---:|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 39 | 242 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 40 | 243 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 41 | 244 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 42 | 245 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 43 | 246 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 44 | 247 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 45 | 248 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 46 | 249 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 47 | 250 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 48 | 251 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 49 | 252 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 50 | 253 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 51 | 254 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 52 | 255 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 53 | 256 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 54 | 257 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 55 | 258 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 56 | 259 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 57 | 260 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 58 | 261 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 59 | 262 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 60 | 263 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 61 | 264 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 62 | 265 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 63 | 266 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 64 | 267 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 65 | 268 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 66 | 269 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 67 | 270 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 68 | 271 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 69 | 272 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 70 | 273 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 71 | 274 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 72 | 275 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 73 | 276 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 74 | 277 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 75 | 278 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 76 | 279 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 77 | 280 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 78 | 281 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 79 | 282 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 80 | 283 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 81 | 284 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 82 | 285 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 83 | 286 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 84 | 287 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 85 | 288 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 86 | 289 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 87 | 290 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 88 | 291 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 89 | 292 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 90 | 293 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 91 | 294 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 92 | 295 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 93 | 296 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 94 | 297 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 95 | 298 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 96 | 299 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 97 | 300 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 98 | 301 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 99 | 302 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 100 | 303 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 101 | 304 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 102 | 305 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 103 | 306 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 104 | 307 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 105 | 308 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 106 | 309 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 107 | 310 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 108 | 311 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 109 | 312 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 110 | 313 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 111 | 314 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 112 | 315 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 113 | 316 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 114 | 317 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 115 | 318 |
| MyOS2:178:U178-01 | 维持技术待证 | 116 | 319 |
| MyOS2:178:U178-02 | 维持技术待证 | 117 | 320 |
| MyOS2:178:U178-03 | 维持技术待证 | 118 | 321 |
| MyOS2:178:U178-04 | 维持技术待证 | 119 | 322 |
| MyOS2:179:U179-01 | 维持技术待证 | 120 | 323 |
| MyOS2:179:U179-02 | 维持技术待证 | 121 | 324 |
| MyOS2:180:U180-01 | 维持技术待证 | 122 | 325 |
| MyOS2:180:U180-02 | 维持技术待证 | 123 | 326 |
| MyOS2:181:U181-01 | 维持技术待证 | 124 | 327 |
| MyOS2:181:U181-02 | 维持技术待证 | 125 | 328 |
| MyOS2:182:U182-01 | 维持技术待证 | 126 | 329 |
| MyOS2:182:U182-02 | 维持技术待证 | 127 | 330 |
| MyOS2:183:U183-01 | 维持技术待证 | 128 | 331 |
| MyOS2:183:U183-02 | 维持技术待证 | 129 | 332 |
| MyOS2:184:U184-01 | 维持技术待证 | 130 | 333 |
| MyOS2:184:U184-02 | 维持技术待证 | 131 | 334 |
| MyOS2:184:U184-03 | 维持技术待证 | 132 | 335 |
| MyOS2:185:U185-01 | 维持技术待证 | 133 | 336 |
| MyOS2:185:U185-02 | 维持技术待证 | 134 | 337 |
| MyOS2:186:U186-01 | 维持技术待证 | 135 | 338 |
| MyOS2:186:U186-02 | 维持技术待证 | 136 | 339 |
| MyOS2:186:U186-03 | 维持技术待证 | 137 | 340 |
| MyOS2:187:U187-01 | 维持技术待证 | 138 | 341 |
| MyOS2:187:U187-02 | 维持技术待证 | 139 | 342 |
| MyOS2:188:U188-01 | 维持技术待证 | 140 | 343 |
| MyOS2:188:U188-02 | 维持技术待证 | 141 | 344 |
| MyOS2:189:U189-01 | 维持技术待证 | 142 | 345 |
| MyOS2:189:U189-02 | 维持技术待证 | 143 | 346 |
| MyOS2:190:U190-01 | 维持技术待证 | 144 | 347 |
| MyOS2:190:U190-02 | 维持技术待证 | 145 | 348 |
| MyOS2:191:U191-01 | 维持技术待证 | 146 | 349 |
| MyOS2:191:U191-02 | 维持技术待证 | 147 | 350 |
| MyOS2:192:U192-01 | 维持技术待证 | 148 | 351 |
| MyOS2:192:U192-02 | 维持技术待证 | 149 | 352 |
| MyOS2:193:U193-01 | 维持技术待证 | 150 | 353 |
| MyOS2:194:U194-01 | 维持技术待证 | 151 | 354 |
| MyOS2:195:U195-01 | 维持技术待证 | 152 | 355 |
| MyOS2:196:U196-01 | 维持技术待证 | 153 | 356 |
| MyOS2:197:U197-01 | 维持技术待证 | 154 | 357 |
| MyOS2:198:U198-01 | 维持技术待证 | 155 | 358 |
| MyOS2:199:U199-01 | 维持技术待证 | 156 | 359 |
| MyOS2:200:U200-01 | 维持技术待证 | 157 | 360 |
| MyOS2:201:U201-01 | 维持技术待证 | 158 | 361 |
| MyOS2:202:U202-01 | 维持技术待证 | 159 | 362 |
| MyOS2:203:U203-01 | 维持技术待证 | 160 | 363 |
| MyOS2:204:U204-01 | 维持技术待证 | 161 | 364 |
| MyOS2:205:U205-01 | 维持技术待证 | 162 | 365 |
| MyOS2:206:U206-01 | 维持技术待证 | 163 | 366 |
| MyOS2:207:U207-01 | 维持技术待证 | 164 | 367 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 165 | 368 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 166 | 369 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 167 | 370 |
| MyOS2:208:U208-01 | 维持技术待证 | 168 | 371 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 169 | 372 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 170 | 373 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 171 | 374 |
| MyOS2:209:U209-01 | 维持技术待证 | 172 | 375 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 173 | 376 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 174 | 377 |
| MyOS2:210:U210-01 | 维持技术待证 | 175 | 378 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 本席签闭 | 176 | 379 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 本席签闭 | 177 | 380 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 继续开放文档 | 178 | 381 |
| MyOS2:211:U211-01 | 本批新增技术待证 | 201 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 本批新增开放文档 | 本次独审 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 本批新增开放文档 | 本次独审 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 本批新增开放文档 | 本次独审 | — |

## 原引、逐件自检与停点

| 窗 | 211 原位置 / E 标签行 | 字节 / LF / TAB | 含行尾 SHA-256 短 12 | 210 历史对应序号的原窗摘要 |
|---|---|---:|---|---|
| Q1 | FC L92–96 / E211 L59 | 152/5/5 | 8d52faf90b61 | fd7e93b16908 |
| Q2 | FC L145–148 / E211 L72 | 138/4/8 | 0a723de89a74 | 32207ca82e6d |
| Q3 | DEV L65–68 / E211 L84 | 69/4/3 | ac9b85e13c48 | d687e171c0ae |
| Q4 | NS L39–40 / E211 L96 | 89/2/4 | 085007f1a844 | 5d96940e3225 |
| Q5 | NS L180–183 / E211 L106 | 134/4/10 | e0d77851e93e | 675c1eaf25b2 |
| Q6 | FC L122–123 / E211 L118 | 69/2/3 | 3311a6dc23ea | 030bb9b448be |

六个新窗逐个从固定源码定义体重切，与 E211 的正式标签后围栏比全部字节，旧 E210 的六个围栏也各自复开。作者 P6=6/6/0，本席 P6=6/6/0，降级零。六件正式标签分布 0/0/0/0/0/6。P1 六件未检出禁串或私有绝对路径。P2/P3 见引文与分支双窗；P4 仅依合同输入和有界读点；P5 的缺项留在 R210-03、R211-02。P7 已核清单、规则矩阵和 M 正文对协议 L69 的出处。P8 只新增六件。P9 在 M 分列 13 项文本自检，完整本地 P9=NOT_RUN。P10 本批无代码或补丁件，P11 限于固定阶段，P12 六件正常交付规模及实数可核，P13 身份与可见型号据原生绑定，后台认证 UNATTESTED，实际用量由主线另核。[E211 L53-125](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L53-L125) [E210 L66-134](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L66-L134) [M211 L33-44](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md#L33-L44) [M211 L69-94](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md#L69-L94) [PRO L67-69](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69)

本席止于 211 独审签出。项目程序与脚本、预处理、编译链接、Graphviz、QEMU、实机、真实 I/O 和安全测试均为 NOT_RUN。211 裁定、检查点及 212 合同由主线发表并完成回读后，五批计数才到 1/5、X16 累计 11、换代 11/20。到 215 裁定及 216 合同发表与回读后止于派发 216 作者之前。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-211　01a28dcf-94d1-7d00-987b-78285a7fb6d7　gpt-6.2-astra / max　UNATTESTED　2026-12-19T18:32:03+08:00
