---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
record_type: tty_positioned_output_author_manifest
evidence_class: 首次 G00、实际接收、固定来源和六件冻结原字节
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-44
author_task_id: 01a26942-658b-7201-9e9b-aa559a90beac
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
status: final
open_questions: [R183-01 在站为 OPEN / 待独立审查。, 实际活动头、工具链和目标 ABI 待证。, 真实诊断调用、帧缓冲步长和格式、并发及实际显示待证。]
inputs_read:
- mykernel/drivers/char/myos_tty.c
- mykernel/arch/x86_64/myos/keyboard.c
- mykernel/arch/x86_64/include/obsolete/keyboard.h
- mykernel/include/obsolete/printk.h
- mykernel/include/linux/device/tty.h
- mykernel/drivers/char/tty_io.c
- mykernel/include/klib/font.h
- mykernel/klib/font.c
- mykernel/arch/x86_64/myos/LVT_timer.c
- mykernel/arch/x86_64/kernel/hpet.c
- mykernel/init/main.c
- mykernel/lib/printf/vsprintf.c
- mykernel/lib/string/string.c
- agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-keyboard183-reviewed-positioned-tty184-five-batch-hold.md
- agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-console-registration-output-95/console-registration-output.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-framebuffer-mapping-96/framebuffer-mapping.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-irq-registration-dispatch-101/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/fixtures/fx_jiffies.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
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
- snapshots/window-184-190/owner-resume.json
- snapshots/window-184-190/round-184/dispatches/author.json
- snapshots/window-184-190/round-184/state.json
- snapshots/window-184-190/round-184/package.json
- snapshots/window-184-190/round-184/author-g00/verified.json
- snapshots/window-184-190/guidance.json
- snapshots/window-179-183/round-183/reviewer-notes/original.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/evidence.md
input_identities:
  T:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines:
    - [6, 16]
    - [66, 84]
    - [86, 110]
    - [112, 172]
    - [174, 240]
    use: 绘字、定点写者、普通路径和 R183-01 的暂存
  K:
    path: mykernel/arch/x86_64/myos/keyboard.c
    commit_short12: a039d9803ade
    blob_short12: a40b5c7e56b3
    physical_lines:
    - [24, 28]
    - [41, 44]
    - [73, 86]
    - [95, 140]
    - [167, 191]
    - [236, 260]
    - [272, 293]
    - [333, 347]
    use: 两处键盘调用、左右 Shift 和固定表项
  KH:
    path: mykernel/arch/x86_64/include/obsolete/keyboard.h
    commit_short12: a039d9803ade
    blob_short12: 4cf407b6b28d
    physical_lines:
    - [23, 30]
    - [48, 49]
    use: 行列尺寸、释放掩码和数组声明
  P:
    path: mykernel/include/obsolete/printk.h
    commit_short12: a039d9803ade
    blob_short12: 8106e4fcb018
    physical_lines:
    - [34, 41]
    - [47, 62]
    use: 颜色、几何、坐标和缓冲指针类型
  TTY:
    path: mykernel/include/linux/device/tty.h
    commit_short12: a039d9803ade
    blob_short12: 24b023cd1a80
    physical_lines:
    - [529, 534]
    use: 三个相关接口原型
  V:
    path: mykernel/drivers/char/tty_io.c
    commit_short12: a039d9803ade
    blob_short12: 41084fc78b21
    physical_lines:
    - [183, 184]
    - [193, 205]
    use: 全局 Pos 的生产处
  FD:
    path: mykernel/include/klib/font.h
    commit_short12: a039d9803ade
    blob_short12: d85349015a8c
    physical_lines:
    - [16, 22]
    use: 字体声明和维度
  F:
    path: mykernel/klib/font.c
    commit_short12: a039d9803ade
    blob_short12: e3953c261e16
    physical_lines:
    - [3, 7]
    - [41, 45]
    - [60, 64]
    - [77, 84]
    use: 按字节下标定位六个字体初始化行
  LVT:
    path: mykernel/arch/x86_64/myos/LVT_timer.c
    commit_short12: a039d9803ade
    blob_short12: ea7efddd45ea
    physical_lines:
    - [16, 19]
    - [31, 41]
    - [43, 53]
    use: 条件、格式、定点参数和源码注册
  HP:
    path: mykernel/arch/x86_64/kernel/hpet.c
    commit_short12: a039d9803ade
    blob_short12: ad0180bcd975
    physical_lines:
    - [523, 537]
    - [539, 554]
    use: 守卫、格式、定点参数和源码注册
  INIT:
    path: mykernel/init/main.c
    commit_short12: a039d9803ade
    blob_short12: 06a900f8d509
    physical_lines:
    - [281, 295]
    use: HPET 调试开关在启动路径中的置真赋值
  FMT:
    path: mykernel/lib/printf/vsprintf.c
    commit_short12: a039d9803ade
    blob_short12: 7a3786ed49c0
    physical_lines:
    - [2775, 2791]
    - [2823, 2847]
    use: 候选格式化实现的终止、返回与 size
  LEN:
    path: mykernel/lib/string/string.c
    commit_short12: a039d9803ade
    blob_short12: cbb2752bc8b2
    physical_lines:
    - [473, 486]
    use: 候选 strlen 的首个 NUL 边界与编译守卫
  I184:
    path: agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
    commit_short12: bb6bf400ba90
    blob_short12: aa836c756007
    physical_lines:
    - [1, 319]
    use: 本人实取已发表合同原件
    historical_identity:
      followup_id:
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
        physical_line: 4
  A183:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
    commit_short12: bb6bf400ba90
    blob_short12: 592bce451de7
    physical_lines:
    - [1, 282]
    use: 具名 183 独审原件及 X14 采纳
    historical_identity:
      adoption_followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 28
      signed_followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 88
  CP184:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-keyboard183-reviewed-positioned-tty184-five-batch-hold.md
    commit_short12: bb6bf400ba90
    blob_short12: 76a014428fee
    physical_lines:
    - [1, 126]
    use: 183/184 同提交停点及活动入口
    historical_identity:
      prior_followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 30
  I183:
    path: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 33b3c5a2c719
    physical_lines:
    - [4, 6]
    - [232, 269]
    - [270, 303]
    - [304, 335]
    use: 253 旧题及图和判闭约定
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  H95C:
    path: agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 70f344156c84
    physical_lines:
    - [6, 6]
    - [46, 48]
    - [76, 81]
    - [88, 94]
    use: 95 对普通写者的范围，排除定点写者
    historical_identity:
      followup_id:
        value: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95
        physical_line: 6
  H95:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-console-registration-output-95/console-registration-output.md
    commit_short12: e6afac9fce0a
    blob_short12: 275df6f63533
    physical_lines:
    - [4, 4]
    - [23, 27]
    - [59, 75]
    - [111, 123]
    use: 普通写者、字体、对象和行跨度的既有证据边界
    historical_identity:
      followup_id:
        value: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95
        physical_line: 4
  H96:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-framebuffer-mapping-96/framebuffer-mapping.md
    commit_short12: e6afac9fce0a
    blob_short12: 6f5b7651b9e3
    physical_lines:
    - [4, 4]
    - [80, 86]
    use: 行/像素跨度、映射与 95 的旧待证
    historical_identity:
      followup_id:
        value: CORE-USER-FRAMEBUFFER-MAPPING-96
        physical_line: 4
  H101:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-irq-registration-dispatch-101/evidence.md
    commit_short12: e6afac9fce0a
    blob_short12: db62e13ebfac
    physical_lines:
    - [4, 4]
    - [676, 695]
    use: 101 的 LVT 静态调用锚
    historical_identity:
      followup_id:
        value: CORE-USER-IRQ-REGISTRATION-DISPATCH-101
        physical_line: 4
  FX:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/fixtures/fx_jiffies.c
    commit_short12: e6afac9fce0a
    blob_short12: 9893a9731dcd
    physical_lines:
    - [1, 8]
    - [15, 18]
    use: 只读宿主桩及自述来源；只记次数
  FXM:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/core/MANIFEST.md
    commit_short12: e6afac9fce0a
    blob_short12: ef8b44145152
    physical_lines:
    - [2, 5]
    use: 宿主桩所属核心工单标识，不赋 followup_id
    historical_identity:
      packet_id:
        value: MYOS2-LEAD-002-CORE-CHECK-01
        physical_line: 4
  M183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/MANIFEST.md
    commit_short12: e6afac9fce0a
    blob_short12: 3d2e3fd21aec
    physical_lines:
    - [4, 4]
    - [916, 942]
    - [984, 999]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  B183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md
    commit_short12: e6afac9fce0a
    blob_short12: 4d53fa201e7e
    physical_lines:
    - [4, 4]
    - [158, 175]
    - [185, 193]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  Y183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
    commit_short12: e6afac9fce0a
    blob_short12: 5a1a5e51327b
    physical_lines:
    - [3, 3]
    - [75, 83]
    - [123, 162]
    - [501, 547]
    - [596, 642]
    - [1841, 1942]
    - [2162, 2190]
    - [2280, 2312]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 3
  G183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
    commit_short12: e6afac9fce0a
    blob_short12: f034459e30d8
    physical_lines:
    - [4, 4]
    - [95, 127]
    - [129, 173]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  D183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
    commit_short12: e6afac9fce0a
    blob_short12: e9a32ec83af6
    physical_lines:
    - [3, 3]
    - [20, 147]
    - [190, 433]
    - [434, 783]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 3
  E183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md
    commit_short12: e6afac9fce0a
    blob_short12: a73fcbd2e5a8
    physical_lines:
    - [4, 4]
    - [78, 83]
    - [114, 120]
    - [177, 211]
    - [237, 247]
    - [281, 290]
    - [314, 338]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  D182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
    commit_short12: 792c5000c8c5
    blob_short12: e4507e5d6c53
    physical_lines:
    - [3, 3]
    - [268, 809]
    use: 183 清单内 D182 追溯键所指旧记录的原位置
    historical_identity:
      followup_id:
        value: CORE-KERNEL-PCI-CLASS-DISPATCH-182
        physical_line: 3
  A182:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 580234df9b10
    physical_lines:
    - [28, 28]
    - [55, 68]
    - [204, 217]
    - [219, 229]
    use: 原署名裁定和使用边界 R181-01/02
    historical_identity:
      followup_id:
        value: CORE-KERNEL-PCI-CLASS-DISPATCH-182
        physical_line: 28
  H174R:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
    commit_short12: 35b0e04ffff8
    blob_short12: 0adca1c82aec
    physical_lines:
    - [28, 28]
    - [67, 78]
    - [252, 279]
    - [298, 298]
    use: 原署名裁定和使用边界 R173-01
    historical_identity:
      followup_id:
        value: CORE-KERNEL-PACKED-BCD-174
        physical_line: 28
  H175R:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
    commit_short12: 35b0e04ffff8
    blob_short12: a4b8ad10abdf
    physical_lines:
    - [30, 30]
    - [70, 81]
    - [253, 253]
    - [261, 273]
    use: 原署名裁定和使用边界 R174-01
    historical_identity:
      followup_id:
        value: CORE-KERNEL-RTC-CALENDAR-FIELDS-175
        physical_line: 30
  H176R:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
    commit_short12: 35b0e04ffff8
    blob_short12: faa7e197ef6c
    physical_lines:
    - [29, 29]
    - [69, 81]
    - [238, 238]
    - [247, 247]
    use: 原署名裁定和使用边界 R175-01/02
    historical_identity:
      followup_id:
        value: CORE-KERNEL-WIDE-PRODUCT-SCALING-176
        physical_line: 29
  H177R:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
    commit_short12: 35b0e04ffff8
    blob_short12: 8db17ee71930
    physical_lines:
    - [28, 28]
    - [66, 78]
    - [335, 347]
    - [349, 359]
    use: 原署名裁定和使用边界 R176-01/02 及 173 后续定位
    historical_identity:
      followup_id:
        value: CORE-KERNEL-INTEGER-ROUNDING-177
        physical_line: 28
  REV180:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md
    commit_short12: 19b18b7871fe
    blob_short12: 64aa3e623e0a
    physical_lines:
    - [28, 28]
    - [207, 215]
    - [217, 226]
    use: 原署名裁定和使用边界 R179-01/02
    historical_identity:
      followup_id:
        value: CORE-KERNEL-ELF-INFO-FIELDS-180
        physical_line: 28
  FLAGS_T:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines:
    - [1, 85]
    use: 固定选项文本和整行见证
  PANIC_T:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    physical_lines:
    - [79, 79]
    use: 整行见证
  FLAGS_H:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    physical_lines:
    - [40, 40]
    use: 整行见证
  PANIC_H:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    blob_short12: a66882bf491d
    physical_lines:
    - [79, 79]
    use: 整行见证
  FLAGS_M:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    physical_lines:
    - [41, 41]
    use: 整行见证
  PANIC_M:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    physical_lines:
    - [79, 79]
    use: 整行见证
  STARTUP:
    path: agent-workspace/conventions.md
    commit_short12: 265f8a5a04cd
    blob_short12: ca21465d1319
    physical_lines:
    - [6, 6]
    use: 实时 master 的写区自检原句
  RULE00:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 610]
    sha256_short12: 199d80aca4e3
    use: MyOS2 现行规程
    blob_short12: ddc6117ded77
  RULE01:
    path: agent-workspace/README.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 52]
    sha256_short12: 3eacc59b473a
    use: MyOS2 现行规程
    blob_short12: 1deef3891013
  RULE02:
    path: agent-workspace/conventions.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 63]
    sha256_short12: 78cf52c177ed
    use: MyOS2 现行规程
    blob_short12: ca21465d1319
  RULE03:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 117]
    sha256_short12: 3a38f239f4a8
    use: MyOS2 现行规程
    blob_short12: ebb0e304cf48
  RULE04:
    path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 108]
    sha256_short12: 87611ad53e68
    use: MyOS2 现行规程
    blob_short12: 4d22d565ab9e
  RULE05:
    path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 41]
    sha256_short12: 9fbdaf9a174b
    use: MyOS2 现行规程
    blob_short12: a0156f00594d
  RULE06:
    path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 45]
    sha256_short12: 3c4665950f27
    use: MyOS2 现行规程
    blob_short12: 9a8b0d039cef
  RULE07:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 79]
    sha256_short12: a60f26834a71
    use: MyOS2 现行规程
    blob_short12: 2dd70d822b3b
  RULE08:
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 68]
    sha256_short12: 4170527390d2
    use: MyOS2 现行规程
    blob_short12: 3b92828411e5
  RULE09:
    path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 58]
    sha256_short12: e2f8e1ad062d
    use: MyOS2 现行规程
    blob_short12: ae8f04daa248
  RULE10:
    path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 65]
    sha256_short12: 256e51a561a5
    use: MyOS2 现行规程
    blob_short12: c84b0e04c524
  RULE11:
    path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 68]
    sha256_short12: 94610f2cbccc
    use: MyOS2 现行规程
    blob_short12: a66d24912f6f
  RULE12:
    path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 140]
    sha256_short12: b48ecd092860
    use: MyOS2 现行规程
    blob_short12: 9ad1f8667620
  RULE13:
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 59]
    sha256_short12: 078c013e797e
    use: MyOS2 现行规程
    blob_short12: 5f2b12f75534
  RULE14:
    path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 67]
    sha256_short12: 15df133f06ce
    use: MyOS2 现行规程
    blob_short12: 56dddd4d796d
  RULE15:
    path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
    fixed_version_short12: bb6bf400ba90
    physical_lines:
    - [1, 122]
    sha256_short12: 5663f6a293fe
    use: MyOS2 现行规程
    blob_short12: 968a986742bb
  RULE16:
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
    fixed_version_short12: 016ab9422da4
    physical_lines:
    - [1, 17]
    sha256_short12: 747381e11a89
    use: MA 共用条文、发布、收取和模型依据
  RULE17:
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
    fixed_version_short12: 590e4eb16508
    physical_lines:
    - [1, 35]
    sha256_short12: d93ef66c34dc
    use: MA 共用条文、发布、收取和模型依据
  RULE18:
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
    fixed_version_short12: 590e4eb16508
    physical_lines:
    - [1, 33]
    sha256_short12: 2895ff5b585b
    use: MA 共用条文、发布、收取和模型依据
  RULE19:
    path: current/behavior-guidance-entry.md
    fixed_version_short12: b234c6c91a2e
    physical_lines:
    - [1, 49]
    sha256_short12: b6f90a7ded46
    use: MA 共用条文、发布、收取和模型依据
  RULE20:
    path: agent-guidance/model-registry.md
    fixed_version_short12: b234c6c91a2e
    physical_lines:
    - [1, 94]
    sha256_short12: d028276fd654
    use: MA 共用条文、发布、收取和模型依据
  RULE21:
    path: README.md
    fixed_version_short12: 273f02080353
    physical_lines:
    - [1, 44]
    sha256_short12: 6470d9888f7e
    use: Mnemosyne 项目局部接收、命名
  RULE22:
    path: commands/receive-mnemosyne-handoff.md
    fixed_version_short12: 273f02080353
    physical_lines:
    - [1, 86]
    sha256_short12: 27c9c8ae49f3
    use: Mnemosyne 项目局部接收、命名
  RULE23:
    path: current/human-approved-spec.md
    fixed_version_short12: 273f02080353
    physical_lines:
    - [186, 205]
    sha256_short12: 6565dda20b88
    use: Mnemosyne 项目局部接收、命名
  RULE24:
    path: notes/registries/project-research-display-name-registry-v0.1.md
    fixed_version_short12: 273f02080353
    physical_lines:
    - [445, 595]
    sha256_short12: 44623fc0b5cd
    use: Mnemosyne 项目局部接收、命名
  RULE25:
    path: README.md
    fixed_version_short12: 590e4eb16508
    physical_lines:
    - [1, 19]
    sha256_short12: 2022395d8ee4
    use: MA 共用条文、发布、收取和模型依据
    member_of: MA 1.1-r10.359 review kit
  RULE26:
    path: archive/agent-guidance/norm-candidates/README.md
    fixed_version_short12: 590e4eb16508
    physical_lines:
    - [1, 94]
    sha256_short12: 8a04c2610fe0
    use: MA 共用条文、发布、收取和模型依据
    member_of: MA 1.1-r10.359 review kit
  RULE27:
    path: FULL-RULES.md
    fixed_version_short12: 590e4eb16508
    physical_lines:
    - [1, 572]
    sha256_short12: c875594cc212
    use: MA 共用条文、发布、收取和模型依据
    member_of: MA 1.1-r10.359 review kit
  OWNER:
    path: snapshots/window-184-190/owner-resume.json
    version: 本机接收原件
    physical_lines:
    - [1, 24]
    sha256_short12: 65a6e4d9cf9b
    use: 184–190 的直接授权及停点
  DISPATCH:
    path: snapshots/window-184-190/round-184/dispatches/author.json
    version: 本机接收原件
    physical_lines:
    - [1, 17]
    sha256_short12: 4965dbca107f
    use: 本人派单实际实例
  STATE:
    path: snapshots/window-184-190/round-184/state.json
    version: 本机接收原件
    physical_lines:
    - [1, 82]
    sha256_short12: 63a4e6cfcf4e
    use: 本人接收时角色绑定及来站基线
  PACKAGE:
    path: snapshots/window-184-190/round-184/package.json
    version: 本机接收原件
    physical_lines:
    - [1, 14]
    sha256_short12: d3eb0c4c2f87
    use: 本批六件与写区
  G00:
    path: snapshots/window-184-190/round-184/author-g00/verified.json
    version: 本机接收原件
    physical_lines:
    - [1, 140]
    sha256_short12: 9a2d7b06e0d9
    use: 本人首次 G00 原始见证
  RULE_PACK:
    path: snapshots/window-184-190/guidance.json
    version: 本机接收原件
    physical_lines:
    - [1, 226]
    sha256_short12: a7f6c34b74f2
    use: 28 项固定读取清单
  A183_ORIGINAL:
    path: snapshots/window-179-183/round-183/reviewer-notes/original.md
    version: 本机接收原件
    physical_lines:
    - [1, 198]
    sha256_short12: 53dda0c32d53
    use: 具名独审原件，与正式发表版 L85 起字节相同
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
    body_used_physical_lines:
    - [107, 115]
  Y184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml
    version: 本批作者冻结候选原字节，待发表
    blob_short12: 443fe51e9c98
    sha256_short12: da904355027c
    physical_lines:
    - [2079, 2192]
    - [2194, 2566]
    nodes_physical_lines:
    - [2079, 2192]
    edges_physical_lines:
    - [2194, 2566]
    subgraphs:
      r183_01:
        node_lines:
        - [2079, 2102]
        edge_lines:
        - [2194, 2307]
      positioned_tty_184:
        node_lines:
        - [2103, 2192]
        edge_lines:
        - [2308, 2566]
    use: 本索引绑定成品并定位图段
  G184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot
    version: 本批作者冻结候选原字节，待发表
    blob_short12: 5f316ede911c
    sha256_short12: 0aa181a9c7de
    physical_lines:
    - [514, 526]
    - [530, 596]
    nodes_physical_lines:
    - [514, 521]
    - [530, 559]
    edges_physical_lines:
    - [522, 526]
    - [560, 596]
    subgraphs:
      r183_01:
        node_lines:
        - [514, 521]
        edge_lines:
        - [522, 526]
      positioned_tty_184:
        node_lines:
        - [530, 559]
        edge_lines:
        - [560, 596]
    use: 本索引绑定成品并定位图段
  RESULT1:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md
    version: 本批作者冻结候选原字节
    blob_short12: 0e5d397e4ccf
    physical_lines:
    - [1, 340]
    use: 逐件绑定及范围检查
  RESULT2:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
    version: 本批作者冻结候选原字节
    blob_short12: 54639bb4ce70
    physical_lines:
    - [1, 1135]
    use: 逐件绑定及范围检查
  RESULT3:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/evidence.md
    version: 本批作者冻结候选原字节
    blob_short12: 58825efd32d4
    physical_lines:
    - [1, 1124]
    use: 逐件绑定及范围检查
