---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码、已采纳的 182 独审、题给扫描码与 TTY 读请求的静态模型
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-183
designer_task_id: 01a26901-ae3f-7f91-a3f6-5c93dd696879
publication_assignment: MYOS2-A-X14
coordinator_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
exec_parent_short12: 792c5000c8c5
lead_design_base_short12: 09e2f34ac907
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: PENDING_RELEASE_READBACK_AND_ACTUAL_DISPATCH
future_author_assignment: UNASSIGNED
future_author_G00: NOT_TAKEN
authorized_window:
- 179
- 180
- 181
- 182
- 183
last_authorized_execution: 183
hold_before_author: 184
adopted_182_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_182_formal: PASS_PENDING_LOCAL
adopted_review_sha256_short12: 7746d23e7261
D00: []
closed_in_182:
- R181-01
- R181-02
prior_technical_needs_evidence: 20
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/
six:
- MANIFEST.md
- kernel-keyboard-scancode-consumption.md
- facts-and-boundaries.yaml
- kernel-keyboard-scancode-consumption-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-pci-class182-reviewed-keyboard-scancodes183.md
read_channel: X14 专用本机固定 Git 对象、已留存的 GitHub 直接回应与独审原件。设计者另以只读 Git 取四个当前完整远端 ref，对照本机完整 commit 对象。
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
- mykernel/arch/x86_64/myos/keyboard.c
- mykernel/arch/x86_64/include/obsolete/keyboard.h
- mykernel/arch/x86_64/include/obsolete/device.h
- mykernel/drivers/char/myos_tty.c
- mykernel/drivers/char/tty_io.c
- mykernel/include/linux/device/tty.h
- mykernel/include/linux/kernel/bits.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-syscall-stdio-08/user-syscall-stdio.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/completion-ownership.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/81-user-completion-ownership-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md
input_identities:
  K: mykernel/arch/x86_64/myos/keyboard.c | a039d9803ade | Blob a40b5c7e56b3 | L9–24、73–86、133–141、146–165、167–279、284–424 | 六个修饰键、扫描码取值边界、分支、暂停序列和普通双列表
  H: mykernel/arch/x86_64/include/obsolete/keyboard.h | a039d9803ade | Blob 4cf407b6b28d | L23–30、48–49 | 表尺寸、特殊返回及取码掩码、表声明
  D: mykernel/arch/x86_64/include/obsolete/device.h | a039d9803ade | Blob a97a1162420f | L20–23 | 解析器原型
  T: mykernel/drivers/char/myos_tty.c | a039d9803ade | Blob 439f0c43b10f | L9–13、66–84 | 读回调、解析、暂存、复制调用和返回
  F: mykernel/drivers/char/tty_io.c | a039d9803ade | Blob 41084fc78b21 | L92–95、111–114、156–170 | tty 与 console 两张操作表的读入口及注册调用处
  P: mykernel/include/linux/device/tty.h | a039d9803ade | Blob 24b023cd1a80 | L526–530 | TTY 读回调原型
  B: mykernel/include/linux/kernel/bits.h | a039d9803ade | Blob cd48aca4a178 | L12–15 | 每字节位数的项目候选定义，ABI 仍待证
  '07': agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md | 792c5000c8c5 | Blob a208e4ed3c0c | L4–5、299–317
    | 旧控制台读与等待的边界，区分历史与本批新题
  08: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-syscall-stdio-08/user-syscall-stdio.md | 792c5000c8c5 | Blob e6836e77cdc0 | L4–5、34、453–458
    | 旧系统调用与读回调交界
  '53': agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/completion-ownership.md | 792c5000c8c5 | Blob 177d375ddccf | L4–5、34–35
    | 旧完成量与输入缓冲各计数的范围
  53E: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/evidence.md | 792c5000c8c5 | Blob 4bd6fc8848ac | L4–5、649–655 |
    原 CO53-C11 窗只锚最初取码
  53C: agent-workspace/lead/MYOS2-LEAD-002/81-user-completion-ownership-contract.md | 09e2f34ac907 | Blob 896858fcd14d | L7、92–96 | 旧合同对键盘的完成量范围
  95C: agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md | 09e2f34ac907 | Blob 70f344156c84 | L6、46–49 | 内置控制台输出及排除键盘的范围
  C252: agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md | 09e2f34ac907 | Blob c52b3fdee126 | L2–45、226–234、260–277、299–320、349–367
    | 182 合同身份、实际边界、证据与发表条件
  FLAGS_T: mykernel/scripts/options_flags.cmake | a039d9803ade | Blob 6019436417ad | L1–79 | 本题固定构建选项及历史原行
  FLAGS_H: mykernel/scripts/options_flags.cmake | e8e60cd19540 | Blob 69f129d529fe | L40 | 历史排他见证
  FLAGS_M: mykernel/scripts/options_flags.cmake | 265f8a5a04cd | Blob 6019436417ad | L41 | 当前 master 选项原行
  PANIC_T: mykernel/debug/panic.c | a039d9803ade | Blob 2e9d5b195559 | L79 | 固定 time 见证
  PANIC_H: mykernel/debug/panic.c | e8e60cd19540 | Blob a66882bf491d | L79 | 旧 master 见证
  PANIC_M: mykernel/debug/panic.c | 265f8a5a04cd | Blob 2e9d5b195559 | L79 | 当前 master panic 见证
  START: agent-workspace/conventions.md | 265f8a5a04cd | Blob ca21465d1319 | L6 | 当前 direct master 启动原句
  M182: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/MANIFEST.md | 792c5000c8c5 | Blob 9c0a439d0f90 | L1–40 | 182
    冻结件字节核对及该件历史范围
  A182: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md | 792c5000c8c5 | Blob 8b2940326458
    | L1–40、449–461 | 182 冻结件字节核对及该件历史范围
  F182: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml | 792c5000c8c5 | Blob ad291d2c0da0
    | L1–40、2258–2367 | 182 冻结件字节核对及该件历史范围
  G182: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot | 792c5000c8c5 | Blob c9097f8cd628
    | L1–35 | 182 冻结件字节核对及该件历史范围
  D182: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | 792c5000c8c5 | Blob e4507e5d6c53 | L1–24、257–821
    | 182 冻结件字节核对及该件历史范围
  E182: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md | 792c5000c8c5 | Blob 4196496c75bc | L1–36、503–612
    | 182 冻结件字节核对及该件历史范围
