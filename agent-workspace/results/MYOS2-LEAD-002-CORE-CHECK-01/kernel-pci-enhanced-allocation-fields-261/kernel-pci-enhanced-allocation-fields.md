---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261
batch: 261
phase: 2
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
status: final
evidence_class: 固定源码及发布原字节、给定普通值与据此求得的独立计算
open_questions:
- 活动构建、同一功能的 EA 实读与实际资源采用待证。
authored_by: MYOS2-LEAD-002-CODEX-EXEC-121
author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
client_reasoning_effort: max
backend_attestation: UNATTESTED
author_subscription: existing_only
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
record_type: ea_first_entry_technical_explanation
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/331-kernel-pci-enhanced-allocation-fields-contract.md
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/pci_regs.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
source_uses:
  fixture:
    path: agent-workspace/lead/MYOS2-LEAD-002/331-kernel-pci-enhanced-allocation-fields-contract.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit: 1847ed96246d
    blob: 0e7aedd3c43f
    lines:
    - 205
    - 226
    bytes:
    - 18758
    - 20416
    five:
    - 1658
    - 22
    - 0
    - 0
    - 000cc1ff51bc
    use: 每案八个给值及原位置
  projection_contract:
    path: agent-workspace/lead/MYOS2-LEAD-002/331-kernel-pci-enhanced-allocation-fields-contract.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit: 1847ed96246d
    blob: 0e7aedd3c43f
    lines:
    - 234
    - 245
    bytes:
    - 21535
    - 23841
    five:
    - 2306
    - 12
    - 0
    - 0
    - c3e44730290a
    use: 格的单位、顺序、谓词、动作和有类型输出
  source_only:
    P:
      path: mykernel/drivers/pci/probe.c
      blob: e808a2e9aa98
      five: &id017
      - 8664
      - 301
      - 0
      - 389
      - 95278ad0ab1f
      ref: refs/remotes/origin/time
      commit: a039d9803ade
      windows:
        O03:
          use: 设备设置入口、实参和读取处
          lines: &id018
          - 111
          - 120
          bytes: &id019
          - 3005
          - 3186
          five: &id020
          - 181
          - 10
          - 0
          - 7
          - 111e844d92d0
        Q02:
          use: pci_hdr_type · 有型局部字节、读与返回
          lines:
          - 95
          - 97
          bytes:
          - 2490
          - 2578
          five:
          - 88
          - 3
          - 0
          - 3
          - ed6f3da387a2
          symbol: pci_hdr_type
        Q03:
          use: pci_setup_device · 两个不同的保存目的
          lines:
          - 125
          - 126
          bytes:
          - 3299
          - 3376
          five:
          - 77
          - 2
          - 0
          - 2
          - 305e06f0ea9e
          symbol: pci_setup_device
    V:
      path: mykernel/include/linux/device/pci.h
      blob: ea7f708f9879
      five: &id021
      - 105777
      - 2815
      - 0
      - 5672
      - 775cc51862f7
      ref: refs/remotes/origin/time
      commit: a039d9803ade
      windows:
        O04:
          use: 保存头类型的 u8
          lines: &id022
          - 516
          - 516
          bytes: &id023
          - 14567
          - 14635
          five: &id024
          - 68
          - 1
          - 0
          - 9
          - c134aaf00a6f
        O05:
          use: 多功能成员位
          lines:
          - 599
          - 599
          bytes:
          - 18519
          - 18580
          five:
          - 61
          - 1
          - 0
          - 5
          - 96667057eacf
    K:
      path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
      blob: 101d49bbd30f
      five:
      - 906
      - 41
      - 0
      - 79
      - e169e4f1c4f8
      ref: refs/remotes/origin/time
      commit: a039d9803ade
      windows:
        O08:
          use: 内核无符号 8/16/32 位声明链
          lines:
          - 14
          - 19
          bytes:
          - 287
          - 409
          five:
          - 122
          - 6
          - 0
          - 18
          - 559d731c8a3d
    U:
      path: mykernel/include/uapi/asm-generic/int-ll64.h
      blob: 14802a5ae5f4
      five:
      - 874
      - 38
      - 0
      - 53
      - 99eec9bd74a3
      ref: refs/remotes/origin/time
      commit: a039d9803ade
      windows:
        O09:
          use: UAPI 的 8/16/32 位声明链
          lines:
          - 20
          - 27
          bytes:
          - 442
          - 624
          five:
          - 182
          - 8
          - 0
          - 20
          - 54017a85a9cc
    R:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      blob: c94ea649681d
      five: &id001
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      ref: refs/remotes/origin/time
      commit: a039d9803ade
      windows:
        O10:
          use: hdr 偏移、掩码及 0/1/2 三种布局
          lines:
          - 78
          - 82
          bytes:
          - 3412
          - 3604
          five:
          - 192
          - 5
          - 0
          - 26
          - d4cd76db950d
        O11:
          use: 数量字段 +2、掩码和普通/桥首项 +4/+8
          lines:
          - 369
          - 372
          bytes:
          - 17565
          - 17810
          five:
          - 245
          - 4
          - 0
          - 13
          - d97f22c85ea2
        O12:
          use: ES 与 BEI 掩码；两个原位段独立
          lines:
          - 373
          - 374
          bytes:
          - 17810
          - 17923
          five:
          - 113
          - 2
          - 0
          - 6
          - 5bff13ff62f3
        O13:
          use: 桥固定两总线号、低字节与第二字节及移位
          lines:
          - 376
          - 379
          bytes:
          - 17924
          - 18091
          five:
          - 167
          - 4
          - 0
          - 7
          - 7ce57475b494
        O14:
          use: BEI 0–15 的每段标签和 VF 编码映射
          lines:
          - 381
          - 390
          bytes:
          - 18092
          - 18540
          five:
          - 448
          - 10
          - 0
          - 30
          - dea02238f573
        O15:
          use: 主及次属性的不同位段
          lines:
          - 391
          - 392
          bytes:
          - 18540
          - 18656
          five:
          - 116
          - 2
          - 0
          - 8
          - e9abccef202c
        O16:
          use: 属性 0–7、8–252、253–255 的各自分类
          lines:
          - 393
          - 404
          bytes:
          - 18656
          - 19375
          five:
          - 719
          - 12
          - 0
          - 45
          - b85c5afeb03a
        O17:
          use: 可写 / HwInit 与 Enable 的两独立布尔来源
          lines:
          - 405
          - 406
          bytes:
          - 19375
          - 19511
          five:
          - 136
          - 2
          - 0
          - 7
          - 3573266557ad
        O18:
          use: Base / MaxOffset 两独立位置、位 0、64 位旗和数值掩码
          lines: &id002
          - 407
          - 411
          bytes: &id003
          - 19511
          - 19777
          five: &id004
          - 266
          - 5
          - 0
          - 17
          - 659126b35d1d
        Q01:
          use: PCI_HEADER_TYPE_MASK · 头型掩码
          lines:
          - 79
          - 79
          bytes:
          - 3458
          - 3495
          five:
          - 37
          - 1
          - 0
          - 5
          - 86d10b4749c3
          symbol: PCI_HEADER_TYPE_MASK
        Q04:
          use: PCI_CAP_LIST_ID · ID 相对偏移
          lines:
          - 209
          - 209
          bytes:
          - 9420
          - 9468
          five:
          - 48
          - 1
          - 0
          - 4
          - 9912d3d9e0af
          symbol: PCI_CAP_LIST_ID
        Q05:
          use: PCI_CAP_ID_EA · 标准 EA 身份
          lines: &id005
          - 229
          - 229
          bytes: &id006
          - 10557
          - 10617
          five: &id007
          - 60
          - 1
          - 0
          - 4
          - a30b105cef64
          symbol: PCI_CAP_ID_EA
        Q06:
          use: PCI_EA_NUM_ENT_MASK · 项数掩码
          lines:
          - 370
          - 370
          bytes:
          - 17627
          - 17685
          five:
          - 58
          - 1
          - 0
          - 3
          - 6a4f0ae8b2be
          symbol: PCI_EA_NUM_ENT_MASK
        Q07:
          use: PCI_EA_BEI · BEI 掩码
          lines:
          - 374
          - 374
          bytes:
          - 17859
          - 17923
          five:
          - 64
          - 1
          - 0
          - 3
          - 3dfec032f335
          symbol: PCI_EA_BEI
        Q08:
          use: PCI_EA_SUB_BUS_SHIFT · subordinate 移位
          lines:
          - 379
          - 379
          bytes:
          - 18059
          - 18091
          five:
          - 32
          - 1
          - 0
          - 2
          - a105aeac96b1
          symbol: PCI_EA_SUB_BUS_SHIFT
        Q09:
          use: PCI_EA_BEI_RESERVED · 编码 15 的解释
          lines:
          - 390
          - 390
          bytes:
          - 18473
          - 18540
          five:
          - 67
          - 1
          - 0
          - 4
          - 7f101d9171bb
          symbol: PCI_EA_BEI_RESERVED
        Q10:
          use: PCI_EA_PP · 主属性掩码
          lines:
          - 391
          - 391
          bytes:
          - 18540
          - 18597
          five:
          - 57
          - 1
          - 0
          - 4
          - 5b3641e020fe
          symbol: PCI_EA_PP
        Q11:
          use: PCI_EA_P_UNAVAILABLE · 属性编码 255
          lines: &id008
          - 404
          - 404
          bytes: &id009
          - 19313
          - 19375
          five: &id010
          - 62
          - 1
          - 0
          - 4
          - ebcade1c8dbd
          symbol: PCI_EA_P_UNAVAILABLE
        Q12:
          use: PCI_EA_ENABLE · 项启用位
          lines: &id011
          - 406
          - 406
          bytes: &id012
          - 19447
          - 19511
          five: &id013
          - 64
          - 1
          - 0
          - 4
          - a597665f75ea
          symbol: PCI_EA_ENABLE
        Q13:
          use: PCI_EA_FIELD_MASK · 两个低字的数值位
          lines: &id014
          - 411
          - 411
          bytes: &id015
          - 19710
          - 19777
          five: &id016
          - 67
          - 1
          - 0
          - 3
          - 8c7b7183f313
          symbol: PCI_EA_FIELD_MASK
