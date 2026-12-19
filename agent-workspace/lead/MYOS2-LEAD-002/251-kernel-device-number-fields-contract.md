---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-DEVICE-NUMBER-FIELDS-181
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码、已采纳 180 独审和题设的设备号／次设备区间模型
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-181
publication_assignment: MYOS2-A-X14
designer_task_id: 01a268a0-ed27-7b72-91cf-e4123cc8ebcf
coordinator_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
conversation_display_name: MYOS2-A-X14-design181 设备号与磁盘次号合同设计
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
lead_design_base_short12: ee2b7f4f92fc
exec_parent_short12: 341c0ed276d6
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
read_channel: 本机固定 Git 对象、X14 留存的原始 GitHub 引用与回读、本人从本机固定入口读取规则。
status: final
current_stage: REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: PENDING_RELEASE_READBACK_AND_ACTUAL_DISPATCH
authorized_window:
- 179
- 180
- 181
- 182
- 183
hold_before_author: 184
future_author_assignment: UNASSIGNED
future_author_G00: NOT_TAKEN
adopted_review_sha256_short12: be7cc802160e
adopted_180_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_180_formal: PASS_PENDING_LOCAL
D00: []
closed_in_180:
- R179-01
- R179-02
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/
six:
- MANIFEST.md
- kernel-device-number-fields.md
- facts-and-boundaries.yaml
- kernel-device-number-fields-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-elf-info180-reviewed-device-number181.md
inputs_read:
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
- agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-uuid179-reviewed-elf-info180.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- mykernel/include/linux/kernel/kdev_t.h
- mykernel/include/uapi/linux/kdev_t.h
- mykernel/include/uapi/linux/major.h
- mykernel/drivers/char/mem.c
- mykernel/drivers/char/tty_io.c
- mykernel/include/linux/block/genhd.h
- mykernel/block/genhd.c
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/device/device.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/include/linux/device/cdev.h
fixed_project_rule_provenance:
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | Blob ddc6117ded77 | L1–610
- lead@ee2b7f4f92fc | agent-workspace/README.md | Blob 1deef3891013 | L1–52
- lead@ee2b7f4f92fc | agent-workspace/conventions.md | Blob ca21465d1319 | L1–63
- lead@ee2b7f4f92fc | agent-workspace/tasks/00-gpt-task-protocol-v2.md | Blob ebb0e304cf48 | L1–117
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | Blob 4d22d565ab9e | L1–108
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | Blob a0156f00594d | L1–41
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | Blob 9a8b0d039cef | L1–45
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | Blob 2dd70d822b3b | L1–79
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | Blob 3b92828411e5 | L1–68
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | Blob ae8f04daa248 | L1–58
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | Blob c84b0e04c524 | L1–65
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | Blob a66d24912f6f
  | L1–68
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | Blob 9ad1f8667620 | L1–140
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | Blob 5f2b12f75534 | L1–59
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | Blob 56dddd4d796d |
  L1–67
- lead@ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | Blob 968a986742bb |
  L1–122
personal_guidance_provenance:
- Meta-Agent@016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
  | SHA-256 747381e11a89 | L1–17
- Meta-Agent@590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
  | SHA-256 d93ef66c34dc | L1–35
- Meta-Agent@590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
  | SHA-256 2895ff5b585b | L1–33
- Meta-Agent@b234c6c91a2e | current/behavior-guidance-entry.md | SHA-256 b6f90a7ded46 | L1–49
- Meta-Agent@b234c6c91a2e | agent-guidance/model-registry.md | SHA-256 d028276fd654 | L1–94
- Mnemosyne@273f02080353 | README.md | SHA-256 6470d9888f7e | L1–44
- Mnemosyne@273f02080353 | commands/receive-mnemosyne-handoff.md | SHA-256 27c9c8ae49f3 | L1–86
- Mnemosyne@273f02080353 | current/human-approved-spec.md | SHA-256 6565dda20b88 | L186–205
- Mnemosyne@273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | SHA-256 44623fc0b5cd | L445–595
- snapshots/guidance/review-kit/README.md | SHA-256 2022395d8ee4 | L1–19
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md | SHA-256 8a04c2610fe0 | L1–94
- snapshots/guidance/review-kit/FULL-RULES.md | SHA-256 c875594cc212 | L1–572
prior_and_carryforward_sources:
- H250 | ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md | Blob f1afed8f778e | L1–307
- H179REVIEW | ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md | Blob 5b9b564cd19d
  | L165–180,193–199
