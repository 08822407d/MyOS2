---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X14
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X14（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md
open_questions:
- MyOS2:182:U182-01，实际翻译单元、工具链、活动定义和 ABI 待证。
- MyOS2:182:U182-02，真实设备身份、配置读数及读间一致性、运行时表和入口活动待证。
- 十八条继承的技术待证按各自原条件保留。
followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
role_instances:
  coordinator:
    task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
    canonical: MYOS2-A-X14
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a268e0-ba91-7372-9b1c-cea516557d67
    canonical: MYOS2-LEAD-002-CODEX-EXEC-42
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a268f4-fade-7e93-abca-a3a2501d7eb0
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-182
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a26901-ae3f-7f91-a3f6-5c93dd696879
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-183
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-42
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-182
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-183
published_by: MYOS2-A-X14
reviewed_exec_short12: 792c5000c8c5
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
author_P6: 12/12/0
independent_recheck_P6: 12/12/0
independent_report_sha256_short12: 7746d23e7261
designed_contract_sha256_short12: 0e7e242031c7
D00: []
closed_items:
- R181-01
- R181-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第182批独立技术裁定与主线采纳

第 182 批八例的字段、名称顺序和入口次数均与固定源码相合，两图各 38 节点、53 边，P6 复核 12/12/0。R181-01、R181-02 分别判闭，D00 为空。正式裁定 PASS_PENDING_LOCAL，完整本地 P9 与项目运行均为 NOT_RUN。

X14 核对了第182批合同、执行提交 `792c5000c8c5` 的六件冻结成果、作者本人 G04 停笔回执和 MYOS2-LEAD-002-CODEX-REVIEW-182 具名原件，采纳其技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 与正式裁定 `PASS_PENDING_LOCAL`。本批结束时文档未结项为无，本批判闭项为R181-01、R181-02。完整本地 P9 和实际运行待证。

MYOS2-LEAD-002-CODEX-EXEC-42 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7646404139)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-182 提交。MYOS2-A-X14 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-183 提交[后继合同](../253-kernel-keyboard-scancode-consumption-contract.md)。

以下为独审原件，SHA-256 短12 为 `7746d23e7261`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
record_type: independent_static_technical_review
evidence_class: 固定源码、两个原始图文件、作者六件及 GitHub 原始回读、独立整数复算
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
phase: 2
status: final
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-182
reviewer_task_id: 01a268f4-fade-7e93-abca-a3a2501d7eb0
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
current_direct_master_short12: 265f8a5a04cd
lead_short12: 09e2f34ac907
reviewed_exec_short12: 792c5000c8c5
reviewed_author_task_id: 01a268e0-ba91-7372-9b1c-cea516557d67
reviewed_author_stop: true
contract_designer_task_id: 01a268d0-6948-7b31-9536-c2fee7d01745
read_channel: X14 专用检出的固定 Git 对象、GitHub 原始回读、独审实取四个完整远端引用及提交对象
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
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-device-number181-reviewed-pci-class182.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/init/main.c
- mykernel/arch/x86_64/myos/MineOS_PCI.c
- mykernel/arch/x86_64/myos/MineOS_PCI.h
- mykernel/include/linux/device/pci_ids.h
- mykernel/drivers/pci/pci_ids.c
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/request-handoff.md
- agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
- mykernel/block/genhd.c
- mykernel/include/linux/block/genhd.h
- mykernel/include/linux/kernel/kdev_t.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
guidance_readback:
  project_documents: 16
  work_order_last_section: 31
  work_order_last_line: 610
  ma_shared_full_text: 1.1-r10.359 / 01–14、16 / L1–572
  mnemosyne: 项目局部接收与命名
  personal_ledger_entries: 28
independent_selfcheck_sha256_short12: 5b66dc1304ad
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
reviewed_author_P6: 12/12/0
independent_recheck_P6: 12/12/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: PASS_PENDING_LOCAL
D00: []
closed_items:
- R181-01
- R181-02
full_local_P9: NOT_RUN
actual_project_runtime: NOT_RUN
open_questions:
- MyOS2:182:U182-01，实际翻译单元、工具链、活动定义和 ABI 待证。
- MyOS2:182:U182-02，真实设备身份、配置读数及读间一致性、运行时表和入口活动待证。
- 十八条继承的技术待证按各自原条件保留。
---