additional_definitions:
  R:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    blob: c94ea649681d
    five: *id001
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      O01:
        use: 标准头出处与作者
        lines:
        - 3
        - 5
        bytes:
        - 66
        - 172
        five:
        - 106
        - 3
        - 0
        - 3
        - 10dac27f4700
      O02:
        use: 普通视图上限与固定标准头
        lines:
        - 24
        - 37
        bytes:
        - 635
        - 1120
        five:
        - 485
        - 14
        - 0
        - 25
        - b7a6f53672fa
      O18:
        use: Base / MaxOffset 两独立位置、位 0、64 位旗和数值掩码
        lines: *id002
        bytes: *id003
        five: *id004
      Q05:
        use: PCI_CAP_ID_EA · 标准 EA 身份
        lines: *id005
        bytes: *id006
        five: *id007
        symbol: PCI_CAP_ID_EA
      Q11:
        use: PCI_EA_P_UNAVAILABLE · 属性编码 255
        lines: *id008
        bytes: *id009
        five: *id010
        symbol: PCI_EA_P_UNAVAILABLE
      Q12:
        use: PCI_EA_ENABLE · 项启用位
        lines: *id011
        bytes: *id012
        five: *id013
        symbol: PCI_EA_ENABLE
      Q13:
        use: PCI_EA_FIELD_MASK · 两个低字的数值位
        lines: *id014
        bytes: *id015
        five: *id016
        symbol: PCI_EA_FIELD_MASK
  P:
    path: mykernel/drivers/pci/probe.c
    blob: e808a2e9aa98
    five: *id017
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      O03:
        use: 设备设置入口、实参和读取处
        lines: *id018
        bytes: *id019
        five: *id020
  V:
    path: mykernel/include/linux/device/pci.h
    blob: ea7f708f9879
    five: *id021
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      O04:
        use: 保存头类型的 u8
        lines: *id022
        bytes: *id023
        five: *id024
