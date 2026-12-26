---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ELF-INFO-FIELDS-180
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码、具名裁定、原始回读及题给整数模型
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-180
publication_assignment: MYOS2-A-X14
designer_task_id: 01a2687b-f982-73e3-985a-2e52f7b4e1c7
conversation_display_name: MYOS2-A-X14-design180 ELF 信息字段合同设计
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
lead_design_base_short12: 35b0e04ffff8
exec_parent_short12: 6ffe327fdab7
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
read_channel: 本人读取本机固定 Git 对象、X14 归档的原始 GitHub 响应及规则原件
status: final
execution_status: PENDING_RELEASE_READBACK_AND_ACTUAL_DISPATCH
authorized_window:
- 179
- 180
- 181
- 182
- 183
hold_before_author: 184
current_stage: REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
future_author_assignment: UNASSIGNED
future_author_G00: NOT_TAKEN
adopted_review_sha256_short12: ff279f847f44
adopted_179_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_179_formal: RETURN_DOCUMENTATION
D00:
- R179-01
- R179-02
closed_in_179: []
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/
six:
- MANIFEST.md
- kernel-elf-info-fields.md
- facts-and-boundaries.yaml
- kernel-elf-info-fields-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-uuid179-reviewed-elf-info180.md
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
- agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/47-user-elf-header-read-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/48-user-elf-interpreter-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/140-user-boot-elf-load-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md
- mykernel/include/uapi/linux/elf.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
fixed_input_provenance:
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | Blob ddc6117ded77 | L1–610
- lead@35b0e04ffff8 | agent-workspace/README.md | Blob 1deef3891013 | L1–52
- lead@35b0e04ffff8 | agent-workspace/conventions.md | Blob ca21465d1319 | L1–63
- lead@35b0e04ffff8 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | Blob ebb0e304cf48 | L1–117
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | Blob 4d22d565ab9e | L1–108
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | Blob a0156f00594d | L1–41
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | Blob 9a8b0d039cef | L1–45
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | Blob 2dd70d822b3b | L1–79
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | Blob 3b92828411e5 | L1–68
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | Blob ae8f04daa248 | L1–58
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | Blob c84b0e04c524 | L1–65
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | Blob a66d24912f6f | L1–68
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | Blob 9ad1f8667620 | L1–140
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | Blob 5f2b12f75534 | L1–59
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | Blob 56dddd4d796d | L1–67
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | Blob 968a986742bb | L1–122
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md | Blob 10e014e37363 | L1–265
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/47-user-elf-header-read-contract.md | Blob ad2cc04a96cb | L43–57
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/48-user-elf-interpreter-contract.md | Blob 2e2d51acd966 | L43–53
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/140-user-boot-elf-load-contract.md | Blob fc925280302e | L41–51
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md | Blob 0adca1c82aec | L67–78,252–279
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md | Blob a4b8ad10abdf | L70–81
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md | Blob faa7e197ef6c | L69–81
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md | Blob 8db17ee71930 | L66–78,335–347,349–359
- lead@35b0e04ffff8 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md | Blob 8653f1ffce60 | L54–84,363–369
- exec@44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | Blob c55110b0bba0 | L472–602
- exec@6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/MANIFEST.md | Blob 87e4d173fa10 | L1–959
- exec@6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md | Blob 0e289d4a7ebd | L1–228
- exec@6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/facts-and-boundaries.yaml | Blob 1a1c36f5da48 | L1–2186
- exec@6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout-paths.dot | Blob ed8070fd4438 | L1–279
- exec@6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | Blob 0366cee79d7c | L1–833
- exec@6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md | Blob df6706d4fc55 | L1–778
- time@a039d9803ade | mykernel/include/uapi/linux/elf.h | Blob eff5e1ff56b8 | L5–6,8–23,119–137,159–210
- time@a039d9803ade | mykernel/include/linux/kernel/types.h | Blob ef531baa8317 | L5–8,101–102
- time@a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | Blob 14802a5ae5f4 | L14,26–35
- time@a039d9803ade | mykernel/scripts/options_flags.cmake | Blob 6019436417ad | L41
- historical master@e8e60cd19540 | mykernel/scripts/options_flags.cmake | Blob 69f129d529fe | L40
- direct master@265f8a5a04cd | mykernel/scripts/options_flags.cmake | Blob 6019436417ad | L41
- time@a039d9803ade | mykernel/debug/panic.c | Blob 2e9d5b195559 | L79
- historical master@e8e60cd19540 | mykernel/debug/panic.c | Blob a66882bf491d | L79
- direct master@265f8a5a04cd | mykernel/debug/panic.c | Blob 2e9d5b195559 | L79
- historical master@e8e60cd19540 | agent-workspace/conventions.md | Blob ca21465d1319 | L6
- direct master@265f8a5a04cd | agent-workspace/conventions.md | Blob ca21465d1319 | L6
local_inputs:
- snapshots/window-179-183/owner-resume.bound.json | SHA-256 ebf56413eaba
- snapshots/window-179-183/round-179/package.json | SHA-256 678c98cb0336
- snapshots/window-179-183/round-179/dispatches/design.json | SHA-256 546d4ac90047
- snapshots/window-179-183/round-179/author-stop.json | SHA-256 b05c69c5c386
- snapshots/window-179-183/round-179/after-exec/verified.json | SHA-256 c1bf506ce2ac
- snapshots/window-179-183/round-179/after-exec/objects/verified.json | SHA-256 2ee645293e35
- snapshots/window-179-183/round-179/reviewer-notes/original.md | SHA-256 ff279f847f44
- snapshots/window-179-183/round-179/review-handback.json | SHA-256 03bf23af9f41
- snapshots/window-179-183/guidance.json | SHA-256 a7f6c34b74f2
- snapshots/window-179-183/ops/packets.py | SHA-256 f4c1793206db
- snapshots/window-174-178/round-177/design-handback.json | SHA-256 78860eac10ef
- snapshots/window-179-183/work-179/design/design-readback.json | SHA-256 f0b7d4191947
guidance_read:
- Meta-Agent@016ab9422da4:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | SHA-256 747381e11a89 | L1–17
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | SHA-256 d93ef66c34dc | L1–35
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | SHA-256 2895ff5b585b | L1–33
- Meta-Agent@b234c6c91a2e:current/behavior-guidance-entry.md | SHA-256 b6f90a7ded46 | L1–49
- Meta-Agent@b234c6c91a2e:agent-guidance/model-registry.md | SHA-256 d028276fd654 | L1–94
- Mnemosyne@273f02080353:README.md | SHA-256 6470d9888f7e | L1–44
- Mnemosyne@273f02080353:commands/receive-mnemosyne-handoff.md | SHA-256 27c9c8ae49f3 | L1–86
- Mnemosyne@273f02080353:current/human-approved-spec.md | SHA-256 6565dda20b88 | L186–205
- Mnemosyne@273f02080353:notes/registries/project-research-display-name-registry-v0.1.md | SHA-256 44623fc0b5cd | L445–595
- snapshots/guidance/review-kit/README.md | SHA-256 2022395d8ee4 | L1–19
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md | SHA-256 8a04c2610fe0 | L1–94
- snapshots/guidance/review-kit/FULL-RULES.md | SHA-256 c875594cc212 | L1–572
open_questions:
- R179-01 的三条主件来源和 R179-02 的两份旧图输入待 180 独审逐项裁定。
- 十四项历史技术待证保留原条目、状态与重开条件。
- 实际活动头、工具链、对象布局和真实 ELF 处理需要另有授权与证据。
---