## 第 182 批独立审查

**有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定 `PASS_PENDING_LOCAL`。** 固定源码支持八组题给读数的字段、写名和调用点结果。P02 到达 NVMe 入口一次，P04 由扫描器后一次读取抵达 XHCI 入口一次。两组同值项分别写名两次，终止项写名零次。R181-01 和 R181-02 各自判闭，本批结束时文档未结项 D00 为空。完整本地 P9 和项目运行均为 `NOT_RUN`。 [252 号合同](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L278) · [作者正式回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7646404139)

### R181-01　C04 的数学量与实际求值，CLOSED

我从 C251（`19b18b7871fe`，Blob `09d94413b4d8`）L273–287 重取 C04。主号 8，首号 1048560，请求数 0。固定源码 `genhd.h`（`6d9b3ba5295b`）L94–96 给出三个 int 字段，L151 定位对象取得式，L159–161 定位独立 helper。`kdev_t.h`（`bf05dd06471e`）L7–12 给出 20 个低位。题给首号与数量相加为 1048560，独占上界为 1048576，上界减去原首号等于 16。这个 16 登记在 `capacity_minus_input_first`。

`genhd.c`（`605a982b099a`）L74 先取得对象，L84 显式主号为真，L85 数量为零，L86 返回 `-EINVAL`。数量字段仍为 0。L91 写回、L93 源式求和与比较、L108 编号赋值和 L109 `device_add` 均未到达。独立区间路在首道非零检查拒绝。两路赋号可达性均为 false，差为 0。有效数量、守卫后余量及数量比较均为 `NOT_EVALUATED`。源路的加法及比较类型、编号、helper 比较与回拆也各自保留未求值。

181 原事实 `d27f8feacdc4` L962、964 与原证据 `630578d66c02` L456 确有旧差异。旧主件 `e6a81cadd00f` L329、332、340 和发表版主审 `35ba6a779da5` L192 给出两路的停止点与补正条件。我分别解析执行提交 `792c5000c8c5` 中的两件，比较映射、序列及全部 88 个标量叶值（含证据行号）。差异为 0。两件都独立登记了原题、三份源码、三件 181 载体及发表版主审。

| 182 成品 | 题给量、源路及独立路 | 差量与来源 |
| --- | --- | --- |
| 事实件 `ad291d2c0da0`，整段 L2258–2367 | L2263–2275、2276–2301、2302–2309 | L2310–2367 |
| 证据件 `4196496c75bc`，整段 L503–612 | L508–520、521–546、547–554 | L555–612 |

