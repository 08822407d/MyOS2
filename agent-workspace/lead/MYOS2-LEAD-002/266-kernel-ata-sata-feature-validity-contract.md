---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码、正式 265 同轮三件、195 六件与采纳原件、本人 GitHub GET 和普通值题设
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-196
designer_task_id: 01a27010-356d-7ff3-bd87-87615c9489b9
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
lead_design_base_short12: 8ee2bf4e7572
exec_parent_short12: 5609a30d6b6b
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: 195 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: HOLD_UNTIL_OWNER_RESUMES
future_author_assignment: UNASSIGNED
future_independent_reviewer: UNASSIGNED
future_author_G00: NOT_TAKEN
future_result_directory_exists: false
authorized_window:
- 191
- 192
- 193
- 194
- 195
completed_at_design_freeze: 4/5
after_195_and_266_G04: 5/5
stop_before_author: 196
historical_design_counts:
  C12: 9
  C13: 1
  X14: 22
  X15_at_design_freeze: 4
  X15_after_195_and_266_G04: 5
adopted_195_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_195_formal: RETURN_DOCUMENTATION
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-55
reviewed_author_task_id: 01a26fe9-6bf9-7d92-a158-51e536c09183
reviewed_author_G04: PASS
reviewed_author_G04_at: '2026-12-13T23:25:23+08:00'
reviewed_author_proof_sha256_short12: bbbd2e3bc68e
adopted_reviewer: MYOS2-LEAD-002-CODEX-REVIEW-195
adopted_reviewer_task_id: 01a27003-8a57-7c43-a6d6-c8528b55a03d
adopted_review_sha256_short12: 8a29c2de3e27
adopted_review_original:
  relative_to_contract: reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
  bytes: 33689
  physical_lines: 224
  identity_lines:
  - 8
  - 14
  verdict_and_D00_lines:
  - 85
  - 107
  R194_01_and_R194_02_closures:
  - 194
  - 204
  R195_01_original_and_conditions:
  - 208
  - 218
  R195_02_original_and_conditions:
  - 220
  - 220
  closing_ledger_line: 222
  signature_line: 224
  G00_requirement: 恢复后据实际发表提交中的原字节、长度与摘要定位嵌入行，另核 X15 采纳。
D00:
- R195-01
- R195-02
closed_in_195:
- R194-01
- R194-02
inherited_document_closures: 30
inherited_technical_items: 45
prospective_technical_item_after_resume: MyOS2:196:U196-01
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/
six:
- MANIFEST.md
- kernel-ata-sata-feature-validity.md
- facts-and-boundaries.yaml
- kernel-ata-sata-feature-validity-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-diagnostic-capabilities195-reviewed-ata-sata-feature-validity196.md
read_channel: mixed
read_channel_detail: 本人从固定 Git、具名原件、已采纳裁定和本席绑定取材，以 GitHub 只读 GET 核四 ref 与 commit/tree、固定 Contents、两 PR 正文和三类讨论至空页。
personal_guidance_readback:
  project_documents: 16
  work_order_lines:
  - 1
  - 610
  personal_entries: 28
  MA: MyOS2 正式采用 1.1-r10.359，共用 01–14、16 全文与接收配套
  Mne: 接收、交接正确性、命名与登记的指定局部
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-protocol-classification194-reviewed-ata-diagnostic-capabilities195.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md
- mykernel/include/linux/drivers/ata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/types.h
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
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fverbose-asm \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical:
    flags: "\t-m64 -mcmodel=large -fverbose-asm \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct:
    flags: "\t-m64 -mcmodel=kernel -fverbose-asm \\"
    panic: "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
