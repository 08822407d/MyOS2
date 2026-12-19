---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PACKED-BCD-174
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
open_questions: []
phase: 2
authored_by: MYOS2-LEAD-002-CODEX-EXEC-34
author_instance_id: 01a23590-9951-73b0-94e8-20bd5c556891
author_role: 第174批后台作者
publisher_designated: MYOS2-A-X14
client_selected_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
record_type: kernel_packed_bcd_delivery_manifest
evidence_class: 固定源码、本人接收原页与作者静态自检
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
- agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
- agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
- agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/00-handoff.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/01-local-github-sync.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/03-MYOS2-A-X14-startup.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
- mykernel/include/linux/kernel/bcd.h
- mykernel/lib/bcd.c
- mykernel/include/linux/kernel/byteorder/generic.h
- mykernel/include/uapi/linux/swab.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/include/uapi/linux/byteorder/little_endian.h
- mykernel/include/uapi/linux/byteorder/big_endian.h
- mykernel/debug/panic.c
read_channel: isolated_local_git_object_and_worktree__github_rest_readonly_G00
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/
expected_unique_exec_parent_short12: 1cd9d0d67812
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  time_options: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  time_panic: "\tthis_cpu = smp_processor_id();"
  master_options: "\t-m64 -mcmodel=large -fPIE \\"
  master_panic: "\tthis_cpu = raw_smp_processor_id();"
self_check:
  verified_claims: 7
  quotes_reconfirmed: 7
  downgraded_to_inferred: 0
P1_text_long_hex_hits: 0
ordinary_locator_count: 28
D00:
- R173-01
new_D00: []
R173_01_author_status: CORRECTION_SUBMITTED_PENDING_INDEPENDENT_REVIEW
full_local_P9: NOT_RUN
runtime: NOT_RUN
task_received: true
guidance_refresh_completed: true
first_author_g00:
  status: PASS
  at: '2026-12-02T15:05:50+08:00'
  raw_archive: round-174/author-g00
  summary_sha256_short12: 8b0200614aaf
  refs_short12:
    lead: cdd563294349
    exec: 1cd9d0d67812
    time: a039d9803ade
    master: e8e60cd19540
  open_prs:
  - 16
  - 17
  prs:
    16:
      state: open
      draft: false
      merged: false
      head_ref: agent/MYOS2-LEAD-002
      cached_base_short12: de3bb1df906a
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      fourfield_discussion_fingerprint: e865634407eddf83
      pages_to_empty:
        issue-comments:
        - 11
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
    17:
      state: open
      draft: true
      merged: false
      head_ref: claude/dazzling-cori-q0dnyt
      cached_base_short12: de3bb1df906a
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      fourfield_discussion_fingerprint: 8fea8e01b24b1c00
      pages_to_empty:
        issue-comments:
        - 100
        - 100
        - 100
        - 49
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
  pagination_uses_since: false
  all_prior_discussion_equal: true
  present_unique_markers: 148
  absent_markers: 67
  zero_for_active_author_marker: MYOS2-LEAD-002-CODEX-EXEC-34 / CORE-KERNEL-PACKED-BCD-174 / FORMAL_DELIVERY
  zero_for_former_author_marker: MYOS2-LEAD-002-CODEX-EXEC-33 / CORE-KERNEL-PACKED-BCD-174 / FORMAL_DELIVERY
  other_174_markers_absent:
  - MYOS2-LEAD-002 / CORE-KERNEL-PACKED-BCD-174 / INDEPENDENT_REVIEW
  - MYOS2-LEAD-002 / CORE-KERNEL-PACKED-BCD-174 / D00_173_CLOSED
  result_directory_empty: true
  four_isolated_worktrees_clean:
  - lead
  - exec
  - time
  - master
  publisher_lock_free: true
  publisher_thread: 01a22f30-ddbe-7641-aeca-413102bb53f7
  contract_release_commit_short12: 9f88faad1f52
  contract_current_lead_short12: cdd563294349
  contract_blob_short12: 9b289dcf8025
receive_record:
  status: TASK_RECEIVED
  authority: 工作令 §31、Owner 恢复窗口及本席派单
  owner_resume_verbatim: 你按最新方式再推进5批次任务
  contract_activation: Owner 恢复与实际首次 G00 后执行
  profiles:
    project_guidance: required
    meta_agent_guidance: required
    mnemosyne_guidance: 'no'
    mnemosyne_receive_format: task_local_only
    mnemosyne_naming: required
  own_reading_ledger_in_manifest_body: true
  old_identity_preserved: 244 X14a / CODEX-EXEC-33 预派和零次旧标记