read_channel: mixed
read_channel_detail: 本机固定 Git 对象、本人首次 GitHub GET 的完整 ref/活动分页、历史固定 Contents 与 Git Blob 归档。
guidance_readback:
  project_files: 16
  work_order: §31 / L610
  MA_shared: 1.1-r10.359，01–14 和 16，全文 L1–572
  Mnemosyne: 仅项目局部接收、命名
  personal_fixed_entries: 28
  receipt_sha256_short12: 54ea3f5d48cf
task_received: true
author_formal_marker_at_G00: 0
G00:
  at: '2026-12-12T15:58:37+08:00'
  refs_full_names_short_values:
    refs/heads/agent/MYOS2-LEAD-002: bb6bf400ba90
    refs/heads/claude/dazzling-cori-q0dnyt: e6afac9fce0a
    refs/heads/time: a039d9803ade
    refs/heads/master: 265f8a5a04cd
  prs:
    16:
      state: Open/Ready
      head_short12: bb6bf400ba90
      base_ref: master
      base_metadata_short12: de3bb1df906a
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      discussion_fourfield_fingerprint: 84d0bf321f79886a
      pages_through_first_empty:
        issue-comments: [21, 0]
        inline-comments: [0]
        reviews: [1, 0]
    17:
      state: Open/Draft
      head_short12: e6afac9fce0a
      base_ref: master
      base_metadata_short12: de3bb1df906a
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      discussion_fourfield_fingerprint: e30e85647b4b8650
      pages_through_first_empty:
        issue-comments: [100, 100, 100, 69, 0]
        inline-comments: [0]
        reviews: [30, 0]
  direct_ref_full_comparison: PASS
  direct_master_tree:
    tree_short12: 6573fbc8756d
    parent_short12_in_order: [e8e60cd19540, a039d9803ade]
    workspace_non_tree: 149
    rest_non_tree: 1107
  present_required_markers: 222
  absent_required_markers: 122
  author_marker_count_at_G00: 0
  result_directory_empty: true
  publisher_lock_free: true
  prior_discussions_equal: true
