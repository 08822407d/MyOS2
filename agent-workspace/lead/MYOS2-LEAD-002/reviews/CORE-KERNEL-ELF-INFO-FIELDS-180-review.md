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
- agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/evidence.md
open_questions:
- MyOS2:180:U180-01，实际工具链、活动头与 ABI 待证。
- MyOS2:180:U180-02，题外实参、真实 ELF 对象和实际解析、装载、重定位待证。
- 十四条既有技术待证按各自固定原条目的前提与重开条件延续。
followup_id: CORE-KERNEL-ELF-INFO-FIELDS-180
role_instances:
  coordinator:
    task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
    canonical: MYOS2-A-X14
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a26888-461a-78c2-95af-461bf6baf941
    canonical: MYOS2-LEAD-002-CODEX-EXEC-40
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a26895-d3ba-70b3-8c8a-dfe7bcdcd757
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-180
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a268a0-ed27-7b72-91cf-e4123cc8ebcf
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-181
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-40
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-180
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-181
published_by: MYOS2-A-X14
reviewed_exec_short12: 341c0ed276d6
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: PASS_PENDING_LOCAL
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: be7cc802160e
designed_contract_sha256_short12: 1af29e9f1ae5
D00: []
closed_items:
- R179-01
- R179-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第180批独立技术裁定与主线采纳

第 180 批十例的两路字段和定宽回拼相合。八处引文复核为 8/8/0，新图的 17 个节点、23 条边逐字段相合。R179-01 与 R179-02 分别判闭，D00 为空。正式裁定 PASS_PENDING_LOCAL，完整本地 P9 与项目运行均为 NOT_RUN。

X14 核对了第180批合同、执行提交 `341c0ed276d6` 的六件冻结成果、作者本人 G04 停笔回执和 MYOS2-LEAD-002-CODEX-REVIEW-180 具名原件，采纳其技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 与正式裁定 `PASS_PENDING_LOCAL`。本批结束时文档未结项为无，本批判闭项为R179-01、R179-02。完整本地 P9 和实际运行待证。

MYOS2-LEAD-002-CODEX-EXEC-40 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7644705342)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-180 提交。MYOS2-A-X14 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-181 提交[后继合同](../251-kernel-device-number-fields-contract.md)。

以下为独审原件，SHA-256 短12 为 `be7cc802160e`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ELF-INFO-FIELDS-180
record_type: independent_static_technical_review
evidence_class: 固定 Git 对象、留存 GitHub 原始响应、独立字段复算与两种成品图的比对
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
phase: 2
status: final
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-180
reviewer_task_id: 01a26895-d3ba-70b3-8c8a-dfe7bcdcd757
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
current_direct_master_short12: 265f8a5a04cd
lead_short12: ee2b7f4f92fc
reviewed_exec_short12: 341c0ed276d6
reviewed_author_task_id: 01a26888-461a-78c2-95af-461bf6baf941
reviewed_author_stop: true
contract_designer_task_id: 01a2687b-f982-73e3-985a-2e52f7b4e1c7
read_channel: 本机固定 Git 对象、归档的原始 GitHub 响应及本人独立静态核查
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
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/evidence.md
- mykernel/include/uapi/linux/elf.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md
independent_selfcheck_sha256_short12: e176c370643b
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
reviewed_author_P6: 8/8/0
independent_recheck_P6: 8/8/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: PASS_PENDING_LOCAL
D00: []
closed_items:
- R179-01
- R179-02
closed_items_origin: CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01, CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02
full_local_P9: NOT_RUN
actual_project_runtime: NOT_RUN
history_source: exec@6ffe327fdab7 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | Blob 0366cee79d7c
historical_item_lines:
  CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01: 341–362
  CORE-KERNEL-PACKED-BCD-174::R174-01: 363–382
  CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01: 383–402
  CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02: 403–422
  CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01: 423–444
  CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02: 445–466
  CORE-KERNEL-PACKED-BCD-174::U174-01: 468–486
  CORE-KERNEL-PACKED-BCD-174::U174-02: 487–505
  CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01: 506–524
  CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02: 525–543
  CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01: 544–562
  CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02: 563–581
  CORE-KERNEL-INTEGER-ROUNDING-177::U177-01: 582–600
  CORE-KERNEL-INTEGER-ROUNDING-177::U177-02: 601–619
  MyOS2:178:U178-01: 621–647
  MyOS2:178:U178-02: 648–675
  MyOS2:178:U178-03: 676–702
  MyOS2:178:U178-04: 703–731
  MyOS2:179:U179-01: 733–773
  MyOS2:179:U179-02: 774–814