open_questions:
- R195-01 的 14 笔登记与 R195-02 的计数对象由恢复后的 196 独审分别裁定。
- 45 条继承技术待证沿 195 原条目保留出处和重开条件。
- W76 与 W78 在某次实际消费中的取字、求值及结果需既有设备、时点和装入对象记录及相应分析权限。
input_versions:
  C265: {"path": "agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "bc9b83706018", "sha256_short12": "476e68889262", "bytes": 71707, "source_identity_lines": [7, 16], "source_identity": "265 具名设计者、实例与发表职责"}
  R194: {"path": "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "6a34321756c6", "sha256_short12": "1b847d51aea8", "bytes": 34389, "source_identity_lines": [4, 12], "source_identity": "记录类型、制作或发表人与可见配置"}
  K194: {"path": "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-protocol-classification194-reviewed-ata-diagnostic-capabilities195.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "b6d73f370912", "sha256_short12": "c26d17d54912", "bytes": 8738, "source_identity_lines": [4, 12], "source_identity": "记录类型、制作或发表人与可见配置"}
  MAN: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md", "commit_short12": "5609a30d6b6b", "git_blob_short12": "c5043efb396e", "sha256_short12": "12b15411af21", "bytes": 43855, "source_identity_lines": [7, 14], "source_identity": "195 作者 EXEC-55、实例与发表职责"}
  MAIN: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md", "commit_short12": "5609a30d6b6b", "git_blob_short12": "f38e0c75adce", "sha256_short12": "1b612798526c", "bytes": 64627, "source_identity_lines": [7, 14], "source_identity": "195 作者 EXEC-55、实例与发表职责"}
  FACT: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml", "commit_short12": "5609a30d6b6b", "git_blob_short12": "583067c8c3ad", "sha256_short12": "abf232b8590e", "bytes": 29725, "source_identity_lines": [6, 13], "source_identity": "195 作者 EXEC-55、实例与发表职责"}
  DOT: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot", "commit_short12": "5609a30d6b6b", "git_blob_short12": "ed4afe9e22ac", "sha256_short12": "bf4d80bfc3a6", "bytes": 11806, "source_identity_lines": [7, 14], "source_identity": "195 作者 EXEC-55、实例与发表职责"}
  DEF: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml", "commit_short12": "5609a30d6b6b", "git_blob_short12": "cf9118a9a75f", "sha256_short12": "920039973601", "bytes": 95214, "source_identity_lines": [6, 13], "source_identity": "195 作者 EXEC-55、实例与发表职责"}
  EVID: {"path": "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md", "commit_short12": "5609a30d6b6b", "git_blob_short12": "fd088e7896a8", "sha256_short12": "1b433b0b8048", "bytes": 66772, "source_identity_lines": [7, 14], "source_identity": "195 作者 EXEC-55、实例与发表职责"}
  ATA: {"path": "mykernel/include/linux/drivers/ata.h", "commit_short12": "a039d9803ade", "git_blob_short12": "3914125da6b4", "sha256_short12": "5a395f378934", "bytes": 35708, "source_identity_lines": [1, 5], "source_identity": "ATA 头文件路径、许可和版权"}
  CORE: {"path": "mykernel/drivers/ata/libata-core.c", "commit_short12": "a039d9803ade", "git_blob_short12": "7a887ba536b6", "sha256_short12": "024bf7b1c0ed", "bytes": 14040, "source_identity_lines": [1, 8], "source_identity": "libata-core.c 文件说明与版权"}
  U16: {"path": "mykernel/include/linux/kernel/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "git_blob_short12": "101d49bbd30f", "sha256_short12": "e169e4f1c4f8", "bytes": 906, "source_identity_lines": [1, 7], "source_identity": "内核 asm-generic 整数声明文件"}
  UAPI: {"path": "mykernel/include/uapi/asm-generic/int-ll64.h", "commit_short12": "a039d9803ade", "git_blob_short12": "14802a5ae5f4", "sha256_short12": "99eec9bd74a3", "bytes": 874, "source_identity_lines": [1, 7], "source_identity": "UAPI asm-generic 整数声明文件"}
  BOOL: {"path": "mykernel/include/linux/kernel/types.h", "commit_short12": "a039d9803ade", "git_blob_short12": "ef531baa8317", "sha256_short12": "455ddf978d1c", "bytes": 6524, "source_identity_lines": [1, 6], "source_identity": "内核类型头起始和保护宏"}
  P0: {"path": "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "ddc6117ded77", "sha256_short12": "199d80aca4e3", "bytes": 90690, "source_identity_lines": [23, 23], "source_identity": "项目规范的主标题"}
  P1: {"path": "agent-workspace/README.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "1deef3891013", "sha256_short12": "3eacc59b473a", "bytes": 4893, "source_identity_lines": [1, 1], "source_identity": "项目规范的主标题"}
  P2: {"path": "agent-workspace/conventions.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "ca21465d1319", "sha256_short12": "78cf52c177ed", "bytes": 6041, "source_identity_lines": [1, 1], "source_identity": "项目规范的主标题"}
  P3: {"path": "agent-workspace/tasks/00-gpt-task-protocol-v2.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "ebb0e304cf48", "sha256_short12": "3a38f239f4a8", "bytes": 10239, "source_identity_lines": [1, 1], "source_identity": "项目规范的主标题"}
  P4: {"path": "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "4d22d565ab9e", "sha256_short12": "87611ad53e68", "bytes": 9294, "source_identity_lines": [31, 31], "source_identity": "项目规范的主标题"}
  P5: {"path": "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "a0156f00594d", "sha256_short12": "9fbdaf9a174b", "bytes": 3542, "source_identity_lines": [21, 21], "source_identity": "项目规范的主标题"}
  P6: {"path": "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "9a8b0d039cef", "sha256_short12": "3c4665950f27", "bytes": 3392, "source_identity_lines": [21, 21], "source_identity": "项目规范的主标题"}
  P7: {"path": "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "2dd70d822b3b", "sha256_short12": "a60f26834a71", "bytes": 6281, "source_identity_lines": [21, 21], "source_identity": "项目规范的主标题"}
  P8: {"path": "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "3b92828411e5", "sha256_short12": "4170527390d2", "bytes": 6476, "source_identity_lines": [18, 18], "source_identity": "项目规范的主标题"}
  P9: {"path": "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "ae8f04daa248", "sha256_short12": "e2f8e1ad062d", "bytes": 4821, "source_identity_lines": [24, 24], "source_identity": "项目规范的主标题"}
  P10: {"path": "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "c84b0e04c524", "sha256_short12": "256e51a561a5", "bytes": 5479, "source_identity_lines": [20, 20], "source_identity": "项目规范的主标题"}
  P11: {"path": "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "a66d24912f6f", "sha256_short12": "94610f2cbccc", "bytes": 7060, "source_identity_lines": [25, 25], "source_identity": "项目规范的主标题"}
  P12: {"path": "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "9ad1f8667620", "sha256_short12": "b48ecd092860", "bytes": 15159, "source_identity_lines": [33, 33], "source_identity": "项目规范的主标题"}
  P13: {"path": "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "5f2b12f75534", "sha256_short12": "078c013e797e", "bytes": 4714, "source_identity_lines": [24, 24], "source_identity": "项目规范的主标题"}
  P14: {"path": "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "56dddd4d796d", "sha256_short12": "15df133f06ce", "bytes": 10466, "source_identity_lines": [28, 28], "source_identity": "项目规范的主标题"}
  P15: {"path": "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md", "commit_short12": "8ee2bf4e7572", "git_blob_short12": "968a986742bb", "sha256_short12": "5663f6a293fe", "bytes": 14981, "source_identity_lines": [31, 31], "source_identity": "项目规范的主标题"}
  FL_time: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "a039d9803ade", "git_blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "bytes": 2658, "source_identity_lines": [1, 1], "source_identity": "固定分支该文件的首行"}
  PA_time: {"path": "mykernel/debug/panic.c", "commit_short12": "a039d9803ade", "git_blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "bytes": 6472, "source_identity_lines": [1, 1], "source_identity": "固定分支该文件的首行"}
  FL_historical: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "e8e60cd19540", "git_blob_short12": "69f129d529fe", "sha256_short12": "fb42dce04a4a", "bytes": 2546, "source_identity_lines": [1, 1], "source_identity": "固定分支该文件的首行"}
  PA_historical: {"path": "mykernel/debug/panic.c", "commit_short12": "e8e60cd19540", "git_blob_short12": "a66882bf491d", "sha256_short12": "45f2862ffa29", "bytes": 6476, "source_identity_lines": [1, 1], "source_identity": "固定分支该文件的首行"}
  FL_direct: {"path": "mykernel/scripts/options_flags.cmake", "commit_short12": "265f8a5a04cd", "git_blob_short12": "6019436417ad", "sha256_short12": "67d64e8ae02f", "bytes": 2658, "source_identity_lines": [1, 1], "source_identity": "固定分支该文件的首行"}
  PA_direct: {"path": "mykernel/debug/panic.c", "commit_short12": "265f8a5a04cd", "git_blob_short12": "2e9d5b195559", "sha256_short12": "08104a5fa836", "bytes": 6472, "source_identity_lines": [1, 1], "source_identity": "固定分支该文件的首行"}
source_uses:
  U001: {"source": "ATA", "lines": [563, 567], "data": "AN 宏的具名索引和短路条件", "excerpt_sha256_short12": "69eccd00ad59"}
  U002: {"source": "ATA", "lines": [568, 572], "data": "FPDMA AA 宏的具名索引和短路条件", "excerpt_sha256_short12": "2d964bd06589"}
  U003: {"source": "ATA", "lines": [592, 597], "data": "HIPM 的取字、早退和返回", "excerpt_sha256_short12": "1c9b6e5f0db5"}
  U004: {"source": "ATA", "lines": [599, 604], "data": "DIPM 的取字、早退和返回", "excerpt_sha256_short12": "85999186c40e"}
  U005: {"source": "C265", "lines": [7, 16], "data": "265 的设计署名、实例与发表人", "excerpt_sha256_short12": "3ece9b0f400d"}
  U006: {"source": "K194", "lines": [97, 98], "data": "前一轮回读计数", "excerpt_sha256_short12": "25de6b48847d"}
  U007: {"source": "MAN", "lines": [7, 14], "data": "195 具名作者及发表职责", "excerpt_sha256_short12": "a3d0cbeb21ad"}
  U008: {"source": "MAN", "lines": [332, 341], "data": "195 冻结文件表", "excerpt_sha256_short12": "5f3922c95814"}
  U009: {"source": "R194", "lines": [76, 84], "data": "前一轮独审的采纳、两项原退回和原件入口", "excerpt_sha256_short12": "d0521542d4dd"}
  U010: {"source": "MAIN", "lines": [440, 463], "data": "195 十案与三组汇总", "excerpt_sha256_short12": "b7de197c56a9"}
  U011: {"source": "ATA", "lines": [749, 751], "data": "OR 的具名索引、两个掩码比较及命中返回", "excerpt_sha256_short12": "86f82d734a84"}
  U012: {"source": "ATA", "lines": [756, 760], "data": "支持函数的签名、守卫和位表达式", "excerpt_sha256_short12": "6bce9a96ae08"}
  U013: {"source": "ATA", "lines": [762, 766], "data": "启用函数的签名、守卫和位表达式", "excerpt_sha256_short12": "5f9902c1dd47"}
  U014: {"source": "C265", "lines": [1226, 1226], "data": "265 中 OR、N119、N120 的证据分工", "excerpt_sha256_short12": "027f0c7e658d"}
  U015: {"source": "C265", "lines": [1252, 1254], "data": "历史合同对重复活动用途与直接取数的要求", "excerpt_sha256_short12": "c4270c76ef07"}
  U016: {"source": "MAIN", "lines": [68, 68], "data": "主表 L68 源登记 OR", "excerpt_sha256_short12": "d55db5f10d76"}
  U017: {"source": "ATA", "lines": [749, 751], "data": "具名 COMMAND_SET_3/4 的有序比较、短路和返回真", "excerpt_sha256_short12": "86f82d734a84"}
  U018: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U019: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U020: {"source": "MAIN", "lines": [72, 72], "data": "主表 L72 源登记 supported_definition", "excerpt_sha256_short12": "13909dfcf0dc"}
  U021: {"source": "ATA", "lines": [756, 760], "data": "支持函数声明、自有守卫、COMMAND_SET_3 的位 6", "excerpt_sha256_short12": "6bce9a96ae08"}
  U022: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U023: {"source": "MAIN", "lines": [73, 73], "data": "主表 L73 源登记 enabled_definition", "excerpt_sha256_short12": "22c647331ae8"}
  U024: {"source": "ATA", "lines": [762, 766], "data": "启用函数声明、自有守卫、COMMAND_SET_4 的位 6", "excerpt_sha256_short12": "5f9902c1dd47"}
  U025: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U026: {"source": "FACT", "lines": [53, 53], "data": "事实件 L53 源登记 OR", "excerpt_sha256_short12": "c6aa15df2813"}
  U027: {"source": "ATA", "lines": [749, 751], "data": "具名 COMMAND_SET_3/4 的有序比较、短路和返回真", "excerpt_sha256_short12": "86f82d734a84"}
  U028: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U029: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U030: {"source": "FACT", "lines": [57, 57], "data": "事实件 L57 源登记 supported_definition", "excerpt_sha256_short12": "350751719136"}
  U031: {"source": "ATA", "lines": [756, 760], "data": "支持函数声明、自有守卫、COMMAND_SET_3 的位 6", "excerpt_sha256_short12": "6bce9a96ae08"}
  U032: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U033: {"source": "FACT", "lines": [58, 58], "data": "事实件 L58 源登记 enabled_definition", "excerpt_sha256_short12": "bb47df1fa5f7"}
  U034: {"source": "ATA", "lines": [762, 766], "data": "启用函数声明、自有守卫、COMMAND_SET_4 的位 6", "excerpt_sha256_short12": "5f9902c1dd47"}
  U035: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U036: {"source": "FACT", "lines": [166, 166], "data": "事实件 L166 独立旧图键 OR", "excerpt_sha256_short12": "15bc1273ea0e"}
  U037: {"source": "ATA", "lines": [749, 751], "data": "具名 COMMAND_SET_3/4 的有序比较、短路和返回真", "excerpt_sha256_short12": "86f82d734a84"}
  U038: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U039: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U040: {"source": "DOT", "lines": [48, 48], "data": "DOT L48 源登记 OR", "excerpt_sha256_short12": "c6aa15df2813"}
  U041: {"source": "ATA", "lines": [749, 751], "data": "具名 COMMAND_SET_3/4 的有序比较、短路和返回真", "excerpt_sha256_short12": "86f82d734a84"}
  U042: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U043: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U044: {"source": "DOT", "lines": [74, 74], "data": "DOT L74 独立旧图键 OR", "excerpt_sha256_short12": "712892244202"}
  U045: {"source": "ATA", "lines": [749, 751], "data": "具名 COMMAND_SET_3/4 的有序比较、短路和返回真", "excerpt_sha256_short12": "86f82d734a84"}
  U046: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U047: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U048: {"source": "DEF", "lines": [61, 61], "data": "延期件 L61 源登记 supported_definition", "excerpt_sha256_short12": "350751719136"}
  U049: {"source": "ATA", "lines": [756, 760], "data": "支持函数声明、自有守卫、COMMAND_SET_3 的位 6", "excerpt_sha256_short12": "6bce9a96ae08"}
  U050: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U051: {"source": "DEF", "lines": [62, 62], "data": "延期件 L62 源登记 enabled_definition", "excerpt_sha256_short12": "bb47df1fa5f7"}
  U052: {"source": "ATA", "lines": [762, 766], "data": "启用函数声明、自有守卫、COMMAND_SET_4 的位 6", "excerpt_sha256_short12": "5f9902c1dd47"}
  U053: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U054: {"source": "EVID", "lines": [75, 75], "data": "证据件 L75 源登记 OR", "excerpt_sha256_short12": "1b5c4fb55095"}
  U055: {"source": "ATA", "lines": [749, 751], "data": "具名 COMMAND_SET_3/4 的有序比较、短路和返回真", "excerpt_sha256_short12": "86f82d734a84"}
  U056: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U057: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U058: {"source": "EVID", "lines": [79, 79], "data": "证据件 L79 源登记 supported_definition", "excerpt_sha256_short12": "a0c55f0a4ab6"}
  U059: {"source": "ATA", "lines": [756, 760], "data": "支持函数声明、自有守卫、COMMAND_SET_3 的位 6", "excerpt_sha256_short12": "6bce9a96ae08"}
  U060: {"source": "ATA", "lines": [86, 86], "data": "COMMAND_SET_3 的枚举值 119", "excerpt_sha256_short12": "d1cc3e20eeef"}
  U061: {"source": "EVID", "lines": [80, 80], "data": "证据件 L80 源登记 enabled_definition", "excerpt_sha256_short12": "0fd7162b9f9e"}
  U062: {"source": "ATA", "lines": [762, 766], "data": "启用函数声明、自有守卫、COMMAND_SET_4 的位 6", "excerpt_sha256_short12": "5f9902c1dd47"}
  U063: {"source": "ATA", "lines": [87, 87], "data": "COMMAND_SET_4 的枚举值 120", "excerpt_sha256_short12": "71d322a4f148"}
  U064: {"source": "ATA", "lines": [77, 77], "data": "ATA_ID_CFS_ENABLE_2 的枚举值", "excerpt_sha256_short12": "ef42e907216e"}
  U065: {"source": "ATA", "lines": [86, 87], "data": "两个扩展字的直接赋值", "excerpt_sha256_short12": "465608838a33"}
  U066: {"source": "ATA", "lines": [749, 751], "data": "日志判断的具名比较及命中返回", "excerpt_sha256_short12": "86f82d734a84"}
  U067: {"source": "ATA", "lines": [756, 760], "data": "支持函数的签名、守卫和返回式", "excerpt_sha256_short12": "6bce9a96ae08"}
  U068: {"source": "ATA", "lines": [762, 766], "data": "启用函数的签名、守卫和返回式", "excerpt_sha256_short12": "5f9902c1dd47"}
  U069: {"source": "C265", "lines": [1228, 1235], "data": "六条旧边及有序证据键", "excerpt_sha256_short12": "7ee2ec4c9a80"}
  U070: {"source": "FACT", "lines": [160, 167], "data": "事实图独立的旧键定义", "excerpt_sha256_short12": "97511abf6324"}
  U071: {"source": "DOT", "lines": [68, 76], "data": "DOT 独立的旧键定义", "excerpt_sha256_short12": "81b648944f30"}
  U072: {"source": "FACT", "lines": [180, 185], "data": "事实图六条有向边的完整键序", "excerpt_sha256_short12": "79704f9d85d9"}
  U073: {"source": "DOT", "lines": [87, 92], "data": "DOT 六条有向边的完整键序", "excerpt_sha256_short12": "b734af1c6870"}
  U074: {"source": "FACT", "lines": [64, 64], "data": "195 事实件 graph_fields 原用途及其 URL", "excerpt_sha256_short12": "74bc2f9e347e"}
  U075: {"source": "C265", "lines": [1226, 1235], "data": "旧目标规定的节点、边字段及六对端点", "excerpt_sha256_short12": "5353af4fa610"}
  U076: {"source": "FACT", "lines": [172, 178], "data": "事实图的节点身份与种类", "excerpt_sha256_short12": "6749207129e0"}
  U077: {"source": "DOT", "lines": [78, 84], "data": "DOT 的节点身份与种类", "excerpt_sha256_short12": "2c067de4fb50"}
  U078: {"source": "C265", "lines": [1230, 1230], "data": "规定的有向对和键序", "excerpt_sha256_short12": "054188f97a6f"}
  U079: {"source": "FACT", "lines": [180, 180], "data": "事实件该边及键序", "excerpt_sha256_short12": "4b5b147a1d46"}
  U080: {"source": "DOT", "lines": [87, 87], "data": "DOT 该边及键序", "excerpt_sha256_short12": "e12acb721de2"}
  U081: {"source": "C265", "lines": [1231, 1231], "data": "规定的有向对和键序", "excerpt_sha256_short12": "c618f06707c6"}
  U082: {"source": "FACT", "lines": [181, 181], "data": "事实件该边及键序", "excerpt_sha256_short12": "352dabbd79d5"}
  U083: {"source": "DOT", "lines": [88, 88], "data": "DOT 该边及键序", "excerpt_sha256_short12": "b547a5ec8b9b"}
  U084: {"source": "C265", "lines": [1232, 1232], "data": "规定的有向对和键序", "excerpt_sha256_short12": "96f1d1547980"}
  U085: {"source": "FACT", "lines": [182, 182], "data": "事实件该边及键序", "excerpt_sha256_short12": "8c6d5fb31a5d"}
  U086: {"source": "DOT", "lines": [89, 89], "data": "DOT 该边及键序", "excerpt_sha256_short12": "0407ab0bd1e6"}
  U087: {"source": "C265", "lines": [1233, 1233], "data": "规定的有向对和键序", "excerpt_sha256_short12": "5bf1b7ff17b7"}
  U088: {"source": "FACT", "lines": [183, 183], "data": "事实件该边及键序", "excerpt_sha256_short12": "53d1737df5e9"}
  U089: {"source": "DOT", "lines": [90, 90], "data": "DOT 该边及键序", "excerpt_sha256_short12": "a2287b687b5a"}
  U090: {"source": "C265", "lines": [1234, 1234], "data": "规定的有向对和键序", "excerpt_sha256_short12": "e715b7599aa5"}
  U091: {"source": "FACT", "lines": [184, 184], "data": "事实件该边及键序", "excerpt_sha256_short12": "6fdcead46d8a"}
  U092: {"source": "DOT", "lines": [91, 91], "data": "DOT 该边及键序", "excerpt_sha256_short12": "a2c780b84069"}
  U093: {"source": "C265", "lines": [1235, 1235], "data": "规定的有向对和键序", "excerpt_sha256_short12": "90920b8a12ab"}
  U094: {"source": "FACT", "lines": [185, 185], "data": "事实件该边及键序", "excerpt_sha256_short12": "dad6074cb9f9"}
  U095: {"source": "DOT", "lines": [92, 92], "data": "DOT 该边及键序", "excerpt_sha256_short12": "ffbbdc2d0373"}
  U096: {"source": "C265", "lines": [1226, 1235], "data": "七节点、终点和有向对的原定义", "excerpt_sha256_short12": "5353af4fa610"}
  U097: {"source": "FACT", "lines": [172, 185], "data": "事实图节点种类与边两端", "excerpt_sha256_short12": "10a2fd7c39dc"}
  U098: {"source": "DOT", "lines": [78, 92], "data": "DOT 节点种类与边两端", "excerpt_sha256_short12": "f71f5f024b78"}
  U099: {"source": "ATA", "lines": [39, 39], "data": "数组字数的枚举赋值", "excerpt_sha256_short12": "403488f3820e"}
  U100: {"source": "ATA", "lines": [69, 69], "data": "ATA_ID_SATA_CAPABILITY 的字序号", "excerpt_sha256_short12": "24b97764d959"}
  U101: {"source": "ATA", "lines": [71, 71], "data": "ATA_ID_FEATURE_SUPP 的字序号", "excerpt_sha256_short12": "dd29ab6e0833"}
  U102: {"source": "ATA", "lines": [563, 572], "data": "AN 和 AA 两个宏的两个具名索引及各自末项", "excerpt_sha256_short12": "d6ca7427aa9b"}
  U103: {"source": "ATA", "lines": [592, 604], "data": "两内联函数的签名、守卫及各自返回式", "excerpt_sha256_short12": "e2dd8eda1ecc"}
  U104: {"source": "U16", "lines": [11, 17], "data": "内核从 __u16 建立 u16 别名", "excerpt_sha256_short12": "07fa311185cf"}
  U105: {"source": "UAPI", "lines": [24, 24], "data": "__u16 的 unsigned short 声明", "excerpt_sha256_short12": "d1c87cffe432"}
  U106: {"source": "BOOL", "lines": [46, 46], "data": "bool 的 _Bool 声明", "excerpt_sha256_short12": "476d2340cfe1"}
  U107: {"source": "ATA", "lines": [563, 567], "data": "AN 的两个比较、逻辑与和位 5", "excerpt_sha256_short12": "69eccd00ad59"}
  U108: {"source": "ATA", "lines": [568, 572], "data": "AA 的两个比较、逻辑与和位 2", "excerpt_sha256_short12": "2d964bd06589"}
  U109: {"source": "ATA", "lines": [592, 597], "data": "HIPM 的局部取值、早退与位 9", "excerpt_sha256_short12": "1c9b6e5f0db5"}
  U110: {"source": "ATA", "lines": [599, 604], "data": "DIPM 的局部取值、早退与位 3", "excerpt_sha256_short12": "85999186c40e"}
  U111: {"source": "BOOL", "lines": [46, 46], "data": "两函数所用布尔类型别名", "excerpt_sha256_short12": "476d2340cfe1"}
  U112: {"source": "C265", "lines": [1205, 1211], "data": "前一合同的两路独立取数、带类型比较和分组汇总", "excerpt_sha256_short12": "dbbddbf74e36"}
  U113: {"source": "ATA", "lines": [563, 572], "data": "交叉读特性字的两个源表达式", "excerpt_sha256_short12": "d6ca7427aa9b"}
  U114: {"source": "ATA", "lines": [592, 604], "data": "各用一个局部识别字的两个定义", "excerpt_sha256_short12": "e2dd8eda1ecc"}
  U115: {"source": "ATA", "lines": [69, 69], "data": "能力字枚举", "excerpt_sha256_short12": "24b97764d959"}
  U116: {"source": "ATA", "lines": [71, 71], "data": "特性字枚举", "excerpt_sha256_short12": "dd29ab6e0833"}
  U117: {"source": "ATA", "lines": [563, 572], "data": "宏中能力字筛选和特性字末项", "excerpt_sha256_short12": "d6ca7427aa9b"}
  U118: {"source": "ATA", "lines": [592, 604], "data": "两个函数分别使用的字和功能位", "excerpt_sha256_short12": "e2dd8eda1ecc"}
  U119: {"source": "C265", "lines": [1180, 1193], "data": "195 题域的三个字和十个输入", "excerpt_sha256_short12": "baf1be271313"}
  U120: {"source": "ATA", "lines": [563, 572], "data": "AN 与 AA 两个宏的定义", "excerpt_sha256_short12": "d6ca7427aa9b"}
  U121: {"source": "ATA", "lines": [592, 604], "data": "HIPM 与 DIPM 两个内联定义", "excerpt_sha256_short12": "e2dd8eda1ecc"}
  U122: {"source": "CORE", "lines": [385, 395], "data": "固定 C 源内带双斜杠的 AN 引用及上下文", "excerpt_sha256_short12": "21c69d141a46"}
  U123: {"source": "P8", "lines": [40, 55], "data": "以技术增量确定批量的项目约定", "excerpt_sha256_short12": "308fa5382e1b"}
  U124: {"source": "P3", "lines": [22, 32], "data": "定义体、引文和强制锚点规定", "excerpt_sha256_short12": "9b2b2a2f6711"}
  U125: {"source": "P3", "lines": [55, 65], "data": "P6 的实测与计数规定", "excerpt_sha256_short12": "f3b00d9d6555"}
  U126: {"source": "ATA", "lines": [564, 566], "data": "AN 宏内两个具名索引、排除的值及末项位 5", "excerpt_sha256_short12": "4eb218c82a6d"}
  U127: {"source": "ATA", "lines": [569, 571], "data": "AA 宏内两个具名索引、排除的值及末项位 2", "excerpt_sha256_short12": "737bdb1e0f1c"}
  U128: {"source": "ATA", "lines": [593, 596], "data": "HIPM 取具名字、早退及返回式中的位 9", "excerpt_sha256_short12": "6debab2b258b"}
  U129: {"source": "ATA", "lines": [600, 603], "data": "DIPM 取具名字、早退及返回式中的位 3", "excerpt_sha256_short12": "dbc8f0640984"}
  U130: {"source": "ATA", "lines": [563, 572], "data": "两个跨字宏的依赖", "excerpt_sha256_short12": "d6ca7427aa9b"}
  U131: {"source": "ATA", "lines": [592, 604], "data": "两个单字函数的依赖", "excerpt_sha256_short12": "e2dd8eda1ecc"}
  U132: {"source": "ATA", "lines": [69, 69], "data": "N76 的枚举行", "excerpt_sha256_short12": "24b97764d959"}
  U133: {"source": "ATA", "lines": [71, 71], "data": "N78 的枚举行", "excerpt_sha256_short12": "dd29ab6e0833"}
  U134: {"source": "ATA", "lines": [563, 567], "data": "AN 的具名比较和末项定义", "excerpt_sha256_short12": "69eccd00ad59"}
  U135: {"source": "ATA", "lines": [568, 572], "data": "AA 的具名比较和末项定义", "excerpt_sha256_short12": "2d964bd06589"}
  U136: {"source": "ATA", "lines": [592, 597], "data": "HIPM 的完整定义", "excerpt_sha256_short12": "1c9b6e5f0db5"}
  U137: {"source": "ATA", "lines": [599, 604], "data": "DIPM 的完整定义", "excerpt_sha256_short12": "85999186c40e"}
  U138: {"source": "C265", "lines": [1237, 1237], "data": "两件图冻结后的来源、实例与字段回读取法", "excerpt_sha256_short12": "9e75b17eadf2"}
  U139: {"source": "C265", "lines": [1241, 1254], "data": "逐件元数据、文件职责、取数和冻结顺序", "excerpt_sha256_short12": "5a28f1ed53ee"}
  U140: {"source": "C265", "lines": [1252, 1254], "data": "逐条来源登记与冻结成品核验", "excerpt_sha256_short12": "c4270c76ef07"}
  U141: {"source": "P2", "lines": [30, 63], "data": "交付结构、出处与事实纪律", "excerpt_sha256_short12": "a34bbab1529a"}
  U142: {"source": "C265", "lines": [1252, 1254], "data": "成品逐用途与每组明细复读约定", "excerpt_sha256_short12": "c4270c76ef07"}
  U143: {"source": "EVID", "lines": [865, 867], "data": "前一证据件含有嵌套方括号的正文链接", "excerpt_sha256_short12": "c434543c54ba"}
  U144: {"source": "DEF", "lines": [150, 154], "data": "195 冻结账和自己的 D00", "excerpt_sha256_short12": "4a9d0c173f9d"}
  U145: {"source": "DEF", "lines": [155, 183], "data": "28 个旧闭项的全 ID、来源和重开条件", "excerpt_sha256_short12": "9930c0e586ea"}
  U146: {"source": "DEF", "lines": [184, 186], "data": "两项 R194 在作者处的原状态和判闭入口", "excerpt_sha256_short12": "b5c1b468a5b2"}
  U147: {"source": "DEF", "lines": [188, 231], "data": "44 个继承技术项的逐条记录", "excerpt_sha256_short12": "03138b4c494f"}
  U148: {"source": "DEF", "lines": [230, 233], "data": "U193-01、U194-01、U195-01 的具体重开条件", "excerpt_sha256_short12": "2653f16895e7"}
  U149: {"source": "P4", "lines": [30, 75], "data": "延期事项与后继接续的登记原则", "excerpt_sha256_short12": "5125dcc66fe7"}
  U150: {"source": "P0", "lines": [604, 608], "data": "工作令 §31 的分工、单写及五批停点", "excerpt_sha256_short12": "7ef89501966c"}
  U151: {"source": "C265", "lines": [1260, 1261], "data": "当前窗口范围、计数和 196 作者前的停点", "excerpt_sha256_short12": "bdd515118894"}
  U152: {"source": "P6", "lines": [24, 42], "data": "裁定与后继合同同轮发表", "excerpt_sha256_short12": "5597a0163dd9"}
  U153: {"source": "FL_time", "lines": [32, 32], "data": "flags 的 time 原句", "excerpt_sha256_short12": "eaff0a1510e6"}
  U154: {"source": "PA_time", "lines": [79, 79], "data": "panic 的 time 原句", "excerpt_sha256_short12": "fbc05cdd7f27"}
  U155: {"source": "FL_historical", "lines": [32, 32], "data": "flags 的 historical 原句", "excerpt_sha256_short12": "7d1829eaf4fa"}
  U156: {"source": "PA_historical", "lines": [79, 79], "data": "panic 的 historical 原句", "excerpt_sha256_short12": "274d8814828a"}
  U157: {"source": "FL_direct", "lines": [32, 32], "data": "flags 的 direct 原句", "excerpt_sha256_short12": "eaff0a1510e6"}
  U158: {"source": "PA_direct", "lines": [79, 79], "data": "panic 的 direct 原句", "excerpt_sha256_short12": "fbc05cdd7f27"}
  U159: {"source": "P3", "lines": [34, 46], "data": "读取渠道及分支自检", "excerpt_sha256_short12": "c2afdeae4873"}
  U160: {"source": "P3", "lines": [77, 88], "data": "P9 机械闸门和金丝雀判据", "excerpt_sha256_short12": "ad8349798a33"}
  U161: {"source": "P0", "lines": [604, 608], "data": "本人实读与恢复派单的工作令原条", "excerpt_sha256_short12": "7ef89501966c"}
  U162: {"source": "C265", "lines": [1261, 1264], "data": "首 G00、作者 G04、单写和角色回避", "excerpt_sha256_short12": "86e816cc26a3"}
  U163: {"source": "P3", "lines": [77, 89], "data": "完整本地 P9 项目及协议边界", "excerpt_sha256_short12": "0d50431b7408"}
  U164: {"source": "P7", "lines": [40, 79], "data": "暂态写入后的实效检查与受限恢复", "excerpt_sha256_short12": "35b0166b5fe3"}
  U165: {"source": "P0", "lines": [604, 607], "data": "作者停笔、独审回避和主线单写", "excerpt_sha256_short12": "0f80b00e26a7"}
  U166: {"source": "C265", "lines": [1264, 1266], "data": "上一合同的交付和阶段 2 边界", "excerpt_sha256_short12": "10a54e9d5c43"}
  U167: {"source": "P0", "lines": [1, 610], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "3d56f6e2130f"}
  U168: {"source": "P1", "lines": [1, 52], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "516b4105df75"}
  U169: {"source": "P2", "lines": [1, 63], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "bbc62773eaaa"}
  U170: {"source": "P3", "lines": [1, 117], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "f0a362ae8ab0"}
  U171: {"source": "P4", "lines": [1, 108], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "e3062183b01a"}
  U172: {"source": "P5", "lines": [1, 41], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "94253b9f957c"}
  U173: {"source": "P6", "lines": [1, 45], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "e4bf5f781f33"}
  U174: {"source": "P7", "lines": [1, 79], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "d6a5dc433136"}
  U175: {"source": "P8", "lines": [1, 68], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "2f069e837465"}
  U176: {"source": "P9", "lines": [1, 58], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "2282c81dfd21"}
  U177: {"source": "P10", "lines": [1, 65], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "c6459bcf069f"}
  U178: {"source": "P11", "lines": [1, 68], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "c23060e89c37"}
  U179: {"source": "P12", "lines": [1, 140], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "1699fce064a2"}
  U180: {"source": "P13", "lines": [1, 59], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "7989179be5e1"}
  U181: {"source": "P14", "lines": [1, 67], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "99e7ca5161e1"}
  U182: {"source": "P15", "lines": [1, 122], "data": "本人实读项目规范的规定范围", "selection_sha256_short12": "c443b51efa45"}
---

# 266 号合同　SATA 识别字对四种能力判断的影响

第 196 批暂停在作者派单前。同一份 ATA IDENTIFY 数据交给 AN、FPDMA AA、HIPM 和 DIPM 四个定义时，哪个字决定是否继续，哪个字提供功能位？其中两个宏先检查一个字、再取另一个字，两个内联函数各自检查本函数读取的字。未来作者用八组普通值比较两种写法，并在交付中补正 195 的来源登记和图计数。[AN 宏的具名索引和短路条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L567) · [FPDMA AA 宏的具名索引和短路条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L568-L572) · [HIPM 的取字、早退和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L597) · [DIPM 的取字、早退和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L599-L604)

## 195 的裁定与停点

目前已回读 191–194，共 **4/5**。X15 已采纳 195 的技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 和正式裁定 `RETURN_DOCUMENTATION`。195 作者为 `MYOS2-LEAD-002-CODEX-EXEC-55`，实例 `01a26fe9-6bf9-7d92-a158-51e536c09183`，可见配置 `gpt-6.2-sol / max`。其六件在 exec@`5609a30d6b6b`，唯一父为 `1c334a46913b`。父树原有的 2,494 个非树项均逐项保留，新树增加六件，共 311,999 字节。作者本人在上海时间 23:25:23 完成 G04 并停笔，原证摘要为 `bbbd2e3bc68e`。[265 的设计署名、实例与发表人](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L7-L16) · [前一轮回读计数](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-protocol-classification194-reviewed-ata-diagnostic-capabilities195.md#L97-L98) · [195 具名作者及发表职责](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md#L7-L14) · [195 冻结文件表](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md#L332-L341) · [195 执行提交、父与新增文件](https://github.com/08822407d/MyOS2/commit/5609a30d6b6b) · [195 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7674952636)

独审 `MYOS2-LEAD-002-CODEX-REVIEW-195`，实例 `01a27003-8a57-7c43-a6d6-c8528b55a03d`，可见配置 `gpt-6.2-astra / max`。独审核回十案两路 90 项、三组汇总、两图、五个引文窗及作者和独审各自的 P6 5/5/0，分签 R194-01、R194-02 已闭，退回 R195-01、R195-02。独审原件 33,689 字节、224 个 LF 行，SHA-256 短 12 为 `8a29c2de3e27`。其 L8–14 给出具名身份，L85–107 载裁定及 D00 等字段，L194–204 分别签闭旧项，L208–218 给出 R195-01，L220 给出 R195-02，L222 结账，L224 签署。恢复后的作者从 266 实际发表提交重取同轮裁定、合同与检查点，按原件字节和摘要定位嵌入位置，另核 X15 的采纳文字。[前一轮独审的采纳、两项原退回和原件入口](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md#L76-L84) · [195 十案与三组汇总](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L440-L463) · [195 独审与 X15 同轮采纳](reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md)

## R195-01　十四处活动来源登记

完整 ID 为 `CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01`。从 195 固定五件逐行解出下表。六笔 `OR` 都写了 W119、W120，原函数窗给出两个具名索引，先左后右各以 `0xC008` 取掩码、比较 `0x4008`，短路或命中后返回真。四笔 `supported_definition`、四笔 `enabled_definition` 各写了 W119 或 W120，原函数窗给出形参、返回类型、自己的守卫和相应具名索引的位 6。对应字号由枚举赋值给出。两个图键属于独立的原登记，和同件头部各算一笔。[OR 的具名索引、两个掩码比较及命中返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [支持函数的签名、守卫和位表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) · [启用函数的签名、守卫和位表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) · [265 中 OR、N119、N120 的证据分工](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226) · [历史合同对重复活动用途与直接取数的要求](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1252-L1254)

| 序号 | 五件中的原位置与实际用途 | 现有函数窗能给出的内容 | 同笔声明具体字号时所需的直接来源 |
| --- | --- | --- | --- |
| 1 | [主表 L68 源登记 OR](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L68) | [具名 COMMAND_SET_3/4 的有序比较、短路和返回真](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 2 | [主表 L72 源登记 supported_definition](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L72) | [支持函数声明、自有守卫、COMMAND_SET_3 的位 6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) |
| 3 | [主表 L73 源登记 enabled_definition](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L73) | [启用函数声明、自有守卫、COMMAND_SET_4 的位 6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) | [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 4 | [事实件 L53 源登记 OR](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L53) | [具名 COMMAND_SET_3/4 的有序比较、短路和返回真](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 5 | [事实件 L57 源登记 supported_definition](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L57) | [支持函数声明、自有守卫、COMMAND_SET_3 的位 6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) |
| 6 | [事实件 L58 源登记 enabled_definition](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L58) | [启用函数声明、自有守卫、COMMAND_SET_4 的位 6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) | [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 7 | [事实件 L166 独立旧图键 OR](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L166) | [具名 COMMAND_SET_3/4 的有序比较、短路和返回真](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 8 | [DOT L48 源登记 OR](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L48) | [具名 COMMAND_SET_3/4 的有序比较、短路和返回真](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 9 | [DOT L74 独立旧图键 OR](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L74) | [具名 COMMAND_SET_3/4 的有序比较、短路和返回真](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 10 | [延期件 L61 源登记 supported_definition](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L61) | [支持函数声明、自有守卫、COMMAND_SET_3 的位 6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) |
| 11 | [延期件 L62 源登记 enabled_definition](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L62) | [启用函数声明、自有守卫、COMMAND_SET_4 的位 6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) | [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 12 | [证据件 L75 源登记 OR](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L75) | [具名 COMMAND_SET_3/4 的有序比较、短路和返回真](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) · [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |
| 13 | [证据件 L79 源登记 supported_definition](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L79) | [支持函数声明、自有守卫、COMMAND_SET_3 的位 6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) | [COMMAND_SET_3 的枚举值 119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86) |
| 14 | [证据件 L80 源登记 enabled_definition](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L80) | [启用函数声明、自有守卫、COMMAND_SET_4 的位 6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766) | [COMMAND_SET_4 的枚举值 120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L87) |

196 在对应五件各写属于本件的具名补正。每笔给出 195 原文件、物理行、原键、原用途原文、原 URL 及该 URL 实际给出的字段，并在同笔列出新用途和它自己的直接取数入口。事实及 DOT 分别为历史 `OR` 图键保留一笔，可用明确的历史命名空间与本题的图键区分。新用途只写具名索引时，文字限定到函数窗。新用途含 W119 或 W120 时，同时列本函数窗及该字的枚举行。新用途若再给守卫字的具体字号，也就地登记该字号的来源。源文件内其他枚举键可供复用，须能从这一笔沿明确有序的键直接取回。[ATA_ID_CFS_ENABLE_2 的枚举值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L77) · [两个扩展字的直接赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86-L87) · [日志判断的具名比较及命中返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [支持函数的签名、守卫和返回式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L760) · [启用函数的签名、守卫和返回式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L762-L766)

**独立判闭条件。** 独审从 14 笔新登记逐笔进入，重取原行和旧目标，再依新用途逐项复得所述符号、条件、比较次序、位掩码、返回式及所声明的字号。两图的旧 `OR` 各自从相应旧键核回，逐条比较 265 六条边规定的证据键顺序与两份 195 图中保存的序列。登记每笔所消费的物理区间、提取值及差异，核成五件分布 3、4、2、2、3 和类别 6、4、4 后，由独审单签此项。195 原件留在原提交。[六条旧边及有序证据键](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1228-L1235) · [事实图独立的旧键定义](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L160-L167) · [DOT 独立的旧键定义](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L68-L76) · [事实图六条有向边的完整键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L180-L185) · [DOT 六条有向边的完整键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L87-L92)

## R195-02　图计数的对象

完整 ID 为 `CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02`。195 事实件 L64 把来源用途写作“七节点、六个端点及每条边的完整键顺序”。196 事实件为这一笔单列补正，原行、旧目标、下表的两种冻结图和新措辞都从本笔可达。对 `source,target` 保留顺序，以有向边计数时明确写“六条有向边”，以节点集合计数时给出选取字段和去重规则。[195 事实件 graph_fields 原用途及其 URL](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L64) · [旧目标规定的节点、边字段及六对端点](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226-L1235) · [事实图的节点身份与种类](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L172-L178) · [DOT 的节点身份与种类](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L78-L84)

| source | target | 265 边表 | 195 事实图 | 195 DOT |
| --- | --- | --- | --- | --- |
| gate | closed | [规定的有向对和键序](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1230) | [事实件该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L180) | [DOT 该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L87) |
| gate | w119 | [规定的有向对和键序](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1231) | [事实件该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L181) | [DOT 该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L88) |
| w119 | hit119 | [规定的有向对和键序](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1232) | [事实件该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L182) | [DOT 该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L89) |
| w119 | w120 | [规定的有向对和键序](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1233) | [事实件该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L183) | [DOT 该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L90) |
| w120 | hit120 | [规定的有向对和键序](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1234) | [事实件该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L184) | [DOT 该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L91) |
| w120 | miss | [规定的有向对和键序](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1235) | [事实件该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L185) | [DOT 该边及键序](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L92) |

**独立判闭条件。** 独审只从这笔补正依次回取 L64、原合同和两图，逐对比较上表的 source 与 target、顺序及旧记录承诺的键序。六个有序对各出现一次，逐边取两端共十二次。source 去重为 gate、w119、w120 三个。target 去重为 closed、w119、hit119、w120、hit120、miss 六个。两侧并集七个。按两图节点种类，终止节点为 closed、hit119、hit120、miss 四个。独审记录从三份边表实际提取的端点对、各集合和计数，检查补正文字点明实际所计对象，单签 R195-02。该签闭独立于 14 笔字号登记。[七节点、终点和有向对的原定义](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226-L1235) · [事实图节点种类与边两端](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L172-L185) · [DOT 节点种类与边两端](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L78-L92)

## 196 的普通值题域

本题为源定义间的比较。固定源码有两个宏 `ata_id_has_atapi_AN`、`ata_id_has_fpdma_aa`，以及两个接收 `const u16 *`、返回 `bool` 的函数 `ata_id_has_hipm`、`ata_id_has_dipm`。下文简称 AN、AA、HIPM、DIPM。完整数组为 256 个不可变的无符号 16 位普通值，题面以四位大写十六进制给值，其余字为零。W76 对应 `ATA_ID_SATA_CAPABILITY`，W78 对应 `ATA_ID_FEATURE_SUPP`。作者从各自枚举和四个定义建立映射。[数组字数的枚举赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L39) · [ATA_ID_SATA_CAPABILITY 的字序号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L69) · [ATA_ID_FEATURE_SUPP 的字序号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L71) · [AN 和 AA 两个宏的两个具名索引及各自末项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L572) · [两内联函数的签名、守卫及各自返回式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L604) · [内核从 __u16 建立 u16 别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L17) · [__u16 的 unsigned short 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L24) · [bool 的 _Bool 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46)

| 案号 | W76 | W78 |
| --- | --- | --- |
| S01 | `0000` | `002C` |
| S02 | `FFFF` | `002C` |
| S03 | `0200` | `0000` |
| S04 | `0200` | `FFFF` |
| S05 | `0200` | `0020` |
| S06 | `0001` | `000C` |
| S07 | `0200` | `002C` |
| S08 | `8201` | `802C` |

每案交十项，按 `valid76,valid78,an_mask,an,aa_mask,aa,hipm_mask,hipm,dipm_mask,dipm` 排列。前两项是布尔，对每个题字分别按既不为 0 也不为 0xffff 的口径分类。四个掩码列是对应定义末项实际求值时的整数，提前返回或短路使该末项未求值时记 YAML `null`。`an,aa` 记逻辑与表达式的整数 0 或 1。`hipm,dipm` 记经函数返回类型转换所得的布尔值。AN、AA 分别从自己的第一个比较进入，HIPM、DIPM 各自从自己的局部字进入。两列有效性分类供对照，每个定义实际使用的字和顺序从源码读取。[AN 的两个比较、逻辑与和位 5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L567) · [AA 的两个比较、逻辑与和位 2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L568-L572) · [HIPM 的局部取值、早退与位 9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L597) · [DIPM 的局部取值、早退与位 3](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L599-L604) · [两函数所用布尔类型别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46)

A 路从合同题值装入普通数组，依四个定义的具名索引、比较、短路、位掩码及结果类型取值。B 路重新读题值，用 `1…65534` 的闭区间判该字有效，用整除与取余取相应一位，按该位的权恢复原整数掩码，再按各定义的依赖字重建十项。两路各自保留八行。按案号逐项类型敏感比较 80 个输出，同时保留最终交付的第三组八行。每行都能独立定位本案两列输入及十项输出。每组各自重数八项 `cases,valid76_true,valid78_true,an_one,aa_one,hipm_true,dipm_true,cross_word_mask_reads`。末项是本组逐行统计 AN 与 AA 两个末项的实际求值次数，每次各计一，等于这两列非空掩码 项总数。另核它与本组 valid76 真数的两倍相等。主表和事实件中每笔汇总各自直达本组八行明细和该笔汇总，重数时同时列案号或逐案贡献。[前一合同的两路独立取数、带类型比较和分组汇总](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1205-L1211) · [交叉读特性字的两个源表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L572) · [各用一个局部识别字的两个定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L604)

用 S01、S02、S07 比较相同 W78 配上零、全一和普通 W76 的影响。S03、S04、S05、S07 在同一 W76 下比较 W78 两个特殊值和两种普通值。S05、S06 并列注明四个末项各自取位及短路状态，S07、S08 比较这四个指定位以外的位变化。报告给出每个结论所属的定义、题值及明细。宏对另一个字的条件与函数对本字的有效性判断分别取证。[能力字枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L69) · [特性字枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L71) · [宏中能力字筛选和特性字末项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L572) · [两个函数分别使用的字和功能位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L604)

查重取固定 lead@`8ee2bf4e7572` 的本主线目录与 exec@`5609a30d6b6b` 的本执行工单结果目录。Markdown/YAML/DOT 件数分别为 821/3/0、599/391/187。按 AN、AA、HIPM、DIPM 的四个完整标识符，区分大小写，左右边界为 ASCII 字母、数字、下划线之外或行界，每词每个 LF 行至多计一次，两组均得 0/0/0/0。time@`a039d9803ade` 的 `mykernel/` 有 205 个 C 文件、632 个头文件，得到 2/1/1/1 行，含四个定义和一处以双斜杠开头的 AN 引用。未来作者以这三个固定集合核回查重数字、文件和行类。195 的技术对象是 W86、W119、W120 上的三种诊断判断。这里比较 W76 与 W78 作为守卫字和功能位来源的不同作用。[195 题域的三个字和十个输入](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1180-L1193) · [AN 与 AA 两个宏的定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L572) · [HIPM 与 DIPM 两个内联定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L604) · [固定 C 源内带双斜杠的 AN 引用及上下文](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L385-L395) · [以技术增量确定批量的项目约定](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L40-L55)

## 引文和两份依赖图

四个正式 P2 窗都在各符号的定义体内。每个正式标签后紧跟该窗原字节，保留 TAB、续行反斜杠及末 LF。正文只写本窗直接支持的符号和位操作。具体字号由对应枚举另行给出。设计 P6 为 0/0/0，作者与独审分别从实际成品重取四窗。[定义体、引文和强制锚点规定](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) · [P6 的实测与计数规定](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65)

| 窗 | 具名定义 | 源窗及直接断言 | 字节/TAB/LF | SHA-256 短 12 |
| --- | --- | --- | ---: | --- |
| Q1 | `ata_id_has_atapi_AN` | [AN 宏内两个具名索引、排除的值及末项位 5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L564-L566) | 149/17/3 | `4eb218c82a6d` |
| Q2 | `ata_id_has_fpdma_aa` | [AA 宏内两个具名索引、排除的值及末项位 2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L569-L571) | 149/17/3 | `737bdb1e0f1c` |
| Q3 | `ata_id_has_hipm` | [HIPM 取具名字、早退及返回式中的位 9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L593-L596) | 115/9/4 | `6debab2b258b` |
| Q4 | `ata_id_has_dipm` | [DIPM 取具名字、早退及返回式中的位 3](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L600-L603) | 112/9/4 | `dbc8f0640984` |

事实 YAML 与 DOT 各自冻结同一张**输入依赖图**。六节点分别为 `w76,w78,an,aa,hipm,dipm`，两输入节点各表示一个识别字，四结果节点各表示一个定义。每条边登记这个字在该定义中的用途。两条入边汇入同一宏时，二者共同决定一个结果。节点有 `id,label,kind`，边有 `id,source,target,role,word_use,mask_use,read_case_ids,mask_case_ids,evidence_keys`。`read_case_ids` 列该字在该定义中被读取的案，`mask_case_ids` 列该字在这条边上被用于末项位掩码的案。只作守卫的边在后一字段给空数组，所有案集依 S01–S08 原序。`word_use,mask_use` 分别给条件和末项表达式的具名语义。只作守卫时把无末项写清。keys 按下表有序保存。[两个跨字宏的依赖](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L572) · [两个单字函数的依赖](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L604)

| 有向边 | role | 有序证据键 |
| --- | --- | --- |
| w76 → an | guard | INPUT, N76, AN |
| w78 → an | gated_mask | INPUT, N76, N78, AN |
| w76 → aa | guard | INPUT, N76, AA |
| w78 → aa | gated_mask | INPUT, N76, N78, AA |
| w76 → hipm | local_guard_and_mask | INPUT, N76, HIPM |
| w78 → dipm | local_guard_and_mask | INPUT, N78, DIPM |

两图的 `INPUT` 均从 **266 实际发表提交** 的 S01–S08 八行取原题值。`N76,N78` 各自只登记对应枚举的准确字号。`AN,AA,HIPM,DIPM` 各登记定义内的具名索引、条件、末项和求值形式。在一笔用途里同时给数字和表达式时，连接相应枚举及定义，两图在本件各自可解。证据头从两个冻结成品分别取 Git Blob、SHA-256 短 12、字节数、键行、节点行及边行。以 S01 和 S04 从原输入重建该案在六条边上的两个成员资格，并从两图逐边核真实端点、用途、案集、键序及最终四个结果。案例又引用相应组的原结果行和固定定义。[N76 的枚举行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L69) · [N78 的枚举行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L71) · [AN 的具名比较和末项定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L563-L567) · [AA 的具名比较和末项定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L568-L572) · [HIPM 的完整定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L592-L597) · [DIPM 的完整定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L599-L604) · [两件图冻结后的来源、实例与字段回读取法](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1237)

## 恢复后的交付与验收

预定结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/`。本次只形成该合同。目录尚未创建，作者、独审均为 `UNASSIGNED`，首次作者 G00 为 `NOT_TAKEN`。未来六件按下表验收。[逐件元数据、文件职责、取数和冻结顺序](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1241-L1254)

| 文件 | 交付内容 |
| --- | --- |
| `facts-and-boundaries.yaml` | 八案题值、两路及最终组的八行十字段和各自八项重数、依赖图。本件四笔 R195-01、独立的 R195-02 及旧图证据。 |
| `kernel-ata-sata-feature-validity-paths.dot` | 完整依赖图，逐边案集及本件来源键。头部和旧图键两笔 R195-01 分别可取。 |
| `kernel-ata-sata-feature-validity.md` | 四定义的取字、短路与类型，八案和三笔汇总各自的明细链接，成组比较，本件三笔 R195-01。 |
| `evidence.md` | 四个原窗，两份图的固定版本、S01 与 S04 逐边回读，本件三笔 R195-01。 |
| `deferred-findings.yaml` | 逐 ID 的旧条目、签闭或待补状态和重开条件，R195 两项的独立判闭入口，本件两笔 R195-01。 |
| `MANIFEST.md` | 末件核回其余五件实际 Git Blob、SHA-256 短 12 与字节数，导航到三组明细、汇总、双图和两项文档补正，实填 P1/P6、金丝雀和检查词。 |

每件自行登记实际消费的来源版本、署名与实例行、每笔用途的物理行、原字段和直接能取得的数据。数字、枚举、函数体、题值、实际签署和计算明细分别向各自原处取证。补正或汇总在多件或同件多个位置出现时，逐笔登记。每次引用的行组能完整支持该次所称的数据。196 的证据登记沿用各历史项完整 ID。署名成果记录角色、实例、可见配置、后台认证、发表人、日期时区、固定基线、阶段、证据类别、状态及待证。[逐条来源登记与冻结成品核验](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1252-L1254) · [交付结构、出处与事实纪律](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/conventions.md#L30-L63)

事实件、DOT 先冻结，再取原始字节补两图版本、主表和证据，最后冻结索引。作者与独审分别从六件实际字节解析各 Markdown 头部闭合以后的完整 CommonMark 正文，登记解析器、正文物理行段、重复 URL 的每次使用与链接次数，按文件位置解析相对链接，涵盖表格及带内层方括号的标签。逐用途比对标签、承诺数据和来源范围。对 YAML 和 DOT 各自核结构、键定义及每条边字段，独立从三组各自的全部明细重数，逐案辨认布尔、整数和 null。私有自检保留两路输入、原行、结果差异、两项补正与冻结后反查账。[成品逐用途与每组明细复读约定](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1252-L1254) · [前一证据件含有嵌套方括号的正文链接](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/evidence.md#L865-L867)

195 作者冻结账为 28 个文档已闭、2 个待签、45 个技术待证。195 具名独审分别签闭两条 194 文档，另开两条 195 文档，故 196 的起始账为 **30 已闭、2 待补、45 技术待证**。沿 195 延期件承接 28 条旧闭项、2 条旧待签及各自的本轮裁定、44 条继承技术待证及 U195-01。恢复后的作者如完成本题，新增 `MyOS2:196:U196-01`，针对四个识别字判断在某次实际消费中的取字与结果。重开需有同一设备时点的两个识别字、与固定源码可配对的装入对象或展开处、相关定义在该次消费的既有记录与结果，并有相应分析权限。这些既有记录归入相应定义，仅有源码或独立普通值时沿用待证。未来作者冻结账预计为 **30/2/46**，两项 195 文档由其后独审分别裁定。[195 冻结账和自己的 D00](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L150-L154) · [28 个旧闭项的全 ID、来源和重开条件](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L155-L183) · [两项 R194 在作者处的原状态和判闭入口](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L184-L186) · [44 个继承技术项的逐条记录](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L188-L231) · [U193-01、U194-01、U195-01 的具体重开条件](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L230-L233) · [195 同轮具名裁定与收支](reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md) · [延期事项与后继接续的登记原则](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L30-L75)

## 五批暂停及恢复入口

X15 独家协调、核验、采纳及发表。本窗只含 191–195。X15 同轮发表 195 具名裁定与采纳、266 和检查点，在 PR17 发令并由 PR16 导航。两项实际 lead G04 回读通过才计 **5/5**。历史首次设计数 C12=9、C13=1、X14=22，X15 在本设计冻结时为 4，届时为 5。196 同轮正项为 `TASK_RELEASE`、`FIVE_BATCH_HOLD`。执行状态为 `HOLD_UNTIL_OWNER_RESUMES`。Owner 下一次明确恢复后，由 X15 另行绑定作者。发令检查旧 EXEC-55 的 195 唯一原回执及未派作者的 196 交付标记零命中。[工作令 §31 的分工、单写及五批停点](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L604-L608) · [当前窗口范围、计数和 196 作者前的停点](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1260-L1261) · [裁定与后继合同同轮发表](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L24-L42) · [195 作者原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7674952636)

本席于上海时间 23:44:53–23:45:06 以 GitHub GET 重取四个完整 ref 与对应提交、树，lead/exec/time/direct master 的短 12 依次为 `8ee2bf4e7572`、`5609a30d6b6b`、`a039d9803ade`、`265f8a5a04cd`。本人对照固定 Contents 和 Git 的 265 同轮三件及 195 六件。PR16 Open/Ready、PR17 Open/Draft，顶评／评审／行评各为 32/1/0、392/30/0，三类均翻至空页。time 与历史 source-master@`e8e60cd19540` 的 flags、panic 原句各在本侧唯一、对侧零。实时 direct master 在这两处与 time 同 Blob，实时 P9.7 排他条件未成立。[PR16](https://github.com/08822407d/MyOS2/pull/16) · [PR17](https://github.com/08822407d/MyOS2/pull/17) · [flags 的 time 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L32) · [panic 的 time 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [flags 的 historical 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L32) · [panic 的 historical 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [flags 的 direct 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L32) · [panic 的 direct 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) · [读取渠道及分支自检](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L46) · [P9 机械闸门和金丝雀判据](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L88)

Owner 恢复、X15 实际派单后，作者本人先按 §31 读现行 MyOS2 16 项规范、工作令 L1–610、项目采用的 MA 1.1-r10.359 共用 01–14、16 全文及接收配套、Mne 指定局部与本席材料，存独立读账。MyOS2 的采用口径沿用正式项目决定，MA 本项目的 r11.373 有自己的适用范围。首次 G00 重新取四完整 ref 和提交对象、两 PR 正文及三类讨论至空页、唯一发令、五批暂停及 Owner 恢复依据、单写权、实际绑定作者交付标记零命中。重取 266 发表提交的同轮三件和 195 六件，核 exec 的预期唯一父 `5609a30d6b6b`、其 2,500 个非树项和空 196 结果路径。将实际作者实例、唯一新标记、观察时间记入新派单。[本人实读与恢复派单的工作令原条](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L604-L608) · [首 G00、作者 G04、单写和角色回避](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1261-L1264) · [195 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7674532586) · [195 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7674534571)

执行时适用项目协议 P1–P13，索引实填 `read_channel,branch_canary_quotes,startup_selfcheck_quote,self_check`。G01–G03 通过后交冻结六件、自检与交回单，X15 单写核父树保留、唯一新增范围，再用 `force=false` 发表。写入暂态依 63 核查远端实际效果再有限重试。作者本人 G04 从实际提交、活动与固定 Contents、API Blob、保存原件、两 PR 全部分页、唯一回执重取后交 `READY_FOR_MAINLINE_REVIEW / STOP_WRITING`。196 作者与独审均在本窗之外，恢复后的独审应为另一个实例，并回避本合同设计与结果撰写。未来作者用 `gpt-6.2-sol / max`，独审用 `gpt-6.2-astra / max`，各自记录实际可见配置。195 的设计工作仅用了固定文本、原始字节、Git/GitHub 读取及自建数据检查。全量本地 P9、项目程序和脚本、预处理、编译链接、Graphviz、VM、设备 I/O、安全测试与项目运行全部 `NOT_RUN`。[完整本地 P9 项目及协议边界](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L89) · [暂态写入后的实效检查与受限恢复](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L79) · [作者停笔、独审回避和主线单写](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L604-L607) · [上一合同的交付和阶段 2 边界](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1264-L1266)

设计签署人 `MYOS2-LEAD-002-CODEX-DESIGN-196`，实例 `01a27010-356d-7ff3-bd87-87615c9489b9`，可见配置 `gpt-6.2-astra / max`。协调发表人 `MYOS2-A-X15`，实例 `01a26a95-55c4-74d2-9dcc-b5e70c61629d`，可见配置 `gpt-6.3-astra / ultra`。各席后台认证 `UNATTESTED`。