old_source_canary:
  historical_master_short12: e8e60cd19540
  result: 互异，配对原行各一归属
  line_counts:
    FLAGS:
      T:
        source: FLAGS_T
        line: 41
        line_sha256_short12: cbbe2a0a6613
        counts_time_and_historical_line: [1, 0]
      H:
        source: FLAGS_H
        line: 40
        line_sha256_short12: c507a180ec1d
        counts_time_and_historical_line: [0, 1]
      M:
        source: FLAGS_M
        line: 41
        line_sha256_short12: cbbe2a0a6613
        counts_time_and_historical_line: [1, 0]
    PANIC:
      T:
        source: PANIC_T
        line: 79
        line_sha256_short12: fbc05cdd7f27
        counts_time_and_historical_line: [1, 0]
      H:
        source: PANIC_H
        line: 79
        line_sha256_short12: 274d8814828a
        counts_time_and_historical_line: [0, 1]
      M:
        source: PANIC_M
        line: 79
        line_sha256_short12: fbc05cdd7f27
        counts_time_and_historical_line: [1, 0]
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
P9_item_7_live_text_exclusivity: NOT_APPLICABLE_TO_LIVE_BRANCH_IDENTITY_SAME_BLOBS
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 12
  quotes_reconfirmed: 12
  downgraded_to_inferred: 0
