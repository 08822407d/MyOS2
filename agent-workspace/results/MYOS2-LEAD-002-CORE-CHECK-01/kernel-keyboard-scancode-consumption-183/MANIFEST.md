---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
record_type: keyboard_scancode_batch_manifest
evidence_class: 本人接收、独立 G00、固定版本、六件和作者自检
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-43
author_task_id: 01a2690d-4b78-7e51-9a1c-1844ed3d55d6
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
read_channel: X14 本机固定 Git 对象、本人首次 GitHub GET 与已核原始记录
inputs_read:
- snapshots/window-179-183/owner-resume.json
- snapshots/window-179-183/round-183/dispatches/author.json
- snapshots/window-179-183/round-183/package.json
- snapshots/window-179-183/round-183/author-g00/verified.json
- snapshots/window-179-183/round-183/author-g00/comment-7646827423.json
- snapshots/window-179-183/round-183/author-g00/comment-7646828820.json
- snapshots/window-179-183/round-183/author-g00/comment-7646404139.json
- snapshots/window-179-183/round-182/author-stop.json
- snapshots/window-179-183/work-182/review/independent-review.md
- snapshots/window-179-183/guidance.json
- agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-pci-class182-reviewed-keyboard-scancodes183.md
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md
- agent-workspace/conventions.md
- mykernel/arch/x86_64/myos/keyboard.c
- mykernel/arch/x86_64/include/obsolete/keyboard.h
- mykernel/arch/x86_64/include/obsolete/device.h
- mykernel/drivers/char/myos_tty.c
- mykernel/drivers/char/tty_io.c
- mykernel/include/linux/device/tty.h
- mykernel/include/linux/kernel/bits.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
- snapshots/window-179-183/round-183/author-g00/lead-ref.json
- snapshots/window-179-183/round-183/author-g00/exec-ref.json
- snapshots/window-179-183/round-183/author-g00/time-ref.json
- snapshots/window-179-183/round-183/author-g00/master-ref.json
- snapshots/window-179-183/round-183/author-g00/pr-16/inline-comments-001.json
- snapshots/window-179-183/round-183/author-g00/pr-16/issue-comments-001.json
- snapshots/window-179-183/round-183/author-g00/pr-16/issue-comments-002.json
- snapshots/window-179-183/round-183/author-g00/pr-16/issue.json
- snapshots/window-179-183/round-183/author-g00/pr-16/pull.json
- snapshots/window-179-183/round-183/author-g00/pr-16/reviews-001.json
- snapshots/window-179-183/round-183/author-g00/pr-16/reviews-002.json
- snapshots/window-179-183/round-183/author-g00/pr-17/inline-comments-001.json
- snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-001.json
- snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-002.json
- snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-003.json
- snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-004.json
- snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-005.json
- snapshots/window-179-183/round-183/author-g00/pr-17/issue.json
- snapshots/window-179-183/round-183/author-g00/pr-17/pull.json
- snapshots/window-179-183/round-183/author-g00/pr-17/reviews-001.json
- snapshots/window-179-183/round-183/author-g00/pr-17/reviews-002.json
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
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
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
- reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
- current/behavior-guidance-entry.md
- agent-guidance/model-registry.md
- README.md
- commands/receive-mnemosyne-handoff.md
- current/human-approved-spec.md
- notes/registries/project-research-display-name-registry-v0.1.md
- archive/agent-guidance/norm-candidates/README.md
- FULL-RULES.md
input_identities:
  OWNER:
    path: snapshots/window-179-183/owner-resume.json
    version: 本机固定原件
    sha256_short12: ebf56413eaba
    physical_lines: [[1, 21]]
    use: Owner 179–183 恢复原始授权
  DISPATCH:
    path: snapshots/window-179-183/round-183/dispatches/author.json
    version: 本机固定原件
    sha256_short12: 6f1e2c2e13b4
    physical_lines: [[1, 17]]
    use: 作者 UUID、实名指派、客户端模型及唯一标记
  PACKAGE:
    path: snapshots/window-179-183/round-183/package.json
    version: 本机固定原件
    sha256_short12: 29d82d5c8d72
    physical_lines: [[1, 14]]
    use: 六件清单与结果目录
  G00:
    path: snapshots/window-179-183/round-183/author-g00/verified.json
    version: 本机固定原件
    sha256_short12: 4eb6bb23b9c3
    physical_lines: [[1, 137]]
    use: 本席首次 G00 真回读
  REL17:
    path: snapshots/window-179-183/round-183/author-g00/comment-7646827423.json
    version: 本机固定原件
    sha256_short12: 5c1757ad26a5
    physical_lines: [[1, 47]]
    use: PR17 发令、182 采纳和分项判闭
  NAV16:
    path: snapshots/window-179-183/round-183/author-g00/comment-7646828820.json
    version: 本机固定原件
    sha256_short12: f4568e8349cf
    physical_lines: [[1, 47]]
    use: PR16 导航
  AUTHOR182:
    path: snapshots/window-179-183/round-183/author-g00/comment-7646404139.json
    version: 本机固定原件
    sha256_short12: 94e6082e90fe
    physical_lines: [[1, 47]]
    use: 旧作者发布时公开回执
  STOP182:
    path: snapshots/window-179-183/round-182/author-stop.json
    version: 本机固定原件
    sha256_short12: dfbff40e4224
    physical_lines: [[1, 15]]
    use: 旧作者本人 G04 停写
  ORIG182:
    path: snapshots/window-179-183/work-182/review/independent-review.md
    version: 本机固定原件
    sha256_short12: 7746d23e7261
    physical_lines: [[1, 227]]
    use: 182 具名独审原件，与发表版相配
  GUIDANCE:
    path: snapshots/window-179-183/guidance.json
    version: 本机固定原件
    sha256_short12: a7f6c34b74f2
    physical_lines: [[1, 226]]
    use: 28 项规则原件清单和行段
  '253':
    path: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 33b3c5a2c719
    physical_lines: [[1, 337]]
    use: 正式 253 合同与完整范围
  CP182:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-pci-class182-reviewed-keyboard-scancodes183.md
    commit_short12: 3f423bc3a9b7
    blob_short12: e239b24772fd
    physical_lines: [[30, 30], [56, 108]]
    use: 同提交的恢复断点、旧树规模及 183 发令
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 30
  C252:
    path: agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
    commit_short12: 09e2f34ac907
    blob_short12: c52b3fdee126
    physical_lines: [[4, 5], [30, 45], [226, 234], [260, 277], [299, 320], [349, 367]]
    use: 182 原合同 D00 在发表前的上下文以及证据窗口、阶段边界
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 4
  A182:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 580234df9b10
    physical_lines: [[28, 28], [54, 84], [89, 103], [186, 193], [200, 229], [288, 299], [308, 312]]
    use: 真实发表版中 182 的任务 ID 与两项裁定者、证据及闭合
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 28
  START:
    path: agent-workspace/conventions.md
    commit_short12: 265f8a5a04cd
    blob_short12: ca21465d1319
    physical_lines: [[6, 6]]
    use: 当前 direct master 公约启动逐字原句
  K:
    path: mykernel/arch/x86_64/myos/keyboard.c
    commit_short12: a039d9803ade
    blob_short12: a40b5c7e56b3
    physical_lines: [[9, 24], [73, 86], [133, 141], [146, 165], [167, 279], [284, 424]]
    use: 键盘持久状态、取码契约、解析定义及两张静态表
  H:
    path: mykernel/arch/x86_64/include/obsolete/keyboard.h
    commit_short12: a039d9803ade
    blob_short12: 4cf407b6b28d
    physical_lines: [[23, 30], [48, 49]]
    use: 码宽边界、表尺寸、三种特殊值及 FLAG_BREAK
  D:
    path: mykernel/arch/x86_64/include/obsolete/device.h
    commit_short12: a039d9803ade
    blob_short12: a97a1162420f
    physical_lines: [[20, 23]]
    use: 解析器返回 char 的声明
  T:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines: [[1, 13], [66, 84]]
    use: 入口包含、暂存分配、循环、复制与返回
  F:
    path: mykernel/drivers/char/tty_io.c
    commit_short12: a039d9803ade
    blob_short12: 41084fc78b21
    physical_lines: [[92, 95], [111, 114], [156, 170]]
    use: 两张操作表及各自注册调用
  P:
    path: mykernel/include/linux/device/tty.h
    commit_short12: a039d9803ade
    blob_short12: 24b023cd1a80
    physical_lines: [[526, 530]]
    use: TTY 读回调原型
  B:
    path: mykernel/include/linux/kernel/bits.h
    commit_short12: a039d9803ade
    blob_short12: cd48aca4a178
    physical_lines: [[12, 15]]
    use: 树中的 BITS_PER_BYTE 候选定义
  I183:
    path: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 33b3c5a2c719
    physical_lines: [[2, 27], [249, 268], [272, 302]]
    use: 正式 253 的身份、八例、两路要求与证据规则
  FLAGS_T:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines: [[1, 85]]
    use: 固定 CMake 文本及 L41 历史金丝雀
  FLAGS_H:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    physical_lines: [[40, 40]]
    use: 旧 master 历史限定原行
  FLAGS_M:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    physical_lines: [[41, 41]]
    use: 现行 master 同 Blob 见证
  PANIC_T:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    physical_lines: [[79, 79]]
    use: time 逐字 panic 原行
  PANIC_H:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    blob_short12: a66882bf491d
    physical_lines: [[79, 79]]
    use: 历史 master 逐字 panic 原行
  PANIC_M:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    physical_lines: [[79, 79]]
    use: 现行 master 同 Blob 见证
  M182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/MANIFEST.md
    commit_short12: 792c5000c8c5
    blob_short12: 9c0a439d0f90
    physical_lines: [[1, 40]]
    use: 冻结 182 清单身份与文件校验
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 4
  MAIN182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md
    commit_short12: 792c5000c8c5
    blob_short12: 8b2940326458
    physical_lines: [[1, 40], [449, 461]]
    use: 冻结 182 主件原 ID 与 R181-02 补正
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 4
  F182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
    commit_short12: 792c5000c8c5
    blob_short12: ad291d2c0da0
    physical_lines: [[1, 40], [2258, 2367]]
    use: 冻结 182 事实件原 ID 与 R181-01 求值补正
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 3
  G182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
    commit_short12: 792c5000c8c5
    blob_short12: c9097f8cd628
    physical_lines: [[1, 35]]
    use: 冻结 182 DOT 原标识和元数据
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 4
  D182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
    commit_short12: 792c5000c8c5
    blob_short12: e4507e5d6c53
    physical_lines: [[1, 24], [257, 821]]
    use: 冻结 182 待证逐项继承及原交付时间点
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 3
  E182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md
    commit_short12: 792c5000c8c5
    blob_short12: 4196496c75bc
    physical_lines: [[1, 36], [503, 612]]
    use: 冻结 182 证据件原 ID 与 R181-01 求值补正
    original_followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
    original_followup_line: 4
  G183_YAML:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
    version: 183 作者冻结候选原字节
    blob_short12: 5a1a5e51327b
    sha256_short12: 17a26948872a
    physical_lines: [[1841, 1939], [1941, 2367]]
    use: 本件实际读取图节点与边；先冻结，再分别解析
  G183_DOT:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
    version: 183 作者冻结候选原字节
    blob_short12: f034459e30d8
    sha256_short12: 2b234b6efa7a
    physical_lines: [[95, 127], [129, 173]]
    use: 本件实际读取图节点与边；先冻结，再分别解析
  REF_LEAD:
    path: snapshots/window-179-183/round-183/author-g00/lead-ref.json
    version: 本机固定原件
    sha256_short12: d65e152eaefa
    physical_lines: [[1, 10]]
    use: 实际 GET 完整引用名与 commit 对象
  REF_EXEC:
    path: snapshots/window-179-183/round-183/author-g00/exec-ref.json
    version: 本机固定原件
    sha256_short12: 0f7d159c201b
    physical_lines: [[1, 10]]
    use: 实际 GET 完整引用名与 commit 对象
  REF_TIME:
    path: snapshots/window-179-183/round-183/author-g00/time-ref.json
    version: 本机固定原件
    sha256_short12: 18e9ad6929e5
    physical_lines: [[1, 10]]
    use: 实际 GET 完整引用名与 commit 对象
  REF_MASTER:
    path: snapshots/window-179-183/round-183/author-g00/master-ref.json
    version: 本机固定原件
    sha256_short12: c8158acf22f3
    physical_lines: [[1, 10]]
    use: 实际 GET 完整引用名与 commit 对象
  PR16_INLINE_COMMENTS_001:
    path: snapshots/window-179-183/round-183/author-g00/pr-16/inline-comments-001.json
    version: 本机固定原件
    sha256_short12: 37517e5f3dc6
    physical_lines: [[1, 1]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR16_ISSUE_COMMENTS_001:
    path: snapshots/window-179-183/round-183/author-g00/pr-16/issue-comments-001.json
    version: 本机固定原件
    sha256_short12: e964a247b4d3
    physical_lines: [[1, 1264]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR16_ISSUE_COMMENTS_002:
    path: snapshots/window-179-183/round-183/author-g00/pr-16/issue-comments-002.json
    version: 本机固定原件
    sha256_short12: 37517e5f3dc6
    physical_lines: [[1, 1]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR16_ISSUE:
    path: snapshots/window-179-183/round-183/author-g00/pr-16/issue.json
    version: 本机固定原件
    sha256_short12: 42a5052e1433
    physical_lines: [[1, 129]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR16_PULL:
    path: snapshots/window-179-183/round-183/author-g00/pr-16/pull.json
    version: 本机固定原件
    sha256_short12: 6250e3f578d9
    physical_lines: [[1, 363]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR16_REVIEWS_001:
    path: snapshots/window-179-183/round-183/author-g00/pr-16/reviews-001.json
    version: 本机固定原件
    sha256_short12: f3c3bcf4f182
    physical_lines: [[1, 44]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR16_REVIEWS_002:
    path: snapshots/window-179-183/round-183/author-g00/pr-16/reviews-002.json
    version: 本机固定原件
    sha256_short12: 37517e5f3dc6
    physical_lines: [[1, 1]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_INLINE_COMMENTS_001:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/inline-comments-001.json
    version: 本机固定原件
    sha256_short12: 37517e5f3dc6
    physical_lines: [[1, 1]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_ISSUE_COMMENTS_001:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-001.json
    version: 本机固定原件
    sha256_short12: 9a56f2d89a71
    physical_lines: [[1, 10087]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_ISSUE_COMMENTS_002:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-002.json
    version: 本机固定原件
    sha256_short12: da6103959d84
    physical_lines: [[1, 10302]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_ISSUE_COMMENTS_003:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-003.json
    version: 本机固定原件
    sha256_short12: 23fcd05b6f5d
    physical_lines: [[1, 10302]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_ISSUE_COMMENTS_004:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-004.json
    version: 本机固定原件
    sha256_short12: 478aab11b9be
    physical_lines: [[1, 5250]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_ISSUE_COMMENTS_005:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/issue-comments-005.json
    version: 本机固定原件
    sha256_short12: 37517e5f3dc6
    physical_lines: [[1, 1]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_ISSUE:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/issue.json
    version: 本机固定原件
    sha256_short12: 8023b5818e68
    physical_lines: [[1, 142]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_PULL:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/pull.json
    version: 本机固定原件
    sha256_short12: 40dabaa6c012
    physical_lines: [[1, 363]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_REVIEWS_001:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/reviews-001.json
    version: 本机固定原件
    sha256_short12: 4be02e05123f
    physical_lines: [[1, 1262]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  PR17_REVIEWS_002:
    path: snapshots/window-179-183/round-183/author-g00/pr-17/reviews-002.json
    version: 本机固定原件
    sha256_short12: 37517e5f3dc6
    physical_lines: [[1, 1]]
    use: 本席首次 G00；原正文、基座或全页记录至首个空页
  RULE00:
    physical_lines: [[1, 610]]
    sha256_short12: 199d80aca4e3
    selection_sha256_short12: 199d80aca4e3
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: 3f423bc3a9b7
    blob_short12: ddc6117ded77
    use: 本人接收所读的固定全件或明定选段
  RULE01:
    physical_lines: [[1, 52]]
    sha256_short12: 3eacc59b473a
    selection_sha256_short12: 3eacc59b473a
    path: agent-workspace/README.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 1deef3891013
    use: 本人接收所读的固定全件或明定选段
  RULE02:
    physical_lines: [[1, 63]]
    sha256_short12: 78cf52c177ed
    selection_sha256_short12: 78cf52c177ed
    path: agent-workspace/conventions.md
    commit_short12: 3f423bc3a9b7
    blob_short12: ca21465d1319
    use: 本人接收所读的固定全件或明定选段
  RULE03:
    physical_lines: [[1, 117]]
    sha256_short12: 3a38f239f4a8
    selection_sha256_short12: 3a38f239f4a8
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 3f423bc3a9b7
    blob_short12: ebb0e304cf48
    use: 本人接收所读的固定全件或明定选段
  RULE04:
    physical_lines: [[1, 108]]
    sha256_short12: 87611ad53e68
    selection_sha256_short12: 87611ad53e68
    path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 4d22d565ab9e
    use: 本人接收所读的固定全件或明定选段
  RULE05:
    physical_lines: [[1, 41]]
    sha256_short12: 9fbdaf9a174b
    selection_sha256_short12: 9fbdaf9a174b
    path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
    commit_short12: 3f423bc3a9b7
    blob_short12: a0156f00594d
    use: 本人接收所读的固定全件或明定选段
  RULE06:
    physical_lines: [[1, 45]]
    sha256_short12: 3c4665950f27
    selection_sha256_short12: 3c4665950f27
    path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 9a8b0d039cef
    use: 本人接收所读的固定全件或明定选段
  RULE07:
    physical_lines: [[1, 79]]
    sha256_short12: a60f26834a71
    selection_sha256_short12: a60f26834a71
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 2dd70d822b3b
    use: 本人接收所读的固定全件或明定选段
  RULE08:
    physical_lines: [[1, 68]]
    sha256_short12: 4170527390d2
    selection_sha256_short12: 4170527390d2
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 3b92828411e5
    use: 本人接收所读的固定全件或明定选段
  RULE09:
    physical_lines: [[1, 58]]
    sha256_short12: e2f8e1ad062d
    selection_sha256_short12: e2f8e1ad062d
    path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
    commit_short12: 3f423bc3a9b7
    blob_short12: ae8f04daa248
    use: 本人接收所读的固定全件或明定选段
  RULE10:
    physical_lines: [[1, 65]]
    sha256_short12: 256e51a561a5
    selection_sha256_short12: 256e51a561a5
    path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
    commit_short12: 3f423bc3a9b7
    blob_short12: c84b0e04c524
    use: 本人接收所读的固定全件或明定选段
  RULE11:
    physical_lines: [[1, 68]]
    sha256_short12: 94610f2cbccc
    selection_sha256_short12: 94610f2cbccc
    path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
    commit_short12: 3f423bc3a9b7
    blob_short12: a66d24912f6f
    use: 本人接收所读的固定全件或明定选段
  RULE12:
    physical_lines: [[1, 140]]
    sha256_short12: b48ecd092860
    selection_sha256_short12: b48ecd092860
    path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 9ad1f8667620
    use: 本人接收所读的固定全件或明定选段
  RULE13:
    physical_lines: [[1, 59]]
    sha256_short12: 078c013e797e
    selection_sha256_short12: 078c013e797e
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 5f2b12f75534
    use: 本人接收所读的固定全件或明定选段
  RULE14:
    physical_lines: [[1, 67]]
    sha256_short12: 15df133f06ce
    selection_sha256_short12: 15df133f06ce
    path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 56dddd4d796d
    use: 本人接收所读的固定全件或明定选段
  RULE15:
    physical_lines: [[1, 122]]
    sha256_short12: 5663f6a293fe
    selection_sha256_short12: 5663f6a293fe
    path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 968a986742bb
    use: 本人接收所读的固定全件或明定选段
  RULE16:
    physical_lines: [[1, 17]]
    sha256_short12: 747381e11a89
    selection_sha256_short12: 747381e11a89
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
    version: Meta-Agent@016ab9422da4
    blob_short12: 5118bd5f0696
    use: 本人接收所读的固定全件或明定选段
  RULE17:
    physical_lines: [[1, 35]]
    sha256_short12: d93ef66c34dc
    selection_sha256_short12: d93ef66c34dc
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
    version: Meta-Agent@590e4eb16508
    blob_short12: adf45318ba17
    use: 本人接收所读的固定全件或明定选段
  RULE18:
    physical_lines: [[1, 33]]
    sha256_short12: 2895ff5b585b
    selection_sha256_short12: 2895ff5b585b
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
    version: Meta-Agent@590e4eb16508
    blob_short12: a2ba14792c3d
    use: 本人接收所读的固定全件或明定选段
  RULE19:
    physical_lines: [[1, 49]]
    sha256_short12: b6f90a7ded46
    selection_sha256_short12: b6f90a7ded46
    path: current/behavior-guidance-entry.md
    version: Meta-Agent@b234c6c91a2e
    blob_short12: 881fd8c1076e
    use: 本人接收所读的固定全件或明定选段
  RULE20:
    physical_lines: [[1, 94]]
    sha256_short12: d028276fd654
    selection_sha256_short12: d028276fd654
    path: agent-guidance/model-registry.md
    version: Meta-Agent@b234c6c91a2e
    blob_short12: 0924de22a54d
    use: 本人接收所读的固定全件或明定选段
  RULE21:
    physical_lines: [[1, 44]]
    sha256_short12: 6470d9888f7e
    selection_sha256_short12: 6470d9888f7e
    path: README.md
    version: Mnemosyne@273f02080353
    blob_short12: 03e50b9c9723
    use: 本人接收所读的固定全件或明定选段
  RULE22:
    physical_lines: [[1, 86]]
    sha256_short12: 27c9c8ae49f3
    selection_sha256_short12: 27c9c8ae49f3
    path: commands/receive-mnemosyne-handoff.md
    version: Mnemosyne@273f02080353
    blob_short12: 4db4a5ceaaff
    use: 本人接收所读的固定全件或明定选段
  RULE23:
    physical_lines: [[186, 205]]
    sha256_short12: 6565dda20b88
    selection_sha256_short12: 2bdde7d5727a
    path: current/human-approved-spec.md
    version: Mnemosyne@273f02080353
    blob_short12: 058bdbbe3ccb
    use: 本人接收所读的固定全件或明定选段
  RULE24:
    physical_lines: [[445, 595]]
    sha256_short12: 44623fc0b5cd
    selection_sha256_short12: cac638b16b60
    path: notes/registries/project-research-display-name-registry-v0.1.md
    version: Mnemosyne@273f02080353
    blob_short12: 725d789916fb
    use: 本人接收所读的固定全件或明定选段
  RULE25:
    physical_lines: [[1, 19]]
    sha256_short12: 2022395d8ee4
    selection_sha256_short12: 2022395d8ee4
    path: README.md
    version: MA 共用 1.1-r10.359／固定07归档@590e4eb16508
    blob_short12: 674f0eddb672
    use: 本人接收所读的固定全件或明定选段
  RULE26:
    physical_lines: [[1, 94]]
    sha256_short12: 8a04c2610fe0
    selection_sha256_short12: 8a04c2610fe0
    path: archive/agent-guidance/norm-candidates/README.md
    version: MA 共用 1.1-r10.359／固定07归档@590e4eb16508
    blob_short12: bf1aa1bcdd26
    use: 本人接收所读的固定全件或明定选段
  RULE27:
    physical_lines: [[1, 572]]
    sha256_short12: c875594cc212
    selection_sha256_short12: c875594cc212
    path: FULL-RULES.md
    version: MA 共用 1.1-r10.359／固定07归档@590e4eb16508
    blob_short12: f418cf329390
    use: 本人接收所读的固定全件或明定选段
status: final
open_questions:
- MyOS2:183:U183-01 活动翻译单元、头、字符集和目标 ABI 的证据。
- MyOS2:183:U183-02 字节实际可用性、设备和并发、注册及用户侧复制的观察。
actual_task_received: true
guidance_refresh: COMPLETED_IN_SCOPE
regulation_profiles:
  project_guidance: required
  meta_agent_guidance: required
  mnemosyne_guidance: 'no'
  mnemosyne_receive_format: task_local_only
  mnemosyne_naming: required
guidance_readback:
  project_documents: 16
  work_order_last_section: 31
  work_order_last_line: 610
  MA_common: 1.1-r10.359，01–14、16 章全文，L1–572
  Mne: 收件和命名任务局部
  read_entries: 28
  personal_receipt: snapshots/window-179-183/work-183/author/reading-account.json
actual_first_G00: PASS
first_G00:
  at: '2026-12-12T15:00:38+08:00'
  prs:
    '16':
      state: Open/Ready
      head_ref: agent/MYOS2-LEAD-002
      head_short12: 3f423bc3a9b7
      base_ref: master
      metadata_base_short12: de3bb1df906a
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      pages:
        issue-comments:
        - 20
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      counts:
        issue-comments: 20
        inline-comments: 0
        reviews: 1
      fourfield_fingerprint: 6a94056808869a74
    '17':
      state: Open/Draft
      head_ref: claude/dazzling-cori-q0dnyt
      head_short12: 792c5000c8c5
      base_ref: master
      metadata_base_short12: de3bb1df906a
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 67
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      counts:
        issue-comments: 367
        inline-comments: 0
        reviews: 30
      fourfield_fingerprint: b43962421ef5d9a0
  canaries:
    flags:
      time: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      historical_master: "\t-m64 -mcmodel=large -fPIE \\"
      direct_master: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      equality_current_blob: true
      line_sha256_short12:
        time: cbbe2a0a6613
        historical_master: c507a180ec1d
      time_line_counts:
      - 1
      - 0
      - 1
      historical_master_line_counts:
      - 0
      - 1
      - 0
    panic:
      time: "\tthis_cpu = smp_processor_id();"
      historical_master: "\tthis_cpu = raw_smp_processor_id();"
      direct_master: "\tthis_cpu = smp_processor_id();"
      equality_current_blob: true
      line_sha256_short12:
        time: fbc05cdd7f27
        historical_master: 274d8814828a
      time_line_counts:
      - 1
      - 0
      - 1
      historical_master_line_counts:
      - 0
      - 1
      - 0
  open_prs:
  - 16
  - 17
  own_marker_count: 0
  empty_initial_result_path: true
  publisher_lock_free: true
  positive_markers: 215
  negative_markers: 109
  prior_discussion_equal: true
  exec_tree_count: 2422
  split_tree:
    tree_short12: 6573fbc8756d
    parents_short12:
    - e8e60cd19540
    - a039d9803ade
    agent_workspace: 149
    remaining: 1107
  owner_turn: 01a2685d-f24d-7a82-bc58-d4b769f61f55
  release_url: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7646827423
  navigation_url: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7646828820
  refs:
    lead:
      ref: refs/heads/agent/MYOS2-LEAD-002
      type: commit
      short12: 3f423bc3a9b7
    exec:
      ref: refs/heads/claude/dazzling-cori-q0dnyt
      type: commit
      short12: 792c5000c8c5
    time:
      ref: refs/heads/time
      type: commit
      short12: a039d9803ade
    master:
      ref: refs/heads/master
      type: commit
      short12: 265f8a5a04cd
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  flags:
    time: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    historical_master: "\t-m64 -mcmodel=large -fPIE \\"
    direct_master: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    equality_current_blob: true
    line_sha256_short12:
      time: cbbe2a0a6613
      historical_master: c507a180ec1d
    time_line_counts:
    - 1
    - 0
    - 1
    historical_master_line_counts:
    - 0
    - 1
    - 0
  panic:
    time: "\tthis_cpu = smp_processor_id();"
    historical_master: "\tthis_cpu = raw_smp_processor_id();"
    direct_master: "\tthis_cpu = smp_processor_id();"
    equality_current_blob: true
    line_sha256_short12:
      time: fbc05cdd7f27
      historical_master: 274d8814828a
    time_line_counts:
    - 1
    - 0
    - 1
    historical_master_line_counts:
    - 0
    - 1
    - 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
current_stage: AUTHOR_G03_FROZEN
actual_G04: PENDING_POST_PUBLICATION
D00: []
self_check:
  verified_claims: 12
  quotes_reconfirmed: 12
  downgraded_to_inferred: 0
p1_counts_by_file:
  MANIFEST.md: 0
  kernel-keyboard-scancode-consumption.md: 0
  facts-and-boundaries.yaml: 0
  kernel-keyboard-scancode-consumption-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
p6_formal_windows_by_file:
  MANIFEST.md: 0
  kernel-keyboard-scancode-consumption.md: 0
  facts-and-boundaries.yaml: 0
  kernel-keyboard-scancode-consumption-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 12
static_scope_stop:
  preprocessing: NOT_RUN
  project_programs: NOT_RUN
  project_scripts: NOT_RUN
  compilation: NOT_RUN
  link: NOT_RUN
  Graphviz: NOT_RUN
  device_io: NOT_RUN
  vm: NOT_RUN
  bare_metal: NOT_RUN
  project_runtime: NOT_RUN
  full_local_P9: NOT_RUN
write_retry_log: NO_REMOTE_WRITES_BY_AUTHOR
expected_exec_parent_short12: 792c5000c8c5
expected_prior_exec_non_tree_items: 2422
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/
expected_six:
- MANIFEST.md
- kernel-keyboard-scancode-consumption.md
- facts-and-boundaries.yaml
- kernel-keyboard-scancode-consumption-paths.dot
- deferred-findings.yaml
- evidence.md
---

# 第 183 批交付索引

完成八组固定扫描码的静态复算。七组填满配额，第八组在第 5 个取码请求处用完给定资料，临时缓冲已有一个 `61`。两份成品图各有 33 节点、45 边，源事实与建模边可分别读取。作者已冻结本地六件，正式发表和本人 G04 待经办发表后进行，主线验收待独审。完整本地 P9、项目运行均为 `NOT_RUN`。 [正式合同](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L249)

| 六件 | 作用 | 预发表 Blob 短12 | 字节 |
| --- | --- | --- | ---: |
| `MANIFEST.md` | 入口、读账和自检 | 作者外置回执绑定本件最终字节 | 见外置回执 |
| `kernel-keyboard-scancode-consumption.md` | 维护者说明与八例结果 | `4d53fa201e7e` | 19581 |
| `facts-and-boundaries.yaml` | 全量逐次事实、两路结果和 YAML 图 | `5a1a5e51327b` | 85663 |
| `kernel-keyboard-scancode-consumption-paths.dot` | 同组节点与边的 DOT | `f034459e30d8` | 14571 |
| `deferred-findings.yaml` | 182 的判闭、逐条继承及本批两个技术缺口 | `e9a32ec83af6` | 35447 |
| `evidence.md` | 十二窗、复算和原字节双图核验 | `a73fcbd2e5a8` | 22809 |

## 本人接收与首次 G00

Owner 本轮授权 179–183，当前作者第 183 批，停点在 184 作者派单前。本人按已绑定派单接收，身份 `MYOS2-LEAD-002-CODEX-EXEC-43`，原生 UUID `01a2690d-4b78-7e51-9a1c-1844ed3d55d6`，客户端 `gpt-6.2-sol / max`，后台独立认证 `UNATTESTED`。唯一正式作者标记在本人首次 G00 为 0 次，目标结果目录在执行父及活动查阅面为空，发表锁当时可用。发布者为 MYOS2-A-X14。 [PR17 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7646827423) · [PR16 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7646828820)

本席首次 G00 为上海 `2026-12-12T15:00:38+08:00`，从本人 GitHub GET 验过以下完整 ref 名、对象类型 commit 及完整 OID，并与本机 commit 对象全值核同。公开稿依 P1 仅列短12，完整 OID 保存在首次 G00 原底稿。

| 完整远端引用 | 本人 GET 与本机 commit 短12 |
| --- | --- |
| `refs/heads/agent/MYOS2-LEAD-002` | `3f423bc3a9b7` |
| `refs/heads/claude/dazzling-cori-q0dnyt` | `792c5000c8c5` |
| `refs/heads/time` | `a039d9803ade` |
| `refs/heads/master` | `265f8a5a04cd` |

| PR | 状态与头短12 | base 与元数据短12 | 正文 UTF-16／指纹 | 顶评逐页 | 提交评审逐页 | 行评逐页 |
| --- | --- | --- | --- | --- | --- | --- |
| 16 | Open/Ready `3f423bc3a9b7` | master `de3bb1df906a` | 65532／`3c8e3dd980873053` | 20／0 | 1／0 | 0 |
| 17 | Open/Draft `792c5000c8c5` | master `de3bb1df906a` | 65507／`e242a2cbaab799f2` | 100／100／100／67／0 | 30／0 | 0 |

两 PR 的正文指纹和各页见本件头部及原读账，页数含首个空页。GitHub PR 元数据缓存的 base 提交与 direct ref 分列。全部读回与既有讨论对应。原执行树有 2422 个非树项，作者交付是待经办发表的唯一父下六个新增，当前 G04 不预签。

## 历史金丝雀和现行分支身份

时间固定 `a039d9803ade`，历史配对 master `e8e60cd19540`，现行 direct master `265f8a5a04cd`。固定和旧版两条逐字原行各在己侧命中 1 次、在对侧命中 0 次。现行两侧选项 L41 和 panic L79 分别同 Blob `6019436417ad`、`2e9d5b195559`，两条原行各在两侧命中一次。P9 第 7 项的现行文本排他条件失效，实时身份由上列完整引用与提交对象确立。本件来源头保留三份原行，包括前置 TAB 与 flags 尾反斜杠。现行 master 双亲按顺序是历史 master、time。树 `6573fbc8756d` 的 149 个 agent-workspace 非树项按路径、模式、类型与对象匹配第一父，其余 1,107 项匹配第二父。 [time 选项原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [历史 master 的 panic 原行](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [现行公约启动原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

## 前批收束

182 发布三件同属 lead `3f423bc3a9b7`，依次取 253 号合同、具名独审与采纳、阶段检查点。实际独审原件在发表版第 86 行起可还原。历史执行父 `792c5000c8c5` 的六件合计 212,511 字节。182 技术为 `PASS_BOUNDED_SOURCE_MODEL`，正式为 `PASS_PENDING_LOCAL`，旧作者本人 G04 后停写。R181-01、R181-02 的真正判闭分别由具名独审给出，见发表版 L204–217、219–229，采纳见 L54–84。D00 为空，20 条旧技术待证与 2 条新技术待证逐项入待证件。第 182 批作者冻结待证的 OPEN 是作者交回当时的旧值。 [182 原标识及发表版独审](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md#L28) · [检查点与前批状态](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-pci-class182-reviewed-keyboard-scancodes183.md#L30) · [前批原待证](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L262)

## 本人实读的规范

本人从固定对象与本机副本逐项实读 16 项项目规范，工作令读至 §31 L610。MA 共用版为 1.1-r10.359，另读 15 条全文和配套来源。Mne 只作任务局部收件、命名依据，其自身指导不加载。规范头的 28 项位置在下表，发布时保留仓库相对路径、固定短提交或归档版本、选段与摘要，本机原名保留在本人读账。

| 读项 | 固定规范 | 物理行段 | 选段 SHA-256 短12 |
| --- | --- | --- | --- |
| RULE00 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md` | L1–610 | `199d80aca4e3` |
| RULE01 | `3f423bc3a9b7` · `agent-workspace/README.md` | L1–52 | `3eacc59b473a` |
| RULE02 | `3f423bc3a9b7` · `agent-workspace/conventions.md` | L1–63 | `78cf52c177ed` |
| RULE03 | `3f423bc3a9b7` · `agent-workspace/tasks/00-gpt-task-protocol-v2.md` | L1–117 | `3a38f239f4a8` |
| RULE04 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md` | L1–108 | `87611ad53e68` |
| RULE05 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md` | L1–41 | `9fbdaf9a174b` |
| RULE06 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md` | L1–45 | `3c4665950f27` |
| RULE07 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md` | L1–79 | `a60f26834a71` |
| RULE08 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md` | L1–68 | `4170527390d2` |
| RULE09 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md` | L1–58 | `e2f8e1ad062d` |
| RULE10 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md` | L1–65 | `256e51a561a5` |
| RULE11 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md` | L1–68 | `94610f2cbccc` |
| RULE12 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md` | L1–140 | `b48ecd092860` |
| RULE13 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md` | L1–59 | `078c013e797e` |
| RULE14 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md` | L1–67 | `15df133f06ce` |
| RULE15 | `3f423bc3a9b7` · `agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md` | L1–122 | `5663f6a293fe` |
| RULE16 | `016ab9422da4` · `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md` | L1–17 | `747381e11a89` |
| RULE17 | `590e4eb16508` · `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md` | L1–35 | `d93ef66c34dc` |
| RULE18 | `590e4eb16508` · `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md` | L1–33 | `2895ff5b585b` |
| RULE19 | `b234c6c91a2e` · `current/behavior-guidance-entry.md` | L1–49 | `b6f90a7ded46` |
| RULE20 | `b234c6c91a2e` · `agent-guidance/model-registry.md` | L1–94 | `d028276fd654` |
| RULE21 | `273f02080353` · `README.md` | L1–44 | `6470d9888f7e` |
| RULE22 | `273f02080353` · `commands/receive-mnemosyne-handoff.md` | L1–86 | `27c9c8ae49f3` |
| RULE23 | `273f02080353` · `current/human-approved-spec.md` | L186–205 | `2bdde7d5727a` |
| RULE24 | `273f02080353` · `notes/registries/project-research-display-name-registry-v0.1.md` | L445–595 | `cac638b16b60` |
| RULE25 | `590e4eb16508` · `README.md` | L1–19 | `2022395d8ee4` |
| RULE26 | `590e4eb16508` · `archive/agent-guidance/norm-candidates/README.md` | L1–94 | `8a04c2610fe0` |
| RULE27 | `590e4eb16508` · `FULL-RULES.md` | L1–572 | `c875594cc212` |

## 作者出件核查

按六件顺序的 P6 标签分布为 0、0、0、0、0、12。证据件的十二窗重新取得 Git 固定字节，窗的原字节、行界和对应断言已核，P6 为 12/12/0。 P1 六件分别扫连续 40 位大小写十六进制，结果均为 0。P9 只做本合同指定的可读子集，逐窗核固定符号体、路径和物理行界、标签分布及出处；此批外部条目和内部检索句柄均为零。第 7 项按历史与现行分别报告。第 8 项取当前 direct master 公约 L6 的逐字原句和实际读通道。第 9、10 项无代码、脚本、补丁件，第 12 项无降级围栏交付。第 11 项核对静态与运行表述，完整本地 P9 保持 `NOT_RUN`。两轮复算共比 979 个标量，分歧零；两份冻结图按有序证据键及逐字段比较，无重号、悬空边、单侧记录或字段差。 [P1–P13 定义](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L17)

阶段 2 只做固定源码、本机记录解析和纸面数据复算。预处理、编译、链接、项目程序和脚本、实机、VM、Graphviz、设备 I/O、真实输入采集及运行均为 `NOT_RUN`。候选在专用本机写区交回。X14 经现有原执行分支和 PR 发表后，作者本人另轮实取 G04 后停写。