graph_versions:
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
    publication: 作者冻结原字，发表版本待主线 G04
    blob: 9f061edb1190
    whole_five:
    - 423014
    - 822
    - 0
    - 0
    - c147fe7c966f
    line_count: 822
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
    publication: 作者冻结原字，发表版本待主线 G04
    blob: 47709ba5c8e0
    whole_five:
    - 597212
    - 971
    - 0
    - 0
    - 4055e2856394
    line_count: 971
technical_gate:
  D:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
    publication: 作者冻结原字，发表版本待主线 G04
    blob: 6cf9cb1fdc73
    whole_five:
    - 4335644
    - 1301
    - 0
    - 0
    - 53221b5be0cb
    line_count: 1301
  key: /current_first_technical_gate
api_auxiliary:
  origin: OpenAI Responses API，gpt-6.2-sol / max，standard，HTTP 200 completed，工具零
  candidate_bytes: 19178
  candidate_sha256_short12: b3d0877bd08c
  actual_use: 交叉检查 22 案、公式、依赖访问、典型停止和低部边界。作者另从 331 原始给值复算并重开两图。
  used_ranges:
  - L13–26 双路公式
  - L33–80 逐案结果
  - L112–146 计数、选案和证据提醒
  - L209–214 边界
  checked_case_rows: 44
  excluded_claims: 候选没有重取成品、生效消费者或三版源。Q12 候选少一个 TAB，正式证从固定 R406 重取。
  Q12_api_five:
  - 63
  - 1
  - 0
  - 3
  - 6026b9cfae16
  Q12_source_five:
  - 64
  - 1
  - 0
  - 4
  - a597665f75ea
  input_tokens: 120719
  cached_input_tokens: 0
  cache_write_30m_input_tokens: 120716
  output_tokens: 27437
  reasoning_output_tokens: 19164
  estimated_usd: 0.576166
  actual_charge: UNKNOWN
  signing_role: 具名作者和总线实读权均无