[原题与次序](https://github.com/08822407d/MyOS2/blob/19b18b7871fe/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L282) · [事实件补正](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml#L2258) · [证据件补正](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md#L503)

### R181-02　三个历史任务的原头与消费，CLOSED

逐项回到下列固定 Blob 的 `followup_id` 行及同件正文，然后核 182 主件 `8b2940326458` 自己的 `inputs_read`、对象表、消费映射和正文。原始标识与引用字面相符，原先缺失的三行现均在各自申报范围内。

| 原键、提交、Blob | 原头及正文 | 181 主件行 | 182 主件的路径行、对象段、映射段、正文行 |
| --- | --- | --- | --- |
| H07，`341c0ed276d6`，`a208e4ed3c0c` | L4 `CORE-USER-BOUNDARIES-07`，L5、255–259 的 GAP-U05 给出 console (5,1) 登记链 | L346 | L38、212–222、290–300、455 |
| H95，`ee2b7f4f92fc`，`70f344156c84` | L6 `CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95`，L8、40–49 的内置控制台输出、登记与视频准备范围 | L348 | L40、236–248、319–329、456 |
| H115C，`ee2b7f4f92fc`，`2cc6691f9206` | L4 `CORE-USER-MEMDEV-SCALAR-IO-115`，L5、72–76 的三种字符设备标量读写、结果与位置 | L349 | L41、249–259、330–340、457 |

H54（`829cd760da15`）L4、183–189、202–207 仍能对应 RH54-A14 的 `devt` 成员和 RH54-A16 的 `MAJOR`。H115E（`7e4475968f89`）五个条目的起始行依次为 654、663、672、681、692，原段止于 701。182 主件 L458、459 保留两项，181 主件分别在 L347、349 消费。O54 的 NVMe/XHCI 请求完成背景另在 182 主件 L461 定位。本批新增的取证范围是设备类别和调用点。 [181 主审原要求](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md#L194) · [182 主件的历史来源](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md#L449)

### 八例与完整名称表

`kernel_init` L288 调用 `scan_PCI_devices`。扫描器在 L193–195 对首次 ID 字 V 的低半字作筛选，头分析在 L70–72 独立读取 VH 并保存低、高半字，L80–84 又从 Hword 保存低至高的四个字节。头分析返回后，扫描器 L200 再读 S，舍低八位，用高 24 位查表。通用路径 `pci_setup_device` L147 调用 `pci_class`，后者 L82–84 读完整配置字。题设其输出实参取与 Hword 相等的 Gword，L149–150 给 `revision`、`class` 赋值。头成员及通用成员分别见 `MineOS_PCI.h` L21、26–35 与 `pci.h` L514–515，宽度采用合同给定的无符号 32/16/8 位。直接读取的候选类型链分别在内核 `int-ll64.h` L11、15、17、19 和 UAPI 同名头 L21、24、27。 [MineOS 读数与筛选](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L193) · [通用赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L147)

我先按源式位移、掩码和顺序扫描求一遍，再用 65536 和 256 的商余、字节权和与独立构成的有序多值表复算。下表数值均为十六进制。头四字节顺序是 revision、接口、子类、主类。每个通过首筛的案例中，通用 revision 等于头的首字节，通用 class 等于头后三字节按高到低重组。每个命中普通条目均求值两个入口条件，最后一栏依次为每个条件的求值次数，以及 NVMe/XHCI 的真次数与调用点抵达次数。

| 例 | V 低半字 | VH 的厂商/设备 | 头四字节 | G class | S 键/舍弃字节 | 命中索引、T 表行与写名顺序 | 每条件求值，真/调用（NVMe、XHCI） |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | ffff，continue | 未到达 | 未到达 | Gword 未给 | 未到达 | 未进入查表 | 未到达 |
| P02 | 1234 | 1234/5678 | 21 02 08 01 | 010802 | 010802/21 | 8，L15，NVM IO | 1，(1,0)/(1,0) |
| P03 | 1234 | 1234/5678 | 01 03 08 01 | 010803 | 010803/fe | 9，L16，NVM Admin | 1，(0,0)/(0,0) |
| P04 | 1234 | abcd/4321 | 11 02 08 01 | 010802 | 0c0330/22 | 77，L106，USB XHCI | 1，(0,1)/(0,1) |
| P05 | 0001 | 0001/1234 | ab 00 03 0c | 0c0300 | 0c0300/ab | 73，L102，USB → 74，L103，USB UHCI | 2，(0,0)/(0,0) |
| P06 | 0001 | 0001/1234 | 10 00 07 0c | 0c0700 | 0c0700/10 | 81，L110，IPMI → 82，L111，IPMI SMIC | 2，(0,0)/(0,0) |
| P07 | 0001 | 0001/1234 | a5 31 03 0c | 0c0331 | 0c0331/a5 | 完整表内无命中 | 0，(0,0)/(0,0) |
| P08 | 0001 | 0001/1234 | 37 ff ff ff | ffffff | ffffff/37 | 终止项守卫退出 | 0，(0,0)/(0,0) |

P03 两次类别读取的低字节差为 253，类键差为 0。P04 首读高半字为 ffff，低半字 1234 放行。其头和 Gword 同取 01080211，分派 S 取 0c033022。后读相对头读的类差为 719662，低字节差为 17。七个通过首筛的案例中，VH、Hword、S 和 Gword 均能由各字段回合原值，两个模型的数值及计数差为 0，索引和名称序列逐项相等。P01 后续字段和比较的未到达状态亦一致。 [八例输入](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L282) · [作者字段记录](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml#L1146) · [证据件八例](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md#L465)

名称表的每一行均从 `pci_ids.c` 的初始化反查 `pci_ids.h` 的确切常量行。97 个普通条目共 95 个不同键，未解析数为 0。NVMe 的 I L35/T L15 对应 010802，Admin 的 I L36/T L16 对应 010803。XHCI 的 I L132/T L106 为 0c0330。USB/UHCI 使用 I L128、129，IPMI/SMIC 使用 I L136、137。这两组各在连续的两条 T 表项命中。M L217 在命中后继续递增，故循环末次写名分别为 USB UHCI、IPMI SMIC。每次完整查表做 97 次普通比较、98 次终止守卫检查。P07 的相邻接口无匹配，P08 的键与索引 97、T L140 的终止值相同，M L204 先退出。两例的名称写入序列均为空，先前名称题设未给。在同类值后追加普通项将增加一次写名。若它恰等于特殊入口键，且先前调用正常返回，该入口的到达次数也会增加。 [固定常量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci_ids.h#L128) · [表序和终止项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/pci_ids.c#L102) · [全部普通行和两组重复](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml#L523)

### 十二个定义窗与两份冻结图

逐个对照固定 Blob、符号定义和证据件围栏内的原字节。范围计入所有 TAB、空行和行末 LF。证据件有 12 个正式标签，另五件各为 0，独审复核 P6 为 `12/12/0`。J 为 `init/main.c`，M 为 `MineOS_PCI.c`，G 为通用 `probe.c`，T 为 `pci_ids.c`，R 为 `pci_regs.h`。

| 窗 | 固定定义、物理行 | 证据件原引文行 | 字节/TAB/LF | 窗口 SHA-256 短12 |
| --- | --- | --- | --- | --- |
| E01 | J · kernel_init L288 | L317 | 21/1/1 | `f90b6db8a834` |
| E02 | M · scan_PCI_devices L193–195 | L326–328 | 141/14/3 | `d8abfe0a0f04` |
| E03 | M · scan_PCI_devices L197–200 | L337–340 | 228/12/4 | `c4444908cd4e` |
| E04 | M · analysis_PCI_Config L70–72 | L349–351 | 134/3/3 | `0985bb374d6b` |
| E05 | M · analysis_PCI_Config L80–84 | L360–364 | 216/5/5 | `96160b3cffcc` |
| E06 | G · pci_class L82–84 | L373–375 | 84/3/3 | `9693d15586e8` |
| E07 | G · pci_setup_device L147–150 | L384–387 | 108/5/4 | `12ab2ca6dfb1` |
| E08 | T · PCI_ID_NAME L3 | L396 | 60/0/1 | `8dc4fb4a0bfb` |
| E09 | M · scan_PCI_devices L203–206 | L405–408 | 132/17/4 | `b9f061ac0660` |
| E10 | M · scan_PCI_devices L208–211 | L417–420 | 119/19/4 | `41a329426f17` |
| E11 | M · scan_PCI_devices L213–217 | L429–433 | 102/23/5 | `0269aa037592` |
| E12 | R · PCI_CLASS_REVISION L71 | L442 | 80/5/1 | `1d8fb238d7a4` |

从两份冻结成品另起解析，事实件 L2370–2483、2485–3022 与 DOT L176–213、215–267 各得 38 节点、53 边。节点按 ID、label、kind 比对，边按 ID、双端点、kind、condition、value_expr 和有序 evidence_keys 比对。两侧重号、单侧独有、字段差、悬空端点及未解析证据键数各为 0。53 边按种类为调用 11、数据 20、控制 19、模型对照 3。独立数值比较与源中的实际调用可在 kind 和条件上区分。证据件 L619–646 的数量和逐边抄录与两份成品相合。

| 边 ID，事实件 / DOT 行 | 起点 → 终点 | 种类、条件 | 值式 | 证据键 |
| --- | --- | --- | --- | --- |
| `p04.same_word`，L2879–2889 / L256 | `m.h → p04.same` | `model_comparison`，`P04 使用同一给定值` | `Hword=Gword=0x01080211` | G01 E05 E06 E07 |
| `p04.to_generic`，L2890–2900 / L257 | `p04.same → g.word` | `model_comparison`，`P04 独立 G 路的输出条件` | `Gword=0x01080211；G class=0x010802，revision=0x11` | G01 E06 E07 O07 |
| `p04.separate_read`，L2901–2910 / L258 | `m.s → m.key` | `data`，`P04；头分析已返回且 S=0x0c033022` | `S >> 8 = 0x0c0330；舍弃 0x22` | G01 E03 E12 |
| `p04.xh_call`，L2911–2923 / L259 | `m.xh_pred → m.xh_call` | `call`，`P04；S 的键匹配 T L106 且等于 0x0c0330` | `M L214 到达 XHCI_init 一次；NVMe 入口零次` | G01 E09 E10 E11 O04 O05 |
| `p05.second_write`，L2949–2961 / L262 | `m.name → p05.second` | `data`，`P05；键 0x0c0300，索引 74，T L103` | `devtype_name=USB UHCI；循环内最后一次写名` | G01 E09 E10 E11 O04 O05 |
| `p06.second_write`，L2987–2999 / L265 | `m.name → p06.second` | `data`，`P06；键 0x0c0700，索引 82，T L111` | `devtype_name=IPMI SMIC；循环内最后一次写名` | G01 E09 E10 E11 O04 O05 |
| `p08.sentinel_guard`，L3000–3010 / L266 | `t.end_guard → p08.sentinel` | `control`，`P08；索引 97，T L140，idname->class == 0xFFFFFF` | `CCSCPIF=0xffffff；while 条件为假，跳过普通比较和名称写入` | G01 E03 E09 O05 |
| `p08.exit`，L3011–3022 / L267 | `p08.sentinel → t.stop` | `control`，`P08 终止行守卫为假` | `本候选没有写 Undefined，两个入口次数为 0` | G01 E09 E10 E11 O05 |

[事实图](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml#L2368) · [DOT 图](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot#L173) · [两份成品回读](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md#L615)

### 六件、分支与待证项

六件在候选字节、执行提交对象、固定及活动 Contents、API Blob 五处逐件相合。执行提交 `792c5000c8c5` 唯一父为 `f604678d9ef1`。父树 2416 个非树项的路径、模式、类型和对象逐项保留，新树有 2422 项，新增六件合计 212511 字节。每件的自身来源、Blob 或本机原始摘要、申报物理行范围和角色逐件核过。P1 各为 0。

| 冻结件 | Git Blob 短12 | 字节 / 物理行 | 不重复输入路径 |
| --- | --- | --- | ---: |
| `MANIFEST.md` | `9c0a439d0f90` | 33048 / 942 | 37 |
| `kernel-pci-class-dispatch.md` | `8b2940326458` | 22346 / 461 | 20 |
| `facts-and-boundaries.yaml` | `ad291d2c0da0` | 76332 / 3022 | 19 |
| `kernel-pci-class-dispatch-paths.dot` | `c9097f8cd628` | 16987 / 268 | 11 |
| `deferred-findings.yaml` | `e4507e5d6c53` | 33042 / 821 | 18 |
| `evidence.md` | `4196496c75bc` | 30756 / 648 | 22 |

作者本人首次 G00 为上海 14:11:59，发表前作者专属标记为零。首轮两 PR 的顶评、提交评审、行评依次为 #16 的 19/1/0 与 #17 的 365/30/0。X14 于 14:31:44 完成发表回读，作者本人 14:33:16 回读停笔。发表后 #16 为 Open/Ready，仍为 19/1/0，#17 为 Open/Draft，计 366/30/0。本轮新增的作者顶评为 7646404139。上述三类列表均循各自分页到首个空页，正文长度为 65532、65507 个 UTF-16 单元。两 PR 的 base 分支均为 master，元数据所附提交 `de3bb1df906a` 单列。

上海 14:43:30 本人直接查询远端完整 ref，核每个完整对象号、对象类型 commit、对应留存的直接引用响应。`refs/heads/agent/MYOS2-LEAD-002` 为 `09e2f34ac907`，`refs/heads/claude/dazzling-cori-q0dnyt` 为 `792c5000c8c5`，`refs/heads/time` 为 `a039d9803ade`，`refs/heads/master` 为 `265f8a5a04cd`。direct master 的两父依次是历史 master `e8e60cd19540` 和固定 time。树 `6573fbc8756d` 的 149 个 `agent-workspace/` 项等于第一父同部分，其余 1107 项等于第二父同部分。

| 文件 | 固定 time | 历史 master | 实时 direct master |
| --- | --- | --- | --- |
| `mykernel/scripts/options_flags.cmake` | L41 `-mcmodel=kernel -fno-pie -fno-pic`，Blob `6019436417ad`，整行摘要 `cbbe2a0a6613` | L40 `-mcmodel=large -fPIE`，Blob `69f129d529fe`，整行摘要 `c507a180ec1d` | L41 与 time 同 Blob、同整行 |
| `mykernel/debug/panic.c` | L79 `smp_processor_id()`，Blob `2e9d5b195559`，整行摘要 `fbc05cdd7f27` | L79 `raw_smp_processor_id()`，Blob `a66882bf491d`，整行摘要 `274d8814828a` | L79 与 time 同 Blob、同整行 |

两个历史金丝雀的原行在本侧各命中 1 次，在对侧各为 0。现行 time 和 direct master 各命中同一原行 1 次。P9 第 7 项的实时文本排他条件失效，实时身份由上述四引用及提交确认。可读 P9 第 1–5、13 项已核长串、定义窗、路径存在与行界、计数及强制窗。第 6 项外部标签与检索句柄均为零。第 8 项核 direct master 的 `conventions.md` L6 完整启动原句及每件实际读取通道。第 9、10、12 项在六份常规静态文件中不适用，第 11 项核静态与运行表述。预处理、项目脚本、编译、链接、Graphviz、设备 I/O、虚拟机、实机、项目运行及完整本地 P9 均为 `NOT_RUN`。 [执行提交](https://github.com/08822407d/MyOS2/commit/792c5000c8c5) · [direct master](https://github.com/08822407d/MyOS2/commit/265f8a5a04cd)

182 待证件 L267–298 的两项 OPEN 是作者交付时点。我的两个判闭结论据上文分别成立。八项历史判闭按 181 载体 `3dc3a8a1770b` L284–486 及原裁定回取，涉及 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02。后两项分别对应 180 发表版主审 L207–215、217–226。十八条技术待证逐条回到 181 载体 L488–904，种类、状态、前提、已知与未知、影响、静态与运行范围和重开条件一致。新项 `MyOS2:182:U182-01` 需要获准的实际翻译单元、工具链、活动头和 ABI 证据。`MyOS2:182:U182-02` 需要真实 BDF、各次配置读值、活动名称表及调用或设备观测。两项均为 `needs_evidence`。 [本批文档与技术事项](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L267) · [本批新增技术待证](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L776)

独审署名　`MYOS2-LEAD-002-CODEX-REVIEW-182`，真实后台实例 `01a268f4-fade-7e93-abca-a3a2501d7eb0`。派单可见 `gpt-6.2-astra / max`，独立后台认证 `UNATTESTED`。本人按工作令 §31 核 16 项项目规范，工作令至 L610，另取 MA 共用 1.1-r10.359 十五条全文与配套入口，以及 Mne 局部接收与命名范围，逐文件读账共 28 项。合同设计、六件作者与本次独审为三个不同实例。