design_rule_readback:
  personal_receipt_sha256_short12: 2ae53c6c4903
  profiles:
    project_guidance: required
    meta_agent_guidance: required
    mnemosyne_guidance: 'no'
    mnemosyne_receive_format: task_local_only
    mnemosyne_naming: required
  MA_release: 1.1-r10.359
  MA_body: 15 条全文，FULL-RULES L1–572
  work_order: §31 / L610
  individual_reads:
  - 00 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | L1–610 | Blob ddc6117ded77 | 选段 SHA-256 199d80aca4e3
  - 01 lead@09e2f34ac907 | agent-workspace/README.md | L1–52 | Blob 1deef3891013 | 选段 SHA-256 3eacc59b473a
  - 02 lead@09e2f34ac907 | agent-workspace/conventions.md | L1–63 | Blob ca21465d1319 | 选段 SHA-256 78cf52c177ed
  - 03 lead@09e2f34ac907 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | L1–117 | Blob ebb0e304cf48 | 选段 SHA-256 3a38f239f4a8
  - 04 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | L1–108 | Blob 4d22d565ab9e | 选段 SHA-256 87611ad53e68
  - 05 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | L1–41 | Blob a0156f00594d | 选段 SHA-256
    9fbdaf9a174b
  - 06 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | L1–45 | Blob 9a8b0d039cef | 选段 SHA-256 3c4665950f27
  - 07 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | L1–79 | Blob 2dd70d822b3b | 选段 SHA-256 a60f26834a71
  - 08 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | L1–68 | Blob 3b92828411e5 | 选段 SHA-256 4170527390d2
  - 09 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | L1–58 | Blob ae8f04daa248 | 选段 SHA-256
    e2f8e1ad062d
  - 10 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | L1–65 | Blob c84b0e04c524 | 选段 SHA-256 256e51a561a5
  - 11 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | L1–68 | Blob a66d24912f6f | 选段
    SHA-256 94610f2cbccc
  - 12 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | L1–140 | Blob 9ad1f8667620 | 选段 SHA-256 b48ecd092860
  - 13 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | L1–59 | Blob 5f2b12f75534 | 选段 SHA-256 078c013e797e
  - 14 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | L1–67 | Blob 56dddd4d796d | 选段 SHA-256
    15df133f06ce
  - 15 lead@09e2f34ac907 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | L1–122 | Blob 968a986742bb | 选段 SHA-256
    5663f6a293fe
  - 16 Meta-Agent@016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | L1–17
    | Blob 5118bd5f0696 | 选段 SHA-256 747381e11a89
  - 17 Meta-Agent@590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md |
    L1–35 | Blob adf45318ba17 | 选段 SHA-256 d93ef66c34dc
  - 18 Meta-Agent@590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
    | L1–33 | Blob a2ba14792c3d | 选段 SHA-256 2895ff5b585b
  - 19 Meta-Agent@b234c6c91a2e | current/behavior-guidance-entry.md | L1–49 | Blob 881fd8c1076e | 选段 SHA-256 b6f90a7ded46
  - 20 Meta-Agent@b234c6c91a2e | agent-guidance/model-registry.md | L1–94 | Blob 0924de22a54d | 选段 SHA-256 d028276fd654
  - 21 Mnemosyne@273f02080353 | README.md | L1–44 | Blob 03e50b9c9723 | 选段 SHA-256 6470d9888f7e
  - 22 Mnemosyne@273f02080353 | commands/receive-mnemosyne-handoff.md | L1–86 | Blob 4db4a5ceaaff | 选段 SHA-256 27c9c8ae49f3
  - 23 Mnemosyne@273f02080353 | current/human-approved-spec.md | L186–205 | Blob 058bdbbe3ccb | 选段 SHA-256 2bdde7d5727a
  - 24 Mnemosyne@273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | L445–595 | Blob 725d789916fb | 选段 SHA-256 cac638b16b60
  - 25 MA 1.1-r10.359 | README.md | L1–19 | Blob 674f0eddb672 | 选段 SHA-256 2022395d8ee4
  - 26 MA 1.1-r10.359 | archive/agent-guidance/norm-candidates/README.md | L1–94 | Blob bf1aa1bcdd26 | 选段 SHA-256 8a04c2610fe0
  - 27 MA 1.1-r10.359 | FULL-RULES.md | L1–572 | Blob f418cf329390 | 选段 SHA-256 c875594cc212