stage_compare:
  stage: COMPARE
  signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
  author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
  turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
  client_model: gpt-6.2-sol
  client_reasoning_effort: max
  backend_attestation: UNATTESTED
  signed_at: '2027-01-01T01:34:24.683239+08:00'
  sample_return:
    ordinal: 406
    physical: 407
    utc: '2026-12-31T17:34:22.304Z'
    sha256_short12: 7ad55a39214e
  sample_sha256_short12: 9b9e99032a6a
  totals:
    A:
    - 264
    - 188
    - 76
    - 188
    B:
    - 264
    - 188
    - 76
    - 188
  used:
    A:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
      blob: 9f061edb1190
      five:
      - 423014
      - 822
      - 0
      - 0
      - c147fe7c966f
    B:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
      blob: 47709ba5c8e0
      five:
      - 597212
      - 971
      - 0
      - 0
      - 4055e2856394
  P13:
    native:
      ordinal: 407
      physical: 408
      utc: '2026-12-31T17:34:22.304Z'
      sha256_short12: 54e19288a50c
    order:
    - input_tokens
    - cached_input_tokens
    - cache_write_input_tokens
    - output_tokens
    - reasoning_output_tokens
    - total_tokens
    last:
    - 420070
    - 419832
    - 0
    - 414
    - 26
    - 420484
    total:
    - 16748896
    - 16327257
    - 0
    - 27338
    - 3986
    - 16776234
    peak_native:
      ordinal: 407
      physical: 408
      utc: '2026-12-31T17:34:22.304Z'
      sha256_short12: 54e19288a50c
    peak_last:
    - 420070
    - 419832
    - 0
    - 414
    - 26
    - 420484
    peak_total:
    - 16748896
    - 16327257
    - 0
    - 27338
    - 3986
    - 16776234
    context_window: 475000
  normalized_signature_short12: d82776e74371
  signature_file_short12: e480b7aff2ed
---

# PCI Enhanced Allocation 首项静态字段

在 22 个题给只读配置视图中，标准 EA ID 为 0x14。布局 0 的首项在 b+4，布局 1 的首项在 b+8，桥的 b+4 另作普通 u32 总线号槽。16 案选有首项位置，15 案取得项头，13 案取得完整低字投影。两图各 264 格，188 有值，76 空，188 产值事件。每个有型格记一个模型事件。

## 类型、位置及两路算法

R225–233 是传统能力 ID。R703–706 是另一命名空间。P95–97 取得头类型字节，V2802–2803 的底层宽度参数为 1。P125–126 拆取头布局与多功能旗，P125 用字面 0x7f，V516 的头成员是 u8，V599 的多功能保存目标是 unsigned int :1。按题设 32 位 int，u8 移位/掩码前提升为 int，双感叹号给 int 的 0/1。高位常数 0x80000000 和全低位遮罩 0xfffffffc 的模型类型为 unsigned int。

给值 b 是配置字节坐标。hdr、ID、N 的槽宽各为一个 u8，F、H、L、O 各为四字节的 u32。B 对四个输入字节用精确权重 1、256、65536、16777216，分别按槽位置计算。F 及其宽度取自 331，R376–379 只给两项总线号的遮罩和位移。H/L/O 的模型位置分别为 e、e+4、e+8，必须先有 e。