publication:
  snapshot: FROZEN_AUTHOR_CANDIDATE
  published: PENDING_PARENT_PUBLICATION
  actual_G04: PENDING_POST_PUBLICATION
  mainline_acceptance: PENDING
  stop_writing: PENDING_ACTUAL_G04
  write_retry_log: NO_AUTHOR_REMOTE_WRITE_ATTEMPT
  designated_publisher: MYOS2-A-X14
---


# 第 174 批 · 六件交付索引

本批给出正常整数模型下的 BCD 编解码、谓词和排序，以及 R173-01 的 17 条图差量。173 有界数值裁定保留，R173-01 正式判闭待独审及主线决定。

正式目标目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/`。父任务在原执行分支按该目录一次发表六件，作者冻结时的实际后置回读与主线验收均为待发生。

| 文件 | 用途 | 覆盖／消费方式 |
| --- | --- | --- |
| [MANIFEST.md](MANIFEST.md) | 索引、本人读账、接收与自检 | 先核固定基线与范围 |
| [kernel-packed-bcd.md](kernel-packed-bcd.md) | 技术说明与交叉核查 | 17 条修订、两类过滤、分支真值表、三专题、9 个编码输入与 6 个原始字节 |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | 结构化模型和补正 | 以 corrections_173 的旧件与本批差量同读 |
| [kernel-packed-bcd-paths.dot](kernel-packed-bcd-paths.dot) | 有类型与条件的图 | 读取 BCD 子图和 R173-01 可提取边，按 edge id 叠加 |
| [deferred-findings.yaml](deferred-findings.yaml) | 开放项和证据边界 | 原 R173-01 待判闭，新增 D00 为空 |
| [evidence.md](evidence.md) | 七个正式窗及普通定位 | 核完整定义、逐字原文、TAB 和 LF |

## 本人接收与适用规范

第 174 批临时后台作者 `MYOS2-LEAD-002-CODEX-EXEC-34`，实例 `01a23590-9951-73b0-94e8-20bd5c556891`。当前任务取自 244 固定合同、Owner 已恢复的当前窗口及主线登记派单。接收现场、规范本人刷新、候选交付与发表后回读分别记录。[244 合同](https://github.com/08822407d/MyOS2/blob/9f88faad1f52/agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md) · [正式发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7308086235)

工作令读至现行第 31 条与 EOF L610。阅读索引原止于 L574，仅用于其固定旧前缀校验。下表逐个取实际读取对象核字节。按 §25–26 采用共用 1.1-r10.359，正文 01–14、16 全部实读。§30–31 与当前派单约束分工、停点与唯一发表权。63 的核真实效果及有限恢复纪律适用于父任务发表。Mnemosyne 仅采用本席接收与命名口径，派单 canonical 和实例是实际身份，旧 X14a／X14b 字面是历史。任务局部显示为“第174批后台作者”。

### 十六份项目规范全文

| 路径 | 固定 Git 提交／Blob 短12 | 本人实读 |
| --- | --- | --- |
| `agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md` | `cdd563294349`／`ddc6117ded77` | L1–610 |
| `agent-workspace/README.md` | `cdd563294349`／`1deef3891013` | L1–52 |
| `agent-workspace/conventions.md` | `cdd563294349`／`ca21465d1319` | L1–63 |
| `agent-workspace/tasks/00-gpt-task-protocol-v2.md` | `cdd563294349`／`ebb0e304cf48` | L1–117 |
| `agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md` | `cdd563294349`／`4d22d565ab9e` | L1–108 |
| `agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md` | `cdd563294349`／`a0156f00594d` | L1–41 |
| `agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md` | `cdd563294349`／`9a8b0d039cef` | L1–45 |
| `agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md` | `cdd563294349`／`2dd70d822b3b` | L1–79 |
| `agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md` | `cdd563294349`／`3b92828411e5` | L1–68 |
| `agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md` | `cdd563294349`／`ae8f04daa248` | L1–58 |
| `agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md` | `cdd563294349`／`c84b0e04c524` | L1–65 |
| `agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md` | `cdd563294349`／`a66d24912f6f` | L1–68 |
| `agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md` | `cdd563294349`／`9ad1f8667620` | L1–140 |
| `agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md` | `cdd563294349`／`5f2b12f75534` | L1–59 |
| `agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md` | `cdd563294349`／`56dddd4d796d` | L1–67 |
| `agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md` | `cdd563294349`／`968a986742bb` | L1–122 |

### 共用全文的正式出处与局部接收／命名

| 来源 | 文件或归档成员 | 固定提交／Blob 短12 | 本人实读 |
| --- | --- | --- | --- |
| 08822407d/Meta-Agent | `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md` | `016ab9422da4`／`5118bd5f0696` | L1–17 |
| 08822407d/Meta-Agent | `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md` | `590e4eb16508`／`adf45318ba17` | L1–35 |
| 08822407d/Meta-Agent | `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md` | `590e4eb16508`／`a2ba14792c3d` | L1–33 |
| 08822407d/Meta-Agent | `current/behavior-guidance-entry.md` | `b234c6c91a2e`／`881fd8c1076e` | L1–49 |
| 08822407d/Meta-Agent | `agent-guidance/model-registry.md` | `b234c6c91a2e`／`0924de22a54d` | L1–94 |
| 08822407d/Mnemosyne | `README.md` | `273f02080353`／`03e50b9c9723` | L1–44 |
| 08822407d/Mnemosyne | `commands/receive-mnemosyne-handoff.md` | `273f02080353`／`4db4a5ceaaff` | L1–86 |
| 08822407d/Mnemosyne | `current/human-approved-spec.md` | `273f02080353`／`058bdbbe3ccb` | L1–272 |
| 08822407d/Mnemosyne | `notes/registries/project-research-display-name-registry-v0.1.md` | `273f02080353`／`725d789916fb` | L445–595 |
| 08822407d/Meta-Agent | `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!README.md` | `590e4eb16508`／`674f0eddb672` | L1–19 |
| 08822407d/Meta-Agent | `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md` | `590e4eb16508`／`bf1aa1bcdd26` | L1–94 |
| 08822407d/Meta-Agent | `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!FULL-RULES.md` | `590e4eb16508`／`f418cf329390` | L1–572 |

### 任务、历史与源码取证

| 路径 | 固定提交／Blob 短12 | 本人实读范围 |
| --- | --- | --- |
| `agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md` | `cdd563294349`／`9b289dcf8025` | L1–70 |
| `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md` | `cdd563294349`／`a4396779acd4` | L1–287 |
| `agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md` | `cdd563294349`／`6c46cca7c91f` | L1–150 |
| `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md` | `cdd563294349`／`f50c9a10ec95` | L1–155 |
| `agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md` | `cdd563294349`／`bba721868caf` | L1–74 |
| `agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/00-handoff.md` | `cdd563294349`／`5d11a4e98548` | L1–129 |
| `agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/01-local-github-sync.md` | `cdd563294349`／`392f21130113` | L1–209 |
| `agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md` | `cdd563294349`／`0352bdb51fce` | L1–92 |
| `agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/03-MYOS2-A-X14-startup.md` | `cdd563294349`／`6995c7d15dac` | L1–113 |
| `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml` | `1cd9d0d67812`／`67436182e088` | L2836–5437 总数及全图，结构化读取 |
| `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot` | `1cd9d0d67812`／`eccc04d24dc0` | L1–398 |
| `mykernel/include/linux/kernel/bcd.h` | `a039d9803ade`／`bd6628b4b74c` | L1–26 |
| `mykernel/lib/bcd.c` | `a039d9803ade`／`34d7c90a9361` | L1–11 |
| `mykernel/include/linux/kernel/byteorder/generic.h` | `a039d9803ade`／`1053028a0d63` | L1–209 |
| `mykernel/include/uapi/linux/swab.h` | `a039d9803ade`／`cdb1158ef2ec` | L1–310 |
| `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | `a039d9803ade`／`101d49bbd30f` | L1–42 |
| `mykernel/include/uapi/asm-generic/int-ll64.h` | `a039d9803ade`／`14802a5ae5f4` | L1–39 |
| `mykernel/scripts/options_flags.cmake` | `a039d9803ade`／`6019436417ad` | L1–85 |
| `mykernel/include/uapi/linux/byteorder/little_endian.h` | `a039d9803ade`／`22ef935d42e7` | L1–44、L90–103 |
| `mykernel/include/uapi/linux/byteorder/big_endian.h` | `a039d9803ade`／`c575127647d1` | L1–44、L90–103 |
| `mykernel/debug/panic.c` | `a039d9803ade`／`2e9d5b195559` | L43–94 |
| `agent-workspace/conventions.md` | `e8e60cd19540`／`ca21465d1319` | L1–10 |
| `mykernel/scripts/options_flags.cmake` | `e8e60cd19540`／`69f129d529fe` | L40–40 |
| `mykernel/debug/panic.c` | `e8e60cd19540`／`a66882bf491d` | L79–79 |

## 写前与发表边界

作者自检只覆盖序列化六件和固定输入，G00 是本人正式开工前取得的原始页。主线持原 lead 与 exec 的唯一发表权，按单父提交和唯一作者回执完成发表。实际 G04 由同一作者依据发表结果再做，随后交独审。完整本地 P9、工具链与运行结果待证。