P1_count_by_file:
  MANIFEST.md: 0
  kernel-tty-positioned-output.md: 0
  facts-and-boundaries.yaml: 0
  kernel-tty-positioned-output-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
P6_labels_by_file:
  MANIFEST.md: 0
  kernel-tty-positioned-output.md: 0
  facts-and-boundaries.yaml: 0
  kernel-tty-positioned-output-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 12
expected_prior_exec_non_tree_items: 2428
D00: [R183-01]
six: [MANIFEST.md, kernel-tty-positioned-output.md, facts-and-boundaries.yaml, kernel-tty-positioned-output-paths.dot, deferred-findings.yaml,
  evidence.md]
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/
write_retry_log: NOT_APPLICABLE_AUTHOR_READ_ONLY_REMOTE
actual_G04: PENDING_POST_PUBLICATION
stage_stop:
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
frozen_old_exec_objects:
  M183:
    blob_short12: 3d2e3fd21aec
    sha256_short12: fa814ad326d4
    bytes: 47564
  B183:
    blob_short12: 4d53fa201e7e
    sha256_short12: 35f41dc5107c
    bytes: 19581
  Y183:
    blob_short12: 5a1a5e51327b
    sha256_short12: 17a26948872a
    bytes: 85663
  G183:
    blob_short12: f034459e30d8
    sha256_short12: 2b234b6efa7a
    bytes: 14571
  D183:
    blob_short12: e9a32ec83af6
    sha256_short12: f90cf6343285
    bytes: 35447
  E183:
    blob_short12: a73fcbd2e5a8
    sha256_short12: ead4c7e7f7a7
    bytes: 22809