| 格 | 依赖、短路顺序 | A 字算式 | B 字节算式 | 引文槽 |
| --- | --- | --- | --- | --- |
| E01 | hdr present | u8(hdr & 0x7f); bool(hdr & 0x80) | hdr mod 128; floor(hdr / 128) | Q01/Q02/Q03/O03/O04/O05/O10 |
| E02 | ID present | copy u8 at b+0 | single byte at b+0 | Q04/Q05 |
| E03 | E02 ea_id → N present | E02 == 0x14; N & 0x3f | E02 == 20; N mod 64 | Q05/Q06/O11 |
| E04 | E01 bridge_layout → E02 ea_id → F present | layout == 1; E02 == 0x14; F & 0xff; (F & 0xff00) >> 8 | bridge role then EA identity; little-endian bytes at b+4 and b+5 | Q05/Q08/O13 |
| E05 | E01 supported_layout → E03 positive_count → b present | layout in {0,1}; quantity > 0; add 4 or 8 to b | normal or bridge role then positive count; b + 4*(1+layout) | Q01/Q06/O10/O11 |
| E06 | E05 present → H present | e from E05; copy u32 at e | sum(byte[i] * 256**i) at e; preserve the individual bytes | Q06/Q07/O11/O12 |
| E07 | E06 present | H & 7; (H & 0xf0) >> 4 | h0 mod 8; floor(h0/16) | Q07/Q09/O12/O14 |
| E08 | E06 present | (H & 0xff00) >> 8; (H & 0xff0000) >> 16 | h1 and h2 with their own labels | Q10/Q11/O15/O16 |
| E09 | E06 present | bool(H & 0x40000000); bool(H & 0x80000000) | floor(h3/64) mod 2; floor(h3/128) | Q12/O17 |
| E10 | E06 present → L present | u32(L & 0xfffffffc); bool(L & 2) | sum(base[i]*256**i), clear low two bits by floor/4; floor(b0/2) mod 2 | Q13/O18 |
| E11 | E06 present → O present | u32(O & 0xfffffffc); bool(O & 2) | sum(max[i]*256**i), clear low two bits by floor/4; floor(m0/2) mod 2 | Q13/O18 |
| E12 | E10 present → E11 present | collect two lows followed by their own two flags | take low and width for each independently, retaining the ordered quartet | Q13/O18 |

布局、ID、项目计数、总线号、ES、BEI、PP 与 SP 取 u8。e、原 F/H 以及遮位的 Base、MaxOffset 低部取 u32。多功能、Writable、Enable 与每个低部各自的宽度旗取 bool。BEI 的 0–5 依次为 BAR0–5，6 桥后，7 ENI，8 ROM，9–14 VF BAR0–5，15 保留并在解释时按 ENI；保留原码。PP/SP 的 00/01/02 为普通非预取内存、预取内存、I/O，03/04 为 VF 预取/非预取内存，05/06/07 为桥非预取内存、预取内存、I/O，08–FC 保留，FD 保留内存，FE 保留 I/O，FF 项不可用。各码仍保留独立字段值。

## 22 案独立复算

原字和坐标用十六进制。给值 — 为原材料缺，∅ 表示本格没有模型输出。旗 0/1 表假/真。末列格/有/空/事件。

| 案及 331 原行 | b/hdr/ID/N | 布局/多功能及角色 | ID | n | F → secondary/subordinate | e | 格/有/空/事件 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C01 L205 | 40/00/14/01 | 0/0 normal | 14 | 1 | ∅ | 44 | 12/11/1/11 |
| C02 L206 | 58/81/14/83 | 1/1 bridge | 14 | 3 | ABCD3412 → 12/34 | 60 | 12/12/0/12 |
| C03 L207 | 78/80/14/3F | 0/1 normal | 14 | 63 | ∅ | 7C | 12/11/1/11 |
| C04 L208 | B0/01/14/C1 | 1/0 bridge | 14 | 1 | 10204504 → 04/45 | B8 | 12/12/0/12 |
| C05 L209 | 40/00/14/01 | 0/0 normal | 14 | 1 | ∅ | 44 | 12/11/1/11 |
| C06 L210 | 58/81/14/83 | 1/1 bridge | 14 | 3 | 10204706 → 06/47 | 60 | 12/12/0/12 |
| C07 L211 | 78/80/14/3F | 0/1 normal | 14 | 63 | ∅ | 7C | 12/11/1/11 |
| C08 L212 | B0/01/14/C1 | 1/0 bridge | 14 | 1 | 10204908 → 08/49 | B8 | 12/12/0/12 |
| C09 L213 | 40/00/14/01 | 0/0 normal | 14 | 1 | ∅ | 44 | 12/11/1/11 |
| C10 L214 | 58/81/14/83 | 1/1 bridge | 14 | 3 | 10204B0A → 0A/4B | 60 | 12/12/0/12 |
| C11 L215 | 78/80/14/3F | 0/1 normal | 14 | 63 | ∅ | 7C | 12/11/1/11 |
| C12 L216 | B0/01/14/C1 | 1/0 bridge | 14 | 1 | 10204D0C → 0C/4D | B8 | 12/12/0/12 |
| C13 L217 | 40/01/14/01 | 1/0 bridge | 14 | 1 | ∅ | 48 | 12/11/1/11 |
| C14 L218 | 58/81/14/83 | 1/1 bridge | 14 | 3 | 10204F0E → 0E/4F | 60 | 12/5/7/5 |
| C15 L219 | 78/80/14/3F | 0/1 normal | 14 | 63 | ∅ | 7C | 12/9/3/9 |
| C16 L220 | B0/01/14/C1 | 1/0 bridge | 14 | 1 | 10205110 → 10/51 | B8 | 12/10/2/10 |
| C17 L221 | 40/81/14/C0 | 1/1 bridge | 14 | 0 | 10205211 → 11/52 | ∅ | 12/4/8/4 |
| C18 L222 | 58/81/10/83 | 1/1 bridge | 10 | ∅ | ∅ | ∅ | 12/2/10/2 |
| C19 L223 | 78/—/14/3F | ∅ | 14 | 63 | ∅ | ∅ | 12/2/10/2 |
| C20 L224 | B0/02/14/C1 | 2/0 cardbus | 14 | 1 | ∅ | ∅ | 12/3/9/3 |
| C21 L225 | 40/00/—/01 | 0/0 normal | ∅ | ∅ | ∅ | ∅ | 12/1/11/1 |
| C22 L226 | 58/01/14/— | 1/0 bridge | 14 | ∅ | 10205716 → 16/57 | ∅ | 12/3/9/3 |