- H180CP | ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-uuid179-reviewed-elf-info180.md | Blob 10d52e0b4af1
  | L1–124
- H07 | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md | Blob a208e4ed3c0c
  | L255–266
- H54 | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md | Blob 829cd760da15
  | L183–189,202–207
- H95 | ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md | Blob 70f344156c84 | L40–49
- H115C | ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md | Blob 2cc6691f9206 | L72–76
- H115E | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md | Blob 7e4475968f89
  | L648–701
- H180-MANIFEST.md | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md | Blob
  50296a6fa66c | L1–664
- H180-kernel-elf-info-fields.md | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields.md
  | Blob 17cad7634ef1 | L1–315
- H180-facts-and-boundaries.yaml | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/facts-and-boundaries.yaml
  | Blob 438d776d3f65 | L1–833
- H180-kernel-elf-info-fields-paths.dot | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields-paths.dot
  | Blob 9d6763e4ffed | L1–234
- H180-deferred-findings.yaml | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
  | Blob 441fb44a45b7 | L1–568
- H180-evidence.md | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/evidence.md | Blob
  c2b89db92d31 | L1–654
- old_deferred | 6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
  | Blob 0366cee79d7c | L337–830
- review174 | 35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md | Blob 0adca1c82aec |
  L67–78,252–279,298
- review175 | 35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md | Blob a4b8ad10abdf
  | L70–81
- review176 | 35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md | Blob faa7e197ef6c
  | L69–81,238,247
- review177 | 35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md | Blob 8db17ee71930
  | L66–78,335–347,349–359
fixed_technical_sources:
- K | a039d9803ade | mykernel/include/linux/kernel/kdev_t.h | Blob bf05dd06471e | L1–13,14–83
- U | a039d9803ade | mykernel/include/uapi/linux/kdev_t.h | Blob fafdb7b139ca | L1–15
- J | a039d9803ade | mykernel/include/uapi/linux/major.h | Blob 89cbcec1f41d | L10–23
- M | a039d9803ade | mykernel/drivers/char/mem.c | Blob 9d5baa47448d | L157–181,184–208
- T | a039d9803ade | mykernel/drivers/char/tty_io.c | Blob 41084fc78b21 | L151–176
- G | a039d9803ade | mykernel/include/linux/block/genhd.h | Blob 6d9b3ba5295b | L13–25,86–98,146–161
- D | a039d9803ade | mykernel/block/genhd.c | Blob 605a982b099a | L72–117
- Y | a039d9803ade | mykernel/include/linux/kernel/types.h | Blob ef531baa8317 | L5–8,29–35
- I | a039d9803ade | mykernel/include/linux/kernel/asm-generic/int-ll64.h | Blob 101d49bbd30f | L8–21
- N | a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | Blob 14802a5ae5f4 | L12–15,23–27
- V | a039d9803ade | mykernel/include/linux/device/device.h | Blob 1c1db1f727e9 | L482–484,551–553,579–580,825,992
- F | a039d9803ade | mykernel/scripts/options_flags.cmake | Blob 6019436417ad | L1–85
- P | a039d9803ade | mykernel/debug/panic.c | Blob 2e9d5b195559 | L76–81
- Q | a039d9803ade | mykernel/include/linux/device/cdev.h | Blob ad7007b69529 | L25
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  historical_time_vs_master:
    flags:
      time: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      historical_master: "\t-m64 -mcmodel=large -fPIE \\"
    panic:
      time: "\tthis_cpu = smp_processor_id();"
      historical_master: "\tthis_cpu = raw_smp_processor_id();"
  current_master_vs_time:
    flags:
      current_master: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      time: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic:
      current_master: "\tthis_cpu = smp_processor_id();"
      time: "\tthis_cpu = smp_processor_id();"
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
design_readback_sha256_short12: 46ad4e0ada66
design_evidence:
  owner_recovery_turn: 01a2685d-f24d-7a82-bc58-d4b769f61f55
  owner_resume_sha256_short12: ebf56413eaba
  dispatch_sha256_short12: d5be08e16873
  adopted_review_original_physical_lines:
    formal: 118
    R179-01:
    - 122
    - 130
    R179-02:
    - 132
    - 141
    historical_and_new_items: 223
    file_length: 227
  adopted_review_target_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md
  review_handback_sha256_short12: b7b32fdb31a7
  author_stop_sha256_short12: 690a0e101689
  exec_G04_sha256_short12: 41fcb148e958