---

# 第 184 批候选索引

七个定点写入请求完成两路静态复算。四个固定调用、两套光标和最终绘字均有定位。第 183 批的 R183-01 双图补正与 K02 两次见证已备齐，状态 OPEN 待独审。本次成果冻结待经办发表，作者本人正式发表后的回读和主线验收均待完成。

| 六件 | 用途 | 预发表 Blob 短 12 | 字节 |
| --- | --- | --- | --- |
| MANIFEST.md | 接收、输入与检查索引 | 作者外置收据绑定 | 见作者外置收据 |
| kernel-tty-positioned-output.md | 维护者报告 | 0e5d397e4ccf | 19805 |
| facts-and-boundaries.yaml | 两路、各个输入、像素及事实图 | 443fe51e9c98 | 72077 |
| kernel-tty-positioned-output-paths.dot | 两张可分读的 DOT 子图 | 5f316ede911c | 28273 |
| deferred-findings.yaml | R183-01、旧裁定和技术待证 | 54639bb4ce70 | 47082 |
| evidence.md | 十二窗及冻结新旧图实际对照 | 58825efd32d4 | 51488 |

## 本人接收与首次 G00

Owner 已授权 184–190，末批完成后停。作者 `MYOS2-LEAD-002-CODEX-EXEC-44`，真实派单 `01a26942-658b-7201-9e9b-aa559a90beac`，客户端 `gpt-6.2-sol / max`，后端 `UNATTESTED`。发令时的 HOLD 为历史状态，首次 G00 为此次派单后上海时间 `2026-12-12T15:58:37+08:00`。四个完整 ref 名与各自完整提交对象逐一核同。执行父 2,428 个非树项，目标路径为空，发表锁可用。原 PR16 和 PR17 的正文及顶评、提交评审、行评均读到首个空页。本人正式交付标记在首次 G00 为零。 [固定合同](https://github.com/08822407d/MyOS2/blob/bb6bf400ba90/agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md#L204) · [PR17 当时发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7647624425) · [PR16 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7647625963)

| G00 对象 | 当时结果 |
| --- | --- |
| lead | `refs/heads/agent/MYOS2-LEAD-002` → `bb6bf400ba90` |
| exec | `refs/heads/claude/dazzling-cori-q0dnyt` → `e6afac9fce0a` |
| time | `refs/heads/time` → `a039d9803ade` |
| 现行 master | `refs/heads/master` → `265f8a5a04cd`，树 `6573fbc8756d`，父序历史 master、固定 time |
| 两 PR | #16 Open/Ready，21 顶评、1 评审、0 行评；#17 Open/Draft，369 顶评、30 评审、0 行评。base 名均 master，元数据中的 base 快照为 `de3bb1df906a`。 |

历史 master `e8e60cd19540` 和固定 time 的两处金丝雀仍逐字排他。现行 master 与 time 对这两处同 Blob、同原行，历史的排他检查无法区分当前两个 ref，身份以完整 ref 和完整 commit 对象为准。P9 第 7 项按该事实登记。现行 master 的 `agent-workspace/` 149 项和其余 1,107 项分别与第一、第二父逐路径、类型、模式及对象一致。 

## 作者静态自检

- P1 对六个冻结结果逐件扫连续 40 位大小写十六进制，均为零。P6 为 12/12/0，十二个定义体窗都留在证据件，重新从原 Blob 核字节、范围、TAB 和 LF。其余引用为普通定位，行段在各用件来源头。
- P2/P9 第 2、3、4、5、13 项的本次定点核对包括固定对象、行段、直接支持、十二窗、实际图与来源。P3/P9 第 7、8 项包含上列两种时点和 direct master 写区原句。无外部事实引用，P5/P9 第 6 项不适用；无代码、改动块或降级围栏交付，P9 第 9、10、12 项不适用。P9 第 11 项以实际阶段及 `NOT_RUN` 核实。
- P7 留运行和配置缺口，P8 保留 183 原件及既有裁定。本批的 D00 为 `R183-01`，作者候选无新判闭。P10–P13 依文档形态、真实署名、历史来源与阶段边界核对。
- 完整本地 P9、预处理、项目程序和脚本、编译、链接、Graphviz、实际设备 I/O、VM、实机及项目运行均为 `NOT_RUN`。