| 案 | 原 F/H/L/O | H | ES / BEI 解释 | PP/SP 解释 | Writable/Enable | Base 低部/宽度 | MaxOffset 低部/宽度 | E12 顺序对 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | —/C0FF0002/00000000/00000000 | C0FF0002 | 2 / 0 BAR0 | 00/FF mem_nonprefetch/unavailable | 1/1 | 00000000/0 | 00000000/0 | 00000000/00000000/0/0 |
| C02 | ABCD3412/80FE0153/12345002/00001FFC | 80FE0153 | 3 / 5 BAR5 | 01/FE mem_prefetch/reserved_io | 0/1 | 12345000/1 | 00001FFC/0 | 12345000/00001FFC/1/0 |
| C03 | —/40FD0264/00030003/000000C0 | 40FD0264 | 4 / 6 bridge_resource | 02/FD io/reserved_memory | 1/0 | 00030000/1 | 000000C0/0 | 00030000/000000C0/1/0 |
| C04 | 10204504/80FC037F/00040000/00000103 | 80FC037F | 7 / 7 ENI | 03/FC vf_mem_prefetch/reserved | 0/1 | 00040000/0 | 00000100/1 | 00040000/00000100/0/1 |
| C05 | —/C0080482/00050001/00000142 | C0080482 | 2 / 8 expansion_ROM | 04/08 vf_mem_nonprefetch/reserved | 1/1 | 00050000/0 | 00000140/1 | 00050000/00000140/0/1 |
| C06 | 10204706/00070593/00060002/00000181 | 00070593 | 3 / 9 VF_BAR0 | 05/07 bridge_mem_nonprefetch/bridge_io | 0/0 | 00060000/1 | 00000180/0 | 00060000/00000180/1/0 |
| C07 | —/C00606E4/FFFFFFFE/FFFFFFF3 | C00606E4 | 4 / 14 VF_BAR5 | 06/06 bridge_mem_prefetch/bridge_mem_prefetch | 1/1 | FFFFFFFC/1 | FFFFFFF0/1 | FFFFFFFC/FFFFFFF0/1/1 |
| C08 | 10204908/800507FF/80000001/7FFFFFFE | 800507FF | 7 / 15 reserved_treat_as_ENI | 07/05 bridge_io/bridge_mem_nonprefetch | 0/1 | 80000000/0 | 7FFFFFFC/1 | 80000000/7FFFFFFC/0/1 |
| C09 | —/40040812/00090001/00000242 | 40040812 | 2 / 1 BAR1 | 08/04 reserved/vf_mem_nonprefetch | 1/0 | 00090000/0 | 00000240/1 | 00090000/00000240/0/1 |
| C10 | 10204B0A/8003FC23/000A0002/00000281 | 8003FC23 | 3 / 2 BAR2 | FC/03 reserved/vf_mem_prefetch | 0/1 | 000A0000/1 | 00000280/0 | 000A0000/00000280/1/0 |
| C11 | —/C002FD34/000B0003/000002C0 | C002FD34 | 4 / 3 BAR3 | FD/02 reserved_memory/io | 1/1 | 000B0000/1 | 000002C0/0 | 000B0000/000002C0/1/0 |
| C12 | 10204D0C/0001FE4F/000C0000/00000303 | 0001FE4F | 7 / 4 BAR4 | FE/01 reserved_io/mem_prefetch | 0/0 | 000C0000/0 | 00000300/1 | 000C0000/00000300/0/1 |
| C13 | —/C000FFA2/000D0001/00000342 | C000FFA2 | 2 / 10 VF_BAR1 | FF/00 unavailable/mem_nonprefetch | 1/1 | 000D0000/0 | 00000340/1 | 000D0000/00000340/0/1 |
| C14 | 10204F0E/—/000E0002/00000381 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ |
| C15 | —/40FE01C4/—/000003C0 | 40FE01C4 | 4 / 12 VF_BAR3 | 01/FE mem_prefetch/reserved_io | 1/0 | ∅ | 000003C0/0 | ∅ |
| C16 | 10205110/80FD02DF/00100000/— | 80FD02DF | 7 / 13 VF_BAR4 | 02/FD io/reserved_memory | 0/1 | 00100000/0 | ∅ | ∅ |
| C17 | 10205211/C0FC03F2/00110001/00000442 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ |
| C18 | 10205312/00080463/00120002/00000481 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ |
| C19 | —/C0070504/00130003/000004C0 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ |
| C20 | —/8006067F/00140000/00000503 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ |
| C21 | —/40050782/00150001/00000542 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ |
| C22 | 10205716/80040893/00160002/00000581 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ |

