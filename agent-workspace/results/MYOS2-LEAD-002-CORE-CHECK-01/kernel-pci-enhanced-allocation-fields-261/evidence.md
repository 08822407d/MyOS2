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
record_type: ea_physical_source_and_graph_reopening
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/331-kernel-pci-enhanced-allocation-fields-contract.md
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/pci.h
- mykernel/include/linux/kernel/ioport.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md
graph_sources:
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
    cell_rows:
      lines:
      - 552
      - 815
      bytes:
      - 41282
      - 421943
      five:
      - 380661
      - 264
      - 0
      - 0
      - 58efecd47ef5
    input_rows:
      lines:
      - 529
      - 550
      bytes:
      - 11495
      - 41275
      five:
      - 29780
      - 22
      - 0
      - 0
      - c513c2c78c66
    summary_rows:
      heading:
        line: 816
        bytes:
        - 421943
        - 421957
        five:
        - 14
        - 1
        - 0
        - 0
        - aa74647cd72f
        payload_bytes:
        - 421943
        - 421956
        payload_five:
        - 13
        - 0
        - 0
        - 0
        - a02a89c71786
      all:
        line: 817
        bytes:
        - 421957
        - 421983
        five:
        - 26
        - 1
        - 0
        - 0
        - 74ab50c9b82e
        payload_bytes:
        - 421966
        - 421982
        payload_five:
        - 16
        - 0
        - 0
        - 0
        - 5d811ac23e83
      selected:
        line: 818
        bytes:
        - 421983
        - 422011
        five:
        - 28
        - 1
        - 0
        - 0
        - 223b806ef2a3
        payload_bytes:
        - 421997
        - 422010
        payload_five:
        - 13
        - 0
        - 0
        - 0
        - 4a3123fcd450
      cases:
        line: 819
        bytes:
        - 422011
        - 422429
        five:
        - 418
        - 1
        - 0
        - 0
        - 0a8898bf1097
        payload_bytes:
        - 422022
        - 422428
        payload_five:
        - 406
        - 0
        - 0
        - 0
        - f181062f137b
      edges:
        line: 820
        bytes:
        - 422429
        - 422671
        five:
        - 242
        - 1
        - 0
        - 0
        - 3d3a77020caf
        payload_bytes:
        - 422440
        - 422670
        payload_five:
        - 230
        - 0
        - 0
        - 0
        - d3b9f6578538
      absence_roots:
        line: 821
        bytes:
        - 422671
        - 422941
        five:
        - 270
        - 1
        - 0
        - 0
        - c19454fc9a1f
        payload_bytes:
        - 422690
        - 422940
        payload_five:
        - 250
        - 0
        - 0
        - 0
        - 203587eaff4c
      attempted_reads:
        line: 822
        bytes:
        - 422941
        - 423014
        five:
        - 73
        - 1
        - 0
        - 0
        - 9c9e6a0516e4
        payload_bytes:
        - 422962
        - 423013
        payload_five:
        - 51
        - 0
        - 0
        - 0
        - 5850cee03c5b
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
    cell_rows:
      lines:
      - 706
      - 969
      bytes:
      - 54161
      - 596033
      five:
      - 541872
      - 264
      - 0
      - 0
      - 8a6630150434
    input_rows:
      lines:
      - 530
      - 705
      bytes:
      - 13222
      - 54161
      five:
      - 40939
      - 176
      - 0
      - 0
      - 60375e29acb8
    summary_rows:
      final_counts:
        line: 970
        bytes:
        - 596033
        - 597210
        five:
        - 1177
        - 1
        - 0
        - 0
        - 0327fe4d487a
        payload_bytes:
        - 596055
        - 597207
        payload_five:
        - 1152
        - 0
        - 0
        - 0
        - d9d389459011
from_D:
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
  consumed_keys:
  - /repair_R260_01
  - /repair_R260_03
  - /repair_R258_01
  - /historical_signature_tables
from_T:
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md
  publication: 作者冻结原字，发表版本待主线 G04
  blob: 0bd41485159d
  whole_five:
  - 31823
  - 896
  - 0
  - 0
  - 1a3fabce9027
  line_count: 896
  used: 两组 22 案表各字段与每边统计逐格对照
contract_uses:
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
      five: &id062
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
          lines: &id069
          - 111
          - 120
          bytes: &id070
          - 3005
          - 3186
          five: &id071
          - 181
          - 10
          - 0
          - 7
          - 111e844d92d0
        Q02:
          use: pci_hdr_type · 有型局部字节、读与返回
          lines: &id063
          - 95
          - 97
          bytes: &id064
          - 2490
          - 2578
          five: &id065
          - 88
          - 3
          - 0
          - 3
          - ed6f3da387a2
          symbol: pci_hdr_type
        Q03:
          use: pci_setup_device · 两个不同的保存目的
          lines: &id066
          - 125
          - 126
          bytes: &id067
          - 3299
          - 3376
          five: &id068
          - 77
          - 2
          - 0
          - 2
          - 305e06f0ea9e
          symbol: pci_setup_device
    V:
      path: mykernel/include/linux/device/pci.h
      blob: ea7f708f9879
      five: &id072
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
          lines: &id073
          - 516
          - 516
          bytes: &id074
          - 14567
          - 14635
          five: &id075
          - 68
          - 1
          - 0
          - 9
          - c134aaf00a6f
        O05:
          use: 多功能成员位
          lines: &id076
          - 599
          - 599
          bytes: &id077
          - 18519
          - 18580
          five: &id078
          - 61
          - 1
          - 0
          - 5
          - 96667057eacf
    K:
      path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
      blob: 101d49bbd30f
      five: &id079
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
          lines: &id080
          - 14
          - 19
          bytes: &id081
          - 287
          - 409
          five: &id082
          - 122
          - 6
          - 0
          - 18
          - 559d731c8a3d
    U:
      path: mykernel/include/uapi/asm-generic/int-ll64.h
      blob: 14802a5ae5f4
      five: &id083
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
          lines: &id084
          - 20
          - 27
          bytes: &id085
          - 442
          - 624
          five: &id086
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
          lines: &id035
          - 78
          - 82
          bytes: &id036
          - 3412
          - 3604
          five: &id037
          - 192
          - 5
          - 0
          - 26
          - d4cd76db950d
        O11:
          use: 数量字段 +2、掩码和普通/桥首项 +4/+8
          lines: &id038
          - 369
          - 372
          bytes: &id039
          - 17565
          - 17810
          five: &id040
          - 245
          - 4
          - 0
          - 13
          - d97f22c85ea2
        O12:
          use: ES 与 BEI 掩码；两个原位段独立
          lines: &id041
          - 373
          - 374
          bytes: &id042
          - 17810
          - 17923
          five: &id043
          - 113
          - 2
          - 0
          - 6
          - 5bff13ff62f3
        O13:
          use: 桥固定两总线号、低字节与第二字节及移位
          lines: &id044
          - 376
          - 379
          bytes: &id045
          - 17924
          - 18091
          five: &id046
          - 167
          - 4
          - 0
          - 7
          - 7ce57475b494
        O14:
          use: BEI 0–15 的每段标签和 VF 编码映射
          lines: &id047
          - 381
          - 390
          bytes: &id048
          - 18092
          - 18540
          five: &id049
          - 448
          - 10
          - 0
          - 30
          - dea02238f573
        O15:
          use: 主及次属性的不同位段
          lines: &id050
          - 391
          - 392
          bytes: &id051
          - 18540
          - 18656
          five: &id052
          - 116
          - 2
          - 0
          - 8
          - e9abccef202c
        O16:
          use: 属性 0–7、8–252、253–255 的各自分类
          lines: &id053
          - 393
          - 404
          bytes: &id054
          - 18656
          - 19375
          five: &id055
          - 719
          - 12
          - 0
          - 45
          - b85c5afeb03a
        O17:
          use: 可写 / HwInit 与 Enable 的两独立布尔来源
          lines: &id056
          - 405
          - 406
          bytes: &id057
          - 19375
          - 19511
          five: &id058
          - 136
          - 2
          - 0
          - 7
          - 3573266557ad
        O18:
          use: Base / MaxOffset 两独立位置、位 0、64 位旗和数值掩码
          lines: &id059
          - 407
          - 411
          bytes: &id060
          - 19511
          - 19777
          five: &id061
          - 266
          - 5
          - 0
          - 17
          - 659126b35d1d
        Q01:
          use: PCI_HEADER_TYPE_MASK · 头型掩码
          lines: &id002
          - 79
          - 79
          bytes: &id003
          - 3458
          - 3495
          five: &id004
          - 37
          - 1
          - 0
          - 5
          - 86d10b4749c3
          symbol: PCI_HEADER_TYPE_MASK
        Q04:
          use: PCI_CAP_LIST_ID · ID 相对偏移
          lines: &id005
          - 209
          - 209
          bytes: &id006
          - 9420
          - 9468
          five: &id007
          - 48
          - 1
          - 0
          - 4
          - 9912d3d9e0af
          symbol: PCI_CAP_LIST_ID
        Q05:
          use: PCI_CAP_ID_EA · 标准 EA 身份
          lines: &id008
          - 229
          - 229
          bytes: &id009
          - 10557
          - 10617
          five: &id010
          - 60
          - 1
          - 0
          - 4
          - a30b105cef64
          symbol: PCI_CAP_ID_EA
        Q06:
          use: PCI_EA_NUM_ENT_MASK · 项数掩码
          lines: &id011
          - 370
          - 370
          bytes: &id012
          - 17627
          - 17685
          five: &id013
          - 58
          - 1
          - 0
          - 3
          - 6a4f0ae8b2be
          symbol: PCI_EA_NUM_ENT_MASK
        Q07:
          use: PCI_EA_BEI · BEI 掩码
          lines: &id014
          - 374
          - 374
          bytes: &id015
          - 17859
          - 17923
          five: &id016
          - 64
          - 1
          - 0
          - 3
          - 3dfec032f335
          symbol: PCI_EA_BEI
        Q08:
          use: PCI_EA_SUB_BUS_SHIFT · subordinate 移位
          lines: &id017
          - 379
          - 379
          bytes: &id018
          - 18059
          - 18091
          five: &id019
          - 32
          - 1
          - 0
          - 2
          - a105aeac96b1
          symbol: PCI_EA_SUB_BUS_SHIFT
        Q09:
          use: PCI_EA_BEI_RESERVED · 编码 15 的解释
          lines: &id020
          - 390
          - 390
          bytes: &id021
          - 18473
          - 18540
          five: &id022
          - 67
          - 1
          - 0
          - 4
          - 7f101d9171bb
          symbol: PCI_EA_BEI_RESERVED
        Q10:
          use: PCI_EA_PP · 主属性掩码
          lines: &id023
          - 391
          - 391
          bytes: &id024
          - 18540
          - 18597
          five: &id025
          - 57
          - 1
          - 0
          - 4
          - 5b3641e020fe
          symbol: PCI_EA_PP
        Q11:
          use: PCI_EA_P_UNAVAILABLE · 属性编码 255
          lines: &id026
          - 404
          - 404
          bytes: &id027
          - 19313
          - 19375
          five: &id028
          - 62
          - 1
          - 0
          - 4
          - ebcade1c8dbd
          symbol: PCI_EA_P_UNAVAILABLE
        Q12:
          use: PCI_EA_ENABLE · 项启用位
          lines: &id029
          - 406
          - 406
          bytes: &id030
          - 19447
          - 19511
          five: &id031
          - 64
          - 1
          - 0
          - 4
          - a597665f75ea
          symbol: PCI_EA_ENABLE
        Q13:
          use: PCI_EA_FIELD_MASK · 两个低字的数值位
          lines: &id032
          - 411
          - 411
          bytes: &id033
          - 19710
          - 19777
          five: &id034
          - 67
          - 1
          - 0
          - 3
          - 8c7b7183f313
          symbol: PCI_EA_FIELD_MASK
definition_windows:
  R:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    blob: c94ea649681d
    five: *id001
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      Q01:
        use: PCI_HEADER_TYPE_MASK · 头型掩码
        lines: *id002
        bytes: *id003
        five: *id004
        symbol: PCI_HEADER_TYPE_MASK
      Q04:
        use: PCI_CAP_LIST_ID · ID 相对偏移
        lines: *id005
        bytes: *id006
        five: *id007
        symbol: PCI_CAP_LIST_ID
      Q05:
        use: PCI_CAP_ID_EA · 标准 EA 身份
        lines: *id008
        bytes: *id009
        five: *id010
        symbol: PCI_CAP_ID_EA
      Q06:
        use: PCI_EA_NUM_ENT_MASK · 项数掩码
        lines: *id011
        bytes: *id012
        five: *id013
        symbol: PCI_EA_NUM_ENT_MASK
      Q07:
        use: PCI_EA_BEI · BEI 掩码
        lines: *id014
        bytes: *id015
        five: *id016
        symbol: PCI_EA_BEI
      Q08:
        use: PCI_EA_SUB_BUS_SHIFT · subordinate 移位
        lines: *id017
        bytes: *id018
        five: *id019
        symbol: PCI_EA_SUB_BUS_SHIFT
      Q09:
        use: PCI_EA_BEI_RESERVED · 编码 15 的解释
        lines: *id020
        bytes: *id021
        five: *id022
        symbol: PCI_EA_BEI_RESERVED
      Q10:
        use: PCI_EA_PP · 主属性掩码
        lines: *id023
        bytes: *id024
        five: *id025
        symbol: PCI_EA_PP
      Q11:
        use: PCI_EA_P_UNAVAILABLE · 属性编码 255
        lines: *id026
        bytes: *id027
        five: *id028
        symbol: PCI_EA_P_UNAVAILABLE
      Q12:
        use: PCI_EA_ENABLE · 项启用位
        lines: *id029
        bytes: *id030
        five: *id031
        symbol: PCI_EA_ENABLE
      Q13:
        use: PCI_EA_FIELD_MASK · 两个低字的数值位
        lines: *id032
        bytes: *id033
        five: *id034
        symbol: PCI_EA_FIELD_MASK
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
      O10:
        use: hdr 偏移、掩码及 0/1/2 三种布局
        lines: *id035
        bytes: *id036
        five: *id037
      O11:
        use: 数量字段 +2、掩码和普通/桥首项 +4/+8
        lines: *id038
        bytes: *id039
        five: *id040
      O12:
        use: ES 与 BEI 掩码；两个原位段独立
        lines: *id041
        bytes: *id042
        five: *id043
      O13:
        use: 桥固定两总线号、低字节与第二字节及移位
        lines: *id044
        bytes: *id045
        five: *id046
      O14:
        use: BEI 0–15 的每段标签和 VF 编码映射
        lines: *id047
        bytes: *id048
        five: *id049
      O15:
        use: 主及次属性的不同位段
        lines: *id050
        bytes: *id051
        five: *id052
      O16:
        use: 属性 0–7、8–252、253–255 的各自分类
        lines: *id053
        bytes: *id054
        five: *id055
      O17:
        use: 可写 / HwInit 与 Enable 的两独立布尔来源
        lines: *id056
        bytes: *id057
        five: *id058
      O18:
        use: Base / MaxOffset 两独立位置、位 0、64 位旗和数值掩码
        lines: *id059
        bytes: *id060
        five: *id061
  P:
    path: mykernel/drivers/pci/probe.c
    blob: e808a2e9aa98
    five: *id062
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      Q02:
        use: pci_hdr_type · 有型局部字节、读与返回
        lines: *id063
        bytes: *id064
        five: *id065
        symbol: pci_hdr_type
      Q03:
        use: pci_setup_device · 两个不同的保存目的
        lines: *id066
        bytes: *id067
        five: *id068
        symbol: pci_setup_device
      O03:
        use: 设备设置入口、实参和读取处
        lines: *id069
        bytes: *id070
        five: *id071
  V:
    path: mykernel/include/linux/device/pci.h
    blob: ea7f708f9879
    five: *id072
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      O04:
        use: 保存头类型的 u8
        lines: *id073
        bytes: *id074
        five: *id075
      O05:
        use: 多功能成员位
        lines: *id076
        bytes: *id077
        five: *id078
  D:
    path: mykernel/drivers/pci/pci.h
    blob: 838b762151d2
    five: &id087
    - 28252
    - 822
    - 0
    - 1120
    - ad143ff74cdd
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      O06:
        use: EA 初始化名只见于注释声明
        lines:
        - 90
        - 92
        bytes:
        - 3222
        - 3337
        five:
        - 115
        - 3
        - 0
        - 3
        - 9c8e2bc0cd25
  F:
    path: mykernel/include/linux/kernel/ioport.h
    blob: 4a2ac2f58b56
    five: &id088
    - 13936
    - 353
    - 0
    - 839
    - 846d1a050313
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      O07:
        use: 独立的资源标志名称与定义
        lines:
        - 125
        - 127
        bytes:
        - 4531
        - 4736
        five:
        - 205
        - 3
        - 0
        - 9
        - 8b72e1de2bce
  K:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    blob: 101d49bbd30f
    five: *id079
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      O08:
        use: 内核无符号 8/16/32 位声明链
        lines: *id080
        bytes: *id081
        five: *id082
  U:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob: 14802a5ae5f4
    five: *id083
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    windows:
      O09:
        use: UAPI 的 8/16/32 位声明链
        lines: *id084
        bytes: *id085
        five: *id086
other_live_text_windows:
  R:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    blob: c94ea649681d
    five: *id001
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    consumed:
    - lines:
      - 225
      - 233
      bytes:
      - 10348
      - 10814
      five:
      - 466
      - 9
      - 0
      - 31
      - 5507823ccc4d
      use: 传统能力空间的 ID
    - lines:
      - 369
      - 411
      bytes:
      - 17565
      - 19777
      five:
      - 2212
      - 43
      - 0
      - 133
      - ebd75727789d
      use: 完整 EA 定义块
    - lines:
      - 703
      - 706
      bytes:
      - 38621
      - 38845
      five:
      - 224
      - 4
      - 0
      - 9
      - b269047db71f
      use: 扩展能力头反界
  P:
    path: mykernel/drivers/pci/probe.c
    blob: e808a2e9aa98
    five: *id062
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    consumed:
    - lines:
      - 93
      - 98
      bytes:
      - 2449
      - 2580
      five:
      - 131
      - 6
      - 0
      - 3
      - d2315a23fdfb
      use: 头型读取及返回
    - lines:
      - 111
      - 126
      bytes:
      - 3005
      - 3376
      five:
      - 371
      - 16
      - 0
      - 12
      - 9a25ff5054cd
      use: 真实文本消费者
  V:
    path: mykernel/include/linux/device/pci.h
    blob: ea7f708f9879
    five: *id072
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    consumed:
    - lines:
      - 516
      - 516
      bytes:
      - 14567
      - 14635
      five:
      - 68
      - 1
      - 0
      - 9
      - c134aaf00a6f
      use: 头型保存类型
    - lines:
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
      use: 多功能一位成员
    - lines:
      - 2802
      - 2803
      bytes:
      - 105041
      - 105158
      five:
      - 117
      - 2
      - 0
      - 6
      - 51439e9f489c
      use: byte 读取宽度参数
  D:
    path: mykernel/drivers/pci/pci.h
    blob: 838b762151d2
    five: *id087
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    consumed:
    - lines:
      - 91
      - 91
      bytes:
      - 3260
      - 3298
      five:
      - 38
      - 1
      - 0
      - 1
      - 15b68f492e34
      use: 注释内的声明
  F:
    path: mykernel/include/linux/kernel/ioport.h
    blob: 4a2ac2f58b56
    five: *id088
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    consumed:
    - lines:
      - 127
      - 127
      bytes:
      - 4666
      - 4736
      five:
      - 70
      - 1
      - 0
      - 4
      - 636ec524c41c
      use: 软件资源标志定义
probe_and_name_search:
  terms:
  - PCI_CAP_ID_EA
  - PCI_EA_NUM_ENT
  - PCI_EA_FIRST_ENT
  - PCI_EA_FIRST_ENT_BRIDGE
  - PCI_EA_ES
  - PCI_EA_BEI
  - PCI_EA_PP
  - PCI_EA_SP
  - PCI_EA_WRITABLE
  - PCI_EA_ENABLE
  - PCI_EA_BASE
  - PCI_EA_MAX_OFFSET
  - PCI_EA_IS_64
  - PCI_EA_FIELD_MASK
  - pci_ea_init
  - IORESOURCE_PCI_EA_BEI
  sources:
    time:
      ref: refs/remotes/origin/time
      commit: a039d9803ade
      files:
        R:
          path: mykernel/include/uapi/asm-generic/pci_regs.h
          blob: c94ea649681d
          five: *id001
        P:
          path: mykernel/drivers/pci/probe.c
          blob: e808a2e9aa98
          five: *id062
        V:
          path: mykernel/include/linux/device/pci.h
          blob: ea7f708f9879
          five: *id072
        D:
          path: mykernel/drivers/pci/pci.h
          blob: 838b762151d2
          five: *id087
        F:
          path: mykernel/include/linux/kernel/ioport.h
          blob: 4a2ac2f58b56
          five: *id088
        K:
          path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
          blob: 101d49bbd30f
          five: *id079
        U:
          path: mykernel/include/uapi/asm-generic/int-ll64.h
          blob: 14802a5ae5f4
          five: *id083
        CF:
          path: mykernel/scripts/options_flags.cmake
          blob: 6019436417ad
          five:
          - 2658
          - 84
          - 0
          - 87
          - 67d64e8ae02f
        PN:
          path: mykernel/debug/panic.c
          blob: 2e9d5b195559
          five:
          - 6472
          - 213
          - 0
          - 210
          - 08104a5fa836
    direct_master:
      ref: refs/remotes/origin/master
      commit: 265f8a5a04cd
      files:
        R:
          path: mykernel/include/uapi/asm-generic/pci_regs.h
          blob: c94ea649681d
          five:
          - 61841
          - 1136
          - 0
          - 2973
          - 2b63a298f700
        P:
          path: mykernel/drivers/pci/probe.c
          blob: e808a2e9aa98
          five:
          - 8664
          - 301
          - 0
          - 389
          - 95278ad0ab1f
        V:
          path: mykernel/include/linux/device/pci.h
          blob: ea7f708f9879
          five:
          - 105777
          - 2815
          - 0
          - 5672
          - 775cc51862f7
        D:
          path: mykernel/drivers/pci/pci.h
          blob: 838b762151d2
          five:
          - 28252
          - 822
          - 0
          - 1120
          - ad143ff74cdd
        F:
          path: mykernel/include/linux/kernel/ioport.h
          blob: 4a2ac2f58b56
          five:
          - 13936
          - 353
          - 0
          - 839
          - 846d1a050313
        K:
          path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
          blob: 101d49bbd30f
          five:
          - 906
          - 41
          - 0
          - 79
          - e169e4f1c4f8
        U:
          path: mykernel/include/uapi/asm-generic/int-ll64.h
          blob: 14802a5ae5f4
          five:
          - 874
          - 38
          - 0
          - 53
          - 99eec9bd74a3
        CF:
          path: mykernel/scripts/options_flags.cmake
          blob: 6019436417ad
          five:
          - 2658
          - 84
          - 0
          - 87
          - 67d64e8ae02f
        PN:
          path: mykernel/debug/panic.c
          blob: 2e9d5b195559
          five:
          - 6472
          - 213
          - 0
          - 210
          - 08104a5fa836
    historical_master:
      ref: refs/heads/master
      commit: e8e60cd19540
      files:
        R:
          path: mykernel/include/uapi/asm-generic/pci_regs.h
          blob: c94ea649681d
          five:
          - 61841
          - 1136
          - 0
          - 2973
          - 2b63a298f700
        P:
          path: mykernel/drivers/pci/probe.c
          blob: e808a2e9aa98
          five:
          - 8664
          - 301
          - 0
          - 389
          - 95278ad0ab1f
        V:
          path: mykernel/include/linux/device/pci.h
          blob: ea7f708f9879
          five:
          - 105777
          - 2815
          - 0
          - 5672
          - 775cc51862f7
        D:
          path: mykernel/drivers/pci/pci.h
          blob: 838b762151d2
          five:
          - 28252
          - 822
          - 0
          - 1120
          - ad143ff74cdd
        F:
          path: mykernel/include/linux/kernel/ioport.h
          blob: 4a2ac2f58b56
          five:
          - 13936
          - 353
          - 0
          - 839
          - 846d1a050313
        K:
          path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
          blob: 101d49bbd30f
          five:
          - 906
          - 41
          - 0
          - 79
          - e169e4f1c4f8
        U:
          path: mykernel/include/uapi/asm-generic/int-ll64.h
          blob: 14802a5ae5f4
          five:
          - 874
          - 38
          - 0
          - 53
          - 99eec9bd74a3
        CF:
          path: mykernel/scripts/options_flags.cmake
          blob: 69f129d529fe
          five:
          - 2546
          - 78
          - 0
          - 83
          - fb42dce04a4a
        PN:
          path: mykernel/debug/panic.c
          blob: a66882bf491d
          five:
          - 6476
          - 213
          - 0
          - 210
          - 45f2862ffa29
  count_each:
  - 15
  - 1
  - 1
  prior_contracts:
    commit: f908be6058f9
    count: 266
    index_short12: 53d2b94f8010
stage_previous_signatures:
  A:
    stage: A
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:34:07.899939+08:00'
    sample_return:
      ordinal: 375
      physical: 376
      utc: '2026-12-31T17:33:59.876Z'
      sha256_short12: 7900711c713a
    sample_sha256_short12: 593d0e53f381
    totals:
      A:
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
    P13:
      native:
        ordinal: 381
        physical: 382
        utc: '2026-12-31T17:34:02.319Z'
        sha256_short12: 543d2b423fc0
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 414020
      - 408921
      - 0
      - 76
      - 0
      - 414096
      total:
      - 15079900
      - 14664323
      - 0
      - 26306
      - 3700
      - 15106206
      peak_native:
        ordinal: 381
        physical: 382
        utc: '2026-12-31T17:34:02.319Z'
        sha256_short12: 543d2b423fc0
      peak_last:
      - 414020
      - 408921
      - 0
      - 76
      - 0
      - 414096
      peak_total:
      - 15079900
      - 14664323
      - 0
      - 26306
      - 3700
      - 15106206
      context_window: 475000
    normalized_signature_short12: f0b52f09440d
    signature_file_short12: 6a9b74ac0619
  B:
    stage: B
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:34:15.013717+08:00'
    sample_return:
      ordinal: 394
      physical: 395
      utc: '2026-12-31T17:34:12.685Z'
      sha256_short12: d752e6a4f8ed
    sample_sha256_short12: 5c3b95516752
    totals:
      B:
      - 264
      - 188
      - 76
      - 188
    used:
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
        ordinal: 395
        physical: 396
        utc: '2026-12-31T17:34:12.685Z'
        sha256_short12: 530de6b34d36
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 414778
      - 414310
      - 0
      - 231
      - 141
      - 415009
      total:
      - 15908991
      - 15492650
      - 0
      - 26848
      - 3960
      - 15935839
      peak_native:
        ordinal: 395
        physical: 396
        utc: '2026-12-31T17:34:12.685Z'
        sha256_short12: 530de6b34d36
      peak_last:
      - 414778
      - 414310
      - 0
      - 231
      - 141
      - 415009
      peak_total:
      - 15908991
      - 15492650
      - 0
      - 26848
      - 3960
      - 15935839
      context_window: 475000
    normalized_signature_short12: 7c2ac0054e6b
    signature_file_short12: b1c9c261c72c
  COMPARE:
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
  FIRST:
    stage: FIRST
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:45:03.035497+08:00'
    sample_return:
      ordinal: 596
      physical: 597
      utc: '2026-12-31T17:44:59.431Z'
      sha256_short12: a00b7313e331
    sample_sha256_short12: 8a0b55755192
    totals:
      A:
      - 48
      - 34
      - 14
      - 34
      B:
      - 48
      - 34
      - 14
      - 34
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
        ordinal: 597
        physical: 598
        utc: '2026-12-31T17:44:59.432Z'
        sha256_short12: 10639831ebb1
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 97005
      - 91864
      - 0
      - 44
      - 0
      - 97049
      total:
      - 21865223
      - 21329917
      - 0
      - 63789
      - 6238
      - 21929012
      peak_native:
        ordinal: 467
        physical: 468
        utc: '2026-12-31T17:40:06.847Z'
        sha256_short12: 9fa083628765
      peak_last:
      - 444383
      - 444220
      - 0
      - 9424
      - 296
      - 453807
      peak_total:
      - 20653663
      - 20207668
      - 0
      - 50413
      - 5144
      - 20704076
      context_window: 475000
    normalized_signature_short12: 2bde72fa6d09
    signature_file_short12: 4541c13bdfd0
  D:
    stage: D
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:50:03.119714+08:00'
    sample_return:
      ordinal: 750
      physical: 751
      utc: '2026-12-31T17:49:58.897Z'
      sha256_short12: 6ab589253b2f
    sample_sha256_short12: 69ba3228ef38
    totals:
      A:
      - 48
      - 34
      - 14
      - 34
      B:
      - 48
      - 34
      - 14
      - 34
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
      D:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
        blob: 6cf9cb1fdc73
        five:
        - 4335644
        - 1301
        - 0
        - 0
        - 53221b5be0cb
    P13:
      native:
        ordinal: 751
        physical: 752
        utc: '2026-12-31T17:49:58.898Z'
        sha256_short12: 0d5e7f92f2f4
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 137719
      - 133274
      - 0
      - 53
      - 7
      - 137772
      total:
      - 24147803
      - 23571504
      - 0
      - 82366
      - 8459
      - 24230169
      peak_native:
        ordinal: 467
        physical: 468
        utc: '2026-12-31T17:40:06.847Z'
        sha256_short12: 9fa083628765
      peak_last:
      - 444383
      - 444220
      - 0
      - 9424
      - 296
      - 453807
      peak_total:
      - 20653663
      - 20207668
      - 0
      - 50413
      - 5144
      - 20704076
      context_window: 475000
    normalized_signature_short12: fc5fd814153a
    signature_file_short12: b5361bf4ba68
  T:
    stage: T
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:50:15.395356+08:00'
    sample_return:
      ordinal: 773
      physical: 774
      utc: '2026-12-31T17:50:12.254Z'
      sha256_short12: ed0269005203
    sample_sha256_short12: fb4e40e4d8a8
    totals:
      A:
      - 48
      - 34
      - 14
      - 34
      B:
      - 48
      - 34
      - 14
      - 34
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
      D:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
        blob: 6cf9cb1fdc73
        five:
        - 4335644
        - 1301
        - 0
        - 0
        - 53221b5be0cb
      T:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md
        blob: 0bd41485159d
        five:
        - 31823
        - 896
        - 0
        - 0
        - 1a3fabce9027
    P13:
      native:
        ordinal: 774
        physical: 775
        utc: '2026-12-31T17:50:12.255Z'
        sha256_short12: 57b8cbc4051e
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 139284
      - 138701
      - 0
      - 316
      - 43
      - 139600
      total:
      - 24563904
      - 23985997
      - 0
      - 83044
      - 8570
      - 24646948
      peak_native:
        ordinal: 467
        physical: 468
        utc: '2026-12-31T17:40:06.847Z'
        sha256_short12: 9fa083628765
      peak_last:
      - 444383
      - 444220
      - 0
      - 9424
      - 296
      - 453807
      peak_total:
      - 20653663
      - 20207668
      - 0
      - 50413
      - 5144
      - 20704076
      context_window: 475000
    normalized_signature_short12: c948726ddc67
    signature_file_short12: c2df6525d566
P6:
  verified_claims: 13
  quotes_reconfirmed: 13
  downgraded_to_inferred: 0
  ordinary: 18
---

# 固定引文与两图原位

物理行从一开始，原字节窗口从零开始且右端不含。五数依次是字节、LF、CR、TAB、包含行尾的 SHA-256 短12。对 JSON 字段按原语法解析，保留顺序。YAML 点号是键字面的一部分。DOT 先取 case/edge 匹配的原箭头，再解属性字符串及内部 JSON；节点 input 同解。

## 13 个定义内正式引文

### Q01 · PCI_HEADER_TYPE_MASK · 头型掩码

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_HEADER_TYPE_MASK]

```c
	#define		PCI_HEADER_TYPE_MASK		0x7f
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L79–79 [3458,3495) · 37/1/0/5/86d10b4749c3。

### Q02 · pci_hdr_type · 有型局部字节、读与返回

[VERIFIED mykernel/drivers/pci/probe.c::pci_hdr_type]

```c
	u8 hdr_type;
	pci_read_config_byte(dev, PCI_HEADER_TYPE, &hdr_type);
	return hdr_type;
```

mykernel/drivers/pci/probe.c · e808a2e9aa98 · L95–97 [2490,2578) · 88/3/0/3/ed6f3da387a2。

### Q03 · pci_setup_device · 两个不同的保存目的

[VERIFIED mykernel/drivers/pci/probe.c::pci_setup_device]

```c
	dev->hdr_type = hdr_type & 0x7f;
	dev->multifunction = !!(hdr_type & 0x80);
```

mykernel/drivers/pci/probe.c · e808a2e9aa98 · L125–126 [3299,3376) · 77/2/0/2/305e06f0ea9e。

### Q04 · PCI_CAP_LIST_ID · ID 相对偏移

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_CAP_LIST_ID]

```c
	#define PCI_CAP_LIST_ID		0	/* Capability ID */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L209–209 [9420,9468) · 48/1/0/4/9912d3d9e0af。

### Q05 · PCI_CAP_ID_EA · 标准 EA 身份

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_CAP_ID_EA]

```c
	#define  PCI_CAP_ID_EA		0x14	/* PCI Enhanced Allocation */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L229–229 [10557,10617) · 60/1/0/4/a30b105cef64。

### Q06 · PCI_EA_NUM_ENT_MASK · 项数掩码

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EA_NUM_ENT_MASK]

```c
	#define  PCI_EA_NUM_ENT_MASK	0x3f	/* Num Entries Mask */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L370–370 [17627,17685) · 58/1/0/3/6a4f0ae8b2be。

### Q07 · PCI_EA_BEI · BEI 掩码

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EA_BEI]

```c
	#define  PCI_EA_BEI		0x000000f0 /* BAR Equivalent Indicator */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L374–374 [17859,17923) · 64/1/0/3/3dfec032f335。

### Q08 · PCI_EA_SUB_BUS_SHIFT · subordinate 移位

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EA_SUB_BUS_SHIFT]

```c
	#define PCI_EA_SUB_BUS_SHIFT	8
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L379–379 [18059,18091) · 32/1/0/2/a105aeac96b1。

### Q09 · PCI_EA_BEI_RESERVED · 编码 15 的解释

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EA_BEI_RESERVED]

```c
	#define   PCI_EA_BEI_RESERVED		15	/* Reserved - Treat like ENI */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L390–390 [18473,18540) · 67/1/0/4/7f101d9171bb。

### Q10 · PCI_EA_PP · 主属性掩码

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EA_PP]

```c
	#define  PCI_EA_PP		0x0000ff00	/* Primary Properties */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L391–391 [18540,18597) · 57/1/0/4/5b3641e020fe。

### Q11 · PCI_EA_P_UNAVAILABLE · 属性编码 255

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EA_P_UNAVAILABLE]

```c
	#define   PCI_EA_P_UNAVAILABLE		0xff	/* Entry Unavailable */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L404–404 [19313,19375) · 62/1/0/4/ebcade1c8dbd。

### Q12 · PCI_EA_ENABLE · 项启用位

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EA_ENABLE]

```c
	#define  PCI_EA_ENABLE		0x80000000	/* Enable for this entry */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L406–406 [19447,19511) · 64/1/0/4/a597665f75ea。

### Q13 · PCI_EA_FIELD_MASK · 两个低字的数值位

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EA_FIELD_MASK]

```c
	#define  PCI_EA_FIELD_MASK	0xfffffffc	/* For Base & Max Offset */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L411–411 [19710,19777) · 67/1/0/3/8c7b7183f313。

## 18 个普通原字窗口

### O01 · 标准头出处与作者

```c
 *	PCI standard defines
 *	Copyright 1994, Drew Eckhardt
 *	Copyright 1997--1999 Martin Mares <mj@ucw.cz>
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L3–5 [66,172) · 106/3/0/3/10dac27f4700。

### O02 · 普通视图上限与固定标准头

```c
	/*
	 * Conventional PCI and PCI-X Mode 1 devices have 256 bytes of
	 * configuration space.  PCI-X Mode 2 and PCIe devices have 4096 bytes of
	 * configuration space.
	 */
	#define PCI_CFG_SPACE_SIZE			256
	#define PCI_CFG_SPACE_EXP_SIZE		4096

	/*
	 * Under PCI, each device has 256 bytes of configuration address space,
	 * of which the first 64 bytes are standardized as follows:
	 */
	#define PCI_STD_HEADER_SIZEOF		64
	#define PCI_STD_NUM_BARS			6		/* Number of standard BARs */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L24–37 [635,1120) · 485/14/0/25/b7a6f53672fa。

### O03 · 设备设置入口、实参和读取处

```c
int pci_setup_device(pci_dev_s *dev)
{
	u32 class;
	u16 cmd;
	u8 hdr_type;
	int err, pos = 0;
	// pci_bus_s_region region;
	// struct resource *res;

	hdr_type = pci_hdr_type(dev);
```

mykernel/drivers/pci/probe.c · e808a2e9aa98 · L111–120 [3005,3186) · 181/10/0/7/111e844d92d0。

### O04 · 保存头类型的 u8

```c
		u8				hdr_type;			/* PCI header type (`multi' flag masked out) */
```

mykernel/include/linux/device/pci.h · ea7f708f9879 · L516–516 [14567,14635) · 68/1/0/9/c134aaf00a6f。

### O05 · 多功能成员位

```c
		unsigned int	multifunction:1;		/* Multi-function device */
```

mykernel/include/linux/device/pci.h · ea7f708f9879 · L599–599 [18519,18580) · 61/1/0/5/96667057eacf。

### O06 · EA 初始化名只见于注释声明

```c
	// void pci_pm_init(pci_dev_s *dev);
	// void pci_ea_init(pci_dev_s *dev);
	// void pci_msi_init(pci_dev_s *dev);
```

mykernel/drivers/pci/pci.h · 838b762151d2 · L90–92 [3222,3337) · 115/3/0/3/9c8e2bc0cd25。

### O07 · 独立的资源标志名称与定义

```c
	/* PCI control bits.  Shares IORESOURCE_BITS with above PCI ROM.  */
	#define IORESOURCE_PCI_FIXED		(1<<4)	/* Do not move resource */
	#define IORESOURCE_PCI_EA_BEI		(1<<5)	/* BAR Equivalent Indicator */
```

mykernel/include/linux/kernel/ioport.h · 4a2ac2f58b56 · L125–127 [4531,4736) · 205/3/0/9/8b72e1de2bce。

### O08 · 内核无符号 8/16/32 位声明链

```c
		typedef __s8	s8;
		typedef __u8	u8;
		typedef __s16	s16;
		typedef __u16	u16;
		typedef __s32	s32;
		typedef __u32	u32;
```

mykernel/include/linux/kernel/asm-generic/int-ll64.h · 101d49bbd30f · L14–19 [287,409) · 122/6/0/18/559d731c8a3d。

### O09 · UAPI 的 8/16/32 位声明链

```c
		typedef signed char		__s8;
		typedef unsigned char	__u8;

		typedef signed short	__s16;
		typedef unsigned short	__u16;

		typedef signed int		__s32;
		typedef unsigned int	__u32;
```

mykernel/include/uapi/asm-generic/int-ll64.h · 14802a5ae5f4 · L20–27 [442,624) · 182/8/0/20/54017a85a9cc。

### O10 · hdr 偏移、掩码及 0/1/2 三种布局

```c
	#define PCI_HEADER_TYPE				0x0e	/* 8 bits */
	#define		PCI_HEADER_TYPE_MASK		0x7f
	#define		PCI_HEADER_TYPE_NORMAL		0
	#define		PCI_HEADER_TYPE_BRIDGE		1
	#define		PCI_HEADER_TYPE_CARDBUS		2
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L78–82 [3412,3604) · 192/5/0/26/d4cd76db950d。

### O11 · 数量字段 +2、掩码和普通/桥首项 +4/+8

```c
	#define PCI_EA_NUM_ENT		2	/* Number of Capability Entries */
	#define  PCI_EA_NUM_ENT_MASK	0x3f	/* Num Entries Mask */
	#define PCI_EA_FIRST_ENT	4	/* First EA Entry in List */
	#define PCI_EA_FIRST_ENT_BRIDGE	8	/* First EA Entry for Bridges */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L369–372 [17565,17810) · 245/4/0/13/d97f22c85ea2。

### O12 · ES 与 BEI 掩码；两个原位段独立

```c
	#define  PCI_EA_ES		0x00000007 /* Entry Size */
	#define  PCI_EA_BEI		0x000000f0 /* BAR Equivalent Indicator */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L373–374 [17810,17923) · 113/2/0/6/5bff13ff62f3。

### O13 · 桥固定两总线号、低字节与第二字节及移位

```c
	/* EA fixed Secondary and Subordinate bus numbers for Bridge */
	#define PCI_EA_SEC_BUS_MASK	0xff
	#define PCI_EA_SUB_BUS_MASK	0xff00
	#define PCI_EA_SUB_BUS_SHIFT	8
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L376–379 [17924,18091) · 167/4/0/7/7ce57475b494。

### O14 · BEI 0–15 的每段标签和 VF 编码映射

```c
	/* 0-5 map to BARs 0-5 respectively */
	#define   PCI_EA_BEI_BAR0		0
	#define   PCI_EA_BEI_BAR5		5
	#define   PCI_EA_BEI_BRIDGE		6	/* Resource behind bridge */
	#define   PCI_EA_BEI_ENI		7	/* Equivalent Not Indicated */
	#define   PCI_EA_BEI_ROM		8	/* Expansion ROM */
	/* 9-14 map to VF BARs 0-5 respectively */
	#define   PCI_EA_BEI_VF_BAR0		9
	#define   PCI_EA_BEI_VF_BAR5		14
	#define   PCI_EA_BEI_RESERVED		15	/* Reserved - Treat like ENI */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L381–390 [18092,18540) · 448/10/0/30/dea02238f573。

### O15 · 主及次属性的不同位段

```c
	#define  PCI_EA_PP		0x0000ff00	/* Primary Properties */
	#define  PCI_EA_SP		0x00ff0000	/* Secondary Properties */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L391–392 [18540,18656) · 116/2/0/8/e9abccef202c。

### O16 · 属性 0–7、8–252、253–255 的各自分类

```c
	#define   PCI_EA_P_MEM			0x00	/* Non-Prefetch Memory */
	#define   PCI_EA_P_MEM_PREFETCH		0x01	/* Prefetchable Memory */
	#define   PCI_EA_P_IO			0x02	/* I/O Space */
	#define   PCI_EA_P_VF_MEM_PREFETCH	0x03	/* VF Prefetchable Memory */
	#define   PCI_EA_P_VF_MEM		0x04	/* VF Non-Prefetch Memory */
	#define   PCI_EA_P_BRIDGE_MEM		0x05	/* Bridge Non-Prefetch Memory */
	#define   PCI_EA_P_BRIDGE_MEM_PREFETCH	0x06	/* Bridge Prefetchable Memory */
	#define   PCI_EA_P_BRIDGE_IO		0x07	/* Bridge I/O Space */
	/* 0x08-0xfc reserved */
	#define   PCI_EA_P_MEM_RESERVED		0xfd	/* Reserved Memory */
	#define   PCI_EA_P_IO_RESERVED		0xfe	/* Reserved I/O Space */
	#define   PCI_EA_P_UNAVAILABLE		0xff	/* Entry Unavailable */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L393–404 [18656,19375) · 719/12/0/45/b85c5afeb03a。

### O17 · 可写 / HwInit 与 Enable 的两独立布尔来源

```c
	#define  PCI_EA_WRITABLE	0x40000000	/* Writable: 1 = RW, 0 = HwInit */
	#define  PCI_EA_ENABLE		0x80000000	/* Enable for this entry */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L405–406 [19375,19511) · 136/2/0/7/3573266557ad。

### O18 · Base / MaxOffset 两独立位置、位 0、64 位旗和数值掩码

```c
	#define PCI_EA_BASE		4		/* Base Address Offset */
	#define PCI_EA_MAX_OFFSET	8		/* MaxOffset (resource length) */
	/* bit 0 is reserved */
	#define  PCI_EA_IS_64		0x00000002	/* 64-bit field flag */
	#define  PCI_EA_FIELD_MASK	0xfffffffc	/* For Base & Max Offset */
```

mykernel/include/uapi/asm-generic/pci_regs.h · c94ea649681d · L407–411 [19511,19777) · 266/5/0/17/659126b35d1d。

## 三版两次探针及整词命中

分别在 time a039d9803ade、直接 master 265f8a5a04cd、留存 master e8e60cd19540 读固定 Git 文本对象。各版取 CF41 和 PN79，整词表仅就已声明的 16 名。每版 17 个位置，其中 15 定义、1 别名引用、1 注释声明，不从这些命中推断实际读者。

### time CF · mykernel/scripts/options_flags.cmake

提交 a039d9803ade，Blob 6019436417ad，L41，42/1/0/1/cbbe2a0a6613。

```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

### time PN · mykernel/debug/panic.c

提交 a039d9803ade，Blob 2e9d5b195559，L79，32/1/0/1/fbc05cdd7f27。

```text
	this_cpu = smp_processor_id();
```

### direct_master CF · mykernel/scripts/options_flags.cmake

提交 265f8a5a04cd，Blob 6019436417ad，L41，42/1/0/1/cbbe2a0a6613。

```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

### direct_master PN · mykernel/debug/panic.c

提交 265f8a5a04cd，Blob 2e9d5b195559，L79，32/1/0/1/fbc05cdd7f27。

```text
	this_cpu = smp_processor_id();
```

### historical_master CF · mykernel/scripts/options_flags.cmake

提交 e8e60cd19540，Blob 69f129d529fe，L40，29/1/0/1/c507a180ec1d。

```text
	-m64 -mcmodel=large -fPIE \
```

### historical_master PN · mykernel/debug/panic.c

提交 e8e60cd19540，Blob a66882bf491d，L79，36/1/0/1/274d8814828a。

```text
	this_cpu = raw_smp_processor_id();
```

```jsonl
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/drivers/pci/pci.h","category":"commented_declaration","terms":["pci_ea_init"],"blob":"838b762151d2","lines":[91,91],"bytes":[3260,3298],"five":[38,1,0,1,"15b68f492e34"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/linux/kernel/ioport.h","category":"macro_definition","terms":["IORESOURCE_PCI_EA_BEI"],"blob":"4a2ac2f58b56","lines":[127,127],"bytes":[4666,4736],"five":[70,1,0,4,"636ec524c41c"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_CAP_ID_EA"],"blob":"c94ea649681d","lines":[229,229],"bytes":[10557,10617],"five":[60,1,0,4,"a30b105cef64"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"reference_in_macro_alias","terms":["PCI_CAP_ID_EA"],"blob":"c94ea649681d","lines":[230,230],"bytes":[10617,10657],"five":[40,1,0,3,"c341625732d7"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_NUM_ENT"],"blob":"c94ea649681d","lines":[369,369],"bytes":[17565,17627],"five":[62,1,0,4,"c9db280d2d9a"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIRST_ENT"],"blob":"c94ea649681d","lines":[371,371],"bytes":[17685,17742],"five":[57,1,0,3,"b9cdd10aad54"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIRST_ENT_BRIDGE"],"blob":"c94ea649681d","lines":[372,372],"bytes":[17742,17810],"five":[68,1,0,3,"757a51befa5f"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_ES"],"blob":"c94ea649681d","lines":[373,373],"bytes":[17810,17859],"five":[49,1,0,3,"088dd11f6e71"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_BEI"],"blob":"c94ea649681d","lines":[374,374],"bytes":[17859,17923],"five":[64,1,0,3,"3dfec032f335"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_PP"],"blob":"c94ea649681d","lines":[391,391],"bytes":[18540,18597],"five":[57,1,0,4,"5b3641e020fe"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_SP"],"blob":"c94ea649681d","lines":[392,392],"bytes":[18597,18656],"five":[59,1,0,4,"f5c099e088e5"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_WRITABLE"],"blob":"c94ea649681d","lines":[405,405],"bytes":[19375,19447],"five":[72,1,0,3,"d82dee95a33a"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_ENABLE"],"blob":"c94ea649681d","lines":[406,406],"bytes":[19447,19511],"five":[64,1,0,4,"a597665f75ea"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_BASE"],"blob":"c94ea649681d","lines":[407,407],"bytes":[19511,19562],"five":[51,1,0,5,"ca67ec181c83"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_MAX_OFFSET"],"blob":"c94ea649681d","lines":[408,408],"bytes":[19562,19626],"five":[64,1,0,4,"6917c1c134d3"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_IS_64"],"blob":"c94ea649681d","lines":[410,410],"bytes":[19651,19710],"five":[59,1,0,4,"2878da1db99d"]}
{"version":"time","source_commit":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIELD_MASK"],"blob":"c94ea649681d","lines":[411,411],"bytes":[19710,19777],"five":[67,1,0,3,"8c7b7183f313"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/drivers/pci/pci.h","category":"commented_declaration","terms":["pci_ea_init"],"blob":"838b762151d2","lines":[91,91],"bytes":[3260,3298],"five":[38,1,0,1,"15b68f492e34"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/linux/kernel/ioport.h","category":"macro_definition","terms":["IORESOURCE_PCI_EA_BEI"],"blob":"4a2ac2f58b56","lines":[127,127],"bytes":[4666,4736],"five":[70,1,0,4,"636ec524c41c"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_CAP_ID_EA"],"blob":"c94ea649681d","lines":[229,229],"bytes":[10557,10617],"five":[60,1,0,4,"a30b105cef64"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"reference_in_macro_alias","terms":["PCI_CAP_ID_EA"],"blob":"c94ea649681d","lines":[230,230],"bytes":[10617,10657],"five":[40,1,0,3,"c341625732d7"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_NUM_ENT"],"blob":"c94ea649681d","lines":[369,369],"bytes":[17565,17627],"five":[62,1,0,4,"c9db280d2d9a"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIRST_ENT"],"blob":"c94ea649681d","lines":[371,371],"bytes":[17685,17742],"five":[57,1,0,3,"b9cdd10aad54"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIRST_ENT_BRIDGE"],"blob":"c94ea649681d","lines":[372,372],"bytes":[17742,17810],"five":[68,1,0,3,"757a51befa5f"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_ES"],"blob":"c94ea649681d","lines":[373,373],"bytes":[17810,17859],"five":[49,1,0,3,"088dd11f6e71"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_BEI"],"blob":"c94ea649681d","lines":[374,374],"bytes":[17859,17923],"five":[64,1,0,3,"3dfec032f335"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_PP"],"blob":"c94ea649681d","lines":[391,391],"bytes":[18540,18597],"five":[57,1,0,4,"5b3641e020fe"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_SP"],"blob":"c94ea649681d","lines":[392,392],"bytes":[18597,18656],"five":[59,1,0,4,"f5c099e088e5"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_WRITABLE"],"blob":"c94ea649681d","lines":[405,405],"bytes":[19375,19447],"five":[72,1,0,3,"d82dee95a33a"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_ENABLE"],"blob":"c94ea649681d","lines":[406,406],"bytes":[19447,19511],"five":[64,1,0,4,"a597665f75ea"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_BASE"],"blob":"c94ea649681d","lines":[407,407],"bytes":[19511,19562],"five":[51,1,0,5,"ca67ec181c83"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_MAX_OFFSET"],"blob":"c94ea649681d","lines":[408,408],"bytes":[19562,19626],"five":[64,1,0,4,"6917c1c134d3"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_IS_64"],"blob":"c94ea649681d","lines":[410,410],"bytes":[19651,19710],"five":[59,1,0,4,"2878da1db99d"]}
{"version":"direct_master","source_commit":"265f8a5a04cd","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIELD_MASK"],"blob":"c94ea649681d","lines":[411,411],"bytes":[19710,19777],"five":[67,1,0,3,"8c7b7183f313"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/drivers/pci/pci.h","category":"commented_declaration","terms":["pci_ea_init"],"blob":"838b762151d2","lines":[91,91],"bytes":[3260,3298],"five":[38,1,0,1,"15b68f492e34"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/linux/kernel/ioport.h","category":"macro_definition","terms":["IORESOURCE_PCI_EA_BEI"],"blob":"4a2ac2f58b56","lines":[127,127],"bytes":[4666,4736],"five":[70,1,0,4,"636ec524c41c"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_CAP_ID_EA"],"blob":"c94ea649681d","lines":[229,229],"bytes":[10557,10617],"five":[60,1,0,4,"a30b105cef64"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"reference_in_macro_alias","terms":["PCI_CAP_ID_EA"],"blob":"c94ea649681d","lines":[230,230],"bytes":[10617,10657],"five":[40,1,0,3,"c341625732d7"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_NUM_ENT"],"blob":"c94ea649681d","lines":[369,369],"bytes":[17565,17627],"five":[62,1,0,4,"c9db280d2d9a"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIRST_ENT"],"blob":"c94ea649681d","lines":[371,371],"bytes":[17685,17742],"five":[57,1,0,3,"b9cdd10aad54"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIRST_ENT_BRIDGE"],"blob":"c94ea649681d","lines":[372,372],"bytes":[17742,17810],"five":[68,1,0,3,"757a51befa5f"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_ES"],"blob":"c94ea649681d","lines":[373,373],"bytes":[17810,17859],"five":[49,1,0,3,"088dd11f6e71"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_BEI"],"blob":"c94ea649681d","lines":[374,374],"bytes":[17859,17923],"five":[64,1,0,3,"3dfec032f335"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_PP"],"blob":"c94ea649681d","lines":[391,391],"bytes":[18540,18597],"five":[57,1,0,4,"5b3641e020fe"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_SP"],"blob":"c94ea649681d","lines":[392,392],"bytes":[18597,18656],"five":[59,1,0,4,"f5c099e088e5"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_WRITABLE"],"blob":"c94ea649681d","lines":[405,405],"bytes":[19375,19447],"five":[72,1,0,3,"d82dee95a33a"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_ENABLE"],"blob":"c94ea649681d","lines":[406,406],"bytes":[19447,19511],"five":[64,1,0,4,"a597665f75ea"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_BASE"],"blob":"c94ea649681d","lines":[407,407],"bytes":[19511,19562],"five":[51,1,0,5,"ca67ec181c83"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_MAX_OFFSET"],"blob":"c94ea649681d","lines":[408,408],"bytes":[19562,19626],"five":[64,1,0,4,"6917c1c134d3"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_IS_64"],"blob":"c94ea649681d","lines":[410,410],"bytes":[19651,19710],"five":[59,1,0,4,"2878da1db99d"]}
{"version":"historical_master","source_commit":"e8e60cd19540","path":"mykernel/include/uapi/asm-generic/pci_regs.h","category":"macro_definition","terms":["PCI_EA_FIELD_MASK"],"blob":"c94ea649681d","lines":[411,411],"bytes":[19710,19777],"five":[67,1,0,3,"8c7b7183f313"]}
```

P93–98 和 P120–126 是头型普通字节的真实文本消费，V2802–2803 标宽度，V516 与 V599 标保存类型。R225–233 标传统 ID、R703–706 标另一命名空间。D91 只在注释，F127 是软件 flags。没有实际硬件读返。Q12 在 R406 有四个 TAB，API 候选少一个 TAB，本件引文逐字回取固定字节。

## A/B 的输入与 264 对逐格原位

每个 A/B 位置分别带整行和原载荷的半开字节及 SHA。共同字段只在两图的各自原件解出相同语义时列一次。DOT 的箭头保留唯一首源，其余来源与两边自己的读取键皆列在原载荷。b 候选是坐标参数。E05 没有模型 e 时，H/L/O 的候选给值仍可在本案材料表查到，未绑定实际坐标。

```jsonl
{"case":"C01","contract":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"A":{"key":"/cases/C01","location":{"line":529,"bytes":[11495,12823],"five":[1328,1,0,0,"b9084a3536fb"],"payload_bytes":[11504,12822],"payload_five":[1318,0,0,0,"bc76a54c2421"]}},"B":{"b":{"node":"C01_in_b","location":{"line":530,"bytes":[13222,13470],"five":[248,1,0,0,"f410daed57b8"],"payload_bytes":[13242,13467],"payload_five":[225,0,0,0,"5f6f58f44dee"]},"input_bytes_le":[64],"offset":null},"hdr":{"node":"C01_in_hdr","location":{"line":531,"bytes":[13470,13697],"five":[227,1,0,0,"71bb06187d39"],"payload_bytes":[13492,13694],"payload_five":[202,0,0,0,"aca6f5ff912a"]},"input_bytes_le":[0],"offset":14},"ID":{"node":"C01_in_ID","location":{"line":532,"bytes":[13697,13925],"five":[228,1,0,0,"1f3a8f984f92"],"payload_bytes":[13718,13922],"payload_five":[204,0,0,0,"a33740afa90b"]},"input_bytes_le":[20],"offset":64},"N":{"node":"C01_in_N","location":{"line":533,"bytes":[13925,14150],"five":[225,1,0,0,"c2244ffcc89e"],"payload_bytes":[13945,14147],"payload_five":[202,0,0,0,"eca601c71480"]},"input_bytes_le":[1],"offset":66},"F":{"node":"C01_in_F","location":{"line":534,"bytes":[14150,14337],"five":[187,1,0,0,"90f376a26a55"],"payload_bytes":[14170,14334],"payload_five":[164,0,0,0,"4fcea2c8b26e"]},"input_bytes_le":null,"offset":68},"H":{"node":"C01_in_H","location":{"line":535,"bytes":[14337,14582],"five":[245,1,0,0,"93bd5b052b7c"],"payload_bytes":[14357,14579],"payload_five":[222,0,0,0,"b39608d0d0bf"]},"input_bytes_le":[2,0,255,192],"offset":68},"L":{"node":"C01_in_L","location":{"line":536,"bytes":[14582,14814],"five":[232,1,0,0,"5bf4e659746b"],"payload_bytes":[14602,14811],"payload_five":[209,0,0,0,"a6921f5b822e"]},"input_bytes_le":[0,0,0,0],"offset":72},"O":{"node":"C01_in_O","location":{"line":537,"bytes":[14814,15046],"five":[232,1,0,0,"ac7b5405c266"],"payload_bytes":[14834,15043],"payload_five":[209,0,0,0,"6bb07357256f"]},"input_bytes_le":[0,0,0,0],"offset":76}}}
{"case":"C02","contract":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"A":{"key":"/cases/C02","location":{"line":530,"bytes":[12823,14209],"five":[1386,1,0,0,"312b7a746252"],"payload_bytes":[12832,14208],"payload_five":[1376,0,0,0,"8ab3f28948ca"]}},"B":{"b":{"node":"C02_in_b","location":{"line":538,"bytes":[15046,15294],"five":[248,1,0,0,"7d44959b1e96"],"payload_bytes":[15066,15291],"payload_five":[225,0,0,0,"9b3adfb62c8c"]},"input_bytes_le":[88],"offset":null},"hdr":{"node":"C02_in_hdr","location":{"line":539,"bytes":[15294,15525],"five":[231,1,0,0,"7278e03e81e1"],"payload_bytes":[15316,15522],"payload_five":[206,0,0,0,"b9d01a8ebf03"]},"input_bytes_le":[129],"offset":14},"ID":{"node":"C02_in_ID","location":{"line":540,"bytes":[15525,15753],"five":[228,1,0,0,"285507e640ad"],"payload_bytes":[15546,15750],"payload_five":[204,0,0,0,"5804eccbe388"]},"input_bytes_le":[20],"offset":88},"N":{"node":"C02_in_N","location":{"line":541,"bytes":[15753,15982],"five":[229,1,0,0,"11368503011e"],"payload_bytes":[15773,15979],"payload_five":[206,0,0,0,"51061d3e68e0"]},"input_bytes_le":[131],"offset":90},"F":{"node":"C02_in_F","location":{"line":542,"bytes":[15982,16229],"five":[247,1,0,0,"deac50e88d3e"],"payload_bytes":[16002,16226],"payload_five":[224,0,0,0,"2a17e95ad50b"]},"input_bytes_le":[18,52,205,171],"offset":92},"H":{"node":"C02_in_H","location":{"line":543,"bytes":[16229,16475],"five":[246,1,0,0,"cc973cad24f4"],"payload_bytes":[16249,16472],"payload_five":[223,0,0,0,"dca849dcae60"]},"input_bytes_le":[83,1,254,128],"offset":96},"L":{"node":"C02_in_L","location":{"line":544,"bytes":[16475,16719],"five":[244,1,0,0,"0f07baa929a3"],"payload_bytes":[16495,16716],"payload_five":[221,0,0,0,"0262ded2cbe2"]},"input_bytes_le":[2,80,52,18],"offset":100},"O":{"node":"C02_in_O","location":{"line":545,"bytes":[16719,16958],"five":[239,1,0,0,"b112e1585c62"],"payload_bytes":[16739,16955],"payload_five":[216,0,0,0,"14b634e7b4eb"]},"input_bytes_le":[252,31,0,0],"offset":104}}}
{"case":"C03","contract":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"A":{"key":"/cases/C03","location":{"line":531,"bytes":[14209,15554],"five":[1345,1,0,0,"2c86a5941812"],"payload_bytes":[14218,15553],"payload_five":[1335,0,0,0,"8f1a09056102"]}},"B":{"b":{"node":"C03_in_b","location":{"line":546,"bytes":[16958,17208],"five":[250,1,0,0,"0c6c2ccf8f31"],"payload_bytes":[16978,17205],"payload_five":[227,0,0,0,"2c9887ede038"]},"input_bytes_le":[120],"offset":null},"hdr":{"node":"C03_in_hdr","location":{"line":547,"bytes":[17208,17439],"five":[231,1,0,0,"f7a7dc3fd4e1"],"payload_bytes":[17230,17436],"payload_five":[206,0,0,0,"b806afa22a24"]},"input_bytes_le":[128],"offset":14},"ID":{"node":"C03_in_ID","location":{"line":548,"bytes":[17439,17668],"five":[229,1,0,0,"d45caf6efb48"],"payload_bytes":[17460,17665],"payload_five":[205,0,0,0,"4a3e937ae976"]},"input_bytes_le":[20],"offset":120},"N":{"node":"C03_in_N","location":{"line":549,"bytes":[17668,17896],"five":[228,1,0,0,"98ffbddc9549"],"payload_bytes":[17688,17893],"payload_five":[205,0,0,0,"71e91c794eaf"]},"input_bytes_le":[63],"offset":122},"F":{"node":"C03_in_F","location":{"line":550,"bytes":[17896,18084],"five":[188,1,0,0,"8e2084a9699c"],"payload_bytes":[17916,18081],"payload_five":[165,0,0,0,"118e3bdb499c"]},"input_bytes_le":null,"offset":124},"H":{"node":"C03_in_H","location":{"line":551,"bytes":[18084,18331],"five":[247,1,0,0,"588c2acef2af"],"payload_bytes":[18104,18328],"payload_five":[224,0,0,0,"802c407000ed"]},"input_bytes_le":[100,2,253,64],"offset":124},"L":{"node":"C03_in_L","location":{"line":552,"bytes":[18331,18569],"five":[238,1,0,0,"cac933b8d67c"],"payload_bytes":[18351,18566],"payload_five":[215,0,0,0,"3a4f34073cf9"]},"input_bytes_le":[3,0,3,0],"offset":128},"O":{"node":"C03_in_O","location":{"line":553,"bytes":[18569,18806],"five":[237,1,0,0,"61779774a677"],"payload_bytes":[18589,18803],"payload_five":[214,0,0,0,"e9f93a0145ca"]},"input_bytes_le":[192,0,0,0],"offset":132}}}
{"case":"C04","contract":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"A":{"key":"/cases/C04","location":{"line":532,"bytes":[15554,16938],"five":[1384,1,0,0,"135c10747dce"],"payload_bytes":[15563,16937],"payload_five":[1374,0,0,0,"06b704edd7a7"]}},"B":{"b":{"node":"C04_in_b","location":{"line":554,"bytes":[18806,19056],"five":[250,1,0,0,"05bd66b60a86"],"payload_bytes":[18826,19053],"payload_five":[227,0,0,0,"75bc6f023ef0"]},"input_bytes_le":[176],"offset":null},"hdr":{"node":"C04_in_hdr","location":{"line":555,"bytes":[19056,19283],"five":[227,1,0,0,"463be723627d"],"payload_bytes":[19078,19280],"payload_five":[202,0,0,0,"ce770a103fcd"]},"input_bytes_le":[1],"offset":14},"ID":{"node":"C04_in_ID","location":{"line":556,"bytes":[19283,19512],"five":[229,1,0,0,"b1a8db3f382e"],"payload_bytes":[19304,19509],"payload_five":[205,0,0,0,"549be38fa40b"]},"input_bytes_le":[20],"offset":176},"N":{"node":"C04_in_N","location":{"line":557,"bytes":[19512,19742],"five":[230,1,0,0,"b1af4c2811c2"],"payload_bytes":[19532,19739],"payload_five":[207,0,0,0,"03c8225084b0"]},"input_bytes_le":[193],"offset":178},"F":{"node":"C04_in_F","location":{"line":558,"bytes":[19742,19986],"five":[244,1,0,0,"ad2352ef5316"],"payload_bytes":[19762,19983],"payload_five":[221,0,0,0,"9b1a6f0fe5bc"]},"input_bytes_le":[4,69,32,16],"offset":180},"H":{"node":"C04_in_H","location":{"line":559,"bytes":[19986,20234],"five":[248,1,0,0,"4cac52388f97"],"payload_bytes":[20006,20231],"payload_five":[225,0,0,0,"b2b68fa1a483"]},"input_bytes_le":[127,3,252,128],"offset":184},"L":{"node":"C04_in_L","location":{"line":560,"bytes":[20234,20472],"five":[238,1,0,0,"2dc1491ece66"],"payload_bytes":[20254,20469],"payload_five":[215,0,0,0,"8f97b21ad577"]},"input_bytes_le":[0,0,4,0],"offset":188},"O":{"node":"C04_in_O","location":{"line":561,"bytes":[20472,20707],"five":[235,1,0,0,"acdcdfd8ec74"],"payload_bytes":[20492,20704],"payload_five":[212,0,0,0,"99fca357369c"]},"input_bytes_le":[3,1,0,0],"offset":192}}}
{"case":"C05","contract":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"A":{"key":"/cases/C05","location":{"line":533,"bytes":[16938,18273],"five":[1335,1,0,0,"11b92a203f40"],"payload_bytes":[16947,18272],"payload_five":[1325,0,0,0,"146820fde982"]}},"B":{"b":{"node":"C05_in_b","location":{"line":562,"bytes":[20707,20955],"five":[248,1,0,0,"559e2e0b2188"],"payload_bytes":[20727,20952],"payload_five":[225,0,0,0,"17c5053d52fe"]},"input_bytes_le":[64],"offset":null},"hdr":{"node":"C05_in_hdr","location":{"line":563,"bytes":[20955,21182],"five":[227,1,0,0,"f499d0b822e6"],"payload_bytes":[20977,21179],"payload_five":[202,0,0,0,"9827cce8eb9b"]},"input_bytes_le":[0],"offset":14},"ID":{"node":"C05_in_ID","location":{"line":564,"bytes":[21182,21410],"five":[228,1,0,0,"54bb7fad9bb5"],"payload_bytes":[21203,21407],"payload_five":[204,0,0,0,"31930aeb5b7d"]},"input_bytes_le":[20],"offset":64},"N":{"node":"C05_in_N","location":{"line":565,"bytes":[21410,21635],"five":[225,1,0,0,"a787b47f5bd6"],"payload_bytes":[21430,21632],"payload_five":[202,0,0,0,"0b2061eaab39"]},"input_bytes_le":[1],"offset":66},"F":{"node":"C05_in_F","location":{"line":566,"bytes":[21635,21822],"five":[187,1,0,0,"d57ce19dda6d"],"payload_bytes":[21655,21819],"payload_five":[164,0,0,0,"253b64e83b89"]},"input_bytes_le":null,"offset":68},"H":{"node":"C05_in_H","location":{"line":567,"bytes":[21822,22067],"five":[245,1,0,0,"b529efc42e1e"],"payload_bytes":[21842,22064],"payload_five":[222,0,0,0,"82324a0b575e"]},"input_bytes_le":[130,4,8,192],"offset":68},"L":{"node":"C05_in_L","location":{"line":568,"bytes":[22067,22304],"five":[237,1,0,0,"cd044f1dd3c4"],"payload_bytes":[22087,22301],"payload_five":[214,0,0,0,"7fb63d1b3091"]},"input_bytes_le":[1,0,5,0],"offset":72},"O":{"node":"C05_in_O","location":{"line":569,"bytes":[22304,22539],"five":[235,1,0,0,"eb20a5f2e069"],"payload_bytes":[22324,22536],"payload_five":[212,0,0,0,"6d46e1ea72ee"]},"input_bytes_le":[66,1,0,0],"offset":76}}}
{"case":"C06","contract":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"A":{"key":"/cases/C06","location":{"line":534,"bytes":[18273,19650],"five":[1377,1,0,0,"b81531e94211"],"payload_bytes":[18282,19649],"payload_five":[1367,0,0,0,"5a17145562fb"]}},"B":{"b":{"node":"C06_in_b","location":{"line":570,"bytes":[22539,22787],"five":[248,1,0,0,"ff6afe50fd22"],"payload_bytes":[22559,22784],"payload_five":[225,0,0,0,"91499968d96f"]},"input_bytes_le":[88],"offset":null},"hdr":{"node":"C06_in_hdr","location":{"line":571,"bytes":[22787,23018],"five":[231,1,0,0,"9307565f3b20"],"payload_bytes":[22809,23015],"payload_five":[206,0,0,0,"4c2f15868860"]},"input_bytes_le":[129],"offset":14},"ID":{"node":"C06_in_ID","location":{"line":572,"bytes":[23018,23246],"five":[228,1,0,0,"4a5cc5f931d0"],"payload_bytes":[23039,23243],"payload_five":[204,0,0,0,"221f1f68a229"]},"input_bytes_le":[20],"offset":88},"N":{"node":"C06_in_N","location":{"line":573,"bytes":[23246,23475],"five":[229,1,0,0,"2af7282f8f00"],"payload_bytes":[23266,23472],"payload_five":[206,0,0,0,"7150188736cb"]},"input_bytes_le":[131],"offset":90},"F":{"node":"C06_in_F","location":{"line":574,"bytes":[23475,23718],"five":[243,1,0,0,"deafdf6ccb0e"],"payload_bytes":[23495,23715],"payload_five":[220,0,0,0,"35d82f9aa4a6"]},"input_bytes_le":[6,71,32,16],"offset":92},"H":{"node":"C06_in_H","location":{"line":575,"bytes":[23718,23957],"five":[239,1,0,0,"cb7b4781ede8"],"payload_bytes":[23738,23954],"payload_five":[216,0,0,0,"358c171e4e5f"]},"input_bytes_le":[147,5,7,0],"offset":96},"L":{"node":"C06_in_L","location":{"line":576,"bytes":[23957,24195],"five":[238,1,0,0,"ac2a991dec6e"],"payload_bytes":[23977,24192],"payload_five":[215,0,0,0,"dedee41d0a53"]},"input_bytes_le":[2,0,6,0],"offset":100},"O":{"node":"C06_in_O","location":{"line":577,"bytes":[24195,24432],"five":[237,1,0,0,"49391518d678"],"payload_bytes":[24215,24429],"payload_five":[214,0,0,0,"de953c01639d"]},"input_bytes_le":[129,1,0,0],"offset":104}}}
{"case":"C07","contract":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"A":{"key":"/cases/C07","location":{"line":535,"bytes":[19650,21006],"five":[1356,1,0,0,"e8dad5775153"],"payload_bytes":[19659,21005],"payload_five":[1346,0,0,0,"078c19ca3157"]}},"B":{"b":{"node":"C07_in_b","location":{"line":578,"bytes":[24432,24682],"five":[250,1,0,0,"42d97b15e9d0"],"payload_bytes":[24452,24679],"payload_five":[227,0,0,0,"06fc4f4d64f2"]},"input_bytes_le":[120],"offset":null},"hdr":{"node":"C07_in_hdr","location":{"line":579,"bytes":[24682,24913],"five":[231,1,0,0,"9f474b2a7008"],"payload_bytes":[24704,24910],"payload_five":[206,0,0,0,"2310c9eac648"]},"input_bytes_le":[128],"offset":14},"ID":{"node":"C07_in_ID","location":{"line":580,"bytes":[24913,25142],"five":[229,1,0,0,"54f48fb521a4"],"payload_bytes":[24934,25139],"payload_five":[205,0,0,0,"75213c5f955f"]},"input_bytes_le":[20],"offset":120},"N":{"node":"C07_in_N","location":{"line":581,"bytes":[25142,25370],"five":[228,1,0,0,"42f82ccb4ed8"],"payload_bytes":[25162,25367],"payload_five":[205,0,0,0,"6348992ed272"]},"input_bytes_le":[63],"offset":122},"F":{"node":"C07_in_F","location":{"line":582,"bytes":[25370,25558],"five":[188,1,0,0,"f18b8a1616b8"],"payload_bytes":[25390,25555],"payload_five":[165,0,0,0,"fe12885cad29"]},"input_bytes_le":null,"offset":124},"H":{"node":"C07_in_H","location":{"line":583,"bytes":[25558,25804],"five":[246,1,0,0,"685c3ec208b8"],"payload_bytes":[25578,25801],"payload_five":[223,0,0,0,"c907a70a3fc1"]},"input_bytes_le":[228,6,6,192],"offset":124},"L":{"node":"C07_in_L","location":{"line":584,"bytes":[25804,26054],"five":[250,1,0,0,"2d32c8803179"],"payload_bytes":[25824,26051],"payload_five":[227,0,0,0,"f5a7276f09b0"]},"input_bytes_le":[254,255,255,255],"offset":128},"O":{"node":"C07_in_O","location":{"line":585,"bytes":[26054,26304],"five":[250,1,0,0,"b4e081c106ec"],"payload_bytes":[26074,26301],"payload_five":[227,0,0,0,"af678ecf44b0"]},"input_bytes_le":[243,255,255,255],"offset":132}}}
{"case":"C08","contract":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"A":{"key":"/cases/C08","location":{"line":536,"bytes":[21006,22401],"five":[1395,1,0,0,"ded07c6573c1"],"payload_bytes":[21015,22400],"payload_five":[1385,0,0,0,"c8629959dd82"]}},"B":{"b":{"node":"C08_in_b","location":{"line":586,"bytes":[26304,26554],"five":[250,1,0,0,"cf5f01cf28b7"],"payload_bytes":[26324,26551],"payload_five":[227,0,0,0,"0b82d292014a"]},"input_bytes_le":[176],"offset":null},"hdr":{"node":"C08_in_hdr","location":{"line":587,"bytes":[26554,26781],"five":[227,1,0,0,"76daf1cfe95e"],"payload_bytes":[26576,26778],"payload_five":[202,0,0,0,"27ca6b563f88"]},"input_bytes_le":[1],"offset":14},"ID":{"node":"C08_in_ID","location":{"line":588,"bytes":[26781,27010],"five":[229,1,0,0,"cbbbbbd38850"],"payload_bytes":[26802,27007],"payload_five":[205,0,0,0,"bbcce726ef10"]},"input_bytes_le":[20],"offset":176},"N":{"node":"C08_in_N","location":{"line":589,"bytes":[27010,27240],"five":[230,1,0,0,"bd2c72edf153"],"payload_bytes":[27030,27237],"payload_five":[207,0,0,0,"c4687b0385cd"]},"input_bytes_le":[193],"offset":178},"F":{"node":"C08_in_F","location":{"line":590,"bytes":[27240,27484],"five":[244,1,0,0,"a862380651ea"],"payload_bytes":[27260,27481],"payload_five":[221,0,0,0,"4844a4fb96e1"]},"input_bytes_le":[8,73,32,16],"offset":180},"H":{"node":"C08_in_H","location":{"line":591,"bytes":[27484,27730],"five":[246,1,0,0,"67abd940a811"],"payload_bytes":[27504,27727],"payload_five":[223,0,0,0,"4f1c26a09b60"]},"input_bytes_le":[255,7,5,128],"offset":184},"L":{"node":"C08_in_L","location":{"line":592,"bytes":[27730,27974],"five":[244,1,0,0,"e3ca087eab8c"],"payload_bytes":[27750,27971],"payload_five":[221,0,0,0,"34bf8c16a0d2"]},"input_bytes_le":[1,0,0,128],"offset":188},"O":{"node":"C08_in_O","location":{"line":593,"bytes":[27974,28224],"five":[250,1,0,0,"ec8852ea2c5f"],"payload_bytes":[27994,28221],"payload_five":[227,0,0,0,"759cb3c2ea42"]},"input_bytes_le":[254,255,255,127],"offset":192}}}
{"case":"C09","contract":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"A":{"key":"/cases/C09","location":{"line":537,"bytes":[22401,23736],"five":[1335,1,0,0,"7941418edcf7"],"payload_bytes":[22410,23735],"payload_five":[1325,0,0,0,"6a45268ebce2"]}},"B":{"b":{"node":"C09_in_b","location":{"line":594,"bytes":[28224,28472],"five":[248,1,0,0,"2c0fc31c26dc"],"payload_bytes":[28244,28469],"payload_five":[225,0,0,0,"9ad172632ee8"]},"input_bytes_le":[64],"offset":null},"hdr":{"node":"C09_in_hdr","location":{"line":595,"bytes":[28472,28699],"five":[227,1,0,0,"e3298cb0ab37"],"payload_bytes":[28494,28696],"payload_five":[202,0,0,0,"2e7ead588416"]},"input_bytes_le":[0],"offset":14},"ID":{"node":"C09_in_ID","location":{"line":596,"bytes":[28699,28927],"five":[228,1,0,0,"df0ae6762bed"],"payload_bytes":[28720,28924],"payload_five":[204,0,0,0,"4297d0fd5542"]},"input_bytes_le":[20],"offset":64},"N":{"node":"C09_in_N","location":{"line":597,"bytes":[28927,29152],"five":[225,1,0,0,"90d58607407a"],"payload_bytes":[28947,29149],"payload_five":[202,0,0,0,"7b87355fdbd5"]},"input_bytes_le":[1],"offset":66},"F":{"node":"C09_in_F","location":{"line":598,"bytes":[29152,29339],"five":[187,1,0,0,"4af3af07886a"],"payload_bytes":[29172,29336],"payload_five":[164,0,0,0,"616685d44ac0"]},"input_bytes_le":null,"offset":68},"H":{"node":"C09_in_H","location":{"line":599,"bytes":[29339,29582],"five":[243,1,0,0,"a20f8a6926a6"],"payload_bytes":[29359,29579],"payload_five":[220,0,0,0,"e80a5fcde076"]},"input_bytes_le":[18,8,4,64],"offset":68},"L":{"node":"C09_in_L","location":{"line":600,"bytes":[29582,29819],"five":[237,1,0,0,"80c823d658d5"],"payload_bytes":[29602,29816],"payload_five":[214,0,0,0,"009aa2c491cb"]},"input_bytes_le":[1,0,9,0],"offset":72},"O":{"node":"C09_in_O","location":{"line":601,"bytes":[29819,30054],"five":[235,1,0,0,"80118c73cb83"],"payload_bytes":[29839,30051],"payload_five":[212,0,0,0,"abd50ed81796"]},"input_bytes_le":[66,2,0,0],"offset":76}}}
{"case":"C10","contract":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"A":{"key":"/cases/C10","location":{"line":538,"bytes":[23736,25117],"five":[1381,1,0,0,"dbc97e85f798"],"payload_bytes":[23745,25116],"payload_five":[1371,0,0,0,"8d49ad2aed9d"]}},"B":{"b":{"node":"C10_in_b","location":{"line":602,"bytes":[30054,30302],"five":[248,1,0,0,"b07f32f9cb5a"],"payload_bytes":[30074,30299],"payload_five":[225,0,0,0,"4ad59e0e9000"]},"input_bytes_le":[88],"offset":null},"hdr":{"node":"C10_in_hdr","location":{"line":603,"bytes":[30302,30533],"five":[231,1,0,0,"4c5f7362b984"],"payload_bytes":[30324,30530],"payload_five":[206,0,0,0,"2fb01e7d4ad2"]},"input_bytes_le":[129],"offset":14},"ID":{"node":"C10_in_ID","location":{"line":604,"bytes":[30533,30761],"five":[228,1,0,0,"7df7f712c359"],"payload_bytes":[30554,30758],"payload_five":[204,0,0,0,"ab53c28c3c44"]},"input_bytes_le":[20],"offset":88},"N":{"node":"C10_in_N","location":{"line":605,"bytes":[30761,30990],"five":[229,1,0,0,"52aee039cdf0"],"payload_bytes":[30781,30987],"payload_five":[206,0,0,0,"a1d4e72d5fd6"]},"input_bytes_le":[131],"offset":90},"F":{"node":"C10_in_F","location":{"line":606,"bytes":[30990,31234],"five":[244,1,0,0,"392b0492eba6"],"payload_bytes":[31010,31231],"payload_five":[221,0,0,0,"c8b69ec30a1f"]},"input_bytes_le":[10,75,32,16],"offset":92},"H":{"node":"C10_in_H","location":{"line":607,"bytes":[31234,31480],"five":[246,1,0,0,"6db14880d48c"],"payload_bytes":[31254,31477],"payload_five":[223,0,0,0,"00126350b870"]},"input_bytes_le":[35,252,3,128],"offset":96},"L":{"node":"C10_in_L","location":{"line":608,"bytes":[31480,31719],"five":[239,1,0,0,"f5f87436100c"],"payload_bytes":[31500,31716],"payload_five":[216,0,0,0,"9c7b0ad866eb"]},"input_bytes_le":[2,0,10,0],"offset":100},"O":{"node":"C10_in_O","location":{"line":609,"bytes":[31719,31956],"five":[237,1,0,0,"b24f73ce3947"],"payload_bytes":[31739,31953],"payload_five":[214,0,0,0,"e63c878200b1"]},"input_bytes_le":[129,2,0,0],"offset":104}}}
{"case":"C11","contract":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"A":{"key":"/cases/C11","location":{"line":539,"bytes":[25117,26462],"five":[1345,1,0,0,"6962ed518818"],"payload_bytes":[25126,26461],"payload_five":[1335,0,0,0,"a4523e2518ca"]}},"B":{"b":{"node":"C11_in_b","location":{"line":610,"bytes":[31956,32206],"five":[250,1,0,0,"cea410001eed"],"payload_bytes":[31976,32203],"payload_five":[227,0,0,0,"66d17b35c8e7"]},"input_bytes_le":[120],"offset":null},"hdr":{"node":"C11_in_hdr","location":{"line":611,"bytes":[32206,32437],"five":[231,1,0,0,"dce7c1aa5008"],"payload_bytes":[32228,32434],"payload_five":[206,0,0,0,"f3480591f10b"]},"input_bytes_le":[128],"offset":14},"ID":{"node":"C11_in_ID","location":{"line":612,"bytes":[32437,32666],"five":[229,1,0,0,"ff275b332aa6"],"payload_bytes":[32458,32663],"payload_five":[205,0,0,0,"79c29469d8ae"]},"input_bytes_le":[20],"offset":120},"N":{"node":"C11_in_N","location":{"line":613,"bytes":[32666,32894],"five":[228,1,0,0,"d6d61c950bee"],"payload_bytes":[32686,32891],"payload_five":[205,0,0,0,"a7f68c846a11"]},"input_bytes_le":[63],"offset":122},"F":{"node":"C11_in_F","location":{"line":614,"bytes":[32894,33082],"five":[188,1,0,0,"a9c07f38d508"],"payload_bytes":[32914,33079],"payload_five":[165,0,0,0,"78c23015ba74"]},"input_bytes_le":null,"offset":124},"H":{"node":"C11_in_H","location":{"line":615,"bytes":[33082,33329],"five":[247,1,0,0,"e5218f841959"],"payload_bytes":[33102,33326],"payload_five":[224,0,0,0,"6968656dc38b"]},"input_bytes_le":[52,253,2,192],"offset":124},"L":{"node":"C11_in_L","location":{"line":616,"bytes":[33329,33568],"five":[239,1,0,0,"d6964b76f752"],"payload_bytes":[33349,33565],"payload_five":[216,0,0,0,"a5471a8d794e"]},"input_bytes_le":[3,0,11,0],"offset":128},"O":{"node":"C11_in_O","location":{"line":617,"bytes":[33568,33805],"five":[237,1,0,0,"2a85133fcd24"],"payload_bytes":[33588,33802],"payload_five":[214,0,0,0,"b75f046b4687"]},"input_bytes_le":[192,2,0,0],"offset":132}}}
{"case":"C12","contract":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"A":{"key":"/cases/C12","location":{"line":540,"bytes":[26462,27842],"five":[1380,1,0,0,"a58740b93fee"],"payload_bytes":[26471,27841],"payload_five":[1370,0,0,0,"1b9a4f9a446c"]}},"B":{"b":{"node":"C12_in_b","location":{"line":618,"bytes":[33805,34055],"five":[250,1,0,0,"522aba92371c"],"payload_bytes":[33825,34052],"payload_five":[227,0,0,0,"c1f0bf5ab78c"]},"input_bytes_le":[176],"offset":null},"hdr":{"node":"C12_in_hdr","location":{"line":619,"bytes":[34055,34282],"five":[227,1,0,0,"610223731550"],"payload_bytes":[34077,34279],"payload_five":[202,0,0,0,"4f4e20f42ffb"]},"input_bytes_le":[1],"offset":14},"ID":{"node":"C12_in_ID","location":{"line":620,"bytes":[34282,34511],"five":[229,1,0,0,"51b5c6898e47"],"payload_bytes":[34303,34508],"payload_five":[205,0,0,0,"bf348e94a039"]},"input_bytes_le":[20],"offset":176},"N":{"node":"C12_in_N","location":{"line":621,"bytes":[34511,34741],"five":[230,1,0,0,"891c706ba566"],"payload_bytes":[34531,34738],"payload_five":[207,0,0,0,"fdcd5999f2f9"]},"input_bytes_le":[193],"offset":178},"F":{"node":"C12_in_F","location":{"line":622,"bytes":[34741,34986],"five":[245,1,0,0,"a60423e9c5a3"],"payload_bytes":[34761,34983],"payload_five":[222,0,0,0,"86d7489b9d27"]},"input_bytes_le":[12,77,32,16],"offset":180},"H":{"node":"C12_in_H","location":{"line":623,"bytes":[34986,35227],"five":[241,1,0,0,"084a5035093b"],"payload_bytes":[35006,35224],"payload_five":[218,0,0,0,"f09c7c8241e4"]},"input_bytes_le":[79,254,1,0],"offset":184},"L":{"node":"C12_in_L","location":{"line":624,"bytes":[35227,35466],"five":[239,1,0,0,"7eff66b45f2b"],"payload_bytes":[35247,35463],"payload_five":[216,0,0,0,"a14812c8c1fc"]},"input_bytes_le":[0,0,12,0],"offset":188},"O":{"node":"C12_in_O","location":{"line":625,"bytes":[35466,35701],"five":[235,1,0,0,"cebee60ef3c6"],"payload_bytes":[35486,35698],"payload_five":[212,0,0,0,"db343232c51f"]},"input_bytes_le":[3,3,0,0],"offset":192}}}
{"case":"C13","contract":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"A":{"key":"/cases/C13","location":{"line":541,"bytes":[27842,29177],"five":[1335,1,0,0,"ed0db880ac65"],"payload_bytes":[27851,29176],"payload_five":[1325,0,0,0,"758722f26d85"]}},"B":{"b":{"node":"C13_in_b","location":{"line":626,"bytes":[35701,35949],"five":[248,1,0,0,"923470364b65"],"payload_bytes":[35721,35946],"payload_five":[225,0,0,0,"7a4874d6a789"]},"input_bytes_le":[64],"offset":null},"hdr":{"node":"C13_in_hdr","location":{"line":627,"bytes":[35949,36176],"five":[227,1,0,0,"e77fb32c708a"],"payload_bytes":[35971,36173],"payload_five":[202,0,0,0,"bbd2a73ef61d"]},"input_bytes_le":[1],"offset":14},"ID":{"node":"C13_in_ID","location":{"line":628,"bytes":[36176,36404],"five":[228,1,0,0,"5bebde4ee7ac"],"payload_bytes":[36197,36401],"payload_five":[204,0,0,0,"8793ec6aab8a"]},"input_bytes_le":[20],"offset":64},"N":{"node":"C13_in_N","location":{"line":629,"bytes":[36404,36629],"five":[225,1,0,0,"fc5bb136650b"],"payload_bytes":[36424,36626],"payload_five":[202,0,0,0,"6b6d44f580f3"]},"input_bytes_le":[1],"offset":66},"F":{"node":"C13_in_F","location":{"line":630,"bytes":[36629,36816],"five":[187,1,0,0,"7edce83ac7f4"],"payload_bytes":[36649,36813],"payload_five":[164,0,0,0,"8d47469a7dea"]},"input_bytes_le":null,"offset":68},"H":{"node":"C13_in_H","location":{"line":631,"bytes":[36816,37063],"five":[247,1,0,0,"cdc23c81817a"],"payload_bytes":[36836,37060],"payload_five":[224,0,0,0,"94cd273d9cbf"]},"input_bytes_le":[162,255,0,192],"offset":72},"L":{"node":"C13_in_L","location":{"line":632,"bytes":[37063,37301],"five":[238,1,0,0,"087713754745"],"payload_bytes":[37083,37298],"payload_five":[215,0,0,0,"d457972097c4"]},"input_bytes_le":[1,0,13,0],"offset":76},"O":{"node":"C13_in_O","location":{"line":633,"bytes":[37301,37536],"five":[235,1,0,0,"47ebdca4a4c8"],"payload_bytes":[37321,37533],"payload_five":[212,0,0,0,"ca02e73edea4"]},"input_bytes_le":[66,3,0,0],"offset":80}}}
{"case":"C14","contract":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"A":{"key":"/cases/C14","location":{"line":542,"bytes":[29177,30517],"five":[1340,1,0,0,"3e8e87f4c6be"],"payload_bytes":[29186,30516],"payload_five":[1330,0,0,0,"9070a7e99f5b"]}},"B":{"b":{"node":"C14_in_b","location":{"line":634,"bytes":[37536,37784],"five":[248,1,0,0,"d9ab349f301f"],"payload_bytes":[37556,37781],"payload_five":[225,0,0,0,"0b496eca5cff"]},"input_bytes_le":[88],"offset":null},"hdr":{"node":"C14_in_hdr","location":{"line":635,"bytes":[37784,38015],"five":[231,1,0,0,"fa8087d6800b"],"payload_bytes":[37806,38012],"payload_five":[206,0,0,0,"0799dd3fbcfa"]},"input_bytes_le":[129],"offset":14},"ID":{"node":"C14_in_ID","location":{"line":636,"bytes":[38015,38243],"five":[228,1,0,0,"2183811e0be1"],"payload_bytes":[38036,38240],"payload_five":[204,0,0,0,"1def2d8a8b09"]},"input_bytes_le":[20],"offset":88},"N":{"node":"C14_in_N","location":{"line":637,"bytes":[38243,38472],"five":[229,1,0,0,"016e0515dd1f"],"payload_bytes":[38263,38469],"payload_five":[206,0,0,0,"6d400749b62e"]},"input_bytes_le":[131],"offset":90},"F":{"node":"C14_in_F","location":{"line":638,"bytes":[38472,38716],"five":[244,1,0,0,"eb6969794475"],"payload_bytes":[38492,38713],"payload_five":[221,0,0,0,"cb6d2312b8d3"]},"input_bytes_le":[14,79,32,16],"offset":92},"H":{"node":"C14_in_H","location":{"line":639,"bytes":[38716,38903],"five":[187,1,0,0,"7a80e5a6be23"],"payload_bytes":[38736,38900],"payload_five":[164,0,0,0,"5369e694caef"]},"input_bytes_le":null,"offset":96},"L":{"node":"C14_in_L","location":{"line":640,"bytes":[38903,39142],"five":[239,1,0,0,"d81a159e8698"],"payload_bytes":[38923,39139],"payload_five":[216,0,0,0,"2895b74164e9"]},"input_bytes_le":[2,0,14,0],"offset":100},"O":{"node":"C14_in_O","location":{"line":641,"bytes":[39142,39379],"five":[237,1,0,0,"983d839cf681"],"payload_bytes":[39162,39376],"payload_five":[214,0,0,0,"17b9f7ec4437"]},"input_bytes_le":[129,3,0,0],"offset":104}}}
{"case":"C15","contract":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"A":{"key":"/cases/C15","location":{"line":543,"bytes":[30517,31825],"five":[1308,1,0,0,"99cb74fe030f"],"payload_bytes":[30526,31824],"payload_five":[1298,0,0,0,"c4e179071602"]}},"B":{"b":{"node":"C15_in_b","location":{"line":642,"bytes":[39379,39629],"five":[250,1,0,0,"ec0b10ec955a"],"payload_bytes":[39399,39626],"payload_five":[227,0,0,0,"4c0751ba0328"]},"input_bytes_le":[120],"offset":null},"hdr":{"node":"C15_in_hdr","location":{"line":643,"bytes":[39629,39860],"five":[231,1,0,0,"abda4224a448"],"payload_bytes":[39651,39857],"payload_five":[206,0,0,0,"d62031ca0afc"]},"input_bytes_le":[128],"offset":14},"ID":{"node":"C15_in_ID","location":{"line":644,"bytes":[39860,40089],"five":[229,1,0,0,"f34bc02db8dd"],"payload_bytes":[39881,40086],"payload_five":[205,0,0,0,"4cec3a60a042"]},"input_bytes_le":[20],"offset":120},"N":{"node":"C15_in_N","location":{"line":645,"bytes":[40089,40317],"five":[228,1,0,0,"a8a76855e338"],"payload_bytes":[40109,40314],"payload_five":[205,0,0,0,"ef5d7d4c71c3"]},"input_bytes_le":[63],"offset":122},"F":{"node":"C15_in_F","location":{"line":646,"bytes":[40317,40505],"five":[188,1,0,0,"8988558e5c85"],"payload_bytes":[40337,40502],"payload_five":[165,0,0,0,"90ead007dc63"]},"input_bytes_le":null,"offset":124},"H":{"node":"C15_in_H","location":{"line":647,"bytes":[40505,40752],"five":[247,1,0,0,"77e8e7615747"],"payload_bytes":[40525,40749],"payload_five":[224,0,0,0,"ff47ca1caf67"]},"input_bytes_le":[196,1,254,64],"offset":124},"L":{"node":"C15_in_L","location":{"line":648,"bytes":[40752,40940],"five":[188,1,0,0,"b94fe2c2d8b0"],"payload_bytes":[40772,40937],"payload_five":[165,0,0,0,"d718e34c7c0b"]},"input_bytes_le":null,"offset":128},"O":{"node":"C15_in_O","location":{"line":649,"bytes":[40940,41177],"five":[237,1,0,0,"88110bed10be"],"payload_bytes":[40960,41174],"payload_five":[214,0,0,0,"f4a9f18ef3f0"]},"input_bytes_le":[192,3,0,0],"offset":132}}}
{"case":"C16","contract":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"A":{"key":"/cases/C16","location":{"line":544,"bytes":[31825,33176],"five":[1351,1,0,0,"732da747ae54"],"payload_bytes":[31834,33175],"payload_five":[1341,0,0,0,"db26d1516517"]}},"B":{"b":{"node":"C16_in_b","location":{"line":650,"bytes":[41177,41427],"five":[250,1,0,0,"5383f4636c62"],"payload_bytes":[41197,41424],"payload_five":[227,0,0,0,"a9241a1a8487"]},"input_bytes_le":[176],"offset":null},"hdr":{"node":"C16_in_hdr","location":{"line":651,"bytes":[41427,41654],"five":[227,1,0,0,"317e52edf781"],"payload_bytes":[41449,41651],"payload_five":[202,0,0,0,"e4381cfe0397"]},"input_bytes_le":[1],"offset":14},"ID":{"node":"C16_in_ID","location":{"line":652,"bytes":[41654,41883],"five":[229,1,0,0,"130da5f61275"],"payload_bytes":[41675,41880],"payload_five":[205,0,0,0,"8cd5393db218"]},"input_bytes_le":[20],"offset":176},"N":{"node":"C16_in_N","location":{"line":653,"bytes":[41883,42113],"five":[230,1,0,0,"6ae9b3d0b894"],"payload_bytes":[41903,42110],"payload_five":[207,0,0,0,"725899fdf924"]},"input_bytes_le":[193],"offset":178},"F":{"node":"C16_in_F","location":{"line":654,"bytes":[42113,42358],"five":[245,1,0,0,"27940171c3ba"],"payload_bytes":[42133,42355],"payload_five":[222,0,0,0,"40f7c3cf19a0"]},"input_bytes_le":[16,81,32,16],"offset":180},"H":{"node":"C16_in_H","location":{"line":655,"bytes":[42358,42606],"five":[248,1,0,0,"c1896d4702c1"],"payload_bytes":[42378,42603],"payload_five":[225,0,0,0,"7e4cf4dc55e1"]},"input_bytes_le":[223,2,253,128],"offset":184},"L":{"node":"C16_in_L","location":{"line":656,"bytes":[42606,42846],"five":[240,1,0,0,"6240380115ea"],"payload_bytes":[42626,42843],"payload_five":[217,0,0,0,"fa150b4570af"]},"input_bytes_le":[0,0,16,0],"offset":188},"O":{"node":"C16_in_O","location":{"line":657,"bytes":[42846,43034],"five":[188,1,0,0,"7f165b76d1c9"],"payload_bytes":[42866,43031],"payload_five":[165,0,0,0,"3759472ed551"]},"input_bytes_le":null,"offset":192}}}
{"case":"C17","contract":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"A":{"key":"/cases/C17","location":{"line":545,"bytes":[33176,34563],"five":[1387,1,0,0,"4740d590e8c1"],"payload_bytes":[33185,34562],"payload_five":[1377,0,0,0,"fb1f5a115fa9"]}},"B":{"b":{"node":"C17_in_b","location":{"line":658,"bytes":[43034,43282],"five":[248,1,0,0,"820db99df6ad"],"payload_bytes":[43054,43279],"payload_five":[225,0,0,0,"b5861b505e66"]},"input_bytes_le":[64],"offset":null},"hdr":{"node":"C17_in_hdr","location":{"line":659,"bytes":[43282,43513],"five":[231,1,0,0,"1b82bef557fa"],"payload_bytes":[43304,43510],"payload_five":[206,0,0,0,"c290b569cc94"]},"input_bytes_le":[129],"offset":14},"ID":{"node":"C17_in_ID","location":{"line":660,"bytes":[43513,43741],"five":[228,1,0,0,"83dcc3f8009e"],"payload_bytes":[43534,43738],"payload_five":[204,0,0,0,"dafcf5a51d7a"]},"input_bytes_le":[20],"offset":64},"N":{"node":"C17_in_N","location":{"line":661,"bytes":[43741,43970],"five":[229,1,0,0,"fe5c867b2fdb"],"payload_bytes":[43761,43967],"payload_five":[206,0,0,0,"69a8c78015d7"]},"input_bytes_le":[192],"offset":66},"F":{"node":"C17_in_F","location":{"line":662,"bytes":[43970,44214],"five":[244,1,0,0,"b0befb6fb05b"],"payload_bytes":[43990,44211],"payload_five":[221,0,0,0,"15f3687f09bc"]},"input_bytes_le":[17,82,32,16],"offset":68},"H":{"node":"C17_in_H","location":{"line":663,"bytes":[44214,44463],"five":[249,1,0,0,"a3249647c86e"],"payload_bytes":[44234,44460],"payload_five":[226,0,0,0,"7fef27b1d429"]},"input_bytes_le":[242,3,252,192],"offset":null},"L":{"node":"C17_in_L","location":{"line":664,"bytes":[44463,44704],"five":[241,1,0,0,"d86c5123340f"],"payload_bytes":[44483,44701],"payload_five":[218,0,0,0,"5238c5115067"]},"input_bytes_le":[1,0,17,0],"offset":null},"O":{"node":"C17_in_O","location":{"line":665,"bytes":[44704,44942],"five":[238,1,0,0,"ffd06924f6b7"],"payload_bytes":[44724,44939],"payload_five":[215,0,0,0,"a3f4eb714a32"]},"input_bytes_le":[66,4,0,0],"offset":null}}}
{"case":"C18","contract":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"A":{"key":"/cases/C18","location":{"line":546,"bytes":[34563,35946],"five":[1383,1,0,0,"41258870e1c6"],"payload_bytes":[34572,35945],"payload_five":[1373,0,0,0,"3556c095e1d6"]}},"B":{"b":{"node":"C18_in_b","location":{"line":666,"bytes":[44942,45190],"five":[248,1,0,0,"04a0d4052cef"],"payload_bytes":[44962,45187],"payload_five":[225,0,0,0,"317c82e60ff1"]},"input_bytes_le":[88],"offset":null},"hdr":{"node":"C18_in_hdr","location":{"line":667,"bytes":[45190,45421],"five":[231,1,0,0,"aba3fef1049b"],"payload_bytes":[45212,45418],"payload_five":[206,0,0,0,"4ea93560cc75"]},"input_bytes_le":[129],"offset":14},"ID":{"node":"C18_in_ID","location":{"line":668,"bytes":[45421,45649],"five":[228,1,0,0,"e2962667f248"],"payload_bytes":[45442,45646],"payload_five":[204,0,0,0,"2c25cacb5e97"]},"input_bytes_le":[16],"offset":88},"N":{"node":"C18_in_N","location":{"line":669,"bytes":[45649,45878],"five":[229,1,0,0,"524472c791fb"],"payload_bytes":[45669,45875],"payload_five":[206,0,0,0,"6e0d9ee06255"]},"input_bytes_le":[131],"offset":90},"F":{"node":"C18_in_F","location":{"line":670,"bytes":[45878,46122],"five":[244,1,0,0,"2d0cafb4ad73"],"payload_bytes":[45898,46119],"payload_five":[221,0,0,0,"0c403e6c010c"]},"input_bytes_le":[18,83,32,16],"offset":92},"H":{"node":"C18_in_H","location":{"line":671,"bytes":[46122,46362],"five":[240,1,0,0,"7716dc0ed5a2"],"payload_bytes":[46142,46359],"payload_five":[217,0,0,0,"6558e2e3a4c3"]},"input_bytes_le":[99,4,8,0],"offset":null},"L":{"node":"C18_in_L","location":{"line":672,"bytes":[46362,46603],"five":[241,1,0,0,"4f3e1ee80a47"],"payload_bytes":[46382,46600],"payload_five":[218,0,0,0,"929092c07de5"]},"input_bytes_le":[2,0,18,0],"offset":null},"O":{"node":"C18_in_O","location":{"line":673,"bytes":[46603,46842],"five":[239,1,0,0,"52e5a39f3018"],"payload_bytes":[46623,46839],"payload_five":[216,0,0,0,"2b53b9cae193"]},"input_bytes_le":[129,4,0,0],"offset":null}}}
{"case":"C19","contract":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"A":{"key":"/cases/C19","location":{"line":547,"bytes":[35946,37263],"five":[1317,1,0,0,"110a2111cb1d"],"payload_bytes":[35955,37262],"payload_five":[1307,0,0,0,"678c01c70ff9"]}},"B":{"b":{"node":"C19_in_b","location":{"line":674,"bytes":[46842,47092],"five":[250,1,0,0,"f79ebb304e28"],"payload_bytes":[46862,47089],"payload_five":[227,0,0,0,"bdf5ed376482"]},"input_bytes_le":[120],"offset":null},"hdr":{"node":"C19_in_hdr","location":{"line":675,"bytes":[47092,47281],"five":[189,1,0,0,"43fc5657549f"],"payload_bytes":[47114,47278],"payload_five":[164,0,0,0,"b85187f8e056"]},"input_bytes_le":null,"offset":14},"ID":{"node":"C19_in_ID","location":{"line":676,"bytes":[47281,47510],"five":[229,1,0,0,"046d4639e0a3"],"payload_bytes":[47302,47507],"payload_five":[205,0,0,0,"1dfc109b4753"]},"input_bytes_le":[20],"offset":120},"N":{"node":"C19_in_N","location":{"line":677,"bytes":[47510,47738],"five":[228,1,0,0,"a40c7fda2961"],"payload_bytes":[47530,47735],"payload_five":[205,0,0,0,"4753e4bcf070"]},"input_bytes_le":[63],"offset":122},"F":{"node":"C19_in_F","location":{"line":678,"bytes":[47738,47926],"five":[188,1,0,0,"0e45bf2a42e6"],"payload_bytes":[47758,47923],"payload_five":[165,0,0,0,"43e67a6f5733"]},"input_bytes_le":null,"offset":124},"H":{"node":"C19_in_H","location":{"line":679,"bytes":[47926,48171],"five":[245,1,0,0,"18e2800c8d4d"],"payload_bytes":[47946,48168],"payload_five":[222,0,0,0,"cd8f74fd2a12"]},"input_bytes_le":[4,5,7,192],"offset":null},"L":{"node":"C19_in_L","location":{"line":680,"bytes":[48171,48412],"five":[241,1,0,0,"4c66ea67dbc3"],"payload_bytes":[48191,48409],"payload_five":[218,0,0,0,"871e07adc879"]},"input_bytes_le":[3,0,19,0],"offset":null},"O":{"node":"C19_in_O","location":{"line":681,"bytes":[48412,48651],"five":[239,1,0,0,"d72439386d24"],"payload_bytes":[48432,48648],"payload_five":[216,0,0,0,"c434a965384c"]},"input_bytes_le":[192,4,0,0],"offset":null}}}
{"case":"C20","contract":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"A":{"key":"/cases/C20","location":{"line":548,"bytes":[37263,38612],"five":[1349,1,0,0,"6f518208dd50"],"payload_bytes":[37272,38611],"payload_five":[1339,0,0,0,"3ab0ff14fb47"]}},"B":{"b":{"node":"C20_in_b","location":{"line":682,"bytes":[48651,48901],"five":[250,1,0,0,"0f5bcbd68686"],"payload_bytes":[48671,48898],"payload_five":[227,0,0,0,"f46ea6a2185e"]},"input_bytes_le":[176],"offset":null},"hdr":{"node":"C20_in_hdr","location":{"line":683,"bytes":[48901,49128],"five":[227,1,0,0,"deece503f06e"],"payload_bytes":[48923,49125],"payload_five":[202,0,0,0,"213382af0366"]},"input_bytes_le":[2],"offset":14},"ID":{"node":"C20_in_ID","location":{"line":684,"bytes":[49128,49357],"five":[229,1,0,0,"9e620fd772db"],"payload_bytes":[49149,49354],"payload_five":[205,0,0,0,"7bb5814ae195"]},"input_bytes_le":[20],"offset":176},"N":{"node":"C20_in_N","location":{"line":685,"bytes":[49357,49587],"five":[230,1,0,0,"7cf208af9363"],"payload_bytes":[49377,49584],"payload_five":[207,0,0,0,"8791e2bcb8c3"]},"input_bytes_le":[193],"offset":178},"F":{"node":"C20_in_F","location":{"line":686,"bytes":[49587,49775],"five":[188,1,0,0,"9368eb44982a"],"payload_bytes":[49607,49772],"payload_five":[165,0,0,0,"aff16816cb5a"]},"input_bytes_le":null,"offset":180},"H":{"node":"C20_in_H","location":{"line":687,"bytes":[49775,50022],"five":[247,1,0,0,"10df61514502"],"payload_bytes":[49795,50019],"payload_five":[224,0,0,0,"d945c33ff3a0"]},"input_bytes_le":[127,6,6,128],"offset":null},"L":{"node":"C20_in_L","location":{"line":688,"bytes":[50022,50263],"five":[241,1,0,0,"3a8e4d76f454"],"payload_bytes":[50042,50260],"payload_five":[218,0,0,0,"59fea5e66f0d"]},"input_bytes_le":[0,0,20,0],"offset":null},"O":{"node":"C20_in_O","location":{"line":689,"bytes":[50263,50500],"five":[237,1,0,0,"481c57b223f2"],"payload_bytes":[50283,50497],"payload_five":[214,0,0,0,"6f039160367a"]},"input_bytes_le":[3,5,0,0],"offset":null}}}
{"case":"C21","contract":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"A":{"key":"/cases/C21","location":{"line":549,"bytes":[38612,39923],"five":[1311,1,0,0,"867aadc12bad"],"payload_bytes":[38621,39922],"payload_five":[1301,0,0,0,"d98d0301cf6a"]}},"B":{"b":{"node":"C21_in_b","location":{"line":690,"bytes":[50500,50748],"five":[248,1,0,0,"39707af93ddf"],"payload_bytes":[50520,50745],"payload_five":[225,0,0,0,"f9d94d99d6f2"]},"input_bytes_le":[64],"offset":null},"hdr":{"node":"C21_in_hdr","location":{"line":691,"bytes":[50748,50975],"five":[227,1,0,0,"7b7d3487acbe"],"payload_bytes":[50770,50972],"payload_five":[202,0,0,0,"3a4a35909946"]},"input_bytes_le":[0],"offset":14},"ID":{"node":"C21_in_ID","location":{"line":692,"bytes":[50975,51163],"five":[188,1,0,0,"06c5e862f382"],"payload_bytes":[50996,51160],"payload_five":[164,0,0,0,"a7578a6f2ad3"]},"input_bytes_le":null,"offset":64},"N":{"node":"C21_in_N","location":{"line":693,"bytes":[51163,51388],"five":[225,1,0,0,"47eadf5c8e44"],"payload_bytes":[51183,51385],"payload_five":[202,0,0,0,"ae5c3450dbb1"]},"input_bytes_le":[1],"offset":66},"F":{"node":"C21_in_F","location":{"line":694,"bytes":[51388,51575],"five":[187,1,0,0,"0cbc1dd1e791"],"payload_bytes":[51408,51572],"payload_five":[164,0,0,0,"0e752e300da4"]},"input_bytes_le":null,"offset":68},"H":{"node":"C21_in_H","location":{"line":695,"bytes":[51575,51821],"five":[246,1,0,0,"e460d18d9dae"],"payload_bytes":[51595,51818],"payload_five":[223,0,0,0,"e6a86e84c6bb"]},"input_bytes_le":[130,7,5,64],"offset":null},"L":{"node":"C21_in_L","location":{"line":696,"bytes":[51821,52062],"five":[241,1,0,0,"bed7965d1c79"],"payload_bytes":[51841,52059],"payload_five":[218,0,0,0,"e261ffe678eb"]},"input_bytes_le":[1,0,21,0],"offset":null},"O":{"node":"C21_in_O","location":{"line":697,"bytes":[52062,52300],"five":[238,1,0,0,"5960e37c0d65"],"payload_bytes":[52082,52297],"payload_five":[215,0,0,0,"a2cbe209c01e"]},"input_bytes_le":[66,5,0,0],"offset":null}}}
{"case":"C22","contract":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"A":{"key":"/cases/C22","location":{"line":550,"bytes":[39923,41275],"five":[1352,1,0,0,"088bd66039b9"],"payload_bytes":[39932,41274],"payload_five":[1342,0,0,0,"7f4a66f7fb23"]}},"B":{"b":{"node":"C22_in_b","location":{"line":698,"bytes":[52300,52548],"five":[248,1,0,0,"22ade196cf06"],"payload_bytes":[52320,52545],"payload_five":[225,0,0,0,"10908e83b01f"]},"input_bytes_le":[88],"offset":null},"hdr":{"node":"C22_in_hdr","location":{"line":699,"bytes":[52548,52775],"five":[227,1,0,0,"75ec5837269c"],"payload_bytes":[52570,52772],"payload_five":[202,0,0,0,"aeb5ef2a1314"]},"input_bytes_le":[1],"offset":14},"ID":{"node":"C22_in_ID","location":{"line":700,"bytes":[52775,53003],"five":[228,1,0,0,"9105348d1ec6"],"payload_bytes":[52796,53000],"payload_five":[204,0,0,0,"b9cd1bd5dd46"]},"input_bytes_le":[20],"offset":88},"N":{"node":"C22_in_N","location":{"line":701,"bytes":[53003,53190],"five":[187,1,0,0,"20bb68656330"],"payload_bytes":[53023,53187],"payload_five":[164,0,0,0,"dd9505f0282b"]},"input_bytes_le":null,"offset":90},"F":{"node":"C22_in_F","location":{"line":702,"bytes":[53190,53434],"five":[244,1,0,0,"8a8898697593"],"payload_bytes":[53210,53431],"payload_five":[221,0,0,0,"5cba90f0a61d"]},"input_bytes_le":[22,87,32,16],"offset":92},"H":{"node":"C22_in_H","location":{"line":703,"bytes":[53434,53681],"five":[247,1,0,0,"1e1824e4a9bf"],"payload_bytes":[53454,53678],"payload_five":[224,0,0,0,"1bd4d0edd674"]},"input_bytes_le":[147,8,4,128],"offset":null},"L":{"node":"C22_in_L","location":{"line":704,"bytes":[53681,53922],"five":[241,1,0,0,"257feccbd051"],"payload_bytes":[53701,53919],"payload_five":[218,0,0,0,"69d58e39ee38"]},"input_bytes_le":[2,0,22,0],"offset":null},"O":{"node":"C22_in_O","location":{"line":705,"bytes":[53922,54161],"five":[239,1,0,0,"7581c6f03c8c"],"payload_bytes":[53942,54158],"payload_five":[216,0,0,0,"338f71ee6d0a"]},"input_bytes_le":[129,5,0,0],"offset":null}}}
```

### C01

```jsonl
{"case":"C01","edge":"E01","A":{"key":"/cells/C01.E01","raw":{"line":552,"bytes":[41282,42589],"five":[1307,1,0,0,"71bd4b3a282d"],"payload_bytes":[41295,42588],"payload_five":[1293,0,0,0,"76667e4be1e4"]},"sequence_keys":[{"json_pointer":"/cases/C01/hdr/value"}]},"B":{"case":"C01","edge":"E01","attribute":"payload","arrow":["C01_in_hdr","C01_header_role"],"raw":{"line":706,"bytes":[54161,55887],"five":[1726,1,0,0,"58a5c170b092"],"payload_bytes":[54230,55884],"payload_five":[1654,0,0,0,"12479175e4d5"]},"sequence_keys":[{"node":"C01_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[0]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C01_in_hdr"],"to":"C01_header_role"},"actual_direction":{"visited_from":["C01_in_hdr"],"to":"C01_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C01_in_hdr","guard":"present","value":{"type":"u8","value":0,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C01","edge":"E02","A":{"key":"/cells/C01.E02","raw":{"line":553,"bytes":[42589,43532],"five":[943,1,0,0,"2ee7a8352050"],"payload_bytes":[42602,43531],"payload_five":[929,0,0,0,"57900b705197"]},"sequence_keys":[{"json_pointer":"/cases/C01/ID/value"}]},"B":{"case":"C01","edge":"E02","attribute":"payload","arrow":["C01_in_ID","C01_capability_id"],"raw":{"line":707,"bytes":[55887,57184],"five":[1297,1,0,0,"de84dd5e5166"],"payload_bytes":[55957,57181],"payload_five":[1224,0,0,0,"69c5c818d246"]},"sequence_keys":[{"node":"C01_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C01_in_ID"],"to":"C01_capability_id"},"actual_direction":{"visited_from":["C01_in_ID"],"to":"C01_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C01_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":64,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C01","edge":"E03","A":{"key":"/cells/C01.E03","raw":{"line":554,"bytes":[43532,44924],"five":[1392,1,0,0,"b496eae29717"],"payload_bytes":[43545,44923],"payload_five":[1378,0,0,0,"fe9cc633b6e2"]},"sequence_keys":[{"json_pointer":"/cells/C01.E02/output"},{"json_pointer":"/cases/C01/N/value"}]},"B":{"case":"C01","edge":"E03","attribute":"payload","arrow":["C01_capability_id","C01_entry_count"],"raw":{"line":708,"bytes":[57184,59185],"five":[2001,1,0,0,"873745eed59e"],"payload_bytes":[57260,59182],"payload_five":[1922,0,0,0,"068367b4c708"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C01_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[1]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C01_capability_id","C01_in_N"],"to":"C01_entry_count"},"actual_direction":{"visited_from":["C01_capability_id","C01_in_N"],"to":"C01_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C01_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C01_in_N","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":66,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C01","edge":"E04","A":{"key":"/cells/C01.E04","raw":{"line":555,"bytes":[44924,46694],"five":[1770,1,0,0,"4c147b16beae"],"payload_bytes":[44937,46693],"payload_five":[1756,0,0,0,"c2be94140bf8"]},"sequence_keys":[{"json_pointer":"/cells/C01.E01/output"},{"json_pointer":"/cells/C01.E02/output"},{"json_pointer":"/cases/C01/F/value"}]},"B":{"case":"C01","edge":"E04","attribute":"payload","arrow":["C01_header_role","C01_bridge_buses"],"raw":{"line":709,"bytes":[59185,61607],"five":[2422,1,0,0,"59eb61745235"],"payload_bytes":[59260,61604],"payload_five":[2344,0,0,0,"713aeb1dbec5"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C01","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C01_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C01_header_role","C01_capability_id","C01_in_F"],"to":"C01_bridge_buses"},"actual_direction":{"visited_from":["C01_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C01_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C01","edge":"E05","A":{"key":"/cells/C01.E05","raw":{"line":556,"bytes":[46694,48976],"five":[2282,1,0,0,"cca3eae56c42"],"payload_bytes":[46707,48975],"payload_five":[2268,0,0,0,"2ce41bba17a7"]},"sequence_keys":[{"json_pointer":"/cells/C01.E01/output"},{"json_pointer":"/cells/C01.E03/output"},{"json_pointer":"/cases/C01/b/value"}]},"B":{"case":"C01","edge":"E05","attribute":"payload","arrow":["C01_header_role","C01_first_offset"],"raw":{"line":710,"bytes":[61607,64837],"five":[3230,1,0,0,"c43f9afbe8ef"],"payload_bytes":[61682,64834],"payload_five":[3152,0,0,0,"dbaff4cc9d55"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C01","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C01_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[64]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C01_header_role","C01_entry_count","C01_in_b"],"to":"C01_first_offset"},"actual_direction":{"visited_from":["C01_header_role","C01_entry_count","C01_in_b"],"to":"C01_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C01_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C01_entry_count","guard":"positive_count","value":{"type":"u8","value":1,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C01_in_b","guard":"present","value":{"type":"u32","value":64,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":68,"unit":"config_byte_offset"},"event_count":1}
{"case":"C01","edge":"E06","A":{"key":"/cells/C01.E06","raw":{"line":557,"bytes":[48976,50462],"five":[1486,1,0,0,"223fe2549e0b"],"payload_bytes":[48989,50461],"payload_five":[1472,0,0,0,"3da73890ab26"]},"sequence_keys":[{"json_pointer":"/cells/C01.E05/output"},{"json_pointer":"/cases/C01/H/value"}]},"B":{"case":"C01","edge":"E06","attribute":"payload","arrow":["C01_first_offset","C01_entry_word"],"raw":{"line":711,"bytes":[64837,67016],"five":[2179,1,0,0,"b25dfb61339d"],"payload_bytes":[64911,67013],"payload_five":[2102,0,0,0,"2da5fbe84cbe"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C01_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[2,0,255,192]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C01_first_offset","C01_in_H"],"to":"C01_entry_word"},"actual_direction":{"visited_from":["C01_first_offset","C01_in_H"],"to":"C01_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C01_first_offset","guard":"present","value":{"type":"u32","value":68,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C01_in_H","guard":"present","value":{"type":"u32","value":3237937154,"unit":null},"offset":68,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":3237937154,"unit":null},"event_count":1}
{"case":"C01","edge":"E07","A":{"key":"/cells/C01.E07","raw":{"line":558,"bytes":[50462,51791],"five":[1329,1,0,0,"8e62e441a177"],"payload_bytes":[50475,51790],"payload_five":[1315,0,0,0,"cee47cbcb57f"]},"sequence_keys":[{"json_pointer":"/cells/C01.E06/output"}]},"B":{"case":"C01","edge":"E07","attribute":"payload","arrow":["C01_entry_word","C01_size_indicator"],"raw":{"line":712,"bytes":[67016,68984],"five":[1968,1,0,0,"5308720d529e"],"payload_bytes":[67092,68981],"payload_five":[1889,0,0,0,"6b6e3451e91c"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[2,0,255,192]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C01_entry_word"],"to":"C01_size_indicator"},"actual_direction":{"visited_from":["C01_entry_word"],"to":"C01_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C01_entry_word","guard":"present","value":{"type":"u32","value":3237937154,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":2,"unit":null},"BEI":{"type":"u8","value":0,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"BAR","index":0},"unit":null}},"unit":null},"event_count":1}
{"case":"C01","edge":"E08","A":{"key":"/cells/C01.E08","raw":{"line":559,"bytes":[51791,53235],"five":[1444,1,0,0,"0df62f0eb886"],"payload_bytes":[51804,53234],"payload_five":[1430,0,0,0,"67083e270c76"]},"sequence_keys":[{"json_pointer":"/cells/C01.E06/output"}]},"B":{"case":"C01","edge":"E08","attribute":"payload","arrow":["C01_entry_word","C01_properties"],"raw":{"line":713,"bytes":[68984,71071],"five":[2087,1,0,0,"c3fea27c0047"],"payload_bytes":[69056,71068],"payload_five":[2012,0,0,0,"e3216fe0311f"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[2,0,255,192]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C01_entry_word"],"to":"C01_properties"},"actual_direction":{"visited_from":["C01_entry_word"],"to":"C01_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C01_entry_word","guard":"present","value":{"type":"u32","value":3237937154,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":0,"unit":null},"PP_class":{"type":"enum","value":"mem_nonprefetch","unit":null},"SP":{"type":"u8","value":255,"unit":null},"SP_class":{"type":"enum","value":"unavailable","unit":null}},"unit":null},"event_count":1}
{"case":"C01","edge":"E09","A":{"key":"/cells/C01.E09","raw":{"line":560,"bytes":[53235,54457],"five":[1222,1,0,0,"7c8152bbfda8"],"payload_bytes":[53248,54456],"payload_five":[1208,0,0,0,"360fac1360d9"]},"sequence_keys":[{"json_pointer":"/cells/C01.E06/output"}]},"B":{"case":"C01","edge":"E09","attribute":"payload","arrow":["C01_entry_word","C01_entry_flags"],"raw":{"line":714,"bytes":[71071,72884],"five":[1813,1,0,0,"9b0bcead8495"],"payload_bytes":[71144,72881],"payload_five":[1737,0,0,0,"8fa91c3cbbf0"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[2,0,255,192]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C01_entry_word"],"to":"C01_entry_flags"},"actual_direction":{"visited_from":["C01_entry_word"],"to":"C01_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C01_entry_word","guard":"present","value":{"type":"u32","value":3237937154,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":true,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C01","edge":"E10","A":{"key":"/cells/C01.E10","raw":{"line":561,"bytes":[54457,56060],"five":[1603,1,0,0,"5603962b23f6"],"payload_bytes":[54470,56059],"payload_five":[1589,0,0,0,"6a68bdc3a76a"]},"sequence_keys":[{"json_pointer":"/cells/C01.E06/output"},{"json_pointer":"/cases/C01/L/value"}]},"B":{"case":"C01","edge":"E10","attribute":"payload","arrow":["C01_entry_word","C01_base_low"],"raw":{"line":715,"bytes":[72884,75333],"five":[2449,1,0,0,"bc5af8f2691d"],"payload_bytes":[72954,75330],"payload_five":[2376,0,0,0,"a6ead65c771e"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C01_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[2,0,255,192],"L":[0,0,0,0]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C01_entry_word","C01_in_L"],"to":"C01_base_low"},"actual_direction":{"visited_from":["C01_entry_word","C01_in_L"],"to":"C01_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C01_entry_word","guard":"present","value":{"type":"u32","value":3237937154,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C01_in_L","guard":"present","value":{"type":"u32","value":0,"unit":null},"offset":72,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":0,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C01","edge":"E11","A":{"key":"/cells/C01.E11","raw":{"line":562,"bytes":[56060,57660],"five":[1600,1,0,0,"022a329b3b6c"],"payload_bytes":[56073,57659],"payload_five":[1586,0,0,0,"9ee18362a9ad"]},"sequence_keys":[{"json_pointer":"/cells/C01.E06/output"},{"json_pointer":"/cases/C01/O/value"}]},"B":{"case":"C01","edge":"E11","attribute":"payload","arrow":["C01_entry_word","C01_max_low"],"raw":{"line":716,"bytes":[75333,77777],"five":[2444,1,0,0,"37fee99a6c09"],"payload_bytes":[75402,77774],"payload_five":[2372,0,0,0,"6a639807ecaa"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C01_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[2,0,255,192],"O":[0,0,0,0]}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C01_entry_word","C01_in_O"],"to":"C01_max_low"},"actual_direction":{"visited_from":["C01_entry_word","C01_in_O"],"to":"C01_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C01_entry_word","guard":"present","value":{"type":"u32","value":3237937154,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C01_in_O","guard":"present","value":{"type":"u32","value":0,"unit":null},"offset":76,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":0,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C01","edge":"E12","A":{"key":"/cells/C01.E12","raw":{"line":563,"bytes":[57660,59855],"five":[2195,1,0,0,"5730f30ee874"],"payload_bytes":[57673,59854],"payload_five":[2181,0,0,0,"70433e67a936"]},"sequence_keys":[{"json_pointer":"/cells/C01.E10/output"},{"json_pointer":"/cells/C01.E11/output"}]},"B":{"case":"C01","edge":"E12","attribute":"payload","arrow":["C01_base_low","C01_low_pair"],"raw":{"line":717,"bytes":[77777,80799],"five":[3022,1,0,0,"b81cdc81b99c"],"payload_bytes":[77845,80796],"payload_five":[2951,0,0,0,"cb6e3b51a840"]},"sequence_keys":[{"arrow":{"case":"C01","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C01","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[205,205],"bytes":[18758,18832],"five":[74,1,0,0,"a68d149ab035"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C01_base_low","C01_max_low"],"to":"C01_low_pair"},"actual_direction":{"visited_from":["C01_base_low","C01_max_low"],"to":"C01_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C01_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":0,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C01_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":0,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":0,"unit":null},"max_low":{"type":"u32","value":0,"unit":null},"base_is64":{"type":"bool","value":false,"unit":null},"max_is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
```

### C02

```jsonl
{"case":"C02","edge":"E01","A":{"key":"/cells/C02.E01","raw":{"line":564,"bytes":[59855,61164],"five":[1309,1,0,0,"e62935ffc1c8"],"payload_bytes":[59868,61163],"payload_five":[1295,0,0,0,"e34e2e6618eb"]},"sequence_keys":[{"json_pointer":"/cases/C02/hdr/value"}]},"B":{"case":"C02","edge":"E01","attribute":"payload","arrow":["C02_in_hdr","C02_header_role"],"raw":{"line":718,"bytes":[80799,82529],"five":[1730,1,0,0,"c1ec510e7ff0"],"payload_bytes":[80868,82526],"payload_five":[1658,0,0,0,"79adae2f4b24"]},"sequence_keys":[{"node":"C02_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[129]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C02_in_hdr"],"to":"C02_header_role"},"actual_direction":{"visited_from":["C02_in_hdr"],"to":"C02_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C02_in_hdr","guard":"present","value":{"type":"u8","value":129,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C02","edge":"E02","A":{"key":"/cells/C02.E02","raw":{"line":565,"bytes":[61164,62107],"five":[943,1,0,0,"42210391a4c0"],"payload_bytes":[61177,62106],"payload_five":[929,0,0,0,"7caec5858489"]},"sequence_keys":[{"json_pointer":"/cases/C02/ID/value"}]},"B":{"case":"C02","edge":"E02","attribute":"payload","arrow":["C02_in_ID","C02_capability_id"],"raw":{"line":719,"bytes":[82529,83826],"five":[1297,1,0,0,"9ce2b7877a00"],"payload_bytes":[82599,83823],"payload_five":[1224,0,0,0,"6469fc32652b"]},"sequence_keys":[{"node":"C02_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C02_in_ID"],"to":"C02_capability_id"},"actual_direction":{"visited_from":["C02_in_ID"],"to":"C02_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C02_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":88,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C02","edge":"E03","A":{"key":"/cells/C02.E03","raw":{"line":566,"bytes":[62107,63503],"five":[1396,1,0,0,"23cbeff9d994"],"payload_bytes":[62120,63502],"payload_five":[1382,0,0,0,"527ab3d0d340"]},"sequence_keys":[{"json_pointer":"/cells/C02.E02/output"},{"json_pointer":"/cases/C02/N/value"}]},"B":{"case":"C02","edge":"E03","attribute":"payload","arrow":["C02_capability_id","C02_entry_count"],"raw":{"line":720,"bytes":[83826,85833],"five":[2007,1,0,0,"2f4e4a9e3e9e"],"payload_bytes":[83902,85830],"payload_five":[1928,0,0,0,"7ee92debb29d"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C02_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[131]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C02_capability_id","C02_in_N"],"to":"C02_entry_count"},"actual_direction":{"visited_from":["C02_capability_id","C02_in_N"],"to":"C02_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C02_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C02_in_N","guard":"present","value":{"type":"u8","value":131,"unit":null},"offset":90,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":3,"unit":"entries"},"event_count":1}
{"case":"C02","edge":"E04","A":{"key":"/cells/C02.E04","raw":{"line":567,"bytes":[63503,66048],"five":[2545,1,0,0,"cd64e4a3a66f"],"payload_bytes":[63516,66047],"payload_five":[2531,0,0,0,"a660c02ed925"]},"sequence_keys":[{"json_pointer":"/cells/C02.E01/output"},{"json_pointer":"/cells/C02.E02/output"},{"json_pointer":"/cases/C02/F/value"}]},"B":{"case":"C02","edge":"E04","attribute":"payload","arrow":["C02_header_role","C02_bridge_buses"],"raw":{"line":721,"bytes":[85833,89389],"five":[3556,1,0,0,"0bdb61df6e67"],"payload_bytes":[85908,89386],"payload_five":[3478,0,0,0,"446d1dbb9f98"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C02","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C02_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[18,52,205,171]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C02_header_role","C02_capability_id","C02_in_F"],"to":"C02_bridge_buses"},"actual_direction":{"visited_from":["C02_header_role","C02_capability_id","C02_in_F"],"to":"C02_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C02_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C02_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C02_in_F","guard":"present","value":{"type":"u32","value":2882352146,"unit":null},"offset":92,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":2882352146,"unit":null},"secondary":{"type":"u8","value":18,"unit":"bus_number"},"subordinate":{"type":"u8","value":52,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C02","edge":"E05","A":{"key":"/cells/C02.E05","raw":{"line":568,"bytes":[66048,68328],"five":[2280,1,0,0,"4fb6694e0a95"],"payload_bytes":[66061,68327],"payload_five":[2266,0,0,0,"f777b68d35ab"]},"sequence_keys":[{"json_pointer":"/cells/C02.E01/output"},{"json_pointer":"/cells/C02.E03/output"},{"json_pointer":"/cases/C02/b/value"}]},"B":{"case":"C02","edge":"E05","attribute":"payload","arrow":["C02_header_role","C02_first_offset"],"raw":{"line":722,"bytes":[89389,92617],"five":[3228,1,0,0,"a81730c1ca89"],"payload_bytes":[89464,92614],"payload_five":[3150,0,0,0,"cabd31c245d5"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C02","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C02_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[88]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C02_header_role","C02_entry_count","C02_in_b"],"to":"C02_first_offset"},"actual_direction":{"visited_from":["C02_header_role","C02_entry_count","C02_in_b"],"to":"C02_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C02_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C02_entry_count","guard":"positive_count","value":{"type":"u8","value":3,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C02_in_b","guard":"present","value":{"type":"u32","value":88,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":96,"unit":"config_byte_offset"},"event_count":1}
{"case":"C02","edge":"E06","A":{"key":"/cells/C02.E06","raw":{"line":569,"bytes":[68328,69814],"five":[1486,1,0,0,"0c60a2e63eb8"],"payload_bytes":[68341,69813],"payload_five":[1472,0,0,0,"a7f353228bcf"]},"sequence_keys":[{"json_pointer":"/cells/C02.E05/output"},{"json_pointer":"/cases/C02/H/value"}]},"B":{"case":"C02","edge":"E06","attribute":"payload","arrow":["C02_first_offset","C02_entry_word"],"raw":{"line":723,"bytes":[92617,94798],"five":[2181,1,0,0,"89e994edeb01"],"payload_bytes":[92691,94795],"payload_five":[2104,0,0,0,"8f394a814def"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C02_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[83,1,254,128]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C02_first_offset","C02_in_H"],"to":"C02_entry_word"},"actual_direction":{"visited_from":["C02_first_offset","C02_in_H"],"to":"C02_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C02_first_offset","guard":"present","value":{"type":"u32","value":96,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C02_in_H","guard":"present","value":{"type":"u32","value":2164130131,"unit":null},"offset":96,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":2164130131,"unit":null},"event_count":1}
{"case":"C02","edge":"E07","A":{"key":"/cells/C02.E07","raw":{"line":570,"bytes":[69814,71143],"five":[1329,1,0,0,"c887c10779c8"],"payload_bytes":[69827,71142],"payload_five":[1315,0,0,0,"48e697d3ad9e"]},"sequence_keys":[{"json_pointer":"/cells/C02.E06/output"}]},"B":{"case":"C02","edge":"E07","attribute":"payload","arrow":["C02_entry_word","C02_size_indicator"],"raw":{"line":724,"bytes":[94798,96767],"five":[1969,1,0,0,"9576eadc2d9c"],"payload_bytes":[94874,96764],"payload_five":[1890,0,0,0,"472fc1d7d2f1"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[83,1,254,128]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C02_entry_word"],"to":"C02_size_indicator"},"actual_direction":{"visited_from":["C02_entry_word"],"to":"C02_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C02_entry_word","guard":"present","value":{"type":"u32","value":2164130131,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":3,"unit":null},"BEI":{"type":"u8","value":5,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"BAR","index":5},"unit":null}},"unit":null},"event_count":1}
{"case":"C02","edge":"E08","A":{"key":"/cells/C02.E08","raw":{"line":571,"bytes":[71143,72581],"five":[1438,1,0,0,"fa918ba12254"],"payload_bytes":[71156,72580],"payload_five":[1424,0,0,0,"b5a95f630f4f"]},"sequence_keys":[{"json_pointer":"/cells/C02.E06/output"}]},"B":{"case":"C02","edge":"E08","attribute":"payload","arrow":["C02_entry_word","C02_properties"],"raw":{"line":725,"bytes":[96767,98849],"five":[2082,1,0,0,"47c40fcea798"],"payload_bytes":[96839,98846],"payload_five":[2007,0,0,0,"8b564cf1aa74"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[83,1,254,128]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C02_entry_word"],"to":"C02_properties"},"actual_direction":{"visited_from":["C02_entry_word"],"to":"C02_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C02_entry_word","guard":"present","value":{"type":"u32","value":2164130131,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":1,"unit":null},"PP_class":{"type":"enum","value":"mem_prefetch","unit":null},"SP":{"type":"u8","value":254,"unit":null},"SP_class":{"type":"enum","value":"reserved_io","unit":null}},"unit":null},"event_count":1}
{"case":"C02","edge":"E09","A":{"key":"/cells/C02.E09","raw":{"line":572,"bytes":[72581,73805],"five":[1224,1,0,0,"ad9c7ea96d4e"],"payload_bytes":[72594,73804],"payload_five":[1210,0,0,0,"c2e8cd204cf8"]},"sequence_keys":[{"json_pointer":"/cells/C02.E06/output"}]},"B":{"case":"C02","edge":"E09","attribute":"payload","arrow":["C02_entry_word","C02_entry_flags"],"raw":{"line":726,"bytes":[98849,100665],"five":[1816,1,0,0,"97fbd3300ccb"],"payload_bytes":[98922,100662],"payload_five":[1740,0,0,0,"239aeeeb52d5"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[83,1,254,128]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C02_entry_word"],"to":"C02_entry_flags"},"actual_direction":{"visited_from":["C02_entry_word"],"to":"C02_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C02_entry_word","guard":"present","value":{"type":"u32","value":2164130131,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":false,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C02","edge":"E10","A":{"key":"/cells/C02.E10","raw":{"line":573,"bytes":[73805,75440],"five":[1635,1,0,0,"78f91a920671"],"payload_bytes":[73818,75439],"payload_five":[1621,0,0,0,"120e35056ff3"]},"sequence_keys":[{"json_pointer":"/cells/C02.E06/output"},{"json_pointer":"/cases/C02/L/value"}]},"B":{"case":"C02","edge":"E10","attribute":"payload","arrow":["C02_entry_word","C02_base_low"],"raw":{"line":727,"bytes":[100665,103150],"five":[2485,1,0,0,"4af5bc40f3bf"],"payload_bytes":[100735,103147],"payload_five":[2412,0,0,0,"f01a1b24d290"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C02_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[83,1,254,128],"L":[2,80,52,18]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C02_entry_word","C02_in_L"],"to":"C02_base_low"},"actual_direction":{"visited_from":["C02_entry_word","C02_in_L"],"to":"C02_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C02_entry_word","guard":"present","value":{"type":"u32","value":2164130131,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C02_in_L","guard":"present","value":{"type":"u32","value":305418242,"unit":null},"offset":100,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":305418240,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C02","edge":"E11","A":{"key":"/cells/C02.E11","raw":{"line":574,"bytes":[75440,77054],"five":[1614,1,0,0,"000469ad5576"],"payload_bytes":[75453,77053],"payload_five":[1600,0,0,0,"2381420b3a7f"]},"sequence_keys":[{"json_pointer":"/cells/C02.E06/output"},{"json_pointer":"/cases/C02/O/value"}]},"B":{"case":"C02","edge":"E11","attribute":"payload","arrow":["C02_entry_word","C02_max_low"],"raw":{"line":728,"bytes":[103150,105612],"five":[2462,1,0,0,"c4475960c6cf"],"payload_bytes":[103219,105609],"payload_five":[2390,0,0,0,"b7ee8aabedf7"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C02_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[83,1,254,128],"O":[252,31,0,0]}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C02_entry_word","C02_in_O"],"to":"C02_max_low"},"actual_direction":{"visited_from":["C02_entry_word","C02_in_O"],"to":"C02_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C02_entry_word","guard":"present","value":{"type":"u32","value":2164130131,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C02_in_O","guard":"present","value":{"type":"u32","value":8188,"unit":null},"offset":104,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":8188,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C02","edge":"E12","A":{"key":"/cells/C02.E12","raw":{"line":575,"bytes":[77054,79289],"five":[2235,1,0,0,"67dd61265fb3"],"payload_bytes":[77067,79288],"payload_five":[2221,0,0,0,"b932d4ae7e8d"]},"sequence_keys":[{"json_pointer":"/cells/C02.E10/output"},{"json_pointer":"/cells/C02.E11/output"}]},"B":{"case":"C02","edge":"E12","attribute":"payload","arrow":["C02_base_low","C02_low_pair"],"raw":{"line":729,"bytes":[105612,108674],"five":[3062,1,0,0,"2d8cf88bdbb8"],"payload_bytes":[105680,108671],"payload_five":[2991,0,0,0,"e2689f3d056b"]},"sequence_keys":[{"arrow":{"case":"C02","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C02","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[206,206],"bytes":[18832,18911],"five":[79,1,0,0,"f51b71814ccf"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C02_base_low","C02_max_low"],"to":"C02_low_pair"},"actual_direction":{"visited_from":["C02_base_low","C02_max_low"],"to":"C02_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C02_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":305418240,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C02_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":8188,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":305418240,"unit":null},"max_low":{"type":"u32","value":8188,"unit":null},"base_is64":{"type":"bool","value":true,"unit":null},"max_is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
```

### C03

```jsonl
{"case":"C03","edge":"E01","A":{"key":"/cells/C03.E01","raw":{"line":576,"bytes":[79289,80598],"five":[1309,1,0,0,"bd1ec2132401"],"payload_bytes":[79302,80597],"payload_five":[1295,0,0,0,"0b9a7eb63919"]},"sequence_keys":[{"json_pointer":"/cases/C03/hdr/value"}]},"B":{"case":"C03","edge":"E01","attribute":"payload","arrow":["C03_in_hdr","C03_header_role"],"raw":{"line":730,"bytes":[108674,110404],"five":[1730,1,0,0,"21be5d4573c2"],"payload_bytes":[108743,110401],"payload_five":[1658,0,0,0,"784a4ee6fb08"]},"sequence_keys":[{"node":"C03_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[128]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C03_in_hdr"],"to":"C03_header_role"},"actual_direction":{"visited_from":["C03_in_hdr"],"to":"C03_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C03_in_hdr","guard":"present","value":{"type":"u8","value":128,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C03","edge":"E02","A":{"key":"/cells/C03.E02","raw":{"line":577,"bytes":[80598,81542],"five":[944,1,0,0,"8111654537ad"],"payload_bytes":[80611,81541],"payload_five":[930,0,0,0,"278918606476"]},"sequence_keys":[{"json_pointer":"/cases/C03/ID/value"}]},"B":{"case":"C03","edge":"E02","attribute":"payload","arrow":["C03_in_ID","C03_capability_id"],"raw":{"line":731,"bytes":[110404,111702],"five":[1298,1,0,0,"6aa9e77f35f3"],"payload_bytes":[110474,111699],"payload_five":[1225,0,0,0,"3b8fd02c15a9"]},"sequence_keys":[{"node":"C03_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C03_in_ID"],"to":"C03_capability_id"},"actual_direction":{"visited_from":["C03_in_ID"],"to":"C03_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C03_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":120,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C03","edge":"E03","A":{"key":"/cells/C03.E03","raw":{"line":578,"bytes":[81542,82939],"five":[1397,1,0,0,"b4341c854999"],"payload_bytes":[81555,82938],"payload_five":[1383,0,0,0,"dac2200e6b71"]},"sequence_keys":[{"json_pointer":"/cells/C03.E02/output"},{"json_pointer":"/cases/C03/N/value"}]},"B":{"case":"C03","edge":"E03","attribute":"payload","arrow":["C03_capability_id","C03_entry_count"],"raw":{"line":732,"bytes":[111702,113709],"five":[2007,1,0,0,"cfdb6a411132"],"payload_bytes":[111778,113706],"payload_five":[1928,0,0,0,"2ce7f2099c82"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C03_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[63]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C03_capability_id","C03_in_N"],"to":"C03_entry_count"},"actual_direction":{"visited_from":["C03_capability_id","C03_in_N"],"to":"C03_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C03_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C03_in_N","guard":"present","value":{"type":"u8","value":63,"unit":null},"offset":122,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":63,"unit":"entries"},"event_count":1}
{"case":"C03","edge":"E04","A":{"key":"/cells/C03.E04","raw":{"line":579,"bytes":[82939,84706],"five":[1767,1,0,0,"79a796a259b6"],"payload_bytes":[82952,84705],"payload_five":[1753,0,0,0,"c8a05189745d"]},"sequence_keys":[{"json_pointer":"/cells/C03.E01/output"},{"json_pointer":"/cells/C03.E02/output"},{"json_pointer":"/cases/C03/F/value"}]},"B":{"case":"C03","edge":"E04","attribute":"payload","arrow":["C03_header_role","C03_bridge_buses"],"raw":{"line":733,"bytes":[113709,116128],"five":[2419,1,0,0,"651c1b461739"],"payload_bytes":[113784,116125],"payload_five":[2341,0,0,0,"41550c6e2c55"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C03","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C03_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C03_header_role","C03_capability_id","C03_in_F"],"to":"C03_bridge_buses"},"actual_direction":{"visited_from":["C03_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C03_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C03","edge":"E05","A":{"key":"/cells/C03.E05","raw":{"line":580,"bytes":[84706,86992],"five":[2286,1,0,0,"7f2b1de22252"],"payload_bytes":[84719,86991],"payload_five":[2272,0,0,0,"ddea8e571e30"]},"sequence_keys":[{"json_pointer":"/cells/C03.E01/output"},{"json_pointer":"/cells/C03.E03/output"},{"json_pointer":"/cases/C03/b/value"}]},"B":{"case":"C03","edge":"E05","attribute":"payload","arrow":["C03_header_role","C03_first_offset"],"raw":{"line":734,"bytes":[116128,119363],"five":[3235,1,0,0,"36cab515ffb1"],"payload_bytes":[116203,119360],"payload_five":[3157,0,0,0,"0b9b276b83e8"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C03","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C03_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[120]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C03_header_role","C03_entry_count","C03_in_b"],"to":"C03_first_offset"},"actual_direction":{"visited_from":["C03_header_role","C03_entry_count","C03_in_b"],"to":"C03_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C03_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C03_entry_count","guard":"positive_count","value":{"type":"u8","value":63,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C03_in_b","guard":"present","value":{"type":"u32","value":120,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":124,"unit":"config_byte_offset"},"event_count":1}
{"case":"C03","edge":"E06","A":{"key":"/cells/C03.E06","raw":{"line":581,"bytes":[86992,88482],"five":[1490,1,0,0,"a80e6a435310"],"payload_bytes":[87005,88481],"payload_five":[1476,0,0,0,"499a99a54b8c"]},"sequence_keys":[{"json_pointer":"/cells/C03.E05/output"},{"json_pointer":"/cases/C03/H/value"}]},"B":{"case":"C03","edge":"E06","attribute":"payload","arrow":["C03_first_offset","C03_entry_word"],"raw":{"line":735,"bytes":[119363,121548],"five":[2185,1,0,0,"b8c1cd8397a6"],"payload_bytes":[119437,121545],"payload_five":[2108,0,0,0,"9a08f4ea1938"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C03_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[100,2,253,64]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C03_first_offset","C03_in_H"],"to":"C03_entry_word"},"actual_direction":{"visited_from":["C03_first_offset","C03_in_H"],"to":"C03_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C03_first_offset","guard":"present","value":{"type":"u32","value":124,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C03_in_H","guard":"present","value":{"type":"u32","value":1090323044,"unit":null},"offset":124,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":1090323044,"unit":null},"event_count":1}
{"case":"C03","edge":"E07","A":{"key":"/cells/C03.E07","raw":{"line":582,"bytes":[88482,89841],"five":[1359,1,0,0,"7376190ccddd"],"payload_bytes":[88495,89840],"payload_five":[1345,0,0,0,"18de4b4aaade"]},"sequence_keys":[{"json_pointer":"/cells/C03.E06/output"}]},"B":{"case":"C03","edge":"E07","attribute":"payload","arrow":["C03_entry_word","C03_size_indicator"],"raw":{"line":736,"bytes":[121548,123547],"five":[1999,1,0,0,"3e08ca0fc7af"],"payload_bytes":[121624,123544],"payload_five":[1920,0,0,0,"9aec3f88101e"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[100,2,253,64]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C03_entry_word"],"to":"C03_size_indicator"},"actual_direction":{"visited_from":["C03_entry_word"],"to":"C03_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C03_entry_word","guard":"present","value":{"type":"u32","value":1090323044,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":4,"unit":null},"BEI":{"type":"u8","value":6,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"bridge_resource","index":null},"unit":null}},"unit":null},"event_count":1}
{"case":"C03","edge":"E08","A":{"key":"/cells/C03.E08","raw":{"line":583,"bytes":[89841,91267],"five":[1426,1,0,0,"fcf45b1598f4"],"payload_bytes":[89854,91266],"payload_five":[1412,0,0,0,"395381f77cfb"]},"sequence_keys":[{"json_pointer":"/cells/C03.E06/output"}]},"B":{"case":"C03","edge":"E08","attribute":"payload","arrow":["C03_entry_word","C03_properties"],"raw":{"line":737,"bytes":[123547,125617],"five":[2070,1,0,0,"1e7d7d8125fc"],"payload_bytes":[123619,125614],"payload_five":[1995,0,0,0,"c3c9f3da0d56"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[100,2,253,64]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C03_entry_word"],"to":"C03_properties"},"actual_direction":{"visited_from":["C03_entry_word"],"to":"C03_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C03_entry_word","guard":"present","value":{"type":"u32","value":1090323044,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":2,"unit":null},"PP_class":{"type":"enum","value":"io","unit":null},"SP":{"type":"u8","value":253,"unit":null},"SP_class":{"type":"enum","value":"reserved_memory","unit":null}},"unit":null},"event_count":1}
{"case":"C03","edge":"E09","A":{"key":"/cells/C03.E09","raw":{"line":584,"bytes":[91267,92491],"five":[1224,1,0,0,"adcefb03cbd6"],"payload_bytes":[91280,92490],"payload_five":[1210,0,0,0,"3f6e6d77fa88"]},"sequence_keys":[{"json_pointer":"/cells/C03.E06/output"}]},"B":{"case":"C03","edge":"E09","attribute":"payload","arrow":["C03_entry_word","C03_entry_flags"],"raw":{"line":738,"bytes":[125617,127433],"five":[1816,1,0,0,"16471b7a5b4c"],"payload_bytes":[125690,127430],"payload_five":[1740,0,0,0,"1ec603d0c619"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[100,2,253,64]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C03_entry_word"],"to":"C03_entry_flags"},"actual_direction":{"visited_from":["C03_entry_word"],"to":"C03_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C03_entry_word","guard":"present","value":{"type":"u32","value":1090323044,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":true,"unit":null},"enable":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C03","edge":"E10","A":{"key":"/cells/C03.E10","raw":{"line":585,"bytes":[92491,94114],"five":[1623,1,0,0,"8dfc2a9c652d"],"payload_bytes":[92504,94113],"payload_five":[1609,0,0,0,"ecba70889e82"]},"sequence_keys":[{"json_pointer":"/cells/C03.E06/output"},{"json_pointer":"/cases/C03/L/value"}]},"B":{"case":"C03","edge":"E10","attribute":"payload","arrow":["C03_entry_word","C03_base_low"],"raw":{"line":739,"bytes":[127433,129903],"five":[2470,1,0,0,"e147d8629f51"],"payload_bytes":[127503,129900],"payload_five":[2397,0,0,0,"aa190ea8ae15"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C03_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[100,2,253,64],"L":[3,0,3,0]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C03_entry_word","C03_in_L"],"to":"C03_base_low"},"actual_direction":{"visited_from":["C03_entry_word","C03_in_L"],"to":"C03_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C03_entry_word","guard":"present","value":{"type":"u32","value":1090323044,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C03_in_L","guard":"present","value":{"type":"u32","value":196611,"unit":null},"offset":128,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":196608,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C03","edge":"E11","A":{"key":"/cells/C03.E11","raw":{"line":586,"bytes":[94114,95724],"five":[1610,1,0,0,"565d0cb51c4e"],"payload_bytes":[94127,95723],"payload_five":[1596,0,0,0,"92915311436f"]},"sequence_keys":[{"json_pointer":"/cells/C03.E06/output"},{"json_pointer":"/cases/C03/O/value"}]},"B":{"case":"C03","edge":"E11","attribute":"payload","arrow":["C03_entry_word","C03_max_low"],"raw":{"line":740,"bytes":[129903,132360],"five":[2457,1,0,0,"d7d4210c0a1c"],"payload_bytes":[129972,132357],"payload_five":[2385,0,0,0,"c68a8a281ca3"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C03_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[100,2,253,64],"O":[192,0,0,0]}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C03_entry_word","C03_in_O"],"to":"C03_max_low"},"actual_direction":{"visited_from":["C03_entry_word","C03_in_O"],"to":"C03_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C03_entry_word","guard":"present","value":{"type":"u32","value":1090323044,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C03_in_O","guard":"present","value":{"type":"u32","value":192,"unit":null},"offset":132,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":192,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C03","edge":"E12","A":{"key":"/cells/C03.E12","raw":{"line":587,"bytes":[95724,97943],"five":[2219,1,0,0,"2c79602d97da"],"payload_bytes":[95737,97942],"payload_five":[2205,0,0,0,"8bc8d30bc23b"]},"sequence_keys":[{"json_pointer":"/cells/C03.E10/output"},{"json_pointer":"/cells/C03.E11/output"}]},"B":{"case":"C03","edge":"E12","attribute":"payload","arrow":["C03_base_low","C03_low_pair"],"raw":{"line":741,"bytes":[132360,135406],"five":[3046,1,0,0,"b6921b3e12d9"],"payload_bytes":[132428,135403],"payload_five":[2975,0,0,0,"72d6357c4d48"]},"sequence_keys":[{"arrow":{"case":"C03","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C03","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[207,207],"bytes":[18911,18985],"five":[74,1,0,0,"2d24f69c6145"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C03_base_low","C03_max_low"],"to":"C03_low_pair"},"actual_direction":{"visited_from":["C03_base_low","C03_max_low"],"to":"C03_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C03_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":196608,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C03_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":192,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":196608,"unit":null},"max_low":{"type":"u32","value":192,"unit":null},"base_is64":{"type":"bool","value":true,"unit":null},"max_is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
```

### C04

```jsonl
{"case":"C04","edge":"E01","A":{"key":"/cells/C04.E01","raw":{"line":588,"bytes":[97943,99250],"five":[1307,1,0,0,"d0ec1107f44d"],"payload_bytes":[97956,99249],"payload_five":[1293,0,0,0,"1f7953289fdc"]},"sequence_keys":[{"json_pointer":"/cases/C04/hdr/value"}]},"B":{"case":"C04","edge":"E01","attribute":"payload","arrow":["C04_in_hdr","C04_header_role"],"raw":{"line":742,"bytes":[135406,137132],"five":[1726,1,0,0,"170214537d6f"],"payload_bytes":[135475,137129],"payload_five":[1654,0,0,0,"d0fe7381676c"]},"sequence_keys":[{"node":"C04_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[1]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C04_in_hdr"],"to":"C04_header_role"},"actual_direction":{"visited_from":["C04_in_hdr"],"to":"C04_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C04_in_hdr","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C04","edge":"E02","A":{"key":"/cells/C04.E02","raw":{"line":589,"bytes":[99250,100194],"five":[944,1,0,0,"66a7e802ec7f"],"payload_bytes":[99263,100193],"payload_five":[930,0,0,0,"93b40d0b30ba"]},"sequence_keys":[{"json_pointer":"/cases/C04/ID/value"}]},"B":{"case":"C04","edge":"E02","attribute":"payload","arrow":["C04_in_ID","C04_capability_id"],"raw":{"line":743,"bytes":[137132,138430],"five":[1298,1,0,0,"ae6b62a602bf"],"payload_bytes":[137202,138427],"payload_five":[1225,0,0,0,"cd290565486e"]},"sequence_keys":[{"node":"C04_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C04_in_ID"],"to":"C04_capability_id"},"actual_direction":{"visited_from":["C04_in_ID"],"to":"C04_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C04_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":176,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C04","edge":"E03","A":{"key":"/cells/C04.E03","raw":{"line":590,"bytes":[100194,101591],"five":[1397,1,0,0,"6d1aee57903d"],"payload_bytes":[100207,101590],"payload_five":[1383,0,0,0,"211b7d823546"]},"sequence_keys":[{"json_pointer":"/cells/C04.E02/output"},{"json_pointer":"/cases/C04/N/value"}]},"B":{"case":"C04","edge":"E03","attribute":"payload","arrow":["C04_capability_id","C04_entry_count"],"raw":{"line":744,"bytes":[138430,140438],"five":[2008,1,0,0,"3f8c4f20124e"],"payload_bytes":[138506,140435],"payload_five":[1929,0,0,0,"0899554e6fed"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C04_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[193]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C04_capability_id","C04_in_N"],"to":"C04_entry_count"},"actual_direction":{"visited_from":["C04_capability_id","C04_in_N"],"to":"C04_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C04_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C04_in_N","guard":"present","value":{"type":"u8","value":193,"unit":null},"offset":178,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C04","edge":"E04","A":{"key":"/cells/C04.E04","raw":{"line":591,"bytes":[101591,104133],"five":[2542,1,0,0,"4a01b57b502b"],"payload_bytes":[101604,104132],"payload_five":[2528,0,0,0,"907c488fc1c7"]},"sequence_keys":[{"json_pointer":"/cells/C04.E01/output"},{"json_pointer":"/cells/C04.E02/output"},{"json_pointer":"/cases/C04/F/value"}]},"B":{"case":"C04","edge":"E04","attribute":"payload","arrow":["C04_header_role","C04_bridge_buses"],"raw":{"line":745,"bytes":[140438,143988],"five":[3550,1,0,0,"a67439f7bcab"],"payload_bytes":[140513,143985],"payload_five":[3472,0,0,0,"3ad90cc598ce"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C04","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C04_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[4,69,32,16]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C04_header_role","C04_capability_id","C04_in_F"],"to":"C04_bridge_buses"},"actual_direction":{"visited_from":["C04_header_role","C04_capability_id","C04_in_F"],"to":"C04_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C04_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C04_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C04_in_F","guard":"present","value":{"type":"u32","value":270550276,"unit":null},"offset":180,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270550276,"unit":null},"secondary":{"type":"u8","value":4,"unit":"bus_number"},"subordinate":{"type":"u8","value":69,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C04","edge":"E05","A":{"key":"/cells/C04.E05","raw":{"line":592,"bytes":[104133,106419],"five":[2286,1,0,0,"600cc3030ced"],"payload_bytes":[104146,106418],"payload_five":[2272,0,0,0,"57b2adfc5f12"]},"sequence_keys":[{"json_pointer":"/cells/C04.E01/output"},{"json_pointer":"/cells/C04.E03/output"},{"json_pointer":"/cases/C04/b/value"}]},"B":{"case":"C04","edge":"E05","attribute":"payload","arrow":["C04_header_role","C04_first_offset"],"raw":{"line":746,"bytes":[143988,147223],"five":[3235,1,0,0,"62a385dca02d"],"payload_bytes":[144063,147220],"payload_five":[3157,0,0,0,"ab6618b31d6e"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C04","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C04_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[176]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C04_header_role","C04_entry_count","C04_in_b"],"to":"C04_first_offset"},"actual_direction":{"visited_from":["C04_header_role","C04_entry_count","C04_in_b"],"to":"C04_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C04_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C04_entry_count","guard":"positive_count","value":{"type":"u8","value":1,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C04_in_b","guard":"present","value":{"type":"u32","value":176,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":184,"unit":"config_byte_offset"},"event_count":1}
{"case":"C04","edge":"E06","A":{"key":"/cells/C04.E06","raw":{"line":593,"bytes":[106419,107909],"five":[1490,1,0,0,"3dce89c3508a"],"payload_bytes":[106432,107908],"payload_five":[1476,0,0,0,"6efbd68f8336"]},"sequence_keys":[{"json_pointer":"/cells/C04.E05/output"},{"json_pointer":"/cases/C04/H/value"}]},"B":{"case":"C04","edge":"E06","attribute":"payload","arrow":["C04_first_offset","C04_entry_word"],"raw":{"line":747,"bytes":[147223,149410],"five":[2187,1,0,0,"d0143e561865"],"payload_bytes":[147297,149407],"payload_five":[2110,0,0,0,"943547261a5a"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C04_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[127,3,252,128]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C04_first_offset","C04_in_H"],"to":"C04_entry_word"},"actual_direction":{"visited_from":["C04_first_offset","C04_in_H"],"to":"C04_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C04_first_offset","guard":"present","value":{"type":"u32","value":184,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C04_in_H","guard":"present","value":{"type":"u32","value":2163999615,"unit":null},"offset":184,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":2163999615,"unit":null},"event_count":1}
{"case":"C04","edge":"E07","A":{"key":"/cells/C04.E07","raw":{"line":594,"bytes":[107909,109244],"five":[1335,1,0,0,"78eadac10f6a"],"payload_bytes":[107922,109243],"payload_five":[1321,0,0,0,"63674ae73f17"]},"sequence_keys":[{"json_pointer":"/cells/C04.E06/output"}]},"B":{"case":"C04","edge":"E07","attribute":"payload","arrow":["C04_entry_word","C04_size_indicator"],"raw":{"line":748,"bytes":[149410,151386],"five":[1976,1,0,0,"f7beb17e4113"],"payload_bytes":[149486,151383],"payload_five":[1897,0,0,0,"1c5fdeda4dce"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[127,3,252,128]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C04_entry_word"],"to":"C04_size_indicator"},"actual_direction":{"visited_from":["C04_entry_word"],"to":"C04_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C04_entry_word","guard":"present","value":{"type":"u32","value":2163999615,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":7,"unit":null},"BEI":{"type":"u8","value":7,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"ENI","index":null},"unit":null}},"unit":null},"event_count":1}
{"case":"C04","edge":"E08","A":{"key":"/cells/C04.E08","raw":{"line":595,"bytes":[109244,110682],"five":[1438,1,0,0,"852dd719ed71"],"payload_bytes":[109257,110681],"payload_five":[1424,0,0,0,"5e2b1f27c591"]},"sequence_keys":[{"json_pointer":"/cells/C04.E06/output"}]},"B":{"case":"C04","edge":"E08","attribute":"payload","arrow":["C04_entry_word","C04_properties"],"raw":{"line":749,"bytes":[151386,153469],"five":[2083,1,0,0,"436b0fbbeb88"],"payload_bytes":[151458,153466],"payload_five":[2008,0,0,0,"71126817ed4d"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[127,3,252,128]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C04_entry_word"],"to":"C04_properties"},"actual_direction":{"visited_from":["C04_entry_word"],"to":"C04_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C04_entry_word","guard":"present","value":{"type":"u32","value":2163999615,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":3,"unit":null},"PP_class":{"type":"enum","value":"vf_mem_prefetch","unit":null},"SP":{"type":"u8","value":252,"unit":null},"SP_class":{"type":"enum","value":"reserved","unit":null}},"unit":null},"event_count":1}
{"case":"C04","edge":"E09","A":{"key":"/cells/C04.E09","raw":{"line":596,"bytes":[110682,111906],"five":[1224,1,0,0,"02afa3094d4f"],"payload_bytes":[110695,111905],"payload_five":[1210,0,0,0,"ee7a98dc9faf"]},"sequence_keys":[{"json_pointer":"/cells/C04.E06/output"}]},"B":{"case":"C04","edge":"E09","attribute":"payload","arrow":["C04_entry_word","C04_entry_flags"],"raw":{"line":750,"bytes":[153469,155286],"five":[1817,1,0,0,"729d62fa1764"],"payload_bytes":[153542,155283],"payload_five":[1741,0,0,0,"0c2d211d4424"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[127,3,252,128]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C04_entry_word"],"to":"C04_entry_flags"},"actual_direction":{"visited_from":["C04_entry_word"],"to":"C04_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C04_entry_word","guard":"present","value":{"type":"u32","value":2163999615,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":false,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C04","edge":"E10","A":{"key":"/cells/C04.E10","raw":{"line":597,"bytes":[111906,113531],"five":[1625,1,0,0,"0c946bae0891"],"payload_bytes":[111919,113530],"payload_five":[1611,0,0,0,"e599c69120d8"]},"sequence_keys":[{"json_pointer":"/cells/C04.E06/output"},{"json_pointer":"/cases/C04/L/value"}]},"B":{"case":"C04","edge":"E10","attribute":"payload","arrow":["C04_entry_word","C04_base_low"],"raw":{"line":751,"bytes":[155286,157759],"five":[2473,1,0,0,"732f4fccc980"],"payload_bytes":[155356,157756],"payload_five":[2400,0,0,0,"68c60b3b8dd0"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C04_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[127,3,252,128],"L":[0,0,4,0]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C04_entry_word","C04_in_L"],"to":"C04_base_low"},"actual_direction":{"visited_from":["C04_entry_word","C04_in_L"],"to":"C04_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C04_entry_word","guard":"present","value":{"type":"u32","value":2163999615,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C04_in_L","guard":"present","value":{"type":"u32","value":262144,"unit":null},"offset":188,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":262144,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C04","edge":"E11","A":{"key":"/cells/C04.E11","raw":{"line":598,"bytes":[113531,115139],"five":[1608,1,0,0,"dc419787fdda"],"payload_bytes":[113544,115138],"payload_five":[1594,0,0,0,"03f5ad28fa8a"]},"sequence_keys":[{"json_pointer":"/cells/C04.E06/output"},{"json_pointer":"/cases/C04/O/value"}]},"B":{"case":"C04","edge":"E11","attribute":"payload","arrow":["C04_entry_word","C04_max_low"],"raw":{"line":752,"bytes":[157759,160213],"five":[2454,1,0,0,"e8f529c698c1"],"payload_bytes":[157828,160210],"payload_five":[2382,0,0,0,"6f7de02b0efb"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C04_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[127,3,252,128],"O":[3,1,0,0]}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C04_entry_word","C04_in_O"],"to":"C04_max_low"},"actual_direction":{"visited_from":["C04_entry_word","C04_in_O"],"to":"C04_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C04_entry_word","guard":"present","value":{"type":"u32","value":2163999615,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C04_in_O","guard":"present","value":{"type":"u32","value":259,"unit":null},"offset":192,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":256,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C04","edge":"E12","A":{"key":"/cells/C04.E12","raw":{"line":599,"bytes":[115139,117358],"five":[2219,1,0,0,"d87216ac36bc"],"payload_bytes":[115152,117357],"payload_five":[2205,0,0,0,"9a3957538ae2"]},"sequence_keys":[{"json_pointer":"/cells/C04.E10/output"},{"json_pointer":"/cells/C04.E11/output"}]},"B":{"case":"C04","edge":"E12","attribute":"payload","arrow":["C04_base_low","C04_low_pair"],"raw":{"line":753,"bytes":[160213,163259],"five":[3046,1,0,0,"8f5d2d5c4f74"],"payload_bytes":[160281,163256],"payload_five":[2975,0,0,0,"69b01198f133"]},"sequence_keys":[{"arrow":{"case":"C04","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C04","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[208,208],"bytes":[18985,19064],"five":[79,1,0,0,"22b36fd89b18"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C04_base_low","C04_max_low"],"to":"C04_low_pair"},"actual_direction":{"visited_from":["C04_base_low","C04_max_low"],"to":"C04_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C04_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":262144,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C04_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":256,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":262144,"unit":null},"max_low":{"type":"u32","value":256,"unit":null},"base_is64":{"type":"bool","value":false,"unit":null},"max_is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
```

### C05

```jsonl
{"case":"C05","edge":"E01","A":{"key":"/cells/C05.E01","raw":{"line":600,"bytes":[117358,118665],"five":[1307,1,0,0,"46227d82b3ee"],"payload_bytes":[117371,118664],"payload_five":[1293,0,0,0,"1e6690fd9345"]},"sequence_keys":[{"json_pointer":"/cases/C05/hdr/value"}]},"B":{"case":"C05","edge":"E01","attribute":"payload","arrow":["C05_in_hdr","C05_header_role"],"raw":{"line":754,"bytes":[163259,164985],"five":[1726,1,0,0,"accffac18f8b"],"payload_bytes":[163328,164982],"payload_five":[1654,0,0,0,"df7c08cadc41"]},"sequence_keys":[{"node":"C05_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[0]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C05_in_hdr"],"to":"C05_header_role"},"actual_direction":{"visited_from":["C05_in_hdr"],"to":"C05_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C05_in_hdr","guard":"present","value":{"type":"u8","value":0,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C05","edge":"E02","A":{"key":"/cells/C05.E02","raw":{"line":601,"bytes":[118665,119608],"five":[943,1,0,0,"bb86ebd4c64c"],"payload_bytes":[118678,119607],"payload_five":[929,0,0,0,"3de5b4ecfe5e"]},"sequence_keys":[{"json_pointer":"/cases/C05/ID/value"}]},"B":{"case":"C05","edge":"E02","attribute":"payload","arrow":["C05_in_ID","C05_capability_id"],"raw":{"line":755,"bytes":[164985,166282],"five":[1297,1,0,0,"ec982eea9beb"],"payload_bytes":[165055,166279],"payload_five":[1224,0,0,0,"9633e17d6696"]},"sequence_keys":[{"node":"C05_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C05_in_ID"],"to":"C05_capability_id"},"actual_direction":{"visited_from":["C05_in_ID"],"to":"C05_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C05_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":64,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C05","edge":"E03","A":{"key":"/cells/C05.E03","raw":{"line":602,"bytes":[119608,121000],"five":[1392,1,0,0,"8409c739f6b4"],"payload_bytes":[119621,120999],"payload_five":[1378,0,0,0,"68c3c9325ac2"]},"sequence_keys":[{"json_pointer":"/cells/C05.E02/output"},{"json_pointer":"/cases/C05/N/value"}]},"B":{"case":"C05","edge":"E03","attribute":"payload","arrow":["C05_capability_id","C05_entry_count"],"raw":{"line":756,"bytes":[166282,168283],"five":[2001,1,0,0,"4cf02fdc615e"],"payload_bytes":[166358,168280],"payload_five":[1922,0,0,0,"2d9ab72f36e6"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C05_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[1]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C05_capability_id","C05_in_N"],"to":"C05_entry_count"},"actual_direction":{"visited_from":["C05_capability_id","C05_in_N"],"to":"C05_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C05_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C05_in_N","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":66,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C05","edge":"E04","A":{"key":"/cells/C05.E04","raw":{"line":603,"bytes":[121000,122770],"five":[1770,1,0,0,"8866b43b68a8"],"payload_bytes":[121013,122769],"payload_five":[1756,0,0,0,"18bc5d5d6f9e"]},"sequence_keys":[{"json_pointer":"/cells/C05.E01/output"},{"json_pointer":"/cells/C05.E02/output"},{"json_pointer":"/cases/C05/F/value"}]},"B":{"case":"C05","edge":"E04","attribute":"payload","arrow":["C05_header_role","C05_bridge_buses"],"raw":{"line":757,"bytes":[168283,170705],"five":[2422,1,0,0,"b3856b2d6cf7"],"payload_bytes":[168358,170702],"payload_five":[2344,0,0,0,"e3adbbcbd4df"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C05","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C05_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C05_header_role","C05_capability_id","C05_in_F"],"to":"C05_bridge_buses"},"actual_direction":{"visited_from":["C05_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C05_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C05","edge":"E05","A":{"key":"/cells/C05.E05","raw":{"line":604,"bytes":[122770,125052],"five":[2282,1,0,0,"fc96f07ecdc8"],"payload_bytes":[122783,125051],"payload_five":[2268,0,0,0,"a0f40160cd4e"]},"sequence_keys":[{"json_pointer":"/cells/C05.E01/output"},{"json_pointer":"/cells/C05.E03/output"},{"json_pointer":"/cases/C05/b/value"}]},"B":{"case":"C05","edge":"E05","attribute":"payload","arrow":["C05_header_role","C05_first_offset"],"raw":{"line":758,"bytes":[170705,173935],"five":[3230,1,0,0,"7a0bb5fbe761"],"payload_bytes":[170780,173932],"payload_five":[3152,0,0,0,"74526630515b"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C05","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C05_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[64]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C05_header_role","C05_entry_count","C05_in_b"],"to":"C05_first_offset"},"actual_direction":{"visited_from":["C05_header_role","C05_entry_count","C05_in_b"],"to":"C05_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C05_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C05_entry_count","guard":"positive_count","value":{"type":"u8","value":1,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C05_in_b","guard":"present","value":{"type":"u32","value":64,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":68,"unit":"config_byte_offset"},"event_count":1}
{"case":"C05","edge":"E06","A":{"key":"/cells/C05.E06","raw":{"line":605,"bytes":[125052,126538],"five":[1486,1,0,0,"304e54cf0a46"],"payload_bytes":[125065,126537],"payload_five":[1472,0,0,0,"6ca7a7f02f73"]},"sequence_keys":[{"json_pointer":"/cells/C05.E05/output"},{"json_pointer":"/cases/C05/H/value"}]},"B":{"case":"C05","edge":"E06","attribute":"payload","arrow":["C05_first_offset","C05_entry_word"],"raw":{"line":759,"bytes":[173935,176114],"five":[2179,1,0,0,"e8efa745f88d"],"payload_bytes":[174009,176111],"payload_five":[2102,0,0,0,"fe1fc05b6704"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C05_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[130,4,8,192]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C05_first_offset","C05_in_H"],"to":"C05_entry_word"},"actual_direction":{"visited_from":["C05_first_offset","C05_in_H"],"to":"C05_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C05_first_offset","guard":"present","value":{"type":"u32","value":68,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C05_in_H","guard":"present","value":{"type":"u32","value":3221750914,"unit":null},"offset":68,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":3221750914,"unit":null},"event_count":1}
{"case":"C05","edge":"E07","A":{"key":"/cells/C05.E07","raw":{"line":606,"bytes":[126538,127893],"five":[1355,1,0,0,"d3aec4d333e0"],"payload_bytes":[126551,127892],"payload_five":[1341,0,0,0,"03ac65995d72"]},"sequence_keys":[{"json_pointer":"/cells/C05.E06/output"}]},"B":{"case":"C05","edge":"E07","attribute":"payload","arrow":["C05_entry_word","C05_size_indicator"],"raw":{"line":760,"bytes":[176114,178108],"five":[1994,1,0,0,"78ce14a14b4c"],"payload_bytes":[176190,178105],"payload_five":[1915,0,0,0,"ef381d5963a2"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[130,4,8,192]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C05_entry_word"],"to":"C05_size_indicator"},"actual_direction":{"visited_from":["C05_entry_word"],"to":"C05_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C05_entry_word","guard":"present","value":{"type":"u32","value":3221750914,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":2,"unit":null},"BEI":{"type":"u8","value":8,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"expansion_ROM","index":null},"unit":null}},"unit":null},"event_count":1}
{"case":"C05","edge":"E08","A":{"key":"/cells/C05.E08","raw":{"line":607,"bytes":[127893,129333],"five":[1440,1,0,0,"66b55db70db1"],"payload_bytes":[127906,129332],"payload_five":[1426,0,0,0,"dc3a3000cc89"]},"sequence_keys":[{"json_pointer":"/cells/C05.E06/output"}]},"B":{"case":"C05","edge":"E08","attribute":"payload","arrow":["C05_entry_word","C05_properties"],"raw":{"line":761,"bytes":[178108,180191],"five":[2083,1,0,0,"ba5ec9ab1db5"],"payload_bytes":[178180,180188],"payload_five":[2008,0,0,0,"937281ec1d0b"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[130,4,8,192]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C05_entry_word"],"to":"C05_properties"},"actual_direction":{"visited_from":["C05_entry_word"],"to":"C05_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C05_entry_word","guard":"present","value":{"type":"u32","value":3221750914,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":4,"unit":null},"PP_class":{"type":"enum","value":"vf_mem_nonprefetch","unit":null},"SP":{"type":"u8","value":8,"unit":null},"SP_class":{"type":"enum","value":"reserved","unit":null}},"unit":null},"event_count":1}
{"case":"C05","edge":"E09","A":{"key":"/cells/C05.E09","raw":{"line":608,"bytes":[129333,130555],"five":[1222,1,0,0,"a71386ee14ab"],"payload_bytes":[129346,130554],"payload_five":[1208,0,0,0,"8881e5b7acc5"]},"sequence_keys":[{"json_pointer":"/cells/C05.E06/output"}]},"B":{"case":"C05","edge":"E09","attribute":"payload","arrow":["C05_entry_word","C05_entry_flags"],"raw":{"line":762,"bytes":[180191,182004],"five":[1813,1,0,0,"f544d1f4d66d"],"payload_bytes":[180264,182001],"payload_five":[1737,0,0,0,"753399d4331e"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[130,4,8,192]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C05_entry_word"],"to":"C05_entry_flags"},"actual_direction":{"visited_from":["C05_entry_word"],"to":"C05_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C05_entry_word","guard":"present","value":{"type":"u32","value":3221750914,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":true,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C05","edge":"E10","A":{"key":"/cells/C05.E10","raw":{"line":609,"bytes":[130555,132178],"five":[1623,1,0,0,"446f86303c9d"],"payload_bytes":[130568,132177],"payload_five":[1609,0,0,0,"cc63e4d9bf77"]},"sequence_keys":[{"json_pointer":"/cells/C05.E06/output"},{"json_pointer":"/cases/C05/L/value"}]},"B":{"case":"C05","edge":"E10","attribute":"payload","arrow":["C05_entry_word","C05_base_low"],"raw":{"line":763,"bytes":[182004,184473],"five":[2469,1,0,0,"26edc08e6809"],"payload_bytes":[182074,184470],"payload_five":[2396,0,0,0,"23bc07fadff0"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C05_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[130,4,8,192],"L":[1,0,5,0]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C05_entry_word","C05_in_L"],"to":"C05_base_low"},"actual_direction":{"visited_from":["C05_entry_word","C05_in_L"],"to":"C05_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C05_entry_word","guard":"present","value":{"type":"u32","value":3221750914,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C05_in_L","guard":"present","value":{"type":"u32","value":327681,"unit":null},"offset":72,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":327680,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C05","edge":"E11","A":{"key":"/cells/C05.E11","raw":{"line":610,"bytes":[132178,133784],"five":[1606,1,0,0,"869af5315207"],"payload_bytes":[132191,133783],"payload_five":[1592,0,0,0,"4ded1ee1d57a"]},"sequence_keys":[{"json_pointer":"/cells/C05.E06/output"},{"json_pointer":"/cases/C05/O/value"}]},"B":{"case":"C05","edge":"E11","attribute":"payload","arrow":["C05_entry_word","C05_max_low"],"raw":{"line":764,"bytes":[184473,186924],"five":[2451,1,0,0,"aa030ce1b10a"],"payload_bytes":[184542,186921],"payload_five":[2379,0,0,0,"b93789ba4e7f"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C05_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[130,4,8,192],"O":[66,1,0,0]}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C05_entry_word","C05_in_O"],"to":"C05_max_low"},"actual_direction":{"visited_from":["C05_entry_word","C05_in_O"],"to":"C05_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C05_entry_word","guard":"present","value":{"type":"u32","value":3221750914,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C05_in_O","guard":"present","value":{"type":"u32","value":322,"unit":null},"offset":76,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":320,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C05","edge":"E12","A":{"key":"/cells/C05.E12","raw":{"line":611,"bytes":[133784,136003],"five":[2219,1,0,0,"aa1abc6e76ee"],"payload_bytes":[133797,136002],"payload_five":[2205,0,0,0,"ca79cdc42b91"]},"sequence_keys":[{"json_pointer":"/cells/C05.E10/output"},{"json_pointer":"/cells/C05.E11/output"}]},"B":{"case":"C05","edge":"E12","attribute":"payload","arrow":["C05_base_low","C05_low_pair"],"raw":{"line":765,"bytes":[186924,189970],"five":[3046,1,0,0,"2de38b0411f3"],"payload_bytes":[186992,189967],"payload_five":[2975,0,0,0,"dc8739e2188e"]},"sequence_keys":[{"arrow":{"case":"C05","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C05","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[209,209],"bytes":[19064,19138],"five":[74,1,0,0,"2272b1e68124"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C05_base_low","C05_max_low"],"to":"C05_low_pair"},"actual_direction":{"visited_from":["C05_base_low","C05_max_low"],"to":"C05_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C05_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":327680,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C05_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":320,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":327680,"unit":null},"max_low":{"type":"u32","value":320,"unit":null},"base_is64":{"type":"bool","value":false,"unit":null},"max_is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
```

### C06

```jsonl
{"case":"C06","edge":"E01","A":{"key":"/cells/C06.E01","raw":{"line":612,"bytes":[136003,137312],"five":[1309,1,0,0,"48a040cd69cc"],"payload_bytes":[136016,137311],"payload_five":[1295,0,0,0,"a9f0c447a66e"]},"sequence_keys":[{"json_pointer":"/cases/C06/hdr/value"}]},"B":{"case":"C06","edge":"E01","attribute":"payload","arrow":["C06_in_hdr","C06_header_role"],"raw":{"line":766,"bytes":[189970,191700],"five":[1730,1,0,0,"66f44a63eca0"],"payload_bytes":[190039,191697],"payload_five":[1658,0,0,0,"95a16e5470ce"]},"sequence_keys":[{"node":"C06_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[129]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C06_in_hdr"],"to":"C06_header_role"},"actual_direction":{"visited_from":["C06_in_hdr"],"to":"C06_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C06_in_hdr","guard":"present","value":{"type":"u8","value":129,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C06","edge":"E02","A":{"key":"/cells/C06.E02","raw":{"line":613,"bytes":[137312,138255],"five":[943,1,0,0,"ea95609e9a58"],"payload_bytes":[137325,138254],"payload_five":[929,0,0,0,"3d73cda996d9"]},"sequence_keys":[{"json_pointer":"/cases/C06/ID/value"}]},"B":{"case":"C06","edge":"E02","attribute":"payload","arrow":["C06_in_ID","C06_capability_id"],"raw":{"line":767,"bytes":[191700,192997],"five":[1297,1,0,0,"9873c0d493c5"],"payload_bytes":[191770,192994],"payload_five":[1224,0,0,0,"3bd8bb21b37b"]},"sequence_keys":[{"node":"C06_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C06_in_ID"],"to":"C06_capability_id"},"actual_direction":{"visited_from":["C06_in_ID"],"to":"C06_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C06_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":88,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C06","edge":"E03","A":{"key":"/cells/C06.E03","raw":{"line":614,"bytes":[138255,139651],"five":[1396,1,0,0,"f8191ca7a7bd"],"payload_bytes":[138268,139650],"payload_five":[1382,0,0,0,"e72a6487bdbf"]},"sequence_keys":[{"json_pointer":"/cells/C06.E02/output"},{"json_pointer":"/cases/C06/N/value"}]},"B":{"case":"C06","edge":"E03","attribute":"payload","arrow":["C06_capability_id","C06_entry_count"],"raw":{"line":768,"bytes":[192997,195004],"five":[2007,1,0,0,"314822653414"],"payload_bytes":[193073,195001],"payload_five":[1928,0,0,0,"2f4d1d3efbbe"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C06_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[131]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C06_capability_id","C06_in_N"],"to":"C06_entry_count"},"actual_direction":{"visited_from":["C06_capability_id","C06_in_N"],"to":"C06_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C06_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C06_in_N","guard":"present","value":{"type":"u8","value":131,"unit":null},"offset":90,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":3,"unit":"entries"},"event_count":1}
{"case":"C06","edge":"E04","A":{"key":"/cells/C06.E04","raw":{"line":615,"bytes":[139651,142190],"five":[2539,1,0,0,"99c75ff5972f"],"payload_bytes":[139664,142189],"payload_five":[2525,0,0,0,"0d2736c8572b"]},"sequence_keys":[{"json_pointer":"/cells/C06.E01/output"},{"json_pointer":"/cells/C06.E02/output"},{"json_pointer":"/cases/C06/F/value"}]},"B":{"case":"C06","edge":"E04","attribute":"payload","arrow":["C06_header_role","C06_bridge_buses"],"raw":{"line":769,"bytes":[195004,198551],"five":[3547,1,0,0,"c51fda394318"],"payload_bytes":[195079,198548],"payload_five":[3469,0,0,0,"345a729ddd99"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C06","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C06_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[6,71,32,16]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C06_header_role","C06_capability_id","C06_in_F"],"to":"C06_bridge_buses"},"actual_direction":{"visited_from":["C06_header_role","C06_capability_id","C06_in_F"],"to":"C06_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C06_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C06_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C06_in_F","guard":"present","value":{"type":"u32","value":270550790,"unit":null},"offset":92,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270550790,"unit":null},"secondary":{"type":"u8","value":6,"unit":"bus_number"},"subordinate":{"type":"u8","value":71,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C06","edge":"E05","A":{"key":"/cells/C06.E05","raw":{"line":616,"bytes":[142190,144470],"five":[2280,1,0,0,"757211393aea"],"payload_bytes":[142203,144469],"payload_five":[2266,0,0,0,"295f4a802885"]},"sequence_keys":[{"json_pointer":"/cells/C06.E01/output"},{"json_pointer":"/cells/C06.E03/output"},{"json_pointer":"/cases/C06/b/value"}]},"B":{"case":"C06","edge":"E05","attribute":"payload","arrow":["C06_header_role","C06_first_offset"],"raw":{"line":770,"bytes":[198551,201779],"five":[3228,1,0,0,"6eaa5eb0b8e3"],"payload_bytes":[198626,201776],"payload_five":[3150,0,0,0,"44ecf4e17755"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C06","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C06_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[88]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C06_header_role","C06_entry_count","C06_in_b"],"to":"C06_first_offset"},"actual_direction":{"visited_from":["C06_header_role","C06_entry_count","C06_in_b"],"to":"C06_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C06_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C06_entry_count","guard":"positive_count","value":{"type":"u8","value":3,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C06_in_b","guard":"present","value":{"type":"u32","value":88,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":96,"unit":"config_byte_offset"},"event_count":1}
{"case":"C06","edge":"E06","A":{"key":"/cells/C06.E06","raw":{"line":617,"bytes":[144470,145940],"five":[1470,1,0,0,"1ee6fa7697ae"],"payload_bytes":[144483,145939],"payload_five":[1456,0,0,0,"4fbf9106910c"]},"sequence_keys":[{"json_pointer":"/cells/C06.E05/output"},{"json_pointer":"/cases/C06/H/value"}]},"B":{"case":"C06","edge":"E06","attribute":"payload","arrow":["C06_first_offset","C06_entry_word"],"raw":{"line":771,"bytes":[201779,203938],"five":[2159,1,0,0,"9988845cbee7"],"payload_bytes":[201853,203935],"payload_five":[2082,0,0,0,"6e2188e16b8c"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C06_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[147,5,7,0]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C06_first_offset","C06_in_H"],"to":"C06_entry_word"},"actual_direction":{"visited_from":["C06_first_offset","C06_in_H"],"to":"C06_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C06_first_offset","guard":"present","value":{"type":"u32","value":96,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C06_in_H","guard":"present","value":{"type":"u32","value":460179,"unit":null},"offset":96,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":460179,"unit":null},"event_count":1}
{"case":"C06","edge":"E07","A":{"key":"/cells/C06.E07","raw":{"line":618,"bytes":[145940,147267],"five":[1327,1,0,0,"60405f9729bf"],"payload_bytes":[145953,147266],"payload_five":[1313,0,0,0,"692e47e9dfc0"]},"sequence_keys":[{"json_pointer":"/cells/C06.E06/output"}]},"B":{"case":"C06","edge":"E07","attribute":"payload","arrow":["C06_entry_word","C06_size_indicator"],"raw":{"line":772,"bytes":[203938,205902],"five":[1964,1,0,0,"57bb9ac1edb9"],"payload_bytes":[204014,205899],"payload_five":[1885,0,0,0,"a47867a63a0a"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[147,5,7,0]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C06_entry_word"],"to":"C06_size_indicator"},"actual_direction":{"visited_from":["C06_entry_word"],"to":"C06_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C06_entry_word","guard":"present","value":{"type":"u32","value":460179,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":3,"unit":null},"BEI":{"type":"u8","value":9,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"VF_BAR","index":0},"unit":null}},"unit":null},"event_count":1}
{"case":"C06","edge":"E08","A":{"key":"/cells/C06.E08","raw":{"line":619,"bytes":[147267,148709],"five":[1442,1,0,0,"81f746f09b7d"],"payload_bytes":[147280,148708],"payload_five":[1428,0,0,0,"379bb5fa24a1"]},"sequence_keys":[{"json_pointer":"/cells/C06.E06/output"}]},"B":{"case":"C06","edge":"E08","attribute":"payload","arrow":["C06_entry_word","C06_properties"],"raw":{"line":773,"bytes":[205902,207985],"five":[2083,1,0,0,"1fbcb979423d"],"payload_bytes":[205974,207982],"payload_five":[2008,0,0,0,"7de5307b3d5a"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[147,5,7,0]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C06_entry_word"],"to":"C06_properties"},"actual_direction":{"visited_from":["C06_entry_word"],"to":"C06_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C06_entry_word","guard":"present","value":{"type":"u32","value":460179,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":5,"unit":null},"PP_class":{"type":"enum","value":"bridge_mem_nonprefetch","unit":null},"SP":{"type":"u8","value":7,"unit":null},"SP_class":{"type":"enum","value":"bridge_io","unit":null}},"unit":null},"event_count":1}
{"case":"C06","edge":"E09","A":{"key":"/cells/C06.E09","raw":{"line":620,"bytes":[148709,149927],"five":[1218,1,0,0,"fffe1bd2405c"],"payload_bytes":[148722,149926],"payload_five":[1204,0,0,0,"5b1fe7869003"]},"sequence_keys":[{"json_pointer":"/cells/C06.E06/output"}]},"B":{"case":"C06","edge":"E09","attribute":"payload","arrow":["C06_entry_word","C06_entry_flags"],"raw":{"line":774,"bytes":[207985,209792],"five":[1807,1,0,0,"7aaa7f05a270"],"payload_bytes":[208058,209789],"payload_five":[1731,0,0,0,"daaec29f6781"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[147,5,7,0]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C06_entry_word"],"to":"C06_entry_flags"},"actual_direction":{"visited_from":["C06_entry_word"],"to":"C06_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C06_entry_word","guard":"present","value":{"type":"u32","value":460179,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":false,"unit":null},"enable":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C06","edge":"E10","A":{"key":"/cells/C06.E10","raw":{"line":621,"bytes":[149927,151542],"five":[1615,1,0,0,"8fe3aee3f863"],"payload_bytes":[149940,151541],"payload_five":[1601,0,0,0,"f6ea77f6e4d3"]},"sequence_keys":[{"json_pointer":"/cells/C06.E06/output"},{"json_pointer":"/cases/C06/L/value"}]},"B":{"case":"C06","edge":"E10","attribute":"payload","arrow":["C06_entry_word","C06_base_low"],"raw":{"line":775,"bytes":[209792,212251],"five":[2459,1,0,0,"59cc987cdacb"],"payload_bytes":[209862,212248],"payload_five":[2386,0,0,0,"b9b597c77668"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C06_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[147,5,7,0],"L":[2,0,6,0]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C06_entry_word","C06_in_L"],"to":"C06_base_low"},"actual_direction":{"visited_from":["C06_entry_word","C06_in_L"],"to":"C06_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C06_entry_word","guard":"present","value":{"type":"u32","value":460179,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C06_in_L","guard":"present","value":{"type":"u32","value":393218,"unit":null},"offset":100,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":393216,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C06","edge":"E11","A":{"key":"/cells/C06.E11","raw":{"line":622,"bytes":[151542,153144],"five":[1602,1,0,0,"c566bcf0009b"],"payload_bytes":[151555,153143],"payload_five":[1588,0,0,0,"3095c8d16b0b"]},"sequence_keys":[{"json_pointer":"/cells/C06.E06/output"},{"json_pointer":"/cases/C06/O/value"}]},"B":{"case":"C06","edge":"E11","attribute":"payload","arrow":["C06_entry_word","C06_max_low"],"raw":{"line":776,"bytes":[212251,214697],"five":[2446,1,0,0,"c78577cd9acb"],"payload_bytes":[212320,214694],"payload_five":[2374,0,0,0,"eaf0746cd8be"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C06_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[147,5,7,0],"O":[129,1,0,0]}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C06_entry_word","C06_in_O"],"to":"C06_max_low"},"actual_direction":{"visited_from":["C06_entry_word","C06_in_O"],"to":"C06_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C06_entry_word","guard":"present","value":{"type":"u32","value":460179,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C06_in_O","guard":"present","value":{"type":"u32","value":385,"unit":null},"offset":104,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":384,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C06","edge":"E12","A":{"key":"/cells/C06.E12","raw":{"line":623,"bytes":[153144,155363],"five":[2219,1,0,0,"61ccfd852d20"],"payload_bytes":[153157,155362],"payload_five":[2205,0,0,0,"7a3d8df0b795"]},"sequence_keys":[{"json_pointer":"/cells/C06.E10/output"},{"json_pointer":"/cells/C06.E11/output"}]},"B":{"case":"C06","edge":"E12","attribute":"payload","arrow":["C06_base_low","C06_low_pair"],"raw":{"line":777,"bytes":[214697,217743],"five":[3046,1,0,0,"925fa7814ed8"],"payload_bytes":[214765,217740],"payload_five":[2975,0,0,0,"6dfa1b29b2f9"]},"sequence_keys":[{"arrow":{"case":"C06","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C06","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[210,210],"bytes":[19138,19217],"five":[79,1,0,0,"4356d7a4f053"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C06_base_low","C06_max_low"],"to":"C06_low_pair"},"actual_direction":{"visited_from":["C06_base_low","C06_max_low"],"to":"C06_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C06_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":393216,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C06_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":384,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":393216,"unit":null},"max_low":{"type":"u32","value":384,"unit":null},"base_is64":{"type":"bool","value":true,"unit":null},"max_is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
```

### C07

```jsonl
{"case":"C07","edge":"E01","A":{"key":"/cells/C07.E01","raw":{"line":624,"bytes":[155363,156672],"five":[1309,1,0,0,"38e7183c25a4"],"payload_bytes":[155376,156671],"payload_five":[1295,0,0,0,"623802895ba4"]},"sequence_keys":[{"json_pointer":"/cases/C07/hdr/value"}]},"B":{"case":"C07","edge":"E01","attribute":"payload","arrow":["C07_in_hdr","C07_header_role"],"raw":{"line":778,"bytes":[217743,219473],"five":[1730,1,0,0,"2bbe028426ac"],"payload_bytes":[217812,219470],"payload_five":[1658,0,0,0,"6dff27b00dcd"]},"sequence_keys":[{"node":"C07_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[128]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C07_in_hdr"],"to":"C07_header_role"},"actual_direction":{"visited_from":["C07_in_hdr"],"to":"C07_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C07_in_hdr","guard":"present","value":{"type":"u8","value":128,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C07","edge":"E02","A":{"key":"/cells/C07.E02","raw":{"line":625,"bytes":[156672,157616],"five":[944,1,0,0,"881cbfe5d3a9"],"payload_bytes":[156685,157615],"payload_five":[930,0,0,0,"5147e3cf8fcd"]},"sequence_keys":[{"json_pointer":"/cases/C07/ID/value"}]},"B":{"case":"C07","edge":"E02","attribute":"payload","arrow":["C07_in_ID","C07_capability_id"],"raw":{"line":779,"bytes":[219473,220771],"five":[1298,1,0,0,"9e17b4b4f77b"],"payload_bytes":[219543,220768],"payload_five":[1225,0,0,0,"4efc022b3501"]},"sequence_keys":[{"node":"C07_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C07_in_ID"],"to":"C07_capability_id"},"actual_direction":{"visited_from":["C07_in_ID"],"to":"C07_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C07_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":120,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C07","edge":"E03","A":{"key":"/cells/C07.E03","raw":{"line":626,"bytes":[157616,159013],"five":[1397,1,0,0,"166f216ff037"],"payload_bytes":[157629,159012],"payload_five":[1383,0,0,0,"21379344313e"]},"sequence_keys":[{"json_pointer":"/cells/C07.E02/output"},{"json_pointer":"/cases/C07/N/value"}]},"B":{"case":"C07","edge":"E03","attribute":"payload","arrow":["C07_capability_id","C07_entry_count"],"raw":{"line":780,"bytes":[220771,222778],"five":[2007,1,0,0,"0505d8cde6c9"],"payload_bytes":[220847,222775],"payload_five":[1928,0,0,0,"e2ccebee7669"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C07_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[63]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C07_capability_id","C07_in_N"],"to":"C07_entry_count"},"actual_direction":{"visited_from":["C07_capability_id","C07_in_N"],"to":"C07_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C07_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C07_in_N","guard":"present","value":{"type":"u8","value":63,"unit":null},"offset":122,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":63,"unit":"entries"},"event_count":1}
{"case":"C07","edge":"E04","A":{"key":"/cells/C07.E04","raw":{"line":627,"bytes":[159013,160780],"five":[1767,1,0,0,"70434ed55612"],"payload_bytes":[159026,160779],"payload_five":[1753,0,0,0,"5affa1614994"]},"sequence_keys":[{"json_pointer":"/cells/C07.E01/output"},{"json_pointer":"/cells/C07.E02/output"},{"json_pointer":"/cases/C07/F/value"}]},"B":{"case":"C07","edge":"E04","attribute":"payload","arrow":["C07_header_role","C07_bridge_buses"],"raw":{"line":781,"bytes":[222778,225197],"five":[2419,1,0,0,"a025a908b7b7"],"payload_bytes":[222853,225194],"payload_five":[2341,0,0,0,"174498622083"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C07","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C07_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C07_header_role","C07_capability_id","C07_in_F"],"to":"C07_bridge_buses"},"actual_direction":{"visited_from":["C07_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C07_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C07","edge":"E05","A":{"key":"/cells/C07.E05","raw":{"line":628,"bytes":[160780,163066],"five":[2286,1,0,0,"6dd2c4561e28"],"payload_bytes":[160793,163065],"payload_five":[2272,0,0,0,"00a34ae2263e"]},"sequence_keys":[{"json_pointer":"/cells/C07.E01/output"},{"json_pointer":"/cells/C07.E03/output"},{"json_pointer":"/cases/C07/b/value"}]},"B":{"case":"C07","edge":"E05","attribute":"payload","arrow":["C07_header_role","C07_first_offset"],"raw":{"line":782,"bytes":[225197,228432],"five":[3235,1,0,0,"1ae5f7ed95b3"],"payload_bytes":[225272,228429],"payload_five":[3157,0,0,0,"7408fad01d4a"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C07","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C07_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[120]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C07_header_role","C07_entry_count","C07_in_b"],"to":"C07_first_offset"},"actual_direction":{"visited_from":["C07_header_role","C07_entry_count","C07_in_b"],"to":"C07_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C07_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C07_entry_count","guard":"positive_count","value":{"type":"u8","value":63,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C07_in_b","guard":"present","value":{"type":"u32","value":120,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":124,"unit":"config_byte_offset"},"event_count":1}
{"case":"C07","edge":"E06","A":{"key":"/cells/C07.E06","raw":{"line":629,"bytes":[163066,164556],"five":[1490,1,0,0,"0404690269c0"],"payload_bytes":[163079,164555],"payload_five":[1476,0,0,0,"530db779fbfb"]},"sequence_keys":[{"json_pointer":"/cells/C07.E05/output"},{"json_pointer":"/cases/C07/H/value"}]},"B":{"case":"C07","edge":"E06","attribute":"payload","arrow":["C07_first_offset","C07_entry_word"],"raw":{"line":783,"bytes":[228432,230615],"five":[2183,1,0,0,"547dc841da31"],"payload_bytes":[228506,230612],"payload_five":[2106,0,0,0,"8443d2b1384b"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C07_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[228,6,6,192]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C07_first_offset","C07_in_H"],"to":"C07_entry_word"},"actual_direction":{"visited_from":["C07_first_offset","C07_in_H"],"to":"C07_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C07_first_offset","guard":"present","value":{"type":"u32","value":124,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C07_in_H","guard":"present","value":{"type":"u32","value":3221620452,"unit":null},"offset":124,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":3221620452,"unit":null},"event_count":1}
{"case":"C07","edge":"E07","A":{"key":"/cells/C07.E07","raw":{"line":630,"bytes":[164556,165893],"five":[1337,1,0,0,"e79cec195d10"],"payload_bytes":[164569,165892],"payload_five":[1323,0,0,0,"b4ee9cac052c"]},"sequence_keys":[{"json_pointer":"/cells/C07.E06/output"}]},"B":{"case":"C07","edge":"E07","attribute":"payload","arrow":["C07_entry_word","C07_size_indicator"],"raw":{"line":784,"bytes":[230615,232591],"five":[1976,1,0,0,"208a045daf5e"],"payload_bytes":[230691,232588],"payload_five":[1897,0,0,0,"d920cc1bd82a"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[228,6,6,192]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C07_entry_word"],"to":"C07_size_indicator"},"actual_direction":{"visited_from":["C07_entry_word"],"to":"C07_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C07_entry_word","guard":"present","value":{"type":"u32","value":3221620452,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":4,"unit":null},"BEI":{"type":"u8","value":14,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"VF_BAR","index":5},"unit":null}},"unit":null},"event_count":1}
{"case":"C07","edge":"E08","A":{"key":"/cells/C07.E08","raw":{"line":631,"bytes":[165893,167357],"five":[1464,1,0,0,"47c224f3f33b"],"payload_bytes":[165906,167356],"payload_five":[1450,0,0,0,"3fb910fe5a2d"]},"sequence_keys":[{"json_pointer":"/cells/C07.E06/output"}]},"B":{"case":"C07","edge":"E08","attribute":"payload","arrow":["C07_entry_word","C07_properties"],"raw":{"line":785,"bytes":[232591,234698],"five":[2107,1,0,0,"f98120f0d90c"],"payload_bytes":[232663,234695],"payload_five":[2032,0,0,0,"5e12c1623a31"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[228,6,6,192]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C07_entry_word"],"to":"C07_properties"},"actual_direction":{"visited_from":["C07_entry_word"],"to":"C07_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C07_entry_word","guard":"present","value":{"type":"u32","value":3221620452,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":6,"unit":null},"PP_class":{"type":"enum","value":"bridge_mem_prefetch","unit":null},"SP":{"type":"u8","value":6,"unit":null},"SP_class":{"type":"enum","value":"bridge_mem_prefetch","unit":null}},"unit":null},"event_count":1}
{"case":"C07","edge":"E09","A":{"key":"/cells/C07.E09","raw":{"line":632,"bytes":[167357,168579],"five":[1222,1,0,0,"28c135b545d8"],"payload_bytes":[167370,168578],"payload_five":[1208,0,0,0,"6f086f20f282"]},"sequence_keys":[{"json_pointer":"/cells/C07.E06/output"}]},"B":{"case":"C07","edge":"E09","attribute":"payload","arrow":["C07_entry_word","C07_entry_flags"],"raw":{"line":786,"bytes":[234698,236511],"five":[1813,1,0,0,"f152f0893737"],"payload_bytes":[234771,236508],"payload_five":[1737,0,0,0,"8ec0114444a3"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[228,6,6,192]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C07_entry_word"],"to":"C07_entry_flags"},"actual_direction":{"visited_from":["C07_entry_word"],"to":"C07_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C07_entry_word","guard":"present","value":{"type":"u32","value":3221620452,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":true,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C07","edge":"E10","A":{"key":"/cells/C07.E10","raw":{"line":633,"bytes":[168579,170218],"five":[1639,1,0,0,"19c8b0b2b65a"],"payload_bytes":[168592,170217],"payload_five":[1625,0,0,0,"bc05f444bb07"]},"sequence_keys":[{"json_pointer":"/cells/C07.E06/output"},{"json_pointer":"/cases/C07/L/value"}]},"B":{"case":"C07","edge":"E10","attribute":"payload","arrow":["C07_entry_word","C07_base_low"],"raw":{"line":787,"bytes":[236511,239004],"five":[2493,1,0,0,"acb7c0b8ed86"],"payload_bytes":[236581,239001],"payload_five":[2420,0,0,0,"71c5abebb8e4"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C07_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[228,6,6,192],"L":[254,255,255,255]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C07_entry_word","C07_in_L"],"to":"C07_base_low"},"actual_direction":{"visited_from":["C07_entry_word","C07_in_L"],"to":"C07_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C07_entry_word","guard":"present","value":{"type":"u32","value":3221620452,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C07_in_L","guard":"present","value":{"type":"u32","value":4294967294,"unit":null},"offset":128,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":4294967292,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C07","edge":"E11","A":{"key":"/cells/C07.E11","raw":{"line":634,"bytes":[170218,171854],"five":[1636,1,0,0,"581398e152da"],"payload_bytes":[170231,171853],"payload_five":[1622,0,0,0,"025db7dc3213"]},"sequence_keys":[{"json_pointer":"/cells/C07.E06/output"},{"json_pointer":"/cases/C07/O/value"}]},"B":{"case":"C07","edge":"E11","attribute":"payload","arrow":["C07_entry_word","C07_max_low"],"raw":{"line":788,"bytes":[239004,241492],"five":[2488,1,0,0,"1c84913ba1b7"],"payload_bytes":[239073,241489],"payload_five":[2416,0,0,0,"85914e353180"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C07_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[228,6,6,192],"O":[243,255,255,255]}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C07_entry_word","C07_in_O"],"to":"C07_max_low"},"actual_direction":{"visited_from":["C07_entry_word","C07_in_O"],"to":"C07_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C07_entry_word","guard":"present","value":{"type":"u32","value":3221620452,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C07_in_O","guard":"present","value":{"type":"u32","value":4294967283,"unit":null},"offset":132,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":4294967280,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C07","edge":"E12","A":{"key":"/cells/C07.E12","raw":{"line":635,"bytes":[171854,174113],"five":[2259,1,0,0,"879000e6523d"],"payload_bytes":[171867,174112],"payload_five":[2245,0,0,0,"f0b2bb1c39d0"]},"sequence_keys":[{"json_pointer":"/cells/C07.E10/output"},{"json_pointer":"/cells/C07.E11/output"}]},"B":{"case":"C07","edge":"E12","attribute":"payload","arrow":["C07_base_low","C07_low_pair"],"raw":{"line":789,"bytes":[241492,244578],"five":[3086,1,0,0,"323c3ae5497a"],"payload_bytes":[241560,244575],"payload_five":[3015,0,0,0,"ed7435a568aa"]},"sequence_keys":[{"arrow":{"case":"C07","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C07","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[211,211],"bytes":[19217,19291],"five":[74,1,0,0,"2933c6a9d0b4"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C07_base_low","C07_max_low"],"to":"C07_low_pair"},"actual_direction":{"visited_from":["C07_base_low","C07_max_low"],"to":"C07_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C07_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":4294967292,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C07_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":4294967280,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":4294967292,"unit":null},"max_low":{"type":"u32","value":4294967280,"unit":null},"base_is64":{"type":"bool","value":true,"unit":null},"max_is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
```

### C08

```jsonl
{"case":"C08","edge":"E01","A":{"key":"/cells/C08.E01","raw":{"line":636,"bytes":[174113,175420],"five":[1307,1,0,0,"78487d6f14b6"],"payload_bytes":[174126,175419],"payload_five":[1293,0,0,0,"82c94c00e346"]},"sequence_keys":[{"json_pointer":"/cases/C08/hdr/value"}]},"B":{"case":"C08","edge":"E01","attribute":"payload","arrow":["C08_in_hdr","C08_header_role"],"raw":{"line":790,"bytes":[244578,246304],"five":[1726,1,0,0,"5f72e7fc5244"],"payload_bytes":[244647,246301],"payload_five":[1654,0,0,0,"97901271b5a1"]},"sequence_keys":[{"node":"C08_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[1]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C08_in_hdr"],"to":"C08_header_role"},"actual_direction":{"visited_from":["C08_in_hdr"],"to":"C08_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C08_in_hdr","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C08","edge":"E02","A":{"key":"/cells/C08.E02","raw":{"line":637,"bytes":[175420,176364],"five":[944,1,0,0,"179dbdf8537c"],"payload_bytes":[175433,176363],"payload_five":[930,0,0,0,"4c5ea2da87a6"]},"sequence_keys":[{"json_pointer":"/cases/C08/ID/value"}]},"B":{"case":"C08","edge":"E02","attribute":"payload","arrow":["C08_in_ID","C08_capability_id"],"raw":{"line":791,"bytes":[246304,247602],"five":[1298,1,0,0,"35a1d7e8deba"],"payload_bytes":[246374,247599],"payload_five":[1225,0,0,0,"cc5c331ef32a"]},"sequence_keys":[{"node":"C08_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C08_in_ID"],"to":"C08_capability_id"},"actual_direction":{"visited_from":["C08_in_ID"],"to":"C08_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C08_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":176,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C08","edge":"E03","A":{"key":"/cells/C08.E03","raw":{"line":638,"bytes":[176364,177761],"five":[1397,1,0,0,"f113288adcfc"],"payload_bytes":[176377,177760],"payload_five":[1383,0,0,0,"a179c72fffef"]},"sequence_keys":[{"json_pointer":"/cells/C08.E02/output"},{"json_pointer":"/cases/C08/N/value"}]},"B":{"case":"C08","edge":"E03","attribute":"payload","arrow":["C08_capability_id","C08_entry_count"],"raw":{"line":792,"bytes":[247602,249610],"five":[2008,1,0,0,"3043cde771ec"],"payload_bytes":[247678,249607],"payload_five":[1929,0,0,0,"44a70ec9d5c6"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C08_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[193]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C08_capability_id","C08_in_N"],"to":"C08_entry_count"},"actual_direction":{"visited_from":["C08_capability_id","C08_in_N"],"to":"C08_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C08_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C08_in_N","guard":"present","value":{"type":"u8","value":193,"unit":null},"offset":178,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C08","edge":"E04","A":{"key":"/cells/C08.E04","raw":{"line":639,"bytes":[177761,180303],"five":[2542,1,0,0,"1169d39451d3"],"payload_bytes":[177774,180302],"payload_five":[2528,0,0,0,"00e62d54c3d4"]},"sequence_keys":[{"json_pointer":"/cells/C08.E01/output"},{"json_pointer":"/cells/C08.E02/output"},{"json_pointer":"/cases/C08/F/value"}]},"B":{"case":"C08","edge":"E04","attribute":"payload","arrow":["C08_header_role","C08_bridge_buses"],"raw":{"line":793,"bytes":[249610,253160],"five":[3550,1,0,0,"152de6925191"],"payload_bytes":[249685,253157],"payload_five":[3472,0,0,0,"d3e6c1eac771"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C08","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C08_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[8,73,32,16]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C08_header_role","C08_capability_id","C08_in_F"],"to":"C08_bridge_buses"},"actual_direction":{"visited_from":["C08_header_role","C08_capability_id","C08_in_F"],"to":"C08_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C08_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C08_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C08_in_F","guard":"present","value":{"type":"u32","value":270551304,"unit":null},"offset":180,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270551304,"unit":null},"secondary":{"type":"u8","value":8,"unit":"bus_number"},"subordinate":{"type":"u8","value":73,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C08","edge":"E05","A":{"key":"/cells/C08.E05","raw":{"line":640,"bytes":[180303,182589],"five":[2286,1,0,0,"d96c626dc68f"],"payload_bytes":[180316,182588],"payload_five":[2272,0,0,0,"c2cddec90287"]},"sequence_keys":[{"json_pointer":"/cells/C08.E01/output"},{"json_pointer":"/cells/C08.E03/output"},{"json_pointer":"/cases/C08/b/value"}]},"B":{"case":"C08","edge":"E05","attribute":"payload","arrow":["C08_header_role","C08_first_offset"],"raw":{"line":794,"bytes":[253160,256395],"five":[3235,1,0,0,"b835b395ff83"],"payload_bytes":[253235,256392],"payload_five":[3157,0,0,0,"b3214a2d38f7"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C08","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C08_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[176]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C08_header_role","C08_entry_count","C08_in_b"],"to":"C08_first_offset"},"actual_direction":{"visited_from":["C08_header_role","C08_entry_count","C08_in_b"],"to":"C08_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C08_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C08_entry_count","guard":"positive_count","value":{"type":"u8","value":1,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C08_in_b","guard":"present","value":{"type":"u32","value":176,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":184,"unit":"config_byte_offset"},"event_count":1}
{"case":"C08","edge":"E06","A":{"key":"/cells/C08.E06","raw":{"line":641,"bytes":[182589,184079],"five":[1490,1,0,0,"ecc01624e8cd"],"payload_bytes":[182602,184078],"payload_five":[1476,0,0,0,"18b1d09a6a61"]},"sequence_keys":[{"json_pointer":"/cells/C08.E05/output"},{"json_pointer":"/cases/C08/H/value"}]},"B":{"case":"C08","edge":"E06","attribute":"payload","arrow":["C08_first_offset","C08_entry_word"],"raw":{"line":795,"bytes":[256395,258578],"five":[2183,1,0,0,"c2fe42d96aeb"],"payload_bytes":[256469,258575],"payload_five":[2106,0,0,0,"7f30f93e0f28"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C08_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[255,7,5,128]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C08_first_offset","C08_in_H"],"to":"C08_entry_word"},"actual_direction":{"visited_from":["C08_first_offset","C08_in_H"],"to":"C08_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C08_first_offset","guard":"present","value":{"type":"u32","value":184,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C08_in_H","guard":"present","value":{"type":"u32","value":2147813375,"unit":null},"offset":184,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":2147813375,"unit":null},"event_count":1}
{"case":"C08","edge":"E07","A":{"key":"/cells/C08.E07","raw":{"line":642,"bytes":[184079,185452],"five":[1373,1,0,0,"8233c79b3e95"],"payload_bytes":[184092,185451],"payload_five":[1359,0,0,0,"79dba9224b36"]},"sequence_keys":[{"json_pointer":"/cells/C08.E06/output"}]},"B":{"case":"C08","edge":"E07","attribute":"payload","arrow":["C08_entry_word","C08_size_indicator"],"raw":{"line":796,"bytes":[258578,260590],"five":[2012,1,0,0,"4b756167dcda"],"payload_bytes":[258654,260587],"payload_five":[1933,0,0,0,"0866c1b0eef8"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[255,7,5,128]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C08_entry_word"],"to":"C08_size_indicator"},"actual_direction":{"visited_from":["C08_entry_word"],"to":"C08_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C08_entry_word","guard":"present","value":{"type":"u32","value":2147813375,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":7,"unit":null},"BEI":{"type":"u8","value":15,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"reserved_treat_as_ENI","index":null},"unit":null}},"unit":null},"event_count":1}
{"case":"C08","edge":"E08","A":{"key":"/cells/C08.E08","raw":{"line":643,"bytes":[185452,186902],"five":[1450,1,0,0,"ab3f8a35b4f5"],"payload_bytes":[185465,186901],"payload_five":[1436,0,0,0,"19e1221dcef2"]},"sequence_keys":[{"json_pointer":"/cells/C08.E06/output"}]},"B":{"case":"C08","edge":"E08","attribute":"payload","arrow":["C08_entry_word","C08_properties"],"raw":{"line":797,"bytes":[260590,262683],"five":[2093,1,0,0,"06e7fc1120a5"],"payload_bytes":[260662,262680],"payload_five":[2018,0,0,0,"cc1e32884b4a"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[255,7,5,128]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C08_entry_word"],"to":"C08_properties"},"actual_direction":{"visited_from":["C08_entry_word"],"to":"C08_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C08_entry_word","guard":"present","value":{"type":"u32","value":2147813375,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":7,"unit":null},"PP_class":{"type":"enum","value":"bridge_io","unit":null},"SP":{"type":"u8","value":5,"unit":null},"SP_class":{"type":"enum","value":"bridge_mem_nonprefetch","unit":null}},"unit":null},"event_count":1}
{"case":"C08","edge":"E09","A":{"key":"/cells/C08.E09","raw":{"line":644,"bytes":[186902,188126],"five":[1224,1,0,0,"9e1f256192cb"],"payload_bytes":[186915,188125],"payload_five":[1210,0,0,0,"aeeca231a139"]},"sequence_keys":[{"json_pointer":"/cells/C08.E06/output"}]},"B":{"case":"C08","edge":"E09","attribute":"payload","arrow":["C08_entry_word","C08_entry_flags"],"raw":{"line":798,"bytes":[262683,264498],"five":[1815,1,0,0,"0f8b873c6f18"],"payload_bytes":[262756,264495],"payload_five":[1739,0,0,0,"3d4628016112"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[255,7,5,128]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C08_entry_word"],"to":"C08_entry_flags"},"actual_direction":{"visited_from":["C08_entry_word"],"to":"C08_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C08_entry_word","guard":"present","value":{"type":"u32","value":2147813375,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":false,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C08","edge":"E10","A":{"key":"/cells/C08.E10","raw":{"line":645,"bytes":[188126,189767],"five":[1641,1,0,0,"09103f87e8c0"],"payload_bytes":[188139,189766],"payload_five":[1627,0,0,0,"8304373f23f9"]},"sequence_keys":[{"json_pointer":"/cells/C08.E06/output"},{"json_pointer":"/cases/C08/L/value"}]},"B":{"case":"C08","edge":"E10","attribute":"payload","arrow":["C08_entry_word","C08_base_low"],"raw":{"line":799,"bytes":[264498,266987],"five":[2489,1,0,0,"8e8688e8285c"],"payload_bytes":[264568,266984],"payload_five":[2416,0,0,0,"fc655d3a31ed"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C08_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[255,7,5,128],"L":[1,0,0,128]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C08_entry_word","C08_in_L"],"to":"C08_base_low"},"actual_direction":{"visited_from":["C08_entry_word","C08_in_L"],"to":"C08_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C08_entry_word","guard":"present","value":{"type":"u32","value":2147813375,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C08_in_L","guard":"present","value":{"type":"u32","value":2147483649,"unit":null},"offset":188,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":2147483648,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C08","edge":"E11","A":{"key":"/cells/C08.E11","raw":{"line":646,"bytes":[189767,191403],"five":[1636,1,0,0,"404bae1e3b2b"],"payload_bytes":[189780,191402],"payload_five":[1622,0,0,0,"3f5f52f2b9bd"]},"sequence_keys":[{"json_pointer":"/cells/C08.E06/output"},{"json_pointer":"/cases/C08/O/value"}]},"B":{"case":"C08","edge":"E11","attribute":"payload","arrow":["C08_entry_word","C08_max_low"],"raw":{"line":800,"bytes":[266987,269475],"five":[2488,1,0,0,"9f800ab8242b"],"payload_bytes":[267056,269472],"payload_five":[2416,0,0,0,"aee747786585"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C08_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[255,7,5,128],"O":[254,255,255,127]}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C08_entry_word","C08_in_O"],"to":"C08_max_low"},"actual_direction":{"visited_from":["C08_entry_word","C08_in_O"],"to":"C08_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C08_entry_word","guard":"present","value":{"type":"u32","value":2147813375,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C08_in_O","guard":"present","value":{"type":"u32","value":2147483646,"unit":null},"offset":192,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":2147483644,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C08","edge":"E12","A":{"key":"/cells/C08.E12","raw":{"line":647,"bytes":[191403,193666],"five":[2263,1,0,0,"a9e77da5e8ed"],"payload_bytes":[191416,193665],"payload_five":[2249,0,0,0,"fc184848f925"]},"sequence_keys":[{"json_pointer":"/cells/C08.E10/output"},{"json_pointer":"/cells/C08.E11/output"}]},"B":{"case":"C08","edge":"E12","attribute":"payload","arrow":["C08_base_low","C08_low_pair"],"raw":{"line":801,"bytes":[269475,272565],"five":[3090,1,0,0,"1fea94ba4e52"],"payload_bytes":[269543,272562],"payload_five":[3019,0,0,0,"f927ce2e67e6"]},"sequence_keys":[{"arrow":{"case":"C08","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C08","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[212,212],"bytes":[19291,19370],"five":[79,1,0,0,"5797bc22e4be"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C08_base_low","C08_max_low"],"to":"C08_low_pair"},"actual_direction":{"visited_from":["C08_base_low","C08_max_low"],"to":"C08_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C08_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":2147483648,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C08_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":2147483644,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":2147483648,"unit":null},"max_low":{"type":"u32","value":2147483644,"unit":null},"base_is64":{"type":"bool","value":false,"unit":null},"max_is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
```

### C09

```jsonl
{"case":"C09","edge":"E01","A":{"key":"/cells/C09.E01","raw":{"line":648,"bytes":[193666,194973],"five":[1307,1,0,0,"814151522f69"],"payload_bytes":[193679,194972],"payload_five":[1293,0,0,0,"a047f6b34ad3"]},"sequence_keys":[{"json_pointer":"/cases/C09/hdr/value"}]},"B":{"case":"C09","edge":"E01","attribute":"payload","arrow":["C09_in_hdr","C09_header_role"],"raw":{"line":802,"bytes":[272565,274291],"five":[1726,1,0,0,"bf0c7b5c7b58"],"payload_bytes":[272634,274288],"payload_five":[1654,0,0,0,"3973508a5087"]},"sequence_keys":[{"node":"C09_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[0]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C09_in_hdr"],"to":"C09_header_role"},"actual_direction":{"visited_from":["C09_in_hdr"],"to":"C09_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C09_in_hdr","guard":"present","value":{"type":"u8","value":0,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C09","edge":"E02","A":{"key":"/cells/C09.E02","raw":{"line":649,"bytes":[194973,195916],"five":[943,1,0,0,"b07b9a61fe41"],"payload_bytes":[194986,195915],"payload_five":[929,0,0,0,"7c7e5ce8e2f1"]},"sequence_keys":[{"json_pointer":"/cases/C09/ID/value"}]},"B":{"case":"C09","edge":"E02","attribute":"payload","arrow":["C09_in_ID","C09_capability_id"],"raw":{"line":803,"bytes":[274291,275588],"five":[1297,1,0,0,"120f7c4dea19"],"payload_bytes":[274361,275585],"payload_five":[1224,0,0,0,"b37aaf38b272"]},"sequence_keys":[{"node":"C09_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C09_in_ID"],"to":"C09_capability_id"},"actual_direction":{"visited_from":["C09_in_ID"],"to":"C09_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C09_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":64,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C09","edge":"E03","A":{"key":"/cells/C09.E03","raw":{"line":650,"bytes":[195916,197308],"five":[1392,1,0,0,"9bc8d690376e"],"payload_bytes":[195929,197307],"payload_five":[1378,0,0,0,"7d0dc10e4f91"]},"sequence_keys":[{"json_pointer":"/cells/C09.E02/output"},{"json_pointer":"/cases/C09/N/value"}]},"B":{"case":"C09","edge":"E03","attribute":"payload","arrow":["C09_capability_id","C09_entry_count"],"raw":{"line":804,"bytes":[275588,277589],"five":[2001,1,0,0,"0fd24934f334"],"payload_bytes":[275664,277586],"payload_five":[1922,0,0,0,"a47e8d629f21"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C09_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[1]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C09_capability_id","C09_in_N"],"to":"C09_entry_count"},"actual_direction":{"visited_from":["C09_capability_id","C09_in_N"],"to":"C09_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C09_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C09_in_N","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":66,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C09","edge":"E04","A":{"key":"/cells/C09.E04","raw":{"line":651,"bytes":[197308,199078],"five":[1770,1,0,0,"4ec05bc0e6b6"],"payload_bytes":[197321,199077],"payload_five":[1756,0,0,0,"8428698ac68a"]},"sequence_keys":[{"json_pointer":"/cells/C09.E01/output"},{"json_pointer":"/cells/C09.E02/output"},{"json_pointer":"/cases/C09/F/value"}]},"B":{"case":"C09","edge":"E04","attribute":"payload","arrow":["C09_header_role","C09_bridge_buses"],"raw":{"line":805,"bytes":[277589,280011],"five":[2422,1,0,0,"b78fc70379c4"],"payload_bytes":[277664,280008],"payload_five":[2344,0,0,0,"198e8270153f"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C09","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C09_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C09_header_role","C09_capability_id","C09_in_F"],"to":"C09_bridge_buses"},"actual_direction":{"visited_from":["C09_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C09_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C09","edge":"E05","A":{"key":"/cells/C09.E05","raw":{"line":652,"bytes":[199078,201360],"five":[2282,1,0,0,"b06775d903f0"],"payload_bytes":[199091,201359],"payload_five":[2268,0,0,0,"2ba9ce23292b"]},"sequence_keys":[{"json_pointer":"/cells/C09.E01/output"},{"json_pointer":"/cells/C09.E03/output"},{"json_pointer":"/cases/C09/b/value"}]},"B":{"case":"C09","edge":"E05","attribute":"payload","arrow":["C09_header_role","C09_first_offset"],"raw":{"line":806,"bytes":[280011,283241],"five":[3230,1,0,0,"2f61db75481f"],"payload_bytes":[280086,283238],"payload_five":[3152,0,0,0,"1c3d3c7fcb7f"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C09","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C09_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[64]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C09_header_role","C09_entry_count","C09_in_b"],"to":"C09_first_offset"},"actual_direction":{"visited_from":["C09_header_role","C09_entry_count","C09_in_b"],"to":"C09_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C09_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C09_entry_count","guard":"positive_count","value":{"type":"u8","value":1,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C09_in_b","guard":"present","value":{"type":"u32","value":64,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":68,"unit":"config_byte_offset"},"event_count":1}
{"case":"C09","edge":"E06","A":{"key":"/cells/C09.E06","raw":{"line":653,"bytes":[201360,202846],"five":[1486,1,0,0,"b74cf08d28f2"],"payload_bytes":[201373,202845],"payload_five":[1472,0,0,0,"2013dd5f4678"]},"sequence_keys":[{"json_pointer":"/cells/C09.E05/output"},{"json_pointer":"/cases/C09/H/value"}]},"B":{"case":"C09","edge":"E06","attribute":"payload","arrow":["C09_first_offset","C09_entry_word"],"raw":{"line":807,"bytes":[283241,285416],"five":[2175,1,0,0,"bba413038ea0"],"payload_bytes":[283315,285413],"payload_five":[2098,0,0,0,"0188d59961ef"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C09_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[18,8,4,64]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C09_first_offset","C09_in_H"],"to":"C09_entry_word"},"actual_direction":{"visited_from":["C09_first_offset","C09_in_H"],"to":"C09_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C09_first_offset","guard":"present","value":{"type":"u32","value":68,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C09_in_H","guard":"present","value":{"type":"u32","value":1074006034,"unit":null},"offset":68,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":1074006034,"unit":null},"event_count":1}
{"case":"C09","edge":"E07","A":{"key":"/cells/C09.E07","raw":{"line":654,"bytes":[202846,204175],"five":[1329,1,0,0,"a52150e379df"],"payload_bytes":[202859,204174],"payload_five":[1315,0,0,0,"bda1be4953d2"]},"sequence_keys":[{"json_pointer":"/cells/C09.E06/output"}]},"B":{"case":"C09","edge":"E07","attribute":"payload","arrow":["C09_entry_word","C09_size_indicator"],"raw":{"line":808,"bytes":[285416,287382],"five":[1966,1,0,0,"fe9ba80541a5"],"payload_bytes":[285492,287379],"payload_five":[1887,0,0,0,"3a8af311dd83"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[18,8,4,64]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C09_entry_word"],"to":"C09_size_indicator"},"actual_direction":{"visited_from":["C09_entry_word"],"to":"C09_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C09_entry_word","guard":"present","value":{"type":"u32","value":1074006034,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":2,"unit":null},"BEI":{"type":"u8","value":1,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"BAR","index":1},"unit":null}},"unit":null},"event_count":1}
{"case":"C09","edge":"E08","A":{"key":"/cells/C09.E08","raw":{"line":655,"bytes":[204175,205615],"five":[1440,1,0,0,"da8a73a4dc6f"],"payload_bytes":[204188,205614],"payload_five":[1426,0,0,0,"2b88687a6ee1"]},"sequence_keys":[{"json_pointer":"/cells/C09.E06/output"}]},"B":{"case":"C09","edge":"E08","attribute":"payload","arrow":["C09_entry_word","C09_properties"],"raw":{"line":809,"bytes":[287382,289463],"five":[2081,1,0,0,"966178d3c867"],"payload_bytes":[287454,289460],"payload_five":[2006,0,0,0,"45dbb332c87e"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[18,8,4,64]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C09_entry_word"],"to":"C09_properties"},"actual_direction":{"visited_from":["C09_entry_word"],"to":"C09_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C09_entry_word","guard":"present","value":{"type":"u32","value":1074006034,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":8,"unit":null},"PP_class":{"type":"enum","value":"reserved","unit":null},"SP":{"type":"u8","value":4,"unit":null},"SP_class":{"type":"enum","value":"vf_mem_nonprefetch","unit":null}},"unit":null},"event_count":1}
{"case":"C09","edge":"E09","A":{"key":"/cells/C09.E09","raw":{"line":656,"bytes":[205615,206839],"five":[1224,1,0,0,"49d2b72109cc"],"payload_bytes":[205628,206838],"payload_five":[1210,0,0,0,"49b75a154c1a"]},"sequence_keys":[{"json_pointer":"/cells/C09.E06/output"}]},"B":{"case":"C09","edge":"E09","attribute":"payload","arrow":["C09_entry_word","C09_entry_flags"],"raw":{"line":810,"bytes":[289463,291276],"five":[1813,1,0,0,"9cba49834f4e"],"payload_bytes":[289536,291273],"payload_five":[1737,0,0,0,"a94d5c6297a7"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[18,8,4,64]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C09_entry_word"],"to":"C09_entry_flags"},"actual_direction":{"visited_from":["C09_entry_word"],"to":"C09_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C09_entry_word","guard":"present","value":{"type":"u32","value":1074006034,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":true,"unit":null},"enable":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C09","edge":"E10","A":{"key":"/cells/C09.E10","raw":{"line":657,"bytes":[206839,208462],"five":[1623,1,0,0,"4564b3da4b37"],"payload_bytes":[206852,208461],"payload_five":[1609,0,0,0,"d45a5410e628"]},"sequence_keys":[{"json_pointer":"/cells/C09.E06/output"},{"json_pointer":"/cases/C09/L/value"}]},"B":{"case":"C09","edge":"E10","attribute":"payload","arrow":["C09_entry_word","C09_base_low"],"raw":{"line":811,"bytes":[291276,293743],"five":[2467,1,0,0,"fc926070fe93"],"payload_bytes":[291346,293740],"payload_five":[2394,0,0,0,"fc03a0bc3f50"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C09_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[18,8,4,64],"L":[1,0,9,0]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C09_entry_word","C09_in_L"],"to":"C09_base_low"},"actual_direction":{"visited_from":["C09_entry_word","C09_in_L"],"to":"C09_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C09_entry_word","guard":"present","value":{"type":"u32","value":1074006034,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C09_in_L","guard":"present","value":{"type":"u32","value":589825,"unit":null},"offset":72,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":589824,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C09","edge":"E11","A":{"key":"/cells/C09.E11","raw":{"line":658,"bytes":[208462,210068],"five":[1606,1,0,0,"e11e523cd869"],"payload_bytes":[208475,210067],"payload_five":[1592,0,0,0,"efb862625e51"]},"sequence_keys":[{"json_pointer":"/cells/C09.E06/output"},{"json_pointer":"/cases/C09/O/value"}]},"B":{"case":"C09","edge":"E11","attribute":"payload","arrow":["C09_entry_word","C09_max_low"],"raw":{"line":812,"bytes":[293743,296192],"five":[2449,1,0,0,"1095defa972f"],"payload_bytes":[293812,296189],"payload_five":[2377,0,0,0,"d6bb74ad1355"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C09_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[18,8,4,64],"O":[66,2,0,0]}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C09_entry_word","C09_in_O"],"to":"C09_max_low"},"actual_direction":{"visited_from":["C09_entry_word","C09_in_O"],"to":"C09_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C09_entry_word","guard":"present","value":{"type":"u32","value":1074006034,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C09_in_O","guard":"present","value":{"type":"u32","value":578,"unit":null},"offset":76,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":576,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C09","edge":"E12","A":{"key":"/cells/C09.E12","raw":{"line":659,"bytes":[210068,212287],"five":[2219,1,0,0,"602525012a68"],"payload_bytes":[210081,212286],"payload_five":[2205,0,0,0,"2fbc00bbd0b6"]},"sequence_keys":[{"json_pointer":"/cells/C09.E10/output"},{"json_pointer":"/cells/C09.E11/output"}]},"B":{"case":"C09","edge":"E12","attribute":"payload","arrow":["C09_base_low","C09_low_pair"],"raw":{"line":813,"bytes":[296192,299238],"five":[3046,1,0,0,"3046d39a63be"],"payload_bytes":[296260,299235],"payload_five":[2975,0,0,0,"3720cdc7f938"]},"sequence_keys":[{"arrow":{"case":"C09","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C09","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[213,213],"bytes":[19370,19444],"five":[74,1,0,0,"406da7c5917d"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C09_base_low","C09_max_low"],"to":"C09_low_pair"},"actual_direction":{"visited_from":["C09_base_low","C09_max_low"],"to":"C09_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C09_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":589824,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C09_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":576,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":589824,"unit":null},"max_low":{"type":"u32","value":576,"unit":null},"base_is64":{"type":"bool","value":false,"unit":null},"max_is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
```

### C10

```jsonl
{"case":"C10","edge":"E01","A":{"key":"/cells/C10.E01","raw":{"line":660,"bytes":[212287,213596],"five":[1309,1,0,0,"106efc1bb653"],"payload_bytes":[212300,213595],"payload_five":[1295,0,0,0,"ce4320574e87"]},"sequence_keys":[{"json_pointer":"/cases/C10/hdr/value"}]},"B":{"case":"C10","edge":"E01","attribute":"payload","arrow":["C10_in_hdr","C10_header_role"],"raw":{"line":814,"bytes":[299238,300968],"five":[1730,1,0,0,"af483d5b86be"],"payload_bytes":[299307,300965],"payload_five":[1658,0,0,0,"a7503c5aad4a"]},"sequence_keys":[{"node":"C10_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[129]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C10_in_hdr"],"to":"C10_header_role"},"actual_direction":{"visited_from":["C10_in_hdr"],"to":"C10_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C10_in_hdr","guard":"present","value":{"type":"u8","value":129,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C10","edge":"E02","A":{"key":"/cells/C10.E02","raw":{"line":661,"bytes":[213596,214539],"five":[943,1,0,0,"9132f0f74523"],"payload_bytes":[213609,214538],"payload_five":[929,0,0,0,"9f13903ab34e"]},"sequence_keys":[{"json_pointer":"/cases/C10/ID/value"}]},"B":{"case":"C10","edge":"E02","attribute":"payload","arrow":["C10_in_ID","C10_capability_id"],"raw":{"line":815,"bytes":[300968,302265],"five":[1297,1,0,0,"6759404b0770"],"payload_bytes":[301038,302262],"payload_five":[1224,0,0,0,"fdd1cb1091ce"]},"sequence_keys":[{"node":"C10_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C10_in_ID"],"to":"C10_capability_id"},"actual_direction":{"visited_from":["C10_in_ID"],"to":"C10_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C10_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":88,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C10","edge":"E03","A":{"key":"/cells/C10.E03","raw":{"line":662,"bytes":[214539,215935],"five":[1396,1,0,0,"2b02d570f29b"],"payload_bytes":[214552,215934],"payload_five":[1382,0,0,0,"af6df745204a"]},"sequence_keys":[{"json_pointer":"/cells/C10.E02/output"},{"json_pointer":"/cases/C10/N/value"}]},"B":{"case":"C10","edge":"E03","attribute":"payload","arrow":["C10_capability_id","C10_entry_count"],"raw":{"line":816,"bytes":[302265,304272],"five":[2007,1,0,0,"c12a9d4fe04f"],"payload_bytes":[302341,304269],"payload_five":[1928,0,0,0,"29ceaf3cc62d"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C10_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[131]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C10_capability_id","C10_in_N"],"to":"C10_entry_count"},"actual_direction":{"visited_from":["C10_capability_id","C10_in_N"],"to":"C10_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C10_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C10_in_N","guard":"present","value":{"type":"u8","value":131,"unit":null},"offset":90,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":3,"unit":"entries"},"event_count":1}
{"case":"C10","edge":"E04","A":{"key":"/cells/C10.E04","raw":{"line":663,"bytes":[215935,218476],"five":[2541,1,0,0,"282fefad0e23"],"payload_bytes":[215948,218475],"payload_five":[2527,0,0,0,"3c76fdd55f98"]},"sequence_keys":[{"json_pointer":"/cells/C10.E01/output"},{"json_pointer":"/cells/C10.E02/output"},{"json_pointer":"/cases/C10/F/value"}]},"B":{"case":"C10","edge":"E04","attribute":"payload","arrow":["C10_header_role","C10_bridge_buses"],"raw":{"line":817,"bytes":[304272,307822],"five":[3550,1,0,0,"eb21ebe390a0"],"payload_bytes":[304347,307819],"payload_five":[3472,0,0,0,"a74fc5196f4a"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C10","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C10_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[10,75,32,16]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C10_header_role","C10_capability_id","C10_in_F"],"to":"C10_bridge_buses"},"actual_direction":{"visited_from":["C10_header_role","C10_capability_id","C10_in_F"],"to":"C10_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C10_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C10_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C10_in_F","guard":"present","value":{"type":"u32","value":270551818,"unit":null},"offset":92,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270551818,"unit":null},"secondary":{"type":"u8","value":10,"unit":"bus_number"},"subordinate":{"type":"u8","value":75,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C10","edge":"E05","A":{"key":"/cells/C10.E05","raw":{"line":664,"bytes":[218476,220756],"five":[2280,1,0,0,"4f254a16ed1d"],"payload_bytes":[218489,220755],"payload_five":[2266,0,0,0,"302ff57b2596"]},"sequence_keys":[{"json_pointer":"/cells/C10.E01/output"},{"json_pointer":"/cells/C10.E03/output"},{"json_pointer":"/cases/C10/b/value"}]},"B":{"case":"C10","edge":"E05","attribute":"payload","arrow":["C10_header_role","C10_first_offset"],"raw":{"line":818,"bytes":[307822,311050],"five":[3228,1,0,0,"5de390584c87"],"payload_bytes":[307897,311047],"payload_five":[3150,0,0,0,"9d1994efc550"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C10","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C10_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[88]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C10_header_role","C10_entry_count","C10_in_b"],"to":"C10_first_offset"},"actual_direction":{"visited_from":["C10_header_role","C10_entry_count","C10_in_b"],"to":"C10_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C10_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C10_entry_count","guard":"positive_count","value":{"type":"u8","value":3,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C10_in_b","guard":"present","value":{"type":"u32","value":88,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":96,"unit":"config_byte_offset"},"event_count":1}
{"case":"C10","edge":"E06","A":{"key":"/cells/C10.E06","raw":{"line":665,"bytes":[220756,222242],"five":[1486,1,0,0,"30270f141acd"],"payload_bytes":[220769,222241],"payload_five":[1472,0,0,0,"766a0224086f"]},"sequence_keys":[{"json_pointer":"/cells/C10.E05/output"},{"json_pointer":"/cases/C10/H/value"}]},"B":{"case":"C10","edge":"E06","attribute":"payload","arrow":["C10_first_offset","C10_entry_word"],"raw":{"line":819,"bytes":[311050,313231],"five":[2181,1,0,0,"8fdfaeadc7fa"],"payload_bytes":[311124,313228],"payload_five":[2104,0,0,0,"0d8ad7977180"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C10_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[35,252,3,128]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C10_first_offset","C10_in_H"],"to":"C10_entry_word"},"actual_direction":{"visited_from":["C10_first_offset","C10_in_H"],"to":"C10_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C10_first_offset","guard":"present","value":{"type":"u32","value":96,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C10_in_H","guard":"present","value":{"type":"u32","value":2147744803,"unit":null},"offset":96,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":2147744803,"unit":null},"event_count":1}
{"case":"C10","edge":"E07","A":{"key":"/cells/C10.E07","raw":{"line":666,"bytes":[222242,223571],"five":[1329,1,0,0,"e06b598117d0"],"payload_bytes":[222255,223570],"payload_five":[1315,0,0,0,"75390ed942e0"]},"sequence_keys":[{"json_pointer":"/cells/C10.E06/output"}]},"B":{"case":"C10","edge":"E07","attribute":"payload","arrow":["C10_entry_word","C10_size_indicator"],"raw":{"line":820,"bytes":[313231,315200],"five":[1969,1,0,0,"784eb9eea69f"],"payload_bytes":[313307,315197],"payload_five":[1890,0,0,0,"0997b576790f"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[35,252,3,128]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C10_entry_word"],"to":"C10_size_indicator"},"actual_direction":{"visited_from":["C10_entry_word"],"to":"C10_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C10_entry_word","guard":"present","value":{"type":"u32","value":2147744803,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":3,"unit":null},"BEI":{"type":"u8","value":2,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"BAR","index":2},"unit":null}},"unit":null},"event_count":1}
{"case":"C10","edge":"E08","A":{"key":"/cells/C10.E08","raw":{"line":667,"bytes":[223571,225009],"five":[1438,1,0,0,"f59570de0a21"],"payload_bytes":[223584,225008],"payload_five":[1424,0,0,0,"9c7ae6912edb"]},"sequence_keys":[{"json_pointer":"/cells/C10.E06/output"}]},"B":{"case":"C10","edge":"E08","attribute":"payload","arrow":["C10_entry_word","C10_properties"],"raw":{"line":821,"bytes":[315200,317282],"five":[2082,1,0,0,"5007ee3dc54a"],"payload_bytes":[315272,317279],"payload_five":[2007,0,0,0,"55f1efef1f41"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[35,252,3,128]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C10_entry_word"],"to":"C10_properties"},"actual_direction":{"visited_from":["C10_entry_word"],"to":"C10_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C10_entry_word","guard":"present","value":{"type":"u32","value":2147744803,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":252,"unit":null},"PP_class":{"type":"enum","value":"reserved","unit":null},"SP":{"type":"u8","value":3,"unit":null},"SP_class":{"type":"enum","value":"vf_mem_prefetch","unit":null}},"unit":null},"event_count":1}
{"case":"C10","edge":"E09","A":{"key":"/cells/C10.E09","raw":{"line":668,"bytes":[225009,226233],"five":[1224,1,0,0,"11f8e0cedf8f"],"payload_bytes":[225022,226232],"payload_five":[1210,0,0,0,"4755be3e8c35"]},"sequence_keys":[{"json_pointer":"/cells/C10.E06/output"}]},"B":{"case":"C10","edge":"E09","attribute":"payload","arrow":["C10_entry_word","C10_entry_flags"],"raw":{"line":822,"bytes":[317282,319098],"five":[1816,1,0,0,"43aff72a0c21"],"payload_bytes":[317355,319095],"payload_five":[1740,0,0,0,"08afdc134c79"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[35,252,3,128]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C10_entry_word"],"to":"C10_entry_flags"},"actual_direction":{"visited_from":["C10_entry_word"],"to":"C10_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C10_entry_word","guard":"present","value":{"type":"u32","value":2147744803,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":false,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C10","edge":"E10","A":{"key":"/cells/C10.E10","raw":{"line":669,"bytes":[226233,227856],"five":[1623,1,0,0,"7839f3764556"],"payload_bytes":[226246,227855],"payload_five":[1609,0,0,0,"a76e1b3876e6"]},"sequence_keys":[{"json_pointer":"/cells/C10.E06/output"},{"json_pointer":"/cases/C10/L/value"}]},"B":{"case":"C10","edge":"E10","attribute":"payload","arrow":["C10_entry_word","C10_base_low"],"raw":{"line":823,"bytes":[319098,321569],"five":[2471,1,0,0,"1f7b5fc038ea"],"payload_bytes":[319168,321566],"payload_five":[2398,0,0,0,"ed0c3f37c135"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C10_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[35,252,3,128],"L":[2,0,10,0]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C10_entry_word","C10_in_L"],"to":"C10_base_low"},"actual_direction":{"visited_from":["C10_entry_word","C10_in_L"],"to":"C10_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C10_entry_word","guard":"present","value":{"type":"u32","value":2147744803,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C10_in_L","guard":"present","value":{"type":"u32","value":655362,"unit":null},"offset":100,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":655360,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C10","edge":"E11","A":{"key":"/cells/C10.E11","raw":{"line":670,"bytes":[227856,229466],"five":[1610,1,0,0,"06612d92e7ee"],"payload_bytes":[227869,229465],"payload_five":[1596,0,0,0,"bfb6521f473a"]},"sequence_keys":[{"json_pointer":"/cells/C10.E06/output"},{"json_pointer":"/cases/C10/O/value"}]},"B":{"case":"C10","edge":"E11","attribute":"payload","arrow":["C10_entry_word","C10_max_low"],"raw":{"line":824,"bytes":[321569,324026],"five":[2457,1,0,0,"fbb8821f1a17"],"payload_bytes":[321638,324023],"payload_five":[2385,0,0,0,"0e7d1d1680f4"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C10_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[35,252,3,128],"O":[129,2,0,0]}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C10_entry_word","C10_in_O"],"to":"C10_max_low"},"actual_direction":{"visited_from":["C10_entry_word","C10_in_O"],"to":"C10_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C10_entry_word","guard":"present","value":{"type":"u32","value":2147744803,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C10_in_O","guard":"present","value":{"type":"u32","value":641,"unit":null},"offset":104,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":640,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C10","edge":"E12","A":{"key":"/cells/C10.E12","raw":{"line":671,"bytes":[229466,231685],"five":[2219,1,0,0,"4798e2302bd0"],"payload_bytes":[229479,231684],"payload_five":[2205,0,0,0,"48f506034141"]},"sequence_keys":[{"json_pointer":"/cells/C10.E10/output"},{"json_pointer":"/cells/C10.E11/output"}]},"B":{"case":"C10","edge":"E12","attribute":"payload","arrow":["C10_base_low","C10_low_pair"],"raw":{"line":825,"bytes":[324026,327072],"five":[3046,1,0,0,"193e73112508"],"payload_bytes":[324094,327069],"payload_five":[2975,0,0,0,"e74b450593ac"]},"sequence_keys":[{"arrow":{"case":"C10","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C10","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[214,214],"bytes":[19444,19523],"five":[79,1,0,0,"8375965ef70a"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C10_base_low","C10_max_low"],"to":"C10_low_pair"},"actual_direction":{"visited_from":["C10_base_low","C10_max_low"],"to":"C10_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C10_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":655360,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C10_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":640,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":655360,"unit":null},"max_low":{"type":"u32","value":640,"unit":null},"base_is64":{"type":"bool","value":true,"unit":null},"max_is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
```

### C11

```jsonl
{"case":"C11","edge":"E01","A":{"key":"/cells/C11.E01","raw":{"line":672,"bytes":[231685,232994],"five":[1309,1,0,0,"22915a5ae433"],"payload_bytes":[231698,232993],"payload_five":[1295,0,0,0,"af0e1dc26255"]},"sequence_keys":[{"json_pointer":"/cases/C11/hdr/value"}]},"B":{"case":"C11","edge":"E01","attribute":"payload","arrow":["C11_in_hdr","C11_header_role"],"raw":{"line":826,"bytes":[327072,328802],"five":[1730,1,0,0,"b8d5b1c2e30b"],"payload_bytes":[327141,328799],"payload_five":[1658,0,0,0,"3b90df232348"]},"sequence_keys":[{"node":"C11_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[128]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C11_in_hdr"],"to":"C11_header_role"},"actual_direction":{"visited_from":["C11_in_hdr"],"to":"C11_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C11_in_hdr","guard":"present","value":{"type":"u8","value":128,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C11","edge":"E02","A":{"key":"/cells/C11.E02","raw":{"line":673,"bytes":[232994,233938],"five":[944,1,0,0,"1a69921b1308"],"payload_bytes":[233007,233937],"payload_five":[930,0,0,0,"d4d0a8f33228"]},"sequence_keys":[{"json_pointer":"/cases/C11/ID/value"}]},"B":{"case":"C11","edge":"E02","attribute":"payload","arrow":["C11_in_ID","C11_capability_id"],"raw":{"line":827,"bytes":[328802,330100],"five":[1298,1,0,0,"5271300876a9"],"payload_bytes":[328872,330097],"payload_five":[1225,0,0,0,"c08fe574cd67"]},"sequence_keys":[{"node":"C11_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C11_in_ID"],"to":"C11_capability_id"},"actual_direction":{"visited_from":["C11_in_ID"],"to":"C11_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C11_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":120,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C11","edge":"E03","A":{"key":"/cells/C11.E03","raw":{"line":674,"bytes":[233938,235335],"five":[1397,1,0,0,"68af520cc51d"],"payload_bytes":[233951,235334],"payload_five":[1383,0,0,0,"9a4500d09bbf"]},"sequence_keys":[{"json_pointer":"/cells/C11.E02/output"},{"json_pointer":"/cases/C11/N/value"}]},"B":{"case":"C11","edge":"E03","attribute":"payload","arrow":["C11_capability_id","C11_entry_count"],"raw":{"line":828,"bytes":[330100,332107],"five":[2007,1,0,0,"1474e69ec272"],"payload_bytes":[330176,332104],"payload_five":[1928,0,0,0,"e8dc66979af1"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C11_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[63]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C11_capability_id","C11_in_N"],"to":"C11_entry_count"},"actual_direction":{"visited_from":["C11_capability_id","C11_in_N"],"to":"C11_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C11_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C11_in_N","guard":"present","value":{"type":"u8","value":63,"unit":null},"offset":122,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":63,"unit":"entries"},"event_count":1}
{"case":"C11","edge":"E04","A":{"key":"/cells/C11.E04","raw":{"line":675,"bytes":[235335,237102],"five":[1767,1,0,0,"2620ceb8f49d"],"payload_bytes":[235348,237101],"payload_five":[1753,0,0,0,"0fe159004797"]},"sequence_keys":[{"json_pointer":"/cells/C11.E01/output"},{"json_pointer":"/cells/C11.E02/output"},{"json_pointer":"/cases/C11/F/value"}]},"B":{"case":"C11","edge":"E04","attribute":"payload","arrow":["C11_header_role","C11_bridge_buses"],"raw":{"line":829,"bytes":[332107,334526],"five":[2419,1,0,0,"17bc5dac931d"],"payload_bytes":[332182,334523],"payload_five":[2341,0,0,0,"0b8ae2472ebc"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C11","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C11_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C11_header_role","C11_capability_id","C11_in_F"],"to":"C11_bridge_buses"},"actual_direction":{"visited_from":["C11_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C11_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C11","edge":"E05","A":{"key":"/cells/C11.E05","raw":{"line":676,"bytes":[237102,239388],"five":[2286,1,0,0,"aa352cd051f0"],"payload_bytes":[237115,239387],"payload_five":[2272,0,0,0,"b9e0e43b162b"]},"sequence_keys":[{"json_pointer":"/cells/C11.E01/output"},{"json_pointer":"/cells/C11.E03/output"},{"json_pointer":"/cases/C11/b/value"}]},"B":{"case":"C11","edge":"E05","attribute":"payload","arrow":["C11_header_role","C11_first_offset"],"raw":{"line":830,"bytes":[334526,337761],"five":[3235,1,0,0,"74aa4fc006c3"],"payload_bytes":[334601,337758],"payload_five":[3157,0,0,0,"7548ea1bfc6f"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C11","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C11_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[120]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C11_header_role","C11_entry_count","C11_in_b"],"to":"C11_first_offset"},"actual_direction":{"visited_from":["C11_header_role","C11_entry_count","C11_in_b"],"to":"C11_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C11_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C11_entry_count","guard":"positive_count","value":{"type":"u8","value":63,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C11_in_b","guard":"present","value":{"type":"u32","value":120,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":124,"unit":"config_byte_offset"},"event_count":1}
{"case":"C11","edge":"E06","A":{"key":"/cells/C11.E06","raw":{"line":677,"bytes":[239388,240878],"five":[1490,1,0,0,"487f0e395a3f"],"payload_bytes":[239401,240877],"payload_five":[1476,0,0,0,"94debb530bf1"]},"sequence_keys":[{"json_pointer":"/cells/C11.E05/output"},{"json_pointer":"/cases/C11/H/value"}]},"B":{"case":"C11","edge":"E06","attribute":"payload","arrow":["C11_first_offset","C11_entry_word"],"raw":{"line":831,"bytes":[337761,339946],"five":[2185,1,0,0,"e3ed4799bcf6"],"payload_bytes":[337835,339943],"payload_five":[2108,0,0,0,"7b5fa2ced3b9"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C11_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[52,253,2,192]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C11_first_offset","C11_in_H"],"to":"C11_entry_word"},"actual_direction":{"visited_from":["C11_first_offset","C11_in_H"],"to":"C11_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C11_first_offset","guard":"present","value":{"type":"u32","value":124,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C11_in_H","guard":"present","value":{"type":"u32","value":3221421364,"unit":null},"offset":124,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":3221421364,"unit":null},"event_count":1}
{"case":"C11","edge":"E07","A":{"key":"/cells/C11.E07","raw":{"line":678,"bytes":[240878,242207],"five":[1329,1,0,0,"6833e87f0447"],"payload_bytes":[240891,242206],"payload_five":[1315,0,0,0,"7b91c633a8bb"]},"sequence_keys":[{"json_pointer":"/cells/C11.E06/output"}]},"B":{"case":"C11","edge":"E07","attribute":"payload","arrow":["C11_entry_word","C11_size_indicator"],"raw":{"line":832,"bytes":[339946,341915],"five":[1969,1,0,0,"6a8e3c0c093d"],"payload_bytes":[340022,341912],"payload_five":[1890,0,0,0,"d0975c98ae72"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[52,253,2,192]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C11_entry_word"],"to":"C11_size_indicator"},"actual_direction":{"visited_from":["C11_entry_word"],"to":"C11_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C11_entry_word","guard":"present","value":{"type":"u32","value":3221421364,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":4,"unit":null},"BEI":{"type":"u8","value":3,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"BAR","index":3},"unit":null}},"unit":null},"event_count":1}
{"case":"C11","edge":"E08","A":{"key":"/cells/C11.E08","raw":{"line":679,"bytes":[242207,243633],"five":[1426,1,0,0,"7ad2e39b186f"],"payload_bytes":[242220,243632],"payload_five":[1412,0,0,0,"0d0ea9b5c642"]},"sequence_keys":[{"json_pointer":"/cells/C11.E06/output"}]},"B":{"case":"C11","edge":"E08","attribute":"payload","arrow":["C11_entry_word","C11_properties"],"raw":{"line":833,"bytes":[341915,343985],"five":[2070,1,0,0,"906647f07b4f"],"payload_bytes":[341987,343982],"payload_five":[1995,0,0,0,"a3893f9b920e"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[52,253,2,192]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C11_entry_word"],"to":"C11_properties"},"actual_direction":{"visited_from":["C11_entry_word"],"to":"C11_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C11_entry_word","guard":"present","value":{"type":"u32","value":3221421364,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":253,"unit":null},"PP_class":{"type":"enum","value":"reserved_memory","unit":null},"SP":{"type":"u8","value":2,"unit":null},"SP_class":{"type":"enum","value":"io","unit":null}},"unit":null},"event_count":1}
{"case":"C11","edge":"E09","A":{"key":"/cells/C11.E09","raw":{"line":680,"bytes":[243633,244855],"five":[1222,1,0,0,"7632743b621f"],"payload_bytes":[243646,244854],"payload_five":[1208,0,0,0,"75bbb4875485"]},"sequence_keys":[{"json_pointer":"/cells/C11.E06/output"}]},"B":{"case":"C11","edge":"E09","attribute":"payload","arrow":["C11_entry_word","C11_entry_flags"],"raw":{"line":834,"bytes":[343985,345799],"five":[1814,1,0,0,"6f8dc71b285f"],"payload_bytes":[344058,345796],"payload_five":[1738,0,0,0,"2cb2b886b8b4"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[52,253,2,192]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C11_entry_word"],"to":"C11_entry_flags"},"actual_direction":{"visited_from":["C11_entry_word"],"to":"C11_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C11_entry_word","guard":"present","value":{"type":"u32","value":3221421364,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":true,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C11","edge":"E10","A":{"key":"/cells/C11.E10","raw":{"line":681,"bytes":[244855,246478],"five":[1623,1,0,0,"066e7f5bbe39"],"payload_bytes":[244868,246477],"payload_five":[1609,0,0,0,"ee260135ffc1"]},"sequence_keys":[{"json_pointer":"/cells/C11.E06/output"},{"json_pointer":"/cases/C11/L/value"}]},"B":{"case":"C11","edge":"E10","attribute":"payload","arrow":["C11_entry_word","C11_base_low"],"raw":{"line":835,"bytes":[345799,348270],"five":[2471,1,0,0,"f4901b7e0633"],"payload_bytes":[345869,348267],"payload_five":[2398,0,0,0,"f5f013a3826c"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C11_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[52,253,2,192],"L":[3,0,11,0]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C11_entry_word","C11_in_L"],"to":"C11_base_low"},"actual_direction":{"visited_from":["C11_entry_word","C11_in_L"],"to":"C11_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C11_entry_word","guard":"present","value":{"type":"u32","value":3221421364,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C11_in_L","guard":"present","value":{"type":"u32","value":720899,"unit":null},"offset":128,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":720896,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C11","edge":"E11","A":{"key":"/cells/C11.E11","raw":{"line":682,"bytes":[246478,248088],"five":[1610,1,0,0,"870238cd7401"],"payload_bytes":[246491,248087],"payload_five":[1596,0,0,0,"d722087901de"]},"sequence_keys":[{"json_pointer":"/cells/C11.E06/output"},{"json_pointer":"/cases/C11/O/value"}]},"B":{"case":"C11","edge":"E11","attribute":"payload","arrow":["C11_entry_word","C11_max_low"],"raw":{"line":836,"bytes":[348270,350727],"five":[2457,1,0,0,"ecabc27a6d44"],"payload_bytes":[348339,350724],"payload_five":[2385,0,0,0,"e8451b5303a4"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C11_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[52,253,2,192],"O":[192,2,0,0]}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C11_entry_word","C11_in_O"],"to":"C11_max_low"},"actual_direction":{"visited_from":["C11_entry_word","C11_in_O"],"to":"C11_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C11_entry_word","guard":"present","value":{"type":"u32","value":3221421364,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C11_in_O","guard":"present","value":{"type":"u32","value":704,"unit":null},"offset":132,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":704,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C11","edge":"E12","A":{"key":"/cells/C11.E12","raw":{"line":683,"bytes":[248088,250307],"five":[2219,1,0,0,"079d64ec01f7"],"payload_bytes":[248101,250306],"payload_five":[2205,0,0,0,"98d0b3be26ad"]},"sequence_keys":[{"json_pointer":"/cells/C11.E10/output"},{"json_pointer":"/cells/C11.E11/output"}]},"B":{"case":"C11","edge":"E12","attribute":"payload","arrow":["C11_base_low","C11_low_pair"],"raw":{"line":837,"bytes":[350727,353773],"five":[3046,1,0,0,"c92ac50f39de"],"payload_bytes":[350795,353770],"payload_five":[2975,0,0,0,"aa44d9b94218"]},"sequence_keys":[{"arrow":{"case":"C11","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C11","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[215,215],"bytes":[19523,19597],"five":[74,1,0,0,"89db0a7b0912"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C11_base_low","C11_max_low"],"to":"C11_low_pair"},"actual_direction":{"visited_from":["C11_base_low","C11_max_low"],"to":"C11_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C11_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":720896,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C11_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":704,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":720896,"unit":null},"max_low":{"type":"u32","value":704,"unit":null},"base_is64":{"type":"bool","value":true,"unit":null},"max_is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
```

### C12

```jsonl
{"case":"C12","edge":"E01","A":{"key":"/cells/C12.E01","raw":{"line":684,"bytes":[250307,251614],"five":[1307,1,0,0,"ed0ecf566c99"],"payload_bytes":[250320,251613],"payload_five":[1293,0,0,0,"9a7aeaceef74"]},"sequence_keys":[{"json_pointer":"/cases/C12/hdr/value"}]},"B":{"case":"C12","edge":"E01","attribute":"payload","arrow":["C12_in_hdr","C12_header_role"],"raw":{"line":838,"bytes":[353773,355499],"five":[1726,1,0,0,"9baaa68bda45"],"payload_bytes":[353842,355496],"payload_five":[1654,0,0,0,"52dffe4b8017"]},"sequence_keys":[{"node":"C12_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[1]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C12_in_hdr"],"to":"C12_header_role"},"actual_direction":{"visited_from":["C12_in_hdr"],"to":"C12_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C12_in_hdr","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C12","edge":"E02","A":{"key":"/cells/C12.E02","raw":{"line":685,"bytes":[251614,252558],"five":[944,1,0,0,"cb62f5b41b39"],"payload_bytes":[251627,252557],"payload_five":[930,0,0,0,"01a3a80b6ad7"]},"sequence_keys":[{"json_pointer":"/cases/C12/ID/value"}]},"B":{"case":"C12","edge":"E02","attribute":"payload","arrow":["C12_in_ID","C12_capability_id"],"raw":{"line":839,"bytes":[355499,356797],"five":[1298,1,0,0,"a800790b6692"],"payload_bytes":[355569,356794],"payload_five":[1225,0,0,0,"9e4abfa6f0be"]},"sequence_keys":[{"node":"C12_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C12_in_ID"],"to":"C12_capability_id"},"actual_direction":{"visited_from":["C12_in_ID"],"to":"C12_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C12_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":176,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C12","edge":"E03","A":{"key":"/cells/C12.E03","raw":{"line":686,"bytes":[252558,253955],"five":[1397,1,0,0,"ab8d3384adfa"],"payload_bytes":[252571,253954],"payload_five":[1383,0,0,0,"b80ff298e274"]},"sequence_keys":[{"json_pointer":"/cells/C12.E02/output"},{"json_pointer":"/cases/C12/N/value"}]},"B":{"case":"C12","edge":"E03","attribute":"payload","arrow":["C12_capability_id","C12_entry_count"],"raw":{"line":840,"bytes":[356797,358805],"five":[2008,1,0,0,"3df6ea56c2d9"],"payload_bytes":[356873,358802],"payload_five":[1929,0,0,0,"d69ab0dcf1e3"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C12_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[193]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C12_capability_id","C12_in_N"],"to":"C12_entry_count"},"actual_direction":{"visited_from":["C12_capability_id","C12_in_N"],"to":"C12_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C12_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C12_in_N","guard":"present","value":{"type":"u8","value":193,"unit":null},"offset":178,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C12","edge":"E04","A":{"key":"/cells/C12.E04","raw":{"line":687,"bytes":[253955,256499],"five":[2544,1,0,0,"ee8f57190740"],"payload_bytes":[253968,256498],"payload_five":[2530,0,0,0,"58b6f5355350"]},"sequence_keys":[{"json_pointer":"/cells/C12.E01/output"},{"json_pointer":"/cells/C12.E02/output"},{"json_pointer":"/cases/C12/F/value"}]},"B":{"case":"C12","edge":"E04","attribute":"payload","arrow":["C12_header_role","C12_bridge_buses"],"raw":{"line":841,"bytes":[358805,362358],"five":[3553,1,0,0,"46ac38ed099e"],"payload_bytes":[358880,362355],"payload_five":[3475,0,0,0,"d70e56a28a63"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C12","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C12_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[12,77,32,16]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C12_header_role","C12_capability_id","C12_in_F"],"to":"C12_bridge_buses"},"actual_direction":{"visited_from":["C12_header_role","C12_capability_id","C12_in_F"],"to":"C12_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C12_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C12_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C12_in_F","guard":"present","value":{"type":"u32","value":270552332,"unit":null},"offset":180,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270552332,"unit":null},"secondary":{"type":"u8","value":12,"unit":"bus_number"},"subordinate":{"type":"u8","value":77,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C12","edge":"E05","A":{"key":"/cells/C12.E05","raw":{"line":688,"bytes":[256499,258785],"five":[2286,1,0,0,"b62e970e201f"],"payload_bytes":[256512,258784],"payload_five":[2272,0,0,0,"48ffd746c3f8"]},"sequence_keys":[{"json_pointer":"/cells/C12.E01/output"},{"json_pointer":"/cells/C12.E03/output"},{"json_pointer":"/cases/C12/b/value"}]},"B":{"case":"C12","edge":"E05","attribute":"payload","arrow":["C12_header_role","C12_first_offset"],"raw":{"line":842,"bytes":[362358,365593],"five":[3235,1,0,0,"726c6133e472"],"payload_bytes":[362433,365590],"payload_five":[3157,0,0,0,"d8774969b8d8"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C12","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C12_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[176]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C12_header_role","C12_entry_count","C12_in_b"],"to":"C12_first_offset"},"actual_direction":{"visited_from":["C12_header_role","C12_entry_count","C12_in_b"],"to":"C12_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C12_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C12_entry_count","guard":"positive_count","value":{"type":"u8","value":1,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C12_in_b","guard":"present","value":{"type":"u32","value":176,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":184,"unit":"config_byte_offset"},"event_count":1}
{"case":"C12","edge":"E06","A":{"key":"/cells/C12.E06","raw":{"line":689,"bytes":[258785,260259],"five":[1474,1,0,0,"7dcf6d8d9d12"],"payload_bytes":[258798,260258],"payload_five":[1460,0,0,0,"90dd9a566345"]},"sequence_keys":[{"json_pointer":"/cells/C12.E05/output"},{"json_pointer":"/cases/C12/H/value"}]},"B":{"case":"C12","edge":"E06","attribute":"payload","arrow":["C12_first_offset","C12_entry_word"],"raw":{"line":843,"bytes":[365593,367758],"five":[2165,1,0,0,"5a066c0a5a2b"],"payload_bytes":[365667,367755],"payload_five":[2088,0,0,0,"881f2a9233d4"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C12_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[79,254,1,0]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C12_first_offset","C12_in_H"],"to":"C12_entry_word"},"actual_direction":{"visited_from":["C12_first_offset","C12_in_H"],"to":"C12_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C12_first_offset","guard":"present","value":{"type":"u32","value":184,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C12_in_H","guard":"present","value":{"type":"u32","value":130639,"unit":null},"offset":184,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":130639,"unit":null},"event_count":1}
{"case":"C12","edge":"E07","A":{"key":"/cells/C12.E07","raw":{"line":690,"bytes":[260259,261580],"five":[1321,1,0,0,"5faffc4c5d72"],"payload_bytes":[260272,261579],"payload_five":[1307,0,0,0,"ce9a48b8fb1f"]},"sequence_keys":[{"json_pointer":"/cells/C12.E06/output"}]},"B":{"case":"C12","edge":"E07","attribute":"payload","arrow":["C12_entry_word","C12_size_indicator"],"raw":{"line":844,"bytes":[367758,369717],"five":[1959,1,0,0,"4c9be730f2bb"],"payload_bytes":[367834,369714],"payload_five":[1880,0,0,0,"c59cccdab0f0"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[79,254,1,0]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C12_entry_word"],"to":"C12_size_indicator"},"actual_direction":{"visited_from":["C12_entry_word"],"to":"C12_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C12_entry_word","guard":"present","value":{"type":"u32","value":130639,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":7,"unit":null},"BEI":{"type":"u8","value":4,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"BAR","index":4},"unit":null}},"unit":null},"event_count":1}
{"case":"C12","edge":"E08","A":{"key":"/cells/C12.E08","raw":{"line":691,"bytes":[261580,263010],"five":[1430,1,0,0,"77c015ec9af1"],"payload_bytes":[261593,263009],"payload_five":[1416,0,0,0,"fa27a49ac3f1"]},"sequence_keys":[{"json_pointer":"/cells/C12.E06/output"}]},"B":{"case":"C12","edge":"E08","attribute":"payload","arrow":["C12_entry_word","C12_properties"],"raw":{"line":845,"bytes":[369717,371789],"five":[2072,1,0,0,"319c6fe1cfb6"],"payload_bytes":[369789,371786],"payload_five":[1997,0,0,0,"24bac16fc8d0"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[79,254,1,0]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C12_entry_word"],"to":"C12_properties"},"actual_direction":{"visited_from":["C12_entry_word"],"to":"C12_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C12_entry_word","guard":"present","value":{"type":"u32","value":130639,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":254,"unit":null},"PP_class":{"type":"enum","value":"reserved_io","unit":null},"SP":{"type":"u8","value":1,"unit":null},"SP_class":{"type":"enum","value":"mem_prefetch","unit":null}},"unit":null},"event_count":1}
{"case":"C12","edge":"E09","A":{"key":"/cells/C12.E09","raw":{"line":692,"bytes":[263010,264228],"five":[1218,1,0,0,"556851d2a97c"],"payload_bytes":[263023,264227],"payload_five":[1204,0,0,0,"af5eedff279c"]},"sequence_keys":[{"json_pointer":"/cells/C12.E06/output"}]},"B":{"case":"C12","edge":"E09","attribute":"payload","arrow":["C12_entry_word","C12_entry_flags"],"raw":{"line":846,"bytes":[371789,373597],"five":[1808,1,0,0,"9b78f433e6eb"],"payload_bytes":[371862,373594],"payload_five":[1732,0,0,0,"361f4eb51730"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[79,254,1,0]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C12_entry_word"],"to":"C12_entry_flags"},"actual_direction":{"visited_from":["C12_entry_word"],"to":"C12_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C12_entry_word","guard":"present","value":{"type":"u32","value":130639,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":false,"unit":null},"enable":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C12","edge":"E10","A":{"key":"/cells/C12.E10","raw":{"line":693,"bytes":[264228,265845],"five":[1617,1,0,0,"1de7821d809c"],"payload_bytes":[264241,265844],"payload_five":[1603,0,0,0,"71f1b184548b"]},"sequence_keys":[{"json_pointer":"/cells/C12.E06/output"},{"json_pointer":"/cases/C12/L/value"}]},"B":{"case":"C12","edge":"E10","attribute":"payload","arrow":["C12_entry_word","C12_base_low"],"raw":{"line":847,"bytes":[373597,376060],"five":[2463,1,0,0,"f2916da30e16"],"payload_bytes":[373667,376057],"payload_five":[2390,0,0,0,"b79bf16dfcae"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C12_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[79,254,1,0],"L":[0,0,12,0]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C12_entry_word","C12_in_L"],"to":"C12_base_low"},"actual_direction":{"visited_from":["C12_entry_word","C12_in_L"],"to":"C12_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C12_entry_word","guard":"present","value":{"type":"u32","value":130639,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C12_in_L","guard":"present","value":{"type":"u32","value":786432,"unit":null},"offset":188,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":786432,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C12","edge":"E11","A":{"key":"/cells/C12.E11","raw":{"line":694,"bytes":[265845,267445],"five":[1600,1,0,0,"1c26a1ee9809"],"payload_bytes":[265858,267444],"payload_five":[1586,0,0,0,"61517f2a1103"]},"sequence_keys":[{"json_pointer":"/cells/C12.E06/output"},{"json_pointer":"/cases/C12/O/value"}]},"B":{"case":"C12","edge":"E11","attribute":"payload","arrow":["C12_entry_word","C12_max_low"],"raw":{"line":848,"bytes":[376060,378503],"five":[2443,1,0,0,"0fff73928caf"],"payload_bytes":[376129,378500],"payload_five":[2371,0,0,0,"82a437f14a11"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C12_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[79,254,1,0],"O":[3,3,0,0]}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C12_entry_word","C12_in_O"],"to":"C12_max_low"},"actual_direction":{"visited_from":["C12_entry_word","C12_in_O"],"to":"C12_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C12_entry_word","guard":"present","value":{"type":"u32","value":130639,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C12_in_O","guard":"present","value":{"type":"u32","value":771,"unit":null},"offset":192,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":768,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C12","edge":"E12","A":{"key":"/cells/C12.E12","raw":{"line":695,"bytes":[267445,269664],"five":[2219,1,0,0,"f2852bbd12f8"],"payload_bytes":[267458,269663],"payload_five":[2205,0,0,0,"6290b7004d18"]},"sequence_keys":[{"json_pointer":"/cells/C12.E10/output"},{"json_pointer":"/cells/C12.E11/output"}]},"B":{"case":"C12","edge":"E12","attribute":"payload","arrow":["C12_base_low","C12_low_pair"],"raw":{"line":849,"bytes":[378503,381549],"five":[3046,1,0,0,"3dfd65ec61b8"],"payload_bytes":[378571,381546],"payload_five":[2975,0,0,0,"815681c7b348"]},"sequence_keys":[{"arrow":{"case":"C12","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C12","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[216,216],"bytes":[19597,19676],"five":[79,1,0,0,"aa2e553a7ace"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C12_base_low","C12_max_low"],"to":"C12_low_pair"},"actual_direction":{"visited_from":["C12_base_low","C12_max_low"],"to":"C12_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C12_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":786432,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C12_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":768,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":786432,"unit":null},"max_low":{"type":"u32","value":768,"unit":null},"base_is64":{"type":"bool","value":false,"unit":null},"max_is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
```

### C13

```jsonl
{"case":"C13","edge":"E01","A":{"key":"/cells/C13.E01","raw":{"line":696,"bytes":[269664,270971],"five":[1307,1,0,0,"d6d37e997b30"],"payload_bytes":[269677,270970],"payload_five":[1293,0,0,0,"60100b5b87d5"]},"sequence_keys":[{"json_pointer":"/cases/C13/hdr/value"}]},"B":{"case":"C13","edge":"E01","attribute":"payload","arrow":["C13_in_hdr","C13_header_role"],"raw":{"line":850,"bytes":[381549,383275],"five":[1726,1,0,0,"22258d606c22"],"payload_bytes":[381618,383272],"payload_five":[1654,0,0,0,"0440994f5c7a"]},"sequence_keys":[{"node":"C13_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[1]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C13_in_hdr"],"to":"C13_header_role"},"actual_direction":{"visited_from":["C13_in_hdr"],"to":"C13_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C13_in_hdr","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C13","edge":"E02","A":{"key":"/cells/C13.E02","raw":{"line":697,"bytes":[270971,271914],"five":[943,1,0,0,"859a3a07d0f3"],"payload_bytes":[270984,271913],"payload_five":[929,0,0,0,"115dd7946b83"]},"sequence_keys":[{"json_pointer":"/cases/C13/ID/value"}]},"B":{"case":"C13","edge":"E02","attribute":"payload","arrow":["C13_in_ID","C13_capability_id"],"raw":{"line":851,"bytes":[383275,384572],"five":[1297,1,0,0,"0bdce50809dc"],"payload_bytes":[383345,384569],"payload_five":[1224,0,0,0,"a4a29826485f"]},"sequence_keys":[{"node":"C13_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C13_in_ID"],"to":"C13_capability_id"},"actual_direction":{"visited_from":["C13_in_ID"],"to":"C13_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C13_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":64,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C13","edge":"E03","A":{"key":"/cells/C13.E03","raw":{"line":698,"bytes":[271914,273306],"five":[1392,1,0,0,"a7a0f2f43270"],"payload_bytes":[271927,273305],"payload_five":[1378,0,0,0,"914c6723244c"]},"sequence_keys":[{"json_pointer":"/cells/C13.E02/output"},{"json_pointer":"/cases/C13/N/value"}]},"B":{"case":"C13","edge":"E03","attribute":"payload","arrow":["C13_capability_id","C13_entry_count"],"raw":{"line":852,"bytes":[384572,386573],"five":[2001,1,0,0,"cab35e56791d"],"payload_bytes":[384648,386570],"payload_five":[1922,0,0,0,"68fe95bdcb41"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C13_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[1]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C13_capability_id","C13_in_N"],"to":"C13_entry_count"},"actual_direction":{"visited_from":["C13_capability_id","C13_in_N"],"to":"C13_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C13_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C13_in_N","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":66,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C13","edge":"E04","A":{"key":"/cells/C13.E04","raw":{"line":699,"bytes":[273306,275331],"five":[2025,1,0,0,"d2db1887b57f"],"payload_bytes":[273319,275330],"payload_five":[2011,0,0,0,"b3a234147677"]},"sequence_keys":[{"json_pointer":"/cells/C13.E01/output"},{"json_pointer":"/cells/C13.E02/output"},{"json_pointer":"/cases/C13/F/value"}]},"B":{"case":"C13","edge":"E04","attribute":"payload","arrow":["C13_header_role","C13_bridge_buses"],"raw":{"line":853,"bytes":[386573,389443],"five":[2870,1,0,0,"9a564f9b381c"],"payload_bytes":[386648,389440],"payload_five":[2792,0,0,0,"bfed933a4826"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C13","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C13_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C13_header_role","C13_capability_id","C13_in_F"],"to":"C13_bridge_buses"},"actual_direction":{"visited_from":["C13_header_role","C13_capability_id","C13_in_F"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C13_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C13_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C13_in_F","guard":"present","value":null,"offset":68,"result":"missing"}],"acquired":["E01","E02"],"unvisited":[],"first_cause":{"root_cell":"E04","root_check":"F","predicate":"present","actual":null,"offset":68,"path":["E04"],"local_check":"F"},"output":null,"event_count":0}
{"case":"C13","edge":"E05","A":{"key":"/cells/C13.E05","raw":{"line":700,"bytes":[275331,277613],"five":[2282,1,0,0,"ec3869611bf7"],"payload_bytes":[275344,277612],"payload_five":[2268,0,0,0,"03bc25fc81b9"]},"sequence_keys":[{"json_pointer":"/cells/C13.E01/output"},{"json_pointer":"/cells/C13.E03/output"},{"json_pointer":"/cases/C13/b/value"}]},"B":{"case":"C13","edge":"E05","attribute":"payload","arrow":["C13_header_role","C13_first_offset"],"raw":{"line":854,"bytes":[389443,392673],"five":[3230,1,0,0,"7ecd617c0d43"],"payload_bytes":[389518,392670],"payload_five":[3152,0,0,0,"4675c602b774"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C13","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C13_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[64]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C13_header_role","C13_entry_count","C13_in_b"],"to":"C13_first_offset"},"actual_direction":{"visited_from":["C13_header_role","C13_entry_count","C13_in_b"],"to":"C13_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C13_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C13_entry_count","guard":"positive_count","value":{"type":"u8","value":1,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C13_in_b","guard":"present","value":{"type":"u32","value":64,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":72,"unit":"config_byte_offset"},"event_count":1}
{"case":"C13","edge":"E06","A":{"key":"/cells/C13.E06","raw":{"line":701,"bytes":[277613,279099],"five":[1486,1,0,0,"ec49bb857fba"],"payload_bytes":[277626,279098],"payload_five":[1472,0,0,0,"cf8b948bffd5"]},"sequence_keys":[{"json_pointer":"/cells/C13.E05/output"},{"json_pointer":"/cases/C13/H/value"}]},"B":{"case":"C13","edge":"E06","attribute":"payload","arrow":["C13_first_offset","C13_entry_word"],"raw":{"line":855,"bytes":[392673,394856],"five":[2183,1,0,0,"dec8f6646b1b"],"payload_bytes":[392747,394853],"payload_five":[2106,0,0,0,"a29de38db946"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C13_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[162,255,0,192]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C13_first_offset","C13_in_H"],"to":"C13_entry_word"},"actual_direction":{"visited_from":["C13_first_offset","C13_in_H"],"to":"C13_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C13_first_offset","guard":"present","value":{"type":"u32","value":72,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C13_in_H","guard":"present","value":{"type":"u32","value":3221290914,"unit":null},"offset":72,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":3221290914,"unit":null},"event_count":1}
{"case":"C13","edge":"E07","A":{"key":"/cells/C13.E07","raw":{"line":702,"bytes":[279099,280436],"five":[1337,1,0,0,"e73eb51174dd"],"payload_bytes":[279112,280435],"payload_five":[1323,0,0,0,"1dffc8334997"]},"sequence_keys":[{"json_pointer":"/cells/C13.E06/output"}]},"B":{"case":"C13","edge":"E07","attribute":"payload","arrow":["C13_entry_word","C13_size_indicator"],"raw":{"line":856,"bytes":[394856,396834],"five":[1978,1,0,0,"cf9856321876"],"payload_bytes":[394932,396831],"payload_five":[1899,0,0,0,"4dcf1a6e0bab"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[162,255,0,192]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C13_entry_word"],"to":"C13_size_indicator"},"actual_direction":{"visited_from":["C13_entry_word"],"to":"C13_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C13_entry_word","guard":"present","value":{"type":"u32","value":3221290914,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":2,"unit":null},"BEI":{"type":"u8","value":10,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"VF_BAR","index":1},"unit":null}},"unit":null},"event_count":1}
{"case":"C13","edge":"E08","A":{"key":"/cells/C13.E08","raw":{"line":703,"bytes":[280436,281880],"five":[1444,1,0,0,"8d9b9726ead4"],"payload_bytes":[280449,281879],"payload_five":[1430,0,0,0,"6abb25004662"]},"sequence_keys":[{"json_pointer":"/cells/C13.E06/output"}]},"B":{"case":"C13","edge":"E08","attribute":"payload","arrow":["C13_entry_word","C13_properties"],"raw":{"line":857,"bytes":[396834,398923],"five":[2089,1,0,0,"1d68905d9dab"],"payload_bytes":[396906,398920],"payload_five":[2014,0,0,0,"b651a8c6ad4f"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[162,255,0,192]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C13_entry_word"],"to":"C13_properties"},"actual_direction":{"visited_from":["C13_entry_word"],"to":"C13_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C13_entry_word","guard":"present","value":{"type":"u32","value":3221290914,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":255,"unit":null},"PP_class":{"type":"enum","value":"unavailable","unit":null},"SP":{"type":"u8","value":0,"unit":null},"SP_class":{"type":"enum","value":"mem_nonprefetch","unit":null}},"unit":null},"event_count":1}
{"case":"C13","edge":"E09","A":{"key":"/cells/C13.E09","raw":{"line":704,"bytes":[281880,283102],"five":[1222,1,0,0,"8f1d7efb4471"],"payload_bytes":[281893,283101],"payload_five":[1208,0,0,0,"04e07e7733d3"]},"sequence_keys":[{"json_pointer":"/cells/C13.E06/output"}]},"B":{"case":"C13","edge":"E09","attribute":"payload","arrow":["C13_entry_word","C13_entry_flags"],"raw":{"line":858,"bytes":[398923,400738],"five":[1815,1,0,0,"62dd1814d6f7"],"payload_bytes":[398996,400735],"payload_five":[1739,0,0,0,"a392ab8f9c06"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[162,255,0,192]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C13_entry_word"],"to":"C13_entry_flags"},"actual_direction":{"visited_from":["C13_entry_word"],"to":"C13_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C13_entry_word","guard":"present","value":{"type":"u32","value":3221290914,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":true,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C13","edge":"E10","A":{"key":"/cells/C13.E10","raw":{"line":705,"bytes":[283102,284725],"five":[1623,1,0,0,"0397c0789326"],"payload_bytes":[283115,284724],"payload_five":[1609,0,0,0,"d0ee076d27f7"]},"sequence_keys":[{"json_pointer":"/cells/C13.E06/output"},{"json_pointer":"/cases/C13/L/value"}]},"B":{"case":"C13","edge":"E10","attribute":"payload","arrow":["C13_entry_word","C13_base_low"],"raw":{"line":859,"bytes":[400738,403210],"five":[2472,1,0,0,"9d9f14143f34"],"payload_bytes":[400808,403207],"payload_five":[2399,0,0,0,"fffae0160a05"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C13_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[162,255,0,192],"L":[1,0,13,0]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C13_entry_word","C13_in_L"],"to":"C13_base_low"},"actual_direction":{"visited_from":["C13_entry_word","C13_in_L"],"to":"C13_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C13_entry_word","guard":"present","value":{"type":"u32","value":3221290914,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C13_in_L","guard":"present","value":{"type":"u32","value":851969,"unit":null},"offset":76,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":851968,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C13","edge":"E11","A":{"key":"/cells/C13.E11","raw":{"line":706,"bytes":[284725,286331],"five":[1606,1,0,0,"ae4a98cae8fe"],"payload_bytes":[284738,286330],"payload_five":[1592,0,0,0,"5e39e473953b"]},"sequence_keys":[{"json_pointer":"/cells/C13.E06/output"},{"json_pointer":"/cases/C13/O/value"}]},"B":{"case":"C13","edge":"E11","attribute":"payload","arrow":["C13_entry_word","C13_max_low"],"raw":{"line":860,"bytes":[403210,405663],"five":[2453,1,0,0,"97d27d8b8d82"],"payload_bytes":[403279,405660],"payload_five":[2381,0,0,0,"1d303db97c19"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C13_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[162,255,0,192],"O":[66,3,0,0]}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C13_entry_word","C13_in_O"],"to":"C13_max_low"},"actual_direction":{"visited_from":["C13_entry_word","C13_in_O"],"to":"C13_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C13_entry_word","guard":"present","value":{"type":"u32","value":3221290914,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C13_in_O","guard":"present","value":{"type":"u32","value":834,"unit":null},"offset":80,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":832,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C13","edge":"E12","A":{"key":"/cells/C13.E12","raw":{"line":707,"bytes":[286331,288550],"five":[2219,1,0,0,"62bd489d94af"],"payload_bytes":[286344,288549],"payload_five":[2205,0,0,0,"53a1dd02771d"]},"sequence_keys":[{"json_pointer":"/cells/C13.E10/output"},{"json_pointer":"/cells/C13.E11/output"}]},"B":{"case":"C13","edge":"E12","attribute":"payload","arrow":["C13_base_low","C13_low_pair"],"raw":{"line":861,"bytes":[405663,408709],"five":[3046,1,0,0,"09559dadf793"],"payload_bytes":[405731,408706],"payload_five":[2975,0,0,0,"dff0fedc26b3"]},"sequence_keys":[{"arrow":{"case":"C13","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C13","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[217,217],"bytes":[19676,19750],"five":[74,1,0,0,"abb1593a76d8"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C13_base_low","C13_max_low"],"to":"C13_low_pair"},"actual_direction":{"visited_from":["C13_base_low","C13_max_low"],"to":"C13_low_pair"},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C13_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":851968,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C13_max_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":832,"unit":null},"is64":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"}],"acquired":["E10","E11"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"base_low":{"type":"u32","value":851968,"unit":null},"max_low":{"type":"u32","value":832,"unit":null},"base_is64":{"type":"bool","value":false,"unit":null},"max_is64":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
```

### C14

```jsonl
{"case":"C14","edge":"E01","A":{"key":"/cells/C14.E01","raw":{"line":708,"bytes":[288550,289859],"five":[1309,1,0,0,"f87c4f2052ce"],"payload_bytes":[288563,289858],"payload_five":[1295,0,0,0,"67f65375208f"]},"sequence_keys":[{"json_pointer":"/cases/C14/hdr/value"}]},"B":{"case":"C14","edge":"E01","attribute":"payload","arrow":["C14_in_hdr","C14_header_role"],"raw":{"line":862,"bytes":[408709,410439],"five":[1730,1,0,0,"271771996682"],"payload_bytes":[408778,410436],"payload_five":[1658,0,0,0,"d99f4b57af1c"]},"sequence_keys":[{"node":"C14_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[129]}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C14_in_hdr"],"to":"C14_header_role"},"actual_direction":{"visited_from":["C14_in_hdr"],"to":"C14_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C14_in_hdr","guard":"present","value":{"type":"u8","value":129,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C14","edge":"E02","A":{"key":"/cells/C14.E02","raw":{"line":709,"bytes":[289859,290802],"five":[943,1,0,0,"fbe40919e38b"],"payload_bytes":[289872,290801],"payload_five":[929,0,0,0,"fd5c1a470161"]},"sequence_keys":[{"json_pointer":"/cases/C14/ID/value"}]},"B":{"case":"C14","edge":"E02","attribute":"payload","arrow":["C14_in_ID","C14_capability_id"],"raw":{"line":863,"bytes":[410439,411736],"five":[1297,1,0,0,"36dfd7fdd29d"],"payload_bytes":[410509,411733],"payload_five":[1224,0,0,0,"7a61f6450bf8"]},"sequence_keys":[{"node":"C14_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C14_in_ID"],"to":"C14_capability_id"},"actual_direction":{"visited_from":["C14_in_ID"],"to":"C14_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C14_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":88,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C14","edge":"E03","A":{"key":"/cells/C14.E03","raw":{"line":710,"bytes":[290802,292198],"five":[1396,1,0,0,"b4f761efe361"],"payload_bytes":[290815,292197],"payload_five":[1382,0,0,0,"baad7455e974"]},"sequence_keys":[{"json_pointer":"/cells/C14.E02/output"},{"json_pointer":"/cases/C14/N/value"}]},"B":{"case":"C14","edge":"E03","attribute":"payload","arrow":["C14_capability_id","C14_entry_count"],"raw":{"line":864,"bytes":[411736,413743],"five":[2007,1,0,0,"4ed03e90d8b8"],"payload_bytes":[411812,413740],"payload_five":[1928,0,0,0,"59754666ab8a"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C14_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[131]}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C14_capability_id","C14_in_N"],"to":"C14_entry_count"},"actual_direction":{"visited_from":["C14_capability_id","C14_in_N"],"to":"C14_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C14_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C14_in_N","guard":"present","value":{"type":"u8","value":131,"unit":null},"offset":90,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":3,"unit":"entries"},"event_count":1}
{"case":"C14","edge":"E04","A":{"key":"/cells/C14.E04","raw":{"line":711,"bytes":[292198,294739],"five":[2541,1,0,0,"a67f1cf38d12"],"payload_bytes":[292211,294738],"payload_five":[2527,0,0,0,"405fb0f62b4d"]},"sequence_keys":[{"json_pointer":"/cells/C14.E01/output"},{"json_pointer":"/cells/C14.E02/output"},{"json_pointer":"/cases/C14/F/value"}]},"B":{"case":"C14","edge":"E04","attribute":"payload","arrow":["C14_header_role","C14_bridge_buses"],"raw":{"line":865,"bytes":[413743,417293],"five":[3550,1,0,0,"ca53b3dbedbe"],"payload_bytes":[413818,417290],"payload_five":[3472,0,0,0,"965fa60fe0ae"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C14","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C14_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[14,79,32,16]}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C14_header_role","C14_capability_id","C14_in_F"],"to":"C14_bridge_buses"},"actual_direction":{"visited_from":["C14_header_role","C14_capability_id","C14_in_F"],"to":"C14_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C14_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C14_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C14_in_F","guard":"present","value":{"type":"u32","value":270552846,"unit":null},"offset":92,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270552846,"unit":null},"secondary":{"type":"u8","value":14,"unit":"bus_number"},"subordinate":{"type":"u8","value":79,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C14","edge":"E05","A":{"key":"/cells/C14.E05","raw":{"line":712,"bytes":[294739,297019],"five":[2280,1,0,0,"a8bc546d75da"],"payload_bytes":[294752,297018],"payload_five":[2266,0,0,0,"9496d3913c94"]},"sequence_keys":[{"json_pointer":"/cells/C14.E01/output"},{"json_pointer":"/cells/C14.E03/output"},{"json_pointer":"/cases/C14/b/value"}]},"B":{"case":"C14","edge":"E05","attribute":"payload","arrow":["C14_header_role","C14_first_offset"],"raw":{"line":866,"bytes":[417293,420521],"five":[3228,1,0,0,"929e0d22acfb"],"payload_bytes":[417368,420518],"payload_five":[3150,0,0,0,"acd7fae9d1a5"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C14","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C14_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[88]}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C14_header_role","C14_entry_count","C14_in_b"],"to":"C14_first_offset"},"actual_direction":{"visited_from":["C14_header_role","C14_entry_count","C14_in_b"],"to":"C14_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C14_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C14_entry_count","guard":"positive_count","value":{"type":"u8","value":3,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C14_in_b","guard":"present","value":{"type":"u32","value":88,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":96,"unit":"config_byte_offset"},"event_count":1}
{"case":"C14","edge":"E06","A":{"key":"/cells/C14.E06","raw":{"line":713,"bytes":[297019,298309],"five":[1290,1,0,0,"eb114898fbf5"],"payload_bytes":[297032,298308],"payload_five":[1276,0,0,0,"b321981fbbbf"]},"sequence_keys":[{"json_pointer":"/cells/C14.E05/output"},{"json_pointer":"/cases/C14/H/value"}]},"B":{"case":"C14","edge":"E06","attribute":"payload","arrow":["C14_first_offset","C14_entry_word"],"raw":{"line":867,"bytes":[420521,422399],"five":[1878,1,0,0,"fede80db3805"],"payload_bytes":[420595,422396],"payload_five":[1801,0,0,0,"f9af113a812c"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C14_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C14_first_offset","C14_in_H"],"to":"C14_entry_word"},"actual_direction":{"visited_from":["C14_first_offset","C14_in_H"],"to":null},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C14_first_offset","guard":"present","value":{"type":"u32","value":96,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C14_in_H","guard":"present","value":null,"offset":96,"result":"missing"}],"acquired":["E05"],"unvisited":[],"first_cause":{"root_cell":"E06","root_check":"H","predicate":"present","actual":null,"offset":96,"path":["E06"],"local_check":"H"},"output":null,"event_count":0}
{"case":"C14","edge":"E07","A":{"key":"/cells/C14.E07","raw":{"line":714,"bytes":[298309,299142],"five":[833,1,0,0,"0e3dbb022991"],"payload_bytes":[298322,299141],"payload_five":[819,0,0,0,"6e28d38d9a59"]},"sequence_keys":[{"json_pointer":"/cells/C14.E06/output"}]},"B":{"case":"C14","edge":"E07","attribute":"payload","arrow":["C14_entry_word","C14_size_indicator"],"raw":{"line":868,"bytes":[422399,423549],"five":[1150,1,0,0,"95dba93154e0"],"payload_bytes":[422475,423546],"payload_five":[1071,0,0,0,"33ff146041b5"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C14_entry_word"],"to":"C14_size_indicator"},"actual_direction":{"visited_from":["C14_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C14_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E06","root_check":"H","predicate":"present","actual":null,"offset":96,"path":["E07","E06"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C14","edge":"E08","A":{"key":"/cells/C14.E08","raw":{"line":715,"bytes":[299142,299988],"five":[846,1,0,0,"efcf6a695209"],"payload_bytes":[299155,299987],"payload_five":[832,0,0,0,"64500dc990be"]},"sequence_keys":[{"json_pointer":"/cells/C14.E06/output"}]},"B":{"case":"C14","edge":"E08","attribute":"payload","arrow":["C14_entry_word","C14_properties"],"raw":{"line":869,"bytes":[423549,424700],"five":[1151,1,0,0,"2f01445cb49b"],"payload_bytes":[423621,424697],"payload_five":[1076,0,0,0,"6066ea625518"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C14_entry_word"],"to":"C14_properties"},"actual_direction":{"visited_from":["C14_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C14_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E06","root_check":"H","predicate":"present","actual":null,"offset":96,"path":["E08","E06"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C14","edge":"E09","A":{"key":"/cells/C14.E09","raw":{"line":716,"bytes":[299988,300826],"five":[838,1,0,0,"0a38636c4bdb"],"payload_bytes":[300001,300825],"payload_five":[824,0,0,0,"ab91dc56697f"]},"sequence_keys":[{"json_pointer":"/cells/C14.E06/output"}]},"B":{"case":"C14","edge":"E09","attribute":"payload","arrow":["C14_entry_word","C14_entry_flags"],"raw":{"line":870,"bytes":[424700,425839],"five":[1139,1,0,0,"1eb9a0669772"],"payload_bytes":[424773,425836],"payload_five":[1063,0,0,0,"6521eb03e055"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C14_entry_word"],"to":"C14_entry_flags"},"actual_direction":{"visited_from":["C14_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C14_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E06","root_check":"H","predicate":"present","actual":null,"offset":96,"path":["E09","E06"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C14","edge":"E10","A":{"key":"/cells/C14.E10","raw":{"line":717,"bytes":[300826,301787],"five":[961,1,0,0,"e860eeed33c1"],"payload_bytes":[300839,301786],"payload_five":[947,0,0,0,"707af84c6d6b"]},"sequence_keys":[{"json_pointer":"/cells/C14.E06/output"},{"json_pointer":"/cases/C14/L/value"}]},"B":{"case":"C14","edge":"E10","attribute":"payload","arrow":["C14_entry_word","C14_base_low"],"raw":{"line":871,"bytes":[425839,427205],"five":[1366,1,0,0,"b06cc894a902"],"payload_bytes":[425909,427202],"payload_five":[1293,0,0,0,"d8f519ef7edf"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C14_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C14_entry_word","C14_in_L"],"to":"C14_base_low"},"actual_direction":{"visited_from":["C14_entry_word"],"to":null},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C14_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["L"],"first_cause":{"root_cell":"E06","root_check":"H","predicate":"present","actual":null,"offset":96,"path":["E10","E06"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C14","edge":"E11","A":{"key":"/cells/C14.E11","raw":{"line":718,"bytes":[301787,302747],"five":[960,1,0,0,"74fc504726f9"],"payload_bytes":[301800,302746],"payload_five":[946,0,0,0,"c8ed95b252f5"]},"sequence_keys":[{"json_pointer":"/cells/C14.E06/output"},{"json_pointer":"/cases/C14/O/value"}]},"B":{"case":"C14","edge":"E11","attribute":"payload","arrow":["C14_entry_word","C14_max_low"],"raw":{"line":872,"bytes":[427205,428568],"five":[1363,1,0,0,"167639ee9872"],"payload_bytes":[427274,428565],"payload_five":[1291,0,0,0,"5dae6bfc3468"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C14_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C14_entry_word","C14_in_O"],"to":"C14_max_low"},"actual_direction":{"visited_from":["C14_entry_word"],"to":null},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C14_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["O"],"first_cause":{"root_cell":"E06","root_check":"H","predicate":"present","actual":null,"offset":96,"path":["E11","E06"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C14","edge":"E12","A":{"key":"/cells/C14.E12","raw":{"line":719,"bytes":[302747,303711],"five":[964,1,0,0,"09289b957d97"],"payload_bytes":[302760,303710],"payload_five":[950,0,0,0,"de9e9d134aef"]},"sequence_keys":[{"json_pointer":"/cells/C14.E10/output"},{"json_pointer":"/cells/C14.E11/output"}]},"B":{"case":"C14","edge":"E12","attribute":"payload","arrow":["C14_base_low","C14_low_pair"],"raw":{"line":873,"bytes":[428568,429943],"five":[1375,1,0,0,"921193383d4e"],"payload_bytes":[428636,429940],"payload_five":[1304,0,0,0,"a2403f64295f"]},"sequence_keys":[{"arrow":{"case":"C14","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C14","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[218,218],"bytes":[19750,19822],"five":[72,1,0,0,"3ea5d4757608"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C14_base_low","C14_max_low"],"to":"C14_low_pair"},"actual_direction":{"visited_from":["C14_base_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C14_base_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E11"],"first_cause":{"root_cell":"E06","root_check":"H","predicate":"present","actual":null,"offset":96,"path":["E12","E10","E06"],"local_check":"E10"},"output":null,"event_count":0}
```

### C15

```jsonl
{"case":"C15","edge":"E01","A":{"key":"/cells/C15.E01","raw":{"line":720,"bytes":[303711,305020],"five":[1309,1,0,0,"7c184f47fd04"],"payload_bytes":[303724,305019],"payload_five":[1295,0,0,0,"9405242acbad"]},"sequence_keys":[{"json_pointer":"/cases/C15/hdr/value"}]},"B":{"case":"C15","edge":"E01","attribute":"payload","arrow":["C15_in_hdr","C15_header_role"],"raw":{"line":874,"bytes":[429943,431673],"five":[1730,1,0,0,"3750c02686ef"],"payload_bytes":[430012,431670],"payload_five":[1658,0,0,0,"fcea5da8da56"]},"sequence_keys":[{"node":"C15_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[128]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C15_in_hdr"],"to":"C15_header_role"},"actual_direction":{"visited_from":["C15_in_hdr"],"to":"C15_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C15_in_hdr","guard":"present","value":{"type":"u8","value":128,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C15","edge":"E02","A":{"key":"/cells/C15.E02","raw":{"line":721,"bytes":[305020,305964],"five":[944,1,0,0,"6aa7191cca35"],"payload_bytes":[305033,305963],"payload_five":[930,0,0,0,"5b2d6cc7fc7a"]},"sequence_keys":[{"json_pointer":"/cases/C15/ID/value"}]},"B":{"case":"C15","edge":"E02","attribute":"payload","arrow":["C15_in_ID","C15_capability_id"],"raw":{"line":875,"bytes":[431673,432971],"five":[1298,1,0,0,"f69832e377f0"],"payload_bytes":[431743,432968],"payload_five":[1225,0,0,0,"5c947a437ad4"]},"sequence_keys":[{"node":"C15_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C15_in_ID"],"to":"C15_capability_id"},"actual_direction":{"visited_from":["C15_in_ID"],"to":"C15_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C15_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":120,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C15","edge":"E03","A":{"key":"/cells/C15.E03","raw":{"line":722,"bytes":[305964,307361],"five":[1397,1,0,0,"3697b4ae2a57"],"payload_bytes":[305977,307360],"payload_five":[1383,0,0,0,"3b55b45d9bb1"]},"sequence_keys":[{"json_pointer":"/cells/C15.E02/output"},{"json_pointer":"/cases/C15/N/value"}]},"B":{"case":"C15","edge":"E03","attribute":"payload","arrow":["C15_capability_id","C15_entry_count"],"raw":{"line":876,"bytes":[432971,434978],"five":[2007,1,0,0,"72c856b5fcdb"],"payload_bytes":[433047,434975],"payload_five":[1928,0,0,0,"2ad846c56d83"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C15_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[63]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C15_capability_id","C15_in_N"],"to":"C15_entry_count"},"actual_direction":{"visited_from":["C15_capability_id","C15_in_N"],"to":"C15_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C15_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C15_in_N","guard":"present","value":{"type":"u8","value":63,"unit":null},"offset":122,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":63,"unit":"entries"},"event_count":1}
{"case":"C15","edge":"E04","A":{"key":"/cells/C15.E04","raw":{"line":723,"bytes":[307361,309128],"five":[1767,1,0,0,"9d1af1c22a8b"],"payload_bytes":[307374,309127],"payload_five":[1753,0,0,0,"c58010c5bb35"]},"sequence_keys":[{"json_pointer":"/cells/C15.E01/output"},{"json_pointer":"/cells/C15.E02/output"},{"json_pointer":"/cases/C15/F/value"}]},"B":{"case":"C15","edge":"E04","attribute":"payload","arrow":["C15_header_role","C15_bridge_buses"],"raw":{"line":877,"bytes":[434978,437397],"five":[2419,1,0,0,"b57475e7f72c"],"payload_bytes":[435053,437394],"payload_five":[2341,0,0,0,"d2fb7df255a4"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C15","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C15_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C15_header_role","C15_capability_id","C15_in_F"],"to":"C15_bridge_buses"},"actual_direction":{"visited_from":["C15_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C15_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C15","edge":"E05","A":{"key":"/cells/C15.E05","raw":{"line":724,"bytes":[309128,311414],"five":[2286,1,0,0,"d4aa8b2c3e2b"],"payload_bytes":[309141,311413],"payload_five":[2272,0,0,0,"b34c9dc97e6b"]},"sequence_keys":[{"json_pointer":"/cells/C15.E01/output"},{"json_pointer":"/cells/C15.E03/output"},{"json_pointer":"/cases/C15/b/value"}]},"B":{"case":"C15","edge":"E05","attribute":"payload","arrow":["C15_header_role","C15_first_offset"],"raw":{"line":878,"bytes":[437397,440632],"five":[3235,1,0,0,"efe0f44a270c"],"payload_bytes":[437472,440629],"payload_five":[3157,0,0,0,"bd40cb584cb4"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C15","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C15_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[120]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C15_header_role","C15_entry_count","C15_in_b"],"to":"C15_first_offset"},"actual_direction":{"visited_from":["C15_header_role","C15_entry_count","C15_in_b"],"to":"C15_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C15_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C15_entry_count","guard":"positive_count","value":{"type":"u8","value":63,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C15_in_b","guard":"present","value":{"type":"u32","value":120,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":124,"unit":"config_byte_offset"},"event_count":1}
{"case":"C15","edge":"E06","A":{"key":"/cells/C15.E06","raw":{"line":725,"bytes":[311414,312904],"five":[1490,1,0,0,"76a308683a62"],"payload_bytes":[311427,312903],"payload_five":[1476,0,0,0,"3aecd3937912"]},"sequence_keys":[{"json_pointer":"/cells/C15.E05/output"},{"json_pointer":"/cases/C15/H/value"}]},"B":{"case":"C15","edge":"E06","attribute":"payload","arrow":["C15_first_offset","C15_entry_word"],"raw":{"line":879,"bytes":[440632,442817],"five":[2185,1,0,0,"138cc1bd86db"],"payload_bytes":[440706,442814],"payload_five":[2108,0,0,0,"2b9334980e72"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C15_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[196,1,254,64]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C15_first_offset","C15_in_H"],"to":"C15_entry_word"},"actual_direction":{"visited_from":["C15_first_offset","C15_in_H"],"to":"C15_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C15_first_offset","guard":"present","value":{"type":"u32","value":124,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C15_in_H","guard":"present","value":{"type":"u32","value":1090388420,"unit":null},"offset":124,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":1090388420,"unit":null},"event_count":1}
{"case":"C15","edge":"E07","A":{"key":"/cells/C15.E07","raw":{"line":726,"bytes":[312904,314241],"five":[1337,1,0,0,"7b93f2689e6c"],"payload_bytes":[312917,314240],"payload_five":[1323,0,0,0,"35e9f96e6857"]},"sequence_keys":[{"json_pointer":"/cells/C15.E06/output"}]},"B":{"case":"C15","edge":"E07","attribute":"payload","arrow":["C15_entry_word","C15_size_indicator"],"raw":{"line":880,"bytes":[442817,444794],"five":[1977,1,0,0,"a7be28d17037"],"payload_bytes":[442893,444791],"payload_five":[1898,0,0,0,"0463778962b7"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[196,1,254,64]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C15_entry_word"],"to":"C15_size_indicator"},"actual_direction":{"visited_from":["C15_entry_word"],"to":"C15_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C15_entry_word","guard":"present","value":{"type":"u32","value":1090388420,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":4,"unit":null},"BEI":{"type":"u8","value":12,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"VF_BAR","index":3},"unit":null}},"unit":null},"event_count":1}
{"case":"C15","edge":"E08","A":{"key":"/cells/C15.E08","raw":{"line":727,"bytes":[314241,315679],"five":[1438,1,0,0,"e0e3373e2e7c"],"payload_bytes":[314254,315678],"payload_five":[1424,0,0,0,"bb171cc9eb9d"]},"sequence_keys":[{"json_pointer":"/cells/C15.E06/output"}]},"B":{"case":"C15","edge":"E08","attribute":"payload","arrow":["C15_entry_word","C15_properties"],"raw":{"line":881,"bytes":[444794,446876],"five":[2082,1,0,0,"98a40e9196e6"],"payload_bytes":[444866,446873],"payload_five":[2007,0,0,0,"4ee3e7b9a910"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[196,1,254,64]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C15_entry_word"],"to":"C15_properties"},"actual_direction":{"visited_from":["C15_entry_word"],"to":"C15_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C15_entry_word","guard":"present","value":{"type":"u32","value":1090388420,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":1,"unit":null},"PP_class":{"type":"enum","value":"mem_prefetch","unit":null},"SP":{"type":"u8","value":254,"unit":null},"SP_class":{"type":"enum","value":"reserved_io","unit":null}},"unit":null},"event_count":1}
{"case":"C15","edge":"E09","A":{"key":"/cells/C15.E09","raw":{"line":728,"bytes":[315679,316903],"five":[1224,1,0,0,"c418336f8301"],"payload_bytes":[315692,316902],"payload_five":[1210,0,0,0,"1f6ead649658"]},"sequence_keys":[{"json_pointer":"/cells/C15.E06/output"}]},"B":{"case":"C15","edge":"E09","attribute":"payload","arrow":["C15_entry_word","C15_entry_flags"],"raw":{"line":882,"bytes":[446876,448692],"five":[1816,1,0,0,"3eef31442712"],"payload_bytes":[446949,448689],"payload_five":[1740,0,0,0,"34eb9b4d18d7"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[196,1,254,64]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C15_entry_word"],"to":"C15_entry_flags"},"actual_direction":{"visited_from":["C15_entry_word"],"to":"C15_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C15_entry_word","guard":"present","value":{"type":"u32","value":1090388420,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":true,"unit":null},"enable":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C15","edge":"E10","A":{"key":"/cells/C15.E10","raw":{"line":729,"bytes":[316903,318165],"five":[1262,1,0,0,"d7225772e044"],"payload_bytes":[316916,318164],"payload_five":[1248,0,0,0,"c0454d49098b"]},"sequence_keys":[{"json_pointer":"/cells/C15.E06/output"},{"json_pointer":"/cases/C15/L/value"}]},"B":{"case":"C15","edge":"E10","attribute":"payload","arrow":["C15_entry_word","C15_base_low"],"raw":{"line":883,"bytes":[448692,450669],"five":[1977,1,0,0,"a014bb4c8763"],"payload_bytes":[448762,450666],"payload_five":[1904,0,0,0,"36e1d9f5ed79"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C15_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[196,1,254,64]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C15_entry_word","C15_in_L"],"to":"C15_base_low"},"actual_direction":{"visited_from":["C15_entry_word","C15_in_L"],"to":null},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C15_entry_word","guard":"present","value":{"type":"u32","value":1090388420,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C15_in_L","guard":"present","value":null,"offset":128,"result":"missing"}],"acquired":["E06"],"unvisited":[],"first_cause":{"root_cell":"E10","root_check":"L","predicate":"present","actual":null,"offset":128,"path":["E10"],"local_check":"L"},"output":null,"event_count":0}
{"case":"C15","edge":"E11","A":{"key":"/cells/C15.E11","raw":{"line":730,"bytes":[318165,319775],"five":[1610,1,0,0,"43f037cefa5f"],"payload_bytes":[318178,319774],"payload_five":[1596,0,0,0,"6aa5e3c3714f"]},"sequence_keys":[{"json_pointer":"/cells/C15.E06/output"},{"json_pointer":"/cases/C15/O/value"}]},"B":{"case":"C15","edge":"E11","attribute":"payload","arrow":["C15_entry_word","C15_max_low"],"raw":{"line":884,"bytes":[450669,453126],"five":[2457,1,0,0,"42b1c0992ea1"],"payload_bytes":[450738,453123],"payload_five":[2385,0,0,0,"1727ba08b0ec"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C15_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[196,1,254,64],"O":[192,3,0,0]}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C15_entry_word","C15_in_O"],"to":"C15_max_low"},"actual_direction":{"visited_from":["C15_entry_word","C15_in_O"],"to":"C15_max_low"},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C15_entry_word","guard":"present","value":{"type":"u32","value":1090388420,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C15_in_O","guard":"present","value":{"type":"u32","value":960,"unit":null},"offset":132,"result":"present"}],"acquired":["E06","O"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":960,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C15","edge":"E12","A":{"key":"/cells/C15.E12","raw":{"line":731,"bytes":[319775,320734],"five":[959,1,0,0,"bd4455510e67"],"payload_bytes":[319788,320733],"payload_five":[945,0,0,0,"19ac0b341355"]},"sequence_keys":[{"json_pointer":"/cells/C15.E10/output"},{"json_pointer":"/cells/C15.E11/output"}]},"B":{"case":"C15","edge":"E12","attribute":"payload","arrow":["C15_base_low","C15_low_pair"],"raw":{"line":885,"bytes":[453126,454494],"five":[1368,1,0,0,"49aa410a9fad"],"payload_bytes":[453194,454491],"payload_five":[1297,0,0,0,"8db5f460739e"]},"sequence_keys":[{"arrow":{"case":"C15","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C15","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[219,219],"bytes":[19822,19889],"five":[67,1,0,0,"5f07b56155a2"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C15_base_low","C15_max_low"],"to":"C15_low_pair"},"actual_direction":{"visited_from":["C15_base_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C15_base_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E11"],"first_cause":{"root_cell":"E10","root_check":"L","predicate":"present","actual":null,"offset":128,"path":["E12","E10"],"local_check":"E10"},"output":null,"event_count":0}
```

### C16

```jsonl
{"case":"C16","edge":"E01","A":{"key":"/cells/C16.E01","raw":{"line":732,"bytes":[320734,322041],"five":[1307,1,0,0,"4e4c71621160"],"payload_bytes":[320747,322040],"payload_five":[1293,0,0,0,"35eef505b68b"]},"sequence_keys":[{"json_pointer":"/cases/C16/hdr/value"}]},"B":{"case":"C16","edge":"E01","attribute":"payload","arrow":["C16_in_hdr","C16_header_role"],"raw":{"line":886,"bytes":[454494,456220],"five":[1726,1,0,0,"22d66b2852bb"],"payload_bytes":[454563,456217],"payload_five":[1654,0,0,0,"39f36067eef3"]},"sequence_keys":[{"node":"C16_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[1]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C16_in_hdr"],"to":"C16_header_role"},"actual_direction":{"visited_from":["C16_in_hdr"],"to":"C16_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C16_in_hdr","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C16","edge":"E02","A":{"key":"/cells/C16.E02","raw":{"line":733,"bytes":[322041,322985],"five":[944,1,0,0,"7831fab91792"],"payload_bytes":[322054,322984],"payload_five":[930,0,0,0,"abe403f32b53"]},"sequence_keys":[{"json_pointer":"/cases/C16/ID/value"}]},"B":{"case":"C16","edge":"E02","attribute":"payload","arrow":["C16_in_ID","C16_capability_id"],"raw":{"line":887,"bytes":[456220,457518],"five":[1298,1,0,0,"47d773bdbbd2"],"payload_bytes":[456290,457515],"payload_five":[1225,0,0,0,"b7465713295d"]},"sequence_keys":[{"node":"C16_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C16_in_ID"],"to":"C16_capability_id"},"actual_direction":{"visited_from":["C16_in_ID"],"to":"C16_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C16_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":176,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C16","edge":"E03","A":{"key":"/cells/C16.E03","raw":{"line":734,"bytes":[322985,324382],"five":[1397,1,0,0,"25fe673014a3"],"payload_bytes":[322998,324381],"payload_five":[1383,0,0,0,"98ff8b8aa190"]},"sequence_keys":[{"json_pointer":"/cells/C16.E02/output"},{"json_pointer":"/cases/C16/N/value"}]},"B":{"case":"C16","edge":"E03","attribute":"payload","arrow":["C16_capability_id","C16_entry_count"],"raw":{"line":888,"bytes":[457518,459526],"five":[2008,1,0,0,"6584fcdda4ce"],"payload_bytes":[457594,459523],"payload_five":[1929,0,0,0,"05aede84357e"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C16_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[193]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C16_capability_id","C16_in_N"],"to":"C16_entry_count"},"actual_direction":{"visited_from":["C16_capability_id","C16_in_N"],"to":"C16_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C16_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C16_in_N","guard":"present","value":{"type":"u8","value":193,"unit":null},"offset":178,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C16","edge":"E04","A":{"key":"/cells/C16.E04","raw":{"line":735,"bytes":[324382,326926],"five":[2544,1,0,0,"4c97ee6e3dd1"],"payload_bytes":[324395,326925],"payload_five":[2530,0,0,0,"561fc5900113"]},"sequence_keys":[{"json_pointer":"/cells/C16.E01/output"},{"json_pointer":"/cells/C16.E02/output"},{"json_pointer":"/cases/C16/F/value"}]},"B":{"case":"C16","edge":"E04","attribute":"payload","arrow":["C16_header_role","C16_bridge_buses"],"raw":{"line":889,"bytes":[459526,463079],"five":[3553,1,0,0,"c53bd4608ea4"],"payload_bytes":[459601,463076],"payload_five":[3475,0,0,0,"86dd27b689b6"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C16","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C16_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[16,81,32,16]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C16_header_role","C16_capability_id","C16_in_F"],"to":"C16_bridge_buses"},"actual_direction":{"visited_from":["C16_header_role","C16_capability_id","C16_in_F"],"to":"C16_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C16_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C16_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C16_in_F","guard":"present","value":{"type":"u32","value":270553360,"unit":null},"offset":180,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270553360,"unit":null},"secondary":{"type":"u8","value":16,"unit":"bus_number"},"subordinate":{"type":"u8","value":81,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C16","edge":"E05","A":{"key":"/cells/C16.E05","raw":{"line":736,"bytes":[326926,329212],"five":[2286,1,0,0,"5fe5a1deaeb9"],"payload_bytes":[326939,329211],"payload_five":[2272,0,0,0,"c82b030de670"]},"sequence_keys":[{"json_pointer":"/cells/C16.E01/output"},{"json_pointer":"/cells/C16.E03/output"},{"json_pointer":"/cases/C16/b/value"}]},"B":{"case":"C16","edge":"E05","attribute":"payload","arrow":["C16_header_role","C16_first_offset"],"raw":{"line":890,"bytes":[463079,466314],"five":[3235,1,0,0,"66e33d943c1f"],"payload_bytes":[463154,466311],"payload_five":[3157,0,0,0,"3199b98fe84b"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C16","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C16_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"b":[176]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C16_header_role","C16_entry_count","C16_in_b"],"to":"C16_first_offset"},"actual_direction":{"visited_from":["C16_header_role","C16_entry_count","C16_in_b"],"to":"C16_first_offset"},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C16_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C16_entry_count","guard":"positive_count","value":{"type":"u8","value":1,"unit":"entries"},"offset":null,"result":"present"},{"check":"b","endpoint":"C16_in_b","guard":"present","value":{"type":"u32","value":176,"unit":"config_byte_offset"},"offset":null,"result":"present"}],"acquired":["E01","E03","b"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":184,"unit":"config_byte_offset"},"event_count":1}
{"case":"C16","edge":"E06","A":{"key":"/cells/C16.E06","raw":{"line":737,"bytes":[329212,330702],"five":[1490,1,0,0,"b7db68d43ea6"],"payload_bytes":[329225,330701],"payload_five":[1476,0,0,0,"e64c1240f3b0"]},"sequence_keys":[{"json_pointer":"/cells/C16.E05/output"},{"json_pointer":"/cases/C16/H/value"}]},"B":{"case":"C16","edge":"E06","attribute":"payload","arrow":["C16_first_offset","C16_entry_word"],"raw":{"line":891,"bytes":[466314,468501],"five":[2187,1,0,0,"5a69c49f1330"],"payload_bytes":[466388,468498],"payload_five":[2110,0,0,0,"b9cbe03ce8d2"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C16_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"H":[223,2,253,128]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C16_first_offset","C16_in_H"],"to":"C16_entry_word"},"actual_direction":{"visited_from":["C16_first_offset","C16_in_H"],"to":"C16_entry_word"},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C16_first_offset","guard":"present","value":{"type":"u32","value":184,"unit":"config_byte_offset"},"offset":null,"result":"present"},{"check":"H","endpoint":"C16_in_H","guard":"present","value":{"type":"u32","value":2164064991,"unit":null},"offset":184,"result":"present"}],"acquired":["E05","H"],"unvisited":[],"first_cause":null,"output":{"type":"u32","value":2164064991,"unit":null},"event_count":1}
{"case":"C16","edge":"E07","A":{"key":"/cells/C16.E07","raw":{"line":738,"bytes":[330702,332039],"five":[1337,1,0,0,"8c6eedeae233"],"payload_bytes":[330715,332038],"payload_five":[1323,0,0,0,"a14fb38fbce6"]},"sequence_keys":[{"json_pointer":"/cells/C16.E06/output"}]},"B":{"case":"C16","edge":"E07","attribute":"payload","arrow":["C16_entry_word","C16_size_indicator"],"raw":{"line":892,"bytes":[468501,470479],"five":[1978,1,0,0,"720d939243e3"],"payload_bytes":[468577,470476],"payload_five":[1899,0,0,0,"af20d98cd419"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[223,2,253,128]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C16_entry_word"],"to":"C16_size_indicator"},"actual_direction":{"visited_from":["C16_entry_word"],"to":"C16_size_indicator"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C16_entry_word","guard":"present","value":{"type":"u32","value":2164064991,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"ES":{"type":"u8","value":7,"unit":null},"BEI":{"type":"u8","value":13,"unit":null},"BEI_class":{"type":"tag","value":{"kind":"VF_BAR","index":4},"unit":null}},"unit":null},"event_count":1}
{"case":"C16","edge":"E08","A":{"key":"/cells/C16.E08","raw":{"line":739,"bytes":[332039,333465],"five":[1426,1,0,0,"e286d4ca0d34"],"payload_bytes":[332052,333464],"payload_five":[1412,0,0,0,"1c7e2dd36fe8"]},"sequence_keys":[{"json_pointer":"/cells/C16.E06/output"}]},"B":{"case":"C16","edge":"E08","attribute":"payload","arrow":["C16_entry_word","C16_properties"],"raw":{"line":893,"bytes":[470479,472550],"five":[2071,1,0,0,"fff2d7ae67d8"],"payload_bytes":[470551,472547],"payload_five":[1996,0,0,0,"880e3a56e19a"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[223,2,253,128]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C16_entry_word"],"to":"C16_properties"},"actual_direction":{"visited_from":["C16_entry_word"],"to":"C16_properties"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C16_entry_word","guard":"present","value":{"type":"u32","value":2164064991,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"PP":{"type":"u8","value":2,"unit":null},"PP_class":{"type":"enum","value":"io","unit":null},"SP":{"type":"u8","value":253,"unit":null},"SP_class":{"type":"enum","value":"reserved_memory","unit":null}},"unit":null},"event_count":1}
{"case":"C16","edge":"E09","A":{"key":"/cells/C16.E09","raw":{"line":740,"bytes":[333465,334689],"five":[1224,1,0,0,"6c37f3f18c90"],"payload_bytes":[333478,334688],"payload_five":[1210,0,0,0,"004ede2839fe"]},"sequence_keys":[{"json_pointer":"/cells/C16.E06/output"}]},"B":{"case":"C16","edge":"E09","attribute":"payload","arrow":["C16_entry_word","C16_entry_flags"],"raw":{"line":894,"bytes":[472550,474367],"five":[1817,1,0,0,"8520783111fa"],"payload_bytes":[472623,474364],"payload_five":[1741,0,0,0,"268d09abc5c2"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{"E06":[223,2,253,128]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C16_entry_word"],"to":"C16_entry_flags"},"actual_direction":{"visited_from":["C16_entry_word"],"to":"C16_entry_flags"},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C16_entry_word","guard":"present","value":{"type":"u32","value":2164064991,"unit":null},"offset":null,"result":"present"}],"acquired":["E06"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"writable":{"type":"bool","value":false,"unit":null},"enable":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C16","edge":"E10","A":{"key":"/cells/C16.E10","raw":{"line":741,"bytes":[334689,336318],"five":[1629,1,0,0,"a143623b001d"],"payload_bytes":[334702,336317],"payload_five":[1615,0,0,0,"1e438c573dfd"]},"sequence_keys":[{"json_pointer":"/cells/C16.E06/output"},{"json_pointer":"/cases/C16/L/value"}]},"B":{"case":"C16","edge":"E10","attribute":"payload","arrow":["C16_entry_word","C16_base_low"],"raw":{"line":895,"bytes":[474367,476845],"five":[2478,1,0,0,"1aca45d903b8"],"payload_bytes":[474437,476842],"payload_five":[2405,0,0,0,"8b355e97f2da"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C16_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[223,2,253,128],"L":[0,0,16,0]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C16_entry_word","C16_in_L"],"to":"C16_base_low"},"actual_direction":{"visited_from":["C16_entry_word","C16_in_L"],"to":"C16_base_low"},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C16_entry_word","guard":"present","value":{"type":"u32","value":2164064991,"unit":null},"offset":null,"result":"present"},{"check":"L","endpoint":"C16_in_L","guard":"present","value":{"type":"u32","value":1048576,"unit":null},"offset":188,"result":"present"}],"acquired":["E06","L"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"low":{"type":"u32","value":1048576,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C16","edge":"E11","A":{"key":"/cells/C16.E11","raw":{"line":742,"bytes":[336318,337579],"five":[1261,1,0,0,"f85193442a4f"],"payload_bytes":[336331,337578],"payload_five":[1247,0,0,0,"b9e2544c7b70"]},"sequence_keys":[{"json_pointer":"/cells/C16.E06/output"},{"json_pointer":"/cases/C16/O/value"}]},"B":{"case":"C16","edge":"E11","attribute":"payload","arrow":["C16_entry_word","C16_max_low"],"raw":{"line":896,"bytes":[476845,478820],"five":[1975,1,0,0,"4b5e833428a5"],"payload_bytes":[476914,478817],"payload_five":[1903,0,0,0,"2a7429dc1c2e"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C16_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"E06":[223,2,253,128]}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C16_entry_word","C16_in_O"],"to":"C16_max_low"},"actual_direction":{"visited_from":["C16_entry_word","C16_in_O"],"to":null},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C16_entry_word","guard":"present","value":{"type":"u32","value":2164064991,"unit":null},"offset":null,"result":"present"},{"check":"O","endpoint":"C16_in_O","guard":"present","value":null,"offset":192,"result":"missing"}],"acquired":["E06"],"unvisited":[],"first_cause":{"root_cell":"E11","root_check":"O","predicate":"present","actual":null,"offset":192,"path":["E11"],"local_check":"O"},"output":null,"event_count":0}
{"case":"C16","edge":"E12","A":{"key":"/cells/C16.E12","raw":{"line":743,"bytes":[337579,339038],"five":[1459,1,0,0,"49ed94b25410"],"payload_bytes":[337592,339037],"payload_five":[1445,0,0,0,"941e34a74188"]},"sequence_keys":[{"json_pointer":"/cells/C16.E10/output"},{"json_pointer":"/cells/C16.E11/output"}]},"B":{"case":"C16","edge":"E12","attribute":"payload","arrow":["C16_base_low","C16_low_pair"],"raw":{"line":897,"bytes":[478820,480898],"five":[2078,1,0,0,"0b8efbe1c902"],"payload_bytes":[478888,480895],"payload_five":[2007,0,0,0,"766856471f6c"]},"sequence_keys":[{"arrow":{"case":"C16","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C16","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[220,220],"bytes":[19889,19963],"five":[74,1,0,0,"d613a0755eaa"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C16_base_low","C16_max_low"],"to":"C16_low_pair"},"actual_direction":{"visited_from":["C16_base_low","C16_max_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C16_base_low","guard":"present","value":{"type":"tuple","value":{"low":{"type":"u32","value":1048576,"unit":null},"is64":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E11","endpoint":"C16_max_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":["E10"],"unvisited":[],"first_cause":{"root_cell":"E11","root_check":"O","predicate":"present","actual":null,"offset":192,"path":["E12","E11"],"local_check":"E11"},"output":null,"event_count":0}
```

### C17

```jsonl
{"case":"C17","edge":"E01","A":{"key":"/cells/C17.E01","raw":{"line":744,"bytes":[339038,340347],"five":[1309,1,0,0,"36099153aeee"],"payload_bytes":[339051,340346],"payload_five":[1295,0,0,0,"731a06f72c5d"]},"sequence_keys":[{"json_pointer":"/cases/C17/hdr/value"}]},"B":{"case":"C17","edge":"E01","attribute":"payload","arrow":["C17_in_hdr","C17_header_role"],"raw":{"line":898,"bytes":[480898,482628],"five":[1730,1,0,0,"d3b3adff0218"],"payload_bytes":[480967,482625],"payload_five":[1658,0,0,0,"82a224b071ee"]},"sequence_keys":[{"node":"C17_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[129]}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C17_in_hdr"],"to":"C17_header_role"},"actual_direction":{"visited_from":["C17_in_hdr"],"to":"C17_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C17_in_hdr","guard":"present","value":{"type":"u8","value":129,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C17","edge":"E02","A":{"key":"/cells/C17.E02","raw":{"line":745,"bytes":[340347,341290],"five":[943,1,0,0,"4fdd0f9df6a3"],"payload_bytes":[340360,341289],"payload_five":[929,0,0,0,"6a0825aae738"]},"sequence_keys":[{"json_pointer":"/cases/C17/ID/value"}]},"B":{"case":"C17","edge":"E02","attribute":"payload","arrow":["C17_in_ID","C17_capability_id"],"raw":{"line":899,"bytes":[482628,483925],"five":[1297,1,0,0,"d092d592696c"],"payload_bytes":[482698,483922],"payload_five":[1224,0,0,0,"58a7578f08e9"]},"sequence_keys":[{"node":"C17_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C17_in_ID"],"to":"C17_capability_id"},"actual_direction":{"visited_from":["C17_in_ID"],"to":"C17_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C17_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":64,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C17","edge":"E03","A":{"key":"/cells/C17.E03","raw":{"line":746,"bytes":[341290,342686],"five":[1396,1,0,0,"bc22649e5618"],"payload_bytes":[341303,342685],"payload_five":[1382,0,0,0,"9474ed0b5e34"]},"sequence_keys":[{"json_pointer":"/cells/C17.E02/output"},{"json_pointer":"/cases/C17/N/value"}]},"B":{"case":"C17","edge":"E03","attribute":"payload","arrow":["C17_capability_id","C17_entry_count"],"raw":{"line":900,"bytes":[483925,485932],"five":[2007,1,0,0,"aaf41c578c1b"],"payload_bytes":[484001,485929],"payload_five":[1928,0,0,0,"434e313f26fc"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C17_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[192]}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C17_capability_id","C17_in_N"],"to":"C17_entry_count"},"actual_direction":{"visited_from":["C17_capability_id","C17_in_N"],"to":"C17_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C17_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C17_in_N","guard":"present","value":{"type":"u8","value":192,"unit":null},"offset":66,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":0,"unit":"entries"},"event_count":1}
{"case":"C17","edge":"E04","A":{"key":"/cells/C17.E04","raw":{"line":747,"bytes":[342686,345227],"five":[2541,1,0,0,"c7b6eb705059"],"payload_bytes":[342699,345226],"payload_five":[2527,0,0,0,"ad6aac480b3a"]},"sequence_keys":[{"json_pointer":"/cells/C17.E01/output"},{"json_pointer":"/cells/C17.E02/output"},{"json_pointer":"/cases/C17/F/value"}]},"B":{"case":"C17","edge":"E04","attribute":"payload","arrow":["C17_header_role","C17_bridge_buses"],"raw":{"line":901,"bytes":[485932,489482],"five":[3550,1,0,0,"98cceaea871c"],"payload_bytes":[486007,489479],"payload_five":[3472,0,0,0,"86e7e86c128e"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C17","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C17_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[17,82,32,16]}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C17_header_role","C17_capability_id","C17_in_F"],"to":"C17_bridge_buses"},"actual_direction":{"visited_from":["C17_header_role","C17_capability_id","C17_in_F"],"to":"C17_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C17_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C17_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C17_in_F","guard":"present","value":{"type":"u32","value":270553617,"unit":null},"offset":68,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270553617,"unit":null},"secondary":{"type":"u8","value":17,"unit":"bus_number"},"subordinate":{"type":"u8","value":82,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C17","edge":"E05","A":{"key":"/cells/C17.E05","raw":{"line":748,"bytes":[345227,347176],"five":[1949,1,0,0,"084f560c4a4d"],"payload_bytes":[345240,347175],"payload_five":[1935,0,0,0,"9ecff247cdfe"]},"sequence_keys":[{"json_pointer":"/cells/C17.E01/output"},{"json_pointer":"/cells/C17.E03/output"},{"json_pointer":"/cases/C17/b/value"}]},"B":{"case":"C17","edge":"E05","attribute":"payload","arrow":["C17_header_role","C17_first_offset"],"raw":{"line":902,"bytes":[489482,492231],"five":[2749,1,0,0,"c34d38bf9269"],"payload_bytes":[489557,492228],"payload_five":[2671,0,0,0,"bd3c62a437ec"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C17","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C17_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C17_header_role","C17_entry_count","C17_in_b"],"to":"C17_first_offset"},"actual_direction":{"visited_from":["C17_header_role","C17_entry_count"],"to":null},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C17_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C17_entry_count","guard":"positive_count","value":{"type":"u8","value":0,"unit":"entries"},"offset":null,"result":"guard_false"}],"acquired":["E01","E03"],"unvisited":["b"],"first_cause":{"root_cell":"E05","root_check":"E03","predicate":"positive_count","actual":{"type":"u8","value":0,"unit":"entries"},"offset":null,"path":["E05"],"local_check":"E03"},"output":null,"event_count":0}
{"case":"C17","edge":"E06","A":{"key":"/cells/C17.E06","raw":{"line":749,"bytes":[347176,348200],"five":[1024,1,0,0,"971a3e7c0514"],"payload_bytes":[347189,348199],"payload_five":[1010,0,0,0,"1d124251a9a5"]},"sequence_keys":[{"json_pointer":"/cells/C17.E05/output"},{"json_pointer":"/cases/C17/H/value"}]},"B":{"case":"C17","edge":"E06","attribute":"payload","arrow":["C17_first_offset","C17_entry_word"],"raw":{"line":903,"bytes":[492231,493702],"five":[1471,1,0,0,"f1ef02ff61e1"],"payload_bytes":[492305,493699],"payload_five":[1394,0,0,0,"425147fc6a2f"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C17_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C17_first_offset","C17_in_H"],"to":"C17_entry_word"},"actual_direction":{"visited_from":["C17_first_offset"],"to":null},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C17_first_offset","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["H"],"first_cause":{"root_cell":"E05","root_check":"E03","predicate":"positive_count","actual":{"type":"u8","value":0,"unit":"entries"},"offset":null,"path":["E06","E05"],"local_check":"E05"},"output":null,"event_count":0}
{"case":"C17","edge":"E07","A":{"key":"/cells/C17.E07","raw":{"line":750,"bytes":[348200,349086],"five":[886,1,0,0,"d1bb0457abe0"],"payload_bytes":[348213,349085],"payload_five":[872,0,0,0,"c176507d4eac"]},"sequence_keys":[{"json_pointer":"/cells/C17.E06/output"}]},"B":{"case":"C17","edge":"E07","attribute":"payload","arrow":["C17_entry_word","C17_size_indicator"],"raw":{"line":904,"bytes":[493702,494917],"five":[1215,1,0,0,"97b00cea511d"],"payload_bytes":[493778,494914],"payload_five":[1136,0,0,0,"5100dd283f16"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C17_entry_word"],"to":"C17_size_indicator"},"actual_direction":{"visited_from":["C17_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C17_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E05","root_check":"E03","predicate":"positive_count","actual":{"type":"u8","value":0,"unit":"entries"},"offset":null,"path":["E07","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C17","edge":"E08","A":{"key":"/cells/C17.E08","raw":{"line":751,"bytes":[349086,349985],"five":[899,1,0,0,"ded78acbe7fa"],"payload_bytes":[349099,349984],"payload_five":[885,0,0,0,"61eb3d3e56a8"]},"sequence_keys":[{"json_pointer":"/cells/C17.E06/output"}]},"B":{"case":"C17","edge":"E08","attribute":"payload","arrow":["C17_entry_word","C17_properties"],"raw":{"line":905,"bytes":[494917,496133],"five":[1216,1,0,0,"a2d6e0d17593"],"payload_bytes":[494989,496130],"payload_five":[1141,0,0,0,"3d5872315266"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C17_entry_word"],"to":"C17_properties"},"actual_direction":{"visited_from":["C17_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C17_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E05","root_check":"E03","predicate":"positive_count","actual":{"type":"u8","value":0,"unit":"entries"},"offset":null,"path":["E08","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C17","edge":"E09","A":{"key":"/cells/C17.E09","raw":{"line":752,"bytes":[349985,350876],"five":[891,1,0,0,"4cff52e4ab7b"],"payload_bytes":[349998,350875],"payload_five":[877,0,0,0,"7e8915991f59"]},"sequence_keys":[{"json_pointer":"/cells/C17.E06/output"}]},"B":{"case":"C17","edge":"E09","attribute":"payload","arrow":["C17_entry_word","C17_entry_flags"],"raw":{"line":906,"bytes":[496133,497337],"five":[1204,1,0,0,"e778e75aad4a"],"payload_bytes":[496206,497334],"payload_five":[1128,0,0,0,"bf9de5441931"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C17_entry_word"],"to":"C17_entry_flags"},"actual_direction":{"visited_from":["C17_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C17_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E05","root_check":"E03","predicate":"positive_count","actual":{"type":"u8","value":0,"unit":"entries"},"offset":null,"path":["E09","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C17","edge":"E10","A":{"key":"/cells/C17.E10","raw":{"line":753,"bytes":[350876,351891],"five":[1015,1,0,0,"e0edf817e475"],"payload_bytes":[350889,351890],"payload_five":[1001,0,0,0,"4ae38ef4e767"]},"sequence_keys":[{"json_pointer":"/cells/C17.E06/output"},{"json_pointer":"/cases/C17/L/value"}]},"B":{"case":"C17","edge":"E10","attribute":"payload","arrow":["C17_entry_word","C17_base_low"],"raw":{"line":907,"bytes":[497337,498769],"five":[1432,1,0,0,"a08a4e1e179e"],"payload_bytes":[497407,498766],"payload_five":[1359,0,0,0,"c5b886e5c0ea"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C17_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C17_entry_word","C17_in_L"],"to":"C17_base_low"},"actual_direction":{"visited_from":["C17_entry_word"],"to":null},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C17_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["L"],"first_cause":{"root_cell":"E05","root_check":"E03","predicate":"positive_count","actual":{"type":"u8","value":0,"unit":"entries"},"offset":null,"path":["E10","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C17","edge":"E11","A":{"key":"/cells/C17.E11","raw":{"line":754,"bytes":[351891,352905],"five":[1014,1,0,0,"3a9e87b3208f"],"payload_bytes":[351904,352904],"payload_five":[1000,0,0,0,"e073b7cac31e"]},"sequence_keys":[{"json_pointer":"/cells/C17.E06/output"},{"json_pointer":"/cases/C17/O/value"}]},"B":{"case":"C17","edge":"E11","attribute":"payload","arrow":["C17_entry_word","C17_max_low"],"raw":{"line":908,"bytes":[498769,500198],"five":[1429,1,0,0,"8926f1645a2e"],"payload_bytes":[498838,500195],"payload_five":[1357,0,0,0,"caae3f107d4e"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C17_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C17_entry_word","C17_in_O"],"to":"C17_max_low"},"actual_direction":{"visited_from":["C17_entry_word"],"to":null},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C17_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["O"],"first_cause":{"root_cell":"E05","root_check":"E03","predicate":"positive_count","actual":{"type":"u8","value":0,"unit":"entries"},"offset":null,"path":["E11","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C17","edge":"E12","A":{"key":"/cells/C17.E12","raw":{"line":755,"bytes":[352905,353922],"five":[1017,1,0,0,"4d7223864a0d"],"payload_bytes":[352918,353921],"payload_five":[1003,0,0,0,"844ae2ce5778"]},"sequence_keys":[{"json_pointer":"/cells/C17.E10/output"},{"json_pointer":"/cells/C17.E11/output"}]},"B":{"case":"C17","edge":"E12","attribute":"payload","arrow":["C17_base_low","C17_low_pair"],"raw":{"line":909,"bytes":[500198,501638],"five":[1440,1,0,0,"cfe8fcb76735"],"payload_bytes":[500266,501635],"payload_five":[1369,0,0,0,"dd0774c60c34"]},"sequence_keys":[{"arrow":{"case":"C17","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C17","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[221,221],"bytes":[19963,20040],"five":[77,1,0,0,"9ac05dddefff"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C17_base_low","C17_max_low"],"to":"C17_low_pair"},"actual_direction":{"visited_from":["C17_base_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C17_base_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E11"],"first_cause":{"root_cell":"E05","root_check":"E03","predicate":"positive_count","actual":{"type":"u8","value":0,"unit":"entries"},"offset":null,"path":["E12","E10","E06","E05"],"local_check":"E10"},"output":null,"event_count":0}
```

### C18

```jsonl
{"case":"C18","edge":"E01","A":{"key":"/cells/C18.E01","raw":{"line":756,"bytes":[353922,355231],"five":[1309,1,0,0,"6d131c490a5b"],"payload_bytes":[353935,355230],"payload_five":[1295,0,0,0,"6e4c105a2a7c"]},"sequence_keys":[{"json_pointer":"/cases/C18/hdr/value"}]},"B":{"case":"C18","edge":"E01","attribute":"payload","arrow":["C18_in_hdr","C18_header_role"],"raw":{"line":910,"bytes":[501638,503368],"five":[1730,1,0,0,"abd6f00eb1a1"],"payload_bytes":[501707,503365],"payload_five":[1658,0,0,0,"6392d29ed172"]},"sequence_keys":[{"node":"C18_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[129]}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C18_in_hdr"],"to":"C18_header_role"},"actual_direction":{"visited_from":["C18_in_hdr"],"to":"C18_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C18_in_hdr","guard":"present","value":{"type":"u8","value":129,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"event_count":1}
{"case":"C18","edge":"E02","A":{"key":"/cells/C18.E02","raw":{"line":757,"bytes":[355231,356174],"five":[943,1,0,0,"03ec82bdea0d"],"payload_bytes":[355244,356173],"payload_five":[929,0,0,0,"86862ffd8d2a"]},"sequence_keys":[{"json_pointer":"/cases/C18/ID/value"}]},"B":{"case":"C18","edge":"E02","attribute":"payload","arrow":["C18_in_ID","C18_capability_id"],"raw":{"line":911,"bytes":[503368,504665],"five":[1297,1,0,0,"bf1543d46ef8"],"payload_bytes":[503438,504662],"payload_five":[1224,0,0,0,"513748ea98bb"]},"sequence_keys":[{"node":"C18_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[16]}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C18_in_ID"],"to":"C18_capability_id"},"actual_direction":{"visited_from":["C18_in_ID"],"to":"C18_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C18_in_ID","guard":"present","value":{"type":"u8","value":16,"unit":null},"offset":88,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":16,"unit":null},"event_count":1}
{"case":"C18","edge":"E03","A":{"key":"/cells/C18.E03","raw":{"line":758,"bytes":[356174,357288],"five":[1114,1,0,0,"c9b8a6b82bfd"],"payload_bytes":[356187,357287],"payload_five":[1100,0,0,0,"c432fa3ed982"]},"sequence_keys":[{"json_pointer":"/cells/C18.E02/output"},{"json_pointer":"/cases/C18/N/value"}]},"B":{"case":"C18","edge":"E03","attribute":"payload","arrow":["C18_capability_id","C18_entry_count"],"raw":{"line":912,"bytes":[504665,506243],"five":[1578,1,0,0,"3354efef1fc0"],"payload_bytes":[504741,506240],"payload_five":[1499,0,0,0,"99415723c9e9"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C18_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C18_capability_id","C18_in_N"],"to":"C18_entry_count"},"actual_direction":{"visited_from":["C18_capability_id"],"to":null},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C18_capability_id","guard":"ea_id","value":{"type":"u8","value":16,"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E02"],"unvisited":["N"],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E03"],"local_check":"E02"},"output":null,"event_count":0}
{"case":"C18","edge":"E04","A":{"key":"/cells/C18.E04","raw":{"line":759,"bytes":[357288,359201],"five":[1913,1,0,0,"7faa16ad5cfc"],"payload_bytes":[357301,359200],"payload_five":[1899,0,0,0,"24237da32eba"]},"sequence_keys":[{"json_pointer":"/cells/C18.E01/output"},{"json_pointer":"/cells/C18.E02/output"},{"json_pointer":"/cases/C18/F/value"}]},"B":{"case":"C18","edge":"E04","attribute":"payload","arrow":["C18_header_role","C18_bridge_buses"],"raw":{"line":913,"bytes":[506243,508946],"five":[2703,1,0,0,"dabb42f63c11"],"payload_bytes":[506318,508943],"payload_five":[2625,0,0,0,"c024f2cbe5a4"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C18","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C18_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C18_header_role","C18_capability_id","C18_in_F"],"to":"C18_bridge_buses"},"actual_direction":{"visited_from":["C18_header_role","C18_capability_id"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C18_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C18_capability_id","guard":"ea_id","value":{"type":"u8","value":16,"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01","E02"],"unvisited":["F"],"first_cause":{"root_cell":"E04","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E04"],"local_check":"E02"},"output":null,"event_count":0}
{"case":"C18","edge":"E05","A":{"key":"/cells/C18.E05","raw":{"line":760,"bytes":[359201,360991],"five":[1790,1,0,0,"10d7f5a69d6a"],"payload_bytes":[359214,360990],"payload_five":[1776,0,0,0,"76302ab174be"]},"sequence_keys":[{"json_pointer":"/cells/C18.E01/output"},{"json_pointer":"/cells/C18.E03/output"},{"json_pointer":"/cases/C18/b/value"}]},"B":{"case":"C18","edge":"E05","attribute":"payload","arrow":["C18_header_role","C18_first_offset"],"raw":{"line":914,"bytes":[508946,511446],"five":[2500,1,0,0,"2e45c680ae06"],"payload_bytes":[509021,511443],"payload_five":[2422,0,0,0,"f1fd9b8ccb4e"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C18","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C18_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C18_header_role","C18_entry_count","C18_in_b"],"to":"C18_first_offset"},"actual_direction":{"visited_from":["C18_header_role","C18_entry_count"],"to":null},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C18_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":true,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C18_entry_count","guard":"positive_count","value":null,"offset":null,"result":"missing"}],"acquired":["E01"],"unvisited":["b"],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E05","E03"],"local_check":"E03"},"output":null,"event_count":0}
{"case":"C18","edge":"E06","A":{"key":"/cells/C18.E06","raw":{"line":761,"bytes":[360991,362008],"five":[1017,1,0,0,"1e8d4c997a9b"],"payload_bytes":[361004,362007],"payload_five":[1003,0,0,0,"b13d7870bb58"]},"sequence_keys":[{"json_pointer":"/cells/C18.E05/output"},{"json_pointer":"/cases/C18/H/value"}]},"B":{"case":"C18","edge":"E06","attribute":"payload","arrow":["C18_first_offset","C18_entry_word"],"raw":{"line":915,"bytes":[511446,512910],"five":[1464,1,0,0,"c36637223e54"],"payload_bytes":[511520,512907],"payload_five":[1387,0,0,0,"019df5ea30df"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C18_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C18_first_offset","C18_in_H"],"to":"C18_entry_word"},"actual_direction":{"visited_from":["C18_first_offset"],"to":null},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C18_first_offset","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["H"],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E06","E05","E03"],"local_check":"E05"},"output":null,"event_count":0}
{"case":"C18","edge":"E07","A":{"key":"/cells/C18.E07","raw":{"line":762,"bytes":[362008,362887],"five":[879,1,0,0,"94570af8430c"],"payload_bytes":[362021,362886],"payload_five":[865,0,0,0,"702ae32187bc"]},"sequence_keys":[{"json_pointer":"/cells/C18.E06/output"}]},"B":{"case":"C18","edge":"E07","attribute":"payload","arrow":["C18_entry_word","C18_size_indicator"],"raw":{"line":916,"bytes":[512910,514118],"five":[1208,1,0,0,"0a04cd351b74"],"payload_bytes":[512986,514115],"payload_five":[1129,0,0,0,"2fb1250ebe85"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C18_entry_word"],"to":"C18_size_indicator"},"actual_direction":{"visited_from":["C18_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C18_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E07","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C18","edge":"E08","A":{"key":"/cells/C18.E08","raw":{"line":763,"bytes":[362887,363779],"five":[892,1,0,0,"5fccea99e4b0"],"payload_bytes":[362900,363778],"payload_five":[878,0,0,0,"e63c99de58ee"]},"sequence_keys":[{"json_pointer":"/cells/C18.E06/output"}]},"B":{"case":"C18","edge":"E08","attribute":"payload","arrow":["C18_entry_word","C18_properties"],"raw":{"line":917,"bytes":[514118,515327],"five":[1209,1,0,0,"8ce83da76356"],"payload_bytes":[514190,515324],"payload_five":[1134,0,0,0,"87244b9518d6"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C18_entry_word"],"to":"C18_properties"},"actual_direction":{"visited_from":["C18_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C18_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E08","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C18","edge":"E09","A":{"key":"/cells/C18.E09","raw":{"line":764,"bytes":[363779,364663],"five":[884,1,0,0,"9ff117395572"],"payload_bytes":[363792,364662],"payload_five":[870,0,0,0,"eeeb47ae2057"]},"sequence_keys":[{"json_pointer":"/cells/C18.E06/output"}]},"B":{"case":"C18","edge":"E09","attribute":"payload","arrow":["C18_entry_word","C18_entry_flags"],"raw":{"line":918,"bytes":[515327,516524],"five":[1197,1,0,0,"10ce7ebefac0"],"payload_bytes":[515400,516521],"payload_five":[1121,0,0,0,"4916165a7ee9"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C18_entry_word"],"to":"C18_entry_flags"},"actual_direction":{"visited_from":["C18_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C18_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E09","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C18","edge":"E10","A":{"key":"/cells/C18.E10","raw":{"line":765,"bytes":[364663,365671],"five":[1008,1,0,0,"e310c00688f9"],"payload_bytes":[364676,365670],"payload_five":[994,0,0,0,"955e43224800"]},"sequence_keys":[{"json_pointer":"/cells/C18.E06/output"},{"json_pointer":"/cases/C18/L/value"}]},"B":{"case":"C18","edge":"E10","attribute":"payload","arrow":["C18_entry_word","C18_base_low"],"raw":{"line":919,"bytes":[516524,517949],"five":[1425,1,0,0,"2c728e36e7be"],"payload_bytes":[516594,517946],"payload_five":[1352,0,0,0,"fc4d0c59c0ea"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C18_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C18_entry_word","C18_in_L"],"to":"C18_base_low"},"actual_direction":{"visited_from":["C18_entry_word"],"to":null},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C18_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["L"],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E10","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C18","edge":"E11","A":{"key":"/cells/C18.E11","raw":{"line":766,"bytes":[365671,366678],"five":[1007,1,0,0,"f00391cbfeff"],"payload_bytes":[365684,366677],"payload_five":[993,0,0,0,"750b46627de5"]},"sequence_keys":[{"json_pointer":"/cells/C18.E06/output"},{"json_pointer":"/cases/C18/O/value"}]},"B":{"case":"C18","edge":"E11","attribute":"payload","arrow":["C18_entry_word","C18_max_low"],"raw":{"line":920,"bytes":[517949,519371],"five":[1422,1,0,0,"89e25d07c2f6"],"payload_bytes":[518018,519368],"payload_five":[1350,0,0,0,"f5a2a0473838"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C18_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C18_entry_word","C18_in_O"],"to":"C18_max_low"},"actual_direction":{"visited_from":["C18_entry_word"],"to":null},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C18_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["O"],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E11","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C18","edge":"E12","A":{"key":"/cells/C18.E12","raw":{"line":767,"bytes":[366678,367688],"five":[1010,1,0,0,"f8fc5244239f"],"payload_bytes":[366691,367687],"payload_five":[996,0,0,0,"f8b065c9cbe7"]},"sequence_keys":[{"json_pointer":"/cells/C18.E10/output"},{"json_pointer":"/cells/C18.E11/output"}]},"B":{"case":"C18","edge":"E12","attribute":"payload","arrow":["C18_base_low","C18_low_pair"],"raw":{"line":921,"bytes":[519371,520804],"five":[1433,1,0,0,"311af05e6688"],"payload_bytes":[519439,520801],"payload_five":[1362,0,0,0,"2ed0c899df4d"]},"sequence_keys":[{"arrow":{"case":"C18","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C18","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[222,222],"bytes":[20040,20118],"five":[78,1,0,0,"c16f12475cf8"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C18_base_low","C18_max_low"],"to":"C18_low_pair"},"actual_direction":{"visited_from":["C18_base_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C18_base_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E11"],"first_cause":{"root_cell":"E03","root_check":"E02","predicate":"ea_id","actual":{"type":"u8","value":16,"unit":null},"offset":null,"path":["E12","E10","E06","E05","E03"],"local_check":"E10"},"output":null,"event_count":0}
```

### C19

```jsonl
{"case":"C19","edge":"E01","A":{"key":"/cells/C19.E01","raw":{"line":768,"bytes":[367688,368522],"five":[834,1,0,0,"0333f8054d9a"],"payload_bytes":[367701,368521],"payload_five":[820,0,0,0,"d4cec97a22d3"]},"sequence_keys":[{"json_pointer":"/cases/C19/hdr/value"}]},"B":{"case":"C19","edge":"E01","attribute":"payload","arrow":["C19_in_hdr","C19_header_role"],"raw":{"line":922,"bytes":[520804,521907],"five":[1103,1,0,0,"1f2e05c428ea"],"payload_bytes":[520873,521904],"payload_five":[1031,0,0,0,"a03e8be45985"]},"sequence_keys":[{"node":"C19_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C19_in_hdr"],"to":"C19_header_role"},"actual_direction":{"visited_from":["C19_in_hdr"],"to":null},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C19_in_hdr","guard":"present","value":null,"offset":14,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E01"],"local_check":"hdr"},"output":null,"event_count":0}
{"case":"C19","edge":"E02","A":{"key":"/cells/C19.E02","raw":{"line":769,"bytes":[368522,369466],"five":[944,1,0,0,"21632a5bdcf7"],"payload_bytes":[368535,369465],"payload_five":[930,0,0,0,"1e308d3fca86"]},"sequence_keys":[{"json_pointer":"/cases/C19/ID/value"}]},"B":{"case":"C19","edge":"E02","attribute":"payload","arrow":["C19_in_ID","C19_capability_id"],"raw":{"line":923,"bytes":[521907,523205],"five":[1298,1,0,0,"b002aff4722e"],"payload_bytes":[521977,523202],"payload_five":[1225,0,0,0,"c32620ae9273"]},"sequence_keys":[{"node":"C19_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C19_in_ID"],"to":"C19_capability_id"},"actual_direction":{"visited_from":["C19_in_ID"],"to":"C19_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C19_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":120,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C19","edge":"E03","A":{"key":"/cells/C19.E03","raw":{"line":770,"bytes":[369466,370863],"five":[1397,1,0,0,"6e7f5197e0ea"],"payload_bytes":[369479,370862],"payload_five":[1383,0,0,0,"a2f23e9de308"]},"sequence_keys":[{"json_pointer":"/cells/C19.E02/output"},{"json_pointer":"/cases/C19/N/value"}]},"B":{"case":"C19","edge":"E03","attribute":"payload","arrow":["C19_capability_id","C19_entry_count"],"raw":{"line":924,"bytes":[523205,525212],"five":[2007,1,0,0,"6e0607ef4cd3"],"payload_bytes":[523281,525209],"payload_five":[1928,0,0,0,"b0a0c62c6652"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C19_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[63]}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C19_capability_id","C19_in_N"],"to":"C19_entry_count"},"actual_direction":{"visited_from":["C19_capability_id","C19_in_N"],"to":"C19_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C19_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C19_in_N","guard":"present","value":{"type":"u8","value":63,"unit":null},"offset":122,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":63,"unit":"entries"},"event_count":1}
{"case":"C19","edge":"E04","A":{"key":"/cells/C19.E04","raw":{"line":771,"bytes":[370863,371985],"five":[1122,1,0,0,"7a904fcb9856"],"payload_bytes":[370876,371984],"payload_five":[1108,0,0,0,"926569cc161a"]},"sequence_keys":[{"json_pointer":"/cells/C19.E01/output"},{"json_pointer":"/cells/C19.E02/output"},{"json_pointer":"/cases/C19/F/value"}]},"B":{"case":"C19","edge":"E04","attribute":"payload","arrow":["C19_header_role","C19_bridge_buses"],"raw":{"line":925,"bytes":[525212,526798],"five":[1586,1,0,0,"a89ff3ab3555"],"payload_bytes":[525287,526795],"payload_five":[1508,0,0,0,"5c9cd6d3a7b0"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C19","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C19_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C19_header_role","C19_capability_id","C19_in_F"],"to":"C19_bridge_buses"},"actual_direction":{"visited_from":["C19_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C19_header_role","guard":"bridge_layout","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E02","F"],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E04","E01"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C19","edge":"E05","A":{"key":"/cells/C19.E05","raw":{"line":772,"bytes":[371985,373117],"five":[1132,1,0,0,"807d2d7b71d9"],"payload_bytes":[371998,373116],"payload_five":[1118,0,0,0,"d7a7c7289352"]},"sequence_keys":[{"json_pointer":"/cells/C19.E01/output"},{"json_pointer":"/cells/C19.E03/output"},{"json_pointer":"/cases/C19/b/value"}]},"B":{"case":"C19","edge":"E05","attribute":"payload","arrow":["C19_header_role","C19_first_offset"],"raw":{"line":926,"bytes":[526798,528398],"five":[1600,1,0,0,"4324c760aa40"],"payload_bytes":[526873,528395],"payload_five":[1522,0,0,0,"305e15442cc9"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C19","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C19_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C19_header_role","C19_entry_count","C19_in_b"],"to":"C19_first_offset"},"actual_direction":{"visited_from":["C19_header_role"],"to":null},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C19_header_role","guard":"supported_layout","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E03","b"],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E05","E01"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C19","edge":"E06","A":{"key":"/cells/C19.E06","raw":{"line":773,"bytes":[373117,374102],"five":[985,1,0,0,"6068bce3875d"],"payload_bytes":[373130,374101],"payload_five":[971,0,0,0,"9d30a6c4027d"]},"sequence_keys":[{"json_pointer":"/cells/C19.E05/output"},{"json_pointer":"/cases/C19/H/value"}]},"B":{"case":"C19","edge":"E06","attribute":"payload","arrow":["C19_first_offset","C19_entry_word"],"raw":{"line":927,"bytes":[528398,529822],"five":[1424,1,0,0,"07d88d39e946"],"payload_bytes":[528472,529819],"payload_five":[1347,0,0,0,"c11557a849e5"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C19_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C19_first_offset","C19_in_H"],"to":"C19_entry_word"},"actual_direction":{"visited_from":["C19_first_offset"],"to":null},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C19_first_offset","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["H"],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E06","E05","E01"],"local_check":"E05"},"output":null,"event_count":0}
{"case":"C19","edge":"E07","A":{"key":"/cells/C19.E07","raw":{"line":774,"bytes":[374102,374949],"five":[847,1,0,0,"f1aff61c5fdf"],"payload_bytes":[374115,374948],"payload_five":[833,0,0,0,"e903b2ad8e9d"]},"sequence_keys":[{"json_pointer":"/cells/C19.E06/output"}]},"B":{"case":"C19","edge":"E07","attribute":"payload","arrow":["C19_entry_word","C19_size_indicator"],"raw":{"line":928,"bytes":[529822,530990],"five":[1168,1,0,0,"5e7d043a305b"],"payload_bytes":[529898,530987],"payload_five":[1089,0,0,0,"c684099a58f3"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C19_entry_word"],"to":"C19_size_indicator"},"actual_direction":{"visited_from":["C19_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C19_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E07","E06","E05","E01"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C19","edge":"E08","A":{"key":"/cells/C19.E08","raw":{"line":775,"bytes":[374949,375809],"five":[860,1,0,0,"5875eb9c0eb3"],"payload_bytes":[374962,375808],"payload_five":[846,0,0,0,"eca577b7498b"]},"sequence_keys":[{"json_pointer":"/cells/C19.E06/output"}]},"B":{"case":"C19","edge":"E08","attribute":"payload","arrow":["C19_entry_word","C19_properties"],"raw":{"line":929,"bytes":[530990,532159],"five":[1169,1,0,0,"a420fa3b57b4"],"payload_bytes":[531062,532156],"payload_five":[1094,0,0,0,"eee7038a5e45"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C19_entry_word"],"to":"C19_properties"},"actual_direction":{"visited_from":["C19_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C19_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E08","E06","E05","E01"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C19","edge":"E09","A":{"key":"/cells/C19.E09","raw":{"line":776,"bytes":[375809,376661],"five":[852,1,0,0,"a1dc2acf10a0"],"payload_bytes":[375822,376660],"payload_five":[838,0,0,0,"cffb1b8041c5"]},"sequence_keys":[{"json_pointer":"/cells/C19.E06/output"}]},"B":{"case":"C19","edge":"E09","attribute":"payload","arrow":["C19_entry_word","C19_entry_flags"],"raw":{"line":930,"bytes":[532159,533316],"five":[1157,1,0,0,"e2d2f914731c"],"payload_bytes":[532232,533313],"payload_five":[1081,0,0,0,"1b6f6fd009ef"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C19_entry_word"],"to":"C19_entry_flags"},"actual_direction":{"visited_from":["C19_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C19_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E09","E06","E05","E01"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C19","edge":"E10","A":{"key":"/cells/C19.E10","raw":{"line":777,"bytes":[376661,377637],"five":[976,1,0,0,"9a49730f8765"],"payload_bytes":[376674,377636],"payload_five":[962,0,0,0,"c91298ec9414"]},"sequence_keys":[{"json_pointer":"/cells/C19.E06/output"},{"json_pointer":"/cases/C19/L/value"}]},"B":{"case":"C19","edge":"E10","attribute":"payload","arrow":["C19_entry_word","C19_base_low"],"raw":{"line":931,"bytes":[533316,534701],"five":[1385,1,0,0,"946c8a389a5f"],"payload_bytes":[533386,534698],"payload_five":[1312,0,0,0,"8d28833e8f54"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C19_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C19_entry_word","C19_in_L"],"to":"C19_base_low"},"actual_direction":{"visited_from":["C19_entry_word"],"to":null},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C19_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["L"],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E10","E06","E05","E01"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C19","edge":"E11","A":{"key":"/cells/C19.E11","raw":{"line":778,"bytes":[377637,378612],"five":[975,1,0,0,"e642a61911b7"],"payload_bytes":[377650,378611],"payload_five":[961,0,0,0,"c5040831bc8d"]},"sequence_keys":[{"json_pointer":"/cells/C19.E06/output"},{"json_pointer":"/cases/C19/O/value"}]},"B":{"case":"C19","edge":"E11","attribute":"payload","arrow":["C19_entry_word","C19_max_low"],"raw":{"line":932,"bytes":[534701,536083],"five":[1382,1,0,0,"ebd97e6ecce6"],"payload_bytes":[534770,536080],"payload_five":[1310,0,0,0,"807183b462cc"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C19_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C19_entry_word","C19_in_O"],"to":"C19_max_low"},"actual_direction":{"visited_from":["C19_entry_word"],"to":null},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C19_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["O"],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E11","E06","E05","E01"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C19","edge":"E12","A":{"key":"/cells/C19.E12","raw":{"line":779,"bytes":[378612,379590],"five":[978,1,0,0,"0e3f3838182d"],"payload_bytes":[378625,379589],"payload_five":[964,0,0,0,"43b66d06834c"]},"sequence_keys":[{"json_pointer":"/cells/C19.E10/output"},{"json_pointer":"/cells/C19.E11/output"}]},"B":{"case":"C19","edge":"E12","attribute":"payload","arrow":["C19_base_low","C19_low_pair"],"raw":{"line":933,"bytes":[536083,537476],"five":[1393,1,0,0,"608968b777eb"],"payload_bytes":[536151,537473],"payload_five":[1322,0,0,0,"59dc4554c697"]},"sequence_keys":[{"arrow":{"case":"C19","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C19","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[223,223],"bytes":[20118,20192],"five":[74,1,0,0,"0252807e0f22"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C19_base_low","C19_max_low"],"to":"C19_low_pair"},"actual_direction":{"visited_from":["C19_base_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C19_base_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E11"],"first_cause":{"root_cell":"E01","root_check":"hdr","predicate":"present","actual":null,"offset":14,"path":["E12","E10","E06","E05","E01"],"local_check":"E10"},"output":null,"event_count":0}
```

### C20

```jsonl
{"case":"C20","edge":"E01","A":{"key":"/cells/C20.E01","raw":{"line":780,"bytes":[379590,380899],"five":[1309,1,0,0,"435820112c1d"],"payload_bytes":[379603,380898],"payload_five":[1295,0,0,0,"8bd6713748de"]},"sequence_keys":[{"json_pointer":"/cases/C20/hdr/value"}]},"B":{"case":"C20","edge":"E01","attribute":"payload","arrow":["C20_in_hdr","C20_header_role"],"raw":{"line":934,"bytes":[537476,539204],"five":[1728,1,0,0,"b773d72e1f66"],"payload_bytes":[537545,539201],"payload_five":[1656,0,0,0,"00956f403d61"]},"sequence_keys":[{"node":"C20_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[2]}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C20_in_hdr"],"to":"C20_header_role"},"actual_direction":{"visited_from":["C20_in_hdr"],"to":"C20_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C20_in_hdr","guard":"present","value":{"type":"u8","value":2,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C20","edge":"E02","A":{"key":"/cells/C20.E02","raw":{"line":781,"bytes":[380899,381843],"five":[944,1,0,0,"230916478a10"],"payload_bytes":[380912,381842],"payload_five":[930,0,0,0,"65af7551c560"]},"sequence_keys":[{"json_pointer":"/cases/C20/ID/value"}]},"B":{"case":"C20","edge":"E02","attribute":"payload","arrow":["C20_in_ID","C20_capability_id"],"raw":{"line":935,"bytes":[539204,540502],"five":[1298,1,0,0,"77967b8cbace"],"payload_bytes":[539274,540499],"payload_five":[1225,0,0,0,"53d9161cc83a"]},"sequence_keys":[{"node":"C20_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C20_in_ID"],"to":"C20_capability_id"},"actual_direction":{"visited_from":["C20_in_ID"],"to":"C20_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C20_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":176,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C20","edge":"E03","A":{"key":"/cells/C20.E03","raw":{"line":782,"bytes":[381843,383240],"five":[1397,1,0,0,"8208681037f6"],"payload_bytes":[381856,383239],"payload_five":[1383,0,0,0,"03ce8097679e"]},"sequence_keys":[{"json_pointer":"/cells/C20.E02/output"},{"json_pointer":"/cases/C20/N/value"}]},"B":{"case":"C20","edge":"E03","attribute":"payload","arrow":["C20_capability_id","C20_entry_count"],"raw":{"line":936,"bytes":[540502,542510],"five":[2008,1,0,0,"e41952c3d44c"],"payload_bytes":[540578,542507],"payload_five":[1929,0,0,0,"27de1efdbdbf"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C20_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"N":[193]}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C20_capability_id","C20_in_N"],"to":"C20_entry_count"},"actual_direction":{"visited_from":["C20_capability_id","C20_in_N"],"to":"C20_entry_count"},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C20_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C20_in_N","guard":"present","value":{"type":"u8","value":193,"unit":null},"offset":178,"result":"present"}],"acquired":["E02","N"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":1,"unit":"entries"},"event_count":1}
{"case":"C20","edge":"E04","A":{"key":"/cells/C20.E04","raw":{"line":783,"bytes":[383240,385013],"five":[1773,1,0,0,"3de06e289f59"],"payload_bytes":[383253,385012],"payload_five":[1759,0,0,0,"f51f296b3220"]},"sequence_keys":[{"json_pointer":"/cells/C20.E01/output"},{"json_pointer":"/cells/C20.E02/output"},{"json_pointer":"/cases/C20/F/value"}]},"B":{"case":"C20","edge":"E04","attribute":"payload","arrow":["C20_header_role","C20_bridge_buses"],"raw":{"line":937,"bytes":[542510,544935],"five":[2425,1,0,0,"019c66a0b93f"],"payload_bytes":[542585,544932],"payload_five":[2347,0,0,0,"9778d16ea001"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C20","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C20_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C20_header_role","C20_capability_id","C20_in_F"],"to":"C20_bridge_buses"},"actual_direction":{"visited_from":["C20_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C20_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C20","edge":"E05","A":{"key":"/cells/C20.E05","raw":{"line":784,"bytes":[385013,386799],"five":[1786,1,0,0,"707833ccbc68"],"payload_bytes":[385026,386798],"payload_five":[1772,0,0,0,"fe3a20ef54c5"]},"sequence_keys":[{"json_pointer":"/cells/C20.E01/output"},{"json_pointer":"/cells/C20.E03/output"},{"json_pointer":"/cases/C20/b/value"}]},"B":{"case":"C20","edge":"E05","attribute":"payload","arrow":["C20_header_role","C20_first_offset"],"raw":{"line":938,"bytes":[544935,547377],"five":[2442,1,0,0,"2919acb72a5e"],"payload_bytes":[545010,547374],"payload_five":[2364,0,0,0,"9325dd3c47f1"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C20","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C20_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C20_header_role","C20_entry_count","C20_in_b"],"to":"C20_first_offset"},"actual_direction":{"visited_from":["C20_header_role"],"to":null},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C20_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E03","b"],"first_cause":{"root_cell":"E05","root_check":"E01","predicate":"supported_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E05"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C20","edge":"E06","A":{"key":"/cells/C20.E06","raw":{"line":785,"bytes":[386799,387979],"five":[1180,1,0,0,"b7231d4360a8"],"payload_bytes":[386812,387978],"payload_five":[1166,0,0,0,"1effa45aff8f"]},"sequence_keys":[{"json_pointer":"/cells/C20.E05/output"},{"json_pointer":"/cases/C20/H/value"}]},"B":{"case":"C20","edge":"E06","attribute":"payload","arrow":["C20_first_offset","C20_entry_word"],"raw":{"line":939,"bytes":[547377,549034],"five":[1657,1,0,0,"2997e5da9c28"],"payload_bytes":[547451,549031],"payload_five":[1580,0,0,0,"fb18f277aaa7"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C20_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C20_first_offset","C20_in_H"],"to":"C20_entry_word"},"actual_direction":{"visited_from":["C20_first_offset"],"to":null},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C20_first_offset","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["H"],"first_cause":{"root_cell":"E05","root_check":"E01","predicate":"supported_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E06","E05"],"local_check":"E05"},"output":null,"event_count":0}
{"case":"C20","edge":"E07","A":{"key":"/cells/C20.E07","raw":{"line":786,"bytes":[387979,389021],"five":[1042,1,0,0,"ccb7badf97c0"],"payload_bytes":[387992,389020],"payload_five":[1028,0,0,0,"02eead18765b"]},"sequence_keys":[{"json_pointer":"/cells/C20.E06/output"}]},"B":{"case":"C20","edge":"E07","attribute":"payload","arrow":["C20_entry_word","C20_size_indicator"],"raw":{"line":940,"bytes":[549034,550435],"five":[1401,1,0,0,"3284aa778dd5"],"payload_bytes":[549110,550432],"payload_five":[1322,0,0,0,"bf1a3ec26351"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C20_entry_word"],"to":"C20_size_indicator"},"actual_direction":{"visited_from":["C20_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C20_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E05","root_check":"E01","predicate":"supported_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E07","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C20","edge":"E08","A":{"key":"/cells/C20.E08","raw":{"line":787,"bytes":[389021,390076],"five":[1055,1,0,0,"1612c898a833"],"payload_bytes":[389034,390075],"payload_five":[1041,0,0,0,"d4f7280edcb3"]},"sequence_keys":[{"json_pointer":"/cells/C20.E06/output"}]},"B":{"case":"C20","edge":"E08","attribute":"payload","arrow":["C20_entry_word","C20_properties"],"raw":{"line":941,"bytes":[550435,551837],"five":[1402,1,0,0,"576793bfcd77"],"payload_bytes":[550507,551834],"payload_five":[1327,0,0,0,"58e7eae50dd3"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C20_entry_word"],"to":"C20_properties"},"actual_direction":{"visited_from":["C20_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C20_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E05","root_check":"E01","predicate":"supported_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E08","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C20","edge":"E09","A":{"key":"/cells/C20.E09","raw":{"line":788,"bytes":[390076,391123],"five":[1047,1,0,0,"c0a9f1d131ba"],"payload_bytes":[390089,391122],"payload_five":[1033,0,0,0,"427118dbe7e8"]},"sequence_keys":[{"json_pointer":"/cells/C20.E06/output"}]},"B":{"case":"C20","edge":"E09","attribute":"payload","arrow":["C20_entry_word","C20_entry_flags"],"raw":{"line":942,"bytes":[551837,553227],"five":[1390,1,0,0,"c8e8690a4c50"],"payload_bytes":[551910,553224],"payload_five":[1314,0,0,0,"03b144765eea"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C20_entry_word"],"to":"C20_entry_flags"},"actual_direction":{"visited_from":["C20_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C20_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E05","root_check":"E01","predicate":"supported_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E09","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C20","edge":"E10","A":{"key":"/cells/C20.E10","raw":{"line":789,"bytes":[391123,392294],"five":[1171,1,0,0,"e9b5668e9343"],"payload_bytes":[391136,392293],"payload_five":[1157,0,0,0,"dc9f7e49c249"]},"sequence_keys":[{"json_pointer":"/cells/C20.E06/output"},{"json_pointer":"/cases/C20/L/value"}]},"B":{"case":"C20","edge":"E10","attribute":"payload","arrow":["C20_entry_word","C20_base_low"],"raw":{"line":943,"bytes":[553227,554845],"five":[1618,1,0,0,"3e8e3a3f42e8"],"payload_bytes":[553297,554842],"payload_five":[1545,0,0,0,"c1664b713856"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C20_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C20_entry_word","C20_in_L"],"to":"C20_base_low"},"actual_direction":{"visited_from":["C20_entry_word"],"to":null},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C20_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["L"],"first_cause":{"root_cell":"E05","root_check":"E01","predicate":"supported_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E10","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C20","edge":"E11","A":{"key":"/cells/C20.E11","raw":{"line":790,"bytes":[392294,393464],"five":[1170,1,0,0,"1a3a943e41bb"],"payload_bytes":[392307,393463],"payload_five":[1156,0,0,0,"793be39a7a03"]},"sequence_keys":[{"json_pointer":"/cells/C20.E06/output"},{"json_pointer":"/cases/C20/O/value"}]},"B":{"case":"C20","edge":"E11","attribute":"payload","arrow":["C20_entry_word","C20_max_low"],"raw":{"line":944,"bytes":[554845,556460],"five":[1615,1,0,0,"34998e552f07"],"payload_bytes":[554914,556457],"payload_five":[1543,0,0,0,"4ad7b4021d7f"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C20_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C20_entry_word","C20_in_O"],"to":"C20_max_low"},"actual_direction":{"visited_from":["C20_entry_word"],"to":null},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C20_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["O"],"first_cause":{"root_cell":"E05","root_check":"E01","predicate":"supported_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E11","E06","E05"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C20","edge":"E12","A":{"key":"/cells/C20.E12","raw":{"line":791,"bytes":[393464,394637],"five":[1173,1,0,0,"04bbdaccb104"],"payload_bytes":[393477,394636],"payload_five":[1159,0,0,0,"8e595d5119a3"]},"sequence_keys":[{"json_pointer":"/cells/C20.E10/output"},{"json_pointer":"/cells/C20.E11/output"}]},"B":{"case":"C20","edge":"E12","attribute":"payload","arrow":["C20_base_low","C20_low_pair"],"raw":{"line":945,"bytes":[556460,558086],"five":[1626,1,0,0,"8b024445b6cd"],"payload_bytes":[556528,558083],"payload_five":[1555,0,0,0,"a240d6b71abc"]},"sequence_keys":[{"arrow":{"case":"C20","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C20","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[224,224],"bytes":[20192,20264],"five":[72,1,0,0,"c95654391fcc"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C20_base_low","C20_max_low"],"to":"C20_low_pair"},"actual_direction":{"visited_from":["C20_base_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C20_base_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E11"],"first_cause":{"root_cell":"E05","root_check":"E01","predicate":"supported_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":2,"unit":null},"role":{"type":"enum","value":"cardbus","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E12","E10","E06","E05"],"local_check":"E10"},"output":null,"event_count":0}
```

### C21

```jsonl
{"case":"C21","edge":"E01","A":{"key":"/cells/C21.E01","raw":{"line":792,"bytes":[394637,395944],"five":[1307,1,0,0,"6fa502f8c039"],"payload_bytes":[394650,395943],"payload_five":[1293,0,0,0,"aae6a6f15219"]},"sequence_keys":[{"json_pointer":"/cases/C21/hdr/value"}]},"B":{"case":"C21","edge":"E01","attribute":"payload","arrow":["C21_in_hdr","C21_header_role"],"raw":{"line":946,"bytes":[558086,559812],"five":[1726,1,0,0,"84ba9dff9699"],"payload_bytes":[558155,559809],"payload_five":[1654,0,0,0,"d56e6c4dce8d"]},"sequence_keys":[{"node":"C21_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[0]}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C21_in_hdr"],"to":"C21_header_role"},"actual_direction":{"visited_from":["C21_in_hdr"],"to":"C21_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C21_in_hdr","guard":"present","value":{"type":"u8","value":0,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C21","edge":"E02","A":{"key":"/cells/C21.E02","raw":{"line":793,"bytes":[395944,396722],"five":[778,1,0,0,"abfddbd329d9"],"payload_bytes":[395957,396721],"payload_five":[764,0,0,0,"9b6d28494f96"]},"sequence_keys":[{"json_pointer":"/cases/C21/ID/value"}]},"B":{"case":"C21","edge":"E02","attribute":"payload","arrow":["C21_in_ID","C21_capability_id"],"raw":{"line":947,"bytes":[559812,560857],"five":[1045,1,0,0,"b8b8fb53949b"],"payload_bytes":[559882,560854],"payload_five":[972,0,0,0,"9a684cd77ab7"]},"sequence_keys":[{"node":"C21_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C21_in_ID"],"to":"C21_capability_id"},"actual_direction":{"visited_from":["C21_in_ID"],"to":null},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C21_in_ID","guard":"present","value":null,"offset":64,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E02"],"local_check":"ID"},"output":null,"event_count":0}
{"case":"C21","edge":"E03","A":{"key":"/cells/C21.E03","raw":{"line":794,"bytes":[396722,397666],"five":[944,1,0,0,"7a3c4cdb7d4b"],"payload_bytes":[396735,397665],"payload_five":[930,0,0,0,"2dbfc4946328"]},"sequence_keys":[{"json_pointer":"/cells/C21.E02/output"},{"json_pointer":"/cases/C21/N/value"}]},"B":{"case":"C21","edge":"E03","attribute":"payload","arrow":["C21_capability_id","C21_entry_count"],"raw":{"line":948,"bytes":[560857,562173],"five":[1316,1,0,0,"172e7bad06f3"],"payload_bytes":[560933,562170],"payload_five":[1237,0,0,0,"9ce7145c36de"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C21_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C21_capability_id","C21_in_N"],"to":"C21_entry_count"},"actual_direction":{"visited_from":["C21_capability_id"],"to":null},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C21_capability_id","guard":"ea_id","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["N"],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E03","E02"],"local_check":"E02"},"output":null,"event_count":0}
{"case":"C21","edge":"E04","A":{"key":"/cells/C21.E04","raw":{"line":795,"bytes":[397666,399436],"five":[1770,1,0,0,"efa5972150dc"],"payload_bytes":[397679,399435],"payload_five":[1756,0,0,0,"97bbed602e4c"]},"sequence_keys":[{"json_pointer":"/cells/C21.E01/output"},{"json_pointer":"/cells/C21.E02/output"},{"json_pointer":"/cases/C21/F/value"}]},"B":{"case":"C21","edge":"E04","attribute":"payload","arrow":["C21_header_role","C21_bridge_buses"],"raw":{"line":949,"bytes":[562173,564595],"five":[2422,1,0,0,"98949fcd731b"],"payload_bytes":[562248,564592],"payload_five":[2344,0,0,0,"ec24d1eb8d7e"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C21","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C21_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C21_header_role","C21_capability_id","C21_in_F"],"to":"C21_bridge_buses"},"actual_direction":{"visited_from":["C21_header_role"],"to":null},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C21_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"guard_false"}],"acquired":["E01"],"unvisited":["E02","F"],"first_cause":{"root_cell":"E04","root_check":"E01","predicate":"bridge_layout","actual":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"path":["E04"],"local_check":"E01"},"output":null,"event_count":0}
{"case":"C21","edge":"E05","A":{"key":"/cells/C21.E05","raw":{"line":796,"bytes":[399436,401201],"five":[1765,1,0,0,"74adc8ed2b65"],"payload_bytes":[399449,401200],"payload_five":[1751,0,0,0,"41556127e3b1"]},"sequence_keys":[{"json_pointer":"/cells/C21.E01/output"},{"json_pointer":"/cells/C21.E03/output"},{"json_pointer":"/cases/C21/b/value"}]},"B":{"case":"C21","edge":"E05","attribute":"payload","arrow":["C21_header_role","C21_first_offset"],"raw":{"line":950,"bytes":[564595,567064],"five":[2469,1,0,0,"64bae03a4663"],"payload_bytes":[564670,567061],"payload_five":[2391,0,0,0,"c7e9e64bc88e"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C21","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C21_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C21_header_role","C21_entry_count","C21_in_b"],"to":"C21_first_offset"},"actual_direction":{"visited_from":["C21_header_role","C21_entry_count"],"to":null},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C21_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":0,"unit":null},"role":{"type":"enum","value":"normal","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C21_entry_count","guard":"positive_count","value":null,"offset":null,"result":"missing"}],"acquired":["E01"],"unvisited":["b"],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E05","E03","E02"],"local_check":"E03"},"output":null,"event_count":0}
{"case":"C21","edge":"E06","A":{"key":"/cells/C21.E06","raw":{"line":797,"bytes":[401201,402191],"five":[990,1,0,0,"83e6e2fa388d"],"payload_bytes":[401214,402190],"payload_five":[976,0,0,0,"1344ea9454be"]},"sequence_keys":[{"json_pointer":"/cells/C21.E05/output"},{"json_pointer":"/cases/C21/H/value"}]},"B":{"case":"C21","edge":"E06","attribute":"payload","arrow":["C21_first_offset","C21_entry_word"],"raw":{"line":951,"bytes":[567064,568495],"five":[1431,1,0,0,"39034fa8c564"],"payload_bytes":[567138,568492],"payload_five":[1354,0,0,0,"841ec99b227f"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C21_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C21_first_offset","C21_in_H"],"to":"C21_entry_word"},"actual_direction":{"visited_from":["C21_first_offset"],"to":null},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C21_first_offset","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["H"],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E06","E05","E03","E02"],"local_check":"E05"},"output":null,"event_count":0}
{"case":"C21","edge":"E07","A":{"key":"/cells/C21.E07","raw":{"line":798,"bytes":[402191,403043],"five":[852,1,0,0,"2a104521fd8d"],"payload_bytes":[402204,403042],"payload_five":[838,0,0,0,"b7776de681af"]},"sequence_keys":[{"json_pointer":"/cells/C21.E06/output"}]},"B":{"case":"C21","edge":"E07","attribute":"payload","arrow":["C21_entry_word","C21_size_indicator"],"raw":{"line":952,"bytes":[568495,569670],"five":[1175,1,0,0,"a6db3955e8ae"],"payload_bytes":[568571,569667],"payload_five":[1096,0,0,0,"fa633b58faa3"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C21_entry_word"],"to":"C21_size_indicator"},"actual_direction":{"visited_from":["C21_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C21_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E07","E06","E05","E03","E02"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C21","edge":"E08","A":{"key":"/cells/C21.E08","raw":{"line":799,"bytes":[403043,403908],"five":[865,1,0,0,"c2565c8804e0"],"payload_bytes":[403056,403907],"payload_five":[851,0,0,0,"f2e61646a74a"]},"sequence_keys":[{"json_pointer":"/cells/C21.E06/output"}]},"B":{"case":"C21","edge":"E08","attribute":"payload","arrow":["C21_entry_word","C21_properties"],"raw":{"line":953,"bytes":[569670,570846],"five":[1176,1,0,0,"bb0e2bdd657b"],"payload_bytes":[569742,570843],"payload_five":[1101,0,0,0,"7b2b46d4af28"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C21_entry_word"],"to":"C21_properties"},"actual_direction":{"visited_from":["C21_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C21_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E08","E06","E05","E03","E02"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C21","edge":"E09","A":{"key":"/cells/C21.E09","raw":{"line":800,"bytes":[403908,404765],"five":[857,1,0,0,"fb20b8f52be2"],"payload_bytes":[403921,404764],"payload_five":[843,0,0,0,"f84945ff429c"]},"sequence_keys":[{"json_pointer":"/cells/C21.E06/output"}]},"B":{"case":"C21","edge":"E09","attribute":"payload","arrow":["C21_entry_word","C21_entry_flags"],"raw":{"line":954,"bytes":[570846,572010],"five":[1164,1,0,0,"fb3150530427"],"payload_bytes":[570919,572007],"payload_five":[1088,0,0,0,"0ecf4da611ec"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C21_entry_word"],"to":"C21_entry_flags"},"actual_direction":{"visited_from":["C21_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C21_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E09","E06","E05","E03","E02"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C21","edge":"E10","A":{"key":"/cells/C21.E10","raw":{"line":801,"bytes":[404765,405746],"five":[981,1,0,0,"45cd943461ae"],"payload_bytes":[404778,405745],"payload_five":[967,0,0,0,"4ab863066311"]},"sequence_keys":[{"json_pointer":"/cells/C21.E06/output"},{"json_pointer":"/cases/C21/L/value"}]},"B":{"case":"C21","edge":"E10","attribute":"payload","arrow":["C21_entry_word","C21_base_low"],"raw":{"line":955,"bytes":[572010,573402],"five":[1392,1,0,0,"d02f2ce982c9"],"payload_bytes":[572080,573399],"payload_five":[1319,0,0,0,"967786af0f4e"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C21_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C21_entry_word","C21_in_L"],"to":"C21_base_low"},"actual_direction":{"visited_from":["C21_entry_word"],"to":null},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C21_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["L"],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E10","E06","E05","E03","E02"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C21","edge":"E11","A":{"key":"/cells/C21.E11","raw":{"line":802,"bytes":[405746,406726],"five":[980,1,0,0,"67628d2d4b7a"],"payload_bytes":[405759,406725],"payload_five":[966,0,0,0,"053335f637e6"]},"sequence_keys":[{"json_pointer":"/cells/C21.E06/output"},{"json_pointer":"/cases/C21/O/value"}]},"B":{"case":"C21","edge":"E11","attribute":"payload","arrow":["C21_entry_word","C21_max_low"],"raw":{"line":956,"bytes":[573402,574791],"five":[1389,1,0,0,"267e193b05b8"],"payload_bytes":[573471,574788],"payload_five":[1317,0,0,0,"18b39a4d51e8"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C21_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C21_entry_word","C21_in_O"],"to":"C21_max_low"},"actual_direction":{"visited_from":["C21_entry_word"],"to":null},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C21_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["O"],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E11","E06","E05","E03","E02"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C21","edge":"E12","A":{"key":"/cells/C21.E12","raw":{"line":803,"bytes":[406726,407709],"five":[983,1,0,0,"3449c74a9cd8"],"payload_bytes":[406739,407708],"payload_five":[969,0,0,0,"4889168bf5ed"]},"sequence_keys":[{"json_pointer":"/cells/C21.E10/output"},{"json_pointer":"/cells/C21.E11/output"}]},"B":{"case":"C21","edge":"E12","attribute":"payload","arrow":["C21_base_low","C21_low_pair"],"raw":{"line":957,"bytes":[574791,576191],"five":[1400,1,0,0,"a7ebea781db8"],"payload_bytes":[574859,576188],"payload_five":[1329,0,0,0,"f4443b181b0f"]},"sequence_keys":[{"arrow":{"case":"C21","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C21","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[225,225],"bytes":[20264,20338],"five":[74,1,0,0,"558d95d8fb32"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C21_base_low","C21_max_low"],"to":"C21_low_pair"},"actual_direction":{"visited_from":["C21_base_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C21_base_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E11"],"first_cause":{"root_cell":"E02","root_check":"ID","predicate":"present","actual":null,"offset":64,"path":["E12","E10","E06","E05","E03","E02"],"local_check":"E10"},"output":null,"event_count":0}
```

### C22

```jsonl
{"case":"C22","edge":"E01","A":{"key":"/cells/C22.E01","raw":{"line":804,"bytes":[407709,409016],"five":[1307,1,0,0,"46e591d10e2d"],"payload_bytes":[407722,409015],"payload_five":[1293,0,0,0,"e40c7fa3d7bf"]},"sequence_keys":[{"json_pointer":"/cases/C22/hdr/value"}]},"B":{"case":"C22","edge":"E01","attribute":"payload","arrow":["C22_in_hdr","C22_header_role"],"raw":{"line":958,"bytes":[576191,577917],"five":[1726,1,0,0,"a5757e70001c"],"payload_bytes":[576260,577914],"payload_five":[1654,0,0,0,"354cbb8efce6"]},"sequence_keys":[{"node":"C22_in_hdr","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"hdr":[1]}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q01","Q02","Q03","O03","O04","O05","O10"],"candidate_direction":{"from":["C22_in_hdr"],"to":"C22_header_role"},"actual_direction":{"visited_from":["C22_in_hdr"],"to":"C22_header_role"},"ordered":["hdr"],"visited":[{"check":"hdr","endpoint":"C22_in_hdr","guard":"present","value":{"type":"u8","value":1,"unit":null},"offset":14,"result":"present"}],"acquired":["hdr"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"event_count":1}
{"case":"C22","edge":"E02","A":{"key":"/cells/C22.E02","raw":{"line":805,"bytes":[409016,409959],"five":[943,1,0,0,"d814a0dd7550"],"payload_bytes":[409029,409958],"payload_five":[929,0,0,0,"5d0adc2984e5"]},"sequence_keys":[{"json_pointer":"/cases/C22/ID/value"}]},"B":{"case":"C22","edge":"E02","attribute":"payload","arrow":["C22_in_ID","C22_capability_id"],"raw":{"line":959,"bytes":[577917,579214],"five":[1297,1,0,0,"31822cacfcca"],"payload_bytes":[577987,579211],"payload_five":[1224,0,0,0,"ee39d155398f"]},"sequence_keys":[{"node":"C22_in_ID","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"ID":[20]}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q04","Q05"],"candidate_direction":{"from":["C22_in_ID"],"to":"C22_capability_id"},"actual_direction":{"visited_from":["C22_in_ID"],"to":"C22_capability_id"},"ordered":["ID"],"visited":[{"check":"ID","endpoint":"C22_in_ID","guard":"present","value":{"type":"u8","value":20,"unit":null},"offset":88,"result":"present"}],"acquired":["ID"],"unvisited":[],"first_cause":null,"output":{"type":"u8","value":20,"unit":null},"event_count":1}
{"case":"C22","edge":"E03","A":{"key":"/cells/C22.E03","raw":{"line":806,"bytes":[409959,411183],"five":[1224,1,0,0,"0ea1f0910de5"],"payload_bytes":[409972,411182],"payload_five":[1210,0,0,0,"cc04285c6163"]},"sequence_keys":[{"json_pointer":"/cells/C22.E02/output"},{"json_pointer":"/cases/C22/N/value"}]},"B":{"case":"C22","edge":"E03","attribute":"payload","arrow":["C22_capability_id","C22_entry_count"],"raw":{"line":960,"bytes":[579214,580957],"five":[1743,1,0,0,"6d948ee34550"],"payload_bytes":[579290,580954],"payload_five":[1664,0,0,0,"082567925871"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C22_in_N","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q05","Q06","O11"],"candidate_direction":{"from":["C22_capability_id","C22_in_N"],"to":"C22_entry_count"},"actual_direction":{"visited_from":["C22_capability_id","C22_in_N"],"to":null},"ordered":["E02","N"],"visited":[{"check":"E02","endpoint":"C22_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"N","endpoint":"C22_in_N","guard":"present","value":null,"offset":90,"result":"missing"}],"acquired":["E02"],"unvisited":[],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E03"],"local_check":"N"},"output":null,"event_count":0}
{"case":"C22","edge":"E04","A":{"key":"/cells/C22.E04","raw":{"line":807,"bytes":[411183,413726],"five":[2543,1,0,0,"0ccc16e54636"],"payload_bytes":[411196,413725],"payload_five":[2529,0,0,0,"7c4d49ddcd46"]},"sequence_keys":[{"json_pointer":"/cells/C22.E01/output"},{"json_pointer":"/cells/C22.E02/output"},{"json_pointer":"/cases/C22/F/value"}]},"B":{"case":"C22","edge":"E04","attribute":"payload","arrow":["C22_header_role","C22_bridge_buses"],"raw":{"line":961,"bytes":[580957,584509],"five":[3552,1,0,0,"25ba921bce29"],"payload_bytes":[581032,584506],"payload_five":[3474,0,0,0,"19e066c0901f"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C22","edge":"E02"},"attribute":"payload","json_pointer":"/output"},{"node":"C22_in_F","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{"F":[22,87,32,16]}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q05","Q08","O13"],"candidate_direction":{"from":["C22_header_role","C22_capability_id","C22_in_F"],"to":"C22_bridge_buses"},"actual_direction":{"visited_from":["C22_header_role","C22_capability_id","C22_in_F"],"to":"C22_bridge_buses"},"ordered":["E01","E02","F"],"visited":[{"check":"E01","endpoint":"C22_header_role","guard":"bridge_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E02","endpoint":"C22_capability_id","guard":"ea_id","value":{"type":"u8","value":20,"unit":null},"offset":null,"result":"present"},{"check":"F","endpoint":"C22_in_F","guard":"present","value":{"type":"u32","value":270554902,"unit":null},"offset":92,"result":"present"}],"acquired":["E01","E02","F"],"unvisited":[],"first_cause":null,"output":{"type":"tuple","value":{"raw":{"type":"u32","value":270554902,"unit":null},"secondary":{"type":"u8","value":22,"unit":"bus_number"},"subordinate":{"type":"u8","value":87,"unit":"bus_number"}},"unit":null},"event_count":1}
{"case":"C22","edge":"E05","A":{"key":"/cells/C22.E05","raw":{"line":808,"bytes":[413726,415484],"five":[1758,1,0,0,"a0dabe3e8776"],"payload_bytes":[413739,415483],"payload_five":[1744,0,0,0,"4e3f3108febf"]},"sequence_keys":[{"json_pointer":"/cells/C22.E01/output"},{"json_pointer":"/cells/C22.E03/output"},{"json_pointer":"/cases/C22/b/value"}]},"B":{"case":"C22","edge":"E05","attribute":"payload","arrow":["C22_header_role","C22_first_offset"],"raw":{"line":962,"bytes":[584509,586969],"five":[2460,1,0,0,"9406b4dff097"],"payload_bytes":[584584,586966],"payload_five":[2382,0,0,0,"3abf21c98455"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E01"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C22","edge":"E03"},"attribute":"payload","json_pointer":"/output"},{"node":"C22_in_b","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q01","Q06","O10","O11"],"candidate_direction":{"from":["C22_header_role","C22_entry_count","C22_in_b"],"to":"C22_first_offset"},"actual_direction":{"visited_from":["C22_header_role","C22_entry_count"],"to":null},"ordered":["E01","E03","b"],"visited":[{"check":"E01","endpoint":"C22_header_role","guard":"supported_layout","value":{"type":"tuple","value":{"layout":{"type":"u8","value":1,"unit":null},"role":{"type":"enum","value":"bridge","unit":null},"multifunction":{"type":"bool","value":false,"unit":null}},"unit":null},"offset":null,"result":"present"},{"check":"E03","endpoint":"C22_entry_count","guard":"positive_count","value":null,"offset":null,"result":"missing"}],"acquired":["E01"],"unvisited":["b"],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E05","E03"],"local_check":"E03"},"output":null,"event_count":0}
{"case":"C22","edge":"E06","A":{"key":"/cells/C22.E06","raw":{"line":809,"bytes":[415484,416467],"five":[983,1,0,0,"e430a1698905"],"payload_bytes":[415497,416466],"payload_five":[969,0,0,0,"f96ddad04591"]},"sequence_keys":[{"json_pointer":"/cells/C22.E05/output"},{"json_pointer":"/cases/C22/H/value"}]},"B":{"case":"C22","edge":"E06","attribute":"payload","arrow":["C22_first_offset","C22_entry_word"],"raw":{"line":963,"bytes":[586969,588391],"five":[1422,1,0,0,"97ee72929eb7"],"payload_bytes":[587043,588388],"payload_five":[1345,0,0,0,"acf96837ab49"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E05"},"attribute":"payload","json_pointer":"/output"},{"node":"C22_in_H","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q06","Q07","O11","O12"],"candidate_direction":{"from":["C22_first_offset","C22_in_H"],"to":"C22_entry_word"},"actual_direction":{"visited_from":["C22_first_offset"],"to":null},"ordered":["E05","H"],"visited":[{"check":"E05","endpoint":"C22_first_offset","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["H"],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E06","E05","E03"],"local_check":"E05"},"output":null,"event_count":0}
{"case":"C22","edge":"E07","A":{"key":"/cells/C22.E07","raw":{"line":810,"bytes":[416467,417312],"five":[845,1,0,0,"da2a6abb1060"],"payload_bytes":[416480,417311],"payload_five":[831,0,0,0,"4d9a748ca2c9"]},"sequence_keys":[{"json_pointer":"/cells/C22.E06/output"}]},"B":{"case":"C22","edge":"E07","attribute":"payload","arrow":["C22_entry_word","C22_size_indicator"],"raw":{"line":964,"bytes":[588391,589557],"five":[1166,1,0,0,"fb8ed2b5ce96"],"payload_bytes":[588467,589554],"payload_five":[1087,0,0,0,"7aae7f727513"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q07","Q09","O12","O14"],"candidate_direction":{"from":["C22_entry_word"],"to":"C22_size_indicator"},"actual_direction":{"visited_from":["C22_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C22_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E07","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C22","edge":"E08","A":{"key":"/cells/C22.E08","raw":{"line":811,"bytes":[417312,418170],"five":[858,1,0,0,"398ef6e36232"],"payload_bytes":[417325,418169],"payload_five":[844,0,0,0,"253c52f1c7cb"]},"sequence_keys":[{"json_pointer":"/cells/C22.E06/output"}]},"B":{"case":"C22","edge":"E08","attribute":"payload","arrow":["C22_entry_word","C22_properties"],"raw":{"line":965,"bytes":[589557,590724],"five":[1167,1,0,0,"4bef430786f8"],"payload_bytes":[589629,590721],"payload_five":[1092,0,0,0,"2f09a8d287fa"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q10","Q11","O15","O16"],"candidate_direction":{"from":["C22_entry_word"],"to":"C22_properties"},"actual_direction":{"visited_from":["C22_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C22_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E08","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C22","edge":"E09","A":{"key":"/cells/C22.E09","raw":{"line":812,"bytes":[418170,419020],"five":[850,1,0,0,"8bf1ef3c5780"],"payload_bytes":[418183,419019],"payload_five":[836,0,0,0,"c909eac5fd00"]},"sequence_keys":[{"json_pointer":"/cells/C22.E06/output"}]},"B":{"case":"C22","edge":"E09","attribute":"payload","arrow":["C22_entry_word","C22_entry_flags"],"raw":{"line":966,"bytes":[590724,591879],"five":[1155,1,0,0,"323dabe534ee"],"payload_bytes":[590797,591876],"payload_five":[1079,0,0,0,"9bc73487bbcb"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E06"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q12","O17"],"candidate_direction":{"from":["C22_entry_word"],"to":"C22_entry_flags"},"actual_direction":{"visited_from":["C22_entry_word"],"to":null},"ordered":["E06"],"visited":[{"check":"E06","endpoint":"C22_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":[],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E09","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C22","edge":"E10","A":{"key":"/cells/C22.E10","raw":{"line":813,"bytes":[419020,419994],"five":[974,1,0,0,"90da31c4f48f"],"payload_bytes":[419033,419993],"payload_five":[960,0,0,0,"90a84c46a238"]},"sequence_keys":[{"json_pointer":"/cells/C22.E06/output"},{"json_pointer":"/cases/C22/L/value"}]},"B":{"case":"C22","edge":"E10","attribute":"payload","arrow":["C22_entry_word","C22_base_low"],"raw":{"line":967,"bytes":[591879,593262],"five":[1383,1,0,0,"1b6f853576cd"],"payload_bytes":[591949,593259],"payload_five":[1310,0,0,0,"f0f208c9bf37"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C22_in_L","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C22_entry_word","C22_in_L"],"to":"C22_base_low"},"actual_direction":{"visited_from":["C22_entry_word"],"to":null},"ordered":["E06","L"],"visited":[{"check":"E06","endpoint":"C22_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["L"],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E10","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C22","edge":"E11","A":{"key":"/cells/C22.E11","raw":{"line":814,"bytes":[419994,420967],"five":[973,1,0,0,"6cb930119a9c"],"payload_bytes":[420007,420966],"payload_five":[959,0,0,0,"25f34b4624bb"]},"sequence_keys":[{"json_pointer":"/cells/C22.E06/output"},{"json_pointer":"/cases/C22/O/value"}]},"B":{"case":"C22","edge":"E11","attribute":"payload","arrow":["C22_entry_word","C22_max_low"],"raw":{"line":968,"bytes":[593262,594642],"five":[1380,1,0,0,"c70263499e59"],"payload_bytes":[593331,594639],"payload_five":[1308,0,0,0,"1a92bc854869"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E06"},"attribute":"payload","json_pointer":"/output"},{"node":"C22_in_O","attribute":"input","json_pointer":"/bytes_le"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C22_entry_word","C22_in_O"],"to":"C22_max_low"},"actual_direction":{"visited_from":["C22_entry_word"],"to":null},"ordered":["E06","O"],"visited":[{"check":"E06","endpoint":"C22_entry_word","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["O"],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E11","E06","E05","E03"],"local_check":"E06"},"output":null,"event_count":0}
{"case":"C22","edge":"E12","A":{"key":"/cells/C22.E12","raw":{"line":815,"bytes":[420967,421943],"five":[976,1,0,0,"45f48346f3bd"],"payload_bytes":[420980,421942],"payload_five":[962,0,0,0,"eabb900a4e86"]},"sequence_keys":[{"json_pointer":"/cells/C22.E10/output"},{"json_pointer":"/cells/C22.E11/output"}]},"B":{"case":"C22","edge":"E12","attribute":"payload","arrow":["C22_base_low","C22_low_pair"],"raw":{"line":969,"bytes":[594642,596033],"five":[1391,1,0,0,"fdf648e7d752"],"payload_bytes":[594710,596030],"payload_five":[1320,0,0,0,"65880907d00d"]},"sequence_keys":[{"arrow":{"case":"C22","edge":"E10"},"attribute":"payload","json_pointer":"/output"},{"arrow":{"case":"C22","edge":"E11"},"attribute":"payload","json_pointer":"/output"}],"acquired_byte_views":{}},"contract_input":{"lines":[226,226],"bytes":[20338,20416],"five":[78,1,0,0,"0c39ccfae374"]},"source_slots":["Q13","O18"],"candidate_direction":{"from":["C22_base_low","C22_max_low"],"to":"C22_low_pair"},"actual_direction":{"visited_from":["C22_base_low"],"to":null},"ordered":["E10","E11"],"visited":[{"check":"E10","endpoint":"C22_base_low","guard":"present","value":null,"offset":null,"result":"missing"}],"acquired":[],"unvisited":["E11"],"first_cause":{"root_cell":"E03","root_check":"N","predicate":"present","actual":null,"offset":90,"path":["E12","E10","E06","E05","E03"],"local_check":"E10"},"output":null,"event_count":0}
```

两侧均实际解出 264/188/76/188。指定 C02、C07、C15、C18 每侧 48/34/14/34。两侧合计全量 528/376/152/376，指定 96/68/28/68。原汇总字段和原行分别在本件头 graph_sources 内。

## 历史补证的正文入口

旧两图 260 的候选和实访定序见 D /repair_R260_01/sides/A/mapping 与 B/mapping，各 280 个原格。D 的 source_catalog 解析映射内的固定源别名，项目定位符指向原字，不含本机地址。C03.E07 的 A 输出在 /cells/C03.E07/output，B 的同值在唯一 C03 E07 箭头 payload 的 /output。两侧都是 {type:int,value:512,unit:null}。每侧 240 个旧上游候选均实访，40 个 dev 候选有 18 实访和 22 未访，旧 dev 键没有目标。C330 L220 与本案合同给值、调用身份及 A/B 初始图窗在 D /repair_R260_01/objects。历史 C330 L316、L318、L320–328 的原短窗和各自实际用途依 D /repair_R260_03/correct_uses，A241 端点及 248 取值分别进入 D /repair_R258_01 的两路索引，报告原列进入 /historical_signature_tables。