open_questions:
- MyOS2:180:U180-01，实际工具链、活动头与 ABI 待证。
- MyOS2:180:U180-02，题外实参、真实 ELF 对象和实际解析、装载、重定位待证。
- 十四条既有技术待证按各自固定原条目的前提与重开条件延续。
---

## 第 180 批独立技术裁定

**正式裁定 `PASS_PENDING_LOCAL`，有界技术裁定 `PASS_BOUNDED_SOURCE_MODEL`。** 五个符号属性字节和五个重定位信息值的字段、类型及定宽回拼均符合第 250 号合同。R179-01、R179-02 分别判闭，本批无新增文档退回，D00 为空。完整本地 P9 和项目运行均为 `NOT_RUN`。[第 250 号合同](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md#L204) · [第 180 批六件清单](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md#L629)

### 两项补正的裁定

**R179-01　CLOSED。** 从 180 主件自身的来源头取回 179 旧主件 `0e289d4a7ebd`、第 249 号合同 `10e014e37363`、179 主审 `5b9b564cd19d` 及 178 的两份依据。旧主件 L226 使用了三项技术边界。第 249 号合同 L180 要求逐件给出条目标识，179 主审 L193 指定补正对象。180 主件 L305–307 的三行均能独立解回同一固定 178 待证件 `c55110b0bba0`。178 主审 `8653f1ffce60` L367 也分别确认三种含义。[180 主件勘误](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields.md#L299) · [179 主件原行](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md#L226) · [249 合同](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md#L180) · [179 原裁定](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md#L193)

| 原全限定 ID | 178 原件行 | 核回的内容 | 原技术状态 |
| --- | --- | --- | --- |
| `MyOS2:178:U178-01` | 472–506 | 活动头、工具链、语言模式与 ABI | needs_evidence |
| `MyOS2:178:U178-02` | 507–540 | 超出目标有符号类型可表示范围的转换，以及实现的处理 | needs_evidence |
| `MyOS2:178:U178-03` | 541–569 | 负有符号数右移的实现语义 | needs_evidence |

三条原件的重开条件各自保留。此次判闭的是 179 主件的标识与来源缺项。[178 待证原件](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L472) · [178 主审交叉定位](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md#L367)

**R179-02　CLOSED。** 从 180 证据件自己的 `inputs_read` 和对象表取回 179 旧证据 `df6706d4fc55`、事实图 `1a1c36f5da48` L1473–1833 和 DOT `ed8070fd4438` L217–278，三件同属 `exec@6ffe327fdab7`。旧证据 L637 确有这两份输入。独立解析两种原图，各有 25 个唯一节点、33 条唯一边。按 ID 比较节点标签及种类，又比较边的两端、种类、条件、完整值式和证据 ID。重复、单侧项目及字段差异各为零。以下四条从原图重取，与 180 证据件各自呈示的双侧记录一致。[180 证据件来源](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/evidence.md#L22) · [四条勘误样本](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/evidence.md#L374) · [179 旧证据取数](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md#L635) · [179 原裁定](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md#L195)

| 旧边及取得的关系 | 旧事实图行 | 旧 DOT 行 | 旧证据指针 | 锚 |
| --- | ---: | ---: | ---: | --- |
| `B03.null_to_uuid_le`，B03 的十一个零实参从 NULL_UUID_LE 传到 UUID_LE | 1576–1583 | 248 | 670 | O04 |
| `B.uuid_le_to_guid_init`，B02/B03 的 a、b、c、d0…d7 原序传到 GUID_INIT | 1584–1591 | 249 | 695 | E03 |
| `C01.low.comparison`，低半段 `11d2f81fc12a7328` 等于固定 LOW | 1742–1750 | 267 | 720 | E04、O07 |
| `C02.high.comparison`，高半段 `c79926b7b668c087` 与 `3bc93ec9a0004bba` 不等 | 1817–1825 | 276 | 747 | E04、O07 |

上述来源补正归第 180 批。179 原独审的 `RETURN_DOCUMENTATION` 仍是该批当时的裁定。[179 固定事实图](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/facts-and-boundaries.yaml#L1473) · [179 固定 DOT](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout-paths.dot#L217) · [179 已采纳主审](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md#L187)

### 固定源码与十例复算

采用合同的 8 位无符号字节、32 位 `int` 与 `unsigned int`、64 位有符号和无符号 `long long`，实参为稳定的单变量。H 的 `Elf64_Sym.st_info` 声明为 `unchar`，K 在非汇编条件内给出 `unsigned char`。绑定宏的操作数经整数提升成为 `int`，右移 4 位后结果仍为 `int`。类型宏先显式转换为 `unsigned int`，无后缀掩码 `0xf` 原为 `int`，通常算术转换后的结果为 `unsigned int`。H L192–200 的 ELF32 符号结构逐行带注释。[H 符号结构](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/elf.h#L192) · [K 候选类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L101) · [H 数值名及宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/elf.h#L119)

第一路用各固定源宏的真实移位或掩码，第二路分别把十六进制原拼写的高、低字符转数。两路的五对差均为 `(0,0)`。按 `16 × 绑定号 + 符号类型号` 得到末栏的定宽回拼。B01–B03 另从四条包装定义分别追到通用绑定或类型宏，两种包装和通用入口的数值、结果类型逐行一致。[合同的五个字节](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md#L216) · [B 的三路结果及四条转交](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields.md#L282)

| 例／模型键 | 原字节 | 两路的绑定号／符号类型号 | 绑定名／符号类型名 | 回拼 |
| --- | --- | --- | --- | --- |
| A01／`00000000` | `00` | 0／0 | STB_LOCAL／STT_NOTYPE | `00` |
| A02／`00000001` | `12` | 1／2 | STB_GLOBAL／STT_FUNC | `12` |
| B01／`00000002` | `21` | 2／1 | STB_WEAK／STT_OBJECT | `21` |
| B02／`00000007` | `26` | 2／6 | STB_WEAK／STT_TLS | `26` |
| B03／`80000001` | `f5` | 15／5 | 15 与三个具名绑定号 0、1、2 均不等／STT_COMMON | `f5` |

`Elf64_Rel.r_info` 与 `Elf64_Rela.r_info` 均为 `Elf64_Xword`。H L22 及 T L29–35 给出的候选无符号类型为 `unsigned long long`。右移 32 位得到符号索引。低位宏的无后缀十六进制掩码 `0xffffffff` 在此模型中首先适合 `unsigned int`，按位与之前转为 `unsigned long long`。两个结果表达式均为后者，每个字段各有 32 个取值位。H L160–161 的 ELF32 重定位宏为行注释。两种 ELF64 记录都有 `r_offset`，Rela 另有有符号的 `r_addend`。两个宏的值输入均为 `r_info`。[H 重定位宏和成员](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/elf.h#L159) · [H 别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/elf.h#L15) · [T 候选整数](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L26)

从原 16 个十六进制字符独立切取两个八字符组，五行结果与源式各自相同。按 `索引 × 2³² + 重定位类型号` 回拼，保留全部前导零。每行把高半部与五键逐个作数值比较，共 25 次。C01 的重定位类型号 2 取自低 32 位。匹配到 A02 后得到的符号类型号 2 取自 `12` 的低四位，名称为 STT_FUNC。[五个信息值与载体](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md#L224) · [逐行来源与结果](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields.md#L274)

| 例／载体／加数 | 原值与两路回拼 | 两路的索引／重定位类型号 | 高半部命中 |
| --- | --- | --- | --- |
| C01／Rel | `0000000100000002` | `00000001`／`00000002` | A02 |
| C02／Rela／−3 | `0000000100000002` | `00000001`／`00000002` | A02 |
| C03／Rela／9 | `8000000180000000` | `80000001`／`80000000` | B03 |
| C04／Rel | `00000007ffffffff` | `00000007`／`ffffffff` | B02 |
| C05／Rela／0 | `0000000300000001` | `00000003`／`00000001` | 五键均不等 |

### 八个引文与本批图

从固定 H 对象 `eff5e1ff56b8` 按唯一宏名提取完整定义，再与正式标签后代码围栏的原字节比对。以下八处均为含末尾 LF 的单行，合计 329 字节、8 LF、18 TAB，按表序连拼的 SHA-256 短 12 为 `6545dc229b0d`。作者与本席对六件的 P6 均为 `8/8/0`，本审阅原件新增正式标签为 `0/0/0`。[八个正式原窗](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/evidence.md#L264) · [固定宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/elf.h#L132)

| 宏 | H 行／证据标签行 | 字节／TAB | SHA-256 短 12 | 该行支持的结论 |
| --- | --- | ---: | --- | --- |
| ELF_ST_BIND | 132／270 | 36／3 | `88d7c5fbadd9` | 右移 4 位 |
| ELF_ST_TYPE | 133／279 | 51／3 | `56f502f99cf7` | 转为 unsigned int 后取低四位 |
| ELF32_ST_BIND | 134／288 | 41／2 | `754d41052fa4` | 原变量转交 ELF_ST_BIND |
| ELF32_ST_TYPE | 135／297 | 41／2 | `c1d1aed2be72` | 原变量转交 ELF_ST_TYPE |
| ELF64_ST_BIND | 136／306 | 41／2 | `d69f9e384d58` | 原变量转交 ELF_ST_BIND |
| ELF64_ST_TYPE | 137／315 | 41／2 | `8c82ac76b863` | 原变量转交 ELF_ST_TYPE |
| ELF64_R_SYM | 163／324 | 36／2 | `dbfc69dcb97b` | 右移 32 位 |
| ELF64_R_TYPE | 164／333 | 42／2 | `c550fccfeb8e` | 以 0xffffffff 保留低半部 |

七个普通定位分别核回 H/K/T 的守卫、别名、具名值、成员及注释，G01、G02 回到合同中的取值与前提。180 证据件自己的对象表同时给出两份旧图和两份新图。新事实图 `438d776d3f65` L556–833 与新 DOT `9d6763e4ffed` L191–234 各自解析为 17 个唯一节点、23 条唯一边。按 ID 核两个节点属性、六个边属性，重复、缺项和字段差量均为零。转交边可回到 H L134–137，成员值来源可回到各自结构及题设，查键边只表示给定整数的相等比较。[普通定位](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/evidence.md#L340) · [180 事实图](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/facts-and-boundaries.yaml#L556) · [180 DOT](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/kernel-elf-info-fields-paths.dot#L191)

| 新边 | 事实图行／DOT 行 | 核回的端点、条件、值及依据 |
| --- | --- | --- |
| `B.ELF32_ST_BIND.forward` | 640–647／214 | B01–B03 从 H.ELF32_ST_BIND 转至 H.ELF_ST_BIND，保留 x，E03 |
| `C.rela.info_source` | 733–743／224 | Rela.r_info 送到 C.r_info，C02、C03、C05 的值依次为 `0000000100000002`、`8000000180000000`、`0000000300000001`，O01/O05/O07/G02 |
| `C05.key_compare` | 824–833／233 | C.symbol_index 送到 C.no_match，`00000003` 对五键均不等，E07/G01/G02 |

### 六件、基线与待证

逐件检查公约十一项来源字段、本人派单、仓内路径、对象号、物理行界与本件使用的来源。清单另把五件候选按短 Blob 固定，外部冻结回执覆盖全部六件。固定提交所取文件与发表时活动分支 Contents、API Blob 逐件字节相等。六件合计 104,242 字节。[六件职责与冻结范围](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md#L633)

| 文件 | Git Blob 短 12 | 字节／LF | 仓内路径／对象记录数 | P1 命中／正式标签 |
| --- | --- | ---: | ---: | ---: |
| `MANIFEST.md` | `50296a6fa66c` | 23,835／664 | 26／31 | 0／0 |
| `kernel-elf-info-fields.md` | `17cad7634ef1` | 13,572／315 | 9／9 | 0／0 |
| `facts-and-boundaries.yaml` | `438d776d3f65` | 20,853／833 | 4／4 | 0／0 |
| `kernel-elf-info-fields-paths.dot` | `9d6763e4ffed` | 10,556／234 | 4／4 | 0／0 |
| `deferred-findings.yaml` | `441fb44a45b7` | 16,136／568 | 11／11 | 0／0 |
| `evidence.md` | `c2b89db92d31` | 19,290／654 | 11／11 | 0／8 |

P9 的第 1–5、13 项依最终六件核了禁用长十六进制串、逐字引文、来源路径、行界、计数及强制锚。第 6 项的外部标签与内部检索句柄均为零。第 8 项启动句命中当前 master 公约 L6。第 11 项的运行完成字样为零。第 9、10、12 项的对象分别是代码、补丁及降级交付，本批交付形式为六份静态分析材料。[作者清单自检](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md#L656) · [启动句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

第 7 项的历史对照与实时身份分别核验。历史 time `a039d9803ade` 与历史 master `e8e60cd19540` 的两处原行均为本侧命中 1、对侧命中 0。现行 master `265f8a5a04cd` 父序为旧 master、固定 time，树 `6573fbc8756d` 下 `agent-workspace/` 的 149 个非树条目来自第一父，其余 1,107 项与第二父的路径、类型、模式和对象号均相同。两处现行文件与 time 同 Blob，实时文本排他条件失效。[两组分支依据](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md#L290) · [作者记录的当前基线](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/MANIFEST.md#L656)

| 金丝雀文件 | 固定 time 的行／Blob／原行摘要 | 历史 master 的行／Blob／原行摘要 | 实时 master 的行／Blob |
| --- | --- | --- | --- |
| `mykernel/scripts/options_flags.cmake` | 41／`6019436417ad`／`cbbe2a0a6613` | 40／`69f129d529fe`／`c507a180ec1d` | 41／`6019436417ad` |
| `mykernel/debug/panic.c` | 79／`2e9d5b195559`／`fbc05cdd7f27` | 79／`a66882bf491d`／`274d8814828a` | 79／`2e9d5b195559` |

作者首次 G00、临发表及两次发表后回读的原始引用均指向 commit 对象。下表为各时点实际完整引用，提交号以短 12 显示。执行提交唯一父为 `6ffe327fdab7`，旧树 2,404 项逐项保留，新增六件后共 2,410 项。原 PR16 为 Open/Ready，顶评 17、review 1、行评 0。原 PR17 为 Open/Draft，顶评由 361 至 362，review 30、行评 0。各类分页均核至空页，两 PR 正文及原条目身份、时间和正文相合。唯一新增顶评为作者回执 #7644705342。X14 的执行 G04 在上海时间 12:47:44 完成，作者本人于 12:49:17 回读并停笔。[原执行父的 179 清单](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/MANIFEST.md#L1) · [180 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7644705342)

| 完整引用 | G00／临发表 | X14 G04／作者 G04 |
| --- | --- | --- |
| `refs/heads/agent/MYOS2-LEAD-002` | `ee2b7f4f92fc` | `ee2b7f4f92fc` |
| `refs/heads/claude/dazzling-cori-q0dnyt` | `6ffe327fdab7` | `341c0ed276d6` |
| `refs/heads/time` | `a039d9803ade` | `a039d9803ade` |
| `refs/heads/master` | `265f8a5a04cd` | `265f8a5a04cd` |

180 待证件 L189–279 的六条历史文档判闭可逐项回到原审阅人、原批次及裁定行。L280–503 的十四个历史技术待证逐项解回 179 原件，原 ID、种类、状态、前提、已知、未知、影响、静态与运行的阻塞界限、重开条件均可取回。原件的逐项位置列在本件来源头。新增 `MyOS2:180:U180-01` 限实际工具链、活动头及 ABI，需对应授权、目标、定义、配置和诊断或产物。新增 `MyOS2:180:U180-02` 限题外输入及实际 ELF 处理，需对应授权和实际对象、调用或处理记录。两项均为 `needs_evidence`，可继续使用这十行题给值的静态结论。预处理、编译、链接、真实 ELF 读写或装载、Graphviz、虚拟机、实机及项目运行均为 `NOT_RUN`。[180 待证件](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml#L189) · [179 各历史原条目](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml#L340) · [180 两项新增待证](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml#L506)

具名独审 `MYOS2-LEAD-002-CODEX-REVIEW-180`，后台实例 `01a26895-d3ba-70b3-8c8a-dfe7bcdcd757`，派单可见客户端 `gpt-6.2-astra / max`，实际后台型号及推理档位的独立证明为 `UNATTESTED`。作者 EXEC-40 与 250 号合同设计者 DESIGN-180 分属另外两个实例。本席在作者本人停笔后受派，按固定清单读取 16 项项目规范至工作令第 31 条 L610、MA 共用 1.1-r10.359 全文 15 条，以及 Mne 的局部接收与命名依据。模型同厂。个人读账及逐字节自检保存在本机。主线采纳与发表由 X14 经办。[工作令第 31 条](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600)

署名　MYOS2-LEAD-002-CODEX-REVIEW-180　·　2026-12-12　上海时间