## 图的全量值、访问与首个停止

| 边 | 格/有/空/事件 | 候选/访/得/未访 | 原输入缺 / 谓词假 / 上游空 | 各空格的首停 |
| --- | --- | --- | --- | --- |
| E01 | 22/21/1/21 | 22/22/21/0 | 1/0/0 | C19:hdr/missing |
| E02 | 22/21/1/21 | 22/22/21/0 | 1/0/0 | C21:ID/missing |
| E03 | 22/19/3/19 | 44/42/40/2 | 1/1/1 | C18:E02/guard_false, C21:E02/missing, C22:N/missing |
| E04 | 22/10/12/10 | 66/45/43/21 | 1/10/1 | C01:E01/guard_false, C03:E01/guard_false, C05:E01/guard_false, C07:E01/guard_false, C09:E01/guard_false, C11:E01/guard_false, C13:F/missing, C15:E01/guard_false, C18:E02/guard_false, C19:E01/missing, C20:E01/guard_false, C21:E01/guard_false |
| E05 | 22/16/6/16 | 66/58/54/8 | 0/2/4 | C17:E03/guard_false, C18:E03/missing, C19:E01/missing, C20:E01/guard_false, C21:E03/missing, C22:E03/missing |
| E06 | 22/15/7/15 | 44/38/31/6 | 1/0/6 | C14:H/missing, C17:E05/missing, C18:E05/missing, C19:E05/missing, C20:E05/missing, C21:E05/missing, C22:E05/missing |
| E07 | 22/15/7/15 | 22/22/15/0 | 0/0/7 | C14:E06/missing, C17:E06/missing, C18:E06/missing, C19:E06/missing, C20:E06/missing, C21:E06/missing, C22:E06/missing |
| E08 | 22/15/7/15 | 22/22/15/0 | 0/0/7 | C14:E06/missing, C17:E06/missing, C18:E06/missing, C19:E06/missing, C20:E06/missing, C21:E06/missing, C22:E06/missing |
| E09 | 22/15/7/15 | 22/22/15/0 | 0/0/7 | C14:E06/missing, C17:E06/missing, C18:E06/missing, C19:E06/missing, C20:E06/missing, C21:E06/missing, C22:E06/missing |
| E10 | 22/14/8/14 | 44/37/29/7 | 1/0/7 | C14:E06/missing, C15:L/missing, C17:E06/missing, C18:E06/missing, C19:E06/missing, C20:E06/missing, C21:E06/missing, C22:E06/missing |
| E11 | 22/14/8/14 | 44/37/29/7 | 1/0/7 | C14:E06/missing, C16:O/missing, C17:E06/missing, C18:E06/missing, C19:E06/missing, C20:E06/missing, C21:E06/missing, C22:E06/missing |
| E12 | 22/13/9/13 | 44/36/27/8 | 0/0/9 | C14:E10/missing, C15:E10/missing, C16:E11/missing, C17:E10/missing, C18:E10/missing, C19:E10/missing, C20:E10/missing, C21:E10/missing, C22:E10/missing |