design_evidence:
  owner_turn: 01a2685d-f24d-7a82-bc58-d4b769f61f55
  owner_resume_sha256_short12: ebf56413eaba
  design_dispatch_sha256_short12: 4df4ba781494
  state_sha256_short12: 1c2d10b34ab2
  review_handback_sha256_short12: 868cfaef1dfb
  review_original_lines: 99–117、119–133、134–145、201–225
  after_exec_sha256_short12: e8610dc6363e
  freeze_objects_sha256_short12: 52a780d8a1bb
  author_stop_sha256_short12: dfbff40e4224
  direct_refs_checked_at: '2026-12-12T14:54:12+08:00'
  direct_ref_commit_short12:
    refs/heads/agent/MYOS2-LEAD-002: 09e2f34ac907
    refs/heads/claude/dazzling-cori-q0dnyt: 792c5000c8c5
    refs/heads/time: a039d9803ade
    refs/heads/master: 265f8a5a04cd
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  historical:
    time:
      flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      panic: "\tthis_cpu = smp_processor_id();"
    old_master:
      flags: "\t-m64 -mcmodel=large -fPIE \\"
      panic: "\tthis_cpu = raw_smp_processor_id();"
  current:
    time:
      flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      panic: "\tthis_cpu = smp_processor_id();"
    direct_master:
      flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      panic: "\tthis_cpu = smp_processor_id();"
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
open_questions:
- 二十项技术待证分别按原证据与重开条件续存。
- 活动编译配置、字符编码及 ABI，真实扫描码可用性、并发、设备与用户空间复制效果仍待各自记证。
---

# 第 183 批合同　键盘扫描码的消费与 TTY 读出的字节

维护键盘映射时，一串扫描码能产生几个 TTY 字节？左右 Shift 有重叠时，下一个普通键取哪一列？特殊键成功返回的小整数会怎样进入读缓冲？本批在固定内核上沿一次 TTY 读请求回答这些问题。交付边界是提供给复制函数的临时缓冲和回调的返回表达式。一个作者、一次独审、八个独立输入、六件成果。[键盘解析函数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L167) · [TTY 读回调](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L66)

