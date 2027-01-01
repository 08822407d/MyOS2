---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X15
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X15（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-13'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md
open_questions:
- MyOS2:191:U191-01。活动配置、真实选用的头和匹配装入对象待证。
- MyOS2:191:U191-02。同一设备两原字、一次配置前后字段和相应传输消费者及时点待证。
- 38 笔既有技术待证沿原完整 ID 和重开条件接续。
followup_id: CORE-KERNEL-ATA-MULTIPLE-COUNT-191
role_instances:
  coordinator:
    task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
    canonical: MYOS2-A-X15
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a26f16-0a61-70d0-9ed6-0d30e05884fa
    canonical: MYOS2-LEAD-002-CODEX-EXEC-51
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a26f2c-6447-7380-8146-0994b018ce37
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-191
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a26f3c-2ed9-79c0-9638-60cf9c5fa448
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-192
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-51
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-191
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-192
published_by: MYOS2-A-X15
reviewed_exec_short12: bca848e9ff22
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: bf5ccb9b97eb
designed_contract_sha256_short12: 0f6a45a30f5c
D00:
- R191-01
- R191-02
closed_items:
- R190-01
- R190-02
- R190-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第191批独立技术裁定与主线采纳

191 的八案、七项合计和连续配置经两路独立复算相合。技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。R190-01、R190-02、R190-03 签闭。R191-01 退回本批双图版本入口，R191-02 退回七条源码用途登记。D00 为 R191-01、R191-02。P6 为 8/8/0，完整本地 P9 与项目运行均为 NOT_RUN。

X15 核对 261 正式合同、执行提交 bca848e9ff22 的六件、作者本人 G04 停笔和 MYOS2-LEAD-002-CODEX-REVIEW-191 的署名原件后，采纳有限静态技术裁定 PASS_BOUNDED_SOURCE_MODEL 和正式裁定 RETURN_DOCUMENTATION。190 的原字、调用交叉核单及七项历史索引入口分别达到合同判闭条件。本批图版本引用与七处源码用途按 R191-01、R191-02 保持 OPEN，40 笔技术待证按原 ID 保留。

MYOS2-LEAD-002-CODEX-EXEC-51 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7671380004)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-191 提交。MYOS2-A-X15 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-192 提交[后继合同](../262-kernel-ata-taskfile-address-contract.md)。

以下为独审原件，SHA-256 短12 为 `bf5ccb9b97eb`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-MULTIPLE-COUNT-191
record_type: independent_static_technical_review
evidence_class: 固定 Git 原字节、作者及主线留存 API 原始回读、两种 YAML 读取器、独立普通值复算与历史具名裁定
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-191
reviewer_task_id: 01a26f2c-6447-7380-8146-0994b018ce37
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
status: final
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
lead_short12: fd514e880535
reviewed_exec_short12: bca848e9ff22
reviewed_exec_parent_short12: 06c13a4e7176
reviewed_author_task_id: 01a26f16-0a61-70d0-9ed6-0d30e05884fa
contract_designer_task_id: 01a26a72-a024-7980-a60c-1ea319f5c6fa
author_G04: PASS
author_stopped_at: '2026-12-13T19:30:52+08:00'
author_proof_sha256_short12: 99596d605b3f
read_channel: mixed
read_channel_detail: 本人从固定 Git 取三件、六件、源码与历史记录，另从作者和主线保存的 API 原始响应重核固定与活动 Contents、API Blob、四个 ref 及两 PR 全分页。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/234-kernel-hex-output-capacity-contract.md
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/drivers/libata.h
- mykernel/include/linux/kernel/log2.h
- mykernel/drivers/ata/libata-sff.c
- mykernel/include/linux/block/blk_types.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
guidance_readback:
  project_documents: 16
  work_order_last_line: 610
  personal_entries: 28
  MA: 1.1-r10.359 共用 01–14、16 全文及接收配套
  Mne: 局部接收、交接与命名
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
independent_selfcheck_sha256_short12: 2a174c2c44db
reviewed_author_P6: 8/8/0
independent_recheck_P6: 8/8/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
D00:
- R191-01
- R191-02
closed_items:
- R190-01
- R190-02
- R190-03
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
open_questions:
- MyOS2:191:U191-01。活动配置、真实选用的头和匹配装入对象待证。
- MyOS2:191:U191-02。同一设备两原字、一次配置前后字段和相应传输消费者及时点待证。
- 38 笔既有技术待证沿原完整 ID 和重开条件接续。
---