open_questions:
- 16 个沿用的技术待证按原编号和各自重开条件保留。
- 实际活动头、整型及工具链采用情况待证。
- 实际驱动参数、注册、设备创建与运行时对象状态待证。
---

# 第 181 批合同　字符设备编号与磁盘次设备号范围

同一对主、次设备号在内核头和 UAPI 头中怎样表示？内存字符设备、终端和控制台从哪里取得这两个数，哪一步把它们传给登记接口？磁盘给出显式主号时，次设备数量的截取和区间判断怎样决定是否抵达设备号赋值？本批把这三个问题合为一次静态分析。主体限定为表内十二个源码文件，另取两处基线文件。交付十例、一套六件及一次独审。结果供维护者核对编号来源、接口实参和磁盘登记条件。[内核头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h#L5) · [UAPI 头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/kdev_t.h#L5) · [磁盘入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L72)

### 上一批裁定与本批增量

第 180 批独审对十个 ELF 值和八个引文分别重算、复读。X14 采纳有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 和正式裁定 `PASS_PENDING_LOCAL`。作者与独审分别核得 P6 为 8/8/0。R179-01、R179-02 已由 180 独审分别判闭，D00 为空。180 作者交付时的两条 OPEN 和 179 正式裁定 `RETURN_DOCUMENTATION` 保留各自时点。执行提交 `341c0ed276d6` 以 `6ffe327fdab7` 为唯一父。原有 2,404 个非树条目保留，加入六件后共 2,410 项。X14 的执行 G04 为上海时间 12:47:44，EXEC-40 本人 12:49:17 回读并停笔。具名独审原件摘要 `be7cc802160e`，正式发表后用同轮 lead 的 180 主审及采纳全文定位其两项裁定。[180 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7644705342) · [180 冻结清单](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md#L633)

第 7 批已经记录 console 的 (5,1) 和登记链，第 54 批已经引过内核 `MAJOR`，第 95 批研究控制台输出，第 115 批记录三个 mem 表项、编号调用和普通读写。本批复用这些源码位置时注明重合。新增交付是**两种编码的逐例对照、五个具名设备的实参溯源、显式磁盘次号区间的判定及赋值对照**。技术判读止于这几处。批号和表项名称只用于定位，数值与分支从固定源码重取。[第 7 批](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md#L259) · [第 54 批](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md#L202) · [第 95 批](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md#L46) · [第 115 批](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md#L681)

### 两份头的表达式

用本合同的稳定、无副作用整数建模。给定 32 位 `int` 和 `unsigned int`，候选 `dev_t` 由 Y、I、N 的 typedef 链取无符号 32 位。主次号输入取下表的非负 `int`，每例按实参的类型检查移位、加法及赋给 dev_t 时的可表示性。给解码宏的操作数一律先放入无符号 32 位模型变量。两个入口分别建模：

- K 取内部头 L7–12。列出字段宽度、掩码和三条表达式。区分右移之后的显式转换、掩码的类型和拼接宏实参原来的类型。拼接的次号实参按原文参加按位或。逆算仅适用本合同给定字段和位宽。
- U 单独取 UAPI 头 L5–13，按 `__KERNEL__` 未定义的情境解释其三式。内部头含 UAPI 头，固定 CMake 的 C 设置有 `-D__KERNEL__`。标出两个头各自的守卫、U 的右移表达式是否另作主号掩码，以及两种拼接表达式是否主动掩掉超范围次号。不得以分支名、头路径或 CMake 字面量推定一次真实翻译。K 中 L14–82 的额外编码与格式化定义在行注释中，与两组指定宏分开。[内核头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h#L7) · [UAPI 头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/kdev_t.h#L10) · [配置原文](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L57)

### 五个字符设备

| 例 | 名称 | 主号来源 | 次号和消费点 |
| --- | --- | --- | --- |
| A01 | null | `MEM_MAJOR` | M 的 `devlist[3]` → `minor` |
| A02 | zero | `MEM_MAJOR` | M 的 `devlist[5]` → `minor` |
| A03 | full | `MEM_MAJOR` | M 的 `devlist[7]` → `minor` |
| B01 | tty | `TTYAUX_MAJOR` | T 的 tty 对象，实参 0 |
| B02 | console | `TTYAUX_MAJOR` | T 的 console 对象，实参 1 |

逐例从 J 和 M/T 的原行取数字与名称。A 追到循环下标、空名跳过、单个局部 `devt`、`cdev_add` 的范围实参和 `myos_device_create` 的分支条件。B 追到每个对象的两个独立宏调用点，逐例比较两处所给的元组。从 Q L25、V L992 核两个接口的设备号形参。区分 T 的宏表达式类型和传入形参时的类型。返回非零走诊断、零走创建调用，设备的实际状态留待运行证据。[内存字符设备](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/mem.c#L166) · [tty 与 console](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L156)

五例分别输出 K 编码和 U 比较编码的八位十六进制表示，并各用本组的主号与次号宏解回。U 列是同一数对在单独头下的对照值。一路按给定类型复算源码表达式，另一路用 `major × 2^宽度 + minor` 和非负整数商余复算，各组单列相等性和类型。例如 B02 的两个编码用不同位宽，分别回到 (5,1)。结果中标清哪个编码来自字符设备登记链，B02 另取 K 编码作为 U 解码宏的无符号输入，报告主、次号各自的结果。数对与编码间的数学对照不证明任何用户态库、节点或磁盘采用 U 头。

### 显式磁盘主号的五个输入

以下五行是对 D 的 `myos_device_add_disk` 显式主号分支所给的题设，主号均为十进制 8。每个 `disk`、`part0` 和 `ddev` 均假设可供所读字段使用。本批实际追踪止于编号赋值和传给 `device_add` 的对象。C01–C05 的数量、首号均为十进制。

| 例 | 初始 first_minor | 初始 minors | 要区分的判据 |
| --- | ---: | ---: | --- |
| C01 | 256 | 1 | 普通范围，首号已大于单字节 |
| C02 | 1048575 | 1 | 区间末端恰等于独占上界 |
| C03 | 1048575 | 2 | 区间末端越过上界一位 |
| C04 | 1048560 | 0 | 数量检查先于区间和与编号赋值 |
| C05 | 1048320 | 300 | 截到 `DISK_MAX_PARTS` 后再判区间，原数量与有效数量的结果可区分 |

为五行给出源序路径、首号与数量的声明类型、数量写回、有效数量、是否求和、实际类型转换、与上界的关系、早返位置或赋值位置。命中早返的行将未求值的字段标为“不求值”或“未到达”，不填伪造设备号。到达赋值的行以 `dev_t` 定宽显示，核 `disk_devt` 的返回表达式在**相同两个字段的独立比较**下所得值及 K 的主次号回拆。D L108 与 G L160 分属两处表达式，禁止凭相同值画出 D 调用该 helper 的边。

两路复算分别基于 C 源的守卫顺序、截数赋值与加法，以及区间算术。第二路先判非零，取有效数量后以“数量 ≤ 容量减首号”检验半开区间是否容纳在 `[0, 2^20)`，并用非负整数进位计算设备号。C02、C03 必须能区分等号和大于。C04 的数学题给输入与 C 源未求的和分列。C05 指出若错用未截数量将改变哪个判定。只在放行行填写编码与独立 helper 比较，所有行都保留触发分支、赋值是否发生与复算差量。未提供动态主号、负字段、溢出输入、硬件、分区表或后续回调的证据。[显式主号判断与赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L84) · [数量上限、字段及 helper](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/genhd.h#L24)

### 十六个正式引文与普通源码定位

固定源码清单见文首 fixed_technical_sources。下表的字节范围包含每行原 LF 及全部制表符。符号仅在对应文件中寻址，行号辅助复核。每个正式标签后紧随 1–5 行原样代码块，证据件按 E 编号分别写明该项直接支持的主张。重复使用一个函数时，逐窗核在同一函数体内。两个头的同名宏按各自完整路径分开。

| 锚 | 文件／符号 | 物理行 | 字节／TAB | SHA-256 短12 | 直接可复核内容 |
| --- | --- | ---: | ---: | --- | --- |
| E01 | K／`MINORBITS` | 7 | 23／3 | `ac071e5e0505` | 核内低字段宽度 |
| E02 | K／`MINORMASK` | 8 | 44／3 | `e06dd5a98fc0` | 无符号一及减一构造掩码 |
| E03 | K／`MAJOR` | 10 | 59／3 | `6e0a630cee56` | 右移后的显式转换 |
| E04 | K／`MINOR` | 11 | 58／3 | `d84aff1a2418` | 掩码后的显式转换 |
| E05 | K／`MKDEV` | 12 | 51／2 | `8f5fda4286d2` | 两个实参的移位与按位或 |
| E06 | U／`MAJOR` | 10 | 33／4 | `829aa21693bb` | 条件定义中的右移 |
| E07 | U／`MINOR` | 11 | 37／4 | `c613e9589c70` | 条件定义中的低八位 |
| E08 | U／`MKDEV` | 12 | 41／4 | `0be2c63fffac` | 条件定义中的移位及按位或 |
| E09 | M／`chr_dev_init` | 197–200 | 158／8 | `5c731b85bec2` | 命名、编码、初始化及送入 cdev_add 的值 |
| E10 | T／`tty_init` | 160–163 | 190／6 | `3d5a0020666a` | tty 两处消费及分支条件 |
| E11 | T／`tty_init` | 167–170 | 202／6 | `172ffee2a937` | console 两处消费及分支条件 |
| E12 | G／`DISK_MAX_PARTS` | 24 | 30／4 | `21c2b3be5b70` | 次设备数量上限 |
| E13 | D／`myos_device_add_disk` | 84–86 | 60／6 | `bb3d1b790df3` | 显式主号分支及零数早返 |
| E14 | D／`myos_device_add_disk` | 91–94 | 113／10 | `0647ae5ce2dc` | 截数写回及严格大于上界的早返 |
| E15 | D／`myos_device_add_disk` | 108–109 | 79／3 | `71ec451d5331` | 给设备号赋值后交至 device_add |
| E16 | G／`disk_devt` | 160 | 48／2 | `1b4995ce500e` | 返回表达式所取的两个字段 |

十六窗依次连拼 1226 字节、31 个 LF、71 个 TAB，摘要 `5294ddb16f8d`。普通定位另列如下，配置、守卫、候选 typedef、非符号体的初始化位置及题给值各自登记，不计入正式窗数。

| 定位 | 文件键与物理行 | 用途 |
| --- | --- | --- |
| O01 | K L2–12、14–82。U L2–13。F L38–51、57–70、78–85 | 内部头先列 UAPI 包含名。UAPI 三式受自身守卫及 `__KERNEL__` 控制。内部头后续行注释中的旧／新磁盘格式函数只按注释取证。CMake 配置字面量单列。 |
| O02 | J L10–23。M L157–181、184–208。T L151–176 | 主号名、无局部配置条件的三个表项、按下标取值和空名跳过、注册返回值选择，以及两个 tty 名称。 |
| O03 | G L13–25、86–98、146–161。D L72–117。V L482、551–553、580、825、992。Q L25 | 磁盘三个 `int` 字段、次设备数量常量、`disk_to_dev` 目的对象、设备号成员声明，以及显式主号分支的早返、写回和后续传递。 |
| O04 | Y L5–8、29–35。I L8–21。N L12–15、23–27 | `dev_t`、`__kernel_dev_t`、`u32`、`__u32` 的候选拼写和相关守卫。取值模型须自带位宽和翻译条件。 |

G01 为本合同“五个字符设备”的五行及两种入口的值域。G02 为“显式磁盘主号的五个输入”的五行和对象／类型前提。作者从实际发表的合同补入 G01、G02 的真实对象与行号。单个正式窗内未出现的条件，必须在对应普通定位中另列其来源。

### 历史判闭与待证的定位

当前 D00 为空。180 冻结待证件为 `exec@341c0ed276d6`，`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml`，Blob `441fb44a45b7`。其 L157–172、173–188 分别记录 R179-01、R179-02 补正待审时点。采用后的结论分别以同轮 180 主审原件 L122–130、L132–141 为依据。发布版含采纳前置页，作者须从实际新 lead 回取主审全文、Blob 及两个分别判闭的**发表版行段**。179 的原裁定在 H179REVIEW L193、195 的相应条目中定位。

下表给出逐项入口。每一行以原条目的全限定 ID 为主键。179 载体为 `exec@6ffe327fdab7`，`agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml`，Blob `0366cee79d7c`。主审键及各固定路径见文首 prior_and_carryforward_sources。每件只列该件真正消费的历史条目，其完整路径、固定提交、Blob、原 ID、具体物理行和陈述范围可在**该件内部**解出。

| 全限定 ID | 180 冻结件行 | 179 载体行或本项直接记录 | 裁定／状态来源 |
| --- | ---: | --- | --- |
| `CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01` | 190–204 | 341–362 | 第 174 批判闭，review174 L67–78,252–279,298 |
| `CORE-KERNEL-PACKED-BCD-174::R174-01` | 205–219 | 363–382 | 第 175 批判闭，review175 L70–81 |
| `CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01` | 220–234 | 383–402 | 第 176 批判闭，review176 L69–81,238,247 |
| `CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02` | 235–249 | 403–422 | 第 176 批判闭，review176 L69–81,238,247 |
| `CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01` | 250–264 | 423–444 | 第 177 批判闭，review177 L66–78,335–347,349–359 |
| `CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02` | 265–279 | 445–466 | 第 177 批判闭，review177 L66–78,335–347,349–359 |
| `CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01` | 157–172 | 180 收件时的补正记录 | 180 独审原件 L122–130 判闭 |
| `CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02` | 173–188 | 180 收件时的补正记录 | 180 独审原件 L132–141 判闭 |
| `CORE-KERNEL-PACKED-BCD-174::U174-01` | 281–296 | 468–486 | needs_evidence，原条件在 179 载体该行段 |
| `CORE-KERNEL-PACKED-BCD-174::U174-02` | 297–312 | 487–505 | needs_evidence，原条件在 179 载体该行段 |
| `CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01` | 313–328 | 506–524 | needs_evidence，原条件在 179 载体该行段 |
| `CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02` | 329–344 | 525–543 | needs_evidence，原条件在 179 载体该行段 |
| `CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01` | 345–360 | 544–562 | needs_evidence，原条件在 179 载体该行段 |
| `CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02` | 361–376 | 563–581 | needs_evidence，原条件在 179 载体该行段 |
| `CORE-KERNEL-INTEGER-ROUNDING-177::U177-01` | 377–392 | 582–600 | needs_evidence，原条件在 179 载体该行段 |
| `CORE-KERNEL-INTEGER-ROUNDING-177::U177-02` | 393–408 | 601–619 | needs_evidence，原条件在 179 载体该行段 |
| `MyOS2:178:U178-01` | 409–424 | 621–647 | needs_evidence，原条件在 179 载体该行段 |
| `MyOS2:178:U178-02` | 425–440 | 648–675 | needs_evidence，原条件在 179 载体该行段 |
| `MyOS2:178:U178-03` | 441–456 | 676–702 | needs_evidence，原条件在 179 载体该行段 |
| `MyOS2:178:U178-04` | 457–472 | 703–731 | needs_evidence，原条件在 179 载体该行段 |
| `MyOS2:179:U179-01` | 473–488 | 733–773 | needs_evidence，原条件在 179 载体该行段 |
| `MyOS2:179:U179-02` | 489–504 | 774–814 | needs_evidence，原条件在 179 载体该行段 |
| `MyOS2:180:U180-01` | 507–545 | 180 新增的直接原条目 | needs_evidence，原条件在本行左列范围 |
| `MyOS2:180:U180-02` | 546–568 | 180 新增的直接原条目 | needs_evidence，原条件在本行左列范围 |

八条文档闭项保留判闭者、实际批次、依据与适用范围。十六个技术待证保留种类、前提、已知、未知、影响、静态／运行阻塞界限和各自重开条件。允许用可逐项解到上述固定正文的指针，避免在各件抄一遍台账。两条 U180 的原范围分别为活动头／工具链／ABI 与真实 ELF 输入及处理。181 的实际翻译和真实设备活动按其各自前提处理，给定编号复算仅限合同内。

### 历史金丝雀与实时引用

每侧按完整文件逐行取原字节，保留缩进、行尾及命中次数。表中行摘要包含 LF。

| 用途 | mykernel/scripts/options_flags.cmake | mykernel/debug/panic.c |
| --- | --- | --- |
| 固定 time `a039d9803ade` | L41，Blob `6019436417ad`，原行 `cbbe2a0a6613` | L79，Blob `2e9d5b195559`，原行 `fbc05cdd7f27` |
| 历史 master `e8e60cd19540` | L40，Blob `69f129d529fe`，原行 `c507a180ec1d` | L79，Blob `a66882bf491d`，原行 `274d8814828a` |
| 现行 direct master `265f8a5a04cd` | L41，Blob `6019436417ad`，原行 `cbbe2a0a6613` | L79，Blob `2e9d5b195559`，原行 `fbc05cdd7f27` |

历史 time 与旧 master 的两个文件各自为本侧原行 1、对侧原行 0。现行 master 与固定 time 在这两个位置分别同 Blob、逐行相等。现行 master 第一父为旧 master、第二父为固定 time，树 `6573fbc8756d` 的 149 个 agent-workspace/ 非树项来自第一父，其余 1,107 项来自第二父。P9 第7项的历史排他检查与当前身份核验分列。当前文本排他条件失效。实时身份取完整 ref 名、引用对象类型和完整提交身份，私有原回应保留完整值，公开材料写短 12。作者在首次 G00、临发表及 G04 分别核当时头，不以旧检出、PR 基线元数据或两段同文辨认实时分支。启动句从当时 direct master 的 agent-workspace/conventions.md L6 逐字取得。

### 六件交付和验收

仅在 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/` 新增下列六件。一套资料供一名独立审阅者验收。作者先从同轮发令提交读取本合同、180 主审及检查点的实际对象。来源索引只列本件实际消费的输入，用仓库相对路径、固定提交短 12、Blob 短 12 和具体物理行。在消费位置引相应来源键，同一件内能解回所用原文。六件按公约各列 `task_id`、`track_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`。Markdown 用前置头，YAML 用根字段，DOT 用合法首部注释。各件登记本批 followup、实际作者及其 UUID、可见型号与档位、独立后台证明状态和发表人。

| 文件 | 本件验收内容 |
| --- | --- |
| `MANIFEST.md` | 六件职责、实际接收与 G00、四引用、个人读账、分支原行、P1/P6/P9、未运行项。最后冻结清单，以外部收据绑定清单自身。 |
| `kernel-device-number-fields.md` | 两套宏、五个具名字符设备和五个磁盘案例的输入、来源、操作次序、两路结果与适用前提。 |
| `facts-and-boundaries.yaml` | 十个唯一案例的定宽值、解码、来源、消费条件、早返和未求值字段。内核与 UAPI 分栏。节点和关系可按 ID 比对。 |
| `kernel-device-number-fields-paths.dot` | 五个字符设备的编号来源、登记参数与条件，磁盘数量写回、上界早返和号值赋给字段。每条关系标明是数据、控制、源码调用还是题设比较。 |
| `deferred-findings.yaml` | 当前 D00、八条文档闭项及十六个待证的逐项来源、状态、重开依据。本批按实际留下工具链或真实设备活动等新增缺口。 |
| `evidence.md` | 十六个正式窗、普通定位、题给输入、两路复算，以及从已冻结的本批 YAML 图和 DOT 图实际提取的逐字段核对。 |

两个图各自从合同、固定源码与本件实际用到的其他输入建立。以唯一节点 ID 比对标签和种类，以唯一边 ID 比较起点、终点、关系种类、条件、值式、证据键。证据件必须从两份**各自已冻结的成品**独立读取，自己的 `inputs_read` 及对象表同时登记两图完整结果路径、候选 Blob 短 12 和图段物理行。列两侧节点／边数、重复、两侧独有项、字段差量，再各取一条 B02 登记条件、C03 区间早返、C05 截后数量关系，给两侧真实行与全部边属性。选样须能沿本件来源定位，不能用相同生成输入代替成品比对。证据件与清单依此顺序冻结。六件首次产生后再登记实际提交。

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P9 第1–5与13项核六件逐字节禁用长串、每个标签所指原窗、文件存在、行界、P6 计数和十六个强制锚。P1 用不分大小写的连续 40 个十六进制字符扫描，结果应为零。正式标签仅在证据件出现，按上表六件顺序应为 0、0、0、0、0、16。作者从冻结成品和固定源重新计算，全部符合才记 P6 为 16/16/0。本合同设计本身没有正式标签，新增 P6 为 0/0/0。P9 第6项核外源链接和检索句柄，第7项按上文“历史金丝雀与实时引用”两栏，第8项核启动句和读取通道，第9、10、12项按实际纯分析交付形式注明适用情况，第11项核运行声明。工程源码、头、构建配置和外围工作区均在写区外。本批预处理、编译、链接、Graphviz、设备 I/O、VM、实机、完整本地 P9 和项目运行为 `NOT_RUN`。

### 发表、接收与停止位置

现有 180 执行回读的完整引用为 `refs/heads/agent/MYOS2-LEAD-002` @ `ee2b7f4f92fc`、`refs/heads/claude/dazzling-cori-q0dnyt` @ `341c0ed276d6`、`refs/heads/time` @ `a039d9803ade`、`refs/heads/master` @ `265f8a5a04cd`，四者的对象类型均为 commit。此时 PR16 为 Open/Ready，顶评、reviews、行评各 17、1、0。PR17 为 Open/Draft，分别为 362、30、0。这一历史回读和下轮作者首次 G00 分开记录。[180 清单](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md#L646)

1. X14 在原 lead 同轮发表 180 的具名独审及采纳、251 合同和检查点，原 PR17 发令、PR16 导航，完成实际 G04 后本轮为 2/5。设计交回当前为 1/5，X14 历史已首发 11 批。183 裁定和 184 合同实际回读后停在 184 派作者之前。
2. X14 据实际派单绑定 Sol/max 作者与唯一正式标记。作者本人重读本轮 16 项项目规范（工作令至 §31 L610）、MA 1.1-r10.359 的 15 条正文及配套入口、Mne 本地接收与命名局部，按实际范围建个人读账。本人首次 G00 查本批发令后的真实 lead 与三件、唯一执行父 `341c0ed276d6`、固定 time 和 direct master 的完整引用及 commit，对照单写权、空目标目录与本人标记零命中。逐一回读原 PR16/17 正文，顶评、reviews、行评分别从首页核至空页，保留身份、时点与正文。G00 前只读，核准后继续完成 G01–G04。临发表重取四头、原讨论与唯一父。若外围推进改变实时引用，保全原快照，按本轮互不干扰约定复核受影响的基线。
3. 实际作者只交六件原字节、短 Blob、总字节、P1/P6、自检和短回执。X14 独占发表，核唯一父、原执行树 2,410 项的路径、类型、模式和对象号全部保留，新增仅六件。完整读取 63 号。GitHub 暂态异常先核远端实际效果，有需要才按 63 号间隔重试（通常首次加三次），保留 expected-head 与 force=false。未知并行变更停相关写入。记实际尝试、延迟、效果与最终回读，工具可见性和仓库权限分别记录。作者本人从固定提交、活动分支 Contents 和 API Blob 回读全部六件，复核两 PR 全页和唯一回执，交 `READY_FOR_MAINLINE_REVIEW`、`mainline_acceptance=PENDING` 及 `STOP_WRITING`。
4. 实际独审为另一名 Astra/max 后台实例，回避本合同的设计和六件的撰写、修订。亲自从源文件与题表重做十例、十六窗、两份成品图及历史状态定位，分别给出有界技术裁定与正式裁定。X14 核范围、署名及版本后采纳。正常内部取件走 198 号的一个真实短入口。

设计署名　`MYOS2-LEAD-002-CODEX-DESIGN-181`，实例 `01a268a0-ed27-7b72-91cf-e4123cc8ebcf`。派单可见 `gpt-6.2-astra / max`，独立后台证明 `UNATTESTED`。发表经办为 MYOS2-A-X14。2026-12-12，上海时间。