## 已采纳的 182 裁定

182 执行提交 `792c5000c8c5` 的六件总计 212,511 字节，作者本人已回读停笔。独审 `MYOS2-LEAD-002-CODEX-REVIEW-182`（`01a268f4-fade-7e93-abca-a3a2501d7eb0`，`gpt-6.2-astra / max`）复核八组 PCI 读数、38 节点 53 边的两份成品图及 P6 的 12/12/0。X14 已采纳有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 与正式裁定 `PASS_PENDING_LOCAL`。完整本地 P9 与实际运行均为 `NOT_RUN`。[182 执行提交](https://github.com/08822407d/MyOS2/commit/792c5000c8c5) · [作者正式回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7646404139)

| 文档项 | 裁定及直接依据 |
| --- | --- |
| R181-01 | `CLOSED`。182 独审原件 L119–133 分别读取事实件 `ad291d2c0da0` L2258–2367 与证据件 `4196496c75bc` L503–612。C04 的数学余量与源式提前返回后的未求值字段已分别记录，88 个标量叶值相合。[事实件](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml#L2258) |
| R181-02 | `CLOSED`。182 独审原件 L134–145 分别核 07、95、115 的历史任务标识原行和相应正文，再核 182 主件自身的输入账与三处消费位置。54 和 115 证据各保留其原作用。[182 主件](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md#L449) |

182 收束时文档未结项 D00 为空。作者冻结待证件的两个 OPEN 属于独审前时点。发表版 182 主审将在同一 lead 提交中包含 X14 采纳说明和具名独审原件。183 作者须在首次 G00 从实际 lead 对象重新定位主审标识、两项裁定和相应原文。下文的审前原件行号只定位署名原件。

## 源码边界与既有工作

源码键、文件路径、Blob 和物理范围见合同头。K 是解析函数及两张数据表所在的 `keyboard.c`。H 是该文件直接包含的 `keyboard.h`。D 是解析器原型。T 是 `myos_tty_read`。F 的两张操作表及 `tty_init` 定位 T 的两个读入口，P 是 T 的原型。B 提供本树每字节位数候选定义。首先回读 H L23–30、48–49，K L24、73–78、146–165、167–279、284–424，T L66–84 与 F L92–95、111–114、156–170。两个操作表与各自的注册调用配对，注册是否成功留待实际证据。[头文件常量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/obsolete/keyboard.h#L23) · [普通键表和暂停键序列](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L284) · [两个读入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/tty_io.c#L92)

07 的 `CORE-USER-BOUNDARIES-07` 主件 L4、299–317 已追到 T 的非零计数和取码等待。08 的 `CORE-USER-SYSCALL-STDIO-08` 主件 L4、453–458 已定位系统调用至 T 的边界。53 的 `CORE-USER-COMPLETION-OWNERSHIP-53` 主件 L4、34–35 和证据件 L4、649–655 核过完成量、输入缓冲计数与一次初始取码。其 81 号合同 L7、92–96 把上游限于证明重复调用所需的位置。95 的 133 号合同 L6、46–49 处理控制台输出。在设计时对 lead `09e2f34ac907` 本主线目录 786 个文件和 exec `792c5000c8c5` 本执行工单目录 1,252 个文件逐字检索 `keycode_map_normal`、`pausebreak_scode`、`FLAG_BREAK`、`PRINTSCREEN`，两处各词均为零文件命中。对 `kbd_parse_scancode` 的同范围检索则在 exec 命中五件。此次的新分析从普通表、特殊标记和修饰键分支重算每一段输入与 TTY 字节之间的对应关系。[07 原件](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md#L299) · [53 原件](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-completion-ownership-53/completion-ownership.md#L34)

## 八个题给读请求

每行从全新的读请求起步。六个持久状态按 `shift_l, shift_r, ctrl_l, ctrl_r, alt_l, alt_r` 排列，初值均为零，一行内跨解析调用延续。K L73–78 是各零值的源码依据，案例起点由题给。每次成功取得一个给定字节，按表从左向右消费。十六进制列是一列返回值。初始内部对象、临时缓冲及表在模型范围内有效，只有一个不受并发更改的读取者。题给普通字符采用 ASCII 执行字符集和八位字节。所用 `int`、`long`、`size_t` 足以表示案例中的小整数。请求复制时按不透明函数正常返回处理，提交字节、复制返回值和实际用户空间状态各自记录。

| 案例 | count | 已给的字节，十六进制 | 核对重点 |
| --- | ---: | --- | --- |
| K01 | 2 | `1e 9e 02` | 普通字母按下、同键释放、数字键。每次取码和 T 写入分别计数。 |
| K02 | 2 | `2a 36 aa 02 b6 02 1e` | 两个 Shift 先后按下，左键先释放。对比两次相同数字行的列、写入值及请求结束时的剩余输入。 |
| K03 | 2 | `1d 38 1e 9d b8 1e` | 左 Ctrl、左 Alt 与普通字母。核四次修饰状态更新、两次选列及两次写入。 |
| K04 | 5 | `e0 1d e0 38 1e e0 9d e0 b8` | 右 Ctrl、右 Alt 的按下和释放。将 E0 路写入的左右状态、返回标记与 T 实得字节逐一对照。 |
| K05 | 2 | `e0 2a e0 37 e0 b7 e0 aa 1e` | Print Screen 的完整按下和释放。分清两次的局部 make、key、持久状态与 T 计数，标出未消费尾字节。 |
| K06 | 1 | `e1 1d 45 e1 9d c5 1e` | Pause 的首字节、五次表尾比较、局部 key、终点及剩余输入。 |
| K07 | 3 | `48 e0 48 3a 1e` | 普通 48 的两列表、E0 48 的 switch 默认返回、3a 的零表项及普通字母，核四次解析与写入的关系。 |
| K08 | 2 | `1e e1 1d 45` | 先有一个普通字符，随后 Pause 的后续取值缺资料。给出已写的内部前缀、下一次所需输入位置、局部变量、请求当前停止点。 |

K08 的字节表到此为止。所需后续字节的返回、未完成的解析返回、外层完成与复制状态分别记为“未给定”或“未到达”。内部已存的字节、已完成的解析次数、已取得的字节数，以及已提出但尚无返回值的取码请求分别计量。仅就固定文本和题设下的求值给结论，实际阻塞时长及后续输入属于技术待证。

**两份独立复算。** 一路按 K 的控制流顺序从原始字节手工或用独立的纯数据算术推导，再接 T 的循环。另一路从 H、K 的字面常量、普通映射及特殊分支重新建立“输入段／状态／输出候选”表，从同一八行题设独立分组，单独应用 T 的非零过滤和配额停止规则。每个普通行登记行号、两项字面、选择前的 Shift、零基列及平坦下标。按源码控制流记录对左右 Ctrl、Alt、Shift 的更新。特殊前缀分支还要核 `if(key == 0)` 的二次判断和本次实际求值。每次解析记录其输入起止、进入和返回的取码次数、局部 make/key 有意义的赋值、前后六状态、普通表访问与 T 的写入下标。经过条件但未求值的字段给出原因。题给数值关系与 C 中实际访问分列。

每例汇总输入字节、未用后缀、解析调用及完成数、暂存的确切字节及顺序、counter、传给 `copy_to_user` 的长度和已到达的回调返回表达式。两条路逐案逐字段比较，分歧列实际输入与源码位置。可合用一张变化表与一张独立核对表。临时缓冲的计数、复制返回值与用户可观察结果保留各自证据等级。这个模型的工程用途是判断修改一个表项、特殊键值或 T 的过滤条件时，哪个请求的结果和消费位置会改变。

## 引文、交付与核收

E01–E12 是本批交付的十二个正式 P2/P6 窗，均在相应函数定义体内。每行散列含该段原始行末 LF，TAB、空行、缩进保持原字节。正式引文集中于 `evidence.md`，一窗一条，附唯一证据键、定义范围、逐字引文与它直接支持的断言。合同本身 0/0/0。

| 窗 | 源键／函数 | 物理行 | 字节／TAB | SHA-256 短 12 | 可核动作 |
| --- | --- | --- | --- | --- | --- |
| E01 | K / `kbd_parse_scancode` | 174–176 | 57 / 4 | `b0bbbea660dc` | 首次取值与 E1 入口 |
| E02 | K / `kbd_parse_scancode` | 178–181 | 95 / 10 | `d1dad4f542ae` | 标记初值，固定尾序列的逐次读取和比较 |
| E03 | K / `kbd_parse_scancode` | 194–198 | 91 / 27 | `54bc0449b757` | Print Screen 按下的内层匹配与赋值 |
| E04 | K / `kbd_parse_scancode` | 202–206 | 119 / 26 | `b05c0e17dffe` | Print Screen 释放的两个匹配与赋值 |
| E05 | K / `kbd_parse_scancode` | 210–213 | 81 / 15 | `51ce1ecfa52c` | 右 Ctrl 按下后写状态和返回标记候选 |
| E06 | K / `kbd_parse_scancode` | 241–243 | 89 / 4 | `63e149cd9e2b` | 按下或释放条件与双列表行起点 |
| E07 | K / `kbd_parse_scancode` | 245–248 | 65 / 7 | `8581b78881e7` | 左右 Shift 的或条件与所读列 |
| E08 | K / `kbd_parse_scancode` | 250–254 | 81 / 16 | `43496781f6b1` | 左 Shift 状态更新及本次键值 |
| E09 | K / `kbd_parse_scancode` | 272–275 | 51 / 16 | `41465a995c4d` | 常规释放时清空候选 |
| E10 | T / `myos_tty_read` | 71–74 | 79 / 6 | `24870dc79d09` | 按 count 调解析与判断非零 |
| E11 | T / `myos_tty_read` | 74–78 | 64 / 12 | `9edc4c0f31a9` | 非零时按原计数下标保存并递增 |
| E12 | T / `myos_tty_read` | 80–83 | 80 / 4 | `e77b2fa36a2b` | 保存复制返回值，释放，再返回计数 |

普通定位包括 H L23–30、48–49，D L20–23，B L12–15，P L526–530，F 两张操作表及初始化，K 的六字段、表定义、暂停序列、八例涉及的全部表行和 K L167–279 的分支。程序常量来自 H，表行按实际初始化顺序编号。正文与证据中给出 K02、K05、K08 三处从题给输入到结果或停止点的完整示例。输入题表在合同实际发表后绑定其 lead 提交、Blob、物理行和键 I183。需要的守卫、局部赋值或条件若落在正式窗以外，以普通定位补足。纳入历史身份的成品要同时列出原标识所在行和实际消费的正文范围。

执行发表仅新增 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/` 下这六件。Markdown 前置头、YAML 根字段、DOT 首部合法注释均按本件消费填写 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、date、base_snapshot、inputs_read、status、open_questions。各件注明内容作者、实际 UUID、界面可见配置、后端认证状态和发表经办，所用输入各有仓库相对路径、短提交、短 Blob 或本机原件摘要、物理范围及用途。

| 文件 | 验收内容 |
| --- | --- |
| `MANIFEST.md` | 六件、作者实收及首次 G00、逐件读账、四头两 PR、历史与实时见证、八例覆盖和 P1/P6/P9 各状态。自身最终 Blob 从外置回执绑定。 |
| `kernel-keyboard-scancode-consumption.md` | 面向内核维护者的八案表，普通、扩展、等待三个边界及改表影响。用固定旧件给出 07、08、53 与本批各自覆盖。 |
| `facts-and-boundaries.yaml` | 八组题给值、逐次状态与取值位置、两路结果与差异、两表到读回调的联系、图节点与有向边。各案例可复原。 |
| `kernel-keyboard-scancode-consumption-paths.dot` | 同一组节点及边，区分取码、控制、状态赋值、数据与题给资料耗尽的建模边。 |
| `deferred-findings.yaml` | 182 已判闭两项、八项更早判闭和二十条技术待证分别继承。本批新增技术待证与文档裁定分开。 |
| `evidence.md` | 十二个定义体窗、普通定位与独立复算，双份冻结图的逐字段核对、三处关键边的实际字段和定位。 |

两图至少表达普通行与列、修饰键前后态、E0 与 E1 的分组、特殊键常量、零值过滤、非零储存、配额停止、等待下一给定字节的边界。以稳定 ID 逐一核两个实际成品中的节点 `id,label,kind`，以及边 `id,source,target,kind,condition,value_expr,evidence_keys`。证据键按约定的集合或次序归一，指明采用哪一种。先冻结两件再分别解析原字节，证据件自行登记两件完整仓库相对路径、预发表 Blob 和准确图段。给出各自计数、重复、缺项、多项、悬空端点、未解证据键与各字段差异。具体列出 K02 在左 Shift 释放后选择列、K05 的 Print Screen 释放到 T、K08 最后一次取码请求到模型停止三个从原始字节可复核的图段，逐段同时定位 YAML、DOT 和直接源码。分别标清真实控制流边与建模边，避免把不完整输入画成一次真实返回。Graphviz 为 `NOT_RUN`。

## 前批事项与重开条件

来源 D182 即 exec `792c5000c8c5` 的 `kernel-pci-class-dispatch-182/deferred-findings.yaml`，完整路径见头，Blob `e4507e5d6c53`。下表各段均为其物理行。两项现行判闭再以实际发表的 182 主审逐项定位，八项旧判闭保留原裁定者与出处。本批继承时 D00 为空。保留每个实体的完整 ID、种类、状态、适用前提、已知与未知、影响及重开所需证据。可按条引用原文，引用要能直接回到完整字段和裁定源。作者的技术分析与独审的文档判闭各自署名。

| 实体 | 逐项原范围 |
| --- | --- |
| R181-01、02 | D182 L268–283、284–298 为作者交付时点，182 独审原件 L119–133、134–145 各自判闭。 |
| R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 | L300–327、328–346、347–367、368–388、389–409、410–430、431–458、459–486。 |
| U174-01/02、U175-01/02、U176-01/02、U177-01/02 | L488–503、504–519、520–535、536–551、552–567、568–583、584–599、600–615。 |
| U178-01/02/03/04、U179-01/02、U180-01/02、U181-01/02 | L616–631、632–647、648–663、664–679、680–695、696–711、712–727、728–743、744–759、760–775。 |
| MyOS2:182:U182-01、MyOS2:182:U182-02 | L777–793、794–809。前者需实际翻译单元、工具链与 ABI，后者需真实设备、各次 PCI 配置读数、活动表及入口观测。 |

新题可按各自重开条件登记两类 `needs_evidence`。第一类需实际翻译单元、活动头、执行字符集、目标 ABI 或可核产物。第二类需相应授权下的字节可用性、设备配置、并发读取者与用户层可观察结果。分别注明本批已经从固定文字与题设获得什么。这些技术项独立于本窗末批的正常封账。[182 待证件](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L262)

## 分支身份、P9 与五批停点

| 比较 | 构建选项行 | panic 原行 | 身份依据 |
| --- | --- | --- | --- |
| 固定 time `a039d9803ade` 与历史 master `e8e60cd19540` | time L41 Blob `6019436417ad`，旧 master L40 Blob `69f129d529fe` | 各 L79，分别 `2e9d5b195559`、`a66882bf491d` | 完整原行在合同头。两种原行在本侧分别 1 次，对侧 0 次。 |
| 固定 time 与当前 direct master `265f8a5a04cd` | 两侧 L41 同 Blob `6019436417ad`、同原行，各 1 次 | 两侧 L79 同 Blob `2e9d5b195559`、同原行，各 1 次 | P9 第 7 项现行文本排他条件失效。当前身份须核完整 ref 名及完整 commit 对象。 |

设计者直接查询四个完整远端引用，并与本机 commit 对象、182 发表后原始直接 ref 响应逐项核同。lead `refs/heads/agent/MYOS2-LEAD-002` 为 `09e2f34ac907`，exec `refs/heads/claude/dazzling-cori-q0dnyt` 为 `792c5000c8c5`，`refs/heads/time` 为 `a039d9803ade`，`refs/heads/master` 为 `265f8a5a04cd`。公开身份均取实际短 12。direct master 的双亲依次为旧 master、time。树 `6573fbc8756d` 的 `agent-workspace/` 149 个非树项与第一父对应部分逐路径、模式、类型、对象一致，其余 1,107 项与第二父对应部分一致。182 执行发表后，PR16 为 Open/Ready，PR17 为 Open/Draft，两 PR 的 base 均为 master，元数据附带的 base 缓存 `de3bb1df906a` 单列。顶评／提交评审／行评各为 19/1/0 与 366/30/0，正文分别为 65,532、65,507 个 UTF-16 单元。183 作者和独审各取自己的实时时点。[实时 master 基线](https://github.com/08822407d/MyOS2/commit/265f8a5a04cd)

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P1 六件单独核连续 40 位十六进制，分别报实际数。P2/P6/P9 第 1–5、13 项核固定对象、符号定义体、逐字支持、物理行界、各件来源与真实计数。按六件清单顺序，正式窗分布应是 0、0、0、0、0、12，逐窗复取通过后方可填 12/12/0。P3/P9 第 7–8 项取上表两种比较、当时 direct master 公约 L6 的完整原句与实际读取通道。P4 的否定结论限所列固定源、搜索树、条件和题给字节，涉及配置时回源定位。P5/P9 第 6 项核外源与可解析出处。P7 留资料缺口和已查范围。P8 旧件逐字保留。P9 第 9、10、12 项按六件形态实记适用性，第 11 项核运行措辞。P10–13 分别按文件类型、历史证据等级、八例六件上限和真实署名核验。

阶段 2 只许可固定 Git／GitHub 只读取证、纯文本解析及独立的纯数据推演。内核、外围源码和配置、项目脚本、设备、VM、构建资源均在本批写区以外。预处理、项目程序与脚本、编译、链接、Graphviz、实际 I/O、VM、实机、项目运行和完整本地 P9 各为 `NOT_RUN`。正式 Git 写入由 X14 在已授权的原 lead、exec 和现有 PR 范围内串行经办。

1. 当前已正式封账 179–181，共 3/5，X14 已首发 13 份后继合同。182 独审和采纳、253 合同与检查点须由 X14 同轮发表，经 PR17 发令、PR16 导航及实际 G04 回读后，才记 4/5 和首发 14。届时按 `gpt-6.2-sol / max` 实名派 183 作者，登记其唯一正式交付标记。
2. 183 作者亲自接收 16 项项目规则（工作令至 §31 L610）、MA 共用 1.1-r10.359 十五条全文及配套入口、Mne 局部接收与命名。每件留源、选段和实际读账。作者按真实派单做首次 G00，回读 182 发表版主审、253 合同与检查点，核固定执行父 `792c5000c8c5`、空结果目录、可用发表锁、四引用及完整 commit 对象。两 PR 各自核正文、头、base、状态，顶评、提交评审、行评分别从第一页读至首个空页，核本人唯一回执此前零命中。引用变化先保全并重核受影响依据。
3. 作者的 G01–G03 交六件冻结字节、短 Blob、总字节、P1/P6、自检与署名回执。X14 临写前重核全页、标记与预期头。执行新提交以给定执行父为唯一父，原树 2,422 项逐路径、模式、类型、对象相同，本批仅多六件。写入按 63 号约定先查远端效果，再作有限间隔恢复，保留 expected head 与 force=false。发表后由作者本人核固定提交及活动／固定 Contents、API Blob、四头与两 PR 全页和本人唯一回执，交 `READY_FOR_MAINLINE_REVIEW / STOP_WRITING`，主线验收状态此时是 `PENDING`。
4. X14 另派未参与 253 设计或六件创作的 `gpt-6.2-astra / max` 实例独审。独审从原题及源码重划八个输入的消费边界，再对照冻结成品，自行复算两次 Shift 选列、特殊键标记、非零计数与 K08 未获返回的位置。分别复查十二窗、逐件来源、双图原字节、技术待证及两项已判闭的真正裁定来源，给出有界技术与正式结论。X14 核对并按实采纳，另派设计者设计 184 合同。
5. **183 是本窗最后一个执行批。** 只有 183 正式裁定、184 合同、PR17 发令及 PR16 导航均实际发表回读，才算 5/5。184 合同标明 `HOLD_UNTIL_OWNER_RESUMES`，X14 在分派 184 作者和其首次 G00 之前停车，保存暂停账、计量和可回读入口。设计本合同不会改变上述计数。下一窗用 Owner 的新恢复安排启动。

设计署名 `MYOS2-LEAD-002-CODEX-DESIGN-183`。后台实例 `01a26901-ae3f-7f91-a3f6-5c93dd696879`，派单可见 `gpt-6.2-astra / max`，独立后台认证 `UNATTESTED`。发表经办 MYOS2-A-X14。2026-12-12（上海）。