# 第 191 批独立技术裁定

**有限静态技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定为 `RETURN_DOCUMENTATION`。** 八组标识字中，M07 把 3 改为 8，M08 把 4 写回 4，其余六案均保留入段旧值。作者与独审的 P6 均为 8/8/0。本席签闭 R190-01、R190-02、R190-03。本批 D00 为 R191-01、R191-02。[正式合同与独审条件](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L279-L292) · [发表的八案及合计](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md#L360-L383)

## 冻结对象和署名

本席从固定 Git 对象取回 `fd514e880535` 的 261 合同、190 主审与检查点，并逐件比较原发表回读留存的固定 Contents。三件依次为 44,228、28,564、7,974 字节，Git Blob 短 12 为 `45ea815d69e5`、`5c9b2e4223ce`、`d428ac464ce3`。190 独审原稿由 MYOS2-LEAD-002-CODEX-REVIEW-190 签署，发表版从 L87 逐字嵌入原稿 24,390 字节，SHA-256 短 12 为 `8a71f009927e`。原稿 L153–155、157–159、161–163 对应发表 L239–241、243–245、247–249。其三笔 OPEN 已由 X14 在 190 采纳。261 和原七批停点保留历史署名，本窗由 X15 承接唯一协调与发表。[261 的身份和原停点](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L7-L49) · [190 采纳和原稿入口](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L77-L94) · [190 的三项原裁定](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L239-L249) · [原检查点](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md#L77-L99)

已核本人派单、作者派单及实际停笔。作者 MYOS2-LEAD-002-CODEX-EXEC-51，实例 `01a26f16-0a61-70d0-9ed6-0d30e05884fa`，派单显示 `gpt-6.2-sol / max`。作者本人首次 G00 为上海时间 19:08:25，执行发表后本人 G04 为 19:30:52，证明 SHA-256 短 12 为 `99596d605b3f`。作者原件、停笔交回单和主线收存副本一致，状态为 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。原执行父 `06c13a4e7176` 的 2,470 个非树条目的路径、模式、类型和对象逐一相合。单父提交 `bca848e9ff22` 新增以下六件，合计 334,999 字节。核件使用固定 Git、作者原件、留存的活动及固定 Contents 和 API Blob。[执行成品索引](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L656-L677) · [作者唯一正式交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7671380004)

| 成品 | 字节 | Git Blob 短 12 | SHA-256 短 12 |
| --- | ---: | --- | --- |
| [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md) | 44112 | `ee2aeae9997a` | `f7e723a2bb76` |
| [kernel-ata-multiple-count.md](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md) | 28092 | `a1a17d838cdf` | `a93688109728` |
| [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml) | 112623 | `fb89d8504415` | `0675824dbef9` |
| [kernel-ata-multiple-count-paths.dot](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot) | 11384 | `642952c8540a` | `67db02498c69` |
| [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml) | 111371 | `d4d815625f1d` | `e15fc8599a69` |
| [evidence.md](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md) | 27417 | `88d4f8e0cbdd` | `dbd1a0a2f1f5` |

从作者 G00 与 G04 的原始分页重新数到首个空页。PR 16 的顶评、评审、行评两次均为 28、1、0。PR 17 的相应计数从 383、30、0 变为 384、30、0，正式作者标记从零变为唯一一条。复核原始完整 ref 及提交对象，G04 时 lead、exec、time、direct master 依次为 `fd514e880535`、`bca848e9ff22`、`a039d9803ade`、`265f8a5a04cd`。time 与历史 master `e8e60cd19540` 的 flags、panic 原句在各自本侧各出现一次，在对侧各为零。两处 direct master 与 time 分别同 Blob。[作者的基线和金丝雀入口](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L749-L755)

## 八案和连续配置

在题设已到达的配置段中，第一路从固定源码按顺序取 W47 高字节、W59 位 8、两个低字节、两次幂判定与上限。幂判定内的零值守卫决定是否求相与。第二路直接用 256 商余分开两个原字，用 W59 高字节的奇偶、低字节是否属于 1、2、4、8、16、32、64、128 以及两数次序决定写入。两路分别起算，逐案检查短路、六项输出及图行程。W47、W59 是十六进制 16 位普通值。旧值、max、cnt 和终值的单位均为扇区。[八案输入和两路要求](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L245-L262) · [源码条件与赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L335-L343) · [幂判定](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L38-L41) · [字段单位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L963-L964)

| 案例 | W47 | W59 | 旧值 | max | cnt | 首停 | 写入 | 终值 | 值改变 |
| --- | --- | --- | ---: | --- | --- | --- | --- | ---: | --- |
| M01 | 8108 | 0104 | 9 | 未求值 | 未求值 | W47_HIGH | 否 | 9 | 否 |
| M02 | 8008 | 0204 | 5 | 未求值 | 未求值 | W59_BIT8 | 否 | 5 | 否 |
| M03 | 8000 | 0104 | 6 | 0 | 4 | MAX_POWER | 否 | 6 | 否 |
| M04 | 8006 | 0104 | 7 | 6 | 4 | MAX_POWER | 否 | 7 | 否 |
| M05 | 8008 | 0103 | 11 | 8 | 3 | CNT_POWER | 否 | 11 | 否 |
| M06 | 8004 | 0108 | 2 | 4 | 8 | CNT_LIMIT | 否 | 2 | 否 |
| M07 | 8008 | 0108 | 3 | 8 | 8 | STORE | 是 | 8 | 是 |
| M08 | 8010 | 0304 | 4 | 16 | 4 | STORE | 是 | 4 | 否 |

M01 在检查 W59 前停止。M03 的 max 为零，减一与相与均未求值。M04 的 max 以 6 与 5 相与得 4，M05 的 cnt 以 3 与 2 相与得 2。M06 的 cnt 为 8，超过 max 4。M08 的 W59 高字节为 3，位 8 仍置位。两路各自八行分别重数，七项依合同键序为 `cases=8, low_bytes_read=6, cnt_power_checked=4, limit_checked=3, stores=2, retained_without_store=6, equal_value_stores=1`。实际重读 YAML 的两路与最终键、主表三行和索引三行，逐项相合。YAML 最终键 L1038 取 L1036 的锚值。相同对象先走 M07，旧值 3、写入 8。再用 M02 的两个字，入段旧值 8、跳过写入、终值 8。此二步单列。[逐案门控与实际汇总键](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L914-L1038) · [主表合计与连续配置](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md#L375-L393) · [索引三项总表](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L737-L743)

首 4 个完整词依次为 `multi_count`、`ATA_ID_MAX_MULTSECT`、`ATA_ID_MULTSECT`、`ata_pio_sectors`，第 5 个为 `is_power_of_2`。本席独立枚举固定树，按 ASCII 标识符边界匹配，同一词在同一物理行计一次。历史 lead 的 Markdown、YAML、DOT 件数为 806、3、0，命中行数为 0、0、0、0、7。历史 exec 的件数为 584、381、182，命中 0、0、0、0、145。time 的 205 份 C、632 份头文件命中 7、2、2、2、10，逐文件命中行和版本均已核对。七处字段出现分为一个声明、一个活动赋值、五个行注释。core L175、202 属于 LBA 和 CHS 调试文字，L299 拟清零本字段，L342 是活动赋值。SFF L525、528 分别记注释中的零值警告和最小值第二实参。libata.h L963–964 声明字段及单位。配置开始实际清零的是 n_sectors、cylinders、heads、sectors。[精确词命中和各自出处](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1066-L1166) · [配置开头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L291-L299) · [PIO 函数体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L519-L535)

新 YAML 与 DOT 分别独立解析到 15 个唯一节点、17 条唯一边。逐一对齐节点三字段与边八字段，两端与有序证据键均可解析。由本席八个行程反推全部边的有序案例集，14 条与八案行程有关的边和 3 条声明或注释边都相合。`count.retain` 在事实 L1195、DOT L150，案例为 M01 至 M06，有序键为 FIXTURE、E01、E02、E03、E04。`count.write` 在事实 L1196、DOT L151，案例为 M07、M08，有序键为 E03、FIELD。另核三条文字边的案例列表为空。[新图完整事实](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1167-L1201) · [新 DOT 节点与边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L125-L156) · [两条样例的八字段及有序出处](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463)

## 第 190 批三项判闭

**R190-01 CLOSED。** 本席令 PyYAML 6.0.3 的 `safe_load` 与 yaml 2.8.3 的 `version=1.2, schema=core` 各自接收旧件和补正件的完整原字节。旧件 Git Blob／SHA-256 短 12 为 `e40ee1a7e2ab`／`a9ff17784ffe`，补正件为 `fb89d8504415`／`0675824dbef9`。保留每格原拼写、读取器原生类型和值，再作十六进制字符串解码或整数直取。旧件 G02、G03、G04、G08 的 W117 在两读取器分别为字符串 0800 和整数 800，G05 为字符串 0080 和整数 80。其余 27 格相同。旧 Core 路的 G02 为 1600／1600 B、G04 为 1600／12800 B，合计四个大小格与题给原字产生差异。G03、G05、G08 在两路均走默认逻辑大小。补正件的 32 格均有引号、四位拼写与 260 合同一致。各读取器分别由自己的四字经掩码法和商余位权法计算 8×6 个输出。[原合同题给值](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L195-L212) · [两路读数及补正合计](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L362-L726) · [主表的旧差异与最终重数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md#L317-L350)

| 案例 | W106 / W117 / W118 / W209 | 逻辑 B | 指数 | 每物理扇区的逻辑扇区数 | 物理 B | 偏移逻辑扇区 | 偏移 B |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| G01 | 4000 / 0100 / 0000 / 4003 | 512 | 0 | 1 | 512 | 0 | 0 |
| G02 | 5000 / 0800 / 0000 / 4001 | 4096 | 0 | 1 | 4096 | 0 | 0 |
| G03 | 6003 / 0800 / 0000 / 4001 | 512 | 3 | 8 | 4096 | 7 | 3584 |
| G04 | 7003 / 0800 / 0000 / 4000 | 4096 | 3 | 8 | 32768 | 0 | 0 |
| G05 | 6001 / 0080 / 0000 / 4001 | 512 | 1 | 2 | 1024 | 0 | 0 |
| G06 | 7002 / 0000 / 0001 / 8001 | 131072 | 2 | 4 | 524288 | 0 | 0 |
| G07 | 7002 / 0200 / 0000 / 4003 | 1024 | 2 | 4 | 4096 | 1 | 1024 |
| G08 | 3003 / 0800 / 0000 / 4001 | 512 | 0 | 1 | 512 | 0 | 0 |

八个计数按 260 的 `cases, size_from_words, size_default, exp_from_word, exp_default, offset_body, offset_subtractions, offset_zero_outputs` 依次为 8、4、4、5、3、3、2、6。分别从两个读取器、每个读取器的两种算法、最终 YAML、两份 Markdown 成品的四路及最终行重取。补正件 G02 为 4096／4096 B，G04 为 4096／32768 B。G03、G08 的 W117 保留 0800，G05 保留 0080。YAML 的最终键 L726 引用 L721 的锚值。[最终 YAML 汇总键](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L719-L726) · [索引的矩阵与五个汇总行](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L683-L704) · [大小与指数源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L645-L664) · [对齐偏移源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L675-L684)

**R190-02 CLOSED。** 从旧事实 L257 取回 C_ID 的原用途，从固定调用 L143 和声明 L110 重建四对实参与形参。dev 进入设备指针，用于选取内部命令和设置 qc 的设备。&tf 进入 tf 指针，(void *)id 进入 buf，SECTOR_SIZE 进入 len。重置返回后依次将 *tf、buf、len 赋给 qc 的 tf、buf、nbytes。两个缺省宏同时适用时长度为 512 B。旧 C01 L742–751 的有序键为 C_ID、E05、B_SHIFT、B_SIZE。旧 C03 L764–777 的有序键为 C_QC、E08、C_ISSUE、C_ID、E05、L_STRUCT、B_SHIFT、B_SIZE。两行与新证据表逐项相合。[固定调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143) · [形参、重置与赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L124) · [两个缺省宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) · [两行及四个对应](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L407-L425)

独立解析旧图的 28 个节点、34 条边。旧 `cmd.call_identify` 的 YAML／DOT 行为 878／117，方向由 identify 指向 internal，有序键为 C_ID、E05。`cmd.resume_fields` 在 885／124，方向由 reset_sector 至 write_fields，值式涵盖 tf 与 buf，键为 E06、L_RESET、E08、C_ID。另列的 `cmd.write_nbytes` 在 886／125，值式从 len 写入 nbytes。三条边的八字段与新证据表、原行双侧短摘要及其逐键链接均相合。作者的订正 C_ID 指向四实参调用，旧件原写法保存在单列的历史记录中。[两张旧图的逐字段交叉核单](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L427-L433) · [新旧 C_ID 与四实参](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L727-L750) · [旧事实图原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L878-L886) · [旧 DOT 原行](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L117-L125)

**R190-03 CLOSED。** 本席只取每处登记的固定区间，分别核了索引来源登记、七项登记表和正文七个入口。旧合同 L247–256 给出 6/6 个确切文件名和规格，L258 给出 8×6、八项计数和逐边核法，L260–268 给出 X14 发表、作者 G04 停笔及 7/7 后停在 191 作者前。旧证据 L46–51 和 L70–75 各自含实测版本。旧事实图为 45,474 字节、`e40ee1a7e2ab`／`a9ff17784ffe`，旧 DOT 为 16,490 字节、`95da0963518c`／`34ff46611e1f`。旧证据 L302–305 给出两图的实际范围，L309–314 给出两条旧抽查边。原先误用的合并区间分别复得文件名 0/6、摘要 0/4。[补正登记表](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L638-L645) · [七个固定入口](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L710-L722) · [190 旧图的取数区间和原抽查边](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L302-L314)

`offset.subtract` 的 YAML／DOT 行为 871／110，起终点为 offset_first、offset_sub，条件为 first > 0，返回 2 的 e 次幂减 first。有序案例 G03、G07，有序键 E03、E04。`cmd.reinit_size` 在 883／122，由 reset_counts 至 reset_sector，写入 sect_size 的值来自 ATA_SECT_SIZE，案例列表为空，有序键 L_RESET、E07、A_SIZE、L_STRUCT。两图的八字段和实测原字节分别对回证据表。上述签闭对应 190 的七项固定对象。[两条旧边和两图实测值](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L435-L447) · [旧事实图](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L871-L883) · [旧 DOT](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/kernel-ata-sector-geometry-paths.dot#L110-L122)

## 第 191 批文档退回

**R191-01 OPEN。本批索引对双图版本的取数入口缺失版本行。** `MANIFEST.md` L184 的来源登记和 L743 的正文入口均将“双图实测版本、取数范围及示例边”指向 `evidence.md` L449–463。单独裁取该区间，范围和两条边可复得，两图四个版本摘要命中 0/4，两个字节数命中 0/2。YAML 的版本与字节数在证据 L265–269，DOT 在 L279–283。索引五件版本表中的实测数字正确。[索引来源登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L179-L184) · [索引正文入口](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L741-L743) · [入口所取内容](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463) · [两图的实际版本和字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L264-L291)

判闭要求为从补正索引的来源登记与正文各自直接取回两图的 Git Blob、SHA-256 短 12 和字节数，再按各自区间逐项复核证据键、节点、边及 `count.retain`、`count.write` 的八字段、有序案例和证据键。核对使用上述已发表原字节。[261 对证据和索引的规定](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L283-L292)

**R191-02 OPEN。本批事实件把七个不同源码区间的用途登记为同一组数据。** `facts-and-boundaries.yaml` L198–201、L261–262、L277 的七条 `uses.data` 均写“四实参、参数方向和命令重置前后固定文本”。逐段裁取，两个 core 区间含四实参调用，一个含重置返回后的三次写入。libata.h L587–613 提供命令结构字段声明，L1772–1788 给出重置体。blk_types.h L32–37 只有两个条件缺省宏。七处各自有所贡献，该用途说明无法指出每处实际消费的内容。四实参交叉核单和 R190-02 的原判闭条件均已通过。[core 的四条登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L195-L205) · [结构、重置及宏的三条登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L249-L278) · [实际命令字段声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) · [实际重置体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [实际条件宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37)

判闭要求为按原七项逐一核对用途、固定对象和区间。四个 core 区间分别核形参与命令选择及重置调用、重置返回后的赋值与发命令调用、调用方准备与四实参、单行调用。其余三项分别核结构字段、重置体、长度宏。补正可合并同义的重复登记，保留每处所取数据、物理行及四实参交叉核单的对应关系。[固定调用链](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L143) · [261 对各消费处数据名与行段的要求](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L278-L292)

## 引文和待证

八个 P2 窗均在证据件。按固定 Git 原字节逐窗重取具名定义，核实际 TAB、LF 和逐字内容。E01 至 E08 的字节／TAB／LF 依次为 109/15/5、145/8/3、98/12/3、43/2/1、142/7/4、60/1/1、50/3/3、50/3/3。六件的正式锚点数依清单次序为 0、0、0、0、0、8，合同及证据表的八个窗口摘要均与原字节相合。六件的 P1 命中各为零。另复核 100 笔本件输入版本登记及其 515 个取数区间，三份 Markdown 的定点链接依索引、主表、证据顺序为 118、79、82 个。上述两项退回指向标签与实际数据的关系。[八个固定原窗及指纹](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L264-L277) · [八窗证据及原文](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L299-L405)

按完整 ID、原状态、裁定人或待证前提及重开条件核对，190 作者的延期件登记 17+3 笔历史文档签闭、36+2 笔技术待证，当时作者 D00 为空。191 交付原件保留 20 个历史文档 ID、38 个既有技术 ID 和三项原待审状态。另有 `MyOS2:191:U191-01` 等待匹配构建配置、头文件和装入对象，`MyOS2:191:U191-02` 等待同一设备 W47、W59、配置前后字段值及对应传输消费者与时点。目前 40 笔技术待证，完整本地 P9 和项目运行为 `NOT_RUN`。[原延期件的闭项和技术记录](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml#L403-L945) · [作者状态与历史计数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L272-L276) · [本批两项及状态合计](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L1919-L1953)

独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-191，后台实例 `01a26f2c-6447-7380-8146-0994b018ce37`。派单显示 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。