两侧各 462 候选、403 访、340 得、59 未访。其内原配置槽访/得 121/114，坐标 b 为 16/16，上游为 266/210。空格的首停按本格分类为原输入缺 7、已取值但谓词假 13、上游空 56。两侧合计 528/376/152/376。4 个指定案的每侧分别 C02 12/12/0/12、C07 12/11/1/11、C15 12/9/3/9、C18 12/2/10/2。双侧样本 96/68/28/68。首项位置分布局 0 七案与布局 1 九案，13 对低字旗 00/01/10/11 的频数为 1/6/5/1。

## 样本与交叉分路原位

- C02.E04 F 偏移 0x5C，ABCD3412 与低端 12 34 两字节各自给出 12/34。 A L567 /cells/C02.E04，B L721 (C02,E04)。两图原载荷与半开窗口见 E 同键。
- C02.E12 两低部与旗依次 12345000、00001FFC、真、假；两图分别遮两位、减低字节余数。 A L575 /cells/C02.E12，B L729 (C02,E12)。两图原载荷与半开窗口见 E 同键。
- C07.E07 E4 的低三位为 4，高半字节为 14，解释为 VF BAR5。 A L630 /cells/C07.E07，B L784 (C07,E07)。两图原载荷与半开窗口见 E 同键。
- C07.E12 巨大 u32 正常，低部 FFFFFFFC/FFFFFFF0，旗皆真。 A L635 /cells/C07.E12，B L789 (C07,E12)。两图原载荷与半开窗口见 E 同键。
- C15.E12 E10 因 L 缺而无值。E11 独立取得 000003C0 和假，E12 只访 E10。 A L731 /cells/C15.E12，B L885 (C15,E12)。两图原载荷与半开窗口见 E 同键。
- C18.E03 E02 保留 ID 0x10 的有型结果，守卫失败故未访 N。 A L758 /cells/C18.E03，B L912 (C18,E03)。两图原载荷与半开窗口见 E 同键。
- C18.E04 布局守卫通过，ID 守卫不符，未访 F。E05→E12 传播缺证。 A L759 /cells/C18.E04，B L913 (C18,E04)。两图原载荷与半开窗口见 E 同键。
- C13.E05 F 缺而 e=0x48。 A L700 /cells/C13.E05，B L854 (C13,E05)。两图原载荷与半开窗口见 E 同键。
- C17.E05 总线号已有，零计数使 e 空。 A L748 /cells/C17.E05，B L902 (C17,E05)。两图原载荷与半开窗口见 E 同键。
- C22.E04 N 缺时桥总线号分路仍有值。 A L807 /cells/C22.E04，B L961 (C22,E04)。两图原载荷与半开窗口见 E 同键。
- C20.E05 CardBus 布局 2 是有型结果，首项布局守卫挡住。 A L784 /cells/C20.E05，B L938 (C20,E05)。两图原载荷与半开窗口见 E 同键。
- C19.E03 缺 hdr 仍可得到项数。 A L770 /cells/C19.E03，B L924 (C19,E03)。两图原载荷与半开窗口见 E 同键。
- C08.E10 Base bit31 保持在低部，宽度只由自己的 bit1 决定。 A L645 /cells/C08.E10，B L799 (C08,E10)。两图原载荷与半开窗口见 E 同键。

## 可证范围和剩余条件

标准能力字段、普通桥头总线号、PCIe 扩展能力头，以及软件 IORESOURCE_PCI_EA_BEI 各有原位置。前者按本题位置分路；后者是软件位 1<<5。BEI 指示关联类，不给真实 BAR/VF/ROM 对象。PP/SP 与 Writable/Enable 只解释，保留或禁用编码仍可让模型下游得到低字。ES 是原码。两个低字各自用 bit1 取宽度旗，bit0 留在原字。末窗到 0xC3，模型不走下一项或追传统链，也没有高字、布局重排、区间长度、末址或实际资源采用。

U261-01 需要另授同一活动构建和同一可区分功能的一次有序读取，带活动定义与实际读者、BDF/等效身份、配置起点、标准 ID、头型、计数、桥槽及选中项的坐标、位宽、完整原字与实际资源消费者。声称完整宽位值或区间时还需各自高字、动态布局、单位和采用实证。D 的同名精确根保留旧 110 门的双向证差与这一新门条件。