# 第 180 批合同　ELF 符号属性与重定位信息字段

给定内核 ELF 头声明的整数，哪些位表示符号的绑定和类型，哪些位表示重定位记录中的符号索引和类型号？作者用十行普通值说明两组字段的关系，同时在新主件和新证据件分别补正 179 的两个来源缺口。一套六件交一次独审。

179 的七个 UUID/GUID 算例通过有界技术复核，正式裁定为 `RETURN_DOCUMENTATION`，R179-01、R179-02 均开放，判闭项为空。作者及独审对六件的 P6 各为 6/6/0，独审原件新增标签 0/0/0。执行提交 `6ffe327fdab7` 的单父为 `44222d7c168a`，2398 个旧非树条目逐项保留，新增六件后共 2404 项。X14 于上海时间 12:06:07 完成执行 G04，EXEC-39 于 12:08:17 完成本人 G04 并停笔。独审原件摘要 `ff279f847f44`。采用时取同轮发表的 179 主审及检查点的实际版本。179 旧件里记载的 `D00: []` 描述作者交付时点。现行 D00 以此后的主审为准。[179 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7644040434) · [179 冻结六件](https://github.com/08822407d/MyOS2/tree/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179)

## R179-01　由 180 主件补全三个历史条目

旧主件 `kernel-uuid-guid-field-layout.md` 的 Blob 为 `0e289d4a7ebd`，L226 消费了三项历史边界。180 的 `kernel-elf-info-fields.md` 本件增设“179 主件 L226 勘误”，在同一件的 `inputs_read`、对象索引及消费位置登记旧主件、第 249 号合同 L180、179 主审补正段和实际取用的 178 原件。三行逐一给全限定 ID、含义、原状态、固定来源及物理行。下表的 178 原件为执行提交 `44222d7c168a` 下 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml`，Blob `c55110b0bba0`。178 主审 `lead@35b0e04ffff8`，Blob `8653f1ffce60`，L367 可交叉核对。[179 旧主件 L226](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md#L226) · [178 主审 L367](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md#L367)

| 178 原条目标识 | 179 主件实际沿用的界限 | 178 原件行 |
| --- | --- | --- |
| `MyOS2:178:U178-01` | 活动头、工具链、语言模式和 ABI | 472–506 |
| `MyOS2:178:U178-02` | 超出目标有符号类型可表示范围的转换及其实现处理 | 507–540 |
| `MyOS2:178:U178-03` | 负有符号数右移的实现语义 | 541–569 |

三项原状态均为 `needs_evidence`。未来独审从新主件的每一行出发，解析同件来源，独立读回对应的 178 条目并核准含义。三行分别成立才能判定此项文档补正完成。历史技术条件继续按原件的重开条件接续。

## R179-02　由 180 证据件补全两份实际图输入

旧 `evidence.md` 为 `exec@6ffe327fdab7`、Blob `df6706d4fc55`。其 L13–30 及 L50 起的来源记录漏掉了 L637 实际解析的两件。180 的 `evidence.md` 本件增设“179 证据件来源勘误”，把旧证据、下列两件及 249 合同 L247、249 和 179 主审补正段列入自己的 `inputs_read` 及固定对象表。两件同属 `exec@6ffe327fdab7:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/`。事实图取 `facts-and-boundaries.yaml`，Blob `1a1c36f5da48`，L1473–1833。DOT 取 `kernel-uuid-guid-field-layout-paths.dot`，Blob `ed8070fd4438`，L217–278，节点 L220–244，边 L245–277。[旧证据件及实取说明](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md#L635)

| 179 图边 ID | 事实图 | DOT | 旧证据指针 | 两侧须读出的关系及锚点 |
| --- | ---: | ---: | ---: | --- |
| `B03.null_to_uuid_le` | 1576–1583 | 248 | 670 | `U.NULL_UUID_LE → U.UUID_LE`，B03 的零元组，O04 |
| `B.uuid_le_to_guid_init` | 1584–1591 | 249 | 695 | `U.UUID_LE → U.GUID_INIT`，B02 或 B03 的原序具名元组，E03 |
| `C01.low.comparison` | 1742–1750 | 267 | 720 | `C01.low.decode → C01.low.compare`，两条 64 位值相等，E04、O07 |
| `C02.high.comparison` | 1817–1825 | 276 | 747 | `C02.high.decode → C02.high.compare`，两条 64 位值不等，E04、O07 |

从两种旧序列化数据独立解析。每侧各有 25 个唯一节点及 33 条唯一边。对以上四例逐条保留双方起点、终点、种类、条件、完整值式、全部证据 ID 和各自来源行，再据实给差量。独审只打开新证据件，先从本件来源头取回两件固定字节，再从原图提取四条，逐字段复比。两项文档补正各有独立结论，可分别判闭或继续开放。180 作者在待证件把两项记为提交核验，保留 179 独审及其裁定归属。179 六件均保留原字节。[179 事实图](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/facts-and-boundaries.yaml#L1473) · [179 DOT](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout-paths.dot#L217)

## ELF 取值范围与十行验收数据

在固定 `lead@35b0e04ffff8:agent-workspace/lead` 的 792 个条目和 `exec@6ffe327fdab7:agent-workspace/results` 的 1313 个条目所含 Git 文本，按完整词各检八个正式宏和 `st_info`、`r_info`，两范围均为零命中。27 的对象是 ELF 头读取，28 是解释器取得及映射，98 是引导器装入 ELF64 段。这些历史边界和 179 的字段值工作给出了本次合包的理由。三个专题共用 H、K、T 三份源码和一张整数对应表。[27 合同](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/47-user-elf-header-read-contract.md#L53) · [28 合同](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/48-user-elf-interpreter-contract.md#L51) · [98 合同](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/140-user-boot-elf-load-contract.md#L43)

**A　一个 `st_info` 字节携带两个编号。** 从 `Elf64_Sym` 的成员声明与 `unchar` 的候选定义回到通用提取宏。区分整数提升、显式向 `unsigned int` 转换、右移和低位掩码。把高低四位的值与 H L120–130 的两组具名常量分别相配。题给值都用稳定的单个变量名代入宏。候选模型为 8 位无符号字节、32 位 `int` 和 `unsigned int`，64 位 `unsigned long long` 及其有符号对应型。A/B 中绑定表达式的结果类型为 `int`，类型号表达式结果为 `unsigned int`。

**B　ELF32、ELF64 的四个同名用途入口怎样转交。** 在 B01–B03 上分别经过两套包装，独立从同一原字节算通用宏，比较“32 包装／64 包装／通用入口”三组结果与结果类型。给出 H L134–137 的四条真实转交边。H L192–200 的 ELF32 符号结构是逐行注释，L202–210 声明 ELF64 的成员。B 中 ELF32 是宏的拼写，输入仍是题给整数。B03 的高四位 15 与 H L120–122 三个给定绑定常量逐项不匹配，低四位可按 H L129 具名。

**C　ELF64 Rel 和 Rela 共用的 `r_info` 信息。** 读 H 的两个结构声明，各以 `Elf64_Xword` 携带 `r_info`。在给定整型模型中，`ELF64_R_SYM` 右移 32 位，`ELF64_R_TYPE` 与 `0xffffffff` 相与。说明无后缀十六进制常量在本模型中的类型，以及转换后两个结果的类型。`r_offset` 和 Rela 的有符号 `r_addend` 均未出现在两条宏式中。只用解出的高半部与下表五个模型键作数值相等比较，低半部保留为重定位类型号。H L160–161 的 ELF32 重定位宏拼写带行注释。取值的授权止于本表内的整数，槽位键只参与相等比较。

下表给出五个模型键，用于把符号属性字节与重定位记录中解出的索引作数值对应。每个字节先按位移及掩码计算，再从原题给两位十六进制的两个字符独立还原。用 `16×绑定号+符号类型号` 回拼，按固定宽度读回原字节。

| 例 | 模型键 | 原字节 | 绑定号／符号类型号 | H 表中对应名 |
| --- | --- | --- | --- | --- |
| A01 | `00000000` | `00` | 0／0 | STB_LOCAL、STT_NOTYPE |
| A02 | `00000001` | `12` | 1／2 | STB_GLOBAL、STT_FUNC |
| B01 | `00000002` | `21` | 2／1 | STB_WEAK、STT_OBJECT |
| B02 | `00000007` | `26` | 2／6 | STB_WEAK、STT_TLS |
| B03 | `80000001` | `f5` | 15／5 | 绑定在给定三项中无匹配、STT_COMMON |

对 C 的每行，一路按源式以 64 位无符号值运算，另一路从题给 16 位十六进制拼写切为两个八位组分别转数，用 `索引×2^32+重定位类型号` 数学回拼。源码宏只提取字段，逆式是本合同比对方法。逐例列两路取值、回拼、差量与键匹配结果。C01/C02 用同一信息值核两种记录，只有 C02 的载体有加数。C03 两个半部各自的首位均为 1，C04 保留低半部全 1。C05 的索引在题给五键中无匹配。符号类型和重定位类型属于两组字段，C01 的两个数值 2 分别注明来源。十六进制值用定宽字符串或无损整数。

| 例 | 载体／题给加数 | `r_info` | 索引 | 重定位类型号 | 高半部与题给键比较 |
| --- | --- | --- | --- | --- | --- |
| C01 | Rel | `0000000100000002` | `00000001` | `00000002` | A02 |
| C02 | Rela／−3 | `0000000100000002` | `00000001` | `00000002` | A02 |
| C03 | Rela／9 | `8000000180000000` | `80000001` | `80000000` | B03 |
| C04 | Rel | `00000007ffffffff` | `00000007` | `ffffffff` | B02 |
| C05 | Rela／0 | `0000000300000001` | `00000003` | `00000001` | 给定集合无匹配 |

## 八个正式定义与普通定位

H 为 `time@a039d9803ade:mykernel/include/uapi/linux/elf.h`，Blob `eff5e1ff56b8`。E01–E08 的完整定义和引文各为同一物理行。每行含末尾 LF。表中给原字节 SHA-256 短12、字节数及 TAB 数。正式标签只出现在 `evidence.md`，每个以完整仓内路径与唯一宏名标识，紧随逐字原窗。每个标签只支持表中该行的窄主张。

| ID | 宏 | 定义及原窗行 | SHA-256 短12 | 字节／TAB | 原窗所证 |
| --- | --- | ---: | --- | ---: | --- |
| E01 | ELF_ST_BIND | 132 | `88d7c5fbadd9` | 36／3 | 右移四位 |
| E02 | ELF_ST_TYPE | 133 | `56f502f99cf7` | 51／3 | 显式无符号转换及低四位掩码 |
| E03 | ELF32_ST_BIND | 134 | `754d41052fa4` | 41／2 | 转交 ELF_ST_BIND |
| E04 | ELF32_ST_TYPE | 135 | `c1d1aed2be72` | 41／2 | 转交 ELF_ST_TYPE |
| E05 | ELF64_ST_BIND | 136 | `d69f9e384d58` | 41／2 | 转交 ELF_ST_BIND |
| E06 | ELF64_ST_TYPE | 137 | `8c82ac76b863` | 41／2 | 转交 ELF_ST_TYPE |
| E07 | ELF64_R_SYM | 163 | `dbfc69dcb97b` | 36／2 | 右移 32 位 |
| E08 | ELF64_R_TYPE | 164 | `c550fccfeb8e` | 42／2 | 保留掩码所选位 |

八个原窗按上表连拼为 329 字节、8 LF、18 TAB，摘要 `6545dc229b0d`。下列是普通定位，分别给出物理行及直接支持的主张。H L5、15–23 的包含名与 ELF64 候选别名，L119–130 的编号，L159–170、172–190 和 L192–210 的注释边界与实际成员。K 为 `mykernel/include/linux/kernel/types.h`，Blob `ef531baa8317`，L5–8、101–102 涵盖守卫和 `unchar` 的候选拼写。T 为 `mykernel/include/uapi/asm-generic/int-ll64.h`，Blob `14802a5ae5f4`，L14、26–35 涵盖条件及 32/64 位候选整型拼写。普通定位不计入 P6。实际活动头、工具链、ABI、对象排列与实际文件处理按待证项登记。[H 的八个宏及相邻声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/elf.h#L119)

## 历史条目怎样接续

180 待证件逐项承接 `exec@6ffe327fdab7` 的 179 `deferred-findings.yaml`，Blob `0366cee79d7c`。任一成果引用一个历史事实、待证、闭项或重启条件时，**在该成果本件**给出原全限定 ID、固定分支／提交、完整仓内路径、Blob 及该条物理行。一个件内可用能就地解开的来源键。新独审从所在件的消费处核对原项。历史批号、总区间或另一件中的索引都不能独自通过逐项检查。[179 待证件](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml#L340)

| 179 件中的条目，保持原全限定 ID | 对应物理行，顺序逐项对应 |
| --- | --- |
| R173-01（174判闭）、R174-01（175判闭） | 341–362、363–382 |
| R175-01、R175-02（176判闭） | 383–402、403–422 |
| R176-01、R176-02（177判闭） | 423–444、445–466 |
| U174-01、U174-02 | 468–486、487–505 |
| U175-01、U175-02 | 506–524、525–543 |
| U176-01、U176-02 | 544–562、563–581 |
| U177-01、U177-02 | 582–600、601–619 |
| MyOS2:178:U178-01、U178-02、U178-03、U178-04 | 621–647、648–675、676–702、703–731 |
| MyOS2:179:U179-01、U179-02 | 733–773、774–814 |

简写以旧件每个条目自己的 `qualified_id` 展开，保留原项目和批次前缀。六项文档闭项同时保留原主审的归属与定位。14 项技术待证逐项保留原状态、种类、前提、已知、未知、影响、静态和运行阻塞、重开条件，可用逐项指针引用固定正文。179 的 U179-01 限实际活动头、工具链、属性与 ABI，U179-02 限题外实参、真实调用、磁盘、固件及启动。两项 179 文档退回另从已采纳的 179 主审取证。180 新增项按实际需留，区分编译环境和题给值域以外的真实 ELF 对象及其处理。

## 六件交付与复验

只在 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/` 新增下列六件。实际接收时读取 X14 同轮正式发表的 179 主审、180 合同及检查点，从发令提交补入三个文件的真实对象和行界。

| 成果 | 在本件能独立复验的内容 |
| --- | --- |
| `MANIFEST.md` | 六件及职责、实际派单、作者本人首次 G00、固定头、写区、16 项规范与 MA/Mne 个人读账、两组金丝雀、P1/P6/P9、运行状态与署名。只对最终六件计算总账，自己的对象号留给外部冻存回执。 |
| `kernel-elf-info-fields.md` | R179-01 的三行勘误及逐项来源，A/B/C 三个专题、十行原数和双路结果，数值名称归属、真实源码与模型前提。 |
| `facts-and-boundaries.yaml` | 五个字节与五个信息值的唯一 case ID、输入类型、两路输出、反拼、C 的命中／未命中，按整数或字符串无损保存。节点与边的数据表分别记录源码转交、提取与纯数学比对。 |
| `kernel-elf-info-fields-paths.dot` | 可独立从 H/K/T 和本合同重建的图。写出四条包装转交、两个结构的 r_info 到高低半部及五键比较的方向、守卫、值式和依据。只比较文本和属性。 |
| `deferred-findings.yaml` | R179-01、R179-02 各自的原裁定、开放状态、180 补正位置、送独审批次，保留原判闭六项与14个技术待证的逐项来源、状态和重启依据。 |
| `evidence.md` | R179-02 的旧证据来源勘误、两份旧图的真实身份及四条双侧原字段，八个正式定义窗、普通定位、两法重算、两份 **180 新图** 的固定身份及新增图核比。从实际已冻结的成品取数。 |

事实件和 DOT 各自依赖固定源码、历史输入中本件确有消费的条目及本合同。两个新图先定稿并冻结原字节，证据件才分别解析。在证据件自己的 `inputs_read` 和对象索引内，同时登记 179 旧图与 180 新图各自的完整路径、Blob 短12、实际图段。180 成品发表前以冻结候选 Blob、结果路径和本批实署名绑定，发表后用实际执行提交逐件再核。这样能先取得两张新图的稳定身份，再定稿证据件，最后冻结清单。未来提交号只在实际产生后登记。

两份新图按唯一节点 ID 比标签、种类，按唯一边 ID 比起点、终点、种类、条件、值式、证据锚。分别报告重复、两侧独有项和字段差量，从实际数据摘取三条示例并给双方真实行号，分别为一条 ELF32 包装转交、一条 Rela 成员至 `r_info` 解码的值来源、一条 C05 与题给键的无匹配结果。图上以题给关系标清查键，实际文件、符号内存访问及重定位操作均在范围以外。各件如消费历史结论、源码或其他已冻存的成品，按本件逐一登记并能在消费位置解回原文。

六件按公约各带十一项来源字段，即 `task_id`、`track_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`。Markdown 用前置头，YAML 用根字段，DOT 用首部合法注释。写明本批 followup、实际作者和任务 UUID、可见客户端及其强度、后台证明状态与实际发表人。公约输入用相对仓库根的路径，公开来源留短12。实际编译、链接、加载、文件 I/O、项目脚本、Graphviz、VM 均为 `NOT_RUN`。

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P9 第1至5项及第13项在可读范围内逐件核 P1、原窗、逐条来源、行界、真实标签数和强制锚。六件以不区分大小写的连续40位十六进制扫描计零命中。P6 从最终六件重新识别标签，由固定源码的唯一宏和定义边界回取原字节，LF、空格、TAB 计入比较。六件顺序的目标标签数为 0、0、0、0、0、8。实际全合时作者才填 8/8/0。P9 第6项核可解析外源及检索句柄，第7、8项按下节分列，第9、10、12项记录纯分析及实际交付形态的适用性，第11项核运行声明。完整本地 P9 与项目运行均为 `NOT_RUN`。

## 历史金丝雀和当前引用

| 用途 | `mykernel/scripts/options_flags.cmake` | `mykernel/debug/panic.c` |
| --- | --- | --- |
| 固定 time `a039d9803ade` 对照历史合同 | L41，Blob `6019436417ad`，原行摘要 `cbbe2a0a6613` | L79，Blob `2e9d5b195559`，原行摘要 `fbc05cdd7f27` |
| 历史 master `e8e60cd19540` | L40，Blob `69f129d529fe`，原行摘要 `c507a180ec1d` | L79，Blob `a66882bf491d`，原行摘要 `274d8814828a` |
| 现行 direct master `265f8a5a04cd` 对照固定 time | 两端同 Blob `6019436417ad`，L41 原行各命中一次 | 两端同 Blob `2e9d5b195559`，L79 原行各命中一次 |

历史两侧各取本侧原行，按 LF 定义全文行比较，两处均为本侧 1、对侧 0。`265f8a5a04cd` 第一父为旧 master，第二父为固定 time，整树 `6573fbc8756d` 的 `agent-workspace/` 来自第一父，其余文件与第二父逐项相同。实时 P9 第7项文本排他条件已失效。作者的清单分别保存历史原文和当前两处同 Blob，实时身份从四个完整 `refs/heads/…` 名与各自提交对象确认。首次 G00 和发表前后分别重取，不用 PR base 元数据或原行差异替代。`startup_selfcheck_quote` 从实际 direct master 的 `agent-workspace/conventions.md` L6 逐字取得，另列 `read_channel`。[179 已冻结的两组基线](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/MANIFEST.md#L918)

## 发令与身份

1. X14 同轮仅在原 lead 新增 179 主审、180 合同和检查点，经原 PR17 发令、PR16 导航及其 G04 后，本窗口计 1/5。第 180 批作者由 X14 在此次回读后真实派单，绑定实际 UUID 及唯一作者标记。窗口止于第 183 批裁定和 184 合同回读，184 停在派作者前。设计交回时首发新增计零。
2. 作者本人按实际派单从固定入口接收规则与三件，采首次 G00，核 `refs/heads/agent/MYOS2-LEAD-002` 的发令提交、`refs/heads/claude/dazzling-cori-q0dnyt` 的唯一执行父 `6ffe327fdab7`、`refs/heads/time` 和 `refs/heads/master`。核空结果目录、单写权、原 PR16 Open/Ready 和 PR17 Open/Draft，正文与顶评、reviews、行评各类至空页，作者标记写前零命中。临写再核实际头与原讨论，冲突只暂停受影响的写入。历史 179 首次 G00 和本合同设计校验均保留原时点。
3. 实际 Sol/max 作者签署六件并交短 Blob、总字节、P1/P6 和自检原件。X14 独占远端发表，核唯一父、旧 2404 个非树条目的路径、类型、模式、对象号逐项保留，新增仅六件。按 63 号先确认远端实际效果，再有限恢复。作者本人从固定提交、活动分支 Contents、API Blob 复核六件原字节，核原两 PR 全页与唯一回执，交 `READY_FOR_MAINLINE_REVIEW`、`mainline_acceptance=PENDING`、`STOP_WRITING`。
4. 之后由独立 Astra/max 审阅，实例与作者、合同设计者分开。审阅者独取八个定义窗、十个数例、两种新图和对应历史输入，按两条逐件判闭条件分别裁定 R179-01、R179-02 以及各自剩余问题，分别签技术与正式裁定。X14 核验后采纳。源码、外围分支及其构建测试环境均由其原工作安排管理。

设计署名　`MYOS2-LEAD-002-CODEX-DESIGN-180`，后台实例 `01a2687b-f982-73e3-985a-2e52f7b4e1c7`。派单登记 `gpt-6.2-astra / max`，后端独立证明 `UNATTESTED`。本人读取 16 项项目规范，工作令至第 31 条 L610，MA 共用 1.1-r10.359 合本 L1–572 及接收说明、Mne 局部接收和命名规则。逐件读账与设计依据在 X14 本机保全。X14 主对话的派单登记为 `gpt-6.3-astra / ultra`，负责发表。日期为 2026-12-12，上海时间。
